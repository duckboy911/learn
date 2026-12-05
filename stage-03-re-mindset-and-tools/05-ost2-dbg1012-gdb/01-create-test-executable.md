# 模块 1：编译带调试符号与无符号测试可执行文件（OST2 Dbg1012 — Module 1: Create Test Executable）

> 📍 **当前位置**：[首页](../../README.md) › [🧭 通关向导](../../LEARNING-PATH.md) › [阶段 3](../README.md) › [3.5 GDB 动态调试系统课（OST2 Dbg1012）](./README.md) › 第 1 / 9 课

> | 项目 | 内容 |
> | :--- | :--- |
> | **所属阶段** | [阶段 3：建立逆向思维 + 核心免费工具（Ghidra / GDB）](../README.md) |
> | **所属课程** | [3.5 OST2 系统课 — Debuggers 1012: Introductory GDB](./README.md)（第 1 / 9 课） |
> | **原课程直达** | [OST2 Dbg1012: Introductory GDB（Xeno Kovah 主讲）](https://p.ost2.fyi/courses/course-v1:OpenSecurityTraining2+Dbg1012_IntroGDB+2024_v1/about) |
> | **时长 / 范围** | OST2 官网课程模块（Module 1: Create Test Executable） |
> | **前置知识** | Linux 基础终端命令、阶段 1 C 语言基础（函数、指针、`argc`/`argv`）、基本编译链接概念 |
> | **资料溯源与严谨度标注** | 基于本集 OST2 官方课程大纲元数据与对应核心逆向/编译调试技术原理编写；文中的测试源码、编译产物对比与 Binutils 输出均在 Ubuntu 24.04 x86-64（GCC 13.3 + GDB 15）下本地自编译等价教学示例实测验证，原课逐帧画面与具体演示偏移请对照原课程视频 |

---

## 本节学习目标

学完本课后，你将能够：

1. 理解在学习 **GDB（GNU Debugger）** 之前，为什么必须亲手编译出**“带 DWARF 调试符号”“无调试信息但保留符号表”“完全剥离符号（Stripped）”**等对照测试样本。
2. 熟练使用 `gcc` 的 `-g`、`-O0`/`-O2`、`-s`、`-no-pie` 等关键编译选项，以及 `strip`、`objcopy` 工具，从同一份 C 源码生成多组教学用 ELF 可执行文件。
3. 清晰区分 ELF 文件中三类极易混淆的信息：**DWARF 调试节（`.debug_*`）**、**静态符号表（`.symtab`）**与**动态符号表（`.dynsym`）**，明确各自的用途及是否会被 `strip` 删除。
4. 能够熟练运用 `file`、`readelf`、`nm`、`objdump` 四个 Linux Binutils 侦察工具，快速判断任意未知 ELF 二进制文件的架构、PIE 状态、符号保留程度以及编译器优化特征。
5. 掌握**分离调试符号（Separate Debug Info / `.gnu_debuglink`）**的制作方法，为下一课在 GDB 中加载可执行文件与外部符号文件打下坚实基础。

---

## 核心英文术语对照表

| 英文术语 | 中文含义 | 本课核心理解 |
| :--- | :--- | :--- |
| **GDB (GNU Debugger)** | GNU 调试器 | Linux 与类 Unix 平台最核心的免费命令行动态调试器，支持源码级与汇编级双视图调试 |
| **ELF (Executable and Linkable Format)** | 可执行与可链接格式 | Linux 下可执行程序、目标文件（`.o`）和共享库（`.so`）的标准二进制文件格式 |
| **DWARF** | DWARF 调试信息格式 | 嵌入在 `.debug_*` 节中的调试元数据，记录机器指令到源码文件名、行号、局部变量及数据类型的映射 |
| **Symbol Table (`.symtab`)** | 静态符号表 | 记录程序内部自定义函数名、全局变量名及其地址的 ELF 节；不加 `-g` 时仍默认存在，但会被 `strip` 删除 |
| **Dynamic Symbol Table (`.dynsym`)** | 动态符号表 | 记录程序运行时需要动态链接器解析的外部库函数符号（如 `printf`、`strlen`）；无法被 `strip` 删除 |
| **Stripped Binary** | 去除符号的二进制 | 经过 `strip` 或 `-s` 处理、移除了 `.symtab` 与 `.debug_*` 节的可执行文件，是真实逆向实战中的常态 |
| **Optimization Level (`-O0` / `-O2`)** | 编译器优化等级 | 控制编译器是否做函数内联、寄存器复用、尾调用优化等；`-O0` 保留原始逻辑便于初学，`-O2` 更贴近真实发布程序 |
| **PIE (Position-Independent Executable)** | 位置无关可执行文件 | 现代 Linux GCC 默认开启的安全机制，使程序加载基址可配合 ASLR 随机化，ELF 类型标记为 `DYN` 而非 `EXEC` |
| **Build ID** | 构建唯一标识 | 编译器自动写入 `.note.gnu.build-id` 节的哈希值，用于精确校验剥离后的二进制文件与独立 `.debug` 符号文件是否匹配 |
| **Separate Debug Info (`.gnu_debuglink`)** | 分离调试信息 | 将 `.debug_*` 符号剥离到独立 `.debug` 文件并在主程序写入链接指针的技术，兼顾发布体积小与事后可调试 |
| **Toolchain / Binutils** | 工具链 / 二进制工具集 | 包含 `gcc`、`ld`、`readelf`、`objdump`、`nm`、`strip`、`objcopy` 的整套底层编译与静态分析工具 |
| **Tail Call Optimization** | 尾调用优化 | `-O2` 常见优化之一：函数末尾调用另一函数时直接用 `jmp` 跳转而非 `call` + `ret`，会改变调用栈形态 |

---

## 一、为什么学 GDB 的第一步是自己编译测试程序？

在 OST2 **Dbg1012: Introductory GDB** 的课程设计中，主讲人 Xeno Kovah 并没有一上来就抛给你一个黑盒恶意样本或复杂 Crackme，而是先带你从零创建可控的测试可执行文件。这背后有极强的教学与逆向方法论考量：

1. **建立“源码 ↔ 机器码 ↔ 调试器视图”的精确锚点**：当你同时拥有 C 源码、带调试信息的版本以及剥离符号的版本时，你可以在 GDB 里亲眼看到“有符号时 GDB 替你做了哪些翻译”以及“没符号时哪些信息会瞬间消失”。
2. **打破新手最常见的认知误区**：很多初学者以为只要编译时不加 `-g`，生成的程序就没有任何函数名了；或者以为 `strip` 之后连 `printf` 都会消失。亲手用同一份 C 代码编译出对照组并用工具拆开检查，这些误解会被一次性彻底清除。
3. **贯穿整套 9 课实验的统一靶场**：我们在本课编写并编译的多组可执行文件（`lab_debug`、`lab_nodebug`、`lab_stripped`、`lab_opt2`、`lab_nopie`、`lab_split`），将在下一课（加载二进制与启动参数）以及后续的断点、寄存器、内存检查与单步调试课程中持续复用。

下面是本课从同一份 C 源码构建多组对照 ELF 产物并进行静态验证的完整实验流转图：

```mermaid
flowchart LR
    SRC["gdb_lab.c\n统一教学 C 源码"] --> DEBUG["gcc -g -O0\nlab_debug\n含 DWARF 与 symtab"]
    SRC --> NODEBUG["gcc -O0\nlab_nodebug\n无 DWARF 但含 symtab"]
    SRC --> OPT2["gcc -O2\nlab_opt2\n开启优化并保留 symtab"]
    SRC --> NOPIE["gcc -g -O0 -no-pie\nlab_nopie\n固定虚拟地址"]
    NODEBUG --> STRIP["strip --strip-all\nlab_stripped\n仅剩 dynsym"]
    DEBUG --> SPLIT["objcopy 拆分符号\nlab_split + lab_split.debug"]
    DEBUG --> INSPECT["Binutils 静态验证\nfile / readelf / nm / objdump"]
    NODEBUG --> INSPECT
    STRIP --> INSPECT
    SPLIT --> INSPECT
```

---

## 二、环境准备与工具链确认

本课程所有实操均在 **Linux x86-64** 环境下完成（原生 Ubuntu/Debian 虚拟机、WSL2 Ubuntu 或 Docker 容器均可）。如果你正在使用 Windows，强烈建议安装 WSL2 Ubuntu 或在 VirtualBox/VMware 中准备一台 Linux 学习机。

先在终端检查 `gcc`、`gdb` 与 Binutils 工具是否已经就绪：

```bash
# 1. 查看系统架构（本教材以 x86_64 为例）
uname -m

# 2. 检查编译器、调试器与常用静态分析工具路径
which gcc gdb readelf objdump nm file strip objcopy

# 3. 查看 GCC 与 GDB 版本号
gcc --version | head -n 1
gdb --version | head -n 1
```

如果上述命令提示找不到 `gcc` 或 `gdb`，在 Debian / Ubuntu 系列系统下执行一条命令即可补齐整套环境：

```bash
# 更新软件源并安装编译工具链（含 gcc/binutils）和 gdb
sudo apt update && sudo apt install -y build-essential gdb file
```

在我们的本地验证环境（Ubuntu 24.04 x86-64）中，工具版本输出如下：

```text
x86_64
gcc (Ubuntu 13.3.0-6ubuntu2~24.04) 13.3.0
GNU gdb (Ubuntu 15.0.50.20240403-0ubuntu1) 15.0.50.20240403-git
```

> [!NOTE]
> 如果你使用的是 ARM64 Linux（例如 Apple Silicon Mac 上的 Linux 虚拟机），本课的 `gcc`、`strip`、`readelf`、`nm` 与符号表概念 **100% 通用**；唯一区别在于 `objdump` 反汇编出的指令是 AArch64 汇编而非 x86-64 汇编。

---

## 三、编写统一的教学测试源码 `gdb_lab.c`

为了同时服务好**符号观察（全局变量 `.data`/`.bss`、多函数调用）**、**下一课的命令行参数传递（`argc`/`argv`）**以及**后续模块的单步调试与寄存器观察**，我们创建一个独立实验目录 `~/ost2_gdb_lab`，并编写一份简洁、无害且信息密度恰到好处的 C 程序 `gdb_lab.c`：

```bash
# 创建独立的实验工作目录并进入
mkdir -p ~/ost2_gdb_lab && cd ~/ost2_gdb_lab
```

将以下源码保存为 `gdb_lab.c`（附逐行中文注释）：

```c
#include <stdio.h>   // 提供 printf、fprintf、stderr 等标准 I/O 声明
#include <stdlib.h>  // 提供 atoi 字符串转整数函数声明
#include <string.h>  // 提供 strlen 字符串长度计算函数声明

/* 全局已初始化变量：编译后落入 .data 节，nm 中标记为 D */
int g_magic_seed = 0x1337;

/* 全局零初始化变量：编译后落入 .bss 节，nm 中标记为 B */
int g_run_count = 0;

/* 根据用户名字符串与倍率参数，计算一个确定性的 31 位正整数校验标签 */
int compute_tag(const char *name, int factor) {
    int acc = g_magic_seed;       // 读取全局种子作为初始累加器
    size_t len = strlen(name);    // 调用 libc 的 strlen 获取输入长度

    // 遍历用户名每个字节，执行简单的乘法与异或混合运算
    for (size_t i = 0; i < len; i++) {
        acc = (acc * 31) ^ (unsigned char)name[i];
    }

    // 若倍率为正数，则额外叠加一个偏移值（用于后续观察条件分支）
    if (factor > 0) {
        acc += factor * 17;
    }

    g_run_count++;                // 修改全局计数器（方便后续练习内存观察与 watchpoint）
    return acc & 0x7fffffff;      // 屏蔽最高符号位，确保返回非负整数
}

/* 将计算结果按固定格式输出到标准输出 */
void print_banner(const char *user, int tag) {
    printf("[OST2-GDB-Lab] User: %s | Factor-Tag: 0x%08x (runs=%d)\n",
           user, tag, g_run_count);
}

/* 主入口函数：接收命令行参数 argv[1]（用户名）与可选参数 argv[2]（倍率） */
int main(int argc, char *argv[]) {
    // 参数不足时向标准错误流打印用法提示并返回退出码 1
    if (argc < 2) {
        fprintf(stderr, "Usage: %s <username> [factor]\n", argv[0]);
        return 1;
    }

    const char *username = argv[1];               // 必填参数：用户名字符串
    int factor = (argc >= 3) ? atoi(argv[2]) : 1; // 可选参数：倍率，默认 1

    int tag = compute_tag(username, factor);      // 调用核心计算函数
    print_banner(username, tag);                  // 调用打印函数

    return 0;                                     // 正常退出，返回状态码 0
}
```

这份不到 50 行的 C 程序刻意安排了逆向分析中最常见的全部基础元素：
- **两类全局数据**：`g_magic_seed`（非零初值 → `.data`）与 `g_run_count`（初值为 0 → `.bss`）；
- **三个自定义函数**：`main`、`compute_tag`、`print_banner`（均落入 `.text`）；
- **四个外部动态库调用**：`strlen`、`atoi`、`fprintf`、`printf`（落入 `.dynsym` 与 PLT/GOT）；
- **命令行参数与返回码分支**：无参数返回 `1`，有参数计算并打印结果后返回 `0`。

---

## 四、用 GCC 编译多组对照可执行文件

现在我们用不同的编译参数与后处理命令，从**同一份 `gdb_lab.c`** 生成 6 组特征鲜明的对照样本：

```bash
# 1. 带完整 DWARF 调试信息 + 关闭优化（初学 GDB 的黄金标准样本）
gcc -g -O0 -Wall -Wextra -o lab_debug gdb_lab.c

# 2. 不加 -g（无 DWARF 源码映射），但未 strip（仍保留 .symtab 函数与全局变量符号）
gcc -O0 -Wall -Wextra -o lab_nodebug gdb_lab.c

# 3. 剥离所有静态符号表与调试信息（模拟真实逆向中最常见的 stripped 二进制）
cp lab_nodebug lab_stripped
strip --strip-all lab_stripped

# 4. 开启常规发布优化 -O2（保留符号，专门用于对比 -O0 与 -O2 汇编差异）
gcc -O2 -Wall -Wextra -o lab_opt2 gdb_lab.c

# 5. 关闭 PIE（仅限本地教学对比固定地址 0x401xxx 与 PIE 相对偏移 0x1xxx）
gcc -g -O0 -no-pie -Wall -Wextra -o lab_nopie gdb_lab.c

# 6. 制作“分离调试符号”组合：主程序 lab_split（stripped）+ 独立符号文件 lab_split.debug
objcopy --only-keep-debug lab_debug lab_split.debug          # 仅抽取 DWARF 与符号到 .debug 文件
cp lab_debug lab_split                                       # 复制一份主程序
strip --strip-debug --strip-unneeded lab_split               # 从主程序剥离调试节与多余符号
objcopy --add-gnu-debuglink=lab_split.debug lab_split        # 在主程序写入指向 .debug 的链接节
```

先试运行 `lab_debug`，确认程序行为符合预期，并观察不同产物的文件体积差异：

```bash
# 查看各编译产物的体积对比
ls -lh lab_*

# 正常传入两个参数运行
./lab_debug Alice 3

# 不传参数运行，并检查退出码 $?
./lab_debug
echo "exit=$?"
```

真实运行输出如下：

```text
-rwxrwxr-x 1 user user  20K Dec  5 08:18 lab_debug
-rwxrwxr-x 1 user user  16K Dec  5 08:18 lab_nodebug
-rwxrwxr-x 1 user user  19K Dec  5 08:18 lab_nopie
-rwxrwxr-x 1 user user  16K Dec  5 08:18 lab_opt2
-rwxrwxr-x 1 user user  15K Dec  5 08:18 lab_split
-rwxrwxr-x 1 user user 8.0K Dec  5 08:18 lab_split.debug
-rwxrwxr-x 1 user user  15K Dec  5 08:18 lab_stripped

[OST2-GDB-Lab] User: Alice | Factor-Tag: 0x4d914400 (runs=1)
Usage: ./lab_debug <username> [factor]
exit=1
```

### 关键 GCC 编译选项速查表

| 编译选项 | 作用说明 | 逆向与调试视角下的实际效果 |
| :--- | :--- | :--- |
| **`-g` / `-g3`** | 生成默认级别（或含宏定义的最高级别）DWARF 调试信息 | GDB 可显示 C 源码行号（`list`）、局部变量名、结构体定义与精确函数原型 |
| **`-O0`** | 关闭编译器优化（GCC 默认值） | 几乎每条 C 语句独立对应几条汇编，局部变量老老实实保存在栈帧 `[rbp-0x...]` 中，极易对照阅读 |
| **`-O2`** | 开启主流发行版默认优化 | 出现省略栈帧指针（无 `push rbp`）、函数内联、尾调用 `jmp`、`atoi` 替换为 `strtol` 等激进变换 |
| **`-s`** | 链接阶段直接等价于执行 `strip` | 一步生成 Stripped 二进制（`gcc -O2 -s` 是 Linux 生产发布软件的经典组合） |
| **`-no-pie`** | 禁用位置无关可执行文件（生成 `ET_EXEC`） | 代码段地址固定在 `0x401000` 附近，静态偏移等于运行时虚拟地址（仅用于对比理解 PIE 机制） |
| **`-Wall -Wextra`** | 开启常见与额外编译器警告 | 尽早捕获未初始化变量、类型截断等缺陷，养成严谨的 C 编码习惯 |

---

## 五、深度剖析：`lab_debug`、`lab_nodebug` 与 `lab_stripped` 的底层差异

很多新手以为“带符号”和“无符号”只有两种状态，其实 ELF 文件中的符号与调试信息天然分为**三个层级**。下面的 ASCII 结构图直观对比了三组编译产物在 ELF 节（Section）上的取舍：

```text
+--------------------------------+--------------------------------+--------------------------------+
|   lab_debug  (gcc -g -O0)      |   lab_nodebug  (gcc -O0)       |   lab_stripped  (strip 后)     |
|   体积: ~20 KB                 |   体积: ~16 KB                 |   体积: ~15 KB                 |
+--------------------------------+--------------------------------+--------------------------------+
| [运行时必需节]                 | [运行时必需节]                 | [运行时必需节]                 |
|  .text   (机器指令代码)        |  .text   (机器指令代码)        |  .text   (机器指令代码)        |
|  .rodata (字符串常量)          |  .rodata (字符串常量)          |  .rodata (字符串常量)          |
|  .data / .bss (全局变量)       |  .data / .bss (全局变量)       |  .data / .bss (全局变量)       |
|  .dynsym / .dynstr (动态符号)  |  .dynsym / .dynstr (动态符号)  |  .dynsym / .dynstr (动态符号)  |
|  .plt / .got (动态链接跳板)    |  .plt / .got (动态链接跳板)    |  .plt / .got (动态链接跳板)    |
+--------------------------------+--------------------------------+--------------------------------+
| [静态符号层 - 可被 strip 删除] | [静态符号层 - 可被 strip 删除] |                                |
|  .symtab (main/compute_tag 等) |  .symtab (main/compute_tag 等) |        (已被彻底移除)          |
|  .strtab (符号名称字符串表)    |  .strtab (符号名称字符串表)    |                                |
+--------------------------------+--------------------------------+--------------------------------+
| [DWARF 调试层 - 仅 -g 生成]    |                                |                                |
|  .debug_info  (类型/变量树)    |                                |                                |
|  .debug_line  (指令<->源码行)  |        (未生成)                |        (未生成)                |
|  .debug_str / .debug_abbrev    |                                |                                |
+--------------------------------+--------------------------------+--------------------------------+
```

现在我们用 4 个经典 Linux Binutils 工具亲手验证这张图里的每一个细节！

### 5.1 用 `file` 一秒识别基础属性与符号状态

```bash
# 批量检测 5 个编译产物的文件类型、PIE 状态、BuildID 与符号提示
file lab_debug lab_nodebug lab_stripped lab_nopie lab_split
```

真实输出（为了便于阅读，已保留全部关键字段）：

```text
lab_debug:    ELF 64-bit LSB pie executable, x86-64, ..., dynamically linked, BuildID[sha1]=820a359dcf..., with debug_info, not stripped
lab_nodebug:  ELF 64-bit LSB pie executable, x86-64, ..., dynamically linked, BuildID[sha1]=f07710d6d6..., not stripped
lab_stripped: ELF 64-bit LSB pie executable, x86-64, ..., dynamically linked, BuildID[sha1]=f07710d6d6..., stripped
lab_nopie:    ELF 64-bit LSB executable, x86-64, ..., dynamically linked, BuildID[sha1]=d392776d37..., with debug_info, not stripped
lab_split:    ELF 64-bit LSB pie executable, x86-64, ..., dynamically linked, BuildID[sha1]=820a359dcf..., stripped
```

请仔细品味末尾那几个单词的精准含义：
- **`with debug_info, not stripped`**（`lab_debug`）：既有 `.debug_*` DWARF 信息，又有 `.symtab` 静态符号表。
- **`not stripped`**（`lab_nodebug`）：没有 `with debug_info`，但依然保留了 `.symtab` 静态符号表！
- **`stripped`**（`lab_stripped`）：既没有 DWARF，也没有 `.symtab`。
- **`pie executable` vs `executable`**（`lab_debug` vs `lab_nopie`）：开启 PIE 时是 `pie executable`，关闭 PIE 时是普通 `executable`。
- **相同的 `BuildID[sha1]`**：注意 `lab_debug` 与 `lab_split` 拥有**完全一致的 Build ID**（`820a359dcf...`），因为 `lab_split` 是从 `lab_debug` 剥离出来的；这正是调试器校验独立 `.debug` 文件合法性的核心凭据。

### 5.2 用 `readelf` 核验 ELF 节表与入口点类型

```bash
# 1. 对比 PIE 与非 PIE 的 ELF 文件头类型（Type）和入口点地址（Entry point）
readelf -h lab_debug | grep -E "Type:|Entry point"
readelf -h lab_nopie | grep -E "Type:|Entry point"

# 2. 筛选查看四组文件的符号节与调试节
echo "=== lab_debug ==="
readelf -S lab_debug | grep -E "symtab|dynsym|strtab|debug"
echo "=== lab_nodebug ==="
readelf -S lab_nodebug | grep -E "symtab|dynsym|strtab|debug"
echo "=== lab_stripped ==="
readelf -S lab_stripped | grep -E "symtab|dynsym|strtab|debug"
echo "=== lab_split ==="
readelf -S lab_split | grep -E "symtab|dynsym|strtab|debug|gnu_debuglink"
```

真实输出如下：

```text
  Type:                              DYN (Position-Independent Executable file)
  Entry point address:               0x10c0
  Type:                              EXEC (Executable file)
  Entry point address:               0x4010b0

=== lab_debug ===
  [ 6] .dynsym           DYNSYM           00000000000003d8  000003d8
  [28] .debug_aranges    PROGBITS         0000000000000000  0000303f
  [29] .debug_info       PROGBITS         0000000000000000  0000306f
  [30] .debug_abbrev     PROGBITS         0000000000000000  000034aa
  [31] .debug_line       PROGBITS         0000000000000000  00003652
  [32] .debug_str        PROGBITS         0000000000000000  00003752
  [33] .debug_line_str   PROGBITS         0000000000000000  00003a1d
  [34] .symtab           SYMTAB           0000000000000000  00003af8
  [35] .strtab           STRTAB           0000000000000000  00003f18
  [36] .shstrtab         STRTAB           0000000000000000  00004161

=== lab_nodebug ===
  [ 6] .dynsym           DYNSYM           00000000000003d8  000003d8
  [28] .symtab           SYMTAB           0000000000000000  00003040
  [29] .strtab           STRTAB           0000000000000000  00003460
  [30] .shstrtab         STRTAB           0000000000000000  000036a9

=== lab_stripped ===
  [ 6] .dynsym           DYNSYM           00000000000003d8  000003d8
  [28] .shstrtab         STRTAB           0000000000000000  0000303f

=== lab_split ===
  [ 6] .dynsym           DYNSYM           00000000000003d8  000003d8
  [28] .gnu_debuglink    PROGBITS         0000000000000000  00003040
  [29] .shstrtab         STRTAB           0000000000000000  00003054
```

仔细看 `.shstrtab`（Section Header String Table，存放节名称本身的表）和 `.dynsym`：哪怕彻底 `strip`，这两者依然存在；而在 `lab_split` 中，多出了一个仅有 20 字节的 `.gnu_debuglink` 节，里面记录了外置符号文件名 `lab_split.debug` 及其 CRC32 校验和。

### 5.3 用 `nm` 对比静态符号表与动态符号表

```bash
# 1. 查看 lab_nodebug 中的自定义符号（证明不加 -g 依然有函数和全局变量名！）
nm lab_nodebug | grep -E "main|compute_tag|print_banner|g_magic_seed|g_run_count"

# 2. 对 stripped 二进制执行普通 nm（读取 .symtab，必然失败）
nm lab_stripped

# 3. 对 stripped 二进制执行 nm -D（读取 .dynsym 动态符号表，依然完整！）
nm -D lab_stripped | grep -E "printf|fprintf|atoi|strlen|__libc_start_main"
```

真实输出如下：

```text
# nm lab_nodebug 的关键输出：
00000000000011a9 T compute_tag
0000000000004010 D g_magic_seed
000000000000402c B g_run_count
                 U __libc_start_main@GLIBC_2.34
0000000000001276 T main
000000000000123c T print_banner

# nm lab_stripped 的输出：
nm: lab_stripped: no symbols

# nm -D lab_stripped 的输出：
                 U atoi@GLIBC_2.2.5
                 U fprintf@GLIBC_2.2.5
                 U __libc_start_main@GLIBC_2.34
                 U printf@GLIBC_2.2.5
                 U strlen@GLIBC_2.2.5
```

`nm` 输出中间那一列单字母代码非常实用，建议随手记住四个高频字母：
- **`T`**（Text）：位于 `.text` 代码段的全局函数（如 `main`、`compute_tag`、`print_banner`）；
- **`D`**（Data）：位于 `.data` 节的已初始化全局变量（`g_magic_seed`）；
- **`B`**（BSS）：位于 `.bss` 节的零初始化全局变量（`g_run_count`）；
- **`U`**（Undefined）：本文件未定义、运行时需由外部共享库（如 `libc.so.6`）动态解析的导入符号。

> [!TIP]
> **逆向视角衔接（1）：为什么面对 Stripped 样本，Ghidra 与 GDB 依然能看到 `printf`、`strcmp`、`fopen`？**
> 因为只要程序采用动态链接（Dynamically Linked），操作系统动态链接器（`ld-linux-x86-64.so.2`）在加载程序时必须通过 `.dynsym` + `.rela.plt` 查找 `libc` 中对应库函数的真实内存地址。**如果连 `.dynsym` 也删掉，程序本身根本无法运行！** 因此，逆向工程师在分析无符号样本时，第一招往往就是查看 `.dynsym`（在 Ghidra 里对应 **Imports** 窗口，在 GDB 里对应 `@plt` 桩函数）以及交叉引用，顺藤摸瓜还原出关键业务逻辑。

### 5.4 用 `objdump` 直观对比 `-g -O0` 与 `-O2` 的反汇编差距

让我们把 `print_banner` 函数在 `lab_debug`（`-g -O0`）与 `lab_opt2`（`-O2`）下的反汇编代码摆在一起看：

```bash
# 查看带源码交错显示的 -g -O0 版本（-S 需要 DWARF 调试信息支持）
objdump -d -S -M intel --disassemble=print_banner lab_debug

# 查看开启 -O2 优化后的同一函数
objdump -d -M intel --disassemble=print_banner lab_opt2
```

真实输出对比（已精简头部空节信息）：

```asm
; === lab_debug (-g -O0)：源码与汇编逐行对应，保留完整栈帧 ===
000000000000123c <print_banner>:
void print_banner(const char *user, int tag) {
    123c: endbr64                                ; Intel CET 间接跳转着陆点保护指令
    1240: push   rbp                             ; 保存调用者栈底指针
    1241: mov    rbp,rsp                         ; 建立当前函数栈帧
    1244: sub    rsp,0x10                        ; 在栈上分配 16 字节局部空间
    1248: mov    QWORD PTR [rbp-0x8],rdi         ; 将第 1 个参数 user 存入栈槽 [rbp-0x8]
    124c: mov    DWORD PTR [rbp-0xc],esi         ; 将第 2 个参数 tag 存入栈槽 [rbp-0xc]
    printf("[OST2-GDB-Lab] User: %s | Factor-Tag: 0x%08x (runs=%d)\n",
    124f: mov    ecx,DWORD PTR [rip+0x2dd7]      ; # 402c <g_run_count> -> 第 4 参数 ecx
    1255: mov    edx,DWORD PTR [rbp-0xc]         ; 从栈槽取 tag -> 第 3 参数 edx
    1258: mov    rax,QWORD PTR [rbp-0x8]         ; 从栈槽取 user
    125c: mov    rsi,rax                         ; user -> 第 2 参数 rsi
    125f: lea    rax,[rip+0xda2]                 ; 加载 .rodata 格式字符串地址
    1266: mov    rdi,rax                         ; 格式字符串 -> 第 1 参数 rdi
    1269: mov    eax,0x0                         ; 变参函数约定：清零 eax（0 个向量参数）
    126e: call   1090 <printf@plt>               ; 调用 printf
    1273: nop
    1274: leave                                  ; 恢复栈帧（等价 mov rsp,rbp; pop rbp）
    1275: ret                                    ; 返回调用者

; === lab_opt2 (-O2)：省略栈帧、纯寄存器传参、安全加固与尾调用优化 ===
0000000000001290 <print_banner>:
    1290: endbr64                                ; CET 保护着陆点
    1294: mov    r8d,DWORD PTR [rip+0x2d91]      ; # 402c <g_run_count> -> 第 5 参数 r8d
    129b: mov    rdx,rdi                         ; user 直接从 rdi 移入第 3 参数 rdx（不落栈！）
    129e: mov    ecx,esi                         ; tag 直接从 esi 移入第 4 参数 ecx
    12a0: xor    eax,eax                         ; 清零 eax（比 mov eax,0 指令字节更短）
    12a2: lea    rsi,[rip+0xd5f]                 ; 格式字符串 -> 第 2 参数 rsi
    12a9: mov    edi,0x2                         ; _FORTIFY_SOURCE 标志位 -> 第 1 参数 edi
    12ae: jmp    10a0 <__printf_chk@plt>         ; 尾调用优化：直接 jmp 跳转，不再 call + ret！
```

> [!TIP]
> **逆向视角衔接（2）：从 `-O2` 汇编看现代编译器的“变形术”与安全加固**
> 对比上面两段汇编，你可以一次性看懂真实逆向中四个极常见的现象：
> 1. **省略帧指针（Frame Pointer Omission）**：`-O2` 下没有 `push rbp; mov rbp, rsp`，整个函数不碰栈内存；
> 2. **尾调用优化（Tail Call Optimization）**：末尾不是 `call` + `ret`，而是直接 `jmp __printf_chk@plt`，在反编译器或调试器单步跟踪时要留意“跳转即返回”；
> 3. **编译器安全加固（`_FORTIFY_SOURCE`）**：Ubuntu GCC 在 `-O2` 下自动将 `printf` 替换为带格式串安全检查的 `__printf_chk`（以及将 `fprintf` 替换为 `__fprintf_chk`），这就是为什么防御性编译规范强烈建议生产软件启用优化与安全加固选项；
> 4. **库函数等价替换**：如果你用 `objdump -d -M intel --disassemble=main lab_opt2` 查看 `main`，还会发现连 `atoi(argv[2])` 都被编译器直接展开成了 `strtol(argv[2], NULL, 10)`！

---

## 六、常见坑点与避坑指南

> [!WARNING]
> **初学编译测试可执行文件时最容易踩的 4 个坑**：
>
> 1. **误把“没加 `-g`”当成“已经 `strip`”**：`gcc -o app app.c` 只是没有生成 `.debug_*` 源码行号信息，`.symtab` 里的所有自定义函数名仍然完整暴露；只有显式加上 `-s` 或执行 `strip` 后，才是真正的无符号（Stripped）二进制。
> 2. **编译 `-g` 后移动或删除了 `.c` 源文件**：DWARF 调试节（`.debug_line` / `.debug_info`）里保存的**并不是源码全文副本**，而是源码文件的路径索引与行号映射表。如果你把 `gdb_lab.c` 改名或删掉，后续在 GDB 里输入 `list` 会报错 `No such file or directory`（需通过 GDB 的 `directory` 或 `set substitute-path` 重新映射路径）。
> 3. **困惑于 PIE 静态偏移与运行时地址不一致**：现代 Linux GCC 默认开启 **PIE**，导致 `nm`/`objdump` 看到的 `main` 地址是类似 `0x1276` 的**文件相对偏移**，而在 GDB 运行后看到的则是 `0x555555555276`（基址 `0x555555554000 + 0x1276`）。本课编译 `lab_nopie` 仅用于对比理解重定位原理；**在真实软件开发与部署中，切勿为了方便调试而关闭 PIE、NX、Stack Canary、Full RELRO 等操作系统/编译器安全缓解机制**。
> 4. **把 `lab_debug` 与 `lab_nodebug` 混用做符号分离**：用 `objcopy --only-keep-debug` 提取 `.debug` 文件时，主程序与 `.debug` 文件**必须源自同一次编译构建**（确保 Build ID 与代码段偏移 100% 一致），否则 GDB 会拒绝匹配或将符号错位到错误地址上。

---

## 课后动手小练习

### 练习 1：亲自验证“删除源文件对 `-g` 产物的影响”

将 `~/ost2_gdb_lab/gdb_lab.c` 临时重命名为 `gdb_lab.c.bak`，然后分别运行 `objdump -d -S -M intel --disassemble=print_banner lab_debug` 和 `nm lab_debug | grep print_banner`。观察哪些信息消失了，哪些信息依然存在？最后记得把文件名改回 `gdb_lab.c`。

<details>
<summary>点击查看参考答案与解析</summary>

1. **实验命令**：
   ```bash
   cd ~/ost2_gdb_lab
   mv gdb_lab.c gdb_lab.c.bak
   objdump -d -S -M intel --disassemble=print_banner lab_debug
   nm lab_debug | grep print_banner
   # 实验结束后恢复源码文件名
   mv gdb_lab.c.bak gdb_lab.c
   ```
2. **现象与原理解析**：
   - `objdump -d -S` 依然能正常反汇编机器码并显示函数名 `<print_banner>`，但**不再能交错打印 C 源码行**——因为 `.debug_line` 只存了路径 `gdb_lab.c` 和行号，找不到原文件就读不到源码文本。
   - `nm lab_debug` 的输出完全不受影响，因为 `.symtab` 直接内嵌在 ELF 文件内部，不依赖外部 `.c` 文件。
   - **安全与逆向启示**：即使开发者只分发了带 `-g` 编译的二进制而未分发源码，二进制内部依然泄露了原始开发路径、局部变量名、结构体定义与行号，逆向分析成本会大幅降低。

</details>

### 练习 2：比较 `-g` 与 `-g3` 对宏定义（`#define`）的保留差异

在 `gdb_lab.c` 顶部加一行 `#define LAB_VERSION "1.0-OST2"` 并在 `print_banner` 中引用它，分别使用 `gcc -g -O0` 和 `gcc -g3 -O0` 编译，用 `readelf -S` 查看多出了哪一个 DWARF 节？

<details>
<summary>点击查看参考答案与解析</summary>

1. **编译与对比命令**：
   ```bash
   gcc -g  -O0 -o test_g1 gdb_lab.c
   gcc -g3 -O0 -o test_g3 gdb_lab.c
   readelf -S test_g1 | grep debug
   readelf -S test_g3 | grep debug
   ```
2. **预期发现**：
   - 使用 `-g3` 编译的 `test_g3` 会额外多出一个 **`.debug_macro`** 节（在较老的 DWARF 版本中为 `.debug_macinfo`），文件体积也会明显增大。
   - 普通 `-g`（等价于 `-g2`）不包含预处理器宏信息，在 GDB 中执行 `info macro LAB_VERSION` 会提示未知；而 `-g3` 允许在 GDB 中直接展开并求值 C 宏。

</details>

### 练习 3：验证 `lab_debug`、`lab_split` 与 `lab_split.debug` 的 Build ID 与 `.gnu_debuglink`

使用 `readelf -n` 查看这三个文件的 Build ID，并用 `readelf -p .gnu_debuglink lab_split` 打印 `.gnu_debuglink` 节里的字符串内容，解释为什么 GDB 能自动关联外部符号文件。

<details>
<summary>点击查看参考答案与解析</summary>

1. **验证命令**：
   ```bash
   cd ~/ost2_gdb_lab
   readelf -n lab_debug       | grep "Build ID"
   readelf -n lab_split       | grep "Build ID"
   readelf -n lab_split.debug | grep "Build ID"
   readelf -p .gnu_debuglink lab_split
   ```
2. **原理解析**：
   - `lab_debug`、`lab_split`、`lab_split.debug` 三者拥有完全相同的 `Build ID`（SHA-1 哈希值）。
   - `readelf -p .gnu_debuglink lab_split` 会输出字符串 `lab_split.debug`（紧随其后存储着该文件的 4 字节 CRC32 校验值）。
   - 当下一课我们在 GDB 中加载 `lab_split` 时，GDB 会先读取 `.gnu_debuglink`（或按 Build ID 查找 `/usr/lib/debug/.build-id/`），在同目录找到 `lab_split.debug` 并校验一致后自动加载全部调试符号！

</details>

<!-- NEXT_STEP_NAV_START -->
---

> ⬅️ 上一课：本课起点（[查看通关向导](../../LEARNING-PATH.md)） ｜ 📖 [本课目录](./README.md) ｜ ➡️ 下一课：[将二进制文件加载进 GDB 与基础启动参数](./02-loading-binaries.md)
