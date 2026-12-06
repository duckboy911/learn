# 第 63 课：在 Visual Studio 中手写 x86-64 汇编（中）——MASM 外部函数、ABI 传参、双向互调与调试器实操（Writing Assembly: In Visual Studio Part 2 - Architecture 1001: x86-64 Assembly）

> 📍 **当前位置**：[首页](../../README.md) › [🧭 通关向导](../../LEARNING-PATH.md) › [阶段 2](../README.md) › [2.1 x86-64 汇编主课（OST2 Arch1001）](./README.md) › 第 63 / 69 课

> | 项目 | 内容 |
> | :--- | :--- |
> | **所属阶段** | [阶段 2：汇编入门（x86-64 主线 & ARM 选修）](../README.md) |
> | **所属课程** | [2.1 x86-64 汇编主课 — OST2 Architecture 1001](./README.md)（第 63 / 69 课） |
> | **原视频 / 课程直达** | [YouTube 第 63 课原视频](https://www.youtube.com/watch?v=8BuVHnr96sU&list=PLUFkSN0XLZ-m9B0DhHjkXd8foIMuZO1Gd&index=63) ｜ [OST2 官网免费课程页（无广告+测验）](https://ost2.fyi/Arch1001) |
> | **时长 / 章节范围** | `2:45`（在 Visual Studio 中通过 MASM `ml64.exe` 编写独立 `.asm` 外部函数、C 与汇编双向互调、Windows x64 vs System V ABI 栈帧对齐与调试器反汇编单步实操） |
> | **前置知识** | 第 22–27 课（函数调用约定与 Shadow Space）、第 60 课（Intel SDM 查表法）、第 61–62 课（Writing Assembly Intro 与 Visual Studio Part 1 环境启用） |
> | **资料溯源与严谨度标注** | 基于本集原视频元数据与对应核心逆向技术原理编写，原样本逐帧细节与偏移请对照原视频；本文 Windows Visual Studio / MASM（`ml64.exe`）工程配置与汇编代码严格对照 Microsoft x64 ABI 与 MASM 官方文档编写，Linux 等价对照实验源码、机器码反汇编与 GDB 单步寄存器/栈帧快照均在 Linux x86-64（GCC 13.3 + GNU Binutils 2.42 + GDB 15）环境下本地实测采集。 |

## 本节学习目标

完成本课学习与实操复现后，你应当能够独立做到以下 5 点：

1. **打通 Visual Studio 混合工程的构建流水线**：清楚 `.c` 文件（由 `cl.exe` 编译）与 `.asm` 文件（由 MASM 64 位汇编器 `ml64.exe` 汇编）如何各自生成 COFF 目标文件（`.obj`），并最终由链接器 `link.exe` 通过符号表解析合并为单一可执行文件。
2. **熟练掌握 64 位 MASM（`ml64.exe`）核心伪指令与语法规范**：准确运用 `.DATA`、`.CODE`、`PUBLIC`、`EXTERN ...:PROC`、`PROC` / `ENDP` 与 `END`，并能明确区分 64 位 `ml64.exe` 与 32 位旧式 `ml.exe` 的语法差异。
3. **精准编写符合 ABI 规范的“C ↔ 汇编”双向互调函数**：既能让 C 代码向汇编函数传递超过寄存器上限的多参数（同时涵盖寄存器传参与栈上传参），也能在手写汇编中正确保存非易失寄存器、满足 16 字节栈对齐并安全反向调用 C 函数（如 `printf` 或自定义回调）。
4. **彻底区分 Windows x64 与 System V AMD64 两种调用约定的手写落差**：能够对照栈帧图，一眼算出第 5–7 个参数在两种 ABI 下的精确 `[RBP + offset]` 偏移，以及为何 Windows x64 必须在每次 `CALL` 前预留 32 字节 Shadow Space。
5. **用调试器反汇编视图验证并排查典型链接/运行期崩溃**：在 Visual Studio（Disassembly / Registers / Memory 窗口）或 Linux GDB 中逐条单步跟踪手写汇编，快速定位 `LNK2019` 符号修饰错配、非易失寄存器遭破坏与 `MOVAPS` 未对齐崩溃三大经典坑点。

## 核心英文术语对照表

| 英文术语 | 中文含义 | 本课核心理解 |
| :--- | :--- | :--- |
| **MASM (`ml64.exe`)** | 微软 64 位宏汇编器 | Visual Studio 内置的 x86-64 独立汇编器，接替 MSVC x64 中已移除的 `__asm` 内联汇编，使用 Intel 语法 |
| **Build Customizations** | 生成自定义规则 | Visual Studio 项目右键菜单中的关键开关，勾选 `masm (.targets, .props)` 后 MSBuild 才会用 `ml64.exe` 编译 `.asm` 文件 |
| **COFF Object File (`.obj`)** | 通用目标文件格式 | Windows 上 `cl.exe` 与 `ml64.exe` 共同产出的中间二进制文件，包含机器码节区、重定位项与未解析符号表 |
| **`PROC` / `ENDP`** | 过程定义起止伪指令 | MASM 中划定一个汇编函数边界的成对伪指令，与 `PUBLIC` 配合向链接器导出函数入口符号 |
| **`EXTERN <sym>:PROC`** | 外部函数符号声明 | 在 MASM `.asm` 文件中声明某个函数（如 C 函数 `c_helper` 或 `printf`）定义在别的 `.obj` / 库中，交由链接器解析 |
| **Name Mangling (Decoration)** | C++ 名称修饰（改编） | C++ 编译器为支持函数重载会把函数名改写成带参数类型的怪异符号（如 `_Z8asm_mix7ll`），混合 `.cpp` 与 `.asm` 必须用 `extern "C"` 关闭它 |
| **Shadow Space (Home Space)** | 影子空间（主空间） | Windows x64 ABI 强制要求：调用者在执行 `CALL` 前必须在栈顶预留 32 字节（`0x20`）空白槽位，供被调函数按需转存 `RCX/RDX/R8/R9` |
| **Volatile Register** | 易失寄存器（调用者保存） | 函数调用过程中可随意改写的寄存器（Windows x64：`RAX, RCX, RDX, R8–R11`）；若想跨 `CALL` 保留值，必须自己保存 |
| **Non-Volatile Register** | 非易失寄存器（被调者保存） | 函数返回前必须原样恢复的寄存器（如 `RBX, RBP, R12–R15`，Windows 还包括 `RDI, RSI`），手写汇编用到必须 `PUSH`/`POP` 成对保护 |
| **16-Byte Stack Alignment** | 16 字节栈对齐 | x86-64 双平台铁律：执行 `CALL` 指令前瞬间 `RSP % 16 == 0`，故进入被调函数第一条指令时 `RSP % 16 == 8` |
| **Disassembly View** | 反汇编视图 | Visual Studio 调试时按 `Alt+8` 调出的实时窗口，可直接把 `.c` 源码与 `.asm` 手写指令对应的真实机器码和地址并排对照 |
| **Unwind Metadata (`.pdata`)** | 栈展开元数据 | Windows x64 用于结构化异常处理（SEH）与调试器回溯调用栈的表格，可用 `ml64` 的 `PROC FRAME` / `.PUSHREG` 等伪指令生成 |

---

## 一、从“能编过”到“真会写”：Visual Studio MASM 混合工程全景

在上一课（第 62 课 *Writing Assembly: In Visual Studio Part 1*）中，我们已经认识了 MSVC x64 取消 `__asm` 内联汇编的历史背景，并在 Visual Studio 里迈出了第一步：打开项目的 **Build Customizations（生成自定义）** 勾选 `masm`，新建 `.asm` 文件并确认其 **Item Type（项类型）** 为 `Microsoft Macro Assembler`。

但很多初学者刚在 Part 1 跑通一个只会 `mov eax, 42; ret` 的极简汇编函数后，到了真正自己写多参数函数、调 C 库函数或传数组指针时，立刻会被三连击拦住：
1. **编译/链接失败**：为什么把 C 源文件后缀从 `.c` 改成 `.cpp` 后，链接器突然狂报 `LNK2019: unresolved external symbol`？
2. **参数读错位置**：明明传了 7 个参数，第 5 个参数为什么在 `[RSP + 0x28]` 而不是 `[RSP + 0x08]`？
3. **调 `printf` 当场崩溃**：逻辑明明没错，为什么一在汇编里 `call printf` 程序就在 `movaps` 处抛出访问冲突 `0xC0000005`？

第 63 课（Part 2）的核心任务，就是把这套 **Visual Studio C + MASM 混合开发与调试的底层机制** 彻底打通！我们先用一张构建流水线流程图，看清 Visual Studio 按下 `Ctrl+Shift+B`（Build Solution）时背后到底发生了什么：

```mermaid
flowchart LR
    CFile["C 源码文件 main.c"] --> CL["MSVC 编译器 cl.exe"]
    AsmFile["汇编源码文件 my_funcs.asm"] --> ML64["64 位 MASM 汇编器 ml64.exe"]
    CL --> Obj1["目标文件 main.obj (含外部引用 asm_mix7)"]
    ML64 --> Obj2["目标文件 my_funcs.obj (导出符号 asm_mix7, 引用 c_helper)"]
    Obj1 --> Linker["微软链接器 link.exe"]
    Obj2 --> Linker
    CRT["C 运行时库 ucrt.lib / vcruntime.lib"] --> Linker
    Linker --> Exe["可执行文件 demo.exe + 调试符号 demo.pdb"]
    Exe --> Debugger["Visual Studio 调试器 (Alt+8 反汇编 / Alt+5 寄存器 / Alt+6 内存)"]
```

这张图揭示了一个对逆向工程师极其重要的本质：
> **链接器（`link.exe` / `ld`）根本不在乎一段机器码最初是用 C、C++、Rust 还是手写汇编生成的！** 它只认目标文件（`.obj` / `.o`）里的**符号名（Symbol Name）**与**字节序列**。只要你的 `.asm` 文件导出了同名符号，并且手写指令严格遵守目标平台的 **ABI（应用程序二进制接口）**，它就能像原厂 C 函数一样与整个程序无缝融合！

### 64 位 MASM（`ml64.exe`）核心伪指令速查（及与 32 位旧教程避坑对照）

网上搜索 MASM 教程时，超过一半的旧文章写的是 32 位 `ml.exe`（x86）语法。把那些代码直接贴进 Visual Studio x64 工程一定会报错！记住下面这份 **64 位 `ml64.exe` 核心骨架对照表**：

| 伪指令 / 写法 | 64 位 `ml64.exe`（本课标准） | 32 位 `ml.exe`（旧教程，x64 禁止！） | 作用说明 |
| :--- | :--- | :--- | :--- |
| 架构与内存模型声明 | **不需要写！**（`ml64` 固定 64 位平坦模式） | `.386` / `.model flat, stdcall` | 在 `ml64` 里写 `.model flat` 会直接语法报错 `A2008` |
| 代码段与数据段 | `.CODE` / `.DATA` / `.CONST` | `.code` / `.data` | 划定可执行代码节（`.text`）、可读写数据节（`.data`）与只读节（`.rdata`） |
| 导出函数符号 | `PUBLIC my_func` 或直接写 `my_func PROC` | `PUBLIC _my_func`（注意 32 位 `cdecl` 有前导下划线！） | **x64 Windows 不再给 C 符号加前导下划线**！C 里的 `asm_mix7` 在 `.asm` 里就叫 `asm_mix7` |
| 导入外部 C 函数 | `EXTERN c_helper:PROC` | `PROTO` + `INVOKE` | **`ml64` 不支持 `INVOKE` 高级宏！** 所有跨函数调用都必须手写传参 + 栈对齐 + `CALL` |
| 函数起止边界 | `my_func PROC` … `my_func ENDP` | 同左（可选参数列表） | `PROC` 默认将符号设为全局 `PUBLIC`（亦可显式加 `PUBLIC` 增强可读性） |
| 文件结束标记 | `END`（**必须放在文件最后一行**） | `END` 或 `END main` | `ml64` 遇到 `END` 即停止汇编，漏写会报错 `error A2088: END directive required at end of file`（缺少 `ENDP` 等块闭合才会报 `A1010`） |
| 十六进制字面量 | `20h`、`0FFh`（字母开头必加前导 `0`！） | 同左 | MASM 默认后缀 `h` 表示十六进制（而非 C/GAS 的 `0x` 前缀） |

---

## 二、C 与汇编互调的生死线：Windows x64 vs System V AMD64 ABI 全对照

写汇编最容易踩的坑不是指令记错，而是**调用约定（Calling Convention）搞混**！尤其是 OST2 Architecture 1001 课程本身以 **Windows x64（Visual Studio）** 为主线，而很多同学平时同时在 **Linux x86-64（GCC / GDB / CTF 环境）** 上做实验。如果你把 Linux 的 `RDI/RSI` 传参习惯带进 Visual Studio，或者在 Windows 下忘了开 32 字节 Shadow Space，程序轻则算错数、重则直接段错误崩溃。

### 1. 双平台 x86-64 ABI 实战对照表

| 规范维度 | Windows x64 ABI（Visual Studio / `ml64.exe`） | System V AMD64 ABI（Linux / macOS / GCC / GAS） |
| :--- | :--- | :--- |
| **整型/指针参数寄存器** | 前 **4** 个：`RCX`、`RDX`、`R8`、`R9` | 前 **6** 个：`RDI`、`RSI`、`RDX`、`RCX`、`R8`、`R9` |
| **浮点参数寄存器** | `XMM0`–`XMM3`（与整型共享前 4 个位置编号！） | `XMM0`–`XMM7`（与整型独立编号） |
| **超出上限的栈参数** | 第 **5** 参数起压栈，从右向左入栈 | 第 **7** 参数起压栈，从右向左入栈 |
| **Shadow Space（影子空间）** | **强制要求！** 调用者在 `CALL` 前必须预留 **32 字节（`0x20`）** | **不存在（0 字节）**（另有叶子函数专属的栈底向下 128 字节 Red Zone） |
| **第 1 个栈参数位置（进入函数瞬间）** | **`[RSP + 0x28]`**（8 字节返回地址 + 32 字节 Shadow Space） | **`[RSP + 0x08]`**（仅跨过 8 字节返回地址） |
| **返回值寄存器** | 整型/指针：`RAX`；浮点：`XMM0` | 整型/指针：`RAX`（128 位用 `RDX:RAX`）；浮点：`XMM0` |
| **易失寄存器（调用者保存）** | `RAX, RCX, RDX, R8, R9, R10, R11`（共 7 个通用寄存器） | `RAX, RCX, RDX, RSI, RDI, R8, R9, R10, R11`（共 9 个通用寄存器） |
| **非易失寄存器（被调者必须保存！）** | `RBX, RBP, RDI, RSI, RSP, R12, R13, R14, R15`（**注意：`RDI`/`RSI` 在 Windows 下是非易失的！**） | `RBX, RBP, RSP, R12, R13, R14, R15`（**注意：`RDI`/`RSI` 在 Linux 下是易失的！**） |
| **栈对齐要求** | `CALL` 执行前瞬间 **`RSP % 16 == 0`**（进入被调函数时 `RSP % 16 == 8`） | `CALL` 执行前瞬间 **`RSP % 16 == 0`**（进入被调函数时 `RSP % 16 == 8`） |

> [!WARNING]
> **跨平台手写汇编头号“隐形杀手”：`RDI` 与 `RSI` 的易失性差异！**
> 看看上表倒数第二行！在 Linux 下，`RDI` 和 `RSI` 是第 1、第 2 个参数寄存器，属于**易失寄存器**，你可以随意修改不用还原；但在 **Windows Visual Studio x64** 下，`RDI` 和 `RSI` 属于**非易失寄存器（Callee-Saved）**！如果你在 MASM 里顺手用 `mov rdi, ...` 或 `rep stosb` 却忘了在函数开头 `push rdi`、结尾 `pop rdi`，你的汇编函数返回后，调用它的 C 函数（MSVC 可能正用 `RDI` 存着某个循环指针或对象地址）就会莫名其妙地崩溃在八竿子打不着的几百行之外！

### 2. 一图看穿：传入 7 个参数时，刚进入被调函数瞬间的双平台栈帧对比

为了同时练透**寄存器传参**与**栈上传参**，我们本课设计一个接收 **7 个 64 位整数参数** 的函数：
`int64_t asm_mix7(int64_t a, int64_t b, int64_t c, int64_t d, int64_t e, int64_t f, int64_t g)`

当调用者 `main` 执行完 `call asm_mix7`，CPU 刚刚落到 `asm_mix7` 第一条指令的瞬间，两套平台的寄存器与高→低地址栈内存布局精准对照如下：

```text
  ================ Windows x64 (Visual Studio / MASM) ================     ============= System V AMD64 (Linux / GCC / GAS) =============
  寄存器: RCX=a(10), RDX=b(20), R8=c(30), R9=d(40)                         寄存器: RDI=a(10), RSI=b(20), RDX=c(30),
                                                                                   RCX=d(40), R8=e(50),  R9=f(60)
  高地址 (High Address)                                                    高地址 (High Address)
  +-------------------------------------+                                  +-------------------------------------+
  | 第 7 参数 g = 7                     | [RSP + 0x38] (RBP + 0x40)        | (调用者对齐填充 8 字节)             | [RSP + 0x10] (RBP + 0x18)
  +-------------------------------------+                                  +-------------------------------------+
  | 第 6 参数 f = 60                    | [RSP + 0x30] (RBP + 0x38)        | 第 7 参数 g = 7                     | [RSP + 0x08] (RBP + 0x10)
  +-------------------------------------+                                  +=====================================+
  | 第 5 参数 e = 50                    | [RSP + 0x28] (RBP + 0x30)        | 返回地址 ret_addr (8B)              | <-- RSP (RSP % 16 == 8)
  +=====================================+                                  +-------------------------------------+
  | Shadow Space 槽 4 (供 R9 溢出, 8B)  | [RSP + 0x20] (RBP + 0x28)        (注: 无 Shadow Space! 第 7 参数紧贴
  +-------------------------------------+                                   返回地址上方 8 字节处!)
  | Shadow Space 槽 3 (供 R8 溢出, 8B)  | [RSP + 0x18] (RBP + 0x20)
  +-------------------------------------+
  | Shadow Space 槽 2 (供 RDX 溢出, 8B) | [RSP + 0x10] (RBP + 0x18)
  +-------------------------------------+
  | Shadow Space 槽 1 (供 RCX 溢出, 8B) | [RSP + 0x08] (RBP + 0x10)
  +=====================================+
  | 返回地址 ret_addr (8B)              | <-- RSP (RSP % 16 == 8)
  +-------------------------------------+
  低地址 (Low Address)                                                     低地址 (Low Address)

  * 上图中括号内 "(RBP + ...)" 为执行标准序言 `push rbp; mov rbp, rsp` 后，通过稳定帧指针 RBP 寻址的精确偏移！
```

盯着这张对比图看 10 秒钟，你就彻底明白了为什么同样是取第 7 个参数 `g`：
- 在 **Windows MASM** 下，建立 `push rbp; mov rbp, rsp` 后，`g` 位于 **`[rbp + 40h]`**（`8B old_rbp + 8B ret_addr + 32B Shadow Space + 8B e + 8B f = 64 = 0x40`）；
- 在 **Linux GAS** 下，建立 `push rbp; mov rbp, rsp` 后，`g` 位于 **`[rbp + 0x10]`**（`8B old_rbp + 8B ret_addr = 16 = 0x10`）！

---

## 三、核心实操（一）：在 Visual Studio 中用 MASM 实现 C ↔ 汇编双向互调

下面这套完整双文件工程，你可以直接在 Windows 的 Visual Studio（x64 Debug/Release 平台）中新建一个空 C++ 控制台项目、把源文件命名为 `.c` 与 `.asm`（或按第 62 课步骤勾选 `Build Customizations -> masm`）后一键编译运行。

### 1. 逻辑设计（方便心算核对每一步结果）

- `main()` 调用外部汇编函数 `asm_mix7(10, 20, 30, 40, 50, 60, 7)`；
- `asm_mix7` 内部完成 4 件事：
  1. 用**非易失寄存器 `RBX` 和 `R12`** 分别暂存第 1 参数 `a (10)` 与第 7 参数 `g (7)`（考验跨函数调用保存数据且不破坏调用者寄存器）；
  2. 将前 6 个参数求和：`sum = a + b + c + d + e + f = 10 + 20 + 30 + 40 + 50 + 60 = 210`（`0xD2`）；
  3. 严格保持 **16 字节栈对齐** 并开辟 **32 字节 Shadow Space**，**反向调用 C 函数 `c_helper(sum, g)`**（`c_helper` 内部调用 `printf` 打印参数并返回 `x * 3 + y = 210 * 3 + 7 = 637`）；
  4. 把 `c_helper` 返回的 `RAX (637)` 再加上跨调用安全存活下来的 `RBX (10)` 和 `R12 (7)`，最终返回 **`654`（`0x28E`）**！

### 2. C 主程序源码（`main.c`）

```c
#include <stdio.h>
#include <stdint.h>

/*
 * 声明外部汇编函数 asm_mix7（实现位于 my_funcs.asm 中）
 * 注意：如果把本文件改名为 main.cpp（C++ 编译），必须改写为：
 *   extern "C" int64_t asm_mix7(...);
 *   extern "C" int64_t c_helper(int64_t x, int64_t y);
 * 否则 C++ Name Mangling 会导致 LNK2019 链接失败！
 */
extern int64_t asm_mix7(int64_t a, int64_t b, int64_t c,
                        int64_t d, int64_t e, int64_t f, int64_t g);

/* 供手写汇编反向调用的 C 辅助函数（内部含 printf，强依赖 16 字节栈对齐与 Shadow Space） */
int64_t c_helper(int64_t x, int64_t y) {
    printf("[c_helper] received x=%lld (0x%llx), y=%lld (0x%llx)\n",
           (long long)x, (unsigned long long)x,
           (long long)y, (unsigned long long)y);
    return x * 3 + y;
}

int main(void) {
    int64_t res = asm_mix7(10, 20, 30, 40, 50, 60, 7);
    printf("[main]     asm_mix7(10,20,30,40,50,60,7) = %lld (0x%llx)\n",
           (long long)res, (unsigned long long)res);
    return 0;
}
```

### 3. Windows x64 MASM 汇编源码（`my_funcs.asm`，Intel 语法）

请逐行对照下面代码中的寄存器变化、栈指针对齐（`RSP % 16`）与 Windows x64 偏移注释：

```asm
; =============================================================================
; 文件: my_funcs.asm  (适用于 Visual Studio x64 + MASM ml64.exe)
; 语法: Intel 语法 (DEST, SRC)
; =============================================================================

EXTERN c_helper:PROC            ; 声明外部 C 函数符号（位于 main.obj 中）

.CODE                           ; 进入可执行代码段 (.text)

; -----------------------------------------------------------------------------
; int64_t asm_mix7(a, b, c, d, e, f, g)
; Windows x64 ABI 入口约定:
;   RCX = a (10), RDX = b (20), R8 = c (30), R9 = d (40)
;   [RSP + 28h] = e (50), [RSP + 30h] = f (60), [RSP + 38h] = g (7)
;   进入瞬间: RSP % 16 == 8
; -----------------------------------------------------------------------------
PUBLIC asm_mix7                 ; 显式导出符号供链接器解析
asm_mix7 PROC
    ; --- [1] 函数序言 (Prologue)：建立栈帧 + 保存非易失寄存器 + 分配 Shadow Space ---
    push rbp                    ; 保存调用者 RBP (RSP -= 8 -> RSP % 16 == 0)
    mov  rbp, rsp               ; 固定帧指针 RBP:
                                ;   [rbp+00h] = old_rbp
                                ;   [rbp+08h] = ret_addr (返回 main)
                                ;   [rbp+10h..2Fh] = 调用者提供的 32B Shadow Space
                                ;   [rbp+30h] = 第 5 参数 e (50)
                                ;   [rbp+38h] = 第 6 参数 f (60)
                                ;   [rbp+40h] = 第 7 参数 g (7)

    push rbx                    ; 保存非易失寄存器 RBX (RSP -= 8 -> RSP % 16 == 8)
    push r12                    ; 保存非易失寄存器 R12 (RSP -= 8 -> RSP % 16 == 0)
    sub  rsp, 20h               ; 为调用 c_helper 开辟 32 字节 Shadow Space!
                                ; 0x20 是 16 的倍数 -> 此时 RSP % 16 == 0 (完美对齐!)

    ; --- [2] 暂存需跨 CALL 保留的值，并累加前 6 个参数 ---
    mov  rbx, rcx               ; 用非易失寄存器 RBX 保存参数 a (10)
    mov  r12, qword ptr [rbp + 40h]  ; 从栈帧读取第 7 参数 g (7) 存入非易失寄存器 R12

    mov  rax, rcx               ; rax = a (10)
    add  rax, rdx               ; rax += b (30)
    add  rax, r8                ; rax += c (60)
    add  rax, r9                ; rax += d (100)
    add  rax, qword ptr [rbp + 30h]  ; rax += e (150)
    add  rax, qword ptr [rbp + 38h]  ; rax += f (210 = 0xD2)

    ; --- [3] 反向调用 C 函数 c_helper(sum, g) ---
    ; Windows x64 ABI: 前两个整型参数放 RCX、RDX
    mov  rcx, rax               ; 第 1 参数 x = sum (210)
    mov  rdx, r12               ; 第 2 参数 y = g   (7)
    call c_helper               ; 安全调用! 栈已 16 字节对齐且 [RSP+00h..1Fh] 为 32B Shadow Space
                                ; 返回后: RAX = 210 * 3 + 7 = 637 (0x27D)
                                ; 易失寄存器 RCX/RDX/R8-R11 可能已被改写，但 RBX/R12 保证完好!

    ; --- [4] 汇总结果并执行函数尾声 (Epilogue) ---
    add  rax, rbx               ; rax += a (637 + 10 = 647)
    add  rax, r12               ; rax += g (647 + 7  = 654 = 0x28E)

    add  rsp, 20h               ; 回收为 c_helper 分配的 32 字节 Shadow Space
    pop  r12                    ; 按与 push 严格相反的顺序恢复 R12
    pop  rbx                    ; 恢复 RBX
    pop  rbp                    ; 恢复调用者 RBP
    ret                         ; 弹出返回地址回到 main，返回值在 RAX (654)
asm_mix7 ENDP

END                             ; MASM 必需的文件结束伪指令
```

### 4. 执行 `call c_helper` 前夕的 Windows x64 完整栈帧剖析图

为了把“为什么要 `sub rsp, 20h` 而不是 `28h`”彻底讲死，我们画出序言执行完毕、`call c_helper` 即将触发那一瞬间的完整栈内存：

```text
  高地址 (High Address)
  +--------------------------------------------+
  | 第 7 参数 g = 0x0000000000000007           | [RBP + 0x40]  (调用者 main 压入)
  +--------------------------------------------+
  | 第 6 参数 f = 0x000000000000003C (60)      | [RBP + 0x38]  (调用者 main 压入)
  +--------------------------------------------+
  | 第 5 参数 e = 0x0000000000000032 (50)      | [RBP + 0x30]  (调用者 main 压入)
  +--------------------------------------------+
  | main 为 asm_mix7 预留的 32B Shadow Space   | [RBP + 0x10 .. RBP + 0x2F]
  +--------------------------------------------+
  | 返回地址 (指向 main 中 call 后的下条指令)  | [RBP + 0x08]
  +============================================+
  | 保存的旧 RBP (old_rbp)                     | <-- RBP  (RBP % 16 == 0)
  +--------------------------------------------+
  | 保存的旧 RBX (非易失寄存器)                | [RBP - 0x08]
  +--------------------------------------------+
  | 保存的旧 R12 (非易失寄存器)                | [RBP - 0x10]  (此时对齐: (RBP-0x10)%16 == 0)
  +--------------------------------------------+
  | asm_mix7 为 c_helper 预留的 32B Shadow     | [RBP - 0x30 .. RBP - 0x11]
  | Space (供 c_helper 内部转存 RCX/RDX 用)    | <-- RSP = RBP - 0x30 (RSP % 16 == 0!)
  +--------------------------------------------+
  低地址 (Low Address)
```

> **数学心算速查口诀（适用于所有 x86-64 函数）**：
> - 进入函数时 `RSP % 16 == 8`；
> - 若序言中 `push` 了 **奇数个** 8 字节寄存器（如本例 `push rbp` + `push rbx` + `push r12` 共 **3 个**，合计 24 字节），则 `RSP % 16` 已经变为 **`0`**，只需 `sub rsp, 20h`（32 字节，16 的整数倍）；
> - 若序言中 `push` 了 **偶数个** 8 字节寄存器（例如只写 `push rbx; push r12` 共 **2 个**，不压 `rbp`，合计 16 字节），则 `RSP % 16` 仍是 **`8`**，此时必须 `sub rsp, 28h`（**40 字节 = 32B Shadow Space + 8B 对齐填充**），才能让 `CALL` 前的 `RSP % 16 == 0`！这也是你在反汇编 Windows 二进制文件时满屏见到 **`sub rsp, 28h`** 的根本原因！

### 5. 在 Visual Studio 调试器中单步验收的标准步骤

在 Visual Studio（x64 Debug 模式）编译通过后，按照以下 5 步进行调试器验收（这正是 OST2 课程训练的核心动手肌肉记忆）：

1. **在 `main.c` 的 `asm_mix7(...)` 调用行按 `F9` 下断点**，然后按 `F5`（Start Debugging）启动调试；
2. **调出三大底层观察窗**（需处于暂停调试状态）：
   - `Debug -> Windows -> Disassembly`（快捷键 **`Alt + 8`**）：开启右键菜单里的 **Show Code Bytes（显示机器码字节）** 与 **Show Address（显示内存地址）**；
   - `Debug -> Windows -> Registers`（快捷键 **`Alt + 5`**）：右键勾选 **Flags**（显示 `ZF/SF/CF/OF` 标志位）；
   - `Debug -> Windows -> Memory -> Memory 1`（快捷键 **`Alt + 6`**）：在地址栏直接输入 **`rsp`** 并右键设为 **8-byte Integer**（64 位十六进制视图），即可像看 X 光片一样盯住栈顶！
3. **按 `F11`（Step Into）单步步入 `asm_mix7`**：
   - 在 Debug 模式下，MSVC 开启了增量链接（Incremental Linking），第一次 `F11` 可能会先跳到一条 `jmp asm_mix7` 跳转桩（ILT Thunk），**再按一次 `F11`** 就会精确落到 `my_funcs.asm` 的 `push rbp`！
4. **验证入口参数与栈布局**：
   - 看 Registers 窗口：`RCX = 0xA`、`RDX = 0x14`、`R8 = 0x1E`、`R9 = 0x28`；
   - 看 Memory 1 窗口（地址 `rsp`）：第 1 个 8 字节是返回地址，紧跟 4 个 8 字节 Shadow Space 槽，第 6/7/8 个 8 字节依次是 `0x32 (50)`、`0x3C (60)`、`0x07 (7)`！
5. **按 `F10`（Step Over）或 `F11` 逐条执行**：亲眼观察 `sub rsp, 20h` 后 `RSP` 末位十六进制数字变成 **`0`**（16 字节对齐），步过 `call c_helper` 后 `RAX` 变为 `0x27D (637)`，而 `RBX (0xA)` 与 `R12 (0x7)` 纹丝未动，最终 `ret` 返回 `0x28E (654)`！

> [!TIP]
> **逆向视角衔接（工业级进阶：`PROC FRAME` 与 Windows 异常展开表）**
> 在上面教学版的 `my_funcs.asm` 里，我们用了最简洁的 `asm_mix7 PROC`。但在真实的 Windows 驱动或商业软件（如 OpenSSL 加密汇编模块）里，手写非叶子函数（内部有 `CALL` 的函数）通常写成 `asm_mix7 PROC FRAME`，并在序言中每条栈操作指令后紧跟对应的 `.PUSHREG rbx`、`.ALLOCSTACK 20h`（若有帧指针则加 `.SETFRAME`），最后用 `.ENDPROLOG` 结束序言。这样 `ml64.exe` 会自动在 PE 文件的 `.pdata` / `.xdata` 节写入 **RUNTIME_FUNCTION 展开信息**——不仅能让 C++ 异常和 SEH 安全穿过你的汇编函数，也是 **IDA Pro / Ghidra / x64dbg 识别函数起止边界与栈帧大小的重要依据**！

---

## 四、Linux x86-64 等价本地实测：编译、反汇编与 GDB 单步验收

为了让使用 Linux 环境（或希望亲手对比双平台差异）的自学者能够 100% 动手复现，下面给出与上节逻辑完全一致的 **Linux System V AMD64 版本**，并附上我们在本地真实采集的编译、反汇编（含 Intel / AT&T 双语法对照）与 GDB 15 单步快照。

### 1. Linux GAS 汇编源码（`my_funcs63.s`，使用 `.intel_syntax noprefix`）

C 主程序 `main63.c` 与上节 `main.c` 完全相同（一字不改！），仅把汇编文件适配为 System V AMD64 ABI：

```asm
    .intel_syntax noprefix          # 切换 GNU as 为 Intel 语法 (DEST, SRC，无需 % 前缀)
    .text                           # 等价于 MASM 的 .CODE
    .globl asm_mix7                 # 等价于 MASM 的 PUBLIC asm_mix7
    .extern c_helper                # 等价于 MASM 的 EXTERN c_helper:PROC

# System V AMD64 ABI 入口约定:
#   a=rdi(10), b=rsi(20), c=rdx(30), d=rcx(40), e=r8(50), f=r9(60), g=[rsp+8](7)
#   进入函数第一条指令时: RSP % 16 == 8
asm_mix7:
    push rbp                        # 保存调用者 RBP (RSP -= 8 -> RSP % 16 == 0)
    mov  rbp, rsp                   # [rbp+0]=old_rbp, [rbp+8]=ret_addr, [rbp+16]=g
    push rbx                        # 保存非易失寄存器 RBX (RSP -= 8 -> RSP % 16 == 8)
    push r12                        # 保存非易失寄存器 R12 (RSP -= 8 -> RSP % 16 == 0, 已对齐!)

    mov  rbx, rdi                   # 非易失寄存器 RBX 暂存参数 a (10)
    mov  r12, [rbp + 16]            # 从栈上读取第 7 参数 g (7) 存入非易失寄存器 R12

    mov  rax, rdi                   # rax = a
    add  rax, rsi                   # rax += b
    add  rax, rdx                   # rax += c
    add  rax, rcx                   # rax += d
    add  rax, r8                    # rax += e
    add  rax, r9                    # rax += f (总计 210 = 0xD2)

    mov  rdi, rax                   # System V 第 1 参数 x = sum (210)
    mov  rsi, r12                   # System V 第 2 参数 y = g   (7)
    call c_helper                   # 无需 Shadow Space! 此时 RSP % 16 == 0，安全调用

    add  rax, rbx                   # rax += a (637 + 10 = 647)
    add  rax, r12                   # rax += g (647 + 7  = 654 = 0x28E)

    pop  r12                        # 逆序恢复 R12
    pop  rbx                        # 逆序恢复 RBX
    pop  rbp                        # 恢复 RBP
    ret                             # 返回 main，结果在 RAX

    .section .note.GNU-stack,"",@progbits  # 显式声明非可执行栈 (NX)，消除链接器安全警告
```

### 2. 编译、运行与 `objdump` 双语法反汇编实测输出

使用 GCC 将 `main63.c` 与 `my_funcs63.s` 联合编译链接（`-no-pie` 仅用于让教学地址更简洁，实战中默认 PIE 同样可运行）：

```bash
gcc -g -O0 -no-pie main63.c my_funcs63.s -o demo63
./demo63
```

**真实运行输出：**

```text
[c_helper] received x=210 (0xd2), y=7 (0x7)
[main]     asm_mix7(10,20,30,40,50,60,7) = 654 (0x28e)
```

先看编译器生成的 `main` 是如何调用我们手写的 `asm_mix7` 的（`objdump -d -M intel demo63` 真实节选）：

```asm
000000000040117a <main>:
  401186: 48 83 ec 08          sub    rsp,0x8        ; 先空压 8 字节对齐填充！
  40118a: 6a 07                push   0x7            ; 再压入第 7 参数 g=7，保证 call 前 RSP % 16 == 0！
  40118c: 41 b9 3c 00 00 00    mov    r9d,0x3c       ; 第 6 参数 f = 60
  401192: 41 b8 32 00 00 00    mov    r8d,0x32       ; 第 5 参数 e = 50
  401198: b9 28 00 00 00       mov    ecx,0x28       ; 第 4 参数 d = 40
  40119d: ba 1e 00 00 00       mov    edx,0x1e       ; 第 3 参数 c = 30
  4011a2: be 14 00 00 00       mov    esi,0x14       ; 第 2 参数 b = 20
  4011a7: bf 0a 00 00 00       mov    edi,0xa        ; 第 1 参数 a = 10
  4011ac: e8 2e 00 00 00       call   4011df <asm_mix7>
  4011b1: 48 83 c4 10          add    rsp,0x10       ; 返回后调用者清理 16 字节栈槽（8B 填充 + 8B 参数 g）
```

再把我们手写的 `asm_mix7` 反汇编结果做一次 **Intel 语法（`objdump -d -M intel`）vs AT&T 语法（`objdump -d` 默认）** 逐行对照（左侧机器码字节 100% 相同！）：

```text
地址      机器码字节         Intel 语法 (DEST, SRC)              AT&T 语法 (SRC, DEST)
----------------------------------------------------------------------------------------------
4011df:   55                 push   rbp                          push   %rbp
4011e0:   48 89 e5           mov    rbp,rsp                      mov    %rsp,%rbp
4011e3:   53                 push   rbx                          push   %rbx
4011e4:   41 54              push   r12                          push   %r12
4011e6:   48 89 fb           mov    rbx,rdi                      mov    %rdi,%rbx
4011e9:   4c 8b 65 10        mov    r12,QWORD PTR [rbp+0x10]     mov    0x10(%rbp),%r12
4011ed:   48 89 f8           mov    rax,rdi                      mov    %rdi,%rax
4011f0:   48 01 f0           add    rax,rsi                      add    %rsi,%rax
4011f3:   48 01 d0           add    rax,rdx                      add    %rdx,%rax
4011f6:   48 01 c8           add    rax,rcx                      add    %rcx,%rax
4011f9:   4c 01 c0           add    rax,r8                       add    %r8,%rax
4011fc:   4c 01 c8           add    rax,r9                       add    %r9,%rax
4011ff:   48 89 c7           mov    rdi,rax                      mov    %rax,%rdi
401202:   4c 89 e6           mov    rsi,r12                      mov    %r12,%rsi
401205:   e8 1c ff ff ff     call   401126 <c_helper>            call   401126 <c_helper>
40120a:   48 01 d8           add    rax,rbx                      add    %rbx,%rax
40120d:   4c 01 e0           add    rax,r12                      add    %r12,%rax
401210:   41 5c              pop    r12                          pop    %r12
401212:   5b                 pop    rbx                          pop    %rbx
401213:   5d                 pop    rbp                          pop    %rbp
401214:   c3                 ret                                 ret
```

### 3. GDB 15 三大关键断点真实单步快照

下面是在 GDB 15 中依次停在入口、`call c_helper` 前夕与 `ret` 前夕采集的真实状态（注意每一处 `RSP % 16` 与栈顶内存的严密吻合）：

```text
--- [1] 进入 asm_mix7 第一条指令 (刚执行完 call asm_mix7) ---
=> 0x4011df <asm_mix7>:  push   rbp
RSP=0x7fffffffcb78 (RSP % 16 = 8)     <-- 完美印证：刚进函数瞬间 RSP 必以 8 结尾！
rdi = 0xa (10)   rsi = 0x14 (20)  rdx = 0x1e (30)
rcx = 0x28 (40)  r8  = 0x32 (50)  r9  = 0x3c (60)
(gdb) x/2gx $rsp
0x7fffffffcb78:  0x00000000004011b1   0x0000000000000007
                 ^ [rsp+0] 返回地址    ^ [rsp+8] 第 7 参数 g = 7！

--- [2] 执行 call c_helper 前夕 ---
=> 0x401205 <asm_mix7+38>:  call   0x401126 <c_helper>
RSP=0x7fffffffcb60 (RSP % 16 = 0), RBP=0x7fffffffcb70    <-- RSP 以 0 结尾，满足 16 字节对齐！
rdi = 0xd2 (210)  rsi = 0x7 (7)  rbx = 0xa (10)  r12 = 0x7 (7)  rax = 0xd2 (210)
(gdb) x/5gx $rsp
0x7fffffffcb60:  0x0000000000000001   0x00007fffffffccc8   <-- [rsp+0]=旧 R12, [rsp+8]=旧 RBX
0x7fffffffcb70:  0x00007fffffffcba0   0x00000000004011b1   <-- [rbp+0]=旧 RBP, [rbp+8]=返回地址
0x7fffffffcb80:  0x0000000000000007                        <-- [rbp+16]=第 7 参数 g=7！

--- [3] 恢复全部非易失寄存器，即将 ret 返回 main ---
=> 0x401214 <asm_mix7+53>:  ret
RSP=0x7fffffffcb78 (RSP % 16 = 8)     <-- 栈指针一丝不差地回到入口时的 0x7fffffffcb78！
rax = 0x28e (654)
rbx = 0x7fffffffccc8                  <-- 非易失寄存器 RBX 已完好还原为调用者原值！
r12 = 0x1                             <-- 非易失寄存器 R12 已完好还原为调用者原值！
rbp = 0x7fffffffcba0                  <-- 调用者 RBP 已完好还原！
(gdb) x/1gx $rsp
0x7fffffffcb78:  0x00000000004011b1   <-- 栈顶正好是 main 中 call 后的返回地址！
```

---

## 五、常见坑点避坑指南与逆向视角升华

新手在 Visual Studio 里写 MASM 或在 Linux 里写 GAS，90% 的编译错误与运行崩溃都逃不出下面这 3 个经典深坑：

> [!WARNING]
> **避坑三连：C++ 符号修饰、栈未对齐 `MOVAPS` 崩溃与 `ml64` 语法陷阱**
> 1. **在 `.cpp` 文件里忘记写 `extern "C"` → `LNK2019: unresolved external symbol`**：
>    Visual Studio 新建源文件默认后缀是 `.cpp`！只要用 C++ 编译器编译，声明 `int64_t asm_mix7(int64_t, int64_t);` 会被名称修饰（Name Mangling）改写成面目全非的符号——我们在本地用 `g++ -c` 实测，未加 `extern "C"` 生成的未解析符号竟是 **`_Z8asm_mix7ll`**（而在 MSVC `cl.exe` 下会被改写成 **`?asm_mix7@@YA_J_J0@Z`**）！你的 `.asm` 里导出的却是原名 `asm_mix7`，链接器当然找不到！**铁律：只要主文件是 `.cpp`，所有与汇编互调的声明与被调 C++ 函数定义都必须加 `extern "C"`！**
> 2. **忘记 16 字节栈对齐或漏开 32 字节 Shadow Space → `0xC0000005` / `SIGSEGV`**：
>    如果你只调了一个自己写的空 C 函数，漏开 Shadow Space 或少减 8 字节对齐可能“碰巧没崩”；但一旦调到 `printf`、Windows API（如 `MessageBoxA`）或开启了优化的 CRT 函数，编译器生成的 `movaps xmmword ptr [rsp+...], xmm0` 会硬性要求目标地址是 **16 的倍数**，瞬间抛出内存访问违例！此外，Debug 模式下被调函数常把 `RCX/RDX/R8/R9` 写回你提供的 32 字节 Shadow Space，若你没 `sub rsp, 20h`，它就会直接覆盖掉你保存的旧 `RBX` 甚至返回地址！
> 3. **在 64 位 MASM 里误写 32 位遗留指令或漏写前导 `0`**：
>    - `ml64.exe` 不支持 `.386`、`.MODEL FLAT`、`INVOKE` 和 `pushad`/`popad`；
>    - 十六进制数若以 `A–F` 开头（如 `FFh`、`A0h`），MASM 会当成标识符报错 `A2006: undefined symbol`，**必须加前导 `0` 写成 `0FFh`、`0A0h`**！

---

> [!TIP]
> **逆向视角衔接（1）：在 IDA Pro / Ghidra 中一眼识破“手写汇编函数”与“编译器生成函数”**
> 当你亲手写过 MASM / GAS 函数后，再去 IDA / Ghidra 看真实恶意软件或商业加壳程序，会产生极强的“逆向直觉”：
> - **编译器生成的代码**往往高度规整：统一的函数序言、固定保留的对齐字节、重复出现的局部栈槽读写、Debug 版满屏的 `mov [rsp+8], rcx`（Shadow Space 落盘）或 `rep stos`（`0xCC` 填充）；
> - **手写汇编代码**（常见于加密库如 OpenSSL/ChaCha20、反调试桩、Shellcode、系统调用存根 Syscall Stub）则往往极其精炼、几乎不建 `RBP` 栈帧、把所有可用寄存器塞满避免访存、甚至会使用编译器从不生成的奇特指令序列或非标准调用约定（自定义参数寄存器）。当你熟悉了亲手写汇编时的权衡，反过来读这些“手写硬骨头”时会倍感亲切！

---

> [!TIP]
> **逆向视角衔接（2）：为什么“会写汇编”能让你彻底搞懂反编译器的误判？**
> 很多初学者过度依赖 Hex-Rays / Ghidra F5 伪代码，但反编译器高度依赖“目标函数严格遵守标准 ABI”。如果恶意软件作者用 MASM 手写了一个违反调用约定的函数（例如悄悄修改了本该保存的 `RBX`，或者通过 `R10` 而不是 `RCX` 传参），反编译器的参数识别就会彻底失灵！你既然学会了亲手在 Visual Studio 里写 `.asm` 并调 `Alt+8` 反汇编验证，今后就能直接构造 10 行微型 `.asm` 测试样本丢进 Ghidra/IDA，看反编译器如何反应，从而彻底摸透工具的边界！

---

## 课后动手小练习

### 练习 1：Windows x64 栈帧偏移与对齐排错诊断

下面是一位初学者在 Visual Studio x64（MASM `ml64.exe`）中写的外部汇编函数，意图读取第 5 个整型参数 `e`（位于调用者栈帧）并加上 `RCX`，然后调用外部 C 函数 `void log_val(int64_t v)` 打印，最后返回该和值。**这段代码里藏着 3 处致命错误**，请全部找出来并给出修复后的正确版本！

```asm
EXTERN log_val:PROC
.CODE
buggy_func PROC
    push rbx                    ; 保存非易失寄存器 RBX
    mov  rdi, rcx               ; 暂存第 1 参数 a
    mov  rbx, qword ptr [rsp+10h]  ; 意图读取第 5 参数 e
    add  rbx, rdi               ; rbx = a + e
    mov  rcx, rbx               ; 准备传给 log_val 的第 1 参数
    call log_val                ; 调用 C 函数打印
    mov  rax, rbx               ; 返回值放入 RAX
    pop  rbx
    ret
buggy_func ENDP
END
```

<details><summary>点击查看参考答案与解析</summary>

这段短短 10 行的代码集齐了 Windows x64 MASM 的 **3 大高频崩溃坑**：

1. **错误 1：未保存非易失寄存器 `RDI`！**
   - 在 **Windows x64 ABI** 下，`RDI` 是**非易失寄存器**（不同于 Linux System V！），`mov rdi, rcx` 直接破坏了调用者的 `RDI` 值却未 `push/pop` 还原。实际上这里根本不需要 `RDI`，直接 `add rbx, rcx` 或保存 `RDI` 即可。
2. **错误 2：第 5 参数栈偏移算错！**
   - 进入函数瞬间，第 5 参数在 `[RSP + 28h]`（8 字节返回地址 + 32 字节 Shadow Space）；
   - 执行完 `push rbx`（`RSP -= 8`）后，第 5 参数的正确位置应为 **`[RSP + 30h]`**（`28h + 8h = 30h`），而不是 `[RSP + 10h]`（`[RSP + 10h]` 读到的是调用者 Shadow Space 里未初始化的垃圾值！）。
3. **错误 3：调用 `log_val` 前未开辟 32 字节 Shadow Space！**
   - 进入函数瞬间 `RSP % 16 == 8`，执行 `push rbx` 后 `RSP % 16 == 0`（其实已完成 16 字节栈对齐）；
   - 真正缺失的是 Windows x64 ABI 强制要求的 **32 字节（`20h`）Shadow Space**：必须在 `call log_val` 前执行 `sub rsp, 20h`（`20h` 为 16 的倍数，减完后依然保持 `RSP % 16 == 0`！），并在尾声 `pop rbx` 之前成对补上 `add rsp, 20h` 归还栈空间。若少了 `sub rsp, 20h`，`log_val` 内部向 Shadow Space 写参时会直接踩爆保存的 `RBX` 和返回地址！（注意：若把 `sub rsp, 20h` 放在读取第 5 参数之前，读取偏移也要随之再加 `20h`，即 `28h + 8h + 20h = 50h`。）

**修复后的标准 Windows x64 MASM 代码：**

```asm
EXTERN log_val:PROC
.CODE
PUBLIC fixed_func
fixed_func PROC
    push rbx                        ; RSP -= 8 -> RSP % 16 == 0
    sub  rsp, 20h                   ; 开辟 32 字节 Shadow Space -> RSP % 16 == 0
    ; 偏移核算: 入口第 5 参在 28h, push rbx (+8h), sub rsp, 20h (+20h) => 28h+8h+20h = 50h!
    mov  rbx, qword ptr [rsp + 50h] ; 精准读取第 5 参数 e
    add  rbx, rcx                   ; rbx = e + a (不碰非易失的 RDI!)
    mov  rcx, rbx                   ; 第 1 参数传递给 log_val
    call log_val                    ; 安全调用!
    mov  rax, rbx                   ; 返回 a + e
    add  rsp, 20h                   ; 归还 Shadow Space
    pop  rbx                        ; 恢复非易失寄存器 RBX
    ret
fixed_func ENDP
END
```

</details>

---

### 练习 2：为什么把 `main.c` 改成 `main.cpp` 后立刻报 `LNK2019`？

假设你在 Visual Studio 中把上一节的 `main.c` 改名为 `main.cpp`，保持 `my_funcs.asm` 原封不动，结果链接时报错：
`LNK2019: unresolved external symbol "long long __cdecl asm_mix7(...)" (?asm_mix7@@YA_J_J000000@Z) referenced in function main`

1. 请解释为什么会出现 `?asm_mix7@@YA_J_J000000@Z` 这串符号？
2. 除了给 `asm_mix7` 的声明加 `extern "C"`，如果 `my_funcs.asm` 里还要反向 `call c_helper`，`main.cpp` 中的 `c_helper` 定义需要做什么修改？

<details><summary>点击查看参考答案与解析</summary>

1. **成因（C++ Name Mangling / 名称修饰）**：
   - C++ 支持函数重载（同名函数可以有不同参数列表），因此编译器在生成 `.obj` 目标文件符号表时，会把函数名、调用约定、返回值和每个参数的类型编码进符号名里（MSVC 下 `int64_t` 编码为 `_J`，所以 7 个 `int64_t` 参数就出现了 `?asm_mix7@@YA_J_J000000@Z`；GCC/Clang 下则按 Itanium ABI 编成 `_Z8asm_mix7lllllll`）。
   - 而独立汇编器（`ml64.exe` / `as`）没有 C++ 类型系统，它导出的符号就是纯字面量 `asm_mix7`，导致链接器 `link.exe` 符号名匹配失败。
2. **反向调用 `c_helper` 的必须修改**：
   - **`c_helper` 的定义（或前置声明）同样必须加上 `extern "C"`**！否则 `main.cpp` 导出的符号会是 `?c_helper@@YA_J_J0@Z`，导致 `my_funcs.asm` 里的 `EXTERN c_helper:PROC` 同样触发 `LNK2019`！
   - 标准写法如下：
     ```cpp
     extern "C" {
         int64_t asm_mix7(int64_t a, int64_t b, int64_t c,
                          int64_t d, int64_t e, int64_t f, int64_t g);
         int64_t c_helper(int64_t x, int64_t y) {
             return x * 3 + y;
         }
     }
     ```

</details>

---

### 练习 3：动手移植实战——编写跨平台“指针回写 + 返回值”汇编函数

请分别用 **Windows x64 MASM（`.asm`）** 与 **Linux System V GAS Intel 语法（`.s`）** 编写一个函数：
`int64_t swap_and_sum(int64_t *p1, int64_t *p2);`

功能要求：
- 交换指针 `p1` 和 `p2` 所指向内存中的两个 64 位整数；
- 返回这两个整数之和（`*p1 + *p2`）；
- 本函数为叶子函数（不调用其他函数），尽量不要使用非易失寄存器、无需建栈帧，争取在 **6 条指令以内** 完成！

<details><summary>点击查看参考答案与解析</summary>

因为是叶子函数且只用 2 个参数，全部工作都能在易失寄存器（`RAX`、`R10`、`R11` 及参数寄存器）中完成，**完全无需 `push`/`pop` 或修改 `RSP`**！

**1. Windows x64 MASM 版（`p1 = RCX`, `p2 = RDX`）：**

```asm
.CODE
PUBLIC swap_and_sum
swap_and_sum PROC
    mov  rax, qword ptr [rcx]   ; rax = *p1
    mov  r10, qword ptr [rdx]   ; r10 = *p2 (R10 为易失寄存器，无需保存)
    mov  qword ptr [rcx], r10   ; *p1 = 原 *p2
    mov  qword ptr [rdx], rax   ; *p2 = 原 *p1
    add  rax, r10               ; rax = *p1 + *p2 (作为返回值)
    ret
swap_and_sum ENDP
END
```

**2. Linux System V AMD64 GAS 版（`p1 = RDI`, `p2 = RSI`，Intel 语法）：**

```asm
    .intel_syntax noprefix
    .text
    .globl swap_and_sum
swap_and_sum:
    mov  rax, [rdi]             # rax = *p1
    mov  r10, [rsi]             # r10 = *p2
    mov  [rdi], r10             # *p1 = 原 *p2
    mov  [rsi], rax             # *p2 = 原 *p1
    add  rax, r10               # rax = *p1 + *p2
    ret
    .section .note.GNU-stack,"",@progbits
```

**思考彩蛋**：为什么不能写成一条 `mov [rcx], [rdx]`？因为 x86-64 架构禁止双内存操作数指令（`MOV` 最多只允许一个操作数是内存），必须借用寄存器（如 `RAX`/`R10`）中转！

</details>

<!-- NEXT_STEP_NAV_START -->
---

> ⬅️ 上一课：[在 Visual Studio 中编写 x64 汇编（上）](./62-writing-assembly-in-visual-studio-part-1-architecture-1001.md) ｜ 📖 [本课目录](./README.md) ｜ ➡️ 下一课：[在 Visual Studio 中手写 x86-64 汇编（下）](./64-writing-assembly-in-visual-studio-part-3-architecture-1001.md)
