# 第 61 课：从“读汇编”迈向“写汇编”——手写 x86-64 汇编导论与工具链全景（Writing Assembly Intro - Architecture 1001: x86-64 Assembly）

> 📍 **当前位置**：[首页](../../README.md) › [🧭 通关向导](../../LEARNING-PATH.md) › [阶段 2](../README.md) › [2.1 x86-64 汇编主课（OST2 Arch1001）](./README.md) › 第 61 / 69 课

> | 项目 | 内容 |
> | :--- | :--- |
> | **所属阶段** | [阶段 2：汇编入门（x86-64 主线 & ARM 选修）](../README.md) |
> | **所属课程** | [2.1 x86-64 汇编主课 — OST2 Architecture 1001](./README.md)（第 61 / 69 课） |
> | **原视频 / 课程直达** | [YouTube 第 61 课原视频](https://www.youtube.com/watch?v=KGlZPLVggq4&list=PLUFkSN0XLZ-m9B0DhHjkXd8foIMuZO1Gd&index=61) ｜ [OST2 官网免费课程页（无广告+测验）](https://ost2.fyi/Arch1001) |
> | **时长 / 章节范围** | `4:35`（编写汇编单元导论：为何逆向工程师需要写汇编、内联汇编 vs 外部汇编文件、主流汇编器语法生态、跨平台 ABI 契约与最小 C+汇编混合实验） |
> | **前置知识** | 第 03–60 课（通用寄存器、栈帧与调用约定、常用算术/逻辑/控制流指令、以及第 60 课 Intel SDM 查阅能力） |
> | **资料溯源与严谨度标注** | 基于本集原视频元数据与对应核心逆向技术原理编写，原样本逐帧细节与偏移请对照原视频；本文涉及的 MSVC x64 内联汇编限制、MASM (`ml64`) / NASM / GAS 语法差异与 ABI 规范均对照微软文档、System V AMD64 ABI 规范与 Intel SDM 核验；Linux 侧完整 C+汇编实验源码、机器码反汇编、符号表与 GDB 单步输出均在 Linux x86-64（GCC 13.3 + GNU Binutils 2.42 + GDB 15）环境中实测采集。 |

## 本节学习目标

完成本课学习与动手实验后，你应当能够独立做到以下 5 点：

1. **建立“以写促读”的逆向动机认知**：准确说出逆向工程与安全研究中 5 个真正需要手写汇编的高频场景（指令实验验证、二进制 Patch、Inline Hook 跳板、Shellcode 构造与底层特权操作）。
2. **分清写汇编的 3 条工程路线及其边界**：理解内联汇编（Inline Assembly）、编译器内建函数（Compiler Intrinsics）与独立汇编源文件（External `.asm`/`.s`）的适用场景，并明确 **MSVC 在 x64 模式下彻底移除 `__asm` 内联汇编** 的架构原因。
3. **打通主流三大 x86-64 汇编器的语法映射**：能够无障碍对照 **MASM (`ml64`)**、**NASM** 与 **GAS (`as`)** 在立即数、十六进制表示、内存寻址、段声明与符号导出上的差异，熟练在 Intel 语法与 AT&T 语法之间自由切换。
4. **严格遵守手写汇编的第一道生死线——ABI 调用约定**：准确对照 **Windows x64 ABI**（`RCX/RDX/R8/R9` + 32 字节 Shadow Space + `RDI/RSI` 非易失）与 **System V AMD64 ABI**（`RDI/RSI/RDX/RCX/R8/R9` + 128 字节 Red Zone + `RDI/RSI` 易失），避免写完就崩栈或暗中破坏调用者寄存器。
5. **独立走通“C 调用手写汇编函数”的完整构建与调试闭环**：从编写 `.c` 与 `.s`/`.asm`、独立编译成目标文件（`.o`/`.obj`）、用 `nm` 验证跨文件符号解析，到用 `objdump` 对照机器码并在 GDB 中单步观察 `RSP`/`RAX`/`EFLAGS` 精确变化。

## 核心英文术语对照表

| 英文术语 | 中文含义 | 本课核心理解 |
| :--- | :--- | :--- |
| **Assembler** | 汇编器 | 将人类可读的汇编源码（`.asm`/`.s`）翻译为机器码目标文件（`.obj`/`.o`）的工具，代表有 MASM、NASM、GAS |
| **Directive (Pseudo-op)** | 汇编伪指令 | 写给汇编器看的控制指令（如 `.code`、`.globl`、`PROC`、`END`），用于划分区段和导出符号，**本身不生成 CPU 机器码** |
| **Inline Assembly** | 内联汇编 | 直接嵌在 C/C++ 函数体中的汇编代码块；GCC/Clang 在 x64 下支持 `asm volatile(...)`，但 MSVC 在 x64 下已彻底废弃 `__asm` |
| **Compiler Intrinsic** | 编译器内建函数 | 形如 C 函数调用（如 `__cpuid`、`__rdtsc`）的编译器特权接口，编译时直接映射为单条或少数几条特定机器指令 |
| **Object File (`.obj` / `.o`)** | 目标文件 | 编译器或汇编器输出的中间二进制（Windows 为 COFF 格式，Linux 为 ELF 格式），含机器码与待链接的符号表 |
| **Linker (`link.exe` / `ld`)** | 链接器 | 将 C 生成的目标文件与汇编生成的目标文件拼装成一个可执行文件，并把未定义外部符号（`U`）绑定到真实地址（`T`） |
| **ABI (Application Binary Interface)** | 应用程序二进制接口 | 决定两个独立编译的模块如何协同工作的底层硬件契约，核心包含传参寄存器、返回值、栈对齐与寄存器保存职责 |
| **Volatile / Caller-Saved Register** | 易失寄存器 / 调用者保存寄存器 | 被调用函数可以自由覆盖而无需恢复的寄存器（如 `RAX`、`RCX`、`RDX`、`R8–R11`）；若调用者还想用它，必须在 `CALL` 前自行保存 |
| **Non-Volatile / Callee-Saved Register** | 非易失寄存器 / 被调用者保存寄存器 | 被调用函数若想使用，**必须先 `PUSH` 备份并在 `RET` 前原样 `POP` 恢复**的寄存器（如 `RBX`、`RBP`、`R12–R15`；Windows 上还包括 `RDI`/`RSI`！） |
| **Leaf Function** | 叶子函数 | 函数体内不再 `CALL` 任何其他函数的最底层函数，常可省略完整栈帧建立与 Shadow Space 分配，是手写汇编最常见的起步形态 |
| **Shadow Space (Home Space)** | 影子空间（预留槽） | Windows x64 ABI 强制要求调用者在每次 `CALL` 前在栈上额外预留的 **32 字节（`0x20`）** 空间，供被调用者按需转存 `RCX/RDX/R8/R9` |
| **Name Mangling (`extern "C"`)** | 名称修饰 | C++ 为支持函数重载会把函数名改写成复杂编码（如 `?foo@@...`），C++ 声明外部手写汇编函数时必须加 `extern "C"` 关闭修饰 |

---

## 一、从“读汇编”到“写汇编”：逆向工程师为什么必须亲手写代码？

回顾前 60 课的完整路径：我们在第 01–59 课练就了读懂编译器反汇编的扎实功底，又在第 60 课拿下了查阅 **Intel SDM** 的终极自救能力。现在进入 **第 61–64 课：Writing Assembly（编写汇编）** 专题。

很多初学者看到这个标题会疑惑：“现代软件 99.9% 都用 C/C++/Rust/Go/Python 写，我学逆向工程是为了**读懂**别人的二进制程序，为什么还要花时间自己**写**汇编？”

答案非常直接——在逆向工程与底层安全领域，你绝不会用汇编写一个 Web 服务器，但你会在以下 **5 个核心实战场景**里频繁手写 3 行到 100 行不等的精准汇编：

1. **配合 Intel SDM 做“最小指令实验室”**：第 60 课查手册时遇到存疑的细节——比如 `CMOVcc` 条件不满足时到底清不清零高 32 位？`SHL eax, 2` 到底如何影响 `CF`/`OF`/`AF`？`REP MOVSB` 遇到 `DF=1` 指针是增还是减？与其对着文字反复猜，不如花 30 秒写一个 5 行手写汇编函数，单步跑进调试器里亲眼核对寄存器与标志位，一锤定音！
2. **二进制补丁（Binary Patching）与破解逻辑改写**：分析目标程序时，经常需要把关键跳转改成 `NOP`（`0x90`）、反转条件跳转（如把 `JNE` 改为 `JE`），或在空闲代码洞（Code Cave）里手写几条指令把返回值 `MOV EAX, 1; RET` 强行篡改。如果不懂写汇编与寄存器副作用，随手打个补丁就会把栈或非易失寄存器搞炸。
3. **Inline Hook（内联挂钩）与跳板（Trampoline）构造**：做动态插桩、监控加密函数明文、或分析加壳样本自解密过程时，常常需要劫持函数开头 5–14 字节跳到自己编写的汇编中转桩（Stub），**保存全部易失寄存器 → 调用记录函数 → 恢复现场 → 执行被覆盖的原指令 → 跳回原函数**。这几乎就是手写汇编 ABI 契约的教科书级应用。
4. **漏洞利用（Exploit）与 Shellcode 编写**：在二进制安全与 Pwn/漏洞复现中，位置无关代码（PIC）、无空字节（Null-Free）汇编载荷（如用 `xor eax, eax` 代替 `mov eax, 0` 消除机器码里的 `00 00 00 00`）全靠手写汇编功底。
5. **以写促读（彻底打通编译器视角）**：当你亲手被“忘记 16 字节栈对齐导致 `printf` 崩溃”、“踩坏 `RBX`/`RSI` 导致 `main` 返回后段错误”坑过一次，以后在 IDA Pro / Ghidra / WinDbg 里再看到任何函数的序言（Prologue）和尾声（Epilogue），你一眼就能瞬间理解编译器为何多写那条 `sub rsp, 0x28`！

> [!TIP]
> **逆向视角衔接（如何在反汇编里一眼认出“手写汇编”？）**
> 恶意软件壳代码、加密库（如 OpenSSL 核心轮函数）、游戏反作弊保护壳和操作系统内核常包含大段手写汇编。反汇编时，编译器生成的 C 代码通常有高度机械化的套路（规整的栈帧序言、固定的局部变量槽位、规范的调用约定）；而**手写汇编**往往呈现极明显的“人类指纹”：不按常规使用非标准寄存器传参、省略 `RBP` 栈帧、把数据直接夹杂在代码段里（`call $+5; pop rax` 获取当前 `RIP`）、或者故意混用奇特指令组合对抗反编译器（导致 Ghidra/IDA 的 F5 伪代码报错或错乱）。自己亲手写过汇编，遇到这种硬骨头时就能脱离 F5、直接硬刚原汁原味的反汇编！

---

## 二、在 C/C++ 工程中写汇编的三种方式（及 MSVC x64 废弃内联汇编真相）

很多接触过早期 32 位教材的同学，对“写汇编”的第一印象都是在 C 代码里直接写一个 `__asm { mov eax, 1 }`。但在 **64 位 x86-64 时代**，这套做法在 Windows Visual Studio 里已经彻底行不通了！

工程上把汇编引入 C/C++ 程序，一共有 **3 条标准路线**：

| 实现路线 | 典型写法示例 | Windows (MSVC x64) 支持度 | Linux (GCC / Clang x64) 支持度 | 逆向学习与工程定位 |
| :--- | :--- | :---: | :---: | :--- |
| **1. 内联汇编（Inline Assembly）** | MSVC(仅32位): `__asm { mov eax, 1 }`<br>GCC/Clang: `asm volatile("mov $1, %%eax" ::: "eax");` | **仅 x86 (32 位) 支持；x64 彻底移除（报错 `C4235`）！** | 完整支持（但扩展内联汇编约束语法复杂，默认 AT&T 语法） | GCC 下适合嵌入 1–3 行特权/屏障指令；不适合跨平台或初学手写完整函数 |
| **2. 编译器内建函数（Compiler Intrinsics）** | `#include <intrin.h>`<br>`unsigned long long t = __rdtsc();` | 完整支持（微软官方主推的单指令替代方案） | 完整支持（`<x86intrin.h>` / `__builtin_*`） | 适合在 C 里直接调用 `CPUID`、`RDTSC`、`BSF`、SIMD (SSE/AVX) 等硬件指令，无需手管寄存器分配 |
| **3. 独立汇编文件 + 链接器混合编译（External `.asm`/`.s`）** | 把函数写在独立的 `my_func.asm`（MASM）或 `my_func.s`（GAS）中，C 里用 `extern` 声明后由链接器合并 | **完整支持（通过 `ml64.exe` 原生集成于 Visual Studio）** | **完整支持（通过 GNU `as` / `gcc` 直接汇编链接）** | **OST2 Arch1001 第 61–64 课的绝对主线！** 最纯粹、完全掌控每条指令、直观体验编译-汇编-链接全链路 |

### 为什么微软在 MSVC x64 中彻底砍掉了 `__asm` 内联汇编？

这是一个面试和逆向圈都常聊的底层架构问题，背后有三大硬核工程原因：
1. **破坏 64 位结构化异常处理（SEH）表展开**：Windows x64 放弃了 32 位基于栈链表的异常机制，改用静态表驱动的 `.pdata` / `.xdata` 元数据来精确定位每个函数的栈帧大小与被保存的非易失寄存器。一旦允许程序员在 C 函数中间随意手写 `push`/`sub rsp`，编译器就无法可靠生成精确的展开元数据，发生异常时整个进程会直接失控崩溃。
2. **干扰现代优化器的寄存器分配**：x64 把通用寄存器翻倍到 16 个（`RAX..R15`），编译器极度依赖全局图着色寄存器分配。MSVC 风格的裸 `__asm` 块不像 GCC 扩展内联汇编那样强制声明输入/输出/破坏列表（Clobber List），编译器被迫在块前后保守溢出大量寄存器，严重拖垮优化质量。
3. **跨架构可移植性**：Visual Studio 还要支持 ARM64 等其他架构，强推 Intrinsics + 独立 `.asm` 文件可以让前端 C/C++ 优化器保持干净，把平台相关汇编严格隔离到 `.asm` 模块中。

### 独立汇编文件如何与 C 代码合体？构建与链接全景管线

理解了为什么必须写独立 `.asm`/`.s` 文件后，先用一张完整的工具链流程图看清“你的 C 主程序”和“你的手写汇编函数”是如何一步步被融合成同一个可执行文件的：

```mermaid
flowchart LR
    CSource["C 主程序 main.c (含 extern 函数声明)"] --> Compiler["C 编译器 (cl.exe 或 gcc -c)"]
    Compiler --> ObjC["目标文件 main.obj / main.o (标记外部符号 U 未定义)"]
    AsmSource["手写汇编 first_asm.asm / .s (定义并导出函数)"] --> Assembler["汇编器 (ml64.exe 或 GNU as)"]
    Assembler --> ObjA["目标文件 first_asm.obj / .o (标记全局符号 T 已定义)"]
    ObjC --> Linker["链接器 (link.exe 或 ld/gcc)"]
    ObjA --> Linker
    Lib["C 运行时库 (CRT / libc, 提供 printf 等)"] --> Linker
    Linker --> Exe["最终可执行文件 (.exe PE64 或 ELF64)"]
    Exe --> Debugger["调试器单步验证 (Visual Studio / WinDbg / GDB)"]
```

记住这个核心真相：**链接器（Linker）根本不在乎一个 `.obj` / `.o` 目标文件最初是用 C、C++、Rust 还是手写汇编写出来的！** 只要两个目标文件遵循同一套文件格式（Windows 上是 COFF，Linux 上是 ELF）、符号名完全对得上、并且运行时的寄存器和栈契约（ABI）保持一致，链接器就能像拼乐高一样把它们无缝缝合到同一个可执行文件里！

---

## 三、主流 x86-64 汇编器全景对比：MASM vs NASM vs GAS

在学习汇编的过程中，新手最容易困惑的一件事是：“明明都是 x86-64 CPU，为什么这段代码写 `DWORD PTR [rcx+8]`，另一段写 `dword [rcx+8]`，还有一段写 `8(%rcx)`？”

这是因为**CPU 只认识二进制机器码**，而把文本翻译成机器码的**汇编器（Assembler）**存在三大主流流派：

1. **MASM（Microsoft Macro Assembler，`ml64.exe`）**：微软官方汇编器，随 Visual Studio 安装。**OST2 Architecture 1001 在第 62–64 课全程使用 MASM (`ml64.exe`)**。采用 **Intel 语法**（`dest, src`）。
2. **NASM（Netwide Assembler，`nasm`）**：跨平台开源汇编器（支持 Windows COFF/PE、Linux ELF、macOS Mach-O 与纯平二进制 `.bin`），语法最干净清爽，写 Shellcode、引导扇区和跨平台独立汇编最受欢迎。同样采用 **Intel 语法**。
3. **GAS（GNU Assembler，`as`，通常直接由 `gcc` 调用）**：Linux 生态默认汇编器。历史默认使用 **AT&T 语法**（`src, dest`，寄存器加 `%`，立即数加 `$`），但**只要在文件第一行加上 `.intel_syntax noprefix`，就能几乎无缝切回干净的 Intel 语法**！

下面这张速查对照表建议直接收藏，以后看任何开源代码或反汇编工具输出都能一秒对上号：

| 语法特性 | MASM (`ml64.exe`，Visual Studio) | NASM (`nasm`，跨平台) | GAS Intel 模式 (`.intel_syntax noprefix`) | GAS 默认 AT&T 模式 |
| :--- | :--- | :--- | :--- | :--- |
| **操作数方向** | `DEST, SRC`（目标在前） | `DEST, SRC`（目标在前） | `DEST, SRC`（目标在前） | **`SRC, DEST`（目标在后！）** |
| **寄存器前缀** | 无（`rax, rcx`） | 无（`rax, rcx`） | 无（`rax, rcx`） | 必须加 `%`（`%rax, %rcx`） |
| **十进制/十六进制立即数** | `10`、`10h`、`0CAFEh`（字母开头必加 `0`！） | `10`、`0x10`、`0xCAFE`（也兼容 `10h`） | `10`、`0x10`、`0xCAFE` | 必须加 `$`（`$10`、`$0x10`） |
| **内存宽度修饰与寻址** | `DWORD PTR [rcx + rdx*4 + 8]` | `dword [rcx + rdx*4 + 8]`（无 `PTR`） | `DWORD PTR [rcx + rdx*4 + 8]` | `movl 8(%rcx,%rdx,4), %eax`（宽度靠后缀 `b/w/l/q`） |
| **取变量地址（加载偏移）** | `mov rax, OFFSET var` 或 `lea rax, [var]` | `lea rax, [rel var]`（PIC 推荐） | `lea rax, [rip + var]` | `leaq var(%rip), %rax` |
| **代码段 / 数据段伪指令** | `.code` / `.data` | `section .text` / `section .data` | `.text` / `.data` | `.text` / `.data` |
| **导出函数符号** | `my_func PROC` ... `my_func ENDP`（默认导出，也可写 `PUBLIC`） | `global my_func` + 标签 `my_func:` | `.globl my_func` + 标签 `my_func:` | `.globl my_func` + 标签 `my_func:` |
| **引用外部函数（如 `printf`）** | `EXTRN printf:PROC` | `extern printf` | `.extern printf`（或直接 `call printf`） | `.extern printf`（或直接 `call printf`） |
| **单行注释符号** | `; 注释内容` | `; 注释内容` | `# 注释内容`（也支持 `//` 或 `/* */`） | `# 注释内容` |
| **文件结束标记** | **必须以 `END` 结尾！** | 无需结束伪指令 | 无需结束伪指令 | 无需结束伪指令 |

> [!TIP]
> **逆向视角衔接（为什么一定要同时具备 Intel 与 AT&T 视觉转换能力？）**
> 本系列教材遵循 OST2 Arch1001 规范，全篇采用 **Intel 语法**（也是 IDA Pro、x64dbg、WinDbg、Visual Studio、Ghidra 的默认主流语法）。但在 Linux 上使用 `objdump -d`、`gdb` 默认设置或查阅 GCC 内联汇编/Linux 内核源码时，随时会撞见 AT&T 语法。记住最核心口诀——**“AT&T 方向反着看，`$常量`、`%寄存器`、指令末尾 `b/w/l/q` 定宽度（1/2/4/8 字节）”**，并且立刻用 `objdump -d -M intel` 或 GDB 里 `set disassembly-flavor intel` 切回你最熟悉的主场！

---

## 四、手写汇编的第一道生死线：ABI 调用约定与寄存器契约

前面 60 课读编译器生成的汇编时，我们只是“旁观者”——编译器早已默默处理好了一切寄存器保存和栈对齐。但从你写下第一行手写汇编开始，**你就是编译器！** 如果你违反了目标平台的 **ABI（Application Binary Interface）**，程序轻则算错返回值，重则在几百条指令之后莫名其妙触发 `SIGSEGV`（段错误）或 Windows `0xC0000005`（访问冲突）！

由于 OST2 Architecture 1001 主战场是 **Windows x64（Visual Studio / MASM）**，而大量自学读者使用 **Linux x86-64（GCC / GAS / GDB）**，下面这张 **双平台 ABI 生死契约对照表** 是你写下任何一行代码前必须核对的黄金准则：

| ABI 规则维度 | Windows x64 ABI（MSVC / MASM `ml64`） | System V AMD64 ABI（Linux / macOS / GCC / GAS） |
| :--- | :--- | :--- |
| **前 6 个整数 / 指针参数** | 第 1–4 个：**`RCX`, `RDX`, `R8`, `R9`**；第 5 个起经由栈传递（在 Shadow Space 之上！） | 第 1–6 个：**`RDI`, `RSI`, `RDX`, `RCX`, `R8`, `R9`**；第 7 个起经由栈传递 |
| **前 4/8 个浮点参数** | `XMM0–XMM3`（与 `RCX/RDX/R8/R9` 按位置槽位一一对应） | `XMM0–XMM7`（与整数参数寄存器独立计数） |
| **整数 / 指针返回值** | **`RAX`**（32 位返回用 `EAX`，64 位用 `RAX`） | **`RAX`**（128 位扩展返回可用 `RDX:RAX`） |
| **易失寄存器（Caller-Saved，函数内可放心随便用）** | `RAX`, `RCX`, `RDX`, `R8`, `R9`, `R10`, `R11` | `RAX`, **`RDI`, `RSI`**, `RDX`, `RCX`, `R8`, `R9`, `R10`, `R11` |
| **非易失寄存器（Callee-Saved，用前必 `PUSH`，返前必 `POP`！）** | `RBX`, `RBP`, **`RDI`, `RSI`**, `R12`, `R13`, `R14`, `R15`（及 `XMM6–XMM15`） | `RBX`, `RBP`, `R12`, `R13`, `R14`, `R15`（**不含 `RDI/RSI`！**） |
| **栈指针 `RSP` 对齐要求** | **`CALL` 执行前** `RSP` 必须 16 字节对齐（`RSP % 16 == 0`）；进入函数第一条指令时因压入 8 字节返回地址，故 **`RSP % 16 == 8`** | 同左！**`CALL` 执行前** `RSP % 16 == 0`；进入函数第一条指令时 **`RSP % 16 == 8`** |
| **调用前/栈下专属区域** | **Shadow Space（32 字节 / `0x20`）**：调用者每次 `CALL` 任何函数前，**必须在栈顶之上预留 32 字节**（即便参数少于 4 个也要留！） | **无 Shadow Space**；但叶子函数可直接使用 `RSP` 下方的 **128 字节 Red Zone（红区）**，不会被信号处理程序破坏（Windows **没有** Red Zone！） |

### 一图看懂：刚进入你手写的汇编函数时，栈与寄存器长什么样？

假设调用者（`main`）严格遵守 16 字节对齐并在 `RSP = ...F800` 时执行了 `CALL my_asm_func`。当 CPU 刚刚跳转到 `my_asm_func` 的第 1 条指令瞬间，两大平台的栈布局与寄存器现场对比如下：

```text
  [ Windows x64 ABI：进入函数瞬间 ]                   [ System V AMD64 Linux：进入函数瞬间 ]
  (高地址 High Address)                               (高地址 High Address)
  +-------------------------------------+             +-------------------------------------+
  | [RSP+0x30] 第 6 参数 (若存在)        |             | [RSP+0x10] 第 8 参数 (若存在)        |
  +-------------------------------------+             +-------------------------------------+
  | [RSP+0x28] 第 5 参数 (若存在)        |             | [RSP+0x08] 第 7 参数 (若存在)        |
  +=====================================+             +=====================================+
  | [RSP+0x20] Shadow Space: R9 槽位    |  32 字节    | [RSP+0x00] 返回地址 (Return Addr)   | <--- RSP (...F7F8)
  | [RSP+0x18] Shadow Space: R8 槽位    |  影子空间   +=====================================+
  | [RSP+0x10] Shadow Space: RDX 槽位   |  (调用者    | [RSP-0x08]                          |  128 字节
  | [RSP+0x08] Shadow Space: RCX 槽位   |   已预留)   |   ...      Red Zone (红区)           |  仅叶子函数
  +=====================================+             | [RSP-0x80] 无需 sub rsp 可临时使用   |  可用
  | [RSP+0x00] 返回地址 (Return Addr)   | <--- RSP    +-------------------------------------+
  +-------------------------------------+  (...F7F8)  (低地址 Low Address)
  (低地址 Low Address，Windows 无红区!)

  参数寄存器：RCX(1), RDX(2), R8(3), R9(4)            参数寄存器：RDI(1), RSI(2), RDX(3), RCX(4), R8(5), R9(6)
  返回值：    RAX                                     返回值：    RAX
  危险差异：  RDI / RSI 是非易失寄存器！              危险差异：  RDI / RSI 是易失寄存器！
              修改前必须 push，返回前必须 pop！                   可以放心直接覆盖！
```

请死死盯住图里的 **`RSP (...F7F8)`**：
- 如果你写的是**叶子函数**（函数里不再 `call` 其他函数，也没有用到 SSE 16 字节对齐栈内存操作如 `movaps`），你可以**一行 `sub rsp` 都不写**，干完活直接 `ret`！
- 如果你写的是**非叶子函数**（比如你要在汇编函数里 `call printf`），进入函数时 `RSP` 末位是 `8`（离 16 字节对齐差 8 字节）：
  - 在 **Windows x64** 上，你至少要 `sub rsp, 0x28`（`8` 字节用于凑齐 16 字节对齐 + `32` 字节 `0x20` 给 `printf` 的 Shadow Space，`8 + 32 = 40 = 0x28`！这正是我们在前几十课 MSVC 反汇编里无数次见到的 `sub rsp, 28h` 的终极来源！）；
  - 在 **Linux System V** 上，你至少要 `sub rsp, 8`（或先 `push rbp`，恰好把 `RSP` 压低 8 字节回到 16 字节对齐！）。

---

## 五、动手实操：你的第一段跨平台“C 调用手写汇编”程序（实测反汇编 + GDB 验证）

光看不写等于白学！下面我们亲手实现一个简洁但五脏俱全的混合编程实验：**在 C 语言的 `main()` 中调用我们纯手写的 x86-64 汇编函数 `add_and_scale(int64_t a, int64_t b)`**，完成 `(a + b) * 4` 的计算并返回 64 位结果。

它对应的等价 C 语义非常清晰：
```c
// 我们准备用纯手写汇编取代下面这个 C 函数的实现：
int64_t add_and_scale(int64_t a, int64_t b) {
    return (a + b) << 2;   // (a + b) * 4
}
```

### 1. C 主程序（跨平台通用：`main61.c`）

```c
#include <stdio.h>
#include <stdint.h>
#include <inttypes.h>

// 声明外部汇编函数：告诉 C 编译器“这个函数定义在别的目标文件里，链接时再找它”
// 注意：如果以后把文件改名成 main61.cpp（C++），这里必须写成 extern "C" int64_t ...
extern int64_t add_and_scale(int64_t a, int64_t b);

int main(void) {
    int64_t x = 10;
    int64_t y = 5;
    int64_t res = add_and_scale(x, y);
    printf("add_and_scale(%" PRId64 ", %" PRId64 ") = %" PRId64 " (0x%" PRIx64 ")\n",
           x, y, res, (uint64_t)res);
    return 0;
}
```

### 2. 手写汇编实现（双平台对照：Windows MASM vs Linux GAS Intel 语法）

先看 **Windows x64 Visual Studio MASM (`first_asm.asm`)** 写法（将在第 62 课详细展开每项工程配置）：

```asm
; =====================================================================
; 文件名：first_asm.asm  (Windows x64 / Visual Studio MASM ml64.exe)
; 函数原型：int64_t add_and_scale(int64_t a, int64_t b)
; Windows x64 ABI：RCX = a (第 1 参数), RDX = b (第 2 参数), RAX = 返回值
; =====================================================================

.code                           ; 伪指令：以下内容放入 PE 代码节 (.text)

add_and_scale PROC              ; 伪指令：声明函数起始并默认导出全局符号
    mov rax, rcx                ; rax = a  (Intel 语法：目标在前，源在后)
    add rax, rdx                ; rax = a + b（同时更新 ZF/SF/CF/OF/PF/AF）
    shl rax, 2                  ; rax = (a + b) << 2，即乘以 4
    ret                         ; 从 [RSP] 弹出返回地址到 RIP，返回值已在 RAX
add_and_scale ENDP              ; 伪指令：函数定义结束

END                             ; 伪指令：汇编源文件结束标记（MASM 必备！）
```

再看 **Linux x86-64 GAS Intel 语法 (`first_asm.s`)** 写法（下面我们将直接用 Linux GCC + GDB 实测运行）：

```asm
# =====================================================================
# 文件名：first_asm.s  (Linux x86-64 / GNU Assembler as / gcc)
# 函数原型：int64_t add_and_scale(int64_t a, int64_t b)
# System V AMD64 ABI：RDI = a (第 1 参数), RSI = b (第 2 参数), RAX = 返回值
# =====================================================================

.intel_syntax noprefix          # 伪指令：切换为无前缀 Intel 语法（与 MASM/IDA 一致）
.text                           # 伪指令：以下内容放入 ELF 代码节 (.text)
.globl add_and_scale            # 伪指令：将符号导出为全局可见，供链接器解析
.type add_and_scale, @function  # 伪指令：标注 ELF 符号类型为函数（便于 GDB/objdump 识别）

add_and_scale:
    mov rax, rdi                # rax = a  (Linux 第 1 参数在 RDI)
    add rax, rsi                # rax = a + b（Linux 第 2 参数在 RSI；更新算术标志位）
    shl rax, 2                  # rax = (a + b) << 2，即乘以 4
    ret                         # 弹出返回地址到 RIP，将 RAX 返回给 C 调用者

# 声明本目标文件不需要可执行栈（NX 保护），消除现代链接器关于可执行栈的警告
.section .note.GNU-stack,"",@progbits
```

仔细对比上面两份代码，你会发现一个令人惊喜的事实：**除了外围伪指令和前两个参数寄存器名（`RCX/RDX` vs `RDI/RSI`）之外，核心的 4 条 x86-64 CPU 指令完全一模一样！**

### 3. 分步编译、查看符号表与双语法反汇编（Linux 实测输出）

我们故意**分三步**（先分别编出两个 `.o` 目标文件，再链接），让你亲眼看见链接器是如何把 `main61.o` 和 `first_asm.o` 缝合起来的：

```bash
# 步骤 1：仅将 C 源码编译为目标文件 main61.o（不链接）
gcc -O0 -g -c main61.c -o main61.o

# 步骤 2：仅将汇编源码汇编为目标文件 first_asm.o（不链接）
gcc -g -c first_asm.s -o first_asm.o

# 步骤 3：链接两个目标文件生成可执行程序 lab61 并运行
gcc -g main61.o first_asm.o -o lab61
./lab61
```

实测运行输出：
```text
add_and_scale(10, 5) = 60 (0x3c)
```

接着用 `nm` 透视两个目标文件的符号表，亲眼验证前文 Mermaid 图中的“符号拼图”机制：
```bash
nm main61.o
nm first_asm.o
```

实测输出：
```text
=== nm main61.o ===
                 U add_and_scale    # U = Undefined：main61.o 留下一个“待填补的空洞”
0000000000000000 T main             # T = Text：main 定义在本文件代码段中
                 U printf           # U = Undefined：等待链接器从 libc 中寻找

=== nm first_asm.o ===
0000000000000000 T add_and_scale    # T = Text：手写汇编填上了 main61.o 的空洞！
```

再用 `objdump` 同时以 **Intel 语法** 与 **AT&T 语法** 反汇编 `first_asm.o`，亲眼核对第 60 课学过的 `REX.W` 机器码编码：
```bash
objdump -d -M intel first_asm.o
objdump -d first_asm.o
```

实测输出：
```text
=== objdump -d -M intel first_asm.o ===
0000000000000000 <add_and_scale>:
   0:   48 89 f8                mov    rax,rdi     # 48=REX.W(64位), 89=MOV r/m64,r64, f8=ModR/M(reg=rdi,rm=rax)
   3:   48 01 f0                add    rax,rsi     # 48=REX.W, 01=ADD r/m64,r64, f0=ModR/M(reg=rsi,rm=rax)
   6:   48 c1 e0 02             shl    rax,0x2     # 48=REX.W, c1 /4 ib=SHL r/m64,imm8, e0=11_100_000(/4,rax), 02=imm8
   a:   c3                      ret                # c3=Near Return

=== objdump -d first_asm.o (默认 AT&T 语法对照) ===
0000000000000000 <add_and_scale>:
   0:   48 89 f8                mov    %rdi,%rax   # 注意操作数方向与 Intel 完全相反！
   3:   48 01 f0                add    %rsi,%rax
   6:   48 c1 e0 02             shl    $0x2,%rax   # 立即数前缀 $
   a:   c3                      ret
```

### 4. GDB 单步执行：亲眼捕捉寄存器、栈对齐与标志位变化

最后用 GDB 在 `add_and_scale` 入口下断点，一条一条指令单步（`si`），把 `RIP`、`RSP`、`[RSP]`、`RAX` 和 `EFLAGS` 全部摊开检验：

```bash
gdb -batch \
  -ex "set disassembly-flavor intel" \
  -ex "b add_and_scale" \
  -ex "run" \
  -ex "x/4i \$rip" \
  -ex "printf \"[Entry]  RIP=0x%lx RSP=0x%lx [RSP]=0x%lx RDI=%ld RSI=%ld RAX=0x%lx\n\", \$rip, \$rsp, *(long*)\$rsp, \$rdi, \$rsi, \$rax" \
  -ex "info registers eflags" \
  -ex "si" \
  -ex "printf \"[Step 1] RIP=0x%lx RAX=%ld (0x%lx)\n\", \$rip, \$rax, \$rax" \
  -ex "si" \
  -ex "printf \"[Step 2] RIP=0x%lx RAX=%ld (0x%lx)\n\", \$rip, \$rax, \$rax" \
  -ex "info registers eflags" \
  -ex "si" \
  -ex "printf \"[Step 3] RIP=0x%lx RAX=%ld (0x%lx)\n\", \$rip, \$rax, \$rax" \
  -ex "info registers eflags" \
  ./lab61
```

实测单步输出（关键观察点已加注）：
```text
Breakpoint 1, add_and_scale () at first_asm.s:12
=> 0x55555555519d <add_and_scale>:    mov    rax,rdi
   0x5555555551a0 <add_and_scale+3>:  add    rax,rsi
   0x5555555551a3 <add_and_scale+6>:  shl    rax,0x2
   0x5555555551a7 <add_and_scale+10>: ret

[Entry]  RIP=0x55555555519d RSP=0x7fffffffd418 [RSP]=0x555555555168 RDI=10 RSI=5 RAX=0xa
eflags         0x202               [ IF ]
# 观察 1：RSP = 0x7fffffffd418，末位为 8（RSP % 16 == 8），说明 CALL 前严格 16 字节对齐，
#         [RSP] 中正是 main 中紧跟 call 指令之后的返回地址 0x555555555168！

[Step 1] RIP=0x5555555551a0 RAX=10 (0xa)
# 观察 2：执行 mov rax, rdi 后，RAX = 10；MOV 不修改任何标志位。

[Step 2] RIP=0x5555555551a3 RAX=15 (0xf)
eflags         0x206               [ PF IF ]
# 观察 3：执行 add rax, rsi 后，RAX = 15 (0x0f = 0b00001111)，低 8 位有 4 个 1（偶数），
#         故奇偶标志 PF=1；无进位无溢出不为零非负，故 CF=0, OF=0, ZF=0, SF=0。

[Step 3] RIP=0x5555555551a7 RAX=60 (0x3c)
eflags         0x216               [ PF AF IF ]
# 观察 4：执行 shl rax, 2 后，RAX = 60 (0x3c = 0b00111100，4 个 1 -> PF=1)。
#         注意 AF=1！呼应第 60 课 Intel SDM：SHL 指令中 AF 标志位属于 Undefined（未定义），
#         硬件执行移位时顺手置位了 AF，绝不能在业务逻辑里依赖 SHL 后的 AF！
```

> [!WARNING]
> **新手写汇编最容易踩中的 4 大“静默杀手”深坑**
> 1. **在 Windows x64 汇编中随意改写 `RDI` 或 `RSI`**：如果你习惯了 Linux 汇编，直接拿 `RDI`/`RSI` 当临时寄存器或跑 `REP MOVSB`/`REP STOSB` 却没在函数开头 `push rdi; push rsi`、结尾 `pop rsi; pop rdi`，函数当时看起来算对了，但返回到 `main` 后调用者保存在 `RDI`/`RSI` 里的指针已经被你毁掉，程序会在几行之后离奇崩溃！
> 2. **把 C 调用文件改名为 `.cpp` 却忘加 `extern "C"`**：C++ 编译器会对函数名做 Name Mangling（名称修饰），导致链接器去 `.obj`/`.o` 里寻找 `?add_and_scale@@YA_J_J0@Z` 或 `_Z13add_and_scalell`，而你的汇编只导出了原始符号 `add_and_scale`，直接触发 `unresolved external symbol` / `undefined reference` 链接错误！解决办法：在 C++ 源码中一律写 `extern "C" int64_t add_and_scale(int64_t a, int64_t b);`。
> 3. **Linux 汇编漏写 `.section .note.GNU-stack,"",@progbits`**：现代 GNU `ld` 链接器看到没有该元数据节的 `.o` 文件时，会弹出警告 `missing .note.GNU-stack section implies executable stack`，甚至把整个程序的栈降级成可执行（关闭 NX/DEP 保护）！养成写 `.s` 必加该行的专业习惯。
> 4. **忘记 `RET` 导致“控制流跌落（Fall-through）”**：汇编函数没有 C 语言的大括号自动插 `ret`！一旦漏写 `ret`，CPU 会忠实地把代码段后面紧挨着的下一段函数字节甚至填充用的 `0xCC` (`INT3`) 当作你的指令继续往下跑，瞬间触发非法指令或断点异常！

---

> [!TIP]
> **逆向视角衔接（用 `objdump` 和 `nm` 思维读懂闭源二进制的“边界”）**
> 当你将来拿到一个不带源码的大型 ELF 或 PE 二进制，用 `nm -D`、`readelf -s` 或 IDA 的 Exports/Imports 窗口查看符号时，看到的正是今天实验里亲手制造出来的 `T`（已定义代码符号）与 `U`（待外部解析符号）。从第 62 课开始，我们将进入 OST2 Arch1001 的核心演示环境——**Visual Studio 64 位工程中的 MASM (`ml64`) 实战**，把今天画出的工具链蓝图真正在 Windows IDE 里完整落地！

---

## 课后动手小练习

### 练习 1：跨 ABI 移植与 Bug 排查——拯救一段崩溃的 Windows x64 汇编

某位刚学完 Linux 汇编的同学，想把一段计算 `a * 2 + b` 的汇编移植到 **Windows x64（MASM `ml64`）** 给 C 程序调用，写出了下面这段有 **3 处严重隐患/错误** 的代码：

```asm
; 期望原型：int64_t double_plus(int64_t a, int64_t b)
.code
double_plus PROC
    mov rdi, rcx
    add rdi, rdi
    mov eax, edx
    add rax, rdi
    ret
double_plus ENDP
```

请逐一揪出这 **3 处问题**（语法缺失、ABI 违约与数据截断风险），并写出完全安全、符合 Windows x64 ABI 的修复版本！

<details><summary>点击查看参考答案与解析</summary>

这段短短 8 行的 MASM 代码埋了 3 个极具代表性的初学者地雷：

1. **违背 Windows x64 ABI——破坏非易失寄存器 `RDI`**：
   - 在 Windows x64 ABI 中，**`RDI` 属于 Non-Volatile（非易失/被调用者保存）寄存器**！函数直接执行 `mov rdi, rcx` 覆盖了调用者的 `RDI` 却没有用 `push rdi` / `pop rdi` 保护现场，返回后极易导致调用者崩溃或数据错乱。
   - **修复**：叶子函数做临时计算应优先使用易失寄存器（`RAX`、`RCX`、`RDX`、`R8–R11`），完全没必要碰 `RDI`。
2. **32 位写入截断 64 位参数 `b`（高 32 位被清零！）**：
   - 函数声明参数 `b` 是 64 位 `int64_t`，放在 64 位寄存器 `RDX` 中；但代码写了 `mov eax, edx`！
   - 根据 x86-64 架构铁律，写入 32 位寄存器 `EAX` 会**自动清零 `RAX` 的高 32 位**。如果调用者传入 `b = 0x00000001_00000005` 或负数 `b = -1 (0xFFFFFFFF_FFFFFFFF)`，执行 `mov eax, edx` 后 `RAX` 会变成错误的 `0x00000000_00000005` 或 `0x00000000_FFFFFFFF`（正的 4294967295！）。
   - **修复**：必须使用完整的 64 位操作 `mov rax, rdx`（或直接用 `lea rax, [rcx*2 + rdx]` 一条指令搞定！）。
3. **缺少 MASM 文件结尾伪指令 `END`**：
   - 如果这是整个 `.asm` 文件的全部内容，漏掉最后的 `END` 伪指令会导致 `ml64.exe` 直接报错 `error A2088: END directive required at end of file`。

**完全安全且高效的修复版本（Windows x64 MASM）**：
```asm
.code
double_plus PROC
    ; RCX = a, RDX = b；仅使用易失寄存器 RAX，完美遵守 Windows x64 ABI
    lea rax, [rdx + rcx*2]      ; 一条指令精确完成 64 位计算 rax = b + a * 2
    ret
double_plus ENDP
END
```
*(或者分两步写：`mov rax, rcx` -> `add rax, rax` -> `add rax, rdx` -> `ret`，同样安全且完全不触碰任何非易失寄存器。)*

</details>

---

### 练习 2：链接器排障实战——为什么改成 `.cpp` 后突然链接失败？

你在 Visual Studio 或 GCC 里把原本编译通过的 `main61.c` 仅仅重命名为 `main61.cpp`（其他代码一行未改），重新编译后链接器立刻报错：
- **Visual Studio (`link.exe`)**：`error LNK2019: unresolved external symbol "long long __cdecl add_and_scale(long long,long long)" (?add_and_scale@@YA_J_J0@Z) referenced in function main`
- **Linux (`g++`)**：`undefined reference to 'add_and_scale(long, long)'`（用 `nm` 看 `main61.o` 会发现请求的是 `U _Z13add_and_scalell`）

请解释背后的根本原因，并给出正确的修复代码。

<details><summary>点击查看参考答案与解析</summary>

- **根本原因：C++ 的名称修饰（Name Mangling）机制**。
  - C 语言不支持函数重载，所以 C 编译器把 `add_and_scale` 在目标文件里直接记作原始符号名 `add_and_scale`（注：64 位 Windows MSVC 与 64 位 Linux ELF **均不加前导下划线**；历史上的 32 位 Windows `_cdecl` 才会加一个 `_`）。
  - C++ 支持函数重载（允许同时存在 `add_and_scale(int, int)` 和 `add_and_scale(int64_t, int64_t)`），为了在目标文件里区分不同签名，C++ 编译器把参数类型与返回值类型编码进了符号名中：MSVC 改写成 `?add_and_scale@@YA_J_J0@Z`，GCC/Itanium ABI 改写成 `_Z13add_and_scalell`。
  - 然而我们的手写汇编文件导出的仍然是朴素的 `add_and_scale`，链接器按字面名字匹配不到，就抛出了未解析外部符号错误。
- **正确修复方案**：在 `.cpp` 文件中用 `extern "C"` 告诉 C++ 编译器“按 C 语言规则保持原始未修饰符号名”：
  ```cpp
  #include <cstdint>

  extern "C" int64_t add_and_scale(int64_t a, int64_t b);
  ```
  如果头文件需要同时被 `.c` 和 `.cpp` 包含，工业界标准写法是加宏保护：
  ```c
  #ifdef __cplusplus
  extern "C" {
  #endif

  int64_t add_and_scale(int64_t a, int64_t b);

  #ifdef __cplusplus
  }
  #endif
  ```

</details>

---

### 练习 3：搭建你的“最小指令实验室”——手写 3 行汇编同时点亮 `CF`、`OF` 与 `ZF`！

利用本课学到的“以写促读”方法，设计一个极简汇编函数 `uint32_t test_overflow(void)`，仅使用 `MOV` 和一条 32 位 `ADD` 指令，在执行完 `ADD` 的瞬间**同时把 `CF=1`（无符号进位）、`OF=1`（有符号溢出）和 `ZF=1`（结果为零）三个标志位全部点亮**！请写出思路、完整汇编代码与预期 `RAX`/`EFLAGS` 结果（推荐亲自在 Linux GCC+GDB 或下一课的 Visual Studio 里单步验证）。

<details><summary>点击查看参考答案与解析</summary>

1. **数学推导**：
   - 想让 32 位加法 `A + B` 同时满足 `ZF=1`（低 32 位结果全为 `0`）和 `CF=1`（第 31 位产生向第 32 位的进位），则必须有 `A + B = 0x1_00000000`；
   - 想同时满足 `OF=1`（有符号溢出），需要**两个同号数相加结果符号翻转**：把两个最小 32 位有符号负数 **`0x80000000`（即 `-2147483648`）** 相加！
   - 验证：`0x80000000 + 0x80000000 = 0x1_00000000`：
     - 截断为 32 位结果是 **`0x00000000`** → **`ZF = 1`**（结果为零），`SF = 0`（最高位为 0），`PF = 1`（低 8 位 0 个 1，偶数个）；
     - 最高位产生了进位 → **`CF = 1`**；
     - 两个负数（符号位都是 1）相加得到了非负数（符号位变为 0），有符号溢出 → **`OF = 1`**！
2. **Linux GAS Intel 语法实测源码 (`flags_test.s`)**：
   ```asm
   .intel_syntax noprefix
   .text
   .globl test_overflow
   .type test_overflow, @function
   test_overflow:
       mov eax, 0x80000000   # EAX = 0x80000000 (-2147483648)，高 32 位自动清零
       add eax, 0x80000000   # EAX = 0x00000000，同时触发 CF=1, OF=1, ZF=1, PF=1, SF=0
       ret
   .section .note.GNU-stack,"",@progbits
   ```
   *(若在 Windows MASM `ml64` 中，只需将 `0x80000000` 改为 `80000000h`，并套用 `.code` / `test_overflow PROC` ... `ENDP` / `END` 骨架。)*
3. **GDB 单步实测印证**：
   执行完 `add eax, 0x80000000` 后，GDB 实测输出：
   ```text
   RAX=0x0000000000000000
   eflags         0xa47               [ CF PF ZF IF OF ]
   ```
   其中 `0xa47` 的二进制展开中：第 0 位 `CF=1`、第 2 位 `PF=1`、第 6 位 `ZF=1`、第 9 位 `IF=1`、第 11 位 `OF=1`，与手工推导分毫不差！这就是“写汇编做最小实验室”的威力。

</details>

<!-- NEXT_STEP_NAV_START -->
---

> ⬅️ 上一课：[授人以渔——手把手精读 Intel 软件开发者手册（Read The Fun (In…](./60-read-the-fun-intel-software-development-manual-architectur.md) ｜ 📖 [本课目录](./README.md) ｜ ➡️ 下一课：[在 Visual Studio 中编写 x64 汇编（上）](./62-writing-assembly-in-visual-studio-part-1-architecture-1001.md)
