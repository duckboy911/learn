# 路径遍历漏洞与文件系统边界防护（Path traversal）

> 📍 **当前位置**：[首页](../../README.md) › [🧭 通关向导](../../LEARNING-PATH.md) › [补充支线](../README.md) › [W.5 PortSwigger Web 安全实验室（32 专题）](./README.md) › 第 14 / 32 课

> | 项目 | 内容 |
> | :--- | :--- |
> | **所属阶段** | [补充支线：Web / JavaScript 逆向方向](../README.md) |
> | **所属课程** | [W.3 PortSwigger Web Security Academy（全 32 个官网专题）](./README.md)（第 5 / 32 课） |
> | **原课程直达** | [Path traversal — PortSwigger Web Security Academy](https://portswigger.net/web-security/file-path-traversal) |
> | **时长 / 章节范围** | PortSwigger 官网专题（覆盖路径遍历核心原理、操作系统路径解析语义、常见过滤缺陷的架构根因、规范化边界校验与纵深防御体系） |
> | **前置知识** | 熟悉 HTTP URL 查询参数与静态资源加载流程、Linux/Windows 目录树结构、符号链接（Symlink）概念及 Python 基础语法 |
> | **资料溯源与严谨度标注** | 基于 PortSwigger Web Security Academy 官网专题正文与小节大纲编写；文内 Python 路径安全校验代码为本地自建的防御性教学示例，用于阐明文件系统边界隔离原理，合法靶场练习请前往 PortSwigger 官方平台 |

---

## 本节学习目标

学完本课，你将能够：

1. 准确阐明 **路径遍历（Path Traversal / Directory Traversal）** 的本质成因：Web 应用将不可信外部输入直接拼接进底层文件系统 API，打破了预期根目录的访问边界。
2. 理解类 Unix 与 Windows 操作系统对路径分隔符、相对父目录段、绝对路径与符号链接的底层解析语义。
3. 从解析器一致性与规范化视角，分析为何“简单字符替换、单次解码检查或字符串前缀比对”等表层过滤往往无法建立可靠的安全边界。
4. 掌握生产级防御方案（**间接资源 ID 映射** 为首选，**白名单 + 路径规范化 + 路径感知包含校验** 为次选），并能结合浏览器 DevTools 与授权代理工具审视文件下载接口的安全设计。

---

## 核心英文术语对照表

| 英文术语 | 中文含义 | 本课核心理解 |
| :--- | :--- | :--- |
| **Path Traversal** | 路径遍历（亦称 Directory Traversal） | 外部输入操纵服务端文件路径解析结果，导致程序读写超出预期根目录范围文件的缺陷 |
| **Base Directory** | 基础目录 / 受信任根目录 | 应用程序逻辑上允许对外提供静态资源或上传文件的唯一合法根路径 |
| **Filesystem API** | 文件系统接口 | 运行时语言调用操作系统底层 `open`/`stat`/`read` 等系统调用以访问磁盘文件的接口 |
| **Path Separator** | 路径分隔符 | 划分目录层级的字符；类 Unix 使用正斜杠 `/`，Windows 同时识别反斜杠 `\` 与正斜杠 `/` |
| **Relative Path Segment** | 相对路径段 | 表示当前目录或上级父目录的特殊路径分量，由操作系统 VFS 层在解析路径时折叠计算 |
| **Path Canonicalization** | 路径规范化 | 将含相对段、冗余分隔符或符号链接的路径还原为操作系统唯一规范绝对路径的过程 |
| **Symbolic Link (Symlink)** | 符号链接 / 软链接 | 指向另一目标路径的特殊目录项；若未在校验前解析，可能将目录内文件间接导向目录外 |
| **Containment Check** | 目录包含边界校验 | 验证规范化后的目标真实路径严格隶属于受信任基础目录之下的安全断言 |
| **Indirect Object Reference** | 间接对象引用 | 对外仅暴露无路径语义的索引编号或 UUID，在服务端通过静态映射表或数据库定位真实文件 |
| **URL Decoding** | URL 解码 | Web 服务器或框架将百分号编码字符还原为原始字节序列的预处理步骤 |

---

## 一、路径遍历的本质与操作系统路径解析原理

在 Web 应用架构中，展示商品图片、下载合同文档或按模板渲染页面是极为常见的需求。以 PortSwigger 专题中的典型电商场景为例，页面 HTML 可能会通过动态接口按名称加载静态图片：

```html
<!-- 客户端通过查询参数指定静态资源名 -->
<img src="/loadImage?filename=218.png" alt="商品缩略图">
```

如果服务端假设所有图片都存放在基础目录（例如 `/var/www/images/`）下，并直接采用**字符串拼接**构造磁盘路径再交给文件系统 API 读取：

1. **合法情形**：传入 `218.png` 时，应用拼接得到 `/var/www/images/218.png`，读取目标位于预期根目录内。
2. **越界成因**：操作系统虚拟文件系统（VFS）在解析路径字符串时，并不会把用户提供的片段视为“纯文件名”，而是将其作为完整路径表达式的一部分依次解析目录分量。当外部输入混入上级目录引用或根目录前缀时，操作系统会沿目录树向上回溯或直接重定向到其他路径，使应用读取到本应受保护的源码、配置文件、后端凭据或系统文件；若接口涉及文件写入，还会引发更严重的数据篡改风险。
3. **跨平台差异**：类 Unix 系统以 `/` 作为路径分隔符，而 Windows 文件系统通常同时接受 `/` 与 `\` 作为目录分隔符，因此在跨平台部署或基于统一框架开发时，仅按单一平台习惯做文本检查极易遗漏边界条件。

一套稳健的服务端文件读取链路应当在请求进入文件系统 API 之前设立清晰的多层隔离防线，流程如下图所示：

```mermaid
flowchart TD
    R["客户端 HTTP 文件请求"] --> M{"是否支持间接 ID 映射"}
    M -->|"是（首选架构）"| L1["查服务端白名单或对象存储映射表"]
    M -->|"否（必须接收文件名）"| L2["第一层：严格字符白名单校验"]
    L1 -->|"ID 不存在"| E404["返回 404 Not Found"]
    L1 -->|"获得受控文件名"| C["第二层：os.path.realpath 路径规范化"]
    L2 -->|"含分隔符或非法字符"| E400["返回 400 Bad Request"]
    L2 -->|"格式合规"| C
    C --> B{"第三层：commonpath 包含校验与普通文件断言"}
    B -->|"路径越出受信任根目录"| E403["返回 403 Forbidden"]
    B -->|"目标非普通文件"| E404
    B -->|"严格位于根目录内"| OK["只读打开并返回受控文件流 200 OK"]
```

> [!TIP]
> **逆向视角衔接**：在浏览器 Chrome DevTools 的 `Network` 面板中分析 Web 应用静态资源与导出接口时，可以重点留意带有 `filename`、`file`、`path`、`template`、`doc` 等参数名的请求，同时在 `Sources` 面板追踪前端下载函数是如何组装这些参数的。从架构审计视角看，凡是前端直接传递带扩展名或子目录结构的原始路径参数，都值得进一步检查后端是否实施了严格的间接映射或路径规范化防护。

---

## 二、为什么表层字符串过滤往往失效？架构根因剖析

在工程实践中，许多研发人员最初会尝试用“黑名单替换”或“简单字符串比对”来修补路径拼接问题。PortSwigger 专题系统总结了这些表层防线的常见架构脆弱点。从安全工程与解析器理论看，这些缺陷可以归纳为以下四类根本成因：

| 常见表层防御做法 | 架构缺陷与失效根因 | 正确设计替代方案 |
| :--- | :--- | :--- |
| **非递归黑名单剔除** | 仅对输入执行一次特定子串删除时，嵌套结构经单次剥离后可能重新拼合出合法的路径导航序列 | 放弃黑名单清理，改用白名单校验或间接 ID 映射 |
| **前端网关与后端解码不一致** | 反向代理、WAF 与应用框架对百分号编码的执行次数或字符集处理不同步，导致校验层与落盘层看到的路径语义不一致 | 在最终调用文件系统 API 的同一应用层完成统一解码与规范化校验 |
| **未规范化的前缀或后缀检查** | 仅用字符串前缀匹配检查基础目录，或仅校验末尾扩展名，无法感知中间未折叠的相对路径段、同前缀兄弟目录或底层 C 接口截断语义 | 先调用操作系统规范化 API（如 `realpath`），再执行路径感知的父子包含判定 |
| **忽略绝对路径与符号链接** | 仅拦截相对路径特征而放行根路径形式，或只做纯词法规范化（如 `abspath`）而不解析磁盘上的软链接，仍可能导向目录之外 | 拒绝路径分隔符与根前缀，使用解析软链接的规范化接口验证最终真实路径 |

理解上述四类根因后可以得出一条核心安全原则：**不要试图用正则表达式或字符串替换去“猜”操作系统将如何解析路径**。路径的最终语义由操作系统内核与文件系统决定，因此安全校验必须建立在“**避免用户输入接触路径**”或“**经操作系统规范化后再做严格包含边界断言**”之上。

> [!WARNING]
> **常见避坑指南**：在 Python 或 Node.js 中，切勿仅使用 `resolved_path.startswith(base_dir)` 来判断是否越界！假设受信任根目录为 `/srv/public`（末尾未带分隔符），而服务器恰好存在同级敏感目录 `/srv/public_backup/config.json`，由于后者字符串同样以 `"/srv/public"` 开头，纯字符串 `startswith` 会产生灾难性的误放行。正确做法是使用路径感知的标准库 API（如 Python 的 `os.path.commonpath` 或 `Path.is_relative_to`，以及 Node.js 的 `path.relative` 检查）。

---

## 三、本地可复现实验：双层防御性文件读取服务

下面通过一段仅使用标准库的 Python 3 本地示例（`safe_file_resolver_demo.py`），在临时沙箱目录中完整演示推荐的两套防御架构：

1. **首选模式（`read_by_asset_id`）**：对外仅接收无路径含义的资源标识符，从服务端白名单映射真实文件名。
2. **次选模式（`read_by_filename`）**：当业务场景必须接收文件名时，串联**字符白名单正则 -> `os.path.realpath` 规范化（含软链接解析） -> `os.path.commonpath` 包含校验 -> `is_file()` 普通文件校验**四道防线。

```python
import os
import re
import tempfile
from pathlib import Path
from typing import Dict, Tuple

# 允许的基础文件名白名单正则：仅接受字母、数字、下划线、连字符与单个扩展名分隔点
SAFE_FILENAME_PATTERN = re.compile(r"^[A-Za-z0-9_-]+\.[A-Za-z0-9]+$")


class SafeFileService:
    """防御性文件读取服务：演示间接 ID 映射与规范化边界校验双层架构"""

    def __init__(self, base_dir: Path, id_allowlist: Dict[str, str]) -> None:
        # 启动时即解析并锁定受信任根目录的规范绝对路径（消除软链接歧义）
        self.base_dir = Path(os.path.realpath(base_dir))
        # 方案 A（首选）：对外暴露无语义资源 ID，服务端维护静态白名单映射
        self.id_allowlist = dict(id_allowlist)

    def read_by_asset_id(self, asset_id: str) -> Tuple[int, str]:
        """首选防御模式：通过间接对象 ID 映射，用户输入永不进入文件系统 API"""
        mapped_name = self.id_allowlist.get(asset_id)
        if mapped_name is None:
            return 404, "资源标识不存在"
        return self._read_verified_file(mapped_name)

    def read_by_filename(self, raw_filename: str) -> Tuple[int, str]:
        """次选防御模式：当业务必须接收文件名时，执行白名单 + 规范化 + 边界包含校验"""
        # 第一道防线：严格字符白名单，拒绝任何路径分隔符、相对目录段或特殊控制字符
        if not SAFE_FILENAME_PATTERN.fullmatch(raw_filename):
            return 400, "拒绝非法文件名格式：仅允许基础文件名与扩展名"
        return self._read_verified_file(raw_filename)

    def _read_verified_file(self, filename: str) -> Tuple[int, str]:
        """核心边界断言：路径规范化并确认真实目标位于受信任根目录内部"""
        candidate_path = self.base_dir / filename
        # 第二道防线：os.path.realpath 解析所有相对路径段与符号链接（symlink）
        resolved_target = Path(os.path.realpath(candidate_path))

        # 第三道防线：使用路径感知的 commonpath 校验包含关系
        # 注意：绝不使用 str.startswith，避免 /srv/public 与 /srv/public_backup 前缀碰撞
        try:
            common = Path(os.path.commonpath([self.base_dir, resolved_target]))
        except ValueError:
            return 403, "路径跨卷或超出允许边界"

        if common != self.base_dir or resolved_target == self.base_dir:
            return 403, "边界拦截：解析后的真实路径已越出受信任目录"

        # 第四道防线：确认目标存在且为普通文件（非目录、FIFO 或设备节点）
        if not resolved_target.is_file():
            return 404, "目标文件不存在或非普通文件"

        content = resolved_target.read_text(encoding="utf-8")
        return 200, content


if __name__ == "__main__":
    # 在临时沙箱中构造公开目录与同级受限目录（纯无害教学数据）
    with tempfile.TemporaryDirectory() as sandbox:
        sandbox_root = Path(sandbox)
        public_dir = sandbox_root / "public_assets"
        private_dir = sandbox_root / "private_config"
        public_dir.mkdir()
        private_dir.mkdir()

        # 写入教学演示文件
        (public_dir / "banner.txt").write_text("PUBLIC_BANNER_CONTENT", encoding="utf-8")
        (private_dir / "internal.txt").write_text("RESTRICTED_PLACEHOLDER", encoding="utf-8")

        # 构造一个指向受限目录外部文件的符号链接，用于验证 realpath 防护
        symlink_file = public_dir / "linked.txt"
        os.symlink(private_dir / "internal.txt", symlink_file)

        service = SafeFileService(
            base_dir=public_dir,
            id_allowlist={"asset_001": "banner.txt"},
        )

        # 使用标准库 os.pardir 构造跨目录边界测试用例
        cross_dir_input = os.path.join(os.pardir, "private_config", "internal.txt")

        cases = [
            ("场景1-首选间接 ID 读取合法资源", lambda: service.read_by_asset_id("asset_001")),
            ("场景2-白名单文件名读取合法资源", lambda: service.read_by_filename("banner.txt")),
            ("场景3-跨目录边界输入被白名单拦截", lambda: service.read_by_filename(cross_dir_input)),
            ("场景4-目录内符号链接越界被 realpath 拦截", lambda: service.read_by_filename("linked.txt")),
            ("场景5-未知资源 ID 返回 404", lambda: service.read_by_asset_id("asset_999")),
        ]

        for label, action in cases:
            status, detail = action()
            print(f"[{label}] -> HTTP {status}: {detail}")
```

在本地终端执行 `python3 safe_file_resolver_demo.py`，输出如下：

```text
[场景1-首选间接 ID 读取合法资源] -> HTTP 200: PUBLIC_BANNER_CONTENT
[场景2-白名单文件名读取合法资源] -> HTTP 200: PUBLIC_BANNER_CONTENT
[场景3-跨目录边界输入被白名单拦截] -> HTTP 400: 拒绝非法文件名格式：仅允许基础文件名与扩展名
[场景4-目录内符号链接越界被 realpath 拦截] -> HTTP 403: 边界拦截：解析后的真实路径已越出受信任目录
[场景5-未知资源 ID 返回 404] -> HTTP 404: 资源标识不存在
```

观察场景 4 的输出尤为关键：尽管 `linked.txt` 的文件名完全符合白名单正则且存放于 `public_assets` 目录内，但 `os.path.realpath` 将其还原为指向 `private_config` 的真实磁盘位置，随后被 `commonpath` 边界断言精准拦截。这正是多道防线协同的价值所在。

---

## 四、纵深防御架构与授权安全审计思路

结合 PortSwigger 的防护建议与现代云原生部署实践，根治路径遍历风险应从应用设计、代码实现与运行环境三个层面推进：

1. **架构层彻底解耦（最有效）**：避免把任何用户输入直接传入文件系统 API。优先使用对象存储（如 S3/OSS 预签名链接）或数据库元数据表，对外仅暴露不可预测的随机 ID（UUID），由服务端依据内部映射读取受控文件。
2. **代码层双保险校验**：若受历史架构限制必须接收文件名，必须同时落地**严格字符白名单**（只允许预期字符集，拒绝一切路径分隔符）与**规范化后的目录包含验证**（解析软链接后确认真实路径严格位于基础目录内部），并对错误响应保持泛化，不回显磁盘绝对路径。
3. **系统与容器层最小权限**：Web 服务进程应以非特权独立账号运行，将静态资源目录以只读（`ro`）方式挂载至独立容器或受限文件系统命名空间内，即使应用层出现逻辑疏漏，也能把敏感配置文件与主机系统目录隔离在进程可见范围之外。

在合法授权的接口审计中，可借助 **Burp Suite** 与 **Chrome DevTools** 梳理所有接收文件、模板或导出名称的 HTTP 端点，核对响应头（如 `Content-Type`、`Content-Disposition`）与服务端静态代码中的路径构造逻辑，验证每条文件读写路径是否均经过统一的规范化边界封装。

> [!TIP]
> **逆向视角衔接**：在做源码审计或逆向分析服务端二进制/字节码文件时，沿着“入口参数（Source）-> 文件操作调用（Sink，如 `open`、`fs.readFile`、`FileInputStream`）”追踪数据流，检查中间是否经过 `realpath` 类规范化与父目录包含断言，是快速定位文件边界风险的经典静态污点分析思路。

---

## 课后动手小练习

### 练习 1：代码审计——识别路径前缀校验的经典陷阱

某团队编写了一段文件下载校验伪代码，试图防止路径越界：

```python
import os

BASE_DIR = "/srv/app/uploads"

def load_document(user_input: str) -> str:
    full_path = os.path.abspath(os.path.join(BASE_DIR, user_input))
    if not full_path.startswith(BASE_DIR):
        raise PermissionError("Access denied")
    with open(full_path, "r", encoding="utf-8") as f:
        return f.read()
```

请指出上述代码存在的两处安全隐患，并说明如何修复。

<details>
<summary>点击查看参考答案与解析</summary>

存在两处核心隐患：

1. **兄弟目录前缀碰撞**：`BASE_DIR` 末尾缺少路径分隔符，且使用了纯字符串 `startswith` 比对。若服务器存在同前缀目录（如 `/srv/app/uploads_private/secret.txt`），规范化后的路径仍满足 `startswith("/srv/app/uploads")`，会绕过边界校验。
2. **未解析符号链接**：`os.path.abspath` 仅做词法折叠，不会解析目录中可能存在的符号链接（symlink）。

**修复方向**：改用 `os.path.realpath` 同时规范化基础目录与目标路径，再使用路径感知的 `os.path.commonpath([base_real, target_real]) == base_real`（或 Python 3.9+ 的 `Path.is_relative_to`）进行包含校验；同时在入口增加严格文件名白名单，或直接升级为间接资源 ID 映射。

</details>

### 练习 2：架构重构——从文件名参数迁移到间接对象引用

某在线教育平台的课件预览接口当前设计为 `GET /api/courseware?file=week01/slides.pdf`，服务端直接将其拼接到 `/data/courseware/` 后返回文件。请从防御性架构角度给出更安全的接口与存储改造方案。

<details>
<summary>点击查看参考答案与解析</summary>

更稳健的改造方案是引入**间接对象引用 + 权限绑定**：

1. **接口去路径化**：将请求参数改为无路径语义的课件编号（例如 `GET /api/courseware/files/{file_uuid}`），客户端不再传递任何目录结构或文件名。
2. **元数据表映射**：在服务端数据库维护 `file_uuid -> (course_id, storage_key, original_filename)` 映射，并先校验当前登录用户是否拥有对应 `course_id` 的访问权限。
3. **隔离存储与安全响应头**：将实际文件托管于独立对象存储或受控只读目录中，返回时设置安全的 `Content-Type` 与 `Content-Disposition`，确保用户输入全程不接触底层文件系统路径解析。

</details>

<!-- NEXT_STEP_NAV_START -->
---

> ⬅️ 上一课：[操作系统命令注入原理解析与安全防御](./04-os-command-injection.md) ｜ 📖 [本课目录](./README.md) ｜ ➡️ 下一课：[信息泄露漏洞与数据暴露面治理](./08-information-disclosure.md)
