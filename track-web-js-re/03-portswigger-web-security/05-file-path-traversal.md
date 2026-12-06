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

在 Web 应用架构中，展示商品图片、下载合同文档或按模板渲染页面是极为常见的需求。以 PortSwigger 官网 **Reading arbitrary files via path traversal** 小节中的典型电商场景为例，页面 HTML 可能会通过动态接口按名称加载静态图片：

```html
<!-- 客户端通过查询参数指定静态资源名 -->
<img src="/loadImage?filename=218.png" alt="商品缩略图">
```

服务端假设所有图片都存放在基础目录 `/var/www/images/` 下，于是直接采用**字符串拼接**构造磁盘路径并交给底层文件系统 API 读取：

```text
预期拼接结果： "/var/www/images/" + "218.png"  ==>  "/var/www/images/218.png"
```

问题在于，操作系统虚拟文件系统（VFS）在解析路径字符串时，并不会把用户提供的片段当作“不可越界的纯文件名”，而是按目录分隔符将其拆解为一系列路径分量（Path Components），依次压栈与折叠计算。

### 1.1 类 Unix 与 Windows 路径折叠的底层解析机理

下面从操作系统词法解析与目录栈（Directory Stack）角度，对比合法路径与包含父目录回溯段（`..`）的路径在 Linux/Unix 与 Windows 上的实际折叠过程：

```text
[1. Linux / Unix 路径解析（分隔符 '/'，父目录段 '../'）]
基础目录:   /var/www/images/
输入示例:   ../../../etc/passwd
拼接路径:   /var/www/images/../../../etc/passwd

VFS 目录栈逐步折叠过程：
  压入 "var"    -> ["var"]
  压入 "www"    -> ["var", "www"]
  压入 "images" -> ["var", "www", "images"]
  遇到 ".."     -> 弹出 "images" -> ["var", "www"]
  遇到 ".."     -> 弹出 "www"    -> ["var"]
  遇到 ".."     -> 弹出 "var"    -> []  （已到达根目录 '/'；多余的 ".." 会停留在 '/'）
  压入 "etc"    -> ["etc"]
  压入 "passwd" -> ["etc", "passwd"]
最终定位文件:   /etc/passwd
（说明：/etc/passwd 是类 Unix 系统中全局只读的账户元数据文件，不含密码哈希[哈希在 /etc/shadow]，
 因此在授权靶场与合规验证中常作为只读路径边界观测基准。）

[2. Windows 路径解析（同时兼容反斜杠 '\' 与正斜杠 '/'）]
基础目录:   C:\inetpub\wwwroot\images\
输入示例 A: ..\..\..\windows\win.ini
输入示例 B: ../../..\windows/win.ini   （混合正反斜杠仍被 Windows 内核对象管理器合法解析）
最终定位文件: C:\windows\win.ini
（说明：Windows 文件系统 API 在内核路径规范化阶段会将 '/' 与 '\' 统一视为目录分隔符，
 因此仅拦截单一斜杠字符的跨平台校验在 Windows 部署环境中往往失效。）
```

由此可见，路径遍历（Path Traversal / Directory Traversal）的根本成因并非某个特定字符本身“有魔力”，而是**不可信用户输入被直接暴露给了操作系统路径解析器**：一旦最终解析路径跳出基础目录，应用就会以自身进程权限读取到源码、环境变量、配置文件或系统元数据文件；若接口涉及文件写入，还会造成文件覆盖与配置篡改风险。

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

## 二、为什么表层字符串过滤往往失效？6 类经典解析障碍剖析

在工程实践中，许多研发人员最初会尝试用“字符串黑名单替换”“前置目录匹配”或“末尾扩展名校验”来修补路径拼接问题。PortSwigger 官网 **Common obstacles to exploiting path traversal vulnerabilities** 小节系统梳理了 6 类常见的表层防护失效场景。下面从词法处理、解析器差异与跨层编码语义的角度，逐一拆解它们的底层机理：

### 2.1 障碍 1：仅拦截相对遍历段，却忽略绝对路径覆盖语义

某些应用会简单地过滤或拒绝 `../` 与 `..\`，认为只要不包含父目录回溯段，拼接结果就一定停留在基础目录内。然而：

- 如果服务端直接将原始参数当作目标路径传入文件读取 API，或者使用 POSIX 语义的路径拼接函数（如 Python 的 `os.path.join("/var/www/images", "/etc/passwd")`），**只要输入以根分隔符 `/`（或 Windows 盘符 `C:\`）开头，`os.path.join` 就会直接丢弃前面的基础目录参数**，返回绝对路径 `/etc/passwd`，整个相对遍历检查形同虚设。

### 2.2 障碍 2：非递归单次剥离（`replace('../', '')` 反而拼出合法遍历序列）

部分防护代码尝试把输入里的 `../` 替换为空字符串，但只执行了一遍非递归替换（如 `filename.replace("../", "")` 或 Windows 下的 `replace("..\\", "")`）。当输入采用**嵌套结构**（如 `....//` 或 Windows 下的 `....\/`）时，单次删除中间子串反而会把外侧残留字符重新拼接为完整的 `../`：

```text
原始输入文本:        ....//....//....//etc/passwd
标注单次匹配片段:    ..[../]/..[../]/..[../]/etc/passwd
执行一次 replace 后: ../../../etc/passwd   <-- 剥离过程恰好还原出了完整上级回溯序列！
```

### 2.3 障碍 3：URL 编码与双重 URL 编码导致的跨层解码不一致

Web 请求从客户端到达磁盘文件通常会经过**反向代理 / WAF -> Web 容器 -> 应用业务代码**多层组件。如果校验层与最终执行层对百分号编码（Percent-Encoding）的解码次数不同，就会产生经典的解析器差异：

- **单次 URL 编码绕过浅层检查**：将 `.`、`/`、`\` 编码为 `%2e`、`%2f`、`%5c`（如 `%2e%2e%2f`、`..%2f` 或 `%2e%2e%5c`）。若网关或拦截器仅对原始未解码字符串匹配字面量 `"../"`，请求会顺利放行，随后被 Web 框架自动 URL 解码还原为 `../`。
- **双重 URL 编码（Double URL Encoding）**：将 `%` 本身再编码为 `%25`，形成 `%252e%252e%252f`：

```text
传输层原始参数:       %252e%252e%252f%252e%252e%252fetc%252fpasswd
第 1 层解码 (WAF/网关): %2e%2e%2f%2e%2e%2fetc%2fpasswd    <-- 无字面 "../"，绕过网关规则
第 2 层解码 (应用代码): ../../etc/passwd                 <-- 应用手动二次 unquote 后落盘
```

此外，历史上某些非标准解码器还会将超长 UTF-8 编码（如 `..%c0%af`）或经 Unicode 兼容性归一化折叠的全角斜杠编码（如 `..%ef%bc%8f`，对应 `U+FF0F`）错误映射为 ASCII 斜杠，因此任何安全边界校验都必须在**最终解码完成、且处于同一调用层**之后执行。

### 2.4 障碍 4：未先规范化的起始目录前缀校验（与兄弟目录碰撞陷阱）

有些应用要求请求必须显式携带预期的基础目录前缀（例如 `filename=/var/www/images/218.png`），并在代码中验证“参数必须以基础目录开头”。这种写法存在两类典型失效情形：

1. **校验前未规范化折叠**：输入 `/var/www/images/../../../etc/passwd` 在字面上完全满足 `startswith("/var/www/images/")`，但交给操作系统解析时，后半段的 `../../../` 仍会把目录栈一路弹回根目录 `/`。
2. **规范化后的同前缀兄弟目录碰撞**：即便先调用了 `os.path.abspath`，若基础目录常量写成 `"/srv/public"`（末尾未带 `/`），当服务器恰好存在同级目录 `"/srv/public_backup/config.json"` 时，纯字符串 `startswith("/srv/public")` 仍会返回 `True` 而产生灾难性误放行。

### 2.5 障碍 5：强制文件扩展名校验与空字节（`%00` / `\x00`）截断机理

某些接口强制校验输入必须以指定后缀结尾（如 `filename.endswith(".png")`）。在现代运行时（如 Python 3、PHP >= 5.3.4、Java >= 7u40）中，嵌入空字节通常会直接抛出异常；但在部分历史运行时或直接桥接底层 C/C++ `open()` / `fopen()` 的接口中，会出现**高层定长字符串与底层 C 零终止字符串（NUL-terminated string）的语义撕裂**：

```text
应用层接收参数 (URL 解码 %00 后):  "../../../etc/passwd\x00.png"
  ├── 高层语言字符串校验 (按长度读取全部字节): 末尾确为 ".png" -> 校验通过!
  └── 底层 C 文件系统调用 (遇首个 0x00 即终止): 实际打开路径为 "../../../etc/passwd" -> 后缀被截断!
```

### 2.6 障碍 6：跨平台分隔符差异与符号链接（Symlink）逃逸

除了 Windows 同时识别 `\` 与 `/` 带来的跨平台过滤盲区外，如果服务端仅采用**纯词法规范化**（例如 Python 的 `os.path.abspath` 或 `os.path.normpath`），它只会按字符串折叠 `..`，而**不会查询磁盘上真实存在的符号链接（Symbolic Link）**。一旦受信任目录内部存在指向目录外部的软链接，纯词法校验就会认为路径仍在合法目录内，只有调用解析磁盘真实目标的 `os.path.realpath` 才能识破这一逃逸。

### 2.7 6 类表层防线架构失效总览

| 常见表层防御做法 | 典型解析失效机理与示例 | 正确工程替代方案 |
| :--- | :--- | :--- |
| **仅过滤相对遍历段 `../`** | 放行以 `/` 或 `C:\` 开头的绝对路径；`os.path.join(base, "/abs")` 会直接丢弃 `base` | 禁止路径分隔符与根前缀；优先采用无路径语义的间接 ID 映射 |
| **非递归黑名单单次替换** | `replace("../", "")` 处理嵌套序列 `....//`（或 `....\/`）后重新拼出 `../` | 彻底放弃黑名单清理，改用严格字符白名单校验 |
| **网关/应用多层解码不同步** | 单次编码 `%2e%2e%2f` 或双重编码 `%252e%252e%252f` 绕过前层规则，在后层还原 | 在调用文件系统 API 的同一应用层完成统一解码与最终边界断言 |
| **未规范化的目录前缀比对** | `/var/www/images/../../../etc/passwd` 满足前缀匹配；`startswith("/srv/public")` 撞上 `/srv/public_backup` | 先经操作系统规范化，再使用路径感知 API（`commonpath` / `is_relative_to`）判定包含关系 |
| **仅做后缀校验忽略空字节** | 历史 C 字符串接口遇到 `%00`（`\x00`）提前截断，绕过 `.png` 扩展名检查 | 拒绝一切控制字符与 `\x00`，结合现代运行时与规范化包含校验 |
| **纯词法规范化忽略软链接与双分隔符** | `abspath` 不解析目录内软链接；仅过滤 `/` 在 Windows 下可被 `\` 绕过 | 使用 `os.path.realpath` 解析真实磁盘路径并校验普通文件属性 `is_file()` |

理解上述 6 类根因后可以得出一条核心安全原则：**不要试图用正则表达式或字符串替换去“猜”操作系统将如何解析路径**。路径的最终语义由操作系统内核与文件系统决定，因此安全校验必须建立在“**避免用户输入接触路径**”或“**经操作系统规范化后再做严格包含边界断言**”之上。

> [!WARNING]
> **常见避坑指南**：在 Python 或 Node.js 中，切勿仅使用 `resolved_path.startswith(base_dir)` 来判断是否越界！假设受信任根目录为 `/srv/public`（末尾未带分隔符），而服务器恰好存在同级敏感目录 `/srv/public_backup/config.json`，由于后者字符串同样以 `"/srv/public"` 开头，纯字符串 `startswith` 会产生灾难性的误放行。正确做法是使用路径感知的标准库 API（如 Python 的 `os.path.commonpath` 或 `Path.is_relative_to`，以及 Node.js 的 `path.relative` 检查）。

---

## 三、本地可复现实验：脆弱实现 vs 双层防御性文件读取服务对照

下面通过一段仅使用标准库的 Python 3 本地沙箱实验（`safe_file_resolver_demo.py`），在临时目录中直观对比**两类常见脆弱实现**与**推荐的双层安全架构**：

1. **反面对照 A（`vulnerable_single_replace`）**：演示单次非递归 `replace("../", "")` 如何被嵌套序列 `....//` 重新拼合击穿，以及 `os.path.join` 遇到绝对路径时如何直接丢弃 `base_dir`。
2. **反面对照 B（`vulnerable_startswith_check`）**：演示 `os.path.abspath` + 纯字符串 `startswith` 如何被同前缀兄弟目录（`public_assets_backup`）碰撞与目录内软链接（`linked.txt`）击穿。
3. **推荐安全架构（`SafeFileService`）**：
   - **首选模式（`read_by_asset_id`）**：对外仅接收无路径含义的资源标识符，从服务端白名单映射真实文件名。
   - **次选模式（`read_by_filename`）**：当业务必须接收文件名时，串联**字符白名单正则（含空字节阻断） -> `os.path.realpath` 规范化（解析软链接） -> `os.path.commonpath` 包含校验 -> `is_file()` 普通文件校验**四道防线。

```python
"""
safe_file_resolver_demo.py
本地沙箱对照实验：
1. 脆弱实现 A（单次非递归 replace('../', '') + os.path.join）为何被嵌套序列与绝对路径击穿；
2. 脆弱实现 B（abspath + startswith）为何被兄弟目录前缀碰撞与软链接击穿；
3. 安全实现（间接 ID 映射 + 字符白名单 + realpath + commonpath + is_file）全链路拦截。
仅在临时沙箱目录读取无害教学占位文本。
"""
import os
import re
import tempfile
from pathlib import Path
from typing import Dict, Tuple

# 仅允许基础文件名与单个扩展名（拒绝 /、\、..、空字节及任何控制字符）
SAFE_FILENAME_PATTERN = re.compile(r"^[A-Za-z0-9_-]+\.[A-Za-z0-9]+$")


# ---------- 反面对照 1：非递归单次替换 + os.path.join ----------
def vulnerable_single_replace(base_dir: Path, raw_filename: str) -> Tuple[int, str]:
    """[反面示例] 单次替换 '../' 无法阻断嵌套序列，且 os.path.join 遇绝对路径会丢弃 base_dir"""
    cleaned = raw_filename.replace("../", "")
    # 注意：Python os.path.join(base, "/abs/path") 会直接舍弃 base！
    target = Path(os.path.join(str(base_dir), cleaned))
    if not target.is_file():
        return 404, f"文件不存在: {target.name}"
    return 200, f"[脆弱放行!] 读取到 -> {target.read_text(encoding='utf-8')}"


# ---------- 反面对照 2：abspath + 纯字符串 startswith ----------
def vulnerable_startswith_check(base_dir: Path, raw_filename: str) -> Tuple[int, str]:
    """[反面示例] 未加分隔符的 startswith 存在兄弟目录前缀碰撞，且 abspath 不解析软链接"""
    base_str = os.path.abspath(str(base_dir))
    resolved = os.path.abspath(os.path.join(base_str, raw_filename))
    if not resolved.startswith(base_str):
        return 403, "前缀拦截"
    target = Path(resolved)
    if not target.is_file():
        return 404, "文件不存在"
    return 200, f"[脆弱放行!] 读取到 -> {target.read_text(encoding='utf-8')}"


# ---------- 推荐安全实现：间接 ID 映射 + 四道防线 ----------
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
        """次选防御模式：白名单 + realpath 规范化 + commonpath 边界断言 + 普通文件检查"""
        # 第一道防线：严格字符白名单，拒绝任何路径分隔符、相对段与空字节
        if "\x00" in raw_filename or not SAFE_FILENAME_PATTERN.fullmatch(raw_filename):
            return 400, "白名单拦截：仅允许基础文件名与扩展名"
        return self._read_verified_file(raw_filename)

    def _read_verified_file(self, filename: str) -> Tuple[int, str]:
        """核心边界断言：解析软链接后确认真实目标严格位于受信任根目录内部"""
        candidate_path = self.base_dir / filename
        # 第二道防线：os.path.realpath 同时折叠相对路径段并解析所有符号链接
        resolved_target = Path(os.path.realpath(candidate_path))

        # 第三道防线：使用路径感知的 commonpath 校验包含关系（杜绝 startswith 兄弟目录碰撞）
        try:
            common = Path(os.path.commonpath([self.base_dir, resolved_target]))
        except ValueError:
            return 403, "路径跨卷或超出允许边界"

        if common != self.base_dir or resolved_target == self.base_dir:
            return 403, "边界拦截：解析后的真实路径已越出受信任目录"

        # 第四道防线：确认目标存在且为普通文件
        if not resolved_target.is_file():
            return 404, "目标文件不存在或非普通文件"

        return 200, resolved_target.read_text(encoding="utf-8")


if __name__ == "__main__":
    with tempfile.TemporaryDirectory() as sandbox:
        root = Path(sandbox)
        public_dir = root / "public_assets"
        sibling_dir = root / "public_assets_backup"   # 同前缀兄弟目录（用于演示 startswith 碰撞）
        private_dir = root / "private_config"
        for d in (public_dir, sibling_dir, private_dir):
            d.mkdir()

        # 写入纯无害教学占位数据
        (public_dir / "banner.txt").write_text("PUBLIC_BANNER_CONTENT", encoding="utf-8")
        (sibling_dir / "backup_env.txt").write_text("SIBLING_BACKUP_PLACEHOLDER", encoding="utf-8")
        (private_dir / "internal.txt").write_text("RESTRICTED_INTERNAL_PLACEHOLDER", encoding="utf-8")

        # 在公开目录内创建指向受限目录的符号链接
        os.symlink(private_dir / "internal.txt", public_dir / "linked.txt")

        service = SafeFileService(base_dir=public_dir, id_allowlist={"asset_001": "banner.txt"})

        nested_input = "....//private_config/internal.txt"
        abs_input = str(private_dir / "internal.txt")
        sibling_input = "../public_assets_backup/backup_env.txt"
        null_byte_input = "banner.txt\x00.png"

        print("=== 一、脆弱实现失守对照 ===")
        for label, fn in [
            ("脆弱A(单次替换) vs 嵌套序列 ....//", lambda: vulnerable_single_replace(public_dir, nested_input)),
            ("脆弱A(os.path.join) vs 绝对路径",   lambda: vulnerable_single_replace(public_dir, abs_input)),
            ("脆弱B(startswith) vs 兄弟目录碰撞",  lambda: vulnerable_startswith_check(public_dir, sibling_input)),
            ("脆弱B(abspath) vs 目录内软链接",     lambda: vulnerable_startswith_check(public_dir, "linked.txt")),
        ]:
            code, msg = fn()
            print(f"[{label}] -> HTTP {code}: {msg}")

        print("\n=== 二、安全实现（SafeFileService）全链路防御验证 ===")
        for label, fn in [
            ("场景1-首选间接 ID 读取合法资源",       lambda: service.read_by_asset_id("asset_001")),
            ("场景2-白名单文件名读取合法资源",       lambda: service.read_by_filename("banner.txt")),
            ("场景3-嵌套序列 ....// 被白名单拦截",   lambda: service.read_by_filename(nested_input)),
            ("场景4-绝对路径被白名单拦截",           lambda: service.read_by_filename(abs_input)),
            ("场景5-兄弟目录碰撞被白名单拦截",       lambda: service.read_by_filename(sibling_input)),
            ("场景6-空字节 \\x00 被白名单拦截",      lambda: service.read_by_filename(null_byte_input)),
            ("场景7-目录内软链接被 realpath 拦截",   lambda: service.read_by_filename("linked.txt")),
            ("场景8-未知资源 ID 返回 404",           lambda: service.read_by_asset_id("asset_999")),
        ]:
            code, msg = fn()
            print(f"[{label}] -> HTTP {code}: {msg}")
```

在本地终端执行 `python3 safe_file_resolver_demo.py`，实测输出如下：

```text
=== 一、脆弱实现失守对照 ===
[脆弱A(单次替换) vs 嵌套序列 ....//] -> HTTP 200: [脆弱放行!] 读取到 -> RESTRICTED_INTERNAL_PLACEHOLDER
[脆弱A(os.path.join) vs 绝对路径] -> HTTP 200: [脆弱放行!] 读取到 -> RESTRICTED_INTERNAL_PLACEHOLDER
[脆弱B(startswith) vs 兄弟目录碰撞] -> HTTP 200: [脆弱放行!] 读取到 -> SIBLING_BACKUP_PLACEHOLDER
[脆弱B(abspath) vs 目录内软链接] -> HTTP 200: [脆弱放行!] 读取到 -> RESTRICTED_INTERNAL_PLACEHOLDER

=== 二、安全实现（SafeFileService）全链路防御验证 ===
[场景1-首选间接 ID 读取合法资源] -> HTTP 200: PUBLIC_BANNER_CONTENT
[场景2-白名单文件名读取合法资源] -> HTTP 200: PUBLIC_BANNER_CONTENT
[场景3-嵌套序列 ....// 被白名单拦截] -> HTTP 400: 白名单拦截：仅允许基础文件名与扩展名
[场景4-绝对路径被白名单拦截] -> HTTP 400: 白名单拦截：仅允许基础文件名与扩展名
[场景5-兄弟目录碰撞被白名单拦截] -> HTTP 400: 白名单拦截：仅允许基础文件名与扩展名
[场景6-空字节 \x00 被白名单拦截] -> HTTP 400: 白名单拦截：仅允许基础文件名与扩展名
[场景7-目录内软链接被 realpath 拦截] -> HTTP 403: 边界拦截：解析后的真实路径已越出受信任目录
[场景8-未知资源 ID 返回 404] -> HTTP 404: 资源标识不存在
```

对比上下两组输出可以清楚看到：
- 脆弱实现 A 与 B 虽然分别加了 `replace("../", "")` 或 `abspath + startswith`，但在面对嵌套序列 `....//`、绝对路径覆盖、同前缀兄弟目录 `public_assets_backup` 与目录内符号链接时**全部失守**；
- `SafeFileService` 则在入口白名单阶段就拦下了所有异常字符与空字节；而对于完全符合文件名正则却指向外部受限目录的软链接 `linked.txt`（场景 7），第二道 `os.path.realpath` + 第三道 `commonpath` 边界断言兜底返回 `HTTP 403`，直观体现了多层纵深校验的必要性。

---

## 四、纵深防御架构与授权安全审计思路

### 4.1 三层纵深防御架构

结合 PortSwigger 的防护建议与现代云原生部署实践，根治路径遍历风险应从应用设计、代码实现与运行环境三个层面推进：

1. **架构层彻底解耦（最有效）**：避免把任何用户输入直接传入文件系统 API。优先使用对象存储（如 S3/OSS 预签名链接）或数据库元数据表，对外仅暴露不可预测的随机 ID（UUID），由服务端依据内部映射读取受控文件。
2. **代码层双保险校验**：若受历史架构限制必须接收文件名，必须同时落地**严格字符白名单**（只允许预期字符集，拒绝一切路径分隔符、相对段与空字节）与**规范化后的目录包含验证**（解析软链接后确认真实路径严格位于基础目录内部），并对错误响应保持泛化，不回显磁盘绝对路径。
3. **系统与容器层最小权限**：Web 服务进程应以非特权独立账号运行，将静态资源目录以只读（`ro`）方式挂载至独立容器或受限文件系统命名空间内，即使应用层出现逻辑疏漏，也能把敏感配置文件与主机系统目录隔离在进程可见范围之外。

### 4.2 使用 Burp Suite 开展合规路径边界排查

对应 PortSwigger 官网 **Find path traversal vulnerabilities using Burp Suite** 小节，在获得明确书面授权的安全评估或 PortSwigger 官方靶场环境中，可以通过一套标准化的 Burp Suite 排查流程系统定位并验证文件边界问题：

1. **Proxy + Target / Site Map 测绘文件读取面**：
   - 配置浏览器流量经过 **Burp Proxy**，完整浏览目标应用的商品图片加载、头像预览、合同/报表下载、导出模板与多语言切换功能。
   - 在 **Target -> Site Map** 或 **Proxy -> HTTP history** 中使用过滤器筛选携带文件类命名特征的参数（例如 `filename`、`file`、`path`、`doc`、`template`、`image`、`page`），同时留意响应头包含 `Content-Disposition: attachment` 或静态二进制 `Content-Type` 的端点。
2. **Repeater 与 Inspector 精细化边界与编码复核**：
   - 将可疑文件读取请求发送至 **Burp Repeater**（`Ctrl+R` / `Cmd+R`），不要急于盲目试探，先建立基准响应对照（正常文件 `200 OK` vs 不存在的合法格式文件名 `404/400`）。
   - 利用右侧 **Inspector** 面板观察并精确控制参数的单次或双重 URL 编码（如 `%2e%2e%2f`、`%252e%252e%252f`），逐一核验应用是否对路径分隔符、嵌套替换、起始目录前缀或文件后缀边界采取了统一规范化拦截，通过对比状态码、响应字节长度与报错文案确认是否存在表层过滤漏洞。
3. **Burp Scanner 自动化排查隐藏文件参数（Professional 版）**：
   - 大型 Web 应用的文件路径参数往往不仅出现在 URL 查询串中，还可能隐蔽在 JSON 请求体字段、Cookie（如主题/语言模板名）或自定义请求头里。在严格划定授权 **Target Scope** 后，可借助 **Burp Scanner** 自动化审计整站输入点，系统覆盖常规相对遍历、绝对路径、编码变形与后缀截断场景，再结合后端白盒代码审计定位 `open`/`readFile`/`FileInputStream` 汇聚点完成彻底修复。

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

### 练习 3：解析链路审计——拆解非递归替换、双重 URL 编码与空字节截断

某历史遗留图片接口的请求链路如下：
1. 前置反向代理对查询参数 `file` 做一次 URL 解码，若结果中不包含字面量 `../` 则放行；
2. 后端应用接收到参数后，先手动调用一次 `urllib.parse.unquote(file)`，再执行单次清理 `file = file.replace("../", "")`，随后检查 `file.endswith(".png")`，最后交给一个封装了底层 C `fopen()` 的本地扩展读取文件。

请分析这条看似有“网关拦截 + 清理 + 后缀校验”三道检查的链路，为何在面对 **双重 URL 编码**、**嵌套序列** 与 **空字节 `%00`** 时仍可能逐一失效，并给出统一在汇聚点彻底根治的修复方案。

<details>
<summary>点击查看参考答案与解析</summary>

1. **三处表层防线的逐层失效机理**：
   - **网关解码不一致（双重 URL 编码）**：若输入为 `%252e%252e%252f` 变形，反向代理单次解码后仅还原为 `%2e%2e%2f`（不含字面 `../`），网关误判合法而放行；进入后端应用后再经历第二次 `unquote()`，便被完整还原为 `../`。
   - **非递归单次清理失效（嵌套序列）**：即使不含双重编码，输入 `....//` 经过单次 `replace("../", "")` 删去中间 `../` 后，外侧残留的 `..` 与 `/` 会立即拼合出新的 `../`。
   - **后缀校验被底层 C 接口截断（空字节 `%00`）**：高层字符串按长度检查 `endswith(".png")` 时对包含 `\x00.png` 的字符串返回 `True`，但传给底层 C `fopen(const char *)` 时，C 字符串在第一个 `0x00` 处即被终止，`.png` 后缀彻底被截断丢弃。
2. **根治修复方案**：
   - **取消跨层重复解码**：禁止在后端业务代码中对已由框架解码的参数再次执行 `unquote`；
   - **在文件访问汇聚点统一校验**：最优方案改为间接资源 ID 映射；若必须接收文件名，则改用纯白名单正则（拒绝 `/`、`\`、`..` 与 `\x00` 控制字符）+ `os.path.realpath` 规范化 + `os.path.commonpath` 目录包含断言，并用现代标准库文件 API 替换存在空字节截断风险的旧式 C 扩展。

</details>

<!-- NEXT_STEP_NAV_START -->
---

> ⬅️ 上一课：[操作系统命令注入原理解析与安全防御](./04-os-command-injection.md) ｜ 📖 [本课目录](./README.md) ｜ ➡️ 下一课：[信息泄露漏洞与数据暴露面治理](./08-information-disclosure.md)
