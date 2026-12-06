# Web 竞态条件、状态机子状态与并发事务防御（Race conditions）

> 📍 **当前位置**：[首页](../../README.md) › [🧭 通关向导](../../LEARNING-PATH.md) › [补充支线](../README.md) › [W.5 PortSwigger Web 安全实验室（32 专题）](./README.md) › 第 30 / 32 课

> | 项目 | 内容 |
> | :--- | :--- |
> | **所属阶段** | [补充支线：Web / JavaScript 逆向方向](../README.md) |
> | **所属课程** | [W.3 PortSwigger Web Security Academy（全 32 个官网专题）](./README.md)（第 29 / 32 课） |
> | **原课程直达** | [Race conditions — PortSwigger Web Security Academy](https://portswigger.net/web-security/race-conditions) |
> | **时长 / 章节范围** | PortSwigger 官网专题（限制超额模型、隐藏多步状态机、Predict-Probe-Prove 审计方法论、多端点/单端点/部分构造与时间敏感异常、数据库事务隔离与原子防御） |
> | **前置知识** | 完成 [28 Request smuggling](./28-request-smuggling.md)，了解 HTTP/1.1 与 HTTP/2 传输层基础、关系型数据库事务（ACID）与基本后端并发模型 |
> | **资料溯源与严谨度标注** | 基于 PortSwigger Web Security Academy 官网 *Race conditions* 专题大纲与正文摘录，并结合操作系统并发理论与 SQL-92 事务隔离规范编写；原官网实验逐帧界面请对照原课程，文中本地 SQLite 并发事务对照实验已实测验证，全文采用大学计算机安全课程与后端防御工程视角 |

---

## 本节学习目标

学完本课，你将能够：

1. 从操作系统线程交错调度与状态机视角理解 **竞态条件（Race Condition）**、**TOCTOU** 与**竞态窗口（Race Window）**机理，透彻解释**限制超额（Limit Overrun）**的非原子读-改-写根因。
2. 理解**隐藏多步序列（Hidden Multi-step Sequences）**与**临时子状态（Sub-state）**模型，辨析多端点竞态、单端点竞态、会话文件锁盲区、部分构造竞态与时间敏感碰撞五大进阶类别。
3. 从 HTTP/2 多路复用同包到达与连接预热（Connection Warming）机理出发，说明为何网络抖动不能充当并发屏障，并掌握 **Predict-Probe-Prove** 三阶段审计方法论。
4. 掌握 SQL-92 四大事务隔离级别与 MVCC 机制，解释为何默认 `READ COMMITTED` 与快照读 `REPEATABLE READ` 依然无法自动阻断**丢失更新（Lost Update）**。
5. 能在本地复现并发事务对照实验，并在生产架构中正确实施**原子条件更新、悲观行级锁（`FOR UPDATE`）、乐观并发控制（OCC/CAS）、唯一约束与分布式原子幂等锁**。

---

## 核心英文术语对照表

| 英文术语 | 中文含义 | 本课核心理解 |
| :--- | :--- | :--- |
| **Race Condition** | 竞态条件 | 多执行流在缺乏互斥同步的情况下交错读写共享可变状态，导致结果依赖不可控时序的并发缺陷 |
| **Race Window** | 竞态窗口 | 共享状态处于未落库或过渡阶段、易发生并发碰撞的时间区间，往往仅有数毫秒甚至微秒级 |
| **TOCTOU** | 检查与使用偏差 | Time-of-Check to Time-of-Use，指条件校验与状态变更分属非原子步骤引发的状态漂移 |
| **Sub-state** | 临时子状态 | 单条请求在后端执行期间短暂进入并在响应前退出的中间业务状态，是隐蔽并发冲突的核心区间 |
| **Limit Overrun** | 限制超额缺陷 | 经典竞态形态，因配额校验与计数更新非原子执行，导致单次配额、余额上限或限流在并发下失效 |
| **Hidden Multi-step Sequence** | 隐藏多步序列 | 前端表现为单个接口调用，但后端内部跨越多次数据库、缓存或异步状态切换的复合执行流程 |
| **Connection Warming** | 连接预热 | 提前建立连接与触发后端连接池初始化，消除冷启动延迟对多请求并发到达时序的影响 |
| **Lost Update** | 丢失更新 | 两个并发事务读取同一旧版本数据并各自覆盖写回，导致后提交者覆盖先提交者变更的数据库异常 |
| **Transaction Isolation Level** | 事务隔离级别 | 数据库界定并发事务间可见性与锁行为的标准等级（`READ UNCOMMITTED` 至 `SERIALIZABLE`） |
| **Pessimistic Locking** | 悲观锁（`FOR UPDATE`） | 假定冲突高发，读取目标行时即施加排他锁阻塞其他写事务直至当前事务提交 |
| **Optimistic Concurrency Control** | 乐观并发控制（OCC） | 读取时不加写锁，提交时通过比对 `version` 版本号（CAS）检测是否被并发修改，冲突则重试 |
| **Idempotency Key** | 幂等键 | 标识单次业务意图的唯一凭证，配合数据库唯一约束或原子锁保证重复/并发请求仅产生一次副作用 |

---

## 一、并发执行模型、临时子状态与限制超额竞态

### 1.1 线程交错调度与共享可变状态碰撞

现代 Web 服务端普遍通过多进程 Worker（Gunicorn、PHP-FPM）、多线程池（Tomcat、Go Goroutine）或集群多副本并行响应 HTTP 请求。当多个执行流同时读写同一份**共享可变状态**（数据库记录、Redis 键值、共享 Session 或磁盘文件）且缺乏同步原语时，操作系统调度器对指令的交错执行就会破坏业务预设的不变量（Invariant）。其中最典型的结构便是 **TOCTOU（检查时与使用时偏差）**：线程 A 在时刻 $t_1$ 检查条件成立，但在 $t_2$ 完成持久化更新之前，线程 B 同样通过了检查并介入修改，这段 $t_1 \sim t_2$ 的重叠区间即为**竞态窗口（Race Window）**。

### 1.2 经典模型：限制超额竞态（Limit Overrun）与临时子状态

以 PortSwigger 教材中经典的电商一次性优惠券核销为例，后端处理逻辑常按顺序拆成三步：**① 检查（Check）**确认优惠券 `used == 0` -> **② 计算与应用（Apply）**扣减订单总价 -> **③ 持久化（Update）**将数据库置为 `used = 1`。当两条针对同一优惠券的请求几乎同时抵达不同 Worker 线程时，二者会交错进入未提交的过渡区：

```mermaid
sequenceDiagram
    participant R1 as 并发请求 1 (Worker A)
    participant R2 as 并发请求 2 (Worker B)
    participant DB as 关系型数据库 (coupons 表)

    R1->>DB: 1. SELECT used FROM coupons (读取为 0)
    R2->>DB: 2. SELECT used FROM coupons (读取仍为 0)
    Note over R1,R2: 系统进入未落库的临时子状态 (Race Window)
    R1->>R1: 3. 校验通过，计算并应用订单折扣
    R2->>R2: 4. 校验同样通过，重复应用订单折扣
    R1->>DB: 5. UPDATE coupons SET used = 1
    R2->>DB: 6. UPDATE coupons SET used = 1 (覆盖写入)
```

在有限状态机视角下，从“未使用”迁往“已核销”之间隐藏着一个短暂的**临时子状态（Sub-state）**：

```text
时间轴 t0 -------- t1 ----------------- t2 -------- t3 -------->
状态： [ 未使用 ]   |<<< 临时子状态 >>>  | [ 已核销 ] |
       (used=0)    |   (Race Window)    |  (used=1) |
请求1: --Check(0)--+----Apply折扣-------+--Update(1)-+--> 响应成功
请求2:       --Check(0)----+----Apply折扣-------+--Update(1)--> 同样放行！
```

同源缺陷广泛存在于礼品卡兑换、余额扣减、单用户投票评分以及“读计数 -> 判阈值 -> 写加一”的非原子**速率/资源限制（Rate / Resource Limits）**实现中。

### 1.3 协议层并发抵达特性：为何“毫秒窗口”绝非防御

许多工程团队曾寄希望于“竞态窗口仅几毫秒，公网抖动自然会错开请求”。但传输层物理特性早已打破这一侥幸：
1. **HTTP/2 多路复用同包到达（Single-Packet Arrival）**：HTTP/2 允许在单条 TCP 连接上用不同 Stream ID 并发传输多条逻辑请求；当多条请求的末尾数据帧被打包进**同一个 TCP 段**跨越网络时，它们承受完全相同的链路延迟，抵达服务端内核后几乎在同微秒被并行分发至工作线程，彻底抹平公网抖动。
2. **HTTP/1.1 末字节同步**：多条并行 TCP 连接先发送除末字节外的全部请求内容，待就绪后同步发出末字节，同样可将服务端触发时间差压缩至亚毫秒级。

因此，**绝不能将网络延迟或代码执行快慢当作隐性并发屏障**；正确性必须由显式同步与原子事务原语保障。

#### 研究脉络与授权实验环境并发验证工具链

在 **PortSwigger Research** 演进史上，研究员 James Kettle 于 Black Hat USA 2023 发表《*Smashing the state machine: the true potential of web race conditions*》，系统提出了基于 HTTP/2 多路复用的 **单包并发技术（Single-Packet Attack）**，使跨越公网的多条请求能在微秒级同步抵达服务端，大幅提升了窄窗口状态机竞态缺陷的可观测性与验证稳定性。围绕这一机理，PortSwigger 官网专题配套了两条标准化的**授权靶场与预发环境并发自测工具链**：

1. **Burp Repeater 请求分组验证（适用于常规 20–30 并发内的限额与状态机评估）**：
   - **`Send group in parallel`（并行分组发送）**：将多条待测请求归入同一 Tab Group 后并行触发；若目标协商为 HTTP/2，Repeater 会自动以单 TCP 包模式并发发出（`single-packet`），若仅支持 HTTP/1.1 则自动回退至末字节同步（Last-Byte Sync），是排查优惠券、库存与限流接口**限制超额（Limit Overrun）**的首选方式。
   - **`Send group in sequence (single connection)`（单连接顺序发送）**：将分组内请求沿同一条持久连接依次串行发送，既可用于**连接预热（Connection Warming）**消除首次 TLS 握手与连接池冷启动带来的耗时偏差，也可作为无并发交错时的对照组基准。
2. **Turbo Intruder `gate` 同步屏障脚本（适用于超过 20–30 并发或复杂时序对齐场景）**：
   - 当需要在授权靶场或预发环境发起更高并发或编排多端点错峰时序时，PortSwigger 的 **Turbo Intruder** 扩展提供了脚本级门控屏障：先通过 `engine.queue(req, gate='race_sync')` 将批量请求（保留尾帧/末字节）预先排入同一同步门并驻留缓冲区，待全部就绪后再调用 `engine.openGate('race_sync')` 统一开闸释放，从而以极小时间离散度复现并回归验证并发事务防护效果。

**合规边界提示**：上述工具与并发验证脚本仅限用于 PortSwigger 官方练习靶场、本地隔离容器或已获书面授权的预发测试环境，严禁对未授权线上目标发起并发测试。

> [!TIP]
> **逆向分析与动态性能剖析视角**：排查并发异常时，仅看 HTTP 返回码远远不够。可在隔离环境通过 **OpenTelemetry 分布式链路追踪（Span 微秒级时间轴）** 核对并发请求在 DB 层的重叠度；结合 PostgreSQL `pg_locks` / `pg_stat_activity` 或 MySQL `SHOW ENGINE INNODB STATUS` 观察行锁等待；并在 **Wireshark** 中检查 HTTP/2 多路 `HEADERS`/`DATA` 帧是否位于同一 TCP 序号段内，以精确测量服务端状态机的实际竞态窗口。

---

## 二、超越限制超额：隐藏多步序列与五大进阶竞态模型

### 2.1 隐藏多步序列与 Predict-Probe-Prove 审计方法论

许多表面单一的接口（如登录初始化、权限校验、异步发信）在后端实际构成了一条**隐藏多步序列（Hidden Multi-step Sequence）**。PortSwigger 总结的 **Predict-Probe-Prove** 方法论非常适合转化为安全团队的白盒/灰盒并发审计闭环：

```mermaid
flowchart LR
    P1["1. Predict 静态建模与碰撞预测"] -->|"梳理共享状态与多步状态转移"| P2["2. Probe 隔离环境基准探测"]
    P2 -->|"对比串行基准与并发时序或状态偏差"| P3["3. Prove 并发单元验证"]
    P3 -->|"固化多线程不变量测试并落实锁修复"| P4["4. Verify 回归校验"]
```

- **Predict（预测）**：审阅源码与表结构，定位所有改变安全或业务核心状态的接口，检查是否存在共享存储（DB 行、Session、缓存键）被重复读写或跨接口共享。
- **Probe（探测）**：在本地或授权测试环境中先记录串行请求的基准耗时、状态码与数据库日志，再并发触发对比是否出现耗时分化、日志异常或中间态外泄线索。
- **Prove（证实）**：用最小化线程屏障（`Barrier`）并发单测稳定复现不变量违背，随后作为 CI 回归用例验证锁修复生效。

### 2.2 五大进阶竞态模型深度拆解

| 竞态类型 | 核心触发结构与机理 | 典型业务场景 | 架构级根治思路 |
| :--- | :--- | :--- | :--- |
| **多端点竞态**（Multi-endpoint） | 两个不同路由并发读写同一业务实体；分析时需考虑**连接预热（Connection Warming）**消除首请求冷启动（TLS/连接池初始化）导致的时序偏移 | `/checkout/confirm` 校验余额与 `/cart/add` 追加商品并行，造成按旧额校验却按新明细发货 | 结账前以原子状态机（`DRAFT -> LOCKED`）冻结购物车并复制不可变订单快照；修改接口限定 `WHERE status='DRAFT'` |
| **单端点竞态**（Single-endpoint） | 向同一接口并发提交不同参数，共享状态对象被后至请求覆写造成交叉配对 | `POST /change-email` 将待确认邮箱与令牌暂存于共享 `session['pending_email']` 后异步发信，导致发给邮箱 A 的邮件夹带邮箱 B 的令牌 | 严禁在共享可变 Session 暂存并发任务上下文；为每次变更创建带独立 `token_hash` 的不可变数据库记录 |
| **会话锁机制盲区**（Session-based Locking） | 如 PHP 默认文件型 Session（`files`）调用 `session_start()` 时对单个 `sess_<ID>` 文件加 `flock` 排他锁 | 单账号并发压测看似“串行安全”，但跨账号/不同 `PHPSESSID` 并发争抢全站库存或公共优惠码时完全无锁保护 | 绝不依赖 Session 锁充当业务并发锁；跨用户共享资源必须在数据库或分布式存储层加原子约束 |
| **部分构造竞态**（Partial Construction） | 对象初始化拆为先 `INSERT`（安全字段为 `NULL`/空）再 `UPDATE` 写入令牌，两条 SQL 间暴露半初始化记录 | 注册接口分两步建档，窗口期内激活接口若未过滤 `status` 且存在空值松散比对，将误判未初始化记录 | 内存中备齐全部字段，用**单条原子 `INSERT`**（或单事务 + `NOT NULL` 约束）完整构造对象 |
| **时间敏感碰撞**（Time-sensitive） | 即使无共享数据库可变状态，若安全令牌依赖低精度时间戳（如秒级 `time()`）或同秒种子的非密码学 PRNG，同秒并发请求会产出相同令牌 | 并发触发密码重置或会话签发，两个独立用户在同一秒收到完全一致的重置令牌 | 所有安全令牌、验证码与会话 ID 一律使用操作系统熵源驱动的 **CSPRNG**（如 `crypto.randomBytes` / `secrets.token_hex`） |

> [!TIP]
> **静态代码审计（SAST）高危模式清单**：审阅后端源码时，重点扫描四类模式：① 无行锁保护的 `findById() -> if (...) -> save()` 链条；② 异步路由中两次 `await` 查询之间引用了第一次读出的局部可变值；③ ORM 中“先 `create()` 后 `update()` 补写密码/令牌”的两段式构造；④ 直接向共享 `req.session` 写入临时验证码并随后异步发信的逻辑。

---

## 三、数据库事务隔离级别与并发控制底层原理

不少开发者疑惑：“方法已经加上 `@Transactional` 或 `BEGIN ... COMMIT`，为何高并发下仍出现超卖与错账？”根因在于**数据库默认隔离级别采用 MVCC 非阻塞快照读，并不自动阻止读-改-写冲突**。

### 3.1 SQL-92 四大事务隔离级别对比

| 隔离级别 | 脏读 | 不可重复读 | 幻读 | 读-改-写丢失更新 (Lost Update) | 工程现状 |
| :--- | :---: | :---: | :---: | :---: | :--- |
| **`READ UNCOMMITTED`** | 可能 | 可能 | 可能 | 可能 | 极少用于生产 |
| **`READ COMMITTED`**（PostgreSQL/Oracle 默认） | 防护 | 可能 | 可能 | **依然可能发生** | 仅保证读已提交数据，不拦并发读写交错 |
| **`REPEATABLE READ`**（MySQL InnoDB 默认） | 防护 | 防护 | Next-Key Lock 缓解 | **快照读下依然可能发生** | MVCC 保证同事务读一致，但覆盖写仍会丢失更新 |
| **`SERIALIZABLE`** | 防护 | 防护 | 防护 | **可检测并中止冲突事务** | 高并发下序列化中止率高、吞吐大幅下降 |

### 3.2 图解默认事务下的 Lost Update 过程

以账户余额 `100` 元为例，事务 $T_1$ 与 $T_2$ 在默认 `READ COMMITTED`（或 InnoDB 快照读 `REPEATABLE READ`）下并发各扣 `30` 元：

```text
时间   事务 T1 (连接 1)                         事务 T2 (连接 2)
---------------------------------------------------------------------------------
t1     BEGIN;                                   BEGIN;
t2     SELECT balance FROM accounts WHERE id=1; -- 非阻塞快照读 -> 读到 100
t3                                              SELECT balance FROM accounts WHERE id=1;
                                                -- 同样非阻塞快照读 -> 也读到 100！
t4     [应用层计算: 100 - 30 = 70]              [应用层计算: 100 - 30 = 70]
t5     UPDATE accounts SET balance=70 WHERE id=1; (获取行排他锁 X-Lock)
t6     COMMIT;  -- 落库 70 并释放锁
t7                                              UPDATE accounts SET balance=70 WHERE id=1;
                                                -- 获取锁并以旧计算值 70 覆盖写入！
t8                                              COMMIT; -- T1 的扣款被彻底覆盖！
```

两次事务均成功提交并放行业务，账户却只扣了一次 `30` 元。因此，工程实践中不应盲目全局启用低吞吐的 `SERIALIZABLE`，而应按场景精准组合四大并发控制策略：
1. **原子条件更新（Atomic Conditional `UPDATE`）**：将条件检查与相对增减合并为单条 SQL（如 `SET balance = balance - 30 WHERE id = 1 AND balance >= 30`）并严格校验 `rowcount == 1`，性能最高。
2. **悲观行级锁（`SELECT ... FOR UPDATE`）**：适用于跨多表复杂事务；在读取时即施加排他锁，强制排队读取最新提交值，需**按主键升序统一加锁防死锁**。
3. **乐观并发控制（OCC / `version` CAS）**：适合读多写少场景，读取时不加写锁，更新时校验 `WHERE id = ? AND version = ?` 并将 `version + 1`，冲突时执行有界重试。
4. **数据库 `UNIQUE` 约束 + 分布式幂等锁**：唯一索引是防止重复记录不可突破的底层底线，配合 `Idempotency-Key` 与 Redis Lua 原子锁应对跨节点并发与网络重试。

---

## 四、本地实操实验：并发事务审计与原子防御对照验证

以下零外部依赖的本地 Python + SQLite（WAL 模式）实验脚本完全在系统临时目录中运行，利用 `threading.Barrier` 精确对齐 8 个并发工作线程，直观对比**缺陷模型（Check-Then-Act）**、**防御方案 A（原子条件更新 + `UNIQUE` 约束）**与**防御方案 B（乐观锁 CAS 版本号）**的实际执行结果。

将代码保存为 `race_concurrency_lab.py` 并执行 `python3 race_concurrency_lab.py`：

```python
import contextlib
import os
import sqlite3
import tempfile
import threading
import time

DB_PATH = os.path.join(tempfile.gettempdir(), "race_edu_lab.db")


def cleanup_db() -> None:
    """清理临时数据库及其 WAL/SHM 辅助文件"""
    for sfx in ("", "-wal", "-shm"):
        if os.path.exists(DB_PATH + sfx):
            os.remove(DB_PATH + sfx)


@contextlib.contextmanager
def open_db():
    """为每个工作线程建立独立连接并在退出时自动提交与关闭连接"""
    conn = sqlite3.connect(DB_PATH, timeout=10.0)
    conn.execute("PRAGMA busy_timeout = 10000;")  # 写锁争用时等待最多 10 秒
    try:
        yield conn
        conn.commit()
    except Exception:
        conn.rollback()
        raise
    finally:
        conn.close()


def init_db() -> None:
    """初始化优惠券、账户与核销流水表（开启 WAL 模式支持并发读写）"""
    cleanup_db()
    with open_db() as conn:
        conn.execute("PRAGMA journal_mode=WAL;")
        conn.executescript(
            """
            CREATE TABLE coupons (code TEXT PRIMARY KEY, used INTEGER NOT NULL DEFAULT 0);
            INSERT INTO coupons VALUES ('WELCOME20', 0);

            CREATE TABLE accounts (
                id INTEGER PRIMARY KEY,
                balance INTEGER NOT NULL CHECK (balance >= 0),
                version INTEGER NOT NULL DEFAULT 1
            );
            INSERT INTO accounts VALUES (1, 100, 1);

            CREATE TABLE redemptions (
                id INTEGER PRIMARY KEY AUTOINCREMENT,
                user_id INTEGER NOT NULL,
                coupon_code TEXT NOT NULL,
                UNIQUE(user_id, coupon_code)  -- 数据库层唯一约束兜底防重复核销
            );
            """
        )


def run_parallel(worker_fn, workers: int = 8) -> int:
    """使用线程屏障同步启动并发线程，统计成功放行的次数"""
    barrier = threading.Barrier(workers)
    ok_count = [0]
    mu = threading.Lock()

    def wrapped() -> None:
        if worker_fn(barrier):
            with mu:
                ok_count[0] += 1

    threads = [threading.Thread(target=wrapped) for _ in range(workers)]
    for t in threads:
        t.start()
    for t in threads:
        t.join()
    return ok_count[0]


def exp1_vulnerable() -> None:
    """实验 1：缺陷模型 —— 非原子 Check-Then-Act 导致超额核销与丢失更新"""
    init_db()

    def coupon_vuln(barrier: threading.Barrier) -> bool:
        with open_db() as conn:
            # Check：普通快照读，未加排他锁
            used = conn.execute("SELECT used FROM coupons WHERE code='WELCOME20'").fetchone()[0]
            barrier.wait()  # 模拟 8 个请求同时进入临时子状态窗口
            if used == 0:
                time.sleep(0.01)  # 模拟业务计算耗时
                conn.execute("UPDATE coupons SET used=1 WHERE code='WELCOME20'")
                return True
            return False

    def withdraw_vuln(barrier: threading.Barrier) -> bool:
        with open_db() as conn:
            bal = conn.execute("SELECT balance FROM accounts WHERE id=1").fetchone()[0]
            barrier.wait()
            if bal >= 30:
                time.sleep(0.01)
                # Act：基于过期快照覆盖写回，触发 Lost Update
                conn.execute("UPDATE accounts SET balance=? WHERE id=1", (bal - 30,))
                return True
            return False

    c_ok = run_parallel(coupon_vuln)
    w_ok = run_parallel(withdraw_vuln)
    with open_db() as conn:
        final_bal = conn.execute("SELECT balance FROM accounts WHERE id=1").fetchone()[0]
    diff = (100 - w_ok * 30) - final_bal
    print(f"[实验 1 缺陷模型] 优惠券放行: {c_ok}/1 | 扣款放行: {w_ok}/3 | 账面余额: {final_bal}元 | 错账差额: {diff}元")


def exp2_atomic_update() -> None:
    """实验 2：防御方案 A —— 原子条件 UPDATE + rowcount 校验 + UNIQUE 约束"""
    init_db()

    def coupon_safe(barrier: threading.Barrier) -> bool:
        with open_db() as conn:
            barrier.wait()
            # Check 与 Act 合并为单条原子写语句，仅抢先持锁者 rowcount == 1
            cur = conn.execute("UPDATE coupons SET used=1 WHERE code='WELCOME20' AND used=0")
            if cur.rowcount == 1:
                conn.execute("INSERT INTO redemptions(user_id, coupon_code) VALUES (1001, 'WELCOME20')")
                return True
            return False

    def withdraw_safe(barrier: threading.Barrier) -> bool:
        with open_db() as conn:
            barrier.wait()
            # 在数据库引擎写锁内基于最新提交值完成条件判断与相对扣减
            cur = conn.execute("UPDATE accounts SET balance=balance-30 WHERE id=1 AND balance>=30")
            return cur.rowcount == 1

    c_ok = run_parallel(coupon_safe)
    w_ok = run_parallel(withdraw_safe)
    with open_db() as conn:
        final_bal = conn.execute("SELECT balance FROM accounts WHERE id=1").fetchone()[0]
    assert c_ok == 1 and w_ok == 3 and final_bal == 10
    print(f"[实验 2 原子更新] 优惠券放行: {c_ok}/1 | 扣款放行: {w_ok}/3 | 账面余额: {final_bal}元 | 不变量校验: PASS")


def exp3_optimistic_cas() -> None:
    """实验 3：防御方案 B —— 乐观并发控制 (OCC / version 版本号 CAS + 有界重试)"""
    init_db()
    retries = [0]
    mu = threading.Lock()

    def withdraw_occ(barrier: threading.Barrier) -> bool:
        with open_db() as conn:
            barrier.wait()
            for _ in range(10):  # 有界重试防活锁
                bal, ver = conn.execute("SELECT balance, version FROM accounts WHERE id=1").fetchone()
                if bal < 30:
                    return False
                # CAS 条件提交：仅当版本号仍等于 ver 时更新并递增版本号
                cur = conn.execute(
                    "UPDATE accounts SET balance=?, version=version+1 WHERE id=1 AND version=?",
                    (bal - 30, ver),
                )
                conn.commit()
                if cur.rowcount == 1:
                    return True
                with mu:
                    retries[0] += 1  # 版本冲突，丢弃过期快照并重新读取
            return False

    w_ok = run_parallel(withdraw_occ)
    with open_db() as conn:
        bal, ver = conn.execute("SELECT balance, version FROM accounts WHERE id=1").fetchone()
    assert w_ok == 3 and bal == 10 and ver == 4
    print(f"[实验 3 乐观锁CAS] 扣款放行: {w_ok}/3 | 账面余额: {bal}元 | 版本: v{ver} | 冲突重试: {retries[0]}次 | 校验: PASS")


if __name__ == "__main__":
    try:
        exp1_vulnerable()
        exp2_atomic_update()
        exp3_optimistic_cas()
    finally:
        cleanup_db()
```

### 实测运行输出与现象解析

```text
[实验 1 缺陷模型] 优惠券放行: 8/1 | 扣款放行: 8/3 | 账面余额: 70元 | 错账差额: -210元
[实验 2 原子更新] 优惠券放行: 1/1 | 扣款放行: 3/3 | 账面余额: 10元 | 不变量校验: PASS
[实验 3 乐观锁CAS] 扣款放行: 3/3 | 账面余额: 10元 | 版本: v4 | 冲突重试: 8次 | 校验: PASS
```

可以看到：实验 1 中表结构即使加了 `CHECK (balance >= 0)` 约束仍毫无预警——因为 8 个线程基于旧快照 `100` 反复把 `70` 覆写进数据库，导致放行价值 `240` 元的 8 笔扣款却仅实扣 `30` 元（错账 `-210` 元）；而在实验 2 与实验 3 中，原子条件更新与 CAS 乐观锁在任意线程调度下均严格守住“初始余额 - 成功次数 × 30 == 最终余额”的不变量（实验 3 的冲突重试次数会随调度略有浮动，但最终结果确定一致）。

---

## 五、Web 架构师纵深防御与生产环境安全编程实践

### 5.1 悲观行级锁（`SELECT ... FOR UPDATE`）与防死锁规范

面对跨表多行联动事务（如双向账户转账 + 记账流水），应使用 `SELECT ... FOR UPDATE` 悲观行锁，并强制**按主键升序统一加锁顺序**，从操作系统死锁四条件中彻底打破“循环等待”：

```python
# PostgreSQL 生产级防死锁悲观行锁转账参考实现（Python DB-API 风格）
def transfer_funds_safely(conn, from_id: int, to_id: int, amount: int, idem_key: str) -> None:
    if amount <= 0 or from_id == to_id:
        raise ValueError("金额必须为正且收付账户不能相同")

    # 按主键升序锁定两行，彻底消除双向并发转账的循环等待死锁
    first_id, second_id = sorted((from_id, to_id))

    with conn.cursor() as cur:
        cur.execute("SET LOCAL lock_timeout = '3s'")  # 锁超时兜底，防连接池耗尽

        # 1. 幂等流水抢占：依赖 UNIQUE(idempotency_key) 阻断超时重试与并发重放
        cur.execute(
            "INSERT INTO transfer_ledger (idempotency_key, from_id, to_id, amount, status) "
            "VALUES (%s, %s, %s, %s, 'PENDING') ON CONFLICT (idempotency_key) DO NOTHING",
            (idem_key, from_id, to_id, amount),
        )
        if cur.rowcount == 0:
            conn.rollback()
            return

        # 2. 按确定顺序加行级排他锁，核验收付双方账户均存在后再读取最新已提交余额
        cur.execute(
            "SELECT id, balance FROM accounts WHERE id IN (%s, %s) ORDER BY id ASC FOR UPDATE",
            (first_id, second_id),
        )
        rows = dict(cur.fetchall())
        if from_id not in rows or to_id not in rows:
            conn.rollback()
            raise ValueError("收款或付款账户不存在")
        if rows[from_id] < amount:
            conn.rollback()
            raise ValueError("源账户余额不足")

        # 3. 锁保护下执行相对扣减，并核验每条更新均恰好命中 1 行以防资金静默丢失
        cur.execute("UPDATE accounts SET balance = balance - %s WHERE id = %s", (amount, from_id))
        if cur.rowcount != 1:
            conn.rollback()
            raise RuntimeError("付款账户扣款行校验失败")
        cur.execute("UPDATE accounts SET balance = balance + %s WHERE id = %s", (amount, to_id))
        if cur.rowcount != 1:
            conn.rollback()
            raise RuntimeError("收款账户入账行校验失败")
        cur.execute(
            "UPDATE transfer_ledger SET status = 'COMPLETED' WHERE idempotency_key = %s",
            (idem_key,),
        )
    conn.commit()
```

### 5.2 分布式原子锁与 CSPRNG 消除时间敏感碰撞

在分布式集群缓存层，**严禁将 Redis 加锁写成 `GET` + `SET` 两步**，必须使用 `SET key token NX PX ttl` 原子抢占，并通过 Redis 单线程执行的 **Lua 脚本**核对归属令牌后再安全释放；同时，安全令牌必须由密码学安全随机数生成器（CSPRNG）产生：

```javascript
// Node.js 分布式原子锁（Redis Lua）与 CSPRNG 令牌生成参考实现
const crypto = require("crypto");

// Lua 脚本原子校验锁归属后释放，避免节点超时恢复后误删其他节点持有的新锁
const RELEASE_LOCK_LUA = `
if redis.call("get", KEYS[1]) == ARGV[1] then
    return redis.call("del", KEYS[1])
else
    return 0
end
`;

function generateSecureToken() {
  // 256-bit 密码学安全随机熵，彻底杜绝同秒时间戳/PRNG 并发碰撞
  return crypto.randomBytes(32).toString("hex");
}

async function runWithDistributedLock(redis, resourceKey, ttlMs, fn) {
  const lockKey = `lock:${resourceKey}`;
  const ownerToken = generateSecureToken();
  // NX 保证互斥，PX 设置毫秒级过期防宕机产生永久死锁
  const ok = await redis.set(lockKey, ownerToken, "PX", ttlMs, "NX");
  if (ok !== "OK") {
    throw new Error("资源正在并发处理中，请稍后重试");
  }
  try {
    return await fn();
  } finally {
    await redis.eval(RELEASE_LOCK_LUA, 1, lockKey, ownerToken);
  }
}
```

### 5.3 工程落地纵深清单

1. **锁外执行外部 I/O**：严禁在持有数据库行锁或事务期间调用支付网关、邮件或短信接口，应采用**事务性发件箱（Transactional Outbox）**在提交后异步派发。
2. **CI 集成不变量并发测试**：对核心账务、库存与状态机服务，将类似第四节的 `Barrier` 多线程断言纳入持续集成流水线。
3. **单步构造与约束兜底**：杜绝先 `INSERT` 后 `UPDATE` 补填安全字段；在数据库 Schema 中强制配置 `NOT NULL`、`CHECK` 与联合 `UNIQUE` 索引。

> [!WARNING]
> **常见并发防御误区与避坑指南**：
> - **误区一：将前端按钮置灰或防抖（Debounce）当作并发防护**——UI 控制仅防误触，无法约束并行协议请求与弱网自动重试，防御必须下沉至服务端与数据库层。
> - **误区二：在多进程/多节点集群中使用进程内锁（如 Python `threading.Lock` / Java `synchronized`）**——进程内锁仅对单进程内线程生效，在 Gunicorn 多 Worker 或 Kubernetes 多 Pod 架构下完全失效。
> - **误区三：释放分布式锁时直接执行无条件 `DEL`**——若持有者因 GC 停顿超期导致锁自动失效并被他节点重新获取，无条件 `DEL` 会误删新持有者的锁；必须使用上述 Lua 原子比对归属令牌后再释放。

---

## 课后动手小练习

### 练习 1：代码审计与默认事务隔离分析

某积分兑换服务运行在 PostgreSQL（默认 `READ COMMITTED`）上，核心代码如下：

```python
def redeem_points(conn, user_id: int, cost: int) -> bool:
    with conn.cursor() as cur:
        cur.execute("BEGIN")
        cur.execute("SELECT points FROM users WHERE id = %s", (user_id,))
        points = cur.fetchone()[0]
        if points < cost:
            cur.execute("ROLLBACK")
            return False
        cur.execute("UPDATE users SET points = %s WHERE id = %s", (points - cost, user_id))
        cur.execute("INSERT INTO gift_orders (user_id, cost) VALUES (%s, %s)", (user_id, cost))
        cur.execute("COMMIT")
        return True
```

1. 为何尽管代码包裹了 `BEGIN ... COMMIT`，并发调用依然会产生积分错账与重复发货？
2. 请分别写出**原子条件更新**与**悲观行级锁**两种 SQL 修复方案。

<details>
<summary>点击查看参考答案与解析</summary>

1. **缺陷根因**：PostgreSQL 默认处于 **`READ COMMITTED`** 隔离级别，普通 `SELECT` 为非阻塞快照读、不施加行排他锁。两个并发事务会同时读到相同旧积分（如 `100`），各自在内存中算出 `100 - 80 = 20` 后依次覆写并各自插入订单，引发**丢失更新（Lost Update）与限制超额（Limit Overrun）**。
2. **修复方案**：
   - **方案 A（原子条件更新，推荐）**：
     ```sql
     UPDATE users SET points = points - %s WHERE id = %s AND points >= %s;
     -- 仅当 cur.rowcount == 1 时继续 INSERT INTO gift_orders 并 COMMIT，否则 ROLLBACK
     ```
   - **方案 B（悲观行级锁）**：
     ```sql
     SELECT points FROM users WHERE id = %s FOR UPDATE;
     -- 校验 points >= cost 后执行 UPDATE users SET points = points - %s WHERE id = %s
     ```

</details>

### 练习 2：架构诊断——会话锁盲区与单端点状态覆写

评审以下两项现有实现，分别指出其竞态模型、原理缺陷与整改方案：
- **设计 A**：PHP 抽奖接口使用默认文件型 Session，先 `SELECT remain FROM prizes WHERE id=1`，大于 0 则发奖并 `UPDATE remain = remain - 1`。开发用单一账号并发测试 20 次未超发，认为接口安全。
- **设计 B**：Node.js 修改邮箱接口将新邮箱与验证码暂存于 `req.session.pendingEmail` / `req.session.code`，再异步向 `req.body.email` 发送 `req.session.code`。

<details>
<summary>点击查看参考答案与解析</summary>

- **设计 A（Session 锁盲区掩盖全局限制超额）**：PHP 默认文件型 Session 会对同一 `PHPSESSID` 文件加 `flock` 独占锁，导致**单账号**压测被迫串行而掩盖缺陷；但在生产环境中，多个不同账号（不同 `PHPSESSID`）并发争抢同一 `prizes.id=1` 记录时互不阻塞，必然触发超发。**整改**：改用数据库原子条件更新 `UPDATE prizes SET remain = remain - 1 WHERE id = 1 AND remain > 0` 并校验 `affected_rows == 1`，辅以 `UNIQUE(user_id, campaign_id)` 约束。
- **设计 B（单端点竞态与共享会话覆写）**：同一用户并发提交两个不同邮箱参数时，共享 `req.session` 字段会被后到达请求覆盖，导致发往邮箱 A 的异步邮件读取并夹带了绑定给邮箱 B 的验证码。**整改**：弃用共享 Session 暂存临时凭证，为每次变更请求生成以 `token_hash` 为主键的独立不可变数据库记录，发信逻辑仅读取当次局部不可变对象，验证消费后原子作废。

</details>

### 练习 3：多行事务防死锁与幂等设计

清结算系统支持任意两账户双向实时转账，同时弱网下客户端会对超时请求自动重试。请回答：
1. 若事务 1 先锁账户 101 再锁 205，事务 2 同时先锁 205 再锁 101，会发生什么异常？如何低成本根除？
2. 已有 `SELECT ... FOR UPDATE` 串行保护，为何仍需引入 `Idempotency-Key`？

<details>
<summary>点击查看参考答案与解析</summary>

1. **死锁与根除**：两事务互相持有对方等待的行锁，形成**循环等待死锁（Deadlock）**，数据库死锁检测器将被迫强制中止一方事务。**根除方案**：所有多行加锁事务统一按账户主键升序排序（`sorted((from_id, to_id))`）并使用 `ORDER BY id ASC FOR UPDATE` 按序加锁，彻底打破循环等待条件。
2. **引入幂等键的必要性**：`FOR UPDATE` 仅能保证并发事务串行执行，无法识别“两笔独立转账”与“同一笔转账因响应超时触发的重试”。引入业务唯一 `Idempotency-Key` 并在同一事务内通过带 `UNIQUE(idempotency_key)` 约束的流水表先抢占记录，可将网络层的“至少一次”投递转化为账务层的“精确一次”语义。

</details>

<!-- NEXT_STEP_NAV_START -->
---

> ⬅️ 上一课：[HTTP 请求走私、帧边界一致性与协议降级防御](./28-request-smuggling.md) ｜ 📖 [本课目录](./README.md) ｜ ➡️ 下一课：[Web 大语言模型安全与集成防御架构](./31-llm-attacks.md)
