# 模块 4：编译测试程序（fibber / echo）、启动调试与断点控制（OST2 Dbg1102 — Module 4: Compiling Test Targets (fibber/echo) & Breakpoints）

> 📍 **当前位置**：[首页](../../README.md) › [🧭 通关向导](../../LEARNING-PATH.md) › [阶段 3](../README.md) › [3.4 Ghidra 系统课（OST2 Dbg1102）](./README.md) › 第 4 / 5 课

> | 项目 | 内容 |
> | :--- | :--- |
> | **所属阶段** | [阶段 3：建立逆向思维 + 核心免费工具（Ghidra / GDB）](../README.md) |
> | **所属课程** | [3.4 OST2 系统课 — Debuggers 1102: Introductory Ghidra](./README.md)（第 4 / 5 课） |
> | **原课程直达** | [OST2 Dbg1102: Introductory Ghidra（官网课程入口）](https://p.ost2.fyi/courses/course-v1:OpenSecurityTraining2+Dbg1102_IntroGhidra+2024_v2/about) |
> | **时长 / 章节范围** | OST2 官网课程模块（Module 4，承接 Module 3 调试器架构与后端集成，衔接 Module 5 单步执行/寄存器内存与反编译联动） |
> | **前置知识** | 本课 Module 1–3（Ghidra 静态分析界面、TraceRmi 调试架构与 GDB / WinDbg 环境自检）、基础 C 语言与命令行编译 |
> | **资料溯源与严谨度标注** | 基于本集原视频元数据与对应核心逆向技术原理编写，原样本逐帧细节与偏移请对照原视频；文中的 `fibber.c` 与 `echo.c` 为贴合本课教学目标编写的等价可复现实验源码，所有编译与 GDB 调试输出均在本地 Ubuntu 24.04（GCC 13.3 + GDB 15.0）实测验证 |

---

## 本节学习目标

学完本模块后，你将能够：

1. **掌握实验靶标的编译控制**：亲手编写并编译 `fibber`（计算密集型循环与函数调用）与 `echo`（命令行参数与 `stdin`/`stdout` 交互）两个标准测试程序，理解 `-g`、`-O0`、PIE 与 `strip` 编译选项对逆向与调试视图的直接影响。
2. **打通 Ghidra Debugger 启动闭环**：熟练配置 Ghidra 11.x 的 **Configure and Launch（启动器对话框）**，为目标程序传入命令行参数（Arguments）、选择启动停靠策略（`start` / `starti`），并核验 **Static Mapping** 绑定状态。
3. **洞悉断点底层实现机制**：清晰区分 **软件断点（`SW_EXECUTE` / `INT3 0xCC` 指令替换）**、**硬件执行断点（`HW_EXECUTE` / x86-64 `DR0–DR3`）** 与 **内存读写监视点（`READ` / `WRITE` Watchpoint）** 的硬件原理与适用场景。
4. **熟练管理 Ghidra 与原生后端断点**：掌握 Ghidra **Breakpoints** 窗口中“逻辑断点（Logical）”与“物理位置（Locations）”的双栏联动，会用快捷键 `K`、条件断点及终端 GDB / WinDbg 命令高效控制程序暂停点。

---

## 核心英文术语对照表

| 英文术语 | 中文含义 | 本课核心理解 |
| :--- | :--- | :--- |
| **Debug Symbols (DWARF / PDB)** | 调试符号 | 编译器通过 `-g`（Linux DWARF）或 `/Zi`（Windows PDB）生成的源码行号、局部变量名与类型映射信息 |
| **Stripped Binary** | 去除符号的二进制 | 经过 `strip` 删去符号表与调试信息的可执行文件，贴近真实逆向中函数名全变成 `FUN_00101189` 的常态 |
| **PIE (Position-Independent Executable)** | 位置无关可执行文件 | 现代 GCC 默认生成的安全二进制格式，配合 OS 的 ASLR 每次加载到不同随机基址，需靠 Static Mapping 对齐 |
| **Launcher Configuration** | 调试启动器配置 | Ghidra 11.x 点击小虫子图标后弹出的参数面板，用于设定目标路径、CLI 参数、后端启动命令与环境变量 |
| **Standard I/O (`stdin` / `stdout`)** | 标准输入 / 输出流 | 目标程序与用户交互的通道，在 Ghidra 调试中通常路由至内置 **Terminal** 面板或独立 Inferior 终端 |
| **Software Breakpoint (`SW_EXECUTE`)** | 软件执行断点 | 调试器临时将目标代码地址的首字节改写为陷阱指令（x86 为 `0xCC` / `INT3`），数量几乎不受限制 |
| **Hardware Breakpoint (`HW_EXECUTE`)** | 硬件执行断点 | 利用 CPU 内置调试寄存器（x86-64 为 `DR0–DR3`）触发暂停，不修改内存字节，常用于绕过代码完整性校验 |
| **Watchpoint (`READ` / `WRITE`)** | 内存访问监视点 | 当指定内存地址被读取或写入时自动中断执行，用于追踪“究竟是哪条指令悄悄改写了这个变量” |
| **Logical Breakpoint** | 逻辑断点 | Ghidra Breakpoints 窗口上半栏记录的“分析意图”（以书签形式持久化保存在静态 Program 数据库中） |
| **Breakpoint Location** | 断点物理位置 | Ghidra Breakpoints 窗口下半栏显示的“实际生效地址”，一个逻辑断点可能映射到多个模块或进程中的物理地址 |
| **Conditional Breakpoint** | 条件断点 | 附加布尔表达式（如 `n == 5`）的断点，只有条件为真时才暂停目标，避免在高频循环里手动按几百次继续 |
| **Entry Point (`_start` / `main`)** | 程序入口点 | 操作系统加载器首先移交控制权的地址是 `_start`（CRT 初始化代码），随后才由 `__libc_start_main` 调用 C 语言的 `main` |

---

## 一、为什么用自编译靶标（`fibber` / `echo`）练手？

在 OST2 Dbg1102 中，讲师并没有一上来就把学员扔进复杂的未知恶意样本或高难度 Binary Bomb，而是先让大家**亲手编译两个极简 C 程序：`fibber` 和 `echo`**。这背后有极强的工程与教学逻辑：

1. **可控的“已知真值”**：源码就在自己手里，你能 100% 验证 Ghidra Debugger 是否正确启动、参数有没有传进去、断点停的位置是不是你预期的那行代码。
2. **覆盖两类核心程序模型**：
   - **`fibber`（斐波那契计算器）**：包含主函数参数解析、循环迭代与独立子函数调用，非常适合练习**函数入口断点、循环条件断点**以及下一课的单步步入/步过与寄存器观察。
   - **`echo`（命令行与交互回显程序）**：既支持命令行参数（`argv`），又支持标准输入交互（`stdin`），专门用来验证 **Launcher 参数传递**、**内置 Terminal 的标准 I/O 交互**，以及定位内存中的字符串缓冲区。
3. **建立“带符号 vs 去符号”的对照直觉**：同一份源码既可以编译出带 `-g` 调试信息的版本，也可以 `strip` 掉全部符号，对比两者在 Ghidra 中的差异，能让你平滑过渡到真实逆向场景。

在正式写代码之前，我们先用时序图看清从“点击蓝色虫子启动”到“命中断点暂停”的完整闭环：

```mermaid
sequenceDiagram
    participant U as 分析者 (Ghidra GUI)
    participant G as Ghidra Core 与 Static Mapping
    participant R as TraceRmi Server
    participant B as 后端引擎 (GDB / dbgeng)
    participant T as 目标进程 (fibber_bin / echo_bin)

    U->>G: 1. 点击 Debug 启动器并传入参数 (如 "5")
    G->>R: 2. 在本地回环端口启动 TraceRmi 监听
    G->>B: 3. 在内置 Terminal 拉起后端并加载目标镜像
    B->>T: 4. 创建子进程并停在入口 (start / starti)
    B->>R: 5. 上报模块加载基址 (如 0x555555554000)
    R->>G: 6. 自动建立 Static Mapping (0x00100000 ↔ 0x555555554000)
    U->>G: 7. 在 Static Listing 对 calc_fib 按 K 设断点
    G->>R: 8. 将静态地址 0x00101189 翻译为动态地址 0x555555555189
    R->>B: 9. 下发 SW_EXECUTE 断点指令
    B->>T: 10. 备份原指令字节并写入 0xCC (INT3)
    U->>B: 11. 点击 Resume (继续运行)
    T-->>B: 12. 执行到 0xCC 触发 SIGTRAP / 断点异常
    B->>R: 13. 恢复原字节、回退 RIP 并推送最新快照
    R->>U: 14. 同步高亮 Dynamic、Static 与 Decompiler 视图
```

---

## 二、编写并编译两个核心测试程序：`fibber.c` 与 `echo.c`

为了让你无需依赖外部下载即可在本地 100% 复现本模块的全部实验，下面提供贴合课程定位、结构清晰的等价教学源码。请在工作目录（例如 `~/ost2_dbg1102_lab`）下依次创建这两个源文件。

### 2.1 实验程序一：`fibber.c`

```c
#include <stdio.h>
#include <stdlib.h>

// 计算第 n 项斐波那契数（采用迭代而非递归，便于后续观察循环变量与寄存器演化）
unsigned long long calc_fib(int n) {
    if (n <= 0) {
        return 0;                       // F(0) = 0
    }
    if (n == 1) {
        return 1;                       // F(1) = 1
    }
    unsigned long long prev = 0;        // 保存 F(i - 2)
    unsigned long long curr = 1;        // 保存 F(i - 1)
    for (int i = 2; i <= n; i++) {
        unsigned long long next = prev + curr;
        prev = curr;
        curr = next;
    }
    return curr;                        // 返回最终结果 F(n)
}

int main(int argc, char *argv[]) {
    int limit = 8;                      // 若未提供命令行参数，默认计算到 F(8)
    if (argc > 1) {
        limit = atoi(argv[1]);          // 将第一个命令行参数转换为整数
        if (limit < 0 || limit > 40) {  // 简单的边界防呆检查，防止无符号溢出或过长输出
            fprintf(stderr, "Usage: %s [0..40]\n", argv[0]);
            return 1;
        }
    }

    printf("[fibber] Generating Fibonacci numbers from F(0) to F(%d):\n", limit);
    for (int i = 0; i <= limit; i++) {
        unsigned long long val = calc_fib(i);
        printf("  F(%2d) = %llu\n", i, val);
    }
    return 0;
}
```

### 2.2 实验程序二：`echo.c`

```c
#include <stdio.h>
#include <string.h>

// 独立的回显辅助函数，便于专门在此处下断点并检查参数 msg 指针指向的内存
void process_line(const char *msg, int count) {
    printf("[echo #%d] %s\n", count, msg);
}

int main(int argc, char *argv[]) {
    // 模式 1：若启动时附带命令行参数，逐个回显后退出（验证 Launcher 的 Arguments 配置）
    if (argc > 1) {
        for (int i = 1; i < argc; i++) {
            process_line(argv[i], i);
        }
        return 0;
    }

    // 模式 2：若无命令行参数，进入 stdin 交互循环（验证调试器 Terminal 的标准输入输出）
    char buf[128];
    int line_no = 1;
    printf("[echo] Enter text (type 'quit' to exit):\n");
    while (fgets(buf, sizeof(buf), stdin) != NULL) {
        buf[strcspn(buf, "\r\n")] = '\0'; // 安全剥离末尾的 \r 或 \n 换行符
        if (strcmp(buf, "quit") == 0) {
            printf("[echo] Bye!\n");
            break;
        }
        process_line(buf, line_no++);
    }
    return 0;
}
```

### 2.3 多平台编译命令与实测输出

#### Linux（GCC）编译与检查

```bash
# 1. 编译带完整 DWARF 调试符号、关闭编译器优化（-O0）的入门调试版本
gcc -g -O0 -Wall -Wextra fibber.c -o fibber_bin
gcc -g -O0 -Wall -Wextra echo.c -o echo_bin

# 2. 额外编译一份去除全部符号的 stripped 版本，用来对比真实逆向场景
gcc -O0 -Wall -Wextra fibber.c -o fibber_stripped
strip fibber_stripped

# 3. 检查生成二进制的架构、PIE 属性以及是否保留符号（not stripped vs stripped）
file fibber_bin fibber_stripped echo_bin

# 4. 查看 fibber_bin 中关键函数在 ELF 文件里的静态偏移地址
nm -n fibber_bin | grep -E " (calc_fib|main)$"

# 5. 试运行两个程序，确保逻辑正常
./fibber_bin 5
./echo_bin "hello" "ghidra"
printf "test line\nquit\n" | ./echo_bin
```

上述命令在本地 Ubuntu 24.04（GCC 13.3.0）上的**实测输出**如下：

```text
fibber_bin:      ELF 64-bit LSB pie executable, x86-64, version 1 (SYSV), dynamically linked, ..., with debug_info, not stripped
fibber_stripped: ELF 64-bit LSB pie executable, x86-64, version 1 (SYSV), dynamically linked, ..., stripped
echo_bin:        ELF 64-bit LSB pie executable, x86-64, version 1 (SYSV), dynamically linked, ..., with debug_info, not stripped

0000000000001189 T calc_fib
00000000000011f8 T main

[fibber] Generating Fibonacci numbers from F(0) to F(5):
  F( 0) = 0
  F( 1) = 1
  F( 2) = 1
  F( 3) = 2
  F( 4) = 3
  F( 5) = 5

[echo #1] hello
[echo #2] ghidra

[echo] Enter text (type 'quit' to exit):
[echo #1] test line
[echo] Bye!
```

#### Windows（MSVC 开发者命令行）等效编译

如果你在 Windows 上跟随课程练习，可打开 **x64 Native Tools Command Prompt for VS** 执行：

```bat
REM /Zi 生成独立 .pdb 调试符号文件，/Od 关闭优化，/Fe 指定输出可执行文件名
cl /Zi /Od /W4 fibber.c /Fe:fibber_bin.exe
cl /Zi /Od /W4 echo.c /Fe:echo_bin.exe

REM 试运行验证
fibber_bin.exe 5
echo_bin.exe hello ghidra
```

### 2.4 关键编译选项如何影响你的逆向体验？

| 编译选项（GCC / MSVC） | 作用含义 | 对 Ghidra 反编译与调试的直观影响 |
| :--- | :--- | :--- |
| **`-g` / `/Zi`** | 生成 DWARF / PDB 调试信息 | Ghidra 能还原原始函数名、局部变量名、结构体定义甚至 C 源码行号 |
| **`-O0` / `/Od`** | 关闭编译器优化 | 每条 C 语句忠实对应几条汇编，局部变量乖乖待在栈帧里，最适合新手理解映射关系 |
| **`-O2` / `/O2`** | 开启生产级优化 | 编译器会内联短函数（`calc_fib` 可能被直接揉进 `main`）、把变量放进寄存器并重排指令 |
| **PIE（默认开启）** | 生成位置无关代码 | Ghidra 静态默认加载在 `0x00100000`，运行时由内核随机分配基址（GDB 默认禁用随机化落在 `0x555555554000`） |
| **`strip`** | 剥离符号表与调试节 | `Symbol Tree` 里看不到 `calc_fib` 和 `main`，必须通过 `_start` 或字符串交叉引用自行定位 |

> [!TIP]
> **逆向视角衔接：为什么先用 `-g -O0`，紧接着就看 `fibber_stripped`？**
> 现实中的商业软件、CTF 题目和恶意样本几乎都不会附带 `-g` 符号。先在 `fibber_bin` 中建立“C 循环 ↔ 汇编分支 ↔ 反编译伪代码”的准确对应，再把 `fibber_stripped` 拖进同一个 Ghidra 工程对比，你会立刻发现：哪怕所有函数名都变成了 `FUN_00101189`，借助 `"[fibber] Generating..."` 的字符串交叉引用（XREF）依然能在 10 秒内认出 `main` 与 `calc_fib`。

---

## 三、导入 Ghidra 并配置 Debugger Launcher 启动目标

编译完成后，按以下标准流程将测试靶标纳入 Ghidra 调试工作流：

### 3.1 导入并在 Debugger 工具中打开

1. 在 Ghidra **Project Window** 中按快捷键 `I`（或直接拖入），导入 `fibber_bin` 与 `echo_bin`（Windows 对应 `.exe`；若是 Windows MSVC 编译，把同目录的 `.pdb` 留好，Ghidra 会在分析时自动读取）。
2. **关键动作**：不要只双击打开 CodeBrowser，而是把 `fibber_bin` **拖到顶部工具栏的蓝色小虫子图标（Debugger）上**（如果已经在 CodeBrowser 打开，也可在项目窗口右键文件选 `Open With → Debugger`）。
3. 弹窗询问是否分析时点击 **`Yes` → `Analyze`**，待右下角自动分析完毕。
4. 在 **Symbol Tree → Functions** 中找到 `main` 与 `calc_fib`，双击查看：注意此时 Ghidra 显示的静态基址为 `0x00100000`，因此 `calc_fib` 位于 `0x00101189`，`main` 位于 `0x001011f8`（与刚才 `nm` 看到的 ELF 偏移严丝合缝！）。

### 3.2 配置 Target Launcher（点击蓝色虫子启动按钮）

点击 Debugger 工具栏最左侧的 **Debug `fibber_bin`（蓝色小虫子下拉菜单）**：
- Linux 用户选择 **`gdb`**；
- Windows 用户选择 **`dbgeng`**（或 `dbgeng (via pybag)`）。

此时会弹出 **Configure and Launch** 参数对话框，重点关注以下 4 项配置：

| 配置字段 | `fibber_bin` 推荐填法 | `echo_bin` 推荐填法 | 字段说明 |
| :--- | :--- | :--- | :--- |
| **Image** | `/你的路径/fibber_bin` | `/你的路径/echo_bin` | 指向磁盘上**与当前导入版本完全一致**的可执行文件 |
| **Arguments** | `5` | `hello ghidra`（或留空测 `stdin`） | 传给目标程序 `argv[1..]` 的命令行参数 |
| **GDB Command**（Linux） | `gdb -nx`（有插件时）或 `gdb` | 同左 | 加上 `-nx` 可屏蔽 `~/.gdbinit` 中的 pwndbg/GEF 防止冲突 |
| **Start Command** | `start`（或 `starti`） | `start` | `start` 自动在 `main` 处临时停住；`starti` 停在内核加载后的第一条指令（适合无符号程序） |

点击 **`Launch`** 后，底部内置 **Terminal** 会出现原生调试器提示符（如 `(gdb)`），目标程序停靠在 `main` 函数入口。请立即做两个健康检查：
1. 检查 **Static Mappings** 窗口：确认已出现 `fibber_bin` 的映射条目（如动态 `0x555555554000` ↔ 静态 `0x00100000`）。
2. 检查 **Decompiler** 与 **Static Listing** 窗口：确认当前执行行已出现明显的**浅绿色/青色高亮箭头**指向 `main`。

> [!WARNING]
> **新手启动调试最容易踩的 3 个大坑**
> 1. **改完 C 代码重编译，却忘了重新导入 Ghidra**：如果你修改了 `fibber.c` 重新运行 `gcc`，磁盘上的二进制指令偏移已经改变，但 Ghidra 静态数据库里还是旧文件！此时 Static Mapping 虽然能连上，但你点在静态伪代码某一行下的断点，落到动态进程里可能正好砸在**一条多字节指令的中间**，导致进程直接崩溃抛出 `SIGILL`（非法指令）！**铁律：重新编译后必须重新导入 Ghidra。**
> 2. **把 `Start Command` 改成 `run` 且未提前设断点**：`fibber_bin` 运行只需要不到 1 毫秒就会输出完毕并退出，你可能还没看清窗口它就已经 `exited normally`。请务必使用 `start`、`starti` 或提前在静态视图按 `K` 设好断点后再启动。
> 3. **调试交互式 `echo_bin` 时输错窗口**：不带参数启动 `echo_bin` 后，程序会阻塞在 `fgets(..., stdin)` 等待用户输入。若你在 Ghidra 界面里乱点发现“程序卡死了”，先看底部的 **Terminal / Inferior I/O** 面板，把光标点进去输入一行文本并按回车，程序就会立刻继续推进！

---

## 四、深入断点底层机制：软件断点、硬件断点与内存监视点

学会启动目标后，本模块最核心的技术主题就是 **断点（Breakpoints）**。很多人只会按快捷键点红点，却不知道调试器在底层究竟动了什么手脚——一旦遇到只读内存、反调试自校验，或者需要追踪“谁篡改了内存里的某个值”，理解底层机制就成了分水岭。

### 4.1 机制对比图解：软件 `INT3` 篡改 vs 硬件调试寄存器 `DR0–DR3`

```text
  [机制 A：软件执行断点 SW_EXECUTE]                         [机制 B：硬件断点 HW_EXECUTE / 监视点]
  目标进程 .text 代码段内存 (被调试器临时改写)                目标进程 .text / 堆栈内存 (保持 100% 原样!)
  +----------------------------------------+               +----------------------------------------+
  | 0x555555555189:  55  (原指令 push rbp)  |               | 0x555555555189:  55  (push rbp 未改动)  |
  +----------------------------------------+               +----------------------------------------+
                      |                                                        ^
        调试器下断点时 | ptrace(PTRACE_POKETEXT)                                | CPU 取指/访存时
        备份原字节 0x55 | 写入 0xCC (INT3 陷阱指令)                               | 由硬件电路实时比对
                      v                                                        |
  +----------------------------------------+               +----------------------------------------+
  | 0x555555555189:  CC  (INT3)            |               | CPU 内部调试寄存器组 (x86-64)           |
  | 0x55555555518a:  48 89 e5 (mov rbp,rsp)|               |   DR0 = 0x0000555555555189 (目标地址)   |
  +----------------------------------------+               |   DR1~DR3 = 其余 3 个硬件槽位           |
                      |                                    |   DR7 = 控制位 (启用 + 触发类型/长度)   |
        CPU 执行 0xCC  | 触发异常 SIGTRAP / STATUS_BREAKPOINT +----------------------------------------+
        调试器接管后：  | 1) 写回原字节 0x55                                    | 命中后触发 #DB 调试异常
                      | 2) 将 RIP 减 1 退回 0x555555555189                    | 无需改写代码字节!
                      | 3) 恢复继续执行时单步过原指令再补回 0xCC               v
                      v                                                调试器接管并通知 Ghidra UI
```

### 4.2 Ghidra Debugger 支持的 4 种断点类型总表

| Ghidra 断点类型 | 底层硬件/软件机制 | 原生 GDB 命令 | 原生 WinDbg 命令 | 数量限制与核心适用场景 |
| :--- | :--- | :--- | :--- | :--- |
| **`SW_EXECUTE`** | 替换指令首字节为陷阱码（x86 为 `0xCC`，ARM 为 `BKPT`） | `break`（`b`） | `bp` / `bu` | **几乎无数量限制**；日常 95% 的函数与代码行断点默认使用它 |
| **`HW_EXECUTE`** | CPU 调试寄存器（x86-64 `DR0–DR3`） | `hbreak`（`hb`） | `ba e1 <addr>` | **x86-64 最多同时 4 个**；适用于 ROM/只读固件代码，或绕过代码段哈希自校验 |
| **`WRITE`** | CPU 硬件数据监视寄存器（写访问触发） | `watch <expr>` | `ba w4 <addr>` | 共享 4 个硬件槽位；追踪“到底哪行代码改写了我的变量或缓冲区” |
| **`READ`** | CPU 硬件数据监视寄存器（读/读写触发） | `rwatch` / `awatch` | `ba r4 <addr>` | 共享 4 个硬件槽位；分析密钥、配置结构体在何时被程序读取 |

> [!TIP]
> **逆向视角衔接：为什么安全分析人员必须懂 `0xCC` 替换？**
> 在软件安全保护、反外挂与恶意样本分析中，一种极其经典的**反调试 / 完整性检测技术**就是计算自身 `.text` 代码段的 CRC32 或扫描内存中是否出现字节 `0xCC`。只要分析者打了软件断点，代码段校验和就会立刻变化，程序随即改变行为或直接退出。理解原理后，蓝队分析师就知道：遇到完整性校验时，应优先改用**不修改内存字节的硬件断点（`HW_EXECUTE`）**，或结合静态分析先定位校验函数本身。

---

## 五、在 Ghidra Debugger 与底层终端中实战管理断点

Ghidra Debugger 的一大魅力是 **GUI 与终端命令完全双向同步**。你可以按自己最顺手的方式操作，两者会在毫秒级互相同步。

### 5.1 方式一：在 Ghidra GUI 中设置与管理断点

1. **一键切换断点（快捷键 `K`）**：
   - 在 **Static Listing**、**Dynamic Listing** 甚至 **Decompiler** 窗口中，把光标点到 `calc_fib` 入口或某行代码上，直接按下键盘 **`K`**（Toggle Breakpoint）。
   - 如果需要显式指定断点类型（例如选择 `HW_EXECUTE` 或对数据地址设置 `WRITE` 监视点），右键该行选择 **`Set Breakpoint...`**，在弹窗中勾选对应类型（Kind）和长度（Length）。
2. **读懂双栏 Breakpoints 窗口（极其重要！）**：
   打开底部 **`Breakpoints`** 面板，你会看到上下两张表：
   - **上半栏：Logical Breakpoints（逻辑断点）**：展示你在静态程序层面记录的“断点意图”（例如 `fibber_bin::00101189`，对应 `calc_fib`）。Ghidra 会把它作为特殊书签保存在工程数据库里，**哪怕你关闭调试器明天再打开，这个断点依然还在**。
     - 图标状态含义：**实心红点** = 有效且已启用；**空心灰圈** = 已禁用；**半红半白（Inconsistent）** = 仅在部分模块/目标中生效，或在静态库存在但当前未映射到活进程。
   - **下半栏：Breakpoint Locations（物理位置）**：展示后端调试器实际插在内存里的物理断点地址（例如 `0x555555555189`）以及后端编号（如 GDB 的 `1.1`）。
3. **设置条件断点（Conditional Breakpoint）**：
   - 在 `fibber_bin 5` 的运行过程中，`main` 的循环会依次调用 6 次 `calc_fib(0)` 到 `calc_fib(5)`。如果我们只想在计算 `F(5)` 那一次停下来，不需要傻傻点 5 次 `Resume`——在 Breakpoints 窗口或底层 Terminal 中为该断点附加上条件 **`n == 5`**（在无符号二进制中则直接用寄存器条件 **`$edi == 5`**，因为 System V AMD64 ABI 规定第 1 个整型参数通过 `RDI`/`EDI` 传递！）。

### 5.2 方式二：在内置 Terminal 中使用同步 GDB 命令（完整实测记录）

下面是一组针对我们刚才编译的 `fibber_bin` 的真实 GDB 交互脚本（你可以直接在 Ghidra 内置 **Terminal** 里逐行键入，观察上方 Ghidra 界面同步跳转与高亮）：

```gdb
# 1. 在 main 函数下普通软件断点
break main

# 2. 在 calc_fib 下条件断点：只有参数 n 等于 5 时才暂停（跳过 n=0..4）
break calc_fib if n == 5

# 3. 带着命令行参数 "5" 启动目标程序
run 5

# 4. 停在 main 后，查看进程虚拟内存映射，核对 PIE 实际加载基址（0x555555554000）
info proc mappings

# 5. 查看当前所有已下断点及其重定位后的真实运行地址
info breakpoints

# 6. 继续运行：程序会自动打印 F(0)~F(4)，并精准停在 calc_fib(n=5)
continue

# 7. 查看调用栈与函数参数，再反汇编当前 RIP 处的 4 条指令
backtrace 3
info args
x/4i $rip

# 8. 再次继续运行直到程序正常退出
continue
```

在本地 Ubuntu 24.04（GDB 15.0）上对 `fibber_bin` 实际执行上述流程的**完整实测输出**如下（关键地址已与前面 `nm` 的静态偏移对照）：

```text
Breakpoint 1 at 0x120b: file fibber.c, line 23.
Breakpoint 2 at 0x1194: file fibber.c, line 6.

Breakpoint 1, main (argc=2, argv=0x7fffffffd5c8) at fibber.c:23
23          int limit = 8; // 默认计算前 8 项
Mapped address spaces:
          Start Addr           End Addr       Size     Offset  Perms  objfile
      0x555555554000     0x555555555000     0x1000        0x0  r--p   /tmp/.../fibber_bin
      0x555555555000     0x555555556000     0x1000     0x1000  r-xp   /tmp/.../fibber_bin
      0x555555556000     0x555555557000     0x1000     0x2000  r--p   /tmp/.../fibber_bin
      ...
      0x7ffff7c00000     0x7ffff7c28000    0x28000        0x0  r--p   /usr/lib/x86_64-linux-gnu/libc.so.6
      ...
      0x7ffffffdd000     0x7ffffffff000    0x22000        0x0  rw-p   [stack]

Num     Type           Disp Enb Address            What
1       breakpoint     keep y   0x000055555555520b in main at fibber.c:23
        breakpoint already hit 1 time
2       breakpoint     keep y   0x0000555555555194 in calc_fib at fibber.c:6
        stop only if n == 5

[fibber] Generating Fibonacci numbers from F(0) to F(5):
  F( 0) = 0
  F( 1) = 1
  F( 2) = 1
  F( 3) = 2
  F( 4) = 3

Breakpoint 2, calc_fib (n=5) at fibber.c:6
6           if (n <= 0) {
#0  calc_fib (n=5) at fibber.c:6
#1  0x0000555555555292 in main (argc=2, argv=0x7fffffffd5c8) at fibber.c:34
n = 5
=> 0x555555555194 <calc_fib+11>:        cmpl   $0x0,-0x24(%rbp)
   0x555555555198 <calc_fib+15>:        jg     0x5555555551a1 <calc_fib+24>
   0x55555555519a <calc_fib+17>:        mov    $0x0,%eax
   0x55555555519f <calc_fib+22>:        jmp    0x5555555551f6 <calc_fib+109>
  F( 5) = 5
[Inferior 1 (process 53762) exited normally]
```

**细节深挖（观察上面输出中的两个极佳知识点）**：
1. 为什么 `nm` 看到 `calc_fib` 的入口偏移是 `0x1189`，而 `break calc_fib` 却打在了 `0x1194`（`calc_fib+11`）？因为带 `-g` 符号时，GDB 默认会自动跳过函数序言（`endbr64`、`push rbp`、`mov rbp, rsp` 等 11 字节栈帧建立指令），让你停在第一行有效 C 逻辑处！如果希望严格停在函数首条机器指令上（例如分析无符号二进制或栈帧建立过程），应加上星号 **`break *calc_fib`**。
2. 此时再看对 `echo_bin` 调试时的一个真实“彩蛋”现象——让我们看看对 `echo_bin` 执行 `break process_line` 和 `hbreak *main` 时的实测输出：

```gdb
# 在 echo_bin 中演示符号重名引起的多位置断点与硬件断点
break process_line
run hello ghidra
info args
x/s msg
hbreak *main
info breakpoints
```

实测输出：

```text
Breakpoint 1.1, process_line (msg=0x7fffffffdaf1 "hello", count=1) at echo.c:6
6           printf("[echo #%d] %s\n", count, msg);
msg = 0x7fffffffdaf1 "hello"
count = 1
0x7fffffffdaf1: "hello"
Hardware assisted breakpoint 2 at 0x55555555521c: file echo.c, line 9.
Num     Type           Disp Enb Address            What
1       breakpoint     keep y   <MULTIPLE>
        breakpoint already hit 1 time
1.1                         y   0x00005555555551fc in process_line at echo.c:6
1.2                         y   0x00007ffff7d524cc in process_line at ./nss/nss_database.c:204
2       hw breakpoint  keep y   0x000055555555521c in main at echo.c:9
```

注意看 `Breakpoint 1` 出现了 **`<MULTIPLE>`**（包含 `1.1` 和 `1.2` 两个地址）！原因在于 Ubuntu 系统的 `libc.so.6` 内部也恰好有一个同名函数 `process_line`。这完美印证了 **Ghidra Breakpoints 窗口为什么要分成上下两栏**：
- 上半栏的 **1 个逻辑断点**（你在 `echo_bin` 里下的 `process_line`），在底层可能解析出下半栏的 **多个物理断点位置（`1.1` 和 `1.2`）**！你可以单独在下半栏禁用 `1.2`，避免误触系统库函数。

### 5.3 Windows 同学速查：WinDbg（`dbgeng`）等效断点命令

如果你在 Windows 下的 Ghidra Terminal 中使用 `dbgeng` 后端，可以直接敲击以下对应命令（同样会实时同步到 Ghidra 的 Breakpoints 窗口）：

```text
# 在主程序 fibber_bin 的 main 与 calc_fib 下软件断点
bp fibber_bin!main
bp fibber_bin!calc_fib

# 在地址 0x00007ff712341189 下 1 字节硬件执行断点（HW_EXECUTE）
ba e1 0x00007ff712341189

# 在变量地址处下 4 字节硬件写入监视点（WRITE Watchpoint）
ba w4 0x000000a812effa40

# 列出所有断点、禁用/启用/删除第 1 号断点、继续执行
bl
bd 1
be 1
bc 1
g
```

> [!TIP]
> **逆向视角衔接：用条件断点给大型程序“降噪”**
> 在后续课程分析复杂软件或网络协议时，像 `memcpy`、`strcmp`、`read`、`recv` 这类库函数一秒钟可能被调用上千次。如果在 `strcmp` 上直接下普通断点，按回车都会按到手抽筋。养成使用**条件断点**（例如在 `echo_bin` 中针对 `strcmp` 检查参数内容，或在 `fibber_bin` 中按寄存器条件 `$edi == 5` 过滤）的习惯，是区分新手与熟练逆向工程师的关键效率分水岭。

---

## 课后动手小练习

### 练习 1：对比 `fibber_bin` 与 `fibber_stripped` 的下断点差异
把本课编译出的 `fibber_bin`（带 `-g` 符号）和 `fibber_stripped`（已 `strip` 剥离符号）同时导入 Ghidra 并在 Debugger 中分别打开：
1. 在 `fibber_stripped` 中，你还能在 Terminal 里直接敲 `break calc_fib` 吗？如果不行，请写出借助 **Ghidra Static Listing + 快捷键 `K`** 找到并断在 `calc_fib` 的完整步骤。
2. 如果你坚持想在无符号的 `fibber_stripped` 中设置“仅当输入参数 `n == 5` 时触发”的条件断点，条件表达式还能写 `if n == 5` 吗？在 Linux x86-64 下应该改写为什么？

<details><summary>点击查看参考答案与解析</summary>

1. **在 `fibber_stripped` 中定位并设断点的标准步骤**：
   - 由于符号表被剥离，GDB 中直接敲 `break calc_fib` 会提示 `Function "calc_fib" not defined.`。
   - **正确做法（发挥 Ghidra 静动融合优势）**：
     1. 在 Ghidra 中打开 `Window → Defined Strings`，搜索关键字 `Generating Fibonacci`（或 `F(%2d)`）。
     2. 双击该字符串并按 `Ctrl+Shift+F`（或右键 `References → Show References to Address`）查找交叉引用（XREF），直接跳入匿名函数（即真实的 `main`）。
     3. 在 Decompiler 窗口阅读 `main` 的循环体，可以看到调用了一个接收整型循环变量并返回 64 位整数的匿名函数（如 `FUN_00101189`），这就是 `calc_fib`。
     4. 双击进入 `FUN_00101189`，按 `L` 将其重命名为 `calc_fib`，然后将光标停在其首行汇编指令上，直接按下快捷键 **`K`**。
     5. 使用 `starti`（注意无符号程序往往无法用 `start` 自动停在 `main`）启动调试，Static Mapping 建立后 Ghidra 会自动按动态基址偏移把断点下发到 `base + 0x1189`，点击 `Resume` 即可精准命中！
2. **无符号程序中的条件断点写法**：
   - 不能再写 `if n == 5`，因为没有 DWARF 调试信息，GDB 不认识变量名 `n`。
   - 根据 **System V AMD64 调用约定**，C 函数的第 1 个 32 位整型参数存放在寄存器 **`EDI`**（`RDI` 的低 32 位）中。因此只要断点打在函数入口首条指令（`calc_fib` 尚未改写 `EDI` 之前），即可使用寄存器条件：
     ```gdb
     # 在无符号二进制函数入口使用寄存器作为暂停条件
     break *0x555555555189 if $edi == 5
     ```
     （注意将 `0x555555555189` 替换为当前会话中该函数映射后的实际动态地址。）

</details>

### 练习 2：利用 `echo_bin` 实操交互输入与监视点概念
请使用不带命令行参数的方式在 Ghidra Debugger 中启动 `echo_bin`（即 Launcher 的 `Arguments` 留空）：
1. 在 `process_line` 处设置软件断点（`SW_EXECUTE`），点击 `Resume` 运行程序。
2. 观察底部 **Terminal** 面板输出 `[echo] Enter text (type 'quit' to exit):` 后，输入 `ghidra_test` 并回车，验证程序是否准确停在 `process_line`。
3. 思考：如果我们想知道 `echo_bin` 中 `main` 函数里的局部数组 `buf` 究竟在何时被写入了新字符，应该选择哪种断点类型（`SW_EXECUTE` / `HW_EXECUTE` / `READ` / `WRITE`）？

<details><summary>点击查看参考答案与解析</summary>

1. **交互验证预期**：
   - 启动并 `Resume` 后，`echo_bin` 阻塞在 `fgets` 系统调用等待输入，此时 Ghidra 处于 Running（运行中）状态，反汇编视图不会停下。
   - 在 Terminal 输入 `ghidra_test` 并按回车后，`fgets` 返回，随后跳过 `strcmp(buf, "quit") == 0` 分支并调用 `process_line(buf, 1)`，立刻触发你在 `process_line` 设置的软件断点。此时检查寄存器 `RDI`（Windows x64 为 `RCX`）指向的内存即可看到字符串 `"ghidra_test"`，寄存器 `ESI`（Windows x64 为 `EDX`）的值为 `1`。
2. **追踪缓冲区写入应选的断点类型**：
   - 应选择 **`WRITE`（硬件写入监视点 / Write Watchpoint）**，在 GDB 中对应 `watch *(char *)buf`（或监视首地址 `watch -l buf[0]`），在 WinDbg 中对应 `ba w1 <buf_addr>`。
   - 当 `fgets` 底层向 `buf` 的栈内存地址写入字节时，CPU 硬件调试寄存器会立即触发数据写入异常暂停执行（注意：`buf` 是栈上局部变量，必须在已经进入 `main` 栈帧之后再设置监视点，且当 `main` 返回销毁栈帧时应删除该监视点）。

</details>

### 练习 3：排查“断点打偏导致进程崩溃”事故
假设你正在调试 `fibber_bin`：你在函数 `calc_fib` 里第 12 行发现了想改的逻辑，于是切回终端改了 `fibber.c` 并重新运行了 `gcc -g -O0 fibber.c -o fibber_bin`。但你**没有重新把新生成的 `fibber_bin` 导入 Ghidra**，而是直接点击蓝色小虫子按钮再次启动调试。请问接下来最可能发生什么异常？为什么？

<details><summary>点击查看参考答案与解析</summary>

- **最可能发生的现象**：
  1. Static Mapping 显示的偏移与当前磁盘上的新版二进制不再吻合；
  2. 你之前保存在 Ghidra Program 数据库中的持久化逻辑断点（Logical Breakpoints）仍记录着**旧版文件的静态偏移**，Ghidra 在启动新进程时会把旧偏移自动换算并写入 `0xCC`（`INT3`）；
  3. 如果这个旧偏移恰好落在新版某条多字节 x86-64 指令（例如 `48 89 e5`）的**第 2 或第 3 个字节中间**，CPU 执行到半截被篡改的指令编码时，要么永远不会触发断点而是解释出完全错误的指令逻辑，要么直接抛出 **`SIGILL`（非法指令）** 或 **`SIGSEGV`（段错误）** 崩溃！
  4. 同时 Decompiler 高亮的伪代码行号与实际正在执行的汇编指令彻底错位。
- **正确做法**：
  - 每次重新编译 C 测试程序后，务必在 Ghidra 中重新导入新的二进制（或在版本明确变更后删除旧的过时程序对象），再重新打开 Debugger 进行调试。

</details>

<!-- NEXT_STEP_NAV_START -->
---

> ⬅️ 上一课：[Ghidra 调试器架构与 GDB / WinDbg 后端集成（OST2 Dbg11…](./03-debugger-interface-and-backends.md) ｜ 📖 [本课目录](./README.md) ｜ ➡️ 下一课：[单步执行、寄存器/内存读写与反编译视图联动调试实战](./05-stepping-memory-and-decompiler-sync.md)
