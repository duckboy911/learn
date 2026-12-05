# 第 57 课：REP MOVS 串传送指令详解与 Journey2memcpy.c 导学（Cool Instructions: REP MOVS: Journey2memcpy.c Intro）

> 📍 **当前位置**：[首页](../../README.md) › [🧭 通关向导](../../LEARNING-PATH.md) › [阶段 2](../README.md) › [2.1 x86-64 汇编主课（OST2 Arch1001）](./README.md) › 第 57 / 69 课

> | 项目 | 内容 |
> | :--- | :--- |
> | **所属阶段** | [阶段 2：汇编入门（x86-64 主线 & ARM 选修）](../README.md) |
> | **所属课程** | [2.1 x86-64 汇编主课 — OST2 Architecture 1001](./README.md)（第 57 / 69 课） |
> | **原视频 / 课程直达** | [YouTube 第 57 课原视频](https://www.youtube.com/watch?v=a613Ur_o960&list=PLUFkSN0XLZ-m9B0DhHjkXd8foIMuZO1Gd&index=57) ｜ [OST2 官网课程主页](https://ost2.fyi/Arch1001) |
> | **时长 / 章节范围** | `2:11`（Cool Instructions 炫酷指令模块 — `REP MOVS` 原理引入与 `Journey2memcpy.c` 实验导学） |
> | **前置知识** | 第 3–8 课（x86-64 通用寄存器、`MOV` 操作数规则与栈帧）、第 27 课（Windows x64 与 System V AMD64 调用约定）、第 52–56 课（`REP` 前缀、`DF` 方向标志与 `REP STOS` 内存填充） |
> | **资料溯源与严谨度** | 基于本集原视频元数据与对应核心逆向技术原理编写，原样本逐帧细节与偏移请对照原视频；本文紧扣 OST2 Architecture 1001 `Cool Instructions: REP MOVS` 模块核心脉络，系统讲解 `REP MOVSB/W/D/Q` 硬件语义、机器码、方向标志与双平台 ABI 约束，并构建等价可复现的教学实验代码 `Journey2memcpy.c`（已在本地 Linux x86-64 GCC 13 + `objdump` + GDB 实测验证），为第 58–59 课的 `memcpy` 深度单步追踪做好前置铺垫。 |

---

## 本节学习目标

完成本课学习并做好 `Journey2memcpy.c` 实验前手算推演后，你应当能够做到：

1. **打破“x86-64 不允许内存到内存直接传送”的常规认知边界**：精准说明为何普通 `mov [rdi], [rsi]` 非法，而字符串指令 `MOVS`（Move String）家族凭借硬编码隐式寄存器（`RSI` 源、`RDI` 目标、`RCX` 计数）成为架构级的“硬件 `memcpy`”。
2. **彻底掌握 `REP MOVS` 四种粒度变体的语法、机器码与状态演变**：熟练区分 `rep movsb`（1B）、`rep movsw`（2B）、`rep movsd`（4B）与 `rep movsq`（8B）在 Intel / AT&T 两种反汇编语法下的写法，明确 `RCX` 表示的是**元素迭代次数而非固定字节数**，并能徒手推演执行前后 `RSI`/`RDI`/`RCX` 与内存内容的变化。
3. **吃透方向标志 `DF`（Direction Flag）与 `RFLAGS` 影响规则**：明确 `DF = 0`（`cld`，正向高地址增长）与 `DF = 1`（`std`，反向低地址递减）的切换机制，牢记 `REP MOVS` **本身绝不修改任何 `RFLAGS` 标志位**，以及双平台 ABI 对函数出入口 `DF == 0` 的强制契约。
4. **辨析 `memcpy` 在 Linux System V AMD64 与 Windows x64 下的关键 ABI 差异**：特别理解为何 Linux 下 `RDI`/`RSI` 天生对齐 `REP MOVS` 且为易失寄存器，而 Windows x64 下参数经 `RCX/RDX/R8` 传入且 `RDI`/`RSI` 为**被调用者保存（非易失）寄存器**，从而预判两平台反汇编形态的本质差别。
5. **理解“Journey2memcpy（通往 `memcpy` 之旅）”的实验动机**：读懂等价教学代码 `Journey2memcpy.c`，在打开反汇编器与调试器之前预测结构体拷贝与动态 `memcpy()` 调用各自的编译去向。

---

## 核心英文术语对照表

| 英文术语 | 中文含义 | 本课核心理解 |
| :--- | :--- | :--- |
| **String Instruction** | 字符串 / 串操作指令 | x86 经典 CISC 指令家族（如 `STOS`/`MOVS`/`SCAS`/`CMPS`），原生面向连续内存块批量操作 |
| **Repeat Prefix (`REP`)** | 重复前缀（操作码 `0xF3`） | 附加在串指令前的单字节前缀，令 CPU 按 `RCX` 计数器循环执行后续串指令直至 `RCX == 0` |
| **Move String (`MOVS`)** | 串传送指令 | x86-64 极少数允许直接“内存 → 内存”传送数据的指令，隐式从 `[RSI]` 读并写入 `[RDI]` |
| **Implicit Operands** | 隐式操作数 | 指令助记符中不显式写出（或在反汇编器中仅作提示显示）、由 CPU 硬件写死的寄存器操作数（`RSI`/`RDI`/`RCX`） |
| **Source Index (`RSI`)** | 源变址寄存器 | 在 `REP MOVS` 中被硬件固定为**源内存地址指针**，每轮拷贝后自动增减 1/2/4/8 字节 |
| **Destination Index (`RDI`)** | 目的变址寄存器 | 在 `REP MOVS` 中被硬件固定为**目标内存地址指针**，每轮拷贝后自动增减 1/2/4/8 字节 |
| **Count Register (`RCX`)** | 循环计数寄存器 | 在 `REP` 循环中保存**剩余迭代次数**（先判 0 再拷贝），结束时必定归零（`RCX == 0`） |
| **Direction Flag (`DF`)** | 方向标志位（`RFLAGS` Bit 10） | 控制串指针递增或递减：`DF = 0`（`cld`）正向递增，`DF = 1`（`std`）反向递减 |
| **Hardware `memcpy`** | 硬件级内存拷贝 | `REP MOVS` 的核心工程隐喻：一条 2–3 字节机器码即可在硬件微码层完成整块内存搬运 |
| **Non-Volatile Register** | 非易失寄存器（被调用者保存） | 函数修改前必须压栈备份、返回前必须恢复的寄存器；**注意 `RDI`/`RSI` 在 Windows x64 下是非易失的，在 Linux 下是易失的** |
| **Memory-to-Memory Copy** | 内存到内存拷贝 | 普通 `mov` 禁止两操作数同时访存，但 `MOVS` 是架构层特例，单条指令完成一次读存与一次写存 |
| **Mnemonic Collision** | 助记符同名碰撞 | 经典逆向陷阱：`MOVSD` 既是 4 字节串传送指令（`A5`），也是 SSE2 双精度浮点标量传送指令（`F2 0F 10/11`） |

---

## 一、课程脉络衔接：从 `REP STOS`（硬件 `memset`）迈向 `REP MOVS`（硬件 `memcpy`）

在刚刚学完的第 52–56 课（`ArrayLocalVariable2.c` 与 `ThereWillBe0xb100d.c`）中，我们认识了 **Cool Instructions（炫酷 CISC 指令）** 模块的第一位主角——**`REP STOS`**。它用一条极短的指令把寄存器 `AL`/`AX`/`EAX`/`RAX` 中的固定填充值反复刷入 `[RDI]` 指向的连续内存中，本质上就是 **硬件级的 `memset()`**（例如编译器初始化局部零数组、或在 Visual Studio Debug 模式下给新栈帧刷满 `0xCCCCCCCC` 哨兵字节）。

从本课（第 57 课）起，我们迎来同一家族的第二位核心主角——**`REP MOVS`**（第 57–59 课，围绕示例程序 `Journey2memcpy.c` 展开）。如果说 `REP STOS` 解决的是“把同一个值铺满一片内存”，那么 `REP MOVS` 解决的则是程序世界里同样高频的需求：**把一片内存原封不动地搬运到另一片内存**——也就是 **硬件级的 `memcpy()`**！

回顾整个 Cool Instructions 模块的知识推进路线：

```mermaid
flowchart LR
    A["第52-56课: REP STOS 硬件 memset"] --> B["第57课: REP MOVS 硬件 memcpy 原理与导学"]
    B --> C["第58课: Journey2memcpy.c 拆解一 追踪进入库函数寻找 rep movsb"]
    C --> D["第59课: Journey2memcpy.c 拆解二 边界情况与总结"]
    D --> E["第60课: 通读 Intel SDM 权威手册查证指令细节"]
```

先把两兄弟摆在同一张对比表里，一秒建立清晰对照：

| 对比维度 | `REP STOS`（第 52–56 课） | `REP MOVS`（第 57–59 课） |
| :--- | :--- | :--- |
| **等价 C 标准库语义** | `memset(dst, val, count)`（单值填充） | `memcpy(dst, src, count)`（块拷贝） |
| **数据来源** | 固定在累加器 **`AL / AX / EAX / RAX`** | 固定在源指针指向的内存 **`[RSI]`** |
| **数据去向** | 固定在目的指针指向的内存 **`[RDI]`** | 固定在目的指针指向的内存 **`[RDI]`** |
| **循环次数寄存器** | **`RCX`**（剩余单元数） | **`RCX`**（剩余单元数） |
| **每轮指针更新** | 仅 **`RDI`** 按 `DF` 加/减 `size` | **`RSI` 与 `RDI` 同时** 按 `DF` 加/减 `size` |
| **能否直接 mem-to-mem** | 否（寄存器 → 内存） | **是（内存 → 内存，x86-64 罕见特例！）** |
| **典型编译器触发场景** | 数组零初始化、`memset`、MSVC Debug 栈 `0xCC` 填充 | 结构体赋值、`memcpy()`、大对象拷贝、Shellcode 搬运 |

---

## 二、`REP MOVS` 架构级原理精讲：隐式寄存器、四种粒度与机器码

### 1. 为什么普通 `MOV` 不行，唯独 `MOVS` 能直接“内存 → 内存”？

早在第 8 课学习 `mov` 时我们就记住了一条 x86-64 铁律：**普通 `mov` 指令的两个操作数绝不能同时是内存地址**，诸如 `mov QWORD PTR [rdi], QWORD PTR [rsi]` 在汇编器里会直接报错——你必须先用寄存器中转：

```asm
; 普通 mov 拷贝 8 字节必须两步中转：
mov    rax, QWORD PTR [rsi]     ; 第 1 步：源内存 -> 寄存器 RAX
mov    QWORD PTR [rdi], rax     ; 第 2 步：寄存器 RAX -> 目标内存
```

之所以这样设计，是因为普通 `mov` 的机器码编码格式（ModR/M 字节）只支持编码**一个**内存寻址表达式（另一个操作数必须是寄存器或立即数）。

而 `MOVS` 之所以能破例完成单指令内存到内存传送，靠的正是 **彻底放弃通用寻址编码，把两个内存指针全部硬编码（Hardcoded / Implicit）成固定寄存器**：
- **源地址（Source）**：永远是 **`RSI`**（逻辑上写作 `ds:[rsi]`，在 x86-64 平坦内存模型下 `DS` 段基址恒为 `0`）；
- **目的地址（Destination）**：永远是 **`RDI`**（逻辑上写作 `es:[rdi]`，在 x86-64 平坦内存模型下 `ES` 段基址恒为 `0`）；
- **重复次数（Count）**：配合 `REP` 前缀时，永远由 **`RCX`** 持有。

因为省掉了 ModR/M 和偏移量字节，一条能搬运成千上万字节的 `rep movsb` 机器码竟然短到只有 **2 个字节（`f3 a4`）**！

### 2. 四种传送粒度变体、机器码与 Intel / AT&T 语法全对照

下面这张表中的所有机器码字节与反汇编输出均已通过本地 Linux x86-64 GCC 13 汇编器与 `objdump` 实测校验：

| 指令简写（Intel） | 单次拷贝粒度 `size` | 总拷贝字节数 | 原始机器码 | GNU `objdump -M intel` 输出 | GNU `objdump`（AT&T 语法）输出 |
| :--- | :---: | :---: | :--- | :--- | :--- |
| **`rep movsb`** | **1 字节**（Byte） | `RCX × 1` | `f3 a4` | `rep movs BYTE PTR es:[rdi],BYTE PTR ds:[rsi]` | `rep movsb %ds:(%rsi),%es:(%rdi)` |
| **`rep movsw`** | **2 字节**（Word） | `RCX × 2` | `66 f3 a5` | `rep movs WORD PTR es:[rdi],WORD PTR ds:[rsi]` | `rep movsw %ds:(%rsi),%es:(%rdi)` |
| **`rep movsd`** | **4 字节**（Dword） | `RCX × 4` | `f3 a5` | `rep movs DWORD PTR es:[rdi],DWORD PTR ds:[rsi]` | **`rep movsl`** `%ds:(%rsi),%es:(%rdi)` |
| **`rep movsq`** | **8 字节**（Qword） | `RCX × 8` | `f3 48 a5` | `rep movs QWORD PTR es:[rdi],QWORD PTR ds:[rsi]` | `rep movsq %ds:(%rsi),%es:(%rdi)` |

请重点观察表中的 **4 个极其关键的细节**：

1. **操作数顺序在 Intel 与 AT&T 中完全相反**：
   - Intel 语法：`rep movs DWORD PTR es:[rdi], DWORD PTR ds:[rsi]` —— **`目的在前（[rdi]），源在后（[rsi]）`**，严格延续 `dest, src` 规则！
   - AT&T 语法：`rep movsl %ds:(%rsi), %es:(%rdi)` —— **`源在前（(%rsi)），目的在后（(%rdi)）`**，且 4 字节后缀是 `l`（long）而不是 `d`！
2. **不同反汇编器的显示习惯差异**：
   - IDA Pro / Ghidra / Visual Studio / WinDbg 通常直接显示简洁助记符 `rep movsb`、`rep movsd`、`rep movsq`；
   - GNU `objdump -M intel` 与 GDB（`set disassembly-flavor intel`）则会把隐式段寄存器与指针显式补全成 `rep movs BYTE PTR es:[rdi], BYTE PTR ds:[rsi]`——看到长形式时不要慌，它和 `rep movsb` 是**完全同一条 2 字节指令 `f3 a4`**！
3. **机器码字节规律一眼看穿**：
   - `f3` = `REP` 前缀；
   - `a4` = 字节版 `MOVSB`；`a5` = 默认 32 位版 `MOVSD`；
   - 加 `66` 操作数宽度覆盖前缀（`66 f3 a5`）把 32 位降为 16 位 `MOVSW`；
   - 加 `48`（`REX.W`）前缀（`f3 48 a5`）把 32 位升为 64 位 `MOVSQ`！
4. **32 位 `mov ecx, N` 为何能安全设置 64 位 `RCX`？**：
   - 在 64 位模式下，`REP` 默认检查完整的 64 位 **`RCX`**（除非附加罕见的 `0x67` 地址宽度覆盖前缀）。但你常会看到编译器只写 `mov ecx, 0x40`（5 字节）而不是 `mov rcx, 0x40`（7–10 字节）——因为我们在第 3 课学过，**x86-64 写入 32 位寄存器 `ECX` 会由硬件自动将 `RCX` 高 32 位清零**，既省指令字节又毫无隐患！

> [!WARNING]
> **逆向高频巨坑：`MOVSD`（串指令）vs. `MOVSD`（SSE2 浮点指令）同名碰撞！**
> 在 Intel 语法反汇编中，你会遇到两条助记符一模一样叫 **`movsd`** 的指令，但它们的含义风马牛不相及：
> - **串传送指令 `movsd`**（通常带 `rep`，机器码 `a5` / `f3 a5`）：Move String **Doubleword**（4 字节整数内存块拷贝，`[rdi] <- [rsi]`），**没有 `xmm` 操作数**；
> - **SSE2 浮点指令 `movsd`**（机器码 `f2 0f 10` / `f2 0f 11`）：Move Scalar **Double-Precision Floating-Point**（8 字节 C 语言 `double` 传送），**必然带有 `xmm0`–`xmm15` 寄存器**，例如 `movsd xmm0, QWORD PTR [rsi]`！
>
> **一秒分辨口诀**：看操作数有没有 **`xmm`**！有 `xmm` 就是 64 位浮点 `double`；没 `xmm`（或前面挂着 `rep`）就是 32 位串传送！在 AT&T 语法下反而不会混淆，因为串传送写作 `movsl`，浮点写作 `movsd`。

---

## 三、硬件执行伪代码、方向标志 `DF` 与 ASCII 状态逐轮演变

### 1. Intel SDM 定义的 `REP MOVS` 精确执行逻辑

当 CPU 执行 `rep movs<size>`（`size ∈ {1, 2, 4, 8}`）时，其架构级可见行为等价于下面这段**前测循环（while，而非 do-while）**：

```c
// REP MOVS<size> 的硬件架构等价伪代码（64 位模式，默认 64 位地址宽度）
while (RCX != 0) {
    // 1. 从 [RSI] 读取 size 字节，写入 [RDI]（内存 -> 内存）
    *(uint<size*8>_t *)RDI = *(const uint<size*8>_t *)RSI;

    // 2. 根据 RFLAGS 中的方向标志 DF (Bit 10) 自动步进两个指针
    if (RFLAGS.DF == 0) {
        RSI += size;    // 正向拷贝：从低地址向高地址推进
        RDI += size;
    } else {            // RFLAGS.DF == 1
        RSI -= size;    // 反向拷贝：从高地址向低地址回退
        RDI -= size;
    }

    // 3. 计数器减 1（注意：此减 1 绝不修改 ZF/SF/CF/OF/PF！）
    RCX -= 1;
}
// 循环结束时：RCX == 0，RSI 与 RDI 均停在“最后一次拷贝之后的下一个元素位置”
```

请注意这里潜伏着 **三条极易在逆向与调试中栽跟头的硬件铁律**：

1. **`RCX == 0` 时什么都不会做（0 次迭代安全）**：因为硬件先判断 `RCX != 0` 再访存，所以即便 `RSI`/`RDI` 此时是无效指针，只要 `RCX == 0`，指令直接跳过不触发段错误（Segfault）。
2. **`REP MOVS` 绝不修改 `RFLAGS` 中的任何标志位**：尽管内部执行了 `RCX -= 1` 和 `RSI/RDI += size`，但这属于串指令内部地址/计数更新逻辑，**`ZF`、`SF`、`CF`、`OF`、`PF` 以及 `DF` 全部原样保留**！不要指望 `rep movsb` 跑完 `RCX` 归零后 `ZF` 会变成 `1`！
3. **方向标志 `DF`（Bit 10，掩码 `0x0400`）受 `CLD` / `STD` 控制，且受 ABI 严格约束**：
   - `cld`（Clear Direction Flag，机器码 `fc`）：将 `DF` 清零（`DF = 0`），指针递增；
   - `std`（Set Direction Flag，机器码 `fd`）：将 `DF` 置一（`DF = 1`），指针递减；
   - **ABI 铁律**：无论是 **Linux System V AMD64 ABI** 还是 **Windows x64 ABI**，都强制规定在**每次函数调用进入与返回时 `DF` 必须为 `0`**！因此编译器生成正向 `rep movs` 前通常**省略 `cld`**（默认相信 `DF == 0`）；若某段手工汇编或 `memmove` 反向拷贝用 `std` 把 `DF` 改成了 `1`，**退出前必须用 `cld` 还原**，否则调用方后续所有串指令都会反向写爆栈帧！

### 2. ASCII 逐轮状态图解：以 `rep movsd`（拷贝 16 字节，`RCX = 4`）为例

假设源缓冲区 `src` 位于 `0x1000`，存放 4 个 32 位整数（16 字节）；目标缓冲区 `dst` 位于 `0x2000`，初始全为 `0x00`；当前 `DF = 0`（正向）：

```text
执行指令前（准备阶段）：
  mov    rsi, 0x1000        ; 源地址 src
  mov    rdi, 0x2000        ; 目的地址 dst
  mov    ecx, 4             ; 迭代次数 = 4（注意：4 * 4B = 16 字节！）
  rep    movsd              ; 机器码 f3 a5（逐 DWORD 搬运）

初始状态（Iter 0，尚未拷贝）：
  RCX = 4  |  DF = 0 (正向 +4)  |  RFLAGS 其余位保持不变
  src [0x1000]: | 11 11 11 11 | 22 22 22 22 | 33 33 33 33 | 44 44 44 44 |
                  ^ RSI=0x1000
  dst [0x2000]: | 00 00 00 00 | 00 00 00 00 | 00 00 00 00 | 00 00 00 00 |
                  ^ RDI=0x2000

第 1 轮后（Iter 1：搬运 [0x1000..0x1003] -> [0x2000..0x2003]）：
  RCX = 3  |  RSI = 0x1004 (+4)  |  RDI = 0x2004 (+4)
  dst [0x2000]: | 11 11 11 11 | 00 00 00 00 | 00 00 00 00 | 00 00 00 00 |
                                ^ RDI=0x2004

第 2 轮后（Iter 2：搬运 [0x1004..0x1007] -> [0x2004..0x2007]）：
  RCX = 2  |  RSI = 0x1008 (+4)  |  RDI = 0x2008 (+4)
  dst [0x2000]: | 11 11 11 11 | 22 22 22 22 | 00 00 00 00 | 00 00 00 00 |
                                              ^ RDI=0x2008

第 3 轮后（Iter 3：搬运 [0x1008..0x100b] -> [0x2008..0x200b]）：
  RCX = 1  |  RSI = 0x100c (+4)  |  RDI = 0x200c (+4)
  dst [0x2000]: | 11 11 11 11 | 22 22 22 22 | 33 33 33 33 | 00 00 00 00 |
                                                            ^ RDI=0x200c

第 4 轮后（Iter 4：搬运 [0x100c..0x100f] -> [0x200c..0x200f]，循环终止！）：
  RCX = 0  |  RSI = 0x1010 (src+16)  |  RDI = 0x2010 (dst+16)
  dst [0x2000]: | 11 11 11 11 | 22 22 22 22 | 33 33 33 33 | 44 44 44 44 |
                                                                          ^ RDI=0x2010 (已越过末尾!)
```

> [!TIP]
> **逆向视角衔接（一）：盯紧 `RDI` 被推进后的“返回值备份”特征！**
> 仔细看上面第 4 轮结束后的 `RDI`：它已经停在了 `0x2010`（`dst + 16`），不再指向原始目标起始地址 `0x2000`！
> 而 C 语言标准库规定 `void *memcpy(void *dst, const void *src, size_t n)` **必须返回原始 `dst` 指针**。
> 因此，你在反汇编任何内联 `memcpy` 或标准库 `memcpy` 开头时，几乎总会看到一条看似多余的 **`mov rax, rdi`**（Linux）或 **`mov rax, rcx`**（Windows）紧跟在函数入口——那就是在 `rep movs` 改写 `RDI` 之前提前把返回值“锁进”`RAX`！以后在无符号二进制里看到“入口 `mov rax, rdi` + 后文 `rep movs`”，十有八九就是编译器内联或定制的 `memcpy`！

### 3. 如果目标与源内存重叠怎么办？为什么需要 `DF = 1`？

设想我们要把 `buf[0..7]` 拷贝到 `buf[4..11]`（`dst > src` 且两块区域重叠了 4 字节）：
- 如果傻傻地用 `DF = 0` 正向拷贝：第 1 轮把 `buf[0..3]` 写入 `buf[4..7]`，直接**覆盖销毁了原本还没来得及读取的 `buf[4..7]`**！
- 正确做法（`memmove` 语义）：先把 `RSI` 指向源区**末尾**（`src + n - size`），`RDI` 指向目的区**末尾**（`dst + n - size`），执行 `std`（置 `DF = 1`）从后往前 `rep movs`，最后立刻执行 `cld` 恢复 `DF = 0`！这也是我们将在第 58–59 课实际观察到的标准库重叠检测逻辑。

---

## 四、双平台 ABI 深度对照：为什么 Windows x64 用 `REP MOVS` 比 Linux 麻烦两倍？

在 OST2 Arch1001 第 27 课我们已经学过 **Linux System V AMD64** 与 **Windows x64（`ms_abi`）** 两大 64 位调用约定。今天遇到 `memcpy(dst, src, n)` + `REP MOVS`，这两个 ABI 的设计差异瞬间被放大到了极致！

| 对比维度 | Linux System V AMD64 ABI | Windows x64 ABI（MSVC / `ms_abi`） |
| :--- | :--- | :--- |
| **第 1 参 `dst`** | **`RDI`**（天然就是 `REP MOVS` 目的寄存器！） | **`RCX`**（撞车了！`RCX` 原本要给计数器用！） |
| **第 2 参 `src`** | **`RSI`**（天然就是 `REP MOVS` 源寄存器！） | **`RDX`**（需要挪到 `RSI`） |
| **第 3 参 `n`** | **`RDX`**（只需一条 `mov rcx, rdx`） | **`R8`**（需要挪到 `RCX`） |
| **`RDI` / `RSI` 易失性** | **Caller-Saved（易失）**：函数可直接改写，无需压栈保存！ | **Callee-Saved（非易失）**：函数若用 `rep movs`，**必须先 `push rdi; push rsi`，返回前 `pop rsi; pop rdi`！** |
| **Shadow Space（影子空间）** | 无 | 调用方调用外部 `memcpy` 前必须在栈顶预留 **32 字节（`0x20`）** |
| **最简内联 `memcpy` 核心形态** | `mov rax, rdi; mov rcx, rdx; rep movsb; ret`（仅 4 条！） | `push rdi; push rsi; mov rax, rcx; mov rdi, rcx; mov rcx, r8; mov rsi, rdx; rep movsb; pop rsi; pop rdi; ret`（10 条！） |

请用下面这张栈帧与寄存器流转图记住 Windows x64 下 `REP MOVS` 函数为什么一定会多出一对 `push rdi / push rsi` 和 `pop rsi / pop rdi`：

```text
Linux System V AMD64 进入 memcpy:        Windows x64 进入 memcpy:
  RDI = dst  (易失，直接用！)              RCX = dst  ──┐──► 备份到 RAX，再移入 RDI
  RSI = src  (易失，直接用！)              RDX = src  ──┼──► 移入 RSI
  RDX = n    ──► mov rcx, rdx             R8  = n    ──┘──► 移入 RCX
  [栈帧无需压入 RDI/RSI]                    栈帧必须先保护调用者的非易失寄存器：
                                           高地址  +--------------------+
                                                   | 返回地址 (RIP)      |
                                                   +--------------------+
                                                   | 保存的旧 RDI (8B)   | <-- push rdi
                                                   +--------------------+
                                           RSP --> | 保存的旧 RSI (8B)   | <-- push rsi
                                           低地址  +--------------------+
```

> [!TIP]
> **逆向视角衔接（二）：一眼辨别 PE（Windows）与 ELF（Linux）里的 `rep movs` 包装函数！**
> 当你在 IDA / Ghidra 里分析 Windows PE 64 位恶意软件或驱动（`.exe` / `.dll` / `.sys`）时，如果看到一个短小函数开头连续 `push rdi`、`push rsi`（或用 `mov [rsp+8], rdi` 存进调用者的 32 字节 Shadow Space 里！），随后把 `RCX/RDX/R8` 倒腾到 `RDI/RSI/RCX` 再执行 `rep movsb/movsd/movsq`，最后 `pop rsi; pop rdi; ret`——不用怀疑，这就是标准 Windows x64 ABI 下的内联/手写 `memcpy`！这正是因为 Windows x64 把 `RDI`/`RSI` 划归非易失寄存器所致。

---

## 五、引入 `Journey2memcpy.c`：为什么叫“通往 `memcpy` 之旅”？

在 OST2 Architecture 1001 本课（第 57 课，时长 2 分 11 秒）中，讲师推出了一个名字极具画面感的实验文件——**`Journey2memcpy.c`**（意为“通往 `memcpy` 之旅”）。

为什么简简单单调用一个 `memcpy()` 要被称作一场“旅程（Journey）”？
因为初学汇编的人往往以为：“我在 C 代码里写了 `memcpy(dst, src, n)`，反汇编应该立刻就能看到一行 `rep movsb` 吧？”
**现实远比想象精彩得多！** 当你在真实编译器（Visual Studio MSVC 或 Linux GCC）中编译并单步步入（Step Into）一段拷贝代码时，你会亲历三种截然不同的命运：

1. **短/固定长度结构体赋值或常量大小拷贝**：编译器可能直接**内联展开**——要么展开成一排普通的 `mov` / `movdqu`（SSE 向量指令），要么在偏向体积优化（`-Os`）或特定阈值下直接原地发射 `rep movsd` / `rep movsq` / `rep movsb`；
2. **动态长度（运行时才能确定 `n`）的 `memcpy()` 调用**：编译器无法在编译期展开，只能生成一条跨模块函数调用 `call memcpy`（Linux 上是 `call memcpy@plt`）；
3. **真正单步步入 `call memcpy` 之后**：你不会一步直达 `rep movs`，而是要先穿过**链接器跳板（Windows 的 ILT Thunk + IAT 间接跳转，或 Linux 的 PLT + GOT + GNU IFUNC 动态分发）**，再进入庞大的运行时库（Windows 的 `VCRUNTIME140.dll` 或 Linux 的 `libc.so.6`），穿越层层“按字节数大小分流”的比较跳转分支，最终才在大块拷贝路径深处撞见真正的 **`rep movsb`**！

下面就是我们围绕本课核心原理构建的**等价可复现教学实验代码 `Journey2memcpy.c`**（已在本地 Linux x86-64 GCC 13 完整实测通过；为了让你同时看到结构体拷贝、动态 `memcpy` 旅程以及 Linux vs. Windows 双 ABI 对比，我们特意包含了 3 个带 `noinline` 标记的小函数）：

```c
// Journey2memcpy.c — OST2 Arch1001 第 57–58 课等价可复现教学示例
// 实验目标：
//   1) 观察固定 256 字节结构体赋值 (*dst = *src) 在 -O0 / -Os / -O2 下的汇编差异
//   2) 观察动态长度 4096 字节 memcpy() 如何穿过 PLT/GOT 踏上寻找 rep movsb 的旅程
//   3) 通过 __attribute__((ms_abi)) 在同一台 Linux 机器上实证 Windows x64 的 RDI/RSI 保护机制
#include <stdint.h>
#include <stddef.h>
#include <string.h>

typedef struct {
    uint32_t tag;            // 4 字节魔数标签
    uint32_t payload[63];    // 63 * 4 = 252 字节载荷；结构体总计 256 字节 (0x100)
} Packet256;

static uint8_t g_src[4096];  // 4 KB 源缓冲区（超过 glibc ERMS 阈值 2112B，确保命中 rep movsb）
static uint8_t g_dst[4096];  // 4 KB 目的缓冲区

// 场景 1：固定大小结构体赋值（编译器可自由决定展开成 mov / xmm / rep movsd）
__attribute__((noinline))
void copy_packet_struct(Packet256 *dst, const Packet256 *src) {
    *dst = *src;
}

// 场景 2：Linux System V AMD64 下的动态长度 memcpy（RDI=dst, RSI=src, RDX=n）
__attribute__((noinline))
void *journey_memcpy(void *dst, const void *src, size_t n) {
    return memcpy(dst, src, n);
}

// 场景 3：Windows x64 (ms_abi) 下的动态长度 memcpy（RCX=dst, RDX=src, R8=n）
__attribute__((noinline, ms_abi))
void *journey_memcpy_win64(void *dst, const void *src, size_t n) {
    return memcpy(dst, src, n);
}

int main(void) {
    // 局部结构体初始化（提示：回想第 52-56 课，GCC 可能会用 rep stosq 清零未显式赋值的尾部！）
    Packet256 p_src = { 0x1337C0DEu, { 1, 2, 3, 4 } };
    Packet256 p_dst;
    copy_packet_struct(&p_dst, &p_src);

    // 在源缓冲区头部 [0..3]、64 字节对齐边界 [64..71] 和尾部 [4092..4095] 埋入特征字节，
    // 方便第 58 课在 GDB 中肉眼观察单步 rep movsb 如何逐字节搬运！
    g_src[0] = 0xDE; g_src[1] = 0xAD; g_src[2] = 0xBE; g_src[3] = 0xEF;
    g_src[64] = 0x11; g_src[65] = 0x22; g_src[66] = 0x33; g_src[67] = 0x44;
    g_src[68] = 0x55; g_src[69] = 0x66; g_src[70] = 0x77; g_src[71] = 0x88;
    g_src[4092] = 0xCA; g_src[4093] = 0xFE; g_src[4094] = 0xBA; g_src[4095] = 0xBE;

    // 使用 volatile 阻止编译器把 4096 当作编译期常量直接折叠掉
    volatile size_t dyn_len = sizeof(g_src); // 4096 (0x1000)
    void *ret = journey_memcpy(g_dst, g_src, dyn_len);

    // 校验 memcpy 返回值是否等于原始 g_dst，并汇总关键字节作为程序退出码
    uint32_t check = (ret == g_dst) ? 1u : 0u;
    return (int)(check + (p_dst.tag & 0xffu) + g_dst[0] + g_dst[64] + g_dst[4095]);
}
```

### 实验前热身：先动手编译验证程序行为并做 4 项预测！

请先在你的 Linux x86-64 终端里把 `Journey2memcpy.c` 编译成三种优化级别的可执行文件（注意保留 `-g` 调试信息，下一课直接进 GDB！）：

```bash
# 1. 未优化版（最接近 OST2 Visual Studio Debug 的逐语句结构，会发 call memcpy@plt）
gcc -Wall -Wextra -O0 -fno-stack-protector -mno-red-zone -g Journey2memcpy.c -o j2m_o0

# 2. 体积优化版（-Os：极度偏爱紧凑的 2 字节 rep movs 指令！）
gcc -Wall -Wextra -Os -fno-stack-protector -mno-red-zone -g Journey2memcpy.c -o j2m_os

# 3. 性能优化版（-O2：体会现代编译器如何权衡 SIMD 向量指令与尾调用 jmp memcpy@plt）
gcc -Wall -Wextra -O2 -fno-stack-protector -mno-red-zone -g Journey2memcpy.c -o j2m_o2

# 运行验证退出码：
./j2m_o0; echo "Exit Code = $?"
```

预期运行输出：

```text
Exit Code = 140
```

先自己手算核对一下为什么退出码是 **`140`**（Linux 退出码对 256 取模）：
- `check = 1`（`ret == g_dst` 为真）
- `p_dst.tag & 0xff = 0x1337C0DE & 0xff = 0xDE = 222`
- `g_dst[0] = 0xDE = 222`
- `g_dst[64] = 0x11 = 17`
- `g_dst[4095] = 0xBE = 190`
- 总和 = `1 + 222 + 222 + 17 + 190 = 652`；`652 mod 256 = 140`（`0x8C`）！

在翻开第 58 课揭晓完整反汇编和 GDB 单步实况之前，请先在脑海里写下你对以下 4 个问题的预测：
1. 在 `j2m_os`（`-Os` 体积优化）中，`copy_packet_struct` 要拷贝 256 字节，如果编译器选用 `rep movsd`（每次 4 字节），那么 `ECX` 应该被加载成多少？
2. 同样在 `j2m_os` 中，比较 `journey_memcpy`（Linux System V）与 `journey_memcpy_win64`（Windows x64）：后者比前者多了哪几条栈操作和寄存器搬移指令？
3. 在 `j2m_o0` 中初始化局部结构体 `p_src` 时，为什么第 52–56 课的老朋友 `rep stosq` 会再次现身？
4. 当我们在 GDB 中用 `si`（单步步入）穿过 `call memcpy@plt` 真正踩在 `rep movsb` 上，如果再敲一次 `si`，你猜 `RCX` 会直接变成 `0`，还是仅仅减 `1`？

> [!TIP]
> **逆向视角衔接（三）：恶意软件 Shellcode 与加壳器里的 `rep movsb` 标志性指纹**
> 不仅标准库爱用 `rep movs`，实战逆向中也经常在以下三个地方撞见它：
> 1. **自定义 PE 加载器 / 反射式 DLL 注入（Reflective DLL Injection）**：把解密后的节区（`.text`/`.rdata`/`.data`）逐段搬运到 `VirtualAlloc` 申请的新内存页时，手写汇编或 `-Os` 编译的 stub 常直接生成 `rep movsb`；
> 2. **Shellcode 体积极限压缩**：2 字节 `f3 a4` 就能替代十几字节的拷贝循环，非常适合缓冲区溢出漏洞利用的紧凑载荷；
> 3. **Linux 内核与驱动里的 `copy_from_user` / `copy_to_user`**：内核态与用户态之间跨边界搬运数据时，底层核心热路径同样大量使用 `rep movsb`（搭配异常修复表 `.fixup` 处理缺页异常）。

---

## 课后动手小练习

### 练习 1：手算 `REP MOVS` 四种粒度与执行后寄存器终态

某段 x86-64 汇编片段在执行前状态如下（所有地址均为虚拟地址，当前 `RFLAGS.DF == 0`，`ZF == 0`）：
- `RSI = 0x00007fff00001000`
- `RDI = 0x00007fff00002000`
- `RCX = 0x0000000000000010`（十进制 `16`）

请分别计算当 CPU 执行以下三条**互不相关的独立指令**后，**总共拷贝了多少字节**，以及指令结束时 **`RCX`、`RSI`、`RDI` 与 `ZF`** 的精确值：
1. `rep movsb`
2. `rep movsd`
3. `rep movsq`

<details><summary>点击查看参考答案与解析</summary>

1. **执行 `rep movsb`（粒度 1 字节）**：
   - 总拷贝字节数：`16 × 1 = 16` 字节（`0x10` 字节）；
   - `RCX = 0x0`；
   - `RSI = 0x00007fff00001010`（`+0x10`）；
   - `RDI = 0x00007fff00002010`（`+0x10`）；
   - **`ZF = 0`（保持不变！）**。

2. **执行 `rep movsd`（粒度 4 字节）**：
   - 总拷贝字节数：`16 × 4 = 64` 字节（`0x40` 字节）；
   - `RCX = 0x0`；
   - `RSI = 0x00007fff00001040`（`+0x40`）；
   - `RDI = 0x00007fff00002040`（`+0x40`）；
   - **`ZF = 0`（保持不变！）**。

3. **执行 `rep movsq`（粒度 8 字节）**：
   - 总拷贝字节数：`16 × 8 = 128` 字节（`0x80` 字节）；
   - `RCX = 0x0`；
   - `RSI = 0x00007fff00001080`（`+0x80`）；
   - `RDI = 0x00007fff00002080`（`+0x80`）；
   - **`ZF = 0`（保持不变！）**。

**关键复盘**：`RCX` 永远代表**迭代次数**而非固定字节数；且 `REP MOVS` 绝不触碰 `RFLAGS` 中的任何标志位——千万不要因为 `RCX` 归零而误以为 `ZF` 会变 `1`！

</details>

---

### 练习 2：方向标志 `DF = 1` 与“遗忘 `cld`”引发的隐蔽 Bug 诊断

假设一位工程师在 x86-64 汇编里手写了一段支持重叠内存的反向拷贝片段：

```asm
; 期望把 src[0..7]（地址 0x4000..0x4007）反向拷贝到 dst[0..7]（地址 0x4004..0x400b）
    lea    rsi, [rax + 7]      ; RSI = 0x4007 (源区最后一个字节)
    lea    rdi, [rdx + 7]      ; RDI = 0x400b (目的区最后一个字节)
    mov    ecx, 8              ; 拷贝 8 个字节
    std                        ; 设置 DF = 1（反向递减）
    rep    movsb               ; 从高地址往低地址搬运 8 字节
    ret                        ; ★ 致命 Bug：忘了还原 DF！
```

请回答：
1. 执行完 `rep movsb` 后，寄存器 `RSI`、`RDI`、`RCX` 的最终值分别是多少？（注意不要差 1！）
2. 这段代码在 `ret` 前遗漏了什么指令？为什么它会导致调用方后续看似完全无辜的 C 库调用（如 `memcpy` 或 `memset`）突然触发难以复现的内存破坏崩溃？

<details><summary>点击查看参考答案与解析</summary>

1. **执行完 `rep movsb` 后的精确终态**：
   - 每次迭代 `RSI` 和 `RDI` 都会在拷贝后**减 1**，共迭代 8 次：
     - 第 1 轮拷贝 `0x4007 -> 0x400b`，之后 `RSI = 0x4006, RDI = 0x400a, RCX = 7`；
     - ……
     - 第 8 轮拷贝 `0x4000 -> 0x4004`，之后 **`RSI = 0x3fff`、`RDI = 0x4003`、`RCX = 0`**！
   - 注意：`RSI` 与 `RDI` 最终停在首字节**再往前退 1 字节**的位置（即 `0x3fff` 和 `0x4003`），这与正向拷贝最终停在末字节之后 1 字节完全对称！

2. **遗漏指令与灾难后果**：
   - 在 `ret` 前必须补上 **`cld`**（机器码 `fc`），将 `RFLAGS.DF` 清零恢复为 `0`。
   - **后果**：System V AMD64 与 Windows x64 ABI 都规定所有函数默认假设入口处 `DF == 0`，因此标准库（`memcpy`/`memset`/`memmove`）和编译器生成的内联 `rep stos`/`rep movs` **通常不会再额外执行 `cld`**。一旦上述函数带着 `DF == 1` 返回，后续调用方只要执行任何一次正向 `rep stos` 或 `rep movs`，指针都会**一路向低地址倒着写**，瞬间踩烂栈上的返回地址、局部变量或相邻堆块！

</details>

---

### 练习 3：一眼识别助记符与双平台 ABI 形态

下面给出两段真实反汇编片段（Intel 语法）。请分别指出它们所属的平台 ABI（Linux System V AMD64 还是 Windows x64），并判断片段中哪一条是串传送指令、哪一条是浮点指令：

- **片段 A**：
  ```asm
  func_a:
      push   rdi
      push   rsi
      mov    rax, rcx
      mov    rdi, rcx
      mov    rsi, rdx
      mov    rcx, r8
      rep movsb
      pop    rsi
      pop    rdi
      ret
  ```
- **片段 B**：
  ```asm
  func_b:
      movsd  xmm0, QWORD PTR [rdi]
      addsd  xmm0, QWORD PTR [rsi]
      ret
  ```

<details><summary>点击查看参考答案与解析</summary>

1. **片段 A**：
   - **平台 ABI**：**Windows x64 ABI**。
   - **判断依据**：
     - 入口先 `push rdi; push rsi`、出口 `pop rsi; pop rdi`（因为在 Windows x64 下 `RDI`/`RSI` 属于非易失寄存器）；
     - 3 个参数分别来自 `RCX`（`dst`，先备份进 `RAX` 作返回值再交给 `RDI`）、`RDX`（`src`，交给 `RSI`）与 `R8`（`n`，交给 `RCX`）；
     - 核心指令 **`rep movsb`** 是典型的 1 字节串传送指令（实现标准 `memcpy` 语义）。

2. **片段 B**：
   - **平台 ABI**：**Linux System V AMD64 ABI**（前两个指针参数直接由 `RDI`、`RSI` 传入，浮点数返回值放在 `XMM0`）。
   - **指令属性**：这里的 **`movsd xmm0, QWORD PTR [rdi]` 不是串传送指令**，而是 **SSE2 双精度浮点加载指令**（读取 `double *a` 所指的 8 字节浮点数到 `XMM0`，接着与 `*b` 相加后返回，等价于 C 函数 `double add_ptr(double *a, double *b) { return *a + *b; }`）。只要看到 `xmm` 寄存器与 `QWORD PTR`，就能瞬间排除 4 字节串传送 `MOVSD`！

</details>

<!-- NEXT_STEP_NAV_START -->
---

> ⬅️ 上一课：[ThereWillBe0xb100d.c 拆解（二）—— 栈帧布局、跨 ABI 寄存…](./56-cool-instructions-rep-stos-therewillbe0xb100d-c-explanatio.md) ｜ 📖 [本课目录](./README.md) ｜ ➡️ 下一课：[Journey2memcpy.c 深度拆解（上）：穿越跳板深入 memcpy 追踪…](./58-cool-instructions-rep-movs-journey2memcpy-c-explanation-1.md)
