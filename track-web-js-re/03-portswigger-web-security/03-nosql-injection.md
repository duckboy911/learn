# NoSQL 注入原理解析与安全防御（NoSQL injection）

> 📍 **当前位置**：[首页](../../README.md) › [🧭 通关向导](../../LEARNING-PATH.md) › [补充支线](../README.md) › [W.5 PortSwigger Web 安全实验室（32 专题）](./README.md) › 第 12 / 32 课

> | 项目 | 内容 |
> | :--- | :--- |
> | **所属阶段** | [补充支线：Web / JavaScript 逆向方向](../README.md) |
> | **所属课程** | [W.3 PortSwigger Web Security Academy（全 32 个官网专题）](./README.md)（第 3 / 32 课） |
> | **原课程直达** | [NoSQL injection — PortSwigger Web Security Academy](https://portswigger.net/web-security/nosql-injection) |
> | **时长 / 章节范围** | PortSwigger 官网专题（完整涵盖 NoSQL 数据库特性、语法注入与操作符注入两大分类、MongoDB 查询解析机理、条件逻辑差分与时间侧信道原理、强类型 Schema 防御及工程审计清单） |
> | **前置知识** | 完成 [02 SQL injection](./02-sql-injection.md)，熟悉 JSON 数据结构、JavaScript 对象语法以及 HTTP 请求抓包基础 |
> | **资料溯源与严谨度标注** | 基于 PortSwigger Web Security Academy 官网 NoSQL injection 专题正文与官方大纲编写，采用大学 Web 安全与蓝队防御教学视角；文内演示代码均基于本地 Node.js 纯内存模拟环境实测复现解析逻辑与加固效果，严禁对未授权目标执行任何测试 |

---

## 本节学习目标

学完本课，你将能够：

1. 打破“不用 SQL 就没有注入漏洞”的常见误区，准确区分关系型数据库与 NoSQL（尤其是文档型数据库 MongoDB）在数据存储、查询语言与约束模型上的核心差异。
2. 清晰辨别 PortSwigger 划分的两类 NoSQL 注入——**语法注入（Syntax Injection）**与**操作符注入（Operator Injection）**——并从词法解析与对象类型混淆（Type Confusion）两个底层视角阐明其根因。
3. 理解 MongoDB 在表达式求值上下文（如 `$where`）及 BSON 查询操作符（如 `$ne`、`$gt`、`$regex`）中的行为特征，看懂条件逻辑差分、字段结构暴露与时间延迟侧信道的成因。
4. 能够在本地运行无害的 Node.js 内存模拟实验，直观对比**原始请求体透传查询**与**强类型校验 + 键名净化**在面对异常嵌套对象时的截然不同表现。
5. 掌握生产级 NoSQL 注入纵深防御方案：运行时 Schema 校验（Zod / Joi）、关闭数据库服务端 JavaScript 执行引擎、禁用危险查询解析扩展、显式字段构造与最小权限配置。

---

## 核心英文术语对照表

| 英文术语 | 中文含义 | 本课核心理解 |
| :--- | :--- | :--- |
| **NoSQL Database** | 非关系型数据库 | 不采用传统二维关系表与统一 SQL 标准的数据库统称，常见形态包括文档型（MongoDB）、键值型（Redis）、列族型与图数据库 |
| **NoSQL Injection** | NoSQL 注入漏洞 | 未经充分校验的用户输入干扰应用程序发往 NoSQL 数据库的查询语义，引发逻辑篡改、越权读取、拒绝服务甚至服务端代码执行的安全缺陷 |
| **Syntax Injection** | 语法注入 | 用户输入破坏 NoSQL 文本/表达式查询的原有语法边界（如 MongoDB 的 JavaScript 表达式求值环境），使数据被解析为额外逻辑代码 |
| **Operator Injection** | 操作符注入 | 用户通过 JSON 或扩展查询参数传入数据库保留的查询操作符对象（如 `$ne`、`$regex`），改写原本“等值匹配”的查询语义 |
| **Query Operator** | 查询操作符 | 文档型数据库中用于表达比较、逻辑、正则匹配等高级语义的特殊键名，在 MongoDB 中统一以美元符号 `$` 开头 |
| **BSON** | 二进制 JSON | MongoDB 底层用于存储文档与传输查询条件的数据格式，支持字符串、整数、嵌套对象、正则表达式与日期等丰富类型 |
| **Type Confusion** | 类型混淆 | 后端预期收到纯字符串（`string`），但因 JSON 解析或表单解析器支持嵌套结构而实际收到了对象（`object`），进而被数据库按操作符求值 |
| **`$where` Clause** | `$where` 表达式子句 | MongoDB 中允许使用 JavaScript 函数或表达式逐文档筛选数据的特性；若混入不可信输入，极易演变为语法注入或时间侧信道风险 |
| **Conditional Differential** | 条件逻辑差分 | 通过对比“恒真条件”与“恒假条件”引发的响应内容、条目数量或状态差异，在无显式报错时判断后端是否解析了注入逻辑的观测方法 |
| **Timing Side-Channel** | 时间侧信道 | 当接口对任意输入都返回完全一致的响应体与状态码时，依赖服务端执行耗时变化间接推断条件真假的侧信道现象 |
| **Schema Validation** | 模式（结构）校验 | 在数据进入业务逻辑与数据库查询前，依据预定义规则严格检查每个字段的类型、格式、长度与允许键名的防御机制 |
| **ODM (Object Document Mapper)** | 对象文档映射器 | 如 Node.js 生态中的 Mongoose，用于将应用层模型映射为文档数据库集合；合理开启严格类型转换可降低部分类型混淆风险，但不能替代边界校验 |

---

## 一、为什么不用 SQL 也会有“注入”？NoSQL 架构与两大分类

很多刚接触现代前后端分离开发（例如 MERN / MEAN 技术栈）的工程师会陷入一个误区：既然项目用 MongoDB 取代了 MySQL，代码里压根没有拼凑 `SELECT * FROM ...` 的 SQL 语句，是不是就天然免疫数据库注入了？

答案是否定的。正如 PortSwigger 官网开篇指出的那样：**NoSQL 注入的本质与 SQL 注入同源——都是“不可信数据”意外闯入了“查询指令/控制结构”的解释层。** 只不过由于 NoSQL 数据库没有统一的 SQL 国际标准，不同产品拥有各自的查询协议与数据结构，导致注入的具体表现形式更加多样。

### 1.1 常见 NoSQL 数据模型与风险面简览

| NoSQL 类型 | 代表产品 | 查询交互方式 | 典型安全关注点 |
| :--- | :--- | :--- | :--- |
| **文档型（Document）** | MongoDB、CouchDB | JSON / BSON 对象查询、表达式子句 | 操作符对象注入（`$` 键名）、`$where` 表达式语法注入、正则 ReDoS |
| **键值型（Key-Value）** | Redis、Memcached | 文本协议命令流（如 RESP） | 换行符（CRLF）协议注入、未授权访问与配置篡改 |
| **宽列型（Wide-Column）** | Cassandra | 类 SQL 查询语言（CQL） | 与传统 SQL 相似的字符串拼接式 CQL 语法注入 |
| **图数据库（Graph）** | Neo4j | Cypher / Gremlin 查询语言 | 动态拼接图查询语句引发的节点/关系越权遍历 |

在 Web 开发领域，**MongoDB** 是应用最广泛的文档型数据库，因此 PortSwigger 专题以 MongoDB 为核心剖析对象，并将 NoSQL 注入明确划分为两大类别：

1. **NoSQL 语法注入（NoSQL Syntax Injection）**：当应用把用户输入拼接进动态查询表达式（例如 MongoDB 中基于 JavaScript 引擎求值的 `$where` 字符串或模板化查询语句）时，未转义的引号或特殊语法字符会打破字符串边界，从而篡改原本的查询条件。
2. **NoSQL 操作符注入（NoSQL Operator Injection）**：这是文档型数据库最具代表性的特有隐患。即便后端完全没有做任何字符串拼接，只要把前端提交的 JSON 字段或经解析后的查询对象原封不动地交给驱动函数，攻击者就能通过传入带有 `$` 前缀的嵌套对象，把“精确等值比较”悄悄改写为“不等于”、“大于”或“正则匹配”等查询操作符。

### 1.2 数据流向全景：脆弱路径 vs 安全路径

下面的流程图展示了在典型的 Node.js + Express + MongoDB 架构中，同一个 HTTP 请求如何因缺乏类型边界检查而触发操作符注入，以及引入 Schema 校验后的安全闭环：

```mermaid
flowchart TD
    Req["客户端提交 HTTP 请求（JSON 请求体或扩展 URL 参数）"] --> Parser["Web 框架解析器（express.json / qs）反序列化为内存对象"]
    Parser --> BadPath["脆弱路径：直接将 req.body 字段透传给数据库查询"]
    Parser --> GoodPath["安全路径：进入运行时 Schema 校验器（如 Zod / Joi）"]

    BadPath --> TypeCheckFail["未校验字段类型，嵌套对象直接进入 BSON 查询文档"]
    TypeCheckFail --> MongoOp["MongoDB 驱动识别 $ 前缀键，按查询操作符执行逻辑"]
    MongoOp --> Impact["原有等值过滤被改写（触发认证绕过或异常数据返回）"]

    GoodPath --> StrictRule["强制校验字段必须为非空纯字符串，且拒绝 $ 与 . 特殊键名"]
    StrictRule --> Reject["若检测到对象或非法格式，立即返回 HTTP 400 并记录告警"]
    StrictRule --> SafeBind["仅将验证后的原始标量字符串构造为显式查询条件"]
    SafeBind --> SafeResult["MongoDB 按严格等值语义执行（彻底免疫操作符注入）"]
```

---

## 二、NoSQL 语法注入（Syntax Injection）的底层机理

### 2.1 动态表达式上下文如何被打破

在 PortSwigger 官网的经典商品分类场景中，当用户浏览“碳酸饮料（Fizzy drinks）”分类时，浏览器发出如下请求：

```http
GET /product/lookup?category=fizzy HTTP/1.1
Host: example-shop.local
Accept: application/json
```

如果后端在查询 MongoDB 的 `product` 集合时，没有采用标准字段对象查询，而是为了贪图灵活使用了字符串拼接构造 `$where` 表达式：

```javascript
// 危险写法示意：将用户输入直接拼入 $where 表达式字符串
const expr = "this.category == '" + req.query.category + "' && this.released == true";
db.products.find({ $where: expr });
```

此时，MongoDB 会把这段字符串送入内置的表达式求值引擎逐条计算文档是否匹配。下面的 ASCII 词法边界图直观展示了“正常输入”与“特殊符号破坏语法”的区别：

```text
[正常输入] category = "fizzy"
构造出的表达式:  this.category == 'fizzy' && this.released == true
语法树切分:      [属性比较: category == 'fizzy']  [逻辑与 &&]  [属性比较: released == true]
                                 └─ 纯字符串字面量 ─┘

[异常输入] category 中包含未转义的单引号 ' 与语法控制符
构造出的表达式:  this.category == 'fizzy' <新增逻辑分支> ' && this.released == true
语法树切分:      [引号被提前闭合] -> [原本的数据字符逃逸为表达式指令] -> [后半段发布状态过滤被干扰或绕过]
```

由此可见，**语法注入的根源和 SQL 注入完全一致**：服务端将动态变量拼入一段稍后要被解释器（Interpreter）执行的文本代码中。

### 2.2 授权审计中的四类行为观测信号

在合法授权的安全测试或 PortSwigger 官方靶场中，安全研究人员会通过递进式的黑盒/灰盒信号来确认某个接口是否存在 NoSQL 语法注入，而不是盲目猜测：

1. **异常语法特征探测（Determining Processed Characters）**：提交包含引号（`'`、`"`）、反斜杠（`\`）、花括号（`{}`）、美元符（`$`）或空字节的探测字符集合，并观察响应状态码（如是否由 `200` 变为 `500`）或错误信息是否变化。随后再逐个缩减字符范围，准确识别究竟是哪几个元字符被后端引擎解析而未做转义。
2. **条件逻辑差分确认（Confirming Conditional Behavior）**：为了避免误报，审计人员不会仅凭一次报错下结论，而是构造语义相反的一对逻辑条件（等价于“恒真条件”与“恒假条件”）进行对照测试。如果“恒真”返回正常业务数据而“恒假”返回空列表或不同提示，即可证明后端确实在求值用户可控的条件表达式。
3. **过滤条件覆盖风险（Overriding Existing Conditions）**：很多业务查询除了前端可见参数（如 `category`）之外，还会附加服务端隐藏约束（如 `released == true` 或 `tenantId == currentTenant`）。若表达式语法被破坏并插入逻辑短路结构（如逻辑或 `||` 或注释截断），隐藏的业务约束就会失效，导致未上架数据或跨权限记录被一并返回。
4. **盲态下的时间延迟观测（Timing-based Observation）**：即使应用程序完全屏蔽了错误堆栈且响应内容恒定，如果后端启用了服务端 JavaScript 求值环境，耗时计算或条件休眠逻辑仍可能引发可测量的响应时间差（TTFB 延迟），形成时间侧信道。同时，由于文档型数据库具有“无固定模式（Schema-less）”的特性，在存在语法注入的极端场景下，甚至可能通过遍历文档对象键名（如 JavaScript `Object.keys(this)`）推断出后端隐藏字段名称（例如内部校验令牌字段）。

> [!TIP]
> **逆向与抓包视角衔接（Chrome DevTools / Burp Suite）**：在分析单页应用（SPA）或移动端 API 时，很多看似普通的 `GET /api/products?category=fizzy` 或 `POST /api/search` 接口，后端可能悄悄把过滤条件交给了 MongoDB 的 `$where` 或动态聚合管道（Aggregation Pipeline）。审查前端打包后的 JS 源码时，可以重点搜索请求构造逻辑与参数名；而在抓包观察响应时，若响应 JSON 中意外出现 MongoDB 特征字段名（如 `_id` 为 24 位十六进制 ObjectId 字符串、`__v` 为 Mongoose 默认版本键），即可高度确定后端使用了 MongoDB，从而在代码审计与防御加固时有的放矢地检查对应风险面。

---

## 三、NoSQL 操作符注入（Operator Injection）与弱类型对象解析

相比依赖 `$where` 字符串拼接的语法注入，**操作符注入（Operator Injection）在真实 Node.js、Python、PHP 现代 Web 项目中更为隐蔽且高发**——因为哪怕开发者一行字符串拼接都没写，依然可能踩坑！

### 3.1 常见 MongoDB 查询操作符及其在查询中的语义

MongoDB 使用 JSON/BSON 风格的文档对象来描述查询条件，任何以 `$` 开头的键名都会被数据库引擎解释为**查询操作符（Query Operator）**而非普通数据字段：

| MongoDB 操作符 | 正常开发用途 | 遭类型混淆注入时的安全后果 |
| :--- | :--- | :--- |
| **`$ne`** | 匹配“不等于指定值”的文档（Not Equal） | 将 `password: "secret"` 变成 `password: {"$ne": ""}`，令任意非空密码字段全部匹配成功 |
| **`$gt` / `$lt`** | 数值或字典序范围比较（Greater / Less Than） | 将字符串比较变为 `{"$gt": ""}`，匹配几乎所有非空字符串记录 |
| **`$regex`** | 正则表达式模式匹配 | 将精确匹配转为前缀/字符集探测，或传入恶意回溯正则导致服务端 CPU 飙升（ReDoS） |
| **`$in` / `$nin`** | 判断字段值是否在给定数组集合内 | 批量枚举多组目标账号或绕过单值黑名单过滤 |
| **`$exists`** | 检测文档中是否存在某个字段 | 配合布尔响应差异探测用户文档是否包含敏感隐藏字段（如 `resetToken`、`mfaSecret`） |
| **`$where`** | 在文档对象上执行自定义表达式求值 | 若允许对象顶层注入 `$where` 键，可直接把“操作符注入”升级为更危险的“语法/表达式注入” |

### 3.2 操作符注入的两大隐蔽入口：JSON 请求体与 `qs` 扩展表单解析

很多人以为只有 `Content-Type: application/json` 接口才会把输入解析为嵌套对象，其实 **URL 查询字符串与表单提交同样可能暗藏玄机**。

1. **入口一：JSON 反序列化（`express.json()` / `json.loads()`）**
   假设登录接口代码如下：
   ```javascript
   // 反面示例：假设 req.body.username 和 req.body.password 一定是字符串
   app.post("/api/login", async (req, res) => {
     const user = await db.collection("users").findOne({
       username: req.body.username,
       password: req.body.password
     });
     if (user) {
       return res.json({ ok: true, user: user.username });
     }
     return res.status(401).json({ ok: false });
   });
   ```
   前端页面上的 `<input type="text">` 确实只会发送普通字符串，但 HTTP 协议本身并不受浏览器表单 UI 约束。一旦客户端直接构造 JSON 请求体将字段值改为嵌套对象 `{"$ne": "invalid"}`，`express.json()` 会如实反序列化出一个 JavaScript Object，MongoDB 驱动随后就会将其解释为“查找密码不等于 `invalid` 的记录”。

2. **入口二：支持嵌套语法的表单 / URL 解析器（如 Express 默认的 `qs` 库）**
   在 Node.js Express 中，如果配置了 `app.use(express.urlencoded({ extended: true }))`，或使用默认的 URL query 解析器，以下看似纯文本的表单/URL 参数：
   ```http
   POST /api/login HTTP/1.1
   Host: example-shop.local
   Content-Type: application/x-www-form-urlencoded

   username=alice&password[$ne]=invalid
   ```
   会被解析器自动展开为完全相同的嵌套对象结构：
   ```javascript
   { username: "alice", password: { "$ne": "invalid" } }
   ```
   同样地，在 PHP 后端中，`$_POST['password']['$ne']` 也会自动解析为关联数组，如果未做 `is_string()` 检查直接传给 MongoDB PHP 驱动，同样会触发操作符注入！

### 3.3 为什么“只查固定字段”依然可能被字段名枚举？

在 PortSwigger 官网的“Extracting field names”与“Exfiltrating data using operators”章节中还揭示了一个进阶架构问题：如果应用把整个 `req.body` 对象（而不仅仅是提取出的单个属性）直接透传给 `findOne(req.body)`，或者允许在顶层注入未知键名，攻击者甚至可以借助 `$exists`、`$regex` 搭配接口返回的不同业务提示（例如“账号密码错误”与“账号已锁定”），逐步推断出文档中本不该暴露的隐藏字段及其内容。因此，**永远不要把未经白名单筛选的整个请求对象直接交给数据库查询方法**。

> [!WARNING]
> **两大高危工程与实操坑点（避坑指南）**：
> 1. **误以为 TypeScript 接口定义能防操作符注入**：写下 `interface LoginBody { username: string; password: string }` 仅仅在**编译期**做静态类型检查，编译成 JavaScript 部署到 Node.js 后所有类型标注都会被彻底擦除！运行时收到的 `req.body.password` 依然可以是任意嵌套对象。防线必须是**运行时校验（Runtime Validation）**。
> 2. **在授权测试中切忌对写操作随意提交宽泛条件**：与 SQL 注入类似，如果某个 `updateMany` 或 `deleteMany` 接口存在操作符注入，提交 `$ne` 等宽泛匹配条件可能会意外修改或清空整个集合的测试数据，在任何实验与审计中都必须严格控制作用域并遵守授权边界。

---

## 四、本地可复现教学实验：Node.js 内存模拟对比与强类型修复

为了让你在不依赖外部服务器、无需安装数据库服务的前提下，亲手验证“类型混淆如何触发操作符注入”以及“强类型校验如何将其彻底拦截”，下面我们编写一个完全运行在本地内存中的 Node.js 教学脚本 `nosql_defense_lab.js`。

该脚本使用纯 JavaScript 模拟了文档集合与 MongoDB 对 `$ne` / `$regex` 操作符的求值逻辑，清晰对比了脆弱写法与安全加固写法的执行结果：

```javascript
// nosql_defense_lab.js
// 纯本地内存教学模拟器：演示文档型数据库操作符解析机理与强类型防御效果

// 1. 模拟内存中的用户集合（仅教学占位数据，严禁用于真实系统）
const usersCollection = [
  { id: 1, username: "alice", role: "member", token: "demo_token_alice_01" },
  { id: 2, username: "bob", role: "member", token: "demo_token_bob_02" },
  { id: 3, username: "site_admin", role: "admin", token: "demo_token_admin_99" }
];

// 2. 简化版文档匹配引擎：模拟 MongoDB 对基础字段和 $ne / $regex 操作符的求值规则
function matchCondition(docValue, condition) {
  // 若条件是嵌套对象且包含 $ 操作符，数据库会按操作符逻辑求值
  if (condition !== null && typeof condition === "object" && !Array.isArray(condition)) {
    for (const [op, opVal] of Object.entries(condition)) {
      if (op === "$ne" && !(docValue !== opVal)) return false;
      if (op === "$regex" && !new RegExp(opVal).test(String(docValue))) return false;
    }
    return true;
  }
  // 普通标量值：执行严格相等匹配
  return docValue === condition;
}

function findOne(collection, queryObj) {
  return collection.find((doc) =>
    Object.entries(queryObj).every(([field, cond]) => matchCondition(doc[field], cond))
  ) || null;
}

// 3. 存在类型混淆隐患的查询封装：直接将未校验的 JSON 字段透传给查询引擎
function lookupUserVulnerable(reqBody) {
  const query = {
    username: reqBody.username,
    token: reqBody.token
  };
  return findOne(usersCollection, query);
}

// 4. 安全加固版查询封装：强类型校验 + 禁止特殊前缀键 + 显式字符串化
function isSafePlainString(val, maxLen = 64) {
  return (
    typeof val === "string" &&
    val.length > 0 &&
    val.length <= maxLen &&
    !val.startsWith("$")
  );
}

function lookupUserSafe(reqBody) {
  if (!reqBody || typeof reqBody !== "object") {
    throw new TypeError("请求体必须为 JSON 对象");
  }
  const { username, token } = reqBody;
  // 防御核心：在进入数据库驱动前强制要求原始字符串类型，杜绝对象结构混入
  if (!isSafePlainString(username) || !isSafePlainString(token)) {
    throw new TypeError("非法参数类型：username 与 token 必须为非空纯字符串");
  }
  const query = {
    username: String(username),
    token: String(token)
  };
  return findOne(usersCollection, query);
}

// 5. 运行对比实验
const normalInput = { username: "alice", token: "demo_token_alice_01" };
const malformedObjectInput = { username: "site_admin", token: { $ne: "invalid_placeholder" } };

console.log("=== 实验 A：正常字符串请求 ===");
console.log("脆弱函数返回:", lookupUserVulnerable(normalInput)?.username ?? null);
console.log("安全函数返回:", lookupUserSafe(normalInput)?.username ?? null);

console.log("\n=== 实验 B：前端/报文提交嵌套操作符对象（类型混淆） ===");
console.log("输入 JSON:", JSON.stringify(malformedObjectInput));
console.log("脆弱函数返回:", lookupUserVulnerable(malformedObjectInput)?.username ?? null);

try {
  console.log("安全函数返回:", lookupUserSafe(malformedObjectInput));
} catch (err) {
  console.log("安全函数拦截异常:", err.message);
}
```

在终端执行 `node nosql_defense_lab.js`，实测输出如下：

```text
=== 实验 A：正常字符串请求 ===
脆弱函数返回: alice
安全函数返回: alice

=== 实验 B：前端/报文提交嵌套操作符对象（类型混淆） ===
输入 JSON: {"username":"site_admin","token":{"$ne":"invalid_placeholder"}}
脆弱函数返回: site_admin
安全函数拦截异常: 非法参数类型：username 与 token 必须为非空纯字符串
```

**实验现象深度剖析**：
- 在**实验 A** 中，传入预期的字符串凭据时，两个函数行为完全一致，均正确匹配到 `alice`。
- 在**实验 B** 中，尽管测试输入压根不知道 `site_admin` 的真实令牌，但由于脆弱函数没有核验 `reqBody.token` 的运行时类型，导致 `{ $ne: "invalid_placeholder" }` 作为嵌套对象进入了文档匹配引擎，最终被判定为真并错误返回了 `site_admin` 记录。
- 而在安全函数中，入口处的 `typeof val === "string"` 强类型校验直接将对象类型的异常字段拒之门外，从根源上阻断了数据到查询操作符的越界转化。

---

## 五、工程级 NoSQL 注入纵深防御与审计清单

结合 PortSwigger 官方防御建议（Preventing NoSQL injection）与企业级开发规范，根治 NoSQL 注入需要从**应用校验层、查询构造层、数据库配置层与安全审计层**构建四重防线：

### 5.1 第一重防线：运行时强类型 Schema 校验（首选方案）

在 API 网关或路由入口处引入运行时校验库（Node.js 推荐 **Zod** / **Joi**，Python 推荐 **Pydantic**），严格声明每个入参的原始类型、字符集白名单与长度上限，并显式丢弃未声明的多余字段（防 Mass Assignment 与顶层操作符注入）。

以 Node.js + Zod 为例：

```javascript
import { z } from "zod";

// 严格定义登录请求结构：仅允许符合字符白名单的纯字符串，并拒绝任何额外未知键
const LoginSchema = z
  .object({
    username: z.string().min(3).max(32).regex(/^[a-zA-Z0-9_.-]+$/),
    password: z.string().min(8).max(128)
  })
  .strict(); // 禁止请求体携带 schema 之外的未知字段（如 $where）

app.post("/api/login", async (req, res) => {
  const parsed = LoginSchema.safeParse(req.body);
  if (!parsed.success) {
    return res.status(400).json({ error: "请求参数格式非法" });
  }
  // 此处 parsed.data.username 与 password 在运行时 100% 保证为原生 string
  const user = await usersCollection.findOne({ username: parsed.data.username });
  // 密码应始终使用 bcrypt / Argon2 慢哈希在应用层比对，绝不将明文密码放进数据库查询条件！
  if (!user || !(await verifyPasswordHash(parsed.data.password, user.passwordHash))) {
    return res.status(401).json({ error: "用户名或密码错误" });
  }
  return res.json({ ok: true });
});
```

> 请注意上方代码中的一个重要安全架构实践：**认证流程中永远不要把 `password` 直接作为数据库查询条件**。正确做法是先凭强类型校验后的 `username` 查出用户记录（含加盐哈希值），再在应用层使用恒定时间比对函数验证密码哈希。这样即使存在其他查询隐患，密码比对逻辑也不会被数据库操作符绕过。

### 5.2 第二重防线：禁用危险解析特性与键名净化

- **关闭不必要的嵌套表单解析**：若业务不需要在 `application/x-www-form-urlencoded` 中传递嵌套数组/对象，将 Express 配置改为 `express.urlencoded({ extended: false })`，防止 `password[$ne]=1` 被自动转为嵌套对象。
- **递归过滤特殊键名**：对确实需要接收动态 JSON 结构的接口，可引入键名净化中间件（如校验/拒绝所有包含 `$` 前缀或 `.` 路径分隔符的键名），且必须递归处理深层嵌套对象与数组元素。
- **开启 ODM 严格防注入配置**：若使用 Mongoose，应确保 `sanitizeFilter` 选项按需启用，并避免使用 `Model.where(userString)` 或直接将 `req.query` 传入 `Model.find(req.query)`。

### 5.3 第三重防线：关闭数据库服务端 JavaScript 引擎与最小权限

绝大多数现代业务根本不需要在 MongoDB 服务端执行 `$where`、`mapReduce` 或 `group` 等 JavaScript 脚本功能。在 `mongod.conf` 中显式关闭服务端 JS 执行能力，可以从数据库引擎层**一举彻底消灭整类 MongoDB 语法注入与 JS 时间侧信道**：

```yaml
# /etc/mongod.conf 安全加固配置片段
security:
  authorization: enabled      # 强制开启身份认证与基于角色的访问控制 (RBAC)
  javascriptEnabled: false    # 彻底禁用服务端 JS 执行（阻断 $where 表达式注入）
```

同时，为 Web 应用分配的数据库账号应遵循**最小权限原则（Principle of Least Privilege）**：仅授予业务必需集合的读写权限，禁止授予跨库访问或管理员角色，且对查询接口设置合理的超时时间（`maxTimeMS`），防止恶意正则或复杂查询引发拒绝服务（DoS）。

### 5.4 第四重防线：代码审计与 Burp Suite 自动化排查

> [!TIP]
> **白盒代码审计与自动化扫描要点**：
> - **白盒审计关键词**：在 Node.js / Python / Java 仓库中全局排查 `.find(req.body)`、`.findOne(req.query)`、`$where`、`$regex`、`express.urlencoded({ extended: true })` 等高危代码模式，确认每一个数据汇聚点（Sink）之前均经过了强类型转换或 Schema 校验。
> - **授权黑盒辅助检测**：在合法授权的测试项目中，可结合 Burp Suite Scanner 针对 JSON 请求体、URL 参数及表单参数开展系统化的异常类型与条件差分筛查，并对疑似高风险接口通过 Burp Repeater 手工复核服务端是否正确返回 `400 Bad Request` 拦截响应。

---

## 课后动手小练习

### 练习 1：代码审计——找出 Express 商品筛选接口中的三处安全隐患

仔细阅读下方 Node.js + Express 代码片段，指出其中隐藏的 **3 处**与 NoSQL 注入相关的安全隐患，并给出修复后的安全代码：

```javascript
app.use(express.urlencoded({ extended: true }));
app.use(express.json());

app.post("/api/products/search", async (req, res) => {
  const { category, keyword } = req.body;
  const query = {
    $where: `this.category == '${category}' && this.published == true`,
    title: { $regex: keyword }
  };
  const items = await db.collection("products").find(query).toArray();
  res.json(items);
});
```

<details>
<summary>点击查看参考答案与解析</summary>

**三处安全隐患定位**：
1. **`$where` 字符串拼接导致 NoSQL 语法注入**：`category` 未经任何校验或转义直接拼入 `$where` 表达式，单引号与逻辑符可破坏语法边界并绕过 `this.published == true` 的未上架商品过滤条件。
2. **`keyword` 缺乏类型校验与正则转义**：一是未校验 `keyword` 为字符串，存在类型混淆风险；二是将用户输入直接放进 `$regex`，攻击者不仅能构造任意模式匹配，还可能提交灾难性回溯正则触发服务端 CPU 耗尽（ReDoS）。
3. **全局启用了 `extended: true` 且未对输入对象做 Schema 约束**：表单解析器会自动把类似 `category[$ne]=x` 的请求展开为嵌套对象，扩大了操作符注入攻击面。

**安全修复示例**：
```javascript
import { z } from "zod";

const SearchSchema = z.object({
  category: z.enum(["books", "electronics", "drinks"]), // 固定分类白名单
  keyword: z.string().max(50).optional().default("")
}).strict();

function escapeRegex(str) {
  return str.replace(/[.*+?^${}()|[\]\\]/g, "\\$&");
}

app.use(express.urlencoded({ extended: false }));
app.use(express.json());

app.post("/api/products/search", async (req, res) => {
  const parsed = SearchSchema.safeParse(req.body);
  if (!parsed.success) {
    return res.status(400).json({ error: "非法查询参数" });
  }
  const { category, keyword } = parsed.data;
  const query = {
    category,         // 彻底移除 $where，改用标准字段对象等值匹配
    published: true
  };
  if (keyword) {
    // 严格转义正则元字符并限制查询超时
    query.title = { $regex: escapeRegex(keyword), $options: "i" };
  }
  const items = await db
    .collection("products")
    .find(query)
    .maxTimeMS(2000)
    .toArray();
  res.json(items);
});
```

</details>

### 练习 2：本地扩展实验——为 `nosql_defense_lab.js` 补全递归键名净化器

在第四节的本地脚本 `nosql_defense_lab.js` 基础上，假设某个高级筛选接口确实需要接收嵌套 JSON 配置对象（如 `{ filter: { price: 100 } }`）。请编写一个递归净化函数 `assertNoDangerousKeys(obj)`：只要对象及其任意层级的嵌套子对象或数组中包含以 `$` 开头或包含 `.` 的键名，立即抛出安全异常，并写测试用例验证嵌套两层 `{ filter: { price: { "$gt": 0 } } }` 会被精准拦截。

<details>
<summary>点击查看参考答案与解析</summary>

完整本地可运行参考实现（Node.js）：

```javascript
function assertNoDangerousKeys(value, path = "root") {
  if (value === null || typeof value !== "object") {
    return; // 原始标量类型安全通过
  }
  if (Array.isArray(value)) {
    value.forEach((item, idx) => assertNoDangerousKeys(item, `${path}[${idx}]`));
    return;
  }
  for (const [key, nestedVal] of Object.entries(value)) {
    if (key.startsWith("$") || key.includes(".")) {
      throw new Error(`检测到禁止的查询操作符或路径键名: ${path}.${key}`);
    }
    assertNoDangerousKeys(nestedVal, `${path}.${key}`);
  }
}

// 测试用例验证
const safePayload = { filter: { category: "drinks", price: 100 } };
const badNestedPayload = { filter: { price: { $gt: 0 } } };

assertNoDangerousKeys(safePayload);
console.log("合法嵌套对象校验通过");

try {
  assertNoDangerousKeys(badNestedPayload);
} catch (err) {
  console.log("危险嵌套对象已拦截:", err.message);
  // 输出: 危险嵌套对象已拦截: 检测到禁止的查询操作符或路径键名: root.filter.price.$gt
}
```

**核心启示**：仅检查第一层 `Object.keys(req.body)` 远远不够，操作符往往藏在第二层或数组元素内部；更根本的做法是结合 Zod/Joi 为接口建立精确的字段白名单 Schema。

</details>

### 练习 3：概念辨析——为什么“把密码哈希后再查库”依然不如“先按用户名查库再应用层比对”安全？

某团队在修复登录接口的操作符注入时提出：“我们只要把收到的 `password` 先做 SHA-256 哈希再传给 `findOne({ username, passwordHash })`，就能彻底解决登录绕过问题。” 请结合本课知识指出这一方案留下的两大安全漏洞。

<details>
<summary>点击查看参考答案与解析</summary>

这一修改方案存在两处明显缺陷：

1. **未修复 `username` 字段自身的操作符注入与类型混淆**：即便 `password` 经过哈希被转成了字符串，如果 `username` 未做强类型校验，攻击者仍可能把 `username` 构造成操作符对象（例如通过 `$ne` 或 `$regex` 匹配其他用户，若密码字段也被弱校验或测试账号密码已知则引发越权），并且某些哈希库在收到非字符串对象时会直接抛出未捕获异常导致服务报错（DoS）。
2. **违背现代密码存储与认证最佳实践**：SHA-256 属于快速无盐哈希，面对离线彩虹表与 GPU 暴力破解极其脆弱；安全架构应当始终遵循两步走——第一步通过**强类型校验后的纯字符串 `username`** 查出目标用户记录，第二步在**应用层**使用加盐慢哈希算法（如 Argon2id 或 bcrypt）验证明文密码与存储哈希是否一致，从架构上让密码比对完全脱离数据库查询引擎。

</details>

<!-- NEXT_STEP_NAV_START -->
---

> ⬅️ 上一课：[SQL 注入深度解析与防御实战](./02-sql-injection.md) ｜ 📖 [本课目录](./README.md) ｜ ➡️ 下一课：[操作系统命令注入原理解析与安全防御](./04-os-command-injection.md)
