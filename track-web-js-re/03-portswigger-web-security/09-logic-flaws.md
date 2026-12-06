# 业务逻辑漏洞、状态机建模与服务端不变量防御（Business logic vulnerabilities）

> 📍 **当前位置**：[首页](../../README.md) › [🧭 通关向导](../../LEARNING-PATH.md) › [补充支线](../README.md) › [W.5 PortSwigger Web 安全实验室（32 专题）](./README.md) › 第 16 / 32 课

> | 项目 | 内容 |
> | :--- | :--- |
> | **所属阶段** | [补充支线：Web / JavaScript 逆向方向](../README.md) |
> | **所属课程** | [W.3 PortSwigger Web Security Academy（全 32 个官网专题）](./README.md)（第 9 / 32 课） |
> | **原课程直达** | [Business logic vulnerabilities — PortSwigger Web Security Academy](https://portswigger.net/web-security/logic-flaws) |
> | **时长 / 章节范围** | PortSwigger 官网专题（完整覆盖业务逻辑漏洞定义、隐含假设失效成因、影响评估模型、典型逻辑缺陷分类、有限状态机与不变量建模及纵深防御规范） |
> | **前置知识** | 完成 [08 Information disclosure vulnerabilities](./08-information-disclosure.md)，了解 HTTP 无状态协议特性、前后端状态管理机制与基础数据类型表示 |
> | **资料溯源与严谨度标注** | 基于 PortSwigger Web Security Academy 官网 Business logic vulnerabilities 专题正文与官方大纲编写，采用大学软件工程安全与形式化程序分析视角；文中订单有限状态机与不变量校验脚本为本地自建的无害教学实验并已实测运行，合法授权靶场练习请前往 PortSwigger 官方平台 |

---

## 本节学习目标

学完本课，你将能够：

1. 准确阐明 **业务逻辑漏洞（Business Logic Vulnerabilities / Logic Flaws）** 的计算机科学本质：区别于内存破坏或语法注入，它源于应用程序在**业务规则约束、有限状态机（FSM）转移与领域不变量（Domain Invariants）**上的设计或实现失守。
2. 剖析业务逻辑缺陷的核心成因——**开发与架构阶段的隐含假设失效（Flawed Assumptions）**，系统识别客户端控制过度信任、非常规边界输入、多步骤工作流越级跳转与模块耦合裂隙四大风险模式。
3. 掌握结合底层计算机表示（整数溢出回绕、数据库字段截断）与静态/动态程序分析方法，利用浏览器 DevTools 与抓包历史还原 Web 应用的**黑盒状态转移模型**，定位前置条件与后置不变量缺失点。
4. 能够在服务端落地**显式状态机守卫、单一权威数据源（SSOT）重算、严格数值边界校验与幂等事务约束**，从架构根源阻断逻辑一致性被破坏。
5. 理解传统自动化漏洞扫描器难以检出逻辑缺陷的理论局限，建立面向业务领域的威胁建模（Threat Modeling）与人工安全审计框架。

---

## 核心英文术语对照表

| 英文术语 | 中文含义 | 本课核心理解 |
| :--- | :--- | :--- |
| **Business Logic** | 业务逻辑 | 定义应用程序在各类交互场景下如何运转的一组领域规则与约束，用于确保系统维持合法状态并防止违背业务目标的操作 |
| **Business Logic Vulnerability** | 业务逻辑漏洞（简称 Logic Flaw） | 应用在设计或实现规则时未能妥善处理非预期应用状态，导致合法功能被诱导产生非预期行为的语义级安全缺陷 |
| **Flawed Assumption** | 缺陷假设（隐含假设失效） | 开发者对用户行为路径、客户端输入可信度或上游模块校验结果作出的未经验证的乐观预设 |
| **Application State** | 应用状态 | 服务端在某一时刻对用户会话、订单进度、账户余额或工作流阶段的内部数据快照与上下文描述 |
| **Finite State Machine (FSM)** | 有限状态机 | 以有限状态集合与受控状态转移边对业务流程进行形式化建模的数学模型，是治理多步骤逻辑的核心工具 |
| **Domain Invariant** | 领域不变量 | 无论经历何种操作，系统在任何合法状态下都必须恒成立的业务约束（例如“订单应付总额不得为负”） |
| **Client-side Control** | 客户端控制约束 | 仅在浏览器前端 JavaScript、HTML 表单属性或移动端 UI 中实现的输入限制，无法对抗非 UI 直接协议交互 |
| **Workflow Bypass** | 工作流越级跳转 | 在多步骤业务流程中，服务端未强制校验前置步骤是否已完成，导致后续关键接口被提前触发的设计缺陷 |
| **Boundary Value Analysis** | 边界值分析 | 软件测试与程序分析中针对极值、零值、负数、空值及类型上下界开展系统化检验的经典方法 |
| **Integer Overflow & Truncation** | 整数溢出与静默截断 | 超大数值超出定长整数位宽发生回绕，或超长字符串在数据库定长字段写入时被静默截断，造成校验层与存储层语义分裂 |
| **Single Source of Truth (SSOT)** | 单一权威数据源 | 价格、费率、权限角色与库存等关键数据只由服务端权威数据源裁决，绝不轻信客户端回传副本的架构原则 |
| **Abuse Case / Threat Modeling** | 滥用场景与威胁建模 | 在设计阶段从“如何违反业务不变量”的逆向思维出发，系统枚举异常状态转移并前置补齐防御约束的工程方法 |

---

## 一、什么是业务逻辑漏洞？从“语法合法”到“语义失守”

在前面的课程中，我们学习了 SQL 注入、OS 命令注入、路径穿越与信息泄露等典型漏洞。它们大多表现为**语法边界或数据解析层失守**——外部输入中的元字符破坏了查询语句、命令行或路径结构。

而 PortSwigger 专题指出，**业务逻辑漏洞（Business logic vulnerabilities）**属于另一类截然不同的安全问题：它指应用程序在规则设计与实现中存在缺陷，未能预见并安全处理**非预期的应用状态（Unusual Application States）**，从而使系统的合法功能表现出偏离设计初衷的行为。

> **概念辨析（官方 Note 要点）**：这里的“Business Logic（业务逻辑）”并不局限于电商或金融交易，它泛指**定义整个应用程序如何运转的全部规则集合**。因此，这类漏洞在学术界与工程界也常被称为**应用逻辑漏洞（Application Logic Vulnerabilities）**或简称**逻辑缺陷（Logic Flaws）**。

### 1.1 为什么自动化扫描器几乎检测不到逻辑漏洞？

从形式语言与程序分析理论看，业务逻辑漏洞具有显著的**语义依赖性（Semantic Dependency）**：

1. **协议与语法完全合规**：触发异常状态的 HTTP 请求往往带有合法的认证会话、标准的 JSON 格式、正常的字段类型，不包含任何 SQL 关键字或 Shell 元字符，传统基于特征签名（Signature-based）的 WAF 与漏洞扫描器会判定其完全正常。
2. **高度绑定特定领域规则**：同一条请求在系统 A 中是合理功能（例如免费试用 0 元订单），在系统 B 中则可能是严重账务漏洞（例如商品单价被改写为负数抵消主商品价格）。没有对具体业务领域（Domain）的理解，任何纯语法检查工具都无法判断某个状态迁移是否“合理”。
3. **跨步骤、跨请求的状态关联**：许多缺陷不会在单一请求中暴露，而是出现在多个请求按非常规顺序组合、重复提交或中途回退之时。

下面这张状态流转对比图展示了“隐式信任线性 UI 流程”与“服务端显式有限状态机（FSM）治理”在架构上的本质差异：

```mermaid
flowchart TD
    Start["用户发起业务流程请求"] --> Arch{"服务端是否部署显式 FSM 与不变量守卫"}

    Arch -->|"缺失状态门禁：仅靠前端页面顺序控制"| Weak1["步骤 1：创建草稿订单"]
    Weak1 --> Weak2["跳过核价与支付确认环节"]
    Weak2 --> Weak3["直接调用履约或发券接口"]
    Weak3 --> Breach["领域不变量被破坏：未支付订单进入履约态"]

    Arch -->|"显式 FSM + 不变量防御"| Guard1["步骤 1：DRAFT 草稿态写入校验"]
    Guard1 --> Guard2["状态门禁：仅允许 DRAFT 到 PRICED，服务端权威重算金额"]
    Guard2 --> Guard3["状态门禁：仅允许 PRICED 到 PAID，核验支付网关凭证"]
    Guard3 --> Guard4["状态门禁：仅允许 PAID 到 FULFILLED，校验全部不变量"]
    Guard4 --> Safe["严格受控的终态持久化"]
```

> [!TIP]
> **逆向视角衔接**：在授权审计或研究前后端分离应用时，打开 Chrome DevTools 的 `Network` 面板并勾选 `Preserve Log`，完整走完一遍正常业务流程（如注册、下单、变更权限、撤销操作），然后把捕获到的接口按时间顺序连成有向图——你实际上正在执行一次**黑盒有限状态机逆向（FSM Reconstruction）**。接下来只需逐条追问两个程序分析问题：（1）每条状态转移边的前置条件是否真正在服务端校验？（2）节点之间的传递参数有没有落在客户端可控范围？

---

## 二、缺陷的根源与影响评估：隐含假设如何演化为架构风险

### 2.1 业务逻辑漏洞如何产生？（How Do Business Logic Vulnerabilities Arise?）

PortSwigger 将绝大多数逻辑漏洞的根因归结为一个词——**缺陷假设（Flawed Assumptions）**。在敏捷迭代和复杂微服务协作中，研发团队往往会不自觉地引入以下四类脆弱预设：

1. **假设用户只通过官方 UI 交互**：开发者认为“页面上没有提供修改单价的输入框，或者按钮处于 `disabled` 状态，用户就无法提交该参数”。但在 HTTP 协议层面，客户端完全可以构造原始请求报文，绕过所有浏览器前端限制。
2. **假设用户行为总是善意且线性的**：开发者默认用户会严格按照 `第 1 步 -> 第 2 步 -> 第 3 步` 依次点击，不会中途回退修改购物车、不会重复刷新提交确认页、也不会输入负数或极端边界值。
3. **跨团队/跨微服务的“接力式隐含信任”**：在大型系统中，前端团队假设后端网关做了范围校验，订单服务假设优惠服务限制了券的叠加次数，核心账务表假设上游业务层绝不会传入负金额。当各层都把校验职责推给相邻组件时，系统整体就会出现防御真空。
4. **忽略非功能性边界与底层数据类型差异**：业务规范里写着“数量为正整数、邮箱唯一”，但代码实现时却沿用了有符号 32 位整型（未防溢出）、浮点数计费（引入精度舍入误差）或依赖数据库的定长字符串截断行为。

### 2.2 影响评估：完全由业务上下文决定（What Is the Impact?）

由于业务逻辑定义了系统最核心的价值流转，逻辑漏洞的影响范围极广，其严重度不能脱离具体业务语义评估：

| 受损规则维度 | 典型非预期系统行为 | 业务与安全后果 | 核心防御基线 |
| :--- | :--- | :--- | :--- |
| **计费与账务规则** | 价格、折扣、汇率、积分或退款计算偏离不变量 | 资损、账务不平、无限循环套利或负额抵扣 | 服务端单一权威数据源（SSOT）+ 整数最小货币单位 + 事务级不变量断言 |
| **认证与多步骤状态机** | 跳过多因素验证、审批节点或前置实名检查步骤 | 身份边界失守、高危操作绕过复核机制 | 服务端显式状态机（FSM）+ 每步独立校验会话状态与前置凭证 |
| **配额与限流规则** | 优惠券重复核销、免费额度重置或邀请奖励循环触发 | 营销资源耗尽、数据污染或业务风控失效 | 幂等键（Idempotency Key）+ 数据库唯一约束 + 行级锁/原子状态更新 |
| **组织与策略边界** | 邮箱域名归属判定失效或租户隔离规则被绕过 | 越权访问受限组织功能、跨租户规则失效 | 结构化规范解析 + 显式权威身份提供商（IdP）断言而非启发式后缀匹配 |

> [!WARNING]
> **常见避坑指南**：千万不要把前端 JavaScript 的输入校验、隐藏表单 `<input type="hidden">`、前端加密签名参数或 UI 按钮隐藏当作安全防线！客户端运行在完全不受服务端控制的环境中，前端逻辑只用于提升正常用户的交互体验（UX）。**凡是涉及价格、权限、配额、状态流转与组织归属的裁决，必须 100% 在服务端独立重算与强制验证。**

---

## 三、典型业务逻辑缺陷分类与程序分析视角

结合 PortSwigger 官方专题的分类体系，我们从**静态代码审计与动态程序分析**的学术视角，系统拆解四类最典型的逻辑缺陷机理。

### 3.1 过度信任客户端控制（Excessive Trust in Client-Side Controls）

最基础的逻辑缺陷是将原本属于服务端权威状态的字段下发给客户端保存，再在后续请求中直接信任客户端回传的副本。例如在 HTTP 表单或 JSON 请求体中同时携带 `productId`、`quantity` 与 `price`（或 `role`、`isVerified`）。

- **静态审计识别法**：审查后端 Controller/Handler 对请求反序列化对象（Request Body / Query / Cookie）的字段绑定列表（Data Binding），核查是否存在把客户端提交的价格、折扣率、用户等级或审批状态直接写入业务计算或数据库记录的链路。
- **防御原则**：请求体仅应承载“用户意图标识”（如 `sku`、`quantity`、`couponCode`），任何权威属性值一律以标识为键从服务端受控存储中重新查询。

### 3.2 未妥善处理非常规输入与底层表示边界（Unconventional Input & Representation Flaws）

很多逻辑漏洞并非缺少校验，而是**校验模型忽略了计算机底层的数值与字符串表示边界**。两类极具代表性的计算机基础原理问题如下：

1. **有符号整数溢出与负数抵消（Integer Overflow & Negative Values）**：
   - 若服务端未限定商品数量为闭区间正整数（如 `1 <= qty <= MAX_QTY`），传入负数数量在乘法运算 `unit_price * qty` 中会产生负小计，进而拉低订单总价。
   - 即便限制了 `qty > 0`，在强类型定长整数环境（如 C/C++、Java `int`、Go `int32` 或数据库 `INT`）中，若允许极大数量参与乘法，当乘积超过有符号 32 位最大值 `2,147,483,647`（`0x7FFFFFFF`）时，最高符号位翻转会触发**二进制补码回绕（Two's Complement Wrap-around）**，使正数结果瞬间变为负数或极小正数。
2. **定长字段静默截断导致的语义分裂（Silent String Truncation）**：
   - 假设某企业协作系统依据用户邮箱后缀判断内部员工身份，应用校验层在内存中用完整长字符串验证了格式，但数据库表的 `email` 列定义为 `VARCHAR(255)` 且开启了非严格模式（Non-strict SQL Mode），写入时数据库会自动截断第 255 个字符之后的全部内容，使“校验时看到的字符串”与“实际落库生效的字符串”发生分裂！

下面这张对齐的 ASCII 数据结构图解直观揭示了这两种底层表示分裂的机理：

```text
[原理 A：32 位有符号整数乘法溢出回绕（Two's Complement）]
单价 unit_price = 100,000 分 (0x000186A0)
数量 quantity   =  25,000 件 (未设上限)
数学真实乘积    = 2,500,000,000 (十六进制 0x9502F900，超出 INT32_MAX = 0x7FFFFFFF)
32 位寄存器截断:
  位 31 (符号位) = 1  |  位 30..0 = 0x1502F900
  解释为 signed int32 -> -1,794,967,296 (意外变为巨额负数！)

[原理 B：校验层与持久层的字符串截断语义分裂]
内存校验层读取完整输入 (总长 267 字节):
  +----------------------------------------------------+---------------+
  | "user_a..." (前缀填充至 244 字节) + "@corp.local"   | ".external.io"|
  | <------------------ 前 255 字节 ------------------> | <-- 第256+ --> |
  +----------------------------------------------------+---------------+
                                 |
                    写入非严格模式 VARCHAR(255)
                                 v
数据库持久层实际存储 (总长 255 字节，末尾被静默丢弃):
  +----------------------------------------------------+
  | "user_a..." (244 字节) + "@corp.local"             |  -> 语义变成内部域！
  +----------------------------------------------------+
```

### 3.3 对用户行为与交互顺序的缺陷假设（Flawed Workflow & Behavioral Assumptions）

这类缺陷集中在**多阶段业务流程**与**可组合规则交互**中：

- **步骤跳过（Step Skipping）**：例如密码重置、账户绑定或两步结账包含 `Step 1 -> Step 2 -> Step 3` 三个独立端点，但 `Step 3` 只检查用户是否已登录，而未核验服务端会话中是否记录了 `Step 2` 的成功状态与对应操作上下文。
- **状态延续信任失效（Trusted Users Won't Always Remain Trustworthy）**：用户注册时通过了某项资质审核或拥有某个角色，后续资料变更或角色降级时，服务端未能及时撤销既有特权或重新校验前置条件。
- **规则组合冲突与反馈循环（Rule Interaction & Infinite Loops）**：单一营销规则看似无懈可击（例如“买礼品卡打 9 折”与“用礼品卡余额原价购买同类礼品卡”分别由不同子团队设计），但当两个子规则组合形成闭环时，就会打破系统的守恒不变量（金额凭空递增）。类似的还有“先加入高价凑单商品满足满减门槛，随后移除该商品但未触发满减条件重算”。

### 3.4 状态令牌与加密预言机风险（State Integrity & Encryption Oracles）

在部分分布式或无状态架构中，应用把某些内部状态序列化后加密放入 Cookie 或 Token 交由客户端持有。如果系统存在如下设计疏漏，也会衍生低级别逻辑缺陷：

- **缺乏完整性校验（缺少 AEAD 或 MAC）或可跨用途替换**：如果应用在某处把用户输入用同一套密钥加密后回显（加密预言机效应），而在另一处又直接解密同类密文作为内部状态凭据，未绑定**上下文用途标签（Context / Associated Data）**与**防重放标识（Nonce / Expiration）**，就会导致状态伪造或旧状态重放。
- **工程防线**：所有客户端承载的状态令牌都必须采用带关联数据认证加密（AEAD，如 AES-GCM）或标准签名机制，并在关联数据（AAD）中显式绑定令牌用途、用户 ID 与过期时间戳；高敏感交易状态（如订单支付与审批进度）则应严格保留在服务端权威数据库中，避免将状态裁决外包给客户端。

> [!TIP]
> **逆向视角衔接**：在阅读前端打包后的 JavaScript（通过 DevTools `Sources` 面板格式化美化并追踪 `fetch`/`axios` 调用点）时，重点留意前端状态机代码（如 `step === 2`、`isDiscountApplied`、`canCheckout` 等布尔标记）。如果发现这些前端状态标记不仅用于切换页面组件，还被拼进请求参数发往后端，或某个高危接口仅靠前端路由守卫（Router Guard）隐藏入口，那么后端极可能存在对应的状态门禁缺失。

---

## 四、本地可复现防御实验：有限状态机与领域不变量守卫

为了将抽象的“状态机与不变量防御”落到实处，下面用纯 Python 3 标准库编写一段完整、逐行注释的本地教学脚本（`order_fsm_invariant_guard.py`）。它演示了四个工业级安全设计模式：

1. **显式有限状态机转移表（`ALLOWED_TRANSITIONS`）**：严格限制合法状态迁移边，彻底拦截跨步跃迁与终态篡改；
2. **单一权威数据源（SSOT）与整数分计费**：忽略客户端回传价格，统一从服务端目录按最小货币单位（分）重算，杜绝前端篡改与浮点精度误差；
3. **严格边界校验与优惠幂等去重**：检查严格整数类型（排除 Python 中 `bool` 是 `int` 子类的隐蔽陷阱）、闭区间数量上下界、总额上限以及优惠券去重封顶；
4. **后置领域不变量断言（`_assert_invariants`）**：任何状态变更落地前必须统一通过数学守恒检查。

```python
from dataclasses import dataclass, field
from enum import Enum
from typing import Dict, List, Set


class OrderState(str, Enum):
    """显式订单有限状态机（FSM）状态枚举"""
    DRAFT = "DRAFT"            # 草稿：已选商品，尚未锁价
    PRICED = "PRICED"          # 已核价：服务端完成单价重算与折扣校验
    PAID = "PAID"              # 已支付：已收到支付网关权威核销凭证
    FULFILLED = "FULFILLED"    # 已履约：终态，不可再回退或修改


# 唯一合法的状态转移边集合（拒绝任意跨步或逆向跳转）
ALLOWED_TRANSITIONS: Dict[OrderState, Set[OrderState]] = {
    OrderState.DRAFT: {OrderState.PRICED},
    OrderState.PRICED: {OrderState.PAID},
    OrderState.PAID: {OrderState.FULFILLED},
    OrderState.FULFILLED: set(),
}

# 服务端单一权威数据源（SSOT）：商品单价统一以最小货币单位“分（整数）”存储
CATALOG_CENTS: Dict[str, int] = {
    "SKU-BOOK-01": 12000,   # 120.00 元
    "SKU-MUG-02": 3500,     # 35.00 元
}

# 服务端权威优惠券表（固定满减面额，单位：分）
COUPON_TABLE_CENTS: Dict[str, int] = {
    "WELCOME10": 1000,      # 减 10.00 元
}

# 边界值安全阈值（防止负数、零值及大数乘法触发整数溢出）
MAX_QTY_PER_ITEM = 99
MAX_ORDER_TOTAL_CENTS = 10_000_000  # 单笔订单上限 100,000.00 元


@dataclass
class SecureOrder:
    """带显式状态机与领域不变量保护的订单模型"""
    order_id: str
    state: OrderState = OrderState.DRAFT
    items: Dict[str, int] = field(default_factory=dict)
    applied_coupons: Set[str] = field(default_factory=set)
    subtotal_cents: int = 0
    discount_cents: int = 0
    total_cents: int = 0
    payment_receipt_id: str = ""

    @staticmethod
    def _validate_invariants(
        *,
        state: OrderState,
        subtotal_cents: int,
        discount_cents: int,
        total_cents: int,
        payment_receipt_id: str,
    ) -> None:
        """领域不变量校验：在提交任何状态或字段变更前先对候选快照验证"""
        if subtotal_cents < 0 or discount_cents < 0 or total_cents < 0:
            raise ValueError("不变量违背：订单金额字段不允许为负数")
        if discount_cents > subtotal_cents:
            raise ValueError("不变量违背：折扣总额不得超过商品小计")
        if total_cents != subtotal_cents - discount_cents:
            raise ValueError("不变量违背：应付总额与小计减折扣不一致")
        if total_cents > MAX_ORDER_TOTAL_CENTS:
            raise ValueError("不变量违背：订单金额超出系统安全阈值")
        if state in {OrderState.PAID, OrderState.FULFILLED} and not payment_receipt_id:
            raise ValueError("不变量违背：已支付或已履约状态缺少权威支付凭证")

    def _assert_invariants(self) -> None:
        """领域不变量断言：校验当前实例状态满足全部约束"""
        self._validate_invariants(
            state=self.state,
            subtotal_cents=self.subtotal_cents,
            discount_cents=self.discount_cents,
            total_cents=self.total_cents,
            payment_receipt_id=self.payment_receipt_id,
        )

    def _ensure_transition_allowed(self, next_state: OrderState) -> None:
        """预检状态转移边是否合法（只校验、不修改实例状态）"""
        if next_state not in ALLOWED_TRANSITIONS[self.state]:
            raise PermissionError(
                f"非法状态跳转：{self.state.value} -> {next_state.value}"
            )

    def _transition_to(self, next_state: OrderState) -> None:
        """受控状态跃迁：仅放行转移表内显式声明的合法边"""
        self._ensure_transition_allowed(next_state)
        self.state = next_state

    def add_item(self, sku: str, quantity: int, client_unit_price_ignored: int = 0) -> None:
        """添加商品：强校验数量边界，完全忽略客户端回传的价格参数"""
        if self.state != OrderState.DRAFT:
            raise PermissionError(f"当前状态 {self.state.value} 禁止变更购物车商品")
        if sku not in CATALOG_CENTS:
            raise ValueError(f"未知商品编码：{sku}")
        if not isinstance(quantity, int) or isinstance(quantity, bool):
            raise ValueError("商品数量必须为严格整数")
        if quantity < 1 or quantity > MAX_QTY_PER_ITEM:
            raise ValueError(f"商品数量越界：{quantity}（允许闭区间 [1, {MAX_QTY_PER_ITEM}]）")

        new_qty = self.items.get(sku, 0) + quantity
        if new_qty > MAX_QTY_PER_ITEM:
            raise ValueError(f"商品累计数量超限：{new_qty} > {MAX_QTY_PER_ITEM}")
        # 显式丢弃 client_unit_price_ignored，不信任客户端传来的任何价格字段
        _ = client_unit_price_ignored
        self.items[sku] = new_qty

    def lock_price(self, coupons: List[str]) -> None:
        """服务端权威核价：先校验状态转移与不变量，全部通过后再提交字段与状态"""
        self._ensure_transition_allowed(OrderState.PRICED)
        if not self.items:
            raise ValueError("空订单无法核价")

        subtotal = 0
        for sku, qty in self.items.items():
            subtotal += CATALOG_CENTS[sku] * qty

        discount = 0
        seen_coupons: Set[str] = set()
        for code in coupons:
            if code in seen_coupons:
                raise ValueError(f"检测到重复提交同一优惠券：{code}")
            if code not in COUPON_TABLE_CENTS:
                raise ValueError(f"无效优惠券代码：{code}")
            seen_coupons.add(code)
            discount += COUPON_TABLE_CENTS[code]

        # 折扣上限封顶，确保不会产生负额或倒贴余额
        capped_discount = min(discount, subtotal)
        total = subtotal - capped_discount

        # 在修改任何实例属性之前先校验目标状态与候选金额不变量，杜绝异常时部分脏写
        self._validate_invariants(
            state=OrderState.PRICED,
            subtotal_cents=subtotal,
            discount_cents=capped_discount,
            total_cents=total,
            payment_receipt_id=self.payment_receipt_id,
        )

        self.subtotal_cents = subtotal
        self.discount_cents = capped_discount
        self.total_cents = total
        self.applied_coupons = seen_coupons
        self._transition_to(OrderState.PRICED)
        self._assert_invariants()

    def confirm_payment(self, receipt_id: str, paid_cents: int) -> None:
        """支付回调确认：先校验状态转移、严格整数类型与金额一致，通过后再提交变更"""
        self._ensure_transition_allowed(OrderState.PAID)
        if not receipt_id:
            raise ValueError("支付凭证不能为空")
        if not isinstance(paid_cents, int) or isinstance(paid_cents, bool):
            raise ValueError("实付金额必须为严格整数（分）")
        if paid_cents != self.total_cents:
            raise ValueError(
                f"支付金额不匹配：实付 {paid_cents} 分 != 应付 {self.total_cents} 分"
            )

        # 提交字段前先对目标状态与凭证做完整不变量校验
        self._validate_invariants(
            state=OrderState.PAID,
            subtotal_cents=self.subtotal_cents,
            discount_cents=self.discount_cents,
            total_cents=self.total_cents,
            payment_receipt_id=receipt_id,
        )

        self.payment_receipt_id = receipt_id
        self._transition_to(OrderState.PAID)
        self._assert_invariants()

    def fulfill(self) -> None:
        """完成履约：必须由 PAID 状态进入，先校验再提交"""
        self._ensure_transition_allowed(OrderState.FULFILLED)
        self._validate_invariants(
            state=OrderState.FULFILLED,
            subtotal_cents=self.subtotal_cents,
            discount_cents=self.discount_cents,
            total_cents=self.total_cents,
            payment_receipt_id=self.payment_receipt_id,
        )
        self._transition_to(OrderState.FULFILLED)
        self._assert_invariants()


if __name__ == "__main__":
    print("=== 测试 1：拒绝负数数量与越界输入 ===")
    order_a = SecureOrder(order_id="ORD-1001")
    try:
        order_a.add_item("SKU-BOOK-01", -3)
    except ValueError as err:
        print(f"[拦截成功] {err}")

    print("\n=== 测试 2：忽略客户端篡改单价并阻止优惠券重复叠加 ===")
    order_b = SecureOrder(order_id="ORD-1002")
    # 即使客户端额外传了 1 分钱单价，服务端也完全忽略
    order_b.add_item("SKU-BOOK-01", 1, client_unit_price_ignored=1)
    try:
        order_b.lock_price(["WELCOME10", "WELCOME10"])
    except ValueError as err:
        print(f"[拦截成功] {err}")

    print("\n=== 测试 3：阻止未核价/未支付直接越级跳转到履约终态 ===")
    try:
        order_b.fulfill()
    except PermissionError as err:
        print(f"[拦截成功] {err}")

    print("\n=== 测试 4：完整合规状态转移与服务端重算 ===")
    order_b.lock_price(["WELCOME10"])
    order_b.confirm_payment(receipt_id="PAY-998877", paid_cents=11000)
    order_b.fulfill()
    print(
        f"[放行成功] order={order_b.order_id} state={order_b.state.value} "
        f"subtotal={order_b.subtotal_cents} discount={order_b.discount_cents} "
        f"total={order_b.total_cents} receipt={order_b.payment_receipt_id}"
    )
```

在本地终端运行 `python3 order_fsm_invariant_guard.py`，实测输出结果如下：

```text
=== 测试 1：拒绝负数数量与越界输入 ===
[拦截成功] 商品数量越界：-3（允许闭区间 [1, 99]）

=== 测试 2：忽略客户端篡改单价并阻止优惠券重复叠加 ===
[拦截成功] 检测到重复提交同一优惠券：WELCOME10

=== 测试 3：阻止未核价/未支付直接越级跳转到履约终态 ===
[拦截成功] 非法状态跳转：DRAFT -> FULFILLED

=== 测试 4：完整合规状态转移与服务端重算 ===
[放行成功] order=ORD-1002 state=FULFILLED subtotal=12000 discount=1000 total=11000 receipt=PAY-998877
```

从输出可以看到：无论面对负数边界输入、客户端夹带虚假单价、优惠券重复提交还是直接跳过核价与支付去调用履约接口，服务端状态机与不变量守卫都能在进入持久层前精准拦截；同时在合规路径中，金额完全由服务端目录重算并完成终态落库。

> [!WARNING]
> **生产并发与数据库层补充避坑**：上述单进程内存演示展示了状态机与不变量模型，但在真实高并发分布式 Web 系统中，两条并发请求可能在同一毫秒读到相同的 `DRAFT` 或 `PRICED` 状态并同时通过检查（形成竞态条件）。因此，生产落地时务必在数据库层叠加**原子条件更新（如 `UPDATE orders SET state = 'PAID' WHERE id = ? AND state = 'PRICED' AND version = ?`）**、**优惠券核销唯一索引**以及**数据库 `CHECK (total_cents >= 0)` 约束**，把内存防御延伸到存储引擎层。

---

## 五、业务逻辑安全工程治理与授权审计方法

对应 PortSwigger 官网的 `How to prevent business logic vulnerabilities` 与 `Find business logic vulnerabilities using Burp Suite` 两个核心小节，研发与安全团队可建立如下系统化防御与评估闭环：

### 5.1 研发与架构层防御准则（How to Prevent）

1. **让全部业务假设显式化与文档化**：在设计评审（Design Review）阶段，将领域不变量、合法状态转移表、各类参数的类型/长度/闭区间约束以及规则组合优先级写入清晰的架构文档，确保前端、后端、测试与安全团队共享同一份契约。
2. **消除跨组件的隐含信任假设**：坚持纵深校验原则——每个服务端入口、微服务接口及核心领域模型都必须独立验证前置状态与输入边界，绝不假设“前端或上游服务已经帮我校验过”。
3. **坚持单一权威数据源与防溢出数值模型**：涉及资金、积分、库存与配额的运算，统一使用服务端权威值与定点数/最小整数单位，开启数据库严格模式（Strict Mode，拒绝静默截断与隐式类型转换），并对所有算术运算设置明确上下界。
4. **关注新旧规则叠加产生的全局交互**：每当上线新的促销、退款、转赠或账户注销功能时，都必须回溯审查它与现有规则是否构成“反向抵扣”“免门槛保留优惠”或“资源循环增发”的组合裂隙。
5. **在单元与集成测试中纳入“负向边界与乱序状态测试”**：除了测试正常用户路径（Happy Path），CI 自动化测试套件还应固定覆盖负数/零值/极大值、超长截断、空值、跳步调用与重复提交用例，防止后续迭代引入逻辑回归。

### 5.2 合法授权安全评估与人工审计思路（Burp Suite / DevTools）

在获得明确书面授权的渗透测试或内部上线前安全验收中，自动化扫描只能做辅助，核心工作需要结合人工领域分析：

1. **绘制完整业务流程图与数据流图**：使用代理工具（如 Burp Suite Proxy 历史记录）或 Chrome DevTools `Network` 记录正常操作链路，标出每个状态节点的请求参数、服务端会话变化与关键业务不变量。
2. **开展系统化的边界值与状态机健壮性检验**：在授权靶场或测试环境中，对照需求文档检验各个接口在面对越界数值、非预期数据类型、超长字符串、缺失前置步骤、乱序调用及规则回退时的服务端错误处理是否严谨。
3. **建立威胁建模与滥用案例（Abuse Cases）评审**：在需求尚未编码前，组织研发与安全工程师站在领域规则视角提出反问：“如果某一步骤被跳过、某一条件先满足后撤回、或两个规则先后串联，哪些核心不变量可能被破坏？”将所有高风险答案直接转化为代码中的状态机守卫与自动化回归测试用例。

> [!TIP]
> **逆向视角衔接**：在源码审计或对遗留后端做行为分析时，有一个非常高效的定位技巧——重点搜寻**“只在变更入口校验、却未在结算/提交出口复核”**的代码模式。例如购物车增删接口、地址修改接口、优惠券绑定接口往往分散在不同文件里，如果只有在绑定优惠券那一刻检查“满 200 元”，而在删除商品或最终下单时没有重新核算门槛，就会瞬间暴露出经典的规则一致性缺陷。

---

## 课后动手小练习

### 练习 1：电商满减规则的领域不变量诊断

某电商系统支持“订单满 200 元可用 50 元满减券”。前端页面在用户勾选优惠券时会向后端调用 `/api/cart/apply-coupon`；该接口校验当前购物车总额 `>= 200` 后，在数据库将 `cart.coupon_code = "MINUS50"` 写入记录。随后用户点击结账 `/api/order/checkout`，服务端直接计算 `sum(items) - 50` 生成订单，未再次校验满减门槛。请指出该设计违反了哪两条核心逻辑防御原则，并给出服务端修复方案。

<details>
<summary>点击查看参考答案与解析</summary>

该设计存在两处典型的业务逻辑缺陷：

1. **隐含假设失效（假设应用优惠券后购物车内容不再变更）**：如果用户先加入高价商品达到 200 元并成功绑定 `MINUS50`，随后调用删除商品接口移出部分商品使总价降至 60 元，再去调用 `/api/order/checkout`，服务端在结账阶段未复核优惠券门槛条件，导致不符合满减条件的订单依然享受了 50 元减免，甚至在总价低于 50 元时产生负额订单。
2. **缺少后置领域不变量校验**：结账逻辑未确保“所有已应用促销规则的前置门槛在最终锁价瞬间依然成立”以及“应付总额 `total_cents >= 0`”。

**修复方案**：
- 在 `/api/order/checkout` 最终锁价的原子事务中，把所有商品明细与优惠券作为一个整体由服务端**重新评估全部门槛条件**；若不满足满减门槛则拒绝应用该优惠券或返回明确错误。
- 任何购物车增删改操作触发后，使旧的核价结果失效，并强制使用整数最小货币单位计算与 `total_cents = max(0, subtotal_cents - valid_discount_cents)` 的不变量断言。

</details>

### 练习 2：为什么数据库 `VARCHAR` 非严格截断会引发安全问题？

假设某内部平台规定“仅允许 `@company.example` 结尾的邮箱注册内部协作空间”。后端在内存中检查输入邮箱长度不超过 300 字节并以 `@company.example` 结尾，但数据库表 `users.email` 列定义为 `VARCHAR(64)` 且数据库未开启严格模式（允许超长静默截断）。请分析这种前后端/持久层长度约束不一致会导致什么逻辑后果，以及如何从架构上彻底消除。

<details>
<summary>点击查看参考答案与解析</summary>

这是一种典型的**校验层与持久层语义分裂（Validation-Storage Discrepancy）**：

- 校验逻辑看到的是完整字符串，而数据库在持久化时静默丢弃了第 64 字节之后的字符。如果超长输入恰好在第 64 字节处截断成一个已存在的合法邮箱前缀或另一种预期之外的域名结构，那么后续认证、密码重置或权限归属判断所依据的“落库值”就与最初“通过校验的值”完全不同。

**彻底消除方案**：
1. **长度校验单一标准且前置**：应用层显式校验输入长度必须严格小于等于数据库列定义上限（例如 `len(email) <= 64`），超长直接返回 `HTTP 400` 拒绝，绝不依赖截断。
2. **开启数据库严格模式（Strict SQL Mode）**：配置数据库在发生长度溢出、数值越界或类型截断时直接抛出错误并回滚事务，禁止静默截断。
3. **结构化校验与验证闭环**：对邮箱归属不仅依赖字符串后缀匹配，还应借助标准邮箱解析库拆分 `local-part` 与 `domain`，并通过向规范化后的目标邮箱发送一次性验证令牌（Verification Token）完成所有权确认。

</details>

### 练习 3：扩展 `order_fsm_invariant_guard.py` 支持受控退款状态

回到第四节的 `order_fsm_invariant_guard.py` 代码，如果业务需要新增一个合法的 `REFUNDED`（已退款）终态，仅允许从 `PAID` 状态迁移至 `REFUNDED`（已履约的 `FULFILLED` 订单需走独立售后审批，不可直接退款），且退款金额不得超过原实付金额。请写出需要修改的状态转移表与核心防御校验逻辑。

<details>
<summary>点击查看参考答案与解析</summary>

1. **在 `OrderState` 中新增 `REFUNDED = "REFUNDED"`**，并在 `ALLOWED_TRANSITIONS` 中精确限定允许边：

```python
ALLOWED_TRANSITIONS = {
    OrderState.DRAFT: {OrderState.PRICED},
    OrderState.PRICED: {OrderState.PAID},
    OrderState.PAID: {OrderState.FULFILLED, OrderState.REFUNDED},
    OrderState.FULFILLED: set(),
    OrderState.REFUNDED: set(),  # 终态：防止重复退款或退回 PAID 态
}
```

2. **新增 `refund(self, refund_cents: int)` 方法与不变量约束**：
   - 检查 `isinstance(refund_cents, int) and not isinstance(refund_cents, bool)` 且 `1 <= refund_cents <= self.total_cents`（防负数退款导致余额反向增加、防超额退款）；
   - 调用 `self._transition_to(OrderState.REFUNDED)` 确保只有 `PAID` 订单能进入退款态，且终态不可二次进入（防止并发重复退款）；
   - 在生产数据库层结合事务锁或乐观锁版本号（`WHERE state = 'PAID' AND version = ?`）与退款流水唯一键，保证退款操作严格幂等。

</details>

<!-- NEXT_STEP_NAV_START -->
---

> ⬅️ 上一课：[信息泄露漏洞与数据暴露面治理](./08-information-disclosure.md) ｜ 📖 [本课目录](./README.md) ｜ ➡️ 下一课：[文件上传安全机制、文件格式解析差异与纵深防御架构](./10-file-upload.md)
