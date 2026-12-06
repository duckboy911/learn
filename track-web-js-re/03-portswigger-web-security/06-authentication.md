# 身份认证漏洞与安全认证架构设计（Authentication vulnerabilities）

> 📍 **当前位置**：[首页](../../README.md) › [🧭 通关向导](../../LEARNING-PATH.md) › [补充支线](../README.md) › [W.5 PortSwigger Web 安全实验室（32 专题）](./README.md) › 第 4 / 32 课

> | 项目 | 内容 |
> | :--- | :--- |
> | **所属阶段** | [补充支线：Web / JavaScript 逆向方向](../README.md) |
> | **所属课程** | [W.3 PortSwigger Web Security Academy（全 32 个官网专题）](./README.md)（第 6 / 32 课） |
> | **原课程直达** | [Authentication vulnerabilities — PortSwigger Web Security Academy](https://portswigger.net/web-security/authentication) |
> | **时长 / 章节范围** | PortSwigger 官网专题（覆盖身份认证三要素、认证与授权边界、口令/多因素/辅助与第三方认证机制缺陷、浏览器与接口层观测及纵深加固架构） |
> | **前置知识** | 熟悉 HTTP 请求/响应与重定向（`302`）、Cookie 与 Session 基础、Chrome DevTools `Network` / `Application` / `Sources` 面板基本操作及 Python 基础语法 |
> | **资料溯源与严谨度标注** | 基于 PortSwigger Web Security Academy 官网专题正文与小节大纲编写；文内 Python 多阶段认证状态机代码为本地自建的防御性教学示例，用于阐明安全认证架构原理，合法靶场练习请前往 PortSwigger 官方平台 |

---

## 本节学习目标

学完本课，你将能够：

1. 准确理解 **身份认证（Authentication）** 的三大凭证要素（知识、持有、固有生物/行为特征），并清晰界定 **认证（Authentication）** 与 **授权（Authorization）** 的职责边界。
2. 归纳身份认证缺陷的两大工程根源（抗暴力猜测能力薄弱与认证实现逻辑缺陷），并分析其对账户接管与后端暴露面的高危影响。
3. 掌握结合 **Chrome DevTools**（`Network`、`Application`、`Sources`）与 **Burp Suite** 观测登录、重定向、Cookie 属性与多因素认证接口交互流的方法。
4. 能够在服务端实现包含 **加盐慢哈希（`scrypt`）、恒定时间比对、统一错误语义、账号限流、严格服务端 MFA 状态机与会话 ID 轮换** 的防御性认证架构。

---

## 核心英文术语对照表

| 英文术语 | 中文含义 | 本课核心理解 |
| :--- | :--- | :--- |
| **Authentication** | 身份认证 | 核验请求发起者确实是其所宣称身份的过程，回答“你是谁” |
| **Authorization** | 授权 / 鉴权 | 在认证通过后判断该主体是否有权执行特定操作的过程，回答“你能做什么” |
| **Knowledge / Possession / Inherence Factor** | 知识 / 持有 / 固有要素 | 身份认证的三大核心维度：你所知道的（口令）、你所持有的（令牌/手机）、你本身的特征（生物/行为） |
| **Multi-Factor Authentication (MFA)** | 多因素认证 | 组合两类及以上独立认证要素的登录机制，用于降低单一凭证泄露引发的账户接管风险 |
| **Username Enumeration** | 用户名枚举 | 通过响应文案、状态码或响应耗时等细微差异推断目标账号是否注册的信息暴露缺陷 |
| **Rate Limiting & Account Lockout** | 速率限制与账号锁定 | 在时间窗口内限制连续认证失败次数，以缓解自动化凭证猜测与撞库风险的防护机制 |
| **Broken Authentication** | 失效的身份认证 | 因认证状态机、会话绑定或辅助流程逻辑疏漏导致认证防线被绕过的架构缺陷 |
| **Session Fixation & Rotation** | 会话固定与会话轮换 | 认证状态升级后若继续沿用旧会话标识存在会话固定风险，必须在认证成功后强制轮换新会话 ID |
| **Adaptive Password Hashing** | 自适应口令哈希 | 具备可调计算与内存成本的加盐密钥派生算法（如 Argon2id、scrypt、bcrypt），用于安全存储口令摘要 |
| **Constant-Time Comparison** | 恒定时间比对 | 不因首字节失配而提前退出的安全比较函数（如 `hmac.compare_digest`），用于消除时序侧信道差异 |

---

## 一、身份认证的三要素与“认证 vs 授权”边界

由于 Web 应用面向开放互联网暴露，任何客户端都可以发起 HTTP 请求，稳健的身份认证机制是整套应用安全的第一道大门。PortSwigger 将身份认证凭证归纳为三大要素：

1. **知识要素（Something you know）**：如登录口令、安全问题答案或 PIN 码。
2. **持有要素（Something you have）**：如硬件安全密钥（FIDO2/WebAuthn）、手机端动态令牌（TOTP）或受保护的设备证书。
3. **固有要素（Something you are / do）**：如指纹、人脸等生物特征或特定行为模式。

在架构设计中，必须严格区分**身份认证（Authentication）**与**授权（Authorization）**：

- **身份认证**核验提交用户名 `Carlos123` 的访问者是否确实为该账户的合法持有人；
- **授权**则在认证完成后裁决 `Carlos123` 是否有权读取某份个人记录或执行管理删除操作（详见下一课《访问控制漏洞》）。

一旦认证层失效，攻击者不仅可以直接接管目标账号获取其私密数据与业务功能，还会获得“认证后区域”的合法入口，大幅扩展面向内部接口的攻击面；若失守的是高权限管理账号，后果往往涉及全站级失控。

一套规范的多阶段认证状态机与信任边界如下图所示：

```mermaid
flowchart LR
    U["浏览器登录表单 / 前端 API 请求"] --> S1["阶段一：口令校验与限流守卫"]
    S1 -->|"账号不存在或口令错误"| E1["统一返回 401 且执行等开销摘要比对"]
    S1 -->|"触发阈值"| E2["返回 429 速率限制 / 延迟退避"]
    S1 -->|"口令通过"| P["签发受限预认证会话 PRE_AUTH"]
    P --> S2["阶段二：服务端绑定 MFA 校验"]
    S2 -->|"尝试超限"| E3["作废预认证会话并返回 403"]
    S2 -->|"验证码通过"| R["销毁旧会话并轮换新会话 ID"]
    R --> OK["建立 AUTHENTICATED 会话并下发安全 Cookie"]
```

> [!TIP]
> **逆向视角衔接（浏览器与接口层观测）**：在合法授权分析 Web 登录流程时，打开 Chrome DevTools 的 `Network` 面板并勾选 **`Preserve Log`**（防止登录成功后的 `302` 跳转清空请求记录），即可完整观测 `POST /login` -> `Set-Cookie` -> `POST /mfa` -> 受保护 API 的全链路交互；再切到 `Application -> Cookies / Local Storage`，重点核查会话 Cookie 是否启用了 `HttpOnly`、`Secure` 与 `SameSite` 属性，以及前端是否在本地明文缓存了敏感凭证。

---

## 二、常见认证机制缺陷与浏览器/接口层审计要点

从软件工程成因来看，绝大多数身份认证漏洞源于两大类问题：一是**抗自动化猜测与速率治理能力不足**，二是**认证状态机与辅助流程的实现逻辑缺陷（Broken Authentication）**。结合 PortSwigger 官网专题 `Vulnerabilities in authentication mechanisms` 的体系，下面逐一拆解四类核心机制的协议交互表现与架构根因。

### 2.1 口令登录机制：用户名枚举四类通道与脆弱限流模型

#### （1）用户名枚举（Username Enumeration）的四类可观测通道

在登录、注册或密码找回接口中，只要服务端对“已注册账号”与“未注册账号”的处理路径存在可区分的外部信号，就会产生用户名枚举风险。实际审计中最常见的四类通道如下：

1. **显式或细微的响应文案差异**：除直接提示 `"Invalid username"` 与 `"Incorrect password"` 外，许多隐蔽缺陷仅表现为单字节级差异（例如末尾多出一个句号、空格或不同的 HTML 提示节点），借助响应体字节长度对比即可察觉。
2. **HTTP 状态码或重定向目标差异**：例如账号不存在时返回 `200 OK` 并渲染表单，而账号存在但口令错误时触发 `302 Found` 跳转到 `/login?err=1`。
3. **响应耗时（时序侧信道）差异**：若代码在 `user is None` 时直接返回，仅对已存在账号执行高开销口令哈希（如 `scrypt` / `bcrypt` / `PBKDF2`），二者响应时间会出现数十至数百毫秒的稳定落差；在存在超长输入口令时，这种耗时差会进一步放大。
4. **账号锁定策略耦合差异**：将失败计数直接保存在用户表记录中时，不存在的账号永远返回 `401`（或统一错误文案），而真实账号在连续失败达到阈值后触发锁定提示或 `429` 且响应耗时骤降，反而直接暴露了账号存在性。

```http
# 存在缺陷的响应对比示意（协议层观测）
# [响应 A：未注册用户名] 耗时 14ms，字节长度固定
HTTP/1.1 401 Unauthorized
Content-Type: application/json

{"message": "Invalid username or password"}

# [响应 B：已注册用户名，连续失败达到阈值后] 耗时 4ms，状态或文案出现分化
HTTP/1.1 429 Too Many Requests
Content-Type: application/json

{"message": "Account locked after too many failed attempts."}
```

**架构防御要点**：认证失败的 HTTP 状态码、响应体文案与头集合必须严格统一；账号不存在时须执行同等计算开销的虚拟慢哈希与恒定时间比对；速率限制与冷却状态必须与用户表解耦（详见第四节实验实现）。

#### （2）三类常见的脆弱限流与防猜测设计缺陷

即便系统引入了速率限制，若维度设计或输入结构处理不当，防护机制仍可能形同虚设：

1. **轻信客户端可控的代理请求头**：网关或应用层若直接读取 HTTP 请求中的 `X-Forwarded-For` 作为客户端 IP 计数键，而未由受信任边界反向代理覆盖校验，客户端只需在每次请求中变更该请求头即可不断落入新的限流桶。
2. **共享 IP 计数器被正常登录意外清零**：部分系统按来源 IP 统计连续失败次数，且只要该 IP 上出现任意一次成功登录就把整个 IP 的失败计数器归零。在多租户或共享出口环境下，穿插正常账号的合法登录会持续重置计数窗口，使单 IP 阈值失效。
3. **单请求批量凭据解析（JSON 数组多凭据）**：某些无模式校验的 JSON 登录接口在解析 `"password"` 字段时，若错误地兼容数组结构并在服务端循环比对：

```http
POST /api/login HTTP/1.1
Host: app.example.test
Content-Type: application/json

{"username": "alice", "password": ["cand_001", "cand_002", "cand_003"]}
```

如果服务端在一次 HTTP 请求内遍历数组逐一核验，网关层的“按 HTTP 请求数限流”就会严重低估实际的凭据校验次数。服务端必须对所有认证参数执行严格 Schema 类型校验（强制单字符串标量）并拒绝数组或嵌套对象。

### 2.2 多因素认证（MFA）的状态机与身份绑定缺陷

引入 MFA 并不自动等同于安全。根据 PortSwigger 官网分类，MFA 缺陷主要集中在以下三种实现失误：

1. **认证阶段跳步（Step Skipping）**：服务端在第一阶段口令校验通过后，便直接下发了具备完整业务权限的正式会话 Cookie，随后仅通过 `302 Found` 跳转到 `/login2` 要求输入动态验证码。由于受保护接口（如 `/my-account`）只核验正式会话是否有效，并未检查服务端会话中的 `mfa_verified` 状态位，导致第二阶段形同虚设。
2. **MFA 校验接口未绑定服务端预认证上下文**：部分实现没有在服务端保存 `PRE_AUTH` 会话，而是把待验证用户名放在普通 Cookie（如 `Cookie: verify=alice`）或隐藏表单字段中，并在 `/login2` 接口直接按该客户端提交的用户名查询期望验证码。若接口未校验该用户是否真正通过了当前会话的第一阶段口令核验，就会产生跨用户上下文解耦风险。
3. **短动态码缺乏重试上限与作废机制**：4 位纯数字验证码的空间仅 `10,000` 种组合（6 位为 `1,000,000` 种）。若服务端允许在单个有效期窗口内不限次数重试、且超限后不立即吊销当前预认证会话，短码抗猜测能力将大幅下降。

```http
# 缺陷模式示意：第二阶段请求将待核验身份暴露在客户端可控字段中
POST /login2 HTTP/1.1
Host: app.example.test
Cookie: verify=alice
Content-Type: application/x-www-form-urlencoded

mfa-code=1234
```

**安全不变量**：第一阶段只能颁发受限的 `PRE_AUTH` 会话标识；第二阶段必须完全从服务端 `PRE_AUTH` 存储中读取关联用户，绝不采信请求体或普通 Cookie 中的身份字段；失败达到阈值立即销毁该预认证会话，验证通过后强制轮换全新会话 ID。

### 2.3 辅助认证机制缺陷：持久化登录、密码重置与改密流程

认证体系的薄弱点往往不在主登录页，而隐藏在“记住我”、密码找回与密码修改等辅助链路中：

1. **可逆或可预测的持久化登录 Cookie（Stay-Logged-In）**：若系统将“保持登录”凭证简单拼装为 `Base64(username + ":" + MD5(password))`，本质上等同于将弱口令哈希直接暴露在浏览器存储中，且缺乏服务端独立吊销能力。安全实现应使用 CSPRNG 生成独立的 `selector` 与 `validator`，数据库仅存 `selector` 与 `hash(validator)`。
2. **密码重置流程缺陷（Password Reset Flaws）**：
   - **不可信请求头污染重置链接**：后端在构造找回邮件中的绝对 URL 时，若直接拼接 HTTP 请求中的 `Host` 或 `X-Forwarded-Host` 头而非读取服务端配置的受信任白名单域名，会导致重置链接指向非预期主机。
   - **重置令牌与目标身份解耦**：重置提交表单中若同时包含 `temp-forgot-password-token` 与隐藏字段 `username`，而服务端仅检查令牌存在性却按请求体中的 `username` 执行改密，就会破坏令牌与目标账号的唯一绑定关系。
   - **令牌熵值不足、无过期时间或未单次作废**：重置令牌必须高熵随机、短时有效（如 15 分钟内）、单次使用即失效，且修改口令后应吊销该用户所有旧会话。
3. **密码修改接口逻辑缺陷（Password Change Flaws）**：
   - **未强制绑定当前会话主体**：改密接口若从请求体读取 `username` 字段而非从服务端登录会话获取当前用户 ID，会导致跨账号状态校验缺口。
   - **校验顺序泄露原口令核验结果**：当接口先校验 `current-password` 再比对 `new-password-1` 与 `new-password-2` 是否一致，且在不同分支返回截然不同的提示（如原口令错返回 `"Current password is incorrect"`，原口令对但两次新口令不一致返回 `"New passwords do not match"`）时，结合缺乏限流的接口设计，可能将改密表单异化为原口令核验预言机。生产实现应对当前密码校验同样实施严格限流，并在失败达阈值时主动注销当前会话。

### 2.4 四类认证机制缺陷与防御要点总览

| 认证机制类别 | 典型工程隐患与成因 | 浏览器 / HTTP 接口层观测重点 | 安全架构防御原则 |
| :--- | :--- | :--- | :--- |
| **口令登录机制** | 报错文案、状态码、耗时或锁定阈值暴露账号存在性；限流轻信 `X-Forwarded-For`、跨账号清零计数或允许 JSON 数组多凭据 | 对比失败响应的状态码、字节长度与耗时分布；检查网关限流键维度与请求体类型校验 | 统一错误语义；虚拟慢哈希 + 恒定时间比对；限流表与用户表解耦并设 TTL 退避；拒绝非标量凭据结构 |
| **多因素认证（MFA）** | 口令通过即下发完整会话（跳步）；MFA 接口信任客户端提交的用户标识；短验证码缺少重试上限 | 追踪口令通过后的 `Set-Cookie` 权限范围与重定向链；核查 MFA 请求中是否出现可控身份字段 | 服务端显式维护 `PRE_AUTH` 状态机；MFA 身份仅取自服务端预认证会话；超限即作废并轮换会话 ID |
| **持久化登录与密码重置** | “记住我”Cookie 可逆拼装；重置链接信任 `Host` 头；重置提交未绑定令牌所属用户；改密接口存在校验分支差异 | 在 `Application -> Cookies` 审查持久化令牌格式；检查重置/改密表单隐藏字段与错误提示分支 | CSPRNG `Selector + Validator` 持久化方案；重置域名白名单化；令牌单次有效且强绑定主体；改密强绑会话并限流 |
| **第三方联合认证（SSO / OAuth）** | 与外部身份提供商集成时，未能严格校验回调 `state`、令牌受众或身份声明绑定，破坏跨系统信任边界 | 观察重定向链路中的回调参数、`state` 校验与令牌交换请求（将在第 23 课《OAuth 2.0》深入剖析） | 严格遵循标准协议安全最佳实践，服务端独立校验签名、受众、有效期与防重放状态 |

> [!WARNING]
> **常见避坑指南**：切勿把前端 JavaScript 中的“密码强度校验”“前端预哈希”或“前端路由拦截未完成 MFA 的页面跳转”当成安全防线！浏览器中运行的全部 JS 代码对调用方完全透明——无论是通过 `Sources` 面板调试，还是直接重放协议层 HTTP 报文，只有**服务端独立执行的状态机校验与多维度限流策略**才构成真实信任边界。同时，切勿信任 `X-Forwarded-For`、`Host` 等未经受信任边界代理校验的请求头作为限流键或重置链接域名来源。

---

## 三、使用 Burp Suite 与 DevTools 进行授权身份认证审计

对应 PortSwigger 官网专题中的 `Find vulnerabilities in your authentication using Burp Suite` 章节以及本节学习目标，在获得合法授权的研发自测、预发验收或官方靶场练习中，推荐将 **Chrome DevTools**（客户端渲染与 JS 调用栈视角）与 **Burp Suite**（HTTP 报文流与状态机验证视角）协同使用，按以下四步系统核查认证体系的健壮性：

### 3.1 Proxy 与 HTTP History：完整还原认证交互流与 Cookie 生命周期

1. **全链路流量归档**：在浏览器通过 Burp Proxy 完成一次正常的“注册 -> 登录 -> MFA 校验 -> 访问个人页 -> 密码修改 -> 登出”全流程（同时在 Chrome DevTools `Network` 面板勾选 `Preserve Log` 对照观察重定向链）。
2. **Cookie 安全基线核验**：在 **Proxy -> HTTP history** 中筛选所有携带 `Set-Cookie` 响应头的记录，逐项核查：
   - 会话标识是否具备 `HttpOnly`（防脚本读取）、`Secure`（仅限 HTTPS 传输）与合适的 `SameSite` 属性；
   - 第一阶段口令通过与第二阶段 MFA 完成前后，会话 ID 是否发生了**强制轮换**；
   - “保持登录”Cookie 的值是否为高熵随机串，而非可辨识的 Base64 或明文结构拼装。
3. **隐藏参数与重定向审查**：留意 `302 Found` 响应的 `Location` 目标及表单中的隐藏字段（如 `username`、`verify`、`temp-forgot-password-token`），识别客户端是否承载了本应由服务端维护的状态信息。

### 3.2 Intruder：差异观测与限流策略回归验证

在授权测试环境中验证**统一错误语义**与**限流策略一致性**时，**Burp Intruder** 常用于向测试账号批量发送受控样本并系统比对响应指标（重点核对 `Status`、`Length`、`Response received` 耗时列，必要时配合 **Grep - Extract** 提取 JSON 提示文案做精确归类）：

| Intruder 组合模式 | 参数位置与输入集映射机制 | 在认证安全审计中的核心核验用途 |
| :--- | :--- | :--- |
| **Sniper（单点替换）** | 每次仅替换一个参数位，逐一遍历单一测试列表 | 固定测试口令、仅替换少量预置的“已注册测试账号 vs 未注册随机账号”，核查响应状态码、字节长度、文案及耗时分布是否完全一致，验证是否残留用户名枚举通道 |
| **Pitchfork（并行配对）** | 多个参数位各自绑定等长列表并按行一一配对 | 同步改变请求中的用户名与 `X-Forwarded-For` 等请求头（或成对测试预设凭据组），核查服务端限流是否会因请求头变化或穿插正常账号成功登录而被意外重置 |
| **Cluster Bomb（笛卡尔积）** | 对多个参数位的测试列表做全组合交叉覆盖 | 在受控小样本下交叉验证“账号 × 口令”或“账号 × 短期验证码”的限流阈值与冷却 TTL 是否对存在与不存在账号保持完全一致，确认不存在基于锁定的枚举侧信道 |

### 3.3 Repeater：人工验证认证状态机不变量

自动化差异比对无法替代对业务状态机的逻辑复核。将关键认证请求发送至 **Burp Repeater** 后，应围绕以下安全不变量逐条验证：

- **MFA 状态门禁复核**：持有第一阶段刚返回的预认证会话 Cookie，在 Repeater 中直接请求 `/my-account` 等受保护业务端点，确认服务端稳定返回 `401` 或 `403` 而非放行；
- **身份上下文绑定复核**：检查 MFA 校验、密码重置提交与改密请求中是否存在可修改的 `username` 或 `verify` 参数，验证服务端是否始终以服务端会话或重置令牌关联的主体为准；
- **令牌单次性与会话失效复核**：重复发送已使用过的密码重置令牌或登出前的旧会话 Cookie，确认服务端已将其彻底吊销；同时尝试向登录接口提交非预期 JSON 类型（如数组结构）或含非 ASCII 字符的验证码，验证服务端是否按严格 Schema 规范平滑拒绝而不产生未捕获异常。

### 3.4 Scanner 与被动审计：前置暴露面筛查

在 Burp Suite 专业版或等效安全扫描流水线中，**被动审计（Passive Audit）**会在正常人工浏览测试流程时自动标记明文传输凭据、缺失安全标志的会话 Cookie、缓存敏感登录响应（缺少 `Cache-Control: no-store`）以及密码重置链接暴露在 `Referer` 中的问题；再结合上述 Repeater/Intruder 人工状态机复核，即可形成“自动基线筛查 + 人工语义验证”的完整闭环。

---

## 四、本地可复现实验：多阶段安全认证状态机

下面通过一段纯标准库编写的 Python 3 本地示例（`secure_auth_engine_demo.py`），演示如何在服务端同时落实五项核心认证安全不变量：**`scrypt` 自适应加盐哈希、与用户表解耦的防枚举 TTL 退避限流、UTF-8 安全的恒定时间比对、服务端显式 MFA 状态机约束、以及认证升级时的会话 ID 强制轮换**。

```python
import hashlib
import hmac
import secrets
import time
from dataclasses import dataclass
from typing import Callable, Dict, Optional, Tuple


def hash_password(password: str, salt: bytes) -> bytes:
    """使用抗 GPU/ASIC 的自适应密钥派生算法 scrypt 计算加盐口令摘要"""
    return hashlib.scrypt(password.encode("utf-8"), salt=salt, n=2**14, r=8, p=1, dklen=32)


@dataclass
class UserRecord:
    username: str
    salt: bytes
    password_hash: bytes
    mfa_secret_code: str  # 教学演示用静态期望码；生产环境应采用 TOTP (RFC 6238) 或 WebAuthn


@dataclass
class RateLimitState:
    """独立于用户表的滑动窗口与带 TTL 指数退避状态"""
    failures: int = 0
    window_start: float = 0.0
    cooldown_until: float = 0.0
    backoff_level: int = 0


@dataclass
class AuthSession:
    session_id: str
    username: str
    stage: str  # "PRE_AUTH_MFA_REQUIRED" | "AUTHENTICATED"
    mfa_failures: int = 0


class SecureAuthService:
    """防御性多阶段身份认证服务：防时序与锁定枚举、解耦 TTL 退避限流、安全 MFA 与会话轮换"""

    MAX_PAIR_FAILURES = 3          # 单 (用户名, 来源IP) 维度触发冷却的失败阈值
    MAX_USERNAME_FAILURES = 6      # 跨来源按用户名维度的兜底失败阈值（防分布式猜测）
    FAILURE_WINDOW_SECONDS = 300.0
    BASE_COOLDOWN_SECONDS = 60.0
    MAX_MFA_FAILURES = 2

    def __init__(self, clock: Optional[Callable[[], float]] = None) -> None:
        self.users: Dict[str, UserRecord] = {}
        self.sessions: Dict[str, AuthSession] = {}
        # 关键防线：限流表与用户表完全解耦，按提交的用户名字符串与可信来源维度索引
        # 无论账号是否已注册，触发冷却的阈值与响应语义完全一致，消除“基于锁定的用户名枚举”
        # 生产环境应使用带原生 TTL/LRU 淘汰策略的 Redis，防止随机用户名耗尽内存
        self.rate_limits: Dict[Tuple[str, str], RateLimitState] = {}
        self._clock = clock or time.monotonic
        # 预置随机虚拟盐与虚拟摘要：账号不存在时仍执行同等开销的 scrypt，消除时序侧信道
        self._dummy_salt = secrets.token_bytes(16)
        self._dummy_hash = hash_password(secrets.token_urlsafe(32), self._dummy_salt)

    def register(self, username: str, password: str, mfa_code: str) -> None:
        norm_username = username.strip().lower()
        salt = secrets.token_bytes(16)
        self.users[norm_username] = UserRecord(
            username=norm_username,
            salt=salt,
            password_hash=hash_password(password, salt),
            mfa_secret_code=mfa_code,
        )

    def _get_bucket(self, key: Tuple[str, str], now: float) -> RateLimitState:
        bucket = self.rate_limits.get(key)
        if bucket is None:
            bucket = RateLimitState(window_start=now)
            self.rate_limits[key] = bucket
            return bucket
        if bucket.cooldown_until > 0.0:
            if now >= bucket.cooldown_until:
                # 冷却时间届满后自动解封，避免永久锁定型 DoS
                bucket.failures = 0
                bucket.cooldown_until = 0.0
                bucket.window_start = now
        elif now - bucket.window_start > self.FAILURE_WINDOW_SECONDS:
            bucket.failures = 0
            bucket.backoff_level = 0
            bucket.window_start = now
        return bucket

    def _record_failure(self, key: Tuple[str, str], threshold: int, now: float) -> None:
        bucket = self._get_bucket(key, now)
        bucket.failures += 1
        if bucket.failures >= threshold:
            cooldown = self.BASE_COOLDOWN_SECONDS * (2 ** min(bucket.backoff_level, 4))
            bucket.cooldown_until = now + cooldown
            bucket.backoff_level += 1

    def login_step1_password(
        self,
        username: str,
        password: str,
        source_ip: str = "127.0.0.1",
    ) -> Tuple[int, str, Optional[str]]:
        """第一阶段：解耦限流守卫 + 等开销 scrypt 校验 + 统一错误语义"""
        now = self._clock()
        norm_username = username.strip().lower()
        pair_key = ("pair", f"{norm_username}@{source_ip}")
        user_key = ("user", norm_username)

        # 1. 先检查与用户表解耦的限流状态（不区分账号是否已注册）
        pair_bucket = self._get_bucket(pair_key, now)
        user_bucket = self._get_bucket(user_key, now)
        if now < pair_bucket.cooldown_until or now < user_bucket.cooldown_until:
            return 429, "尝试次数过多，请等待冷却时间结束后重试", None

        # 2. 无论账号是否存在均执行同等开销的 scrypt 与恒定时间比对
        user = self.users.get(norm_username)
        salt = user.salt if user is not None else self._dummy_salt
        expected_hash = user.password_hash if user is not None else self._dummy_hash
        candidate_hash = hash_password(password, salt)
        password_matches = hmac.compare_digest(candidate_hash, expected_hash)

        if user is None or not password_matches:
            self._record_failure(pair_key, self.MAX_PAIR_FAILURES, now)
            self._record_failure(user_key, self.MAX_USERNAME_FAILURES, now)
            # 不存在账号与错误口令返回完全一致的状态码与文案，且同样计入冷却窗口
            return 401, "认证失败：用户名或口令无效", None

        # 3. 口令通过：仅清理当前登录来源对应桶，签发受限“预认证”会话
        self.rate_limits.pop(pair_key, None)
        pre_auth_id = secrets.token_urlsafe(24)
        self.sessions[pre_auth_id] = AuthSession(
            session_id=pre_auth_id,
            username=user.username,
            stage="PRE_AUTH_MFA_REQUIRED",
        )
        return 200, "第一阶段通过，请继续完成多因素认证 (MFA)", pre_auth_id

    def login_step2_mfa(self, pre_auth_id: str, mfa_code: str) -> Tuple[int, str, Optional[str]]:
        """第二阶段：MFA 校验（严格绑定服务端预认证会话 + UTF-8 恒定时间比对 + 会话轮换）"""
        session = self.sessions.get(pre_auth_id)
        if session is None or session.stage != "PRE_AUTH_MFA_REQUIRED":
            return 401, "无效或已过期的预认证状态", None

        user = self.users[session.username]
        # 显式编码为 UTF-8 字节串后再做恒定时间比对，避免输入非 ASCII 字符抛出 TypeError
        if not hmac.compare_digest(
            mfa_code.encode("utf-8"),
            user.mfa_secret_code.encode("utf-8"),
        ):
            session.mfa_failures += 1
            if session.mfa_failures >= self.MAX_MFA_FAILURES:
                # 超过 MFA 重试上限后立即作废预认证会话，阻断短码猜测
                del self.sessions[pre_auth_id]
                return 403, "MFA 验证失败次数过多，预认证会话已作废", None
            return 401, "MFA 验证码无效", None

        # 安全关键点：销毁旧预认证会话 ID，签发全新高熵会话 ID，防范会话固定风险
        del self.sessions[pre_auth_id]
        auth_session_id = secrets.token_urlsafe(32)
        self.sessions[auth_session_id] = AuthSession(
            session_id=auth_session_id,
            username=user.username,
            stage="AUTHENTICATED",
        )
        return 200, "多因素认证成功，已建立完整认证会话", auth_session_id

    def access_account_profile(self, session_id: Optional[str]) -> Tuple[int, str]:
        """受保护业务接口：仅放行已完成全部认证阶段 (AUTHENTICATED) 的会话"""
        if not session_id or session_id not in self.sessions:
            return 401, "未认证请求，拒绝访问"
        session = self.sessions[session_id]
        if session.stage != "AUTHENTICATED":
            return 403, "访问被拒：当前会话尚未完成多因素认证阶段"
        return 200, f"欢迎回来，{session.username}（已通过完整认证校验）"


if __name__ == "__main__":
    fake_now = [1000.0]
    auth = SecureAuthService(clock=lambda: fake_now[0])
    auth.register("alice", "CorrectHorse#2026!", mfa_code="628419")

    # 1. 验证防“锁定枚举”一致性：不存在账号与已存在账号连续 4 次失败均一致触发 429
    ghost_codes = [auth.login_step1_password("ghost_user", f"bad_{i}", "203.0.113.10")[0] for i in range(4)]
    alice_codes = [auth.login_step1_password("alice", f"bad_{i}", "203.0.113.10")[0] for i in range(4)]
    print("[场景1-防锁定枚举对比] ghost_user:", ghost_codes, "| alice:", alice_codes)

    # 2. 验证 TTL 冷却自动恢复：推进虚拟时钟 61 秒后自动解除退避，避免永久锁定 DoS
    fake_now[0] += 61.0
    code, msg, pre_sid = auth.login_step1_password("alice", "CorrectHorse#2026!", "203.0.113.10")
    print("[场景2-冷却到期后正常登录]", (code, msg))

    # 3. 验证状态机门禁：未完成 MFA 直接访问受保护接口必须被拒绝
    print("[场景3-跳过 MFA 访问业务接口]", auth.access_account_profile(pre_sid))

    # 4. 验证非 ASCII 输入安全处理：不会触发 hmac.compare_digest 的 TypeError
    print("[场景4-非 ASCII MFA 输入校验]", auth.login_step2_mfa(pre_sid, "６２８４１９")[:2])

    # 5. 完成 MFA 并轮换会话 ID，旧预认证 ID 自动作废，新会话获得完整访问权
    code, msg, final_sid = auth.login_step2_mfa(pre_sid, "628419")
    print("[场景5-MFA 通过并轮换会话]", (code, msg, f"会话已更换={final_sid != pre_sid}"))
    print("[场景6-复查旧预认证 ID]", auth.access_account_profile(pre_sid))
    print("[场景7-使用新完整认证会话访问接口]", auth.access_account_profile(final_sid))
```

在本地终端执行 `python3 secure_auth_engine_demo.py`，输出如下：

```text
[场景1-防锁定枚举对比] ghost_user: [401, 401, 401, 429] | alice: [401, 401, 401, 429]
[场景2-冷却到期后正常登录] (200, '第一阶段通过，请继续完成多因素认证 (MFA)')
[场景3-跳过 MFA 访问业务接口] (403, '访问被拒：当前会话尚未完成多因素认证阶段')
[场景4-非 ASCII MFA 输入校验] (401, 'MFA 验证码无效')
[场景5-MFA 通过并轮换会话] (200, '多因素认证成功，已建立完整认证会话', '会话已更换=True')
[场景6-复查旧预认证 ID] (401, '未认证请求，拒绝访问')
[场景7-使用新完整认证会话访问接口] (200, '欢迎回来，alice（已通过完整认证校验）')
```

可以看到，核心防线全部落在服务端状态机之内：
- **解耦限流杜绝锁定枚举**：如果将锁定逻辑直接写在 `UserRecord` 中，就会导致不存在的账号始终执行 `scrypt` 返回 `401`、而存在账号第 4 次请求跳过哈希立即返回 `429`，反而引入经典的“基于锁定的用户名枚举”与永久锁定 DoS 隐患；将限流表按提交的用户名与可信来源维度解耦并引入 TTL 指数退避后，两者的状态码序列与响应特征保持严格一致，且冷却期满即可自动恢复；
- **编码安全与状态隔离**：将 MFA 校验输入显式转换为 UTF-8 字节串，避免了 `hmac.compare_digest` 在接收非 ASCII 字符串时抛出 `TypeError`；同时确保未完成 MFA 的中间状态无法越权访问业务接口，并在认证升级时强制轮换会话标识。

---

## 五、生产级认证加固原则与授权审计思路

结合 PortSwigger 的防御清单与现代 Web 安全工程规范，构建高韧性身份认证体系应贯彻以下核心实践：

1. **全链路保护用户凭证**：传输层强制启用 HTTPS/TLS；存储层严禁明文或无盐快速哈希，统一采用 `Argon2id`、`scrypt` 或 `bcrypt` 配合独立随机盐存储，并避免在日志与异常堆栈中打印敏感字段。
2. **不把安全寄托于用户自觉**：强制合理的最小口令长度并接入已知泄露弱口令检查，鼓励使用密码管理器与无密码通行密钥（Passkeys / WebAuthn），同时对登录、注册与找回密码全流程实施统一的泛化提示以消除用户名枚举。
3. **实施多层抗暴力猜测与真 MFA**：在服务端对单账号失败次数与全局异常速率叠加指数退避或验证码挑战，不轻信客户端可控请求头；MFA 必须绑定服务端预认证状态、限制单次挑战重试次数，并在升级为正式会话时轮换会话 ID。
4. **加固辅助认证链路**：密码重置与持久化登录令牌均须由密码学安全随机数生成器（CSPRNG）产生，服务端仅存摘要值，设置短过期时间并在密码变更或登出时吊销全部既有会话。

> [!TIP]
> **逆向视角衔接（DevTools 调试登录逻辑）**：在 Chrome DevTools 的 `Sources` 面板中，可以通过添加 **XHR/Fetch Breakpoints**（例如匹配 `/login` 或 `/mfa` 路径片段）精准拦住前端发起认证请求的瞬间，沿着 **Call Stack（调用栈）** 与 **Scope（作用域）** 快速厘清前端如何序列化表单字段、附加防 CSRF 令牌以及处理后端返回的认证状态码。将该客户端调用链与后端会话状态机对照审查，是排查认证边界疏漏的高效方法。

---

## 课后动手小练习

### 练习 1：HTTP 响应审计——识别用户名枚举与 Cookie 加固缺失

在授权审查某应用登录接口时，通过 Chrome DevTools `Network` 面板观察到以下现象：

- 提交未注册账号时，接口在 15ms 内返回 `HTTP 200` 及文案 `"Account does not exist"`；
- 提交已注册账号但错误口令时，接口在 180ms 后返回 `HTTP 200` 及文案 `"Incorrect password"`；
- 登录成功时，响应头返回 `Set-Cookie: session=abc123; Path=/`。

请指出上述现象反映出的三类认证安全问题及对应修复方向。

<details>
<summary>点击查看参考答案与解析</summary>

存在三类典型问题：

1. **显式文案用户名枚举**：接口区分返回 `"Account does not exist"` 与 `"Incorrect password"`，直接泄露账号注册状态。修复方式为统一返回泛化错误语义（如 `401 Unauthorized` 与 `"用户名或口令无效"`）。
2. **时序侧信道用户名枚举**：不存在账号未执行口令派生计算导致响应显著更快（15ms vs 180ms）。修复方式为账号不存在时也执行同等计算开销的虚拟慢哈希与恒定时间比对。
3. **会话 Cookie 缺少安全属性**：`Set-Cookie` 缺少 `HttpOnly`、`Secure` 与 `SameSite` 标志，且需确认会话值由高熵 CSPRNG 生成并在登录时强制轮换。

</details>

### 练习 2：架构评估——为什么可逆编码的“记住我”Cookie 不可接受？

某老旧系统为了实现“30 天免登录”，将用户登录后的 Cookie 值设为 `Base64(username + ":" + MD5(password))`，并在后续请求中解码核验。请从防御性架构角度分析其隐患并给出安全替代设计。

<details>
<summary>点击查看参考答案与解析</summary>

该设计存在多重根本缺陷：第一，Base64 属于公开编码而非加密，一旦 Cookie 暴露即可直接还原用户名与弱口令哈希；第二，将认证令牌与用户口令直接绑定，缺少独立失效控制，且快速无盐 MD5 摘要极易受离线字典比对威胁。

**安全替代设计**：采用“**随机 Selector + 高熵随机 Validator**”模式——服务端通过 CSPRNG 生成彼此独立的随机标识与校验值，数据库中仅存储 `selector`、`hash(validator)`、关联 `user_id` 与过期时间；校验时使用恒定时间比对，并在每次自动续期时轮换新令牌，用户修改口令或主动登出时立即吊销全部持久化记录。

</details>

### 练习 3：Burp Suite 审计分析——排查“锁定枚举”与 MFA 跳步隐患

在授权安全验收中，你使用 Burp Suite 对某新上线系统的认证流程进行测试，观测到以下两条现象：

1. 在 **Burp Intruder（Sniper 模式）** 中，针对未注册账号 `no_such_user_99` 与已注册测试账号 `qa_alice` 分别连续发送 5 次错误口令请求：`no_such_user_99` 的 5 次响应全部为 `HTTP 401`（耗时约 120ms）；而 `qa_alice` 在前 3 次返回 `HTTP 401`（耗时约 120ms），第 4、5 次却在 3ms 内直接返回 `HTTP 429`。
2. 在 **Burp Proxy -> HTTP history** 中发现，`POST /login` 口令校验通过后响应返回 `302 Found`（`Location: /login2`）并下发 `Set-Cookie: session=sid_v1`。将 `sid_v1` 复制到 **Burp Repeater** 后直接请求 `GET /api/profile`，服务端返回 `200 OK` 与账号资料；而走完 `POST /login2` 后，Cookie 仍保持为 `sid_v1` 未发生变化。

请分析上述两条现象各自对应的认证架构缺陷，并给出服务端修复方案。

<details>
<summary>点击查看参考答案与解析</summary>

两条现象分别暴露出三项核心架构缺陷：

1. **基于账号锁定的用户名枚举与永久锁定风险**：现象 1 表明失败计数与锁定标记直接耦合在用户表记录中，未注册账号不计入限流而真实账号在第 4 次直接跳过口令哈希返回 `429`，通过状态码与耗时骤降即可精确区分账号是否存在。**修复方案**：将限流与冷却表独立于用户表之外，按提交的归一化用户名字符串与可信来源维度统计失败次数，对存在与不存在账号在达到阈值后一致触发带 TTL 过期时间的 `429` 指数退避（避免永久锁定 DoS）。
2. **MFA 状态机跳步缺陷（Step Skipping）**：现象 2 表明第一阶段口令通过后直接签发了具备完整访问权限的正式会话，仅依赖 `302` 跳转引导至 `/login2`，受保护业务接口未核验 MFA 完成态。**修复方案**：第一阶段仅颁发受限的 `PRE_AUTH` 预认证会话，所有业务接口严格校验会话状态为 `AUTHENTICATED` 才允许放行。
3. **认证升级未轮换会话 ID**：完成 MFA 后沿用 `sid_v1` 未执行会话轮换，存在会话固定（Session Fixation）隐患。**修复方案**：MFA 验证通过后立即在服务端销毁旧预认证会话 `sid_v1`，并由 CSPRNG 重新签发高熵新会话标识。

</details>

<!-- NEXT_STEP_NAV_START -->
---

> ⬅️ 上一课：[GraphQL 协议原理、Schema 治理与服务端安全防护](./12-graphql.md) ｜ 📖 [本课目录](./README.md) ｜ ➡️ 下一课：[访问控制漏洞与权限提升](./07-access-control.md)
