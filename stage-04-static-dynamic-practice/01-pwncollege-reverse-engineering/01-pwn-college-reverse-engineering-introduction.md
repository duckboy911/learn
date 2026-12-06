# 逆向工程导论与 ELF 二进制全貌（pwn.college - Reverse Engineering - Introduction）

> 📍 **当前位置**：[首页](../../README.md) › [🧭 通关向导](../../LEARNING-PATH.md) › [阶段 4](../README.md) › [4.1 系统化逆向分析（pwn.college RE）](./README.md) › 第 1 / 6 课

> | 项目 | 内容 |
> | :--- | :--- |
> | **所属阶段** | [阶段 4：系统化静态/动态分析 + Windows PE/x64dbg 过渡 + 刷题通关](../README.md) |
> | **所属课程** | [4.1 pwn.college — Module 7 Reverse Engineering](./README.md)（第 1 / 6 课） |
> | **原视频 / 课程直达** | [YouTube 原视频（13:03）](https://www.youtube.com/watch?v=ClVocVk1c5g&list=PL-ymxv0nOtqrGVyPIpJeostmi7zW5JS5l&index=1) ｜ [pwn.college 模块主页](https://pwn.college/program-security/reverse-engineering) |
> | **时长 / 范围** | 13:03（Module 7 第 1 讲：Introduction） |
> | **前置知识** | 阶段 1 C 语言基础、阶段 2 x86-64 汇编基础、阶段 3 Ghidra 与 GDB 基本使用、Linux 命令行基础 |
> | **资料溯源与严谨度标注** | 基于本集原视频元数据与对应核心逆向技术原理编写，原样本逐帧细节与偏移请对照原视频；文中实操 C 源码与 Binutils 工具输出均在 Ubuntu 24.04 x86-64（GCC 13.3）下基于本地自编译的等价教学示例实测验证 |

---

## 本节学习目标

学完本课后，你将能够：

1. 准确理解**逆向工程（Reverse Engineering）**的核心定义、常见正当应用场景（软件互操作、蓝队恶意样本分析、二进制安全审计、遗留系统维护）以及它与正向软件开发的对称关系。
2. 清晰说明 C 源代码经编译、汇编、链接生成 **ELF（Executable and Linkable Format）** 二进制文件过程中的“信息损失”现象，明确哪些语义会丢失、哪些结构化线索会被保留。
3. 区分 ELF 文件的两种核心视图——面向链接与静态分析的**节（Section）**与面向内核加载执行的**段（Segment）**，熟练识别 `.text`、`.rodata`、`.data`、`.bss` 与程序头权限标志（`R` / `W` / `E`）。
4. 掌握面对未知 ELF 样本时的**“黄金初筛流水线”**（`file` → `strings` → `readelf` → `nm` / `objdump`），能够定位剥离符号（Stripped）二进制文件中的 `main` 函数入口，并快速识别常见编译安全缓解机制。
5. 理解**静态分析（Static Analysis）**与**动态分析（Dynamic Analysis）**的互补闭环，建立适配 `pwn.college` 逆向模块的系统化解题与复盘习惯。

---

## 核心英文术语对照表

| 英文术语 | 中文含义 | 本课核心理解 |
| :--- | :--- | :--- |
| **Reverse Engineering (RE)** | 逆向工程 | 在缺少源代码或设计文档的条件下，对已编译产物进行剖析，重建其数据结构、控制流与业务逻辑的系统方法 |
| **Executable / Binary** | 可执行文件 / 二进制文件 | 经过编译与链接、包含机器码与加载元数据的二进制产物，可直接由操作系统内核装载执行 |
| **ELF (Executable and Linkable Format)** | 可执行与可链接格式 | Linux 与绝大多数类 Unix 系统下可执行程序、目标文件（`.o`）和共享库（`.so`）的标准文件格式 |
| **Compilation Pipeline** | 编译流水线 | 源码经历预处理（Preprocess）、编译（Compile）、汇编（Assemble）、链接（Link）生成最终二进制的四阶段过程 |
| **Section (Linking View)** | 节（链接视图） | ELF 文件中按用途细分的代码与数据区（如 `.text`、`.rodata`、`.data`、`.bss`），是链接器与逆向工具最常展示的逻辑划分 |
| **Segment (Execution View)** | 段（执行视图） | 由程序头表（Program Header）定义、用于指导内核将文件映射到虚拟内存的连续区域，决定运行时读/写/执行权限 |
| **Static Analysis** | 静态分析 | 不运行目标程序，直接通过检查文件头、字符串、反汇编指令与反编译伪代码来推断程序行为的方法 |
| **Dynamic Analysis** | 动态分析 | 在受控隔离环境中实际运行目标程序，借助调试器（GDB）或追踪器（`strace`/`ltrace`）观察寄存器、内存与系统调用的方法 |
| **Disassembly vs. Decompilation** | 反汇编与反编译 | 反汇编将机器字节码一一翻译为汇编助记符；反编译则进一步尝试恢复类似 C 语言的高级控制流与表达式 |
| **Entry Point (`_start`)** | 程序入口点 | ELF 头部 `e_entry` 指向的第一条待执行指令地址；它通常是 C 运行时初始化函数 `_start`，而非用户编写的 `main` |
| **Stripped Binary** | 去除符号的二进制 | 通过 `strip` 或 `-s` 移除了静态符号表（`.symtab`）与调试节的产物，函数与全局变量名均已消失 |
| **PIE / NX / RELRO** | 常见二进制安全缓解 | 现代编译器与系统默认启用的纵深防御机制：地址随机化支持（PIE）、栈不可执行（NX）与重定位表只读保护（RELRO） |

---

## 一、什么是逆向工程？为什么它本质上是“受控的信息重建”？

在前面的三个阶段中，我们依次打通了 C 语言基础、x86-64 汇编语法以及 Ghidra/GDB 的工具操作。从阶段 4 的 **pwn.college Module 7: Reverse Engineering** 开始，我们要从“零散会用几个命令”正式升级为**系统化的二进制分析方法论**。

正向软件工程（Forward Engineering）是将人类大脑中的业务需求写为高级语言源码，再由编译器翻译成 CPU 能直接执行的机器码；而**逆向工程（Reverse Engineering）**则是沿着相反方向行进——手头只有冰冷的二进制文件，分析师需要综合运用计算机体系结构、操作系统和编译原理知识，逐步把程序“究竟在做什么”重新拼凑出来。

在现实的计算机工程与网络安全行业中，二进制逆向有着高度刚性的正当应用场景：

- **蓝队恶意代码分析（Malware Analysis）**：当应急响应团队截获未知可疑样本时，通过逆向识别其持久化方式、通信协议与破坏逻辑，从而提取防御特征并阻断扩散。
- **软件安全审计与漏洞防护（Vulnerability Auditing）**：对闭源商业软件、固件或第三方 SDK 进行安全评估，定位潜在内存破坏或逻辑缺陷并推动厂商修复。
- **软件互操作与遗留系统维护（Interoperability & Legacy Maintenance）**：当老旧工业设备或停更驱动的源码早已遗失时，通过逆向理解其数据格式与接口协议，实现新旧系统兼容。

理解逆向难度的第一把钥匙，是认清编译流水线中的**有损转换（Information Loss）**：

```mermaid
flowchart LR
    SRC["C 源代码\n变量名 注释 类型 宏"] --> PRE["预处理 Preprocess\n展开宏与头文件"]
    PRE --> CMP["编译 Compile\n生成汇编与优化"]
    CMP --> ASM["汇编 Assemble\n生成机器码 .o"]
    ASM --> LNK["链接 Link\n合并库与重定位"]
    LNK --> ELF["最终 ELF 二进制\n仅剩字节码与运行时元数据"]
    ELF --> TRIAGE["初筛与静态分析\nfile readelf objdump Ghidra"]
    ELF --> DYN["受控动态分析\ngdb ltrace strace"]
    TRIAGE --> MODEL["重建心理模型\n函数边界 数据结构 业务逻辑"]
    DYN --> MODEL
```

编译器在优化与降级（Lowering）过程中会丢弃大量只给人类阅读的信息，但为了保证 CPU 能按预期运行，另一批核心骨架必然保留在二进制中：

| 编译前后维度 | 编译过程中丢失的信息 | 二进制中必然保留的逆向线索 |
| :--- | :--- | :--- |
| **命名与注释** | 所有注释、局部变量名；`strip` 后自定义函数名与全局变量名也会消失 | 外部共享库函数名（`.dynsym`，如 `puts`、`sscanf`、`snprintf`）与系统调用号 |
| **类型与结构** | `struct` 字段名、`enum` 名称、部分整数有符号性细节 | 结构体成员的内存偏移规律、指令操作数宽度（`DWORD`/`QWORD`）与比较跳转指令（`jg` vs `ja`） |
| **控制流与表达式** | `for`/`while` 语法糖、宏定义、部分被内联（Inline）的短函数 | 基本块（Basic Block）与控制流图（CFG）、常量数值、只读字符串字面量 |

> [!TIP]
> **逆向视角衔接**：逆向工程的目标**不是**把二进制 100% 还原成逐字相同的原始 C 文件，而是**按需重建足够回答当前分析问题的最小逻辑模型**。面对几兆字节的真实程序，高手永远先定位关键字符串、外部 API 或入口分支，只精读与目标功能直接相关的那 5% 代码。

---

## 二、Linux ELF 二进制文件的双重视角：Section 与 Segment

在 Linux 下，绝大多数待分析的目标程序都是 **ELF（Executable and Linkable Format）** 文件。很多初学者查看 `readelf` 输出时，最容易混淆的两个概念就是 **Section（节）** 与 **Segment（段）**。

其实它们对应的是 ELF 文件生命周期中的**两种不同视图**：

1. **链接视图（Linking View — Section Header Table）**：由编译器与链接器在构建阶段使用，按内容性质精细分类，也是 `objdump`、Ghidra、IDA 等静态工具默认呈现的结构：
   - `.text`：存放程序编译后的可执行机器指令（只读 + 可执行，`AX`）。
   - `.rodata`：存放只读常量数据，例如格式化字符串、提示文案、只读查找表（只读，`A`）。
   - `.data`：存放**已初始化且初值非零**的全局变量与静态变量（可读 + 可写，`WA`）。
   - `.bss`：存放**未初始化或初值为零**的全局变量与静态变量；它的节类型是 `NOBITS`，在磁盘上几乎不占空间，仅在程序加载到内存时由内核统一分配并清零。
   - `.plt` / `.got`：支撑动态链接（Dynamic Linking）的跳转桩与全局偏移表，用来在运行时解析 `libc` 等共享库函数的真实地址。
   - `.symtab` / `.dynsym`：分别保存静态符号表（可被 `strip` 删除）与动态符号表（动态链接必需，无法被 `strip` 删除）。
2. **执行视图（Execution View — Program Header Table）**：由 Linux 内核加载器（`execve`）与动态链接器（`ld-linux-x86-64.so.2`）在程序启动时使用。内核并不关心 `.text` 或 `.rodata` 这些细粒度名字，它只按 **Program Header** 中声明的 `PT_LOAD` **段（Segment）**，把拥有相同内存权限的若干个 Section 打包映射到进程虚拟地址空间中：

```text
  磁盘上的 ELF 文件（Linking View）           进程虚拟内存映射（Execution View）
+-----------------------------------+       +--------------------------------------+  低地址
| ELF Header (Magic: 7f 45 4c 46)   | ----> | Segment 02 (LOAD, R  ) : ELF头/动态表 |
| Program Header Table (描述 Segment)|       +--------------------------------------+
+-----------------------------------+       | Segment 03 (LOAD, R E) : .init/.plt  |
| .init / .plt / .text / .fini      | ----> |                          .text/.fini |
+-----------------------------------+       +--------------------------------------+
| .rodata / .eh_frame               | ----> | Segment 04 (LOAD, R  ) : .rodata 等  |
+-----------------------------------+       +--------------------------------------+
| .dynamic / .got / .data           | ----> | Segment 05 (LOAD, RW ) : .got/.data  |
| (.bss 在磁盘上占 0 字节，仅记录大小)|       |                          + .bss(清零)|
+-----------------------------------+       +--------------------------------------+
| .symtab / .strtab (strip 可删除)   |       | ... Heap (堆，向高地址增长) ...       |
| Section Header Table (描述 Section)|       | ... 共享库映射区 (libc.so 等) ...     |
+-----------------------------------+       | ... Stack (栈，向低地址增长，仅 RW)   |  高地址
                                            +--------------------------------------+
```

> [!TIP]
> **逆向视角衔接**：在恶意软件分析或加壳（Packed）ELF 样本中，攻击者有时会故意清空或破坏 **Section Header Table**，让依赖节表的反汇编工具报错或解析失败；但 **Program Header Table** 必须保持合法，否则 Linux 内核自己都无法将其装载运行！因此当某个样本的 `readelf -S` 异常时，务必第一时间转向 `readelf -l` 检查真正的 `PT_LOAD` 段与 `Entry point`。

---

## 三、静态分析与动态分析：逆向工程的两条腿

在 `pwn.college` 的 Reverse Engineering 模块中，整套 6 讲课程的编排非常清晰：第 1 讲建立全局视角，第 2–3 讲深入函数栈帧与数据访问模式，第 4 讲系统操练静态工具（`objdump` / Ghidra），第 5 讲切入动态工具（GDB / `strace` / `ltrace`），第 6 讲结合真实世界场景收尾。

在正式进入工具细节之前，先明确**静态分析**与**动态分析**各自的强项与盲区：

| 对比维度 | 静态分析（Static Analysis） | 动态分析（Dynamic Analysis） |
| :--- | :--- | :--- |
| **核心方式** | 不运行程序，直接阅读文件结构、字符串、反汇编与反编译结果 | 在隔离环境中运行程序，监控指令执行、寄存器变化、内存快照与 API/系统调用 |
| **代表工具** | `file`、`strings`、`readelf`、`nm`、`objdump`、Ghidra、Binary Ninja | GDB（搭配 pwndbg/GEF）、`strace`（系统调用）、`ltrace`（库函数调用） |
| **核心优势** | **零执行风险**，能一眼纵览全局所有代码分支（包括罕见错误处理路径） | 能直接看到运行时解密后的数据、动态计算出的指针与真实函数返回值，不受复杂混淆推理拖累 |
| **主要局限** | 面对高度混淆、加壳、间接跳转（函数指针/虚表）时人工推导耗时极长 | 每次运行只能覆盖当前输入触发的单一路径，且样本可能带有反调试检测逻辑 |

实战中最有效的工作模式从来不是二选一，而是**“静动结合闭环”**：先用静态初筛摸清架构、字符串和可疑核心函数地址，再在动态调试器里精确下断点，直接验证自己对某段算法或分支条件的假设。

---

## 四、动手实操：用“黄金初筛流水线”剖析自编译教学 ELF

为了在不依赖视频逐帧画面的前提下完整演练逆向入门工作流，我们在本地编写一份简洁、无害的教学程序 `re_intro_demo.c`。它刻意同时包含了 `.data` 全局变量、`.bss` 静态缓冲区、`.rodata` 只读字符串以及一个独立的校验函数 `compute_token`，便于我们用真实 Binutils 工具逐层拆解。

### 1. 编写并编译正常版、剥离版与优化版对照组

在终端创建临时工作目录（如 `~/pwn_re_intro`），将以下源码保存为 `re_intro_demo.c`：

```c
#include <stdio.h>
#include <stdint.h>
#include <string.h>

/* 位于 .data 节：已初始化且非零的全局整型变量 */
int g_magic_offset = 0x1337;

/* 位于 .bss 节：未初始化的全局静态缓冲区（不占用磁盘文件体积） */
static char g_audit_note[64];

/* 位于 .rodata 节存放字符串字面量，g_banner 指针本身位于 .data 节 */
const char *g_banner = "[Stage4-RE] Binary Analysis Triage Lab";

/* 辅助计算函数：演示确定性算术运算在汇编中的形态 */
uint32_t compute_token(uint32_t seed) {
    uint32_t mixed = (seed ^ 0x5a5aU) + (uint32_t)g_magic_offset;
    return mixed * 3U;
}

int main(int argc, char *argv[]) {
    /* 输出教学横幅字符串 */
    puts(g_banner);

    /* 检查命令行参数数量 */
    if (argc < 2) {
        printf("Usage: %s <decimal_code>\n", argv[0]);
        return 1;
    }

    /* 将用户输入字符串解析为无符号 32 位十进制整数 */
    uint32_t user_code = 0;
    if (sscanf(argv[1], "%u", &user_code) != 1) {
        puts("[Error] Invalid numeric input.");
        return 1;
    }

    /* 将审计记录写入位于 .bss 节的全局静态缓冲区 */
    snprintf(g_audit_note, sizeof(g_audit_note), "checked:%u", user_code);

    /* 调用校验计算函数并与预期常量比较 */
    uint32_t token = compute_token(user_code);
    if (token == 0x178ceU) {
        puts("[OK] Verification token matched!");
        return 0;
    }

    printf("[Info] Computed token: 0x%x (status=%s)\n", token, g_audit_note);
    return 0;
}
```

编译三个对照版本并运行验证：

```bash
# 1. 默认关闭优化（-O0），保留静态符号表，便于对照观察
gcc -O0 -o re_intro re_intro_demo.c

# 2. 使用 -s 编译生成剥离符号版本（Stripped），模拟真实逆向场景
gcc -O0 -s -o re_intro_stripped re_intro_demo.c

# 3. 开启 -O2 编译优化，观察编译器对短函数的优化效果
gcc -O2 -o re_intro_opt re_intro_demo.c

# 4. 运行测试不同输入对应的程序行为
./re_intro 100
./re_intro 12345
```

本地实测运行输出：

```text
[Stage4-RE] Binary Analysis Triage Lab
[Info] Computed token: 0x1485f (status=checked:100)
[Stage4-RE] Binary Analysis Triage Lab
[OK] Verification token matched!
```

### 2. 第一步：用 `file` 与 `strings` 完成 10 秒快速侦察

拿到任何陌生二进制文件，**不要直接运行它**，先用 `file` 判断文件格式、架构位宽、端序、链接方式与符号状态，再用 `strings` 扫描可读 ASCII 字符串：

```bash
# 识别文件类型、CPU 架构、PIE 状态与是否剥离符号
file re_intro re_intro_stripped

# 提取长度至少为 6 的可读字符串，过滤出核心业务提示文案
strings -n 6 re_intro_stripped | grep -E "Stage4|Usage|Error|Verification|Computed|checked"
```

实测输出如下：

```text
re_intro:          ELF 64-bit LSB pie executable, x86-64, version 1 (SYSV), dynamically linked, interpreter /lib64/ld-linux-x86-64.so.2, BuildID[sha1]=..., for GNU/Linux 3.2.0, not stripped
re_intro_stripped: ELF 64-bit LSB pie executable, x86-64, version 1 (SYSV), dynamically linked, interpreter /lib64/ld-linux-x86-64.so.2, BuildID[sha1]=..., for GNU/Linux 3.2.0, stripped

[Stage4-RE] Binary Analysis Triage Lab
Usage: %s <decimal_code>
[Error] Invalid numeric input.
checked:%u
[OK] Verification token matched!
[Info] Computed token: 0x%x (status=%s)
```

从这两行输出里，分析师在几秒钟内就收获了 6 条高价值情报：它是 **64 位小端序（LSB）x86-64 Linux ELF**；开启了 **PIE**（位置无关可执行文件）；采用**动态链接**（依赖系统 `libc`）；`re_intro_stripped` 已经剥离静态符号表；通过提示字符串已经清晰知道程序接收一个十进制数字参数并执行某种 Token 校验。

### 3. 第二步：用 `readelf` 透视 ELF 头、段权限与关键节

接下来分别检查 ELF 文件头（`-h`）、程序头/段表（`-l`）与节头表（`-S`）：

```bash
# 查看 ELF 文件头：关注 Magic、Type 与 Entry point address
readelf -h re_intro

# 查看程序头（Segments）及节到段的映射，同时核验安全缓解标志
readelf -l re_intro

# 查看核心代码节、数据节与符号表节的虚拟偏移、文件偏移和大小
readelf -S -W re_intro | grep -E "Name|\.text|\.rodata|\.data|\.bss|\.symtab|\.dynsym|\.plt|\.got"
```

关键实测输出节选如下：

```text
ELF Header:
  Magic:   7f 45 4c 46 02 01 01 00 00 00 00 00 00 00 00 00
  Class:                             ELF64
  Data:                              2's complement, little endian
  Type:                              DYN (Position-Independent Executable file)
  Machine:                           Advanced Micro Devices X86-64
  Entry point address:               0x10e0
...
Program Headers (关键行摘录):
  Type           Offset             VirtAddr           FileSiz            MemSiz              Flags
  LOAD           0x0000000000001000 0x0000000000001000 0x0000000000000335 0x0000000000000335  R E
  LOAD           0x0000000000002000 0x0000000000002000 0x00000000000001dc 0x00000000000001dc  R
  LOAD           0x0000000000002d98 0x0000000000003d98 0x0000000000000288 0x00000000000002e8  RW
  GNU_STACK      0x0000000000000000 0x0000000000000000 0x0000000000000000 0x0000000000000000  RW
  GNU_RELRO      0x0000000000002d98 0x0000000000003d98 0x0000000000000268 0x0000000000000268  R
...
Section Headers (关键节摘录):
  [Nr] Name      Type      Address          Off    Size   Flg
  [ 6] .dynsym   DYNSYM    00000000000003d8 0003d8 000108  A
  [16] .text     PROGBITS  00000000000010e0 0010e0 000248  AX
  [18] .rodata   PROGBITS  0000000000002000 002000 0000d1  A
  [24] .got      PROGBITS  0000000000003f98 002f98 000068  WA
  [25] .data     PROGBITS  0000000000004000 003000 000020  WA
  [26] .bss      NOBITS    0000000000004020 003020 000060  WA
  [28] .symtab   SYMTAB    0000000000000000 003050 000420
```

仔细对照上面的数字，你能直接验证两个极其经典的底层规律：

1. **`.bss` 不占磁盘空间的铁证**：看第 4 个 `LOAD` 段（权限 `RW`，包含 `.data` 和 `.bss`），它的 `FileSiz` 是 `0x288`，而 `MemSiz` 是 `0x2e8`，两者正好相差 `0x60` 字节——这恰好就是 `[26] .bss`（类型 `NOBITS`）的 `Size = 0x60`！
2. **现代二进制纵深防御一览**：
   - `Type: DYN` 表明开启了 **PIE**，允许操作系统配合 **ASLR** 随机化代码加载基址；
   - `GNU_STACK` 标志为 `RW`（不含 `E`），表明开启了 **NX（不可执行栈）**；
   - 存在 `GNU_RELRO` 段（覆盖 `.got` 等关键表），表明启用了 **RELRO** 保护，防止运行时篡改重定位表。

### 4. 第三步：用 `nm` 与 `objdump` 剖析函数与定位剥离后的 `main`

先在未剥离版本 `re_intro` 中查看自定义符号和 `compute_token` 的反汇编：

```bash
# 查看自定义函数与全局变量所属节（T=代码段, D=已初始化数据段, b=局部未初始化bss段）
nm re_intro | grep -E "g_magic_offset|g_audit_note|g_banner|compute_token|main"

# 使用 Intel 语法反汇编 compute_token 函数
objdump -d -M intel --disassemble=compute_token re_intro
```

实测输出与逐行解析：

```text
00000000000011c9 T compute_token
0000000000004040 b g_audit_note
0000000000004018 D g_banner
0000000000004010 D g_magic_offset
00000000000011f2 T main
```

```nasm
00000000000011c9 <compute_token>:
    11c9:  endbr64                              ; Intel CET 间接跳转目标标记
    11cd:  push   rbp                           ; 保存调用者栈帧基址
    11ce:  mov    rbp,rsp                       ; 建立当前函数栈帧基址
    11d1:  mov    DWORD PTR [rbp-0x14],edi      ; 将第 1 个参数 seed（32 位 edi）存入栈槽
    11d4:  mov    eax,DWORD PTR [rbp-0x14]      ; 读取 seed 到 eax
    11d7:  xor    eax,0x5a5a                    ; 计算 seed ^ 0x5a5a
    11dc:  mov    edx,DWORD PTR [rip+0x2e2e]    ; RIP 相对寻址读取全局变量 g_magic_offset (0x4010)
    11e2:  add    eax,edx                       ; 计算 (seed ^ 0x5a5a) + g_magic_offset
    11e4:  mov    DWORD PTR [rbp-0x4],eax       ; 存入局部变量 mixed
    11e7:  mov    edx,DWORD PTR [rbp-0x4]       ; 取出 mixed 到 edx
    11ea:  mov    eax,edx                       ; eax = mixed
    11ec:  add    eax,eax                       ; eax = mixed * 2（编译器用加法替代乘法指令）
    11ee:  add    eax,edx                       ; eax = mixed * 3，并作为返回值留在 eax 中
    11f0:  pop    rbp                           ; 恢复调用者栈帧基址
    11f1:  ret                                  ; 返回调用者
```

现在思考一个新手最常卡壳的问题：在真实逆向或 `pwn.college` 高阶关卡中，文件像 `re_intro_stripped` 一样被 `strip` 了，`nm re_intro_stripped` 只会提示 `no symbols`——**没有函数名时，怎么精准找到 `main`？**

答案就藏在 ELF 头部记录的入口点 `_start`（本例为 `0x10e0`）中！在 Linux glibc 程序里，`_start` 会把 `main` 函数的地址作为**第 1 个参数（放入 `rdi` 寄存器）**传递给 `__libc_start_main`。我们直接从入口地址 `0x10e0` 反汇编 48 字节即可验证：

```bash
# 从剥离版本的入口点 0x10e0 开始反汇编 0x30 字节
objdump -d -M intel --start-address=0x10e0 --stop-address=0x1110 re_intro_stripped
```

实测输出：

```nasm
00000000000010e0 <.text>:
    10e0:  endbr64
    10e4:  xor    ebp,ebp                       ; 规范要求将初始帧指针清零，标记调用栈底
    10e6:  mov    r9,rdx
    10e9:  pop    rsi                           ; argc
    10ea:  mov    rdx,rsp                       ; argv
    10ed:  and    rsp,0xfffffffffffffff0        ; 16 字节栈对齐
    10f1:  push   rax
    10f2:  push   rsp
    10f3:  xor    r8d,r8d
    10f6:  xor    ecx,ecx
    10f8:  lea    rdi,[rip+0xf3]                ; 计算 main 函数地址：0x10ff + 0xf3 = 0x11f2 !
    10ff:  call   QWORD PTR [rip+0x2ed3]        ; 间接调用 __libc_start_main@GLIBC
    1105:  hlt
```

> [!TIP]
> **逆向视角衔接**：盯住 `10f8` 行那条 `lea rdi, [rip+0xf3]`！它算出的 `0x11f2` 与我们刚才在未剥离版本里用 `nm` 查到的 `00000000000011f2 T main` **分毫不差**。无论一个动态链接的 Linux x86-64 ELF 被剥离得多干净，只要找到 `Entry point` 并查看传给 `__libc_start_main` 的 `rdi` 参数，就能在 5 秒内直捣 `main` 函数。

---

## 五、配合 pwn.college 模块高效通关的思维习惯与避坑指南

`pwn.college` 的 Reverse Engineering 模块（<https://pwn.college/program-security/reverse-engineering>；原视频简介中的旧链已迁移至当前 Program Security 路径）采用了极具特色的“渐进式闯关”设计：每一道挑战程序都会随着难度提升逐步引入新的二进制形态（如逆向验证逻辑、自定义数据结构、简单混淆或状态机）。建议在同步刷题时养成一套标准的三步循环习惯：

1. **先初筛再深潜**：拿到 `/challenge/babyrev_*` 样本后，固定先跑 `file`、`readelf -h/-l` 与 `strings`，明确程序架构、PIE 状态和提示文本。
2. **边读边做“重命名与类型标注”**：无论是记在笔记本上还是在 Ghidra 反编译视图中按 `L` 重命名变量，只要推理出某个栈变量或函数的语义，立刻给它起一个清晰的业务名字，降低大脑工作记忆负担。
3. **用假设驱动动态验证**：看不清复杂位运算或指针计算时，不要死盯着静态汇编发呆；切到 GDB 在关键比较指令前下断点，直接观察输入变化如何影响寄存器和内存，迅速验证猜想。

> [!WARNING]
> **常见坑点与避坑指南**
>
> 1. **切勿在宿主机直接运行来源不明的二进制样本**：虽然 `pwn.college` 提供了隔离的官方靶场容器、本课实验也是本地自编译源码，但在未来接触真实恶意样本或未知第三方程序时，**必须先做静态初筛，且只能在无共享敏感目录的隔离虚拟机中动态执行**。
> 2. **切勿把 `strings` 当成万能钥匙**：初学者常以为 `strings` 一扫就能直接看见答案。实际程序中，关键常量可能以整数形式嵌在指令立即数里（如本课的 `0x5a5a`、`0x178ce`），或是在栈上逐字节动态拼接，甚至可能混入故意误导分析者的假字符串。
> 3. **混淆静态偏移与运行时虚拟地址**：因为现代 Linux GCC 默认启用 PIE，`objdump` 看到的 `main` 偏移 `0x11f2` 并不是运行时的真实地址；程序加载进内存后，需加上内核分配的基址（如 GDB 关闭 ASLR 时的 `0x555555554000`）才是真实运行地址 `0x5555555551f2`。
> 4. **过度迷信反编译器伪代码**：Ghidra 等反编译器极其高效，但在处理无符号/有符号类型转换、非标准调用约定或高度优化的汇编时可能出现变量合并误判。遇到核心逻辑分歧时，务必对照左侧真实汇编指令逐条核实。

---

## 课后动手小练习

### 练习 1：脱离符号表，手工还原 `re_intro_stripped` 的完整调用路径

请在不查看 `re_intro` 符号表的前提下，仅对 `re_intro_stripped` 使用 `readelf -h` 和 `objdump -d -M intel`：
1. 找到 `Entry point` 并据此定位 `main` 函数的偏移地址；
2. 反汇编 `main` 函数（例如从定位到的 `main` 地址向后反汇编 `0x100` 字节），找出它在哪条指令调用了自定义辅助函数 `compute_token`，并核对比较常量 `0x178ce`。

<details>
<summary>点击查看参考答案与解析</summary>

1. **实操命令**：
   ```bash
   # 第一步：提取入口点地址（本机实测为 0x10e0）
   readelf -h re_intro_stripped | grep "Entry point"

   # 第二步：反汇编入口点附近代码，寻找传给 __libc_start_main 的 rdi（本机实测 0x11f2）
   objdump -d -M intel --start-address=0x10e0 --stop-address=0x1110 re_intro_stripped

   # 第三步：从 main 偏移 0x11f2 开始反汇编，寻找局部 call 指令与 cmp 0x178ce
   objdump -d -M intel --start-address=0x11f2 --stop-address=0x1320 re_intro_stripped
   ```
2. **解析要点**：
   - 在 `_start` 中看到 `lea rdi, [rip+0xf3]` 指向 `0x11f2`，即确认 `main` 起始偏移为 `0x11f2`。
   - 反汇编 `main` 后，外部库调用目标指向 `.plt.sec` 中的 `puts@plt`、`__isoc99_sscanf@plt`、`snprintf@plt` 等动态符号；而唯一一条指向 `.text` 内部低偏移（`0x11c9`）的 `call` 指令，正是我们自定义的 `compute_token` 函数。紧跟在该 `call` 之后的 `cmp DWORD PTR [rbp-...], 0x178ce` 就是最终校验分支。

</details>

### 练习 2：预测并验证不同 C 声明落在哪个 ELF 节

在 `re_intro_demo.c` 中，为什么 `nm re_intro` 显示 `g_banner` 位于大写 **`D`（`.data` 可写已初始化数据段）**，而不是 **`R`（`.rodata` 只读数据段）**？如果希望指针本身也放入 `.rodata` 只读段，C 代码应该如何改写？

<details>
<summary>点击查看参考答案与解析</summary>

1. **原理解析**：
   - `const char *g_banner = "[Stage4-RE]...";` 的准确语义是“指向只读字符的**可变指针**”。字符串字面量 `"[Stage4-RE]..."` 确实存放在 `.rodata` 只读节中，但指针变量 `g_banner` 自身可以被重新赋值（指向别的字符串），因此编译器必须将 `g_banner` 这个 8 字节指针放在可读写的 `.data` 节中。
   - 若想让数组内容直接固定在 `.rodata` 中（且不再额外生成可变指针），应改写为：
     ```c
     /* 字符数组本身全部位于 .rodata 只读节 */
     const char g_banner[] = "[Stage4-RE] Binary Analysis Triage Lab";
     ```
     或者声明为常量指针（注意在启用 PIE 时，指针本身涉及动态重定位，通常会被归入 `.data.rel.ro` 并在加载完成后由 RELRO 保护为只读）。
2. **验证方式**：
   - 将声明改为 `const char g_banner[] = ...;` 重新编译后执行 `nm re_intro | grep g_banner`，你会看到符号类型变为 **`R`**（位于 `.rodata`）。

</details>

### 练习 3：观察 `-O2` 编译优化如何“重塑” `compute_token`

对我们在第四节已经编译好的优化版 `re_intro_opt`，执行 `objdump -d -M intel --disassemble=compute_token re_intro_opt`，对比它与 `-O0` 版本在指令数量、栈帧使用和乘法实现上的差异。

<details>
<summary>点击查看参考答案与解析</summary>

1. **查看命令**：
   ```bash
   objdump -d -M intel --disassemble=compute_token re_intro_opt
   ```
2. **本地实测 `-O2` 输出**：
   ```nasm
   00000000000012f0 <compute_token>:
       12f0:  endbr64
       12f4:  xor    edi,0x5a5a
       12fa:  add    edi,DWORD PTR [rip+0x2d10]    ; 读取 g_magic_offset
       1300:  lea    eax,[rdi+rdi*2]               ; 一条 LEA 同时完成乘 3 并送入返回值寄存器 eax！
       1303:  ret
   ```
3. **核心逆向启示**：
   - `-O0` 版本用了 15 条指令，完整保留了 `push rbp; mov rbp, rsp` 与局部变量栈槽 `[rbp-0x14]`、`[rbp-0x4]`；
   - `-O2` 版本被压缩成区区 **4 条有效指令**：不仅彻底消除了栈帧操作（无需碰内存），还利用 `lea eax, [rdi+rdi*2]` 巧妙替代了乘法指令 `imul`。在真实逆向中，遇到 `lea reg, [r + r*2]`（×3）、`lea reg, [r + r*4]`（×5）或 `lea reg, [r + r*8]`（×9）时，立刻反应出这是编译器常见的算术强度削弱优化！

</details>

<!-- NEXT_STEP_NAV_START -->
---

> ⬅️ 上一课：本课起点（[查看通关向导](../../LEARNING-PATH.md)） ｜ 📖 [本课目录](./README.md) ｜ ➡️ 下一课：[函数调用约定与栈帧结构深度剖析](./02-pwn-college-reverse-engineering-functions-and-frames.md)
