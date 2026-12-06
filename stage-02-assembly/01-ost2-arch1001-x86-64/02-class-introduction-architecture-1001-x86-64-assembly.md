# 第 02 课：课程导论——架构基础、字节序、语法流派与双平台学习指南（Class Introduction - Architecture 1001: x86-64 Assembly）

> 📍 **当前位置**：[首页](../../README.md) › [🧭 通关向导](../../LEARNING-PATH.md) › [阶段 2](../README.md) › [2.1 x86-64 汇编主课（OST2 Arch1001）](./README.md) › 第 2 / 69 课

> | 项目 | 内容 |
> | :--- | :--- |
> | **所属阶段** | [阶段 2：汇编入门（x86-64 主线 & ARM 选修）](../README.md) |
> | **所属课程** | [2.1 x86-64 汇编主课 — OST2 Architecture 1001](./README.md)（第 2 / 69 课） |
> | **原视频 / 课程直达链接** | [Class Introduction（YouTube 原视频）](https://www.youtube.com/watch?v=11KJYHCwcrE&list=PLUFkSN0XLZ-m9B0DhHjkXd8foIMuZO1Gd&index=2) ｜ [OST2 官方课程与实验配置指南](https://ost2.fyi/Arch1001) |
> | **时长 / 章节范围** | `11:27`（OST2 Architecture 1001 第 2 集：全课架构地图、基础约定与实验环境） |
> | **前置知识** | [第 01 课：为什么要学习汇编语言？](./01-why-learn-assembly-architecture-1001-x86-64-assembly.md)、阶段 0（进制换算）与阶段 1（C 语言指针与内存模型） |
> | **资料溯源与严谨度标注** | 基于本集原视频元数据与对应核心逆向技术原理编写，原样本逐帧细节与偏移请对照原视频；本课参考 OpenSecurityTraining2（Xeno Kovah《Architecture 1001》）公开课程体系，文中用于验证小端序、变长指令编码、Intel/AT&T 语法差异以及 System V 与 Windows x64 调用约定对比的等价 C 源码、GCC 编译产物、`objdump` 反汇编与 `gdb` 内存转储均在 Ubuntu 24.04 x86-64（GCC 13.3.0，GNU Binutils 2.42，GDB）本地实测复现。 |

---

## 本节学习目标

完成本课学习与本地实验后，你将能够独立掌握以下 5 项贯穿整门 69 集课程的核心前置素养：

1. **看清 OST2 Architecture 1001 的全课学习路线与“悬念清单”学法**：明确从第 3 课通用寄存器到第 65–69 课 CMU Binary Bomb 终极实战的递进节奏，学会在遇到暂未讲到的编译器样板指令时不慌不乱、先记入悬念清单再逐个解锁。
2. **理解 x86-64 的 CISC 架构特征与 Intel 数据宽度体系**：能准确区分 CISC 与 RISC 的核心差异，牢记 Intel 体系中 `BYTE`（1B）、`WORD`（2B）、`DWORD`（4B）、`QWORD`（8B）的精确位宽，彻底避开把 `WORD` 误认为 64 位的经典陷阱。
3. **彻底吃透小端序（Little-Endian）内存排布规律**：能在内存十六进制转储与机器码立即数中秒级还原真实多字节整数，并清楚区分“多字节整数倒序存储”与“ASCII 字符串正序存储”。
4. **熟练对照 Intel 语法与 AT&T 语法**：能准确互译两种汇编方言的操作数顺序、寄存器/立即数前缀与内存寻址表达式，并将本机 GDB 永久配置为 Intel 语法模式。
5. **搭建跨平台实验环境并提前认识 Windows x64 与 Linux System V 两大调用约定**：明白为什么 OST2 原视频的 Visual Studio 界面出现 `rcx/rdx/r8/r9` 和 `sub rsp, 0x28`，而自己在 Linux GCC 终端里看到的是 `rdi/rsi/rdx/rcx`。

---

## 核心英文术语对照表

| 英文术语 | 中文含义 | 本课核心理解 |
| :--- | :--- | :--- |
| **CISC (Complex Instruction Set Computer)** | 复杂指令集计算机 | x86-64 所属架构流派：指令长度可变（1–15 字节），单条指令可直接访问内存并完成复杂运算 |
| **RISC (Reduced Instruction Set Computer)** | 精简指令集计算机 | ARM / RISC-V 所属架构流派：指令长度通常固定，遵循严格的 Load/Store（内存读写与运算分离）原则 |
| **Endianness** | 字节序 | 多字节整数在内存中按字节排列的高低地址顺序规范，分为大端序和小端序 |
| **Little-Endian** | 小端序 | x86-64 采用的字节序：数据的**最低有效字节（LSB）**存放在**最低内存地址**处 |
| **Big-Endian** | 大端序（网络字节序） | 数据的**最高有效字节（MSB）**存放在**最低内存地址**处，常见于网络协议头与部分嵌入式架构 |
| **WORD / DWORD / QWORD** | 字 / 双字 / 四字 | Intel x86 历史沿用的数据宽度单位：分别为 **16 位（2B）**、**32 位（4B）** 与 **64 位（8B）** |
| **Intel Syntax** | Intel 汇编语法 | 目的在左、源在右（`mov rax, rbx`），内存用 `[...]`，OST2 课程及 IDA/Ghidra/x64dbg 默认使用 |
| **AT&T Syntax** | AT&T 汇编语法 | 源在左、目的在右（`movq %rbx, %rax`），寄存器带 `%`、立即数带 `$`，Linux GCC/GAS 默认使用 |
| **ABI (Application Binary Interface)** | 应用程序二进制接口 | 决定已编译代码模块之间如何交互的底层二进制协议，核心包含调用约定、栈对齐与类型大小 |
| **Calling Convention** | 函数调用约定 | 规定函数参数通过哪些寄存器/栈传递、返回值放哪里、以及由调用者还是被调用者清理栈的规则 |
| **Shadow Space (Home Space)** | 影子空间（预留区） | Windows x64 ABI 强制要求调用者在栈上为前 4 个寄存器参数预留的 **32 字节（`0x20`）** 空间 |
| **Single-Stepping** | 单步调试 | 在调试器（Visual Studio / WinDbg / GDB）中让 CPU 每次只执行一条汇编指令，逐拍观察寄存器与栈变化 |
| **Intel SDM** | Intel 官方开发者手册 | 《Intel 64 and IA-32 Architectures Software Developer's Manual》，查询任意 x86-64 指令精确语义的终极权威文档 |

---

## 一、OST2 Architecture 1001 课程全景地图与“解谜式”学法

正式进入第 3 课的寄存器细节之前，我们先在脑海里建立整门 **69 集**课程的全局路线图。Xeno Kovah 设计这门课的最大特点，就是拒绝枯燥地“先讲完 100 页硬件原理再看代码”，而是采用 **“边看极简 C 代码 → 边单步拆解对应汇编 → 逐步解锁新指令”** 的渐进式训练路线：

```mermaid
flowchart TD
    M1["模块 1：动机与架构基础（第 01-02 课）"] --> M2["模块 2：寄存器、栈与首批核心指令（第 03-10 课）"]
    M2 --> M3["模块 3：局部变量、数组与结构体栈布局（第 11-21 课）"]
    M3 --> M4["模块 4：函数传参、双平台调用约定与特殊运算（第 22-32 课）"]
    M4 --> M5["模块 5：控制流分支、循环、布尔逻辑与位运算（第 33-51 课）"]
    M5 --> M6["模块 6：REP 块操作指令与精读 Intel SDM 手册（第 52-60 课）"]
    M6 --> M7["模块 7：手写汇编与 CMU Binary Bomb 终极拆弹实战（第 61-69 课）"]
```

### 课程独创的“悬念清单（Mystery Listery）”学习法

如果你翻看本课程的[目录 README](./README.md)，会发现第 13–16 课、第 26 课和第 30 课的标题里都出现了可爱的词汇 **`Mystery Listery Solved`**（悬念清单揭晓）。这是本课程非常值得你效仿的核心心法：

- 当你第一次在 Visual Studio 或 GDB 里打开一个只有 3 行代码的 C 程序（比如 `int main() { return 0xbeef; }`）的反汇编时，你一定会看到除了核心逻辑之外的“陌生噪音”——例如 `sub rsp, 0x28`、`endbr64`、`mov rax, QWORD PTR fs:0x28`（栈金丝雀）或 `rep stos` 初始化内存。
- **初学大忌**：一看到不认识的指令就停下来狂搜一整天，结果被庞大的前置概念劝退。
- **OST2 正确姿势**：把它写进你的 **Mystery List（悬念清单）**，暂时标注为“编译器样板代码，稍后揭晓”，先把当前这一课的 2–3 条核心指令吃透；等学到第 13 课（局部变量）、第 26 课（调用约定）和第 30 课（Shadow Space 与对齐）时，再回头把悬念一条条划掉！

> [!TIP]
> **逆向视角衔接**：真实软件分析中，一个商业可执行文件动辄包含数万个函数。专业逆向工程师从不试图“从第 1 行读到最后 1 行”，而是先忽略编译器运行时（CRT）初始化与未知样板代码，直奔目标函数核心逻辑；遇到确实影响判断的生僻指令（比如一条没见过的位操作指令），才翻开 **Intel SDM**（第 60 课专项教学）精准查表确认其对寄存器和标志位 `RFLAGS` 的副作用。

---

## 二、x86-64 架构基石：CISC 哲学、数据宽度与寄存器位宽切分

在看任何一条 x86-64 汇编之前，必须先搞清它身处的硬件世界规则。

### 2.1 CISC（x86-64）vs RISC（ARM / RISC-V）核心对比

我们阶段 2 的主线是 **x86-64**（台式机、笔记本、主流服务器霸主），选修课 2.2 则是 **ARM**（Android 手机、Apple Silicon、物联网设备霸主）。它们分别代表计算机体系结构的两大经典哲学：

| 对比维度 | CISC 架构（代表：x86 / x86-64） | RISC 架构（代表：ARM / AArch64 / RISC-V） |
| :--- | :--- | :--- |
| **指令长度** | **变长编码（1 到 15 字节）**：如 `ret` 仅 1 字节，`movabs` 可达 10 字节 | **定长编码**：如 ARM32 / AArch64 固定 4 字节（Thumb-2 为 2/4 字节） |
| **内存访问原则** | 允许算术指令**直接操作内存**（如 `add DWORD PTR [rbp-0x4], 1`） | 严格 **Load/Store 架构**：必须先用 `LDR` 载入寄存器，运算后再 `STR` 写回 |
| **通用寄存器数量** | 相对较少（x86-64 有 16 个通用寄存器） | 数量充裕（ARM32 有 16 个，AArch64 有 31 个通用寄存器） |
| **单条指令复杂度** | 可以非常复杂（例如 `rep movsb` 一条指令就能执行整个内存拷贝循环） | 指令精简正交，译码硬件简单、功耗极低 |
| **逆向直观感受** | 变长编码导致指令边界不对齐（甚至能构造“从指令中间起跳”的反反汇编花指令！） | 指令按 4 字节对齐，规律性强，但同样逻辑往往需要更多条简单指令拼出 |

### 2.2 Intel 数据宽度术语与寄存器位宽嵌套图

x86-64 的历史可以追溯到 1978 年的 **16 位 Intel 8086** 处理器，后来一路向下兼容演进到 32 位 **IA-32（x86）**，再到 AMD 主导扩展的 64 位 **AMD64 / Intel 64（统称 x86-64）**。正因为这份长达近半个世纪的“向下兼容包袱”，x86-64 保留了一套令新手极易踩坑的数据宽度命名：

| Intel 汇编术语 | 位宽（Bits） | 字节数（Bytes） | 对应 C 语言类型（LP64 Linux / LLP64 Win64） | Intel 内存修饰符 |
| :--- | :---: | :---: | :--- | :--- |
| **Byte（字节）** | 8 位 | 1 B | `char`, `int8_t`, `uint8_t` | `BYTE PTR` |
| **Word（字）** | **16 位** | **2 B** | `short`, `int16_t`, `uint16_t` | `WORD PTR` |
| **Doubleword（双字）** | **32 位** | **4 B** | `int`, `int32_t`, `uint32_t` | `DWORD PTR` |
| **Quadword（四字）** | **64 位** | **8 B** | `int64_t`, `uint64_t`, `void *`（64 位指针） | `QWORD PTR` |

这套数据宽度直接映射到 64 位通用寄存器的内部切分结构上（以最具代表性的 `RAX` 为例，第 3 课将展开全部 16 个通用寄存器）：

```text
位编号:  63                             31             15      7       0
        +-------------------------------+--------------+-------+-------+
RAX:    |         高 32 位 (63..32)      |   高 16 位   |  AH   |  AL   |  <- 64 位 (QWORD)
        +-------------------------------+--------------+-------+-------+
                                        |<-------- EAX (32-bit) ------>|  <- 32 位 (DWORD)
                                                       |<-- AX (16) -->|  <- 16 位 (WORD)
                                                       |<8位->|<- 8位->|
                                                          AH      AL      <- 8 位  (BYTE)
```

> [!WARNING]
> **常见坑点与避坑指南（`WORD` 历史命名陷阱 + 32 位写寄存器隐式清零规则）**：
> 1. **永远记住：在 x86/x86-64 汇编和 Windows API 中，`WORD` = 16 位（2 字节），不是 64 位！** 很多学过计算机组成原理教材（书里常把“机器字长”叫 Word）的同学，一看到 `WORD PTR [rax]` 就当成 8 字节读取，结果算错结构体偏移和数组步长。
> 2. **提前预警一条 x86-64 黄金硬件规则**：向 32 位子寄存器（如 `EAX`）写入值时，CPU 会自动把 `RAX` 的**高 32 位全部清零**；但向 16 位（`AX`）或 8 位（`AL`/`AH`）写入值时，**高位保持原样不变**！这也是为什么编译器清零整个 64 位 `RAX` 时几乎总是写 `xor eax, eax`（机器码仅 2 字节 `31 c0`）而不是 `xor rax, rax`（需要 3 字节 `48 31 c0`）。

---

## 三、内存中的字节序（Endianness）：为什么 `0x12345678` 会“倒着存”？

在逆向工程与调试器内存视图里，**小端序（Little-Endian）** 是所有初学者遇到的第一只“拦路虎”。

假设我们在 C 语言中定义了一个 32 位整数 `uint32_t num32 = 0x12345678;` 和一个 4 字符字符串 `char text[] = "ABCD";`（ASCII 码分别是 `0x41`、`0x42`、`0x43`、`0x44`）。
- 对于整数 `0x12345678`：最左边的 `0x12` 权值最大，称为**最高有效字节（MSB, Most Significant Byte）**；最右边的 `0x78` 权值最小，称为**最低有效字节（LSB, Least Significant Byte）**。
- **x86-64 是严格的小端序（Little-Endian）架构**：低有效字节（Little End）存放在低地址！而**字符数组/字符串**是按单个 1 字节元素依次排列的，每个元素只有 1 字节，因此**不会倒序**。

对照下面这张内存地址排布图，瞬间就能彻底看透：

```text
假设变量起始地址均为 0x1000（地址从左到右递增：低地址 ---> 高地址）：

1) 多字节整数 uint32_t num32 = 0x12345678：
   内存地址:      0x1000    0x1001    0x1002    0x1003
                +---------+---------+---------+---------+
   大端序(BE):  |  0x12   |  0x34   |  0x56   |  0x78   |  <-- 人类阅读顺序 / 网络字节序
                +---------+---------+---------+---------+
   小端序(LE):  |  0x78   |  0x56   |  0x34   |  0x12   |  <-- x86-64 真实内存布局！
                +---------+---------+---------+---------+
                  LSB(低)                       MSB(高)

2) 字符串 char text[5] = "ABCD"（数组元素为单字节 char，按索引 0..4 顺次存放）：
   内存地址:      0x2000    0x2001    0x2002    0x2003    0x2004
                +---------+---------+---------+---------+---------+
   x86-64 内存: |  0x41   |  0x42   |  0x43   |  0x44   |  0x00   |
                |  ('A')  |  ('B')  |  ('C')  |  ('D')  | ('\0')  |
                +---------+---------+---------+---------+---------+
```

**为什么 Intel x86 选择看似“反人类”的小端序？**
因为它在硬件指针截断时极其优雅！想象地址 `0x1000` 存着 64 位整数 `0x0000000000000042`：在小端序下，最低字节 `0x42` 就在 `0x1000` 处。无论你把 `0x1000` 当作 `uint64_t*`（读 8B）、`uint32_t*`（读 4B）、`uint16_t*`（读 2B）还是 `uint8_t*`（读 1B）去读取，**基地址完全不需要加任何偏移，直接从 `0x1000` 读到的都是 `0x42`**！

> [!TIP]
> **逆向视角衔接（识别“栈字符串”与机器码立即数）**：
> 1. 很多恶意软件为了躲避 `strings` 工具扫描，不会把 `"cmd.exe"` 放在 `.rodata` 段，而是用指令逐块拼到栈上，例如 `mov DWORD PTR [rbp-0x8], 0x2e646d63`。因为小端序写入内存后，低地址到高地址依次是 `63 6d 64 2e`——正好是 `"cmd."`！当你看到一个 4 字节或 8 字节十六进制立即数的每个字节都落在 `0x20–0x7e`（可打印 ASCII 范围）时，**立刻从右往左逐字节翻译成 ASCII**，往往就能秒破隐藏字符串！
> 2. 不仅内存数据是小端序，**机器码指令内部嵌入的多字节立即数也是小端序**！例如在下面的实测中，`lea eax, [rdi+0x12345678]` 的机器码字节是 `8d 87 78 56 34 12`——最后的 `78 56 34 12` 就是 `0x12345678` 的小端序编码。

---

## 四、Intel 语法 vs AT&T 语法：看懂两种主流汇编方言

同样一段 x86-64 机器码，用不同工具反汇编可能会看到两种风格截然不同的文字格式：**Intel 语法**（OST2、Intel SDM、Visual Studio、WinDbg、IDA Pro、Ghidra、x64dbg 默认）与 **AT&T 语法**（Linux GNU 汇编器 `as`、GCC `-S`、默认 `objdump` 与默认 `gdb`）。

虽然本课程全程统一使用 **Intel 语法**，但你在 Linux 上做实验或查阅他人博客时难免会撞见 AT&T 语法，因此花 5 分钟把下表对照关系刻进脑子，能省去未来无数次“看反方向”的抓狂时刻：

| 语法维度 | Intel 语法（本课程主用） | AT&T 语法（Linux GNU 默认） | 记忆要点 |
| :--- | :--- | :--- | :--- |
| **操作数顺序** | **`目的, 源`**（`mov eax, ebx` → `eax = ebx`） | **`源, 目的`**（`movl %ebx, %eax` → `eax = ebx`） | Intel 与 C 赋值 `dst = src` 方向一致！ |
| **寄存器写法** | 直接写名称：`rax`, `edi`, `rsp` | 必须加 `%` 前缀：`%rax`, `%edi`, `%rsp` | 看到满屏 `%` 就是 AT&T |
| **立即数（常量）** | 直接写数字：`0x10`, `42` | 必须加 `$` 前缀：`$0x10`, `$42` | AT&T 不加 `$` 代表内存地址解引用！ |
| **内存解引用** | 方括号 `[base + index*scale + disp]` | 圆括号 `disp(%base, %index, scale)` | 例如 `[rbp-0x10]` ↔ `-0x10(%rbp)` |
| **操作数宽度标识** | 内存修饰符：`BYTE/WORD/DWORD/QWORD PTR` | 指令名尾部加后缀：`b`(8) `w`(16) `l`(32) `q`(64) | 如 `mov DWORD PTR [rax], 1` ↔ `movl $1, (%rax)` |
| **代表工具** | Visual Studio, WinDbg, IDA, Ghidra, x64dbg, `objdump -M intel` | `gcc -S`, 默认 `objdump -d`, 默认 `gdb` | 在 Linux 用 `objdump -M intel` 统一视角 |

---

## 五、动手实验：跨平台环境搭建、字节序与 ABI 双雄实测

OST2 Architecture 1001 原视频采用 **Windows + Visual Studio Community + WinDbg** 作为主要演示环境（官网 <https://ost2.fyi/Arch1001> 提供了完整的 Windows 虚拟机与 Visual Studio 项目配置说明）。但如果你日常使用 **Linux（Ubuntu / WSL2）** 或 **macOS（x86-64 / Docker Linux 容器）**，完全可以借助 **GCC + GDB + `objdump`** 100% 同步复现全部核心知识——甚至还能用 GCC 内建的 `__attribute__((ms_abi))` 在同一份 Linux C 程序里同时编译出 **Linux System V** 与 **Windows x64** 两种调用约定的真实汇编来对比！

### 5.1 永久配置 Linux GDB 默认使用 Intel 语法

在终端运行以下一行命令，把 Intel 语法写入用户主目录的 `~/.gdbinit`（以后每次启动 `gdb` 都不必再手动输入）：

```bash
echo "set disassembly-flavor intel" >> ~/.gdbinit
```

### 5.2 编写本课综合验证程序 `arch_intro_lab.c`

本程序一次性验证本课全部 4 个核心知识点：① 小端序与字符串内存布局；② CISC 变长指令编码；③ Intel vs AT&T 反汇编对照；④ System V AMD64（Linux）与 Microsoft x64（Windows）调用约定及 Shadow Space 差异：

```c
#include <stdio.h>
#include <stdint.h>

// 演示 1：小端序（Little-Endian）与 ASCII 字符串的内存字节对比
void inspect_endianness(void) {
    uint32_t num32 = 0x12345678;
    uint64_t num64 = 0x1122334455667788ULL;
    char text[5]   = "ABCD";

    const uint8_t *p32 = (const uint8_t *)&num32;
    printf("num32 = 0x%08x 在内存中从低地址到高地址的 4 个字节: ", num32);
    for (int i = 0; i < 4; i++) {
        printf("%02x ", p32[i]);
    }
    printf("\n");

    const uint8_t *p64 = (const uint8_t *)&num64;
    printf("num64 = 0x%016llx 在内存中从低地址到高地址的 8 个字节: ",
           (unsigned long long)num64);
    for (int i = 0; i < 8; i++) {
        printf("%02x ", p64[i]);
    }
    printf("\n");

    printf("text  = \"%s\" 在内存中从低地址到高地址的 4 个字节: ", text);
    for (int i = 0; i < 4; i++) {
        printf("%02x ", (uint8_t)text[i]);
    }
    printf("\n");
}

// 演示 2：Linux System V AMD64 调用约定（前 4 个整数参数：EDI, ESI, EDX, ECX）
__attribute__((noinline))
int sum4_sysv(int a, int b, int c, int d) {
    return (a + b) + (c + d);
}

__attribute__((noinline))
int caller_sysv(void) {
    return sum4_sysv(1, 2, 3, 4);
}

// 演示 3：Windows Microsoft x64 调用约定（前 4 个整数参数：ECX, EDX, R8D, R9D）
__attribute__((ms_abi, noinline))
int sum4_win64(int a, int b, int c, int d) {
    return (a + b) + (c + d);
}

// 演示 4：在调用方亲眼看到 Windows x64 标志性的 32 字节 Shadow Space（sub rsp, 0x28）
__attribute__((ms_abi, noinline))
int caller_win64(void) {
    return sum4_win64(1, 2, 3, 4);
}

// 演示 5：展示 x86-64 CISC 变长指令编码（从 1 字节到 10 字节）与立即数小端编码
uint64_t cisc_len_demo(uint32_t x) {
    uint64_t magic = 0x1122334455667788ULL;
    return magic + (x + 0x12345678U);
}

int main(void) {
    inspect_endianness();
    printf("caller_sysv()  = %d\n", caller_sysv());
    printf("caller_win64() = %d\n", caller_win64());
    printf("cisc_len_demo(1) = 0x%016llx\n",
           (unsigned long long)cisc_len_demo(1));
    return 0;
}
```

### 5.3 编译、运行与 GDB 内存实测

```bash
gcc -O1 -g -fno-stack-protector -Wall -Wextra arch_intro_lab.c -o arch_intro_lab
./arch_intro_lab
```

终端运行输出（清晰印证小端序与字符串顺序的区别）：

```text
num32 = 0x12345678 在内存中从低地址到高地址的 4 个字节: 78 56 34 12
num64 = 0x1122334455667788 在内存中从低地址到高地址的 8 个字节: 88 77 66 55 44 33 22 11
text  = "ABCD" 在内存中从低地址到高地址的 4 个字节: 41 42 43 44
caller_sysv()  = 10
caller_win64() = 10
cisc_len_demo(1) = 0x11223344679ace01
```

接下来，我们用 `gdb` 亲自检查 `num32` 和 `text` 的原始内存字节（以下命令可在终端一键批处理复现，也可交互单步执行）：

```bash
gdb -q -batch \
  -ex "set disassembly-flavor intel" \
  -ex "b inspect_endianness" \
  -ex "run" \
  -ex "n" -ex "n" -ex "n" -ex "n" \
  -ex "x/4xb &num32" \
  -ex "x/1xw &num32" \
  -ex "x/4xb text" \
  -ex "x/4cb text" \
  ./arch_intro_lab
```

实测调试输出节选（栈地址会因 ASLR 或系统环境不同而变化，但字节内容完全一致）：

```text
0x7fffffffd41c: 0x78    0x56    0x34    0x12    <-- x/4xb：按单字节逐个查看，呈现小端序 78 56 34 12
0x7fffffffd41c: 0x12345678                      <-- x/1xw：按 4 字节双字（GDB 中 w=32-bit word）读取，自动还原为 0x12345678！
0x7fffffffd40b: 0x41    0x42    0x43    0x44    <-- x/4xb：字符串按索引顺序存放，不会反转
0x7fffffffd40b: 65 'A'  66 'B'  67 'C'  68 'D'  <-- x/4cb：按字符解释即为 "ABCD"
```

### 5.4 实测对比：CISC 变长指令、Intel/AT&T 语法与双平台 ABI

现在用 `objdump` 提取几个核心函数，逐行观察真机编译产物：

```bash
objdump -d -M intel arch_intro_lab | awk '/<cisc_len_demo>:/,/^$/'
objdump -d -M intel arch_intro_lab | awk '/<sum4_sysv>:/,/^$/'
objdump -d          arch_intro_lab | awk '/<sum4_sysv>:/,/^$/'
objdump -d -M intel arch_intro_lab | awk '/<caller_sysv>:/,/^$/'
objdump -d -M intel arch_intro_lab | awk '/<caller_win64>:/,/^$/'
objdump -d -M intel arch_intro_lab | awk '/<sum4_win64>:/,/^$/'
```

**观察 1：CISC 变长指令编码与立即数小端序（`cisc_len_demo`）**

```asm
0000000000001301 <cisc_len_demo>:
    1301: f3 0f 1e fa             endbr64                       ; 4 字节指令
    1305: 8d 87 78 56 34 12       lea    eax,[rdi+0x12345678]   ; 6 字节指令！注意末尾 78 56 34 12 是 0x12345678 的小端序编码
    130b: 48 ba 88 77 66 55 44    movabs rdx,0x1122334455667788 ; 10 字节指令！末尾 8 字节 88 77 66 55 44 33 22 11 同样是小端序
    1312: 33 22 11
    1315: 48 01 d0                add    rax,rdx                ; 3 字节指令（48 是 64 位 REX.W 前缀）
    1318: c3                      ret                           ; 1 字节指令！
```

仅仅 5 条指令，长度就涵盖了 **1 字节、3 字节、4 字节、6 字节、10 字节**——这就是 x86-64 CISC 变长指令集的鲜明特征。

**观察 2：同一函数 `sum4_sysv` 的 Intel 语法 vs AT&T 语法逐行对照**

```asm
; === Intel 语法（objdump -d -M intel）：目的在左，源在右 ===
00000000000012a1 <sum4_sysv>:
    12a1: f3 0f 1e fa             endbr64
    12a5: 01 f7                   add    edi,esi                ; edi = edi + esi（即 a + b）
    12a7: 01 ca                   add    edx,ecx                ; edx = edx + ecx（即 c + d）
    12a9: 8d 04 17                lea    eax,[rdi+rdx*1]        ; eax = rdi + rdx（把总和放入返回值寄存器 eax）
    12ac: c3                      ret

; === AT&T 语法（默认 objdump -d）：源在左，目的在右，寄存器带 % ===
00000000000012a1 <sum4_sysv>:
    12a1: f3 0f 1e fa             endbr64
    12a5: 01 f7                   add    %esi,%edi              ; 机器码同样是 01 f7！但操作数左右完全相反
    12a7: 01 ca                   add    %ecx,%edx              ; edx = edx + ecx
    12a9: 8d 04 17                lea    (%rdi,%rdx,1),%eax     ; 内存寻址用圆括号 (%base,%index,scale)
    12ac: c3                      ret
```

**观察 3：Linux System V AMD64 vs Windows Microsoft x64 调用约定实测对照**

```asm
; === 1) Linux System V AMD64 调用方与被调用方 ===
00000000000012ad <caller_sysv>:
    12ad: f3 0f 1e fa             endbr64
    12b1: b9 04 00 00 00          mov    ecx,0x4                ; 第 4 参数 d = 4 -> ECX
    12b6: ba 03 00 00 00          mov    edx,0x3                ; 第 3 参数 c = 3 -> EDX
    12bb: be 02 00 00 00          mov    esi,0x2                ; 第 2 参数 b = 2 -> ESI
    12c0: bf 01 00 00 00          mov    edi,0x1                ; 第 1 参数 a = 1 -> EDI
    12c5: e8 d7 ff ff ff          call   12a1 <sum4_sysv>       ; 无需 32 字节 Shadow Space
    12ca: c3                      ret

; === 2) Windows x64 (OST2 Visual Studio 同款 ABI) 调用方与被调用方 ===
00000000000012d9 <caller_win64>:
    12d9: f3 0f 1e fa             endbr64
    12dd: 48 83 ec 28             sub    rsp,0x28               ; 经典悬念现身！0x20(32B Shadow Space) + 0x08(16字节栈对齐)
    12e1: 41 b9 04 00 00 00       mov    r9d,0x4                ; 第 4 参数 d = 4 -> R9D
    12e7: 41 b8 03 00 00 00       mov    r8d,0x3                ; 第 3 参数 c = 3 -> R8D
    12ed: ba 02 00 00 00          mov    edx,0x2                ; 第 2 参数 b = 2 -> EDX
    12f2: b9 01 00 00 00          mov    ecx,0x1                ; 第 1 参数 a = 1 -> ECX
    12f7: e8 cf ff ff ff          call   12cb <sum4_win64>      ; 带着预留好的 32B Shadow Space 发起调用
    12fc: 48 83 c4 28             add    rsp,0x28               ; 调用返回后回收 0x28 字节栈空间
    1300: c3                      ret

00000000000012cb <sum4_win64>:
    12cb: f3 0f 1e fa             endbr64
    12cf: 01 d1                   add    ecx,edx                ; 第 1 + 第 2 参数（ECX + EDX）
    12d1: 45 01 c8                add    r8d,r9d                ; 第 3 + 第 4 参数（R8D + R9D）
    12d4: 42 8d 04 01             lea    eax,[rcx+r8*1]         ; 放入返回值寄存器 EAX
    12d8: c3                      ret
```

下面这张精简对比表与栈帧预览图，能帮你从第 2 课起就彻底免疫“视频是 Windows、本机是 Linux”带来的所有困惑（更深入的多参数与 32 位调用约定将在第 27–30 课系统精讲）：

| 对比项 | Windows x64 ABI（OST2 Visual Studio） | System V AMD64 ABI（Linux / macOS GCC） |
| :--- | :--- | :--- |
| **整数/指针前序传参寄存器** | **`RCX, RDX, R8, R9`**（前 4 个） | **`RDI, RSI, RDX, RCX, R8, R9`**（前 6 个） |
| **超过寄存器数量的参数** | 第 5 个起通过栈传递（位于 Shadow Space 之上） | 第 7 个起通过栈传递 |
| **整数返回值寄存器** | `RAX` / `EAX` | `RAX` / `EAX`（大结构体可用 `RDX:RAX`） |
| **32 字节 Shadow Space** | **强制要求**：调用任何函数前必须在栈上留 32 字节（常见 `sub rsp, 0x28`） | **无**（但叶函数可使用 `RSP` 下方 128 字节 **Red Zone**） |
| **调用前栈对齐要求** | `call` 之前 `RSP` 必须 16 字节对齐 | `call` 之前 `RSP` 必须 16 字节对齐（注：本例 `caller_sysv` 因 GCC 跨过程分析得知被调叶函数无需对齐才省略） |

```text
Windows x64 执行 call sum4_win64 前后的栈顶预览（高地址在上，低地址在下）：

高地址  +---------------------------------------+
        | 进入 caller_win64 时压入的返回地址(8B)| <-- 进入时 RSP 距离 16B 对齐差 8 字节
        +---------------------------------------+
        | 对齐填充 8 字节 (+0x20 ~ +0x27)       | \
        +---------------------------------------+  |
        | Shadow Space 槽 4（留给 R9，8B）      |  |
        +---------------------------------------+  | sub rsp, 0x28 (共 40 字节)
        | Shadow Space 槽 3（留给 R8，8B）      |  | 使 call 前 RSP 恰好 16 字节对齐！
        +---------------------------------------+  |
        | Shadow Space 槽 2（留给 RDX，8B）     |  |
        +---------------------------------------+  |
        | Shadow Space 槽 1（留给 RCX，8B）     | /
        +---------------------------------------+ <-- call 前 RSP（16 字节对齐）
低地址  | call 压入的 sum4_win64 返回地址 (8B)  | <-- 进入 sum4_win64 瞬间 RSP 指向此处
        +---------------------------------------+
```

> [!TIP]
> **逆向视角衔接（3 秒识别目标二进制平台与 ABI）**：当你拿到一段没有文件头的裸机器码（如固件碎片、内存转储 Shellcode）扔进反汇编器时，只需看函数调用前给哪些寄存器赋值：若频繁出现 `sub rsp, 0x28` + `mov rcx, ...` + `mov rdx, ...`，几乎可以断定是 **Windows x64** 代码；若频繁出现 `mov rdi, ...` + `mov rsi, ...` 且无 32 字节预留区，则是 **Linux / macOS System V AMD64** 代码。

### 5.5 跨平台调试与复现避坑要点

无论你选择紧跟原视频使用 Windows Visual Studio / WinDbg，还是使用 Linux GCC / GDB 同步动手实验，以下两个实操细节都极易引发困惑：

> [!WARNING]
> **常见坑点与避坑指南**：
> 1. **在 GDB 里使用 `x/w` 检查内存时注意术语差异**：在 GDB 的 `x/<数量><格式><单位>` 命令中，单位字母 **`w`（word）表示 4 字节（32 位）**，**`h`（halfword）才是 2 字节（16 位）**，**`g`（giant）是 8 字节（64 位）**！这和 Intel 汇编里 `WORD = 16 位`、`DWORD = 32 位` 刚好错位了一档，查内存时务必留心！
> 2. **跟学 OST2 原视频时不必强求完全一致的栈偏移数字**：原视频用的是 Windows Visual Studio Debug 模式，而你在 Linux 上用 GCC 编译时，不仅 ABI 寄存器不同，栈帧分配大小和局部变量的相对偏移（如 `[rbp-0x4]` vs `[rsp+0x20]`）也会不同。只要抓住**语义逻辑**（参数从哪进、运算如何影响寄存器/标志位、返回值放 `EAX/RAX`），跨平台对照反而会让你比只懂单一平台的学习者功力深厚一倍！

---

## 课后动手小练习

### 练习 1：小端序内存快照精准读值
假设在 x86-64 Linux 机器上，从内存地址 `0x7fffffffe000` 开始的连续 8 个字节内容如下：

```text
地址:  0x7fffffffe000  ...01   ...02   ...03   ...04   ...05   ...06   ...07
字节:       4f          53      54      32      01      00      ef      be
```

请不借助计算器，手工写出以下 5 种读取方式的结果（十六进制与 ASCII）：
1. 从 `0x7fffffffe000` 读取 1 个 `BYTE`（`uint8_t`）
2. 从 `0x7fffffffe006` 读取 1 个 `WORD`（`uint16_t`）
3. 从 `0x7fffffffe004` 读取 1 个 `DWORD`（`uint32_t`）
4. 从 `0x7fffffffe000` 读取 1 个 `QWORD`（`uint64_t`）
5. 从 `0x7fffffffe000` 读取 4 字节 ASCII 字符串（提示：`'0'`=`0x30`, `'A'`=`0x41`, `'O'`=`0x4f`）

<details><summary>点击查看参考答案与解析</summary>

按小端序规则（**低地址字节放数值最右边的低位，高地址字节放数值最左边的高位**）逐题核对：

1. **从 `...00` 读 1 个 `BYTE`**：单字节无字节序问题，直接为 **`0x4f`**。
2. **从 `...06` 读 1 个 `WORD`（2 字节）**：涉及字节 `ef`（低地址 `...06`）和 `be`（高地址 `...07`），倒序拼接为 **`0xbeef`**！
3. **从 `...04` 读 1 个 `DWORD`（4 字节）**：涉及字节 `01 00 ef be`（地址 `...04` 到 `...07`），从高地址往低地址读为 **`0xbeef0001`**。
4. **从 `...00` 读 1 个 `QWORD`（8 字节）**：8 字节依次为 `4f 53 54 32 01 00 ef be`，从高地址往低地址拼出 **`0xbeef00013254534f`**。
5. **从 `...00` 读 4 字节 ASCII 字符串**：字符串不倒序，按顺序查 ASCII：`0x4f='O'`, `0x53='S'`, `0x54='T'`, `0x32='2'`，结果为 **`"OST2"`**！

</details>

### 练习 2：AT&T 语法 → Intel 语法精确互译
在阅读一份旧版 Linux 反汇编资料时，你看到了下面 4 条 AT&T 语法指令。请将它们准确改写为 **Intel 语法**，并用一句话说明每条指令的含义：

```asm
movl   $0x2a, %eax
subq   $0x28, %rsp
movl   -0x14(%rbp), %edx
lea    0x8(%rbx,%rcx,4), %rax
```

<details><summary>点击查看参考答案与解析</summary>

逐条翻译对照（牢记 Intel 规则：**`目的, 源`**，无 `%`/`$`，内存寻址用 `[base + index*scale + disp]`）：

```asm
mov    eax, 0x2a                ; 把 32 位立即数 0x2a（十进制 42）写入 EAX（同时隐式清零 RAX 高 32 位）
sub    rsp, 0x28                ; RSP = RSP - 0x28（向低地址拓展 40 字节栈空间）
mov    edx, DWORD PTR [rbp-0x14]; 从内存地址 [rbp-0x14] 处读取 4 字节（32 位）数据存入 EDX
lea    rax, [rbx+rcx*4+0x8]     ; 计算有效地址 rbx + rcx*4 + 8，把地址值本身存入 RAX（不访问内存！）
```

**易错点检查**：
- 第 1 条不要漏掉去掉 `$` 和 `%`，且 `movl` 对应的操作宽度已由目的寄存器 `eax`（32 位）明确表示，无需写 `DWORD PTR`；
- 第 3 条 `movl` 对应 32 位内存读取，Intel 语法习惯写上 `DWORD PTR [rbp-0x14]`（部分汇编器因目的寄存器 `edx` 确定宽度可省略，但逆向教材与 `objdump -M intel` 会明确标出）；
- 第 4 条 AT&T 的 `disp(%base, %index, scale)` 对应 Intel 的 `[base + index*scale + disp]`，顺序千万别搞错。

</details>

### 练习 3：本地配置环境并用 GDB 实测 64 位小端序读取
请在本机 Linux 终端完成以下实操：
1. 确认 `~/.gdbinit` 中已启用 `set disassembly-flavor intel`；
2. 编译并运行本课的 `arch_intro_lab.c`；
3. 在 `gdb` 中停在 `inspect_endianness` 函数，使用一条 `x/` 命令按 **8 字节（giant）十六进制** 打印 `num64`，再用一条 `x/` 命令按 **1 字节十六进制** 打印 `num64` 的全部 8 个字节，并观察对比两个输出。

<details><summary>点击查看参考答案与解析</summary>

完整复现命令：

```bash
# 1. 配置 GDB 默认 Intel 语法（如已配置可跳过）
grep -qxF "set disassembly-flavor intel" ~/.gdbinit || echo "set disassembly-flavor intel" >> ~/.gdbinit

# 2. 带调试符号编译
gcc -O1 -g -fno-stack-protector -Wall -Wextra arch_intro_lab.c -o arch_intro_lab

# 3. 使用 GDB 检查 num64 的 8 字节整体值与逐字节小端序排布
gdb -q -batch \
  -ex "b inspect_endianness" \
  -ex "run" \
  -ex "n" -ex "n" -ex "n" -ex "n" \
  -ex "x/1xg &num64" \
  -ex "x/8xb &num64" \
  ./arch_intro_lab
```

**预期观察结果**：
- `x/1xg &num64`（`g` = giant = 8 字节）会按小端序组装后直接显示为 `0x1122334455667788`；
- `x/8xb &num64`（`b` = byte = 1 字节）会从低地址到高地址依次显示 `0x88  0x77  0x66  0x55  0x44  0x33  0x22  0x11`。
通过这次实操，你已经准备好了进入第 3 课正式探索 x86-64 全部 16 个通用寄存器的所有工具与前置概念！

</details>

<!-- NEXT_STEP_NAV_START -->
---

> ⬅️ 上一课：[为什么要学习汇编语言？](./01-why-learn-assembly-architecture-1001-x86-64-assembly.md) ｜ 📖 [本课目录](./README.md) ｜ ➡️ 下一课：[x86-64 通用寄存器详解](./03-x86-64-general-purpose-registers-architecture-1001-x86-64.md)
