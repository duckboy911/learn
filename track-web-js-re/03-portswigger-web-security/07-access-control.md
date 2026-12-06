# 访问控制漏洞与权限提升（Access control vulnerabilities and privilege escalation）

> 📍 **当前位置**：[首页](../../README.md) › [🧭 通关向导](../../LEARNING-PATH.md) › [补充支线](../README.md) › [W.5 PortSwigger Web 安全实验室（32 专题）](./README.md) › 第 5 / 32 课

> | 项目 | 内容 |
> | :--- | :--- |
> | **所属阶段** | [补充支线：Web / JavaScript 逆向方向](../README.md) |
> | **所属课程** | [W.3 PortSwigger Web Security Academy（全 32 个官网专题）](./README.md)（第 7 / 32 课） |
> | **原课程直达** | [Access control vulnerabilities and privilege escalation — PortSwigger Web Security Academy](https://portswigger.net/web-security/access-control) |
> | **时长 / 章节范围** | PortSwigger 官网专题（覆盖访问控制三维模型、垂直/水平/上下文越权成因、IDOR、平台与路由匹配差异、多步流程与头校验缺陷及服务端纵深防御） |
> | **前置知识** | 已完成第 6 课《身份认证漏洞（Authentication）》，理解 HTTP 无状态特性、Cookie/Session 绑定机制及基础 Web 路由原理 |
> | **资料溯源与严谨度标注** | 基于 PortSwigger Web Security Academy 官网专题正文与小节大纲编写；文内 Python 鉴权中间件代码为本地自建的防御性教学示例，用于阐明服务端权限校验原理，合法靶场练习请前往 PortSwigger 官方平台 |

---

## 本节学习目标

学完本课，你将能够：

1. 准确区分 **身份认证（Authentication）**、**会话管理（Session Management）** 与 **访问控制（Access Control）** 在 Web 请求链路中的职责边界。
2. 掌握 **垂直访问控制**、**水平访问控制** 与 **上下文相关访问控制** 三种核心安全模型，并识别对应的权限提升（Privilege Escalation）成因。
3. 理解前端隐蔽路径、客户端参数信任、代理与后端 URL 匹配差异、IDOR 以及多步骤流程校验缺失等典型架构缺陷。
4. 能够在服务端基于 **默认拒绝（Deny by Default）** 原则编写统一的身份、角色、对象归属与状态机多层鉴权逻辑，并建立系统化的授权安全审计视角。

---

## 核心英文术语对照表

| 英文术语 | 中文含义 | 本课核心理解 |
| :--- | :--- | :--- |
| **Access Control** | 访问控制 | 在确认用户身份后，决定该主体是否有权执行特定操作或访问特定资源的约束机制 |
| **Authorization** | 授权 / 鉴权 | 与认证（Authentication）相对，侧重判断“你是谁”之后的“你能做什么” |
| **Vertical Access Control** | 垂直访问控制 | 按角色或权限等级区分功能边界的机制（例如管理员与普通用户的功能隔离） |
| **Horizontal Access Control** | 水平访问控制 | 在同一权限等级下，限制用户仅能访问归属于自身的数据资源（如个人订单、账单） |
| **Context-dependent Access Control** | 上下文相关访问控制 | 结合业务状态机或操作先后顺序实施的权限限制（如已支付订单禁止再次修改商品） |
| **Privilege Escalation** | 权限提升 / 越权 | 用户实际获得了超出既定安全策略许可的功能操作权或他人资源访问权 |
| **IDOR (Insecure Direct Object Reference)** | 不安全的直接对象引用 | 应用直接使用客户端提交的对象标识符查询或操作内部数据，却未校验当前主体的归属权 |
| **Least Privilege** | 最小权限原则 | 仅授予用户或服务完成既定职责所必需的最小功能与数据权限 |
| **Separation of Duties** | 职责分离 | 将高风险操作拆分为独立角色协同完成，防止单一主体同时拥有审批与执行权 |
| **Deny by Default** | 默认拒绝原则 | 除非访问策略明确允许，否则所有路由与资源请求均默认返回拒绝（`403 Forbidden`） |

---

## 一、访问控制的架构定位与三维模型

在 Web 安全体系中，访问控制并非孤立模块，它建立在**身份认证**与**会话管理**之上：

- **身份认证（Authentication）**：核验请求发起者确实是其所宣称的身份。
- **会话管理（Session Management）**：在无状态的 HTTP 协议中，将后续一系列请求持续绑定到同一已认证用户。
- **访问控制（Access Control）**：依据业务、组织与合规策略，裁决该已认证用户对当前目标接口与资源是否具备操作许可。

由于访问控制规则需要由工程师将复杂的业务策略翻译为技术实现，设计疏漏极易引发高危安全风险。一次规范的服务端鉴权流程如下图所示：

```mermaid
flowchart LR
    C["客户端 HTTP 请求"] --> A["身份认证与会话解析"]
    A --> V["垂直校验：角色与功能边界"]
    V --> H["水平校验：数据层归属权绑定查询"]
    H --> S["上下文校验：业务状态机前提"]
    S --> OK["执行业务逻辑并返回 200"]
    A -.->|"无效会话"| E401["返回 401 Unauthorized"]
    V -.->|"角色无功能权限"| E403["返回 403 Forbidden"]
    H -.->|"不存在或非所有者"| E404["统一返回 404/403 模糊响应防枚举"]
    S -.->|"状态冲突"| E409["返回 409 Conflict"]
```

PortSwigger 将访问控制划分为三个互补维度：

1. **垂直访问控制（Vertical Access Controls）**：限制敏感功能仅对特定用户类型开放（如后台管理面板仅对管理员开放），常用于落地最小权限与职责分离策略。
2. **水平访问控制（Horizontal Access Controls）**：限制同类型数据仅对特定所有者开放（如用户只能查看自己的交易记录，而不能访问同级其他用户的记录）。
3. **上下文相关访问控制（Context-dependent Access Controls）**：依据应用当前状态或交互顺序施加约束，防止用户跳过前置条件或在错误阶段触发受限操作（例如付款完成后仍修改购物车明细）。

> [!TIP]
> **逆向视角衔接**：在浏览器 Chrome DevTools（`Sources` / `Network`）中分析单页应用（SPA）时，你会经常看到前端 JavaScript 根据 `user.role` 条件渲染或隐藏管理按钮、禁用表单。必须牢记：**前端界面隐藏只属于交互体验（UX），绝不等同于访问控制**。真实的安全边界只能落在服务端每次收到 HTTP 请求时的独立鉴权逻辑中。

---

## 二、常见访问控制缺陷的架构成因与协议解析对照

当服务端未能完整落实上述三维校验时，就会产生失效的访问控制（Broken Access Control）。对照 PortSwigger 官方专题体系，下面按核心漏洞分类逐一剖析其架构根因、HTTP 协议交互表现与解析链路差异。

### 2.1 未受保护的敏感功能（Unprotected Functionality）

最基础的垂直访问控制缺陷源于**“隐蔽即安全”（Security by Obscurity）**的错误假设——研发团队没有在管理接口上实施服务端角色检查，而是误以为只要普通用户不知道入口 URL，管理功能就安全。在实际工程中，这类“隐蔽路径”通常会通过两条常见渠道暴露：

1. **通过 `robots.txt` 或站点清单暴露路径**：运维人员为了阻止搜索引擎收录后台，常将管理目录写入站点根目录的 `/robots.txt`（例如 `Disallow: /administrator-panel`）。但 `robots.txt` 本身是公开可读的标准文本文件，并不具备任何访问限制能力。
2. **在前端 JavaScript 代码中硬编码“不可预测”路径**：部分系统为了规避常规目录命名，会生成带有随机后缀的后台路径（如 `/admin-a9f3k2`），却在前端页面脚本中为了方便条件渲染而直接写明该路径：

```javascript
// 前端模板或打包脚本中的典型隐患示意
var isAdmin = false;
if (isAdmin) {
    var topLinksTag = document.getElementsByTagName("div")[0];
    var adminPanelTag = document.createElement("a");
    adminPanelTag.setAttribute("href", "/admin-a9f3k2");
    adminPanelTag.innerText = "Admin panel";
    topLinksTag.append(adminPanelTag);
}
```

尽管普通用户浏览页面时界面上不会渲染该链接，但前端 HTML 与 JS 源码对浏览器完全透明，打开 DevTools `Sources` 面板即可看到完整路径。只要后端路由 `/admin-a9f3k2` 自身缺少角色鉴权，任意已登录甚至未登录请求均可直接抵达该功能。

### 2.2 基于客户端参数的访问控制缺陷（Parameter-Based Access Control）

另一类高发架构缺陷是应用在用户登录时确定了身份与角色，随后却将角色标识下发并保存至**客户端可控位置**（普通 Cookie、隐藏表单字段或查询参数），并在后续请求中直接依据客户端回传的参数值做权限裁决：

```http
# 缺陷模式 A：直接依据客户端 Cookie 中的角色标志鉴权
GET /admin HTTP/1.1
Host: app.example.test
Cookie: session=opaque_sid_9182; Admin=false

# 缺陷模式 B：通过查询参数或请求体中的 roleid 控制权限等级
POST /account/update-profile HTTP/1.1
Host: app.example.test
Cookie: session=opaque_sid_9182
Content-Type: application/json

{"email": "alice@example.test", "roleid": 1}
```

此外，在现代前后端分离架构中，还常见与 **Mass Assignment（批量赋值）** 叠加的衍生形态：当修改个人资料的接口直接将前端提交的整个 JSON 对象绑定到后端用户数据模型时，如果后端未采用显式 DTO 字段白名单过滤 `roleid`、`isAdmin` 等特权属性，客户端在更新邮箱的同时附带角色字段便可能改写持久化权限。

**架构防御要点**：角色、权限位与用户主体标识必须完全托管在服务端受信任的会话存储（或经服务端签名的不可篡改令牌并配合后端实时权限校验）中；所有业务接口必须忽略客户端传入的任何角色声明字段。

### 2.3 平台配置失误导致的访问控制失效（Platform Misconfiguration）

许多中大型系统会在反向代理、API 网关或应用服务器外层部署统一的访问控制规则，而后端业务控制器本身未做重复校验。一旦代理层与后端框架对 HTTP 头或请求方法的处理约定存在偏差，外围拦截规则就会出现逻辑盲区。

#### （1）路由覆盖请求头引发的解析分歧（`X-Original-URL` / `X-Rewrite-URL`）

部分后端框架（如部分配置下的 Symfony、Zend 或历史 IIS 重写模块）为了兼容老旧反向代理，支持通过非标准 HTTP 请求头 **`X-Original-URL`** 或 **`X-Rewrite-URL`** 覆写请求行中的目标路径。当外围反向代理仅按 HTTP 请求行中的路径（例如 `/`）执行访问策略拦截，而后端框架却以 `X-Original-URL` 指定的路径（例如 `/admin/users`）路由至对应控制器时，就会产生严重的解析不一致：

```http
# 外围代理与后端路由解析分歧示意
GET / HTTP/1.1
Host: app.example.test
X-Original-URL: /admin/users
Cookie: session=opaque_sid_9182
```

| 处理阶段 | 实际检查的字段 | 解析结果与行为 |
| :--- | :--- | :--- |
| **前端反向代理 / 网关** | 请求行路径 `/` | 命中公开首页规则 -> **放行转发至后端** |
| **后端应用框架** | 请求头 `X-Original-URL: /admin/users` | 覆写内部路由目标 -> **分发至未二次鉴权的管理控制器** |

**加固原则**：边界反向代理必须主动清除客户端传入的 `X-Original-URL`、`X-Rewrite-URL` 等内部路由覆写头；后端应用框架应显式禁用外部覆写头解析，并在控制器内部独立完成角色鉴权。

#### （2）基于 HTTP 方法的网关拦截规则绕过

部分平台配置采用“HTTP 方法 + 路径”组合来限制敏感端点，例如网关规则仅拦截对管理接口的 `POST` 请求：

```text
# 典型的脆弱前端访问控制规则示意
DENY: POST, /admin/deleteUser
```

如果后端框架的路由映射未严格限定允许的 HTTP 方法（例如同时响应 `GET` 与 `POST`，或支持通过 `X-HTTP-Method-Override` / `_method` 参数在应用层将 `GET`/`POST` 语义转换），那么只需变更请求行方法（例如改用 `GET /admin/deleteUser?username=bob` 或框架可识别的其他方法），即可避开外围针对 `POST` 的单点阻断规则，直接命中后端业务逻辑。

**加固原则**：路由策略应遵循“**默认拒绝 + 方法白名单**”（仅放行明确声明的方法，未声明方法一律返回 `405 Method Not Allowed`），并在控制器逻辑层统一完成鉴权，而非依赖代理层枚举式 `DENY` 规则。

### 2.4 代理与后端的 URL 匹配分歧（URL-Matching Discrepancies）

即使没有路由覆写头，不同 Web 服务器、反向代理（Nginx、Apache、CDN WAF）与后端框架（如 Spring、ASP.NET、Express）在 URL 规范化（Normalization）细节上也经常存在微妙差异：

1. **大小写敏感性差异**：前端网关或代理层可能按**区分大小写**的方式匹配黑名单规则 `/admin/deleteUser`，而后端平台（如部分 Windows/IIS 或配置为忽略大小写的路由引擎）却将 `/ADMIN/DELETEUSER` 或 `/Admin/DeleteUser` 视为等价路径放行。
2. **尾随斜杠与任意后缀差异**：在部分版本或默认配置的 Spring 框架中，路由匹配选项（如历史版本的 `useTrailingSlashMatch` 或 `useSuffixPatternMatch`）会将 `/admin/deleteUser/` 甚至 `/admin/deleteUser.anything` 映射到与 `/admin/deleteUser` 相同的控制器方法；若前端代理仅做精确字符串匹配 `/admin/deleteUser`，这类变体路径就会绕过外围规则。
3. **路径段与编码规范化差异**：诸如双斜杠（`//admin`）、相对段（`/public/../admin`）或分号矩阵参数（`/admin;v=1/users`，常见于 Servlet 容器与 Nginx 组合架构）在不同层级的剥离顺序不一致，同样会导致外围规则失效。

| URL 变体形态 | 前端代理（严格精确匹配 `/admin/deleteUser`） | 宽松后端框架（未做统一规范化） | 根治方案 |
| :--- | :--- | :--- | :--- |
| `/ADMIN/deleteUser` | 未命中拦截规则（放行） | 大小写不敏感匹配至管理控制器 | 前后端统一规范化为小写或在应用控制器内直接鉴权 |
| `/admin/deleteUser/` | 未命中精确路径（放行） | 启用尾随斜杠等价匹配至管理控制器 | 禁用宽松后缀/尾随斜杠隐式匹配，按控制器注解鉴权 |
| `/admin/deleteUser.json` | 未命中精确路径（放行） | 后缀模式匹配至同一控制器 | 显式关闭 Suffix Pattern Matching 并收紧路由白名单 |

### 2.5 水平越权、IDOR 与水平转垂直链式升级

**不安全的直接对象引用（IDOR, Insecure Direct Object Reference）** 是水平访问控制失效最常见的表现形式：应用直接使用客户端提交的资源标识符（如 `?id=1002`、`/api/invoices/1002` 或文件名）检索数据，却未验证该对象是否归属于当前登录用户。

```http
# 存在 IDOR 缺陷的接口请求示意
GET /api/orders/1002 HTTP/1.1
Host: app.example.test
Cookie: session=alice_valid_session
```

```sql
-- 存在缺陷的查询：仅按客户端传入的对象 ID 检索，缺失主体归属约束
SELECT order_id, owner_id, amount, shipping_address
FROM orders
WHERE order_id = ?;

-- 安全的数据层绑定查询：将对象 ID 与当前服务端会话主体强制联合过滤
SELECT order_id, owner_id, amount, shipping_address
FROM orders
WHERE order_id = ? AND owner_id = ?;
```

工程实践中常见两个认知误区：

1. **误将随机 GUID / UUID 等同于访问控制**：将自增整数 ID（`1001`、`1002`）替换为随机 UUID（如 `7f3c9d12-4b8e-...`）确实能增加盲猜难度，但**绝不能替代服务端归属权校验**。只要其他用户的 UUID 在评论作者链接、公开资料页、共享文件 URL 或前端接口响应中出现，缺少归属校验的接口依然会产生完整 IDOR 暴露。
2. **忽视“水平越权 -> 垂直越权”的链式升级**：如果普通用户通过水平越权读取了高权限账号（如 `administrator`）的个人资料接口、API 密钥、预设密码字段或未脱敏的找回凭据，原本局限于同级数据的水平越权就会立即演变为最高权限接管。

### 2.6 多步骤流程、Referer 与地理位置校验缺陷

1. **多步骤流程（Multi-Step Processes）越权**：很多敏感操作（如调整用户角色、大额资金转账、审批发布）被拆分为多个连续 HTTP 步骤：
   - **步骤 1**：`GET /admin-roles`（校验管理员权限，展示角色调整表单）；
   - **步骤 2**：`POST /admin-roles`（提交目标用户与新角色，返回二次确认页面，校验了管理员权限）；
   - **步骤 3**：`POST /admin-roles`（携带 `confirmed=true` 真正写入数据库）。

   若研发人员误以为“只要前两步拦住了非管理员，普通用户就不可能进入第三步”，而在步骤 3 的处理分支遗漏了独立的角色校验与服务端前置状态断言，直接构造步骤 3 的 HTTP 请求即可跨越前置界面完成权限变更。

2. **依赖 `Referer` 请求头的访问控制**：部分老旧后台允许对主管理页 `/admin` 执行严格鉴权，但对子接口（如 `/admin-roles`）仅检查请求头是否包含 `Referer: https://app.example.test/admin`。由于 `Referer` 完全由客户端浏览器或 HTTP 客户端自行构造，将其作为授权凭据属于典型的信任边界错位。
3. **依赖地理位置（Location-Based）的访问控制**：部分内容分发或合规控制仅依据来源 IP 的地理库归属地判定访问权限。由于客户端可通过代理节点、VPN 或云端出口改变网络出口特征，地理位置信号仅适合作为辅助风控或区域内容提示，绝不能作为核心业务授权的唯一依据。

### 2.7 常见访问控制缺陷与防御原则总览

| 缺陷类别 | 核心架构根因 | 正确防御原则 |
| :--- | :--- | :--- |
| **未保护功能 / 前端隐藏** | 将界面可见性、`robots.txt` 或 JS 硬编码路径误当作安全边界 | 所有受限端点统一接入服务端鉴权中间件，杜绝“隐蔽即安全” |
| **客户端参数鉴权 / 批量赋值** | 信任 Cookie、查询参数或 JSON 请求体中可控的角色/权限字段 | 角色与权限仅从服务端签名会话或数据库查询；更新接口使用 DTO 白名单 |
| **平台配置与路由覆写分歧** | 权限校验仅前置在代理层，与后端覆写头或 HTTP 方法路由规则脱节 | 边界层剥离 `X-Original-URL` / `X-Rewrite-URL`，后端按方法白名单并在控制器内强制鉴权 |
| **URL 匹配与规范化分歧** | 代理与后端对大小写、尾随斜杠、后缀或路径段的解析口径不一致 | 禁用宽松路由变体匹配，在应用框架路由绑定与业务控制器层落实最终权限边界 |
| **IDOR / 水平越权** | 按外部 ID（含 UUID）查表时未绑定当前登录主体，或区分 `404`/`403` 造成枚举 | 查询条件强制附加 `owner_id == session.user_id` 联合过滤并统一模糊响应 |
| **多步流程 / Referer / 地域校验** | 跳过中间步骤未复核权限，或轻信客户端请求头与网络出口特征 | 每一步独立执行角色与状态机前置校验，绝不将 `Referer` 等客户端头作为授权凭证 |

> [!WARNING]
> **常见避坑指南**：切勿把 `robots.txt`、前端路由守卫（Vue Router / React Router）、不可预测 UUID 或 `Referer` 请求头当作访问控制防线；同时避免只在反向代理层做单点路径拦截——只要业务代码内部缺少统一鉴权，任何路由覆写头、HTTP 方法切换或 URL 规范化差异都会直接击穿外围防护。

---

## 三、本地可复现实验：服务端多层鉴权防御示例

下面通过一段不依赖第三方库的 Python 3 本地示例（`access_control_guard_demo.py`），完整演示如何在一个订单修改接口中严格按照与第一节流程图一致的顺序落实：**身份认证、忽略客户端伪造角色、垂直功能权限校验、数据访问层归属权联合过滤（消除对象存在性枚举）以及上下文状态机约束**。

```python
from dataclasses import dataclass
from typing import Dict, Optional, Set

# 1. 模拟服务端受信任的会话存储（真实场景中存于加密签名会话或 Redis）
@dataclass(frozen=True)
class SessionUser:
    user_id: str
    role: str  # 仅由服务端认证后写入，绝不从客户端参数读取


# 2. 模拟受保护的业务资源：订单记录
@dataclass
class Order:
    order_id: str
    owner_id: str
    status: str  # "DRAFT" | "PAID"
    amount: int


# 3. 显式声明接口允许的角色白名单（默认拒绝未声明角色）
ORDER_UPDATE_ALLOWED_ROLES: Set[str] = {"member", "admin"}

SESSIONS: Dict[str, SessionUser] = {
    "sess_alice": SessionUser(user_id="u_alice", role="member"),
    "sess_auditor": SessionUser(user_id="u_auditor", role="auditor"),
    "sess_admin": SessionUser(user_id="u_admin", role="admin"),
}

ORDERS: Dict[str, Order] = {
    "ord_1001": Order(order_id="ord_1001", owner_id="u_alice", status="DRAFT", amount=120),
    "ord_1002": Order(order_id="ord_1002", owner_id="u_bob", status="PAID", amount=350),
}


def authenticate(session_token: str) -> Optional[SessionUser]:
    """根据服务端会话表解析当前已认证主体"""
    return SESSIONS.get(session_token)


def query_order_scoped(order_id: str, actor: SessionUser) -> Optional[Order]:
    """数据查询层归属权绑定：等价于 SQL 中的 WHERE id = ? AND (is_admin OR owner_id = ?)

    安全关键点：将对象检索与归属权过滤合并在数据访问层。
    当记录不存在或归属于他人时均返回 None，从而在对外响应中消除“404 vs 403”的对象 ID 存在性枚举侧信道。
    """
    order = ORDERS.get(order_id)
    if order is None:
        return None
    if actor.role == "admin" or order.owner_id == actor.user_id:
        return order
    return None


def update_order_secure(
    session_token: str,
    order_id: str,
    new_amount: int,
    client_claimed_role: Optional[str] = None,  # 演示：即使客户端附带该参数也必须忽略
) -> str:
    """遵循默认拒绝（Deny by Default）的服务端多层鉴权实现"""
    # 第一层：身份认证校验（确认请求归属有效服务端会话）
    user = authenticate(session_token)
    if user is None:
        return "401 Unauthorized: 缺少有效登录会话"

    # 忽略客户端传入的 client_claimed_role，始终以服务端 session.role 为准
    _ = client_claimed_role

    # 第二层：垂直访问控制（先校验角色是否具备该接口功能权限，不接触底层业务数据）
    if user.role not in ORDER_UPDATE_ALLOWED_ROLES:
        return f"403 Forbidden: 角色 {user.role} 无权执行订单修改功能"

    # 第三层：水平访问控制（数据层按主体归属权联合过滤，防对象存在性枚举）
    order = query_order_scoped(order_id, user)
    if order is None:
        # 对“他人订单”与“不存在订单”返回完全一致的模糊响应（具体审计原因仅记入服务端日志）
        return "404 Not Found: 目标订单不存在或无权访问"

    # 第四层：上下文状态机校验（已支付订单禁止修改金额，防止流程绕过）
    if order.status != "DRAFT":
        return f"409 Conflict: 订单 {order_id} 当前状态为 {order.status}，禁止修改"

    # 所有边界均验证通过，执行业务变更
    order.amount = new_amount
    return f"200 OK: 订单 {order_id} 金额已由 {user.user_id} 更新为 {order.amount}"


if __name__ == "__main__":
    print("[场景1-合法操作] Alice 修改自己的草稿订单:")
    print(" ", update_order_secure("sess_alice", "ord_1001", 150))

    print("[场景2-垂直越权拦截] 只读审计员尝试调用修改接口（附带伪造参数也会被忽略）:")
    print(" ", update_order_secure("sess_auditor", "ord_1001", 1, client_claimed_role="admin"))

    print("[场景3-水平越权与存在性防枚举] Alice 访问他人订单 vs 不存在订单（响应语义完全一致）:")
    print("  他人订单:", update_order_secure("sess_alice", "ord_1002", 1, client_claimed_role="admin"))
    print("  空订单号:", update_order_secure("sess_alice", "ord_9999", 1))

    print("[场景4-上下文状态拦截] 管理员尝试修改已支付订单:")
    print(" ", update_order_secure("sess_admin", "ord_1002", 200))

    print("[场景5-未认证拦截] 匿名会话请求:")
    print(" ", update_order_secure("invalid_token", "ord_1001", 100))
```

在本地终端执行 `python3 access_control_guard_demo.py`，输出如下：

```text
[场景1-合法操作] Alice 修改自己的草稿订单:
  200 OK: 订单 ord_1001 金额已由 u_alice 更新为 150
[场景2-垂直越权拦截] 只读审计员尝试调用修改接口（附带伪造参数也会被忽略）:
  403 Forbidden: 角色 auditor 无权执行订单修改功能
[场景3-水平越权与存在性防枚举] Alice 访问他人订单 vs 不存在订单（响应语义完全一致）:
  他人订单: 404 Not Found: 目标订单不存在或无权访问
  空订单号: 404 Not Found: 目标订单不存在或无权访问
[场景4-上下文状态拦截] 管理员尝试修改已支付订单:
  409 Conflict: 订单 ord_1002 当前状态为 PAID，禁止修改
[场景5-未认证拦截] 匿名会话请求:
  401 Unauthorized: 缺少有效登录会话
```

可以看到，安全鉴权的关键在于**顺序与边界的双重严谨**：
- 先基于服务端会话执行垂直功能角色拦截（如只读审计员 `auditor` 在接触具体订单记录前即被 `403` 拦下）；
- 再在数据访问层通过 `query_order_scoped` 将对象 ID 检索与 `owner_id` 归属过滤绑定，并对“对象不存在”与“无权访问他人对象”返回完全一致的模糊响应，消除“先查库返回 `404`、再鉴权返回 `403`”引发的对象 ID 存在性枚举侧信道；
- 最后由服务端状态机断言业务阶段前提（仅 `DRAFT` 态允许变更金额）。

---

## 四、纵深防御架构与系统化安全审计实操

访问控制缺陷很难仅靠事后打补丁根治，必须从权限模型抽象、框架集中治理到上线前权限矩阵验证建立全生命周期防线。

### 4.1 集中化 RBAC 与 ABAC 权限模型设计

在工程落地中，应杜绝在各个业务函数里零散编写 `if user.role == "admin"` 之类的硬编码判断，转而采用集中式权限策略引擎：

| 权限模型 | 核心决策维度 | 适用场景 | 典型策略表达 |
| :--- | :--- | :--- | :--- |
| **RBAC（基于角色的访问控制）** | `Subject(主体)` -> `Role(角色)` -> `Permission(功能权限)` | 解决**垂直访问控制**与组织职能隔离（如管理员、审核员、普通会员） | 角色 `editor` 拥有 `article:create` 与 `article:update` 权限 |
| **ABAC（基于属性的访问控制）** | 综合评估主体属性（部门、租户、等级）、资源属性（所有者、密级、状态）与环境属性（时间、内网来源） | 解决**水平访问控制**与**上下文相关访问控制**（多租户隔离、订单状态约束、跨部门审批） | 允许 `action == "update"` 当且仅当 `resource.owner_id == subject.id` 且 `resource.tenant_id == subject.tenant_id` 且 `resource.status == "DRAFT"` |

生产架构通常采用 **“RBAC 管功能入口 + ABAC / 数据层作用域管对象与状态”** 的组合方案：
1. **全局默认拒绝（Deny by Default）**：所有路由默认要求已认证且具备显式声明的权限标记；仅对登录、健康检查等极少数端点显式标注 `@Public`。
2. **数据访问层强制租户与归属作用域（Scoped Repository）**：在 ORM 或数据访问层封装类似 `find_by_id_for_actor(id, actor)` 的强制方法，从根源避免开发者遗漏 `owner_id` 或 `tenant_id` 过滤条件，并对“不存在”与“无权访问”统一返回模糊响应。
3. **前后端边界与路由一致性加固**：反向代理严格剥离不可信覆写头（`X-Original-URL`、`X-Rewrite-URL`、`X-HTTP-Method-Override`）；应用框架关闭宽松尾随斜杠与后缀匹配；多步骤敏感操作在服务端维护状态机并要求每一步独立鉴权。
4. **不可预测标识符作为辅助纵深**：对外暴露的对象 ID 使用高熵 UUIDv4 或不透明映射编码，降低枚举风险，但始终以服务端归属权校验作为主防线。

### 4.2 基于“权限矩阵”的授权安全审计工作流

在合法授权的研发自测、预发验收或官方靶场分析中，推荐构建系统化的**权限矩阵（Authorization Matrix）**，结合 **Burp Suite** 与 **Chrome DevTools** 执行覆盖“垂直 + 水平 + 上下文”的交叉回归验证：

| 测试端点与方法 | 匿名访客 | 普通用户 A（资源所有者） | 普通用户 B（同级非所有者） | 只读审计员 | 系统管理员 | 预期状态前提 |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- |
| `GET /api/orders/{id}` | `401` | `200` | `404`（模糊拒绝） | `200`（只读） | `200` | 任意有效状态 |
| `PUT /api/orders/{id}` | `401` | `200`（仅 `DRAFT`） | `404`（模糊拒绝） | `403` | `200`（仅 `DRAFT`） | `status == DRAFT`，否则 `409` |
| `POST /admin/roles`（确认步） | `401` | `403` | `403` | `403` | `200` | 需具备前置步骤上下文与管理员会话 |

实操审计按以下四步推进：

1. **全量端点与隐蔽路由盘点**：先以最高权限账号完整浏览业务功能，通过 **Burp Proxy -> HTTP history** 归档所有请求（含多步流程的每一步），同时在 Chrome DevTools `Sources` 面板审计前端打包后的路由表、API 封装层与条件渲染分支，补充界面未直接展示的隐藏端点与 `robots.txt` 线索。
2. **跨角色会话重放（垂直与水平核验）**：将高权限会话捕获的请求发送至 **Burp Repeater**（或配合自动重放扩展按矩阵批量比对），依次替换为低权限会话 Cookie、同级另一测试账号 Cookie 及空会话，核查服务端是否严格按权限矩阵返回 `401`/`403`/`404`。
3. **协议解析边界与参数篡改复核**：针对受外围代理保护的敏感路由，专项核验变更 HTTP 方法（如 `POST` 改 `GET`）、添加路由覆写头（`X-Original-URL` / `X-Rewrite-URL`）、切换路径大小写或尾随斜杠、以及在请求中注入 `roleid` / `Admin=true` 或伪造 `Referer` 头时，后端控制器是否依然稳定拒绝。
4. **状态机跳步复核**：直接重放多步骤工作流的最后一步提交请求（不经过前置确认页），以及针对已终态业务对象（如已支付订单、已关闭工单）发起修改请求，确认服务端上下文状态机校验不可跨越。

> [!TIP]
> **逆向视角衔接**：阅读前端打包后的 API 客户端模块（如 `axios` / `fetch` 封装层）时，按 REST 资源与业务状态梳理出所有后端端点，再与后端权限注解逐一对照，是研发自查与白盒审计中发现“前端未露出但后端遗漏鉴权”的高效途径。

---

## 课后动手小练习

### 练习 1：代码审计——识别缺失的权限边界

某电商后端提供了一个查看电子发票详情的接口，伪代码如下：

```python
def get_invoice(request):
    invoice_id = request.query["id"]
    invoice = db.query("SELECT * FROM invoices WHERE id = ?", invoice_id)
    return json_response(invoice)
```

请从访问控制三维模型出发，指出该接口存在哪类权限缺陷，并说明核心修复方向。

<details>
<summary>点击查看参考答案与解析</summary>

该接口存在典型的水平访问控制缺陷（IDOR）：它仅凭客户端传入的 `invoice_id` 直接检索并返回记录，既未验证用户登录状态，也未校验该发票是否归属于当前会话主体。修复核心是在认证通过后，从服务端会话读取受信任的 `user_id`，并将归属条件（`owner_id = session.user_id`）强制绑定到数据库查询或对象访问策略中；同时对“记录不存在”与“无权访问他人记录”返回统一的模糊响应，防止发票编号存在性枚举。

</details>

### 练习 2：架构评估——为什么“前端路由守卫 + 代理层路径规则”仍不够安全？

某团队在前端 SPA 中隐藏了管理员入口，并在 Nginx 反向代理上针对某固定管理路径添加了访问限制，但后端业务控制器本身没有编写角色鉴权代码。请分析这种架构存在哪些根本隐患。

<details>
<summary>点击查看参考答案与解析</summary>

前端隐藏仅作用于浏览器界面展示，且前端打包脚本中往往残留路由定义，无法约束直接发往后端的 HTTP 请求；而仅在反向代理层做静态路径拦截，容易因代理与后端框架在 URL 大小写、尾随斜杠、扩展名后缀、HTTP 方法约束或 `X-Original-URL` / `X-Rewrite-URL` 路由覆写头处理上的解析分歧而被绕过。稳健的做法是遵循纵深防御与默认拒绝原则，在代理层剥离不可信覆写头的同时，在后端应用层控制器或统一鉴权中间件中独立完成角色与资源校验。

</details>

### 练习 3：协议审计——排查平台配置分歧与多步流程越权

在一次授权预发验收中，安全工程师通过 Burp Suite 发现了以下两条异常现象：

1. 外围网关配置了规则 `DENY: POST, /admin/deleteUser`，直接发送 `POST /admin/deleteUser` 时普通用户收到 `403`；但发送 `GET /` 并附带请求头 `X-Original-URL: /admin/deleteUser`（或直接切换为 `GET /admin/deleteUser?username=test_user`）时，请求竟然抵达了后端删除逻辑。
2. 角色变更流程分为“选择用户 -> 确认页面 -> 提交 `POST /admin-roles`（含 `confirmed=true`）”三步。普通用户访问第 1 步返回 `403`，但直接向第 3 步发送 `POST /admin-roles` 请求并附加 `Referer: https://app.example.test/admin` 后却返回 `200 OK`。

请分别指出这两条现象背后的访问控制架构缺陷，并给出服务端修复方案。

<details>
<summary>点击查看参考答案与解析</summary>

两条现象分别暴露出以下核心缺陷与修复要点：

1. **平台配置失误与路由覆写/方法匹配分歧**：外围网关仅基于请求行路径与单一 `POST` 方法实施黑名单拦截，而后端框架同时解析了客户端可控的 `X-Original-URL` 覆写头且未严格限定 HTTP 方法，控制器自身也缺失鉴权。**修复方案**：在反向代理边界剥离客户端传入的 `X-Original-URL` / `X-Rewrite-URL` 等内部头并在后端框架禁用该特性；对变更状态的接口仅允许明确的 HTTP 方法白名单（如仅 `POST`/`DELETE`，其余返回 `405`）；最关键的是在后端控制器层强制实施独立的角色鉴权中间件。
2. **多步骤流程鉴权遗漏与错误的 `Referer` 信任边界**：应用仅在流程首步检查了管理员角色，而在最终生效的第 3 步遗漏了服务端角色校验与前置状态校验，甚至错误地用客户端可随意伪造的 `Referer` 请求头作为访问前提。**修复方案**：移除对 `Referer` 头的权限依赖，在多步流程的**每一个**服务端端点上都独立核验当前会话角色（RBAC）以及服务端持久化或会话绑定的前置确认状态机，确保无法跳步触发敏感操作。

</details>

<!-- NEXT_STEP_NAV_START -->
---

> ⬅️ 上一课：[身份认证漏洞与安全认证架构设计](./06-authentication.md) ｜ 📖 [本课目录](./README.md) ｜ ➡️ 下一课：[跨站脚本漏洞原理、浏览器解析与防御](./13-cross-site-scripting.md)
