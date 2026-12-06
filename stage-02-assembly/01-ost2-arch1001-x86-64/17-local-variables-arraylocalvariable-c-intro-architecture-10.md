# 第 17 课：局部数组导学与核心指令群——SIB 寻址、IMUL、MOVSX/MOVZX 与宽度扩展（Local Variables: ArrayLocalVariable.c Intro）

> 📍 **当前位置**：[首页](../../README.md) › [🧭 通关向导](../../LEARNING-PATH.md) › [阶段 2](../README.md) › [2.1 x86-64 汇编主课（OST2 Arch1001）](./README.md) › 第 17 / 69 课

> | 项目 | 内容 |
> | :--- | :--- |
> | **所属阶段** | [阶段 2：汇编入门（x86-64 主线 & ARM 选修）](../README.md) |
> | **所属课程** | [2.1 x86-64 汇编主课 — OST2 Architecture 1001](./README.md)（第 17 / 69 课） |
> | **原视频 / 课程直达** | [Local Variables: ArrayLocalVariable.c Intro - Architecture 1001: x86-64 Assembly](https://www.youtube.com/watch?v=94KXS3RkGQU&list=PLUFkSN0XLZ-m9B0DhHjkXd8foIMuZO1Gd&index=17)（[OST2 官网课程页](https://ost2.fyi/Arch1001)） |
> | **时长 / 章节范围** | `23:13`（OST2 Arch1001 局部变量模块第 7 节：数组实验前置知识与新指令群精讲） |
> | **前置知识** | 第 3–8 课（通用寄存器、栈与 `PUSH`/`POP`/`MOV`/`ADD`/`SUB`）、第 11–16 课（`SingleLocalVariable.c` 与单变量栈布局分析） |
> | **资料溯源与严谨度** | 基于本集原视频元数据与对应核心逆向技术原理编写，原样本逐帧细节与偏移请对照原视频；本课全部可复现 C 代码、反汇编列表与运行输出均在 Ubuntu Linux x86-64 `gcc 13.3.0` (`-O0 -fno-stack-protector -mno-red-zone`) 与 `objdump 2.42` 下实测验证，并同步对照 Windows x64 MSVC 编译器范式与调用约定差异。 |

---

## 本节学习目标

完成本课学习并亲手复现全部实验后，你应当能够做到：

1. **读懂 x86-64 完整内存寻址表达式**：彻底掌握 `r/mX` 与 SIB 寻址形式 `[Base + Index*Scale + Disp]`，并能在 Intel 语法与 AT&T 语法之间无障碍互译。
2. **精确把握寄存器多宽度别名与隐式清零规则**：分清 64/32/16/8 位子寄存器（如 `RAX`/`EAX`/`AX`/`AL`）的读写影响，避开“写 32 位清高 32 位、写 16/8 位保留高位脏数据”的经典逆向陷阱。
3. **熟练辨析 `IMUL`、`MOVZX`、`MOVSX`/`MOVSXD`/`CDQE` 与 `LEA`**：理解它们对寄存器比特位和 `RFLAGS` 标志位（`ZF/SF/CF/OF`）的确切作用，能够仅凭扩展指令推断原始 C 变量是有符号还是无符号类型。
4. **区分 Linux System V AMD64 与 Windows x64 调用约定**：在阅读带参数的数组实验函数反汇编时，一眼识别参数寄存器（`RDI/RSI/RDX/RCX` vs `RCX/RDX/R8/R9`）、Red Zone 与 Shadow Space 的差异。
5. **完成 `ArrayLocalVariable.c` 实验前瞻**：带着清晰的问题清单进入第 18 课的逐行反汇编与 GDB 栈帧拆解。

---

## 核心英文术语对照表

| 英文术语 | 中文含义 | 本课核心理解 |
| :--- | :--- | :--- |
| **`r/mX` Operand** | 寄存器或内存操作数 | Intel 手册记法，表示宽度为 `X` 位（8/16/32/64）的寄存器或内存地址操作数 |
| **SIB Byte (Scale-Index-Base)** | 比例-变址-基址编码字节 | x86-64 机器码中用于编码 `[Base + Index*Scale + Disp]` 数组寻址的专用字节 |
| **Scale Factor** | 比例因子 / 步长乘数 | 只能取 `1`、`2`、`4`、`8`，恰好对应 `char`/`short`/`int`/`long long` 的字节宽度 |
| **Displacement (`Disp`)** | 静态偏移量 / 位移 | 寻址括号中加减的编译期常量偏移，例如 `rbp-0x18` 中的 `-0x18` |
| **PTR Size Directive** | 指针宽度修饰符 | Intel 语法的 `BYTE/WORD/DWORD/QWORD PTR`，用来指明内存读写的字节宽度 |
| **Partial Register** | 部分寄存器（子寄存器） | 如 32 位 `EAX`、16 位 `AX`、8 位 `AH/AL`，它们共享同一个 64 位物理寄存器的低位 |
| **Implicit Zero-Extension** | 隐式零扩展 | x86-64 铁律：向 32 位寄存器写入时自动清空高 32 位；向 16/8 位写入则不会 |
| **Little-Endian** | 小端序 | x86-64 内存字节序：多字节整数的最低有效字节（LSB）存放在最低内存地址 |
| **`IMUL`** | 有符号整数乘法 | 编译器常用其 2/3 操作数形式计算数组下标偏移（如 `index * stride`） |
| **`MOVZX`** | 零扩展传送 | 将较小宽度的**无符号**整数搬移到更宽寄存器，高位全部补 `0` |
| **`MOVSX` / `MOVSXD`** | 符号扩展传送 | 将较小宽度的**有符号**整数搬移到更宽寄存器，高位全部复制原最高符号位（MSB） |
| **`CDQE` (`CLTQ`)** | 双字扩展为四字 | 零操作数快捷指令，专门将 32 位 `EAX` 符号扩展为 64 位 `RAX`（AT&T 语法记为 `cltq`） |
| **`LEA` (Load Effective Address)** | 装入有效地址 | 只计算方括号内的地址表达式并存入目标寄存器，**不访问内存、不改标志位** |

---

## 一、为什么这一节长达 23 分钟？——从单变量到混合类型局部数组的跃迁

回想第 11–16 课的 `SingleLocalVariable.c` 与 `Mystery Listery 3`：当时函数里只有单一宽度的标量局部变量，反汇编几乎清一色是 `mov DWORD PTR [rsp+0x0], 0x...` 这样的基础寻址。

但到了第 17 课 `ArrayLocalVariable.c Intro`，视频时长突然从 1 分钟跃升到 **23 分 13 秒**。原因非常直接：一旦 C 函数同时引入了**局部数组（`short b[6]`）**与**多种不同宽度的数据类型（`int`、`short`、`long long`）**，编译器生成的代码就会集中爆发一整套此前未学过的 x86-64 底层机制：

1. **复杂寻址升级**：标量只需要 `[Base + Disp]`，而数组访问 `b[i]` 需要 `[Base + Index * Scale + Disp]`（SIB 寻址）甚至先用 `IMUL` 算偏移。
2. **宽度混用升级**：把 32 位 `int` 截断塞进 16 位 `short b[1]`、把 16 位 `short` 与 64 位 `long long` 做加法、再返回 16 位 `short`，必然牵动部分寄存器别名（`RAX`/`EAX`/`AX`）以及符号扩展（`MOVSX`/`CDQE`）与零扩展（`MOVZX`）。
3. **栈帧排布升级**：数组和不同对齐粒度的变量共处同一栈帧时，编译器会触发**变量重排（Reordering）**与**对齐填充（Padding）**。

OST2 Arch1001 的教学节奏是先在 **Intro（本课）** 把这些新机制和新指令彻底打通，再在 **Explanation（第 18 课）** 逐行解剖 `ArrayLocalVariable.c` 的完整反汇编。下面的流程图浓缩了高级语言一次数组读写 `arr[idx]` 变成机器指令的完整翻译链条：

```mermaid
flowchart LR
    A["C 源码数组访问: arr[idx]"] --> B["步骤 1: 索引宽度扩展 (CDQE / MOVSXD)"]
    B --> C["步骤 2: 步长缩放 (SIB Scale 或 IMUL)"]
    C --> D["步骤 3: 基址偏移合成 (Base + Index*Scale + Disp)"]
    D --> E["步骤 4: 按元素宽度访存 (WORD / DWORD PTR)"]
    E --> F["步骤 5: 类型提升或截断 (MOVSX / MOVZX / 低位写回)"]
```

---

## 二、x86-64 内存寻址完全体：`r/mX` 与 SIB 寻址（Intel vs AT&T 对照）

### 1. Intel 手册中的 `r/mX` 与通用寻址公式

在阅读 Intel 架构手册或反汇编器时，你会频繁看到 `r/m8`、`r/m16`、`r/m32`、`r/m64` 这样的记法。它的含义非常朴素：**该操作数既可以是一个 X 位寄存器（register），也可以是一个指向 X 位数据的内存地址（memory）**。

在 x86-64 架构下，所有内存操作数（带方括号 `[...]` 的部分）都服从同一条**有效地址（Effective Address）通用公式**：

$$\text{Effective Address} = \text{Base} + (\text{Index} \times \text{Scale}) + \text{Displacement}$$

四个组成部分的硬件约束如下：

- **`Base`（基址寄存器）**：任意 64 位通用寄存器（最常见的是 `RBP`、`RSP` 或保存数组首地址指针的 `RAX`/`RDI` 等）。
- **`Index`（变址/下标寄存器）**：几乎任意 64 位通用寄存器（**唯独不能是 `RSP`**，这是 x86 机器码编码的历史规定）。
- **`Scale`（比例因子）**：硬件电路只支持 **4 个固定数值：`1`、`2`、`4`、`8`**——这并非巧合，而是专门为 C 语言最常见的四档标量类型量身定制：
  - `Scale = 1`：`char` / `uint8_t`（1 字节）
  - `Scale = 2`：`short` / `int16_t`（2 字节）
  - `Scale = 4`：`int` / `float`（4 字节）
  - `Scale = 8`：`long long` / `double` / 64 位指针（8 字节）
- **`Displacement`（位移常量）**：带符号的 8 位或 32 位编译期常量（如 `-0x18`、`+0x20`）。在栈帧内定位局部数组时，它通常代表**数组首元素 `arr[0]` 相对于 `RBP` 或 `RSP` 的偏移**。

下面用对齐的 ASCII 结构图拆解一条真实编译器生成的 16 位局部数组写入指令：

```text
指令 (Intel 语法):   mov   WORD PTR [rbp + rax*2 - 0x18], dx
                     │     │        │     │   │   │       │
                     │     │        │     │   │   │       └─ 源操作数: 16 位寄存器 DX (写入的值)
                     │     │        │     │   │   └───────── Disp: -0x18 (数组 arr[0] 距 RBP 的偏移)
                     │     │        │     │   └───────────── Scale: 2 (每个 short 元素占 2 字节)
                     │     │        │     └───────────────── Index: RAX (数组下标 idx, 已扩展为 64 位)
                     │     │        └─────────────────────── Base: RBP (当前函数栈帧基址)
                     │     └──────────────────────────────── 尺寸修饰符: 仅写入 2 字节 (16-bit WORD)
                     └────────────────────────────────────── 操作码: 内存写入指令

若 RBP = 0x7fffffffd3b0, RAX (idx) = 2:
有效地址 = 0x7fffffffd3b0 + (2 × 2) - 0x18 = 0x7fffffffd39c  --> 精准命中 arr[2]!
```

> [!TIP]
> **逆向视角衔接：用 SIB 寻址一秒锁定反汇编中的数组与元素类型**
> 当你在 IDA、Ghidra 或 GDB 中面对没有任何符号信息的 stripped 二进制时，只要看到 `[rbp + rax*2 - 0x18]` 或 `[rsp + rcx*4 + 0x20]` 这种带 `*2`、`*4`、`*8` 的内存操作数，几乎可以 **99% 断定此处正在进行数组下标访问**：
> - 乘数 `*2` 揭示元素大小为 2 字节（大概率是 `short` / `uint16_t` / UTF-16 字符数组）；
> - 乘数 `*4` 揭示元素大小为 4 字节（`int` / `uint32_t` / `float`）；
> - 乘数 `*8` 揭示元素大小为 8 字节（`long long` / `double` / 64 位指针数组）；
> - 常量偏移 `-0x18` 或 `+0x20` 则是该数组首元素 `arr[0]` 在栈上的起始地址！

### 2. 为什么 Intel 语法常出现 `WORD PTR` / `DWORD PTR`？

在 Intel 语法中，内存方括号 `[rbp-0x4]` 只代表一个**首地址**，本身不包含“读写几个字节”的信息：

- 当另一侧是**寄存器**（如 `mov eax, [rbp-0x4]`）时，CPU 可以从 `eax` 的宽度推断要读 4 字节（`DWORD`）；不过像 `objdump -M intel`、MSVC 和 IDA 为了消除歧义，通常仍会显式标出 `DWORD PTR`。
- 当另一侧是**立即数**（如 `mov DWORD PTR [rbp-0x4], 0x100d`）时，立即数本身没有固定宽度，此时 `BYTE PTR`（1B）、`WORD PTR`（2B）、`DWORD PTR`（4B）、`QWORD PTR`（8B）就是**语法强制必填项**——否则汇编器根本不知道该往栈上写 2 个字节还是 8 个字节！

### 3. Intel 语法 vs AT&T 语法核心对照（避免跨工具晕车）

OST2 Arch1001 课程与本教材统一使用 **Intel 语法**（也是 Visual Studio、x64dbg、IDA Pro、Ghidra 的主流默认风格），但 Linux 下的 `objdump` 和 `gdb` 默认输出 **AT&T 语法**。对照下表，只需 10 秒即可互相转换：

| 维度 | Intel 语法（`objdump -M intel`） | AT&T 语法（GNU 默认） | 关键区别记忆点 |
| :--- | :--- | :--- | :--- |
| **操作数顺序** | `mov dest, src`（目的在前） | `mov src, dest`（源在前） | 方向完全相反！ |
| **寄存器与立即数前缀** | 无前缀：`rax`、`0x100d` | 寄存器加 `%`，立即数加 `$`：`%rax`、`$0x100d` | AT&T 符号噪点多 |
| **宽度表示** | 显式修饰内存：`DWORD PTR [...]` | 给指令加后缀：`b`/`w`/`l`/`q`（如 `movl`、`movq`） | `l` 在 AT&T 里指 32 位（long）而非 64 位！ |
| **SIB 数组寻址** | `mov WORD PTR [rbp+rax*2-0x18], dx` | `mov %dx, -0x18(%rbp,%rax,2)` | `disp(base, index, scale)` |
| **零扩展 / 符号扩展** | `movzx eax, WORD PTR [rbp-0x28]` | `movzwl -0x28(%rbp), %eax` | `z`=`zero`，`w`->`l`（16->32） |
| **EAX 符号扩展到 RAX** | `cdqe` | `cltq` | 机器码都是 `48 98`，仅助记符不同 |

在 Linux 上用工具时，强烈建议直接切到 Intel 语法：
- `objdump -d -M intel ./binary`
- 在 GDB 中输入 `set disassembly-flavor intel`（或写入 `~/.gdbinit` 永久生效）。

---

## 三、寄存器多宽度视图、隐式零扩展陷阱与小端序内存排布

`ArrayLocalVariable.c` 之所以特意同时放入 `short`（2B）、`int`（4B）和 `long long`（8B），就是为了逼你直面 x86-64 寄存器子视图与字节序的底层真相。

### 1. 64 / 32 / 16 / 8 位子寄存器嵌套视图

x86-64 架构为了向下兼容 1978 年的 16 位 8086 和 1985 年的 32 位 80386，允许指令直接读写同一个 64 位通用寄存器的不同低位切片。以 `RAX` 为例：

```text
位编号:  63                              32 31              16 15       8 7        0
        +----------------------------------+------------------+----------+----------+
RAX:    |            高 32 位               |     EAX 高 16 位  |    AH    |    AL    |  (64-bit QWORD)
        +----------------------------------+------------------+----------+----------+
                                            |<------------ EAX (32-bit DWORD) ------>|
                                                               |<---- AX (16-bit) -->|
                                                               |<- AH ->| |<- AL ->|
```

所有前 8 个传统通用寄存器（`RAX/RBX/RCX/RDX/RSI/RDI/RBP/RSP`）和新增的 `R8–R15` 都支持四档宽度访问（例如 `R8` / `R8D` / `R8W` / `R8B`）。

### 2. 极其关键的 x86-64 铁律：32 位写清零高位，16/8 位写保留脏位！

假设执行指令前，64 位寄存器 `RAX` 里存着一个残留的 64 位地址 `0x0000555555555181`（下一课你将在真实 GDB 调试中亲眼看到几乎一模一样的值！）。现在分别对比三条写入指令执行后的 `RAX` 状态：

```text
初始状态:
RAX = 0x 0000 5555 5555 5181
         └───高32位───┘└──低32位──┘

【情况 A】执行 32 位写入: mov eax, 0x0000100d
RAX = 0x 0000 0000 0000 100d   <-- 高 32 位被硬件强制清零！(Implicit Zero-Extension)
         └──自动清零──┘└──新值───┘

【情况 B】若初始状态直接执行 16 位写入: mov ax, 0x100d
RAX = 0x 0000 5555 5555 100d   <-- 高 48 位原封不动残留脏数据！(Partial Register Write)
         └────全部保留────┘└新值┘

【情况 C】若初始状态直接执行 8 位写入: mov al, 0x0d
RAX = 0x 0000 5555 5555 510d   <-- 高 56 位全部原封不动残留脏数据！
         └─────全部保留─────┘└新┘
```

为什么 Intel/AMD 在设计 x86-64 时做出这种看似“不一致”的规定？因为现代超标量 CPU 的**寄存器重命名（Register Renaming）**机制如果必须合并 32 位旧高位，会产生严重的数据依赖停顿（Partial Register Stall）；而 64 位程序中最频繁的恰恰是 32 位 `int` 运算，直接把高 32 位清零既免除了旧值依赖，又顺带实现了免费的无符号 32→64 零扩展！

> [!WARNING]
> **避坑指南：切勿误判 16 位写入对 64 位寄存器的影响与补码正负性**
> 1. **高位脏数据陷阱**：如果你在反汇编里看到 `mov ax, WORD PTR [rbp-0x1a]`（而不是 `movzx eax, ...` 或 `movsx eax, ...`），此时 `RAX` 的高 48 位仍然留着上一段代码剩下的垃圾值！千万不要把整个 `RAX` 当作结果读取，只有低 16 位 `AX` 是有效的。
> 2. **十六进制魔数的符号陷阱**：看到 `short x = 0xd00d;` 时，初学者常误以为它是个正数。但在 16 位二进制下，`0xd00d = 1101 0000 0000 1101`，**最高位（Bit 15）是 `1`**！作为有符号 `short`（补码），它的十进制值其实是 **`-12275`**（`53261 - 65536`）；只有当作 `unsigned short` 时才是 `+53261`。这个细节将直接决定后面 `MOVSX` 与 `MOVZX` 产生截然不同的结果！

### 3. 小端序（Little-Endian）下的栈内存字节视图

x86-64 采用**小端序**：**低字节在低地址，高字节在高地址**。当程序往栈上写入 32 位 `int a = 0x100d;` 和 64 位 `long long c = 0x0ba1b0ab1edb100d;` 时，在调试器的内存十六进制转储（Hex Dump）里看到的字节顺序是“倒过来”的：

```text
变量 a = 0x0000100d (4 字节 int, 起始地址低 -> 高):
偏移:   +0    +1    +2    +3
字节: [ 0d ][ 10 ][ 00 ][ 00 ]    <-- 最低有效字节 0x0d 放在最低地址 +0!

变量 c = 0x0ba1b0ab1edb100d (8 字节 long long, 起始地址低 -> 高):
偏移:   +0    +1    +2    +3    +4    +5    +6    +7
字节: [ 0d ][ 10 ][ db ][ 1e ][ ab ][ b0 ][ a1 ][ 0b ]
        LSB                                       MSB
```

注意一个高频逆向技巧：如果你在 GDB 里用 `x/8xb`（按单字节查）看到 `0d 10 db 1e ab b0 a1 0b`，必须**从右往左拼**才能还原成人类可读的十六进制值 `0x0ba1b0ab1edb100d`；而若用 `x/1gx`（按 8 字节巨字查），GDB 会自动帮你按小端序拼好显示。

---

## 四、本课新指令精讲：`IMUL`、`MOVZX`、`MOVSX`/`MOVSXD`/`CDQE` 与 `LEA`

### 1. `IMUL`（Signed Multiply）：数组偏移计算的常客

x86-64 的有符号乘法指令 `IMUL` 共有三种形式，在局部数组与编译器生成代码中最常见的是 **2 操作数** 与 **3 操作数** 形式：

| 形式 | Intel 语法示例 | 语义 | 对标志位的影响 |
| :--- | :--- | :--- | :--- |
| **1 操作数** | `imul r/m32` | `EDX:EAX = EAX × r/m32`（结果占双倍宽度） | 若结果高半部非低半部的符号扩展，则 `CF=1, OF=1`，否则 `CF=0, OF=0` |
| **2 操作数** | `imul eax, DWORD PTR [rbp-0x30]` | `eax = eax × [rbp-0x30]`（结果截断为同宽） | 若截断丢失有效符号位则 `CF=1, OF=1`，否则 `0`；`SF/ZF/AF/PF` 未定义 |
| **3 操作数** | `imul rax, rdx, 0x2` 或 `imul rax, rax, 0xc` | `IMUL r64, r/m64, imm8/imm32`：第二操作数须为寄存器或内存，乘以立即数后存入目的寄存器 | 同 2 操作数形式 |

为什么 `ArrayLocalVariable.c` 会特意引入 `IMUL`？
- **在动态步长或非 2 的幂次元素大小（如 12 字节结构体数组）场景下**：SIB 寻址的 `Scale` 只能是 `1/2/4/8`，算不了 `idx * 12` 或 `idx * stride`，编译器必须先用 `imul` 算出字节偏移，再加到数组基址上。
- **在 Windows MSVC `/Od`（零优化调试模式）下**：MSVC 甚至连 `b[1]`、`b[4]` 这种常量下标，都经常死板地按步长公式先生成两步指令序列 **`mov eax, 2; imul rax, rax, 1`**（计算 `sizeof(short) * 1`）和 **`mov eax, 2; imul rax, rax, 4`**（计算 `sizeof(short) * 4`），再把结果放进 `[rsp + rax + disp]` 里去寻址！注意：由于 x86-64 三操作数 `IMUL` 的编码格式为 `IMUL r64, r/m64, imm8/imm32`，第二操作数必须是寄存器或内存（`r/m`）、不能同时写两个立即数，所以编译器必须先用 `mov eax, 2` 把元素宽度 `2` 载入 `EAX/RAX`（32 位写入自动清零高 32 位），再执行 `imul rax, rax, 下标`。认识这一惯用套路后，下一课读到这类指令你就会会心一笑。

### 2. `MOVZX` vs `MOVSX` / `MOVSXD` / `CDQE`：小宽度向大宽度的精准扩张

当 C 代码把一个 16 位 `short` 或 8 位 `char` 放进 32 位/64 位寄存器参与运算或寻址时，**绝不能简单覆盖低位了事**（否则高位全是脏数据），必须使用专门的宽度扩展传送指令：

- **`MOVZX dest, src`（Move with Zero-Extension）**：复制 `src` 到 `dest` 的低位，**所有高位一律补 `0`**。专门对应**无符号整数**（`unsigned char`、`unsigned short`）的扩展，或安全地把 16 位原始位模式搬进 32 位寄存器（顺带利用 32 位隐式清零把高 32 位也抹为 `0`）。
- **`MOVSX dest, src`（Move with Sign-Extension）**：复制 `src` 到 `dest` 的低位，**所有高位全部复制 `src` 的最高位（符号位 MSB）**。专门对应**有符号整数**（`signed char`、`short`）的扩展，确保负数在变宽后补码数值保持完全不变。
- **`MOVSXD r64, r/m32`**：专门用于把 **32 位**有符号整数（如 C 语言的 `int` 数组下标）符号扩展到 **64 位**寄存器（例如 `movsxd rdx, eax`）。注意 `MOVSX` 指令本身只处理 8→16/32/64 和 16→32/64，**32→64 的符号扩展必须用 `MOVSXD`**！
- **`CDQE`（Convert Doubleword to Quadword Extended）**：`movsxd rax, eax` 的 2 字节精简特化版（机器码 `48 98`），隐式把 `EAX` 符号扩展到 `RAX`。凡是用 `int i` 做数组下标的 x86-64 代码，你几乎每 5 行就会遇见一次 `cdqe`！

用同一组 16 位比特 `0xd00d`（最高位为 `1`，无符号=`53261`，有符号=`-12275`）对比执行前后的寄存器变化，一眼看清差异（所有扩展传送指令均**不影响任何 `RFLAGS` 标志位**）：

```text
内存中的 16 位源数据:  WORD PTR [rbp-0x24] = 0xd00d  (二进制: 1101_0000_0000_1101, 符号位 MSB = 1)
初始状态假设:          RAX = 0x1122334455667788

1) 执行零扩展:  movzx eax, WORD PTR [rbp-0x24]
   结果 EAX = 0x0000d00d  (+53261)
   结果 RAX = 0x000000000000d00d  (32 位写入触发隐式高 32 位清零！)
   └─ 比特填充: [ 0000...0000 | 0000 0000 0000 0000 | 1101 0000 0000 1101 ]

2) 执行符号扩展 (16->32): movsx eax, WORD PTR [rbp-0x24]
   结果 EAX = 0xffffd00d  (-12275 的 32 位补码)
   结果 RAX = 0x00000000ffffd00d  (注意: 写 EAX 清零高 32 位，所以作为 32 位是负数!)
   └─ 比特填充: [ 0000...0000 | 1111 1111 1111 1111 | 1101 0000 0000 1101 ]

3) 再执行 32->64 符号扩展: cdqe  (等价于 movsxd rax, eax)
   结果 RAX = 0xffffffffffffd00d  (-12275 的 64 位补码!)
   └─ 比特填充: [ 1111...1111 | 1111 1111 1111 1111 | 1101 0000 0000 1101 ]

4) 一步到位 (16->64 符号扩展): movsx rax, ax
   结果 RAX = 0xffffffffffffd00d  (-12275 的 64 位补码!)
```

> [!TIP]
> **逆向视角衔接：反汇编里没有变量类型名，`MOVSX`/`MOVZX` 就是你的“类型显影液”**
> 编译成机器码后，`short` 与 `unsigned short` 在内存里都是冷冰冰的 2 个字节。但逆向工程师和 Ghidra/Hex-Rays 反编译器正是靠观察读取它时用了哪条指令来恢复 C 源码类型的：
> - 看到 `movsx eax, WORD PTR [rbp-0x24]` → 原变量必是有符号 `short`（`int16_t`）；
> - 看到 `movzx eax, WORD PTR [rbp-0x28]` → 原变量大概率是无符号 `unsigned short`（`uint16_t`），或是紧接着只取低 16 位使用的中转加载；
> - 看到 `cdqe` / `movsxd` 紧跟在加载 `DWORD` 之后并马上作为 `[base + rax*scale + disp]` 的下标 → 原变量必是 `int` 类型的数组索引！

### 3. `LEA`（Load Effective Address）与 `MOV` 的本质界限

虽然 `LEA` 的语法长得极像 `MOV`，都带着方括号 `[...]`，但两者干的事情天差地别：

```nasm
mov rax, QWORD PTR [rbp - 0x18]   ; 解引用！去内存地址 (rbp - 0x18) 处“取出里面存放的 8 字节数据”放入 rax
lea rax, [rbp - 0x18]             ; 不访存！只计算算术值 (rbp - 0x18) 本身，把“这个地址数字”放入 rax
```

`LEA` 对应 C 语言里的取地址符 **`&`**（例如 `short *p = &arr[0];`），但编译器很快发现了一个“白嫖硬件算术单元”的妙招：因为 `LEA` 内置了 `Base + Index*Scale + Disp` 地址生成器且**完全不修改 `RFLAGS` 标志位**，编译器常拿它做单条指令的多步算术，例如 `lea ecx, [rdx + rax*1]`（等价于 `ecx = edx + eax`）、`lea eax, [rdi + rdi*2]`（等价于 `eax = edi * 3`）！千万别看到 `LEA` 就以为它一定在算指针，它也可能是乘法或加法优化。

---

## 五、动手实验：本地编译实测 `IMUL`/`MOVSX`/`MOVZX`/SIB 寻址与 ABI 对照

为了让你不依赖原视频截图也能亲手看到本课全部核心指令的真实机器码与运行结果，我们编写一段精炼、完整的 C 实验程序 `imul_ext_demo.c`，一口气触发 **`IMUL`、`CDQE`、SIB 寻址、`MOVSX`、`MOVZX`、`MOVSXD`** 六大核心指令。

### 1. 实验 C 源码（完整可复现）

将以下代码保存为 `/tmp/imul_ext_demo.c`：

```c
#include <stdio.h>

/*
 * 演示混合宽度类型、动态数组下标寻址与步长乘法的教学函数
 * Linux System V AMD64 参数寄存器映射:
 *   s_val  -> EDI (低 16 位 DI)
 *   u_val  -> ESI (低 16 位 SI)
 *   idx    -> EDX
 *   stride -> ECX
 */
long long inspect_ops(short s_val, unsigned short u_val, int idx, int stride) {
    short arr[6];                          // 12 字节局部数组 (6 × 2B)
    int offset = idx * stride;             // 触发 2 操作数 IMUL
    arr[idx] = s_val;                      // 触发 CDQE + SIB 寻址 [rbp+rax*2-0x18]
    int a = (int)s_val;                    // 触发 MOVSX (16->32 有符号扩展)
    unsigned int b = (unsigned int)u_val;  // 触发 MOVZX (16->32 零扩展)
    return (long long)a + (long long)b + (long long)offset + arr[idx];
}

int main(void) {
    // 刻意传入完全相同的 16 位十六进制位模式 0xd00d:
    //   作为 signed short   = -12275
    //   作为 unsigned short = +53261
    // 理论结果: -12275 + 53261 + (2 * 12) + (-12275) = 28735 (0x703f)
    long long r = inspect_ops((short)0xd00d, (unsigned short)0xd00d, 2, 12);
    printf("inspect_ops = %lld (0x%llx)\n", r, (unsigned long long)r);
    return 0;
}
```

### 2. 编译、运行与 `objdump` 反汇编（Ubuntu GCC 13.3.0 实测）

```bash
gcc -O0 -fno-stack-protector -mno-red-zone -g /tmp/imul_ext_demo.c -o /tmp/imul_ext_demo
/tmp/imul_ext_demo
objdump -d -M intel --disassemble=inspect_ops /tmp/imul_ext_demo
```

**实际运行输出**：

```text
inspect_ops = 28735 (0x703f)
```

**实测反汇编输出（附逐行中文注释）**：

```nasm
0000000000001149 <inspect_ops>:
    1149:  endbr64                              ; Intel CET 间接跳转安全着陆点（现代 Linux GCC 默认生成）
    114d:  push   rbp                           ; [序言] 保存调用者的栈帧基址 RBP
    114e:  mov    rbp,rsp                       ; [序言] 建立本函数的新栈帧基址 RBP = RSP
    1151:  sub    rsp,0x30                      ; [序言] 在栈上开辟 48 字节（16 字节对齐）存放局部变量与参数副本

    ; --- 将 System V AMD64 传入的 4 个寄存器参数落栈保存（-O0 调试模式特征）---
    1155:  mov    eax,esi                       ; 暂存第 2 参数 u_val (ESI) 到 EAX
    1157:  mov    DWORD PTR [rbp-0x2c],edx      ; 第 3 参数 idx (EDX) 存入 [rbp-0x2c]
    115a:  mov    DWORD PTR [rbp-0x30],ecx      ; 第 4 参数 stride (ECX) 存入 [rbp-0x30]
    115d:  mov    edx,edi                       ; 暂存第 1 参数 s_val (EDI) 到 EDX
    115f:  mov    WORD PTR [rbp-0x24],dx        ; 保存 16 位有符号参数 s_val 到 [rbp-0x24]
    1163:  mov    WORD PTR [rbp-0x28],ax        ; 保存 16 位无符号参数 u_val 到 [rbp-0x28]

    ; --- C 源码: int offset = idx * stride; ---
    1167:  mov    eax,DWORD PTR [rbp-0x2c]      ; EAX = idx (2)
    116a:  imul   eax,DWORD PTR [rbp-0x30]      ; ★ 2 操作数 IMUL: EAX = 2 * 12 = 24 (0x18)
    116e:  mov    DWORD PTR [rbp-0x4],eax       ; offset 存入 [rbp-0x4]

    ; --- C 源码: arr[idx] = s_val; ---
    1171:  mov    eax,DWORD PTR [rbp-0x2c]      ; EAX = idx (32 位有符号整数 2)
    1174:  cdqe                                 ; ★ CDQE: 将 EAX 符号扩展为 64 位 RAX = 0x2，准备做 64 位地址索引
    1176:  movzx  edx,WORD PTR [rbp-0x24]       ; 将 s_val (0xd00d) 零扩展读入 EDX = 0x0000d00d（只为安全装载 DX）
    117a:  mov    WORD PTR [rbp+rax*2-0x18],dx  ; ★ SIB 寻址！arr[0] 在 rbp-0x18，Scale=2，写入 arr[2] = 0xd00d

    ; --- C 源码: int a = (int)s_val; ---
    117f:  movsx  eax,WORD PTR [rbp-0x24]       ; ★ MOVSX (16->32): 0xd00d 符号扩展为 0xffffd00d (-12275)！
    1183:  mov    DWORD PTR [rbp-0x8],eax       ; 局部变量 a 存入 [rbp-0x8]

    ; --- C 源码: unsigned int b = (unsigned int)u_val; ---
    1186:  movzx  eax,WORD PTR [rbp-0x28]       ; ★ MOVZX (16->32): 0xd00d 零扩展为 0x0000d00d (+53261)！
    118a:  mov    DWORD PTR [rbp-0xc],eax       ; 局部变量 b 存入 [rbp-0xc]

    ; --- C 源码: return (long long)a + (long long)b + (long long)offset + arr[idx]; ---
    118d:  mov    eax,DWORD PTR [rbp-0x8]       ; EAX = a (0xffffd00d)
    1190:  movsxd rdx,eax                       ; ★ MOVSXD (32->64): RDX = 0xffffffffffffd00d (-12275)
    1193:  mov    eax,DWORD PTR [rbp-0xc]       ; EAX = b (0x0000d00d)，32 位写自动把高 32 位清零 -> RAX = +53261!
    1196:  add    rdx,rax                       ; RDX = -12275 + 53261 = +40986 (0xa01a)
    1199:  mov    eax,DWORD PTR [rbp-0x4]       ; EAX = offset (24)
    119c:  cdqe                                 ; RAX = +24 (64 位)
    119e:  add    rdx,rax                       ; RDX = 40986 + 24 = +41010 (0xa032)
    11a1:  mov    eax,DWORD PTR [rbp-0x2c]      ; EAX = idx (2)
    11a4:  cdqe                                 ; RAX = 2
    11a6:  movzx  eax,WORD PTR [rbp+rax*2-0x18] ; 从 SIB 地址读取 arr[2] 到 EAX 低 16 位 (AX = 0xd00d)
    11ab:  movsx  rax,ax                        ; ★ MOVSX (16->64): AX 符号扩展为 RAX = 0xffffffffffffd00d (-12275)
    11af:  add    rax,rdx                       ; RAX = -12275 + 41010 = 28735 (0x703f) -> 返回值放入 RAX!
    11b2:  leave                                ; [尾声] 等价于 mov rsp, rbp; pop rbp
    11b3:  ret                                  ; 返回调用者
```

请停下来重点欣赏第 `1193` 行的精妙细节！为了把 `unsigned int b` 转为 `long long`，GCC 根本不需要一条虚构的 `movzxd` 指令——它只执行了 **`mov eax, DWORD PTR [rbp-0xc]`**，借助 x86-64 的**32 位隐式零扩展铁律**，瞬间免费得到了 64 位无符号值 `RAX = 0x000000000000d00d`！而旁边的第 `1190` 行因为 `a` 是有符号 `int`，就必须显式用 **`movsxd rdx, eax`** 把符号位铺满高 32 位。

### 3. 调用约定与栈帧差异速览：Windows x64（OST2 原课） vs Linux System V AMD64

OST2 Arch1001 原视频主要在 Windows Visual Studio（MSVC）环境中演示，而很多逆向学习者在 Linux GCC 下复现实验。下表帮你把两套 ABI 的核心差异一次对齐，防止看反汇编时一头雾水：

| 对比维度 | Windows x64 ABI（MSVC，OST2 原视频环境） | System V AMD64 ABI（Linux GCC / Clang） |
| :--- | :--- | :--- |
| **前 4/6 个整数参数寄存器** | `RCX`, `RDX`, `R8`, `R9`（前 4 个） | `RDI`, `RSI`, `RDX`, `RCX`, `R8`, `R9`（前 6 个） |
| **返回值寄存器** | `RAX`（64 位）/ `EAX`（32 位）/ `AX`（16 位） | 相同（`RAX` / `EAX` / `AX`） |
| **Shadow Space（影子空间）** | **强制要求**：调用者必须在栈上预留 32 字节（`0x20`）给被调函数存放 `RCX/RDX/R8/R9` | **无此要求**（被调函数直接用自己的栈帧槽位保存参数） |
| **Red Zone（红区）** | **无 Red Zone**（任何时候都不能读写 `RSP` 以下的内存，因此总要 `sub rsp, N`） | **有 128 字节 Red Zone**（叶子函数可直接使用 `[rsp-128 .. rsp-1]` 而不执行 `sub rsp`） |
| **局部变量寻址基准** | MSVC x64 默认省略帧指针，多用 `[rsp + 偏移]` 正偏移寻址 | GCC `-O0` 默认保留 `RBP`，多用 `[rbp - 偏移]` 负偏移寻址 |

> [!WARNING]
> **避坑指南：为什么本实验编译加了 `-fno-stack-protector -mno-red-zone`？**
> - 现代 Ubuntu GCC 默认开启栈金丝雀保护（Stack Canary），一旦函数里有局部数组（如 `short arr[6]`），GCC 会在栈上插入 `mov rax, QWORD PTR fs:0x28` 与退出前的 `__stack_chk_fail` 校验代码。初学者前期加上 `-fno-stack-protector` 可以先聚焦纯粹的数组寻址逻辑（后续阶段会专门剖析 Canary 的绕过与防御原理）。
> - 加上 `-mno-red-zone` 则会让叶子函数也像 Windows x64 一样显式生成 `sub rsp, 0x...`，方便画出清晰的栈帧边界。第 18 课我们将同时对比开启与关闭 Red Zone 的真实反汇编差异！

### 4. 下节预告：`ArrayLocalVariable.c` 实验前瞻

带着本课学到的全部武器，先看一眼我们将在第 18 课逐行解剖的经典 `ArrayLocalVariable.c` 核心逻辑（来源：OST2 Arch1001 局部数组经典实验结构）：

```c
short main() {
    int a;
    short b[6];
    long long c;

    a = 0x100d;
    c = 0xd00d;
    b[1] = (short)a;
    b[4] = b[1] + (short)c;
    return b[4];
}
```

进入第 18 课前，请你先自己猜一猜这三个关键问题：
1. C 代码按 `a` → `b[6]` → `c` 的顺序声明变量，编译后它们在栈上真的按这个顺序排列吗？中间会不会冒出“凭空多出来”的填充字节（Padding）？
2. `b[0]` 到 `b[5]` 在栈上是从**高地址向低地址**长，还是从**低地址向高地址**长？如果越界写了 `b[6]` 或 `b[7]`，会撞上谁？
3. `0x100d + 0xd00d = 0xe01a` 作为 `short` 返回时，它对应的有符号十进制数是多少？编译器在 `-O0` 与 `-O2` 下分别会怎么处理它？

所有谜底，将在下一课通过真实反汇编与 GDB 单步快照逐一揭晓！

---

## 课后动手小练习

### 练习 1：SIB 寻址公式心算与语法互译

已知当前寄存器状态为 `RBP = 0x7fffffffd400`，`RCX = 0x0000000000000003`，有一条 Intel 语法指令：

```nasm
mov eax, DWORD PTR [rbp + rcx*4 - 0x20]
```

请回答：
1. 这条指令实际访问的内存字节起始地址和结束地址是多少（共读取多少字节）？
2. 推断该局部数组的元素类型和被访问元素的下标。
3. 请将这条指令准确改写为 GNU **AT&T 语法**。

<details><summary>点击查看参考答案与解析</summary>

1. **实际内存地址范围**：
   - 代入有效地址公式：`Effective Address = RBP + RCX * 4 - 0x20`
   - `= 0x7fffffffd400 + (3 × 4) - 0x20`
   - `= 0x7fffffffd400 + 0x0c - 0x20`
   - `= 0x7fffffffd400 - 0x14`
   - `= 0x7fffffffd3ec`
   - 因为修饰符是 `DWORD PTR` 且目标寄存器是 32 位 `eax`，指令共读取 **4 字节**，地址范围是 `0x7fffffffd3ec` ～ `0x7fffffffd3ef`（并且写入 `eax` 后，硬件会自动将 `RAX` 的高 32 位清零）。

2. **数组类型与下标推断**：
   - 比例因子 `Scale = 4`，对应 4 字节元素，通常是 32 位 `int` 或 `unsigned int`（若是浮点指令则可能是 `float`）。
   - 数组首元素 `arr[0]` 位于 `[rbp - 0x20]`，下标寄存器 `RCX = 3`，因此访问的是 **`arr[3]`**。

3. **AT&T 语法写法**：
   ```gas
   movl -0x20(%rbp,%rcx,4), %eax
   ```
   要点：源操作数在前、目的 `%eax` 在后；32 位后缀为 `l`；内存写成 `disp(base,index,scale)` 格式。

</details>

---

### 练习 2：寄存器高位清零与 `MOVSX` / `MOVZX` 实战追踪

假设初始时 `RAX = 0x123456789abcdef0`，栈地址 `[rbp-0x2]` 处存放着 2 字节小端数据 `85 ff`（即 `short` 值 `0xff85`）。请分别写出以下 4 条**相互独立**的指令执行后，`RAX` 的完整 64 位十六进制值：

1. `mov ax, WORD PTR [rbp-0x2]`
2. `movzx eax, WORD PTR [rbp-0x2]`
3. `movsx eax, WORD PTR [rbp-0x2]`
4. `movsx rax, WORD PTR [rbp-0x2]`

<details><summary>点击查看参考答案与解析</summary>

首先根据小端序还原内存中的 16 位值：低地址字节 `0x85` 为低 8 位，高地址字节 `0xff` 为高 8 位，因此 16 位整数为 **`0xff85`**（二进制 `1111_1111_1000_0101`，符号位 MSB = `1`，有符号值 = `-123`）。

1. **`mov ax, WORD PTR [rbp-0x2]`**：
   - `RAX = 0x123456789abcff85`
   - 解析：16 位部分寄存器写入**绝不清零高 48 位**，高 48 位保持原值 `0x123456789abc`！

2. **`movzx eax, WORD PTR [rbp-0x2]`**：
   - `RAX = 0x000000000000ff85`
   - 解析：`movzx` 先将 16 位 `0xff85` 零扩展为 32 位 `eax = 0x0000ff85`，同时向 32 位寄存器写入触发硬件隐式零扩展，把高 32 位全部清零。

3. **`movsx eax, WORD PTR [rbp-0x2]`**：
   - `RAX = 0x00000000ffffff85`
   - 解析：`movsx` 将 `0xff85` 符号扩展为 32 位 `eax = 0xffffff85`（`-123` 的 32 位补码），但因为目标操作数是 **32 位 `eax`**，高 32 位仍然被硬件清零！若后续要拿它做 64 位运算，还需再补一条 `cdqe`。

4. **`movsx rax, WORD PTR [rbp-0x2]`**：
   - `RAX = 0xffffffffffffff85`
   - 解析：目标操作数是 64 位 `rax`，直接把符号位 `1` 填满全部高 48 位，得到 `-123` 的 64 位补码。

</details>

---

### 练习 3：看穿 `LEA` 的“算术伪装”

在分析一个被优化过的二进制文件时，你在函数里看到如下三条连续指令（假设入口参数 `EDI = 10`，且没有发生内存异常）：

```nasm
movsxd rax, edi
lea    rax, [rax + rax*4]
lea    rax, [rax*2 + 0x7]
```

请问：
1. 这段汇编是否访问了内存地址 `10 + 10*4`？为什么？
2. 执行完这三条指令后，`RAX` 的值是多少？请把它还原成一行等价的 C 表达式！

<details><summary>点击查看参考答案与解析</summary>

1. **完全没有访问内存！**
   - `LEA`（Load Effective Address）虽然带有方括号 `[...]`，但它**只借用 CPU 的地址计算单元算术求值**，绝不向内存总线发起读写请求。哪怕 `RAX = 10` 是一个绝对非法的低地址，也绝不会触发段错误（Segfault）。

2. **数值与等价 C 表达式**：
   - 第 1 行：`rax = (long long)edi = 10`
   - 第 2 行：`rax = rax + rax * 4 = 5 * rax = 50`
   - 第 3 行：`rax = rax * 2 + 7 = 2 * (5 * x) + 7 = 10 * x + 7 = 107`（十六进制 `0x6b`）
   - 等价 C 表达式：**`return (long long)x * 10 + 7;`**
   - 逆向启发：编译器经常把乘以小常数（如 `3`、`5`、`9`、`10`）用一两条低延迟的 `LEA` 替代 `IMUL`！

</details>

<!-- NEXT_STEP_NAV_START -->
---

> ⬅️ 上一课：[局部变量谜团终极收官：栈帧拆解公式、栈残留机制、优化与栈保护](./16-local-variables-mystery-listery-3-solved-part-4-architectu.md) ｜ 📖 [本课目录](./README.md) ｜ ➡️ 下一课：[ArrayLocalVariable.c 逐行反汇编详解](./18-local-variables-arraylocalvariable-c-explanation-architect.md)
