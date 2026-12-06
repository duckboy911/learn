# 第 4 课：跨前端资源全局检索与离线镜像审计（Search Across Web Elements — PicoCTF 2022 #22 'search-source'）

> 📍 **当前位置**：[首页](../../README.md) › [🧭 通关向导](../../LEARNING-PATH.md) › [补充支线](../README.md) › [W.4 Web 逆向与安全题解入门（PicoCTF Web）](./README.md) › 第 4 / 10 课

> | 项目 | 内容 |
> | :--- | :--- |
> | **所属阶段** | [补充支线：Web / JavaScript 逆向方向](../README.md) |
> | **所属课程** | [W.4 Web 安全与逆向题解入门 — John Hammond PicoCTF 2022 Web](./README.md)（第 4 / 10 课） |
> | **原视频 / 课程直达链接** | [Search Across Web Elements (PicoCTF #22 'search-source') — YouTube](https://www.youtube.com/watch?v=7PqL1g_25QQ&list=PL1H1sBF1VAKXlstTqPdp9L-CfyGoAu80J&index=4) |
> | **时长 / 章节范围** | 8:25（多资产前端结构剖析 / DevTools 跨文件全局搜索 / 命令行递归镜像与正则检索 / 发布前敏感信息门禁） |
> | **前置知识** | HTML/CSS/JS 资源引用关系、Chrome DevTools 基础操作、Linux 终端基础命令（`wget`、`grep`）或 Python 3 基础 |
> | **资料溯源与严谨度标注** | 基于本集原视频元数据（John Hammond，PicoCTF 2022 #22 `search-source`，时长 8:25）与对应核心逆向技术原理编写，原样本逐帧细节与偏移请对照原视频；本文使用等价可复现的多资源本地教学站点、终端镜像命令与 Python 静态扫描脚本完整演示全流程，所有代码与命令输出均在本地 Linux 环境（Node.js 18 + Python 3.12 + GNU wget/grep）实测验证 |

## 本节学习目标

学完本课后，你将能够：

1. 明确区分 Chrome DevTools 中 **Elements 局部搜索（`Ctrl+F`）** 与 **跨文件全局搜索（`Ctrl+Shift+F`）** 的搜索边界，避免漏检外部 CSS、JS 与文本响应。
2. 解释为什么单靠浏览首页的 DevTools 全局搜索仍会遗漏“未访问子页面”或“按需加载分片（Lazy Chunk）”，并掌握何时应切换至离线递归镜像分析。
3. 熟练运用 `wget`（配合同源、深度与目录边界参数）结合 `grep -rnE` / `grep -rnEo` 在隔离目录中批量审计多文件前端资产，并妥善处理单行压缩文件（`.min.js`）刷屏问题。
4. 编写零依赖的 Python 3 静态资产同源抓取与敏感模式扫描器，在不执行任何不可信 JavaScript 的前提下精准定位泄漏注释与隐藏调试路径。
5. 掌握蓝队 CI/CD 前端构建防线：通过注释剥离、Source Map 访问隔离、环境变量分级与构建产物安全门禁杜绝前端静态信息泄露（CWE-200 / CWE-615）。

## 核心英文术语对照表

| 英文术语 | 中文含义 | 本课核心理解 |
| :--- | :--- | :--- |
| **DevTools Global Search** | 开发者工具全局搜索 | 通过 `Ctrl+Shift+F`（macOS `Cmd+Option+F`）打开的跨文件搜索抽屉，覆盖当前页已加载的全部 HTML、CSS、JS 与网络文本 |
| **Static Web Assets** | 前端静态资产 | 页面引用的样式表（`.css`）、脚本（`.js`）、模板、JSON 配置、SVG 图标等静态资源集合 |
| **DOM Tree vs Raw Source** | DOM 树与原始源码 | Elements 面板展示解析后的当前 DOM 树；全局搜索与离线抓取审查的是服务端返回的原始文本文件 |
| **Recursive Mirroring** | 递归站点镜像 | 使用 `wget -r` 等工具沿 `<link>`、`<script>`、`<a>` 引用链将授权范围内的静态资源递归拉取到本地目录离线检索 |
| **Regular Expression (Regex)** | 正则表达式 | 用结构化模式匹配特定格式字符串（如 `LAB_AUDIT_TOKEN\{[^}]+\}`、内部路径或密钥前缀）的核心检索语法 |
| **Minified Bundle (`.min.js`)** | 压缩单行打包文件 | 删除换行与空格后的生产环境 JS/CSS 文件；直接 `grep` 整行会刷屏，需配合 Pretty-print 或上下文截断查看 |
| **Pretty-Print (`{}`)** | 代码美化格式化 | DevTools Sources 面板左下角的 `{}` 按钮，将压缩成一行的 JS/CSS 自动换行缩进以便阅读定位 |
| **Same-Origin Scope** | 同源范围限定 | 抓取与审计时将目标严格限制在相同协议、主机与端口内，防止误触第三方 CDN 或未授权外部站点 |
| **Source Map (`.map`)** | 源码映射文件 | 将压缩打包后的代码映射回开发源码的调试文件；若误部署到公网目录会导致前端完整原始工程源码暴露 |
| **Information Exposure (CWE-200)** | 敏感信息暴露 | 注释残留、测试接口、内部配置或调试凭证随静态资源下发到公开客户端而引发的安全弱点（含 CWE-615 源码注释泄露） |
| **CI/CD Security Gate** | 发布前安全门禁 | 在自动化构建流水线末端执行的静态扫描检查，一旦在 `dist/` 产物中发现敏感特征或禁止文件即自动阻断发布 |

---

## 一、从“单文件查看”到“多资产全局检索”：大型前端页面的信息分布图景

在前面三课（`includes`、`inspect-html`、`local-authority`）中，目标站点的前端文件屈指可数——通常只有 1 个 HTML 和 1~2 个 CSS/JS 文件，打开 `Sources` 面板逐个点开就能读完。

然而到了第 4 课 `search-source` 以及绝大多数真实互联网网站，你会立刻面对另一番景象：一个看似普通的企业展示站模板，打开 DevTools 一看，动辄加载了十几个 CSS 样式表（如 Bootstrap、字体样式、自定义主题样式）、十几个 JS 插件（如 jQuery、轮播组件、动画库、埋点与业务配置脚本）以及多个子页面。如果仍然靠肉眼一个文件一个文件点开翻找，不仅效率极低，而且极容易在数千行模板代码里漏掉藏在某份 CSS 注释或角落 JS 里的关键线索。

面对多资产前端站点，分析思维必须升级为 **“双轨全局检索”**：

```mermaid
flowchart TD
    A["目标 Web 页面入口"] --> B{"审计工作流选择"}
    B -->|"浏览器实时观测"| C["Chrome DevTools 全局搜索 (Ctrl+Shift+F)"]
    C --> D["覆盖范围: 当前标签页已加载的 HTML / CSS / JS / XHR"]
    D --> E["点击命中项 -> Sources 面板 -> 点击 Pretty-Print 格式化上下文"]

    B -->|"离线全量静态审计"| F["同源递归拉取 (wget 镜像 或 Python 静态爬虫)"]
    F --> G["覆盖范围: 含未点击的二级页面与同源全量静态文件"]
    G --> H["离线文本检索 (grep -rnEo 或正则扫描器, 绝不执行未知 JS)"]
    H --> I["输出精确文件路径、行号与前后上下文片段"]
```

请特别留意初学者最常踩的一个认知盲区：**`Elements` 面板里的 `Ctrl+F` 并不是全局搜索！**
- 在 **Elements** 面板按下 `Ctrl+F`：只搜索当前主页面解析后的 **DOM 节点与 HTML 文本**，**完全搜不到**外链的 `.css` 样式表、外链的 `.js` 脚本以及网络接口返回的 JSON！
- 按下 **`Ctrl+Shift+F`**（macOS 为 **`Cmd+Option+F`**，或点击 DevTools 右上角三点菜单 -> `More tools` -> `Search`）：才会呼出真正的 **全局 Search 抽屉**，跨越当前页面加载的全部外部 CSS、JS、HTML 与文本响应。

> [!TIP]
> **逆向视角衔接：为什么 `Ctrl+Shift+F` 是 Web 逆向的“第一快捷键”？**
> 在真实 JS 逆向工程（例如分析接口加密参数 `X-Signature`、定位 AES/RSA 加密函数、查找隐藏的调试路由或 API 版本号）中，目标站点往往打包了数兆字节的 Webpack/Vite 代码块。专业逆向人员打开 F12 后的标准起手式，就是先在 `Network` 面板记下可疑参数名（比如 `sign` 或 `nonce`），然后立刻按 `Ctrl+Shift+F` 全站搜索该字符串，一秒锁定所有引用点并下断点分析。

---

## 二、零依赖搭建多资源本地演示站点（模拟真实多模板静态站）

为了让你亲身对比 **Elements 局部搜索**、**DevTools 全局搜索** 与 **离线递归镜像检索** 三者之间的真实差异，我们在本地临时目录（如 `/tmp/search_source_lab/`）编写一个零依赖的 Node.js 多资产演示站 `multi_asset_site.mjs`（仅监听本机 `127.0.0.1:8082`）。

这个演示站特意设计了 3 种现实审计中最典型的“隐藏分布”场景：
1. **样式表注释残留**：`/assets/css/theme-layout.css` 第 3 行遗留了一条含教学标记 `LAB_AUDIT_TOKEN{hidden_in_css_comment_demo}` 的开发注释；
2. **压缩单行脚本**：`/assets/js/vendor.min.js` 被压缩为一整行，其中混杂着未清理的内部调试路径 `/internal/debug/healthcheck`；
3. **未点击的二级页面资源**：首页有指向 `/about.html` 的导航链接，而 `/about.html` 额外加载了 `/assets/js/about-extra.js`（内含第二个教学标记 `LAB_AUDIT_TOKEN{only_loaded_on_subpage_demo}`）。**如果只在首页按 `Ctrl+Shift+F`，浏览器尚未加载 `/about.html`，根本搜不到这第二个标记！**

```javascript
// multi_asset_site.mjs —— 多资产本地演示站：用于演练 DevTools 全局检索与离线镜像扫描
// 运行方式：node multi_asset_site.mjs （仅监听本机 127.0.0.1:8082）
import http from "node:http";

// 模拟真实前端站点的多个静态资源（HTML / CSS / JS / 子页面）
const ROUTES = new Map([
  [
    "/",
    {
      type: "text/html; charset=utf-8",
      body: `<!DOCTYPE html>
<html lang="zh-CN">
<head>
  <meta charset="UTF-8">
  <title>多资产企业门户（搜索审计教学演示）</title>
  <link rel="stylesheet" href="/assets/css/base.css">
  <link rel="stylesheet" href="/assets/css/theme-layout.css">
  <script src="/assets/js/vendor.min.js" defer></script>
  <script src="/assets/js/app-config.js" defer></script>
</head>
<body>
  <header>
    <h1>Acme Web Portal（本地教学靶场）</h1>
    <nav>
      <a href="/">首页</a> |
      <a href="/about.html">关于我们（二级页面）</a>
    </nav>
  </header>
  <main>
    <p>欢迎访问演示站！本页面引用了多份样式表、压缩脚本与二级页面。</p>
    <p>提示：请对比 Elements 面板 Ctrl+F、全局搜索 Ctrl+Shift+F 与离线扫描的覆盖差异。</p>
  </main>
</body>
</html>`,
    },
  ],
  [
    "/assets/css/base.css",
    {
      type: "text/css; charset=utf-8",
      body: `/* base.css - 基础排版样式 */
body { font-family: system-ui, sans-serif; margin: 2rem; color: #222; }
header { border-bottom: 1px solid #ddd; padding-bottom: 0.75rem; }
nav a { color: #0366d6; text-decoration: none; margin-right: 0.5rem; }
`,
    },
  ],
  [
    "/assets/css/theme-layout.css",
    {
      type: "text/css; charset=utf-8",
      body: `/* theme-layout.css - 主题布局样式（模拟上线前遗留的开发注释） */
.hero-banner { background: #f6f8fa; padding: 1.5rem; border-radius: 6px; }
/* TODO(dev): 临时调试标记，发布前务必删除 -> LAB_AUDIT_TOKEN{hidden_in_css_comment_demo} */
.card-grid { display: grid; grid-template-columns: repeat(3, 1fr); gap: 1rem; }
`,
    },
  ],
  [
    "/assets/js/vendor.min.js",
    {
      type: "application/javascript; charset=utf-8",
      // 模拟构建产物被压缩为单行：中间夹杂了一段遗留调试标识
      body: `(()=>{const e={ver:"2.4.1",mode:"prod"};function t(n){return"[UI] "+n}const _legacyDebugEndpoint="/internal/debug/healthcheck";window.__UI_READY__=t(e.ver)})();`,
    },
  ],
  [
    "/assets/js/app-config.js",
    {
      type: "application/javascript; charset=utf-8",
      body: `// app-config.js —— 前端公共配置示例
window.APP_CONFIG = {
  siteName: "Acme Local Lab",
  apiBase: "/api/v1",
  // stagingBackupHint: "切勿在前端暴露测试凭据或内部接口路径"
};
`,
    },
  ],
  [
    "/about.html",
    {
      type: "text/html; charset=utf-8",
      body: `<!DOCTYPE html>
<html lang="zh-CN">
<head>
  <meta charset="UTF-8">
  <title>关于我们 - 二级页面</title>
  <link rel="stylesheet" href="/assets/css/base.css">
  <script src="/assets/js/about-extra.js" defer></script>
</head>
<body>
  <h1>关于演示站</h1>
  <p>此页面仅在点击链接或递归抓取时才会被加载。</p>
  <a href="/">返回首页</a>
</body>
</html>`,
    },
  ],
  [
    "/assets/js/about-extra.js",
    {
      type: "application/javascript; charset=utf-8",
      body: `// about-extra.js —— 仅由二级页面 /about.html 引入的额外脚本
// NOTE: 如果只停留在首页按 Ctrl+Shift+F，DevTools 并不会加载此文件！
const ABOUT_AUDIT_NOTE = "LAB_AUDIT_TOKEN{only_loaded_on_subpage_demo}";
console.log("About page module initialized.");
`,
    },
  ],
]);

const server = http.createServer((req, res) => {
  const pathname = new URL(req.url, "http://127.0.0.1:8082").pathname;
  const route = ROUTES.get(pathname);
  if (!route) {
    res.writeHead(404, { "Content-Type": "text/plain; charset=utf-8" });
    res.end("404 Not Found");
    return;
  }
  res.writeHead(200, { "Content-Type": route.type });
  res.end(route.body);
});

server.listen(8082, "127.0.0.1", () => {
  console.log("[+] 多资产演示站已启动：http://127.0.0.1:8082");
});
```

启动本地演示站：

```bash
node multi_asset_site.mjs
# 输出：
# [+] 多资产演示站已启动：http://127.0.0.1:8082
```

---

## 三、两大核心实战方法：DevTools 全局检索 vs 命令行离线镜像检索

### 方法 1：Chrome DevTools 跨文件全局搜索（`Ctrl+Shift+F`）

1. 打开浏览器访问 `http://127.0.0.1:8082/`，按 `F12` 打开 DevTools。
2. 先做一个对照实验：在 **Elements** 面板按 `Ctrl+F` 搜索 `LAB_AUDIT_TOKEN`——结果为 `0 of 0`，因为这条线索不在首页 HTML DOM 中，而是在外部 CSS 样式表里。
3. 接着按下 **`Ctrl+Shift+F`**（macOS 按 `Cmd+Option+F`）打开底部的 **Search** 抽屉：
   - 在输入框输入 `LAB_AUDIT_TOKEN` 并回车，DevTools 会瞬间扫描当前页面加载的全部 5 个资源，列出命中文件 `theme-layout.css` 及对应行号；
   - 如果想按模式匹配，可勾选输入框右侧的 **`.*`（Use Regular Expression）** 与 **`Aa`（Match Case）**，例如输入 `/internal/[a-zA-Z0-9_/-]+` 即可命中 `vendor.min.js`；
   - 点击 `vendor.min.js` 的搜索结果条目，DevTools 会自动跳转到 **Sources** 面板，并在压缩代码下方提示点击 **`{}`（Pretty-print）** 将单行代码格式化为易读的多行结构。

**局限性观察**：请注意，上述操作在首页只搜到了 `theme-layout.css` 中的第一个标记，却**没有搜到** `/assets/js/about-extra.js` 里的第二个标记——因为用户还没有点进 `/about.html`，浏览器自然没有把那个文件拉进内存。这正是我们需要方法 2 和方法 3 的根本原因！

### 方法 2：终端 `wget` 递归镜像 + `grep` 全量文本检索

在 John Hammond 的 `search-source` 题解视频及真实安全审计中，面对由大量静态页面和样式脚本组成的授权目标站点，用终端工具把同源资源**递归镜像到独立临时目录**再配合 `grep` / `ripgrep (rg)` 搜索，往往比在浏览器里点几十个链接更快、更彻底：

```bash
# 1. 创建隔离目录，将本地靶场的同源静态资源递归镜像下来
# 参数说明：
#   -q      静默模式，减少冗余进度输出
#   -r      开启递归下载（沿页面链接抓取子页面）
#   -np     (--no-parent) 禁止向上级父目录越界抓取
#   -l 2    限制递归最大深度为 2 层，防止失控抓太深
#   -p      (--page-requisites) 一并拉取渲染页面所需的 CSS/JS 等依赖资源
#   -P dir  指定下载保存的目标目录
mkdir -p /tmp/site_mirror
wget -q -r -np -l 2 -p -P /tmp/site_mirror http://127.0.0.1:8082/

# 2. 查看镜像下来的所有文件清单
find /tmp/site_mirror -type f | sort
```

本地实测抓取文件清单如下——连未点击的 `/about.html` 和 `/assets/js/about-extra.js` 也完整落盘了：

```text
/tmp/site_mirror/127.0.0.1:8082/about.html
/tmp/site_mirror/127.0.0.1:8082/assets/css/base.css
/tmp/site_mirror/127.0.0.1:8082/assets/css/theme-layout.css
/tmp/site_mirror/127.0.0.1:8082/assets/js/about-extra.js
/tmp/site_mirror/127.0.0.1:8082/assets/js/app-config.js
/tmp/site_mirror/127.0.0.1:8082/assets/js/vendor.min.js
/tmp/site_mirror/127.0.0.1:8082/index.html
```

接着执行全目录递归正则检索：

```bash
# 3. 常规全局正则检索（-r 递归, -n 显示行号, -E 扩展正则）
grep -rnE "LAB_AUDIT_TOKEN\{[^}]+\}" /tmp/site_mirror

# 4. 针对压缩成单行的 .min.js：使用 -o 只输出匹配子串及前后各 25 字符上下文，防止几万字节整行刷屏
grep -rnEo ".{0,25}/internal/[a-zA-Z0-9_/-]+.{0,25}" /tmp/site_mirror
```

本地实测终端输出：

```text
/tmp/site_mirror/127.0.0.1:8082/assets/css/theme-layout.css:3:/* TODO(dev): 临时调试标记，发布前务必删除 -> LAB_AUDIT_TOKEN{hidden_in_css_comment_demo} */
/tmp/site_mirror/127.0.0.1:8082/assets/js/about-extra.js:3:const ABOUT_AUDIT_NOTE = "LAB_AUDIT_TOKEN{only_loaded_on_subpage_demo}";

/tmp/site_mirror/127.0.0.1:8082/assets/js/vendor.min.js:1:st _legacyDebugEndpoint="/internal/debug/healthcheck";window.__UI_READY__=t(e
```

两条线索（包括隐藏在二级页面 JS 里的第二条）以及单行压缩 JS 中的内部调试路径全部精准命中，且输出干净利落。

### 方法 3：零依赖 Python 静态资产爬取与敏感模式扫描器

当你需要自定义多组扫描规则、严格校验同源边界、且不想在磁盘留下大量临时镜像文件时，可以用 Python 标准库写一个轻量级内存态静态扫描器 `web_asset_scanner.py`（纯文本读取，**绝对不执行目标站点的任何 JavaScript**）：

```python
# web_asset_scanner.py —— 零依赖静态资产递归抓取与敏感模式扫描器（仅读取文本，不执行 JS）
from collections import deque
from html.parser import HTMLParser
import re
import urllib.parse
import urllib.request

START_URL = "http://127.0.0.1:8082/"
MAX_PAGES = 30  # 限制抓取上限，防止无限循环

# 静态审计规则库（可根据实际授权审计或学习场景扩展）
AUDIT_RULES = [
    ("教学标记 (LAB_AUDIT_TOKEN)", re.compile(r"LAB_AUDIT_TOKEN\{[^}]+\}")),
    ("疑似内部调试路径", re.compile(r"/internal/[a-zA-Z0-9_/-]+")),
    ("疑似待清理 TODO/FIXME 注释", re.compile(r"(?:TODO|FIXME)[^\n]{0,80}", re.IGNORECASE)),
]


class AssetLinkExtractor(HTMLParser):
    """使用标准库 HTMLParser 提取页面引用的同源链接与静态资源。"""

    def __init__(self) -> None:
        super().__init__()
        self.refs: list[str] = []

    def handle_starttag(self, tag: str, attrs: list[tuple[str, str | None]]) -> None:
        attr_map = dict(attrs)
        # 提取 <a>/<link> 的 href，以及 <script>/<img> 的 src
        if tag in ("a", "link") and attr_map.get("href"):
            self.refs.append(attr_map["href"])
        elif tag in ("script", "img") and attr_map.get("src"):
            self.refs.append(attr_map["src"])


def is_same_origin(base_url: str, target_url: str) -> bool:
    """严格限定同源（协议 + 主机 + 端口一致），避免越界抓取外部站点。"""
    b = urllib.parse.urlparse(base_url)
    t = urllib.parse.urlparse(target_url)
    return (b.scheme, b.netloc) == (t.scheme, t.netloc)


def scan_text(url_path: str, content: str) -> list[tuple[int, str, str]]:
    """逐行匹配审计规则，并对超长压缩行截取上下文窗口，避免终端刷屏。"""
    hits: list[tuple[int, str, str]] = []
    for line_no, line in enumerate(content.splitlines(), start=1):
        for rule_name, pattern in AUDIT_RULES:
            for match in pattern.finditer(line):
                start = max(0, match.start() - 25)
                end = min(len(line), match.end() + 25)
                snippet = line[start:end].strip()
                hits.append((line_no, rule_name, snippet))
    return hits


def crawl_and_audit(start_url: str) -> None:
    queue: deque[str] = deque([start_url])
    visited: set[str] = set()

    while queue and len(visited) < MAX_PAGES:
        url = queue.popleft()
        if url in visited:
            continue
        visited.add(url)

        try:
            with urllib.request.urlopen(url, timeout=5) as resp:
                ctype = resp.headers.get("Content-Type", "")
                raw = resp.read()
                text = raw.decode("utf-8", errors="replace")
        except Exception as exc:
            print(f"[!] 请求失败 {url}: {exc}")
            continue

        path = urllib.parse.urlparse(url).path or "/"
        print(f"[+] 已拉取 ({len(raw):4d} bytes) {path}  [{ctype.split(';')[0]}]")

        # 对所有文本资产执行静态规则扫描
        for line_no, rule_name, snippet in scan_text(path, text):
            print(f"    -> 命中 [{rule_name}] {path}:{line_no} | ...{snippet}...")

        # 若为 HTML 文档，继续提取其中引用的 CSS/JS/子页面链接加入队列
        if "text/html" in ctype:
            parser = AssetLinkExtractor()
            parser.feed(text)
            for ref in parser.refs:
                next_url = urllib.parse.urljoin(url, ref).split("#")[0]
                if is_same_origin(start_url, next_url) and next_url not in visited:
                    queue.append(next_url)

    print(f"\n[*] 静态审计完成，共检查 {len(visited)} 个同源资源。")


if __name__ == "__main__":
    crawl_and_audit(START_URL)
```

运行 `python3 web_asset_scanner.py` 的实测输出：

```text
[+] 已拉取 ( 824 bytes) /  [text/html]
[+] 已拉取 ( 246 bytes) /assets/css/base.css  [text/css]
[+] 已拉取 ( 348 bytes) /assets/css/theme-layout.css  [text/css]
    -> 命中 [教学标记 (LAB_AUDIT_TOKEN)] /assets/css/theme-layout.css:3 | ...(dev): 临时调试标记，发布前务必删除 -> LAB_AUDIT_TOKEN{hidden_in_css_comment_demo} */...
    -> 命中 [疑似待清理 TODO/FIXME 注释] /assets/css/theme-layout.css:3 | .../* TODO(dev): 临时调试标记，发布前务必删除 -> LAB_AUDIT_TOKEN{hidden_in_css_comment_demo} */...
[+] 已拉取 ( 160 bytes) /assets/js/vendor.min.js  [application/javascript]
    -> 命中 [疑似内部调试路径] /assets/js/vendor.min.js:1 | ...st _legacyDebugEndpoint="/internal/debug/healthcheck";window.__UI_READY__=t(e...
[+] 已拉取 ( 207 bytes) /assets/js/app-config.js  [application/javascript]
[+] 已拉取 ( 386 bytes) /about.html  [text/html]
[+] 已拉取 ( 287 bytes) /assets/js/about-extra.js  [application/javascript]
    -> 命中 [教学标记 (LAB_AUDIT_TOKEN)] /assets/js/about-extra.js:3 | ...onst ABOUT_AUDIT_NOTE = "LAB_AUDIT_TOKEN{only_loaded_on_subpage_demo}";...

[*] 静态审计完成，共检查 7 个同源资源。
```

> [!TIP]
> **逆向视角衔接：当静态爬虫遇上单页应用（SPA）动态路由与懒加载分片**
> 传统的 HTML `<a>` 标签提取适用于多页模板站点；而面对 React / Vue 打包的 SPA（单页应用），路由表和按需加载的分片文件名（例如 `chunk-4f8a1b.js`）通常写在主入口 `app.js` 或 `manifest.json` 里。此时可以先用 DevTools 全局搜索 `import(`、`.chunk.js` 或 `routes`，把动态分片清单提取出来，再统一拉取做静态分析——这种“动态发现资产清单 + 离线静态搜索”的组合拳，正是大型前端逆向的标准套路。

---

> [!WARNING]
> **常见坑点与避坑指南**
> 1. **混淆 Elements 搜索与全局搜索**：在 Elements 面板按 `Ctrl+F` 永远搜不到 `.css` 和 `.js` 文件内容；务必确认打开的是底部抽屉里的全局 **Search（`Ctrl+Shift+F`）** 面板。
> 2. **未控制递归边界的抓取风险**：使用 `wget -r` 时如果忘记加 `-np`（不越级到父目录）、`-l`（限制深度）和同源域名约束，很容易演变成大范围无序请求。务必只在**本地实验环境或明确授权的靶场范围**内使用，并在实验后及时清理 `/tmp/site_mirror`。
> 3. **单行压缩文件淹没输出**：遇到几百 KB 压缩在一行的 `.min.js` / `.min.css` 时，直接运行普通 `grep -rn` 会把整行几十万字符倾泻到终端导致难以阅读；记得加上 `-o` 并用 `.{0,40}pattern.{0,40}` 截取局部上下文，或改用支持 `--max-columns` 截断的 `ripgrep (rg)`。

---

## 四、蓝队工程防御：如何在构建与发布阶段杜绝前端静态资源信息泄露？

从安全研发与蓝队视角看，本课暴露的风险归属于 **CWE-200（敏感信息暴露）** 与 **CWE-615（源码注释中包含敏感信息）**。在真实生产项目中，开发者经常在 CSS/JS 注释里写下内部测试环境地址、临时绕过参数、后端微服务拓扑，甚至不小心将 `.env` 或 Source Map（`.map`）一同同步到了公网 CDN。

要从工程流程上系统性杜绝这类泄露，建议建立四层发布防线：

1. **构建期自动剥离注释与死代码**：配置生产打包工具（Vite / Webpack / esbuild / Terser / cssnano）默认移除开发注释（仅保留法律声明注释 `/*! ... */`）并启用 Tree-Shaking 删除未使用的调试分支。
2. **严禁向公网发布 Source Map 与备份文件**：生产构建若需要线上错误堆栈还原，应开启 `hidden-source-map` 并将 `.map` 文件上传至受控的私有错误监控系统（如 Sentry），构建完成后立即从公网部署目录 `dist/` 删除 `.map`、`.bak`、`.old` 等文件。
3. **前后端环境变量硬隔离**：现代构建框架（如 Vite 的 `VITE_*` 前缀规范）要求只有显式标记为公开前端变量的字段才会被打进客户端产物，任何 API 私钥、数据库凭据或内网密钥都绝不可进入前端构建上下文。
4. **接入 CI/CD 发布前安全门禁（Pre-Release Secret Gate）**：在自动化部署前的最后一步，对最终生成的静态产物目录 `dist/` 执行自动扫描，只要命中禁止文件类型或敏感模式即返回非零退出码并阻断上线。

下面是一个可直接集成到 CI 流水线的轻量静态门禁示例 `ci_dist_secret_check.py`：

```python
# ci_dist_secret_check.py —— CI/CD 构建产物发布前静态安全门禁示例
from pathlib import Path
import re
import sys

# 需要拦截的高风险文件后缀与内容特征
# 注：点文件 .env 在 pathlib 中 .suffix 为空，.env.local 的 .suffix 为 .local，因此需额外按文件名匹配
FORBIDDEN_SUFFIXES = {".map", ".bak", ".old", ".env"}
SECRET_PATTERNS = [
    ("遗留调试标记", re.compile(r"LAB_AUDIT_TOKEN\{[^}]+\}")),
    ("疑似内部调试接口", re.compile(r"/internal/debug/")),
    ("疑似私钥头", re.compile(r"-----BEGIN (?:RSA |EC )?PRIVATE KEY-----")),
]


def check_dist_dir(dist_dir: Path) -> int:
    violations = 0
    for file_path in sorted(dist_dir.rglob("*")):
        if not file_path.is_file():
            continue
        # 检查禁止直接发布到公网目录的文件类型与点文件（例如 .map、.env、.env.local）
        name_lower = file_path.name.lower()
        if (
            name_lower == ".env"
            or name_lower.startswith(".env.")
            or file_path.suffix.lower() in FORBIDDEN_SUFFIXES
        ):
            print(f"[FAIL] 禁止发布文件类型：{file_path}")
            violations += 1
            continue
        if file_path.suffix.lower() in {".html", ".css", ".js", ".json"}:
            text = file_path.read_text(encoding="utf-8", errors="replace")
            for line_no, line in enumerate(text.splitlines(), start=1):
                for label, pattern in SECRET_PATTERNS:
                    if pattern.search(line):
                        print(f"[FAIL] {label} -> {file_path}:{line_no}")
                        violations += 1
    return violations


if __name__ == "__main__":
    target = Path(sys.argv[1]) if len(sys.argv) > 1 else Path("./dist")
    count = check_dist_dir(target)
    if count > 0:
        print(f"\n[!] 检测到 {count} 处敏感信息/高风险产物违规，阻断本次发布！")
        sys.exit(1)
    print("[OK] 前端构建产物安全门禁检查通过。")
```

拿刚才镜像出来的本地靶场目录测试这道门禁脚本，实测输出如下：

```text
[FAIL] 遗留调试标记 -> /tmp/site_mirror/127.0.0.1:8082/assets/css/theme-layout.css:3
[FAIL] 遗留调试标记 -> /tmp/site_mirror/127.0.0.1:8082/assets/js/about-extra.js:3
[FAIL] 疑似内部调试接口 -> /tmp/site_mirror/127.0.0.1:8082/assets/js/vendor.min.js:1

[!] 检测到 3 处敏感信息/高风险产物违规，阻断本次发布！
```

只要返回码为 `1`，CI 流水线就会自动中止部署，把潜在的前端信息泄露扼杀在上线之前。

---

## 课后动手小练习

### 练习 1：为什么有时在 CSS 里藏有线索，但 `curl http://target/` 却搜不到？
某初学者在对一个网站做静态审计时，只运行了 `curl -sS http://127.0.0.1:8082/ | grep "LAB_AUDIT_TOKEN"`，发现没有任何输出，于是判定站点里没有该关键字。请指出这一做法的根本疏漏，并给出两种正确的排查方式。

<details><summary>点击查看参考答案与解析</summary>

`curl` 单次请求只下载主文档 `/` 返回的 **单个 HTML 文本**，不会解析 HTML 中的 `<link rel="stylesheet" href="...">`、`<script src="...">` 和 `<a href="...">`，更不会自动拉取这些外部静态资源与二级页面。因此写在外部 `.css`、外部 `.js` 或子页面里的内容完全不会被检索到。

两种正确的排查方式：
1. **浏览器侧**：用 Chrome 打开页面，先浏览关键页面/导航触发资源加载，再用 **`Ctrl+Shift+F`**（DevTools 全局 Search 面板）跨所有已加载的 HTML/CSS/JS/XHR 资源执行检索；
2. **终端离线侧**：使用 `wget -r -np -l 2 -p` 将同源静态资产镜像到隔离目录后再执行 `grep -rnE`，或运行类似本文的 Python 静态同源抓取扫描器（遍历 `<link>`、`<script>`、`<a>`）执行全量文本扫描。

</details>

### 练习 2：扩展 `web_asset_scanner.py` 以解析 CSS 内的 `@import` 与 `url(...)` 引用
在本文的 `AssetLinkExtractor` 中，脚本只解析了 HTML 里的 `<a>`、`<link>`、`<script>` 和 `<img>`。如果某个样式表 `/assets/css/main.css` 内部通过 `@import url("/assets/css/secret-theme.css");` 引入了另一份子样式表，如何用最少的代码增强扫描器，使其也能递归抓取 CSS 中引用的同源样式文件？

<details><summary>点击查看参考答案与解析</summary>

可以在 `crawl_and_audit()` 中针对 `Content-Type` 包含 `text/css` 的响应补充一段轻量正则提取逻辑，将提取出的相对或绝对路径交给 `urllib.parse.urljoin` 并做同源校验后加入 BFS 队列：

```python
if "text/css" in ctype:
    # 匹配 @import "path.css" 或 @import url("path.css")
    css_imports = re.findall(
        r'@import\s+(?:url\()?["\']?([^"\')\s;]+)["\']?\)?',
        text,
        re.IGNORECASE,
    )
    for ref in css_imports:
        next_url = urllib.parse.urljoin(url, ref).split("#")[0]
        if is_same_origin(start_url, next_url) and next_url not in visited:
            queue.append(next_url)
```

这样既保持了纯静态文本分析（无需引入任何浏览器内核或执行风险），又能完整覆盖嵌套 CSS 依赖图。

</details>

### 练习 3：思考题——为什么压缩后的 `.min.js` 与 Source Map（`.map`）常在安全审计中成对出现？
许多前端项目在上线前使用了压缩工具把变量名缩短为 `a, b, c` 并删去了所有注释，但安全审计员检查 `Network` 或静态目录时，却往往先寻找脚本文件末尾的 `//# sourceMappingURL=...` 注释。请说明这行注释的作用及其在蓝队安全加固中的处理建议。

<details><summary>点击查看参考答案与解析</summary>

`//# sourceMappingURL=app.min.js.map` 是前端构建工具生成的 Source Map 指针。当开发者打开 Chrome DevTools 时，浏览器会自动根据这个地址请求 `.map` 文件；如果该 `.map` 文件被一并部署到了公开 Web 目录，里面往往完整保存着**压缩前的原始目录结构、未混淆的 TypeScript/ES6 源代码、原始变量名甚至源码注释**，相当于把前端工程源码原封不动地公开给了所有访问者。

**蓝队加固建议**：
- 生产构建禁用公网可访问的 Source Map（如 Webpack 配置 `devtool: false` 或 `hidden-source-map`，Vite 配置 `build.sourcemap: 'hidden'`）；
- 若运维监控需要还原线上报错堆栈，应在 CI 流水线中将 `.map` 文件上传至内网/私有监控服务（如 Sentry），并随后将其从公网部署包中彻底删除（配合本文第四节的 `FORBIDDEN_SUFFIXES = {".map", ...}` 门禁自动校验）。

</details>

<!-- NEXT_STEP_NAV_START -->
---

> ⬅️ 上一课：[客户端 JavaScript 硬编码凭据与本地鉴权缺陷剖析](./03-passwords-in-client-side-javascript-picoctf-2022-14-local.md) ｜ 📖 [本课目录](./README.md) ｜ ➡️ 下一课：[路径遍历与本地文件包含原理、流量观测与防御](./05-local-file-inclusion-picoctf-2022-33-forbidden-paths.md)
