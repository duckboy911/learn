# 局部变量谜团破解（三）：多类型栈槽对齐、宽位寄存器与双 ABI 栈帧实测（Local Variables: Mystery Listery 3 Solved Part 3）

> 📍 **当前位置**：[首页](../../README.md) › [🧭 通关向导](../../LEARNING-PATH.md) › [阶段 2](../README.md) › [2.1 x86-64 汇编主课（OST2 Arch1001）](./README.md) › 第 15 / 69 课

> | 项目 | 内容 |
> | :--- | :--- |
> | **所属阶段** | [阶段 2：汇编入门（x86-64 主线 & ARM 选修）](../README.md) |
> | **所属课程** | [2.1 x86-64 汇编主课 — OST2 Architecture 1001](./README.md)（第 15 / 69 课） |
> | **原视频 / 课程直达** | [Local Variables: Mystery Listery 3 Solved Part 3 - Architecture 1001: x86-64 Assembly](https://www.youtube.com/watch?v=qQveKauUblM&list=PLUFkSN0XLZ-m9B0DhHjkXd8foIMuZO1Gd&index=15) ｜ [OST2 官网课程主页](https://ost2.fyi/Arch1001) |
> | **时长 / 章节范围** | `1:21`（`Local Variables` 模块 · Mystery Listery 3 解谜系列第 3 / 4 集） |
> | **前置知识** | 阶段 1 C 语言基本数据类型与内存地址；本课程第 03–14 课（x86-64 通用寄存器、栈操作 `PUSH`/`POP`、`SingleLocalVariable.c` 与 Mystery Listery 3 Part 1–2） |
> | **资料溯源与严谨度** | 基于本集原视频元数据与对应核心逆向技术原理编写，原样本逐帧细节与偏移请对照原视频；文中所有等价教学示例的反汇编与 GDB 调试输出均通过本地 `gcc 13.3.0`（System V AMD64 与 `-mabi=ms`）实测验证 |

## 本节学习目标

学完这一课，你将能够：

1. 在理解单变量栈分配（Mystery Listery 3 Part 1–2）的基础上，准确推导**多类型局部变量**（`char` / `short` / `int` / `long long`）在栈上的**自然对齐（Natural Alignment）**规则与**填充空洞（Padding）**产生原因。
2. 读懂同一段 C 代码在 **帧指针寻址（`[rbp - offset]`）** 与 **省略帧指针直接用栈顶寻址（FPO：`[rsp + offset]`）** 两种模式下的汇编映射关系。
3. 精确掌握 x86-64 **64/32/16/8 位寄存器别名**（如 `RAX/EAX/AX/AL`）的写入副作用（写 32 位自动清零高 32 位，写 16/8 位保留高位），以及常用栈帧与算术指令对标志位（`ZF/SF/CF/OF`）的影响。
4. 能够对照同一函数的反汇编，一眼区分 **Windows x64（`RCX/RDX/R8/R9` + 32 字节 Shadow Space）** 与 **System V AMD64 Linux（`RDI/RSI/RDX/RCX/R8/R9` + 128 字节 Red Zone）** 两种调用约定在栈帧大小与参数落盘位置上的核心差异。

## 核心英文术语对照表

| 英文术语 | 中文含义 | 本课核心理解 |
| :--- | :--- | :--- |
| **Natural Alignment** | 自然对齐 | 宽度为 $N$ 字节的数据（2/4/8 字节）优先存放在能被 $N$ 整除的内存地址上，提升 CPU 访存效率 |
| **Stack Padding** | 栈填充字节 | 编译器为满足变量自然对齐或 16 字节栈帧边界而在变量之间/帧尾插入的未使用空白字节 |
| **Frame Pointer Omission (FPO)** | 帧指针省略 | 不建立 `push rbp; mov rbp, rsp`，直接用 `[rsp + offset]` 定位局部变量的编译方式，释放 `RBP` 作通用寄存器 |
| **Red Zone** | 红区（安全缓冲区） | System V AMD64（Linux/macOS）特有的 `RSP` 下方 128 字节保留区，叶函数可直接写入而无需执行 `sub rsp` |
| **Shadow Space (Home Space)** | 影子空间 / 归属空间 | Windows x64 ABI 强制调用者在栈上预留的 32 字节（`0x20`）空间，供被调用者保存前 4 个寄存器参数 |
| **Leaf Function** | 叶函数 | 内部不再调用任何其他函数的子程序，往往可以省略对齐调整、Shadow Space 甚至整条 `sub rsp` 指令 |
| **Non-Leaf Function** | 非叶函数 | 内部包含 `CALL` 指令的函数，必须在每次 `CALL` 之前严格保证 `RSP % 16 == 0` |
| **Sign Extension (`MOVSX`/`MOVSXD`)** | 符号扩展传送 | 将较窄的有符号数（8/16/32 位）按最高符号位填充扩展到 64 位寄存器，保持正负数值不变 |
| **Zero-Extension (32-bit Write)** | 32 位写零扩展 | x86-64 硬件铁律：任何写入 32 位寄存器（如 `EAX`）的指令都会自动把对应 64 位寄存器（`RAX`）的高 32 位清零 |
| **Little-Endian** | 小端序 | x86-64 内存字节序：多字节整数的低有效字节（LSB）存放在低内存地址，高有效字节（MSB）存放在高地址 |
| **Intel vs AT&T Syntax** | Intel 与 AT&T 语法 | Intel 语法写作 `dest, src` 且无前缀（OST2/IDA/x64dbg 默认）；AT&T 语法写作 `src, dest` 且带 `%`/`$` 前缀 |

## 一、承上启下：为什么“局部变量的真实占地”总是大于代码里声明的字节数？

在前面第 11–14 课中，我们从 `SingleLocalVariable.c` 出发，已经掀开了 **Mystery Listery 3** 的前半层面纱：即使 C 函数里只声明了一个 4 字节的 `int`，MSVC 编译出来的汇编依然可能出现 `sub rsp, 18h`（24 字节）甚至 `sub rsp, 28h`（40 字节）。其底层驱动力来自三条铁律：

1. **硬件与 ABI 16 字节栈对齐**：在执行 `CALL` 指令的瞬间，`RSP` 必须是 16 的倍数（十六进制末位为 `0`），以确保被调用函数内部可能使用的 SSE/XMM 128 位对齐访存指令（如 `movaps`）不会触发通用保护异常（`#GP`）。
2. **`CALL` 自动压栈 8 字节返回地址**：每次 `CALL` 执行时，CPU 自动把下一条指令地址（`RIP`）压入栈中，导致刚进入被调用函数时 `RSP % 16 == 8`（末位为 `8`）。
3. **跨平台 ABI 额外开销**：Windows x64 要求非叶函数预留 32 字节（`0x20`）Shadow Space；Linux System V AMD64 则允许叶函数借用 `RSP` 下方 128 字节 Red Zone。

到了 **Mystery Listery 3 Part 3**，我们需要把视角从“单个 `int` 变量”推进到真实逆向工程里每天都会遇到的场景：**当一个函数同时声明多种不同宽度的局部变量，且处于不同寻址模式（`RBP` vs `RSP`）或不同操作系统 ABI（Linux vs Windows）时，编译器究竟是如何一步步算出栈帧总大小和每个变量精确偏移的？**

下面这张流程图总结了编译器为局部变量排布栈帧时的完整决策链：

```mermaid
flowchart TD
    A["进入函数源码分析"] --> B["收集全部局部变量与溢出参数"]
    B --> C["按自然对齐规则分配槽位并插入 Padding"]
    C --> D{"是否省略帧指针 FPO"}
    D -- "保留 RBP" --> E["执行 push rbp 使 RSP 回到 16 字节对齐"]
    D -- "省略 RBP" --> F["当前 RSP 仍偏离 8 字节"]
    E --> G{"目标平台与函数类型"}
    F --> G
    G -- "Linux SysV 叶函数" --> H["可直接借用 128 字节 Red Zone 无需 sub rsp"]
    G -- "Linux SysV 非叶函数" --> I["向下补齐使 CALL 前 RSP 满足 16 字节对齐"]
    G -- "Windows x64 非叶函数" --> J["叠加 0x20 字节 Shadow Space 并补齐 16 字节对齐"]
```

## 二、C → 汇编精读：多类型局部变量的自然对齐、小端序与填充空洞

为了把多类型局部变量在栈上的每一个字节看得清清楚楚，我们编写一段等价可复现的 C 实验代码，在 Linux x86-64 上使用 `gcc` 编译并反汇编验证。

### 2.1 实验源码（完整可复现）

将以下两份源码分别保存为 `l15_main.c` 和 `ext_helper.c`（把 `ext_helper` 放在独立编译单元中，可以防止编译器跨函数偷窥其内部细节，从而忠实触发标准 ABI 栈对齐）：

```c
// 文件 1: ext_helper.c
// 独立编译单元中的辅助函数，用于触发标准非叶函数调用约定
int ext_helper(int x, int y) {
    int sum = x + y;
    return sum;
}
```

```c
// 文件 2: l15_main.c
#include <stdio.h>

extern int ext_helper(int x, int y);

// 禁止内联，确保生成独立栈帧以便反汇编观察
__attribute__((noinline))
long long multi_types(void) {
    char c = 0x41;                      // 1 字节（ASCII 字符 'A'）
    short s = 0x1234;                   // 2 字节（自然对齐到 2 字节边界）
    int i = 0x11223344;                 // 4 字节（自然对齐到 4 字节边界）
    long long q = 0x1020304050607080LL; // 8 字节（自然对齐到 8 字节边界）
    return q + i + s + c;               // 触发不同宽度的符号扩展与 64 位加法
}

__attribute__((noinline))
int caller_ext(int p1, int p2) {
    int local_a = 0x10;                 // 局部变量 a（4 字节）
    int local_b = 0x20;                 // 局部变量 b（4 字节）
    int res = ext_helper(p1 + local_a, p2 + local_b); // 非叶函数调用
    return res;
}

int main(void) {
    long long r1 = multi_types();
    int r2 = caller_ext(1, 2);
    printf("r1 = 0x%llx, r2 = 0x%x\n", r1, r2);
    return 0;
}
```

在终端使用关闭优化（`-O0`）、关闭栈保护（`-fno-stack-protector`）和关闭 CET 垫片（`-fcf-protection=none`，减少无关 `endbr64` 干扰）的参数编译并运行：

```bash
gcc -O0 -g -fno-stack-protector -fcf-protection=none l15_main.c ext_helper.c -o l15_full
./l15_full
# 实测运行输出：
# r1 = 0x102030406182b639, r2 = 0x33

# 使用 Intel 语法查看 multi_types 的反汇编
objdump -d -M intel l15_full | awk '/<multi_types>:/,/^$/'
```

### 2.2 `multi_types` 反汇编逐行注释（Intel 语法）

下面是实测生成的 `multi_types` 反汇编（保留机器码与地址偏移，附逐行中文注释）：

```nasm
0000000000001153 <multi_types>:
    1153: 55                            push   rbp                        ; 保存调用者帧指针，RSP -= 8（此时 RSP % 16 == 0）
    1154: 48 89 e5                      mov    rbp, rsp                   ; 建立当前函数帧基准 RBP = RSP（注意：未执行 sub rsp！）
    1157: c6 45 ff 41                   mov    BYTE PTR [rbp-0x1], 0x41   ; 写入 1 字节局部变量 c = 0x41（占用 RBP-0x1）
    115b: 66 c7 45 fc 34 12             mov    WORD PTR [rbp-0x4], 0x1234 ; 写入 2 字节局部变量 s = 0x1234（占用 RBP-0x4..-0x3，跳过 RBP-0x2！）
    1161: c7 45 f8 44 33 22 11          mov    DWORD PTR [rbp-0x8], 0x11223344 ; 写入 4 字节局部变量 i（占用 RBP-0x8..-0x5）
    1168: 48 b8 80 70 60 50 40 30 20 10 movabs rax, 0x1020304050607080    ; x86-64 无法直接把 64 位立即数 mov 进内存，须先加载到 RAX
    1172: 48 89 45 f0                   mov    QWORD PTR [rbp-0x10], rax  ; 写入 8 字节局部变量 q（占用 RBP-0x10..-0x9）
    1176: 8b 45 f8                      mov    eax, DWORD PTR [rbp-0x8]   ; 读取 32 位 int i 到 EAX（自动清零 RAX 高 32 位）
    1179: 48 63 d0                      movsxd rdx, eax                   ; 将 32 位有符号 EAX 符号扩展为 64 位存入 RDX
    117c: 48 8b 45 f0                   mov    rax, QWORD PTR [rbp-0x10]  ; 读取 64 位 long long q 到 RAX
    1180: 48 01 c2                      add    rdx, rax                   ; RDX = (long long)i + q（更新 ZF/SF/CF/OF）
    1183: 48 0f bf 45 fc                movsx  rax, WORD PTR [rbp-0x4]    ; 读取 16 位有符号 short s 并符号扩展为 64 位存入 RAX
    1188: 48 01 c2                      add    rdx, rax                   ; RDX += (long long)s
    118b: 48 0f be 45 ff                movsx  rax, BYTE PTR [rbp-0x1]    ; 读取 8 位有符号 char c 并符号扩展为 64 位存入 RAX
    1190: 48 01 d0                      add    rax, rdx                   ; RAX = RDX + (long long)c，结果存入返回值寄存器 RAX
    1193: 5d                            pop    rbp                        ; 恢复调用者 RBP，RSP += 8（无需 add rsp，因为之前没减）
    1194: c3                            ret                               ; 弹出返回地址到 RIP，返回 main
```

请重点观察这段反汇编中**两个极易被初学者忽略的细节**：

1. **根本没有 `sub rsp`！** 因为 `multi_types` 是 Linux System V AMD64 下的**叶函数**，所有局部变量总计占用 16 字节（远小于 128 字节的 **Red Zone**），GCC 直接合法地往 `[rbp-0x1]` 到 `[rbp-0x10]`（也就是 `RSP` 之下！）写数据，省去了开头 `sub rsp` 和结尾 `add rsp` 两条指令。
2. **`[rbp-0x2]` 凭空消失了！** `c` 占了 `[rbp-0x1]`（1 字节），按理说下一个变量 `s`（2 字节）可以紧挨着放在 `[rbp-0x3..-0x2]`，但为什么编译器偏偏把 `s` 放到了 `[rbp-0x4..-0x3]`？
   因为 `RBP` 是 16 字节对齐的（末位 `0`），`RBP - 0x3` 是奇数地址，不符合 `short`（2 字节）的**自然对齐要求**！于是编译器宁可空出 `[rbp-0x2]` 这 1 个字节作为 **Stack Padding（填充字节）**，也要让 `s` 落在偶数地址 `RBP - 0x4` 上。同理，`i` 落在 4 字节对齐的 `RBP - 0x8`，`q` 落在 8 字节对齐的 `RBP - 0x10`。原本 `1 + 2 + 4 + 8 = 15` 字节的数据，最终对齐成整整 **16 字节（`0x10`）**！

### 2.3 栈内存逐字节 ASCII 图解与 GDB 实测核验

当指令 `1172: mov QWORD PTR [rbp-0x10], rax` 执行完毕后，高地址在上、低地址在下的栈帧精确字节排布如下（假设本轮 GDB 实测 `RBP = 0x7fffffffd540`）：

```text
高地址 (High Address)
+-------------------------------------------------------------------------+
| 地址偏移     | 实际地址(示例) | 低 -> 高 字节内容 (Little-Endian)        | 归属与说明
+--------------+----------------+------------------------------------------+---------------------------
| [rbp + 0x08] | 0x7fffffffd548 | <8 bytes Return Address>                 | CALL 压入的返回地址
+--------------+----------------+------------------------------------------+---------------------------
| [rbp + 0x00] | 0x7fffffffd540 | <8 bytes Saved RBP>                      | push rbp 保存的旧帧指针 (RBP/RSP 均指此处)
+==============+================+==========================================+===========================
| [rbp - 0x01] | 0x7fffffffd53f | 41                                       | char c = 0x41 (1B)
| [rbp - 0x02] | 0x7fffffffd53e | 00  <-- [Alignment Padding 空洞!]        | 为保证 short 2 字节对齐插入的 1B 填充
| [rbp - 0x04] | 0x7fffffffd53c | 34  12                                   | short s = 0x1234 (2B, 小端存储)
| [rbp - 0x08] | 0x7fffffffd538 | 44  33  22  11                           | int i = 0x11223344 (4B, 小端存储)
| [rbp - 0x10] | 0x7fffffffd530 | 80  70  60  50  40  30  20  10           | long long q = 0x1020304050607080 (8B)
+--------------+----------------+------------------------------------------+---------------------------
低地址 (Low Address, 位于 RSP 下方 128B Red Zone 内)
```

我们在 GDB 中对 `multi_types+35`（即 `q` 刚写入栈之后）打断点并直接转储这 16 字节内存，实测输出与上面的手绘内存图**一字节不差**：

```text
(gdb) set disassembly-flavor intel
(gdb) b *multi_types+35
(gdb) run
Breakpoint 1, multi_types () at l15_main.c:16
16          return q + i + s + c;

(gdb) x/16bx $rbp-0x10
0x7fffffffd530: 0x80  0x70  0x60  0x50  0x40  0x30  0x20  0x10
0x7fffffffd538: 0x44  0x33  0x22  0x11  0x34  0x12  0x00  0x41

(gdb) x/2gx $rbp-0x10
0x7fffffffd530: 0x1020304050607080      0x4100123411223344
```

仔细看最后一行按 8 字节合并打印的 `0x4100123411223344`：从高字节到低字节拆开恰好是 `41`（`c`）| `00`（对齐空洞）| `1234`（`s`）| `11223344`（`i`）！

> [!TIP]
> **逆向视角衔接（Ghidra / IDA 反编译器如何“猜”出变量类型？）**
> 当你把没有调试符号（stripped）的二进制拖进 Ghidra 或 IDA 时，反编译器并不知道源码里的变量名。它判断栈上变量类型与边界的核心线索正是刚才看到的**指针宽度修饰符与对齐偏移**：
> - 看到 `mov BYTE PTR [rbp-0x1], ...` 且后面配合 `movsx rax, BYTE PTR [rbp-0x1]` → 推断为有符号 `char`（若用 `movzx` 则偏向 `unsigned char`）；
> - 看到 `WORD PTR [rbp-0x4]` 与 `DWORD PTR [rbp-0x8]` 之间紧密相邻，而 `[rbp-0x2]` 从未被任何指令引用 → 自动识别 `[rbp-0x2]` 是编译器对齐空洞，而不是一个独立的变量！

## 三、寄存器宽位别名、标志位变化与 Intel/AT&T 语法速查

阅读局部变量反汇编时，CPU 寄存器在不同位宽下的行为差异是最容易埋雷的地方。以 `RAX` 为例，它的 64 / 32 / 16 / 8 位别名共享同一块物理寄存器的低位切片：

```text
位宽索引: 63                          32 31            16 15     8 7      0
         +------------------------------+----------------+--------+--------+
RAX (64) |        高 32 位 (Bits 63..32) |    Bits 31..16 |   AH   |   AL   |
         +------------------------------+----------------+--------+--------+
                                        |<----------- EAX (32) ----------->|
                                                         |<--- AX (16) --->|
                                                         |<-AH(8)->|<-AL(8)->|
```

### 3.1 x86-64 宽位写入核心铁律（必须背熟）

假设执行指令前 `RAX = 0x1122334455667788`，分别执行以下 4 条写入指令后的结果截然不同：

| 指令（Intel 语法） | 操作位宽 | 执行后 `RAX` 的精确值 | 底层硬件规则 |
| :--- | :---: | :--- | :--- |
| `mov rax, 0x99` | 64 位 | `0x0000000000000099` | 完整覆写全部 64 位 |
| `mov eax, 0x99` | **32 位** | **`0x0000000000000099`** | **写 32 位寄存器自动把高 32 位全部清零（Zero-Extension）** |
| `mov ax, 0x99` | **16 位** | **`0x1122334455660099`** | **仅改写低 16 位，高 48 位原封不动保留！** |
| `mov al, 0x99` | **8 位** | **`0x1122334455667799`** | **仅改写低 8 位，高 56 位原封不动保留！** |

这就是为什么你在刚才 `multi_types` 的 `1176` 行看到 `mov eax, DWORD PTR [rbp-0x8]` 后，紧接着用 `movsxd rdx, eax` 做有符号 64 位扩展——如果 `i` 是负数（比如 `-1 = 0xffffffff`），`mov eax, ...` 只会把 `RAX` 变成无符号的 `0x00000000ffffffff`（4294967295），**必须**借助 `movsxd` 把符号位 `1` 扩散到高 32 位，才能得到真正的 64 位 `-1`（`0xffffffffffffffff`）。

### 3.2 本课高频指令对寄存器、栈帧与标志位（`EFLAGS`）的影响

| 指令 | 对 `RSP` / `RBP` 的影响 | 对通用寄存器的影响 | 对标志位（`ZF/SF/CF/OF`）的影响 |
| :--- | :--- | :--- | :--- |
| `push rbp` | `RSP -= 8`，再写入旧 `RBP` | 无 | **不修改任何标志位** |
| `mov rbp, rsp` | `RBP = RSP` | 无 | **不修改任何标志位** |
| `sub rsp, 0x20` | `RSP -= 0x20` | 无 | **修改 `ZF/SF/CF/OF/PF/AF`**（正常栈空间减法结果非零且无借位/溢出，通常 `ZF=0, SF=0, CF=0, OF=0`） |
| `movsxd rdx, eax` | 无 | `RDX = SignExtend64(EAX)` | **不修改任何标志位** |
| `movsx rax, WORD PTR [rbp-0x4]` | 无 | `RAX = SignExtend64(mem16)` | **不修改任何标志位** |
| `add rdx, rax` | 无 | `RDX = RDX + RAX` | **修改 `ZF/SF/CF/OF/PF/AF`**（`ZF=1` 表示和为 0，`SF` 取结果最高位，`CF` 无符号进位，`OF` 有符号溢出） |
| `leave` | 等价于 `mov rsp, rbp` 后 `pop rbp` | 无 | **不修改任何标志位** |
| `ret` | 弹出栈顶 8 字节到 `RIP`，`RSP += 8` | 仅修改 `RIP` | **不修改任何标志位** |

### 3.3 Intel 语法与 AT&T 语法快速对照

OST2 Architecture 1001、Visual Studio、IDA Pro、x64dbg 均使用 **Intel 语法**，而 Linux 下直接运行 `objdump -d`（不加 `-M intel`）或旧版 GDB 默认输出的是 **AT&T 语法**，二者对应关系如下：

| 对比维度 | Intel 语法（本教程标准） | AT&T 语法（GNU 默认） |
| :--- | :--- | :--- |
| **操作数顺序** | `dest, src`（目的在前，源在后） | `src, dest`（源在前，目的在后） |
| **寄存器与立即数前缀** | 无前缀：`mov eax, 0x10` | 寄存器加 `%`，立即数加 `$`：`movl $0x10, %eax` |
| **内存寻址写法** | `DWORD PTR [rbp-0x8]` | `-0x8(%rbp)`（宽度通过指令后缀 `b/w/l/q` 体现） |
| **有符号扩展指令** | `movsx rax, WORD PTR [rbp-0x4]` | `movswq -0x4(%rbp), %rax` |

> [!WARNING]
> **常见坑点与避坑指南**
> 1. **千万别把 `sub rsp, N` 中的 `N` 当成“局部变量总大小”！** 实际 `N` 往往混杂了 16 字节对齐填充、寄存器参数溢出槽、Windows 32 字节 Shadow Space 甚至 Stack Canary。逆向分析栈溢出时，必须逐个核对变量相对于 `RBP` 或返回地址的精确偏移，绝不能靠 `N` 拍脑袋估算。
> 2. **警惕 8/16 位寄存器写入造成的“脏高位”误判**：如果在动态调试中只盯着 `AL` 或 `AX` 变化，很容易忽略 `RAX` 高 48/56 位残留的旧数值；而在 `mov eax, ...` 后，则要记住整个 `RAX` 高 32 位已被硬件强制清零。

## 四、双 ABI 硬核对照：System V AMD64（Linux）vs Windows x64（MSVC）

Mystery Listery 3 在 OST2 课程中围绕 **Visual Studio（Windows x64 ABI）** 展开，而现实逆向工程同时涵盖 Windows PE 与 Linux ELF。最能彻底打通“为什么 Windows 函数动辄 `sub rsp, 38h` 而 Linux 只有 `sub rsp, 20h` 或 `18h`”的方法，就是把**同一份 C 函数 `caller_ext(int p1, int p2)`** 用两套 ABI 实际编译出来逐行对比！

### 4.1 两大 64 位调用约定核心差异速查

| 对比维度 | Windows x64 ABI（MSVC / MinGW / `gcc -mabi=ms`） | System V AMD64 ABI（Linux / macOS / BSD） |
| :--- | :--- | :--- |
| **前几个整数/指针参数寄存器** | 4 个：**`RCX`, `RDX`, `R8`, `R9`** | 6 个：**`RDI`, `RSI`, `RDX`, `RCX`, `R8`, `R9`** |
| **返回值寄存器** | `RAX`（整数/指针） | `RAX`（以及大返回值辅助 `RDX`） |
| **Shadow Space（影子空间）** | **强制要求**：调用者必须预留 **32 字节（`0x20`）** | **无**（0 字节） |
| **Red Zone（红区）** | **禁止使用**（0 字节，异步中断可能破坏 `RSP` 下方） | **支持 128 字节**（叶函数可直接写入 `[rsp - 0x80 .. rsp - 0x1]`） |
| **调用前栈对齐** | `CALL` 执行前 `RSP % 16 == 0` | `CALL` 执行前 `RSP % 16 == 0` |
| **常见栈帧寻址风格** | MSVC 默认偏好 FPO（`[rsp + offset]`），仅复杂函数建 `RBP` | GCC `-O0` 默认建 `RBP`（`[rbp - offset]`），`-O2` 默认 FPO |

### 4.2 同一函数 `caller_ext` 的三种实测反汇编对照

我们在本地对前面写的 `caller_ext(int p1, int p2)` 分别使用 3 组编译参数编译，并用 `objdump -d -M intel` 查看真实机器码：

```bash
# 版本 A：Linux System V AMD64 默认（保留 RBP 帧指针）
gcc -O0 -fno-stack-protector -fcf-protection=none -c l15_main.c -o sysv_rbp.o

# 版本 B：Linux System V AMD64 省略帧指针（FPO）
gcc -O0 -fno-stack-protector -fcf-protection=none -fomit-frame-pointer -c l15_main.c -o sysv_fpo.o

# 版本 C：Windows x64 ABI（-mabi=ms）+ 省略帧指针（贴近 MSVC 风格）
gcc -O0 -mabi=ms -fno-stack-protector -fcf-protection=none -fomit-frame-pointer -c l15_main.c -o win64_ms.o
```

#### 版本 A：Linux System V AMD64（保留 `RBP` 帧指针，`sub rsp, 0x20`）

```nasm
0000000000000000 <caller_ext>:
   0: 55                      push   rbp                      ; RSP % 16 由 8 变为 0（16 字节对齐！）
   1: 48 89 e5                mov    rbp, rsp                 ; 锚定帧基准 RBP
   4: 48 83 ec 20             sub    rsp, 0x20                ; 分配 32 字节（5 个 int 占 20B，向上取整到 16 的倍数 0x20）
   8: 89 7d ec                mov    DWORD PTR [rbp-0x14], edi ; 第 1 参数 p1（EDI）落盘到本函数栈帧内
   b: 89 75 e8                mov    DWORD PTR [rbp-0x18], esi ; 第 2 参数 p2（ESI）落盘到本函数栈帧内
   e: c7 45 fc 10 00 00 00    mov    DWORD PTR [rbp-0x4], 0x10 ; local_a = 0x10
  15: c7 45 f8 20 00 00 00    mov    DWORD PTR [rbp-0x8], 0x20 ; local_b = 0x20
  1c: 8b 55 e8                mov    edx, DWORD PTR [rbp-0x18] ; 读取 p2
  1f: 8b 45 f8                mov    eax, DWORD PTR [rbp-0x8]  ; 读取 local_b
  22: 01 c2                   add    edx, eax                 ; EDX = p2 + local_b（准备作第 2 参数）
  24: 8b 4d ec                mov    ecx, DWORD PTR [rbp-0x14] ; 读取 p1
  27: 8b 45 fc                mov    eax, DWORD PTR [rbp-0x4]  ; 读取 local_a
  2a: 01 c8                   add    eax, ecx                 ; EAX = p1 + local_a（准备作第 1 参数）
  2c: 89 d6                   mov    esi, edx                 ; System V 第 2 参数放入 ESI
  2e: 89 c7                   mov    edi, eax                 ; System V 第 1 参数放入 EDI
  30: e8 00 00 00 00          call   35 <caller_ext+0x35>     ; 调用 ext_helper（链接后填真实偏移，此时 RSP % 16 == 0）
  35: 89 45 f4                mov    DWORD PTR [rbp-0xc], eax ; 保存返回值 res = EAX
  38: 8b 45 f4                mov    eax, DWORD PTR [rbp-0xc] ; 返回值放回 EAX
  3b: c9                      leave                           ; mov rsp, rbp; pop rbp（一次性回收栈帧并恢复 RBP）
  3c: c3                      ret                             ; 返回调用者
```

我们用 GDB 实测单步跟踪版本 A 刚进入 `caller_ext` 时 `RSP % 16` 的精确演变：

```text
[1] Entry (after CALL):          RSP = 0x7fffffffd148 (mod 16 = 8)   <-- CALL 压入 8B 返回地址导致错位
[2] After push rbp:              RSP = 0x7fffffffd140 (mod 16 = 0)   <-- push rbp 恰好补回 16 字节对齐
[3] After mov rbp,rsp; sub 0x20: RSP = 0x7fffffffd120 (mod 16 = 0), RBP = 0x7fffffffd140
eflags         0x202               [ IF ]                            <-- ZF=0, SF=0, CF=0, OF=0
```

#### 版本 B：Linux System V AMD64（省略 `RBP` / FPO，`sub rsp, 0x28`）

```nasm
0000000000000000 <caller_ext>:
   0: 48 83 ec 28             sub    rsp, 0x28                ; 没有 push rbp！必须减 8 的奇数倍（0x28+8=0x30 对齐）
   4: 89 7c 24 0c             mov    DWORD PTR [rsp+0xc], edi ; p1 存于 [rsp+0xc]
   8: 89 74 24 08             mov    DWORD PTR [rsp+0x8], esi ; p2 存于 [rsp+0x8]
   c: c7 44 24 1c 10 00 00 00 mov    DWORD PTR [rsp+0x1c], 0x10 ; local_a 存于 [rsp+0x1c]
  14: c7 44 24 18 20 00 00 00 mov    DWORD PTR [rsp+0x18], 0x20 ; local_b 存于 [rsp+0x18]
  ...
  34: e8 00 00 00 00          call   39 <caller_ext+0x39>     ; 调用 ext_helper
  39: 89 44 24 14             mov    DWORD PTR [rsp+0x14], eax ; res 存于 [rsp+0x14]
  3d: 8b 44 24 14             mov    eax, DWORD PTR [rsp+0x14]
  41: 48 83 c4 28             add    rsp, 0x28                ; FPO 模式不能用 leave，必须显式 add rsp 回收
  45: c3                      ret
```

#### 版本 C：Windows x64 ABI（`-mabi=ms` + FPO，`sub rsp, 0x38`！）

现在请睁大眼睛看 Windows x64 ABI 生成的汇编，Mystery Listery 3 的一切数字谜题将在此瞬间豁然开朗：

```nasm
0000000000000000 <caller_ext>:
   0: 48 83 ec 38             sub    rsp, 0x38                ; 分配 56 字节（0x38 + 8B 返回地址 = 0x40，严格 16B 对齐！）
   4: 89 4c 24 40             mov    DWORD PTR [rsp+0x40], ecx ; 关键！第 1 参数 ECX 写到“返回地址上方”的调用者 Shadow Space！
   8: 89 54 24 48             mov    DWORD PTR [rsp+0x48], edx ; 关键！第 2 参数 EDX 同样写到调用者 Shadow Space！
   c: c7 44 24 2c 10 00 00 00 mov    DWORD PTR [rsp+0x2c], 0x10 ; local_a 放在 [rsp+0x2c]（避开低端 0x20 字节！）
  14: c7 44 24 28 20 00 00 00 mov    DWORD PTR [rsp+0x28], 0x20 ; local_b 放在 [rsp+0x28]
  1c: 8b 54 24 48             mov    edx, DWORD PTR [rsp+0x48]  ; 从调用者 Shadow Space 读出 p2
  20: 8b 44 24 28             mov    eax, DWORD PTR [rsp+0x28]  ; 读出 local_b
  24: 01 c2                   add    edx, eax                   ; EDX = p2 + local_b（直接作为 Windows x64 第 2 参数！）
  26: 8b 4c 24 40             mov    ecx, DWORD PTR [rsp+0x40]  ; 从调用者 Shadow Space 读出 p1
  2a: 8b 44 24 2c             mov    eax, DWORD PTR [rsp+0x2c]  ; 读出 local_a
  2e: 01 c8                   add    eax, ecx                   ; EAX = p1 + local_a
  30: 89 c1                   mov    ecx, eax                   ; Windows x64 第 1 参数放入 ECX
  32: e8 00 00 00 00          call   37 <caller_ext+0x37>       ; 调用 ext_helper（其正上方 [rsp+0x00..0x1f] 是 32B Shadow Space）
  37: 89 44 24 24             mov    DWORD PTR [rsp+0x24], eax  ; res 放在 [rsp+0x24]
  3b: 8b 44 24 24             mov    eax, DWORD PTR [rsp+0x24]
  3f: 48 83 c4 38             add    rsp, 0x38                  ; 释放全部 56 字节栈帧
  43: c3                      ret
```

### 4.3 双 ABI 栈帧并排 ASCII 全景图（一图看透 `0x20` 与 `0x38` 的真相）

```text
      【版本 A: Linux SysV (RBP 帧指针)】                  【版本 C: Windows x64 (-mabi=ms, FPO)】
      高地址 (High Address)                               高地址 (High Address)
      +----------------------------------+                +--------------------------------------+
      | [rbp+0x08] 返回地址 (8B)          |                | [rsp+0x48] p2 (EDX 落盘于调用者影子区) |
      +----------------------------------+                | [rsp+0x40] p1 (ECX 落盘于调用者影子区) |
      | [rbp+0x00] Saved RBP (8B)  <-RBP |                +======================================+
      +==================================+                | [rsp+0x38] 返回地址 (8B, 8+0x38=0x40)  |
      | [rbp-0x04] local_a = 0x10 (4B)   |                +--------------------------------------+
      | [rbp-0x08] local_b = 0x20 (4B)   |                | [rsp+0x30..0x37] 8B 对齐填充 Padding  |
      | [rbp-0x0c] res (4B)              |                | [rsp+0x2c] local_a = 0x10 (4B)       |
      | [rbp-0x10] 4B 未使用空槽          |                | [rsp+0x28] local_b = 0x20 (4B)       |
      | [rbp-0x14] p1 (EDI 落盘, 4B)     |                | [rsp+0x24] res (4B)                  |
      | [rbp-0x18] p2 (ESI 落盘, 4B)     |                | [rsp+0x20..0x23] 4B 对齐填充 Padding  |
      | [rbp-0x20..0x19] 8B 对齐填充      |                +--------------------------------------+
      +----------------------------------+ <- RSP         | [rsp+0x00..0x1f] 32B Shadow Space    |
      低地址 (sub rsp, 0x20 共 32B)                       |   (为即将调用的 ext_helper 预留!)     |
                                                          +--------------------------------------+ <- RSP
                                                          低地址 (sub rsp, 0x38 共 56B)
```

看懂上面这张左右对照图，你就真正解开了 Mystery Listery 3 最核心的“数字魔术”：
- 在 Windows x64 版本 C 里，`[rsp+0x38]` 是**返回地址**，而 `[rsp+0x40]`、`[rsp+0x48]` 的偏移**竟然大于 `sub rsp, 0x38` 分配的 `0x38`**！这并不是越界写内存，而是**合情合法地把寄存器参数 `ECX`/`EDX` 存进了调用者（`main`）提前在返回地址上方划好的 32 字节 Shadow Space**！
- 与此同时，`caller_ext` 自己的栈底 `[rsp+0x00 .. rsp+0x1f]` 整整 32 字节碰都没碰——因为这是它作为调用者，必须给下一层 `ext_helper` 预留的 Shadow Space！如果把 `caller_ext` 的局部变量区（`0x18` 字节）和预留 Shadow Space（`0x20` 字节）加起来，恰好就是 **`0x20 + 0x18 = 0x38`**！

> [!TIP]
> **逆向视角衔接（秒判 Windows x64 函数参数与边界的绝招）**
> 在分析 Windows 64 位 `.exe` 或恶意软件 `.dll` 时，只要在函数开头看到类似下面这种“偏移量大于 `sub rsp` 数值”的指令组合：
> ```nasm
> mov [rsp+0x08], rcx    ; 或在 sub rsp, 0x38 之后出现 mov [rsp+0x40], ecx
> mov [rsp+0x10], rdx
> ```
> 请立刻反应过来：**`[rsp + 帧大小 + 0x08]` 就是第 1 参数（`RCX`），`+0x10` 是第 2 参数（`RDX`），`+0x18` 是第 3 参数（`R8`），`+0x20` 是第 4 参数（`R9`），而 `+0x28` 开始才是通过栈传递的第 5 个及以后参数！** 这也是第 22–26 课《Function Parameters》与 Mystery Listery 2 的提前伏笔。

## 课后动手小练习

### 练习 1：Windows x64 非叶函数栈帧大小推算

某 Windows x64 函数（未建立 `RBP` 帧指针，使用 FPO）内部定义了 2 个 `int`（共 8 字节）和 1 个 `short`（2 字节）局部变量，并且内部调用了 `printf`。在不考虑 Stack Canary 的情况下：
1. 该函数开头的 `sub rsp, X` 中，`X` 最小应为多少（十六进制）？
2. 若函数开头出现 `mov DWORD PTR [rsp+0x40], ecx`，它实际上在把哪个寄存器写入哪里？

<details>
<summary>点击查看参考答案与解析</summary>

1. **最小 `X = 0x38`（56 字节）**：
   - 进入函数时，`CALL` 已经压入 8 字节返回地址，因此 `RSP % 16 == 8`，要求 `(8 + X) % 16 == 0`，即 `X` 必须形如 `0x08, 0x18, 0x28, 0x38, ...`（十六进制末位必为 `8`）。
   - 因为该函数调用了 `printf`（非叶函数），根据 Windows x64 ABI，栈底必须保留 **`0x20`（32 字节）Shadow Space**。
   - 局部变量自身至少需要 `4 + 4 + 2 = 10` 字节（考虑自然对齐最多 12 字节）。
   - `0x20 (32) + 10 = 42` 字节，大于等于 42 且十六进制末位为 `8` 的最小值是 **`0x38`（56 字节）**（若 `0x28 = 40` 字节则只剩 8 字节，放不下 10 字节局部变量）。
2. **关于 `mov DWORD PTR [rsp+0x40], ecx`**：
   - 本函数栈帧为 `[rsp+0x00 .. rsp+0x37]`（`0x38` 字节），返回地址位于 `[rsp+0x38 .. rsp+0x3f]`（8 字节）。
   - 因此 `[rsp+0x40]` 正好位于返回地址正上方，是**调用者为本函数预留的 32 字节 Shadow Space 的第 1 个 8 字节槽位**；这条指令把通过 `ECX` 传入的第 1 个 32 位参数落盘保存到了该位置。

</details>

### 练习 2：32 位 vs 8/16 位寄存器写入陷阱追踪

已知当前 `RAX = 0xAABBCCDD11223344`，依次独立分析以下两段指令执行完毕后 `RAX` 的最终 64 位值（两段彼此独立，均从初始值开始）：

- **序列 A**：
  ```nasm
  mov al, 0x00
  mov ax, 0x5678
  ```
- **序列 B**：
  ```nasm
  mov eax, 0x00005678
  ```

<details>
<summary>点击查看参考答案与解析</summary>

- **序列 A 结果**：`RAX = 0xAABBCCDD11225678`
  - 第 1 条 `mov al, 0x00` 只改写最低 8 位，`RAX` 变为 `0xAABBCCDD11223300`，高 56 位不变。
  - 第 2 条 `mov ax, 0x5678` 只改写最低 16 位，`RAX` 变为 `0xAABBCCDD11225678`，高 48 位（`0xAABBCCDD1122`）完整保留！
- **序列 B 结果**：`RAX = 0x0000000000005678`
  - 根据 x86-64 架构规范，任何以 32 位寄存器（`EAX`）为目的操作数的指令都会自动把对应 64 位寄存器（`RAX`）的高 32 位清零，因此 `0xAABBCCDD` 被彻底抹除。

</details>

### 练习 3：动手实测变量声明顺序与填充空洞变化

在本地 Linux 终端复制本文第二节的 `l15_main.c`，尝试把 `multi_types()` 中的变量声明改为 `char c1 = 0x41; int i = 0x11223344; char c2 = 0x42;`，重新用 `gcc -O0 -fno-stack-protector -fcf-protection=none` 编译，并用 `objdump -d -M intel` 检查 GCC 为这三个变量分配了哪些 `[rbp - offset]` 偏移，观察编译器是否为了节省空洞而自动重排了局部变量位置。

<details>
<summary>点击查看参考答案与解析</summary>

1. 编译命令示例（建议在 `/tmp` 目录测试）：
   ```bash
   gcc -O0 -fno-stack-protector -fcf-protection=none /tmp/test_pad.c -o /tmp/test_pad
   objdump -d -M intel /tmp/test_pad | awk '/<multi_types>:/,/^$/'
   ```
2. **典型观察现象**：
   - 在现代 GCC（即使开启 `-O0`）中，编译器常常会把两个 `char`（`c1`、`c2`）打包放在相邻的 1 字节槽位（例如 `[rbp-0x1]` 和 `[rbp-0x2]`），而把 4 字节的 `int i` 放到 4 字节对齐的 `[rbp-0x8]`，从而避免在 `c1` 和 `i` 之间浪费 3 字节空洞。
   - **逆向启示**：C 源码里局部变量的声明顺序，**并不一定等于**栈内存从高到低的物理顺序！编译器有权按对齐效率（以及下一课将学到的 Stack Canary 安全策略）重新排布栈槽。

</details>

<!-- NEXT_STEP_NAV_START -->
---

> ⬅️ 上一课：[局部变量悬疑清单 #3 揭秘（下）：混合类型自然对齐、栈空洞与多变量栈帧布局](./14-local-variables-mystery-listery-3-solved-part-2-architectu.md) ｜ 📖 [本课目录](./README.md) ｜ ➡️ 下一课：[局部变量谜团终极收官：栈帧拆解公式、栈残留机制、优化与栈保护](./16-local-variables-mystery-listery-3-solved-part-4-architectu.md)
