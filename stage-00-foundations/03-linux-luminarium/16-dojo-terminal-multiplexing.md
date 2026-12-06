# 靶场模块 13：Terminal Multiplexing（终端复用：`screen` 与 `tmux`）

> 📍 **当前位置**：[首页](../../README.md) › [🧭 通关向导](../../LEARNING-PATH.md) › [阶段 0](../README.md) › [0.3 Linux 命令行实操（Linux Luminarium）](./README.md) › 第 16 / 20 课

> | 项目 | 内容 |
> | :--- | :--- |
> | **所属阶段** | [阶段 0：通用打底——Python、计算机通识与 Linux](../README.md) |
> | **所属课程** | [0.3 Linux 命令行实操 — pwn.college Linux Luminarium](./README.md)（第 16 / 20 课） |
> | **原视频 / 课程链接** | [Linux Luminarium Dojo Module 13: Terminal Multiplexing（在线靶场模块）](https://pwn.college/linux-luminarium/terminal-multiplexing/) |
> | **官方参考资料** | [pwn.college Linux Luminarium 总入口](https://pwn.college/linux-luminarium/) ｜ [GNU Screen Official Manual](https://www.gnu.org/software/screen/manual/) ｜ [tmux Wiki 与官方手册](https://github.com/tmux/tmux/wiki) ｜ [OpenBSD man: tmux(1)](https://man.openbsd.org/tmux.1) |
> | **前置知识** | 已完成 [模块 9：Processes and Jobs](./12-dojo-processes-and-jobs.md) 与 [模块 12：Chaining Commands](./15-dojo-chaining-commands.md)，理解进程 PID、终端信号与远程 SSH 命令行交互基础 |
> | **资料溯源** | 基于 pwn.college Linux Luminarium 官方模块《Terminal Multiplexing》全部 6 个实操关卡正文（`Launching Screen` 至 `Switching Windows (tmux)`）与 GNU `screen` / `tmux` 官方文档编写 |

---

## 本节学习目标

学完并亲手通关本模块的全部 6 个靶场关卡后，你将能够：

1. 理解**终端复用（Terminal Multiplexing）**的核心价值与服务端/客户端（C/S）原理，明白为什么它既能防止 SSH 断线导致工作丢失，又能在一个终端里管理多个独立命令行。
2. 熟练掌握老牌复用器 **`screen`** 的完整工作流：启动会话（`screen`）、使用前导键 **`Ctrl-A d`** 安全分离会话、使用 `screen -ls` 排查多会话列表，以及通过名称或 PID 用 `screen -r` 精准重连。
3. 熟练在单个 `screen` 会话中管理多个**虚拟窗口（Windows）**：新建窗口（`Ctrl-A c`）、按序或按编号切换窗口（`Ctrl-A n` / `Ctrl-A p` / `Ctrl-A 0`–`9`），以及唤出窗口选择菜单（`Ctrl-A "`）。
4. 熟练掌握现代终端复用器 **`tmux`** 的对应操作：理解其前导键 **`Ctrl-B`** 与 `screen` 的差异，熟练执行会话分离（`Ctrl-B d`）、列举（`tmux ls`）、重连（`tmux a` / `tmux attach`）与多窗口切换（`Ctrl-B c`/`n`/`p`/`0`–`9`/`w`）。
5. 学会利用 `tmux` 窗格分屏与自动化脚本，搭建适合二进制逆向工程与 GDB 动态调试的高效多终端工作台。

---

## 核心英文术语对照表

> [!NOTE]
> 学习终端复用器时，最容易混淆的两个动作是 **Detach（分离）** 和 **Exit / Terminate（退出并销毁）**。分离只是把你面前的“显示器拔掉”，后台程序照常运转；而退出则会直接把虚拟终端里的 Shell 关掉，进程彻底结束。

| 英文术语 | 中文含义 | 本课核心理解 |
| :--- | :--- | :--- |
| **Terminal Multiplexer** | 终端复用器 | 在单一物理/SSH 终端内虚拟出多个独立终端会话与窗口的工具，代表程序为 `screen` 与 `tmux` |
| **Session** | 会话 | 终端复用器管理的顶层工作空间容器；只要后台服务不死，即使你断开 SSH，整个会话依然存活 |
| **Window** | 窗口 | 单个会话内部的独立全屏虚拟终端，概念上完全等价于浏览器里的**标签页（Browser Tab）** |
| **Pane** | 窗格 | 单个窗口内部通过左右或上下切割划分出的子区域（`tmux` 最受欢迎的特性之一），可同屏对照多个任务 |
| **Detach** | 分离 / 脱离 | 断开当前终端与后台会话的画面连接，返回原始 Shell；会话内的所有程序继续在后台正常运行 |
| **Attach / Reattach** | 附着 / 重新连接 | 将当前终端重新接回某个正在后台运行的会话，恢复断开前原封不动的画面和程序状态 |
| **Prefix Key / Activation Key** | 前导键 / 激活键 | 唤醒复用器内部快捷键的“暗号”组合键：`screen` 默认为 **`Ctrl-A`**，`tmux` 默认为 **`Ctrl-B`** |
| **Virtual Terminal (PTY)** | 虚拟终端 / 伪终端 | 由复用器为每个窗口创建的虚拟交互设备，让程序以为自己一直连着一台永不掉线的显示器 |
| **Socket** | 套接字文件 | 客户端与复用器后台守护进程通信的本地接口文件（例如 `screen` 存放在 `/run/screen/S-hacker` 中） |
| **SIGHUP (Hangup Signal)** | 挂断信号 | 传统 SSH 断线或关闭终端窗口时，系统向绑定在该终端上的进程发送的“挂断”信号，默认会导致进程被杀 |
| **Status Bar** | 状态栏 | `tmux` 默认显示在屏幕底部的绿色信息条，实时标明当前会话名、全部窗口编号及活动窗口标记 `*` |
| **Decoy** | 诱饵 | 本模块第 3 关官方术语，指专门用来干扰视线、不含真正 flag 的假会话，需要逐一排查甄别 |

---

## 一、为什么需要终端复用？SSH 断线灾难与 C/S 架构原理

pwn.college 官方模块一开篇就抛出了每个 Linux 用户迟早都会遇到的两个痛点：

> *Ever had an SSH connection drop and lose all your work?*（有没有遇到过 SSH 连接突然断开，辛苦跑了一半的任务全丢了？）
> *Ever wanted to run multiple terminals without opening a dozen windows?*（有没有想过不用在屏幕上开十几个黑框窗口，就能同时跑好几个命令行？）

在深入敲命令之前，我们先花两分钟把背后的底层逻辑彻底看透。

### 1.1 为什么普通 SSH 断线会害死你的程序？

回忆一下我们在[模块 9：Processes and Jobs](./12-dojo-processes-and-jobs.md)里学过的进程树与信号机制：
当你通过 SSH 连上一台远程 Linux 服务器时，服务器会为你创建一个伪终端（如 `pts/0`）并启动一个 `bash` 进程；随后你敲下的所有命令（编译代码、跑脚本、模糊测试）都是这个 `bash` 的子进程。

一旦你的 Wi-Fi 闪断、笔记本合盖休眠，或者浏览器标签页不小心关掉了，SSH 连接就会中断。此时 Linux 内核会向控制终端关联的会话发送 **`SIGHUP`（Hangup，挂断信号）**——你的 `bash` 以及下面挂着的所有前台/后台子进程会瞬间被连根拔起、全部终止！

### 1.2 终端复用器是如何解决这个问题的？

终端复用器（`screen` 和 `tmux`）采用了经典的 **服务端/客户端（Server-Client）解耦架构**：

- 当你首次运行 `screen` 或 `tmux` 时，它在后台悄悄启动了一个**常驻的服务端守护进程（Server Daemon）**，由这个服务端去托管你的虚拟终端和里面的 `bash`；
- 你眼前看到的界面，其实只是一个轻量的**客户端（Client）**，它通过本地 **Unix 套接字（Socket）** 连接到服务端，把键盘按键传进去，再把画面渲染出来；
- 当你主动**分离（Detach）**，或者网络意外断线时，死掉的只是这个“负责转播画面”的客户端！后台的复用器服务端毫发无损，里面跑着的程序根本感知不到你离开了——等网络恢复后，你只需重新 **附着（Reattach）**，一切就像从未中断过一样！

下面这张架构对比图，一眼就能看清传统终端与终端复用器的本质差异：

```mermaid
flowchart LR
    subgraph Traditional["传统 SSH 终端直连"]
        T1["本地终端或 SSH 客户端"] -->|"网络断开触发 SIGHUP"| T2["远程 Bash 进程"]
        T2 -->|"信号向下传递"| T3["运行中的脚本与调试任务全部终止"]
    end

    subgraph Multiplexer["终端复用器 C/S 解耦架构"]
        M1["本地终端或 SSH 客户端"] -->|"Detach 或意外断线仅断开显示端"| M2["screen / tmux 客户端"]
        M2 -.->|"通过本地 Socket 随时重连"| M3["后台常驻的复用器服务端"]
        M3 --> W0["Window 0：独立虚拟终端 Bash"]
        M3 --> W1["Window 1：独立虚拟终端 Bash"]
    end
```

### 1.3 三层结构：Session（会话）→ Window（窗口）→ Pane（窗格）

为了在后续实操中脑子完全不乱，请记住终端复用器的层级嵌套关系（`screen` 核心用到前两层，`tmux` 三层全都非常顺手）：

```text
tmux / screen 后台服务端 (Server)
 ├── Session 0: "work"（工作会话 0）
 │    ├── Window 0: bash（标签页 0）
 │    │    ├── Pane 0（左窗格：运行 GDB 调试器）
 │    │    └── Pane 1（右窗格：运行 Python 交互脚本）
 │    └── Window 1: logs（标签页 1，全屏查看运行日志）
 └── Session 1: "fuzz"（工作会话 1，随时独立分离和重连）
      └── Window 0: afl-fuzz（后台默默跑了一整夜的模糊测试）
```

再来看看 pwn.college《Terminal Multiplexing》官方模块的 **6 个闯关任务**，它们按照“先 `screen`、再 `tmux`；先单会话、再多会话、再多窗口”的梯度平滑推进：

```mermaid
flowchart TD
    Root["Terminal Multiplexing 全部 6 关路线图"] --> S["第一部分：GNU screen（前导键 Ctrl-A）"]
    Root --> T["第二部分：现代 tmux（前导键 Ctrl-B）"]

    S --> L1["第 1 关：Launching Screen（启动与退出）"]
    L1 --> L2["第 2 关：Detaching and Attaching（分离与重连）"]
    L2 --> L3["第 3 关：Finding Sessions（列举并排查多会话）"]
    L3 --> L4["第 4 关：Switching Windows（多窗口切换）"]

    T --> L5["第 5 关：Detaching and Attaching tmux（tmux 分离与重连）"]
    L5 --> L6["第 6 关：Switching Windows tmux（tmux 多窗口切换）"]
```

---

## 二、GNU `screen` 入门：启动、分离与重连（第 1–2 关）

`screen`（全称 GNU Screen）是 Linux 世界里资格最老、几乎每台老旧服务器都预装或随手可得的终端复用器。官方模块前 4 关全部围绕 `screen` 展开。

### 2.1 第 1 关 `Launching Screen`：启动你的第一个虚拟终端

启动 `screen` 简单到不能再简单——在终端里直接敲下它的名字并回车：

```bash
# 直接启动一个新的 screen 会话（进入虚拟终端内部）
screen
```

敲下回车后，屏幕可能会清一下屏，然后重新出现一个和你刚才长得**一模一样**的命令行提示符：

```text
hacker@dojo:~$ screen
```

别被它朴素的外表骗了——此刻你已经身处一个全新的 `screen` 虚拟终端之中！在 **第 1 关 `Launching Screen`** 里，pwn.college 靶场已经为你做好了挂钩检测：只要你成功启动 `screen`，flag 就会立刻呈现在屏幕里（或按提示自动触发通关）。

**如何真正退出并销毁一个 `screen` 会话？**
官方特别附注了 `NOTE`：当你用完某个 `screen` 里的命令行、确定不再需要它时，有两种完全等价的关闭方式：
1. 输入命令 **`exit`** 并回车；
2. 或者在空行直接按快捷键 **`Ctrl + D`**（发送 EOF 文件结束符给内部 Bash）。

一旦会话里最后一个窗口的 Shell 退出，`screen` 就会打印 `[screen is terminating]` 并彻底终止，把你送回原来的 Shell。

```bash
# 在 screen 内部输入 exit（或按 Ctrl+D）可彻底结束该会话并返回原始 Shell
exit
```

典型返回输出：

```text
[screen is terminating]
hacker@dojo:~$
```

### 2.2 第 2 关 `Detaching and Attaching`：分离与重连的魔法

如果每次离开都 `exit`，那 `screen` 就白用了。终端复用器真正的灵魂在于 **Detach（分离）** 与 **Reattach（重连）**！

怎么告诉 `screen`：“我要暂时离开，但我不是要给里面的 Bash 发命令，我是要给 **`screen` 自己** 下达指令”？
这就用到了 **前导键 / 激活键（Prefix Key / Activation Key）**。

在 `screen` 的默认配置里，**所有内部功能快捷键都以 `Ctrl-A` 开头**！要分离当前会话，完整按键节奏是：

1. 按住 **`Ctrl`** 不放，点按一下 **`A`**（字母大小写不限，通常是小写 `a`）；
2. **把手彻底从 `Ctrl` 和 `A` 上全部松开！**
3. 单独按下字母 **`d`**（**d**etach 的首字母）。

> [!NOTE]
> 官方专门给出了两条贴心 `HINT`：
> - 记住手势顺序：**按住 Ctrl 再按 A -> 全部松开 -> 再按 d**，千万不要三个键一起死按！
> - 如果你看到终端打印出 **`[detached from 12345.pts-0.hostname]`**，就说明你分离成功了！

下面用一张流程图看懂 **第 2 关 `Detaching and Attaching`** 背后究竟发生了什么：

```mermaid
flowchart LR
    P1["1. 在原始 Shell 输入 screen"] --> P2["2. 进入后台虚拟终端"]
    P2 --> P3["3. 按 Ctrl-A 松手再按 d 分离"]
    P3 --> P4["4. 回到原始 Shell 并运行 /challenge/run"]
    P4 -->|"挑战程序把 flag 悄悄发往后台 screen 会话"| P5["5. 执行 screen -r 重新附着"]
    P5 --> P6["6. 在虚拟终端画面中看到 flag"]
```

**第 2 关完整实操命令与典型输出**：

```bash
# 第一步：启动一个新的 screen 会话
screen

# 第二步：此时已经身处 screen 内部！
# 不要敲 exit，而是按下键盘组合：先按 Ctrl-A，松开双手，再按 d
# 成功后你会回到原来的 Shell，并看到类似 [detached from ...] 的提示

# 第三步：回到原始 Shell 后，运行官方挑战程序
# 它会悄悄把 flag 写入你刚才分离在后台的那个 screen 会话里
/challenge/run

# 第四步：使用 -r (reattach) 参数重新接回你的 screen 会话，收取 flag！
screen -r
```

典型终端回显过程：

```text
hacker@dojo:~$ screen
# （在 screen 内部按下 Ctrl-A，松手，再按 d）
[detached from 12345.pts-0.dojo]
hacker@dojo:~$ /challenge/run
Sending flag to your detached screen session...
hacker@dojo:~$ screen -r
# （瞬间切回虚拟终端画面，flag 已经打印在里面了）
pwn.college{...}
```

> [!TIP]
> **逆向视角衔接（一）：SSH 断线防崩与长周期自动化分析**
> 在真实二进制安全与逆向工程中，很多任务绝不是几秒钟能跑完的：比如你在远程 Linux 服务器上用 **AFL++** 对一个 C/C++ 二进制目标做持续 12 小时的模糊测试（Fuzzing），或者用 **angr / Z3** 跑复杂符号执行求解 CrackMe 密钥，再或者编译一套带调试符号的定制版 Linux 内核与 QEMU。如果不放在 `screen` 或 `tmux` 会话里，咖啡厅 Wi-Fi 一抖动、SSH 一断线，十个小时的算力瞬间清零！养成“连上远程机器第一件事先开复用器”的习惯，是每一位安全研究员的基本素养。

---

## 三、多会话侦探与多窗口切换：驾驭 `screen` 进阶功能（第 3–4 关）

当你习惯了 `screen` 之后，很快就会遇到两个新需求：
1. 后台同时挂着好几个 `screen` 会话，怎么精准找到想进去的那一个？
2. 能不能不在外面开 5 个会话，而是在**同一个会话里面**像浏览器开标签页一样切出好几个终端？

这正是官方第 3 关与第 4 关要教会你的本领。

### 3.1 第 3 关 `Finding Sessions`：排查并精准重连指定会话

当系统里存在**不止一个** `screen` 会话时，如果你只敲不带参数的 `screen -r`，`screen` 会犯难——它不知道你想进哪一个，于是会直接把所有会话列出来让你挑。

更主动的做法是使用 **`screen -ls`**（list 的缩写）查看当前属于你的全部会话：

```bash
# 列出当前所有正在运行或已分离的 screen 会话
screen -ls
```

官方给出的典型终端输出格式如下（每一段信息都非常重要）：

```text
hacker@dojo:~$ screen -ls
There are screens on:
        23847.mysession (Detached)
        23851.goodwork  (Detached)
        23855.morework  (Detached)
3 Sockets in /run/screen/S-hacker.
```

我们逐段拆解这份清单里的关键信息：
- **`23847.mysession`**：每个会话的完整唯一标识符，格式永远是 **`<PID>.<会话名>`**。点号前面是该 `screen` 进程的操作系统 **PID**（进程号），点号后面是该会话的**自定义名称**（如果启动时没起名字，默认会用终端名和主机名拼出来，例如 `12345.pts-0.hostname`）。
- **`(Detached)`**：会话当前的状态，表示“已分离，正空着等你重连”。如果别人（或你另一个浏览器标签页）正连着它，这里会显示 `(Attached)`。
- **`3 Sockets in /run/screen/S-hacker.`**：这就是我们第一章讲的底层实证！每一个会话都对应 `/run/screen/S-<用户名>/` 目录下的一个 Unix Socket 文件。

**如何指定重连某一个会话？**
只需要把会话的**名称**或者 **PID**（甚至完整的 `PID.名称`）直接传给 `screen -r`：

```bash
# 方式一：按会话名称重连（最直观、最常用）
screen -r goodwork

# 方式二：按会话 PID 重连（当有重名会话时绝对不会歧义）
screen -r 23851

# 实用拓展：平时自己想创建一个“带好记名字”的新会话，可以用 -S 参数
screen -S reverse_lab
```

**第 3 关通关思路（三选一会话侦探）**：
在 `Finding Sessions` 关卡中，靶场提前帮你创建好了 **3 个后台 `screen` 会话**：其中只有 1 个藏着真正的 flag，另外 2 个都是**诱饵（Decoys）**！你需要逐个进去排查：

```bash
# 1. 先列出全部 3 个会话的名字与 PID
screen -ls

# 2. 挑第一个会话进去看看（这里以 mysession 为例，请替换为你实际看到的会话名或 PID）
screen -r mysession

# 3. 如果里面是诱饵信息，千万记得先分离出来：按 Ctrl-A，松手，再按 d！
# 4. 接着按同样方式排查第二个、第三个会话，直到撞见 pwn.college{...}
screen -r goodwork
```

> [!NOTE]
> 官方特别提醒：**检查完一个诱饵会话准备切去下一个之前，别忘了先按 `Ctrl-A d` 分离回到外层 Shell！**（如果不分离而直接在里面再敲 `screen -r`，就变成了“在 `screen` 里套 `screen`”的套娃现场，快捷键会非常混乱。）

### 3.2 第 4 关 `Switching Windows`：在单个会话里切换多个虚拟窗口

如果说不同的 **Session** 像是你电脑桌面上开的几个不同**浏览器窗口**，那么单个 Session 内部的多个 **Window（窗口）**，就完全像是同一个浏览器窗口顶部的多个**标签页（Tab）**！

在 `screen` 会话内部，管理多窗口的所有快捷键同样全部以 **`Ctrl-A`** 开头（记住节奏：先按 `Ctrl-A` -> 松手 -> 再按第二个键）：

| 快捷键组合 | 功能说明 | 英文助记 |
| :--- | :--- | :--- |
| **`Ctrl-A` 然后 `c`** | 创建一个新的虚拟窗口（打开新标签页） | **c**reate |
| **`Ctrl-A` 然后 `n`** | 切换到下一个窗口 | **n**ext |
| **`Ctrl-A` 然后 `p`** | 切换到上一个窗口 | **p**revious |
| **`Ctrl-A` 然后 `0`–`9`** | 直接跳转到 0 号至 9 号窗口 | 窗口编号 |
| **`Ctrl-A` 然后 `"`** | 弹出交互式窗口列表菜单（方向键选择并回车） | 列表选择菜单（英文双引号） |

**第 4 关通关思路**：
在 `Switching Windows` 关卡中，靶场已经提前准备好了一个带有 **2 个窗口（Window 0 和 Window 1）** 的 `screen` 会话——其中一个窗口里放着欢迎提示信息，另一个窗口里藏着本关的 flag！

```bash
# 1. 先用 screen -ls 确认后台会话（也可以直接 screen -r 接管唯一会话）
screen -ls
screen -r

# 2. 附着进去后，你首先会看到其中一个窗口的欢迎消息。
#    此时使用以下任意一种快捷键切换到另一个窗口即可看到 flag：
#    - 方案 A：按 Ctrl-A，松手，按 0（或按 Ctrl-A，松手，按 1）
#    - 方案 B：按 Ctrl-A，松手，按 n（或 p），在两个窗口间循环跳转
#    - 方案 C：按 Ctrl-A，松手，按 "（英文双引号），在弹出的可视化菜单里用上下方向键挑选并回车！
```

*(小提示：无论刚进去时默认停留在 Window 0 还是 Window 1，按 `Ctrl-A n` 或用 `Ctrl-A "` 列表把两个窗口都切一遍，就能百分百稳稳拿到 flag！)*

---

## 四、现代终端复用器 `tmux`：更强大的继承者（第 5–6 关）

学会了 `screen` 之后，恭喜你——你已经掌握了 80% 的 **`tmux`**！

正如 pwn.college 官方所形容的：**`tmux`（Terminal Multiplexer 的直接缩写）是 `screen` 更年轻、更现代的堂弟**。它不仅能做 `screen` 的全部工作，而且在默认界面体验（自带底部绿色状态栏）、多窗格自由分屏、可编程脚本化以及社区生态上都远胜老迈的 `screen`。今天绝大多数 Linux 开发者、CTF 选手和逆向工程师日常都在用 `tmux`。

### 4.1 第 5 关 `Detaching and Attaching (tmux)`：切换前导键与基础命令

从 `screen` 过渡到 `tmux`，你只需要第一时间把肌肉记忆里最核心的一个变化刻进脑海：

> **`screen` 的前导键是 `Ctrl-A`；`tmux` 的前导键改成了 `Ctrl-B`！**

相应地，命令行子命令的写法也更加直观统一（`tmux <动词>` 风格）：

- **启动新会话**：`tmux`（若想给会话起个好记的名字，用 `tmux new -s <会话名>`）
- **分离当前会话**：按下 **`Ctrl-B`** -> **松手** -> 再按 **`d`**
- **列出所有会话**：`tmux ls`
- **重连最近会话**：`tmux attach` 或简写 **`tmux a`**
- **重连指定会话**：`tmux attach -t <会话名或编号>`（简写 `tmux a -t <会话名或编号>`，其中 `-t` 代表 **t**arget 目标）

**第 5 关通关思路与完整操作**：
本关的闯关逻辑与第 2 关（`screen` 版）如出一辙，只是把主角换成了 `tmux`：

```bash
# 第一步：启动一个新的 tmux 会话
tmux

# 第二步：看到屏幕底部出现绿色状态栏后，说明已进入 tmux！
# 按下 Ctrl-B，松开双手，再按 d，分离会话并回到原始 Shell

# 第三步：在原始 Shell 中运行挑战程序，将 flag 发送到后台分离的 tmux 会话中
/challenge/run

# 第四步：使用 tmux attach（或简写 tmux a）重新附着，查看 flag！
tmux a
```

典型终端输出示意：

```text
hacker@dojo:~$ tmux
# （在 tmux 中按下 Ctrl-B，松手，再按 d）
[detached (from session 0)]
hacker@dojo:~$ /challenge/run
Sending flag to your detached tmux session...
hacker@dojo:~$ tmux ls
0: 1 windows (created Sat Dec  5 03:10:12 2026)
hacker@dojo:~$ tmux a
# （切回 tmux 会话 0，flag 赫然在目）
pwn.college{...}
```

### 4.2 第 6 关 `Switching Windows (tmux)`：读懂状态栏与多窗口导航

进入 `tmux` 后，最让新手觉得“比 `screen` 友好一万倍”的设计，就是屏幕最底端那条一目了然的 **状态栏（Status Bar）**！它看起来像下面这样：

```text
+-------------------------------------------------------------------+
| hacker@dojo:~$                                                    |
| Welcome to Window 1! Try switching to another window...           |
|                                                                   |
|                                                                   |
|                                                                   |
+-------------------------------------------------------------------+
| [0] 0:bash- 1:bash*                     "dojo" 03:15 05-Dec-26    |
+-------------------------------------------------------------------+
   ^     ^       ^
   |     |       +--- 1 号窗口，末尾星号 "*" 表示【当前正在查看的窗口】
   |     +----------- 0 号窗口，末尾减号 "-" 表示【上一次查看过的窗口】
   +----------------- 当前所处的 tmux 会话编号或名称 [0]
```

看懂这条状态栏后，你再也不会像在 `screen` 里那样“盲人摸象”、不知道自己究竟有几个窗口、当前身在何处了！

在 `tmux` 里切换窗口的快捷键与 `screen` 高度对称，只有“弹出窗口选择菜单”的键位从 `"` 换成了更容易记忆的 **`w`**（**w**indows）：

| `tmux` 快捷键组合 | 功能说明 | 英文助记 |
| :--- | :--- | :--- |
| **`Ctrl-B` 然后 `c`** | 创建一个新窗口 | **c**reate |
| **`Ctrl-B` 然后 `n`** | 切换到下一个窗口 | **n**ext |
| **`Ctrl-B` 然后 `p`** | 切换到上一个窗口 | **p**revious |
| **`Ctrl-B` 然后 `0`–`9`** | 直接跳转到 0 号至 9 号窗口 | 窗口编号 |
| **`Ctrl-B` 然后 `w`** | 打开交互式会话与窗口树状预览菜单（带实时缩略图！） | **w**indow picker |
| **`Ctrl-B` 然后 `,`** | 重命名当前窗口（例如把 `bash` 改成 `gdb`） | 逗号重命名 |

**第 6 关通关思路**：
在 `Switching Windows (tmux)` 中，靶场同样准备了一个包含 **Window 0** 和 **Window 1** 的 `tmux` 会话（其中一个窗口是欢迎信息，另一个窗口藏着 flag）。

```bash
# 1. 先检查后台是否已有预建会话
tmux ls

# 2. 如果已有会话，直接附着进去（若未预建则运行 tmux 启动）
tmux a

# 3. 瞄一眼屏幕最底下的绿色状态栏（例如 [0] 0:bash- 1:bash*），看清星号 * 在哪一个窗口
# 4. 切换到另一个窗口获取 flag（以下三种方式任选其一）：
#    - 按 Ctrl-B，松手，按 0（直接跳往 0 号窗口）
#    - 按 Ctrl-B，松手，按 n 或 p（在 0 号和 1 号窗口之间循环切换）
#    - 按 Ctrl-B，松手，按 w（打开带画面预览的交互窗口菜单，选中目标窗口回车）
```

### 4.3 逆向实战加餐：`tmux` 同屏分屏（Panes）与滚动查看

通关全部 6 个靶场关卡之后，再多学 **4 组 `tmux` 实用快捷键**，你的终端生产力就会立刻从“能用”跃升到“专业逆向工作站”级别：

1. **左右分屏（垂直分割线）**：**`Ctrl-B` 然后 `%`**（巧记：`%` 符号中间一条竖斜杠左右各一个圈，所以是**左右切开**两个窗格）。
2. **上下分屏（水平分割线）**：**`Ctrl-B` 然后 `"`**（巧记：`"` 是上面两点横向排开，对应**上下切开**两个窗格）。
3. **在窗格之间移动光标**：**`Ctrl-B` 然后按方向键**（`↑` / `↓` / `←` / `→`）。
4. **向上翻看长输出（复制/滚动模式）**：当反汇编输出了几千行冲出屏幕时，按 **`Ctrl-B` 然后 `[`** 进入滚动模式，用方向键或 `PgUp`/`PgDn` 自由翻页（甚至按 `/` 搜索关键字！），看完按 **`q`** 退出回到正常输入状态。

> [!TIP]
> **逆向视角衔接（二）：`tmux` + `pwntools` + `GDB` 黄金调试拍档**
> 等你进入后续阶段开始做 Linux ELF 二进制逆向与 Pwn 调试时，你会高频使用 Python 的 `pwntools` 库编写交互脚本。只要在脚本开头加上一行配置：
> ```python
> context.terminal = ['tmux', 'splitw', '-h']
> ```
> 当你在 `tmux` 窗口里运行 Python 脚本并执行到 `gdb.attach(p)` 时，`pwntools` 会**全自动把当前 `tmux` 屏幕左右劈成两半**：左边继续展示 Python 发送的攻击载荷和程序回显，右边瞬间弹出一个已经挂载好目标进程的 **GDB 调试界面**（实时显示汇编指令、寄存器和内存栈帧）！如果不懂 `tmux`，你就只能手动开两个终端再查 PID 附加，调试效率天差地别。

除了配合 `pwntools` 自动弹出 GDB 窗格，手动双窗口联动在分析网络服务与管道类程序时同样高效：

> [!TIP]
> **逆向视角衔接（三）：动态分析双窗口实时联动**
> 分析一个会监听网络端口或读写管道的恶意/未知 Linux 二进制程序时，单窗口来回切换极不方便。用 `tmux` 把屏幕分成左右两栏（或两个 Window）：左侧运行目标二进制（或套上 `strace -f ./target` 实时监控它调用了哪些系统调用），右侧用 `nc` / `curl` / Python 脚本不断向它发送测试输入。你能**同一毫秒**用肉眼同步观察“我发了什么数据”和“程序内部触发了什么系统调用或崩溃”，逆向分析效率翻倍。

---

## 五、`screen` vs. `tmux` 速查总表、自动化脚本与避坑指南

### 5.1 `screen` 与 `tmux` 核心命令一表对照

建议把下面这张表收藏在手边，实战时随时对照查阅：

| 使用场景 | GNU `screen` | 现代 `tmux` |
| :--- | :--- | :--- |
| **启动新会话** | `screen` | `tmux` |
| **启动并命名会话** | `screen -S <name>` | `tmux new -s <name>` |
| **命令前导键（Prefix）** | **`Ctrl-A`**（按完松手） | **`Ctrl-B`**（按完松手） |
| **分离当前会话（Detach）** | `Ctrl-A d` | `Ctrl-B d` |
| **查看所有会话列表** | `screen -ls` | `tmux ls` |
| **重连默认会话（Attach）** | `screen -r` | `tmux a` 或 `tmux attach` |
| **重连指定会话** | `screen -r <name或PID>` | `tmux a -t <name或ID>` |
| **踢掉旧连接强制接管** | `screen -d -r <name或PID>` | `tmux a -d -t <name或ID>` |
| **新建虚拟窗口（Window）** | `Ctrl-A c` | `Ctrl-B c` |
| **切换到下 / 上一个窗口** | `Ctrl-A n` / `Ctrl-A p` | `Ctrl-B n` / `Ctrl-B p` |
| **直接跳转到 0–9 号窗口** | `Ctrl-A 0` ~ `Ctrl-A 9` | `Ctrl-B 0` ~ `Ctrl-B 9` |
| **弹出交互式窗口选择菜单** | `Ctrl-A "` | `Ctrl-B w` |
| **左右 / 上下分屏（Pane）** | `Ctrl-A \|` / `Ctrl-A S`（较繁琐） | `Ctrl-B %` / `Ctrl-B "`（推荐） |
| **滚动查看历史输出** | `Ctrl-A [`（`Esc` 退出） | `Ctrl-B [`（`q` 退出） |
| **彻底关闭当前窗口/会话** | `exit` 或 `Ctrl-D` | `exit` 或 `Ctrl-D` |

### 5.2 实战演示：用一条 Bash 脚本一键启动标准 `tmux` 逆向工作台

`tmux` 的强大不仅在于手动按快捷键，更在于它的一切操作都可以用**命令行参数脚本化**！下面是一段完整可运行（在已安装 `tmux` 的 Linux/WSL/macOS 或 pwn.college 终端中直接执行）的 Bash 脚本，演示如何一键创建包含“左右双窗格调试窗口 + 独立笔记/日志窗口”的自动化工作台：

```bash
#!/usr/bin/env bash
# 文件名：start_re_tmux.sh
# 作用：一键创建适合逆向分析的标准化 tmux 多窗口双窗格工作台

# 1. 定义会话名称，方便后续复用与重连
SESSION="re_lab"

# 2. 防御性检查：先确认本机是否安装了 tmux
if ! command -v tmux >/dev/null 2>&1; then
    echo "错误：当前系统未安装 tmux，请先使用包管理器安装（如 sudo apt install tmux）。"
    exit 1
fi

# 3. 检查同名会话是否已存在；如果已存在，直接重连进去而不重复创建
if tmux has-session -t "$SESSION" 2>/dev/null; then
    echo "检测到会话 '$SESSION' 已在后台运行，正在直接重连..."
    tmux attach -t "$SESSION"
    exit 0
fi

# 4. 以分离模式 (-d) 创建新会话 (-s)，并将 0 号初始窗口命名为 debug (-n)
tmux new-session -d -s "$SESSION" -n "debug"

# 5. 在 0 号窗口 (re_lab:debug) 中左右劈开一个新窗格
#    注意：在 tmux 命令里，-h 表示把两个窗格水平并排摆放（即左右分屏，等价于 Ctrl-B %）
tmux split-window -h -t "${SESSION}:debug"

# 6. 分别往左窗格 (.0) 和右窗格 (.1) 自动发送一条提示命令（C-m 代表回车键）
#    左窗格用于 GDB / strace 动态调试，右窗格用于运行 Python 交互脚本
tmux send-keys -t "${SESSION}:debug.0" "echo '=== Left Pane: GDB / strace ==='" C-m
tmux send-keys -t "${SESSION}:debug.1" "echo '=== Right Pane: Python Script ==='" C-m

# 7. 再新建一个 1 号独立窗口，命名为 static，专门用于静态查看 readelf / objdump / strings
tmux new-window -t "$SESSION" -n "static"
tmux send-keys -t "${SESSION}:static" "echo '=== 1 号窗口：静态二进制信息分析区 ==='" C-m

# 8. 把默认聚焦切回 0 号调试窗口，并附着进入该会话
tmux select-window -t "${SESSION}:debug"
tmux attach -t "$SESSION"
```

在安装有 `tmux` 的 Linux 环境运行 `bash start_re_tmux.sh` 后，你将瞬间进入如下布局的多窗口终端界面：

```text
+-----------------------------------+-----------------------------------+
| === Left Pane: GDB / strace ===   | === Right Pane: Python Script === |
| hacker@dojo:~$                    | hacker@dojo:~$                    |
|                                   |                                   |
+-----------------------------------+-----------------------------------+
| [re_lab] 0:debug* 1:static-                     "dojo" 03:20 05-Dec   |
+-----------------------------------------------------------------------+
```

如果玩完之后想从外部一键销毁整个演示会话，只需执行：

```bash
# 从外部干净地结束名为 re_lab 的整个 tmux 会话（包括里面所有窗口和窗格）
tmux kill-session -t re_lab
```

### 5.3 本模块 6 关速查总表

前往 [pwn.college Terminal Multiplexing 靶场](https://pwn.college/linux-luminarium/terminal-multiplexing/) 亲手通关前，可以用这张表核对全部 6 关的核心招式：

| 关卡序号 | 官方关卡名称 | 工具 | 核心命令 / 快捷键 | 通关核心思路 |
| :---: | :--- | :---: | :--- | :--- |
| **1** | `Launching Screen` | `screen` | `screen`（退出用 `exit` / `Ctrl-D`） | 启动一个 `screen` 会话即可触发关卡条件拿到 flag |
| **2** | `Detaching and Attaching` | `screen` | `screen` → `Ctrl-A d` → `/challenge/run` → `screen -r` | 启动 `screen` 后分离回原 Shell，跑 `/challenge/run` 发 flag，再重连查收 |
| **3** | `Finding Sessions` | `screen` | `screen -ls` + `screen -r <名或PID>` + `Ctrl-A d` | 列出 3 个预建会话，逐一重连排查并记得分离，找出非诱饵会话拿 flag |
| **4** | `Switching Windows` | `screen` | `screen -r` + `Ctrl-A 0`/`1`/`n`/`p`/`"` | 重连预建双窗口会话，切换查看 Window 0 与 Window 1 找出藏在其中的 flag |
| **5** | `Detaching and Attaching (tmux)` | `tmux` | `tmux` → `Ctrl-B d` → `/challenge/run` → `tmux a` | 改用 `tmux` 与前导键 `Ctrl-B d` 完成“启动 → 分离 → 跑挑战 → 重连”闭环 |
| **6** | `Switching Windows (tmux)` | `tmux` | `tmux ls` / `tmux a` + `Ctrl-B 0`/`1`/`n`/`p`/`w` | 附着进预建双窗口 `tmux` 会话，看底部状态栏并切换窗口找出 flag |

> [!WARNING]
> **新手最常踩的 5 个高频坑点与避坑指南**
> 1. **死按三个键不松手**：`Ctrl-A d` 和 `Ctrl-B d` **绝不是**像 Windows 任务管理器那样三键齐按！正确动作永远是“组合按住前导键 → **双手完全松开** → 再单独按功能键”。如果看到终端里打出了一个孤零零的字母 `d`，说明你前导键没按到位或松手太慢了。
> 2. **把 `Ctrl-D` 当成 Detach**：在 `screen` 或 `tmux` 里直接按 `Ctrl-D`（没先按前导键）等价于输入 `exit`——它会**直接杀死**当前的 Shell 和会话！在第 2、第 5 关里如果手滑按成 `Ctrl-D`，后台会话就没了，`/challenge/run` 会找不到你的会话！牢记：**`d` 必须在 `Ctrl-A` 或 `Ctrl-B` 之后单独按！**
> 3. **Bash 原生快捷键被“劫持”了**：平时在 Bash 里按 `Ctrl-A` 可以让光标瞬间跳回命令行最开头，但进入 `screen` 后 `Ctrl-A` 被 `screen` 拦截当成了前导键。此时想把真正的 `Ctrl-A` 发给里面的 Bash，请按 **`Ctrl-A` 然后再按 `a`**（同理，在 `tmux` 中发送字面 `Ctrl-B` 请连续按两次 `Ctrl-B`，即先按 `Ctrl-B`，松手后再按一次 `Ctrl-B`）。
> 4. **重连报错 `There is no screen to be resumed matching ...`（会话显示 `Attached`）**：如果上次 SSH 意外断网，服务器端还没反应过来，旧会话可能还卡在 `(Attached)` 状态，直接 `screen -r` 会进不去。此时加上 `-d` 参数执行 **`screen -d -r <会话名>`**（在 `tmux` 里则是 **`tmux a -d`**），就能礼貌地把僵死的旧连接踢掉并立刻接管画面！
> 5. **套娃灾难（Nested Multiplexer）**：千万不要在已经进入 `tmux`（或 `screen`）的窗口里，再无意识地敲一遍 `tmux`（或 `screen`）！套娃之后两层工具会抢同一个前导键，按键极易错乱。如果不确定自己现在是不是已经在复用器里面，在终端敲 `echo "STY=$STY TMUX=$TMUX"`——只要这两个环境变量有一个不为空，就说明你已经身处虚拟终端内部了！

---

## 课后动手小练习

### 练习 1：会话排错与状态判读（`screen -ls` 破案）

假设你在做第 3 关或远程排查服务器时，敲下 `screen -ls` 得到了下面这段终端输出：

```text
hacker@dojo:~$ screen -ls
There are screens on:
        18402.build_kernel  (Attached)
        18499.decoy_alpha   (Detached)
        18530.target_flag   (Detached)
3 Sockets in /run/screen/S-hacker.
```

请回答以下 4 个问题：
1. 如果你现在直接输入不带任何参数的 `screen -r`，会发生什么？
2. 写出**两种**精准连接到 `target_flag` 会话的命令。
3. 如果你怀疑 `18402.build_kernel` 是你刚才断网前留下的孤儿连接，但直接 `screen -r 18402` 失败了，应当改用哪条命令强行接管它？
4. 假设你进入 `decoy_alpha` 后确认里面不是你要找的东西，想退回原 Shell 去检查下一个会话，应该按什么键？如果不小心敲了 `exit` 会造成什么后果？

<details>
<summary>点击查看参考答案与解析</summary>

1. **直接运行 `screen -r` 的结果**：由于当前存在不止一个已分离（`Detached`）的会话（有 `18499.decoy_alpha` 和 `18530.target_flag` 两个），`screen` 无法替你决定该进哪一个，因此不会自动附着，而是再次列出所有会话并提示你显式指定一个会话名或 PID。
2. **两种精准重连命令**：
   - 按会话名重连：`screen -r target_flag`
   - 按 PID 重连：`screen -r 18530`（或者写完整标识 `screen -r 18530.target_flag`）
3. **强制接管 `(Attached)` 会话的命令**：使用 **`screen -d -r 18402`**（或 `screen -d -r build_kernel`）。其中 `-d` 会先把旧的僵死连接分离掉，紧接着 `-r` 将当前终端附着上去。
4. **正确退出检查的方式与 `exit` 后果**：
   - 正确做法：按下 **`Ctrl-A`**，松开双手，再按 **`d`**，将其安全**分离（Detach）**回后台。
   - 若误敲 `exit`（或直接按 `Ctrl-D`）：会直接终止该会话内的 Shell，导致整个 `decoy_alpha` 会话被彻底销毁（提示 `[screen is terminating]`），无法再重连回去。

</details>

### 练习 2：高频场景快捷键与命令速答

针对下面 4 个日常 Linux 与逆向实战场景，写出最准确的操作命令或按键节奏：

1. 你正在 `tmux` 的 Window 1 里看日志，屏幕底部状态栏显示 `[0] 0:gdb- 1:log*`。你想不经过 `1 -> 2 -> ...` 循环，一步直接跳回 0 号 `gdb` 窗口，该怎么按？
2. 你想在 `tmux` 当前窗口里把画面**左右劈成两半**（左边跑 GDB，右边写 Python），并把光标移到右边的新窗格，按键节奏是什么？
3. 你在一个 `screen` 会话里敲了一长串极长的命令，想按 Bash 快捷键把光标跳回行首修改开头的命令名，结果按 `Ctrl-A` 没反应，应该怎么按才能真正把 `Ctrl-A` 发给里面的 Bash？
4. 在一个陌生的终端里，你不确定自己当前到底是不是已经套在 `screen` 或 `tmux` 里面了，可以敲哪一条最简命令一秒确认？

<details>
<summary>点击查看参考答案与解析</summary>

1. **直跳 0 号窗口**：先按 **`Ctrl-B`**，松手，再按数字 **`0`**。（此外按 `Ctrl-B p` 或 `Ctrl-B w` 菜单选择也能到达，但 `Ctrl-B 0` 最直接一步到位。）
2. **左右分屏并移动光标**：
   - 左右分屏：先按 **`Ctrl-B`**，松手，再按 **`%`**（注意通常需要按 `Shift + 5` 输入 `%`）；
   - 移动光标到右侧窗格：先按 **`Ctrl-B`**，松手，再按右方向键 **`→`**（事实上刚分完屏时新窗格默认就会获得焦点，再按 `Ctrl-B ←` 即可切回左侧）。
3. **向 `screen` 内部的 Bash 发送字面 `Ctrl-A`**：先按 **`Ctrl-A`**（激活 `screen` 前导），松手，再按小写字母 **`a`**。`screen` 收到后会把一个真正的 `Ctrl-A` 透传给底下的 Bash，光标立刻跳到行首。
4. **一键检测是否处于复用器嵌套中**：

```bash
# 查看 screen ($STY) 和 tmux ($TMUX) 自动注入的环境变量
# 若两者都为空，说明你在最外层的普通终端里；哪个有值就说明你在哪个复用器里
echo "STY=${STY:-未进入screen} | TMUX=${TMUX:-未进入tmux}"
```

</details>

### 练习 3：逆向热身——亲手验证后台进程“断线不死”与会话命名

如果你手头有装好 `tmux`（或 `screen`）的 Linux 终端（或直接使用 pwn.college 的在线终端），请亲手完成下面这个微型实验，直观验证“分离后程序仍在后台持续运行”：

1. 创建一个名为 **`ping_lab`** 的 `tmux` 会话；
2. 在该会话内部启动一个每隔 1 秒往 `/tmp/mux_heartbeat.log` 追加当前时间戳的循环命令；
3. 按 `Ctrl-B d` 分离回到原始 Shell；
4. 在原始 Shell 中等待 3 秒，查看 `/tmp/mux_heartbeat.log` 的内容，亲眼确认即便你离开了，日志依然在每秒增长；
5. 重新附着回 `ping_lab` 会话，按 `Ctrl-C` 停掉循环，再清理临时日志并彻底关闭 `ping_lab` 会话。

<details>
<summary>点击查看参考答案与解析</summary>

完整分步操作命令与逐行说明如下：

```bash
# === 第一阶段：在原始 Shell 中创建名为 ping_lab 的 tmux 会话 ===
tmux new -s ping_lab
```

进入 `ping_lab` 会话内部后，运行心跳日志循环：

```bash
# === 第二阶段：在 tmux 内部启动每秒写入一条时间戳的循环 ===
# 先清空旧日志，再每 1 秒追加一次当前时间到 /tmp/mux_heartbeat.log
: > /tmp/mux_heartbeat.log
while true; do date "+%H:%M:%S 会话存活中..." >> /tmp/mux_heartbeat.log; sleep 1; done
```

此时程序正占着前台运行——**不要按 `Ctrl-C`**，而是按 **`Ctrl-B`**，松手，再按 **`d`** 分离出来回到原始 Shell！

```bash
# === 第三阶段：回到原始 Shell 验证后台任务毫发无损 ===
# 确认会话仍在运行
tmux ls

# 等待 3 秒后读取日志文件，会看到时间戳在持续增加！
sleep 3
cat /tmp/mux_heartbeat.log

# === 第四阶段：重新附着回去并清理现场 ===
tmux a -t ping_lab
```

回到 `ping_lab` 会话后，按下 **`Ctrl-C`** 打断 `while` 循环，然后删除临时文件并输入 **`exit`** 彻底结束会话：

```bash
# 在 tmux 内部按 Ctrl-C 停掉循环后执行清理并退出会话
rm -f /tmp/mux_heartbeat.log
exit
```

**典型验证输出示例**：

```text
hacker@dojo:~$ tmux ls
ping_lab: 1 windows (created Sat Dec  5 03:25:10 2026)
hacker@dojo:~$ sleep 3
hacker@dojo:~$ cat /tmp/mux_heartbeat.log
03:25:15 会话存活中...
03:25:16 会话存活中...
03:25:17 会话存活中...
03:25:18 会话存活中...
03:25:19 会话存活中...
```

**原理解析**：哪怕此时把你的 SSH 窗口直接叉掉重连，只要这台机器本身没重启，`ping_lab` 里的 `while` 循环就会在 `tmux` 服务端的庇护下一直忠实地写日志——这就是未来你在远程 Linux 主机上跑通宵 Fuzzing、编译或动态追踪任务时的真正底气！

</details>

<!-- NEXT_STEP_NAV_START -->
---

> ⬅️ 上一课：[Chaining Commands（命令链式组合与 Shell 脚本编程入门）](./15-dojo-chaining-commands.md) ｜ 📖 [本课目录](./README.md) ｜ ➡️ 下一课：[Pondering PATH（深入剖析环境变量 PATH 与命令劫持）](./17-dojo-pondering-path.md)
