# 靶场模块 4：Digesting Documentation（研读文档与查阅手册）

> 📍 **当前位置**：[首页](../../README.md) › [🧭 通关向导](../../LEARNING-PATH.md) › [阶段 0](../README.md) › [0.3 Linux 命令行实操（Linux Luminarium）](./README.md) › 第 7 / 20 课

> | 项目 | 内容 |
> | :--- | :--- |
> | **所属阶段** | [阶段 0：通用打底——Python、计算机通识与 Linux](../README.md) |
> | **所属课程** | [0.3 Linux 命令行实操 — pwn.college Linux Luminarium](./README.md)（第 7 / 20 课） |
> | **原视频 / 课程链接** | [Linux Luminarium Dojo Module 4: Digesting Documentation（在线靶场模块）](https://pwn.college/linux-luminarium/man/) |
> | **官方参考资料** | [pwn.college Linux Luminarium 总入口](https://pwn.college/linux-luminarium/) ｜ [Online repository of man pages（man7.org 在线手册库）](https://man7.org/linux/man-pages/) ｜ [上一课：Comprehending Commands](./06-dojo-comprehending-commands.md) |
> | **前置知识** | 已完成 [模块 3：Comprehending Commands](./06-dojo-comprehending-commands.md)，熟悉 Linux 基础命令格式、绝对路径与相对路径，能使用 `ls`、`cat`、`find` 等常用命令 |
> | **资料溯源** | 基于 pwn.college Linux Luminarium 官方模块《Digesting Documentation》全部 7 个实操关卡正文、GNU `man-db` 手册规范与 GNU Bash Builtins 官方行为系统编写 |

---

## 本节学习目标

学完并亲手通关本模块的全部 7 个关卡后，你将能够：

1. 准确理解命令行参数的层次结构，能从英文说明文档中提取无参开关（如 `--giveflag`）和带参数值的选项（如 `--printfile /flag`），并正确拼接调用命令。
2. 熟练使用 `man` 查阅系统手册页，读懂 `NAME`、`SYNOPSIS`（包括 `[可选]`、必填与 `...` 可重复标记）、`DESCRIPTION`、`SEE ALSO` 等标准区块，并理解 Linux 手册页 1–9 章节编号的含义。
3. 熟练掌握手册分页器（Pager）内的交互式搜索技巧（`/`、`?`、`n`、`N`、`q`），以及在不知道命令全名时使用 `man -k`（`apropos`）在全系统手册数据库中反查目标手册。
4. 掌握面对没有 `man` 页的程序时使用 `--help` / `-h` 获取程序自带帮助的标准排障流程。
5. 清楚区分 Linux 中的**外部可执行程序（External Command）**与 **Shell 内建命令（Shell Builtin）**，并能借助 `type` 与 `help` 准确查阅内建命令的使用说明。

---

## 核心英文术语对照表

> [!NOTE]
> 逆向工程与 Linux 排障中，你遇到的绝大多数权威手册（`man` 页、工具 `--help` 输出、GDB/Objdump 文档）都是英文的。下面这 12 个术语是读懂几乎所有命令行文档的“解码钥匙”。

| 英文术语 | 中文含义 | 本课核心理解 |
| :--- | :--- | :--- |
| **Documentation** | 文档 / 使用说明 | 解释程序功能、调用方式与参数规则的参考资料，包括 `man` 手册、`--help` 输出和官方手册页 |
| **Argument** | 参数 | 紧跟在命令名称后面、用来控制程序行为或指定操作对象的输入项（例如 `ls -a` 中的 `-a`） |
| **Option / Flag** | 选项 / 标志开关 | 以单短横线 `-`（短选项）或双短横线 `--`（长选项）开头的特殊参数，用于开启或配置特定功能 |
| **Option Argument** | 选项的参数（参数的参数） | 某些选项后面必须紧跟的补充值，例如 `find / -name flag` 中的 `flag` 或 `--printfile /etc/hostname` 中的路径 |
| **Manual / Man Page** | 手册 / 手册页 | Linux 系统中按统一格式编写、存放在集中数据库（如 `/usr/share/man`）里的本地官方文档，由 `man` 命令阅读 |
| **Synopsis** | 语法概要 / 调用格式 | 手册页开头用标准符号浓缩出的命令合法调用模板，读懂它就能立刻写出正确命令行 |
| **Pager** | 分页器 | `man` 底层用来逐屏展示长文本、支持翻页与搜索的阅读器程序（Linux 下默认是 `less`） |
| **Man Section** | 手册章节 | 将手册按主题划分为 1–9 个编号分类（如 1 是普通命令、2 是系统调用、3 是 C 库函数、5 是文件格式） |
| **Apropos (`man -k`)** | 按关键词检索手册 | 在所有手册页的 `NAME` 简介数据库中进行关键词搜索，当你记不清或不知道手册名字时的救星 |
| **Inline Help (`--help`)** | 行内帮助 / 内置用法提示 | 程序自身代码实现的快速帮助选项（常见为 `--help` 或 `-h`），无需独立 `man` 文件即可在终端输出用法 |
| **External Command** | 外部命令 | 以独立可执行文件形式存放在磁盘目录（如 `/usr/bin/ls`、`/challenge/challenge`）中的程序 |
| **Shell Builtin** | Shell 内建命令 | 直接编译在 Shell（如 Bash）内部、由 Shell 亲自执行的功能（如 `cd`、`pwd`、`help`），需用 `help` 查阅文档 |

---

## 一、模块全景：为什么要把“查文档”练成本能？

在上一课（[模块 3：Comprehending Commands](./06-dojo-comprehending-commands.md)）里，你认识了 `cat`、`grep`、`diff`、`ls`、`find`、`ln` 等 11 个高频基础命令。但 Linux 系统里预装的命令动辄上千个，未来你在逆向工程中还会接触 `readelf`、`objdump`、`strings`、`gdb`、`radare2`、`strace`、`ltrace`、`patchelf` 等数十款专业工具——每个工具都有几十甚至上百个选项。

**没有任何资深工程师或安全研究员是靠“死记硬背所有参数”工作的。** 正如 pwn.college 官方在模块开篇指出的那样：

> *“This module will teach you one of the most important Linux skills: looking for help on how to use programs. This skill will serve you quite well in your journey.”*
> （本模块将教会你 Linux 中最重要的技能之一：主动查阅程序的使用帮助。这项技能将在你的整个技术旅程中让你受益无穷。）

### 1.1 官方 7 个关卡的知识递进地图

**Digesting Documentation** 模块共有 **7 个关卡**，官方按“先学会读懂参数 → 再学会查 `man` 手册 → 再学会在手册里搜 → 最后学会处理没有 `man` 页的程序与内建命令”的顺序层层推进：

```mermaid
flowchart TD
    M["Digesting Documentation 7 关能力地图"] --> S1["阶段 A：读懂文档与参数语法"]
    M --> S2["阶段 B：查阅与检索 man 手册"]
    M --> S3["阶段 C：非 man 文档与 Shell 内建帮助"]

    S1 --> L1["第 1 关 Learning From Documentation：传入基础选项 --giveflag"]
    S1 --> L2["第 2 关 Learning Complex Usage：传入带值选项 --printfile 路径"]

    S2 --> L3["第 3 关 Reading Manuals：用 man 阅读手册页并退出"]
    S2 --> L4["第 4 关 Searching Manuals：在 man 内用 / 与 n 检索长手册"]
    S2 --> L5["第 5 关 Searching For Manuals：用 man -k 反查未知手册名"]

    S3 --> L6["第 6 关 Helpful Programs：用 --help 获取程序内置帮助"]
    S3 --> L7["第 7 关 Help for Builtins：用 help 查阅 Shell 内建命令"]
```

### 1.2 真实世界的“查帮助黄金决策流”

每当你在终端里遇到一个陌生命令，或者忘记了某个选项怎么拼时，不要慌，也不要立刻切出终端去盲目搜索零散博客——先按下面这套 **30 秒本地查帮助决策流** 走一遍，95% 的问题在终端内部就能直接解决：

```mermaid
flowchart LR
    Q["遇到陌生命令或遗忘参数"] --> K{"知道命令名字吗？"}
    K -->|"不知道名字，只知道功能"| MK["man -k 关键词 或 apropos 关键词"]
    MK --> FOUND["拿到候选命令名"] --> TYPE
    K -->|"知道命令名"| TYPE["先用 type 命令名 判定身份"]

    TYPE -->|"显示 shell builtin"| H1["执行 help 命令名"]
    TYPE -->|"显示磁盘路径 /usr/bin/... 等外部程序"| H2["尝试 man 命令名"]
    H2 -->|"打开手册太长"| SEARCH["按 / 输入关键词搜索，n 看下一处，q 退出"]
    H2 -->|"提示 No manual entry"| H3["尝试 命令名 --help 或 命令名 -h"]
```

把这张决策图刻进肌肉记忆里，下面我们逐关拆解每一项能力的原理、命令用法和实操细节。

---

## 二、读懂命令行参数：从简单开关到“参数的参数”

本模块的前两关暂时还没引入 `man` 命令，而是先用最直白的“模拟文档”帮你建立一个核心意识：**在命令行世界里，能不能让程序听话地替你干活，很大程度上取决于你有没有按照文档要求把正确的参数（Arguments）传给它。**

### 2.1 基础选项与长短格式：`Learning From Documentation`

- **对应关卡**：第 1 关 `Learning From Documentation`

回顾你在上一课用过的 `ls -a`：
- `ls` 是**程序名（Command）**；
- `-a` 是传递给 `ls` 的**参数/选项（Argument / Option）**，它像一个拨动开关，告诉 `ls`：“除了普通文件，请把以 `.` 开头的隐藏文件也列出来”。

在 Linux 工具中，选项通常有两种常见写法：
- **短选项（Short Option）**：单短横线 + 单个字母，例如 `-a`、`-l`、`-h`，敲起来快，且很多支持合并简写（如 `ls -la`）。
- **长选项（Long Option）**：双短横线 + 完整英文词组，例如 `--all`、`--help`、`--giveflag`，语义一目了然，不容易误解。

在第 1 关中，靶场给出了目标程序 `/challenge/challenge` 的模拟文档：

> *Welcome to the documentation for `/challenge/challenge`! To properly run this program, you will need to pass it the argument of `--giveflag`. Good luck!*
> （欢迎阅读 `/challenge/challenge` 的文档！要正确运行此程序，你需要向它传递参数 `--giveflag`。祝你好运！）

于是你只需要在启动关卡后的终端里，严格照着文档传入 `--giveflag`（注意是**两个短横线 `--`**，并且程序路径与参数之间有空格）：

```bash
# 调用 /challenge/challenge，并按照文档要求传入长选项 --giveflag
/challenge/challenge --giveflag
```

典型终端输出：

```text
hacker@dojo:~$ /challenge/challenge --giveflag
pwn.college{...}
```

### 2.2 “参数的参数”：`Learning Complex Usage`

- **对应关卡**：第 2 关 `Learning Complex Usage`

并非所有命令都像 `ls -a` 或 `--giveflag` 这样只需要拨动一个布尔开关。现实中的命令复杂度形成了一条光谱：
- 最简单的一端是 `cd /tmp`、`pwd` 这类直接收一个目标或不收参数的命令；
- 最复杂的一端是 `sed`、`awk` 这类甚至把一整段领域专用编程语言作为参数传进去的文本处理大师；
- 而介于两者之间、日常出镜率最高的一类，就是官方所说的 **“arguments to their arguments”（给参数再传参数，专业上称为 Option Argument / 带值选项）**。

其实你在上一课就已经见过它了——`find / -name flag`：
- `-name` 是传给 `find` 的**选项**；
- 紧跟在 `-name` 后面的 `flag`，则是专门传给 `-name` 这个选项的**选项参数（Option Argument）**，告诉它“到底要按什么名字去搜”。

来看看第 2 关官方为 `/challenge/challenge` 提供的模拟文档：

> *Welcome to the documentation for `/challenge/challenge`!*
> *This program prints arbitrary files to the terminal when given the `--printfile` argument.*
> *The argument to `--printfile` is the path of the file to read.*
> *For example, `/challenge/challenge --printfile /etc/hostname` will print the container's hostname!*

把这段英文拆解成可执行逻辑，非常清晰：
1. `--printfile` 选项让程序具备“读取并打印任意文件”的能力；
2. 紧跟在 `--printfile` 后面的参数，是要读取的文件路径；
3. 还记得上一课学到的 **pwn.college 黄金常识** 吗？在几乎所有 pwn.college 关卡中，真正的 flag 文件就存放在根目录下的 **`/flag`**！普通用户虽然无权直接 `cat /flag`，但特权挑战程序 `/challenge/challenge` 可以替我们读出它。

先验证文档里的示例，再把文件路径换成 `/flag` 即可过关：

```bash
# 1. 按照文档示例测试，确认 --printfile 的工作方式（打印容器主机名）
/challenge/challenge --printfile /etc/hostname

# 2. 将 --printfile 的参数换成真正的 flag 路径 /flag
/challenge/challenge --printfile /flag
```

典型终端输出：

```text
hacker@dojo:~$ /challenge/challenge --printfile /etc/hostname
man~learning-complex-usage
hacker@dojo:~$ /challenge/challenge --printfile /flag
pwn.college{...}
```

> [!TIP]
> **逆向视角衔接：命令行参数就是你解剖陌生二进制程序的“第一张地图”**
> 以后进入 C 语言与二进制逆向阶段，你会发现所有 Linux 程序启动时都在 `main(int argc, char *argv[])` 中接收命令行参数：其中 `argc` 是参数个数，`argv[0]` 是程序路径，而 `argv[1]`、`argv[2]`... 就是你敲在后面的 `--giveflag`、`--printfile` 和 `/flag`！很多程序还会调用标准库函数 `getopt()` / `getopt_long()` 来解析它们。因此，在逆向一个**没有文档的黑盒程序**时，逆向工程师经常先用 `strings` 提取出程序里的 `--xxx` 选项字符串，再在反编译器（Ghidra / IDA）里顺着这些字符串的交叉引用直接跳到对应的核心功能分支——这就是“把二进制本身当文档读”的思维起点！

---

## 三、精读 Linux 手册页：`man` 命令与标准结构拆解

前两关里，文档是关卡页面直接喂到你嘴边的。可现实中你登录一台 Linux 服务器，没人会在网页上写好一段小作文告诉你怎么用命令——你必须学会自己调出 Linux 内置的百科全书：**`man`（manual，手册）**。

### 3.1 `man` 命令与手册数据库：`Reading Manuals`

- **对应关卡**：第 3 关 `Reading Manuals`

`man` 是英文 **manual** 的缩写，基本用法非常直观：`man <你想查阅的命令或概念名>`。

Linux 系统中所有的手册页都集中存放在系统的手册数据库目录（通常是 **`/usr/share/man`**，按章节分子目录 `man1`、`man2`、`man3` ... 存放经过 gzip 压缩的排版源文件）。当你运行 `man yes` 时，`man` 会自动去数据库里找到对应条目、实时排版渲染，并交给分页器（Pager）全屏展示给你看。

来看官方给出的经典例子 `man yes`（`yes` 真的是一个真实存在的 GNU 核心命令，会不断重复输出指定字符串或 `y`，常用于自动化脚本里给需要确认的交互程序持续喂 `y`）：

```bash
# 打开 yes 命令的系统手册页
man yes
```

下面是用 ASCII 标注拆解后的 `man yes` 标准结构解剖图——**几乎全宇宙所有 Linux 手册页都遵循这套一模一样的骨架**：

```text
┌──────────────────────────────────────────────────────────────────────┐
│ YES(1)                     User Commands                      YES(1) │ ◄── [页眉 Header]
│   ▲  ▲                           ▲                                   │     命令名(章节号) + 分类
│   │  └─ 章节编号：1 = 用户可执行命令                                  │
│   └──── 条目名称                                                      │
├──────────────────────────────────────────────────────────────────────┤
│ NAME                                                                 │ ◄── [1. NAME 名称与一句话简介]
│        yes - output a string repeatedly until killed                 │     man -k / apropos 就是搜这一行！
│                                                                      │
│ SYNOPSIS                                                             │ ◄── [2. SYNOPSIS 语法概要]
│        yes [STRING]...                                               │     每一行代表一种合法的调用形式
│        yes OPTION                                                    │
│                                                                      │
│ DESCRIPTION                                                          │ ◄── [3. DESCRIPTION 详细说明与选项列表]
│        Repeatedly output a line with all specified STRING(s), or 'y'.│
│                                                                      │
│        --help display this help and exit                             │
│        --version                                                     │
│               output version information and exit                    │
│                                                                      │
│ AUTHOR / REPORTING BUGS / COPYRIGHT                                  │ ◄── [作者、缺陷反馈与开源协议]
│        ...                                                           │
│                                                                      │
│ SEE ALSO                                                             │ ◄── [4. SEE ALSO 延伸阅读]
│        Full documentation <https://www.gnu.org/software/coreutils/yes>│    列出相关联的其他手册页与文档
├──────────────────────────────────────────────────────────────────────┤
│ GNU coreutils 8.32         February 2022                      YES(1) │ ◄── [页脚 Footer：软件包版本与日期]
└──────────────────────────────────────────────────────────────────────┘
```

### 3.2 一眼读懂 `SYNOPSIS`（语法概要）的通用密码

很多零基础学习者打开 `man` 页最怕看到 `SYNOPSIS` 里满屏的方括号 `[]`、竖线 `|` 和省略号 `...`。其实它只有 **5 条极其简单的元语法规则**：

| 符号写法 | 含义说明 | 实例与解读 |
| :--- | :--- | :--- |
| **`普通粗体/字面词`** | 必须按字面原样敲出的命令名或固定开关 | `yes`、`--help` |
| **`全大写 / 尖括号占位符`** | 需要替换为你自己的实际内容（通常为必填项） | `COMMAND MANDATORY_ARG` → 必须传入 1 个参数，不传会报错 |
| **`[方括号内容]`** | **可选项（Optional）**：可以不写，也可以写 | `yes [STRING]` → 既可以直接敲 `yes`，也可以敲 `yes hello` |
| **`...`（三个点）** | **可重复多项（Multiple）**：前面那一项可以连续传 1 个或多个 | `yes [STRING]...` → 可传 0 个、1 个或多个字符串；`cat FILE...` → 至少传 1 个或多个文件 |
| **`A \| B`（竖线）** | **互斥选择（Either/Or）**：在多个选项中选一个 | `[-L \| -P]` → 只能选 `-L` 或 `-P` 之一 |

用官方给的两条标准范式再检验一下，是不是瞬间通透了？
- `COMMAND [OPTIONAL_ARGUMENT] SINGLE_MANDATORY_ARGUMENT`：可选参数可省略，末尾那个必填参数必须传 1 个。
- `COMMAND [OPTIONAL_ARGUMENT] MULTIPLE_ARGUMENTS...`：末尾可以传 1 个或多个同类参数（例如 `rm -f file1 file2 file3`）。

### 3.3 手册页的 9 大经典章节（Man Sections）

你可能注意到了页眉上的 **`YES(1)`**——括号里的数字 `1` 绝不是装饰，它代表**手册章节编号（Section Number）**。Linux 的手册数据库把全系统的技术文档按层次分成 9 大卷：

| 章节号 | 涵盖范围 | 典型条目示例 | 对逆向工程的重要性 |
| :---: | :--- | :--- | :--- |
| **1** | 用户可执行程序与 Shell 命令 | `ls(1)`、`grep(1)`、`gdb(1)`、`objdump(1)` | ★★★★★ 每天必查 |
| **2** | **Linux 内核系统调用（System Calls）** | `open(2)`、`read(2)`、`write(2)`、`execve(2)`、`mmap(2)` | ★★★★★ 漏洞利用与底层逆向核心 |
| **3** | **C 标准库函数（Library Calls）** | `printf(3)`、`malloc(3)`、`fgets(3)`、`strcpy(3)` | ★★★★★ 阅读反编译 C 代码必备 |
| **4** | 特殊文件（通常在 `/dev` 下） | `null(4)`、`random(4)`、`urandom(4)` | ★★★ 理解 `/dev/null` 与随机数设备 |
| **5** | **文件格式与系统配置规范** | `passwd(5)`、`elf(5)`、`crontab(5)` | ★★★★ 直接查阅 ELF 文件格式与配置结构 |
| **6** | 命令行游戏 | `fortune(6)` | ★ 了解即可 |
| **7** | 杂项、协议、宏与概念总览 | `ascii(7)`、`signal(7)`、`regex(7)`、`syscalls(7)` | ★★★★ 查 ASCII 码表与信号列表神器 |
| **8** | 系统管理员专用命令（通常需 root） | `mount(8)`、`iptables(8)`、`useradd(8)` | ★★★ 系统运维与提权分析 |
| **9** | Linux 内核内部例程（非标准） | 内核驱动 API 文档 | ★★ 内核逆向与驱动开发阶段使用 |

当同一个名字同时出现在多个章节时（例如 `passwd` 既是“修改密码的命令” `passwd(1)`，又是“系统账户配置文件格式” `/etc/passwd` 对应的 `passwd(5)`），`man` 默认只打开编号最靠前的那一章。如果你想显式指定章节，只需要把章节号写在命令名**前面**：

```bash
# 1. 先用 man -f（或 whatis）看看 passwd 一共存在于哪些章节
man -f passwd

# 2. 默认打开第 1 章（改密码命令的用法）
man 1 passwd

# 3. 显式指定打开第 5 章（查看 /etc/passwd 文件的每一列字段格式说明）
man 5 passwd
```

典型终端输出（第 1 条命令）：

```text
hacker@dojo:~$ man -f passwd
passwd (1)           - change user password
passwd (1ssl)        - OpenSSL application commands
passwd (5)           - the password file
```

> [!NOTE]
> 如果你在自己的 Ubuntu / Debian 虚拟机里敲 `man 2 open` 或 `man 3 printf` 时提示 `No manual entry`，并不是命令写错了，而是默认最小化系统没有安装开发文档包。只需执行一次 `sudo apt update && sudo apt install -y manpages-dev manpages-posix-dev`，就能把全部 Section 2（系统调用）与 Section 3（C 库函数）离线权威手册装齐！

### 3.4 第 3 关 `Reading Manuals` 通关步骤

在 `Reading Manuals` 关卡中，靶场已经提前为 `/challenge/challenge` 在系统数据库里安装了一份名为 `challenge` 的专属手册页。通关流程非常清晰：

```bash
# 1. 打开 challenge 的手册页
man challenge

# 2. 在手册界面中，用方向键 ↑ / ↓ 或 PgUp / PgDn 上下浏览 DESCRIPTION 部分，
#    记下要求传给 /challenge/challenge 的目标选项（例如某个 --xxx 参数）
# 3. 按键盘上的 q 键退出手册阅读器，回到 Shell 提示符

# 4. 将刚刚从手册里读到的选项传给 /challenge/challenge（此处用 <OPTION> 占位，请替换为实际查到的选项）
/challenge/challenge <OPTION>
```

> [!TIP]
> **逆向视角衔接：把 `man 2`、`man 3` 和 `man 5 elf` 当成你免费的离线“逆向圣经”**
> 到了后续的二进制逆向实战阶段，当你用 Ghidra 或 IDA 把一个 Linux ELF 程序反编译成伪 C 代码时，满眼都是 `mprotect(addr, len, 7)`、`fgets(buf, 0x40, stdin)`、`strncmp(s1, s2, 16)`、`ptrace(PTRACE_TRACEME, ...)`。这时候根本不需要打开浏览器搜来搜去：
> - 终端敲 **`man 2 ptrace`**，就能看到反调试经典手段 `PTRACE_TRACEME` 的精确语义与返回值；
> - 终端敲 **`man 3 fgets`**，立刻确认它是否会在末尾自动补 `\0`、是否保留换行符 `\n`；
> - 终端敲 **`man 5 elf`**，直接查阅 ELF64 文件头（`Elf64_Ehdr`）与节头表的每一个结构体字段定义；
> - 终端敲 **`man 7 ascii`**，甚至不用上网就能在终端里直接拉出一张完整的十六进制/十进制/字符 ASCII 对照表！

---

## 四、在手册海洋里精准检索：页内搜索 `/` 与全库搜索 `man -k`

学会打开 `man` 只是第一步。现实中的两个痛点很快就会找上门来：
1. 某些大块头工具的手册页长达几千行（比如 `man bash` 足足有四五千行！），用方向键一行行往下翻手都要按断；
2. 有些时候你根本不知道命令或手册页叫什么名字，只知道它跟某个关键词有关。

第 4 关和第 5 关正是针对这两个真实痛点设计的。

### 4.1 页内交互检索：`Searching Manuals`

- **对应关卡**：第 4 关 `Searching Manuals`

前面提到，`man` 渲染完手册内容后，默认会交给 **`less`** 这个分页器程序来展示。`less` 的操作逻辑借鉴了经典编辑器 `vi` / `vim`，学会下面这 **8 个高频按键**，你不仅能飞速查 `man` 页，以后看超大日志文件、反汇编文本也同样行云流水：

| 按键 | 功能说明 | 实战场景 |
| :---: | :--- | :--- |
| **`↑` / `↓`** 或 **`k` / `j`** | 向上 / 向下滚动一行 | 精细逐行阅读 |
| **`Space`**（空格） / **`PgDn`** | 向下翻一整屏 | 快速略读 |
| **`b`** / **`PgUp`** | 向上翻一整屏 | 回看上一页内容 |
| **`g`** / **`G`** | 一键跳到手册最开头 / 最末尾 | 快速跳到 `SYNOPSIS` 或 `SEE ALSO` |
| **`/关键词` + 回车** | **向下搜索**匹配该关键词的位置（支持正则表达式） | 核心操作！如输入 `/flag` 回车 |
| **`?关键词` + 回车** | **向上搜索**匹配该关键词的位置 | 从文档底部往回搜 |
| **`n`** / **`N`** | 跳到**下一个**（next） / **上一个**（previous）匹配结果 | 第一个命中不是目标时连按 `n` 跳转 |
| **`q`** | 立刻**退出**（quit）手册页面，返回终端 | 看完文档随时退回敲命令 |

在第 4 关 `Searching Manuals` 中，关卡故意把 `man challenge` 做得非常长（塞入大量干扰选项和文字），让你亲身体会“靠肉眼翻页有多痛苦，靠 `/` 搜索有多爽”。正确打法是：

```bash
# 1. 打开超长的 challenge 手册页
man challenge

# 2. 不要傻傻按方向键翻页！直接按下斜杠键 /，在左下角输入关键词并回车：
#    /flag
#    （或者根据关卡提示搜索特定关键字，如 /challenge 或 /secret）
# 3. 如果第一处高亮不是真正要找的选项，按小写 n 跳到下一处，按大写 N 跳回上一处
# 4. 找到正确参数（以及可能附带的说明值）后，按 q 退出手册

# 5. 按手册要求运行程序领取 flag
/challenge/challenge <查到的选项与参数>
```

> [!NOTE]
> 在 `less` 分页器里搜索默认**区分大小写**（除非你在搜索前输入 `-i` 切换为忽略大小写，或先按 `h` 查看 `less` 内置按键帮助）。如果不确定文档里写的是 `Flag` 还是 `flag`，可以尝试搜词根或全小写，再观察高亮位置。

### 4.2 跨手册关键词反查：`Searching For Manuals`

- **对应关卡**：第 5 关 `Searching For Manuals`

如果说第 4 关解决的是“**我知道手册叫 `challenge`，但里面字太多**”，那么第 5 关解决的就是更棘手的问题：“**系统里有上千本手册，我连目标手册叫什么名字都不知道！**”

在 `Searching For Manuals` 关卡中，靶场为 `/challenge/challenge` 创建了一个**随机命名的手册页**（名字是一串你猜不到的随机字母），并且你直接运行 `man challenge` 是找不到的。这时就需要动用 `man` 的关键词搜索模式——**`man -k`**（`-k` 代表 **k**eyword，它在底层等价于独立命令 **`apropos`**）。

让我们先在自己终端上直观感受一下 `man -k`（和它的好兄弟 `man -f` / `man -K`）的区别：

```bash
# 1. man -k <关键词>（等价于 apropos <关键词>）
#    在所有手册页的“名称 + NAME 简介行”中模糊搜索关键词，速度极快！
man -k "repeatedly"

# 2. man -f <精确条目名>（等价于 whatis <条目名>）
#    精确列出某个名字在所有手册章节中的一句话简介
man -f yes

# 3. man -K <关键词>（注意是大写 K！）
#    在所有手册页的“完整正文”里逐页全文搜索（耗时较长，仅在 man -k 找不到时作为备选）
#    man -K "some_very_specific_phrase"
```

前两条命令的真实终端输出：

```text
hacker@dojo:~$ man -k "repeatedly"
yes (1)              - output a string repeatedly until killed
hacker@dojo:~$ man -f yes
yes (1)              - output a string repeatedly until killed
```

回看第 5 关 `Searching For Manuals` 的完整通关思路，简直如抽丝剥茧一般优雅：

```bash
# 第 1 步：如果不记得 man 自己有哪些搜索选项，甚至可以“用魔法打败魔法”——先查 man 自己的手册！
man man

# 第 2 步：在全系统的手册数据库中，搜索简介里包含 challenge（或 flag）的条目
man -k challenge

# 假设输出中出现了一条随机名字的条目，例如（具体名字每次启动关卡都会随机生成）：
# xkcdrandomname (1)   - print the flag! (或关联 /challenge/challenge 的描述)

# 第 3 步：用刚搜出来的那个随机名字打开它的专属手册页！
man xkcdrandomname

# 第 4 步：从手册里读出具体调用方式（必要时用 / 搜索），按 q 退出后运行 /challenge/challenge 拿 flag
/challenge/challenge <手册里给出的选项或参数>
```

> [!WARNING]
> **查阅手册的四大常见坑点与避坑指南**
> 1. **在 `man` 里狂按 `Ctrl + C` 退不出来！** 很多习惯用 `Ctrl + C` 中断命令的新手打开 `man` 后猛按 `Ctrl + C`，结果发现屏幕纹丝不动（因为 `less` 捕获了 `SIGINT` 信号）。记住：**退出 `man` / `less` 的唯一标准姿势是按小写字母 `q`**。
> 2. **忘了指定章节号，查错文档！** 当你以后写 C 程序或逆向分析时，如果直接敲 `man printf`，系统会默认打开 **Section 1（Shell 里的 `/usr/bin/printf` 命令）**，而不是 **Section 3（C 语言标准库函数 `printf()`）**；同样 `man kill` 默认打开命令而非系统调用 `kill(2)`。**凡是查系统调用或 C 库函数，养成显式带章节号的习惯：`man 2 open`、`man 3 printf`。**
> 3. **把 `man -k` 当成全文搜索！** `man -k`（`apropos`）为了毫秒级响应，**只检索每篇手册的标题名和 `NAME` 那一行简短描述**，不会去翻正文里的具体参数名。如果你知道某个词肯定在简介里，用 `man -k`；如果只出现在正文深处，才考虑 `man -K`。
> 4. **在受限容器或极简系统中，没有 `man` 页别死磕！** 并不是所有程序都会附带 `man` 手册（尤其是新写的工具、脚本、CTF 题程序和 Shell 内建命令）。当 `man xxx` 提示 `No manual entry for xxx` 时，立刻按前面流程图切到下一节的 `--help` 或 `help`！

---

## 五、没有 `man` 页怎么办？`--help` 选项与 Shell 内建命令 `help`

前面三关把 `man` 用到了极致，但最后两关（第 6 关与第 7 关）会立刻打破一个常见误区——**千万别以为 `man` 就是 Linux 里查帮助的唯一入口！** 有两类极其常见的情况，直接敲 `man` 是会碰壁的：
1. 独立程序压根没编写安装 `man` 页；
2. 这个命令根本不是磁盘上的独立程序，而是 **Shell 内建命令（Builtin）**。

### 5.1 程序自带的行内帮助：`Helpful Programs`

- **对应关卡**：第 6 关 `Helpful Programs`

撰写一份符合 groff 排版规范并注册到 `/usr/share/man` 的手册页需要额外维护成本。因此，在 Linux 与开源工具圈里形成了一条几乎人人遵守的黄金惯例：**即便没有 `man` 页，绝大多数命令行程序自身都会内置一个“打印简明用法”的开关，最标准的是 `--help`，其次是 `-h`。**

其实，就算某个命令同时拥有 `man` 页（比如 `yes`、`ls`、`grep`、`strings`），你在实战中往往也更喜欢先敲一次 `--help`——因为它直接在当前终端打印一屏最精华的选项速查表，既不切换全屏也不遮挡上下文，扫一眼就能立刻继续敲命令！

以真实系统上的 `yes --help` 为例：

```bash
# 直接向程序本身请求内置帮助信息
yes --help
```

真实终端输出：

```text
Usage: yes [STRING]...
  or:  yes OPTION
Repeatedly output a line with all specified STRING(s), or 'y'.

      --help        display this help and exit
      --version     output version information and exit

GNU coreutils online help: <https://www.gnu.org/software/coreutils/>
Report any translation bugs to <https://translationproject.org/team/>
Full documentation <https://www.gnu.org/software/coreutils/yes>
or available locally via: info '(coreutils) yes invocation'
```

当你遇到一个陌生的独立程序（尤其是没有 `man` 页的第三方工具或自定义脚本）时，推荐按以下顺序试探它的内置帮助：

```bash
# 1. 最标准的 GNU 长选项（90% 的 Linux 工具都支持）
/path/to/program --help

# 2. 短选项形式（许多轻量 CLI、Python argparse 脚本、BusyBox 工具支持）
/path/to/program -h

# 3. 少数工具采用子命令形式（如 git help、docker help）或 -? 形式
/path/to/program help
```

回到第 6 关 `Helpful Programs`：这一关里的 `/challenge/challenge` 并没有对应的 `man` 页，但程序自身实现了帮助选项。你只需要直接向它询问用法：

```bash
# 1. 运行程序并传入 --help（或 -h）查看它自报家门的用法说明
/challenge/challenge --help

# 2. 根据终端打印出的帮助文本，找到获取 flag 所需的具体选项与参数值并执行
/challenge/challenge <根据 --help 查到的参数>
```

> [!NOTE]
> 如果 `--help` 输出的内容太长超出了屏幕高度，你也可以顺手用管道把它喂给 `less`（例如 `grep --help | less`），这样就能像看 `man` 页一样用 `/` 搜索和上下翻页了！（关于管道符 `|` 的底层原理，我们会在后续模块 [09 靶场模块 6：Practicing Piping](./09-dojo-practicing-piping.md) 中深入拆解。）

### 5.2 外部程序 vs Shell 内建命令：`Help for Builtins`

- **对应关卡**：第 7 关 `Help for Builtins`

这是整个模块里**最容易被新手忽略、但对理解 Linux Shell 运作原理至关重要**的一课。

先来思考一个绝妙的小问题：你在终端里天天敲 `ls` 和 `cd`，它们看起来长得一模一样，但底层身份却截然不同——
- **`ls`** 是一个躺在硬盘 `/usr/bin/ls` 里的独立 ELF 可执行文件（**External Command，外部命令**）。当你敲 `ls` 时，Bash 会创建一个子进程去运行 `/usr/bin/ls`，跑完子进程销毁，控制权回到 Bash。
- **`cd`** 却是直接写死在 Bash 解释器源代码里的内置函数（**Shell Builtin，Shell 内建命令**）！**为什么 `cd` 绝对不能做成外部程序？** 因为在操作系统中，子进程无法修改父进程的工作目录——如果 `cd` 启动一个子进程去切换目录，子进程一退出，你所在的 Bash 工作目录纹丝不动！所以像 `cd`、`pwd`、`export`、`alias`、`exit`、`history`、`help` 这些必须直接改变 Shell 自身状态的命令，全都由 Shell 亲自内建实现。

如何一眼看穿任意一个命令究竟是“外部程序”还是“Shell 内建命令”？记住这把照妖镜命令——**`type`**！

```bash
# 使用 type 一次性鉴定 cd、ls、man、help 四个命令的真实身份
type cd ls man help
```

真实终端输出：

```text
cd is a shell builtin
ls is /usr/bin/ls
man is /usr/bin/man
help is a shell builtin
```

对比一下两种命令的底层差异与文档查阅方式：

```mermaid
flowchart LR
    CMD["你在 Bash 里输入一个命令"] --> T["使用 type 命令名 鉴别身份"]
    T -->|"外部程序 (如 /usr/bin/ls)"| EXT["磁盘上的独立二进制文件"]
    T -->|"内建命令 (如 cd / help / challenge)"| BLT["直接内置于当前 Shell 进程中"]

    EXT --> D1["查阅方式：man 命令名 或 命令名 --help"]
    BLT --> D2["查阅方式：help 命令名（不带参数直接敲 help 看完整列表）"]
```

正因为内建命令不是磁盘上各自独立的二进制文件，它们通常**没有单独的 `man` 页面**（即使你敲 `man cd`，很多系统要么直接报 `No manual entry for cd`，要么弹出一篇包罗万象的 `BUILTIN(1)` 通用页而不讲 Bash 具体细节）。

在 Bash 中，查阅所有内建命令的正统工具就是同样作为内建命令存在的 **`help`**：

```bash
# 1. 不带参数运行 help：列出当前 Bash 支持的所有内建命令总览
help

# 2. 查看某个具体内建命令（例如 cd）的详细语法与说明
help cd

# 3. 实用小选项：-d（short description）只看一句话简介，-s（synopsis）只看语法格式
help -s cd
```

真实终端输出节选：

```text
hacker@dojo:~$ help cd
cd: cd [-L|[-P [-e]] [-@]] [dir]
    Change the shell working directory.

    Change the current directory to DIR.  The default DIR is the value of the
    HOME shell variable. If DIR is "-", it is converted to $OLDPWD.
    ...
hacker@dojo:~$ help -s cd
cd: cd [-L|[-P [-e]] [-@]] [dir]
```

#### 第 7 关 `Help for Builtins` 通关步骤

在最后一关 `Help for Builtins` 中，pwn.college 的设计非常巧妙：这一关的 `challenge` 不再只是磁盘上普通的外部命令，而是被直接加载成了当前 Bash 环境里的一个 **Shell 内建命令**！因此你既不需要找 `man` 页，也不需要敲 `/challenge/challenge`，而是直接用 `help` 来向 Bash 询问它的用法：

```bash
# 第 1 步（可选验证）：用 type 确认 challenge 的身份确实是 shell builtin，或直接运行 help 浏览内建列表
type challenge
help

# 第 2 步：用 help 查看 challenge 内建命令的详细帮助说明，从中找到它要求的秘密参数/用法
help challenge

# 第 3 步：直接以 Shell 内建命令的方式调用 challenge，并传入你在 help 输出里看到的秘密参数
challenge <从 help challenge 读到的秘密参数>
```

（注：部分关卡中内建命令的秘密参数或口令每次启动可能略有不同，请严格以你终端里 `help challenge` 实时输出的内容为准。）

> [!TIP]
> **逆向视角衔接：工具链速查与“同名命令陷阱”排雷**
> 1. **逆向四大金刚随手查 `--help`**：进入二进制逆向阶段后，你会高频使用 `file`、`strings`、`readelf`、`objdump`、`nm`、`gdb` 六大命令行工具。没人能第一天就背下 `objdump -d -M intel`（以 Intel 语法反汇编）、`readelf -h -S -s`（查看 ELF 头/节表/符号表）、`strings -n 8 -t x`（提取长度≥8 的字符串并显示十六进制偏移）。随时用 `--help` 或 `man` 现查现用，能让你少走无数弯路。
> 2. **警惕 Builtin 与外部同名程序的细微差异**：在 Linux 上，`echo`、`printf`、`kill`、`pwd`、`[` 等命令**同时**既是 Bash 内建命令，又在 `/usr/bin/` 下存在同名外部程序！比如在写漏洞利用辅助 Bash 脚本时，内建 `echo` 默认不解析 `\x41`，必须加 `-e`，而不同 Shell（`sh`/`dash` vs `bash`）的内建 `echo` 行为完全不同——用 `type -a echo` 就能看到全部同名版本并规避脚本暗坑！

---

## 六、pwn.college 在线实战指南与本地模拟演练沙盒

### 6.1 官方 7 关通关速查总表

现在就打开 [pwn.college Digesting Documentation 模块](https://pwn.college/linux-luminarium/man/)，亲手把这 7 关全部打通吧！下面是全部关卡的核心思路速查（不涉及任何剧透的随机值，所有具体选项名与密钥请以你亲自查到的文档为准）：

| 关卡序号 | 关卡名称 | 核心技能 | 关键操作命令骨架 |
| :---: | :--- | :--- | :--- |
| 1 | `Learning From Documentation` | 读懂基础选项文档 | `/challenge/challenge --giveflag` |
| 2 | `Learning Complex Usage` | 传“参数的参数”（带值选项） | `/challenge/challenge --printfile /flag` |
| 3 | `Reading Manuals` | 用 `man` 翻阅手册并用 `q` 退出 | `man challenge` → 记下参数 → `/challenge/challenge <参数>` |
| 4 | `Searching Manuals` | 在长 `man` 页中交互搜索 | `man challenge` → 按 `/` 输入关键词回车 → `n`/`N` 跳转 → `q` 退出 |
| 5 | `Searching For Manuals` | 未知手册名时全库反查 | `man -k challenge` → 找到随机手册名 → `man <随机名>` |
| 6 | `Helpful Programs` | 无 `man` 页时查程序内置帮助 | `/challenge/challenge --help` → 按说明传参执行 |
| 7 | `Help for Builtins` | 用 `help` 查 Shell 内建命令 | `help challenge` → 直接运行 `challenge <秘密参数>` |

### 6.2 本地一键模拟沙盒脚本（可直接在你的 Linux / WSL2 中复现）

如果你想在自己的本地 Linux 终端里同时演练 **`--help`、带参选项 `--printfile`、用 `man -l` 渲染自定义手册页并用 `/` 搜索，以及 `type` + `help` 鉴别内建命令**，可以运行下面这段完全隔离在 `/tmp/luminarium_mod4` 下的实操搭建脚本：

```bash
#!/usr/bin/env bash
# setup_mod4_lab.sh：在 /tmp/luminarium_mod4 搭建模块 4 文档查阅本地演练场
set -euo pipefail

LAB="/tmp/luminarium_mod4"

# 1. 清理旧实验目录并重新创建（严格限定在 /tmp 下）
rm -rf "$LAB"
mkdir -p "$LAB"

# 2. 生成一个模拟 flag 文件，供 --printfile 读取测试
echo "pwn.college{local_mod4_printfile_ok}" > "$LAB/mock_flag.txt"

# 3. 创建一个模拟的挑战可执行脚本，支持 --help、--giveflag、--printfile <PATH>
cat << 'EOF' > "$LAB/mock_challenge.sh"
#!/usr/bin/env bash
case "${1:-}" in
  --help|-h)
    echo "Usage: $0 [OPTION]"
    echo "  --help              显示此帮助信息并退出"
    echo "  --giveflag          直接输出本地演练模拟 flag"
    echo "  --printfile <PATH>  打印指定路径文件的内容"
    ;;
  --giveflag)
    echo "pwn.college{local_mod4_giveflag_ok}"
    ;;
  --printfile)
    if [ -z "${2:-}" ]; then
      echo "Error: --printfile 需要跟一个文件路径参数！" >&2
      exit 1
    fi
    cat "$2"
    ;;
  *)
    echo "未知参数！提示：请先尝试使用 --help 查看本程序的使用说明。" >&2
    exit 1
    ;;
esac
EOF
chmod +x "$LAB/mock_challenge.sh"

# 4. 生成一份标准 troff/groff 格式的本地手册文件，可用 man -l 直接交互式打开
cat << 'EOF' > "$LAB/mock_challenge.1"
.TH MOCK_CHALLENGE 1 "2026-12" "Luminarium Lab" "User Commands"
.SH NAME
mock_challenge \- local documentation practice program
.SH SYNOPSIS
.B mock_challenge
[\-\-help | \-\-giveflag | \-\-printfile FILE]
.SH DESCRIPTION
A local simulation tool for practicing man page navigation and searching.
.TP
.B \-\-giveflag
Print the simulated flag directly.
.TP
.B \-\-printfile FILE
Read and print the contents of FILE.
.SH SEE ALSO
.BR man (1),
.BR apropos (1)
EOF

echo "模块 4 本地演练场已就绪！目录：$LAB"
```

运行脚本并依次动手演练本课全部核心技巧：

```bash
# 1. 搭建本地演练场
bash setup_mod4_lab.sh

# 2. 练习“Helpful Programs”：用 --help 查看未知脚本用法
/tmp/luminarium_mod4/mock_challenge.sh --help

# 3. 练习“Learning From Documentation”与“Learning Complex Usage”
/tmp/luminarium_mod4/mock_challenge.sh --giveflag
/tmp/luminarium_mod4/mock_challenge.sh --printfile /tmp/luminarium_mod4/mock_flag.txt

# 4. 练习“Reading & Searching Manuals”：用 man -l 打开本地手册文件
#    打开后试试按 /printfile 回车搜索，按 n 跳转，最后按 q 退出！
man -l /tmp/luminarium_mod4/mock_challenge.1

# 5. 练习“Searching For Manuals”与“Help for Builtins”
man -k "repeatedly"
type cd ls help
help -s cd

# 6. 演练结束后，清理临时目录
rm -rf /tmp/luminarium_mod4
```

上述步骤 2、3、5 的典型终端验证输出如下：

```text
Usage: /tmp/luminarium_mod4/mock_challenge.sh [OPTION]
  --help              显示此帮助信息并退出
  --giveflag          直接输出本地演练模拟 flag
  --printfile <PATH>  打印指定路径文件的内容

pwn.college{local_mod4_giveflag_ok}
pwn.college{local_mod4_printfile_ok}

yes (1)              - output a string repeatedly until killed
cd is a shell builtin
ls is /usr/bin/ls
help is a shell builtin
cd: cd [-L|[-P [-e]] [-@]] [dir]
```

而执行步骤 4 的 `man -l /tmp/luminarium_mod4/mock_challenge.1` 后，你会在分页器里看到被 `man` 完美排版的标准手册页面：

```text
MOCK_CHALLENGE(1)                User Commands               MOCK_CHALLENGE(1)

NAME
       mock_challenge - local documentation practice program

SYNOPSIS
       mock_challenge [--help | --giveflag | --printfile FILE]

DESCRIPTION
       A  local simulation tool for practicing man page navigation and search-
       ing.

       --giveflag
              Print the simulated flag directly.

       --printfile FILE
              Read and print the contents of FILE.

SEE ALSO
       man(1), apropos(1)

Luminarium Lab                      2026-12                  MOCK_CHALLENGE(1)
```

---

## 课后动手小练习

### 练习 1：破译真实的 `SYNOPSIS` 语法模板
下面是 `grep --help` 开头打印出的真实调用概要（Synopsis）：

```text
Usage: grep [OPTION]... PATTERNS [FILE]...
```

请结合本节学到的 `SYNOPSIS` 元语法规则，判断以下 4 条命令调用中，哪些符合该语法（合法）、哪些不符合（会报错），并说明理由：
1. `grep "pwn.college"`
2. `grep -i -n "flag" file1.txt file2.txt`
3. `grep -i`
4. `grep "secret" /etc/hostname`

<details>
<summary>点击查看参考答案与解析</summary>

先拆解模板 `grep [OPTION]... PATTERNS [FILE]...`：
- `[OPTION]...`：方括号 + 省略号 → 选项是**可选的**，可以传 `0` 个、`1` 个或多个（如 `-i -n`）。
- `PATTERNS`：无方括号 → 搜索模式是**必填的**，必须提供。
- `[FILE]...`：方括号 + 省略号 → 文件路径是**可选的**，可以传 `0` 个（此时从标准输入 `stdin` 读取）、`1` 个或多个文件。

据此判断 4 条命令：
1. **`grep "pwn.college"` → 合法**：省略了可选的 `OPTION` 和 `FILE`，提供了必填的 `PATTERNS`；运行后它会等待从键盘标准输入（或管道）读取文本进行匹配（按 `Ctrl + D` 结束）。
2. **`grep -i -n "flag" file1.txt file2.txt` → 合法**：传了 2 个 `OPTION`、1 个必填 `PATTERNS` 和 2 个 `FILE`，完美符合 `...` 可重复规则。
3. **`grep -i` → 非法（报错）**：只给了选项 `-i`，缺少了必填的 `PATTERNS`，`grep` 会直接打印 `Usage` 提示并退出。
4. **`grep "secret" /etc/hostname` → 合法**：省略了可选的 `OPTION`，提供了必填的 `PATTERNS` 与 1 个 `FILE`。

</details>

### 练习 2：查帮助排障诊断——遇到这 3 种尴尬场景该敲什么命令？
假设你正在一台陌生 Linux 机器上做分析，接连遇到了下面 3 个文档查阅难题，请分别给出最精准、一步到位的解决命令：
1. 你想查一下 Bash 的 `export` 命令怎么用，敲了 `man export`，终端却冷冰冰地回复 `No manual entry for export`。
2. 你正在阅读一份反编译后的 C 代码，想确认 `/etc/passwd` 配置文件里用冒号分隔的 7 个字段分别代表什么含义，但敲了 `man passwd` 后打开的全是如何修改用户密码的命令用法。
3. 你手里有一个刚编译出来的陌生工具 `./my_analyzer`，敲 `man my_analyzer` 查不到手册，想快速知道它支持哪些命令行参数。

<details>
<summary>点击查看参考答案与解析</summary>

1. **排查 `export`（Shell Builtin）**：
   先用 `type export` 验证会发现 `export is a shell builtin`。因此应使用 Bash 的内建帮助命令：
   ```bash
   help export
   ```
2. **查阅 `/etc/passwd` 文件格式（指定 Man Section）**：
   “文件格式与系统配置规范”位于手册第 **5** 章，而 `man passwd` 默认优先打开第 1 章（用户命令）。可以先用 `man -f passwd` 确认章节列表，然后显式指定章节号 `5`：
   ```bash
   man 5 passwd
   ```
3. **探测无 `man` 页的独立二进制工具（Inline Help）**：
   直接向程序本身传递标准帮助选项进行探测：
   ```bash
   ./my_analyzer --help
   # 如果不支持 --help，依次尝试：
   ./my_analyzer -h
   ```

</details>

### 练习 3：逆向热身实战——用“查文档技能”现场自学 `strings` 的高阶参数
`strings` 是二进制逆向最常用的工具之一，用来从可执行程序里提取肉眼可读的 ASCII/Unicode 字符串。假设你现在**完全不知道**它的选项，请只在你的 Linux 终端里使用今天学到的 `strings --help` 或 `man strings`（配合 `/` 搜索），查出并写下完成以下任务所需的**完整命令**：

> **任务**：对系统二进制文件 `/bin/ls` 执行 `strings`，要求：
> 1. 只提取长度**至少为 10 个字符**的可打印字符串（过滤掉大量无意义的短乱码）；
> 2. 在每条字符串前面，以**十六进制（base 16）**打印出它在文件内的偏移地址（offset）；
> 3. 再顺手结合上一课学过的 `grep`（用管道 `|` 先提前体验一下，或先单独看前几行），或者直接测试该 `strings` 命令是否能正常运行。

<details>
<summary>点击查看参考答案与解析</summary>

1. **查文档过程**：
   在终端运行 `strings --help`（或者 `man strings` 后输入 `/radix` 与 `/bytes` 搜索），可以看到这两条关键选项说明：
   - `-n <number>` / `--bytes=<number>`：只查找并打印至少包含 `<number>` 个可显示字符的序列（默认是 4）。
   - `-t {o,d,x}` / `--radix={o,d,x}`：以八进制（`o`）、十进制（`d`）或十六进制（`x`）打印字符串在文件中的偏移位置。

2. **最终构造出的完整可运行命令**：
   ```bash
   # 提取 /bin/ls 中长度至少为 10 的字符串，并在左侧以十六进制打印文件内偏移地址
   # 末尾加 | head -n 10 仅预览前 10 行，避免刷屏
   strings -n 10 -t x /bin/ls | head -n 10
   ```

3. **典型终端输出示例**（左侧十六进制数字即为该字符串在 ELF 文件中的精确偏移，不同发行版与 `coreutils` 版本的具体偏移略有差异，逆向时可直接拿去十六进制编辑器或反汇编工具里定位！）：
   ```text
       318 /lib64/ld-linux-x86-64.so.2
      1001 __libc_start_main
      1013 __cxa_finalize
      1022 __cxa_atexit
      1036 obstack_alloc_failed_handler
      ...
   ```

</details>

<!-- NEXT_STEP_NAV_START -->
---

> ⬅️ 上一课：[Comprehending Commands（掌握常用 Linux 命令）](./06-dojo-comprehending-commands.md) ｜ 📖 [本课目录](./README.md) ｜ ➡️ 下一课：[File Globbing（文件名通配展开与 Tab 补全）](./08-dojo-file-globbing.md)
