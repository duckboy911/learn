# 第 1 课：前端三件套与外部资源引入分析——HTML、CSS 与 JavaScript（HTML, CSS & JavaScript — PicoCTF 2022 #12 'includes'）

> 📍 **当前位置**：[首页](../../README.md) › [🧭 通关向导](../../LEARNING-PATH.md) › [补充支线](../README.md) › [W.4 Web 逆向与安全题解入门（PicoCTF Web）](./README.md) › 第 1 / 10 课

> | 项目 | 内容 |
> | :--- | :--- |
> | **所属阶段** | [补充支线：Web / JavaScript 逆向方向](../README.md) |
> | **所属课程** | [W.4 Web 安全与逆向题解入门 — John Hammond PicoCTF 2022 Web](./README.md)（第 1 / 10 课） |
> | **原视频 / 课程直达链接** | [HTML, CSS & JavaScript (PicoCTF 2022 #12 'includes')](https://www.youtube.com/watch?v=GMCn-XB1k0M&list=PL1H1sBF1VAKXlstTqPdp9L-CfyGoAu80J&index=1) |
> | **时长 / 章节范围** | 7:10（PicoCTF 2022 Web 入门专题 `#12 'includes'` 核心前端机制与静态资源审计） |
> | **前置知识** | HTML / CSS / JavaScript 基础（建议先修 W.1）、Chrome DevTools 面板基础（建议先修 W.2） |
> | **资料溯源与严谨度标注** | 基于本集原视频元数据与对应核心逆向技术原理编写，原样本逐帧细节与偏移请对照原视频；本文本地 HTML/CSS/JS 演示页、`curl` 观测输出与 Node.js 离线审计脚本均在本地 Linux 环境（Python 3.12 + Node.js 18 + curl 8.5）实测验证 |

## 本节学习目标

学完本课后，你将能够：

1. 说明现代网页如何通过 `<link>` 与 `<script>` 标签将结构（HTML）、样式（CSS）与逻辑（JavaScript）拆分为多文件加载，并梳理浏览器发起二次 HTTP 请求的完整链路。
2. 熟练使用 Chrome DevTools 的 **Sources** 资源树与 **Network** 面板，以及终端 `curl` 命令只读获取网页引入的全部静态资源。
3. 理解前端 **客户端信任边界（Client-Side Trust Boundary）** 的本质：任何发送至浏览器的静态文件及其注释对访问者均完全透明。
4. 编写离线 Node.js 静态审计脚本，在不执行未知脚本的前提下排查本地前端构建产物中的外部引用与残留注释，建立安全发布防线。

## 核心英文术语对照表

| 英文术语 | 中文含义 | 本课核心理解 |
| :--- | :--- | :--- |
| **HTML (HyperText Markup Language)** | 超文本标记语言 | 定义网页骨架与文档结构，并通过 `<link>`、`<script>` 声明外部依赖文件 |
| **CSS (Cascading Style Sheets)** | 层叠样式表 | 控制页面布局、配色与字体，作为纯文本静态资源被浏览器独立下载 |
| **JavaScript (JS)** | 客户端脚本语言 | 负责网页交互逻辑与接口调用，在用户本地浏览器的 JS 引擎中明文或压缩执行 |
| **External Resource Inclusion** | 外部资源引入 | 主 HTML 通过相对或绝对路径引用独立 CSS/JS 文件的模块化组织方式 |
| **Client-Side Asset** | 客户端静态资源 | 由 Web 服务器直接下发给浏览器的所有文件，本质上属于公开可见数据 |
| **Relative Path / Base URL** | 相对路径 / 基准地址 | 决定浏览器依据当前页面目录或 `<base>` 标签拼接目标资源 URL 的解析规则 |
| **MIME Type (`Content-Type`)** | 媒体类型响应头 | 服务端告知浏览器响应体类别的标识（如 `text/html`、`text/css`、`text/javascript`） |
| **Sources Panel** | 源码面板 | Chrome DevTools 中按域名与目录树归类展示当前页面已加载全部静态文件的面板 |
| **Client-Side Trust Boundary** | 客户端信任边界 | 安全架构红线：凡离开服务端进入用户浏览器的字节均不再受服务端机密保护 |
| **Comment Stripping / Minification** | 注释剥离与代码压缩 | 前端构建工具在生产发布前移除注释、空白并压缩体积的常见防御性工程步骤 |

---

## 一、原课核心主题拆解：网页为何是“多文件拼装”而成？

在 John Hammond 的 PicoCTF 2022 Web 系列第 1 课（对应入门题 `#12 'includes'`）中，核心教学目标聚焦于 Web 逆向与安全审计的第一条基本常识：**现代网页并非单一文件，而是由入口 HTML 串联外部 CSS 与 JavaScript 共同拼装而成。**

当你在浏览器地址栏输入网址并按下回车时，服务端并不会把所有样式与脚本自动合并后一次性返回，而是遵循多轮 HTTP 请求加载机制：

```mermaid
flowchart LR
    A["用户访问入口 URL"] --> B["GET /index.html"]
    B --> C["浏览器解析 HTML 标签"]
    C --> D["发现 link 标签引入 style.css"]
    C --> E["发现 script 标签引入 script.js"]
    D --> F["二次请求 GET /style.css"]
    E --> G["二次请求 GET /script.js"]
    F --> H["汇入 DevTools Sources 与 Network 面板"]
    G --> H
```

从安全机理角度看，这一“多文件引入（Includes）”架构直接引出一个高频认知误区：部分新手开发者以为只有页面上能直接看到的文字或主 HTML 里的内容才对外暴露，因而无意间把调试注释、内部接口路径或配置片段遗留在独立的 `style.css` 或 `script.js` 文件中。然而，只要浏览器需要渲染样式或执行交互，就必然通过标准 HTTP `GET` 请求把这些文件原封不动地下载到本地内存，访问者无需任何特殊权限即可完整阅读。

> [!TIP]
> **逆向视角衔接：不要只盯着 `index.html`！**
> 在真实的 Web 逆向与前端代码审计中，入口 HTML 往往只有几十行空壳（特别是单页应用 SPA），真正的接口签名、状态校验、路由映射和调试残留几乎全部藏在外部引入的 `.js` 与 `.css` 文件里。进入任何目标站点的第一步，应当是打开 `DevTools -> Sources` 查看完整的文件目录树，或在 `Network` 面板开启 `Disable cache` 刷新页面，清点所有加载成功的静态资产。

---

## 二、本地零风险教学实验：复现多文件加载与只读观测

为了在不依赖外部靶场的前提下直观理解资源引入机制，我们在本地 `/tmp/web_includes_lab` 目录搭建一个零依赖的教学演示站点，并分别从浏览器与终端两个视角完成只读观测。

### 1. 创建本地教学演示页面（HTML + CSS + JS）

首先将以下入口文档保存为 `/tmp/web_includes_lab/index.html`，通过 `<link>` 与 `<script>` 显式引入外部资源：

```html
<!DOCTYPE html>
<html lang="zh-CN">
<head>
  <meta charset="UTF-8" />
  <title>静态资源引入教学演示页</title>
  <!-- 通过 link 标签引入外部 CSS 样式表 -->
  <link rel="stylesheet" href="style.css" />
</head>
<body>
  <main class="card">
    <h1>Web 前端三件套教学演示</h1>
    <p>打开浏览器 DevTools 的 Network 与 Sources 面板，观察页面加载了哪些外部文件。</p>
    <button id="greetingBtn" type="button">触发交互提示</button>
    <p id="statusText"></p>
  </main>
  <!-- 通过 script 标签引入外部 JavaScript 脚本 -->
  <script src="script.js"></script>
</body>
</html>
```

接着将以下被引入的外部样式表保存为 `/tmp/web_includes_lab/style.css`（以下标记仅作为本地教学占位示例）：

```css
/* 基础卡片布局样式 */
body {
  font-family: system-ui, sans-serif;
  background-color: #f6f8fa;
  color: #1f2328;
  margin: 2rem;
}

.card {
  max-width: 560px;
  padding: 1.5rem;
  border: 1px solid #d0d7de;
  border-radius: 8px;
  background-color: #ffffff;
}

/* [教学示例] 开发者误留在样式表中的内部标记：DEMO_TOKEN_PART_1_CSS */
```

再将以下交互脚本保存为 `/tmp/web_includes_lab/script.js`：

```javascript
// 页面交互脚本：为按钮绑定点击事件
document.addEventListener("DOMContentLoaded", () => {
  const btn = document.getElementById("greetingBtn");
  const status = document.getElementById("statusText");

  btn.addEventListener("click", () => {
    // 客户端逻辑直接运行在浏览器中，源码对访问者完全可见
    status.textContent = "已执行外部 script.js 中的事件处理函数。";
  });
});

// [教学示例] 开发者误留在脚本中的调试标记：DEMO_TOKEN_PART_2_JS
```

### 2. 启动本地静态服务与终端 `curl` 只读观测

使用 Python 内置标准模块仅在本地回环地址 `127.0.0.1` 启动临时静态服务（不会对外网暴露）：

```bash
# 仅绑定本地 127.0.0.1，端口 18081，托管本地教学目录
python3 -m http.server 18081 --bind 127.0.0.1 --directory /tmp/web_includes_lab
```

打开另一个终端窗口，依次使用 `curl` 观察入口 HTML 与被引入静态资源的原始 HTTP 响应。先看 `style.css` 的完整响应头与响应体（`-i` 选项用于一并打印 HTTP Header）：

```bash
# 查看外部样式表的 HTTP 响应头（重点关注 Content-Type）与完整正文
curl -i -sS http://127.0.0.1:18081/style.css
```

本地实测输出如下：

```text
HTTP/1.0 200 OK
Server: SimpleHTTP/0.6 Python/3.12.3
Date: Sat, 05 Dec 2026 20:34:02 GMT
Content-type: text/css
Content-Length: 363
Last-Modified: Sat, 05 Dec 2026 20:34:01 GMT

/* 基础卡片布局样式 */
body {
  font-family: system-ui, sans-serif;
  background-color: #f6f8fa;
  color: #1f2328;
  margin: 2rem;
}

.card {
  max-width: 560px;
  padding: 1.5rem;
  border: 1px solid #d0d7de;
  border-radius: 8px;
  background-color: #ffffff;
}

/* [教学示例] 开发者误留在样式表中的内部标记：DEMO_TOKEN_PART_1_CSS */
```

同样，使用 `curl -sS http://127.0.0.1:18081/script.js` 可直接读取未执行的原始 JS 源码：

```text
// 页面交互脚本：为按钮绑定点击事件
document.addEventListener("DOMContentLoaded", () => {
  const btn = document.getElementById("greetingBtn");
  const status = document.getElementById("statusText");

  btn.addEventListener("click", () => {
    // 客户端逻辑直接运行在浏览器中，源码对访问者完全可见
    status.textContent = "已执行外部 script.js 中的事件处理函数。";
  });
});

// [教学示例] 开发者误留在脚本中的调试标记：DEMO_TOKEN_PART_2_JS
```

如果改在 Chrome 浏览器中打开 `http://127.0.0.1:18081/` 并按 `F12`：
- **Network 面板**：按时间顺序列出 `127.0.0.1`（`document`）、`style.css`（`stylesheet`）与 `script.js`（`script`）三条独立请求，且 `style.css` 与 `script.js` 的 **Initiator（发起源）** 均精确指向 `index.html` 对应的标签行号。
- **Sources 面板 -> Page 页签**：自动展开 `127.0.0.1:18081` 目录树，直接点击即可并排审阅三份文件的全部源码与注释。

> [!WARNING]
> **安全红线与常见坑点：静态分析优先，切勿在宿主机直接执行未知 JS！**
> 1. **禁止直接 `node` 或 `eval` 未知脚本**：当分析来历不明的外部网页样本时，应始终通过 `curl` 下载到本地文本后以静态方式阅读（或参考前置 W.3 混淆 JS 课程介绍的离线静态解码与后续进阶 AST 分析），切忌直接把未知前端脚本丢进宿主机 Node.js 环境中运行，以免触发恶意系统调用或外联行为。
> 2. **留意相对路径与根路径差异**：`href="style.css"` 相对当前页面目录解析，而 `href="/assets/style.css"` 从站点根目录解析；若页面存在 `<base href="...">` 标签，所有相对路径的基准都会被统一改写。

---

## 三、安全根因与防御性工程实践：构建期注释审计与资产净化

从安全分类上看，这类前端资源泄露主要归属于高层次的 **敏感信息暴露（Information Exposure）** 与 **客户端信任边界失效** 问题。无论文件扩展名是 `.html`、`.css` 还是 `.js`，只要托管在公开 Web 静态目录下并被页面引用，就不具备任何保密性。

在现代蓝队与研发安全（DevSecOps）实践中，防范此类泄露的核心思路分为两层：
1. **架构隔离**：任何凭据、内部管理端点、业务校验密钥与核心权限判断必须严格驻留在服务端，绝不写入前端源码或注释。
2. **构建净化与发布前审计**：在 CI/CD 流水线中启用压缩工具（如 Vite / Terser / cssnano）自动剥离注释与调试代码，关闭生产环境的公网 Source Map（`.map`）暴露，并在发布前执行静态资源扫描。

下面编写一个零依赖的离线防御审计脚本 `audit_assets.mjs`。它仅读取本地静态目录文件（**不执行任何待测 JS，不发起任何网络请求**），自动解析 `index.html` 的外部引入清单并汇总所有客户端可见注释，适合集成到构建检查中：

```javascript
// 文件路径：/tmp/web_includes_lab/audit_assets.mjs
// 防御性静态审计脚本：离线扫描本地前端静态资源中的残留注释与外部引用
import fs from "node:fs";
import path from "node:path";

const targetDir = process.argv[2] || ".";

// 提取 HTML 中通过 <link href=...> 与 <script src=...> 引入的本地资源路径
function extractIncludes(htmlText) {
  const refs = [];
  const pattern = /<(?:link[^>]+href|script[^>]+src)=["']([^"']+)["']/gi;
  for (const match of htmlText.matchAll(pattern)) {
    refs.push(match[1]);
  }
  return refs;
}

// 按文件类型离线提取注释，不执行任何前端代码（避免宿主机风险）
function extractComments(ext, content) {
  const findings = [];
  let regex;
  if (ext === ".html") {
    regex = /<!--[\s\S]*?-->/g;
  } else if (ext === ".css") {
    regex = /\/\*[\s\S]*?\*\//g;
  } else if (ext === ".js") {
    regex = /\/\*[\s\S]*?\*\/|(?<!:)\/\/[^\n]*/g;
  } else {
    return findings;
  }
  for (const m of content.matchAll(regex)) {
    const lineNum = content.slice(0, m.index).split("\n").length;
    findings.push({ line: lineNum, text: m[0].trim() });
  }
  return findings;
}

// 1. 解析入口 HTML 的外部依赖清单
const entryPath = path.join(targetDir, "index.html");
const htmlContent = fs.readFileSync(entryPath, "utf8");
const includedAssets = extractIncludes(htmlContent);
console.log("[1] 入口 index.html 声明的外部资源:", includedAssets);

// 2. 逐个静态检查入口文件与被引入文件中的注释内容
const filesToCheck = ["index.html", ...includedAssets];
console.log("\n[2] 客户端可见注释审计报告:");
for (const relPath of filesToCheck) {
  const fullPath = path.resolve(targetDir, relPath);
  // 防御路径穿越：确保仅读取目标目录内的静态文件
  if (!fullPath.startsWith(path.resolve(targetDir) + path.sep)) {
    console.log(`  - [跳过] 非目标目录内路径: ${relPath}`);
    continue;
  }
  if (!fs.existsSync(fullPath)) {
    console.log(`  - [缺失] 未找到文件: ${relPath}`);
    continue;
  }
  const ext = path.extname(fullPath).toLowerCase();
  const content = fs.readFileSync(fullPath, "utf8");
  const comments = extractComments(ext, content);
  console.log(`  文件: ${relPath} (发现 ${comments.length} 条注释)`);
  for (const item of comments) {
    console.log(`    第 ${item.line} 行: ${item.text}`);
  }
}
```

运行 `node /tmp/web_includes_lab/audit_assets.mjs /tmp/web_includes_lab` 的实测输出：

```text
[1] 入口 index.html 声明的外部资源: [ 'style.css', 'script.js' ]

[2] 客户端可见注释审计报告:
  文件: index.html (发现 2 条注释)
    第 6 行: <!-- 通过 link 标签引入外部 CSS 样式表 -->
    第 16 行: <!-- 通过 script 标签引入外部 JavaScript 脚本 -->
  文件: style.css (发现 2 条注释)
    第 1 行: /* 基础卡片布局样式 */
    第 17 行: /* [教学示例] 开发者误留在样式表中的内部标记：DEMO_TOKEN_PART_1_CSS */
  文件: script.js (发现 3 条注释)
    第 1 行: // 页面交互脚本：为按钮绑定点击事件
    第 7 行: // 客户端逻辑直接运行在浏览器中，源码对访问者完全可见
    第 12 行: // [教学示例] 开发者误留在脚本中的调试标记：DEMO_TOKEN_PART_2_JS
```

实验结束后，记得停止临时 Python 服务并执行 `rm -rf /tmp/web_includes_lab` 清理临时目录。

> [!TIP]
> **逆向与蓝队双重视角：关注 `.map`（Source Map）文件暴露**
> 许多前端工程虽然在生产环境对 `.js` 与 `.css` 开启了压缩，但误把 `.js.map` 或 `.css.map` 一同部署到公网静态目录。只要文件末尾保留 `//# sourceMappingURL=...` 注释，浏览器 DevTools 就会自动加载映射文件并完整还原压缩前的原始目录结构与源码注释；在发布流水线中应将 Source Map 仅上传至私有错误监控平台，切勿对外公开提供下载。

---

## 课后动手小练习

### 练习 1：理解浏览器加载链路中的 `Initiator` 与缓存影响

假设你打开一个静态网页后才按 `F12` 打开 Chrome DevTools 的 `Network` 面板，发现列表里看不到 `style.css` 和 `script.js` 的请求记录；即便按 `F5` 刷新，状态栏也可能显示 `304 Not Modified` 或 `(disk cache)`。请结合浏览器网络机制说明原因，以及正确的观测设置步骤。

<details><summary>点击查看参考答案与解析</summary>

浏览器只在 DevTools 打开之后才开始录制网络请求，且默认会复用磁盘或内存缓存跳过完整正文下载。为了观测完整的多文件引入过程并看到服务端下发的原始响应体，应先打开 `Network` 面板、勾选 **`Disable cache`（停用缓存）**，再重新刷新页面，此时即可观察到 `index.html` 触发 `style.css` 与 `script.js` 的完整 `200 OK` 请求链及各自对应的 `Initiator` 源码行号。

</details>

### 练习 2：为什么“删除 HTML 中的 `<script>` 标签”并不能从服务端隐藏旧文件？

某团队在上线前发现 `debug.js` 中包含未脱敏的测试说明，于是仅从 `index.html` 中删掉了 `<script src="debug.js"></script>` 这一行，但仍将 `debug.js` 保留在 Web 服务器的静态发布目录中。这种处置方式存在什么安全隐患？正确的防御修复流程是什么？

<details><summary>点击查看参考答案与解析</summary>

仅移除 HTML 引用只是让普通浏览者不再自动加载该脚本，但静态文件依然存在于 Web 服务器的可访问路径下，任何直接请求该路径的客户端仍可获取到原始明文内容。正确的做法是从构建产物与部署目录中彻底删除调试文件，在构建配置中排除测试资源，并在版本库历史与密钥管理体系中及时轮换可能已暴露的敏感凭据。

</details>

### 练习 3：改进静态审计脚本对外部 URL 的识别

观察本文的 `audit_assets.mjs`：若入口 HTML 引入了类似 `https://cdn.example.com/lib.css` 的第三方外部链接，当前脚本中的路径穿越校验逻辑会如何处理它？为什么在离线代码审计工具中必须加入目录边界检查？

<details><summary>点击查看参考答案与解析</summary>

由于 `https://cdn.example.com/lib.css` 不以 `/` 开头，Node.js 的 `path.resolve("/tmp/web_includes_lab", "https://cdn.example.com/lib.css")` 会将其按**相对路径**拼接为 `/tmp/web_includes_lab/https:/cdn.example.com/lib.css`。该路径依然命中 `startsWith(path.resolve(targetDir) + path.sep)` 前缀校验，因此**不会被前缀检查拦下**，而是会继续走到 `fs.existsSync(fullPath)` 处因本地不存在对应文件而输出 `[缺失]`（全过程同样不会发起外联请求）；真正会被前缀校验拦截并输出 `[跳过]` 的，是以 `/` 开头的根路径（如 `/etc/passwd` 或协议相对外链 `//cdn.example.com/lib.css`）以及 `../../etc/...` 这类目录穿越路径。

在工程改进上，建议在调用 `path.resolve(targetDir, relPath)` 之前先显式过滤外部协议头（例如使用 `/^(?:https?:)?\/\//i.test(relPath)` 识别并单独输出 `[外链跳过]`），以清晰区分“第三方远程资源”与“本地缺失文件”。同时，保留目录边界检查（校验 `fullPath.startsWith(path.resolve(targetDir) + path.sep)`）能防止恶意构造的相对路径（如 `../../etc/...`）诱导审计脚本越界读取宿主机敏感文件，是编写本地安全分析工具的基本防御规范。

</details>

<!-- NEXT_STEP_NAV_START -->
---

> ⬅️ 上一课：本课起点（[查看通关向导](../../LEARNING-PATH.md)） ｜ 📖 [本课目录](./README.md) ｜ ➡️ 下一课：[隐藏的网页源码——HTML 注释、View Source 与 DOM 树差异解析](./02-hidden-source-code-picoctf-2022-13-inspect-html.md)
