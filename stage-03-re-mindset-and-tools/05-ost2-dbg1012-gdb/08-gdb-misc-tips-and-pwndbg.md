# 模块 8：GDB 实用技巧、.gdbinit 配置与 pwndbg 逆向插件上手（OST2 Dbg1012 — Module 8: GDB Misc, .gdbinit & pwndbg Enhancement）

> 📍 **当前位置**：[首页](../../README.md) › [🧭 通关向导](../../LEARNING-PATH.md) › [阶段 3](../README.md) › [3.5 GDB 动态调试系统课（OST2 Dbg1012）](./README.md) › 第 8 / 9 课

> | 项目 | 内容 |
> | :--- | :--- |
> | **所属阶段** | [阶段 3：建立逆向思维 + 核心免费工具（Ghidra / GDB）](../README.md) |
> | **所属课程** | [3.5 OST2 系统课 — Debuggers 1012: Introductory GDB](./README.md)（第 8 / 9 课） |
> | **原视频 / 课程直达** | [OpenSecurityTraining2 — Debuggers 1012: Introductory GDB](https://p.ost2.fyi/courses/course-v1:OpenSecurityTraining2+Dbg1012_IntroGDB+2024_v1/about) |
> | **时长 / 章节范围** | OST2 官网课程模块（Module 8：GDB Misc, .gdbinit & pwndbg Enhancement） |
> | **前置知识** | GDB 断点、寄存器/内存检视、汇编级单步调试（`si`/`ni`/`finish`）与运行中进程附加（`attach`）、Linux Shell 基础 |
> | **资料溯源与严谨度标注** | 基于本集原视频元数据与对应核心逆向技术原理编写，原样本逐帧细节与偏移请对照原视频；本文所有原生 GDB 命令、`.gdbinit` 宏定义、内存搜索、系统调用捕获与 Python API 扩展均在本地 Ubuntu 24.04（GCC 13.3 + GDB 15.0）环境下自编译实测验证，`pwndbg` 面板布局与命令参考依据 `pwndbg` 官方文档与标准行为整理 |

## 本节学习目标

1. 掌握原生 GDB 在无插件环境下的高效率“隐藏利器”：Intel 语法切换、`display` 自动监视、TUI 分屏、内存搜索（`find`）、事件捕获（`catch`）、会话日志留存以及 `define` 自定义宏。
2. 理解 GDB 配置文件（`/etc/gdb/gdbinit`、`~/.gdbinit`、`./.gdbinit`）的加载顺序与 **`auto-load safe-path`** 安全防护边界，能够编写可维护、无冲突的个人 `.gdbinit` 配置。
3. 掌握 **`pwndbg`** 逆向增强插件的工作原理、隔离式安装切换方法，以及 `context`、`telescope`、`vmmap`、`checksec`、`search`、`$rebase` 等核心逆向命令的使用场景。
4. 了解 GDB 内置 **Python API** 的基本扩展机制，能够手写一个 20 行的微型自定义栈检视命令，真正看透逆向插件的底层实现原理。

## 核心英文术语对照表

| 英文术语 | 中文含义 | 本课核心理解 |
| :--- | :--- | :--- |
| **`.gdbinit`** | GDB 初始化配置文件 | GDB 启动时自动逐行执行的命令脚本，用于固化个人调试偏好与加载插件 |
| **Disassembly Flavor** | 反汇编语法风格 | GDB 默认采用 AT&T 语法（`att`），逆向分析通常切换为更易读的 Intel 语法（`intel`） |
| **TUI (Text User Interface)** | 终端文本分屏界面 | 原生 GDB 内置的 curses/ncurses 终端界面库多窗格模式，可同屏显示汇编、寄存器与命令框 |
| **Auto-Display (`display`)** | 自动监视表达式 | 注册在 GDB 中的观测项，每次程序暂停时自动重新求值并打印（如 `display/4i $rip`） |
| **User-Defined Command (`define`)** | 用户自定义宏命令 | 在 `.gdbinit` 中将多条 GDB 指令打包成一个新命令，配合 `hook-stop` 可实现迷你上下文面板 |
| **Catchpoint (`catch`)** | 事件捕获断点 | 并非按地址断下，而是在特定系统调用（`syscall`）、动态库加载（`load`）或 `fork` 事件时中断 |
| **Safe Path (`auto-load safe-path`)** | 自动加载安全白名单 | GDB 用于防止分析不可信项目目录时误执行恶意 `./.gdbinit` 的核心安全边界 |
| **GDB Python API** | GDB 内置 Python 接口 | 现代 GDB 内嵌 Python 解释器与 `gdb` 模块，是 `pwndbg`、`GEF` 等逆向插件的底层基石 |
| **`pwndbg`** | GDB 逆向与安全分析插件 | 目前最主流的活跃开源 GDB 增强框架，提供彩色上下文面板、指针递归解引用与内存分析 |
| **Telescope (`tel`)** | 指针链望远镜检视 | `pwndbg` 核心命令，能自动递归解引用栈或内存中的多层指针并直接显示终端字符串或指令 |
| **`vmmap`** | 虚拟内存映射视图 | 以高可读彩色格式展示进程代码段、堆、栈与共享库的起止地址及 `rwx` 权限标志 |
| **`checksec`** | 二进制安全缓解检查 | 快速审计 ELF 文件是否启用了 RELRO、Stack Canary、NX 与 PIE 等现代编译器防御机制 |

## 一、原生 GDB 高效实用技巧（GDB Misc Essentials）

在急着安装炫酷插件之前，OST2 Dbg1012 特别强调先打牢**原生 GDB（Vanilla GDB）**的实用技巧。因为在真实的嵌入式设备、最小化生产容器或受限远程实验环境中，你往往只能面对一个光秃秃的原生 `gdb`。

先编写一个结构紧凑的本地实验程序 `vault_demo.c`，用来逐一实测本节的所有原生技巧：

```c
/* vault_demo.c：用于演示 GDB 实用技巧、.gdbinit 定制与 Python API 扩展的本地程序 */
#include <stdio.h>
#include <string.h>
#include <unistd.h>

/* 定义包含整型、字符串与魔数标记的会话结构体，便于测试结构体打印与内存搜索 */
typedef struct {
    int id;
    char role[16];
    unsigned int magic;
} Session;

/* 计算会话校验令牌 */
unsigned int compute_token(const Session *s) {
    unsigned int acc = s->magic ^ (unsigned int)(s->id * 0x1337);
    for (size_t i = 0; i < strlen(s->role); i++) {
        acc = (acc << 3) ^ (unsigned char)s->role[i];
    }
    return acc;
}

int main(void) {
    Session cur = { .id = 7, .role = "analyst", .magic = 0xdeadbeef };
    unsigned int token = compute_token(&cur);
    printf("Session[%d] role=%s token=0x%08x\n", cur.id, cur.role, token);
    return 0;
}
```

编译测试程序：

```bash
gcc -g -O0 vault_demo.c -o vault_demo
```

### 1.1 五大必会基础体验调优开关

原生 GDB 的默认配置（可通过 `show <选项>` 查询）偏保守：例如默认反汇编风格是 `"att"`、结构体美化 `print pretty` 是 `off`、输出超过一屏会弹出 `--Type <RET> for more--` 分页提示。在逆向分析中，下面这组开关几乎是开局必配：

```gdb
# 1. 切换为逆向与 Ghidra/Intel 手册一致的 Intel 汇编语法（目标操作数在左）
set disassembly-flavor intel

# 2. 关闭分页中断，避免执行大范围反汇编或脚本批量输出时卡在确认提示上
set pagination off

# 3. 结构体分行缩进美化打印，阅读复杂数据结构时清爽十倍
set print pretty on

# 4. 自动反修饰（demangle）C++ 符号名，反汇编调用指令时不再面对满屏 _Z... 乱码
set print asm-demangle on

# 5. 开启命令历史跨会话保存（默认保存在 ~/.gdb_history）
set history save on
set history size 5000
```

在 `compute_token` 断下后执行 `p *s`，开启 `set print pretty on` 后的实测输出非常清晰：

```gdb
(gdb) p *s
$1 = {
  id = 7,
  role = "analyst\000\000\000\000\000\000\000\000",
  magic = 3735928559
}
```

### 1.2 自动监视（`display`）与内置分屏（TUI）

每次 `ni`/`si` 都要手动敲 `x/4i $rip` 非常累，原生 GDB 的 `display` 命令可以让你在**每次程序暂停时自动刷新**：

```gdb
# 每次暂停自动反汇编当前 RIP 起的 4 条指令
(gdb) display/4i $rip

# 每次暂停自动以十六进制打印栈顶 4 个 64 位字
(gdb) display/4gx $rsp

# 查看当前已注册的所有自动显示编号
(gdb) info display

# 取消编号为 2 的自动显示（不加编号则清除全部）
(gdb) undisplay 2
```

如果你喜欢类 IDE 的分屏视图，可以直接使用原生内置的 **TUI 模式**：
- 启动时开启：`gdb -tui ./vault_demo`
- 调试中途随时切换：输入 `layout asm`（汇编窗口）后再输入 `layout regs`（叠加寄存器窗口，数值变化的寄存器会自动高亮！）
- 实用快捷键：`Ctrl+X` 后按 `A` 随时退出/重进 TUI；如果目标程序输出把终端界面冲花，按 `Ctrl+L` 一键重绘；输入 `focus cmd` 把上下方向键焦点切回命令行以翻阅历史命令。

### 1.3 内存搜索（`find`）、事件捕获（`catch`）与日志留存（`logging`）

这三组命令是原生 GDB 在逆向分析中价值极高却常被初学者忽略的武器：

1. **在进程内存中搜索字节/整数/字符串（`find`）**：
   基本语法为 `find [/size] 起始地址, +搜索长度(或结束地址), 待搜索模式`。其中 `/b`、`/h`、`/w`、`/g` 分别代表 1/2/4/8 字节整数。
2. **在系统调用或库加载瞬间中断（`catch`）**：
   当你面对一个完全无符号的程序、不知道它在哪行代码往屏幕上打印了提示或读取了文件，直接用 `catch syscall write` 或 `catch syscall openat`，程序触发系统调用的瞬间就会停下，再敲 `bt` 就能顺藤摸瓜找到调用者！
3. **保存完整调试日志（`logging`）**：
   分析复杂样本时把 GDB 交互完整写入日志文件，方便事后复盘或写分析报告。注意：**GDB 12 及以上版本**将旧命令 `set logging on` 规范化为了 `set logging enabled on`。

下面是针对 `vault_demo` 的真实本地运行实测记录：

```gdb
# 开启日志记录到 session.log（GDB 12+ 推荐使用 set logging enabled on）
(gdb) set logging file session.log
(gdb) set logging enabled on

# 在 compute_token 断下
(gdb) b compute_token
Breakpoint 1 at 0x1199: file vault_demo.c, line 15.
(gdb) run
Breakpoint 1, compute_token (s=0x7fffffffd5e0) at vault_demo.c:15
15	    unsigned int acc = s->magic ^ (unsigned int)(s->id * 0x1337);

# 1. 从指针 s 开始往后 64 字节搜索 4 字节魔数 0xdeadbeef
(gdb) find /w s, +64, 0xdeadbeef
0x7fffffffd5f4
1 pattern found.

# 2. 从当前栈顶 $rsp 往后 128 字节搜索字符串 "analyst"
(gdb) find $rsp, +128, "analyst"
0x7fffffffd5e4
1 pattern found.

# 3. 捕获 Linux 的 write 系统调用（编号 1），定位程序输出令牌的精确位置
(gdb) catch syscall write
Catchpoint 2 (syscall 'write' [1])
(gdb) continue

Catchpoint 2 (call to syscall write), 0x00007ffff7d1c574 in __GI___libc_write (fd=1, buf=0x5555555592a0, nbytes=41) at ../sysdeps/unix/sysv/linux/write.c:26
# 在 x86-64 Linux 系统调用约定中，write(fd=rdi, buf=rsi, count=rdx) 的缓冲区指针位于 $rsi
(gdb) x/s $rsi
0x5555555592a0:	"Session[7] role=analyst token=0x0c75d5ac\n"

# 关闭日志并放行
(gdb) set logging enabled off
(gdb) delete breakpoints
(gdb) continue
Session[7] role=analyst token=0x0c75d5ac
```

观察上面的偏移地址：`s = 0x7fffffffd5e0`，字符串 `"analyst"` 在 `0x7fffffffd5e4`（偏移 `+0x04`，正好跳过 4 字节 `int id`），魔数 `0xdeadbeef` 在 `0x7fffffffd5f4`（偏移 `+0x14`，正好跳过 `4 + 16 = 20 = 0x14` 字节）——与 C 结构体内存布局分毫不差！

### 1.4 多进程跟踪与自定义宏（`follow-fork-mode` 与 `define`）

- **调试会 `fork()` 的程序**：默认情况下 GDB 只继续跟踪父进程，子进程会自由跑飞。可用 `set follow-fork-mode child` 改为跟踪子进程，或配合 `set detach-on-fork off` 同时挂起父子双进程，用 `info inferiors` 和 `inferior <id>` 在多个进程间自由切换。
- **手写无插件迷你仪表盘（`define` / `hook-stop`）**：使用 `define <命令名> ... end` 可封装常用指令序列；如果把宏命名为 `hook-stop`，GDB 还会在**每一次暂停后自动调用它**！这其实就是 `pwndbg` 上下文自动刷新的“极简原生雏形”。

> [!TIP]
> **逆向视角衔接**：`catch syscall` 搭配 `bt` 是逆向闭源无符号 ELF 时的“超级捷径”。比如遇到一个命令行程序，只知道它会读取某个配置文件或输出 `"Access Denied"`，即便字符串被简单 XOR 加密导致静态 `strings` 搜不到，只要用 `catch syscall read` / `catch syscall write` 拦截它与内核交互的明文瞬间，再看调用栈就能直捣解密函数与校验逻辑的老巢。

## 二、`.gdbinit` 配置体系、加载顺序与安全边界

每次启动 GDB 都要手敲五六条 `set` 命令太繁琐了，GDB 通过 **`.gdbinit`** 启动脚本完美解决了个性化配置持久化的问题。但许多初学者只知道“把配置丢进 `~/.gdbinit`”，却不清楚它的加载优先级和背后的安全机制。

### 2.1 GDB 初始化文件的加载顺序与控制开关

```mermaid
flowchart TD
    A["启动 gdb 命令行"] --> B{"是否传入 -nx 参数？"}
    B -->|"是（纯净模式）"| G["跳过所有 gdbinit，仅执行 -x 与 -ex 参数"]
    B -->|"否（默认模式）"| C["1. 加载系统全局配置 /etc/gdb/gdbinit"]
    C --> D["2. 加载当前用户主配置 ~/.gdbinit"]
    D --> E{"当前工作目录存在 ./.gdbinit 且位于 auto-load safe-path？"}
    E -->|"在白名单内"| F["3. 自动加载项目级 ./.gdbinit"]
    E -->|"不在白名单内"| H["安全拦截并打印警告：拒绝自动加载 ./.gdbinit"]
    F --> I["4. 按顺序执行命令行显式指定的 -x 脚本与 -ex 命令"]
    H --> I
    G --> I
```

### 2.2 一份可直接复用的原生逆向 `.gdbinit` 模板

你可以将以下内容保存为独立文件（如 `~/reverse_minimal.gdbinit`）并通过 `gdb -nx -x ~/reverse_minimal.gdbinit ./vault_demo` 先行测试，确认顺手后再合并进 `~/.gdbinit`：

```gdb
# reverse_minimal.gdbinit：轻量、无外部依赖的原生 GDB 逆向增强配置
set disassembly-flavor intel
set pagination off
set print pretty on
set print asm-demangle on
set print elements 0
set history save on
set history size 5000

# 定义轻量级上下文查看命令 mini_ctx（可随时手动输入 mini_ctx，也可在 hook-stop 中调用）
define mini_ctx
    printf "\n================ [ MINI CONTEXT ] ================\n"
    info registers rip rsp rbp rax rdi rsi
    printf "---------------- [ NEXT 4 INSNS ] ----------------\n"
    x/4i $rip
    printf "---------------- [ STACK TOP 4 ] -----------------\n"
    x/4gx $rsp
    printf "==================================================\n"
end
document mini_ctx
打印轻量级逆向调试上下文（关键寄存器、接下来 4 条指令与栈顶 4 个 64 位字）。
end
```

在本地执行 `gdb -nx -x reverse_minimal.gdbinit ./vault_demo`，断在 `compute_token` 后输入 `mini_ctx` 的实测输出如下：

```text
================ [ MINI CONTEXT ] ================
rip            0x555555555199      0x555555555199 <compute_token+16>
rsp            0x7fffffffc750      0x7fffffffc750
rbp            0x7fffffffc770      0x7fffffffc770
rax            0x7fffffffc790      140737488340880
rdi            0x7fffffffc790      140737488340880
rsi            0x7fffffffc8d8      140737488341208
---------------- [ NEXT 4 INSNS ] ----------------
=> 0x555555555199 <compute_token+16>:	mov    rax,QWORD PTR [rbp-0x18]
   0x55555555519d <compute_token+20>:	mov    edx,DWORD PTR [rax+0x14]
   0x5555555551a0 <compute_token+23>:	mov    rax,QWORD PTR [rbp-0x18]
   0x5555555551a4 <compute_token+27>:	mov    eax,DWORD PTR [rax]
---------------- [ STACK TOP 4 ] -----------------
0x7fffffffc750:	0x0000005000000019	0x00007fffffffc790
0x7fffffffc760:	0x0000000000000000	0x0000000000000000
==================================================
```

### 2.3 理解 `auto-load safe-path` 的安全意义

在默认 GDB 中执行 `show auto-load safe-path`，实测结果为：

```text
List of directories from which it is safe to auto-load files is $debugdir:$datadir/auto-load.
```

为什么 GDB 不会盲目执行当前目录下的 `./.gdbinit`？因为 `.gdbinit` 支持 `shell <任意系统命令>` 以及内嵌 Python 代码！如果你从网上下载了一个陌生的代码仓库或逆向题目压缩包，解压后直接在其目录下运行 `gdb ./challenge`，假如包里藏了一个恶意的 `.gdbinit`，自动加载它就等于在你的机器上直接触发了**任意代码执行**。

正确的安全做法是：
- 仅把你自己完全信任的个人开发目录加入白名单：`add-auto-load-safe-path /home/yourname/my-trusted-labs`；
- 审查陌生样本目录时，养成先 `ls -la` 检查隐藏文件，必要时加 `-nx`（跳过所有 `.gdbinit`）的职业习惯。

> [!WARNING]
> **常见坑点与避坑指南**：
> 1. **切勿听信网上过时教程把 `set auto-load safe-path /` 写进 `~/.gdbinit`**！把根目录 `/` 设为白名单等同于彻底拆除 GDB 的自动加载防线。
> 2. **切勿在同一个 `~/.gdbinit` 里同时 `source` 多个 GDB 逆向插件**（例如同时加载 `pwndbg`、`GEF` 和 `PEDA`）。它们都会争抢注册 `hook-stop` 与同名命令，必然导致报错刷屏甚至 GDB 启动崩溃。

## 三、为什么需要 pwndbg？主流逆向插件对比与优雅隔离安装

原生 GDB 的核心强项是源码级调试，但当你长期面对无源码的汇编逆向与底层内存审计时，每次暂停都要自己分别敲 `info reg`、`x/8i $rip`、`x/12gx $rsp`、`bt`、`info proc mappings`，还必须靠人眼分辨某个 `0x7fffffff...` 地址到底是栈、堆还是代码指针，心智负担极重。

开源社区为此基于 GDB Python API 打造了多款逆向增强插件，横向对比如下：

| 工具 / 插件 | 维护状态 | 安装形态 | 核心特点与逆向定位 | 推荐指数 |
| :--- | :--- | :--- | :--- | :---: |
| **原生 GDB (Vanilla)** | 长期官方维护 | 系统自带 | 零依赖、稳定可靠，适合嵌入式/远程受限环境与打基础 | 必会基本功 |
| **`pwndbg`** | **高度活跃** | 独立便携版（推荐）或源码安装 | 逆向与二进制安全事实标准；界面信息密度高，内置 `telescope`、堆布局可视化、PIE 偏移计算、内核调试支持 | **主力首选** |
| **`GEF`** | 活跃维护 | 单文件 Python 脚本 | 极其轻量（一个 `.py` 文件即可运行），多架构（ARM/MIPS/RISC-V）开箱即用 | 跨架构备选 |
| **`PEDA`** | 已停止维护 | 旧版 Python 脚本 | 早期经典教材常见，已不支持新版 GDB/Python 环境，新学者不建议再安装 | 不再推荐 |

### 3.1 获取 pwndbg 与多插件“零冲突”隔离方案

现代 `pwndbg` 官方项目地址为 [https://github.com/pwndbg/pwndbg](https://github.com/pwndbg/pwndbg)，推荐采用官方提供的独立便携版（Portable Release，自带隔离 Python 运行时，不污染宿主机系统库）或按官方 `setup.sh` 安装到独立目录（例如 `~/tools/pwndbg`）。

为了让你在同一台机器上既能随时用纯净原生 GDB 做 OST2 基础练习，又能一键切入 `pwndbg` 做深度逆向，**最优雅的工程实践不是把所有插件塞进 `~/.gdbinit`，而是利用 `gdb -nx -x` 搭配 Shell 别名隔离管理**：

```bash
# 写入 ~/.bashrc 或 ~/.zshrc，实现三种调试环境一键切换且互不干扰

# 1. 纯净原生 GDB（只加载极简 Intel 语法配置，不加载任何重型插件）
alias gdb-vanilla='gdb -nx -x ~/reverse_minimal.gdbinit'

# 2. 启动带 pwndbg 的 GDB（若采用源码安装方式，路径按实际安装目录调整）
alias gdb-pwndbg='gdb -nx -x ~/tools/pwndbg/gdbinit.py'

# 3. 若采用官方独立便携版 pwndbg，直接运行 pwndbg 命令即可，完全不碰 ~/.gdbinit
```

如果你仍希望把个人偏好与 `pwndbg` 放在同一个 `~/.gdbinit` 中，请务必牢记顺序：**先把 `source ~/tools/pwndbg/gdbinit.py` 放在前面，再在后面用条件块写入 `pwndbg` 专属主题或面板定制**，确保注释掉 `source` 一行后不会导致原生 GDB 报错。

> [!TIP]
> **逆向视角衔接**：在学习 OST2、pwn.college 或高校二进制安全课程时，养成“**前两周强迫自己用 `gdb-vanilla` 练熟核心原语，之后再用 `pwndbg` 放大效率**”的节奏最科学。只有懂原生 `x/gx`、`info proc mappings` 和 `b *addr`，你才不会在换了一台没有装插件的 Linux 靶机时瞬间手足无措。

## 四、pwndbg 逆向核心面板与高频命令实战手册

加载 `pwndbg` 后，每当程序因断点、单步（`si`/`ni`）或信号暂停时，终端都会自动渲染出一张高信息密度的 **Context（上下文）仪表盘**。下面用标准结构示意图拆解你一眼要抓住的 4 个核心区域（以下为教学示意布局，具体地址与配色随目标进程与终端主题变化）：

```text
─────────────────────────────[ REGISTERS / show-flags off ]─────────────────────────────
*RAX  0x7fffffffc790 ◂— 0x6c616e6100000007       <-- 低 32 位为 int id=7，高 32 位为 "anal"
 RBX  0x0
*RDI  0x7fffffffc790 ◂— 0x6c616e6100000007       <-- 第 1 参数 s，按 64 位字自动解引用！
*RIP  0x555555555199 (compute_token+16) ◂— mov rax, qword ptr [rbp - 0x18]
 RSP  0x7fffffffc750 ◂— 0x5000000019
 RBP  0x7fffffffc770 —▸ 0x7fffffffc7b0 ◂— 0x1
──────────────────────────────[ DISASM / x86-64 / set emulate on ]──────────────────────
   0x555555555195 <compute_token+12>    mov    qword ptr [rbp - 0x18], rdi
 ► 0x555555555199 <compute_token+16>    mov    rax, qword ptr [rbp - 0x18]
   0x55555555519d <compute_token+20>    mov    edx, dword ptr [rax + 0x14]
   0x5555555551a0 <compute_token+23>    mov    rax, qword ptr [rbp - 0x18]
   0x5555555551a4 <compute_token+27>    mov    eax, dword ptr [rax]
──────────────────────────────────────[ STACK ]─────────────────────────────────────────
00:0000│ rsp 0x7fffffffc750 ◂— 0x5000000019
01:0008│-018 0x7fffffffc758 —▸ 0x7fffffffc790 ◂— 0x6c616e6100000007
02:0010│-010 0x7fffffffc760 ◂— 0x0
03:0018│-008 0x7fffffffc768 ◂— 0x0
04:0020│ rbp 0x7fffffffc770 —▸ 0x7fffffffc7b0 ◂— 0x1
05:0028│+008 0x7fffffffc778 —▸ 0x555555555261 (main+94) ◂— mov dword ptr [rbp - 0x24], eax
────────────────────────────────────[ BACKTRACE ]───────────────────────────────────────
 ► 0   0x555555555199 compute_token+16
   1   0x555555555261 main+94
   2   0x7ffff7c2a1ca __libc_start_call_main+122
```

学会读这张面板只需要记住 3 个视觉线索：
1. **星号 `*` 与高亮**：寄存器名前带 `*` 表示该寄存器在**刚刚执行的上一条指令中发生了变化**，单步跟踪数据时再也不用人工对比前后数值；
2. **指针链箭头 `—▸` 与终结箭头 `◂—`**：`pwndbg` 会自动沿着有效虚拟地址递归解引用，如果指向代码段就反汇编该指令（如 `main+94 ◂— mov ...`），如果指向可读字符串就直接打印字符串内容；
3. **语义配色映射（可通过 `theme` 命令查看与修改）**：默认情况下不同内存段有固定颜色编码——例如**可执行代码段（红）**、**栈（黄）**、**堆（蓝）**、**可写数据段（紫）**，一眼就能判断某个指针落在哪片内存区。

### 4.1 逆向高频 9 大核心命令速查表

| `pwndbg` 命令 | 常用示例 | 原生 GDB 等价思路 | 逆向分析中的核心用途 |
| :--- | :--- | :--- | :--- |
| **`context` / `ctx`** | `ctx` 或 `set context-sections regs disasm stack` | 手动组合 `i r` + `x/i` + `x/gx` + `bt` | 随时重新刷新上下文面板，或在屏幕较小时精简显示分区 |
| **`telescope` / `tel`** | `tel $rsp 16` 或 `tel $rdi 6` | 反复手动执行多层 `x/gx` | 递归解引用栈或结构体里的指针链，逆向结构体字段与函数指针表的第一神器 |
| **`vmmap`** | `vmmap` 或 `vmmap libc` | `info proc mappings` | 彩色列出各内存段起止地址与 `r-xp`/`rw-p` 权限，快速定位 PIE 基址、堆区与共享库 |
| **`checksec`** | `checksec` | 退出用外部 `readelf` / `checksec` | 一键审计二进制安全防御配置：Full/Partial RELRO、Stack Canary、NX（不可执行栈）、PIE |
| **`search`** | `search -s "analyst"` 或 `search -t dword 0xdeadbeef` | 逐段手动算地址范围再 `find` | 自动跨越所有已映射可读内存段（代码/堆/栈/libc）全文检索字符串、字节序列或整数 |
| **`piebase` / `$rebase`** | `piebase` 与 `b *$rebase(0x1199)` | `info proc mappings` 手算基址加偏移 | **Ghidra + GDB 联合逆向神技**：开启 PIE 时直接把 Ghidra 中的静态 RVA 转为实时内存断点 |
| **`nearpc` / `xinfo`** | `nearpc 10` 与 `xinfo 0x7fffffffc790` | `x/10i $rip` + 人工比对 `mappings` | `nearpc` 居中查看当前指令前后上下文；`xinfo` 立即告诉你任意地址属于哪个段及页内偏移 |
| **`got` / `plt`** | `got` 与 `plt` | `info functions @plt` + `x/gx` 查表 | 直观查看动态链接库函数（如 `printf`、`strlen`）的 PLT 桩与 GOT 绑定状态 |
| **`canary` / `retaddr`** | `canary` 与 `retaddr` | 手动查 `fs:0x28` 与栈帧 `[rbp+8]` | 蓝队审计与安全课程验证栈溢出防护机制（Stack Canary 位置与当前栈帧返回地址） |

## 五、揭秘插件底层：用 20 行 GDB Python API 手写迷你 `telescope` 命令

学完 `pwndbg`，你可能会好奇：这些强大的命令到底是怎样“长”在 GDB 里的？答案是现代 GDB 在编译时内置了完整的 **Python 3 解释器**。你甚至可以在 GDB 里直接运行 `python print(gdb.selected_frame().name())`！

下面我们编写一个完全独立、无需安装任何插件的 20 行 GDB Python 脚本 `mini_inspector.py`，注册一个名为 `stack-preview` 的自定义命令来体验插件开发原理：

```python
# mini_inspector.py：基于 GDB Python API 的极简上下文检查命令
import gdb

class StackPreviewCommand(gdb.Command):
    """查看当前 RIP、函数名以及栈顶 N 个 64 位字（类似简化版 telescope）。"""

    def __init__(self):
        # 注册为 GDB 数据检视类命令，命令名为 stack-preview
        super(StackPreviewCommand, self).__init__("stack-preview", gdb.COMMAND_DATA)

    def invoke(self, arg, from_tty):
        # 解析可选参数：未传参时默认打印 6 行栈槽
        count = int(arg.strip()) if arg.strip() else 6
        # 获取当前选中的栈帧与被调试进程（Inferior）对象
        frame = gdb.selected_frame()
        rip = int(frame.read_register("rip"))
        rsp = int(frame.read_register("rsp"))
        inferior = gdb.selected_inferior()

        print(f"[stack-preview] Function={frame.name()}  RIP=0x{rip:016x}  RSP=0x{rsp:016x}")
        # 逐槽从目标进程内存中读取 8 字节并按小端序解析为 64 位无符号整数
        for idx in range(count):
            addr = rsp + idx * 8
            raw = inferior.read_memory(addr, 8).tobytes()
            val = int.from_bytes(raw, byteorder="little")
            print(f"  +{idx*8:02x} | 0x{addr:016x} -> 0x{val:016x}")

# 实例化命令类完成注册
StackPreviewCommand()
print("[+] 已注册自定义 GDB Python 命令：stack-preview")
```

在原生 GDB 中加载并测试 `mini_inspector.py`（本地真实运行输出）：

```gdb
(gdb) source mini_inspector.py
[+] 已注册自定义 GDB Python 命令：stack-preview

(gdb) stack-preview 4
[stack-preview] Function=compute_token  RIP=0x0000555555555199  RSP=0x00007fffffffc750
  +00 | 0x00007fffffffc750 -> 0x0000005000000019
  +08 | 0x00007fffffffc758 -> 0x00007fffffffc790
  +10 | 0x00007fffffffc760 -> 0x0000000000000000
  +18 | 0x00007fffffffc768 -> 0x0000000000000000
```

> [!TIP]
> **逆向视角衔接**：掌握了 `gdb.Command` 和 `gdb.Breakpoint` 的 Python 扩展能力后，遇到需要跟踪上百次循环、自动转储每次解密后的内存缓冲区，或批量记录某函数入参/返回值的逆向任务时，你可以直接写 30 行 Python 脚本让 GDB 无人值守跑完并把结果打印成结构化日志，效率远高于手工反复按 `c`。

## 课后动手小练习

### 练习 1：在原生 GDB 中用 `catch` 与 `find` 定位隐藏输出
编译本文的 `vault_demo.c`（先用 `strip vault_demo` 剥离调试符号！），在不借助任何源码行号与 `pwndbg` 插件的前提下，尝试只用原生 GDB 完成以下任务：
1. 在程序执行 `write` 系统调用输出令牌的瞬间暂停；
2. 利用系统调用参数寄存器 `$rsi`（缓冲区地址）和 `$rdx`（字节长度）读出即将打印的字符串；
3. 结合 `bt` 找到发起输出的用户态调用栈。

<details><summary>点击查看参考答案与解析</summary>

```bash
# 准备无符号副本
gcc -O0 vault_demo.c -o vault_demo_stripped
strip vault_demo_stripped
gdb -nx -q ./vault_demo_stripped
```

```gdb
# 1. 切换 Intel 语法并注册 write 系统调用捕获点
(gdb) set disassembly-flavor intel
(gdb) catch syscall write
Catchpoint 1 (syscall 'write' [1])

# 2. 启动程序，它会在第一次真正向内核发起 write(1, buf, len) 时停下
(gdb) run
Catchpoint 1 (call to syscall write), ... in __GI___libc_write ...

# 3. 检查 x86-64 Linux syscall 参数：rdi=fd, rsi=buf, rdx=count
(gdb) p/d $rdi
$1 = 1
(gdb) p/d $rdx
$2 = 41
(gdb) x/s $rsi
0x5555555592a0:	"Session[7] role=analyst token=0x0c75d5ac\n"

# 4. 查看调用栈，从 libc 的 write -> printf 一路回溯到用户程序代码段
(gdb) bt 8
```

解析：即便目标程序完全没有调试符号，Linux 用户态程序输出文本终究绕不过 `write` 系统调用。`catch syscall write` 就像在程序与内核的必经关口设卡，是逆向陌生无符号二进制文件的高效切入点。

</details>

### 练习 2：排查 `.gdbinit` 安全与冲突隐患
一名初学者反馈：“我把 `pwndbg` 和 `GEF` 两行 `source` 都写进了 `~/.gdbinit`，而且为了省去项目目录报错，还加了一行 `set auto-load safe-path /`。现在一打开 GDB 就报 Python 异常刷屏，而且同学提醒我这样有安全风险。”请指出他犯了哪两个核心错误，并给出修改后的正确方案。

<details><summary>点击查看参考答案与解析</summary>

1. **错误一：同时在 `~/.gdbinit` 中加载了两个相互冲突的增强插件（`pwndbg` 与 `GEF`）**。
   - **原因**：两者都会重写 GDB 提示符、注册同名的 `hook-stop` 回调与命令（如 `context`、`vmmap`、`checksec`），在同一会话中共存必定互相覆盖报错。
   - **修复方案**：从 `~/.gdbinit` 中移除冲突项，或改用 Shell 别名通过 `gdb -nx -x <对应插件init脚本>` 彻底隔离，按需选择其中一个启动。
2. **错误二：配置了 `set auto-load safe-path /`**。
   - **原因**：这等于把整个文件系统根目录设为“自动加载白名单”。此后只要在任何包含恶意 `./.gdbinit` 的陌生下载目录里启动 GDB，就会被静默执行其中的 `shell` 或 Python 代码，造成本地任意命令执行风险。
   - **修复方案**：删除该行，恢复 GDB 默认安全边界，仅对**自己完全信任的特定实验目录**使用 `add-auto-load-safe-path /path/to/my_trusted_dir`；分析陌生样本时优先使用 `gdb -nx`。

</details>

### 练习 3：给自定义 Python 命令 `stack-preview` 增加自动识别空指针与文本提示
回顾第五节的 `mini_inspector.py`，如果我们在 `stack-preview` 的循环里不仅想看到十六进制值 `0x...`，还希望当某一行栈值正好等于 `0` 时在行尾标注 `(NULL)`，而该行栈槽地址正好等于当前 `$rbp` 时在行尾标注 `<-- current RBP`，你应该如何修改 `invoke` 方法中的循环逻辑？

<details><summary>点击查看参考答案与解析</summary>

在 `invoke` 中额外读取一次 `rbp = int(frame.read_register("rbp"))`，然后在循环打印时拼接状态标签即可：

```python
    def invoke(self, arg, from_tty):
        count = int(arg.strip()) if arg.strip() else 6
        frame = gdb.selected_frame()
        rip = int(frame.read_register("rip"))
        rsp = int(frame.read_register("rsp"))
        rbp = int(frame.read_register("rbp"))
        inferior = gdb.selected_inferior()

        print(f"[stack-preview] Function={frame.name()}  RIP=0x{rip:016x}  RSP=0x{rsp:016x}")
        for idx in range(count):
            addr = rsp + idx * 8
            raw = inferior.read_memory(addr, 8).tobytes()
            val = int.from_bytes(raw, byteorder="little")

            # 根据地址与数值特征附加可读注解
            notes = []
            if addr == rbp:
                notes.append("<-- current RBP")
            if val == 0:
                notes.append("(NULL)")
            suffix = "  " + " ".join(notes) if notes else ""
            print(f"  +{idx*8:02x} | 0x{addr:016x} -> 0x{val:016x}{suffix}")
```

思路延伸：再进一步加入 `try ... except gdb.MemoryError` 尝试把 `val` 当作地址再读一层内存，你就亲手复刻出了 `pwndbg` 中 `telescope` 命令的核心递归解引用算法！

</details>

<!-- NEXT_STEP_NAV_START -->
---

> ⬅️ 上一课：[附加（attach）正在运行的用户态进程与权限配置](./07-attaching-running-processes.md) ｜ 📖 [本课目录](./README.md) ｜ ➡️ 下一课：[综合自测与用 GDB 改寄存器/跳转绕过密码校验实战](./09-course-assessment-and-crackme-lab.md)
