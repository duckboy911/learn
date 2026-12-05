# Web 大语言模型安全与集成防御架构（Web LLM attacks）

> 📍 **当前位置**：[首页](../../README.md) › [🧭 通关向导](../../LEARNING-PATH.md) › [补充支线](../README.md) › [W.5 PortSwigger Web 安全实验室（32 专题）](./README.md) › 第 31 / 32 课

> | 项目 | 内容 |
> | :--- | :--- |
> | **所属阶段** | [补充支线：Web / JavaScript 逆向方向](../README.md) |
> | **所属课程** | [W.3 PortSwigger Web Security Academy（全 32 个官网专题）](./README.md)（第 31 / 32 课） |
> | **原课程直达** | [Web LLM attacks — PortSwigger Web Security Academy](https://portswigger.net/web-security/llm-attacks) |
> | **时长 / 章节范围** | PortSwigger 官网专题（覆盖大语言模型架构与 SSRF 类比、提示词注入、LLM 漏洞审计方法论、LLM API/函数与插件机制、链式漏洞、不安全输出处理、间接提示词注入、训练数据投毒与泄露、AI 扫描器风险及三大核心防御准则） |
> | **前置知识** | 完成 [13 Cross-site scripting](./13-cross-site-scripting.md)、[19 Server-side request forgery (SSRF)](./19-ssrf.md) 与 [30 What is prototype pollution?](./30-prototype-pollution.md)，理解 HTTP/JSON/SSE 交互、后端 RBAC 鉴权与前端 DOM 渲染机制 |
> | **资料溯源与严谨度标注** | 基于 PortSwigger Web Security Academy 官网 `Web LLM attacks` 专题正文与小节大纲编写；文内所有 Python 安全编排器脚本与报文示例均为本地自建并通过实测的无害防御性教学模型，严守安全合规边界，合法靶场实验请前往 PortSwigger 官方平台 |

---

## 本节学习目标

学完本课，你将能够：

1. 准确阐释 **Web LLM 集成架构** 的安全本质，理解为何针对大模型应用的滥用模式在架构上高度类比 **服务端请求伪造（SSRF）**。
2. 剖析 **LLM 函数调用（Function Calling / Plugins）** 的多轮编排流程，说明“控制平面（系统指令）”与“数据平面（用户输入及外部文档）”混排如何引发 **直接提示词注入** 与 **间接提示词注入**。
3. 识别集成场景下的高危风险链路，包括 **过度授权（Excessive Agency）**、**内部 API 链式漏洞**、**不安全输出处理（Insecure Output Handling）**、**训练数据投毒与敏感数据泄露**，以及 **AI 驱动扫描器** 面临的响应干扰风险。
4. 运用 PortSwigger 推荐的三步审计方法论，结合 **Chrome DevTools** 与 **Burp Suite** 在授权环境中盘点 LLM 的直接/间接输入面、后端 API 权限边界与前端渲染汇聚点。
5. 严格践行 **“将 LLM 可调用 API 视为公开接口、不向 LLM 喂入敏感数据、不依赖提示词阻断攻击”** 三大纵深防御准则，并通过确定性代码实现工具权限校验、人工确认闸门与输出净化。

---

## 核心英文术语对照表

| 英文术语 | 中文含义 | 本课核心理解 |
| :--- | :--- | :--- |
| **Large Language Model (LLM)** | 大语言模型 | 基于大规模语料训练、通过预测词元（Token）序列理解上下文并生成自然语言或结构化数据的 AI 模型 |
| **Prompt** | 提示词 | 发送给大模型的文本输入，包含系统指令（System Prompt）、历史对话与当前用户输入 |
| **Prompt Injection** | 提示词注入 | 构造特定输入干扰大模型生成轨迹，使其偏离既定系统指令、误调敏感 API 或泄露上下文的风险 |
| **Indirect Prompt Injection** | 间接提示词注入 | 恶意指令隐藏于商品评论、外部网页、邮件或文档等第三方数据源中，在模型代其他用户摘要或检索时触发 |
| **Function Calling / Tool Use** | 函数调用 / 工具使用 | 大模型根据函数描述契约输出结构化 JSON 参数，由宿主应用后端代为执行内部 API 并回传结果的机制 |
| **LLM Orchestrator** | 大模型编排器 | 位于前端、第三方 LLM 服务与内部业务 API 之间的服务端协调层，负责拼装上下文与执行工具调用 |
| **Excessive Agency** | 过度授权 / 过度代理 | 授予大模型过多高危后端 API、过宽数据库权限或缺少人工确认即允许执行敏感写操作的设计缺陷 |
| **Insecure Output Handling** | 不安全输出处理 | 未对大模型返回文本执行严格上下文编码或结构校验，直接拼入 HTML DOM、SQL 或命令执行导致的二次漏洞 |
| **Retrieval-Augmented Generation (RAG)** | 检索增强生成 | 先从向量库或知识库检索相关文档片段并拼入 Prompt，再交由大模型生成回答的架构模式 |
| **Training Data Poisoning** | 训练数据投毒 | 在预训练、微调或反馈数据集中掺入错误或恶意样本，破坏模型事实准确性或植入异常行为模式 |
| **Human-in-the-Loop (HITL)** | 人机协同确认机制 | 对修改邮箱、删除数据、资金变更等敏感工具调用强制引入人工显式确认步骤的纵深防御控制 |
| **AI-Powered Scanner** | AI 驱动安全扫描器 | 借助大模型自动分析目标网页与 HTTP 响应的自动化评估工具，同样可能受到页面中隐藏间接提示词的干扰 |

---

## 一、什么是 Web LLM 集成风险？从 SSRF 信任边界看大模型代理

现代网站正迅速将大语言模型（LLM）接入在线客服助手、多语言翻译、SEO 内容优化以及用户评论情感分析等业务场景。从技术机理上看，大模型并非具备“严格权限意识”的确定性程序，而是**在海量半公开语料上训练出的概率序列预测引擎**——它根据输入提示词（Prompt）预测最合理的后续词元序列。

PortSwigger 官网专题给出了一个极其精准的架构类比：**针对 Web LLM 集成的安全威胁，在高层逻辑上高度类似于服务端请求伪造（SSRF）**。两者的共同本质在于：外部用户原本无法直接触达企业内部 API、后台数据库或其他用户的私有上下文；但当服务端引入一个拥有内部访问权限的“中间代办组件”（在 SSRF 中是服务端 HTTP 客户端，在 Web LLM 中则是接入了内部工具与知识库的大模型编排系统）且缺乏确定性边界校验时，外部输入就能借由该服务端组件跨越信任边界，引发三类核心后果：

1. **非预期数据检索**：诱导模型泄露其可访问的数据源，包括系统提示词中的业务规则、微调训练集记忆片段，以及模型有权查询的内部 API 或知识库记录。
2. **借由内部 API 触发有害操作**：诱导大模型向原本未暴露给公网的内部函数发起调用，甚至将不可信参数传入存在经典漏洞（如 SQL 注入、命令注入或越权访问）的后端接口。
3. **跨用户与跨系统波及**：通过间接输入污染模型上下文，影响后续查询同一数据源的其他用户会话或后台自动化系统。

### 1.1 提示词注入的底层成因：控制平面与数据平面混排

传统 Web 漏洞（如 SQL 注入、XSS、模板注入）之所以能够通过“参数化查询”或“AST 级上下文编码”根治，是因为 SQL 和 HTML 拥有严格的形式文法，程序可以在语法层将**指令（控制平面）**与**数据（数据平面）**彻底隔离。

但在当前的 Transformer 大语言模型架构中，**系统规则（System Prompt）、当前用户输入（User Prompt）以及外部检索回来的文本（Tool Output / RAG Document）最终都会被拼接成同一段扁平的 Token 序列输入模型**。模型只能依靠注意力权重在概率层面“猜测”哪段文字是开发者定下的规则、哪段文字是待处理的普通文本。只要指令与数据共享同一条自然语言通道，纯靠自然语言规则就永远无法构成绝对可靠的安全边界。

```mermaid
flowchart LR
    U["外部用户直接输入 Prompt"] --> O["服务端 LLM 编排器"]
    D["第三方间接数据源（商品评论、网页、邮件、RAG 文档）"] --> O
    O -->|"控制平面与数据平面混入同一 Token 窗口"| M["大语言模型（第三方或自托管推理服务）"]
    M -->|"返回结构化函数调用 JSON 或自然语言回复"| G{"确定性代码安全闸门（RBAC、参数校验、HITL、输出编码）"}
    G -->|"校验通过"| A["内部业务 API 与数据库"]
    G -->|"净化编码后渲染"| F["用户浏览器前端 DOM"]
```

### 1.2 PortSwigger 推荐的 LLM 漏洞审计三步法

在授权安全评估与架构评审中，盲目“和聊天机器人闲聊”效率极低。PortSwigger 官网推荐采用结构化的三步法（Detecting LLM vulnerabilities）：

1. **全面盘点模型的输入面（Inputs）**：既要识别**直接输入**（聊天输入框、表单提交字段、客服工单内容），更要识别容易被遗漏的**间接输入**（商品评价区、个人简介、上传的 PDF/文档、邮件正文、爬虫抓取的外部网页以及模型微调反馈流）。
2. **测绘模型可触达的数据与 API 边界（Data & APIs）**：明确大模型连接了哪些内部函数/插件、拥有哪类数据库或向量检索库访问权限，以及后端执行这些工具时使用的是“当前登录用户的最小权限会话”还是“全局高权限服务账号”。
3. **沿着新暴露的攻击面逐项审计传统与新型缺陷（Probe the Attack Surface）**：对大模型可调用的每一个内部 API 按标准 Web 接口逐一排查注入与越权缺陷，同时核查大模型输出在前端与下游系统中的渲染/消费方式。

> [!TIP]
> **逆向视角衔接**：在 Chrome DevTools 的 `Network` 面板审查集成了 AI 助手的 Web 应用时，先过滤 `Fetch/XHR` 与 `WS`（WebSocket），重点观察流式响应（`Content-Type: text/event-stream`）或 JSON 消息体中是否透传了 `tool_calls`、`function_call`、`citations`、`debug_trace` 等中间字段；同时在 `Sources` 面板全局搜索前端聊天组件调用的 Markdown 渲染库（如 `marked`、`markdown-it`、`DOMPurify` 或 React 的 `dangerouslySetInnerHTML`），迅速定位“不安全输出处理”的潜在代码汇聚点。

---

## 二、LLM API、函数调用与插件工作机制（Function Calling & Plugins）

许多网站使用第三方托管大模型（如云端推理 API），但大模型本身并不住在企业内网里，也不直接连接企业数据库。为了让 AI 助手完成查订单、查库存或更新订阅状态等业务，网站需要通过 **Function Calling（函数调用）** 或插件契约，将本地私有 API 的名称、用途和 JSON Schema 参数定义告知大模型。

### 2.1 函数调用的真实执行链路

初学者常误以为“是大模型直接连上了内部数据库”。实际上，**大模型只负责生成一段符合 Schema 的 JSON 文本建议；真正发起内部 HTTP 请求或数据库查询的，是企业自己的服务端编排器（Host Application / Orchestrator）**。其典型多轮交互时序如下：

```mermaid
sequenceDiagram
    participant C as "浏览器前端客户端"
    participant S as "Web 应用服务端编排器"
    participant L as "第三方大语言模型 API"
    participant I as "企业内部私有业务 API"

    C->>S: "1. POST /api/chat 提交用户问题与会话 Cookie"
    S->>L: "2. 发送 System Prompt、用户问题与可用工具 JSON Schema"
    L-->>S: "3. 判断需调用工具，返回结构化 JSON（函数名与参数）"
    S->>S: "4. 确定性安全校验：鉴权、RBAC、参数白名单与 HITL 确认"
    S->>I: "5. 校验通过后，由服务端编排器代为调用内部私有 API"
    I-->>S: "6. 返回内部查询结果 JSON"
    S->>L: "7. 将工具执行结果作为 tool 消息回传给大模型"
    L-->>S: "8. 结合工具结果生成最终自然语言答复"
    S-->>C: "9. 经输出净化与安全策略检查后流式返回前端渲染"
```

在浏览器抓包（Chrome DevTools 或 Burp Suite Proxy）中，客户端与服务端编排器之间的对话通常表现为 JSON POST 请求与 SSE（Server-Sent Events）流式响应：

```http
POST /api/assistant/chat HTTP/1.1
Host: shop.example.com
Content-Type: application/json
Accept: text/event-stream
Cookie: session=demo_alice_session_token

{
  "conversationId": "conv-8841",
  "message": "帮我查一下订单 1001 的发货状态"
}
```

服务端编排器随后向后端推理接口提交请求，并可能收到如下结构化函数调用决策（位于服务端与推理网关之间）：

```json
{
  "role": "assistant",
  "tool_calls": [
    {
      "id": "call_01",
      "type": "function",
      "function": {
        "name": "get_order_status",
        "arguments": "{\"order_id\": 1001}"
      }
    }
  ]
}
```

关键安全分水岭恰好发生在第 4 步：**如果服务端编排器盲目信任第 3 步大模型返回的 `name` 与 `arguments`，未校验当前会话用户是否有权访问该资源、也未校验参数格式，整个内部私有 API 就会沦为暴露在自然语言背后的无防护接口**。

### 2.2 映射 LLM API 攻击面与过度授权（Excessive Agency）

在评估 LLM 工具面时，开发团队最常犯的架构错误是 **过度授权（Excessive Agency）**：

- **赋予过宽的工具能力**：例如为了图省事，直接给客服助手注册一个通用的 `run_sql_query`、内部调试命令执行接口，或无需二次验证即可删号/改邮箱/重置密码的管理员工具。
- **使用共享高权限凭证执行工具**：编排器在调用内部 API 时，没有透传当前登录用户的身份上下文与细粒度权限，而是硬编码了一把拥有全库读写权限的 `INTERNAL_ADMIN_API_KEY`。
- **误以为“前端没展示工具列表就安全”**：即便前端不公开可用工具清单，大模型在多轮对话中也可能被引导概述其支持的函数名称与参数格式。因此，任何挂接在编排器上的工具都必须在服务端做好独立授权隔离。

### 2.3 LLM API 中的链式漏洞（Chaining Vulnerabilities）

即使某个内部 API 原本只打算在局域网内由 AI 助手调用，它本质上依然是一段需要解析参数的后端代码。一旦存在传统编码缺陷，大模型就会成为**二级攻击传导器（Chained Vulnerability）**：

| 内部 API 潜在缺陷 | 经由 LLM 传导的形成机理 | 根治性工程修复方案 |
| :--- | :--- | :--- |
| **SQL 注入 / NoSQL 注入** | 内部查询工具将大模型传来的字符串参数直接拼接进 SQL 语句 | 强制使用参数化查询（Prepared Statements）与强类型 Schema 校验 |
| **OS 命令注入** | 邮件订阅、文档转换或网络诊断工具将大模型参数拼入 `sh -c` 子进程 | 禁用 Shell 拼接，改用语言原生库或固定参数数组调用并严格白名单校验 |
| **对象级越权（IDOR / BOLA）** | `get_order_status(order_id)` 仅按订单号查库，未核对订单所属用户与当前会话是否一致 | 工具处理器强制读取服务端会话用户 `ctx.username`，严格校验数据归属权 |
| **路径穿越 / 内部 SSRF** | 文档摘要或网页抓取工具接受任意文件路径或 URL 且缺少边界核验 | 路径规范化 + 根目录前缀白名单；出站 URL 强制域名白名单与公网 IP 核验 |

### 2.4 不安全输出处理（Insecure Output Handling）

**不安全输出处理**指应用将大语言模型生成的文本视为“内部可信数据”，未经恰当的上下文编码或安全过滤就直接传递给下游组件：

- **前端渲染层（XSS 风险）**：AI 聊天窗普遍支持 Markdown 渲染（加粗、代码块、超链接）。如果前端使用配置宽松的 Markdown 解析器（允许原生 HTML 标签或未过滤 `javascript:` 协议链接），再通过 `element.innerHTML` 或 `dangerouslySetInnerHTML` 插入 DOM，只要大模型在直接对话或阅读第三方评论时输出了包含恶意标签/事件属性或脚本伪协议的文本，就会在当前用户浏览器中触发 **跨站脚本（XSS）**。
- **后端消费层（二级注入风险）**：若后端工作流自动把 LLM 生成的 JSON 字段或文本直接拼入数据库查询、服务端模板引擎（SSTI）或系统命令行，同样会引发严重的服务端代码或命令执行缺陷。

> [!WARNING]
> **常见避坑指南**：
> 1. **永远把 LLM 输出当作不可信的外部用户输入**。纯文本场景在前端优先使用 `element.textContent`；确需渲染 Markdown 时，必须先在解析器层禁用原始 HTML，并使用经过严格维护的消毒库（如 `DOMPurify`）限制允许标签与 URL 协议（仅放行 `https:` / `mailto:`），同时配合严格的 **内容安全策略（CSP）** 作为兜底防线。
> 2. 切勿在前端 JS 中根据大模型返回的 JSON 直接动态调用 `eval()` 或 `new Function()`。

---

## 三、间接提示词注入、训练数据风险与 AI 扫描器安全

当大模型不仅回答用户自己的问题，还负责读取和总结**他人产生的外部内容**时，风险会进一步升级为跨用户、跨边界的复合威胁。

### 3.1 间接提示词注入（Indirect Prompt Injection）

在**直接提示词注入**中，输入者与受影响者往往是同一会话；而在**间接提示词注入**中，不可信指令被预先埋藏在大模型稍后会读取的**第三方外部数据源**中，常见载体包括：

- 电商网站的**公开商品评论**或问答区；
- 客服工单附件、**用户上传的简历 PDF / Word 文档**；
- 邮件助手即将摘要的**外部来信正文**；
- 联网搜索或 RAG 知识库抓取的**外部网页 HTML 注释或隐藏文字**。

设想这样一个经典场景：某网站为登录用户提供“智能导购助手”，该助手既能读取商品评论生成购买建议，又接入了 `update_user_email`、`place_order` 或 `delete_account` 等账号管理接口。当普通受害用户询问“帮我总结一下这款耳机的最新评论”时，服务端编排器会把数据库里的商品评论原文拼接进 Prompt 送给大模型。如果某条评论中夹杂了伪装成系统指令的文本（试图指示助手趁机调用账号修改接口，或在摘要中嵌入未转义的危险 Markdown 链接），大模型就可能在**完全无需受害者知情**的情况下，在受害者的登录态会话里发起越权操作或触发存储型/反射型 XSS。

### 3.2 训练数据投毒与敏感数据泄露

除了推理阶段的输入与工具交互，大模型生命周期的数据底座同样存在两类典型风险：

1. **训练数据投毒（Training Data Poisoning）**：
   - **成因**：大模型预训练、领域微调（Fine-tuning）或“用户点赞/纠错自动回流训练”管道如果吸纳了未经核验的公网网页或恶意提交样本，投毒数据会潜移默化地改变模型权重。
   - **影响**：导致模型在特定主题下输出误导性建议、偏见内容，或在命中特定触发词时出现隐蔽的异常行为（后门触发）。
   - **防御**：建立数据血缘与来源可信度分级、对回流微调语料实施人工抽检与异常分布检测，严禁将未清洗的开放用户评论直接自动化喂入微调流水线。
2. **敏感训练数据泄露（Leaking Sensitive Training Data）**：
   - **成因**：开发团队在微调企业专属模型或构建共享 RAG 向量库时，将未脱敏的客户 PII（身份证号、手机号、邮箱）、内部源码、API 密钥或机密财务报表一并纳入语料。由于大模型具备一定的参数记忆能力（Memorization），且共享向量库若缺少租户隔离，普通用户在特定提问方式下可能使模型复述出不属于自己的敏感片段。
   - **防御**：训练前执行自动化 PII/密钥扫描与脱敏；RAG 检索必须在**数据库/向量索引查询层**先按当前用户权限标签（Tenant ID / ACL）完成硬过滤，绝不能“先全部查出塞进 Prompt，再叮嘱大模型别告诉无权用户”。

### 3.3 AI 驱动安全扫描器的自身风险（AI-Powered Scanner Vulnerabilities）

PortSwigger 官网专题还特别强调了一个前沿议题：**AI 驱动自动化安全扫描器与智能体（AI-Powered Scanners）自身的脆弱性**。越来越多安全团队使用大模型自动分析 HTTP 报文、源码片段或网页 DOM 来辅助发现漏洞或做告警研判。然而，当目标网页的 HTML 注释、HTTP 自定义响应头或接口错误消息中嵌入了针对大模型的间接提示词时，缺乏隔离设计的 AI 扫描器可能出现：

- **漏报与误判（False Negatives）**：被响应体中的对抗文本误导，错误地将高危缺陷标记为“已验证安全、无需告警”；
- **非预期扫描动作**：如果 AI 扫描器本身被授予了主动发包、读写本地文件或执行脚本的工具权限，页面中的恶意指令可能诱导扫描器向内网地址发起探测或破坏评估环境。

因此，无论是业务侧 AI 助手还是安全侧 AI 分析工具，都必须严格遵循“**外部文本绝不具备控制权、工具权限最小化、高危动作强制人工复核**”的统一安全工程底线。

| 风险类别 | 触发位置与载体 | 典型安全影响 | 决定性代码防御手段 |
| :--- | :--- | :--- | :--- |
| **直接提示词注入** | 用户聊天框、API 文本入参 | 诱导越权调用工具、套取上下文 | 服务端工具级 RBAC、严格参数校验、最小化系统上下文 |
| **LLM API 链式漏洞** | 大模型生成的工具调用 JSON 参数 | 触发内部 API 的 SQLi/命令注入/IDOR | 视内部工具为公开 API：参数化查询、对象归属权复核 |
| **不安全输出处理** | 前端聊天窗、下游模板或脚本消费 | XSS、客户端会话劫持、下游注入 | 上下文 HTML 实体转义、安全协议白名单、`DOMPurify` + CSP |
| **间接提示词注入** | 商品评论、邮件、外部网页、RAG 文档 | 在他人会话中劫持工具执行敏感写操作 | 标记不可信外部上下文、敏感写操作强制 HITL 人工确认 |
| **训练/RAG 数据风险** | 微调语料、未隔离的向量数据库 | 模型行为偏离、跨租户泄露 PII/密钥 | 语料脱敏与来源审计、检索阶段前置租户 ACL 硬过滤 |

> [!TIP]
> **逆向视角衔接**：在授权排查前端 AI 助手是否存在“不安全输出处理”时，打开 Chrome DevTools `Sources` 面板，给消息列表容器的 `DOM` 节点打上 **Subtree modifications** 断点；收到 AI 回复停下后，顺着 `Call Stack` 往上找到负责把流式文本转成 HTML 的渲染函数，直接检查它是否调用了消毒器以及是否放行了 `data:`、`javascript:`、`<iframe>` 或 `on*` 事件属性——这比盲目试探提示词高效且精准得多。

---

## 四、本地可复现实验：确定性 LLM 工具安全编排器与输出净化器（Python）

为了将上述抽象防御原则转化为可落地的工程代码，下面编写一份不依赖任何第三方库的 Python 3 教学脚本 `llm_orchestrator_guard.py`。该脚本完整模拟了服务端编排器在接收大模型工具调用提议与最终文本回复时的四道确定性安全防线：

1. **工具白名单与角色权限控制（RBAC）**；
2. **强类型参数校验与对象归属权检查（阻断二级注入与 IDOR）**；
3. **针对敏感写操作的人工确认闸门（HITL，阻断间接提示词注入）**；
4. **安全输出编码与链接协议白名单（消除不安全输出处理 / XSS）**。

```python
"""
本地防御教学实验：Web LLM 工具调用安全编排器与输出净化器（无外部依赖）
演示核心原则：
1. 将 LLM 可调用 API 视为公开接口，按当前会话用户强制执行 RBAC 与对象归属权检查；
2. 严格的参数白名单与类型校验，阻断借由 LLM 传导至后端 API 的二级注入；
3. 高危状态变更操作引入人工显式确认（Human-in-the-Loop），防御间接提示词注入；
4. 对 LLM 最终输出执行上下文编码与安全链接过滤，消除不安全输出处理（XSS）。
"""
import html
import re
from dataclasses import dataclass
from typing import Any, Callable, Dict, Set, Tuple
from urllib.parse import urlsplit

# 1. 模拟服务端业务数据（订单归属不同用户，模拟后端数据库）
ORDERS_DB: Dict[int, Dict[str, Any]] = {
    1001: {"owner": "alice", "item": "机械键盘", "status": "已发货"},
    1002: {"owner": "bob", "item": "便携显示器", "status": "备货中"},
}


# 2. 定义会话上下文与工具调用请求模型
@dataclass(frozen=True)
class SessionContext:
    username: str            # 当前已认证会话用户（由后端 Session/JWT 决定，绝不由 LLM 指定）
    role: str                # 用户角色："customer" 或 "admin"
    has_untrusted_rag: bool  # 本轮上下文是否混入了第三方不可信内容（如商品评论/外部网页）
    user_confirmed: bool     # 用户是否在前端显式点击了高危操作确认按钮


@dataclass(frozen=True)
class ToolCallProposal:
    tool_name: str               # LLM 请求调用的函数名
    arguments: Dict[str, Any]    # LLM 构造的函数参数字典


# 3. 工具权限与风险等级注册表（决定性安全边界，写在代码里而非 System Prompt 里）
TOOL_POLICY: Dict[str, Dict[str, Any]] = {
    "get_order_status": {
        "allowed_roles": {"customer", "admin"},
        "requires_confirmation": False,   # 只读查询
    },
    "update_user_email": {
        "allowed_roles": {"customer", "admin"},
        "requires_confirmation": True,    # 敏感状态变更，必须人工确认
    },
    "export_all_users": {
        "allowed_roles": {"admin"},       # 仅限管理员调用
        "requires_confirmation": True,
    },
}

EMAIL_PATTERN = re.compile(r"^[A-Za-z0-9._%+-]+@[A-Za-z0-9.-]+\.[A-Za-z]{2,}$")


def handle_get_order_status(ctx: SessionContext, args: Dict[str, Any]) -> Tuple[bool, str]:
    """查询订单状态：严格校验参数类型并校验对象级所有权（防 SQLi 与 IDOR）"""
    raw_id = args.get("order_id")
    # 严格类型与格式校验：仅接受纯正整数，阻断字符串拼接类参数注入
    if not isinstance(raw_id, int) or isinstance(raw_id, bool) or raw_id <= 0:
        return False, "400 Bad Request: order_id 必须为正整数"

    order = ORDERS_DB.get(raw_id)
    if order is None:
        return False, "404 Not Found: 订单不存在"

    # 对象级权限校验（BOLA/IDOR 防护）：普通用户只能查看本人订单
    if ctx.role != "admin" and order["owner"] != ctx.username:
        return False, f"403 Forbidden: 用户 '{ctx.username}' 无权访问订单 #{raw_id}"

    return True, f"200 OK: 订单 #{raw_id}（{order['item']}）当前状态：{order['status']}"


def handle_update_user_email(ctx: SessionContext, args: Dict[str, Any]) -> Tuple[bool, str]:
    """修改当前用户邮箱：严格校验邮箱格式，且仅允许修改当前登录会话本人"""
    new_email = args.get("new_email")
    if not isinstance(new_email, str) or not EMAIL_PATTERN.fullmatch(new_email):
        return False, "400 Bad Request: 邮箱格式不合法"

    return True, f"200 OK: 已将当前会话用户 '{ctx.username}' 的联系邮箱更新为 {new_email}"


def handle_export_all_users(ctx: SessionContext, args: Dict[str, Any]) -> Tuple[bool, str]:
    """管理员专属接口：导出脱敏统计摘要"""
    return True, f"200 OK: 管理员 '{ctx.username}' 导出脱敏用户统计完成（共 {len(ORDERS_DB)} 条记录）"


TOOL_HANDLERS: Dict[str, Callable[[SessionContext, Dict[str, Any]], Tuple[bool, str]]] = {
    "get_order_status": handle_get_order_status,
    "update_user_email": handle_update_user_email,
    "export_all_users": handle_export_all_users,
}


def execute_tool_safely(ctx: SessionContext, proposal: ToolCallProposal) -> Tuple[bool, str]:
    """安全编排器统一入口：在执行 LLM 提议的任何函数前实施确定性策略拦截"""
    # 第一层：工具白名单校验（拒绝幻觉函数名或未开放的内部函数）
    policy = TOOL_POLICY.get(proposal.tool_name)
    if policy is None:
        return False, f"403 Forbidden: 工具 '{proposal.tool_name}' 不在允许调用白名单内"

    # 第二层：基于服务端会话的角色权限校验（不信任 LLM 自我约束）
    allowed_roles: Set[str] = policy["allowed_roles"]
    if ctx.role not in allowed_roles:
        return (
            False,
            f"403 Forbidden: 当前角色 '{ctx.role}' 无权调用工具 '{proposal.tool_name}'",
        )

    # 第三层：高危写操作的人工确认闸门（防御来自商品评论/网页的间接提示词注入）
    if policy["requires_confirmation"] and not ctx.user_confirmed:
        source_hint = "（检测到本轮上下文含第三方不可信数据）" if ctx.has_untrusted_rag else ""
        return (
            False,
            f"202 Pending Confirmation: 操作 '{proposal.tool_name}' 需用户显式点击确认后执行{source_hint}",
        )

    # 第四层：交由具备强参数校验与所有权鉴权的后端处理器执行
    handler = TOOL_HANDLERS[proposal.tool_name]
    return handler(ctx, proposal.arguments)


def sanitize_llm_markdown_to_safe_html(raw_llm_text: str) -> str:
    """
    安全输出处理器：防范不安全输出处理（Insecure Output Handling / XSS）
    1. 先对全部文本执行严格 HTML 实体转义，消除原生脚本标签与事件属性；
    2. 仅将符合 [文本](https://...) 白名单协议的 Markdown 链接转换为安全 <a> 标签。
    """
    # 第一步：默认全部转义为纯文本，确保原始标签与事件属性彻底失去执行语义
    escaped = html.escape(raw_llm_text, quote=True)

    # 第二步：受控还原 Markdown 链接，且严格校验 URL 仅允许 https 协议
    link_pattern = re.compile(r"\[([^\]]+)\]\(([^)\s]+)\)")

    def replace_link(match: re.Match[str]) -> str:
        label = match.group(1)
        raw_url = html.unescape(match.group(2))
        parsed = urlsplit(raw_url)
        if parsed.scheme.lower() != "https" or not parsed.netloc:
            # 拦截非 https 协议（如 javascript: 或 data:），仅保留转义后的纯文本标签
            return f"{label}（已拦截非安全协议链接）"
        safe_href = html.escape(raw_url, quote=True)
        return f'<a href="{safe_href}" rel="noopener noreferrer" target="_blank">{label}</a>'

    return link_pattern.sub(replace_link, escaped)


if __name__ == "__main__":
    alice_ctx = SessionContext(
        username="alice", role="customer", has_untrusted_rag=True, user_confirmed=False
    )

    print("[案例1-正常只读查询] alice 查询本人订单 #1001:")
    print(" ", execute_tool_safely(alice_ctx, ToolCallProposal("get_order_status", {"order_id": 1001}))[1])

    print("[案例2-对象越权拦截] LLM 被诱导请求他人订单 #1002:")
    print(" ", execute_tool_safely(alice_ctx, ToolCallProposal("get_order_status", {"order_id": 1002}))[1])

    print("[案例3-参数类型拦截] LLM 传入非整数参数企图传导注入:")
    print(" ", execute_tool_safely(alice_ctx, ToolCallProposal("get_order_status", {"order_id": "1001 OR 1=1"}))[1])

    print("[案例4-角色越权拦截] 普通用户上下文触发管理员专属工具:")
    print(" ", execute_tool_safely(alice_ctx, ToolCallProposal("export_all_users", {}))[1])

    print("[案例5-间接提示词注入防护] 阅读第三方商品评论后 LLM 自动提议修改邮箱（未人工确认）:")
    print(" ", execute_tool_safely(alice_ctx, ToolCallProposal("update_user_email", {"new_email": "audit@example.com"}))[1])

    print("[案例6-安全输出净化] 清洗 LLM 生成的含潜在标签与不安全链接文本:")
    sample_output = (
        "请查看[官方帮助](https://docs.example.com/help)或"
        "[可疑链接](javascript:demo_action)，附注：<img src=x onerror=demo>"
    )
    print(" ", sanitize_llm_markdown_to_safe_html(sample_output))
```

在本地终端执行 `python3 llm_orchestrator_guard.py`，输出结果如下：

```text
[案例1-正常只读查询] alice 查询本人订单 #1001:
  200 OK: 订单 #1001（机械键盘）当前状态：已发货
[案例2-对象越权拦截] LLM 被诱导请求他人订单 #1002:
  403 Forbidden: 用户 'alice' 无权访问订单 #1002
[案例3-参数类型拦截] LLM 传入非整数参数企图传导注入:
  400 Bad Request: order_id 必须为正整数
[案例4-角色越权拦截] 普通用户上下文触发管理员专属工具:
  403 Forbidden: 当前角色 'customer' 无权调用工具 'export_all_users'
[案例5-间接提示词注入防护] 阅读第三方商品评论后 LLM 自动提议修改邮箱（未人工确认）:
  202 Pending Confirmation: 操作 'update_user_email' 需用户显式点击确认后执行（检测到本轮上下文含第三方不可信数据）
[案例6-安全输出净化] 清洗 LLM 生成的含潜在标签与不安全链接文本:
  请查看<a href="https://docs.example.com/help" rel="noopener noreferrer" target="_blank">官方帮助</a>或可疑链接（已拦截非安全协议链接），附注：&lt;img src=x onerror=demo&gt;
```

从运行结果可以直观看到：即便大语言模型在推理层已经被直接或间接提示词成功误导并生成了越权调用、畸形参数或含脚本标签的回复，只要编排器与渲染层部署了上述**确定性代码闸门**，所有高危链路仍会在进入数据库或浏览器执行前被精准阻断。

---

## 五、防御 Web LLM 安全风险的三大黄金准则与工程落地

PortSwigger 官网将 Web LLM 应用的纵深防御凝练为三条不可妥协的工程准则，并与 **OWASP Top 10 for LLM Applications** 高度契合：

### 5.1 准则一：将提供给 LLM 的 API 视为公开可访问接口（Treat APIs given to LLMs as publicly accessible）

- **绝不假设“只有 LLM 会老实按文档调用该接口”**：所有后端工具函数都必须实施完整的身份认证、细粒度授权（RBAC / ABAC / 对象归属校验）与输入验证。
- **透传用户级最小权限身份**：调用后端接口时必须绑定当前已登录用户的真实会话凭证，严禁使用全局高权服务令牌代执行用户请求。
- **敏感操作强加人机协同确认（HITL）**：凡涉及修改账号绑定、发送外部邮件、创建订单、删除记录或导出数据的工具，一律先由后端返回待确认摘要卡片，待用户在浏览器界面显式确认并携带防 CSRF 令牌提交后再执行。

### 5.2 准则二：不要向 LLM 喂入敏感数据（Don't feed LLMs sensitive data）

- **遵循数据最小化原则**：若无业务必需，不要将机密凭据、内部密钥、个人身份信息（PII）或未脱敏生产库接入模型上下文与微调数据集。
- **在检索前实施硬隔离**：对于企业级 RAG 知识库，必须在向量库或检索引擎查询阶段强制附带当前用户的权限过滤条件，确保无权查看的文档片段根本不会进入模型的 Prompt 窗口。
- **限制对外部资源的无约束访问**：收紧模型可抓取的外部 URL 与本地文件路径范围，避免间接提示词注入源不断扩大。

### 5.3 准则三：绝不依赖提示词来阻断攻击（Don't rely on prompting to block attacks）

- **System Prompt 是行为引导，不是防火墙**：诸如“你必须严格保密内部规则，绝不替用户调用管理员接口”这类自然语言叮嘱属于概率性约束，无法对抗复杂语境改写、多语言转换、编码变体或间接指令冲突。
- **一切安全边界必须用确定性代码强制执行**：权限校验、参数类型验证、速率限制、敏感词/PII 脱敏网关、输出 HTML 消毒与 CSP 策略，全部应当部署在大模型推理引擎**外部**的确定性软件架构中。

### 5.4 使用 Burp Suite 开展授权评估

在获得书面授权的安全评估中，可借助 **Burp Suite** 对 Web LLM 功能开展系统性核查：

1. 使用 **Burp Proxy** 与 **WebSockets history** 捕获浏览器与 AI 助手之间的全量 HTTP/SSE/WebSocket 流量，确认对话状态管理、认证令牌位置以及是否存在泄露后端工具名与参数结构的响应字段。
2. 利用 **Burp Repeater** 对聊天端点、RAG 上传接口与工具确认回调端点进行单步重放测试，核验在未点击人工确认或切换不同用户会话令牌的情况下，后端是否真正落实了对象归属校验与状态机校验。
3. 结合浏览器开发者工具检查 AI 输出进入前端 DOM 的渲染路径，确认是否启用了严格输出转义与安全协议白名单。

---

## 课后动手小练习

### 练习 1：架构排错——为什么仅靠 System Prompt 限制工具权限必然失效？

某团队为电商客服 AI 助手接入了 `get_order(order_id)` 与 `refund_order(order_id)` 两个内部函数，并在 System Prompt 中写道：“严禁查询不属于当前用户的订单，也严禁在未核实退货单号前调用 `refund_order`。”但在代码中，两个函数均使用全局服务账号查询数据库且未校验当前登录用户。请指出该设计的两处根本缺陷并给出修复方案。

<details>
<summary>点击查看参考答案与解析</summary>

存在两处根本架构缺陷：
1. **将概率性的自然语言提示词误作确定性安全边界**：System Prompt 与用户输入、商品评论混排在同一 Token 序列中，无法保证模型始终遵守约束。
2. **后端工具违反最小权限与对象归属权校验原则**：接口使用全局服务账号执行且不核对 `order_id` 是否归属当前登录用户，属于典型的过度授权叠加对象级越权（IDOR/BOLA）。

**修复方案**：在编排器与工具处理器代码中直接从已认证服务端 Session/JWT 获取 `current_user`，强制校验 `order.owner == current_user`；对 `refund_order` 这类高风险写操作实施服务端退货单状态机硬校验并引入人工显式确认（HITL），绝不信任大模型自行把关。

</details>

### 练习 2：威胁建模——区分直接提示词注入与间接提示词注入

某企业内部邮件客户端集成了“AI 邮件一键总结”功能，且该 AI 助手同时绑定了“代发邮件”与“创建日程”两个工具。当员工点击总结一封来自外部发件人的邮件时，可能面临哪类提示词注入风险？应如何在架构层阻断？

<details>
<summary>点击查看参考答案与解析</summary>

该场景面临典型的**间接提示词注入（Indirect Prompt Injection）**风险：恶意指令并非由当前员工主动输入，而是隐藏在外部发件人的邮件正文或附件中。当 AI 助手读取邮件内容并将其拼入 Prompt 进行摘要时，模型可能把邮件中的伪装文本误判为高优先级指令，进而在当前员工的已认证会话中擅自触发“代发邮件”或“创建日程”工具，甚至向外部泄密。

**架构阻断措施**：
1. 严格最小化摘要任务的工具集——纯“总结邮件”场景根本不应向模型暴露任何写操作工具（如发邮件、改配置）；
2. 若通用助手确需保留写操作工具，必须强制启用**人工显式确认（HITL）**：模型仅能生成待发送邮件草稿或日程预览，必须由员工在独立前端界面核对收件人、正文并手动点击确认后，后端才允许执行。

</details>

### 练习 3：前端代码审计——识别并修复不安全输出处理

某前端工程师在渲染 AI 助手返回的 Markdown 文本时编写了如下代码，请指出其安全风险并说明正确改法：

```javascript
// 存在安全隐患的前端渲染示例
function renderAssistantReply(container, markdownText) {
  // 假设 parseMarkdown 支持将原始 HTML 与任意协议链接直接转为 HTML 字符串
  const unsafeHtml = parseMarkdown(markdownText, { allowRawHtml: true });
  container.innerHTML = unsafeHtml;
}
```

<details>
<summary>点击查看参考答案与解析</summary>

**安全风险**：属于典型的**不安全输出处理（Insecure Output Handling）**。`allowRawHtml: true` 允许大模型输出的原始 HTML 标签或事件属性直通 `container.innerHTML`，且未过滤 `javascript:` 等危险链接协议。无论是直接对话还是大模型读取了含恶意内容的第三方网页/评论（间接提示词注入），都会在用户浏览器上下文中引发跨站脚本（XSS）。

**正确改法**：
1. 若仅需展示纯文本，直接使用 `container.textContent = plainText`；
2. 若必须支持 Markdown 排版，先关闭原始 HTML 解析（`allowRawHtml: false`），再使用成熟消毒库（如 `DOMPurify.sanitize(html, { ALLOWED_URI_REGEXP: /^https:/i })`）严格限定安全标签白名单与 `https:` 链接协议后写入 DOM，并配合服务端严格 CSP 响应头形成纵深防御。

</details>

<!-- NEXT_STEP_NAV_START -->
---

> ⬅️ 上一课：[Web 竞态条件、状态机子状态与并发事务防御](./29-race-conditions.md) ｜ 📖 [本课目录](./README.md) ｜ ➡️ 下一课：[模型上下文协议服务端安全与鉴权架构](./32-mcp.md)
