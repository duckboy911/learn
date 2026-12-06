# SQL 注入深度解析与防御实战（SQL injection）

> 📍 **当前位置**：[首页](../../README.md) › [🧭 通关向导](../../LEARNING-PATH.md) › [补充支线](../README.md) › [W.5 PortSwigger Web 安全实验室（32 专题）](./README.md) › 第 11 / 32 课

> | 项目 | 内容 |
> | :--- | :--- |
> | **所属阶段** | [补充支线：Web / JavaScript 逆向方向](../README.md) |
> | **所属课程** | [W.3 PortSwigger Web Security Academy（全 32 个官网专题）](./README.md)（第 2 / 32 课） |
> | **原课程直达** | [SQL injection — PortSwigger Web Security Academy](https://portswigger.net/web-security/sql-injection) |
> | **时长 / 章节范围** | PortSwigger 官网专题（完整涵盖 SQLi 定义与危害、系统化检测矩阵、多元 SQL 子句落点、隐藏数据/逻辑颠覆/`UNION` 跨表原理、盲注、二阶注入、数据库元数据、多上下文编码、根治防御与 Burp 排查流程） |
> | **前置知识** | 完成 [01 Essential skills](./01-essential-skills.md)，熟悉关系型数据库基本 SQL 语法（`SELECT` / `WHERE` / `UNION` / `INSERT` / `UPDATE`）及 HTTP 抓包基础 |
> | **资料溯源与严谨度标注** | 基于 PortSwigger Web Security Academy 官网 SQL injection 专题正文与大纲编写；文内所有 SQL 拼接机理对比、参数化修复与白名单排序实验均在本地 Python `sqlite3` 内存数据库实测复现，严禁对未授权目标执行任何测试 |

---

## 本节学习目标

学完本课，你将能够：

1. 从**代码与数据边界混淆（Code-Data Confusion）**的编译/解析底层视角，彻底阐明 SQL 注入（SQLi）的产生根因与 CIA 风险影响。
2. 掌握 SQL 注入在查询语句中的**全部高发落点**（不仅限于 `SELECT ... WHERE`，还包括 `UPDATE`、`INSERT`、`ORDER BY` 及表名/列名标识符位置），并理解为何不同落点需要不同的防御手段。
3. 掌握五类系统化检测信号（语法异常、等价求值、布尔逻辑差分、时间延迟与带外 OAST）及四大核心场景（隐藏数据暴露、认证逻辑颠覆、`UNION` 跨表查询、盲注与二阶注入）的运行机理。
4. 能够在本地构建无害的 Python + SQLite 内存教学靶场，直观对比**字符串拼接 SQL** 与**预编译参数化查询（Parameterized Queries）**在执行结果与语法树上的本质区别。
5. 掌握工程级 SQL 注入根治体系：多语言参数化查询、不可参数化标识符（如 `ORDER BY`）白名单映射、ORM 逃生舱排雷与最小权限纵深防御。

---

## 核心英文术语对照表

| 英文术语 | 中文含义 | 本课核心理解 |
| :--- | :--- | :--- |
| **SQL Injection (SQLi)** | SQL 注入漏洞 | 未受信任的输入被错误拼接为 SQL 指令的一部分，干扰应用原本向数据库发出的查询语义 |
| **Parameterized Query** | 参数化查询 | 先固定 SQL 语句结构模板（使用 `?` 或 `$1` 占位符），再将用户输入单独作为纯数据值绑定的安全查询机制 |
| **Prepared Statement** | 预编译语句 | 数据库提前完成 SQL 词法/语法解析并生成执行计划的机制，从根源上阻断数据逃逸为代码 |
| **SQL Parser / AST** | SQL 解析器与语法树 | 数据库将 SQL 文本拆分为 Token 并构建抽象语法树（AST）的核心组件；SQLi 本质是恶意篡改了这棵语法树 |
| **Inline Comment** | SQL 行内注释 | 如 `-- `、`#` 或 `/* */`，在注入机理中常导致原查询语句后半段过滤条件（如权限/发布状态校验）被截断忽略 |
| **UNION Attack** | 联合查询数据泄露 | 当原始查询结果直接回显到页面时，通过 `UNION SELECT` 拼接额外查询以跨表读取数据的机理（需满足列数与类型兼容） |
| **Blind SQL Injection** | SQL 盲注 | 应用响应不直接返回查询数据或详细报错，但仍可通过布尔差分、条件错误、时间延迟或带外通道间接推断信息的形态 |
| **Boolean-based Blind SQLi** | 布尔盲注 | 借助页面细微内容差异（如是否显示某提示语）构成 1-bit 真/假侧信道的盲注类型 |
| **Time-based Blind SQLi** | 时间盲注 | 当状态码与页面内容完全恒定时，通过数据库延时函数引发响应耗时（TTFB）变化来判断条件真假的盲注类型 |
| **OAST (Out-of-Band)** | 带外应用安全测试 | 当查询异步执行且不阻塞主响应时，通过诱发数据库发起外部 DNS/HTTP 解析（如 Burp Collaborator）观测执行信号的检测技术 |
| **Second-order SQLi** | 二阶（存储型）SQL 注入 | 输入在首次入库时经参数化安全保存，但在后续另一业务环节被读回后直接字符串拼接进新 SQL 所触发的延迟注入 |
| **`INFORMATION_SCHEMA`** | 标准信息模式视图 | SQL 标准定义的元数据视图集合，存储数据库中的所有表名（`TABLES`）与列名（`COLUMNS`）结构信息 |
| **Allowlist Mapping** | 白名单映射 | 针对表名、列名、`ORDER BY` 排序方向等无法用 `?` 参数化的 SQL 标识符，在后端通过硬编码字典严格映射的防御模式 |

---

## 一、SQL 注入的本质：代码与数据边界的坍塌

PortSwigger 官网对 SQL 注入的定义非常精炼：**SQL 注入（SQLi）是一种允许攻击者干扰应用程序发往数据库查询的 Web 安全漏洞。** 一旦查询语义被篡改，攻击者可能读取本无权访问的敏感信息（用户密码哈希、支付数据、个人隐私 PII）、篡改或删除关键业务记录造成持久化破坏，在数据库高权限配置下甚至可能危及底层服务器、植入持久后门或触发拒绝服务（DoS）。

从计算机科学底层来看，SQLi 并不是“某个特殊符号很危险”，而是**字符串拼接破坏了“指令（Code）”与“数据（Data）”的边界**：

```mermaid
flowchart TD
    U["用户输入字符串（包含引号或 SQL 关键字）"] --> A["危险路径：字符串拼接构造 SQL"]
    U --> B["安全路径：预编译参数化查询"]
    A --> A1["用户输入与 SQL 模板在词法分析前混为一体"]
    A1 --> A2["SQL 解析器重新划分 Token，生成被篡改的 AST 语法树"]
    A2 --> A3["原查询条件被改写或截断（触发 SQL 注入）"]
    B --> B1["数据库先将含占位符的 SQL 模板编译为固定 AST"]
    B1 --> B2["用户输入仅作为纯字符串/数值叶子节点绑定填入"]
    B2 --> B3["无论输入含何种特殊符号，语法树结构绝对不变（免疫 SQLi）"]
```

用一张对齐的 ASCII Token 切分图，能一眼看清为何单引号 `'` 和注释符 `--` 会改变整条 SQL 的命运：

```text
[正常输入] category = "Gifts"
SQL 文本: SELECT * FROM products WHERE category = 'Gifts' AND released = 1
Token 划分: [关键字 SELECT..WHERE] [列 category] [=] [字面量 'Gifts'] [AND] [列 released = 1]
                                                   └──── 数据边界完整 ────┘

[异常输入] category = "Gifts'--"
SQL 文本: SELECT * FROM products WHERE category = 'Gifts'--' AND released = 1
Token 划分: [关键字 SELECT..WHERE] [列 category] [=] [字面量 'Gifts'] [注释: --' AND released = 1]
                                                   └─ 引号提前闭合 ─┘ └── 后续过滤条件被整段注释丢弃 ──┘
```

正因如此，**任何“只过滤单引号”或“黑名单拦截关键字”的修补方式都是在表象打补丁**；只有把数据与指令彻底分轨传输（参数化查询），才能从语法树层面永久根治。

---

## 二、SQL 注入的落点分布与系统化检测矩阵

### 2.1 SQLi 绝不仅仅出现在 `SELECT ... WHERE`

很多初学者以为 SQL 注入只发生在查询商品列表的 `WHERE` 子句中。PortSwigger 特别提醒安全审计人员，SQL 注入可以出现在**任意 SQL 语句的任意位置**：

| SQL 语句类型 | 常见漏洞落点 | 典型业务场景 | 防御实现注意点 |
| :--- | :--- | :--- | :--- |
| **`SELECT`** | `WHERE` 过滤条件值 | 搜索框、分类筛选、用户登录、Cookie 追踪 | 使用标准参数化占位符（`?` / `%s` / `$1`） |
| **`SELECT`** | `ORDER BY` 排序列、表名、列名 | 列表排序（`?sort=price`）、多租户动态分表 | **无法使用 `?` 占位符！必须采用硬编码白名单映射** |
| **`INSERT`** | `VALUES (...)` 插入字段 | 用户注册、发表评论、日志入库 | 使用参数化插入；同时警惕二阶注入 |
| **`UPDATE`** | `SET` 更新值或 `WHERE` 条件 | 修改个人资料、更新收货地址、改密 | 使用参数化更新，且 `WHERE` 必须绑定服务端当前会话 `user_id` |
| **`DELETE`** | `WHERE` 删除条件 | 删除草稿、取消收藏 | 参数化 + 归属权校验，防止批量误删 |

> [!WARNING]
> **高危实操警示（对应官网 Warning）**：在授权测试或靶场练习中，千万不要盲目把 `OR 1=1` 类永真探针随意填入 `UPDATE` 或 `DELETE` 对应的功能接口（例如修改资料、删除条目）！因为一旦该接口存在 `WHERE` 子句注入，一条 `OR 1=1` 就会让数据库把**整张表的所有用户数据全部覆盖或永久删除**，造成严重的不可逆数据事故。

### 2.2 系统化检测的五类核心信号（How to detect SQLi）

在授权安全评估中，针对每一个可控输入点（URL 参数、POST 表单、JSON/XML 字段、Cookie、HTTP Header），可以按以下五类递进信号系统化识别潜在 SQLi（或借助 Burp Scanner 辅助全量筛查）：

| 检测方法 | 典型探测思路（教学原理） | 期望观测的响应特征 | 背后证明的根因 |
| :--- | :--- | :--- | :--- |
| **1. 语法破坏探针** | 提交单个引号 `'` 或反斜杠 `\` | 返回 HTTP `500`、数据库报错信息或页面异常中断 | 输入未被正确转义/绑定，破坏了 SQL 词法引号配对 |
| **2. 等价求值探针** | 数值位对比 `1` 与 `2-1`；字符串位对比 `'ab'` 与 `'a'\|\|'b'`（视数据库拼接符） | 等价表达式返回与基准相同结果，不等价表达式返回不同结果 | 证明输入内容正被后端 SQL 引擎当作**表达式求值**而非纯文本 |
| **3. 布尔逻辑差分** | 对比恒真条件（如 `AND 1=1`）与恒假条件（如 `AND 1=2`） | 页面条数、长度或特定提示语出现稳定且可复现的差异 | 即使屏蔽了报错信息，依然存在可观测的逻辑控制面 |
| **4. 时间延迟探针** | 引入对应数据库的条件延时函数（如 PostgreSQL `pg_sleep`、MySQL `SLEEP`） | 响应首字节耗时（TTFB）出现与参数匹配的确定性延长 | 应用吞掉了所有错误且页面内容恒定，但 SQL 语句确实执行了 |
| **5. 带外交互（OAST）** | 诱发数据库执行外部 DNS/HTTP 解析请求并监听协作服务器 | 在 Burp Collaborator 等监测端收到来自目标内网的 DNS 查询日志 | 适用于完全异步的后台查询（如日志归档、离线队列任务） |

> [!TIP]
> **抓包与 JS 逆向视角衔接**：在 Chrome DevTools 的 `Network` 面板或 Burp HTTP History 中审查接口时，不要把视线局限在 URL 的 `?id=1` 上。许多现代前后端分离应用把查询筛选条件藏在 POST JSON 体（如 `{"sortBy": "created_at", "filter": "active"}`）、统计追踪 Cookie（如 `TrackingId=...`）或前端 JS 动态附加的自定义 Header 中。前端哪怕做了下拉框限制或正则校验，只要攻击者通过 Burp Repeater 或 `fetch()` 直接修改 HTTP 报文，前端校验就会瞬间失效——**安全防线永远只能建在服务端**。

---

## 三、核心 SQLi 场景与本地 SQLite 可复现原理实验

为了在不触碰任何外部系统的前提下彻底看懂 PortSwigger 官网列出的四大基础场景——**隐藏数据泄露（Retrieving hidden data）**、**认证逻辑颠覆（Subverting application logic）**、**跨表 `UNION` 查询（Retrieving data from other database tables）** 以及 **参数化查询如何一招终结所有场景**——我们编写一个完全运行在本地内存中的 Python `sqlite3` 教学对比实验 `sqli_principle_lab.py`。

### 3.1 `UNION` 跨表查询生效的两条硬性规则

在运行实验前，先明确数据库执行 `UNION` 操作符时的两条不可违背的语法约束：
1. **列数必须严格一致**：`SELECT A, B FROM t1 UNION SELECT X, Y FROM t2` 中，前后两个 `SELECT` 返回的列数必须完全相同，否则数据库会直接报列数不匹配错误。在审计分析中，常通过 `ORDER BY N`（观察哪个序号开始报错）或 `UNION SELECT NULL, NULL, ...` 确定原查询列数。
2. **对应列的数据类型必须兼容**：每一列位置上的数据类型需要能隐式兼容（例如文本列对应文本列）；由于 `NULL` 可以转换为几乎所有数据类型，因此探测列数时习惯先用 `NULL` 占位，再逐列替换为字符串字面量验证哪几列支持文本回显。

### 3.2 完整本地实测代码与输出对照

将以下代码保存为 `sqli_principle_lab.py` 并运行：

```python
import sqlite3

def init_demo_db() -> sqlite3.Connection:
    """在内存中创建无害教学数据库，包含商品表与演示用户表"""
    conn = sqlite3.connect(":memory:")
    cur = conn.cursor()
    cur.execute("""
        CREATE TABLE products (
            id INTEGER PRIMARY KEY,
            name TEXT NOT NULL,
            category TEXT NOT NULL,
            released INTEGER NOT NULL
        )
    """)
    cur.execute("""
        CREATE TABLE users (
            id INTEGER PRIMARY KEY,
            username TEXT NOT NULL,
            role TEXT NOT NULL,
            password_hash TEXT NOT NULL
        )
    """)
    cur.executemany(
        "INSERT INTO products (name, category, released) VALUES (?, ?, ?)",
        [
            ("Coffee Mug", "Gifts", 1),
            ("Desk Lamp", "Gifts", 1),
            ("Internal Roadmap Prototype", "Gifts", 0),  # 未发布隐藏商品
            ("Mechanical Keyboard", "Tech", 1),
        ],
    )
    cur.executemany(
        "INSERT INTO users (username, role, password_hash) VALUES (?, ?, ?)",
        [
            ("administrator", "admin", "demo_hash_admin_9f86d08"),
            ("alice", "member", "demo_hash_alice_5e88489"),
        ],
    )
    conn.commit()
    return conn

def vulnerable_search(conn: sqlite3.Connection, category: str) -> list[tuple]:
    """[反面教材] 直接拼接用户输入构造 SQL"""
    sql = f"SELECT name, category FROM products WHERE category = '{category}' AND released = 1"
    print(f"  [脆弱 SQL] {sql}")
    return conn.execute(sql).fetchall()

def safe_search(conn: sqlite3.Connection, category: str) -> list[tuple]:
    """[安全实现] 使用参数化占位符 '?'，严格分离代码与数据"""
    sql = "SELECT name, category FROM products WHERE category = ? AND released = 1"
    print(f"  [安全 SQL] {sql}  | 绑定参数: {(category,)}")
    return conn.execute(sql, (category,)).fetchall()

def vulnerable_login(conn: sqlite3.Connection, username: str, password_hash: str):
    """[反面教材] 字符串拼接校验身份"""
    sql = (
        f"SELECT username, role FROM users "
        f"WHERE username = '{username}' AND password_hash = '{password_hash}'"
    )
    print(f"  [脆弱登录 SQL] {sql}")
    return conn.execute(sql).fetchone()

def safe_login(conn: sqlite3.Connection, username: str, password_hash: str):
    """[安全实现] 参数化校验身份"""
    sql = "SELECT username, role FROM users WHERE username = ? AND password_hash = ?"
    print(f"  [安全登录 SQL] {sql}  | 绑定参数: {(username, password_hash)}")
    return conn.execute(sql, (username, password_hash)).fetchone()

if __name__ == "__main__":
    db = init_demo_db()

    print("=== 实验 1：正常查询 ===")
    print("  脆弱接口结果:", vulnerable_search(db, "Gifts"))
    print("  安全接口结果:", safe_search(db, "Gifts"))

    print("\n=== 实验 2：引号闭合 + 注释符（隐藏数据泄露机理） ===")
    probe_hidden = "Gifts'--"
    print("  脆弱接口结果:", vulnerable_search(db, probe_hidden))
    print("  安全接口结果:", safe_search(db, probe_hidden))

    print("\n=== 实验 3：认证逻辑绕过机理 ===")
    probe_auth = "administrator'--"
    print("  脆弱登录结果:", vulnerable_login(db, probe_auth, "wrong_password"))
    print("  安全登录结果:", safe_login(db, probe_auth, "wrong_password"))

    print("\n=== 实验 4：UNION 同列数跨表查询机理 ===")
    probe_union = "' UNION SELECT username, role FROM users--"
    print("  脆弱接口结果:", vulnerable_search(db, probe_union))
    print("  安全接口结果:", safe_search(db, probe_union))
```

在终端运行 `python3 sqli_principle_lab.py`，得到如下实测结果：

```text
=== 实验 1：正常查询 ===
  [脆弱 SQL] SELECT name, category FROM products WHERE category = 'Gifts' AND released = 1
  脆弱接口结果: [('Coffee Mug', 'Gifts'), ('Desk Lamp', 'Gifts')]
  [安全 SQL] SELECT name, category FROM products WHERE category = ? AND released = 1  | 绑定参数: ('Gifts',)
  安全接口结果: [('Coffee Mug', 'Gifts'), ('Desk Lamp', 'Gifts')]

=== 实验 2：引号闭合 + 注释符（隐藏数据泄露机理） ===
  [脆弱 SQL] SELECT name, category FROM products WHERE category = 'Gifts'--' AND released = 1
  脆弱接口结果: [('Coffee Mug', 'Gifts'), ('Desk Lamp', 'Gifts'), ('Internal Roadmap Prototype', 'Gifts')]
  [安全 SQL] SELECT name, category FROM products WHERE category = ? AND released = 1  | 绑定参数: ("Gifts'--",)
  安全接口结果: []

=== 实验 3：认证逻辑绕过机理 ===
  [脆弱登录 SQL] SELECT username, role FROM users WHERE username = 'administrator'--' AND password_hash = 'wrong_password'
  脆弱登录结果: ('administrator', 'admin')
  [安全登录 SQL] SELECT username, role FROM users WHERE username = ? AND password_hash = ?  | 绑定参数: ("administrator'--", 'wrong_password')
  安全登录结果: None

=== 实验 4：UNION 同列数跨表查询机理 ===
  [脆弱 SQL] SELECT name, category FROM products WHERE category = '' UNION SELECT username, role FROM users--' AND released = 1
  脆弱接口结果: [('administrator', 'admin'), ('alice', 'member')]
  [安全 SQL] SELECT name, category FROM products WHERE category = ? AND released = 1  | 绑定参数: ("' UNION SELECT username, role FROM users--",)
  安全接口结果: []
```

四组对照实验把全部底层逻辑呈现得一目了然：
- **实验 2**：脆弱拼接导致 `AND released = 1` 被注释截断，未发布的内部商品 `Internal Roadmap Prototype` 直接暴露；而安全接口只是忠实地在数据库中寻找一个分类名恰好叫 `Gifts'--` 的商品，自然返回空列表 `[]`。
- **实验 3**：脆弱登录把 `AND password_hash = '...'` 注释掉，即便传入错误密码依然返回了 `administrator` 记录；安全接口严格把 `"administrator'--"` 当作纯用户名字符串比对，返回 `None`。
- **实验 4**：原查询返回 `name, category` 共 2 列文本，满足列数与类型兼容条件，脆弱接口被 `UNION SELECT username, role FROM users` 跨表带出了用户表数据；安全接口同样纹丝不动。

---

## 四、进阶形态：盲注、二阶注入、多上下文与数据库方言

在真实的生产系统审计中，把查询结果和报错堆栈直接打印在页面上的经典显错 SQLi 越来越少见，取而代之的是更隐蔽的进阶形态。

### 4.1 盲注（Blind SQL injection）的四大子类型

当应用执行了被注入的 SQL 查询，但**既不把查询结果显示在页面上，也不返回常规回显结果集**时，就进入盲注范畴。盲注本质上是通过侧信道（Side-Channel）逐比特或逐字符推断布尔条件的真假：

| 盲注子类型 | 页面外在表现 | 侧信道观测机制 | 蓝队日志与监控告警特征 |
| :--- | :--- | :--- | :--- |
| **布尔盲注（Boolean-based）** | 不回显数据，但条件真/假时页面存在固定差异（如 `Welcome back!` 出现或消失） | 对比页面文本、状态或响应长度的二元变化 | 短时间内同一 IP 对同一 Cookie/参数发送大量仅子串偏移递增的相似请求 |
| **条件报错盲注（Error-based）** | 正常响应恒为 `200`，但数据库抛异常时返回 `500` | 利用 `CASE WHEN (条件) THEN 1/0 ELSE 1 END` 主动制造除零或类型转换错误，把布尔结果映射为 `500 vs 200` | 应用日志突现大量数据库除零/类型转换异常告警与 `500` 响应尖峰 |
| **时间盲注（Time-based）** | 异常被 `try/catch` 彻底吞掉，页面无论真假都恒定返回完全相同的 `200` | 在条件分支中调用数据库延时函数，通过 HTTP 响应时间（如 `> 5s` vs `< 50ms`）区分真假 | 数据库慢查询日志（Slow Query Log）中出现 `SLEEP` / `pg_sleep` / `WAITFOR DELAY` 等关键字 |
| **带外盲注（OAST / Out-of-Band）** | 查询在后台异步线程或离线分析管道执行，主 HTTP 请求立刻返回 | 借助数据库网络/XML 解析扩展功能触发外部 DNS 解析，将信号带出内网 | 数据库服务器尝试向外网陌生域名发起异常 DNS 查询（应通过出口防火墙严禁数据库访问公网） |

### 4.2 二阶 SQL 注入（Second-order SQL injection）

二阶（存储型）SQL 注入是代码审计中极具迷惑性的一类漏洞：**用户在提交输入时，后端明明做了参数化入库，为什么依然中招？** 看懂下面这张时序图就彻底明白了：

```mermaid
sequenceDiagram
    participant User as "用户请求"
    participant RegAPI as "阶段一：注册/资料保存接口（安全）"
    participant DB as "数据库持久化存储"
    participant JobAPI as "阶段二：改密/报表/审计查询接口（脆弱）"

    User->>RegAPI: "提交包含特殊单引号的字符串（如 O'Reilly'--）"
    RegAPI->>DB: "使用参数化 INSERT 安全存入（未触发异常）"
    DB-->>RegAPI: "存储成功，原始字符原样落盘"
    User->>JobAPI: "触发后续关联功能（如修改密码或生成个人报表）"
    JobAPI->>DB: "第一步：按 user_id 查出已存用户名"
    DB-->>JobAPI: "返回存储在库中的原始字符串"
    JobAPI->>DB: "第二步：误信库内数据安全，直接字符串拼接进第二条 SQL"
    DB-->>JobAPI: "第二条 SQL 语法树被篡改（触发二阶 SQL 注入！）"
```

> [!TIP]
> **白盒代码审计视角**：永远牢记零信任数据流原则——**来自你自己数据库的字段，绝不等于“已消毒的安全 SQL 片段”**！无论数据来自 HTTP 请求、数据库回读、Redis 缓存、消息队列还是第三方 Webhook，只要它进入任何一条 SQL 语句，都必须重新走参数化绑定。

### 4.3 多上下文编码与主流数据库方言差异速查

1. **多上下文中的 SQLi（`SQL injection in different contexts`）**：正如我们在第 1 课 [01 Essential skills](./01-essential-skills.md) 中演示的，输入往往经过 JSON（`\u0027`）、XML（`&#x27;`）或 Base64 封装传输。解析器自动解码后若仍采用字符串拼接构造 SQL，哪怕外围 WAF 拦截了明文单引号，后端同样会产生 SQL 注入。
2. **主流数据库方言差异（`Examining the database`）**：不同关系型数据库在注释符、字符串拼接、版本查询与元数据表上存在显著差异，了解这些差异既是合规审计识别后端数据库指纹的基础，也能帮助蓝队精准编写数据库审计与告警规则：

| 数据库类型 | 行注释语法 | 字符串拼接语法 | 版本查询方式 | 元数据表/视图 |
| :--- | :--- | :--- | :--- | :--- |
| **MySQL / MariaDB** | `-- `（注意末尾空格）或 `#` | `CONCAT('a','b')` | `SELECT @@version` | `information_schema.tables` / `.columns` |
| **PostgreSQL** | `--` | `'a' \|\| 'b'` | `SELECT version()` | `information_schema.tables` / `.columns` |
| **Microsoft SQL Server** | `--` | `'a' + 'b'` | `SELECT @@version` | `information_schema.tables` / `.columns` |
| **Oracle** | `--` | `'a' \|\| 'b'` | `SELECT banner FROM v$version` | `all_tables` / `all_tab_columns`（查询常需 `FROM dual`） |
| **SQLite** | `--` | `'a' \|\| 'b'` | `SELECT sqlite_version()` | `sqlite_master` |

---

## 五、工程级 SQL 注入根治体系（How to prevent SQL injection）

### 5.1 核心防线：主流语言参数化查询（Prepared Statements）对照

几乎所有与数据值相关的 SQL 注入，都可以通过**强制使用参数化查询**一次性根除：

**1. Java（JDBC `PreparedStatement`）**

```java
// 安全做法：使用 ? 占位符预编译模板，禁止字符串 '+' 拼接
String sql = "SELECT id, name FROM products WHERE category = ? AND released = 1";
try (PreparedStatement pstmt = connection.prepareStatement(sql)) {
    pstmt.setString(1, userCategory); // 驱动层确保参数仅作数据值绑定
    try (ResultSet rs = pstmt.executeQuery()) {
        // 安全遍历结果集
    }
}
```

**2. Node.js（`pg` / `mysql2` 占位符绑定）**

```javascript
// 安全做法（PostgreSQL pg 驱动使用 $1 / $2 占位符；mysql2 使用 ?）
const sql = "SELECT id, name FROM products WHERE category = $1 AND released = 1";
const { rows } = await pool.query(sql, [req.query.category]);
```

**3. Python（`sqlite3` / `psycopg` / `PyMySQL` 参数化元组）**

```python
# 安全做法：将 SQL 模板与参数元组分开传递，切勿使用 f-string 或 Python % 字符串格式化拼接 SQL！
# 注意不同 DB-API 2.0 驱动的占位符风格差异：

# 1) sqlite3（qmark 风格：使用 ? 占位符）
sqlite_cursor.execute(
    "SELECT id, name FROM products WHERE category = ? AND released = 1",
    (user_category,),
)

# 2) psycopg (PostgreSQL) / PyMySQL（format 风格：使用 %s 占位符，仍以元组传给 execute 绑定，切勿使用 "... %s ..." % user_category）
pg_cursor.execute(
    "SELECT id, name FROM products WHERE category = %s AND released = 1",
    (user_category,),
)
```

### 5.2 补齐唯一盲区：不可参数化位置（`ORDER BY` / 表名 / 列名）的白名单映射

数据库协议的占位符（`?` / `$1`）**只能用于数据值（Literals）**，不能用于 SQL 标识符（表名、列名）或关键字（`ASC` / `DESC`）。因此 `ORDER BY ?` 在绝大多数数据库中无法按预期动态排序，很多开发者为了图省事就在这里偷偷退回字符串拼接，留下极其隐蔽的注入点！

正确且唯一的工业级解法是**服务端硬编码白名单字典映射**。下面这段代码已在本地 Python 实测通过（`safe_order_by_demo.py`）：

```python
import sqlite3

# 严禁将用户输入直接拼接到 ORDER BY！使用严格的白名单映射表
ALLOWED_SORT_CLAUSES = {
    "name_asc": "name ASC",
    "name_desc": "name DESC",
    "id_asc": "id ASC",
    "id_desc": "id DESC",
}

def list_products_sorted(conn: sqlite3.Connection, category: str, sort_key: str) -> list[tuple]:
    """数据值使用 '?' 参数化，排序标识符使用硬编码白名单映射"""
    order_clause = ALLOWED_SORT_CLAUSES.get(sort_key)
    if order_clause is None:
        raise ValueError(f"非法的排序键: {sort_key!r}，允许值: {list(ALLOWED_SORT_CLAUSES)}")
    # order_clause 完全来自服务端硬编码白名单，绝不包含用户输入
    sql = f"SELECT id, name FROM products WHERE category = ? AND released = 1 ORDER BY {order_clause}"
    return conn.execute(sql, (category,)).fetchall()

if __name__ == "__main__":
    conn = sqlite3.connect(":memory:")
    conn.execute("CREATE TABLE products (id INTEGER, name TEXT, category TEXT, released INTEGER)")
    conn.executemany(
        "INSERT INTO products VALUES (?, ?, ?, ?)",
        [(1, "Coffee Mug", "Gifts", 1), (2, "Desk Lamp", "Gifts", 1), (3, "Backpack", "Gifts", 1)],
    )
    print("合法排序 (name_asc):", list_products_sorted(conn, "Gifts", "name_asc"))
    print("合法排序 (name_desc):", list_products_sorted(conn, "Gifts", "name_desc"))
    try:
        list_products_sorted(conn, "Gifts", "name; DROP TABLE products--")
    except ValueError as e:
        print("拦截非法排序输入:", e)
```

终端实测运行输出：

```text
合法排序 (name_asc): [(3, 'Backpack'), (1, 'Coffee Mug'), (2, 'Desk Lamp')]
合法排序 (name_desc): [(2, 'Desk Lamp'), (1, 'Coffee Mug'), (3, 'Backpack')]
拦截非法排序输入: 非法的排序键: 'name; DROP TABLE products--'，允许值: ['name_asc', 'name_desc', 'id_asc', 'id_desc']
```

### 5.3 ORM 逃生舱排雷与纵深防御清单

1. **警惕 ORM 中的“原生 SQL 逃生舱”**：使用了 ORM 框架（Hibernate、Django ORM、SQLAlchemy、MyBatis）并不自动等于免疫 SQL 注入！以下高频写法极易踩坑：
   - **MyBatis**：`#{param}` 编译为安全预编译占位符 `?`，而 `${param}` 是**直接字符串替换**（常在动态 `ORDER BY` 或模糊搜索 `LIKE '%${kw}%'` 中被误用，必须改用 `CONCAT('%', #{kw}, '%')` 和白名单映射）。
   - **SQLAlchemy / Django**：在 `text(f"...")`、`raw(f"...")` 或 `extra(where=[f"..."])` 中混入 f-string 格式化，会瞬间绕过 ORM 的默认参数绑定保护。
2. **数据库最小权限原则（Principle of Least Privilege）**：Web 应用连接数据库绝不使用 `root`、`sa` 或 `postgres` 超级管理员账号；业务账号只授予所需表的 `SELECT/INSERT/UPDATE` 权限，禁用系统命令执行扩展（如 `xp_cmdshell`）、文件读写函数与数据库节点出网权限（彻底扼杀 OAST 带外回连与提权路径）。
3. **关闭生产详细报错与接入审计工具**：生产环境统一捕获数据库异常并返回通用错误页（避免暴露表结构与 SQL 片段）；在上线前的授权测试阶段，可结合 **Burp Suite Proxy + Repeater** 与 **Burp Scanner** 对全量接口（含 Header、Cookie、JSON/XML 插入点）执行回归排查，并配合静态代码扫描（SAST）在 CI 流水线中阻断任何 SQL 字符串拼接提交。

---

## 课后动手小练习

### 练习 1：代码审计找茬——识别并修复两处隐蔽 SQLi 隐患

下面是一段混合使用了 ORM 与动态排序的后端查询伪代码，请找出其中**两处**潜在的 SQL 注入风险点，并说明各自对应的正确修复方式：

```xml
<!-- 片段 A：MyBatis Mapper XML -->
<select id="searchUsers" resultType="User">
    SELECT id, username, email
    FROM users
    WHERE username LIKE '%${keyword}%'
    ORDER BY ${sortField} ASC
</select>
```

<details>
<summary>点击查看参考答案与解析</summary>

**两处隐患定位**：
1. **`WHERE username LIKE '%${keyword}%'`**：MyBatis 中的 `${}` 执行的是直接文本替换而非参数化占位符 `?`，导致 `keyword` 参数直接拼接进 SQL，存在经典 `WHERE` 子句 SQL 注入。
2. **`ORDER BY ${sortField} ASC`**：排序字段直接由用户输入通过 `${}` 拼接进 SQL，存在 `ORDER BY` 位置 SQL 注入（且该位置不能简单改成 `#{sortField}`，因为预编译占位符无法代表列名标识符）。

**正确修复方案**：
1. `LIKE` 模糊查询改用 `#{}` 参数绑定配合 SQL `CONCAT` 函数（或由业务代码先拼好 `"%" + keyword + "%"` 再用 `LIKE #{pattern}` 绑定）：
   ```xml
   WHERE username LIKE CONCAT('%', #{keyword}, '%')
   ```
2. `sortField` 在 Java Service 层进入 Mapper 之前，通过**硬编码白名单 `Map<String, String>`** 校验并映射为固定安全列名（如仅允许 `"id"`、`"username"`、`"created_at"`），任何不在白名单内的值直接抛出参数非法异常。

</details>

### 练习 2：本地扩展实验——复现并修复“二阶 SQL 注入”

基于本课 `sqli_principle_lab.py` 的本地内存 SQLite 环境，自行补写两个函数：
- `register_user_safe(conn, username)`：使用 `?` 参数化将用户名写入 `users` 表；
- `count_profile_views_vuln(conn, user_id)`：先按 `user_id` 查出刚刚存进去的 `username`，再故意用 f-string 把该 `username` 拼接到第二条 SQL 中统计记录数；
观察为什么即使注册阶段完全参数化，第二阶段依然触发注入，然后将其改为全链路参数化。

<details>
<summary>点击查看参考答案与解析</summary>

完整可复现代码（纯本地 SQLite 内存实验）：

```python
import sqlite3

conn = sqlite3.connect(":memory:")
conn.execute("CREATE TABLE users (id INTEGER PRIMARY KEY, username TEXT)")
conn.execute("CREATE TABLE logs (username TEXT, action TEXT)")
conn.executemany("INSERT INTO logs VALUES (?, ?)", [("alice", "login"), ("admin", "export_secret")])

# 阶段一：安全参数化入库
def register_user_safe(conn, username: str) -> int:
    cur = conn.execute("INSERT INTO users (username) VALUES (?)", (username,))
    return cur.lastrowid

# 阶段二（脆弱）：误以为库中读出的数据安全，直接拼接进第二条 SQL
def count_logs_vuln(conn, user_id: int) -> int:
    (stored_name,) = conn.execute("SELECT username FROM users WHERE id = ?", (user_id,)).fetchone()
    sql = f"SELECT COUNT(*) FROM logs WHERE username = '{stored_name}'"
    print("[脆弱二阶 SQL]", sql)
    return conn.execute(sql).fetchone()[0]

# 阶段二（安全修复）：无论数据来源何处，进入 SQL 一律参数化
def count_logs_safe(conn, user_id: int) -> int:
    (stored_name,) = conn.execute("SELECT username FROM users WHERE id = ?", (user_id,)).fetchone()
    return conn.execute("SELECT COUNT(*) FROM logs WHERE username = ?", (stored_name,)).fetchone()[0]

uid = register_user_safe(conn, "' OR 1=1--")
print("脆弱函数误统计出全部日志条数:", count_logs_vuln(conn, uid))  # 输出: 2
print("修复函数准确统计结果:", count_logs_safe(conn, uid))          # 输出: 0
```

**核心启示**：安全边界必须在每一个**汇聚点（Sink，即数据库执行处）**强制执行参数化，而不是只依赖入口处一次性校验。

</details>

### 练习 3：概念辨析——“屏蔽报错 + 不回显内容”就安全了吗？

某开发者认为：“我的接口只返回 `{"status": "ok"}`，数据库查询结果不会输出到前端，而且我用 `try ... except` 吃掉了所有 SQL 报错异常，所以即便用字符串拼接写 SQL，攻击者也什么都看不到，不存在 SQL 注入风险。” 请结合本课内容逐条反驳这一观点。

<details>
<summary>点击查看参考答案与解析</summary>

这一观点是典型的**“靠隐蔽替代安全（Security by Obscurity）”误区**，存在至少四重致命缺陷：

1. **无法防御时间盲注（Time-based Blind SQLi）**：即便接口永远返回相同的 `{"status": "ok"}` 和 HTTP `200`，只要底层 SQL 仍由字符串拼接而成，恶意条件表达式依然可以触发数据库延时函数，通过测量响应耗时（TTFB）逐字符提取敏感数据。
2. **无法防御带外盲注（OAST）**：若数据库配置了外部网络解析能力且未做出口隔离，攻击者无需依赖 HTTP 响应内容，直接通过外带 DNS/HTTP 查询即可窃取数据。
3. **无法防御盲写与破坏性操作**：即使页面无任何回显，如果注入点位于 `UPDATE` / `DELETE` 或支持堆叠查询（Stacked Queries）的驱动环境中，攻击者依然可以直接篡改密码、提权或销毁业务数据。
4. **治本之道**：只有将字符串拼接全面替换为**预编译参数化查询（辅以标识符白名单映射与最小数据库权限）**，才能让输入永远停留在纯数据层，一次性终结显错注入、联合查询、`UNION`、各类盲注与二阶注入。

</details>

<!-- NEXT_STEP_NAV_START -->
---

> ⬅️ 上一课：[JavaScript 原型链查找、对象合并边界与原型污染防御](./30-prototype-pollution.md) ｜ 📖 [本课目录](./README.md) ｜ ➡️ 下一课：[NoSQL 注入原理解析与安全防御](./03-nosql-injection.md)
