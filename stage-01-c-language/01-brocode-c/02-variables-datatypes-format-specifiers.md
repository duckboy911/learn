# 第 2 课：变量、数据类型、格式化输出与常量（Variables, Data Types, Format Specifiers & Constants）

> 📍 **当前位置**：[首页](../../README.md) › [🧭 通关向导](../../LEARNING-PATH.md) › [阶段 1](../README.md) › [1.1 C 语言指针、堆内存与过关实战](./README.md) › 第 2 / 15 课

> | 项目 | 内容 |
> | :--- | :--- |
> | **所属阶段** | [阶段 1：C 语言基础（指针与内存）](../README.md) |
> | **所属课程** | [1.1 C 语言完整入门与过关实战 — Bro Code C Programming](./README.md)（第 2 / 15 课） |
> | **原视频 / 课程直达** | [Bro Code C Programming Full Course (00:19:39–00:42:43)](https://www.youtube.com/watch?v=87SH2Cn0s9A&t=1179s) |
> | **时长 / 章节范围** | `00:19:39–00:42:43`（`00:19:39` variables 💰；`00:27:09` data types 📊；`00:38:16` format specifiers 🔧；`00:41:31` constants 🚫） |
> | **前置知识** | 第 1 课：GCC 编译环境搭建、`main` 函数入口、`#include <stdio.h>` 与 `printf` 基础输出 |
> | **资料溯源与严谨度标注** | 基于 Bro Code 原视频公开章节元数据（`00:19:39–00:42:43`）与 ISO C11/C17 标准（Linux x86-64 GCC 13.3 实测）编写，所有代码、报错信息与终端输出均经本地 GCC 编译验证；原视频逐帧演示细节请对照原视频链接 |

**本课涵盖 Bro Code 原视频精确时间戳小节：**
- `00:19:39` variables 💰 —— 变量声明、初始化与赋值
- `00:27:09` data types 📊 —— 字符、整型、浮点、布尔、有符号/无符号与取值范围
- `00:38:16` format specifiers 🔧 —— `printf` 占位符、小数精度、字段宽度与左右对齐
- `00:41:31` constants 🚫 —— `const` 只读常量定义与保护机制

## 本节学习目标

1. **建立变量的内存心智模型**：理解变量本质上是“贴了名字标签的内存字节块”，分清**声明（Declaration）**与**初始化（Initialization）**的区别，规避未初始化局部变量的栈残留隐患。
2. **掌握 C 语言核心数据类型与底层字节宽度**：熟记 `char`、`short`、`int`、`long long`、`float`、`double`、`bool` 在 Linux x86-64 下的 `sizeof` 字节数、取值范围，以及 `<stdint.h>` 固定宽度整数类型。
3. **理解符号位、补码与整数溢出回绕**：看懂同一串二进制比特在 `signed` 与 `unsigned` 解释下的巨大差异，能够手算 8 位/32 位无符号回绕与 ASCII 字符编码转换。
4. **熟练驾驭 `printf` 格式化说明符**：灵活使用小数精度（`%.2f`）、宽度对齐（`%8.2f` / `%-8.2f`）以及逆向高频占位符（`0x%08X`、`%p`、`%zu`），同时建立格式化字符串安全意识。
5. **理解 `const` 常量与二进制只读区**：分清 `const` 与 `#define` 的差异，并能使用 `strings` 与 `nm` 初步观察编译后 ELF 文件中 `.rodata` 只读数据段的常量分布。

## 核心英文术语对照表

| 英文术语 | 中文含义 | 本课核心理解 |
| :--- | :--- | :--- |
| **Variable** | 变量 | 程序在内存中分配的一块可读写的具名存储空间，用于存放运行时变化的数据 |
| **Declaration** | 声明 | 告知编译器变量的名称与类型，使其为该变量预留对应字节宽度的内存空间 |
| **Initialization** | 初始化 | 在声明变量的同时赋予一个明确的初始值，避免内存中残留旧的垃圾数据 |
| **Data Type** | 数据类型 | 决定变量占多少字节内存，以及 CPU 按何种规则（有符号整数/无符号整数/浮点）解读这些比特 |
| **Signed / Unsigned** | 有符号 / 无符号 | `signed` 用最高位表示正负号；`unsigned` 将全部比特用于表示非负整数，上限翻倍 |
| **Two's Complement** | 二进制补码 | 现代计算机表示有符号负数的通用编码规则，例如 32 位 `-1` 的补码为 `0xFFFFFFFF` |
| **Integer Overflow / Wrap-around** | 整数溢出 / 回绕 | 数值超出类型能表示的上限或下限；无符号数按模回绕（如 `255 + 1 = 0`），有符号溢出在 C 中属未定义行为 |
| **Floating-Point (IEEE 754)** | 浮点数（IEEE 754 标准） | 使用符号位、指数位和尾数位近似表示小数的国际标准，`float` 占 4 字节、`double` 占 8 字节 |
| **ASCII** | 美国信息交换标准代码 | 将常见英文字母、数字和符号映射为 `0~127` 整数的编码表（如 `'A' = 65 = 0x41`） |
| **Format Specifier** | 格式化说明符 | `printf` 等函数中以 `%` 开头的占位符（如 `%d`、`%.2f`、`%08X`），控制参数如何转为文本输出 |
| **Constant (`const`)** | 常量 | 被 `const` 修饰、在程序运行期间禁止被代码重新赋值的只读量 |
| **`.rodata` (Read-Only Data)** | 只读数据段 | 编译后的 ELF 可执行文件中专门存放全局 `const` 常量与字符串字面量的只读内存区域 |

---

## 一、变量（Variables）：内存空间的“具名容器”

> 对应原视频：`00:19:39 variables 💰`

在 C 语言中，**变量（Variable）**不是抽象的数学符号，而是实打实向计算机内存（RAM）申请的一块连续字节空间。我们为这块内存起一个名字，就可以在代码里反复读取或修改其中的数值。

### 1. 声明与初始化的两步拆解

创建一个变量包含两个概念动作：**声明（Declaration）**与**初始化（Initialization）**。

- **仅声明（Declaration）**：例如 `int x;`。编译器知道在函数栈帧里给 `x` 留出 4 个字节，但**不会自动清零**！这块空间里此刻残留的是上一次内存使用留下的随机旧数据，被称为**垃圾值（Garbage Value）**。直接读取未初始化的局部变量属于**未定义行为（Undefined Behavior, UB）**。
- **赋值（Assignment）**：在声明之后通过 `=` 将值写入该内存空间，例如 `x = 123;`。
- **声明并初始化（Declaration + Initialization）**：将两步合并为一步，如 `int age = 21;`。这是工程和逆向实验中最推荐的安全习惯。

在 C 语言里，变量名必须遵守以下标识符规则：
- 只能包含字母、数字和下划线 `_`，且不能以数字开头；
- 区分大小写（`age` 与 `Age` 是两个完全不同的变量）；
- 不能使用 C 语言保留关键字（如 `int`、`return`、`const`）。

### 2. 栈帧内存视角下的变量布局

当 `main` 函数运行时，局部变量会被顺序安放在当前函数的**栈帧（Stack Frame）**中。假设我们在 `main` 里依次定义了四个不同类型的变量，它们在逻辑上的栈内存视图可以这样理解（注：实际编译器会按对齐规则和栈增长方向微调偏移，第 12 课会用指针和 GDB 实地打印真实地址）：

```text
  高地址 (Stack Bottom)
  +--------------------------------------------------------+
  |  name[4]  (char[4], 4B) : 'B'  'r'  'o'  '\0'          |
  |           Hex Bytes     : 0x42 0x72 0x6F 0x00          |
  +--------------------------------------------------------+
  |  grade    (char,    1B) : 'A'  (0x41)                  |
  |  [Padding Alignment 3B] : 编译器为 4 字节对齐填充      |
  +--------------------------------------------------------+
  |  gpa      (float,   4B) : 3.85f (IEEE 754 编码)        |
  +--------------------------------------------------------+
  |  age      (int,     4B) : 21    (0x00000015)           |
  +--------------------------------------------------------+
  |  x        (int,     4B) : 123   (0x0000007B)           |
  +--------------------------------------------------------+
  低地址 (Stack Top, RSP 方向)
```

看懂上面这张图，你就跨越了新手学 C 的第一道门槛：**在内存眼里，根本没有“字母”或“小数”，一切都是按指定宽度排列的字节（Byte）；“变量类型”决定了 CPU 怎么读、读几个字节。**

### 3. 动手实操：`variables_demo.c`

将下面的代码保存为 `variables_demo.c`，并开启严格警告选项编译运行：

```c
#include <stdio.h>

int main(void) {
    // 1. 先声明（分配内存空间），后赋值
    int x;
    x = 123;

    // 2. 声明并同时初始化（推荐做法，防止遗留栈中垃圾值）
    int age = 21;               // 整型（通常 4 字节）
    float gpa = 3.85f;          // 单精度浮点型（4 字节，后缀 f 表示 float 字面量）
    char grade = 'A';           // 单个字符（1 字节，使用单引号）
    char name[] = "Bro";        // 字符数组模拟字符串（使用双引号，末尾自动带 '\0'）

    printf("x 的值是: %d\n", x);
    printf("你好, %s!\n", name);
    printf("你的年龄是 %d 岁\n", age);
    printf("你的平均绩点 GPA 是 %f\n", gpa);
    printf("你的平均等级是 %c\n", grade);

    // 3. 变量的值可以在运行时重新修改
    age = 22;
    printf("一年后，你的年龄变为 %d 岁\n", age);

    return 0;
}
```

编译与运行命令（Linux x86-64 GCC）：

```bash
gcc -std=c17 -Wall -Wextra variables_demo.c -o variables_demo
./variables_demo
```

实测终端输出：

```text
x 的值是: 123
你好, Bro!
你的年龄是 21 岁
你的平均绩点 GPA 是 3.850000
你的平均等级是 A
一年后，你的年龄变为 22 岁
```

仔细观察第 4 行输出：`3.85` 被默认打印成了 `3.850000`（默认保留 6 位小数）。后文的“格式化说明符”章节将教你如何精确裁剪小数位数。

> [!TIP]
> **逆向视角衔接：为什么 Ghidra / IDA 反编译出的代码全是 `local_14`、`iVar1`？**
> 源代码里你写的是语义清晰的 `age`、`gpa`、`grade`，但 C 程序经过编译并去除调试符号（`strip`）后，**所有局部变量名都会被彻底丢弃**，可执行文件中只剩下“相对于栈帧基址偏移多少字节、读取几字节数据”的机器指令。因此，未来你在 Ghidra 或 IDA 中看到的反编译伪代码，会自动用栈偏移或推断类型来命名变量（例如 `local_14` 表示距栈基址偏移 `0x14` 字节的局部变量，`iVar1` 表示推断出的 `int` 变量，`uVar2` 表示 `unsigned` 变量）。逆向分析的日常核心工作之一，就是根据上下文把这些冰冷的代号重命名回有意义的名字！

---

## 二、C 语言核心数据类型与底层字节表示（Data Types）

> 对应原视频：`00:27:09 data types 📊`

C 语言是一种**静态强类型**底层语言，没有像 Python 那样可以随意塞入任意大小数字的动态类型。不同数据类型直接对应不同的内存开销与 CPU 指令。

### 1. 基础数据类型全景表（Linux x86-64 / LP64 模型）

下表整理了 Bro Code 原课涵盖的全部基础类型，并补充了它们在 Linux x86-64 平台上的实测字节宽度、取值范围以及逆向工具中的常见映射：

| C 数据类型 | 字节数 (`sizeof`) | 典型取值范围 | `printf` 常用占位符 | Ghidra / IDA 常见对应类型 |
| :--- | :---: | :--- | :---: | :--- |
| `char` / `signed char` | 1 | `-128` ~ `127`（或 1 个 ASCII 字符） | `%c` / `%d` | `char` / `__int8` |
| `unsigned char` | 1 | `0` ~ `255`（`0x00` ~ `0xFF`） | `%u` / `%02X` | `byte` / `uchar` / `uint8_t` |
| `bool`（需 `<stdbool.h>`） | 1 | `false (0)` 或 `true (1)` | `%d` | `bool` / `byte` |
| `short` (`short int`) | 2 | `-32,768` ~ `32,767` | `%hd` / `%d` | `short` / `__int16` |
| `unsigned short` | 2 | `0` ~ `65,535`（`0xFFFF`） | `%hu` / `%u` | `ushort` / `WORD` |
| `int` | 4 | `-2,147,483,648` ~ `2,147,483,647` | `%d` | `int` / `undefined4` |
| `unsigned int` | 4 | `0` ~ `4,294,967,295`（`0xFFFFFFFF`） | `%u` / `%X` | `uint` / `DWORD` |
| `long long` | 8 | `-9.22 × 10^18` ~ `+9.22 × 10^18` | `%lld` | `long` / `__int64` |
| `unsigned long long` | 8 | `0` ~ `18,446,744,073,709,551,615` | `%llu` / `%llX` | `ulonglong` / `QWORD` |
| `float` | 4 | 约 6~7 位有效十进制精度 | `%f` | `float` |
| `double` | 8 | 约 15~16 位有效十进制精度 | `%lf` 或 `%f` | `double` |
| `char[]`（字符串） | 长度 + 1 | 连续字符序列 + 末尾结束符 `'\0'` | `%s` | `char *` / `char[N]` |

> 说明：在 C 语言中没有内置的 `string` 关键字，字符串是用 `char` 数组模拟的，且必须在末尾多占 1 字节存放空字符 `'\0'`（ASCII 码 `0x00`）。例如 `"Bro"` 看似 3 个字母，实际占用 **4 字节**（`0x42 0x72 0x6F 0x00`）。

### 2. 必须吃透的四个底层原理

#### （1）`char` 的双重身份：它本质上是 1 字节小整数
在 C 语言里，字符 `'C'` 和整数 `67`（十六进制 `0x43`）在内存中存储的二进制完全一模一样：`01000011`。
- 当你用 `%c` 打印它时，`printf` 会查阅 **ASCII 码表**，在终端屏幕上画出字母 `C`；
- 当你用 `%d` 或 `0x%02X` 打印它时，它就老老实实显示数值 `67` 或 `0x43`。

逆向中必须烂熟于心的三个 ASCII 锚点：
- 数字 `'0'` = `48`（`0x30`），`'9'` = `57`（`0x39`）
- 大写 `'A'` = `65`（`0x41`），`'Z'` = `90`（`0x5A`）
- 小写 `'a'` = `97`（`0x61`），`'z'` = `122`（`0x7A`）

未来在 Hex Editor（十六进制编辑器）或反汇编窗口里看到 `0x41 0x42 0x43 0x44`，你应当立刻条件反射出那是 `"ABCD"`！

#### （2）`signed` vs `unsigned`、补码与整数溢出回绕
为什么同样是 1 个字节（8 个比特，共 `2^8 = 256` 种组合），`unsigned char` 范围是 `0~255`，而 `signed char` 却是 `-128~127`？
- **无符号整数（`unsigned`）**：全部 8 位用来表示数值，最大值 `11111111`（`0xFF`）即 `255`。如果再加 1，就会变成 9 位的 `1 00000000`（`256`），但 1 字节装不下第 9 位，最高位的 `1` 被直接截断丢弃，结果**回绕（Wrap-around）**成 `00000000`（`0`），就像汽车里程表跑到 `999999` 再多跑一公里归零一样。
- **有符号整数（`signed`）**：现代 CPU 统一采用**二进制补码（Two's Complement）**编码，最高位充当符号位（`0` 表示非负，`1` 表示负数）。以 32 位 `int` 为例：
  - `0x00000001` = `+1`
  - `0x7FFFFFFF` = `+2147483647`（最大正数）
  - `0x80000000` = `-2147483648`（最小负数）
  - `0xFFFFFFFF` = `-1`（所有比特全为 1！）

#### （3）`float` vs `double` 的精度鸿沟
- `float`（单精度，4 字节）只能精确保证大约 **6~7 位有效数字**，存储 `π = 3.141592653589793` 时，从第 7 位小数起就会出现明显漂移；
- `double`（双精度，8 字节）能保证大约 **15~16 位有效数字**，是工程计算中的默认首选（注意 C 中直接写 `3.14` 默认就是 `double` 字面量，加上后缀 `f` 如 `3.14f` 才是 `float`）。

#### （4）逆向工程的最爱：`<stdint.h>` 固定宽度整数
C 标准只规定了 `int` “至少 16 位”，而 `long` 在 Linux x86-64 上是 8 字节，在 Windows x64 上却只有 4 字节！这对要求逐字节精准还原数据结构（如网络协议包头、PE/ELF 文件头）的逆向工程师来说是灾难。

因此，C99 引入了标准头文件 `<stdint.h>`，直接把**符号性**和**位宽**写死在类型名里：
- `int8_t` / `uint8_t`：严格 1 字节（8 位）
- `int16_t` / `uint16_t`：严格 2 字节（16 位）
- `int32_t` / `uint32_t`：严格 4 字节（32 位）
- `int64_t` / `uint64_t`：严格 8 字节（64 位）

下面这张流程图展示了从 C 源码类型到机器底层、再到反编译器还原类型的完整映射关系：

```mermaid
flowchart TD
    A["C 源码声明: char / int / uint32_t / float / double"] --> B["GCC 编译: 确定字节宽度与 CPU 指令类型"]
    B --> C1["1 字节数据: char / uint8_t / bool"]
    B --> C2["4 字节整数: int / uint32_t"]
    B --> C3["8 字节整数: long long / uint64_t"]
    B --> C4["IEEE 754 浮点: float (4B) / double (8B)"]
    C1 --> D1["Ghidra 或 IDA 常见还原: char / byte / undefined1"]
    C2 --> D2["Ghidra 或 IDA 常见还原: int / uint / DWORD / undefined4"]
    C3 --> D3["Ghidra 或 IDA 常见还原: long / ulong / QWORD / undefined8"]
    C4 --> D4["Ghidra 或 IDA 常见还原: float / double (使用 XMM 浮点寄存器)"]
```

> [!TIP]
> **逆向视角衔接：看懂 `undefined4` 与经典“有符号/无符号混淆漏洞”**
> 1. 在 Ghidra 中经常看到 `undefined4` 这种类型，它并非错误，而是反编译器告诉你：“这里确定占了 **4 字节**，但目前还无法断定它原本是 `int`、`unsigned int` 还是 `float`。” 看到它时，请结合后面的比较指令或 `printf` 占位符去手动修正类型。
> 2. 许多高危二进制安全漏洞（如缓冲区溢出）都源于**整数溢出或符号位混淆（Signedness Bug）**：假设程序检查用户传入的长度 `int len;` 是否满足 `len < 100`，攻击者故意传入 `-1`，轻松绕过 `len < 100` 的检查；随后这个 `-1` 被传给接收 `size_t`（无符号整数）的内存拷贝函数 `memcpy`，瞬间变成 `0xFFFFFFFFFFFFFFFF`（超大无符号数），直接造成越界读写崩溃甚至代码执行！

### 3. 动手实操：`datatypes_demo.c`

下面的完整程序用 `sizeof` 运算符实测各类数据在 Linux x86-64 上的真实字节大小，并直观展示 `char` 的 ASCII 双重身份、无符号回绕与 `float`/`double` 精度差异：

```c
#include <stdio.h>
#include <stdbool.h>   // 引入 bool、true、false
#include <stdint.h>    // 引入固定宽度整数类型（逆向最常用）

int main(void) {
    // 1. 字符与整数类型
    char letter = 'C';                      // 1 字节，ASCII 码 67
    signed char sc = 127;                   // 1 字节有符号：-128 ~ 127
    unsigned char uc = 255;                 // 1 字节无符号：0 ~ 255
    short s = 32767;                        // 2 字节有符号：-32768 ~ 32767
    unsigned short us = 65535;              // 2 字节无符号：0 ~ 65535
    int i = 2147483647;                     // 4 字节有符号：约 -21 亿 ~ +21 亿
    unsigned int ui = 4294967295U;          // 4 字节无符号：0 ~ 4294967295
    long long ll = 9223372036854775807LL;   // 8 字节有符号
    unsigned long long ull = 18446744073709551615ULL; // 8 字节无符号

    // 2. 浮点与布尔类型
    float f = 3.141592653589793f;           // 4 字节（约 6~7 位有效精度）
    double d = 3.141592653589793;           // 8 字节（约 15~16 位有效精度）
    bool is_admin = true;                   // 1 字节（true = 1, false = 0）

    // 3. 逆向工程常用固定宽度整数（stdint.h）
    uint32_t magic = 0xDEADBEEFU;

    // 实测各类型在当前平台（Linux x86-64）上的字节宽度
    printf("=== 1. 各类型内存大小 (sizeof) ===\n");
    printf("char: %zu 字节 | short: %zu 字节 | int: %zu 字节 | long long: %zu 字节\n",
           sizeof(letter), sizeof(s), sizeof(i), sizeof(ll));
    printf("float: %zu 字节 | double: %zu 字节 | bool: %zu 字节 | uint32_t: %zu 字节\n\n",
           sizeof(f), sizeof(d), sizeof(is_admin), sizeof(magic));

    // 演示 char 的双重身份（字符 vs 整数）
    printf("=== 2. char 的字符与 ASCII 数值本质 ===\n");
    printf("letter 按字符打印: %c | 按十进制打印: %d | 按十六进制打印: 0x%02X\n\n",
           letter, letter, (unsigned char)letter);

    // 演示无符号整数的溢出回绕（Wrap-around）
    printf("=== 3. 无符号 8 位整数溢出回绕 ===\n");
    printf("溢出前 uc = %u (0x%02X)\n", uc, uc);
    uc = (unsigned char)(uc + 1);           // 255 + 1 -> 256，截断低 8 位变为 0
    printf("加 1 后 uc = %u (0x%02X)\n\n", uc, uc);

    // 演示 float 与 double 的精度差异
    printf("=== 4. float vs double 精度对比 ===\n");
    printf("float  (15位小数): %.15f\n", f);
    printf("double (15位小数): %.15lf\n\n", d);

    // 打印其余变量以验证占位符
    printf("=== 5. 其他典型类型输出 ===\n");
    printf("sc=%d, us=%u, ui=%u, ull=%llu, is_admin=%d, magic=0x%X\n",
           sc, us, ui, ull, is_admin, magic);

    return 0;
}
```

编译与运行：

```bash
gcc -std=c17 -Wall -Wextra datatypes_demo.c -o datatypes_demo
./datatypes_demo
```

实测终端输出：

```text
=== 1. 各类型内存大小 (sizeof) ===
char: 1 字节 | short: 2 字节 | int: 4 字节 | long long: 8 字节
float: 4 字节 | double: 8 字节 | bool: 1 字节 | uint32_t: 4 字节

=== 2. char 的字符与 ASCII 数值本质 ===
letter 按字符打印: C | 按十进制打印: 67 | 按十六进制打印: 0x43

=== 3. 无符号 8 位整数溢出回绕 ===
溢出前 uc = 255 (0xFF)
加 1 后 uc = 0 (0x00)

=== 4. float vs double 精度对比 ===
float  (15位小数): 3.141592741012573
double (15位小数): 3.141592653589793

=== 5. 其他典型类型输出 ===
sc=127, us=65535, ui=4294967295, ull=18446744073709551615, is_admin=1, magic=0xDEADBEEF
```

请重点对照第 4 节输出：`float` 从小数点后第 7 位就开始失真（`3.141592741012573`），而 `double` 完整保留了全部 15 位小数。

> [!WARNING]
> **常见坑点与避坑指南（数据类型篇）**
> 1. **有符号整数溢出 ≠ 必然安全回绕**：C 语言标准明确规定，**无符号整数**溢出按模 `2^n` 回绕是合法定义的行为，但**有符号整数**溢出属于**未定义行为（UB）**。开启 `-O2` 优化时，编译器有权假设“有符号溢出永不发生”，甚至直接删掉你的安全溢出检查代码！做位运算、加解密和边界判断时，优先使用 `unsigned` 或 `<stdint.h>` 中的 `uint32_t` / `uint64_t`。
> 2. **`char` 默认是否有符号取决于平台**：在 x86-64 Linux/Windows 上 `char` 默认通常是有符号的（`-128~127`），但在许多 ARM 平台上默认是无符号的（`0~255`）。当你需要存放二进制原始字节（如文件内容、网络密文）时，**必须显式写 `unsigned char` 或 `uint8_t`**，切勿直接用裸 `char`。
> 3. **切勿直接用 `==` 比较两个浮点数**：由于二进制无法精确表示 `0.1`、`0.2` 等常见十进制小数，`0.1 + 0.2 == 0.3` 在浮点运算中常常为假；工业界和逆向校验中通常使用差值绝对值小于极小阈值（如 `fabs(a - b) < 1e-6`）来判断相等。

---

## 三、格式化说明符（Format Specifiers）：精准控制输出与安全底线

> 对应原视频：`00:38:16 format specifiers 🔧`

`printf` 函数本身并不知道你后面传进来的变量是什么类型，它完全依赖格式化字符串里的**格式化说明符（Format Specifier）**去解析内存数据并排版输出。

### 1. 完整语法结构与高频占位符速查

一个完整的格式化说明符遵循如下模板：

```text
%[标志 Flag][最小字段宽度 Width][.精度 Precision][长度修饰符 Length]转换符
```

结合 Bro Code 原课重点与逆向工程调试需求，下表是最值得背熟的组合：

| 说明符 | 作用说明 | 典型示例与输出效果 |
| :--- | :--- | :--- |
| `%c` / `%s` | 打印单个字符 / 以 `'\0'` 结尾的字符串 | `printf("%c %s", 'A', "Hi")` -> `A Hi` |
| `%d` / `%u` | 打印有符号十进制整数 / 无符号十进制整数 | `printf("%d / %u", -1, (unsigned)-1)` -> `-1 / 4294967295` |
| `%lld` / `%llu` | 打印 64 位有符号 / 无符号整数 | 对应 `long long` / `unsigned long long` |
| `%f` / `%.2f` | 打印浮点数（默认 6 位小数）/ 强制保留 2 位小数 | `%.2f` 打印 `5.75f` -> `5.75` |
| `%8.2f` | 最小总宽度占 8 列，**默认右对齐**，保留 2 位小数 | `5.75f` -> `    5.75`（左侧补 4 空格） |
| `%-8.2f` | 加上 `-` 标志变为**左对齐**，宽度 8 列，保留 2 位小数 | `5.75f` -> `5.75    `（右侧补 4 空格） |
| `%x` / `%X` | 打印小写 / 大写**十六进制**无符号整数 | `0x1A2B` -> `1a2b` / `1A2B` |
| `%08X` | 大写十六进制，不足 8 位时**左侧补零**（32 位寄存器/字节转储神器） | `0x1A2B` -> `00001A2B` |
| `%p` | 打印指针 / 内存地址（需强转为 `(void *)`） | `(void *)&key` -> `0x7ffd...` |
| `%zu` | 专门打印 `sizeof` 返回的无符号大小类型 `size_t` | `sizeof(int)` -> `4` |
| `%%` | 在字符串中输出一个字面意义上的百分号 `%` | `printf("100%%")` -> `100%` |

> 小提示：在 `printf` 中，由于 C 的默认参数提升规则，`float` 传入后会自动提升为 `double`，因此 `%f` 和 `%lf` 均可打印 `double`；但到了第 3 课使用 `scanf` 读取用户输入时，`float` 必须用 `%f`，`double` **必须**用 `%lf`，二者不可混用！

### 2. 动手实操：`format_specifiers_demo.c`

下面的程序把 Bro Code 的价格排版例子和逆向分析常用的十六进制/补码/栈地址输出结合到一起：

```c
#include <stdio.h>
#include <stdint.h>

int main(void) {
    // 1. Bro Code 经典演示：商品价格对齐与小数精度控制
    float item1 = 5.75f;
    float item2 = 10.00f;
    float item3 = 100.99f;

    printf("=== 1. 小数精度与字段宽度对齐 ===\n");
    printf("默认输出:   $%f\n", item1);
    printf("保留 2 位:  $%.2f\n", item1);
    printf("右对齐(8):  $%8.2f | $%8.2f | $%8.2f\n", item1, item2, item3);
    printf("左对齐(8):  $%-8.2f | $%-8.2f | $%-8.2f\n\n", item1, item2, item3);

    // 2. 逆向工程最高频格式：十六进制、前导补零、无符号与内存地址
    uint32_t key = 0x1A2B;
    int negative_val = -1;

    printf("=== 2. 逆向分析高频格式化输出 ===\n");
    printf("小写十六进制:        0x%x\n", key);
    printf("大写补零 8 位(32bit): 0x%08X\n", key);
    printf("有符号 -1 按 %%d 输出: %d\n", negative_val);
    printf("同一比特按 %%u 解释:   %u\n", (unsigned int)negative_val);
    printf("同一比特按 %%X 解释:   0x%08X\n", (unsigned int)negative_val);
    printf("变量 key 的栈地址:   %p\n", (void *)&key);

    return 0;
}
```

编译与运行：

```bash
gcc -std=c17 -Wall -Wextra format_specifiers_demo.c -o format_specifiers_demo
./format_specifiers_demo
```

实测终端输出（注意最后一行栈地址会因 Linux 的 ASLR 地址空间随机化而在每次运行时不同）：

```text
=== 1. 小数精度与字段宽度对齐 ===
默认输出:   $5.750000
保留 2 位:  $5.75
右对齐(8):  $    5.75 | $   10.00 | $  100.99
左对齐(8):  $5.75     | $10.00    | $100.99  

=== 2. 逆向分析高频格式化输出 ===
小写十六进制:        0x1a2b
大写补零 8 位(32bit): 0x00001A2B
有符号 -1 按 %d 输出: -1
同一比特按 %u 解释:   4294967295
同一比特按 %X 解释:   0xFFFFFFFF
变量 key 的栈地址:   0x7ffdcaab6ca4
```

盯着第 2 部分的最后几行多看两秒：**内存里的 4 个字节 `0xFF 0xFF 0xFF 0xFF` 一动没动，仅仅因为换了 `%d`、`%u`、`%08X` 三个“滤镜”，屏幕上就分别呈现出 `-1`、`4294967295` 和 `0xFFFFFFFF`**。在逆向分析中，你必须时刻具备透过表象直视原始十六进制比特的能力。

> [!WARNING]
> **常见坑点与避坑指南（格式化输出 & 二进制安全启蒙）**
> 1. **占位符与参数类型严格匹配**：例如把 `double` 错用 `%d` 输出、或用 `%d` 打印 64 位 `long long` / `size_t`，不仅会导致输出彻底错乱，在 x86-64 调用约定下（整数走通用寄存器 `RSI`/`RDX`，浮点走 `XMM0` 寄存器），还会让 `printf` 从完全错误的寄存器里抓出垃圾值！平时务必开启 `-Wall -Wextra`，GCC 会帮你揪出几乎所有格式错配。
> 2. **警惕高危“格式化字符串漏洞（Format String Vulnerability）”**：千万不要图省事写 `printf(user_input);`，**永远要写成 `printf("%s", user_input);`**！如果攻击者能控制 `printf` 的第一个参数，只要输入一连串 `%p.%p.%p.%p`，就能把当前函数栈上的敏感数据、密钥乃至内存地址全部泄露出来；如果配合特殊的 `%n` 说明符（把已输出字符数写入指针指向的内存），甚至能直接实现**任意内存地址写**，劫持程序控制流！这在二进制安全（Pwn）和 CTF 逆向中是最经典的漏洞类别之一。

---

## 四、常量（Constants）与二进制只读区 `.rodata` 初探

> 对应原视频：`00:41:31 constants 🚫`

在程序中，有很多数值一旦确定就不该在运行途中被意外篡改，比如圆周率 `PI`、最大重试次数 `MAX_ATTEMPTS`、文件头魔数 `MAGIC_HEADER` 或协议版本号。这时就需要用到 **常量（Constant）**。

### 1. `const` 关键字与编译器只读保护

在变量声明前加上 `const` 关键字，即可将其声明为只读常量。社区通用的命名规范是**全大写字母加下划线**（如 `PI`、`MAX_ATTEMPTS`），以便开发者一眼看出它不可修改：

```c
const float PI = 3.14159f;
```

如果你手滑在后面的代码里写下 `PI = 420.69f;`，GCC 会在**编译阶段直接拒绝生成程序**并报错（以下为本地 GCC 13.3 实测真实报错）：

```text
constants_err.c: In function ‘main’:
constants_err.c:17:8: error: assignment of read-only variable ‘PI’
   17 |     PI = 420.69f;
      |        ^
```

### 2. 进阶对比：`const` 常量 vs `#define` 预处理宏

在阅读开源 C 代码或教学资料时，你会同时见到 `const` 和 `#define` 两种定义常量的方式，它们在底层机制上有本质差异：

| 对比维度 | `const` 常量（如 `const int MAX = 3;`） | `#define` 宏常量（如 `#define MAX 3`） |
| :--- | :--- | :--- |
| **生效阶段** | 编译阶段，受编译器类型系统监管 | 预处理阶段，纯文本机械查找替换 |
| **类型检查** | **有严格类型**，支持 `sizeof` 与调试器查看 | **无类型检查**，复杂表达式易因优先级埋坑 |
| **作用域** | 遵循正常局部/全局作用域规则 | 从定义处起全局生效，直到文件结束或 `#undef` |
| **二进制落点** | 全局 `const` 通常落入 `.rodata` 只读段；局部 `const` 可能被优化为指令立即数 | 直接替换进源码字面量；字符串宏落入 `.rodata`，数值宏变成机器指令立即数 |

### 3. 动手实操：`constants_demo.c` 与 `.rodata` 二进制侦察

下面不仅编译运行一个包含 `const` 与 `#define` 的程序，还顺手用 Linux 自带的 `strings` 和 `nm` 工具，提前体验一把逆向工程师如何从编译好的二进制里“透视”常量！

```c
#include <stdio.h>
#include <stdint.h>

// 1. 预处理宏常量（编译前直接做文本替换，不占独立变量符号）
#define APP_VERSION "v1.0.2"

// 2. 全局 const 只读常量（通常存放在 ELF 二进制的 .rodata 只读数据段）
const uint32_t MAGIC_HEADER = 0x504B0304U;   // ZIP 文件常见魔数
const char SECRET_BANNER[] = "REVERSE_LAB_CONST_2026";

int main(void) {
    // 3. 局部 const 只读常量（命名习惯：全大写 + 下划线）
    const float PI = 3.14159f;
    const int MAX_ATTEMPTS = 3;

    // 取消下面这一行的注释将触发编译错误：
    // PI = 420.69f;

    printf("程序版本: %s\n", APP_VERSION);
    printf("圆周率 PI = %.5f\n", PI);
    printf("最大尝试次数 = %d\n", MAX_ATTEMPTS);
    printf("文件魔数 = 0x%08X\n", MAGIC_HEADER);
    printf("只读标识 = %s\n", SECRET_BANNER);

    return 0;
}
```

编译、运行，并使用 `strings` 和 `nm` 观察二进制产物：

```bash
gcc -std=c17 -Wall -Wextra constants_demo.c -o constants_demo
./constants_demo
strings constants_demo | grep -E "REVERSE_LAB|v1\.0\.2"
nm constants_demo | grep -E "MAGIC_HEADER|SECRET_BANNER"
```

实测终端输出：

```text
程序版本: v1.0.2
圆周率 PI = 3.14159
最大尝试次数 = 3
文件魔数 = 0x504B0304
只读标识 = REVERSE_LAB_CONST_2026
REVERSE_LAB_CONST_2026
v1.0.2
0000000000002010 R MAGIC_HEADER
0000000000002020 R SECRET_BANNER
```

注意最后两行 `nm` 输出中的大写字母 **`R`**：在 GNU Binutils 规范中，`R` 代表该符号位于**只读数据段（Read-Only Data Section，即 `.rodata`）**！操作系统加载程序时会把 `.rodata` 所在内存页标记为只读（无写权限 `W`），哪怕运行时强行通过指针去改写它，CPU 的内存保护机制也会立刻触发段错误（`Segmentation Fault`）终止进程。

> [!TIP]
> **逆向视角衔接：拿到未知二进制文件后的“第一板斧”——搜常量与 `.rodata`**
> 真实逆向分析中，拿到一个陌生程序（例如 CrackMe 或加密工具），老手通常不会一上来就从 `main` 逐行死磕汇编，而是先查看它的**字符串列表（Strings）**和 **`.rodata` 只读常量段**：
> - 诸如 `"Wrong Password!"`、`"Access Granted!"` 等常量字符串，能通过交叉引用（XREF）一秒定位到核心校验函数；
> - 诸如 `0x504B0304`（ZIP 魔数）、`0x67452301`（MD5/SHA-1 初始化常量）或固定 `const uint8_t SBOX[256]` 查找表，能让你一眼识破程序内部到底用了哪种加密算法，省去数小时盲猜！
> - 同时也要记住：对于函数内部的**局部 `const` 数值**（例如 `const int MAX_ATTEMPTS = 3;`），编译器在开启优化后往往不会在内存里给它留地址，而是直接把数字 `3` 折叠（Constant Folding）并写死成汇编指令里的**立即数（Immediate）**。

---

## 课后动手小练习

### 练习 1：字节宽度与整数边界观测实验
请编写一个名为 `ex1_boundary.c` 的程序（需包含 `<stdint.h>`），完成以下验证：
1. 定义 `uint8_t u8 = 255;` 和 `uint16_t u16 = 65535;`，分别对它们加 1 后强制转回原类型，用十进制与补零十六进制打印回绕后的结果；
2. 定义 `uint8_t raw_byte = 0x7F;`（十进制 `127`），对其加 1 得到 `0x80`，再将该字节赋值给 `int8_t as_signed`，分别打印同一字节 `0x80` 在 `uint8_t` 和 `int8_t` 下的十进制数值。

<details><summary>点击查看参考答案与解析</summary>

```c
#include <stdio.h>
#include <stdint.h>

int main(void) {
    uint8_t u8 = 255;
    uint16_t u16 = 65535;
    uint8_t raw_byte = 0x7F; // 二进制 0111_1111，对应有符号最大值 127

    u8 = (uint8_t)(u8 + 1);
    u16 = (uint16_t)(u16 + 1);
    raw_byte = (uint8_t)(raw_byte + 1); // 0x80，二进制 1000_0000

    int8_t as_signed = (int8_t)raw_byte;

    printf("u8  回绕后: %u (0x%02X)\n", u8, u8);
    printf("u16 回绕后: %u (0x%04X)\n", u16, u16);
    printf("同一字节 0x%02X -> 无符号 uint8_t = %u | 有符号 int8_t = %d\n",
           raw_byte, raw_byte, as_signed);
    return 0;
}
```

编译命令与实测输出：

```bash
gcc -std=c17 -Wall -Wextra ex1_boundary.c -o ex1_boundary && ./ex1_boundary
```

```text
u8  回绕后: 0 (0x00)
u16 回绕后: 0 (0x0000)
同一字节 0x80 -> 无符号 uint8_t = 128 | 有符号 int8_t = -128
```

**解析要点：**
- `uint8_t` 占 8 比特，最大值 `0xFF`（255）加 1 后超出 8 位截断回绕为 `0x00`；`uint16_t` 最大值 `0xFFFF`（65535）同理回绕为 `0x0000`。
- 字节 `0x80` 的二进制是 `1000_0000`：按无符号解读是 `2^7 = 128`；按 8 位补码解读，最高位权重为 `-2^7`，因此是 `-128`。注意我们在无符号类型上完成 `+ 1` 再转换观察，既看清了底层补码跳变，又避免了 C 标准中有符号直接溢出的未定义行为。

</details>

### 练习 2：逆向读码模拟——看懂 Ghidra 风格的变量与格式化输出
**请先不要运行代码**，仅靠心算推导下面这段类似反编译器输出风格的 C 程序会在终端打印出哪三行内容，然后再用 GCC 编译验证你的答案：

```c
#include <stdio.h>
#include <stdint.h>

int main(void) {
    int32_t local_10 = -5;
    uint32_t local_14 = 0x41424344U;
    char local_18 = 0x41;

    printf("A: %d | %u | 0x%08X\n", local_10, (uint32_t)local_10, (uint32_t)local_10);
    printf("B: %c | %d | 0x%02X\n", local_18, local_18, (unsigned char)local_18);
    printf("C: 0x%08X | size=%zu\n", local_14, sizeof(local_14));
    return 0;
}
```

<details><summary>点击查看参考答案与解析</summary>

实测运行输出：

```text
A: -5 | 4294967291 | 0xFFFFFFFB
B: A | 65 | 0x41
C: 0x41424344 | size=4
```

**逐行推导解析：**
1. **第 A 行**：32 位有符号补码中，`-1` 是 `0xFFFFFFFF`（无符号 `4294967295`）；那么 `-5` 就是 `0xFFFFFFFF - 4 = 0xFFFFFFFB`，对应的无符号十进制为 `4294967295 - 4 = 4294967291`。
2. **第 B 行**：`0x41` 转十进制是 `4 × 16 + 1 = 65`，在 ASCII 表中正好是大写字母 `'A'`，所以按 `%c` 输出 `A`，按 `%d` 输出 `65`，按 `0x%02X` 输出 `0x41`。
3. **第 C 行**：`local_14` 是 `uint32_t`（固定 32 位 = 4 字节），`%08X` 完整输出其 8 位十六进制 `0x41424344`（顺带一提，这四个字节分别对应 ASCII 字母 `'A'`、`'B'`、`'C'`、`'D'`！），`sizeof(local_14)` 恒为 `4`。

</details>

### 练习 3：常量只读保护与 `.rodata` 侦察实战
请编写程序 `ex3_const_recon.c`，在全局作用域定义 `const uint32_t LICENSE_MAGIC = 0xCAFEBABEU;` 与 `const char FLAG_HINT[] = "STAGE1_CONST_OK";`，在 `main` 中打印它们。请依次完成以下实验步骤：
1. 在 `main` 中尝试写一句 `LICENSE_MAGIC = 0x12345678U;`，观察 GCC 的报错提示；
2. 注释掉该非法赋值行后重新编译运行；
3. 使用 `strings` 搜索 `"STAGE1_CONST_OK"`，并用 `nm` 确认 `LICENSE_MAGIC` 与 `FLAG_HINT` 是否都带有只读段标志 `R`。

<details><summary>点击查看参考答案与解析</summary>

参考代码 `ex3_const_recon.c`：

```c
#include <stdio.h>
#include <stdint.h>

const uint32_t LICENSE_MAGIC = 0xCAFEBABEU;
const char FLAG_HINT[] = "STAGE1_CONST_OK";

int main(void) {
    // 尝试取消注释下面一行观察编译报错：
    // LICENSE_MAGIC = 0x12345678U;

    printf("Magic: 0x%08X\n", LICENSE_MAGIC);
    printf("Hint : %s\n", FLAG_HINT);
    return 0;
}
```

编译、运行与二进制侦察命令：

```bash
gcc -std=c17 -Wall -Wextra ex3_const_recon.c -o ex3_const_recon
./ex3_const_recon
strings ex3_const_recon | grep "STAGE1_CONST_OK"
nm ex3_const_recon | grep -E "LICENSE_MAGIC|FLAG_HINT"
```

实测输出：

```text
Magic: 0xCAFEBABE
Hint : STAGE1_CONST_OK
STAGE1_CONST_OK
0000000000002020 R FLAG_HINT
0000000000002010 R LICENSE_MAGIC
```

**解析要点：**
- 若取消赋值注释，GCC 会直接报 `error: assignment of read-only variable 'LICENSE_MAGIC'`，在编译期拦截非法修改；
- 编译后，两个全局 `const` 符号在 `nm` 中都清晰标注为 `R`（位于 `.rodata` 只读数据段），字符串常量无需反汇编即可被 `strings` 直接提取——这也是第 15 课实战中我们将用来对比“明文密码 vs 异或混淆密码”的重要工具手法。

</details>

<!-- NEXT_STEP_NAV_START -->
---

> ⬅️ 上一课：[C 语言环境搭建、编译流程与第一个程序](./01-env-setup-and-compilation.md) ｜ 📖 [本课目录](./README.md) ｜ ➡️ 下一课：[算术/复合赋值运算符、用户输入与数学函数](./03-operators-and-user-input.md)
