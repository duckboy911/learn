# 模块 7：附加（attach）正在运行的用户态进程与权限配置（OST2 Dbg1012 — Module 7: Attaching to Running Userspace Processes）

> 📍 **当前位置**：[首页](../../README.md) › [🧭 通关向导](../../LEARNING-PATH.md) › [阶段 3](../README.md) › [3.5 GDB 动态调试系统课（OST2 Dbg1012）](./README.md) › 第 7 / 9 课

> | 项目 | 内容 |
> | :--- | :--- |
> | **所属阶段** | [阶段 3：建立逆向思维 + 核心免费工具（Ghidra / GDB）](../README.md) |
> | **所属课程** | [3.5 OST2 系统课 — Debuggers 1012: Introductory GDB](./README.md)（第 7 / 9 课） |
> | **原视频 / 课程直达** | [OpenSecurityTraining2 — Debuggers 1012: Introductory GDB](https://p.ost2.fyi/courses/course-v1:OpenSecurityTraining2+Dbg1012_IntroGDB+2024_v1/about) |
> | **时长 / 章节范围** | OST2 官网课程模块（Module 7：Attaching to Running Userspace Processes） |
> | **前置知识** | GDB 基础加载与启动控制（`run`/`continue`）、断点管理、寄存器/内存检视与调用栈回溯（`bt`）、Linux 进程与 PID 基础概念 |
> | **资料溯源与严谨度标注** | 基于本集原视频元数据与对应核心逆向技术原理编写，原样本逐帧细节与偏移请对照原视频；本文所有实操代码、命令输出、内存映射与 `ptrace` 权限报错均在本地 Ubuntu 24.04（GCC 13.3 + GDB 15.0，默认 `ptrace_scope=1`）环境下使用等价自编译教学程序实测验证 |

## 本节学习目标

1. 理解**附加调试（Attach）**与传统 `gdb ./app` 启动调试（Launch）的本质区别，明确何时必须采用附加模式分析目标进程。
2. 掌握 Linux 操作系统下 `ptrace(2)` 系统调用与 **Yama LSM（`kernel.yama.ptrace_scope`）** 的安全权限模型，能够看懂 `ptrace: Operation not permitted` 报错并采用合规、最小权限的方式在实验环境中解决。
3. 熟练运用 `ps` / `pgrep` / `pidof` 精确定位目标进程 PID，并完成 `gdb -p <PID>`、`attach`、回溯定位用户态代码、`detach` 与 `quit` 的完整调试闭环，确保分离后原进程平稳恢复运行。
4. 掌握附加**无调试符号（Stripped）PIE 二进制**进程时，结合 `bt`、`info proc mappings` 与 `/proc/<PID>/status` 定位基址、用户代码偏移及识别反调试状态（`TracerPid`）的核心方法。

## 核心英文术语对照表

| 英文术语 | 中文含义 | 本课核心理解 |
| :--- | :--- | :--- |
| **Attach** | 附加调试 | 让 GDB 接管一个已在操作系统中运行的用户态进程，而不必重新启动它 |
| **Detach** | 分离调试 | 解除 GDB 对目标进程的控制并恢复其正常执行，不会杀死原进程 |
| **PID (Process ID)** | 进程标识符 | Linux 内核分配给每个运行中进程的唯一正整数编号，是 `attach` 的必备定位参数 |
| **ptrace (Process Trace)** | 进程追踪系统调用 | Linux 调试器实现暂停、读写寄存器/内存和单步控制的核心底层内核接口 |
| **Yama LSM** | Yama Linux 安全模块 | 负责限制非特权进程随意 `ptrace` 兄弟进程的内核安全模块，防止凭证与内存窃取 |
| **`ptrace_scope`** | 进程追踪权限级别 | 位于 `/proc/sys/kernel/yama/ptrace_scope` 的内核策略开关，取值 `0`–`3` |
| **`PR_SET_PTRACER`** | 声明允许追踪者 | 程序可通过 `prctl(2)` 主动放行特定进程或同用户调试器附加自己，免改全局策略 |
| **`CAP_SYS_PTRACE`** | 进程追踪内核能力 | Linux Capabilities 中允许跨越普通用户边界调用 `ptrace` 的细粒度特权（容器调试常缺） |
| **`SIGSTOP` / `SIGCONT`** | 暂停 / 恢复信号 | 附加瞬间内核令目标进程进入追踪暂停态（`t`），分离后恢复运行 |
| **`TracerPid`** | 追踪器进程号 | `/proc/<PID>/status` 中的字段，未调试时为 `0`，被 GDB 附加时等于 GDB 的 PID |
| **Daemon Process** | 守护进程 / 后台服务 | 长期在后台持续运行的无终端交互进程，是 `attach` 调试最典型的分析对象 |
| **Inferior** | 被调试进程实体 | GDB 内部对单个受控目标进程（及其地址空间、线程组）的正式称谓 |

## 一、为什么不能总是用 `run` 启动程序？（Attach 的真实场景）

在前六个模块中，我们习惯先运行 `gdb ./target`，再输入 `run` 让 GDB 亲自 `fork` + `execve` 启动目标程序。这种**启动式调试（Launch Debugging）**适合短小的命令行程序，但在真实软件排障与逆向分析中，大量场景根本无法（或不方便）由 GDB 从头拉起：

1. **长驻后台服务与守护进程（Daemons）**：例如网络监听服务、数据库连接池、IPC 代理等，它们由 `systemd` 或父进程启动，继承了复杂的环境变量、已打开的套接字（Socket）和数小时积累的内存状态，重启就会丢失现场。
2. **排查死锁、卡死与高 CPU 占用**：某程序已经运行了半小时突然卡住不动，此时直接 `gdb -p <PID>` 附加进去敲一条 `bt`（调用栈回溯），一秒钟就能看清它究竟卡在哪个 `mutex`、`sleep` 还是死循环里。
3. **分离标准输入输出（TTY 冲突）**：某些交互式终端界面（ncurses/TUI）或管道通信程序如果直接跑在 GDB 里，目标程序的输入输出会与 GDB 提示符互相搅乱。让程序在**终端 A** 正常交互运行，在**终端 B** 启动 GDB 附加它，就能彻底解耦。
4. **多进程协作与派生子进程**：当外层启动器（Launcher）先完成环境初始化再派生真正干活的工作进程时，直接附加目标工作进程比一路跟踪父进程高效得多。

下面用一张流程图概括 GDB 附加并安全分离一个运行中进程的完整底层交互生命周期：

```mermaid
flowchart TD
    A["终端 A：目标用户态进程正常运行（State=S 或 R）"] --> B["终端 B：通过 pgrep 或 ps 查出目标 PID"]
    B --> C["执行 gdb -p PID 或在 GDB 内输入 attach PID"]
    C --> D{"Linux 内核检查 UID、Yama ptrace_scope 与 Capabilities"}
    D -->|"权限拒绝"| E["返回 EPERM：ptrace Operation not permitted"]
    D -->|"校验通过"| F["内核执行 PTRACE_ATTACH 并挂起目标进程所有线程"]
    F --> G["目标进入 tracing stop（State=t），TracerPid 更新为 GDB PID"]
    G --> H["GDB 读取 /proc/PID/exe 与符号表，分析师执行 bt、断点与内存检视"]
    H --> I{"结束调试时选择 detach 还是 quit"}
    I -->|"先 detach 再 quit"| J["内核执行 PTRACE_DETACH 恢复目标继续运行"]
    I -->|"直接 quit 并确认"| K["GDB 默认先 detach 再退出，若此前是 run 启动才会 kill"]
```

> [!TIP]
> **逆向视角衔接**：在真实逆向工程里，`attach` 还有一个非常实用的用法——**绕过前期冗长的初始化逻辑**。当一个大型客户端或服务需要几十秒加载配置文件、解码资源或建立网络握手后才进入核心协议处理循环时，你可以让它先按原速跑起来，等真正停在“等待用户输入/等待请求”阶段再 `attach`，直接从最关键的状态切入分析。

## 二、核心底层原理：Linux `ptrace` 与 Yama `ptrace_scope` 安全权限模型

初学者在 Ubuntu、Debian 或较新的 Linux 发行版上第一次执行 `gdb -p <PID>` 时，十有八九会立刻撞上如下报错：

```text
Could not attach to process.  If your uid matches the uid of the target
process, check the setting of /proc/sys/kernel/yama/ptrace_scope, or try
again as the root user.  For more details, see /etc/sysctl.d/10-ptrace.conf
ptrace: Operation not permitted.
```

明明这个进程就是我自己当前用户启动的，为什么系统却提示 `Operation not permitted`？答案就在 Linux 内核的 **Yama LSM（Linux Security Module）** 防御机制中。

### 2.1 为什么要限制同用户进程互相 `ptrace`？

在早期的经典 Unix/Linux 设计中，只要进程 A 和进程 B 属于同一个普通用户（UID 相同），A 就可以通过 `ptrace(2)` 系统调用随意附加到 B 上，读取甚至篡改 B 的全部内存与寄存器。

从现代操作系统安全防御视角看，这种宽松模型存在严重风险：假如你电脑上的某个普通应用（例如浏览器渲染插件或第三方下载工具）出现代码执行漏洞，攻击者即便没有 `root` 权限，也能通过 `ptrace` 附加到同用户的 `ssh-agent`、密码管理器或加密聊天客户端进程中，直接从内存里窃取明文私钥与会话令牌。

为了封堵这一横向渗透路径，Linux 内核引入了 **Yama LSM**，并通过 `/proc/sys/kernel/yama/ptrace_scope` 精细控制谁可以附加谁：

| `ptrace_scope` 取值 | 模式名称 | 权限规则说明 | 安全与调试影响 |
| :---: | :--- | :--- | :--- |
| **`0`** | Classic ptrace permissions | 只要 UID 相同即可互相关联附加 | 调试最便利，但任意同用户进程可读写兄弟进程内存，**生产环境禁止长期开启** |
| **`1`** | Restricted ptrace（**Ubuntu/Debian 默认值**） | 仅允许**父进程**追踪自己 `fork` 出来的**子进程**，或由目标进程主动调用 `prctl(PR_SET_PTRACER, ...)` 授权，或拥有 `CAP_SYS_PTRACE` / `root` 权限 | 解释了为什么 `gdb ./app` 然后 `run` 能工作（GDB 是父进程），而 `gdb -p <PID>` 附加兄弟终端的进程会被拒绝 |
| **`2`** | Admin-only attach | 仅具备 `CAP_SYS_PTRACE` 特权（如 `root`）的进程才允许执行 `ptrace` 附加 | 更高强度的服务器加固模式，普通用户无法使用 `attach` |
| **`3`** | No attach | 彻底禁止任何进程（包括 `root`）附加，且该值设置后**只能重启系统才能改回** | 极高安全隔离主机使用，会完全封死实时调试能力 |

你可以随时通过以下命令查看当前主机的策略级别（只读查询，无需特权）：

```bash
# 查看当前内核的 Yama ptrace_scope 安全级别
cat /proc/sys/kernel/yama/ptrace_scope
```

### 2.2 实验环境中获取附加权限的 4 种合规做法

在开展本地教学、程序排障或授权逆向实验时，应遵循**最小权限原则（Principle of Least Privilege）**，按优先级选择以下方案：

1. **按需单次提权（最推荐用于调试任意本地进程）**：
   保持系统全局 `ptrace_scope=1` 不变，仅在需要附加该进程时使用 `sudo gdb -p <PID>`。调试完毕退出 GDB 后，系统安全边界毫发无损。
2. **目标测试程序主动声明允许调试（无需 `sudo`、无需改内核参数）**：
   如果目标是你自己编译的 C/C++ 实验程序，只需在源码里加入 `prctl(PR_SET_PTRACER, PR_SET_PTRACER_ANY, 0, 0, 0)`（头文件 `<sys/prctl.h>`），即可告知 Yama 内核“允许当前用户下的其他调试进程附加我自己”。本节后面的本地实操将采用这一零侵入方案。
3. **在隔离实验虚拟机内临时调整 `ptrace_scope`（测完立即恢复）**：
   仅限专用离线实验机/靶机使用：
   ```bash
   # 仅在当前运行时临时放开（重启自动恢复为默认值 1）
   sudo sysctl -w kernel.yama.ptrace_scope=0

   # 实验结束后立刻恢复安全默认策略
   sudo sysctl -w kernel.yama.ptrace_scope=1
   ```
4. **Docker / 容器环境中的特殊权限（`CAP_SYS_PTRACE`）**：
   即使你在 Docker 容器里已经是 `root` 用户，默认容器安全配置依然会剥离 `CAP_SYS_PTRACE` 能力并用 `seccomp` 拦截 `ptrace` 系统调用。在本地实验容器中调试进程时，需要在 `docker run` 时显式声明最小必要调试能力：
   ```bash
   # 启动用于 GDB 实验的临时容器时授予 SYS_PTRACE 能力
   docker run --rm -it --cap-add=SYS_PTRACE --security-opt seccomp=unconfined ubuntu:24.04 bash
   ```

> [!WARNING]
> **常见坑点与避坑指南**：切勿为了图省事在自己的主力开发机或生产服务器上长期修改 `/etc/sysctl.d/10-ptrace.conf` 将 `kernel.yama.ptrace_scope` 永久设为 `0`！这会让本机任何第三方桌面应用都具备读取同用户高敏进程内存的能力。同时，如果你通过 `sudo gdb -p <PID>` 启动调试，GDB 读取的是 `/root/.gdbinit` 而不是 `~/.gdbinit`，若发现个人配置未生效，可用 `sudo gdb -x ~/.gdbinit -p <PID>` 显式指定（前提是确认该配置安全可信）。

## 三、本地完整实操：构建长驻服务靶场并演练 Attach 全流程

为了让你可以直接在本机零障碍复现 OST2 Dbg1012 Module 7 的完整核心操作，我们编写一个无害的长驻心跳工作进程 `heartbeat_worker.c`。它既能复现默认的 `ptrace_scope=1` 拦截现象，又支持通过 `--allow-ptrace` 选项优雅演示同用户 `attach`、断点接管、动态调参和无损 `detach`。

### 3.1 编写与编译测试程序

创建 `heartbeat_worker.c`：

```c
/* heartbeat_worker.c：用于演示 GDB attach/detach 与 Yama ptrace_scope 权限机制的本地教学程序 */
#include <stdio.h>
#include <stdlib.h>
#include <string.h>
#include <unistd.h>
#include <sys/prctl.h>

/* 全局状态变量：供调试器附加后观察与动态调整 */
volatile int g_tick = 0;
volatile int g_interval = 2;
volatile int g_debug_tag = 0x1012;

/* 每次心跳调用的工作函数：便于附加后下断点或单步观察 */
void process_heartbeat(int tick_num) {
    /* 根据心跳次数和当前间隔计算一个校验数 */
    int local_check = tick_num * 10 + g_interval;
    printf("[PID %d] heartbeat #%d (interval=%ds, tag=0x%x, check=%d)\n",
           getpid(), tick_num, g_interval, g_debug_tag, local_check);
    /* 立刻刷新标准输出缓冲，确保重定向或后台运行时实时可见 */
    fflush(stdout);
}

int main(int argc, char *argv[]) {
    /* 若显式传入 --allow-ptrace，则通过 prctl 允许同用户非父进程调试器附加 */
    if (argc > 1 && strcmp(argv[1], "--allow-ptrace") == 0) {
        if (prctl(PR_SET_PTRACER, PR_SET_PTRACER_ANY, 0, 0, 0) == 0) {
            printf("[PID %d] PR_SET_PTRACER 已启用：允许当前用户下的 GDB 附加。\n", getpid());
        } else {
            perror("prctl");
        }
    } else {
        printf("[PID %d] 默认模式运行（受系统 kernel.yama.ptrace_scope 策略约束）。\n", getpid());
    }
    fflush(stdout);

    /* 持续运行的模拟服务主循环（最多输出 60 次后自动退出，避免遗留孤儿进程） */
    while (g_tick < 60) {
        g_tick++;
        process_heartbeat(g_tick);
        sleep(g_interval);
    }

    printf("[PID %d] 服务正常结束。\n", getpid());
    return 0;
}
```

使用 `-g -O0` 编译一份**带调试符号**版本，同时额外编译并 `strip` 一份**无符号**版本用于后文进阶演练：

```bash
# 编译带 DWARF 调试信息的标准测试版本
gcc -g -O0 heartbeat_worker.c -o heartbeat_worker

# 额外编译并剥离符号表的版本，模拟真实闭源二进制逆向场景
gcc -O0 heartbeat_worker.c -o heartbeat_stripped
strip heartbeat_stripped
```

### 3.2 第一步：精准查出目标进程的 PID

在**终端 A** 启动默认模式进程（先感受一次 `ptrace_scope=1` 的真实拦截）：

```bash
# 在终端 A 启动程序
./heartbeat_worker
```

在**终端 B** 中，使用常用进程查询工具定位目标 PID：

```bash
# 方法 1：pgrep -af 同时显示 PID 与完整命令行（最推荐，不易匹配错进程）
pgrep -af heartbeat_worker

# 方法 2：pidof 直接只输出纯数字 PID（适合嵌套进脚本，如 gdb -p $(pidof heartbeat_worker)）
pidof heartbeat_worker

# 方法 3：传统 ps aux 搭配 grep（注意用 [h] 技巧排除 grep 自身进程）
ps aux | grep '[h]eartbeat_worker'
```

实测输出示例（你的 PID 每次运行都会不同）：

```text
54127 ./heartbeat_worker
```

此时在**终端 B** 尝试不加 `sudo` 直接附加 `54127`：

```bash
gdb -p 54127
```

在默认 `ptrace_scope=1` 的系统上，你会看到原汁原味的权限拒绝信息：

```text
Could not attach to process.  If your uid matches the uid of the target
process, check the setting of /proc/sys/kernel/yama/ptrace_scope, or try
again as the root user.  For more details, see /etc/sysctl.d/10-ptrace.conf
ptrace: Operation not permitted.
```

### 3.3 第二步：正式附加、定位当前执行现场与动态介入

在**终端 A** 按 `Ctrl+C` 结束刚才的进程，随后带上 `--allow-ptrace` 重新启动（或者你也可以保持默认启动并在终端 B 改用 `sudo gdb -p <PID>`）：

```bash
# 在终端 A 启动允许同用户调试器附加的测试服务
./heartbeat_worker --allow-ptrace
```

假设终端 A 打印出它的 PID 为 `54136` 并开始每 2 秒输出一次心跳：

```text
[PID 54136] PR_SET_PTRACER 已启用：允许当前用户下的 GDB 附加。
[PID 54136] heartbeat #1 (interval=2s, tag=0x1012, check=12)
```

在**终端 B**，有两种完全等价的附加方式：
- **启动时直接附加**：`gdb -q -p 54136`
- **先进入 GDB 再附加**：先运行 `gdb -q`，再在提示符下输入 `attach 54136`

附加成功后，你会立刻发现两件极具代表性的现象：
1. **终端 A 的输出瞬间停住了**——因为内核在附加成功的一刻自动暂停了整个目标进程；
2. **终端 B 的 GDB 几乎肯定停在 `libc` 的系统调用函数里**（本例为 `__GI___clock_nanosleep`），而不是停在我们自己写的 `main` 函数里！

实测附加后的完整交互过程如下：

```gdb
# 启动 GDB 并附加到 PID 54136
$ gdb -q -p 54136
Attaching to process 54136
Reading symbols from /tmp/gdb_ost2_verify/heartbeat_worker...
[Thread debugging using libthread_db enabled]
Using host libthread_db library "/lib/x86_64-linux-gnu/libthread_db.so.1".
0x0000776c9c0eca7a in __GI___clock_nanosleep (clock_id=clock_id@entry=0, flags=flags@entry=0, req=req@entry=0x7fff3943ecc0, rem=rem@entry=0x7fff3943ecc0) at ../sysdeps/unix/sysv/linux/clock_nanosleep.c:78
warning: 78	../sysdeps/unix/sysv/linux/clock_nanosleep.c: No such file or directory

# 第 1 个动作永远是敲 bt（backtrace），弄清“程序此刻是从哪行用户代码调用下来的”
(gdb) bt 5
#0  0x0000776c9c0eca7a in __GI___clock_nanosleep (...) at ../sysdeps/unix/sysv/linux/clock_nanosleep.c:78
#1  0x0000776c9c0f9a27 in __GI___nanosleep (...) at ../sysdeps/unix/sysv/linux/nanosleep.c:25
#2  0x0000776c9c10ec63 in __sleep (seconds=0) at ../sysdeps/posix/sleep.c:55
#3  0x00005daf9fba036c in main (argc=2, argv=0x7fff3943ee38) at heartbeat_worker.c:40

# 检查进程当前的线程列表与全局状态变量
(gdb) info threads
  Id   Target Id                                           Frame
* 1    Thread 0x776c9c397740 (LWP 54136) "heartbeat_worke" 0x0000776c9c0eca7a in __GI___clock_nanosleep (...)
(gdb) p g_tick
$1 = 1
(gdb) p g_interval
$2 = 2
(gdb) p/x g_debug_tag
$3 = 0x1012

# 在我们关心的业务逻辑函数 process_heartbeat 下断点，然后放行继续运行
(gdb) b process_heartbeat
Breakpoint 1 at 0x5daf9fba021b: file heartbeat_worker.c, line 16.
(gdb) c
Continuing.

# 当 sleep 返回进入下一轮循环时，精准命中我们关心的业务断点！
Breakpoint 1, process_heartbeat (tick_num=2) at heartbeat_worker.c:16
16	    int local_check = tick_num * 10 + g_interval;

# 查看参数，并在线热修改全局变量（把心跳间隔改为 1 秒，把标签改为 0x2026）
(gdb) p tick_num
$4 = 2
(gdb) set var g_interval = 1
(gdb) set var g_debug_tag = 0x2026

# 准备离开前清理断点，再用 detach 优雅分离，让服务带着新状态继续运行
(gdb) delete breakpoints
(gdb) detach
Detaching from program: /tmp/gdb_ost2_verify/heartbeat_worker, process 54136
[Inferior 1 (process 54136) detached]
(gdb) quit
```

此时立刻把目光切回**终端 A**，你会看到被调试的进程毫发无损地苏醒过来，而且第 2 次及后续心跳全部按 1 秒间隔与新标签 `0x2026` 输出：

```text
[PID 54136] PR_SET_PTRACER 已启用：允许当前用户下的 GDB 附加。
[PID 54136] heartbeat #1 (interval=2s, tag=0x1012, check=12)
[PID 54136] heartbeat #2 (interval=1s, tag=0x2026, check=21)
[PID 54136] heartbeat #3 (interval=1s, tag=0x2026, check=31)
[PID 54136] heartbeat #4 (interval=1s, tag=0x2026, check=41)
```

> [!TIP]
> **逆向视角衔接**：附加正在运行的程序后，95% 的时候停在 `libc` 的阻塞系统调用里（如 `clock_nanosleep`、`read`、`recv`、`poll`、`epoll_wait` 或 `futex`），这时千万不要慌着一路 `ni`/`si` 单步走（你会陷在 `libc` 汇编里迷路）。标准应对套路是：**先敲 `bt` 找用户态调用帧 → 对目标业务函数下断点（或对返回地址执行 `finish` 逐层跳出库函数）→ `c` 让它自然触发用户逻辑**。

## 四、进阶实战：无符号 PIE 进程附加、内存映射定位与 `TracerPid` 揭秘

真实世界中的闭源程序与逆向样本几乎都是**剥离了调试符号（Stripped）且开启 PIE（地址无关可执行文件）**的。如果用同样的方法附加刚才编译的 `heartbeat_stripped`，GDB 还能认出多少信息？

我们来实测观察附加 `heartbeat_stripped`（假设 PID 为 `54281`）前后的关键差异：

### 4.1 观察进程状态与 `TracerPid` 变化

在附加之前，查看 `/proc/54281/status` 中的关键字段：

```bash
grep -E '^(Name|Pid|PPid|State|TracerPid):' /proc/54281/status
```

实测输出：

```text
Name:	heartbeat_strip
State:	S (sleeping)
Pid:	54281
PPid:	54274
TracerPid:	0
```

当 GDB（假设 GDB 自身 PID 为 `54288`）执行 `attach 54281` 后，在 GDB 内借用 `shell` 命令再次查看同一文件：

```gdb
(gdb) shell grep -E '^(Name|Pid|PPid|State|TracerPid):' /proc/54281/status
Name:	heartbeat_strip
State:	t (tracing stop)
Pid:	54281
PPid:	54274
TracerPid:	54288
```

注意这两处变化：`State` 从 `S (sleeping)` 变成了 `t (tracing stop)`，`TracerPid` 从 `0` 变成了 GDB 的真实 PID `54288`。

> [!TIP]
> **逆向视角衔接（Linux 反调试机理）**：在恶意软件分析与软件防篡改保护（Anti-Debugging）中，最经典的两类 Linux 调试器检测手段全部源于本课核心知识：
> 1. 读取 `/proc/self/status`，检查 `TracerPid:` 是否非 `0`；
> 2. 程序主动调用一次 `ptrace(PTRACE_TRACEME, 0, 0, 0)`，因为 Linux 内核规定**同一时刻一个进程最多只能被一个追踪器附加**，如果程序已被 GDB 调试，该调用会返回 `-1`（`EPERM`）。理解了 `attach` 的底层内核状态，你在阶段 4 遇到反调试分支时就能一眼看穿它的意图。

### 4.2 在无符号 PIE 进程中换算静态反汇编偏移

当 `heartbeat_stripped` 被附加后，执行 `info proc mappings` 与 `bt 5`，实测输出如下：

```gdb
(gdb) info proc mappings
process 54281
Mapped address spaces:

          Start Addr           End Addr       Size     Offset  Perms  objfile
      0x5caa7d2cf000     0x5caa7d2d0000     0x1000        0x0  r--p   /tmp/gdb_ost2_verify/heartbeat_stripped
      0x5caa7d2d0000     0x5caa7d2d1000     0x1000     0x1000  r-xp   /tmp/gdb_ost2_verify/heartbeat_stripped
      0x5caa7d2d1000     0x5caa7d2d2000     0x1000     0x2000  r--p   /tmp/gdb_ost2_verify/heartbeat_stripped
      0x5caa7d2d2000     0x5caa7d2d3000     0x1000     0x2000  r--p   /tmp/gdb_ost2_verify/heartbeat_stripped
      0x5caa7d2d3000     0x5caa7d2d4000     0x1000     0x3000  rw-p   /tmp/gdb_ost2_verify/heartbeat_stripped
      0x5caa87801000     0x5caa87822000    0x21000        0x0  rw-p   [heap]
      0x7cec47e00000     0x7cec47e28000    0x28000        0x0  r--p   /usr/lib/x86_64-linux-gnu/libc.so.6
      ...
      0x7ffe1d8f9000     0x7ffe1d91b000    0x22000        0x0  rw-p   [stack]

(gdb) bt 5
#0  0x00007cec47eeca7a in __GI___clock_nanosleep (...) at ../sysdeps/unix/sysv/linux/clock_nanosleep.c:78
#1  0x00007cec47ef9a27 in __GI___nanosleep (...) at ../sysdeps/unix/sysv/linux/nanosleep.c:25
#2  0x00007cec47f0ec63 in __sleep (seconds=0) at ../sysdeps/posix/sleep.c:55
#3  0x00005caa7d2d036c in ?? ()
#4  0x00007cec47e2a1ca in __libc_start_call_main (main=main@entry=0x5caa7d2d0285, argc=argc@entry=2, ...)
```

把上面的两份信息拼起来看，你立刻就能实现**动静态地址对齐（Ghidra + GDB 联合逆向）**：

```text
PIE 运行时加载基址 (Offset=0x0 的首行 Start Addr) : 0x5caa7d2cf000
帧 #4 泄露的 main 实际运行时地址                   : 0x5caa7d2d0285
main 的相对偏移 (RVA = 运行时地址 - PIE 基址)      : 0x5caa7d2d0285 - 0x5caa7d2cf000 = 0x1285
帧 #3 返回点（sleep 返回后下一条指令）的相对偏移    : 0x5caa7d2d036c - 0x5caa7d2cf000 = 0x136c
```

哪怕目标程序完全剥离了符号表（`#3 ... in ?? ()`），你依然可以用下面这条通用公式完成动静态对齐：

```text
动态断点地址 = PIE 运行基址（info proc mappings 首行） + 相对虚拟偏移 RVA（Ghidra 地址 - Image Base 0x100000）
```

例如，假设在 Ghidra 中查到目标函数（本例中对应剥离前的 `process_heartbeat`）位于 `0x101209`，即相对虚拟偏移 RVA = `0x1209`，就能精确算出它在内存中的真实地址，直接执行 `b *(0x5caa7d2cf000 + 0x1209)` 命中目标！

### 4.3 常见附加排错与安全收尾习惯清单

| 场景 / 问题 | 原因分析 | 正确处理方式 |
| :--- | :--- | :--- |
| 附加后想给带符号的独立副本加载符号 | 线上运行的是 stripped 版本，但本地有同版本的 `.debug` 或未 strip 副本 | 在 GDB 内执行 `symbol-file ./heartbeat_worker` 加载符号而不重启目标进程 |
| 附加进程退出 GDB 时担心杀掉服务 | 混淆了 `run` 启动与 `attach` 附加的退出行为 | **先显式执行 `detach`，再执行 `quit`**；注意如果设置了软件断点未删除，`detach` 会自动还原 `0xCC` 指令字节，但显式清理或确认脱离日志更稳妥 |
| 同一进程想同时开两个 GDB 附加 | Linux `ptrace` 规定单进程仅允许一个追踪器 | 先在第一个 GDB 中 `detach`，或在 `cat /proc/<PID>/status` 核实 `TracerPid` 归零后再附加 |
| 附加瞬间程序立刻收到意外信号或超时断开 | 某些网络心跳服务对停顿敏感，附加停住过久会导致对端超时关闭连接 | 提前规划好要运行的断点脚本（`gdb -p <PID> -x script.gdb`），或搭配 `handle SIGPIPE nostop noprint pass` 忽略无关信号 |

## 课后动手小练习

### 练习 1：分析 `ptrace_scope` 权限差异
在同一台默认配置（`kernel.yama.ptrace_scope=1`）的 Ubuntu 机器上，普通用户执行 `gdb ./heartbeat_worker` 再输入 `run` 可以正常调试，但在另一个终端先运行 `./heartbeat_worker` 再用普通用户执行 `gdb -p <PID>` 却提示 `ptrace: Operation not permitted`。请从进程父子关系与 Yama LSM 规则角度解释为什么两者结果完全不同，并说出至少两种不降低系统全局安全级别的合规解决方式。

<details><summary>点击查看参考答案与解析</summary>

1. **核心原因**：当 `kernel.yama.ptrace_scope=1`（Restricted ptrace）时，内核仅允许**父进程（或祖先进程）**对其派生的后代进程发起 `ptrace`。
   - 执行 `gdb ./heartbeat_worker` 后输入 `run` 时，目标进程是由 GDB 亲自通过 `fork()` + `execve()` 创建的子进程，GDB 是它的直接父进程（`PPid == GDB的PID`），因此内核放行。
   - 在另一个终端先启动 `./heartbeat_worker` 时，目标进程的父进程是那个终端的 `bash`；你在第二个终端启动的 `gdb` 与目标进程只是同属一个用户的**兄弟/非血缘进程**，因此被 Yama 策略拒绝并抛出 `EPERM`。
2. **不降低全局安全级别的两种合规解决方式**：
   - **方式 A**：保持 `ptrace_scope=1` 不变，按需使用 `sudo gdb -p <PID>` 通过 `CAP_SYS_PTRACE` 特权单次附加。
   - **方式 B**：若是自己编译的测试程序，在代码中显式调用 `prctl(PR_SET_PTRACER, PR_SET_PTRACER_ANY, 0, 0, 0)`（或传入特定调试器 PID），仅对这一个进程声明允许同用户调试器附加。

</details>

### 练习 2：实战演练无损附加与状态热修改
按本文第三节编译并运行 `./heartbeat_worker --allow-ptrace`，要求在不终止、不重启原进程的前提下，使用 GDB 完成以下操作并验证原终端输出生效：
1. 附加到运行中的进程，查看它停在哪个函数，并用 `bt` 找到 `main` 所在栈帧；
2. 不使用 `set var g_interval = ...`，改为先在 `process_heartbeat` 下断点，等断下后直接修改局部变量 `local_check`（或修改 `g_tick` 使其跳过 10 次计数直接变成 `55`）；
3. 清理断点并优雅分离（`detach`），观察目标进程继续执行直至正常打印 `服务正常结束`。

<details><summary>点击查看参考答案与解析</summary>

```bash
# 终端 A 启动
./heartbeat_worker --allow-ptrace
```

```gdb
# 终端 B 获取 PID 并附加（示例用命令替换自动取 PID）
$ gdb -q -p $(pidof heartbeat_worker)

# 1. 回溯调用栈，确认当前阻塞在 sleep/clock_nanosleep，找到 main 帧
(gdb) bt 5

# 2. 在 process_heartbeat 下断点并继续运行
(gdb) b process_heartbeat
(gdb) c

# 3. 命中断点后，把 g_tick 改到 55（因为主循环条件是 while (g_tick < 60)，这样几秒后便会自然退出）
(gdb) set var g_tick = 55
(gdb) p g_tick
$1 = 55

# 4. 清除断点、优雅分离并退出 GDB
(gdb) delete breakpoints
(gdb) detach
(gdb) quit
```

验证结果：切回终端 A，可以看到心跳号立刻从 `#56` 跳到 `#60`，最后正常打印 `[PID xxx] 服务正常结束。`，证明 `detach` 完好保留了进程生命周期，且我们的动态内存修改实时生效。

</details>

### 练习 3：无符号 PIE 进程的动态地址换算
假设你附加到了一个开启 PIE 且被 `strip` 的运行中进程，执行 `info proc mappings` 看到该可执行文件首段（`Offset = 0x0`）映射起始地址为 `0x55a12c800000`。你在 Ghidra 中分析同一文件（Ghidra 默认加载基址 `Image Base = 0x100000`）时，发现关键校验函数 `FUN_00101340` 位于 `0x00101340`。请问你在 GDB 中应该输入哪条命令才能精准断在该函数入口？

<details><summary>点击查看参考答案与解析</summary>

1. 先计算该函数相对可执行文件基址的偏移（RVA）：
   `RVA = 0x00101340 - 0x00100000 = 0x1340`
2. 再加上当前进程在内存中实际的 PIE 基址 `0x55a12c800000`：
   `运行时地址 = 0x55a12c800000 + 0x1340 = 0x55a12c801340`
3. 在 GDB 中使用 `*` 号指定原始内存地址下断点（无符号地址必须加 `*`）：

```gdb
(gdb) b *(0x55a12c800000 + 0x1340)
# 或者直接写入计算结果：
(gdb) b *0x55a12c801340
```

> 延伸提示：在下一课引入 `pwndbg` 插件后，你可以直接输入 `piebase` 一键查看 `0x55a12c800000`，并用 `b *$rebase(0x1340)` 自动完成换算，大幅减少手工计算错误。

</details>

<!-- NEXT_STEP_NAV_START -->
---

> ⬅️ 上一课：[汇编级单步调试（si / ni / finish）、反汇编视图与栈回溯（OST2 D…](./06-stepping-through-assembly.md) ｜ 📖 [本课目录](./README.md) ｜ ➡️ 下一课：[GDB 实用技巧、.gdbinit 配置与 pwndbg 逆向插件上手](./08-gdb-misc-tips-and-pwndbg.md)
