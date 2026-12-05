# 第 10 课：SQL 注入底层原理、SQLite 字节码编译对比与参数化防御（BEGINNER SQL INJECTION — PicoCTF 2022 #49 'sqlilite'）

> 📍 **当前位置**：[首页](../../README.md) › [🧭 通关向导](../../LEARNING-PATH.md) › [补充支线](../README.md) › [W.4 Web 逆向与安全题解入门（PicoCTF Web）](./README.md) › 第 10 / 10 课

> | 项目 | 内容 |
> | :--- | :--- |
> | **所属阶段** | [补充支线：Web / JavaScript 逆向方向](../README.md) |
> | **所属课程** | [W.5 Web 安全与逆向题解入门 — John Hammond PicoCTF 2022 Web](./README.md)（第 10 / 10 课） |
> | **原视频 / 课程直达链接** | [BEGINNER SQL INJECTION (PicoCTF 2022 #49 'sqlilite') — YouTube](https://www.youtube.com/watch?v=3tIXN9X7-6E&list=PL1H1sBF1VAKXlstTqPdp9L-CfyGoAu80J&index=10) |
> | **时长 / 章节范围** | 10:36（SQL 注入成因与控制面/数据面混淆、SQLite 词法与逻辑优先级、VDBE 字节码 `EXPLAIN` 对比分析、响应源码二次审计、参数化查询与 AST 静态代码审计） |
> | **前置知识** | 第 1–9 课基础（HTML 源码检查、Chrome DevTools Network 抓包、HTTP POST 表单提交、基础 SQL `SELECT`/`WHERE` 语句） |
> | **资料溯源与严谨度标注** | 基于本集原视频元数据与对应核心逆向技术原理编写，原样本逐帧细节与偏移请对照原视频；本文采用 Python 3.12 内置 `sqlite3`（SQLite 3.45.1）与 `ast` 模块构建了等价可复现的本地防御教学实验（VDBE 字节码对比、运算符优先级验证、参数化加盐认证与 AST 静态审计），所有代码与输出均在本地 Linux 环境实测验证 |

## 本节学习目标

学完本课后，你将能够：

1. 从**词法分析（Lexing）与语法树（AST）编译**的底层视角，清晰解释为什么后端使用字符串拼接构造 SQL 会导致“用户输入突破数据边界、改写查询逻辑”（即 CWE-89 SQL 注入）。
2. 掌握 **SQLite 引擎的词法与逻辑特性**：单引号字符串边界、双横线 `--` 行注释与 `/* ... */` 块注释规则，以及逻辑运算符优先级（**`AND` 优先于 `OR`**）对 `WHERE` 条件求值的实际影响。
3. 学会使用 SQLite 内置的 **`EXPLAIN` 指令观察 VDBE（Virtual Database Engine）虚拟机字节码**，从指令流层面直观对比“字符串拼接”与“参数化占位（`Variable`）”在执行计划上的本质差异。
4. 养成“前后端全链路审计”习惯：在排查认证逻辑时，既要通过 DevTools `Network` 面板观察表单提交与服务端异常回显（CWE-209），也要检查返回 HTML 的原始源码与隐藏 DOM 元素。
5. 掌握生产级蓝队防御与自动化排查手段：全面落实**参数化查询（Prepared Statements）**、**加盐口令哈希与常时间比对**，并能编写简单的 **Python AST 静态审计脚本**自动扫描高危 SQL 拼接代码。

## 核心英文术语对照表

| 英文术语 | 中文含义 | 本课核心理解 |
| :--- | :--- | :--- |
| **SQL Injection (SQLi, CWE-89)** | SQL 注入漏洞 | 应用程序将不可信输入直接拼入 SQL 语句字符串，使输入中的语法元字符改变了原本预期的 SQL 语义结构 |
| **Control Plane vs. Data Plane** | 控制面与数据面 | 控制面指开发者编写的 SQL 语法骨架（关键字、表名、条件结构），数据面指用户提交的纯文本值；二者混淆即触发注入 |
| **SQLite** | 嵌入式轻量关系型数据库 | 无需独立后台进程、直接读写单个磁盘文件或内存 `:memory:` 的关系型数据库引擎，常用于教学靶场、移动端与桌面软件 |
| **String Concatenation** | 字符串拼接 | 使用 `+`、Python `f-string`、`%` 或 `.format()` 将变量直接拼进 SQL 模板的做法，是 SQL 注入的头号根源 |
| **Lexer & Parser (AST)** | 词法分析器与语法分析器 | 数据库引擎将 SQL 文本先切分为 Token 序列（关键字、字面量、注释），再构造成抽象语法树（AST）的核心前端阶段 |
| **Tautology** | 永真式 / 重言式 | 无论表内数据如何恒为 `True` 的逻辑表达式（如 `'1'='1'`），在脆弱拼接条件下会使 `WHERE` 过滤器失去筛选作用 |
| **Operator Precedence** | 运算符优先级 | SQL 规范规定 `AND` 的结合优先级高于 `OR`，理解这一点是准确分析多条件 `WHERE` 子句求值顺序的关键 |
| **SQL Comment (`--`, `/* */`)** | SQL 注释符 | 数据库词法分析器会丢弃注释符后的语句片段；不同数据库方言对注释符的语法细节存在明显差异 |
| **VDBE (Virtual Database Engine)** | SQLite 虚拟数据库引擎 | SQLite 内部基于寄存器的字节码虚拟机，每条 SQL 语句编译后都会变成一组可通过 `EXPLAIN` 查看的 VDBE 指令 |
| **Parameterized Query (Prepared Statement)** | 参数化查询 / 预编译语句 | 先把含占位符（如 `?`、`$1`）的 SQL 编译成固定语法树与字节码，再以独立通道绑定参数值，从机制上根治 SQL 注入 |
| **Verbose Error / Query Echo (CWE-209)** | 敏感调试信息回显 | 后端将原始 SQL 语句或数据库错误栈直接打印到前端网页的行为，会向外部直接泄露表名、列名与查询结构 |
| **Static Application Security Testing (SAST)** | 静态应用安全测试 | 不运行目标程序，而是直接解析源代码 AST 或控制流以自动发现高危写法（如动态拼接 SQL）的白盒审计技术 |

---

## 一、从“指令”与“数据”混写看 SQL 注入的本质

在第 9 课（`sql-direct`）中，我们是在拥有数据库客户端和账号口令的前提下，通过 `psql` 直接向数据库发送 SQL。而在现实世界里，绝大多数数据库都藏在 Web 服务器后面，普通访客只能通过网页登录框、搜索框或 HTTP API 与后端交互。

那么，为什么仅仅往网页表单里填入几个普通字符，就可能改变后端数据库的查询逻辑？本课对应的 PicoCTF 2022 第 49 题 `SQLiLite`（名称巧妙融合了 **SQLi** 与 **SQLite**）正是面向初学者的经典机理演示。

### 1.1 控制面与数据面的边界坍塌

设想一个采用传统字符串拼接编写的后端登录校验逻辑：

```python
# 反面教材（切勿用于任何生产代码）：直接把用户输入拼进 SQL 字符串
sql = f"SELECT id, username FROM users WHERE username = '{username}' AND password = '{password}'"
```

开发者的主观意图是：单引号 `'...'` 内部永远只是**数据（Data Plane）**，外层的 `SELECT ... WHERE ... AND ...` 永远是不可动摇的**指令结构（Control Plane）**。

但数据库引擎根本看不到你写 Python 代码时的“意图”——它收到的只是一整段扁平的字符串！当 `username` 中意外包含单引号 `'`、逻辑关键字 `OR` 与注释符 `--` 时，SQL 词法分析器（Lexer）在从左到右扫描字符流时，会严格按照 SQL 语法重新切分 Token 边界：

```text
原始模板预期：
  SELECT id, username FROM users WHERE username = '[  纯文本数据  ]' AND password = '[  纯文本数据  ]'

当输入含引号与注释元字符（如示例输入: ' OR '1'='1' -- ）直接拼入后：
  SELECT id, username FROM users WHERE username = '' OR '1'='1' --' AND password = 'wrong'
  |<-------------- 控制面：条件 1 (假) ------------>|  |<-条件2(恒真)->| |<---- 全部被词法器当注释丢弃 ---->|
```

整个编译流在 **字符串拼接** 与 **参数化查询** 下的核心分岔，可以用下面这张架构流程图一目了然地对比：

```mermaid
flowchart TD
    U["用户表单输入 (含单引号与注释符)"] --> A["脆弱路径: 后端字符串直接拼接"]
    U --> B["安全路径: 后端参数化占位符 ?"]

    A --> A1["生成混合文本字符串发给 SQLite"]
    A1 --> A2["Lexer 重新分词: 单引号闭合字面量且注释截断后续条件"]
    A2 --> A3["编译出被改写的 AST 与 VDBE 字节码"]
    A3 --> A4["密码校验指令消失: 逻辑筛选失效"]

    B --> B1["静态 SQL 模板先行送入 SQLite 编译"]
    B1 --> B2["生成不可变的 AST 与含 Variable 指令的字节码"]
    B2 --> B3["用户输入作为纯二进制/文本值绑定到寄存器"]
    B3 --> B4["按字面值精确比对: 无匹配行并安全拒绝"]
```

---

## 二、SQLite 词法规则、运算符优先级与响应源码审计

很多初学者在看懂了上面的引号闭合原理后，实际做本地代码审计或分析不同靶场时还是容易踩坑，主要集中在三个细节：**运算符优先级**、**不同数据库的方言差异**以及**登录后的页面源码审查**。

### 2.1 为什么经常需要关注 `AND` 与 `OR` 的优先级？

观察刚才那条拼接后的语句：如果不写注释符 `--`，仅仅在用户名里拼入 `' OR '1'='1`，最终拼成的 SQL 会长这样（假设密码框填了 `wrong`）：

```sql
SELECT id, username FROM users WHERE username = '' OR '1'='1' AND password = 'wrong'
```

在 SQL 标准与 SQLite 引擎中，**`AND` 的优先级高于 `OR`**（就像算术里乘法优先于加法）。因此上面的表达式实际等价于：

```sql
WHERE (username = '') OR (('1'='1') AND (password = 'wrong'))
```

因为右侧的 `password = 'wrong'` 为假，所以 `('1'='1') AND False` 依然为 **假**，整体条件不会成立！只有当右侧多余的 `AND password = ...` 被合理括号隔离或被 `--` 注释截断时，逻辑求值才会彻底改变。

下面用 10 行 Python 3（内置 `sqlite3`）在本地内存库里亲手验证 SQLite 的求值顺序：

```python
#!/usr/bin/env python3
"""验证 SQLite 逻辑运算符优先级：AND 优先于 OR"""
import sqlite3

conn = sqlite3.connect(":memory:")
# 测试四组布尔表达式，观察 AND / OR 结合顺序与 -- 注释的效果
cases = [
    ("0 OR 1 AND 0  （无括号：等价于 0 OR (1 AND 0)）", "SELECT 0 OR 1 AND 0"),
    ("(0 OR 1) AND 0 （显式给 OR 加括号）",            "SELECT (0 OR 1) AND 0"),
    ("1 OR 0 AND 0  （等价于 1 OR (0 AND 0)）",         "SELECT 1 OR 0 AND 0"),
    ("0 OR 1        （使用 -- 注释掉右侧 AND 条件后）",  "SELECT 0 OR 1 -- AND 0"),
]
for desc, expr in cases:
    val = conn.execute(expr).fetchone()[0]
    print(f"{desc:<44} => {val}")
conn.close()
```

本地实测输出（`0` 代表 `False`，`1` 代表 `True`）：

```text
0 OR 1 AND 0  （无括号：等价于 0 OR (1 AND 0)）       => 0
(0 OR 1) AND 0 （显式给 OR 加括号）                  => 0
1 OR 0 AND 0  （等价于 1 OR (0 AND 0)）           => 1
0 OR 1        （使用 -- 注释掉右侧 AND 条件后）          => 1
```

### 2.2 三大数据库常见词法与元数据差异速查

连接第 9 课的 PostgreSQL 与本课的 SQLite，对比三大主流关系型数据库在词法注释、参数占位符与系统目录上的区别，做跨项目代码审计时非常省心：

| 特性维度 | SQLite（本课） | PostgreSQL（第 9 课） | MySQL / MariaDB |
| :--- | :--- | :--- | :--- |
| **单行注释符** | `--`（后面**不要求**跟空格） | `--`（后面不要求跟空格） | `-- `（**必须**跟至少一个空白字符）或 `#` |
| **多行块注释** | `/* ... */` | `/* ... */`（支持嵌套） | `/* ... */` |
| **字符串引号** | 单引号 `'...'` | 单引号 `'...'`（以及 `$$...$$`） | 单引号 `'...'` 或双引号 `"..."` |
| **原生参数占位符** | `?`、`:name`、`?1` | `$1`、`$2`（psycopg 驱动层用 `%s`） | `?`（PyMySQL 驱动层用 `%s`） |
| **元数据表查询** | `sqlite_master` / `sqlite_schema` | `pg_catalog.pg_tables` / `information_schema` | `information_schema.tables` |

> [!WARNING]
> **避坑指南：严守授权边界，切勿对未授权网站进行任何注入测试**
> 本课所有原理剖析与本地实验均限于你自己本机运行的 `sqlite3` 内存库或官方授权靶场（如 PicoCTF、PortSwigger Web Security Academy）。在未经书面授权的真实站点上向输入框提交 SQL 注入测试字符属于违法且可能破坏生产数据的行为；即便在授权测试中，也绝不能在未知语义的 `DELETE`/`UPDATE` 接口上盲目尝试永真逻辑，以免造成全表数据被误删或改写。

### 2.3 别忘了前 8 课的基本功：调试回显与响应 HTML 源码审查

在类似 `SQLiLite` 的教学靶场与真实代码审计中，前端观察往往藏着两类极其关键的线索：
1. **服务端查询回显（CWE-209）**：一些调试模式未关的测试页面会把后端实际执行的 SQL 语句或异常栈直接打印在 HTML 里。一旦泄露了表名、列名或引号包裹方式，就相当于把后端白盒结构拱手相让。
2. **认证通过后的隐藏 DOM 内容**：就像第 2 课（`inspect-html`）与第 8 课（`secrets`）反复强调的，页面渲染出来的文字经常只是冰山一角——即使登录成功页面肉眼看上去只写着一句简单的欢迎语，也务必按 `Ctrl+U` 查看原始源码，或在 **Chrome DevTools -> `Network` -> 选中 `POST` 登录请求的 `Response` 标签页** 检查是否存在 `<p hidden>`、`display: none` 或 `<!-- ... -->` 隐藏节点。

> [!TIP]
> **逆向视角衔接：用 Chrome DevTools `Network` 核对原始表单编码**
> 当浏览器以 `application/x-www-form-urlencoded` 方式提交登录表单时，单引号 `'`、空格与等号 `=` 都会经过 URL 百分号编码（如 `%27`、`+`、`%3D`）。分析 Web 请求时，可以在 DevTools `Network` 面板切换到 **`Payload`** 标签，点击 `view source` / `view URL-encoded` 切换原始编码态与解码态，确认前端 JS 有没有在提交前私自对字段做过滤、截断、Base64 编码或二次加密。

---

## 三、逆向视角实操：用 SQLite `EXPLAIN` 透视 VDBE 字节码差异

如果把 SQL 当作一门高级语言，那么数据库引擎内部就自带一个“编译器 + 虚拟机”。SQLite 的执行核心叫做 **VDBE（Virtual Database Engine，虚拟数据库引擎）**——它是一台基于寄存器的字节码虚拟机，每条 SQL 语句执行前都会被编译成一串类似汇编指令的操作码（Opcode）。

站在**逆向工程师**的视角，我们可以直接调用 SQLite 的 `EXPLAIN` 指令反汇编出两条查询的真实 VDBE 字节码，亲眼验证“字符串拼接”是如何破坏程序控制流的，以及“参数化查询”又是如何在字节码层面彻底锁死逻辑的！

保存以下零依赖 Python 脚本为 `/tmp/vdbe_compare.py` 并运行：

```python
#!/usr/bin/env python3
"""
SQLite VDBE (Virtual Database Engine) 字节码对比实验
直观展示：为什么字符串拼接会改写 SQL 抽象语法树与字节码，而参数化查询保持执行计划不可变
"""
import sqlite3


def dump_vdbe(conn: sqlite3.Connection, title: str, sql: str, params: tuple = ()):
    print(f"=== {title} ===")
    print(f"SQL: {sql}")
    if params:
        print(f"绑定参数: {params!r}")
    cur = conn.cursor()
    # EXPLAIN 会返回 SQLite 编译器为当前语句生成的完整 VDBE 字节码表
    cur.execute("EXPLAIN " + sql, params)
    print(f"{'addr':>4}  {'opcode':<14} {'p1':>3} {'p2':>3} {'p3':>3}  {'p4':<20}")
    print("-" * 56)
    for addr, opcode, p1, p2, p3, p4, p5, comment in cur.fetchall():
        print(f"{addr:>4}  {opcode:<14} {p1:>3} {p2:>3} {p3:>3}  {str(p4 or ''):<20}")
    print()


def main():
    conn = sqlite3.connect(":memory:")
    conn.execute("CREATE TABLE users (id INTEGER PRIMARY KEY, username TEXT, password TEXT)")
    conn.execute("INSERT INTO users VALUES (1, 'admin', 'S3cur3_Lab_Pass!')")
    conn.commit()

    sample_input = "' OR '1'='1' --"

    # 1. 脆弱拼接：输入中的单引号、OR 与 -- 注释被词法分析器当成 SQL 语法重新编译
    vuln_sql = f"SELECT id, username FROM users WHERE username = '{sample_input}' AND password = 'wrong'"
    dump_vdbe(conn, "1. 脆弱字符串拼接（AND password 被 -- 截断，OR '1'='1' 被编入控制流）", vuln_sql)

    # 2. 参数化查询：先编译固定字节码（含两处 Variable 占位指令），再把用户输入作为纯数据绑定
    safe_sql = "SELECT id, username FROM users WHERE username = ? AND password = ?"
    dump_vdbe(conn, "2. 参数化查询（输入永远作为 Variable 数据绑定，字节码结构严格不变）", safe_sql, (sample_input, "wrong"))

    # 对比实际查询结果
    print("脆弱拼接返回行数:", len(conn.execute(vuln_sql).fetchall()), "->", conn.execute(vuln_sql).fetchall())
    print("参数化查询返回行数:", len(conn.execute(safe_sql, (sample_input, "wrong")).fetchall()))
    conn.close()


if __name__ == "__main__":
    main()
```

在本地 Linux（Python 3.12 + SQLite 3.45.1）运行 `python3 /tmp/vdbe_compare.py` 的真实输出：

```text
=== 1. 脆弱字符串拼接（AND password 被 -- 截断，OR '1'='1' 被编入控制流） ===
SQL: SELECT id, username FROM users WHERE username = '' OR '1'='1' --' AND password = 'wrong'
addr  opcode          p1  p2  p3  p4                  
--------------------------------------------------------
   0  Init             0  11   0                      
   1  OpenRead         0   2   0  2                   
   2  Rewind           0  10   0                      
   3  Column           0   1   1                      
   4  Eq               2   6   1  BINARY-8            
   5  Ne               3   9   3                      
   6  Rowid            0   4   0                      
   7  Column           0   1   5                      
   8  ResultRow        4   2   0                      
   9  Next             0   3   0                      
  10  Halt             0   0   0                      
  11  Transaction      0   0   1  0                   
  12  String8          0   2   0                      
  13  String8          0   3   0  1                   
  14  Goto             0   1   0                      

=== 2. 参数化查询（输入永远作为 Variable 数据绑定，字节码结构严格不变） ===
SQL: SELECT id, username FROM users WHERE username = ? AND password = ?
绑定参数: ("' OR '1'='1' --", 'wrong')
addr  opcode          p1  p2  p3  p4                  
--------------------------------------------------------
   0  Init             0  12   0                      
   1  OpenRead         0   2   0  3                   
   2  Rewind           0  11   0                      
   3  Column           0   1   1                      
   4  Ne               2  10   1  BINARY-8            
   5  Column           0   2   1                      
   6  Ne               3  10   1  BINARY-8            
   7  Rowid            0   4   0                      
   8  Column           0   1   5                      
   9  ResultRow        4   2   0                      
  10  Next             0   3   0                      
  11  Halt             0   0   0                      
  12  Transaction      0   0   1  0                   
  13  Variable         1   2   0                      
  14  Variable         2   3   0                      
  15  Goto             0   1   0                      

脆弱拼接返回行数: 1 -> [(1, 'admin')]
参数化查询返回行数: 0
```

这段真实反汇编输出极具震撼力，逐条指令对比一下两段 VDBE 字节码：

1. **看第 1 段（脆弱字符串拼接）**：
   - `addr 12` 与 `addr 13` 两条 `String8` 指令分别把空字符串 `""` 装入寄存器 `r[2]`，把常量 `"1"` 装入寄存器 `r[3]`；
   - `addr 3` `Column 0 1 1` 只读取了第 1 列（`username`）；紧接着 `addr 5` 的 `Ne 3 9 3` 居然是在比较 `r[3] != r[3]`（即 `'1' != '1'`）——这个跳转**永远不可能触发**！
   - 原本应该检查第 2 列（`password`）的 `Column 0 2 1` 指令**根本没有被编译进字节码**！于是数据库把 `users` 表里的第一行记录直接送到了 `addr 8` 的 `ResultRow`。
2. **看第 2 段（参数化查询）**：
   - `addr 13` 与 `addr 14` 变成了两条 **`Variable`** 指令：把第 1 个绑定参数加载进 `r[2]`，第 2 个绑定参数加载进 `r[3]`；
   - `addr 3–4` 先读取第 1 列 `username` 并通过 `Ne 2 10 1` 与 `r[2]` 比对，不相等立即跳到 `addr 10`（`Next` 检查下一行）；
   - `addr 5–6` 再读取第 2 列 `password` 并通过 `Ne 3 10 1` 与 `r[3]` 比对，只有两关全过才会执行 `addr 9` 的 `ResultRow`！
   - 无论外部传入多少单引号、`OR` 或 `--`，它们永远只待在寄存器 `r[2]` 和 `r[3]` 中作为纯字符串值参与 `BINARY` 字节比对，**绝不可能增删任何一条 VDBE 指令**。

> [!TIP]
> **逆向视角衔接：从 VDBE 字节码看“虚拟机反汇编”思维的通用性**
> 观察上面 `Init -> OpenRead -> Rewind -> Column -> Ne -> ResultRow -> Next -> Halt` 的循环，是不是像极了你在 C/汇编或 Python `dis` 模块里读到的 `for` 循环？SQLite 的 `EXPLAIN` 本质上就是数据库领域的“反汇编器”。将来在分析桌面软件（如 Electron、浏览器本地存储或移动 App）内嵌的 SQLite 数据库与加密查询逻辑时，这种阅读中间指令流、区分“代码段（指令）”与“数据段（寄存器变量）”的底层直觉会让你事半功倍。

---

## 四、蓝队工程加固与自动化静态审计

彻底修复 SQL 注入不仅要“换上占位符”，还要把密码存储、错误提示与代码扫描一并拉齐到现代安全工程标准。

### 4.1 生产级安全认证实现（参数化查询 + 加盐 PBKDF2 + 常时间比对）

注意一个常见误区：哪怕已经改用参数化查询，也**绝对不要把明文密码存进数据库并在 SQL 里写 `WHERE password = ?`**！标准做法是：
1. 数据库只存每个用户独立的随机盐值（`salt`）和慢哈希派生值（如 Argon2id、scrypt 或 PBKDF2-HMAC-SHA256）；
2. 用参数化查询仅按 `username` 检索出该用户的盐值与目标哈希；
3. 在应用层重新计算哈希，并使用防时序侧信道的 **`hmac.compare_digest()`** 进行常时间比对；
4. 认证失败时统一返回模糊提示，绝不回显 SQL 语句或暴露账号是否存在。

以下完整可运行脚本 `/tmp/lab_sqlite_safe_auth.py` 演示了这一标准防御实现：

```python
#!/usr/bin/env python3
"""
防御性教学示例：SQLite 参数化查询 + 加盐 PBKDF2 口令校验 + 最小化本地审计测试
演示如何从编译器/驱动层彻底隔离 SQL 指令与用户数据，防止字符串拼接引发的语法边界破坏。
"""
import hashlib
import hmac
import os
import sqlite3


def hash_password(password: str, salt: bytes) -> str:
    """使用 PBKDF2-HMAC-SHA256 派生口令摘要（避免明文落库）"""
    dk = hashlib.pbkdf2_hmac("sha256", password.encode("utf-8"), salt, 100_000)
    return dk.hex()


def init_secure_db() -> sqlite3.Connection:
    conn = sqlite3.connect(":memory:")
    conn.execute(
        """
        CREATE TABLE users (
            id INTEGER PRIMARY KEY AUTOINCREMENT,
            username TEXT UNIQUE NOT NULL,
            role TEXT NOT NULL,
            salt_hex TEXT NOT NULL,
            password_hash TEXT NOT NULL
        )
        """
    )
    salt = os.urandom(16)
    pw_hash = hash_password("LabAdmin#2026!", salt)
    conn.execute(
        "INSERT INTO users (username, role, salt_hex, password_hash) VALUES (?, ?, ?, ?)",
        ("admin", "administrator", salt.hex(), pw_hash),
    )
    conn.commit()
    return conn


def authenticate_user(conn: sqlite3.Connection, username: str, password: str) -> tuple[bool, str]:
    """
    安全登录校验函数：
    1. 使用 '?' 占位符执行参数化查询，确保 SQL 抽象语法树不可被输入改写
    2. 在应用层使用常时间比较 hmac.compare_digest 校验哈希值
    3. 对外仅返回统一提示，不泄露具体 SQL 语句或账号存在性
    """
    cur = conn.cursor()
    cur.execute(
        "SELECT username, role, salt_hex, password_hash FROM users WHERE username = ?",
        (username,),
    )
    row = cur.fetchone()
    if row is None:
        return False, "认证失败：用户名或口令不正确"

    db_user, db_role, salt_hex, expected_hash = row
    actual_hash = hash_password(password, bytes.fromhex(salt_hex))
    if hmac.compare_digest(actual_hash, expected_hash):
        return True, f"认证成功：欢迎 {db_user}（角色：{db_role}）"
    return False, "认证失败：用户名或口令不正确"


if __name__ == "__main__":
    db = init_secure_db()
    test_cases = [
        ("正常管理员登录", "admin", "LabAdmin#2026!"),
        ("错误口令测试", "admin", "wrong_pass"),
        ("含单引号与注释符的异常输入", "' OR '1'='1' --", "anything"),
        ("含双横线注释符的异常用户名", "admin' --", ""),
    ]
    for label, user, pwd in test_cases:
        ok, msg = authenticate_user(db, user, pwd)
        print(f"[{label}] ok={ok} -> {msg}")
    db.close()
```

本地实测输出：

```text
[正常管理员登录] ok=True -> 认证成功：欢迎 admin（角色：administrator）
[错误口令测试] ok=False -> 认证失败：用户名或口令不正确
[含单引号与注释符的异常输入] ok=False -> 认证失败：用户名或口令不正确
[含双横线注释符的异常用户名] ok=False -> 认证失败：用户名或口令不正确
```

### 4.2 进阶实战：用 Python `ast` 编写最小化 SQL 拼接静态审计工具

在真实项目中，人工逐行翻查成千上万行代码很容易漏掉某处隐蔽的 SQL 拼接。利用 Python 标准库 `ast`（抽象语法树），不到 50 行代码就能写出一个静态安全扫描器（SAST 原型），在代码合入 CI/CD 前自动揪出高危 `.execute(...)` 调用：

```python
#!/usr/bin/env python3
"""
基于 Python AST 的静态代码审计脚本：
自动识别数据库 execute() 调用中的字符串拼接 / f-string / % 格式化风险，
并区分安全的参数化占位查询。
"""
import ast

SAMPLE_SOURCE = """
def get_user_bad_fstring(cur, name):
    return cur.execute(f"SELECT * FROM users WHERE username = '{name}'")

def get_user_bad_concat(cur, name):
    sql = "SELECT * FROM users WHERE username = '" + name + "'"
    return cur.execute(sql)

def get_user_safe(cur, name):
    return cur.execute("SELECT id, username FROM users WHERE username = ?", (name,))
"""


class SqlConcatAuditor(ast.NodeVisitor):
    """扫描所有 *.execute(...) 调用并检查首参数是否包含动态字符串构造"""

    def __init__(self):
        self.tainted_vars: set[str] = set()
        self.findings: list[tuple[int, str, str]] = []

    def _is_dynamic_sql(self, node: ast.AST) -> str | None:
        if isinstance(node, ast.JoinedStr):
            return "f-string 直接插值"
        if isinstance(node, ast.BinOp) and isinstance(node.op, (ast.Add, ast.Mod)):
            return "字符串 '+' 拼接或 '%' 格式化"
        if isinstance(node, ast.Call) and isinstance(node.func, ast.Attribute) and node.func.attr == "format":
            return "str.format() 动态拼接"
        if isinstance(node, ast.Name) and node.id in self.tainted_vars:
            return f"引用了动态拼接的 SQL 变量 '{node.id}'"
        return None

    def visit_Assign(self, node: ast.Assign):
        if self._is_dynamic_sql(node.value):
            for target in node.targets:
                if isinstance(target, ast.Name):
                    self.tainted_vars.add(target.id)
        self.generic_visit(node)

    def visit_Call(self, node: ast.Call):
        if isinstance(node.func, ast.Attribute) and node.func.attr == "execute" and node.args:
            reason = self._is_dynamic_sql(node.args[0])
            if reason:
                self.findings.append((node.lineno, "HIGH_RISK", reason))
            elif isinstance(node.args[0], ast.Constant) and isinstance(node.args[0].value, str):
                self.findings.append((node.lineno, "SAFE_STATIC", "静态字面量 SQL（若含 '?' 则走参数绑定）"))
        self.generic_visit(node)


if __name__ == "__main__":
    tree = ast.parse(SAMPLE_SOURCE)
    auditor = SqlConcatAuditor()
    auditor.visit(tree)
    for lineno, level, detail in auditor.findings:
        print(f"第 {lineno:>2} 行 | [{level:<11}] {detail}")
```

运行输出：

```text
第  3 行 | [HIGH_RISK  ] f-string 直接插值
第  7 行 | [HIGH_RISK  ] 引用了动态拼接的 SQL 变量 'sql'
第 10 行 | [SAFE_STATIC] 静态字面量 SQL（若含 '?' 则走参数绑定）
```

### 4.3 纵深防御补充要点（生产落地避坑）

1. **动态列名与排序字段无法用 `?` 占位时，必须使用严格白名单映射**：参数占位符只能绑定“值（Value）”，不能绑定表名、列名或 `ASC/DESC`。若业务需要按用户选择的字段排序，应通过固定字典映射（如 `ALLOWED_SORT = {"time": "created_at", "price": "amount"}`），禁止把用户输入直接拼入 `ORDER BY`。
2. **警惕 ORM 的“原生逃生舱”**：使用 SQLAlchemy、Django ORM 或 Prisma 等框架时，常规查询构造器默认走参数绑定，但一旦调用了 `.raw()`、`text()`、`extra()` 或 `$queryRawUnsafe()` 并在里面用了字符串拼接，SQL 注入依然会卷土重来。
3. **WAF 与关键字黑名单只能做辅助纵深，绝非根治手段**：试图用正则过滤 `OR`、`SELECT` 或 `--` 既容易误伤正常业务（比如姓氏 `O'Brien`），又往往被大小写、换行符、块注释 `/**/` 绕过；根治之道永远是**参数化查询 + 最小数据库权限 + 关闭详细错误回显**。

> **W.5 全课程收官回顾**：至此，你已经完整走完了 John Hammond PicoCTF 2022 Web 全 10 课！从第 1–4 课的客户端 HTML/CSS/JS 与源码全局搜索，到第 5–8 课的路径遍历、Cookie 篡改、`robots.txt` 与隐藏目录审计，再到第 9–10 课的 PostgreSQL 命令行直连与 SQLite 注入原理与防御，你已经建立起一套从**浏览器前端 → HTTP 传输层 → 后端代码 → 数据库引擎**的完整 Web 逆向与安全审计知识骨架。

---

## 课后动手小练习

### 练习 1：解释参数化查询单元素元组逗号陷阱

一位刚学完本课的同学把脆弱代码改写成了参数化查询，却在运行时收到了 Python 报出的 `sqlite3.ProgrammingError: Incorrect number of bindings supplied` 异常。请找出下面这行代码中的微妙语法错误并修复它：

```python
cur.execute("SELECT id, username FROM users WHERE username = ?", (username))
```

<details><summary>点击查看参考答案与解析</summary>

错误在于 **`(username)` 在 Python 中并不是包含 1 个元素的元组（tuple），而只是带括号的字符串 `username` 本身**！

当 `username = "admin"`（长度 5 个字符）时，`sqlite3` 会把字符串按可迭代对象拆成 5 个绑定参数 `('a', 'd', 'm', 'i', 'n')`，而 SQL 里只有 1 个 `?` 占位符，从而触发 `Incorrect number of bindings supplied`。

**正确写法**（在单元素元组末尾加上逗号 `,`，或改用单元素列表 `[username]`）：

```python
cur.execute("SELECT id, username FROM users WHERE username = ?", (username,))
# 或使用命名占位符 + 字典，可读性更好且不易出错：
cur.execute("SELECT id, username FROM users WHERE username = :u", {"u": username})
```

</details>

### 练习 2：读懂 SQLite `EXPLAIN` 中的关键指令

回到第 3 节 `vdbe_compare.py` 输出的第二段（参数化查询）字节码，回答以下两个问题：
1. 为什么 `addr 0` 的 `Init` 指令一开始就跳到 `addr 12`（`p2 = 12`），而不是直接从 `addr 1` 顺序往下执行？
2. 当输入用户名是 `"O'Brien"`（英文中极常见的带单引号姓氏）时，参数化查询与早年的“黑名单拦截单引号”方案各自表现如何？

<details><summary>点击查看参考答案与解析</summary>

1. **为什么 `Init` 先跳转到 `addr 12`？**
   SQLite VDBE 编译器习惯把“初始化阶段”（开启读事务 `Transaction`、把常量或 `Variable` 绑定参数加载到寄存器 `r[2]`/`r[3]`）统一放在字节码末尾（`addr 12–14`），初始化完成后通过 `addr 15` 的 `Goto 0 1 0` 跳回 `addr 1` 正式打开表游标（`OpenRead`）并遍历每一行记录。这样循环体（`addr 3–9`）每次迭代都不必重复加载外部绑定参数，执行效率更高。

2. **面对正常姓氏 `"O'Brien"` 的对比**：
   - **黑名单拦截单引号方案**：会把合法用户 `"O'Brien"` 当成可疑输入直接拒绝注册/登录，造成严重的业务误杀；
   - **参数化查询方案**：`Variable` 指令将 `"O'Brien"` 原封不动作为 7 字节普通文本送入寄存器参与等值比对，既 100% 免疫 SQL 注入，又完美支持包含单引号、双横线等任意合法字符的真实姓名与内容。

</details>

### 练习 3：给动态 `ORDER BY` 编写安全的白名单查询封装

某商品列表接口允许前端通过查询参数 `?sort=price&dir=desc` 指定排序字段和升降序。既然表名、列名与 `ASC/DESC` 无法用 `?` 参数绑定，请用 Python 写一个安全函数 `build_sorted_products_query(sort_key: str, direction: str)`，既满足业务排序需求，又杜绝任何 SQL 注入风险。

<details><summary>点击查看参考答案与解析</summary>

核心思路是**严格白名单字典映射（Allowlist Mapping）**：永远不要把前端传入的字符串直接拼进 SQL，而是把前端键名映射为后端硬编码的受控常量，未命中则回退到安全默认值（或抛出 `ValueError`）：

```python
ALLOWED_COLUMNS = {
    "id": "id",
    "price": "unit_price",
    "created": "created_at",
}

ALLOWED_DIRECTIONS = {
    "asc": "ASC",
    "desc": "DESC",
}


def build_sorted_products_query(sort_key: str, direction: str) -> str:
    col = ALLOWED_COLUMNS.get(sort_key.lower())
    order = ALLOWED_DIRECTIONS.get(direction.lower())
    if col is None or order is None:
        raise ValueError("非法的排序字段或排序方向")
    # col 与 order 均来自服务端只读常量白名单，不存在外部输入注入路径
    return f"SELECT id, name, unit_price FROM products ORDER BY {col} {order} LIMIT ?"
```

调用时再对 `LIMIT ?` 使用参数绑定传入整数条数（如 `cur.execute(sql, (20,))`），即可同时兼顾动态排序与彻底的语法隔离。

</details>

<!-- NEXT_STEP_NAV_START -->
---

> ⬅️ 上一课：[PostgreSQL 命令行连接、系统目录枚举与协议分析](./09-postgressql-command-line-picoctf-2022-40-sql-direct.md) ｜ 📖 [本课目录](./README.md) ｜ ➡️ 下一站：[JS/接口逆向必修入口（推荐）](../03-portswigger-web-security/01-essential-skills.md)

> [!TIP]
> **🧭 Web 逆向基础与入门题解已全部打通！接下来进入 PortSwigger Web 安全实验室：**
>
> - **JS/接口逆向必修入口（推荐）**：[优先刷 **客户端与接口逆向 10 大专题**（API / GraphQL / 认证 / XSS / DOM / CORS / JWT / 原型链污染）](../03-portswigger-web-security/01-essential-skills.md)
> - **查看 PortSwigger 完整分类目录**：[查看客户端/接口（10 课）与服务端渗透（22 课）清晰分组](../03-portswigger-web-security/README.md)
