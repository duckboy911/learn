# 模块 2：将二进制文件加载进 GDB 与基础启动参数（OST2 Dbg1012 — Module 2: Loading Binaries into GDB）

> 📍 **当前位置**：[首页](../../README.md) › [🧭 通关向导](../../LEARNING-PATH.md) › [阶段 3](../README.md) › [3.5 GDB 动态调试系统课（OST2 Dbg1012）](./README.md) › 第 2 / 9 课

> | 项目 | 内容 |
> | :--- | :--- |
> | **所属阶段** | [阶段 3：建立逆向思维 + 核心免费工具（Ghidra / GDB）](../README.md) |
> | **所属课程** | [3.5 OST2 系统课 — Debuggers 1012: Introductory GDB](./README.md)（第 2 / 9 课） |
> | **原课程直达** | [OST2 Dbg1012: Introductory GDB（Xeno Kovah 主讲）](https://p.ost2.fyi/courses/course-v1:OpenSecurityTraining2+Dbg1012_IntroGDB+2024_v1/about) |
> | **时长 / 范围** | OST2 官网课程模块（Module 2: Loading Binaries into GDB） |
> | **前置知识** | [第 1 课：编译带调试符号与无符号测试可执行文件](./01-create-test-executable.md)（需准备好 `~/ost2_gdb_lab/` 下的 `lab_*` 样本） |
> | **资料溯源与严谨度标注** | 基于本集 OST2 官方课程大纲元数据与对应核心 GDB 调试机制编写；文中所有命令行参数、GDB 交互输出与反汇编地址均在 Ubuntu 24.04 x86-64（GDB 15）下基于第 1 课等价教学样本实测验证，原课逐帧界面与偏移请对照原课程视频 |

---

## 本节学习目标

学完本课后，你将能够：

1. 建立清晰的状态边界认知：理解把二进制文件**加载（Load）**进 GDB 与**启动进程（Run）**是两个完全不同的阶段，知道“仅加载、未运行”时哪些命令可用、哪些命令会报错。
2. 熟练掌握将 ELF 可执行文件加载进 GDB 的多种方式（命令行直接传参、`--args`、`file`、`exec-file`、`symbol-file`），并能熟练运用 `-q`、`-nx`、`-ex`、`-batch` 等高频启动选项。
3. 学会在程序运行前正确设置目标程序的命令行参数（`set args` / `show args`）与环境变量（`set environment`），彻底避开把程序参数误传给 GDB 当成 Core Dump 的经典新手错误。
4. 亲眼对比 GDB 在加载 `lab_debug`、`lab_nodebug`、`lab_stripped` 和 `lab_split` 时的行为差异，并掌握**在 Stripped 二进制尚未运行时通过 `info files` 入口点反推 `main` 偏移**的逆向起手式。
5. 掌握每次进入 GDB 时的基础逆向会话配置：将默认 AT&T 汇编语法切换为 Intel 语法（`set disassembly-flavor intel`）、关闭分页提示（`set pagination off`），并学会使用 `help` 与 `apropos` 自主检索 GDB 命令。

---

## 核心英文术语对照表

| 英文术语 | 中文含义 | 本课核心理解 |
| :--- | :--- | :--- |
| **Inferior** | 被调试目标进程 | GDB 内部对“被调试程序/进程实体”的专有称呼；仅加载文件时 Inferior 尚未分配操作系统 PID |
| **Exec File (`exec-file`)** | 可执行映像文件 | 告诉 GDB 将要执行哪一个二进制文件，但不主动加载其符号表 |
| **Symbol File (`symbol-file`)** | 符号文件 | 告诉 GDB 从哪个文件读取函数名、变量名与 DWARF 调试信息；可指向主程序或外部 `.debug` 文件 |
| **Entry Point** | 程序入口点 | ELF 文件头指定的首个执行地址（通常对应 `_start` 而非 `main`），可用 `info files` 直接查看 |
| **Command-Line Arguments (`--args` / `set args`)** | 目标程序命令行参数 | 传递给被调试程序 `main(int argc, char *argv[])` 的参数列表，需与 GDB 自身选项严格区分 |
| **Environment Variables (`set env`)** | 进程环境变量 | 目标进程启动时继承的 `KEY=VALUE` 表（如 `PATH`、`LD_PRELOAD`），可在 GDB 内独立增删 |
| **Core Dump** | 核心转储文件 | 程序崩溃时操作系统保存的内存与寄存器快照；若不用 `--args`，GDB 会把第 2 个位置参数当成 Core 文件或 PID |
| **AT&T vs Intel Syntax** | AT&T 与 Intel 汇编语法 | 两种主流 x86 汇编书写风格：GDB 默认使用 AT&T（源在前、目的在后），逆向工具普遍偏好 Intel（目的在前、源在后） |
| **GDB Init File (`.gdbinit`)** | GDB 初始化脚本 | GDB 启动时自动读取的配置文件（通常位于 `~/.gdbinit`）；传入 `-nx` 可跳过它以进入纯净原生模式 |
| **Batch Mode (`-batch`)** | 批处理模式 | 搭配 `-ex` 或 `-x` 使用，让 GDB 自动执行完指定命令后立即退出，非常适合编写自动化逆向分析脚本 |
| **Pagination** | 终端分页 | 当 GDB 输出超过一屏时暂停并提示 `--Type <RET> for more--` 的行为，常用 `set pagination off` 关闭 |
| **PLT Stub (`@plt`)** | 过程链接表桩函数 | 动态链接库函数（如 `printf@plt`）的本地跳转入口；即使二进制被 `strip`，GDB 依然能列出这些符号 |

---

## 一、先厘清核心概念：“加载（Loading）”不等于“运行（Running）”

刚接触 GDB 的学习者最常犯的一个概念混淆是：在终端敲下 `gdb ./lab_debug` 之后，以为程序已经“跑起来并停在开头了”，于是立刻敲 `info registers` 想看寄存器，或者敲 `info sharedlibrary` 想看 `libc` 加载到了哪里——结果迎面撞上一堆报错。

**必须牢记：加载二进制文件只是静态解析，此时目标进程根本还没诞生！**

当你把一个 ELF 文件加载进 GDB 时，GDB 只做了两件事：
1. 读取该 ELF 文件的文件头、程序头与节表（因此 `info files` 和静态反汇编 `disassemble` 立刻可用）；
2. 解析其中的 `.symtab`、`.dynsym` 和 `.debug_*`（或通过 `.gnu_debuglink` 加载配套 `.debug` 文件）。

至于操作系统的 `fork` + `execve` 创建子进程、内核映射栈/堆、`ld-linux` 加载 `libc.so.6` 以及为 PIE 程序分配运行基址（如 `0x555555554000`），这些都要等到**下一课（模块 3）执行 `starti` / `start` / `run`** 之后才会发生。

下面的流程图清晰展示了模块 2（静态加载与会话准备）与模块 3（启动进程）之间的准确边界：

```mermaid
flowchart TD
    START["终端启动 GDB\ngdb -q --args ./lab_debug Alice 3"] --> LOAD_ELF["步骤 1：解析 ELF 头与节表\n确定架构与 Entry Point"]
    LOAD_ELF --> LOAD_SYM["步骤 2：读取符号与 DWARF\n或自动关联 .gnu_debuglink"]
    LOAD_SYM --> STATIC_STATE["静态已加载状态（本课重点）\n无 PID / 无寄存器 / 无 libc 映射"]
    STATIC_STATE --> CONFIG["步骤 3：配置调试会话\nset args / set env / Intel 语法"]
    CONFIG --> STATIC_INSPECT["静态侦察可用命令\ninfo files / info functions / list / disas"]
    STATIC_INSPECT --> NEXT_MOD["进入下一课（模块 3）\nstarti / start / run 创建进程"]
```

我们可以马上验证“仅加载、未运行”时的状态提示：

```bash
# 使用 -nx（跳过用户自定义 .gdbinit）与 -q（安静模式）加载 lab_debug
cd ~/ost2_gdb_lab
gdb -nx -q ./lab_debug
```

在 `(gdb)` 提示符下尝试查看寄存器和已加载共享库：

```text
Reading symbols from ./lab_debug...
(gdb) info registers
The program has no registers now.
(gdb) info sharedlibrary
No shared libraries loaded at this time.
(gdb) quit
```

看到 `The program has no registers now.` 与 `No shared libraries loaded at this time.` 时不要慌张——这恰恰证明你正处于干净、安全的**静态加载阶段**，目标代码连一条指令都还没有执行（在分析可疑二进制时，先静态加载检查入口点和依赖，绝不盲目 `run`，是极其重要的安全习惯）。

---

## 二、启动 GDB 并加载二进制文件的 4 种核心方式

### 2.1 方式一：命令行直接指定路径（推荐搭配 `-q`）

直接输入 `gdb ./lab_debug` 时，GDB 默认会打印一大段 GNU GPL 版权声明与版本信息，非常占屏幕。日常使用几乎总是加上 **`-q`**（`--quiet` / `--silent`）跳过启动横幅：

```bash
# 普通启动（会输出约 15 行版权声明）
gdb ./lab_debug

# 推荐写法：安静启动，直接进入符号加载与 (gdb) 提示符
gdb -q ./lab_debug
```

### 2.2 方式二：启动时一并传入目标程序参数（`--args`）

第 1 课编写的 `lab_debug` 需要接收 `<username> [factor]` 两个参数（如 `Alice 3`）。如果你想在启动 GDB 的同一条命令里就把参数带进去，**必须加上 `--args` 标志**，并且 `--args` 必须放在所有 GDB 自身选项之后、目标程序路径之前：

```bash
# 正确写法：--args 之后的所有内容都归属于目标程序及其 argv[]
gdb -nx -q --args ./lab_debug Alice 3
```

进入 GDB 后，用 `show args` 核对参数是否已准确登记：

```text
Reading symbols from ./lab_debug...
(gdb) show args
Argument list to give program being debugged when it is started is "Alice 3".
```

如果漏写了 `--args`，直接写成 `gdb ./lab_debug Alice 3` 会发生什么？让我们看真实报错：

```bash
# 错误示范：漏写 --args
gdb -nx -q ./lab_debug Alice 3
```

真实输出：

```text
Excess command line arguments ignored. (3)
Reading symbols from ./lab_debug...
/home/user/ost2_gdb_lab/Alice: No such file or directory.
```

这是因为 GDB 命令行默认的位置参数语法是 **`gdb [选项] [可执行文件 [Core文件路径 | 进程PID]]`**！所以 GDB 把 `Alice` 当成了 Core Dump 文件路径去打开，并直接把多余的第 3 个参数 `3` 忽略掉了。

### 2.3 方式三：先启动空白 GDB，再在内部用 `file` / `exec-file` / `symbol-file` 加载

你也可以直接输入 `gdb -nx -q` 启动一个空会话，随后在 `(gdb)` 内部动态加载、切换甚至分离加载可执行文件与符号文件。这组命令的精确分工非常关键：

| GDB 内部命令 | 加载可执行映像（决定运行谁） | 加载符号与 DWARF（决定能看到什么名字） | 典型使用场景 |
| :--- | :---: | :---: | :--- |
| **`file <路径>`** | ✅ 是 | ✅ 是 | 最常用：一步加载目标程序并读取其内嵌（或 debuglink 关联）的符号；切换调试目标或重新编译后重载 |
| **`exec-file <路径>`** | ✅ 是 | ❌ 否 | 仅指定要运行的二进制文件，刻意不加载其中符号（模拟无符号视角或准备外挂外部符号） |
| **`symbol-file <路径>`** | ❌ 否 | ✅ 是 | 为当前已加载的 Stripped 二进制外挂一份匹配的 `.debug` 或未剥离符号文件 |
| **`add-symbol-file <路径> <.text地址>`** | ❌ 否 | ✅ 追加 | 在内核/固件/手动加载模块逆向时，把额外模块的符号叠加到指定地址上（位置参数指定 `.text` 节地址；若按整体映像基址偏移加载所有节，需使用 `add-symbol-file <路径> -o <基址偏移>`） |

让我们结合第 1 课制作的 `lab_split.debug`，亲手演练一次经典的**“运行无符号主程序 + 手动外挂独立符号文件”**实战流程！先从 `lab_debug` 复制并彻底剥离出一个**不带 `.gnu_debuglink`** 的纯 Stripped 副本（确保 Build ID 与代码偏移与 `lab_split.debug` 100% 匹配）：

```bash
cd ~/ost2_gdb_lab
# 从 lab_debug 复制并剥离成不含 .gnu_debuglink 的纯无符号可执行文件
cp lab_debug lab_nolink_stripped
strip --strip-all lab_nolink_stripped
```

现在打开空白 GDB，先只加载 `lab_nolink_stripped`，确认看不到 `main`，再手动用 `symbol-file` 注入 `lab_split.debug`：

```text
$ gdb -nx -q
(gdb) exec-file ./lab_nolink_stripped
(gdb) info functions main
All functions matching regular expression "main":

(gdb) symbol-file ./lab_split.debug
Reading symbols from ./lab_split.debug...
(gdb) info functions main
All functions matching regular expression "main":

File gdb_lab.c:
37:	int main(int, char **);
(gdb) ptype compute_tag
type = int (const char *, int)
```

看！仅仅敲了一行 `symbol-file ./lab_split.debug`，原本光秃秃的 Stripped 可执行文件瞬间恢复了全部源码文件名、行号和 C 函数签名！

### 2.4 方式四：逆向工程师常用的 GDB 启动选项速查

除了 `-q` 和 `--args`，以下 5 个 CLI 参数在日常调试与自动化分析中出现频率极高：

| 启动选项 | 完整写法 | 核心用途与示例 |
| :--- | :--- | :--- |
| **`-q`** | `--quiet` | 隐藏启动版权横幅，保持终端清爽：`gdb -q ./lab_debug` |
| **`-nx`** | `--nx` / `-n` | 跳过加载任何目录的 `.gdbinit` / `.gdbearlyinit` 初始化脚本（排查插件如 pwndbg/GEF 冲突时必备）；若只想跳过 `~/.gdbinit` 而保留系统/本地初始化脚本，则使用 `-nh` / `--nh` |
| **`-ex "<命令>"`** | `--eval-command` | 加载文件后立即自动执行一条 GDB 命令，可多次叠加：`gdb -q -ex "set disassembly-flavor intel" ./lab_debug` |
| **`-x <脚本>`** | `--command` | 从指定文本文件按行批量执行 GDB 命令：`gdb -q -x init_lab.gdb ./lab_debug` |
| **`-batch`** | `--batch` | 批处理模式：执行完所有 `-ex` / `-x` 命令后自动退出且关闭交互分页，适合脚本化提取信息 |

举一个实战级的一行流命令：不进入交互界面，直接让 GDB 以 Intel 语法静态反汇编 `lab_debug` 的 `print_banner` 函数并退出：

```bash
# 结合 -nx、-q、-batch 与多个 -ex，实现零交互自动化静态检查
gdb -nx -q -batch \
  -ex "set disassembly-flavor intel" \
  -ex "disassemble print_banner" \
  ./lab_debug
```

> [!TIP]
> **逆向视角衔接（1）：为什么必须记住 `-nx` 这个开关？**
> 到了模块 8 我们会安装 `pwndbg` 等强大的逆向增强插件（写入 `~/.gdbinit`）。但在某些场合——例如按照原生 GDB 教材排错、分析奇异架构的远程嵌入式固件，或编写需要纯净标准输出的 `-batch` 自动化脚本时——插件可能会修改命令输出格式或拖慢启动速度。只要加上 **`gdb -nx -q`**，就能一秒切换回 100% 纯净的原生 GDB 环境，而不用去删改 `~/.gdbinit`！

---

## 三、在程序运行前配置命令行参数、环境变量与工作目录

在模块 3 正式按下 `run` 之前，你可以在 GDB 内部随时查看和调整目标进程的运行上下文。

### 3.1 动态设置与修改命令行参数（`set args` / `show args`）

即便启动 GDB 时没有用 `--args`，也可以在会话内随时设定或改写参数：

```text
(gdb) file ./lab_debug
Reading symbols from ./lab_debug...

# 1. 设置传递给 main 的 argv[1] 与 argv[2]
(gdb) set args Alice 3

# 2. 查看当前已配置的参数列表
(gdb) show args
Argument list to give program being debugged when it is started is "Alice 3".

# 3. 覆盖为新参数（带空格的字符串需用引号包裹）
(gdb) set args "Bob Smith" 7
(gdb) show args
Argument list to give program being debugged when it is started is "\"Bob Smith\" 7".

# 4. 清空所有参数（不带任何后续内容即可）
(gdb) set args
(gdb) show args
Argument list to give program being debugged when it is started is "".
```

此外，GDB 默认开启 `set startup-with-shell on`，这意味着你甚至可以在参数中使用 Shell 展开语法（例如通过 Python 生成特定长度的测试输入，注意必须用反引号或 `$()` 并遵循当前默认 Shell 规则）：

```text
# 示例：用 Python 生成 16 个字符 'A' 作为第 1 个参数（仅用于测试边界长度处理）
(gdb) set args $(python3 -c 'print("A" * 16)') 2
```

### 3.2 配置环境变量与工作目录（`set env` / `cd` / `pwd`）

很多真实软件和逆向样本会根据环境变量（例如 `DEBUG=1`、`HOME`、`TZ` 或动态库搜索路径 `LD_LIBRARY_PATH`）改变执行分支。在 GDB 里可以只针对**被调试目标进程**单独设置环境变量，而不会污染外部终端：

```text
# 设置仅对被调试目标生效的环境变量
(gdb) set environment LAB_MODE=verbose

# 查看单个指定环境变量（不加名称则打印全部环境变量）
(gdb) show environment LAB_MODE
LAB_MODE = verbose

# 删除该环境变量
(gdb) unset environment LAB_MODE

# 查看或切换目标进程启动时的工作目录
(gdb) pwd
Working directory /home/user/ost2_gdb_lab.
(gdb) cd /tmp
Working directory /tmp.
```

> [!NOTE]
> **环境变量与栈地址微偏移小知识**：在 Linux 上，进程启动时环境变量字符串与 `argv` 一起存放在进程用户态栈的最高地址处。如果在 GDB 中增删了大量环境变量（或 GDB 自动注入了 `LINES` / `COLUMNS`），即使关闭 ASLR，目标程序的栈基址 `$rsp` 也会与直接从 Shell 运行时产生几十到上百字节的偏移。保持干净一致的环境配置，能让跨会话动态调试结果高度可复现。

---

## 四、实战对比：GDB 加载四类测试样本时的视图差异

现在让我们把第 1 课亲手编译的 4 组对照文件（`lab_debug`、`lab_nodebug`、`lab_stripped`、`lab_split`）依次加载进 GDB，用同一组静态检查命令观察它们在调试器眼中的天壤之别。

下面的 ASCII 架构图概括了 GDB 加载不同类型 ELF 文件时，各层元数据是如何组合到当前调试会话中的：

```text
+-------------------------------------------------------------------------+
|                        GDB 调试会话内存模型（运行前）                    |
+-------------------------------------------------------------------------+
|  [会话配置层]                                                           |
|   - argv 列表 (set args)     - 环境变量 (set env)                       |
|   - 汇编风格 (intel / att)   - 分页开关 (pagination off)                |
+------------------------------------+------------------------------------+
|  [可执行映像层 (exec-file)]        |  [符号与调试信息层 (symbol-file)]  |
|   来自目标 ELF:                    |   来源 1: 内嵌于同一 ELF (lab_debug)|
|   - ELF Header -> Entry Point      |   来源 2: 自动探测 .gnu_debuglink  |
|   - .text / .rodata / .data        |           (lab_split -> .debug)    |
|   - .dynsym / .plt (@plt 桩函数)   |   来源 3: 手动 symbol-file 注入    |
+------------------------------------+------------------------------------+
```

### 4.1 加载 `lab_debug`（满血状态：DWARF + `.symtab` + `.dynsym`）

```text
$ gdb -nx -q ./lab_debug
Reading symbols from ./lab_debug...

# 1. 查看 ELF 文件段布局与程序入口点（Entry point）
(gdb) info files
Symbols from "/home/user/ost2_gdb_lab/lab_debug".
Local exec file:
	`/home/user/ost2_gdb_lab/lab_debug', file type elf64-x86-64.
	Entry point: 0x10c0
	...
	0x0000000000001080 - 0x00000000000010c0 is .plt.sec
	0x00000000000010c0 - 0x0000000000001316 is .text
	0x0000000000002000 - 0x000000000000205f is .rodata
	0x0000000000004000 - 0x0000000000004014 is .data
	0x0000000000004020 - 0x0000000000004030 is .bss

# 2. 列出所有已定义函数：同时给出源码文件名、行号与精确 C 签名
(gdb) info functions
All defined functions:

File gdb_lab.c:
12:	int compute_tag(const char *, int);
37:	int main(int, char **);
31:	void print_banner(const char *, int);

Non-debugging symbols:
0x0000000000001080  strlen@plt
0x0000000000001090  printf@plt
0x00000000000010a0  fprintf@plt
0x00000000000010b0  atoi@plt
0x00000000000010c0  _start
...

# 3. 查询函数类型签名（依赖 DWARF .debug_info）
(gdb) ptype compute_tag
type = int (const char *, int)

# 4. 直接查看 C 源码（依赖 DWARF .debug_line + 本地 gdb_lab.c）
(gdb) list main
32	    printf("[OST2-GDB-Lab] User: %s | Factor-Tag: 0x%08x (runs=%d)\n",
33	           user, tag, g_run_count);
34	}
35	
36	/* 主入口函数：接收命令行参数 argv[1]（用户名）与可选参数 argv[2]（倍率） */
37	int main(int argc, char *argv[]) {
38	    // 参数不足时向标准错误流打印用法提示并返回退出码 1
39	    if (argc < 2) {
40	        fprintf(stderr, "Usage: %s <username> [factor]\n", argv[0]);
41	        return 1;
```

### 4.2 加载 `lab_nodebug`（半血状态：无 DWARF，但保留 `.symtab`）

```text
$ gdb -nx -q ./lab_nodebug
Reading symbols from ./lab_nodebug...
(No debugging symbols found in ./lab_nodebug)

# 1. list 源码失败（没有 DWARF 行号信息）
(gdb) list main
No symbol table is loaded.  Use the "file" command.

# 2. ptype 无法得知参数和返回值类型
(gdb) ptype compute_tag
type = <unknown return type> ()

# 3. 但关键来了：因为 .symtab 仍在，info functions 与 disassemble 依然完全可用！
(gdb) info functions compute_tag
All functions matching regular expression "compute_tag":

Non-debugging symbols:
0x00000000000011a9  compute_tag

(gdb) set disassembly-flavor intel
(gdb) disassemble print_banner
Dump of assembler code for function print_banner:
   0x000000000000123c <+0>:	endbr64
   0x0000000000001240 <+4>:	push   rbp
   ...
```

请务必记住这个细节：看到 GDB 打印 `(No debugging symbols found in ...)` 时，**千万不要立刻判定它是 Stripped 文件**！这句话仅仅说明缺少 DWARF 调试节（`.debug_*`）；你依然应该敲一下 `info functions` 确认 `.symtab` 里的非调试符号（Non-debugging symbols）是否还在。

### 4.3 加载 `lab_stripped`（实战常态：仅剩 `.dynsym` 与入口点）

```text
$ gdb -nx -q ./lab_stripped
Reading symbols from ./lab_stripped...
(No debugging symbols found in ./lab_stripped)

# 1. info functions 只剩下动态导入的 @plt 桩函数
(gdb) info functions
All defined functions:

Non-debugging symbols:
0x0000000000001070  __cxa_finalize@plt
0x0000000000001080  strlen@plt
0x0000000000001090  printf@plt
0x00000000000010a0  fprintf@plt
0x00000000000010b0  atoi@plt

# 2. 直接反汇编 main 会报错（GDB 根本不知道 main 在哪）
(gdb) disassemble main
No symbol table is loaded.  Use the "file" command.
```

那么面对真正的 `lab_stripped`，如何在**甚至还没运行程序**的情况下，直接用原生 GDB 找出 `main` 函数的地址偏移呢？只需两步经典逆向操作：

```text
# 第 1 步：用 info files 查出 ELF 入口点（即 _start 的静态偏移 0x10c0）
(gdb) info files
...
	Entry point: 0x10c0
...

# 第 2 步：切换 Intel 语法，用 x/12i 从入口点 0x10c0 反汇编 12 条指令
(gdb) set disassembly-flavor intel
(gdb) x/12i 0x10c0
   0x10c0:	endbr64
   0x10c4:	xor    ebp,ebp
   0x10c6:	mov    r9,rdx
   0x10c9:	pop    rsi
   0x10ca:	mov    rdx,rsp
   0x10cd:	and    rsp,0xfffffffffffffff0
   0x10d1:	push   rax
   0x10d2:	push   rsp
   0x10d3:	xor    r8d,r8d
   0x10d6:	xor    ecx,ecx
   0x10d8:	lea    rdi,[rip+0x197]        # 0x1276   <-- 传给 __libc_start_main 的第 1 参数：正是 main！
   0x10df:	call   QWORD PTR [rip+0x2ef3] # 0x3fd8   <-- 间接调用 __libc_start_main
```

对照第 1 课 `nm lab_debug` 的结果：`0000000000001276 T main`——`0x1276` 分毫不差！

> [!TIP]
> **逆向视角衔接（2）：用 `info files` + `_start` 反推 `main` 是跨工具的通用心法**
> 在 Linux x86-64 System V ABI 调用约定下，函数第 1 个参数通过 **`rdi`** 寄存器传递。C 运行时入口 `_start` 在把控制权交给用户代码之前，一定会把 `main` 函数指针装入 `rdi`，再调用 `__libc_start_main(main, argc, argv, ...)`。你在 Ghidra 中打开一个 Stripped ELF、点进左侧 Symbol Tree 的 `entry` 函数时，看到的也是完全相同的模式——静态分析工具（Ghidra）与动态调试器（GDB）在此刻彻底融会贯通！

### 4.4 加载 `lab_split`（自动识别 `.gnu_debuglink`）

最后看一眼第 1 课用 `objcopy --add-gnu-debuglink` 制作的 `lab_split`：

```text
$ gdb -nx -q ./lab_split
Reading symbols from ./lab_split...
Reading symbols from /home/user/ost2_gdb_lab/lab_split.debug...
(gdb) ptype compute_tag
type = int (const char *, int)
```

不用输入任何额外命令，GDB 自己就顺着 `.gnu_debuglink` 找到了同目录下的 `lab_split.debug` 并完成了全自动符号挂载！这正是 Linux 发行版官方调试包（Ubuntu 的 `-dbgsym` / Fedora 的 `debuginfo`）能够让 GDB 无缝源码级调试系统库的底层原理。

---

## 五、首次进入 GDB 必知的基础会话设置

### 5.1 切换汇编语法：从默认 AT&T 切换到 Intel 语法

GDB 诞生于 GNU 生态，因此**默认采用 AT&T 汇编语法**；而 Intel 官方手册、Ghidra、IDA Pro、x64dbg 以及绝大多数 x86-64 逆向教材都使用 **Intel 语法**。两者最致命的差异在于**源操作数与目的操作数的顺序完全相反**！

```text
AT&T 语法（GDB 默认）:   mov   %rdi, -0x8(%rbp)    ---> 数据从【左】流向【右】 (源 -> 目的)
Intel 语法（逆向通用）:  mov   QWORD PTR [rbp-0x8], rdi  <--- 数据从【右】流向【左】 (目的 <- 源)
```

直接对比同一段 `print_banner` 指令在 GDB 中两种语法的真实输出：

```text
# GDB 默认 AT&T 语法（寄存器带 %，立即数带 $，内存偏移写在括号外）
(gdb) set disassembly-flavor att
(gdb) disassemble print_banner
   0x0000000000001248 <+12>:	mov    %rdi,-0x8(%rbp)
   0x000000000000124c <+16>:	mov    %esi,-0xc(%rbp)
   0x000000000000124f <+19>:	mov    0x2dd7(%rip),%ecx        # 0x402c <g_run_count>
   0x000000000000125f <+35>:	lea    0xda2(%rip),%rax         # 0x2008

# 切换为 Intel 语法（干净直观，与赋值语句 dst = src 顺序一致）
(gdb) set disassembly-flavor intel
(gdb) disassemble print_banner
   0x0000000000001248 <+12>:	mov    QWORD PTR [rbp-0x8],rdi
   0x000000000000124c <+16>:	mov    DWORD PTR [rbp-0xc],esi
   0x000000000000124f <+19>:	mov    ecx,DWORD PTR [rip+0x2dd7] # 0x402c <g_run_count>
   0x000000000000125f <+35>:	lea    rax,[rip+0xda2]          # 0x2008
```

> [!TIP]
> **逆向视角衔接（3）：统一你的汇编视觉习惯，减少认知切换失误**
> 如果你在 Ghidra 中看的是 Intel 语法，切回 GDB 却保留默认的 AT&T 语法，大脑在紧张的逆向分析中极易把 `sub $0x10, %rsp` 或 `cmp %eax, %ebx` 的比较方向看反。建议养成固定肌肉记忆：启动原生 GDB 时直接通过 `-ex "set disassembly-flavor intel"` 切换，或者等到模块 8 学完 `~/.gdbinit` 后将其写入永久默认配置。

### 5.2 关闭分页与善用 GDB 内置文档系统

在查看较长的反汇编、内存映射或符号列表时，GDB 的自动分页提示（`--Type <RET> for more, q to quit--`）常常会打断思路。用下面几条基础辅助命令可以让交互体验大幅提升：

```text
# 1. 关闭终端输出分页，让长输出一次性滚屏完成
(gdb) set pagination off

# 2. 查询任意命令的官方帮助手册（支持命令缩写，如 h disas）
(gdb) help file
(gdb) help set args

# 3. 记不清完整命令名时，用 apropos 按英文关键词全文检索所有相关命令
(gdb) apropos symbol-file
(gdb) apropos disassembly-flavor

# 4. 快捷技巧：直接按回车键会重复执行上一条命令；按 Tab 键可自动补全命令名、函数名和文件路径
# 5. 退出 GDB（可简写为 q 或按 Ctrl+D）
(gdb) quit
```

为了方便从下一课开始高效率练手，这里给出一条**开箱即用的原生 GDB 逆向起手命令模板**：

```bash
# 安静启动 + 切换 Intel 语法 + 关闭分页 + 传入目标程序与参数
gdb -q \
  -ex "set disassembly-flavor intel" \
  -ex "set pagination off" \
  --args ./lab_debug Alice 3
```

---

## 六、常见坑点与避坑指南

> [!WARNING]
> **将二进制加载进 GDB 时的 4 个高频踩坑点**：
>
> 1. **直接写 `gdb ./lab_debug Alice 3` 而不加 `--args`**：GDB 会把 `Alice` 当作 Core Dump 文件或待附加的 PID，导致报错 `Alice: No such file or directory` 并丢弃后面的 `3`。记住铁律：**凡是命令行带目标程序参数，必加 `--args`**；或在进入 GDB 后使用 `set args Alice 3`。
> 2. **把加载后的 PIE 静态偏移当成运行时的绝对内存地址**：加载 `lab_debug`（未运行）时，`info files` 显示的入口点是 `0x10c0`、`main` 是 `0x1276`。等到下一课执行 `starti` 后，内核会把整个 PIE 程序加载到随机基址（在 GDB 默认关闭 ASLR 的情况下通常是 `0x555555554000`），此时 `main` 的真实虚拟地址变为 `0x555555555276`（而 `lab_nopie` 则始终固定为 `0x401263`）。切忌直接拿静态偏移 `0x1276` 当作运行后的内存地址去硬解引用！
> 3. **省略当前目录前缀 `./` 引发的路径歧义**：在 GDB 内执行 `file lab_debug` 时，如果当前目录恰巧不在 `$PATH` 中，旧版本或特定配置下容易加载失败甚至误加载系统同名程序（例如把你测试程序命名为 `test`，结果加载成了 `/usr/bin/test`！）。始终养成显式写出 `./lab_debug` 相对路径或绝对路径的好习惯。
> 4. **目标文件缺少可执行权限（`chmod +x`）**：从网络下载的 Crackme 或刚解压的 CTF 样本常常没有执行权限位（`x`）。`gdb ./sample` 的静态加载阶段虽然能成功读取 ELF 节表和反汇编，但等到下一课输入 `run` 时会立刻报错 `Permission denied`。加载前随手用 `chmod +x ./sample` 确认权限即可避免。

---

## 课后动手小练习

### 练习 1：一键批处理提取 `lab_debug` 的静态侦察报告

请不进入交互式 `(gdb)` 界面，仅使用一条 `gdb` 命令行（结合 `-nx`、`-q`、`-batch` 和多个 `-ex`），一次性完成以下任务并退出：
1. 加载 `~/ost2_gdb_lab/lab_debug` 并预设目标程序参数为 `Bob 5`；
2. 打印当前配置的参数列表（`show args`）；
3. 打印 `compute_tag` 的 C 语言函数签名（`ptype compute_tag`）；
4. 以 Intel 语法反汇编 `print_banner` 函数。

<details>
<summary>点击查看参考答案与解析</summary>

1. **参考命令**：
   ```bash
   cd ~/ost2_gdb_lab
   gdb -nx -q -batch \
     -ex "show args" \
     -ex "ptype compute_tag" \
     -ex "set disassembly-flavor intel" \
     -ex "disassemble print_banner" \
     --args ./lab_debug Bob 5
   ```
2. **关键细节解析**：
   - `--args` 必须放在**所有 `-ex` 等 GDB 选项之后**，因为 GDB 会把 `--args` 右侧的全部内容视为目标可执行文件及其参数，若把 `-ex` 写在 `--args` 后面，`-ex` 会被误当成传给 `lab_debug` 的 `argv`！
   - `-batch` 会隐式关闭交互分页并在所有 `-ex` 命令执行完毕后自动退出，返回状态码 `0`。

</details>

### 练习 2：仅靠静态加载（不运行），定位 `lab_stripped` 的 `main` 并反汇编前 15 条指令

对 `~/ost2_gdb_lab/lab_stripped` 使用原生 GDB（`gdb -nx -q ./lab_stripped`），在不执行 `run`/`start`、也不加载任何 `.debug` 文件的前提下：
1. 查出 `Entry point` 地址；
2. 从 `Entry point` 反汇编找到传给 `__libc_start_main` 的 `main` 地址；
3. 用 `x/15i <main地址>` 查看 `main` 函数开头的 15 条 Intel 语法指令，观察哪条指令在做 `argc < 2` 的判断。

<details>
<summary>点击查看参考答案与解析</summary>

1. **完整交互步骤**：
   ```text
   $ gdb -nx -q ./lab_stripped
   (gdb) set disassembly-flavor intel
   (gdb) info files
   # 在输出中找到 Entry point: 0x10c0（你的环境可能偏移略有差异）
   (gdb) x/12i 0x10c0
   # 找到 call 前面的 lea rdi, [rip+...]，注释中的目标偏移即为 main（本例为 0x1276）
   (gdb) x/15i 0x1276
   ```
2. **关键观察点**：
   - 在 `x/15i 0x1276` 的输出中，前几条指令建立栈帧并把第 1 参数 `edi`（即 `argc`）存入栈变量（如 `mov DWORD PTR [rbp-0x24], edi`），紧接着就会看到 **`cmp DWORD PTR [rbp-0x24], 0x1`** 与 **`jg ...`**（大于 1 跳过报错分支，否则走向 `fprintf(stderr, "Usage: ...")`）。
   - 这证明了即使完全没有符号表，且连程序都没有启动，我们已经能够精准定位并读懂未知 ELF 的核心入口逻辑！

</details>

### 练习 3：验证 `exec-file` 与 `file` 的行为区别

先用 `gdb -nx -q` 启动空白 GDB，依次执行 `exec-file ./lab_debug` 和 `info functions main`，观察输出；随后再执行 `file ./lab_debug` 和 `info functions main`，对比前后差异并说明原因。

<details>
<summary>点击查看参考答案与解析</summary>

1. **实验命令**：
   ```text
   $ gdb -nx -q
   (gdb) exec-file ./lab_debug
   (gdb) info functions main
   # 输出为空：只加载了可执行文件映像，没有加载符号表！

   (gdb) file ./lab_debug
   Reading symbols from ./lab_debug...
   (gdb) info functions main
   # 输出：File gdb_lab.c: 37: int main(int, char **);
   ```
2. **原理解析**：
   - `exec-file` 仅告知 GDB“要运行哪个二进制映像”，完全跳过符号解析，因此在 `info functions` 中看不到任何自定义符号；
   - `file` 等价于同时执行 `exec-file` 与 `symbol-file`，一步到位加载映像与全部符号信息。
   - 记住这两者的区别，在后续需要将剥离版二进制（`exec-file`）与外部完整调试符号（`symbol-file`）配对分析时会非常得心应手。

</details>

<!-- NEXT_STEP_NAV_START -->
---

> ⬅️ 上一课：[编译带调试符号与无符号测试可执行文件](./01-create-test-executable.md) ｜ 📖 [本课目录](./README.md) ｜ ➡️ 下一课：[启动（run/start）、暂停、继续与重启调试会话](./03-starting-stopping-restarting.md)
