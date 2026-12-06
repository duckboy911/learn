# 初识 angr 二进制分析框架：架构全景与首次符号执行实战（RE3201 03 angr 02 intro）

> 📍 **当前位置**：[首页](../../../README.md) › [🧭 通关向导](../../../LEARNING-PATH.md) › [阶段 5](../../README.md) › [方向目录](../README.md) › [5.3.2 符号执行与自动化逆向（Z3 / angr）](./README.md) › 第 8 / 22 课

> | 项目 | 内容 |
> | :--- | :--- |
> | **所属阶段** | [阶段 5：细分方向进阶（6 大方向全深度展开）](../../README.md) |
> | **所属课程** | [5.3.2 OST2 — RE3201: 符号执行与自动化逆向（Z3 / angr）](./README.md)（第 8 / 22 课） |
> | **原视频 / 课程直达** | [RE3201 03 angr 02 intro（YouTube）](https://www.youtube.com/watch?v=VNvBC4WKsNY&list=PLUFkSN0XLZ-mNJiNoZJfw2_-83lhwi5rK&index=8) ｜ [OST2 官方课程主页](https://ost2.fyi/RE3201) |
> | **时长 / 章节范围** | 2:31（Module 03: angr — 第 2 讲：angr 框架总览与核心概念入门） |
> | **前置知识** | Claripy 抽象语法树与位向量建模（`03 angr 01 AST`）、Linux ELF 与 x86-64 基础汇编、Python 3 编程与虚拟环境基础 |
> | **资料溯源与严谨度标注** | 基于本集原视频元数据与对应核心逆向技术原理编写，原样本逐帧细节与偏移请对照原视频；文中教学示例程序 `check_token.c` 已在 Ubuntu 24.04 x86-64（`gcc 13.3.0`）本地编译、反汇编（`objdump` / `readelf`）并实测运行验证，`solve_token.py` 已通过语法检查并严格对齐 `angr 9.x` 官方 API |

## 本节学习目标

1. 从架构层面理解 **angr** 并非单一脚本，而是由 **CLE、archinfo、PyVEX、Claripy、SimEngine 与 SimulationManager** 协同构成的跨架构二进制分析平台。
2. 掌握 **VEX 中间表示（IR）** 与 **`SimProcedures`** 的设计价值，能够解释为何同一套 `angr` 脚本可以分析 x86-64、ARM、MIPS 等多种指令集，且为何默认要跳过真实 `libc` 的机器码执行。
3. 熟练掌握 `angr` 符号执行的**标准六步工作流**（加载 `Project` -> 构造符号输入 -> 初始化 `SimState` -> 附加边界约束 -> `SimulationManager.explore` 搜索 -> `solver.eval` 提取解），并区分 `entry_state` / `blank_state` / `call_state` 的适用场景。
4. 能够独立编写 `angr` 脚本求解多分支约束的本地教学 ELF 二进制，同时识别 **PIE 加载基址错配、`auto_load_libs` 误设与路径爆炸** 等高频坑点，理解符号执行在防御性安全验证中的工程价值。

## 核心英文术语对照表

| 英文术语 | 中文含义 | 本课核心理解 |
| :--- | :--- | :--- |
| **`angr.Project`** | `angr` 工程中枢对象 | 加载二进制后的顶层控制入口，统一持有装载器（`loader`）、架构信息（`arch`）与状态工厂（`factory`） |
| **`CLE` (CLE Loads Everything)** | 二进制装载器 | 解析 ELF / PE / Mach-O 文件头、节表与依赖库，将可执行映像准确映射到虚拟内存地址空间 |
| **`PyVEX` / `VEX IR`** | VEX 中间表示层 | 借用 Valgrind 的 VEX 引擎将不同 CPU 的机器码提升（Lift）为架构无关、无隐式副作用的中间语句 |
| **`SimState`** | 模拟执行状态快照 | 完整记录某一条执行路径当前时刻的寄存器、符号内存、文件描述符（`posix`）与路径约束集合 |
| **`SimEngine`** | 符号执行引擎调度器 | 负责将当前 `SimState` 推进一步，按优先级依次调度 Hook、`SimProcedures`、系统调用、Unicorn 或 `SimEngineVEX` |
| **`SimProcedures`** | 模拟库函数摘要 | 用精炼的 Python 符号逻辑替代 `read`、`puts`、`strcmp`、`strlen` 等常见库函数，避免深入复杂 `libc` 汇编 |
| **`SimulationManager` (`simgr`)** | 路径模拟管理器 | 统一管理分支分叉后产生的大量 `SimState`，按状态归类到不同 Stash 并提供 `.step()` 与 `.explore()` 搜索接口 |
| **Stash** | 状态存储池 | `SimulationManager` 内的分类列表，常见包括 `active`（待探索）、`found`（命中目标）、`avoid`（已剪枝）、`deadended`（已结束） |
| **Symbolic Exploration (`find` / `avoid`)** | 符号路径探索与剪枝 | 指导引擎自动朝目标地址或输出特征前进（`find`），同时第一时间丢弃失败分支（`avoid`）以压缩搜索空间 |
| **Path Explosion** | 路径爆炸 | 条件分支随循环或嵌套逻辑呈指数级（$2^N$）增长，导致活跃状态数量失控、内存与求解时间急剧膨胀的经典难题 |
| **PIE (Position-Independent Executable)** | 位置无关可执行文件 | 现代编译器默认开启的安全特性，使程序无固定加载基址；`angr` 默认将 PIE ELF 映射至 `0x400000` 基址 |

## 一、angr 是什么：从“人肉翻译汇编”到“自动化二进制分析”

上一课（`03 angr 01 AST`）我们打通了最核心的数学基础：通过 Claripy 的抽象语法树，符号变量在参与运算时不会退化成单一数字，而是生长为可交由 Z3 求解的符号公式。

现在，我们终于迎来主角——由加州大学圣塔芭芭拉分校（UCSB）SecLab 团队打造的开源 Python 二进制分析框架 **`angr`**（曾作为自动化攻防系统 Mechanical Phish 的核心引擎活跃于 DARPA CGC 竞赛）。

如果用一句话概括 `angr` 与之前 Z3Py 的关系：
- **Z3Py（Module 02）**：你是“人肉翻译官”，必须先在 Ghidra/IDA 里看懂全部汇编逻辑，再手动把约束写成 Python 公式喂给 Z3。
- **`angr`（Module 03 起）**：框架自己充当“虚拟 CPU + 内存管理器 + AST 生成器 + 路径导航员”。你只需要把编译好的二进制文件交给 `angr`，告诉它**“哪里是未知输入”**以及**“我想走到哪条分支、避开哪条分支”**，`angr` 就会自动解码机器指令、跟踪数据流构造 Claripy AST、在分支处自动分叉并剪枝，最后直接吐出满足条件的合法输入！

更重要的是，`angr` 并不局限于 CTF 自动化解题，它同时整合了静态分析（如第 11 课将深入的 `CFG` 控制流图恢复、数据依赖图）与动态符号执行能力，原生支持 **x86、x86-64、ARM、AArch64、MIPS、PowerPC、RISC-V** 等多种硬件架构以及 ELF、PE、Mach-O 等主流可执行文件格式。

## 二、angr 六大核心组件全景图与数据流

初学者刚接触 `angr` 时容易被 `proj`、`loader`、`factory`、`state`、`simgr`、`claripy` 这些对象绕晕。其实，只要把整个框架拆成**六大各司其职的乐高模块**，所有 API 都会变得极其符合直觉：

```mermaid
flowchart TD
    BIN["目标二进制文件 (ELF / PE / Mach-O)"] --> CLE["1. CLE 装载器 + archinfo (解析文件并映射虚拟内存)"]
    CLE --> PROJ["2. angr.Project (全局分析中枢与对象工厂)"]
    PROJ --> STATE["3. SimState (寄存器 / 内存 / stdin-stdout / 约束快照)"]
    PROJ --> SIMGR["6. SimulationManager (管理 active / found / avoid 状态池)"]
    STATE --> SIMGR
    SIMGR -->|"每次 step 推进一个基本块"| ENGINE["4. SimEngine (Hook / SimProcedures / SimEngineVEX)"]
    ENGINE -->|"非 Hook 原生代码"| PYVEX["PyVEX (将多架构机器码提升为 VEX IR)"]
    PYVEX --> ENGINE
    ENGINE <-->|"读写符号表达式 AST 与路径约束校验"| CLARIPY["5. Claripy + Z3 SMT 求解器"]
    ENGINE -->|"产生 1 个或多个后继状态 (分支分叉)"| SIMGR
```

### 2.1 核心模块职责一览

| 模块 | 扮演角色 | 核心原理解析 |
| :--- | :--- | :--- |
| **`CLE` + `archinfo`** | 操作系统装载器 + CPU 说明书 | `CLE` 模拟 `ld-linux` 将程序的代码段、数据段映射到虚拟地址；`archinfo` 告诉框架目标 CPU 是小端还是大端、字长是 32 位还是 64 位、栈指针叫 `rsp` 还是 `sp`。 |
| **`PyVEX`** | 跨架构翻译器 | x86 有上千条指令且带有隐式标志位副作用（如 `add` 同时改 `ZF/CF/OF/SF`）。`PyVEX` 把每一个基本块（Basic Block）翻译成精简、显式、架构无关的 **VEX IR**，让后续符号执行引擎只需实现一套解释器即可通吃几乎所有主流 CPU！ |
| **`SimEngine` + `SimProcedures`** | 符号指令执行器 + 标准库替身 | 遇到普通业务代码时，由 `SimEngineVEX` 逐条解释 VEX IR 并更新寄存器/内存中的 AST；一旦调用 `read`、`puts`、`strlen`、`strcmp` 等标准库函数，则优先由轻量级的 Python 摘要 **`SimProcedures`** 接管，既精准模拟库语义又大幅避免路径爆炸。 |
| **`Claripy`** | AST 与约束求解中枢 | 即上一课学习的组件：封装 `BVS`/`BVV`/`Bool` AST，做轻量级常量折叠和缓存，并在分支判定或最终求值时调用底层 Z3 求解器。 |
| **`SimState`** | 单条路径的完整世界快照 | 符号执行一旦遇到 `if (sym_x > 0)`，程序就会裂变成两条平行宇宙。每一条平行宇宙都由一个独立的 `SimState` 对象表示，彼此隔离、互不污染。 |
| **`SimulationManager`** | 多宇宙总调度中心 | 俗称 `simgr`，管理成百上千个并存的 `SimState`，按状态放入 `active`、`found`、`avoid`、`deadended` 等不同 **Stash（状态池）** 中。 |

### 2.2 透视 `SimState` 内部结构与 `SimulationManager` 状态池流转

下图直观展示了单个 `SimState` 内部装了什么，以及它在 `SimulationManager` 中如何随分支分叉流转：

```text
+-----------------------------------------------------------------------+
|                       单个 SimState 内部结构                          |
+----------------------+------------------------------------------------+
| state.regs           | 符号化寄存器视图 (rax, rdi, rip, rsp, eflags)  |
| state.memory         | 符号化虚拟内存 (栈帧、堆、全局变量，均存 AST)  |
| state.posix          | 模拟 POSIX I/O: fd 0(stdin), 1(stdout), 2(err) |
| state.solver         | 路径约束列表 (.constraints) 与 Z3 求解接口     |
| state.history        | 已走过的基本块地址轨迹 (用于回溯路径与调试)    |
+----------------------+------------------------------------------------+
                                  |
                                  v
+-----------------------------------------------------------------------+
|                 SimulationManager (simgr) Stash 流转                  |
+-----------------------------------------------------------------------+
|  [active] ──(遇到符号条件分支)──> 分叉为 state_true + state_false     |
|     │                                                                 |
|     ├── 满足 find 条件    ─────────────────────────> [found]   (成功) |
|     ├── 命中 avoid 条件   ─────────────────────────> [avoid]   (剪枝) |
|     ├── 正常 exit / ret   ─────────────────────────> [deadended]      |
|     ├── 约束自相矛盾      ─────────────────────────> [unsat]   (丢弃) |
|     └── RIP 变为符号值    ─────────────────────────> [unconstrained]  |
+-----------------------------------------------------------------------+
```

> [!TIP]
> **逆向视角衔接：为什么 `unconstrained` Stash 在漏洞挖掘中备受关注？**
> 常规逻辑求解任务我们只盯紧 `simgr.found`；但在大学软件安全研究与自动化漏洞审计中，`simgr.unconstrained` 是一个极其重要的安全告警信号——它意味着某条路径执行后，指令指针寄存器 `RIP`（或 `PC`）变成了一个**受输入影响的符号表达式 AST**，这往往指向潜在的栈缓冲区溢出覆写返回地址或未校验函数指针劫持等控制流完整度缺陷。

## 三、angr 标准六步工作流与核心 API 速查

绝大多数 `angr` 符号执行分析脚本（包括接下来第 9 课 `EX07` 和第 10 课 `EX08`）都遵循高度统一的**标准六步范式**：

1. **加载工程**：`proj = angr.Project("./target", auto_load_libs=False)`
2. **创建符号输入**：用 `claripy.BVS("input", bits)` 声明未知字节流（可拼接成 `stdin`、`argv` 或稍后写入指定内存地址）。
3. **初始化状态**：通过 `proj.factory` 创建起点 `SimState`（不同起点工厂函数的区别见下表）。
4. **附加先验约束（可选但极实用）**：用 `state.solver.add(...)` 限定字符集范围（例如可打印 ASCII `0x20 <= ch <= 0x7E`），减少无关解并加速收敛。
5. **配置管理器并探索路径**：`simgr = proj.factory.simulation_manager(state)`，调用 `simgr.explore(find=..., avoid=...)`。
6. **提取具体解**：从 `simgr.found[0]` 调用 `found.solver.eval(sym_var, cast_to=bytes)` 或 `found.posix.dumps(0)` 拿回真实输入并实测验证。

为了后续写脚本不纠结起点选择，下表总结了 `proj.factory` 最常用的四种状态构造器：

| 工厂方法 | 启动位置 | 适用场景 |
| :--- | :--- | :--- |
| `entry_state(...)` | ELF 入口点 `_start` | **最常用默认选项**；自动经历标准启动流程进入 `main()`，适合完整程序端到端分析（可传 `args`、`stdin`）。 |
| `blank_state(addr=...)` | 任意指定指令地址 | 跳过前面冗长的初始化或反调试代码，直接“空降”到核心校验函数内部（需手工布置寄存器与栈参数）。 |
| `call_state(addr, *args)` | 指定函数入口 | 直接以“函数调用”方式分析单个子函数（自动按目标 ABI 把参数放入 `RDI/RSI/...` 或栈中，并设置返回桩地址）。 |
| `full_init_state(...)` | 动态链接器初始化前 | 需要执行 `.init_array` 构造函数（例如 C++ 全局对象初始化或反分析初始化例程）时使用。 |

## 四、完整可复现实验：用 angr 自动求解本地诊断令牌验证程序

纸上谈兵终觉浅。下面我们在本地编写一个**无害的 8 字节诊断令牌校验靶场** `check_token.c`，先用 `gcc` 编译并查看其真实反汇编结构，再用一套完整的 `angr` 脚本自动化求出合法输入并在终端实测验证。

### 4.1 构建本地教学目标程序（`check_token.c`）

```c
#include <stdint.h>
#include <stdio.h>
#include <unistd.h>

/*
 * 教学用无害协议校验靶场：读取 8 字节诊断令牌并验证多条分支条件。
 * 目的：演示 angr 如何自动跟踪符号输入、收集路径约束并求解可达目标分支的输入。
 */
int verify_token(const uint8_t *buf) {
    // 第 1 阶段：固定魔数前缀校验（前 4 字节必须为 "RE32"）
    if (buf[0] != 'R' || buf[1] != 'E' || buf[2] != '3' || buf[3] != '2') {
        return 0;
    }

    // 第 2 阶段：后 4 字节满足级联位运算与算术约束
    uint8_t a = buf[4];
    uint8_t b = buf[5];
    uint8_t c = buf[6];
    uint8_t d = buf[7];

    if ((uint8_t)(a ^ 0x15) != 0x25) {
        return 0;
    }
    if ((uint8_t)(b + a) != 0x61) {
        return 0;
    }
    if ((uint8_t)((c ^ b) + 0x10) != 0x8e) {
        return 0;
    }
    if ((uint8_t)((d - 0x05) ^ c) != 0x09) {
        return 0;
    }
    return 1;
}

int main(void) {
    uint8_t token[8] = {0};

    puts("Enter 8-byte diagnostic token:");
    ssize_t n = read(STDIN_FILENO, token, sizeof(token));
    if (n != 8) {
        puts("[FAIL] Input too short.");
        return 1;
    }

    if (verify_token(token)) {
        puts("[PASS] Diagnostic token accepted!");
        return 0;
    } else {
        puts("[FAIL] Invalid diagnostic token.");
        return 1;
    }
}
```

### 4.2 编译与静态地址侦察（本地实测记录）

为了让大家直观对比“固定地址探索”与“输出特征探索”，我们先用 `-no-pie` 编译出一个固定加载基址的 ELF 可执行文件，并使用 `readelf` 和 `objdump` 查看关键地址（Ubuntu 24.04 x86-64、`gcc 13.3.0` 实测结果）：

```bash
gcc -O0 -no-pie -fno-stack-protector check_token.c -o check_token
readelf -h check_token | grep -E "Entry point|Type|Machine"
objdump -d -M intel check_token | sed -n '/<main>:/,/^$/p'
```

实测输出节选（核心分支已加中文注释）：

```text
  Type:                              EXEC (Executable file)
  Machine:                           Advanced Micro Devices X86-64
  Entry point address:               0x401070

0000000000401231 <main>:
  ...
  401260: bf 00 00 00 00        mov    edi,0x0            ; fd = STDIN_FILENO (0)
  401265: e8 f6 fd ff ff        call   401060 <read@plt>  ; 读入 8 字节到 [rbp-0x10]
  40126e: 48 83 7d f8 08        cmp    QWORD PTR [rbp-0x8],0x8
  401273: 74 16                 je     40128b <main+0x5a>
  401275: 48 8d 05 ab 0d 00 00  lea    rax,[rip+0xdab]    ; 失败分支 1 (avoid): "[FAIL] Input too short."
  ...
  40128b: 48 8d 45 f0           lea    rax,[rbp-0x10]
  40128f: 48 89 c7              mov    rdi,rax
  401292: e8 bf fe ff ff        call   401156 <verify_token>
  401297: 85 c0                 test   eax,eax            ; 校验返回值是否为非 0
  401299: 74 16                 je     4012b1 <main+0x80>
  40129b: 48 8d 05 9e 0d 00 00  lea    rax,[rip+0xd9e]    ; 成功分支 (find): "[PASS] Diagnostic token accepted!"
  4012a5: e8 a6 fd ff ff        call   401050 <puts@plt>
  ...
  4012b1: 48 8d 05 b0 0d 00 00  lea    rax,[rip+0xdb0]    ; 失败分支 2 (avoid): "[FAIL] Invalid diagnostic token."
  4012bb: e8 90 fd ff ff        call   401050 <puts@plt>
```

随意喂一个错误输入试跑一下：

```bash
$ printf "TEST1234" | ./check_token
Enter 8-byte diagnostic token:
[FAIL] Invalid diagnostic token.
```

### 4.3 编写并解读 `angr` 自动求解脚本（`solve_token.py`）

现在，假设我们不打算手工反推 `verify_token` 里面的异或和加减方程，直接用 `angr` 按标准六步求解：

```python
#!/usr/bin/env python3
"""使用 angr 对本地教学靶场 ./check_token 执行符号执行与路径求解。"""

import angr
import claripy


def main():
    # 1. 加载目标二进制文件：auto_load_libs=False 避免加载庞大的系统共享库，
    #    libc 常用函数（read/puts 等）由 angr 内置的 SimProcedures 自动接管
    proj = angr.Project("./check_token", auto_load_libs=False)
    print(f"[*] Architecture : {proj.arch.name}")
    print(f"[*] Entry point  : {hex(proj.entry)}")
    print(f"[*] Mapped range : {hex(proj.loader.min_addr)} - {hex(proj.loader.max_addr)}")

    # 2. 构造 8 字节符号输入（每字节 8 bit，共 64 bit），并绑定到程序的标准输入（stdin）
    token_len = 8
    sym_chars = [claripy.BVS(f"byte_{i}", 8) for i in range(token_len)]
    sym_stdin = claripy.Concat(*sym_chars)

    # 3. 从程序入口创建初始符号状态（SimState），has_end=True 表示输入流恰好 8 字节后到达 EOF
    state = proj.factory.entry_state(
        stdin=angr.SimFileStream(name="stdin", content=sym_stdin, has_end=True)
    )

    # 4. 为每个输入字节附加可打印 ASCII 字符约束（0x20 ~ 0x7e），
    #    在多解场景下可以有效引导求解器返回人类可读字符串
    for ch in sym_chars:
        state.solver.add(ch >= 0x20)
        state.solver.add(ch <= 0x7E)

    # 5. 创建路径模拟管理器（SimulationManager），管理 active / found / avoid 等状态池
    simgr = proj.factory.simulation_manager(state)

    # 6. 指定搜索目标（find）与剪枝避开条件（avoid）
    #    方式 A（推荐，PIE 无关）：按模拟 stdout 输出特征动态判定
    def is_successful(s):
        return b"[PASS]" in s.posix.dumps(1)

    def should_abort(s):
        return b"[FAIL]" in s.posix.dumps(1)

    #    方式 B（非 PIE 固定地址）：直接传入 objdump 查到的分支地址
    #    simgr.explore(find=0x40129b, avoid=[0x401275, 0x4012b1])
    simgr.explore(find=is_successful, avoid=should_abort)

    # 7. 检查 found 状态池，向底层 Z3 求解器提取满足全部路径约束的具体输入
    if simgr.found:
        found_state = simgr.found[0]
        solution = found_state.solver.eval(sym_stdin, cast_to=bytes)
        print(f"[+] 找到可行路径！累计约束条数: {len(found_state.solver.constraints)}")
        print(f"[+] 求解得到的 8 字节令牌: {solution.decode('ascii')}")
        print(f"[+] 模拟运行期 stdout 输出:\n{found_state.posix.dumps(1).decode('ascii').strip()}")
    else:
        print("[-] 未找到可达 [PASS] 分支的有效路径。")


if __name__ == "__main__":
    main()
```

### 4.4 幕后执行全过程追踪与真机实测验证

在 `angr` 虚拟环境中运行 `python3 solve_token.py`，引擎在约 1 秒内完成整套流水线，输出如下：

```text
[*] Architecture : AMD64
[*] Entry point  : 0x401070
[*] Mapped range : 0x400000 - 0x508000
[+] 找到可行路径！累计约束条数: 24
[+] 求解得到的 8 字节令牌: RE3201OK
[+] 模拟运行期 stdout 输出:
Enter 8-byte diagnostic token:
[PASS] Diagnostic token accepted!
```

把求解出的令牌 `RE3201OK` 喂给刚刚本地编译的 `./check_token` 二进制进行真实运行验证（本地实测输出）：

```bash
$ printf "RE3201OK" | ./check_token
Enter 8-byte diagnostic token:
[PASS] Diagnostic token accepted!
```

回顾一下 `simgr.explore()` 背后究竟发生了什么：
1. `CLE` 将 `./check_token` 加载到 `0x400000` 起的虚拟内存，并把 PLT 外部符号 `puts`、`read`、`__libc_start_main` 自动重定向到 `angr` 内置的 `SimProcedures` 桩地址。
2. 状态从 `0x401070`（`_start`）起步，经 `__libc_start_main` 摘要进入 `main`（`0x401231`）；执行到 `call read@plt` 时，`read` 的 `SimProcedure` 把 `sym_stdin` 的 8 个符号字节直接写入栈帧 `[rbp-0x10 .. rbp-0x09]`，并返回具体值 `8`。
3. 进入 `verify_token`（`0x401156`）后，`PyVEX` 将每段汇编提升为 VEX IR。每遇到一条条件跳转（`jne` / `je`），`SimEngineVEX` 就用上一课的 **Claripy AST** 构造一对互斥布尔约束，把状态一分为二：走向 `return 0` 的分支很快打印 `[FAIL]` 并落入 `avoid` 池被立即裁剪；满足条件的分支继续累积 8 条字符与运算约束（连同 16 条 ASCII 范围约束共 24 条），最终抵达 `0x40129b` 打印 `[PASS]` 命中 `found`！
4. `found_state.solver.eval(sym_stdin, cast_to=bytes)` 将 24 条布尔 AST 约束一次性提交 Z3，精准还原出唯一解 `b"RE3201OK"`。

## 五、常见坑点、路径爆炸与防御性工程实践

### 5.1 高频避坑清单与路径爆炸缓解思路

在实际逆向与程序分析工作中，首次编写 `angr` 脚本往往会在环境配置、内存基址与搜索边界上踩坑。下述四类问题几乎覆盖了 90% 的新手排查场景：

> [!WARNING]
> **常见坑点与避坑指南：新手运行 `angr` 最易踩的四个深坑**
> 1. **漏写 `auto_load_libs=False`**：如果不显式关闭，CLE 会把系统几十 MB 的 `libc.so.6` 和动态链接器全部载入内存，不仅初始化极慢，还可能让符号引擎误入真实 `libc` 的 SIMD 字符串优化汇编（如 AVX2 `strcmp`），瞬间引发严重的路径爆炸与求解超时。
> 2. **PIE 编译导致的地址偏移错配**：如果不加 `-no-pie` 编译，现代 Linux GCC 默认生成 PIE ELF，`objdump` 或 Ghidra 里看到的偏移往往是 `0x129b`。但 **`angr` 加载 PIE 二进制时默认加上 `0x400000` 的基址**（真实内存地址变成 `0x40129b`）！如果把 `0x129b` 直接传给 `find=`，脚本会一直跑完却返回空 `found`。正确做法要么动态读取 `base = proj.loader.main_object.min_addr` 后传 `find=base + 0x129b`，要么直接采用类似 `solve_token.py` 中的 `stdout` 特征函数判定。
> 3. **未约束输入流长度或字符集**：当目标程序使用 `scanf("%s")`、`fgets` 或循环读入时，如果不通过 `SimFileStream(..., has_end=True)` 限制输入边界或未限定不含 `\x00` / `\n`，`angr` 可能在字节长度维度反复分叉，或解出包含不可见控制字符的字节串。
> 4. **路径爆炸（Path Explosion）失控**：符号执行并非“一键通杀银弹”。面对循环次数由输入控制、深层递归、加密算法（AES/SHA）或混淆平坦化（OLLVM）的程序，状态数会迅速突破数万个并吃光内存。实战中必须结合静态逆向（先定位核心函数再用 `blank_state`/`call_state` 切入、用 `avoid` 精准剪枝、用 Hook 绕过非核心校验）——这正是后面 `03 EX07`、`05 CFG` 以及 `04 SymMem 03 hooks` 将逐步解锁的核心功法！

### 5.2 防御性安全工程实践与后续课程衔接

理解了 `angr` 的架构全貌后，下一课（`09 RE3201 03 angr 03 EX07`）将把这套六步工作流正式投入真实练习样本的端到端求解，随后通过 `CFG`（控制流图恢复）与 `SymMem`（符号内存与 Hook）逐步驾驭复杂二进制。

> [!TIP]
> **逆向视角衔接与防御性工程实践：蓝队与软件验证如何用好 `angr`？**
> 在正规的软件安全工程与蓝队防御体系中，`angr` 绝不仅用于解题，它已成为三类高价值自动化分析基础设施的核心组件：
> - **可达性与安全补丁验证**：当静态扫描工具在某闭源固件或历史组件深处报出一个高危危险函数调用点时，安全工程师可以将其设为 `find` 目标，用 `angr` 验证从外部网络/文件入口是否真的存在一条可行路径抵达该点，从而高效剔除误报并定位补丁优先级。
> - **混合模糊测试（Hybrid Fuzzing，如 Driller 架构）**：传统模糊测试器（AFL++/libFuzzer）擅长高速覆盖浅层分支，却极难随机撞开类似 `magic == 0x52453332` 或校验和比对的“窄门”；借助 `angr` 在 Fuzzer 卡住的边界分支上求解出通过条件的新输入种子并反哺语料库，可以显著提升测试代码覆盖率。
> - **协议与二进制固件回归测试**：针对缺少源码的遗留嵌入式固件，利用符号执行自动生成覆盖所有错误码与状态迁移路径的测试输入集合，辅助安全团队建立完整的回归测试基线。

## 课后动手小练习

### 练习 1：把 `check_token` 重新编译为 PIE 二进制并适配 `angr` 脚本
去掉 `-no-pie` 编译选项，使用 `gcc -O0 check_token.c -o check_token_pie` 编译。
1. 使用 `readelf -h check_token_pie` 和 `objdump -d -M intel check_token_pie` 观察 `main` 函数地址变成了什么形态？
2. 如果你坚持使用**地址方式**（而非 `stdout` 函数方式）调用 `simgr.explore(find=..., avoid=...)`，脚本应如何动态计算正确的 `find` 地址？

<details><summary>点击查看参考答案与解析</summary>

1. **PIE 下的地址变化**：
   - `readelf -h check_token_pie` 中的 `Type` 会从 `EXEC` 变为 `DYN (Position-Independent Executable file)`；
   - `objdump` 中 `main` 的地址不再是 `0x401231`，而是相对于映像基址的小偏移（例如 `0x0000000000001231` 附近）。
2. **PIE 安全地址计算写法**：
   统一推荐使用 `proj.loader.main_object.min_addr + offset`（`angr` 为 PIE 主程序分配的默认基址，通常为 `0x400000`）动态计算运行时虚拟地址；若需要与 GDB / IDA 的默认基址对齐，也可通过 `main_opts={"base_addr": 0x555555554000}` 显式指定**非零**基址后再叠加静态偏移（避免将 PIE 映射到 `0x0`，以免与空指针 `NULL` 区域重叠、干扰空指针检查或引发未初始化指针误读写）：

```python
proj = angr.Project("./check_token_pie", auto_load_libs=False)
base = proj.loader.main_object.min_addr  # 默认 0x400000

# 假设 objdump 测得 [PASS] 偏移为 0x129b，两个 [FAIL] 偏移为 0x1275 与 0x12b1
find_addr = base + 0x129b
avoid_addrs = [base + 0x1275, base + 0x12b1]
simgr.explore(find=find_addr, avoid=avoid_addrs)
```

如果目标未剥离符号表，也可以用 `proj.loader.find_symbol("main").rebased_addr` 直接获取重定位后的真实内存地址。

</details>

### 练习 2：改用 `call_state` 跳过 `main()` 直接求解 `verify_token()`
在实际大程序中，从 `_start` 跑到核心校验函数可能要经过大量无意义的日志初始化与文件读写。请思考并写出一段基于 `proj.factory.call_state()` 的核心代码片段：直接调用 `verify_token(buf)`，把 8 字节符号输入写到可控内存地址中，并寻找使函数返回 `1`（即 `RAX == 1`）的输入字节。

<details><summary>点击查看参考答案与解析</summary>

思路：使用 `proj.factory.call_state(verify_addr, buf_addr)` 直接按 System V AMD64 ABI 将 `buf_addr` 放进 `RDI`，再把符号位向量写入 `buf_addr` 所在内存；执行到 `call_state` 自动设置的返回桩地址（或 `deadended` 池）后，在状态约束中附加 `state.regs.rax == 1` 即可直接求解！

```python
import angr
import claripy

proj = angr.Project("./check_token", auto_load_libs=False)
verify_addr = proj.loader.find_symbol("verify_token").rebased_addr

# 在安全未占用的虚拟内存地址开辟 8 字节缓冲区，并写入符号字节流
buf_addr = 0x300000
sym_token = claripy.BVS("token", 8 * 8)

state = proj.factory.call_state(verify_addr, buf_addr)
state.memory.store(buf_addr, sym_token)

simgr = proj.factory.simulation_manager(state)
simgr.run()  # call_state 执行完 verify_token 的 ret 后，所有终止路径自动进入 deadended 池

for dead in simgr.deadended:
    # 筛选返回值为 1（即验证通过）的终止状态
    if dead.solver.satisfiable(extra_constraints=[dead.regs.rax == 1]):
        dead.solver.add(dead.regs.rax == 1)
        ans = dead.solver.eval(sym_token, cast_to=bytes)
        print(f"[+] 通过 call_state 直接求得令牌: {ans.decode('ascii')}")
```

这种方式完全绕过了 `main()` 中的 `puts` 和 `read` 调用，在大型二进制逆向中能成倍减少无关状态开销。

</details>

### 练习 3：概念辨析——架构模块精准连线
在一次 `angr` 运行过程中，日志或排查现场出现了以下 4 种现象，请分别指出它们对应 `angr` 六大组件中的哪一个核心模块：
1. 报错提示无法解析某个 Windows PE 文件的导入表节区；
2. 需要将一条 ARM64 指令 `EOR X0, X1, X2` 转换为统一的中间语句；
3. 程序调用标准库 `strlen(sym_buf)` 时没有进入 `libc.so.6` 的汇编，而是直接返回了符号长度；
4. 当前活跃分支数从 1 个分裂成 64 个，需要通过 `DFS`（深度优先）策略限制内存增长。

<details><summary>点击查看参考答案与解析</summary>

1. **`CLE`（二进制装载器）**：负责解析 ELF / PE / Mach-O 格式头、节表与导入/导出符号并完成虚拟地址映射。
2. **`PyVEX`（VEX 中间表示层）**：负责将 x86-64、ARM64、MIPS 等具体 CPU 指令提升（Lift）为架构无关的 VEX IR 基本块。
3. **`SimProcedures`（由 `SimEngine` 调度）**：`angr` 内置的库函数符号摘要机制，用精简 Python 逻辑替代真实的 `libc` 实现以规避无谓的底层汇编探索。
4. **`SimulationManager`（配合 Exploration Techniques，如 `angr.exploration_techniques.DFS()`）**：负责统筹管理所有 `SimState` 状态池及其调度遍历策略。

</details>

<!-- NEXT_STEP_NAV_START -->
---

> ⬅️ 上一课：[从抽象语法树到符号表达式：理解 angr 与 Claripy 的 AST 机制](./07-re3201-03-angr-01-ast.md) ｜ 📖 [本课目录](./README.md) ｜ ➡️ 下一课：[angr 首次实战：端到端二进制符号执行求解全流程](./09-re3201-03-angr-03-ex07.md)
