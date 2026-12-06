# OAuth 2.0 认证机制、典型缺陷剖析与纵深防御（OAuth 2.0 authentication vulnerabilities）

> 📍 **当前位置**：[首页](../../README.md) › [🧭 通关向导](../../LEARNING-PATH.md) › [补充支线](../README.md) › [W.5 PortSwigger Web 安全实验室（32 专题）](./README.md) › 第 25 / 32 课

> | 项目 | 内容 |
> | :--- | :--- |
> | **所属阶段** | [补充支线：Web / JavaScript 逆向方向](../README.md) |
> | **所属课程** | [W.3 PortSwigger Web Security Academy（全 32 个官网专题）](./README.md)（第 23 / 32 课） |
> | **原课程直达** | [OAuth 2.0 authentication vulnerabilities — PortSwigger Web Security Academy](https://portswigger.net/web-security/oauth) |
> | **时长 / 章节范围** | PortSwigger 官网专题（涵盖 OAuth 2.0 三方角色与授权码/隐式流程、OAuth 抓包识别与接口探测、客户端认证实现缺陷、授权码与访问令牌泄露、`scope` 校验与未验证注册风险、OpenID Connect 扩展及双端安全防御） |
> | **前置知识** | 完成 [22 Insecure deserialization](./22-deserialization.md) 与 [15 Cross-site request forgery (CSRF)](./15-csrf.md)，熟悉 HTTP 302 重定向链、URL 查询串与 Fragment（`#`）、JSON 接口以及 Chrome DevTools / Burp Suite 抓包基础 |
> | **资料溯源与严谨度标注** | 基于 PortSwigger Web Security Academy 官网 OAuth 2.0 专题正文与大纲（结合 PortSwigger Research 论文《Hidden OAuth Attack Vectors》公开架构原理）编写；文内 `redirect_uri` 校验对比与 PKCE/State 闭环代码均在本地 Python 环境实测复现，严格采用协议原理与授权安全审计/蓝队防御视角，严禁对未授权目标执行任何测试 |

---

## 本节学习目标

学完本课，你将能够：

1. 准确区分**授权（Authorization）**与**认证（Authentication）**的语义差异，完整画出 **OAuth 2.0** 三方角色（Client、Resource Owner、OAuth Service Provider）在**授权码模式（Authorization Code Grant）**与**隐式模式（Implicit Grant）**下的完整 HTTP 跳转时序。
2. 熟练使用 **Chrome DevTools（开启 Preserve Log）** 与 **Burp Suite Proxy** 捕获跨站 302 重定向链，快速定位 `/authorization`、`/token`、`/me` 及 `/.well-known/openid-configuration` 等核心端点与参数。
3. 系统梳理 OAuth 2.0 客户端与服务端四大类高危实现缺陷的底层机理：**隐式模式信任链断裂**、**缺失 `state` 引发登录 CSRF**、**`redirect_uri` 校验不严与中转代理页（Proxy Page）导致令牌泄露**、以及 **`scope` 权限校验缺陷与未验证邮箱注册冲突**。
4. 理解 **OpenID Connect (OIDC)** 如何在 OAuth 2.0 之上补齐标准化身份认证层（`openid`、`id_token`、`nonce`），并了解其新增的攻击面。
5. 掌握现代生产环境的双端加固方案：全面采用 **Authorization Code Flow + PKCE (RFC 7636)**、实施逐字节精确 `redirect_uri` 白名单匹配与会话级 `state` 校验，并通过本地 Python 实验亲手验证防护闭环。

---

## 核心英文术语对照表

| 英文术语 | 中文含义 | 本课核心理解 |
| :--- | :--- | :--- |
| **OAuth 2.0** | 开放授权 2.0 框架 | 允许第三方网站在不获取用户账号密码的前提下，经用户授权获取有限资源访问权限的行业标准协议（与早期 OAuth 1a 完全重新设计、互不兼容） |
| **Client Application** | 客户端应用（依赖方） | 希望访问用户数据或借助第三方账号实现“社交一键登录”的目标网站或 Web 应用 |
| **Resource Owner** | 资源所有者 | 拥有目标账号与数据、并在授权页面点击“同意授权”的终端用户 |
| **OAuth Service Provider** | OAuth 服务提供商 | 控制用户账号并签发令牌的平台，内部通常拆分为**授权服务器（Authorization Server）**与**资源服务器（Resource Server）** |
| **Grant Type** | 授权类型（授权流） | OAuth 2.0 定义的令牌获取方式，最常见于 Web 场景的是**授权码模式**与已逐步废弃的**隐式模式** |
| **Authorization Code** | 授权码（`code`） | 授权码模式中通过浏览器前端重定向传回客户端的一次性短期凭证，随后由客户端后端通道安全换取访问令牌 |
| **Access Token** | 访问令牌 | 代表用户已授予特定权限范围（`scope`）的凭据，用于在资源服务器的 API 中读取对应数据 |
| **Scope** | 权限范围 | 以空格分隔的权限声明列表（如 `openid profile email`），界定客户端被允许访问哪些数据或操作 |
| **`redirect_uri`** | 回调重定向地址 | 授权服务器完成用户确认后，将浏览器重定向并附带 `code` 或 `access_token` 返回的目标 URL，是 OAuth 安全的核心边界 |
| **`state` Parameter** | 状态防伪参数 | 客户端生成的不可预测随机值，用于绑定当前浏览器会话，防止跨站请求伪造（CSRF）引发的登录或账号绑定劫持 |
| **PKCE (RFC 7636)** | 代码交换证明密钥 | 通过 `code_verifier` 与单向哈希 `code_challenge` 将授权请求与换取令牌请求强绑定，防止授权码在前端截获后被他人兑换 |
| **OpenID Connect (OIDC)** | OpenID 连接认证层 | 构建在 OAuth 2.0 之上的标准身份认证协议，引入 `openid` 范围与签名 **ID Token（JWT）**，弥补原生 OAuth 仅做授权的不足 |

---

## 一、什么是 OAuth 2.0？为什么它既是常青标准又是漏洞重灾区？

在日常上网时，几乎所有人都见过“使用 GitHub / Google / 微信登录”按钮。这类功能的底层骨架绝大多数都是 **OAuth 2.0**。

PortSwigger 官网首先澄清了两个最基础也最关键的认知前提：

1. **OAuth 2.0 原本是“授权（Authorization）”框架，而非专门的“认证（Authentication）”协议**：它的设计初衷是让用户**无需交出自己的账号密码**，就能精细授权第三方应用访问自己在另一平台上的部分数据（例如允许某协作工具只读取你的日历，而不能修改你的邮箱密码）。后来业界发现“既然能拿到对方平台的用户信息接口，顺便就能当作第三方登录”，才衍生出广泛的 **OAuth Authentication** 用法。
2. **OAuth 2.0 与旧版 OAuth 1a 完全不同**：OAuth 2.0 是彻底从零重写的新架构，不再强制复杂的请求级签名机制，而是把传输保密性寄托于 HTTPS 以及各方自身的正确实现。本课及整个 Web 安全语境下提到的“OAuth”，除非特别声明，均专指 **OAuth 2.0**。

### 1.1 OAuth 2.0 的三方架构与核心角色

整个 OAuth 2.0 交互始终围绕三个独立主体展开：

- **客户端应用（Client Application）**：想要读取用户数据或让用户登录的第三方网站（例如 `https://blog-client.example`）；
- **资源所有者（Resource Owner）**：持有账号并操作浏览器的真实用户；
- **OAuth 服务提供商（OAuth Service Provider）**：托管用户账号的平台（例如 `https://oauth-idp.example`），在规范中细分为负责认证用户并签发令牌的**授权服务器（Authorization Server）**与负责校验令牌并返回数据的**资源服务器（Resource Server）**。

### 1.2 为什么 OAuth 2.0 实现如此容易出现漏洞？

PortSwigger 官网一针见血地指出了核心根源：**OAuth 2.0 规范（RFC 6749）为了兼容多种业务场景，故意保留了极大的实现自由度**。规范中有大量强制程度仅停留在“推荐（RECOMMENDED）”或“可选（OPTIONAL）”的安全细节——例如旧规范中 `state` 参数并非绝对强制、`redirect_uri` 的匹配粒度早期缺乏统一强约束、不同开发团队在用 OAuth 做登录认证时又经常自行拼凑前后端交互逻辑。任何一端漏掉一道校验，都会让整个跨站信任链出现缺口。

---

## 二、深入对比两大核心授权类型：授权码模式 vs 隐式模式

在 OAuth 认证场景中，最需要彻底吃透的是两种授权类型（Grant Type）：**授权码模式（Authorization Code Grant）**与**隐式模式（Implicit Grant）**。二者最本质的差异在于：**高价值的 `access_token` 究竟是走后端安全通道，还是直接暴露在浏览器地址栏里？**

### 2.1 授权码模式（Authorization Code Grant Type）

授权码模式将交互切分为**前端浏览器通道（Front-channel）**与**后端服务器直连通道（Back-channel）**两个阶段。前端只经手一个短期、一次性的 `code`；真正敏感的 `client_secret` 和 `access_token` 只在客户端后端与授权服务器之间直接交换：

```mermaid
sequenceDiagram
    participant U as "用户浏览器（Resource Owner）"
    participant C as "客户端应用（Client）"
    participant A as "OAuth 授权服务器"
    participant R as "OAuth 资源服务器"

    U->>C: "1. 点击 使用第三方账号登录"
    C->>U: "2. 302 重定向到 /auth（携带 client_id, redirect_uri, response_type=code, scope, state）"
    U->>A: "3. 访问授权页并登录确认授权"
    A->>U: "4. 302 重定向回 redirect_uri?code=临时授权码&state=原值"
    U->>C: "5. 浏览器将 code 与 state 提交给客户端回调接口"
    Note over C: "客户端校验 state 与当前会话是否一致"
    C->>A: "6. 后端直连 POST /token（提交 code + client_id + client_secret + redirect_uri）"
    A->>C: "7. 校验通过，后端返回 JSON 形式的 access_token"
    C->>R: "8. 后端携带 Authorization: Bearer access_token 请求 /me"
    R->>C: "9. 返回受信任的用户标识（sub / email），客户端建立本地登录会话"
```

### 2.2 隐式模式（Implicit Grant Type）

隐式模式最早是为了照顾早期纯前端单页应用（SPA，没有独立后端安全保存 `client_secret`）而设计的简化流程。客户端在授权请求中传入 `response_type=token`，授权服务器**跳过授权码与后端通道**，直接把 `access_token` 拼在浏览器重定向 URL 的 **Fragment 片段（`#access_token=...`）**中返回：

```text
授权服务器 302 响应：
  Location: https://client.example/callback#access_token=eyJ...&token_type=Bearer&expires_in=3600&state=xyz

浏览器地址栏变化（注意：# 后的内容不会自动随 HTTP 请求发给服务端，而由页面 JS 读取）：
  client.example/callback 页面加载 JS -> 读取 window.location.hash -> 拿到 access_token
  -> 前端 JS 用 access_token 请求资源服务器 /me -> 再将资料提交给客户端后端完成登录
```

| 对比维度 | Authorization Code（授权码模式） | Implicit（隐式模式，已不推荐） |
| :--- | :--- | :--- |
| **`response_type` 参数** | `code` | `token`（或 OIDC 中 `id_token token`） |
| **`access_token` 传输位置** | 客户端与授权服务器的后端 HTTPS 直连通道 | 浏览器地址栏 URL Fragment（`#access_token=...`） |
| **前端脚本 / 浏览器历史暴露面** | 极低（浏览器不接触长期凭证，且配合 PKCE 防止 `code` 盗用） | 极高（XSS、浏览器历史、代理页脚本均可直接读取 `location.hash`） |
| **客户端认证信任链** | 后端亲自换取并核实身份，信任链完整 | 前端 JS 往往需要把用户信息再 POST 给后端，极易出现信任边界失守 |
| **现代 RFC / OAuth 2.1 建议** | **唯一推荐的浏览器端标准流（强制搭配 PKCE）** | **已在 OAuth 2.0 Security Best Current Practice 中明确废弃** |

---

## 三、逆向与抓包视角：如何识别 OAuth 流程与做接口信息收集（Recon）

无论是在做前端 JavaScript 逆向分析、排查第三方登录故障，还是在授权靶场中评估 OAuth 安全性，第一步都是**把跨站跳转的完整 HTTP 报文链抓全**。

### 3.1 浏览器端与 Burp Suite 抓包关键技巧

由于 OAuth 登录涉及 `客户端站点 -> OAuth 授权服务器 -> 客户端回调页 -> 业务首页` 连续多次 `302 Found` 跨站重定向，新手在 Chrome DevTools 里最容易遇到的问题就是**“页面一跳，上一页的请求全被清空了”**。

> [!TIP]
> **逆向视角衔接：用 Chrome DevTools + Burp Suite 锁定完整 OAuth 报文链**
> 1. **Chrome DevTools `Network` 面板**：点击登录前，务必勾选顶部的 **`Preserve log`（保留日志）**，并在过滤器中输入 `auth|oauth|callback|token|well-known` 或观察状态码 `302`。点击某条重定向后，在 `Headers` 面板的 `Query String Parameters` 中一眼就能看清 `client_id`、`redirect_uri`、`response_type`、`scope`、`state` 与 `code_challenge`。
> 2. **追踪隐式模式 Fragment 与前端回调 JS**：由于 `#access_token=...` 不会出现在后端 HTTP 请求行中，Burp Proxy 只能在授权服务器的 `302 Location` 响应头里看到它；若要看前端脚本如何提取并处理这个令牌，应在 DevTools `Sources` 面板全局搜索（`Ctrl+Shift+F`）关键词 `location.hash`、`access_token`、`URLSearchParams` 或回调路径（如 `/oauth-callback`），打上断点一步步观察前端如何把用户身份 POST 给自家后端。
> 3. **Burp Suite `Proxy -> HTTP history`**：点击完整登录流程后，按时间顺序回看跨域名请求，尤其关注那些带有 `Authorization: Bearer ...` 或向 `/authenticate`、`/oauth-login` 提交 JSON 用户信息的请求。

### 3.2 关键端点探测（OAuth / OIDC Discovery）

在授权审计与接口文档梳理阶段，OAuth 2.0 与 OpenID Connect 提供了标准的元数据发现接口，直接以 `GET` 请求访问授权服务器根目录下的以下路径，即可拿到一份完整的 JSON 配置清单：

- `/.well-known/openid-configuration`（OpenID Connect 发现文档）
- `/.well-known/oauth-authorization-server`（RFC 8414 OAuth 2.0 授权服务器元数据）

一份典型的发现文档会清晰披露：
- `authorization_endpoint`、`token_endpoint`、`userinfo_endpoint`、`jwks_uri`、`registration_endpoint`（是否开放动态客户端注册）；
- `response_types_supported`（是否仍支持高危的 `token` 隐式流）；
- `scopes_supported`（系统存在哪些权限范围）；
- `code_challenge_methods_supported`（是否支持 PKCE `S256`）。

---

## 四、OAuth 客户端应用层常见缺陷（Vulnerabilities in the OAuth client application）

PortSwigger 官网将 OAuth 漏洞按责任边界清晰地划分为**客户端应用缺陷**与**OAuth 服务提供商配置/校验缺陷**两大阵营。我们先看最常被研发忽略的客户端侧漏洞。

### 4.1 隐式模式的不当实现（Improper implementation of the implicit grant type）

这是隐式模式用于第三方登录时最经典、也最致命的架构失误。假设网站 `client.example` 使用隐式流登录：

1. 浏览器通过 `#access_token=TOK_ALICE` 拿到 Alice 的访问令牌；
2. 前端 JS 用 `TOK_ALICE` 请求 OAuth 平台的 `/me` 接口，拿到 `{"email": "alice@example.com", "username": "alice"}`；
3. 前端 JS 随后向自家后端发起一个登录提交请求：

```http
POST /authenticate HTTP/1.1
Host: client.example
Content-Type: application/json

{
  "email": "alice@example.com",
  "username": "alice",
  "token": "TOK_ALICE"
}
```

**漏洞根源在哪里？**
因为隐式模式没有后端直连通道，客户端后端往往图省事——**只校验了 `token` 字段非空（甚至根本没拿这个 `token` 去 OAuth 平台 `/me` 核实归属）**，就直接相信前端 JSON 里的 `"email"` 与 `"username"` 字段，签发了该邮箱对应用户的本地登录 Session！

在 HTTP 抓包层面看，前端发给 `/authenticate` 的 JSON 完全处于浏览器（不可信边界）控制之下。只要客户端后端没有亲自拿 `access_token` 去向 OAuth 资源服务器独立查询并比对 `email/sub`，攻击者就能用自己的合法登录过程截获该请求，仅修改 JSON 中的 `email` 字段即冒充任意他人身份。

### 4.2 缺失或失效的 CSRF 防护（Flawed CSRF protection）

现代网站常见“在个人设置页绑定第三方社交账号，之后可用社交账号免密登录”的功能。如果客户端发起 OAuth 绑定请求时**没有生成并校验与当前会话强绑定的 `state` 参数**，就会产生典型的 **OAuth 登录/绑定 CSRF**：

```text
缺陷流程剖析（无 state 校验时）：
1. 用户 B 在 client.example 点击“绑定社交账号”，在 OAuth 平台用 B 自己的账号点击同意；
2. OAuth 平台生成指向回调地址的链接：
     https://client.example/oauth-linking?code=CODE_BELONGS_TO_B
3. 用户 B 拦截该回调，不让自己的浏览器消费这个 code；
4. 若另一名已登录 client.example 的用户 A 的浏览器因跨站访问被动触发了这个回调 URL：
   - client.example 后端看到 A 的会话 Cookie + 合法的 CODE_BELONGS_TO_B；
   - 由于缺少 state 参数比对，后端误以为是 A 主动发起了绑定，将 B 的社交账号永久关联到了 A 的账户下！
```

此后，用 B 的社交账号点击第三方登录，就会直接进入用户 A 的账户。这就是为何 `state` 参数绝不能是空值、固定常量或仅存于 URL 而未与服务端当前会话（或签名 Cookie）比对的原因。

---

## 五、授权码与访问令牌泄露及服务端校验缺陷

即便客户端代码写得中规中矩，只要 **OAuth 服务提供商**在 `redirect_uri`、`scope` 或账号注册环节把关不严，高价值的 `code` 与 `access_token` 依然会通过浏览器重定向链外泄或被越权提升。

### 5.1 `redirect_uri` 校验不严（Flawed `redirect_uri` validation）

授权服务器在签发 `code` 或 `access_token` 时，会把它们直接拼在 `Location: <redirect_uri>?code=...` 里返回给浏览器。因此，**`redirect_uri` 就是保护凭证不流向外部域名的最后一道闸门**。

如果授权服务器没有实施**逐字节精确匹配（Exact String Match）**，而是图方便用了前缀匹配、后缀匹配、正则表达式或通配符子域，就会在解析差异中产生大量绕过缝隙：

| 常见错误校验写法 | 看似合理的预期 | 实际隐藏的绕过风险示例 |
| :--- | :--- | :--- |
| **源站前缀匹配（无尾部 `/`）** `uri.startswith("https://client.example")` | 限制在合法主站域名下 | **外部域名后缀绕过**：放行 `https://client.example.untrusted.example/cb`（主机名已变为外部域名 `client.example.untrusted.example`） |
| **路径前缀匹配** `uri.startswith("https://client.example/cb")` | 允许带自定义路径参数 | **同域兄弟路径 / 目录穿越绕过**：因 `/` 已结束主机名段，解析出的主机仍为 `client.example`，但会放行同域下的 `https://client.example/cb-legacy` 或 `https://client.example/cb/../open-redirect?next=...`（可串联站内中转页外泄令牌） |
| **包含/正则未锚定** `client.example` | 匹配主域 | 放行 `https://untrusted.example/?next=client.example` 或利用 `https://client.example@untrusted.example/cb` 的 `user@host` 语义差异 |
| **允许任意子域** `*.client.example` | 方便多业务复用 | 任一边缘子域存在历史静态页、开放重定向或子域接管，整个主站 OAuth 令牌全线失守 |
| **参数污染 / 重复 `redirect_uri`** | 只取第一个校验 | 校验层读第 1 个 `redirect_uri`，真正发重定向时框架读第 2 个 `redirect_uri` |

### 5.2 通过中转代理页窃取凭证（Stealing codes and access tokens via a proxy page）

即便授权服务器将 `redirect_uri` 严格限制在**同一个合法域名** `https://client.example/` 下（但允许同域下任意路径，或客户端允许路径穿越 `/oauth/callback/../`），风险也并未消除。PortSwigger 官网重点剖析了一类极为隐蔽的链式攻击——**借助同源“中转代理页（Proxy Page）”外泄令牌**：

1. **链式开放重定向（Open Redirect）**：如果 `client.example` 的某个路径（如 `/post/next?path=...`）存在站内跳转功能，且授权服务器允许 `redirect_uri=https://client.example/oauth-callback/../post/next?path=https://external.example/`，浏览器就会经历两次 302 跳转，最终把查询参数或保留的 `#access_token=...` Fragment 一并带到外部站点！
   - 特别注意一个浏览器规范细节：在发生 HTTP `302` 重定向且目标 `Location` 未指定新 Fragment 时，**浏览器会自动将原始 URL 中的 `#fragment` 保留并附加到新的重定向目标 URL 上**！这使得隐式模式的 `#access_token` 极易经由 Open Redirect 跨站外泄。
2. **危险 HTML / 第三方资源页导致的 `Referer` 泄露或 `postMessage` 外泄**：即使没有 Open Redirect，只要同域下存在会加载外部图片/脚本的页面（未设置严格 `Referrer-Policy`），当授权服务器把 `?code=...` 重定向到该页面时，浏览器加载外部静态资源时的 `Referer` 请求头就会把包含 `code` 的完整 URL 暴露出去；若页面包含不受控的 `window.parent.postMessage(location.href, "*")` 逻辑（如评论组件），嵌入在 `<iframe>` 中的页面也会主动将含令牌的 URL 广播出去。

### 5.3 权限范围校验缺陷与未验证用户注册

除了重定向劫持，PortSwigger 官网还总结了另外两类高发服务端逻辑漏洞：

1. **权限范围提升（Flawed `scope` validation / Scope Upgrade）**：
   - **授权码流中的 Scope 升级**：用户在授权页仅同意了低权限范围（如 `scope=openid profile`），但在第二步后端向 `/token` 用 `code` 换取 `access_token` 时，如果 OAuth 服务端未把最初批准的 `scope` 固化在授权码记录中，而是直接采信 `/token` 请求体里额外传入的 `scope=openid profile email admin`，就会签发出超出用户同意范围的高权限令牌。
   - **隐式流中的 Scope 校验缺失**：在隐式模式中，由于 `access_token` 直接交由浏览器持有，如果资源服务器在响应敏感 API 时只验证“令牌是否有效”，却没有校验该令牌绑定的 `scope` 是否真的包含当前接口所需的权限，持低权限令牌的客户端就能越界访问高权限数据。
2. **未验证用户注册（Unverified user registration）**：
   - 许多客户端应用在接入第三方登录时，会采用“**按邮箱自动匹配本地账号**”的便捷逻辑（如果 OAuth 返回 `email: admin@corp.example`，客户端就自动登录本地的 `admin@corp.example`）。
   - 如果 OAuth 提供商允许用户自由注册任意邮箱而不强制邮箱验证（或者客户端根本没有检查 `email_verified: true` 字段），就会导致未验证身份的外部账号直接覆盖或接管客户端本地已有的同名邮箱账号！

### 5.4 OpenID Connect (OIDC) 扩展与新引入的关注面

为了解决原生 OAuth 2.0 缺乏统一身份认证语义的问题，**OpenID Connect (OIDC)** 在 OAuth 2.0 之上建立了一套标准化认证层：
- 客户端在 `scope` 中包含 `openid`；
- 授权服务器除了签发 `access_token`，还会额外签发一枚包含用户身份声明与密码学签名的 **`id_token`（标准 JWT 格式，详见下一课 [24 JWT attacks](./24-jwt.md)）**；
- 引入随机防重放参数 **`nonce`** 并写入 `id_token` 内部，确保收到的身份令牌确实对应当前这一次登录请求；
- 引入 `/.well-known/openid-configuration` 自动发现与可选的**动态客户端注册（Dynamic Client Registration）**。

> [!WARNING]
> **避坑指南：OIDC 扩展并非自动免疫所有漏洞**
> 1. **切勿跳过 `id_token` 的签名与声明校验**：客户端拿到 `id_token` 后必须使用 OAuth 提供商 `jwks_uri` 公布的公钥严格验签，并校验 `iss`、`aud`、`exp` 与 `nonce`；只做 Base64 解码等价于毫无防御。
> 2. **警惕开放的动态客户端注册引发 SSRF**：部分 OIDC 服务端支持客户端通过 JSON 注册 `logo_uri`、`jwks_uri` 或 `sector_identifier_uri`；如果服务端未经内网地址过滤就直接去抓取这些 URL，会直接演变为 [19 Server-side request forgery (SSRF)](./19-ssrf.md) 漏洞。

---

## 六、动手实验：本地验证 `redirect_uri` 精确匹配与 PKCE + `state` 防护闭环

为了把抽象的协议条款转化为真正落地的代码防御直觉，下面我们使用纯 Python 标准库编写一个零依赖的本地教学实验。该脚本完全在内存中模拟授权服务器与客户端的校验逻辑，直观对比：
1. **实验 A**：区分演示两类脆弱前缀校验——**源站前缀校验**（无尾部 `/` 时遭遇外部域名后缀绕过）与**路径前缀校验**（主机名仍在同域，但遭遇同域兄弟路径、目录穿越与 Fragment 注入），并与严格精确白名单校验（Exact Match + 结构检查）逐项对比；
2. **实验 B**：完整的 **Authorization Code Flow + 会话级 `state` + PKCE (`S256`)** 安全闭环，验证如何一站式拦截登录 CSRF、被窃取的授权码兑换以及授权码重放。

```python
# 文件名：oauth_security_demo.py（本地教学演示脚本，无外部依赖）
import base64
import hashlib
import secrets
from urllib.parse import urlparse

# =====================================================================
# 实验 A：redirect_uri 校验策略对比（源站前缀 / 路径前缀 vs 严格精确匹配）
# =====================================================================
ALLOWED_ORIGIN_PREFIX = "https://client.example.com"
ALLOWED_REDIRECT_URI = "https://client.example.com/oauth/callback"


def vulnerable_origin_prefix_check(uri: str) -> bool:
    """反面示例 1：不带尾部 '/' 的源站前缀匹配，可被外部域名后缀拼接绕过"""
    return uri.startswith(ALLOWED_ORIGIN_PREFIX)


def vulnerable_path_prefix_check(uri: str) -> bool:
    """反面示例 2：带路径的前缀匹配，虽主机名仍为 client.example.com，但会放行同域兄弟路径与目录穿越"""
    return uri.startswith(ALLOWED_REDIRECT_URI)


def secure_validate_redirect(uri: str, allowlist: set[str]) -> bool:
    """安全实现：OAuth 2.1 推荐的逐字节精确白名单匹配 + 基础结构检查"""
    parsed = urlparse(uri)
    # 1. 强制 HTTPS（非本地开发场景）且规范禁止 redirect_uri 包含 Fragment（#）
    if parsed.scheme != "https" or parsed.fragment != "":
        return False
    # 2. 拒绝路径中出现相对跳转段 ".."，消除不同代理层路径规范化差异
    if ".." in parsed.path.split("/"):
        return False
    # 3. 核心防线：与预登记白名单逐字节精确相等，绝不做正则通配或前缀放行
    return uri in allowlist


test_uris = [
    ("合法精确回调", "https://client.example.com/oauth/callback"),
    ("外部域名后缀绕过", "https://client.example.com.evil.example/steal"),
    ("同域兄弟路径绕过", "https://client.example.com/oauth/callback-legacy"),
    (
        "同域目录穿越绕过",
        "https://client.example.com/oauth/callback/../open-redirect?next=https://untrusted.example",
    ),
    ("Fragment 注入", "https://client.example.com/oauth/callback#frag"),
]

print("=== [实验 A] redirect_uri 校验策略对比 ===")
allowlist = {ALLOWED_REDIRECT_URI}
for label, u in test_uris:
    parsed_host = urlparse(u).hostname
    print(f"[{label}] URI: {u}")
    print(
        f"  -> 解析主机名: {parsed_host} "
        f"| 源站前缀校验: {vulnerable_origin_prefix_check(u)} "
        f"| 路径前缀校验: {vulnerable_path_prefix_check(u)} "
        f"| 严格精确校验: {secure_validate_redirect(u, allowlist)}"
    )

# =====================================================================
# 实验 B：Authorization Code + state（防 CSRF）+ PKCE S256（防 code 窃取）
# =====================================================================
def generate_pkce_pair() -> tuple[str, str]:
    """客户端生成高熵 code_verifier，并通过 SHA-256 + Base64URL 派生 code_challenge"""
    verifier = secrets.token_urlsafe(48)  # 64 字符高熵随机串，严禁通过浏览器重定向外发
    digest = hashlib.sha256(verifier.encode("ascii")).digest()
    challenge = base64.urlsafe_b64encode(digest).rstrip(b"=").decode("ascii")
    return verifier, challenge


def verify_pkce(verifier: str, expected_challenge: str) -> bool:
    """授权服务器在 POST /token 阶段重新哈希 verifier 并恒定时间比对"""
    digest = hashlib.sha256(verifier.encode("ascii")).digest()
    computed = base64.urlsafe_b64encode(digest).rstrip(b"=").decode("ascii")
    return secrets.compare_digest(computed, expected_challenge)


print("\n=== [实验 B] OAuth 2.0 授权码模式 + state + PKCE(S256) 安全校验 ===")
# 步骤 1：客户端发起授权，在本地会话保存 state 与 code_verifier，对外只发 code_challenge
session_state = secrets.token_urlsafe(24)
code_verifier, code_challenge = generate_pkce_pair()
print(f"[客户端] 生成 state          : {session_state[:16]}... (长度 {len(session_state)})")
print(f"[客户端] 生成 code_verifier  : {code_verifier[:16]}... (仅保存在本地会话)")
print(f"[客户端] 发送 code_challenge : {code_challenge[:16]}... (随授权请求发送)")

# 步骤 2：授权服务器签发一次性授权码，并强制绑定 client_id、redirect_uri、scope 与 code_challenge
auth_code = "code_" + secrets.token_hex(12)
auth_server_store = {
    auth_code: {
        "client_id": "demo-web-app",
        "redirect_uri": ALLOWED_REDIRECT_URI,
        "code_challenge": code_challenge,
        "scope": "openid profile",
        "used": False,
    }
}


def simulate_callback_and_token_exchange(
    returned_state: str,
    submitted_code: str,
    submitted_verifier: str,
    submitted_redirect: str,
) -> str:
    # 防线 1：客户端首先比对回调中的 state 与当前用户会话绑定值
    if not secrets.compare_digest(returned_state, session_state):
        return "REJECTED: state 不匹配（疑似登录 CSRF 跨站绑定）"
    # 防线 2：授权服务器查验授权码存在性及一次性状态（防止重放）
    record = auth_server_store.get(submitted_code)
    if not record or record["used"]:
        return "REJECTED: 授权码无效或已被重放使用"
    # 防线 3：严格要求换取令牌时的 redirect_uri 与授权阶段登记值逐字一致
    if record["redirect_uri"] != submitted_redirect:
        return "REJECTED: redirect_uri 与授权阶段不一致"
    # 防线 4：校验 PKCE code_verifier，确保换取者就是当初发起授权的客户端本身
    if not verify_pkce(submitted_verifier, record["code_challenge"]):
        return "REJECTED: PKCE code_verifier 校验失败（拦截被窃取的授权码）"
    # 立即作废授权码，签发绑定原始 scope 的 access_token
    record["used"] = True
    return "ACCEPTED: state、redirect_uri 与 PKCE 全部通过，签发 access_token！"


# 4 组安全边界对照测试
print(
    "场景 1 (异常 state):",
    simulate_callback_and_token_exchange(
        "forged_state", auth_code, code_verifier, ALLOWED_REDIRECT_URI
    ),
)
print(
    "场景 2 (错误 verifier):",
    simulate_callback_and_token_exchange(
        session_state, auth_code, "wrong_verifier_123", ALLOWED_REDIRECT_URI
    ),
)
print(
    "场景 3 (合法闭环):",
    simulate_callback_and_token_exchange(
        session_state, auth_code, code_verifier, ALLOWED_REDIRECT_URI
    ),
)
print(
    "场景 4 (重放 code):",
    simulate_callback_and_token_exchange(
        session_state, auth_code, code_verifier, ALLOWED_REDIRECT_URI
    ),
)
```

在本地运行 `python3 oauth_security_demo.py`，实测输出结果如下：

```text
=== [实验 A] redirect_uri 校验策略对比 ===
[合法精确回调] URI: https://client.example.com/oauth/callback
  -> 解析主机名: client.example.com | 源站前缀校验: True | 路径前缀校验: True | 严格精确校验: True
[外部域名后缀绕过] URI: https://client.example.com.evil.example/steal
  -> 解析主机名: client.example.com.evil.example | 源站前缀校验: True | 路径前缀校验: False | 严格精确校验: False
[同域兄弟路径绕过] URI: https://client.example.com/oauth/callback-legacy
  -> 解析主机名: client.example.com | 源站前缀校验: True | 路径前缀校验: True | 严格精确校验: False
[同域目录穿越绕过] URI: https://client.example.com/oauth/callback/../open-redirect?next=https://untrusted.example
  -> 解析主机名: client.example.com | 源站前缀校验: True | 路径前缀校验: True | 严格精确校验: False
[Fragment 注入] URI: https://client.example.com/oauth/callback#frag
  -> 解析主机名: client.example.com | 源站前缀校验: True | 路径前缀校验: True | 严格精确校验: False

=== [实验 B] OAuth 2.0 授权码模式 + state + PKCE(S256) 安全校验 ===
[客户端] 生成 state          : 9MiZt_5iZnfl-2_N... (长度 32)
[客户端] 生成 code_verifier  : P76_RtEfDinpn86H... (仅保存在本地会话)
[客户端] 发送 code_challenge : uY7ZYU58idGsFSNL... (随授权请求发送)
场景 1 (异常 state): REJECTED: state 不匹配（疑似登录 CSRF 跨站绑定）
场景 2 (错误 verifier): REJECTED: PKCE code_verifier 校验失败（拦截被窃取的授权码）
场景 3 (合法闭环): ACCEPTED: state、redirect_uri 与 PKCE 全部通过，签发 access_token！
场景 4 (重放 code): REJECTED: 授权码无效或已被重放使用
```

实验 A 清楚展现了 URL 权威段（Host）与路径段（Path）的边界差异：无尾部 `/` 的源站前缀校验会直接把外部域名 `client.example.com.evil.example` 误判放行；而带路径的前缀校验虽然将主机名收敛在了 `client.example.com`，却依然会放行 `callback-legacy`、`/../open-redirect` 等同域非预期路径与 Fragment 注入，唯有**逐字节精确白名单校验**才能一次性堵住两类缝隙。实验 B 则进一步表明：**即便前端通道中的 `auth_code` 因代理日志或中转页意外泄露，只要服务端强制启用 PKCE (`S256`)，拿不到客户端本地高熵 `code_verifier` 的任何第三方都无法将其兑换成 `access_token`**。

---

## 七、企业级 OAuth 2.0 双端安全防御检查清单

对照 PortSwigger 官网“Preventing OAuth authentication vulnerabilities”章节与 IETF OAuth 2.0 Security Best Current Practice（RFC 9700），安全加固必须在**客户端应用**与**OAuth 服务提供商**两端同步落实：

### 7.1 客户端应用（Client Application）防御清单

1. **彻底废弃隐式模式，统一升级为 Authorization Code Flow + PKCE (`S256`)**：无论是有后端的传统 Web 应用还是纯前端 SPA / 移动端 App，均应使用授权码模式配合 PKCE，绝不再使用 `response_type=token`。
2. **强制校验不可预测的会话级 `state`（以及 OIDC `nonce`）**：发起授权前生成密码学随机值绑定到当前用户会话（如 `HttpOnly` + `SameSite=Lax` Cookie），回调时使用恒定时间比对并立即失效。
3. **后端亲自完成身份核验，绝不信任前端上报的用户标识**：后端拿到 `access_token` 后亲自调用资源服务器 `/userinfo` 或严格验签 `id_token`，提取不可变唯一主键 `sub`（Subject）识别用户。
4. **审慎处理基于邮箱的自动账号合并**：切勿仅凭未校验的 `email` 自动关联本地账号；必须校验 `email_verified === true`，并在首次绑定已有邮箱时要求用户输入本地密码或完成二次确认。
5. **收紧同源安全卫生**：消除回调同域下的开放重定向、高危 XSS 以及不受控的 `postMessage("*")`；在敏感回调页设置 `Referrer-Policy: no-referrer`，阻断 `Referer` 泄露 `code`。

### 7.2 OAuth 服务提供商（Authorization & Resource Server）防御清单

1. **逐字节精确匹配 `redirect_uri`**：要求每个 `client_id` 提前注册完整的精确回调 URL 白名单，拒绝一切前缀匹配、后缀匹配、正则通配、相对路径 `..` 及子域泛解析。
2. **强制执行 PKCE 并绑定授权码全上下文**：将每个一次性 `code` 与签发时的 `client_id`、`redirect_uri`、批准的 `scope`、用户身份及 `code_challenge` 强绑定；有效期控制在 60 秒以内，且一旦检测到重复使用同一 `code`，应立即撤销由此 `code` 派生的所有令牌。
3. **严格核查 `scope` 与 `client_id` 归属**：在 `/token` 端点与资源服务器 API 网关层均须校验令牌绑定权限，杜绝越界提升 `scope`。
4. **明确标识邮箱验证状态**：若允许未验证邮箱注册账号，必须在用户信息接口与 `id_token` 中如实返回 `"email_verified": false`，避免误导下游客户端。

> [!TIP]
> **逆向视角衔接：安全审计与 API 逆向如何互相借力？**
> 当你在分析一个采用前后端分离架构的 Web 或 App 登录接口时，学会快速定位 `/.well-known/openid-configuration`、识别 `code_challenge_method=S256`、以及观察前端 JS 如何将 OAuth 回调兑换为本地 Session / JWT，不仅能帮你迅速厘清整个认证系统的接口依赖图，也能让你在代码评审与渗透审计中第一时间发现最致命的 `redirect_uri`、隐式流信任缺失或 `state` 漏洞。

---

## 课后动手小练习

### 练习 1：代码审计——找出 OAuth 隐式登录后端的致命缺陷

某前后端分离站点接入了第三方 OAuth 隐式登录，前端 JS 读取 `#access_token` 后调用 OAuth 平台 `/me` 拿到用户邮箱，再向自家后端发送如下接口完成登录：

```python
@app.post("/api/oauth/login")
def oauth_login(req_json: dict):
    # 前端提交：{"email": "bob@example.com", "access_token": "tok_xxx"}
    if not req_json.get("access_token"):
        return {"error": "missing token"}, 400
    user = db.find_user_by_email(req_json["email"])
    if not user:
        return {"error": "user not found"}, 404
    session["user_id"] = user.id
    return {"status": "ok"}
```

请指出这段代码存在的两处严重架构与逻辑安全问题，并说明应当如何重构。

<details>
<summary>点击查看参考答案与解析</summary>

**存在的两处严重问题**：
1. **盲目信任客户端传入的 `email` 而未核实 `access_token` 归属**：后端仅仅检查了 `access_token` 字段非空，既没有向 OAuth 资源服务器验证该令牌是否真实有效、是否签发给本公司 `client_id`，也没有通过该令牌独立查询出对应的用户身份。攻击者只需抓包修改 `email` 字段为任意其他用户邮箱即可直接冒充登录。
2. **使用已废弃的隐式模式（Implicit Flow）且以可变邮箱作为唯一登录凭证**：`access_token` 经过浏览器 URL Fragment 暴露在前端，存在被浏览器历史、XSS 或开放重定向窃取的高风险；且直接按邮箱查找用户容易受到未验证邮箱注册冲突影响。

**正确重构思路**：
1. 将授权流程改造为 **Authorization Code Flow + PKCE (`S256`) + 会话绑定 `state`**；
2. 客户端后端在回调接口中亲自用 `code + client_secret + code_verifier` 向授权服务器 `/token` 换取令牌，再由**后端直接拿着令牌请求 OAuth 资源服务器 `/userinfo`**（或验签 OIDC `id_token`），只信任后端亲自查回来的稳定主键 `sub`（以及已验证的 `email_verified: true`），彻底废弃由前端提交 `email` 的设计。

</details>

### 练习 2：抓包与协议分析——识别 `redirect_uri` 校验隐患

在一次授权审计的 Chrome DevTools `Network` 抓包记录中，你看到如下授权请求 URL：

```text
https://idp.example.org/auth?client_id=shop-web&redirect_uri=https://shop.example.com/oauth/callback&response_type=token&scope=profile%20email
```

1. 从这一条请求 URL 中，你能直接识别出哪三个值得重点审计的高风险信号？
2. 为什么当授权服务器仅把 `redirect_uri` 限制为“必须以 `https://shop.example.com/` 开头”时，依然可能通过站内中转代理页导致令牌泄露？

<details>
<summary>点击查看参考答案与解析</summary>

**1. 三个直接可见的高风险信号**：
- **`response_type=token`**：使用了已废弃的高危**隐式模式（Implicit Grant）**，访问令牌将直接通过浏览器 URL Fragment（`#access_token=...`）返回；
- **缺失 `state` 参数**：请求中完全没有防 CSRF 的随机 `state` 参数，存在 OAuth 登录/绑定 CSRF 风险；
- **未启用 PKCE**：由于走的是隐式流，既没有授权码后端交换，也没有 `code_challenge` 保护，令牌一旦泄露可被直接滥用。

**2. 为何限制同域前缀依然会被中转代理页击穿**：
- 当授权服务器允许同域下的任意路径（或未拦截 `/oauth/callback/../` 路径穿越）时，攻击者可以把 `redirect_uri` 指向同域 `shop.example.com` 上某个存在**开放重定向（Open Redirect）**的接口；
- 授权服务器校验同域通过后，返回 `302 Location: https://shop.example.com/redirect?url=https://external.example/#access_token=...`；
- 浏览器在跟随站内开放重定向跳转到 `external.example` 时，若新 `Location` 不含新的 `#` 片段，**浏览器会自动保留原始 URL 的 `#access_token=...` Fragment 并带给外部目标站点**，从而导致访问令牌跨站泄露。因此服务端必须对 `redirect_uri` 做**完整 URL 的逐字节精确白名单匹配**，而不是仅校验域名或路径前缀。

</details>

### 练习 3：架构思考题——`state` 与 PKCE 各守哪一道门？可以互相替代吗？

有开发者在升级 OAuth 2.0 认证代码时提问：“既然我们已经全面启用了 PKCE (`S256`)，而且 `code_verifier` 也是高熵随机值，那是不是就可以省掉 `state` 参数了？”请结合二者的防御目标与攻击场景给出专业回答。

<details>
<summary>点击查看参考答案与解析</summary>

**结论**：两者虽然在保护授权码流程上有所协同，但**防御侧重点并不完全相同，工程上最佳实践仍是同时保留会话级 `state`（或 OIDC `nonce`）与 PKCE (`S256`)**。

- **PKCE 的核心职责是防止“授权码被截获后冒领令牌（Authorization Code Interception）”**：攻击者偷走了受害者的 `code`，但因为不知道客户端本地保存的 `code_verifier`，无法向授权服务器 `/token` 换取 `access_token`。同时，当 PKCE 与当前浏览器会话强绑定时，它也能在后端换取阶段顺带阻断部分“把攻击者的 `code` 塞给受害者浏览器”的 CSRF 注入（因为受害者会话里的 `code_verifier` 与攻击者申请 `code` 时用的 `code_challenge` 不匹配）。
- **`state` 的核心职责是前端回调入口的即时 CSRF 防护与客户端上下文恢复**：客户端在回调第一步（甚至在向授权服务器发起任何 `/token` 网络请求之前）就能直接拦截伪造的跨站回调，避免无谓的后端兑换交互，同时能安全承载登录前跳转状态，且对尚未升级支持 PKCE 的旧授权服务器依然提供独立保护。
- **工程建议**：两者实现成本都极低，在生产环境中同时实施“高熵会话绑定 `state` + PKCE (`S256`) + 精确 `redirect_uri` 校验”，才能形成纵深防御。

</details>

<!-- NEXT_STEP_NAV_START -->
---

> ⬅️ 上一课：[不安全反序列化深度解析与防御实战](./22-deserialization.md) ｜ 📖 [本课目录](./README.md) ｜ ➡️ 下一课：[HTTP Host 请求头机制、路由分歧与安全加固](./25-host-header.md)
