# RESTful API 契约审计与服务端接口安全设计（API testing）

> 📍 **当前位置**：[首页](../../README.md) › [🧭 通关向导](../../LEARNING-PATH.md) › [补充支线](../README.md) › [W.5 PortSwigger Web 安全实验室（32 专题）](./README.md) › 第 2 / 32 课

> | 项目 | 内容 |
> | :--- | :--- |
> | **所属阶段** | [补充支线：Web / JavaScript 逆向方向](../README.md) |
> | **所属课程** | [W.3 PortSwigger Web Security Academy（全 32 个官网专题）](./README.md)（第 11 / 32 课） |
> | **原课程直达** | [API testing — PortSwigger Web Security Academy](https://portswigger.net/web-security/api-testing) |
> | **时长 / 章节范围** | PortSwigger 官网专题（涵盖 API 架构与资产清点、人类可读与机器可读文档、HTTP 方法与内容类型协商、未公开端点与隐藏字段治理、批量赋值 Mass Assignment 防护、服务端参数序列化边界及 OWASP API Top 10 防御体系） |
> | **前置知识** | 完成 [10 File upload vulnerabilities](./10-file-upload.md)，熟悉 HTTP 请求方法、状态码、`Content-Type` 媒体类型、JSON 数据结构与 Chrome DevTools Network 面板 |
> | **资料溯源与严谨度标注** | 基于 PortSwigger Web Security Academy 官网 `API testing` 专题正文与小节大纲编写；文内所有 Python 与 JavaScript 教学示例均在本地环境验证通过，严格采用软件工程架构与蓝队防御审计视角讲解，不涉及未授权系统的主动探测 |

---

## 本节学习目标

学完本课，你将能够：

1. 理解现代前后端分离应用中 **RESTful / JSON API** 的核心结构，说明为何浏览器前端页面中未直接展示的后端端点与参数同样属于关键资产边界。
2. 区分 **人类可读文档（Human-readable Documentation）** 与 **机器可读契约文档（Machine-readable Documentation，如 OpenAPI / Swagger JSON）** 的差异，掌握基于 OpenAPI 规范自动化清点接口清单与只读字段的方法。
3. 掌握 HTTP 方法协商（`GET` / `POST` / `PUT` / `PATCH` / `DELETE` / `OPTIONS`）与内容类型协商（`Content-Type`）在服务端路由与解析器层的底层机理，识别多解析器并存引发的校验不一致问题。
4. 深入理解 **批量赋值（Mass Assignment）** 与 **服务端参数污染（Server-Side Parameter Pollution, SSPP）** 的代码级成因，能够使用严格 **DTO 白名单** 与 **结构化 URL 编码器** 实现零缺陷修复。
5. 结合 **Chrome DevTools** 与前端 JavaScript 静态分析视角，快速比对接口响应模型与前端表单提交字段，建立与 **OWASP API Security Top 10 (2023)** 对齐的接口安全审计流程。

---

## 核心英文术语对照表

| 英文术语 | 中文含义 | 本课核心理解 |
| :--- | :--- | :--- |
| **Application Programming Interface (API)** | 应用程序编程接口 | 不同软件系统或前后端模块之间交换结构化数据与触发业务操作的标准通信契约 |
| **RESTful API** | 表述性状态转移风格接口 | 以资源路径（如 `/api/v1/books`）为标识、以 HTTP 动词表达增删改查（CRUD）语义的架构风格 |
| **API Endpoint** | API 端点 | 服务端接收特定资源请求的具体 URL 路径位置，例如 `/api/books` 或 `/api/books/mystery` |
| **API Reconnaissance (API Recon)** | API 资产清点与契约盘点 | 在授权安全评估或架构治理初期，全面梳理端点路径、支持方法、媒体类型、参数结构与鉴权策略的过程 |
| **OpenAPI Specification (OAS / Swagger)** | OpenAPI 机器可读接口规范 | 以 JSON 或 YAML 描述 REST API 路径、参数、数据模型与认证方式的行业标准契约文档 |
| **Content-Type Negotiation** | 内容类型协商 | 客户端通过 `Content-Type` 声明请求体编码格式（JSON、表单、XML），服务端据此分派对应反序列化器的机制 |
| **Data Transfer Object (DTO)** | 数据传输对象 | 专门用于界定接口输入/输出字段边界的独立数据模型，避免直接将数据库持久层实体暴露给客户端 |
| **Mass Assignment** | 批量赋值（自动绑定失控） | 框架自动将客户端提交的所有属性映射到后端内部对象字段，导致只读或敏感状态属性被意外改写的编程缺陷 |
| **Server-Side Parameter Pollution (SSPP)** | 服务端参数污染 | 网关或前端后端服务（BFF）将未编码的用户输入直接拼接到内部 API 请求 URL 中，导致查询边界发生歧义的缺陷 |
| **OWASP API Security Top 10** | OWASP API 安全十大风险 | 国际 Web 安全组织发布的 API 专项风险清单（2023 版），涵盖对象级越权、属性级越权与资产清单管理不足等 |
| **Read-Only Property (`readOnly`)** | 只读属性 | 在数据契约中仅允许服务端在读取响应中返回、严禁客户端在创建或更新请求中自行指定的字段（如 `id`、`role`） |
| **Rate Limiting** | 速率限制 | 服务端按用户、令牌或来源维度限制单位时间内的 API 调用频次，保障服务可用性与防滥用 |

---

## 一、为什么现代 Web 安全评估离不开 API 审计

PortSwigger 官网在本专题开篇指出：**几乎所有现代动态网站底层都由 API 驱动**。无论是单页应用（SPA）、移动客户端还是微服务网关，浏览器中看到的界面往往只是后端 RESTful / JSON API 的一个子集。

从软件工程演进来看，前后端分离架构带来了三类极易被忽视的架构盲区：

1. **前端 UI 与后端路由的不对称性**：管理后台、历史版本客户端或移动端可能共享同一套后端 API。即使网页界面上没有“删除”或“修改等级”按钮，后端路由器仍可能保留了 `DELETE /api/v1/members/{id}` 或未在文档中注销的旧版路径。
2. **数据序列化模型的过度复用**：后端工程师为了减少样板代码，常常让 `GET`（读取响应）与 `PATCH` / `PUT`（更新入参）共用同一个 ORM 实体类。当数据库实体中包含 `membership_tier`、`borrow_quota` 或 `status` 等内部字段时，若缺少输入白名单，就会引发属性级权限失控（OWASP API3:2023）。
3. **多层网关转发时的语义偏移**：现代 Web 应用普遍采用“浏览器 → 公共 API 网关（BFF） → 内部微服务 API”的分层结构。如果公共网关在构造内部 HTTP 请求时采用简单字符串拼接，特殊字符（如 `&`、`#`、`../`）可能在内部服务解析阶段改变原本的参数语义。

下面的流程图展示了客户端请求穿过前端、公共网关、路由解析层直至内部服务的完整数据流，以及各环节对应的核心审计检查点：

```mermaid
flowchart LR
    A["客户端浏览器或前端 JS"] -->|"1. 发起 REST 请求与 Media Type"| B["公共 API 网关与路由层"]
    B -->|"2. 鉴权、方法校验与 DTO 白名单过滤"| C["业务逻辑与 ORM 模型层"]
    B -->|"3. 结构化参数编码 urlencode"| D["内部微服务 REST API"]
    C -->|"4. 返回受控响应模型"| A
    D -->|"5. 返回内部聚合数据"| B
```

---

## 二、API 资产清点与机器可读文档分析

在授权的企业级安全审计或上线前 QA 评审中，首要步骤并非盲目尝试各种输入，而是**全面盘点 API 的契约边界（API Recon）**。我们需要回答四个基础架构问题：

- **有哪些端点（Endpoints）？** 例如资源集合端点 `/api/books` 与子资源端点 `/api/books/mystery`，以及不同版本号前缀 `/api/v1/...`、`/api/v2/...`。
- **接受哪些输入参数？** 包括路径参数（Path Parameter）、查询参数（Query Parameter）、请求头与请求体中的必填/可选字段。
- **支持哪些 HTTP 方法与媒体类型？** 同一个 URL 路径对 `GET`、`POST`、`PUT`、`PATCH`、`DELETE`、`OPTIONS` 可能绑定了截然不同的控制器函数与鉴权策略。
- **具备何种认证、授权与限流策略？** 例如 Bearer JWT、Cookie 会话、API Key 以及对应的速率配额。

### 2.1 人类可读文档与机器可读文档的协同

API 文档通常分为两类：
- **人类可读文档（Human-readable Documentation）**：面向开发者的门户页面（如 Swagger UI、ReDoc、Markdown 接口说明），提供示例报文与业务场景解释。
- **机器可读文档（Machine-readable Documentation）**：采用结构化 JSON 或 YAML 编写的标准契约（如 **OpenAPI 3.x**、Swagger 2.0、WADL），供代码生成器、自动化测试平台以及安全审计插件（例如 Burp Suite 的 OpenAPI Parser 扩展）直接解析。

在代码仓库巡检与预发环境配置审计中，开发团队经常需要核查是否存在无意暴露到公网的文档路径，典型默认路径包括：
- `/api`、`/api/docs`
- `/swagger/index.html`、`/swagger-ui.html`
- `/openapi.json`、`/v3/api-docs`、`/swagger.json`

从路径层级规律来看，如果审计人员在前端流量中观察到资源端点 `/api/v1/users/update`，向上逐级核查其基础路径（`/api/v1/users`、`/api/v1`、`/api`）是检查是否存在默认文档页面或目录索引暴露的标准配置核对动作。

### 2.2 实操代码：静态解析 OpenAPI 3.0 契约并识别只读字段风险

下面这段完整的 Python 3 脚本演示了安全工程师如何离线解析一份机器可读的 OpenAPI 3.0 文档，自动输出所有端点、HTTP 方法、鉴权状态与可接受的 `Content-Type`，并精准标记出“写操作直接复用含只读/敏感字段实体模型”的架构隐患：

```python
"""
本地教学实验 1：基于 OpenAPI 3.0 机器可读文档的静态契约审计脚本
仅解析本地内存中的示例 OpenAPI 规范，演示 API 资产清点与模型复用风险识别。
"""
from typing import Any, Dict, List

# 模拟授权代码评审中导出的 OpenAPI 3.0 规范（通常对应 /openapi.json）
SAMPLE_OPENAPI_SPEC: Dict[str, Any] = {
    "openapi": "3.0.3",
    "info": {"title": "Library Catalog Service", "version": "1.2.0"},
    "components": {
        "schemas": {
            "MemberProfile": {
                "type": "object",
                "properties": {
                    "id": {"type": "integer", "readOnly": True},
                    "display_name": {"type": "string"},
                    "email": {"type": "string"},
                    "membership_tier": {"type": "string", "readOnly": True},
                    "borrow_quota": {"type": "integer", "readOnly": True},
                },
            }
        }
    },
    "paths": {
        "/api/v1/books": {
            "get": {
                "summary": "获取馆藏图书列表",
                "security": [],
                "responses": {"200": {"description": "OK"}},
            }
        },
        "/api/v1/members/{id}": {
            "get": {
                "summary": "读取读者资料",
                "security": [{"bearerAuth": []}],
                "responses": {
                    "200": {
                        "description": "OK",
                        "content": {
                            "application/json": {
                                "schema": {"$ref": "#/components/schemas/MemberProfile"}
                            }
                        },
                    }
                },
            },
            "patch": {
                "summary": "更新读者基本资料",
                "security": [{"bearerAuth": []}],
                "requestBody": {
                    "content": {
                        "application/json": {
                            "schema": {"$ref": "#/components/schemas/MemberProfile"}
                        },
                        "application/x-www-form-urlencoded": {
                            "schema": {"$ref": "#/components/schemas/MemberProfile"}
                        },
                    }
                },
                "responses": {"200": {"description": "Updated"}},
            },
            "delete": {
                "summary": "注销读者记录（管理后台保留端点）",
                "security": [{"bearerAuth": []}],
                "responses": {"204": {"description": "No Content"}},
            },
        },
    },
}

# 高关注度内部状态字段关键词（用于辅助人工复核）
PROTECTED_FIELD_HINTS = ("tier", "quota", "role", "discount", "balance", "status")


def inspect_openapi_contract(spec: Dict[str, Any]) -> None:
    """静态遍历 OpenAPI 文档，输出资产清单并检查写接口的模型复用隐患"""
    info = spec.get("info", {})
    print(f"=== OpenAPI 契约审计报告: {info.get('title')} v{info.get('version')} ===")
    schemas = spec.get("components", {}).get("schemas", {})

    for path, methods in spec.get("paths", {}).items():
        for method, operation in methods.items():
            # 检查该操作是否声明了非空的认证方案
            has_auth = bool(operation.get("security"))
            # 提取请求体声明支持的所有 Content-Type 媒体类型
            media_types: List[str] = list(
                operation.get("requestBody", {}).get("content", {}).keys()
            )
            mt_text = ", ".join(media_types) if media_types else "无请求体"
            print(
                f"  - {method.upper():<6} {path:<22} | "
                f"认证声明: {'必需' if has_auth else '公开'} | "
                f"媒体类型: {mt_text}"
            )
            # 重点核查请求体引用的 Schema 是否混入了 readOnly 或敏感业务字段
            for mt, body_info in operation.get("requestBody", {}).get("content", {}).items():
                ref = body_info.get("schema", {}).get("$ref", "")
                if ref.startswith("#/components/schemas/"):
                    schema_name = ref.split("/")[-1]
                    props = schemas.get(schema_name, {}).get("properties", {})
                    readonly_or_protected = [
                        fname
                        for fname, fmeta in props.items()
                        if fmeta.get("readOnly")
                        or any(h in fname.lower() for h in PROTECTED_FIELD_HINTS)
                    ]
                    if readonly_or_protected:
                        print(
                            f"    [审计提醒] {method.upper()} {path} ({mt}) 复用了完整实体 "
                            f"{schema_name}，包含只读/受保护字段: {readonly_or_protected}"
                        )


if __name__ == "__main__":
    inspect_openapi_contract(SAMPLE_OPENAPI_SPEC)
```

运行结果示例：

```text
=== OpenAPI 契约审计报告: Library Catalog Service v1.2.0 ===
  - GET    /api/v1/books          | 认证声明: 公开 | 媒体类型: 无请求体
  - GET    /api/v1/members/{id}   | 认证声明: 必需 | 媒体类型: 无请求体
  - PATCH  /api/v1/members/{id}   | 认证声明: 必需 | 媒体类型: application/json, application/x-www-form-urlencoded
    [审计提醒] PATCH /api/v1/members/{id} (application/json) 复用了完整实体 MemberProfile，包含只读/受保护字段: ['id', 'membership_tier', 'borrow_quota']
    [审计提醒] PATCH /api/v1/members/{id} (application/x-www-form-urlencoded) 复用了完整实体 MemberProfile，包含只读/受保护字段: ['id', 'membership_tier', 'borrow_quota']
  - DELETE /api/v1/members/{id}   | 认证声明: 必需 | 媒体类型: 无请求体
```

> [!TIP]
> **浏览器逆向视角衔接（从前端 JS 源码还原隐藏 API 契约）**
> 即使生产环境规范地关闭了 `/openapi.json` 与 Swagger UI，前端单页应用的打包脚本（Webpack / Vite 生成的 `.js` bundle 与 Source Map）往往仍然包含完整的 API 客户端代码。在 **Chrome DevTools → Sources** 中按 `Ctrl+Shift+F` 全局搜索 `/api/`、`fetch(`、`axios.` 或 `PATCH` 等关键词，经常能直接找到前端尚未启用但已写入 SDK 模块的路由常量、接口路径模板以及 TypeScript 编译残留的字段名，为接口契约核对提供第一手线索。

---

## 三、HTTP 方法协商、内容类型与未公开端点治理

拿到初步的端点列表后，API 测试与审计的核心工作是弄清楚**服务端路由层与解析器层究竟如何处理同一个 URL 上的不同请求变体**。在现代 Web 框架（Express、Spring Boot、Django REST Framework、FastAPI）中，同一路径下的行为高度依赖两个协议维度：**HTTP 方法**与 **`Content-Type` 媒体类型**。

### 3.1 HTTP 方法语义与权限一致性核查

在 RESTful 设计中，单个资源路径 `/api/v1/members/101` 往往承载了完整的生命周期操作：

| HTTP 方法 | 典型业务语义 | 常见实现失误与审计关注点 |
| :--- | :--- | :--- |
| `GET` | 读取资源详情 | 仅返回公开视图还是泄露了内部只读字段？对象级权限（是否属于当前用户）是否校验？ |
| `POST` | 创建新资源或触发动作 | 是否重复校验了幂等性、速率限制与字段合法性？ |
| `PUT` | 整体替换资源状态 | 若客户端省略部分字段，服务端是报错还是将缺失字段重置为空值/默认值？ |
| `PATCH` | 局部更新资源属性 | 是否误将所有可序列化字段开放给客户端绑定（批量赋值风险）？ |
| `DELETE` | 删除资源记录 | 即使前端 UI 隐藏了删除入口，后端控制器是否仍然注册了该动词且缺少管理员角色校验？ |
| `OPTIONS` | 查询允许的方法与 CORS 策略 | 响应头 `Allow: GET, PATCH, OPTIONS` 往往直接反映框架为当前路由绑定的动词集合 |

在授权的预发测试环境或 PortSwigger 官方靶场中，审计工程师通常会在 **Burp Repeater** 中对比不同 HTTP 方法的状态码响应差异（例如 `405 Method Not Allowed` 表示路由未注册该方法，而 `401/403` 或 `400 Bad Request` 则说明该方法确实存在控制器处理逻辑）。

### 3.2 内容类型（`Content-Type`）协商与多解析器隐患

许多后端框架默认同时挂载了多个请求体解析中间件（Body Parser），例如 JSON 解析器、URL 编码表单解析器以及 XML 解析器。一个典型接口请求如下：

```http
PATCH /api/v1/members/101 HTTP/1.1
Host: api.campus.local
Authorization: Bearer <token>
Content-Type: application/json

{"display_name": "Lin", "email": "lin@campus.edu"}
```

如果网关或后端框架对**非预期的 `Content-Type`** 未明确返回 `415 Unsupported Media Type`，而同时支持 `application/x-www-form-urlencoded` 或 `application/xml`，就可能引发两类工程风险：
1. **校验逻辑旁路**：某些自定义中间件仅解析 `application/json` 请求体执行字段审计或 WAF 规则检查，而当请求改用 `application/x-www-form-urlencoded` 提交时，底层框架仍将其解析并绑定到控制器参数中，导致安全校验链断裂。
2. **解析器特有缺陷暴露**：例如仅面向 JSON 设计的接口若意外开启了 XML 解析器，可能引入额外的外部实体解析（XXE）风险；若意外接受表单编码且依赖 Cookie 认证，则会削弱针对跨站请求伪造（CSRF）的预检防线。

### 3.3 隐藏端点与隐藏参数的架构成因

PortSwigger 专题中讨论了授权审计阶段如何借助自动化工具（如 Burp Suite 生态中的合规接口巡检工具与参数比对插件）发现文档未覆盖的端点和参数。从蓝队架构治理角度，我们必须理解这些“隐藏接口”从何而来：
- **命名规律延伸**：当应用存在 `/api/v1/user/update` 时，代码库中极可能并存遵循同一命名约定的 `/api/v1/user/delete`、`/api/v1/user/export` 或旧版 `/api/v0/user/update`。
- **读响应与写模型的字段差异**：当 `GET /api/v1/members/101` 返回的 JSON 对象包含 `{"id": 101, "display_name": "Lin", "email": "lin@campus.edu", "membership_tier": "standard", "borrow_quota": 5}`，而前端页面表单只向 `PATCH` 接口提交了 `display_name` 与 `email` 时，响应中多出来的 `membership_tier` 与 `borrow_quota` 就属于服务端内部数据模型的真实属性名。如果后端没有严格隔离输入模型，这些属性就会成为**隐藏可写参数**。

---

## 四、批量赋值（Mass Assignment）与服务端参数污染（SSPP）原理及防御

在 RESTful API 缺陷谱系中，**批量赋值（Mass Assignment）**与**服务端参数污染（Server-Side Parameter Pollution, SSPP）**是最具代表性的两类架构层编码缺陷，前者发生在对象反序列化与模型绑定环节，后者发生在网关构造内部 API 请求的序列化环节。

### 4.1 批量赋值（Mass Assignment）机理与 DTO 隔离

在 ORM 与 Web 框架中，“自动绑定（Auto-Binding）”机制允许开发者一行代码就把 HTTP 请求体映射成内存实体对象（例如 Python 中的 `setattr` 循环、Java Spring 的未加限制的实体入参、Node.js 中的 `Object.assign(user, req.body)`）。当输入模型与数据库持久层实体未分离时，客户端请求体中附带的只读属性会直接覆盖对象内部状态。

**根治原则**：在工程上严格执行 **CQRS / DTO 分离原则**——读取响应使用 `MemberResponseDTO`，更新入参使用专用的 `MemberUpdateDTO`（仅声明白名单允许修改的字段），并配置序列化框架在遇到未声明的额外字段时直接抛出校验错误（如 Pydantic 的 `extra="forbid"` 或 Jackson 的 `FAIL_ON_UNKNOWN_PROPERTIES`）。

### 4.2 服务端参数污染（SSPP）机理与结构化编码

当面向外部的公共 API 接收到参数 `raw_name`，并将其转发给仅限内网访问的后端 REST 微服务时，如果采用不安全的字符串拼接：

```text
公共接口入参: raw_name = "lin&view=full_audit#tail"
网关拼接结果: http://catalog-internal.local/v1/members?name=lin&view=full_audit#tail&view=summary
```

此时内部微服务的 URL 解析器会按 RFC 3986 语义将 `&` 识别为新的查询参数分隔符，并将 `#` 及其后的 `&view=summary` 视为片段标识符（Fragment）而丢弃，导致内部 API 实际解析到的 `view` 参数从 `summary` 被篡改为 `full_audit`。同理，如果未编码的输入被直接拼入路径段（如 `/internal/users/{raw_id}/profile`），包含 `../` 的路径遍历片段也可能改变内部路由目标。

### 4.3 实操代码：批量赋值与服务端参数污染的攻防机理对照实验

以下完整的本地 Python 3 实验程序在纯内存中模拟了上述两种缺陷的底层运行过程，并与防御性工程写法进行直观对比：

```python
"""
本地教学实验 2：DTO 字段隔离（防 Mass Assignment）与内部参数编码边界（防 SSPP）
纯内存教学模型，无任何网络请求，用于演示后端输入边界保护原理。
"""
import re
from dataclasses import asdict, dataclass
from typing import Any, Dict, Set
from urllib.parse import parse_qs, urlencode, urlsplit

# ==================== 模块 A：批量赋值（Mass Assignment）对照 ====================

@dataclass
class MemberRecord:
    """数据库持久层实体（同时包含普通资料字段与受保护的内部状态字段）"""
    member_id: int
    display_name: str
    email: str
    membership_tier: str = "standard"  # 内部会员等级，绝不应由资料更新接口修改
    borrow_quota: int = 5              # 内部借阅配额，仅允许管理员或计费系统变更


def update_member_autobind(record: MemberRecord, incoming: Dict[str, Any]) -> MemberRecord:
    """
    [反例：无约束自动属性绑定]
    直接遍历客户端传入的 JSON 键名并写入实体对象，缺少字段白名单隔离。
    """
    for key, val in incoming.items():
        if hasattr(record, key):
            setattr(record, key, val)
    return record


# 显式定义更新接口专属的 DTO 允许修改字段白名单
WRITABLE_PROFILE_FIELDS: Set[str] = {"display_name", "email"}


def update_member_with_dto(record: MemberRecord, incoming: Dict[str, Any]) -> MemberRecord:
    """
    [正例：严格 DTO 白名单 + 未知字段拒绝 + 类型校验]
    只允许显式声明的字段更新，遇到未授权字段时立即拒绝并告警。
    """
    unknown_keys = set(incoming.keys()) - WRITABLE_PROFILE_FIELDS
    if unknown_keys:
        raise ValueError(f"请求包含禁止修改的字段: {sorted(unknown_keys)}")

    if "display_name" in incoming:
        if not isinstance(incoming["display_name"], str):
            raise TypeError("display_name 必须为字符串类型")
        record.display_name = incoming["display_name"].strip()
    if "email" in incoming:
        if not isinstance(incoming["email"], str):
            raise TypeError("email 必须为字符串类型")
        record.email = incoming["email"].strip()
    return record


# ==================== 模块 B：服务端参数污染（SSPP）对照 ====================

# 严格的用户名业务字符集白名单（仅允许字母、数字、下划线、点与短横线）
MEMBER_NAME_REGEX = re.compile(r"^[a-zA-Z0-9_.-]{3,32}$")


def build_internal_query_concat(raw_name: str) -> str:
    """
    [反例：直接字符串拼接内部微服务 URL]
    未对 '&'、'='、'#' 等 URL 保留分隔符进行转义编码，破坏查询参数边界。
    """
    return f"http://catalog-internal.local/v1/members?name={raw_name}&view=summary"


def build_internal_query_safe(raw_name: str) -> str:
    """
    [正例：输入格式白名单校验 + 标准库结构化 urlencode]
    先在边界层拦截非法字符，再由标准库统一编码所有参数键值。
    """
    if not MEMBER_NAME_REGEX.fullmatch(raw_name):
        raise ValueError(f"输入包含非允许字符，已拒绝: {raw_name!r}")
    encoded = urlencode({"name": raw_name, "view": "summary"})
    return f"http://catalog-internal.local/v1/members?{encoded}"


if __name__ == "__main__":
    print("=== 实验 2：自动属性绑定 vs 严格 DTO 白名单 ===")
    # 模拟客户端请求中夹带了从 GET 响应中观察到的内部只读字段
    sample_patch = {
        "email": "lin_new@campus.edu",
        "membership_tier": "faculty",
        "borrow_quota": 50,
    }

    rec_unprotected = MemberRecord(101, "Lin", "lin@campus.edu")
    update_member_autobind(rec_unprotected, sample_patch)
    print(f"[自动绑定反例] 对象最终状态: {asdict(rec_unprotected)}")

    rec_protected = MemberRecord(101, "Lin", "lin@campus.edu")
    try:
        update_member_with_dto(rec_protected, sample_patch)
    except ValueError as err:
        print(f"[严格 DTO 正例] 策略校验拦截 -> {err}")
    print(f"[严格 DTO 正例] 对象状态保持: {asdict(rec_protected)}")

    print("\n=== 实验 3：字符串拼接 vs 结构化 urlencode 参数边界 ===")
    special_input = "lin&view=full_audit#tail"

    concat_url = build_internal_query_concat(special_input)
    print(f"[拼接反例] 生成 URL   : {concat_url}")
    print(f"[拼接反例] 解析后参数 : {parse_qs(urlsplit(concat_url).query)}")

    try:
        build_internal_query_safe(special_input)
    except ValueError as err:
        print(f"[白名单校验] 入口拦截 : {err}")

    # 单独验证 urlencode 编码保护：即使输入含特殊字符也会被严格编码为纯数据值
    encoded_url = (
        "http://catalog-internal.local/v1/members?"
        f"{urlencode({'name': special_input, 'view': 'summary'})}"
    )
    print(f"[仅 urlencode] 生成 URL : {encoded_url}")
    print(f"[仅 urlencode] 解析参数 : {parse_qs(urlsplit(encoded_url).query)}")
```

实测运行输出：

```text
=== 实验 2：自动属性绑定 vs 严格 DTO 白名单 ===
[自动绑定反例] 对象最终状态: {'member_id': 101, 'display_name': 'Lin', 'email': 'lin_new@campus.edu', 'membership_tier': 'faculty', 'borrow_quota': 50}
[严格 DTO 正例] 策略校验拦截 -> 请求包含禁止修改的字段: ['borrow_quota', 'membership_tier']
[严格 DTO 正例] 对象状态保持: {'member_id': 101, 'display_name': 'Lin', 'email': 'lin@campus.edu', 'membership_tier': 'standard', 'borrow_quota': 5}

=== 实验 3：字符串拼接 vs 结构化 urlencode 参数边界 ===
[拼接反例] 生成 URL   : http://catalog-internal.local/v1/members?name=lin&view=full_audit#tail&view=summary
[拼接反例] 解析后参数 : {'name': ['lin'], 'view': ['full_audit']}
[白名单校验] 入口拦截 : 输入包含非允许字符，已拒绝: 'lin&view=full_audit#tail'
[仅 urlencode] 生成 URL : http://catalog-internal.local/v1/members?name=lin%26view%3Dfull_audit%23tail&view=summary
[仅 urlencode] 解析参数 : {'name': ['lin&view=full_audit#tail'], 'view': ['summary']}
```

---

## 五、浏览器 DevTools 接口观测与 OWASP API 纵深防御清单

在学习 Web 与 JavaScript 逆向分析时，除了在后端审查源码或在 Burp Suite 中观察 HTTP 报文，我们还可以直接在 **Chrome DevTools** 中挂载一个轻量级无侵入观测钩子，实时对照“前端发出哪些请求字段”与“后端返回哪些响应字段”。

### 5.1 DevTools 控制台辅助观测脚本（仅限授权本地/靶场调试）

在本地开发服务或授权靶场的 Chrome DevTools → **Sources → Snippets** 中运行以下脚本，可自动汇总页面通过 `fetch` 发起的 REST 请求方法、`Content-Type` 以及请求/响应 JSON 的顶层键名差异：

```javascript
// Chrome DevTools Snippet：REST API 请求/响应键名比对观测器（仅限本地授权调试）
(function installRestAuditHook() {
  const originalFetch = window.fetch;

  window.fetch = async function (input, init = {}) {
    const url = typeof input === "string" ? input : input.url;
    const method = (init.method || "GET").toUpperCase();
    const headers = new Headers(init.headers || {});
    const contentType = headers.get("content-type") || "(none)";

    // 提取客户端发送的 JSON 请求体顶层字段名
    let reqKeys = [];
    if (typeof init.body === "string" && contentType.includes("application/json")) {
      try {
        reqKeys = Object.keys(JSON.parse(init.body));
      } catch (_) {
        reqKeys = ["<non-object-json>"];
      }
    }

    const response = await originalFetch.apply(this, arguments);
    // 必须调用 clone() 复制响应流，避免消耗原始 body 导致业务页面报错
    const cloned = response.clone();
    const respType = cloned.headers.get("content-type") || "";

    if (respType.includes("application/json")) {
      cloned
        .json()
        .then((data) => {
          const respKeys =
            data && typeof data === "object" && !Array.isArray(data)
              ? Object.keys(data)
              : [];
          console.log("[API-Audit]", {
            method,
            url,
            status: response.status,
            contentType,
            reqKeys,
            respKeys,
          });
        })
        .catch(() => {});
    }
    return response;
  };

  console.log("[API-Audit] REST fetch 观测钩子已挂载（仅限授权本地调试）");
})();
```

当页面加载资料并提交更新时，控制台会输出类似如下的对照日志：

```text
[API-Audit] REST fetch 观测钩子已挂载（仅限授权本地调试）
[API-Audit] {method: 'GET', url: '/api/v1/members/101', status: 200, contentType: '(none)', reqKeys: [], respKeys: ['id', 'display_name', 'email', 'membership_tier', 'borrow_quota']}
[API-Audit] {method: 'PATCH', url: '/api/v1/members/101', status: 200, contentType: 'application/json', reqKeys: ['display_name', 'email'], respKeys: ['id', 'display_name', 'email', 'membership_tier', 'borrow_quota']}
```

> [!TIP]
> **逆向分析与蓝队审计的双重价值**
> 在逆向分析复杂前端应用时，这类 `fetch` / `XMLHttpRequest` 观测脚本能快速建立“UI 交互 ↔ REST 端点 ↔ JSON Schema”的映射表；而在蓝队自查中，当你看到 `GET` 的 `respKeys` 比 `PATCH` 的 `reqKeys` 多出若干内部状态字段时，应第一时间打开对应后端控制器代码，确认这些额外字段是否已通过独立 DTO 被严格屏蔽在更新逻辑之外。

### 5.2 API 生产环境纵深防御清单（对齐 OWASP API Security Top 10 2023）

依据 PortSwigger 官方防御建议与 OWASP API Security Top 10（2023）规范，生产级 RESTful API 应落实以下六项核心工程控制：

1. **管控 API 文档可见性**：如果 API 并非面向外部公众开放，应在生产环境关闭 Swagger UI / `/openapi.json` 等文档端点，或将其严格限制在内网 VPN 与独立管理鉴权之后；同时定期保持对外文档与真实路由表同步，及时下线历史遗留版本（防范 OWASP API9：不当资产清单管理）。
2. **显式配置 HTTP 方法与媒体类型白名单**：每个路由只注册业务必需的 HTTP 动词，对未支持的方法返回 `405 Method Not Allowed`；在网关与框架层严格校对 `Content-Type`，对非预期的请求格式直接返回 `415 Unsupported Media Type`。
3. **坚持 DTO 白名单与最小响应暴露**：绝不把数据库 ORM 实体直接作为接口入参或出参。更新接口使用独立 DTO 并拒绝未知字段（防范 Mass Assignment / OWASP API3）；读取接口剔除前端无需展示的内部字段。
4. **每一个端点独立执行认证与对象级鉴权**：禁止依赖“前端未提供按钮”或“URL 路径隐蔽”作为安全边界。所有资源访问必须验证当前会话身份及对目标资源 ID 的归属权限（防范 OWASP API1 对象级越权与 API5 功能级越权）。
5. **跨服务调用一律使用结构化参数构造器**：公共网关向内部 REST API 转发用户输入时，严禁字符串拼接查询串或路径段，必须经过格式白名单校验并使用 `urlencode` / 路径段转义函数（如 `urllib.parse.quote(val, safe="")`）隔离参数边界，彻底杜绝 SSPP。
6. **引入分层限流与异常监控**：按用户身份、接口成本与敏感度配置细粒度速率限制（OWASP API4），并对频繁触发 `405`、`415` 或“包含未知 DTO 字段”的异常请求记录结构化审计日志。

> [!WARNING]
> **常见开发与审计避坑指南**
> 1. **误把“前端隐藏字段”当作安全控制**：在浏览器表单里把字段设为 `disabled` 或干脆不渲染，无法阻止客户端直接向 REST 接口发送 JSON 请求；字段可写性必须由服务端 DTO 与权限逻辑强制裁决。
> 2. **忽略 `readOnly: true` 仅属于文档声明**：在 OpenAPI 规范中为字段标注 `readOnly: true` 不会自动让所有后端框架拒绝客户端传入该字段！必须确认后端反序列化代码本身真正忽略或拒绝了只读字段，而不仅仅停留在 Swagger 注解层面。
> 3. **仅在 `/api/v2` 修复却遗漏 `/api/v1`**：多版本并存是 API 安全的高发失误源。每次接口升级或修复缺陷时，务必核查网关路由表中是否仍保留旧版本路径并及时废弃。

---

## 课后动手小练习

### 练习 1：识别 RESTful 接口的模型复用隐患

某团队为其更新接口 `PATCH /api/v1/orders/{orderId}` 编写了如下 OpenAPI Schema 与控制器逻辑：

```python
# 控制器接收 JSON 字典并直接更新订单字典
def patch_order(order_record: dict, request_body: dict) -> dict:
    # 仅排除了 id 字段，其余字段全部合并
    for k, v in request_body.items():
        if k != "id":
            order_record[k] = v
    return order_record
```

已知 `order_record` 完整结构包含：`id`、`shipping_address`、`contact_phone`、`payment_status`、`unit_price`。请指出该写法存在什么设计缺陷（属于黑名单还是白名单思维？），并给出安全的重构方案。

<details><summary>点击查看参考答案与解析</summary>

1. **核心缺陷（黑名单思维引发的批量赋值 Mass Assignment）**：
   - 该函数仅排除了 `id`，却放任客户端提交 `payment_status`（支付状态）或 `unit_price`（单价），甚至允许往字典中注入原本不存在的任意新键。
   - 随着业务迭代，未来如果订单表新增 `refund_approved` 或 `internal_note` 等字段，黑名单方案会自动将这些新字段暴露给外部修改。
2. **安全重构方案（显式 DTO 白名单 + 严格类型与字段集校验）**：

```python
ALLOWED_ORDER_PATCH_FIELDS = {"shipping_address", "contact_phone"}


def patch_order_secure(order_record: dict, request_body: dict) -> dict:
    # 1. 检查是否包含任何未授权的字段，存在则立即拒绝
    forbidden = set(request_body.keys()) - ALLOWED_ORDER_PATCH_FIELDS
    if forbidden:
        raise ValueError(f"包含不允许修改的订单字段: {sorted(forbidden)}")

    # 2. 逐个校验字段类型与长度后再赋值
    for field in ALLOWED_ORDER_PATCH_FIELDS:
        if field in request_body:
            val = request_body[field]
            if not isinstance(val, str) or not (1 <= len(val.strip()) <= 200):
                raise ValueError(f"字段 {field} 格式非法")
            order_record[field] = val.strip()
    return order_record
```

</details>

---

### 练习 2：分析服务端路径参数拼接的边界问题

假设公共网关需要把用户提交的 `book_code` 转发到内部 REST 微服务：`http://inventory.internal/v1/books/{book_code}/stock`。
1. 如果网关使用 `f"http://inventory.internal/v1/books/{book_code}/stock"` 直接拼接，且未校验 `book_code` 内容，当 `book_code` 为 `../admin/export#` 时，内部微服务的 HTTP 路由解析器可能会把路径规范化为什么地址？
2. 如何从“输入校验”和“URL 路径段编码”两个层面同时加固？

<details><summary>点击查看参考答案与解析</summary>

1. **路径规范化风险（路径级服务端参数污染）**：
   - 拼接后的原始字符串为 `http://inventory.internal/v1/books/../admin/export#/stock`。
   - HTTP 客户端或内部路由规范化引擎处理 `..` 上级目录跳转后，路径将变为 `/v1/admin/export`，而 `#/stock` 会作为 URL Fragment 被截断忽略，从而意外命中了原本并非对外开放的内部路由。
2. **双重加固方案**：
   - **第一层（业务格式白名单）**：在网关入口使用严格正则表达式校验 `book_code`（例如 `^[A-Z0-9-]{4,20}$`），任何包含 `/`、`.`、`#`、`?`、`%` 的输入在入口即直接拒绝。
   - **第二层（路径段专用转义）**：调用 `urllib.parse.quote(book_code, safe="")`（注意必须显式设置 `safe=""`，因为 `quote` 默认不转义斜杠 `/`），确保即使存在特殊符号也只会被编码为单个路径段内的字面值。

```python
import re
from urllib.parse import quote

BOOK_CODE_RE = re.compile(r"^[A-Z0-9-]{4,20}$")


def build_stock_url(book_code: str) -> str:
    if not BOOK_CODE_RE.fullmatch(book_code):
        raise ValueError("非法的图书编码格式")
    safe_segment = quote(book_code, safe="")
    return f"http://inventory.internal/v1/books/{safe_segment}/stock"
```

</details>

---

### 练习 3：完善多内容类型（`Content-Type`）接口的网关防御逻辑

结合第三节的内容，如果一个面向前端 SPA 的接口 `POST /api/v1/profile/preferences` 仅需要接收 JSON 数据，但开发团队发现底层 Web 框架默认同时启用了表单解析器与 XML 解析器。请你设计一段简明的服务端中间件逻辑，确保严格拒绝非 JSON 请求，并说明为何解析 `Content-Type` 时需要处理分号后的字符集参数（如 `application/json; charset=utf-8`）。

<details><summary>点击查看参考答案与解析</summary>

1. **为何要处理分号后的参数**：
   - 浏览器和 HTTP 客户端经常发送带有字符集说明的头值，如 `Content-Type: application/json; charset=utf-8`。如果直接做全字符串相等判断 `ct == "application/json"`，会误杀正常客户端；而如果使用宽松的子串判断 `"json" in ct`，又可能放行不规范的伪造值。
   - 正确做法是按 `;` 拆分后提取主媒体类型（Media Type），去除首尾空格并转为小写，再与精确白名单集合比对。
2. **参考中间件校验函数**：

```python
from typing import Optional, Tuple


def validate_json_content_type(content_type_header: Optional[str]) -> Tuple[bool, int, str]:
    """严格校验请求是否声明了精确的 application/json 媒体类型"""
    if not content_type_header:
        return False, 415, "缺少 Content-Type 请求头，仅支持 application/json"

    # 提取分号前的主媒体类型并统一转为小写
    media_type = content_type_header.split(";", 1)[0].strip().lower()
    if media_type != "application/json":
        return False, 415, f"不支持的媒体类型: {media_type}，仅允许 application/json"

    return True, 200, "媒体类型校验通过"
```

配合在框架配置中**全局卸载不需要的 XML / 表单解析中间件**，即可同时消除多解析器不一致带来的边界隐患。

</details>

<!-- NEXT_STEP_NAV_START -->
---

> ⬅️ 上一课：[Web 安全测试核心必备技能](./01-essential-skills.md) ｜ 📖 [本课目录](./README.md) ｜ ➡️ 下一课：[GraphQL 协议原理、Schema 治理与服务端安全防护](./12-graphql.md)
