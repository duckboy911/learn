# Lecture 2：编译四阶段、调试、数组、字符串与命令行参数

> 📍 **当前位置**：[首页](../../README.md) › [🧭 通关向导](../../LEARNING-PATH.md) › [阶段 0](../README.md) › [0.2 计算机底层通识（CS50x 核心 4 讲）](./README.md) › 第 3 / 4 课

> | 项目 | 内容 |
> | :--- | :--- |
> | **所属阶段** | [阶段 0：通用打底——Python、计算机通识与 Linux](../README.md) |
> | **所属课程** | [0.2 计算机底层通识 — Harvard CS50x（核心前 4 讲）](./README.md)（第 3 / 4 课） |
> | **原视频/课程链接** | [Lecture 2 - Arrays（04:13:23–06:20:43）](https://www.youtube.com/watch?v=8mAITcNt710&t=15203s) |
> | **官方参考资料** | [CS50x 2021 Lecture 2 Notes](https://cs50.harvard.edu/x/2021/notes/2/) |
> | **前置知识** | 已完成 [Lecture 1：从 Scratch 到 C 语言、编译器与整数溢出](./02-lecture-1-c-fundamentals.md)，了解 C 变量、条件分支、循环与基本终端命令 |
> | **资料溯源** | 基于 Harvard CS50x 2021 Lecture 2 官方讲义系统编写，并补充标准 Linux 环境下 `gcc` / `clang` 与 `gdb` 的本地可复现实操 |

---

## 本节学习目标

学完这一课，你将能够：

1. 揭开 `make` 与编译器（`clang` / `gcc`）的底层面纱，完整说出并亲手分步复现**编译四阶段**（预处理、编译、汇编、链接）的输入与产物。
2. 熟练使用 `printf` 日志法、`debug50` 以及标准 Linux 调试器 `gdb`（断点、单步步过/步入、查看变量）定位程序中的逻辑错误。
3. 理解计算机内存（RAM）中各类 C 数据类型的字节占用，掌握**数组（Array）**在内存中的连续排布、零基索引与函数传参规则。
4. 看透 C 语言**字符串（String）**的底层本质——以空字符 `'\0'`（NUL）结尾的字符数组，并熟练运用 `<string.h>` 与 `<ctype.h>` 处理文本。
5. 编写支持**命令行参数（`argc` / `argv`）**与**退出状态码（Exit Status）**的 C 程序，并能综合本课知识实现简易可读性分析与凯撒加解密工具。

---

## 核心英文术语对照表

> [!NOTE]
> 本课首次把“高级 C 代码”真正桥接到“汇编代码、机器码与内存字节”上。请务必牢记下表中的英文原词——它们是后续使用 GDB、Ghidra 和阅读 ELF 二进制资料时的最高频词汇。

| 英文术语 | 中文含义 | 本课核心理解 |
| :--- | :--- | :--- |
| **Preprocessing** | 预处理 | 编译第 1 阶段：处理 `#include` 等 `#` 开头指令，把头文件声明展开到源文件中 |
| **Compiling** | 编译（狭义） | 编译第 2 阶段：把预处理后的 C 代码翻译成更底层的汇编代码（Assembly Code） |
| **Assembly Code** | 汇编代码 | 接近 CPU 原生指令的低级文本代码（如 `pushq`、`movq`、`call`），直接操作寄存器与字节 |
| **Assembling** | 汇编 | 编译第 3 阶段：将汇编代码翻译成二进制机器码（Machine Code），产出 `.o` 目标文件 |
| **Linking** | 链接 | 编译第 4 阶段：把我们程序的目标文件与外部库（如 `libc`、`libcs50`）的机器码合并成可执行文件 |
| **Debugger** | 调试器 | 能让程序逐行暂停、单步执行并查看内存与变量状态的工具（如 `debug50`、`gdb`） |
| **Breakpoint** | 断点 | 在代码中设定的“红点”，程序运行到此处会自动暂停，等待调试者检查现场 |
| **RAM (Memory)** | 随机存取存储器（内存） | 计算机运行时存放数据的芯片，在逻辑上可视为按顺序编号的连续字节（Byte）网格 |
| **Array** | 数组 | 在内存中**连续紧挨**存放的一组相同类型的数据元素，通过从 `0` 开始的下标访问 |
| **NUL Terminator (`\0`)** | 空字符终止符 | 数值为 `0`（十六进制 `0x00`）的特殊字节，用来标记 C 语言字符串的结束位置 |
| **`argc` / `argv`** | 参数计数 / 参数向量 | `main` 函数的两个标准参数：`argc` 记录命令行单词个数，`argv` 是存放各参数的字符串数组 |
| **Exit Status** | 退出状态码 | `main` 函数返回给操作系统的整数：`0` 代表成功，非 `0` 代表执行出错（Bash 中用 `$?` 查看） |
| **Plaintext / Ciphertext** | 明文 / 密文 | 密码学核心概念：明文是可读原始信息，经过加密算法（Cipher）与密钥（Key）变换后得到密文 |

---

## 一、编译的真相：从 `make`、`clang` 到编译四阶段

上一课我们在 CS50 环境中敲下 `make hello`，回车后就能用 `./hello` 运行程序。但 `make` 并不是真正的编译器——它只是一个“自动化管家”，背后帮你带着一长串参数去调用真正的编译器 **`clang`**（在标准 Linux 上最常见的是 **`gcc`**，二者命令行参数高度兼容）。

### 1.1 抛开 `make`，直接调用编译器

如果手头有一个最简单的 `hello.c`，直接运行：

```bash
clang hello.c
```

终端没有任何输出，代表编译没有报错。此时输入 `ls`，会发现目录里多了一个默认命名的可执行文件 **`a.out`**（全称 *assembler output*）。想自己指定输出文件名，需要给编译器传入**命令行选项（Flag）** `-o`（output）：

```bash
# -o hello 告诉编译器把输出的可执行文件命名为 hello，源文件是 hello.c
clang -o hello hello.c
```

当你的代码使用了 CS50 官方教学库（`#include <cs50.h>` 里的 `get_string` 等函数）时，仅仅写 `clang -o hello hello.c` 还会报错，因为编译器虽然看到了头文件里的函数声明，却不知道 `get_string` 真正的机器码在哪儿。这时必须加上 `-l`（link，链接库）参数：

```c
// CS50 环境示例代码：hello_cs50.c
#include <cs50.h>
#include <stdio.h>

int main(void)
{
    // get_string 与 string 类型由 CS50 库提供
    string name = get_string("What's your name? ");
    printf("hello, %s\n", name);
}
```

```bash
# -lcs50 告诉编译器把预编译好的 CS50 库（libcs50）机器码链接进来
clang -o hello hello_cs50.c -lcs50
```

在 CS50 IDE / Codespace 里，官方提前配置好了 `make` 的环境变量，所以输入 `make hello` 就会自动替你补齐 `-o`、`-lcs50` 等所有参数。

> [!NOTE]
> **本地 Linux 环境说明**：如果你是在自己的 Ubuntu / Debian 终端中学习，系统通常默认自带 `gcc` 而未安装 CS50 专用库 `<cs50.h>`。本教材接下来的所有实操代码都将采用**零依赖的标准 C（ISO C）**编写，你可以直接用 `gcc` 或 `clang` 原生编译运行；同时我们会在关键处对照说明 CS50 讲义里的等价写法（例如 CS50 的 `string` 本质上就是标准 C 的 `char *`）。

### 1.2 编译四阶段（The Four Steps of Compiling）

我们口头上常说“编译（Compiling）”，其实把 `.c` 源代码变成 CPU 能直接运行的二进制可执行文件，内部严格包含**四个独立阶段**：

```mermaid
flowchart LR
    A["源代码 hello.c"] --> B["1. 预处理 Preprocessing (-E)"]
    B --> C["展开后代码 hello.i"]
    C --> D["2. 编译 Compiling (-S)"]
    D --> E["汇编代码 hello.s"]
    E --> F["3. 汇编 Assembling (-c)"]
    F --> G["目标文件 hello.o"]
    G --> H["4. 链接 Linking"]
    L["外部库机器码 libc / libcs50"] --> H
    H --> I["可执行二进制文件 hello"]
```

下面我们用一份标准 C 程序 `hello.c`，在 Linux 终端里**亲手把这四个阶段拆开一步步跑一遍**！

先创建 `hello.c`：

```c
// 引入标准输入输出头文件，提供 printf 的函数原型声明
#include <stdio.h>

int main(void)
{
    // 向标准输出打印问候语并换行
    printf("hello, world\n");
    // 返回 0 表示程序正常结束
    return 0;
}
```

#### 第 1 阶段：预处理（Preprocessing）

预处理器专门处理所有以 **`#`** 开头的指令（如 `#include`、`#define`）。遇到 `#include <stdio.h>` 时，它会去系统头文件目录找到 `stdio.h`，把里面成百上千行的函数原型声明直接“复制粘贴”到我们的代码上方，同时删除所有注释。

在 CS50 讲义中，包含 `<cs50.h>` 和 `<stdio.h>` 的代码经预处理后会展开成类似下面这样（省去大量系统定义，核心就是补上了函数原型）：

```c
// 预处理把头文件里的函数原型展开到了源码前面
string get_string(string prompt);
int printf(const char *format, ...);
...
int main(void)
{
    string name = get_string("What's your name? ");
    printf("hello, %s\n", name);
}
```

在本地终端中，给 `gcc`（或 `clang`）加上 **`-E`** 参数即可在预处理完成后停下，输出 `.i` 文件：

```bash
# 只执行预处理，结果保存到 hello.i
gcc -E hello.c -o hello.i

# 统计行数变化，并查看 hello.i 的最后 11 行
wc -l hello.c hello.i
tail -n 11 hello.i
```

典型终端输出：

```text
   10 hello.c
  823 hello.i
  833 total

# 3 "hello.c" 2


# 4 "hello.c"
int main(void)
{

    printf("hello, world\n");

    return 0;
}
```

可以看到，原本只有 10 行的 `hello.c`，仅仅引入了一个 `<stdio.h>`，展开后就暴涨到了 823 行（不同系统 glibc 头文件版本下总行数可能略有差异），而且我们的中文注释已经被全部剥离。

#### 第 2 阶段：编译（Compiling）

狭义的“编译”负责把预处理后的 C 代码翻译成**汇编代码（Assembly Code）**。汇编代码仍然是人类勉强可读的纯文本，但它已经不再有“变量名”这种高级抽象，而是直接指挥 CPU 寄存器（如 `%rbp`、`%rsp`、`%rdi`、`%rax`）和内存字节。

加上 **`-S`** 参数，把 `hello.i` 翻译成汇编文件 `hello.s`：

```bash
# 将预处理后的 C 代码编译为 x86-64 汇编代码
gcc -S hello.i -o hello.s

# 查看生成的汇编文件前 26 行
head -n 26 hello.s
```

典型终端输出（x86-64 Linux，AT&T 语法）：

```asm
	.file	"hello.c"
	.text
	.section	.rodata
.LC0:
	.string	"hello, world"
	.text
	.globl	main
	.type	main, @function
main:
.LFB0:
	.cfi_startproc
	endbr64
	pushq	%rbp
	.cfi_def_cfa_offset 16
	.cfi_offset 6, -16
	movq	%rsp, %rbp
	.cfi_def_cfa_register 6
	leaq	.LC0(%rip), %rax
	movq	%rax, %rdi
	call	puts@PLT
	movl	$0, %eax
	popq	%rbp
	.cfi_def_cfa 7, 8
	ret
	.cfi_endproc
```

仔细看上面这两行非常有趣的细节：
- `.section .rodata` 下的 `.string "hello, world"`：字符串常量被单独放进了**只读数据段（Read-Only Data）**；
- `call puts@PLT`：我们源码里明明写的是 `printf("hello, world\n")`，但编译器非常聪明——发现没有 `%s`/`%i` 占位符且以 `\n` 结尾，就自动替我们优化成了更轻量的 `puts` 函数！

#### 第 3 阶段：汇编（Assembling）

CPU 看不懂 `pushq`、`movq` 这些英文助记符，它只认识 `0` 和 `1` 组成的**机器码（Machine Code）**。汇编阶段会把 `.s` 汇编文件逐条翻译成二进制机器指令，产出**目标文件（Object File，扩展名 `.o`）**。

加上 **`-c`** 参数执行汇编：

```bash
# 把汇编代码翻译成二进制目标文件 hello.o
gcc -c hello.s -o hello.o

# 使用 file 命令查看 hello.o 的文件格式
file hello.o
```

典型终端输出：

```text
hello.o: ELF 64-bit LSB relocatable, x86-64, version 1 (SYSV), not stripped
```

注意此时的 `hello.o` 类型是 **`relocatable`（可重定位目标文件）**，还不能直接执行！因为它里面只包含 `main` 函数的机器码，而 `puts`（或 `printf`、`get_string`）的真正机器码还在系统的标准 C 库（`libc`）或 `libcs50` 里，尚未拼合进来。

#### 第 4 阶段：链接（Linking）

最后一步是**链接**：链接器（Linker）把我们自己的 `hello.o` 与外部标准库（如 `stdio` 所属的 `libc`，或在 CS50 中的 `libcs50`）组合到一起，解析所有未确定的函数地址，最终生成一个完整的可执行二进制文件 `hello`。

```bash
# 将 hello.o 与系统标准库链接成最终可执行文件 hello
gcc hello.o -o hello

# 对比 file 输出，并运行最终程序
file hello
./hello
```

典型终端输出：

```text
hello: ELF 64-bit LSB pie executable, x86-64, version 1 (SYSV), dynamically linked, interpreter /lib64/ld-linux-x86-64.so.2, BuildID[sha1]=..., for GNU/Linux 3.2.0, not stripped
hello, world
```

> [!TIP]
> **逆向视角衔接**：**二进制逆向工程（Reverse Engineering），本质上就是把上面这四个编译阶段“倒着走”！**
> 实战中你手里只有第 4 阶段产出的最终二进制文件（如 ELF 或 PE）。
> - **反汇编器（Disassembler，如 `objdump -d`）** 做的事情，是把第 3/4 阶段的二进制机器码还原回第 2 阶段的**汇编代码**；
> - **反编译器（Decompiler，如 Ghidra / IDA）** 则试图把汇编代码进一步推理回近似第 1 阶段的 **C 伪代码**；
> - 因为注释在预处理阶段就被删光、编译器还会做像把 `printf` 优化成 `puts` 这样的改写，所以反编译不可能 100% 恢复出原始源码——理解编译器的脾气，能让你在看反编译代码时一眼识破编译器优化留下的痕迹。

---

## 二、调试（Debugging）：从 `printf` 到交互式调试器

程序中的错误统称为 **Bug**，寻找并修复错误的过程就是**调试（Debugging）**。在 CS50 生态里，官方提供了三个辅助工具帮你解决外围问题：
- `help50`：把编译器晦涩的英文报错翻译成新手易懂的提示；
- `style50`：检查缩进与代码排版风格；
- `check50`：用自动化测试用例检验程序功能是否正确。

但真正折磨程序员的，往往不是无法通过编译的**语法错误（Syntax Error）**，而是“编译毫无报错、程序也能正常运行，但结果就是不对”的**逻辑错误（Logical Error）**。

### 2.1 `printf` 调试法：揪出差一错误（Off-by-one Error）

来看 CS50x Lecture 2 讲义中的经典案例 `buggy0.c`——作者原本想在屏幕上打印 **10 个** `#` 号：

```c
// buggy0.c（含逻辑 Bug 的原始版本）
#include <stdio.h>

int main(void)
{
    // 原本想打印 10 个 #
    for (int i = 0; i <= 10; i++)
    {
        printf("#\n");
    }
    return 0;
}
```

编译运行后一数，屏幕上竟然打出了 **11 个** `#`！如果不确定循环变量 `i` 到底经历了哪些值，最直接的办法就是在循环体里临时插一句 `printf`，把程序内部的“黑盒状态”打印出来：

```c
// buggy0_print.c：插入临时 printf 观察循环变量 i
#include <stdio.h>

int main(void)
{
    for (int i = 0; i <= 10; i++)
    {
        // 临时调试输出：查看每次循环时 i 的实时取值
        printf("i is now %i\n", i);
        printf("#\n");
    }
    return 0;
}
```

编译运行：

```bash
gcc -o buggy0_print buggy0_print.c
./buggy0_print
```

部分终端输出：

```text
i is now 0
#
i is now 1
#
...
i is now 9
#
i is now 10
#
```

真相瞬间大白：`i` 从 `0` 数到 `10` 一共经过了 11 个整数（`0, 1, 2, ..., 10`）。这就是编程界最著名的 **差一错误（Off-by-one Error）**。把条件改为 `i < 10`，再删掉临时的调试 `printf` 即可修复。

### 2.2 `debug50` 与标准 Linux 调试器 `gdb`

当程序变大、函数层层嵌套时，满屏幕插 `printf` 又慢又乱。此时就该请出专业**调试器（Debugger）**。

在 CS50 IDE 中，课程提供了图形化调试器 **`debug50`**（底层封装的正是标准 Linux 调试器 **`gdb`**）：
1. 先在代码行号左侧点击打一个红色**断点（Breakpoint）**（例如 `buggy0.c` 第 7 行 `for` 循环处）；
2. 在终端运行 `debug50 ./buggy0`（注意修改代码后必须先重新编译）；
3. 程序会在断点处暂停（该行高亮显示），右侧面板的 **`Local Variables`** 区域会实时列出局部变量 `i` 的当前值；
4. 使用调试栏的四个核心控制按钮逐行“慢放”程序：
   - **Continue（继续）**：恢复全速运行，直到撞上下一个断点或程序结束；
   - **Step Over（单步步过）**：执行当前这一行并在下一行暂停（如果这行是函数调用，如 `printf`，会一口气执行完该函数，不钻进去）；
   - **Step Into（单步步入）**：如果当前行调用了你自己写的辅助函数（例如 CS50 讲义 `buggy1.c` 中的 `get_negative_int()`），点它可以钻进函数内部逐行排查；
   - **Step Out（单步跳出）**：快速跑完当前函数剩余代码，回到外层调用处。

如果你在自己的 Linux 终端里学习，可以直接用 **`gdb`** 完成完全相同的操作！只需记住：编译时务必加上 **`-g`** 参数，告诉编译器在二进制文件里保留**调试符号（行号与变量名信息）**：

```bash
# 1. 使用 -g 保留调试符号进行编译
gcc -g -o buggy0 buggy0_print.c

# 2. 启动 gdb 加载目标程序
gdb -q ./buggy0
```

进入 `(gdb)` 交互界面后，输入以下最常用的 6 条核心命令（括号内是常用缩写）：

```text
(gdb) break 9          # 在第 9 行打断点（缩写 b 9）
Breakpoint 1 at 0x117e: file buggy0_print.c, line 9.
(gdb) run              # 开始运行程序（缩写 r），会在第 9 行自动暂停
Breakpoint 1, main () at buggy0_print.c:9
9           printf("i is now %i\n", i);
(gdb) print i          # 打印变量 i 当前的值（缩写 p i）
$1 = 0
(gdb) next             # Step Over 单步步过当前行（缩写 n）
i is now 0
10          printf("#\n");
(gdb) next             # 再步过一行，打印出 #
#
6       for (int i = 0; i <= 10; i++)
(gdb) continue         # 继续运行直到下次命中该断点（缩写 c）
(gdb) quit             # 退出 gdb（缩写 q）
```

> [!TIP]
> **逆向视角衔接**：你刚刚在 1 分钟内学会的 `b` / `r` / `n` / `s`（Step Into）/ `p` / `c`，正是未来在**阶段 3：动态调试（GDB）**中分析黑盒程序的核心基本功！唯一的区别是：逆向面对的成品程序通常没有 `-g` 源码信息，到那时我们会对**内存地址或函数名**下断点（如 `b *0x401185`），用 `ni` / `si` 按**汇编指令**单步执行，并观察 CPU 寄存器里的值。

---

## 三、内存（Memory）与数组（Arrays）：连续排布的字节格子

学会编译与调试后，我们来看程序运行时数据到底“住”在哪里。

### 3.1 RAM 的物理模型与数据类型字节大小

计算机运行程序时，所有变量都存放在内存条（**RAM，Random Access Memory**）的芯片里。你可以把整个 RAM 想象成一张极其庞大的方格纸，**每一个小格子正好是 1 个字节（1 Byte = 8 Bits）**，每个格子都有独一无二的门牌号（内存地址）。

C 语言里不同数据类型在 64 位 Linux 系统上占据的格子数量不同：

| 数据类型 | 常见字节数 | 典型用途 |
| :--- | :---: | :--- |
| `bool` | **1 byte** | 布尔值 `true` / `false`（需 `#include <stdbool.h>`） |
| `char` | **1 byte** | 单个 ASCII 字符（本质是 1 字节整数） |
| `int` | **4 bytes** | 常规 32 位有符号整数（约 ±21 亿） |
| `float` | **4 bytes** | 单精度浮点数（小数） |
| `long` | **8 bytes** | 长整数（64 位 Linux 下为 8 字节） |
| `double` | **8 bytes** | 双精度浮点数（比 `float` 精度更高） |
| `string`（`char *`） | **视文本长度而定** | 字符串内容本身按字符数 + 1 个 `\0` 占内存；指向它的指针变量本身在 64 位系统占 8 字节 |

用下面这个 `sizes.c` 可以亲手通过 C 语言的 `sizeof` 运算符在你的机器上实测确认：

```c
// sizes.c：打印 C 语言基础类型在当前机器上占用的字节数
#include <stdbool.h>
#include <stdio.h>

int main(void)
{
    // sizeof 返回 size_t 类型，标准格式化占位符是 %zu
    printf("bool   : %zu byte(s)\n", sizeof(bool));
    printf("char   : %zu byte(s)\n", sizeof(char));
    printf("int    : %zu byte(s)\n", sizeof(int));
    printf("float  : %zu byte(s)\n", sizeof(float));
    printf("long   : %zu byte(s)\n", sizeof(long));
    printf("double : %zu byte(s)\n", sizeof(double));
    printf("char * : %zu byte(s)\n", sizeof(char *));
    return 0;
}
```

编译运行与输出：

```bash
gcc -o sizes sizes.c && ./sizes
```

```text
bool   : 1 byte(s)
char   : 1 byte(s)
int    : 4 byte(s)
float  : 4 byte(s)
long   : 8 byte(s)
double : 8 byte(s)
char * : 8 byte(s)
```

### 3.2 为什么需要数组（Arrays）？

假设你要计算 3 次测验成绩的平均分。最初级的设计是定义 3 个独立变量：

```c
int score1 = 72;
int score2 = 73;
int score3 = 33;
printf("Average: %f\n", (score1 + score2 + score3) / 3.0);
```

这种写法完全无法扩展——如果有 100 名学生、10000 条日志，难道要手动敲到 `score10000` 吗？

**数组（Array）** 就是为此而生的：它向操作系统一次性申请一块**连续不断**的内存区域，把多个**相同数据类型**的变量背靠背紧挨着存放在一起。

声明一个能存放 3 个整数的数组：

```c
int scores[3];   // 在内存中连续划出 3 × 4 = 12 个字节
scores[0] = 72;  // 注意：C 语言采用零基索引（Zero-based Indexing），第 1 个元素下标是 0
scores[1] = 73;  // 第 2 个元素下标是 1
scores[2] = 33;  // 第 3 个元素下标是 2（也是最后一个合法下标）
```

它们在 RAM 网格中的真实排布长这样（每个 `int` 占 4 格，地址每次精确递增 4）：

```text
逻辑元素:   |      scores[0] = 72      |      scores[1] = 73      |      scores[2] = 33      |
字节偏移:   +0    +1    +2    +3       +4    +5    +6    +7       +8    +9    +10   +11
内存地址: 0x...8c                    0x...90                    0x...94
          [ 4 字节 int ]             [ 4 字节 int ]             [ 4 字节 int ]
```

我们可以写一段 `scores_addr.c` 打印出 3 个元素的真实内存地址（用 `%p` 和取地址符 `&`，下一讲 Lecture 4 会深入拆解指针与十六进制）：

```c
// scores_addr.c：验证数组元素在内存中是否连续排布
#include <stdio.h>

int main(void)
{
    int scores[3] = {72, 73, 33};
    for (int i = 0; i < 3; i++)
    {
        // &scores[i] 取出第 i 个元素在内存中的起始地址
        printf("scores[%i] = %i, address = %p\n", i, scores[i], (void *) &scores[i]);
    }
    return 0;
}
```

运行结果（每次运行前面的十六进制高位地址会变化，但相邻元素的差值**永远精确相差 4 字节**）：

```text
scores[0] = 72, address = 0x7ffe1afcb48c
scores[1] = 73, address = 0x7ffe1afcb490
scores[2] = 33, address = 0x7ffe1afcb494
```

算一下末尾十六进制：`0x8c + 4 = 0x90`，`0x90 + 4 = 0x94`！这就是数组最核心的特性：**连续存储**。正因如此，CPU 只需要知道数组开头的地址和单个元素大小，用一次乘法加法 `起始地址 + i × 4` 就能瞬间算出任意 `scores[i]` 的位置。

### 3.3 完整工程化写法：常量、循环与数组传参

按照 CS50x Lecture 2 的代码演进思路，我们把 `scores.c` 优化为更易维护的版本：
1. 用全局常量 `const int TOTAL = 3;` 取代四处散落的“魔法数字 `3`”（`const` 表示只读，编译期防止意外修改，全大写是常量命名惯例）；
2. 用 `for` 循环读入所有成绩；
3. 把求平均分的逻辑抽成独立函数 `float average(int length, int array[])`——**切记：C 语言的数组本身不记录自己的长度**，把数组传给函数时，必须同时把长度 `length` 作为另一个参数传进去！

```c
// scores.c：使用常量、循环与函数参数处理数组（标准 C 可直接编译）
#include <stdio.h>

// 定义只读全局常量，避免代码中到处硬编码数字 3
const int TOTAL = 3;

// 函数原型声明：接收数组长度与整型数组
float average(int length, int array[]);

int main(void)
{
    // 声明包含 TOTAL 个 int 的数组
    int scores[TOTAL];
    for (int i = 0; i < TOTAL; i++)
    {
        // 在 CS50 环境中这里写作 scores[i] = get_int("Score: ");
        printf("Score %i: ", i + 1);
        scanf("%i", &scores[i]);
    }

    // 调用 average 函数并保留 6 位小数打印
    printf("Average: %.6f\n", average(TOTAL, scores));
    return 0;
}

// 计算数组元素的浮点平均值
float average(int length, int array[])
{
    int sum = 0;
    for (int i = 0; i < length; i++)
    {
        sum += array[i];
    }
    // 关键：将分母强制转换为 float，防止触发整数除法截断小数
    return sum / (float) length;
}
```

编译运行并依次输入 `72`、`73`、`33`：

```bash
gcc -o scores scores.c
./scores
```

典型终端交互输出：

```text
Score 1: 72
Score 2: 73
Score 3: 33
Average: 59.333332
```

细心的同学可能注意到了：`178 / 3` 数学上是 `59.333333...`，为什么输出末尾是 `2`？这正好印证了 Lecture 1 讲过的**浮点数精度误差**——32 位 `float` 只能精确表示大约 6~7 位有效数字，超出部分会产生舍入误差。

> [!WARNING]
> **两大高频避坑指南（整数截断 & 数组越界）**
> 1. **整数除法截断**：如果上面错写成 `return sum / length;`（两个都是 `int`），C 语言会直接砍掉小数部分，算出 `59.000000`！至少要把分子或分母之一转为 `(float)`（或者乘以 `1.0`）。
> 2. **数组越界访问（Out-of-Bounds）**：Python 访问不存在的列表下标会立刻报错 `IndexError`，但 **C 语言为了极致性能，默认完全不做数组边界检查！** 如果声明了 `int scores[3];`（合法下标仅为 `0, 1, 2`），你却去读写 `scores[3]` 甚至 `scores[100]`，程序很可能照常编译通过，运行时却静默读出相邻内存里的“垃圾值”，甚至篡改其他变量或崩溃——这正是二进制安全领域大名鼎鼎的**缓冲区溢出（Buffer Overflow）**漏洞的直接起源。

---

## 四、字符（Characters）与字符串（Strings）：末尾藏着 `\0` 的字符数组

理解了连续内存与数组之后，CS50x Lecture 2 随即揭开了本讲最惊艳的底层真相：**在 C 语言里，根本不存在内置的“字符串”原生类型——字符串本质上就是一个 `char` 数组！**

### 4.1 字符 `char` 本质上是 1 字节 ASCII 整数

在 C 语言中，单引号 `'H'` 表示单个 `char`（占 1 字节），双引号 `"HI!"` 表示字符串。来看下面 3 个独立字符变量：

```c
char c1 = 'H';
char c2 = 'I';
char c3 = '!';
// 用 %c 打印字符本身，用 %i 打印它们在内存中实际存的 ASCII 整数值
printf("%c%c%c\n", c1, c2, c3);            // 输出: HI!
printf("%i %i %i\n", c1, c2, c3);          // 输出: 72 73 33
```

内存中存的根本不是汉字或英文字母图形，而是数字 `72`、`73`、`33`；只是因为我们在 `printf` 里用了 `%c`，程序才按 ASCII 编码表把它们渲染成了 `H`、`I`、`!`。

### 4.2 隐藏的第 4 个字节：空字符终止符 `'\0'`（NUL）

现在思考一个关键问题：前面我们刚说过，**C 语言数组本身不保存长度**。那为什么把 `s = "HI!"` 传给 `printf("%s\n", s)` 时，我们并没有告诉 `printf` 它有 3 个字符，它却精准地打完 `HI!` 就停下来，而不会把后面整条内存里的垃圾字节全打出来？

答案是：C 语言编译器在保存每一个字符串字面量时，都会悄悄在最后一个字符后面**额外追加 1 个全零字节**——写作 `'\0'`（ASCII 编号 `0`，称为 **NUL 终止符 / Null Terminator**）。

所以，表面上只有 3 个字符的 `"HI!"`，在内存里实际上占用了 **4 个连续字节**：

```text
数组下标:    s[0]       s[1]       s[2]       s[3]
存储字符:    'H'        'I'        '!'        '\0'
十进制值:     72         73         33          0
十六进制:    0x48       0x49       0x21       0x00
                                                ▲
                                    遇到 0x00，printf 和 strlen 立刻停止！
```

如果把多个字符串放进一个数组，例如 `words[0] = "HI!"` 和 `words[1] = "BYE!"`，它们还可以用**二维下标**来访问单个字符：`words[0][0]` 是 `'H'`，`words[1][2]` 是 `'E'`，`words[1][4]` 是第二个字符串的 `'\0'`：

```text
words[0] ──▶ [ 'H' | 'I' | '!' | '\0' ]   (占 4 字节)
               [0]   [1]   [2]    [3]

words[1] ──▶ [ 'B' | 'Y' | 'E' | '!' | '\0' ]   (占 5 字节)
               [0]   [1]   [2]   [3]    [4]
```

用下面的 `hi.c` 亲手验证那个“看不见的 `0`”和二维索引：

```c
// hi.c：验证字符串末尾隐藏的 '\0' 字节及字符串数组的二维下标访问
#include <stdio.h>

int main(void)
{
    // 在 CS50 环境中可写作 string s = "HI!";，标准 C 使用 char 数组或 const char *
    char s[] = "HI!";
    printf("String: %s\n", s);

    // 刻意读取到 s[3]，打印每个字节对应的十进制 ASCII 码
    printf("ASCII bytes: %i %i %i %i\n", s[0], s[1], s[2], s[3]);

    // 存放两个字符串的数组（本质是两个 char * 指针组成的数组）
    const char *words[2] = {"HI!", "BYE!"};
    printf("words[0]: %c%c%c\n", words[0][0], words[0][1], words[0][2]);
    printf("words[1]: %c%c%c%c\n", words[1][0], words[1][1], words[1][2], words[1][3]);
    return 0;
}
```

编译运行与输出：

```bash
gcc -o hi hi.c && ./hi
```

```text
String: HI!
ASCII bytes: 72 73 33 0
words[0]: HI!
words[1]: BYE!
```

看，`s[3]` 确确实实打印出了 **`0`**！

### 4.3 `strlen()` 与循环设计优化

既然每个字符串都以 `'\0'` 结尾，想知道字符串有多长就很简单：从下标 `0` 开始一个一个数，直到撞见 `s[n] == '\0'` 为止。标准库 `<string.h>` 已经帮我们写好了这个函数：**`strlen(s)`**（注意返回长度**不包含**末尾的 `'\0'`）。

CS50x Lecture 2 在这里特别强调了一个非常经典的性能习惯。对比下面两种遍历字符串的 `for` 循环写法：

```c
// ❌ 不推荐：每循环一次都要重新调用 strlen(s) 从头扫一遍直到 '\0'
for (int i = 0; i < strlen(s); i++)
{
    printf("%c", s[i]);
}

// ✅ 推荐：在循环初始化阶段只计算一次长度，存入变量 n 反复复用
for (int i = 0, n = strlen(s); i < n; i++)
{
    printf("%c", s[i]);
}
```

如果字符串有 10 万个字符，第一种写法每次都要从头数到尾，总操作次数会从 10 万次退化成上百亿次；而第二种只计算一次，既清晰又高效。

### 4.4 大小写转换：手工 ASCII 算术 vs `<ctype.h>`

观察 ASCII 编码表会发现一个巧妙规律：
- 大写字母 `'A'` ~ `'Z'` 的编号是 **65 ~ 90**；
- 小写字母 `'a'` ~ `'z'` 的编号是 **97 ~ 122**；
- 同一个字母的大小写之间，**恰好永远相差 `32`**（例如 `'a' - 32 = 97 - 32 = 65 = 'A'`）！

因此我们可以手工判断并减去 `32` 来转大写：

```c
if (s[i] >= 'a' && s[i] <= 'z')
{
    printf("%c", s[i] - 32);
}
else
{
    printf("%c", s[i]);
}
```

但更好的工程习惯是避免手写硬编码魔数 `32`，直接引入标准字符分类与转换库 **`<ctype.h>`**，使用 `islower()`、`isupper()`、`isalpha()`、`toupper()`、`tolower()`。其中 `toupper()` 甚至自己已经处理了“非小写字母保持原样”的逻辑，代码瞬间极简：

```c
// uppercase.c：使用 <string.h> 和 <ctype.h> 将字符串转为全大写
#include <ctype.h>
#include <stdio.h>
#include <string.h>

int main(void)
{
    char s[] = "hi, cs50!";
    printf("Before: %s\n", s);
    printf("After:  ");

    // 预先缓存 strlen(s)，避免每次循环重复扫描
    for (int i = 0, n = strlen(s); i < n; i++)
    {
        // 传入 toupper 前转为 unsigned char 是 C 标准推荐的防负值安全写法
        printf("%c", toupper((unsigned char) s[i]));
    }
    printf("\n");
    return 0;
}
```

编译运行与输出：

```bash
gcc -o uppercase uppercase.c && ./uppercase
```

```text
Before: hi, cs50!
After:  HI, CS50!
```

> [!TIP]
> **逆向视角衔接**：C 字符串以 `0x00` 结尾这一约定，直接催生了逆向工程师最爱用的第一把“侦察利器”——Linux 命令 **`strings`**！
> 当你拿到一个刚编译好的二进制文件（比如前面生成的 `hello`），执行：
> ```bash
> strings hello | grep -E "hello, world|GCC"
> ```
> 会直接输出：
> ```text
> hello, world
> GCC: (Ubuntu 13.3.0-6ubuntu2~24.04) 13.3.0
> ```
> `strings` 的原理极其朴素：它把整个二进制文件当作一长串原始字节，专门搜寻长度 ≥ 4 的连续可打印 ASCII 字符，遇到 `0x00` 就截断输出。在以后的 CrackMe 或恶意软件静态分析中，第一时间跑 `strings` 往往就能顺藤摸瓜找到关键提示语、隐藏口令或服务器域名！

---

## 五、命令行参数（Command-line Arguments）与退出状态码（Exit Status）

以前我们写的程序每次都需要用 `get_string` 或 `scanf` 交互式提问，但你在 Linux 终端天天用的 `ls -la`、`clang -o hello hello.c` 却是在敲命令的那一刻，直接把参数跟在程序名后面传进去的。这就是**命令行参数（Command-line Arguments）**。

### 5.1 揭秘 `int main(int argc, char *argv[])`

要让 C 程序接收命令行输入，只需把入口函数签名从 `int main(void)` 改写为：

```c
// 在 CS50 环境中写作：int main(int argc, string argv[])
// 在标准 C 环境中写作：int main(int argc, char *argv[])
int main(int argc, char *argv[])
```

两个参数的含义是全球 C 程序员的铁律约定：
- **`argc`**（*argument count*）：整数，记录用户在命令行一共输入了**多少个单词**（以空格分隔，包含程序名本身）；
- **`argv`**（*argument vector*）：字符串数组，按顺序存放每一个命令行单词：
  - **`argv[0]` 永远是程序本身的名字**（例如 `./exit_demo`）；
  - **`argv[1]` 才是用户传入的第 1 个真正参数**；
  - 既然 `argv` 是字符串数组，同样可以用二维下标 `argv[1][i]` 逐个读取第 1 个参数里的每个字符！

假设我们在终端执行 `./exit_demo David`，内存中的参数结构如下：

```text
命令行输入:   ./exit_demo   David
                  │           │
argc = 2          ▼           ▼
argv ──▶ [ argv[0] ]   [ argv[1] ]   [ argv[2] ]
              │             │             │
              ▼             ▼             ▼
         "./exit_demo\0" "David\0"       NULL
                            └── argv[1][0] == 'D', argv[1][1] == 'a', ...
```

### 5.2 退出状态码（Exit Status）与 `echo $?`

你有没有好奇过：为什么 `main` 函数前面的返回类型总是 **`int`**？平时我们写 `return 0;` 到底把 `0` 交给了谁？

答案是交给了**操作系统（以及启动它的 Shell 终端）**！这个返回值叫**退出状态码（Exit Status）**：
- 返回 **`0`**：告诉操作系统和调用脚本，“我平安无事、圆满完成了任务”；
- 返回**非 `0` 整数**（常见 `1`、`2` 等不同错误编号）：告诉外界，“运行过程中出了问题，请按错误码处理”。

这也是为什么自动化测试工具（如 `check50`）或 Shell 脚本（`cmd1 && cmd2`）不需要看懂你的中文报错文字，只要检查退出状态码是不是 `0`，就能判断程序到底成功还是失败。

来看完整的 `exit.c`（结合 CS50x Lecture 2 的 `argv.c` 与 `exit.c`）：

```c
// exit.c：校验命令行参数数量，并向操作系统返回不同的退出状态码
#include <stdio.h>

int main(int argc, char *argv[])
{
    // 期望恰好有 2 个词：argv[0]（程序名）和 argv[1]（人名）
    if (argc != 2)
    {
        printf("missing command-line argument\n");
        // 返回非 0 状态码，提前结束 main 函数，通知系统发生错误
        return 1;
    }

    // 参数个数正确，安全读取 argv[1]
    printf("hello, %s\n", argv[1]);
    // 返回 0 表示执行成功
    return 0;
}
```

编译并在 Linux 终端测试两种调用情况，用 Bash 内置变量 **`$?`** 查看上一条命令的退出状态码：

```bash
gcc -o exit_demo exit.c

# 情况 1：忘记传参数
./exit_demo
echo "exit status: $?"

# 情况 2：正确传入 1 个参数
./exit_demo David
echo "exit status: $?"
```

典型终端输出：

```text
missing command-line argument
exit status: 1
hello, David
exit status: 0
```

> [!WARNING]
> **避坑指南：永远先检查 `argc`，再访问 `argv[1]`！**
> 新手最常犯的致命错误是不写 `if (argc != 2)` 就直接 `printf("hello, %s\n", argv[1]);`。当用户只敲了 `./exit_demo` 而没给参数时，`argv[1]` 的值是空指针 **`NULL`**（地址 `0x0`）。`printf` 试图去读取 0 号内存地址里的字符，会瞬间触发操作系统强制杀死进程并抛出 **`Segmentation fault (core dumped)`（段错误）**。在访问 `argv[k]` 之前，务必保证 `argc > k`。

---

## 六、从底层到应用（Applications）：可读性分析与古典密码学

CS50x Lecture 2 的最后，把数组、字符串、字符处理和命令行参数串联到了两个真实应用场景中。

### 6.1 文本可读性分析（Readability）

浏览器插件、Word 文档或教育软件常能自动评判一篇英文文章适合“几年级学生阅读”。这背后的程序逻辑并不神秘：只需要写一个 `for` 循环从头到尾扫一遍文本字符串，利用 `<ctype.h>` 统计出 3 个计数：
- **字母数（Letters）**：满足 `isalpha(c)` 的字符总数；
- **单词数（Words）**：由空格分隔的词数（一段非空文本中，通常是空格数 + 1）；
- **句子数（Sentences）**：遇到 `.`、`!`、`?` 结束符的次数。

随后代入语言学经验公式（例如 CS50x PSet 2 使用的 **Coleman-Liau 指数**），就能算出文章对应的美国阅读年级。你会发现，哪怕是看起来很“智能”的文本分析，底层照样是对 `char` 数组做逐字节遍历。

### 6.2 密码学入门（Cryptography）与凯撒密码实战

**密码学（Cryptography）** 是研究如何把信息“藏起来”或“打乱”的科学。最基础的加密流程包含四个要素：

```text
明文 (Plaintext)  +  密钥 (Key)  ──▶  [ 加密算法 Cipher ]  ──▶  密文 (Ciphertext)
   "HI!"                1                  每个字母后移 1 位           "IJ!"
```

历史上最经典的入门加密算法是**凯撒密码（Caesar Cipher）**：把英文里的每个字母在字母表上向后循环移动 `key` 位（比如 `key = 1` 时，`A -> B`，`Z -> A`；`key = 13` 时就是 CTF 比赛和论坛里极其常见的 **ROT13**），非字母字符（空格、逗号、感叹号）原样保留。

数学上，为了实现字母表 `0~25` 的循环回绕，只需要做三步：
1. 把 ASCII 码减掉基准 `'A'`（或 `'a'`），映射到 `0 ~ 25` 的字母表序号；
2. 加上密钥 `key` 后对 `26` 取模（`% 26`），确保超过 `'Z'` 时自动绕回 `'A'`；
3. 再加回基准 `'A'`（或 `'a'`），还原为合法的 ASCII 字符。

下面把本课学到的**全部知识点**融合在一起，写出一个完整可运行的命令行加密程序 `caesar.c`：

```c
// caesar.c：综合运用命令行参数、字符串遍历、ctype 与模运算实现凯撒密码
#include <ctype.h>
#include <stdio.h>
#include <stdlib.h> // 提供 atoi()，将数字字符串转为 int
#include <string.h> // 提供 strlen()

int main(int argc, char *argv[])
{
    // 校验参数数量：需要 程序名 + 密钥 + 明文 共 3 个参数
    if (argc != 3)
    {
        printf("Usage: %s <key> <plaintext>\n", argv[0]);
        return 1;
    }

    // 把命令行第 1 个参数（字符串）转为整数，并用两次取模兼容任意正负密钥
    int key = ((atoi(argv[1]) % 26) + 26) % 26;
    char *plaintext = argv[2];

    printf("ciphertext: ");
    // 缓存字符串长度 n，逐字符加密输出
    for (int i = 0, n = strlen(plaintext); i < n; i++)
    {
        unsigned char c = (unsigned char) plaintext[i];
        if (isupper(c))
        {
            // 大写字母：先映射为 0~25，偏移并模 26 回绕，再还原为大写 ASCII
            printf("%c", (c - 'A' + key) % 26 + 'A');
        }
        else if (islower(c))
        {
            // 小写字母：以 'a' 为基准同理处理
            printf("%c", (c - 'a' + key) % 26 + 'a');
        }
        else
        {
            // 标点、空格、数字等非字母字符保持不变
            printf("%c", c);
        }
    }
    printf("\n");
    return 0;
}
```

编译运行并测试 `key = 1` 与 `key = 13`（ROT13）：

```bash
gcc -Wall -Wextra -o caesar caesar.c
./caesar 1 "HI!"
./caesar 13 "Hello, World!"
```

典型终端输出：

```text
ciphertext: IJ!
ciphertext: Uryyb, Jbeyq!
```

有趣的是，如果你把 `"Uryyb, Jbeyq!"` 再用 `./caesar 13 "Uryyb, Jbeyq!"` 跑一次，它会神奇地变回 `"Hello, World!"`（因为 `13 + 13 = 26`，正好转了一整圈）。

---

## 课后动手小练习

请务必打开终端亲自编译运行，再点开参考答案核对思路。

### 练习 1：手写 `my_strlen()` 并统计字符分类

不使用 `<string.h>` 中的 `strlen()`，自己编写函数 `int my_strlen(const char s[])`，利用字符串末尾的 `'\0'` 算出 `"CS50x Lecture 2: Arrays!"` 的长度；然后遍历每个字符，分别统计其中**英文字母**和**数字**各有多少个。

<details>
<summary>点击查看参考答案与解析</summary>

```c
// ex1_strlen.c：手写 strlen 并统计字母与数字个数
#include <ctype.h>
#include <stdio.h>

int my_strlen(const char s[]);

int main(void)
{
    const char text[] = "CS50x Lecture 2: Arrays!";
    int len = my_strlen(text);
    int letters = 0;
    int digits = 0;

    for (int i = 0; i < len; i++)
    {
        unsigned char c = (unsigned char) text[i];
        if (isalpha(c))
        {
            letters++;
        }
        else if (isdigit(c))
        {
            digits++;
        }
    }

    printf("Text   : %s\n", text);
    printf("Length : %i\n", len);
    printf("Letters: %i, Digits: %i\n", letters, digits);
    return 0;
}

// 自己实现 strlen：不断递增下标，直到遇到 '\0' 终止符
int my_strlen(const char s[])
{
    int n = 0;
    while (s[n] != '\0')
    {
        n++;
    }
    return n;
}
```

编译运行命令与输出：

```bash
gcc -Wall -Wextra -o ex1_strlen ex1_strlen.c && ./ex1_strlen
```

```text
Text   : CS50x Lecture 2: Arrays!
Length : 24
Letters: 16, Digits: 3
```

**要点解析**：`while (s[n] != '\0')` 就是标准库 `strlen()` 最核心的底层实现逻辑——这也是为什么在 C 中计算字符串长度需要从头扫描一遍，而不是像 Python `len()` 那样直接读取保存好的长度字段。

</details>

### 练习 2：凯撒密文暴力破解器（逆向热身）

假设你在分析一个 CrackMe 程序时，提取出一段未知密钥的凯撒密文 `"Uryyb, Jbeyq!"`。请编写命令行程序 `ex2_crack.c`：
1. 校验 `argc == 2`，否则打印用法说明并返回退出码 `1`；
2. 枚举全部 `shift = 1` 到 `25` 种向左还原偏移量并逐行打印，从中一眼找出有意义的英文明文。

<details>
<summary>点击查看参考答案与解析</summary>

```c
// ex2_crack.c：暴力枚举全部 25 种凯撒移位还原明文
#include <ctype.h>
#include <stdio.h>
#include <string.h>

int main(int argc, char *argv[])
{
    if (argc != 2)
    {
        printf("Usage: %s <ciphertext>\n", argv[0]);
        return 1;
    }

    const char *cipher = argv[1];
    int len = (int) strlen(cipher);

    // 枚举所有可能的加密偏移量 shift (1..25)
    for (int shift = 1; shift < 26; shift++)
    {
        printf("shift=%2i: ", shift);
        for (int i = 0; i < len; i++)
        {
            unsigned char c = (unsigned char) cipher[i];
            if (isupper(c))
            {
                // 解密是向左减去 shift；加 26 再 % 26 可防止 C 负数取模陷阱
                printf("%c", (c - 'A' - shift + 26) % 26 + 'A');
            }
            else if (islower(c))
            {
                printf("%c", (c - 'a' - shift + 26) % 26 + 'a');
            }
            else
            {
                printf("%c", c);
            }
        }
        printf("\n");
    }
    return 0;
}
```

编译运行：

```bash
gcc -Wall -Wextra -o ex2_crack ex2_crack.c
./ex2_crack "Uryyb, Jbeyq!"
```

输出片段（在第 13 行直接看到明文）：

```text
shift= 1: Tqxxa, Iadxp!
...
shift=13: Hello, World!
...
shift=25: Vszzc, Kcfzr!
```

**要点解析**：注意 C 语言对负数取模会得到负数（例如 `-1 % 26 == -1` 而不是 `25`），所以解密时一定要先 **`+ 26`** 再 `% 26`。另外，由于凯撒密码的密钥空间只有区区 25 种，实际逆向或 CTF 中根本无需猜测，直接暴力穷举（Brute Force）即可秒破。

</details>

### 练习 3：从源码到二进制侦察（编译四阶段 + `strings` 实战）

编写一个包含硬编码口令校验的小程序 `secret.c`：当用户通过命令行传入正确口令 `"CS50_RE_PASS"` 时打印 `Access Granted!` 并返回 `0`，否则打印 `Access Denied!` 并返回 `2`（提示：比较两个 C 字符串内容是否相等要用 `<string.h>` 中的 `strcmp(a, b) == 0`，**不能直接用 `==`**，下一讲 Lecture 4 会彻底讲清原因）。
要求：
1. 编译出最终可执行文件 `secret`，并分别测试传错、传对口令以及 `echo $?`；
2. 假装自己没有源代码，仅对编译后的 `secret` 执行 `strings secret`，观察能否直接拎出隐藏口令，并用 `gcc -S secret.c` 看看该字符串在汇编文件里处于哪个段（Section）。

<details>
<summary>点击查看参考答案与解析</summary>

```c
// secret.c：最简命令行口令校验程序（逆向分析入门靶子）
#include <stdio.h>
#include <string.h>

int main(int argc, char *argv[])
{
    const char *password = "CS50_RE_PASS";

    if (argc != 2)
    {
        printf("Usage: %s <password>\n", argv[0]);
        return 1;
    }

    // strcmp 返回 0 表示两个以 '\0' 结尾的字符串内容完全一致
    if (strcmp(argv[1], password) == 0)
    {
        printf("Access Granted!\n");
        return 0;
    }

    printf("Access Denied!\n");
    return 2;
}
```

编译、侦察与验证命令：

```bash
# 1. 编译可执行文件与汇编文件
gcc -Wall -Wextra -o secret secret.c
gcc -S secret.c -o secret.s

# 2. 假装黑盒侦察：直接从二进制中提取可打印字符串
strings secret | grep -E "CS50_RE_PASS|Access"

# 3. 观察汇编中硬编码字符串所在区域（位于 .section .rodata 只读数据段）
grep -n -C 2 "CS50_RE_PASS" secret.s

# 4. 测试不同输入与退出状态码
./secret wrong
echo "exit=$?"
./secret CS50_RE_PASS
echo "exit=$?"
```

典型终端输出：

```text
CS50_RE_PASS
Access Granted!
Access Denied!
3-	.section	.rodata
4-.LC0:
5:	.string	"CS50_RE_PASS"
6-.LC1:
7-	.string	"Usage: %s <password>\n"
Access Denied!
exit=2
Access Granted!
exit=0
```

**要点解析**：你刚刚已经亲手完成了人生中第一次标准的**静态二进制侦察**！因为 C 字符串在编译后是以明文 ASCII 字节加 `0x00` 结尾原样写进 ELF 文件的 `.rodata`（只读数据段）里的，任何直接硬编码在代码里的密钥，都会被 `strings` 工具一秒看穿。这也是为什么真正的软件保护或恶意样本往往会对字符串做加密、拼接或混淆，而理解它们的底层内存结构正是我们破解它们的第一步。

</details>

<!-- NEXT_STEP_NAV_START -->
---

> ⬅️ 上一课：[从 Scratch 到 C 语言、编译器与整数溢出](./02-lecture-1-c-fundamentals.md) ｜ 📖 [本课目录](./README.md) ｜ ➡️ 下一课：[十六进制、内存地址、指针、malloc/free 与栈堆布局](./04-lecture-4-memory-and-pointers.md)
