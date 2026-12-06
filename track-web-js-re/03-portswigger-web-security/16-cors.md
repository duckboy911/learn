# 跨源资源共享机制与安全配置指南（Cross-origin resource sharing (CORS)）

> 📍 **当前位置**：[首页](../../README.md) › [🧭 通关向导](../../LEARNING-PATH.md) › [补充支线](../README.md) › [W.5 PortSwigger Web 安全实验室（32 专题）](./README.md) › 第 8 / 32 课

> | 项目 | 内容 |
> | :--- | :--- |
> | **所属阶段** | [补充支线：Web / JavaScript 逆向方向](../README.md) |
> | **所属课程** | [W.3 PortSwigger Web Security Academy（全 32 个官网专题）](./README.md)（第 16 / 32 课） |
> | **原课程直达** | [Cross-origin resource sharing (CORS) — PortSwigger Web Security Academy](https://portswigger.net/web-security/cors) |
> | **时长 / 章节范围** | PortSwigger 官网专题（涵盖 CORS 定义、同源策略 SOP 边界、HTTP 跨源头与预检机制、六大常见 CORS 配置失误、生产级防护规范及 Burp/DevTools 配置审计流程） |
> | **前置知识** | 完成 [15 Cross-site request forgery (CSRF)](./15-csrf.md)，熟悉 HTTP 请求/响应头、URL 结构、Fetch API 及 Chrome DevTools Network 面板基础 |
> | **资料溯源与严谨度标注** | 基于 PortSwigger Web Security Academy 官网 CORS 专题正文与大纲编写；文内所有 CORS 策略校验代码与输出均在本地 Python 环境实测复现，采用架构防御与配置审计视角讲解，严禁对未授权目标执行任何测试 |

---

## 本节学习目标

学完本课，你将能够：

1. 准确理解 **同源策略（Same-Origin Policy, SOP）** 的三元组判定规则，并说明 **跨源资源共享（CORS）** 如何通过 HTTP 响应头实现受控的跨源数据读取。
2. 掌握 CORS 协议核心 HTTP 头（`Origin`、`ACAO`、`ACAC`、`ACAM`、`ACAH`、`ACEH`、`Vary: Origin`）的职责，彻底分清**简单请求**与**预检请求（`OPTIONS` Preflight）**的触发条件与时序差异。
3. 识别六类高频 **CORS 配置失误**（盲目反射 `Origin`、`Origin` 字符串解析缺陷、白名单放行 `null` 源、宽泛子域信任、明文 HTTP 协议混用及内网宽松通配符）背后的信任边界风险。
4. 编写符合生产级安全标准的 **规范化精确白名单 CORS 中间件**，理解为何动态返回 `ACAO` 时必须同步设置 `Vary: Origin` 防止缓存串包。
5. 结合 **Chrome DevTools** 与 **Burp Suite** 完成授权系统的 CORS 配置合规审计，并利用预检请求辅助前端 JS 逆向与 API 接口分析。

---

## 核心英文术语对照表

| 英文术语 | 中文含义 | 本课核心理解 |
| :--- | :--- | :--- |
| **Cross-Origin Resource Sharing (CORS)** | 跨源资源共享 | 浏览器基于 HTTP 头部协商实现的受控跨源访问机制，用于在保障安全的前提下灵活放宽同源策略 |
| **Same-Origin Policy (SOP)** | 同源策略 | 浏览器底层隔离机制，默认禁止不同源的脚本读取彼此的 HTTP 响应数据，保护用户隐私与会话状态 |
| **Origin** | 源（来源三元组） | 由协议（Scheme）、主机名（Host）与端口（Port）共同组成的 Web 安全边界标识 |
| **Simple Request** | 简单请求 | 满足特定方法、请求头与 `Content-Type` 约束的跨源请求，浏览器直接发送而无需前置 `OPTIONS` 预检 |
| **Preflight Request** | 预检请求 | 跨源请求携带自定义头、非简单方法或 JSON 等类型时，浏览器自动先行发送的 `OPTIONS` 权限探测请求 |
| **`Access-Control-Allow-Origin` (ACAO)** | 允许访问的源响应头 | 服务端告知浏览器“哪个源的脚本有权读取本次响应内容”的核心响应头（可为单个具体源或 `*`） |
| **`Access-Control-Allow-Credentials` (ACAC)** | 允许携带凭证响应头 | 设为 `true` 时，允许前端脚本在跨源请求携带 Cookie 或认证信息的前提下读取响应；规范禁止与 `ACAO: *` 同时生效 |
| **`Access-Control-Allow-Methods` (ACAM)** | 允许的跨源方法响应头 | 服务端在预检响应中声明允许跨源使用的 HTTP 方法列表（如 `GET, POST, PUT`） |
| **`Access-Control-Allow-Headers` (ACAH)** | 允许的跨源请求头响应头 | 服务端在预检响应中声明允许前端在跨源请求中附加的非简单请求头（如 `Authorization, X-CSRF-Token`） |
| **`Access-Control-Expose-Headers` (ACEH)** | 暴露给脚本的响应头 | 指定除默认安全响应头外，哪些额外响应头允许前端 JavaScript 通过 `response.headers.get()` 读取 |
| **Opaque Origin (`null`)** | 不透明源（`null` 源） | 本地文件打开、跨源重定向或受限沙箱 iframe 等场景下浏览器发送的特殊 `Origin: null` 值，生产环境绝不应信任 |
| **`Vary: Origin`** | 按源区分缓存头 | 告知浏览器及中间代理/CDN：响应内容（含 `ACAO` 头）随请求 `Origin` 变化，必须按 `Origin` 分别缓存以防串包 |

---

## 一、什么是 CORS：对同源策略的受控放宽

PortSwigger 官网开宗明义地指出：**跨源资源共享（CORS）是一种浏览器机制，允许网页以受控方式访问位于当前域之外的资源**。它在严格的**同源策略（Same-Origin Policy, SOP）**基础上扩展了业务所需的灵活性——例如前端应用部署在 `https://app.example.com`，需要通过 `fetch` 调用部署在 `https://api.example.com` 的后端数据接口。

与此同时，官网在首段就纠正了一个业界流传甚广的误解：**CORS 不是用来防御跨站请求伪造（CSRF）的安全机制**。CORS 控制的是“**外部源的脚本能否读取目标服务器的响应内容**”，而正如上一课 [15 Cross-site request forgery (CSRF)](./15-csrf.md) 所述，许多简单跨站写请求根本不需要读取响应即可完成状态变更。

### 1.1 回顾同源策略（SOP）的精确边界

两个 URL 是否属于**同源（Same-Origin）**，严格取决于三要素是否全部一致：**协议（Scheme）+ 完整主机名（Host）+ 端口（Port）**。以基准源 `https://portal.example.com:443/dashboard` 为例：

| 对比 URL | 是否同源？ | 差异点说明 |
| :--- | :---: | :--- |
| `https://portal.example.com/api/profile` | **是** | 协议、主机名、默认 HTTPS 端口 443 完全相同（路径不影响源判定） |
| `http://portal.example.com/api/profile` | **否** | 协议不同（`http` vs `https`）且默认端口不同（80 vs 443） |
| `https://api.example.com/api/profile` | **否** | 主机名不同（不同子域即属于跨源） |
| `https://portal.example.com:8443/api/profile` | **否** | 端口不同（8443 vs 443） |

在没有开启 CORS 授权的默认状态下，SOP 允许页面加载跨源静态资源（如图片、样式表）或发起部分跨源请求，但浏览器内核会**严厉拦截跨源脚本读取目标接口的响应正文与敏感响应头**，从而防止任意陌生网页读取用户在其他网站已登录状态下的数据。

---

## 二、CORS 协议交互机制：简单请求与预检请求（Preflight）

CORS 协议完全建立在**浏览器与服务端之间的 HTTP 头部协商**之上。核心规则由服务端声明，但最终的“拦截还是放行响应给 JavaScript”是由**用户浏览器强制执行**的。

### 2.1 核心 HTTP 请求头与响应头速查

| 头部方向 | HTTP 头部名称 | 作用说明 |
| :--- | :--- | :--- |
| **浏览器请求头** | `Origin` | 浏览器自动附加且前端脚本无法伪造，标明发起请求的页面所属源（如 `https://app.example.com`） |
| **浏览器预检头** | `Access-Control-Request-Method` | 预检 `OPTIONS` 请求中预告实际请求将使用的 HTTP 方法（如 `PUT`） |
| **浏览器预检头** | `Access-Control-Request-Headers` | 预检 `OPTIONS` 请求中预告实际请求将携带的自定义头（如 `authorization, content-type`） |
| **服务端响应头** | `Access-Control-Allow-Origin` | 声明允许读取响应的源；支持单一具体源或通配符 `*`（不可列举多个逗号分隔的源） |
| **服务端响应头** | `Access-Control-Allow-Credentials` | 仅在需要跨源附带 Cookie / HTTP 认证并允许脚本读响应时设为 `true` |
| **服务端响应头** | `Access-Control-Allow-Methods` | 预检响应中列明允许跨源调用的方法集合 |
| **服务端响应头** | `Access-Control-Allow-Headers` | 预检响应中列明允许跨源发送的自定义请求头集合 |
| **服务端响应头** | `Access-Control-Expose-Headers` | 声明允许前端脚本额外读取的响应头（如 `X-Request-Id`） |
| **服务端响应头** | `Access-Control-Max-Age` | 指示浏览器缓存本次预检结果的秒数，减少重复 `OPTIONS` 往返开销 |

### 2.2 简单请求 vs 预检请求（`OPTIONS`）

Fetch 规范将跨源请求分为两类：

1. **简单请求（Simple Request）**：同时满足以下全部条件时，浏览器直接发出实际请求，并在收到响应后再比对 `ACAO` / `ACAC` 决定是否把响应交给前端脚本：
   - 方法仅为 `GET`、`HEAD` 或 `POST`；
   - 除了浏览器默认头外，仅手动设置了 CORS 安全列表头（如 `Accept`、`Accept-Language`、`Content-Language`、`Content-Type`）；
   - `Content-Type`（若存在）仅限 `application/x-www-form-urlencoded`、`multipart/form-data` 或 `text/plain` 之一。
2. **预检请求（Preflight Request）**：只要超出上述任一条件——例如使用 `PUT` / `DELETE` 方法、发送 `Content-Type: application/json`，或附加了 `Authorization` / `X-Custom-Sign` 等自定义头——浏览器都会**先自动发起一次 `OPTIONS` 预检请求**，待服务端明确授权后，再发出真正的业务请求：

```mermaid
sequenceDiagram
    participant B as "用户浏览器（https://app.example.com）"
    participant S as "跨源 API 服务端（https://api.example.com）"

    Note over B: "前端调用 fetch 发送 JSON 并携带自定义头与凭证"
    B->>S: "1. OPTIONS /v1/profile（附带 Origin、ACRM: POST、ACRH: content-type, x-trace-id）"
    S-->>B: "2. 204 No Content（返回 ACAO、ACAC: true、ACAM、ACAH、Vary: Origin）"
    Note over B: "浏览器校验预检响应头全部通过"
    B->>S: "3. POST /v1/profile（携带 Origin、Cookie 与 JSON 请求体）"
    S-->>B: "4. 200 OK（返回 ACAO、ACAC: true、Vary: Origin 与 JSON 数据）"
    Note over B: "浏览器校验响应头通过，将响应体安全交付给前端 JS"
```

### 2.3 前端 Fetch 调用与跨源凭证配置示例

下面这段前端 JavaScript 代码展示了如何在受控的跨源架构中发起带凭证的 JSON 请求，并说明了响应头可见性规则：

```javascript
// 前端跨源 API 调用示例（页面位于 https://app.example.com）
async function fetchAccountProfile() {
  const response = await fetch("https://api.example.com/v1/profile", {
    method: "POST",
    // 显式声明跨源模式（浏览器 fetch 对跨源 URL 的默认值即为 "cors"）
    mode: "cors",
    // 只有设置为 "include" 时，跨源请求才会携带 api.example.com 的 Cookie；
    // 此时服务端必须返回精确匹配的 ACAO（不能为 "*"）且 ACAC 为 "true"
    credentials: "include",
    headers: {
      // application/json 会触发浏览器的 OPTIONS 预检请求
      "Content-Type": "application/json",
      // 自定义请求头同样要求服务端在 Access-Control-Allow-Headers 中显式放行
      "X-Trace-Id": "trace-2026-001",
    },
    body: JSON.stringify({ includePreferences: true }),
  });

  if (!response.ok) {
    throw new Error(`API 返回异常状态码：${response.status}`);
  }

  // 若服务端未在 Access-Control-Expose-Headers 中声明 X-Request-Id，
  // 即使 Network 面板可见该响应头，前端 JS 读取结果也会是 null
  const requestId = response.headers.get("X-Request-Id");
  const data = await response.json();
  return { requestId, data };
}
```

> [!TIP]
> **逆向与调试视角衔接**：很多初学者在使用 Chrome DevTools 或 Burp Suite 分析前后端分离站点时，经常遇到一个令人费解的现象——在抓包工具里明明看到服务器返回了 `HTTP/1.1 200 OK` 和完整的 JSON 响应体，但浏览器控制台却报红 `Access to fetch at '...' has been blocked by CORS policy`。
> 记住核心规律：**CORS 是浏览器端执行的响应访问策略，不是服务端防火墙**。请求确实已经到达服务器并拿回了响应字节，只是浏览器安全层在把响应交给前端 JavaScript 之前，因为未匹配到合规的 `Access-Control-Allow-Origin` 而将其拦截。在前端 JS 逆向中，全局搜索 `credentials: "include"` 或 `withCredentials = true` 也能迅速定位所有涉及跨源身份凭证的敏感接口调用。

---

## 三、常见 CORS 配置失误与信任边界风险分析

为了解决多子域或合作方系统的跨源访问需求，部分开发者在配置网关或后端中间件时采用了过于宽松或存在解析漏洞的策略。PortSwigger 官网系统总结了**六类最具代表性的 CORS 配置缺陷**，我们在安全架构评审与代码审计中需要逐一核查：

### 3.1 动态无条件反射客户端 `Origin` 头

浏览器规范明确规定：**`Access-Control-Allow-Origin: *` 不能与 `Access-Control-Allow-Credentials: true` 同时生效**（如果服务端同时下发这两项，浏览器会直接拒绝将响应暴露给脚本）。

某些应用为了省去维护白名单的麻烦，选择在后端直接读取请求中的 `Origin` 头并原样回填到 `Access-Control-Allow-Origin`，同时附上 `Access-Control-Allow-Credentials: true`：

```http
HTTP/1.1 200 OK
Access-Control-Allow-Origin: <直接回显任意客户端传入的 Origin>
Access-Control-Allow-Credentials: true
```

**边界后果**：这种写法等于用代码亲手绕过了规范对 `*` + `credentials` 的安全限制，导致**互联网上任意域名的网页脚本**都能在用户已登录状态下读取该敏感接口的私有数据（如 API Key、个人资料或会话信息），同源策略的读保护被彻底撤销。

### 3.2 `Origin` 解析与正则匹配逻辑缺陷

即使开发者意识到了不能盲目反射，转而编写白名单校验逻辑，也常因字符串处理不严谨而留下边界缝隙：

| 常见脆弱写法 | 存在的解析缺陷 | 正确修复方式 |
| :--- | :--- | :--- |
| **仅前缀匹配**：`origin.startswith("https://trusted.example")` | 未校验域名边界，像 `https://trusted.example.other.invalid` 这类以相同前缀开头的外部域也会误判通过 | 使用标准 URL 解析器提取完整 `(scheme, hostname, port)` 后与静态集合精确比对 |
| **仅后缀匹配**：`origin.endswith("trusted.example")` | 缺少域名前置点号边界，像 `https://not-trusted.example` 这类无关主域也会误匹配 | 若确需授权子域，须校验 `hostname == base` 或 `hostname.endswith("." + base)` 且限定协议 |
| **脆弱正则**：未转义 `.` 或未加首尾锚点 `^...$` | 正则中未转义的 `.` 可匹配任意字符（如 `trustedXexample`），缺少锚点会退化为子串包含判断 | 尽量**放弃正则**，优先采用静态白名单集合 `frozenset` 精确查找 |

### 3.3 将 `null` 源列入白名单

有些团队在本地打开 HTML 文件（`file://`）做联调测试时，发现浏览器发出的请求头是 `Origin: null`，于是顺手把 `"null"` 加入服务端的 CORS 允许列表并带入了生产环境。

**安全隐患**：在浏览器规范中，`Origin: null` 代表**不透明源（Opaque Origin）**，并不仅仅来自本地文件——诸如跨源重定向链、带有 `sandbox` 属性的受限嵌入式文档、以及特定 `data:` 协议文档，都会在浏览器发出的请求中自动呈现 `Origin: null`。一旦服务端在生产环境白名单放行 `null` 且搭配 `ACAC: true`，意味着任何外部环境生成的沙箱上下文都可能获得跨源读权限。因此**生产环境必须坚决拒绝 `Origin: null`**。

### 3.4 过宽的子域信任关系与风险传导

如果主站 `https://core.example.com` 的敏感 API 通过泛子域策略信任了所有 `*.example.com`，那么整个安全边界就遵循**木桶效应（短板决定整体水位）**——集团下任何一个早年上线、疏于维护的边缘子域（如测试站或旧营销活动页）只要出现前端脚本注入（XSS）问题，由于该子域被核心域 CORS 充分信任，问题就会沿着信任链横向传导至核心系统的敏感数据接口。

### 3.5 混合明文 HTTP 协议削弱 TLS 边界

如果全站已启用 HTTPS 的核心业务接口，在 CORS 白名单中却放行了某个仅运行在明文 `http://` 下的子域（例如允许 `http://legacy.example.com` 携带凭证读取 `https://core.example.com` 的接口），那么在不安全网络环境下，明文 HTTP 流量的传输层完整性风险会间接危及原本受 HTTPS 保护的核心数据隔离。因此，**HTTPS 接口的 CORS 白名单应严格强制要求受信任源同为 `https://`**。

### 3.6 内网服务与无凭证通配符（`ACAO: *`）

很多开发者认为：“只要我不设置 `Access-Control-Allow-Credentials: true`，把接口设成 `Access-Control-Allow-Origin: *` 就绝对安全。”

在面向全网公开的非敏感只读接口（如公共天气、开放文档）上，这一判断通常成立；但 PortSwigger 特别警示了**企业内网（Intranet）场景**：许多内网研发平台、监控面板或运维 API 习惯依赖“仅内网可达”的网络位置隐式信任，接口本身未要求登录凭证且配置了 `ACAO: *`。当身处企业内网的员工使用同一台电脑的浏览器访问外部网页时，该浏览器同时具备访问公网与内网路由的能力，宽松的 `ACAO: *` 可能令内网非认证接口的数据暴露给外部脚本。因此，内网接口同样应当**落实显式身份认证，并遵循最小权限原则避免滥用通配符**。

> [!WARNING]
> **四大工程避坑指南**：
> 1. **漏写 `Vary: Origin` 导致共享缓存/CDN 串包**：只要服务端根据请求 `Origin` 动态生成 `Access-Control-Allow-Origin` 响应头，就**必须同时返回 `Vary: Origin`**！否则中间 CDN 或反向代理可能把针对源 A 生成的 `ACAO: https://a.example` 缓存下来，错误下发给来自源 B 的用户，不仅造成前端莫名报 CORS 错，还可能在复杂场景下引发缓存污染隐患。
> 2. **切勿误以为 CORS 能限制非浏览器客户端**：CORS 仅由遵循 W3C Fetch 规范的浏览器强制执行；`curl`、Python `requests` 或自定义 HTTP 客户端完全无视 `ACAO` 头。切勿把 CORS 当作后端鉴权或接口防刷手段。
> 3. **禁止同时返回 `ACAO: *` 与 `ACAC: true`**：两者组合直接违反规范，所有现代浏览器均会报错拒绝响应，导致正常业务不可用。
> 4. **注意 4xx / 5xx 错误响应与网关层一致性**：如果只给业务控制器加了 CORS 头，但反向代理（Nginx / API Gateway）返回的 `401`、`429` 或 `502` 响应缺少 `ACAO` 头，前端脚本将无法读取真实的业务错误码，只能看到笼统的 `TypeError: Failed to fetch`，极大增加线上排障难度。

---

## 四、生产级 CORS 防御原则与本地 Python 校验实验

结合 PortSwigger 官网的防护指南，构建安全的 CORS 策略应遵循以下五条铁律：

1. **采用静态精确白名单**：维护明确的受信任源集合（完整 `https://host[:port]`），对请求 `Origin` 做严格 URL 规范化解析后精确查表，绝不盲目反射，也尽量避免手写复杂正则。
2. **严禁白名单化 `null` 源**：任何生产环境都不得允许 `Origin: null` 携带凭证读取敏感响应。
3. **坚持最小信任面与 HTTPS 强制约束**：仅在确有跨源需求的接口启用 CORS 与 `ACAC: true`，避免泛通配全部子域，并禁止 HTTPS 服务信任明文 `http://` 源。
4. **内网零信任隔离**：内网敏感接口禁用无差别 `ACAO: *`，应实施标准身份认证与细粒度授权。
5. **明确职责边界**：CORS 绝不能替代服务端会话鉴权、访问控制（RBAC）或 CSRF Token 防护。

### 本地实测：脆弱策略与生产级加固策略对比

下面这段无外部依赖的 Python 3 代码，直观对比了“常见错误字符串匹配实现”与“规范化解析 + 严格白名单 + 强制 HTTPS + `Vary: Origin`”的生产级 CORS 响应头生成器。将其保存为 `cors_policy_demo.py` 并运行：

```python
from typing import Dict, Optional
from urllib.parse import urlparse


def cors_headers_misconfigured(origin: Optional[str]) -> Dict[str, str]:
    """反面教学示例：集中展示常见的错误 CORS 响应头生成逻辑"""
    if not origin:
        return {}

    # 误配 1：错误地将 null 源加入白名单
    # 误配 2：仅用前缀或后缀字符串匹配，未规范化解析 Scheme / Host / Port
    is_loose_match = (
        origin == "null"
        or origin.startswith("https://trusted.example")
        or origin.endswith("trusted.example")
    )
    if is_loose_match:
        return {
            "Access-Control-Allow-Origin": origin,
            "Access-Control-Allow-Credentials": "true",
            # 隐患：漏掉了 Vary: Origin，容易引发共享代理/CDN 缓存串包
        }
    return {}


# 生产级配置：仅维护精确、不可变的 HTTPS 可信源白名单集合
STRICT_TRUSTED_ORIGINS = frozenset({
    "https://trusted.example",
    "https://portal.trusted.example",
})


def normalize_origin(raw_origin: str) -> Optional[str]:
    """严格规范化 Origin：仅接受合法的 https://host[:port]，拒绝 null、畸形端口及多余成分"""
    if not raw_origin or raw_origin.lower() == "null":
        return None
    try:
        parsed = urlparse(raw_origin)
        port = parsed.port
    except ValueError:
        # 捕获畸形端口（如 :abc、:99999）或非法主机格式引发的 ValueError，避免服务端 500 崩溃
        return None
    # 强制使用 HTTPS，避免明文 HTTP 削弱 TLS 边界
    if parsed.scheme != "https":
        return None
    # 标准 HTTP Origin 头（RFC 6454 / Fetch 规范）不应包含用户信息、路径、参数、查询串或片段
    if not parsed.hostname or parsed.username or parsed.password:
        return None
    if parsed.path or parsed.params or parsed.query or parsed.fragment:
        return None

    host = parsed.hostname.lower()
    # 规范化默认端口 443，保留非标准端口（含 :0）以完成精确匹配
    if port is not None and port != 443:
        return f"{parsed.scheme}://{host}:{port}"
    return f"{parsed.scheme}://{host}"


def cors_headers_secure(origin: Optional[str]) -> Dict[str, str]:
    """加固版本：规范化精确白名单 + 强制 HTTPS + Vary: Origin 缓存隔离"""
    # 响应头随 Origin 动态变化时必须声明 Vary: Origin
    headers: Dict[str, str] = {"Vary": "Origin"}
    if not origin:
        return headers

    normalized = normalize_origin(origin)
    if normalized and normalized in STRICT_TRUSTED_ORIGINS:
        headers["Access-Control-Allow-Origin"] = normalized
        headers["Access-Control-Allow-Credentials"] = "true"
    return headers


if __name__ == "__main__":
    test_origins = [
        ("合法主站源", "https://trusted.example"),
        ("合法子域源", "https://portal.trusted.example"),
        ("前缀匹配边界失误", "https://trusted.example.other.invalid"),
        ("后缀匹配边界失误", "https://not-trusted.example"),
        ("明文 HTTP 协议降级", "http://trusted.example"),
        ("沙箱/重定向 null 源", "null"),
        ("含尾斜杠非法 Origin", "https://trusted.example/"),
        ("畸形端口输入", "https://trusted.example:99999"),
        ("未授权第三方源", "https://untrusted.invalid"),
    ]

    for label, origin in test_origins:
        vuln = cors_headers_misconfigured(origin).get("Access-Control-Allow-Origin", "<拒绝>")
        safe = cors_headers_secure(origin).get("Access-Control-Allow-Origin", "<拒绝>")
        print(f"[{label}] Origin={origin}")
        print(f"  -> 脆弱策略 ACAO: {vuln} | 加固策略 ACAO: {safe}")
```

### 运行命令与实测输出

```bash
python3 cors_policy_demo.py
```

终端输出如下：

```text
[合法主站源] Origin=https://trusted.example
  -> 脆弱策略 ACAO: https://trusted.example | 加固策略 ACAO: https://trusted.example
[合法子域源] Origin=https://portal.trusted.example
  -> 脆弱策略 ACAO: https://portal.trusted.example | 加固策略 ACAO: https://portal.trusted.example
[前缀匹配边界失误] Origin=https://trusted.example.other.invalid
  -> 脆弱策略 ACAO: https://trusted.example.other.invalid | 加固策略 ACAO: <拒绝>
[后缀匹配边界失误] Origin=https://not-trusted.example
  -> 脆弱策略 ACAO: https://not-trusted.example | 加固策略 ACAO: <拒绝>
[明文 HTTP 协议降级] Origin=http://trusted.example
  -> 脆弱策略 ACAO: http://trusted.example | 加固策略 ACAO: <拒绝>
[沙箱/重定向 null 源] Origin=null
  -> 脆弱策略 ACAO: null | 加固策略 ACAO: <拒绝>
[含尾斜杠非法 Origin] Origin=https://trusted.example/
  -> 脆弱策略 ACAO: https://trusted.example/ | 加固策略 ACAO: <拒绝>
[畸形端口输入] Origin=https://trusted.example:99999
  -> 脆弱策略 ACAO: https://trusted.example:99999 | 加固策略 ACAO: <拒绝>
[未授权第三方源] Origin=https://untrusted.invalid
  -> 脆弱策略 ACAO: <拒绝> | 加固策略 ACAO: <拒绝>
```

通过对照输出可以一眼看清：脆弱的字符串前缀/后缀判断与 `null` 放行，会在多种边界输入下错误下发 `ACAO` 与 `ACAC: true`；而基于 `urlparse` 严格规范化加 `frozenset` 精确匹配的加固实现，则只对白名单内的精确 HTTPS 源放行，并同步附带 `Vary: Origin`。

---

## 五、使用 Burp Suite 与 Chrome DevTools 审计 CORS 配置

在 PortSwigger Web Security Academy 授权靶场或企业内部应用上线前的安全评审中，可以按以下系统化流程核查 CORS 配置合规性：

```mermaid
flowchart LR
    A["1. 梳理返回敏感数据的 API 端点"] --> B["2. 观测默认响应中的 ACAO / ACAC / Vary 头"]
    B --> C["3. 在 Repeater 对边界 Origin 进行合规核查"]
    C --> D["4. 核对预检 OPTIONS 策略与子域安全水位"]
    D --> E["5. 收敛至静态 HTTPS 精确白名单并回归验证"]
```

具体核查步骤：

1. **定位敏感响应端点**：在 **Burp Proxy → HTTP History** 或 **Chrome DevTools → Network** 中筛选返回用户隐私、账号详情、业务令牌或内部配置数据的接口。
2. **检查现有响应头**：重点观察响应中是否已经出现 `Access-Control-Allow-Origin` 与 `Access-Control-Allow-Credentials: true`，同时检查是否漏掉了 `Vary: Origin`。
3. **在 Burp Repeater 中做对照合规检查**（仅限授权靶场或自有测试系统）：
   - 发送一个无关的第三方 `Origin`（如 `https://audit-check.invalid`），核查服务端是否错误反射该值并返回 `ACAC: true`；
   - 发送前缀/后缀拼接变体与未转义点号变体，验证后端是否存在脆弱字符串/正则解析问题；
   - 发送 `Origin: null` 与 `http://` 明文同域名源，确认两者均被严格拒绝（不下发对应的 `ACAO`）；
   - 检查是否存在对所有子域无差别放行的配置，并评估相关子域的托管状态与前端脚本安全水位。
4. **结合 Burp Scanner 自动化辅助**：在具备授权的测试环境中，Burp Suite 的被动与主动配置审计规则能够自动发现响应头中可疑的 `Origin` 反射、`null` 白名单与缺失 `Vary` 等配置隐患。

> [!TIP]
> **逆向与 API 测绘视角衔接**：分析前后端分离站点时，在 Chrome DevTools 的 **Network** 面板过滤 `OPTIONS`（或查看请求成对出现的预检报文），往往能收获意想不到的架构情报——响应中的 `Access-Control-Allow-Headers` 会直接暴露出服务端接口接收的全部自定义安全/签名请求头（例如 `X-App-Sign`、`X-Timestamp`、`X-Device-Id`），而 `Access-Control-Allow-Methods` 会列明该端点支持的全部 HTTP 动词，为后续在 **Sources** 面板定位前端请求签名生成函数提供极佳的关键词线索！

---

## 课后动手小练习

### 练习 1：CORS 正则配置代码审计

某后端工程师编写了一段用于放行本公司主域及所有子域的 CORS 校验代码：

```python
import re

def is_allowed_origin(origin: str) -> bool:
    # 意图：允许 https://corp.example 及其子域
    return bool(re.search(r"https://(.*\.)?corp.example", origin))
```

请找出这段代码中的至少 **3 处** 逻辑缺陷，并给出无需正则表达式的安全重写方案。

<details><summary>点击查看参考答案与解析</summary>

1. **缺陷一：未转义点号 `.`**：正则里的 `corp.example` 中的 `.` 属于通配符，可匹配任意单个字符（如 `corp-example` 或 `corpxexample`）。
2. **缺陷二：缺少首尾锚点且使用了 `re.search`**：既未以 `^` 开头也未以 `$` 结尾，导致像 `https://corp.example.untrusted.invalid` 或 `http://other.invalid/?next=https://corp.example` 这类包含子串的外部 URL 都能匹配通过。
3. **缺陷三：过度信任所有子域（`(.*\.)?`）**：一方面 `.*` 范围过大（甚至可跨斜杠/认证符 `@` 匹配），另一方面泛信任全部子域会扩大信任面，一旦存在老旧边缘子域就会形成短板。
4. **安全重写方案**：放弃正则，使用标准 `urllib.parse.urlparse` 规范化提取 `scheme`、`hostname`、`port`（并拒绝包含路径、查询串、用户名的畸形输入），再与精确静态 `frozenset` 白名单比对：

```python
from urllib.parse import urlparse

ALLOWED_ORIGINS = frozenset({
    "https://corp.example",
    "https://app.corp.example",
    "https://admin.corp.example",
})

def is_allowed_origin_safe(origin: str) -> bool:
    try:
        parsed = urlparse(origin)
        port = parsed.port
    except ValueError:
        return False
    if parsed.scheme != "https" or not parsed.hostname:
        return False
    if (
        parsed.username
        or parsed.password
        or parsed.path
        or parsed.params
        or parsed.query
        or parsed.fragment
    ):
        return False
    host = parsed.hostname.lower()
    normalized = (
        f"https://{host}:{port}"
        if (port is not None and port != 443)
        else f"https://{host}"
    )
    return normalized in ALLOWED_ORIGINS
```

</details>

---

### 练习 2：理解浏览器的预检与凭证组合规则

假设前端页面位于 `https://web.example.com`，调用 `https://api.example.com/v1/orders`（方法为 `GET`，前端设置了 `credentials: "include"`，不带任何自定义请求头）。请回答：
1. 浏览器发出该请求前，是否一定会先发送一次 `OPTIONS` 预检请求？为什么？
2. 如果服务端返回 `Access-Control-Allow-Origin: *` 和 `Access-Control-Allow-Credentials: true`，浏览器前端 JS 能否成功拿到 JSON 响应？原因是什么？
3. 如果前端在请求头里新增了一个 `X-Client-Version: 2.1`，网络抓包中会出现什么变化？

<details><summary>点击查看参考答案与解析</summary>

1. **不会触发预检请求**：`GET` 方法且不携带非安全列表自定义头时，属于 Fetch 规范定义的**简单请求**。即使设置了 `credentials: "include"`，也不会单独把简单请求升级为预检请求；浏览器会直接发送 `GET` 请求，并在响应返回后再严格校验 `ACAO` 与 `ACAC` 响应头。
2. **不能成功拿到响应**：CORS 规范明文禁止 `Access-Control-Allow-Origin: *` 与 `Access-Control-Allow-Credentials: true` 同时使用。浏览器会拦截该响应并在控制台抛出 CORS 策略错误；服务端必须返回精确的单一源 `Access-Control-Allow-Origin: https://web.example.com`（外加 `Vary: Origin`）。
3. **会触发前置 `OPTIONS` 预检请求**：`X-Client-Version` 不属于 CORS 安全列表请求头，因此请求升级为非简单请求。在 DevTools Network 面板中你会看到成对请求：先是一个带 `Access-Control-Request-Headers: x-client-version` 的 `OPTIONS` 请求，服务端返回允许该头的响应后，浏览器才会发出真正的 `GET` 请求。

</details>

---

### 练习 3：扩展本地 CORS 中间件支持受控预检响应

基于第四节的 `cors_policy_demo.py`，尝试编写一个 `cors_preflight_headers(origin, request_method, request_headers)` 函数，在满足以下全部条件时返回合规的预检响应头，否则仅返回不含 `Access-Control-*` 授权头的 `Vary` 响应头（建议包含 `Origin`、`Access-Control-Request-Method`、`Access-Control-Request-Headers`）：
- `origin` 必须通过 `normalize_origin` 并命中 `STRICT_TRUSTED_ORIGINS`；
- 请求方法必须位于白名单 `{"GET", "POST", "PUT"}` 中；
- 逗号分隔的请求头（忽略大小写和前后空格）必须全部位于白名单 `{"content-type", "x-csrf-token", "authorization"}` 中；
- 返回 `Access-Control-Max-Age: 600` 以允许浏览器缓存预检结果 10 分钟。

<details><summary>点击查看参考答案与解析</summary>

```python
from typing import Dict, Optional

ALLOWED_METHODS = frozenset({"GET", "POST", "PUT"})
ALLOWED_HEADERS = frozenset({"content-type", "x-csrf-token", "authorization"})


def cors_preflight_headers(
    origin: Optional[str],
    request_method: Optional[str],
    request_headers: Optional[str] = None,
) -> Dict[str, str]:
    headers: Dict[str, str] = {
        "Vary": "Origin, Access-Control-Request-Method, Access-Control-Request-Headers"
    }
    if not origin or not request_method:
        return headers

    normalized = normalize_origin(origin)
    if not normalized or normalized not in STRICT_TRUSTED_ORIGINS:
        return headers

    method_upper = request_method.strip().upper()
    if method_upper not in ALLOWED_METHODS:
        return headers

    requested_list = []
    if request_headers:
        requested_list = [
            h.strip().lower() for h in request_headers.split(",") if h.strip()
        ]
        if any(h not in ALLOWED_HEADERS for h in requested_list):
            return headers

    headers.update({
        "Access-Control-Allow-Origin": normalized,
        "Access-Control-Allow-Credentials": "true",
        "Access-Control-Allow-Methods": ", ".join(sorted(ALLOWED_METHODS)),
        "Access-Control-Allow-Headers": ", ".join(sorted(ALLOWED_HEADERS)),
        "Access-Control-Max-Age": "600",
    })
    return headers
```

**工程细节亮点**：注意到预检响应中的 `Vary` 头不仅包含 `Origin`，还包含 `Access-Control-Request-Method` 与 `Access-Control-Request-Headers`，确保代理服务器在缓存 `OPTIONS` 预检响应时能精确区分不同的探测组合。

</details>

<!-- NEXT_STEP_NAV_START -->
---

> ⬅️ 上一课：[基于 DOM 的客户端漏洞、污点流分析与防御](./14-dom-based.md) ｜ 📖 [本课目录](./README.md) ｜ ➡️ 下一课：[JSON Web Token 机制、签名校验缺陷与安全加固（JWT attacks）](./24-jwt.md)
