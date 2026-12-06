# Linux 可执行文件的解剖图：ELF 文件格式详解（ELF File Format Explained）

> 📍 **当前位置**：[首页](../../../README.md) › [🧭 通关向导](../../../LEARNING-PATH.md) › [阶段 5](../../README.md) › [方向目录](../README.md) › [5.6.2 Windows 系统底层机制（Windows Internals）](./README.md) › 第 8 / 11 课

> | 项目 | 内容 |
> | :--- | :--- |
> | **所属阶段** | [阶段 5：细分方向进阶（6 大方向全深度展开）](../../README.md) |
> | **所属课程** | [5.6.3 Guided Hacking — Rexir's Windows Internals](./README.md)（第 8 / 11 课） |
> | **原视频 / 课程直达** | [YouTube: ELF File Format Explained](https://www.youtube.com/watch?v=9uWMr3wdadM&list=PLt9cUwGw6CYF6Kj19mBZpfhQPsRIC5vGl&index=8) ｜ [Guided Hacking 配套帖](https://guidedhacking.com/threads/elf-file-format-explained.20619/) |
> | **时长 / 章节范围** | 7:42（Rexir's Windows Internals 第 8 讲：ELF 格式核心定位、COFF/PE 与 ELF 深度对比、ELF Header / Program Header Table / Section Header Table 双重视角解析） |
> | **前置知识** | 第 6 课（Windows PE 文件格式）、第 7 课（调用约定与进程虚拟内存分区）、C 语言结构体与十六进制基础 |
> | **资料溯源与严谨度标注** | 基于本集原视频元数据（Guided Hacking 出品、rexir 编剧与可视化、wahsami 配音）与对应核心逆向技术原理（System V ABI / ELF-64 官方规范）编写，原样本逐帧细节与偏移请对照原视频；文中 C 示例程序、`readelf` 输出、无节头表运行验证与 Python 解析脚本均在本地 Ubuntu Linux x86-64 环境实际编译运行核实 |

## 本节学习目标

学完本课后，你将能够：

1. 准确说出 **ELF（Executable and Linkable Format）** 支持的四类二进制文件（`ET_REL`、`ET_EXEC`、`ET_DYN`、`ET_CORE`），并理清 **COFF、Windows PE 与 ELF** 三者在历史演进和结构设计上的核心差异。
2. 深刻理解 ELF 最精妙的设计——**链接视图（Linking View / Sections）** 与 **执行视图（Execution View / Segments）** 的本质区别，明白为什么抹除节头表（Section Header Table）后 ELF 程序依然能在 Linux 正常运行。
3. 掌握 ELF 三大核心头部数据结构（`Elf64_Ehdr`、`Elf64_Phdr`、`Elf64_Shdr`）的关键字段含义，能够手工换算文件偏移（`p_offset`）与虚拟地址（`p_vaddr`），并解释 `.bss` 节为何在磁盘上占用 0 字节。
4. 熟练使用 `file`、`readelf` 等标准 Linux 命令行工具剖析 ELF 文件，并能够用纯 Python 编写一个从零解析 64 位 ELF 头、程序头与节头的小工具。
5. 从逆向工程与蓝队二进制安全视角出发，直接通过 ELF 头部特征判断程序是否启用了 **PIE、NX、RELRO** 等现代缓解机制，并识别常见的逆向坑点。

## 核心英文术语对照表

| 英文术语 | 中文含义 | 本课核心理解 |
| :--- | :--- | :--- |
| **ELF (Executable and Linkable Format)** | 可执行与可链接格式 | Linux、FreeBSD、Solaris、Android Native（`.so`）等类 Unix 系统的统一二进制文件标准 |
| **COFF (Common Object File Format)** | 通用目标文件格式 | 早期 Unix SVR3 的二进制格式，结构固定且对动态链接支持弱；微软在此基础上演化出 PE，Unix 社区则演化出 ELF |
| **ELF Header (`Elf64_Ehdr`)** | ELF 文件头 | 位于文件最开头（偏移 `0x00`，64 位下占 64 字节）的总目录，记录魔数、架构、入口点以及程序头表/节头表位置 |
| **Magic Number (`7F 45 4C 46`)** | 魔数签名 | ELF 文件前 4 字节固定为 `\x7fELF`，用于操作系统加载器与分析工具快速识别文件格式 |
| **Program Header Table (`Elf64_Phdr`)** | 程序头表 | 描述**执行视图**的表格，每个表项定义一个段（Segment），指导内核加载器如何将文件映射到虚拟内存 |
| **Section Header Table (`Elf64_Shdr`)** | 节头表 | 描述**链接视图**的表格，每个表项定义一个节（Section），供静态链接器（`ld`）、调试器和反编译器细粒度解析 |
| **Segment (段)** | 运行时加载段 | 面向操作系统内存映射的粗粒度单元（如 `PT_LOAD`），通常把多个权限相同的 Section 合并到同一组内存页中 |
| **Section (节)** | 编译链接节 | 面向编译器和逆向工程师的逻辑分类单元，如 `.text`（代码）、`.rodata`（只读常量）、`.data`、`.bss`、`.symtab` |
| **Dynamic Linker (`PT_INTERP`)** | 动态链接器 / 解释器 | 存在 `.interp` 节中的路径（如 `/lib64/ld-linux-x86-64.so.2`），内核装载完 ELF 后先将控制权交由它解析共享库 |
| **PLT / GOT** | 过程链接表 / 全局偏移表 | ELF 实现动态链接与延迟绑定（Lazy Binding）的核心机制，相当于 Windows PE 中 IAT（导入地址表）的 Linux 对应物 |
| **PIE (Position-Independent Executable)** | 位置无关可执行文件 | 编译为 `ET_DYN` 类型的现代可执行文件，配合内核 ASLR 可在每次运行时随机化整个程序基址 |
| **RELRO (Relocation Read-Only)** | 重定位表只读保护 | 由 `PT_GNU_RELRO` 段标志驱动的安全机制，在动态链接完成后将 `.dynamic`/`.got` 等区域改为只读，防范 GOT 覆写 |

---

## 一、什么是 ELF？为何要对比 COFF 与 Windows PE？

在第 6 课中，我们解剖了 Windows 世界的二进制基石——**PE（Portable Executable）** 文件格式。但真正具备跨平台视野的逆向工程师（无论研究后端服务端程序、物联网路由器固件、Android Native `.so` 还是 WSL/Linux 恶意样本）都必须同样精通类 Unix 世界的标准二进制格式：**ELF（Executable and Linkable Format）**。

### 1.1 一套格式统一四类文件（`e_type`）

ELF 最大的设计哲学是**高度模块化与统一性**：同一套头部框架，仅靠 `e_type` 字段即可胜任软件构建、运行和排障全生命周期的四类二进制产物：

1. **`ET_REL`（值 `1`，可重定位目标文件）**：`gcc -c` 生成的 `.o` 文件，以及打包而成的静态库 `.a`，尚未决定最终虚拟内存地址，依赖链接器拼装与重定位。
2. **`ET_EXEC`（值 `2`，固定基址可执行文件）**：传统非 PIE 的 Linux 可执行程序，虚拟加载基址在链接阶段写死（例如经典的 `0x400000`）。
3. **`ET_DYN`（值 `3`，共享目标文件）**：既是动态共享库（`.so`，类比 Windows `.dll`），也是现代默认开启 **PIE（Position-Independent Executable）** 的 Linux 可执行程序！
4. **`ET_CORE`（值 `4`，核心转储文件）**：进程崩溃时由内核落盘的 Core Dump，完整保存了当时的虚拟内存段与寄存器快照，可供 `gdb` 事后还原现场。

### 1.2 历史渊源与横向对比：COFF vs. Windows PE vs. ELF

原视频专门花篇幅对比了 **COFF 与 ELF**。理清这段演进史，就能把第 6 课的 PE 和本课的 ELF 融会贯通：

- 上世纪 80 年代，Unix System V 推出 **COFF（Common Object File Format）** 取代简陋的 `a.out`。COFF 头部尺寸偏固定、元数据扩展困难、对动态共享库（Shared Library）的支持非常笨拙。
- 随后两条技术路线分道扬镳：
  - **微软路线**：Windows NT 团队保留 COFF 作为目标文件（`.obj`）基础，在其外层套上 DOS Stub、NT Optional Header 与 16 个 Data Directories，演进出 **PE/COFF** 格式；
  - **Unix/Linux 路线**：AT&T 与 System V ABI 委员会直接设计了 COFF 的继任者 **ELF**，全面拥抱可扩展元数据、原生位置无关代码（PIC/PIE）以及清晰的“链接/执行双视图”。

| 对比维度 | **COFF（传统）** | **Windows PE（PE/COFF）** | **Linux ELF** |
| :--- | :--- | :--- | :--- |
| **文件魔数** | 无统一魔数（直接以 2 字节 Machine ID 开头） | `MZ`（`4D 5A`）+ `PE\0\0`（`50 45 00 00`） | `\x7fELF`（`7F 45 4C 46`） |
| **结构视图设计** | 单一节表视图 | 单一节表视图（Section Header 同时负责链接与内存映射） | **独创双视图**：Section（链接视图）与 Segment（执行视图）彻底解耦 |
| **动态链接机制** | 支持极弱 | 导入表 / 导出表（IAT / EAT）+ `LoadLibrary` | `.dynamic` + `.dynsym` + PLT / GOT + `PT_INTERP` 动态链接器 |
| **跨架构与扩展性** | 头部较固定，扩展受限 | 主要面向 Windows 生态（x86/x64/ARM64） | 极强：原生支持 32/64 位、大小端序、几乎所有 CPU（x86/ARM/MIPS/RISC-V） |
| **移除节表能否运行** | 不适用 | 不能（加载器依赖节表映射镜像） | **可以正常运行！**（Linux 内核执行时完全不看节头表） |

---

## 二、ELF 的灵魂设计：链接视图（Linking View）与执行视图（Execution View）

学习 ELF 最容易卡壳的地方，是搞混 **Segment（段）** 和 **Section（节）**。其实只需记住一句话：**它们是对同一堆磁盘字节的两种不同“切分视角”**。

- **链接视图（Linking View）**：面向**编译器、静态链接器（`ld`）、调试器和逆向分析师**。通过文件尾部的 **节头表（Section Header Table）**，把字节流精细切分为几十个功能单一的 **Section（节）**，例如机器码放 `.text`、常量放 `.rodata`、符号名放 `.symtab`。对于 `.o` 目标文件，只有链接视图（没有程序头表）。
- **执行视图（Execution View）**：面向**操作系统内核（`execve` 系统调用）与动态链接器**。内核在加载程序时根本不关心某段字节是 `.init`、`.plt` 还是 `.text`——内核只关心**内存页保护权限（读 R / 写 W / 执行 X）**！因此链接器会把所有具备相同权限的相邻 Section 打包合并成一个粗粒度的 **Segment（段）**，登记在紧随 ELF Header 之后的 **程序头表（Program Header Table）** 中。

```text
          链接视图 (Linking View)                     执行视图 (Execution View)
        （供 ld / readelf / IDA / GDB）              （供 Linux 内核 execve 装载）
      +-------------------------------+          +-------------------------------+
0x00  |       ELF Header (64B)        |          |       ELF Header (64B)        |
      +-------------------------------+          +-------------------------------+
0x40  |   Program Header Table (可选)  |          |   Program Header Table (必需)  |
      +-------------------------------+          +-------------------------------+
      | .interp / .dynsym / .rela.*   |   --->   |  Segment 02: PT_LOAD  (R--)   |
      +-------------------------------+          +-------------------------------+
      | .init / .plt / .text / .fini  |   --->   |  Segment 03: PT_LOAD  (R-X)   |
      +-------------------------------+          +-------------------------------+
      | .rodata / .eh_frame           |   --->   |  Segment 04: PT_LOAD  (R--)   |
      +-------------------------------+          +-------------------------------+
      | .init_array / .dynamic / .got |   --->   |  Segment 05: PT_LOAD  (RW-)   |
      | .data / (.bss 磁盘占 0 字节)   |          |   (内存加载时末尾补零 .bss)     |
      +-------------------------------+          +-------------------------------+
      | .comment / .symtab / .strtab  |          |   不映射到进程虚拟内存          |
      | Section Header Table (必需)    |          |   (内核装载时完全忽略)          |
      +-------------------------------+          +-------------------------------+
```

用 Mermaid 流程图再看清三大头部表与双视图的索引关系：

```mermaid
flowchart LR
    EH["ELF Header (偏移 0x00, 64 字节)"]
    EH -->|"e_phoff 指向程序头表"| PHT["Program Header Table (执行视图 / Segment)"]
    EH -->|"e_shoff 指向节头表"| SHT["Section Header Table (链接视图 / Section)"]

    PHT --> SEG1["PT_LOAD (R-X 可执行代码段)"]
    PHT --> SEG2["PT_LOAD (R-- 只读数据段)"]
    PHT --> SEG3["PT_LOAD (RW- 可读写数据段)"]
    PHT --> SEG4["PT_INTERP 与 PT_DYNAMIC"]

    SHT --> SEC1[".init, .plt, .text, .fini"]
    SHT --> SEC2[".rodata, .eh_frame"]
    SHT --> SEC3[".init_array, .dynamic, .got, .data, .bss"]
    SHT --> SEC4[".symtab, .strtab, .shstrtab (仅静态分析/调试)"]

    SEG1 -.->|"按页权限聚合映射"| SEC1
    SEG2 -.->|"按页权限聚合映射"| SEC2
    SEG3 -.->|"按页权限聚合映射"| SEC3
```

> [!TIP]
> **逆向视角衔接（遭遇“无节头表”的加固/混淆 ELF 样本怎么办？）**：由于 Linux 内核执行 ELF 时只读取 **ELF Header** 和 **Program Header Table**，某些加壳器（如定制 UPX）或反逆向样本会故意把 `e_shoff`、`e_shnum` 清零，甚至彻底删掉节头表，导致 `readelf -S` 报错 `There are no sections in this file.`，让只依赖节名的简易脚本失效。但只要你理解双视图机制，就能通过 **`readelf -l` 枚举 `PT_LOAD` 与 `PT_DYNAMIC`** 直接定位代码段入口、动态符号表（`DT_SYMTAB`）和字符串表（`DT_STRTAB`），轻松还原分析视野！

---

## 三、逐字段精读三大核心头部结构（以 ELF-64 为例）

Linux 标准头文件 `/usr/include/elf.h` 精准定义了全部结构体。下面逐一拆解逆向分析最常用的三大核心结构。

### 3.1 ELF Header（`Elf64_Ehdr`，固定 64 字节）

```c
// 定义于 /usr/include/elf.h（64 位 ELF 文件头，总大小 64 字节）
typedef struct {
    unsigned char e_ident[16]; // [0x00] 魔数(7f 45 4c 46)、位宽(EI_CLASS)、字节序(EI_DATA)、ABI 等
    uint16_t      e_type;      // [0x10] 文件类型：1=ET_REL, 2=ET_EXEC, 3=ET_DYN, 4=ET_CORE
    uint16_t      e_machine;   // [0x12] CPU 架构：0x03=x86, 0x3E=x86-64, 0x28=ARM, 0xB7=AArch64
    uint32_t      e_version;   // [0x14] ELF 版本，固定为 1 (EV_CURRENT)
    uint64_t      e_entry;     // [0x18] 程序入口点虚拟地址（注意：是 _start 而非 main！）
    uint64_t      e_phoff;     // [0x20] Program Header Table 的文件偏移（常见为 0x40，紧跟本头）
    uint64_t      e_shoff;     // [0x28] Section Header Table 的文件偏移（通常位于文件最末尾）
    uint32_t      e_flags;     // [0x30] 架构相关标志位（x86-64 通常为 0）
    uint16_t      e_ehsize;    // [0x34] ELF Header 自身大小（64 位为 64 字节，32 位为 52 字节）
    uint16_t      e_phentsize; // [0x36] 每个程序头表项大小（64 位为 56 字节）
    uint16_t      e_phnum;     // [0x38] 程序头表项数量
    uint16_t      e_shentsize; // [0x3A] 每个节头表项大小（64 位为 64 字节）
    uint16_t      e_shnum;     // [0x3C] 节头表项数量
    uint16_t      e_shstrndx;  // [0x3E] 节名字符串表 (.shstrtab) 在节头表中的下标索引
} Elf64_Ehdr;
```

重点留意 `e_ident[16]` 的前 7 个关键字节：
- `e_ident[0..3]`：`0x7F, 'E', 'L', 'F'`（魔数）；
- `e_ident[4]`（`EI_CLASS`）：`1` 表示 32 位（`ELF32`），`2` 表示 64 位（`ELF64`）；
- `e_ident[5]`（`EI_DATA`）：`1` 表示小端序（`ELFDATA2LSB`，x86/x64 常见），`2` 表示大端序（`ELFDATA2MSB`，常见于部分网络设备 MIPS/PowerPC 固件）；
- `e_ident[6]`（`EI_VERSION`）：固定为 `1`（`EV_CURRENT`），表示当前 ELF 头部版本。

### 3.2 Program Header Table（`Elf64_Phdr`，每项 56 字节）

```c
// 定义于 /usr/include/elf.h（64 位程序头表项，总大小 56 字节）
typedef struct {
    uint32_t p_type;   // [0x00] 段类型：PT_LOAD(1), PT_DYNAMIC(2), PT_INTERP(3), PT_GNU_STACK 等
    uint32_t p_flags;  // [0x04] 内存页权限位掩码：PF_X(1), PF_W(2), PF_R(4)
    uint64_t p_offset; // [0x08] 该段数据在磁盘文件中的起始字节偏移
    uint64_t p_vaddr;  // [0x10] 该段映射到进程虚拟内存中的起始地址 (VMA)
    uint64_t p_paddr;  // [0x18] 物理地址（现代带 MMU 操作系统通常忽略，值与 p_vaddr 相同）
    uint64_t p_filesz; // [0x20] 该段在磁盘文件中实际占用的字节数
    uint64_t p_memsz;  // [0x28] 该段加载到内存后占用的字节数（>= p_filesz）
    uint64_t p_align;  // [0x30] 对齐粒度（PT_LOAD 通常为页大小 0x1000 即 4KB）
} Elf64_Phdr;
```

这里暗藏一个极精妙的底层设计：**为什么 `p_memsz` 会大于 `p_filesz`？**
当程序声明了一个巨大的未初始化全局数组（例如 `unsigned char buf[4096];`），它存放在 `.bss` 节中。如果在磁盘文件里老老实实塞 4096 个 `0x00` 字节纯属浪费空间！于是 ELF 只把 `.data` 等有初值的数据写入文件（计入 `p_filesz`），而把 `.bss` 的尺寸叠加到 `p_memsz` 中。内核加载该 `PT_LOAD` 段时，会直接把 `[p_vaddr + p_filesz, p_vaddr + p_memsz)` 这段多出来的内存**自动清零**！

### 3.3 Section Header Table（`Elf64_Shdr`，每项 64 字节）与逆向必看节清单

每个节头由 `sh_name`（指向 `.shstrtab` 中的字符串偏移）、`sh_type`（如 `SHT_PROGBITS`、`SHT_NOBITS`、`SHT_SYMTAB`）、`sh_flags`（`A` 分配、`W` 可写、`X` 可执行）、`sh_addr`、`sh_offset`、`sh_size` 等字段组成。逆向 Linux 二进制时，以下核心节必须如数家珍：

| 节名（Section） | 常见权限 | 核心存放内容与逆向分析关注点 |
| :--- | :---: | :--- |
| **`.text`** | `AX` | 主程序可执行机器指令，静态反汇编的主战场 |
| **`.rodata`** | `A` | 只读常量（字符串字面量、`const` 全局数组、`switch` 跳转表），交叉引用定位核心逻辑的突破口 |
| **`.data`** | `WA` | 已初始化且非零的全局/静态变量，既占磁盘空间也可在运行期读写 |
| **`.bss`** | `WA` | 未初始化（或初始化为 0）的全局/静态变量；类型为 `SHT_NOBITS`，**磁盘占 0 字节** |
| **`.plt` / `.got`** | `AX` / `WA` | 外部共享库函数（如 `libc` 中的 `printf`）的动态调用跳板与运行时真实函数地址表 |
| **`.init_array` / `.fini_array`** | `WA` | 函数指针数组：分别在 **`main()` 之前**（`__attribute__((constructor))`）和退出时自动执行，常被加壳器或反调试逻辑用来藏匿初始化代码 |
| **`.dynsym` / `.dynstr`** | `A` | 动态链接必需的导入/导出符号表，即使执行了 `strip` 命令也**无法删除** |
| **`.symtab` / `.strtab`** | 无 `A` | 完整编译符号表（含内部函数名、全局变量名），仅用于调试，发布版通常被 `strip` 剥离 |

---

## 四、动手实操：本地编译 ELF + `readelf` 剖析 + 手写 Python 解析器

### 4.1 实验一：编译最小教学 ELF 并对照真实 `readelf` 输出

我们编写一份极简 C 程序 `elf_demo.c`，特意涵盖 `.rodata`、`.data`、`.bss`（4096 字节大数组）和 `.text` 四类典型数据：

```c
// 文件名：elf_demo.c
#include <stdio.h>

// .rodata：只读常量字符串
const char *g_banner = "ELF Internals Demo";

// .data：已初始化的全局变量（占用磁盘空间）
int g_initialized = 0x11223344;

// .bss：未初始化的全局变量（不占磁盘，加载时由内核零填充）
unsigned char g_large_bss[4096];

// .text：可执行机器指令
int compute_sum(int a, int b) {
    return a + b + g_initialized;
}

int main(void) {
    g_large_bss[0] = (unsigned char)compute_sum(1, 2);
    printf("%s -> result=0x%x, bss[0]=0x%x\n",
           g_banner, compute_sum(1, 2), g_large_bss[0]);
    return 0;
}
```

在 Ubuntu Linux x86-64 本地编译运行并用 `file` 与 `readelf` 检验：

```bash
gcc -O0 elf_demo.c -o elf_demo
./elf_demo
file elf_demo
readelf -h elf_demo     # 查看 ELF Header
readelf -l elf_demo     # 查看 Program Header Table（执行视图）与节到段的映射
readelf -S elf_demo     # 查看 Section Header Table（链接视图）
```

实际运行与 `readelf` 关键摘录输出如下：

```text
$ ./elf_demo
ELF Internals Demo -> result=0x11223347, bss[0]=0x47

$ file elf_demo
elf_demo: ELF 64-bit LSB pie executable, x86-64, version 1 (SYSV), dynamically linked,
interpreter /lib64/ld-linux-x86-64.so.2, for GNU/Linux 3.2.0, not stripped

$ readelf -h elf_demo
ELF Header:
  Magic:   7f 45 4c 46 02 01 01 00 00 00 00 00 00 00 00 00
  Class:                             ELF64
  Data:                              2's complement, little endian
  Type:                              DYN (Position-Independent Executable file)
  Machine:                           Advanced Micro Devices X86-64
  Entry point address:               0x1060
  Start of program headers:          64 (bytes into file)
  Start of section headers:          14144 (bytes into file)
  Size of this header:               64 (bytes)
  Size of program headers:           56 (bytes)
  Number of program headers:         13
  Size of section headers:           64 (bytes)
  Number of section headers:         31
  Section header string table index: 30

$ readelf -l elf_demo (关键段节选)
Program Headers:
  Type           Offset             VirtAddr           FileSiz            MemSiz              Flags
  INTERP         0x0000000000000318 0x0000000000000318 0x000000000000001c 0x000000000000001c  R
      [Requesting program interpreter: /lib64/ld-linux-x86-64.so.2]
  LOAD           0x0000000000000000 0x0000000000000000 0x0000000000000640 0x0000000000000640  R
  LOAD           0x0000000000001000 0x0000000000001000 0x00000000000001e1 0x00000000000001e1  R E
  LOAD           0x0000000000002000 0x0000000000002000 0x0000000000000150 0x0000000000000150  R
  LOAD           0x0000000000002db8 0x0000000000003db8 0x0000000000000268 0x0000000000001288  RW
  GNU_STACK      0x0000000000000000 0x0000000000000000 0x0000000000000000 0x0000000000000000  RW
  GNU_RELRO      0x0000000000002db8 0x0000000000003db8 0x0000000000000248 0x0000000000000248  R

 Section to Segment mapping:
   03     .init .plt .plt.got .plt.sec .text .fini
   04     .rodata .eh_frame_hdr .eh_frame
   05     .init_array .fini_array .dynamic .got .data .bss
   12     .init_array .fini_array .dynamic .got
```

请重点品味上面的真实数据：
1. 第 4 个 `LOAD` 段（编号 `05`，权限 `RW`）的 **`FileSiz = 0x268`**，而 **`MemSiz = 0x1288`**，两者差值 `0x1288 - 0x268 = 0x1020`（4128 字节），精确对应我们在 C 代码里定义的 4096 字节 `g_large_bss` 数组（外加少量编译器对齐与系统 `.bss` 变量）！
2. 观察该段的 `Offset = 0x2db8` 与 `VirtAddr = 0x3db8`，两者并不相等（差值 `0x1000`），且页内偏移同模（`0x2db8 % 0x1000 == 0x3db8 % 0x1000 == 0xdb8`），这正是 `mmap` 按 4KB 内存页对齐映射的铁律。

### 4.2 实验二：手写纯 Python 标准库 ELF-64 解析器（附安全特征检测）

为了彻底吃透每一字节偏移，下面不依赖任何第三方库（仅用 Python 内置 `struct`），手写一个完整可运行的 ELF-64 解析器 `mini_elf_parser.py`：

```python
#!/usr/bin/env python3
"""极简 64 位小端序 ELF 解析器（仅使用 Python 标准库 struct）"""
import struct
import sys

# 常见 ELF 文件类型映射表（对应 e_type 字段）
ELF_TYPES = {
    0: "ET_NONE (未知类型)",
    1: "ET_REL (可重定位目标文件 .o)",
    2: "ET_EXEC (固定基址可执行文件)",
    3: "ET_DYN (共享库 .so 或 PIE 可执行文件)",
    4: "ET_CORE (核心转储文件)",
}

# 常见程序头段类型映射表（对应 p_type 字段）
PT_TYPES = {
    0: "PT_NULL",
    1: "PT_LOAD",
    2: "PT_DYNAMIC",
    3: "PT_INTERP",
    4: "PT_NOTE",
    6: "PT_PHDR",
    0x6474E550: "PT_GNU_EH_FRAME",
    0x6474E551: "PT_GNU_STACK",
    0x6474E552: "PT_GNU_RELRO",
    0x6474E553: "PT_GNU_PROPERTY",
}

def decode_pflags(flags: int) -> str:
    """将 p_flags 位掩码转换为 R/W/X 权限字符串"""
    r = "R" if (flags & 0x4) else "-"
    w = "W" if (flags & 0x2) else "-"
    x = "X" if (flags & 0x1) else "-"
    return f"{r}{w}{x}"

def read_cstr(buf: bytes, offset: int) -> str:
    """从字节流指定偏移读取以 '\0' 结尾的 C 字符串"""
    end = buf.find(b"\x00", offset)
    if end == -1:
        return ""
    return buf[offset:end].decode("utf-8", errors="replace")

def parse_elf64(path: str) -> None:
    with open(path, "rb") as f:
        data = f.read()

    # 1. 校验 ELF 魔数与基础识别字节（e_ident 前 16 字节）
    if len(data) < 64 or data[:4] != b"\x7fELF":
        raise ValueError("不是合法的 ELF 文件（魔数不匹配）")

    ei_class = data[4]  # 1=32位, 2=64位
    ei_data = data[5]   # 1=小端序, 2=大端序
    if ei_class != 2 or ei_data != 1:
        raise ValueError("本教学脚本仅解析 64 位小端序 (ELF64 LSB) 文件")

    # 2. 按 Elf64_Ehdr 结构解包剩余 48 字节（< 表示小端序，H=u16, I=u32, Q=u64）
    ehdr_fmt = "<HHIQQQIHHHHHH"
    (
        e_type, e_machine, e_version, e_entry,
        e_phoff, e_shoff, e_flags, e_ehsize,
        e_phentsize, e_phnum, e_shentsize, e_shnum, e_shstrndx
    ) = struct.unpack_from(ehdr_fmt, data, 16)

    print("=== [1] ELF Header (Elf64_Ehdr) ===")
    print(f"文件类型 (e_type)      : {ELF_TYPES.get(e_type, hex(e_type))}")
    print(f"目标架构 (e_machine)   : 0x{e_machine:x} ({'x86-64' if e_machine == 0x3E else '其他'})")
    print(f"程序入口 (e_entry)     : 0x{e_entry:x}")
    print(f"程序头表偏移/数量      : 0x{e_phoff:x} / {e_phnum} 项 (每项 {e_phentsize} 字节)")
    print(f"节头表偏移/数量        : 0x{e_shoff:x} / {e_shnum} 项 (每项 {e_shentsize} 字节)")
    print(f"节名字符串表索引       : {e_shstrndx}")

    # 3. 解析 Program Header Table（执行视图，每项 56 字节）
    print("\n=== [2] Program Headers (执行视图 / 关键段) ===")
    phdr_fmt = "<IIQQQQQQ"
    nx_enabled = False
    relro_found = False

    for i in range(e_phnum):
        off = e_phoff + i * e_phentsize
        p_type, p_flags, p_offset, p_vaddr, _, p_filesz, p_memsz, _ = struct.unpack_from(phdr_fmt, data, off)
        name = PT_TYPES.get(p_type, f"0x{p_type:x}")
        perm = decode_pflags(p_flags)

        if p_type == 0x6474E551:  # PT_GNU_STACK：无可执行位即开启 NX
            nx_enabled = (p_flags & 0x1) == 0
        if p_type == 0x6474E552:  # PT_GNU_RELRO：支持重定位只读保护
            relro_found = True

        if name in ("PT_INTERP", "PT_LOAD", "PT_DYNAMIC", "PT_GNU_STACK", "PT_GNU_RELRO"):
            extra = ""
            if name == "PT_INTERP":
                extra = f" -> 解释器: {read_cstr(data, p_offset)}"
            elif name == "PT_LOAD" and p_memsz > p_filesz:
                extra = f" (含 0x{p_memsz - p_filesz:x} 字节零填充 .bss)"
            print(f"  [{i:02d}] {name:<14} Perm={perm} Off=0x{p_offset:04x} "
                  f"VAddr=0x{p_vaddr:04x} FileSz=0x{p_filesz:04x} MemSz=0x{p_memsz:04x}{extra}")

    # 4. 解析 Section Header Table（链接视图，每项 64 字节）
    print("\n=== [3] Section Headers (链接视图 / 核心节节选) ===")
    if e_shoff == 0 or e_shnum == 0:
        print("  [提示] 节头表缺失或已被抹除（不影响 Linux 内核依据程序头表运行该文件）")
    else:
        shdr_fmt = "<IIQQQQIIQQ"
        # 先定位 .shstrtab 节，以便把 sh_name 偏移翻译为可读字符串
        shstr_hdr_off = e_shoff + e_shstrndx * e_shentsize
        _, _, _, _, shstr_off, shstr_size, _, _, _, _ = struct.unpack_from(shdr_fmt, data, shstr_hdr_off)
        shstrtab = data[shstr_off : shstr_off + shstr_size]

        interesting = {".interp", ".text", ".rodata", ".data", ".bss", ".init_array", ".dynamic", ".got", ".symtab"}
        for i in range(e_shnum):
            off = e_shoff + i * e_shentsize
            sh_name, sh_type, sh_flags, sh_addr, sh_offset, sh_size, *_ = struct.unpack_from(shdr_fmt, data, off)
            sec_name = read_cstr(shstrtab, sh_name)
            if sec_name in interesting:
                print(f"  [{i:02d}] {sec_name:<12} Type=0x{sh_type:x} VAddr=0x{sh_addr:04x} "
                      f"Off=0x{sh_offset:04x} Size=0x{sh_size:04x}")

    # 5. 输出基础安全缓解特征摘要
    print("\n=== [4] ELF 安全特征快速核验 ===")
    print(f"  PIE (位置无关可执行): {'已启用 (ET_DYN)' if e_type == 3 else '未启用 (ET_EXEC)'}")
    print(f"  NX  (栈不可执行)    : {'已启用 (PT_GNU_STACK 无 X)' if nx_enabled else '未启用或缺失'}")
    print(f"  RELRO (重定位只读)  : {'检测到 PT_GNU_RELRO' if relro_found else '未检测到'}")

if __name__ == "__main__":
    if len(sys.argv) != 2:
        print(f"用法: python3 {sys.argv[0]} <elf_binary>")
        sys.exit(1)
    parse_elf64(sys.argv[1])
```

运行 `python3 mini_elf_parser.py elf_demo` 的实测输出：

```text
=== [1] ELF Header (Elf64_Ehdr) ===
文件类型 (e_type)      : ET_DYN (共享库 .so 或 PIE 可执行文件)
目标架构 (e_machine)   : 0x3e (x86-64)
程序入口 (e_entry)     : 0x1060
程序头表偏移/数量      : 0x40 / 13 项 (每项 56 字节)
节头表偏移/数量        : 0x3740 / 31 项 (每项 64 字节)
节名字符串表索引       : 30

=== [2] Program Headers (执行视图 / 关键段) ===
  [01] PT_INTERP      Perm=R-- Off=0x0318 VAddr=0x0318 FileSz=0x001c MemSz=0x001c -> 解释器: /lib64/ld-linux-x86-64.so.2
  [02] PT_LOAD        Perm=R-- Off=0x0000 VAddr=0x0000 FileSz=0x0640 MemSz=0x0640
  [03] PT_LOAD        Perm=R-X Off=0x1000 VAddr=0x1000 FileSz=0x01e1 MemSz=0x01e1
  [04] PT_LOAD        Perm=R-- Off=0x2000 VAddr=0x2000 FileSz=0x0150 MemSz=0x0150
  [05] PT_LOAD        Perm=RW- Off=0x2db8 VAddr=0x3db8 FileSz=0x0268 MemSz=0x1288 (含 0x1020 字节零填充 .bss)
  [06] PT_DYNAMIC     Perm=RW- Off=0x2dc8 VAddr=0x3dc8 FileSz=0x01f0 MemSz=0x01f0
  [11] PT_GNU_STACK   Perm=RW- Off=0x0000 VAddr=0x0000 FileSz=0x0000 MemSz=0x0000
  [12] PT_GNU_RELRO   Perm=R-- Off=0x2db8 VAddr=0x3db8 FileSz=0x0248 MemSz=0x0248

=== [3] Section Headers (链接视图 / 核心节节选) ===
  [01] .interp      Type=0x1 VAddr=0x0318 Off=0x0318 Size=0x001c
  [16] .text        Type=0x1 VAddr=0x1060 Off=0x1060 Size=0x0171
  [18] .rodata      Type=0x1 VAddr=0x2000 Off=0x2000 Size=0x0040
  [21] .init_array  Type=0xe VAddr=0x3db8 Off=0x2db8 Size=0x0008
  [23] .dynamic     Type=0x6 VAddr=0x3dc8 Off=0x2dc8 Size=0x01f0
  [24] .got         Type=0x1 VAddr=0x3fb8 Off=0x2fb8 Size=0x0048
  [25] .data        Type=0x1 VAddr=0x4000 Off=0x3000 Size=0x0020
  [26] .bss         Type=0x8 VAddr=0x4020 Off=0x3020 Size=0x1020
  [28] .symtab      Type=0x2 VAddr=0x0000 Off=0x3050 Size=0x03c0

=== [4] ELF 安全特征快速核验 ===
  PIE (位置无关可执行): 已启用 (ET_DYN)
  NX  (栈不可执行)    : 已启用 (PT_GNU_STACK 无 X)
  RELRO (重定位只读)  : 检测到 PT_GNU_RELRO
```

---

## 五、逆向分析视角与安全防御审计要点

拿到一个未知的 Linux ELF 样本（例如安全审计目标或可疑静态二进制），资深分析师通常会按以下优先级快速画像：

1. **查 `e_entry` 与 `.init_array`**：不要以为程序一启动就执行 `main()`！内核把控制权交给 `e_entry` 指向的 `_start`，由 C 运行时（`__libc_start_main`）先依次调用 **`.init_array`** 里的全部构造函数，最后才轮到 `main()`。逆向审计时务必同步检查 `.init_array`，防止漏掉提前执行的反调试或环境初始化代码。
2. **查 `PT_INTERP` 与 `readelf -d`（`.dynamic`）**：若没有 `PT_INTERP` 段，说明它是**静态链接（Statically Linked）**二进制文件（体积较大、所有库函数代码直接打包进 `.text`，在 IDA 中需要加载 FLIRT 签名辅助识别）；若有 `PT_INTERP`，可立即查看 `NEEDED` 条目明确其外部共享库依赖。
3. **蓝队二进制加固核验（`checksec` 底层原理）**：安全审计中常用的 `checksec` 工具，本质上就是读取我们在脚本第 4 步中提取的 ELF 元数据：
   - **NX（Non-Executable Stack）**：检查 `PT_GNU_STACK` 的 `p_flags` 是否去掉了 `PF_X`（仅 `RW`），防止栈上注入机器码被直接执行；
   - **PIE（配合系统 ASLR）**：检查 `e_type == ET_DYN`，让每次运行的代码段基址随机化；
   - **Full RELRO**：不仅存在 `PT_GNU_RELRO` 段，且 `.dynamic` 表中包含 `DT_BIND_NOW`（或 `DF_1_NOW`），强制动态链接器在启动时解析完所有函数指针并将整个 `.got` 锁死为只读，彻底堵死延迟绑定 GOT 覆写风险；
   - **Stack Canary**：检查 `.dynsym` 中是否存在 `__stack_chk_fail` 符号引用。

> [!TIP]
> **逆向视角衔接（快速验证“无节头表可运行”原理）**：你可以把刚编译的 `elf_demo` 复制一份，用 Python 将其 ELF Header 中的 `e_shoff`（偏移 `40..48`）、`e_shnum`（`60..62`）、`e_shstrndx`（`62..64`）全部覆写为 `0`。实测结果非常震撼：`readelf -S` 会显示 `There are no sections in this file.`，但终端直接执行该副本，依然完整打印 `ELF Internals Demo -> result=0x11223347, bss[0]=0x47`！这正是双视图架构最直观的证明。

### 5.1 剖析与编写 ELF 解析工具时的高频避坑点

在日常静态分析 Linux 二进制、修改二进制补丁或自研 ELF 扫描与安全检测脚本时，以下三个细节最容易踩坑：

> [!WARNING]
> **常见坑点与避坑指南**：
> 1. **切勿混淆文件偏移（`p_offset`）与虚拟内存地址（`p_vaddr`）**：如前面 `elf_demo` 实测所示，`.data` 的虚拟地址是 `0x4000`，但它在磁盘文件里的偏移却是 `0x3000`！若在十六进制编辑器中修改常量或计算静态地址，必须使用所属 `PT_LOAD` 段的换算公式：`FileOffset = p_offset + (VAddr - p_vaddr)`。
> 2. **切勿看到 `ET_DYN` 就断定“它一定是 `.so` 动态库”**：现代 Ubuntu/Debian/Fedora 的 GCC 默认开启 `-fPIE -pie`，导致普通可执行程序的 `e_type` 同样是 `ET_DYN`。区分 PIE 可执行程序与 `.so` 共享库，应检查是否存在 **`PT_INTERP`** 段以及 `.dynamic` 中的 **`DF_1_PIE`** 标志位。
> 3. **小心 `Elf32_Phdr` 与 `Elf64_Phdr` 的字段顺序陷阱**：许多手写解析器从 32 位迁移到 64 位时只把字段宽度翻倍，却忽略了 ABI 为满足 8 字节内存对齐而调整了结构体布局——在 32 位 `Elf32_Phdr` 中，`p_flags` 排在倒数第 2 位（偏移 `0x18`）；而在 64 位 `Elf64_Phdr` 中，`p_flags` 被提前到了第 2 位（偏移 `0x04`，紧跟 `p_type`）！写解析代码务必严格对照 `/usr/include/elf.h`。

---

## 课后动手小练习

### 练习 1：虚拟地址到磁盘文件偏移的手工精确换算
参考本文第四节 `elf_demo` 的 `readelf -l` 实测输出：
- 第 3 号 `PT_LOAD` 段（`R-X`）：`Offset = 0x1000`，`VirtAddr = 0x1000`，`FileSiz = 0x01e1`
- 第 5 号 `PT_LOAD` 段（`RW-`）：`Offset = 0x2db8`，`VirtAddr = 0x3db8`，`FileSiz = 0x0268`，`MemSiz = 0x1288`

假设你在反汇编器中看到（未加 PIE 随机基址的相对虚拟地址）：
1. 全局变量 `g_initialized` 位于虚拟地址 `0x4010`；
2. 未初始化数组 `g_large_bss` 位于虚拟地址 `0x4040`。

请问：这两个地址各自落在哪个 `PT_LOAD` 段中？它们在磁盘文件 `elf_demo` 中的精确字节偏移分别是多少？

<details><summary>点击查看参考答案与解析</summary>

1. **判断所属 `PT_LOAD` 段**：
   第 5 号 `PT_LOAD` 段的虚拟地址覆盖范围为 `[0x3db8, 0x3db8 + 0x1288) = [0x3db8, 0x5040)`，因此 `0x4010` 和 `0x4040` 都落在该 `RW-` 数据段内。
2. **计算 `0x4010`（`g_initialized`）的文件偏移**：
   先检查它是否在磁盘文件映射范围内：`0x4010 - 0x3db8 = 0x258 < FileSiz (0x268)`，说明它在磁盘上有真实字节存储！
   代入换算公式：
   `FileOffset = p_offset + (VAddr - p_vaddr) = 0x2db8 + (0x4010 - 0x3db8) = 0x2db8 + 0x258 = 0x3010`。
   （你用十六进制工具查看 `elf_demo` 文件的 `0x3010` 处，就能直接看到小端序字节 `44 33 22 11`！）
3. **计算 `0x4040`（`g_large_bss`）的文件偏移**：
   检查差值：`0x4040 - 0x3db8 = 0x288 >= FileSiz (0x268)`！
   这说明 **`0x4040` 位于 `.bss` 零填充区，在磁盘文件上根本不存在对应的字节偏移**！它完全是在 `execve` 加载该段进内存时，由 Linux 内核根据 `MemSiz > FileSiz` 临时分配并清零出来的。

</details>

### 练习 2：为什么 `strip` 删不掉 `.dynsym`？
在生产环境发布 Linux 二进制程序时，开发者经常运行 `strip --strip-all my_app` 来减小体积并增加逆向难度。请结合本文对双视图和节表的讲解回答：
1. `strip` 命令主要移除了哪些节？为什么移除后程序依然可以正常运行？
2. 为什么即使执行了 `strip --strip-all`，我们依然能用 `readelf --dyn-syms my_app` 看到 `printf`、`malloc` 等库函数名？

<details><summary>点击查看参考答案与解析</summary>

1. **`strip` 移除的对象与可运行原因**：
   `strip` 主要删除了 `.symtab`（静态符号表）、`.strtab`（对应字符串表）以及 `.debug_*` 调试信息节。观察第四节 `readelf -S` 输出可以看到，`.symtab` 与 `.strtab` 的 `Flags` 列均**不包含 `A`（ALLOC，即不加载到内存）**，也未被任何 `PT_LOAD` 段包含。因为 Linux 内核运行时只依赖 `PT_LOAD` 与动态链接信息，所以剥离它们丝毫不影响程序执行。
2. **为何 `.dynsym` 无法被剥离**：
   动态链接可执行程序在启动时，必须由动态链接器（`ld-linux-x86-64.so.2`）按**符号名称**去 `libc.so.6` 等共享库中查找 `printf`、`malloc` 的真实内存地址并填入 `.got`。因此 `.dynsym` 和 `.dynstr` 带有 `A`（ALLOC）标志，被打包在第一个只读 `PT_LOAD` 段中映射进内存，属于运行时必需数据，`strip` 绝不能删除它们。这也为逆向分析师留下了通过外部 API 调用链反推程序行为的可靠线索！

</details>

### 练习 3：动手扩展 `mini_elf_parser.py` 检测 Full RELRO 与 Stack Canary
尝试在本地运行本文的 `elf_demo.c` 和 `mini_elf_parser.py`，并完成一个小改造：
1. 分别使用默认参数 `gcc elf_demo.c -o demo_pie` 与禁用 PIE 参数 `gcc -no-pie elf_demo.c -o demo_nopie` 编译，运行 `mini_elf_parser.py` 对比两者的 `e_type` 与 `e_entry` 差异；
2. 思考：如何进一步扩展 `mini_elf_parser.py`，让它不仅能检测到 `PT_GNU_RELRO`（Partial RELRO），还能区分程序是否开启了更严格的 **Full RELRO**？（提示：查阅 `PT_DYNAMIC` 指向的 `Elf64_Dyn` 数组中的 `DT_BIND_NOW` 或 `DT_FLAGS_1` 中的 `DF_1_NOW`）。
3. 思考：如何继续扩展 `mini_elf_parser.py` 来自动检测二进制是否启用了 **Stack Canary**？请说明基于节头表（`.dynsym`/`.dynstr`）与无节头表场景（`PT_DYNAMIC`）的检测思路，并说明为什么用默认参数编译本文的 `elf_demo.c` 时可能检测不到它。

<details><summary>点击查看参考答案与解析</summary>

1. **PIE vs 非 PIE 对比实测现象**：
   - 默认编译（`demo_pie`）：`e_type` 为 `ET_DYN (3)`，`e_entry` 是相对于加载基址的小偏移（如 `0x1060`），`PT_LOAD` 的起始 `VAddr` 从 `0x0000` 起算；
   - 关闭 PIE 编译（`demo_nopie`）：`e_type` 变为 `ET_EXEC (2)`，`e_entry` 变为写死的绝对虚拟地址（x86-64 传统默认在 `0x4010xx` 附近），`PT_LOAD` 的 `VAddr` 也变为 `0x400000` 起算的绝对地址。
2. **检测 Full RELRO 的实现思路**：
   - 在遍历 `Program Headers` 找到 `PT_DYNAMIC` 段后，记录其 `p_offset` 和 `p_filesz`；
   - 按 16 字节一组（`struct.unpack_from("<qQ", data, off)`，对应 `d_tag` 和 `d_val`）遍历 `Elf64_Dyn` 动态条目表，直到遇到 `d_tag == 0`（`DT_NULL`）；
   - 如果同时满足存在 `PT_GNU_RELRO` **且**在动态表中找到了 `d_tag == 24`（`DT_BIND_NOW`）、或 `d_tag == 30`（`DT_FLAGS`）且 `(d_val & 0x8)`（`DF_BIND_NOW`）、或 `d_tag == 0x6ffffffb`（`DT_FLAGS_1`）且 `(d_val & 0x1)`（`DF_1_NOW`），即可判定为 **Full RELRO**；否则仅为 **Partial RELRO**！
3. **检测 Stack Canary 的实现思路与编译触发条件**：
   - **常规路径（有节头表时解析 `.dynsym` 与 `.dynstr`）**：在节头表中查找 `sh_type == 11`（`SHT_DYNSYM`，即 `.dynsym`），根据其 `sh_link` 下标定位关联的动态字符串表 `.dynstr`；随后按每项 24 字节（`Elf64_Sym`，格式 `"<IBBHQQ"`，首字段为 `st_name`）遍历 `.dynsym` 全部条目，用 `read_cstr(dynstr, st_name)` 还原符号名，若匹配到 `__stack_chk_fail`（或部分平台上的 `__stack_chk_guard`），即判定启用了 **Stack Canary**。
   - **无节头表兜底路径（解析 `PT_DYNAMIC`）**：当节头表被抹除时，可从 `PT_DYNAMIC` 表中读取 `d_tag == 6`（`DT_SYMTAB`）和 `d_tag == 5`（`DT_STRTAB`）对应的虚拟地址，借助 `PT_LOAD` 段的 `FileOffset = p_offset + (VAddr - p_vaddr)` 换算回文件偏移后继续检索 `__stack_chk_fail` 符号。
   - **实测注意事项**：GCC 默认的 `-fstack-protector-strong` 仅在函数内存在局部数组/取地址等高风险栈变量时才插入 Canary，而本文 `elf_demo.c` 的数组均定义在全局区，因此默认编译可能不会引用 `__stack_chk_fail`；验证扩展脚本时可使用 `gcc -fstack-protector-all elf_demo.c -o demo_canary` 强制全函数插桩进行对比测试。

</details>

<!-- NEXT_STEP_NAV_START -->
---

> ⬅️ 上一课：[逆向工程师必通的调用约定](./07-calling-conventions-for-reverse-engineering-gods.md) ｜ 📖 [本课目录](./README.md) ｜ ➡️ 下一课：[底层 C 数据类型（中）：结构体内存布局与浮点数的二进制及汇编本质](./09-low-level-c-data-types-structs-floats-and-doubles.md)
