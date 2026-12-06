# Lecture 1：从 Scratch 到 C 语言、编译器与整数溢出

> 📍 **当前位置**：[首页](../../README.md) › [🧭 通关向导](../../LEARNING-PATH.md) › [阶段 0](../README.md) › [0.2 计算机底层通识（CS50x 核心 4 讲）](./README.md) › 第 2 / 4 课

> | 项目 | 内容 |
> | :--- | :--- |
> | **所属阶段** | [阶段 0：通用打底——Python、计算机通识与 Linux](../README.md) |
> | **所属课程** | [0.2 计算机底层通识 — Harvard CS50x（核心前 4 讲）](./README.md)（第 2 / 4 课） |
> | **原视频/课程链接** | [CS50x Lecture 1 - C（01:45:08–04:13:23）](https://www.youtube.com/watch?v=8mAITcNt710&t=6308s) |
> | **官方参考资料** | [CS50x Lecture 1 Notes](https://cs50.harvard.edu/x/2021/notes/1/) ｜ [CS50x 官网](https://cs50.harvard.edu/x) |
> | **前置知识** | 完成上一课 [Lecture 0：二进制、ASCII/Unicode、算法思维与 Scratch](./01-lecture-0-binary-and-scratch.md)，具备二进制、条件、循环的基本概念，并准备好 Linux 终端（或在线 CS50 IDE / Codespace） |
> | **资料溯源** | 基于 Harvard CS50x（2021）Lecture 1 官方讲义与课程大纲系统编写，结合本地 `gcc` / `clang` 实操与逆向工程前置视角展开 |

---

## 本节学习目标

学完这一课，你将能够：

1. 将 Scratch 的图形积木思维平滑迁移到纯文本的 **C 语言**，并理解衡量代码质量的三大维度：**正确性（Correctness）**、**设计（Design）**与**风格（Style）**。
2. 说清**源代码（Source Code）**如何经由**编译器（Compiler）**翻译成 CPU 可直接执行的**机器码（Machine Code）**，熟练使用 `clang` / `gcc`、`make` 以及常用 Linux 终端文件命令。
3. 掌握 C 语言核心基础数据类型（`bool`、`char`、`int`、`long`、`float`、`double`、`string`）与 `printf` 格式占位符，并能识别和修复**整数除法截断（Truncation）**问题。
4. 熟练编写 `if / else if / else` 分支、`while` / `for` / `do-while` 循环、**自定义函数（Abstraction）**与**函数原型（Prototype）**，理解**变量作用域（Scope）**并用嵌套循环完成 Mario 图形打印。
5. 从硬件内存有限性的本质出发，理解**浮点数精度误差（Floating-Point Imprecision）**与**整数溢出（Integer Overflow）**的底层成因，并初步认识整数溢出在软件安全与二进制逆向中的重大意义。

---

## 核心英文术语对照表

> [!NOTE]
> C 语言是后续阶段（汇编、反编译、漏洞审计）的通用母语。下面这些英文原词在编译器报错、Ghidra 反编译界面和英文文档中会高频出现，务必结合本课场景牢记。

| 英文术语 | 中文含义 | 本课核心理解 |
| :--- | :--- | :--- |
| **Source Code** | 源代码 | 人类编写并可阅读的纯文本程序（如 `hello.c`），CPU 无法直接运行 |
| **Machine Code** | 机器码 | 由 `0` 和 `1` 构成的底层二进制指令，CPU 可直接读取并执行 |
| **Compiler** | 编译器 | 将源代码翻译成机器码可执行程序的工具（如 `clang`、`gcc`） |
| **CLI / GUI** | 命令行界面 / 图形界面 | CLI 通过输入文本命令操控系统（终端），GUI 通过图标按钮交互（如 Scratch） |
| **Header File** | 头文件 | 扩展名为 `.h` 的文件（如 `stdio.h`、`cs50.h`），向编译器声明可用的函数与类型 |
| **Argument / Return Value** | 实参 / 返回值 | 实参是传给函数的输入数据；返回值是函数计算后交回给调用者的结果 |
| **Side Effect** | 副作用 | 函数除返回值外对外界产生的影响，如在终端屏幕上打印文字 |
| **Format Code** | 格式占位符 | `printf` 字符串中以 `%` 开头的占位标记（如 `%s`、`%i`、`%f`），用于替换变量值 |
| **Truncation** | 截断 | 两个整数相除时直接丢弃小数部分（如 `1 / 2` 得到 `0`），导致数值精度丢失 |
| **Type Casting** | 强制类型转换 | 显式将某变量临时按另一种类型解释或转换，如 `(float) x` |
| **Syntactic Sugar** | 语法糖 | 不新增底层能力、但让代码更简洁易读的简写语法（如 `i++` 等价于 `i = i + 1`） |
| **Abstraction / Prototype** | 抽象 / 函数原型 | 抽象是用函数隐藏实现细节；原型是写在文件顶部的函数签名声明，供编译器提前识别 |
| **Scope** | 作用域 | 变量能够被访问的有效范围，通常由一对花括号 `{ ... }` 界定 |
| **Integer Overflow** | 整数溢出 | 数值超出该类型固定比特位所能表示的上限（或下限），触发高位丢失或数值回绕 |

---

## 一、从 Scratch 到 C 语言：代码质量三原则与第一个程序

在上一讲中，我们已经用 Scratch 积木掌握了函数、条件判断、循环和变量等核心编程思想。从这一讲开始，我们正式跨入**纯文本编程语言——C 语言**的世界。

刚接触 C 语言时，满屏的 `#include`、花括号 `{}` 和分号 `;` 往往会让人感觉像 MIT 校友常说的“*drinking from a fire hose*（对着消防水龙带喝水）”。但请放心：**背后的核心思想与 Scratch 完全一致，变化的只是表达方式从彩色积木变成了英文文本。**

| Scratch 积木概念 | C 语言对应写法 | 核心作用 |
| :--- | :--- | :--- |
| `when green flag clicked` | `int main(void) { ... }` | 程序启动的主入口 |
| `say [hello, world]` | `printf("hello, world\n");` | 在终端打印文本（副作用） |
| `ask [What's your name?] and wait` | `get_string("What's your name? ")` / `scanf(...)` | 获取用户输入并返回结果 |
| `set [counter] to (0)` | `int counter = 0;` | 创建并初始化变量 |
| `change [counter] by (1)` | `counter = counter + 1;` 或 `counter++;` | 变量递增 |
| `if <...> then ... else ...` | `if (...) { ... } else { ... }` | 条件分支 |
| `repeat (3)` / `forever` | `for (int i = 0; i < 3; i++)` / `while (true)` | 循环执行 |

### 1.1 衡量好代码的三大标准

CS50 特别强调，写程序不只是“能跑就行”，而是要从三个维度持续打磨：

1. **正确性（Correctness）**：代码是否按预期完成了任务，有没有逻辑漏洞或边界 Bug？
2. **设计（Design）**：代码结构是否高效、清晰、易读，有没有大量复制粘贴的冗余代码？这虽然带有一点主观性，但优秀的设计通常更易维护且不易出错。
3. **风格（Style）**：缩进是否统一、空格与花括号摆放是否整洁？风格不影响程序正确性，但极大影响人类阅读体验。

### 1.2 开发环境：CS50 IDE、GUI 与 CLI

在原课程中，David Malan 使用云端的 **CS50 IDE**（集成开发环境，Integrated Development Environment，现已演进为基于浏览器和 VS Code 的云端 Codespace）：
- **上方编辑区**：用来创建和编辑纯文本源代码文件（如 `hello.c`）；
- **下方终端区（Terminal）**：提供 **CLI（Command-Line Interface，命令行界面）**，与 Scratch 这种靠鼠标点击图标的 **GUI（Graphical User Interface，图形用户界面）** 相对。提示符 `$` 后面就是你敲命令的地方。

如果你没有使用云端 CS50 IDE，在自己的 Linux（Ubuntu / WSL）终端中用任意文本编辑器（如 VS Code、`vim`、`nano`）配合系统自带的 `gcc` 或 `clang`，同样可以 100% 复现本课所有底层原理。

### 1.3 第一个 C 程序：`hello.c`

新建文件 `hello.c`，写入以下内容：

```c
// 引入标准输入输出头文件，这样编译器才知道 printf 函数长什么样
#include <stdio.h>

// main 是每个独立 C 程序的入口函数；void 表示不接收参数，int 表示返回整数状态码
int main(void)
{
    // 调用 printf 在屏幕上输出格式化文本；\n 是换行转义符，分号 ; 表示语句结束
    printf("hello, world\n");
}
```

细节拆解：
- `printf` 里的 `f` 代表 **formatted（格式化）**，它不仅能输出普通文字，还能按指定格式把变量嵌入字符串。
- 双引号 `"hello, world\n"` 表示这是一个**字符串字面量**；末尾的 `\n` 叫做**转义序列（Escape Sequence）**，告诉终端“打完字后另起一行”，否则下一次命令行提示符 `$` 会紧贴在 `hello, world` 后面非常难看。
- 分号 `;` 相当于自然语言里的句号，漏写分号是初学者最常见的编译错误之一。

---

## 二、编译原理初体验：`clang` / `gcc`、`make` 与头文件

在 Python 中，你直接用解释器运行 `.py` 文件；但在 C 语言中，**计算机硬件只认识由 `0` 和 `1` 组成的机器码（Machine Code）**，它看不懂人类写的 `hello.c`。因此，在运行程序之前，必须经过一道关键工序——**编译（Compiling）**。

```mermaid
flowchart LR
    A["源代码文件 hello.c"] --> B["编译器 clang 或 gcc"]
    B --> C["检查语法与头文件声明"]
    C --> D["链接所需库文件如 libc 与 libcs50"]
    D --> E["生成可执行机器码文件 hello"]
    E --> F["在终端运行 ./hello"]
    F --> G["终端输出 hello, world"]
```

### 2.1 用 `clang` / `gcc` 与 `make` 编译运行

在 Linux 终端里，你可以直接调用编译器（CS50 课程用 `clang`，常见 Linux 发行版也常用 `gcc`，二者在基础命令参数上高度兼容）：

```bash
# 方式 1：最原始的编译命令（不指定输出文件名，默认生成名为 a.out 的可执行文件）
gcc hello.c
./a.out

# 方式 2：使用 -o（output）参数指定输出程序名为 hello
gcc -o hello hello.c
# ./ 表示“在当前目录（.）下寻找名为 hello 的可执行文件并运行”
./hello

# 方式 3：使用构建工具 make（自动根据 hello.c 推导并执行编译命令）
make hello
./hello
```

运行输出：

```text
hello, world
```

> 为什么执行命令要写 `./hello` 而不是直接写 `hello`？
> 因为出于安全考虑，Linux 默认不会在当前工作目录（`.`）里自动搜索命令，必须显式加上 `./` 指明路径，才能执行刚刚编译出来的本地二进制文件。

### 2.2 函数参数、返回值、头文件与 CS50 库（`cs50.h`）

想在 C 语言里像 Scratch 的 `ask` 积木一样向用户提问并把答案存下来，我们需要使用**库（Library）**——别人已经写好、可直接复用的函数集合。

在 CS50 课程里，官方提供了教学库 `<cs50.h>`，里面封装了 `get_string`、`get_int` 等非常友好的输入函数：

```c
// 引入 CS50 教学库头文件（声明了 string 类型与 get_string 函数）
#include <cs50.h>
// 引入 C 标准输入输出库头文件（声明了 printf 函数）
#include <stdio.h>

int main(void)
{
    // 1. 先执行右边的 get_string(...)：屏幕打印提示（副作用），并等待用户输入后交回文本（返回值）
    // 2. 用单个等号 = 执行赋值（Assignment），把返回值存入类型为 string、名为 answer 的变量中
    string answer = get_string("What's your name? ");

    // 3. %s 是字符串格式占位符，printf 会把逗号后面的变量 answer 替换到 %s 的位置
    printf("hello, %s\n", answer);
}
```

**关键编译细节**：在 CS50 环境下，如果你手敲 `clang -o hello hello.c` 去编译上面的代码，会触发**链接错误**——因为 `#include <cs50.h>` 只是告诉编译器 `get_string` 函数的“菜单声明”，你还需要用 `-lcs50`（link cs50）告诉编译器把真正的库机器码链接进来：

```bash
# CS50 环境手动编译并链接 libcs50
clang -o hello hello.c -lcs50

# CS50 环境的 make 已经预先配置好了编译选项，一行即可自动附带 -lcs50 等参数
make hello
./hello
```

#### 本地无 `<cs50.h>` 的标准 C 替代写法

如果你正在自己的本地 Linux / WSL 机器上练习（没有安装 CS50 教学库），完全可以用**纯标准 C** 实现同样的交互。只需用 `<stdio.h>` 自带的 `scanf` 和字符数组即可，任何装有 `gcc` 或 `clang` 的电脑都能直接编译通过：

```c
// 纯标准 C 版本：不依赖 <cs50.h>，可直接用 gcc -o hello_std hello_std.c 编译
#include <stdio.h>

int main(void)
{
    // 开辟一块 64 字节的字符缓冲区存放名字（字符串底层本质将在下一讲深入剖析）
    char answer[64];

    // 打印提示语（不换行，让用户紧接在问号后面输入）
    printf("What's your name? ");

    // %63s 表示最多读取 63 个非空白字符（预留 1 字节给结尾标记），防止输入过长写爆缓冲区
    if (scanf("%63s", answer) == 1)
    {
        // 用 %s 占位符输出刚刚读入的名字
        printf("hello, %s\n", answer);
    }

    // 返回 0 告诉操作系统程序正常退出
    return 0;
}
```

本地编译与实测输出：

```bash
gcc -Wall -Wextra -o hello_std hello_std.c
./hello_std
```

```text
What's your name? David
hello, David
```

> 为了保证**你在任何 Linux 终端里复制代码都能直接编译运行**，下文中的完整示例将默认给出**标准 C 可直接编译版**，并在注释中同步标注 CS50 原课对应的 `get_int` / `get_long` / `get_char` 写法。

### 2.3 Lecture 1 必备终端命令与 CS50 辅助工具

在终端中管理 `.c` 源码与编译产物，需要掌握以下高频 CLI 命令：

| 命令 | 英文全称/含义 | 典型用法示例 |
| :--- | :--- | :--- |
| `ls` | list（列出文件） | `ls` 查看当前目录文件（带 `*` 或绿色的通常是可执行程序） |
| `mkdir` | make directory（建目录） | `mkdir lecture1` 新建文件夹 |
| `cd` | change directory（切目录） | `cd lecture1` 进入子目录；`cd ..` 返回上一级；`cd ~` 或 `cd` 回到家目录 |
| `mv` | move（移动或重命名） | `mv hello.c lecture1/` 移动文件；`mv a.out hello` 重命名文件 |
| `cp` | copy（复制文件） | `cp hello.c hello_backup.c` 复制一份源码 |
| `rm` | remove（删除文件） | `rm hello` 删除编译产物（Linux 命令行删除不进回收站，请谨慎！） |
| `rmdir` | remove directory（删空目录） | `rmdir old_dir` 删除空文件夹 |

此外，在官方 CS50 环境中还内置了三个教学工具：
- `help50`（例如 `help50 make hello`）：把晦涩的编译器报错转译成新手易懂的通俗英文提示；
- `style50`：检查你的代码缩进、空行和格式风格；
- `check50`：自动运行测试用例验证作业程序的正确性。

> [!TIP]
> **逆向视角衔接（一）：编译器是“单向榨汁机”，逆向就是反向推演**
> 当你敲下 `gcc -o hello hello.c` 并生成 `./hello` 时，编译器会剥离掉源码里的注释和大部分局部格式信息，把人类可读的 C 语句翻译成面向 CPU 的二进制机器码（Linux 下称为 ELF 可执行文件），并记录好它需要调用哪些外部库函数（例如标准库 `libc` 中的 `printf`，或 CS50 库中的 `get_string`）。
> 在未来的逆向工程中，你拿到的往往**只有编译后的 `./hello`，而没有 `hello.c`**！理解“编译 + 链接外部库（如 `-lcs50`）”的流程，能帮你瞬间看懂为什么反编译工具里能直接看到 `printf` 这种外部函数名（它们必须保留在导入表里供系统链接），却常常看不到你原本起的局部变量名。

---

## 三、数据类型、格式占位符与运算符陷阱（截断与类型转换）

在 Python 或 Scratch 中，你给变量装文字还是装数字，解释器会自动帮你操心；但在 C 语言中，**每个变量在创建时都必须显式声明它的数据类型（Type）**。

原因很简单：计算机内存里全是一模一样的 `0` 和 `1`。**数据类型就是在告诉编译器两件事**：
1. 需要在内存里给这个变量划出多少个比特位（字节数）；
2. 以后读写这串 `0` 和 `1` 时，应该按“字符”、“整数”还是“带小数点的浮点数”去解释它。

### 3.1 C 语言基础数据类型与格式占位符一览

下表对应现代 64 位 Linux 系统（含 CS50 环境）中最核心的数据类型：

| 数据类型 | 常见大小 | 存储内容 | `printf` 格式占位符 | CS50 输入函数 |
| :--- | :---: | :--- | :---: | :--- |
| `bool` | 1 字节 | 布尔值：`true` 或 `false`（标准 C 需 `#include <stdbool.h>`） | 无专用（常按 `%i` 打印 `1`/`0`） | — |
| `char` | 1 字节（8 位） | 单个 ASCII 字符（如 `'a'`、`'Y'`、`'2'`） | `%c` | `get_char` |
| `int` | 4 字节（32 位） | 有符号整数（约 `-21.47 亿` 到 `+21.47 亿`） | `%i` 或 `%d` | `get_int` |
| `long` | 8 字节（64 位） | 更大范围的有符号长整数（约 ±922 亿亿） | `%li` 或 `%ld` | `get_long` |
| `float` | 4 字节（32 位） | 单精度浮点数（带小数的实数） | `%f` | `get_float` |
| `double` | 8 字节（64 位） | 双精度浮点数（比 `float` 精度更高） | `%f`（`scanf` 需用 `%lf`） | `get_double` |
| `string` | 视内容而定 | 文本字符串（注：`string` 是 `<cs50.h>` 定义的别名，标准 C 本质为 `char *` / `char[]`） | `%s` | `get_string` |

### 3.2 算术运算符与语法糖（Syntactic Sugar）

C 语言支持五种基本算术运算符：`+`（加）、`-`（减）、`*`（乘）、`/`（除）、`%`（取余数 / 模运算）。

在统计次数时，程序员经常需要让计数器加 1。C 语言为此提供了优雅的**语法糖（Syntactic Sugar）**——它们生成的机器指令完全一样，只是写起来更省力：

```c
int counter = 0;

counter = counter + 1;   // 标准写法：取出旧值加 1，再存回 counter
counter += 1;            // 复合赋值语法糖（同理还有 -=、*=、/=）
counter++;               // 自增语法糖：最常用，表示加 1（减 1 则是 counter--）
```

### 3.3 实操一：`addition.c`——`int` 的极限与 `long` 的救场

让我们做个实验：把两个 `2000000000`（20 亿）相加，分别用 32 位 `int` 和 64 位 `long` 保存结果。新建 `addition.c`：

```c
#include <stdio.h>

int main(void)
{
    // 演示 1：使用 32 位有符号整数 int（CS50 原课用 get_int("x: ") 读取）
    int x_int, y_int;
    printf("Enter two integers (try 2000000000 and 2000000000):\n");
    printf("x: ");
    scanf("%i", &x_int);
    printf("y: ");
    scanf("%i", &y_int);

    // 两个 20 亿相加 = 40 亿，超出了 32 位有符号 int 的最大值 2,147,483,647！
    int sum_int = x_int + y_int;
    printf("Result using int  (%%i):  %i\n", sum_int);

    // 演示 2：升级为 64 位长整数 long（CS50 原课用 get_long("x: ") 读取）
    // 注意：先将操作数转为 long 再相加，防止在加法发生时就已经溢出
    long sum_long = (long) x_int + (long) y_int;
    // 打印 long 必须使用 %li（或 %ld）
    printf("Result using long (%%li): %li\n", sum_long);

    return 0;
}
```

编译运行并输入两次 `2000000000`：

```bash
gcc -o addition addition.c
./addition
```

```text
Enter two integers (try 2000000000 and 2000000000):
x: 2000000000
y: 2000000000
Result using int  (%i):  -294967296
Result using long (%li): 4000000000
```

明明两个正数相加，结果居然变成了诡异的 `-294967296`！这就是大名鼎鼎的**整数溢出**，我们将在第六章揭开它底层的二进制真相。

### 3.4 实操二：`truncation.c`——整数除法截断与强制类型转换

再来看另一个 C 语言新手几乎人人都会踩的坑：**截断（Truncation）**。如果你在 C 语言里把整数 `1` 除以整数 `2`，哪怕等号左边是 `float` 变量，你得到的依然是 `0.000000`！

```c
#include <stdio.h>

int main(void)
{
    int x = 1;
    int y = 2;

    // 错误示范：右边 x 和 y 都是 int，C 语言会先按“整数除法”算出 0（直接砍掉小数 .5）
    // 然后再把整数 0 存进 float 变量 wrong 里，变成 0.000000
    float wrong = x / y;
    printf("Wrong (x / y):                 %f\n", wrong);

    // 正确示范：使用强制类型转换（Type Casting）先把 x 和 y 转成 float，再做浮点除法
    float right = (float) x / (float) y;
    printf("Right ((float) x / (float) y): %f\n", right);

    return 0;
}
```

编译与实测输出：

```bash
gcc -Wall -Wextra -o truncation truncation.c
./truncation
```

```text
Wrong (x / y):                 0.000000
Right ((float) x / (float) y): 0.500000
```

记住这个核心原则：**在 C 语言中，运算符的行为首先取决于它两侧操作数的类型，而不是等号左边接收变量的类型。**

> [!WARNING]
> **常见坑点与避坑指南（一）：新手最易触发的四类低级错误**
> 1. **改完 `.c` 源码忘记重新编译**：改完代码直接跑 `./hello`，执行的还是旧版本的机器码！每次修改源码后，必须先重新运行 `gcc` / `clang` 或 `make` 编译，再运行 `./程序名`。
> 2. **格式占位符与变量类型不匹配**：比如把 `long` 用 `%i` 打印，或者把 `int` 用 `%s` 打印（把整数当内存地址去读字符串，程序会瞬间段错误崩溃！）。开启 `-Wall -Wextra` 编译选项能让编译器第一时间抓出这类错误。
> 3. **单引号与双引号混用**：在 C 语言里，单引号 `'y'` 代表单个字符（`char`，本质是 1 字节的 ASCII 数值 `121`），双引号 `"y"` 代表字符串（以空字符结尾的字符序列），两者绝对不能混用！
> 4. **整数截断（Truncation）**：计算百分比、平均值时（如 `score / total`），如果分子分母都是 `int`，务必用 `(float)` 或 `(double)` 做显式类型转换。

---

## 四、分支条件、布尔表达式与三大循环结构

只会从头执行到尾的程序没有“判断力”。通过**条件语句（Conditions）**与**循环（Loops）**，程序才能像人类一样做出决策和重复劳动。

### 4.1 比较运算符、逻辑运算符与 `if / else if / else`

C 语言中的布尔判断依赖两类运算符：
- **比较运算符**：`<`（小于）、`<=`（小于等于）、`>`（大于）、`>=`（大于等于）、`==`（判断是否相等，**注意是两个等号！**）、`!=`（不等于）。
- **逻辑运算符**：`||`（逻辑或 OR，两边任意一个为真即真）、`&&`（逻辑与 AND，两边同时为真才真）、`!`（逻辑非 NOT，真假反转）。

来看两个经典示例：`conditions.c`（比大小）与 `agree.c`（确认用户同意）：

```c
// conditions.c：比较两个整数 x 和 y 的大小关系
#include <stdio.h>

int main(void)
{
    int x, y;
    printf("x: ");
    scanf("%i", &x);
    printf("y: ");
    scanf("%i", &y);

    // 使用 if / else if / else 构成互斥分支：只要命中一个，其余分支直接跳过
    if (x < y)
    {
        printf("x is less than y\n");
    }
    else if (x > y)
    {
        printf("x is greater than y\n");
    }
    else
    {
        // 既不小于也不大于，数学上只剩相等一种可能，无需再冗余判断 else if (x == y)
        printf("x is equal to y\n");
    }

    return 0;
}
```

再看处理字符输入的 `agree.c`（注意单引号 `'y'` 与逻辑或 `||` 的用法）：

```c
// agree.c：询问用户是否同意（CS50 原课用 char c = get_char("Do you agree? ");）
#include <stdio.h>

int main(void)
{
    char c;
    printf("Do you agree? (y/n) ");

    // 注意 "%c" 前面的空格：它让 scanf 自动跳过上一次留下的空白或换行符
    if (scanf(" %c", &c) != 1)
    {
        return 1;
    }

    // 使用逻辑或 || 同时兼容小写 'y' 和大写 'Y'；注意必须用单引号表示 char
    if (c == 'y' || c == 'Y')
    {
        printf("Agreed.\n");
    }
    else if (c == 'n' || c == 'N')
    {
        printf("Not agreed.\n");
    }
    else
    {
        printf("Invalid choice.\n");
    }

    return 0;
}
```

测试运行：

```bash
gcc -Wall -Wextra -o agree agree.c
./agree
```

```text
Do you agree? (y/n) Y
Agreed.
```

> **设计感对比**：为什么 `conditions.c` 中用 `if / else if / else` 比连写三个独立的 `if` 更好？因为连写三个 `if` 时，即便第一个条件已经成立，CPU 仍要傻傻地继续检查后面两个不可能成立的条件；而且最后一个分支用 `else` 省去了无意义的第三次比较，这正是良好 **Design** 的体现。

### 4.2 三大循环结构：`while`、`for` 与 `do-while`

如果我们要让程序打印 3 次 `"meow"`，直接写三行 `printf("meow\n");` 显然很蠢——要是打印 1000 次呢？C 语言提供了三种循环工具：

1. **`while` 循环（先判断，再执行）**：只要括号里的布尔条件为真，就一直执行循环体。若条件写成 `while (true)`（需 `#include <stdbool.h>`），就会形成死循环（终端中按 `Ctrl + C` 可强制中止）。

   ```c
   // 用 while 打印 3 次 meow（程序员习惯从 0 开始计数：0, 1, 2 共 3 次）
   int i = 0;
   while (i < 3)
   {
       printf("meow\n");
       i++;
   }
   ```

2. **`for` 循环（次数明确时的首选）**：把“初始化计数器、判断条件、更新计数器”三要素集中在一行括号里，结构高度紧凑，不易漏写 `i++` 导致死循环。

   ```c
   // 执行顺序：(1) int i = 0 -> (2) 检查 i < 3 -> (3) 执行循环体 -> (4) 执行 i++ -> 回到 (2)
   for (int i = 0; i < 3; i++)
   {
       printf("meow\n");
   }
   ```

3. **`do-while` 循环（先执行一次，再判断条件）**：特别适合**用户输入校验**——无论如何，我们都得先问用户一次，如果用户输的不合法，再逼他重新输入！

   ```c
   int n;
   do
   {
       printf("Positive integer: ");
       scanf("%i", &n);
   }
   while (n < 1); // 注意 do-while 结尾括号后面必须有分号！
   ```

> [!TIP]
> **逆向视角衔接（二）：汇编里没有“天然的 `for` 循环”，三种循环在底层常常互相变身**
> 在 CPU 机器码层面，根本不存在 `for`、`while`、`do-while` 这些高级关键字，底层只有**“比较指令（`cmp`）”**和**“条件跳转指令（`jmp` / `jl` / `jne`）”**。
> 当你未来在 Ghidra 或 IDA Pro 里反编译 C 程序时，你会发现编译器为了性能，经常把源码里的 `for` 或 `while` 循环优化成“底部判断跳转”的 `do-while` 形态！今天彻底搞明白这三种循环的等价关系，以后读反编译器还原出来的伪代码就会如鱼得水。

---

## 五、抽象（Abstraction）、函数原型、作用域与 Mario 嵌套循环实战

### 5.1 抽象与函数原型（Function Prototype）

把一段可复用的逻辑起个直白的名字封装成自定义函数，隐藏内部细节、对外只暴露简单接口，这在计算机科学中叫做**抽象（Abstraction）**。

让我们把“猫叫 `n` 次”抽象成函数 `void meow(int n)`。新建 `meow.c`：

```c
#include <stdio.h>

// 函数原型（Prototype）：提前向编译器“打招呼”，声明后面存在一个名为 meow 的函数
// 第一个 void 表示“没有返回值”；括号里的 int n 表示“接收一个整型参数 n”
void meow(int n);

int main(void)
{
    // 调用抽象好的函数，传入实参 3，意图一目了然
    meow(3);
    return 0;
}

// 真正的函数定义放在 main 下方，让阅读者一打开文件就能先看到核心主流程 main
void meow(int n)
{
    for (int i = 0; i < n; i++)
    {
        printf("meow\n");
    }
}
```

**为什么必须写第 5 行的函数原型？**
因为 C 编译器是从文件**第 1 行自上而下逐行阅读源码**的。如果你把 `meow` 的定义写在 `main` 下方，却不提前在上方放一行 `void meow(int n);` 原型声明，编译器读到 `main` 里的 `meow(3);` 时就会报错：“不认识 `meow` 是什么东西！”。（顺便一提，`#include <stdio.h>` 干的其实就是把 `printf` 等一大堆标准库函数的原型粘贴到文件顶部！）

### 5.2 变量作用域（Scope）经典陷阱

看下面这段试图获取正整数的代码，你能一眼看出为什么它**编译不通过**吗？

```c
// 错误示例（故意演示编译报错，无法直接编译）：变量作用域（Scope）陷阱
int get_positive_int(void)
{
    do
    {
        int n; // 错误！n 定义在 do 的花括号 { ... } 内部
        printf("Positive integer: ");
        scanf("%i", &n);
    }
    while (n < 1); // 编译器报错：undeclared identifier 'n'！出了花括号 n 就销毁了！

    return n;      // 这里同样看不见 n！
}
```

在 C 语言中，**一对花括号 `{ ... }` 就划定了一个作用域（Scope）**。在花括号里面创建的局部变量，一旦走出右花括号 `}` 就会失效。正确做法是把 `int n;` 提出来声明在 `do` 的外面：

```c
int get_positive_int(void)
{
    int n; // 声明在整个函数作用域内，do 块、while 条件和 return 语句都能访问它
    do
    {
        printf("Positive integer: ");
        scanf("%i", &n);
    }
    while (n < 1);
    return n;
}
```

### 5.3 Mario 嵌套循环实战：打印自定义尺寸的砖块方阵

在原课程的 **Mario** 章节中，David Malan 借用经典游戏《超级马里奥兄弟》里的问号砖块和台阶，带我们从一维循环平滑过渡到**二维嵌套循环（Nested Loops）**：
- 一维水平打印：`????`（单层 `for` 循环打印 `?`，循环外补一个 `\n`）
- 二维方阵打印：`n × n` 个 `#` 砖块（**外层 `for` 控制行号 `i`，内层 `for` 控制列号 `j`**，每打完一整行就输出一个 `\n` 换行）。

把抽象函数 `get_positive_int` 和二维嵌套循环结合起来，就是完整的 `mario.c`：

```c
#include <stdio.h>

// 函数原型声明
int get_positive_int(void);

int main(void)
{
    // 1. 抽象：向用户获取一个合法的正整数尺寸 n
    int n = get_positive_int();

    // 2. 外层循环：控制总共打印 n 行（行号 i 从 0 到 n-1）
    for (int i = 0; i < n; i++)
    {
        // 3. 内层循环：在当前这一行里，连续打印 n 个 '#'（列号 j 从 0 到 n-1）
        for (int j = 0; j < n; j++)
        {
            printf("#");
        }
        // 4. 当前行的 n 个 '#' 打印完毕，换行准备打印下一行
        printf("\n");
    }

    return 0;
}

// 封装输入校验逻辑，确保返回的值一定 >= 1
int get_positive_int(void)
{
    int n;
    do
    {
        printf("Size: ");
        scanf("%i", &n);
    }
    while (n < 1);
    return n;
}
```

编译运行测试（输入 `3`）：

```bash
gcc -Wall -Wextra -o mario mario.c
./mario
```

```text
Size: 3
###
###
###
```

---

## 六、内存有限性、浮点数精度误差与整数溢出（逆向核心基石）

这一章是 Lecture 1 含金量最高的部分，直接衔接计算机硬件底层与未来的二进制安全分析。

虽然我们在数学上可以把数字写到无穷大、把小数精确到无穷位，但现实中的计算机依靠物理芯片 **RAM（随机存取存储器）** 存储数据，**每一台电脑的内存容量和每个变量的比特位数都是严格有限的**。有限的比特位必然带来两个无法回避的物理限制：**浮点数精度误差**与**整数溢出**。

### 6.1 浮点数不精确（Floating-Point Imprecision）

既然 `float` 只有 32 个比特位，它最多只能编码 $2^{32}$ 个不同的状态，但实数轴上的小数有无穷多个！因此，计算机根本不可能精确表示所有小数，只能存一个**最接近的二进制近似值**。

就像十进制里 `1 / 3 = 0.333333...` 永远写不完一样，在二进制里，看似人畜无害的十进制 `0.1`（即 `1 / 10`）其实是一个无限循环的二进制小数 `0.0001100110011...₂`！不信？运行下面的 `imprecision.c`，把 `1.0 / 10.0` 打印到小数点后 50 位：

```c
#include <stdio.h>

int main(void)
{
    // 用 32 位单精度 float 计算 1 除以 10
    float x = 1.0f;
    float y = 10.0f;

    // %.50f 强制显示小数点后 50 位，让潜藏的微小误差原形毕露
    printf("1 / 10 (float, 50 decimals) = %.50f\n", x / y);

    return 0;
}
```

编译与真实终端输出：

```bash
gcc -Wall -Wextra -o imprecision imprecision.c
./imprecision
```

```text
1 / 10 (float, 50 decimals) = 0.10000000149011611938476562500000000000000000000000
```

看清了吗？`0.1` 在计算机眼里其实是 `0.100000001490116119...`！哪怕改用 64 位的 `double`，也只是把误差推迟到更靠后的小数位，永远无法彻底消除。这就是为什么**金融系统绝不能直接用 `float` 存美元（小数），而常常改用整数存“美分（cents）”**，且在 C 代码里切忌直接用 `==` 判断两个浮点数是否精确相等。

### 6.2 整数溢出（Integer Overflow）的二进制本质

整数没有小数精度问题，却受限于**最大值与最小值边界**。

想象一个只有 **3 个比特位**的老式机械里程表（无符号 3 位整数，范围 `0` 到 `7`），当它已经走到最大值 `111`（十进制 `7`）时，再强行加 `1` 会发生什么？

```text
  3 位无符号整数溢出（里程表归零）：
        1 1 1   (十进制 7，3 位所能表示的最大值)
      + 0 0 1   (加 1)
      -------
    [1] 0 0 0   (最高位进位 1 被丢弃！剩下的 3 位变成了 000 = 十进制 0)
     ^
     └── 没有第 4 个比特位可以存放，进位溢出丢失！

  32 位有符号整数 int 溢出（正数瞬间翻转为极小负数）：
    最高位是符号位（0 表示正数/零，1 表示负数，采用二进制补码表示）：
    INT_MAX     = 01111111 11111111 11111111 11111111  (+2,147,483,647)
    + 1         = 00000000 00000000 00000000 00000001
    -------------------------------------------------------------------
    回绕结果    = 10000000 00000000 00000000 00000000  (-2,147,483,648 = INT_MIN)
```

这就是前面 `addition.c` 里 `2000000000 + 2000000000 = -294967296` 的全部秘密！因为：
- `2,000,000,000 + 2,000,000,000 = 4,000,000,000`
- 它超过了 32 位有符号整数上限 `2,147,483,647`，二进制最高符号位被进位顶成了 `1`；
- 在 32 位二进制补码体系下，超出部分模 $2^{32}$（`4,294,967,296`）回绕：`4,000,000,000 - 4,294,967,296 = -294,967,296`！

我们写一个标准 C 程序 `overflow.c` 亲眼验证 32 位无符号与有符号整数的极值边界：

```c
#include <stdio.h>
#include <limits.h>  // 提供 INT_MAX、INT_MIN 等标准极值常量
#include <stdint.h>  // 提供精确位宽类型 uint32_t 与常量 UINT32_MAX

int main(void)
{
    // 1. 32 位无符号整数（0 ~ 4,294,967,295）：C 标准明确规定其溢出按 2^32 取模回绕
    uint32_t u = UINT32_MAX;
    printf("Unsigned 32-bit max:     %u\n", u);
    printf("Unsigned 32-bit max + 1: %u (wraparound!)\n", u + 1U);

    // 2. 打印 32 位有符号整数 int 的上下限
    printf("Signed 32-bit INT_MAX:   %i\n", INT_MAX);
    printf("Signed 32-bit INT_MIN:   %i\n", INT_MIN);

    return 0;
}
```

编译运行结果：

```bash
gcc -Wall -Wextra -o overflow overflow.c
./overflow
```

```text
Unsigned 32-bit max:     4294967295
Unsigned 32-bit max + 1: 0 (wraparound!)
Signed 32-bit INT_MAX:   2147483647
Signed 32-bit INT_MIN:   -2147483648
```

### 6.3 现实世界中的“有限位宽”历史警钟

CS50 Lecture 1 举了两个载入计算机史册的真实案例：

1. **Y2K 千年虫危机（Year 2000 Problem）**：20 世纪后期，内存极其昂贵，大量老旧软件只用 **2 位十进制数字**存储年份（用 `98` 代表 1998，用 `99` 代表 1999）。当 2000 年到来时，计数器变成 `00`，许多金融与基础设施系统差点把 2000 年当成 1900 年，全球为此耗费巨资紧急抢修。
2. **2038 年问题（Year 2038 Problem）**：经典 Unix / Linux 系统用 **32 位有符号整数**记录自 `1970-01-01 00:00:00 UTC` 以来经过的秒数（Unix 时间戳）。由于 32 位有符号整数最大值是 `2,147,483,647` 秒（约 68.1 年），这个计数器将在 **2038 年 1 月 19 日 03:14:07 UTC** 彻底用尽——下一秒它将翻转成负数（退回到 1901 年）！这也是现代操作系统必须全面转向 64 位时间戳的根本原因。

> [!WARNING]
> **常见坑点与避坑指南（二）：有符号溢出 vs 无符号溢出**
> 在 C 语言标准规范中：
> - **无符号整数（如 `unsigned int`、`uint32_t`）** 的溢出是**明确定义的行为（Well-Defined）**，保证严格按模 $2^N$ 回绕（例如 `4294967295U + 1U == 0U`）。
> - **有符号整数（如 `int`）** 的溢出在 C 标准中属于**未定义行为（Undefined Behavior, UB）**！在关闭优化（`-O0`）时，CPU 通常确实会按二进制补码回绕（`INT_MAX + 1` 变成 `INT_MIN`）；但一旦开启高阶编译器优化（如 `-O2`），编译器有权假设“合法程序绝不会发生有符号溢出”，甚至可能直接删掉你写的 `if (x + 1 < x)` 防御检查！因此，编写安全代码时绝不能事后检查溢出，而应在加法发生**之前**做减法检查（如 `if (x > INT_MAX - y)`）。

---

> [!TIP]
> **逆向视角衔接（三）：整数溢出是高危安全漏洞（CVE）的头号帮凶**
> 为什么逆向工程师和漏洞挖掘人员对“32 位 `int` / `uint32_t` 溢出”极度敏感？看下面这个在真实 C/C++ 软件（浏览器、图片解析器、操作系统内核）中反复出现过的经典漏洞模式：
>
> ```c
> uint32_t total = len + 16;   // 假设攻击者控制了 32 位长度字段 len
> if (total <= 1024)           // 开发者以为这行能拦住超大输入！
> {
>     char *buf = malloc(total); // 实际只分配了很小的内存
>     memcpy(buf, user_data, len); // 却试图拷入巨大的 len 字节 -> 堆缓冲区溢出！
> }
> ```
>
> 如果攻击者精心构造 `len = 0xFFFFFFF8`（十进制 `4294967288`），那么 `len + 16` 就会发生 32 位整数溢出回绕成 `8`！于是 `total <= 1024` 的安全门禁形同虚设，程序只申请了 `8` 字节内存，下一步却把海量数据疯狂写进相邻的堆内存，直接导致程序崩溃甚至被劫持执行任意代码！学透这一课的位宽与溢出，你已经握住了日后审计二进制漏洞的第一把钥匙。

---

## 课后动手小练习

请尽量不看答案，自己在终端里新建 `.c` 文件、用 `gcc -Wall -Wextra` 编译并跑通以下 3 道题！

### 练习 1：Mario 阶梯金字塔（嵌套循环与输入校验）
编写一个纯标准 C 程序 `pyramid.c`：
1. 使用 `do-while` 循环提示用户输入金字塔高度 `h`，只接受 `1` 到 `8`（含）之间的整数；若超出范围则反复重新询问。
2. 打印一个**右对齐**的 `#` 金字塔（每一行先打印适当数量的空格，再打印 `#`）。例如输入 `4` 时，输出应为：
```text
   #
  ##
 ###
####
```

<details>
<summary>点击查看参考答案与解析</summary>

```c
#include <stdio.h>

int main(void)
{
    int h;

    // 1. 使用 do-while 确保高度 h 严格落在 1 ~ 8 之间
    do
    {
        printf("Height (1-8): ");
        if (scanf("%i", &h) != 1)
        {
            // 若用户输入的不是数字，直接返回非 0 错误码退出
            return 1;
        }
    }
    while (h < 1 || h > 8);

    // 2. 外层循环控制当前行号 i（从第 1 行到第 h 行）
    for (int i = 1; i <= h; i++)
    {
        // 第 i 行左侧需要打印 (h - i) 个空格实现右对齐
        for (int s = 0; s < h - i; s++)
        {
            printf(" ");
        }
        // 第 i 行右侧需要打印 i 个 '#'
        for (int b = 0; b < i; b++)
        {
            printf("#");
        }
        // 每行末尾换行
        printf("\n");
    }

    return 0;
}
```

**要点解析**：这正是 CS50 Problem Set 1 `Mario (less)` 的核心逻辑。找规律时可以列一张“行号 vs 空格数 vs 井号数”对照表：当 `h = 4` 时，第 `i` 行需要 `4 - i` 个空格和 `i` 个 `#`，拆成两个并列的内层 `for` 循环就能清晰表达。

</details>

### 练习 2：Bug 侦探——修复 4 处经典 C 语言陷阱
下面这段程序试图向用户询问一个正整数 `n`，计算 `1 / n` 的小数结果，并在 `n` 等于 `2` 时打印提示语。但它藏着 **4 处典型 Bug**（有的会导致编译失败，有的会导致逻辑错误）。请找出全部 4 处问题并写出修复后的完整代码：

```c
// 错误示例（故意演示编译报错，无法直接编译）
#include <stdio.h>

int main(void)
{
    int n = get_pos();
    float ratio = 1 / n;
    printf("1 / %i = %f\n", n, ratio);

    if (n = 2)
    {
        printf("Exactly half!\n");
    }
    return 0;
}

int get_pos(void)
{
    do
    {
        int x;
        printf("Positive integer: ");
        scanf("%i", &x);
    }
    while (x < 1);
    return x;
}
```

<details>
<summary>点击查看参考答案与解析</summary>

**4 处 Bug 定位**：
1. **缺少函数原型**：`main` 调用了定义在下方的 `get_pos()`，但顶部没有写 `int get_pos(void);`。
2. **变量作用域错误**：`get_pos` 里 `int x;` 定义在 `do { ... }` 内部，导致 `while (x < 1);` 和 `return x;` 都访问不到 `x`。
3. **整数除法截断**：`1 / n` 两侧都是整数，当 `n >= 2` 时会直接截断成 `0`，必须强制类型转换为 `1.0f / (float) n` 或 `(float) 1 / (float) n`。
4. **赋值号误当相等号**：`if (n = 2)` 把 `2` 赋值给了 `n`（赋值表达式结果为非零即真），无论用户输入什么都会触发 `"Exactly half!"`，必须改为 `if (n == 2)`。

**修复后的完整代码**：

```c
#include <stdio.h>

// 修复 1：补充函数原型声明
int get_pos(void);

int main(void)
{
    int n = get_pos();

    // 修复 3：将分子或分母转为 float，避免整数除法截断
    float ratio = (float) 1 / (float) n;
    printf("1 / %i = %f\n", n, ratio);

    // 修复 4：使用双等号 == 进行相等性判断
    if (n == 2)
    {
        printf("Exactly half!\n");
    }
    return 0;
}

int get_pos(void)
{
    // 修复 2：把 x 声明在 do-while 外部的函数作用域中
    int x;
    do
    {
        printf("Positive integer: ");
        scanf("%i", &x);
    }
    while (x < 1);
    return x;
}
```

</details>

### 练习 3：逆向热身——亲手触发一次“绕过长度检查”的 32 位整数溢出
为了切身体验第六章提到的安全漏洞原理，请编写一个标准 C 程序 `bypass.c`：
1. 引入 `<stdint.h>`，定义一个 32 位无符号整数 `uint32_t len`，以及 `uint32_t total = len + 16U;`。
2. 模拟一道安全检查：`if (total <= 1024U)` 则打印 `"[PASS] Security check bypassed!"` 以及 `total` 和 `len` 的值，否则打印 `"[BLOCK] Too large!"`。
3. 请你计算出并填入一个**大于 40 亿的 `len` 值**，使它成功绕过 `total <= 1024U` 检查（例如让 `total` 恰好回绕成 `8`），用 `gcc` 编译运行验证你的构造！

<details>
<summary>点击查看参考答案与解析</summary>

```c
#include <stdio.h>
#include <stdint.h>

int main(void)
{
    // 32 位无符号最大值为 2^32 - 1 = 4294967295 (0xFFFFFFFF)
    // 我们希望 (len + 16) mod 2^32 == 8，只需取 len = 2^32 - 8 = 4294967288 (0xFFFFFFF8)
    uint32_t len = 4294967288U;

    // 发生 32 位无符号整数溢出：4294967288 + 16 = 4294967304 -> 对 4294967296 取模 = 8
    uint32_t total = len + 16U;

    // %u 打印无符号十进制，0x%X 打印大写十六进制
    printf("Requested len   = %u (0x%X)\n", len, len);
    printf("total (len +16) = %u (0x%X)\n", total, total);

    if (total <= 1024U)
    {
        printf("[PASS] Security check bypassed! Allocates only %u bytes for %u bytes of input!\n",
               total, len);
    }
    else
    {
        printf("[BLOCK] Too large!\n");
    }

    return 0;
}
```

编译运行输出：

```bash
gcc -Wall -Wextra -o bypass bypass.c
./bypass
```

```text
Requested len   = 4294967288 (0xFFFFFFF8)
total (len +16) = 8 (0x8)
[PASS] Security check bypassed! Allocates only 8 bytes for 4294967288 bytes of input!
```

**要点解析**：只要选择落入 `[4294967280U, 4294967295U]`（即 `0xFFFFFFF0` 到 `0xFFFFFFFF`）的任意 `len`，加上 `16` 后都会在 32 位无符号算术中回绕成 `0` 到 `15`，从而轻松骗过 `<= 1024` 的门禁！正确的安全写法是先检查回绕条件：`if (len > 1024U - 16U)` 直接拒绝。

</details>

<!-- NEXT_STEP_NAV_START -->
---

> ⬅️ 上一课：[二进制、ASCII/Unicode、算法思维与 Scratch](./01-lecture-0-binary-and-scratch.md) ｜ 📖 [本课目录](./README.md) ｜ ➡️ 下一课：[编译四阶段、调试、数组、字符串与命令行参数](./03-lecture-2-arrays-and-compiling.md)
