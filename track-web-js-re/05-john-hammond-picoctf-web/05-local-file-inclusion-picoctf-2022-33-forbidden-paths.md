# 路径遍历与本地文件包含原理、流量观测与防御（Local File Inclusion — PicoCTF 2022 #33 'forbidden-paths'）

> 📍 **当前位置**：[首页](../../README.md) › [🧭 通关向导](../../LEARNING-PATH.md) › [补充支线](../README.md) › [W.4 Web 逆向与安全题解入门（PicoCTF Web）](./README.md) › 第 5 / 10 课

> | 项目 | 内容 |
> | :--- | :--- |
> | **所属阶段** | [补充支线：Web / JavaScript 逆向方向](../README.md) |
> | **所属课程** | [W.5 Web 安全与逆向题解入门 — John Hammond PicoCTF 2022 Web](./README.md)（第 5 / 10 课） |
> | **原视频 / 课程直达** | [Local File Inclusion (PicoCTF 2022 #33 'forbidden-paths') — John Hammond (YouTube)](https://www.youtube.com/watch?v=dwuC2TpzJ7k&list=PL1H1sBF1VAKXlstTqPdp9L-CfyGoAu80J&index=5) |
> | **时长 / 章节范围** | 5:52（涵盖路径遍历与本地文件包含概念、前导斜杠过滤机制失效原理、HTTP 表单提交观测与目录边界防御） |
> | **前置知识** | 完成 [04 Search Across Web Elements](./04-search-across-web-elements-picoctf-22-search-source.md)，熟悉 Linux 基础目录结构、HTTP GET/POST 请求格式与 Chrome DevTools `Network` 面板 |
> | **资料溯源与严谨度标注** | 基于本集原视频元数据与对应核心逆向技术原理编写，原样本逐帧细节与偏移请对照原视频；文内路径规范化审计脚本与本地文档阅读实验服务均在 Python 3.12 本地隔离环境实测复现 |

---

## 本节学习目标

学完本课，你将能够：

1. 准确区分 **路径遍历（Path Traversal）** 与严格意义上的 **本地文件包含（Local File Inclusion, LFI）**，理解二者在服务端文件读取与代码执行语义上的本质差异。
2. 从操作系统虚拟文件系统（VFS）的视角，彻底理解 **绝对路径（Absolute Path）**、**相对路径（Relative Path）** 与目录层级规范化机理，看穿“仅过滤绝对路径或单次替换字符”等黑名单思路为何必然存在边界缺陷。
3. 熟练运用 **Chrome DevTools `Network` 面板** 与命令行 HTTP 客户端观测文件读取表单的请求载荷，快速判定校验逻辑位于前端浏览器还是后端服务器。
4. 掌握服务端文件系统访问的 **纵深防御工程规范**：基于静态白名单 ID 查表、规范化路径后的根目录归属断言（`Path.resolve()` + `is_relative_to()`）、拒绝符号链接以及操作系统最小权限隔离。

---

## 核心英文术语对照表

| 英文术语 | 中文含义 | 本课核心理解 |
| :--- | :--- | :--- |
| **Local File Inclusion (LFI)** | 本地文件包含 | 服务端程序接收可控参数并将其拼入本地文件包含/加载逻辑（如 PHP `include`/`require` 或模板引擎），导致非预期本地文件被读取甚至被解释执行的安全缺陷 |
| **Path Traversal / Directory Traversal** | 路径遍历 / 目录穿越 | 应用程序未能将用户输入的文件路径限制在预定文档根目录内，导致通过相对路径片段越界访问父目录或系统其他路径的文件 |
| **Absolute Path** | 绝对路径 | 从文件系统根目录出发的完整路径（Linux/macOS 以 `/` 开头，Windows 以盘符如 `C:\` 开头），不依赖当前工作目录 |
| **Relative Path** | 相对路径 | 相对于当前工作目录或应用基准目录定位目标的路径表达式，借助 `.`（当前目录）与 `..`（上级目录）在目录树中上下移动 |
| **Document Root / Web Root** | 文档根目录 / 网站根目录 | Web 服务器或后端应用对外公开提供静态/文本资源的受控起始目录（例如 `/srv/webapp/public`），正常访问必须严格限制在该边界内 |
| **Path Canonicalization** | 路径规范化 | 由操作系统或标准库消解路径中所有冗余分隔符、`.`、`..` 以及符号链接，将其还原为唯一真实物理路径的过程（如 POSIX `realpath` / Python `Path.resolve()`） |
| **Blacklist Filtering** | 黑名单过滤 | 试图枚举并拦截已知危险字符或前缀（如仅拒绝 `/` 开头或替换特定子串）的防御方式；因路径表示存在多种等价形式，黑名单极易被遗漏或绕过 |
| **Allowlist Mapping** | 白名单映射 | 将客户端传入的受限标识符（如文档 ID）通过静态字典映射为固定文件名，彻底切断不可信输入与文件系统 API 的直接接触 |
| **Symbolic Link (Symlink)** | 符号链接 / 软链接 | 文件系统中指向另一路径的特殊快捷方式文件；即便链接文件位于公开目录内，规范化解析后仍可能指向受保护的外部目录 |
| **Form URL-Encoded Payload** | 表单 URL 编码载荷 | HTML `<form method="POST">` 默认采用的请求体格式（`application/x-www-form-urlencoded`），键值对以 `&` 分隔并对特殊字符执行百分号编码 |
| **Defense in Depth** | 纵深防御 | 在应用代码白名单校验之外，叠加运行时配置约束（如 `open_basedir`）与操作系统最小权限/容器只读挂载等多层防护机制 |

---

## 一、从“禁止绝对路径”说起：LFI 与路径遍历的本质辨析

在前四课里，我们的关注点主要停留在**浏览器客户端**——查看 HTML 源码、CSS 样式、外链 JavaScript 以及前端硬编码校验。从本课（对应 John Hammond 的 PicoCTF 2022 `#33 'forbidden-paths'` 主题）开始，视角正式跨过 HTTP 协议边界，进入**服务端资源访问与安全边界审计**。

在许多 Web 文档查看器、报告下载接口或知识库系统中，前端往往提供一个文本框或下拉菜单，允许用户指定要读取的文件名，再通过 HTTP 请求提交给后端。如果服务端为了图省事，直接把用户传入的文件名拼到某个本地目录后去读盘，却仅仅做了一条“禁止绝对路径”的浅层拦截，就会引出 Web 安全中最经典的一类服务端边界问题。

初学者常把 **路径遍历（Path Traversal）** 与 **本地文件包含（Local File Inclusion, LFI）** 混为一谈（许多入门级 CTF 题目标签也会将二者统称为 LFI）。但在严谨的软件安全与代码审计视角下，必须清晰区分它们的**服务端执行语义**：

| 缺陷类别 | 典型服务端 API 形态 | 服务端执行行为 | 潜在安全影响 |
| :--- | :--- | :--- | :--- |
| **路径遍历 / 任意文件读取（Path Traversal）** | Python `open()`、Node.js `fs.readFile()`、PHP `file_get_contents()` / `readfile()` | 仅按字节读取目标文件内容并原样回显或下载 | 敏感配置泄露、源码泄露、凭据或密钥暴露 |
| **本地文件包含（Local File Inclusion, LFI）** | PHP `include()` / `require()`、JSP `<jsp:include>`、动态模板加载 | 不仅读取本地文件，还会交由**解释器或模板引擎解析执行** | 除文件读取外，若可控本地文件包含可执行脚本标记，可能升级为服务端代码执行 |
| **远程文件包含（Remote File Inclusion, RFI）** | PHP 开启 `allow_url_include=On` 时的 `include($url)` | 允许直接通过 HTTP/FTP 等协议加载外部主机文件 | 极高危远程代码执行（现代运行环境默认禁用） |

> [!TIP]
> **逆向与接口分析视角衔接**：在审计陌生 Web 应用或抓包观察未知 API 时，只要在 URL 查询参数或 POST 表单体里看到 `file`、`filename`、`path`、`doc`、`template`、`page`、`lang`、`include` 等参数名，就应该立即在脑中建立“**服务端文件访问映射假设**”：服务端究竟是用数据库主键查记录，还是把该字符串直接送进了底层文件系统 API？通过观察错误响应（如返回“文件不存在”或“非法路径”提示）与 HTTP 状态码变化，往往能快速判断后端的实现范式。

---

## 二、POSIX 路径解析机理：为什么“只拦截前导斜杠”会失效？

在类 Unix（Linux / macOS）操作系统中，应用程序对文件的每一次打开请求最终都会经由标准库进入内核的 **虚拟文件系统（VFS, Virtual File System）** 进行路径解析。理解下面两条 POSIX 路径解析基础规则，就能瞬间看穿 `'forbidden-paths'` 类场景的核心机理：

1. **绝对路径（Absolute Path）**：以根目录 `/` 开头（例如 `/srv/webapp/public/welcome.txt`）。内核直接从根挂载点 `/` 逐级向下查找，完全忽略进程当前工作目录。
2. **相对路径（Relative Path）**：不以 `/` 开头，内核会从**当前工作目录**（或应用程序拼接的基准目录）开始逐级解析。其中两个由文件系统原生定义的特殊目录项具有固定语义：
   - `.`：代表**当前目录**本身；
   - `..`：代表**当前目录的父目录**（向上回退一级）。

假设某 Web 文档服务的公开目录结构如下：

```text
/                                  <-- 文件系统根
└── srv/
    └── webapp/                    <-- 应用部署目录（不应被公开访问）
        ├── config.env             <-- 受保护的内部配置
        ├── outside_boundary.txt   <-- 公开目录之外的边界文件
        └── public/                <-- Document Root（仅允许访问此目录内文件）
            ├── welcome.txt        <-- 合法公开文件
            └── syllabus.txt       <-- 合法公开文件
```

现在，设想一位开发者为了防止用户读取系统敏感文件，写出了看似合理却存在严重逻辑盲区的**黑名单防御**：

> “只要用户输入不以 `/` 开头，就不能访问根路径下的其他文件了吧？”

这种直觉为什么彻底失效？因为服务端程序在收到非 `/` 开头的相对路径后，会将其与 `Document Root` 拼接成完整路径再交给操作系统打开。当输入中出现若干级父目录回退片段时，操作系统在底层规范化路径的过程中会逐层向上抵消基准目录的层级：

```text
字符串拼接结果：  /srv/webapp/public/ + ../outside_boundary.txt
                      │      │       │   │
OS VFS 逐级消解： /srv/webapp/ [public 与 .. 相互抵消] /outside_boundary.txt
                      │
最终真实物理路径：/srv/webapp/outside_boundary.txt   <-- 已完全逃逸出 public/ 边界！
```

下面这张流程图清晰展示了“脆弱黑名单路径”与“规范化边界断言防御”的分叉点：

```mermaid
flowchart TD
    A["客户端提交 HTTP 请求中的 filename 参数"] --> B{"服务端防御模型分叉"}
    B -- "反面模式：仅检查是否以斜杠开头" --> C["直接拼接基准目录与用户输入"]
    C --> D["操作系统 VFS 解析父目录相对片段"]
    D --> E["真实路径逃逸出 Document Root 边界"]
    B -- "防御模式：白名单校验加路径规范化" --> F["严格字符白名单与符号链接拦截"]
    F --> G["调用 realpath 或 Path.resolve 还原物理路径"]
    G --> H{"断言物理路径位于 Document Root 内部"}
    H -- "是：在安全边界内" --> I["安全读取公开文件并返回 200 OK"]
    H -- "否：检测到越界或非法格式" --> J["记录审计日志并拒绝请求 返回 403 Forbidden"]
```

### 除了“仅拦截绝对路径”，还有哪些常见脆弱黑名单反模式？

在真实代码审计中，开发者还经常陷入另外四类“看似修复实则留洞”的陷阱：

1. **单次非递归字符串删除**：例如简单地写 `filename = filename.replace("../", "")`。如果输入被构造为嵌套形态，单次替换清除内层字符后，左右残余字符会自动重新拼合出新的父目录片段。
2. **多层解码顺序错位**：反向代理（如 Nginx）或 WAF 与后端应用框架对 URL 百分号编码（如 `%2e`、`%2f`）的解码次数不一致时，前端网关看到的只是普通字符，后端二次解码后才还原为路径分隔符。
3. **跨平台分隔符差异**：在 Windows 环境下，反斜杠 `\` 与正斜杠 `/` 均可能被文件系统解释为目录分隔符，仅过滤 `/` 会留下遗漏。
4. **公开目录内暗藏符号链接（Symlink）**：即便传入的文件名完全不含任何 `.` 或 `/`（例如 `report.txt`），如果该文件本身是指向根目录之外的软链接，未禁用符号链接的服务端依然会顺着链接读出边界外的数据。

> [!WARNING]
> **Python `os.path.join` 的隐蔽陷阱与安全合规底线**：
> 1. **标准库行为坑点**：在 Python 中，若执行 `os.path.join("/srv/webapp/public", "/etc/hostname")`，一旦后面的参数以 `/` 开头，`os.path.join` 会**直接丢弃前面所有的基准目录参数**，返回 `"/etc/hostname"`！因此在 Python 中绝不能以为调用了 `os.path.join` 就天然把文件锁死在第一个目录内。
> 2. **法律与安全边界**：路径遍历与文件包含验证仅可在**你本人搭建的本地测试环境**或**明确授权的 CTF/靶场平台**中开展；严禁对任何未获书面授权的线上系统尝试越界路径探测。

---

## 三、浏览器与协议层观测：用 DevTools Network 透视文件表单交互

在面对一个未知 Web 页面时，不要盲目猜测后端怎么处理输入，而是按照逆向工程与协议分析的标准工作流，先通过 **Chrome DevTools** 完整还原前后端交互细节：

### 第一步：检查页面表单与前端校验边界（`Elements` & `Sources`）

打开 DevTools 的 `Elements` 面板，定位文档读取表单 `<form>`：
- 观察 `method` 属性（`GET` 还是 `POST`）与 `action` 目标端点（如 `/read`）；
- 观察 `<input>` 标签是否存在 `pattern`、`maxlength` 或客户端 `onsubmit` JavaScript 事件监听；
- 在 `Sources` 面板右侧展开 **Event Listener Breakpoints → Control → `submit`**，点击提交按钮后如果代码断在某段前端 JS 校验函数里，说明前端做了拦截。

> [!TIP]
> **逆向视角衔接（区分客户端校验与服务端校验）**：在 Web 安全审计中，**一切运行在浏览器里的 HTML 属性与 JavaScript 校验都只属于用户体验层（UX），而非安全边界**。因为任何 HTTP 客户端（如 `curl`、Python `urllib`/`requests` 或 DevTools 的 `Copy as fetch`）都可以完全跳过页面表单与前端脚本，直接向后端接口发送原始 HTTP 报文。因此审计的真正核心永远是观察**后端对原始 HTTP 请求的真实响应**。

### 第二步：在 `Network` 面板抓取真实 HTTP 请求与响应

勾选 `Preserve log`（防止页面表单提交跳转后清空记录），输入合法文件名 `welcome.txt` 并点击提交，选中 `POST /read` 记录查看：

```http
POST /read HTTP/1.1
Host: 127.0.0.1:8085
Content-Type: application/x-www-form-urlencoded
Content-Length: 20

filename=welcome.txt
```

服务端安全校验通过后返回的响应报文如下：

```http
HTTP/1.1 200 OK
Content-Type: text/html; charset=utf-8
Content-Length: 109

<h3>读取成功：welcome.txt</h3><pre>Hello! 这是本地受控文档目录中的欢迎文件。</pre>
```

在 `Network` 面板中重点核对三栏信息：
1. **Headers → Request Headers / General**：确认请求方法、目标路径、状态码（`200` / `403` / `404` / `500`）与 `Content-Type`；
2. **Payload → Form Data**：确认表单字段精确名称（如 `filename`）以及浏览器是否自动对特殊字符执行了 URL 编码（点击 `view source` 查看编码前后的原始文本）；
3. **Response**：对照后端回显的报错提示或内容，分析服务端是“格式校验拒绝”“路径不存在”还是“成功读取并渲染”。

---

## 四、本地可复现教学实验：路径规范化审计与安全文档阅读服务

为了彻底吃透“黑名单为何失效”以及“规范化边界断言 + 白名单映射如何根治问题”，我们在本地用 Python 3 标准库搭建两个**零外部依赖、完全隔离在临时沙箱目录中**的教学实验（不涉及任何真实系统敏感文件）。

### 实验 1：三种路径解析策略的安全性对比审计（`path_boundary_lab.py`）

将下面代码保存为 `/tmp/path_boundary_lab.py` 并运行，观察“仅拦截前导斜杠”“严格规范化边界校验”与“静态白名单映射”在同一组测试用例下的行为差异：

```python
import os
import re
import tempfile
from pathlib import Path

# 仅允许字母、数字、下划线、连字符以及 .txt 后缀的严格文件名白名单正则
SAFE_NAME_PATTERN = re.compile(r"^[A-Za-z0-9_-]+\.txt$")

# 黄金标准：静态资源 ID 到实际文件的白名单映射表（用户输入永不直接拼入路径）
ALLOWED_DOCS = {
    "welcome": "welcome.txt",
    "syllabus": "syllabus.txt",
}


def setup_lab_sandbox(root: Path) -> Path:
    """在临时目录中构造隔离的本地教学沙箱，不含任何真实系统敏感文件。"""
    public_dir = root / "public"
    public_dir.mkdir(parents=True, exist_ok=True)
    # 公开目录内允许访问的教学文档
    (public_dir / "welcome.txt").write_text(
        "公开文档：欢迎学习路径规范化防御实验。", encoding="utf-8"
    )
    (public_dir / "syllabus.txt").write_text(
        "公开文档：理解绝对路径、相对路径与目录边界隔离。", encoding="utf-8"
    )
    # 公开目录之外的模拟边界标记文件（代表服务端不应暴露的父级目录资源）
    (root / "outside_boundary.txt").write_text(
        "BOUNDARY_MARKER: 该文件位于公开目录之外，严禁对外暴露。", encoding="utf-8"
    )
    return public_dir


def naive_blacklist_resolve(public_dir: Path, user_input: str) -> tuple[bool, Path | None, str]:
    """[反面教学示例] 仅拦截前导斜杠的黑名单写法：无法阻挡相对父目录逃逸。"""
    if user_input.startswith("/") or user_input.startswith("\\"):
        return False, None, "被前导斜杠黑名单拦截"
    # 危险做法：直接将未经规范化与边界校验的用户输入拼接到公开目录之后
    joined_path = Path(os.path.join(str(public_dir), user_input))
    resolved_path = joined_path.resolve()
    return True, resolved_path, "通过黑名单校验（存在越界风险）"


def secure_canonical_resolve(public_dir: Path, user_input: str) -> tuple[bool, Path | None, str]:
    """[防御方案 A] 严格文件名校验 + 规范化路径解析 + 根目录归属断言。"""
    # 第 1 层：拒绝空值、空字节以及任何不符合白名单字符集的文件名
    if not user_input or "\x00" in user_input or not SAFE_NAME_PATTERN.fullmatch(user_input):
        return False, None, "拒绝：文件名不符合安全字符白名单"

    base_resolved = public_dir.resolve()
    candidate = public_dir / user_input

    # 第 2 层：明确拒绝符号链接（防止目录内隐藏指向外部的 symlink）
    if candidate.is_symlink():
        return False, None, "拒绝：不允许访问符号链接"

    # 第 3 层：将目标路径完全规范化（消解所有相对片段与链接），并断言其位于根目录之下
    target_resolved = candidate.resolve()
    if not target_resolved.is_relative_to(base_resolved):
        return False, None, "拒绝：规范化后路径超出公开目录边界"

    if not target_resolved.is_file():
        return False, None, "拒绝：目标普通文件不存在"

    return True, target_resolved, "校验通过（位于安全边界内）"


def secure_allowlist_resolve(public_dir: Path, doc_id: str) -> tuple[bool, Path | None, str]:
    """[防御方案 B - 推荐] 基于静态白名单 ID 查表，彻底切断用户输入与文件系统路径的直接关联。"""
    mapped_filename = ALLOWED_DOCS.get(doc_id)
    if mapped_filename is None:
        return False, None, "拒绝：未在静态白名单中注册的文档标识"
    target_resolved = (public_dir / mapped_filename).resolve()
    return True, target_resolved, f"白名单命中 -> {mapped_filename}"


def run_audit_comparison() -> None:
    """对比三种实现面对合法路径、绝对路径与父目录相对路径时的行为差异。"""
    with tempfile.TemporaryDirectory(prefix="lfi_lab_") as tmp:
        root = Path(tmp)
        public_dir = setup_lab_sandbox(root)
        base_resolved = public_dir.resolve()

        test_cases = [
            ("合法普通文件", "welcome.txt"),
            ("绝对路径输入", "/outside_boundary.txt"),
            ("父目录相对路径", "../outside_boundary.txt"),
        ]

        print(f"沙箱公开根目录: {base_resolved}\n")
        for label, sample_input in test_cases:
            print(f"=== 测试用例：{label} (输入: {sample_input!r}) ===")
            ok1, path1, msg1 = naive_blacklist_resolve(public_dir, sample_input)
            in_bounds = path1.is_relative_to(base_resolved) if path1 else True
            print(f"  [仅拦截前导斜杠] 允许={str(ok1):<5} 边界内={str(in_bounds):<5} 说明={msg1}")
            if path1 and not in_bounds:
                print(f"    -> 审计告警：OS 规范化路径已逃逸出公开目录！目标={path1.name}")

            ok2, _, msg2 = secure_canonical_resolve(public_dir, sample_input)
            print(f"  [规范化边界校验] 允许={str(ok2):<5} 说明={msg2}")

        print("\n=== 静态白名单映射模式测试 ===")
        for doc_id in ("welcome", "../outside_boundary.txt"):
            ok3, _, msg3 = secure_allowlist_resolve(public_dir, doc_id)
            print(f"  [白名单 ID 映射] 输入={doc_id!r:<26} 允许={str(ok3):<5} 说明={msg3}")


if __name__ == "__main__":
    run_audit_comparison()
```

运行结果（Python 3.12 本地实测）：

```text
$ python3 /tmp/path_boundary_lab.py
沙箱公开根目录: /tmp/lfi_lab_mamzxqff/public

=== 测试用例：合法普通文件 (输入: 'welcome.txt') ===
  [仅拦截前导斜杠] 允许=True  边界内=True  说明=通过黑名单校验（存在越界风险）
  [规范化边界校验] 允许=True  说明=校验通过（位于安全边界内）
=== 测试用例：绝对路径输入 (输入: '/outside_boundary.txt') ===
  [仅拦截前导斜杠] 允许=False 边界内=True  说明=被前导斜杠黑名单拦截
  [规范化边界校验] 允许=False 说明=拒绝：文件名不符合安全字符白名单
=== 测试用例：父目录相对路径 (输入: '../outside_boundary.txt') ===
  [仅拦截前导斜杠] 允许=True  边界内=False 说明=通过黑名单校验（存在越界风险）
    -> 审计告警：OS 规范化路径已逃逸出公开目录！目标=outside_boundary.txt
  [规范化边界校验] 允许=False 说明=拒绝：文件名不符合安全字符白名单

=== 静态白名单映射模式测试 ===
  [白名单 ID 映射] 输入='welcome'                  允许=True  说明=白名单命中 -> welcome.txt
  [白名单 ID 映射] 输入='../outside_boundary.txt'  允许=False 说明=拒绝：未在静态白名单中注册的文档标识
```

### 实验 2：启动本地防御版文档阅读服务并在浏览器/命令行抓包验证（`local_doc_viewer.py`）

如果你想亲自用 Chrome DevTools `Network` 面板观察真实 `POST /read` 表单请求与 `403 Forbidden` 防御拦截，可以运行下面这个仅监听本机回环地址 `127.0.0.1:8085` 的教学服务（程序退出时会自动清理临时目录）：

```python
import html
import re
import shutil
import tempfile
import urllib.parse
from http.server import BaseHTTPRequestHandler, HTTPServer
from pathlib import Path

# 仅允许安全文档文件名（字母、数字、下划线、短横线 + .txt）
SAFE_DOC_RE = re.compile(r"^[A-Za-z0-9_-]+\.txt$")

# 在临时目录初始化本地公开文档目录
LAB_ROOT = Path(tempfile.mkdtemp(prefix="doc_viewer_lab_"))
PUBLIC_DIR = LAB_ROOT / "public"
PUBLIC_DIR.mkdir(parents=True, exist_ok=True)
(PUBLIC_DIR / "welcome.txt").write_text(
    "Hello! 这是本地受控文档目录中的欢迎文件。", encoding="utf-8"
)
(PUBLIC_DIR / "notes.txt").write_text(
    "安全原则：永远不要直接信任来自 HTTP 表单的文件路径。", encoding="utf-8"
)


class SafeDocHandler(BaseHTTPRequestHandler):
    """演示带严格规范化路径边界检查的本地文档阅读服务。"""

    def _send_html(self, status: int, body: str) -> None:
        raw = body.encode("utf-8")
        self.send_response(status)
        self.send_header("Content-Type", "text/html; charset=utf-8")
        self.send_header("Content-Length", str(len(raw)))
        self.end_headers()
        self.wfile.write(raw)

    def do_GET(self) -> None:
        # 返回极简表单页面，方便在浏览器 DevTools Network 面板观察 POST 提交流程
        page = """<!doctype html>
<html lang="zh-CN"><head><meta charset="utf-8"><title>安全文档阅读器实验</title></head>
<body>
  <h2>本地文档阅读器（防御版）</h2>
  <p>可读取公开文件：<code>welcome.txt</code>、<code>notes.txt</code></p>
  <form method="POST" action="/read">
    <label>文件名：<input type="text" name="filename" value="welcome.txt" /></label>
    <button type="submit">读取文档</button>
  </form>
</body></html>"""
        self._send_html(200, page)

    def do_POST(self) -> None:
        if self.path != "/read":
            self._send_html(404, "<h1>404 Not Found</h1>")
            return

        # 读取并解析 application/x-www-form-urlencoded 请求体
        length = int(self.headers.get("Content-Length", "0"))
        raw_body = self.rfile.read(length).decode("utf-8", errors="replace")
        form = urllib.parse.parse_qs(raw_body)
        filename = form.get("filename", [""])[0]

        # 防御第 1 步：严格正则白名单检查
        if not SAFE_DOC_RE.fullmatch(filename):
            self._send_html(
                403, f"<h3>403 Forbidden</h3><p>非法文件名格式：{html.escape(filename)}</p>"
            )
            return

        # 防御第 2 步：路径规范化与根目录归属断言
        base = PUBLIC_DIR.resolve()
        candidate = PUBLIC_DIR / filename
        target = candidate.resolve()
        if candidate.is_symlink() or not target.is_relative_to(base) or not target.is_file():
            self._send_html(403, "<h3>403 Forbidden</h3><p>路径越界或目标文件不可访问。</p>")
            return

        content = target.read_text(encoding="utf-8")
        # 注意对输出内容也做 HTML 转义，避免文本内含标签时引发 XSS
        self._send_html(
            200,
            f"<h3>读取成功：{html.escape(filename)}</h3><pre>{html.escape(content)}</pre>",
        )


if __name__ == "__main__":
    server = HTTPServer(("127.0.0.1", 8085), SafeDocHandler)
    print(f"本地实验服务已启动：http://127.0.0.1:8085/ （文档根目录：{PUBLIC_DIR}）")
    try:
        server.serve_forever()
    except KeyboardInterrupt:
        print("\n服务已安全停止。")
    finally:
        # 退出时自动清理临时实验目录
        shutil.rmtree(LAB_ROOT, ignore_errors=True)
```

在另一个终端用 `curl` 验证合法请求与越界拦截输出（本地实测）：

```bash
# 1. 发送合法文件名：返回 200 OK 与文档内容
$ curl -i -s -X POST -d "filename=welcome.txt" http://127.0.0.1:8085/read
HTTP/1.0 200 OK
Content-Type: text/html; charset=utf-8
...
<h3>读取成功：welcome.txt</h3><pre>Hello! 这是本地受控文档目录中的欢迎文件。</pre>

# 2. 发送越界相对路径：服务端直接返回 403 Forbidden 拒绝
$ curl -i -s -X POST -d "filename=../outside.txt" http://127.0.0.1:8085/read
HTTP/1.0 403 Forbidden
Content-Type: text/html; charset=utf-8
...
<h3>403 Forbidden</h3><p>非法文件名格式：../outside.txt</p>
```

---

## 五、服务端纵深防御与安全架构清单

在生产级工程中，彻底杜绝路径遍历与本地文件包含绝不能押宝于单一过滤规则，而应当建立**从应用接口到操作系统内核的纵深防御体系**：

| 防御层级 | 核心工程措施 | 解决的根本风险 |
| :--- | :--- | :--- |
| **架构层（最优先）** | 使用无语义资源标识（如数据库主键 UUID、静态字典键名）代替真实文件名传递 | 彻底消除用户输入进入文件系统 API 的数据流 |
| **应用校验层** | 先执行严格字符白名单校验，再对拼接路径做 `Path.resolve()` / `fs.realpathSync()` 规范化，最后使用 `is_relative_to()` 或 `os.path.commonpath()` 断言归属根目录，并显式拒绝符号链接 | 阻断相对路径回退、多重编码绕过、前缀歧义以及目录内软链接逃逸 |
| **运行时配置层** | PHP 配置 `open_basedir` 限制可访问目录并关闭 `allow_url_include`；模板引擎关闭任意磁盘路径动态加载；静态文件交由对象存储（S3/OSS）或专业静态网关托管 | 缩小解释器失控后的影响半径，避免文件读取演变为代码包含执行 |
| **系统与容器层** | Web 进程以非 root 低权限专用账号运行；容器采用只读根文件系统（Read-Only RootFS）；配合 `chroot` / AppArmor / SELinux 策略限制进程文件视图 | 即使业务代码出现未知边界漏洞，进程在内核层也无权读取敏感系统文件或密钥 |

> [!TIP]
> **代码审计高频暗坑：`startswith` 前缀误判陷阱**
> 在审查 Python / Node.js / Java 代码时，经常能见到开发者写出类似 `if str(target.resolve()).startswith("/srv/webapp/public"):` 的校验——这其实藏着一个经典的**兄弟目录前缀 Bug**！
> 如果磁盘上恰好存在一个同级目录 `/srv/webapp/public_backup/secret.txt`，它的完整路径同样以字符串 `"/srv/webapp/public"` 开头，从而顺利通过 `startswith` 检查！
> 正确的做法永远是利用路径对象语义检查目录层级归属：在 Python 3.9+ 中使用 `target.resolve().is_relative_to(base.resolve())`，在旧版 Python 中使用 `os.path.commonpath([base, target]) == base`，在 Node.js 中先 `path.resolve()` 再校验 `target.startsWith(base + path.sep)`。

---

## 课后动手小练习

### 练习 1：代码审计——揪出 `startswith` 前缀校验的隐藏缺陷

某团队的 Node.js 下载接口代码如下，用于限制用户只能下载 `/opt/app/docs` 目录下的报告文件：

```javascript
const path = require("path");
const fs = require("fs");

const DOC_ROOT = path.resolve("/opt/app/docs");

function readReport(reqFilename) {
  const target = path.resolve(DOC_ROOT, reqFilename);
  if (!target.startsWith(DOC_ROOT)) {
    throw new Error("Access denied");
  }
  return fs.readFileSync(target, "utf8");
}
```

假设 `/opt/app/` 下还存在一个仅供内部使用的同级目录 `/opt/app/docs_internal/audit.txt`。
1. 请分析为什么上述 `target.startsWith(DOC_ROOT)` 检查无法阻挡跨向 `docs_internal` 目录的越界访问？
2. 请写出至少两处修复措施，使该 Node.js 函数同时抵御兄弟目录前缀误判与符号链接逃逸。

<details>
<summary>点击查看参考答案与解析</summary>

1. **缺陷根因（兄弟目录前缀误判）**：
   `path.resolve("/opt/app/docs")` 返回的字符串末尾**不带路径分隔符 `/`**，即 `"/opt/app/docs"`。当 `target` 经 `path.resolve` 规范化后变成 `"/opt/app/docs_internal/audit.txt"` 时，从纯字符串匹配角度看，它依然以 `"/opt/app/docs"` 开头，因此 `target.startsWith(DOC_ROOT)` 错误地返回了 `true`，放行了越界读取。

2. **安全修复方案**：
   - 使用 `path.relative()` 或追加目录分隔符 `DOC_ROOT + path.sep` 校验真正的目录层级归属；
   - 使用 `fs.realpathSync()` 解析物理真实路径（消除符号链接指向外部目录的风险），并增加严格文件名白名单校验：

```javascript
const path = require("path");
const fs = require("fs");

const DOC_ROOT = fs.realpathSync("/opt/app/docs");
const SAFE_NAME_RE = /^[A-Za-z0-9_-]+\.txt$/;

function readReportSafe(reqFilename) {
  if (typeof reqFilename !== "string" || !SAFE_NAME_RE.test(reqFilename)) {
    throw new Error("Invalid filename");
  }
  const candidate = path.join(DOC_ROOT, reqFilename);
  // lstatSync 检查候选路径本身是否为符号链接
  if (fs.lstatSync(candidate).isSymbolicLink()) {
    throw new Error("Symlink not allowed");
  }
  const realTarget = fs.realpathSync(candidate);
  // 关键修复：使用 DOC_ROOT + path.sep 确保真实位于 DOC_ROOT 子目录内
  if (!realTarget.startsWith(DOC_ROOT + path.sep)) {
    throw new Error("Access denied");
  }
  return fs.readFileSync(realTarget, "utf8");
}
```

</details>

### 练习 2：剖析“单次替换 + `os.path.join`”双坑写法

观察下面这段存在两处严重缺陷的 Python 伪代码：

```python
import os

BASE_DIR = "/var/www/viewer/files"

def load_text(user_name: str) -> str:
    cleaned = user_name.replace("../", "")
    full_path = os.path.join(BASE_DIR, cleaned)
    with open(full_path, "r", encoding="utf-8") as f:
        return f.read()
```

请在不依赖“猜测”的前提下，从标准库 API 规范与字符串变换机制两个角度，分别指出这段代码的两个安全漏洞，并给出基于白名单映射表的重构方案。

<details>
<summary>点击查看参考答案与解析</summary>

1. **缺陷一：单次 `replace("../", "")` 属于不安全的非递归黑名单清洗**。
   它仅对原始字符串扫描并删除一次固定子串；一方面无法消除嵌套组合在删除后重新拼合出新父目录片段的情况，另一方面也未考虑 Windows 下的反斜杠 `..\` 或符号链接问题。
2. **缺陷二：`os.path.join(BASE_DIR, cleaned)` 遇到以 `/` 开头的绝对路径时会直接丢弃 `BASE_DIR`**。
   由于代码中既没有拦截前导 `/`，又没有规范化检查 `is_relative_to(BASE_DIR)`，只要 `cleaned` 以 `/` 开头，程序就会彻底脱离 `/var/www/viewer/files` 根目录去打开任意可读文件。
3. **基于白名单映射表的重构写法（根治方案）**：

```python
from pathlib import Path

BASE_DIR = Path("/var/www/viewer/files").resolve()
ALLOWED_FILES = {
    "intro": "intro.txt",
    "faq": "faq.txt",
}

def load_text_safe(doc_key: str) -> str:
    filename = ALLOWED_FILES.get(doc_key)
    if filename is None:
        raise PermissionError("未注册的文档标识")
    target = (BASE_DIR / filename).resolve()
    if not target.is_relative_to(BASE_DIR) or not target.is_file():
        raise PermissionError("路径边界校验失败")
    return target.read_text(encoding="utf-8")
```

</details>

### 练习 3：从 Chrome DevTools 判断“前端校验”与“后端校验”

假设你正在审计一个文档阅读页面的提交表单：当你在输入框里输入包含斜杠的字符串并点击提交按钮时，浏览器地址栏毫无变化，页面上方立刻弹出红字提示“不允许输入特殊字符”，且 DevTools 的 `Network` 面板里**没有新增任何网络请求**。
请回答：
1. 这一现象说明该限制逻辑目前部署在哪里？
2. 为什么安全评审绝不能因为页面弹出了红字提示就认定服务端“已修复路径遍历风险”？应当如何做合规的本地验证？

<details>
<summary>点击查看参考答案与解析</summary>

1. **部署位置判定**：
   `Network` 面板未发出任何 HTTP 请求，说明拦截动作完全发生在**浏览器客户端**（通常是 HTML `<input pattern="...">` 原生表单校验或前端 JavaScript `submit` 事件回调阻止了 `event.preventDefault()`）。
2. **为何不能将其视为服务端防御及验证方法**：
   客户端代码与 DOM 属性完全运行在不可信的用户终端环境中，任何脱离页面 UI 的标准 HTTP 客户端（如 `curl`、脚本或重放工具）都能直接向后端表单端点发送原始请求体，完全绕过前端拦截。
   在授权测试环境或本地实验服务中，应当查看 `Network` 中一次合法请求的完整端点、方法与参数名，直接向后端发送边界测试用例（或查阅后端源码与单元测试），确认后端在收到非法输入时是否同样严格返回 `400`/`403` 并执行规范化路径归属断言。

</details>

<!-- NEXT_STEP_NAV_START -->
---

> ⬅️ 上一课：[跨前端资源全局检索与离线镜像审计](./04-search-across-web-elements-picoctf-22-search-source.md) ｜ 📖 [本课目录](./README.md) ｜ ➡️ 下一课：[HTTP Cookie 机制、客户端状态篡改原理与服务端会话防御](./06-http-cookies-picoctf-2022-35-power-cookie.md)
