# GraphQL 协议原理、Schema 治理与服务端安全防护（GraphQL API vulnerabilities）

> 📍 **当前位置**：[首页](../../README.md) › [🧭 通关向导](../../LEARNING-PATH.md) › [补充支线](../README.md) › [W.5 PortSwigger Web 安全实验室（32 专题）](./README.md) › 第 3 / 32 课

> | 项目 | 内容 |
> | :--- | :--- |
> | **所属阶段** | [补充支线：Web / JavaScript 逆向方向](../README.md) |
> | **所属课程** | [W.3 PortSwigger Web Security Academy（全 32 个官网专题）](./README.md)（第 12 / 32 课） |
> | **原课程直达** | [GraphQL API vulnerabilities — PortSwigger Web Security Academy](https://portswigger.net/web-security/graphql) |
> | **时长 / 章节范围** | PortSwigger 官网专题（涵盖 GraphQL 单端点架构、通用类型查询 `__typename`、请求方法与 CSRF 防护、解析器参数鉴权、Schema 自省 Introspection 与字段建议治理、词法级校验与别名 Aliases 成本配额控制） |
> | **前置知识** | 完成 [11 API testing](./11-api-testing.md)，熟悉 HTTP `POST` / `GET` 请求结构、JSON 序列化、CSRF 原理与 Chrome DevTools 抓包调试 |
> | **资料溯源与严谨度标注** | 基于 PortSwigger Web Security Academy 官网 `GraphQL API vulnerabilities` 专题正文与小节大纲编写；文内所有 GraphQL 词法分析、策略网关与前端观测代码均在本地环境实测通过，采用软件架构与蓝队防御视角讲授，不涉及任何未授权测试 |

---

## 本节学习目标

学完本课，你将能够：

1. 清晰对比 **GraphQL 单端点强类型查询模型** 与上一课 **RESTful 多端点架构** 的本质差异，理解 Schema、Query、Mutation、Resolver 与保留元字段（`__typename`、`__schema`）的工作原理。
2. 掌握 GraphQL 服务端点识别特征（通用查询 `query { __typename }`、常见路由命名规律）以及传输层安全规范——为何生产环境必须严格限定 **`POST` + `application/json`** 以防范跨站请求伪造（CSRF）。
3. 理解 **Schema 自省（Introspection）** 与 **字段纠错建议（Field Suggestions）** 在开发期与生产期的权衡，从编译原理（词法分析 vs 简单子串过滤）角度说明为何必须通过引擎级开关而非脆弱正则来治理自省能力。
4. 深入剖析 **解析器级对象归属鉴权缺失（IDOR / BOLA）** 与 **别名批量堆叠（Aliases）导致的传统限流失效** 机理，并动手实现包含深度限制、别名配额与传输校验的本地 Python 安全策略引擎。
5. 掌握在 **Chrome DevTools** 中识别与观测前端 GraphQL 请求（`query`、`operationName`、`variables` 与持久化查询 `persistedQuery`）的方法，将协议安全知识与前端 JS 逆向分析紧密衔接。

---

## 核心英文术语对照表

| 英文术语 | 中文含义 | 本课核心理解 |
| :--- | :--- | :--- |
| **GraphQL** | 图查询语言与运行时规范 | 客户端按需声明所需字段结构、服务端通过单一端点按强类型 Schema 解析返回 JSON 数据的 API 协议 |
| **Schema** | 数据模式契约 | 定义 GraphQL 服务所有对象类型、字段、参数及操作入口（`Query` / `Mutation`）的强类型图谱 |
| **Query / Mutation** | 查询 / 变更操作 | GraphQL 的两类核心操作：`Query` 用于只读数据检索，`Mutation` 用于触发服务端状态写入与修改 |
| **Resolver** | 字段解析器函数 | 服务端负责为 Schema 中每个具体字段计算或从数据库加载实际数据的执行函数，也是对象级鉴权的核心落脚点 |
| **Universal Query (`__typename`)** | 通用类型探测查询 | 利用每个 GraphQL 对象都内置的保留字段 `__typename` 验证某 URL 是否提供 GraphQL 服务的最小标准查询 |
| **Introspection (`__schema`)** | 模式自省机制 | GraphQL 内置的元数据查询能力，允许客户端通过 `__schema` 与 `__type` 读取完整类型定义、字段与参数表 |
| **Field Suggestions** | 字段拼写建议 | 当查询中出现未定义字段名时，部分引擎自动返回 `"Did you mean ...?"` 提示相近合法字段名的开发辅助特性 |
| **GraphQL Aliases** | 查询别名机制 | 允许在单次 GraphQL 文档中为同一字段指定不同返回键名（如 `a1: item(...) a2: item(...)`），从而在单个 HTTP 请求内多次调用同一解析器 |
| **Unsanitized Arguments** | 未校验的查询参数 | 客户端直接传入解析器的参数（如对象 ID 或检索条件），若缺乏归属权核查或安全转义，易引发越权或注入缺陷 |
| **Query Complexity / Depth Limit** | 查询复杂度与深度限制 | 服务端在执行前基于 AST 评估查询嵌套层级与计算代价的保护机制，用于防范深层嵌套与别名堆叠引发的资源耗尽 |
| **Persisted Queries** | 持久化查询（查询白名单） | 客户端仅发送预先注册的查询哈希 ID（而非任意自由拼接的查询文本），服务端仅执行白名单内的固定查询模板 |
| **GraphQL CSRF** | GraphQL 跨站请求伪造 | 当端点错误支持 `GET` 或 `application/x-www-form-urlencoded` 简单请求时，外部页面可能借用浏览器 Cookie 触发非预期变更的风险 |

---

## 一、GraphQL 架构与单端点执行管线

在上一课 [11 API testing](./11-api-testing.md) 中，RESTful API 通常为不同资源分配独立 URL（如 `/api/v1/books`、`/api/v1/members/101`），由 HTTP 动词表达读写意图。而 **GraphQL** 采用了截然不同的范式：**整个业务域的所有读写请求通常汇聚到同一个 HTTP 端点**（例如 `POST /graphql`），由请求体内的查询文档精确描述所需的数据子图。

这一设计极大提升了前端取数效率，但也把大量原本由 Web 网关按 URL 路径分担的安全职责（鉴权、速率限制、契约收敛）转移到了 **GraphQL 解析与执行引擎内部**。PortSwigger 官网指出，GraphQL 安全问题大多源于**配置疏漏与架构设计缺陷**——例如生产环境遗留自省功能、解析器漏做对象归属校验、接受不安全的 HTTP 请求方法，或沿用按 HTTP 请求次数计数的传统限流器。

下面通过 Mermaid 流程图梳理一次合规 GraphQL 请求在服务端的完整处理管线与安全检查关口：

```mermaid
flowchart TD
    A["客户端发起 HTTP 请求"] --> B{"关口 1: 仅允许 POST 与 application/json"}
    B -->|"不合规方法或表单类型"| X1["返回 405 或 415 拦截 CSRF 风险"]
    B -->|"合规 JSON 请求"| C["词法与语法解析生成 AST"]
    C --> D{"关口 2: 生产环境静态安全校验"}
    D -->|"含 __schema 自省或超深度/超别名配额"| X2["执行前拒绝并返回统一错误"]
    D -->|"通过结构治理检查"| E["逐字段调度 Resolver 解析器"]
    E --> F{"关口 3: 解析器级身份与对象归属鉴权"}
    F -->|"非本人资源或越权操作"| X3["返回模糊权限错误并记录审计日志"]
    F -->|"校验通过"| G["组装最小化 JSON 响应返回客户端"]
```

---

## 二、GraphQL 端点特征、通用查询与传输层约束

在开展授权架构评审或前端逆向抓包时，确认目标服务是否启用 GraphQL 以及其传输层约束是否合规，是首要核查步骤。

### 2.1 通用查询（Universal Query）与常见路径规范

GraphQL 规范为所有对象类型定义了一个内置保留元字段 **`__typename`**，用于返回当前对象的类型名称字符串。因此，向任意合规 GraphQL 端点发送如下最小查询（即 **Universal Query**）：

```http
POST /graphql HTTP/1.1
Host: api.campus.local
Content-Type: application/json

{"query": "query { __typename }"}
```

服务端会在响应中包含根查询类型的名称，例如：

```json
{
  "data": {
    "__typename": "Query"
  }
}
```

企业内部服务通常沿用较为一致的默认挂载路径，在资产清单核查中重点关注以下路径及其 `/v1` 版本前缀：
- `/graphql`
- `/api`
- `/api/graphql`
- `/graphql/api`
- `/graphql/graphql`

此外，即便请求体未携带标准字段，许多 GraphQL 运行时在收到普通请求时也会返回类似 `"query not present"` 或 `"Must provide query string."` 的特征性诊断提示；在生产环境中应尽量统一外层网关错误模板，减少不必要的架构指纹暴露。

### 2.2 请求方法与 `Content-Type` 约束（防范 GraphQL CSRF）

PortSwigger 明确强调了生产级 GraphQL 端点的传输层黄金法则：**生产端点应当且仅应当接受 `POST` 方法且 `Content-Type` 严格为 `application/json` 的请求**。

为什么这一点至关重要？结合 [15 Cross-site request forgery (CSRF)](./15-csrf.md) 与 [16 Cross-origin resource sharing (CORS)](./16-cors.md) 的知识可以得出清晰推论：
1. **如果服务端允许 `GET /graphql?query=mutation{...}`**：浏览器中普通的超链接、图片标签或顶层导航都能直接发送带 Cookie 的跨站 `GET` 请求，无需 CORS 预检，极大放大了跨站状态变更风险。
2. **如果服务端允许 `POST` 搭配 `Content-Type: application/x-www-form-urlencoded`**：根据 Fetch 规范，标准 HTML `<form>` 提交属于**简单请求（Simple Request）**，浏览器不会先发起 `OPTIONS` 预检就会携带用户会话 Cookie 发出请求。
3. **强制限定 `POST` + `application/json`**：跨站发起 JSON 请求会强制触发浏览器 CORS 预检，在严格白名单 CORS 策略与 Anti-CSRF Token / `SameSite` Cookie 的协同下，能够形成稳固的纵深防线。

---

## 三、Schema 自省（Introspection）、字段建议与词法级治理

### 3.1 什么是 Introspection 及其双面性

**自省（Introspection）** 是 GraphQL 协议自带的元数据查询机制。通过查询根级元字段 `__schema` 与 `__type`，开发工具（如 GraphiQL、Apollo Sandbox、Postman 或 Burp Suite 的 GraphQL 视图）可以自动拉取服务端的完整 Schema 定义，并借助 **GraphQL Voyager** 等可视化工具将其渲染为实体关系图。

最小化的自省状态检测查询如下（用于确认某授权测试环境是否仍开启自省）：

```graphql
# 最小化自省状态探测：仅查询根 Query 类型名称
query CheckIntrospectionStatus {
  __schema {
    queryType {
      name
    }
  }
}
```

而在完整的自省查询中，客户端可以沿着 `__schema -> types -> fields -> args` 遍历所有类型、参数、入参对象以及甚至已标记 `isDeprecated: true` 的历史遗留字段。如果在非公开 API 的生产环境中未关闭自省，就相当于把整份内部接口字典与后台管理变更操作（Mutation）完整暴露给了外部观察者。

### 3.2 隐藏的元数据渠道：字段拼写建议（Field Suggestions）

即便开发团队关闭了 `__schema` 自省，许多开源 GraphQL 引擎（如早期默认配置的 Apollo Server、GraphQL-JS）仍默认开启了**字段纠错建议（Suggestions）**。当客户端请求一个不存在的字段 `userProf` 时，引擎会贴心地返回：

```json
{
  "errors": [
    {
      "message": "Cannot query field \"userProf\" on type \"Query\". Did you mean \"userProfile\" or \"userPrefs\"?"
    }
  ]
}
```

在本地开发调试阶段，这项功能能显著减少拼写错误；但在生产环境中，它会成为侧信道式的信息泄露源（自动化字典工具如 Clairvoyance 正是利用相似错误提示逐步还原被隐藏的 Schema 结构）。因此，**生产环境应当在关闭 Introspection 的同时，在引擎层禁用或覆写错误格式化器以屏蔽 `Did you mean` 建议文本**。

### 3.3 为何不能用简单正则/子串过滤来防御自省

部分团队在网关或 WAF 中试图用类似 `if "__schema{" in raw_body:` 的简单字符串匹配来屏蔽自省请求。从编译原理角度看，这种做法极其脆弱——根据 GraphQL 词法规范，标识符与花括号 `{` 之间允许插入任意数量的**空格、制表符、换行符、逗号（GraphQL 将逗号视作可忽略的词法空白）以及 `#` 行注释**！

例如以下这段完全合法的 GraphQL 文档，可以轻松绕过 `"__schema{"` 的死板子串判断，但在真正的 GraphQL 词法分析器（Lexer）眼里，它与紧凑写法生成的是完全相同的抽象语法树（AST）：

```graphql
query {
  __schema   # 行注释与换行在词法阶段会被引擎自动丢弃
  {
    queryType { name }
  }
}
```

因此，**治理自省的唯一可靠方式是在 GraphQL 执行引擎配置层（如 Apollo Server 的 `introspection: false` 或自定义 AST 校验规则 `NoSchemaIntrospectionCustomRule`）显式关闭**，绝不可依赖外围基于简单字符串的脆弱黑名单。

---

## 四、解析器参数鉴权、别名（Aliases）成本治理与完整代码实验

除了元数据暴露与传输层约束，GraphQL 在实际执行阶段还有两类极易踩坑的核心机制：**解析器参数处理（Unsanitized Arguments）**与**别名查询堆叠（Aliases）**。

### 4.1 解析器参数与对象级归属鉴权（IDOR / BOLA 防护）

GraphQL 允许客户端为任意字段传入参数，例如 `loan(id: 2001) { loanId bookTitle }`。由于所有请求都经过同一个 `/graphql` 入口，传统的基于 URL 路径前缀的中间件鉴权（例如“仅拦截 `/admin/*`”）在此会完全失效。

如果某个字段解析器（Resolver）仅仅检查了“用户是否已登录”，而直接将客户端传入的 `id` 参数交给数据库查询函数，未核对目标记录的 `member_id` 是否等于当前会话用户 ID，就会引发典型的**不安全直接对象引用（IDOR / OWASP API1 对象级越权）**；同理，如果解析器将字符串搜索参数直接拼接进 SQL 或 NoSQL 语句中，则会引发后端注入缺陷。

因此，GraphQL 架构必须坚持**授权逻辑下沉到业务层 / Resolver 层**：每一次数据加载都必须接收当前已认证的上下文对象 `context.current_user`，在数据源查询条件或返回前强制验证归属权与角色权限。

### 4.2 别名（Aliases）机制为何会使传统 HTTP 限流失效

在 GraphQL 规范中，同一对象层级下不能出现两个同名的返回字段键。为了支持客户端在一次网络往返中查询同一字段的多组不同参数，协议设计了**别名（Aliases）**语法——`别名: 真实字段名(参数)`：

```graphql
query FetchMultipleBooks {
  item1: catalogBook(sku: "CS-101") { title stock }
  item2: catalogBook(sku: "CS-102") { title stock }
  item3: catalogBook(sku: "CS-103") { title stock }
}
```

从网络传输层来看，这仅仅是 **1 次 `POST /graphql` HTTP 请求**；但在 GraphQL 引擎内部，服务端却真实执行了 **3 次 `catalogBook` 解析器调用**。如果网关的速率限制器仅仅按照“每分钟允许多少次 HTTP POST 请求”来计数，单个 HTTP 请求内就可能借助数百个别名打包触发成百上千次高开销解析器调用（例如数据库聚合查询、验证码核验或外部接口调用），造成传统限流失效甚至引发服务计算资源耗尽（DoS）。

**工程治理思路**：限流与配额控制不能只停留在 HTTP 连接层，而必须深入到 GraphQL AST 校验层，引入四项协同保护：
- **最大别名数量上限（Max Alias Limit）**；
- **最大嵌套深度限制（Max Depth Limit）**，阻止循环引用图谱（如 `author -> books -> author -> books...`）无限展开；
- **查询代价预算（Query Cost / Complexity Analysis）**，按字段计算权重累加总分并扣减用户速率配额；
- **持久化查询白名单（Persisted Queries）**，高安全场景下仅允许执行预注册的固定查询哈希，彻底拒绝任意自由构造的复杂查询。

### 4.3 实操代码：GraphQL 词法分析、策略网关与解析器鉴权教学模型

以下零外部依赖的 Python 3 完整代码实现了简化版 GraphQL 词法分析器、生产网关策略引擎以及解析器归属校验对照实验，直观展示四大核心安全机理：

```python
"""
本地教学实验：GraphQL 词法结构分析、查询复杂度治理与解析器归属校验模型
纯内存静态分析与本地逻辑演示，无任何网络请求。
"""
import re
from dataclasses import dataclass
from typing import Any, Dict, List, Optional, Tuple

# GraphQL 简化词法规则：忽略行注释与空白，提取标识符、冒号、花括号等核心语法符号
GQL_TOKEN_RE = re.compile(
    r"""
    (?P<COMMENT>\#[^\n]*)            |  # 行注释（解析阶段会被引擎忽略）
    (?P<STRING>"(?:\\.|[^"\\])*")    |  # 字符串字面量
    (?P<NAME>[_A-Za-z][_0-9A-Za-z]*) |  # 类型名、字段名、别名或元字段(__schema等)
    (?P<COLON>:)                     |  # 别名分隔符或参数键值分隔符
    (?P<LBRACE>\{)                   |  # 选择集起始
    (?P<RBRACE>\})                   |  # 选择集结束
    (?P<LPAREN>\()                   |  # 参数列表起始
    (?P<RPAREN>\))                   |  # 参数列表结束
    (?P<WS>[\s,]+)                      # 空白字符与 GraphQL 可选逗号分隔符
    """,
    re.VERBOSE,
)


def tokenize_graphql(document: str) -> List[Tuple[str, str]]:
    """去除注释与空白，将 GraphQL 查询文档转换为标准 Token 序列"""
    tokens: List[Tuple[str, str]] = []
    for match in GQL_TOKEN_RE.finditer(document):
        kind = match.lastgroup
        if kind in ("WS", "COMMENT"):
            continue
        tokens.append((kind, match.group()))
    return tokens


@dataclass
class QueryMetrics:
    """GraphQL 文档静态审计指标"""
    uses_introspection: bool
    max_depth: int
    alias_count: int
    field_count: int


def inspect_graphql_document(document: str) -> QueryMetrics:
    """
    基于 Token 流计算查询的结构性治理指标：
    1. 精确检测 __schema / __type 自省元字段（不受换行、空格与注释干扰）
    2. 统计选择集最大嵌套深度（控制深层嵌套开销）
    3. 统计别名（Alias）数量（防止单次 HTTP 请求内堆叠过多解析器调用）
    """
    tokens = tokenize_graphql(document)
    uses_introspection = False
    depth = 0
    max_depth = 0
    paren_depth = 0
    alias_count = 0
    field_count = 0

    for idx, (kind, val) in enumerate(tokens):
        if kind == "LBRACE" and paren_depth == 0:
            # 仅统计选择集花括号，忽略参数圆括号内的 Input Object 字面量
            depth += 1
            max_depth = max(max_depth, depth)
        elif kind == "RBRACE" and paren_depth == 0:
            depth = max(0, depth - 1)
        elif kind == "LPAREN":
            paren_depth += 1
        elif kind == "RPAREN":
            paren_depth = max(0, paren_depth - 1)
        elif kind == "NAME" and paren_depth == 0:
            # 识别自省元字段（注意 __typename 属于常规客户端缓存使用的保留字段）
            if val in ("__schema", "__type"):
                uses_introspection = True
            # 在选择集内（depth > 0），出现 "NAME : NAME" 模式说明前一个 NAME 是别名
            if depth > 0:
                if (
                    idx + 2 < len(tokens)
                    and tokens[idx + 1][0] == "COLON"
                    and tokens[idx + 2][0] == "NAME"
                ):
                    alias_count += 1
                else:
                    field_count += 1

    return QueryMetrics(
        uses_introspection=uses_introspection,
        max_depth=max_depth,
        alias_count=alias_count,
        field_count=field_count,
    )


def naive_substring_introspection_filter(document: str) -> bool:
    """[反例] 仅靠子串检查 '__schema{'，遇到合法空白或换行即失效"""
    return "__schema{" in document


def evaluate_graphql_gateway_policy(
    http_method: str,
    content_type: str,
    document: str,
    *,
    production_mode: bool = True,
    max_depth_limit: int = 4,
    max_alias_limit: int = 3,
) -> Tuple[bool, str]:
    """GraphQL 生产网关策略检查器（传输层防 CSRF + 词法结构治理）"""
    if http_method.upper() != "POST":
        return False, f"拒绝非 POST 方法 ({http_method})，防止跨站表单或链接触发查询"
    media_type = content_type.split(";")[0].strip().lower()
    if media_type != "application/json":
        return False, f"拒绝非 JSON 媒体类型 ({media_type})，仅接受 application/json"

    metrics = inspect_graphql_document(document)
    if production_mode and metrics.uses_introspection:
        return False, "生产环境已关闭引擎级 Introspection（阻止 __schema / __type）"
    if metrics.max_depth > max_depth_limit:
        return False, f"查询深度 ({metrics.max_depth}) 超出预算上限 ({max_depth_limit})"
    if metrics.alias_count > max_alias_limit:
        return False, f"单次请求别名数 ({metrics.alias_count}) 超出配额上限 ({max_alias_limit})"

    return (
        True,
        f"策略通过 (depth={metrics.max_depth}, aliases={metrics.alias_count}, fields={metrics.field_count})",
    )


# ==================== 解析器级归属权校验对照（IDOR / BOLA 防护） ====================

BOOK_LOANS_DB: Dict[int, Dict[str, Any]] = {
    2001: {"loan_id": 2001, "member_id": 42, "book_title": "Operating Systems Concepts"},
    2002: {"loan_id": 2002, "member_id": 88, "book_title": "Compilers: Principles and Tools"},
}


def resolve_loan_without_owner_check(loan_id: int, current_member_id: int) -> Optional[Dict[str, Any]]:
    """[反例] 解析器直接信任入参 loan_id 查库返回，未核对当前用户归属"""
    _ = current_member_id
    return BOOK_LOANS_DB.get(loan_id)


def resolve_loan_with_owner_check(loan_id: int, current_member_id: int) -> Dict[str, Any]:
    """[正例] 解析器强制核对目标记录 owner 与当前会话主体，返回统一错误"""
    record = BOOK_LOANS_DB.get(loan_id)
    if record is None or record["member_id"] != current_member_id:
        raise PermissionError("目标借阅记录不存在或无访问权限")
    return record


if __name__ == "__main__":
    print("=== [实验 1] 子串匹配 vs 词法级 Introspection 治理 ===")
    formatted_introspection = """
    query {
      __schema   # 符合 GraphQL 语法规范的注释与换行
      {
        queryType { name }
      }
    }
    """
    print(f"简单子串匹配 ('__schema{{') 检测结果: {naive_substring_introspection_filter(formatted_introspection)}")
    ok, msg = evaluate_graphql_gateway_policy("POST", "application/json", formatted_introspection)
    print(f"词法策略引擎检测结果: passed={ok} | {msg}")

    print("\n=== [实验 2] 单次 HTTP 请求内多别名调用 vs 别名配额治理 ===")
    batched_alias_query = """
    query {
      item1: catalogBook(sku: "CS-101") { title stock }
      item2: catalogBook(sku: "CS-102") { title stock }
      item3: catalogBook(sku: "CS-103") { title stock }
      item4: catalogBook(sku: "CS-104") { title stock }
      item5: catalogBook(sku: "CS-105") { title stock }
    }
    """
    ok, msg = evaluate_graphql_gateway_policy("POST", "application/json", batched_alias_query)
    print(f"多别名查询策略判定: passed={ok} | {msg}")

    print("\n=== [实验 3] HTTP 方法与 Content-Type 传输约束检验 ===")
    normal_query = "query { currentMember { id displayName } }"
    for method, ct in [
        ("GET", "text/plain"),
        ("POST", "application/x-www-form-urlencoded"),
        ("POST", "application/json; charset=utf-8"),
    ]:
        ok, msg = evaluate_graphql_gateway_policy(method, ct, normal_query)
        print(f"  {method:<4} + {ct:<36} -> passed={str(ok):<5} | {msg}")

    print("\n=== [实验 4] 解析器参数归属校验对照 ===")
    print(f"[缺少归属校验] 读者 42 读取记录 2002: {resolve_loan_without_owner_check(2002, 42)}")
    try:
        resolve_loan_with_owner_check(2002, 42)
    except PermissionError as err:
        print(f"[启用归属校验] 读者 42 读取记录 2002: 已拒绝 -> {err}")
    print(f"[启用归属校验] 读者 42 读取自有记录 2001: {resolve_loan_with_owner_check(2001, 42)}")
```

实测运行输出：

```text
=== [实验 1] 子串匹配 vs 词法级 Introspection 治理 ===
简单子串匹配 ('__schema{') 检测结果: False
词法策略引擎检测结果: passed=False | 生产环境已关闭引擎级 Introspection（阻止 __schema / __type）

=== [实验 2] 单次 HTTP 请求内多别名调用 vs 别名配额治理 ===
多别名查询策略判定: passed=False | 单次请求别名数 (5) 超出配额上限 (3)

=== [实验 3] HTTP 方法与 Content-Type 传输约束检验 ===
  GET  + text/plain                           -> passed=False | 拒绝非 POST 方法 (GET)，防止跨站表单或链接触发查询
  POST + application/x-www-form-urlencoded    -> passed=False | 拒绝非 JSON 媒体类型 (application/x-www-form-urlencoded)，仅接受 application/json
  POST + application/json; charset=utf-8      -> passed=True  | 策略通过 (depth=2, aliases=0, fields=3)

=== [实验 4] 解析器参数归属校验对照 ===
[缺少归属校验] 读者 42 读取记录 2002: {'loan_id': 2002, 'member_id': 88, 'book_title': 'Compilers: Principles and Tools'}
[启用归属校验] 读者 42 读取记录 2002: 已拒绝 -> 目标借阅记录不存在或无访问权限
[启用归属校验] 读者 42 读取自有记录 2001: {'loan_id': 2001, 'member_id': 42, 'book_title': 'Operating Systems Concepts'}
```

---

## 五、前端逆向观测与生产级 GraphQL 纵深防御清单

在浏览器中分析采用 Apollo Client、Relay 或 urql 的现代前端应用时，由于所有请求在 Chrome DevTools **Network** 面板里往往都显示为同一个名称（如一长串 `/graphql`），直接逐条点开 Payload 效率较低。

### 5.1 Chrome DevTools GraphQL 流量分组观测脚本（仅限授权本地调试）

在 Chrome DevTools → **Sources → Snippets** 中挂载以下轻量观测脚本，可以自动解析标准 GraphQL JSON 请求体中的 `operationName`、`query` 摘要、`variables` 参数键名以及 `extensions.persistedQuery` 持久化查询哈希，并在控制台按操作名折叠输出：

```javascript
// Chrome DevTools Snippet：GraphQL Fetch 流量结构化观测器（仅限授权本地调试）
(function installGraphQLObserver() {
  const originalFetch = window.fetch;

  window.fetch = async function (input, init = {}) {
    const url = typeof input === "string" ? input : input.url;
    const method = (init.method || "GET").toUpperCase();

    if (typeof init.body === "string") {
      try {
        const payload = JSON.parse(init.body);
        // 识别标准 GraphQL 请求（含 query 字段或 Apollo Persisted Query 扩展）
        if (
          payload &&
          (typeof payload.query === "string" || payload.extensions?.persistedQuery)
        ) {
          const queryPreview = (payload.query || "<PersistedQuery>")
            .replace(/\s+/g, " ")
            .slice(0, 120);
          console.groupCollapsed(
            `[GraphQL-Audit] ${method} ${url} | op=${payload.operationName || "anonymous"}`
          );
          console.log("Query 摘要:", queryPreview);
          console.log("Variables 变量键:", Object.keys(payload.variables || {}));
          console.log(
            "PersistedQuery 扩展:",
            payload.extensions?.persistedQuery || null
          );
          console.groupEnd();
        }
      } catch (_) {
        // 忽略非 JSON 请求体
      }
    }
    return originalFetch.apply(this, arguments);
  };

  console.log("[GraphQL-Audit] GraphQL fetch 观测钩子已挂载（仅限授权本地调试）");
})();
```

在授权调试页面触发查询后，控制台输出示例：

```text
[GraphQL-Audit] GraphQL fetch 观测钩子已挂载（仅限授权本地调试）
▸ [GraphQL-Audit] POST /graphql | op=GetMemberLoans
    Query 摘要: query GetMemberLoans($memberId: ID!) { currentMember { id loans(limit: 10) { loanId bookTitle } } }
    Variables 变量键: ['memberId']
    PersistedQuery 扩展: null
```

> [!TIP]
> **JavaScript 逆向分析视角衔接（静态还原前端 GraphQL 操作）**
> 即使生产后端已严格关闭 Introspection，前端打包产物（`.js` bundle）依然需要携带向后端发送的查询语句或 AST 对象。在 **Chrome DevTools → Sources** 中搜索 `"OperationDefinition"`、`__typename`、`operationName` 或 `gql\``，常常能直接定位到由 `graphql-tag` 编译后的完整查询定义与变量类型声明；若项目启用了 **Persisted Queries**，网络包里只会看到 `sha256Hash`，此时也需结合前端 JS 源码或构建映射表来理解每个哈希对应的业务操作。

### 5.2 生产环境 GraphQL 安全加固检查清单

| 防护维度 | 核心工程措施 | 对应化解的风险 |
| :--- | :--- | :--- |
| **元数据收敛** | 在 GraphQL 引擎层显式关闭生产环境 **Introspection**，同时禁用或覆写错误响应以移除 **`Did you mean` 字段建议** | Schema 完整结构与内部遗留 Mutation 暴露 |
| **传输层与 CSRF 防护** | 强制仅接受 **`POST`** + 精确 **`Content-Type: application/json`**；配合 `SameSite` Cookie、严格 CORS 白名单或 Anti-CSRF Token | 基于 `GET` 或表单简单请求的 GraphQL CSRF |
| **细粒度解析器鉴权** | 在每个敏感 Resolver / 业务服务层强制核验当前会话角色与目标对象归属关系（RBAC / ABAC） | 未校验参数引发的对象级越权（IDOR / BOLA） |
| **输入参数校验与参数化查询** | 使用强类型 Input Schema、标量长度/正则校验与数据库参数化绑定处理所有 GraphQL 参数 | 解析器下层 SQL / NoSQL 注入与业务逻辑异常 |
| **执行前 AST 成本治理** | 配置 **最大嵌套深度（Max Depth）**、**最大别名数（Max Aliases）**、**批量查询数组上限** 与 **查询复杂度计分限流** | 别名堆叠绕过传统限流与深层嵌套 DoS |
| **高敏场景查询白名单** | 对核心金融、账号或管理类接口启用 **Persisted Queries（持久化查询白名单）**，拒绝客户端自由拼装任意查询 | 任意构造复杂查询探测内部图谱 |

> [!WARNING]
> **常见工程误区与避坑指南**
> 1. **以为关闭了 `__schema` 就彻底隐藏了 Schema**：如果忘记关闭引擎的 **Field Suggestions（`"Did you mean ...?"`）** 或将详细的栈追踪错误直接返回客户端，仍会通过错误消息逐步泄露真实字段名与参数类型。
> 2. **把认证/鉴权写在 HTTP 网关而不在 Resolver 中校验**：GraphQL 是单端点图查询协议，同一条 `Query` 里可能同时请求了公开的 `catalogBook` 和受限的 `memberProfile`；如果缺少字段级和对象级解析器校验，极易产生隐蔽的越权数据关联路径。
> 3. **忽略 JSON 数组批量请求（Query Batching）**：除了单条查询里的 Aliases，部分 GraphQL 服务端还默认允许客户端把多条查询放进同一个 JSON 数组 `[{query: ...}, {query: ...}]` 一次性提交。生产环境应明确关闭不必要的批量数组特性或对其总成本进行统一计费限流。

---

## 课后动手小练习

### 练习 1：分析 GraphQL 词法特性与脆弱过滤器的失效原因

某开发团队没有修改 GraphQL 引擎配置，而是在反向代理层加了一条简单规则：“若请求体字符串包含 `__schema{` 或 `__type(`，则返回 403”。请结合 GraphQL 语法规范回答：
1. 为什么这条字符串规则在逻辑上是不完备的？（举出至少两种合法的 GraphQL 语法排版方式）
2. 正确的生产级关闭 Introspection 方案应当部署在哪一层？

<details><summary>点击查看参考答案与解析</summary>

1. **简单字符串规则不完备的原因**：
   - **空白与换行**：GraphQL 词法分析器在执行前会跳过所有空格、制表符和换行符，例如 `__schema {` 或 `__schema\n{` 完全合法，却不匹配紧凑子串 `"__schema{"`。
   - **可选逗号与行注释**：GraphQL 规范将逗号 `,` 视为与空格等价的分隔符（Ignored Token），且支持以 `#` 开头的行注释，例如 `__schema # comment\n {` 或 `__type , (name: "User")` 均可正常解析。
   - **JSON Unicode 转义**：由于 GraphQL 请求通常承载在 `application/json` 字符串字段中，JSON 解析器还会先将 `\u005f` 解码还原为下划线 `_`，使纯文本匹配防线彻底失效。
2. **正确方案**：
   - 必须在 **JSON 解析完成且生成 GraphQL AST 之后的引擎校验层（Validation Phase）** 显式关闭 Introspection（例如 Apollo Server 设置 `introspection: false`，或在 GraphQL 执行引擎的 `validationRules` 中注册官方 `NoSchemaIntrospectionCustomRule`），从语法树节点层面一劳永逸地禁止对 `__schema` 与 `__type` 元字段的引用。

</details>

---

### 练习 2：计算 GraphQL 查询的结构指标并设计配额规则

观察下面这条向图书系统发起的 GraphQL 查询：

```graphql
query BatchLookup {
  b1: book(id: 1) {
    title
    author {
      name
      books {
        title
      }
    }
  }
  b2: book(id: 2) {
    title
  }
}
```

1. 请计算该查询的 **最大选择集嵌套深度（Max Depth）**（最外层 `{ ... }` 记为第 1 层）和 **别名数量（Alias Count）**。
2. 为什么循环关联类型（`Book -> Author -> Books -> Author...`）在生产环境中必须配合最大深度限制或复杂度计分？

<details><summary>点击查看参考答案与解析</summary>

1. **指标计算**：
   - **最大嵌套深度（Max Depth）为 4**：
     - 第 1 层：`query BatchLookup { ... }`
     - 第 2 层：`b1: book(id: 1) { ... }`
     - 第 3 层：`author { ... }`
     - 第 4 层：`books { title }`
   - **别名数量（Alias Count）为 2**：分别为 `b1` 与 `b2`。
2. **循环关联图谱的资源风险**：
   - 当 Schema 中存在双向关联（`Book.author` 指向 `Author`，`Author.books` 又返回 `[Book]` 列表）时，客户端只需简单重复嵌套几层即可触发指数级放大的数据库关联查询（例如 1 本书 → 2 位作者 → 每人 20 本书 → 再展开作者，几层嵌套就会产生数万次对象解析），即经典的 **N+1 与图展开资源耗尽问题**。
   - 因此，生产级 GraphQL 服务端应同时部署 **DataLoader 批处理缓存**、**最大深度上限（如 5–7 层）**、**列表分页上限（强制 `limit <= 50`）** 以及 **总查询复杂度预算控制**。

</details>

---

### 练习 3：扩展第四节的 Python 策略引擎以实现高开销字段加权计费

基于第四节的 `inspect_graphql_document` 与 `evaluate_graphql_gateway_policy`，思考并编写一个补充校验函数 `calculate_weighted_cost(document: str, field_weights: Dict[str, int], max_cost: int) -> Tuple[bool, int]`：
- 默认每个普通字段权重为 `1`；
- 对高开销解析器字段（如 `field_weights = {"catalogBook": 5, "exportReport": 20}`）按指定权重累计；
- 若累计总权重超过 `max_cost` 则返回 `(False, total_cost)`，否则返回 `(True, total_cost)`。

<details><summary>点击查看参考答案与解析</summary>

```python
from typing import Dict, Tuple


def calculate_weighted_cost(
    document: str,
    field_weights: Dict[str, int],
    max_cost: int,
) -> Tuple[bool, int]:
    """基于 Token 流按字段真实名称累计查询代价（自动剥离别名前缀）"""
    tokens = tokenize_graphql(document)
    depth = 0
    paren_depth = 0
    total_cost = 0

    for idx, (kind, val) in enumerate(tokens):
        if kind == "LBRACE" and paren_depth == 0:
            # 仅统计选择集花括号，忽略参数圆括号内的 Input Object 字面量
            depth += 1
        elif kind == "RBRACE" and paren_depth == 0:
            depth = max(0, depth - 1)
        elif kind == "LPAREN":
            paren_depth += 1
        elif kind == "RPAREN":
            paren_depth = max(0, paren_depth - 1)
        elif kind == "NAME" and depth > 0 and paren_depth == 0:
            # 若紧跟冒号，说明当前 NAME 只是客户端自定义的别名，跳过别名本身，只对紧随其后的真实字段计费
            if idx + 1 < len(tokens) and tokens[idx + 1][0] == "COLON":
                continue
            total_cost += field_weights.get(val, 1)

    return (total_cost <= max_cost), total_cost
```

**核心设计亮点**：在计算权重时，算法会跳过 `alias:` 左侧的自定义别名，精准识别冒号右侧的**真实 Schema 字段名**（如 `catalogBook`），从而确保无论客户端如何重命名别名，都会按真实解析器开销准确计入总预算。

</details>

<!-- NEXT_STEP_NAV_START -->
---

> ⬅️ 上一课：[RESTful API 契约审计与服务端接口安全设计（API testing）](./11-api-testing.md) ｜ 📖 [本课目录](./README.md) ｜ ➡️ 下一课：[身份认证漏洞与安全认证架构设计](./06-authentication.md)
