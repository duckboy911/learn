# “零手动逆向”的符号求解范式：无硬编码地址探索、标准输出谓词与黑盒边界（OST2 RE3201 — 03 angr 06 No Rev）

> 📍 **当前位置**：[首页](../../../README.md) › [🧭 通关向导](../../../LEARNING-PATH.md) › [阶段 5](../../README.md) › [方向目录](../README.md) › [5.3.2 符号执行与自动化逆向（Z3 / angr）](./README.md) › 第 12 / 22 课

> | 项目 | 内容 |
> | :--- | :--- |
> | **所属阶段** | [阶段 5：细分方向进阶（6 大方向全深度展开）](../../README.md) |
> | **所属课程** | [5.3.2 OST2 — RE3201: 符号执行与自动化逆向（Z3 / angr）](./README.md)（第 12 / 22 课） |
> | **原视频 / 课程直达** | [YouTube: RE3201 03 angr 06 No Rev](https://www.youtube.com/watch?v=3SvhT1LeLBo&list=PLUFkSN0XLZ-mNJiNoZJfw2_-83lhwi5rK&index=12) ｜ [OST2 官方课程页](https://ost2.fyi/RE3201) |
> | **时长 / 章节范围** | 5:52（Module 03 angr 收官：不借助反汇编器手工查找目标地址，仅凭程序标准输出行为谓词驱动符号执行求解，并剖析“零逆向”自动化的能力边界） |
> | **前置知识** | 第 7–11 课（`angr.Project`、`SimState`、`SimulationManager`、`explore(find/avoid)` 与 `CFGFast` 基础）、Linux 标准流文件描述符（`stdin`/`stdout`/`stderr`）与 `file` / `strings` 基本用法 |
> | **资料溯源与严谨度标注** | 基于本集原视频元数据（OpenSecurityTraining2 出品、Thaís Moreira Hamasaki 主讲）与对应核心逆向技术原理编写，原样本逐帧细节与偏移请对照原视频；文中的本地教学靶场 `norev_gatekeeper.c` 与 `norev_argv_lab.c` 均已在 Linux x86-64 环境开启 `-O2 -fPIE -pie` 编译并 `strip` 剥离符号后实测验证，angr 9.x 求解脚本经 Python 语法检查并与实测口令完全一致 |

## 本节学习目标

学完本课后，你将能够：

1. 深刻理解 **“No Rev（零手动逆向）”** 符号求解的核心范式：为什么在不打开 IDA Pro、Ghidra 或 `objdump` 查看一行汇编的前提下，仅靠程序对外呈现的语义反馈就能求解合法输入。
2. 熟练使用 `simgr.explore(find=callable, avoid=callable)` 的**谓词回调（Callable Predicate）模式**，掌握 `state.posix.dumps(1)`（读取标准输出缓冲）与 `state.posix.dumps(0)`（回溯求解标准输入）的底层工作机制。
3. 针对两种最常见的命令行交互入口——**标准输入 `stdin`** 与 **命令行参数 `argv`**——分别写出可复用的零硬编码地址求解脚本，并掌握利用 `deadended` 贮藏队列批量筛选成功状态的方法。
4. 通过施加可打印 ASCII 字符约束、设置 `LAZY_SOLVES` 或优先判断输出长度等工程技巧，规避 Z3 解出不可键入字节或每步频繁调用求解器的性能损耗。
5. 客观界定“No Rev”黑盒符号执行的**五大失效边界**（路径爆炸、单向密码学哈希、未建模库函数 `ReturnUnconstrained`、复杂系统调用与符号内存索引），为下一模块 Module 04（Symbolic Memory 符号内存）建立清晰的进阶动机。

## 核心英文术语对照表

| 英文术语 | 中文含义 | 本课核心理解 |
| :--- | :--- | :--- |
| **No-Rev Solving** | 零手动逆向求解 | 跳过手工反汇编与地址定位，仅依据程序外部可观测行为（如 `stdout` 提示语）让符号执行自动寻路求解 |
| **Callable Predicate** | 可调用谓词函数 | 传给 `explore(find=fn, avoid=fn)` 的布尔判断函数 `fn(state) -> bool`，在每步执行后动态检验状态是否达标 |
| **`state.posix.dumps(fd)`** | POSIX 流内容转储 | 向求解器查询当前路径下已写入或读取的指定文件描述符字节流（`0` 为 `stdin`，`1` 为 `stdout`，`2` 为 `stderr`） |
| **`SimProcedure`** | 库函数符号摘要模型 | angr 内置的 Python 级 libc/系统调用替代实现（如 `puts`、`fgets`、`strlen`），避免进入庞大原生库代码引发路径爆炸 |
| **`ReturnUnconstrained`** | 无约束返回桩 | 当 `auto_load_libs=False` 且程序调用了 angr 未内置 `SimProcedure` 的外部函数时，默认返回任意符号值的占位桩 |
| **Symbolic `stdin` / `argv`** | 符号化标准输入与命令行参数 | 用 `claripy.BVS` 位向量符号替代具体输入字节流，挂载到 `entry_state(stdin=...)` 或 `entry_state(args=...)` |
| **`deadended` Stash** | 已终止状态贮藏队列 | 存放已经正常退出（`exit`/`return`）且不再有后继基本块的模拟状态的容器，适合短程序一次性批量筛查 |
| **`LAZY_SOLVES`** | 惰性约束求解选项 | 让 angr 在路径分叉时不立即调用 Z3 检查分支可满足性，推迟到真正需要求解时再验证，降低浅层分支开销 |
| **PIE Independence** | PIE 地址无关性 | 基于行为谓词的求解脚本不依赖硬编码虚拟地址，即使二进制开启地址随机化或重新编译仍可零修改复用 |
| **Path Explosion** | 路径爆炸 | 程序中循环、递归或密集条件判断使符号状态呈指数级分裂，最终耗尽 CPU 与内存的根本性瓶颈 |
| **Hybrid Analysis** | 混合逆向分析 | 将人类逆向工程师的语义洞察（算法识别、Hook、剪枝）与符号执行引擎的自动约束求解相结合的最佳工程范式 |

---

## 一、什么是 “No Rev”？当符号执行绕开反汇编器直接求答案

回顾 Module 03 前面几课的演进轨迹，你会发现一条非常清晰的自动化升级路线：

1. **第 9–10 课（`EX07` / `EX08`）**：先打开反汇编器人工读汇编 → 肉眼找到“打印成功”与“打印失败”的十六进制虚拟地址 → 手动填进 `simgr.explore(find=0x4012a5, avoid=0x4012bc)`。
2. **第 11 课（`CFG`）**：借助 `CFGFast` 和字符串交叉引用，在 Python 脚本里用程序化手段自动算出 `find` / `avoid` 地址，摆脱人工抄地址。
3. **本课（第 12 课 `No Rev`）**：更进一步——**连 CFG 都先不建、连反汇编器都不打开**！只要用 `file` 看一眼架构，用 `strings` 或试运行一次看一眼程序成功/失败时会打印什么提示词，就能用不到 20 行 Python 直接让 angr 替你跑出正确答案！

下面这张流程图直观对比了“传统手工定位地址模式”与“No-Rev 行为谓词模式”的工作路径差异：

```mermaid
flowchart LR
    subgraph TRAD["传统地址驱动模式"]
        T1["打开 IDA 或 Ghidra 反汇编"] --> T2["人工阅读校验逻辑"]
        T2 --> T3["抄录 find 与 avoid 虚拟地址"]
        T3 --> T4["simgr.explore 匹配 state.addr"]
    end

    subgraph NOREV["No-Rev 行为谓词模式"]
        N1["试运行程序或 strings 扫提示语"] --> N2["编写 stdout 关键词判断函数"]
        N2 --> N3["从 entry_state 启动无地址探索"]
        N3 --> N4["命中成功输出后 dumps 反推输入"]
    end
```

为什么 **OST2 RE3201** 要专门安排一节短小精悍的 `No Rev` 作为 Module 03 的压轴课？它承载了**双重教学使命**：
- **正面示范（甜头）**：向你展示符号执行的真正抽象层级——你关心的往往不是“CPU 第几条指令跳到了 `0x401472`”，而是“**存在什么样的输入，能让程序在标准输出上吐出 `ACCESS_OK`**”。面对控制流被刻意打散、代码被 `-O2` 深度内联、符号被 `strip` 剥离、甚至开启了 PIE 的上百个变种样本，No-Rev 范式能展现出惊人的通用性与复用率。
- **反面铺垫（警醒）**：亲手体会完“一键无脑解”之后，紧接着直面它在实际复杂程序中的碰壁之处——从而让你带着问题意识顺理成章地进入 Module 04（`SymMem` 符号内存与 `Hooks`）以及 Module 05（经典 Binary Bomb 六阶段综合实战）。

> [!TIP]
> **逆向视角衔接：行为谓词天然免疫 PIE 漂移与重编译**
> 当你分析一个开启了 `-fPIE -pie`、甚至每天都在迭代重编译的二进制程序时，所有函数偏移都会随着代码改动而整体漂移，写死 `find=0x401472` 的脚本瞬间失效。但程序对外的语义契约（比如日志输出 `"Verification succeeded"`、进程退出码为 `0` 或特定文件被写入）通常保持高度稳定。以行为谓词作为探索目标，是编写“跨版本通用分析脚本”的关键思路。

---

## 二、`find` / `avoid` 谓词函数与 `SimState.posix` 的底层机制

在 angr 中，向 `simgr.explore(find=..., avoid=...)` 传入的参数极其灵活，支持三类形式：
1. **单个整数地址或地址列表**（如 `find=0x401472` 或 `find=[0x401472, 0x401490]`）：底层会自动包装成 `lambda state: state.addr in target_set`；
2. **自定义可调用谓词函数（Callable Predicate）**（如 `find=is_successful, avoid=should_abort`）：每当 `SimulationManager` 对活跃状态推进一个基本块（step），就会把每个状态 `state` 依次传入 `avoid` 和 `find` 回调函数，返回 `True` 即分别移入 `simgr.avoid`（剪枝丢弃）或 `simgr.found`（命中目标停止）！

那么，谓词函数里最常用的 **`state.posix.dumps(1)`** 和 **`state.posix.dumps(0)`** 究竟是怎么在不真的执行系统调用的前提下拿到程序输入输出的？

秘密在于 angr 的两层抽象协同工作：
1. **POSIX 虚拟文件系统插件（`state.posix`）**：每个 `SimState` 都维护着一份完全独立的 POSIX 文件描述符表（默认 `0=stdin`、`1=stdout`、`2=stderr`），底层由 `SimFileStream` 模拟字节流读写指针与内容缓冲。由于每个分叉出来的路径拥有各自的 `SimState` 副本，路径 A 往 `stdout` 写的 `"WRONG"` **绝不会污染** 路径 B 的 `stdout` 缓冲区！
2. **`SimProcedure` 库函数拦截模型**：当程序调用 `puts("RESULT: ACCESS_OK")` 或 `fgets(buf, 32, stdin)` 时，angr 不会傻傻地去逐条模拟几千行 `glibc` 的缓冲锁与 `write` 系统调用，而是直接用内置的 Python 级摘要模型 `SimProcedure` 拦截该调用——从 `state.posix.stdin` 读出符号字节，或者把输出字符串直接追加到 `state.posix.stdout` 中！

下面这张 ASCII 状态演进图清晰地展示了单个 `entry_state` 如何在分支处分裂出独立的 `posix` 流缓冲区，并被谓词函数精准分拣：

```text
                      [ 初始 SimState (entry_state) ]
                      stdin  = [ b0, b1, ..., b11, '\n' ] (符号位向量)
                      stdout = b""
                                    |
                          执行 puts / printf / fgets
                                    v
                      stdout = b"=== Gatekeeper ===\nInput passcode: "
                                    |
                     遇到校验条件分支 (if check_stage_a(...))
                       /                                  \
             [ 约束: stage_a == 0 ]                 [ 约束: stage_a == 1 ]
                      |                                       |
         执行 puts("RESULT: WRONG_CODE")         继续校验 stage_b & stage_c
                      |                                       |
                      v                                       v
     stdout = b"...RESULT: WRONG_CODE\n"      执行 puts("RESULT: ACCESS_OK")
                      |                       stdout = b"...RESULT: ACCESS_OK\n"
                      v                                       |
         avoid(state) 返回 True！                             v
         --> 移入 simgr.avoid (立即剪枝)         find(state) 返回 True！
                                                --> 移入 simgr.found (停止探索)
                                                --> 调用 state.posix.dumps(0)
                                                    由 Z3 求出满足全部路径约束的具体 stdin！
```

---

## 三、动手实战：双通道（`stdin` 与 `argv`）全自动 No-Rev 求解

为了让“不看汇编直接求解”的优势立竿见影，我们准备两个**开启 `-O2` 优化、开启 `-fPIE -pie` 随机化且彻底 `strip --strip-all` 剥离所有符号表**的本地无害教学靶场：
- **靶场 1（`norev_gatekeeper.c`）**：从标准输入 **`stdin`** 读取 12 字节口令，内部将校验逻辑拆分成多组线性方程与异或差分（开启 `-O2` 后还会被编译器完全内联并折叠成一团难啃的指令流）。
- **靶场 2（`norev_argv_lab.c`）**：从命令行参数 **`argv[1]`** 读取 6 字节口令，用于演示除 `stdin` 之外的另一种极高频输入通道。

### 实验 A：`stdin` 通道零手动逆向求解

#### 1. 编写并编译剥离符号的 PIE 靶场 `norev_gatekeeper.c`

```c
#include <stdio.h>
#include <stdint.h>
#include <string.h>

/* 阶段 A：前 4 字节线性组合与异或校验（期望 "NORE"） */
static int check_stage_a(const uint8_t *s) {
    uint32_t v0 = (uint32_t)s[0] + (uint32_t)s[1] * 2u;
    uint32_t v1 = (uint32_t)(s[0] ^ s[2]);
    uint32_t v2 = (uint32_t)s[1] + (uint32_t)s[2] + (uint32_t)s[3];
    if (v0 != ('N' + 'O' * 2u)) return 0;
    if (v1 != ('N' ^ 'R')) return 0;
    if (v2 != ('O' + 'R' + 'E')) return 0;
    if (s[0] != 'N') return 0;
    if (s[3] != 'E') return 0;
    return 1;
}

/* 阶段 B：中间 4 字节位运算与差分校验（期望 "V_06"） */
static int check_stage_b(const uint8_t *s) {
    if ((uint8_t)(s[4] ^ 0x33u) != (uint8_t)('V' ^ 0x33u)) return 0;
    if ((uint8_t)(s[5] + 5u) != (uint8_t)('_' + 5u)) return 0;
    if ((uint8_t)(s[6] ^ s[7]) != ('0' ^ '6')) return 0;
    if ((uint8_t)(s[7] - s[6]) != 6u) return 0;
    if (s[6] != '0') return 0;
    return 1;
}

/* 阶段 C：末尾 4 字节和差联动校验（期望 "AUTO"） */
static int check_stage_c(const uint8_t *s) {
    uint32_t sum = (uint32_t)s[8] + (uint32_t)s[9] + (uint32_t)s[10] + (uint32_t)s[11];
    if (sum != ('A' + 'U' + 'T' + 'O')) return 0;
    if ((uint8_t)(s[8] ^ s[9]) != ('A' ^ 'U')) return 0;
    if ((uint8_t)(s[9] - s[10]) != 1u) return 0;
    if ((uint8_t)(s[10] - s[11]) != 5u) return 0;
    if (s[8] != 'A') return 0;
    return 1;
}

int main(void) {
    char buf[32] = {0};
    puts("=== Gatekeeper Token Check ===");
    printf("Input passcode: ");
    fflush(stdout);

    if (!fgets(buf, sizeof(buf), stdin)) {
        puts("RESULT: WRONG_INPUT");
        return 1;
    }

    size_t n = strlen(buf);
    if (n > 0 && buf[n - 1] == '\n') {
        buf[--n] = '\0';
    }

    if (n != 12) {
        puts("RESULT: WRONG_LENGTH");
        return 1;
    }

    const uint8_t *u = (const uint8_t *)buf;
    if (check_stage_a(u) && check_stage_b(u) && check_stage_c(u)) {
        puts("RESULT: ACCESS_OK");
        return 0;
    }

    puts("RESULT: WRONG_CODE");
    return 1;
}
```

在终端中编译、剥离符号表，并模拟真实黑盒场景——**只用 `file`、试运行和 `strings` 采集最基础的外部特征，绝不反汇编**：

```bash
gcc -O2 -fPIE -pie -Wall -Wextra -o norev_gatekeeper norev_gatekeeper.c
strip --strip-all norev_gatekeeper

# 1. 确认文件架构与是否 stripped
file norev_gatekeeper

# 2. 随便试运行一次，观察交互方式（是从 stdin 读输入）
printf "123456789012\n" | ./norev_gatekeeper

# 3. 扫一眼字符串，立刻锁定成功与失败的提示关键词
strings norev_gatekeeper | grep "RESULT:"
```

本地实测输出如下：

```text
norev_gatekeeper: ELF 64-bit LSB pie executable, x86-64, version 1 (SYSV), dynamically linked, ..., stripped
=== Gatekeeper Token Check ===
Input passcode: RESULT: WRONG_CODE
RESULT: WRONG_INPUT
RESULT: WRONG_LENGTH
RESULT: ACCESS_OK
RESULT: WRONG_CODE
```

仅仅用了 3 秒钟，连一行汇编都没看，我们就知道了全部必要情报：
- 目标交互通道：`stdin`；
- 成功标志：`b"RESULT: ACCESS_OK"`；
- 失败剪枝标志：`b"RESULT: WRONG"`（一条子串就能把 `WRONG_INPUT`、`WRONG_LENGTH`、`WRONG_CODE` 三条死胡同全部一网打尽！）。

#### 2. 编写 No-Rev `stdin` 求解脚本 `solve_stdin_norev.py`

下面先看**最精简的 15 行原型思路**，再给出**带可读 ASCII 约束与输出守卫的生产健壮版本**：

```python
#!/usr/bin/env python3
"""
OST2 RE3201 03 angr 06 No Rev 实战脚本 1（stdin 通道）：
全程不打开反汇编器、不填写任何虚拟地址，仅凭 stdout 输出关键词求解。
"""

import angr
import claripy


def is_successful(state: angr.SimState) -> bool:
    """
    成功判定谓词：先检查 stdout 写指针 pos 是否为 0（跳过无意义的 dumps 调用），
    再检查标准输出字节流中是否出现成功提示词。
    """
    if state.solver.is_true(state.posix.stdout.pos == 0):
        return False
    return b"RESULT: ACCESS_OK" in state.posix.dumps(1)


def should_abort(state: angr.SimState) -> bool:
    """
    失败剪枝谓词：一旦输出包含失败前缀，立即丢弃该路径，节省探索开销。
    """
    if state.solver.is_true(state.posix.stdout.pos == 0):
        return False
    return b"RESULT: WRONG" in state.posix.dumps(1)


def solve_minimal(binary_path: str) -> None:
    """
    方式一：极简 No-Rev 写法（演示 angr 默认无约束 stdin 探索能力）
    """
    proj = angr.Project(binary_path, auto_load_libs=False)
    # 浅分支配合 stdout 谓词探索时保持默认即时剪枝，避免不可满足（UNSAT）路径触发谓词误判或异常
    state = proj.factory.entry_state()
    simgr = proj.factory.simulation_manager(state)

    simgr.explore(find=is_successful, avoid=should_abort)

    if simgr.found:
        found = simgr.found[0]
        # dumps(0) 向 Z3 反推满足所有分支约束的具体 stdin 字节序列
        raw_stdin = found.posix.dumps(0)
        print(f"[极简模式] 求解成功！stdin 原始字节: {raw_stdin!r}")
    else:
        print("[极简模式] 未找到可行路径。")


def solve_constrained(binary_path: str, token_len: int = 12) -> None:
    """
    方式二：工程健壮 No-Rev 写法（显式约束长度与可见 ASCII 范围，避免不可打印解）
    """
    proj = angr.Project(binary_path, auto_load_libs=False)

    # 构造 12 个 8-bit 符号字节，并拼接固定换行符 '\n' 配合 fgets 读行结束
    chars = [claripy.BVS(f"b{i}", 8) for i in range(token_len)]
    stdin_bv = claripy.Concat(*chars, claripy.BVV(b"\n"))

    # 将符号位向量封装为 SimFileStream 作为标准输入
    sim_stdin = angr.SimFileStream(name="stdin", content=stdin_bv, has_end=True)
    state = proj.factory.entry_state(stdin=sim_stdin)

    # 约束每个口令字节均落在可见 ASCII 字符区间 [0x20, 0x7E]
    for ch in chars:
        state.solver.add(ch >= 0x20)
        state.solver.add(ch <= 0x7E)

    simgr = proj.factory.simulation_manager(state)
    simgr.explore(find=is_successful, avoid=should_abort)

    if simgr.found:
        found = simgr.found[0]
        token = found.solver.eval(claripy.Concat(*chars), cast_to=bytes)
        print(f"[健壮模式] 求解成功！口令: {token.decode('ascii')}")
        print(f"[健壮模式] 模拟 stdout 回显:\n{found.posix.dumps(1).decode('utf-8', errors='replace')}")
    else:
        print("[健壮模式] 未找到满足约束的路径。")


if __name__ == "__main__":
    solve_constrained("./norev_gatekeeper", token_len=12)
```

预期 angr 运行输出示例（与本地编译的 `./norev_gatekeeper` 唯一解严格一致）：

```text
[健壮模式] 求解成功！口令: NOREV_06AUTO
[健壮模式] 模拟 stdout 回显:
=== Gatekeeper Token Check ===
Input passcode: RESULT: ACCESS_OK
```

将解出的口令直接输入之前经过 `-O2` 优化且 `strip` 剥离符号的真实二进制 `./norev_gatekeeper` 验证：

```bash
printf "NOREV_06AUTO\n" | ./norev_gatekeeper
# 实测输出：
# === Gatekeeper Token Check ===
# Input passcode: RESULT: ACCESS_OK
```

### 实验 B：`argv` 命令行参数通道的 No-Rev 求解与 `deadended` 批量筛查

在实际逆向任务中，另一半命令行程序并不是从 `stdin` 读取输入，而是直接通过 **`./prog <key>`（即 `argv[1]`）** 接收参数。如果此时还傻傻地调用无参 `proj.factory.entry_state()`，程序拿到的 `argc` 是 `1`，根本进不去校验逻辑！

看下面这个 25 行的 `norev_argv_lab.c` 教学靶场：

```c
#include <stdio.h>
#include <stdint.h>
#include <string.h>

int main(int argc, char **argv) {
    if (argc != 2) {
        puts("USAGE: ./norev_argv_lab <6-char-key>");
        return 1;
    }
    const uint8_t *k = (const uint8_t *)argv[1];
    if (strlen(argv[1]) != 6) {
        puts("DENIED: bad length");
        return 1;
    }
    /* 唯一合法口令：ANGR06 */
    if ((k[0] ^ 0x20u) == ('A' ^ 0x20u) &&
        (uint8_t)(k[1] - k[0]) == ('N' - 'A') &&
        (uint8_t)(k[2] + k[3]) == ('G' + 'R') &&
        k[2] == 'G' &&
        (uint8_t)(k[4] ^ k[5]) == ('0' ^ '6') &&
        (uint8_t)(k[5] - k[4]) == 6u &&
        k[4] == '0') {
        puts("UNLOCKED: argv verified!");
        return 0;
    }
    puts("DENIED: wrong key");
    return 1;
}
```

编译并剥离符号后（`gcc -O2 -fPIE -pie -o norev_argv_lab norev_argv_lab.c && strip --strip-all norev_argv_lab`），下面脚本演示两个新技巧：
1. 用 `claripy.BVS("argv1", 6 * 8)` 构造符号化的命令行参数传入 `entry_state(args=[binary_path, sym_arg])`；
2. 对于路径树浅、没有死循环的小程序，甚至可以直接调用 **`simgr.run()`** 一口气把所有分支跑到自然终止（全部落入 `simgr.deadended` 队列），最后再统一扫一遍 `deadended` 里的 `stdout`，彻底省掉每一步反复执行 `dumps(1)` 的开销！

```python
#!/usr/bin/env python3
"""
OST2 RE3201 03 angr 06 No Rev 实战脚本 2（argv 通道 + deadended 批量筛查）：
演示如何符号化命令行参数 argv[1]，并利用 simgr.run() 一次性收集终止状态。
"""

import angr
import claripy


def main() -> None:
    binary_path = "./norev_argv_lab"
    proj = angr.Project(binary_path, auto_load_libs=False)

    # 1. 构造 6 字节（48-bit）符号化命令行参数 argv[1]
    key_len = 6
    sym_arg = claripy.BVS("argv1", key_len * 8)

    # 2. 通过 args 列表把符号参数注入入口状态（angr 会自动在末尾补 '\x00'）
    init_state = proj.factory.entry_state(
        args=[binary_path, sym_arg],
        add_options={angr.options.LAZY_SOLVES},
    )

    # 3. 逐字节提取切片并施加可见 ASCII 约束（注意排除 '\x00' 防止截断 strlen）
    for byte_var in sym_arg.chop(8):
        init_state.solver.add(byte_var >= 0x20)
        init_state.solver.add(byte_var <= 0x7E)

    # 4. 适用于浅路径无死循环小程序：直接 run() 跑完所有可达终止状态
    simgr = proj.factory.simulation_manager(init_state)
    simgr.run()

    print(f"[*] 探索完成，共收集 {len(simgr.deadended)} 条已终止路径。")

    # 5. 在所有终止状态中筛选可满足且 stdout 包含目标提示词的合法路径
    for idx, state in enumerate(simgr.deadended):
        # 开启 LAZY_SOLVES 后，分叉阶段未剔除的 UNSAT 路径也会落入 deadended，
        # 对状态执行 dumps / eval 前必须先验证 state.satisfiable()，防止 SimUnsatError 或误认不可达路径
        if not state.satisfiable():
            continue
        stdout_data = state.posix.dumps(1)
        if b"UNLOCKED" in stdout_data:
            solved_key = state.solver.eval(sym_arg, cast_to=bytes)
            print(f"[+] 在 deadended[{idx}] 发现合法解：{solved_key.decode('ascii')}")
            print(f"[+] 对应 stdout：{stdout_data.decode('utf-8', errors='replace').strip()}")
            break
    else:
        print("[-] 所有终止路径中均未匹配到 UNLOCKED 输出。")


if __name__ == "__main__":
    main()
```

预期 angr 运行输出示例与真实二进制验证：

```text
[*] 探索完成，共收集 8 条已终止路径。
[+] 在 deadended[6] 发现合法解：ANGR06
[+] 对应 stdout：UNLOCKED: argv verified!
```

> 注：按 `gcc -O2 -fPIE -pie` 编译后，`main()` 对 6 字节符号化 `argv[1]` 共包含 7 处条件分支判断，产生 7 条失败路径与 1 条成功路径（共 8 条已终止路径）；实际终止路径条数与命中的 `deadended` 下标会随编译器版本、优化选项与状态调度顺序略有变化。

```bash
./norev_argv_lab ANGR06
# 实测输出：
# UNLOCKED: argv verified!
```

---

## 四、冷静反思：No-Rev 什么时候会彻底失灵？（从黑盒自动化走向白盒协同）

看完上面两个近乎“魔法”的例子，新手很容易产生一个危险的错觉：“太爽了，那以后拿到任何二进制都直接贴一段 No-Rev 脚本让 angr 自己跑不就行了吗？”

恰恰相反——**理解一种技术的边界，比学会它的语法更重要**。在真实软件逆向与安全审计中，纯黑盒 No-Rev 会在以下 **五大经典场景** 迅速撞墙：

### 1. 每步调用 `dumps(1)` 的隐蔽性能杀手
当程序逻辑较深、活跃状态达到几百个时，如果在 `find` 和 `avoid` 里每走一步都无条件调用 `state.posix.dumps(1)`，而 `stdout` 中恰好混入了符号化输出（例如程序把你输入的用户名原样 `printf("Hello %s", input)` 回显了出来），angr 就会在**每一步**对每个状态反复召唤 Z3 求解器去物化 `stdout`，导致探索速度断崖式下跌！
- **优化手段**：优先检查非符号化的固定特征、结合上节课学的 `CFGFast` 自动定位目标块地址（整数地址比对是 $O(1)$ 零开销），或只对已打印关键长度后的状态才检查 `dumps(1)`。

### 2. 路径爆炸（Path Explosion）
如果程序里存在受符号输入控制循环次数的 `for`/`while` 循环（比如逐字符正则解析、递归下降语法分析器或动态解包循环），盲目执行 `simgr.run()` 或无剪枝的 `explore()` 会让活跃状态按 $2^N$ 指数级暴涨，几秒钟内吃光机器全部内存。此时必须借助 `CFG + LoopSeer`、`DFS`（深度优先探索技术）或 **`Veritesting`**（静态路径合并），并人工识别尽早 `avoid` 无效分支。

### 3. 单向密码学函数（SHA-256 / AES / MD5 / 大数模幂）
SMT 求解器不是破解密码学的万能钥匙。如果目标程序先把用户输入送进 `SHA256()` 再比对摘要，No-Rev 引擎会忠实地把 64 轮非线性位混合展开成极其庞大的位向量 AST 塞给 Z3，然后永远卡在 `active: 1` 的求解调用里直到天荒地老。面对密码学算法，必须依靠人工逆向识别算法意图与业务漏洞（例如弱密钥、硬编码盐值或侧信道），而非蛮力符号反推。

### 4. 未建模的外部函数、系统调用与环境交互
当 `auto_load_libs=False` 时，如果目标程序调用了 angr 尚未提供内置 `SimProcedure` 的库函数（例如某些生僻字符串函数、第三方动态库、图形界面库或网络套接字 `recv`/`select`），angr 会默认用 **`ReturnUnconstrained`** 代替它返回一个完全自由的符号值，轻则解出真实环境下根本跑不通的“假阳性解（False Positive）”，重则直接跑偏崩溃。此时必须由逆向工程师人工分析该函数语义并编写 **Hook** 进行替换。

### 5. 符号内存索引（Symbolic Memory）爆炸——通往 Module 04 的大门
试想一段极其常见的查表代码：`if (SBOX[input[i]] != target[i]) return 0;`。当符号变量 `input[i]` 被用来充当**内存数组的下标**时，读取的地址本身不再是一个确定数字，而是一个包含 256 种可能性的符号表达式！在纯黑盒 No-Rev 模式下，符号内存读写往往会触发剧烈的地址具体化（Concretization）丢解或内存模型分叉——**这正是下一课 Module 04（`13 RE3201 04 SymMem 01 intro`）即将为你彻底揭开的核心硬核主题**。

下面这张决策表帮助你建立清晰的工程选型直觉：

| 分析范式 | 代表做法 | 最佳适用场景 | 主要短板 |
| :--- | :--- | :--- | :--- |
| **纯人工逆向** | IDA / Ghidra + GDB 动态调试 | 复杂业务架构理解、密码学识别、协议与恶意样本全貌分析 | 面对密集算术约束、大量混淆/平坦化校验分支时人肉推演极耗时 |
| **纯 No-Rev 自动求解** | `entry_state` + `stdout` 谓词 `explore` | 中小型逻辑密集型 Crackme、PIE/剥离符号批量变种、快速验证可达性 | 遇路径爆炸、密码学、未建模库函数或符号内存查表时容易卡死或出假解 |
| **混合协同（Hybrid RE）** | **人工看清骨架 + CFG 导航 + Hook 替换难点 + 定点符号求解** | **真实世界软件逆向、固件漏洞验证、复杂 Binary Bomb 与大型 CTF** | 需要同时掌握底层汇编逆向与符号执行调优技巧（本课程核心培养目标） |

> [!WARNING]
> **常见坑点与避坑指南（No-Rev 调试必看）**
> 1. **`str` 与 `bytes` 类型混用导致 `TypeError`**：在 Python 3 下，`state.posix.dumps(1)` 返回的是 **`bytes`** 对象！在谓词里必须写 `b"ACCESS_OK" in state.posix.dumps(1)`，千万不能漏掉前缀 `b`。
> 2. **输出进了 `stderr`（fd 2）而不是 `stdout`（fd 1）**：不少命令行工具习惯用 `fprintf(stderr, "Error...")` 打印报错信息。如果你只监听 `dumps(1)`，会发现 `avoid` 谓词永远不触发！遇到异常时请同时检查 `state.posix.dumps(2)`。
> 3. **未排除 `\x00` 导致 `argv` 或字符串被提前截断**：如果给 `argv[1]` 分配了 16 字节符号向量却不限制不能出现 `\x00` 字节，Z3 可能会在中间位置填入 `\x00`，导致程序里的 `strlen()` 只算到一半，或者求出的输入无法通过终端命令行参数正常传递。养成对字符型输入显式添加 `0x20 <= byte <= 0x7e`（或至少 `byte != 0`）约束的好习惯！
> 4. **开启 `LAZY_SOLVES` 后未校验 `state.satisfiable()`**：启用 `LAZY_SOLVES` 后，`angr` 在分支处不会立即调用 Z3 剔除逻辑矛盾（`UNSAT`）路径，导致不可达路径也会进入 `deadended` 或流向后续谓词（例如 `norev_gatekeeper.c` 经 `-O2` 编译后，`check_stage_a` 末尾多余约束的失败分支已为 `UNSAT` 却仍会进入 `deadended`）。因此**只要开启了 `LAZY_SOLVES`，对任何 `found` / `deadended` 状态执行 `posix.dumps()` 或 `solver.eval()` 前都必须先检查 `state.satisfiable()`**，避免在含符号输出或复杂路径汇聚场景中抛出 `SimUnsatError` 或误认不可达路径。

---

## 课后动手小练习

### 练习 1：把实验 A 改造为 `deadended` 模式，并分析两种模式的适用边界
请把实验 A 中的 `solve_stdin_norev.py` 改写为**不传递 `find` / `avoid` 谓词**、改用 `simgr.run()` 跑完所有路径后再扫描 `simgr.deadended` 的版本。然后思考：
1. 在 `norev_gatekeeper` 这种无循环、浅分支的程序里，改成 `simgr.run()` 为什么通常反而比每步调用 `dumps(1)` 更快？
2. 如果目标程序里多加了一句 `while (1) { /* 交互式菜单循环，输入 quit 才退出 */ }`，直接调用 `simgr.run()` 会发生什么灾难？

<details><summary>点击查看参考答案与解析</summary>

1. **改写后的 `deadended` 版本核心代码**：

```python
import angr
import claripy

proj = angr.Project("./norev_gatekeeper", auto_load_libs=False)
chars = [claripy.BVS(f"b{i}", 8) for i in range(12)]
sim_stdin = angr.SimFileStream(
    name="stdin",
    content=claripy.Concat(*chars, claripy.BVV(b"\n")),
    has_end=True,
)
state = proj.factory.entry_state(
    stdin=sim_stdin,
    add_options={angr.options.LAZY_SOLVES},
)
for ch in chars:
    state.solver.add(ch >= 0x20, ch <= 0x7E)

simgr = proj.factory.simulation_manager(state)
simgr.run()  # 跑至所有分支全部终止

for s in simgr.deadended:
    # 开启 LAZY_SOLVES 后，UNSAT 路径也会落入 deadended，取值前必须先校验可满足性
    if not s.satisfiable():
        continue
    if b"RESULT: ACCESS_OK" in s.posix.dumps(1):
        ans = s.solver.eval(claripy.Concat(*chars), cast_to=bytes)
        print("Solved:", ans.decode("ascii"))
        break
```

2. **性能与边界分析**：
   - 在浅分支无循环程序里，`simgr.run()` 避免了每个基本块都回调 Python 谓词并反复调用 `dumps(1)`，只需在最后对寥寥数条已终止状态做一次 `stdout` 检查，往往更快更干脆。
   - 但如果程序存在 `while (1)` 交互菜单或无界循环，`simgr.run()` 的语义是“一直步进直到 `active` 队列完全清空”，状态永远不会进入 `deadended`，程序将无限循环并不断分叉直至耗尽内存（OOM）。此时必须配合 `explore(find=...)`、`LoopSeer` 或手动限制最大步数 `simgr.run(n=200)`。

</details>

### 练习 2：避免 `avoid` 谓词“误杀”与提前剪枝策略
假设某个目标程序的完整正常输出序列如下：
- 启动时先打印：`"[INFO] Rejecting weak inputs automatically..."`
- 校验失败时打印：`"[STATUS] Rejected!"`
- 校验成功时打印：`"[STATUS] Accepted!"`

如果某位初学者偷懒把剪枝谓词写成：
```python
avoid = lambda s: b"Reject" in s.posix.dumps(1)
```
请问运行 `simgr.explore(find=..., avoid=avoid)` 会出现什么结果？应该如何修改才能既安全又高效？

<details><summary>点击查看参考答案与解析</summary>

1. **后果**：**所有路径（包括唯一正确的成功路径）都会在程序刚启动打印第一行 `[INFO] Rejecting weak inputs automatically...` 时被瞬间“误杀”！** 因为 `b"Reject"` 是 `b"Rejecting"` 的子串，导致 `avoid` 谓词在真正到达校验逻辑之前就返回 `True`，最终 `simgr.found` 为空，所有状态全躺在 `simgr.avoid` 里。
2. **修正原则**：
   - 选取**仅在最终判定分支出现、绝不会与横幅提示语重合的完整特征前缀**，例如 `b"[STATUS] Rejected!"` 和 `b"[STATUS] Accepted!"`；
   - 在写完 No-Rev 脚本却意外返回空解时，第一时间打印 `len(simgr.avoid)` 并查看 `simgr.avoid[0].posix.dumps(1)`，一眼就能排查出是不是 `avoid` 关键词写得太宽泛导致了误杀。

</details>

### 练习 3：两大经典符号执行异常症状诊断（CPU 100% 卡死 vs OOM 内存爆炸）
你在对两个未知 ELF 样本做 No-Rev 探索时，每隔 5 秒打印一次 `simgr` 状态，观察到了两种截然不同的故障现象：
- **现象甲**：脚本运行 10 分钟，终端始终显示 `<SimulationManager with 1 active>`（活跃状态数一直为 1），但单核 CPU 占用率持续 100%，内存几乎不涨。
- **现象乙**：脚本运行不到 15 秒，终端显示 `<SimulationManager with 3842 active>`，内存占用从 200 MB 飙升到 12 GB 并触发系统 OOM Kill。

请分析现象甲与现象乙分别对应什么底层瓶颈，以及下一步最应该采取什么排查与干预手段？

<details><summary>点击查看参考答案与解析</summary>

- **现象甲（`active: 1` + CPU 100% + 内存平稳）→ 求解器复杂度瓶颈（Constraint Solving Bottleneck）或单路径长循环**：
  - 典型成因：程序内部在单条路径上执行了密集的非线性运算（如 SHA-256 / AES / 大循环乘法哈希），或者陷入了由具体值控制的超长计算循环（如百万次空循环延迟），导致 Z3 求解单条路径约束耗时极长，或者 angr 慢吞吞地一步步解释超长循环。
  - 排查手段：给 `simgr.step()` 加简单日志打印当前 `state.addr`，若卡在同一个地址不动，说明正在等 Z3 解一条极难约束（需人工反汇编该位置识别是否遇到了密码学算法，改用 Hook 或算法分析）；若地址在几个块间反复绕圈，说明掉进了长循环（可 Hook 跳过耗时循环或使用 `LoopSeer`）。

- **现象乙（`active` 数量指数暴涨 + 内存迅速耗尽）→ 典型路径爆炸（Path Explosion）**：
  - 典型成因：符号输入触发了大量嵌套条件分支、受符号控制的循环、或符号数组索引（将在下一课 Module 04 详解），每一步都把状态一分为二，状态副本数呈 $2^N$ 膨胀。
  - 排查手段：
    1. 改用 **DFS（深度优先搜索）** 探索技术（`simgr.use_technique(angr.exploration_techniques.DFS())`）先压住内存，观察到底在哪个地址疯狂分叉；
    2. 结合 `CFGFast` + `LoopSeer` 限制循环展开次数；
    3. 回到反汇编器人工审视高频分叉点，添加更精准的 `avoid` 剪枝地址，或用自定义 Hook / `SimProcedure` 摘要化替代引起分叉的辅助函数。

</details>

<!-- NEXT_STEP_NAV_START -->
---

> ⬅️ 上一课：[angr 控制流图自动恢复与静态分析实战：CFGFast、CFGEmulated 与…](./11-re3201-03-angr-05-cfg.md) ｜ 📖 [本课目录](./README.md) ｜ ➡️ 下一课：[符号内存核心原理导论：从寄存器建模到 SimMemory 与具象化策略](./13-re3201-04-symmem-01-intro.md)
