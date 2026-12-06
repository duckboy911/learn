# 靶场模块 7：Shell Variables（Shell 变量与环境变量）

> 📍 **当前位置**：[首页](../../README.md) › [🧭 通关向导](../../LEARNING-PATH.md) › [阶段 0](../README.md) › [0.3 Linux 命令行实操（Linux Luminarium）](./README.md) › 第 10 / 20 课

> | 项目 | 内容 |
> | :--- | :--- |
> | **所属阶段** | [阶段 0：通用打底——Python、计算机通识与 Linux](../README.md) |
> | **所属课程** | [0.3 Linux 命令行实操 — pwn.college Linux Luminarium](./README.md)（第 10 / 20 课） |
> | **原视频 / 课程链接** | [Linux Luminarium Dojo Module 7: Shell Variables（在线靶场模块）](https://pwn.college/linux-luminarium/variables/) |
> | **官方参考资料** | [pwn.college Shell Variables 模块页](https://pwn.college/linux-luminarium/variables/) ｜ [The Linux Documentation Project: Shell Variables](https://tldp.org/LDP/abs/html/variables.html) ｜ [GNU Bash Reference Manual: Shell Parameters](https://www.gnu.org/software/bash/manual/html_node/Shell-Parameters.html) |
> | **前置知识** | 已完成 [模块 6：Practicing Piping](./09-dojo-practicing-piping.md) 等前置模块，理解命令与参数、标准输入/输出（`stdin`/`stdout`）、管道（`|`）与输入重定向（`<`） |
> | **资料溯源** | 基于 pwn.college Linux Luminarium 官方模块《Shell Variables》全部 8 个实操关卡正文、TLDP Shell Variables 文档与 GNU Bash 标准行为系统编写 |

---

## 本节学习目标

学完并亲手通关本模块的全部 8 个关卡后，你将能够：

1. 理解“Shell 本身就是一门编程语言”，掌握使用 `echo $VAR` 与 `${VAR}` 进行**变量展开（Variable Expansion）**来读取系统内置变量与自定义变量的值。
2. 准确遵守 Shell 变量赋值语法（`=` 两侧不能有空格、赋值左侧不加 `$`、严格区分大小写），并能通过双引号 `"` 与单引号 `'` 正确处理包含空格的多词变量（Multi-word Variables）。
3. 清晰区分**局部 Shell 变量（Local Shell Variable）**与**环境变量（Environment Variable）**的作用域边界，熟练运用 `export` 将变量传递给子进程，并用 `env` / `printenv` 配合 `grep` 排查环境中的目标信息。
4. 掌握**命令替换（Command Substitution）**语法 `VAR=$(command)`，将外部命令的标准输出直接捕获到变量中，替代笨拙的手动复制粘贴。
5. 熟练使用 Shell 内建命令 `read` 读取交互式键盘输入，以及配合输入重定向 `read VAR < file` 高效地把文件内容读入变量，并能避开“管道右侧子 Shell 导致变量丢失”的经典陷阱。

---

## 核心英文术语对照表

| 英文术语 | 中文含义 | 本课核心理解 |
| :--- | :--- | :--- |
| **Shell Script** | Shell 脚本 | 用命令行解释器（如 Bash）语法编写的程序；交互式逐行敲命令本质上就是在实时编写并执行 Shell 脚本 |
| **Shell Variable** | Shell 变量 | 在当前 Shell 会话中用来保存字符串数据的“命名格子”，默认只对当前 Shell 进程自身可见 |
| **Variable Expansion** | 变量展开 | 在命令真正执行前，Shell 把 `$VAR` 或 `${VAR}` 自动替换为该变量当前存储的文本值的过程 |
| **Quoting** | 引号引用 | 用双引号 `"` 或单引号 `'` 把含空格或特殊符号的文本包成一整块，防止 Shell 按空格错误切分 |
| **Token** | 词法单元 | Shell 解析命令行时按空白符或元字符切分出的独立语法单位（例如命令名、选项、参数或赋值语句） |
| **Case-sensitive** | 区分大小写 | 字母大小写被视为完全不同的字符；在 Linux Shell 中 `PWN` 与 `pwn`、`COLLEGE` 与 `College` 绝不相等 |
| **Local Variable** | 局部变量 | 未经 `export` 导出的普通 Shell 变量，仅存活于定义它的当前 Shell 进程，不会被子进程继承 |
| **Environment Variable** | 环境变量 | 经 `export` 导出并写入进程环境表（`envp`）的变量，启动任意子进程时都会自动复制传递下去 |
| **Child Process** | 子进程 | 由当前 Shell（父进程）通过 `fork`/`exec` 启动的新程序，例如子 Shell `sh`、`/challenge/run` 或 `python3` |
| **Command Substitution** | 命令替换 | 使用 `$(command)` 语法先执行括号内的命令，再将其标准输出原地替换到外层命令行或变量赋值中 |
| **Builtin Command** | Shell 内建命令 | 直接编译在 Shell 自身内部、无需启动外部独立程序就能执行的命令（如 `export`、`read`、`cd`） |
| **Subshell** | 子 Shell | Shell 为执行管道阶段或命令替换临时派生出的独立子 Shell 进程；其内部对变量的修改无法传回父 Shell |

---

## 一、模块全景：把命令行当成一门编程语言

很多刚接触 Linux 的学习者会把终端仅仅当成“没有图形界面的文件管理器”——输入 `ls` 看目录、输入 `cat` 看文件、输入 `grep` 搜文字。但正如 pwn.college 本模块开篇所揭示的那样：

> **Linux 命令行界面（Shell）本身就是一门功能完备的编程语言。** 用这门语言写进文件里的程序叫做 **Shell 脚本（Shell Script）**；而你平时在终端提示符后面逐行敲命令，本质上就是在**一行一行地交互式编写 Shell 脚本**！

既然是一门编程语言，就一定离不开最核心的基础设施——**变量（Variables）**。如果你之前已经学过本仓库阶段 0 的 [CS50P Python](../01-cs50p/README.md) 或 [CS50x C 语言](../02-cs50x-core/README.md)，你对“变量是存放数据的容器”一定并不陌生；但 Shell 作为面向进程与文本流的“胶水语言”，它的变量在**赋值语法、空格处理、父子进程继承和输出捕获**上，有自己非常独特且严苛的规则。

官方 **Shell Variables** 模块一共设计了 **8 个循序渐进的实战关卡**，正好完整串联起 Shell 变量从“读、写、引用”到“跨进程导出、捕获输出、读入数据”的全生命周期：

```mermaid
flowchart TD
    M["模块 7: Shell Variables 全部 8 个实战关卡"] --> G1["阶段一: 变量读写与词法规则"]
    M --> G2["阶段二: 作用域与环境变量继承"]
    M --> G3["阶段三: 动态捕获输出与读取输入"]

    G1 --> L1["1. Printing Variables: echo 与 $VAR 变量展开"]
    G1 --> L2["2. Setting Variables: VAR=VALUE 严格赋值"]
    G1 --> L3["3. Multi-word Variables: 双引号包裹含空格文本"]

    G2 --> L4["4. Exporting Variables: export 传递给子进程"]
    G2 --> L5["5. Printing Exported Variables: env 查看全部环境变量"]

    G3 --> L6["6. Storing Command Output: 命令替换 $(command)"]
    G3 --> L7["7. Reading Input: read 从键盘标准输入赋值"]
    G3 --> L8["8. Reading Files: read 配合输入重定向读文件"]
```

先通过下面这张总览表，对 8 道关卡的核心考点与典型通关命令建立全局地图：

| 关卡序号 | 官方英文关卡名 | 核心语法 / 命令 | 本关核心考点与典型解法思路 |
| :---: | :--- | :--- | :--- |
| 1 | **Printing Variables** | `echo $FLAG` | 理解 `$` 变量展开与 `echo` 输出，直接打印预置在 Shell 里的 `FLAG` 变量 |
| 2 | **Setting Variables** | `PWN=COLLEGE` | 掌握 `=` 两侧零空格、左侧无 `$`、大小写敏感的赋值语法 |
| 3 | **Multi-word Variables** | `PWN="COLLEGE YEAH"` | 理解 Shell 按空格拆分 Token 的规则，用引号将多词字符串整体赋值 |
| 4 | **Exporting Variables** | `export PWN=COLLEGE` 与 `COLLEGE=PWN` | 区分环境变量与局部变量：导出 `PWN` 给 `/challenge/run`，同时让 `COLLEGE` 保持不导出 |
| 5 | **Printing Exported Variables** | `env` 或 `env \| grep FLAG` | 当不知道变量名或环境变量众多时，列出并过滤所有已导出的环境变量 |
| 6 | **Storing Command Output** | `PWN=$(/challenge/run)` | 使用命令替换 `$(...)` 将命令的标准输出捕获并保存进变量 |
| 7 | **Reading Input** | `read PWN`（回车后输入 `COLLEGE`） | 使用内建命令 `read` 暂停等待键盘标准输入，将整行内容存入变量 |
| 8 | **Reading Files** | `read PWN < /challenge/read_me` | 结合上一课的输入重定向 `<` 与 `read`，无需启动 `cat` 直接把文件读进变量 |

接下来，我们逐章深挖每一组关卡背后的运行原理、真实终端演示以及你在未来逆向工程中真正会反复用到的实战技巧。

---

## 二、读取与设置变量：`echo`、变量展开与严格赋值语法

这一章对应本模块的 **第 1 关（Printing Variables）** 与 **第 2 关（Setting Variables）**，解决两个最基本的问题：怎么把变量里的值“掏出来看”，以及怎么把新值“放进去”。

### 2.1 `echo` 与 `$` 变量展开（第 1 关：Printing Variables）

在第一关中，官方明确告诉你：这一关的 `/challenge/run` 并不会（也无法）直接吐出 flag，因为靶场环境已经提前把 flag 存进了你当前 Shell 会话中一个名为 `FLAG` 的变量里。你只需要让 Shell 把它打印出来即可。

最直接的打印命令是 **`echo`**——它就像 Python 里的 `print()`，负责把传给它的参数原样打印到标准输出（屏幕）：

```bash
# 1. 直接打印普通文本（echo 会把收到的参数用单个空格连接后输出并换行）
echo Hello Hackers!

# 2. 在变量名前面加上美元符号 $，触发“变量展开”
# PWD 是系统自动维护的内置变量，始终保存你当前所在的工作目录
echo $PWD

# 3. 第 1 关核心操作：打印靶场预置的 FLAG 变量
echo $FLAG
```

典型终端输出（其中 `pwn.college{...}` 代表你在在线靶场实时获取的随机 flag）：

```text
hacker@dojo:~$ echo Hello Hackers!
Hello Hackers!
hacker@dojo:~$ echo $PWD
/home/hacker
hacker@dojo:~$ echo $FLAG
pwn.college{...}
```

#### 底层到底发生了什么？——揭秘“变量展开（Variable Expansion）”

初学者常有一个误解，以为是 `echo` 这个命令去查找并读取了 `PWD` 或 `FLAG` 的值。**其实完全不是！**

`echo` 根本不知道世界上存在 `$PWD` 或 `$FLAG` 这两个变量名。在你按下回车键的一瞬间，**Shell（Bash）会先对整行命令做预处理**——只要看到不带单引号的 `$变量名`，Shell 就会在**调用 `echo` 之前**，把 `$PWD` 原地替换成 `/home/hacker`，然后才把替换后的真实字符串作为参数传给 `echo`：

```text
你输入的原始命令行:    echo   $PWD
                               │
                 [Shell 执行 Variable Expansion]
                               ▼
实际传给 echo 的参数:  echo   /home/hacker
                               │
                     [echo 打印收到的参数]
                               ▼
终端屏幕上看到的结果:  /home/hacker
```

理解这个“**先由 Shell 展开、再交给命令执行**”的先后顺序极其重要！你还可以用**花括号 `${VAR}`** 来显式标出变量名的起止边界——这是编写健壮脚本的黄金习惯：

```bash
# 假设我们有一个变量 NAME
NAME=elf

# 错误示范：Shell 会把 $NAME_backup 整体当成名为 "NAME_backup" 的变量（未定义，展开为空）
echo $NAME_backup

# 正确做法：用花括号明确告诉 Shell 变量名只到 NAME 为止，后面紧跟普通字符 _backup
echo ${NAME}_backup
```

典型终端输出：

```text
hacker@dojo:~$ NAME=elf
hacker@dojo:~$ echo $NAME_backup

hacker@dojo:~$ echo ${NAME}_backup
elf_backup
```

### 2.2 写入变量与三大铁律（第 2 关：Setting Variables）

和 Python、C 语言类似，在 Shell 中给变量赋值同样使用等号 `=`。比如要把变量 `VAR` 设置为 `1337`，只需写：

```bash
# 正确的 Shell 变量赋值：等号两边紧贴，左侧不加 $
VAR=1337

# 使用 $ 读取刚才存入的值，验证赋值成功
echo $VAR

# 第 2 关实战目标：将 PWN 变量严格设置为 COLLEGE（全部大写）
PWN=COLLEGE
echo $PWN
```

典型终端输出：

```text
hacker@dojo:~$ VAR=1337
hacker@dojo:~$ echo $VAR
1337
hacker@dojo:~$ PWN=COLLEGE
hacker@dojo:~$ echo $PWN
COLLEGE
```

> [!WARNING]
> **新手最容易踩爆的三大 Shell 赋值铁律（与 Python / C 截然不同！）**
>
> 1. **等号 `=` 左右绝对不能有任何空格！**
>    在 Python 或 C 里，我们习惯为了美观写成 `VAR = 1337`。但在 Shell 里，空格是“分隔命令和参数”的边界！如果你敲 `VAR = 1337`，Shell **不会**把它识别为赋值，而是会把它拆成 3 个词：尝试去运行一个名叫 `VAR` 的程序，并传给它两个参数 `=` 和 `1337`——结果立刻报错 `bash: VAR: command not found`。
> 2. **赋值左侧只能写 `VAR`，绝对不能加 `$`！**
>    `$` 的唯一含义是“把变量展开成它里面的值”（读取）。如果你错误地写成 `$VAR=1337`（假设 `VAR` 原本为空），Shell 会先把它展开成 `=1337`，然后试图运行一个叫 `=1337` 的命令，同样报错！记住口诀：**写的时候光杆（`PWN=...`），读的时候掏钱（`$PWN`）**。
> 3. **变量名和变量值都严格区分大小写（Case-sensitive）！**
>    在第 2 关里，官方明确要求将 `PWN` 设为 `COLLEGE`。如果你写成了 `pwn=COLLEGE` 或 `PWN=College`，虽然命令不会报错，但靶场校验程序检查的是大写的 `PWN` 是否严格等于 `COLLEGE`，因此不会通过！

---

## 三、处理空格与特殊字符：引号机制（Quoting）

这一章对应 **第 3 关（Multi-word Variables）**。一旦变量的值里包含空格（例如一个带空格的句子、一个包含空格的文件夹路径，或者一段完整的命令行参数），上一节的简单写法 `VAR=1337` 就会立刻碰壁。

### 3.1 为什么 `VAR=1337 SAUCE` 会报错？

假设你想把变量 `VAR` 设为由两个英文单词组成的 `1337 SAUCE`，如果你不加思考地直接输入：

```bash
# 错误示范：未加引号的多词赋值
VAR=1337 SAUCE
```

终端会直接给你泼一盆冷水：

```text
hacker@dojo:~$ VAR=1337 SAUCE
bash: SAUCE: command not found
```

为什么会这样？回顾一下上一节的词法切分规则：Shell 按空格把整行拆成了两个 **Token（词法单元）**：
- 第 1 个 Token：`VAR=1337`
- 第 2 个 Token：`SAUCE`

在 Shell 语法中，当一条命令前面写着 `KEY=VAL COMMAND` 时，Shell 认为你**不是**想把 `1337 SAUCE` 赋给 `VAR`，而是认为你想**临时设置 `VAR=1337` 并运行名为 `SAUCE` 的命令**！因为系统里根本没有 `SAUCE` 这个可执行程序，所以报错 `command not found`。

解决之道就是 **引号引用（Quoting）**——用引号把包含空格的一整段文本框起来，明确告诉 Shell：“引号里面这整坨东西是一个不可分割的单一 Token！”

```bash
# 用双引号包裹多词字符串，Shell 会将其视为一个完整的 Token 赋给 VAR
VAR="1337 SAUCE"
echo "$VAR"

# 第 3 关实战目标：将 PWN 变量设为 COLLEGE YEAH
PWN="COLLEGE YEAH"
echo "$PWN"
```

典型终端输出：

```text
hacker@dojo:~$ VAR="1337 SAUCE"
hacker@dojo:~$ echo "$VAR"
1337 SAUCE
hacker@dojo:~$ PWN="COLLEGE YEAH"
hacker@dojo:~$ echo "$PWN"
COLLEGE YEAH
```

### 3.2 双引号 `"..."` 与单引号 `'...'` 的本质区别

在 Bash 中，双引号和单引号都能把含空格的文字打包成单个 Token，但它们对待 `$`、`` ` ``、`\` 等特殊字符的态度截然相反：

```bash
# 先定义一个基础变量
TARGET="COLLEGE"

# 1. 双引号（弱引用）：保留内部空格，但依然允许 $TARGET 被展开成真实的值
MSG_DOUBLE="Welcome to $TARGET"

# 2. 单引号（强引用）：所有字符严格按字面原样保存，$TARGET 不会被展开
MSG_SINGLE='Welcome to $TARGET'

# 分别打印对比结果
echo "双引号结果: $MSG_DOUBLE"
echo "单引号结果: $MSG_SINGLE"
```

典型终端输出：

```text
hacker@dojo:~$ TARGET="COLLEGE"
hacker@dojo:~$ MSG_DOUBLE="Welcome to $TARGET"
hacker@dojo:~$ MSG_SINGLE='Welcome to $TARGET'
hacker@dojo:~$ echo "双引号结果: $MSG_DOUBLE"
双引号结果: Welcome to COLLEGE
hacker@dojo:~$ echo "单引号结果: $MSG_SINGLE"
单引号结果: Welcome to $TARGET
```

为了彻底记住差异，直接对照下面这张速查表：

| 引用方式 | 英文称呼 | 是否保留内部空格与换行 | 是否展开 `$VAR` 与 `$(cmd)` | 典型使用场景 |
| :--- | :--- | :---: | :---: | :--- |
| **不加引号** `foo bar` | Unquoted | 否（按空白拆成多个词） | 是（且还会触发 `*` 文件通配） | 确定不含空格和特殊字符的简单单词或数字 |
| **双引号** `"foo $VAR"` | Double Quotes（弱引用） | 是（保持为单个参数） | **是**（展开变量与命令替换） | **日常 90% 的首选**，尤其是引用含路径/文本的变量 `"$FILE"` |
| **单引号** `'foo $VAR'` | Single Quotes（强引用） | 是（保持为单个参数） | **否**（一切按纯字面量处理） | 传递正则表达式、`grep` 模式、含 `$` 符号的密码或代码片段 |

> [!TIP]
> **逆向视角衔接 1：变量展开为什么是无数安全漏洞的温床？**
>
> 在第 2 关正文里，pwn.college 官方特意点了一句：“*variable expansion is, surprisingly, the source of many potential vulnerabilities*（变量展开出人意料地是许多潜在安全漏洞的源头）”，并提到了进阶模块 *Art of the Shell*。
> 为什么呢？在分析嵌入式固件（如路由器里的 BusyBox CGI 脚本）或服务端运维脚本时，如果你看到代码里写着未加引号的变量展开——例如 `cat $USER_FILE` 或 `eval "ping $HOST"`：
> 1. **词拆分与参数注入（Argument Injection）**：如果 `$USER_FILE` 展开成了 `-n /etc/passwd` 或带有空格的两个文件名，未加引号就会把一个参数裂变成多个参数或命令行选项；如果变量里含 `*`，还会意外触发通配符展开（Globbing）。
> 2. **命令注入（Command Injection）**：在 C 程序的 `system()` 调用或 Shell 的 `eval` 中，若未对外部拼接的变量做严格转义与引用，攻击者传入 `; id` 或 `$(cat /flag)` 就会被 Shell 直接当成新命令执行。
> 3. **写你自己的逆向自动化脚本时**：请养成肌肉记忆——**只要展开一个保存文件路径或外部文本的变量，永远给它套上双引号**（例如 `strings "$BIN_PATH"`、`file "$SAMPLE"`），否则只要样本文件夹名里带一个空格，你的整个分析脚本就会瞬间崩掉！

---

## 四、局部变量 vs 环境变量：`export`、`env` 与父子进程继承

这是整个 **Shell Variables** 模块最核心、也是未来做 Linux 系统调试和二进制逆向时最高频用到的一章，对应 **第 4 关（Exporting Variables）** 与 **第 5 关（Printing Exported Variables）**。

### 4.1 为什么子进程“看不见”你刚才设的变量？（第 4 关：Exporting Variables）

默认情况下，你在终端里通过 `VAR=1337` 定义的变量叫做**局部 Shell 变量（Local Shell Variable）**。它就像贴在你当前这个 Shell 进程办公桌内侧的“私人便利贴”——**只有当前这个 Shell 自己能读到，你从这里启动的任何其他程序（子进程）都不会自动继承它！**

官方给出了一个极其经典的验证实验：在当前 Bash 里设置 `VAR=1337`，然后启动一个最精简的子 Shell `sh`（你可以把它看作当前 Bash 的“孩子进程”），观察子进程能不能读到 `$VAR`：

```bash
# 1. 在父 Shell（bash）中设置一个普通的局部变量
VAR=1337
echo "父进程中 VAR is: $VAR"

# 2. 启动一个子 Shell（sh），提示符通常会变成 $
sh
```

在进入 `sh` 子进程后，执行查看并退出：

```sh
# 3. 在子进程 sh 中尝试读取 VAR —— 会发现它是空的！
echo "子进程中 VAR is: $VAR"

# 4. 退出子进程 sh，回到原本的父 Shell（bash）
exit
```

典型终端输出：

```text
hacker@dojo:~$ VAR=1337
hacker@dojo:~$ echo "父进程中 VAR is: $VAR"
父进程中 VAR is: 1337
hacker@dojo:~$ sh
$ echo "子进程中 VAR is: $VAR"
子进程中 VAR is: 
$ exit
hacker@dojo:~$
```

官方解释了这个设计背后的安全直觉：你的 Shell 局部变量里可能存放着临时数据、敏感密钥或奇怪的中间结果，操作系统不应该在未经允许的情况下，把你所有的私人变量一股脑儿泄露给每一个运行的外部程序。

那么，如果你**明确希望**某个变量能传给后续启动的所有子进程（例如 `/challenge/run`、编译工具、调试器或你写的 Python/C 程序），该怎么办？答案就是使用内建命令 **`export`**，将局部变量提升为**环境变量（Environment Variable）**：

```bash
# 方式一：先赋值，再 export 导出
VAR=1337
export VAR

# 方式二（更简洁、最常用）：赋值与导出一步完成
export VAR=1337

# 再次启动子 Shell sh 验证：现在子进程成功继承了 VAR！
sh -c 'echo "子进程中 VAR is: $VAR"'
```

典型终端输出：

```text
hacker@dojo:~$ export VAR=1337
hacker@dojo:~$ sh -c 'echo "子进程中 VAR is: $VAR"'
子进程中 VAR is: 1337
```

下面这张图解直观地展示了父进程 Bash 在创建子进程（如 `/challenge/run` 或 `sh`）时，哪些变量留在“私人记事本”里，哪些变量会装进“公文包（`envp` 环境变量表）”并复制给子进程：

```mermaid
flowchart LR
    subgraph P["父进程: 当前 Bash 会话"]
        L["局部 Shell 变量区: COLLEGE=PWN (未 export)"]
        E["环境变量表 envp: PWN=COLLEGE, PWD=/home/hacker, PATH=..."]
    end

    L -. "仅父 Shell 可见, 不传递给子进程" .-> X["子进程不可见"]
    E == "fork/exec 启动时自动复制一份" ==> CE

    subgraph C["子进程: /challenge/run 或 sh"]
        CE["继承到的环境变量表 envp: PWN=COLLEGE, PWD=/home/hacker, PATH=..."]
    end
```

#### 第 4 关（Exporting Variables）通关要点

在 **Exporting Variables** 这一关里，靶场特意设计了一个“正反对照测试”来检验你是否真懂局部变量与环境变量的区别：
- 要求将 `PWN` 设为 `COLLEGE`，并且**导出（export）**它，让子进程 `/challenge/run` 能够读取到；
- 同时要求将 `COLLEGE` 设为 `PWN`，但**不要导出**它（保持为当前 Shell 的局部变量），确保 `/challenge/run` 看不到它。

对应的通关命令非常干脆：

```bash
# 1. 导出环境变量 PWN（子进程 /challenge/run 可以看到）
export PWN=COLLEGE

# 2. 定义局部 Shell 变量 COLLEGE（不加 export，子进程看不到）
COLLEGE=PWN

# 3. 运行挑战校验程序，验证环境变量状态并获取 flag
/challenge/run
```

*(小贴士：如果你不小心把 `COLLEGE` 也 `export` 了，可以用 `export -n COLLEGE` 撤销它的导出属性，或者用 `unset COLLEGE` 彻底删除后重新普通赋值。)*

### 4.2 用 Bash + Python 亲眼验证跨语言环境变量传递

为了让你把 Shell 环境变量和前面学过的 Python、C 语言彻底打通，我们在终端里做个两行跨语言小实验——你会亲眼看到，Linux 里的环境变量就是跨所有编程语言通用的“进程级键值对”（Python 里是 `os.environ`，C 语言里是 `getenv()` 与 `main(int argc, char *argv[], char *envp[])`）：

```bash
# 1. 在 Bash 中分别创建一个局部变量和一个导出的环境变量
LOCAL_SECRET="only_in_shell"
export SHARED_TOKEN="visible_to_child"

# 2. 启动子进程 python3，读取它的环境变量字典 os.environ
python3 -c 'import os; print("LOCAL_SECRET =", repr(os.environ.get("LOCAL_SECRET"))); print("SHARED_TOKEN =", repr(os.environ.get("SHARED_TOKEN")))'

# 3. 进阶彩蛋：把赋值紧贴在命令前面，只给“这一次子进程运行”临时注入环境变量，不污染当前 Shell！
ONCE_ONLY="for_one_run" python3 -c 'import os; print("子进程内 ONCE_ONLY =", os.environ.get("ONCE_ONLY"))'
echo "回到父 Shell 后 ONCE_ONLY = [$ONCE_ONLY]"
```

真实运行输出：

```text
LOCAL_SECRET = None
SHARED_TOKEN = 'visible_to_child'
子进程内 ONCE_ONLY = for_one_run
回到父 Shell 后 ONCE_ONLY = []
```

看清楚第 3 步的精妙之处了吗？`KEY=VALUE command` 这种语法其实就解释了前面第三章里 `VAR=1337 SAUCE` 为什么把 `SAUCE` 当命令运行——在 Linux 实战中，当你想只为某一条命令临时修改环境变量（比如临时开启调试开关或加载特定动态库），又不想影响后面所有命令时，`KEY=VALUE command` 比 `export` 干净得多！

### 4.3 查看全部已导出的环境变量（第 5 关：Printing Exported Variables）

在第 1 关里，你能用 `echo $FLAG` 打印出 flag，是因为题目提前告诉你变量名叫做 `FLAG`。可如果你进入一个陌生环境，**不知道目标环境变量叫什么名字**，或者想盘点当前所有传给子进程的环境变量清单，该怎么查？

Linux 提供了专门的 **`env`**（以及等价的 `printenv`）命令，用来一口气列出**所有已导出的环境变量**（每行一条 `变量名=值` 的格式）：

```bash
# 1. 打印当前所有已导出的环境变量（通常会有二三十行）
env

# 2. 结合上一课学过的管道 | 与 grep，直接从海量环境变量里精准筛出目标
# （例如搜包含 FLAG 或 pwn.college 的那一行）
env | grep FLAG
env | grep "pwn.college"

# 3. 如果已知单个环境变量名，也可以直接用 printenv 查询（不导出则无输出）
printenv PWD
```

典型终端输出节选：

```text
hacker@dojo:~$ env
SHELL=/bin/bash
PWD=/home/hacker
LOGNAME=hacker
HOME=/home/hacker
USER=hacker
PATH=/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin
...
FLAG=pwn.college{...}

hacker@dojo:~$ env | grep "pwn.college"
FLAG=pwn.college{...}
```

> [!NOTE]
> **区分 `env` 与 `set`**：`env` 是一个外部独立程序（通常在 `/usr/bin/env`），作为 Shell 的子进程运行，所以它**天然只能看到被 `export` 出来的环境变量**，看不到局部 Shell 变量；而 Bash 内建的 `set` 命令则会连局部变量和 Shell 函数一起全部打印出来（信息量非常大，日常排错首选 `env`）。

---

> [!TIP]
> **逆向视角衔接 2：环境变量是 Linux 二进制逆向与动态调试的三大神器**
>
> 等你进入阶段 2（ELF 与汇编）和阶段 4（动态调试与实战）时，今天学的 `export` 与 `KEY=VAL cmd` 将直接变成你的逆向武器库：
> 1. **`LD_PRELOAD` 劫持库函数**：在 Linux 动态链接程序启动前，只要执行 `LD_PRELOAD=./hook.so ./target`，动态链接器就会优先加载你写的 `.so` 动态库。逆向人员常靠它在不改原程序一行字节码的情况下，劫持 `ptrace` 绕过反调试、劫持 `strcmp` 打印出程序在内存里比对的隐藏密码，或固定 `rand()` 的随机数种子！
> 2. **`LD_LIBRARY_PATH` 加载异构依赖**：拿到一个 CTF 题目或恶意样本附带的专属 `.so` 库文件时，只需 `LD_LIBRARY_PATH=. ./crackme`，就能让程序从当前目录加载所需的动态库而无需污染系统目录。
> 3. **环境变量直接影响 ELF 进程的栈内存布局**：在 Linux 上，内核启动一个 ELF 可执行文件时，会把全部环境变量字符串（`envp`）和命令行参数（`argv`）一起压入该进程**用户态栈（Stack）的最顶端**。这也是为什么在 GDB 调试器里看到的局部变量栈地址，常常和直接在终端运行不一样——因为 GDB 自身会多注入 `LINES`、`COLUMNS` 等环境变量，稍微撑大了栈顶偏移！

---

## 五、动态获取数据：命令替换 `$()`、`read` 交互输入与重定向读文件

前 5 关里，变量的值要么是系统预置的，要么是我们亲手敲在等号右边的固定文本。但实际写脚本和做逆向分析时，变量的值往往是**动态产生的**——可能来自另一个命令的执行结果、来自用户在运行时的键盘输入，或者来自磁盘上的某个文件。

这一章对应模块最后 3 个核心关卡：**第 6 关（Storing Command Output）**、**第 7 关（Reading Input）** 与 **第 8 关（Reading Files）**。

### 5.1 命令替换 `$(command)`（第 6 关：Storing Command Output）

假设某个程序 `/challenge/run` 会把一串动态生成的秘密文本打印到标准输出，你想把它的输出原封不动地抓进变量 `PWN` 里，该怎么写？

如果你写成 `PWN=/challenge/run`，那 `PWN` 里存的只是纯文本字符串 `"/challenge/run"`，程序压根没运行！想让 Shell **先执行括号里的命令、再把该命令的标准输出替换到变量赋值里**，就要用到 **命令替换（Command Substitution）** 语法 **`$(command)`**：

```bash
# 1. 基础演示：把当前日期命令 date 的输出结果存进 NOW 变量
NOW=$(date +%Y-%m-%d)
echo "今天的日期是: $NOW"

# 2. 基础演示：把 pwd 的输出（当前目录路径）存进 CUR_DIR 变量
CUR_DIR=$(pwd)
echo "当前位于: $CUR_DIR"

# 3. 第 6 关核心操作：捕获 /challenge/run 的输出并存入 PWN 变量
# （实战中请仔细阅读关卡提示确认目标变量名与待捕获命令）
PWN=$(/challenge/run)
echo "$PWN"
```

典型终端输出：

```text
hacker@dojo:~$ NOW=$(date +%Y-%m-%d)
hacker@dojo:~$ echo "今天的日期是: $NOW"
今天的日期是: 2026-12-05
hacker@dojo:~$ PWN=$(/challenge/run)
hacker@dojo:~$ echo "$PWN"
pwn.college{...}
```

#### 两个关键细节

1. **只捕获标准输出（`stdout`），且自动去掉末尾换行符**：`$(...)` 默认只收集命令写往标准输出（文件描述符 `1`）的内容，报错信息（`stderr`，文件描述符 `2`）仍会直接印在屏幕上；同时，Bash 会贴心地剥离输出末尾多余的换行符，方便你直接拼接到其他命令或路径中。
2. **永远首选 `$(...)`，不要再用老旧的反引号 `` `...` ``**：在非常古老的 Shell 教程里，你可能见过 `` VAR=`command` `` 这种用键盘左上角反引号包裹的旧写法。它不仅极易和单引号 `'` 混淆，而且嵌套时非常痛苦；现代 POSIX Shell 与 Bash 统一推荐使用 `$(...)`，它清晰、支持直接嵌套（如 `DIR=$(dirname "$(which python3)")`），不易出错。

### 5.2 用 `read` 读取交互式输入（第 7 关：Reading Input）

除了等号赋值和命令替换，Shell 还提供了一个非常实用的内建命令 **`read`**，作用相当于 Python 里的 `input()`——它会暂停下来，等待从**标准输入（`stdin`，默认是你的键盘）**读入一行文本，直到按下回车键，然后把这一行文字直接存进你指定的变量里。

```bash
# 第 7 关核心操作：执行 read PWN，终端会暂停并等待你键入内容
read PWN
```

此时光标会停在下一行空白处等待输入，你亲手输入 `COLLEGE` 并按下回车，再用 `echo "$PWN"` 即可验证：

```text
hacker@dojo:~$ read PWN
COLLEGE
hacker@dojo:~$ echo "$PWN"
COLLEGE
```

在自己写交互式 Shell 脚本时，`read` 还有三个极其好用的常用技巧：

```bash
# 技巧 1：使用 -p 选项输出友好的输入提示语，使用 -r 防止反斜杠 \ 被误当作转义符
read -r -p "请输入要分析的二进制文件路径: " BIN_PATH
echo "你输入的路径是: $BIN_PATH"

# 技巧 2：一次 read 多个变量（Shell 会按空格把整行拆分，多余部分全归最后一个变量）
read -r FIRST REST <<< "ELF 64-bit x86-64 executable"
echo "第一个词: [$FIRST]"
echo "剩余全部: [$REST]"
```

典型终端输出：

```text
请输入要分析的二进制文件路径: /bin/ls
你输入的路径是: /bin/ls
第一个词: [ELF]
剩余全部: [64-bit x86-64 executable]
```

### 5.3 用 `read VAR < file` 高效读取文件（第 8 关：Reading Files）

第 8 关将本模块的 `read` 与上一课（[模块 6：Practicing Piping](./09-dojo-practicing-piping.md)）学过的**输入重定向 `<`** 巧妙地融合在了一起！

思考一个问题：如果想把磁盘文件 `/challenge/read_me` 里的内容读进变量 `PWN`，很多人第一反应会结合第 6 关写成：

```bash
# 写法 A：命令替换 + cat（能工作，但为了读一个小文件额外启动了子 Shell 和 /bin/cat 进程）
PWN=$(cat /challenge/read_me)
```

而在 Unix/Linux 圈子里，这被称为经典的 **"Useless Use of Cat"（无意义的 `cat` 调用）**。既然 `read` 本身就是从标准输入（`stdin`）读取一行数据，而输入重定向 `<` 正好可以把某个文件的内容直接喂给命令的 `stdin`，我们根本不需要启动外部程序 `cat`，一条纯 Shell 内建语句就能零开销搞定：

```bash
# 第 8 关核心操作：把 /challenge/read_me 重定向为 read 的标准输入，直接存入 PWN 变量
read PWN < /challenge/read_me

# 验证变量是否成功读入文件内容
echo "$PWN"
```

典型终端输出（以本地模拟文件为例）：

```text
hacker@dojo:~$ echo "secret_from_file" > /tmp/demo_read_me
hacker@dojo:~$ read PWN < /tmp/demo_read_me
hacker@dojo:~$ echo "$PWN"
secret_from_file
```

> [!WARNING]
> **高能避坑指南：为什么 `cat file | read VAR` 会让变量“凭空消失”？**
>
> 许多刚学完管道 `|` 的同学会突发奇想：“既然 `<` 能把文件送进 `read`，那我用管道 `cat /challenge/read_me | read PWN` 不是一样的吗？”
> **错！在默认配置的 Bash 中，执行完 `cat /challenge/read_me | read PWN` 后，你再 `echo "$PWN"` 会发现它依然是空的！**
>
> ```text
> 父进程 Bash ──(创建管道)──┬──▶ 子 Shell 1: 运行 cat /challenge/read_me
>                          └──▶ 子 Shell 2: 运行 read PWN  (在这里把 PWN 赋值了!)
>                                                 │
>                                      [管道结束，子 Shell 2 销毁]
>                                                 ▼
> 回到父进程 Bash: PWN 压根没被修改过，仍然是空的！
> ```
>
> 原因直击本质：**管道 `|` 的两端是在独立的子 Shell（Subshell）进程中执行的。** 子进程绝不可能反过来修改父进程的内存变量！因此，管道右侧的 `read PWN` 确实给**子 Shell 里的 `PWN`** 赋了值，可管道一结束子 Shell 就立刻消亡了，父 Shell 里的 `PWN` 纹丝未动。
>
> **记住铁律**：要把文件读进当前 Shell 的变量，请始终使用**输入重定向 `read -r VAR < file`**（单行）或 `while IFS= read -r line; do ... done < file`（逐行循环），绝对不要把 `read` 塞在管道右边！
> *(补充提醒：单次 `read VAR < file` 默认只读取文件的**第一行**；如果文件有多行且你想一次性把全文存进变量，请使用 `VAR=$(< file)` 或逐行 `while read` 循环。)*

> [!TIP]
> **逆向视角衔接 3：命令替换与 `read` 在批量样本分析中的高频套路**
>
> 在真实逆向工程或 CTF 批处理中，你经常要面对几十个二进制样本或成百上千条字符串日志。把本节学到的**引号 + 命令替换 `$()` + 重定向 `read`** 组合起来，三行 Bash 就能顶半个小工具：
>
> ```bash
> # 1. 用命令替换把工具分析结果抓进变量，方便自动分支判断
> TARGET="/bin/ls"
> FILE_INFO=$(file -b "$TARGET")
> echo "样本类型: $FILE_INFO"
>
> # 2. 用输入重定向 + while read 安全逐行读取样本清单（避免管道子 Shell 陷阱与空格拆词）
> # while IFS= read -r sample_path; do
> #     echo "=== 正在检查: $sample_path ==="
> #     file -b "$sample_path"
> # done < sample_list.txt
> ```
>
> 这里 `IFS=` 防止删除行首尾空白，`-r` 防止反斜杠被转义，`< sample_list.txt` 避免创建子 Shell，这正是专业 Linux 工程师与安全研究员公认的“逐行读文件标准范式”。

---

## 六、本地零门槛综合演练场（离线复现全部 8 关核心操作）

在登录 [pwn.college Shell Variables](https://pwn.college/linux-luminarium/variables/) 逐关实战之前（或者如果你此刻正好离线），可以直接在自己的 Linux / WSL 终端里复制运行下面这段完整的**本地综合演练脚本**，一站式亲手验证本模块全部 8 关的核心机制与经典陷阱。

> [!NOTE]
> 以下所有文件都创建在临时目录 `/tmp/luminarium_mod7` 下，并在最后一步完整清理，不会对你系统的任何正常文件造成影响。

```bash
# ============================================================
# 本地综合演练：一次性体验 Module 7 (Shell Variables) 全部 8 关
# ============================================================

# 0. 准备临时演练目录与模拟靶场文件
mkdir -p /tmp/luminarium_mod7
echo "pwn.college{local_read_file_ok}" > /tmp/luminarium_mod7/read_me

# 准备一个模拟的 /challenge/run 小脚本：检查环境变量并打印模拟结果
cat << 'EOF' > /tmp/luminarium_mod7/mock_run.sh
#!/usr/bin/env bash
echo "[mock_run] 收到的环境变量 PWN     = '${PWN:-<未接收到>}'"
echo "[mock_run] 收到的环境变量 COLLEGE = '${COLLEGE:-<未接收到>}'"
EOF
chmod +x /tmp/luminarium_mod7/mock_run.sh

# ------------------------------------------------------------
# 模拟第 1、2、3 关：打印变量、严格赋值、引号处理多词变量
# ------------------------------------------------------------
FLAG="pwn.college{local_print_var_ok}"
echo "=== [关 1] 打印变量 ==="
echo "$FLAG"

PWN=COLLEGE
echo "=== [关 2] 单词赋值 ==="
echo "$PWN"

PWN="COLLEGE YEAH"
echo "=== [关 3] 多词引号赋值 ==="
echo "$PWN"

# ------------------------------------------------------------
# 模拟第 4、5 关：导出变量 vs 局部变量，以及 env 检索环境变量
# ------------------------------------------------------------
echo "=== [关 4] 导出 PWN，保持 COLLEGE 为局部变量 ==="
export PWN=COLLEGE
unset COLLEGE
COLLEGE=PWN
/tmp/luminarium_mod7/mock_run.sh

echo "=== [关 5] 使用 env 配合 grep 检索已导出的环境变量 ==="
env | grep "^PWN="

# ------------------------------------------------------------
# 模拟第 6 关：命令替换捕获程序标准输出
# ------------------------------------------------------------
echo "=== [关 6] 命令替换捕获输出 ==="
CAPTURED=$(/tmp/luminarium_mod7/mock_run.sh | head -n 1)
echo "变量 CAPTURED 的内容: $CAPTURED"

# ------------------------------------------------------------
# 模拟第 7、8 关：read 重定向读文件 vs 管道子 Shell 陷阱对比
# ------------------------------------------------------------
echo "=== [关 7 & 8] read 重定向读文件 vs 管道陷阱 ==="
unset PIPE_VAR REDIR_VAR
cat /tmp/luminarium_mod7/read_me | read -r PIPE_VAR
read -r REDIR_VAR < /tmp/luminarium_mod7/read_me
echo "错误写法（管道右侧 read）得到的 PIPE_VAR  = [$PIPE_VAR]"
echo "正确写法（输入重定向 <）得到的 REDIR_VAR = [$REDIR_VAR]"

# 清理临时目录，保持系统整洁
rm -rf /tmp/luminarium_mod7
```

典型验证输出：

```text
=== [关 1] 打印变量 ===
pwn.college{local_print_var_ok}
=== [关 2] 单词赋值 ===
COLLEGE
=== [关 3] 多词引号赋值 ===
COLLEGE YEAH
=== [关 4] 导出 PWN，保持 COLLEGE 为局部变量 ===
[mock_run] 收到的环境变量 PWN     = 'COLLEGE'
[mock_run] 收到的环境变量 COLLEGE = '<未接收到>'
=== [关 5] 使用 env 配合 grep 检索已导出的环境变量 ===
PWN=COLLEGE
=== [关 6] 命令替换捕获输出 ===
变量 CAPTURED 的内容: [mock_run] 收到的环境变量 PWN     = 'COLLEGE'
=== [关 7 & 8] read 重定向读文件 vs 管道陷阱 ===
错误写法（管道右侧 read）得到的 PIPE_VAR  = []
正确写法（输入重定向 <）得到的 REDIR_VAR = [pwn.college{local_read_file_ok}]
```

看到 `mock_run.sh` 准确收到了导出的 `PWN`，而没有收到未导出的 `COLLEGE`，并且清晰对比出 `PIPE_VAR` 为空、`REDIR_VAR` 成功读出文件内容后，你就可以胸有成竹地打开 [pwn.college Shell Variables](https://pwn.college/linux-luminarium/variables/)，一口气拿下全部 8 关的实战 flag 了！

---

## 课后动手小练习

### 练习 1：代码急诊室——一眼揪出 4 个经典 Shell 变量 Bug

一位刚从 Python 转过来学 Linux 的同学写了一段 5 行小脚本，目的是把用户名和样本路径存入变量，并把 `secret.txt` 的第一行读进 `KEY` 后打印出来，结果处处报错或输出为空：

```bash
USER_NAME = "hacker"
$TARGET_DIR="/tmp/my samples"
echo 'Analyzing folder: $TARGET_DIR'
cat secret.txt | read KEY
echo "Loaded key: $KEY"
```

请在不运行的情况下，逐行指出其中的 **4 处错误**，并写出修复后的正确脚本。

<details>
<summary>点击查看参考答案与解析</summary>

这 5 行代码精准踩中了 Shell 变量初学者最常犯的 4 个坑：

1. **第 1 行：`USER_NAME = "hacker"`（等号两侧有空格）**
   Shell 会尝试把 `USER_NAME` 当成一个可执行命令去运行，并把 `=` 和 `"hacker"` 当参数传给它，导致 `command not found`。必须去掉等号两边的空格：`USER_NAME="hacker"`。
2. **第 2 行：`$TARGET_DIR="/tmp/my samples"`（赋值左侧加了 `$`）**
   `$` 只用于读取（变量展开），赋值左侧不能加 `$`。如果 `TARGET_DIR` 原先为空，这一行会被展开成 `="/tmp/my samples"` 并报错。应改为：`TARGET_DIR="/tmp/my samples"`。
3. **第 3 行：`echo 'Analyzing folder: $TARGET_DIR'`（单引号阻止了变量展开）**
   单引号是强引用，会原样输出字面字符 `$TARGET_DIR`，而不是 `/tmp/my samples`。应改为双引号：`echo "Analyzing folder: $TARGET_DIR"`。
4. **第 4 行：`cat secret.txt | read KEY`（管道子 Shell 陷阱）**
   管道右侧的 `read KEY` 在独立的子 Shell 中执行，子 Shell 结束后 `KEY` 随之销毁，导致第 5 行父 Shell 中的 `$KEY` 为空。应改用输入重定向，并加上 `-r`：`read -r KEY < secret.txt`。

**修复后的完整正确脚本：**

```bash
USER_NAME="hacker"
TARGET_DIR="/tmp/my samples"
echo "Analyzing folder: $TARGET_DIR"
read -r KEY < secret.txt
echo "Loaded key: $KEY"
```

</details>

### 练习 2：预测输出——看懂 `export`、局部变量与单次注入的作用域

假设在一个全新的 Bash 终端里，依次执行以下 6 条命令：

```bash
A=100
export B=200
C=300 sh -c 'echo "1: A=$A B=$B C=$C"'
echo "2: A=$A B=$B C=$C"
B=999
sh -c 'echo "3: A=$A B=$B C=$C"'
```

请先在草稿纸上写出终端将打印的三行结果（`1:`、`2:`、`3:`），并思考：**为什么第 5 行 `B=999` 没有再写一遍 `export`，第 6 行的子进程却依然看到了变化？**

<details>
<summary>点击查看参考答案与解析</summary>

终端将输出以下三行：

```text
1: A= B=200 C=300
2: A=100 B=200 C=
3: A= B=999 C=
```

**逐行原理解析：**

1. **输出 1（`1: A= B=200 C=300`）**：
   - `A` 是普通的局部 Shell 变量，没有 `export`，所以子进程 `sh` 看不到（为空）；
   - `B` 经过了 `export`，被子进程继承，值为 `200`；
   - `C=300` 紧写在命令 `sh` 前面，属于**单次临时环境变量注入**，仅在这次 `sh` 运行期间有效，值为 `300`。
2. **输出 2（`2: A=100 B=200 C=`）**：
   - 回到父进程 Bash 本身后，`A`（`100`）和 `B`（`200`）当然都在；
   - 而 `C=300` 只注入给了刚才那一条 `sh` 命令，**从未写入父 Shell**，所以父 Shell 里的 `C` 是空的！
3. **输出 3（`3: A= B=999 C=`）——核心考点**：
   - `export` 实际上是给变量名 `B` 打上了一个持久的**“导出标记（export attribute）”**。一旦某个变量被标记为导出，之后你直接修改它的值（`B=999`），这个导出标记依然保留，后续启动的所有新子进程都会自动继承最新值 `999`！只有显式执行 `export -n B` 或 `unset B` 才会移除该属性。

</details>

### 练习 3：逆向热身实操——写一个迷你“ELF 样本信息变量提取器”

打开你的 Linux / WSL 终端，亲手完成下面 4 步实操，把命令替换、引号保护和跨进程环境变量串联起来：

1. 将系统自带的 `/bin/ls` 路径存入变量 `BIN_TARGET`，使用命令替换 `$(...)` 将 `file -b "$BIN_TARGET"` 的执行结果存入变量 `BIN_TYPE`（`-b` 表示精简模式，不重复打印文件名）。
2. 将 `BIN_TARGET` 和 `BIN_TYPE` 中的**其中一个**用 `export` 导出，另一个保持为局部变量。
3. 执行一行 `python3 -c '...'` 命令，从 `os.environ` 中读取这两个变量并打印，确认只有一个对 Python 子进程可见。
4. 再把另一个也 `export` 出去，重新运行 Python 脚本，并让 Python 判断 `"ELF 64-bit"` 是否出现在 `BIN_TYPE` 中，打印检测结论。

<details>
<summary>点击查看参考答案与解析</summary>

完整可运行的参考命令如下：

```bash
# 1. 设置目标路径，并用命令替换捕获 file 工具的二进制类型识别结果
BIN_TARGET="/bin/ls"
BIN_TYPE=$(file -b "$BIN_TARGET")

# 2. 只导出 BIN_TARGET，让 BIN_TYPE 暂时保持局部 Shell 变量
export BIN_TARGET

# 3. 第一次用子进程 python3 检查：只能看到 BIN_TARGET，看不到 BIN_TYPE
python3 -c 'import os; print("BIN_TARGET =", os.environ.get("BIN_TARGET")); print("BIN_TYPE   =", os.environ.get("BIN_TYPE"))'

# 4. 现在导出 BIN_TYPE，再让 python3 读取并完成自动架构检测
export BIN_TYPE
python3 -c 'import os; info = os.environ.get("BIN_TYPE", ""); print("是否为 64 位 ELF:", "ELF 64-bit" in info); print("完整描述:", info)'
```

**典型终端输出：**

```text
BIN_TARGET = /bin/ls
BIN_TYPE   = None
是否为 64 位 ELF: True
完整描述: ELF 64-bit LSB pie executable, x86-64, version 1 (SYSV), dynamically linked, ...
```

**逆向启发**：在实际做自动化逆向分析流水线时，你经常会用外层 Bash 脚本调用 `file`、`readelf`、`objdump` 等命令行工具收集样本元数据，再通过环境变量或参数传递给内层 Python 分析脚本（如 `pwntools` / `angr` / `capstone`）做进一步解析——这正是把 Linux 命令行与编程语言揉成一套工作流的基本功。

</details>

<!-- NEXT_STEP_NAV_START -->
---

> ⬅️ 上一课：[Practicing Piping（精通管道、重定向与进程数据流）](./09-dojo-practicing-piping.md) ｜ 📖 [本课目录](./README.md) ｜ ➡️ 下一课：[Data Manipulation（命令行数据清洗与流水线处理）](./11-dojo-data-manipulation.md)
