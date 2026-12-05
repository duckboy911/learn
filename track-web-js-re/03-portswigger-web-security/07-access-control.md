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
    V --> H["水平校验：资源归属权比对"]
    H --> S["上下文校验：业务状态机前提"]
    S --> OK["执行业务逻辑并返回 200"]
    A -.->|"无效会话"| E401["返回 401 Unauthorized"]
    V -.->|"角色不足"| E403["返回 403 Forbidden"]
    H -.->|"非资源所有者"| E403
    S -.->|"状态冲突"| E409["返回 409 Conflict"]
```

PortSwigger 将访问控制划分为三个互补维度：

1. **垂直访问控制（Vertical Access Controls）**：限制敏感功能仅对特定用户类型开放（如后台管理面板仅对管理员开放），常用于落地最小权限与职责分离策略。
2. **水平访问控制（Horizontal Access Controls）**：限制同类型数据仅对特定所有者开放（如用户只能查看自己的交易记录，而不能访问同级其他用户的记录）。
3. **上下文相关访问控制（Context-dependent Access Controls）**：依据应用当前状态或交互顺序施加约束，防止用户跳过前置条件或在错误阶段触发受限操作（例如付款完成后仍修改购物车明细）。

> [!TIP]
> **逆向视角衔接**：在浏览器 Chrome DevTools（`Sources` / `Network`）中分析单页应用（SPA）时，你会经常看到前端 JavaScript 根据 `user.role` 条件渲染或隐藏管理按钮、禁用表单。必须牢记：**前端界面隐藏只属于交互体验（UX），绝不等同于访问控制**。真实的安全边界只能落在服务端每次收到 HTTP 请求时的独立鉴权逻辑中。

---

## 二、常见访问控制缺陷的架构成因

当服务端未能完整落实上述三维校验时，就会产生失效的访问控制（Broken Access Control）。理解以下核心成因，有助于在代码审计与系统设计阶段精准消除隐患：

### 2.1 垂直越权（Vertical Privilege Escalation）的典型根因

- **未受保护的敏感功能**：依赖“隐蔽即安全”（Security by Obscurity），仅通过隐藏链接或使用偏僻路径隔离管理接口，却未在服务端核验角色。
- **基于客户端参数的权限判断**：将角色标识存放在普通 Cookie、隐藏表单域或请求参数中并直接轻信回传值，而非以服务端会话为准。
- **平台配置与 URL 匹配差异**：前端代理层与后端框架对路径大小写、尾随斜杠、HTTP 方法或路由覆盖头的解析规则不一致，导致代理层放行而后端执行受保护逻辑。

### 2.2 水平越权、链式越权与 IDOR

- **水平越权与 IDOR**：按客户端提交的对象编号直接查询数据，却遗漏对当前会话归属权的校验；使用随机 UUID 仅增加猜测成本，无法替代归属核验。
- **水平转垂直越权**：当水平越权暴露高权限账号的私有凭据或重置信息时，风险会由数据访问升级为特权功能接管。

### 2.3 多步骤流程、Referer 与地理位置校验缺陷

- **多步骤流程越权**：仅在流程首步检查权限，默认后续确认步骤不可直达，导致跳过前置步骤即可触发敏感操作。
- **依赖 `Referer` 或地理位置信号**：客户端可随意构造请求头或网络出口特征，不能将其作为独立授权凭证。

| 缺陷类别 | 核心架构根因 | 正确防御原则 |
| :--- | :--- | :--- |
| **未保护功能 / 前端隐藏** | 将界面可见性或路径隐蔽性误当作安全边界 | 所有受限端点统一接入服务端鉴权中间件 |
| **客户端参数鉴权** | 信任请求中可被篡改的角色/权限字段 | 角色与权限仅从服务端签名会话或数据库查询 |
| **网关与后端路由不一致** | 权限校验仅前置在代理层，与后端路由解析脱节 | 规范化路径规则，并在应用层控制器实施最终校验 |
| **IDOR / 水平越权** | 按外部 ID 查表时未绑定当前登录主体 | 查询条件强制附加 `owner_id == session.user_id` |
| **多步流程 / Referer 校验** | 跳过中间步骤未复核权限，或轻信客户端请求头 | 每一步独立鉴权并结合服务端状态机校验前置状态 |

> [!WARNING]
> **常见避坑指南**：切勿把 `robots.txt`、前端路由守卫（Vue Router / React Router）或自定义 HTTP 请求头当作访问控制防线；同时避免只在反向代理层做单点路径拦截——只要业务代码内部缺少统一鉴权，任何解析差异都会直接击穿外围防护。

---

## 三、本地可复现实验：服务端多层鉴权防御示例

下面通过一段不依赖第三方库的 Python 3 本地示例（`access_control_guard_demo.py`），完整演示如何在一个订单修改接口中同时落实**认证校验、忽略客户端伪造角色、垂直/水平权限比对以及上下文状态机约束**。

```python
from dataclasses import dataclass
from typing import Dict, Optional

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

SESSIONS: Dict[str, SessionUser] = {
    "sess_alice": SessionUser(user_id="u_alice", role="member"),
    "sess_admin": SessionUser(user_id="u_admin", role="admin"),
}

ORDERS: Dict[str, Order] = {
    "ord_1001": Order(order_id="ord_1001", owner_id="u_alice", status="DRAFT", amount=120),
    "ord_1002": Order(order_id="ord_1002", owner_id="u_bob",   status="PAID",  amount=350),
}

def authenticate(session_token: str) -> Optional[SessionUser]:
    """根据服务端会话表解析当前已认证主体"""
    return SESSIONS.get(session_token)

def update_order_secure(
    session_token: str,
    order_id: str,
    new_amount: int,
    client_claimed_role: Optional[str] = None,  # 演示：即使客户端附带该参数也必须忽略
) -> str:
    """遵循默认拒绝（Deny by Default）的服务端多层鉴权实现"""
    # 第一层：认证校验（确认请求归属有效服务端会话）
    user = authenticate(session_token)
    if user is None:
        return "401 Unauthorized: 缺少有效登录会话"

    # 忽略客户端传入的 client_claimed_role，始终以服务端 session.role 为准
    _ = client_claimed_role

    # 查询目标对象
    order = ORDERS.get(order_id)
    if order is None:
        return "404 Not Found: 订单不存在"

    # 第二层：垂直 + 水平权限校验（仅资源所有者或管理员可操作）
    is_owner = (order.owner_id == user.user_id)
    is_admin = (user.role == "admin")
    if not (is_owner or is_admin):
        return f"403 Forbidden: 用户 {user.user_id} 无权访问他人订单 {order_id}"

    # 第三层：上下文状态机校验（已支付订单禁止修改金额，防止流程绕过）
    if order.status != "DRAFT":
        return f"409 Conflict: 订单 {order_id} 当前状态为 {order.status}，禁止修改"

    # 所有边界均验证通过，执行业务变更
    order.amount = new_amount
    return f"200 OK: 订单 {order_id} 金额已由 {user.user_id} 更新为 {order.amount}"

if __name__ == "__main__":
    print("[场景1-合法操作] Alice 修改自己的草稿订单:")
    print(" ", update_order_secure("sess_alice", "ord_1001", 150))

    print("[场景2-水平越权拦截] Alice 尝试访问 Bob 的订单（附带伪造参数也会被忽略）:")
    print(" ", update_order_secure("sess_alice", "ord_1002", 1, client_claimed_role="admin"))

    print("[场景3-上下文状态拦截] 管理员尝试修改已支付订单:")
    print(" ", update_order_secure("sess_admin", "ord_1002", 200))

    print("[场景4-未认证拦截] 匿名会话请求:")
    print(" ", update_order_secure("invalid_token", "ord_1001", 100))
```

在本地终端执行 `python3 access_control_guard_demo.py`，输出如下：

```text
[场景1-合法操作] Alice 修改自己的草稿订单:
  200 OK: 订单 ord_1001 金额已由 u_alice 更新为 150
[场景2-水平越权拦截] Alice 尝试访问 Bob 的订单（附带伪造参数也会被忽略）:
  403 Forbidden: 用户 u_alice 无权访问他人订单 ord_1002
[场景3-上下文状态拦截] 管理员尝试修改已支付订单:
  409 Conflict: 订单 ord_1002 当前状态为 PAID，禁止修改
[场景4-未认证拦截] 匿名会话请求:
  401 Unauthorized: 缺少有效登录会话
```

可以看到，安全鉴权的关键在于**将身份来源锁定在服务端会话、在对象操作前强制核对归属权，并对受状态约束的动作执行服务端状态机断言**。

---

## 四、纵深防御架构与安全审计思路

结合 PortSwigger 的防御建议与工程实践，构建稳健的访问控制体系应重点落实以下措施：

1. **默认拒绝与集中化鉴权**：除公开资源外全部默认拒绝，全站统一通过集中式权限中间件或策略引擎执行鉴权。
2. **显式声明与数据层绑定**：在接口层声明允许的角色集合，并在数据查询层强制绑定 `session.user_id` 归属过滤条件。
3. **辅助纵深与全步复核**：以不可预测的 UUID 作为辅助层，同时要求多步流程的每一步独立校验权限与状态前提，并确保代理层与后端框架的路由规则一致。

在授权安全评估中，可结合 **Burp Suite** 与 **Chrome DevTools** 构建“角色 × 接口 × 状态”权限矩阵，交叉验证低权限会话访问受限端点及他人测试资源时服务端是否稳定返回拒绝响应。

> [!TIP]
> **逆向视角衔接**：阅读前端打包后的 API 客户端模块（如 `axios` / `fetch` 封装层）时，按 REST 资源与业务状态梳理出所有后端端点，再与后端权限注解逐一对照，是研发自查与白盒审计中发现“隐蔽未鉴权接口”的高效途径。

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

该接口存在典型的水平访问控制缺陷（IDOR）：它仅凭客户端传入的 `invoice_id` 直接检索并返回记录，既未验证用户登录状态，也未校验该发票是否归属于当前会话主体。修复核心是在认证通过后，从服务端会话读取受信任的 `user_id`，并将归属条件（`owner_id = session.user_id`）强制绑定到数据库查询或对象访问策略中。

</details>

### 练习 2：架构评估——为什么“前端路由守卫 + 代理层路径规则”仍不够安全？

某团队在前端 SPA 中隐藏了管理员入口，并在 Nginx 反向代理上针对某固定管理路径添加了访问限制，但后端业务控制器本身没有编写角色鉴权代码。请分析这种架构存在哪些根本隐患。

<details>
<summary>点击查看参考答案与解析</summary>

前端隐藏仅作用于浏览器界面展示，无法约束直接发往后端的 HTTP 请求；而仅在反向代理层做静态路径拦截，容易因代理与后端框架在路径规范化、大小写或路由解析规则上的差异而被绕过。稳健的做法是遵循纵深防御与默认拒绝原则，在后端应用层控制器或统一鉴权中间件中独立完成角色与资源校验。

</details>

<!-- NEXT_STEP_NAV_START -->
---

> ⬅️ 上一课：[身份认证漏洞与安全认证架构设计](./06-authentication.md) ｜ 📖 [本课目录](./README.md) ｜ ➡️ 下一课：[跨站脚本漏洞原理、浏览器解析与防御](./13-cross-site-scripting.md)
