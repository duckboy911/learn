# 模块 3：启动（run/start）、暂停、继续与重启调试会话（OST2 Dbg1012 — Module 3: Starting, Stopping, Restarting Binaries）

> 📍 **当前位置**：[首页](../../README.md) › [🧭 通关向导](../../LEARNING-PATH.md) › [阶段 3](../README.md) › [3.5 GDB 动态调试系统课（OST2 Dbg1012）](./README.md) › 第 3 / 9 课

> | 项目 | 内容 |
> | :--- | :--- |
> | **所属阶段** | [阶段 3：建立逆向思维 + 核心免费工具（Ghidra / GDB）](../README.md) |
> | **所属课程** | [3.5 OST2 系统课 — Debuggers 1012: Introductory GDB](./README.md)（第 3 / 9 课） |
> | **原视频 / 课程直达链接** | [OST2 Dbg1012 — Debuggers 1012: Introductory GDB](https://p.ost2.fyi/courses/course-v1:OpenSecurityTraining2+Dbg1012_IntroGDB+2024_v1/about) |
> | **时长 / 章节范围** | OST2 官网课程模块（Module 3: Starting, Stopping, Restarting Binaries） |
> | **前置知识** | Linux 命令行与进程基础、ELF 可执行文件基础、[模块 1 编译测试程序](./01-create-test-executable.md) 与 [模块 2 加载二进制进入 GDB](./02-loading-binaries.md) |
> | **资料溯源与严谨度标注** | 基于本集原视频元数据与对应核心逆向技术原理编写，原样本逐帧细节与偏移请对照原视频；本文全部 C 源码与 GDB 交互输出均基于本地 Ubuntu x86-64 环境（GCC 13.3 + GNU GDB 15.0）实测验证，可直接零门槛复现 |

## 本节学习目标

学完本课后，你将能够：

1. 区分 **GDB 调试器进程** 与 **Inferior（被调试目标进程）** 的生命周期，不再混淆 `kill` 与 `quit`。
2. 掌握 **`run`（`r`）**、**`start`** 与 **`starti`** 的核心差异，明确去符号（Stripped）二进制与 `.init_array` 场景下的选型。
3. 熟练配置、查看、清空启动参数（`set args` / `show args`）与输入输出重定向（`<` / `>`）。
4. 能够在程序死循环或阻塞时用 **`Ctrl+C`（`SIGINT`）** 暂停执行，检查现场并用 **`continue`（`c`）** 恢复。
5. 明确原地重启与 `kill` 后重启的行为规律：哪些调试配置跨重启保留，哪些运行态内存会重置。

## 核心英文术语对照表

| 英文术语 | 中文含义 | 本课核心理解 |
| :--- | :--- | :--- |
| **Inferior (Debuggee)** | 被调试目标进程 | GDB 内部对正在调试的目标进程的称呼，与 GDB 自身是两个独立的操作系统进程 |
| **Debug Session** | 调试会话 | 从启动 GDB 加载二进制到最终 `quit` 退出之间的完整交互周期，可包含多次进程重启 |
| **`run` (`r`)** | 启动并持续运行 | 创建目标进程并全速执行，直到命中断点、收到未忽略的信号或程序自然退出 |
| **`start`** | 启动并停在 `main` | 自动在 `main` 处设置一个临时断点（`tbreak`）再执行 `run`，依赖符号表存在 `main` |
| **`starti`** | 启动并停在首条机器指令 | 在动态链接器（或静态入口）执行第一条指令前暂停，不依赖任何符号，适合去符号逆向 |
| **Temporary Breakpoint (`tbreak`)** | 临时断点 | 命中一次后自动销毁的断点，正是 `start` 命令底层依赖的实现机制 |
| **`.init_array` Constructor** | 初始化构造函数段 | ELF 中先于 `main()` 执行的初始化函数列表，使用 `start` 会直接越过它们 |
| **Signal (`SIGINT`)** | 操作系统中断信号 | 按下 `Ctrl+C` 发送的中断信号；GDB 默认拦截它来暂停目标进程而非杀死目标 |
| **`continue` (`c`)** | 继续执行 | 让处于暂停（Stopped）状态的目标进程恢复全速运行，直到下一次暂停事件 |
| **`kill` (`k`)** | 终止目标进程 | 立即结束当前 Inferior 进程但不退出 GDB，已设断点与启动参数全部保留 |
| **Stripped Binary** | 去符号二进制文件 | 移除了 `.symtab` 符号表的可执行文件，`start` 无法定位 `main`，必须使用 `starti` 或入口地址 |
| **`ptrace`** | 进程追踪系统调用 | Linux 内核提供的调试原语，GDB 借此接管目标进程的启动、信号拦截、暂停与恢复 |

---

## 一、先立宏观心智模型：GDB 进程与 Inferior 生命周期

在上一课（模块 2）中，你已经学会了通过 `gdb ./target` 或进入 GDB 后执行 `file ./target` 将二进制文件加载进来。但新手最容易产生的一个错觉是：**“加载完文件后，程序就已经开始运行了”**——其实不然！

在 GDB 的世界里，存在两个完全独立的进程实体：
- **GDB 本身（Debugger）**：负责解析 ELF 符号、管理断点列表、记住你配置的启动参数，并通过 Linux 内核的 `ptrace` 系统调用控制目标。
- **Inferior（被调试进程）**：真正被加载到内存里跑起来的目标程序。在敲下 `run` / `start` / `starti` 之前，系统里**根本还没有创建目标进程**（PID 不存在，堆和栈也未映射）。

掌握下面这张状态流转图，你就打通了整个模块 3 的所有命令关系：

```mermaid
flowchart LR
    A["1. 已加载文件\n尚无目标进程"] -->|"run / start / starti"| B["2. 运行中 Running\n分配新 PID"]
    B -->|"命中断点 / Ctrl+C / 崩溃信号"| C["3. 已暂停 Stopped\n可查寄存器与栈"]
    C -->|"continue (c)"| B
    B -->|"正常 return / exit"| D["4. 已退出 Exited\n保留断点与参数"]
    C -->|"kill (k)"| D
    D -->|"再次 run / start"| B
    C -->|"原地 run 并确认 y"| B
    A -->|"quit (q)"| E["5. 退出 GDB"]
    D -->|"quit (q)"| E
```

> [!TIP]
> **逆向视角衔接**：资深逆向工程师很少为了“重跑一遍”而反复 `quit` 重开 `gdb`。只要留在同一个会话里，无论执行多少次 `kill` 与 `run`，已设置的**断点、条件断点、监视点、参数与便捷变量（`$base` 等）都会保留**，大幅提升分析效率。

---

## 二、准备本地可复现教学实验程序

为了把 `run`、`start`、`starti`、`Ctrl+C` 暂停、参数传递与去符号差异全部用真实结果看透，我们在本地 `/tmp/ost2_dbg1012_lab/` 编写一个包含三个教学机关的小程序 `session_lab.c`：
1. 一个用 `__attribute__((constructor))` 修饰的 `pre_main_init()` 函数，它位于 ELF 的 `.init_array` 段，**会在 `main()` 之前由 C 运行时库自动调用**；
2. 普通参数校验与求和功能（接收 `argv[1]` 计算字节累加和）；
3. `--loop` 心跳死循环模式（用于实操 `Ctrl+C` 强制中断正在运行的程序）。

```c
// session_lab.c — OST2 Dbg1012 Module 3 本地教学实验程序
#include <stdio.h>
#include <stdlib.h>
#include <string.h>
#include <unistd.h>

static int g_init_token = 0;

// GCC 构造函数：位于 ELF 的 .init_array 段，会在 main() 之前自动执行
__attribute__((constructor))
static void pre_main_init(void) {
    g_init_token = 0x1337;
    puts("[.init_array] pre_main_init() executed before main!");
}

// 计算输入字符串的 ASCII 累加校验和
int compute_checksum(const char *s) {
    int sum = 0;
    for (size_t i = 0; s[i] != '\0'; i++) {
        sum += (unsigned char)s[i];
    }
    return sum;
}

int main(int argc, char *argv[]) {
    // 打印当前 PID、参数个数及构造函数写入的全局令牌
    printf("[main] PID=%d, argc=%d, g_init_token=0x%x\n", getpid(), argc, g_init_token);

    if (argc < 2) {
        puts("[main] Usage: ./session_lab <keyword | --loop>");
        return 1;
    }

    // 死循环模式：演示在程序持续运行或阻塞时用 Ctrl+C 中断
    if (strcmp(argv[1], "--loop") == 0) {
        puts("[main] Entering heartbeat loop (press Ctrl+C in GDB to pause)...");
        int tick = 0;
        while (1) {
            tick++;
            printf("[loop] tick=%d\n", tick);
            fflush(stdout);
            sleep(1);
        }
    }

    int score = compute_checksum(argv[1]);
    printf("[main] argv[1]=\"%s\" -> checksum=%d (0x%x)\n", argv[1], score, score);
    return 0;
}
```

编译出**带完整调试符号**的 `session_lab` 和**去除所有符号表**的 `session_lab_stripped` 两份对照样本：

```bash
mkdir -p /tmp/ost2_dbg1012_lab
# 1. 编译带 DWARF 调试信息、关闭优化的可执行文件
gcc -g -O0 /tmp/ost2_dbg1012_lab/session_lab.c -o /tmp/ost2_dbg1012_lab/session_lab

# 2. 复制一份并用 strip 移除全部符号表，模拟真实逆向遇到的未知闭源样本
cp /tmp/ost2_dbg1012_lab/session_lab /tmp/ost2_dbg1012_lab/session_lab_stripped
strip --strip-all /tmp/ost2_dbg1012_lab/session_lab_stripped

# 3. 检查两个文件的 ELF 属性差异
file /tmp/ost2_dbg1012_lab/session_lab /tmp/ost2_dbg1012_lab/session_lab_stripped
```

实测输出：

```text
/tmp/ost2_dbg1012_lab/session_lab:          ELF 64-bit LSB pie executable, x86-64, ..., with debug_info, not stripped
/tmp/ost2_dbg1012_lab/session_lab_stripped: ELF 64-bit LSB pie executable, x86-64, ..., stripped
```

---

## 三、启动程序的三把钥匙：`run`、`start` 与 `starti`

很多教材只教 `run`，但做二进制逆向时，选错启动命令轻则让程序直接跑飞、重则直接漏掉早于 `main()` 执行的关键初始化或检测代码。我们逐一对比这三条核心启动命令。

### 3.1 `run`（缩写 `r`）：全速启动、传参与 I/O 重定向

`run` 会让 GDB 启动一个新的目标进程并**一路运行**，直到碰见断点、触发异常信号或结束退出。如果没有提前下断点，程序就会一口气跑完：

```text
# 进入 GDB（-q 静默免去版权刷屏）
$ gdb -q /tmp/ost2_dbg1012_lab/session_lab
Reading symbols from /tmp/ost2_dbg1012_lab/session_lab...

# 1. 不带参数直接 run：因为没有断点，程序直接执行完毕并返回退出码 01
(gdb) run
[.init_array] pre_main_init() executed before main!
[main] PID=54076, argc=1, g_init_token=0x1337
[main] Usage: ./session_lab <keyword | --loop>
[Inferior 1 (process 54076) exited with code 01]

# 2. 使用 set args 预设启动参数，并用 show args 确认
(gdb) set args OST2_GDB
(gdb) show args
Argument list to give program being debugged when it is started is "OST2_GDB".

# 3. 再次执行不带参数的 run：GDB 自动沿用刚才的 args！
(gdb) run
[.init_array] pre_main_init() executed before main!
[main] PID=54079, argc=2, g_init_token=0x1337
[main] argv[1]="OST2_GDB" -> checksum=596 (0x254)
[Inferior 1 (process 54079) exited normally]

# 4. 直接在 run 后跟新参数：不仅本次生效，还会覆盖之前的 args 记录！
(gdb) run ReverseEng
[.init_array] pre_main_init() executed before main!
[main] PID=54080, argc=2, g_init_token=0x1337
[main] argv[1]="ReverseEng" -> checksum=1014 (0x3f6)
[Inferior 1 (process 54080) exited normally]
(gdb) show args
Argument list to give program being debugged when it is started is "ReverseEng".

# 5. 想彻底清空启动参数？执行不带任何内容的 set args 即可
(gdb) set args
(gdb) show args
Argument list to give program being debugged when it is started is "".
```

除了命令行参数，`run` 同样支持类 Shell 的**标准输入/输出重定向**，这在向目标喂入二进制测试文件或捕获海量输出时非常顺手：

```text
# 将标准输出重定向到文件（注意目标程序输出不会刷屏，会写入 out.txt）
(gdb) run OST2_GDB > /tmp/ost2_dbg1012_lab/out.txt
[Inferior 1 (process 54520) exited normally]

# 若目标程序从 stdin 读取数据（如 fgets / scanf / read），可用 < 喂入测试文件
(gdb) run < /tmp/ost2_dbg1012_lab/payload.txt
```

> [!WARNING]
> **高频踩坑：`run` 不带参数 ≠ 清空参数！**
> 许多初学者先执行了 `run secret123`，下一轮想测试无参数启动时直接敲 `run`，结果发现 `argc` 依然是 2！因为 GDB 会**自动记忆上一次 `run` 或 `set args` 的参数列表**。务必使用空命令 `set args` 显式清空参数，再执行 `run`。

### 3.2 `start`：在 `main()` 处自动停下的便捷命令

当你不想手动先敲 `b main` 再敲 `r` 时，`start` 命令一步到位：它会在 `main` 函数入口设一个**临时断点（Temporary Breakpoint）**并启动程序；一旦停在 `main`，这个临时断点便自动销毁，不会弄脏你的断点列表：

```text
(gdb) start OST2_GDB
Temporary breakpoint 1 at 0x124e: file /tmp/ost2_dbg1012_lab/session_lab.c, line 27.
[.init_array] pre_main_init() executed before main!

Temporary breakpoint 1, main (argc=2, argv=0x7fffffffd388) at /tmp/ost2_dbg1012_lab/session_lab.c:27
27	    printf("[main] PID=%d, argc=%d, g_init_token=0x%x\n", getpid(), argc, g_init_token);
(gdb) info inferiors
  Num  Description       Connection           Executable
* 1    process 54087     1 (native)           /tmp/ost2_dbg1012_lab/session_lab
(gdb) info program
Last stopped for thread 1 (Thread 0x7ffff7fa6740 (LWP 54087)).
	Using the running image of child process 54087.
Program stopped at 0x55555555524e.
It stopped at a breakpoint that has since been deleted.
(gdb) c
Continuing.
[main] PID=54087, argc=2, g_init_token=0x1337
[main] argv[1]="OST2_GDB" -> checksum=596 (0x254)
[Inferior 1 (process 54087) exited normally]
```

请仔细盯住上面输出里的第 3 行：

```text
[.init_array] pre_main_init() executed before main!
```

**它竟然在 GDB 停在 `main` 之前就已经打印出来了！** 这暴露出 `start` 的两大天然局限：
1. **会直接放行 `main()` 之前的全部启动代码**（包括动态链接器加载与 `.init_array` 构造函数）；
2. **遇到去符号（Stripped）二进制直接失效**！让我们在 `session_lab_stripped` 上实测验证：

```text
$ gdb -q /tmp/ost2_dbg1012_lab/session_lab_stripped
Reading symbols from /tmp/ost2_dbg1012_lab/session_lab_stripped...
(No debugging symbols found in /tmp/ost2_dbg1012_lab/session_lab_stripped)
(gdb) start
Function "main" not defined.
Make breakpoint pending on future shared library load? (y or [n]) n
[.init_array] pre_main_init() executed before main!
[main] PID=54096, argc=1, g_init_token=0x1337
[main] Usage: ./session_lab <keyword | --loop>
[Inferior 1 (process 54096) exited with code 01]
```

看到危险之处了吗？对去符号程序执行 `start` 且输入 `n` 后，GDB 根本停不下来，而是**直接把陌生二进制从头到尾完整执行了一遍**！如果这是恶意样本分析实验中的未知二进制，这种误操作会直接让样本在未受控状态下运行！

### 3.3 `starti`：逆向工程师的安全起手式（停在首条机器指令）

`starti`（Start at first **i**nstruction）完美解决了上述两个痛点：它不查找 `main` 符号，而是在操作系统把进程映射进内存后、**执行第一条用户态机器指令之前**立刻把控制权交给你：

```text
$ gdb -q /tmp/ost2_dbg1012_lab/session_lab_stripped
(gdb) set disassembly-flavor intel
(gdb) starti OST2_GDB
Program stopped.
0x00007ffff7fe4540 in _start () from /lib64/ld-linux-x86-64.so.2
(gdb) x/3i $pc
=> 0x7ffff7fe4540 <_start>:	mov    rdi,rsp
   0x7ffff7fe4543 <_start+3>:	call   0x7ffff7fe51d0 <_dl_start>
   0x7ffff7fe4548 <_dl_start_user>:	mov    r12,rax
(gdb) info inferiors
  Num  Description       Connection           Executable
* 1    process 54105     1 (native)           /tmp/ost2_dbg1012_lab/session_lab_stripped
```

对比刚才 `start` 的输出可以清晰看到：
- 此时屏幕**完全没有打印** `[.init_array] pre_main_init() executed before main!`，说明程序里的任何业务逻辑和构造函数**一行都还没跑**；
- 当前程序计数器 `$pc`（x86-64 下即 `$rip`）精准停在动态链接器 `ld-linux-x86-64.so.2` 的 `_start` 入口指令；
- 此时进程已经创建（PID = `54105`），主程序的 PIE 基址已经确定，你可以随时用 `info proc mappings` 查出主程序加载基址，再精确下断点到目标偏移地址（参见前文 PIE 调试专题）。

下表总结了三种启动命令的选型速查：

| 命令 | 停驻位置 | 是否依赖符号表 | 是否早于 `.init_array` | 最佳适用场景 |
| :--- | :--- | :---: | :---: | :--- |
| **`run` (`r`)** | 下一个已设断点或程序结束 | 否 | 取决于断点位置 | 已布好断点，直接跑向目标逻辑或重跑测试 |
| **`start`** | `main()` 函数入口（临时断点） | **是（需 `main`）** | **否**（构造函数已跑完） | 源码调试或带符号教学程序快速进 `main` |
| **`starti`** | 进程第一条用户态指令 | **否** | **是**（绝对零业务执行） | **去符号逆向**、PIE 基址计算、拦截 `.init_array` 与加壳入口 |

> [!TIP]
> **逆向视角衔接**：很多安全竞赛题（CTF）和商业软件保护机制会把反调试检测（例如检测 `ptrace` 附加状态或解密字符串表）藏在 `__attribute__((constructor))` 或 ELF 的 `.init_array` / TLS 回调中。如果习惯性地敲 `start`，等停在 `main()` 时反调试早已触发退出或数据已被篡改；养成对未知样本优先使用 `starti` 的习惯，就能牢牢掌握第一控制权。

---

## 四、暂停与继续：接管卡死程序与信号拦截原理

程序启动之后，如果它进入了一个死循环（例如网络服务主循环、定时心跳任务），或者卡在等待用户输入的状态，此时终端里并没有 `(gdb)` 提示符，你该怎么夺回控制权？

### 4.1 按 `Ctrl+C` 发送 `SIGINT` 暂停正在运行的进程

让我们用 `--loop` 参数启动 `session_lab`，观察按下 `Ctrl+C` 后 GDB 内部发生了什么：

```text
(gdb) run --loop
Starting program: /tmp/ost2_dbg1012_lab/session_lab --loop
[.init_array] pre_main_init() executed before main!
[main] PID=54510, argc=2, g_init_token=0x1337
[main] Entering heartbeat loop (press Ctrl+C in GDB to pause)...
[loop] tick=1
[loop] tick=2
^C
Program received signal SIGINT, Interrupt.
0x00007ffff7ceca7a in __GI___clock_nanosleep (...)
    at ../sysdeps/unix/sysv/linux/clock_nanosleep.c:78
(gdb) bt 3
#0  0x00007ffff7ceca7a in __GI___clock_nanosleep (...)
#1  0x00007ffff7cf9a27 in __GI___nanosleep (...)
#2  0x00007ffff7d0ec63 in __sleep (seconds=0) at ../sysdeps/posix/sleep.c:55
(More stack frames follow...)
```

通过 `bt 3`（打印最近 3 层调用栈），我们一眼就能定位程序卡在了 `sleep(1)` 底层的 `clock_nanosleep` 系统调用里！

### 4.2 为什么 `Ctrl+C` 在 GDB 里没有直接杀死目标？

在普通终端里按 `Ctrl+C`，操作系统向进程投递 `SIGINT` 信号，默认会导致进程立即终止退出。但在 GDB 调试下，Linux 内核通过 `ptrace` 把所有信号**优先上报给调试器 GDB**。用 `info signals SIGINT` 可以看到 GDB 的默认信号策略：

```text
(gdb) info signals SIGINT
Signal        Stop	Print	Pass to program	Description
SIGINT        Yes	Yes	No		Interrupt
```

看这三列开关就一目了然了：
- **`Stop = Yes`**：收到 `SIGINT` 时立刻暂停目标进程，交出 `(gdb)` 提示符；
- **`Print = Yes`**：在屏幕打印 `Program received signal SIGINT, Interrupt.`；
- **`Pass to program = No`**：当你稍后敲 `continue`（`c`）恢复运行时，**不要**把这个 `SIGINT` 转发给目标程序，仿佛刚才什么都没发生一样继续跑！

### 4.3 用 `continue`（缩写 `c`）恢复全速执行

检查完现场（或按模块 4/5 补下新断点、修改完变量）后，输入 `continue` 或单字母 `c` 即可让程序继续执行：

```text
(gdb) c                # 恢复目标进程运行（SIGINT 不会被传递给程序）
(gdb) c 5              # 进阶用法（仅停在断点处有效）：忽略当前断点接下来 4 次命中，第 5 次才停
```

注意：`c <N>`（即 `continue <N>`）仅在程序**当前停在某个断点处**时才会生效，用于忽略该断点后续 `N-1` 次命中；如果像上文 4.1–4.2 节那样因 `Ctrl+C`（`SIGINT`）信号中断而停在非断点位置，执行 `c 5` 时 GDB 会忽略数字参数并提示 `Not stopped at any breakpoint; argument ignored.`。

> [!TIP]
> **逆向视角衔接**：在分析包含多层嵌套循环或未知休眠等待的二进制时，不必从入口傻傻单步。先直接 `run` 让它跑到“卡住”或“忙等”状态，按一次 `Ctrl+C` 中断，立刻敲 `bt` 看调用栈——往往一秒就能定位到核心事件循环或阻塞函数所在地址！

---

## 五、终止目标（`kill`）、原地重启与退出调试器（`quit`）

分析过程中你经常需要反复重跑同一个程序，验证不同的输入分支或重新观察某个崩溃前的状态。务必分清下面三个动作的边界：

### 5.1 `kill`（缩写 `k`）：干掉目标进程，保住调试战果

```text
# 先在 compute_checksum 处设一个断点并运行命中它
(gdb) b compute_checksum
Breakpoint 1 at 0x11f9: file /tmp/ost2_dbg1012_lab/session_lab.c, line 18.
(gdb) run OST2_GDB
[.init_array] pre_main_init() executed before main!
[main] PID=54113, argc=2, g_init_token=0x1337

Breakpoint 1, compute_checksum (s=0x7fffffffd7b3 "OST2_GDB") at /tmp/ost2_dbg1012_lab/session_lab.c:18
18	    int sum = 0;

# 查看当前正在运行的 Inferior（PID=54113）
(gdb) info inferiors
  Num  Description       Connection           Executable
* 1    process 54113     1 (native)           /tmp/ost2_dbg1012_lab/session_lab

# 终止当前目标进程（不会退出 GDB！）
(gdb) kill
Kill the program being debugged? (y or n) y
[Inferior 1 (process 54113) killed]

# 验证：进程已变为 <null>，但 Breakpoint 1 完好无损！
(gdb) info inferiors
  Num  Description       Connection           Executable
* 1    <null>                                 /tmp/ost2_dbg1012_lab/session_lab
(gdb) info breakpoints
Num     Type           Disp Enb Address            What
1       breakpoint     keep y   0x00005555555551f9 in compute_checksum at /tmp/ost2_dbg1012_lab/session_lab.c:18
	breakpoint already hit 1 time

# 带着新参数重新启动：分配全新 PID=54116，断点 1 自动再次生效！
(gdb) run ReverseEng
[.init_array] pre_main_init() executed before main!
[main] PID=54116, argc=2, g_init_token=0x1337

Breakpoint 1, compute_checksum (s=0x7fffffffd7b1 "ReverseEng") at /tmp/ost2_dbg1012_lab/session_lab.c:18
18	    int sum = 0;
```

### 5.2 原地直接重启：`run` / `start` 的快捷覆盖

如果目标进程当前正停在某个断点（或 `Ctrl+C` 中断处），你甚至不需要先手动敲 `kill`，直接输入 `run` 或 `start`，GDB 会主动询问是否从头重启：

```text
(gdb) run OST2_GDB
The program being debugged has been started already.
Start it from the beginning? (y or n) y
Starting program: /tmp/ost2_dbg1012_lab/session_lab OST2_GDB
[.init_array] pre_main_init() executed before main!
[main] PID=54513, argc=2, g_init_token=0x1337
[main] argv[1]="OST2_GDB" -> checksum=596 (0x254)
[Inferior 1 (process 54513) exited normally]
```

如果你觉得每次重启都要敲 `y` 太繁琐，可以在当前会话执行 `set confirm off` 关闭交互确认（但注意这也会跳过 `quit` 与 `delete` 的二次确认，新手建议熟悉后再使用）。

### 5.3 重启前后：什么保留，什么清零？

用一张清晰的内存/会话对照表彻底杜绝重启误解：

```text
+----------------------------------+----------------------------------+
|     重启后【保留】在 GDB 会话中      |     重启后【清零/重建】的新进程状态    |
+----------------------------------+----------------------------------+
| 1. 已设置的普通/条件断点 (b)        | 1. 进程 PID（OS 分配全新 PID）       |
| 2. 已配置的命令行参数 (set args)    | 2. 所有 CPU 寄存器与标志位           |
| 3. GDB 自定义便捷变量 (set $x = 1) | 3. 栈帧、堆内存、全局变量与打开的文件  |
| 4. 显示配置 (disassembly-flavor)   | 4. 运行时手动改写的内存字节/临时补丁   |
+----------------------------------+----------------------------------+
```

> [!WARNING]
> **避坑指南：重新编译与运行时内存补丁的注意点**
> 1. 在另一终端重新编译同一路径的二进制后，回到 GDB 敲 `run` 会自动重新读取符号（提示 `... has changed; re-reading symbols.`）；如更换文件名或怀疑未刷新，手动执行 `file /path/to/binary` 即可。
> 2. 用 `set` 在内存中临时修改的变量或指令（模块 5/9）仅存在于 RAM，**一旦 `run` 重启便会清空**，不会改动磁盘文件。
> 3. 若是通过 `attach` 附加的外部运行进程（模块 7），退出前应用 `detach` 放行而非 `kill`，避免误杀目标服务。

### 5.4 干净退出调试器：`quit`（缩写 `q`）

所有分析结束后，输入 `quit`（或 `q`，或快捷键 `Ctrl+D`）离开 GDB。如果此时还有一个处于暂停态的 Inferior 尚未结束，GDB 会提醒：

```text
(gdb) quit
A debugging session is active.

	Inferior 1 [process 54510] will be killed.

Quit anyway? (y or n) y
```

确认 `y` 后，GDB 会先清理子进程，再安全退出返回 Shell。

---

## 课后动手小练习

### 练习 1：精准选型——`run`、`start` 与 `starti` 实战判别

假设你刚拿到一个陌生的 Linux 64 位二进制文件 `mystery_bin`，先用 `file mystery_bin` 看到输出为 `ELF 64-bit LSB pie executable, x86-64, dynamically linked, stripped`。
1. 如果你直接进 GDB 执行 `start` 并在提示时回答 `n`，会发生什么现象？为什么会有安全风险？
2. 正确的安全启动命令是什么？执行该命令后，程序里写在 `__attribute__((constructor))` 中的初始化代码有没有被执行？

<details><summary>点击查看参考答案与解析</summary>

1. **执行 `start` 并回答 `n` 的后果**：因为 `mystery_bin` 是 `stripped`（已去除符号表），GDB 找不到 `main` 函数符号，会报错 `Function "main" not defined.` 并询问是否设为待定断点（Pending Breakpoint）。回答 `n` 后，GDB 不会设下任何断点，而是**直接全速运行整个 `mystery_bin` 直到退出**。如果这是待分析的可疑或未知样本，它会不受控制地直接执行全部逻辑。
2. **正确做法**：使用 **`starti`**。它会让进程停在动态链接器（或静态入口）的第一条用户态机器指令处，不依赖任何符号表。此时整个进程的 `.init_array`（即 `__attribute__((constructor))` 构造函数）和 `main()` **全都尚未执行**，是最安全的分析起手点。

</details>

### 练习 2：排查参数“幽灵残留”问题

某位同学在 GDB 中依次执行了以下 4 条命令测试 `session_lab`：
```text
(gdb) run alpha
(gdb) run
(gdb) kill
(gdb) run
```
请问：在第 2 次 `run` 时，程序收到的 `argv[1]` 是什么？第 3 行执行 `kill` 后，GDB 会提示什么？如果想在第 4 行让程序以“**不传任何命令行参数（`argc == 1`）**”的方式启动，应当在 `run` 之前补充哪一条命令？

<details><summary>点击查看参考答案与解析</summary>

1. **第 2 次 `run` 收到的 `argv[1]`**：依然是 `"alpha"`。因为第 1 次 `run alpha` 不仅把 `"alpha"` 传给了该次运行，还把它写入了 GDB 会话的 `args` 配置中；后续不带参数调用 `run` 会自动复用已保存的 `args`。
2. **第 3 行执行 `kill` 的提示**：因为第 2 次 `run` 在没有断点的情况下已经自然执行完毕并退出了（`exited normally`），此时没有存活的 Inferior 进程，敲 `kill` 会提示 `The program is not being run.`。
3. **以无参数方式启动的正确命令**：在 `run` 之前执行一条空的 **`set args`**（后面不跟任何内容），用 `show args` 可确认其变为 `""`，再执行 `run` 即可使 `argc == 1`。

</details>

### 练习 3：本地动手复现——死循环中断与原地重启闭环

请将本文第二节的 `session_lab.c` 保存到 `/tmp/ost2_dbg1012_lab/session_lab.c` 并编译运行，亲手完成以下完整调试闭环（实验完毕后记得 `rm -rf /tmp/ost2_dbg1012_lab` 清理临时目录）：
1. 用 GDB 加载 `session_lab`，执行 `run --loop`，等待打印出 `tick=2` 后按 `Ctrl+C` 中断。
2. 在停驻状态下用 `info inferiors` 记录当前 PID，再输入 `c` 观察程序是否能无报错地继续打印 `tick=3`、`tick=4`。
3. 再次按 `Ctrl+C` 中断，直接输入 `run OST2_GDB` 原地重启，对比新旧两次运行的 PID 是否不同，观察 `g_init_token` 是否保持 `0x1337`。

<details><summary>点击查看参考答案与解析</summary>

核心命令序列与预期观察结果如下：
```text
$ gcc -g -O0 /tmp/ost2_dbg1012_lab/session_lab.c -o /tmp/ost2_dbg1012_lab/session_lab
$ gdb -q /tmp/ost2_dbg1012_lab/session_lab
(gdb) run --loop
[.init_array] pre_main_init() executed before main!
[main] PID=54510, argc=2, g_init_token=0x1337
[main] Entering heartbeat loop (press Ctrl+C in GDB to pause)...
[loop] tick=1
[loop] tick=2
^C
Program received signal SIGINT, Interrupt.
(gdb) info inferiors          # 记录旧 PID（例如 54510）
(gdb) c                       # SIGINT 默认 Pass=No，进程平滑恢复，继续输出 tick=3, tick=4
^C
(gdb) run OST2_GDB            # 询问是否重头启动时输入 y
The program being debugged has been started already.
Start it from the beginning? (y or n) y
[.init_array] pre_main_init() executed before main!
[main] PID=54513, argc=2, g_init_token=0x1337
[main] argv[1]="OST2_GDB" -> checksum=596 (0x254)
[Inferior 1 (process 54513) exited normally]
(gdb) quit
```
- **核心结论**：`Ctrl+C` 后输入 `c` 能无缝恢复同一个 PID 的进程；而原地 `run` 会销毁旧进程并由内核创建全新 PID 的进程，并重新执行 `.init_array` 中的 `pre_main_init()` 将 `g_init_token` 再次初始化为 `0x1337`。

</details>

<!-- NEXT_STEP_NAV_START -->
---

> ⬅️ 上一课：[将二进制文件加载进 GDB 与基础启动参数](./02-loading-binaries.md) ｜ 📖 [本课目录](./README.md) ｜ ➡️ 下一课：[软件断点、条件断点、硬件监视点（watchpoint）与断点管理](./04-working-with-breakpoints.md)
