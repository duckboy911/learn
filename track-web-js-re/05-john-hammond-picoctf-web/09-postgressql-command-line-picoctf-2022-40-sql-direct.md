# 第 9 课：PostgreSQL 命令行连接、系统目录枚举与协议分析（PostgresSQL Command-line — PIcoCTF 2022 #40 'sql-direct'）

> 📍 **当前位置**：[首页](../../README.md) › [🧭 通关向导](../../LEARNING-PATH.md) › [补充支线](../README.md) › [W.4 Web 逆向与安全题解入门（PicoCTF Web）](./README.md) › 第 9 / 10 课

> | 项目 | 内容 |
> | :--- | :--- |
> | **所属阶段** | [补充支线：Web / JavaScript 逆向方向](../README.md) |
> | **所属课程** | [W.4 Web 安全与逆向题解入门 — John Hammond PicoCTF 2022 Web](./README.md)（第 9 / 10 课） |
> | **原视频 / 课程直达链接** | [PostgresSQL Command-line (PIcoCTF 2022 #40 'sql-direct') — YouTube](https://www.youtube.com/watch?v=MgKd0yKTMI8&list=PL1H1sBF1VAKXlstTqPdp9L-CfyGoAu80J&index=9) |
> | **时长 / 章节范围** | 11:02（PostgreSQL 客户端 `psql` 连接参数、逻辑层级模型、元命令 `\l`/`\dt`/`\d` 与 `pg_catalog` 系统目录查询、Wire Protocol v3 报文拆解、数据库最小权限与网络访问加固） |
> | **前置知识** | Linux 终端基础命令、TCP/IP 主机与端口概念、关系型数据库（表、行、列）与基础 `SELECT` 语法 |
> | **资料溯源与严谨度标注** | 基于本集原视频元数据与对应核心逆向技术原理编写，原样本逐帧细节与偏移请对照原视频；本文构建了零依赖可复现的本地 PostgreSQL Wire Protocol v3 教学仿真脚本（Python 3.12 标准库，绑定 `127.0.0.1`），所有代码与运行输出均在本地 Linux 环境实测通过 |

## 本节学习目标

学完本课后，你将能够：

1. 熟练使用 **`psql` 命令行客户端**（`-h`、`-p`、`-U`、`-d` 与连接 URI）接入授权的 PostgreSQL 数据库实例，并区分普通 SQL 语句与反斜杠元命令（Meta-commands）的执行差异。
2. 理解 PostgreSQL 的四层逻辑组织架构（**Cluster → Database → Schema → Table**），能够运用 `\l`、`\c`、`\dn`、`\dt`、`\d+` 以及标准系统视图 **`pg_catalog.pg_tables`** / **`information_schema.tables`** 完成数据库结构审计。
3. 通过 **`psql -E`** 与本课的 **Wire Protocol v3 报文仿真脚本**，看清客户端在 TCP 5432 端口上发送的 `StartupMessage`、认证包、`Simple Query ('Q')` 与 `DataRow ('D')` 二进制帧结构，为后续抓包分析与协议逆向打下基础。
4. 掌握蓝队视角下的 PostgreSQL 纵深加固方案：收紧 `listen_addresses` 与 `pg_hba.conf`、强制 TLS 与 `scram-sha-256` 认证、遵循最小权限原则淘汰共享超级用户连接。

## 核心英文术语对照表

| 英文术语 | 中文含义 | 本课核心理解 |
| :--- | :--- | :--- |
| **RDBMS (Relational Database Management System)** | 关系型数据库管理系统 | 以二维表（行与列）组织结构化数据并支持 SQL 查询的数据库系统，PostgreSQL 是代表性开源实现 |
| **`psql`** | PostgreSQL 官方交互式终端 | 通过 TCP 或 Unix 域套接字连接 PostgreSQL 服务、执行 SQL 与元命令的命令行客户端工具 |
| **Meta-command (Backslash Command)** | 反斜杠元命令 | 在 `psql` 中以 `\` 开头（如 `\l`、`\dt`、`\d`）的客户端快捷指令，不需要以分号 `;` 结尾，底层会被翻译成系统目录 SQL |
| **Database Cluster** | 数据库集簇 / 实例 | 由单个 PostgreSQL 服务进程管理的数据库集合，一个 Cluster 下可包含多个相互隔离的 Database |
| **Schema** | 模式 / 命名空间 | 位于单个 Database 内部的逻辑命名空间（默认名称为 `public`），用于隔离业务表与系统目录 `pg_catalog` |
| **System Catalog (`pg_catalog`)** | 系统目录 | PostgreSQL 内置的元数据模式，记录所有数据库、表、列、角色与权限定义，是结构枚举的权威来源 |
| **`information_schema`** | SQL 标准信息模式 | 遵循 ANSI SQL 标准的跨数据库元数据视图集合，在 PostgreSQL、MySQL 等引擎中具有较高查询通用性 |
| **Wire Protocol v3** | PostgreSQL 第 3 版传输协议 | PostgreSQL 客户端与服务端在 TCP（默认端口 5432）上通信使用的二进制帧协议，包含启动包、认证、查询与行返回消息 |
| **Superuser (`postgres`)** | 超级用户角色 | PostgreSQL 默认初始化的最高权限管理账号，绕过绝大多数权限检查，生产业务严禁直接复用 |
| **`pg_hba.conf`** | 客户端认证配置文件 | Host-Based Authentication 配置文件，按源 IP/网段、目标库、角色与传输加密要求决定采用何种认证方式 |
| **`SCRAM-SHA-256`** | 加盐质询响应认证机制 | PostgreSQL 现代推荐的口令认证算法，避免在网络中传输明文口令并抵御重放与弱哈希碰撞 |
| **Principle of Least Privilege (PoLP)** | 最小权限原则 | 每个应用服务或审计账号仅被授予完成职责所需的最低表级/操作级权限，防止单点凭据暴露演变为全库失守 |

---

## 一、为什么 Web 安全课程要单独讲“直连数据库命令行”？

在前 8 课中，我们面对的入口始终是浏览器与 HTTP 协议（HTML 源码、客户端 JS、Cookie、`robots.txt`、隐藏静态目录）。然而在真实的 Web 架构中，前端页面与后端 API 只是冰山露出水面的一角，支撑用户登录、订单与配置持久化的核心往往是后端数据库（如 PostgreSQL、MySQL、SQLite）。

本课对应的 PicoCTF 2022 第 40 题 `sql-direct` 是一道非常经典的“数据库直连热身”：题目直接给出一个对外监听的 PostgreSQL 实例地址、端口、数据库名与演示凭据，要求学习者在终端使用 **`psql`** 连入数据库，定位目标数据表并读出记录。它表面上在训练命令行工具操作，背后实际上为下一课（第 10 课 SQL 注入）与真实企业安全审计铺设了两条关键认知：

1. **数据库内部结构并非“黑盒”**：任何关系型数据库都内置了存放“关于数据的数据（元数据）”的系统目录，只要拥有合法查询会话，无需提前猜表名，直接查询系统目录即可列出全库结构。
2. **网络边界暴露的现实危害**：如果运维误将数据库监听端口（PostgreSQL 默认 `TCP/5432`）直接暴露在公网或宽泛内网中，又叠加了默认账号口令或宽松的 `pg_hba.conf` 规则，即便 Web 应用层防护再严密，数据层依然会被绕过应用逻辑直接读写。

### 1.1 PostgreSQL 四层逻辑架构与 `psql` 枚举路径

初次接触 PostgreSQL 的学习者最容易混淆 **Database（数据库）** 与 **Schema（模式）**。在 MySQL 中 `DATABASE` 与 `SCHEMA` 基本等价，但在 PostgreSQL 中它们是严格的父子层级：

```mermaid
flowchart TD
    A["连接 PostgreSQL 实例 Cluster (TCP 5432)"] --> B["列举实例内全部数据库 (元命令 \l / pg_database)"]
    B --> C["切换到目标业务库 (元命令 \c target_db)"]
    C --> D["查看库内命名空间 Schema (元命令 \dn / pg_namespace)"]
    D --> E["列出目标 Schema 下业务表 (元命令 \dt / pg_tables)"]
    E --> F["查看表字段与类型定义 (元命令 \d+ / columns)"]
    F --> G["执行受限只读查询 (SELECT ... LIMIT 20)"]
```

记住这套层级顺序，能帮你快速定位任何陌生 PostgreSQL 实例中的目标数据：
- **Cluster（实例）**：监听在指定 `host:port` 的 PostgreSQL 服务进程；
- **Database（数据库）**：实例下的独立数据库（如系统自带的 `postgres` 库，或业务库 `pico` / `app_prod`）；跨库无法直接 `JOIN`，必须先连接或 `\c` 切换；
- **Schema（模式）**：数据库内部的逻辑目录，新建业务表默认落在 `public` 模式下，而系统表落在 `pg_catalog` 和 `information_schema` 下；
- **Table（数据表）**：存放实际业务记录的行与列。

---

## 二、`psql` 命令行核心语法与元命令手册

### 2.1 连接参数的三种常用写法

在已安装 `postgresql-client` 的 Linux/macOS 终端中，使用 `psql` 连接目标实例主要有三种标准格式：

```bash
# 方式 1：显式参数形式（最清晰，适合交互式排障与授权靶场）
# -h 主机地址  -p 端口号(默认 5432)  -U 用户名  -d 目标数据库名（也可直接作为最后一个位置参数）
psql -h 127.0.0.1 -p 5432 -U lab_reader -d audit_lab

# 方式 2：标准连接 URI 形式（常在后端配置文件 .env、ORM 或微服务的 DATABASE_URL 中见到）
# 加上 sslmode=require 可强制要求启用 TLS 加密连接，拒绝降级为明文
psql "postgresql://lab_reader@127.0.0.1:5432/audit_lab?sslmode=require"

# 方式 3：开启 -E (ECHO_HIDDEN) 模式连接
# 每次输入 \l、\dt 等元命令时，psql 都会把底层发给服务端的真实 SQL 打印出来，极具学习价值
psql -E -h 127.0.0.1 -p 5432 -U lab_reader -d audit_lab
```

> [!WARNING]
> **避坑指南：不要在命令行参数或历史记录中硬编码明文密码**
> 很多初学者为了省去交互输入口令，习惯执行 `PGPASSWORD=secret psql -h ...` 或把密码直接写进 `postgresql://user:pass@host/db`。这种写法存在两大隐患：
> 1. 口令会被完整写入 `~/.bash_history` 或 `~/.zsh_history` 历史文件；
> 2. 如果把密码放在 URI 命令行参数里，同一台宿主机上的其他进程通过 `ps aux` 就能直接读到明文密码。
>
> 在非交互式脚本或日常本地开发中，更安全的做法是使用权限严格设为 `chmod 600 ~/.pgpass` 的凭据文件（格式为 `hostname:port:database:username:password`），或在交互连接时直接等待 `psql` 的隐式口令提示输入。

### 2.2 高频元命令与等价标准 SQL 对照

连入 `psql` 后，提示符通常形如 `audit_lab=>`（普通用户）或 `audit_lab=#`（超级用户，注意末尾的 `#` 是高权限警示标志！）。以下是结构审计最常用的元命令速查表：

| `psql` 元命令 | 功能说明 | 对应标准 SQL / 系统目录查询 |
| :--- | :--- | :--- |
| `\conninfo` | 查看当前连接的库名、用户、主机、端口及是否启用 SSL | `SELECT current_database(), current_user, inet_server_addr(), inet_server_port();` |
| `\l` 或 `\l+` | 列出实例内所有数据库（`+` 显示占用空间与说明） | `SELECT datname FROM pg_catalog.pg_database;` |
| `\c db_name` | 切换当前会话连接到指定数据库 `db_name` | 客户端重新握手建立连接，无单一等价 SQL |
| `\dn` 或 `\dnS` | `\dn` 默认列出用户 Schema（自动过滤 `pg_*` 与 `information_schema`）；需执行 `\dnS` 才会列出包含系统模式在内的全部 Schema | `SELECT nspname FROM pg_catalog.pg_namespace WHERE nspname !~ '^pg_' AND nspname <> 'information_schema';`（去掉 `WHERE` 过滤即对应 `\dnS`） |
| `\dt` | 列出当前搜索路径（通常是 `public`）下的所有用户表 | `SELECT schemaname, tablename FROM pg_catalog.pg_tables WHERE schemaname = 'public';` |
| `\dt *.*` | 列出**所有 Schema** 下的表（会一并列出 `pg_catalog`、`information_schema` 等系统模式下的表；若只想排查非 `public` 的特定业务模式，可先用 `\dn` 查清模式名再执行 `\dt custom_schema.*`） | `SELECT schemaname, tablename FROM pg_catalog.pg_tables;`（若只想排查所有用户业务表，可追加 `WHERE schemaname NOT IN ('pg_catalog', 'information_schema')` 过滤） |
| `\d table_name` | 查看指定表的字段名、数据类型、默认值与索引 | `SELECT column_name, data_type FROM information_schema.columns WHERE table_name = 'table_name';` |
| `\du` | 列出数据库所有角色（用户）及其属性（如 `Superuser`） | `SELECT rolname, rolsuper, rolcanlogin FROM pg_catalog.pg_roles;` |
| `\x` | 切换扩展显示模式（字段特别宽时按“列: 值”纵向排版） | 客户端排版控制 |
| `\q` | 优雅断开连接并退出 `psql`（底层发送 `Terminate 'X'` 帧） | 无 |

> [!TIP]
> **逆向视角衔接：用 `psql -E` 透视“黑魔法”，顺便掌握跨库元数据审计**
> 为什么强调学习 `\dt` 背后的 SQL 而不只是背诵反斜杠命令？因为在真实代码审计、后端日志分析或下一课的 SQL 注入原理剖析中，Web 后端与数据库之间只通行 **纯 SQL**，服务端根本不认识 `\dt`（元命令完全由 `psql` 客户端在本地翻译）。
>
> 当你以 `psql -E` 启动并敲入 `\dt` 时，终端会先打印一段由 `psql` 自动生成的 `SELECT ... FROM pg_catalog.pg_class c LEFT JOIN pg_catalog.pg_namespace n ...`。同时，如果你把三大常见数据库的元数据表对照记住，将来分析任意后端架构都能触类旁通：
> - **PostgreSQL**：`pg_catalog.pg_tables` 或 `information_schema.tables`
> - **MySQL / MariaDB**：`information_schema.tables`（按 `table_schema` 过滤）
> - **SQLite**：`sqlite_master`（新版亦支持 `sqlite_schema`，将在第 10 课用到）

### 2.3 `psql` 常见交互细节：分号与提示符状态

在 `psql` 中，初学者最常遇到“敲了回车却没有任何输出”的情况，这往往是因为 **SQL 语句忘了写结尾分号 `;`**。留心观察提示符倒数第二个字符的变化：

```text
audit_lab=> SELECT * FROM demo_audit_notes     <-- 漏写分号，按回车不会发送查询
audit_lab-> ;                                  <-- 提示符从 => 变成 ->，表示多行 SQL 尚未闭合；补上 ; 后立即执行
audit_lab'>                                    <-- 提示符变成 '>，表示前面有未闭合的单引号字符串
```

若输入半截写乱了想放弃当前缓冲区，直接按 `Ctrl+C` 或输入 `\r`（reset query buffer）即可清空，无需退出重连。

---

## 三、从网络协议层看 `psql`：Wire Protocol v3 二进制帧剖析

既然我们身处《Web / JavaScript 逆向方向》，就不能满足于只会敲命令，还要往下一层看看：**当 `psql` 向 `5432` 端口发起连接、认证和执行 `SELECT` 时，TCP 字节流里究竟跑着什么数据？**

### 3.1 PostgreSQL v3 消息帧格式（ASCII 协议图解）

PostgreSQL 自 7.4 起全面使用 **Wire Protocol v3.0**（协议号 `0x00030000`，即十进制 `196608`）。除了客户端发出的第一包 `StartupMessage` 外，几乎所有后续消息都遵循极其规整的 **TLV（Type-Length-Value）大端序二进制帧**：

```text
1) 客户端首包 StartupMessage（无 1 字节 Type，直接以 4 字节总长开头）
+-------------------+-------------------+---------------------------------------+
| Length (4 bytes)  | Protocol (4 bytes)| Key1\0 Value1\0 Key2\0 Value2\0 \0    |
| 大端无符号整数      | 0x00 03 00 00     | 例如: user\0lab_reader\0database\0... |
+-------------------+-------------------+---------------------------------------+

2) 后续常规消息（客户端与服务端通用）
+--------------+-------------------+--------------------------------------------+
| Type (1 byte)| Length (4 bytes)  | Payload (Length - 4 bytes)                 |
| ASCII 字母    | 含自身 4 字节长度  | 依消息类型而定（例如以 \0 结尾的 SQL 字符串）  |
+--------------+-------------------+--------------------------------------------+

常见消息 Type 对照：
  客户端 -> 服务端:  'p' PasswordMessage   | 'Q' Simple Query    | 'X' Terminate
  服务端 -> 客户端:  'R' Authentication*   | 'Z' ReadyForQuery   | 'T' RowDescription
                    'D' DataRow           | 'C' CommandComplete | 'E' ErrorResponse
```

### 3.2 零依赖本地实验：自建 PostgreSQL v3 教学仿真服务端与协议解包器

为了让你即使本机尚未安装 PostgreSQL 服务，也能亲手观察完整的握手、目录查询与二进制字节流，下面编写了一个仅使用 **Python 3 标准库**、严格绑定 `127.0.0.1:15432` 的教学脚本 `pg_wire_lab.py`。它会在本地启动一个最小化的 PostgreSQL v3 仿真服务端，再用客户端按真实协议格式发送 `StartupMessage`、口令包、`pg_catalog.pg_tables` 表清单查询与数据读取请求。

保存为 `/tmp/pg_wire_lab.py` 并运行：

```python
#!/usr/bin/env python3
r"""
PostgreSQL Wire Protocol v3 教学仿真服务端 + 协议报文解析器
仅绑定 127.0.0.1，用于零依赖演示：
1. PostgreSQL 客户端与服务端建立明文 TCP 连接的 StartupMessage 握手机制
2. psql 常用元命令 (\dt, \d) 背后发送的真实 pg_catalog 查询与结果封装
3. 为什么暴露未加密的 5432 端口 + 弱口令会在抓包与直接连接下导致全库泄露
"""
import socket
import struct
import threading
import sqlite3
import time


# -------------------- 1. 初始化等价教学数据库（内置表结构） --------------------
def init_demo_db() -> sqlite3.Connection:
    conn = sqlite3.connect(":memory:", check_same_thread=False)
    cur = conn.cursor()
    cur.execute(
        """
        CREATE TABLE demo_audit_notes (
            id INTEGER PRIMARY KEY,
            category TEXT NOT NULL,
            note_value TEXT NOT NULL
        )
        """
    )
    cur.executemany(
        "INSERT INTO demo_audit_notes (id, category, note_value) VALUES (?, ?, ?)",
        [
            (1, "public", "PostgreSQL listens on TCP/5432 by default"),
            (2, "audit_marker", "LAB_DEMO{pg_direct_access_needs_least_privilege}"),
            (3, "hardening", "Restrict pg_hba.conf to scram-sha-256 and private subnets"),
        ],
    )
    conn.commit()
    return conn


# -------------------- 2. PostgreSQL v3 协议帧编解码工具 --------------------
def recv_exact(sock: socket.socket, n: int) -> bytes:
    """从 TCP 流中精确读取 n 字节，防止拆包导致解析错位"""
    buf = bytearray()
    while len(buf) < n:
        chunk = sock.recv(n - len(buf))
        if not chunk:
            break
        buf.extend(chunk)
    return bytes(buf)


def build_pg_message(msg_type: bytes, payload: bytes) -> bytes:
    """按 PostgreSQL v3 格式构造消息: 1字节类型 + 4字节大端长度(含自身) + 载荷"""
    length = 4 + len(payload)
    return msg_type + struct.pack("!I", length) + payload


def build_startup_packet(user: str, database: str) -> bytes:
    """构造客户端 StartupMessage（无 1 字节类型前缀，协议号 0x00030000 = v3.0）"""
    protocol_version = struct.pack("!I", 196608)  # (3 << 16) | 0
    params = (
        b"user\x00" + user.encode() + b"\x00"
        b"database\x00" + database.encode() + b"\x00"
        b"client_encoding\x00UTF8\x00\x00"
    )
    body = protocol_version + params
    return struct.pack("!I", 4 + len(body)) + body


def build_row_description(columns: list[str]) -> bytes:
    """构造 RowDescription ('T') 消息，向客户端声明结果集的列名与类型元信息"""
    parts = [struct.pack("!H", len(columns))]
    for col in columns:
        # 列名\0 + table_oid(4) + attr_num(2) + type_oid(4, text=25) + typlen(2) + typmod(4) + format(2)
        parts.append(col.encode() + b"\x00" + struct.pack("!IhIhih", 0, 0, 25, -1, -1, 0))
    return build_pg_message(b"T", b"".join(parts))


def build_data_row(values: tuple) -> bytes:
    """构造 DataRow ('D') 消息，携带单行文本字段"""
    parts = [struct.pack("!H", len(values))]
    for val in values:
        if val is None:
            parts.append(struct.pack("!i", -1))
        else:
            raw = str(val).encode("utf-8")
            parts.append(struct.pack("!i", len(raw)) + raw)
    return build_pg_message(b"D", b"".join(parts))


# -------------------- 3. 最小化 PostgreSQL v3 教学监听服务 --------------------
def run_mock_pg_server(host: str, port: int, ready_evt: threading.Event, stop_evt: threading.Event):
    db = init_demo_db()
    srv = socket.socket(socket.AF_INET, socket.SOCK_STREAM)
    srv.setsockopt(socket.SOL_SOCKET, socket.SO_REUSEADDR, 1)
    srv.bind((host, port))
    srv.listen(5)
    srv.settimeout(0.5)
    ready_evt.set()

    try:
        while not stop_evt.is_set():
            try:
                client, _ = srv.accept()
            except socket.timeout:
                continue
            with client:
                # 步骤 1: 读取 StartupMessage (前 4 字节为整包大端长度)
                hdr = recv_exact(client, 4)
                if len(hdr) < 4:
                    continue
                total_len = struct.unpack("!I", hdr)[0]
                body = recv_exact(client, total_len - 4)
                proto = struct.unpack("!I", body[:4])[0]
                kv_pairs = body[4:].rstrip(b"\x00").split(b"\x00")
                startup_info = {
                    kv_pairs[i].decode(): kv_pairs[i + 1].decode()
                    for i in range(0, len(kv_pairs) - 1, 2)
                }
                print(f"[Server] 收到 StartupMessage: protocol=0x{proto:08x}, params={startup_info}")

                # 步骤 2: 要求明文口令认证 AuthenticationCleartextPassword (type='R', code=3)
                client.sendall(build_pg_message(b"R", struct.pack("!I", 3)))

                # 步骤 3: 读取客户端 PasswordMessage (type='p')
                p_type = recv_exact(client, 1)
                p_len = struct.unpack("!I", recv_exact(client, 4))[0]
                password = recv_exact(client, p_len - 4).rstrip(b"\x00").decode("utf-8")
                print(f"[Server] 收到 PasswordMessage (type={p_type!r}): 口令长度={len(password)} (未启用 TLS 时链路可见)")

                if password != "demo_pg_pass":
                    err = b"SFATAL\x00C28P01\x00Mpassword authentication failed\x00\x00"
                    client.sendall(build_pg_message(b"E", err))
                    continue

                # 步骤 4: 认证通过 AuthenticationOk (code=0) + ReadyForQuery ('Z', status='I')
                client.sendall(build_pg_message(b"R", struct.pack("!I", 0)))
                client.sendall(build_pg_message(b"Z", b"I"))

                # 步骤 5: 循环接收 Simple Query ('Q') 与 Terminate ('X')
                while True:
                    m_type = recv_exact(client, 1)
                    if not m_type or m_type == b"X":
                        print("[Server] 收到 Terminate ('X')，正常关闭会话。")
                        break
                    m_len = struct.unpack("!I", recv_exact(client, 4))[0]
                    sql = recv_exact(client, m_len - 4).rstrip(b"\x00").decode("utf-8").strip()
                    print(f"[Server] 收到 Simple Query ('Q'): {sql}")

                    if "pg_catalog.pg_tables" in sql:
                        cols = ["schemaname", "tablename", "tableowner"]
                        rows = [("public", "demo_audit_notes", "lab_reader")]
                    elif "demo_audit_notes" in sql:
                        cur = db.cursor()
                        cur.execute("SELECT id, category, note_value FROM demo_audit_notes ORDER BY id;")
                        cols = [d[0] for d in cur.description]
                        rows = cur.fetchall()
                    else:
                        cols = ["info"]
                        rows = [("unsupported demo query",)]

                    client.sendall(build_row_description(cols))
                    for row in rows:
                        client.sendall(build_data_row(row))
                    tag = f"SELECT {len(rows)}\x00".encode()
                    client.sendall(build_pg_message(b"C", tag))
                    client.sendall(build_pg_message(b"Z", b"I"))
    finally:
        srv.close()
        db.close()


# -------------------- 4. 教学客户端：发送认证与目录/数据查询并打印报文 --------------------
def recv_pg_message(sock: socket.socket) -> tuple[bytes, bytes]:
    m_type = recv_exact(sock, 1)
    m_len = struct.unpack("!I", recv_exact(sock, 4))[0]
    payload = recv_exact(sock, m_len - 4)
    return m_type, payload


def parse_row_desc(payload: bytes) -> list[str]:
    count = struct.unpack("!H", payload[:2])[0]
    pos = 2
    cols = []
    for _ in range(count):
        end = payload.index(b"\x00", pos)
        cols.append(payload[pos:end].decode("utf-8"))
        pos = end + 1 + 18  # 跳过 18 字节列元数据字段
    return cols


def parse_data_row(payload: bytes) -> list[str]:
    count = struct.unpack("!H", payload[:2])[0]
    pos = 2
    vals = []
    for _ in range(count):
        flen = struct.unpack("!i", payload[pos:pos + 4])[0]
        pos += 4
        if flen == -1:
            vals.append("NULL")
        else:
            vals.append(payload[pos:pos + flen].decode("utf-8"))
            pos += flen
    return vals


def run_demo_client(host: str, port: int):
    with socket.create_connection((host, port), timeout=3) as sock:
        startup = build_startup_packet(user="lab_reader", database="audit_lab")
        print(f"[Client] StartupMessage Hex 前 32 字节: {startup[:32].hex(' ')}")
        sock.sendall(startup)

        m_type, payload = recv_pg_message(sock)
        auth_code = struct.unpack("!I", payload)[0]
        print(f"[Client] 服务端响应类型={m_type!r}, AuthCode={auth_code} (3=CleartextPassword)")

        sock.sendall(build_pg_message(b"p", b"demo_pg_pass\x00"))
        m_type, payload = recv_pg_message(sock)
        print(f"[Client] 认证结果类型={m_type!r}, AuthCode={struct.unpack('!I', payload)[0]} (0=AuthenticationOk)")
        m_type, payload = recv_pg_message(sock)
        print(f"[Client] 会话状态类型={m_type!r}, Status={payload!r} ('I'=Idle, 可接收 SQL)")

        queries = [
            "SELECT schemaname, tablename, tableowner FROM pg_catalog.pg_tables WHERE schemaname = 'public';",
            "SELECT id, category, note_value FROM demo_audit_notes;",
        ]
        for q in queries:
            print(f"\n[Client] >>> 执行 SQL: {q}")
            sock.sendall(build_pg_message(b"Q", q.encode("utf-8") + b"\x00"))
            while True:
                t, p = recv_pg_message(sock)
                if t == b"T":
                    headers = parse_row_desc(p)
                    print("  | " + " | ".join(headers) + " |")
                    print("  |-" + "-|-".join("-" * len(h) for h in headers) + "-|")
                elif t == b"D":
                    row = parse_data_row(p)
                    print("  | " + " | ".join(row) + " |")
                elif t == b"C":
                    cmd_tag = p.rstrip(b"\x00").decode("utf-8")
                    print(f"  [CommandComplete] {cmd_tag}")
                elif t == b"Z":
                    break

        sock.sendall(build_pg_message(b"X", b""))


if __name__ == "__main__":
    HOST, PORT = "127.0.0.1", 15432
    ready, stop = threading.Event(), threading.Event()
    t = threading.Thread(target=run_mock_pg_server, args=(HOST, PORT, ready, stop), daemon=True)
    t.start()
    ready.wait()
    run_demo_client(HOST, PORT)
    time.sleep(0.1)
    stop.set()
    t.join(timeout=1)
```

在本地 Linux（Python 3.12）执行 `python3 /tmp/pg_wire_lab.py` 的实测输出：

```text
[Client] StartupMessage Hex 前 32 字节: 00 00 00 41 00 03 00 00 75 73 65 72 00 6c 61 62 5f 72 65 61 64 65 72 00 64 61 74 61 62 61 73 65
[Server] 收到 StartupMessage: protocol=0x00030000, params={'user': 'lab_reader', 'database': 'audit_lab', 'client_encoding': 'UTF8'}
[Client] 服务端响应类型=b'R', AuthCode=3 (3=CleartextPassword)
[Server] 收到 PasswordMessage (type=b'p'): 口令长度=12 (未启用 TLS 时链路可见)
[Client] 认证结果类型=b'R', AuthCode=0 (0=AuthenticationOk)
[Client] 会话状态类型=b'Z', Status=b'I' ('I'=Idle, 可接收 SQL)

[Client] >>> 执行 SQL: SELECT schemaname, tablename, tableowner FROM pg_catalog.pg_tables WHERE schemaname = 'public';
[Server] 收到 Simple Query ('Q'): SELECT schemaname, tablename, tableowner FROM pg_catalog.pg_tables WHERE schemaname = 'public';
  | schemaname | tablename | tableowner |
  |------------|-----------|------------|
  | public | demo_audit_notes | lab_reader |
  [CommandComplete] SELECT 1

[Client] >>> 执行 SQL: SELECT id, category, note_value FROM demo_audit_notes;
[Server] 收到 Simple Query ('Q'): SELECT id, category, note_value FROM demo_audit_notes;
  | id | category | note_value |
  |----|----------|------------|
  | 1 | public | PostgreSQL listens on TCP/5432 by default |
  | 2 | audit_marker | LAB_DEMO{pg_direct_access_needs_least_privilege} |
  | 3 | hardening | Restrict pg_hba.conf to scram-sha-256 and private subnets |
  [CommandComplete] SELECT 3
[Server] 收到 Terminate ('X')，正常关闭会话。
```

把第一行十六进制手工拆开看看，你就能亲眼读懂 Wireshark 中的 PostgreSQL 流量特征：
- `00 00 00 41`：总长度 `0x41` = 65 字节；
- `00 03 00 00`：协议版本号 `3.0`；
- `75 73 65 72 00`：ASCII 字符串 `"user\0"`；
- `6c 61 62 5f 72 65 61 64 65 72 00`：ASCII 字符串 `"lab_reader\0"`；
- `64 61 74 61 62 61 73 65`：ASCII 字符串 `"database"`。

> [!TIP]
> **逆向视角衔接：在 Wireshark 或内存取证中快速定位数据库连接**
> 当你对一个桌面客户端、微服务容器或流量 pcap 包做逆向分析时，如果发现目标正在向某个非标准端口发送前 4 字节为大端长度、紧接（偏移 +4 处）协议版本号 `00 03 00 00` 与 `user\0...\0database\0` 的 TCP 报文，就能立刻识别出那是 **PostgreSQL Wire Protocol v3**（即便服务端改了默认端口 5432）。在 Wireshark 中右键该流选择 `Decode As -> PGSQL`，或直接过滤 `pgsql.query`，就能把所有明文 SQL 语句和返回行一览无余地还原出来——这也反过来说明了为什么生产环境必须强制开启 TLS（`hostssl` + `sslmode=verify-full`）。

### 3.3 进阶选修：使用 Docker 启动真实 PostgreSQL 16 本地靶场

如果你的机器已安装 Docker，只需一条命令就能在本地 `127.0.0.1` 跑起真正的 PostgreSQL 16 实例，零风险演练全部 `psql` 元命令：

```bash
# 仅绑定本机回环地址 127.0.0.1，避免把练习容器暴露到局域网
docker run --rm -d --name pg-audit-lab \
  -p 127.0.0.1:5432:5432 \
  -e POSTGRES_PASSWORD=LocalLabOnly_ChangeMe \
  -e POSTGRES_DB=audit_lab \
  postgres:16-alpine

# 直接通过容器内的 psql 客户端连入，无需在宿主机额外安装 psql
docker exec -it pg-audit-lab psql -E -U postgres -d audit_lab

# 实验结束后清理容器
docker stop pg-audit-lab
```

---

## 四、蓝队纵深防御：PostgreSQL 数据库安全加固清单

从 `sql-direct` 这类直接连库场景回到真实工程架构，如何防止数据库沦为“直通后门”？蓝队通常在 **网络隔离、认证加密、角色权限与审计监控** 四个层面同时加锁：

### 4.1 限制监听地址与强制 TLS（`postgresql.conf`）

```ini
# 仅监听本机回环或受控私网网卡，严禁在公网机器上设为 '*'
listen_addresses = '127.0.0.1'

# 强制启用 TLS 传输加密，防止链路嗅探明文 SQL 与业务数据
ssl = on
ssl_min_protocol_version = 'TLSv1.3'

# 新建/修改角色口令时默认使用 SCRAM-SHA-256 哈希，淘汰老旧 md5
password_encryption = 'scram-sha-256'

# 开启连接与断开审计日志，便于 SIEM 检测异常直连行为
log_connections = on
log_disconnections = on
```

### 4.2 精细化主机认证白名单（`pg_hba.conf`）

`pg_hba.conf` 按自上而下第一条命中的规则生效。生产环境务必彻底禁用面向 TCP 套接字的 `trust`（免密）与 `password`（明文口令），仅允许受控网段通过 `hostssl` 与 `scram-sha-256` 接入：

```text
# TYPE    DATABASE    USER          ADDRESS          METHOD
# 仅允许本机 Unix 域套接字通过操作系统 peer 身份验证管理
local     all         postgres                       peer

# 业务应用只允许来自指定内网子网、强制 TLS 且使用 SCRAM-SHA-256 认证
hostssl   audit_lab   app_service   10.24.0.0/24     scram-sha-256

# 显式拒绝其余所有网络来源连接
host      all         all           0.0.0.0/0        reject
host      all         all           ::/0             reject
```

### 4.3 最小权限角色拆分（告别应用直连 `postgres` 超级用户）

切忌把超级用户 `postgres` 写进 Web 应用配置。应为业务进程与只读审计分别创建最小权限角色：

```sql
-- 1. 创建不具备超级用户、建库与建角色权限的专用只读角色
CREATE ROLE lab_reader LOGIN PASSWORD 'Use_Long_Random_Secret_Here!'
    NOSUPERUSER NOCREATEDB NOCREATEROLE NOINHERIT;

-- 2. 回收默认的 PUBLIC 宽泛建表权限（PostgreSQL 15+ 默认已收紧，低版本需手动执行）
REVOKE CREATE ON SCHEMA public FROM PUBLIC;

-- 3. 仅授予目标库连接权、目标 Schema 使用权及特定表的只读 SELECT 权限
GRANT CONNECT ON DATABASE audit_lab TO lab_reader;
GRANT USAGE ON SCHEMA public TO lab_reader;
GRANT SELECT ON TABLE public.demo_audit_notes TO lab_reader;
```

---

## 课后动手小练习

### 练习 1：区分 `psql` 元命令与 SQL 语句的执行边界

假设你已通过 `psql` 连入一个陌生的授权测试库 `shop_db`，想在最短时间内完成以下三件事：(1) 确认当前连接的用户是否为超级用户；(2) 检查除 `public` 外是否还有隐藏的自定义 Schema 及里面的表；(3) 查看订单表 `orders` 的列名与数据类型。请分别写出对应的 `psql` 元命令，并思考为什么 `\dt` 后面**不能**跟常规 SQL 的 `WHERE` 条件。

<details><summary>点击查看参考答案与解析</summary>

1. **三步对应 `psql` 元命令**：
   - 查看当前用户及角色属性：先看提示符末尾是 `=>`（普通用户）还是 `=#`（超级用户），再用 `\conninfo` 确认当前用户名，并用 `\du <用户名>` 检查 `Attributes` 是否含 `Superuser`。
   - 检查全部 Schema 及其中的表：先执行 `\dn` 列出所有命名空间，再执行 **`\dt *.*`**（或对特定模式执行 `\dt custom_schema.*`）避免遗漏非 `public` 模式下的表。
   - 查看表结构：执行 `\d orders` 或 `\d+ orders`。

2. **为什么 `\dt` 不能接 `WHERE` 子句？**
   `\dt` 不是发给数据库引擎解析的 SQL 关键字，而是由 `psql` 客户端本地解析的快捷元命令，客户端内部把它翻译成预设好的 `pg_catalog` 查询再发给服务端。若需要自定义过滤条件（如按表名模糊搜索或排除系统模式），应直接使用标准 SQL 查询系统目录：

```sql
SELECT schemaname, tablename
FROM pg_catalog.pg_tables
WHERE schemaname NOT IN ('pg_catalog', 'information_schema')
  AND tablename LIKE '%order%';
```

</details>

### 练习 2：手工解码 Wire Protocol v3 报文头

在网络流量审计中，你捕获到一条发往 TCP 5432 端口的明文消息片段（十六进制）：
`51 00 00 00 16 53 45 4c 45 43 54 20 76 65 72 73 69 6f 6e 28 29 3b 00`
请对照第 3.1 节的帧格式，人工拆解出：消息类型（Type）、长度字段数值（Length）以及它携带的 SQL 载荷内容，并用一行 Python 验证你的判断。

<details><summary>点击查看参考答案与解析</summary>

逐段拆解如下：
1. **第 1 字节 `0x51`**：ASCII 字符 `'Q'`，代表客户端发出的 **Simple Query（简单查询）**。
2. **第 2–5 字节 `00 00 00 16`**：大端无符号整数 `0x16` = **22 字节**（含自身 4 字节长度字段，后续 SQL 载荷长度为 `22 - 4 = 18` 字节；加上首字节 `'Q'`，整帧共 23 字节）。
3. **剩余 18 字节**：17 字节 ASCII 字符串 **`SELECT version();`** 加 1 字节 `\x00` 终止符。

Python 单行验证命令：

```bash
python3 -c '
import struct
raw = bytes.fromhex("51 00 00 00 16 53 45 4c 45 43 54 20 76 65 72 73 69 6f 6e 28 29 3b 00")
m_type = chr(raw[0])
m_len = struct.unpack("!I", raw[1:5])[0]
assert len(raw[5:]) == m_len - 4
sql = raw[5:].rstrip(b"\x00").decode("utf-8")
print(f"Type={m_type!r}, Length={m_len}, SQL={sql!r}")
'
```

</details>

### 练习 3：修改本地教学脚本验证错误口令的 `'E'`（ErrorResponse）帧

在第 3.2 节的 `pg_wire_lab.py` 中，如果把客户端 `run_demo_client` 发送的密码故意改成错误值（如 `b"wrong_pass\x00"`），服务端会返回类型为 `b'E'` 的 `ErrorResponse` 消息（内含 SQLSTATE 错误码 `28P01`）。请思考客户端此时应当如何解析以 `\x00` 分隔的错误字段（`S` 严重级别、`C` SQLSTATE 代码、`M` 可读消息），并说明为什么客户端不能盲目把收到的第一帧都当成 `AuthenticationOk` 来解包。

<details><summary>点击查看参考答案与解析</summary>

在 PostgreSQL Wire Protocol v3 中，`ErrorResponse ('E')` 的载荷并非固定 4 字节整数，而是由若干个 **`1 字节字段标识 + 以 \x00 结尾的 UTF-8 字符串`** 顺序拼接、最后再以单个 `\x00` 结束的变长结构：
- `S`（Severity）：例如 `FATAL` / `ERROR`；
- `C`（Code）：标准 5 字符 SQLSTATE 错误码，其中 **`28P01`** 专指 `invalid_password`；
- `M`（Message）：人类可读的错误说明，如 `password authentication failed`。

因此，健壮的协议解析器（或逆向分析脚本）必须**先判断首字节 `m_type`**，只有在 `m_type == b'R'` 时才按 `!I` 解包 4 字节认证码；遇到 `m_type == b'E'` 时应循环切分字段直至遇到终止 `\x00`，否则对 `ErrorResponse` 硬做 `struct.unpack('!I', ...)` 会直接报错或得到无意义的乱码数值。

</details>

<!-- NEXT_STEP_NAV_START -->
---

> ⬅️ 上一课：[隐藏目录链追踪与静态资源引用审计](./08-hidden-website-directories-picoctf-2022-38-secrets.md) ｜ 📖 [本课目录](./README.md) ｜ ➡️ 下一课：[SQL 注入底层原理、SQLite 字节码编译对比与参数化防御](./10-beginner-sql-injection-picoctf-2022-49-sqlilite.md)
