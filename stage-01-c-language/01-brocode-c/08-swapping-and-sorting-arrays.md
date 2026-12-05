# 第 8 课：变量交换与数组排序实战（Swap Values of Two Variables & Sort an Array）

> 📍 **当前位置**：[首页](../../README.md) › [🧭 通关向导](../../LEARNING-PATH.md) › [阶段 1](../README.md) › [1.1 C 语言指针、堆内存与过关实战](./README.md) › 第 8 / 15 课

> | 项目 | 内容 |
> | :--- | :--- |
> | **所属阶段** | [阶段 1：C 语言基础（指针与内存）](../README.md) |
> | **所属课程** | [1.1 C 语言完整入门与过关实战 — Bro Code C Programming](./README.md)（第 8 / 15 课） |
> | **原视频 / 课程直达链接** | [YouTube 原视频直达（从 02:28:52 开始）](https://www.youtube.com/watch?v=87SH2Cn0s9A&t=8932s) |
> | **时长 / 章节范围** | `02:28:52–02:38:47`（约 10 分钟，覆盖变量交换与冒泡排序两大实战主题） |
> | **前置知识** | 第 5 课（函数与参数传递）、第 6 课（`string.h` 字符串函数与嵌套循环）、第 7 课（一维数组与字符数组） |
> | **资料溯源与严谨度标注** | 基于 Bro Code《C Programming Full Course for free》公开章节大纲与精确时间戳编写，忠实还原原课核心代码示例与教学脉络；所有 C 代码均在 Linux x86-64（GCC 13.3.0，`-std=c11 -Wall -Wextra`）下实测编译通过并附真实运行输出；逆向视角剖析与练习 3 均使用等价教学示例编写，原视频逐帧演示请对照上方直达链接。 |

**本课涵盖的 Bro Code C 原视频精确时间戳小节列表**：
- `02:28:52` — `swap values of two variables 🥤`（交换两个变量的值：单字符标量与字符串数组）
- `02:32:45` — `sort an array 💱`（数组排序：冒泡排序算法与整型/字符数组排序实战）

---

## 本节学习目标

完成本课学习与上机复现后，你应当能够独立做到以下 4 点：

1. **掌握标量与字符串两种变量交换方式**：理解为何必须引入临时变量（`temp`），并能正确使用 `<string.h>` 中的拷贝函数交换定长字符数组，彻底规避缓冲区溢出。
2. **厘清值传递与数组退化机制**：说清楚为何函数无法通过按值传递修改外部 `int` 变量，而数组传入函数后会退化为首元素指针，从而支持原地修改（In-place）以及为何 `sizeof(array)` 在函数内部会失效。
3. **手写冒泡排序（Bubble Sort）并推导循环边界**：能独立写出整型数组与字符数组的升序/降序冒泡排序，准确解释外层 `size - 1` 与内层 `size - i - 1` 的防越界逻辑。
4. **建立初步的反编译代码识别直觉**：面对 Ghidra 或 IDA 反编译生成的 `int *param_1, int param_2` 风格伪代码时，能够快速认出“三步交换指纹”与“双层循环冒泡排序模式”。

---

## 核心英文术语对照表

| 英文术语 | 中文含义 | 本课核心理解 |
| :--- | :--- | :--- |
| **Swap** | 变量交换 | 将两个内存单元中存储的值互换位置，是排序与许多加密算法（如 RC4）的基础原子操作 |
| **Temporary Variable** | 临时变量 | 交换过程中用来暂存其中一个值的中转存储空间（通常命名为 `temp` 或 `tmp`） |
| **In-place Operation** | 原地操作 | 不额外开辟同等规模的新数组，直接在原始数组所占内存中完成数据重排 |
| **Buffer Overflow** | 缓冲区溢出 | 写入缓冲区的数据超过了其分配的字节容量，导致相邻栈/堆内存被非法覆盖 |
| **Null Terminator (`'\0'`)** | 空终止符 | C 字符串末尾隐含的 `0x00` 字节，`strcpy`/`printf("%s")` 均依赖它判断字符串何时结束 |
| **Pass by Value** | 按值传递 | 调用函数时仅将实参的值复制一份给形参，函数内修改形参不会影响外部原始变量 |
| **Array Decay** | 数组退化 | 数组作为函数实参传递时自动转换为指向其首元素的指针，丢失原始总字节长度信息 |
| **Bubble Sort** | 冒泡排序 | 通过多轮相邻元素两两比较与交换，使较大（或较小）元素像气泡一样逐步浮到数组端点的算法 |
| **Ascending / Descending Order** | 升序 / 降序 | 升序指从小到大排列（`a[j] > a[j+1]` 时交换），降序指从大到小排列（`a[j] < a[j+1]` 时交换） |
| **Adjacent Comparison** | 相邻元素比较 | 依次比较下标为 `j` 和 `j + 1` 的两个紧邻元素，决定是否触发交换 |
| **Out-of-Bounds Access** | 越界访问 | 访问了小于 `0` 或大于等于 `size` 的数组下标，在 C 语言中属于未定义行为（UB） |
| **Time Complexity $O(n^2)$** | 平方级时间复杂度 | 嵌套两层与数据规模 $n$ 相关的循环，数据量翻倍时最坏比较次数约增长为原来的 4 倍 |

---

## 一、变量交换的底层逻辑：为什么需要“第三个空杯子”？（02:28:52）

在逆向分析排序函数、洗牌算法乃至流密码（如 RC4）时，“交换两个变量的值”是最常见的基本积木。原视频用了一个极其传神的比喻：假如你左手端着一杯水（`x`），右手端着一杯柠檬水（`y`），想把两杯饮料互换杯子，你绝不能直接把右边倒进左边——那样原本的水会被冲掉或混合覆盖。正确的做法一定是找来**第三个空杯子（`temp`）**中转。

### 1.1 标量变量的三步交换模型

对于 `char`、`int`、`double` 这类**标量类型（Scalar Types）**，变量名直接对应一块固定大小的可写内存，因此可以直接使用赋值运算符 `=` 完成“三步交换”。下面对比直接覆写（错误）与引入临时变量（正确）的内存状态变化：

```text
[错误做法] 直接写 x = y; y = x;
初始状态:   x = 'X'   y = 'Y'
x = y 后:   x = 'Y'   y = 'Y'   <-- 原值 'X' 已永久丢失！
y = x 后:   x = 'Y'   y = 'Y'   <-- 两个变量都变成了 'Y'

[正确做法] 引入临时变量 temp（三步交换法）
初始状态:   x = 'X'   y = 'Y'   temp = (未初始化垃圾值)
第 1 步 temp = x :   x = 'X'   y = 'Y'   temp = 'X'   (备份 x 到空杯)
第 2 步 x = y    :   x = 'Y'   y = 'Y'   temp = 'X'   (安全覆写 x)
第 3 步 y = temp :   x = 'Y'   y = 'X'   temp = 'X'   (从空杯还原到 y，交换完成)
```

### 1.2 字符串数组交换：为什么不能直接写 `x = y`？

在 C 语言中，字符串本质上是以 `'\0'` 结尾的 `char` 字符数组。如果你尝试对两个字符数组直接写 `temp = x; x = y;`：

```c
char x[15] = "water";
char y[15] = "lemonade";
// x = y;  <-- 编译报错！error: assignment to expression with array type
```

编译器会立刻拒绝，因为在 C 语义里，数组名代表该数组在内存中的起始位置，**不是一个可以被整体重新赋值的左值（Modifiable Lvalue）**。想要交换两段字符串，必须借助 `<string.h>` 中的内存/字符串拷贝函数（如 `strcpy`），把每一个字符（连同末尾的 `'\0'`）逐字节搬运过去。

### 1.3 完整可复现代码示例：`swap_basics.c`

将下面的代码保存为 `swap_basics.c`，完整复现原视频 `02:28:52` 小节的单字符交换与字符串数组交换：

```c
#include <stdio.h>
#include <string.h>

int main(void) {
    // 1. 交换两个单个字符变量（标量类型可直接赋值）
    char cupA = 'X';
    char cupB = 'Y';
    char tempChar; // 临时“空杯子”，用于暂存数据

    printf("=== 单字符交换 ===\n");
    printf("交换前: cupA = %c, cupB = %c\n", cupA, cupB);

    tempChar = cupA; // 第 1 步：把 cupA 倒入空杯
    cupA = cupB;     // 第 2 步：把 cupB 倒入 cupA
    cupB = tempChar; // 第 3 步：把空杯里的原 cupA 倒入 cupB

    printf("交换后: cupA = %c, cupB = %c\n\n", cupA, cupB);

    // 2. 交换两个字符串（字符数组不能直接用 '=' 赋值）
    // 必须显式指定足够容纳最长字符串（含 '\0'）的缓冲区大小
    char drinkX[15] = "water";
    char drinkY[15] = "lemonade";
    char tempStr[15];

    printf("=== 字符串数组交换 ===\n");
    printf("交换前: drinkX = %s, drinkY = %s\n", drinkX, drinkY);

    strcpy(tempStr, drinkX); // 将 "water\0" 拷贝进临时缓冲区
    strcpy(drinkX, drinkY);  // 将 "lemonade\0" 覆盖拷贝到 drinkX
    strcpy(drinkY, tempStr); // 将 "water\0" 覆盖拷贝到 drinkY

    printf("交换后: drinkX = %s, drinkY = %s\n", drinkX, drinkY);

    return 0;
}
```

使用标准 GCC（C11）编译并运行：

```bash
gcc -std=c11 -Wall -Wextra -Werror swap_basics.c -o swap_basics
./swap_basics
```

实测运行输出：

```text
=== 单字符交换 ===
交换前: cupA = X, cupB = Y
交换后: cupA = Y, cupB = X

=== 字符串数组交换 ===
交换前: drinkX = water, drinkY = lemonade
交换后: drinkX = lemonade, drinkY = water
```

> [!TIP]
> **逆向视角衔接：在反编译代码中识别“三步交换指纹”与溢出漏洞**
>
> 1. **算法指纹识别**：当你未来用 Ghidra 或 IDA 打开一个无符号二进制程序时，若在循环体里看到形如 `uVar1 = local_arr[i]; local_arr[i] = local_arr[j]; local_arr[j] = uVar1;` 的固定三行赋值结构，它大概率是**排序算法**、**数组反转**，或者是流密码 **RC4 的 S-Box 初始化（KSA）与密钥流生成（PRGA）** 中的核心字节置换操作。
> 2. **安全审计直觉**：审计二进制漏洞时，逆向工程师常优先检索导入表中的 `strcpy` 调用。只要目标 `dest` 是栈上固定大小缓冲区且源 `src` 长度受外部输入控制，就极有可能存在经典的**栈缓冲区溢出（Stack Buffer Overflow）**漏洞。

### 1.4 内存安全深挖：为何必须指定足够大的字符数组长度？

原视频中特意演示了一个极具危害性的常见错误：如果把上面的声明写成 `char drinkX[] = "water"; char drinkY[] = "lemonade";`，编译器只会分别分配 **6 字节**（`w a t e r \0`）和 **9 字节**（`l e m o n a d e \0`）。此时一旦执行 `strcpy(drinkX, drinkY)`，`strcpy` **完全不会检查目标数组有多大**，而是强行把 9 个字节写进只有 6 字节的 `drinkX` 中：

```text
drinkX 合法范围 (6 字节)         相邻栈内存 (其他局部变量或返回地址!)
+---+---+---+---+---+----+      +---+---+----+
| l | e | m | o | n | a  | ---> | d | e | \0 |  <-- 非法越界踩踏 3 字节！
+---+---+---+---+---+----+      +---+---+----+
  0   1   2   3   4   5           6   7   8
```

为彻底规避此类越界，除了为参与交换的数组统一分配足够大的定长容量外，工程实践中更推荐使用带长度上限的 `snprintf` 替代无界 `strcpy`：

```c
// 使用 sizeof(目标数组) 严格限制最大写入字节数（自动预留末尾 '\0'）
snprintf(tempStr, sizeof(tempStr), "%s", drinkX);
snprintf(drinkX, sizeof(drinkX), "%s", drinkY);
snprintf(drinkY, sizeof(drinkY), "%s", tempStr);
```

> [!WARNING]
> **避坑指南：切勿对未指定足够容量的字符数组使用 `strcpy`**
>
> 当源字符串长度大于等于目标数组字节容量时，`strcpy` 会悄无声息地踩踏相邻栈内存——轻则导致旁边变量离奇变空或乱码（原视频演示的典型现象），重则触发 Linux 栈金丝雀保护崩溃（`*** stack smashing detected ***: terminated`）。务必保证所有参与交换的字符数组容量不小于最长字符串长度加 1（含 `'\0'`）。

---

## 二、传参机制揭秘：为什么函数改不了普通变量，却能直接排好数组？

在进入数组排序之前，你一定会产生一个非常关键的疑问：第 5 课学过，函数如果不通过 `return` 返回值，似乎无法改变调用方的变量；那为什么原视频里的 `void sort(int array[], int size)` 返回值是 `void`，却能直接把 `main` 里的数组排好序？

答案藏在 C 语言最核心的内存传递规则中：**标量按值传递（Pass by Value），而数组在传参时会退化为指针（Array Decay）**。

### 2.1 对照实验：`swap_vs_array.c`

通过下面这段对照实验，直观感受两者的本质区别：

```c
#include <stdio.h>

// 按值传递：形参 a、b 只是 main 中实参的“局部副本”
void swapByValue(int a, int b) {
    int temp = a;
    a = b;
    b = temp;
    printf("[swapByValue 函数内] a = %d, b = %d\n", a, b);
}

// 数组作为形参会“退化”为指向首元素的指针，直接操作调用方的原内存
void swapFirstTwo(int arr[], int size) {
    if (size < 2) {
        return; // 防御性边界检查，避免越界访问
    }
    int temp = arr[0];
    arr[0] = arr[1];
    arr[1] = temp;
}

int main(void) {
    int num1 = 10;
    int num2 = 20;

    printf("调用 swapByValue 前: num1 = %d, num2 = %d\n", num1, num2);
    swapByValue(num1, num2);
    printf("调用 swapByValue 后: num1 = %d, num2 = %d (原变量未改变!)\n\n", num1, num2);

    int nums[2] = {10, 20};
    int size = (int)(sizeof(nums) / sizeof(nums[0]));

    printf("调用 swapFirstTwo 前: nums[0] = %d, nums[1] = %d\n", nums[0], nums[1]);
    swapFirstTwo(nums, size);
    printf("调用 swapFirstTwo 后: nums[0] = %d, nums[1] = %d (原数组被原地修改!)\n", nums[0], nums[1]);

    return 0;
}
```

编译运行：

```bash
gcc -std=c11 -Wall -Wextra -Werror swap_vs_array.c -o swap_vs_array
./swap_vs_array
```

实测运行输出：

```text
调用 swapByValue 前: num1 = 10, num2 = 20
[swapByValue 函数内] a = 20, b = 10
调用 swapByValue 后: num1 = 10, num2 = 20 (原变量未改变!)

调用 swapFirstTwo 前: nums[0] = 10, nums[1] = 20
调用 swapFirstTwo 后: nums[0] = 20, nums[1] = 10 (原数组被原地修改!)
```

为什么会这样？
- 调用 `swapByValue(num1, num2)` 时，系统只在 `swapByValue` 的栈帧里复制了 `10` 和 `20` 两个数字副本；函数内部把副本换了个底朝天，返回后副本销毁，`main` 里的 `num1`、`num2` 纹丝不动（如果你想跨函数交换两个普通 `int`，必须用到第 12 课的指针写法 `swap(int *a, int *b)`）。
- 调用 `swapFirstTwo(nums, size)` 时，C 语言**不会**把整个数组拷贝一份（想象一下如果数组有 100 MB，每次传参都拷贝会拖垮性能），而是只把 `nums[0]` 所在的**内存首地址**传给了形参 `arr`。于是函数内写的 `arr[0]` 和 `arr[1]` 直接顺着这个地址读写 `main` 的原始内存！

### 2.2 必须警惕的副产品：`sizeof(array)` 在函数内失效

数组退化带来了一个新手几乎人人必踩的经典陷阱：**一旦数组传进函数，函数内部就彻底失去了数组总长度的信息**。来看实测代码 `array_decay_demo.c`：

```c
#include <stdio.h>

void inspectArray(int array[]) {
    // 警告：此处 array 已经退化为 int * 指针（64 位 Linux 下占 8 字节）
    printf("[函数内部] sizeof(array) = %zu 字节\n", sizeof(array));
    printf("[函数内部] 误算出的元素个数 = %zu\n", sizeof(array) / sizeof(array[0]));
}

int main(void) {
    int array[] = {9, 1, 8, 2, 7, 3, 6, 4, 5};
    printf("[main 内部] sizeof(array) = %zu 字节\n", sizeof(array));
    printf("[main 内部] 正确的元素个数 = %zu\n", sizeof(array) / sizeof(array[0]));
    inspectArray(array);
    return 0;
}
```

用 GCC 编译（开启 `-Wall -Wextra`）并运行：

```bash
gcc -std=c11 -Wall -Wextra array_decay_demo.c -o array_decay_demo
./array_decay_demo
```

编译器给出的真实警告与程序运行输出如下：

```text
array_decay_demo.c: In function ‘inspectArray’:
array_decay_demo.c:5:59: warning: ‘sizeof’ on array function parameter ‘array’ will return size of ‘int *’ [-Wsizeof-array-argument]
array_decay_demo.c:6:57: warning: ‘sizeof’ on array function parameter ‘array’ will return size of ‘int *’ [-Wsizeof-array-argument]
[main 内部] sizeof(array) = 36 字节
[main 内部] 正确的元素个数 = 9
[函数内部] sizeof(array) = 8 字节
[函数内部] 误算出的元素个数 = 2
```

注意看最后两行：原本 9 个 `int` 共 `36` 字节，传进 `inspectArray` 后 `sizeof(array)` 变成了 `8` 字节（64 位系统下一个内存地址指针的长度），除以 `sizeof(int)`（4 字节）后错误地算出了 `2`！**这就是为什么 C 语言中凡是处理数组的函数，几乎都必须成对传入 `(array, size)` 两个参数。**

> [!TIP]
> **逆向视角衔接：为什么 Ghidra 反编译出的排序函数看不到 `int array[]`？**
>
> 在编译器眼中，函数声明 `void sort(int array[], int size)` 与 `void sort(int *array, int size)` 是**100% 完全等价**的。编译成机器码后，CPU 根本不知道什么叫“数组”，它只看到第一个参数寄存器（Linux x86-64 下是 `RDI`）里存着一个内存起始地址，第二个参数寄存器（`RSI`）里存着元素个数 `size`。因此，你在 Ghidra/IDA 中看到的反编译签名永远是 `void sort(int *param_1, int param_2)`，而不是 `int array[]`——记住这个规律，以后读反编译代码就不会被 `*param_1` 吓到。

---

## 三、数组排序实战：手写冒泡排序（Bubble Sort）（02:32:45）

掌握了“三步交换”和“数组传参原地修改”两大前置能力后，我们正式进入原视频 `02:32:45` 小节的核心实战：**冒泡排序（Bubble Sort）**。

### 3.1 冒泡排序原理与完整控制流

冒泡排序的思想非常朴素：
- 我们把数组想象成一列等待排队的人。
- **每一轮（Pass）**，我们从最左边下标 `0` 开始，依次让相邻的两个人 `array[j]` 和 `array[j + 1]` 比较身高（数值）。
- 如果是**升序排列**，只要左边比右边高（`array[j] > array[j + 1]`），就立刻交换两人的位置。
- 这样一轮扫下来，全场最高（最大）的那个人一定会被一路推到最右边末尾并固定下来，就像水底最轻的大气泡一路冒到水面一样。
- 下一轮就不需要再理会末尾已经站好位置的“最大值”了，只需在剩下的未排序区间重复同样动作。对于长度为 `size` 的数组，最多只需 `size - 1` 轮即可让全部元素归位（因为当其余 `size - 1` 个元素都归位时，剩下的最后 1 个元素自然也在正确位置）。

下面用流程图完整描绘冒泡排序的双层循环执行路径：

```mermaid
flowchart TD
    A["开始：传入数组首地址 array 与元素个数 size"] --> B["初始化外层轮次计数器 i = 0"]
    B --> C{"外层条件：i < size - 1 ?"}
    C -->|"否：所有轮次结束"| Z["返回调用方（数组已原地有序）"]
    C -->|"是：进入第 i 轮扫描"| D["初始化内层下标 j = 0"]
    D --> E{"内层条件：j < size - i - 1 ?"}
    E -->|"否：本轮最大值已沉底"| I["外层递增：i = i + 1"]
    I --> C
    E -->|"是：比较相邻元素"| F{"满足逆序：array[j] > array[j + 1] ?"}
    F -->|"是"| G["三步交换 array[j] 与 array[j + 1]"]
    F -->|"否"| H["内层递增：j = j + 1"]
    G --> H
    H --> E
```

### 3.2 第一轮冒泡过程逐格图解

以原视频的经典数组 `{9, 1, 8, 2, 7, 3, 6, 4, 5}`（`size = 9`）为例，来看第 1 轮（`i = 0`，内层 `j` 从 `0` 走到 `7`）是如何把最大值 `9` 一路推向末尾的：

```text
初始数组:  [9, 1, 8, 2, 7, 3, 6, 4, 5]    (下标 0..8)
           ^^ ^^
j = 0: 比较 9 > 1 (真，交换) -> [1, 9, 8, 2, 7, 3, 6, 4, 5]
                                   ^^ ^^
j = 1: 比较 9 > 8 (真，交换) -> [1, 8, 9, 2, 7, 3, 6, 4, 5]
                                      ^^ ^^
j = 2: 比较 9 > 2 (真，交换) -> [1, 8, 2, 9, 7, 3, 6, 4, 5]
                                         ^^ ^^
j = 3: 比较 9 > 7 (真，交换) -> [1, 8, 2, 7, 9, 3, 6, 4, 5]
                                            ^^ ^^
j = 4: 比较 9 > 3 (真，交换) -> [1, 8, 2, 7, 3, 9, 6, 4, 5]
                                               ^^ ^^
j = 5: 比较 9 > 6 (真，交换) -> [1, 8, 2, 7, 3, 6, 9, 4, 5]
                                                  ^^ ^^
j = 6: 比较 9 > 4 (真，交换) -> [1, 8, 2, 7, 3, 6, 4, 9, 5]
                                                     ^^ ^^
j = 7: 比较 9 > 5 (真，交换) -> [1, 8, 2, 7, 3, 6, 4, 5 | 9]
                                 <---- 下一轮待排序 ---->  ^ 已归位!
```

请注意 `j` 停在了 `7`（即 `size - 0 - 1 - 1 = 7`，循环条件 `j < 8`）：此时访问的最后一个元素对是 `array[7]` 和 `array[8]`，刚刚好贴紧数组右边界！

### 3.3 整型数组冒泡排序完整实现：`bubble_sort_int.c`

下面我们完整实现原视频中的 `sort` 和 `printArray` 函数，并在每轮外层循环结束时打印一次数组快照，帮助你肉眼观察数据“冒泡”的全过程：

```c
#include <stdio.h>

// 打印整型数组的所有元素
void printArray(int array[], int size) {
    for (int i = 0; i < size; i++) {
        printf("%d ", array[i]);
    }
    printf("\n");
}

// 冒泡排序（升序）：原地修改调用方传入的数组
void sort(int array[], int size) {
    // 外层循环：总共最多需要 size - 1 轮
    for (int i = 0; i < size - 1; i++) {
        // 内层循环：每轮将未排序区间的最大值“冒泡”推至末尾
        // 注意上界是 size - i - 1，避免 array[j + 1] 越界，同时跳过已归位的末尾 i 个元素
        for (int j = 0; j < size - i - 1; j++) {
            // 若前一个元素大于后一个元素，则交换二者（改为 '<' 即为降序）
            if (array[j] > array[j + 1]) {
                int temp = array[j];
                array[j] = array[j + 1];
                array[j + 1] = temp;
            }
        }
        printf("第 %d 轮结束: ", i + 1);
        printArray(array, size);
    }
}

int main(void) {
    int array[] = {9, 1, 8, 2, 7, 3, 6, 4, 5};
    // 必须在数组退化为指针之前，计算数组的元素个数
    int size = (int)(sizeof(array) / sizeof(array[0]));

    printf("排序前数组: ");
    printArray(array, size);
    printf("--------------------------------\n");

    sort(array, size);

    printf("--------------------------------\n");
    printf("排序后数组: ");
    printArray(array, size);

    return 0;
}
```

编译与运行：

```bash
gcc -std=c11 -Wall -Wextra -Werror bubble_sort_int.c -o bubble_sort_int
./bubble_sort_int
```

实测运行输出：

```text
排序前数组: 9 1 8 2 7 3 6 4 5 
--------------------------------
第 1 轮结束: 1 8 2 7 3 6 4 5 9 
第 2 轮结束: 1 2 7 3 6 4 5 8 9 
第 3 轮结束: 1 2 3 6 4 5 7 8 9 
第 4 轮结束: 1 2 3 4 5 6 7 8 9 
第 5 轮结束: 1 2 3 4 5 6 7 8 9 
第 6 轮结束: 1 2 3 4 5 6 7 8 9 
第 7 轮结束: 1 2 3 4 5 6 7 8 9 
第 8 轮结束: 1 2 3 4 5 6 7 8 9 
--------------------------------
排序后数组: 1 2 3 4 5 6 7 8 9 
```

**关键细节复盘**：
- **想改成降序怎么办？** 只需要把 `if (array[j] > array[j + 1])` 中的大于号 `>` 改成小于号 `<`，即可将最小值一步步推到最右侧，实现从大到小排列。
- **为什么要减去 `i`（`size - i - 1`）？** 观察上面的真实输出：第 1 轮结束末尾 `9` 归位，第 2 轮结束末尾 `8 9` 归位，第 3 轮结束 `7 8 9` 归位……每多走 1 轮，末尾就多 1 个绝不需要再比较的元素。写成 `size - i - 1` 相比单纯的 `size - 1` 可以减少大约一半的无意义比较次数。

> [!WARNING]
> **数组排序三大高频坑点与避坑清单**
>
> 1. **内层循环漏写 `- 1` 导致越界读写（Off-by-One Bug）**：若把 `j < size - i - 1` 错写成 `j < size - i`，当 `i = 0, j = size - 1` 时会越界访问并可能交换 `array[size]`，直接污染相邻栈内存！
> 2. **对无符号长度 `size_t` 做 `size - 1` 引发整数下溢**：若将参数类型改为无符号 `size_t size` 且传入空数组 `size = 0`，`size - 1` 不会得到 `-1`，而是回绕（Underflow）成 `0xFFFFFFFFFFFFFFFF`，瞬间引发越界与段错误！务必先加防御判断 `if (size < 2) return;`。
> 3. **把无 `'\0'` 的普通 `char` 数组误传给 `%s`**：下一节的 `letters` 数组末尾没有 `'\0'`，若误写 `printf("%s\n", letters)` 会导致越界读取相邻栈字节（在安全领域即典型的**栈信息泄露**）。

### 3.4 字符数组排序实战：`bubble_sort_char.c`

原视频结尾还顺带展示了如何把同一套排序逻辑套用到 `char` 字符数组上。为什么 `char` 也能用 `>` 直接比大小？因为在计算机内存里，**不存在真正的“字母”，每个 `char` 存储的都是它的 ASCII 整数编码**（例如 `'A'` 是 `65`，`'B'` 是 `66`，`'F'` 是 `70`）。

```c
#include <stdio.h>

// 对字符数组按 ASCII 编码升序排列
void sortChars(char array[], int size) {
    for (int i = 0; i < size - 1; i++) {
        for (int j = 0; j < size - i - 1; j++) {
            // char 在 C 语言中本质上是 1 字节整数，可直接按 ASCII 值比较大小
            if (array[j] > array[j + 1]) {
                char temp = array[j];
                array[j] = array[j + 1];
                array[j + 1] = temp;
            }
        }
    }
}

// 同时打印字符本身及其对应的十进制 ASCII 码
void printCharArray(char array[], int size) {
    for (int i = 0; i < size; i++) {
        printf("%c(%d) ", array[i], (int)array[i]);
    }
    printf("\n");
}

int main(void) {
    // 注意：这不是以 '\0' 结尾的字符串，而是普通字符数组
    char letters[] = {'F', 'A', 'D', 'B', 'C'};
    int size = (int)(sizeof(letters) / sizeof(letters[0]));

    printf("排序前: ");
    printCharArray(letters, size);

    sortChars(letters, size);

    printf("排序后: ");
    printCharArray(letters, size);

    return 0;
}
```

编译运行：

```bash
gcc -std=c11 -Wall -Wextra -Werror bubble_sort_char.c -o bubble_sort_char
./bubble_sort_char
```

实测运行输出：

```text
排序前: F(70) A(65) D(68) B(66) C(67) 
排序后: A(65) B(66) C(67) D(68) F(70) 
```

> [!TIP]
> **逆向视角衔接：在反编译代码中秒认冒泡排序与 Patching 反转逻辑**
>
> 当你在 Ghidra 反编译窗口里看到以下“三联特征”同时出现时，几乎可以闭眼判定这是一个**冒泡排序函数**：
> 1. 函数接收 `(指针, 整数长度)` 两个参数；
> 2. 存在两层 `for`（或 `while`）嵌套循环，且内层循环上界包含 `长度 - 外层变量 - 1`；
> 3. 内层循环体中存在 `arr[j]` 与 `arr[j + 1]` 的大小比较，紧接着一段 3 行的临时变量交换代码。
>
> 此外，升序（`>`）和降序（`<`）在底层 x86-64 汇编中往往只相差**一条条件跳转指令**（例如 `jle` 改为 `jge`，仅 1 个操作码字节的差别）。到了阶段 3 实战修改二进制（Binary Patching）时，你只要改这 1 个字节，就能在不重新编译源码的前提下把程序的升序排行榜直接改成降序！

---

## 四、进阶观察与前后课程衔接

仔细回头看第 3.3 节 `bubble_sort_int.c` 的运行输出，你会发现一个耐人寻味的现象：
- **第 4 轮结束时**，数组其实就已经变成了 `1 2 3 4 5 6 7 8 9`（完全有序）；
- 但程序并不知道，它依然老老实实地空跑了第 5、6、7、8 轮！

如何在不改变冒泡排序本质的前提下消除这些多余轮次？只需要引入一个 `bool swapped` 标志位：每轮开始前将其设为 `false`，只要本轮发生了至少一次交换就置为 `true`；如果一整轮扫描下来 `swapped` 依然是 `false`，说明所有相邻元素都已满足有序关系，直接 `break` 提前结束外层循环！你可以立刻在下面的**课后练习 1** 中亲手实现它。

同时，请留意本课为后续关键章节埋下的两条伏笔：
- **衔接第 9 课（结构体 `struct`）**：现实中的程序很少只排一串孤零零的数字，更多时候是按“分数”或“ID”给一组用户结构体排序——交换的单位将从单个 `int` 升级为一整个 `struct` 对象。
- **衔接第 12 课（指针与内存地址）**：本课我们看到 `swapByValue(int a, int b)` 无法改变 `main` 里的标量变量；到了第 12 课学完指针后，我们将用 `swap(int *a, int *b)` 彻底解开这个限制，真正掌握按地址传递的威力。

---

## 课后动手小练习

### 练习 1：实现降序冒泡排序与 `swapped` 提前终止优化

**题目要求**：
基于第 3.3 节的 `bubble_sort_int.c`，编写一个 `sortDescendingOptimized(int array[], int size)` 函数，对数组 `{42, 95, 78, 100, 63, 88}` 进行**降序**排列（从大到小），并满足：
1. 引入 `<stdbool.h>` 与 `swapped` 标志位，若某轮未发生任何交换则打印提示并提前终止；
2. 统计并输出整个排序过程的**总比较次数**与**总交换次数**，对比不加优化时的最坏比较次数（$5+4+3+2+1=15$ 次）。

<details>
<summary>点击查看参考答案与解析</summary>

完整可编译参考代码（`ex1_desc_opt.c`）：

```c
#include <stdio.h>
#include <stdbool.h>

// 降序冒泡排序（带 swapped 提前终止优化）
void sortDescendingOptimized(int array[], int size) {
    int compareCount = 0;
    int swapCount = 0;

    for (int i = 0; i < size - 1; i++) {
        bool swapped = false; // 记录本轮是否发生过交换

        for (int j = 0; j < size - i - 1; j++) {
            compareCount++;
            // 降序：如果左边比右边小，就交换（把小的推向右边）
            if (array[j] < array[j + 1]) {
                int temp = array[j];
                array[j] = array[j + 1];
                array[j + 1] = temp;
                swapped = true;
                swapCount++;
            }
        }

        // 若一整轮都没有任何交换，说明数组已完全有序，提前退出
        if (!swapped) {
            printf("在第 %d 轮检测到零交换，提前终止排序！\n", i + 1);
            break;
        }
    }

    printf("总比较次数: %d, 总交换次数: %d\n", compareCount, swapCount);
}

int main(void) {
    int scores[] = {42, 95, 78, 100, 63, 88};
    int size = (int)(sizeof(scores) / sizeof(scores[0]));

    sortDescendingOptimized(scores, size);

    printf("降序结果: ");
    for (int i = 0; i < size; i++) {
        printf("%d ", scores[i]);
    }
    printf("\n");

    return 0;
}
```

编译运行与实测输出：

```bash
gcc -std=c11 -Wall -Wextra -Werror ex1_desc_opt.c -o ex1_desc_opt && ./ex1_desc_opt
```

```text
在第 4 轮检测到零交换，提前终止排序！
总比较次数: 14, 总交换次数: 9
降序结果: 100 95 88 78 63 42 
```

**解析**：加上 `swapped` 标志位后，如果输入数组原本就是有序的，程序在第 1 轮走完 `size - 1` 次比较发现零交换就会立刻 `break`，最好时间复杂度直接从 $O(n^2)$ 优化到 $O(n)$。

</details>

---

### 练习 2：综合挑战——按字典序排序一个字符串数组

**题目要求**：
结合第 6 课学过的 `strcmp`、第 7 课的二维字符数组（字符串数组）以及本课的交换与排序知识，将逆向工具名称数组：
```c
char tools[][16] = {"x64dbg", "ghidra", "gdb", "radare2", "ida"};
```
按 **ASCII 字典序升序**排列并打印输出。思考：为什么这里交换相邻两行时，不能用 `=`，而用定长 `memcpy` 比 `strcpy` 更稳妥？

<details>
<summary>点击查看参考答案与解析</summary>

完整可编译参考代码（`ex2_sort_strings.c`）：

```c
#include <stdio.h>
#include <string.h>

#define MAX_LEN 16

// 使用 strcmp 比较字符串字典序，并通过定长 memcpy 安全交换整行缓冲区
void sortStrings(char words[][MAX_LEN], int count) {
    char temp[MAX_LEN];

    for (int i = 0; i < count - 1; i++) {
        for (int j = 0; j < count - i - 1; j++) {
            // strcmp(a, b) > 0 表示 a 的字典序排在 b 之后
            if (strcmp(words[j], words[j + 1]) > 0) {
                // 每一行都是独立的 MAX_LEN 字节定长槽位，整块拷贝绝不会越界
                memcpy(temp, words[j], MAX_LEN);
                memcpy(words[j], words[j + 1], MAX_LEN);
                memcpy(words[j + 1], temp, MAX_LEN);
            }
        }
    }
}

int main(void) {
    char tools[][MAX_LEN] = {"x64dbg", "ghidra", "gdb", "radare2", "ida"};
    int count = (int)(sizeof(tools) / sizeof(tools[0]));

    sortStrings(tools, count);

    printf("按字典序排序后的逆向工具列表:\n");
    for (int i = 0; i < count; i++) {
        printf("  [%d] %s\n", i, tools[i]);
    }

    return 0;
}
```

编译运行与实测输出：

```bash
gcc -std=c11 -Wall -Wextra -Werror ex2_sort_strings.c -o ex2_sort_strings && ./ex2_sort_strings
```

```text
按字典序排序后的逆向工具列表:
  [0] gdb
  [1] ghidra
  [2] ida
  [3] radare2
  [4] x64dbg
```

**解析**：
1. 二维字符数组 `words[][MAX_LEN]` 在内存中是连续排列的若干个 `16` 字节定长槽位，相邻行 `words[j]` 与 `words[j + 1]` 严格互不重叠。
2. 直接使用 `memcpy(..., MAX_LEN)` 按固定字节数整块搬运，既不需要扫描 `'\0'`，又彻底杜绝了因缺少 `'\0'` 引发的越界拷贝，同时在 GCC 高警告等级（`-Werror`）下也不会触发 `snprintf` 对同基底数组指针的重叠警告（`-Wrestrict`）。

</details>

---

### 练习 3：逆向读码初体验——还原一段 Ghidra 风格的反编译函数

**题目要求**：
下面是一段模仿 Ghidra 反编译变量命名风格构造的教学示例 C 代码（原始变量名已在编译时被剥离）：

```c
void mystery_func(int *param_1, int param_2) {
    int iVar1;
    int iVar2;
    int iVar3;

    for (iVar2 = 0; iVar2 < param_2 - 1; iVar2 = iVar2 + 1) {
        for (iVar3 = 0; iVar3 < (param_2 - iVar2) - 1; iVar3 = iVar3 + 1) {
            if (param_1[iVar3] < param_1[iVar3 + 1]) {
                iVar1 = param_1[iVar3];
                param_1[iVar3] = param_1[iVar3 + 1];
                param_1[iVar3 + 1] = iVar1;
            }
        }
    }
    return;
}
```

请回答以下 3 个问题：
1. 这个函数实现了什么算法？是升序还是降序？
2. 请为 `param_1`、`param_2`、`iVar1`、`iVar2`、`iVar3` 还原出清晰的人类可读变量名。
3. 如果调用方传入的数组为 `{3, 7, 1, 9, 4}` 且 `param_2 = 5`，调用结束后数组内容是什么？如果误传 `param_2 = 0`，由于参数类型是有符号 `int`，函数会发生越界崩溃吗？

<details>
<summary>点击查看参考答案与解析</summary>

1. **算法与方向**：这是一个标准的**降序冒泡排序（Descending Bubble Sort）**函数。关键依据是 `if (param_1[iVar3] < param_1[iVar3 + 1])`——当前面的元素小于后面元素时触发三步交换，从而把更小的元素逐步推向数组末尾。
2. **变量语义还原（对应 Ghidra 中按 `L` 键重命名变量的工作流）**：
   - `param_1` → `array`（整型数组首元素指针）
   - `param_2` → `size`（数组元素个数）
   - `iVar1` → `temp`（三步交换用的临时变量）
   - `iVar2` → `i`（外层轮次循环计数器）
   - `iVar3` → `j`（内层相邻元素扫描下标）
3. **运行结果与边界分析**：
   - 传入 `{3, 7, 1, 9, 4}` 后，原数组会被原地修改为 `{9, 7, 4, 3, 1}`。
   - 若误传 `param_2 = 0`，由于 `param_2` 是**有符号** `int`，`param_2 - 1` 计算结果为 `-1`；外层循环条件 `0 < -1` 为假，循环体一次也不会执行，因此**不会发生越界崩溃**（但若 `param_2` 是无符号 `unsigned int` / `size_t`，`0 - 1` 会下溢成极大正数并导致严重越界崩溃！这在逆向漏洞挖掘中是非常值得关注的有符号/无符号差异）。

</details>

<!-- NEXT_STEP_NAV_START -->
---

> ⬅️ 上一课：[一维数组、二维数组与字符串数组](./07-arrays-and-2d-arrays.md) ｜ 📖 [本课目录](./README.md) ｜ ➡️ 下一课：[结构体（struct）、typedef、结构体数组与枚举（enum）](./09-structs-typedef-and-enums.md)
