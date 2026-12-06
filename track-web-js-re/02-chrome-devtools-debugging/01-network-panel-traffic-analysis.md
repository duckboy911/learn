# 第 1 课：Network 面板精讲——抓包分析、请求参数、Initiator 调用源与重放（Chrome DevTools Network Panel: HTTP/HTTPS Capture, Headers, Initiator & Replay）

> 📍 **当前位置**：[首页](../../README.md) › [🧭 通关向导](../../LEARNING-PATH.md) › [补充支线](../README.md) › [W.2 Chrome DevTools (F12) 抓包与断点调试](./README.md) › 第 1 / 2 课

> | 项目 | 内容 |
> | :--- | :--- |
> | **所属阶段** | [补充支线：Web / JavaScript 逆向方向](../README.md) |
> | **所属课程** | [W.2 Chrome DevTools (F12) 抓包与断点调试实战](./README.md)（第 1 / 2 课） |
> | **原视频 / 课程直达链接** | [Chrome DevTools — Inspect network activity](https://developer.chrome.com/docs/devtools/network) |
> | **时长 / 章节范围** | 工具专题（Network 面板全流程：录制与过滤 / 报文拆解 / Initiator 溯源 / 导出与重放） |
> | **前置知识** | HTML 与 JavaScript 基础、Fetch API 与 JSON（建议先修 W.1）、HTTP 请求与状态码基础 |
> | **资料溯源与严谨度标注** | 基于 Chrome DevTools 官方 Network 面板文档与 Web 抓包分析核心原理编写；本文提供的本地 Node.js 教学演示服务、`curl` 命令与 Python 重放代码均在本地 Linux 环境（Node.js 18 + Python 3.12 + curl 8.5）实测验证，读者可直接零风险复现 |

## 本节学习目标

学完本课后，你将能够：

1. 讲清 Chrome DevTools 无需安装根证书即可直接查看 HTTPS 明文的底层位置，以及它与外部代理工具（如 Burp Suite）的职责边界。
2. 搭建并运行本地零依赖教学演示服务，熟练配置 Network 面板的关键开关（**Preserve log**、**Disable cache**、**Fetch/XHR 过滤**与 DSL 搜索语法）。
3. 精准拆解单条 HTTP 请求的 **Headers**、**Payload（Query String / Request Body）**、**Preview / Response**、**Cookies** 与 **Timing（TTFB）**。
4. 通过 **Initiator（发起程序）** 调用栈从抓包记录直达触发发包的 JavaScript 源码行，衔接第 2 课的断点调试流程。
5. 熟练运用 **Replay XHR**、**Copy as fetch**、**Copy as cURL** 与 Python 脚本完成接口重放、头部精简以及动态校验字段识别。

## 核心英文术语对照表

| 英文术语 | 中文含义 | 本课核心理解 |
| :--- | :--- | :--- |
| **Network Panel** | 网络面板 | Chrome DevTools（`F12`）中实时记录浏览器所有出站请求与入站响应的核心观测面板 |
| **Preserve log** | 保留日志 | 勾选后在页面刷新或 `302` 重定向跳转时不清空历史抓包记录，排查登录跳转链路必开 |
| **Disable cache** | 停用缓存 | 仅在 DevTools 打开时生效，强制浏览器绕过内存/磁盘缓存向服务端发起完整请求 |
| **Fetch/XHR** | 异步接口过滤器 | 只展示由 `fetch()` 或 `XMLHttpRequest` 发起的异步 API 请求，屏蔽图片、CSS 等静态噪声 |
| **Request / Response Headers** | 请求头 / 响应头 | HTTP 报文元数据区域，承载 `Cookie`、`Content-Type`、认证令牌与自定义签名头 |
| **Payload** | 请求载荷 | 汇总展示 URL 中的查询字符串（Query String）以及 POST/PUT 的请求体（JSON / 表单） |
| **Preview / Response** | 预览 / 原始响应 | `Preview` 将 JSON 渲染为可折叠树结构；`Response` 展示未经美化的原始文本字节 |
| **Initiator** | 发起程序（调用源） | 记录是谁触发了该请求（HTML 解析器、脚本引入，或具体的 JS 同步/异步调用栈） |
| **Waterfall & Timing (TTFB)** | 瀑布流与耗时（首字节时间） | 拆解 DNS、TCP、TLS、请求发送、服务端等待（TTFB）与内容下载各阶段耗时 |
| **CORS Preflight (`OPTIONS`)** | 跨域预检请求 | 浏览器在发送带自定义头部的跨域 `POST` 前自动发出的探测请求，容易与业务请求混淆 |
| **Copy as cURL / fetch** | 复制为 cURL / fetch | 将抓包记录一键导出为终端命令或浏览器 JS 代码，是独立复现与参数差分测试的起点 |
| **HAR (HTTP Archive)** | HTTP 归档文件 | 标准化 JSON 日志格式，可将整个抓包会话导出归档或分享给团队离线分析 |

---

## 一、为什么浏览器 F12 能直接“裸看” HTTPS 明文？

很多初学者第一次接触 Web 分析时都会产生一个疑惑：现代网站几乎全部启用了 HTTPS（TLS 加密），用 Wireshark 在网卡抓包看到的是一堆密文，为什么打开 Chrome 的 `F12 -> Network` 面板，不用配置任何代理或根证书就能直接看到清晰的 JSON 和 Header 明文？

答案在于 **观测点所处的协议栈层级不同**：

```mermaid
flowchart LR
    A["前端 JS 代码 (fetch / XHR)"] --> B["浏览器网络栈明文缓冲区"]
    B --> C["Chrome DevTools Network 面板"]
    B --> D["TLS 加密与证书校验层"]
    D --> E["操作系统网卡与外部网络"]
    E --> F["目标服务端 API"]
```

- **Chrome DevTools 位于 TLS 加密层之上**：当你的前端代码调用 `fetch()` 准备发包时，请求尚未进入 BoringSSL/TLS 加密流程，DevTools 直接从浏览器内部网络进程读取明文事件；收到服务端加密响应并完成 TLS 解密后，再将明文回报给 Network 面板。
- **外部代理（Burp Suite / mitmproxy）位于 TLS 加密层之外**：必须让浏览器信任代理自签名的 CA 根证书，通过受控的本地 TLS 终止才能解密流量。

> [!TIP]
> **逆向视角衔接：DevTools 与 Burp Suite 如何分工？**
> 当目标是在浏览器内**只读观测接口、追查 Initiator 源码行、快速复现请求参数**时，Chrome DevTools 的 Network 面板零配置、零证书冲突、且与 Sources 断点面板无缝打通，永远是第一选择；只有当你需要**在请求发出前于网络层中途拦截并改写报文、批量对比重放历史，或捕获非浏览器客户端流量**时，才需要引入后续 W.5 专题（PortSwigger Web 安全实验室）中的 Burp Suite 代理。

---

## 二、零依赖搭建本地实操靶场（Node.js 演示服务）

为了让你在不触碰任何外部生产站点的前提下，亲手复现本课和第 2 课的所有操作，我们先用 Node.js 内置模块搭建一个极简的**本地课程笔记演示站**（仅监听 `127.0.0.1:3000`，无需 `npm install`）。

它包含前端页面、一段正常业务脚本 `/app.js`、一段模拟压缩的辅助脚本 `/utils.min.js`，以及 3 个经典接口：
1. `GET /api/notes/detail?id=101&delay=0`：普通 GET 接口（支持 `delay` 参数观察 TTFB 耗时）。
2. `GET /api/notes/redirect`：返回 `302 Found` 重定向，用于演练 **Preserve log**。
3. `POST /api/notes/search?lang=zh&client=web`：带自定义校验头 `X-Demo-Token` 的 JSON 查询接口；若请求体与校验头不匹配则返回 `403 Forbidden`，为第 2 课的源码追参埋下伏笔。

在你的学习目录（例如 `/tmp/devtools_lab/`）中创建 `server.mjs`：

```javascript
// server.mjs —— 零依赖本地 Chrome DevTools 教学演示服务
// 运行命令：node server.mjs  （浏览器打开 http://127.0.0.1:3000）
import http from "node:http"; // 仅使用 Node.js 内置 HTTP 模块

const PORT = 3000; // 本地监听端口
const SALT = "notes-v1"; // 教学演示用固定盐值（第 2 课将在浏览器闭包中追出它）

// 本地模拟的笔记数据表
const NOTES = [
  { id: 101, title: "Chrome Network 面板速查", tag: "devtools", summary: "Headers、Payload、Initiator 与重放技巧" },
  { id: 102, title: "Sources 断点与调用栈追参", tag: "devtools", summary: "XHR 断点、条件断点、Scope 与 Local Overrides" },
  { id: 103, title: "HTTP 状态码与 302 重定向", tag: "http", summary: "勾选 Preserve log 防止跳转丢包" },
  { id: 104, title: "JavaScript 闭包与作用域链", tag: "javascript", summary: "理解 V8 Closure 面板中的自由变量" }
];

// 服务端校验算法：32 位 FNV-1a 哈希（纯教学示例，非密码学安全签名）
function computeExpectedTag(keyword, page, ts) {
  const raw = `${keyword}:${page}:${ts}:${SALT}`; // 按约定格式拼接关键参数
  let h = 0x811c9dc5; // FNV-1a 32-bit 初始偏移基值
  for (let i = 0; i < raw.length; i++) {
    h ^= raw.charCodeAt(i); // 逐字符异或
    h = Math.imul(h, 0x01000193); // 32 位整数乘法（FNV 质数）
  }
  return (h >>> 0).toString(16).padStart(8, "0"); // 转为 8 位小写十六进制
}

// 模拟压缩成单行的前端辅助模块（供第 2 课演示 Pretty-print 格式化）
const UTILS_MIN_JS = `window.DemoUtils=(function(){const s="notes-v1";function f(q,p,t){const r=q+":"+p+":"+t+":"+s;let h=0x811c9dc5;for(let i=0;i<r.length;i++){h^=r.charCodeAt(i);h=Math.imul(h,0x01000193);}return(h>>>0).toString(16).padStart(8,"0");}return{computeIntegrityTag:f};})();`;

// 可读的前端业务脚本（演示 Initiator 调用链、Fetch 发包与 DOM 更新）
const APP_JS = `// app.js —— 本地教学演示站前端脚本
window.AppConfig = { client: "web", lang: "zh", debugFlag: false };

// 步骤 1：组装查询参数对象
function buildQueryPayload(keyword, page) {
  return {
    keyword: keyword.trim(),
    page: Number(page) || 1,
    ts: Date.now()
  };
}

// 步骤 2：计算校验头并发起 POST JSON 请求
async function sendSearchRequest(payload) {
  const tag = window.DemoUtils.computeIntegrityTag(
    payload.keyword,
    payload.page,
    payload.ts
  );
  const url = \`/api/notes/search?lang=\${window.AppConfig.lang}&client=\${window.AppConfig.client}\`;
  const resp = await fetch(url, {
    method: "POST",
    headers: {
      "Content-Type": "application/json",
      "X-Request-Trace": \`trace-\${payload.ts}\`,
      "X-Demo-Token": tag
    },
    body: JSON.stringify(payload)
  });
  return resp.json();
}

// 步骤 3：将结果渲染到页面 DOM
function renderNotes(data) {
  const box = document.getElementById("result-list");
  if (!data.ok) {
    box.innerHTML = \`<p style="color:#c0392b;">请求失败：\${data.error}</p>\`;
    return;
  }
  box.innerHTML = data.items
    .map((item) => \`<li><strong>#\${item.id} \${item.title}</strong> — \${item.summary}</li>\`)
    .join("");
}

// 点击“查询笔记”按钮时的入口函数
async function onSearchClick() {
  const input = document.getElementById("keyword");
  const payload = buildQueryPayload(input.value, 1);
  const data = await sendSearchRequest(payload);
  renderNotes(data);
}

// 绑定事件并在首屏自动拉取一条置顶笔记
document.addEventListener("DOMContentLoaded", () => {
  document.getElementById("search-btn").addEventListener("click", onSearchClick);
  document.getElementById("redirect-btn").addEventListener("click", () => {
    window.location.href = "/api/notes/redirect";
  });
  fetch("/api/notes/detail?id=101").then((r) => r.json()).then((d) => {
    const tip = document.getElementById("featured");
    if (tip && d.ok) tip.textContent = \`置顶推荐：\${d.item.title}\`;
  });
});
`;

// 演示站首页 HTML
const INDEX_HTML = `<!DOCTYPE html>
<html lang="zh-CN">
<head>
  <meta charset="UTF-8" />
  <title>DevTools 本地笔记演示站</title>
</head>
<body>
  <h1>DevTools 本地笔记演示站</h1>
  <p id="featured">正在加载置顶推荐...</p>
  <div>
    <input id="keyword" type="text" value="devtools" placeholder="输入关键词" />
    <button id="search-btn">查询笔记</button>
    <button id="redirect-btn">测试 302 跳转</button>
  </div>
  <ul id="result-list"></ul>
  <script src="/utils.min.js"></script>
  <script src="/app.js"></script>
</body>
</html>`;

// 辅助函数：读取 HTTP 请求体文本
function readBody(req) {
  return new Promise((resolve, reject) => {
    let buf = "";
    req.on("data", (chunk) => { buf += chunk; });
    req.on("end", () => resolve(buf));
    req.on("error", reject);
  });
}

// 创建本地 HTTP 路由分发器
const server = http.createServer(async (req, res) => {
  const parsed = new URL(req.url, `http://127.0.0.1:${PORT}`); // 解析路径与查询参数
  const path = parsed.pathname;

  if (req.method === "GET" && path === "/") {
    res.writeHead(200, {
      "Content-Type": "text/html; charset=utf-8",
      "Set-Cookie": "demo_session=sess_local_001; Path=/; HttpOnly; SameSite=Lax" // 下发教学用 Cookie
    });
    return res.end(INDEX_HTML);
  }
  if (req.method === "GET" && path === "/utils.min.js") {
    res.writeHead(200, { "Content-Type": "application/javascript; charset=utf-8" });
    return res.end(UTILS_MIN_JS);
  }
  if (req.method === "GET" && path === "/app.js") {
    res.writeHead(200, { "Content-Type": "application/javascript; charset=utf-8" });
    return res.end(APP_JS);
  }
  if (req.method === "GET" && path === "/api/notes/redirect") {
    res.writeHead(302, { Location: "/api/notes/detail?id=101" }); // 返回 302 重定向
    return res.end();
  }
  if (req.method === "GET" && path === "/api/notes/detail") {
    const id = Number(parsed.searchParams.get("id") || 101);
    const delay = Number(parsed.searchParams.get("delay") || 0);
    if (delay > 0 && delay <= 2000) await new Promise((r) => setTimeout(r, delay)); // 可控延迟演示 TTFB
    const item = NOTES.find((n) => n.id === id) || NOTES[0];
    res.writeHead(200, { "Content-Type": "application/json; charset=utf-8" });
    return res.end(JSON.stringify({ ok: true, item }));
  }
  if (req.method === "POST" && path === "/api/notes/search") {
    try {
      const body = JSON.parse((await readBody(req)) || "{}");
      const keyword = String(body.keyword || "");
      const page = Number(body.page || 1);
      const ts = Number(body.ts || 0);
      const clientTag = String(req.headers["x-demo-token"] || ""); // Node.js 请求头键名一律转为小写
      const expected = computeExpectedTag(keyword, page, ts);

      if (clientTag !== expected) {
        res.writeHead(403, { "Content-Type": "application/json; charset=utf-8" });
        return res.end(JSON.stringify({
          ok: false,
          error: "checksum_mismatch",
          hint: "X-Demo-Token 与当前参数不匹配，请检查参数与校验头"
        }));
      }
      const matched = NOTES.filter(
        (n) => !keyword || n.title.toLowerCase().includes(keyword.toLowerCase()) || n.tag.includes(keyword.toLowerCase())
      );
      res.writeHead(200, {
        "Content-Type": "application/json; charset=utf-8",
        "X-Server-Mode": "local-demo"
      });
      return res.end(JSON.stringify({
        ok: true,
        query: { keyword, page, lang: parsed.searchParams.get("lang") || "zh" },
        total: matched.length,
        items: matched
      }));
    } catch {
      res.writeHead(400, { "Content-Type": "application/json; charset=utf-8" });
      return res.end(JSON.stringify({ ok: false, error: "invalid_json" }));
    }
  }
  res.writeHead(404, { "Content-Type": "application/json; charset=utf-8" });
  res.end(JSON.stringify({ ok: false, error: "not_found" }));
});

server.listen(PORT, "127.0.0.1", () => {
  console.log(`[DevTools Demo] 本地演示服务已启动：http://127.0.0.1:${PORT}`);
});
```

在终端启动服务，你将看到如下实测输出：

```bash
$ node /tmp/devtools_lab/server.mjs
[DevTools Demo] 本地演示服务已启动：http://127.0.0.1:3000
```

---

## 三、Network 面板核心开关与高效过滤语法

打开 Chrome 新标签页，**先按 `F12`（或 `Ctrl+Shift+I` / macOS `Cmd+Option+I`）切换到 `Network` 面板**，然后再在地址栏访问 `http://127.0.0.1:3000/`。

### 3.1 顶部工具栏 4 个必会开关

1. **红点录制开关（Record network log，`Ctrl+E`）**：亮红表示正在抓包；定位到关键请求后可以点暗暂停录制，避免后台轮询或埋点心跳把列表刷跑。
2. **清空按钮（Clear，`Ctrl+L`）**：在点击目标按钮（如“查询笔记”）**之前**先点一次清空，能让新产生的请求干干净净地浮现在最前面。
3. **Preserve log（保留日志）**：默认未勾选，一旦页面发生顶层文档导航（如刷新、表单提交或执行 `window.location.href` 跳转），DevTools 会清空**跳转前原页面**的全部历史日志（包括首页 `GET /` 及其下发的 `Set-Cookie`、`/app.js` 和跳转前发出的 `POST /api/notes/search`；在多跳或前端 JS 二次跳转的登录链路中也会丢失前序页面记录）。虽然同一次服务端 `302 -> 200` 导航内的 `/api/notes/redirect (302)` 与目标 `/api/notes/detail?id=101 (200)` 共享同一个导航 `loaderId`（在 `All` 或 `Doc` 视图下仍会留在新导航列表里），但为了完整对照“跳转前首页种下的 Cookie / 业务请求 → `302` 跳转 → 目标页 `200`”全链路，点击“测试 302 跳转”前务必勾选 **`Preserve log`**（并确保资源过滤器未停留在仅限 `Fetch/XHR`，以免把文档级请求 `GET /` 与 `302` 隐藏掉）。
4. **Disable cache（停用缓存）**：分析前端 JS 与接口行为时**强烈建议常驻勾选**。未勾选时浏览器可能直接从 `(memory cache)` 或 `(disk cache)` 返回 `utils.min.js`、`app.js` 甚至返回 `304 Not Modified`，导致你看不到完整的服务端响应头与最新脚本。

### 3.2 资源类型筛选与 Filter 搜索 DSL

现代单页应用打开首页动辄发出上百条请求。首先点击过滤器栏里的 **`Fetch/XHR`** 按钮（只保留异步 API 请求），还可以按住 `Ctrl` 多选 `Doc` 与 `JS`。

在左侧 **`Filter` 输入框**中，除了直接输入 URL 子串（如 `notes/search`），Chrome DevTools 还内置了一套极高效的过滤语法（DSL）：

| 过滤表达式 | 匹配含义 | 典型分析场景 |
| :--- | :--- | :--- |
| `method:POST` | 仅显示 `POST` 请求 | 屏蔽只读拉取请求，直奔登录、搜索、提交接口 |
| `status-code:403` | 仅显示 HTTP `403` 响应 | 快速锁定权限校验失败或签名校验拦截的接口 |
| `domain:127.0.0.1` | 仅显示指定域名（支持 `*.example.com`） | 屏蔽第三方统计、CDN 与广告域名干扰 |
| `has-response-header:Set-Cookie` | 仅显示下发了 `Set-Cookie` 的响应 | 追踪会话 Cookie 是哪一个接口种下的 |
| `larger-than:10k` | 仅显示响应体积大于 10 KB 的请求 | 快速定位包含大段核心业务 JSON 的数据接口 |
| `-mime-type:image/png` | 前缀 `-` 表示排除某类请求 | 过滤掉图标、埋点图片等干扰项 |
| `/api\/notes\/(search\|detail)/` | 用 `/.../` 包裹正则表达式 | 同时匹配多个核心业务端点 |

此外，焦点位于 Network 面板时按下 **`Ctrl+F`**（macOS `Cmd+F`，或直接点击 Network 工具栏中的放大镜搜索图标）会弹出 **Network Search 侧边栏**，支持对**所有已捕获请求的 Headers 与 Response 正文做全文检索**。当你看到页面上显示了 `"Chrome Network 面板速查"` 却不知道它来自哪个接口时，在 Network Search 中搜这个字符串即可一秒命中源头接口！（注意区分：**`Ctrl+Shift+F`** / macOS `Cmd+Option+F` 打开的是全局 **Search 抽屉**，只搜索 Sources 中已加载的静态源文件如 JS/HTML/CSS，不会搜索网络请求的 Headers 或 Fetch/XHR 动态 JSON 响应正文。）

> [!WARNING]
> **常见坑点与避坑指南**
> 1. **先打开页面再按 `F12` 导致“面板空白”**：Chrome 只在 DevTools 开启期间记录网络日志。如果不小心开晚了，请按 `Ctrl+R` 刷新页面重新录制。
> 2. **把 `OPTIONS` 预检请求误认为业务请求**：在跨域场景下，携带自定义 Header（如 `X-Demo-Token`）的 `POST` 请求会先触发一条同 URL 的 `OPTIONS` 请求（CORS Preflight）。如果点错了那条 `OPTIONS` 记录，你会发现没有请求体且响应为空，务必看清列表中的 `Method` 列或直接过滤 `method:POST`。
> 3. **列表列项太少看不到 `Method` 或 `Domain`**：右键点击请求表格的表头（`Name / Status / Type ...`），手动勾选 **`Method`**、**`Protocol`** 与 **`Domain`**，分析效率立刻翻倍。

---

## 四、解剖一条 API 请求：Headers、Payload、Preview 与 Timing

现在点击工具栏的清空按钮，在页面点击“**查询笔记**”，Network 面板的 `Fetch/XHR` 视图中会立刻出现一条名为 `search?lang=zh&client=web` 的 `POST` 记录。点击它，右侧详情页签与原始 HTTP/1.1 报文的精确映射关系如下：

```text
=========================== HTTP 请求报文（浏览器 -> 服务端） ===========================
POST /api/notes/search?lang=zh&client=web HTTP/1.1   <-- [Headers -> General] + [Payload -> Query String]
Host: 127.0.0.1:3000
Content-Type: application/json                       <-- [Headers -> Request Headers]
X-Request-Trace: trace-1700000000000                 <-- 自定义追踪头（每次点击都在变）
X-Demo-Token: 52b23c93                               <-- 自定义校验头（与参数绑定）
Cookie: demo_session=sess_local_001                  <-- [Headers -> Request Headers] & [Cookies 页签]
                                                     (空行分隔头部与正文)
{"keyword":"devtools","page":1,"ts":1700000000000}   <-- [Payload -> Request Payload]

=========================== HTTP 响应报文（服务端 -> 浏览器） ===========================
HTTP/1.1 200 OK                                      <-- [Headers -> General: Status Code]
Content-Type: application/json; charset=utf-8        <-- [Headers -> Response Headers]
X-Server-Mode: local-demo
                                                     (空行分隔头部与正文)
{"ok":true,"query":{"keyword":"devtools",...}}       <-- [Preview（树形）] & [Response（原始文本）]
```

逐个页签把握关键细节：

1. **Headers（标头）**：
   - **General**：确认完整 `Request URL`、`Request Method`、`Status Code`（绿色 `200`、黄色 `302`、红色 `403/500`）和 `Remote Address`（`127.0.0.1:3000`）。
   - **Response Headers**：重点观察 `Content-Type`、`Set-Cookie`（在本例的首页 `GET /` 中可见 `demo_session=sess_local_001; HttpOnly`）和自定义服务端头 `X-Server-Mode`。点击右上角 **`Raw`** 复选框可查看未经折叠的原始 HTTP 头文本。
   - **Request Headers**：重点关注 **`Cookie`**、**`Authorization`**、**`Content-Type`** 以及非标准 **`X-*` 自定义头**（本例的 `X-Request-Trace` 与 `X-Demo-Token`）。
2. **Payload（载荷）**：
   - 上半区 **Query String Parameters** 自动把 URL 中的 `lang=zh&client=web` 拆成键值对表格；点击右侧 **`view URL-encoded`** / **`view decoded`** 可在原始编码串与自动解码视图间切换（避免自动解码干扰签名核对；这一切换同样适用于 `application/x-www-form-urlencoded` 表单的 **Form Data** 区域）；
   - 下半区 **Request Payload** 把 JSON 请求体拆成树形字段，点击 **`view source`** / **`view parsed`** 可在原始紧凑 JSON 字符串与解析后的树形结构间切换。
3. **Preview 与 Response**：
   - `Preview` 适合直观浏览嵌套很深的 JSON 结构（甚至能直接右键某个字段选择 `Copy value`）；
   - `Response` 展示未经美化的服务端原始返回文本——当响应里存在不可见空白符、BOM 头或非标准 JSONP 包裹时，必须以 `Response` 为准。
4. **Cookies**：
   - 结构化表格呈现本次请求发出的 `Request Cookies` 与服务端新种下的 `Response Cookies`，一眼看清 `HttpOnly`（禁止 JS 通过 `document.cookie` 读取）、`Secure` 与 `SameSite` 安全属性。
5. **Timing（计时与 Waterfall 瀑布流）**：
   - 鼠标悬停在列表最右侧的彩色色条或点开 `Timing` 页签，重点区分两项核心指标：
     - **Waiting for server response（TTFB，首字节时间）**：从发出请求最后一个字节到收到响应第一个字节的耗时。你可以访问 `http://127.0.0.1:3000/api/notes/detail?id=101&delay=800`，立刻会看到一条约 `800 ms` 的绿色 TTFB 长条——这代表耗时在服务端计算或数据库查询；
     - **Content Download**：接收响应体的网络传输耗时，长蓝条通常意味着响应体积过大或带宽受限。

> [!TIP]
> **逆向视角衔接：两次请求的“差分对比法”识别动态参数**
> 拿到一条陌生 API 请求后，不要急着读几万行 JS。先在页面上**间隔 2 秒重复点击两次“查询笔记”**，对比两条请求的 `Headers` 与 `Payload`：
> - 保持不变的字段（`lang=zh`、`client=web`、`page=1`）通常是静态业务参数；
> - 随时间线性递增的 13 位数字（`ts`）是毫秒级时间戳；
> - 每次点击都完全跳变的 8 位十六进制串（`X-Demo-Token`），极大概率就是与 `keyword`、`ts` 强绑定的动态校验/签名字段——它就是下一步溯源的精准靶心！

---

## 五、Initiator（发起程序）：从抓包直达发包源码

看清了 `X-Demo-Token` 会动态变化，下一步最自然的问题是：**浏览器里究竟是哪一行 JavaScript 代码计算并发送了它？**

这时切勿在全站源码里盲目大海捞针，直接看 Network 列表中的 **`Initiator`（发起程序）** 列，或点开该请求右侧的 **`Initiator` 页签**：

1. **查看 `Request call stack`（请求调用栈）**：
   在本例中，`POST /api/notes/search` 的 `Initiator` 页签从上到下会展示出清晰的调用链（顶部是距离发包最近的直接调用者，底部是最早的事件入口）：
   ```text
   sendSearchRequest   @ app.js:21    <-- 真正调用 fetch() 的位置
   onSearchClick       @ app.js:49    <-- 按钮点击事件处理函数
   ```
2. **鼠标悬停与一键跳转**：
   - 将鼠标悬停在列表中 `Initiator` 列的 `app.js:21` 上，会直接弹出迷你调用栈浮窗；
   - **左键单击 `app.js:21`**，Chrome DevTools 会瞬间自动跳转到 **Sources 面板** 并高亮定位到 `app.js` 第 21 行的 `fetch(url, ...)`！
3. **读懂异步调用栈（Async Stack）**：
   如果发包前经过了 `Promise.then()`、`setTimeout()` 或 `await`，DevTools 会在调用栈中间用灰色标签标出 `Promise.then (async)` 或 `setTimeout (async)`，帮助你跨过异步事件循环继续向上追溯真正的业务发起点。

> [!NOTE]
> 当项目使用了 Webpack/Vite 打包或 Axios/jQuery 封装时，`Request call stack` 最顶部的几帧往往停在底层网络库内部（例如 `dispatchXhrRequest @ axios.js`）。此时只需顺着调用栈**向下翻找第一个属于业务代码的文件帧**，就能避开框架封装直达业务发包点；关于如何进一步屏蔽框架库并断下追参，我们将在下一课（Sources 面板）展开实战。

---

## 六、请求重放与参数验证：从浏览器内重放到 Python 脚本化

验证自己是否真正吃透一条接口的唯一标准，是**脱离点击按钮的动作，独立重放该请求并观察服务端反馈**。Chrome DevTools 提供由浅入深的 4 种重放阶梯：

### 6.1 浏览器内快捷重放：`Replay XHR` 与 `Copy as fetch`

1. **Replay XHR**：右键点击 `search?lang=zh&client=web` -> 选择 **`Replay XHR`**。浏览器会原封不动把该请求再发一次，适合验证接口是否存在防重放限制（如一次性 `nonce` 或严格时间戳窗口），但缺点是无法修改参数。
2. **Copy as fetch**：右键该请求 -> **`Copy` -> `Copy as fetch`**，然后切到 **`Console` 面板**粘贴并按回车执行。因为运行在当前页面同源上下文中，它会自动携带 `HttpOnly` Cookie，而且你可以直接在代码中改写 `body` 字段测试接口反应：

```javascript
// 在 Chrome DevTools Console 中直接粘贴运行（基于 Copy as fetch 精简）
fetch("http://127.0.0.1:3000/api/notes/search?lang=zh&client=web", {
  method: "POST", // 请求方法
  headers: {
    "content-type": "application/json", // 声明 JSON 请求体
    "x-request-trace": "trace-1700000000000", // 追踪头
    "x-demo-token": "52b23c93" // 校验头
  },
  body: JSON.stringify({ keyword: "devtools", page: 1, ts: 1700000000000 }) // 原始参数
})
  .then((res) => res.json()) // 解析 JSON 响应
  .then((data) => console.log("[Console 重放结果]", data)); // 打印结果
```

### 6.2 脱离浏览器独立验证：`Copy as cURL (bash)` 与请求头裁剪

右键请求 -> **`Copy` -> `Copy as cURL (bash)`**（Windows PowerShell 注意区分 `cURL (bash)` 与 `cURL (cmd)` 的引号转义差异），粘贴到终端执行。浏览器导出的 cURL 通常带有十余个冗余头（`sec-ch-ua`、`Accept-Language`、`Priority` 等），我们先保留核心头部做一次**原样重放**，再尝试**篡改 `keyword` 为 `"http"` 但保持 `X-Demo-Token` 不变**：

```bash
# 实验 A：原样参数 + 正确 X-Demo-Token 重放（应返回 HTTP 200 OK）
curl -i -s "http://127.0.0.1:3000/api/notes/search?lang=zh&client=web" \
  -H "Content-Type: application/json" \
  -H "X-Request-Trace: trace-1700000000000" \
  -H "X-Demo-Token: 52b23c93" \
  -b "demo_session=sess_local_001" \
  --data-raw '{"keyword":"devtools","page":1,"ts":1700000000000}'

# 实验 B：仅将 keyword 改为 "http"，其余保持不变（验证服务端是否校验参数与 Token 的绑定）
curl -i -s "http://127.0.0.1:3000/api/notes/search?lang=zh&client=web" \
  -H "Content-Type: application/json" \
  -H "X-Request-Trace: trace-1700000000000" \
  -H "X-Demo-Token: 52b23c93" \
  --data-raw '{"keyword":"http","page":1,"ts":1700000000000}'
```

本地终端实测输出如下：

```http
# 实验 A 输出：完整返回 2 条匹配笔记
HTTP/1.1 200 OK
Content-Type: application/json; charset=utf-8
X-Server-Mode: local-demo
Transfer-Encoding: chunked

{"ok":true,"query":{"keyword":"devtools","page":1,"lang":"zh"},"total":2,"items":[{"id":101,"title":"Chrome Network 面板速查","tag":"devtools","summary":"Headers、Payload、Initiator 与重放技巧"},{"id":102,"title":"Sources 断点与调用栈追参","tag":"devtools","summary":"XHR 断点、条件断点、Scope 与 Local Overrides"}]}

# 实验 B 输出：因校验头未随参数同步更新，被服务端 403 拒绝
HTTP/1.1 403 Forbidden
Content-Type: application/json; charset=utf-8
Transfer-Encoding: chunked

{"ok":false,"error":"checksum_mismatch","hint":"X-Demo-Token 与当前参数不匹配，请检查参数与校验头"}
```

### 6.3 转为可编程 Python 脚本（标准库零依赖版）

将 cURL 转为 Python 脚本后，就能方便地批量验证“修改哪些参数会触发 403、哪些头可以安全删减”。下面使用 Python 3 内置 `urllib.request` 实现可复现对比实验（保存为 `/tmp/devtools_lab/replay_check.py`）：

```python
# replay_check.py —— 基于 Network 抓包结果复现请求并验证参数依赖关系
import json
import urllib.error
import urllib.request

URL = "http://127.0.0.1:3000/api/notes/search?lang=zh&client=web"

def send_case(label: str, payload: dict, token: str) -> None:
    """发送单组测试载荷并打印状态码与 JSON 响应"""
    body_bytes = json.dumps(payload).encode("utf-8")  # 序列化为 UTF-8 字节串
    req = urllib.request.Request(
        URL,
        data=body_bytes,  # 传入 POST 请求体
        headers={
            "Content-Type": "application/json",  # 声明 JSON 格式
            "X-Demo-Token": token,  # 携带待测校验头
        },
        method="POST",
    )
    try:
        with urllib.request.urlopen(req, timeout=5) as resp:
            print(f"[{label}] HTTP {resp.status} -> {resp.read().decode('utf-8')}")
    except urllib.error.HTTPError as err:
        # 捕获 4xx/5xx 状态码并读取服务端错误 JSON，避免程序直接崩溃
        print(f"[{label}] HTTP {err.code} -> {err.read().decode('utf-8')}")

if __name__ == "__main__":
    # 用例 1：原样重放抓包拿到的参数与 Token（省略了 Cookie 与 X-Request-Trace）
    send_case("原样重放", {"keyword": "devtools", "page": 1, "ts": 1700000000000}, "52b23c93")
    # 用例 2：修改关键词但沿用旧 Token，验证服务端强校验
    send_case("篡改关键词", {"keyword": "http", "page": 1, "ts": 1700000000000}, "52b23c93")
```

运行 `python3 /tmp/devtools_lab/replay_check.py` 的实测输出：

```text
[原样重放] HTTP 200 -> {"ok":true,"query":{"keyword":"devtools","page":1,"lang":"zh"},"total":2,"items":[{"id":101,"title":"Chrome Network 面板速查","tag":"devtools","summary":"Headers、Payload、Initiator 与重放技巧"},{"id":102,"title":"Sources 断点与调用栈追参","tag":"devtools","summary":"XHR 断点、条件断点、Scope 与 Local Overrides"}]}
[篡改关键词] HTTP 403 -> {"ok":false,"error":"checksum_mismatch","hint":"X-Demo-Token 与当前参数不匹配，请检查参数与校验头"}
```

注意一个关键结论：用例 1 **彻底删掉了 `Cookie`、`X-Request-Trace`、`User-Agent`、`Referer` 等头部依然返回 `200 OK`**，说明服务端目前真正强制校验的只有 **`X-Demo-Token` 与请求体三元组 `(keyword, page, ts)` 的一致性**！这就为我们第 2 课去 Sources 面板下断点追踪 `X-Demo-Token` 的生成算法指明了唯一精准的目标。

> [!TIP]
> **逆向视角衔接：最小化请求头裁剪法（Header Minimization）**
> 拿到包含 20 个 Header 的 `Copy as cURL` 后，切忌把整坨脚本直接写死到自动化代码里。工程上的标准做法是**二分减法裁剪**：先删掉一半看似无关的浏览器指纹/语言头（如 `sec-ch-ua*`、`Accept-Language`、`Priority`），若依然 `200 OK` 就继续删，直到删掉某个头（如 `X-Demo-Token`、`Cookie` 或 `Referer`）导致请求失败为止。这样能在几分钟内定位接口真正的最小依赖集。

---

## 课后动手小练习

### 练习 1：用 `Preserve log` 与过滤 DSL 捕获完整跳转与 `Set-Cookie` 链路

启动本文的 `server.mjs`，打开 Network 面板并将资源类型过滤器切回 **`All`**（或同时勾选 **`Doc`**，注意不能仅保留 `Fetch/XHR`）。先访问 `http://127.0.0.1:3000/` 并点击一次“查询笔记”，接着**不勾选 `Preserve log`** 直接点击“测试 302 跳转”：哪些请求会被清空、`/api/notes/redirect (302)` 是否仍会显示？随后勾选 **`Preserve log`** 重新执行上述流程，请写出两条过滤表达式：分别只筛选出状态码为 `302` 的请求，以及所有响应中包含 `Set-Cookie` 的请求。

<details><summary>点击查看参考答案与解析</summary>

1. **未勾选 `Preserve log` 时的准确现象（理解 Chromium `loaderId` 机制）**：
   - **会被清空的记录**：跳转前**原页面**的全部历史请求都会在顶层导航发生时被清除，包括首页 `GET /`（因此看不到服务端通过 `Set-Cookie` 下发的 `demo_session`）、`/utils.min.js`、`/app.js` 以及跳转前触发的 `POST /api/notes/search`（同理，在登录场景的多跳或 JS 二次跳转链路中，前序页面的接口记录也会丢失）。
   - **仍会保留的记录**：点击“测试 302 跳转”执行的 `window.location.href = "/api/notes/redirect"` 触发的是一次服务端 `302 -> 200` 同导航重定向链，在 Chromium DevTools 底层，`/api/notes/redirect (302)` 与目标 `/api/notes/detail?id=101 (200)` 共享同一个 `mainFrame.loaderId`。因此只要资源过滤器处于 **`All`**（或包含 **`Doc`**），即使未勾选 `Preserve log`，`/api/notes/redirect (302)` 及其 `Location` 响应头仍会保留在列表中。
   - **过滤器避坑**：如果沿用了 3.2 节的 `Fetch/XHR` 过滤器，文档级请求 `GET /` 与 `/api/notes/redirect (302)` 即使勾选了 `Preserve log` 也会被过滤隐藏，必须切回 **`All`**（或勾选 **`Doc`**）才能完整看到。
   - 勾选 **`Preserve log`** 并在 `All` 视图下重做流程后，即可在同一份时间线上同时保留原页面的 `GET /`（含 `Set-Cookie`）、`POST /api/notes/search` 以及后续 `302 -> 200` 跳转链路。
2. **两条 Network Filter DSL 过滤表达式**：
   - 仅筛选 `302` 重定向请求：`status-code:302`
   - 仅筛选服务端下发了 Cookie 的请求：`has-response-header:Set-Cookie`（在本演示站中将精准命中跳转前的首页 `GET /`——若未勾选 `Preserve log`，跳转后这条记录已丢失，该过滤结果将为空）

</details>

### 练习 2：为什么同样修改参数，`lang=en` 能通过校验而 `keyword="http"` 返回 `403`？

请观察本课实验：在重放 `POST /api/notes/search?lang=zh&client=web` 时，若保持请求体 `{"keyword":"devtools","page":1,"ts":1700000000000}` 和 `X-Demo-Token: 52b23c93` 不变，仅把 URL 中的 `lang=zh` 改成 `lang=en`，服务端是否会返回 `403`？这种“单变量控制测试法”在真实接口分析中有什么实战价值？

<details><summary>点击查看参考答案与解析</summary>

1. **测试结论**：将 URL 中的 `lang=zh` 改成 `lang=en` 后，服务端依然返回 **`200 OK`**（且响应 JSON 中的 `query.lang` 会变成 `"en"`），不会触发 `403`。
2. **原因与实战价值**：对照服务端代码（或第 2 课的客户端断点追踪）可知，`X-Demo-Token` 的计算输入只纳入了 `keyword`、`page`、`ts` 与盐值，并未纳入 URL 查询参数 `lang`。在面对黑盒接口（尚未阅读前端 JS 源码前）时，通过**逐个微调单个字段并重放观察状态码**（控制变量法），可以在进入代码调试之前就快速摸清“究竟哪些字段参与了签名计算、哪些字段是未参与签名的普通透传参数”，大幅缩小源码审计范围。

</details>

### 练习 3：从 `Initiator` 定位并追踪首屏置顶推荐请求

刷新 `http://127.0.0.1:3000/`（记得提前打开 F12 并开启 `Disable cache`），在 Network 面板找到页面自动发出的 `GET /api/notes/detail?id=101` 请求，并通过 `Initiator` 页签定位它是 `app.js` 哪一行发起的；随后在终端用 `curl` 访问 `http://127.0.0.1:3000/api/notes/detail?id=101&delay=500` 或在浏览器地址栏打开该 URL，并在 Network 面板的 `Timing` 页签中确认哪个阶段的耗时增加了约 `500 ms`。

<details><summary>点击查看参考答案与解析</summary>

1. **Initiator 定位**：在 Network 面板筛选 `Fetch/XHR` 并点击 `detail?id=101`，切到 `Initiator` 页签可看到调用栈指向 `app.js` 的 `DOMContentLoaded` 回调内的 `fetch("/api/notes/detail?id=101")` 语句（第 59 行），单击行号链接即可直接跳入 Sources 面板查看源码。
2. **Timing 阶段观察**：携带 `delay=500` 请求时，服务端在返回首个字节前故意异步等待了 500 毫秒，因此在 `Timing` 页签中显著拉长约 `500 ms` 的阶段是 **`Waiting for server response`（即 TTFB，首字节时间）**，而 `Request sent` 与 `Content Download` 耗时几乎仍为 `< 1 ms`。

</details>

<!-- NEXT_STEP_NAV_START -->
---

> ⬅️ 上一课：本课起点（[查看通关向导](../../LEARNING-PATH.md)） ｜ 📖 [本课目录](./README.md) ｜ ➡️ 下一课：[Sources 面板精讲——XHR 断点、条件断点、Call Stack 追参、Ho…](./02-sources-panel-breakpoints-and-callstack.md)
