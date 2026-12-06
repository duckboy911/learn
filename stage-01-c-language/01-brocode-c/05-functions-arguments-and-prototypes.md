# 第 5 课：函数、参数传递、返回值、三元运算符与函数原型（Functions, Arguments, Return, Ternary Operator & Prototypes）

> 📍 **当前位置**：[首页](../../README.md) › [🧭 通关向导](../../LEARNING-PATH.md) › [阶段 1](../README.md) › [1.1 C 语言指针、堆内存与过关实战](./README.md) › 第 5 / 15 课

> | 项目 | 内容 |
> | :--- | :--- |
> | **所属阶段** | [阶段 1：C 语言基础（指针与内存）](../README.md) |
> | **所属课程** | [1.1 C 语言完整入门与过关实战 — Bro Code C Programming](./README.md)（第 5 / 15 课） |
> | **原视频 / 课程直达链接** | [Bro Code C Programming Full Course（01:29:16 处直达）](https://www.youtube.com/watch?v=87SH2Cn0s9A&t=5356s) |
> | **时长 / 章节范围** | `01:29:16–01:45:57`（共 16 分 41 秒，含 5 个精确时间戳小节） |
> | **前置知识** | 第 1–4 课（GCC 编译流程、变量与基础数据类型、`printf` 格式化输出、基本运算符与 `if / else` 条件分支） |
> | **资料溯源与严谨度标注** | 基于 Bro Code 原视频元数据、精确章节时间戳及标准 C11/C17（Linux x86-64 GCC 13.3）规范编写；文中所有 C 代码示例、编译输出与 `-O2` 汇编片段均已在本地 GCC 环境实测验证，并补充了 Ghidra / IDA 逆向视角对照；原视频逐帧演示细节请对照原视频。 |

**本课涵盖的 Bro Code 原视频精确时间戳小节：**

- [`01:29:16`](https://www.youtube.com/watch?v=87SH2Cn0s9A&t=5356s) — `functions 📞`（函数定义、调用与代码复用）
- [`01:31:53`](https://www.youtube.com/watch?v=87SH2Cn0s9A&t=5513s) — `arguments 📧`（实参与形参、作用域隔离与按值传递）
- [`01:35:46`](https://www.youtube.com/watch?v=87SH2Cn0s9A&t=5746s) — `return statement 🔙`（返回值类型、`return` 提前返回与结果接收）
- [`01:38:27`](https://www.youtube.com/watch?v=87SH2Cn0s9A&t=5907s) — `ternary operator ❓`（三元条件运算符及其表达式特性）
- [`01:41:20`](https://www.youtube.com/watch?v=87SH2Cn0s9A&t=6080s) — `function prototypes 🤖`（函数原型声明与编译期参数检查）

---

## 本节学习目标

完成本课学习与本地编译实验后，你应当能够做到：

1. **正确定义与调用 C 函数**：理解“函数定义”与“函数调用”的控制流跳转机制，合理使用 `void` 表示无返回值或无参数。
2. **区分实参（Argument）与形参（Parameter）**：理解函数之间的局部变量隔离机制，掌握 C 语言默认的**按值传递（Pass by Value）**特性，解释为何修改形参不会影响调用者的原变量。
3. **熟练使用 `return` 返回计算结果**：编写带明确返回类型（如 `int`、`double`）的函数，并能使用提前返回（Early Return）简化校验逻辑。
4. **正确运用三元运算符（`? :`）**：理解它作为“表达式”与 `if / else`“语句”的区别，能在简单二选一赋值与返回中写出简洁易读的代码。
5. **规范编写函数原型（Function Prototype）**：解释为何 C 编译器需要提前看到函数签名，能借此在编译期拦截参数个数或类型不匹配的错误，并建立对反编译器（Ghidra / IDA）函数签名的初步直觉。

---

## 核心英文术语对照表

| 英文术语 | 中文含义 | 本课核心理解 |
| :--- | :--- | :--- |
| **Function** | 函数 | 一段可重复调用的独立代码块，也是二进制逆向分析中的基本逻辑单元 |
| **Function Call / Invocation** | 函数调用 | 在调用点暂停当前流程、跳转到目标函数执行，结束后再返回原处继续 |
| **Caller / Callee** | 调用者 / 被调用者 | 例如 `main()` 调用 `square()` 时，`main` 是 Caller，`square` 是 Callee |
| **Argument (Actual Parameter)** | 实参 | 调用函数时实际传入的具体数值或变量（如 `hello(name, 21)` 中的 `name` 和 `21`） |
| **Parameter (Formal Parameter)** | 形参 | 函数定义括号中用来接收实参的占位变量（如 `void hello(const char name[], int age)`） |
| **Pass by Value** | 按值传递 | C 语言默认传参机制：把实参的值复制一份放进形参，函数内修改副本不影响原变量 |
| **Return Statement** | 返回语句 | 立即终止当前函数执行，并将一个匹配返回类型的值交回给调用者 |
| **`void` Type** | 空类型 | 写在返回类型处表示“不返回任何值”；写在参数列表处表示“不接收任何参数” |
| **Ternary Operator** | 三元运算符 | 形式为 `(条件) ? 表达式1 : 表达式2`，是能直接产生结果的精简条件表达式 |
| **Function Prototype** | 函数原型（声明） | 不含函数体、以分号结尾的函数签名，告诉编译器函数的返回类型与参数规格 |
| **Function Signature** | 函数签名 | 由函数名、参数类型及顺序（在逆向视角通常连同返回类型）构成的接口描述 |
| **Implicit Declaration** | 隐式声明 | 调用未事先声明的函数时旧式 C 编译器的猜测行为，极易导致参数错乱与未定义行为 |

---

## 一、函数基础：代码封装与调用流程（`functions`，01:29:16）

在前四课里，我们的所有代码几乎都堆在 `main()` 函数的大括号里面。当某段逻辑需要执行 3 次、10 次甚至 100 次时，直接复制粘贴代码会带来两个灾难：一是代码迅速膨胀；二是只要改动其中一个细节，就必须手动修改每一处副本，极易遗漏。

**函数（Function）**的核心思想就是把一段完成特定任务的代码封装起来并起一个名字。需要执行时，只需写出 `函数名();` 即可**调用（Call）**它。

### 1. 函数定义的基本语法

```c
返回类型 函数名(参数列表) {
    // 函数体：具体要执行的语句
}
```

如果函数只负责打印信息、不需要向调用者交回计算结果，返回类型写 `void`；如果不需要接收任何输入，在现代标准 C 语言中建议将参数列表明确写为 `(void)`。

### 2. 可运行示例：封装重复逻辑

将以下代码保存为 `01_basic_function.c`：

```c
#include <stdio.h>

// 定义一个无返回值（void）、无参数（void）的函数
void birthday(void) {
    printf("\nHappy birthday to you!");
    printf("\nHappy birthday to you!");
    printf("\nHappy birthday dear... YOU!");
    printf("\nHappy birthday to you!\n");
}

int main(void) {
    // 连续调用 3 次 birthday()，避免把 4 行 printf 重复写 3 遍
    birthday();
    birthday();
    birthday();

    return 0; // 向操作系统返回 0，表示程序正常结束
}
```

使用 GCC 编译并运行：

```bash
gcc -std=c17 -Wall -Wextra -o 01_basic_function 01_basic_function.c
./01_basic_function
```

运行输出：

```text

Happy birthday to you!
Happy birthday to you!
Happy birthday dear... YOU!
Happy birthday to you!

Happy birthday to you!
Happy birthday to you!
Happy birthday dear... YOU!
Happy birthday to you!

Happy birthday to you!
Happy birthday to you!
Happy birthday dear... YOU!
Happy birthday to you!
```

### 3. 控制流是如何跳转的？

程序永远从 `main()` 入口开始按顺序执行。每遇到一次函数调用，CPU 就会**记下下一条要执行的地址（返回地址）**，跳转到被调函数内部运行；当被调函数运行到末尾的 `}`（或 `return`）时，再精准跳回刚才记住的位置继续往下走：

```mermaid
flowchart TD
    A["操作系统启动程序，进入 main()"] --> B["第 1 次调用 birthday()"]
    B --> C["执行 birthday() 内部 4 行 printf"]
    C --> D["返回 main()，继续执行第 2 次调用"]
    D --> E["执行 birthday() 内部 4 行 printf"]
    E --> F["返回 main()，继续执行第 3 次调用"]
    F --> G["执行 birthday() 内部 4 行 printf"]
    G --> H["返回 main()，执行 return 0 结束程序"]
```

---

## 二、参数传递与实参/形参：函数之间的“信使”（`arguments`，01:31:53）

在实际开发中，函数很少是死板不变的——我们往往希望把 `main()` 里的姓名、年龄、密钥或用户输入交给另一个函数去处理。

但 C 语言中有一条铁律：**每个函数都有自己独立的局部作用域（Local Scope），函数彼此“看不见”对方内部的局部变量**。就像两间拉上窗帘的房间，`birthday()` 无法直接伸手去拿 `main()` 里定义的 `user_name` 和 `user_age`。想让函数共享数据，就必须通过**参数传递**把数据“寄”过去。

### 1. 实参（Argument）与形参（Parameter）

初学者最容易混淆这两个词，用一句话记住它们：

- **形参（Parameter）**：写在**函数定义**括号里的变量声明，相当于“收件箱的格子”，规定了需要几个数据、分别是什么类型。
- **实参（Argument）**：写在**函数调用**括号里的具体值或表达式，相当于“真正寄出去的包裹”。

调用时，实参与形参必须做到**数量一致、顺序一致、类型兼容**。

### 2. 核心原理：按值传递（Pass by Value）

在 C 语言中，当你把一个普通变量（如 `int user_age = 21;`）作为实参传给函数时，C 语言做的并不是把原变量交出去，而是**把它的数值复制一份**放入被调函数的形参中。因此，被调函数无论怎样修改形参，都只改动了自己的“复印件”，`main()` 里的原变量纹丝不动。

将以下代码保存为 `02_arguments.c` 并实测：

```c
#include <stdio.h>

// 形参（Parameters）：name 接收字符串，age 接收整数的副本
void birthday(const char name[], int age) {
    printf("Happy birthday dear %s!\n", name);
    printf("You are %d years old!\n", age);
}

// 演示 C 语言的“按值传递（Pass by Value）”
void try_add_ten(int value) {
    value = value + 10; // 只修改了当前函数内部的副本 value
    printf("[try_add_ten 内部] value = %d\n", value);
}

int main(void) {
    char user_name[] = "Alice";
    int user_age = 21;

    // 实参（Arguments）：按顺序传入 user_name 和 user_age
    birthday(user_name, user_age);

    printf("\n[调用前 main 中] user_age = %d\n", user_age);
    try_add_ten(user_age); // 把 user_age 的值 21 复制一份交给 value
    printf("[调用后 main 中] user_age = %d\n", user_age); // 依然是 21！

    return 0;
}
```

编译与运行：

```bash
gcc -std=c17 -Wall -Wextra -o 02_arguments 02_arguments.c
./02_arguments
```

运行输出：

```text
Happy birthday dear Alice!
You are 21 years old!

[调用前 main 中] user_age = 21
[try_add_ten 内部] value = 31
[调用后 main 中] user_age = 21
```

为什么 `try_add_ten` 里已经加了 10，`main()` 里的 `user_age` 却仍是 `21`？从内存**调用栈（Call Stack）**视角看一目了然：

```text
+-----------------------------------+
|        main() 的栈帧 (Caller)      |
|  user_age = 21  (原变量，地址 A)    |
+-----------------+-----------------+
                  |
                  |  调用 try_add_ten(user_age)：仅复制数值 21
                  v
+-----------------------------------+
|    try_add_ten() 的栈帧 (Callee)   |
|  value = 21  --->  修改为 31       |
|  (独立副本，地址 B；函数结束即销毁)   |
+-----------------------------------+
```

**补充说明**：上面 `birthday(const char name[], int age)` 中的字符数组 `name[]` 稍微特殊——在 C 语言中，数组作为参数传递时会退化为指向首元素的指针（我们会在第 7 课数组和第 12 课指针中深入拆解）。加上 `const` 修饰是为了明确承诺“函数内部只读取、不修改这段字符串”。

> [!TIP]
> **逆向视角衔接：反编译器里的 `FUN_xxx`、`param_1` 与调用约定**
>
> 当程序被编译为不含调试符号（Stripped）的二进制文件后，Ghidra 或 IDA Pro 仍会依据汇编中的 `CALL` / `RET` 指令切分出一个个独立函数，并按内存地址自动命名为 `FUN_00101149` 或 `sub_140001040`，同时把形参命名为 `param_1`、`param_2`。
> 在 **Linux x86-64（System V AMD64 ABI）** 下，前 6 个整型或指针实参不会压入栈，而是依次通过 CPU 寄存器 **`RDI`、`RSI`、`RDX`、`RCX`、`R8`、`R9`** 传递给被调函数（在 **Windows x64** 下，前 4 个则是 **`RCX`、`RDX`、`R8`、`R9`**）。理解了“谁是调用者、参数按顺序传入、默认按值传递”，未来读反编译代码时你就能一眼追清数据流向！

---

## 三、返回值与 `return` 语句：把计算结果交回调用者（`return statement`，01:35:46）

上一节里，`try_add_ten()` 的修改被锁在了自己的栈帧里，函数结束后就消失了。如果希望函数把算好的结果带回 `main()`，就需要用到 **`return` 语句**。

### 1. `return` 的两个核心作用

1. **交回数据**：将表达式的值返回给调用点，该值的类型必须与函数头声明的**返回类型**一致（或可隐式转换）。
2. **立即结束函数**：一旦执行到 `return`，函数体内它后面的代码统统不再执行，控制权立刻回到调用者。利用这一特性，我们可以写出非常清爽的**提前返回（Early Return / 卫语句）**，避免多层嵌套的 `if / else`。

### 2. 可运行示例：数学计算与 PIN 码校验

将以下代码保存为 `03_return.c`：

```c
#include <stdio.h>

// 返回类型为 double：计算一个浮点数的平方并返回
double square(double x) {
    double result = x * x;
    return result; // 将计算结果交回调用者，函数在此结束
}

// 返回类型为 int：模拟逆向中常见的校验函数（1 表示通过，0 表示失败）
int verify_pin(int input_pin) {
    if (input_pin < 1000 || input_pin > 9999) {
        return 0; // 提前返回（Early Return）：位数不合法直接拒绝
    }
    if (input_pin == 4242) {
        return 1; // 校验成功，返回 1
    }
    return 0; // 默认拒绝
}

int main(void) {
    double x = square(3.14); // 用同类型变量 x 接收返回值
    printf("3.14 的平方 = %.4lf\n", x);

    int ok1 = verify_pin(1234);
    int ok2 = verify_pin(4242);
    printf("PIN 1234 校验结果: %d\n", ok1);
    printf("PIN 4242 校验结果: %d\n", ok2);

    return 0;
}
```

编译并运行：

```bash
gcc -std=c17 -Wall -Wextra -o 03_return 03_return.c
./03_return
```

运行输出：

```text
3.14 的平方 = 9.8596
PIN 1234 校验结果: 0
PIN 4242 校验结果: 1
```

细心的你可能也注意到：`main()` 函数本身也有 `int` 返回类型和 `return 0;`。这里的 `0` 返回给了操作系统（Shell），表示“程序正常执行完毕”；非 `0` 值（如 `1`）通常表示异常退出。在 Linux 终端运行完 `./03_return` 后，你可以紧接着输入 `echo $?` 看到刚刚返回的 `0`。

> [!TIP]
> **逆向视角衔接：返回值寄存器 `EAX / RAX` 与软件授权校验**
>
> 在 x86 / x86-64 架构上，函数的整型与指针返回值几乎都约定放在 **`EAX` / `RAX`** 寄存器中（浮点返回值在 x86-64 上则放在 **`XMM0`** 寄存器中）。
> 这正是新手做 CrackMe 或分析授权验证程序时的经典切入点：软件里往往存在类似 `int verify_pin(int)` 或 `int check_license(...)` 的函数，调用方只看它返回的 `EAX` 是否等于 `1`（或非 `0`）。在后续阶段的动态调试与二进制修补（Patching）中，把一个校验函数的开头改成直接返回 `1`（即 `mov eax, 1; ret`），本质上就是强行改写了该函数的 `return` 值！

---

## 四、三元运算符：精简版 `if / else` 表达式（`ternary operator`，01:38:27）

当逻辑仅仅是“根据一个条件，在两个值之间二选一”时，写满 6 行 `if / else` 往往略显啰嗦。C 语言提供了唯一一个需要 3 个操作数的运算符——**三元条件运算符（Ternary Operator）**。

### 1. 语法结构

```c
(条件表达式) ? 条件为真时的值 : 条件为假时的值;
```

- 先计算 `?` 左边的条件；
- 若条件为**真（非 0）**，整个表达式求值为 `:` 左边的分支（右边分支不会执行）；
- 若条件为**假（0）**，整个表达式求值为 `:` 右边的分支（左边分支不会执行）。

### 2. 它与 `if / else` 的本质区别

`if / else` 是一条**控制语句（Statement）**，本身没有值；而三元运算符是一个**表达式（Expression）**，求值后会直接产出一个结果。因此它可以顺滑地嵌在 `return` 语句、变量初始化或函数实参之中。

### 3. 可运行示例：求两数最大值与成绩判定

将以下代码保存为 `04_ternary.c`：

```c
#include <stdio.h>

// 使用三元运算符求两个整数中的较大值
int find_max(int x, int y) {
    // 等价于：if (x > y) { return x; } else { return y; }
    return (x > y) ? x : y;
}

int main(void) {
    int a = 15;
    int b = 42;
    int max_val = find_max(a, b);
    printf("较大值是: %d\n", max_val);

    // 三元运算符本身是一个表达式，可直接用于赋值（const char * 先理解为“只读字符串”，第 12 课会精讲指针）
    int score = 78;
    const char *status = (score >= 60) ? "PASS" : "FAIL";
    printf("分数 %d 的判定状态: %s\n", score, status);

    return 0;
}
```

编译并运行：

```bash
gcc -std=c17 -Wall -Wextra -o 04_ternary 04_ternary.c
./04_ternary
```

运行输出：

```text
较大值是: 42
分数 78 的判定状态: PASS
```

> [!TIP]
> **逆向视角衔接：从三元运算符到无分支指令 `cmovge`**
>
> 在开启优化（`-O2`）后，现代编译器经常把简单的 `if / else` 和三元运算符编译成**完全相同的无分支汇编**，避免 CPU 分支预测失败的性能损耗。例如把上面的 `04_ternary.c` 用本地 GCC 执行 `gcc -std=c17 -O2 -S -masm=intel -o - 04_ternary.c`，`find_max` 函数仅编译为 5 条指令（核心比较与返回仅 4 条）：
>
> ```asm
> find_max:
>     endbr64             ; Intel CET 安全目标标记（现代 Linux GCC 默认生成）
>     cmp   esi, edi      ; 比较第 2 个参数 y (esi) 与第 1 个参数 x (edi)
>     mov   eax, edi      ; 先将返回值寄存器 eax 设为 x
>     cmovge eax, esi     ; 若 y >= x，则直接把 y 传送覆盖到 eax（无跳转！）
>     ret                 ; 带着 eax 中的结果返回调用者
> ```
>
> 你看：短短 4 行汇编同时印证了本课三个核心概念——参数走 `edi / esi`、三元逻辑变成 `cmovge`、返回值走 `eax`！以后在 Ghidra 中看到简洁的三元表达式，也别惊讶：源码未必真是三元运算符，很可能是编译器优化后的 `if / else` 被反编译器还原成了三元形式。

---

## 五、函数原型与编译期安全检查（`function prototypes`，01:41:20）

细心观察前四节的代码，你会发现我们总是把自定义函数（`birthday`、`square`、`find_max`）写在 `main()` 的**上面**。

这带来一个阅读习惯上的不便：在一个有几十个辅助函数的真实工程里，读者一打开 `.c` 文件最想先看到的是 `main()` 主流程，而不是先翻几百行零散的小工具函数。

那把函数定义挪到 `main()` 下面行不行？直接挪下去会出问题——因为 **C 编译器是自上而下阅读代码的**。当编译器读到 `main()` 里的 `hello(name, age);` 时，如果上面从来没出现过 `hello` 的信息，编译器根本不知道 `hello` 接收几个参数、各是什么类型、返回什么类型！

解决方案就是在 `main()` 之前写一行**函数原型（Function Prototype）**。

### 1. 函数原型 vs 函数定义

- **函数原型（Declaration）**：只写出函数头（返回类型、函数名、参数类型列表），**不含 `{ ... }` 函数体，且末尾必须加分号 `;`**。
- **函数定义（Definition）**：包含 `{ ... }` 完整实现代码，可放在 `main()` 之后，甚至放在另一个 `.c` 源文件中。

### 2. 标准示范：带函数原型的清晰代码结构

将以下代码保存为 `05_prototype.c`：

```c
#include <stdio.h>

// 1. 函数原型（声明）：写在 main 之前，注意末尾必须有分号 ';'
void hello(const char name[], int age);

int main(void) {
    char name[] = "Bro";
    int age = 21;

    // 2. 函数调用：编译器依据上方原型，严格校验参数个数与类型
    hello(name, age);

    return 0;
}

// 3. 函数定义（实现）：放在 main 之后，使主流程代码更靠前、更易读
void hello(const char name[], int age) {
    printf("Hello %s!\n", name);
    printf("You are %d years old.\n", age);
}
```

编译并运行：

```bash
gcc -std=c17 -Wall -Wextra -o 05_prototype 05_prototype.c
./05_prototype
```

运行输出：

```text
Hello Bro!
You are 21 years old.
```

### 3. 为什么函数原型不只是为了“排版好看”？

函数原型更核心的价值是**编译期类型与参数个数检查**。假设我们在 `05_bad_call.c` 中保留了 `void hello(const char name[], int age);` 原型，但在 `main()` 中不小心漏传了第 2 个参数 `age`：

```c
// 错误示例（故意演示编译报错，无法直接编译）
#include <stdio.h>

void hello(const char name[], int age);

int main(void) {
    hello("Bro"); // 故意漏传第 2 个参数 age
    return 0;
}

void hello(const char name[], int age) {
    printf("Hello %s, age %d\n", name, age);
}
```

使用 GCC 编译时，编译器会直接**拒绝编译并给出精准报错**：

```bash
gcc -std=c17 -Wall -Wextra -o 05_bad_call 05_bad_call.c
```

实际编译错误输出：

```text
05_bad_call.c: In function ‘main’:
05_bad_call.c:7:5: error: too few arguments to function ‘hello’
    7 |     hello("Bro"); // 故意漏传第 2 个参数 age
      |     ^~~~~
05_bad_call.c:4:6: note: declared here
    4 | void hello(const char name[], int age);
      |      ^~~~~
```

相反，如果**删掉函数原型**、在没有声明的情况下调用 `hello("Bro")`，在旧标准或未开启严格报错的 C 编译器（例如 GCC 13 默认警告模式）下，编译器可能只吐出一条 `warning: implicit declaration of function 'hello'` 就把程序编出来了！一旦运行，函数内部读取第 2 个参数 `age` 时，就会把 `ESI` 寄存器里残留的未知垃圾值当成年纪打印出来——这就是典型的**未定义行为（Undefined Behavior, UB）**。

此外，每当我们写 `#include <stdio.h>` 时，预处理器其实就是在把标准库头文件里成百上千条 `printf`、`scanf` 等**函数原型**粘贴到文件顶部，好让编译器检查你有没有写错库函数调用。

> [!WARNING]
> **常见坑点与避坑指南**
>
> 1. **原型末尾漏写分号，或签名与定义不一致**：`void hello(const char name[], int age)` 末尾漏掉 `;` 会引发一连串晦涩的语法报错；若原型写 `double foo(int x);` 而定义写成 `int foo(int x)`，编译器也会报 `conflicting types` 错误。
> 2. **C 语言中 `void foo()` 与 `void foo(void)` 的细微差别**：在 C89/C99/C11/C17 标准里，`void foo()` 表示“参数数量与类型**未指定**”，编译器不会阻止你错误地传入 `foo(1, 2, 3)`；只有写成 `void foo(void)` 才明确表示“严格不接受任何参数”（注：直到最新 C23 标准才将两者统一）。因此养成无参函数一律写 `(void)` 的好习惯！
> 3. **非 `void` 函数漏写 `return` 路径**：如果一个返回 `int` 的函数只在 `if` 分支写了 `return 1;`，忘了在 `else` 路径写返回值，程序走到末尾时会把 `EAX` 里的残留垃圾数据当成返回值，属于未定义行为。编译时务必加上 `-Wall -Wextra`，让 GCC 立即抓出 `-Wreturn-type` 警告。
> 4. **不要把三元运算符嵌套成“套娃”**：像 `a ? (b ? c : (d ? e : f)) : g` 这种多层嵌套三元表达式极难阅读和排错，多分支逻辑请老老实实使用 `if / else if / else` 或 `switch`。

---

## 六、综合实战：用函数、原型与三元运算符搭建微型授权校验器

为了把本课 5 个知识点串成一个整体，并提前熟悉未来在逆向分析中高频出现的“主控函数 + 辅助校验函数”结构，我们来编写一个微型序列号校验程序 `06_capstone_sim.c`：

- 文件顶部集中放置**函数原型**（如同工程中的 `.h` 头文件）；
- `main()` 位于上方，主流程清晰可读；
- `calc_checksum()` 演示**参数传递与算术返回**；
- `check_license()` 演示**提前返回 + 嵌套函数调用 + 三元运算符**；
- `format_result()` 演示**根据状态码返回只读字符串**。

```c
#include <stdio.h>

// ========== 函数原型区（类似于头文件 .h 的角色） ==========
int calc_checksum(int a, int b);
int check_license(int user_id, int key);
const char *format_result(int passed);

// ========== 主函数：高层业务逻辑一目了然 ==========
int main(void) {
    int uid = 1007;
    int wrong_key = 9999;
    int right_key = 2027; // 校验公式：(1007 * 2) + 13 = 2027

    int res1 = check_license(uid, wrong_key);
    printf("UID=%d, Key=%d -> %s (code=%d)\n", uid, wrong_key, format_result(res1), res1);

    int res2 = check_license(uid, right_key);
    printf("UID=%d, Key=%d -> %s (code=%d)\n", uid, right_key, format_result(res2), res2);

    return 0;
}

// ========== 函数定义区（具体实现细节） ==========
int calc_checksum(int a, int b) {
    return (a * 2) + b;
}

int check_license(int user_id, int key) {
    if (user_id <= 0) {
        return 0; // 非法用户 ID 直接拒绝（提前返回）
    }
    int expected = calc_checksum(user_id, 13);
    return (key == expected) ? 1 : 0; // 三元运算符返回 1 或 0
}

const char *format_result(int passed) {
    return passed ? "ACCESS GRANTED" : "ACCESS DENIED";
}
```

编译并运行：

```bash
gcc -std=c17 -Wall -Wextra -o 06_capstone_sim 06_capstone_sim.c
./06_capstone_sim
```

运行输出：

```text
UID=1007, Key=9999 -> ACCESS DENIED (code=0)
UID=1007, Key=2027 -> ACCESS GRANTED (code=1)
```

试着用未来的**逆向工程师视角**回看这个程序：当你打开一个陌生的二进制程序时，你在函数列表里看到的正是这样一个调用链：`main()` -> `check_license(param_1, param_2)` -> `calc_checksum(param_1, 13)` -> 根据返回值 `1 / 0` 调用 `format_result()`。把今天的 C 函数语法彻底吃透，你其实已经在脑中搭起了反编译代码的阅读骨架！

---

## 课后动手小练习

### 练习 1：摄氏转华氏温度转换器（函数原型 + 浮点返回值）

请编写一个完整的 C 程序：

1. 在 `main()` 之前声明函数原型 `double celsius_to_fahrenheit(double c);`；
2. 在 `main()` 之后实现该函数，换算公式为 `F = C * 9.0 / 5.0 + 32.0`；
3. 在 `main()` 中分别传入 `0.0`、`37.0` 和 `100.0`，将结果保留 1 位小数打印出来。

**附加思考**：为什么公式里要写 `9.0 / 5.0`，而不能写成 `9 / 5`？

<details><summary>点击查看参考答案与解析</summary>

```c
#include <stdio.h>

// 函数原型声明
double celsius_to_fahrenheit(double c);

int main(void) {
    printf("0.0 C   = %.1lf F\n", celsius_to_fahrenheit(0.0));
    printf("37.0 C  = %.1lf F\n", celsius_to_fahrenheit(37.0));
    printf("100.0 C = %.1lf F\n", celsius_to_fahrenheit(100.0));
    return 0;
}

// 函数实现
double celsius_to_fahrenheit(double c) {
    return c * 9.0 / 5.0 + 32.0;
}
```

预期输出：

```text
0.0 C   = 32.0 F
37.0 C  = 98.6 F
100.0 C = 212.0 F
```

**解析**：在 C 语言中，两个整数相除 `9 / 5` 执行的是**整数除法**，小数部分会被直接截断得到 `1`（而不是 `1.8`）；写成 `9.0 / 5.0` 才会触发浮点除法，保证换算精度正确。

</details>

---

### 练习 2：排查“按值传递”陷阱并用三元运算符改写

阅读下面这段代码，先在不运行的情况下预测它会打印什么，再按要求修复它：

```c
#include <stdio.h>

void double_level(int level) {
    level = level * 2;
}

int main(void) {
    int level = 3;
    double_level(level);
    printf("当前等级: %d\n", level);
    return 0;
}
```

**修复要求**：

1. 为 `double_level` 添加函数原型并放在 `main()` 之前，实现放到 `main()` 之后；
2. 改写 `double_level` 使其返回 `int`：用三元运算符实现“当 `level > 0` 时返回 `level * 2`，否则返回 `0`”；
3. 在 `main()` 中接住返回值更新 `level`，再用三元运算符判定：若新 `level >= 5` 则等级标签为 `"ADMIN"`，否则为 `"USER"`，最后打印结果。

<details><summary>点击查看参考答案与解析</summary>

**原代码运行结果**：会打印 `当前等级: 3`，而不是 `6`。因为 C 语言默认采用**按值传递（Pass by Value）**，`double_level` 修改的只是形参副本，无法改变 `main()` 中的 `level`。

**修复后的完整代码**：

```c
#include <stdio.h>

// 函数原型：通过返回值交回翻倍后的等级
int double_level(int level);

int main(void) {
    int level = 3;
    level = double_level(level); // 接住返回值并更新原变量

    const char *tier = (level >= 5) ? "ADMIN" : "USER";
    printf("当前等级: %d (%s)\n", level, tier);
    return 0;
}

int double_level(int level) {
    return (level > 0) ? (level * 2) : 0;
}
```

预期输出：

```text
当前等级: 6 (ADMIN)
```

</details>

---

### 练习 3：逆向思维预热——读懂无符号名的反编译伪代码

假设未来你在 Ghidra 反编译窗口中看到如下一段失去原始函数名与变量名的 C 伪代码：

```c
int FUN_1(int param_1, int param_2);
int FUN_2(int param_1, int param_2);

int FUN_1(int param_1, int param_2) {
    return (param_1 < param_2) ? param_1 : param_2;
}

int FUN_2(int param_1, int param_2) {
    int local_1 = FUN_1(param_1, param_2);
    if (local_1 <= 0) {
        return -1;
    }
    return (local_1 >= 10) ? (local_1 * 3) : (local_1 + 5);
}
```

请回答：

1. 如果让你给 `FUN_1` 重命名，一个准确反映它功能的名字应该是什么？
2. 手动推演 `FUN_2(12, 30)`、`FUN_2(5, 8)` 和 `FUN_2(-3, 20)` 的返回值分别是多少？

<details><summary>点击查看参考答案与解析</summary>

1. **`FUN_1` 的功能与重命名**：它用三元运算符比较两个整数并返回较小的一个，因此可以重命名为 `find_min` 或 `min_int`。
2. **手动推演结果**：
   - `FUN_2(12, 30)`：先调用 `FUN_1(12, 30)` 得到 `local_1 = 12`；`12 <= 0` 不成立；`12 >= 10` 成立，走 `:` 左侧分支 `12 * 3`，返回 **`36`**。
   - `FUN_2(5, 8)`：`FUN_1(5, 8)` 得到 `local_1 = 5`；`5 <= 0` 不成立；`5 >= 10` 不成立，走 `:` 右侧分支 `5 + 5`，返回 **`10`**。
   - `FUN_2(-3, 20)`：`FUN_1(-3, 20)` 得到 `local_1 = -3`；满足 `local_1 <= 0`，触发提前返回，直接返回 **`-1`**。

**逆向提示**：在真实逆向分析中，当你看懂一个底层辅助函数（如 `FUN_1`）的功能后，第一时间在 Ghidra/IDA 里按 `L` / `N` 键将其重命名为 `find_min`，整个上层调用函数（`FUN_2`）的可读性就会瞬间提升一个台阶。

</details>

<!-- NEXT_STEP_NAV_START -->
---

> ⬅️ 上一课：[条件分支（if / switch）与逻辑运算符](./04-conditionals-and-logical-operators.md) ｜ 📖 [本课目录](./README.md) ｜ ➡️ 下一课：[字符串处理函数与循环控制](./06-strings-and-loops.md)
