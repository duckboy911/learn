# 第 7 课：一维数组、二维数组与字符串数组（Arrays, 2D Arrays & Array of Strings）

> 📍 **当前位置**：[首页](../../README.md) › [🧭 通关向导](../../LEARNING-PATH.md) › [阶段 1](../README.md) › [1.1 C 语言指针、堆内存与过关实战](./README.md) › 第 7 / 15 课

> | 项目 | 内容 |
> | :--- | :--- |
> | **所属阶段** | [阶段 1：C 语言基础（指针与内存）](../README.md) |
> | **所属课程** | [1.1 C 语言完整入门与过关实战 — Bro Code C Programming](./README.md)（第 7 / 15 课） |
> | **原视频 / 课程直达** | [Bro Code C Programming Full Course（02:09:14 起）](https://www.youtube.com/watch?v=87SH2Cn0s9A&t=7754s) |
> | **时长 / 章节范围** | `02:09:14–02:28:52`（共 19 分 38 秒，覆盖 4 个核心小节） |
> | **前置知识** | 第 2 课（数据类型与字节宽度）、第 5 课（函数与参数传递）、第 6 课（`for` 循环、嵌套循环与 `<string.h>`） |
> | **资料溯源与严谨度** | 基于 Bro Code 原视频公开章节元数据与 ISO C17 标准编写，并补充逆向工程内存布局与反编译视角；所有 C 代码与运行输出均在 Linux x86-64 GCC 13 (`-std=c17 -Wall -Wextra`) 环境下实测验证，原视频具体演示画面细节请对照原视频核对。 |

### 本课涵盖的原视频精确时间戳小节

- [`02:09:14`](https://www.youtube.com/watch?v=87SH2Cn0s9A&t=7754s) `arrays 🗃️` —— 一维数组的声明、初始化与 0 基下标访问
- [`02:13:46`](https://www.youtube.com/watch?v=87SH2Cn0s9A&t=8026s) `print an array with loop 🔃` —— 使用 `sizeof` 动态计算长度与 `for` 循环遍历数组
- [`02:18:26`](https://www.youtube.com/watch?v=87SH2Cn0s9A&t=8306s) `2D arrays ⬜` —— 二维数组的定义、行优先内存模型与嵌套循环遍历
- [`02:25:58`](https://www.youtube.com/watch?v=87SH2Cn0s9A&t=8758s) `array of strings🧵` —— 用二维字符数组保存字符串列表与 `strcpy` 修改技巧

---

## 本节学习目标

完成本课学习并亲手敲完所有示例后，你应当能够做到：

1. **掌握一维数组的声明、初始化与访问**：理解 C 语言数组“同类型、定长度、内存连续”的三大核心特征，并能通过公式 `基址 + 下标 × 元素大小` 心算任意元素的字节偏移。
2. **熟练用 `sizeof` 与循环安全遍历数组**：掌握 `sizeof(arr) / sizeof(arr[0])` 动态求长度的惯用法，清楚数组越界和函数传参时 `sizeof` 失效的底层原因。
3. **穿透二维数组的“矩阵假象”**：理解物理内存本质上是一维线性的，掌握行优先（Row-major Order）展开规律，能用嵌套循环读写二维数组并计算行列维度。
4. **正确操作字符串数组并建立逆向直觉**：理解 `char table[N][M]` 在内存中的定长分块与 `'\0'` 填充布局，懂得用 `strcpy` / `memcpy` 安全修改字符串，并能在未来 Ghidra / IDA 反编译代码中一眼识别出数组访问、二维矩阵展平以及字符串缺少终止符引发的串读泄漏。

---

## 核心英文术语对照表

| 英文术语 | 中文含义 | 本课核心理解 |
| :--- | :--- | :--- |
| **Array** | 数组 | 内存中一段连续分配、专门存放多个相同数据类型元素的数据结构 |
| **Element** | 元素 | 数组中每一个独立的数据项，所有元素占用完全相同的字节数 |
| **Index / Subscript** | 下标 / 索引 | 方括号 `[]` 内的非负整数，本质是“距离数组首元素的步长倍数” |
| **Zero-based Indexing** | 0 基索引 | C 语言数组从 `0` 开始编号，因为首元素距离首地址的偏移量正好是 `0` |
| **Contiguous Memory** | 连续内存 | 数组的全部元素在物理地址上首尾紧挨，中间没有任何缝隙 |
| **sizeof Operator** | `sizeof` 运算符 | 编译期求值的单目运算符，返回类型或变量占用的字节数（类型为 `size_t`） |
| **Array Decay** | 数组退化 | 数组传入函数或参与多数表达式时，自动退化为指向首元素的指针 |
| **2D Array** | 二维数组 | “数组的数组”，逻辑上像表格或矩阵，物理上仍按行连续排成一条直线 |
| **Row-major Order** | 行优先存储 | C 语言二维数组的内存排布方式：先完整放完第 0 行所有列，再紧接第 1 行 |
| **Array of Strings** | 字符串数组 | 在 C 基础语法中表现为 `char arr[行][列]` 二维字符数组，每行以 `'\0'` 结尾 |
| **Out-of-Bounds (OOB)** | 数组越界 | 使用负数或大于等于数组长度的下标访问内存，C 语言默认不做运行时拦截 |
| **Buffer Overflow** | 缓冲区溢出 | 向数组写入超过其容量的数据，覆写相邻内存的严重安全漏洞 |

---

## 一、一维数组（Arrays）：内存中紧密排布的同类型“储物格”

对应原视频 `02:09:14 arrays 🗃️`。

假设你要记录 5 件商品的价格。如果没有数组，你可能得声明 `price1`、`price2`、`price3`、`price4`、`price5` 五个零散的变量——不仅命名繁琐，而且无法用 `for` 循环统一遍历统计。**数组（Array）** 就是把一批**数据类型完全相同**的变量打包成一整排紧挨着的储物格，并用同一个名字加上编号（下标）来管理。

### 1. 声明与初始化的四种常见写法

在 C 语言中，数组一旦在栈上定义，其**容量（元素个数）和元素类型就固定不变**：

```c
// 写法 1：显式指定长度并完整初始化
double prices1[5] = {5.0, 10.0, 15.0, 25.0, 20.0};

// 写法 2：省略方括号里的数字，让编译器自动数出元素个数（这里自动推导为 5）
double prices2[] = {5.0, 10.0, 15.0, 25.0, 20.0};

// 写法 3：先声明大小，后续再逐个按索引赋值
double prices3[5];
prices3[0] = 5.0;
prices3[1] = 10.0;

// 写法 4：部分初始化——未显式赋值的剩余元素会被编译器自动补 0
double prices4[5] = {5.0, 10.0}; // 实际内容为 {5.0, 10.0, 0.0, 0.0, 0.0}
```

需要注意一个初学者最容易忽略的细节：**如果使用写法 3 只声明 `double prices3[5];` 而不初始化，数组内部装的并不是 `0`，而是这块栈内存上残留的随机脏数据（Garbage Values）**。想要一键全部清零，C 语言最经典的简写是 `double prices[5] = {0};`。

### 2. 为什么下标从 0 开始？——连续内存与寻址公式

很多零基础读者疑惑：为什么第 1 个元素是 `prices[0]` 而不是 `prices[1]`？从底层内存模型看，答案极其简洁：

数组名 `prices` 代表这片连续内存的起始位置（**基址，Base Address**），而下标 `i` 表示**从基址出发向后跳过多少个元素**。因此，CPU 定位任意元素 `arr[i]` 的通用地址公式为：

$$\text{Address}(arr[i]) = \text{Base} + i \times \text{sizeof}(T)$$

其中 `T` 为数组的元素类型：

- 当 `i = 0` 时，偏移为 `0 × 8 = 0` 字节，刚好就是数组首地址，不需要额外做 `i - 1` 的减法指令；
- 当 `i = 3` 时，对于每个占 8 字节的 `double`，偏移就是 `3 × 8 = 24`（十六进制 `+0x18`）字节。

下面用 ASCII 图直观展示 `double prices[5]` 在 64 位系统栈内存中的 40 字节连续排布（地址从左向右递增）：

```text
元素名称:   prices[0]       prices[1]       prices[2]       prices[3]       prices[4]
         +---------------+---------------+---------------+---------------+---------------+
存储的值: |     6.50      |     10.00     |     15.00     |     25.00     |     20.00     |
         +---------------+---------------+---------------+---------------+---------------+
字节偏移: +0x00 (0)       +0x08 (8)       +0x10 (16)      +0x18 (24)      +0x20 (32)      +0x28 (40, 越界起点!)
单格宽度: |<-- 8 bytes -->|
```

### 3. 完整实操代码：声明、访问与内存偏移验证

将以下代码保存为 `ex1_array_basics.c`，编译运行，亲眼验证每个 `double` 元素之间是否严格相隔 8 字节：

```c
#include <stdio.h>
#include <stddef.h>

int main(void) {
    // 声明并初始化一个包含 5 个 double 元素的数组（每个 double 占 8 字节）
    double prices[5] = {5.0, 10.0, 15.0, 25.0, 20.0};

    // 通过 0 基下标修改第 1 个元素（索引 0）
    prices[0] = 6.5;

    printf("prices[0] = $%.2f\n", prices[0]);
    printf("prices[3] = $%.2f\n", prices[3]);
    printf("单个元素大小 sizeof(prices[0]) = %zu 字节\n", sizeof(prices[0]));
    printf("整个数组大小 sizeof(prices)    = %zu 字节\n\n", sizeof(prices));

    // 测量每个元素相对数组首地址的字节偏移量（& 取地址与指针强转将在第 12 课详讲）
    const char *base = (const char *)&prices[0];
    for (int i = 0; i < 5; i++) {
        ptrdiff_t offset = (const char *)&prices[i] - base;
        printf("prices[%d] = %5.2f | 相对首地址偏移 = +%2td 字节 (+0x%02zx)\n",
               i, prices[i], offset, (size_t)offset);
    }

    return 0;
}
```

编译与运行命令（Linux / WSL / macOS GCC 环境）：

```bash
gcc -std=c17 -Wall -Wextra ex1_array_basics.c -o ex1_array_basics
./ex1_array_basics
```

实测输出：

```text
prices[0] = $6.50
prices[3] = $25.00
单个元素大小 sizeof(prices[0]) = 8 字节
整个数组大小 sizeof(prices)    = 40 字节

prices[0] =  6.50 | 相对首地址偏移 = + 0 字节 (+0x00)
prices[1] = 10.00 | 相对首地址偏移 = + 8 字节 (+0x08)
prices[2] = 15.00 | 相对首地址偏移 = +16 字节 (+0x10)
prices[3] = 25.00 | 相对首地址偏移 = +24 字节 (+0x18)
prices[4] = 20.00 | 相对首地址偏移 = +32 字节 (+0x20)
```

> [!TIP]
> **逆向视角衔接：反编译代码与汇编中的数组特征**
> 在未来的阶段 2（x86-64 汇编）与阶段 3（Ghidra / IDA 反编译）中，二进制程序里并没有“数组变量名”这种高级概念。当你看到反编译器输出 `*(double *)(local_38 + (long)i * 8)`，或在汇编窗口里看到带比例因子的内存寻址指令如 `movsd xmm0, [rbp + rax*8 - 0x30]` 时，千万不要发懵——它就是最纯粹的一维数组读取 `prices[i]`！其中乘数 `* 8`（或移位 `<< 3`）直接暴露了每个元素占 8 字节（常见于 `double`、`int64_t` 或 64 位指针）；如果是 `* 4`（或 `<< 2`），则大概率是 `int` 或 `float` 数组。

---

## 二、用循环遍历数组与 `sizeof` 长度计算（Print an Array with Loop）

对应原视频 `02:13:46 print an array with loop 🔃`。

如果数组里只有 5 个元素，手动写 5 行 `printf` 还能勉强应付；但如果数组有 50 个元素，或者将来你往初始化列表里新加了第 6 个价格呢？显然必须借助第 6 课学过的 `for` 循环，并且**绝不能把循环上限写死成魔法数字（Magic Number）**。

### 1. C 语言求数组长度的黄金公式

C 语言的数组对象本身不携带 `.length` 属性（不同于 Python 的 `len()` 或 Java 的 `.length`）。在数组定义所在的同一作用域内，标准做法是用 `sizeof` 运算符计算总字节数，再除以单个元素的字节数：

```c
size_t count = sizeof(prices) / sizeof(prices[0]);
```

这条公式为什么靠谱？
- `sizeof` 是在**编译阶段**直接算出结果的，不会在程序运行时产生任何额外性能开销；
- 它的返回值类型是无符号整型 `size_t`（64 位 Linux 下为 8 字节无符号整数），打印时必须使用对应的格式说明符 **`%zu`**；
- 无论你日后往 `prices[]` 中增删元素，还是把数组类型从 `double` 改成 `float`，只要重新编译，`count` 都会自动更新，避免循环少读或越界。

### 2. 完整实操代码：动态遍历与聚合计算

将以下代码保存为 `ex2_loop_sizeof.c` 并编译运行：

```c
#include <stdio.h>

int main(void) {
    // 省略方括号内的长度，由编译器根据初始化列表自动推导为 6
    double prices[] = {5.0, 10.0, 15.0, 25.0, 20.0, 30.0};

    // 动态计算数组元素个数：总字节数 / 单个元素字节数
    size_t count = sizeof(prices) / sizeof(prices[0]);
    printf("数组总大小：%zu 字节，元素个数：%zu\n\n", sizeof(prices), count);

    double sum = 0.0;
    // 循环变量 i 也采用 size_t，避免无符号与有符号比较告警
    for (size_t i = 0; i < count; i++) {
        printf("第 %zu 项：prices[%zu] = $%.2f\n", i + 1, i, prices[i]);
        sum += prices[i];
    }

    printf("\n总计金额：$%.2f，平均价格：$%.2f\n", sum, sum / (double)count);
    return 0;
}
```

编译运行与实测输出：

```bash
gcc -std=c17 -Wall -Wextra ex2_loop_sizeof.c -o ex2_loop_sizeof
./ex2_loop_sizeof
```

```text
数组总大小：48 字节，元素个数：6

第 1 项：prices[0] = $5.00
第 2 项：prices[1] = $10.00
第 3 项：prices[2] = $15.00
第 4 项：prices[3] = $25.00
第 5 项：prices[4] = $20.00
第 6 项：prices[5] = $30.00

总计金额：$105.00，平均价格：$17.50
```

> [!WARNING]
> **常见坑点与避坑指南：C 语言数组的两个“致命暗礁”**
>
> 1. **越界访问不抛异常（Out-of-Bounds）**：对于长度为 `6` 的数组，合法下标是 `0` 到 `5`。如果你手滑把循环条件写成 `i <= count`（经典的差一错误 Off-by-one Error），去读写 `prices[6]`，C 语言**不会像 Python 那样抛出 `IndexError`**！编译器会老老实实地按照 `基址 + 6 × 8` 去读写紧邻数组后面的栈内存：越界读会泄漏相邻变量的隐私数据，越界写则会悄悄篡改其他局部变量甚至函数的返回地址（这就是二进制安全中鼎鼎大名的**栈缓冲区溢出漏洞**的根源）。
> 2. **数组传给函数后 `sizeof` 会失效（数组退化）**：一旦你把 `prices` 作为参数传给另一个函数（例如 `void print_arr(double arr[])`），在被调用函数内部，`arr` 已经**退化（Decay）成一个指针**！此时在函数里计算 `sizeof(arr)`，得到的永远是指针本身的大小（64 位系统固定为 `8` 字节），而不是整个数组的 `48` 字节！因此，**在 C 语言中把数组传给函数时，必须额外多传一个 `size_t count` 长度参数**（第 8 课排序实战和第 12 课指针篇将对此深入剖析）。

---

## 三、二维数组（2D Arrays）：矩阵抽象与物理一维“行优先”排布

对应原视频 `02:18:26 2D arrays ⬜`。

当我们需要表示棋盘（例如第 14 课的井字棋 3×3 网格）、像素图像、密码学置换表（S-Box）或坐标矩阵时，一维数组显得不够直观，这时就要用到**二维数组（2D Array）**。

在语法上，二维数组可以理解为“**数组的数组**”——它的每一个元素本身又是一个定长一维数组：

```c
// 声明一个 2 行 3 列的整型二维数组
int grid[2][3] = {
    {1, 2, 3},   // 第 0 行（本身是一个 int[3]）
    {4, 5, 6}    // 第 1 行（本身是一个 int[3]）
};
```

### 1. 为什么可以省略行数，却绝对不能省略列数？

C 语言允许你在同时初始化二维数组时省略第一维（行数），例如 `int numbers[][3] = {{1,2,3}, {4,5,6}, {7,8,9}};`，但**绝对不允许省略第二维（列数）**——写成 `int numbers[3][]` 或 `int numbers[][]` 会直接编译报错。

原因藏在物理内存的本质里：**计算机内存条本质上是一条极长的一维字节数组，硬件上根本不存在“二维平面”！** C 语言采用**行优先存储（Row-major Order）**，把二维矩阵按行依次首尾相接展平到一条直线上。

为了定位任意元素 `numbers[i][j]`，编译器必须计算它前面完整跳过了多少行、又在当前行跳过了多少列：

$$\text{LinearIndex}(i, j) = i \times \text{COLS} + j$$

$$\text{Address}(\text{numbers}[i][j]) = \text{Base} + (i \times \text{COLS} + j) \times \text{sizeof}(T)$$

请仔细看这个公式：计算偏移**不需要知道总行数 `ROWS`，但必须知道每一行有多宽（列数 `COLS`）**！如果编译器不知道每行占几列，它就完全算不出“跳到第 `i` 行需要跨越多少字节”。

下面这张流程图清晰展示了 `int numbers[2][3]` 如何从我们的脑海中的二维矩阵，映射到真实的线性内存并精确定位 `numbers[1][2]`：

```mermaid
flowchart LR
    subgraph Logical["逻辑视图：2 行 3 列矩阵"]
        R0["第 0 行：[1, 2, 3]"]
        R1["第 1 行：[4, 5, 6]"]
    end

    subgraph Physical["物理内存：行优先一维连续字节流（每个 int 占 4 字节）"]
        M0["+0x00: [0][0]=1"] --> M1["+0x04: [0][1]=2"]
        M1 --> M2["+0x08: [0][2]=3"]
        M2 --> M3["+0x0c: [1][0]=4"]
        M3 --> M4["+0x10: [1][1]=5"]
        M4 --> M5["+0x14: [1][2]=6"]
    end

    Calc["定位 numbers[1][2]：偏移 = (1 * 3 + 2) * 4 = 20 字节 (+0x14)"]

    R0 --> M0
    R1 --> M3
    Calc --> M5
```

### 2. 动态求行数与列数 + 完整实操验证

理解了“二维数组是数组的数组”之后，动态求行数和列数的公式就水到渠成：
- **总行数 `rows`**：整个二维数组的总字节数 ÷ 单个“行数组”的字节数 = `sizeof(numbers) / sizeof(numbers[0])`
- **每行列数 `cols`**：单个“行数组”的字节数 ÷ 单个元素的字节数 = `sizeof(numbers[0]) / sizeof(numbers[0][0])`

将下面代码保存为 `ex3_2d_array.c`，通过两层嵌套 `for` 循环遍历矩阵，并打印每个元素真实的字节偏移，亲自验证行优先展开公式：

```c
#include <stdio.h>
#include <stddef.h>

int main(void) {
    // 声明 3 行 3 列的整型二维数组（行数可省略，列数 3 必须明确写出）
    int numbers[][3] = {
        {1, 2, 3},
        {4, 5, 6},
        {7, 8, 9}
    };

    // 动态计算行数与列数
    size_t rows = sizeof(numbers) / sizeof(numbers[0]);
    size_t cols = sizeof(numbers[0]) / sizeof(numbers[0][0]);

    printf("二维数组总大小：%zu 字节 | 行数：%zu，列数：%zu\n\n",
           sizeof(numbers), rows, cols);

    // 1. 按二维矩阵形式打印（外层循环控制行 i，内层循环控制列 j）
    printf("逻辑矩阵视图：\n");
    for (size_t i = 0; i < rows; i++) {
        for (size_t j = 0; j < cols; j++) {
            printf("%d ", numbers[i][j]);
        }
        printf("\n");
    }

    // 2. 验证物理内存中的“行优先”连续排布
    printf("\n物理内存偏移验证（每个 int 占 %zu 字节）：\n", sizeof(int));
    const char *base = (const char *)&numbers[0][0];
    for (size_t i = 0; i < rows; i++) {
        for (size_t j = 0; j < cols; j++) {
            ptrdiff_t offset = (const char *)&numbers[i][j] - base;
            size_t linear_idx = i * cols + j;
            printf("numbers[%zu][%zu] = %d | 线性下标 = %zu | 偏移 = +%2td 字节 (+0x%02zx)\n",
                   i, j, numbers[i][j], linear_idx, offset, (size_t)offset);
        }
    }

    return 0;
}
```

编译运行与实测输出：

```bash
gcc -std=c17 -Wall -Wextra ex3_2d_array.c -o ex3_2d_array
./ex3_2d_array
```

```text
二维数组总大小：36 字节 | 行数：3，列数：3

逻辑矩阵视图：
1 2 3 
4 5 6 
7 8 9 

物理内存偏移验证（每个 int 占 4 字节）：
numbers[0][0] = 1 | 线性下标 = 0 | 偏移 = + 0 字节 (+0x00)
numbers[0][1] = 2 | 线性下标 = 1 | 偏移 = + 4 字节 (+0x04)
numbers[0][2] = 3 | 线性下标 = 2 | 偏移 = + 8 字节 (+0x08)
numbers[1][0] = 4 | 线性下标 = 3 | 偏移 = +12 字节 (+0x0c)
numbers[1][1] = 5 | 线性下标 = 4 | 偏移 = +16 字节 (+0x10)
numbers[1][2] = 6 | 线性下标 = 5 | 偏移 = +20 字节 (+0x14)
numbers[2][0] = 7 | 线性下标 = 6 | 偏移 = +24 字节 (+0x18)
numbers[2][1] = 8 | 线性下标 = 7 | 偏移 = +28 字节 (+0x1c)
numbers[2][2] = 9 | 线性下标 = 8 | 偏移 = +32 字节 (+0x20)
```

可以看到，`numbers[0][2]`（`+0x08`）的下一个 4 字节位置（`+0x0c`）紧接着就是 `numbers[1][0]`，行与行之间严丝合缝。

> [!TIP]
> **逆向视角衔接：在反编译代码中一眼还原二维数组**
> 编译器在生成机器码时通常会抹掉“二维”语法糖，只保留算术偏移。因此，你在 Ghidra / IDA 反编译结果里常常看不到 `numbers[i][j]`，取而代之的是类似：
> - `local_38[i * 3 + j]`
> - 或者按字节展开的 `*(int *)(base + i * 0xc + j * 4)`（注意 `0xc` = 12 字节 = `3 列 × 4 字节`！）
>
> 当你在分析迷宫类 CrackMe、矩阵加密算法或棋盘游戏时，只要看到“外层循环变量 `i` 乘以一个固定跨度 `stride` + 内层循环变量 `j` 乘以元素大小”，就能瞬间反推出：这是一个每行占 `stride` 字节、列数为 `stride / elem_size` 的二维数组！

---

## 四、字符串数组（Array of Strings）：定长二维字符表

对应原视频 `02:25:58 array of strings🧵`。

第 6 课我们已经知道：**C 语言并没有内置的 `string` 类型**，单个字符串本质上是一个以空字符 `'\0'`（ASCII 码 `0x00`）结尾的一维 `char` 数组。既然单个字符串是一维字符数组，那么**存放多个字符串的数组，自然就是一个二维字符数组**！

```c
char cars[][10] = {"Mustang", "Corvette", "Camaro"};
```

### 1. 内存里的真实模样：固定行宽与 `\0` 填充

上面这行代码定义了一个 `3 行 × 10 列`、共占 `30` 字节的连续内存块。注意**第二维 `[10]` 表示每个字符串最多只能存放 9 个可见字符**，因为最后至少要留出 1 字节存放终止符 `'\0'`。

如果某一行字符串本身较短（例如 `"Tesla"` 只有 5 个字符），它后面的剩余格子会自动补 `0x00`（`'\0'`）直到填满整行 10 字节，绝不会“省着空间紧缩排版”：

```text
列索引:       [0]   [1]   [2]   [3]   [4]   [5]   [6]   [7]   [8]   [9]
            +-----+-----+-----+-----+-----+-----+-----+-----+-----+-----+
cars[0] (+0)| 'T' | 'e' | 's' | 'l' | 'a' | '\0'|  0  |  0  |  0  |  0  |  <-- 固定占 10 字节
            +-----+-----+-----+-----+-----+-----+-----+-----+-----+-----+
cars[1](+10)| 'C' | 'o' | 'r' | 'v' | 'e' | 't' | 't' | 'e' | '\0'|  0  |  <-- 固定占 10 字节
            +-----+-----+-----+-----+-----+-----+-----+-----+-----+-----+
cars[2](+20)| 'C' | 'a' | 'm' | 'a' | 'r' | 'o' | '\0'|  0  |  0  |  0  |  <-- 固定占 10 字节
            +-----+-----+-----+-----+-----+-----+-----+-----+-----+-----+
```

### 2. 修改字符串元素：为什么不能直接用 `=`？

初学者最常犯的编译错误就是试图修改第 0 辆车的名字时直接写：

```c
cars[0] = "Tesla"; // ❌ 编译错误！assignment to expression with array type
```

为什么不行？因为 `cars[0]` 的类型是 `char[10]`（数组本身），在 C 语言中数组名代表一块固定地址的内存区域，**不能直接作为赋值号 `=` 的左值把一整段数组替换掉**。正确做法是引入 `<string.h>`，使用 `strcpy` 把新字符串的字节逐个拷贝进 `cars[0]` 对应的 10 字节槽位中：

```c
strcpy(cars[0], "Tesla"); // ✅ 将 'T','e','s','l','a','\0' 拷贝进 cars[0]
```

> [!WARNING]
> **避坑指南：`strcpy` 的长度边界风险**
> 在 `char cars[][10]` 中，每一行只有 10 字节空间。如果误写 `strcpy(cars[0], "Lamborghini");`（11 个字符 + 1 个 `'\0'` = 12 字节），`strcpy` 不会检查目标容量，它会把超出的 `'i'` 和 `'\0'` 直接写进紧挨着的 `cars[1]` 的开头，把 `"Corvette"` 破坏得面目全非！在工程与安全编码中，务必确保源串长度严格小于 `sizeof(cars[0])`，或使用带长度限制的安全拷贝方式（见课后练习 3）。

### 3. 完整实操代码：遍历、修改与行跨度验证

将以下代码保存为 `ex4_string_array.c` 并编译运行：

```c
#include <stdio.h>
#include <string.h>
#include <stddef.h>

int main(void) {
    // 二维字符数组：每行最多存放 9 个可见字符 + 1 个结尾空字符 '\0'
    char cars[][10] = {"Mustang", "Corvette", "Camaro"};

    // 不能直接写 cars[0] = "Tesla"; 必须用 strcpy 或安全拷贝函数写入字节
    strcpy(cars[0], "Tesla");

    size_t count = sizeof(cars) / sizeof(cars[0]);
    const char *base = &cars[0][0];

    printf("字符串数组总大小：%zu 字节（共 %zu 行，每行 %zu 字节）\n\n",
           sizeof(cars), count, sizeof(cars[0]));

    for (size_t i = 0; i < count; i++) {
        ptrdiff_t offset = &cars[i][0] - base;
        printf("cars[%zu] = %-9s | 字符串长度 = %zu | 行首偏移 = +%2td 字节 (+0x%02zx)\n",
               i, cars[i], strlen(cars[i]), offset, (size_t)offset);
    }

    return 0;
}
```

编译运行与实测输出：

```bash
gcc -std=c17 -Wall -Wextra ex4_string_array.c -o ex4_string_array
./ex4_string_array
```

```text
字符串数组总大小：30 字节（共 3 行，每行 10 字节）

cars[0] = Tesla     | 字符串长度 = 5 | 行首偏移 = + 0 字节 (+0x00)
cars[1] = Corvette  | 字符串长度 = 8 | 行首偏移 = +10 字节 (+0x0a)
cars[2] = Camaro    | 字符串长度 = 6 | 行首偏移 = +20 字节 (+0x14)
```

注意观察：`cars[0]` 从 `"Mustang"`（7 字符）改成 `"Tesla"`（5 字符）后，`cars[1]` 的行首偏移依然死死锁定在 `+10` 字节（`+0x0a`），丝毫不受前一行字符串长短变化的影响。

> [!TIP]
> **逆向视角衔接：二维字符数组 vs. 指针数组在静态分析中的区别**
> 当你日后用 `hexdump`、`strings` 或 Ghidra 查看目标程序的 `.rodata`（只读数据段）或栈初始化代码时，会遇到两种存放字符串列表的结构：
> 1. **定长二维字符数组**（本课所学的 `char table[N][16]`）：在十六进制视图中呈现极强的规律性——每个字符串起始地址相隔固定步长（如 `0x10` 字节），短字符串后面拖着一长串 `00 00 00...` 填充字节；
> 2. **字符指针数组**（第 12 课将学的 `const char *table[N]`）：各个字符串在 `.rodata` 中紧挨着存放（只隔单个 `0x00`），另有一张独立的地址表存着它们的 8 字节内存指针。
>
> 许多恶意软件的内置命令表、白名单进程列表、CTF 题目的密码字典都以定长二维字符数组保存。认出这种 `0x00` 对齐的固定步长块，就能直接批量提取全部表项。

---

## 五、逆向实战预演：从十六进制视图见证“缺少 `\0` 引发的相邻串读”

前面我们反复强调：二维字符数组在物理内存中是一整块首尾相连的字节流，而 `printf("%s", ...)` 只认一样东西——**向后逐字节扫描，直到撞见第一个 `0x00`（`'\0'`）才停手**。

如果某个程序不小心把第 0 行 8 个字节全部塞满可见字符、挤掉了原本位于末尾的 `'\0'`，会发生什么？让我们写一个带十六进制转储（Hex Dump）的受控实验程序 `ex5_hex_leak.c`，用逆向工程师的眼光直接“透视”这 24 字节内存：

```c
#include <stdio.h>
#include <string.h>

// 将任意一段连续内存以十六进制字节与 ASCII 对照形式转储（类似逆向工具的 Hex View）
void hex_dump(const unsigned char *buf, size_t len) {
    for (size_t i = 0; i < len; i++) {
        printf("%02X ", buf[i]);
        if ((i + 1) % 8 == 0) {
            printf(" | ");
            for (size_t j = i - 7; j <= i; j++) {
                unsigned char c = buf[j];
                printf("%c", (c >= 32 && c <= 126) ? c : '.');
            }
            printf("\n");
        }
    }
}

int main(void) {
    // 3 行，每行固定 8 字节（总计 24 字节连续内存）
    char secrets[3][8] = {"USER_01", "FLAG{A}", "END"};

    printf("=== 1. 正常状态下的 24 字节内存视图 ===\n");
    hex_dump((const unsigned char *)secrets, sizeof(secrets));
    printf("正常读取 secrets[0] = \"%s\"\n\n", secrets[0]);

    // 模拟缺少终止符 '\0' 的典型 C 语言缺陷：
    // 用 8 个非空字符完全填满第 0 行，覆盖了原本位于 secrets[0][7] 的 0x00
    memcpy(secrets[0], "AAAAAAAA", 8);

    printf("=== 2. 第 0 行写满 8 字节且丢失 '\\0' 后的内存视图 ===\n");
    hex_dump((const unsigned char *)secrets, sizeof(secrets));

    // printf("%s") 不会停在第 8 字节，而是沿着连续内存一直读到下一行的 0x00 为止！
    printf("串读结果 secrets[0] = \"%s\"\n", secrets[0]);

    return 0;
}
```

编译运行与实测输出：

```bash
gcc -std=c17 -Wall -Wextra ex5_hex_leak.c -o ex5_hex_leak
./ex5_hex_leak
```

```text
=== 1. 正常状态下的 24 字节内存视图 ===
55 53 45 52 5F 30 31 00  | USER_01.
46 4C 41 47 7B 41 7D 00  | FLAG{A}.
45 4E 44 00 00 00 00 00  | END.....
正常读取 secrets[0] = "USER_01"

=== 2. 第 0 行写满 8 字节且丢失 '\0' 后的内存视图 ===
41 41 41 41 41 41 41 41  | AAAAAAAA
46 4C 41 47 7B 41 7D 00  | FLAG{A}.
45 4E 44 00 00 00 00 00  | END.....
串读结果 secrets[0] = "AAAAAAAAFLAG{A}"
```

这个短短 30 行的实验，就是现实世界中许多**信息泄漏漏洞（Information Disclosure）**的微缩模型：哪怕程序只允许你打印 `secrets[0]`，但只要写入时遗漏了末尾的 `0x00`，紧邻其后的 `secrets[1]`（`FLAG{A}`）就会顺着连续内存被一并吐出来！你在下一阶段的二进制漏洞审计和 CTF Pwn 入门中，将会无数次见到这种利用技巧。

---

## 课后动手小练习

### 练习 1：一维数组极值与均值统计器（基础实操）

编写一个 C 程序：定义一个 `int scores[] = {78, 92, 65, 88, 100, 74};`，要求：
1. 不写死元素个数 `6`，使用 `sizeof` 动态计算数组长度；
2. 用一次 `for` 循环同时找出最大值、最小值，并计算浮点型平均值（保留两位小数）；
3. 思考：如果后来把数组改成 `{78, 92, 65, 88, 100, 74, 55, 99}`，你的代码是否需要改动任何一处循环逻辑？

<details>
<summary>点击查看参考答案与解析</summary>

```c
#include <stdio.h>

int main(void) {
    int scores[] = {78, 92, 65, 88, 100, 74};
    size_t n = sizeof(scores) / sizeof(scores[0]);

    // 用首元素作为极值初值，避免数组全为负数时初始化为 0 导致出错
    int max_val = scores[0];
    int min_val = scores[0];
    int sum = 0;

    for (size_t i = 0; i < n; i++) {
        if (scores[i] > max_val) {
            max_val = scores[i];
        }
        if (scores[i] < min_val) {
            min_val = scores[i];
        }
        sum += scores[i];
    }

    printf("元素个数：%zu\n", n);
    printf("最大值：%d，最小值：%d，平均值：%.2f\n",
           max_val, min_val, (double)sum / (double)n);
    return 0;
}
```

**运行输出**：
```text
元素个数：6
最大值：100，最小值：65，平均值：82.83
```

**要点解析**：
- 因为使用了 `sizeof(scores) / sizeof(scores[0])`，往初始化列表任意追加或删减元素后，只需重新编译，循环和统计逻辑**一行都不用改**；
- 计算平均值时对 `sum` 做了 `(double)` 显式类型转换，避免整型除法丢失小数部分。

</details>

---

### 练习 2：逆向反编译地址心算与验证（逆向思维）

假设你在 Ghidra 反编译一个 64 位 Linux 程序时，看到如下一段核心访存代码：

```c
val = *(int *)(base + (i * 5 + j) * 4);
```

请回答并用一段 C 代码验证：
1. 它原本对应的最可能是什么类型的二维数组？列数是多少？每一行占多少字节？
2. 当 `i = 2, j = 3` 时，元素 `arr[2][3]` 相对于数组首地址 `base` 的偏移是多少字节（分别写出十进制与十六进制）？

<details>
<summary>点击查看参考答案与解析</summary>

**心算推导**：
1. 解引用类型为 `int *` 且步长乘数为 `4`，说明元素类型是 4 字节的 `int`；
2. 外层下标 `i` 乘以 `5`，说明二维数组**每行有 5 列**（例如 `int arr[ROWS][5]`）；每一行占 `5 × 4 = 20` 字节（`0x14` 字节）；
3. 当 `i = 2, j = 3` 时：
   - 线性下标 = `2 × 5 + 3 = 13`
   - 字节偏移 = `13 × 4 = 52` 字节 = `0x34` 字节。

**验证代码**：
```c
#include <stdio.h>
#include <stddef.h>

int main(void) {
    int arr[4][5] = {0};
    const char *base = (const char *)&arr[0][0];
    ptrdiff_t offset = (const char *)&arr[2][3] - base;

    printf("每行字节数 = %zu\n", sizeof(arr[0]));
    printf("arr[2][3] 相对首地址偏移 = +%td 字节 (+0x%zx)\n",
           offset, (size_t)offset);
    return 0;
}
```

**运行输出**：
```text
每行字节数 = 20
arr[2][3] 相对首地址偏移 = +52 字节 (+0x34)
```

</details>

---

### 练习 3：编写安全的字符串数组更新函数（安全编码实战）

现有用户名表 `char users[4][12] = {"alice", "bob", "charlie", "dave"};`。
1. 请解释为什么直接执行 `strcpy(users[0], "Administrator_01");` 是极其危险的；
2. 请编写一个辅助函数 `void safe_copy_str(char dst[], size_t dst_size, const char *src)`，确保把 `"Administrator_01"` 写入 `users[0]` 时，既不会覆写相邻的 `users[1]`，又保证结果字符串末尾一定存在 `'\0'`，并打印更新后的整张表。

<details>
<summary>点击查看参考答案与解析</summary>

**原因分析**：
`"Administrator_01"` 包含 16 个可见字符加 1 个结尾 `'\0'`（共 17 字节），而 `users[0]` 只有 12 字节容量。调用无边界检查的 `strcpy` 会越界写入 5 个字节到 `users[1]`（原本存着 `"bob"`）的头部，造成缓冲区溢出与数据破坏。

**参考实现**：
```c
#include <stdio.h>
#include <string.h>

// 因为数组作为参数会退化，必须显式传入目标缓冲区容量 dst_size
void safe_copy_str(char dst[], size_t dst_size, const char *src) {
    if (dst_size == 0) {
        return;
    }
    // 最多复制 dst_size - 1 个字符，为末尾的 '\0' 留出 1 字节
    size_t copy_len = strlen(src);
    if (copy_len >= dst_size) {
        printf("[提示] 输入字符串 \"%s\" 超长（%zu >= %zu），已安全截断为 %zu 字符！\n",
               src, copy_len, dst_size, dst_size - 1);
        copy_len = dst_size - 1;
    }
    memcpy(dst, src, copy_len);
    dst[copy_len] = '\0';
}

int main(void) {
    char users[4][12] = {"alice", "bob", "charlie", "dave"};

    safe_copy_str(users[0], sizeof(users[0]), "Administrator_01");

    size_t count = sizeof(users) / sizeof(users[0]);
    for (size_t i = 0; i < count; i++) {
        printf("users[%zu] = \"%s\" (len=%zu)\n", i, users[i], strlen(users[i]));
    }
    return 0;
}
```

**运行输出**：
```text
[提示] 输入字符串 "Administrator_01" 超长（16 >= 12），已安全截断为 11 字符！
users[0] = "Administrat" (len=11)
users[1] = "bob" (len=3)
users[2] = "charlie" (len=7)
users[3] = "dave" (len=4)
```

可以看到，`users[0]` 被安全截断为 11 个字符并正常以 `'\0'` 结尾，相邻的 `users[1]`（`"bob"`）完好无损。

</details>

<!-- NEXT_STEP_NAV_START -->
---

> ⬅️ 上一课：[字符串处理函数与循环控制](./06-strings-and-loops.md) ｜ 📖 [本课目录](./README.md) ｜ ➡️ 下一课：[变量交换与数组排序实战](./08-swapping-and-sorting-arrays.md)
