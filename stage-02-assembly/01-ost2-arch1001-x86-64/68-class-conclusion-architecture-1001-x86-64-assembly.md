# 第 68 课：课程结语与 x86-64 结业总复习手册（Class Conclusion - Architecture 1001: x86-64 Assembly）

> 📍 **当前位置**：[首页](../../README.md) › [🧭 通关向导](../../LEARNING-PATH.md) › [阶段 2](../README.md) › [2.1 x86-64 汇编主课（OST2 Arch1001）](./README.md) › 第 68 / 69 课

> | 项目 | 内容 |
> | :--- | :--- |
> | **所属阶段** | [阶段 2：汇编入门（x86-64 主线 & ARM 选修）](../README.md) |
> | **所属课程** | [2.1 x86-64 汇编主课 — OST2 Architecture 1001](./README.md)（第 68 / 69 课） |
> | **原视频 / 课程直达** | [YouTube 第 68 课原视频](https://www.youtube.com/watch?v=TpTr4LP2jDs&list=PLUFkSN0XLZ-m9B0DhHjkXd8foIMuZO1Gd&index=68) ｜ [OST2 官网免费课程页（无广告+测验）](https://ost2.fyi/Arch1001) |
> | **时长 / 章节范围** | `0:48`（OST2 Arch1001 核心主线结课总结；本自学教材在此基础上系统整理了全 68 课知识图谱、x86-64 逆向速查手册、终极综合验收实验与后续进阶路线） |
> | **前置知识** | 第 01–67 课全部内容（x86-64 通用寄存器、栈帧与双平台调用约定、控制流、位运算、移位、乘除、串指令、Intel SDM 查表、手写汇编、CMU Binary Bomb Lab） |
> | **资料溯源与严谨度标注** | 基于本集原视频元数据与对应核心逆向技术原理编写，原样本逐帧细节与偏移请对照原视频；原视频为 `0:48` 结课寄语，本教材将其拓展为完整结业复盘手册，其中终极综合验收实验 `arch1001_capstone.c` 的 Intel/AT&T 双语法反汇编与 GDB 状态快照均在 Linux x86-64（GCC 13.3 + GNU Binutils 2.42 + GDB 15）环境下实测采集。 |

## 本节学习目标

走到 OST2 Architecture 1001 的结课终点，本节旨在帮助你完成一次系统性的“毕业验收”。学完本节后，你应当能够：

1. **俯瞰整套 x86-64 用户态汇编知识体系**：把前 67 课零散学过的寄存器、栈帧、调用约定、标志位、算术逻辑、串指令与 Intel SDM 查表方法编织成一张随时可调用的完整知识地图。
2. **脱离视频独立查阅并背熟核心架构速查表**：准确掌握 16 个 64/32/16/8 位通用寄存器别名及 32 位写入自动零扩展规则、Windows x64 与 Linux System V AMD64 双平台 ABI 关键差异，以及 `ZF/SF/CF/OF` 与 `Jcc` 的精确映射。
3. **一次性打通全课 8 大模块的综合逆向验收实验**：能够逐行读懂一段综合了 7 参调用、结构体偏移、无符号融合范围检查、位掩码优化、移位、`CQO + IDIV` 有符号除法与无分支 `SETG` 的真实反汇编，并对照 Intel/AT&T 双语法与 GDB 内存快照自证。
4. **明确毕业后的逆向工程进阶路线图**：清晰衔接第 69 课彩蛋（IDA Free 实战）、本阶段选修（LaurieWired Practical ARM Assembly）、第 3 阶段静态/动态逆向工具链以及 OST2 后续系统级进阶课程。
5. **避开汇编入门向实战过渡期的四大典型瓶颈**：彻底杜绝 16 字节栈未对齐引发的 SIMD 崩溃、过分迷信反编译器伪代码、死记 `-O0` 模板而无法应对编译器优化，以及忽视 Intel/AT&T 语法差异。

## 核心英文术语对照表

| 英文术语 | 中文含义 | 本课核心理解 |
| :--- | :--- | :--- |
| **ISA (Instruction Set Architecture)** | 指令集架构 | 软硬件之间的契约规范（如 x86-64、ARM/AArch64），定义了寄存器、指令编码、寻址模式与标志位语义 |
| **ABI (Application Binary Interface)** | 应用程序二进制接口 | 决定编译后的二进制函数如何彼此协作的规范，核心包括调用约定、栈对齐要求、结构体对齐与寄存器保存职责 |
| **Caller-saved (Volatile) Register** | 调用者保存（易失）寄存器 | 被调函数可以自由覆盖的寄存器（如 `RAX/RCX/RDX/R8–R11`）；若调用者还需其旧值，必须在 `CALL` 前自行压栈保存 |
| **Callee-saved (Non-volatile) Register** | 被调用者保存（非易失）寄存器 | 被调函数若要使用它，必须在序言（Prologue）中压栈保存、在尾声（Epilogue）中完好恢复（如 `RBX/RBP/R12–R15`） |
| **Prologue & Epilogue** | 函数序言与尾声 | 函数开头建立栈帧、保存非易失寄存器的固定序列，以及函数结尾恢复栈帧与 `RET` 返回的对应序列 |
| **16-Byte Stack Alignment** | 16 字节栈对齐 | x86-64 两大 ABI 共同铁律：执行 `CALL` 指令前 `RSP` 必须为 16 的倍数，否则被调函数执行 `MOVAPS` 等 SIMD 指令会直接段错误崩溃 |
| **Shadow Space vs. Red Zone** | 影子空间 vs. 红区 | Windows x64 要求在 `CALL` 前于 `RSP` 上方预留 32 字节 Shadow Space；Linux SysV 允许叶子函数直接使用 `RSP` 下方 128 字节 Red Zone |
| **RIP-Relative Addressing** | 相对指令指针寻址 | x86-64 招牌寻址模式 `[rip + disp32]`，让位置无关代码（PIE/ASLR）无需重定位即可高效访问全局变量与 `.rodata` 常量 |
| **Zero-Extension Implicit Rule** | 32 位隐式零扩展规则 | x86-64 核心硬件行为：任何写入 32 位寄存器（如 `EAX`）的操作都会自动清零高 32 位，而写入 8/16 位（`AL/AX`）会保留高位不变 |
| **Shrink-Wrapping** | 栈帧收缩包装优化 | 现代编译器（GCC/Clang/MSVC）常用优化：把无需压栈的早退错误分支提前到 `push rbp` 之前执行，减少不必要的栈操作 |
| **Branchless Idiom (`SETcc` / `CMOVcc`)** | 无分支条件赋值惯用法 | 编译器为避免 CPU 分支预测惩罚，将三元表达式 `x >= 100 ? 1 : 0` 编译为 `cmp + setg + movzx`，而非条件跳转 |
| **Decompiler** | 反编译器 | 如 Ghidra、Hex-Rays IDA，能把机器码近似还原为伪 C 代码，但永远无法替代你直接阅读汇编核对底层真相的能力 |

---

## 一、从第 01 课到第 68 课：你已经走过了多远？

回想第 01 课《Why Learn Assembly?》时，屏幕上那一行行满是 `rbp`、`rsp`、`movzx`、`lea`、`jne` 的反汇编还像天书一般陌生；而走到今天的第 68 课《Class Conclusion》，你已经用 **不到 30 条高频核心指令 + Intel SDM 自查能力**，彻底打通了 x86-64 用户态程序的底层黑盒，并且亲手拆解了经典的 CMU Binary Bomb Lab！

下面这张 **OST2 Architecture 1001 全课程 68 课知识全景地图**，把整门课的 10 大阶段浓缩成一份随时可翻阅的复盘目录：

| 课程区间 | 核心模块 | 你已攻克的关键知识点 |
| :--- | :--- | :--- |
| **第 01–04 课** | 架构认知与寄存器基础 | 为什么学汇编、Intel vs AT&T 语法、16 个通用寄存器与 64/32/16/8 位别名、易失/非易失寄存器分工 |
| **第 05–10 课** | 栈机制与核心六大指令 | 栈向下增长（高地址→低地址）、`NOP`/`PUSH`/`POP`/`ADD`/`SUB`/`CALL`/`RET`/`MOV` 与调试器单步追踪 |
| **第 11–21 课** | 局部变量与复合内存布局 | 栈帧局部变量的负偏移 `[rbp-off]`、数组连续布局、`LEA` 寻址、结构体成员偏移与字节对齐填充（Padding） |
| **第 22–32 课** | 函数传参与跨平台调用约定 | Windows x64（`RCX/RDX/R8/R9` + Shadow Space）、Linux SysV（`RDI/RSI/RDX/RCX/R8/R9`）、超额栈参数与 32 位 `cdecl`/`stdcall`/`fastcall` 历史对照 |
| **第 33–38 课** | 控制流与标志位判断 | `RFLAGS`（`ZF/SF/CF/OF`）、`JMP`/`CMP`/`TEST`、有符号与无符号 `Jcc`、`if-else` 反转跳转与 `switch` 跳转表 |
| **第 39–44 课** | 布尔逻辑、循环与位掩码 | `AND`/`OR`/`XOR`/`NOT`、`for`/`while` 循环回边识别、位掩码（Bitmask）提取与清除特定比特位 |
| **第 45–51 课** | 移位、乘法与除法 | `SHL`/`SHR`（无符号逻辑移位）vs `SAR`（有符号算术移位）、`MUL`/`IMUL` 与 `CDQ`/`CQO` + `DIV`/`IDIV` 的 `RDX:RAX` 隐式操作数 |
| **第 52–59 课** | 串操作指令与内存拷贝 | `DF` 方向标志位、`REP STOS`（`memset`/缓冲区清零）、`REP MOVS`（`memcpy`）、隐式指针 `RDI`/`RSI` 与计数器 `RCX` |
| **第 60–64 课** | 官方手册与手写汇编 | RTFM 精读 Intel SDM Volume 2、x86-64 机器码编码（`REX/Opcode/ModR/M/SIB`）、亲手编写并链接汇编函数 |
| **第 65–68 课** | Binary Bomb 综合实战与毕业 | 静动结合拆弹方法论、WinDbg/GDB 实战、从汇编入门正式迈向完整逆向工程工具链 |

下面用一张流程图勾勒出 **Arch1001 六大核心支柱** 以及你毕业后的**下一步进阶路线**：

```mermaid
flowchart LR
    subgraph Arch1001["OST2 Arch1001 已掌握的六大核心支柱"]
        P1["寄存器与位宽切片"]
        P2["栈帧与双平台 ABI"]
        P3["RFLAGS 与控制流"]
        P4["算术、位运算与移位"]
        P5["结构体偏移与串指令"]
        P6["Intel SDM 查表与拆弹"]
    end

    Arch1001 --> Next1["第 69 课彩蛋: IDA Free 静态控制流图实战"]
    Arch1001 --> Next2["阶段 2.2 选修: LaurieWired ARM 汇编 (Android / 固件)"]
    Next1 --> Stage3["阶段 3: 静态反编译 Ghidra / IDA + 动态调试 x64dbg / GDB"]
    Next2 --> Stage3
    Stage3 --> Advanced["专项深化: OST2 Arch2001 系统内核 / 漏洞挖掘 / 恶意软件分析"]
```

---

## 二、x86-64 逆向工程师随身速查总表（Pocket Cheat Sheet）

建议把这一章收藏为书签——无论今后是在 IDA、Ghidra、WinDbg 还是 GDB 中分析样本，90% 的查阅需求都能在这 4 张紧凑图表里 10 秒搞定。

### 1. 16 个通用寄存器位宽切片与硬件截断铁律

```text
 63                     32 31          16 15         8 7          0
+-------------------------+--------------+------------+------------+

[传统 4 组: 含高 8 位别名 AH..DH]  RAX / RBX / RCX / RDX
+------------------------------------------------------------------+
|                            RAX [63:0]                            |
+-------------------------+----------------------------------------+
                          |               EAX [31:0]               |
                          +--------------+-------------------------+
                                         |        AX [15:0]        |
                                         +------------+------------+
                                         |  AH [15:8] |  AL [7:0]  |
                                         +------------+------------+
  (同类: RBX/EBX/BX/BH/BL, RCX/ECX/CX/CH/CL, RDX/EDX/DX/DH/DL)

[索引/栈/帧 4 组: 无高 8 位别名]  RSI / RDI / RSP / RBP
+------------------------------------------------------------------+
|                            RSI [63:0]                            |
+-------------------------+----------------------------------------+
                          |               ESI [31:0]               |
                          +--------------+-------------------------+
                                         |        SI [15:0]        |
                                         +------------+------------+
                                                      | SIL [7:0]  |
                                                      +------------+
  (同类: RDI/EDI/DI/DIL, RSP/ESP/SP/SPL, RBP/EBP/BP/BPL)

[x86-64 新增 8 组: 无高 8 位别名]  R8 ~ R15
+------------------------------------------------------------------+
|                            R8  [63:0]                            |
+-------------------------+----------------------------------------+
                          |               R8D [31:0]               |
                          +--------------+-------------------------+
                                         |       R8W [15:0]        |
                                         +------------+------------+
                                                      | R8B [7:0]  |
                                                      +------------+
  (同类: R9..R15 -> 如 R15 / R15D / R15W / R15B)

★ 写入宽度硬件铁律 (高频考点!):
  1. 写入 32 位寄存器 (如 mov eax, 1 / xor eax, eax / mov edi, edi):
     ==> 硬件自动将高 32 位 [63:32] 全部清零 (隐式零扩展)!
  2. 写入 16 位或 8 位寄存器 (如 mov ax, 1 / mov al, 1 / setg al):
     ==> 高位 [63:16] 或 [63:8] 保持原值不变! 所以常见 setg al 后紧跟 movzx eax, al!
```

### 2. 双平台 64 位调用约定（Windows x64 vs. Linux System V AMD64）终极对照

| 对比维度 | Windows x64 ABI（MSVC / PE / WinDbg） | Linux / macOS System V AMD64 ABI（GCC / Clang / ELF / GDB） |
| :--- | :--- | :--- |
| **整数/指针参数寄存器** | 仅 4 个：**`RCX`, `RDX`, `R8`, `R9`** | 6 个：**`RDI`, `RSI`, `RDX`, `RCX`, `R8`, `R9`** |
| **浮点参数寄存器** | **`XMM0`–`XMM3`**（与整数按位置互斥槽位） | **`XMM0`–`XMM7`**（独立于整数寄存器计数） |
| **超额参数传递** | 第 5 参起由右向左压栈，紧贴 Shadow Space 之上 | 第 7 参起由右向左压栈，位于 `[rsp+0x0]`（进入被调函数且 `push rbp` 后位于 `[rbp+0x10]`） |
| **返回值寄存器** | `RAX`（整数/指针）、`XMM0`（浮点） | `RAX`（主值）+ `RDX`（128 位高 64 位）、`XMM0`–`XMM1` |
| **易失寄存器（Caller-saved）** | `RAX`, `RCX`, `RDX`, `R8`–`R11`, `XMM0`–`XMM5` | `RAX`, `RCX`, `RDX`, `RSI`, `RDI`, `R8`–`R11`, `XMM0`–`XMM15` |
| **非易失寄存器（Callee-saved）** | **`RBX`, `RBP`, `RDI`, `RSI`, `RSP`, `R12`–`R15`**, `XMM6`–`XMM15` | **`RBX`, `RBP`, `RSP`, `R12`–`R15`**（注意：`RDI`/`RSI` 在此为易失！） |
| **特殊栈区机制** | **Shadow Space（`0x20` = 32 字节）**：调用者每次 `CALL` 前必留，位于返回地址上方 | **Red Zone（`0x80` = 128 字节）**：叶子函数可在 `RSP` 下方直接使用而不必先 `sub rsp` |
| **栈对齐与变参特征** | `CALL` 前 `RSP % 16 == 0`；变参浮点需同时放 `XMM` 与对应整数寄存器 | `CALL` 前 `RSP % 16 == 0`；调变参函数（如 `printf`/`sscanf`）前 `AL` 须存传入的 `XMM` 个数（常为 `mov eax, 0`） |

### 3. `RFLAGS` 四大核心标志位与条件跳转 `Jcc`（含 Intel vs AT&T 方向避坑）

执行 `CMP A, B`（Intel 语法）时，硬件等价于计算 **`A - B`** 并丢弃差值，仅更新标志位：
- **`ZF`（Zero Flag）**：结果为 `0`（即 `A == B`）时置 `1`；
- **`SF`（Sign Flag）**：结果最高位（符号位）为 `1` 时置 `1`；
- **`CF`（Carry Flag）**：**无符号**减法发生借位（无符号 `A < B`）时置 `1`；
- **`OF`（Overflow Flag）**：**有符号**补码减法结果溢出（正负号翻转失真）时置 `1`。

| 比较语义（Intel：`cmp A, B`） | 条件跳转指令 | 底层标志位判定条件 | 对应 AT&T 语法写法（极易看反！） |
| :--- | :--- | :--- | :--- |
| 相等 / 不等（`A == B` / `A != B`） | `JE` (`JZ`) / `JNE` (`JNZ`) | `ZF == 1` / `ZF == 0` | `cmp B, A` + `je` / `jne` |
| **有符号**大于 / 大于等于（`A > B` / `A >= B`） | `JG` / `JGE` | `ZF==0 && SF==OF` / `SF==OF` | `cmp B, A` + `jg` / `jge` |
| **有符号**小于 / 小于等于（`A < B` / `A <= B`） | `JL` / `JLE` | `SF != OF` / `ZF==1 \|\| SF!=OF` | `cmp B, A` + `jl` / `jle` |
| **无符号**高于 / 高于等于（`A > B` / `A >= B`） | `JA` / `JAE` (`JNB`) | `CF==0 && ZF==0` / `CF == 0` | `cmp B, A` + `ja` / `jae` |
| **无符号**低于 / 低于等于（`A < B` / `A <= B`） | `JB` (`JC`) / `JBE` | `CF == 1` / `CF==1 \|\| ZF==1` | `cmp B, A` + `jb` / `jbe` |

### 4. 全课高频核心指令速查分组

| 功能分类 | 代表指令（Intel 语法） | 逆向一眼识别要点 |
| :--- | :--- | :--- |
| **数据搬运与扩展** | `MOV`, `MOVZX`, `MOVSX`/`MOVSXD`, `LEA`, `XCHG` | `MOVZX` 常用于无符号扩展或清理高位；`LEA` 既可取地址也极常被编译器当单周期 `a + b*k + c` 算术指令用 |
| **栈与函数调用** | `PUSH`, `POP`, `CALL`, `RET`, `LEAVE` | `CALL` = `push next_rip; jmp target`；`LEAVE` = `mov rsp, rbp; pop rbp` |
| **整数算术与乘除** | `ADD`, `SUB`, `INC`, `DEC`, `NEG`, `IMUL`, `MUL`, `CDQ`/`CQO`, `IDIV`/`DIV` | `IDIV` 前必见 `CDQ`（32 位→`EDX:EAX`）或 `CQO`（64 位→`RDX:RAX`），商进 `EAX/RAX`，余数进 `EDX/RDX` |
| **位运算与移位** | `AND`, `OR`, `XOR`, `NOT`, `SHL`, `SHR`, `SAR` | `xor eax, eax` 是最短清零指令；`SAR` 保留符号位（有符号除 2 的幂），变量移位计数只能放 **`CL`** |
| **比较与无分支** | `CMP`, `TEST`, `Jcc`, `SETcc`, `CMOVcc` | `test rax, rax; je` = 判断指针为 `NULL` 或值为 `0`；`SETcc` 只写 8 位，需搭配 `MOVZX` |
| **批量串操作** | `REP STOSB/D/Q`, `REP MOVSB/D/Q`, `CLD`/`STD` | 对应 `memset` / `memcpy`，`RDI` 目的、`RSI` 源、`RCX` 次数、`RAX` 填充值 |

---

## 三、结课终极综合验收实验：一段代码串起全课 8 大模块

纸上得来终觉浅。为了让你亲手检验自己是否真正达到了 OST2 Arch1001 结业水准，下面我们编写一个仅约 35 行的紧凑综合程序 `/tmp/arch1001_capstone.c`。它在极短篇幅内自然融合了：**结构体偏移、无符号融合范围检测、`NOT+TEST` 位掩码优化、变量移位 `CL`、32 位自赋值零扩展、7 参数调用（寄存器 + 栈参数 + 16 字节栈对齐）、`CQO + IDIV` 有符号 64 位除法、以及无分支 `SETG + MOVZX`**！

### 1. 验收实验源码（`/tmp/arch1001_capstone.c`）

```c
#include <stdio.h>
#include <stdint.h>

typedef struct {
    uint32_t magic;   // 偏移 +0x0 (4 字节)
    uint32_t flags;   // 偏移 +0x4 (4 字节)
    int64_t  offset;  // 偏移 +0x8 (8 字节)
} PacketHeader;

// 7 个整数参数：在 Linux SysV AMD64 下触发“6 寄存器 + 第 7 参压栈”
__attribute__((noinline))
int64_t mix_seven(int64_t a, int64_t b, int64_t c,
                  int64_t d, int64_t e, int64_t f, int64_t g) {
    int64_t sum = a + b + c + d + e + f;
    int64_t q = sum / g;                   // 触发 cqo + idiv
    return (q ^ (g << 2)) - (g & 0x7);     // 混合移位、异或与位掩码
}

// 综合数据包校验：结构体 + 边界判断 + 循环位运算 + 7 参调用 + 三元无分支
__attribute__((noinline))
int audit_packet(const PacketHeader *hdr, const uint32_t *payload, uint32_t len) {
    if (len == 0 || len > 8) {
        return -1;
    }
    if ((hdr->flags & 0x05) != 0x05) {
        return -2;
    }
    uint32_t acc = hdr->magic;
    for (uint32_t i = 0; i < len; i++) {
        acc ^= (payload[i] << (i & 3));
    }
    int64_t score = mix_seven(acc, hdr->offset, len, 10, 20, 30, 5);
    return (score >= 100) ? 1 : 0;
}

int main(void) {
    PacketHeader hdr = { 0x100, 0x07, 42 };
    uint32_t data[4] = { 12, 34, 56, 78 };
    int ok = audit_packet(&hdr, data, 4);
    printf("audit_packet => %d\n", ok);
    return 0;
}
```

### 2. 本地编译与运行

```bash
gcc -O1 -fno-omit-frame-pointer -no-pie -fcf-protection=none -fno-stack-protector -g /tmp/arch1001_capstone.c -o /tmp/arch1001_capstone
/tmp/arch1001_capstone
# 实测输出：
# audit_packet => 1
```

### 3. 完整 Intel 语法反汇编逐行精读（`objdump -d -M intel`）

先看 **`mix_seven`**（短短 17 条指令，集齐了第 7 栈参数、`LEA` 加法/左移、`CQO+IDIV`、32 位零扩展）：

```asm
0000000000401126 <mix_seven>:
  401126: push   rbp                       ; 保存调用者帧指针（进入后 RSP 重新满足 16 字节对齐）
  401127: mov    rbp,rsp                   ; RBP 指向当前保存的旧 RBP
  40112a: mov    rax,rcx                   ; 先腾出 RCX：RAX = 第 4 参 d（因为接下来要用 RCX 接第 7 参）
  40112d: mov    rcx,QWORD PTR [rbp+0x10]  ; ★ 读取第 7 参 g！([rbp+0x0]=旧RBP, [rbp+0x8]=返回地址, [rbp+0x10]=第7参)
  401131: add    rdi,rsi                   ; RDI = a + b
  401134: add    rdi,rdx                   ; RDI = a + b + c
  401137: add    rdi,rax                   ; RDI = a + b + c + d
  40113a: add    rdi,r8                    ; RDI = a + b + c + d + e
  40113d: lea    rax,[rdi+r9*1]            ; ★ LEA 三操作数加法优化：RAX = sum = a+b+c+d+e+f
  401141: cqo                              ; ★ 64 位符号扩展：用 RAX 符号位填满 RDX，拼出 128 位被除数 RDX:RAX
  401143: idiv   rcx                       ; ★ 有符号除法 (RDX:RAX) / g：商存入 RAX，余数存入 RDX
  401146: lea    rdx,[rcx*4+0x0]           ; ★ LEA 优化左移：RDX = g << 2（等价于 g * 4）
  40114e: xor    rax,rdx                   ; RAX = q ^ (g << 2)
  401151: and    ecx,0x7                   ; ★ 32 位写入 ECX 自动清零 RCX 高 32 位！等价于 64 位 g & 7
  401154: sub    rax,rcx                   ; RAX = (q ^ (g << 2)) - (g & 7)（最终返回值）
  401157: pop    rbp                       ; 恢复旧 RBP
  401158: ret                              ; 弹出返回地址并跳回 audit_packet
```

顺便把 `mix_seven` 最容易混淆的几条指令和 **AT&T 语法**（`objdump -d -M att` 实测采集）并列对比，再彻底巩固一次“双语法免晕免疫”：

```asm
; Intel 语法 (dest, src)             |  AT&T 语法 (src, dest)
mov    rcx, QWORD PTR [rbp+0x10]     ;  mov    0x10(%rbp), %rcx
lea    rax, [rdi+r9*1]               ;  lea    (%rdi,%r9,1), %rax
cqo                                  ;  cqto
lea    rdx, [rcx*4+0x0]              ;  lea    0x0(,%rcx,4), %rdx
and    ecx, 0x7                      ;  and    $0x7, %ecx
sub    rax, rcx                      ;  sub    %rcx, %rax  <-- 含义依然是 RAX = RAX - RCX!
```

再看主校验函数 **`audit_packet`**（把现代 GCC `-O1` 的 6 大经典逆向指纹一网打尽）：

```asm
0000000000401159 <audit_packet>:
  ; --- [指纹 1: Shrink-Wrapping 收缩优化 + 无符号区间融合检查] ---
  401159: lea    eax,[rdx-0x1]             ; EAX = len - 1（若 len==0 则回绕成 0xFFFFFFFF！）
  40115c: cmp    eax,0x7                   ; 比较 (len - 1) 与 7
  40115f: ja     4011c7 <audit_packet+0x6e>; ★ 无符号 > 7 一次性拦截 len==0 与 len>8！直接跳去返回 -1
  ; --- [指纹 2: NOT + TEST 合并位掩码全置位判断] ---
  401161: mov    r9,rdi                    ; R9 = hdr 指针备份（易失寄存器暂存）
  401164: mov    eax,DWORD PTR [rdi+0x4]   ; 读取结构体偏移 +0x4：EAX = hdr->flags
  401167: not    eax                       ; ★ 按位取反！若 bit0 和 bit2 原来全是 1，取反后必全为 0
  401169: test   al,0x5                    ; 检测取反后的低字节第 0、2 位是否还有 1
  40116b: jne    4011cd <audit_packet+0x74>; 非零说明原 flags 缺少 0x05 中的某位 → 直接跳去返回 -2！
  ; --- 只有通过两道快速早退关卡后，才真正建立栈帧！---
  40116d: push   rbp                       ; 建立栈帧
  40116e: mov    rbp,rsp
  401171: mov    edi,DWORD PTR [rdi]       ; EDI = acc = hdr->magic（结构体偏移 +0x0）
  401173: mov    r8d,edx                   ; R8D = len（写入 32 位自动清零 R8 高 32 位，方便 64 位比较）
  401176: mov    eax,0x0                   ; EAX = 循环变量 i = 0（高 32 位清零）
  ; --- [指纹 3: 变量移位必须用 CL + 变址数组寻址] ---
  40117b: mov    ecx,eax                   ; ECX = i
  40117d: and    ecx,0x3                   ; ECX = i & 3（CL 装入移位位数 0..3）
  401180: mov    r10d,DWORD PTR [rsi+rax*4]; R10D = payload[i]（4 字节步长变址）
  401184: shl    r10d,cl                   ; ★ 变量左移指令：移位计数操作数只能是 CL！
  401187: xor    edi,r10d                  ; acc ^= (payload[i] << (i & 3))
  40118a: add    rax,0x1                   ; i++
  40118e: cmp    rax,r8                    ; i == len ?
  401191: jne    40117b <audit_packet+0x22>; 未到 len 则继续循环
  ; --- [指纹 4: 32 位自赋值零扩展 + 16 字节栈对齐 + 第 7 参压栈] ---
  401193: mov    edx,edx                   ; ★ 并非废话！把 uint32_t len 零扩展为 64 位 RDX（第 3 参）
  401195: mov    rsi,QWORD PTR [r9+0x8]    ; 第 2 参 RSI = hdr->offset（结构体偏移 +0x8）
  401199: mov    edi,edi                   ; ★ 同样是把 uint32_t acc 零扩展为 64 位 RDI（第 1 参）
  40119b: sub    rsp,0x8                   ; ★ 关键对齐填充！使后续 push 0x5 之后总共下降 16 字节保持对齐
  40119f: push   0x5                       ; ★ 第 7 参 g = 5 压栈！此时 RSP 恰好满足 16 字节对齐！
  4011a1: mov    r9d,0x1e                  ; 第 6 参 R9  = 30 (0x1e)
  4011a7: mov    r8d,0x14                  ; 第 5 参 R8  = 20 (0x14)
  4011ad: mov    ecx,0xa                   ; 第 4 参 RCX = 10 (0x0a)
  4011b2: call   401126 <mix_seven>        ; 调用 mix_seven，将返回地址 0x4011b7 压栈
  4011b7: add    rsp,0x10                  ; 调用者清理栈上的 8 字节参数 + 8 字节对齐填充（共 16 字节）
  ; --- [指纹 5: 无分支三元表达式 (score >= 100 ? 1 : 0)] ---
  4011bb: cmp    rax,0x63                  ; ★ score >= 100 等价于有符号 score > 99 (0x63)
  4011bf: setg   al                        ; 若有符号大于（ZF==0 && SF==OF），AL = 1，否则 AL = 0
  4011c2: movzx  eax,al                    ; 零扩展 AL 到 32 位 EAX（同时清零 RAX 高 32 位）
  4011c5: leave                            ; 销毁栈帧
  4011c6: ret                              ; 返回 1 或 0
  ; --- 早退错误返回块（未触碰栈帧，直接 ret！）---
  4011c7: mov    eax,0xffffffff            ; 返回 -1
  4011cc: ret
  4011cd: mov    eax,0xfffffffe            ; 返回 -2
  4011d2: ret
```

### 4. `mix_seven` 调用瞬间的双平台栈帧对照图（ASCII 图解）

如果把同一个 7 参数函数 `mix_seven(a, b, c, d, e, f, g)` 分别编译到 Linux 与 Windows，进入 `mix_seven` 执行完 `push rbp; mov rbp, rsp` 后，栈帧差异一目了然：

```text
================================================================================
   Linux SysV AMD64 (本实验实测)          |   Windows x64 ABI (若用 MSVC 编译)
   RDI=a, RSI=b, RDX=c, RCX=d, R8=e, R9=f |   RCX=a, RDX=b, R8=c, R9=d
   仅第 7 参 g 在栈上                     |   第 5/6/7 参 e, f, g 全在栈上!
================================================================================
高地址                                     | 高地址
  +-------------------------------------+  |   +---------------------------------+
  | [RBP+0x18] 8B 对齐填充 (sub rsp, 8) |  |   | [RBP+0x40] 第 7 参: g = 5 (8 B) |
  +-------------------------------------+  |   +---------------------------------+
  | [RBP+0x10] 第 7 参: g = 5 (0x5)     |  |   | [RBP+0x38] 第 6 参: f = 30 (8 B)|
  +-------------------------------------+  |   +---------------------------------+
  | [RBP+0x08] RetAddr: 0x0000004011b7  |  |   | [RBP+0x30] 第 5 参: e = 20 (8 B)|
  +-------------------------------------+  |   +---------------------------------+
  | [RBP+0x00] Saved RBP (audit_packet) |<--RBP| [RBP+0x10..0x2F] Shadow Space   |
  +-------------------------------------+  |   |            (32 字节 4 个槽位)   |
低地址                                     |   +---------------------------------+
                                           |   | [RBP+0x08] RetAddr (8 B)        |
                                           |   +---------------------------------+
                                           |   | [RBP+0x00] Saved RBP (8 B)      |<--RBP
                                           |   +---------------------------------+
                                           | 低地址
================================================================================
```

### 5. GDB 真实调试快照验证

使用以下命令在 `idiv rcx` 与 `setg al` 处断点核对寄存器、栈内存与 `eflags`：

```bash
gdb -batch \
  -ex "set disassembly-flavor intel" \
  -ex "b *0x401143" -ex "b *0x4011bf" \
  -ex "run" \
  -ex "info registers rax rdx rcx rbp rsp" \
  -ex "x/3gx \$rbp" \
  -ex "si" -ex "info registers rax rdx" \
  -ex "c" -ex "info registers rax eflags" -ex "c" \
  /tmp/arch1001_capstone
```

实测输出与手工推算逐位吻合：

```text
Breakpoint 1, 0x0000000000401143 in mix_seven (a=<opt>, b=42, c=4, d=10, e=20, f=30, g=5)
rax            0x442               1090             <-- sum = 984 + 42 + 4 + 10 + 20 + 30 = 1090
rdx            0x0                 0                <-- cqo 正数符号扩展为 0
rcx            0x5                 5                <-- 从 [rbp+0x10] 读出的第 7 参 g = 5
rbp            0x7fffffffd470      0x7fffffffd470
0x7fffffffd470: 0x00007fffffffd490  0x00000000004011b7   <-- [rbp+0x0]=旧RBP, [rbp+0x8]=返回地址
0x7fffffffd480: 0x0000000000000005                       <-- [rbp+0x10]=第 7 参 g = 5!

# 单步 si 执行 idiv rcx (1090 / 5) 后：
rax            0xda                218              <-- 商 q = 218 (0xda)
rdx            0x0                 0                <-- 余数 = 0

Breakpoint 2, 0x00000000004011bf in audit_packet
rax            0xc9                201              <-- (218 ^ 20) - 5 = 206 - 5 = 201 (0xc9)
eflags         0x206               [ PF IF ]        <-- cmp 201, 99 结果为正：ZF=0, SF=0, OF=0 => setg al 置 1!
audit_packet => 1
```

---

## 四、毕业之后去哪儿？逆向工程进阶路线与避坑清单

恭喜你！完成 OST2 Architecture 1001 核心 68 课意味着你已经跨越了逆向工程最陡峭的第一道门槛。接下来，你可以按这条清晰路径稳步向上攀登：

1. **立刻衔接第 69 课彩蛋（`IDA Free` 实战 Binary Bomb Phase 1）**：体验专业静态反汇编器的控制流图（CFG）、函数列表、字符串窗口与交叉引用（Xrefs），感受效率的十倍提升。
2. **拓宽多架构视野（本阶段选修 2.2：`LaurieWired Practical ARM Assembly`）**：现实中绝大多数 Android `.so` 原生库、iOS 应用与 IoT 路由器固件运行在 ARM / AArch64 架构上；有了 x86-64 基础，你只需要 11 节课就能迅速打通 RISC Load/Store 架构与 `R0–R15 / LR / PC`。
3. **迈入阶段 3 专业逆向工具链**：系统学习 **Ghidra / IDA** 静态反编译、**x64dbg / GDB / WinDbg** 动态调试、PE/ELF 文件格式解析（导入表 IAT、PLT/GOT、节区权限）。
4. **OST2 官方后续进修课程地图**：
   - **Arch2001（x86-64 OS Internals）**：从用户态 Ring 3 深入内核态 Ring 0（分页机制、IDT 中断、系统调用、MSR、硬件断点）；
   - **Debug1101 / Debug1102**：深入 WinDbg / GDB 高级调试脚本与崩溃转储分析；
   - **Vulns1001（C-family Vulnerabilities）**：将栈帧与汇编知识直接转化为缓冲区溢出、整数溢出与格式化字符串漏洞审计能力。

> [!TIP]
> **逆向视角衔接：有了 Ghidra / IDA 反编译器，为什么你依然离不开今天学透的汇编功底？**
> 许多新手学完汇编后会问：“下一阶段用了 Ghidra F5 一键出伪 C 代码，汇编是不是就没用了？”恰恰相反——**反编译器永远只是“高精度猜测器”**！在遇到非标准调用约定、结构体偏移识别错位、无符号截断（如 `mov edi, edi`）、编译器内联汇编、恶意软件加壳/花指令混淆、或者漏洞利用精确算栈偏移（ROP 链构造）时，伪代码经常产生致命误导。**只有能够随时切回反汇编视图核对真实指令、寄存器和标志位的人，才是真正驾驭工具的逆向工程师。**

---

> [!WARNING]
> **从汇编入门迈向真实逆向工程的 4 大经典避坑清单**
> 1. **忽略 16 字节栈对齐导致手写汇编或调试调用库函数时神秘 `SIGSEGV`**：这是从 Arch1001 毕业后写汇编/Shellcode/Hook 时最常撞的墙！许多现代 `glibc` 与 `MSVC` 函数（尤其是 `printf`）内部会使用 **`movaps xmm0, [rsp+...]`**，只要进入该函数前未保持 `CALL` 前 `RSP % 16 == 0`，CPU 会当场触发通用保护异常崩溃！
> 2. **把 `-O0`（无优化）反汇编特征当成放之四海而皆准的铁律**：真实发布版软件几乎全部用 `-O2` / `-O3` / `/O2` 编译——不再有规整的 `push rbp; mov rbp, rsp`（启用了帧指针省略 `-fomit-frame-pointer`）、局部变量全驻留在寄存器里、除法被替换成“魔数乘法 + 右移”、分支被替换成 `CMOVcc`/`SETcc`。今后多用 `-O1` / `-O2` 对照练习（就像本课实验一样）！
> 3. **只看视频不动手写代码反编译印证**：看懂别人讲的汇编只是被动认知；最快的成长方式是“猜编译结果”——自己写 10 行含 `switch`/位域/结构体的 C 代码，先在脑中预测它会编成什么汇编，再用 `gcc -O2` + `objdump -d -M intel`（或打开 [Godbolt Compiler Explorer](https://godbolt.org/)）对照核验！
> 4. **忘记跨平台 ABI 差异**：在 Linux 上习惯了看 `RDI/RSI` 找前两个参数，切换到 Windows PE 样本（x64dbg/WinDbg）时却忘了换成 **`RCX/RDX`** 并且忽略了 `RDI/RSI` 在 Windows 下是**非易失（Callee-saved）**寄存器，会直接导致参数与局部变量全面看错！

---

## 课后动手小练习

### 练习 1：双平台 ABI 与 16 字节栈对齐排错实战

一位同学刚学完 Arch1001，想在 **Linux x86-64** 上手写一段极简汇编函数 `call_demo`，调用标准库函数 `printf("val=%d\n", 42)`，但程序每次运行到 `printf` 内部的 `movaps XMMWORD PTR [rsp+0x50], xmm0` 时都触发 **Segmentation Fault (`SIGSEGV`)** 崩溃。他的代码如下：

```asm
call_demo:
    lea    rdi, [rip + fmt_str]   ; 第 1 参: "val=%d\n"
    mov    esi, 42                ; 第 2 参: 42
    xor    eax, eax               ; 0 个 XMM 参数
    call   printf
    ret
```

请回答：
1. 为什么在 `call printf` 处触发了 `movaps` 段错误？刚进入 `call_demo` 时 `RSP % 16` 等于多少？
2. 如何在尽量少改动指令的前提下修复这个崩溃（给出修复后的汇编）？
3. 如果把同样的功能移植到 **Windows x64** 平台，除了把参数寄存器改为 `RCX` 和 `EDX` 外，栈指针至少要 `sub rsp, ???` 多少字节？

<details><summary>点击查看参考答案与解析</summary>

1. **崩溃根因：违反 16 字节栈对齐规则！**
   - 当调用者执行 `call call_demo` 时，调用者在 `CALL` 前满足 `RSP % 16 == 0`；
   - `CALL` 指令把 8 字节返回地址压栈后，**刚进入 `call_demo` 函数入口的瞬间，恒有 `RSP % 16 == 8`**！
   - 代码中既没有 `push rbp`，也没有 `sub rsp, 8`，就直接再次 `call printf`，导致 `CALL` 之前 `RSP % 16 == 8`（未对齐！），进入 `printf` 后栈整体偏了 8 字节，最终 `movaps`（要求内存地址严格 16 字节对齐）直接硬件报错 `SIGSEGV`！
2. **修复方案（在 `call printf` 前让 `RSP` 下降 8 字节，返回前恢复）**：
   ```asm
   call_demo:
       sub    rsp, 8                 ; 此时 RSP % 16 == 0，满足 16 字节对齐！
       lea    rdi, [rip + fmt_str]
       mov    esi, 42
       xor    eax, eax
       call   printf
       add    rsp, 8                 ; 恢复栈指针，确保 ret 弹出正确返回地址
       ret
   ```
   *(注：采用 `push rbp; mov rbp, rsp; ...; pop rbp; ret` 同样能通过 `push rbp` 的 8 字节实现对齐。)*
3. **Windows x64 移植所需栈空间**：
   - 需要 **`sub rsp, 0x28`（40 字节）**，并在 `ret` 前 `add rsp, 0x28`！
   - 组成：`0x20`（32 字节强制 **Shadow Space**）+ `0x08`（8 字节补齐 16 字节栈对齐）= `0x28`（40 字节）。

</details>

---

### 练习 2：无源码逆向毕业测验——完整还原函数逻辑

下面是一段经 GCC 编译后的完整 Intel 语法 x86-64 函数（Linux System V AMD64 调用约定）。请不借助编译器，纯手工逆向推导出它的**等价 C 函数原型与完整源码**，并计算 `mystery(0x1234, 3)` 的返回值：

```asm
mystery:
    mov    eax, edi
    and    eax, 0xff
    mov    edx, edi
    shr    edx, 8
    and    edx, 0xff
    add    eax, edx
    imul   eax, esi
    cmp    eax, 0x100
    setae  dl
    movzx  edx, dl
    shl    edx, 16
    or     eax, edx
    ret
```

<details><summary>点击查看参考答案与解析</summary>

1. **逐段汇编语义还原**：
   - 入参：`EDI` = 第 1 个 32 位无符号参数 `uint32_t x`，`ESI` = 第 2 个 32 位无符号参数 `uint32_t k`；
   - `mov eax, edi; and eax, 0xff`：`low = x & 0xFF`（提取最低字节 byte 0）；
   - `mov edx, edi; shr edx, 8; and edx, 0xff`：`high = (x >> 8) & 0xFF`（提取次低字节 byte 1）；
   - `add eax, edx; imul eax, esi`：`val = (low + high) * k`；
   - `cmp eax, 0x100; setae dl; movzx edx, dl`：注意 **`setae` 是无符号大于等于（Above or Equal, `CF == 0`）**！即 `flag = ((uint32_t)val >= 0x100) ? 1 : 0`；
   - `shl edx, 16; or eax, edx`：若 `val >= 0x100`，把第 16 比特位（`0x10000`）置 1：`return val | (flag << 16)`！
2. **等价 C 语言源码**：
   ```c
   uint32_t mystery(uint32_t x, uint32_t k) {
       uint32_t low  = x & 0xFF;
       uint32_t high = (x >> 8) & 0xFF;
       uint32_t val  = (low + high) * k;
       if (val >= 0x100) {
           val |= (1u << 16);
       }
       return val;
   }
   ```
3. **计算 `mystery(0x1234, 3)`**：
   - `low = 0x34`（十进制 `52`），`high = 0x12`（十进制 `18`）；
   - `val = (52 + 18) * 3 = 70 * 3 = 210`（十六进制 **`0xD2`**）；
   - 无符号比较 `0xD2 < 0x100`，因此 `setae dl` 置 `dl = 0`；
   - 最终返回 **`0xD2`（十进制 `210`）**！

</details>

---

### 练习 3：标志位与 Intel / AT&T 双语法 `CMP` 终极辨析

假设当前 32 位寄存器初值为 `EAX = 0x80000000`（有符号 `-2,147,483,648`，无符号 `2,147,483,648`），`EBX = 0x00000001`（`1`）。现在 CPU 执行一条反汇编在 **AT&T 语法**下显示为：

```asm
cmpl   %ebx, %eax
```

请回答：
1. 这条指令转换成 **Intel 语法** 怎么写？CPU 实际计算的是 `EAX - EBX` 还是 `EBX - EAX`？
2. 执行完后，32 位差值（十六进制）以及四个标志位 **`ZF`、`SF`、`CF`、`OF`** 的精确值分别是多少？
3. 紧跟在这条比较指令之后，**有符号跳转 `JL`** 和 **无符号跳转 `JB`** 各自是否会跳转？

<details><summary>点击查看参考答案与解析</summary>

1. **语法转换与计算方向**：
   - AT&T 语法 `cmpl %ebx, %eax` 转为 Intel 语法是 **`cmp eax, ebx`**；
   - CPU 实际计算的是 **`EAX - EBX`**（`0x80000000 - 0x00000001`），千万别把 AT&T 从左到右误读成 `EBX - EAX`！
2. **差值与四大标志位手算验证**：
   - 计算 `0x80000000 - 0x00000001 = 0x7FFFFFFF`；
   - **`ZF = 0`**：结果 `0x7FFFFFFF != 0`；
   - **`SF = 0`**：结果最高位（bit 31）是 `0`（`0x7FFFFFFF` 为正数）；
   - **`CF = 0`**：无符号视角下 `2,147,483,648 >= 1`，减法**没有产生无符号借位**，故 `CF = 0`；
   - **`OF = 1`**：有符号视角下，“最小负数 `INT32_MIN` (`-2147483648`) 减去正数 `1`”理应更负，但 32 位补码回绕成了最大正数 `+2147483647`（`0x7FFFFFFF`），发生**有符号下溢**，故 **`OF = 1`**！
3. **两条条件跳转结果**：
   - **`JL`（有符号小于，判定 `SF != OF`）**：`SF (0) != OF (1)` 为真 → **会跳转！**（完全符合数学事实：`-2,147,483,648 < 1`！这也再次证明有符号比较绝不能只看 `SF`，必须看 `SF XOR OF`！）
   - **`JB`（无符号低于，判定 `CF == 1`）**：`CF == 0` 为假 → **不会跳转！**（完全符合无符号事实：`2,147,483,648 >= 1`！）

</details>

<!-- NEXT_STEP_NAV_START -->
---

> ⬅️ 上一课：[CMU 二进制炸弹实验复盘——六阶段拆弹通法与双平台实战总结](./67-cmu-binary-bomb-lab-outro-architecture-1001-x86-64-assembl.md) ｜ 📖 [本课目录](./README.md) ｜ ➡️ 下一课：[CMU Binary Bomb Lab 第一关实战](./69-arch1001-cmu-binary-bomb-lab-phase-1-in-ida-free.md)
