# C 语言整数类型的底层表示与汇编映射（Integer Data Types in C - Low Level Programming）

> 📍 **当前位置**：[首页](../../../README.md) › [🧭 通关向导](../../../LEARNING-PATH.md) › [阶段 5](../../README.md) › [方向目录](../README.md) › [5.6.2 Windows 系统底层机制（Windows Internals）](./README.md) › 第 11 / 11 课

> | 项目 | 内容 |
> | :--- | :--- |
> | **所属阶段** | [阶段 5：细分方向进阶（6 大方向全深度展开）](../../README.md) |
> | **所属课程** | [5.6.3 Guided Hacking — Rexir's Windows Internals](./README.md)（第 11 / 11 课） |
> | **原视频直达** | [Integer Data Types in C - Low Level Programming（YouTube）](https://www.youtube.com/watch?v=LnCkTJJ8PdE&list=PLt9cUwGw6CYF6Kj19mBZpfhQPsRIC5vGl&index=11)（官方配套文稿：[Low Level Data Types in C Programming](https://guidedhacking.com/threads/low-level-data-types-in-c-programming.20712/)） |
> | **时长 / 范围** | 8:47（Rexir 底层 C 数据类型系列第 1 篇：整数篇；本播放列表第 11 课收官章节） |
> | **前置知识** | 二进制与十六进制换算、x86-64 通用寄存器基础、本课程第 07 课调用约定与第 09–10 课结构体/数组内存布局 |
> | **资料溯源与严谨度标注** | 基于本集原视频元数据与对应核心逆向技术原理编写，原样本逐帧细节与偏移请对照原视频；文中 C 实验代码、运行输出与 Intel 语法反汇编均在 Ubuntu 24.04 x86-64（GCC 13.3）下本地自编译等价教学示例实测验证，并同步对照 Windows x64（MSVC / LLP64）模型差异 |

---

## 本节学习目标

学完本课后，你将能够：

1. 建立**底层逆向核心认知**：理解内存与寄存器本身并不存储“数据类型标签”，变量的位宽与符号性完全由编译器生成的机器指令（寄存器子集、扩展指令、条件跳转与移位指令）赋予。
2. 全面掌握 C/C++ 标准整数类型（`char`、`short`、`int`、`long`、`long long`）、定宽整数（`<stdint.h>`）及 Windows SDK 常用整型别名（`BYTE`/`WORD`/`DWORD`/`QWORD`/`LONG`/`SIZE_T`）的存储宽度与取值范围，并彻底避开 **Windows（LLP64）** 与 **Linux（LP64）** 中 `long` 宽度不一致的跨平台陷阱。
3. 深入理解**二进制补码（Two's Complement）**的数学与硬件设计原理，以及 x86/x64 架构下的**小端字节序（Little-Endian）**内存排列规律，能直接将内存十六进制转储还原为有符号或无符号整数。
4. 熟练运用汇编逆向指纹表，从 `movsx`/`movzx`、`setl`/`setb`、`jl`/`jb`、`sar`/`shr`、`idiv`/`div` 等指令中准确推断未知变量的位宽与符号性（Signedness）。
5. 从软件安全与蓝队审计视角，理解**无符号整数回绕**、**符号混淆导致的隐式提升**以及**有符号溢出未定义行为（UB）**的成因，并掌握安全算术校验写法（`<intsafe.h>` 与编译器内置溢出检测）。

---

## 核心英文术语对照表

| 英文术语 | 中文含义 | 本课核心理解 |
| :--- | :--- | :--- |
| **Integer Data Type** | 整数数据类型 | 用于表示无小数部分数值的基本类型，按存储位宽与是否带符号划分 |
| **Bit Width / Storage Size** | 位宽 / 存储字节数 | 整数占用的二进制位数（8/16/32/64 bit），直接决定其表示范围与对应寄存器宽度 |
| **Data Model (LLP64 / LP64)** | 数据模型（LLP64 / LP64） | 64 位平台上 `int`、`long` 与指针的位宽约定；Windows 采用 LLP64（`long` 为 4 字节），Linux 采用 LP64（`long` 为 8 字节） |
| **Signed / Unsigned Integer** | 有符号 / 无符号整数 | 有符号整数以最高位作符号位可表示负数；无符号整数全部位用于表示非负数值 |
| **Two's Complement** | 二进制补码 | 现代 CPU 表示有符号负数的统一编码方式（按位取反再加 1），使加减法硬件对有无符号完全通用 |
| **MSB (Most Significant Bit)** | 最高有效位 | 二进制数的最左侧比特；在有符号补码中为 `1` 代表负数，为 `0` 代表非负数 |
| **Little-Endian** | 小端字节序 | x86/x64 架构采用的内存存储顺序：数据的低位字节（LSB）存放在低内存地址处 |
| **Sign Extension (`movsx` / `movsxd`)** | 符号扩展 | 将窄有符号整数扩展到宽寄存器时，用原最高位（符号位）填充所有新增高位，以保持数值不变 |
| **Zero Extension (`movzx`)** | 零扩展 | 将窄无符号整数扩展到宽寄存器时，用 `0` 填充所有新增高位 |
| **Integer Promotion** | 整型提升 | C 语言表达式求值时，小于 `int` 的类型自动提升为 `int`，混用有/无符号时可能发生隐式无符号转换 |
| **Integer Overflow / Wrap-around** | 整数溢出 / 回绕 | 运算结果超出位宽表示范围的现象；无符号溢出按模 $2^N$ 回绕，C 中有符号溢出属于未定义行为（UB） |
| **Condition Codes (`CF`/`OF`/`SF`/`ZF`)** | 条件标志位 | `RFLAGS` 寄存器中的进位、溢出、符号与零标志位，是 `cmp` 后有符号/无符号分支指令的判断依据 |

---

## 一、底层视角：硬件没有“类型”，只有位宽、字节序与指令语义

在前两课（第 09 课结构体/浮点与第 10 课数组）中，我们看到高级语言里看似复杂的结构体与数组，落到物理内存后都只是**连续排列的原始字节流**。本课聚焦 C 语言中最基础、也是逆向分析中出现频率最高的成员——**整数数据类型（Integer Data Types）**（注：按 Guided Hacking 原系列规划，本集是“Low Level C Data Types”的第 1 篇，在播放列表中排在收官第 11 集，正好作为整套底层机制课程的知识闭环）。

初学者学习逆向工程时，最容易陷入的一个思维定式是：“变量在内存里应该带着某种标签，告诉 CPU 它是 `int` 还是 `unsigned int`”。**事实恰恰相反：RAM 内存单元和 CPU 寄存器里只有 `0` 和 `1`，硬件本身完全不知道某 4 个字节是什么类型。**

举一个最直观的例子：假设内存中连续 4 个字节的内容是 `FF FF FF FF`。它在硬件眼里毫无语义，但编译器会根据你在 C 源码中声明的类型，选择截然不同的指令去读取和运算这 4 个字节：

```mermaid
flowchart TD
    MEM["内存原始 4 字节: FF FF FF FF"] --> COMP["编译器依据源码声明生成机器指令"]
    COMP -->|"按 int32_t 有符号解释"| S1["读取与扩展: movsxd rax, eax 得 -1"]
    COMP -->|"按 uint32_t 无符号解释"| U1["读取与扩展: mov eax, eax 高位清零得 4294967295"]
    S1 --> S2["比较与分支: cmp + jl / jg / setl"]
    S1 --> S3["除法与右移: idiv / sar 保留符号位"]
    U1 --> U2["比较与分支: cmp + jb / ja / setb"]
    U1 --> U3["除法与右移: div / shr 高位补零"]
```

从上图可以提炼出本课最核心的逆向公理：
- **正向编译（Source → Binary）**：类型信息在编译期被编译器“消费”掉，转化为**操作数宽度**与**特定助记符**；除非保留了 DWARF/PDB 调试符号，否则编译后的二进制文件不再保存变量类型名。
- **逆向分析（Binary → Source）**：反编译器（IDA Hex-Rays / Ghidra）与逆向工程师所做的数据类型还原，本质上是**根据指令流反向推理**——看到 `movsx` 就知道源操作数是有符号窄整数，看到 `jb` 就知道比较双方按无符号整数处理。

> [!TIP]
> **逆向视角衔接（反编译器为何经常猜错符号性？）**
> 当你用 IDA Pro 或 Ghidra 反编译一个已剥离符号（Stripped）的 Windows PE 或 Linux ELF 文件时，如果某个局部 32 位变量只参与了 `add`、`sub`、`and`、`or`、`xor` 或 `cmp ...; je/jne` 运算，由于这些指令在有符号和无符号补码下**机器码完全相同**，反编译器无法确定它的符号性，通常会默认标成 `int` 或 `unsigned int`。此时不要盲信伪代码，顺着数据流向下找到第一个**有符号敏感指令**（如 `jl`/`jb`、`movsx`/`movzx`、`sar`/`shr`、`idiv`/`div`），才能一锤定音地修正变量类型。

---

## 二、C 整数家族、数据模型与 x86-64 寄存器映射

### 2.1 C 标准整型、定宽类型与 Windows / Linux 数据模型对照

C 语言标准（ISO C99/C11/C23）**并没有把 `int` 或 `long` 的字节数写死**，而是只规定了最小范围与单调顺序：`sizeof(char) == 1 <= sizeof(short) <= sizeof(int) <= sizeof(long) <= sizeof(long long)`。真正决定各类型在 64 位系统上占几字节的，是操作系统与 ABI 约定的**数据模型（Data Model）**。

在 Windows 逆向与系统底层开发中，下面这张对照表必须烂熟于心：

| C 原始类型 | `<stdint.h>` 等价定宽类型 | Windows SDK / 汇编宽度名 | Windows x64 (LLP64) 字节数 | Linux/macOS x64 (LP64) 字节数 | 有符号取值范围 | 无符号取值范围 |
| :--- | :--- | :--- | :---: | :---: | :--- | :--- |
| `signed char` / `unsigned char` | `int8_t` / `uint8_t` | `CHAR` / `BYTE` (`db`) | **1** | **1** | $-128 \sim 127$ | $0 \sim 255$ (`0xFF`) |
| `short` / `unsigned short` | `int16_t` / `uint16_t` | `SHORT` / `WORD` (`dw`) | **2** | **2** | $-32{,}768 \sim 32{,}767$ | $0 \sim 65{,}535$ (`0xFFFF`) |
| `int` / `unsigned int` | `int32_t` / `uint32_t` | `INT` / `UINT` / `DWORD` (`dd`) | **4** | **4** | $-2^{31} \sim 2^{31}-1$ | $0 \sim 4{,}294{,}967{,}295$ |
| `long` / `unsigned long` | 依平台而定（不可混用） | `LONG` / `ULONG` / `DWORD` | **4** | **8** | 依位宽而定 | 依位宽而定 |
| `long long` / `unsigned long long` | `int64_t` / `uint64_t` | `LONGLONG` / `QWORD` (`dq`) | **8** | **8** | $-2^{63} \sim 2^{63}-1$ | $0 \sim 2^{64}-1$ |
| `size_t` / `uintptr_t` | `uint64_t`（64 位下） | `SIZE_T` / `ULONG_PTR` | **8** | **8** | — | $0 \sim 2^{64}-1$（与指针同宽） |

这里有三个在 Windows Internals 逆向中极其关键的细节：
1. **为什么 Windows 64 位坚持 `LONG` / `DWORD` 为 32 位（LLP64）？** 因为 Win32 API 存在海量遗留结构体（例如 PE 文件头 `IMAGE_NT_HEADERS`、`DWORD` 标志位、`HRESULT` 等）使用 `long` / `unsigned long` 定义 32 位字段。微软在向 x64 迁移时选择 LLP64 模型（仅 `long long` 与指针 `P` 为 64 位），最大限度保证了既有结构体布局的二进制兼容性；而需要随架构从 32 位平滑扩展到 64 位的指针长度整数，Windows 单独定义了带 `_PTR` 后缀的类型（如 `LONG_PTR`、`ULONG_PTR`、`DWORD_PTR`、`SIZE_T`）。
2. **`char` 默认是否有符号取决于平台与编译器**：在 x86/x64 平台的 MSVC 与 GCC 上，裸写 `char` 默认是**有符号**的（`-128 ~ 127`）；而在 ARM64 Linux 下 `char` 默认通常是**无符号**的（`0 ~ 255`）。涉及二进制协议解析或内存字节处理时，务必使用 `<stdint.h>` 中的 `uint8_t` 或 `int8_t`。
3. **汇编中的字长术语历史包袱**：在 Intel x86/x64 术语体系里，**`WORD` 永远是 16 位（2 字节）**（源自 16 位 8086 时代），`DWORD`（Double Word）是 32 位，`QWORD`（Quad Word）是 64 位。IDA/x64dbg 里看到 `dword ptr [rbp-4]`，表示访问 4 字节（32 位）整数。

### 2.2 x86-64 通用寄存器的子寄存器切片与“32 位写入清零法则”

CPU 是如何用同一套 64 位物理寄存器同时处理 8/16/32/64 位整数的？x86-64 架构将通用寄存器（以 `RAX` 为例）划分出了向下兼容的子寄存器视图：

```text
位编号: 63                              32 31              16 15      8 7       0
       +----------------------------------+------------------+---------+---------+
RAX:   |          高 32 位 (Bits 63..32)  |   Bits 31..16    |   AH    |   AL    |  (64-bit QWORD)
       +----------------------------------+------------------+---------+---------+
                                          |<-------------- EAX ----------------->|  (32-bit DWORD)
                                                             |<------ AX ------->|  (16-bit WORD)
                                                             |<- AH -> |<- AL -> |  (8-bit  BYTE)
```

在 x86-64 架构中，所有 16 个通用寄存器都支持 8/16/32/64 位访问（如 `rdi`→`edi`→`di`→`dil`，`r8`→`r8d`→`r8w`→`r8b`；只有 `rax`/`rbx`/`rcx`/`rdx` 保留了历史遗留的高 8 位别名 `ah`/`bh`/`ch`/`dh`）。

> [!WARNING]
> **常见坑点与避坑指南：x86-64 的“32 位自动零扩展，8/16 位保留高位”铁律**
> 1. **隐式零扩展陷阱**：在 x86-64 模式下，向任何 **32 位寄存器**写入结果（如 `mov eax, 1` 或 `xor eax, eax`），CPU 硬件会**自动把对应 64 位寄存器的高 32 位全部清零**！这也是为什么编译器把 `rax` 清零时更爱写 `xor eax, eax`（机器码 2 字节 `31 c0`），而不是 `xor rax, rax`（需要 REX 前缀，3 字节 `48 31 c0`）。
> 2. **部分寄存器脏高位陷阱**：相反，向 **16 位或 8 位寄存器**写入（如 `mov ax, 1` 或 `mov al, 0xFF`），CPU **不会修改高 48 位或高 56 位的原有内容**！如果直接把 `ax` 写入后马上拿 `eax`/`rax` 去参与运算，高位残留的垃圾值会导致灾难性计算错误。因此现代编译器从内存读取 `uint8_t`/`uint16_t` 时，极少使用 `mov al, [...]`，而几乎总是用 **`movzx eax, byte ptr [...]`** 或 **`movzx eax, word ptr [...]`**，一次性清空整个 64 位寄存器的高位并避免微架构上的部分寄存器依赖停顿（Partial Register Stall）。
> 3. **跨平台结构体偏移错位陷阱**：把 Linux 上写的包含 `long` 的 C 结构体直接拿去逆向 Windows x64 程序（或在 IDA 中导入错数据模型），会导致 `long` 之后所有字段的偏移量一次性错开 4 字节！分析结构体时应优先用 `int32_t`/`int64_t` 或确认当前目标的 Data Model。

---

## 三、二进制补码（Two's Complement）与小端序（Little-Endian）内存布局

### 3.1 为什么现代计算机全部使用二进制补码表示负数？

历史上计算机曾尝试过**原码（Sign-Magnitude）**和**反码（One's Complement）**，但两者都有两个致命缺陷：存在 `+0` 和 `-0` 两种零编码，且加法器必须针对符号位设计额外逻辑。

**二进制补码（Two's Complement）**完美消除了这两个问题。对于 $N$ 位有符号整数，最高有效位（MSB，第 $N-1$ 位）的位权不是 $+2^{N-1}$，而是 **$-2^{N-1}$**，其余低位权重仍为正数：

$$\text{Value} = -b_{N-1} \cdot 2^{N-1} + \sum_{i=0}^{N-2} b_i \cdot 2^i$$

快速手算任意负数 $-X$ 的补码只需两步：**按位取反（Bitwise NOT），再加 1**。以 8 位有符号整数 `int8_t` 表示 `-42` 为例：
1. 正数 `+42` 的 8 位二进制：`0010 1010`（`0x2A`）
2. 按位取反（One's Complement）：`1101 0101`（`0xD5`）
3. 加 1 得到补码（Two's Complement）：`1101 0110`（`0xD6`）
4. 按位权验算：$-128 + 64 + 16 + 4 + 2 = -42$，完全精确！

再看两个逆向中最常出现的边界特殊值（以 32 位 `int32_t` 为例）：
- **`-1` 的补码永远是全 `1`**：`0xFFFFFFFF`（8 位为 `0xFF`，64 位为 `0xFFFFFFFFFFFFFFFF`）。检验：`0xFFFFFFFF + 1 = 0x00000000`（丢弃进位后恰为 `0`）。
- **最小负数 `INT32_MIN` 没有对应的正数**：`0x80000000` 表示 $-2^{31} = -2147483648$，而 32 位有符号最大正数是 `0x7FFFFFFF`（$+2147483647$）。如果你对 `INT32_MIN` 执行取反加 1（求 `-INT32_MIN`），结果依然是 `0x80000000`（仍是它自己）！这是二进制补码不对称性的经典来源。
- **硬件统一红利**：在补码体系下，计算 `5 + (-3)` 与无符号计算 `5 + 253`（8 位下 `-3` 的编码为 `0xFD = 253`）执行的是**完全相同的二进制加法电路**：`0x05 + 0xFD = 0x102`，截断低 8 位得到 `0x02`（即 `+2`）。因此 x86 指令集不需要“有符号加法”和“无符号加法”两条指令——**`add` 和 `sub` 对有无符号完全通用**！

### 3.2 小端序（Little-Endian）内存字节排布图解

x86 与 x86-64 处理器（包括所有桌面 Windows PC 与主流 Linux 服务器）均采用**小端字节序（Little-Endian）**：一个多字节整数在内存里存放时，**最低有效字节（LSB）放在最低地址，最高有效字节（MSB）放在最高地址**。

假设我们在栈上依次存放了两个 32 位整数：`uint32_t hex_val = 0x12345678;` 和 `int32_t neg_val = -42;`（32 位补码为 `0xFFFFFFD6`）。它们在内存转储视图（如 x64dbg Dump 窗口、GDB `x/8xb` 或 Cheat Engine 内存浏览器）中的真实排布如下：

```text
逻辑数值 (人类书写习惯: 高位在左 -> 低位在右):
  hex_val = 0x 12 34 56 78    (MSB=0x12, LSB=0x78)
  neg_val = 0x FF FF FF D6    (MSB=0xFF, LSB=0xD6, 即 int32_t 的 -42)

物理/虚拟内存地址增长方向 (低地址 ---> 高地址):
  偏移:     +0x00  +0x01  +0x02  +0x03  |  +0x04  +0x05  +0x06  +0x07
           +------+------+------+------+  +------+------+------+------+
  内存字节: |  78  |  56  |  34  |  12  |  |  D6  |  FF  |  FF  |  FF  |
           +------+------+------+------+  +------+------+------+------+
            ^--- hex_val 首地址             ^--- neg_val 首地址
            |                               |
            +-- 若只按 uint8_t  读: 0x78 (120)
            +-- 若只按 uint16_t 读: 0x5678 (22136)
            +-- 若按   uint32_t 读: 0x12345678 (305419896)
```

在逆向调试与内存排查中，上述小端序排布规律非常实用：当你在 x64dbg、GDB 或内存扫描器里查找一个已知整数（例如单机测试程序中的血量 `1000` = `0x000003E8`）时，内存窗口中看到的字节序列并不是 `00 00 03 E8`，而是倒序的 **`E8 03 00 00`**。反之，当你在内存中看到大片连续的 `FF FF FF` 紧跟在某个非零字节后面（如 `D6 FF FF FF` 或 `FE FF FF FF`），十有八九遇到了一个**小绝对值的 32 位负整数**（分别是 `-42` 和 `-2`），因为小负数的补码高位全是符号扩展的 `1`。

---

## 四、汇编级逆向指纹：如何从机器码精确还原位宽与符号性

既然“加减法 (`add`/`sub`)、按位逻辑 (`and`/`or`/`xor`)、相等判断 (`je`/`jne`)”在有符号与无符号整数上完全一致，那逆向工程师究竟靠什么线索锁定符号性呢？

答案集中在 **EFLAGS/RFLAGS 标志位** 与 **五类符号敏感指令** 上。执行 `cmp a, b`（本质计算 `a - b` 但丢弃结果，仅更新标志位）后，CPU 会**同时**更新四个核心标志位：
- **`ZF`（Zero Flag）**：结果为 0 时置 1（即 `a == b`）。
- **`SF`（Sign Flag）**：结果的最高位（符号位）为 1 时置 1。
- **`CF`（Carry Flag）**：**无符号**减法发生借位（`a < b` 作为无符号数）时置 1。
- **`OF`（Overflow Flag）**：**有符号**减法发生补码溢出时置 1。

`cmp` 指令本身并不知道 `a` 和 `b` 是不是有符号数，它公平地把 `CF`（无符号视角）和 `SF/OF`（有符号视角）全部算好；紧跟在它后面的**条件跳转或条件置位指令**，才暴露了源码的真实类型！

### 汇编符号性逆向速查表

| 语义操作 | 有符号整数（Signed）指令特征 | 无符号整数（Unsigned）指令特征 | 逆向判别关键点 |
| :--- | :--- | :--- | :--- |
| **窄 → 宽 扩展** | `movsx` / `movsxd`、`cbw`/`cwde`/`cdq`/`cqo` | `movzx`、写 32 位寄存器自动清高 32 位、`xor edx, edx` | `sx` = Sign Extend；`zx` = Zero Extend |
| **大小条件跳转** | `jl` / `jle` / `jg` / `jge`（Less / Greater） | `jb` / `jbe` / `ja` / `jae`（Below / Above） | 记住口诀：**L/G 有符号，B/A 无符号** |
| **条件置位 / 传送** | `setl` / `setle` / `setg` / `setge`、`cmovl` / `cmovg` | `setb` / `setbe` / `seta` / `setae`、`cmovb` / `cmova` | 编译器常用无分支优化替代 `jcc` |
| **右移运算（`>>`）** | `sar`（Shift Arithmetic Right，高位补原符号位） | `shr`（Shift Logical Right，高位补 `0`） | 左移 `shl`/`sal` 机器码相同，但右移严格区分 |
| **整数除法（`/` `%`）** | `cdq` + `idiv`（64 位用 `cqo` + `idiv`） | `xor edx, edx` + `div` | 除法前准备高半部分被除数：`cdq` 为符号扩展，`xor edx, edx` 为零扩展 |
| **整数乘法（`*`）** | `imul`（单操作数/双操作数/三操作数） | `mul`（单操作数全宽结果）；截断低位时也常用双/三操作数 `imul` | 注意：求同宽截断乘积（如 32×32→低 32 位）时有/无符号低位一致，编译器常统一用 `imul` |

> [!TIP]
> **逆向视角衔接（识别编译器的“有符号除以 2 的幂”向零舍入偏置）**
> C 语言规定整数除法**向零截断**（例如 `-5 / 2 == -2`），但直接对补码 `-5`（`0xFFFFFFFB`）做算术右移 `sar 1` 会得到 `-3`（向下取整，向负无穷舍入）！
> 因此，当你看到编译器把“除以 2”优化成移位指令时：
> - 如果是**无符号数** `x / 2`，只需一条干脆的 `shr eax, 1`；
> - 如果是**有符号数** `x / 2`，编译器一定会插入一段经典的**负数偏置修正序列**：先把符号位右移 31 位提取出来（负数得 `1`，非负数得 `0`），加到原数上，再执行 `sar eax, 1`（即 `(-5 + 1) >> 1 = -4 >> 1 = -2`）！
> 在反汇编中只要瞥见 `shr reg, 0x1f` 配合 `add`/`lea` 再接 `sar reg, 1`，即便没有任何符号信息，你也可以 **100% 断定该变量是有符号 32 位整数**！

---

## 五、本地动手实验：编译、反汇编与内存字节实测

下面我们通过一个完全独立、无害的本地教学 C 程序 `int_lab.c`，一次性验证前面四章的全部结论：数据模型宽度、小端序补码字节排布、有/无符号扩展与比较、有/无符号除 2 的汇编指纹，以及隐式整型提升陷阱。

### 5.1 编写实验源码 `int_lab.c`

将以下代码保存为 `int_lab.c`（在 Linux 终端实验建议放在 `/tmp` 目录，实验结束后随时清理）：

```c
#include <stdio.h>
#include <stdint.h>
#include <stddef.h>
#include <limits.h>

/* 使用 noinline 防止编译器内联函数，便于在 objdump 中直接对照每组指令差异 */
__attribute__((noinline))
int compare_signed(int32_t a, int32_t b) {
    return (a < b) ? 1 : 0;      /* 有符号小于：预期生成 cmp + setl */
}

__attribute__((noinline))
int compare_unsigned(uint32_t a, uint32_t b) {
    return (a < b) ? 1 : 0;      /* 无符号小于：预期生成 cmp + setb */
}

__attribute__((noinline))
int32_t widen_signed(int8_t x) {
    return (int32_t)x;           /* 8 位有符号扩展到 32 位：预期生成 movsx */
}

__attribute__((noinline))
uint32_t widen_unsigned(uint8_t x) {
    return (uint32_t)x;          /* 8 位无符号扩展到 32 位：预期生成 movzx */
}

__attribute__((noinline))
int32_t div2_signed(int32_t x) {
    return x / 2;                /* 有符号除 2：预期生成向零舍入偏置 + sar */
}

__attribute__((noinline))
uint32_t div2_unsigned(uint32_t x) {
    return x / 2;                /* 无符号除 2：预期仅生成一条 shr */
}

/* 按地址由低到高逐字节十六进制打印任意对象的原始内存内容 */
static void dump_bytes(const char *label, const void *ptr, size_t len) {
    const uint8_t *bytes = (const uint8_t *)ptr;
    printf("%-22s (len=%zu): ", label, len);
    for (size_t i = 0; i < len; i++) {
        printf("%02X ", bytes[i]);
    }
    printf("\n");
}

int main(void) {
    printf("=== 1. 类型字节宽度 (当前平台编译环境) ===\n");
    printf("sizeof(char)      = %zu\n", sizeof(char));
    printf("sizeof(short)     = %zu\n", sizeof(short));
    printf("sizeof(int)       = %zu\n", sizeof(int));
    printf("sizeof(long)      = %zu  (Linux LP64=8, Windows LLP64=4)\n", sizeof(long));
    printf("sizeof(long long) = %zu\n", sizeof(long long));
    printf("sizeof(void *)    = %zu\n\n", sizeof(void *));

    printf("=== 2. 小端序与补码内存布局 ===\n");
    uint32_t hex_val = 0x12345678U;
    int32_t  neg_val = -42;
    int32_t  neg_one = -1;
    dump_bytes("uint32_t 0x12345678", &hex_val, sizeof(hex_val));
    dump_bytes("int32_t  -42",        &neg_val, sizeof(neg_val));
    dump_bytes("int32_t  -1",         &neg_one, sizeof(neg_one));
    printf("\n");

    printf("=== 3. 同一份字节按不同符号性解释与扩展 ===\n");
    uint8_t raw = 0xFE;                 /* 二进制 1111_1110 */
    int8_t  as_i8 = (int8_t)raw;        /* 按 int8_t 解释即 -2 */
    printf("raw=0xFE -> widen_signed(int8_t)    = %d (0x%08X)\n",
           widen_signed(as_i8), (uint32_t)widen_signed(as_i8));
    printf("raw=0xFE -> widen_unsigned(uint8_t) = %u (0x%08X)\n\n",
           widen_unsigned(raw), widen_unsigned(raw));

    printf("=== 4. 有符号 vs 无符号比较与除 2 结果 ===\n");
    printf("compare_signed(-1, 1)            = %d\n", compare_signed(-1, 1));
    printf("compare_unsigned(0xFFFFFFFF, 1)  = %d\n", compare_unsigned(0xFFFFFFFFU, 1U));
    printf("div2_signed(-5)                  = %d\n", div2_signed(-5));
    printf("div2_unsigned(0xFFFFFFFB)        = %u\n\n", div2_unsigned(0xFFFFFFFBU));

    printf("=== 5. 隐式整型提升陷阱演示 ===\n");
    int32_t  s = -1;
    uint32_t u = 1U;
    /* 注意：开启 -Wextra 时编译器会主动发出 -Wsign-compare 警告 */
    printf("C 表达式 (-1 < 1U) 求值结果 = %d (警告: -1 被提升为 4294967295U!)\n", (s < u));

    return 0;
}
```

### 5.2 编译、运行与输出实测

使用 `-O1` 优化等级编译（既消除 `-O0` 冗余栈读写干扰，又清晰保留目标核心指令），并运行观察输出：

```bash
gcc -O1 -Wall -Wextra int_lab.c -o int_lab
./int_lab
```

在 Ubuntu 24.04 x86-64（GCC 13.3.0）下的真实编译提示与运行结果如下：

```text
int_lab.c: In function ‘main’:
int_lab.c:83:83: warning: comparison of integer expressions of different signedness: ‘int32_t’ {aka ‘int’} and ‘uint32_t’ {aka ‘unsigned int’} [-Wsign-compare]

=== 1. 类型字节宽度 (当前平台编译环境) ===
sizeof(char)      = 1
sizeof(short)     = 2
sizeof(int)       = 4
sizeof(long)      = 8  (Linux LP64=8, Windows LLP64=4)
sizeof(long long) = 8
sizeof(void *)    = 8

=== 2. 小端序与补码内存布局 ===
uint32_t 0x12345678    (len=4): 78 56 34 12
int32_t  -42           (len=4): D6 FF FF FF
int32_t  -1            (len=4): FF FF FF FF

=== 3. 同一份字节按不同符号性解释与扩展 ===
raw=0xFE -> widen_signed(int8_t)    = -2 (0xFFFFFFFE)
raw=0xFE -> widen_unsigned(uint8_t) = 254 (0x000000FE)

=== 4. 有符号 vs 无符号比较与除 2 结果 ===
compare_signed(-1, 1)            = 1
compare_unsigned(0xFFFFFFFF, 1)  = 0
div2_signed(-5)                  = -2
div2_unsigned(0xFFFFFFFB)        = 2147483645

=== 5. 隐式整型提升陷阱演示 ===
C 表达式 (-1 < 1U) 求值结果 = 0 (警告: -1 被提升为 4294967295U!)
```

### 5.3 Intel 语法反汇编逐行对比

接下来使用 `objdump -d -M intel` 提取 6 个对照函数的真实机器码与汇编指令：

```bash
objdump -d -M intel int_lab | awk '/<(compare_signed|compare_unsigned|widen_signed|widen_unsigned|div2_signed|div2_unsigned)>:/,/^$/'
```

实测反汇编输出及逐行解析如下（注：Linux x86-64 采用 System V ABI，前两个参数在 `edi`/`esi`；若你在 Windows x64 下使用 MSVC 编译，按第 07 课调用约定，对应参数寄存器为 `ecx`/`edx`，核心操作码特征完全一致）：

```asm
; --- 对照组 1：有符号 vs 无符号比较（仅差 1 个操作码字节！） ---
000000000000120e <compare_signed>:
    120e: f3 0f 1e fa    endbr64           ; Intel CET 间接跳转保护指令
    1212: 39 f7          cmp    edi, esi   ; 计算 a - b，同时更新 CF / OF / SF / ZF
    1214: 0f 9c c0       setl   al         ; [关键] 有符号小于 (SF != OF) 则 al = 1
    1217: 0f b6 c0       movzx  eax, al    ; 零扩展 1 字节布尔值到 32 位返回值 eax
    121a: c3             ret

000000000000121b <compare_unsigned>:
    121b: f3 0f 1e fa    endbr64
    121f: 39 f7          cmp    edi, esi   ; 与有符号版完全相同的 2 字节机器码 39 f7
    1221: 0f 92 c0       setb   al         ; [关键] 无符号低于 (CF == 1) 则 al = 1
    1224: 0f b6 c0       movzx  eax, al
    1227: c3             ret

; --- 对照组 2：8 位扩展到 32 位（movsx vs movzx） ---
0000000000001228 <widen_signed>:
    1228: f3 0f 1e fa    endbr64
    122c: 40 0f be c7    movsx  eax, dil   ; [关键] 符号扩展：0xFE -> 0xFFFFFFFE (-2)
    1230: c3             ret

0000000000001231 <widen_unsigned>:
    1231: f3 0f 1e fa    endbr64
    1235: 40 0f b6 c7    movzx  eax, dil   ; [关键] 零扩展：0xFE -> 0x000000FE (254)
    1239: c3             ret

; --- 对照组 3：整数除以 2（向零舍入偏置 + sar vs 单条 shr） ---
000000000000123a <div2_signed>:
    123a: f3 0f 1e fa    endbr64
    123e: 89 f8          mov    eax, edi
    1240: c1 e8 1f       shr    eax, 0x1f          ; 提取符号位：负数得 1，非负数得 0
    1243: 8d 04 38       lea    eax, [rax+rdi*1]   ; 若为负数则 +1 修正向零舍入偏移
    1246: d1 f8          sar    eax, 1             ; [关键] 算术右移 1 位，保留符号位
    1248: c3             ret

0000000000001249 <div2_unsigned>:
    1249: f3 0f 1e fa    endbr64
    124d: 89 f8          mov    eax, edi
    124f: d1 e8          shr    eax, 1             ; [关键] 无符号除 2 仅需逻辑右移 1 位
    1251: c3             ret
```

仔细端详 `compare_signed` 与 `compare_unsigned` 的机器码：`0f 9c c0`（`setl al`）与 `0f 92 c0`（`setb al`）之间，**仅仅是一个字节之差**！同样的，`widen_signed` 与 `widen_unsigned` 之间也仅仅是 `be`（`movsx`）与 `b6`（`movzx`）一个字节之差。这生动地印证了第一章的结论：数据类型并不存在内存里，它就活在这些精确的机器操作码中。

---

## 六、安全审计与防御视角：整数溢出、符号混淆与未定义行为

在 Windows 内核驱动审计、浏览器/解析器漏洞研究以及反作弊/游戏客户端服务端校验中，**整数缺陷（Integer Vulnerabilities）**是最隐蔽且危害极高的缺陷类别之一。它们通常不会自己直接崩溃，而是作为“导火索”触发后续的堆缓冲区溢出（Heap Buffer Overflow）或越界读写。

### 6.1 三大高危底层机理

1. **无符号乘法/加法回绕（Unsigned Wrap-around）导致分配不足**：
   无符号整数溢出在 C 标准中是**合法且确定按模 $2^N$ 回绕**的。假设程序解析文件头或网络数据包，读入元素数量 `count`（`uint32_t`）并计算 `malloc(count * 4 + 16)`：当 `count = 0x40000001` 时，$0x40000001 \times 4 = 0x100000004$，在 32 位无符号算术中截断高位后只剩 `4`，加上 `16` 最终仅向堆管理器申请了 **20 字节**，随后循环却试图写入远超 20 字节的数据，直接造成严重的内存破坏！
2. **符号混淆（Signedness Bug）与隐式整型提升**：
   C 语言的“常规算术转换（Usual Arithmetic Conversions）”规定：当同宽度的 `int` 与 `unsigned int` 进行比较或运算时，**有符号数会被静默转换为无符号数**。这就是实验第 5 节中 `-1 < 1U` 返回 `0`（假）的根本原因。
   在防御代码审计中，如果开发者用有符号 `int len` 接收外部长度字段，却只写了 `if (len > MAX_SIZE) return -1;` 而漏掉 `len < 0` 检查，那么负数 `len = -1` 就会轻松通过上限校验；随后传入 `memcpy(dst, src, len)` 时，参数 `size_t` 会将其符号扩展为 `0xFFFFFFFFFFFFFFFF`，瞬间引发巨量越界拷贝！
3. **有符号整数溢出属于未定义行为（Undefined Behavior, UB）**：
   与无符号回绕不同，C/C++ 标准明确将**有符号整数溢出**定为 UB。这意味着开启 `-O2` 优化后，编译器有权假定“合法程序绝不会发生有符号溢出”，从而直接**优化删掉**形如 `if (x + 100 < x)` 的溢出检测分支！

> [!WARNING]
> **常见安全审计坑点：切勿在发生溢出后再检测有符号整数**
> 许多初学者会写出类似 `if (a + b < a) return ERR;` 的“事后检验”代码。若 `a`、`b` 是有符号 `int`，高优化等级的 GCC/Clang/MSVC 可以直接把该 `if` 恒定折叠为 `false` 并整段删除！正确的做法是在运算前使用**防溢出变形不等式**（如 `if (b > 0 && a > INT_MAX - b)`），或直接调用平台/编译器提供的安全算术函数。

### 6.2 本地复现与安全防御修复示例

下面用一小段无害的本地教学代码 `safe_math_demo.c`，对比展示“不安全的 32 位分配长度计算”与“编译器内置安全算术校验”的效果差异：

```c
#include <stdio.h>
#include <stdint.h>
#include <stdbool.h>

/* 反面教材：存在 32 位乘法回绕缺陷的长度计算（切勿用于生产代码） */
static uint32_t calc_alloc_unsafe(uint32_t count, uint32_t elem_size) {
    return count * elem_size + 16U;
}

/* 安全防御写法：使用 GCC/Clang 内置溢出检查（底层直接利用 CPU 的 OF/CF 标志位） */
static bool calc_alloc_safe(uint32_t count, uint32_t elem_size, uint32_t *out_total) {
    uint32_t payload = 0;
    if (__builtin_mul_overflow(count, elem_size, &payload)) {
        return false; /* 捕获乘法溢出，拒绝分配 */
    }
    if (__builtin_add_overflow(payload, 16U, out_total)) {
        return false; /* 捕获加法溢出，拒绝分配 */
    }
    return true;
}

int main(void) {
    /* 0x40000001 * 4 = 0x1_00000004，截断为 uint32_t 后仅剩 4，+16 变成 20 字节 */
    uint32_t count = 0x40000001U;
    uint32_t elem_size = 4U;

    uint32_t unsafe_size = calc_alloc_unsafe(count, elem_size);
    printf("[不安全计算] count=0x%08X * %u + 16 -> 回绕为 %u 字节！(远小于真实所需)\n",
           count, elem_size, unsafe_size);

    uint32_t safe_size = 0;
    if (calc_alloc_safe(count, elem_size, &safe_size)) {
        printf("[安全计算]   分配大小 = %u 字节\n", safe_size);
    } else {
        printf("[安全计算]   检测到整数溢出，已拒绝本次分配请求！\n");
    }

    return 0;
}
```

编译运行与实测输出：

```bash
gcc -O2 -Wall -Wextra safe_math_demo.c -o safe_math_demo
./safe_math_demo
```

```text
[不安全计算] count=0x40000001 * 4 + 16 -> 回绕为 20 字节！(远小于真实所需)
[安全计算]   检测到整数溢出，已拒绝本次分配请求！
```

### 6.3 Windows 与跨平台工程加固清单

- **Windows 平台（MSVC / WDK）**：微软官方提供了 `<intsafe.h>`（内核模式为 `<ntintsafe.h>`）安全整数运算库，如 `DWordMult`、`SizeTAdd`、`ULongLongMult`，返回 `HRESULT`/`NTSTATUS` 状态码并在溢出时返回 `INTSAFE_E_ARITHMETIC_OVERFLOW`；C++ 项目也可使用微软 `SafeInt` 类库。
- **GCC / Clang / C23**：优先使用 `<stdckdint.h>`（C23 标准 `ckd_add`/`ckd_mul`）或 `__builtin_*_overflow`，并在测试阶段开启 `-fsanitize=undefined`（UBSan）及 `-Wsign-compare -Wconversion` 告警，提前暴露隐式截断与有符号溢出。
- **安全编码原则**：表示内存大小、数组下标与循环计数器时，一律统一使用无符号 `size_t`；校验外部输入时先验证上下界再执行算术运算，避免有符号与无符号变量在同一表达式中隐式混算。

> [!TIP]
> **逆向视角衔接（如何在 Windows 二进制中一眼认出安全算术检查？）**
> 当你在 IDA 或 Ghidra 中逆向现代 Windows 系统 DLL 或驱动程序时，经常会看到 `ULongMult` / `RtlSizeTAdd` 调用，或在一条 `imul` / `add` 之后紧跟着 **`jo`（Jump if Overflow）** 或 **`jc`（Jump if Carry）** 跳转到错误返回路径（返回 `0x80070216` 即 `INTSAFE_E_ARITHMETIC_OVERFLOW` 或 `0xC0000095` 即 `STATUS_INTEGER_OVERFLOW`）。认出这一模式，不仅能帮你快速理解目标代码的防御边界，也能瞬间定位外部输入长度校验的关键位置。

---

## 课后动手小练习

### 练习 1：手算补码与小端序内存还原

某 x86-64 进程内存中，地址 `0x00405000` 处连续 4 个字节的十六进制转储为：`00 00 00 80`。
1. 请还原它在小端序下的 32 位十六进制完整数值。
2. 分别按 `uint32_t` 与 `int32_t` 解释该数值的十进制值。
3. 若把它当作 `int32_t x` 并计算 `-x`（取负），在 32 位二进制补码位宽下按“取反加 1”手工推演结果是什么？为什么在 C 语言中这属于需要防范的边界情况？

<details>
<summary>点击查看参考答案与解析</summary>

1. **小端序还原**：低地址存放低位字节，高地址存放高位字节，因此从高到低拼接为 **`0x80000000`**。
2. **两种符号性解释**：
   - 按 `uint32_t`（无符号 32 位）：$2^{31} = \mathbf{2{,}147{,}483{,}648}$。
   - 按 `int32_t`（有符号 32 位补码）：最高位为 `1` 且其余位全为 `0`，即 **`INT32_MIN` = `-2,147,483,648`**。
3. **对 `INT32_MIN` 取负的推演**：
   - `0x80000000` 按位取反得 `0x7FFFFFFF`；
   - 再加 `1` 得 `0x80000000`——**结果变回了它自己（仍然是负数）**！
   - 因为 32 位有符号最大正数只有 `+2,147,483,647`（`0x7FFFFFFF`），无法容纳 `+2,147,483,648`。在 C 语言中对 `INT32_MIN` 执行一元负号 `-x` 或 `abs(INT32_MIN)` 属于**有符号整数溢出（未定义行为 UB）**；在汇编层若不加判断直接使用 `neg eax`，会触发 `OF = 1` 且结果仍为负值，安全代码中若假设 `abs(x) >= 0` 将导致逻辑绕过。

</details>

### 练习 2：汇编片段逆向判别变量位宽与符号性

下面是一段在 Windows x64（MSVC 调用约定：第 1 参数在 `rcx`，第 2 参数在 `rdx`，返回值在 `rax`）下编译的 Intel 语法函数片段。请分析每条指令，推断参数 1 与参数 2 的精确类型（位宽 + 符号性），并还原出等价的 C 函数源码：

```asm
mystery_func:
    movsx   eax, cx
    cmp     eax, edx
    jge     short loc_ret_zero
    mov     eax, edx
    shr     eax, 2
    ret
loc_ret_zero:
    xor     eax, eax
    ret
```

<details>
<summary>点击查看参考答案与解析</summary>

1. **逐行逆向推理**：
   - `movsx eax, cx`：从第 1 个参数的低 16 位 `cx` 读取并执行**符号扩展**到 32 位 `eax` $\Rightarrow$ 第 1 个参数是 **16 位有符号整数 `int16_t`（`short`）**。
   - `cmp eax, edx` 后紧接 `jge`（Jump if Greater or Equal）：`jge` 是**有符号比较跳转指令**（仅当 `eax < edx` 时才继续向下执行）$\Rightarrow$ 参与此次比较的 `edx` 此时按 **32 位有符号整数**比较；等等，再看下一条指令！
   - `mov eax, edx` 后执行 `shr eax, 2`：**`shr` 是逻辑右移（无符号除以 4）**，高位补 0 而非符号位！
   - 结合两条线索：若参数 2 是 `uint32_t`，那 `cmp eax, edx` 后本该是无符号跳转 `jae`（除非源码在 `if` 中显式把 `b` 强转成了 `int32_t`，或在分支内强转 `b` 为 `uint32_t` 后再右移 `>> 2`）。
2. **还原等价 C 函数**：
   ```c
   uint32_t mystery_func(int16_t a, int32_t b) {
       if ((int32_t)a >= b) {
           return 0;
       }
       /* 此时在逆向视角发现：逻辑右移 shr 2 表明此处按无符号执行移位/除 4 */
       return (uint32_t)b >> 2;
   }
   ```
   （注：如果原函数直接保证 `b >= 0`，部分优化器在确认 `b` 非负时也能将有符号 `b / 4` 强度削减为单条 `shr`——这正是逆向分析时需结合上下文范围推理的绝佳案例！）

</details>

### 练习 3：安全代码审计——找出并修复“符号混淆 + 乘法回绕”双重缺陷

审阅以下处理本地模拟数据包载荷的 C 函数，找出其中的**两个整数安全缺陷**，并给出兼顾清晰性与安全性的修复版本（可同时思考 Windows `<intsafe.h>` 的写法）：

```c
#include <stdlib.h>
#include <stdint.h>

#define MAX_ITEMS 1024

void *alloc_packet_buffer(int32_t item_count, uint32_t item_size) {
    if (item_count > MAX_ITEMS) {
        return NULL;
    }
    uint32_t total_bytes = (uint32_t)item_count * item_size;
    return malloc(total_bytes);
}
```

<details>
<summary>点击查看参考答案与解析</summary>

1. **存在的两个安全缺陷**：
   - **缺陷 1（负数绕过上限校验 / 符号混淆）**：`item_count` 是有符号 `int32_t`，但代码只检查了 `item_count > MAX_ITEMS`，**遗漏了 `item_count <= 0` 检查**。如果传入 `item_count = -1`，它顺利通过 `if` 检查，随后在 `(uint32_t)item_count` 转换时变为 `0xFFFFFFFFU`（`4294967295`），彻底架空了 `MAX_ITEMS` 限制！
   - **缺陷 2（32 位无符号乘法回绕）**：即使 `item_count` 在合法范围（如 `item_count = 1024`），外部可控的 `item_size`（如 `0x00400001U`）与其相乘会在 32 位 `uint32_t` 运算中回绕：`1024 * 0x00400001U = 0x100000400` $\rightarrow$ 截断为 `0x400`（仅 1024 字节），远小于实际需要的缓冲区大小，引发后续堆越界写。
2. **安全修复版本（标准 C / GCC & Clang）**：
   ```c
   #include <stdlib.h>
   #include <stdint.h>

   #define MAX_ITEMS 1024U
   #define MAX_ALLOC_BYTES (16U * 1024U * 1024U) /* 显式约束单次最大分配上限 16 MiB */

   /* 直接在函数签名改用无符号 size_t，从源头杜绝负值语义 */
   void *alloc_packet_buffer_safe(size_t item_count, size_t item_size) {
       if (item_count == 0 || item_count > MAX_ITEMS || item_size == 0) {
           return NULL;
       }
       /* 防溢出除法前置校验（或使用 __builtin_mul_overflow / C23 ckd_mul） */
       if (item_size > MAX_ALLOC_BYTES / item_count) {
           return NULL;
       }
       return calloc(item_count, item_size);
   }
   ```
   - **Windows 平台补充**：在 Windows C/C++ 项目中引入 `<intsafe.h>` 后，可调用 `if (FAILED(SizeTMult(item_count, item_size, &total_bytes))) return NULL;` 来安全计算总字节数，再对照业务上限 `MAX_ALLOC_BYTES` 校验。

</details>

<!-- NEXT_STEP_NAV_START -->
---

> ⬅️ 上一课：[底层 C 数据类型（下）：数组连续内存、退化机制与汇编寻址模式](./10-arrays-in-c-low-level-c-programming.md) ｜ 📖 [本课目录](./README.md) ｜ ➡️ 下一站：[推荐下一站](../02-gh-reverse-engineering/01-ida-pro-and-reclass-tutorial-reverse-engineering-no-recoil.md)

> [!TIP]
> **🧭 Windows 底层核心机制已打通！**
>
> - **推荐下一站**：[进入 **5.6.3 引擎与封包逆向核心专题（10 课）**](../02-gh-reverse-engineering/01-ida-pro-and-reclass-tutorial-reverse-engineering-no-recoil.md)
