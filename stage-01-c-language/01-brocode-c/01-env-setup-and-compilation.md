# 第 1 课：C 语言环境搭建、编译流程与第一个程序（C Tutorial for Beginners）

> 📍 **当前位置**：[首页](../../README.md) › [🧭 通关向导](../../LEARNING-PATH.md) › [阶段 1](../README.md) › [1.1 C 语言指针、堆内存与过关实战](./README.md) › 第 1 / 15 课

> | 项目 | 内容 |
> | :--- | :--- |
> | **所属阶段** | [阶段 1：C 语言基础（指针与内存）](../README.md) |
> | **所属课程** | [1.1 C 语言完整入门与过关实战 — Bro Code C Programming](./README.md)（第 1 / 15 课） |
> | **原视频 / 课程直达** | [Bro Code — C Programming Full Course for free ⚙️ (00:00:00–00:19:39)](https://www.youtube.com/watch?v=87SH2Cn0s9A&t=0s) |
> | **时长 / 章节范围** | `00:00:00–00:19:39` |
> | **前置知识** | 零基础可学，具备基本目录文件操作与命令行常识即可 |
> | **资料溯源与严谨度** | 基于 Bro Code 原视频公开时间戳大纲、C11/C17 标准与 GCC 工具链原理编写；所有代码、编译产物及输出均在 Ubuntu 24.04 x86-64（GCC 13.3.0）实测验证，原视频 Windows 界面操作细节请对照原视频 |

**本课涵盖的 Bro Code C 原视频精确时间戳小节：**
- `00:00:00` C tutorial for beginners ⚙️
- `00:12:36` compile and run a C program with cmd 🏗️ (optional video)
- `00:14:35` comments & escape sequences 💬

---

## 本节学习目标

学完本课后，你将能够：

1. 说清**为什么逆向工程入门必须先学 C 语言**，建立源码与二进制程序之间的映射意识。
2. 在 **Linux（Ubuntu / WSL2）** 或 **Windows（MSYS2 MinGW-w64 + VS Code）** 上搭建可用的 GCC 编译环境。
3. 独立编写并解释第一个 C 程序（`#include <stdio.h>`、`int main(void)`、`printf`、`return 0`），通过终端验证退出码（`$?`）。
4. 用命令行亲手走通 GCC **预处理 → 编译 → 汇编 → 链接**四阶段，理解正向编译与逆向反编译的互逆关系。
5. 掌握注释与常用转义字符（`\n`、`\t`、`\"`、`\'`、`\\`），并看懂它们在 `.rodata` 段中的真实十六进制字节。

---

## 核心英文术语对照表

| 英文术语 | 中文含义 | 本课核心理解 |
| :--- | :--- | :--- |
| **Compiler** | 编译器 | 把人类可读的 C 源码翻译成计算机可执行机器码的核心程序（本系列默认使用 GCC） |
| **GCC (GNU Compiler Collection)** | GNU 编译器套件 | Linux 与跨平台开发中最常用的开源 C/C++ 编译器命令行工具 |
| **Preprocessor** | 预处理器 | 编译的第 1 阶段，负责展开 `#include` 头文件、替换宏并**彻底删除所有注释** |
| **Header File (`.h`)** | 头文件 | 存放库函数声明的文件（如 `stdio.h`），告诉编译器 `printf` 等函数长什么样 |
| **Entry Point (`main`)** | 程序入口函数 | C 语言逻辑开始执行的起点；在逆向分析时，找到 `main` 往往就找到了核心逻辑 |
| **Assembler** | 汇编器 | 把人类可读的汇编语言（`.s`）翻译成二进制机器码目标文件（`.o`）的工具 |
| **Linker** | 链接器 | 将目标文件与系统标准库（如 `libc`）组装成最终可执行程序的最后一步 |
| **ELF (Executable and Linkable Format)** | Linux 可执行文件格式 | Linux 下编译产物（如 `./hello`）的二进制格式，对应 Windows 下的 PE（`.exe`） |
| **Exit Status / Return Code** | 退出状态码 | `main` 函数返回给操作系统的整数，约定 `0` 表示成功、非 `0` 表示异常 |
| **Comment** | 注释 | 给程序员看的说明文字（`//` 或 `/* ... */`），不参与运行，也不会保留在成品二进制中 |
| **Escape Sequence** | 转义字符 | 以反斜杠 `\` 开头的特殊字符组合（如 `\n`、`\t`、`\"`），编译后会变成单个控制字节或符号 |
| **`.rodata` (Read-Only Data)** | 只读数据段 | 二进制文件中专门存放字符串常量（如 `"I like pizza!"`）的只读区域 |

---

## 一、为什么学逆向工程必须先学 C 语言？

学本阶段的目标**不是刷算法题**，而是让你未来能够轻松读懂 **Ghidra / IDA Pro 反编译出来的伪 C 代码**。

C 语言被称为**中级语言（Middle-Level Language）**：它既有 `if`、循环、函数、结构体等高级抽象，又能直接操作内存地址与字节布局。操作系统内核、嵌入式固件、大量游戏底层与 Crackme 样本均由 C/C++ 编写；即便目标程序用其他编译型语言开发，主流反编译器最终呈现给分析者的仍是**类 C 伪代码**。吃透 C 的编译流程、数据类型和指针内存，后续学习汇编与 Ghidra 会事半功倍。

---

## 二、开发环境搭建：Linux 命令行与 VS Code 配置

原视频（`00:00:00`）演示了在 Windows 下配置 VS Code、`C/C++` 扩展、`Code Runner` 以及 MinGW-w64 (GCC) 的过程。考虑到逆向工程高频使用 `gcc`、`file`、`strings`、`objdump`、`gdb` 等原生工具，本教材推荐**优先在 Linux（Ubuntu 虚拟机或 Windows WSL2）中练习**；纯 Windows 环境则使用 MSYS2 + MinGW-w64。

### 2.1 方案 A：Linux / Windows WSL2（推荐）

Ubuntu / Debian 系执行一条命令即可装齐 GCC、链接器与 GNU Binutils：

```bash
# 更新软件源并安装 C/C++ 编译工具套件
sudo apt update && sudo apt install -y build-essential

# 验证 GCC 与 objdump 是否就绪
gcc --version
objdump --version | head -n 1
```

正常输出示例（版本号可能略有不同）：

```text
gcc (Ubuntu 13.3.0-6ubuntu2~24.04) 13.3.0
Copyright (C) 2023 Free Software Foundation, Inc.
GNU objdump (GNU Binutils for Ubuntu) 2.42
```

Windows 10/11 用户可在管理员 PowerShell 中运行 `wsl --install` 安装 Ubuntu 子系统，再配合 VS Code 官方 **WSL** 扩展即可无缝编辑与编译。

### 2.2 方案 B：纯 Windows 环境（对齐原视频）

1. 安装 [Visual Studio Code](https://code.visualstudio.com/) 并在扩展商店安装微软官方 **C/C++** 插件。
2. 前往 [MSYS2 官网](https://www.msys2.org/) 安装 MSYS2，在 **MSYS2 UCRT64** 终端执行 `pacman -S mingw-w64-ucrt-x86_64-gcc`。
3. 将 `C:\msys64\ucrt64\bin` 加入系统环境变量 `PATH`，重启终端后输入 `gcc --version` 验证。

> [!TIP]
> **逆向工程师的编译习惯**：原视频用 `Code Runner` 一键运行代码对新手很友好，但建议从第 1 课起就习惯**在终端手敲 `gcc` 命令**——一键按钮会隐藏优化级别（`-O0`/`-O2`）、调试符号（`-g`）与中间产物，而这些正是分析二进制程序的核心开关。

---

## 三、解剖你的第一个 C 程序（Hello World）

先创建一个专门的练习目录（例如 `~/c-lab/lesson01`），新建文件 `hello.c`，输入以下完整代码（复现并规范化原视频经典示例）：

```c
// 引入标准输入输出头文件，以便使用 printf 函数
#include <stdio.h>

// main 是整个 C 程序的执行入口，void 表示不接收参数，int 表示返回一个整数状态码
int main(void) {
    // 调用 printf 向标准输出（终端屏幕）打印一行文本，\n 表示换行
    printf("I like pizza!\n");
    // 打印第二行文本
    printf("It's really good!\n");

    // 向操作系统返回 0，约定表示“程序正常结束，没有发生错误”
    return 0;
}
```

### 3.1 逐行解剖 5 个必备构件

1. **`#include <stdio.h>`**：预处理指令。`stdio.h`（*Standard Input Output Header*）声明了 `printf`、`scanf` 等标准 I/O 函数，缺少它编译器就无法识别 `printf`。
2. **`int main(void)`**：每个独立 C 程序必须有且仅有一个 `main` 入口函数，`{ ... }` 内按顺序执行。原视频写作 `int main()`，在标准 C11/C17 中显式写为 `int main(void)` 更严谨，明确声明不接收参数。
3. **`printf("...");`**：格式化输出函数（*print formatted*），将双引号中的文本输出到终端。
4. **分号 `;`**：语句结束符，漏写是新手最高频的编译报错。
5. **`return 0;`**：结束 `main` 并把状态码交还操作系统；`0` 代表成功，非 `0`（如 `1`）代表异常退出。

### 3.2 编译、运行并检查退出状态码

在终端执行以下命令编译并运行 `hello.c`：

```bash
# 使用 C17 标准并开启全部常见警告，把 hello.c 编译成名为 hello 的可执行文件
gcc -std=c17 -Wall -Wextra hello.c -o hello

# 运行当前目录下的 hello 可执行程序
./hello

# 查看上一条命令（即 ./hello）返回给操作系统的退出状态码
echo "exit_code=$?"
```

实际运行输出：

```text
I like pizza!
It's really good!
exit_code=0
```

> [!TIP]
> **逆向视角 1：`printf` 为什么在反编译结果里变成了 `puts`？**
> 在 Linux x86-64 上用 GCC 编译 `hello.c` 时，哪怕关闭优化（`-O0`），只要 `printf` **不含 `%` 占位符且以 `\n` 结尾**，GCC 就会自动将其替换为更轻量的 `puts`，并去掉末尾的 `\n`（`puts` 自带换行）。
> 运行 `gcc -S -O0 hello.c -o hello.s && grep -E "call\s+(puts|printf)" hello.s`，即可看到两条调用都变成了 `call puts@PLT`。以后在 Ghidra 中看到 `puts("Access Denied")`，原作者写的大概率就是 `printf("Access Denied\n");`！

---

## 四、命令行编译与 GCC 四阶段编译管线

原视频在 `00:12:36` 专门用一节演示了如何脱离 IDE、直接在命令行使用 `gcc` 编译并运行 C 程序：
- 如果只输入 `gcc hello.c`（不加 `-o` 参数），GCC 在 Linux 下会默认生成名为 **`a.out`** 的可执行文件（Windows 下默认生成 **`a.exe`**）；
- 加上 `-o hello` 则可以明确指定输出文件名。

但作为一个未来的逆向工程学习者，你绝不能把 `gcc hello.c -o hello` 当成一个黑盒子！实际上，这一条命令背后依次触发了 **4 个独立阶段**；而所谓**逆向工程（Reverse Engineering）**，本质上就是沿着这条流水线的反方向，把最终二进制文件一步步还原回人类能读懂的逻辑：

```mermaid
flowchart TD
    A["源码 hello.c (人类可读的 C 文本)"] -->|"1. 预处理 gcc -E"| B["预处理文件 hello.i (展开头文件并删注释)"]
    B -->|"2. 编译 gcc -S"| C["汇编文件 hello.s (x86-64 汇编指令)"]
    C -->|"3. 汇编 gcc -c"| D["目标文件 hello.o (ELF 机器码片段)"]
    D -->|"4. 链接 gcc + libc"| E["可执行文件 hello (完整 ELF 二进制)"]
    E -.->|"逆向工程：反汇编 / 反编译 (objdump / Ghidra)"| F["还原的汇编与伪 C 代码 (不含注释与原局部变量名)"]
```

### 4.1 亲手走一遍 GCC 四阶段编译

让我们把 `gcc hello.c -o hello` 拆成四条独立命令，亲眼看看每一步到底生成了什么文件：

```bash
# 阶段 1：预处理（Preprocessing）——展开 #include <stdio.h>，删除所有注释
gcc -E hello.c -o hello.i

# 阶段 2：编译（Compilation）——把纯净 C 代码翻译成当前 CPU 架构（x86-64）汇编代码
gcc -S hello.i -o hello.s

# 阶段 3：汇编（Assembly）——把汇编指令翻译成二进制机器码，但尚未链接库函数
gcc -c hello.s -o hello.o

# 阶段 4：链接（Linking）——把 hello.o 与 C 标准库 libc 及启动代码组装成可执行文件
gcc hello.o -o hello

# 观察 5 个文件的体积、行数与真实文件类型
ls -lh hello.c hello.i hello.s hello.o hello
wc -l hello.c hello.i hello.s
file hello.c hello.i hello.s hello.o hello
```

本地实测输出如下（以下基于去除注释后的 7 行精简版 `hello.c`；若直接沿用第三节含中文注释的完整版，`hello.c` 为 `13` 行、`508` 字节且 `file` 会显示 `Unicode text, UTF-8 text`，但预处理会自动移除所有注释，因此 `hello.i` 仍为纯 `ASCII text`、约 826 行，后续生成的 `.s`/`.o`/可执行文件完全一致）：

```text
-rwxrwxr-x 1 user user  16K Dec  5 06:30 hello
-rw-rw-r-- 1 user user  119 Dec  5 06:30 hello.c
-rw-rw-r-- 1 user user  21K Dec  5 06:30 hello.i
-rw-rw-r-- 1 user user 1.6K Dec  5 06:30 hello.o
-rw-rw-r-- 1 user user  756 Dec  5 06:30 hello.s
    7 hello.c
  820 hello.i
   50 hello.s
  877 total
hello.c: C source, ASCII text
hello.i: C source, ASCII text
hello.s: assembler source, ASCII text
hello.o: ELF 64-bit LSB relocatable, x86-64, version 1 (SYSV), not stripped
hello:   ELF 64-bit LSB pie executable, x86-64, version 1 (SYSV), dynamically linked, interpreter /lib64/ld-linux-x86-64.so.2, ..., not stripped
```

关键观察：
- **为什么 7 行精简版 `hello.c`（含中文注释版为 13 行）预处理后变成 820 多行（21KB）的 `hello.i`？** `#include <stdio.h>` 会把 `/usr/include/stdio.h` 及其依赖声明完整展开到源码顶部。
- **`hello.o` 与 `hello` 的差异**：`hello.o` 是 **`relocatable`**（可重定位目标文件，库函数地址尚未解析，不可运行）；`hello` 是 **`pie executable`**（已链接启动代码 `_start` 与动态库信息，可直接执行）。
- **`not stripped` 的含义**：文件保留了 `main` 等符号名。逆向拿到未知程序时，起手侦察永远是 `file` 与 `strings`：

```bash
# 提取二进制中连续可打印字符串（静态逆向起手招）
strings hello | grep -E "pizza|good"
```

实测输出：

```text
I like pizza!
It's really good!
```

即使源码已删除，一条 `strings` 命令就能直接从机器码中读出明文字符串！

> [!WARNING]
> **新手命令行编译 4 大高频坑点**：
> 1. **直接输 `hello` 报 `command not found`**：Linux 默认不搜索当前目录，运行必须加 **`./hello`**。
> 2. **改完代码忘重新编译**：修改 `.c` 后必须重跑 `gcc`，否则 `./hello` 跑的还是旧产物。
> 3. **漏掉 `-Wall -Wextra`**：默认模式会放过不少隐患，请始终用 `gcc -std=c17 -Wall -Wextra` 编译。
> 4. **Windows 报 `'gcc' is not recognized`**：未把 MinGW/MSYS2 的 `bin` 目录加入 `PATH`，或加完未重启终端。

---

## 五、注释与转义字符：源码与内存字节的真实差异

原视频的第三段（`00:14:35`）讲解了 C 语言中两个每天都会打交道的基础语法：**注释（Comments）**与**转义字符（Escape Sequences）**。这一节我们将把它讲透，并直接把视角下潜到二进制内存字节层！

### 5.1 注释（Comments）：单行与多行

注释仅用于解释代码，编译器不会将其编入程序。C 语言支持单行注释 `//`（C99 起纳入标准）与跨行块注释 `/* ... */`：

```c
// 这是单行注释：只影响这一行

/*
 * 这是多行注释：
 * 可以跨越多行，常用来解释复杂逻辑或函数用途。
 */

// 反例（绝对不要嵌套块注释！）：
// /* 外层开始 /* 内层 */ 编译器看到第一个 */ 就提前闭合，此处会直接报错！ */
```

> [!WARNING]
> **多行注释绝对不能嵌套！** 如果把一个 `/* ... */` 套进另一个 `/* ... */` 内部，预处理器遇到**第一个 `*/`** 就会提前终止整块注释，导致后半段变成非法代码并触发编译错误。需要临时屏蔽含块注释的代码段时，工程上应改用 `#if 0 ... #endif`。

### 5.2 转义字符（Escape Sequences）

在双引号字符串中表达换行、制表符，或输出字面 `"`、`\` 时，需使用以 `\` 开头的**转义字符**（组合表示单个特殊字符）。高频转义字符速查如下：

| 转义序列 | 英文名称 | 实际作用 | ASCII 十进制 | 十六进制字节（内存视角） |
| :---: | :--- | :--- | :---: | :---: |
| `\n` | Newline (LF) | 换行（光标移到下一行行首） | `10` | `0x0A` |
| `\t` | Horizontal Tab | 水平制表符（跳到下一个制表位对齐） | `9` | `0x09` |
| `\"` | Double Quote | 打印字面双引号 `"`，不结束字符串 | `34` | `0x22` |
| `\'` | Single Quote | 打印字面单引号 `'`（字符常量 `'\''` 必需） | `39` | `0x27` |
| `\\` | Backslash | 打印一个真正的反斜杠 `\`（如 Windows 路径） | `92` | `0x5C` |
| `\r` | Carriage Return (CR) | 回车（光标回到当前行首；Windows 换行为 `\r\n`） | `13` | `0x0D` |
| `\0` | Null Terminator | 空字节，**C 语言字符串的默认结束标志** | `0` | `0x00` |

### 5.3 完整实操：编写并观察 `escape_demo.c`

将下面的代码保存为 `escape_demo.c`（包含原视频中经典的 3x3 制表符矩阵和引号名言示例）：

```c
#include <stdio.h>

/*
 * 演示注释与转义字符的程序
 * 注意：编译时这些注释会被预处理器彻底删除
 */
int main(void) {
    // 1. 使用 \t（水平制表符）和 \n（换行符）打印 3x3 数字网格
    printf("1\t2\t3\n4\t5\t6\n7\t8\t9\n");

    // 2. 使用 \" 打印双引号本身，防止提前结束字符串
    printf("\"I like Pizza\" - Abraham Lincoln probably\n");

    // 3. 使用 \\ 打印字面反斜杠（例如模拟 Windows 路径）
    printf("Path: C:\\Users\\Admin\\Desktop\\hello.c\n");

    // 4. 演示单引号 \' 与普通文本
    printf("It\'s compiled with GCC!\n");

    return 0;
}
```

编译运行并顺手检验注释是否真的消失：

```bash
# 先单独预处理，搜索源码里的中文注释是否还存在
gcc -E escape_demo.c -o escape_demo.i
grep "演示注释" escape_demo.i || echo "Comment completely removed in .i!"

# 正常编译并运行
gcc -std=c17 -Wall -Wextra escape_demo.c -o escape_demo
./escape_demo
```

实测运行结果：

```text
Comment completely removed in .i!
1	2	3
4	5	6
7	8	9
"I like Pizza" - Abraham Lincoln probably
Path: C:\Users\Admin\Desktop\hello.c
It's compiled with GCC!
```

### 5.4 深入内存：转义字符在二进制里到底占几个字节？

切勿误以为 `"1\t2\n"` 在内存里存的是 `'1'`、`'\'`、`'t'` 等 6 个字节！编译时，`\t` 会变成**单字节 `0x09`**，`\n` 会变成**单字节 `0x0A`**，且末尾会自动补上结束符 **`0x00`（`\0`）**：

```text
C 源码写法：  "   1      \t     2      \n   "   (编译器隐式补末尾结束符)
                  |       |      |       |               |
                  v       v      v       v               v
内存地址增长 -> +------+------+------+------+          +------+
十六进制字节： | 0x31 | 0x09 | 0x32 | 0x0A |          | 0x00 |
                +------+------+------+------+          +------+
字节下标：        [0]    [1]    [2]    [3]               [4]
对应 ASCII：     '1'    TAB    '2'     LF                NUL
```

用 `objdump` 查看 `escape_demo` 的只读数据段（`.rodata`）即可亲眼验证：

```bash
objdump -s -j .rodata escape_demo
```

本地实测输出（左栏为段内偏移，中栏为十六进制字节，右栏为可读 ASCII，不可打印字节以 `.` 表示）：

```text
escape_demo:     file format elf64-x86-64

Contents of section .rodata:
 2000 01000200 00000000 31093209 330a3409  ........1.2.3.4.
 2010 3509360a 37093809 39000000 00000000  5.6.7.8.9.......
 2020 2249206c 696b6520 50697a7a 6122202d  "I like Pizza" -
 2030 20416272 6168616d 204c696e 636f6c6e   Abraham Lincoln
 2040 2070726f 6261626c 79000000 00000000   probably.......
 2050 50617468 3a20433a 5c557365 72735c41  Path: C:\Users\A
 2060 646d696e 5c446573 6b746f70 5c68656c  dmin\Desktop\hel
 2070 6c6f2e63 00497427 7320636f 6d70696c  lo.c.It's compil
 2080 65642077 69746820 47434321 00        ed with GCC!.
```

对照十六进制可见三个底层事实：
1. 偏移 `2008`：`31 09 32 09 33 0a ... 39 00` —— `\t` 占单字节 `09`，`\n` 占单字节 `0a`，末尾因 `puts` 优化直接以 `00` 结束。
2. 偏移 `2020`：`22 49 ...` —— `\"` 存为单字节 `0x22`（`"`）。
3. 偏移 `2056`：`43 3a 5c 55 ...` —— 其中偏移 `2058` 处的 `\\` 存为单字节 `0x5c`（`\`）。

> [!TIP]
> **逆向视角 2：无注释的裸二进制与 `0x00` 结尾字符串**
> - **注释彻底消失**：所有 `//` 与 `/* ... */` 在预处理阶段即被剥离，不会进入 `.s` 与最终二进制。在 Ghidra 中按 `;` 写注释，本质就是在重建被编译器抹掉的语义。
> - **识别 C 字符串**：`.rodata` 中一串可打印字节后紧跟 `0x00`，即为标准 C 字符串（Null-terminated String）。后续分析恶意软件配置、C2 地址与校验提示时，你会频繁与 `0x0a`、`0x09`、`0x5c`、`0x00` 打交道。

---

## 课后动手小练习

### 练习 1：自定义退出状态码与手工四步编译

编写 `banner.c`，满足以下要求：
1. 代码中至少包含一条注释；
2. 使用 `printf` 和转义字符输出包含制表符缩进、字面双引号与 Windows 风格路径的“逆向实验室启动横幅”；
3. 让 `main` 返回状态码 `42`（而非 `0`）；
4. 依次手动执行 `gcc -E`、`gcc -S`、`gcc -c` 和链接生成 `./banner`，运行后用 `echo $?` 验证退出码为 `42`，并用 `grep` 验证注释已从 `banner.i` 中消失。

预期终端输出格式如下：

```text
========================================
	"Reverse Lab" Ready!
Workspace:	C:\RE\Stage01\Lab01
========================================
```

<details>
<summary>点击查看参考答案与解析</summary>

参考源码 `banner.c`：

```c
#include <stdio.h>

// 逆向实验室启动横幅（该注释在预处理后将被移除）
int main(void) {
    printf("========================================\n");
    printf("\t\"Reverse Lab\" Ready!\n");
    printf("Workspace:\tC:\\RE\\Stage01\\Lab01\n");
    printf("========================================\n");
    return 42;
}
```

终端四步手工编译与验证命令：

```bash
gcc -std=c17 -Wall -Wextra -E banner.c -o banner.i
gcc -std=c17 -Wall -Wextra -S banner.i -o banner.s
gcc -std=c17 -Wall -Wextra -c banner.s -o banner.o
gcc banner.o -o banner

./banner
echo "Exit status: $?"
grep "逆向实验室" banner.i || echo "未找到注释内容（已被预处理器清除）"
```

关键点解析：
- 打印 `C:\RE\Stage01\Lab01` 时，每个反斜杠都必须转义写成 `\\`，否则编译器会把 `\R`、`\S`、`\L` 当成非法转义序列并给出警告。
- `echo $?` 会输出 `42`，说明 Linux Shell 准确捕获了 `main` 的返回值（注意 Linux 退出码范围通常取低 8 位，即 `0–255`）。

</details>

### 练习 2：数一数内存里到底存了几个字节？（逆向思维题）

假设某个 C 源码中存在如下字符串字面量（暂不考虑 `puts` 优化）：

```c
"RE\\01\t\"OK\"\n"
```

请在不运行程序的前提下先独立心算：
1. 在双引号内部，源码里一共写了多少个**可见字符**？
2. 编译后存入二进制 `.rodata` 段（**计入**末尾隐含的 `\0` 结束符），它一共占用多少个**内存字节**？
3. 特别留意中间的 `\\01`——它代表的是什么字符序列？为什么？

<details>
<summary>点击查看参考答案与解析</summary>

1. **源码中双引号内的可见字符数**：共 **16** 个字符（依次为 `R` `E` `\` `\` `0` `1` `\` `t` `\` `"` `O` `K` `\` `"` `\` `n`）。
2. **内存实际占用字节数**：共 **12** 字节（11 个内容字节 + 1 个末尾空字节 `\0`）。逐字节拆解如下：

| 字节下标 | 源码写法 | 实际含义 | 十六进制 ASCII |
| :---: | :---: | :--- | :---: |
| `0` | `R` | 字母 R | `0x52` |
| `1` | `E` | 字母 E | `0x45` |
| `2` | `\\` | 单个字面反斜杠 `\` | `0x5C` |
| `3` | `0` | 数字字符 `'0'` | `0x30` |
| `4` | `1` | 数字字符 `'1'` | `0x31` |
| `5` | `\t` | 水平制表符 TAB | `0x09` |
| `6` | `\"` | 双引号 `"` | `0x22` |
| `7` | `O` | 字母 O | `0x4F` |
| `8` | `K` | 字母 K | `0x4B` |
| `9` | `\"` | 双引号 `"` | `0x22` |
| `10` | `\n` | 换行符 LF | `0x0A` |
| `11` | （隐式） | 字符串结束符 `\0` | `0x00` |

3. **避坑解析**：转义解析是**从左到右贪心匹配**的。遇到第一个 `\` 时，它和紧随其后的第二个 `\` 结合组成了转义字符 `\\`（即一个普通反斜杠 `0x5C`）；因此后面的 `0` 和 `1` 只是普通数字字符 `'0'`（`0x30`）和 `'1'`（`0x31`），**绝不是**八进制转义字符 `\01`！

</details>

### 练习 3：亲手抓拍编译器“偷偷替换函数”的现场

新建 `printf_vs_puts.c`，写入下面三条风格略有不同的 `printf` 语句：

```c
#include <stdio.h>

int main(void) {
    printf("Line 1 with newline\n");
    printf("Line 2 without newline");
    printf("Line 3: %d\n", 100);
    return 0;
}
```

请运行 `gcc -std=c17 -Wall -Wextra -S -O0 printf_vs_puts.c -o printf_vs_puts.s`，再用 `grep "call" printf_vs_puts.s` 观察结果：哪一条被 GCC 换成了 `puts`，哪两条保留了 `printf`？思考背后的原因。

<details>
<summary>点击查看参考答案与解析</summary>

在 Linux x86-64 GCC 13.3.0 下的实测 `grep "call" printf_vs_puts.s` 输出如下：

```text
	call	puts@PLT
	call	printf@PLT
	call	printf@PLT
```

原因分析：
1. **第 1 条 `printf("Line 1 with newline\n")`** → 替换为 **`puts`**。因为字符串不包含 `%` 格式化占位符且末尾刚好是 `\n`，直接调用 `puts("Line 1 with newline")` 在功能上完全等价，但无需解析格式串，速度更快、代码更短。
2. **第 2 条 `printf("Line 2 without newline")`** → 保留 **`printf`**。因为末尾没有 `\n`，而 `puts` 会强制追加一个换行符，替换会导致输出行为改变，所以编译器不能替换。
3. **第 3 条 `printf("Line 3: %d\n", 100)`** → 保留 **`printf`**。因为包含 `%d` 格式化占位符（下节课会详细讲解），`puts` 无法把整数 `100` 格式化为十进制文本，必须调用真正的 `printf`。

**逆向启发**：编译器在保证程序外部可观察行为不变的前提下，会做大量等价变换（如函数替换、常量折叠等）。从第 1 课就建立“源码与机器码并非一一死板对应”的意识，会让你未来阅读反编译代码时更加从容！

</details>

<!-- NEXT_STEP_NAV_START -->
---

> ⬅️ 上一课：本课起点（[查看通关向导](../../LEARNING-PATH.md)） ｜ 📖 [本课目录](./README.md) ｜ ➡️ 下一课：[变量、数据类型、格式化输出与常量](./02-variables-datatypes-format-specifiers.md)
