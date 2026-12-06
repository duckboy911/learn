# 第 8 课：隐藏目录链追踪与静态资源引用审计（Hidden Website Directories — PicoCTF 2022 #38 'secrets'）

> 📍 **当前位置**：[首页](../../README.md) › [🧭 通关向导](../../LEARNING-PATH.md) › [补充支线](../README.md) › [W.4 Web 逆向与安全题解入门（PicoCTF Web）](./README.md) › 第 8 / 10 课

> | 项目 | 内容 |
> | :--- | :--- |
> | **所属阶段** | [补充支线：Web / JavaScript 逆向方向](../README.md) |
> | **所属课程** | [W.4 Web 安全与逆向题解入门 — John Hammond PicoCTF 2022 Web](./README.md)（第 8 / 10 课） |
> | **原视频 / 课程直达链接** | [Hidden Website Directories (PicoCTF 2022 #38 'secrets') — YouTube](https://www.youtube.com/watch?v=9EQV-dKy2A4&list=PL1H1sBF1VAKXlstTqPdp9L-CfyGoAu80J&index=8) |
> | **时长 / 章节范围** | 7:45（隐藏目录层次分析、HTML/CSS/JS 资源引用路径溯源、RFC 3986 相对路径归一化、CSS 视觉隐藏识别、Web 目录安全加固） |
> | **前置知识** | HTML/CSS 基础标签与属性（`href`/`src`/`url()`）、Chrome DevTools（Elements/Sources/Network）、HTTP 状态码（`200`/`301`/`403`/`404`） |
> | **资料溯源与严谨度标注** | 基于本集原视频元数据与对应核心逆向技术原理编写，原样本逐帧细节与偏移请对照原视频；本文构建了等价可复现的本地多层静态目录教学靶场（Python 3.12 内置模块 + curl 8.5 + 被动静态引用审计脚本），所有代码与终端输出均在本地 Linux 环境实测验证 |

## 本节学习目标

学完本课后，你将能够：

1. 讲清静态 Web 服务器如何将 **URL 路径映射为文件系统目录与默认索引页（`index.html`）**，以及访问目录缺少末尾斜杠 `/` 时触发 **`301 Moved Permanently`** 重定向的底层原因。
2. 掌握“被动静态引用审计”思路：无需暴力猜测目录字典，仅通过排查 HTML（`href`/`src`）、CSS（`url()`）与前端 JS 中的资源加载路径，即可逐层还原嵌套的隐藏目录链。
3. 熟练运用 **RFC 3986 相对路径与绝对路径解析规则**（`vault/panel.css` vs `/vault/panel.css` vs `../`），避免在手动拼接目录 URL 时落入末尾斜杠陷阱。
4. 识别并拆解常见的前端**视觉隐藏（Visual Obfuscation）**手段（如白底白字、`opacity: 0`、`display: none`），会通过 DevTools Elements/Computed 面板或原始 HTTP 响应体读取完整 DOM 内容。
5. 掌握蓝队工程视角下的 Web 目录纵深加固策略：关闭 **Directory Listing（AutoIndex）**、将公开静态资源与敏感页面彻底解耦、并以服务端强鉴权取代“隐蔽式安全”。

## 核心英文术语对照表

| 英文术语 | 中文含义 | 本课核心理解 |
| :--- | :--- | :--- |
| **Web Root (DocumentRoot)** | 网站根目录 | Web 服务器对外映射静态文件的磁盘起始目录，所有公开 URL 路径都相对它解析 |
| **Directory Index (`index.html`)** | 默认目录索引页 | 当客户端请求以 `/` 结尾的目录路径时，服务器默认自动寻找并返回的首页文件名 |
| **Directory Listing (AutoIndex)** | 目录列表自动索引 | 当目录中缺少 `index.html` 且服务器开启 AutoIndex 时，自动把目录内所有文件名以 HTML 列表暴露出来的配置风险 |
| **Trailing Slash Redirect (`301`)** | 末尾斜杠重定向 | 请求存在的目录 `/archive` 却漏写末尾 `/` 时，服务器返回 `301` 并将 `Location` 规范化为 `/archive/` |
| **Relative URL vs Absolute URL** | 相对 URL 与绝对 URL | 相对 URL 依赖当前文档路径解析；以 `/` 开头的根相对路径始终从站点根目录起算 |
| **Static Asset Reference** | 静态资源引用 | HTML/CSS/JS 中用于加载样式表、脚本、图片的 `href`、`src`、`url()` 路径属性，是被动发现子目录的关键线索 |
| **DOM Tree** | 文档对象模型树 | 浏览器解析 HTML 后构建的节点树；即便某节点被 CSS 隐藏不可见，它依然完整存在于 DOM 树中 |
| **Computed Styles** | 计算后样式 | Chrome DevTools 中展示元素最终生效 CSS 属性（如 `color` 与 `background-color`）的检查面板 |
| **Visual Obfuscation** | 视觉隐藏 / 障眼法 | 利用文字与背景同色、零透明度或移出屏幕等样式让页面肉眼看似空白，但源码完全明文可见 |
| **Passive Enumeration** | 被动信息枚举 | 仅基于目标正常返回的网页与静态资源内容进行推理分析，不发起暴力字典探测的安全审计方法 |
| **Content Discovery** | 内容发现 | 在授权范围内梳理目标站点实际存在但未在主导航菜单展示的路由、目录与静态文件的过程 |
| **HTTP `403` vs `404`** | 禁止访问 vs 资源不存在 | `403 Forbidden` 表示路径可能存在但拒绝访问；`404 Not Found` 表示未找到资源，二者差异可能构成存在性侧信道 |

---

## 一、为什么“页面上没放链接”的目录依然会被发现？

上一课（第 7 课）中，我们通过 `robots.txt` 看到“把敏感路径写进爬虫规则文件等于自爆家门”。那么很多初学者自然会追问：如果我不写进 `robots.txt`，也不在网页导航栏放任何 `<a>` 超链接，只是把私密页面藏在深层嵌套的文件夹里，是不是就安全了？

本课对应的 PicoCTF 2022 第 38 题 `secrets` 给出了最经典的否定答案：**只要网页本身引用了那个隐藏目录下的任何静态资源（CSS、图片、JS、字体），客户端浏览器就必须拿到它的真实路径才能完成渲染，从而彻底暴露整条目录链。**

### 1.1 Web 服务器的目录映射与资产引用泄露机理

当你在浏览器打开 `http://127.0.0.1:8082/` 时，看似只发了 1 个请求，实际上浏览器解析完首页 HTML 后，会自动为每一个 `<link href="...">`、`<img src="...">`、`<script src="...">` 发起子请求。

只要前端工程不小心把样式表、图标或脚本存放在未公开的子目录中，分析人员只需顺着“静态资源路径 → 截取父目录 → 访问该目录的默认 `index.html` → 继续查看新一层的资源引用”的链条逐级下钻，就能像剥洋葱一样走完所有嵌套层级：

```mermaid
flowchart TD
    A["访问首页 GET /"] --> B["审查 HTML 源码发现 link href=archive/theme.css"]
    B --> C["截取父目录并访问 GET /archive/"]
    C --> D["审查源码发现 img src=internal/badge.svg"]
    D --> E["截取父目录并访问 GET /archive/internal/"]
    E --> F["审查源码发现 link href=vault/panel.css"]
    F --> G["截取父目录并访问 GET /archive/internal/vault/"]
    G --> H["页面肉眼看似空白 → 检查原始 HTML 或 CSS 样式"]
    H --> I["发现文字与背景同为白色 → 直接读取 DOM 明文内容"]
```

从服务器文件系统视角来看，这条 URL 链与磁盘目录树（`DocumentRoot`）的精确对应关系如下：

```text
DocumentRoot (站点根目录)
├── index.html                        <-- GET /                      (引用 archive/theme.css)
└── archive/
    ├── theme.css                     <-- GET /archive/theme.css
    ├── index.html                    <-- GET /archive/              (引用 internal/badge.svg)
    └── internal/
        ├── badge.svg                 <-- GET /archive/internal/badge.svg
        ├── app.js                    <-- GET /archive/internal/app.js
        ├── index.html                <-- GET /archive/internal/     (引用 vault/panel.css)
        └── vault/
            ├── panel.css             <-- GET /archive/internal/vault/panel.css
            ├── bg-dot.svg            <-- GET /archive/internal/vault/bg-dot.svg
            └── index.html            <-- GET /archive/internal/vault/ (白底白字隐藏文本)
```

> [!TIP]
> **逆向视角衔接：用 Chrome DevTools `Sources -> Page` 一键俯瞰全站暴露目录树**
> 很多初学者习惯只在 `Elements` 面板里逐行翻找 `<link>` 和 `<script>` 标签，在大型网页中很容易漏看深层嵌套的异步脚本或 CSS 背景图。更高效的做法是打开 **`F12 -> Sources` 面板左侧的 `Page` 目录树**，或切到 **`Network` 面板并刷新页面**：浏览器已经自动把当前页面加载过的所有子目录按域名文件夹结构可视化展开，哪个文件夹显得格格不入，一眼就能锁定！

---

## 二、相对路径解析（RFC 3986）与末尾斜杠陷阱

在多层目录追踪中，最容易让初学者卡住的不是找线索，而是**拼错相对 URL**。理解浏览器和 `urllib.parse.urljoin` 遵循的 **RFC 3986 路径合并算法**，可以让你一次性避开 90% 的 `404` 乌龙。

### 2.1 有无末尾斜杠 `/` 的本质区别

假设你从首页发现了 `archive/`，接着准备访问 `/archive/` 页面里的相对资源 `internal/app.js`。对比以下四种常见拼接情况（可直接用 Python 标准库 `urllib.parse.urljoin` 验证）：

```python
from urllib.parse import urljoin

# 对比基准 URL 是否带末尾 '/'，以及目标引用是否以 '/' 或 '../' 开头
cases = [
    ("http://127.0.0.1:8082/archive/",          "internal/app.js"),
    ("http://127.0.0.1:8082/archive",           "internal/app.js"),
    ("http://127.0.0.1:8082/archive/",          "/static/app.js"),
    ("http://127.0.0.1:8082/archive/internal/", "../shared/logo.png"),
]

for base, ref in cases:
    print(f"urljoin({base!r}, {ref!r})\n  -> {urljoin(base, ref)}")
```

实测输出：

```text
urljoin('http://127.0.0.1:8082/archive/', 'internal/app.js')
  -> http://127.0.0.1:8082/archive/internal/app.js
urljoin('http://127.0.0.1:8082/archive', 'internal/app.js')
  -> http://127.0.0.1:8082/internal/app.js
urljoin('http://127.0.0.1:8082/archive/', '/static/app.js')
  -> http://127.0.0.1:8082/static/app.js
urljoin('http://127.0.0.1:8082/archive/internal/', '../shared/logo.png')
  -> http://127.0.0.1:8082/archive/shared/logo.png
```

请重点观察第 1 组与第 2 组的差异：
- 当基准 URL 为 `.../archive/`（**带末尾斜杠**）时，解析器将其视为“目录”，相对路径 `internal/app.js` 拼接到它里面，得到 `/archive/internal/app.js`；
- 当基准 URL 为 `.../archive`（**缺少末尾斜杠**）时，解析器将其视为“根目录下的一个文件”，于是丢弃 `archive` 段，把相对路径直接拼到根目录下，错误地变成 `/internal/app.js`！

**这也正是 Nginx / Apache / Python `http.server` 遇到目录请求缺少末尾 `/` 时，必须先发一个 `301 Moved Permanently`（`Location: /archive/`）把浏览器重定向到带斜杠 URL 的根本原因**——否则该页面里所有的相对 CSS、JS 和图片路径全都会 404！

> [!WARNING]
> **常见坑点与避坑指南：追踪隐藏目录时的 4 个高频误区**
> 1. **用 `curl` 访问目录忘加 `/` 且未观察 `301`**：`curl` 默认不会自动跟随 `301/302` 重定向，直接请求 `http://127.0.0.1:8082/archive` 看到的是空的响应体；请养成使用 `curl -i` 查看响应头 `Location` 或补全末尾 `/` 的习惯（或在确认目标安全的前提下使用 `curl -L`）。
> 2. **把“浏览器渲染出白屏”误判为空页面**：终端目录页常刻意采用**白底白字**（`color: #ffffff; background: #ffffff;`）、`opacity: 0`、`font-size: 0` 或 HTML 注释隐藏关键文本。在浏览器里按 `Ctrl+A` 全选虽然能高亮同色文字，但更彻底的方法是直接看 **`View Page Source` / `Elements` 面板 / `curl` 原始响应**。
> 3. **只盯着 `<a>` 标签而忽略 CSS 内部引用**：除了 HTML 的 `href`/`src`，外部 `.css` 文件里的 `background-image: url(...)`、`@import "..."` 与 `@font-face` 同样会暴露更深层的子目录。
> 4. **严格遵守法律与授权边界**：切勿对任何未获得书面授权的外部网站运行字典型目录扫描器（如暴力猜测常见后台路径）。本课所讲的是**只读、低频、完全基于页面已声明资源的被动引用审计**，且实操环节仅在本地自建靶场 `127.0.0.1` 中运行。

---

## 三、零依赖本地多层隐藏目录靶场搭建与实战追踪

下面我们在本地 `127.0.0.1:8082` 启动一个零依赖的 Python 3 教学靶场，精准复现：
1. 三层嵌套隐藏目录（`/archive/` → `/archive/internal/` → `/archive/internal/vault/`）；
2. 访问无末尾斜杠目录触发 `301 Moved Permanently` 重定向；
3. 终点页使用“白底白字”CSS 视觉隐藏目标文本；
4. 既演示手工 `curl` / DevTools 分析，也编写自动化被动静态引用审计脚本。

### 3.1 启动本地教学靶场（`lab_secrets_server.py`）

将以下代码保存为 `lab_secrets_server.py` 并运行：

```python
#!/usr/bin/env python3
"""
本地离线教学靶场：模拟多层隐藏静态目录链与 CSS 视觉隐藏（仅监听 127.0.0.1:8082）
用于演示静态资源路径追踪、301 末尾斜杠重定向与前端视觉隐藏识别。
"""
from http.server import BaseHTTPRequestHandler, HTTPServer

# 定义存在默认索引页 (index.html) 的目录集合，用于演示无末尾斜杠时的 301 重定向
DIRECTORIES = {
    "/archive",
    "/archive/internal",
    "/archive/internal/vault",
}

# 内存静态站点路由表（无需在磁盘创建真实文件夹，干净可复现）
ROUTES = {
    "/": (
        200,
        "text/html; charset=utf-8",
        """<!DOCTYPE html>
<html lang="zh-CN">
<head>
  <meta charset="UTF-8">
  <title>静态门户首页 — Hidden Directories Lab</title>
  <!-- 注意：样式表位于未出现在导航菜单中的 archive/ 子目录 -->
  <link rel="stylesheet" href="archive/theme.css">
</head>
<body>
  <main class="card">
    <h1>文档门户首页</h1>
    <p>这里只有公开说明文字，页面上没有任何指向深层目录的超链接。</p>
  </main>
</body>
</html>
""",
    ),
    "/archive/theme.css": (
        200,
        "text/css; charset=utf-8",
        "body { font-family: sans-serif; background: #f8fafc; color: #1e293b; }\n.card { max-width: 680px; margin: 40px auto; }\n",
    ),
    "/archive/": (
        200,
        "text/html; charset=utf-8",
        """<!DOCTYPE html>
<html lang="zh-CN">
<head>
  <meta charset="UTF-8">
  <title>Archive 归档层</title>
</head>
<body>
  <h2>归档占位页</h2>
  <p>恭喜定位到第一层隐藏目录！但这里似乎还不是终点。</p>
  <!-- 静态图片与脚本引用暴露了下一层子目录 internal/ -->
  <img src="internal/badge.svg" alt="archive badge" width="120">
  <script src="internal/app.js"></script>
</body>
</html>
""",
    ),
    "/archive/internal/badge.svg": (
        200,
        "image/svg+xml",
        '<svg xmlns="http://www.w3.org/2000/svg" width="120" height="32"><rect width="120" height="32" fill="#e2e8f0"/><text x="12" y="21" font-size="14" fill="#334155">INTERNAL</text></svg>\n',
    ),
    "/archive/internal/app.js": (
        200,
        "application/javascript; charset=utf-8",
        "// 仅用于展示静态资源目录层级，无副作用\nconsole.info('Archive module loaded');\n",
    ),
    "/archive/internal/": (
        200,
        "text/html; charset=utf-8",
        """<!DOCTYPE html>
<html lang="zh-CN">
<head>
  <meta charset="UTF-8">
  <title>Internal 内部层</title>
  <link rel="stylesheet" href="vault/panel.css">
</head>
<body>
  <h2>内部登录占位页</h2>
  <p>此页面没有真实的后端提交逻辑，请检查它加载了哪个更深层的静态目录。</p>
</body>
</html>
""",
    ),
    "/archive/internal/vault/panel.css": (
        200,
        "text/css; charset=utf-8",
        "body { background-color: #ffffff; }\n.notice { background-image: url('bg-dot.svg'); }\n",
    ),
    "/archive/internal/vault/bg-dot.svg": (
        200,
        "image/svg+xml",
        '<svg xmlns="http://www.w3.org/2000/svg" width="4" height="4"></svg>\n',
    ),
    "/archive/internal/vault/": (
        200,
        "text/html; charset=utf-8",
        """<!DOCTYPE html>
<html lang="zh-CN">
<head>
  <meta charset="UTF-8">
  <title>Vault 终点页</title>
  <style>
    /* 视觉隐藏：文字颜色与背景颜色同为纯白，肉眼在浏览器中看似空白页 */
    body { background-color: #ffffff; color: #ffffff; }
    .camo { color: #ffffff; background-color: #ffffff; }
  </style>
</head>
<body>
  <h1>你找到了最深层隐藏目录！</h1>
  <p class="camo">LAB{nested_assets_leak_hidden_routes}</p>
</body>
</html>
""",
    ),
}


class SecretsLabHandler(BaseHTTPRequestHandler):
    def do_GET(self):
        # 剥离查询字符串，仅按规范路径匹配
        path = self.path.split("?", 1)[0]

        # 模拟 Nginx/Apache 行为：访问存在的目录但缺少末尾 '/' 时返回 301 重定向
        if path in DIRECTORIES:
            self.send_response(301)
            self.send_header("Location", path + "/")
            self.send_header("Content-Length", "0")
            self.end_headers()
            return

        if path in ROUTES:
            status, content_type, body = ROUTES[path]
        else:
            status = 404
            content_type = "text/plain; charset=utf-8"
            body = f"404 Not Found: {path}\n"

        payload = body.encode("utf-8")
        self.send_response(status)
        self.send_header("Content-Type", content_type)
        self.send_header("Content-Length", str(len(payload)))
        self.end_headers()
        self.wfile.write(payload)

    def log_message(self, format, *args):
        print(f"[LAB] {self.address_string()} -> {args[0]} (HTTP {args[1]})", flush=True)


if __name__ == "__main__":
    # 仅绑定本机回环地址，安全隔离
    server = HTTPServer(("127.0.0.1", 8082), SecretsLabHandler)
    print("本地隐藏目录教学靶场已启动：http://127.0.0.1:8082 (按 Ctrl+C 停止)", flush=True)
    try:
        server.serve_forever()
    except KeyboardInterrupt:
        print("\n靶场已关闭。")
        server.server_close()
```

在终端 1 启动靶场：

```bash
python3 lab_secrets_server.py
```

### 3.2 手工逐层剥洋葱：用 `curl` 还原完整目录链

打开终端 2，依次模拟浏览器与安全分析人员的排查步骤：

**步骤 1：检查首页原始 HTML，捕获第一层子目录 `archive/`**

```bash
curl -sS http://127.0.0.1:8082/
```

实测输出：

```html
<!DOCTYPE html>
<html lang="zh-CN">
<head>
  <meta charset="UTF-8">
  <title>静态门户首页 — Hidden Directories Lab</title>
  <!-- 注意：样式表位于未出现在导航菜单中的 archive/ 子目录 -->
  <link rel="stylesheet" href="archive/theme.css">
</head>
<body>
  <main class="card">
    <h1>文档门户首页</h1>
    <p>这里只有公开说明文字，页面上没有任何指向深层目录的超链接。</p>
  </main>
</body>
</html>
```

`<link rel="stylesheet" href="archive/theme.css">` 明确暴露了子目录 **`archive/`**。

**步骤 2：故意不加末尾 `/` 请求 `/archive`，观察 `301` 重定向机制**

```bash
curl -i -sS http://127.0.0.1:8082/archive
```

实测输出：

```http
HTTP/1.0 301 Moved Permanently
Server: BaseHTTP/0.6 Python/3.12.3
Date: Sat, 05 Dec 2026 20:35:34 GMT
Location: /archive/
Content-Length: 0
```

响应头中的 `Location: /archive/` 印证了 `/archive` 确实是一个服务器目录！补上末尾 `/` 再次请求，顺藤摸瓜找到第二层 **`internal/`**：

```bash
curl -sS http://127.0.0.1:8082/archive/
```

实测输出（关键片段）：

```html
  <!-- 静态图片与脚本引用暴露了下一层子目录 internal/ -->
  <img src="internal/badge.svg" alt="archive badge" width="120">
  <script src="internal/app.js"></script>
```

**步骤 3：进入 `/archive/internal/`，发现第三层 `vault/`**

```bash
curl -sS http://127.0.0.1:8082/archive/internal/
```

实测输出（关键片段）：

```html
  <title>Internal 内部层</title>
  <link rel="stylesheet" href="vault/panel.css">
```

**步骤 4：到达 `/archive/internal/vault/`，透视“白底白字”视觉隐藏**

如果你用浏览器打开 `http://127.0.0.1:8082/archive/internal/vault/`，页面看起来会是一片纯白——但当你打开 Chrome DevTools 的 **Elements -> Computed** 查看 `<p class="camo">` 时，会发现 `color: rgb(255, 255, 255)` 与 `background-color: rgb(255, 255, 255)` 完全一致；或者直接用 `curl` 获取原始 HTML，真相立刻暴露无遗：

```bash
curl -sS http://127.0.0.1:8082/archive/internal/vault/
```

实测输出：

```html
<!DOCTYPE html>
<html lang="zh-CN">
<head>
  <meta charset="UTF-8">
  <title>Vault 终点页</title>
  <style>
    /* 视觉隐藏：文字颜色与背景颜色同为纯白，肉眼在浏览器中看似空白页 */
    body { background-color: #ffffff; color: #ffffff; }
    .camo { color: #ffffff; background-color: #ffffff; }
  </style>
</head>
<body>
  <h1>你找到了最深层隐藏目录！</h1>
  <p class="camo">LAB{nested_assets_leak_hidden_routes}</p>
</body>
</html>
```

### 3.3 编写被动静态引用目录审计脚本（`trace_hidden_dirs.py`）

当待审计的本地或授权站点嵌套层级较深、静态资源分散在 HTML 和外部 CSS 文件中时，我们可以用 Python 标准库（`html.parser` + `urllib`）写一个**零暴力猜测、严格限制同源与最大深度、绝不执行任何前端脚本**的静态引用目录追踪器：

```python
#!/usr/bin/env python3
"""
被动静态引用目录追踪器：仅解析本地授权靶场 HTML/CSS 中真实声明的资源路径，
沿父目录逐层回溯未出现在导航菜单中的隐藏目录，并检测潜在的 CSS 视觉隐藏片段。
严禁用于未授权目标。
"""
from collections import deque
from html.parser import HTMLParser
import re
import urllib.error
import urllib.parse
import urllib.request

START_URL = "http://127.0.0.1:8082/"
MAX_PAGES = 20  # 限制最大访问页面数，防止意外陷入死循环
CSS_URL_RE = re.compile(r"url\(\s*['\"]?([^'\"\)]+)['\"]?\s*\)", re.IGNORECASE)
# 检测白字隐藏或常见 CSS 不可见样式特征
HIDDEN_CSS_RE = re.compile(
    r"((?<![-\w])color\s*:\s*#fff(?:fff)?\b|display\s*:\s*none|visibility\s*:\s*hidden|opacity\s*:\s*0(?:\.0+)?(?![.\d]))",
    re.IGNORECASE,
)


class AssetLinkExtractor(HTMLParser):
    """使用标准库静态解析 HTML 资源属性与内联样式，不执行任何 JS 代码"""

    def __init__(self) -> None:
        super().__init__()
        self.asset_refs: list[tuple[str, str]] = []
        self.in_style = False
        self.style_blocks: list[str] = []
        self.text_chunks: list[str] = []

    def handle_starttag(self, tag: str, attrs: list[tuple[str, str | None]]) -> None:
        attr_map = dict(attrs)
        if tag in ("link", "a") and attr_map.get("href"):
            self.asset_refs.append((f"<{tag} href>", attr_map["href"]))
        if tag in ("script", "img", "iframe", "source") and attr_map.get("src"):
            self.asset_refs.append((f"<{tag} src>", attr_map["src"]))
        if tag == "style":
            self.in_style = True

    def handle_endtag(self, tag: str) -> None:
        if tag == "style":
            self.in_style = False

    def handle_data(self, data: str) -> None:
        text = data.strip()
        if not text:
            return
        if self.in_style:
            self.style_blocks.append(text)
        else:
            self.text_chunks.append(text)


def fetch_page(url: str) -> tuple[int, str, str]:
    """发起只读 GET 请求并返回 (状态码, Content-Type, 文本正文)"""
    try:
        with urllib.request.urlopen(url, timeout=3) as resp:
            ctype = resp.headers.get("Content-Type", "")
            return resp.status, ctype, resp.read().decode("utf-8", errors="replace")
    except urllib.error.HTTPError as exc:
        return exc.code, exc.headers.get("Content-Type", ""), ""


def parent_dir_url(full_url: str) -> str:
    """将资源文件 URL 归约到其所在父目录（确保以 '/' 结尾）"""
    parsed = urllib.parse.urlparse(full_url)
    dir_path = parsed.path.rsplit("/", 1)[0] + "/"
    return urllib.parse.urlunparse((parsed.scheme, parsed.netloc, dir_path, "", "", ""))


def main() -> None:
    origin = urllib.parse.urlparse(START_URL)
    queue: deque[str] = deque([START_URL])
    visited: set[str] = set()

    print(f"[*] 开始对本地授权站点 {START_URL} 进行被动静态引用目录审计\n")

    while queue and len(visited) < MAX_PAGES:
        current_url = queue.popleft()
        if current_url in visited:
            continue
        visited.add(current_url)

        status, ctype, body = fetch_page(current_url)
        print(f"[DIR] GET {current_url} -> HTTP {status} ({ctype.split(';')[0]})")
        if status != 200 or "text/html" not in ctype:
            continue

        parser = AssetLinkExtractor()
        parser.feed(body)

        # 检查页面内联样式是否包含视觉隐藏特征，并打印完整 DOM 文本
        all_css = "\n".join(parser.style_blocks)
        if HIDDEN_CSS_RE.search(all_css):
            print("      [!] 检测到疑似 CSS 视觉隐藏样式！原始 DOM 可见文本如下：")
            for chunk in parser.text_chunks:
                print(f"          -> {chunk}")

        # 逐条解析 HTML 静态资源引用并提取尚未访问的同源父目录
        for source_tag, raw_ref in parser.asset_refs:
            resolved = urllib.parse.urljoin(current_url, raw_ref)
            parsed = urllib.parse.urlparse(resolved)
            # 严格同源约束：绝不向任何第三方外部域名发包
            if (parsed.scheme, parsed.netloc) != (origin.scheme, origin.netloc):
                continue

            next_dir = parent_dir_url(resolved)
            print(f"      [+] 引用 {source_tag} = {raw_ref!r} -> 解析资源: {parsed.path}")
            if next_dir not in visited and next_dir not in queue:
                print(f"          => 发现未访问目录: {next_dir}")
                queue.append(next_dir)

            # 若为同源 CSS 文件，进一步静态提取其中的 url(...) 路径
            if parsed.path.endswith(".css"):
                css_code, _, css_text = fetch_page(resolved)
                if css_code == 200:
                    for css_ref in CSS_URL_RE.findall(css_text):
                        css_resolved = urllib.parse.urljoin(resolved, css_ref)
                        css_parsed = urllib.parse.urlparse(css_resolved)
                        if (css_parsed.scheme, css_parsed.netloc) != (origin.scheme, origin.netloc):
                            continue
                        css_dir = parent_dir_url(css_resolved)
                        if css_dir not in visited and css_dir not in queue:
                            print(f"          => CSS url() 暴露目录: {css_dir}")
                            queue.append(css_dir)


if __name__ == "__main__":
    main()
```

运行 `python3 trace_hidden_dirs.py` 的实测输出：

```text
[*] 开始对本地授权站点 http://127.0.0.1:8082/ 进行被动静态引用目录审计

[DIR] GET http://127.0.0.1:8082/ -> HTTP 200 (text/html)
      [+] 引用 <link href> = 'archive/theme.css' -> 解析资源: /archive/theme.css
          => 发现未访问目录: http://127.0.0.1:8082/archive/
[DIR] GET http://127.0.0.1:8082/archive/ -> HTTP 200 (text/html)
      [+] 引用 <img src> = 'internal/badge.svg' -> 解析资源: /archive/internal/badge.svg
          => 发现未访问目录: http://127.0.0.1:8082/archive/internal/
      [+] 引用 <script src> = 'internal/app.js' -> 解析资源: /archive/internal/app.js
[DIR] GET http://127.0.0.1:8082/archive/internal/ -> HTTP 200 (text/html)
      [+] 引用 <link href> = 'vault/panel.css' -> 解析资源: /archive/internal/vault/panel.css
          => 发现未访问目录: http://127.0.0.1:8082/archive/internal/vault/
[DIR] GET http://127.0.0.1:8082/archive/internal/vault/ -> HTTP 200 (text/html)
      [!] 检测到疑似 CSS 视觉隐藏样式！原始 DOM 可见文本如下：
          -> Vault 终点页
          -> 你找到了最深层隐藏目录！
          -> LAB{nested_assets_leak_hidden_routes}
```

短短数秒内，仅靠被动解析页面真实下发的静态资源引用，脚本就无遗漏地还原了全部三层目录并告警了白底白字隐藏内容！

> [!TIP]
> **逆向视角衔接：从静态文件夹演进到现代 SPA 前端“隐藏路由”**
> 在传统静态站点中，隐藏页面对应服务器磁盘上的 `/archive/internal/vault/index.html`；而在 React、Vue、Next.js 等现代单页应用（SPA）里，页面不再是物理文件夹，而是被 Webpack / Vite 打包进 `main.<hash>.js` 的**前端路由表**（例如 `path: "/internal/audit-console"`）或按需加载的 Chunk 清单。尽管载体从 HTML 变成了 JavaScript Bundle，但逆向核心逻辑一脉相承——**凡是下发给浏览器的客户端代码与资源引用，都不可能真正保密**。

---

## 四、蓝队视角与纵深防御：彻底堵住隐藏目录与静态资源泄露

本课揭示的两类典型安全弱点在 CWE（常见弱点枚举）中均有明确归类：**CWE-656（依赖隐蔽式安全）** 与 **CWE-548（目录列表导致信息暴露）**。在生产环境建设与蓝队加固时，应落地以下四项硬性措施：

1. **显式关闭 Web 服务器的目录列表（AutoIndex）**：防止某个子目录缺少 `index.html` 时把目录下所有备份文件、日志或脚本名称直接暴露成公开清单。
2. **公开静态资源与敏感业务目录物理隔离**：所有面向公开页面的 CSS/JS/图片统一存放在独立的 `/public/assets/` 或对象存储 CDN 桶中，严禁让公开页面引用内部管理目录或私密目录下的任何子文件。
3. **强制服务端认证鉴权，严禁“前端视觉隐藏代替权限控制”**：任何需要保护的页面或数据，**未通过服务端 Session/Token 鉴权前绝不允许写入 HTTP 响应体**——把机密数据发到前端再用 `display: none` 或白字藏起来，在安全上等同于明文公开。
4. **CI/CD 发布前静态资产审计**：在上线流水线中检查构建产物，确保未误打包测试页、调试路由、`.map` 源码映射文件及未授权的内部文档。

参考以下生产级 **Nginx 安全加固配置片段**：

```nginx
server {
    listen 443 ssl;
    server_name portal.example.com;
    root /var/www/portal/public;

    # 1. 全局显式关闭目录列表 (CWE-548 防护)
    autoindex off;

    # 2. 公开静态资源独立目录，与业务后台彻底物理隔离
    location ^~ /assets/ {
        try_files $uri =404;
        add_header Cache-Control "public, max-age=86400";
    }

    # 3. 内部敏感路由必须交由后端鉴权网关校验 (例如通过 auth_request 或上游应用层鉴权)
    location ^~ /internal/ {
        auth_request /_auth/verify;
        proxy_pass http://127.0.0.1:9000;
    }

    # 4. 禁止外部直接访问任何源码、配置或临时备份后缀
    location ~* \.(bak|old|swp|sql|env|map)$ {
        deny all;
        return 404;
    }
}
```

> [!TIP]
> **逆向视角衔接：`403 Forbidden` 与 `404 Not Found` 的差异泄露了什么？**
> 在分析站点目录结构时，如果你请求 `/internal/` 收到 **`403 Forbidden`**，而请求 `/random-nonexist/` 收到 **`404 Not Found`**，这就向分析者确认了“`/internal/` 这个目录在服务器上真实存在，只是当前被禁止列目录或拒绝访问”。因此，上面第 4 条 Nginx 规则刻意在 `deny all;` 之后追加了 `return 404;`，使未授权请求对敏感路径与不存在路径得到完全一致的响应特征，进一步收窄信息泄露面。

---

## 课后动手小练习

### 练习 1：相对 URL 路径解析心算测试

假设当前浏览器地址栏处于 `http://127.0.0.1:8082/docs/v2/guide.html`，页面 HTML 中出现以下三条资源引用，请写出浏览器最终会向服务器请求的完整绝对路径（可随后用 Python `urllib.parse.urljoin` 验证）：
1. `<link rel="stylesheet" href="assets/theme.css">`
2. `<script src="../shared/helper.js"></script>`
3. `<img src="/images/logo.png">`

<details><summary>点击查看参考答案与解析</summary>

当前基准 URL 的目录前缀为 `/docs/v2/`（文件段 `guide.html` 在合并相对路径时会被舍弃）：
1. `assets/theme.css`（普通相对路径）→ **`http://127.0.0.1:8082/docs/v2/assets/theme.css`**
2. `../shared/helper.js`（向上回退一级目录到 `/docs/`）→ **`http://127.0.0.1:8082/docs/shared/helper.js`**
3. `/images/logo.png`（以 `/` 开头的根相对路径，直接从站点根开始）→ **`http://127.0.0.1:8082/images/logo.png`**

Python 验证命令：

```bash
python3 -c '
from urllib.parse import urljoin
base = "http://127.0.0.1:8082/docs/v2/guide.html"
for ref in ("assets/theme.css", "../shared/helper.js", "/images/logo.png"):
    print(f"{ref:<22} -> {urljoin(base, ref)}")
'
```

</details>

### 练习 2：为什么 `Ctrl+A` 并非万能的“前端隐藏文本揭示键”？

在本课靶场 `/archive/internal/vault/` 中，文字之所以能被鼠标拖选或 `Ctrl+A` 高亮，是因为它只改了文字颜色与背景色相同（`color: #ffffff`）。请列举至少 **3 种无法通过浏览器页面 `Ctrl+A` 选中显示**、但依然可以通过查看原始 HTML/CSS 源码或 DevTools `Elements` 面板直接读取的前端隐藏方式。

<details><summary>点击查看参考答案与解析</summary>

以下前端隐藏方式均无法通过简单在页面按 `Ctrl+A` 看到文字，但在原始 HTML 响应或 DevTools `Elements` DOM 树中一目了然：
1. **CSS `display: none;`** 或 HTML `hidden` 属性：元素根本不参与排版盒模型渲染，无法被鼠标选区选中，但节点仍保留在 DOM 中；
2. **HTML 注释 `<!-- secret note -->`**：浏览器解析器不会渲染注释文本，但源码完整包含；
3. **CSS `user-select: none;` 配合 `opacity: 0;`（或 `visibility: hidden;`）**：禁止用户框选文本同时设为透明不可见；
4. **存放在标签自定义属性或隐藏表单项中**：如 `<input type="hidden" value="...">` 或 `<div data-token="...">`。

因此，在 Web 逆向与安全审计中，永远应当以 **原始 HTTP 响应体（`curl` / Network Response）与 DOM 树（DevTools Elements）** 为准，而非肉眼看到的页面渲染画面。

</details>

### 练习 3：动手改造本地靶场验证 CSS 外部样式 `url()` 暴露

请尝试修改第 3.1 节的 `lab_secrets_server.py`：把 `/archive/internal/` 里的 `<link rel="stylesheet" href="vault/panel.css">` 改成先引用同级样式 `local.css`，再在 `local.css` 里面通过 `background-image: url('vault/bg-dot.svg');` 间接引用 `vault/` 目录，然后重新运行第 3.3 节的 `trace_hidden_dirs.py`，观察脚本是否依然能够沿着外部 CSS 发现 `/archive/internal/vault/`。

<details><summary>点击查看参考答案与解析</summary>

会成功发现！原因在于 `trace_hidden_dirs.py` 中专门针对 `.css` 后缀资源编写了二级静态提取逻辑：
1. 脚本解析 `/archive/internal/` 的 HTML 时，读取到 `<link href="local.css">`，虽然它的父目录仍是 `/archive/internal/`（已访问过），但脚本检测到该资源以 `.css` 结尾，便会只读拉取 `local.css`；
2. 随后用正则 `CSS_URL_RE` 提取其中的 `url('vault/bg-dot.svg')`，以 `local.css` 的 URL 作为基准调用 `urllib.parse.urljoin`，正确解析出 `/archive/internal/vault/bg-dot.svg`；
3. 再经 `parent_dir_url()` 提取父目录 `http://127.0.0.1:8082/archive/internal/vault/` 加入待审计队列，最终到达终点页并捕获视觉隐藏内容。

这个小实验再次印证了蓝队安全原则：**只要任何公开静态文件（哪怕是一行 CSS 背景图路径）指向了私有目录，该目录名就已经不再隐蔽。**

</details>

<!-- NEXT_STEP_NAV_START -->
---

> ⬅️ 上一课：[robots.txt 信息泄露与 Base64 离线解码实战](./07-secrets-in-robots-txt-picoctf-2022-36-roboto-sans.md) ｜ 📖 [本课目录](./README.md) ｜ ➡️ 下一课：[PostgreSQL 命令行连接、系统目录枚举与协议分析](./09-postgressql-command-line-picoctf-2022-40-sql-direct.md)
