# 第 19 课：结构体局部变量导入与内存布局预测（Local Variables: StructLocalVariable.c Intro）

> 📍 **当前位置**：[首页](../../README.md) › [🧭 通关向导](../../LEARNING-PATH.md) › [阶段 2](../README.md) › [2.1 x86-64 汇编主课（OST2 Arch1001）](./README.md) › 第 19 / 69 课

> | 项目 | 内容 |
> | :--- | :--- |
> | **所属阶段** | [阶段 2：汇编入门（x86-64 主线 & ARM 选修）](../README.md) |
> | **所属课程** | [2.1 x86-64 汇编主课 — OST2 Architecture 1001](./README.md)（第 19 / 69 课） |
> | **原视频 / 课程直达** | [YouTube 第 19 课原视频](https://www.youtube.com/watch?v=pUKOXw98v1g&list=PLUFkSN0XLZ-m9B0DhHjkXd8foIMuZO1Gd&index=19) ｜ [OST2 官网课程主页](https://ost2.fyi/Arch1001) |
> | **时长 / 章节范围** | `0:48`（Local Variables 局部变量模块 — `StructLocalVariable.c` 导学篇） |
> | **前置知识** | 第 3–8 课（x86-64 通用寄存器与栈操作 `push/pop/sub/add/mov`）、第 11–18 课（`SingleLocalVariable.c` 单局部变量与 `ArrayLocalVariable.c` 局部数组）、阶段 1 C 语言 `struct` 与 `sizeof` 基础 |
> | **资料溯源与严谨度** | 基于本集原视频元数据与对应核心逆向技术原理编写，原样本逐帧细节与偏移请对照原视频；本文围绕 OST2 经典 `StructLocalVariable.c` 教学范式展开，所有 C 验证代码与输出均在 Linux x86-64 GCC 13 环境下实测验证，并同步对照说明原课 Windows MSVC x64 (`/Od`) 风格差异。 |

---

## 本节学习目标

完成本课学习并亲手完成布局预测与编译准备后，你应当能够做到：

1. **建立“结构体即扁平连续字节块”的底层认知**：理解 C 语言 `struct` 在编译后会擦除类型名与成员名，在栈帧中还原为一段连续的原始字节区域，成员访问全部退化为“基址 + 固定偏移 + 访问宽度”。
2. **精通自然对齐（Natural Alignment）与填充字节（Padding）法则**：能够仅凭 C 结构体定义，徒手推算出每个成员的精确字节偏移（`offsetof`）、内部填充间隙、尾部填充与总大小（`sizeof`）。
3. **准确分析 `StructLocalVariable.c` 中的整数宽度、隐式截断与符号语义**：能预判 `int` → `short` 截断、`short + long long` 运算结果 `0xe01a` 在有符号 16 位视角下的真实数值，以及 Windows x64（LLP64）与 Linux x86-64（LP64）的数据类型宽度差异。
4. **搭好双平台反汇编实验环境并完成前置预测**：熟悉如何在 Linux（GCC + `objdump -M intel` + GDB）与 Windows（Visual Studio `/Od`）下编译与观察结构体局部变量，能对照 Intel 语法与 AT&T 语法识别 `BYTE/WORD/DWORD/QWORD PTR` 内存访问宽度，为第 20 课逐行拆解汇编做好准备。

---

## 核心英文术语对照表

| 英文术语 | 中文含义 | 本课核心理解 |
| :--- | :--- | :--- |
| **Structure (`struct`)** | 结构体 | C 语言中把多个**不同类型**变量打包成同一逻辑对象的复合数据类型 |
| **Aggregate / Composite Type** | 聚合 / 复合类型 | 与标量（`int`/`short`）相对，由多个子字段组合而成的数组或结构体 |
| **Member / Field** | 成员 / 字段 | 结构体内部的单个命名变量（如 `foo.a`、`foo.b`、`foo.c`） |
| **Member Offset (`offsetof`)** | 成员偏移量 | 某个成员的起始地址相对于结构体首地址的字节距离，在编译期即固定为常量 |
| **Natural Alignment** | 自然对齐 | 宽度为 $N$ 字节的基本类型通常被放置在地址为 $N$ 的整数倍处，以提升 CPU 访存效率 |
| **Structure Padding** | 结构体填充字节 | 编译器为满足自然对齐要求，在成员之间或结构体末尾自动插入的未命名空白字节 |
| **Tail Padding** | 尾部填充 | 加在结构体最后一个成员之后的填充字节，确保结构体总大小是最大对齐值的整数倍 |
| **Data Truncation** | 数据截断 | 将较宽整数（如 32 位 `int`）写入较窄类型（如 16 位 `short`）时直接丢弃高位字节 |
| **Memory Operand Size Prefix** | 内存操作数宽度前缀 | Intel 语法中的 `BYTE/WORD/DWORD/QWORD PTR`，显式指明指令读写 1/2/4/8 字节内存 |
| **Little-Endian** | 小端序 | x86-64 架构的字节序规则：数据的最低有效字节（LSB）存放在最低内存地址处 |
| **LP64 / LLP64 Data Model** | 64 位数据宽度模型 | Linux x86-64 采用 LP64（`long` 为 8 字节），Windows x64 采用 LLP64（`long` 仍为 4 字节） |
| **Red Zone** | 红区 | System V AMD64 ABI（Linux）规定 `RSP` 下方 128 字节可供叶子函数免调 `RSP` 直接使用；Windows x64 无此区域 |

---

## 一、从数组到结构体：异构复合数据的底层本质

在前面的课程中，我们已经循序渐进地观察了函数栈帧里两类局部变量：

- **第 11–12 课（`SingleLocalVariable.c`）**：单个标量局部变量（例如一个 `int`）。编译器只需在栈上预留一小块槽位，用单个偏移如 `[rbp-0x4]` 读写即可。
- **第 17–18 课（`ArrayLocalVariable.c`）**：局部数组（例如 `short b[6]`）。所有元素类型完全相同，因此任意下标 `i` 的地址都能用统一线性公式 $\text{Base} + i \times \text{sizeof}(T)$ 计算，在汇编里往往体现为比例变址寻址（SIB，`[base + index*scale + disp]`）。

到了本课（第 19 课），OST2 Architecture 1001 引入了第三类也是现实世界中最核心的局部变量形态——**结构体局部变量（`StructLocalVariable.c`）**。

如果说数组是一排**规格完全一致的储物柜**，那么结构体就是一个**定制分格的工具箱**：第一个格放 4 字节的 `int`，第二个格放连续 6 个 2 字节的 `short` 数组，第三个格放 8 字节的 `long long`。然而，**CPU 硬件并不知道什么是 `struct`，也不知道什么是 `foo.a` 或 `foo.c`**。在编译阶段，编译器会把所有高级类型语义完全压扁成一块连续的栈内存；而在逆向工程中，我们要做的恰好是这个过程的逆运算：

```mermaid
flowchart LR
    A["C 源码定义 struct 成员与类型"] --> B["编译器按对齐规则计算偏移与填充"]
    B --> C["在栈帧中分配一段连续字节块"]
    C --> D["生成固定偏移与宽度的汇编指令"]
    D --> E["逆向分析收集基址偏移与访问宽度"]
    E --> F["在 IDA 或 Ghidra 中重建结构体原型"]
```

### 本课核心源码：`StructLocalVariable.c`

在 OST2 Architecture 1001 的局部变量模块中，`StructLocalVariable.c` 是一份极其精炼却五脏俱全的经典教学代码——它刻意把标量成员、内嵌数组成员、多种位宽（32 位 / 16 位 / 64 位）、显眼的十六进制魔数（`0x100d`、`0xd00d`）以及跨宽度赋值与加法全都浓缩在短短十余行 C 代码中：

```c
// StructLocalVariable.c — OST2 Arch1001 结构体局部变量经典教学范式
typedef struct mystruct {
    int a;          // 成员 a：32 位有符号整数（4 字节）
    short b[6];     // 成员 b：含 6 个 16 位有符号整数的内嵌数组（6 * 2 = 12 字节）
    long long c;    // 成员 c：64 位有符号整数（8 字节）
} mystruct_t;

short main(void) {
    mystruct_t foo;                 // 在当前函数栈帧上分配局部结构体变量 foo（未初始化！）

    foo.a = 0x100d;                 // 向 4 字节成员 a 写入常量 0x0000100d（十进制 4109）
    foo.c = 0xd00d;                 // 向 8 字节成员 c 写入常量 0x000000000000d00d（十进制 53261）
    foo.b[1] = foo.a;               // 读取 int 型 foo.a，隐式截断为 16 位 short 写入数组元素 b[1]
    foo.b[4] = foo.b[1] + foo.c;    // 16 位 b[1] 与 64 位 c 相加，低 16 位写入数组元素 b[4]

    return foo.b[4];                // 以 16 位 short 类型返回 foo.b[4]（通过 AX 寄存器传回）
}
```

> [!TIP]
> **逆向视角衔接：为什么教材偏爱 `0x100d`、`0xd00d` 这类十六进制魔数？**
> 在初学者分析反汇编与内存转储（Memory Dump）时，普通数字如 `1`、`2`、`10` 极易与栈上残留数据、循环计数器或指令偏移混淆。像 `0x100d`（leetspeak "lood"）、`0xd00d`（"dood"）这样高/低字节特征鲜明的常量，在小端序内存窗口里会立刻以 `0d 10 00 00` 和 `0d d0 00 00 00 00 00 00` 的形式“发光”，让你一眼锁定结构体每个字段落在栈上的确切字节边界。实战逆向网络协议或文件格式时，我们同样靠寻找魔数（Magic Bytes，如 `MZ`、`7f 45 4c 46`、`50 4b 03 04`）来定位结构体起始偏移。

---

## 二、数据对齐与结构体填充规则：徒手预测内存偏移

在打开反汇编器之前，一名合格的逆向工程师必须先养成**“先手算预测，再对照验证”**的习惯。要准确预测 `foo` 在栈上占多少字节、每个成员距离 `&foo` 有多远，必须掌握 x86-64 ABI（无论是 Windows x64 还是 Linux System V AMD64）共同遵守的三条**自然对齐与填充法则**：

### 1. 结构体内存排布三大黄金法则

1. **成员自然对齐法则（Member Alignment）**：每个标量成员的起始偏移量（`offset`）必须是其自身对齐要求（通常等于 `sizeof(member)`，最大不超过编译器默认对齐上限，一般为 8 字节）的整数倍。如果当前累计偏移不满足条件，编译器就在前面插入若干**内部填充字节（Inner Padding）**，直到对齐为止。
2. **内嵌数组对齐法则（Embedded Array Alignment）**：对于数组成员 `T arr[N]`，它的对齐要求等于**单个元素类型 `T` 的对齐要求**（而不是整个数组总长度），并且所有 `N` 个元素紧密连续排列，元素之间不额外插缝。
3. **尾部填充与总大小法则（Tail Padding & Total Size）**：整个结构体的总对齐要求等于**所有成员中最大的对齐值** $A_{\max}$；结构体的总大小 `sizeof(struct)` 必须是 $A_{\max}$ 的整数倍。如果最后一个成员结束时未达到 $A_{\max}$ 的倍数，编译器会在结构体末尾追加**尾部填充字节（Tail Padding）**——这样即使定义了结构体数组 `mystruct_t arr[10]`，后续每个元素 `arr[1]`、`arr[2]` 的内部成员也依然全部保持自然对齐！

### 2. 徒手推演 `mystruct_t` 的字节布局

按上述三条法则，逐个摆放 `mystruct_t` 的三个成员：

| 成员 | 类型 | 单个元素大小 | 对齐要求 | 放置前累计偏移 | 需要填充？ | 实际起始偏移 | 占据字节区间（闭区间） |
| :--- | :--- | :---: | :---: | :---: | :---: | :---: | :---: |
| `a` | `int` | 4 B | 4 B | `+0x00` (0) | 否（0 是 4 的倍数） | **`+0x00`** | `+0x00` ~ `+0x03`（4 B） |
| `b[6]` | `short[6]` | 2 B（共 12 B） | 2 B | `+0x04` (4) | 否（4 是 2 的倍数） | **`+0x04`** | `+0x04` ~ `+0x0f`（12 B） |
| `c` | `long long` | 8 B | 8 B | `+0x10` (16) | 否（16 刚好是 8 的倍数！） | **`+0x10`** | `+0x10` ~ `+0x17`（8 B） |
| **总计** | `mystruct_t` | — | $A_{\max}=8$ | `+0x18` (24) | 否（24 是 8 的倍数） | **`sizeof = 24` (`0x18`)** | `+0x00` ~ `+0x17` |

下面用精确对齐的 ASCII 内存图展示 `mystruct_t foo` 的 24 字节内部排布（地址从左向右、从上向下递增，每行 8 字节）：

```text
相对偏移   +0x00   +0x01   +0x02   +0x03   +0x04   +0x05   +0x06   +0x07
         +-------+-------+-------+-------+-------+-------+-------+-------+
第 0 行  |          foo.a (int)          |   foo.b[0]    |   foo.b[1]    |
         |         4 字节 (DWORD)        |  2 B (WORD)   |  2 B (WORD)   |
         +-------+-------+-------+-------+-------+-------+-------+-------+

相对偏移   +0x08   +0x09   +0x0a   +0x0b   +0x0c   +0x0d   +0x0e   +0x0f
         +-------+-------+-------+-------+-------+-------+-------+-------+
第 1 行  |   foo.b[2]    |   foo.b[3]    |   foo.b[4]    |   foo.b[5]    |
         |  2 B (WORD)   |  2 B (WORD)   |  2 B (WORD)   |  2 B (WORD)   |
         +-------+-------+-------+-------+-------+-------+-------+-------+

相对偏移   +0x10   +0x11   +0x12   +0x13   +0x14   +0x15   +0x16   +0x17
         +-------+-------+-------+-------+-------+-------+-------+-------+
第 2 行  |                       foo.c (long long)                       |
         |                         8 字节 (QWORD)                        |
         +-------+-------+-------+-------+-------+-------+-------+-------+
```

细心的读者一定已经发现：`foo.b[1]` 位于 `+0x04 + 1*2 = +0x06`，`foo.b[4]` 位于 `+0x04 + 4*2 = +0x0c`！而且 `mystruct_t` 之所以一字节填充都没有，完全是因为 `4 + 12 = 16` **碰巧**把 `foo.c` 推到了 8 字节对齐边界 `+0x10` 上。

### 3. 反例对照：当填充字节（Padding）真正现身时

为了不让 `mystruct_t` 的“零填充巧合”误导你以为结构体永远紧密拼接，我们编写一个小型实测程序 `PaddingDemo.c`，把 `struct_compact_t` 与包含内部填充和尾部填充的另外两个结构体一起放进 GCC 验证：

```c
// PaddingDemo.c — 实测紧凑布局、内部填充与尾部填充的 offsetof / sizeof 差异
#include <stdio.h>
#include <stddef.h>

// 对照组 1：与 StructLocalVariable.c 完全一致，碰巧零填充（24 字节）
typedef struct struct_compact {
    int a;          // +0x00 (4B)
    short b[6];     // +0x04 (12B)
    long long c;    // +0x10 (8B)
} struct_compact_t;

// 对照组 2：插入 1 字节 char 并将数组改为 5 个 short -> 触发两处内部填充（32 字节）
typedef struct struct_padded {
    char tag;       // +0x00 (1B) -> 后接 3 字节填充 (+0x01..+0x03)
    int a;          // +0x04 (4B)
    short b[5];     // +0x08 (10B, 占 +0x08..+0x11) -> 后接 6 字节填充 (+0x12..+0x17)
    long long c;    // +0x18 (8B, 占 +0x18..+0x1f)
} struct_padded_t;

// 对照组 3：大成员在前、小成员在后 -> 触发尾部填充（16 字节）
typedef struct struct_tail {
    long long x;    // +0x00 (8B)
    char flag;      // +0x08 (1B) -> 后接 7 字节尾部填充 (+0x09..+0x0f)
} struct_tail_t;

int main(void) {
    printf("[struct_compact_t] sizeof = %2zu | a:+0x%02zx  b:+0x%02zx  c:+0x%02zx\n",
           sizeof(struct_compact_t),
           offsetof(struct_compact_t, a),
           offsetof(struct_compact_t, b),
           offsetof(struct_compact_t, c));

    printf("[struct_padded_t]  sizeof = %2zu | tag:+0x%02zx  a:+0x%02zx  b:+0x%02zx  c:+0x%02zx\n",
           sizeof(struct_padded_t),
           offsetof(struct_padded_t, tag),
           offsetof(struct_padded_t, a),
           offsetof(struct_padded_t, b),
           offsetof(struct_padded_t, c));

    printf("[struct_tail_t]    sizeof = %2zu | x:+0x%02zx  flag:+0x%02zx\n",
           sizeof(struct_tail_t),
           offsetof(struct_tail_t, x),
           offsetof(struct_tail_t, flag));
    return 0;
}
```

在 Linux x86-64（GCC 13.3）下编译运行：

```bash
gcc -O0 -Wall -Wextra PaddingDemo.c -o padding_demo
./padding_demo
```

实测输出：

```text
[struct_compact_t] sizeof = 24 | a:+0x00  b:+0x04  c:+0x10
[struct_padded_t]  sizeof = 32 | tag:+0x00  a:+0x04  b:+0x08  c:+0x18
[struct_tail_t]    sizeof = 16 | x:+0x00  flag:+0x08
```

再看 `struct_padded_t` 的 32 字节 ASCII 布局图，那些在 C 源码里完全看不见的 `[PAD]` 空洞一目了然：

```text
相对偏移   +0x00   +0x01   +0x02   +0x03   +0x04   +0x05   +0x06   +0x07
         +-------+-------+-------+-------+-------+-------+-------+-------+
第 0 行  |  tag  | [PAD] | [PAD] | [PAD] |            a (int)            |
         |  1 B  | <--- 3 字节填充 ----> |            4 字节             |
         +-------+-------+-------+-------+-------+-------+-------+-------+

相对偏移   +0x08   +0x09   +0x0a   +0x0b   +0x0c   +0x0d   +0x0e   +0x0f
         +-------+-------+-------+-------+-------+-------+-------+-------+
第 1 行  |     b[0]      |     b[1]      |     b[2]      |     b[3]      |
         +-------+-------+-------+-------+-------+-------+-------+-------+

相对偏移   +0x10   +0x11   +0x12   +0x13   +0x14   +0x15   +0x16   +0x17
         +-------+-------+-------+-------+-------+-------+-------+-------+
第 2 行  |     b[4]      | [PAD] | [PAD] | [PAD] | [PAD] | [PAD] | [PAD] |
         |     2 B       | <------------- 6 字节内部填充 --------------> |
         +-------+-------+-------+-------+-------+-------+-------+-------+

相对偏移   +0x18   +0x19   +0x1a   +0x1b   +0x1c   +0x1d   +0x1e   +0x1f
         +-------+-------+-------+-------+-------+-------+-------+-------+
第 3 行  |                         c (long long)                         |
         |                            8 字节                             |
         +-------+-------+-------+-------+-------+-------+-------+-------+
```

> [!TIP]
> **逆向视角衔接：反汇编中的“神秘空白偏移”与内核信息泄漏漏洞**
> 当你在 IDA Pro 或 Ghidra 中看到某函数只访问 `[rbp-0x20]`（1 字节）、`[rbp-0x1c]`（4 字节）、`[rbp-0x18]`（2 字节）和 `[rbp-0x08]`（8 字节），中间跳过 `+0x01..+0x03` 和 `+0x12..+0x17` 从不读写时，这往往不是“程序漏掉了字段”，而是**结构体对齐填充空洞**！在安全漏洞研究中，如果内核驱动在栈上声明一个含 Padding 的局部变量，只逐个字段赋值（不调用 `memset(&s, 0, sizeof(s))`）就直接 `copy_to_user` 发给用户态，填充字节里残留的内核栈指针就会被完整泄出，成为经典的 **Uninitialized Stack Padding Info-Leak（绕过 KASLR）** 漏洞成因。

---

## 三、数据宽度、隐式截断与跨平台 ABI 差异预判

除了空间布局，在进入第 20 课拆解汇编前，我们还要先算清楚 `StructLocalVariable.c` 里**数据的数值演变**，并看清 Windows x64 与 Linux x86-64 之间的关键 ABI 差异。

### 1. 逐行手算 `StructLocalVariable.c` 的值变化

让我们像人肉解释器一样逐句追踪 `foo` 的状态：

1. `foo.a = 0x100d;`
   - `foo.a` 是 32 位 `int`，写入值 `0x0000100d`（十进制 `4109`）。小端序在内存中依次为 `0d 10 00 00`。
2. `foo.c = 0xd00d;`
   - `foo.c` 是 64 位 `long long`，写入值 `0x000000000000d00d`（十进制 `53261`）。小端序在内存中依次为 `0d d0 00 00 00 00 00 00`。
3. `foo.b[1] = foo.a;`
   - 等号右边是 32 位 `int`（`0x0000100d`），左边是 16 位 `short`。发生**窄化截断（Truncation）**：丢弃高 16 位 `0x0000`，仅保留低 16 位 `0x100d` 写入 `foo.b[1]`（内存中为 `0d 10`）。
4. `foo.b[4] = foo.b[1] + foo.c;`
   - 按 C 语言“常规算术转换（Usual Arithmetic Conversions）”规则，16 位 `short`（`0x100d`）与 64 位 `long long`（`0xd00d`）相加时先按 64 位求得 `0x000000000000e01a`（`4109 + 53261 = 57370`）；
   - 再赋值给 16 位有符号 `short` 成员 `foo.b[4]`，截取低 16 位得到 **`0xe01a`**（内存中为 `1a e0`）。
5. `return foo.b[4];`
   - 函数返回类型是 `short`（16 位有符号整数）。请注意 `0xe01a` 的二进制形式是 `1110_0000_0001_1010`，**最高位（Bit 15，符号位）为 `1`**！
   - 按照 16 位补码（Two's Complement）解释：`0xe01a` 代表的有符号十进制数是 $57370 - 65536 = \mathbf{-8166}$！

> [!WARNING]
> **常见坑点：`0xe01a` 到底是 `+57370` 还是 `-8166`？以及 `long` 的跨平台位宽陷阱！**
> 1. **有符号溢出截断陷阱**：在 C 语言中，`short` 默认等价于 `signed short`（取值范围 `-32768` ~ `+32767`）。`0x100d + 0xd00d = 0xe01a` 超过了 `0x7fff`（`32767`），存入 `short` 后虽然底层的 16 个比特仍是 `0xe01a`，但如果后续代码把它当有符号数扩展成 `int`（执行 `movsx` / `cwde`）或用 `%hd` 打印，它的值就是 **`-8166`**！在逆向分析中，同一段字节 `1a e0` 是正数还是负数，完全取决于后续指令用的是 `movzx`（无符号零扩展）还是 `movsx`（有符号符号扩展）。
> 2. **Windows 与 Linux 的 `long` 宽度陷阱**：为什么 `StructLocalVariable.c` 选用 `long long c` 而不是 `long c`？看下表就知道——在 Windows x64（LLP64 模型）下 `long` 只有 **4 字节**，而在 Linux x86-64（LP64 模型）下 `long` 是 **8 字节**！如果写 `long c`，同一份代码在两个平台上算出的 `sizeof(mystruct_t)` 和汇编宽度前缀（`DWORD PTR` vs `QWORD PTR`）就会彻底分叉。

### 2. Windows x64（MSVC）vs Linux x86-64（GCC）核心差异速查

OST2 Architecture 1001 原视频演示以 Windows Visual Studio（MSVC x64 Debug `/Od`）为主，而大量逆向与安全实验在 Linux（GCC + GDB）下进行。提前厘清两者在结构体局部变量与栈帧上的差异，能让你读懂任何一份反汇编而不被表象迷惑：

| 对比维度 | Windows x64（MSVC `/Od` — 原课环境） | Linux System V AMD64（GCC `-O0` — 本机实测） |
| :--- | :--- | :--- |
| **整数模型** | **LLP64**：`int`=4B, `long`=**4B**, `long long`=8B, 指针=8B | **LP64**：`int`=4B, `long`=**8B**, `long long`=8B, 指针=8B |
| **帧指针策略** | 默认常省略 `RBP`，直接以 **`[rsp + offset]`** 寻址局部变量 | `-O0` 默认保留 `RBP`（`push rbp; mov rbp, rsp`），以 **`[rbp - offset]`** 寻址 |
| **红区（Red Zone）** | **无 Red Zone**，只要有栈上局部变量就必须执行 `sub rsp, ...` | **有 128B Red Zone**；叶子函数可能省略 `sub rsp`，加 `-mno-red-zone` 可关闭 |
| **函数传参寄存器（前 4/6 参）** | `RCX`, `RDX`, `R8`, `R9`（且调用方须预留 32B **Shadow Space**） | `RDI`, `RSI`, `RDX`, `RCX`, `R8`, `R9`（无 Shadow Space） |
| **常量数组下标编码** | `/Od` 下访问 `foo.b[1]` 常生成显式 `imul` 乘法再加偏移 | `-O0` 下通常直接在编译期折叠为固定常量偏移 `[rbp-0x1a]` |
| **返回 `short` 的寄存器** | 通过 `AX`（`RAX` 低 16 位）返回 | 同样通过 `AX`（`RAX` 低 16 位）返回 |

---

## 四、动手实验准备：编译复现、Intel/AT&T 语法预习与观察清单

现在，让我们在本地亲手把 `StructLocalVariable.c` 的结构验证版跑通，确保你的编译工具链与反汇编视角都已就位。

### 1. 本地自测验证代码（含 `offsetof` 与返回值检验）

将下面这段代码保存为 `struct_verify.c`（注意：实验完毕后清理临时文件，保持工作目录整洁）：

```c
// struct_verify.c — 验证 mystruct_t 的内存偏移、总大小与最终返回值
#include <stdio.h>
#include <stddef.h>

typedef struct mystruct {
    int a;
    short b[6];
    long long c;
} mystruct_t;

// 将 OST2 原例逻辑封装在独立函数中，便于打印结果且不干扰 main 的标准签名
short calc_struct(void) {
    mystruct_t foo;

    foo.a = 0x100d;
    foo.c = 0xd00d;
    foo.b[1] = (short)foo.a;                // 显式标注截断，消除编译器警告
    foo.b[4] = (short)(foo.b[1] + foo.c);   // 截取低 16 位写入 b[4]

    return foo.b[4];
}

int main(void) {
    short res = calc_struct();
    printf("sizeof(mystruct_t) = %zu 字节 (0x%zx)\n", sizeof(mystruct_t), sizeof(mystruct_t));
    printf("offsetof(a)        = +0x%02zx (%zu)\n", offsetof(mystruct_t, a), offsetof(mystruct_t, a));
    printf("offsetof(b)        = +0x%02zx (%zu)\n", offsetof(mystruct_t, b), offsetof(mystruct_t, b));
    printf("offsetof(c)        = +0x%02zx (%zu)\n", offsetof(mystruct_t, c), offsetof(mystruct_t, c));
    printf("calc_struct()      = 0x%04hx (signed short: %hd, unsigned: %hu)\n",
           res, res, (unsigned short)res);
    return 0;
}
```

使用以下命令编译并运行（其中 `-O0` 关闭优化，`-fno-stack-protector` 暂时关闭栈金丝雀以免干扰初学者阅读，`-mno-red-zone` 让函数像 Windows MSVC 一样显式执行 `sub rsp`，`-g` 保留调试符号）：

```bash
gcc -O0 -fno-stack-protector -mno-red-zone -g struct_verify.c -o struct_verify
./struct_verify
```

实测运行输出：

```text
sizeof(mystruct_t) = 24 字节 (0x18)
offsetof(a)        = +0x00 (0)
offsetof(b)        = +0x04 (4)
offsetof(c)        = +0x10 (16)
calc_struct()      = 0xe01a (signed short: -8166, unsigned: 57370)
```

与我们刚才徒手推算的每一项结果完全吻合！

### 2. Intel 语法 vs AT&T 语法：内存访问宽度速览

OST2 Architecture 1001 与本系列教材统一采用 **Intel 语法**（目标在前，源在后：`mov dest, src`），这也是 IDA Pro、x64dbg 和 Visual Studio 的默认视图。但在 Linux 下直接运行 `objdump -d` 或默认 `gdb` 时，你会看到 **AT&T 语法**（源在前，目标在后，寄存器带 `%`，立即数带 `$`，操作宽度写在助记符后缀上）。下表帮你一眼打通两种写法对结构体字段访问的映射：

| C 成员类型 | 字节宽度 | Intel 语法宽度前缀 | 对应子寄存器（以 `RAX` 为例） | Intel 语法示例（`dest, src`） | AT&T 语法示例（`src, dest`） |
| :--- | :---: | :--- | :--- | :--- | :--- |
| `char` | 1 B | `BYTE PTR` | `AL`（低 8 位） | `mov BYTE PTR [rbp-0x20], 0x41` | `movb $0x41, -0x20(%rbp)` |
| `short` | 2 B | `WORD PTR` | `AX`（低 16 位） | `mov WORD PTR [rbp-0x1a], ax` | `movw %ax, -0x1a(%rbp)` |
| `int` | 4 B | `DWORD PTR` | `EAX`（低 32 位） | `mov DWORD PTR [rbp-0x20], 0x100d` | `movl $0x100d, -0x20(%rbp)` |
| `long long` / 指针 | 8 B | `QWORD PTR` | `RAX`（全 64 位） | `mov QWORD PTR [rbp-0x10], 0xd00d` | `movq $0xd00d, -0x10(%rbp)` |

在 Linux 终端中使用以下两个命令即可永久切到清晰的 Intel 语法视角：

```bash
# 使用 objdump 查看 Intel 语法反汇编
objdump -d -M intel --no-show-raw-insn ./struct_verify

# 在 GDB 中切换为 Intel 语法并反汇编 calc_struct
gdb -q -ex "set disassembly-flavor intel" -ex "disassemble calc_struct" -ex "quit" ./struct_verify
```

### 3. 进入第 20 课前的自主预测清单

原视频第 19 课虽然只有短短 48 秒，但它的教学设计精髓在于**把“自己先看汇编、自己先猜”的主动权交给你**。在翻开第 20 课正式逐行拆解答案之前，请对着你编译出的 `calc_struct` 反汇编尝试回答下面 4 个问题：

1. **栈空间大小**：`sizeof(mystruct_t)` 明明是 24 字节（`0x18`），为什么编译器在函数序言里执行的是 `sub rsp, 0x20`（32 字节）而不是 `sub rsp, 0x18`？
2. **成员偏移定位**：反汇编中出现了 `[rbp-0x20]`、`[rbp-0x1a]`、`[rbp-0x14]`、`[rbp-0x10]` 四个地址，你能把它们和 `foo.a`、`foo.b[1]`、`foo.b[4]`、`foo.c` 一一配对吗？
3. **扩展与截断指令**：把 `foo.b[1]` 读进寄存器准备做加法时，编译器生成了什么指令（`movzx` 还是 `movsx`）？它为什么敢这么做？
4. **未赋值元素去哪了**：代码只写了 `foo.b[1]` 和 `foo.b[4]`，那么内存里的 `foo.b[0]`、`foo.b[2]`、`foo.b[3]`、`foo.b[5]` 此时装着什么？

> [!TIP]
> **逆向视角衔接：在 IDA / Ghidra 中把零散偏移“变回”结构体**
> 一旦你学会通过偏移和 `BYTE/WORD/DWORD/QWORD PTR` 宽度反推出结构体布局，在 IDA Pro 中只需于 `Local Types` 定义对应结构体，然后在反汇编或伪代码界面选中栈变量按 `Y`（修改类型）或对偏移常量按 `T`（应用结构体偏移），原本满屏冰冷的 `[rbp-0x1a]`、`[rbp-0x10]` 就会瞬间华丽变身为 `[rbp+foo.b+2]` 和 `[rbp+foo.c]`——这是静态逆向提速十倍的核心基本功。

---

## 课后动手小练习

### 练习 1：徒手推算结构体对齐、填充与“字段重排瘦身”

给定下面这个 C 结构体定义（64 位 x86-64 环境，默认自然对齐）：

```c
typedef struct packet_info {
    char version;       // 1 字节
    long long seq_id;   // 8 字节
    short flags;        // 2 字节
    int payload_len;    // 4 字节
    char checksum;      // 1 字节
} packet_info_t;
```

请回答：
1. 写出每个成员的 `offsetof`（十六进制）以及 `sizeof(packet_info_t)`，并指出总共有多少字节被浪费在填充（Padding）上。
2. 在不增删任何成员、不改变类型、不使用 `#pragma pack` 的前提下，如何重新排列这 5 个成员的声明顺序，使 `sizeof(packet_info_t)` 缩减到最小？最小是多少字节？

<details><summary>点击查看参考答案与解析</summary>

1. **原始布局逐字节推算**：
   - `version`（1 B，对齐 1）：偏移 `+0x00`，占 `+0x00`
   - **内部填充 7 B**：`+0x01` ~ `+0x07`（为了把下一个 8 字节成员推到 8 的倍数）
   - `seq_id`（8 B，对齐 8）：偏移 **`+0x08`**，占 `+0x08` ~ `+0x0f`
   - `flags`（2 B，对齐 2）：偏移 **`+0x10`**，占 `+0x10` ~ `+0x11`
   - **内部填充 2 B**：`+0x12` ~ `+0x13`（为了把 4 字节 `int` 推到 4 的倍数）
   - `payload_len`（4 B，对齐 4）：偏移 **`+0x14`**，占 `+0x14` ~ `+0x17`
   - `checksum`（1 B，对齐 1）：偏移 **`+0x18`**，占 `+0x18`
   - **尾部填充 7 B**：`+0x19` ~ `+0x1f`（最大对齐值 $A_{\max} = 8$，25 向上取 8 的倍数得 32）
   - **结论**：`sizeof(packet_info_t) = 32` 字节（`0x20`），其中有效数据仅 `1+8+2+4+1 = 16` 字节，**浪费了整整 16 字节（50%）在填充上！**

2. **字段重排瘦身（按对齐要求从大到小排列）**：
   ```c
   typedef struct packet_info_opt {
       long long seq_id;   // +0x00 .. +0x07 (8B)
       int payload_len;    // +0x08 .. +0x0b (4B)
       short flags;        // +0x0c .. +0x0d (2B)
       char version;       // +0x0e (1B)
       char checksum;      // +0x0f (1B)
   } packet_info_opt_t;
   ```
   - 此时总计 16 字节（`0x10`），刚好是 8 的倍数，**零填充**，`sizeof` 从 32 字节减半为 **16 字节**！

</details>

---

### 练习 2：根据结构体栈基址反推全部成员的 Intel 内存操作数

假设在某次 GCC `-O0` 编译结果中，局部结构体 `mystruct_t foo`（与本课源码相同：`int a; short b[6]; long long c;`）的起始地址位于 `rbp - 0x20`。请写出访问下列每个表达式时，在 Intel 语法汇编中对应的**宽度前缀 + 内存操作数**（格式如 `DWORD PTR [rbp-0x??]`）：

1. `foo.a`
2. `foo.b[0]`
3. `foo.b[3]`
4. `foo.b[5]`
5. `foo.c`

<details><summary>点击查看参考答案与解析</summary>

通用换算公式：由于 `&foo = rbp - 0x20`，任一成员的栈地址为 `(rbp - 0x20) + member_offset`（注意负数加正偏移会使负偏移的绝对值变小！）：

1. `foo.a`（`int`，偏移 `+0x00`）：`(-0x20) + 0x00 = -0x20` → **`DWORD PTR [rbp-0x20]`**
2. `foo.b[0]`（`short`，偏移 `+0x04 + 0*2 = +0x04`）：`(-0x20) + 0x04 = -0x1c` → **`WORD PTR [rbp-0x1c]`**
3. `foo.b[3]`（`short`，偏移 `+0x04 + 3*2 = +0x0a`）：`(-0x20) + 0x0a = -0x16` → **`WORD PTR [rbp-0x16]`**
4. `foo.b[5]`（`short`，偏移 `+0x04 + 5*2 = +0x0e`）：`(-0x20) + 0x0e = -0x12` → **`WORD PTR [rbp-0x12]`**
5. `foo.c`（`long long`，偏移 `+0x10`）：`(-0x20) + 0x10 = -0x10` → **`QWORD PTR [rbp-0x10]`**

> 容易出错的点：栈虽然向低地址增长，但**结构体内部成员永远是从低地址向高地址顺序排列**！因此 `foo.a` 在最低地址 `[rbp-0x20]`，而 `foo.c` 在更高地址 `[rbp-0x10]`，千万不要把偏移方向减反了。

</details>

---

### 练习 3：32 位到 16 位的截断与有符号解释判断

假如把 `StructLocalVariable.c` 中的赋值改为：

```c
foo.a = 0x1234fedc;
foo.b[1] = foo.a;
```

请推断：
1. 执行完 `foo.b[1] = foo.a;` 后，`foo.b[1]` 所占的 2 字节内存从小地址到大地址分别存放哪两个十六进制字节（小端序）？
2. 如果程序使用 `printf("%hd\n", foo.b[1]);` 打印它，会输出什么十进制数？如果使用 `printf("%hu\n", (unsigned short)foo.b[1]);` 又会输出什么？

<details><summary>点击查看参考答案与解析</summary>

1. **截断与小端序存储**：
   - `foo.a` 为 32 位 `0x1234fedc`，截断存入 16 位 `short` 时只保留低 16 位 **`0xfedc`**。
   - x86-64 采用小端序（最低有效字节放低地址），因此 `foo.b[1]` 的 2 个字节在内存中依次为 **`dc fe`**（`+0x06` 存 `0xdc`，`+0x07` 存 `0xfe`）。

2. **有符号与无符号解释**：
   - **无符号（`%hu`）**：`0xfedc` = $15 \times 4096 + 14 \times 256 + 13 \times 16 + 12 = \mathbf{65244}$。
   - **有符号（`%hd`）**：最高位为 `1`（负数），按 16 位补码计算：$65244 - 65536 = \mathbf{-292}$（或者按位取反加 1：`~0xfedc + 1 = 0x0123 + 1 = 0x0124 = 292`，加负号得 `-292`）。

</details>

<!-- NEXT_STEP_NAV_START -->
---

> ⬅️ 上一课：[ArrayLocalVariable.c 逐行反汇编详解](./18-local-variables-arraylocalvariable-c-explanation-architect.md) ｜ 📖 [本课目录](./README.md) ｜ ➡️ 下一课：[结构体局部变量的汇编逐行拆解与栈帧演变](./20-local-variables-structlocalvariable-c-explanation-architec.md)
