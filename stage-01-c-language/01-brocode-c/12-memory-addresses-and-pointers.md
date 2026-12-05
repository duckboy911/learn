# 第 12 课：内存地址、指针、动态堆内存（malloc/free）与大小端（Memory Addresses, Pointers, Heap & Endianness）

> 📍 **当前位置**：[首页](../../README.md) › [🧭 通关向导](../../LEARNING-PATH.md) › [阶段 1](../README.md) › [1.1 C 语言指针、堆内存与过关实战](./README.md) › 第 12 / 15 课

> | 项目 | 内容 |
> | :--- | :--- |
> | **所属阶段** | [阶段 1：C 语言基础（指针与内存）](../README.md) |
> | **所属课程** | [1.1 C 语言完整入门与过关实战 — Bro Code C Programming](./README.md)（第 12 / 15 课） |
> | **原视频 / 课程直达** | [Bro Code C Programming Full Course（03:20:55 起）](https://www.youtube.com/watch?v=87SH2Cn0s9A&t=12055s) |
> | **时长 / 章节范围** | `03:20:55–03:35:59`（原视频 15 分 04 秒，覆盖 2 个核心小节；本课按逆向工程需求深度扩展栈/堆内存布局、`malloc`/`calloc`/`realloc`/`free`、野指针/悬垂指针与大小端序） |
> | **前置知识** | 第 2 课（数据类型与字节宽度）、第 5 课（函数与参数传递）、第 7 课（数组与连续内存）、第 9 课（结构体 `struct`）、第 11 课（位运算与十六进制） |
> | **资料溯源与严谨度** | 基于本集原视频公开章节元数据与对应核心底层内存/逆向技术原理编写，原视频逐帧演示细节与画面偏移请对照原视频；针对 Bro Code 原视频未展开的堆内存管理、指针内存安全漏洞及小端序进行了系统补全。文内所有 C 代码与运行输出均在 Linux x86-64 GCC 13.3（`-std=c17 -Wall -Wextra -Werror`）下实测复现。 |

### 本课涵盖的原视频精确时间戳小节

- [`03:20:55`](https://www.youtube.com/watch?v=87SH2Cn0s9A&t=12055s) `memory addresses 📬` —— 内存、内存块（Memory Block）、取地址运算符 `&`、`%p` 打印十六进制地址以及数组在内存中的连续字节占用
- [`03:27:56`](https://www.youtube.com/watch?v=87SH2Cn0s9A&t=12476s) `pointers 👉` —— 指针变量的定义、间接寻址/解引用运算符 `*`、`NULL` 空指针习惯以及通过指针向函数传参

> **为什么第 12 课是整个阶段 1 的“逆向重中之重”？**
> 在 Python、JavaScript 等高级语言中，内存地址被刻意藏了起来；但到了 C 语言和逆向工程世界里，**CPU 根本不认识什么“变量名”和“结构体字段名”，它眼里只有两样东西：内存地址（Address）和地址里存放的字节（Bytes）**。当你未来打开 Ghidra、IDA Pro、GDB 或 x64dbg 时，满屏都是指针运算、堆分配调用 `malloc`/`free`、以及倒着排列的小端序十六进制字节。把这一课啃透，你才真正拿到了看懂反编译代码和底层调试器的“入场券”。

---

## 本节学习目标

完成本课学习并亲手编译运行全部实验后，你应当能够做到：

1. **彻底理解内存地址与指针的底层关系**：熟练区分变量的值、`&` 取地址、`*` 解引用以及指针变量自身的地址，明白为何 64 位系统下无论指向何种类型，指针本身永远占 8 字节。
2. **掌握指针传参与指针算术**：能通过指针在函数内部原地修改外部变量，并能一眼把 Ghidra / IDA 反编译中的 `*(uint64_t *)((uint8_t *)ptr + 0x08)` 还原成对应的数组下标或结构体成员。
3. **看懂 Linux 进程的栈/堆虚拟内存布局**：清楚 `.text`、`.rodata`、`.data`、`.bss`、堆（Heap，向高地址增长）与栈（Stack，向低地址增长）各自存放什么数据，并能凭地址区间特征快速定位变量出处。
4. **规范使用动态堆内存四剑客并避开四大陷阱**：正确编写 `malloc`、`calloc`、`realloc`、`free` 的全生命周期代码（判 `NULL`、临时指针接 `realloc`、释放后置 `NULL`），精确区分野指针、悬垂指针、内存泄漏与 Double-Free，理解 UAF（释放后重用）的物理成因。
5. **建立小端序（Little-Endian）条件反射**：理解 x86/x86-64 架构“低字节存低地址”的字节排布规律，能用指针强转手写内存 Hex Dump，并能将反编译代码中的十六进制魔数（如 `0x746F6F72`）秒速心算还原为 ASCII 字符串（`"root"`）。

---

## 核心英文术语对照表

| 英文术语 | 中文含义 | 本课核心理解 |
| :--- | :--- | :--- |
| **Memory Address** | 内存地址 | 内存中每个字节独一无二的编号，类似街道门牌号，通常用十六进制（如 `0x7ffc...`）表示 |
| **Pointer** | 指针 | 一种专门用来存放“另一个变量内存地址”的变量；在 64 位系统上固定占 8 字节 |
| **Address-of Operator (`&`)** | 取地址运算符 | 放在变量名前（如 `&age`），用于获取该变量在内存中的起始地址 |
| **Dereference / Indirection (`*`)** | 解引用 / 间接寻址 | 放在指针变量前（如 `*pAge`），沿着指针里存的地址“顺藤摸瓜”读写目标内存里的实际数据 |
| **Pointer Arithmetic** | 指针算术 | 对指针做加减运算（如 `p + 1`），实际前进的字节数不是 1，而是 `1 × sizeof(*p)` |
| **Null Pointer (`NULL`)** | 空指针 | 值为 `0`（不指向任何有效内存）的特殊指针，用于安全初始化与分配失败判断，绝不可解引用 |
| **Stack Memory** | 栈内存 | 函数调用时由编译器自动分配、函数返回时自动回收的后进先出（LIFO）内存区，容量小但速度极快 |
| **Heap Memory** | 堆内存 | 运行时由程序员手动向系统申请（`malloc`）并手动释放（`free`）的动态内存池，生命周期跨函数 |
| **Dynamic Memory Allocation** | 动态内存分配 | 程序运行时按需决定分配多少字节（`malloc`/`calloc`/`realloc`），无需在编译期写死大小 |
| **Wild Pointer** | 野指针 | 声明后未初始化的指针，内部残留着随机栈垃圾值，指向未知的危险内存位置 |
| **Dangling Pointer** | 悬垂指针 | 曾经指向合法内存，但目标内存已被释放（`free`）或栈帧已销毁后仍未清零的“过期指针” |
| **Memory Leak** | 内存泄漏 | 在堆上申请了内存却丢失了指针或忘记 `free`，导致进程在退出前永远无法回收这块内存 |
| **Use-After-Free (UAF)** | 释放后重用 | 通过悬垂指针继续读写已被 `free` 并可能被新对象复用的堆内存，是高危二进制安全漏洞 |
| **Endianness (Little / Big)** | 字节序（小端 / 大端） | 多字节整数在内存中的字节排列顺序；x86-64 采用小端序（低位字节放在低地址，高位字节放在高地址） |

---

## 一、内存地址（Memory Addresses）：字节编号、`&` 取地址与 `sizeof`

对应原视频 `03:20:55 memory addresses 📬`。

### 1. 把计算机内存想象成一条超长的“单字节储物柜街”

在 Bro Code 原视频中，内存（Memory）被比喻成一条按顺序编号的街道，而每一个**内存块（Memory Block）**就是街边的一个个格子：

- **内存（Memory）**：本质上是一片连续的、按字节（Byte，8 bit）线性编址的存储数组；
- **内存块（Memory Block）**：分配给单个变量用来保存数据的一个或多个连续字节（例如 `char` 占 1 个格子，`int` 占连续 4 个格子，`double` 占连续 8 个格子）；
- **内存地址（Memory Address）**：每个字节格子独一无二的编号（门牌号），在现代系统与调试器中统一用**十六进制（Hexadecimal）**表示，例如 `0x7ffc45e6cb9c`。

对于占多字节的变量（比如 4 字节的 `int c`），C 语言规定**变量的内存地址就是它所占连续字节中最低的那个首字节地址**。

### 2. 取地址运算符 `&` 与格式化占位符 `%p`

要查看任意变量在内存中的门牌号，只需在变量名前加上**取地址运算符 `&`（Address-of Operator）**，并在 `printf` 中使用专门打印指针地址的格式符 **`%p`**。

> **ISO C 严谨细节**：按照 C17 标准，`%p` 期望接收 `void *`（或 `const void *`）类型的参数。虽然直接传 `&a` 在大多数编译器上也能跑，但在开启 `-Wall -Wextra` 严格警告检查时，显式强转为 `(const void *)&a` 是最标准、零警告的专业写法。

### 3. 动手实测：观察不同类型变量与数组的地址排布

将下面的代码保存为 `demo1_memory_addresses.c`，并用 `gcc -std=c17 -Wall -Wextra -Werror demo1_memory_addresses.c -o demo1` 编译运行：

```c
#include <stdio.h>
#include <stdint.h>

int main(void) {
    // 声明不同类型的局部变量（存放在栈内存中）
    char a = 'X';
    short b = 42;
    int c = 1000;
    double d = 3.14159;

    // 声明连续数组，观察相邻元素的地址差值
    int nums[3] = {10, 20, 30};

    // 打印各变量占用的字节数（%zu 对应 sizeof 返回的 size_t）
    printf("=== 变量大小与内存地址 ===\n");
    printf("char   a : 大小 = %zu 字节, 地址 = %p\n", sizeof(a), (const void *)&a);
    printf("short  b : 大小 = %zu 字节, 地址 = %p\n", sizeof(b), (const void *)&b);
    printf("int    c : 大小 = %zu 字节, 地址 = %p\n", sizeof(c), (const void *)&c);
    printf("double d : 大小 = %zu 字节, 地址 = %p\n", sizeof(d), (const void *)&d);

    printf("\n=== int nums[3] 连续内存排布 ===\n");
    printf("整个数组 nums 占用 = %zu 字节\n", sizeof(nums));
    for (size_t i = 0; i < 3; i++) {
        printf("nums[%zu] = %d, 地址 = %p\n", i, nums[i], (const void *)&nums[i]);
    }

    // 计算相邻两个 int 元素的地址字节差
    uintptr_t diff = (uintptr_t)&nums[1] - (uintptr_t)&nums[0];
    printf("相邻元素地址差: &nums[1] - &nums[0] = %zu 字节\n", (size_t)diff);

    return 0;
}
```

**实测运行输出（Linux x86-64，每次运行因 ASLR 随机化具体前缀会略有不同）**：

```text
=== 变量大小与内存地址 ===
char   a : 大小 = 1 字节, 地址 = 0x7ffc45e6cb99
short  b : 大小 = 2 字节, 地址 = 0x7ffc45e6cb9a
int    c : 大小 = 4 字节, 地址 = 0x7ffc45e6cb9c
double d : 大小 = 8 字节, 地址 = 0x7ffc45e6cba0

=== int nums[3] 连续内存排布 ===
整个数组 nums 占用 = 12 字节
nums[0] = 10, 地址 = 0x7ffc45e6cbbc
nums[1] = 20, 地址 = 0x7ffc45e6cbc0
nums[2] = 30, 地址 = 0x7ffc45e6cbc4
相邻元素地址差: &nums[1] - &nums[0] = 4 字节
```

**用逆向眼光读上面这段输出，你能发现 3 个极其宝贵的细节**：
1. **对齐规律（Alignment）**：`a`（1 字节）在 `...cb99`，`b`（2 字节）在 `...cb9a`（2 的倍数），`c`（4 字节）在 `...cb9c`（4 的倍数），`d`（8 字节）在 `...cba0`（8 的倍数）。编译器会自动把不同宽度的变量对齐到其大小的整数倍地址上，以提高 CPU 访存速度；
2. **连续数组的精确步长**：`nums[0]` 在 `...cbbc`，`nums[1]` 在 `...cbc0`（`0xbc + 4 = 0xc0`），`nums[2]` 在 `...cbc4`（`0xc0 + 4 = 0xc4`），首尾紧贴、严丝合缝；
3. **十六进制宽度**：地址是 12 位十六进制（实际 64 位中用户态有效位为 48 位，高 16 位全 0 被 `%p` 省略了），这直接印证了我们正运行在 64 位（x86-64）架构上。

---

## 二、指针（Pointers）的本质：存放地址的变量、解引用与指针算术

对应原视频 `03:27:56 pointers 👉`。

### 1. 什么是指针？别被名字吓到！

很多人把“指针”想得很玄乎，其实它就一句话：**普通变量存“数据”，指针变量存“地址”**。

- `int age = 21;`：在内存里开辟 4 字节，里面装整数 `21`；
- `int *pAge = &age;`：在内存里开辟 **8 字节**（64 位系统），里面装的不是 `21`，而是 **`age` 的门牌号 `0x7ffc3cec17d8`**！

用 ASCII 内存图一眼看穿变量与指针的指向关系：

```text
      普通变量 age (int, 占 4 字节)                指针变量 pAge (int *, 占 8 字节)
      +---------------------------+               +-----------------------------------+
值:   |            21             |  <==========  |         0x7ffc3cec17d8            |
      +---------------------------+               +-----------------------------------+
地址:  0x7ffc3cec17d8 (&age)                       0x7ffc3cec17e0 (&pAge)

  - 读取 pAge   ---> 得到 0x7ffc3cec17d8 (也就是 &age，pAge 盒子里面装的门牌号)
  - 读取 *pAge  ---> 沿着 0x7ffc3cec17d8 找过去，打开 age 盒子，读出里面的 21！
  - 执行 *pAge = 30 ---> 沿着门牌号找过去，直接把 age 盒子里的 21 改成 30！
```

### 2. 分清符号 `*` 的两种完全不同身份

初学者最容易犯晕的就是 `*` 号在 C 代码里反复出现，记住这个铁律就不会乱：

| 出现位置 | 示例 | 含义 |
| :--- | :--- | :--- |
| **变量声明语句中** | `int *pAge = &age;` | **类型修饰符**：告诉编译器“这个变量是一个指针，它将来指向的数据类型是 `int`” |
| **普通执行表达式中** | `int x = *pAge;` 或 `*pAge = 30;` | **解引用运算符（Dereference）**：去指针记录的地址里**取出或改写**目标数据 |

此外，**指针本身的大小跟它指向什么类型毫无关系**！无论是 `char *`、`int *`、`double *` 还是指向庞大结构体的 `struct Big *`，在 64 位 Linux/Windows 上 `sizeof(任意指针)` **永远等于 8 字节**（在 32 位系统上永远等于 4 字节）——因为只要 8 字节就足以装下整个 64 位虚拟地址空间里的任意一个门牌号。

那为什么还要在声明时区分 `char *` 和 `int *` 呢？原因有两个：
1. **决定解引用时读/写几个字节**：解引用 `char *` 只读取 1 字节，解引用 `int *` 读取 4 字节，解引用 `double *` 读取 8 字节；
2. **决定指针算术的步长（Stride）**：对 `int *p` 执行 `p + 1`，地址不是加 1 字节，而是自动向前跳 **`sizeof(int) = 4` 字节**；而对 `uint8_t *q` 执行 `q + 1`，地址才严格前进 **1 字节**！

> [!WARNING]
> **指针初学者三大高频坑点**
> 1. **一行声明多个指针的语法陷阱**：写 `int* a, b;` 时，星号 `*` 在语法上只绑定紧挨着的 `a`！因此 `a` 是 `int *` 指针，而 `b` 只是普通的 `int` 变量！强烈建议星号紧贴变量名书写：`int *a, *b;` 或分成两行声明。
> 2. **解引用 `NULL` 指针必崩溃**：虚拟地址 `0x0` 所在的内存页被操作系统严格设为不可读不可写。一旦对 `NULL` 指针执行 `*p`，CPU 会立刻触发段错误（Linux 下 `Segmentation Fault (SIGSEGV)`，Windows 下 `Access Violation 0xC0000005`）。因此凡是接收外部指针的函数，解引用前务必做 `if (p == NULL)` 判空。
> 3. **别指望用 `sizeof(ptr)` 求数组长度**：只要把数组传给函数（退化为指针 `int *p`）或用 `malloc` 拿到指针，`sizeof(p)` 永远只返回指针本身的 8 字节，而不是背后缓冲区有多少字节！

### 3. 动手实测：指针基础、传址修改与 Ghidra 风格偏移访问

```c
#include <stdio.h>
#include <stdint.h>
#include <stddef.h>

// 定义一个结构体，用于观察指针成员访问与字节偏移
typedef struct {
    uint32_t id;       // 偏移 +0x00 (4 字节)
    uint32_t level;    // 偏移 +0x04 (4 字节)
    uint64_t score;    // 偏移 +0x08 (8 字节)
} Player;

// 错误示范对比：值传递（只修改副本，不影响外部原变量）
void add_bonus_by_value(int val) {
    val += 50;
    (void)val; // 仅修改函数内部的局部副本
}

// 正确做法：指针传递（通过地址直接修改调用方的内存）
void add_bonus_by_pointer(int *pVal) {
    // 习惯性先判空，防止解引用 NULL 指针引发程序崩溃
    if (pVal == NULL) {
        return;
    }
    *pVal += 50; // 解引用：取出地址里的值，加 50 后写回原地址
}

int main(void) {
    int age = 21;
    int *pAge = NULL; // 良好习惯：声明指针时若暂无目标，先初始化为 NULL
    pAge = &age;      // 让 pAge 保存变量 age 的内存地址

    printf("=== 1. 指针基础与解引用 ===\n");
    printf("age 的地址 (&age)      : %p\n", (const void *)&age);
    printf("pAge 保存的值 (pAge)   : %p\n", (const void *)pAge);
    printf("pAge 自己的地址 (&pAge): %p\n", (const void *)&pAge);
    printf("age 的值               : %d\n", age);
    printf("通过 *pAge 读出的值    : %d\n", *pAge);
    printf("sizeof(age)=%zu, sizeof(pAge)=%zu, sizeof(char*)=%zu\n",
           sizeof(age), sizeof(pAge), sizeof(char *));

    printf("\n=== 2. 传值 vs 传指针 ===\n");
    int hp = 100;
    add_bonus_by_value(hp);
    printf("值传递后 hp = %d (未被修改)\n", hp);
    add_bonus_by_pointer(&hp);
    printf("指针传递后 hp = %d (已被原地修改)\n", hp);

    printf("\n=== 3. 指针算术与 Ghidra 风格偏移访问 ===\n");
    int arr[4] = {100, 200, 300, 400};
    int *p = arr; // 数组名自动退化为指向首元素的指针 (&arr[0])
    printf("p     = %p -> *p       = %d\n", (const void *)p, *p);
    printf("p + 2 = %p -> *(p + 2) = %d (地址前进了 2 * 4 = 8 字节)\n",
           (const void *)(p + 2), *(p + 2));

    // 模拟 Ghidra 反编译中的字节偏移访问：*(uint64_t *)((uint8_t *)pHero + 0x08)
    Player hero = { .id = 1001, .level = 99, .score = 0x1122334455667788ULL };
    Player *pHero = &hero;
    uint64_t raw_score = *(uint64_t *)((uint8_t *)pHero + offsetof(Player, score));
    printf("pHero->score  = 0x%016llx\n", (unsigned long long)pHero->score);
    printf("偏移 +0x%02zx 读取 = 0x%016llx (与 pHero->score 完全等价)\n",
           offsetof(Player, score), (unsigned long long)raw_score);

    return 0;
}
```

**实测运行输出**：

```text
=== 1. 指针基础与解引用 ===
age 的地址 (&age)      : 0x7ffc3cec17d8
pAge 保存的值 (pAge)   : 0x7ffc3cec17d8
pAge 自己的地址 (&pAge): 0x7ffc3cec17e0
age 的值               : 21
通过 *pAge 读出的值    : 21
sizeof(age)=4, sizeof(pAge)=8, sizeof(char*)=8

=== 2. 传值 vs 传指针 ===
值传递后 hp = 100 (未被修改)
指针传递后 hp = 150 (已被原地修改)

=== 3. 指针算术与 Ghidra 风格偏移访问 ===
p     = 0x7ffc3cec1810 -> *p       = 100
p + 2 = 0x7ffc3cec1818 -> *(p + 2) = 300 (地址前进了 2 * 4 = 8 字节)
pHero->score  = 0x1122334455667788
偏移 +0x08 读取 = 0x1122334455667788 (与 pHero->score 完全等价)
```

> [!TIP]
> **逆向视角衔接：彻底看懂 Ghidra / IDA 满屏的“天书指针强转”**
> 在反编译没有调试符号（stripped）的二进制文件时，Ghidra 并不知道源码里曾定义过 `Player` 结构体，因此它无法还原出 `pHero->score`，只能按汇编里的真实内存偏移老实翻译成：
> ```c
> *(ulong *)((long)param_1 + 8)
> ```
> 以后只要看到类似写法，按**从内到外三步法**拆解即可瞬间还原原意：
> 1. `(long)param_1` 或 `(uint8_t *)param_1`：先把基址按**单字节**计算偏移；
> 2. `+ 8`（或 `+ 0x10`）：从结构体首地址向后跳过 8 字节（即偏移 `+0x08` 处的成员）；
> 3. 最外层的 `*(ulong *)`（或 `*(uint32_t *)`）：按 8 字节无符号整数（或 4 字节整数）读取该成员的值！
> 同样，当你看到 `*(int *)(arr + (long)i * 4)` 时，一眼就能认出它就是源码中的 `arr[i]`！

---

## 三、进程虚拟内存全景：栈（Stack）与堆（Heap）布局详解

Bro Code 原视频只演示了最基础的局部变量（全都在栈上）。但在真实程序和逆向工程中，程序运行时的内存被操作系统划分为泾渭分明的多个区域。**如果不懂内存布局，你连调试器里的一个地址代表函数代码、全局密钥还是用户输入都分不清。**

### 1. Linux x86-64 进程虚拟地址空间全景图

当一个 ELF 可执行文件在 64 位 Linux 上启动运行时，操作系统会为它分配独立的虚拟地址空间，从高地址到低地址的经典布局如下：

```text
高地址 (0x7fffffffffff 附近)
+-------------------------------------------------------------------+
|  内核空间 (Kernel Space，用户态程序无权直接访问)                   |
+-------------------------------------------------------------------+
|  命令行参数 (argv) 与环境变量 (envp)                               |
+-------------------------------------------------------------------+
|  栈区 (Stack)                                                     |
|    - 存放局部变量、函数参数、返回地址 (RIP)、保存的寄存器           |
|    - 自动管理（进入函数压栈，函数返回出栈）                         |
|                       |                                           |
|                       v   向低地址方向生长 (Stack grows DOWN)       |
|                                                                   |
|  ~~~~~~~~~~~~~~~~~~  未映射空洞区域  ~~~~~~~~~~~~~~~~~~            |
|                                                                   |
|  内存映射区 (mmap Segment)                                         |
|    - 动态共享库 (.so，如 libc.so.6)、大块 malloc 分配、文件映射     |
|                                                                   |
|  ~~~~~~~~~~~~~~~~~~  未映射空洞区域  ~~~~~~~~~~~~~~~~~~            |
|                                                                   |
|                       ^   向高地址方向生长 (Heap grows UP)         |
|                       |                                           |
|  堆区 (Heap)                                                      |
|    - 由 malloc / calloc / realloc 动态申请，由 free 手动释放       |
+-------------------------------------------------------------------+
|  .bss 段  —— 未初始化或初始化为 0 的全局变量 / static 变量         |
+-------------------------------------------------------------------+
|  .data 段 —— 已显式初始化为非零值的全局变量 / static 变量           |
+-------------------------------------------------------------------+
|  .rodata 段 —— 只读常量数据（如字符串字面量 "hello"、const 常量）   |
+-------------------------------------------------------------------+
|  .text 段  —— 编译后的 CPU 机器指令（函数代码本体，只读+可执行）    |
+-------------------------------------------------------------------+
低地址 (开启 PIE 后通常由随机基址 0x55.../0x56... 或 0x6... 起步)
```

### 2. 栈（Stack）与堆（Heap）核心对比

| 对比维度 | 栈内存（Stack） | 堆内存（Heap） |
| :--- | :--- | :--- |
| **管理方式** | 编译器自动生成指令分配与回收（移动栈指针 `RSP`） | 程序员手动调用 `malloc`/`calloc`/`realloc` 申请，手动 `free` 释放 |
| **分配速度** | 极快（通常仅需 1 条 `sub rsp, N` 指令） | 较慢（需查询堆管理器空闲链表，必要时触发系统调用 `brk`/`mmap`） |
| **容量大小** | 较小（Linux 默认通常 8 MB，Windows 默认 1 MB；超限会触发**栈溢出 Stack Overflow**） | 很大（受限于系统物理内存与虚拟内存上限，可申请数百 MB 甚至数 GB） |
| **生命周期** | 与所在函数绑定：函数一 `return`，栈帧立刻失效 | 跨函数存活：只要不 `free`（或进程未结束），数据始终有效 |
| **生长方向** | 从高地址向低地址生长（x86-64） | 主堆区从低地址向高地址生长 |
| **典型安全漏洞** | 栈缓冲区溢出（覆写返回地址劫持控制流） | 堆溢出、Use-After-Free (UAF)、Double-Free |

### 3. 动手实测：亲眼见证六大内存分区的真实地址高低

```c
#include <stdio.h>
#include <stdlib.h>
#include <stdint.h>

int g_initialized = 42;     // 已初始化全局变量 -> 存放在 .data 段
int g_uninitialized;        // 未初始化全局变量 -> 存放在 .bss 段（默认清零）

void check_stack_growth(int *caller_var_addr) {
    int callee_var = 2;     // 被调函数的局部变量 -> 位于更深的栈帧中
    printf("[栈区   Stack  ] 子函数局部变量 callee_var : %p\n", (const void *)&callee_var);
    if ((uintptr_t)&callee_var < (uintptr_t)caller_var_addr) {
        printf("  -> 验证结果: 栈地址从高向低增长 (callee < caller)\n");
    } else {
        printf("  -> 验证结果: 栈地址从低向高增长\n");
    }
}

int main(void) {
    const char *ro_str = "ReverseEngineering"; // 字符串字面量 -> .rodata 只读数据段
    int stack_var = 1;                         // main 函数局部变量 -> Stack 栈区

    // 从堆区连续申请两块 64 字节内存 -> Heap 堆区
    void *heap_a = malloc(64);
    void *heap_b = malloc(64);
    if (heap_a == NULL || heap_b == NULL) {
        free(heap_a);
        free(heap_b);
        return 1;
    }

    printf("=== Linux x86-64 进程虚拟内存各分区地址实测 ===\n");
    printf("[代码段 .text  ] main 函数入口地址         : %p\n", (void *)(uintptr_t)main);
    printf("[只读段 .rodata] 字符串字面量地址          : %p\n", (const void *)ro_str);
    printf("[数据段 .data  ] 已初始化全局变量          : %p\n", (const void *)&g_initialized);
    printf("[数据段 .bss   ] 未初始化全局变量          : %p\n", (const void *)&g_uninitialized);
    printf("[堆区   Heap   ] 第一次 malloc (heap_a)    : %p\n", heap_a);
    printf("[堆区   Heap   ] 第二次 malloc (heap_b)    : %p\n", heap_b);
    if ((uintptr_t)heap_b > (uintptr_t)heap_a) {
        printf("  -> 验证结果: 堆地址从低向高增长 (heap_b > heap_a)\n");
    }
    printf("[栈区   Stack  ] main 局部变量 stack_var   : %p\n", (const void *)&stack_var);
    check_stack_growth(&stack_var);

    // 务必成对释放堆内存
    free(heap_a);
    free(heap_b);
    heap_a = NULL;
    heap_b = NULL;
    return 0;
}
```

**实测运行输出**：

```text
=== Linux x86-64 进程虚拟内存各分区地址实测 ===
[代码段 .text  ] main 函数入口地址         : 0x599c947d224e
[只读段 .rodata] 字符串字面量地址          : 0x599c947d30bf
[数据段 .data  ] 已初始化全局变量          : 0x599c947d5010
[数据段 .bss   ] 未初始化全局变量          : 0x599c947d5018
[堆区   Heap   ] 第一次 malloc (heap_a)    : 0x599cd114d2a0
[堆区   Heap   ] 第二次 malloc (heap_b)    : 0x599cd114d2f0
  -> 验证结果: 堆地址从低向高增长 (heap_b > heap_a)
[栈区   Stack  ] main 局部变量 stack_var   : 0x7ffe6cce5f9c
[栈区   Stack  ] 子函数局部变量 callee_var : 0x7ffe6cce5f74
  -> 验证结果: 栈地址从高向低增长 (callee < caller)
```

把上面的地址从上到下连起来看：`0x599c947d224e` (`.text`) < `0x599c947d30bf` (`.rodata`) < `0x599c947d5010` (`.data`) < `0x599c947d5018` (`.bss`) < `0x599cd114d2a0` (`Heap` 向上长到 `...d2f0`) << `0x7ffe6cce5f9c` (`Stack` 向下长到 `...5f74`)——与上面的虚拟地址空间全景图 100% 吻合！（顺带留意：`heap_b - heap_a = 0x50` 即 80 字节，虽然我们只申请了 64 字节，多出的 16 字节正是 glibc 堆分配器悄悄藏在每个堆块前面的**块头元数据 Header**！）

> [!TIP]
> **逆向视角衔接：在 GDB / x64dbg 中 1 秒用地址前缀辨别数据来源**
> 以后在 64 位 Linux 调试器（GDB）中看到某个寄存器里装着一个地址，不用翻文档也能瞬间判断它的“户籍”：
> - **`0x7ffe...` / `0x7fff...`**：十有八九是**栈地址**（当前函数或上层函数的局部变量/返回地址）；
> - **`0x7f...`（非 `7ffe/7fff`）**：大概率落在 **mmap 共享库区**（如 `libc.so` 里的 `printf`/`system` 函数或超大堆块）；
> - **`0x55...` / `0x56...` / `0x59...`（无 PIE 时为 `0x40...`）**：属于**主程序映像（`.text`/`.rodata`/`.data`/`.bss`）或主堆区（Heap）**。
> 另外，在反编译中如果看到某段代码一上来就调用 `malloc(0x28)`，立刻就能锁定目标程序正在堆上创建一个总大小为 **40 字节（`0x28`）的结构体对象**，这往往是逆向还原复杂数据结构的第一把钥匙！

---

## 四、动态堆内存管理：`malloc`、`calloc`、`realloc` 与 `free`

当程序在编译前**不知道需要多大的数组**（例如读取用户传入的任意长度加密文件，或者网络服务端持续接收不确定数量的客户端连接），或者需要**把函数内部新创建的对象返回给调用者长期使用**时，就必须动用 `<stdlib.h>` 提供的动态堆内存“四剑客”：

| 函数原型 | 核心作用 | 内存是否清零？ | 失败返回值 |
| :--- | :--- | :--- | :--- |
| `void *malloc(size_t size)` | 在堆上分配 `size` 字节的连续空间 | **否**（残留未知脏数据！） | `NULL` |
| `void *calloc(size_t nmemb, size_t size)` | 分配 `nmemb` 个各占 `size` 字节的元素 | **是**（全部字节初始化为 `0`，且自动防乘法溢出） | `NULL` |
| `void *realloc(void *ptr, size_t size)` | 将已分配堆块 `ptr` 调整为 `size` 字节（原地扩展或异地搬家并复制旧数据） | **新增部分不清零**（旧数据保留） | `NULL`（**原 `ptr` 保持不变！**） |
| `void free(void *ptr)` | 将堆块归还给内存分配器（`free(NULL)` 是安全的无操作） | 不清零旧数据 | 无返回值 |

### 1. 动态堆内存的标准安全生命周期流程图

```mermaid
flowchart TD
    A["调用 malloc 或 calloc 申请堆内存"] --> B{"返回值是否为 NULL?"}
    B -- "是 (内存耗尽)" --> C["记录错误并安全退出"]
    B -- "否 (获得有效指针 p)" --> D["初始化并读写堆内存数据"]
    D --> E{"是否需要扩容或缩容?"}
    E -- "是" --> F["用临时指针 tmp 接收 realloc 结果"]
    F --> G{"tmp 是否为 NULL?"}
    G -- "是 (扩容失败)" --> H["保留原指针 p 避免泄漏并做清理"]
    G -- "否 (扩容成功)" --> I["令 p 等于 tmp 并初始化新增空间"]
    I --> D
    E -- "否 (使用完毕)" --> J["调用 free 归还堆内存"]
    J --> K["立即将指针 p 置为 NULL 防止悬垂"]
```

### 2. 动手实测：完整演练四剑客与安全扩容规范

```c
#include <stdio.h>
#include <stdlib.h>
#include <stdint.h>

typedef struct {
    uint16_t port;
    uint16_t flags;
    uint32_t packet_count;
} NetSession;

int main(void) {
    // 1. 使用 malloc 分配单个结构体（不会自动清零，必须显式初始化）
    NetSession *single = (NetSession *)malloc(sizeof(NetSession));
    if (single == NULL) {
        fprintf(stderr, "malloc 分配失败\n");
        return 1;
    }
    single->port = 443;
    single->flags = 1;
    single->packet_count = 128;
    printf("[malloc]  单条会话: port=%u, flags=%u, packets=%u (地址=%p)\n",
           single->port, single->flags, single->packet_count, (const void *)single);

    // 2. 使用 calloc 分配 2 个元素并自动全部字节清零
    size_t capacity = 2;
    NetSession *list = (NetSession *)calloc(capacity, sizeof(NetSession));
    if (list == NULL) {
        fprintf(stderr, "calloc 分配失败\n");
        free(single);
        return 1;
    }
    printf("[calloc]  自动清零检查: list[0].port=%u, list[1].packet_count=%u\n",
           list[0].port, list[1].packet_count);

    // 填充前 2 条记录
    list[0] = (NetSession){ .port = 22,  .flags = 1, .packet_count = 15 };
    list[1] = (NetSession){ .port = 80,  .flags = 1, .packet_count = 90 };

    // 3. 使用 realloc 安全扩容到 4 个元素（绝不能直接 list = realloc(list, ...)！）
    size_t new_capacity = 4;
    NetSession *tmp = (NetSession *)realloc(list, new_capacity * sizeof(NetSession));
    if (tmp == NULL) {
        // 如果扩容失败，旧内存 list 依然完好，可安全清理而不泄漏
        fprintf(stderr, "realloc 扩容失败，保留原数据并退出\n");
        free(list);
        free(single);
        return 1;
    }
    list = tmp; // 扩容成功后再更新原指针
    capacity = new_capacity;

    // 注意：realloc 新增的后半部分空间（索引 2, 3）不会被清零，必须手工初始化！
    list[2] = (NetSession){ .port = 8080, .flags = 2, .packet_count = 310 };
    list[3] = (NetSession){ .port = 3306, .flags = 0, .packet_count = 42 };

    printf("\n[realloc] 扩容至 %zu 条会话后的全部记录:\n", capacity);
    for (size_t i = 0; i < capacity; i++) {
        printf("  list[%zu] -> port=%-4u flags=%u packets=%u\n",
               i, list[i].port, list[i].flags, list[i].packet_count);
    }

    // 4. 使用 free 归还所有动态内存，并立即置 NULL 防止悬垂指针
    free(list);
    list = NULL;
    free(single);
    single = NULL;
    printf("\n[free]    所有堆内存已安全释放并置为 NULL。\n");

    return 0;
}
```

**实测运行输出**：

```text
[malloc]  单条会话: port=443, flags=1, packets=128 (地址=0x6216f04662a0)
[calloc]  自动清零检查: list[0].port=0, list[1].packet_count=0

[realloc] 扩容至 4 条会话后的全部记录:
  list[0] -> port=22   flags=1 packets=15
  list[1] -> port=80   flags=1 packets=90
  list[2] -> port=8080 flags=2 packets=310
  list[3] -> port=3306 flags=0 packets=42

[free]    所有堆内存已安全释放并置为 NULL。
```

> [!WARNING]
> **动态堆内存管理两大致命误区**
> 1. **直接用 `list = realloc(list, new_size);` 覆写原指针**：一旦系统内存不足导致 `realloc` 返回 `NULL`，原来的地址会被 `NULL` 彻底覆盖丢失，原本那块尚未释放的内存就再也无法 `free`，瞬间酿成内存泄漏！永远必须先用临时变量 `tmp` 接住返回值，确认 `tmp != NULL` 后再赋给 `list`。
> 2. **把非法地址交给 `free()`**：`free()` **只能**释放由 `malloc`/`calloc`/`realloc` 返回的**原始首地址**（或者 `NULL`）。绝对不能 `free` 栈上变量的地址（`int x; free(&x);`），也不能把指针移动后再释放（`int *p = malloc(16); p++; free(p);`）——这会破坏堆块头元数据，立即触发 `free(): invalid pointer` 崩溃！

---

## 五、指针四大安全陷阱：野指针、悬垂指针、内存泄漏与 Double-Free

C 语言把内存管理的全权交给了程序员，没有垃圾回收器（GC）替你兜底。下面这四个经典内存 Bug 不仅是初学者写 C 代码最常踩的雷，更是二进制安全与漏洞挖掘（Pwn / 漏洞分析）中永恒的主角：

### 1. 四大陷阱精准辨析

| 缺陷类型 | 英文名 | 典型成因（反面代码片段） | 危害与后果 | 规范防线 |
| :--- | :--- | :--- | :--- | :--- |
| **野指针** | Wild Pointer | `int *p; *p = 10;`（声明指针后根本没初始化就去读写） | `p` 装着随机栈垃圾，随机破坏内存或直接段错误崩溃 | 声明指针一律立刻初始化（`int *p = NULL;` 或指向明确对象） |
| **悬垂指针** | Dangling Pointer | ① `free(p);` 后未置 `NULL` 继续使用 `p`；② 函数返回栈局部变量的地址 `return &local;` | 指针指向的旧房子已被收回或租给了别人，读写会篡改新对象数据（即 **UAF**） | ① `free(p); p = NULL;` 成对出现；② 绝不返回栈局部变量的指针 |
| **内存泄漏** | Memory Leak | 函数里 `malloc` 后中途 `return` 忘记 `free`，或指针被新地址覆写 | 长时间运行的程序内存占用一路飙升，最终被系统 OOM Killer 强杀 | 每个分配点都明确唯一归属权与所有异常退出分支的清理路径 |
| **双重释放** | Double-Free | 对同一块堆地址连续执行两次 `free(p); free(p);`（期间未置 `NULL`） | 破坏堆分配器空闲链表，轻则崩溃（`double free detected`），重则被攻击者利用构造任意地址写 | 释放后立刻 `p = NULL;`（因为 C 标准保证 `free(NULL)` 绝对安全） |

### 2. 安全实验：不触发崩溃，亲眼看清堆块复用（UAF 的底层物理机制）

下面这段代码完全遵循 ISO C 标准、**绝不触发任何未定义行为或崩溃**，但能让你直观看到 Linux glibc 堆分配器是如何**立刻把刚 `free` 掉的同一块地址重新分给下一个新对象**的：

```c
#include <stdio.h>
#include <stdlib.h>
#include <stdint.h>
#include <string.h>

typedef struct {
    char username[16];
    int is_admin;
} UserToken;

int main(void) {
    // 1. 申请一个普通用户令牌对象
    UserToken *old_user = (UserToken *)malloc(sizeof(UserToken));
    if (old_user == NULL) {
        return 1;
    }
    strncpy(old_user->username, "guest", sizeof(old_user->username) - 1);
    old_user->username[sizeof(old_user->username) - 1] = '\0';
    old_user->is_admin = 0;

    // 仅记录旧地址的数值（用于安全观察，之后不通过旧指针解引用）
    uintptr_t old_addr = (uintptr_t)old_user;
    printf("[步骤 1] 分配 old_user: 地址 = 0x%lx, user=%s, is_admin=%d\n",
           (unsigned long)old_addr, old_user->username, old_user->is_admin);

    // 2. 释放 old_user —— 正确做法：释放后立即置 NULL
    free(old_user);
    old_user = NULL; // 若忘记这一行，old_user 就变成了悬垂指针（Dangling Pointer）！
    printf("[步骤 2] free(old_user) 完成，并将 old_user 置为 NULL\n");

    // 3. 紧接着再申请一个相同大小的堆对象（观察分配器的内存复用机制）
    UserToken *new_admin = (UserToken *)malloc(sizeof(UserToken));
    if (new_admin == NULL) {
        return 1;
    }
    strncpy(new_admin->username, "root", sizeof(new_admin->username) - 1);
    new_admin->username[sizeof(new_admin->username) - 1] = '\0';
    new_admin->is_admin = 1;

    uintptr_t new_addr = (uintptr_t)new_admin;
    printf("[步骤 3] 分配 new_admin: 地址 = 0x%lx, user=%s, is_admin=%d\n",
           (unsigned long)new_addr, new_admin->username, new_admin->is_admin);

    if (old_addr == new_addr) {
        printf("[关键观察] 堆分配器立即复用了同一地址 (0x%lx)！\n", (unsigned long)new_addr);
        printf("           如果步骤 2 没把 old_user 置 NULL 且后续误用它，就会读写到 new_admin 的数据（即 UAF 漏洞原理）！\n");
    } else {
        printf("[关键观察] 本次分配器返回了新地址 (旧 0x%lx vs 新 0x%lx)。\n",
               (unsigned long)old_addr, (unsigned long)new_addr);
    }

    free(new_admin);
    new_admin = NULL;
    return 0;
}
```

**实测运行输出**：

```text
[步骤 1] 分配 old_user: 地址 = 0x6144501d22a0, user=guest, is_admin=0
[步骤 2] free(old_user) 完成，并将 old_user 置为 NULL
[步骤 3] 分配 new_admin: 地址 = 0x6144501d22a0, user=root, is_admin=1
[关键观察] 堆分配器立即复用了同一地址 (0x6144501d22a0)！
           如果步骤 2 没把 old_user 置 NULL 且后续误用它，就会读写到 new_admin 的数据（即 UAF 漏洞原理）！
```

看到了吗？为了追求高性能，现代堆分配器（例如 Linux glibc 的 `tcache` / `fastbin`）采用后进先出策略缓存刚刚归还的空闲块——`old_user` 释放的 `0x6144501d22a0` 一秒后就原封不动地分给了 `new_admin`！

> [!IMPORTANT]
> **逆向与漏洞分析视角：为什么 UAF（Use-After-Free）这么值钱？**
> 结合上面的实验设想一下：如果在真实浏览器、内核驱动或桌面客户端里，模块 A 释放了对象 `old_user` 却忘了清空指针（悬垂指针），随后模块 B 申请了同尺寸的高权限对象（或者包含**函数指针**的对象）正好占住了同一个地址 `0x6144501d22a0`。当攻击者诱导程序通过旧的 `old_user` 指针修改字段时，实际上就悄无声息地篡改了新对象的 `is_admin` 甚至函数指针，进而实现提权或任意代码执行！这也是为什么在后续代码审计与二进制逆向时，凡是看到 `free()` 之后没把全局指针/结构体成员清零的地方，安全研究员都会立刻亮起红灯。

---

## 六、字节序（Endianness）：为什么内存里的数字是“倒着存”的？（Little-Endian 小端序）

这是每一位逆向新手打开调试器内存窗口时遇到的**第一个灵魂暴击**：明明程序里写的是 `uint32_t magic = 0x12345678;`，为什么在 GDB / x64dbg 的十六进制视图里看到的 4 个字节却是 `78 56 34 12`？！

### 1. 小端序（Little-Endian）vs 大端序（Big-Endian）

一个单字节（如 `0x78`）不存在字节序问题；但一个多字节整数（2 字节 `short`、4 字节 `int`、8 字节 `uint64_t`）需要拆成多个连续字节放进内存里，这就涉及**最高有效字节（MSB，Most Significant Byte）**和**最低有效字节（LSB，Least Significant Byte）**谁放低地址的问题：

以 4 字节整数 `0x12345678` 为例（其中 `0x12` 是最高有效字节 MSB，`0x78` 是最低有效字节 LSB）：

```text
原始数值:  0x  12    34    56    78
               ^                 ^
           最高有效字节(MSB)  最低有效字节(LSB)

--------------------------------------------------------------------------
方式 A：大端序 (Big-Endian) —— 符合人类从左到右阅读习惯（网络字节序采用此方式）
        "高位字节放低地址，低位字节放高地址"

内存地址:   低地址 +0      +1      +2      +3 高地址
          +------+------+------+------+
内存字节:  | 0x12 | 0x34 | 0x56 | 0x78 |
          +------+------+------+------+

--------------------------------------------------------------------------
方式 B：小端序 (Little-Endian) —— x86 / x86-64 / 主流 ARM 手机与桌面端采用此方式
        "低位字节放低地址，高位字节放高地址"（口诀：小小小 —— 小端、低字节、低地址）

内存地址:   低地址 +0      +1      +2      +3 高地址
          +------+------+------+------+
内存字节:  | 0x78 | 0x56 | 0x34 | 0x12 |
          +------+------+------+------+
```

**特别提醒两个容易混淆的细节**：
1. **字节序只反转“字节与字节之间”的顺序，绝不反转单个字节内部 8 个比特（bit）的顺序**！也就是说 `0x78` 依然是 `0x78`，不会变成 `0x87`；
2. **字符串（`char[]`）不受大小端影响**！因为字符串是由一个个 1 字节的 `char` 组成的数组，`"ABCD"` 在大小端机器内存里**永远**都是 `41 42 43 44`。但如果你用 `uint32_t` 一口气读取这 4 个字节，在小端机器上读出的整数值就变成了 `0x44434241`！

### 2. 动手实测：手写内存 Hex Dump 与字节序检测工具

C 标准允许我们将任意变量的地址强转为 `const uint8_t *`（即按无符号单字节指针视角），从而像调试器的内存查看器一样把任何数据的底层原始字节原形毕露地打印出来：

```c
#include <stdio.h>
#include <stdint.h>

// 通用内存十六进制转储函数（Hex Dump）：按字节地址从低到高打印
void hexdump(const void *ptr, size_t len) {
    const uint8_t *bytes = (const uint8_t *)ptr;
    for (size_t i = 0; i < len; i++) {
        printf("偏移 +%zu (%p): 0x%02X", i, (const void *)(bytes + i), bytes[i]);
        // 如果是可打印 ASCII 字符，顺便展示字符形态
        if (bytes[i] >= 0x20 && bytes[i] <= 0x7E) {
            printf("  '%c'", bytes[i]);
        }
        printf("\n");
    }
}

// 运行时判断当前 CPU 是否为小端序（Little-Endian）
int is_little_endian(void) {
    uint16_t probe = 0x0001; // 低字节是 0x01，高字节是 0x00
    const uint8_t *first_byte = (const uint8_t *)&probe;
    return (*first_byte == 0x01); // 低地址存放低字节 0x01 -> 小端序
}

int main(void) {
    printf("当前平台字节序检测: %s\n\n",
           is_little_endian() ? "Little-Endian (小端序)" : "Big-Endian (大端序)");

    // 实验 1：观察 0x12345678 在内存中的真实字节排布
    uint32_t magic = 0x12345678;
    printf("=== 实验 1：uint32_t magic = 0x%08X 的逐字节内存布局 ===\n", magic);
    hexdump(&magic, sizeof(magic));

    // 实验 2：揭秘反编译代码中常见的“神秘十六进制常量”
    // 'r'=0x72, 'o'=0x6F, 'o'=0x6F, 't'=0x74 -> 小端合并为 0x746F6F72
    uint32_t secret_word = 0x746F6F72;
    printf("\n=== 实验 2：uint32_t secret_word = 0x%08X 的逐字节解析 ===\n", secret_word);
    hexdump(&secret_word, sizeof(secret_word));

    return 0;
}
```

**实测运行输出**：

```text
当前平台字节序检测: Little-Endian (小端序)

=== 实验 1：uint32_t magic = 0x12345678 的逐字节内存布局 ===
偏移 +0 (0x7ffe28eb5bf0): 0x78  'x'
偏移 +1 (0x7ffe28eb5bf1): 0x56  'V'
偏移 +2 (0x7ffe28eb5bf2): 0x34  '4'
偏移 +3 (0x7ffe28eb5bf3): 0x12

=== 实验 2：uint32_t secret_word = 0x746F6F72 的逐字节解析 ===
偏移 +0 (0x7ffe28eb5bf4): 0x72  'r'
偏移 +1 (0x7ffe28eb5bf5): 0x6F  'o'
偏移 +2 (0x7ffe28eb5bf6): 0x6F  'o'
偏移 +3 (0x7ffe28eb5bf7): 0x74  't'
```

> [!TIP]
> **逆向视角衔接：大小端序在反编译、文件头与抓包中的三大高频场景**
> 1. **反编译代码里的“内联字符串常量”**：GCC/Clang 开启优化后，常常把给栈上局部数组赋短字符串（比如 `strcpy(buf, "root")`）直接优化成一条 4 字节整数赋值 `*(uint32_t *)buf = 0x746F6F72;`。在 Ghidra / IDA 中遇到全由 `0x20–0x7E` 字节组成的奇怪十六进制数时，记得**从右往左每两位一拆**（`72 6F 6F 74`），往往藏着硬编码密码、域名或 Flag！
> 2. **二进制文件魔数（Magic Bytes）**：Windows 可执行文件 PE 头开头两字节是 `'M' 'Z'`（`4D 5A`），在 x86 小端视角下作为 `uint16_t` 读出来是 `0x5A4D`；Linux ELF 文件头前 4 字节是 `7F 45 4C 46`（`\x7fELF`），作为 `uint32_t` 读出来是 `0x464C457F`。
> 3. **网络协议抓包（Network Byte Order）**：TCP/IP 协议规定网络传输统一采用**大端序**！例如 HTTP 的 8080 端口（`0x1F90`），在 Wireshark 抓包中看到的是 `1F 90`，但在 x86 内存的 `uint16_t` 整数里直接存却是 `90 1F`，因此 C 网络编程中到处都是 `htons()`（Host to Network Short）和 `ntohs()` 字节序转换函数。

---

## 课后动手小练习

请尽量先不看参考答案，独立思考并亲手在终端里用 `gcc -std=c17 -Wall -Wextra` 敲出代码验证！

### 练习 1：Ghidra 反编译视角——从字节偏移反推 C 结构体定义

假设你在 Ghidra 反编译某个软件授权校验函数时，看到了下面一段毫无变量名的伪代码（运行在 Linux x86-64 下，`param_1` 是一个指向某个结构体的指针）：

```c
// 反编译伪代码片段
if (*(uint32_t *)((uint8_t *)param_1 + 0x00) != 0xCAFEBABE) return 0;
if (*(uint32_t *)((uint8_t *)param_1 + 0x04) < 2)           return 0;
uint64_t seed = *(uint64_t *)((uint8_t *)param_1 + 0x08);
uint16_t max_try = *(uint16_t *)((uint8_t *)param_1 + 0x10);
```

请思考并编写一段 C 代码验证：
1. 还原出最合理的 `typedef struct { ... } LicenseHeader;` 定义（包含前 4 个成员的名称与精确宽度类型）；
2. 即使你再在末尾补一个 `uint16_t reserved;`（偏移 `+0x12`，共占 20 字节），`sizeof(LicenseHeader)` 究竟是 20 字节还是 24 字节？为什么？用 `offsetof` 和字节偏移指针验证你的推断。

<details>
<summary>点击查看参考答案与解析</summary>

**逆向推演**：
- 偏移 `+0x00` 读 `uint32_t`（4 字节）并与 `0xCAFEBABE` 比较 -> 字段 `uint32_t magic;`（占用 `0x00..0x03`）；
- 偏移 `+0x04` 读 `uint32_t`（4 字节）并与 `2` 比较 -> 字段 `uint32_t version;`（占用 `0x04..0x07`）；
- 偏移 `+0x08` 读 `uint64_t`（8 字节） -> 字段 `uint64_t key_seed;`（占用 `0x08..0x0F`，天然 8 字节对齐）；
- 偏移 `+0x10` 读 `uint16_t`（2 字节） -> 字段 `uint16_t retry_max;`（占用 `0x10..0x11`）；
- **对齐关键点**：因为结构体中对齐要求最大的成员是 `uint64_t`（8 字节对齐），整个结构体的 `sizeof` 必须是 **8 的整数倍**。前 20 字节（`0x14`）不是 8 的倍数，编译器会在结构体尾部自动补齐 4 字节填充（Trailing Padding），所以 `sizeof(LicenseHeader) = 24`（`0x18`）字节！

**验证代码**：
```c
#include <stdio.h>
#include <stdint.h>
#include <stddef.h>

typedef struct {
    uint32_t magic;      // 偏移 +0x00 (4 字节)
    uint32_t version;    // 偏移 +0x04 (4 字节)
    uint64_t key_seed;   // 偏移 +0x08 (8 字节)
    uint16_t retry_max;  // 偏移 +0x10 (2 字节)
    uint16_t reserved;   // 偏移 +0x12 (2 字节，末尾还会自动补齐 4 字节尾填充)
} LicenseHeader;

int main(void) {
    LicenseHeader hdr = {
        .magic = 0xCAFEBABEU,
        .version = 2U,
        .key_seed = 0x1122334455667788ULL,
        .retry_max = 5U,
        .reserved = 0U
    };
    const uint8_t *base = (const uint8_t *)&hdr;

    printf("结构体总大小 sizeof(LicenseHeader) = %zu (0x%zx) 字节\n",
           sizeof(LicenseHeader), sizeof(LicenseHeader));
    printf("offsetof(magic)     = +0x%02zx -> 值 = 0x%08X\n",
           offsetof(LicenseHeader, magic), *(const uint32_t *)(base + 0x00));
    printf("offsetof(version)   = +0x%02zx -> 值 = %u\n",
           offsetof(LicenseHeader, version), *(const uint32_t *)(base + 0x04));
    printf("offsetof(key_seed)  = +0x%02zx -> 值 = 0x%016llX\n",
           offsetof(LicenseHeader, key_seed),
           (unsigned long long)*(const uint64_t *)(base + 0x08));
    printf("offsetof(retry_max) = +0x%02zx -> 值 = %u\n",
           offsetof(LicenseHeader, retry_max), *(const uint16_t *)(base + 0x10));

    return 0;
}
```

**实测运行输出**：
```text
结构体总大小 sizeof(LicenseHeader) = 24 (0x18) 字节
offsetof(magic)     = +0x00 -> 值 = 0xCAFEBABE
offsetof(version)   = +0x04 -> 值 = 2
offsetof(key_seed)  = +0x08 -> 值 = 0x1122334455667788
offsetof(retry_max) = +0x10 -> 值 = 5
```

</details>

---

### 练习 2：手写自动扩容的动态数组（二级指针 + `realloc` 防泄漏）

请编写一个函数 `int push_key(uint32_t **arr_ptr, size_t *len, size_t *cap, uint32_t val)`：
1. 当 `*len == *cap` 时，将容量初始化为 2 或扩大为原来的 2 倍；
2. 必须使用临时指针接住 `realloc` 返回值，扩容失败返回 `-1` 且不能丢失原数组指针；
3. 在 `main` 中连续压入 5 个十六进制密钥 `{0x1A2B, 0x3C4D, 0x5E6F, 0x7788, 0x99AA}`，观察自动扩容日志，最后安全 `free` 并置 `NULL`。

> **提示**：为什么第一个参数必须是二级指针 `uint32_t **arr_ptr` 而不是 `uint32_t *arr`？因为 `realloc` 搬家后会改变堆块的首地址，只有把调用方指针变量自身的地址（`&keys`）传进去，函数才能修改外部 `keys` 的指向！

<details>
<summary>点击查看参考答案与解析</summary>

**参考实现**：
```c
#include <stdio.h>
#include <stdlib.h>
#include <stdint.h>

// 向动态数组追加元素，容量不足时按 2 倍安全扩容
int push_key(uint32_t **arr_ptr, size_t *len, size_t *cap, uint32_t val) {
    if (arr_ptr == NULL || len == NULL || cap == NULL) {
        return -1;
    }
    if (*len == *cap) {
        size_t new_cap = (*cap == 0) ? 2 : (*cap * 2);
        // 巧妙点：当 *arr_ptr 为 NULL 时，C 标准规定 realloc(NULL, size) 等价于 malloc(size)！
        uint32_t *tmp = (uint32_t *)realloc(*arr_ptr, new_cap * sizeof(uint32_t));
        if (tmp == NULL) {
            return -1; // 扩容失败时原指针 *arr_ptr 依然有效，调用方可安全 free
        }
        *arr_ptr = tmp;
        *cap = new_cap;
        printf("[扩容] 容量更新为 %zu\n", *cap);
    }
    (*arr_ptr)[*len] = val;
    (*len)++;
    return 0;
}

int main(void) {
    uint32_t *keys = NULL;
    size_t len = 0;
    size_t cap = 0;

    uint32_t sample_inputs[5] = {0x1A2B, 0x3C4D, 0x5E6F, 0x7788, 0x99AA};
    for (size_t i = 0; i < 5; i++) {
        if (push_key(&keys, &len, &cap, sample_inputs[i]) != 0) {
            fprintf(stderr, "内存分配失败\n");
            free(keys);
            keys = NULL;
            return 1;
        }
    }

    printf("共存储 %zu 个密钥（当前容量 %zu）:\n", len, cap);
    for (size_t i = 0; i < len; i++) {
        printf("  keys[%zu] = 0x%04X\n", i, keys[i]);
    }

    free(keys);
    keys = NULL;
    return 0;
}
```

**实测运行输出**：
```text
[扩容] 容量更新为 2
[扩容] 容量更新为 4
[扩容] 容量更新为 8
共存储 5 个密钥（当前容量 8）:
  keys[0] = 0x1A2B
  keys[1] = 0x3C4D
  keys[2] = 0x5E6F
  keys[3] = 0x7788
  keys[4] = 0x99AA
```

</details>

---

### 练习 3：小端序解谜——破译反编译中的硬编码 Flag

在某道 CTF 逆向入门题（x86-64 小端架构）的 Ghidra 反编译窗口中，你看到程序向局部字符缓冲区连续写入了两个神秘的十六进制立即数：

```c
uint32_t part1 = 0x67616C66U;
uint64_t part2 = 0x7D34365F3638787BULL;
```

1. **先手算**：不写代码，把 `part1` 和 `part2` 按小端序从最低字节（最右侧两位）开始逐字节拆开，对照 ASCII 表（提示：`'0'=0x30`, `'a'=0x61`, `'_'=0x5F`, `'{'=0x7B`, `'}'=0x7D`）拼出隐藏的完整字符串；
2. **再用 C 验证**：利用 `memcpy` 将这两个整数按原始内存字节拼接到一个 `char decoded[13]` 中并补上 `'\0'`，打印逐字节十六进制和最终明文。

<details>
<summary>点击查看参考答案与解析</summary>

**手工小端拆解**：
- `part1 = 0x67616C66` 从右往左每字节拆分：
  - `0x66` = `'f'`
  - `0x6C` = `'l'`
  - `0x61` = `'a'`
  - `0x67` = `'g'`
  - 拼接结果：`"flag"`
- `part2 = 0x7D34365F3638787B` 从右往左每字节拆分：
  - `0x7B` = `'{'`
  - `0x78` = `'x'`
  - `0x38` = `'8'`
  - `0x36` = `'6'`
  - `0x5F` = `'_'`
  - `0x36` = `'6'`
  - `0x34` = `'4'`
  - `0x7D` = `'}'`
  - 拼接结果：`"{x86_64}"`
- 完整 Flag：**`flag{x86_64}`**！

**验证代码**：
```c
#include <stdio.h>
#include <stdint.h>
#include <string.h>

int main(void) {
    // 模拟在 x86-64 反编译代码中看到的两个小端序魔数常量
    uint32_t part1 = 0x67616C66U;             // "flag"
    uint64_t part2 = 0x7D34365F3638787BULL;   // "{x86_64}"

    // 准备一个 13 字节缓冲区（4 + 8 + 1 个 '\0' 终止符）
    char decoded[13];
    memcpy(decoded, &part1, sizeof(part1));
    memcpy(decoded + sizeof(part1), &part2, sizeof(part2));
    decoded[12] = '\0';

    printf("part1 原始字节: ");
    const uint8_t *p1 = (const uint8_t *)&part1;
    for (size_t i = 0; i < sizeof(part1); i++) {
        printf("%02X ", p1[i]);
    }
    printf("\n");

    printf("part2 原始字节: ");
    const uint8_t *p2 = (const uint8_t *)&part2;
    for (size_t i = 0; i < sizeof(part2); i++) {
        printf("%02X ", p2[i]);
    }
    printf("\n");

    printf("拼接还原的字符串: %s\n", decoded);
    return 0;
}
```

**实测运行输出**：
```text
part1 原始字节: 66 6C 61 67 
part2 原始字节: 7B 78 38 36 5F 36 34 7D 
拼接还原的字符串: flag{x86_64}
```

</details>

<!-- NEXT_STEP_NAV_START -->
---

> ⬅️ 上一课：[位运算（AND / OR / XOR / 位移）——逆向加密基础](./11-bitwise-operators.md) ｜ 📖 [本课目录](./README.md) ｜ ➡️ 下一课：[C 语言文件读写操作](./13-file-io-in-c.md)
