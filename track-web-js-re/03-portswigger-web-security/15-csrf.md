# 跨站请求伪造原理与纵深防御（Cross-site request forgery (CSRF)）

> 📍 **当前位置**：[首页](../../README.md) › [🧭 通关向导](../../LEARNING-PATH.md) › [补充支线](../README.md) › [W.5 PortSwigger Web 安全实验室（32 专题）](./README.md) › 第 18 / 32 课

> | 项目 | 内容 |
> | :--- | :--- |
> | **所属阶段** | [补充支线：Web / JavaScript 逆向方向](../README.md) |
> | **所属课程** | [W.3 PortSwigger Web Security Academy（全 32 个官网专题）](./README.md)（第 15 / 32 课） |
> | **原课程直达** | [Cross-site request forgery (CSRF) — PortSwigger Web Security Academy](https://portswigger.net/web-security/csrf) |
> | **时长 / 章节范围** | PortSwigger 官网专题（涵盖 CSRF 定义与业务危害、三大成立条件、同源/同站机制、CSRF Token 设计与常见实现缺陷、SameSite Cookie、Origin/Referer 与 Fetch Metadata 纵深防御及 Burp 审计流程） |
> | **前置知识** | 完成 [14 DOM-based vulnerabilities](./14-dom-based.md)，理解 HTTP Cookie 会话机制、常见表单提交格式（`application/x-www-form-urlencoded` / `application/json`）及浏览器抓包基础 |
> | **资料溯源与严谨度标注** | 基于 PortSwigger Web Security Academy 官网 CSRF 专题正文与大纲编写；文内所有防御中间件校验代码与输出均在本地 Python 环境实测复现，采用防御与审计视角讲解，严禁对未授权目标执行任何测试 |

---

## 本节学习目标

学完本课，你将能够：

1. 准确阐释 **跨站请求伪造（CSRF）** 的底层成因——理解浏览器“自动附带目标域 Cookie”的**环境权威（Ambient Authority）**机制，以及为何同源策略（SOP）默认拦不住跨站写请求。
2. 熟练运用 PortSwigger 提出的**三大必要条件**（有意义的状态变更操作、纯 Cookie 会话识别、请求参数完全可预测）快速判定某个 HTTP 接口是否存在 CSRF 风险。
3. 掌握 **CSRF Token（同步器令牌模式）** 的密码学设计与绑定原则，并能识别五类高频工程实现缺陷（方法降级、参数省略跳过、跨会话混用、未绑定会话、非恒定时间比对）。
4. 透彻区分 **同源（Same-Origin）** 与 **同站（Same-Site）** 的判定边界，掌握 `SameSite` Cookie（`Strict` / `Lax` / `None`）、`Origin`/`Referer` 校验与现代浏览器 **Fetch Metadata（`Sec-Fetch-Site`）** 协同构建纵深防御的方法。
5. 能够结合 **Chrome DevTools** 与 **Burp Suite** 对授权靶场或自有系统的状态变更接口开展非破坏性 CSRF 安全审计，并能在前端 JS 逆向中迅速定位防伪造令牌的读取与注入链路。

---

## 核心英文术语对照表

| 英文术语 | 中文含义 | 本课核心理解 |
| :--- | :--- | :--- |
| **Cross-site Request Forgery (CSRF)** | 跨站请求伪造 | 诱导已认证用户的浏览器在不知情的情况下，向目标站点发起非本意的状态变更请求的 Web 漏洞 |
| **Same-Origin Policy (SOP)** | 同源策略 | 浏览器核心安全边界，限制不同源脚本读取彼此响应数据，但默认不完全阻止跨源发起简单请求 |
| **Ambient Authority** | 环境权威（隐式凭证） | 浏览器在发往某域的 HTTP 请求中自动携带该域 Cookie 的机制，这是 CSRF 得以成立的底层前提 |
| **State-Changing Action** | 状态变更操作 | 会修改账户数据、权限、资产或系统配置的动作（如改邮箱、改密码、转账、增删管理员） |
| **Synchronizer Token Pattern** | 同步器令牌模式 | 服务端生成高熵随机数并绑定用户会话，表单或前端请求提交时回传校验的主流 CSRF 防御方案 |
| **CSPRNG** | 密码学安全伪随机数生成器 | 如 Python `secrets` 或 Web Crypto API，用于生成不可预测的 CSRF Token，杜绝顺序或弱随机猜测 |
| **Constant-Time Comparison** | 恒定时间比对 | 如 `hmac.compare_digest`，避免普通字符串逐字节提前返回带来的时序侧信道泄露 |
| **Same-Site vs Same-Origin** | 同站与同源 | 同源要求 `Scheme + Host + Port` 全一致；同站按 `Scheme + eTLD+1`（可注册主域）判定，范围更宽 |
| **`SameSite` Cookie Attribute** | Cookie 同站属性 | 控制跨站请求是否自动携带 Cookie 的浏览器指令，取值为 `Strict`、`Lax` 或 `None`（需搭配 `Secure`） |
| **Fetch Metadata (`Sec-Fetch-Site`)** | 获取元数据请求头 | 现代浏览器自动附加且前端脚本无法伪造的请求头，直接告知服务端当前请求是 `same-origin`、`same-site` 还是 `cross-site` |
| **Double Submit Cookie** | 双重提交 Cookie | 将随机 Token 同时置于 Cookie 与请求参数/自定义头中并在服务端比对一致性的无状态辅助防御模式 |
| **Public Suffix List (PSL)** | 公共后缀列表 | 浏览器用来界定有效顶级域（eTLD，如 `.com`、`.co.uk`、`github.io`）以准确划分站点的社区维护清单 |

---

## 一、什么是 CSRF：跨站自动携带凭证的“身份借用”

PortSwigger 官网将 **Cross-site request forgery (CSRF)** 定义为：一种允许攻击者诱导用户执行**非本意操作**的 Web 安全漏洞，它在效果上**部分绕过了同源策略（Same-Origin Policy, SOP）**对不同网站相互干扰的隔离目标。

很多初学者容易产生一个核心困惑：“浏览器不是有同源策略（SOP）吗？为什么第三方页面还能让用户的浏览器去请求另一个已登录网站？”

答案藏在 SOP 的历史设计取舍中：**SOP 严格阻止跨源“读取（Read）”响应内容，但为了兼容互联网的超链接、图片外链和跨站表单提交，浏览器默认允许跨源“写入/发送（Write）”部分简单 HTTP 请求**；更关键的是，浏览器在向目标域名发出请求时，会根据域名和路径规则**自动附带本地存储的会话 Cookie**（安全学界称之为**环境权威 / Ambient Authority**）。

```mermaid
sequenceDiagram
    participant U as "用户浏览器（已登录目标站）"
    participant T as "目标 Web 应用（vulnerable-website.com）"
    participant E as "外部第三方页面（third-party.example）"

    U->>T: "1. 正常登录认证"
    T-->>U: "2. 下发 Set-Cookie: session=yvthwsz..."
    Note over U: "浏览器将 session Cookie 持久化保存在目标域下"
    U->>E: "3. 用户在同一浏览器会话中访问外部页面"
    E-->>U: "4. 页面逻辑触发指向目标站点的跨站请求"
    U->>T: "5. 浏览器向目标站发请求（若无防护则自动附带 session Cookie）"
    T-->>U: "6. 目标站仅凭有效 Cookie 误判为用户本人意愿，执行状态变更"
```

### CSRF 的典型业务危害

根据 PortSwigger 官网总结，CSRF 的破坏半径完全取决于**被诱导执行的操作权限**以及**受害账号的角色级别**：

- **普通用户层面**：诱导修改账户绑定邮箱（随后可能触发密码重置流程导致账号完全接管）、修改登录密码、发起未授权资金转账、修改收货地址或对外发布内容。
- **高权限管理员层面**：如果受害者持有后台管理员或运维权限，一次成功的跨站状态变更请求可能直接创建新管理员账号、篡改权限策略或修改全局配置，导致**整个应用的数据与功能控制权失守**。

---

## 二、CSRF 成立的三大必要条件与请求特征分析

PortSwigger 给出了判断一个功能点是否暴露于 CSRF 风险的黄金“三要素”。**三条必须同时成立，缺一不可**——这也正好逆向指明了我们设计防御时的三个发力点：

1. **存在有意义的状态变更操作（A relevant action）**
   应用中存在值得被诱导触发的敏感动作，如修改个人绑定信息、变更权限配置或执行交易。纯只读查询接口一般不属于 CSRF 的核心风险（跨站读取数据属于下一课 [CORS](./16-cors.md) 或 XSS 讨论的范畴）。
2. **仅依赖 Cookie 的会话处理机制（Cookie-based session handling）**
   应用在校验“是谁发起了这个请求”时，完全依赖浏览器自动发送的会话 Cookie，而没有在请求体或自定义请求头中引入其他显式身份校验机制（例如前端主动通过 JS 读取并附加到请求头的 `Authorization: Bearer <token>` 不会被浏览器自动跨站附带）。
3. **请求参数完全可预测（No unpredictable request parameters）**
   触发该动作的 HTTP 请求中不包含任何外部不可知、不可猜测的秘密参数。例如，如果“修改密码”接口强制要求用户再次输入**当前旧密码**，由于外部第三方无法获知旧密码，该动作天然就不满足第三个条件。

### 剖析官网经典脆弱报文

对照 PortSwigger 官网给出的示例，假设某网站修改绑定邮箱的请求报文如下：

```http
POST /email/change HTTP/1.1
Host: vulnerable-website.com
Content-Type: application/x-www-form-urlencoded
Content-Length: 30
Cookie: session=yvthwsztyeQkAPzeQ5gHgTvlyxHfsAfE

email=wiener@normal-user.com
```

逐行审视这份报文，可以清晰看到它为何完全命中三大条件：

- **业务语义**：`POST /email/change` 属于高价值的账号状态变更操作；
- **凭证形态**：仅通过 `Cookie: session=...` 识别身份，浏览器跨站发起表单请求时可能自动附带；
- **请求体格式与参数**：使用标准表单编码 `application/x-www-form-urlencoded`（属于 HTML 表单原生支持发送的类型，无需触发 CORS 预检），且唯一的业务参数 `email` 完全由外部可控，不存在任何不可预测的防伪造令牌。

### 跨站触发机理、投递载体与 `SameSite=Lax` 的对应关系

为了看清浏览器在跨站请求中的行为差异（以及后文 `SameSite=Lax` 为何能拦住一部分、却放行另一部分请求），可以从防御验证视角对比三类典型跨站触发模型：

1. **跨站 `POST` 自动提交表单（表单写操作）**：
   对于上述 `POST /email/change` 接口，外部页面无需使用 `fetch`（也就不会触发 JSON 预检），只需构造一个标准 HTML `<form>` 并在页面加载后自动提交，即可令受害者浏览器发出结构完全一致的 `application/x-www-form-urlencoded` 请求：

   ```html
   <!-- 跨站 POST 表单触发机理教学模型（仅限本地 127.0.0.1 授权靶场演示） -->
   <form action="http://127.0.0.1:8001/email/change" method="POST">
     <input type="hidden" name="email" value="demo-verify@example.local">
   </form>
   <script>
     // 文档加载后自动提交表单，属于浏览器原生支持的简单请求（不触发 CORS 预检）
     document.forms[0].submit();
   </script>
   ```

2. **跨站 `GET` 触发的两种浏览器上下文（子资源加载 vs 顶层导航）**：
   如果目标应用错误地允许通过 `GET /email/change?email=demo-verify@example.local` 执行状态变更，浏览器存在两种截然不同的跨站触发路径：
   - **子资源请求（Subresource Request）**：例如在外部网页或允许外链图片的论坛帖子中嵌入 `<img src="http://127.0.0.1:8001/email/change?email=demo-verify@example.local">`，浏览器在后台静默加载该资源（`Sec-Fetch-Dest: image`、`Sec-Fetch-Mode: no-cors`），不属于页面主文档跳转；
   - **顶层导航请求（Top-level Navigation）**：例如诱导用户点击外部超链接 `<a href="http://127.0.0.1:8001/email/change?email=...">查看详情</a>` 或由页面脚本触发 `window.location = "..."`，浏览器主地址栏发生切换（`Sec-Fetch-Mode: navigate`、`Sec-Fetch-Dest: document`）。

3. **分发投递路径与 `SameSite=Lax` 防护边界的精确对应**：
   在真实场景中，跨站触发页通常经由外部链接、第三方站点页面，或借助站内允许嵌入外链标签（如 `<img>`）的交互区送达受害者浏览器。上述三种浏览器行为与第四节 **`SameSite=Lax`** 的 Cookie 发送规则一一对应：
   - **`SameSite=Lax` 会阻断携带 Cookie**：跨站自动提交 `<form method="POST">` 以及跨站 `<img>` 子资源 `GET` 请求；
   - **`SameSite=Lax` 仍允许携带 Cookie**：跨站**顶层 `GET` 导航**（如外链点击或 `window.location` 跳转）！这正是为何即便浏览器默认启用了 `SameSite=Lax`，工程上依然严禁使用 `GET` 执行状态变更、且必须配合 CSRF Token 纵深防御的根本原因。

> [!TIP]
> **逆向与抓包视角衔接**：在 Chrome DevTools 的 **Network** 面板或 **Burp Proxy** 中分析一个 Web 应用时，第一眼就能快速做 CSRF 风险初筛：勾选 `Fetch/XHR` 或 `Doc`，过滤出所有 `POST` / `PUT` / `DELETE` 状态变更请求，立即观察三处位置：
> 1. **认证方式**：凭证在 `Cookie` 里，还是在 `Authorization` 自定义头里？
> 2. **防伪字段**：请求头中是否有 `X-CSRF-Token` / `X-XSRF-Token`，或表单体中是否有高熵 `csrf` 字段？
> 3. **Content-Type**：是否为 `application/json`？注意即使前端发的是 JSON，后端审计时仍要验证服务端是否严格校验 `Content-Type`（绝不能宽松放行 `text/plain` 或 `application/x-www-form-urlencoded`）。

---

## 三、核心防御体系（一）：CSRF Token 设计与常见实现缺陷

在所有防御机制中，**同步器令牌模式（Synchronizer Token Pattern，即 CSRF Token）** 是最经典、兼容性最广、安全边界最明确的核心手段。

### 3.1 同步器令牌模式的工作原理

其核心思想非常朴素：**主动破坏 CSRF 的第三个条件（引入外部不可知、不可预测的秘密参数）**。由于同源策略（SOP）严格阻止外部页面读取目标站点的响应内容，只要服务端为当前用户会话生成一个密码学高熵随机令牌并嵌入同源页面，外部页面就无法窃取这个值，从而无法拼出合法请求。

```text
+------------------+                                   +-------------------------+
|  用户浏览器       |                                   |  受保护服务端            |
+--------+---------+                                   +------------+------------+
         |  1. GET /account (携带 session Cookie)                   |
         |--------------------------------------------------------->|
         |                                                          | 2. CSPRNG 生成 256-bit
         |                                                          |    csrf_token，并与当前
         |  3. 返回页面（隐藏表单域或 <meta> 嵌入 csrf_token）        |    session_id 绑定存储
         |<---------------------------------------------------------|
         |                                                          |
         |  4. POST /email/change                                   |
         |     Cookie: session=...                                  |
         |     Body/Header: csrf_token=<高熵随机值>                  |
         |--------------------------------------------------------->|
         |                                                          | 5. 使用恒定时间算法比对
         |                                                          |    提交值 == 会话绑定值
         |  6. 匹配则执行变更；缺失/不匹配一律返回 HTTP 403            |
         |<---------------------------------------------------------|
```

一个生产级 CSRF Token 必须同时满足四项工程标准：

1. **密码学不可预测**：必须通过 CSPRNG（如 Python `secrets.token_hex(32)`、Node.js `crypto.randomBytes(32)`）生成至少 128–256 bit 的随机熵值，严禁使用时间戳、自增 ID 或可推断哈希。
2. **与用户会话强绑定**：Token 必须存储在服务端 Session（或使用服务端密钥与 `session_id` 做 HMAC 绑定），确保用户 A 的 Token 绝不能通过用户 B 的会话校验。
3. **恒定时间校验**：比对提交令牌与预期令牌时使用 `hmac.compare_digest` / `crypto.timingSafeEqual`，防止理论上的时序侧信道泄露。
4. **安全传递位置**：严禁将 CSRF Token 拼接在 URL 查询字符串（`?csrf=...`）中，以免通过浏览器历史记录、服务端访问日志或第三方外链的 `Referer` 头意外泄露；应放在 POST 表单隐藏域或自定义 HTTP 请求头（如 `X-CSRF-Token`）中。

### 3.2 现代前端 SPA 中的 CSRF Token 传递（附 JS 逆向识别参考）

在前后端分离或现代框架（如 Django、Rails、Spring Security、Laravel）中，常见做法是将服务端渲染的令牌放入 HTML `<meta>` 标签，前端统一通过请求封装读取并注入自定义头：

```javascript
// 前端安全封装示例：统一从同源页面 <meta> 读取 CSRF Token 并注入自定义请求头
// 对应 HTML 头部：<meta name="csrf-token" content="9f86d081884c7d659a2feaa0c55ad015...">

/**
 * 读取当前同源文档中由服务端下发的防伪造令牌
 * @returns {string} CSRF Token 字符串
 */
function getCsrfTokenFromMeta() {
  const metaEl = document.querySelector('meta[name="csrf-token"]');
  if (!metaEl) {
    throw new Error("页面缺少 csrf-token 元数据标签，已阻止敏感请求发送");
  }
  return metaEl.getAttribute("content") || "";
}

/**
 * 发起受 CSRF 保护的状态变更请求
 * @param {string} url 同源接口路径
 * @param {object} payload 业务 JSON 数据
 */
async function postWithCsrf(url, payload) {
  const csrfToken = getCsrfTokenFromMeta();
  const response = await fetch(url, {
    method: "POST",
    // 同源下显式携带当前站点凭证 Cookie
    credentials: "same-origin",
    headers: {
      "Content-Type": "application/json",
      // 自定义请求头既携带防伪令牌，又受浏览器同源安全约束保护
      "X-CSRF-Token": csrfToken,
    },
    body: JSON.stringify(payload),
  });

  if (!response.ok) {
    throw new Error(`请求被服务端拒绝，HTTP 状态码：${response.status}`);
  }
  return response.json();
}
```

> [!TIP]
> **JS 逆向视角衔接**：当你对一款 Web 应用做接口分析或前端调试时，如果遇到某接口请求头中出现 `X-CSRF-Token`、`X-XSRF-Token` 或 `_csrf` 参数，只需在 **Chrome DevTools → Sources** 全局搜索该头名称（`Ctrl+Shift+F`），通常很快就能定位到 Axios 拦截器（`axios.interceptors.request.use`）或 `fetch` 包装层，并顺藤摸瓜看清该 Token 来自 `<meta>` 标签、初始化接口响应，还是前端可读 Cookie（Cookie-to-Header 模式）。

### 3.3 审计高频发现：CSRF Token 的五类错误实现

PortSwigger 专题着重指出：**“有 CSRF Token”并不等于“免疫 CSRF”**。安全代码审计中最常见的五类逻辑缺陷如下表所示：

| 常见实现缺陷 | 背后的代码逻辑错误 | 安全修复要点 |
| :--- | :--- | :--- |
| **校验依赖请求方法** | 中间件只拦截 `POST` 请求做 Token 校验，却允许同一路由接受 `GET` 参数执行相同业务逻辑 | 所有状态变更接口**强制拒绝 `GET` / `HEAD`**，并确保中间件覆盖全部写方法（`POST`/`PUT`/`PATCH`/`DELETE`） |
| **仅当参数存在时校验** | 代码写成 `if "csrf" in form: validate(form["csrf"])`，一旦请求省略该字段便直接跳过校验 | 采用**默认拒绝（Fail-Closed）**策略：参数缺失或为空一律立即返回 `403 Forbidden` |
| **Token 未与会话绑定** | 后端仅维护一个全局有效 Token 池，只检查提交值是否存在于池中，未核对是否归属当前 `session_id` | Token 必须作为当前 Session 对象属性存储，或用 `HMAC(secret, session_id + nonce)` 强绑定会话 |
| **Double Submit Cookie 缺乏保护** | 仅校验请求体参数与非会话 Cookie（如 `csrf_cookie`）相等，但未对 Cookie 做签名或允许子域/HTTP 写入覆盖 | 优先使用服务端会话绑定令牌；若必须无状态实现，须采用**服务端密钥签名**且绑定会话标识的 Signed Double Submit Cookie |
| **依赖单一静态值或弱随机** | Token 全生命周期永不轮换、跨登录复用或由可预测字段（如 `MD5(user_id)`）生成 | 每次登录认证重新生成会话与 Token，严格采用 CSPRNG 高熵随机源 |

---

## 四、核心防御体系（二）：SameSite Cookie、来源头与 Fetch Metadata

除了 CSRF Token，现代浏览器与 Web 标准还提供了三道极有价值的协议级防线。将它们组合使用，才能构成真正的**纵深防御（Defense in Depth）**。

### 4.1 彻底分清：同源（Same-Origin）vs 同站（Same-Site）

理解 `SameSite` Cookie 的前提，是绝不混淆“同源”与“同站”。两者判定维度完全不同：

- **同源（Same-Origin）**：要求 **协议（Scheme）+ 完整主机名（Host）+ 端口（Port）** 三者完全一致。
- **同站（Same-Site）**：仅要求 **协议（Scheme）+ 可注册顶级域（eTLD+1，借助 Public Suffix List 判定）** 一致，忽略子域名和端口差异。

对比以下 URL 与基准站点 `https://shop.example.com:443` 的关系：

| 对比 URL | 是否同源（Same-Origin）？ | 是否同站（Same-Site）？ | 判定原因解析 |
| :--- | :---: | :---: | :--- |
| `https://shop.example.com/cart` | 是 | 是 | 协议、完整主机名、端口完全一致 |
| `https://blog.example.com/post` | **否** | **是** | 主机名不同（跨源），但同属 `https` + `example.com`（同站） |
| `https://shop.example.com:8443` | **否** | **是** | 端口不同（跨源），但协议与 eTLD+1 相同（同站） |
| `http://shop.example.com/` | **否** | **否** | 协议不同（现代规范采用 Schemeful Same-Site，明文 HTTP 与 HTTPS 属跨站） |
| `https://user-a.github.io` 与 `https://user-b.github.io` | **否** | **否** | `github.io` 已列入公共后缀列表（PSL），故各自独立计为不同站点 |

### 4.2 `SameSite` Cookie 的三种策略

服务端可在 `Set-Cookie` 响应头中显式声明 `SameSite` 属性，控制跨站请求是否自动附带 Cookie：

```http
Set-Cookie: session=yvthwsztyeQkAPzeQ5gHgTvlyxHfsAfE; Path=/; Secure; HttpOnly; SameSite=Lax
```

| `SameSite` 取值 | 跨站自动携带规则 | 适用场景与安全边界说明 |
| :--- | :--- | :--- |
| **`Strict`** | **完全禁止**任何跨站请求携带该 Cookie（哪怕用户从外部网站点击普通超链接跳转过来也不携带） | 安全性最高，适合网银交易、后台敏感子系统；但从邮件或外链点入时用户体验会表现为“未登录态” |
| **`Lax`** | 阻止绝大多数跨站子资源/表单 `POST` 请求携带 Cookie；**仅在“安全 HTTP 方法（如 `GET`）的顶级导航（Top-level Navigation）”时允许携带** | 兼顾安全与外链跳转体验，也是现代 Chromium 等浏览器的**默认行为**；但若应用错误地把状态变更放在 `GET` 接口，仍会留下敞口 |
| **`None`** | 允许在所有跨站上下文中携带 Cookie，但浏览器强制要求同时具备 **`Secure`** 属性（仅限 HTTPS 传输） | 仅适用于确需跨站嵌入的第三方登录、嵌入式组件等场景，**必须搭配严格 CSRF Token 防护** |

> [!WARNING]
> **四大经典避坑指南**：
> 1. **切勿认为设置 `SameSite=Lax` 就可以删除 CSRF Token**：一方面，`SameSite` 只隔离“跨站”，无法隔离**同站不同子域**（若某个边缘子域 `legacy.example.com` 存在 XSS 或被接管，它发往 `app.example.com` 依然属于 `Same-Site`）；另一方面，Chromium 对未显式指定 `SameSite` 的 Cookie 存在 **120 秒内的跨站顶级 POST 宽限期**（为了兼容旧式 SSO 登录回跳），显式设置 `SameSite=Lax` 并搭配 CSRF Token 才能彻底封堵。
> 2. **切勿把 CORS 当作 CSRF 防护**：CORS 控制的是**能否读取跨源响应**，而简单表单 POST 请求本身不触发 CORS 预检，请求照样会先抵达后端并完成数据库修改，只是浏览器随后不让前端读响应而已。
> 3. **切勿误以为 `HttpOnly` 能防 CSRF**：`HttpOnly` 阻止的是前端 JavaScript 通过 `document.cookie` 读取 Cookie（主要缓解 XSS 窃取会话），它完全不影响浏览器在发起 HTTP 请求时自动附带 Cookie。
> 4. **切勿让 `GET` 请求产生副作用**：严格遵守 HTTP 语义规范——`GET`、`HEAD`、`OPTIONS` 必须保持安全（Safe）与幂等，绝不通过 `GET` 执行删除、改密或审批操作。

### 4.3 来源头校验（`Origin` / `Referer`）与 Fetch Metadata

除了令牌与 Cookie 属性，服务端还可以在网关或中间件层引入浏览器提供的来源元数据校验：

1. **`Origin` 与 `Referer` 校验**：
   - 现代浏览器对 `POST` 等跨站请求会自动附加 `Origin` 头（只包含 `scheme://host[:port]`，简洁明确）；当 `Origin` 缺失时可回退检查 `Referer`。
   - **关键陷阱**：校验 `Origin` / `Referer` 时**绝不能用简单的 `startswith` 或 `in` 子串匹配**（例如判断 `"trusted.example" in referer` 会被包含该子串的第三方路径或域名绕过），必须使用标准 URL 解析库提取并精确比对 `(scheme, hostname, port)` 三元组。
   - **缺失头处理**：由于部分页面设置 `Referrer-Policy: no-referrer` 或企业代理可能剥离 `Referer`，如果服务端策略写成“没有 `Referer` 就放行”，防御就形同虚设；因此来源头校验最适合作为 CSRF Token 之外的**辅助纵深防线**。
2. **Fetch Metadata 请求头（现代防御推荐）**：
   - 现代主流浏览器（Chrome、Firefox、Safari、Edge）会自动为请求注入 `Sec-Fetch-Site`、`Sec-Fetch-Mode`、`Sec-Fetch-Dest` 等请求头。由于 HTTP 规范禁止前端 JavaScript 篡改以 `Sec-` 为前缀的请求头，这些值具有极高可信度。
   - 服务端可实施简洁的防御策略：对于所有状态变更接口（非安全方法），若请求携带 `Sec-Fetch-Site` 且其值不是 `same-origin`（或明确白名单内的 `same-site`），直接拒绝并返回 `403 Forbidden`。

---

## 五、本地动手实操：用 Python 构建 CSRF 纵深防御校验实验

为了直观对比“纯 Cookie 认证接口”与“多层纵深防御接口”在收到不同类型请求时的行为差异，我们在本地运行一段完全自包含、无外部依赖的 Python 3 教学脚本，模拟后端会话存储与五层 CSRF 校验逻辑。

将下面代码保存为 `csrf_defense_demo.py` 并在本地终端执行：

```python
import hmac
import secrets
from typing import Dict, Optional, Tuple


class SessionStore:
    """简化的内存会话存储，模拟后端将 CSRF Token 与会话绑定"""

    def __init__(self) -> None:
        # 结构: {session_id: {"user": str, "email": str, "csrf_token": str}}
        self._sessions: Dict[str, Dict[str, str]] = {}

    def create_session(self, user: str, email: str) -> Tuple[str, str]:
        # 使用密码学安全伪随机数生成器 (CSPRNG) 生成高熵会话 ID 与 CSRF Token
        session_id = secrets.token_urlsafe(24)
        csrf_token = secrets.token_hex(32)  # 256-bit 不可预测随机令牌
        self._sessions[session_id] = {
            "user": user,
            "email": email,
            "csrf_token": csrf_token,
        }
        return session_id, csrf_token

    def get(self, session_id: str) -> Optional[Dict[str, str]]:
        return self._sessions.get(session_id)


ALLOWED_ORIGINS = frozenset({"https://app.example.local"})


def change_email_vulnerable(
    store: SessionStore,
    cookie_session_id: Optional[str],
    new_email: str,
) -> Tuple[int, str]:
    """反面教学示例：仅依赖 Cookie 认证、无不可预测令牌的状态变更接口"""
    if not cookie_session_id:
        return 401, "未登录：缺少会话 Cookie"
    session = store.get(cookie_session_id)
    if not session:
        return 401, "无效会话"
    # 隐患：只要浏览器自动附带了有效 Cookie，请求即被执行
    session["email"] = new_email
    return 200, f"邮箱已更新为 {new_email}（未校验请求来源与令牌）"


def change_email_protected(
    store: SessionStore,
    method: str,
    cookie_session_id: Optional[str],
    origin_header: Optional[str],
    sec_fetch_site: Optional[str],
    submitted_csrf_token: Optional[str],
    new_email: str,
) -> Tuple[int, str]:
    """加固版本：纵深防御（HTTP 方法约束 + Fetch Metadata/Origin 校验 + 会话绑定 CSRF Token）"""
    # 第 1 层：状态变更必须使用非安全方法（拒绝 GET 降级）
    if method.upper() != "POST":
        return 405, "拦截：状态变更接口仅允许 POST 方法"

    # 第 2 层：优先校验现代浏览器的 Fetch Metadata（Sec-Fetch-Site）
    if sec_fetch_site and sec_fetch_site not in ("same-origin", "same-site"):
        return 403, f"拦截：拒绝跨站请求（Sec-Fetch-Site={sec_fetch_site}）"

    # 第 3 层：严格精确比对 Origin 请求头白名单
    if origin_header not in ALLOWED_ORIGINS:
        return 403, f"拦截：Origin 未命中白名单（Origin={origin_header}）"

    # 第 4 层：校验会话有效性
    if not cookie_session_id:
        return 401, "未登录：缺少会话 Cookie"
    session = store.get(cookie_session_id)
    if not session:
        return 401, "无效会话"

    # 第 5 层：使用恒定时间比对校验与当前会话绑定的 CSRF Token（防缺失绕过与时序侧信道）
    expected_token = session["csrf_token"]
    if not submitted_csrf_token or not hmac.compare_digest(
        expected_token, submitted_csrf_token
    ):
        return 403, "拦截：CSRF Token 缺失或与当前会话不匹配"

    session["email"] = new_email
    return 200, f"验证通过：邮箱已安全更新为 {new_email}"


if __name__ == "__main__":
    store = SessionStore()
    alice_sid, alice_token = store.create_session("alice", "alice@example.local")
    bob_sid, bob_token = store.create_session("bob", "bob@example.local")

    print("=== 1. 脆弱接口（仅校验 Cookie）行为演示 ===")
    status, msg = change_email_vulnerable(store, alice_sid, "changed@example.local")
    print(f"[无来源/令牌校验] HTTP {status} -> {msg}")

    # 恢复 Alice 邮箱以便观察加固接口
    store.get(alice_sid)["email"] = "alice@example.local"

    print("\n=== 2. 加固接口（纵深防御）多场景校验演示 ===")
    scenarios = [
        ("场景 A：合法同源表单提交", "POST", alice_sid, "https://app.example.local", "same-origin", alice_token),
        ("场景 B：跨站请求（携带合法 Cookie 但来源跨站）", "POST", alice_sid, "https://third-party.invalid", "cross-site", alice_token),
        ("场景 C：省略 CSRF Token 参数", "POST", alice_sid, "https://app.example.local", "same-origin", None),
        ("场景 D：混用其他用户会话的 CSRF Token", "POST", alice_sid, "https://app.example.local", "same-origin", bob_token),
        ("场景 E：尝试降级为 GET 方法提交", "GET", alice_sid, "https://app.example.local", "same-origin", alice_token),
    ]

    for label, method, sid, origin, fetch_site, token in scenarios:
        code, detail = change_email_protected(
            store, method, sid, origin, fetch_site, token, "alice-new@example.local"
        )
        print(f"[{label}] HTTP {code} -> {detail}")
```

### 运行命令与实测输出

```bash
python3 csrf_defense_demo.py
```

终端输出如下：

```text
=== 1. 脆弱接口（仅校验 Cookie）行为演示 ===
[无来源/令牌校验] HTTP 200 -> 邮箱已更新为 changed@example.local（未校验请求来源与令牌）

=== 2. 加固接口（纵深防御）多场景校验演示 ===
[场景 A：合法同源表单提交] HTTP 200 -> 验证通过：邮箱已安全更新为 alice-new@example.local
[场景 B：跨站请求（携带合法 Cookie 但来源跨站）] HTTP 403 -> 拦截：拒绝跨站请求（Sec-Fetch-Site=cross-site）
[场景 C：省略 CSRF Token 参数] HTTP 403 -> 拦截：CSRF Token 缺失或与当前会话不匹配
[场景 D：混用其他用户会话的 CSRF Token] HTTP 403 -> 拦截：CSRF Token 缺失或与当前会话不匹配
[场景 E：尝试降级为 GET 方法提交] HTTP 405 -> 拦截：状态变更接口仅允许 POST 方法
```

观察输出结果可见：纵深防御体系让每一类常见边界问题（跨站来源、省略参数、跨会话借用 Token、方法降级）都在各自对应的防线被清晰阻断，且彼此互为备份。

---

## 六、使用 Burp Suite 与 Chrome DevTools 开展授权安全审计

在 PortSwigger Web Security Academy 授权靶场或企业内部安全评审中，检测一个 Web 应用的 CSRF 防护是否完备，可以按如下标准流程操作：

```mermaid
flowchart LR
    S1["1. 测绘状态变更端点（Proxy HTTP History）"] --> S2["2. 核查认证机制与 Cookie 属性（DevTools Application）"]
    S2 --> S3["3. Repeater 逐项验证防御边界"]
    S3 --> S4["4. 审查服务端代码与框架中间件配置"]
    S4 --> S5["5. 输出纵深修复建议并回归复测"]
```

具体核查清单如下：

1. **梳理敏感接口**：登录授权测试账号，遍历改邮箱、改密、权限修改、敏感设置更新等流程，在 **Burp Proxy → HTTP History** 中筛选所有引发状态变更的请求。
2. **核查 Cookie 安全属性**：在 Chrome DevTools 的 **Application → Cookies** 或 Burp 响应头的 `Set-Cookie` 字段中，检查会话 Cookie 是否显式声明了 `SameSite=Lax`（或 `Strict`）、`Secure` 与 `HttpOnly`。
3. **验证 CSRF Token 强度与绑定关系（在 Burp Repeater 中对自有测试账号进行对照实验）**：
   - **缺失校验**：将请求中的 CSRF Token 参数彻底删除后重放，确认服务端是否严格返回 `403`（而非静默成功）。
   - **篡改校验**：修改 Token 中任意单个字符，确认校验未流于形式。
   - **方法一致性校验**：尝试将 `POST` 请求转换为 `GET` 请求重放，确认路由层与 CSRF 中间件一致拒绝方法降级。
   - **会话绑定校验**：准备两个自有测试账号 A 与 B，将账号 B 的合法 Token 替换进账号 A 的请求中重放，确认服务端严格校验“Token 与当前会话一一对应”。
   - **来源头严格性校验**：确认服务端是否校验了 `Origin` / `Sec-Fetch-Site`，以及删除 `Referer` 头后是否仍由 CSRF Token 兜底阻断。
4. **使用 Burp `Generate CSRF PoC` 验证跨站防御有效性（授权评估专用）**：在获得明确授权的靶场或自有测试环境中，在 Burp Suite Professional 的 Proxy / Repeater 面板中选中目标状态变更请求，右键选择 **`Engagement tools → Generate CSRF PoC`**，工具会根据原始报文自动生成标准的跨站表单 HTML 验证页面（可在 `Options` 中按需勾选自动提交等选项）。随后点击 **`Test in browser`** 并在内置浏览器（已登录自有测试账号）中访问该验证页，即可端到端检验 `SameSite` Cookie、CSRF Token 与 `Origin`/`Sec-Fetch-Site` 中间件在真实浏览器上下文下是否能够可靠阻断跨站请求。
5. **借助 Burp Scanner 辅助排查**：在具备明确书面授权的企业自研测试环境中，Burp Suite Professional 的主动/被动扫描器会自动标记缺少防伪造令牌或 `SameSite` 属性薄弱的表单提交端点，辅助安全工程师快速收敛审计范围。

> [!TIP]
> **逆向分析实战提醒**：在现代前后端分离应用中，抓包时有时会发现某个 POST 接口既没有表单 `csrf_token` 也没有 `X-CSRF-Token` 头，先别急着下“存在 CSRF 漏洞”的结论——请立刻核对请求头：
> 1. 如果认证凭证是通过 `Authorization: Bearer <JWT>` 传递且后端**完全不读取 Cookie**，则该接口不受浏览器自动附带 Cookie 的环境权威影响；
> 2. 相反，如果前端把 JWT 存进了浏览器会自动附带的 Cookie 里，却以为“用了 JWT 就自带 CSRF 免疫”，那就陷入了经典误区——只要认证依赖 Cookie，就依然需要完整的 CSRF 防护！

---

## 课后动手小练习

### 练习 1：快速识别三要素与架构误区

某内部审批系统的“批准报销单”接口使用 `POST /api/approve`，前端通过 `fetch` 发送 JSON 数据 `{"orderId": 1042}`，身份认证依靠浏览器自动携带的 `Cookie: auth_jwt=...`（后端将 JWT 放入了 `HttpOnly; Secure; SameSite=None` 的 Cookie 中），且后端为了兼容旧客户端，同时接收 `Content-Type: application/json` 与 `Content-Type: text/plain` 并直接对其正文调用 `JSON.parse()`，未设置任何 CSRF Token 与 `Origin` 校验。

请结合本课知识分析：该接口是否存在 CSRF 风险？为什么“使用了 JWT”和“原本前端发 JSON”都没能阻止该风险？应如何系统修复？

<details><summary>点击查看参考答案与解析</summary>

1. **存在严重的 CSRF 风险**：该接口完整命中了 CSRF 成立的三大必要条件：
   - **有意义的状态变更**：批准报销单涉及真实资金审批；
   - **纯 Cookie 会话识别**：虽然令牌格式是 JWT，但它存放在 `SameSite=None` 的 Cookie 中，浏览器跨站请求仍会自动携带（环境权威依然成立，**防 CSRF 取决于凭证传输通道，而不是令牌本身是不是 JWT**）；
   - **请求参数可预测**：`orderId` 是可递增或可推断的数字，且后端接受 `text/plain`（该类型属于浏览器简单表单可直接发送的 `Content-Type`，不会触发 CORS 预检）并直接解析为 JSON，没有任何不可预测的防伪令牌。
2. **系统修复方案**：
   - **根治防线**：为状态变更接口引入与用户会话绑定的高熵 CSRF Token（并通过 `X-CSRF-Token` 自定义头传递，前端仅在同源读取），或在明确不需要 Cookie 自动附带时改由 `Authorization: Bearer` 头传递凭证；
   - **严格 `Content-Type` 校验**：JSON 接口必须严格要求 `Content-Type` 精确为 `application/json`（拒绝 `text/plain` 和表单编码）；
   - **收紧 Cookie 与来源头**：若无必须跨站嵌入的需求，将 Cookie 改为 `SameSite=Lax` 或 `Strict`，并在网关层补充 `Sec-Fetch-Site` 与精确 `Origin` 白名单校验。

</details>

---

### 练习 2：同源与同站判定训练

假设核心业务系统部署在 `https://portal.bank-demo.example`，请逐一判断以下四个页面相对于核心业务系统属于“同源”“同站但跨源”还是“跨站”，并说明当核心系统会话 Cookie 设置为 `SameSite=Lax` 时，从这四个页面发起的 `POST` 请求是否会自动携带该 Cookie：

1. `https://portal.bank-demo.example/settings`
2. `https://help.bank-demo.example/faq`
3. `http://portal.bank-demo.example/promo`
4. `https://bank-demo.example.partner.invalid/`

<details><summary>点击查看参考答案与解析</summary>

| 目标来源页面 | 与 `https://portal.bank-demo.example` 的关系 | `SameSite=Lax` 下发起 `POST` 是否自动带 Cookie | 解析 |
| :--- | :--- | :---: | :--- |
| 1. `https://portal.bank-demo.example/settings` | **同源（且同站）** | 是 | 协议、完整主机名、默认端口 443 完全一致 |
| 2. `https://help.bank-demo.example/faq` | **同站但跨源** | **是** | 主机名不同（跨源），但协议同为 `https` 且可注册主域同为 `bank-demo.example`（同站），因此 `SameSite=Lax` **不会拦截**该 `POST` 携带 Cookie！这也是为何子域安全会影响主站、不能只靠 `SameSite` 放弃 CSRF Token 的原因 |
| 3. `http://portal.bank-demo.example/promo` | **跨站（且跨源）** | 否 | 现代浏览器采用 Schemeful Same-Site，明文 `http` 与 `https` 属于跨站 |
| 4. `https://bank-demo.example.partner.invalid/` | **跨站（且跨源）** | 否 | 其可注册主域（eTLD+1）为 `partner.invalid`，与 `bank-demo.example` 完全不同 |

</details>

---

### 练习 3：完善本地防御代码练习

回到第五节的 `csrf_defense_demo.py`，尝试在本地完成两项安全增强改造并重新运行验证：
1. 新增一个 `rotate_csrf_token(session_id)` 方法，在用户完成关键敏感操作（如成功修改邮箱或重新登录）后立即轮换生成新的 256-bit CSRF Token，使旧 Token 自动失效；
2. 增加对 `Content-Type` 请求头的白名单校验（仅允许 `application/json` 或 `application/x-www-form-urlencoded` 之一，拒绝 `text/plain`），并补充一条对应的测试用例。

<details><summary>点击查看参考答案与解析</summary>

```python
import secrets
from typing import Optional, Tuple

ALLOWED_CONTENT_TYPES = frozenset({
    "application/json",
    "application/x-www-form-urlencoded",
})


# 1. 在 SessionStore 类中新增令牌轮换方法
def rotate_csrf_token(self, session_id: str) -> str:
    session = self._sessions.get(session_id)
    if not session:
        raise KeyError("会话不存在，无法轮换 CSRF Token")
    new_token = secrets.token_hex(32)
    session["csrf_token"] = new_token
    return new_token


# 2. Content-Type 白名单校验（仅允许 application/json 或 application/x-www-form-urlencoded，拒绝 text/plain）
def is_allowed_content_type(content_type: Optional[str]) -> bool:
    if not content_type:
        return False
    # 提取分号前的主 MIME 类型（兼容 "application/json; charset=utf-8" 等参数）
    media_type = content_type.split(";", 1)[0].strip().lower()
    return media_type in ALLOWED_CONTENT_TYPES


# 3. 增强版校验入口：前置检查 Content-Type，并在敏感操作成功后轮换 CSRF Token
def change_email_protected_v2(
    store: SessionStore,
    method: str,
    content_type: Optional[str],
    cookie_session_id: Optional[str],
    origin_header: Optional[str],
    sec_fetch_site: Optional[str],
    submitted_csrf_token: Optional[str],
    new_email: str,
) -> Tuple[int, str]:
    if not is_allowed_content_type(content_type):
        return 415, f"拦截：不支持的 Content-Type（{content_type}）"

    code, detail = change_email_protected(
        store,
        method,
        cookie_session_id,
        origin_header,
        sec_fetch_site,
        submitted_csrf_token,
        new_email,
    )
    if code == 200 and cookie_session_id:
        store.rotate_csrf_token(cookie_session_id)
    return code, detail


# 4. 对照测试用例（需先将 rotate_csrf_token 添加为 SessionStore 的实例方法）
def run_enhanced_tests() -> None:
    store = SessionStore()
    sid, old_token = store.create_session("alice", "alice@example.local")

    # 拒绝 text/plain，返回 415 Unsupported Media Type
    code_plain, msg_plain = change_email_protected_v2(
        store,
        "POST",
        "text/plain",
        sid,
        "https://app.example.local",
        "same-origin",
        old_token,
        "alice-v2@example.local",
    )
    assert code_plain == 415, f"预期返回 415，实际: {code_plain} -> {msg_plain}"

    # 放行白名单内的 application/x-www-form-urlencoded，并自动轮换 CSRF Token
    code_form, _ = change_email_protected_v2(
        store,
        "POST",
        "application/x-www-form-urlencoded; charset=utf-8",
        sid,
        "https://app.example.local",
        "same-origin",
        old_token,
        "alice-v2@example.local",
    )
    assert code_form == 200

    # 旧 Token 已因轮换失效，再次提交应返回 403；使用新 Token + application/json 应返回 200
    code_stale, _ = change_email_protected_v2(
        store,
        "POST",
        "application/json",
        sid,
        "https://app.example.local",
        "same-origin",
        old_token,
        "alice-v3@example.local",
    )
    assert code_stale == 403

    new_token = store.get(sid)["csrf_token"]
    code_json, _ = change_email_protected_v2(
        store,
        "POST",
        "application/json; charset=utf-8",
        sid,
        "https://app.example.local",
        "same-origin",
        new_token,
        "alice-v3@example.local",
    )
    assert code_json == 200
    print(f"[Content-Type=text/plain] HTTP {code_plain} -> {msg_plain}")
    print("[白名单 Content-Type 与 Token 轮换对照测试] 全部通过")
```

**工程思考**：在单页应用多标签页同时打开的场景中，“每次请求都轮换 Token（Per-request Token）”可能导致用户在标签页 A 操作后，标签页 B 表单里的旧 Token 失效从而引发误拦截；因此工程实践中最常见的是**会话级令牌（Per-session Token）+ 登录/提权时强制轮换**，既保证安全性又兼顾多标签页可用性。

</details>

<!-- NEXT_STEP_NAV_START -->
---

> ⬅️ 上一课：[文件上传安全机制、文件格式解析差异与纵深防御架构](./10-file-upload.md) ｜ 📖 [本课目录](./README.md) ｜ ➡️ 下一课：[点击劫持与界面伪装原理](./17-clickjacking.md)
