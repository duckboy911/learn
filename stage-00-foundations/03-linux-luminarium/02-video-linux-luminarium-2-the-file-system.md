# 视频课 2：Linux Luminarium - 2  The File System（Linux 文件系统）

> 📍 **当前位置**：[首页](../../README.md) › [🧭 通关向导](../../LEARNING-PATH.md) › [阶段 0](../README.md) › [0.3 Linux 命令行实操（Linux Luminarium）](./README.md) › 第 2 / 20 课

> | 项目 | 内容 |
> | :--- | :--- |
> | **所属阶段** | [阶段 0：通用打底——Python、计算机通识与 Linux](../README.md) |
> | **所属课程** | [0.3 Linux 命令行实操 — pwn.college Linux Luminarium](./README.md)（第 2 / 20 课） |
> | **原视频 / 课程链接** | [Linux Luminarium - 2  The File System（19:10）](https://www.youtube.com/watch?v=b67Jq6IZ3U8&list=PL-ymxv0nOtqqRAz1x90vxNbhmSkeYxHVC&index=2) |
> | **官方参考资料** | [pwn.college Linux Luminarium](https://pwn.college/linux-luminarium/) ｜ [Pondering Paths](https://pwn.college/linux-luminarium/paths/) ｜ [Comprehending Commands](https://pwn.college/linux-luminarium/commands/) |
> | **前置知识** | 已学习本课程第 1 课（Linux 终端交互、Shell 提示符、命令与参数的基本格式） |
> | **资料溯源** | 基于 pwn.college《Linux Luminarium》视频课 2（The File System）与官方 Pondering Paths、Comprehending Commands 靶场模块讲义系统编写 |

---

## 本节学习目标

学完这一课，你将能够：

1. 理解 Linux **单根倒置树状文件系统（Tree-structured Filesystem）**的设计逻辑，准确区分根目录 `/` 与路径分隔符 `/` 的双重角色，彻底摆脱 Windows 多盘符思维的干扰。
2. 熟练掌握**绝对路径（Absolute Path）**、**相对路径（Relative Path）**与**当前工作目录（Current Working Directory, CWD）**的工作机制，并能灵活使用 `.`、`..`、`~`、`-` 等特殊路径符号进行精确定位。
3. 认识 Linux 常见核心系统目录（`/bin`、`/etc`、`/home`、`/tmp`、`/proc`、`/dev` 等）各自承担的系统职责，理解 Linux“一切皆文件（Everything is a File）”的底层哲学。
4. 熟练使用 `pwd`、`cd`、`ls`（含 `-a`、`-l`、`-h` 常用选项）与 `cat`（单文件读取、多文件拼接及无参数行为）在终端中自如浏览目录与读取文件内容。
5. 掌握 pwn.college《Pondering Paths》与《Comprehending Commands》基础关卡的核心通关思路，能够独立通过绝对路径、相对路径与目录切换获取靶场 flag。

---

## 核心英文术语对照表

> [!NOTE]
> 在 Linux 终端报错信息、命令行手册（`man` page）以及后续二进制逆向分析工具中，文件系统相关概念全部以英文出现。建议对照本表把这 12 个高频术语记牢。

| 英文术语 | 中文含义 | 本课核心理解 |
| :--- | :--- | :--- |
| **Filesystem** | 文件系统 | 操作系统用来组织、命名、存储和定位磁盘与虚拟资源的层级结构 |
| **Root Directory (`/`)** | 根目录 | 整棵 Linux 文件系统树的唯一最高起点，所有文件与目录都挂在它下方 |
| **Path** | 路径 | 描述从起点一路向下找到某个目标文件或目录的“路线地址” |
| **Path Separator (`/`)** | 路径分隔符 | 在路径字符串中用来分隔每一层目录名的斜杠符号（Linux 用 `/`，而非 Windows 的 `\`） |
| **Absolute Path** | 绝对路径 | 严格以根目录 `/` 开头的完整路径，无论当前身在何处都指向同一个固定目标 |
| **Relative Path** | 相对路径 | 不以 `/` 开头、以当前工作目录为起点推算出来的路径 |
| **Current Working Directory (CWD)** | 当前工作目录 | 每个正在运行的进程（包括你的 Bash Shell）当前所“站立”的目录位置 |
| **Home Directory (`~`)** | 家目录 / 主目录 | 当前登录用户的个人专属目录（在 pwn.college 中通常是 `/home/hacker`），可用波浪号 `~` 简写 |
| **Parent Directory (`..`)** | 父目录 / 上级目录 | 指向当前目录的上一层目录的特殊符号，可连续叠加如 `../..` |
| **Hidden File (Dotfile)** | 隐藏文件 | 文件名以英文句点 `.` 开头的文件或目录，默认不显示，需用 `ls -a` 查看 |
| **Everything is a File** | 一切皆文件 | Linux 核心设计哲学：普通文档、目录、硬件设备（`/dev`）、内核与进程状态（`/proc`）都以统一的文件路径接口访问 |
| **Concatenate (`cat`)** | 连接 / 拼接 | `cat` 命令的英文全称本义——按顺序读取一个或多个文件的内容并拼接输出到终端 |

---

## 一、没有 C 盘和 D 盘的世界：理解 Linux 树状文件系统

如果你长期使用 Windows，脑海里对电脑文件的印象往往是“多个彼此独立的盘符”：`C:\Windows`、`D:\Games`、`E:\Study`。插上一块新 U 盘，系统就会多出一个 `F:\`。

来到 Linux 世界后，第一件必须完成观念切换的事情就是：**Linux 没有盘符概念，整台机器上的所有文件、程序、配置、硬盘分区甚至硬件设备，全都统一挂载在一棵“倒置的树（Inverted Tree）”下面。**

### 1.1 根目录 `/` 与路径分隔符的双重身份

这棵倒置树的唯一顶点，被称为**根目录（Root Directory）**，写作一个单独的正斜杠：

```text
/
```

根目录本身是一个目录（Directory，类似图形界面里的“文件夹”）。每个目录里面既可以装**文件（File）**，也可以继续嵌套其他**子目录（Subdirectory）**，一层一层向下延伸，形成树状结构。

在 Linux 中，我们要指明任意一个文件或目录时，必须写出它的**路径（Path）**。例如：

```text
/challenge/run
```

请仔细看这个路径里出现的**两个 `/`**，它们的含义其实有微妙分工：
- **最开头的第一个 `/`** ：代表起点——**根目录**。
- **中间的第二个 `/`** ：充当**路径分隔符（Path Separator）**，用来把“目录名 `challenge`”和“它里面的文件 `run`”切分开。

用自然语言翻译，`/challenge/run` 的完整意思是：**“从根目录 `/` 出发，进入它下面的 `challenge` 目录，找到里面名为 `run` 的文件。”**

同理，如果路径更深，比如 `/home/hacker/notes/flag.txt`，就表示从根目录 `/` 出发，依次进入 `home` → `hacker` → `notes`，最终找到 `flag.txt`。每一层之间都用一个 `/` 隔开。

下面这张结构图清晰地展示了 Linux 核心系统目录以及 pwn.college 靶场常见文件在这棵“大树”上的位置关系：

```mermaid
flowchart TD
    dir_root["/ (根目录 Root Directory)"]
    dir_root --> dir_bin["/bin (基础系统命令二进制)"]
    dir_root --> dir_etc["/etc (系统级配置文件)"]
    dir_root --> dir_home["/home (普通用户主目录集合)"]
    dir_root --> dir_tmp["/tmp (全局可写临时目录)"]
    dir_root --> dir_proc["/proc (内核与进程虚拟视图)"]
    dir_root --> dir_dev["/dev (硬件与虚拟设备文件)"]
    dir_root --> dir_challenge["/challenge (pwn.college 关卡程序目录)"]
    dir_root --> file_flag["/flag (pwn.college 目标 Flag 文件)"]

    dir_bin --> file_bins["ls / cat / bash"]
    dir_etc --> file_cfgs["passwd / hosts"]
    dir_home --> dir_hacker["/home/hacker (家目录 ~)"]
    dir_hacker --> file_uflag["flag (用户目录内的文件)"]
    dir_proc --> file_maps["/proc/self/maps (当前进程内存映射)"]
    dir_dev --> file_null["/dev/null (黑洞设备)"]
    dir_challenge --> file_run["run (关卡可执行程序)"]
```

### 1.2 Linux 文件命名的三个关键规则

在深入操作路径之前，还有三条与 Windows 截然不同的基础规则必须刻进直觉里：

1. **严格区分大小写（Case-Sensitive）**：在 Linux 中，`flag`、`Flag`、`FLAG` 是三个完全不同的文件！如果你把 `/challenge/run` 误输成 `/Challenge/Run`，系统会直接报错 `No such file or directory`（没有那个文件或目录）。
2. **文件扩展名（后缀）不是硬性规定**：Windows 靠 `.exe` 判断可执行程序、靠 `.txt` 判断文本；而 Linux 中的可执行程序通常压根没有后缀名（比如 `/bin/ls`、`/pwn`、`/challenge/run`）。Linux 判断一个文件能否执行、是什么类型，看的是**文件权限位**和**文件开头的原始字节（Magic Bytes，例如 ELF 文件头）**，后缀名主要只是给人看的约定。
3. **以 `.` 开头的是隐藏文件**：任何文件名以英文句点 `.` 开头的文件或目录（例如用户配置文件 `.bashrc`、SSH 配置目录 `.ssh`）默认会被常规 `ls` 隐藏，这并不是为了加密防盗，而是为了让目录视野保持整洁，减少误删系统配置的风险。

> [!TIP]
> **逆向视角衔接（一）：读懂目录树，就能秒懂固件与二进制字符串**
> 当你以后进入真实逆向工程——例如从一台家用路由器里提取出嵌入式 Linux 的文件系统镜像（如 SquashFS 解包出的 `rootfs`），或者用反编译工具（Ghidra / IDA）查看一个 Linux ELF 二进制程序里的字符串列表时，满屏出现的都会是 `/etc/shadow`、`/tmp/debug.log`、`/dev/urandom`、`/proc/self/exe` 这类路径。只要一眼认出它们属于哪棵树枝，你不用读完反汇编代码，就已经猜出这个程序是在偷读配置、生成随机数还是在做反调试检查。

---

## 二、路径的艺术：绝对路径、相对路径与当前工作目录

学会看懂树状结构后，下一个核心问题就来了：**在命令行里，我该如何告诉 Linux 我要操作哪一个文件？**

答案只有两种路线表达方式：**绝对路径**和**相对路径**。理解这两者的钥匙，是搞懂“当前工作目录”。

### 2.1 每个进程都有自己的“立足点”：Current Working Directory（CWD）

当你打开 Linux 终端或连接到 pwn.college 时，你正在和一个名为 `bash` 的 Shell 程序对话。在 Linux 操作系统内核的眼里，**每一个正在运行的进程（Process）——包括你的 `bash`——都会在内部维护一个属性，叫做“当前工作目录（Current Working Directory，简称 CWD）”**。

你可以把 CWD 想象成你在大型图书馆里“此刻双脚正站在哪个书架前”。

打开 pwn.college 终端时，请留意命令行提示符（Prompt）冒号后面的那段路径：

```bash
hacker@dojo:~$
```

这里的 `~`（波浪号）是当前用户家目录的简写，代表你此刻正站在 `/home/hacker` 目录里。一旦你用 `cd` 切换了目录，提示符里的路径也会同步更新，提醒你当前所处的新位置：

```bash
hacker@dojo:~$ cd /some/new/directory
hacker@dojo:/some/new/directory$
```

### 2.2 绝对路径（Absolute Path）：永不迷路的全局坐标

**绝对路径**的定义极其简单且绝对没有例外：**只要一个路径以 `/` 开头，它就是绝对路径。**

它就像寄快递时的“国家 → 省 → 市 → 街道 → 门牌号”完整地址。无论你此刻正站在 `/home/hacker`、`/tmp` 还是 `/etc/ssh`，只要你输入 `/challenge/run` 或 `/flag`，Linux 都会从最顶端的根目录 `/` 重新出发，一层一层往下找，**永远指向同一个唯一的目标**。

常见绝对路径示例：
- `/pwn` ：根目录下的 `pwn` 程序
- `/challenge/run` ：根目录下的 `challenge` 目录里的 `run` 程序
- `/flag` ：根目录下的 `flag` 文件
- `/etc/passwd` ：根目录下的 `etc` 目录里的 `passwd` 文件

### 2.3 相对路径（Relative Path）与四大特殊路径符号

**相对路径**则**不以 `/` 开头**。它就像在图书馆里跟同伴说“往左走两排书架拿第三本”——最终拿到哪本书，完全取决于你**此刻站在哪里（CWD）**！

为了让我们在目录树里灵活地“原地不动”、“往上爬”或者“一键回家”，Linux 和 Shell 提供了几个极其常用的特殊路径符号：

| 符号 | 含义 | 典型用法示例 | 解释 |
| :--- | :--- | :--- | :--- |
| `.` | **当前目录**（Current Directory） | `./run`、`ls .` | 表示“我此刻所在的目录本身” |
| `..` | **父目录**（Parent Directory） | `cd ..`、`cat ../flag` | 表示“当前目录的上一级目录”；根目录 `/` 的父目录仍是 `/` 自己 |
| `~` | **当前用户的家目录**（Home Directory） | `cd ~`、`ls ~/notes` | 由 Shell 自动展开为 `/home/hacker`（取决于当前用户名） |
| `-` | **上一次所在的目录**（Previous Directory） | `cd -` | 仅在 `cd` 中有特殊含义：一键跳回切换之前的工作目录 |

让我们用一张 ASCII 路径推演图，直观对比当你的 CWD 位于 `/home/hacker` 时，到达 `/challenge/run` 的两种写法：

```text
                        /  (根目录)
                       / \
                      /   \
                 home/     challenge/
                  /            \
             hacker/            run   <=== 目标可执行程序
            [你现在在这里]
           (CWD = /home/hacker)

  方式 A（绝对路径，从 / 出发）：
      /challenge/run

  方式 B（相对路径，从 /home/hacker 出发）：
      ..      -> 先向上一级，到达 /home
      ../..   -> 再向上一级，到达 /
      ../../challenge/run  -> 从 / 进入 challenge，找到 run
```

请看，当你的当前工作目录正好是 `/home/hacker`（距离根目录 2 层）时，`/challenge/run` 和 `../../challenge/run` 指向的是**完全同一个文件**！但如果下一秒你用 `cd /usr/local/bin` 走到了距离根目录 3 层深的目录，绝对路径 `/challenge/run` 依然稳稳指向目标，而相对路径 `../../challenge/run` 会因为起点变了，只向上退两层到达 `/usr`，最终错找成不存在的 `/usr/challenge/run` 而直接报错。

### 2.4 为什么执行当前目录里的程序要写 `./run` 而不是 `run`？

这是几乎所有 Linux 新手遇到的第一个困惑：假设你已经 `cd /challenge` 进入了 `/challenge` 目录，用 `ls` 亲眼看到眼前就躺着一个可执行程序 `run`。为什么直接输入 `run` 会报错 `command not found`，而必须输入 `./run`？

背后的原因非常合理：
- 当你输入一个**不包含任何 `/` 的命令名**（例如 `ls`、`cat`、`run`）时，Shell 并不会去翻找你的当前目录，而是只去一个名叫 `$PATH` 的安全系统目录列表（如 `/usr/bin`、`/bin`）里查找对应程序。如果黑客在公共目录 `/tmp` 里偷偷放了一个伪装成 `ls` 的木马程序，这一机制可以防止你无意中触发它！
- 而当你输入的路径中**包含 `/`**（无论是绝对路径 `/challenge/run`，还是带上当前目录前缀的相对路径 `./run`）时，Shell 就明白了：“用户明确指定了文件路径，直接按路径去执行它，不需要去 `$PATH` 里搜索！”

> 关于 `$PATH` 的深入机制与安全攻防，我们会在本课程后面的靶场模块《Pondering PATH》中专门拆解。现在你只需要记住铁律：**执行当前目录下的程序，必须加上 `./` 前缀！**

> [!WARNING]
> **常见坑点与避坑指南（一）：路径书写的三个高频翻车点**
> 1. **正斜杠 `/` 与反斜杠 `\` 写反**：Linux 路径分隔符永远是正斜杠 `/`（键盘问号键下方）。反斜杠 `\` 在 Linux Shell 中是**转义字符**，写 `cd \etc` 根本不是进入 `/etc`，而是尝试进入当前目录下名为 `etc` 的目录！
> 2. **漏写开头的 `/` 把绝对路径写成了相对路径**：`cat /flag`（读取根目录下的 `flag`）和 `cat flag`（读取当前目录下的 `flag`）差之毫厘，谬以千里。遇到 `No such file or directory` 报错时，第一反应就是检查开头有没有少写 `/`，以及自己此刻究竟在哪个目录（敲一下 `pwd`）。
> 3. **多个连续斜杠与尾部斜杠**：在 Linux 内核解析路径时，连续的多个斜杠会被自动折叠成一个（例如 `/challenge///run` 等价于 `/challenge/run`），一般不会报错，但日常建议保持书写整洁；另外，给目录名末尾加斜杠（如 `/challenge/`）是合法的，但给普通文件末尾加斜杠（如 `/flag/`）会触发 `Not a directory` 报错。

---

## 三、Linux 核心系统目录全景巡礼

当你第一次在终端里执行 `ls /` 时，可能会被根目录下冒出来的十几个英文缩写文件夹吓一跳：`bin`、`dev`、`etc`、`home`、`lib`、`proc`、`root`、`tmp`、`usr`、`var`……它们并不是随意起的名字，而是遵循着业界通用的 **文件系统层次标准（FHS, Filesystem Hierarchy Standard）**。

下表帮你一次性建立起核心系统目录的“地图直觉”，其中标星的是本课必须重点吃透的六大核心目录：

| 目录路径 | 英文来源 | 核心职责 | 典型文件示例 |
| :--- | :--- | :--- | :--- |
| **`/`** ★ | Root | 整棵文件系统的起点 | `/flag`、`/challenge`（pwn.college 特色） |
| **`/bin`** ★ | Binaries | 存放系统最核心、最基础的用户命令可执行程序 | `/bin/ls`、`/bin/cat`、`/bin/bash` |
| **`/etc`** ★ | Et Cetera（系统杂项配置） | 存放全系统级别的配置文件，绝大多数为纯文本 | `/etc/passwd`、`/etc/hosts`、`/etc/hostname` |
| **`/home`** ★ | Home | 存放所有普通用户的个人主目录 | `/home/hacker`（即当前用户的 `~`） |
| **`/tmp`** ★ | Temporary | 全局可写的临时文件目录，系统重启后通常清空 | 临时脚本、缓存、逆向测试输出文件 |
| **`/proc`** ★ | Processes | **虚拟文件系统**，由 Linux 内核在内存中动态生成，实时暴露系统与进程状态 | `/proc/version`、`/proc/self/comm`、`/proc/self/maps` |
| **`/dev`** ★ | Devices | 存放代表硬件设备与虚拟设备的特殊文件，体现“一切皆文件” | `/dev/null`、`/dev/zero`、`/dev/urandom` |
| `/root` | Root user home | 超级管理员 `root` 用户的专属家目录（独立于 `/home` 之外） | `/root/.bashrc` |
| `/lib`、`/usr` | Libraries / Unix System Resources | 存放共享动态链接库（如 C 标准库 `libc.so.6`）与大量用户级软件资源 | `/usr/bin/python3`、`/lib/x86_64-linux-gnu/libc.so.6` |
| `/var` | Variable | 存放运行过程中内容持续变化的文件，如系统日志与缓存 | `/var/log/syslog` |

下面重点拆解最容易让初学者困惑、同时在逆向工程里最关键的几个目录：

### 3.1 `/bin`：命令本身就是文件系统里的普通文件

初学者常以为 `ls`、`cat` 是某种“系统魔法”。实际上，绝大多数 Linux 命令只是静静躺在 `/bin`（或 `/usr/bin`）里的**普通二进制可执行文件**！
在现代 Ubuntu / Debian 等 Linux 发行版中，如果你查看 `/bin` 的属性，还会发现一个有趣现象：`/bin` 往往是指向 `usr/bin` 的一条**符号链接（Symbolic Link，类似快捷方式）**——我们将在下一课《视频课 3：Symbolic Links》中彻底揭开它的面纱。

### 3.2 `/etc`：纯文本驱动的系统控制面板

Windows 里大量系统配置藏在二进制格式的“注册表”里，而 Linux 几乎把所有系统配置都以**人类可读的纯文本文件**形式放在 `/etc` 下。例如：
- `/etc/passwd`：记录了系统里有哪些用户账号、各自的 UID 以及家目录路径（注意：现代 Linux 的真实密码哈希早已移到只有管理员可读的 `/etc/shadow`，`/etc/passwd` 所有用户都可读）。
- `/etc/hosts`：记录本地域名到 IP 地址的静态映射（如 `127.0.0.1 localhost`）。

### 3.3 `/proc`：不占硬盘空间的“内核透视镜”

`/proc` 是 Linux 最神奇的设计之一。它是一个**虚拟文件系统（Virtual Filesystem，称为 `procfs`）**——里面的文件根本**不存在于硬盘上**！你用 `ls -ld /proc` 甚至会看到它的大小是 `0` 字节。

每当你用 `cat` 去读取 `/proc` 下的某个文件时，Linux 内核会**当场临时把内存里的状态信息拼成文本**喂给你：
- 每个正在运行的进程，都有一个以自己进程号（PID）命名的子目录 `/proc/<PID>/`。
- `/proc/self/` 更是一个神奇的动态入口：它永远指向**正在访问它的那个进程自己**！

不信的话，可以在任意 Linux 终端运行这两条命令感受一下：

```bash
# 查看当前运行的 Linux 内核版本信息（内核实时生成）
cat /proc/version

# 查看“正在读取此文件的进程自身”的名字
cat /proc/self/comm
```

典型终端输出：

```text
Linux version 6.8.0-51-generic (buildd@lcy02-amd64-091) (x86_64-linux-gnu-gcc-13 (Ubuntu 13.3.0-6ubuntu2~24.04) 13.3.0, GNU ld (GNU Binutils for Ubuntu) 2.42) #52-Ubuntu SMP PREEMPT_DYNAMIC Thu Dec  5 13:09:44 UTC 2024
cat
```

看第二行输出了吗？结果是 **`cat`**！因为当你运行 `cat /proc/self/comm` 时，真正打开并读取该文件的进程就是 `cat` 本身，所以 `/proc/self` 瞬间就指向了 `cat` 进程自己！

### 3.4 `/dev`：“一切皆文件”的极致体现

在 Linux 里，连物理硬件和虚拟数据流都被抽象成了 `/dev` 目录下的文件，程序只需用读写普通文件的方式就能操作它们：
- **`/dev/null`** ：大名鼎鼎的“黑洞文件”。任何写入它的数据都会直接消失，从它读取则立刻得到文件结束（EOF）。常用于丢弃烦人的报错信息或测试输出。
- **`/dev/zero`** ：源源不断地吐出零字节（`0x00`），常用于创建指定大小的空白测试文件。
- **`/dev/urandom`** ：源源不断地提供高质量伪随机字节流，密码学程序和密钥生成器经常直接读取它。

> [!TIP]
> **逆向视角衔接（二）：动态调试与漏洞分析中的 `/proc` 与 `/tmp`**
> 在后续阶段做 Linux 二进制动态分析与 GDB 调试时，`/proc` 和 `/tmp` 会成为你天天打交道的“左膀右臂”：
> - 查看目标进程的虚拟内存分布（程序代码段、堆、栈以及 `libc` 加载基址），核心依据就是 `/proc/<PID>/maps`；
> - 反调试样本经常读取 `/proc/self/status` 里的 `TracerPid` 字段，用来检测自己是否正被 GDB 附加调试；
> - 当你在受限环境（如只读的 `/challenge` 目录）里需要临时写一个 Python 逆向解密脚本或保存内存转储（dump）时，全局可写的 `/tmp` 就是最顺手的临时工作台。

---

## 四、四大核心实操命令：`pwd`、`cd`、`ls` 与 `cat`

认识了地图（目录树与系统目录）和坐标规则（绝对/相对路径）之后，接下来掌握四个最核心的日常移动与观测命令，你就能在任何 Linux 终端里行动自如。

### 4.1 `pwd`：随时确认“我现在在哪里”

`pwd` 是 **Print Working Directory（打印当前工作目录）** 的缩写。它不需要参数，只做一件事：以**完整绝对路径**的形式，告诉你当前 Shell 进程的 CWD 是什么。

```bash
# 查看当前工作目录的完整绝对路径
pwd
```

典型终端输出（在 pwn.college 刚打开终端时）：

```text
/home/hacker
```

当你在嵌套很深的目录里连续执行了好几次 `cd`，或者准备使用相对路径之前，随手敲一个 `pwd` 确认位置，是最好的排错习惯。

### 4.2 `cd`：在目录树中自由穿梭

`cd` 是 **Change Directory（切换目录）** 的缩写，用来改变当前 Shell 进程的 CWD。它支持绝对路径、相对路径和几种非常顺手的快捷写法：

```bash
# 1. 使用绝对路径进入根目录下的 /etc 目录
cd /etc
pwd

# 2. 使用相对路径退回到上一级父目录（即根目录 /）
cd ..
pwd

# 3. 使用绝对路径进入 /usr/bin，再一口气向上退两级回到 /
cd /usr/bin
cd ../..
pwd

# 4. 快捷方式一：cd 不加任何参数（或 cd ~），一键回到自己的家目录
cd
pwd

# 5. 快捷方式二：cd -，一键跳回“上一次所在的工作目录”，并打印跳转后的路径
cd /tmp
cd -
```

典型终端输出：

```text
/etc
/
/
/home/hacker
/home/hacker
```

> **深度思考：为什么你在 `/bin` 目录里找不到 `/bin/cd`？**
> 细心的读者用 `ls /bin/cd` 检查时，会发现系统里并没有叫 `cd` 的独立可执行程序！这是因为 **`cd` 是 Shell 内建命令（Shell Builtin）**。
> 试想一下：如果 `cd` 是一个外部程序，Shell 运行它时会创建一个**子进程**；子进程把**自己**的工作目录改完之后立刻退出，**父进程（你的 Bash Shell）的工作目录根本不会改变**！所以，能够改变当前 Shell 状态的 `cd` 必须由 Shell 自己直接执行。

### 4.3 `ls`：透视目录内容的“望远镜”

`ls` 是 **List（列出目录内容）** 的缩写。你既可以不带参数查看当前目录，也可以传给它一个路径（绝对或相对都可以），**无需 `cd` 过去就能直接偷看目标目录里的内容**！

最核心、每天都会用到的是以下四个常用选项（可以自由组合，如 `-la`、`-lh`、`-lah`）：

| 命令写法 | 选项全称 | 核心作用 |
| :--- | :--- | :--- |
| `ls` | 无选项 | 列出当前目录下的非隐藏文件与子目录 |
| `ls /challenge` | 指定路径 | 不切换当前目录，直接查看 `/challenge` 里的内容 |
| `ls -a` | `--all` | 显示**所有**文件，包括以 `.` 开头的隐藏文件，以及 `.` 和 `..` 本身 |
| `ls -l` | long format | 以**长格式**输出详细元数据（类型、权限、所有者、大小、修改时间、名称） |
| `ls -lh` | long + human-readable | 在长格式基础上，把字节大小换算成人类易读的 `K`、`M`、`G`（如 `4.0K`） |
| `ls -la` | 组合选项 | 同时启用 `-l` 和 `-a`，最常用的“全景体检”命令 |

让我们在终端里实操并解剖 `ls -la` 的输出：

```bash
# 以长格式查看根目录下的几个核心目录属性（-d 表示只看目录本身属性，不展开其内部文件）
ls -ld / /bin /etc /home /tmp /proc /dev
```

真实 Linux 终端输出示例：

```text
drwxr-xr-x  22 root root  4096 Nov 19 02:36 /
lrwxrwxrwx   1 root root     7 Nov 19 02:32 /bin -> usr/bin
drwxr-xr-x  19 root root  4140 Dec  5 00:42 /dev
drwxr-xr-x 144 root root 12288 Dec  2 05:25 /etc
drwxr-xr-x   3 root root  4096 Nov 19 02:38 /home
dr-xr-xr-x 375 root root     0 Dec  5 00:42 /proc
drwxrwxrwt  19 root root  4096 Dec  5 02:45 /tmp
```

零基础第一次看到左边那一串 `drwxr-xr-x` 往往会发懵。别怕，下面这张 **ASCII 字段解剖图**让你三秒钟彻底读懂 `ls -l` 的每一列：

```text
-rwxr-xr-x   1   root   root   142312   Nov 19 02:32   /usr/bin/ls
│└───────┘   │    │      │       │          │              │
│    │       │    │      │       │          │              └── 文件/目录名称（若是链接还会显示 -> 目标）
│    │       │    │      │       │          └───────────────── 最后修改时间
│    │       │    │      │       └──────────────────────────── 文件大小（单位：字节；加 -h 显示为 139K）
│    │       │    │      └──────────────────────────────────── 所属用户组（Group）
│    │       │    └─────────────────────────────────────────── 所有者（Owner）
│    │       └──────────────────────────────────────────────── 硬链接计数 / 子目录条目数
│    └──────────────────────────────────────────────────────── 9 位访问权限（所有者 / 所属组 / 其他人）
└───────────────────────────────────────────────────────────── 第 1 个字符：文件类型！
                                                                 '-' = 普通文件（如文本、可执行二进制）
                                                                 'd' = 目录（Directory）
                                                                 'l' = 符号链接（Symbolic Link，下节课主角）
```

> 看到上面 `/proc` 那一行了吗？它的文件类型是 `d`，文件大小赫然写着 `0`，正是虚拟文件系统的铁证；而 `/bin` 的第 1 个字符是 `l`，后面写着 `/bin -> usr/bin`，说明它是一条指向 `usr/bin` 的符号链接！

### 4.4 `cat`：不只是“看文件”，更是“文件拼接器”

衔接 pwn.college 的《Comprehending Commands》模块，在熟悉目录穿梭后，第一个必须掌握的文件查看命令就是 **`cat`**。

很多初学者误以为 `cat` 是“小猫”的昵称，其实它是英文 **concatenate（连接、拼接）** 的缩写。它有三种核心用法，必须全部掌握：

1. **传入单个路径（最常见）**：把单个文件的内容完整打印到终端屏幕上，既支持相对路径也支持绝对路径。
2. **传入多个路径（体现拼接本义）**：按从左到右的顺序，把多个文件的内容依次无缝拼接并输出（同一个文件甚至可以重复传多次！）。
3. **不传任何参数**：`cat` 会从**标准输入（也就是你的键盘）**读取内容，你敲一行回车，它就原样回显一行，直到你按下 `Ctrl + D`（发送文件结束符 EOF）才会退出。

让我们对照官方示例看一遍完整操作。先看单文件读取（相对路径与绝对路径）：

```bash
# 读取当前目录下的 flag 文件（相对路径）
cat flag

# 读取根目录下的 /flag 文件（绝对路径，无论身处哪个目录都能读）
cat /flag
```

接下来演示 `cat` 的核心本义——多文件拼接（假设当前目录下有内容为 `This is my file!` 的 `myfile` 和内容为 `This is your file!` 的 `yourfile`）：

```bash
# 1. 单独查看两个文件
cat myfile
cat yourfile

# 2. 传入多个参数，按顺序拼接输出
cat myfile yourfile

# 3. 甚至可以重复传入同一个文件名，多次拼接输出
cat myfile yourfile myfile
```

上方 4 条命令的典型终端输出（按顺序共 7 行）：

```text
This is my file!
This is your file!
This is my file!
This is your file!
This is my file!
This is your file!
This is my file!
```

> [!WARNING]
> **常见坑点与避坑指南（二）：新手使用 `cd` 与 `cat` 的三大陷阱**
> 1. **敲完 `cat` 直接回车，以为终端“死机”了**：当你忘了给 `cat` 传文件名直接回车时，光标会停在下一行一动不动——它并没有死机，而是在安静等待你从键盘输入文本！按下 **`Ctrl + D`**（正常结束输入）或 **`Ctrl + C`**（强制中断）即可立刻回到命令提示符。
> 2. **用 `cat` 直接读取二进制可执行文件导致屏幕乱码**：`cat` 适合阅读纯文本文件（如 `flag`、源码、`/etc/hosts`）。如果你手滑敲了 `cat /bin/ls` 或 `cat /challenge/run`，二进制机器码里的不可打印字节会被终端当成控制字符解析，导致满屏乱码甚至提示符错位。如果真的不小心发生了，冷静输入 `reset` 并回车（即使屏幕上看不清字），终端就会恢复如初。
> 3. **试图 `cd` 进一个普通文件**：`cd` 的目标**只能是目录**。如果你敲 `cd /flag` 或 `cd /challenge/run`，系统一定会报错 `bash: cd: /flag: Not a directory`。查看普通文件内容要用 `cat`，运行可执行程序要直接输入路径。

---

## 五、实战演练：pwn.college 靶场通关思路与本地沙箱复现

理论学得再透，不如在终端里亲手敲出 flag。下面我们先把 pwn.college 官网与本课紧密配套的五个经典入门关卡拆解清楚，再提供一份你可以在自己电脑的 Linux 终端里随时一键复现的本地实验脚本。

### 5.1 pwn.college《Pondering Paths》核心关卡思路

登录 [pwn.college Linux Luminarium](https://pwn.college/linux-luminarium/)，进入 **Pondering Paths** 模块，启动关卡后可通过网页内置的 **Terminal**（或配置 SSH 密钥后连接）开始答题。

#### 关卡 1：`The Root`
- **关卡设定**：在根目录 `/` 下放置了一个名为 `pwn` 的可执行程序，只要调用它就能拿到 flag。
- **通关思路**：记住根目录是 `/`，程序名是 `pwn`，因此它的**绝对路径**就是 `/pwn`。在终端中直接输入并回车：

```bash
# 通过绝对路径直接调用根目录下的 pwn 程序
/pwn
```

- **预期现象**：程序输出恭喜信息并打印本关的唯一动态 flag（形如 `pwn.college{...}`），复制到网页提交框即可得分。

#### 关卡 2：`Program and absolute paths`
- **关卡设定**：从这一关开始，pwn.college 引入了一个贯穿全站的核心惯例——**绝大多数关卡的挑战程序都放在根目录下的 `/challenge` 目录中**。本关程序名为 `run`，位于 `/challenge` 目录下，要求通过绝对路径执行它。
- **通关思路**：从根 `/` 进入 `challenge` 再找到 `run`，拼出的绝对路径就是 `/challenge/run`。执行：

```bash
# 先用 ls 确认 /challenge 目录里确实存在 run（养成探索习惯）
ls -l /challenge

# 通过绝对路径执行关卡程序
/challenge/run
```

- **预期现象**：程序校验调用方式无误后，输出 `pwn.college{...}`。

#### 关卡 3：`Position thy self`
- **关卡设定**：这一关专门考验你对**当前工作目录（CWD）**与 `cd` 命令的理解。挑战程序 `/challenge/run` 在运行时会检查你的当前工作目录是否位于关卡指定的某个目标目录中。
- **通关思路**：
  1. 先直接运行 `/challenge/run` 查看关卡给出的实时指引，它会明确告诉你要求先切换到哪个具体目录（假设提示要求在某个目标路径 `/目标/目录` 下运行）。
  2. 使用 `cd /目标/目录` 切换过去，并用 `pwd` 确认当前提示符和工作目录完全一致。
  3. 站在目标目录里，再次用**绝对路径**调用 `/challenge/run`！

```bash
# 第一步：先运行一次挑战程序，阅读提示中要求的目标工作目录
/challenge/run

# 第二步：使用 cd 切换到关卡要求的目标路径（请替换为关卡实际提示的目录）
cd /path/required/by/challenge

# 第三步：用 pwd 核对当前工作目录无误
pwd

# 第四步：在目标目录中，仍用绝对路径调用挑战程序触发验证
/challenge/run
```

- **关键领悟**：注意这里把“**你在哪里（CWD）**”和“**你调用哪个程序（`/challenge/run`）**”拆开了！即使你的 CWD 已经不在 `/challenge`，用绝对路径 `/challenge/run` 依然可以精准调用它，同时让这个新启动的程序继承你此刻的 CWD。

### 5.2 pwn.college《Comprehending Commands》基础关卡思路

进入 **Comprehending Commands** 模块，你会立刻把刚学到的 `cat` 和路径知识串联起来：

#### 关卡 4：`cat: not the pet, but the command!`
- **关卡设定**：关卡将 flag 复制成了你家目录（`/home/hacker`，也是终端启动时的默认目录）中一个名为 `flag` 的文件。
- **通关思路**：打开终端确认位置与文件列表后，用相对路径读取：

```bash
# 确认当前正处于家目录 /home/hacker
pwd

# 列出当前目录文件，确认能看到 flag
ls -la

# 使用相对路径读取当前目录下的 flag 文件
cat flag
```

#### 关卡 5：`catting absolute paths`
- **关卡设定**：这一关不再把 flag 复制到家目录，而是直接让根目录下的 `/flag` 对你可读。
- **通关思路**：无论当前在哪个目录，直接传入绝对路径给 `cat`：

```bash
# 使用绝对路径直接读取根目录下的 /flag
cat /flag
```

> **重要背景知识（pwn.college 通用法则）**：正如官方提示所说，**在 pwn.college 的几乎所有关卡中，真正的 flag 文件永远存放在 `/flag`**！只是除了这一关为了教学特意放开了读权限外，在常规安全/逆向/提权关卡里，普通用户 `hacker` 无权直接 `cat /flag`（会报 `Permission denied`），必须通过满足 `/challenge/*` 程序的条件或逆向破解它，由拥有高权限的程序替你把 `/flag` 读出来。

### 5.3 本地终端一键复现沙箱（无网络也能动手操练）

如果你现在手边有任意一台 Linux 电脑、Ubuntu 虚拟机或 Windows WSL 终端，可以直接按下面这段带详细中文注释的脚本，在 `/tmp/fs_lab` 下亲手搭建一棵迷你目录树，一口气练熟本课所有核心命令：

```bash
# ===================================================================
# 本地沙箱实验：在 /tmp 下模拟 Linux 树状目录与绝对/相对路径操作
# ===================================================================

# 1. 在全局可写的 /tmp 目录下创建多级模拟目录结构（mkdir -p 表示自动创建父目录）
mkdir -p /tmp/fs_lab/challenge /tmp/fs_lab/home/hacker/notes

# 2. 在模拟目录中写入几个测试纯文本文件（重定向写法 > 将在后续管道/重定向课详讲）
echo "Part1: pwn.college{" > /tmp/fs_lab/home/hacker/part_a.txt
echo "Part2: filesystem_mastered}" > /tmp/fs_lab/home/hacker/notes/part_b.txt
echo "I am a hidden config file!" > /tmp/fs_lab/home/hacker/.secret_rc

# 3. 进入模拟的家目录，并用 pwd 确认当前工作目录
cd /tmp/fs_lab/home/hacker
pwd

# 4. 对比普通 ls 与 ls -la 的区别（观察隐藏文件 .secret_rc 以及 . 和 ..）
echo "--- 普通 ls ---"
ls
echo "--- 全景 ls -la ---"
ls -la

# 5. 使用相对路径与绝对路径组合拼接两段测试文件（体验 cat 的 concatenate 能力）
echo "--- 拼接输出 ---"
cat ./part_a.txt /tmp/fs_lab/home/hacker/notes/part_b.txt

# 6. 使用相对路径 .. 跨分支切换到兄弟目录 challenge，并用 cd - 一键返回
cd ../../challenge
pwd
cd -
pwd

# 7. 实验结束后先切回安全目录再清理临时目录（如想继续自由探索，可先不运行这一行）
cd ~ && rm -rf /tmp/fs_lab
```

典型终端输出（时间戳与用户名会随你的本机环境略有不同）：

```text
/tmp/fs_lab/home/hacker
--- 普通 ls ---
notes  part_a.txt
--- 全景 ls -la ---
total 20
drwxr-xr-x 3 hacker hacker 4096 Dec  5 03:00 .
drwxr-xr-x 3 hacker hacker 4096 Dec  5 03:00 ..
drwxr-xr-x 2 hacker hacker 4096 Dec  5 03:00 notes
-rw-r--r-- 1 hacker hacker   20 Dec  5 03:00 part_a.txt
-rw-r--r-- 1 hacker hacker   27 Dec  5 03:00 .secret_rc
--- 拼接输出 ---
Part1: pwn.college{
Part2: filesystem_mastered}
/tmp/fs_lab/challenge
/tmp/fs_lab/home/hacker
/tmp/fs_lab/home/hacker
```

> [!TIP]
> **逆向视角衔接（三）：二进制程序对“当前工作目录”的隐形依赖**
> 许多初学者在做逆向题或运行别人编译好的工具时，会遇到一个诡异现象：明明文件都在硬盘上，可我在 `/home/hacker` 下运行 `/tmp/crackme/app` 就报错“找不到 `key.dat`”，而先 `cd /tmp/crackme` 再运行 `./app` 就一切正常！
> 原因就在今天学的 **CWD（当前工作目录）**：程序源码里很可能写死了相对路径 `fopen("key.dat", "r")`，操作系统就会去**调用者此刻的 CWD** 里找 `key.dat`，而不是去程序本身所在的目录里找！另外，有些反逆向程序还会检查命令行传入的 `argv[0]`（也就是你是用 `./app` 还是 `/tmp/crackme/app` 启动的）。掌握了路径与 CWD 的本质，这类“玄学问题”在你眼里都会变得透明。

---

## 课后动手小练习

### 练习 1：纸上路径推演与化简

假设一台 Linux 系统中存在如下目录树，并且你此刻的**当前工作目录（CWD）**是 `/home/hacker/projects/re`：

```text
/
├── challenge/
│   └── verify
├── etc/
│   └── hostname
└── home/
    └── hacker/
        ├── flag
        └── projects/
            └── re/        <-- 你现在在这里 (CWD)
```

请不借助终端，先口算写出以下 4 个问题的答案：
1. 调用 `verify` 程序的**绝对路径**是什么？
2. 在不切换目录的前提下，从你当前位置出发，用**相对路径**调用 `verify` 应该怎么写？
3. 在不切换目录的前提下，用最短的**相对路径**读取 `/home/hacker/flag` 的完整 `cat` 命令是什么？
4. 某位同学站在 `/home/hacker/projects/re` 里，想用相对路径先经过 `/etc` 再切到 `/challenge`，于是输入了 `cd ../.././../etc/../challenge`。请问这条命令会成功进入 `/challenge` 吗？如果不会，错在哪里，应如何修正？

<details>
<summary>点击查看参考答案与解析</summary>

1. **绝对路径**：`/challenge/verify`
   - 解析：绝对路径始终从根目录 `/` 出发，与当前所在位置无关。
2. **相对路径调用**：`../../../../challenge/verify`
   - 解析：从 `/home/hacker/projects/re` 出发，每写一个 `..` 向上退一级：
     - `..` → `/home/hacker/projects`
     - `../..` → `/home/hacker`
     - `../../..` → `/home`
     - `../../../..` → `/`
     - 再进入 `challenge/verify`，即 `../../../../challenge/verify`。
3. **最短相对路径读取命令**：`cat ../../flag`
   - 解析：向上退两级就到达 `/home/hacker`，因此 `../../flag` 是最短的相对路径（当然也可以用家目录简写 `cat ~/flag`，但严格来说 Shell 会把 `~` 展开成绝对路径 `/home/hacker/flag`）。
4. **不会成功（会报错 `No such file or directory`）**：
   - 解析：按顺序一步步跟踪当前所在位置：
     - 起点：`/home/hacker/projects/re`（距离根目录共 4 层）
     - `../..` → 向上退 2 层，到达 `/home/hacker`
     - `.` → 原地不动，仍在 `/home/hacker`
     - `..` → 再向上退 1 层，到达 `/home`
     - 此时整条路径只退了 **3 层**，还没有回到根目录 `/`！紧接着尝试进入 `/home/etc` 时，因为 `/home` 下并不存在 `etc` 目录，命令直接报错 `No such file or directory`。
   - **正确修正**：补足第 4 个 `..` 回到根目录 `/`，写作 `cd ../.././../../etc/../challenge`（或者在日常实战中，直接用最清晰的绝对路径 `cd /challenge`！）。

</details>

---

### 练习 2：透视虚拟文件系统 `/proc` 与长格式属性 `ls -l`

请在你的 Linux 终端（或 pwn.college 网页终端）里依次完成以下探索，并解释观察到的现象：
1. 使用一条 `ls` 命令同时查看 `/bin/cat` 的长格式信息且文件大小以人类可读格式（`K`/`M`）显示。
2. 分别运行 `ls -ld /proc` 和 `cat /proc/self/comm`，回答两个问题：
   - 为什么 `/proc` 显示的文件大小是 `0` 字节，里面却能 `ls` 出几百个文件夹？
   - 为什么运行 `cat /proc/self/comm` 输出的是 `cat` 而不是 `bash`？

<details>
<summary>点击查看参考答案与解析</summary>

**参考命令**：

```bash
# 1. 以长格式 + 人类可读大小查看 /bin/cat 的详细信息
ls -lh /bin/cat

# 2. 查看 /proc 目录自身属性，并读取当前进程的命令名
ls -ld /proc
cat /proc/self/comm
```

**典型终端输出示例**：

```text
-rwxr-xr-x 1 root root 35K Apr  9 16:40 /bin/cat
dr-xr-xr-x 375 root root 0 Dec  5 00:42 /proc
cat
```

**原理解析**：
- 在 `ls -lh /bin/cat` 的输出中，开头的 `-` 表示它是**普通文件**（二进制可执行程序），`35K` 是 `-h` 换算后的体积（未加 `-h` 时会显示精确字节数如 `35288`）。
- `/proc` 大小显示为 `0`，是因为它是 Linux 内核提供的**虚拟文件系统（`procfs`）**，根本不占用任何磁盘存储块；当你列出或读取它里面的条目时，内核会动态从内存中把正在运行的进程和硬件信息组织成“看起来像目录和文件”的结构返回给你。
- `/proc/self` 是一个永远指向**当前访问它的进程本身**的动态入口。虽然你在 `bash` 里敲下命令，但真正执行打开并读取 `/proc/self/comm` 动作的进程是新启动的 `cat` 进程，因此内核返回的进程名是 `cat`。

</details>

---

### 练习 3：逆向热身小挑战——拼接拆分密钥与跨目录调用

在真实逆向分析和 CTF 挑战中，程序常常把校验片段分散在不同目录下，或者要求从特定路径访问资源。请直接在你的 Linux 终端里复现以下小任务（只需使用本课学过的思路，在 `/tmp/re_warmup` 下完成）：

1. 运行下方初始化命令，创建包含两段隐藏片段的目录树：
   ```bash
   mkdir -p /tmp/re_warmup/alpha/beta /tmp/re_warmup/vault
   echo -n "FLAG_HEAD_" > /tmp/re_warmup/alpha/.part1
   echo "REVERSE_READY" > /tmp/re_warmup/vault/part2
   ```
2. 先 `cd /tmp/re_warmup/alpha/beta` 进入最深层目录。
3. **要求**：在不执行 `cd` 离开 `/tmp/re_warmup/alpha/beta` 的前提下，仅用**一条 `cat` 命令**把 `.part1` 和 `part2` 按顺序拼接输出成完整的一行 `FLAG_HEAD_REVERSE_READY`（尝试分别写出“全相对路径”和“全绝对路径”两种解法，并思考为什么你用普通 `ls /tmp/re_warmup/alpha` 看不到 `.part1`）。

<details>
<summary>点击查看参考答案与解析</summary>

**参考解法一（全相对路径）**：

```bash
# 当前位于 /tmp/re_warmup/alpha/beta
# 向上退 1 级 (..) 到 alpha 找到隐藏文件 .part1
# 向上退 2 级 (../..) 到 re_warmup，再进入 vault 找到 part2
cat ../.part1 ../../vault/part2
```

**参考解法二（全绝对路径）**：

```bash
# 无论当前位于哪个目录，直接从根目录 / 写出完整地址
cat /tmp/re_warmup/alpha/.part1 /tmp/re_warmup/vault/part2
```

**典型终端输出**：

```text
FLAG_HEAD_REVERSE_READY
```

**要点解析**：
- 为什么普通 `ls /tmp/re_warmup/alpha` 看不到 `.part1`？因为文件名以 `.` 开头，属于 **Linux 隐藏文件（Dotfile）**，必须使用 `ls -a /tmp/re_warmup/alpha`（或 `ls -la`）才能发现它。在 CTF 逆向和渗透排查中，查看任何陌生目录时养成直接敲 **`ls -la`** 的习惯，可以避免漏掉藏在目录里的隐藏配置文件、私钥或线索！
- 为什么输出连成了一整行而没有换行？因为初始化 `.part1` 时用了 `echo -n`（不附加末尾换行符），所以 `cat` 把两个文件的原始字节严丝合缝地拼接在了一起——这正是 `cat`（concatenate）在拼接二进制切片或文本碎片时的真实威力。
- 完成后可执行 `cd ~ && rm -rf /tmp/re_warmup` 先切回安全目录再清理实验目录。

</details>

<!-- NEXT_STEP_NAV_START -->
---

> ⬅️ 上一课：[视频导学 1：Linux 命令行基础](./01-video-linux-luminarium-1-the-command-line.md) ｜ 📖 [本课目录](./README.md) ｜ ➡️ 下一课：[视频导学 3：符号链接与硬链接](./03-video-linux-luminarium-3-symbolic-links.md)
