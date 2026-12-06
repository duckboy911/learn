# 靶场模块 9：Processes and Jobs（进程管理、信号与作业控制）

> 📍 **当前位置**：[首页](../../README.md) › [🧭 通关向导](../../LEARNING-PATH.md) › [阶段 0](../README.md) › [0.3 Linux 命令行实操（Linux Luminarium）](./README.md) › 第 12 / 20 课

> | 项目 | 内容 |
> | :--- | :--- |
> | **所属阶段** | [阶段 0：通用打底——Python、计算机通识与 Linux](../README.md) |
> | **所属课程** | [0.3 Linux 命令行实操 — pwn.college Linux Luminarium](./README.md)（第 12 / 20 课） |
> | **原视频 / 课程链接** | [Linux Luminarium Dojo Module 9: Processes and Jobs（在线靶场模块）](https://pwn.college/linux-luminarium/processes/) |
> | **官方参考资料** | [pwn.college Linux Luminarium 总入口](https://pwn.college/linux-luminarium/) ｜ [Linux man-pages: ps(1) / kill(1) / signal(7)](https://man7.org/linux/man-pages/) ｜ [GNU Bash Manual: Job Control](https://www.gnu.org/software/bash/manual/html_node/Job-Control.html) |
> | **前置知识** | 已完成 [模块 6：Practicing Piping](./09-dojo-practicing-piping.md)、[模块 7：Shell Variables](./10-dojo-shell-variables.md) 与 [模块 8：Data Manipulation](./11-dojo-data-manipulation.md)，了解管道 `\|`、Shell 变量 `$VAR` 及 `grep` 过滤的基本用法 |
> | **资料溯源** | 基于 pwn.college Linux Luminarium 官方模块《Processes and Jobs》全部 10 个实操关卡正文、官方 `ps` 输出示例与 POSIX 进程/信号/作业控制标准编写 |

---

## 本节学习目标

学完并亲手通关本模块的全部 10 个靶场关卡后，你将能够：

1. 准确理解 Linux 中**操作系统内核（Kernel）**与**进程（Process）**的区分，看懂由 `init`（PID 1）层层繁衍出的**父子进程树（PID / PPID）**。
2. 熟练使用 `ps -ef`（Standard 语法）与 `ps aux`（BSD 语法）排查系统中的所有运行进程，读懂各列字段含义，并解决终端宽度截断命令行的问题。
3. 理解 Linux **信号（Signal）**的核心概念，能够准确选择 `Ctrl + C`（`SIGINT`）、`kill <PID>`（`SIGTERM`）与 `kill -9 <PID>`（`SIGKILL`）来打断或终结正常/失控进程。
4. 掌握 Shell **作业控制（Job Control）**全流程：使用 `Ctrl + Z` 挂起前台进程、使用 `jobs` 查看作业表、使用 `bg` / `fg` 在前后台之间自由调度，以及使用 `&` 直接在后台启动命令。
5. 理解进程**退出码（Exit Code）**的 0–255 约定与特殊变量 `$?` 的瞬时特性，能够读取退出码判断程序执行成功、出错还是被特定信号杀死。

---

## 核心英文术语对照表

> [!NOTE]
> 在 Linux 世界里，“程序（Program）”和“进程（Process）”不是同一个概念：躺在硬盘上的二进制文件是**静态的程序**，被操作系统加载进内存并跑起来的活实例才叫**进程**。同一份程序文件（例如 `/challenge/run`）完全可以同时跑起多个彼此独立的进程。

| 英文术语 | 中文含义 | 本课核心理解 |
| :--- | :--- | :--- |
| **Kernel** | 操作系统内核 | 现代计算中软件的两大分类之一；负责直接管理硬件、调度 CPU 与内存，并负责创建、隔离和终止所有进程 |
| **Process** | 进程 | 正在运行的程序实例；你的 Shell（`bash`）以及你在 Shell 里敲出的每一个命令，本质上都是一个个进程 |
| **init** | 初始化进程 | 英文 initializer 的缩写；Linux 启动后拉起的第一个进程（PID 永远为 `1`），系统内其他进程都是由它层层派生出来的 |
| **PID (Process ID)** | 进程标识符 | 操作系统分配给每个运行中进程的唯一正整数编号，`kill` 等命令靠它精准定位目标进程 |
| **PPID (Parent Process ID)** | 父进程标识符 | 创建（启动）当前进程的那个“父进程”的 PID，借此可以一路向上追溯整个进程家族树 |
| **TTY (Teletype)** | 终端设备 | 进程所关联的控制终端名称（如伪终端 `pts/0`）；不依附于任何终端的后台守护进程通常显示为 `?` |
| **Signal** | 信号 | Linux 操作系统向进程发送的轻量级异步通知，用于中断（`SIGINT`）、暂停（`SIGTSTP`）、恢复（`SIGCONT`）或终止（`SIGTERM`/`SIGKILL`）进程 |
| **Job** | 作业 | **Shell 层面**对正在运行或已暂停命令的管理单元，由 `[1]`、`[2]` 这样的作业号（Job ID）标识，可用 `jobs`/`fg`/`bg` 控制 |
| **Foreground** | 前台 | 占据当前终端交互控制权的运行状态；前台进程会直接接收你的键盘输入，并在结束或暂停前阻塞提示符 |
| **Background** | 后台 | 在不占用当前终端提示符的情况下并发运行的状态，可通过 `bg` 切换进入，或在命令末尾加 `&` 直接启动 |
| **Suspend / Stop** | 挂起 / 暂停 | 冻结进程的执行而不杀死它（按 `Ctrl + Z` 发送 `SIGTSTP`），进程内存状态被完整保留，随时可恢复 |
| **Named Pipe (FIFO)** | 命名管道 | 一种在文件系统中有路径名（如 `/tmp/flag_fifo`）的进程间通信管道，常用于多进程读写数据流 |
| **Exit Code / Exit Status** | 退出码 / 退出状态 | 进程结束时返回给父进程的 0–255 整数；`0` 代表执行成功，非 `0` 代表失败或异常，在 Shell 中通过 `$?` 读取 |

---

## 一、什么是进程与进程树：从 `init` 到你的 Shell

pwn.college 官方模块开篇用非常凝练的一段话点明了 Linux 软件世界的底层分工：

> 现代计算机运行的软件可以划分为两大类：**操作系统内核（Operating System Kernel）**，以及**进程（Processes）**。当 Linux 系统启动时，内核会拉起一个名为 `init`（initializer，初始化器）的“祖先进程”；`init` 再启动一批子进程，这些子进程又继续派生更多进程……直到最终呈现在你眼前的命令行 Shell（`bash`），而 **Shell 本身也是一个进程**！你每在终端里敲下一条命令（比如 `ls`、`grep`、`ps`），其实就是让 `bash` 这个父进程去派生（fork & exec）一个新的子进程来干活。

如果把官方给出的 `ps -ef` 真实环境快照画成一棵**进程家族树（Process Tree）**，你会立刻看懂 `PID` 和 `PPID` 之间的血缘关系：

```text
PID 0 (Linux Kernel / 调度器)
 └── PID 1   /sbin/docker-init -- /bin/sleep 6h        [PPID = 0，容器内的 init 祖先进程]
      ├── PID 7   /bin/sleep 6h                        [PPID = 1，6 小时超时自动清理定时器]
      └── PID 102 .../code-server --auth=none          [PPID = 1，在线 VS Code 服务主进程]
           └── PID 138 .../code-server/.../entry       [PPID = 102，服务工作进程]
                ├── PID 287 .../vscode/...             [PPID = 138，辅助子进程]
                ├── PID 318 .../node --dns-...         [PPID = 138，扩展宿主进程]
                └── PID 554 .../vscode/...             [PPID = 138，终端托管进程]
                     └── PID 571 /usr/bin/bash ...     [PPID = 554，你在终端里交互的 Shell]
                          └── PID 695 ps -ef           [PPID = 571，你刚刚敲出的 ps 命令本身]
```

看懂了这棵树，再来看本模块（**Processes and Jobs**）的全部 **10 个官方关卡**，它们恰好构成了一条从“观察 -> 终止 -> 调度 -> 善后”的完整能力闭环：

```mermaid
flowchart TD
    M["Processes and Jobs 10 关核心能力全景"] --> G1["1. 进程观察"]
    M --> G2["2. 信号打断与终结"]
    M --> G3["3. Shell 作业控制与前后台调度"]
    M --> G4["4. 进程退出状态检查"]

    G1 --> L1["第 1 关：Listing Processes（ps -ef / ps aux）"]

    G2 --> L2["第 2 关：Killing Processes（kill PID）"]
    G2 --> L3["第 3 关：Interrupting Processes（Ctrl+C）"]
    G2 --> L4["第 4 关：Killing Misbehaving Processes（清理捣乱进程）"]

    G3 --> L5["第 5 关：Suspending Processes（Ctrl+Z 挂起）"]
    G3 --> L6["第 6 关：Resuming Processes（fg 唤醒恢复）"]
    G3 --> L7["第 7 关：Backgrounding Processes（bg 转入后台继续跑）"]
    G3 --> L8["第 8 关：Foregrounding Processes（fg 拉回前台）"]
    G3 --> L9["第 9 关：Starting Backgrounded Processes（命令末尾加 &）"]

    G4 --> L10["第 10 关：Process Exit Codes（读取 $? 退出码）"]
```

接下来，我们严格沿着官方 10 个关卡的顺序，把每一组命令的底层机制、真实终端输出和靶场通关思路彻底讲透。

---

## 二、观察正在运行的进程：`ps -ef` 与 `ps aux` 深度拆解（第 1 关）

- **对应关卡**：第 1 关 `Listing Processes`

想知道系统里现在有哪些程序正在暗中运行，第一把钥匙就是 **`ps`** 命令。至于 `ps` 是哪两个英文单词的缩写，社区里历来有两种常见说法：**Process Snapshot（进程快照）** 或 **Process Status（进程状态）**——无论哪种记法都很贴切，因为它就像给系统拍一张瞬时“全家福照片”。

### 2.1 为什么不带参数的 `ps` 几乎没用？

如果你直接在终端里只敲一个裸的 `ps`：

```bash
# 不带任何参数：默认只列出“当前终端会话”里属于你的进程
ps
```

官方靶场中的典型输出如下：

```text
hacker@dojo:~$ ps
  PID TTY          TIME CMD
  329 pts/0    00:00:00 bash
  349 pts/0    00:00:00 ps
hacker@dojo:~$
```

你只能看到孤零零的两行：
- `329`：正在为你提供命令提示符的 `bash` 进程；
- `349`：刚刚被 `bash` 启动、正在给你拍照的 `ps` 进程自己！

各列含义也非常直观：
- **`PID`**：进程唯一数字 ID；
- **`TTY`**：该进程挂载的终端设备名（这里的 `pts/0` 表示 0 号伪终端 Pseudo-Terminal Slave）；
- **`TIME`**：该进程自启动以来累计消耗的 **CPU 纯计算时间**（注意不是墙上时钟的运行总时长！等待输入或休眠几乎不耗 CPU，所以两个轻负载进程都显示 `00:00:00`）；
- **`CMD`**：执行的命令名。

系统里其他后台服务、定时器、以及靶场偷偷运行在后台的挑战进程都不在 `pts/0` 上，所以裸 `ps` 根本拍不到它们。

### 2.2 两种历史遗留语法：`ps -ef` vs `ps aux`

正如 pwn.college 官方教材吐槽的那样：`ps` 是一个历史非常悠久的古老工具，在 Unix 发展的早期分化出了两大阵营，导致它至今同时支持两套完全不同风格的参数语法：

1. **Standard（UNIX / System V）标准语法**——选项前面**带短横线 `-`**：
   - `-e`：**e**very，列出系统上的**每一个**进程；
   - `-f`：**f**ull format，使用完整格式输出（包含父进程 `PPID` 和完整命令行参数）。
   - 组合起来就是运维和逆向最常用的 **`ps -ef`**。

2. **BSD 语法**——选项前面**不带短横线 `-`**：
   - `a`：显示**所有用户（all users）**在终端上的进程；
   - `x`：同时包含**没有控制终端（TTY 为 `?`）**的后台进程；
   - `u`：**u**ser-oriented，以面向人类阅读的格式展示，额外附带 CPU 占用率、内存占用率和进程状态码。
   - 组合起来就是同样高频的 **`ps aux`**。

我们来对比官方靶场中这两条命令的真实输出（逐列对照，保证你以后一眼就能看懂）：

#### 方式 A：`ps -ef`（看“父子血缘”首选）

```bash
# 列出系统所有进程，并以完整格式展示 UID、PID、PPID 和启动命令
ps -ef
```

官方真实终端输出：

```text
hacker@dojo:~$ ps -ef
UID        PID  PPID  C STIME TTY          TIME CMD
hacker       1     0  0 05:34 ?        00:00:00 /sbin/docker-init -- /bin/sleep 6h
hacker       7     1  0 05:34 ?        00:00:00 /bin/sleep 6h
hacker     102     1  1 05:34 ?        00:00:00 /usr/lib/code-server/lib/node /usr/lib/code-server --auth=none -
hacker     138   102 11 05:34 ?        00:00:07 /usr/lib/code-server/lib/node /usr/lib/code-server/out/node/entr
hacker     287   138  0 05:34 ?        00:00:00 /usr/lib/code-server/lib/node /usr/lib/code-server/lib/vscode/ou
hacker     318   138  6 05:34 ?        00:00:03 /usr/lib/code-server/lib/node --dns-result-order=ipv4first /usr/
hacker     554   138  3 05:35 ?        00:00:00 /usr/lib/code-server/lib/node /usr/lib/code-server/lib/vscode/ou
hacker     571   554  0 05:35 pts/0    00:00:00 /usr/bin/bash --init-file /usr/lib/code-server/lib/vscode/out/vs
hacker     695   571  0 05:35 pts/0    00:00:00 ps -ef
```

- **`UID`**：运行该进程的用户名（这里是 `hacker`）；
- **`PID` / `PPID`**：当前进程 ID 与父进程 ID——你可以顺着 `695 -> 571 -> 554 -> 138 -> 102 -> 1 -> 0` 一路摸回祖先 `docker-init`；
- **`C`**：近期 CPU 利用率估算值；
- **`STIME`**：进程启动时刻（Start Time，例如 `05:34`）；
- **`TTY`**：终端名（`?` 代表无控制终端的守护/后台进程）；
- **`TIME`**：累计占用 CPU 时间；
- **`CMD`**：启动时的完整命令与参数。

#### 方式 B：`ps aux`（看“资源消耗与运行状态”首选）

```bash
# 以 BSD 风格列出所有用户、含无终端进程在内的详细资源与状态信息
ps aux
```

官方真实终端输出：

```text
hacker@dojo:~$ ps aux
USER       PID %CPU %MEM    VSZ   RSS TTY      STAT START   TIME COMMAND
hacker       1  0.0  0.0   1128     4 ?        Ss   05:34   0:00 /sbin/docker-init -- /bin/sleep 6h
hacker       7  0.0  0.0   2736   580 ?        S    05:34   0:00 /bin/sleep 6h
hacker     102  0.4  0.0 723944 64660 ?        Sl   05:34   0:00 /usr/lib/code-server/lib/node /usr/lib/code-serve
hacker     138  3.3  0.0 968792 106272 ?       Sl   05:34   0:07 /usr/lib/code-server/lib/node /usr/lib/code-serve
hacker     287  0.0  0.0 717648 53136 ?        Sl   05:34   0:00 /usr/lib/code-server/lib/node /usr/lib/code-serve
hacker     318  3.3  0.0 977472 98256 ?        Sl   05:34   0:06 /usr/lib/code-server/lib/node --dns-result-order=
hacker     554  0.4  0.0 650560 55360 ?        Rl   05:35   0:00 /usr/lib/code-server/lib/node /usr/lib/code-serve
hacker     571  0.0  0.0   4600  4032 pts/0    Ss   05:35   0:00 /usr/bin/bash --init-file /usr/lib/code-server/li
hacker    1172  0.0  0.0   5892  2924 pts/0    R+   05:38   0:00 ps aux
```

相比 `ps -ef`，`ps aux` 少了 `PPID`，但多出了 5 个非常有价值的系统观测字段：
- **`%CPU` / `%MEM`**：当前占用的系统 CPU 百分比和物理内存百分比；
- **`VSZ`（Virtual Set Size）**：进程申请的**虚拟内存**总大小（单位 KiB）；
- **`RSS`（Resident Set Size）**：当前实际常驻在**物理内存（RAM）**中的大小（单位 KiB）；
- **`STAT`（Process State）**：进程实时状态码！认识下面这几个常见字母，后面学作业控制时会如鱼得水：
  - **`R`**（Running / Runnable）：正在 CPU 上运行，或已就绪等待调度；
  - **`S`**（Interruptible Sleep）：可中断睡眠（比如 `sleep 6h` 或等待键盘输入的 `bash`）；
  - **`T`**（Stopped）：**已挂起/暂停**（当你按下 `Ctrl + Z` 或被调试器断下时就会变成 `T`！）；
  - **`Z`**（Zombie）：僵尸进程（已退出但父进程尚未回收其退出码）；
  - 附加小写/符号修饰符：`s` 表示会话领头进程，`l` 表示多线程，`+` 表示**正处于终端前台进程组**（看最后一行 `ps aux` 的 `R+`）。

> [!WARNING]
> **避坑指南（1）：命令行被终端宽度无情截断怎么办？**
> 仔细看上面官方输出的 `code-server` 几行，你会发现最右边被硬生生切掉了（例如 `/usr/lib/code-serve`）！这是因为当 `ps` 发现输出目标是终端屏幕时，会默认按当前终端窗口宽度自动截断行尾。
> - **解决办法**：加上两个 `w`（unlimited **w**idth，不限宽度），即运行 **`ps -efww`** 或 **`ps auxww`**；或者把 `ps -ef` 通过管道交给 `cat` / `grep`（例如 `ps -ef | cat` 或 `ps -ef | grep challenge`），因为输出到管道时 `ps` 通常不会按屏幕宽度截断，但显式加 `ww` 是最保险的习惯。
>
> **避坑指南（2）：`ps aux | grep xxx` 里的“自己搜到自己”陷阱**
> 当你执行 `ps -ef | grep dont_run` 时，结果往往会出现**两行**：一行是真正的 `/challenge/dont_run`，另一行则是 `grep --color=auto dont_run` 本身！这是因为 `grep` 启动时，它自己的命令行参数里恰好也包含 `dont_run` 字符串。找 PID 时务必看清 `CMD` 列，千万别把 `grep` 的 PID 当成目标（或者用一个小技巧 `grep [d]ont_run`，正则 `[d]ont_run` 只匹配 `dont_run`，不会匹配字面量 `[d]ont_run`）。

### 2.3 第 1 关 `Listing Processes` 通关思路

在第 1 关里，靶场把 `/challenge` 下的挑战可执行文件改成了随机名称（并且限制你用常规方式去 `ls` 偷看目录），但这个挑战程序**此刻正悄悄运行在系统里**！

因此解法思路极其优雅：
1. 执行 `ps -ef`（或者防止命令行被截断，执行 `ps -efww` / `ps auxww`），浏览所有正在运行的进程；
2. 在输出里找到位于 `/challenge/` 路径下、名称奇怪的那个正在运行的可执行文件完整路径（例如 `/challenge/某个随机名字`）；
3. 直接把该完整路径敲到终端里执行，即可完成验证并拿到 `pwn.college{...}`！

> [!TIP]
> **逆向视角衔接：用 `ps` 定位 PID，打开 `/proc/<PID>/` 与 GDB 附加调试**
> 在未来的 Linux 二进制逆向和漏洞调试中，很多目标程序是后台守护进程（Daemon）或父进程派生的子进程，无法直接从命令行重新启动调试。此时标准起手式就是先用 `ps -efww` 查到它的 `PID`，然后：
> 1. 执行 `gdb -p <PID>` 直接**附加（Attach）**到正在运行的进程里动态下断点；
> 2. 查看内核暴露的虚拟文件系统 `/proc/<PID>/`——比如 `cat /proc/<PID>/maps` 可以直接看到该进程此刻所有代码段、堆（Heap）、栈（Stack）和动态链接库（`libc.so`）的真实内存地址布局；`ls -l /proc/<PID>/exe` 能一眼揪出该进程对应的磁盘二进制路径（即使程序改了进程名伪装也能原形毕露）。

---

## 三、向进程发送信号：打断、终止与强杀（第 2–4 关）

学会了怎么“看见”进程，接下来就要学会怎么“管住”甚至“干掉”进程。在 Linux 中，无论是你在键盘上按 `Ctrl + C`，还是在命令行敲 `kill 342`，底层依赖的都是同一套机制——**信号（Signal）**。

你可以把**信号**想象成操作系统内核发给某个进程的“紧急电报”：每封电报都有一个**名称**（以 `SIG` 开头）和一个**编号**。进程收到电报后，会执行对应的默认动作（立刻退出、暂停冻结、或者忽略），也可以提前写好“信号处理函数（Signal Handler）”来自定义收到电报后干什么。

下表总结了本模块及后续逆向学习中最核心的 6 个信号：

| 信号名称 | 编号 | 常见触发方式 | 默认行为 | 能否被进程捕获或忽略？ |
| :--- | :---: | :--- | :--- | :---: |
| **`SIGINT`** | `2` | 终端按 **`Ctrl + C`** | 中断并终止前台进程 | 可以 |
| **`SIGKILL`** | `9` | `kill -9 <PID>` | 由内核**强制立即杀死**进程 | **绝对不能！** |
| **`SIGSEGV`** | `11` | 非法内存访问（空指针/越界） | 立即崩溃终止（Segmentation Fault） | 可捕获（极少这么做） |
| **`SIGTERM`** | `15` | **`kill <PID>`**（不加参数默认） | 礼貌地请求进程清理现场后终止 | 可以 |
| **`SIGCONT`** | `18` | `fg` / `bg` / `kill -CONT <PID>` | 唤醒已挂起暂停的进程继续运行 | 可捕获（但无法阻止唤醒） |
| **`SIGTSTP`** | `20` | 终端按 **`Ctrl + Z`** | 挂起（暂停）前台进程（状态变 `T`） | 可以 |

### 3.1 第 2 关 `Killing Processes`：用 `kill <PID>` 终结指定进程

如果一个进程运行在后台、或者不属于你当前的前台终端，按键盘快捷键是管不到它的。此时必须使用 **`kill`** 命令，配合你用 `ps` 查到的 **PID**，向它发送终止信号。

- **语法**：`kill <PID>`（默认发送编号为 `15` 的 **`SIGTERM`** 信号，意思是“请体面地保存状态并退出”）。
- **第 2 关通关思路**：
  当你直接运行 `/challenge/run` 时，它会抱怨另一个阻碍进程（如 `/challenge/dont_run`）正在运行，因此拒绝把 flag 给你。完整操作步骤如下：

```bash
# 第一步：列出所有进程，筛选出阻碍程序（注意用 [d]ont_run 避开 grep 自己）
ps -efww | grep '[d]ont_run'

# 第二步：假设上一步查到该进程的 PID 是 342（请务必替换为你自己终端里的真实 PID！）
# 发送默认的 SIGTERM (15) 信号终止它
kill 342

# 第三步：再次确认它已经不在进程列表里，然后运行主挑战程序拿 flag
ps -efww | grep '[d]ont_run'
/challenge/run
```

典型终端输出示意：

```text
hacker@dojo:~$ ps -efww | grep '[d]ont_run'
hacker       342       1  0 05:40 ?        00:00:00 /challenge/dont_run
hacker@dojo:~$ kill 342
hacker@dojo:~$ /challenge/run
Great job! Here is your flag:
pwn.college{...}
```

### 3.2 第 3 关 `Interrupting Processes`：用 `Ctrl + C` 打断前台进程

如果你启动了一个运行在**当前终端前台**的程序，它陷入了漫长的等待甚至死循环，把你的命令行提示符完全卡死了——此时你根本没机会在同一终端里敲 `ps` 和 `kill`！

解决办法就是 Linux 用户的肌肉记忆快捷键：**`Ctrl + C`**（终端常回显为 `^C`）。

按下 `Ctrl + C` 时，终端驱动会立刻向当前**前台进程组**发送 **`SIGINT`（Interrupt，编号 2）** 信号。大多数程序收到 `SIGINT` 会立刻退出，把提示符还给你；也有一些程序专门注册了 `SIGINT` 处理函数来响应用户的打断动作。

- **第 3 关通关思路**：
  1. 在终端运行 `/challenge/run`；
  2. 它会阻塞在那里等待你的“打断”；
  3. 直接按下键盘组合键 **`Ctrl + C`**，向它发送 `SIGINT`，程序捕获到中断信号后便会输出 `pwn.college{...}` 并退出。

### 3.3 第 4 关 `Killing Misbehaving Processes`：清理捣乱进程与 `kill -9`

在真实系统运维中，最头疼的不是自己卡住的命令，而是躲在后台不停抢占资源的“捣乱进程（Misbehaving Process）”。

在第 4 关中，系统里存在一个共享通信通道——**命名管道（Named Pipe / FIFO）**，路径为 `/tmp/flag_fifo`。后台有一个捣乱的诱饵进程（如 `/challenge/decoy`）正在疯狂往这个管道里灌垃圾数据，把原本用来传递 flag 的通道彻底堵死了。

通关步骤与原理解析：

```bash
# 1. 查找正在后台捣乱的诱饵进程 PID
ps auxww | grep '[d]ecoy'

# 2. 用 kill 终止该进程（请替换为实际查到的 PID，例如 418）
kill 418

# 3. 如果遇到顽固进程（它写代码忽略或拦截了 SIGTERM），则升级为内核强制必杀技 SIGKILL (-9)：
# kill -9 418

# 4. 确认捣乱进程已彻底消失后，运行 /challenge/run 获取 flag
/challenge/run
```

> [!NOTE]
> **为什么刚杀完诱饵进程，管道里还会冒出几行垃圾数据？**
> pwn.college 在这一关特意埋了一个非常真实的系统现象：**Linux 管道是有内核缓冲区（Pipe Buffer）的**！即使你已经干掉了往管道里写数据的 `/challenge/decoy`，它在死前最后几毫秒塞进内核缓冲区里的残留数据依然待在管道里没有被读走。因此如果你在杀掉诱饵后看到零星几条残余的假输出，不要慌——那不是进程没死，只是管道把存货冲刷（Flush）干净了；稍等片刻或再次读取/运行 `/challenge/run`，就能拿到干干净净的真 flag。

**拓展武器：`pkill` 与 `killall`**
除了“先 `ps` 查 PID 再 `kill <PID>`”的两步法，Linux 还提供了按名字直接发信号的快捷工具（在确保不会误伤其他同名进程时非常顺手）：

```bash
# 按进程名模糊匹配发送 SIGTERM（等价于先找 PID 再 kill）
pkill decoy

# 按精确进程名强制发送 SIGKILL (-9)
killall -9 decoy
```

> [!TIP]
> **逆向视角衔接：信号是调试器与反调试攻防的底层语言**
> 千万别以为信号只是用来“关软件”的——在二进制逆向与动态调试中，信号几乎无处不在：
> 1. **GDB 断点底层就是信号**：你在 GDB 里给某行汇编指令打断点，GDB 会把该处的字节临时改写成 `0xCC`（x86 `int3` 陷阱指令）；CPU 执行到它时，内核向被调试程序发送 **`SIGTRAP`（编号 5）** 信号将其暂停，再由 GDB 接管控制权！
> 2. **打断死循环**：用 GDB 调试一个卡在无限循环里的恶意样本时，直接按 `Ctrl + C` 发送 `SIGINT`，GDB 会截获该信号并立刻把程序停在当前指令位置，让你查看寄存器和调用栈。
> 3. **反调试技巧**：有些加壳或 CTF 逆向题会故意注册 `SIGTRAP` 或 `SIGSEGV` 的自定义信号处理器，甚至主动触发除零/非法内存访问，把真正的解密逻辑藏在信号处理函数（Signal Handler）里，用来迷惑只会顺着 `main` 函数单步跟踪的新手。

---

## 四、Shell 作业控制与前后台调度（第 5–9 关）

想象你在同一扇终端窗口里，既想让一个耗时任务继续跑着，又想腾出手来敲别的命令——甚至像靶场关卡要求的那样，**在同一个 Shell 里同时跑起两个 `/challenge/run` 实例**！这就必须掌握 Bash 的**作业控制（Job Control）**系统。

先厘清一对极易混淆的概念：
- **进程（Process）**是**操作系统内核**视角的实体，用全系统唯一的 **`PID`**（如 `1771`）编号；
- **作业（Job）**是**当前 Shell** 视角的任务单位（一条命令或整条管道算一个作业），用当前 Shell 内部从 `1` 开始递增的**作业号（Job ID，写作 `[1]`、`%1`）**编号。

下面这张状态流转图，浓缩了第 5 关到第 9 关的全部核心命令与状态切换路径：

```mermaid
flowchart LR
    S["在 Shell 中输入命令"] -->|"直接运行：cmd"| FG["前台运行 Foreground Running"]
    S -->|"末尾加 &：cmd &"| BG["后台运行 Background Running"]

    FG -->|"按 Ctrl+Z 发送 SIGTSTP"| ST["已挂起暂停 Stopped 状态 T"]
    FG -->|"按 Ctrl+C 发送 SIGINT"| EX["进程结束退出"]

    ST -->|"输入 fg 发送 SIGCONT"| FG
    ST -->|"输入 bg 发送 SIGCONT"| BG

    BG -->|"输入 fg 或 fg %1"| FG
    BG -->|"运行完成自动结束"| EX
    FG -->|"运行完成自动结束"| EX
```

看懂上面这张图，你就彻底打通了 Linux 作业控制的任督二脉！我们把第 5–9 关逐个拆开来看：

### 4.1 第 5 关 `Suspending Processes`：用 `Ctrl + Z` 暂停并挂起进程

当你直接运行一个命令时，它处于**前台（Foreground）**，死死占着终端。此时按下 **`Ctrl + Z`**（终端显示 `^Z`）：
- Shell 向该前台进程发送 **`SIGTSTP`（Terminal Stop，编号 20）**；
- 进程**没有死**！它被瞬间“时间静止”（内存、变量、当前执行到哪一行代码全部原封不动地冻结，在 `ps aux` 的 `STAT` 列里会变成 **`T`**）；
- 你的命令行提示符立刻恢复自由，终端同时提示 `[1]+  Stopped  /challenge/run`。

- **第 5 关通关思路**：
  运行 `/challenge/run` -> 按 **`Ctrl + Z`** 把它暂停挂起 -> 此时第一个 `/challenge/run` 虽然冻住了但依然存在于系统中 -> 在恢复出来的提示符里直接再次运行 `/challenge/run`（启动第二个实例满足检测条件），即可通关！

### 4.2 第 6 关 `Resuming Processes`：用 `fg` 唤醒被暂停的进程

被 `Ctrl + Z` 冻结的进程不会自己醒来。想要解除“时间静止”，必须向它发送 **`SIGCONT`（Continue，编号 18）** 信号。在 Shell 作业控制中，把刚刚暂停的作业唤醒并带回前台的最直接命令就是 **`fg`**（**f**ore**g**round）。

- **第 6 关通关思路**：
  1. 运行 `/challenge/run`；
  2. 按 **`Ctrl + Z`** 挂起它；
  3. 敲入 **`fg`** 并回车，Shell 会向它发送 `SIGCONT` 并把它重新接回前台，程序检测到自己经历过挂起与恢复后即可继续执行并输出 flag。

### 4.3 第 7 关 `Backgrounding Processes`：用 `bg` 让挂起进程在后台接着跑

思考一个问题：第 5 关里按 `Ctrl + Z` 之后，第一个进程是**冻住（Stopped）**的，根本不干活；第 6 关里敲 `fg` 之后，进程活过来了，但又把你的终端提示符占死了。

有没有办法让被 `Ctrl + Z` 挂起的进程**既解冻继续干活，又不霸占我的提示符**？
答案就是 **`bg`**（**b**ack**g**round）！

`bg` 会向最近挂起的作业发送 `SIGCONT` 信号，把它从 **`Stopped`** 切换为 **`Background Running`**（后台运行状态）。此时它继续消耗 CPU 推进逻辑，而你可以立刻在同一个终端里敲下一条命令！

- **第 7 关通关思路**：
  1. 运行 `/challenge/run`；
  2. 按 **`Ctrl + Z`** 将其挂起；
  3. 敲入 **`bg`** 让它在后台恢复运行（终端会打印 `[1]+ /challenge/run &`）；
  4. 按照关卡提示在同一个终端里继续执行后续操作（例如同时再运行一个 `/challenge/run` 与后台实例并发协作），即可拿下 flag。

### 4.4 第 8 关 `Foregrounding Processes`：用 `fg` 把后台运行的作业拉回前台

当一个进程正在后台跑着，但后来你需要给它输入内容、或者需要它回到前台完成交互收尾时，随时可以输入 **`fg`** 把它从后台拉回前台。

如果你手里同时管着好几个后台/暂停作业，怎么知道每个作业的编号？用 **`jobs`** 命令！

```bash
# 查看当前 Shell 会话里的所有作业及其状态与作业号
jobs

# 带上 -l 选项，同时打印每个作业对应的操作系统 PID
jobs -l
```

典型终端输出解读：

```text
hacker@dojo:~$ jobs -l
[1]-  1820 Running                 sleep 100 &
[2]+  1835 Stopped                 /challenge/run
```

注意编号旁边的 **`+`** 和 **`-`** 符号：
- **`+`**：代表**当前默认作业**（最近一次挂起或放入后台的作业），直接敲不带参数的 `fg` 或 `bg` 操作的就是它；
- **`-`**：代表**次默认作业**（如果 `+` 号作业结束了，`-` 号会递补成 `+`）；
- **精准指定作业**：如果想明确拉回 1 号作业，只需写 **`fg %1`**（同理，`bg %2` 表示把 2 号挂起作业放到后台继续运行，`kill %1` 则可以直接按作业号杀掉 1 号作业！）。

- **第 8 关通关思路**：
  按照关卡步骤，运行 `/challenge/run` -> 按 `Ctrl + Z` 挂起 -> 用 `bg` 让它先在后台运行（或直接按提示观察其后台状态）-> 再敲入 **`fg`**（如有多个作业可用 `fg %1`）将其拉回前台完成交互，拿到 flag。

### 4.5 第 9 关 `Starting Backgrounded Processes`：在命令末尾加 `&` 一步到位后台启动

如果你一开始就知道某个命令耗时很长、希望它直接在后台跑，完全没必要“启动 -> `Ctrl + Z` -> `bg`”绕三步弯路——只需要在命令的最后加上一个英文和号 **`&`**！

```bash
# 末尾加上 &：直接将 /challenge/run 启动到后台，并立刻交回命令行提示符
/challenge/run &
```

典型终端输出：

```text
hacker@dojo:~$ /challenge/run &
[1] 1771
hacker@dojo:~$
```

Shell 会立刻打印出两项信息：`[1]` 是它的 **Job ID**，`1771` 是它的 **PID**，紧接着马上把提示符还给你。

> [!NOTE]
> **小现象别慌张：后台进程的输出把我的提示符“冲乱了”怎么办？**
> 后台进程虽然不再抢占你的键盘输入（`stdin`），但默认情况下它的标准输出（`stdout`）依然指向当前终端屏幕！所以当后台的 `/challenge/run &` 突然打印出 `pwn.college{...}` 时，文字可能会直接插在你正在打字的那一行中间，看起来好像没有提示符了。其实 Shell 根本没死——你可以直接按一下 **回车键（Enter）** 刷新出干净的新提示符，或者把后台输出重定向到文件（如 `cmd > out.log 2>&1 &`）。

### 4.6 本地全流程动手实验：用 `sleep` 亲眼观察作业状态流转

即使你现在手头还没打开 pwn.college 网页，也可以直接在自己电脑的 Linux 终端（或 WSL）里跟着敲一遍下面这段完整可运行的实操演练，5 分钟彻底吃透 `Ctrl + Z`、`jobs`、`bg`、`fg`、`&` 和 `ps` 的联动：

```bash
# 1. 启动一个前台休眠 300 秒的进程（此时终端会被阻塞住，光标停在下一行）
sleep 300
# ---> 此时按下键盘：Ctrl + Z

# 2. 查看作业表（-l 同时显示 PID），确认 sleep 300 处于 Stopped 状态
jobs -l

# 3. 用 ps 查看它的 STAT 列，会看到大写的 T（Stopped）
ps -o pid,stat,cmd -C sleep

# 4. 用 bg 让它在后台恢复运行，再用 ps 观察 STAT 列从 T 变回 S（可中断睡眠/运行中）
bg
jobs -l
ps -o pid,stat,cmd -C sleep

# 5. 再用 & 直接在后台启动第二个 sleep 200 进程
sleep 200 &
jobs -l

# 6. 把 1 号作业（sleep 300）拉回前台，然后按 Ctrl + C 终止它
fg %1
# ---> 此时按下键盘：Ctrl + C

# 7. 最后按作业号杀掉还在后台的 2 号作业，清理现场
kill %2
jobs
```

典型终端输出：

```text
hacker@linux:~$ sleep 300
^Z
[1]+  Stopped                 sleep 300
hacker@linux:~$ jobs -l
[1]+ 26410 Stopped                 sleep 300
hacker@linux:~$ ps -o pid,stat,cmd -C sleep
    PID STAT CMD
  26410 T    sleep 300
hacker@linux:~$ bg
[1]+ sleep 300 &
hacker@linux:~$ ps -o pid,stat,cmd -C sleep
    PID STAT CMD
  26410 S    sleep 300
hacker@linux:~$ sleep 200 &
[2] 26428
hacker@linux:~$ jobs -l
[1]- 26410 Running                 sleep 300 &
[2]+ 26428 Running                 sleep 200 &
hacker@linux:~$ fg %1
sleep 300
^C
hacker@linux:~$ kill %2
[2]+  Terminated              sleep 200
```

---

## 五、进程退出码与 `$?`：程序的“最后遗言”（第 10 关）

- **对应关卡**：第 10 关 `Process Exit Codes`

每一个进程在结束生命的那一刻，不管它是正常跑完还是半路报错崩溃，都会向它的父进程（在终端里就是你的 Shell）递交一份最后的“成绩单”——一个 **0 到 255 之间的整数**，叫做**退出码（Exit Code / Exit Status）**。

在 Unix/Linux 哲学里，退出码遵循一条铁律：
- **`0`**：代表**一切顺利、执行成功**（成功的原因通常只有一种）；
- **非 `0`（`1`–`255`）**：代表**失败、出错或特定的状态标识**（失败的原因各有各的不同，所以留了 255 个编号来区分）。

### 5.1 特殊变量 `$?` 与常见退出码速查表

Bash 把**紧邻着刚执行完的那一条命令的退出码**，自动保存在内置特殊变量 **`$?`** 中。你可以随时用 `echo $?` 打印它：

```bash
# 运行一个必定成功的命令（/etc/passwd 存在）
ls /etc/passwd > /dev/null
echo $?

# 运行一个必定失败的命令（查询不存在的路径）
ls /non_existent_path_12345 2> /dev/null
echo $?

# 运行一个根本不存在的命令名
not_a_real_command_xyz 2> /dev/null
echo $?
```

典型终端输出：

```text
0
2
127
```

下面这张常见的 Linux / Bash 退出码含义表，建议你收藏起来——它们在写 Shell 脚本、调试 C 程序和做二进制逆向时都会反复出现：

| 退出码 | 经典含义 | 常见触发场景 |
| :---: | :--- | :--- |
| **`0`** | 成功（Success） | 命令正常执行完毕，`main()` 返回 `return 0;` |
| **`1`** | 通用错误（Catchall general error） | 常见逻辑报错、除以零、权限不足或一般性校验失败 |
| **`2`** | 命令用法或参数错误（Misuse of shell builtins） | 传入了非法选项（如 `ls --bad-opt`）或找不到目标文件 |
| **`126`** | 命令找到了但**无法执行** | 文件没有可执行权限（`chmod +x` 缺失），或试图直接运行目录 |
| **`127`** | **命令未找到（Command not found）** | 拼写错误，或程序不在 `$PATH` 环境变量路径中 |
| **`128 + N`** | **被编号为 `N` 的信号异常终止** | 如 `130 = 128 + 2 (SIGINT, Ctrl+C)`；`134 = 128 + 6 (SIGABRT)`；`137 = 128 + 9 (SIGKILL)`；`139 = 128 + 11 (SIGSEGV 段错误)` |

### 5.2 第 10 关 `Process Exit Codes` 通关思路

第 10 关的官方任务极其精炼：
> 你必须获取 `/challenge/get-code` 返回的退出码，然后把该退出码作为参数传给 `/challenge/submit-code` 运行。

操作非常简单，但一定要手稳，**中间千万不要插敲别的命令**：

```bash
# 第一步：运行 /challenge/get-code（它可能什么都不打印，或者只打印提示，但会以特定数字退出）
/challenge/get-code

# 第二步：立刻查看它的退出码！假设终端打印出了 173（每次启动关卡都可能不同）
echo $?

# 第三步：把查到的数字原样作为参数传给 /challenge/submit-code
/challenge/submit-code 173
```

当然，如果你已经熟练掌握了前几课的 Shell 变量知识，甚至可以直接在跑完 `/challenge/get-code` 后的**下一行立刻把 `$?` 当作参数传进去**（或者先存进自定义变量 `CODE=$?`）：

```bash
# 写法 B（进阶一步到位）：/challenge/get-code 结束后紧接着传入 $?
/challenge/get-code
/challenge/submit-code $?
```

典型终端输出示意：

```text
hacker@dojo:~$ /challenge/get-code
hacker@dojo:~$ echo $?
173
hacker@dojo:~$ /challenge/submit-code 173
CORRECT! Here is your flag:
pwn.college{...}
```

> [!WARNING]
> **避坑指南：`$?` 是“阅后即焚”的一次性变量！**
> `$?` 永远只记录**上一条刚刚结束的命令**的退出码。
> 很多新手在第 10 关里执行了 `/challenge/get-code`，接着习惯性敲了两次 `echo $?`：
> - 第一次 `echo $?` 输出了真正的退出码（例如 `173`）；
> - 第二次 `echo $?` 却输出了 `0`！因为第二次读取的其实是“第一次 `echo` 命令本身成功执行”的退出码 `0`！
> 如果你需要多次复用某个命令的退出码，务必在它刚结束的**第一行**就用变量保存下来：`RC=$?`。

### 5.3 底层揭秘：为什么退出码最大只能是 255？

在前面的 CS50x C 语言课程中，你写过无数次 `int main(void) { return 0; }`。那个 `return` 后面的整数，就是进程退出码的直接来源！进程通过 `return` 或 `_exit(code)` 退出时，Linux 内核只保留退出码的**最低 8 个比特位（`code & 0xFF`，即对 256 取模）**；父进程再通过 `waitpid()` 配合 `WEXITSTATUS(wstatus)` 宏取出这 8 位无符号整数（`0`–`255`）。所以不管你在 C 语言里 `return 256;` 还是 `return -1;`，传到 Shell 里都会被截断成 `0` 到 `255` 之间的无符号数（`256 % 256 = 0`，`-1 & 0xFF = 255`）。

我们可以写一个 10 行的 C 小程序亲手验证这一点：

```c
// 文件名：exit_demo.c
// 作用：将命令行第一个参数作为进程退出码返回，验证 0-255 截断规则
#include <stdio.h>
#include <stdlib.h>

int main(int argc, char *argv[]) {
    // 如果没有传入参数，则默认返回 0（成功）
    if (argc < 2) {
        printf("用法: %s <整数退出码>\n", argv[0]);
        return 0;
    }

    // 将字符串参数转换为整数
    int code = atoi(argv[1]);
    printf("程序即将执行 return %d;\n", code);

    // 返回该整数给父进程（内核实际只保留低 8 位：code & 0xFF）
    return code;
}
```

编译并在 Bash 里运行测试：

```bash
# 编译 C 程序
gcc exit_demo.c -o exit_demo

# 测试正常自定义退出码 42
./exit_demo 42
echo "exit_code = $?"

# 测试 256（低 8 位全为 0，回绕变成 0！）
./exit_demo 256
echo "exit_code = $?"

# 测试 -1（补码低 8 位全为 1，即 0xFF = 255！）
./exit_demo -1
echo "exit_code = $?"
```

典型终端输出：

```text
程序即将执行 return 42;
exit_code = 42
程序即将执行 return 256;
exit_code = 0
程序即将执行 return -1;
exit_code = 255
```

这也意味着：在编写 C 程序或 Shell 脚本时，**切忌用 `return 256;` 之类的超过 255 的数字表示错误**——回绕成 `0` 之后，调用方会误以为程序“执行成功”！工程实践中应始终把自定义错误码控制在 `1–125` 之间，避开 `126+` 的系统保留区。

> [!TIP]
> **逆向视角衔接：读懂崩溃退出码与编写 CrackMe 爆破脚本**
> 退出码在逆向工程与二进制漏洞挖掘中是两个极其犀利的实用工具：
> 1. **一秒诊断程序死因**：当你往一个 ELF 二进制里喂了一长串 `'A' * 200` 做溢出测试，终端闪过一行 `Segmentation fault`，紧接着敲 `echo $?` 会看到 **`139`**——立刻心算 `139 - 128 = 11`（`SIGSEGV`），说明你成功打穿了内存地址！如果看到 **`134`**（`134 - 128 = 6 = SIGABRT`），通常意味着触发了 `stack smashing detected`（栈金丝雀 Canary 保护）或 glibc 堆元数据校验失败；如果看到 **`132`**（`132 - 128 = 4 = SIGILL`），说明 CPU 跳到了非法机器指令上。
> 2. **自动化逆向校验脚本**：很多 CTF 逆向 CrackMe 题目在密码猜错时 `return 1;`，猜对时 `return 0;`。你在 Python 里用 `subprocess.run(["./crackme", guess]).returncode` 或在 Bash 里判断 `$? == 0`，就能轻松写出自动验证或字典爆破脚本，根本不用费劲去解析标准输出的提示文字。

---

## 六、本模块 10 关速查总表

前往 [pwn.college Processes and Jobs 靶场](https://pwn.college/linux-luminarium/processes/) 实战前，可以用下面这张总表快速定位每一关的核心命令与通关策略：

| 关卡序号 | 官方关卡名称 | 核心命令 / 快捷键 | 底层信号或机制 | 通关核心思路 |
| :---: | :--- | :--- | :--- | :--- |
| **1** | `Listing Processes` | `ps -efww` / `ps auxww` | 读取内核进程快照 | 列出所有进程，找出正在运行的改名挑战程序完整路径并直接执行 |
| **2** | `Killing Processes` | `ps` + `kill <PID>` | 发送 `SIGTERM (15)` | 查出阻碍进程（如 `/challenge/dont_run`）的 PID 并杀掉，再运行 `/challenge/run` |
| **3** | `Interrupting Processes` | `Ctrl + C` | 发送 `SIGINT (2)` | 启动 `/challenge/run` 后，在前台按 `Ctrl + C` 发送中断信号 |
| **4** | `Killing Misbehaving Processes` | `ps` + `kill <PID>` | `SIGTERM` / `SIGKILL` + 管道缓冲 | 找出并杀掉狂写 `/tmp/flag_fifo` 的诱饵进程，待缓冲区冲刷后再跑 `/challenge/run` |
| **5** | `Suspending Processes` | `Ctrl + Z` | 发送 `SIGTSTP (20)` | 运行 `/challenge/run`，按 `Ctrl + Z` 将其冻结挂起，再直接运行第二个 `/challenge/run` |
| **6** | `Resuming Processes` | `Ctrl + Z` -> `fg` | `SIGTSTP` -> `SIGCONT (18)` | 运行 `/challenge/run`，按 `Ctrl + Z` 挂起后，输入 `fg` 将其唤醒恢复执行 |
| **7** | `Backgrounding Processes` | `Ctrl + Z` -> `bg` | `SIGTSTP` -> `SIGCONT`（后台） | 运行 `/challenge/run`，按 `Ctrl + Z` 挂起，用 `bg` 让它在后台继续跑并释放终端 |
| **8** | `Foregrounding Processes` | `jobs` + `fg`（或 `fg %1`） | 将后台作业切回前台控制权 | 将处于后台运行或暂停状态的 `/challenge/run` 用 `fg` 拉回前台完成交互 |
| **9** | `Starting Backgrounded Processes` | `/challenge/run &` | Shell 直接后台派生进程 | 命令末尾直接加 `&` 跳过挂起步骤，一步到位在后台启动任务 |
| **10** | `Process Exit Codes` | `echo $?` | 读取 0–255 退出码 | 运行 `/challenge/get-code`，立刻用 `echo $?` 读取退出码并传给 `/challenge/submit-code` |

---

## 课后动手小练习

### 练习 1：从 `ps -ef` 与 `ps aux` 快照里破案（进程树与状态判读）

下面是一份精简后的 Linux 进程快照，请仔细阅读并回答 4 个问题：

```text
USER       PID  PPID TTY      STAT COMMAND
root         1     0 ?        Ss   /sbin/init
hacker     410     1 ?        S    /usr/bin/python3 /opt/worker.py
hacker     520     1 pts/0    Ss   /bin/bash
hacker     612   520 pts/0    T    /challenge/run
hacker     645   520 pts/0    R+   ps -eo user,pid,ppid,tty,stat,cmd
```

1. 哪一个进程是 `612`（`/challenge/run`）的父进程？
2. 进程 `612` 当前的 `STAT` 是 `T`，这说明它此刻处于什么状态？如何把它变成后台继续运行？
3. 进程 `410` 的 `TTY` 是 `?`，这代表什么？如果想干掉它却发现 `kill 410` 不起作用（它屏蔽了 `SIGTERM`），应该改用什么命令？
4. 为什么最后一行 `ps` 的 `STAT` 是 `R+`，其中的 `+` 代表什么？

<details>
<summary>点击查看参考答案与解析</summary>

1. **父进程**：查看进程 `612` 的 `PPID` 列为 `520`，对应上面的 `PID 520`，即你在 `pts/0` 终端里交互的 **`/bin/bash`**。
2. **`STAT = T` 的含义与恢复方式**：`T` 代表 **Stopped（已挂起/暂停）**，通常是用户刚才对它按了 `Ctrl + Z`（发送了 `SIGTSTP`）。想让它在后台继续运行，只需在当前 `bash` 中输入 **`bg`**（如果有多个作业，可先 `jobs` 查编号再用 `bg %<作业号>`）。
3. **`TTY = ?` 与强杀命令**：`?` 表示该进程是一个**没有绑定控制终端的后台/守护进程**（无法用 `Ctrl + C` 打断）。如果它屏蔽了默认的 `SIGTERM (15)`，应当改用 **`kill -9 410`**（等价于 `kill -KILL 410`）发送 **`SIGKILL (9)`**，由内核直接强制终结，任何用户态进程都无法捕获或忽略它。
4. **`R+` 中 `+` 的含义**：`R` 表示正在运行或就绪（Running / Runnable），**`+` 表示该进程正位于当前终端的前台进程组（Foreground Process Group）中**。

</details>

### 练习 2：捉虫挑战——为什么这个自动化脚本总是提交 `0`？

一位同学在攻克第 10 关 `Process Exit Codes` 时，想偷懒写一个 3 行 Bash 脚本自动拿 flag，结果每次提交给 `/challenge/submit-code` 的都是 `0`，永远报 `INCORRECT`！请找出下面脚本里的致命 Bug 并给出正确的修复方案：

```bash
#!/usr/bin/env bash
/challenge/get-code
echo "刚刚运行完了 get-code，准备提交退出码..."
/challenge/submit-code $?
```

<details>
<summary>点击查看参考答案与解析</summary>

- **Bug 原因**：`$?` 永远只保存**紧邻着上一条命令**的退出码！在这段脚本里，`/challenge/get-code` 跑完之后，中间插了一句 `echo "刚刚运行完了 get-code，准备提交退出码..."`。由于 `echo` 自己执行成功了，它立刻把 `$?` 覆盖成了 **`0`**！导致下一行的 `/challenge/submit-code $?` 每次提交的都是 `echo` 的退出码 `0`。
- **正确修复方案**：在 `/challenge/get-code` 执行完的**第一行**，立刻把 `$?` 存入普通变量中保存起来，之后再打印日志和提交：

```bash
#!/usr/bin/env bash
# 1. 运行目标程序
/challenge/get-code

# 2. 立刻捕获并保存退出码，防止被后面的 echo 覆盖
EXIT_CODE=$?

# 3. 现在可以安心打印提示并提交正确的退出码
echo "get-code 返回的退出码是: $EXIT_CODE"
/challenge/submit-code "$EXIT_CODE"
```

</details>

### 练习 3：逆向热身——亲手触发 `SIGSEGV` 并解码退出码 `139`

在自己 Linux 环境的 `/tmp/proc_lab` 目录里，动手完成一次微型的“崩溃退出码解码实验”：
1. 写一段故意向空指针 `NULL` 写入数据的 C 代码 `crash.c`（这正是未来逆向与漏洞挖掘里最经典的段错误 `Segmentation Fault`）；
2. 编译并运行它，然后立刻用 `echo $?` 查看它的退出码；
3. 用公式 `退出码 - 128` 推算它收到的信号编号，并与 `kill -l`（列出本机所有信号编号和名称的命令）的输出对照验证，最后清理 `/tmp/proc_lab`。

<details>
<summary>点击查看参考答案与解析</summary>

完整可运行的实验命令如下：

```bash
# 1. 创建实验目录并写入触发段错误的 C 源码
mkdir -p /tmp/proc_lab && cd /tmp/proc_lab
cat << 'EOF' > crash.c
#include <stdio.h>

int main(void) {
    // 定义一个指向内存地址 0x0 (NULL) 的整型指针
    int *bad_ptr = NULL;
    printf("准备向空指针 0x0 写入数据...\n");
    // 非法写入 0 号未映射内存页，内核将立刻发送 SIGSEGV (11)
    *bad_ptr = 0x1337;
    return 0;
}
EOF

# 2. 编译并运行（注意运行后立即捕获退出码）
gcc crash.c -o crash
./crash
RC=$?

# 3. 打印退出码，并计算对应的信号编号
echo "程序退出码 = $RC"
echo "推算信号编号 = $((RC - 128))"

# 4. 查看编号 11 对应的信号名称（应输出 SEGV）
kill -l $((RC - 128))

# 5. 清理实验目录
cd /tmp && rm -rf /tmp/proc_lab
```

**典型终端输出与原理解析**：

```text
准备向空指针 0x0 写入数据...
Segmentation fault (core dumped)
程序退出码 = 139
推算信号编号 = 11
SEGV
```

- **原理解析**：当进程解引用 `NULL`（地址 `0x0`）写入 `0x1337` 时，CPU 内存管理单元（MMU）触发页错误异常，Linux 内核判定这是一次非法内存访问，立即向该进程投递编号为 `11` 的 **`SIGSEGV`** 信号将其强行终止。
- Bash 约定：凡是被信号 `N` 杀死的进程，其对外呈现的 `$?` 一律等于 **`128 + N`**，因此 `128 + 11 = 139`。以后在自动化逆向或模糊测试（Fuzzing）日志里只要看到 `returncode = 139`（或 Python `subprocess` 中返回负数 `-11`），你就能一秒断定目标二进制发生了内存崩溃！

</details>

<!-- NEXT_STEP_NAV_START -->
---

> ⬅️ 上一课：[Data Manipulation（命令行数据清洗与流水线处理）](./11-dojo-data-manipulation.md) ｜ 📖 [本课目录](./README.md) ｜ ➡️ 下一课：[Untangling Users（理清 Linux 多用户体系与提权基础）](./13-dojo-untangling-users.md)
