# 模块 5：单步执行、寄存器/内存读写与反编译视图联动调试实战（OST2 Dbg1102 — Module 5: Stepping, Registers, Memory & Decompiler-Sync Debugging）

> 📍 **当前位置**：[首页](../../README.md) › [🧭 通关向导](../../LEARNING-PATH.md) › [阶段 3](../README.md) › [3.4 Ghidra 系统课（OST2 Dbg1102）](./README.md) › 第 5 / 5 课

> | 项目 | 内容 |
> | :--- | :--- |
> | **所属阶段** | [阶段 3：建立逆向思维 + 核心免费工具（Ghidra / GDB）](../README.md) |
> | **所属课程** | [3.4 OST2 系统课 — Debuggers 1102: Introductory Ghidra](./README.md)（第 5 / 5 课） |
> | **原视频 / 课程直达** | [OST2 Dbg1102 — Module 5: Stepping, Registers, Memory & Decompiler-Sync Debugging](https://p.ost2.fyi/courses/course-v1:OpenSecurityTraining2+Dbg1102_IntroGhidra+2024_v2/about) |
> | **时长 / 章节范围** | OST2 官网课程模块（Module 5，全课终章） |
> | **前置知识** | 已完成本课程模块 1–4（Ghidra 工程创建、CodeBrowser 静态界面、Debugger 后端架构、测试程序 `fibber` / `echo` 编译与断点控制）及阶段 2 x86-64 寄存器与栈帧基础 |
> | **资料溯源与严谨度** | 基于本集原课程元数据（OST2 Dbg1102 2024_v2）、Ghidra 官方 Debugger 核心机制文档与对应逆向技术原理编写，并辅以本地自编译等价教学示例（`fibber.c` / `echo.c`）在 x86-64 Linux 下的实测输出；原课程逐帧演示画面与具体偏移请对照 OST2 官网课程 |

## 本节学习目标

学完本课程终章后，你将能够：

1. **精准掌控 4 种核心执行流控制操作**：理解 `Step Into`、`Step Over`、`Step Out (Finish)` 与 `Resume` 在 CPU 指令层面（`RIP`、`CALL`、`RET`）和调用栈层面的本质差异，并在递归函数 `fibbonacci` 上熟练切换。
2. **打通静态与动态联动的核心引擎**：理解 Ghidra 如何通过 **Static Mapping（静态映射）** 抵消 PIE / ASLR 基址偏移，实现 **Dynamic Listing ↔ Static Listing ↔ Decompiler** 三视图实时同步高亮。
3. **完成运行时状态观测与“热修改”**：掌握在 Ghidra Debugger 的 **Control Mode** 中切换只读与可编辑状态（`Control Target`），在 **Registers**、**Memory（Dynamic Bytes）** 和 **Watches** 窗口中读取并实时修改寄存器与栈内存数据。
4. **善用 Trace 时间轴与内置 Terminal**：了解 Ghidra 独有的 **Time / Snapshots（历史快照）** 回溯能力，以及如何在 GUI 之外通过内置 **Terminal** 直接向底层 GDB / WinDbg 发送原生命令。
5. **形成完整的动静结合逆向工作流**：在静态反编译视图中重命名变量、标注类型，并结合动态运行时的真实寄存器与内存值交叉验证逻辑假设，为后续 CMU Binary Bomb、Crackme 与软件安全分析打下扎实功底。

---

## 核心英文术语对照表

| 英文术语 | 中文含义 | 本课核心理解 |
| :--- | :--- | :--- |
| **Step Into** | 单步步入 | 执行下一条机器指令（等价 GDB `si`）；若当前指令为 `CALL`，则进入被调函数内部第一条指令处暂停 |
| **Step Over** | 单步步过 | 执行下一条机器指令（等价 GDB `ni`）；若当前指令为 `CALL`，则将整个子函数当作原子操作跑完，停在 `CALL` 的下一条指令 |
| **Step Out / Finish** | 步出函数 | 持续运行直到当前函数执行 `RET` 返回给调用者（等价 GDB `finish`），常用于误入库函数或深层递归后快速脱身 |
| **Dynamic Listing** | 动态反汇编视图 | 展示目标进程**当前真实虚拟内存**中的反汇编代码，默认追踪程序计数器（Track Program Counter / `RIP`） |
| **Static Listing** | 静态反汇编视图 | 展示导入 Ghidra 数据库中的静态反汇编代码，保留你添加的所有函数名、注释、标签和数据类型 |
| **Static Mapping** | 静态-动态地址映射 | 记录静态二进制基址（如 `0x00100000`）与进程运行时加载基址（如 `0x555555554000`）的映射表，是反编译器同步联动的前提 |
| **Decompiler Sync** | 反编译视图联动 | 当进程在断点或单步处暂停时，Decompiler 窗口自动定位并高亮与当前 `RIP` 对应的伪 C 语句 |
| **Control Mode** | 控制模式 | Ghidra Debugger 决定“编辑与单步动作发往何处”的开关，常见选项包含 `Control Target`（实时控制进程）、`Emulate`（P-code 仿真）与 `Read-Only`（只读查看） |
| **Dynamic Bytes / Memory** | 动态内存（字节）视图 | 以十六进制与 ASCII 形式展示目标进程实时虚拟内存页（栈、堆、数据段），开启编辑模式后可直接覆写可写内存 |
| **Watches** | 监视表达式窗口 | 使用 Ghidra 内部 **SLEIGH** 语法实时计算并展示寄存器、栈偏移或指针解引用结果（如 `*:4 (RBP-0x14)`） |
| **Stack (Call Stack)** | 调用栈窗口 | 展示当前线程从 `main` 到当前暂停函数的完整栈帧链（Frame `#0`, `#1`, `#2`...），点击不同栈帧可回看调用者上下文 |
| **Trace / Snapshot** | 调试轨迹与快照 | Ghidra 将每次暂停时的寄存器与已读取内存按时间点存入 Trace 数据库，允许通过 **Time** 窗口回看历史状态 |

---

## 一、从断点到全景掌控：为什么 Ghidra 联动调试是“降维打击”？

在[上一课（模块 4）](./04-compiling-targets-and-breakpoints.md)中，你已经亲手编译过迭代版 `fibber` 与交互版 `echo` 靶标，学会了在 Ghidra Debugger 中通过 GDB/WinDbg 后端启动目标程序，并成功命中断点停在 `main` 函数入口。

但**停在断点只是开始**。纯命令行 GDB 虽然轻快，但在面对没有源码、去除符号（stripped）的二进制文件时，分析者往往要在“终端看原始汇编”和“脑内拼凑 C 语言逻辑”之间反复切换。而 **Ghidra Debugger** 最大的威力，就是把**静态反编译分析（CodeBrowser）**与**动态进程控制（GDB / WinDbg）**缝合在同一个工作台里。

### 1.1 Ghidra 动静联动的数据流架构

每当你点击一次单步按钮，Ghidra 内部的 `DebuggerControlPlugin` 会完成如下闭环：

```mermaid
flowchart LR
    A["用户点击控制按钮 Step Into / Over / Out"] --> B["DebuggerControlPlugin 向 GDB 或 WinDbg 发送指令"]
    B --> C["目标进程单步执行并停在新的 RIP 地址"]
    C --> D["Trace 数据库记录新时间快照与状态差异"]
    D --> E["Dynamic Listing 追踪 PC 刷新实时汇编"]
    D --> F["Registers 与 Memory 视图高亮变化数值"]
    E --> G["Static Mapping 换算运行时地址到静态偏移"]
    G --> H["Static Listing 与 Decompiler 同步高亮伪 C 语句"]
```

### 1.2 联动调试工作台视图布局一览

进入 Ghidra **Debugger** 工具（蓝色小虫子图标），以 PIE 样本 `fibber_pie` 在 `fibbonacci(3)` 刚算完 `fib(2) + fib(1)` 并停在 `0x555555555182` 的瞬间为例，核心面板的联动关系如下：

```text
┌──────────────────────────────────────────────────────────────────────────────┐
│  工具栏: [Resume ▶] [Interrupt ⏸] [Step Into ⤵] [Step Over ⤴] [Step Out ↱]   │
│          Control Mode: [ Control Target (Edits) ▼ ]   Thread: Thread 1       │
├─────────────────────────────┬──────────────────────────┬─────────────────────┤
│  Dynamic Listing (实时内存)  │  Static Listing (静态库)  │ Decompiler (伪 C)   │
│  0x555555555182 MOV RBX,... │  0x00101182 MOV RBX,...  │ return fibbonacci.. │
│  ◀── 追踪当前 PC (RIP) ──▶  │  ◀── Static Mapping ──▶  │ ◀── 同步高亮当前行   │
├─────────────────────────────┼──────────────────────────┼─────────────────────┤
│  Registers (变化值标红)      │  Stack (调用栈帧)         │ Watches (表达式监视) │
│  RIP = 0x555555555182       │  #0 fibbonacci()         │ *:4 (RBP-0x14) = 3  │
│  RBX = 0x00000001           │  #1 main()               │ RAX            = 2  │
│  RAX = 0x00000002  [已变]   │  #2 __libc_start_main    │ RBX            = 1  │
├─────────────────────────────┴──────────────────────────┴─────────────────────┤
│  Memory / Dynamic Bytes (十六进制 + ASCII 实时内存)  ｜  Terminal (原生 GDB)   │
│  0x555555556008: 46 69 72 73 74 20 25 75  First %u  ｜  (gdb) info reg rax   │
└──────────────────────────────────────────────────────────────────────────────┘
```

> [!TIP]
> **逆向视角衔接：静态分析的笔记不会白费！**
> 在传统调试器（如原生 GDB）中，你很难为匿名变量 `var_14h` 或函数 `sub_1149` 永久重命名；但在 Ghidra Debugger 中，由于 **Static Mapping** 把动态地址映射回了你的静态工程数据库，**你在静态分析时做的所有变量重命名（`L`）、结构体类型定义（`Ctrl+L`）与注释（`;`），都会在动态调试时实时呈现在 Decompiler 与 Static Listing 中**。动静结合的本质就是“静态建构语义模型，动态填充真实数值”。

---

## 二、准备本地可复现实验目标（`fibber.c` 与 `echo.c`）

为了让你在不依赖外部环境的情况下 100% 复现本课所有操作，我们在 Linux 终端准备与 OST2 Dbg1102 模块 5 核心主题一一对应的两个最小化 C 教学靶场：

- **`fibber.c`**：递归计算斐波那契数列，用来演练 **Step Into / Over / Out**、观察递归**调用栈（Stack）**生长以及**热修改寄存器返回值**；
- **`echo.c`**：将字符串拷贝到栈缓冲区并输出，用来演练 **Memory（Dynamic Bytes）** 实时内存读取、指针解引用与**热修改内存字符串**。

> [!NOTE]
> **与模块 4 实验源码的差异提示**：模块 4 的 `fibber.c`（迭代版 `calc_fib(int n)`）与 `echo.c`（多行交互版 `process_line(const char *msg, int count)`）侧重演练命令行参数传递、stdin 交互与基本断点；而本课为重点演练**递归调用栈帧生长**与**单栈缓冲区字符串热修改**，特意改用了下面的递归版 `fibbonacci(unsigned int n)` 与单缓冲版 `echo_message(char *msg)`，并额外提供关闭 PIE（`-fno-pie -no-pie`）的版本方便逐地址核对汇编。**请勿直接沿用模块 4 的编译产物**，建议新建独立目录（如 `~/ost2_dbg1102_lab/mod05/`）重新保存、编译并导入 Ghidra，以免函数名、断点偏移或程序输出与下文对不上。

### 2.1 实验源码与编译脚本

```c
/* fibber.c — 用于练习单步控制、递归栈帧追踪与寄存器读写 */
#include <stdio.h>

/* 递归计算第 n 项斐波那契数：n<=1 直接返回，否则递归拆分为两支 */
unsigned int fibbonacci(unsigned int n) {
    if (n <= 1) {
        return n;
    } else {
        return fibbonacci(n - 1) + fibbonacci(n - 2);
    }
}

int main(void) {
    unsigned int n = 8;  /* 计算前 8 项，便于观察循环与递归栈深 */
    printf("First %u elements of the Fibonacci sequence:\n", n);
    for (unsigned int i = 0; i < n; i++) {
        unsigned int val = fibbonacci(i);  /* 关键断点位置：观察 CALL/RET */
        printf("fib(%u) = %u\n", i, val);
    }
    return 0;
}
```

```c
/* echo.c — 用于练习动态内存查看、栈缓冲区定位与运行时内存修改 */
#include <stdio.h>
#include <string.h>

/* 打印传入的字符串指针：在入口处检查 RDI 指向的实时内存 */
void echo_message(char *msg) {
    printf("[ECHO] %s\n", msg);
}

int main(int argc, char **argv) {
    char buffer[64];  /* 位于 main 栈帧中的可写缓冲区（rw-p 权限） */
    if (argc > 1) {
        /* 使用 strncpy + 手动补 '\0'，避免缓冲区溢出 */
        strncpy(buffer, argv[1], sizeof(buffer) - 1);
        buffer[sizeof(buffer) - 1] = '\0';
    } else {
        strcpy(buffer, "Hello_Ghidra_Debugger!");
    }
    echo_message(buffer);  /* 关键断点位置：打印前热修改 buffer 内存 */
    return 0;
}
```

在终端中编译并验证（建议同时编译一份关闭 PIE 的 `fibber_bin` 便于核对地址，再编译一份默认开启 PIE 的 `fibber_pie` 用于演练 **Static Mapping**）：

```bash
# 1. 新建独立实验目录（避免覆盖模块 4 的同名产物）并编译关闭 PIE 的版本（地址固定，便于对照指令）
mkdir -p ~/ost2_dbg1102_lab/mod05 && cd ~/ost2_dbg1102_lab/mod05
# （将上方源码保存为当前目录下的 fibber.c 与 echo.c 后执行编译）
gcc -O0 -g -fno-pie -no-pie fibber.c -o fibber_bin
gcc -O0 -g -fno-pie -no-pie echo.c   -o echo_bin

# 2. 编译默认开启 PIE（位置无关可执行文件）的版本，用于演练 ASLR / Static Mapping
gcc -O0 -g fibber.c -o fibber_pie

# 3. 试运行确认正常输出
./fibber_bin
./echo_bin
```

预期实测输出：

```text
First 8 elements of the Fibonacci sequence:
fib(0) = 0
fib(1) = 1
fib(2) = 1
fib(3) = 2
fib(4) = 3
fib(5) = 5
fib(6) = 8
fib(7) = 13
[ECHO] Hello_Ghidra_Debugger!
```

将编译好的 `fibber_bin`、`echo_bin`、`fibber_pie` 导入 Ghidra 项目并运行自动分析（Auto-Analyze），再在 **Debugger** 工具中打开它们。

---

## 三、单步执行控制：Step Into、Step Over 与 Step Out 深度拆解

在 Ghidra Debugger 中，当你点击 **Configure and Launch（蓝色小虫子按钮）** 启动目标（Linux 选 `gdb`，Windows 选 `dbgeng`）并在 `main` 中的 `CALL fibbonacci` 处下断点并命中断点后，顶部的执行控制工具栏（`DebuggerControlPlugin`）会激活以下 5 个核心动作：

| Ghidra 工具栏动作 | 底层 GDB 等价命令 | 底层 WinDbg 等价命令 | 对 `RIP` 与调用栈的影响 | 典型使用场景 |
| :--- | :--- | :--- | :--- | :--- |
| **Resume** | `continue` (`c`) | `g` | 持续运行直到下一个断点、异常或退出 | 跳过已知逻辑，直奔下一个目标断点 |
| **Interrupt** | `Ctrl+C` / `interrupt` | `Ctrl+Break` | 强制暂停正在运行的目标进程 | 程序疑似陷入死循环或等待输入时强行中断 |
| **Step Into** | `stepi` (`si`) | `t` (Trace) | 执行 1 条机器指令；遇到 `CALL` 则**钻入**函数内部 | 需要深入分析未知子函数（如解密/校验逻辑） |
| **Step Over** | `nexti` (`ni`) | `p` (Step) | 执行 1 条机器指令；遇到 `CALL` 则**跨过**整个函数 | 跳过标准库函数（如 `printf`、`strlen`）或已看懂的函数 |
| **Step Out (Finish)** | `finish` | `gu` (Go Up) | 运行至当前函数 `RET`，停在调用者的下一条指令 | 不小心 `Step Into` 进了库函数或深层递归，立刻返回上层 |

> [!TIP]
> **逆向效率技巧：为 Ghidra 单步操作绑定顺手的快捷键！**
> 与 x64dbg / IDA / Visual Studio 不同，**Ghidra Debugger 默认没有为 `Step Into`、`Step Over`、`Step Out` 和 `Resume` 绑定功能键（F7/F8/F9）**。强烈建议首次使用时前往 `Edit → Tool Options → Key Bindings`，搜索 `Step Into`、`Step Over`、`Step Out`、`Resume`，按你的习惯绑定（例如沿用 x64dbg/IDA 风格：`F7` = Step Into、`F8` = Step Over、`Ctrl+F9` = Step Out、`F9` = Resume），调试手感会立刻提升一个档次。

### 3.1 对照真实反汇编理解单步行为（`fibber_bin` 实测）

先用 `objdump -d -M intel fibber_bin`（或在 Ghidra 的 **Static Listing** 中）查看 `main` 调用 `fibbonacci` 的关键片段（以下为 Ubuntu 24.04 x86-64 GCC 13.3 实测汇编）：

```nasm
; === main 中调用 fibbonacci 的关键片段 ===
004011a5:  mov    eax, DWORD PTR [rbp-0xc]    ; 取出循环变量 i 存入 EAX
004011a8:  mov    edi, eax                    ; 按 System V ABI，第 1 参数放入 EDI
004011aa:  call   0x401136 <fibbonacci>       ; <-- 断点设在这里！压入返回地址 0x4011af 并跳转
004011af:  mov    DWORD PTR [rbp-0x4], eax    ; 将 fibbonacci 返回值(EAX)存入局部变量 val
004011b2:  mov    edx, DWORD PTR [rbp-0x4]    ; 准备 printf 的第 3 参数 val -> EDX

; === fibbonacci 函数入口 ===
00401136:  endbr64                            ; Intel CET 控制流完整性间接跳转标记
0040113a:  push   rbp                         ; 保存调用者帧指针
0040113b:  mov    rbp, rsp                    ; 建立新栈帧
0040113e:  push   rbx                         ; 保存被调用者保存寄存器 RBX（暂存 fib(n-1)）
0040113f:  sub    rsp, 0x18                   ; 分配局部栈空间
00401143:  mov    DWORD PTR [rbp-0x14], edi   ; 将参数 n 保存到 [rbp-0x14]
00401146:  cmp    DWORD PTR [rbp-0x14], 0x1   ; 判断 n <= 1 ？
0040114a:  ja     0x401151                    ; 无符号大于 1 则走递归分支
```

### 3.2 动手演练：在 `0x4011aa` 处体会三种单步与 `Stack` 窗口

当程序停在 `0x4011aa`（`call 0x401136 <fibbonacci>`）时，我们在 Ghidra 工具栏依次执行动作（括号内为 Ghidra 底层向 **Terminal** 中的 GDB 后端发送的等价指令与实测回显）：

```text
# 步骤 1：命中断点 0x4011aa，查看即将执行的指令与核心寄存器
(gdb) x/4i $rip
=> 0x4011aa <main+53>:  call   0x401136 <fibbonacci>
   0x4011af <main+58>:  mov    DWORD PTR [rbp-0x4],eax
   0x4011b2 <main+61>:  mov    edx,DWORD PTR [rbp-0x4]
   0x4011b5 <main+64>:  mov    eax,DWORD PTR [rbp-0xc]

(gdb) info registers rip rsp rbp rdi rax
rip            0x4011aa            0x4011aa <main+53>
rsp            0x7fffffffd220      0x7fffffffd220
rbp            0x7fffffffd230      0x7fffffffd230
rdi            0x0                 0           # 当前传参 i = 0
rax            0x0                 0

# 步骤 2：点击 Ghidra 的 [Step Into]（底层等价 si）
(gdb) si
=> 0x401136 <fibbonacci>:       endbr64
   0x40113a <fibbonacci+4>:     push   rbp
   0x40113b <fibbonacci+5>:     mov    rbp,rsp
   0x40113e <fibbonacci+8>:     push   rbx
   0x40113f <fibbonacci+9>:     sub    rsp,0x18

# 观察 Stack 窗口（底层等价 bt）：已压入新的栈帧 #0，#1 记录了返回地址 0x4011af
(gdb) bt
#0  fibbonacci (n=0) at fibber.c:3
#1  0x00000000004011af in main () at fibber.c:15

# 步骤 3：点击 Ghidra 的 [Step Out / Finish]（底层等价 finish）
(gdb) finish
0x00000000004011af in main () at fibber.c:15
Value returned is $1 = 0

(gdb) info registers rip rax
rip            0x4011af            0x4011af <main+58>   # 精准回到 CALL 的下一条指令
rax            0x0                 0                     # 函数返回值存放在 EAX/RAX
```

如果在 `0x4011aa` 处点击的是 **`Step Over`**，你会发现程序不会停在 `0x401136`，而是直接“一步跨越”整个递归计算过程，直接停在 `0x4011af`，同时 `RAX` 中已经装载好了 `fibbonacci(i)` 的计算结果！

在 `i = 4` 时多次点击 `Step Into`，观察 Ghidra 的 **Stack** 窗口，你会清晰看到递归栈帧层层堆叠与回退：

```text
高地址  +----------------------------------------+
        | main() 栈帧                             |  Frame #3 (返回地址: __libc_start_main)
        |   局部变量 n=8, i=4, val                |
        +----------------------------------------+
        | fibbonacci(n=4) 栈帧                    |  Frame #2 (返回地址: 0x4011af)
        |   [rbp-0x14] = 4, 保存的 rbx            |
        +----------------------------------------+
        | fibbonacci(n=3) 栈帧                    |  Frame #1 (返回地址: 0x40115e)
        |   [rbp-0x14] = 3, 保存的 rbx            |
        +----------------------------------------+
低地址  | fibbonacci(n=2) 栈帧   <-- 当前 RSP/RBP |  Frame #0 (返回地址: 0x40115e)
        +----------------------------------------+
```

点击 Ghidra **Stack** 窗口中的任意历史帧（如双击 `Frame #2`），**Dynamic Listing**、**Registers** 与 **Decompiler** 都会同步切换去显示那一帧的返回位置与上下文！

> [!WARNING]
> **新手高频踩坑 1：对 `printf@plt` 误点 `Step Into` 掉进动态链接器深渊！**
> 在 Linux ELF 程序中，首次调用 `printf`、`puts` 等共享库函数时，会先跳入 `.plt` 桩代码，再进入动态链接器 `ld-linux-x86-64.so.2` 的 `_dl_runtime_resolve` 解析真实地址。如果你在 `call printf@plt` 处不小心点了 `Step Into`，**Dynamic Listing** 会瞬间跳到 `0x7ffff7fcxxxx` 的系统库汇编里，且 **Decompiler** 因为没有导入 `ld.so` 静态程序而失去同步。
> **快速脱身法**：不要慌张狂点单步！直接点击 **`Step Out (Finish)`** 弹出当前库函数，或者在 **Static Listing** 中右键 `call printf@plt` 的下一条指令选择 `Run to Cursor` / 设临时断点后 `Resume`。

---

## 四、运行时读写寄存器与内存：让程序按你的意志运行

逆向调试不只是“被动围观”，更强大的能力是**在暂停瞬间主动改写进程状态**——例如在分析软件逻辑分支时，临时改写某个比较结果或函数返回值，验证隐藏分支（如错误提示路径、未触发的调试逻辑）会执行什么行为，而无需重新编译或永久破坏磁盘上的原文件。

### 4.1 关键开关：`Control Mode`（只读 vs 控制目标编辑）

在尝试修改寄存器或内存之前，必须先确认 Ghidra Debugger 工具栏中的 **Control Mode** 下拉菜单：

- **`Control Target (Edits)` / `Control Target`**：你的单步操作与寄存器/内存修改会**真实发送给后端调试器（GDB / WinDbg）并改写活体目标进程**。
- **`Control Target (Read-Only)` / `Read-Only`**：保护模式，防止手滑误改寄存器或内存字节。
- **`Emulate`**：脱离真实目标进程，改用 Ghidra 内置的 P-code 仿真器基于当前快照在沙箱中推演后续指令（不影响真实进程）。

> [!WARNING]
> **新手高频踩坑 2：寄存器和内存窗口怎么改不了值？**
> 很多初学者在 **Registers** 或 **Memory (Dynamic Bytes)** 窗口双击数值后发现键盘毫无反应，通常只有两个原因：
> 1. 顶部 **Control Mode** 处于 `Read-Only` 状态，或对应窗口右上角的 **Enable Edits（铅笔/编辑锁定图标）** 未开启；
> 2. 你试图修改的**内存页没有写权限**（例如 `.text` 代码段为 `r-xp`、`.rodata` 常量字符串段为 `r--p`）。在操作系统的页面权限保护下，栈内存（`[stack]`）与堆内存（`[heap]`）拥有 `rw-p` 读写权限可直接改写；若需经由调试器修改只读页，底层依赖 `ptrace`（Linux）或 `WriteProcessMemory`（Windows）的特权覆盖，某些环境下会受内核策略或权限限制。

### 4.2 实战 1：在 `fibber_bin` 中热修改寄存器 `RAX`（篡改返回值）

**目标**：让 `fib(0)` 的打印结果从 `0` 变成 `999`（十六进制 `0x3e7`），亲眼验证 `EAX/RAX` 作为 x86-64 函数返回值寄存器的作用。

**Ghidra GUI 操作步骤**：
1. 在 `fibber_bin` 的 `0x4011aa`（`call fibbonacci`）处设断点并运行至命中断点（此时 `i = 0`）。
2. 点击 **`Step Over`**，程序停在 `0x4011af`（`mov DWORD PTR [rbp-0x4], eax`）。此时 `fibbonacci(0)` 刚返回，结果 `0` 还在 `RAX` 里，尚未写入局部变量 `val`。
3. 确认工具栏 **Control Mode** 为 `Control Target`（且 **Registers** 面板允许编辑）。
4. 打开 **Registers** 窗口（`Window → Debugger → Registers`），找到 `RAX`，双击其 `Value` 列，输入 `3e7`（即十进制 `999`）并按回车。此时 `RAX` 一行会变为高亮色。
5. 点击 **`Resume`**（或单步走过 `printf`），观察目标程序终端输出！

**底层 GDB Terminal 等价命令与实测输出**：

```text
# 停在 0x4011af，即将把 EAX 存入局部栈变量 [rbp-0x4]
(gdb) info registers rip rax
rip            0x4011af            0x4011af <main+58>
rax            0x0                 0

# 热修改 EAX 为 999 (0x3e7)
(gdb) set $eax = 999
(gdb) info registers rax
rax            0x3e7               999

# 继续执行，printf 读取被改写后的 val 并输出！
(gdb) c
fib(0) = 999
```

你看！磁盘上的 `fibber_bin` 一个字节都没动，我们仅仅在寄存器把结果交给栈变量前的那一微秒改写了 `EAX`，就成功改变了程序行为。

### 4.3 实战 2：在 `echo_bin` 中读取并热修改栈内存字符串

接下来切换到 `echo_bin`，演练如何借助 **Registers**、**Memory（Dynamic Bytes）** 和 **Watches** 定位并修改内存中的字符串。

先看 `echo_bin` 在调用 `echo_message(buffer)` 之前的反汇编（实测输出）：

```nasm
; === echo_bin 中 main 准备调用 echo_message 的汇编 ===
004011ec:  lea    rax, [rbp-0x50]                 ; 计算栈缓冲区 buffer[64] 的首地址
004011f0:  movabs rdx, 0x68475f6f6c6c6548         ; 编译器把 "Hello_Gh" 优化成 8 字节立即数写入
...
00401219:  lea    rax, [rbp-0x50]                 ; 再次取得 buffer 首地址
0040121d:  mov    rdi, rax                        ; 第 1 参数 msg = buffer 放入 RDI
00401220:  call   0x401176 <echo_message>         ; <-- 断点设在这里！
```

**Ghidra GUI 操作步骤**：
1. 在 `echo_bin` 的 `0x401220`（`call echo_message`）处下断点并启动调试，命中断点暂停。
2. 在 **Registers** 窗口查看 `RDI` 的值（本机实测为 `0x7fffffffd1e0`）。
3. 打开 **Memory**（或 **Dynamic Bytes**）窗口（`Window → Debugger → Memory`），按快捷键 `G`（Go To），输入 `0x7fffffffd1e0` 跳转——也可以在 **Registers** 窗口右键 `RDI` 直接追踪指针。
4. 此时你能看到从 `0x7fffffffd1e0` 开始的 23 个字节正是 ASCII 字符串 `"Hello_Ghidra_Debugger!\0"`：
   - `48 65 6c 6c 6f 5f 47 68` → `Hello_Gh`
   - `69 64 72 61 5f 44 65 62` → `idra_Deb`
   - `75 67 67 65 72 21 00` → `ugger!\0`
5. 开启 **Memory** 窗口的 **Enable Edits** 按钮（同时保证 Control Mode 为 `Control Target`），将光标放在 `0x7fffffffd1e0` 的首字节 `48` 上，直接覆写为 `"Patched_RAM\0"` 对应的十六进制字节：
   `50 61 74 63 68 65 64 5f 52 41 4d 00`（**切记写入第 12 字节的 `00` 空终止符**——原串 `"Hello_Ghidra_Debugger!"` 的前 11 字节为 `"Hello_Ghidr"`，第 12 字节索引 11 处为 `"Ghidra"` 末尾的 `'a'`（`0x61`）；写入 `0x00` 恰好覆盖该 `'a'` 从而截断后续字节，若漏写 `00`，`printf("%s")` 会继续往后把残留字符 `"a_Debugger!"` 一并打印出来，输出 `"Patched_RAMa_Debugger!"`！）。
6. 点击 **`Resume`**，观察程序输出！

**底层 GDB Terminal 等价命令与实测输出**：

```text
# 命中断点 0x401220，查看参数指针 RDI 及其指向的内存
(gdb) info registers rdi
rdi            0x7fffffffd1e0      140737488343520

# 以字符串和 24 字节十六进制两种格式读取目标内存
(gdb) x/s $rdi
0x7fffffffd1e0: "Hello_Ghidra_Debugger!"
(gdb) x/24xb $rdi
0x7fffffffd1e0: 0x48 0x65 0x6c 0x6c 0x6f 0x5f 0x47 0x68
0x7fffffffd1e8: 0x69 0x64 0x72 0x61 0x5f 0x44 0x65 0x62
0x7fffffffd1f0: 0x75 0x67 0x67 0x65 0x72 0x21 0x00 0x00

# 在线热覆写栈内存（共 12 字节：11 个可见字符 + 1 个 '\0' 终止符）
(gdb) set {char[12]}($rdi) = "Patched_RAM"

# 核对内存变化：前 12 字节已替换，第 12 字节 0x00 提前截断了旧字符串
(gdb) x/s $rdi
0x7fffffffd1e0: "Patched_RAM"
(gdb) x/24xb $rdi
0x7fffffffd1e0: 0x50 0x61 0x74 0x63 0x68 0x65 0x64 0x5f
0x7fffffffd1e8: 0x52 0x41 0x4d 0x00 0x5f 0x44 0x65 0x62
0x7fffffffd1f0: 0x75 0x67 0x67 0x65 0x72 0x21 0x00 0x00

# 放行程序，验证输出已被成功改写
(gdb) c
[ECHO] Patched_RAM
[Inferior 1 (process 54341) exited normally]
```

> [!NOTE]
> **防御性安全视角：细看 `echo_bin` 汇编里的 Stack Canary！**
> 回头看 `echo_bin` 的反汇编，如果你查看 `main` 开头和结尾，会发现编译器自动插桩了 `mov rax, QWORD PTR fs:0x28` → `mov [rbp-0x8], rax`（入栈存入随机金丝雀值）并在 `ret` 前比对，若被篡改则触发 `__stack_chk_fail`。
> 这就是现代编译器的 **Stack Canary（栈保护金丝雀）** 防御机制：我们刚才只安全改写了 `buffer[64]` 内部前 12 字节，没有越界触碰 `[rbp-0x8]`，因此程序正常退出；在软件安全审计中，借助 Ghidra 动静结合检查栈帧布局，可以清晰评估缓冲区边界与栈保护是否开启。

### 4.4 进阶利器：`Watches` 窗口（SLEIGH 表达式监视）

每次单步都要手动算 `RBP - 0x14` 再去 Memory 窗口翻字节太慢了！Ghidra 的 **Watches** 窗口（`Window → Debugger → Watches`）允许你添加自动重算的监视表达式（采用 Ghidra 内部 **SLEIGH** 语法）：

| 监视需求 | SLEIGH 表达式写法 | 推荐 Data Type 设置 | 实际效果 |
| :--- | :--- | :--- | :--- |
| 监视寄存器 `RAX` | `RAX` | `uint` / `ulong` | 实时显示无符号整数值，变化时标红 |
| 监视 `fibbonacci` 参数 `n`（位于 `RBP-0x14` 的 4 字节） | `*:4 (RBP - 0x14)` | `uint` | 每次递归暂停自动解引用并显示当前 `n` |
| 监视 `main` 局部变量 `i`（位于 `RBP-0xc` 的 4 字节） | `*:4 (RBP - 0xc)` | `uint` | 追踪循环进度 |
| 监视 `echo_message` 指针指向的 16 字节字符串 | `*:16 RDI` | `char[16]` | 直接以可读文本预览栈缓冲区内容 |

> **语法小抄**：SLEIGH 中 `*:N (addr)` 表示“从虚拟地址 `addr` 处解引用读取 `N` 字节”，例如 `*:4 (RSP + 8)` 表示读取 `RSP+8` 处的 4 字节整数；双击 Watch 列表中的某一行地址，**Dynamic Listing** 会自动跳转到该内存地址！

---

## 五、反编译视图联动（Decompiler-Sync）与 Static Mapping 原理解密

模块 5 标题中最核心的亮点就是 **Decompiler-Sync Debugging（反编译视图联动调试）**。但在真实逆向工程中，现代 Linux/Windows 可执行文件几乎全部默认开启 **PIE（位置无关可执行文件）+ ASLR（地址空间布局随机化）**——这时为什么 Ghidra 依然能精准地把动态地址 `0x555555555188` 同步到静态反编译器里的 `main()`？

### 5.1 PIE + ASLR 下的地址换算实测（`fibber_pie`）

让我们对比静态 `readelf` 符号表与 GDB 运行时内存映射（`info proc mappings`）的真实数据：

```text
# 1. 静态 ELF 文件中的符号相对偏移（readelf -s fibber_pie）
   fibbonacci : 0x0000000000001149   (Ghidra 默认 PIE 静态基址 0x00100000 -> 0x00101149)
   main       : 0x0000000000001188   (Ghidra 默认 PIE 静态基址 0x00100000 -> 0x00101188)

# 2. 动态进程加载后的内存映射（gdb: info proc mappings）
   Start Addr         End Addr           Size     Offset  Perms  objfile
   0x555555554000     0x555555555000     0x1000   0x0     r--p   .../fibber_pie  <-- 运行时基址
   0x555555555000     0x555555556000     0x1000   0x1000  r-xp   .../fibber_pie  <-- .text 代码段
   0x555555558000     0x555555559000     0x1000   0x3000  rw-p   .../fibber_pie  <-- .data/.bss 段
   0x7ffffffdd000     0x7ffffffff000     0x22000  0x0     rw-p   [stack]

# 3. 实时函数地址验证（gdb: p/x &main, p/x &fibbonacci）
   &main       = 0x555555555188  ==  0x555555554000 (动态基址) + 0x1188 (文件偏移)
   &fibbonacci = 0x555555555149  ==  0x555555554000 (动态基址) + 0x1149 (文件偏移)
```

Ghidra 的 **Modules** 面板会自动读取后端回报的进程内存映射，识别出磁盘模块 `fibber_pie` 对应静态工程里的 `fibber_pie`，从而在后台自动建立一条 **Static Mapping** 规则：

```text
静态地址 = 静态 Image Base (0x00100000) + (当前动态 RIP - 运行时模块基址 0x555555554000)
```

只要这条映射存在，就会触发三大神奇联动：
1. **Dynamic Listing → Static Listing 同步**：每单步执行一条指令，`Dynamic Listing` 在 `0x5555555551xx` 移动，`Static Listing` 自动在 `0x001011xx` 同步移动并用高亮色标出当前执行指令；
2. **Static Listing → Decompiler 同步**：**Decompiler** 窗口自动定位到当前函数，高亮对应的那一行伪 C 代码（甚至精准到某个 `if` 条件表达式或函数调用参数）；
3. **跨视图断点互设**：你可以直接在 **Static Listing**（甚至 **Decompiler** 中选中语句对应的静态地址）按 `K` 键或右键 `Set Breakpoint` 下断点，Ghidra 会自动按 Static Mapping 换算成运行时地址 `0x555555555xxx` 发送给 GDB / WinDbg！即使下次重启进程 ASLR 改变了加载基址，Ghidra 也会自动重新映射断点！

### 5.2 动静融合的最佳逆向姿势：边单步、边重命名、边回溯

当你分析一个**去除符号（stripped）**的未知二进制文件时，最推荐的 Decompiler-Sync 实战节奏是：

1. **静态粗定位**：先用字符串 XREF 找到疑似核心函数 `FUN_00101149` 与 `FUN_00101188`，在 **Decompiler** 中看到一堆 `uVar1`、`param_1`、`local_1c`。
2. **动态下断验证**：在 `FUN_00101188` 入口处设断点，启动调试器停下后，观察 **Decompiler** 高亮行同步跟着单步走。
3. **动态反哺静态语义**：
   - 单步经过一次循环，在 **Registers** / **Watches** 看到 `local_1c` 依次从 `0` 递增到 `7` → 直接在 **Decompiler** 中选中 `local_1c` 按 **`L`** 键重命名为 `loop_idx`；
   - 看到 `FUN_00101149` 返回值序列为 `0, 1, 1, 2, 3, 5, 8, 13` → 按 **`L`** 键把函数名改为 `calc_fibonacci`；
   - 看到 `echo_message` 的 `param_1` 指向栈上可读 ASCII 文本 → 按 **`Ctrl+L`** 将其类型改为 `char *`，变量名改为 `msg_buf`。
4. **善用 `Time` 窗口回看过去**：不小心多按了一次 `Step Over` 错过了寄存器变化？打开 **`Window → Debugger → Time`**，点击前一个时间快照（Snapshot），**Registers**、**Dynamic Listing** 和 **Memory** 会立刻“时光倒流”展示上一步暂停时的记录状态（只读回放），无需重头跑一遍进程！

> [!WARNING]
> **新手高频踩坑 3：Decompiler 不跟着 Dynamic Listing 动了怎么办？**
> 遇到“动态反汇编在走，但静态窗口和反编译器纹丝不动”时，按以下 3 步逐一排查：
> 1. **检查当前 `RIP` 是否在外部共享库中**：如果程序停在 `libc.so.6` 或 `ld-linux` 中，而你只把主程序导入了当前 Ghidra 工程，自然没有对应的静态反编译数据库。可点 `Step Out` 回到主程序，或在 **Modules** 窗口右键对应共享库选择 `Import From File System` 补充静态映射。
> 2. **检查 Static Mapping 是否匹配**：打开 `Window → Debugger → Static Mappings`（或 **Modules** 窗口右键目标模块 → `Map Modules`），确认运行时基址是否已正确绑定到当前打开的静态 Program。
> 3. **检查窗口 Tracking 选项**：点击 **Dynamic Listing** 面板右上角的下拉菜单，确认 **`Track Location → Track Program Counter`** 已勾选；若取消了追踪，视图不会自动跟随 `RIP` 滚动。

---

## 六、内置 Terminal 兜底：GUI 与原生调试器命令强强联合

虽然 Ghidra 的 GUI 面板覆盖了 90% 的日常调试需求，但在遇到条件断点（如“仅当 `i == 5` 时断下”）、查看内核进程内存布局（`info proc mappings`）或使用自定义 GDB/WinDbg 宏命令时，直接打开 Ghidra 内的 **Terminal** 窗口输入原生命令往往更高效。

更赞的是：**你在 Ghidra 内置 Terminal 中敲下的任何命令，执行完毕后都会自动触发 Ghidra 刷新 Trace 状态，同步更新 Dynamic Listing、Registers、Memory 与 Decompiler！**

常用“Terminal 补位命令”速查表（Linux GDB 后端示例）：

```gdb
# 1. 设置条件断点：只在 fibbonacci 参数 n == 5 时暂停（避免手工按几十次 Resume）
b *0x401136 if $edi == 5

# 2. 查看当前完整虚拟地址空间布局与段权限（核对 PIE 基址与 rw-p/r-xp 权限）
info proc mappings

# 3. 快速检查栈顶 8 个 64 位字（追踪返回地址与栈上局部变量）
x/8gx $rsp

# 4. 一次性打印所有通用寄存器及标志位（核对 ZF/CF 条件跳转依据）
info registers

# 5. 临时跳过一条指令（谨慎使用：直接推进 RIP，绕过当前指令长度）
#    例如仅做本地授权实验时观察分支行为，不修改磁盘文件
set $rip = 0x4011af
```

> [!TIP]
> **逆向视角衔接：从 OST2 Dbg1102 走向后续课程**
> 至此，你已经完整走通了 **OST2 Dbg1102: Introductory Ghidra** 的全部 5 个模块：从安装建库 → 静态 CodeBrowser → Debugger 架构 → 编译靶场与断点 → 单步/寄存器/内存/反编译联动调试。接下来学习 [3.5 OST2 Dbg1012（GDB 专题）](../05-ost2-dbg1012-gdb/README.md) 时，你会发现本课里看到的底层命令与 GDB 原生工作流完全一脉相承；而在后续挑战 CMU Binary Bomb、Crackme 或真实软件漏洞分析时，**Ghidra Decompiler-Sync + 原生 Terminal** 将成为你最顺手的主力组合拳。

---

## 课后动手小练习

### 练习 1：递归栈深与三种单步操作的精准辨析

在本地编译并调试 `fibber_bin`（`gcc -O0 -g -fno-pie -no-pie fibber.c -o fibber_bin`），在 `main` 调用 `fibbonacci` 的指令处（如 `0x4011aa`）打断点：
1. 当循环变量 `i == 3` 且程序停在 `call fibbonacci` 时，若你想直接看到 `fibbonacci(3)` 的最终返回值而不关心递归细节，应该点击哪个按钮？此时返回值保存在哪个寄存器？
2. 若你不小心点击了 `Step Into` 进入 `fibbonacci(3)`，又继续步入到了 `fibbonacci(2)` → `fibbonacci(1)`，请问最少点击几次 `Step Out (Finish)` 才能一路退回到 `main` 的 `call` 下一条指令？

<details><summary>点击查看参考答案与解析</summary>

1. **应点击 `Step Over`（底层等价 GDB `ni`）**。它会把整个 `fibbonacci(3)` 递归子树当作原子操作执行完毕，并精准停在 `call fibbonacci` 的下一条指令（如 `0x4011af: mov DWORD PTR [rbp-0x4], eax`）。此时计算结果 `2` 保存在 **`EAX` / `RAX`** 寄存器中（遵循 x86-64 System V ABI 整型返回值约定）。
2. **需要点击 3 次 `Step Out (Finish)`**：
   - 第 1 次 `Step Out`：从 `fibbonacci(1)` 返回到 `fibbonacci(2)` 中递归调用点之后；
   - 第 2 次 `Step Out`：执行完 `fibbonacci(2)` 剩余部分，返回到 `fibbonacci(3)`；
   - 第 3 次 `Step Out`：执行完 `fibbonacci(3)` 剩余部分，最终返回到 `main` 中 `call fibbonacci` 的下一条指令。
   - **更快的进阶技巧**：直接观察 **Stack** 窗口中 `main` 帧记录的返回地址（如 `0x4011af`），在那里下临时断点并点一次 `Resume` 即可一步到位。

</details>

---

### 练习 2：利用条件断点与热修改完成 `fibber_bin` 定点实验

使用 Ghidra Debugger（或在内置 Terminal 中配合 GDB）调试 `fibber_bin`：
1. 请写出一条原生 GDB 条件断点命令，要求程序**仅当 `i == 5` 准备调用 `fibbonacci` 时**暂停在 `main` 的 `call fibbonacci` 指令处（提示：查看 `call` 前传参寄存器 `EDI`）。
2. 暂停后，在不修改 `fibber.c` 源码、不重新编译的前提下，仅通过修改寄存器，让本次循环实际计算并打印 `fib(5) = 55`（提示：第 10 项斐波那契数 `fib(10) = 55`），写出至少两种不同的寄存器热修改方案。

<details><summary>点击查看参考答案与解析</summary>

1. **条件断点写法**：在 `0x4011aa`（`call fibbonacci`）处，`main` 已经执行完 `mov edi, eax` 把循环变量 `i` 放入了第 1 参数寄存器 `EDI`，因此可在 Terminal 中输入：
   ```gdb
   b *0x4011aa if $edi == 5
   ```
   （若编译出的地址不同，先用 `disassemble main` 或 Static Listing 查到 `call fibbonacci` 的实际地址替换 `0x4011aa`。）
2. **两种寄存器热修改方案**：
   - **方案 A（调用前改输入参数 `EDI`）**：停在 `call fibbonacci` 之前，把 **Registers** 中的 `EDI`（或 `RDI`）从 `5` 改成 `0xa`（十进制 `10`），然后点击 `Resume`。`fibbonacci(10)` 真实计算出 `55` 并返回给 `main`，而 `main` 的循环变量 `[rbp-0xc]` 依然是 `5`，于是打印出 `fib(5) = 55`！
   - **方案 B（调用后改返回值 `EAX`）**：在 `call fibbonacci` 处先点一次 `Step Over` 停在 `0x4011af`，再把 **Registers** 中的 `EAX`（或 `RAX`）从 `5` 改成 `0x37`（十进制 `55`），随后点击 `Resume`，同样会打印 `fib(5) = 55`。
   - **思考收获**：方案 A 改变了函数输入并让原算法真实执行；方案 B 直接劫持了函数输出。逆向分析中常用这两种思路快速做“假设验证（What-if testing）”。

</details>

---

### 练习 3：排查 PIE 程序静态-动态地址换算与 Memory 补丁细节

假设你用 `gcc -O0 -g echo.c -o echo_pie` 编译了默认开启 PIE 的版本并导入 Ghidra：
1. 在 Ghidra **Static Listing** 中看到 `echo_message` 的静态地址是 `0x00101189`（静态 Image Base 为 `0x00100000`）；启动调试后，在 **Modules** 或 `info proc mappings` 中看到 `echo_pie` 运行时加载基址为 `0x555555554000`。请计算 `echo_message` 在 **Dynamic Listing** 中的运行时虚拟地址。
2. 如果你在 `echo_bin` 实战中把 `"Hello_Ghidra_Debugger!"` 内存的前 4 个字节改成了 `54 45 53 54`（ASCII `"TEST"`），但**忘记在后面写入 `0x00`**，程序最终会输出什么？为什么？

<details><summary>点击查看参考答案与解析</summary>

1. **动态虚拟地址计算**：
   - 先算符号相对模块基址的偏移：`0x00101189 - 0x00100000 = 0x1189`；
   - 再加上运行时模块加载基址：`0x555555554000 + 0x1189 = 0x555555555189`。
   - 这正是 Ghidra **Static Mapping** 内部自动维护的映射关系，使得你在静态地址 `0x00101189` 下断点时，底层调试器能精准断在 `0x555555555189`。
2. **最终输出**：
   ```text
   [ECHO] TESTo_Ghidra_Debugger!
   ```
   **原因解析**：C 语言字符串以空字节 `0x00`（`'\0'`）作为结束标志。仅覆写前 4 个字节 `H e l l` 为 `T E S T` 后，第 5 个字节开始仍然是原先残留的 `o_Ghidra_Debugger!\0`，因此 `printf("%s", msg)` 会从首地址一路打印直到遇到原有的 `0x00`。动态修改内存字符串时，**必须手动补齐结束符 `0x00`**，且切勿超出缓冲区原有分配长度以免越界破坏相邻栈变量或触发 Stack Canary 保护。

</details>

<!-- NEXT_STEP_NAV_START -->
---

> ⬅️ 上一课：[编译测试程序（fibber / echo）、启动调试与断点控制（OST2 Dbg11…](./04-compiling-targets-and-breakpoints.md) ｜ 📖 [本课目录](./README.md) ｜ ➡️ 下一站：[主线推荐下一站](../05-ost2-dbg1012-gdb/01-create-test-executable.md)

> [!TIP]
> **🧭 静态反编译工具 Ghidra 已系统上手！**
>
> - **主线推荐下一站**：[进入 **3.5 OST2 GDB 动态调试系统课（9 课）**，打通“静 + 动”逆向闭环](../05-ost2-dbg1012-gdb/01-create-test-executable.md)
