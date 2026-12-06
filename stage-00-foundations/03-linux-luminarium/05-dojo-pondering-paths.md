# 靶场模块 2：Pondering Paths（深入理解 Linux 文件路径）

> 📍 **当前位置**：[首页](../../README.md) › [🧭 通关向导](../../LEARNING-PATH.md) › [阶段 0](../README.md) › [0.3 Linux 命令行实操（Linux Luminarium）](./README.md) › 第 5 / 20 课

> | 项目 | 内容 |
> | :--- | :--- |
> | **所属阶段** | [阶段 0：通用打底——Python、计算机通识与 Linux](../README.md) |
> | **所属课程** | [0.3 Linux 命令行实操 — pwn.college Linux Luminarium](./README.md)（第 5 / 20 课） |
> | **原视频 / 课程链接** | [Linux Luminarium Dojo Module 2: Pondering Paths（在线靶场模块）](https://pwn.college/linux-luminarium/paths/) |
> | **官方参考资料** | [pwn.college Linux Luminarium 总入口](https://pwn.college/linux-luminarium/) ｜ [配套前置视频：The File System](https://www.youtube.com/watch?v=b67Jq6IZ3U8&list=PL-ymxv0nOtqqRAz1x90vxNbhmSkeYxHVC&index=2) |
> | **前置知识** | 已完成本课程第 01–04 课（命令行基本操作、Linux 文件系统概念，以及靶场模块 1 *Hello Hackers* 的终端交互） |
> | **资料溯源** | 基于 pwn.college Linux Luminarium 模块 2（*Pondering Paths*）官方靶场关卡与讲义，结合 Linux 路径解析机制编写 |

---

## 本节学习目标

学完这一课并完成 [Pondering Paths](https://pwn.college/linux-luminarium/paths/) 全部 8 个靶场关卡后，你将能够：

1. 彻底理解 Linux 文件系统的**单一树形结构**，清楚根目录 `/` 的地位，并能准确编写与识别**绝对路径（Absolute Path）**。
2. 理解每个运行中进程都拥有的**当前工作目录（Current Working Directory，`cwd`）**概念，熟练使用 `cd` 与 `pwd` 自由切换与核查所在位置，并读懂终端提示符（Prompt）中的路径信息。
3. 精准区分**隐式相对路径**（如 `challenge/run`）、**显式相对路径**（如 `./challenge/run` 与 `./run`）以及父目录符号 `..` 的解析规则，理解为什么 Linux 出于安全考量禁止在当前目录下用裸命令名直接运行程序。
4. 掌握 Linux **用户家目录（Home Directory）**与 Bash **波浪号展开（Tilde Expansion，`~`）**的底层执行时机，能够区分“Shell 展开前”和“程序接收到的真实参数”。
5. 在不依赖图形界面的纯终端环境中，独立定位、切换并执行任意位置的二进制程序，为后续使用 GDB、`strace` 与逆向分析脚本打牢路径基本功。

---

## 核心英文术语对照表

> [!NOTE]
> 在 Linux 终端报错、系统调用跟踪日志以及逆向工具输出中，路径相关术语几乎全部以英文出现。建议对照本表边练边记。

| 英文术语 | 中文含义 | 本课核心理解 |
| :--- | :--- | :--- |
| **Filesystem Tree** | 文件系统树 | Linux 将所有目录和文件组织成一棵以 `/` 为唯一顶点的倒挂树形结构 |
| **Root Directory (`/`)** | 根目录 | 整个 Linux 文件系统的最高起点，所有文件与子目录都直接或间接挂载在它之下 |
| **Directory** | 目录（文件夹） | 用于容纳其他子目录和文件的容器节点，在命令行中常简称为 dir |
| **Path** | 路径 | 描述如何沿目录树一步步定位到某个文件或目录的地址字符串，层级间用 `/` 分隔 |
| **Absolute Path** | 绝对路径 | 始终以根目录 `/` 开头的完整路径（如 `/challenge/run`），无论当前身处何地都指向同一目标 |
| **Relative Path** | 相对路径 | 不以 `/` 开头的路径，其真实位置取决于当前工作目录（`cwd`） |
| **Current Working Directory (`cwd`)** | 当前工作目录 | 每个进程当前“站立”的目录位置；Bash 提示符中 `$` 前方显示的就是它的当前值 |
| **Current Directory (`.`)** | 当前目录符号 | 每个目录中自带的特殊隐藏条目，单个点 `.` 显式指向当前所在目录本身 |
| **Parent Directory (`..`)** | 父目录 / 上级目录 | 每个目录中自带的特殊隐藏条目，两个点 `..` 指向当前目录的上一层目录 |
| **Explicit vs. Implicit Relative Path** | 显式 / 隐式相对路径 | 以 `./` 或 `../` 明确标出起点的称显式相对路径（如 `./challenge/run`）；省略 `./` 直接写子目录的称隐式相对路径（如 `challenge/run`） |
| **Naked / Bare Command Name** | 裸命令名 | 不含任何 `/` 的纯程序名（如 `run` 或 `ls`），Shell 只会在环境变量 `PATH` 中查找，不会自动搜索当前目录 |
| **Home Directory (`~`)** | 用户家目录 | 操作系统为每个用户分配的专属个人目录（在 pwn.college 中为 `/home/hacker`） |
| **Tilde Expansion** | 波浪号展开 | Bash 在启动目标程序之前，自动将未加引号的 `~` 替换为当前用户家目录绝对路径的机制 |
| **Shell Prompt** | 终端提示符 | 如 `hacker@dojo:~$`，依次展示当前用户名、主机名、当前工作目录与输入提示符号 |

---

## 一、Linux 文件系统是一棵“倒挂的树”：根目录与绝对路径

如果你以前主要使用 Windows，脑海里对磁盘的印象可能是彼此独立的 `C:\`、`D:\`、`E:\` 盘符。但在 Linux 世界里，**没有盘符概念**——整个文件系统是一棵完整的**倒挂树（Tree）**，所有的一切都从唯一的总起点开始，这个起点叫做**根目录（Root Directory）**，写作单个正斜杠 **`/`**。

根目录本身是一个目录，它下面可以包含文件和其他目录；子目录下面又可以继续嵌套更深层的目录和文件。我们要找到树上的任意一个目标，只需要把从起点出发、沿途必须钻进去的每一层目录按顺序写出来，中间用 **`/`** 隔开，这就构成了一条**路径（Path）**。

在 pwn.college 的 *Pondering Paths* 靶场环境中，这棵树的局部结构如下所示：

```mermaid
flowchart TD
    ROOT["/ (根目录 Root)"] --> PWN["pwn (第1关可执行程序)"]
    ROOT --> BIN["bin/ (基础系统程序目录)"]
    ROOT --> CHAL["challenge/ (靶场关卡默认目录)"]
    ROOT --> HOME["home/ (普通用户家目录总区)"]
    ROOT --> TMP["tmp/ (临时文件目录)"]

    BIN --> ECHO["echo (打印命令程序)"]
    CHAL --> RUN["run (第2至8关核心挑战程序)"]
    HOME --> HACKER["hacker/ (你的个人家目录 ~)"]
    TMP --> A["a/"]
    A --> B["b/"]
    B --> MYFILE["my_file (官方示例目标文件)"]
    B --> C["c/"]
```

请仔细区分路径中 `/` 的两种身份：
- **最开头的 `/`** 代表**根目录本身**；
- **路径中间的 `/`** 则是**分隔符（Delimiter）**，用来把一层层目录和最终的文件名隔开。

只要一条路径**以 `/` 开头**，它就是一条**绝对路径（Absolute Path）**。绝对路径就像完整的“省-市-区-街道-门牌号”邮寄地址：无论你此刻正站在文件系统树的哪一个角落，`/challenge/run` 永远唯一地指向根目录下 `challenge` 目录里的 `run` 程序。

在 Linux 终端里，想运行一个程序，最直接的办法就是把它的路径敲在命令行里并按回车。下面我们直接进入本模块的前两关实战。

---

### 1.1 关卡 1：`The Root`（调用根目录下的程序）

在 [pwn.college Pondering Paths](https://pwn.college/linux-luminarium/paths/) 中点击第一关 **The Root**，点击 **Start** 启动靶场容器后，可以通过网页内置的 **Terminal**（终端）、**Code**（VS Code 网页版）、**Desktop**，或者在绑定 SSH 公钥后通过 `ssh hacker@dojo.pwn.college` 登录靶场环境。

这一关中，出题人在根目录 `/` 下直接放置了一个名为 `pwn` 的可执行程序。只要我们通过它的绝对路径启动它，它就会把 Flag 打印出来：

```bash
# 直接输入绝对路径 /pwn 并回车，告诉 Shell：去根目录 / 下找到名为 pwn 的程序并运行它
/pwn
```

典型终端交互与输出如下：

```text
hacker@dojo:~$ /pwn
Correct! You invoked /pwn with its absolute path!
Here is your flag:
pwn.college{...}
```

> [!NOTE]
> pwn.college 每次启动关卡都会动态生成与你账号绑定的唯一 Flag（形如 `pwn.college{...}`），请务必亲自在在线靶场中运行并提交获取到的真实 Flag，本教材中所有输出示例均使用 `pwn.college{...}` 占位表示。

### 1.2 关卡 2：`Program and absolute paths`（多层嵌套的绝对路径）

从第二关开始，整个 pwn.college 平台的标准约定登场了：**绝大多数关卡程序都放在根目录下的 `challenge` 目录中**，目录路径是 `/challenge`。而在本关中，需要运行的程序名叫 `run`，因此它的绝对路径是 `/challenge/run`。

你可以把它逐层拆解成一句自然语言：
- 第一个 `/`：从根目录出发；
- `challenge`：进入根目录下的 `challenge` 子目录；
- 第二个 `/`：进入该目录内部；
- `run`：定位并执行里面的 `run` 文件。

在终端中执行：

```bash
# 调用根目录 / 下 challenge 目录内的 run 可执行程序
/challenge/run
```

典型终端交互与输出如下：

```text
hacker@dojo:~$ /challenge/run
Correct! You invoked /challenge/run with its absolute path!
Here is your flag:
pwn.college{...}
```

> [!TIP]
> **逆向视角衔接：绝对路径在二进制分析中的高频出现**
> 当你在后续阶段使用 `strings` 查看未知二进制文件的可读字符串，或使用 `strace` 跟踪程序执行了哪些系统调用时，最先映入眼帘的往往就是一堆绝对路径，例如：
> - `/lib64/ld-linux-x86-64.so.2`（64 位 Linux 程序的动态链接器加载路径）；
> - `/etc/passwd` 或 `/flag`（程序试图读取的系统配置或敏感文件）；
> - `/bin/sh`（二进制漏洞利用与反弹 Shell 中最常被 `execve()` 调用的绝对路径）。
> 看懂绝对路径，你才能在反编译代码里一眼判断出“这个程序到底想去系统里动哪个文件”。

---

## 二、进程“站在哪里”：当前工作目录（`cwd`）与 `cd` 导航

在前两关里，你可能压根没关心自己“现在位于哪个目录”，因为**绝对路径对当前位置免疫**——无论你在哪儿，敲 `/challenge/run` 结果都一模一样。但很快你会发现，在 Linux 操作系统底层，**每一个正在运行的进程（Process）都有一个专属的“落脚点”**，叫做**当前工作目录（Current Working Directory，简称 `cwd`）**。

你的终端里跑着一个名叫 `bash` 的 Shell 进程，它同样有自己的 `cwd`。仔细观察你每次登录 pwn.college 时看到的命令行提示符（Shell Prompt）：

```text
hacker@dojo:~$
│      │    │└─ 普通用户命令输入提示符（root 管理员为 #）
│      │    └── 当前工作目录（~ 代表家目录 /home/hacker）
│      └─────── 主机名（dojo）
└────────────── 当前用户名（hacker）
```

当你使用内置命令 **`cd`（change directory，切换目录）** 并传入一个目标目录路径作为参数时，你就改变了当前 `bash` 进程的 `cwd`，提示符里冒号 `:` 与 `$` 之间的路径也会立刻跟着变化：

```bash
# 使用 pwd（print working directory）打印当前所在位置的绝对路径
pwd

# 使用 cd 切换到 /tmp 目录
cd /tmp

# 再次用 pwd 核对当前工作目录，同时观察终端提示符的变化
pwd
```

典型终端输出：

```text
hacker@dojo:~$ pwd
/home/hacker
hacker@dojo:~$ cd /tmp
hacker@dojo:/tmp$ pwd
/tmp
```

除了指定绝对路径，`cd` 还有几个在日常终端操作和靶场解题中极其顺手的内置用法：

```bash
cd /var/log     # 切换到绝对路径 /var/log
cd ..           # 返回上一级父目录（例如从 /var/log 回到 /var）
cd /            # 直接回到最顶层的根目录 /
cd ~            # 回到当前用户的家目录（/home/hacker）
cd              # 不带任何参数直接敲 cd，同样会瞬间回到家目录
cd -            # 在“当前目录”和“上一次所在的目录”之间来回横跳
```

为什么靶场程序 `/challenge/run` 能知道你有没有 `cd` 到指定目录？这里藏着一个非常关键的操作系统机制：**子进程会默认继承父进程的当前工作目录**。当你在 `bash` 里执行 `cd /some/dir` 后，再启动 `/challenge/run`，新创建的 `run` 进程就会继承 `bash` 此刻的 `cwd`（也就是 `/some/dir`），接着它检查自己的 `cwd` 是否符合题目要求，就能判断你是否移动到位了！

### 2.1 关卡 3：`Position thy self`（定位到指定目录再运行）

在第三关 **Position thy self** 中，直接运行 `/challenge/run` 不会立刻给 Flag，而是会先“考考你”——它会在终端打印出一段提示，告诉你**当前必须先站在哪一个特定目录里**才能重新调用 `/challenge/run`。

标准操作流程分三步：
1. 先直接运行一次 `/challenge/run`，看清楚它要求的目标目录是什么；
2. 用 `cd` 切换到该目标目录；
3. 再次用绝对路径执行 `/challenge/run` 拿到 Flag。

```bash
# 第 1 步：先试跑一次，查看靶场给出的目标路径要求
/challenge/run

# 第 2 步：根据屏幕实际提示的目录切换过去（下面以 /usr/share/doc 为例，请以你终端实际输出为准）
cd /usr/share/doc

# 第 3 步：确认提示符已变更后，再次以绝对路径执行挑战程序
/challenge/run
```

典型终端交互示例：

```text
hacker@dojo:~$ /challenge/run
Incorrect...
You are not currently in the /usr/share/doc directory.
Please use the `cd` utility to change directory appropriately.
hacker@dojo:~$ cd /usr/share/doc
hacker@dojo:/usr/share/doc$ /challenge/run
Correct!
Here is your flag:
pwn.college{...}
```

### 2.2 关卡 4：`Position elsewhere`（连续 5 次精准切换）

第四关 **Position elsewhere** 的官方介绍非常干脆：**"Same thing, but 5 times!"**（同样的事情，做 5 遍！）。

本关会连续要求你切换 5 个不同的目标目录（每次具体目录路径由靶场动态指定）。每一次你只需要：
1. 仔细读清当前输出里要求的目标绝对路径；
2. 执行 `cd <目标路径>`（敲路径时善用键盘上的 **`Tab` 键自动补全**，既快又不容易拼错字母）；
3. 再次运行 `/challenge/run` 推进进度。

```bash
# 第 1 次运行：获知第 1 个目标目录
/challenge/run

# 按提示切换并重新运行（假设第 1 个目标是 /var/log，后续第 2~5 次依此类推）
cd /var/log
/challenge/run

# 每次成功后它会给出下一个新目录，重复 cd + /challenge/run 共 5 轮即可拿到 Flag
```

> [!WARNING]
> **常见坑点与避坑指南（新手最容易栽跟头的 4 处细节）**
> 1. **`cd` 和路径之间必须有空格**：写成 `cd/tmp` 或 `cd..` 会触发 `command not found`，命令名与参数之间必须用至少一个空格隔开（`cd /tmp`、`cd ..`）。
> 2. **切换目录与运行程序是两条独立的命令**：不要试图写成 `cd /tmp /challenge/run`——`cd` 只看第一个参数（某些 Shell 还会直接报错 `too many arguments`），正确做法是先回车执行 `cd /tmp`，再在下一行执行 `/challenge/run`。
> 3. **不能 `cd` 进一个普通文件**：`cd` 的目标必须是目录。如果你不小心敲了 `cd /challenge/run`，系统会立刻报错 `bash: cd: /challenge/run: Not a directory`。
> 4. **Linux 路径严格区分大小写**：`/Challenge/Run` 和 `/challenge/run` 在 Linux 眼里是完全不同的两个路径，敲错一个字母大小写就会提示 `No such file or directory`。

---

## 三、相对路径的核心逻辑：隐式相对路径、`.` 与 `..`、显式相对路径

现在我们已经把绝对路径和 `cd` 玩熟了。接下来进入本模块最核心、也是最容易让初学者困惑的知识块：**相对路径（Relative Path）**。

**定义非常简单**：凡是**不以 `/` 开头**的路径，都是相对路径。操作系统解析相对路径时，不会从根目录 `/` 出发，而是**从你的当前工作目录（`cwd`）出发**，沿着你给出的路径往下或往上找。

### 3.1 同一个文件，在不同 `cwd` 下的多种相对写法

让我们直接剖析 pwn.college 官方讲义里给出的经典案例：假设系统里有一个文件，它的绝对路径是 **`/tmp/a/b/my_file`**。随着你站在树上不同的节点，指向它的相对路径也会随之改变：

```text
目录树局部示意：
/
└── tmp/
    └── a/
        └── b/
            ├── my_file   <--- 目标文件：绝对路径永远是 /tmp/a/b/my_file
            └── c/
```

对照下表，感受“相对”二字的精髓：

| 你的当前工作目录（`cwd`） | 到达目标的路线思考 | 对应的相对路径 | 实际拼接解析结果 |
| :--- | :--- | :--- | :--- |
| `/` | 先钻进 `tmp`，再进 `a`，再进 `b`，找到 `my_file` | `tmp/a/b/my_file` | `/tmp/a/b/my_file` |
| `/tmp` | 已经在 `/tmp` 里了，只需往下进 `a` -> `b` -> `my_file` | `a/b/my_file` | `/tmp/a/b/my_file` |
| `/tmp/a/b` | 目标就在脚下，可直接指明当前目录里的 `my_file` | `my_file` 或 `./my_file` | `/tmp/a/b/my_file` |
| `/tmp/a/b/c` | 目标在上一层目录 `b` 里，先用 `..` 退回父目录，再找 `my_file` | `../my_file` | `/tmp/a/b/my_file` |

这里出现了两个 Linux 文件系统里极其重要的特殊目录项：
- **`.`（单个点）**：代表**当前目录本身**（Current Directory）；
- **`..`（两个点）**：代表**当前目录的父目录**（Parent Directory，即上一层目录）。

你甚至可以在任意目录里运行 `ls -a`（`-a` 表示显示包括 `.` 开头在内的所有隐藏项），亲眼看到每个目录里都真实存在着 `.` 和 `..` 这两个条目：

```bash
# 列出 /tmp 目录中的所有条目（包括以点号开头的隐藏条目 . 和 ..）
ls -a /tmp
```

典型输出（片段）：

```text
.  ..  ...
```

而且 `..` 可以连续叠加！比如你正站在 `/home/hacker` 里，想用相对路径访问 `/challenge/run`：
- 第一个 `..` 把你带到 `/home`；
- 第二个 `..` 把你带到 `/`；
- 再往下走 `challenge/run`，整条相对路径就是 **`../../challenge/run`**。

### 3.2 Bash 拿到你输入的命令后，到底怎么找程序？

在闯过第 5、6、7 关之前，必须先把 Bash 的命令查找决策树印在脑子里。下面这张流程图解释了为什么 `challenge/run` 能运行、`./run` 能运行，而单独敲一个 `run` 却会报错：

```mermaid
flowchart LR
    INPUT["用户输入命令字符串"] --> CHECK_START{"是否以 / 开头?"}
    CHECK_START -->|"是 (如 /challenge/run)"| ABS["按绝对路径直接查找并执行"]
    CHECK_START -->|"否"| CHECK_SLASH{"字符串内部是否包含 / ?"}
    CHECK_SLASH -->|"是 (如 challenge/run 或 ./run 或 ../a/b)"| REL["按相对路径从当前目录 cwd 解析并执行"]
    CHECK_SLASH -->|"否 (如 ls 或裸写的 run)"| PATH_LOOKUP["仅在 PATH 环境变量列出的系统目录中搜索"]
    PATH_LOOKUP -->|"找到 (如 /bin/ls)"| EXEC_OK["执行该系统命令"]
    PATH_LOOKUP -->|"未找到 (不会自动检查 cwd!)"| NOT_FOUND["报错: command not found"]
```

盯着中间那块菱形判断看三秒：**只要你输入的命令里包含哪怕一个 `/`**（不管是 `challenge/run`、`./challenge/run` 还是 `./run`），Bash 就立刻明白：“哦，用户给了我一个明确的文件路径！”于是它会老老实实按照路径去定位文件。可如果**连一个 `/` 都没有**（比如你在 `/challenge` 目录下直接敲 `run`），Bash 会把它当作“系统命令名”，只去 `PATH` 环境变量登记的系统目录（如 `/usr/bin`、`/bin` 等）里翻找，**绝对不会偷懒去当前目录里找**！

现在，带着这张决策树，我们一口气通关第 5、6、7 关。

### 3.3 关卡 5：`implicit relative paths, from /`（从根目录出发的隐式相对路径）

先看官方讲义给出的暖场例子：怎样站在 `/` 下，不用绝对路径 `/bin/echo`，而是用相对路径调用 `echo` 打印 `Hello`？

```bash
# 第 1 步：把当前工作目录切换到根目录 /
cd /

# 第 2 步：因为此刻 cwd 是 /，所以相对路径 bin/echo 就会被解析为 /bin/echo
bin/echo Hello
```

终端输出：

```text
hacker@dojo:~$ cd /
hacker@dojo:/$ bin/echo Hello
Hello
```

现在套用到第 5 关 **implicit relative paths, from /**：题目要求我们先将 `cwd` 切换到 `/`，然后使用**隐式相对路径**（不带开头 `/`，也不带开头 `./`，直接写子目录名）调用 `/challenge/run`：

```bash
# 第 1 步：切换到根目录 /
cd /

# 第 2 步：以隐式相对路径 challenge/run 调用程序（包含斜杠 /，但开头没有 / 也没有 ./）
challenge/run
```

典型终端交互与输出：

```text
hacker@dojo:~$ cd /
hacker@dojo:/$ challenge/run
Correct! You invoked /challenge/run using an implicit relative path from /!
Here is your flag:
pwn.college{...}
```

### 3.4 关卡 6：`explicit relative paths, from /`（从根目录出发的显式相对路径）

第 5 关中的 `challenge/run` 之所以叫“隐式（Implicit）”，是因为它把“从当前目录出发”这件事暗含在了写法里。而在实际工作中，为了消除一切歧义，工程师更常借助当前目录符号 **`.`**，写出**显式相对路径（Explicit Relative Path）**——用 **`./`** 明确宣告：“从我脚下这个当前目录开始往下找！”

在第 6 关 **explicit relative paths, from /** 中，同样先进入 `/`，但这次在路径前加上 `./`：

```bash
# 第 1 步：确保当前工作目录为根目录 /
cd /

# 第 2 步：使用 ./ 显式声明“当前目录”，调用 ./challenge/run
./challenge/run
```

典型终端交互与输出：

```text
hacker@dojo:~$ cd /
hacker@dojo:/$ ./challenge/run
Correct!
Here is your flag:
pwn.college{...}
```

### 3.5 关卡 7：`implicit relative path`（为什么不能直接敲 `run`，必须写 `./run`？）

假设你现在已经用 `cd /challenge` 走进了 `/challenge` 目录，`run` 程序就在你脚下。很多 Linux 零基础新手（尤其是习惯了 Windows CMD 的同学）会自然而然地直接敲下：

```bash
# 进入 /challenge 目录
cd /challenge

# 尝试直接用“裸文件名”运行当前目录里的 run —— 这会失败！
run
```

终端会毫不留情地泼你一盆冷水：

```text
hacker@dojo:/challenge$ run
bash: run: command not found
```

**为什么要设计得这么“反直觉”？这其实是 Linux 一项极其经典的安全防御设计！**

设想一个多用户共享的服务器，公共临时目录 `/tmp` 里人人都能放文件。如果 Linux 默认优先在当前目录找命令，攻击者只需要在 `/tmp` 里放一个名叫 `ls` 的恶意木马脚本。一旦系统管理员（`root`）进入 `/tmp` 想看看里面有什么文件，顺手敲了一个 `ls`，系统就会执行攻击者伪造的恶意 `./ls`，而不是正牌的系统命令 `/bin/ls`，整台服务器瞬间沦陷！

正因为 Linux **禁止**对裸命令名隐式搜索当前目录，当你真想运行就在当前目录下的某个程序（例如本关的 `run`，或者你自己刚用 `gcc` 编译出来的 `a.out`）时，必须通过 **`./`** 显式加上一个斜杠，向 Shell 明确表态：“我清楚自己在干什么，请运行**当前目录**下这个文件！”

因此，第 7 关 **implicit relative path** 的正确解法是：

```bash
# 第 1 步：切换到 /challenge 目录
cd /challenge

# 第 2 步：使用显式相对路径 ./run 执行当前目录内的程序
./run
```

典型终端交互与输出：

```text
hacker@dojo:~$ cd /challenge
hacker@dojo:/challenge$ ./run
Correct!
Here is your flag:
pwn.college{...}
```

> [!TIP]
> **逆向视角衔接：相对路径、`cwd` 与目录穿越漏洞（Path Traversal）**
> 掌握相对路径与 `cwd` 后，你在逆向与安全实战中会立刻避开两类高频难题，并看懂一类著名漏洞：
> 1. **为什么本地跑靶场二进制程序经常报“找不到文件”？** 很多 CTF 逆向题（CrackMe）在代码里用相对路径写了 `fopen("license.key", "r")`。如果你在 `/home/hacker` 目录下运行 `/tmp/crackme/app`，程序继承的 `cwd` 是 `/home/hacker`，它会去寻找 `/home/hacker/license.key` 而不是 `/tmp/crackme/license.key`！调试时务必先 `cd` 到程序所在目录，再 `./app` 或 `gdb ./app`。
> 2. **什么是目录穿越漏洞（Path Traversal）？** 许多存在漏洞的服务端程序会把用户输入直接拼接到基础目录后，例如 `"/var/www/uploads/" + user_input`。如果攻击者传入 `../../../../etc/passwd`，连续的 `..` 就会一路冲出原本的目录限制回到根目录 `/`，进而非法读取系统敏感文件！

---

## 四、家目录与波浪号展开：`~` 的魔法（`home sweet home`）

回顾我们刚打开终端时看到的提示符：

```text
hacker@dojo:~$
```

在第二章我们提到，这里的 **`~`**（英文叫 **Tilde**，波浪号）代表当前登录用户的**家目录（Home Directory）**。在标准 Linux 系统中，普通用户的家目录通常位于 `/home/<用户名>`；在 pwn.college 中，你的用户名是 `hacker`，所以你的家目录就是 **`/home/hacker`**。

更重要的是，`~` 不仅会显示在提示符里，**你还可以把它直接写进任意命令的路径参数里**！当你把 `~` 放在路径开头并按下回车时，Bash 会在真正启动目标程序**之前**，先悄悄执行一步**波浪号展开（Tilde Expansion）**，把 `~` 自动替换成 `/home/hacker`。

让我们用一个具体过程透视“你敲下去的字符”和“程序真正收到的参数”之间的差别：

```text
用户在终端输入:   /challenge/run  ~/a
                                  │
                  ┌───────────────┴───────────────┐
                  │  阶段 1：Bash 在执行前进行展开   │
                  │  原始参数文本长度 = 3 个字符    │
                  │  把 ~ 替换为 /home/hacker      │
                  └───────────────┬───────────────┘
                                  ▼
实际传给程序的参数: /challenge/run  /home/hacker/a
                                  │
                  ┌───────────────┴───────────────┐
                  │  阶段 2：/challenge/run 运行   │
                  │  收到的 argv[1] 是一条合法的    │
                  │  绝对路径，指向家目录内部文件！  │
                  └───────────────────────────────┘
```

### 4.1 关卡 8：`home sweet home`（用不超过 3 个字符表达家目录绝对路径）

第 8 关 **home sweet home** 的题目设计非常巧妙，专门用来验证你是否真正理解了“波浪号展开”的威力。

在这一关中，`/challenge/run` 会要求你传入一个文件路径作为命令行参数，它准备把 Flag 写入你指定的那个文件里，但同时设置了**三条严格约束**：
1. 传给程序的最终路径必须是一个**绝对路径**；
2. 该路径必须指向你**家目录（`/home/hacker`）内部**的某个文件；
3. **在 Shell 展开之前**，你输入的这个参数字符串长度**不能超过 3 个字符**！

我们来算一笔账：光 `/home/hacker` 就已经足足有 12 个字符了，再加上 `/a` 就是 14 个字符，直接手敲完整绝对路径铁定违反第 3 条长度限制！唯一的破局之道，就是利用波浪号 `~`：
- 展开前：`~/a` 恰好只有 **`~`、`/`、`a` 这 3 个字符**，完美满足长度限制；
- 展开后：Bash 自动把它变成 **`/home/hacker/a`**，既是绝对路径，又稳稳落在你的家目录中！

在终端中执行：

```bash
# 调用 /challenge/run，传入 ~/a 作为参数（展开前仅 3 个字符，展开后等价于 /home/hacker/a）
/challenge/run ~/a

# 如果程序只把 Flag 写入了目标文件而未直接打印，可以用 cat 查看该文件内容
cat ~/a
```

典型终端交互示例：

```text
hacker@dojo:~$ /challenge/run ~/a
Writing the file to /home/hacker/a!
...
hacker@dojo:~$ cat ~/a
pwn.college{...}
```

（小提示：这里的文件名不一定是 `a`，任何单字母如 `~/f`、`~/x` 都是 3 个字符，同样合法有效。）

> [!WARNING]
> **避坑指南：千万别给 `~` 加上引号，也别把 `~` 和 `/` 混为一谈！**
> 1. **引号会关闭波浪号展开**：如果你手抖写成了 `/challenge/run "~/a"` 或 `/challenge/run '~/a'`，Bash 会认为你要传递字面意义上的三个字符 `~`、`/`、`a`，**不会**把它替换成 `/home/hacker/a`！你可以随时在终端用 `echo ~/a` 和 `echo "~/a"` 亲眼验证两者区别。
> 2. **`~` 不是根目录 `/`**：`/` 是全系统所有用户共享的最高根节点；`~` 只是你个人专属的家目录 `/home/hacker`，它位于 `/` 下面两层。千万不要把 `cd ~` 和 `cd /` 搞混。

---

> [!TIP]
> **逆向视角衔接：区分“Shell 展开层”与“内核系统调用层”**
> 刚学逆向的同学在读 C 程序或分析 `execve()` 系统调用时，常会误以为程序自己能读懂 `~`。事实上，**Linux 内核和 C 标准库函数（如 `open("~/a", ...)`）根本不认识 `~`！** 识别并展开 `~`（以及下一阶段会学到的通配符 `*`、变量 `$HOME`）全都是 Shell（Bash）在调用内核 `execve` 之前替你完成的预处理。
> 当你在 GDB 或 `strace` 中跟踪一个进程时，你看到的永远是展开后的真实路径（如 `/home/hacker/a`）。此外，Linux 还在虚拟文件系统 `/proc` 中暴露了每个进程的实时状态：你随时可以用 `ls -l /proc/$$/cwd` 查看当前 Shell 进程（`$$` 表示自身 PID）的真实 `cwd` 符号链接——这套技巧在后续动态调试和分析恶意进程行为时极其有用！

---

## 五、全模块 8 关通关速查与本机安全复现实验

### 5.1 Pondering Paths 全部 8 关核心速查表

当你前往 [pwn.college/linux-luminarium/paths/](https://pwn.college/linux-luminarium/paths/) 刷关时，可以借助下表快速回顾每一关的考察点与解题思路：

| 关卡序号 | 官方关卡名 | 核心知识点 | 典型解法命令 | 关键注意事项 |
| :---: | :--- | :--- | :--- | :--- |
| 1 | `The Root` | 根目录 `/` 与最简绝对路径 | `/pwn` | 路径必须以 `/` 开头 |
| 2 | `Program and absolute paths` | 多层目录的绝对路径 | `/challenge/run` | 记住 pwn.college 默认目录 `/challenge` |
| 3 | `Position thy self` | `cd` 切换目录与进程 `cwd` | 先跑 `/challenge/run` 看目标，再 `cd <目标>` 后重跑 `/challenge/run` | `cd` 与运行程序必须分两步执行 |
| 4 | `Position elsewhere` | 熟练多轮 `cd` 导航 | 按每轮提示重复 5 次 `cd <目标>` + `/challenge/run` | 善用 `Tab` 补全路径，避免拼写错误 |
| 5 | `implicit relative paths, from /` | 隐式相对路径（无开头 `/` 和 `./`） | `cd /` 后执行 `challenge/run` | 确认提示符变为 `:/$` 再运行 |
| 6 | `explicit relative paths, from /` | 当前目录 `.` 与显式相对路径 | `cd /` 后执行 `./challenge/run` | `./` 显式指明从当前目录出发 |
| 7 | `implicit relative path` | 裸命令名安全限制与 `./run` | `cd /challenge` 后执行 `./run` | 直接敲 `run` 会报 `command not found` |
| 8 | `home sweet home` | 家目录 `/home/hacker` 与 `~` 展开 | `/challenge/run ~/a`（按需 `cat ~/a`） | 不能给 `~/a` 加引号，展开前长度需 `<= 3` |

### 5.2 本机离线沙盒实验：亲手复现全部路径规则

即使你暂时没有登录 pwn.college，也可以直接在你自己的 Linux（或 WSL / macOS）终端里运行下面这套完全安全的沙盒脚本。它会在 `/tmp/path_lab` 下搭建一个迷你靶场，带你一次体验绝对路径、隐式相对路径、显式相对路径、`..` 上级目录跳转、裸命令失败以及 `~` 展开的区别：

```bash
# 1. 在 /tmp 下创建嵌套测试目录，并生成一个用于实验的极简脚本程序
mkdir -p /tmp/path_lab/challenge /tmp/path_lab/other/sub

# 2. 写入一段会打印“自身被如何调用（$0）”以及“当前工作目录（$PWD）”的脚本
cat << 'EOF' > /tmp/path_lab/challenge/run
#!/usr/bin/env bash
echo "[+] 程序被调用时的路径写法 (\$0): $0"
echo "[+] 进程继承到的当前目录 (cwd) : $PWD"
EOF

# 3. 为该脚本赋予可执行权限（权限知识将在后续模块详细展开）
chmod +x /tmp/path_lab/challenge/run

# 4. 实验 A：使用绝对路径调用（无论此刻你在哪里都能成功）
/tmp/path_lab/challenge/run

# 5. 实验 B：切换到 /tmp/path_lab，使用隐式相对路径与显式相对路径调用
cd /tmp/path_lab
challenge/run
./challenge/run

# 6. 实验 C：切换到深层兄弟目录，使用 .. 向上回溯调用
cd /tmp/path_lab/other/sub
../../challenge/run

# 7. 实验 D：进入目标所在目录，对比裸名 run（失败）与 ./run（成功）
cd /tmp/path_lab/challenge
run
./run

# 8. 实验 E：对比未加引号与加引号时的波浪号 ~ 展开差异
echo "未加引号展开结果:" ~/a
echo "加上双引号的结果:" "~/a"

# 9. 实验结束后清理临时目录并回到家目录
cd ~
rm -rf /tmp/path_lab
```

执行完上面步骤后，典型终端输出如下（其中用户名 `hacker` 会显示为你本机的实际用户名）：

```text
[+] 程序被调用时的路径写法 ($0): /tmp/path_lab/challenge/run
[+] 进程继承到的当前目录 (cwd) : /home/hacker
[+] 程序被调用时的路径写法 ($0): challenge/run
[+] 进程继承到的当前目录 (cwd) : /tmp/path_lab
[+] 程序被调用时的路径写法 ($0): ./challenge/run
[+] 进程继承到的当前目录 (cwd) : /tmp/path_lab
[+] 程序被调用时的路径写法 ($0): ../../challenge/run
[+] 进程继承到的当前目录 (cwd) : /tmp/path_lab/other/sub
bash: run: command not found
[+] 程序被调用时的路径写法 ($0): ./run
[+] 进程继承到的当前目录 (cwd) : /tmp/path_lab/challenge
未加引号展开结果: /home/hacker/a
加上双引号的结果: ~/a
```

仔细看每一行 `$0` 的输出！你会惊喜地发现：**哪怕执行的是硬盘上的同一个文件，你在命令行里输入的是绝对路径、`challenge/run`、`./run` 还是 `../../challenge/run`，程序自己通过 `$0`（对应 C 语言的 `argv[0]`）都能精准感知到你刚才究竟是怎么调用它的**——这正是 pwn.college 第 1、2、5、6、7 关能够校验你“到底用的是绝对路径、隐式相对路径还是显式相对路径”的底层秘密！

---

## 课后动手小练习

### 练习 1：人脑路径解析器（绝对路径、相对路径与 `..` 化简）

假设某台 Linux 机器上存在以下真实路径：
- `/opt/tools/gdb`
- `/opt/samples/crackme1/bin/app`
- `/home/hacker/notes.txt`

请先不动电脑，在草稿纸上写出下面 4 个问题的答案：
1. 如果你的当前工作目录（`cwd`）是 `/opt/samples/crackme1`，请写出运行 `app` 的**隐式相对路径**和**显式相对路径**。
2. 如果你的当前工作目录（`cwd`）是 `/opt/samples/crackme1/bin`，请写出指向 `/opt/tools/gdb` 的**最短相对路径**。
3. 下面这条看起来很绕的路径最终等价于哪一条最简绝对路径？
   `/opt/samples/./crackme1/bin/../../tools/../samples/crackme1/bin/app`
4. 如果你是 `hacker` 用户，此刻位于 `/var/log`，且想在不 `cd` 的前提下查看家目录里的 `notes.txt`，用 `cat` 命令写出最简短的调用方式（不能超过 15 个字符）。

<details>
<summary>点击查看参考答案与解析</summary>

1. **当前目录为 `/opt/samples/crackme1` 时运行 `app`**：
   - 隐式相对路径：`bin/app`
   - 显式相对路径：`./bin/app`
2. **从 `/opt/samples/crackme1/bin` 到 `/opt/tools/gdb` 的最短相对路径**：
   - `../../../tools/gdb`
   - **推演过程**：第一个 `..` 回到 `/opt/samples/crackme1`，第二个 `..` 回到 `/opt/samples`，第三个 `..` 回到 `/opt`，再向下进入 `tools/gdb`。
3. **化简路径 `/opt/samples/./crackme1/bin/../../tools/../samples/crackme1/bin/app`**：
   - 逐步消去 `.`（原地不动）和 `目录/..`（退回上一级）：
     - 去掉 `.`：`/opt/samples/crackme1/bin/../../tools/../samples/crackme1/bin/app`
     - `crackme1/bin/../..` 连续退回两级，回到 `/opt/samples`：`/opt/samples/tools/../samples/crackme1/bin/app`
     - `tools/..` 相互抵消，仍在 `/opt/samples`：`/opt/samples/samples/crackme1/bin/app`
   - **最终结果**：`/opt/samples/samples/crackme1/bin/app`（注意！这里比原目标多了一层 `samples`，因为前面只退回了 `crackme1/bin` 两级，并没有退回 `samples` 那一级——在分析目录穿越漏洞或阅读混淆路径时，切记要一层层数清 `..` 的个数！）
4. **在 `/var/log` 下用最简命令读取 `/home/hacker/notes.txt`**：

```bash
# 利用波浪号展开，总共只需 15 个字符：cat ~/notes.txt
cat ~/notes.txt
```

</details>

---

### 练习 2：为什么 `argv[0]` 会泄露你的调用路径？（Python / Shell 实测）

我们在第五章看到，靶场程序能区分你用的是 `/challenge/run`、`challenge/run` 还是 `./challenge/run`。请用你在 CS50P 学过的 Python，编写一个极简脚本 `who_called_me.py`（存放在 `/tmp/demo/who_called_me.py`），打印出：
1. `sys.argv[0]`（脚本被调用时的路径形式）；
2. `os.getcwd()`（进程继承到的当前工作目录）；
3. `os.path.abspath(sys.argv[0])`（由当前目录与调用路径共同计算出的绝对路径）。

然后分别从 `/`、`/tmp`、`/tmp/demo` 三个目录，用绝对路径、隐式相对路径和显式相对路径各运行它一次，观察三项输出的变化！

<details>
<summary>点击查看参考答案与解析</summary>

先创建目录并写入 `who_called_me.py`：

```python
# /tmp/demo/who_called_me.py：观察程序如何感知自身调用路径与 cwd
import os
import sys


def main():
    # sys.argv[0] 保存了调用脚本时传入的路径字符串
    invoked_as = sys.argv[0]
    # os.getcwd() 返回当前进程从父进程（Bash）继承的当前工作目录
    current_cwd = os.getcwd()
    # os.path.abspath() 会把相对路径结合 cwd 归一化为标准绝对路径
    resolved_abs = os.path.abspath(invoked_as)

    print(f"调用写法 (argv[0]) : {invoked_as}")
    print(f"当前目录 (cwd)     : {current_cwd}")
    print(f"解析后的绝对路径   : {resolved_abs}")
    print("-" * 45)


if __name__ == "__main__":
    main()
```

在终端中从不同目录测试运行：

```bash
# 准备目录并把上面代码保存为 /tmp/demo/who_called_me.py 后，执行以下测试：
cd /
python3 /tmp/demo/who_called_me.py      # 绝对路径
python3 tmp/demo/who_called_me.py       # 隐式相对路径（从 / 出发）

cd /tmp
python3 ./demo/who_called_me.py         # 显式相对路径（从 /tmp 出发）

cd /tmp/demo
python3 ./who_called_me.py              # 显式相对路径（从当前目录出发）
```

**典型输出**：

```text
调用写法 (argv[0]) : /tmp/demo/who_called_me.py
当前目录 (cwd)     : /
解析后的绝对路径   : /tmp/demo/who_called_me.py
---------------------------------------------
调用写法 (argv[0]) : tmp/demo/who_called_me.py
当前目录 (cwd)     : /
解析后的绝对路径   : /tmp/demo/who_called_me.py
---------------------------------------------
调用写法 (argv[0]) : ./demo/who_called_me.py
当前目录 (cwd)     : /tmp
解析后的绝对路径   : /tmp/demo/who_called_me.py
---------------------------------------------
调用写法 (argv[0]) : ./who_called_me.py
当前目录 (cwd)     : /tmp/demo
解析后的绝对路径   : /tmp/demo/who_called_me.py
---------------------------------------------
```

**逆向启示**：在 Linux 二进制程序（ELF）里，C 语言的 `main(int argc, char *argv[])` 与上面的 `sys.argv` 完全同理。有些反调试或防篡改程序会检查 `argv[0]`（例如确认自己是否被改名或以特定方式启动），有些工具（如 `busybox`）甚至会根据 `argv[0]` 的文件名决定自己扮演 `ls`、`cat` 还是 `sh`！

</details>

---

### 练习 3：逆向热身——编写命令行路径体检工具 `path_inspect.py`

在编写自动化逆向辅助脚本或批量分析样本时，经常需要分辨用户传入的路径属于“绝对路径”还是“相对路径”，以及它展开 `~` 并消除 `.` / `..` 后到底指向哪里。

请编写 `path_inspect.py`，接收一个命令行参数（注意：如果你想测试未展开的 `~`，在命令行传参时可以故意用单引号包住，例如 `python3 path_inspect.py '~/a/../b'`），输出以下信息：
- 原始收到的参数字符串；
- 经 `os.path.expanduser()` 展开 `~` 后的路径；
- 判断该路径属于“绝对路径”、“显式相对路径（以 `./` 或 `../` 开头）”还是“隐式相对路径”；
- 经 `os.path.abspath()` 归一化后的标准绝对路径，以及该目标当前是否存在（`os.path.exists()`）。

<details>
<summary>点击查看参考答案与解析</summary>

```python
# path_inspect.py：Linux 路径分类与归一化体检脚本
import os
import sys


def classify_path(raw_path: str) -> str:
    """根据开头特征判断路径类型（检查的是传入程序时的原始写法）"""
    if raw_path.startswith("/"):
        return "绝对路径 (Absolute Path)"
    if raw_path.startswith("./") or raw_path.startswith("../") or raw_path in (".", ".."):
        return "显式相对路径 (Explicit Relative Path)"
    if raw_path.startswith("~"):
        return "未展开的家目录简写 (Unexpanded Tilde Path)"
    return "隐式相对路径 (Implicit Relative Path)"


def main():
    if len(sys.argv) != 2:
        sys.exit("用法: python3 path_inspect.py <path>")

    raw = sys.argv[1]
    # 手动在 Python 内部模拟 Bash 的波浪号展开
    expanded = os.path.expanduser(raw)
    # 结合当前工作目录消除所有 . 与 ..，得到标准绝对路径
    normalized = os.path.abspath(expanded)
    exists = os.path.exists(normalized)

    print(f"当前工作目录 (cwd) : {os.getcwd()}")
    print(f"收到的原始参数     : {raw}")
    print(f"原始写法分类       : {classify_path(raw)}")
    print(f"展开 ~ 后路径      : {expanded}")
    print(f"归一化绝对路径     : {normalized}")
    print(f"目标是否存在       : {'是 (Exists)' if exists else '否 (Not Found)'}")


if __name__ == "__main__":
    main()
```

**终端实测对比（重点观察给 `~` 加引号和不加引号的区别）**：

```bash
# 情况 1：不加引号，Bash 会抢在 Python 启动前把 ~/.. 展开
python3 path_inspect.py ~/..

# 情况 2：加上单引号，阻止 Bash 展开，把字面上的 '~/..' 交给 Python 自己处理
python3 path_inspect.py '~/..'

# 情况 3：测试一个包含 .. 的相对路径
cd /tmp
python3 /home/hacker/path_inspect.py ../bin/echo
```

**典型输出（情况 1 vs 情况 2）**：

```text
# 情况 1（Bash 已提前展开，Python 拿到的是绝对路径 /home/hacker/..）
当前工作目录 (cwd) : /home/hacker
收到的原始参数     : /home/hacker/..
原始写法分类       : 绝对路径 (Absolute Path)
展开 ~ 后路径      : /home/hacker/..
归一化绝对路径     : /home
目标是否存在       : 是 (Exists)

# 情况 2（单引号阻断了 Bash 展开，Python 收到了字面字符 ~/..）
当前工作目录 (cwd) : /home/hacker
收到的原始参数     : ~/..
原始写法分类       : 未展开的家目录简写 (Unexpanded Tilde Path)
展开 ~ 后路径      : /home/hacker/..
归一化绝对路径     : /home
目标是否存在       : 是 (Exists)
```

通过这一正一反两次实测，你就彻底打通了“Shell 层展开”与“程序内部路径解析”之间的界限！

</details>

<!-- NEXT_STEP_NAV_START -->
---

> ⬅️ 上一课：[Hello Hackers —— 初识 Linux 命令行、参数与历史记录](./04-dojo-hello-hackers.md) ｜ 📖 [本课目录](./README.md) ｜ ➡️ 下一课：[Comprehending Commands（掌握常用 Linux 命令）](./06-dojo-comprehending-commands.md)
