# 第 26 课：函数参数悬疑清单 #2 终极破案——Shadow Space 归位哲学、栈槽阶梯公式与可变参数实测（Function Parameters: Mystery Listery 2 Solved）

> 📍 **当前位置**：[首页](../../README.md) › [🧭 通关向导](../../LEARNING-PATH.md) › [阶段 2](../README.md) › [2.1 x86-64 汇编主课（OST2 Arch1001）](./README.md) › 第 26 / 69 课

> | 项目 | 内容 |
> | :--- | :--- |
> | **所属阶段** | [阶段 2：汇编入门（x86-64 主线 & ARM 选修）](../README.md) |
> | **所属课程** | [2.1 x86-64 汇编主课 — OST2 Architecture 1001](./README.md)（第 26 / 69 课） |
> | **原视频 / 课程直达** | [Function Parameters: Mystery Listery 2 Solved - Architecture 1001: x86-64 Assembly](https://www.youtube.com/watch?v=hUpUf1dsue0&list=PLUFkSN0XLZ-m9B0DhHjkXd8foIMuZO1Gd&index=26)（[OST2 官网课程页](https://ost2.fyi/Arch1001)） |
> | **时长 / 章节范围** | `1:24`（`Function Parameters` 模块：Mystery Listery #2 揭秘破案篇） |
> | **前置知识** | 第 13–16 课（Mystery Listery #3：16 字节栈对齐与栈帧拆解）、第 22–25 课（`Pass1Parameter.c` 与 `TooManyParameters.c` 双 ABI 传参剖析） |
> | **资料溯源与严谨度标注** | 基于本集原视频元数据与对应核心逆向技术原理编写，原样本逐帧细节与偏移请对照原视频；本文全部控制变量阶梯实验（4–8 参数 `ms_abi` 与 6–9 参数 System V 对比）、可变参数 `va_list` 双 ABI `-O2` 反汇编对照与 GDB 内存快照，均在 Ubuntu Linux x86-64（`gcc 13.3.0` + `objdump` + `gdb`）下真实编译实测验证。 |

## 本节学习目标

完成本课学习与全部控制变量实验后，你应当能够做到以下 5 点：

1. **彻底破案 Mystery Listery #2**：用精确的底层原理回答 `Pass1Parameter.c` 与 `TooManyParameters.c` 留下的核心谜团——为什么被调函数（Callee）敢向“高于返回地址”的调用方栈帧里写 `RCX/RDX/R8/R9`，以及多于 4 个参数时栈上槽位究竟如何排布。
2. **掌握并验证多参数 `sub rsp` 阶梯增长公式**：通过 4/5/6/7/8 参数控制变量实验，推导出 Windows x64 调用方 `0x28 → 0x38 → 0x38 → 0x48 → 0x48` 的精确分配公式，并对比 Linux System V AMD64 下奇数个栈参数（如 7 个参数）为何要额外插入 `sub rsp, 0x8` 对齐填充。
3. **从工程第一性原理看懂 Shadow Space 的三大核心使命**：通过实测 `-O2` 下的可变参数函数（`sum_ms_varargs` vs `sum_sysv_varargs`），亲眼见证 Shadow Space 如何把 Windows `va_list` 化简成一条 `add rax, 0x8` 单指针遍历，而无 Shadow Space 的 Linux System V 则不得不跨越“返回地址之墙”做双区分支跳转。
4. **熟练运用“正偏移反推公式”盲读无符号反汇编**：拿到任意一段剥离符号的 Windows PE 或 Linux ELF 汇编，能迅速从正栈偏移 `[rsp+X]` / `[rbp+X]` 还原出准确的参数序号、参数总数，并识别可变参数函数与 Release 优化下的非易失寄存器借槽行为。
5. **贯通 OST2 悬疑清单 #3 → #2 → #1 的完整逻辑脉络**：明确本课已彻底解决哪些谜团，以及为什么“0 参数 `main` 仍需 `sub rsp, 0x28`”的悬疑 #1 要先经历第 27–29 课的调用约定全景学习后才在第 30 课最终收尾。

## 核心英文术语对照表

| 英文术语 | 中文含义 | 本课核心理解 |
| :--- | :--- | :--- |
| **Mystery Listery #2** | 悬疑清单 #2 | OST2 Arch1001 在函数参数单元设立的核心谜题：超过 4 个参数时的栈槽排布、参数归位与“跨帧写入”之谜 |
| **Shadow Space (Register Parameter Area)** | 影子空间（寄存器参数区） | Windows x64 ABI 强制由 Caller 在栈顶预留的 32 字节（`0x20`）空间，所有权在调用期间完全移交给 Callee |
| **Parameter Homing** | 参数归位 | Callee 将 `RCX/RDX/R8/R9` 写回 Caller 预留的 Shadow Space，使全部实参在内存中拼成连续数组 |
| **Argument Spill Area** | 溢出参数区 | 紧贴在 Shadow Space 上方（`[rsp_caller+0x20]` 起）或 Linux 栈顶（`[rsp_caller+0x00]` 起）存放额外参数的内存区域 |
| **Contiguous Argument Array** | 连续参数数组 | 经归位后，第 1–4 参数与第 5+ 参数按 8 字节步长无缝相连（`&p1 + 4 == &p5`），极大简化变参寻址 |
| **Variadic Function (`...`)** | 可变参数函数 | 参数数量与类型在编译期不固定的 C 函数（如 `printf`/`scanf`），需靠 `va_list` 依次取出各实参 |
| **`va_list` / `va_start` / `va_arg`** | 可变参数遍历宏 | Windows x64 下 `va_list` 本质就是一个 `char *` 指针；Linux System V 下则是一个 24 字节结构体 `struct __va_list_tag` |
| **Register Save Area (SysV)** | 寄存器保存区 | Linux System V 变参函数被迫在**自己栈帧内**开辟的私有区，用于暂存 `RDI..R9` 与 `XMM0..XMM7` |
| **Overflow Argument Area (SysV)** | 溢出参数区（SysV） | Linux System V 变参函数中位于返回地址之上的栈参数起始指针（`[rsp_entry+0x08]`） |
| **Stack Allocation Staircase** | 栈分配阶梯效应 | 受 16 字节对齐约束，增加单个 8 字节参数时 `sub rsp` 不会每次加 8，而是每增加 2 个参数才阶跃加 16（`0x10`） |
| **Non-Volatile Register Spill** | 非易失寄存器借槽保存 | `-O2` 优化下，Windows x64 被调函数可将空闲的 Shadow Space 当作免费暂存区来保存 `RBX`/`RSI`/`RDI` |
| **ABI Ownership Transfer** | ABI 栈所有权移交 | Windows x64 规定 Shadow Space 虽由 Caller 分配与释放，但进入 Callee 后即归 Callee 任意读写覆写 |

---

## 一、悬疑清单 #2 案情复盘：从 `Pass1Parameter.c` 到 `TooManyParameters.c` 的三大“反常现象”

在 OST2 Architecture 1001 的悬疑破案路线图中，我们已经先在第 13–16 课解开了 **Mystery Listery #3**（局部变量与 16 字节栈对齐），现在正式来到 **Mystery Listery #2** 的破案现场：

| 悬疑编号 | 案发现场（对应例程） | 令人困惑的反汇编怪现象 | 破案课节 | 核心底层真相 |
| :---: | :--- | :--- | :---: | :--- |
| **Mystery #3** | `SingleLocalVariable.c` | 仅 1 个 4 字节 `int`，为何 `func` 要 `sub rsp, 18h`？ | 第 13–16 课（已破） | 16 字节栈对齐、局部变量自然对齐与栈帧槽位策略 |
| **Mystery #2** | `Pass1Parameter.c` 与 `TooManyParameters.c` | **为何 `func` 往调用方栈里写 `RCX..R9`？为何第 5 参数落到 `[rsp+0x20]`？为何 `sub rsp` 跳成 `0x38`？** | **第 26 课（本课破案！）** | **Windows x64 Shadow Space 所有权移交、连续参数数组、16B 阶梯公式与 `va_list` 工程设计** |
| **Mystery #1** | `Example1`（0 参数 `main`） | 既无局部变量又无参数，为何 `main` 也要 `sub rsp, 28h`？ | 第 30 课（待揭晓） | 结合第 27–29 课 64/32 位调用约定全貌，终极汇总“非叶函数必留 32B Shadow Space + 8B 对齐” |

为了彻底消除对 Mystery Listery #2 的任何一点模糊感，我们依然遵循逆向工程最硬核的**科学实证流程**，将三大疑点拆成三组可复现实验逐一击穿：

```mermaid
flowchart TD
    A["悬疑 #2 三大怪象: 跨帧写栈 / 32字节空洞 / sub rsp 阶梯跳变"] --> B["实证 1: 控制变量阶梯实验 (4~8 参数 ms_abi vs 6~9 参数 SysV)"]
    A --> C["实证 2: 可变参数函数 va_list 双 ABI -O2 反汇编对比"]
    A --> D["实证 3: GDB 实时内存快照验证无缝参数数组合体"]
    B --> E["结论 1: 推导出双 ABI 栈参数分配与奇偶对齐精确公式"]
    C --> F["结论 2: 揭示 Shadow Space 让 va_list 退化为单指针 add rax,8 的精妙设计"]
    D --> G["结论 3: 确认归位所有权移交与 Release 下非易失寄存器借槽复用"]
    E --> H["沉淀逆向通用武器: 无符号汇编正偏移反推原型速查表"]
    F --> H
    G --> H
```

---

## 二、破案第一重：控制变量阶梯实验——`0x28 → 0x38 → 0x38 → 0x48` 到底怎么算出来的？

面对 `TooManyParameters.c` 里调用方 `sub rsp` 从 `0x28` 突然涨到 `0x38` 的现象，千万不要靠直觉猜——直接上**控制变量实验**：把调用的参数个数从 **4 个依次加到 8 个**（Windows x64 `ms_abi`），并同步把外部函数的参数个数从 **7 个加到 8 个**（Linux System V AMD64），看看编译器究竟交出什么答卷！

### 2.1 完整可复现实验源码（`/tmp/lesson26_lab.c`）

```c
// 文件路径: /tmp/lesson26_lab.c
// 目的: 一次完成三组实证 —— (1) Windows x64 4~8参数阶梯; (2) Linux SysV 6~9参数; (3) 双ABI可变参数对比
#include <stdint.h>
#include <stdarg.h>
#include <stdio.h>

// === 实验一: Windows x64 (ms_abi) 4~8 参数控制变量阶梯 ===
__attribute__((noinline, ms_abi)) uint64_t w4(uint64_t a, uint64_t b, uint64_t c, uint64_t d) { return a+b+c+d; }
__attribute__((noinline, ms_abi)) uint64_t w5(uint64_t a, uint64_t b, uint64_t c, uint64_t d, uint64_t e) { return a+b+c+d+e; }
__attribute__((noinline, ms_abi)) uint64_t w6(uint64_t a, uint64_t b, uint64_t c, uint64_t d, uint64_t e, uint64_t f) { return a+b+c+d+e+f; }
__attribute__((noinline, ms_abi)) uint64_t w7(uint64_t a, uint64_t b, uint64_t c, uint64_t d, uint64_t e, uint64_t f, uint64_t g) { return a+b+c+d+e+f+g; }
__attribute__((noinline, ms_abi)) uint64_t w8(uint64_t a, uint64_t b, uint64_t c, uint64_t d, uint64_t e, uint64_t f, uint64_t g, uint64_t h) { return a+b+c+d+e+f+g+h; }

__attribute__((noinline, ms_abi)) uint64_t call_w4(void) { return w4(1,2,3,4); }
__attribute__((noinline, ms_abi)) uint64_t call_w5(void) { return w5(1,2,3,4,5); }
__attribute__((noinline, ms_abi)) uint64_t call_w6(void) { return w6(1,2,3,4,5,6); }
__attribute__((noinline, ms_abi)) uint64_t call_w7(void) { return w7(1,2,3,4,5,6,7); }
__attribute__((noinline, ms_abi)) uint64_t call_w8(void) { return w8(1,2,3,4,5,6,7,8); }

// === 实验二: 双 ABI 可变参数函数 (va_list) 终极对比 ===
__attribute__((noinline, ms_abi))
uint64_t sum_ms_varargs(int count, ...) {
    __builtin_ms_va_list ap;          // Windows x64 ABI 变参句柄（本质是单个 8 字节指针！）
    __builtin_ms_va_start(ap, count);
    uint64_t total = 0;
    for (int i = 0; i < count; i++) {
        total += __builtin_va_arg(ap, uint64_t);
    }
    __builtin_ms_va_end(ap);
    return total;
}

__attribute__((noinline))
uint64_t sum_sysv_varargs(int count, ...) {
    va_list ap;                       // Linux System V 变参句柄（24 字节复杂结构体！）
    va_start(ap, count);
    uint64_t total = 0;
    for (int i = 0; i < count; i++) {
        total += va_arg(ap, uint64_t);
    }
    va_end(ap);
    return total;
}

int main(void) {
    printf("ms_abi   w4..w8 = %lu, %lu, %lu, %lu, %lu\n",
           call_w4(), call_w5(), call_w6(), call_w7(), call_w8());
    printf("varargs  ms=%lu, sysv=%lu\n",
           sum_ms_varargs(5, 0x11ULL, 0x22ULL, 0x33ULL, 0x44ULL, 0x55ULL),
           sum_sysv_varargs(5, 0x11ULL, 0x22ULL, 0x33ULL, 0x44ULL, 0x55ULL));
    return 0;
}
```

编译并提取 `call_w4` 到 `call_w8` 的栈分配与落栈指令：

```bash
gcc -O0 -fno-pie -no-pie -fomit-frame-pointer -fno-stack-protector -g /tmp/lesson26_lab.c -o /tmp/lesson26_o0
gcc -O2 -fno-pie -no-pie -fomit-frame-pointer -fno-stack-protector    /tmp/lesson26_lab.c -o /tmp/lesson26_o2
/tmp/lesson26_o0
```

**实测运行输出**：

```text
ms_abi   w4..w8 = 10, 15, 21, 28, 36
varargs  ms=255, sysv=255
```

### 2.2 实测阶梯反汇编数据与数学公式推导

把 `objdump -d -M intel` 对 `call_w4`–`call_w8` 的核心栈操作并排整理，规律清晰得如同教科书公式：

```nasm
; --- 4 参数 (0 个栈参数) ---
<call_w4>:
  sub    rsp, 0x28                       ; 40B = 32B Shadow + 8B 对齐
  ; (无任何写栈参数操作，全走 RCX/RDX/R8/R9)
  call   w4
  add    rsp, 0x28

; --- 5 参数 (1 个栈参数: arg5 -> [rsp+0x20]) ---
<call_w5>:
  sub    rsp, 0x38                       ; 56B! 阶跃 +16B (0x10)!
  mov    QWORD PTR [rsp+0x20], 0x5       ; 第 5 参数落栈，[rsp+0x28..0x2F] 空出 8B 备用槽
  call   w5
  add    rsp, 0x38

; --- 6 参数 (2 个栈参数: arg5 -> +0x20, arg6 -> +0x28) ---
<call_w6>:
  sub    rsp, 0x38                       ; 依然是 56B! 刚好填满刚才空着的 [rsp+0x28] 槽位!
  mov    QWORD PTR [rsp+0x28], 0x6       ; 第 6 参数
  mov    QWORD PTR [rsp+0x20], 0x5       ; 第 5 参数
  call   w6
  add    rsp, 0x38

; --- 7 参数 (3 个栈参数: arg5..7 -> +0x20, +0x28, +0x30) ---
<call_w7>:
  sub    rsp, 0x48                       ; 72B! 再次阶跃 +16B (0x10)!
  mov    QWORD PTR [rsp+0x30], 0x7       ; 第 7 参数
  mov    QWORD PTR [rsp+0x28], 0x6       ; 第 6 参数
  mov    QWORD PTR [rsp+0x20], 0x5       ; 第 5 参数
  call   w7
  add    rsp, 0x48

; --- 8 参数 (4 个栈参数: arg5..8 -> +0x20, +0x28, +0x30, +0x38) ---
<call_w8>:
  sub    rsp, 0x48                       ; 依然是 72B! 填满 [rsp+0x38] 槽位!
  mov    QWORD PTR [rsp+0x38], 0x8       ; 第 8 参数
  mov    QWORD PTR [rsp+0x30], 0x7       ; 第 7 参数
  mov    QWORD PTR [rsp+0x28], 0x6       ; 第 6 参数
  mov    QWORD PTR [rsp+0x20], 0x5       ; 第 5 参数
  call   w8
  add    rsp, 0x48
```

**Windows x64（无帧指针 FPO 调用方、无局部变量）的精确栈帧分配公式**就此浮出水面：

$$\text{出栈参数块大小} = \left\lceil \frac{\max(4,\ N) \times 8}{16} \right\rceil \times 16$$

$$\texttt{sub rsp} \text{ 数值} = \text{出栈参数块大小} + 8 \quad (\text{抵消入口返回地址造成的 8 字节错位，确保 CALL 前 } \texttt{RSP \% 16 == 0})$$

让我们用一张对照图把 `call_w5`（5 参数）和 `call_w6`（6 参数）的 `0x38`（56 字节）逐字节拆开，你就能一眼看懂为什么第 5 参数和第 6 参数居然占用**一模一样的 56 字节**：

```text
          call_w5 (5 参数, sub rsp, 0x38)                  call_w6 (6 参数, sub rsp, 0x38)
  高地址 +----------------------------------+     高地址 +----------------------------------+
  +0x38 | caller 的返回地址 (8B)            |     +0x38 | caller 的返回地址 (8B)            |
  ------+----------------------------------+     ------+----------------------------------+
  +0x30 | [8B 16字节对齐补齐]               |     +0x30 | [8B 16字节对齐补齐]               |
  +0x28 | [8B 空闲槽位 (偶数对齐预留!)]      |     +0x28 | 第 6 参数 arg6 = 0x6 (完美填满!)  |
  +0x20 | 第 5 参数 arg5 = 0x5              |     +0x20 | 第 5 参数 arg5 = 0x5              |
  ------+----------------------------------+     ------+----------------------------------+
  +0x18 | Shadow Space 槽 4 (给 R9 预留)    |     +0x18 | Shadow Space 槽 4 (给 R9 预留)    |
  +0x10 | Shadow Space 槽 3 (给 R8 预留)    |     +0x10 | Shadow Space 槽 3 (给 R8 预留)    |
  +0x08 | Shadow Space 槽 2 (给 RDX 预留)   |     +0x08 | Shadow Space 槽 2 (给 RDX 预留)   |
  +0x00 | Shadow Space 槽 1 (给 RCX 预留)   |     +0x00 | Shadow Space 槽 1 (给 RCX 预留)   |
  低地址 +----------------------------------+     低地址 +----------------------------------+
          ^-- CALL 前 RSP (末位为 0, 16B对齐)              ^-- CALL 前 RSP (末位为 0, 16B对齐)
```

### 2.3 Linux System V 跨 ABI 对照：奇数个溢出参数的“8 字节垫片”

那 Linux System V AMD64 遇到 7 参数（1 个栈参数，奇数）和 8 参数（2 个栈参数，偶数）时怎么办？我们用调用外部函数 `extern uint64_t ext_s7(...)` 与 `ext_s8(...)` 的真实 `gcc -O0 -c` 反汇编验证（调用跨编译单元的 `extern` 函数可防止 GCC 做同文件叶函数对齐省略优化）：

```nasm
; === Linux System V (-O0, 带 push rbp 帧指针): 调用外部 7 参数函数 ext_s7 ===
0000000000000000 <c7>:
   4: 55                   push   rbp              ; 此时 RSP 已 16 字节对齐 (末位为 0)
   5: 48 89 e5             mov    rbp, rsp
   8: 48 83 ec 08          sub    rsp, 0x8         ; 【关键垫片!】只压 1 个参数会破坏 16B 对齐，先减 8B 垫齐!
   c: 6a 07                push   0x7              ; 压入第 7 参数 (累计减 0x10 = 16B, 重新 16B 对齐!)
   e: ...                  ; mov r9d..edi 装入前 6 个参数
  2e: e8 00 00 00 00       call   ext_s7           ; CALL 时 RSP 严格 16 字节对齐!
  33: 48 83 c4 10          add    rsp, 0x10        ; 一次性清理 "8B 第 7 参数 + 8B 垫片" = 16 字节!
  37: c9                   leave
  38: c3                   ret

; === Linux System V (-O0, 带 push rbp 帧指针): 调用外部 8 参数函数 ext_s8 ===
0000000000000039 <c8>:
  3d: 55                   push   rbp              ; RSP 已 16 字节对齐
  3e: 48 89 e5             mov    rbp, rsp
  41: 6a 08                push   0x8              ; 压入第 8 参数 (RSP 末位变 8)
  43: 6a 07                push   0x7              ; 压入第 7 参数 (RSP 末位回 0 -> 无需任何垫片!)
  45: ...                  ; mov r9d..edi 装入前 6 个参数
  65: e8 00 00 00 00       call   ext_s8
  6a: 48 83 c4 10          add    rsp, 0x10        ; 清理 2 个栈参数 = 16 字节
  6e: c9                   leave
  6f: c3                   ret
```

你看！无论是 Windows x64 的 `0x28 → 0x38 → 0x38 → 0x48`，还是 Linux System V 里 `c7` 凭空多出的那条 `sub rsp, 0x8`，背后遵循的是**同一条宇宙铁律**：**16 字节栈对齐律不允许栈参数区出现奇数倍的 8 字节裸偏移，必须按 16 字节（每 2 个 64 位参数一档）阶梯配对！**

*(小细节补充：如果被调函数是**同一个 `.c` 文件内的简单叶函数**，GCC 有时会在单元内分析发现它不使用 16 字节 SSE 指令，从而省掉 `c7` 里那条 `sub rsp, 0x8`；但只要跨目标文件、调用库函数或动态链接，就必须严格插入该 8 字节对齐垫片。)*

---

## 三、破案第二重：为什么被调函数敢“越界”写进调用方栈帧？——可变参数（`va_list`）终极实测铁证！

现在我们正面回答 Mystery Listery #2 最震撼人心、也是最反直觉的问题：

> **在 `Pass1Parameter.c` 和 `TooManyParameters.c` 里，`func_win` 竟然用 `mov [rsp+0x20], rcx` 等指令，把数据直接写进了“返回地址上方”——也就是调用方 `caller_win` 的栈帧内部！这难道不是破坏调用者内存的严重 Bug 吗？**

**答案：绝非 Bug，而是 Windows x64 ABI 精心设计的“栈空间所有权移交契约（Ownership Transfer）”！**

按照微软官方 x64 ABI 规范：
1. **调用方（Caller）的义务**：在每次 `CALL` 之前，必须在栈顶 `[rsp+0x00 .. rsp+0x1F]` 划出 32 字节（4 个 64 位槽位）的 **Shadow Space（又称 Home Space / Register Parameter Area）**，并且保证紧贴在这 32 字节之上 `[rsp+0x20]` 放置第 5 参数、`[rsp+0x28]` 放置第 6 参数……
2. **被调方（Callee）的权利**：一旦控制权进入 Callee，这 32 字节的**完全读写所有权立刻无条件归属 Callee**！Caller 绝对不能在里面放任何自己的局部变量。

可是，微软架构师为什么要大费周章设计这样一块“Caller 出地盘、Callee 随便用”的 32 字节飞地呢？它有**三大核心工程使命**，其中第一个使命只需看一眼实测 `-O2` 汇编就能让你拍案叫绝！

### 3.1 使命一（铁证！）：让可变参数函数（`printf` / `va_list`）优雅到极致

对比 `/tmp/lesson26_o2` 中同一段 C 循环累加代码在 **Windows x64 (`sum_ms_varargs`)** 与 **Linux System V (`sum_sysv_varargs`)** 下生成的真实 `-O2` 汇编：

#### (A) Windows x64 `-O2`：`sum_ms_varargs(int count, ...)`（仅 16 条核心指令！）

```nasm
0000000000401580 <sum_ms_varargs>:
  401580: f3 0f 1e fa             endbr64
  401584: 48 83 ec 18             sub    rsp,0x18                      ; 开辟 24 字节局部栈空间
  401588: 48 8d 44 24 28          lea    rax,[rsp+0x28]                ; 【绝妙!】RAX = &第2参数(即第1个可变参数 0x11)
                                                                       ;   0x18(本地) + 0x08(返回地址) + 0x08(跳过count槽) = 0x28!
  ; === 将其余 3 个寄存器参数归位进调用方预留的 Shadow Space ===
  40158d: 48 89 54 24 28          mov    QWORD PTR [rsp+0x28],rdx      ; 第 1 个可变参数 (0x11) -> [rsp+0x28]
  401592: 4c 89 44 24 30          mov    QWORD PTR [rsp+0x30],r8       ; 第 2 个可变参数 (0x22) -> [rsp+0x30]
  401597: 4c 89 4c 24 38          mov    QWORD PTR [rsp+0x38],r9       ; 第 3 个可变参数 (0x33) -> [rsp+0x38]
  ; 注意! 调用方早已把第 4、5 个可变参数 (0x44, 0x55) 紧贴着放在 [rsp+0x40] 和 [rsp+0x48]!
  40159c: 48 89 44 24 08          mov    QWORD PTR [rsp+0x8],rax       ; 初始化 va_list ap = RAX (就是一个普通 8 字节指针!)
  4015a1: 85 c9                   test   ecx,ecx                       ; 检查 count <= 0 ? (更新 ZF/SF, 不修改 ECX)
  4015a3: 7e 23                   jle    4015c8 <sum_ms_varargs+0x48>  ; 若 count <= 0 直接返回 0
  4015a5: 48 63 c9                movsxd rcx,ecx                       ; 将 32 位有符号 count 符号扩展为 64 位 RCX
  4015a8: 31 d2                   xor    edx,edx                       ; total = 0 (异或清零, 同时清除高 32 位)
  4015aa: 48 8d 0c c8             lea    rcx,[rax+rcx*8]               ; 计算循环结束哨兵地址 end_ptr = ap + count * 8

  ; === 核心循环: 只有 4 条指令! 零分支无缝穿越寄存器参数区与栈参数区! ===
  4015b0: 48 03 10                add    rdx,QWORD PTR [rax]           ; total += *ap
  4015b3: 48 83 c0 08             add    rax,0x8                       ; ap += 8 (从 0x11 -> 0x22 -> 0x33 -> 0x44 -> 0x55!)
  4015b7: 48 39 c8                cmp    rax,rcx                       ; ap == end_ptr ? (实质为 rax - rcx, 更新 ZF/CF/SF/OF)
  4015ba: 75 f4                   jne    4015b0 <sum_ms_varargs+0x30>  ; 不相等继续累加
  4015bc: 48 89 d0                mov    rax,rdx                       ; 返回值 RAX = total = 255 (0xFF)
  4015bf: 48 83 c4 18             add    rsp,0x18                      ; 释放局部栈帧
  4015c3: c3                      ret
```

#### (B) 对比 Linux System V `-O2`：`sum_sysv_varargs(int count, ...)`（被迫劈成两半的复杂分支！）

```nasm
00000000004015e0 <sum_sysv_varargs>:
  4015e0: f3 0f 1e fa             endbr64
  4015e4: 48 8d 44 24 08          lea    rax,[rsp+0x8]                 ; 指针 1: overflow_arg_area (返回地址上方: 栈参数区!)
  4015e9: 48 89 74 24 d8          mov    QWORD PTR [rsp-0x28],rsi      ; 无 Shadow Space! 只能把寄存器存到返回地址下方的红区!
  4015ee: 48 89 44 24 c0          mov    QWORD PTR [rsp-0x40],rax      ; 写入 24 字节 va_list 结构体的 overflow_arg_area 字段
  4015f3: 48 8d 44 24 d0          lea    rax,[rsp-0x30]                ; 指针 2: reg_save_area (返回地址下方: 寄存器保存区!)
  4015f8: 48 89 54 24 e0          mov    QWORD PTR [rsp-0x20],rdx      ; 归位 RDX -> [rsp-0x20]
  4015fd: 48 89 4c 24 e8          mov    QWORD PTR [rsp-0x18],rcx      ; 归位 RCX -> [rsp-0x18]
  401602: 4c 89 44 24 f0          mov    QWORD PTR [rsp-0x10],r8       ; 归位 R8  -> [rsp-0x10]
  401607: 4c 89 4c 24 f8          mov    QWORD PTR [rsp-0x8],r9        ; 归位 R9  -> [rsp-0x08]
  40160c: c7 44 24 b8 08 00 00 00 mov    DWORD PTR [rsp-0x48],0x8      ; 初始化 gp_offset = 8 (跳过第 1 个固定参数 count)
  ...
  ; === 每次 va_arg 循环都必须检查: 当前偏移是否超过 47 (0x2f)? ===
  401642: 83 f9 2f                cmp    ecx,0x2f                      ; gp_offset <= 47 吗? (6 个寄存器 × 8B = 48 = 0x30!)
  401645: 76 e9                   jbe    401630                        ; 是 -> 走分支 A: 从 reg_save_area ([rsp-0x30]+gp_offset) 读!
  401647: 4c 89 c2                mov    rdx,r8                        ; 否 -> 走分支 B: 跨越“返回地址之墙”，改从 overflow_arg_area 读!
  40164a: 83 c0 01                add    eax,0x1
  40164d: 49 83 c0 08             add    r8,0x8
  401651: 48 03 32                add    rsi,QWORD PTR [rdx]
```

看看下面这张左右内存对比 ASCII 图，瞬间领悟两种 ABI 截然不同的工程权衡：

```text
   Windows x64: Shadow Space 消除“隔离墙”            Linux System V: 返回地址劈开两大区域
  +--------------------------------------+         +--------------------------------------+
  | [rsp+0x48] 变参5 = 0x55 (Caller放的)  |         | [rsp+0x10] 第8参数 (Overflow Area)    |
  | [rsp+0x40] 变参4 = 0x44 (Caller放的)  |  无墙!  | [rsp+0x08] 第7参数 (Overflow Area)    |
  | [rsp+0x38] 变参3 = 0x33 (R9 归位!)    |  连续   +======================================+
  | [rsp+0x30] 变参2 = 0x22 (R8 归位!)    |  数组!  | [rsp+0x00] === 返回地址 (砖墙!) ===   |
  | [rsp+0x28] 变参1 = 0x11 (RDX 归位!)   |         +======================================+
  | [rsp+0x20] count = 5    (RCX 槽)     |         | [rsp-0x08] R9  保存槽 (Reg Save Area) |
  +======================================+         | [rsp-0x10] R8  保存槽                 |
  | [rsp+0x18] 返回地址 Return Address    |         | [rsp-0x18] RCX 保存槽                 |
  +--------------------------------------+         | [rsp-0x20] RDX 保存槽                 |
  | [rsp+0x00..0x17] 局部栈帧 (24B)       |         | [rsp-0x28] RSI 保存槽                 |
  +--------------------------------------+         +--------------------------------------+
   => va_list 仅需 1 个指针: add rax, 8!             => va_list 需双指针 + 每次 cmp ecx,0x2f!
```

我们用 GDB 在 `0x40159c`（`sum_ms_varargs` 刚完成 3 条归位指令后）实测抓出的真实内存快照，完美定格了这场“无缝合体”：

```text
=== [GDB 实测快照: sum_ms_varargs 完成归位后 (0x40159c)] ===
rax            0x7fffffffd328      ; ap 指向第 1 个可变参数 (RDX 归位槽)
0x7fffffffd328: 0x0000000000000011  0x0000000000000022   ; <-- RDX 归位, R8 归位 (Callee 刚写入!)
0x7fffffffd338: 0x0000000000000033  0x0000000000000044   ; <-- R9 归位,  第 5 参数 (Caller 预先写入!)
0x7fffffffd348: 0x0000000000000055  0x0000000000000024   ; <-- 第 6 参数 (Caller 预先写入!), 上层栈数据
```

从 `0x7fffffffd328` 起连续 5 个 QWORD：**`0x11, 0x22, 0x33, 0x44, 0x55`**，天衣无缝！这就是 **Mystery Listery #2 最核心的架构真相**！

### 3.2 使命二与使命三：调试可见性与 Release 免费暂存槽

除了拯救可变参数函数，Shadow Space 还有另外两个在实战逆向里天天见到的用途：

1. **使命二：调试期（`/Od` / `-O0`）的绝对参数可观测性**
   `RCX, RDX, R8, R9` 全都是**易失（Volatile）寄存器**——只要函数体内再调用任意其他子函数，或者做几次运算，这 4 个寄存器的原值就会立刻被冲掉。在无优化调试模式下，编译器一进函数就把它们归位到 Shadow Space，调试器（Visual Studio / WinDbg / GDB）无论单步到函数哪一行，都能从固定栈偏移读出原始实参值（哪怕原寄存器早已面目全非）。
2. **使命三：发布优化期（`/O2` / `-O2`）的“免费非易失寄存器保存区”**
   在开启优化的 Windows PE 二进制（比如 `ntdll.dll`、`kernel32.dll`）中，如果某个非变参函数根本不想归位 `RCX/RDX/R8/R9`，但它需要使用 `RBX`、`RSI`、`RDI` 等**非易失寄存器**（按 ABI 用完必须恢复原值），MSVC 常常根本不用 `push rbx; push rsi`（那会改动 `RSP` 进而影响栈对齐和异常展开表 `.pdata`），而是直接**白嫖调用方预留的 32 字节 Shadow Space**！在 Windows 系统 DLL 反汇编开头，你将会无数次见到这种教科书级惯用法：
   ```nasm
   ; Windows 系统 DLL (-O2) 极其高频的函数序言: 借用 Shadow Space 保存非易失寄存器!
   mov  QWORD PTR [rsp+0x08], rbx    ; 借用第 1 个 Shadow 槽保存 RBX (零栈指针变动!)
   mov  QWORD PTR [rsp+0x10], rsi    ; 借用第 2 个 Shadow 槽保存 RSI
   mov  QWORD PTR [rsp+0x18], rdi    ; 借用第 3 个 Shadow 槽保存 RDI
   push r12                          ; 仅当非易失寄存器多于 4 个或要对齐时才 push
   ```

> [!TIP]
> **逆向视角衔接：如何一眼在 Windows PE 与 Linux ELF 中秒杀“自定义日志/变参函数”？**
> 在逆向恶意软件或大型闭源程序时，找到程序内部的 `debug_log(fmt, ...)` 或 `my_printf(fmt, ...)` 往往能让整个逆向进度直接提速十倍！识别它们的汇编指纹极其鲜明：
> - **Windows PE (x64)**：哪怕在 `-O2` 发布版里，普通函数早已不做归位，但只要你看到函数一开头就执行 **`mov [rsp+0x10], rdx; mov [rsp+0x18], r8; mov [rsp+0x20], r9`** 并紧接 **`lea reg, [rsp+0x10]`**（把 Shadow Space 地址传给 `vsnprintf` 或循环累加），**100% 锁定这是一个 `printf` 风格的变参函数**（第 1 参数 `RCX` 是格式化字符串 `fmt`，`[rsp+0x10]` 起是 `...`）！
> - **Linux ELF (System V)**：看到函数开头检查 **`test al, al; je ...`**（System V 规定调用变参函数前必须在 `AL` 中传入使用的 XMM 浮点寄存器个数！）并紧跟一排 `movaps [rbp-...], xmm0..xmm7` 与 `cmp ..., 0x2f`，即可 100% 锁定变参函数！

### 3.3 本课新增核心指令 Intel vs AT&T 速查表

| 指令语义 | Intel 语法 | AT&T 语法 | 对标志位 `RFLAGS` 的影响 |
| :--- | :--- | :--- | :--- |
| 计算 `va_list` 起始地址 | `lea rax, [rsp+0x28]` | `lea 0x28(%rsp), %rax` | **不修改任何标志位！** |
| 计算循环尾指针 `ap + count*8` | `lea rcx, [rax+rcx*8]` | `lea (%rax,%rcx,8), %rcx` | **不修改任何标志位！** |
| 32 位符号扩展到 64 位 | `movsxd rcx, ecx` | `movslq %ecx, %rcx` | **不修改任何标志位！** |
| 检测 `count` 正负与零 | `test ecx, ecx` | `test %ecx, %ecx` | 按 `ECX & ECX` 更新 `ZF/SF/PF`，强制清零 `CF=0, OF=0` |
| 比较双指针是否抵达边界 | `cmp rax, rcx` | `cmp %rcx, %rax`（**注意顺序反过来！**） | 按 `RAX - RCX` 更新 `ZF/SF/CF/OF/PF/AF`，不写回操作数 |
| 无符号小于等于跳转 | `jbe target` | `jbe target` | 不修改标志位；检测 `CF==1 \|\| ZF==1` |

---

## 四、悬疑清单合龙与逆向工程师的“正偏移万能反推手册”

破完 Mystery Listery #2 之后，请把下面这张**无符号汇编参数偏移速查表**刻进你的肌肉记忆。今后无论是在 IDA Pro、Ghidra、x64dbg 还是 GDB 里遇到任何没有调试符号的 x86-64 函数，只需先看清函数序言的 `sub rsp, F`（记局部帧大小为 `F`，若还压入了 `K` 个寄存器则 `F_total = F + 8*K`），然后套表即可 3 秒还原参数表：

| 目标 ABI 与帧形态 | 返回地址位置 | 第 1–4 参数（归位后） | 第 5 参数 | 第 6 参数 | 第 7 参数 | 第 8 参数 |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- |
| **Windows x64（无 `RBP`，已 `sub rsp, F`）** | `[rsp + F]` | `[rsp + F + 0x08]` .. `[rsp + F + 0x20]` | **`[rsp + F + 0x28]`** | **`[rsp + F + 0x30]`** | **`[rsp + F + 0x38]`** | **`[rsp + F + 0x40]`** |
| **Windows x64（带 `push rbp; mov rbp, rsp`）** | `[rbp + 0x08]` | `[rbp + 0x10]` .. `[rbp + 0x28]` | **`[rbp + 0x30]`** | **`[rbp + 0x38]`** | **`[rbp + 0x40]`** | **`[rbp + 0x48]`** |
| **Linux SysV（无 `RBP`，已 `sub rsp, F`）** | `[rsp + F]` | 寄存器 `RDI..RCX`（或本地负/低偏移） | 寄存器 `R8` | 寄存器 `R9` | **`[rsp + F + 0x08]`** | **`[rsp + F + 0x10]`** |
| **Linux SysV（带 `push rbp; mov rbp, rsp`）** | `[rbp + 0x08]` | 寄存器 `RDI..RCX`（常存 `[rbp-X]`） | 寄存器 `R8` | 寄存器 `R9` | **`[rbp + 0x10]`** | **`[rbp + 0x18]`** |

> [!TIP]
> **逆向视角衔接：当 IDA / Ghidra 反编译把函数参数猜错时，怎么用本表 10 秒救场？**
> 在逆向加壳脱壳后的 PE、手写汇编壳代码或自定义内部调用函数时，IDA/Ghidra 的自动类型推断经常把 Windows x64 的 `sub r9d, [rsp+0x28]` 误判为访问一个莫名其妙的未定义变量，或者漏掉第 5、6 参数。此时只要对照上表算出该偏移恰好等于 `F + 0x28`（第 5 参数），在 IDA 中按 **`Y`**（或在 Ghidra 中右键 **`Edit Function Signature`**）手动把原型改成 5 个参数，整个反编译伪代码窗口瞬间就会变得清清爽爽！

---

> [!WARNING]
> **Mystery Listery #2 破案后最容易踩的三大认知误区**
> 1. **误区一：“Shadow Space 是只读的参数备份，调用返回后还能继续复用”**
>    大错特错！正如 3.2 节所述，一旦进入 Callee，这 32 字节的所有权就属于 Callee——它可能把里面改写成被修改后的局部参数副本，也可能直接塞进 `RBX`/`RSI`/`RDI` 等非易失寄存器的旧值！因此，**Caller 在 `CALL` 返回之后绝不能假设 `[rsp+0x00..0x1F]` 里还留着任何有意义的数据**！
> 2. **误区二：“AT&T 语法下 `cmp %rcx, %rax` 等价于 `RAX - RCX` 还是 `RCX - RAX`？”**
>    这是跨工具链逆向时极其致命的翻车点！Intel 语法 `cmp rax, rcx` 算的是 **`RAX - RCX`**，后续 `jg` 表示 `RAX > RCX`；而在 AT&T 语法里操作数顺序完全相反，与之等价的写法是 `cmp %rcx, %rax`（依然算的是**第二个操作数减第一个操作数** = `RAX - RCX`）！永远建议在 GDB 中执行 `set disassembly-flavor intel` 保持全链路 Intel 语法一致。
> 3. **误区三：“Windows x64 只要把前 4 个结构体成员放进 `RCX..R9` 就能按值传大结构体”**
>    Windows x64 ABI 规定只有大小为 **1、2、4 或 8 字节**（2 的幂）的结构体才能直接塞进寄存器传值；任何大小不是这四个数字（例如 12 字节或 24 字节）的结构体，编译器会在 Caller 栈上拷贝一份副本，然后把**指向该副本的隐藏指针**放进 `RCX/RDX/R8/R9` 或栈槽！逆向分析 C++ / Windows 结构体传参时要格外留神。

### 与后续课节的衔接：Mystery Listery #1 最后的拼图

到这里，OST2 悬疑清单的三道大题已经攻克了两道（**#3 局部变量对齐**、**#2 溢出参数与 Shadow Space 归位机制**）。那么最后剩下的 **Mystery Listery #1**（为什么最初 `Example1` 里连一个参数都不传的 `main()` 也要写 `sub rsp, 0x28`？）实际上呼之欲出——下一课 [第 27 课：CallingConventions](./27-function-parameters-callingconventions-architecture-1001-x.md) 起，我们将横向梳理 64 位与 32 位时代五花八门的调用约定（`cdecl`、`stdcall`、`fastcall`、Microsoft x64、System V AMD64），并在第 30 课把悬疑清单全部清零！

---

## 课后动手小练习

### 练习 1：阶梯公式实战预测（Windows x64 与 Linux System V）
假设某无局部变量、无帧指针（FPO）的 Windows x64 函数 `dispatcher` 内部需要调用一个接收 **9 个 64 位整数参数**的子函数 `worker9(p1..p9)`：
1. 根据本课阶梯公式，`dispatcher` 开头的 `sub rsp, X` 中的十六进制数 `X` 应为多少？
2. 调用前，第 5、6、7、8、9 个参数分别被写入相对 `RSP` 的哪些偏移地址？
3. 如果把同一个 `worker9` 移到 Linux System V AMD64 平台（`dispatcher` 带 `push rbp; mov rbp, rsp` 且 `worker9` 为外部函数），调用前需要 `push` 几个参数？是否需要插入 `sub rsp, 0x8` 对齐垫片？调用返回后应执行 `add rsp, ?`？

<details><summary>点击查看参考答案与解析</summary>

1. **Windows x64 `sub rsp, X` 计算**：
   - 参数总数 $N = 9$，全部槽位总需求为 $\max(4, 9) \times 8 = 72$ 字节（`0x48`）；
   - 按 16 字节阶梯向上取整：$\lceil 72 / 16 \rceil \times 16 = 5 \times 16 = 80$ 字节（`0x50`）；
   - 加上抵消入口返回地址 8 字节错位的 `0x08`：`X = 0x50 + 0x08 = 0x58`（88 字节）！
   - 验算对齐：入口 `RSP` 末位为 `8`，减去 `0x58` 后总偏移 `0x58 + 0x08 = 0x60`（96 字节，16 的整数倍，末位为 `0`，完美对齐！）。

2. **第 5–9 参数在 `CALL` 前的偏移地址**：
   - `[rsp + 0x00 .. 0x1F]`：32 字节 Shadow Space（对应 `p1..p4`，走 `RCX/RDX/R8/R9`）；
   - `[rsp + 0x20]`：第 5 参数 `p5`
   - `[rsp + 0x28]`：第 6 参数 `p6`
   - `[rsp + 0x30]`：第 7 参数 `p7`
   - `[rsp + 0x38]`：第 8 参数 `p8`
   - `[rsp + 0x40]`：第 9 参数 `p9`
   - `[rsp + 0x48 .. 0x57]`：16 字节对齐与备用补齐区。

3. **Linux System V AMD64 对比**：
   - 前 6 参数走 `RDI, RSI, RDX, RCX, R8, R9`；
   - 剩余 **3 个参数**（`p9, p8, p7`，奇数个！）从右向左 `push` 落栈，占用 `3 × 8 = 24` 字节；
   - 因为 `push rbp` 后 `RSP` 已 16 字节对齐，直接 `push` 3 次（减 24 字节）会让 `RSP` 末位变成 `8`，**必须**在 `push p9` 之前先插入 **`sub rsp, 0x8`** 对齐垫片（`8 + 24 = 32 = 0x20` 字节，恢复 16 字节对齐）；
   - 调用返回后，Caller 执行 **`add rsp, 0x20`** 一次性回收 3 个参数与 8 字节垫片。

</details>

### 练习 2：盲读无符号反汇编——判断 ABI、识别函数类型与还原原型
你在分析一个去除了符号表的 `-O2` 发布版二进制时，看到如下函数（Intel 语法）：

```nasm
sub_140002400:
    mov    QWORD PTR [rsp+0x08], rbx
    mov    QWORD PTR [rsp+0x10], rdx
    mov    QWORD PTR [rsp+0x18], r8
    mov    QWORD PTR [rsp+0x20], r9
    sub    rsp, 0x28
    lea    r8, [rsp+0x38]
    mov    rdx, rcx
    lea    rcx, [rip+0x1a00]
    call   sub_140005000
    add    rsp, 0x28
    mov    rbx, QWORD PTR [rsp+0x08]
    ret
```

请仔细逐行推演：
1. 这是 Windows x64 还是 Linux System V 程序？依据是什么？
2. 第一行 `mov [rsp+0x08], rbx` 和倒数第二行 `mov rbx, [rsp+0x08]` 在干什么？为什么它敢直接往 `[rsp+0x08]` 里写？
3. 第 2–4 行把 `rdx, r8, r9` 写进 `[rsp+0x10..0x20]`，随后在 `sub rsp, 0x28` 之后又执行 `lea r8, [rsp+0x38]`——请计算 `[rsp+0x38]` 指向的是谁？由此推断 `sub_140002400` 极可能是一个什么功能的 C 函数？

<details><summary>点击查看参考答案与解析</summary>

1. **ABI 判断**：**100% 是 Windows x64 PE 二进制**（地址 `0x140002400` 也是典型 Windows PE64 默认基址 `0x140000000` 附近；且使用了 `RCX, RDX, R8, R9` 传参 + `[rsp+0x08..0x20]` Shadow Space + `sub rsp, 0x28`）。

2. **`[rsp+0x08]` 保存 `RBX` 的真相**：
   - `RBX` 是非易失寄存器，函数返回前必须还原；
   - 此函数第 1 参数 `RCX`（例如格式串 `fmt`）不需要被 `va_list` 遍历，因此第 1 个 Shadow Space 槽位 `[rsp+0x08]` 闲置着！
   - 优化编译器果断**借用 `[rsp+0x08]` 保存并恢复 `RBX`**，省去了一次 `push rbx`/`pop rbx` 和对应的栈对齐麻烦！

3. **偏移计算与函数语义还原**：
   - 执行 `sub rsp, 0x28` 之前，`RDX`（第 2 参数）被归位到了 `[rsp_entry + 0x10]`，`R8` 到 `+0x18`，`R9` 到 `+0x20`，而第 5 参数自然紧挨在 `+0x28`；
   - 执行 `sub rsp, 0x28` 后，所有偏移都加上 `0x28`：`0x10 + 0x28 = 0x38`！
   - 所以 **`lea r8, [rsp+0x38]` 拿到的正是 `va_list ap`（指向第 1 个可变参数 `RDX` 的归位地址）**！
   - 再看调用 `sub_140005000` 时的三个参数：`RCX = 全局缓冲区/文件流指针`、`RDX = 原第 1 参数 fmt`、`R8 = va_list ap`——这是一个教科书级标准的 **`vfprintf` / `vsprintf` 变参日志封装函数**（例如 `void my_log(const char *fmt, ...)`）！

</details>

### 练习 3：动手实操——亲手验证 `va_list` 大小差异与 Shadow Space 覆写效应
请在 `/tmp` 中编写一小段 C 代码并编译运行（结束后记得删除 `/tmp` 临时文件）：
1. 打印 `sizeof(__builtin_ms_va_list)` 与 `sizeof(va_list)`，验证 Windows x64 下 `va_list` 仅占 **8 字节**，而 Linux System V AMD64 下 `va_list` 占 **24 字节**（`struct __va_list_tag [1]`）；
2. 在本课 `/tmp/lesson26_lab.c` 的基础上，思考如果把 `sum_ms_varargs` 调用改为传入 **8 个可变参数**（总共 9 个参数：`count=8` + 8 个 64 位整数），`sum_ms_varargs` 内部的循环汇编会多出一行分支吗？为什么？

<details><summary>点击查看参考答案与解析</summary>

1. **快速验证命令与实测输出**：

```bash
cat << 'EOF' > /tmp/check_valist.c
#include <stdio.h>
#include <stdarg.h>
int main(void) {
    printf("sizeof(Windows ms_abi va_list) = %zu bytes\n", sizeof(__builtin_ms_va_list));
    printf("sizeof(Linux SysV va_list)     = %zu bytes\n", sizeof(va_list));
    return 0;
}
EOF
gcc /tmp/check_valist.c -o /tmp/check_valist && /tmp/check_valist
rm -f /tmp/check_valist.c /tmp/check_valist
```

输出为：
```text
sizeof(Windows ms_abi va_list) = 8 bytes
sizeof(Linux SysV va_list)     = 24 bytes
```

2. **传入 8 个可变参数时的循环行为**：
   - **`sum_ms_varargs` 内部汇编一行都不会增加！**
   - 无论调用方传入 5 个、8 个还是 100 个可变参数，第 1–3 个可变参数走 `RDX, R8, R9` 并被归位到 Shadow Space，第 4–100 个可变参数由调用方紧挨着依次排列在高地址栈槽中，整个参数表在内存中始终是一条**连续无间断的 64 位数组**，`add rax, 0x8` 一路扫过去即可，彻底印证了 Shadow Space 设计的简洁威力。

</details>

<!-- NEXT_STEP_NAV_START -->
---

> ⬅️ 上一课：[TooManyParameters.c 逐行反汇编详解](./25-function-parameters-toomanyparameters-c-explanation-archit.md) ｜ 📖 [本课目录](./README.md) ｜ ➡️ 下一课：[函数调用约定全景剖析](./27-function-parameters-callingconventions-architecture-1001-x.md)
