# 视频课 1：Linux Luminarium - 1  The Command Line

> 📍 **当前位置**：[首页](../../README.md) › [🧭 通关向导](../../LEARNING-PATH.md) › [阶段 0](../README.md) › [0.3 Linux 命令行实操（Linux Luminarium）](./README.md) › 第 1 / 20 课

> | 项目 | 内容 |
> | :--- | :--- |
> | **所属阶段** | [阶段 0：通用打底——Python、计算机通识与 Linux](../README.md) |
> | **所属课程** | [0.3 Linux 命令行实操 — pwn.college Linux Luminarium](./README.md)（第 1 / 20 课） |
> | **原视频/课程链接** | [Linux Luminarium - 1  The Command Line（7:35）](https://www.youtube.com/watch?v=g_85EVO3IC0&list=PL-ymxv0nOtqqRAz1x90vxNbhmSkeYxHVC&index=3) |
> | **官方参考资料** | [pwn.college Linux Luminarium 靶场主页](https://pwn.college/linux-luminarium/) ｜ [Hello Hackers 模块](https://pwn.college/linux-luminarium/hello/) ｜ [Comprehending Commands 模块](https://pwn.college/linux-luminarium/commands/) |
> | **前置知识** | 零基础可学，只需浏览器访问 pwn.college（或使用任意本地 Linux / WSL2 / macOS 终端） |
> | **资料溯源** | 基于 pwn.college Linux Luminarium 视频课 1（The Command Line）与官方 Dojo 靶场模块（Hello Hackers、Comprehending Commands）讲义系统整理编写 |

---

## 本节学习目标

学完这一课，你将能够：

1. 准确区分 **Terminal（终端）**、**Shell（命令行解释器）** 与 **OS Kernel（操作系统内核）** 的职责，理解为什么二进制逆向与安全研究以 Linux 命令行作为主战场。
2. 看懂 Linux **命令提示符（Prompt）** `hacker@dojo:~$` 的每一部分含义，一眼识别当前用户名、主机名、工作目录标记以及普通用户（`$`）与管理员（`#`）权限状态。
3. 掌握 Shell 对输入行的解析逻辑，能够清晰区分 **命令（Command）**、**选项（Option / Flag）** 与 **参数（Argument）**，并避免空格切分和大小写敏感引发的常见错误。
4. 熟练运行 `whoami`、`echo`、`cat`、`clear`、`history` 等入门命令，掌握 `cat` 的单文件读取、多文件拼接与无参数交互回显三种用法。
5. 掌握命令历史翻阅、反向搜索、Tab 自动补全以及 `Ctrl+C` / `Ctrl+D` 等高频终端快捷键，并明确进入 pwn.college 17 个实战模块前的完整学习路线。

---

## 核心英文术语对照表

> [!NOTE]
> Linux 系统的命令帮助文档、报错提示以及后续的调试器（如 GDB）全部是英文输出。把下面这些高频基础术语和它们的实际含义一一对应起来，能大幅降低你阅读终端报错的门槛。

| 英文术语 | 中文含义 | 本课核心理解 |
| :--- | :--- | :--- |
| **Command Line (CLI)** | 命令行界面 | 通过输入纯文本指令与计算机交互的操作方式，与图形界面（GUI）相对 |
| **Terminal** | 终端（模拟器） | 屏幕上接收你键盘敲击并显示文字输出的窗口程序，本身不负责解释命令 |
| **Shell** | 命令行解释器 | 运行在终端内部的程序（如 `bash`），负责读取提示符后的文本、解析并调用命令 |
| **Prompt** | 命令提示符 | Shell 打印出的等待输入标记，例如 `hacker@dojo:~$` |
| **Username** | 用户名 | 当前登录系统的账号身份，在 pwn.college 靶场中默认为 `hacker` |
| **Hostname** | 主机名 | 当前 Shell 所在计算机或容器的网络名称，便于区分多台机器 |
| **Root / Superuser** | 超级管理员 | Linux 系统中权限最高的管理员账号，其提示符末尾通常显示为 `#` |
| **Command** | 命令 | 命令行中排在最前面的第一个词，指定要执行的程序或 Shell 内置指令 |
| **Argument** | 参数 | 跟在命令后面、以空白字符分隔的附加输入数据（例如文件名、要打印的文本） |
| **Option / Flag** | 选项 / 开关 | 通常以 `-` 或 `--` 开头的特殊参数，用于微调命令的运行行为（如 `-n`、`--help`） |
| **Case-Sensitive** | 大小写敏感 | 严格区分英文字母大小写的规则，Linux 中 `hello` 与 `HELLO` 完全不同 |
| **Concatenate (`cat`)** | 串联 / 拼接 | `cat` 命令的全称来源，可将单个或多个文件的内容依次连续输出到终端 |
| **Command History** | 命令历史 | Shell 自动记录的历史输入列表，可通过方向键、`history` 或 `Ctrl+R` 快速复用 |
| **SIGINT / EOF** | 中断信号 / 文件结束符 | 分别对应 `Ctrl+C`（强制中止运行中的命令）与 `Ctrl+D`（通知程序输入已结束） |

---

## 一、为什么学逆向必须先过命令行这一关？

日常使用 Windows 或 macOS 时，我们习惯了用鼠标点击图标、打开文件夹、拖拽窗口，这种交互方式叫做 **GUI（Graphical User Interface，图形用户界面）**。图形界面上手直观，但它把操作系统底层的执行细节隐藏在了按钮和菜单背后。

一旦进入软件工程、Linux 系统管理以及逆向工程领域，**CLI（Command-Line Interface，命令行界面）** 的优势就会立刻凸显出来：

1. **精确可控**：图形界面只能做开发者预先画好按钮的事；命令行允许你通过精确组合命令、选项和参数，直接控制程序的每一个行为细节。
2. **可组合、可自动化**：多个单一功能的 Linux 命令可以像积木一样拼装起来（后续模块会学到管道与脚本），几秒钟就能批量分析成百上千个二进制样本。
3. **无界面的远程实战环境**：绝大多数服务器、云主机、Docker 容器和攻防靶场（包括 pwn.college Dojo）底层都是无图形桌面的 Linux，只有一条命令行通道（如网页终端或 SSH）可供操作。

### 1.1 分清三个最容易混淆的概念：Terminal、Shell 与 Kernel

初学者常常把“黑框框”统称为命令行，但在技术上，你敲下一条指令并看到结果，背后其实是三层组件在接力协作：

- **Terminal（终端 / 终端模拟器）**：它是你看到的那个黑底白字的窗口（例如 Ubuntu 的 GNOME Terminal、VS Code 内置终端或 pwn.college 网页里的 Terminal）。它只负责“把你的键盘输入传进去”和“把返回的字符串画到屏幕上”。
- **Shell（外壳 / 命令行解释器）**：当你打开终端时，终端内部会自动启动一个 Shell 程序——在绝大多数 Linux 发行版和 pwn.college 靶场中，默认的 Shell 是 **Bash（Bourne-Again SHell）**。Shell 负责打印提示符、读懂你输入的命令与参数、找到对应的程序并交给操作系统去运行。
- **OS Kernel（操作系统内核）**：真正掌管 CPU、内存、硬盘文件和权限检查的底层管家。当 Shell 决定运行某个外部命令时，会请求 Linux 内核创建进程并真正执行它。

整个交互过程是一个周而复始的“读取 → 解析 → 执行 → 打印 → 等待下一条”的循环（常称为 **REPL** 循环）：

```mermaid
flowchart LR
    A["用户在 Terminal 输入文本并按 Enter"] --> B["Shell 读取整行并拆分为命令与参数"]
    B --> C["Shell 请求 Linux Kernel 启动目标程序"]
    C --> D["程序执行完毕并将结果输出到 Terminal"]
    D --> E["Shell 重新打印 Prompt 等待下一条指令"]
    E -.-> A
```

> [!TIP]
> **逆向视角衔接 1：为什么命令行是二进制逆向的“大本营”？**
> 在后续阶段分析 Linux 可执行文件（ELF）时，你会频繁在终端里调用 `file`、`strings`、`readelf`、`objdump`、`gdb` 等命令行分析工具，并用 Python 编写自动化解密与漏洞利用脚本。更直接的是，绝大多数逆向练习题（CrackMe）和 CTF 靶场程序本身就是**命令行程序**——它们没有按钮，完全依靠你从终端传入命令行参数或标准输入来触发内部校验逻辑。把命令行用得像母语一样顺手，后面的静态反编译和动态调试才会事半功倍。

---

## 二、读懂命令提示符（Prompt）：`hacker@dojo:~$`

当你启动 pwn.college 的 Linux Luminarium 终端时，屏幕上最先映入眼帘的通常是一行类似这样的文字：

```text
hacker@dojo:~$
```

在英文教材中，这一小段等待你输入命令的前缀叫做 **Prompt（命令提示符）**。它不只是装饰，而是 Shell 实时向你汇报的“当前状态仪表盘”。我们把它逐段拆开来看：

```text
hacker   @   dojo   :   ~   $
──────   ─   ────   ─   ─   ─
  │      │    │     │   │   └── 权限标识：$ 表示普通用户，# 表示 root 管理员
  │      │    │     │   └────── 当前工作目录：~ 代表当前用户的家目录 (Home)
  │      │    │     └────────── 分隔符（分隔主机名与路径）
  │      │    └──────────────── 主机名 (Hostname)：当前 Shell 所在的机器/容器名
  │      └───────────────────── 分隔符（读作 "at"，表示“在某台机器上”）
  └──────────────────────────── 用户名 (Username)：当前登录的用户账号
```

逐一理解这几个字段：

1. **用户名（`hacker`）**：表明你是谁。在 pwn.college 的 Dojo 环境中，你的默认账号统一叫 `hacker`。如果你在本机 Ubuntu 或 WSL 上打开终端，这里会显示你自己创建的用户名。
2. **主机名（`dojo`）**：表明你此刻连在哪台机器上。对于每天需要同时登录十几台服务器的运维人员或安全研究员来说，主机名能防止你在生产服务器上误敲测试命令。在 pwn.college 的真实关卡里，主机名通常会根据你正在挑战的题目名动态生成，方便你确认自己处于哪一关。
3. **当前工作目录（`~`）**：波浪号 `~` 是 Linux 中的一个快捷符号，代表“当前用户的家目录（Home Directory）”，对于 `hacker` 用户来说通常对应 `/home/hacker`。关于完整目录树和路径跳转，我们会在下一课《视频课 2：The File System》里系统展开。
4. **权限符号（`$` 与 `#`）**：这是**安全学习者最应该铭记的符号**！
   - 末尾为 **`$`** 时，表示你当前是一个**非管理员（普通）用户**，权限受到操作系统严格限制（比如不能随意读取受保护的系统文件）。
   - 末尾为 **`#`** 时，表示你当前是 **root（超级管理员）**，拥有整台机器的最高权限。在 pwn.college 后续的二进制漏洞利用与提权（Privilege Escalation）模块中，当你成功攻破目标程序、看到提示符从 `$` 变成 `#` 的那一刻，就意味着你赢得了这场攻防战！

### 2.1 运行你的第一条命令：`whoami`

看到提示符闪烁时，就可以敲下命令并按回车（`Enter`）执行。最直观的入门命令是 `whoami`（字面意思就是“我是谁”），它的功能非常简单——把当前有效的用户名打印到终端上：

```bash
# 运行 whoami 命令，查询当前 Shell 会话的用户名
whoami
```

在 pwn.college Dojo 终端中的典型交互过程如下：

```text
hacker@dojo:~$ whoami
hacker
hacker@dojo:~$
```

请仔细观察最后一行：当 `whoami` 执行完毕并退出后，Shell 会**自动重新打印一次提示符** `hacker@dojo:~$`。这个现象非常重要——只要提示符重新出现，就说明上一条命令已经结束，终端现在空闲并准备好接受下一条命令了；如果提示符迟迟没有回来，通常说明上一条命令还在运行，或者正在等待你的键盘输入。

### 2.2 牢记铁律：Linux 严格区分大小写（Case-Sensitive）

与 Windows 命令行对大小写相对宽容不同，Linux 中的**命令名、选项名、文件名和目录名全部严格区分大小写**。

在 pwn.college `Hello Hackers` 模块的第一关（`Intro to Commands`）中，官方就特意强调：`hello` 与 `HELLO` 在 Linux 眼里是两个完全不同的词。如果你把小写的 `whoami` 错打成大写的 `WHOAMI`：

```bash
# 错误示范：Linux 命令区分大小写，不存在大写的 WHOAMI 命令
WHOAMI
```

Shell 会直接给出报错：

```text
bash: WHOAMI: command not found
```

这条 `command not found` 是你在 Linux 中最常遇到的报错之一，它的含义很直白：Shell 找遍了所有预设的程序目录，也没找到名为 `WHOAMI` 的可执行命令。以后一看到这个报错，第一时间检查三件事：**拼写有没有打错、大小写对不对、以及命令和参数之间有没有漏掉空格**。

---

## 三、命令的解剖学：Command、Options 与 Arguments

只敲单个单词的命令（如 `whoami`、`clear`）能力有限。绝大多数时候，我们需要告诉命令“**要处理什么数据**”以及“**按什么方式处理**”。

当你输入一整行文本并按下回车时，Shell 会先对这一行做**词法切分（Parsing / Word Splitting）**：默认按空白字符（空格、制表符）把整行文字切成一个个独立的词（Token）：

- **第 1 个词**永远被识别为 **Command（命令）**；
- **后面的所有词**统称为 **Arguments（参数）**，即传递给这个命令的附加数据；
- 其中以单短横线 `-` 或双短横线 `--` 开头的特殊参数，习惯上称为 **Options（选项）** 或 **Flags（标志/开关）**，用来改变命令的默认行为。

用一张结构图可以一目了然地看懂标准 Linux 命令的组成：

```text
echo    -n    "Hello Hackers!"
────    ──    ────────────────
 │      │            │
 │      │            └── 普通参数 (Argument)：要输出的文本内容
 │      └─────────────── 选项 (Option / Flag)：控制不输出末尾换行符
 └────────────────────── 命令 (Command)：要执行的程序或内置命令名
```

### 3.1 用 `echo` 彻底理解“参数切分”

`echo`（回声）是 pwn.college `Intro to Arguments` 关卡使用的教学命令，它的工作简单到极致：**把收到的所有参数原样“回声”打印到终端上**。通过对比下面几组命令，你可以亲眼看到 Shell 切分参数的真实规则：

```bash
# 1. 传入 1 个参数：命令是 echo，参数 1 是 Hello
echo Hello

# 2. 传入 2 个参数：命令是 echo，参数 1 是 Hello，参数 2 是 Hackers!
echo Hello Hackers!

# 3. 多个连续空格会被 Shell 当作分隔符折叠掉，echo 实际仍只收到 2 个参数
echo Hello     Hackers!

# 4. 用双引号包裹后，整段内容（包含中间的 5 个空格）会作为“单个参数”传给 echo
echo "Hello     Hackers!"
```

把上面 4 条命令依次在终端运行，观察终端输出：

```text
hacker@dojo:~$ echo Hello
Hello
hacker@dojo:~$ echo Hello Hackers!
Hello Hackers!
hacker@dojo:~$ echo Hello     Hackers!
Hello Hackers!
hacker@dojo:~$ echo "Hello     Hackers!"
Hello     Hackers!
```

请注意第 3 条和第 4 条输出的关键差别：

- 第 3 条 `echo Hello     Hackers!` 中，Shell 看到空格就切词，连续 5 个空格被视作同一处分隔符，因此 `echo` 实际收到的是两个干净的单词 `Hello` 和 `Hackers!`，打印时只在它们中间补一个空格。
- 第 4 条 `echo "Hello     Hackers!"` 中，双引号告诉 Shell：“引号里面是一个整体，别按空格切开！”于是 `echo` 收到了 1 个完整参数，原封不动地保留了中间的 5 个空格。

> [!WARNING]
> **常见坑点与避坑指南：新手敲命令最容易踩的 4 个雷区**
> 1. **漏敲命令和参数之间的空格**：例如把 `cat /flag` 敲成 `cat/flag`。Shell 不会帮你猜断句，它会把 `cat/flag` 整体当成一个不存在的路径/命令而报错 `No such file or directory`。
> 2. **把教材里的提示符也一起复制进终端**：看到教材写着 `hacker@dojo:~$ whoami`，切忌整行复制！`hacker@dojo:~$` 是系统打印给你的提示符，你真正要输入并运行的只有后面的 `whoami`。
> 3. **参数包含空格却忘记加引号**：如果有一个文件叫 `my flag.txt`，直接敲 `cat my flag.txt` 会让 Shell 把它拆成 `my` 和 `flag.txt` 两个文件并双双报错找不到；正确写法是 `cat "my flag.txt"`。
> 4. **大小写混淆或混入中文全角标点**：命令行中的所有空格、短横线 `-`、引号 `"` 和斜杠 `/` 必须是**英文半角字符**；输入法误开中文导致打出全角引号 `“”` 或破折号，命令会立刻报语法或找不到文件错误。

### 3.2 短选项（`-`）与长选项（`--`）

选项本质上是命令自己约定好的特殊参数，通常分为两种风格：

1. **短选项（Short Option）**：单短横线加单个字母，例如 `echo -n`（不输出末尾换行符）、`ls -l`（以详细列表格式列出文件）、`ls -a`（显示隐藏文件）。许多命令还允许把多个无参短选项合并在一起写，比如 `ls -l -a` 等价于 `ls -la`。
2. **长选项（Long Option）**：双短横线加完整英文单词，可读性更强，几乎所有 GNU Linux 命令都支持 `--help`（查看帮助信息）和 `--version`（查看版本号）。

我们实际跑一组命令感受选项的作用：

```bash
# 查看 whoami 的命令行帮助文档（长选项 --help）
whoami --help

# 使用短选项 -n 让 echo 输出完字符串后不换行（注意下一行提示符会紧贴在后面）
echo -n "No newline here"
```

典型终端输出如下：

```text
hacker@dojo:~$ whoami --help
Usage: whoami [OPTION]...
Print the user name associated with the current effective user ID.
Same as id -un.

      --help        display this help and exit
      --version     output version information and exit
...
hacker@dojo:~$ echo -n "No newline here"
No newline herehacker@dojo:~$
```

你看，使用 `echo -n` 之后，输出末尾没有换行符，导致下一个提示符 `hacker@dojo:~$` 直接紧挨在了 `No newline here` 后面！这也直观地验证了：默认情况下，`echo` 在打印完你的内容后，会自动在末尾悄悄补一个换行符 `\n`。

> [!TIP]
> **逆向视角衔接 2：Shell 的参数切分直通 C 程序的 `argc` 和 `argv`！**
> 当你在终端运行一个自己写或待逆向的 C/C++ 程序（例如 `./crackme -v "secret key"`）时，Shell 切分出来的每一个词，都会由 Linux 内核原封不动地装进一个字符串数组，直接交给程序入口函数 `int main(int argc, char *argv[])`：
> - `argc` 等于词的总数（本例为 `3`）；
> - `argv[0]` 是命令名 `"./crackme"`；
> - `argv[1]` 是 `"-v"`；
> - `argv[2]` 是 `"secret key"`（因为有双引号，所以只占一个槽位！）。
>
> 今后你在 Ghidra 或 IDA Pro 的反编译伪代码里看到 `if (argc != 2)` 或 `strcmp(argv[1], "open_sesame")` 时，就能立刻反应过来：程序正在检查你从命令行传进去了几个参数，以及第 1 个参数是不是指定密码。

---

## 四、初识实用命令：`cat` 与文件读取初体验

在掌握了“命令 + 参数”的结构后，我们来认识 Linux 中最常用、也是 pwn.college `Comprehending Commands` 模块首推的命令——**`cat`**。

很多初学者第一眼看到 `cat` 会以为它和小猫有关，其实它是英文单词 **con`cat`enate（串联、拼接）** 的缩写。它在日常和逆向实战中有三大经典用法。

### 4.1 读取单个文件：相对路径与绝对路径初探

在终端里，想快速查看一个纯文本文件的内容，最直接的命令就是把文件路径作为参数交给 `cat`：

```bash
# 读取当前所在目录（家目录）下名为 flag 的文件（相对路径）
cat flag

# 读取位于系统最顶层根目录下的 /flag 文件（绝对路径）
cat /flag
```

典型输出（以 pwn.college 靶场为例，实际大括号内为系统动态生成的个人专属字符串）：

```text
hacker@dojo:~$ cat flag
pwn.college{...}
hacker@dojo:~$ cat /flag
pwn.college{...}
```

这里有一个 pwn.college 玩家必知的冷知识（官方讲义称之为 *Fun Fact*）：在 pwn.college 的几乎所有模块里，最终目标 flag 文件**永远存放在绝对路径 `/flag` 中**。在入门关卡 `catting absolute paths` 里，出题人特意开放了 `/flag` 的读取权限让你练习 `cat /flag`；而在后面的绝大多数安全挑战中，普通用户 `hacker` 直接执行 `cat /flag` 会收到 `Permission denied`（权限被拒绝），你必须借助关卡程序或漏洞利用技巧才能读出它的内容。

### 4.2 串联多个文件：理解 `cat` 的本职工作

既然 `cat` 的原意是 concatenate（拼接），那当你给它传入多个文件名作为参数时，它就会严格按照参数从左到右的顺序，把这些文件的内容无缝拼在一起打印出来——甚至可以重复传入同一个文件！

下面这段完整脚本可以在你自己的 Linux 终端里直接动手复现官方 `myfile` 与 `yourfile` 示例（代码里的 `>` 符号表示把 `echo` 的输出保存到右侧的文件中，我们会在后续 `Practicing Piping` 模块深入讲解它）：

```bash
# 先创建两个演示用的文本文件 myfile 和 yourfile
echo "This is my file!" > myfile
echo "This is your file!" > yourfile

# 分别查看单个文件
cat myfile
cat yourfile

# 传入 2 个文件参数：按顺序拼接输出
cat myfile yourfile

# 传入 3 个文件参数（允许重复）：依次连续输出三段内容
cat myfile yourfile myfile
```

终端运行结果如下：

```text
hacker@dojo:~$ cat myfile
This is my file!
hacker@dojo:~$ cat yourfile
This is your file!
hacker@dojo:~$ cat myfile yourfile
This is my file!
This is your file!
hacker@dojo:~$ cat myfile yourfile myfile
This is my file!
This is your file!
This is my file!
```

### 4.3 不传任何参数调用 `cat`：终端“卡住”了怎么办？

如果只输入 `cat` 而不给任何文件名就按回车，会发生什么？

```bash
# 无参数运行 cat：它不会立刻退出，而是等待你从键盘输入文本
cat
```

此时你会发现**命令提示符没有回来**，光标停在空白新行里闪烁。别慌，电脑没有死机！无参数的 `cat` 正在从你的键盘（标准输入 `stdin`）逐行读取内容，你敲一行并回车，它就立刻把那一行原封不动地回显一遍：

```text
hacker@dojo:~$ cat
Hello Linux
Hello Linux
testing 123
testing 123
```

想退出这种输入等待状态，只要在新行开头按下 **`Ctrl+D`**（向程序发送“输入已结束”的 `EOF` 信号），或者按下 **`Ctrl+C`**（直接发送中断信号强行停止 `cat`），熟悉的提示符 `hacker@dojo:~$` 就会立刻回来。

---

## 五、命令行高效交互：历史记录、补全与控制快捷键

刚接触命令行的人最常抱怨的一件事是：“敲字太慢了，而且长命令一不小心就拼错！”其实，真正熟悉 Linux 的人几乎从来不会把长命令从头到尾手敲第二遍。Shell 内置了一整套顺手的交互工具，从第一天就养成肌肉记忆，你的效率会立刻翻倍。

### 5.1 命令历史（Command History）：永不重复劳动

Bash 会自动记住你执行过的历史命令。有三种高频复用方式：

1. **上下方向键（`↑` / `↓`）**：按一次 `↑` 就能召回上一条刚执行过的命令，连续按可以一路往前翻；如果刚才某条长命令只打错了一个字母，按 `↑` 调出来，用左右方向键移过去改掉那个字母再回车即可。
2. **`history` 命令**：直接列出近期执行过的命令编号和内容。在 Bash 中还可以传入数字参数（如 `history 5`）只查看最近 5 条记录：

```bash
# 查看最近执行过的 5 条历史命令
history 5
```

典型输出：

```text
hacker@dojo:~$ history 5
   12  whoami
   13  echo Hello Hackers!
   14  cat myfile
   15  cat myfile yourfile
   16  history 5
```

3. **反向增量搜索（`Ctrl+R`）**：当你记得半小时前跑过一条带有 `myfile` 的命令，但懒得狂按几十次 `↑` 键时，按下 **`Ctrl+R`**，提示符会变成 `(reverse-i-search)`，直接输入关键字 `myfile`，Shell 就会实时匹配出最近一条包含 `myfile` 的命令！按下 `Enter` 立即执行，按 `→` 方向键可先编辑再执行，按 `Ctrl+G` 则取消搜索。

### 5.2 Tab 自动补全：对抗拼写错误的终极武器

在输入命令名或文件名时，只要敲出前两三个字母，就养成习惯按一下 **`Tab`** 键：

- **按一次 `Tab`**：如果当前前缀只有唯一一个匹配项，Shell 会瞬间把剩下的全称（包括精确的大小写）帮你补全；
- **连按两次 `Tab`**：如果有多个候选匹配项，Shell 会把所有可能的候选项列在下方供你参考，你再多敲一两个区分字母后按 `Tab` 即可。

在逆向工程里，样本文件名动辄是一长串 64 位 SHA-256 哈希值（例如 `8f4e2a9c...`），没人会手动逐字敲完——输入前 3 位再按一下 `Tab`，既快又零出错。

### 5.3 必须刻进肌肉记忆的 8 组终端快捷键

| 快捷键 | 底层行为 / 对应命令 | 实战使用场景 |
| :--- | :--- | :--- |
| **`Tab`** | 自动补全（Auto-complete） | 补全命令名、文件名与路径，避免拼错和大小写错误 |
| **`↑` / `↓`** | 上/下一条历史命令 | 快速重复或微调刚刚运行过的指令 |
| **`Ctrl + R`** | 历史反向搜索 | 凭关键词瞬间找回很久以前运行过的复杂命令 |
| **`Ctrl + C`** | 发送 `SIGINT` 中断信号 | 立刻叫停卡住的程序、死循环或不小心无参运行的 `cat` |
| **`Ctrl + D`** | 发送 `EOF`（文件结束） | 正常结束标准输入流；在空提示符下按会关闭当前 Shell |
| **`Ctrl + L`** | 清屏（等价于 `clear`） | 终端输出刷屏太乱时一键清屏，把提示符回到顶部 |
| **`Ctrl + A` / `Ctrl + E`** | 光标跳至行首 / 行尾 | 修改一条很长的命令开头或结尾，不用一直按左右方向键 |
| **`Ctrl + U`** | 清除光标前的整段输入 | 输错了一大半命令，一键清空重新输入 |

> [!TIP]
> **逆向视角衔接 3：`Ctrl+C` 和 `Ctrl+D` 在调试与漏洞测试中截然不同！**
> 在后续用 `gdb` 动态调试目标程序时，如果程序陷入了死循环或卡在等待状态，按下 **`Ctrl+C`**（`SIGINT`）可以让 GDB 强行暂停目标进程，让你检查此刻 CPU 寄存器和堆栈停在什么地方；而在测试一个读取标准输入的加密/校验程序时，很多程序要读到输入结束（`EOF`）才开始计算结果，这时必须按 **`Ctrl+D`** 优雅地告诉程序“数据发完了”，而不是按 `Ctrl+C` 把整个程序直接杀死。今天分清这两者，以后少踩一半坑。

---

## 六、pwn.college Linux Luminarium 靶场导览与入门关卡实战

本视频课（`Linux Luminarium - 1 The Command Line`）是整套 **pwn.college Linux Luminarium** 课程的总览开篇。在紧接着的 2 节导学视频（文件系统、符号链接）之后，你将进入由 **17 个在线实战 Dojo 模块** 组成的通关之旅。先看清全局地图，后续每一步才不会迷失方向：

```mermaid
flowchart TD
    V["导学视频 1-3: 命令行 / 文件系统 / 符号链接"] --> S1["阶段一 模块 1-3: Hello Hackers / 路径导航 / 常用命令"]
    S1 --> S2["阶段二 模块 4-8: 文档查询 / 通配符 / 管道重定向 / 变量 / 数据处理"]
    S2 --> S3["阶段三 模块 9-13: 进程与作业 / 用户切换 / 文件权限 / 命令链 / 终端复用"]
    S3 --> S4["阶段四 模块 14-17: PATH 机制 / 趣味挑战 / 破坏恢复与进阶探索"]
```

### 6.1 如何在 pwn.college Dojo 中开始动手练习

1. 打开浏览器访问 [pwn.college Linux Luminarium](https://pwn.college/linux-luminarium/)，注册并登录免费账号。
2. 点进目标模块（例如第一个模块 `Hello Hackers`）和具体关卡，点击页面上的 **Start** 按钮，平台会在几秒内为你启动一个独立的 Linux 容器。
3. 在同一页面，你可以选择最顺手的接入方式：
   - **Terminal（最推荐零基础起步）**：直接在浏览器内打开网页终端，零配置立即可用；
   - **Code**：在浏览器里打开网页版 VS Code，自带文件树与底部终端；
   - **Desktop**：远程图形桌面环境；
   - **SSH**：在个人设置页面绑定你的 SSH 公钥后，直接复制页面给出的 `ssh` 命令，从本地终端直连云端靶机。

### 6.2 对应本课的 4 道热身关卡实战思路

学完今天这节导学课，你已经可以立刻去 pwn.college 拿下以下入门关卡的 flag 了（以下仅展示核心思路与交互形态，真实 flag 为你账号专属的 `pwn.college{...}`）：

1. **`Hello Hackers` → `Intro to Commands`**
   - **目标**：验证你会输入并执行第一条命令。
   - **做法**：启动终端看到提示符后，直接输入小写命令 `hello` 并按回车（切记大小写敏感，输入 `HELLO` 会失败），程序会直接打印出你的第一枚 flag：`pwn.college{...}`。
2. **`Hello Hackers` → `Intro to Arguments`**
   - **目标**：体验“命令 + 参数”的调用形式（以 `echo Hello`、`echo Hello Hackers!` 为示例原型）。
   - **做法**：仔细阅读关卡页面要求，在命令名后加上空格，再准确传入题目指定的参数（注意大小写与拼写），回车即可拿到 flag。
3. **`Comprehending Commands` → `cat: not the pet, but the command!`**
   - **目标**：使用 `cat` 读取位于你当前家目录中的 `flag` 文件。
   - **做法**：在启动后的默认家目录提示符下执行 `cat flag`，即可读出 `pwn.college{...}`。
4. **`Comprehending Commands` → `catting absolute paths`**
   - **目标**：不再把副本复制到家目录，直接通过绝对路径读取系统根目录下的 flag。
   - **做法**：执行 `cat /flag`，观察到输出 `pwn.college{...}` 后，把完整字符串复制回网页提交框即可过关。

> [!WARNING]
> **关于 pwn.college Flag 的重要提醒**
> pwn.college 靶场中的每一个 flag 都是和你的账号、当前挑战实例动态绑定的随机签名字符串（形如 `pwn.college{...}`）。切勿复制网上或他人笔记里的旧 flag 提交，务必自己在 Dojo 终端中亲手敲出命令，提交自己屏幕打印出来的真实 flag。

---

## 课后动手小练习

请在自己的 Linux / WSL2 / macOS 终端或 pwn.college 在线终端中亲手完成以下 3 道练习，再展开查看参考答案。

### 练习 1：命令提示符与权限状态诊断

假设你在不同的攻防演练终端里看到了以下三个命令提示符，请分别指出它们的**用户名**、**主机名**、**当前所在目录含义**以及**是否已经获得管理员（`root`）权限**：

1. `alice@ubuntu-lab:~$`
2. `root@target-box:/#`
3. `hacker@dojo:~$`

<details>
<summary>点击查看参考答案与解析</summary>

1. **`alice@ubuntu-lab:~$`**
   - 用户名：`alice`
   - 主机名：`ubuntu-lab`
   - 当前目录：`~`（用户 `alice` 的家目录，通常为 `/home/alice`）
   - 权限状态：末尾为 `$`，说明是**普通用户**（非管理员）。

2. **`root@target-box:/#`**
   - 用户名：`root`
   - 主机名：`target-box`
   - 当前目录：`/`（Linux 整个文件系统的最顶层根目录）
   - 权限状态：末尾为 `#`，且用户名为 `root`，说明**已经拥有最高管理员权限**。

3. **`hacker@dojo:~$`**
   - 用户名：`hacker`
   - 主机名：`dojo`
   - 当前目录：`~`（用户 `hacker` 的家目录）
   - 权限状态：末尾为 `$`，说明是**普通用户**，此时尚未提权。

</details>

### 练习 2：Shell 参数切分预测与终端验证

先不要敲终端，用你刚学到的 Shell 词法解析规则，预测下面 4 条命令的执行结果（包括输出文字、空格数量以及是否会报错），然后再打开终端逐条验证你的猜测：

```bash
# 预测 1：中间包含多个连续空格且不加引号
echo Hello    Linux

# 预测 2：中间包含多个连续空格并用双引号包裹
echo "Hello    Linux"

# 预测 3：传入短选项 -n
echo -n Hello

# 预测 4：将命令名改为全大写
ECHO Hello
```

<details>
<summary>点击查看参考答案与解析</summary>

逐条结果与原理如下：

1. `echo Hello    Linux`
   - **输出**：`Hello Linux`
   - **解析**：Shell 按空白字符切分输入，中间连续的 4 个空格只起分隔作用，传给 `echo` 的是 `Hello` 和 `Linux` 两个独立参数，`echo` 打印时以单个空格连接。

2. `echo "Hello    Linux"`
   - **输出**：`Hello    Linux`
   - **解析**：双引号阻止了 Shell 对内部空格的切分，`echo` 收到 1 个完整参数，完整保留了中间的 4 个空格。

3. `echo -n Hello`
   - **输出**：`Hello`（紧接着不换行，下一个提示符会直接贴在 `Hello` 后面，形如 `Hellohacker@dojo:~$`）
   - **解析**：`-n` 是 `echo` 的短选项（Option），表示禁止在输出末尾自动附加换行符。

4. `ECHO Hello`
   - **输出**：报错 `bash: ECHO: command not found`
   - **解析**：Linux 命令严格区分大小写，系统里只有小写的 `echo`，不存在大写的 `ECHO`。

</details>

### 练习 3：逆向热身——用 `cat` 拼接分段线索还原模拟 Flag

在逆向工程与 CTF 题目中，一段密钥或 flag 常常被拆散存放在多个文件片段里。请在终端中按顺序完成以下操作（用 `echo -n` 避免前两段末尾多出换行符，演示本地模拟 flag 的还原过程）：

1. 创建三个文件 `part1.txt`、`part2.txt`、`part3.txt`，内容分别为 `pwn.college{`、`cli_basics_` 和 `mastered}`（前两个不含换行符，第三个含换行符）。
2. 先分别查看单个文件，再用**一条** `cat` 命令把三段按正确顺序拼接成完整一行输出。
3. 尝试故意调换参数顺序（如把 `part3.txt` 放前面），观察输出的变化，体会命令行参数的**顺序敏感性**。

<details>
<summary>点击查看参考答案与解析</summary>

完整可运行的 Bash 命令如下：

```bash
# 1. 创建三个模拟线索片段文件（前两个使用 -n 去掉换行符，确保拼接后在同一行）
echo -n "pwn.college{" > part1.txt
echo -n "cli_basics_" > part2.txt
echo "mastered}" > part3.txt

# 2. 用一条 cat 命令按顺序串联三个文件，还原完整模拟 flag
cat part1.txt part2.txt part3.txt

# 3. 调换参数顺序对比观察：输出完全按你提供的参数顺序拼接
cat part3.txt part1.txt part2.txt
```

典型终端输出：

```text
hacker@dojo:~$ cat part1.txt part2.txt part3.txt
pwn.college{cli_basics_mastered}
hacker@dojo:~$ cat part3.txt part1.txt part2.txt
mastered}
pwn.college{cli_basics_hacker@dojo:~$
```

**逆向思维小结**：不仅纯文本文件可以这样拼接，今后你在二进制分析中遇到被切分成多块的壳数据、固件镜像（Firmware）或 Shellcode 载荷时，同样会用到 `cat` 按精确顺序把二进制分片原字节拼回完整文件。

</details>

<!-- NEXT_STEP_NAV_START -->
---

> ⬅️ 上一课：本课起点（[查看通关向导](../../LEARNING-PATH.md)） ｜ 📖 [本课目录](./README.md) ｜ ➡️ 下一课：[视频导学 2：Linux 树状文件系统](./02-video-linux-luminarium-2-the-file-system.md)
