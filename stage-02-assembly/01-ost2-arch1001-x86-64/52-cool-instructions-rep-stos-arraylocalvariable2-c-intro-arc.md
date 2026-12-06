# 第 52 课：CISC 特色指令之 REP STOS 与 ArrayLocalVariable2.c 导学（Cool Instructions: REP STOS: ArrayLocalVariable2.c Intro）

> 📍 **当前位置**：[首页](../../README.md) › [🧭 通关向导](../../LEARNING-PATH.md) › [阶段 2](../README.md) › [2.1 x86-64 汇编主课（OST2 Arch1001）](./README.md) › 第 52 / 69 课

> | 项目 | 内容 |
> | :--- | :--- |
> | **所属阶段** | [阶段 2：汇编入门（x86-64 主线 & ARM 选修）](../README.md) |
> | **所属课程** | [2.1 x86-64 汇编主课 — OST2 Architecture 1001](./README.md)（第 52 / 69 课） |
> | **原视频 / 课程直达** | [Cool Instructions: REP STOS: ArrayLocalVariable2.c Intro - Architecture 1001: x86-64 Assembly](https://www.youtube.com/watch?v=W33kNdh9gxY&list=PLUFkSN0XLZ-m9B0DhHjkXd8foIMuZO1Gd&index=52)（[OST2 官网课程页](https://ost2.fyi/Arch1001)） |
> | **时长 / 章节范围** | `3:41`（OST2 Arch1001 CISC 可重复指令模块开篇：`REP STOS` 机制精讲与 `ArrayLocalVariable2.c` 导学） |
> | **前置知识** | 第 17–18 课（`ArrayLocalVariable.c` 局部数组与栈布局）、第 27 课（Windows x64 与 System V AMD64 调用约定）、第 50–51 课（隐式/硬编码寄存器概念） |
> | **资料溯源与严谨度** | 基于本集原视频元数据与对应核心逆向技术原理编写，原样本逐帧细节与偏移请对照原视频；本文全部可复现 C 源码、Intel/AT&T 双语法反汇编、Windows x64 (`ms_abi`) 对照与 GDB 逐次迭代快照均在 Ubuntu Linux x86-64 `gcc 13.3.0`、`objdump 2.42` 与 `gdb 15.0` 下实测采集验证，并同步剖析 MSVC Debug/Release 下的典型生成形态。 |

---

## 本节学习目标

完成本课学习并亲手在 GDB 中观测完 `REP STOS` 的逐拍执行行为后，你应当能够做到：

1. **彻底掌握 `REP` 前缀与 `STOSB`/`STOSW`/`STOSD`/`STOSQ` 指令家族**：牢记硬件隐式绑定的三个寄存器（**`RDI` 目标地址、`AL/AX/EAX/RAX` 填充值、`RCX` 迭代次数**）与一个标志位（**`RFLAGS.DF` 方向标志**），并准确区分 Intel 语法与 AT&T 语法写法。
2. **精准计算 `REP STOS` 的总填充字节数与执行后寄存器终态**：区分“`RCX` 是元素次数而非总字节数”的易错点，明确执行结束后 `RCX == 0`、`RDI` 指向缓冲区末尾之后一个元素的地址，且 `REP STOS` **不修改任何标志位**。
3. **洞悉双平台 ABI 对 `REP STOS` 的深刻影响**：理解为何在 **Windows x64 ABI** 中使用 `rep stos` 必须先 `push rdi` / 尾声恢复 `rdi`（`RDI` 非易失），而在 **Linux System V AMD64 ABI** 中无需保存 `RDI` 但必须防范第 1 函数参数被覆写；同时认识 MSVC Debug 著名的 `0xCCCCCCCC`（`rep stosd`）栈帧初始化指纹。
4. **带着精准问题清单进入 `ArrayLocalVariable2.c` 实验**：对比第 17–18 课的未初始化数组 `short b[6];` 与本课新增的零初始化 `short b[6] = {0};`，能够预判编译器生成的内存初始化指令并衔接第 53 课的逐行讲解。

---

## 核心英文术语对照表

| 英文术语 | 中文含义 | 本课核心理解 |
| :--- | :--- | :--- |
| **CISC (Complex Instruction Set Computer)** | 复杂指令集计算机 | x86-64 的核心设计基因：允许单条指令内建隐式循环，一口气完成整块内存填充或拷贝 |
| **String Instructions** | 串操作指令族 | x86 专用于批量内存处理的指令家族（`STOS`、`MOVS`、`SCAS`、`CMPS`、`LODS`），硬件固定使用 `RSI`/`RDI` |
| **`STOS` (Store String)** | 串存储指令 | 将累加器（`AL`/`AX`/`EAX`/`RAX`）写入 `[RDI]`，并按 `DF` 自动增减 `RDI` 指针 1/2/4/8 字节 |
| **`REP` Prefix (`0xF3`)** | 重复指令前缀 | 位于机器码首字节 `0xF3`，令后随的串操作指令按 `RCX` 计数器循环执行直到 `RCX == 0` |
| **Destination Index (`RDI`)** | 目的变址寄存器 | `STOS` 的隐式目标地址指针；它的英文全称 **D**estination **I**ndex 正源自串操作指令 |
| **Loop Counter (`RCX`)** | 循环计数寄存器 | `REP` 的隐式迭代计数器（**C**ounter），记录还剩多少个“元素”待写入，每轮自动减 1 |
| **Direction Flag (`DF`)** | 方向标志位（`RFLAGS` 第 10 位） | 控制串操作指针移动方向：`DF = 0` 向高地址递增，`DF = 1` 向低地址递减 |
| **`CLD` / `STD`** | 清零 / 置位方向标志指令 | `cld`（`fc`）置 `DF = 0`，`std`（`fd`）置 `DF = 1`；两大 64 位 ABI 均约定函数调用时 `DF` 必须为 `0` |
| **Zero-Initialization (`= {0}`)** | 局部数组零初始化 | C 语法 `short b[6] = {0};`，强制编译器在栈上把数组所有元素清零，是触发 `rep stos` 的经典诱因 |
| **Non-Volatile / Callee-Saved** | 非易失 / 被调方保存寄存器 | Windows x64 中 `RDI` 属于此类，函数只要用 `rep stos` 改写 `RDI` 就必须在序言保存、尾声恢复 |
| **ERMS (Enhanced REP MOVSB/STOSB)** | 增强型快速串操作 | 现代 Intel/AMD CPU 的硬件微码优化，让单条 `rep stosb` 内部自动按缓存行（64B）高速清零 |
| **Single-Step Iteration Trap** | 单步单次迭代陷阱 | 调试器里对 `rep stos` 按 `si` 只会执行 **1 轮** 而不是整个循环，`RIP` 会停在原地直到 `RCX` 归零 |

---

## 一、为什么叫 “Cool Instructions”？——从手写循环到“单指令硬件 `memset`”

在进入本课之前，你已经学完了 x86-64 最核心的通用指令骨架：数据搬移（`MOV`/`LEA`）、栈与函数调用（`PUSH`/`POP`/`CALL`/`RET`）、分支循环（`CMP`/`TEST`/`Jcc`）、布尔逻辑、移位以及乘除法。从第 52 课开始，OST2 Architecture 1001 开启了一个极具 x86 特色的新单元——**Cool Instructions（CISC 特色串操作指令）**，包含两大明星：
- **第 52–56 课：`REP STOS`** —— 硬件级单指令 `memset`（批量填充内存）；
- **第 57–59 课：`REP MOVS`** —— 硬件级单指令 `memcpy`（批量拷贝内存）。

试想一下：如果我们要把栈上一段 128 字节的局部数组全部清零，在精简指令集（RISC，如 ARM/RISC-V）或用前面学过的普通指令来写，需要至少 4–5 条指令组成一个显式循环（写内存 → 指针加 8 → 计数器减 1 → 判断非零 → `jnz` 跳回）。

而在 **CISC 基因浓厚的 x86-64** 里，CPU 直接把整个循环做进了微码硬件：只需要提前摆好 3 个寄存器，然后发射**仅仅 3 个字节机器码（`f3 48 ab`）**的一条指令：

```nasm
rep stos QWORD PTR es:[rdi], rax    ; 简写：rep stosq（仅 3 字节！自动循环 RCX 次，填满整块内存！）
```

这条指令本身就等价于 C 标准库的 `memset`！这也是为什么它不仅高频出现在**零初始化局部数组**、**清空结构体**与 **MSVC Debug 栈初始化**中，更在 **Shellcode 编写**与**恶意代码体积压缩**里备受青睐——3 字节就能顶替一大段清零循环。

---

## 二、彻底拆解 `REP STOS` 的硬件机理

### 1. 四个宽度变体与机器码对照（Intel vs AT&T）

`STOS`（**STO**re **S**tring）并不是一条指令，而是按每次写入的字节宽度分为四个兄弟，加上 `REP` 前缀（机器码固定为首字节 `0xF3`）后构成完整的批量填充指令族：

| 简写助记符 (Intel) | 完整反汇编写法 (`objdump -M intel`) | AT&T 语法 (`objdump` 默认) | 机器码 | 每次写入源 | 单步指针步长 (`DF=0`) | 总写入字节数 |
| :--- | :--- | :--- | :--- | :---: | :---: | :--- |
| **`rep stosb`** | `rep stos BYTE PTR es:[rdi], al` | `rep stos %al, %es:(%rdi)` | `f3 aa` | `AL` (1B) | `RDI += 1` | `RCX × 1` |
| **`rep stosw`** | `rep stos WORD PTR es:[rdi], ax` | `rep stos %ax, %es:(%rdi)` | `f3 66 ab` | `AX` (2B) | `RDI += 2` | `RCX × 2` |
| **`rep stosd`** | `rep stos DWORD PTR es:[rdi], eax` | `rep stos %eax, %es:(%rdi)` | `f3 ab` | `EAX` (4B) | `RDI += 4` | `RCX × 4` |
| **`rep stosq`** | `rep stos QWORD PTR es:[rdi], rax` | `rep stos %rax, %es:(%rdi)` | `f3 48 ab` | `RAX` (8B) | `RDI += 8` | `RCX × 8` |

细心的读者一定注意到了两个语法细节：
1. **为什么会出现 `es:[rdi]`？** 这是 16/32 位 x86 分段内存时代的历史遗产（当时规定串操作目的段强制绑定 `ES` 段寄存器）。在 **64 位长模式（Long Mode）**下，硬件强行把 `ES` 段基址视作 `0`，因此 `es:[rdi]` 与平坦地址 `[rdi]` 完全等价，阅读反汇编时直接忽略 `es:` 即可。
2. **Intel 与 AT&T 方向相反**：Intel 写 `rep stos QWORD PTR es:[rdi], rax`（目标地址 `[rdi]` 在左，填充值 `rax` 在右）；AT&T 写 `rep stos %rax, %es:(%rdi)`（源值 `%rax` 在左，目标 `(%rdi)` 在右），而且在 GCC 内联汇编里按 AT&T 习惯常写作 `rep stosl`（`l` = 32 位 long，对应 Intel 的 `rep stosd`）。

### 2. 硬件微码等价逻辑（Mermaid 流程图）

CPU 执行 `rep stos` 时，硬件内部严格执行如下 **`while`（先判断后执行）** 逻辑：

```mermaid
flowchart TD
    Start["进入 REP STOS (宽度 W = 1, 2, 4 或 8 字节)"] --> Check{"检查计数器: RCX == 0 ?"}
    Check -- "是 (直接结束, 0 次写入)" --> Done["退出指令, 执行 RIP 下一条指令 (RFLAGS 保持不变)"]
    Check -- "否 (RCX > 0)" --> Store["写入内存: 将 AL/AX/EAX/RAX 存入地址 RDI"]
    Store --> Dir{"检查方向标志: RFLAGS.DF == 0 ?"}
    Dir -- "DF == 0 (正向, 常规 ABI 默认)" --> Inc["目标指针递增: RDI = RDI + W"]
    Dir -- "DF == 1 (反向, 曾执行 STD)" --> Dec["目标指针递减: RDI = RDI - W"]
    Inc --> Sub["计数器递减: RCX = RCX - 1"]
    Dec --> Sub
    Sub --> Check
```

请牢记这张流程图里最容易考到的 **4 条铁律**：
1. **`RCX == 0` 是安全的空操作**：因为先判零再执行，若进入前 `RCX` 就是 `0`，不会向 `[RDI]` 写入任何字节，也不会改动 `RDI`！
2. **`RCX` 决定“写入几次”，不是“多少字节”**：`rep stosq` 配合 `rcx = 0x10`（16）会清零 **`16 × 8 = 128` 字节**（`0x80`），而不是 16 字节！
3. **执行结束后的寄存器终态**：`RCX` 必然变为 `0`；填充值寄存器 `RAX` 保持原值不变；`RDI` 停在**最后写入字节的下一个地址**（即 `初始 RDI + 初始 RCX × W`，当 `DF = 0` 时）。
4. **标志位完全免疫**：`REP STOS` 虽然内部在做 `RCX - 1` 和 `RDI ± W`，但它**绝不修改 `ZF`、`SF`、`CF`、`OF`、`PF`、`AF` 或 `DF` 中的任何一位**！

### 3. 对齐的 ASCII 内存与寄存器逐拍演变图（以 `rep stosd` 填充 `0xCCCCCCCC` 为例）

下面直观画出当初始 `RDI = 0x7fffffffcea0`、`RCX = 4`、`EAX = 0xcccccccc`、`DF = 0` 时，`rep stos DWORD PTR es:[rdi], eax` 每一拍对栈内存与寄存器的精确改写：

```text
初始状态 (执行 rep stosd 前):
  RDI = 0x7fffffffcea0  |  RCX = 4  |  EAX = 0xcccccccc  |  DF = 0 (正向递增, 步长 +4)
  内存地址:     [...cea0]      [...cea4]      [...cea8]      [...ceac]      [...ceb0]
  内存内容:   | 0x11111111 | | 0x22222222 | | 0x33333333 | | 0x44444444 | | (相邻数据)
              ^
              RDI

第 1 轮迭代结束 (若在 GDB 按 1 次 si，会精确停在这里，RIP 仍在 rep stosd!):
  RDI = 0x7fffffffcea4  |  RCX = 3  |  EAX = 0xcccccccc  |  DF = 0
  内存内容:   | 0xcccccccc | | 0x22222222 | | 0x33333333 | | 0x44444444 | | (相邻数据)
                             ^
                             RDI (+4)

第 2 轮迭代结束:
  RDI = 0x7fffffffcea8  |  RCX = 2  |  EAX = 0xcccccccc  |  DF = 0
  内存内容:   | 0xcccccccc | | 0xcccccccc | | 0x33333333 | | 0x44444444 | | (相邻数据)
                                            ^
                                            RDI (+4)

第 4 轮迭代全部完成 (退出 rep stosd，RIP 推进到下一条指令):
  RDI = 0x7fffffffceb0  |  RCX = 0  |  EAX = 0xcccccccc  |  DF = 0  (RFLAGS 纹丝未动!)
  内存内容:   | 0xcccccccc | | 0xcccccccc | | 0xcccccccc | | 0xcccccccc | | (相邻数据)
                                                                          ^
                                                                          RDI (指向末尾之后!)
```

---

## 三、`ArrayLocalVariable2.c` 导学与跨编译器/双平台 ABI 实测实验

### 1. 回到 OST2 原课：`ArrayLocalVariable2.c` 相比第 17–18 课只改了哪 4 个字符？

回忆第 17–18 课的 `ArrayLocalVariable.c`，局部数组声明是 `short b[6];`——由于没有显式初始化，栈上原本残留着脏数据，编译器直接往 `b[1]` 写入，根本不管其他 5 个元素。

而本课的 **`ArrayLocalVariable2.c`** 只在数组声明末尾加上了短短 4 个字符 **`= {0}`**：

```c
short main(void) {
    int a;
    short b[6] = {0};   // ★ 相比 ArrayLocalVariable.c 的唯一核心变化：显式零初始化！
    a = 0x100d;
    b[1] = (short)a;
    return b[1];
}
```

C 语言标准规定：只要初始化列表中给出至少一个元素（如 `{0}`），数组中**其余所有未显式列出的元素都必须被自动清零**！于是编译器必须生成代码把 `b[0]` 到 `b[5]` 共 **12 字节**全部抹零：
- 在 OST2 课堂使用的 **Windows MSVC（Visual Studio x64 `/Od`）** 环境中，即使数组只有 12 字节，MSVC 也常常会直接祭出 `lea rdi, [rsp+...]` + `xor eax, eax` + `mov ecx, 0xc` + **`rep stosb`**（甚至在 `/RTC1` Debug 构建里，在函数一开头就用 `mov eax, 0xcccccccc` + `rep stosd` 先把整个局部栈帧刷一遍 `0xCC`！）。
- 在 **Linux GCC 13（`-O0`）** 中，编译器对“小数组”与“大数组”采用了不同策略：12 字节小数组直接用两条 `mov` 展开清零（8 字节 `mov QWORD PTR [rbp-0x10], 0` + 4 字节 `mov DWORD PTR [rbp-0x8], 0`），而当局部数组达到一定尺寸（如 128 字节 `uint64_t buf[16] = {0};`）时，GCC 会果断生成货真价实的 **`rep stos QWORD PTR es:[rdi], rax`**！

### 2. 完整可复现实验程序（`/tmp/repstos_lab.c`）

为了让你在 Linux 本地既能对照 `ArrayLocalVariable2.c` 原题，又能亲眼看到 GCC 真实生成的 `rep stosq`、对比 Windows x64 ABI 的 `push rdi` 保护行为，并亲手在 GDB 里观察 `0xCCCCCCCC` 填充，把下面代码写入 `/tmp/repstos_lab.c`：

```c
#include <stdio.h>
#include <stdint.h>

// 实验 1：与 OST2 Arch1001 ArrayLocalVariable2.c 源码结构一致的局部数组零初始化
short array_local_var2(void) {
    int a;
    short b[6] = {0};       // 12 字节局部数组显式零初始化
    a = 0x100d;
    b[1] = (short)a;
    return b[1];
}

// 实验 2：较大局部数组零初始化（Linux System V AMD64，观察 GCC 真实生成 rep stosq）
int big_array_zero_init(int idx) {
    uint64_t buf[16] = {0}; // 128 字节（16 × 8B）局部数组零初始化
    buf[idx & 15] = 0x100d;
    return (int)buf[idx & 15];
}

// 实验 3：Windows x64 ABI (ms_abi) 对照（观察非易失性寄存器 RDI 必须 push/恢复！）
__attribute__((ms_abi))
int big_array_win64(int idx) {
    uint64_t buf[16] = {0};
    buf[idx & 15] = 0x100d;
    return (int)buf[idx & 15];
}

// 实验 4：模拟 MSVC Debug (/RTC1) 栈帧 0xCC 哨兵填充（直接运行 rep stosd）
void demo_rep_stosd_cc(uint32_t *dst, size_t count) {
    __asm__ __volatile__ (
        "cld\n\t"           // 确保方向标志 DF=0（正向递增）
        "rep stosl\n\t"     // AT&T 写法，对应 Intel 的 rep stosd (机器码 f3 ab)
        : "+D"(dst), "+c"(count)
        : "a"(0xccccccccU)
        : "memory"
    );
}

int main(void) {
    short r1 = array_local_var2();
    int r2 = big_array_zero_init(3);
    int r3 = big_array_win64(3);

    uint32_t slots[4] = {0x11111111, 0x22222222, 0x33333333, 0x44444444};
    demo_rep_stosd_cc(slots, 4);

    printf("array_local_var2()      = 0x%04hx (%hd)\n", (unsigned short)r1, r1);
    printf("big_array_zero_init(3)  = 0x%x (%d)\n", r2, r2);
    printf("big_array_win64(3)      = 0x%x (%d)\n", r3, r3);
    printf("after rep stosd (0xCC)  = %08x %08x %08x %08x\n",
           slots[0], slots[1], slots[2], slots[3]);
    return 0;
}
```

编译运行并查看反汇编：

```bash
gcc -Wall -Wextra -O0 -fno-stack-protector -mno-red-zone -g /tmp/repstos_lab.c -o /tmp/repstos_lab_o0
/tmp/repstos_lab_o0
objdump -d -M intel --disassemble=big_array_zero_init /tmp/repstos_lab_o0
objdump -d -M intel --disassemble=big_array_win64 /tmp/repstos_lab_o0
```

**实测终端输出**：

```text
array_local_var2()      = 0x100d (4109)
big_array_zero_init(3)  = 0x100d (4109)
big_array_win64(3)      = 0x100d (4109)
after rep stosd (0xCC)  = cccccccc cccccccc cccccccc cccccccc
```

### 3. 核心实测反汇编对比：Linux System V AMD64 vs Windows x64 ABI

把 `big_array_zero_init`（Linux System V）和 `big_array_win64`（Windows x64 `ms_abi`）的两份真实反汇编摆在一起，你会看到一个极其震撼的 **ABI 联动细节**——**同样是 `rep stosq`，两个平台对 `RDI` 的态度截然不同！**

**① Linux System V AMD64（`big_array_zero_init` 实测，Intel 语法）**：

```nasm
0000000000001178 <big_array_zero_init>:
    1178:  f3 0f 1e fa            endbr64
    117c:  55                     push   rbp
    117d:  48 89 e5               mov    rbp, rsp
    1180:  48 81 ec 90 00 00 00   sub    rsp, 0x90                     ; 开辟 144B（128B 数组 + 4B 参数槽 + 对齐）
                                                                       ; ★ 注意：无需 push rdi！SysV 下 RDI 是易失寄存器!
    ; === 紧急保存第 1 参数 idx (EDI)！否则接下来的 rep stos 会彻底覆写 RDI ===
    1187:  89 bd 7c ff ff ff      mov    DWORD PTR [rbp-0x84], edi     ; 把第 1 参数 idx 存到栈槽 [rbp-0x84]

    ; === C: uint64_t buf[16] = {0}; （教科书级 REP STOSQ 四步曲！） ===
    118d:  48 8d 55 80            lea    rdx, [rbp-0x80]               ; 计算 buf[0] 首地址 -> RDX
    1191:  b8 00 00 00 00         mov    eax, 0x0                      ; 1) 填充值 RAX = 0（写 EAX 自动清零高 32 位!）
    1196:  b9 10 00 00 00         mov    ecx, 0x10                     ; 2) 重复次数 RCX = 16（16 × 8B = 128B）
    119b:  48 89 d7               mov    rdi, rdx                      ; 3) 目标地址 RDI = &buf[0] ([rbp-0x80])
    119e:  f3 48 ab               rep stos QWORD PTR es:[rdi], rax     ; 4) ★ 硬件循环清零 [rbp-0x80 .. rbp-0x01]!

    ; === C: buf[idx & 15] = 0x100d; ===
    11a1:  8b 85 7c ff ff ff      mov    eax, DWORD PTR [rbp-0x84]     ; 从栈槽取回 idx
    11a7:  83 e0 0f               and    eax, 0xf                      ; idx & 15
    11aa:  48 98                  cdqe                                 ; 32 位 EAX 符号扩展为 64 位 RAX 作为下标
    11ac:  48 c7 44 c5 80 0d 10   mov    QWORD PTR [rbp+rax*8-0x80], 0x100d ; SIB 寻址写入 buf[idx & 15]
    11b3:  00 00
    ...
    11c5:  c9                     leave                                ; 无需恢复 RDI！
    11c6:  c3                     ret
```

*(附 AT&T 对照：上述第 `119e` 行在默认 `objdump -d` 中显示为 `f3 48 ab  rep stos %rax,%es:(%rdi)`，第 `11aa` 行 `cdqe` 显示为 `cltq`。)*

**② Windows x64 ABI（`big_array_win64` 实测，Intel 语法）**：

```nasm
00000000000011c7 <big_array_win64>:
    11c7:  f3 0f 1e fa            endbr64
    11cb:  55                     push   rbp
    11cc:  48 89 e5               mov    rbp, rsp
    11cf:  57                     push   rdi                           ; ★★★ 关键差异！Windows x64 规定 RDI 是非易失寄存器!
                                                                       ;     函数要用 rep stos 改动 RDI，必须先保存旧 RDI!
    11d0:  48 81 ec 88 00 00 00   sub    rsp, 0x88                     ; 0x88 + 8B(push rdi) = 0x90 (保持 16 字节对齐)
    11d7:  89 4d 10               mov    DWORD PTR [rbp+0x10], ecx     ; 第 1 参数在 ECX -> 存入调用方预留的 Shadow Space!

    ; === C: uint64_t buf[16] = {0}; ===
    11da:  48 8d 95 70 ff ff ff   lea    rdx, [rbp-0x90]               ; 注意 buf 整体下移了 8 字节，因为 [rbp-0x8] 存着旧 RDI!
    11e1:  b8 00 00 00 00         mov    eax, 0x0                      ; 填充值 RAX = 0
    11e6:  b9 10 00 00 00         mov    ecx, 0x10                     ; 重复次数 RCX = 16
    11eb:  48 89 d7               mov    rdi, rdx                      ; 目标地址 RDI = &buf[0] ([rbp-0x90])
    11ee:  f3 48 ab               rep stos QWORD PTR es:[rdi], rax     ; ★ 执行完后 RDI 变成 [rbp-0x10]（被破坏）!
    ...
    1215:  48 8b 7d f8            mov    rdi, QWORD PTR [rbp-0x8]      ; ★★★ 函数返回前必须把旧 RDI 完好还原!
    1219:  c9                     leave
    121a:  c3                     ret
```

将两大平台的 `REP STOS` 汇编指纹整理成对照表，以后逆向分析时只需扫一眼序言就能同时识别出“有大数组/结构体零初始化”和“目标操作系统平台”：

| 对比维度 | Linux System V AMD64 ABI | Windows x64 ABI (`ms_abi` / MSVC) |
| :--- | :--- | :--- |
| **`RDI` 的 ABI 角色** | **易失（Caller-Saved）**，且兼任**第 1 整数参数** | **非易失（Callee-Saved）**，不用于传参 |
| **函数序言/尾声特征** | 不需要 `push rdi` / `pop rdi` | 几乎必定出现 **`push rdi`**（或保存到 `[rbp-0x8]`）与尾声恢复 `rdi` |
| **第 1 参数与 `rep stos` 冲突** | 会冲突！若后续要用第 1 参数，必须先把 `RDI` 备份到栈或别的寄存器 | 第 1 参数在 **`RCX`**！恰好与 `rep stos` 的计数器 **`RCX`** 冲突，同样必须先备份到 Shadow Space `[rbp+0x10]` |
| **Debug 模式典型特色** | GCC `-O0` 仅清零显式 `= {0}` 的数组 | MSVC `/RTC1` 会在**几乎每个函数序言**用 `mov eax, 0xcccccccc` + `rep stosd` 把整块栈帧刷成 `0xCC` |

> [!TIP]
> **逆向视角衔接 1：Windows 逆向里满屏的 `0xCCCCCCCC` 与中文乱码“烫烫烫”**
> 在 Windows Visual Studio Debug 构建的 PE 文件里，你会频繁在函数开头看到如下固定四连拍：
> `lea rdi, [rbp-...]` → `mov ecx, N` → `mov eax, 0xcccccccc` → `rep stosd`。
> 为什么偏偏选 `0xCC`？因为 **`0xCC` 是 x86 软断点指令 `INT 3` 的单字节机器码**！如果程序因栈内存损坏错误地跳转到了未初始化的栈区执行，CPU 撞上 `0xCC` 会立刻暂停并交回调试器；同时在 GBK 编码中，两个字节 `0xCC 0xCC` 恰好对应汉字**“烫”**——这就是 Windows C/C++ 新手打印未初始化局部字符数组时满屏输出“烫烫烫烫烫”的底层汇编真相！当你在 IDA 或 x64dbg 中看到这一段序言 `rep stosd`，可以瞬间判定：“这是 MSVC Debug 编译的栈初始化模板，直接跳过它看后面的核心业务逻辑！”

---

> [!TIP]
> **逆向视角衔接 2：用 `REP STOS` 精准反推未知结构体的大小！**
> 当你在分析一个去掉了全部符号（stripped）的二进制程序，面对一个完全未知的结构体或局部数组时，`rep stos` 是你最好的“免费尺寸测量仪”！
> 只要定位到 `rep stos` 前面的三要素：
> - **`RDI` 的赋值来源**（如 `lea rdi, [rbp-0x80]`）→ 精确给出该局部对象在栈上的**起始地址**；
> - **`RCX` 的赋值**（如 `mov ecx, 0x10`）乘以指令宽度（`stosb=1`、`stosw=2`、`stosd=4`、`stosq=8`）→ 精确给出该对象的**总字节长度**（`16 × 8 = 128` 字节）！
> - 顺着这个地址区间 `[rbp-0x80, rbp-0x01]` 去观察后续偏移读写（如 `[rbp-0x78]`、`[rbp-0x60]`），就能快速重建整个 C 结构体或数组定义！

---

## 四、GDB 动态实测：亲眼见证 `si` 单步陷阱与寄存器逐拍变化

现在用 GDB 实际调试 `/tmp/repstos_lab_o0`，观测 `big_array_zero_init` 中的 `rep stosq` 与 `demo_rep_stosd_cc` 中的 `rep stosd`。执行命令如下：

```bash
gdb -batch -q /tmp/repstos_lab_o0 \
  -ex "set disassembly-flavor intel" \
  -ex "tbreak *big_array_zero_init+38" -ex "run" \
  -ex "i r rdi rcx rax eflags" -ex "x/4gx \$rbp-0x80" \
  -ex "si" \
  -ex "i r rdi rcx rax eflags" -ex "x/4gx \$rbp-0x80" \
  -ex "tbreak *big_array_zero_init+41" -ex "continue" \
  -ex "i r rdi rcx rax eflags" -ex "x/4gx \$rbp-0x80"
```

**实测 GDB 输出（极其珍贵的三帧对比！）**：

```text
--- 帧 1：执行 rep stosq 之前（位于 0x55555555519e: rep stos QWORD PTR es:[rdi], rax） ---
rdi            0x7fffffffce10      140737488342544     ; &buf[0]
rcx            0x10                16                  ; 待写入 16 个 QWORD (= 128 字节)
rax            0x0                 0                   ; 填充值 = 0
eflags         0x206               [ PF IF ]           ; 注意：不含 DF，表示 DF = 0（正向递增）
0x7fffffffce10: 0x0000000000000008  0x0000000000c00000 ; 栈上原本残留的未初始化脏数据！
0x7fffffffce20: 0x0000000000000800  0x0000000000c00000

--- 帧 2：按了一次 si 之后（★ RIP 依然停在 0x55555555519e! 仅执行了第 1 轮！） ---
=> 0x55555555519e <big_array_zero_init+38>: rep stos QWORD PTR es:[rdi], rax
rdi            0x7fffffffce18      140737488342552     ; ★ RDI 精确 +8！
rcx            0xf                 15                  ; ★ RCX 从 16 减为 15！
rax            0x0                 0
eflags         0x206               [ PF IF ]           ; ★ eflags 丝毫未变！
0x7fffffffce10: 0x0000000000000000  0x0000000000c00000 ; ★ 仅首元素 buf[0] 被清零，buf[1..3] 仍是脏数据！
0x7fffffffce20: 0x0000000000000800  0x0000000000c00000

--- 帧 3：在下一条指令 +41 下临时断点并 continue 后（16 轮全部结束！） ---
=> 0x5555555551a1 <big_array_zero_init+41>: mov eax, DWORD PTR [rbp-0x84]
rdi            0x7fffffffce90      140737488342672     ; ★ 0x7fffffffce10 + 0x80 = 0x7fffffffce90!
rcx            0x0                 0                   ; ★ RCX 归零！
rax            0x0                 0
eflags         0x206               [ PF IF ]           ; ★ 标志位全程未改！
0x7fffffffce10: 0x0000000000000000  0x0000000000000000 ; ★ 全部 128 字节清零完成！
0x7fffffffce20: 0x0000000000000000  0x0000000000000000
```

在 `demo_rep_stosd_cc(slots, 4)` 中我们同样观测到了完全一致的规律：`rep stos DWORD PTR es:[rdi], eax` 执行前 `rdi = 0x7fffffffcea0`、`rcx = 4`、`eax = 0xcccccccc`，内存为 `0x11111111 0x22222222 0x33333333 0x44444444`；执行完毕后 `rdi = 0x7fffffffceb0`（`+16` 字节）、`rcx = 0`、`eflags` 保持 `[ IF ]` 不变，4 个双字全部刷新为 `0xcccccccc`。

> [!WARNING]
> **常见坑点与调试避坑指南（实战必看！）**
> 1. **调试器单步卡死错觉（`si` 单迭代机制）**：如上面的帧 2 所示，x86 硬件单步陷阱（`RFLAGS.TF = 1`）在遇到 `REP` 前缀指令时，每执行 **1 次迭代** 就会触发一次调试中断，`RIP` 根本不会往下走！如果某段代码正在用 `rep stosb` 清零 4KB（`RCX = 0x1000`）的缓冲区，你狂按 `si` 会按到手抽筋！**正确跨过姿势**：在 GDB 中务必先区分指令的机器码字节长度——针对 **2 字节**的 `rep stosb`（`f3 aa`）/`rep stosd`（`f3 ab`）使用 `until *($rip+2)`，针对 **3 字节**的 `rep stosw`/`rep stosq`（如前文 GDB 实测的 `rep stosq`，`f3 48 ab`）才使用 `until *($rip+3)`；实战中更推荐优先用 `x/2i $rip` 查看下一条指令的精确地址后，再执行 `until *next_addr`（或对下一条地址 `tbreak *next_addr` 再 `c`），避免算错长度断进指令中间！在 x64dbg / Visual Studio / WinDbg 中把光标点到下一条指令按 **Run to Cursor（F4 / Ctrl+F10）**！
> 2. **忘记清零 `DF`（Direction Flag 脏状态安全隐患）**：x86-64 的两大 ABI 都强约定进入/离开函数时 `DF` 必须为 `0`，因此编译器生成的 `rep stos` 前通常**省略 `cld`**。但如果你在分析手写汇编、驱动/内核中断处理程序或恶意 Shellcode，万一前面某处执行了 `std`（`DF = 1`）却忘了 `cld`，`rep stos` 就会**反向往低地址一路狂写**，瞬间踩穿栈顶或触发越界内存破坏！在历史真实漏洞（如早期 Linux 内核与浏览器 JIT 的 `DF` 泄露漏洞）中，未重置的 `DF = 1` 曾导致严重提权与崩溃！

---

## 五、衔接第 53 课：`ArrayLocalVariable2.c` 课前预测清单

按照 OST2 Architecture 1001 “先 Intro 自己预测、再 Explanation 核对答案”的黄金训练法，在点开下一课《第 53 课：`ArrayLocalVariable2.c Explanation`》之前，请盯着下面这段经典的 `ArrayLocalVariable2.c` 源码，在草稿纸上写下你对 **Windows MSVC `/Od`** 与 **Linux GCC `-O0`** 两种反汇编的预测：

```c
short main(void) {
    int a;
    short b[6] = {0};   // 6 个 short = 12 字节 (0x0c)
    a = 0x100d;
    b[1] = (short)a;
    return b[1];
}
```

请重点思考这 4 个问题（下一课将逐一揭晓并深度展开）：
1. 如果编译器选用 **`rep stosb`** 清零 `b[6]`，`RCX`、`AL` 和 `RDI` 分别会被设为多少？如果换成 **`rep stosw`** 或 **`rep stosd`**，`RCX` 又分别是多少？
2. 在 Windows x64 下，仅仅因为加了 `= {0}` 触发 `rep stos`，函数序言里会不会多出一条此前在 `ArrayLocalVariable.c` 里没见过的 `push` 指令？它会如何影响栈帧总大小与对齐？
3. 在我们实测的 Linux GCC 13 `-O0` 下，12 字节数组并没有调用 `rep stos`，而是用了 `mov QWORD PTR [rbp-0x10], 0x0` 与 `mov DWORD PTR [rbp-0x8], 0x0` 两条指令——请算一算 `8 + 4` 字节覆盖了哪些偏移，以及 `b[1]` 最终落在 `[rbp - ?]`！
4. 当 `b[1] = (short)a;` 执行完并 `return b[1];` 时，其余 5 个元素 `b[0]`、`b[2]`、`b[3]`、`b[4]`、`b[5]` 在栈上的十六进制字节分别是什么？

---

## 课后动手小练习

### 练习 1：`REP STOS` 内存范围与终态精确计算

假设当前 `RFLAGS.DF = 0`，执行下面 4 条指令（Intel 语法）：

```nasm
lea    rdi, [rbp-0x48]
mov    eax, 0xdeadbeef
mov    ecx, 0x06
rep stos DWORD PTR es:[rdi], eax
```

假设 `RBP = 0x7fffffffd100`，请回答：
1. 这段指令一共向栈上写入了多少字节？被写入的**起始地址**与**最后一个被写入字节的地址**分别是多少？
2. 执行完毕后，`RDI`、`RCX`、`RAX` 三个 64 位寄存器的值分别是多少？
3. 如果将第 4 条指令改为 `rep stos QWORD PTR es:[rdi], rax`（前三条不变），总共会写入多少字节？写入的每个 8 字节单元内容是什么（提示：留意 `mov eax, 0xdeadbeef` 对 `RAX` 高 32 位的影响）？

<details><summary>点击查看参考答案与解析</summary>

1. **写入范围计算（`rep stosd`）**：
   - 每次写入 `DWORD` = `4` 字节，循环 `RCX = 6` 次，总计写入 **`6 × 4 = 24` 字节（`0x18`）**。
   - 起始地址：`RDI_0 = 0x7fffffffd100 - 0x48 = 0x7fffffffd0b8`。
   - 最后一个被写入的字节地址：`0x7fffffffd0b8 + 0x18 - 1 = 0x7fffffffd0cf`（即区间 `[rbp-0x48, rbp-0x31]`）。
2. **执行完毕后的 64 位寄存器终态**：
   - **`RDI = 0x7fffffffd0d0`**（`0x7fffffffd0b8 + 0x18`，即 `[rbp-0x30]`，指向已填充区间的下一个字节）。
   - **`RCX = 0x0000000000000000`**（循环减到 0 结束）。
   - **`RAX = 0x00000000deadbeef`**（`mov eax, 0xdeadbeef` 写入 32 位 `EAX` 时自动清零了 `RAX` 高 32 位，且 `rep stosd` 不修改 `RAX`）。
3. **若改为 `rep stosq`（`QWORD PTR`）**：
   - 每次写入 `8` 字节，循环 `6` 次，总共写入 **`6 × 8 = 48` 字节（`0x30`）**，从 `0x7fffffffd0b8` 一直写到 `0x7fffffffd0e7`！
   - 由于 `mov eax, 0xdeadbeef` 已经把 `RAX` 高 32 位清零，每个 8 字节写入的内容都是 **`0x00000000deadbeef`**（小端序字节为 `ef be ad de 00 00 00 00`，绝不会是 `0xdeadbeefdeadbeef`！）。

</details>

---

### 练习 2：逆向识图——从 `rep stos` 反推结构体大小与平台 ABI

你在分析一个无符号（stripped）64 位可执行文件时，在某函数开头看到了如下反汇编片段（Intel 语法）：

```nasm
sub_140001200:
    push   rbp
    mov    rbp, rsp
    push   rdi
    sub    rsp, 0x68
    mov    QWORD PTR [rbp+0x10], rcx
    lea    rdi, [rbp-0x58]
    xor    eax, eax
    mov    ecx, 0x14
    rep stos DWORD PTR es:[rdi], eax
```

请推断：
1. 这个二进制最可能属于 **Windows x64** 还是 **Linux x86-64**？至少给出 **2 条** 铁证。
2. 被清零的局部数组或结构体位于哪一段栈偏移区间？它的总大小是多少字节？
3. 为什么编译器选择 `xor eax, eax`（2 字节）而不是 `mov eax, 0`（5 字节）？它同时会改变哪些标志位？

<details><summary>点击查看参考答案与解析</summary>

1. **所属平台判断：Windows x64（PE 二进制）**，三条铁证：
   - **证据 A**：函数序言显式执行了 `push rdi`，说明 `RDI` 是非易失（callee-saved）寄存器，这正是 Windows x64 ABI 的规则（Linux System V 中 `RDI` 易失，不会仅因 `rep stos` 而保存它）。
   - **证据 B**：`mov QWORD PTR [rbp+0x10], rcx` 把第 1 参数从 **`RCX`** 转存到了调用方预留的 **Shadow Space**（`[rbp+0x10]`，位于保存的 `RBP` 和返回地址正上方）。
   - **证据 C**：符号地址前缀 `0x140001200` 也是 Windows 64 位 PE 可执行文件的默认基址（ImageBase `0x140000000`）。
2. **局部对象栈区间与大小**：
   - 起始偏移：`[rbp-0x58]`。
   - 指令是 `rep stos DWORD PTR`（步长 `4` 字节），次数 `ecx = 0x14`（十进制 `20`），因此总大小 = **`20 × 4 = 80` 字节（`0x50`）**。
   - 覆盖的栈地址区间为 **`[rbp-0x58]` 至 `[rbp-0x09]`**（恰好紧挨着 `[rbp-0x08]` 处由 `push rdi` 保存的旧 `RDI`！）。
3. **为何用 `xor eax, eax` 及其对标志位的影响**：
   - 机器码仅 2 字节（`31 c0`），比 `mov eax, 0`（`b8 00 00 00 00`）节省 3 字节代码体积，并且现代 CPU 将 `xor eax, eax` 识别为零延迟的依赖打破惯用法（Dependency Breaking Idiom），同时清零 64 位 `RAX`。
   - `xor eax, eax` 会置 `ZF = 1`、`PF = 1`、`SF = 0`、`CF = 0`、`OF = 0`（不改变 `DF`），而接下来的 `rep stosd` 不依赖也不改写这些算术标志位。

</details>

---

### 练习 3：动手实测 `DF = 1`（`STD`）反向 `REP STOS` 的危险行为

请在 `/tmp/test_std.c` 中编写一小段 C + 内联汇编程序：声明一个 `uint32_t arr[5] = {1, 2, 3, 4, 5};`，将 `RDI` 指向末尾元素 `&arr[4]`，设置 `ECX = 3`、`EAX = 0x99`，先执行 **`std`**（置 `DF = 1`），再执行 `rep stosl`，**紧接着立刻执行 `cld` 恢复 `DF = 0`**！运行并打印 `arr[0..4]`，验证反向填充覆盖了哪三个元素，并思考如果不写那句 `cld` 可能导致后续 `printf` 出现什么后果。（测试完成后删除 `/tmp/test_std*`。）

<details><summary>点击查看参考答案与解析</summary>

1. **实验代码与运行命令**：

```bash
cat << 'EOF' > /tmp/test_std.c
#include <stdio.h>
#include <stdint.h>

int main(void) {
    uint32_t arr[5] = {1, 2, 3, 4, 5};
    uint32_t *p = &arr[4];
    size_t cnt = 3;

    __asm__ __volatile__ (
        "std\n\t"           // ★ 置 DF = 1（改为向低地址递减！）
        "rep stosl\n\t"     // 反向写入 3 个 4 字节元素
        "cld\n\t"           // ★ 必须立刻清零 DF = 0！否则违反 ABI 契约！
        : "+D"(p), "+c"(cnt)
        : "a"(0x99U)
        : "memory"
    );

    printf("arr = [%u, %u, %u, %u, %u]\n", arr[0], arr[1], arr[2], arr[3], arr[4]);
    printf("final p points to arr[%ld]\n", (long)(p - arr));
    return 0;
}
EOF
gcc -O0 /tmp/test_std.c -o /tmp/test_std && /tmp/test_std
rm -f /tmp/test_std.c /tmp/test_std
```

2. **运行输出与原理解析**：
   - 输出：`arr = [1, 2, 153, 153, 153]`（`0x99 = 153`），`final p points to arr[1]`。
   - 因为 `DF = 1`，第 1 轮写 `arr[4]` 后 `RDI -= 4` 指到 `arr[3]`，第 2 轮写 `arr[3]` 指到 `arr[2]`，第 3 轮写 `arr[2]` 指到 `arr[1]`，因此被覆盖的是 `arr[4]`、`arr[3]`、`arr[2]`。
   - **如果不执行 `cld` 恢复 `DF = 0`**：随后调用 `printf`（以及 glibc 内部大量默认假设 `DF == 0` 的 `memcpy`/`memset`/字符串扫描函数）时，任何内部串操作指令都会变成**反向越界读写**，极易直接引发段错误（`SIGSEGV`）或静默内存破坏！

</details>

<!-- NEXT_STEP_NAV_START -->
---

> ⬅️ 上一课：[MulDivExample1.c 逐行反汇编详解与乘除优化揭秘](./51-multiplication-and-division-muldivexample1-c-explanation-a.md) ｜ 📖 [本课目录](./README.md) ｜ ➡️ 下一课：[ArrayLocalVariable2.c 逐行反汇编详解](./53-cool-instructions-rep-stos-arraylocalvariable2-c-explanati.md)
