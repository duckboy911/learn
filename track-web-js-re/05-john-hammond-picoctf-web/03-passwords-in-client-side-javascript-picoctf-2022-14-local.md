# 第 3 课：客户端 JavaScript 硬编码凭据与本地鉴权缺陷剖析（Passwords in Client-Side JavaScript — PicoCTF 2022 #14 'local-authority'）

> 📍 **当前位置**：[首页](../../README.md) › [🧭 通关向导](../../LEARNING-PATH.md) › [补充支线](../README.md) › [W.4 Web 逆向与安全题解入门（PicoCTF Web）](./README.md) › 第 3 / 10 课

> | 项目 | 内容 |
> | :--- | :--- |
> | **所属阶段** | [补充支线：Web / JavaScript 逆向方向](../README.md) |
> | **所属课程** | [W.4 Web 安全与逆向题解入门 — John Hammond PicoCTF 2022 Web](./README.md)（第 3 / 10 课） |
> | **原视频 / 课程直达链接** | [Passwords in Client-Side JavaScript (PicoCTF 2022 #14 'local-authority') — YouTube](https://www.youtube.com/watch?v=QM6pkuR-pSA&list=PL1H1sBF1VAKXlstTqPdp9L-CfyGoAu80J&index=3) |
> | **时长 / 章节范围** | 18:34（客户端认证反模式分析 / 多步登录跳转链路抓包 / 外部 JS 静态审计 / 服务端安全修复） |
> | **前置知识** | HTML 表单提交（`POST`）、JavaScript 条件判断基础、Chrome DevTools Network 与 Sources 面板基础（建议先修 W.1 与 W.2） |
> | **资料溯源与严谨度标注** | 基于本集原视频元数据（John Hammond，PicoCTF 2022 #14 `local-authority`，时长 18:34）与对应核心逆向技术原理编写，原样本逐帧细节与偏移请对照原视频；本文使用等价可复现的本地 Node.js 教学靶场与 Python 离线审计脚本完整演示原理，相关代码均在本地 Linux 环境（Node.js 18 + Python 3.12）实测验证 |

## 本节学习目标

学完本课后，你将能够：

1. 从信任边界（Trust Boundary）视角讲清为什么任何运行在浏览器端的 JavaScript 身份校验逻辑（`local-authority` 反模式）都无法作为安全防线。
2. 识别“首页表单不包含校验脚本，提交后在中间页动态加载外部 JS 并通过隐藏表单二次跳转”的经典多步登录链路。
3. 熟练使用 Chrome DevTools 的 **Network 面板（Preserve log）** 与 **Sources 面板** 捕获登录中间页响应，定位并阅读客户端硬编码凭据逻辑。
4. 编写零依赖的 `curl` / Python 离线静态审计脚本，在不执行不可信脚本的前提下自动提取外部 `<script src>` 并扫描硬编码凭据与隐藏令牌。
5. 掌握蓝队防御与工程修复方案：将凭据校验、加盐口令哈希（`scrypt` + 常量时间比较）和会话签发彻底收回服务端信任边界。

## 核心英文术语对照表

| 英文术语 | 中文含义 | 本课核心理解 |
| :--- | :--- | :--- |
| **Client-Side Authentication** | 客户端认证 / 本地鉴权 | 把账号密码比对或权限判定逻辑放在浏览器端 JavaScript 中执行的典型安全反模式（对应 CWE-602） |
| **Hardcoded Credentials** | 硬编码凭据 | 将明文密码、密钥或固定通行令牌直接写死在源码文件中的严重缺陷（对应 CWE-798） |
| **Trust Boundary** | 信任边界 | 划分“受控可信区域（服务端）”与“用户完全可控区域（浏览器/客户端）”的安全界线 |
| **Hidden Form Input** | 隐藏表单字段 | HTML 中的 `<input type="hidden">`，在页面视觉上不可见，但在源码与网络报文中完全明文可见且可被篡改 |
| **Preserve Log** | 保留网络日志 | Chrome DevTools Network 面板的关键开关，防止页面发生表单提交或重定向跳转时清空上一跳请求记录 |
| **External Script (`<script src>`)** | 外部脚本引用 | HTML 通过 `src` 属性额外加载的 `.js` 文件，往往在提交表单后的中间页才被引入，容易被粗心的审计者遗漏 |
| **Static Offline Analysis** | 离线静态分析 | 仅将目标 HTML/JS 当作纯文本拉取和阅读（配合正则或 AST），绝不在本地宿主机直接 `eval` 执行未知代码 |
| **HTTP POST Form Submission** | HTTP 表单 POST 提交 | 浏览器以 `application/x-www-form-urlencoded` 等格式将登录表单键值提交至服务端指定 `action` 路由 |
| **Password Hashing (`scrypt` / `Argon2`)** | 抗暴力破解口令哈希 | 服务端存储密码的标准方式：结合每用户独立随机盐值（Salt）计算慢哈希，绝不存储或传输明文比对值 |
| **Constant-Time Comparison** | 常量时间比较 | 如 `crypto.timingSafeEqual`，确保比对两个字节序列的耗时与内容无关，防止时序侧信道泄露 |
| **Session Cookie (`HttpOnly`)** | 会话 Cookie | 服务端认证通过后签发的高熵随机凭证，启用 `HttpOnly`、`Secure`、`SameSite` 属性以保护会话状态 |

---

## 一、为什么“本地鉴权（Local Authority）”天生不可信？

在前面两课（`includes` 与 `inspect-html`）中，我们认识了网页源码由 HTML、CSS 与外部 JavaScript 共同组成，且查看页面源码就能发现留在 HTML 注释或静态资源中的线索。到了第 3 课 `local-authority`，场景进一步贴近真实 Web 应用——页面上出现了一个**登录表单（Login Form）**。

许多入门开发者在写第一个登录页面时，常会陷入一个危险的直觉误区：“只要我在 JavaScript 里写一个 `if (username === ... && password === ...)` 函数，输入不对就不让页面跳转，普通用户看不到后台页面，岂不是就安全了？”

这种把安全判定权交给浏览器本地执行的设计，正是本课英文原题 `local-authority` 所讽刺的核心缺陷：**本地权威（客户端说了算）**。

从计算机系统安全架构的角度看，浏览器与服务器之间横亘着一条不可逾越的 **信任边界（Trust Boundary）**：

```mermaid
sequenceDiagram
    participant U as 浏览器 (不可信客户端)
    participant S as Web 服务端 (可信边界)

    Note over U,S: 错误架构：客户端 JS 本地鉴权 (Local Authority)
    U->>S: 1. POST /login 提交表单账号密码
    S-->>U: 2. 返回中间页 HTML 并引入 /static/auth_guard.js
    U->>S: 3. GET /static/auth_guard.js (含硬编码凭据)
    S-->>U: 4. 下发完整明文校验代码给浏览器
    Note over U: 审计者可直接阅读 JS 源码获取凭据或令牌
    U->>S: 5. 自动提交隐藏表单 POST /portal (携带静态令牌)
    S-->>U: 6. 仅凭前端令牌放行受保护页面
```

对照安全架构，真正合规的身份认证流程必须严格将秘密与判定留在服务端：

```mermaid
sequenceDiagram
    participant U as 浏览器 (不可信客户端)
    participant S as Web 服务端 (可信边界)

    Note over U,S: 正确架构：服务端鉴权与会话管理
    U->>S: 1. HTTPS POST /login 提交账号密码
    Note over S: 2. 查询用户盐值，计算 scrypt/Argon2 哈希并常量时间比对
    S-->>U: 3. 校验通过后签发高熵随机 Session Cookie (HttpOnly)
    U->>S: 4. GET /portal 自动携带 Session Cookie
    Note over S: 5. 服务端核验 Session 有效性及权限
    S-->>U: 6. 返回受保护资源
```

两张图的核心差异一句话就能总结：**凡是浏览器要执行的代码，服务端就必须先把它完整送到用户的内存里**。一旦字节离开服务器穿过网络进入浏览器，客户端就拥有了对这些 HTML、CSS、JavaScript 的绝对读取权与修改权——不仅可以直接阅读源码里的密码，甚至可以直接在控制台改写判断函数（例如让 `checkPassword` 永远返回 `true`），或者绕过登录页直接构造下一步请求。

> [!TIP]
> **逆向视角衔接：客户端校验不只是 Web 独有的问题**
> 在二进制逆向、移动 App（Android/iOS）逆向、Electron 桌面端逆向以及小程序分析中，“本地鉴权”是最常见的一类架构缺陷。无论是前端里的 `if (pass === "...")`、桌面端里的本地注册码校验函数，还是把付费开关藏在前端 JSON 状态里，逆向分析的第一步都是画清**信任边界**：确认关键校验逻辑是在“本地客户端”还是在“远端服务端”执行。前端校验只能用于优化用户体验（例如提示“密码不能为空”或“邮箱格式错误”），绝不能充当访问控制边界。

---

## 二、零依赖搭建等价教学靶场：还原多步登录与客户端 JS 校验链路

很多初学者在练习类似 `local-authority` 的登录审计题时，常会遇到一个令人困惑的现象：
> “我打开首页右键查看源代码（View Page Source），翻遍了整个 HTML，根本没有看到任何 `<script>` 标签，也没有任何密码呀！”

为什么会这样？因为在经典的多步登录模型中，**校验脚本并不在首页，而是在表单提交后服务端返回的“中间响应页面”里！** 整个交互链路通常包含三步：

1. **登录首页（`GET /`）**：仅包含一个干净的 `<form method="POST" action="/login">` 表单，没有任何敏感线索。
2. **登录处理中间页（`POST /login`）**：提交任意用户名和密码后，服务端返回一个新的 HTML 文档。这个中间页通过 `<script src="/static/auth_guard.js"></script>` 引入外部校验脚本，并将用户刚提交的账号密码传给前端 JS 函数。若前端函数判定通过，页面就会给一个隐藏表单 `<form action="/portal" hidden>` 填上固定通行令牌并自动调用 `.submit()` 完成跳转。
3. **受保护资源页（`POST /portal`）**：服务端只核对这个静态通行令牌，却没有在服务端真正校验用户身份。

为了让你在不触碰任何外部环境的情况下亲手复现上述全过程，我们在本地临时学习目录（例如 `/tmp/local_auth_lab/`）中编写一个零依赖 Node.js 教学靶场 `local_authority_lab.mjs`（仅监听本机 `127.0.0.1:8081`）：

```javascript
// local_authority_lab.mjs —— 本地教学靶场：演示客户端 JS 硬编码凭据与中间页校验反模式
// 运行方式：node local_authority_lab.mjs （仅监听本机 127.0.0.1:8081）
import http from "node:http";
import { URLSearchParams } from "node:url";

// 教学用模拟口令与演示令牌（仅用于本地靶场原理复现，非原视频题目内容）
const DEMO_PORTAL_TOKEN = "demo_static_pass_token_9f2a";
const DEMO_LAB_FLAG = "LAB_DEMO{never_trust_client_side_js_auth}";

// 对插入 HTML 的字符串做基础转义，防止演示环境额外引入 XSS 干扰
function escapeHtml(text) {
  return String(text)
    .replaceAll("&", "&amp;")
    .replaceAll("<", "&lt;")
    .replaceAll(">", "&gt;")
    .replaceAll('"', "&quot;")
    .replaceAll("'", "&#39;");
}

// 读取 POST 请求体（限制最大 8KB，防止异常输入）
function readBody(req) {
  return new Promise((resolve, reject) => {
    let raw = "";
    req.on("data", (chunk) => {
      raw += chunk;
      if (raw.length > 8192) {
        reject(new Error("Payload too large"));
      }
    });
    req.on("end", () => resolve(raw));
    req.on("error", reject);
  });
}

// 1. 首页登录页：故意不包含校验脚本，只负责向 /login 提交表单
const INDEX_HTML = `<!DOCTYPE html>
<html lang="zh-CN">
<head>
  <meta charset="UTF-8">
  <title>Local Authority 教学演示靶场 - 登录</title>
</head>
<body>
  <h1>内部控制台登录（教学演示）</h1>
  <p>提示：请尝试先打开 F12 Network 面板并勾选 Preserve log，再提交任意账号密码。</p>
  <form method="POST" action="/login">
    <label>用户名：<input type="text" name="username" required></label><br>
    <label>密　码：<input type="password" name="password" required></label><br>
    <button type="submit">登录</button>
  </form>
</body>
</html>`;

// 2. 外部校验脚本（漏洞核心）：将管理员账号密码硬编码并下发至浏览器端
const AUTH_GUARD_JS = `// static/auth_guard.js —— 反面教材：在客户端 JS 中执行凭据校验
function checkPassword(username, password) {
  // 严重缺陷：硬编码凭据与认证判断暴露在浏览器可执行代码中
  if (username === "lab_admin" && password === "LocalAuth#2026") {
    return true;
  }
  return false;
}
`;

// 3. 中间页：服务端把用户提交的账号密码回填给浏览器端 JS 校验，通过后再自动提交隐藏表单
function renderLoginResultPage(username, password) {
  const safeUser = JSON.stringify(username);
  const safePass = JSON.stringify(password);
  return `<!DOCTYPE html>
<html lang="zh-CN">
<head>
  <meta charset="UTF-8">
  <title>正在校验登录状态...</title>
  <!-- 关键线索：只有提交表单进入 /login 后，才会加载此外部 JS 文件 -->
  <script src="/static/auth_guard.js"></script>
</head>
<body>
  <h2 id="status">校验中...</h2>
  <p id="hint"></p>

  <!-- 隐藏表单：前端校验通过后将静态令牌填入并自动 POST 到 /portal -->
  <form id="portalForm" method="POST" action="/portal" hidden>
    <input type="hidden" name="access_token" id="tokenField" value="">
  </form>

  <script>
    const submittedUser = ${safeUser};
    const submittedPass = ${safePass};

    if (checkPassword(submittedUser, submittedPass)) {
      document.getElementById("status").textContent = "客户端校验通过，正在进入控制台...";
      document.getElementById("tokenField").value = "${DEMO_PORTAL_TOKEN}";
      document.getElementById("portalForm").submit();
    } else {
      document.getElementById("status").textContent = "登录失败（Client Check Failed）";
      document.getElementById("hint").textContent =
        "账号 " + ${JSON.stringify(escapeHtml(username))} + " 未通过前端校验，请检查 Network/Sources 面板。";
    }
  </script>
</body>
</html>`;
}

// 启动本地 HTTP 服务
const server = http.createServer(async (req, res) => {
  const { method, url } = req;

  if (method === "GET" && url === "/") {
    res.writeHead(200, { "Content-Type": "text/html; charset=utf-8" });
    res.end(INDEX_HTML);
    return;
  }

  if (method === "GET" && url === "/static/auth_guard.js") {
    res.writeHead(200, { "Content-Type": "application/javascript; charset=utf-8" });
    res.end(AUTH_GUARD_JS);
    return;
  }

  if (method === "POST" && url === "/login") {
    const body = await readBody(req);
    const params = new URLSearchParams(body);
    const username = params.get("username") || "";
    const password = params.get("password") || "";
    res.writeHead(200, { "Content-Type": "text/html; charset=utf-8" });
    res.end(renderLoginResultPage(username, password));
    return;
  }

  if (method === "POST" && url === "/portal") {
    const body = await readBody(req);
    const params = new URLSearchParams(body);
    const token = params.get("access_token") || "";

    // 另一处缺陷：服务端未校验真实用户身份，仅核对前端藏在源码里的静态令牌
    if (token === DEMO_PORTAL_TOKEN) {
      res.writeHead(200, { "Content-Type": "text/html; charset=utf-8" });
      res.end(`<h1>欢迎进入教学控制台</h1><p>演示标记：<code>${DEMO_LAB_FLAG}</code></p>`);
    } else {
      res.writeHead(403, { "Content-Type": "text/plain; charset=utf-8" });
      res.end("403 Forbidden: Invalid access_token");
    }
    return;
  }

  res.writeHead(404, { "Content-Type": "text/plain; charset=utf-8" });
  res.end("404 Not Found");
});

server.listen(8081, "127.0.0.1", () => {
  console.log("[+] Local Authority 教学靶场已启动：http://127.0.0.1:8081");
});
```

在终端启动这个教学服务：

```bash
node local_authority_lab.mjs
# 输出：
# [+] Local Authority 教学靶场已启动：http://127.0.0.1:8081
```

---

## 三、全流程实战分析：从 DevTools 抓包到离线静态审计

启动靶场后，我们分别演示**浏览器 DevTools 交互分析**与**命令行离线静态审计**两种专业工作流。在真实 Web 逆向与安全评估中，两者互为补充：DevTools 适合直观观察 DOM 与实时跳转，终端脚本则适合快速、无副作用地批量留存原始文本。

### 方法 1：Chrome DevTools（Network + Sources 面板）

1. **打开面板并锁定关键开关**：
   - 在浏览器访问 `http://127.0.0.1:8081/`，按 `F12` 打开 DevTools，切换到 **Network（网络）** 面板。
   - 勾选顶部工具栏中的 **Preserve log（保留日志）** 与 **Disable cache（停用缓存）**。这一步至关重要：当表单提交触发页面切换或自动重定向时，不会丢失任何中间请求。
2. **输入探测凭据并触发提交**：
   - 既然首页源码里没有校验代码，就在输入框填入任意探测值（例如 `test` / `123`），点击“登录”。
3. **观察新加载的资源列表**：
   - 此时 Network 面板会按时间顺序记录两条关键请求：
     - `POST /login`（状态码 `200`，类型为 `document`）
     - `GET /static/auth_guard.js`（状态码 `200`，类型为 `script`）
   - 依次点击这两条请求的 **Response（响应）** 标签页，或直接切换到 **Sources（源代码）** 面板展开 `127.0.0.1:8081 -> static -> auth_guard.js`，就能一眼看到 `checkPassword` 函数内部的硬编码比对逻辑，以及 `/login` 页面中隐藏表单 `portalForm` 的提交目标与令牌赋值代码。
4. **验证两种截然不同的观测发现**：
   - **发现 A（凭据泄露）**：直接得知校验函数期待的账号密码（本演示中为 `lab_admin` / `LocalAuth#2026`），回到登录页正常提交即可进入 `/portal`；
   - **发现 B（令牌与步骤绕过风险）**：`/login` 的内联脚本同时暴露了目标路由 `POST /portal` 与静态字段 `access_token`。即使不经过前端登录框，仅向 `/portal` 发送带有该静态令牌的请求，服务端也会直接放行——这揭示了“客户端校验 + 固定隐藏令牌”的双重设计失误。

### 方法 2：终端 `curl` 逐跳观察

在熟悉 HTTP 协议后，使用 `curl` 能完全脱离浏览器自动跳转的干扰，把服务端吐出的每一个原始字节看得一清二楚：

```bash
# 1. 先检查首页 HTML：确认表单 method="POST" 与 action="/login"
curl -sS http://127.0.0.1:8081/

# 2. 向 /login 提交探测凭据，直接查看中间页原始 HTML（不会自动执行 JS 跳转）
curl -sS -X POST http://127.0.0.1:8081/login -d "username=test&password=123"
```

终端返回的中间页源码片段清晰展示了隐藏表单与外部脚本路径：

```html
<head>
  <meta charset="UTF-8">
  <title>正在校验登录状态...</title>
  <!-- 关键线索：只有提交表单进入 /login 后，才会加载此外部 JS 文件 -->
  <script src="/static/auth_guard.js"></script>
</head>
...
  <form id="portalForm" method="POST" action="/portal" hidden>
    <input type="hidden" name="access_token" id="tokenField" value="">
  </form>
  <script>
    const submittedUser = "test";
    const submittedPass = "123";

    if (checkPassword(submittedUser, submittedPass)) {
      document.getElementById("status").textContent = "客户端校验通过，正在进入控制台...";
      document.getElementById("tokenField").value = "demo_static_pass_token_9f2a";
      document.getElementById("portalForm").submit();
    } else { ... }
  </script>
```

紧接着直接拉取外部脚本 `/static/auth_guard.js`：

```bash
curl -sS http://127.0.0.1:8081/static/auth_guard.js
```

实测输出：

```javascript
// static/auth_guard.js —— 反面教材：在客户端 JS 中执行凭据校验
function checkPassword(username, password) {
  // 严重缺陷：硬编码凭据与认证判断暴露在浏览器可执行代码中
  if (username === "lab_admin" && password === "LocalAuth#2026") {
    return true;
  }
  return false;
}
```

### 方法 3：编写零依赖 Python 离线静态审计脚本

在 John Hammond 的系列教学以及日常代码审计中，把重复的“提交探测表单 -> 提取外链 JS -> 文本静态扫描”步骤脚本化，不仅效率更高，而且严格遵循**绝不执行未知外部 JS**的安全分析原则。下面这段仅依赖 Python 3 标准库的 `audit_client_auth.py` 可直接在本地复现：

```python
# audit_client_auth.py —— 离线静态审计脚本：自动抓取登录响应及其引用的外部 JS（绝不执行 JS）
import re
import urllib.parse
import urllib.request

BASE_URL = "http://127.0.0.1:8081"


def fetch_text(url: str, post_data: dict | None = None) -> tuple[int, int, str]:
    """发起基础 HTTP GET/POST 请求，返回状态码、原始字节数与 UTF-8 解码文本。"""
    encoded = None
    if post_data is not None:
        encoded = urllib.parse.urlencode(post_data).encode("utf-8")
    req = urllib.request.Request(url, data=encoded)
    with urllib.request.urlopen(req, timeout=5) as resp:
        raw = resp.read()
        return resp.status, len(raw), raw.decode("utf-8", errors="replace")


def scan_suspicious_lines(source_name: str, text: str) -> None:
    """静态正则扫描：高亮硬编码凭据、比较逻辑、隐藏表单字段与可疑令牌。"""
    patterns = [
        ("疑似凭据比较", r"(?:username|user|password|pass)\s*===?\s*[\"'][^\"']+[\"']"),
        ("疑似隐藏表单/目标路由", r"action=[\"'][^\"']+[\"']|type=[\"']hidden[\"']"),
        ("疑似静态令牌赋值", r"\.value\s*=\s*[\"'][^\"']+[\"']"),
    ]
    print(f"\n[*] 正在静态扫描：{source_name}")
    for line_no, line in enumerate(text.splitlines(), start=1):
        for label, pattern in patterns:
            if re.search(pattern, line, re.IGNORECASE):
                print(f"    [L{line_no:02d}] ({label}) {line.strip()}")


def main() -> None:
    # 第一步：模拟提交测试凭据到 /login，观察中间页 HTML 源码
    status, byte_len, login_html = fetch_text(
        f"{BASE_URL}/login",
        post_data={"username": "audit_probe", "password": "wrong_password"},
    )
    print(f"[+] POST /login -> HTTP {status} (长度 {byte_len} 字节)")
    scan_suspicious_lines("/login (HTML)", login_html)

    # 第二步：静态提取中间页引用的所有外部 <script src="..."> 资源
    script_srcs = re.findall(r'<script[^>]+src=["\']([^"\']+)["\']', login_html, re.IGNORECASE)
    print(f"\n[+] 发现外部脚本引用：{script_srcs}")

    # 第三步：仅作文本下载并静态审计，绝不调用 eval 或执行脚本
    for src in script_srcs:
        script_url = urllib.parse.urljoin(BASE_URL, src)
        s_status, s_byte_len, js_code = fetch_text(script_url)
        print(f"[+] GET {src} -> HTTP {s_status} (长度 {s_byte_len} 字节)")
        scan_suspicious_lines(src, js_code)


if __name__ == "__main__":
    main()
```

运行该脚本的本地实测输出如下：

```text
[+] POST /login -> HTTP 200 (长度 1257 字节)

[*] 正在静态扫描：/login (HTML)
    [L14] (疑似隐藏表单/目标路由) <form id="portalForm" method="POST" action="/portal" hidden>
    [L15] (疑似隐藏表单/目标路由) <input type="hidden" name="access_token" id="tokenField" value="">
    [L24] (疑似静态令牌赋值) document.getElementById("tokenField").value = "demo_static_pass_token_9f2a";

[+] 发现外部脚本引用：['/static/auth_guard.js']
[+] GET /static/auth_guard.js -> HTTP 200 (长度 322 字节)

[*] 正在静态扫描：/static/auth_guard.js
    [L04] (疑似凭据比较) if (username === "lab_admin" && password === "LocalAuth#2026") {
```

最后我们向本地靶场验证进入 `/portal` 的响应结果：

```bash
curl -sS -X POST http://127.0.0.1:8081/portal -d "access_token=demo_static_pass_token_9f2a"
# 输出：
# <h1>欢迎进入教学控制台</h1><p>演示标记：<code>LAB_DEMO{never_trust_client_side_js_auth}</code></p>
```

> [!TIP]
> **逆向视角衔接：遇到自动跳转太快、来不及在页面上查看源码怎么办？**
> 实战中某些页面在加载完 `<script>` 后 10 毫秒内就会自动执行 `window.location.href = ...` 或 `form.submit()` 跳走。除了开启 Network 面板的 **Preserve log** 查看历史响应体之外，你还可以在 DevTools **Sources** 面板右侧展开 **Event Listener Breakpoints -> Script -> Script First Statement**（或勾选 `Load -> unload`），让浏览器在执行脚本第一行前自动暂停，或者干脆像上面方法 2 一样直接用 `curl` 获取未经渲染和跳转的原始 HTTP 响应体。

---

> [!WARNING]
> **常见坑点与避坑指南**
> 1. **漏开 Preserve log 导致“眼花缭乱”**：如果提交表单后页面立刻跳转或刷新，未勾选 `Preserve log` 会让 Network 面板瞬间清空，让你以为根本没加载外部 JS。
> 2. **只看首页源码就下结论**：切忌在首页 `View Source` 没看到脚本就以为逻辑一定在服务端；务必沿着交互路径真正点一次提交，检查**每一次新返回的 HTML 及其动态加载的资源**。
> 3. **严禁在宿主机盲目执行未知 JS**：面对来源不明的混淆或恶意前端脚本（尤其是 W.3 混淆 JS 样本拆解专题中的恶意脚本分析时），绝对不要把拉下来的代码直接扔进本地 `node` 里用 `eval()` 或 `Function()` 执行；始终坚持先用纯文本阅读、正则、AST 或隔离沙箱进行离线静态分析。

---

## 四、蓝队安全修复：将认证逻辑收回服务端信任边界

从软件工程与蓝队防御视角来看，本课所展示的漏洞同时触犯了两个经典安全弱点编号：
- **CWE-602（Client-Side Enforcement of Server-Side Security）**：将本应由服务端强制执行的安全控制放在客户端执行；
- **CWE-798（Use of Hard-coded Credentials）**：在代码中硬编码敏感口令或通行令牌。

要彻底根治此类风险，必须落实以下四项基本原则：

1. **零秘密下发前端**：前端代码仓库与下发给浏览器的 HTML/JS/CSS 中，严禁出现任何管理员密码、校验函数逻辑、内部密钥或静态万能通行 token。
2. **服务端加盐慢哈希校验**：数据库仅存储使用高计算成本算法（如 `Argon2id`、`scrypt`、`bcrypt`）配合每用户唯一随机盐值（Salt）派生的口令哈希，并使用常量时间比较函数（如 Node.js 的 `crypto.timingSafeEqual`）核对摘要，防范彩虹表与时序侧信道攻击。
3. **高熵随机服务端会话（Session）**：认证通过后，由服务端使用密码学安全随机数生成器（CSPRNG）签发不可预测的 `Session ID`，通过带有 `HttpOnly`、`Secure`（HTTPS 生产环境必开）、`SameSite=Strict` 属性的 Cookie 下发。
4. **每个受保护路由独立鉴权**：访问 `/portal` 或任何后台 API 时，服务端都必须实时查验当前请求的 Session 是否存在、未过期且具备对应角色权限，绝不信任客户端表单中附带的 `isAdmin=true` 或固定隐藏字段。

下面是一个等价的**蓝队修复版服务端实现**（`secure_auth_server.mjs`，同样仅使用 Node.js 内置模块，监听 `127.0.0.1:8089`）：

```javascript
// secure_auth_server.mjs —— 蓝队修复版：认证全部收敛至服务端信任边界
import http from "node:http";
import crypto from "node:crypto";
import { URLSearchParams } from "node:url";

// 模拟服务端数据库：仅保存随机盐值与 scrypt 派生的口令哈希（绝不明文存密码，也不下发前端）
const SALT = crypto.randomBytes(16).toString("hex");
const ADMIN_HASH = crypto.scryptSync("LocalAuth#2026", SALT, 64);
const USER_STORE = new Map([["lab_admin", { salt: SALT, hash: ADMIN_HASH }]]);

// 服务端内存会话表（生产环境应使用 Redis/数据库并设置严格过期时间）
const SESSIONS = new Map();

// 使用常量时间比较校验口令，缓解时序侧信道攻击
function verifyPassword(username, plainPassword) {
  const record = USER_STORE.get(username);
  if (!record) return false;
  const candidate = crypto.scryptSync(plainPassword, record.salt, 64);
  return crypto.timingSafeEqual(candidate, record.hash);
}

// 从 Cookie 请求头中解析指定键
function getCookie(req, name) {
  const raw = req.headers.cookie || "";
  for (const part of raw.split(";")) {
    const [k, ...rest] = part.trim().split("=");
    if (k === name) return decodeURIComponent(rest.join("="));
  }
  return null;
}

function readBody(req) {
  return new Promise((resolve, reject) => {
    let raw = "";
    req.on("data", (chunk) => {
      raw += chunk;
      if (raw.length > 8192) reject(new Error("Payload too large"));
    });
    req.on("end", () => resolve(raw));
    req.on("error", reject);
  });
}

const server = http.createServer(async (req, res) => {
  if (req.method === "POST" && req.url === "/login") {
    const params = new URLSearchParams(await readBody(req));
    const username = params.get("username") || "";
    const password = params.get("password") || "";

    if (!verifyPassword(username, password)) {
      res.writeHead(401, { "Content-Type": "application/json; charset=utf-8" });
      res.end(JSON.stringify({ ok: false, error: "Invalid credentials" }));
      return;
    }

    // 登录成功：服务端生成 256-bit 随机 Session ID，通过安全 Cookie 下发
    const sid = crypto.randomBytes(32).toString("hex");
    SESSIONS.set(sid, { username, expiresAt: Date.now() + 15 * 60 * 1000 });
    res.writeHead(302, {
      // 生产 HTTPS 环境务必追加 Secure 属性
      "Set-Cookie": `sid=${sid}; HttpOnly; SameSite=Strict; Path=/; Max-Age=900`,
      Location: "/portal",
    });
    res.end();
    return;
  }

  if (req.method === "GET" && req.url === "/portal") {
    const sid = getCookie(req, "sid");
    const session = sid ? SESSIONS.get(sid) : null;
    if (!session || session.expiresAt < Date.now()) {
      res.writeHead(401, { "Content-Type": "text/plain; charset=utf-8" });
      res.end("401 Unauthorized: 请先完成服务端认证");
      return;
    }
    res.writeHead(200, { "Content-Type": "text/plain; charset=utf-8" });
    res.end(`200 OK: 欢迎 ${session.username}，受保护资源已由服务端会话放行`);
    return;
  }

  res.writeHead(404);
  res.end("Not Found");
});

server.listen(8089, "127.0.0.1", () => {
  console.log("[+] 修复版安全服务启动：http://127.0.0.1:8089");
});
```

使用 `curl` 验证修复版服务的访问控制行为（实测输出）：

```bash
# 1. 未认证直接访问 /portal -> 被服务端拒绝（401）
curl -i -sS http://127.0.0.1:8089/portal
# HTTP/1.1 401 Unauthorized
# 401 Unauthorized: 请先完成服务端认证

# 2. 正确凭据登录并将服务端签发的 Session Cookie 存入临时文件 cookies.txt
curl -i -sS -c /tmp/cookies.txt -X POST http://127.0.0.1:8089/login \
  -d "username=lab_admin&password=LocalAuth%232026"
# HTTP/1.1 302 Found
# Set-Cookie: sid=f932977c85500e243c85fff11160554be4afb70e0ac0de8ea0f75393b03a2ae4; HttpOnly; SameSite=Strict; Path=/; Max-Age=900
# Location: /portal

# 3. 携带有效会话 Cookie 访问 /portal -> 正常放行（200）
curl -sS -b /tmp/cookies.txt http://127.0.0.1:8089/portal
# 200 OK: 欢迎 lab_admin，受保护资源已由服务端会话放行
```

可以看到，修复之后浏览器的 `Network` 和 `Sources` 面板中再也看不到任何明文密码或校验逻辑；所有敏感状态都在服务端内存中受控管理。生产环境中还应进一步结合 **HTTPS/TLS 传输加密**、**登录速率限制（Rate Limiting）** 以及 **账户锁定/告警机制** 形成纵深防御。

---

## 课后动手小练习

### 练习 1：把校验密码改为前端 SHA-256 哈希比对，就安全了吗？
假设某开发者听完本课后，把 `/static/auth_guard.js` 改写成如下形式：
```javascript
async function checkPassword(username, password) {
  const hashHex = await sha256Hex(password);
  return username === "lab_admin" && hashHex === "8d969eef6ecad3c29a3a629280e686cf0c3f5d5a86aff3ca12020c923adc6c92";
}
```
请思考：这样做能真正修复 `local-authority` 缺陷吗？存在哪两类截然不同的绕过/安全问题？

<details><summary>点击查看参考答案与解析</summary>

完全不能修复，依然属于典型的 **客户端鉴权缺陷（CWE-602）**，至少存在两类严重问题：

1. **逻辑绕过（根本问题）**：只要 `if (checkPassword(...))` 仍然在浏览器执行，或者后续跳转依赖前端填写的静态令牌，任何人都可以在 DevTools Console 里直接覆盖 `window.checkPassword = () => true`，或者直接读取后续提交的隐藏表单参数，根本不需要知道真实密码就能绕过校验。
2. **离线字典/碰撞破解（密码泄露风险）**：快速哈希（无盐 SHA-256）的摘要一旦暴露在客户端源码中，攻击者可以在离线环境下使用 GPU 或彩虹表高速反推弱口令（上例中的哈希正是常见测试口令 `"123456"` 的 SHA-256 值）。因此，无论前端怎么混淆或加哈希，身份验证都必须放在服务端执行。

</details>

### 练习 2：扩展本地离线审计脚本以检测“内联混淆特征”
在我们的演示脚本 `audit_client_auth.py` 中，如果把 `/static/auth_guard.js` 里的明文密码拆分成字符串拼接（例如 `"Local" + "Auth#2026"`）或数组连接（`["Local", "Auth", "#2026"].join("")`），原有正则还能命中吗？你会如何改进静态审计策略？

<details><summary>点击查看参考答案与解析</summary>

原有正则 `r"(?:username|user|password|pass)\s*===?\s*[\"'][^\"']+[\"']"` 只匹配紧跟单个引号字面量的比对，遇到字符串拼接或函数调用时就会漏报。

改进思路（循序渐进）：
1. **放宽特征关键字定位**：先定位敏感标识符与控制流位置（如匹配 `checkPassword`、`password`、`===`、`hidden`、`submit()` 所在行并打印前后 3 行上下文），由人工或后续工具细查，避免过度依赖固定字面量格式。
2. **结合 AST（抽象语法树）离线常量折叠**：使用 Babel / Acorn / Tree-sitter 解析 JS AST，离线安全地合并 `"Local" + "Auth#2026"` 这类纯字符串常量表达式（**不执行任何运行时代码**），再执行规则匹配。这正是我们在 W.3 混淆 JS 样本拆解专题中提到的进阶反混淆核心方法。

</details>

### 练习 3：动手实验——用 DevTools Console 验证“前端逻辑可篡改性”
启动本文第二节的 `local_authority_lab.mjs`，在浏览器打开 `http://127.0.0.1:8081/` 并先输入错误密码提交到 `/login`。观察停留在 `/login` 页面时，如果在 DevTools Console 中运行 `typeof checkPassword`，会输出什么？为什么前端不应该把敏感业务逻辑暴露在全局作用域 `window` 上？

<details><summary>点击查看参考答案与解析</summary>

在 `/login` 页面的 DevTools Console 中输入 `typeof checkPassword` 会输出 `"function"`，直接输入 `checkPassword.toString()` 甚至会在控制台原样打印出该函数的完整源码！

原因如下：
- 顶层 `function checkPassword(...)` 声明会自动挂载到全局对象 `window` 上，任何调试者或同源脚本都可以直接读取或改写它；
- 即使开发者用 IIFE 闭包或模块化打包工具（Webpack/Vite）把函数隐藏出全局作用域，其代码依然以明文或可还原字节形式存在于浏览器的 `Sources` 面板和网络响应中；因此，防止未授权访问的唯一正解是**将安全控制移至服务端**，而闭包/作用域隔离仅用于避免代码污染和降低意外冲突。

</details>

<!-- NEXT_STEP_NAV_START -->
---

> ⬅️ 上一课：[隐藏的网页源码——HTML 注释、View Source 与 DOM 树差异解析](./02-hidden-source-code-picoctf-2022-13-inspect-html.md) ｜ 📖 [本课目录](./README.md) ｜ ➡️ 下一课：[跨前端资源全局检索与离线镜像审计](./04-search-across-web-elements-picoctf-22-search-source.md)
