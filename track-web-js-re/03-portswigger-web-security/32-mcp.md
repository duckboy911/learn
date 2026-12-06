# 模型上下文协议服务端安全与鉴权架构（MCP server vulnerabilities）

> 📍 **当前位置**：[首页](../../README.md) › [🧭 通关向导](../../LEARNING-PATH.md) › [补充支线](../README.md) › [W.5 PortSwigger Web 安全实验室（32 专题）](./README.md) › 第 32 / 32 课

> | 项目 | 内容 |
> | :--- | :--- |
> | **所属阶段** | [补充支线：Web / JavaScript 逆向方向](../README.md) |
> | **所属课程** | [W.3 PortSwigger Web Security Academy（全 32 个官网专题）](./README.md)（第 32 / 32 课） |
> | **原课程直达** | [MCP server vulnerabilities — PortSwigger Web Security Academy](https://portswigger.net/web-security/mcp) |
> | **时长 / 章节范围** | PortSwigger 官网专题（覆盖 MCP 核心能力模型、JSON-RPC 2.0 传输与协议演进、MCP OAuth 2.1 授权体系、直接接口测试方法、隐藏工具陷阱、Resources/Prompts/Server Information 暴露面、失败开放与会话 ID 认证缺陷及纵深防御） |
> | **前置知识** | 完成 [11 API testing](./11-api-testing.md)、[12 GraphQL API vulnerabilities](./12-graphql.md)、[23 OAuth 2.0 authentication vulnerabilities](./23-oauth.md)、[24 JWT attacks](./24-jwt.md) 与 [31 Web LLM attacks](./31-llm-attacks.md)，熟悉 HTTP/JSON-RPC 2.0 与 Bearer 令牌认证 |
> | **资料溯源与严谨度标注** | 基于 PortSwigger Web Security Academy 官网 `MCP server vulnerabilities` 专题正文与小节大纲编写；文内所有 Python 安全 MCP 网关代码与 JSON-RPC 2.0 报文均为本地自建并通过实测的无害防御性教学示例，严守合规与蓝队防御视角，合法靶场实验请前往 PortSwigger 官方平台 |

---

## 本节学习目标

学完本课，你将能够：

1. 深刻理解 **模型上下文协议（MCP）服务端本质上是一个标准的 Web API**，说明为何任何 HTTP 客户端（而非仅 AI 助手）均可直接构造 JSON-RPC 2.0 请求与其交互。
2. 掌握远程 MCP 服务端的 **JSON-RPC 2.0 over HTTP / SSE** 通信流程、新旧版本握手差异（`initialize` + `Mcp-Session-Id` vs. 无状态 `server/discover`）以及 **OAuth 2.1 资源服务器** 发现与鉴权机制。
3. 精准识别 MCP 的四大核心暴露面：**Tools（含“隐藏工具不等于受限工具”误区）**、**Resources（URI 穿越与跨租户越权）**、**Prompts（模板泄露与参数注入）** 以及 **Server Information（`instructions` 信息泄露）**。
4. 深入剖析 MCP 服务端三类高频认证缺陷——**失败开放认证（Fail-Open）**、**误用 `Mcp-Session-Id` 作为认证凭据** 以及 **OAuth 受众（`aud`）校验缺失与令牌透传风险**。
5. 结合 **Burp Suite** 与本地 Python 网关代码，落实覆盖全量 JSON-RPC 方法的失败关闭认证、会话主体绑定、工具级 Scope/RBAC 复核与资源 URI 规范化隔离。

---

## 核心英文术语对照表

| 英文术语 | 中文含义 | 本课核心理解 |
| :--- | :--- | :--- |
| **Model Context Protocol (MCP)** | 模型上下文协议 | 用于标准化 AI 应用（客户端/宿主）与外部工具、数据源之间通信的开放协议 |
| **MCP Server** | MCP 服务端 | 向 AI 助手暴露工具、资源与提示词模板的后端接口服务，本质上等同于标准 Web API |
| **JSON-RPC 2.0** | JSON 远程过程调用 2.0 | 远程 MCP 服务端在 HTTP 请求体中使用的轻量级结构化调用协议（包含 `jsonrpc`、`id`、`method`、`params`） |
| **Streamable HTTP / SSE** | 可流式 HTTP / 服务端推送事件 | 远程 MCP 通过单一端点（如 `/mcp`）接收 `POST` 并以 JSON 或 `text/event-stream` 流式返回的传输方式 |
| **MCP Tools** | MCP 工具能力 | 可由客户端传参调用的命名函数（如 `get_product`、`update_email`），对应后端执行查询或业务操作 |
| **MCP Resources** | MCP 资源能力 | 由 URI 标识的可读数据对象（文件、文档、数据库记录等），通过 `resources/read` 按 URI 获取 |
| **MCP Prompts** | MCP 提示词模板 | 服务端预定义的可参数化复用提示词模板，通过 `prompts/list` 与 `prompts/get` 暴露给客户端 |
| **`Mcp-Session-Id`** | MCP 会话标识头 | 早期/有状态 MCP 协议中用于关联传输会话状态的 HTTP 请求头，严禁单独充当身份认证凭据 |
| **`initialize` / `server/discover`** | 初始化握手 / 服务发现 | 区分 MCP 旧版有状态建连与新版无状态发现的核心 JSON-RPC 方法 |
| **Fail-Open Authentication** | 失败开放式认证 | 当认证头缺失、令牌校验抛异常或部分路由遗漏拦截时，系统默认放行而非拒绝的严重架构缺陷 |
| **OAuth 2.1 Resource Server** | OAuth 2.1 资源服务器 | 受 OAuth 2.1 访问令牌保护的 MCP 服务端，未认证时返回 `401` 并通过 `WWW-Authenticate` 指引元数据发现 |
| **Audience Validation (`aud`)** | 令牌受众校验 | 依据 RFC 8707 校验访问令牌中的 `aud` 声明是否严格指向本 MCP 服务端，防止跨服务令牌混用 |

---

## 一、什么是 MCP？从“AI 协议”回归“Web API”的安全本质

随着 AI 智能体（Agent）与编程助手迅速普及，不同网站与应用为了把自身业务能力开放给各类 AI 客户端，越来越多地部署了 **模型上下文协议（Model Context Protocol, MCP）服务端**。客户端接入 MCP 服务端后，可以动态发现它能执行哪些操作、能读取哪些数据。

然而，PortSwigger 官网专题一针见血地指出了评估 MCP 服务端时最核心的安全认知：**MCP 服务端本质上就是一个普通的 Web API**。尽管它最初是为 AI 助手设计的，但在网络层它照样接收来自任何 HTTP 客户端（如 `curl`、Python 脚本、Burp Repeater 或浏览器代码）的原始请求。换句话说：

- **AI 助手只是众多调用者之一**：没有任何网络机制能阻止外部调用方绕过 AI 聊天界面，直接构造 JSON-RPC 2.0 报文并填入任意参数发往 `/mcp` 端点。
- **叠加风险模型**：MCP 服务端既会继承传统 Web/API 全部经典漏洞（SQL 注入、路径穿越、越权访问、OAuth/JWT 配置缺陷），又因协议自身特性滋生出诸如“隐藏工具未鉴权”“错把 `Mcp-Session-Id` 当认证令牌”等新型协议级漏洞。

### 1.1 MCP 服务端暴露的三类核心能力

一个标准的 MCP 服务端通常对外提供三类核心能力（Capabilities），从安全视角看，每一类都等价于一组后端 API 端点：

1. **Tools（工具）**：可传参调用的命名函数（如 `list_products`、`get_product`、`update_email`），执行数据库查询或代用户触发业务状态变更。
2. **Resources（资源）**：通过 URI 寻址的只读数据源（如内部文档、配置文件或数据库记录），客户端借助 URI 读取内容。
3. **Prompts（提示词模板）**：服务端预置的可复用提示词模板，允许客户端填充参数后获取完整指令文本。

### 1.2 远程 MCP 的工作机制与版本演进

远程 MCP 服务端通常采用 **JSON-RPC 2.0 over HTTP**，将所有能力收敛在单一路径端点（最常见为 `/mcp`）。客户端通过 `POST` 提交 JSON-RPC 消息，并在 `Accept` 头同时声明支持 `application/json` 与 `text/event-stream`（服务端推送事件流 SSE）：

```http
POST /mcp HTTP/1.1
Host: mcp-demo.example.com
Content-Type: application/json
Accept: application/json, text/event-stream
Authorization: Bearer <oauth-access-token>
Mcp-Session-Id: 9f8a7c6b5d4e3f2a1b0c9d8e

{"jsonrpc":"2.0","id":3,"method":"tools/call","params":{"name":"get_product","arguments":{"productId":"1"}}}
```

在实际工程与授权安全评估中，需特别留意**新旧版本 MCP 协议在建连流程上的差异**：

- **旧版 / 有状态流式协议（目前广泛部署，含多数靶场环境）**：客户端必须先发送 `initialize` 请求进行能力协商。服务端响应中可返回供 AI 助手阅读的 `instructions` 字段，并在 HTTP 响应头下发 `Mcp-Session-Id`，要求客户端在后续所有请求中回传该会话头。
- **新版 / 无状态协议（Stateless Enforcement）**：最新版本强化了无状态设计，客户端可直接调用 `server/discover` 探知服务端元信息与能力，而不再强依赖服务端维持会话状态。

### 1.3 MCP 授权机制（Bearer Token 与 OAuth 2.1）

需要识别调用者身份的 MCP 服务端通常在 `Authorization` 请求头校验 **Bearer 令牌**：部分内部轻量服务接受静态 API Key，而标准互联网部署模式则让 MCP 服务端充当 **OAuth 2.1 资源服务器（Resource Server）**。

当受 OAuth 保护的 MCP 服务端收到缺少合法令牌的请求时，会返回 `401 Unauthorized` 并携带 `WWW-Authenticate` 响应头，指向遵循 **RFC 9728** 的受保护资源元数据地址（如 `/.well-known/oauth-protected-resource`）。客户端据此发现对应的授权服务器（Authorization Server），通过 OAuth 2.1 + PKCE 流程申请带有明确受众（`resource` / `aud`）绑定的访问令牌，再重新访问 `/mcp`。

```mermaid
sequenceDiagram
    participant C as "AI 宿主或 HTTP 客户端"
    participant M as "MCP 服务端（OAuth 2.1 资源服务器）"
    participant A as "OAuth 2.1 授权服务器"

    C->>M: "1. POST /mcp（未携带访问令牌）"
    M-->>C: "2. 401 Unauthorized + WWW-Authenticate（含 resource_metadata 地址）"
    C->>A: "3. 获取授权服务器元数据，完成 OAuth 2.1 + PKCE 认证并指定 resource"
    A-->>C: "4. 签发受众（aud）严格绑定至本 MCP 服务的 Bearer 访问令牌"
    C->>M: "5. POST /mcp method=initialize（携带 Authorization: Bearer）"
    M-->>C: "6. 返回 capabilities、serverInfo、instructions 与绑定主体的 Mcp-Session-Id"
    C->>M: "7. POST /mcp method=tools/list 或 tools/call（同时携带 Bearer 与 Session ID）"
    M-->>C: "8. 校验令牌、会话归属与工具级 Scope 后返回 JSON 或 SSE 结果"
```

---

## 二、MCP 服务端授权测试方法与工具层安全缺陷

### 2.1 如何直接审计与测试 MCP 服务端（Burp Suite 工作流）

与传统 RESTful API 把动作分散在 `/api/users`、`/api/orders/delete` 等不同路径下不同，MCP 和 **GraphQL** 一样采用**单端点 RPC 分发模式**（所有操作均发往 `POST /mcp`，靠请求体里的 `method` 与 `params.name` 区分具体业务）。因此，在授权安全评估中：

1. **先完成协议握手与能力测绘**：使用 Burp Suite Proxy 截获合法客户端流量，或直接在 Burp Repeater 中依次发送 `initialize`（或无状态版的 `server/discover`）、`tools/list`、`resources/list`、`resources/templates/list` 与 `prompts/list`，建立完整的服务端能力资产清单。
2. **把每个工具与资源当作独立 REST 接口审计**：逐项分析 `tools/list` 返回的 `inputSchema`（参数名称、类型、必填项）以及后端可能交互的数据库、文件系统与内部网络。

> [!TIP]
> **逆向与抓包实操技巧（PortSwigger 官方要点）**：在 Burp Repeater 或脚本中直接构造/重放发往 `/mcp` 的 HTTP 请求时，务必保留服务端要求的 `Content-Type: application/json` 与 `Accept: application/json, text/event-stream` 请求头，以及有状态模式下由 `initialize` 分配的 `Mcp-Session-Id` 头。若遗漏 `Accept` 中的 SSE 类型，许多严格遵循 Streamable HTTP 规范的框架会直接返回 `406 Not Acceptable`，导致请求根本进入不到业务分发逻辑。此外，在分析 Web 版 AI 客户端时，可通过 Chrome DevTools `Network` 面板观察前端是否直连 MCP 网关，或经由 BFF 代理转发 JSON-RPC 载荷。

### 2.2 MCP 工具中的经典 API 漏洞

与上一课 [31 Web LLM attacks](./31-llm-attacks.md) 中需要借助提示词注入“说服大模型去调用工具”不同，针对直接暴露的 MCP 服务端，**外部客户端根本不需要经过大模型，就能直接通过 `tools/call` 向任意工具发送任意 JSON 参数**。如果某个工具处理器的后端代码存在编码缺陷，例如：

- 将 `arguments.query` 或 `arguments.productId` 直接拼接进 SQL/NoSQL 语句；
- 将 `arguments.hostname` 或 `arguments.filename` 直接传给操作系统子进程或文件读取 API；
- `update_email` 或 `get_order` 未校验目标对象是否归属于当前令牌对应的用户主体（BOLA/IDOR）；

那么这些经典的 Web 服务端漏洞就会在 `tools/call` 入口被直接触发。

### 2.3 核心误区：隐藏工具不等于受限工具（Hidden tools are not restricted tools）

这是 MCP 架构中最具代表性的授权反模式之一。许多开发团队为了让普通用户的 AI 助手界面更简洁、或出于“避免 AI 误调管理员功能”的想法，会在处理 `tools/list` 时根据用户角色动态过滤工具列表——例如对普通用户只返回 `list_products` 和 `get_product`，而把 `delete_user`、`export_audit_logs` 或 `run_maintenance` 隐藏起来。

问题在于，开发者往往**忘记了在 `tools/call` 的执行入口重新检查调用者权限**！其隐含错误假设是：“客户端看不到这个工具名，自然就不会调用它。”这种 **以隐匿代安全（Security by Obscurity）** 的做法极其脆弱：

- 隐藏工具的名称可能通过 `initialize` 返回的 `instructions` 字段、报错堆栈、开源代码、前端打包 JS、文档或常见命名规律被外部获知；
- 一旦调用方直接向 `/mcp` 发送 `{"jsonrpc":"2.0","id":4,"method":"tools/call","params":{"name":"export_audit_logs","arguments":{}}}`，缺少入口 RBAC/Scope 复核的后端就会照单全收并直接执行高危操作。

**铁律**：`tools/list` 的过滤仅用于优化用户体验与减少模型上下文噪声；**真正的访问控制必须在 `tools/call` 处理器内部对当前已认证用户的角色与 Scope 实施强制复核**。

---

## 三、超越工具：Resources、Prompts 与 Server Information 的隐藏攻击面

安全审计绝不能只盯着 `tools/call`。MCP 协议的其余三个组成部分同样构成重要攻击面，且极易被开发团队忽视：

### 3.1 Resources（资源 URI 边界风险）

客户端可以通过 `resources/list` 枚举静态资源、通过 `resources/templates/list` 获取动态 URI 模板（如 `docs:///users/{userId}/{filename}`），再调用 `resources/read` 传入具体 `uri` 读取内容。典型风险包括：

- **路径穿越（Path Traversal）**：后端直接把 URI 路径段拼入服务器本地磁盘路径，未先解码并规范化 `../` 或校验根目录前缀；
- **隐藏资源未鉴权与跨租户越权（IDOR/BOLA）**：即便 `resources/list` 仅列出了当前用户的文档，若 `resources/read` 未验证 URI 归属当前认证主体，调用方直接替换 URI 中的用户 ID 或文档编号即可越权读取他人私有数据；
- **SSRF 风险**：若资源解析器支持 `http://` 或自定义远程拉取协议而缺乏目标白名单，攻击面会进一步演化为服务端请求伪造。

### 3.2 Prompts（提示词模板风险）

通过 `prompts/list` 与 `prompts/get`，客户端可以拉取服务端维护的标准化提示词模板并填入参数。其主要安全隐患在于：

- **内部逻辑与敏感提示泄露**：模板正文中若硬编码了内部数据库表名、隐藏工具名称、特权业务流程甚至测试密钥，任何可调用 `prompts/get` 的低权用户都能一键读取；
- **不安全的参数插值**：若模板生成过程涉及后端数据库查询或服务端模板引擎渲染（SSTI），未经校验的模板参数可能触发注入风险，或在注入给下游 AI 助手时造成间接提示词污染。

### 3.3 Server Information（服务元信息与 `instructions` 泄露）

在 `initialize` 握手响应或 `server/discover` 响应中，MCP 服务端会返回 `serverInfo`（名称、版本号）、`capabilities` 以及可选的 `instructions` 字段。`instructions` 原本用于指导 AI 助手如何编排和调用本服务，但在实际工程中，开发团队经常把**全量工具清单、隐藏管理员功能的使用前提、内部接口路径或系统架构说明**直接写进 `instructions`，反而为外部审计者提供了一份现成的内部测绘地图。

| MCP 暴露面 | 核心 JSON-RPC 方法 | 高频安全隐患 | 决定性防御策略 |
| :--- | :--- | :--- | :--- |
| **Tools（工具）** | `tools/list`、`tools/call` | 隐藏工具未鉴权、后端 SQLi/命令注入/IDOR、过度授权 | `tools/call` 强制校验角色/Scope 与对象归属、严格 Schema 校验与参数化查询 |
| **Resources（资源）** | `resources/list`、`resources/templates/list`、`resources/read` | URI 路径穿越、隐藏 URI 直接读取、跨租户越权、SSRF | 严格限制 URI 协议、先解码再规范化路径、前缀白名单 + 租户所有权硬校验 |
| **Prompts（模板）** | `prompts/list`、`prompts/get` | 泄露内部规则/隐藏工具名、参数插值注入 | 模板与敏感架构解耦、按权限隔离特权模板、严格校验模板参数格式 |
| **Server Info（元信息）** | `initialize`、`server/discover` | `instructions` 与报错信息泄露内部拓扑或隐藏端点 | 遵循最小披露原则裁剪 `instructions` 与版本号、统一脱敏错误响应 |

---

## 四、MCP 服务端认证与 OAuth 2.1 专项漏洞剖析

PortSwigger 官网专题将 MCP 认证缺陷单列为重点章节，因为 MCP 既涉及单端点 JSON-RPC 路由，又结合了有状态会话头与 OAuth 2.1 协议，极易在鉴权中间件实现上埋下致命漏洞。

### 4.1 失败开放式认证（Authentication that fails open）

**失败开放（Fail-Open）** 指认证校验在异常或边界条件下意外“放行请求”，而不是默认拒绝（Fail-Closed）。在 MCP 服务端中常见三种诱因：

1. **条件分支遗漏**：中间件仅在检测到请求包含 `Authorization` 头时才执行令牌验证；若客户端干脆**删掉 `Authorization` 头**，代码跳过验证分支直接放行并赋予默认或高权上下文。
2. **仅对握手端点鉴权**：只保护了 `initialize` 或 `tools/list`，却忘了对 `tools/call`、`resources/read` 或无状态端点应用统一的认证前置拦截器。
3. **异常捕获后继续执行**：验证 JWT 签名或拉取授权服务器 JWKS 公钥超时抛出异常时，`try / except` 块只记了一条日志却未中断请求处理流程。

### 4.2 误将 `Mcp-Session-Id` 用作身份认证凭据（Session IDs used for authentication）

这是 MCP 部署中极具迷惑性的高频缺陷。部分服务端在 `initialize` 阶段验证了用户的 Bearer 令牌并签发了一个 `Mcp-Session-Id`，随后在后续的 `tools/call` 请求中，**仅凭请求头里的 `Mcp-Session-Id` 就认为“该会话已经验证过身份”，不再校验 `Authorization` 令牌**。这种设计直接违反了 MCP 安全最佳实践规范，带来三重风险：

- **令牌吊销与过期失效**：即使 OAuth 访问令牌已过期或被吊销，只要旧 `Mcp-Session-Id` 仍有效，调用方就能持续操作；
- **会话固定与劫持**：若 `Mcp-Session-Id` 熵值不足、可预测或在日志/代理中泄露，第三方仅凭该头即可冒充原用户执行所有工具；
- **跨用户会话串用**：若服务端未将 `Mcp-Session-Id` 与当前令牌中的用户主体（`sub`）强绑定，低权用户可能借用他人的会话状态触发越权逻辑。

**正确工程实现**：`Mcp-Session-Id` 只能作为**传输层会话关联键**（且必须用加密级随机数生成器 CSPRNG 生成）。**每一个发往 `/mcp` 的 HTTP 请求都必须重新验证 `Authorization: Bearer` 令牌**，并强制核对 `session.bound_sub == token.sub`！

### 4.3 MCP 服务端中的 OAuth 2.1 漏洞

当 MCP 服务端作为 OAuth 2.1 资源服务器对接外部身份提供商时，以下经典与协议级缺陷尤为致命（与 [23 OAuth 2.0 authentication vulnerabilities](./23-oauth.md) 和 [24 JWT attacks](./24-jwt.md) 紧密衔接）：

- **缺失受众校验（Missing Audience Validation）**：未验证访问令牌中的 `aud` 声明是否严格等于本 MCP 服务器的规范资源 URI（RFC 8707）。若缺失此校验，原本签发给其他普通 API 的合法令牌可能被混用来调用高敏 MCP 服务（混淆代理 / 跨服务令牌滥用）。
- **令牌透传反模式（Token Passthrough）**：MCP 安全规范明令禁止服务端把客户端传来的 MCP 访问令牌原封不动地转发给下游第三方 API。MCP 服务端应仅接受受众为自己的令牌，调用下游服务时须通过规范的令牌交换（Token Exchange）或独立最小权限凭证完成。
- **元数据与动态客户端注册（DCR）配置缺陷**：授权服务器若未严格校对 `redirect_uri`、未强制要求 PKCE（`code_challenge`），或在解析客户端提交的 `jwks_uri` / 元数据 URL 时缺乏出站校验，会衍生出授权码劫持或 SSRF 风险。

下面的流程图归纳了符合纵深防御标准的 MCP 服务端请求校验管道（严格遵循失败关闭原则）：

```mermaid
flowchart TD
    R["收到 POST /mcp JSON-RPC 2.0 请求"] --> H{"校验 Content-Type、Accept 与 Origin 头"}
    H -->|"不合法"| E1["拒绝：返回 400 或 406 错误"]
    H -->|"通过"| A{"失败关闭认证：校验 Authorization Bearer 签名、exp、iss 与 aud"}
    A -->|"缺失或无效"| E2["拒绝：返回 401 + WWW-Authenticate 资源元数据指引"]
    A -->|"认证通过，提取 sub 与 scopes"| S{"有状态模式：校验 Mcp-Session-Id 存在且与当前 sub 绑定"}
    S -->|"无效或主体不匹配"| E3["拒绝：返回 403 会话绑定校验失败"]
    S -->|"校验通过"| D{"按 method 分发：tools/call、resources/read、prompts/get"}
    D --> P{"执行入口二次授权：校验工具 Scope、对象归属权与规范化 URI"}
    P -->|"权限不足或路径越界"| E4["拒绝：返回 JSON-RPC -32003 Forbidden"]
    P -->|"全部通过"| OK["执行最小权限后端业务并返回脱敏结果"]
```

> [!WARNING]
> **常见避坑指南**：
> 1. **绝不用 `Mcp-Session-Id` 代替身份认证**：每个请求都必须独立核验 Bearer 令牌并比对会话绑定主体。
> 2. **绝不把 `tools/list` 过滤当成权限控制**：隐藏工具不等于受限工具，`tools/call` 与 `resources/read` 内部必须独立复核 RBAC/Scope。
> 3. **防范本地/内网 HTTP MCP 服务的 DNS 重绑定**：运行在 `localhost` 或内网的 Streamable HTTP MCP 服务端，还必须严格校验 HTTP `Origin` 请求头（仅放行明确信任的来源）并优先仅绑定 `127.0.0.1`，防止恶意网页利用浏览器发起跨域/DNS 重绑定调用本地 MCP 工具。

---

## 五、本地可复现实验：安全 MCP 服务端 JSON-RPC 2.0 鉴权与资源边界网关（Python）

下面通过一份完整、无第三方依赖的 Python 3 教学程序 `secure_mcp_server_guard.py`，在本地完整演示一个严格遵循 **失败关闭认证、OAuth 受众校验、会话主体绑定、隐藏工具二次鉴权、资源 URI 防穿越与租户隔离** 的安全 MCP 服务端核心骨架：

```python
"""
本地防御教学实验：安全 MCP 服务端 JSON-RPC 2.0 鉴权与资源边界网关（无外部依赖）
演示核心原则：
1. 认证默认失败关闭（Fail-Closed）：每个请求均强制校验 Bearer 令牌与 OAuth 受众（aud）；
2. Mcp-Session-Id 仅用于传输会话关联，严禁替代认证，且强制与令牌主体（sub）绑定；
3. 隐藏工具 ≠ 受限工具：除 tools/list 视图裁剪外，tools/call 内部强制复核角色与 Scope；
4. resources/read 执行 URI 规范化、前缀白名单与租户隔离，防止路径穿越与越权读取。
"""
import posixpath
import secrets
from dataclasses import dataclass
from typing import Any, Dict, List, Optional, Set, Tuple
from urllib.parse import unquote, urlsplit

# 本 MCP 服务器的规范资源标识符（遵循 RFC 8707 OAuth Resource Indicators）
EXPECTED_AUDIENCE = "https://mcp-shop.example.com/mcp"
# 遵循 RFC 9728 §3.1 与 RFC 8615：well-known 路径必须插在域名与资源路径之间
RESOURCE_METADATA_URL = "https://mcp-shop.example.com/.well-known/oauth-protected-resource/mcp"

# 模拟经签名验证后的 OAuth 2.1 访问令牌载荷表（生产环境应校验 JWKS 签名、iss 与 exp）
VALID_TOKENS: Dict[str, Dict[str, Any]] = {
    "tok_alice_valid": {
        "sub": "user_alice",
        "aud": EXPECTED_AUDIENCE,
        "scopes": {"mcp:tools:read", "mcp:resources:read"},
        "expired": False,
    },
    "tok_admin_valid": {
        "sub": "user_admin",
        "aud": EXPECTED_AUDIENCE,
        "scopes": {"mcp:tools:read", "mcp:tools:admin", "mcp:resources:read"},
        "expired": False,
    },
    "tok_wrong_aud": {
        "sub": "user_alice",
        "aud": "https://other-api.example.com",  # 发给其他资源服务器的令牌，必须拒绝
        "scopes": {"mcp:tools:read", "mcp:tools:admin"},
        "expired": False,
    },
}

# 模拟工具注册表：明确区分每个工具所需最小 Scope
TOOL_REGISTRY: Dict[str, Dict[str, Any]] = {
    "get_product": {
        "description": "按商品编号查询公开商品摘要",
        "required_scope": "mcp:tools:read",
    },
    "export_audit_logs": {
        "description": "导出全站安全审计日志（管理员专属）",
        "required_scope": "mcp:tools:admin",
    },
}

# 模拟静态商品与受控文档资源库
PRODUCTS: Dict[str, str] = {"1": "机械键盘（库存充足）", "2": "USB-C 扩展坞（库存 12 件）"}
PUBLIC_DOCS: Dict[str, str] = {
    "/public/faq.md": "常见问题：支持 7 天无理由退换。",
    "/users/user_alice/invoice-01.txt": "Alice 专属账单 #01（受租户隔离保护）",
    "/users/user_bob/invoice-02.txt": "Bob 专属账单 #02（受租户隔离保护）",
}


@dataclass(frozen=True)
class AuthIdentity:
    sub: str
    scopes: Set[str]


class SecureMCPServer:
    """最小化可复现的安全 MCP JSON-RPC 2.0 服务端模型"""

    def __init__(self) -> None:
        # 会话映射表：session_id -> 绑定的认证主体 sub
        self.sessions: Dict[str, str] = {}

    def _authenticate_fail_closed(self, headers: Dict[str, str]) -> Tuple[Optional[AuthIdentity], Optional[str]]:
        """
        强制失败关闭（Fail-Closed）认证：
        任何缺失头、格式错误、未知令牌、过期或 aud 不匹配的情况均立即返回拒绝原因。
        """
        auth_header = headers.get("Authorization", "").strip()
        if not auth_header.startswith("Bearer "):
            return None, "401 Unauthorized: 缺少合法 Bearer 令牌（绝不因缺少认证头而放行）"

        token = auth_header[len("Bearer "):].strip()
        claims = VALID_TOKENS.get(token)
        if claims is None or claims.get("expired", True):
            return None, "401 Unauthorized: 令牌无效或已过期"

        # RFC 8707 / OAuth 2.1 受众校验：防止将其他系统的令牌误用于本 MCP 服务器
        if claims.get("aud") != EXPECTED_AUDIENCE:
            return None, f"401 Unauthorized: 令牌受众 aud='{claims.get('aud')}' 与本服务不匹配"

        return AuthIdentity(sub=claims["sub"], scopes=set(claims["scopes"])), None

    def handle_http_post(self, headers: Dict[str, str], payload: Dict[str, Any]) -> Dict[str, Any]:
        """处理发往 POST /mcp 的 JSON-RPC 2.0 请求"""
        req_id = payload.get("id")
        method = payload.get("method", "")
        params = payload.get("params") or {}

        # 第一步：校验客户端声明的 Accept 头，确保符合 Streamable HTTP 约定
        accept = headers.get("Accept", "")
        if "application/json" not in accept or "text/event-stream" not in accept:
            return {
                "http_status": 406,
                "error": "Not Acceptable: Accept 头必须同时包含 application/json 与 text/event-stream",
            }

        # 第二步：每个 JSON-RPC 方法均强制先通过失败关闭认证（绝不依赖 Mcp-Session-Id 代替认证）
        identity, auth_err = self._authenticate_fail_closed(headers)
        if auth_err is not None or identity is None:
            return {
                "http_status": 401,
                "www_authenticate": f'Bearer resource_metadata="{RESOURCE_METADATA_URL}"',
                "jsonrpc": "2.0",
                "id": req_id,
                "error": {"code": -32001, "message": auth_err},
            }

        # 第三步：初始化握手，签发高熵 CSPRNG 会话 ID 并绑定至当前认证主体 sub
        if method == "initialize":
            session_id = secrets.token_urlsafe(24)
            self.sessions[session_id] = identity.sub
            return {
                "http_status": 200,
                "headers": {"Mcp-Session-Id": session_id},
                "jsonrpc": "2.0",
                "id": req_id,
                "result": {
                    "serverInfo": {"name": "secure-shop-mcp", "version": "1.0.0"},
                    "capabilities": {"tools": {}, "resources": {}},
                    # 最小化 instructions：绝不泄露隐藏管理员工具名或内部架构细节
                    "instructions": "仅调用当前已授权的商品查询与文档读取能力。",
                },
            }

        # 第四步：非初始化请求必须携带合法 Mcp-Session-Id，且会话归属主体必须与当前令牌一致
        session_id = headers.get("Mcp-Session-Id", "")
        bound_sub = self.sessions.get(session_id)
        if bound_sub is None or bound_sub != identity.sub:
            return {
                "http_status": 403,
                "jsonrpc": "2.0",
                "id": req_id,
                "error": {"code": -32002, "message": "403 Forbidden: Mcp-Session-Id 无效或与当前令牌用户不匹配"},
            }

        # 第五步：按 JSON-RPC method 分发并逐项落实最小权限授权
        if method == "tools/list":
            visible_tools: List[Dict[str, str]] = [
                {"name": name, "description": meta["description"]}
                for name, meta in TOOL_REGISTRY.items()
                if meta["required_scope"] in identity.scopes
            ]
            return {"http_status": 200, "jsonrpc": "2.0", "id": req_id, "result": {"tools": visible_tools}}

        if method == "tools/call":
            return self._handle_tool_call(req_id, identity, params)

        if method == "resources/read":
            return self._handle_resource_read(req_id, identity, params)

        return {
            "http_status": 400,
            "jsonrpc": "2.0",
            "id": req_id,
            "error": {"code": -32601, "message": f"Method not found: {method}"},
        }

    def _handle_tool_call(self, req_id: Any, identity: AuthIdentity, params: Dict[str, Any]) -> Dict[str, Any]:
        """工具调用处理器：绝不假定“tools/list 隐藏了工具就安全”，强制二次校验 Scope"""
        tool_name = params.get("name", "")
        arguments = params.get("arguments") or {}

        meta = TOOL_REGISTRY.get(tool_name)
        if meta is None:
            return {"http_status": 404, "jsonrpc": "2.0", "id": req_id, "error": {"code": -32602, "message": "未知工具"}}

        # 关键防御：在执行入口强制校验工具所需的最小 Scope
        if meta["required_scope"] not in identity.scopes:
            return {
                "http_status": 403,
                "jsonrpc": "2.0",
                "id": req_id,
                "error": {
                    "code": -32003,
                    "message": f"403 Forbidden: 用户 '{identity.sub}' 缺少执行 '{tool_name}' 所需的权限 '{meta['required_scope']}'",
                },
            }

        if tool_name == "get_product":
            pid = str(arguments.get("productId", ""))
            if not pid.isdigit() or pid not in PRODUCTS:
                return {"http_status": 400, "jsonrpc": "2.0", "id": req_id, "error": {"code": -32602, "message": "非法商品编号"}}
            return {"http_status": 200, "jsonrpc": "2.0", "id": req_id, "result": {"content": PRODUCTS[pid]}}

        return {"http_status": 200, "jsonrpc": "2.0", "id": req_id, "result": {"content": "审计日志摘要已导出"}}

    def _handle_resource_read(self, req_id: Any, identity: AuthIdentity, params: Dict[str, Any]) -> Dict[str, Any]:
        """资源读取处理器：严格校验协议、规范化路径防穿越，并落实租户前缀隔离"""
        if "mcp:resources:read" not in identity.scopes:
            return {"http_status": 403, "jsonrpc": "2.0", "id": req_id, "error": {"code": -32003, "message": "缺少资源读取权限"}}

        raw_uri = str(params.get("uri", ""))
        parsed = urlsplit(raw_uri)
        if parsed.scheme != "docs" or parsed.netloc != "":
            return {"http_status": 400, "jsonrpc": "2.0", "id": req_id, "error": {"code": -32602, "message": "仅允许合法的 docs:// 内部资源 URI"}}

        # 先 URL 解码再规范化路径，消除 ../ 或 %2e%2e 穿越歧义
        normalized_path = posixpath.normpath(unquote(parsed.path))
        allowed_prefixes = ("/public/", f"/users/{identity.sub}/")
        if not normalized_path.startswith(allowed_prefixes):
            return {
                "http_status": 403,
                "jsonrpc": "2.0",
                "id": req_id,
                "error": {"code": -32003, "message": f"403 Forbidden: 拒绝跨目录或跨租户访问规范路径 '{normalized_path}'"},
            }

        content = PUBLIC_DOCS.get(normalized_path)
        if content is None:
            return {"http_status": 404, "jsonrpc": "2.0", "id": req_id, "error": {"code": -32004, "message": "资源不存在"}}
        return {"http_status": 200, "jsonrpc": "2.0", "id": req_id, "result": {"uri": raw_uri, "text": content}}


if __name__ == "__main__":
    server = SecureMCPServer()
    base_accept = "application/json, text/event-stream"

    # 案例 1：正常初始化并获取绑定至 user_alice 的会话 ID
    init_resp = server.handle_http_post(
        {"Accept": base_accept, "Authorization": "Bearer tok_alice_valid"},
        {"jsonrpc": "2.0", "id": 1, "method": "initialize", "params": {}},
    )
    alice_sid = init_resp["headers"]["Mcp-Session-Id"]
    print("[案例1-合法初始化] HTTP", init_resp["http_status"], "已绑定会话与最小说明:", init_resp["result"]["instructions"])

    # 案例 2：缺少 Bearer 令牌仅携带 Mcp-Session-Id（拦截“用 Session ID 代替认证”与失败开放）
    no_auth_resp = server.handle_http_post(
        {"Accept": base_accept, "Mcp-Session-Id": alice_sid},
        {"jsonrpc": "2.0", "id": 2, "method": "tools/call", "params": {"name": "get_product", "arguments": {"productId": "1"}}},
    )
    print("[案例2-仅凭 Session ID 调用拦截]", no_auth_resp["error"]["message"])

    # 案例 3：OAuth 受众（aud）不匹配的跨服务令牌被拒绝
    wrong_aud_resp = server.handle_http_post(
        {"Accept": base_accept, "Authorization": "Bearer tok_wrong_aud", "Mcp-Session-Id": alice_sid},
        {"jsonrpc": "2.0", "id": 3, "method": "tools/list", "params": {}},
    )
    print("[案例3-OAuth 受众校验拦截]", wrong_aud_resp["error"]["message"])

    # 案例 4：普通用户直接调用被 tools/list 隐藏的管理员工具（验证“隐藏不等于受限”）
    hidden_tool_resp = server.handle_http_post(
        {"Accept": base_accept, "Authorization": "Bearer tok_alice_valid", "Mcp-Session-Id": alice_sid},
        {"jsonrpc": "2.0", "id": 4, "method": "tools/call", "params": {"name": "export_audit_logs", "arguments": {}}},
    )
    print("[案例4-隐藏工具直接调用拦截]", hidden_tool_resp["error"]["message"])

    # 案例 5：resources/read 路径穿越企图越权读取其他租户资源
    traversal_resp = server.handle_http_post(
        {"Accept": base_accept, "Authorization": "Bearer tok_alice_valid", "Mcp-Session-Id": alice_sid},
        {"jsonrpc": "2.0", "id": 5, "method": "resources/read", "params": {"uri": "docs:///users/user_alice/../user_bob/invoice-02.txt"}},
    )
    print("[案例5-资源 URI 路径穿越拦截]", traversal_resp["error"]["message"])

    # 案例 6：普通用户合法调用授权工具与本人资源
    ok_tool = server.handle_http_post(
        {"Accept": base_accept, "Authorization": "Bearer tok_alice_valid", "Mcp-Session-Id": alice_sid},
        {"jsonrpc": "2.0", "id": 6, "method": "tools/call", "params": {"name": "get_product", "arguments": {"productId": "1"}}},
    )
    ok_res = server.handle_http_post(
        {"Accept": base_accept, "Authorization": "Bearer tok_alice_valid", "Mcp-Session-Id": alice_sid},
        {"jsonrpc": "2.0", "id": 7, "method": "resources/read", "params": {"uri": "docs:///users/user_alice/invoice-01.txt"}},
    )
    print("[案例6-合法工具与资源读取]", ok_tool["result"]["content"], "|", ok_res["result"]["text"])
```

在本地终端执行 `python3 secure_mcp_server_guard.py`，输出结果如下：

```text
[案例1-合法初始化] HTTP 200 已绑定会话与最小说明: 仅调用当前已授权的商品查询与文档读取能力。
[案例2-仅凭 Session ID 调用拦截] 401 Unauthorized: 缺少合法 Bearer 令牌（绝不因缺少认证头而放行）
[案例3-OAuth 受众校验拦截] 401 Unauthorized: 令牌受众 aud='https://other-api.example.com' 与本服务不匹配
[案例4-隐藏工具直接调用拦截] 403 Forbidden: 用户 'user_alice' 缺少执行 'export_audit_logs' 所需的权限 'mcp:tools:admin'
[案例5-资源 URI 路径穿越拦截] 403 Forbidden: 拒绝跨目录或跨租户访问规范路径 '/users/user_bob/invoice-02.txt'
[案例6-合法工具与资源读取] 机械键盘（库存充足） | Alice 专属账单 #01（受租户隔离保护）
```

这段不到 200 行的代码完整验证了 PortSwigger 专题的核心防御闭环：无论是删掉认证头企图利用会话 ID 蒙混过关（案例 2）、拿其他服务的 OAuth 令牌跨服调用（案例 3）、直接呼叫 `tools/list` 中被隐藏的管理工具（案例 4），还是通过 `../` 路径穿越跨租户读取文档资源（案例 5），全部在进入业务逻辑前被精确阻断。

---

## 六、MCP 服务端纵深防御清单与 Burp Suite 审计实践

### 6.1 生产环境 MCP 服务端安全加固清单

在将 MCP 服务端上线到公网或企业内网前，研发与安全团队应逐项落实以下六项加固要求：

1. **统一失败关闭鉴权（Fail-Closed）**：将认证中间件前置到 `/mcp` 入口的最外层，覆盖全部 JSON-RPC 方法；遇到缺失头、签名校验异常、过期令牌或网络故障一律返回 `401/403`。
2. **解耦会话与认证**：若使用有状态模式，使用高熵随机数签发 `Mcp-Session-Id` 并与令牌主体 `sub` 绑定，且每个请求仍强制重新校验 Bearer 令牌；优先考虑演进至无状态模式降低会话状态风险。
3. **执行入口细粒度授权**：在每个 `tools/call`、`resources/read`、`prompts/get` 处理器内独立校验调用者的最小权限 Scope 与业务对象归属权，彻底告别“隐藏即安全”。
4. **严格输入校验与资源隔离**：按 JSON Schema 强校验工具参数，内部查询使用参数化语句；对资源 URI 执行协议白名单、解码规范化与租户目录隔离。
5. **合规落地 OAuth 2.1**：严格校验 `iss`、`exp`、`aud`（RFC 8707）与加密签名，禁用令牌透传（Token Passthrough），为元数据/回调地址启用防 SSRF 与严格 `redirect_uri` 精确匹配。
6. **最小化元信息披露与流量保护**：精简 `instructions`、`serverInfo` 与错误消息中的内部细节；校验 `Origin` 头防 DNS 重绑定，并按用户与工具维度配置速率限制与审计日志。

### 6.2 结语：贯通 W.3 全系列 Web 安全知识图谱

作为 PortSwigger Web Security Academy 全 32 专题的收官之课，**MCP 服务端安全** 恰恰串联起了你在本课程学过的几乎全部核心知识：它的传输分发像 **GraphQL 单端点 RPC**，参数处理受制于 **SQLi / 命令注入 / 路径穿越 / SSRF / API 契约校验**，认证授权直接建立在 **OAuth 2.1 与 JWT** 之上，业务上下文又紧邻 **Web LLM 提示词与代理风险**。当你剥开“新兴 AI 协议”的外壳，用扎实的 HTTP 协议分析、抓包调试与确定性纵深防御思维审视它时，一切新型攻击面都将清晰透明、有章可循。

> [!TIP]
> **逆向视角衔接**：在授权测试或日常排查 AI IDE / Web 智能体集成问题时，可以将客户端配置指向本地 **Burp Suite** 代理，在 `HTTP history` 中按 `/mcp` 路径与 JSON-RPC `method` 字段过滤流量。养成逐条核对四个要素的习惯：**`Authorization` 令牌受众与权限、`Mcp-Session-Id` 与主体绑定、`tools/call` 与 `resources/read` 实测越权边界、`instructions` 与异常响应的信息披露程度**。

---

## 课后动手小练习

### 练习 1：授权缺陷分析——为何“按角色过滤 `tools/list`”不能替代权限校验？

某团队开发了一个电商 MCP 服务端，普通买家调用 `tools/list` 时仅返回 `get_product` 与 `get_my_orders`；管理员调用 `tools/list` 时额外返回 `issue_refund`。但在 `tools/call` 路由代码中，服务端直接按 `params.name` 查表执行对应函数而未校验当前令牌角色。请说明该设计的安全隐患与最小改动修复方案。

<details>
<summary>点击查看参考答案与解析</summary>

**安全隐患**：这就是典型的 **“隐藏工具不等于受限工具”（Hidden tools are not restricted tools）** 漏洞。MCP 服务端是开放的 JSON-RPC 2.0 Web API，任何 HTTP 客户端都可以直接向 `/mcp` 发送 `{"jsonrpc":"2.0","id":1,"method":"tools/call","params":{"name":"issue_refund","arguments":{...}}}`。只要 `issue_refund` 名称通过文档、`instructions`、前端代码或猜测被获知，普通买家即可直接越权触发退款操作。

**修复方案**：在 `tools/call` 执行分发前，根据工具注册表声明的最小所需权限（如 `required_scope = "mcp:refund:write"` 或 `role == "admin"`），对当前已认证令牌的权限声明执行强制复核；不满足则立即返回 `403 Forbidden`（JSON-RPC `-32003`），绝不依赖 `tools/list` 的展示隐藏。

</details>

### 练习 2：协议鉴权排查——诊断 `Mcp-Session-Id` 的错误用法

请审计下面这段简化版 MCP 服务端鉴权伪代码，指出其中的两处严重认证缺陷：

```python
def handle_mcp_request(headers, body):
    # 若客户端带了已存在的 Mcp-Session-Id，则直接信任该会话对应的用户
    sid = headers.get("Mcp-Session-Id")
    if sid and sid in ACTIVE_SESSIONS:
        user = ACTIVE_SESSIONS[sid]
        return dispatch_rpc(user, body)

    # 若请求包含 Authorization 头，则验证令牌
    if "Authorization" in headers:
        user = verify_bearer_token(headers["Authorization"])
        if not user:
            return {"status": 401, "error": "Invalid token"}
        return dispatch_rpc(user, body)

    # 未携带任何认证信息时以默认访客身份继续处理
    return dispatch_rpc(DEFAULT_GUEST_USER, body)
```

<details>
<summary>点击查看参考答案与解析</summary>

存在两处经典 MCP 认证漏洞：
1. **误用 `Mcp-Session-Id` 充当独立身份认证凭据**：代码看到合法的 `Mcp-Session-Id` 就直接跳过 `Authorization` 令牌校验并分派请求。一旦会话 ID 泄露、被固定或原 OAuth 令牌已被吊销/过期，攻击者仍可持续冒充原用户执行工具调用。
2. **失败开放式认证（Authentication that fails open）**：当请求既不带 `Mcp-Session-Id` 也不带 `Authorization` 头时，代码没有拒绝请求，反而落入 `DEFAULT_GUEST_USER` 分支放行执行，极易引发未授权访问。

**正确修法**：默认采取**失败关闭（Fail-Closed）**策略——每个请求必须先强制通过 `Authorization: Bearer` 令牌验证（含签名、过期时间与 `aud` 受众校验），否则直接返回 `401 Unauthorized`；若需使用 `Mcp-Session-Id`，仅将其用于传输状态关联，且必须额外断言 `ACTIVE_SESSIONS[sid] == current_token_user.sub`。

</details>

### 练习 3：资源安全加固——修复 `resources/read` 的 URI 校验逻辑

某 MCP 服务端暴露了文档读取资源模板 `docs:///reports/{tenant}/{file}`，后端处理器直接执行 `open("/var/data/reports/" + uri.split("/reports/")[1])`。请指出其潜在风险，并列出完整的安全加固步骤。

<details>
<summary>点击查看参考答案与解析</summary>

**潜在风险**：
1. **路径穿越（Path Traversal）**：未解码和规范化 `../` 或编码变体（`%2e%2e%2f`），可跳出 `/var/data/reports/` 目录读取宿主机敏感文件；
2. **跨租户越权（IDOR/BOLA）**：未核对 URI 中的 `{tenant}` 是否与当前认证令牌所属租户一致，可跨租户读取其他企业的报表；
3. **缺少 URI 协议与格式校验**：直接按字符串 `split` 截取容易受构造畸形 URI 的解析歧义影响。

**完整加固步骤**：
1. 使用标准 URL 解析器校验 `scheme == "docs"` 且 `netloc == ""`；
2. 先 URL 解码，再用 `os.path.realpath` 或 `posixpath.normpath` 规范化目标路径；
3. 强制核验规范化后的绝对路径严格位于 `/var/data/reports/{current_user_tenant}/` 前缀之下（防止目录穿越与跨租户访问）；
4. 仅打开只读普通文件（拒绝符号链接逃逸），并将异常统一转化为脱敏的 `403`/`404` JSON-RPC 错误。

</details>

<!-- NEXT_STEP_NAV_START -->
---

> ⬅️ 上一课：[Web 大语言模型安全与集成防御架构](./31-llm-attacks.md) ｜ 📖 [本课目录](./README.md) ｜ ➡️ 下一站：[返回总学习路线向导](../../LEARNING-PATH.md)

> [!TIP]
> **🧭 🏆 恭喜通关【Web / JavaScript 逆向与 Web 安全支线】全部 61 课！**
>
> - **返回总学习路线向导**：[查看完整路线图或切回二进制主线阶段 1](../../LEARNING-PATH.md)
