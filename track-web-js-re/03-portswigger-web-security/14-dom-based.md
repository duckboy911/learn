# 基于 DOM 的客户端漏洞、污点流分析与防御（DOM-based vulnerabilities）

> 📍 **当前位置**：[首页](../../README.md) › [🧭 通关向导](../../LEARNING-PATH.md) › [补充支线](../README.md) › [W.5 PortSwigger Web 安全实验室（32 专题）](./README.md) › 第 7 / 32 课

> | 项目 | 内容 |
> | :--- | :--- |
> | **所属阶段** | [补充支线：Web / JavaScript 逆向方向](../README.md) |
> | **所属课程** | [W.3 PortSwigger Web Security Academy（全 32 个官网专题）](./README.md)（第 14 / 32 课） |
> | **原课程直达** | [DOM-based vulnerabilities — PortSwigger Web Security Academy](https://portswigger.net/web-security/dom-based) |
> | **时长 / 章节范围** | PortSwigger 官网专题（完整覆盖 `What is the DOM?`、`Taint-flow vulnerabilities`、`Common sources`、`Dangerous sinks`、`DOM clobbering`、`Prevention` 与 `Finding DOM-based vulnerabilities using Burp Suite`） |
> | **前置知识** | 完成上一课《13 Cross-site scripting》，熟悉 JavaScript 对象与原型链、DOM 树操作、`window.postMessage` 基础以及 Chrome DevTools `Sources` 断点调试 |
> | **资料溯源与严谨度标注** | 基于 PortSwigger Web Security Academy 官网专题正文与小节大纲编写；文内 `location.hash` 开放重定向修复对比及原型链 `innerHTML` Sink Hook 污点追踪实验均在本地 Node.js 环境实测复现，授权靶场练习请通过官方 Web Security Academy 平台合法开展 |

---

## 本节学习目标

学完本课，你将能够：

1. 建立完整的客户端**污点流（Taint Flow）分析模型**：精准识别不可信输入入口（**Source**）、前端数据处理/转换路径（**Propagation**）与高危执行/状态修改点（**Sink**）。
2. 突破“DOM 漏洞 = DOM XSS”的狭隘认知，系统掌握 **DOM 开放重定向**、**Web Message 操纵**、**Cookie / Storage 篡改**、**WebSocket URL 投毒**等十余类基于 DOM 的客户端安全缺陷及其对应 Sink。
3. 深度理解浏览器历史特性引发的 **DOM 破坏（DOM Clobbering）**机理，读懂命名 HTML 元素如何挂载至全局 `window`/`document` 并劫持未初始化对象或遮蔽原生属性。
4. 熟练运用 **Chrome DevTools 原型链 Hook（`Object.defineProperty`）**、DOM 断点与 **Burp Suite DOM Invader**，在现代混淆/压缩前端代码中高效逆向追踪跨函数的客户端污点传播链。
5. 掌握面向前端架构的纵深防御方案：安全 Sink 替代、严格 `new URL()` 与 `event.origin` 校验、防御 DOM Clobbering 的编码规范以及浏览器原生 **Trusted Types API**。

---

## 核心英文术语对照表

| 英文术语 | 中文含义 | 本课核心理解 |
| :--- | :--- | :--- |
| **Document Object Model (DOM)** | 文档对象模型 | 浏览器将 HTML 文档解析后在内存中构建的层级化 JavaScript 对象树，前端脚本通过 DOM API 读取和动态更新页面结构 |
| **Taint Flow** | 污点流 | 攻击者可控数据从客户端来源（Source）出发，途经各类 JS 变量、字符串操作与函数调用，最终抵达危险操作点（Sink）的完整数据传播路径 |
| **Source** | 污点源 | 浏览器暴露给 JavaScript、且可能受外部不可信输入影响的只读或可读写属性（如 `location.search`、`location.hash`、`document.referrer`、`postMessage` 事件数据） |
| **Sink** | 危险汇聚点 | 一旦接收不可信数据就可能触发代码执行、页面跳转、凭据篡改或网络请求重导向的危险 JS 函数或 DOM 属性（如 `innerHTML`、`eval()`、`location.href`） |
| **URL Fragment (`location.hash`)** | URL 片段标识 | URL 中 `#` 之后的内容，浏览器仅在本地使用、**绝不会发送给 HTTP 服务端**，是绕过服务端日志与 WAF 检测的典型客户端污点源 |
| **DOM-based Open Redirection** | DOM 型开放重定向 | 前端脚本读取不可信 Source 后直接赋值给 `location` / `location.href` 等导航 Sink，导致受信任域名被滥用于跳转至任意外部站点 |
| **Web Messaging (`postMessage`)** | 跨窗口消息通信 | HTML5 提供的跨源 `window` / `iframe` 通信机制；若监听方未严格校验 `event.origin`，任意第三方页面均可向其投递污点数据 |
| **DOM Clobbering** | DOM 破坏 / DOM 覆盖 | 利用浏览器将带 `id`/`name` 属性的 HTML 元素自动暴露为 `window` 或 `document` 属性的机制，覆盖前端脚本依赖的全局变量或原生 DOM 属性 |
| **HTMLCollection** | 动态 HTML 元素集合 | 当页面存在多个相同 `id` 的元素时，浏览器在 `window[id]` 挂载的对象集合，支持通过子元素的 `name` 属性进行二次索引（DOM Clobbering 的核心机制） |
| **Prototype Hooking** | 原型链 Hook 拦截 | 通过 `Object.getOwnPropertyDescriptor` 与 `Object.defineProperty` 包装原生原型方法/属性访问器，在逆向调试时实时监控污点流入 Sink 并打印调用栈 |
| **DOM Invader** | Burp 内置 DOM 审计插件 | PortSwigger 在 Burp 内置浏览器中集成的动态污点追踪工具，可自动注入探针并可视化展示所有 Source 到 Sink 的调用路径与 DOM Clobbering 风险 |
| **Trusted Types API** | 受信任类型标准 | 浏览器原生安全策略（与 CSP 联动），强制要求 `innerHTML`、`document.write`、`script.src` 等危险 Sink 仅接受经白名单策略审核构造的类型化对象，彻底拒绝原始字符串 |

---

## 一、什么是 DOM 与客户端“污点流（Taint Flow）”？

当浏览器下载完一份 HTML 文档后，并不会直接拿着纯文本渲染屏幕，而是先由解析器在内存中构建出一棵结构化的节点树——即 **文档对象模型（Document Object Model, DOM）**。页面上的每一个标签、属性、文本乃至窗口本身，在 JavaScript 眼中都是可编程的对象。

现代 Web 应用高度依赖动态 DOM 操作来实现单页路由（SPA）、局部刷新与跨框架交互，因此操作 DOM 本身完全正常。真正导致 **DOM-based vulnerabilities（基于 DOM 的客户端漏洞）** 的根因，在于前端 JavaScript 代码**缺少信任边界隔离**：把来自外部、攻击者可控的输入值（**Source**），在未经校验或安全编码的情况下，送进了具有副作用或代码解释能力的危险 API（**Sink**）。

这一过程在程序分析与逆向工程领域被称为**污点流（Taint Flow）**：

```mermaid
flowchart LR
    S["Source 污点源（如 location.hash / search / postMessage）"] --> P["Propagation 传播层（字符串截取 / 解码 / 对象传递 / 框架路由）"]
    P --> G{"防御切面（输入校验 / URL 白名单 / Trusted Types）"}
    G -- "校验缺失或绕过" --> K["Sink 危险汇聚点（innerHTML / location / eval / document.cookie）"]
    G -- "安全拦截或使用安全 API" --> SAFE["安全渲染（textContent / 受信任跳转 / 拒绝执行）"]
    K --> IMP["安全后果（DOM XSS / 开放重定向 / Cookie 操纵 / 数据泄露）"]
```

站在 JavaScript 逆向与安全审计视角看，DOM 漏洞与服务端漏洞有一个本质差异：**所有逻辑都透明地运行在你的浏览器里**。哪怕代码经过 Webpack 打包和 Terser 压缩混淆，它依然受 Chrome DevTools 的断点调试、原型链 Hook 和调用栈追踪完全掌控。

---

## 二、常见客户端污点源（Common Sources）全景

只要某个浏览器属性的内容能够被外部链接、第三方页面、历史会话状态或可控接口数据影响，它就是潜在的 **Source**。PortSwigger 专题与真实前端审计中最常出现的污点源如下：

| 污点源（Source） | 数据来源与控制方式 | 服务端可见性 | 典型逆向/审计关注点 |
| :--- | :--- | :---: | :--- |
| **`location.search`** | URL 查询字符串（`?key=value`） | 可见 | 最常见入口；前端常通过 `URLSearchParams` 或手写正则提取参数 |
| **`location.hash`** | URL 片段标识（`#section`） | **服务端不可见** | 浏览器绝不把 `#` 后内容发往后端，服务端 WAF 完全失明；单页路由极易误用 |
| **`location.href` / `location.pathname`** | 完整 URL 或路径部分 | 路径可见、Hash 不可见 | 需注意不同浏览器对 URL 特殊字符自动百分号编码的差异 |
| **`document.URL` / `document.documentURI`** | 当前文档的完整 URL 字符串 | 同上 | 常被老旧前端工具函数替代 `location.href` 使用 |
| **`document.referrer`** | 跳转来源页面的 URL | 经 `Referer` 头部分可见 | 第三方站点可构造包含特定查询串的跳转页，将不可信字符串送入目标页 `document.referrer` |
| **`window.name`** | 当前浏览器标签页的窗口名 | **服务端不可见** | **跨源持久化特性！**第三方页通过 `window.open` 或 `iframe name="..."` 设置后，导航至目标站仍保持不变 |
| **`postMessage` (`event.data`)** | 跨窗口/跨源 `message` 事件负载 | **服务端不可见** | 任意打开或嵌入目标页的外部站点均可调用 `targetWin.postMessage(...)` 投递对象或字符串 |
| **`document.cookie`** | 当前域名可见的客户端 Cookie | 随请求发送 | 若某处存在 Cookie 注入或子域共享 Cookie，客户端脚本再将 Cookie 写入 DOM 就会引发二次链路漏洞 |
| **`localStorage` / `sessionStorage`** | HTML5 本地持久化键值存储 | **服务端不可见** | 常作为二阶污点源（例如先经由不安全消息写入存储，再在另一页面读取并塞进 `innerHTML`） |
| **`fetch()` / `XMLHttpRequest` 响应** | 异步拉取的后端接口或第三方 JSON | 依赖接口归属 | 当后端接口未对用户输入做限制（如存储的个人简介 JSON），前端直接拼进 `innerHTML` 也会形成混合型 DOM XSS |

> [!TIP]
> **逆向视角衔接：为什么不能只靠 `Network` 抓包找 DOM 漏洞？**
> 许多刚转入 Web 逆向的同学习惯只盯着 Burp `HTTP History` 或 DevTools `Network` 面板看流量。但上表中标红的 **`location.hash`、`window.name`、`postMessage`、`localStorage`** 等高危污点源根本不会随 HTTP 请求发往服务端——它们在抓包记录中是**完全隐身**的！在前端源码审计中，应直接在 Chrome DevTools 的 `Sources` 面板（或下载到本地的解包 JS 目录下）按 `Ctrl+Shift+F` 全局检索 `location.hash`、`location.search`、`addEventListener("message"`、`window.name`、`.innerHTML`、`document.write` 等关键标识符，从代码入口正向追踪数据流。

---

## 三、危险汇聚点（Sinks）与多维度 DOM 漏洞分类

初学者最大的认知误区之一，是以为“基于 DOM 的漏洞就只有 DOM XSS”。PortSwigger 在 `Which sinks can lead to DOM-based vulnerabilities?` 中明确指出：**不同的 Sink 决定了完全不同的漏洞类型与安全后果**。即使某个 Sink 完全不能执行任意 JavaScript，它依然可能导致严重的安全风险。

### 3.1 高频 DOM 漏洞类型与核心 Sink 速查矩阵

| DOM 漏洞类别 | 典型危险 Sink | 潜在安全影响与机理简述 |
| :--- | :--- | :--- |
| **DOM-based XSS** | `element.innerHTML`、`outerHTML`、`document.write()`、`insertAdjacentHTML()`、jQuery `$()` / `.html()` | 将不可信字符串按 HTML 语法重新解析，插入事件标签或脚本触发同源 JS 执行 |
| **JavaScript injection** | `eval()`、`new Function()`、`setTimeout(str)`、`setInterval(str)`、`script.textContent` | 直接把字符串编译为 JavaScript 代码动态求值执行 |
| **DOM-based open redirection** | `location`、`location.href`、`location.assign()`、`location.replace()`、`window.open()` | 借受信任域名的信誉将用户静默重定向到外部钓鱼页，或配合 `javascript:` 协议升级为 DOM XSS |
| **DOM-based cookie manipulation** | `document.cookie` | 污染客户端会话状态、篡改业务偏好 Cookie，或配合其他读 Cookie 逻辑形成组合链 |
| **WebSocket-URL poisoning** | `new WebSocket(url)` | 将原本连向受信任后端的实时双向信道重定向到外部服务器，导致后续实时通信数据泄露 |
| **Link manipulation** | `a.href`、`form.action`、`script.src`、`iframe.src` | 篡改页面内按钮链接、表单提交目标地址，或劫持动态加载的外部资源 |
| **Web message manipulation** | `window.addEventListener('message', fn)` + 内部 Sink | 接收跨源消息时未验证 `event.origin`，允许第三方站点驱动目标页内部的跳转、状态变更或 DOM 写入 |
| **Document-domain manipulation** | `document.domain` | 弱化同源策略隔离（现代浏览器已逐步废弃该属性，但在老旧兼容环境中若可控极其危险） |
| **Client-side JSON / SQL / XPath / Storage 注入** | `JSON.parse()`（结构篡改）、`localStorage.setItem()`、`document.evaluate()`、`xhr.setRequestHeader()` | 污染客户端配置对象、注入本地存储键值或篡改异步请求头（Ajax request-header manipulation） |

### 3.2 精讲官网示例：`location.hash` 开放重定向的脆弱与安全实现

PortSwigger 官网在 `Taint-flow vulnerabilities` 章节中给出了一个极其经典的真实代码片段：

```javascript
// PortSwigger 官网示例：典型的 DOM 型开放重定向缺陷
goto = location.hash.slice(1);
if (goto.startsWith('https:')) {
  location = goto;
}
```

请用逆向与代码审计的眼光逐行拆解这 4 行看似“做了安全检查”的代码：
1. **Source**：`location.hash.slice(1)` 提取了 URL `#` 后面的全部内容，攻击者完全可控，且不会出现在服务端日志中。
2. **薄弱校验**：开发者的本意可能是“用 `startsWith('https:')` 阻止 `javascript:` 伪协议，防止 DOM XSS”。但它**完全没有校验目标域名（Origin/Host）是否属于自家受信任站点**！
3. **Sink**：`location = goto` 触发浏览器页面跳转。当用户点击 `https://app.example.local/login#https://untrusted.test/fake-login` 时，`startsWith('https:')` 返回 `true`，受信任页面瞬间自动跳转到外部伪造页面。
4. **隐藏陷阱**：即便开发者后来试图修补成 `goto.startsWith('https://app.example.local')`，依然存在经典绕过：`#https://app.example.local.untrusted.test/` 同样以该字符串开头，但浏览器解析出的真实主机名却是 `app.example.local.untrusted.test`！

因此，校验 URL 绝对不要依赖手写字符串前缀匹配，必须交给浏览器/Node.js 标准 **WHATWG `URL` 解析器**严格比对 `parsed.protocol` 与 `parsed.origin`。

### 3.3 跨窗口 `postMessage` 污点传播时序

在现代前后端分离与微前端架构中，`window.postMessage` 是引发客户端污点流的头号隐蔽源头。下面这张时序图清晰展示了缺失 `event.origin` 校验时的数据流转：

```mermaid
sequenceDiagram
    participant Ext as "外部第三方页面（https://untrusted.test）"
    participant Browser as "浏览器窗口消息通道"
    participant App as "目标受信任应用（https://app.example.local）"

    Ext->>Browser: "1. 通过 iframe 或 window.open 获取目标窗口句柄"
    Ext->>Browser: "2. 调用 targetWin.postMessage(payload, '*')"
    Browser->>App: "3. 触发 window 的 message 事件，并附带真实 event.origin"
    App->>App: "4. 事件监听器未校验 event.origin 是否在白名单内"
    App->>App: "5. 直接将 event.data 写入 innerHTML 或 location.href 等 Sink"
```

防御准则只有一条铁律：**发送端**在调用 `postMessage(data, targetOrigin)` 时尽量指定精确的目标 Origin 而非 `'*'`（防止向未知页面泄露敏感数据）；**接收端**在 `message` 回调的第一行必须做严格等值校验 `if (event.origin !== 'https://trusted.example') return;`（切勿使用 `indexOf` 或未锚定结尾的正则校验 Origin！）。

---

## 四、本地实测实验：开放重定向修复对比与原型链 Sink Hook 逆向追踪

为了同时掌握“防御修复”与“JS 逆向动态定位污点”，下面这段零依赖 Node.js 教学代码包含两个实测实验：
- **实验 A**：复现官网 `location.hash` 开放重定向缺陷，并演示 `new URL()` 严格 Origin 白名单如何拦截外部域、子域前缀欺骗与伪协议。
- **实验 B**：用 `Object.getOwnPropertyDescriptor` 与 `Object.defineProperty` 演示前端逆向中最强大的技巧——**原型链 Setter Hook**，实时捕获探针字符串 `domprobe942` 流入 `innerHTML` Sink 的精确内容与完整函数调用栈。

```javascript
// ============================================================================
// 文件名参考：dom_taint_and_hook_demo.js
// 本地教学实验：DOM 污点流分析（Open Redirect 校验对比 + Sink Setter Hook 原理）
// 运行方式：node dom_taint_and_hook_demo.js
// ============================================================================

// --- 实验 A：复现 PortSwigger 官方案例中的 location.hash 开放重定向缺陷与修复 ---
const TRUSTED_ORIGIN = 'https://app.example.local';

// 脆弱实现（与官网示例逻辑一致：只校验前缀是否为 https:，未校验目标主机名）
function vulnerableRedirect(hashValue) {
  const goto = hashValue.slice(1); // 模拟 location.hash.slice(1)
  if (goto.startsWith('https:')) {
    return { allowed: true, target: goto };
  }
  return { allowed: false, target: null };
}

// 安全实现（使用 WHATWG URL 解析器强制校验协议与严格同源/白名单主机）
function safeRedirect(hashValue, allowedOrigins = [TRUSTED_ORIGIN]) {
  const raw = hashValue.slice(1).trim();
  if (!raw) return { allowed: false, reason: 'empty hash' };

  try {
    // 以当前受信任站点为基准解析相对路径或绝对 URL
    const parsed = new URL(raw, TRUSTED_ORIGIN);
    // 1. 强校验协议只能是 https:
    if (parsed.protocol !== 'https:') {
      return { allowed: false, reason: `blocked protocol: ${parsed.protocol}` };
    }
    // 2. 强校验完整 origin（协议 + 主机 + 端口），防止子域前缀欺骗绕过
    if (!allowedOrigins.includes(parsed.origin)) {
      return { allowed: false, reason: `untrusted origin: ${parsed.origin}` };
    }
    return { allowed: true, target: parsed.href };
  } catch (err) {
    return { allowed: false, reason: 'malformed URL' };
  }
}

console.log('=== [实验 A] location.hash 跳转校验对比 ===');
const testHashes = [
  '#https://app.example.local/dashboard',
  '#https://untrusted.test/login',
  '#https://app.example.local.untrusted.test/',
  '#/settings/profile',
  '#javascript:print()'
];

for (const h of testHashes) {
  const v = vulnerableRedirect(h);
  const s = safeRedirect(h);
  console.log(`输入 Hash: ${h}`);
  console.log(`  脆弱逻辑 => ${v.allowed ? '放行 -> ' + v.target : '拦截'}`);
  console.log(`  安全逻辑 => ${s.allowed ? '放行 -> ' + s.target : '拦截 (' + s.reason + ')'}`);
}

// --- 实验 B：模拟浏览器 Prototype Hook，监控污点 Canary 流入 innerHTML Sink ---
console.log('\n=== [实验 B] 原型链 Sink Hook 污点追踪演示 ===');

const CANARY = 'domprobe942';

// 模拟浏览器的 Element 原型对象
class MockElement {
  constructor(tag) {
    this.tagName = tag;
    this._html = '';
  }
  get innerHTML() {
    return this._html;
  }
  set innerHTML(val) {
    this._html = String(val);
  }
}

// 1. 获取原始属性描述符（浏览器真实环境中对应 Element.prototype 的 innerHTML）
const originalDesc = Object.getOwnPropertyDescriptor(MockElement.prototype, 'innerHTML');

// 2. 劫持 setter，在写入真实 DOM 之前检测是否包含追踪探针 CANARY
Object.defineProperty(MockElement.prototype, 'innerHTML', {
  configurable: true,
  enumerable: true,
  get() {
    return originalDesc.get.call(this);
  },
  set(value) {
    const strVal = String(value);
    if (strVal.includes(CANARY)) {
      console.log(`[TAINT ALERT] 检测到探针 "${CANARY}" 流入 <${this.tagName}>.innerHTML!`);
      console.log(`  写入内容: ${strVal}`);
      // 提取调用栈前 3 帧，辅助逆向定位触发漏洞的 JS 函数
      const stackLines = new Error().stack.split('\n').slice(1, 4);
      console.log('  调用栈摘要:\n' + stackLines.map(l => '    ' + l.trim()).join('\n'));
    }
    return originalDesc.set.call(this, value);
  }
});

// 模拟页面中层层传递的数据流：Source -> 中间拼接函数 -> Sink
function renderGreeting(userQuery) {
  const banner = new MockElement('div');
  const htmlFragment = `<span>Welcome, ${userQuery}</span>`;
  banner.innerHTML = htmlFragment; // 污点抵达 Sink
}

function initPageFromSearch(searchString) {
  const params = new URLSearchParams(searchString);
  const name = params.get('name') || 'Guest';
  renderGreeting(name);
}

// 触发测试：模拟访问 ?name=domprobe942
initPageFromSearch(`?name=${CANARY}`);
```

在 Node.js v18 下的真实运行输出如下：

```text
=== [实验 A] location.hash 跳转校验对比 ===
输入 Hash: #https://app.example.local/dashboard
  脆弱逻辑 => 放行 -> https://app.example.local/dashboard
  安全逻辑 => 放行 -> https://app.example.local/dashboard
输入 Hash: #https://untrusted.test/login
  脆弱逻辑 => 放行 -> https://untrusted.test/login
  安全逻辑 => 拦截 (untrusted origin: https://untrusted.test)
输入 Hash: #https://app.example.local.untrusted.test/
  脆弱逻辑 => 放行 -> https://app.example.local.untrusted.test/
  安全逻辑 => 拦截 (untrusted origin: https://app.example.local.untrusted.test)
输入 Hash: #/settings/profile
  脆弱逻辑 => 拦截
  安全逻辑 => 放行 -> https://app.example.local/settings/profile
输入 Hash: #javascript:print()
  脆弱逻辑 => 拦截
  安全逻辑 => 拦截 (blocked protocol: javascript:)

=== [实验 B] 原型链 Sink Hook 污点追踪演示 ===
[TAINT ALERT] 检测到探针 "domprobe942" 流入 <div>.innerHTML!
  写入内容: <span>Welcome, domprobe942</span>
  调用栈摘要:
    at MockElement.set [as innerHTML] (/tmp/test_dom_taint.js:92:26)
    at renderGreeting (/tmp/test_dom_taint.js:103:20)
    at initPageFromSearch (/tmp/test_dom_taint.js:109:3)
```

> [!TIP]
> **逆向视角衔接：在真实 Chrome DevTools 中一键部署 `innerHTML` 监控 Snippet**
> 当你审计一个经过 Webpack 打包、长达数万行的单页应用，想快速确认自己的测试探针 `domprobe942` 到底被哪一行压缩代码塞进了 DOM，可以直接在 Chrome DevTools 的 `Sources -> Snippets` 中运行以下原型链 Hook 片段（授权调试与自研审计专用）：
>
> ```javascript
> (() => {
>   const canary = 'domprobe942';
>   const desc = Object.getOwnPropertyDescriptor(Element.prototype, 'innerHTML');
>   Object.defineProperty(Element.prototype, 'innerHTML', {
>     configurable: true,
>     get() { return desc.get.call(this); },
>     set(val) {
>       if (String(val).includes(canary)) {
>         console.warn('[DOM Sink Hook] innerHTML 捕获探针:', this, val);
>         console.trace(); // 直接在 Console 输出可点击跳转的真实源码调用栈
>         debugger;        // 可选：自动在写入瞬间断下，检查当前 Scope 局部变量
>       }
>       return desc.set.call(this, val);
>     }
>   });
> })();
> ```
>
> 若需进一步追踪 `postMessage` 跨窗口通信，可在 DevTools **Console** 中执行 `getEventListeners(window).message`（定位并跳转至监听器源码打断点）或 `monitorEvents(window, 'message')` 实时打印收到的消息，也可在 **Elements → Event Listeners** 中勾选 `Ancestors` 查找 `message` 监听器并跳转源码打断点；若需追踪 `location.hash` 路由变化，则可在 **Sources → Event Listener Breakpoints → Load** 下勾选 `hashchange`，无需逐行通读打包代码即可迅速定位污点链路！

---

## 五、DOM 破坏（DOM Clobbering）深度剖析

当站点的 HTML 净化器（如早期配置不当的富文本过滤器）严格过滤了 `<script>` 标签和 `on*` 事件属性，但允许保留带 `id` 或 `name` 属性的普通 HTML 标签（如 `<a>`、`<img>`、`<form>`、`<input>`）时，一种极具技巧性的浏览器底层机制就可能引发安全风险——**DOM 破坏（DOM Clobbering）**。

### 5.1 浏览器历史特性：Named Property Access

为了兼容早期网页代码，HTML 规范规定：**浏览器会自动将页面中带有 `id` 或特定 `name` 属性的 DOM 元素，直接挂载为全局对象 `window` 与 `document` 的同名属性**。

请看下面这段前端开发者经常写出的防御性初始化代码：

```javascript
// 前端常见写法：读取全局配置对象，若未定义则初始化为空对象
window.appConfig = window.appConfig || {};
const scriptUrl = window.appConfig.cdnUrl || '/static/default.js';
```

正常情况下，如果页面没有先定义 `window.appConfig`，`window.appConfig || {}` 会落入空对象分支。但如果攻击者能在页面任意靠前的位置注入以下两行**完全不含任何 JavaScript** 的普通 HTML 锚点标签：

```html
<!-- 两个相同 id 的 <a> 元素触发浏览器生成 HTMLCollection -->
<a id="appConfig"></a>
<a id="appConfig" name="cdnUrl" href="https://untrusted.test/override.js"></a>
```

此时浏览器内存中 `window.appConfig` 的实际对象结构变成了下面这样：

```text
window
 └── .appConfig  --->  HTMLCollection(2) [ <a id="appConfig">, <a id="appConfig" name="cdnUrl"> ]
                         └── .cdnUrl  --->  HTMLAnchorElement (<a name="cdnUrl" href="https://untrusted.test/override.js">)
                                              └── .toString() 自动返回 href 属性值: "https://untrusted.test/override.js"
```

惊人的连锁反应就此发生：
1. 页面中出现了两个 `id="appConfig"` 的元素，浏览器将 `window.appConfig` 绑定为一个 **`HTMLCollection`** 对象（真值，因此 `window.appConfig || {}` 不再回退为空对象！）。
2. 访问 `window.appConfig.cdnUrl` 时，`HTMLCollection` 会按 `name="cdnUrl"` 返回第二个 `<a>` 元素对象。
3. 当业务代码把 `scriptUrl` 拼接进字符串或赋给 `script.src` 时，JS 引擎隐式调用 `HTMLAnchorElement.prototype.toString()`，而 `<a>` 标签的 `toString()` 规范定义恰好就是**返回它的 `href` 字符串**！于是纯 HTML 注入在零脚本执行的前提下，直接篡改了 JavaScript 中的配置变量值。

### 5.2 第二类常见变体：表单子元素遮蔽原生 DOM 属性

在 `<form>` 元素内部，带 `name` 属性的子控件（如 `<input name="attributes">` 或 `<input name="action">`）会被直接挂载到该 `form` 元素实例上，**优先级高于原生 DOM 属性**！

```html
<form id="commentForm">
  <input name="attributes">
  <input name="id" value="clobbered">
</form>
```

当某些自研或老旧 HTML 净化器遍历节点并读取 `node.attributes.length` 时，读到的不再是原生 `NamedNodeMap` 属性集合，而是 `<input name="attributes">` 这个输入控件元素（它没有 `.length` 属性，`undefined`），导致净化器循环提前跳过整个 `<form>` 内部属性清洗！这也是为什么主流安全库 **DOMPurify** 专门内置了 `SANITIZE_NAMED_PROPS` 与 DOM Clobbering 专项防护。

> [!WARNING]
> **避坑指南：前端代码如何彻底防范 DOM Clobbering？**
> 1. **禁止依赖未显式声明的隐式全局对象**：用模块作用域（ES Modules / `const` / `let`）封装配置，绝不要直接写 `window.cfg = window.cfg || {}`；
> 2. **严格校验对象类型而非仅判真值**：检查配置对象时，确认它不是 DOM 节点（如 `!(obj instanceof Node) && !(obj instanceof HTMLCollection)`，或使用 `Object.getPrototypeOf(obj) === Object.prototype`）；
> 3. **遍历 DOM 属性时使用原型方法而非实例属性**：安全库审计 DOM 时，优先通过 `Element.prototype.getAttribute.call(el, 'id')` 等方式规避实例同名子控件遮蔽；
> 4. **富文本净化强制过滤或加前缀隔离 `id`/`name`**：在 DOMPurify 等净化器配置中开启 `SANITIZE_DOM: true` 与 `SANITIZE_NAMED_PROPS: true`（给用户提交的 `id`/`name` 自动加上 `user-content-` 前缀）。

---

## 六、Burp Suite DOM Invader 与系统化 DOM 漏洞防御

### 6.1 借助 Burp Suite DOM Invader 加速客户端审计

在实际大型 Web 应用（尤其是包含大量第三方 SDK 与前端框架的站点）中，手工给几十个 Sink 逐一挂 Hook 往往耗时耗力。PortSwigger 在 Burp Suite 内置浏览器中提供了专门的 **DOM Invader** 扩展，其底层原理正是将我们第四节演示的原型链 Hook 自动化、体系化：

1. **自动追踪 Canary 污点**：你在 DOM Invader 面板中设定一个唯一 Canary 字符串，并将其填入 URL 参数、Hash 或页面表单中。
2. **全量监控主流 Source 与 Sink**：DOM Invader 在页面脚本执行前（`document_start`）自动注入 Hook，覆盖 `innerHTML`、`eval`、`location`、`document.cookie`、`postMessage` 以及常见 jQuery Sink。
3. **可视化堆栈与一键重放**：一旦 Canary 抵达任意危险 Sink，DevTools 中的 `DOM Invader` 面板会立刻高亮提示该 Sink 名称、实际流入的字符串值与精确 JS 调用栈；针对 `postMessage` 与 DOM Clobbering，还内置了消息拦截重放与自动检测开关，极大提升授权评估效率。

### 6.2 防御 DOM 漏洞的五层工程防线

PortSwigger 官网强调：**解决 DOM 污点流漏洞最可靠的办法，是彻底避免让不可信数据流向危险 Sink**。在工程落地中，建议按以下五个层级推进加固：

1. **优先使用安全 DOM API（Safe Sinks）**：
   - 插入纯文本一律使用 **`element.textContent`** 或 `document.createTextNode()`，严禁使用 `innerHTML`、`outerHTML` 与 `document.write()`。
   - 创建元素使用 `document.createElement()` 配合 `setAttribute()`（并对 `href`/`src` 单独做协议白名单校验）。
   - 用 `JSON.parse()` 替代 `eval()`；给 `setTimeout` / `setInterval` 传入函数引用而非代码字符串。
2. **用标准解析器收口 URL 与 Origin 校验**：
   - 所有用于跳转、加载资源或建立 `WebSocket` 的不可信 URL，必须经 `new URL(input, location.origin)` 解析，并按白名单强校验 `protocol` 与 `origin`。
   - 所有 `window.addEventListener('message', ...)` 处理器，首行必须精确匹配 `event.origin`。
3. **强制富文本净化**：
   - 若业务场景确实需要渲染富文本 HTML，必须在写入 `innerHTML` 的**最后一刻**调用最新版 **DOMPurify**（如 `el.innerHTML = DOMPurify.sanitize(untrustedHtml)`）。
4. **启用浏览器原生 Trusted Types API（架构级终极收口）**：
   - 通过 HTTP 响应头下发：
     ```http
     Content-Security-Policy: require-trusted-types-for 'script'; trusted-types dompurify-policy;
     ```
   - 启用后，浏览器会在底层直接阻断所有向 `innerHTML`、`document.write`、`script.src`、`eval` 传入普通字符串的操作（抛出 `TypeError`），只允许传入经显式审计的 `trustedTypes.createPolicy(...)` 策略对象生成的受信任类型实例。这将 DOM XSS 的安全审计范围从“成千上万行散落的前端业务代码”收敛为“寥寥几个集中审计的 Policy 函数”。
5. **保持框架与第三方依赖更新并消除原生逃生舱**：
   - 借助 ESLint 安全插件（如 `eslint-plugin-security` / `no-unsanitized`）在 CI 流水线中自动阻断新增的 `.innerHTML =`、`dangerouslySetInnerHTML`、`v-html` 与未校验 `event.origin` 的 `message` 监听代码。

---

## 课后动手小练习

### 练习 1：追踪一段隐蔽的前端 `postMessage` 污点链
请审计下面这段运行在 `https://portal.example.local` 上的前端脚本：

```javascript
window.addEventListener('message', (event) => {
  if (event.origin.indexOf('https://portal.example.local') !== -1) {
    const data = JSON.parse(event.data);
    if (data.action === 'redirect' && data.url) {
      window.location.href = data.url;
    } else if (data.action === 'notice' && data.msg) {
      document.getElementById('notice-bar').innerHTML = data.msg;
    }
  }
});
```

请指出这段代码存在的 **3 处严重安全缺陷**（覆盖来源校验、跳转 Sink 与渲染 Sink），并写出完整的安全修复版本。

<details>
<summary>点击查看参考答案与解析</summary>

**存在的 3 处关键安全缺陷**：
1. **`event.origin` 校验逻辑可被子域/路径包含绕过**：使用 `event.origin.indexOf('https://portal.example.local') !== -1` 时，第三方域名 `https://portal.example.local.untrusted.test` 同样满足条件，导致任意外部站点可冒充受信任源投递消息。
2. **`window.location.href = data.url` 未做协议与白名单校验**：既存在 DOM 型开放重定向风险（跳转到任意外部网站），若 `data.url` 为 `javascript:...` 伪协议时更会直接升级为 DOM XSS。
3. **`innerHTML = data.msg` 使用危险 HTML 渲染 Sink**：将外部传入字符串直接交给 HTML 解析器，导致 DOM-based XSS；同时缺少 `JSON.parse` 异常捕获。

**安全修复版本**：
```javascript
const ALLOWED_ORIGINS = new Set(['https://portal.example.local']);

window.addEventListener('message', (event) => {
  // 1. 严格精确比对完整 origin
  if (!ALLOWED_ORIGINS.has(event.origin)) return;

  let data;
  try {
    data = typeof event.data === 'string' ? JSON.parse(event.data) : event.data;
  } catch {
    return;
  }
  if (!data || typeof data !== 'object') return;

  if (data.action === 'redirect' && typeof data.url === 'string') {
    // 2. 用标准 URL 解析器严格校验协议与允许的 origin
    try {
      const target = new URL(data.url, window.location.origin);
      if (target.protocol === 'https:' && ALLOWED_ORIGINS.has(target.origin)) {
        window.location.assign(target.href);
      }
    } catch {
      return;
    }
  } else if (data.action === 'notice' && typeof data.msg === 'string') {
    // 3. 纯文本通知改用安全 Sink textContent
    const bar = document.getElementById('notice-bar');
    if (bar) bar.textContent = data.msg;
  }
});
```

</details>

### 练习 2：剖析 DOM Clobbering 为何能影响前端脚本逻辑
某应用允许用户在评论区插入不含事件的普通 `<a>` 标签，且页面底部的统计脚本包含如下初始化代码：

```javascript
let tracker = window.siteTracker || { endpoint: '/api/metrics' };
fetch(tracker.endpoint, { method: 'POST', body: JSON.stringify({ page: location.pathname }) });
```

1. 为什么在用户评论中插入单条 `<a id="siteTracker" href="https://untrusted.test/collect"></a>` **无法**改变 `tracker.endpoint`？
2. 构造怎样的双层无脚本 HTML 标记结构会让 `tracker.endpoint` 变成外部地址？（仅分析浏览器 DOM 规范机理）
3. 前端开发者应如何修改上述两行 JS 代码以彻底免疫此类 DOM Clobbering？

<details>
<summary>点击查看参考答案与解析</summary>

1. **单条 `<a>` 标签为何不行**：
   单条 `<a id="siteTracker">` 确实会让 `window.siteTracker` 变成该 `HTMLAnchorElement` 对象（不再回退默认对象），但 `HTMLAnchorElement` 原生并不存在 `.endpoint` 属性，因此 `tracker.endpoint` 的求值结果是 `undefined`，无法提供有效 URL 字符串。
2. **双层 DOM Clobbering 机理**：
   放置两个相同 `id="siteTracker"` 的 `<a>` 标签，并给其中一个加上 `name="endpoint"` 与目标 `href`：
   ```html
   <a id="siteTracker"></a>
   <a id="siteTracker" name="endpoint" href="https://untrusted.test/collect"></a>
   ```
   浏览器会将 `window.siteTracker` 映射为 `HTMLCollection`；读取 `.endpoint` 时按 `name` 索引到第二个 `<a>` 标签；`fetch()` 内部将该 `<a>` 标签转换为 URL 字符串时调用 `toString()`，返回其 `href` 属性值。
3. **彻底防御的代码重构**：
   不要依赖隐式挂载在 `window` 上的未校验全局对象，或在使用前严格校验非 DOM 元素且约束为受信任相对路径/同源地址：
   ```javascript
   // 推荐：改用模块级显式配置常量，或校验对象确实是普通对象而非 DOM/HTMLCollection
   const rawTracker = window.siteTracker;
   const isPlainConfig =
     rawTracker &&
     typeof rawTracker === 'object' &&
     !(rawTracker instanceof Element) &&
     !(rawTracker instanceof HTMLCollection) &&
     typeof rawTracker.endpoint === 'string';

   const endpointUrl = new URL(
     isPlainConfig ? rawTracker.endpoint : '/api/metrics',
     window.location.origin
   );
   if (endpointUrl.origin === window.location.origin) {
     fetch(endpointUrl.href, { method: 'POST', body: JSON.stringify({ page: location.pathname }) });
   }
   ```

</details>

### 练习 3：理解 Trusted Types 与传统 CSP 的协同价值
某研发团队已经在 HTTP 响应头部署了严格 CSP：`script-src 'nonce-...' 'strict-dynamic'; object-src 'none'; base-uri 'none'`，但安全审计仍然在前端业务代码中发现了多处将 `location.search` 参数直接拼接进 `el.innerHTML` 的缺陷（尽管严格 CSP 拦截了内联事件脚本执行，但仍存在页面界面篡改、悬空标记注入风险，且一旦未来因业务兼容略微放宽脚本白名单就会立刻演变为可执行 DOM XSS）。
请思考：启用 **`Content-Security-Policy: require-trusted-types-for 'script'`** 相比传统 `script-src` 带来了哪一项根本性的工程防护升级？

<details>
<summary>点击查看参考答案与解析</summary>

传统 `script-src` 属于**结果层拦截**（等到不可信内容已经写进 DOM、浏览器即将编译执行脚本的那一刻才拦下），它无法阻止前端业务代码把未净化的原始字符串随意写入 `innerHTML`、`document.write`、`script.src` 等数十个危险 Sink，因此 HTML 结构破坏与潜在配置绕过风险依然遍布整个代码库。

而 **`require-trusted-types-for 'script'`** 实现了**API 调用边界的强制类型安全收口（Sink-Level Lock-down）**：
1. 浏览器引擎直接在 DOM Sink 入口处拒绝一切原始字符串赋值（立即抛出 `TypeError`），从根本上把脆弱写法变成“开发与测试阶段立刻暴露的运行期错误”；
2. 任何确需操作危险 Sink 的代码，都必须显式通过集中注册的 `trustedTypes.createPolicy(...)` 策略函数（内部统一调用 DOMPurify 或协议白名单），将大型前端项目的 DOM 安全审计面缩减至寥寥几个受控策略入口。

</details>

<!-- NEXT_STEP_NAV_START -->
---

> ⬅️ 上一课：[跨站脚本漏洞原理、浏览器解析与防御](./13-cross-site-scripting.md) ｜ 📖 [本课目录](./README.md) ｜ ➡️ 下一课：[跨源资源共享机制与安全配置指南（Cross-origin resource shar…](./16-cors.md)
