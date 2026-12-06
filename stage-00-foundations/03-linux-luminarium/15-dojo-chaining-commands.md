# 靶场模块 12：Chaining Commands（命令链式组合与 Shell 脚本编程入门）

> 📍 **当前位置**：[首页](../../README.md) › [🧭 通关向导](../../LEARNING-PATH.md) › [阶段 0](../README.md) › [0.3 Linux 命令行实操（Linux Luminarium）](./README.md) › 第 15 / 20 课

> | 项目 | 内容 |
> | :--- | :--- |
> | **所属阶段** | [阶段 0：通用打底——Python、计算机通识与 Linux](../README.md) |
> | **所属课程** | [0.3 Linux 命令行实操 — pwn.college Linux Luminarium](./README.md)（第 15 / 20 课） |
> | **原视频 / 课程链接** | [Linux Luminarium Dojo Module 12: Chaining Commands（在线靶场模块）](https://pwn.college/linux-luminarium/chaining/) |
> | **官方参考资料** | [pwn.college Linux Luminarium 总入口](https://pwn.college/linux-luminarium/) ｜ GNU Bash 手册 `man 1 bash`（`LISTS`、`CONDITIONAL EXPRESSIONS`、`PARAMETERS` 章节）、`man 1 test`、`man 2 execve` |
> | **前置知识** | 已完成前序模块（特别是 [模块 6：Practicing Piping](./09-dojo-practicing-piping.md)、[模块 7：Shell Variables](./10-dojo-shell-variables.md)、[模块 9：Processes and Jobs](./12-dojo-processes-and-jobs.md) 与 [模块 11：Perceiving Permissions](./14-dojo-perceiving-permissions.md)），理解标准输出重定向、变量展开、进程退出码与 `chmod` 执行权限 |
> | **资料溯源** | 基于 pwn.college Linux Luminarium 官方模块《Chaining Commands》全部 12 个实操关卡大纲与正文，结合 Bash 命令连接符、Linux 内核 Shebang 执行机制及 Shell 脚本静态审计方法系统编写 |

---

## 本节学习目标

学完并亲手练完本模块的全部 12 个关卡后，你将能够：

1. 准确区分并灵活运用三大命令链操作符 **`;`**（顺序执行）、**`&&`**（成功才继续）与 **`||`**（失败才兜底），解释它们如何依赖进程的**退出码（Exit Code）**实现短路求值。
2. 将多条命令封装为可复用的 **Shell 脚本文件（`.sh`）**，通过 `bash script.sh` 运行，并能对脚本的整体标准输出实施重定向（`>`）或管道串联（`|`）。
3. 使用 `chmod +x` 赋予脚本可执行权限，深入理解 Linux 内核通过文件头 **Shebang（`#!`）** 识别并自动调用解释器的底层机制，做到像运行原生二进制一样用 `./script.sh` 直接启动脚本。
4. 编写能接收命令行**位置参数**（`$0`、`$1`、`$2`、`$#`）并包含完整 **`if` / `elif` / `else` / `fi`** 多路条件分支的实用 Bash 脚本，避开空格、引号与换行符等新手高频语法坑。
5. 掌握静态阅读与审计陌生 Shell 脚本的标准流程，能够通过分析源码中的变量、条件判断与控制流反推出脚本的预期输入（迈出代码逆向分析的第一步）。

---

## 核心英文术语对照表

> [!NOTE]
> 本模块是从“交互式敲命令”跨越到“自动化编程与脚本分析”的关键分水岭。下面这 12 个英文术语不仅贯穿本模块全部 12 道关卡，也将在未来的 Linux 运维、CTF 自动化脚本与逆向工程工具链中天天与你打交道。

| 英文术语 | 中文含义 | 本课核心理解 |
| :--- | :--- | :--- |
| **Command Chaining** | 命令链式组合 | 不局限于管道的数据流传递，而是通过操作符或脚本让多条独立命令按顺序或条件连续执行，达成累积效果 |
| **Semicolon (`;`)** | 分号操作符 | 最基础的无条件命令分隔符；作用近似于按回车，无论前一条命令成功还是失败，都会继续执行下一条 |
| **Exit Code / Exit Status** | 退出码 / 退出状态 | 每个 Linux 进程结束时向父进程返回的整数（可通过 `$?` 查看）；惯例上 **`0` 表示成功，非 `0`（1–255）表示失败** |
| **Logical AND (`&&`)** | 逻辑与操作符 | 条件链式操作符：仅当前一条命令**成功**（退出码为 `0`）时，才执行后一条命令 |
| **Logical OR (`\|\|`)** | 逻辑或操作符 | 条件链式操作符：仅当前一条命令**失败**（退出码非 `0`）时，才执行后一条命令，常用于出错兜底 |
| **Short-Circuit Evaluation** | 短路求值 | `&&` 与 `\|\|` 的核心求值规则：一旦前一条命令的结果已经决定了后续是否需要执行，就会跳过不需要运行的命令 |
| **Shell Script** | Shell 脚本 | 按行保存一系列 Shell 命令的纯文本文件（通常以 `.sh` 结尾），可交给 Shell 解释器批量自动化执行 |
| **Shebang (`#!`)** | 释伴 / 井叹号 | 脚本第一行开头的两个特殊魔数字节（`0x23 0x21`），告诉 Linux 内核应调用哪个解释器（如 `/bin/bash`）来运行该文件 |
| **Interpreter** | 解释器 | 负责逐行读取并执行脚本文本的程序，例如 `/bin/bash`、`/bin/sh`、`/usr/bin/python3` |
| **Positional Parameters** | 位置参数 | 传给脚本的命令行参数变量：`$0` 为脚本自身路径，`$1`、`$2`… 依次为第 1、第 2 个参数，`$#` 为参数总数 |
| **Conditional Statement** | 条件分支语句 | 根据命令退出码决定执行哪段代码的结构，在 Bash 中写作 `if ... then ... elif ... else ... fi` |
| **Test Command (`[ ... ]`)** | 测试命令 | Bash 中用于比较字符串、整数或检查文件属性的命令（`[` 实际是 `test` 命令的别名，内部两端必须留空格） |

---

## 一、模块全景：从“单条命令”跃迁到“自动化脚本”

在早前的[模块 6：Practicing Piping](./09-dojo-practicing-piping.md)中，你学会了用管道符 `|` 把多条命令串起来，让前一条命令的输出变成后一条命令的输入。但在真实世界里，我们经常面临另一种需求：

> 我并不需要把 A 命令的文字喂给 B 命令处理，我只是想**连续完成一连串动作**——比如“先编译代码，编译成功了再运行测试，如果测试失败了就打印报错并清理临时文件”。

这就是 pwn.college **Chaining Commands** 模块要解决的核心问题。官方文档开宗明义地指出：命令链不仅能让多条命令快速接力产生累积效果，更是带你正式踏入 **Shell 脚本编程（Shell Scripting）** 大门的起点。

本模块是整个 Linux Luminarium 中体量最扎实的核心模块之一，共设计了 **12 个层层递进的实操关卡**，可以清晰地划分为三大阶段：

```mermaid
flowchart TD
    S0["模块 12：Chaining Commands（共 12 关）"] --> P1["第一阶段：单行命令链操作符（关卡 1-3）"]
    S0 --> P2["第二阶段：脚本封装与内核执行机制（关卡 4-7）"]
    S0 --> P3["第三阶段：脚本逻辑编程与源码审计（关卡 8-12）"]

    P1 --> L1["关 1：分号 ; 顺序拼接"]
    L1 --> L2["关 2：逻辑与 && 成功继续"]
    L2 --> L3["关 3：逻辑或 || 失败兜底"]

    P2 --> L4["关 4：首个脚本 bash x.sh"]
    L4 --> L5["关 5：脚本整体输出重定向与管道"]
    L5 --> L6["关 6：chmod +x 直接执行脚本"]
    L6 --> L7["关 7：Shebang #! 解释器指定"]

    P3 --> L8["关 8：位置参数 $1 $2 传参"]
    L8 --> L9["关 9：单分支条件 if / then / fi"]
    L9 --> L10["关 10：默认兜底分支 else"]
    L10 --> L11["关 11：多条件判断 elif"]
    L11 --> L12["关 12：阅读并逆向分析 Shell 脚本"]
```

你会惊喜地发现，这一课把你前面学过的几乎所有零散拼图全部串了起来：
- 用到了**模块 6（Piping）**的重定向与管道；
- 用到了**模块 7（Shell Variables）**的变量展开与引号规则；
- 用到了**模块 9（Processes and Jobs）**的进程退出码 `$?`；
- 用到了**模块 11（Perceiving Permissions）**的可执行权限 `chmod +x`。

下面我们逐阶段由浅入深，把每一关背后的原理、完整实操代码与常见坑点彻底吃透。

---

## 二、命令链三大操作符：`;`、`&&` 与 `||`（关卡 1–3）

### 2.1 无条件顺序执行：分号 `;`（关卡 1：Chaining with Semicolons）

把两条命令连在一起执行，最简单直接的符号就是**分号 `;`**。

在绝大多数场景下，分号 `;` 的作用就相当于你在键盘上敲了一次 **Enter（回车键）**：Shell 会先完整执行分号左边的命令，等待它运行结束，然后**不管它是成功还是报错**，立刻马不停蹄地执行分号右边的命令——唯一的区别在于，你一次性把多条命令交给了 Shell，中间不会再停下来弹出命令提示符等你输入。

看看官方给出的对比示例：

```bash
# 方式 A：逐行敲回车分两次输入
echo COLLEGE > pwn
cat pwn

# 方式 B：用分号 ; 在同一行内链式执行（效果等价）
echo COLLEGE > pwn; cat pwn
```

在本地终端运行方式 B，并顺手清理临时文件，典型输出如下：

```text
hacker@dojo:~$ echo COLLEGE > pwn; cat pwn
COLLEGE
hacker@dojo:~$ rm pwn
```

为了验证分号**不关心前一条命令是否失败**，你可以亲手试一下这条测试命令：

```bash
# 故意访问一个不存在的文件（会报错退出），再用分号拼接一条 echo
ls /path/does/not/exist; echo "即使前面失败，我依然会执行！"
```

典型输出：

```text
ls: cannot access '/path/does/not/exist': No such file or directory
即使前面失败，我依然会执行！
```

**🎯 关卡 1（Chaining with Semicolons）实操解法**：
本关要求你在一条命令行中，先执行 `/challenge/pwn`，再用分号链接执行 `/challenge/college`：

```bash
# 使用分号依次调用两个靶场程序
/challenge/pwn; /challenge/college
```

执行完毕后，靶场程序会验证你的链式调用并打印出 `pwn.college{...}` 格式的 flag。

---

### 2.2 成功才继续：逻辑与 `&&`（关卡 2：Building on Success）

无条件顺序执行有时非常危险。想象一下你写了一条部署命令：

```bash
# 危险示范！如果 cd /tmp/build 失败（目录不存在），rm -rf * 会直接删光当前目录！
cd /tmp/build; rm -rf *
```

如果前一步失败了，后一步绝不应该继续盲目执行！这时候就轮到你在进程模块学过的**退出码（Exit Code）**登场了。

回顾 Linux 的核心惯例：
- 任何命令运行结束后都会返回一个 `0` 到 `255` 之间的整数状态码，存放在特殊变量 **`$?`** 中；
- **`0` 代表成功（Success / True）**；
- **非 `0`（如 `1`、`2`、`127`）代表失败（Failure / False）**。

> [!NOTE]
> 请特别留意这一点：如果你学过 C 语言或 Python，那里的逻辑通常是 `0` 为假、非 `0` 为真；但在 Linux Shell 的进程退出码世界里恰恰相反——**成功只有一种（`0`），而失败的原因千千万万（`1`~`255` 各自代表不同的错误类型）**！

**逻辑与操作符 `&&`** 的语法如下：

```bash
command1 && command2
```

它的语义是：**先运行 `command1`，只有当 `command1` 成功退出（`$? == 0`）时，才会继续运行 `command2`**；如果 `command1` 失败（`$? != 0`），Shell 会直接**短路（Short-Circuit）**，彻底跳过 `command2`。

让我们在自己的 Linux 终端里动手验证这两种情况：

```bash
# 情况 1：在有权限的 /tmp 下创建文件（成功，退出码为 0），因此后面的 echo 会执行
touch /tmp/chain_ok && echo "前一步成功了，这条消息会被打印！"

# 情况 2：普通用户尝试在系统根目录 / 下创建文件（权限拒绝，退出码为 1），后面的 echo 不会执行
touch /root_forbidden_file && echo "这条消息绝对不会被打印！"

# 检查刚刚整条命令链的最终退出码
echo "上一条命令链的退出码是: $?"

# 清理测试文件
rm -f /tmp/chain_ok
```

典型终端输出：

```text
前一步成功了，这条消息会被打印！
touch: cannot touch '/root_forbidden_file': Permission denied
上一条命令链的退出码是: 1
```

可以看到，第二行因为普通用户对根目录 `/` 没有写权限，`touch` 报错退出，后面的 `echo` 完全没有运行，而且整条链的退出码保留为失败的 `1`。

**🎯 关卡 2（Building on Success）实操解法**：
官方建议你先分别单独运行 `/challenge/first-success` 和 `/challenge/second` 观察现象（单独跑拿不到 flag），然后用 `&&` 将它们串起来：

```bash
# 先确认前一步成功，再紧接着执行第二步
/challenge/first-success && /challenge/second
```

---

### 2.3 失败才兜底：逻辑或 `||`（关卡 3：Handling Failure）

有“成功才继续”，自然就有它的镜像搭档——**逻辑或操作符 `||`**（OR Operator）。

```bash
command1 || command2
```

它的语义是：**先运行 `command1`，只有当 `command1` 失败（退出码非 `0`）时，才会运行 `command2`**；如果 `command1` 已经成功（退出码为 `0`），Shell 会直接短路跳过 `command2`。

`||` 极其适合用来编写**出错提示（Error Handling）**或**备用回退方案（Fallback）**——比如“尝试创建目录，失败就打印警告”或者“尝试读取自定义配置，不存在就加载默认配置”。

动手在本地终端验证 `||` 的两种分支：

```bash
# 情况 1：在根目录创建文件失败（退出码非 0），因此触发 || 后面的兜底命令
touch /root_forbidden_file || echo "touch 失败了，所以我作为兜底命令运行了！"

# 情况 2：在 /tmp 下创建文件成功（退出码为 0），因此短路跳过 || 后面的命令
touch /tmp/chain_ok || echo "这条兜底消息不会被打印！"

# 清理测试文件
rm -f /tmp/chain_ok
```

典型终端输出：

```text
touch: cannot touch '/root_forbidden_file': Permission denied
touch 失败了，所以我作为兜底命令运行了！
```

**🎯 关卡 3（Handling Failure）实操解法**：
本关中 `/challenge/first-failure` 会故意以非零状态码退出，你需要使用 `||` 把它和 `/challenge/second` 串联起来：

```bash
# 第一步失败后，自动触发第二步执行以获取 flag
/challenge/first-failure || /challenge/second
```

---

### 2.4 三大操作符全景对比与短路求值决策流

把 `;`、`&&`、`||` 放在一起对照，你就能一目了然地把握它们的区别：

| 操作符 | 英文名称 | 触发条件（看 `cmd1` 的退出码 `$?`） | `cmd1` 成功（`$?=0`）时 | `cmd1` 失败（`$?!=0`）时 | 典型应用场景 |
| :---: | :--- | :--- | :--- | :--- | :--- |
| **`;`** | Semicolon | 无条件 | 执行 `cmd2` | 依然执行 `cmd2` | 两条彼此独立的顺序操作 |
| **`&&`** | Logical AND | 仅当 `cmd1` 成功 | 执行 `cmd2` | **跳过** `cmd2` | 强依赖前置步骤（如 `cd dir && rm ...`、`gcc && ./a.out`） |
| **`\|\|`** | Logical OR | 仅当 `cmd1` 失败 | **跳过** `cmd2` | 执行 `cmd2` | 错误提示、依赖检查、备用方案回退 |

下面这张决策流程图展示了 Shell 在解析 `cmd1 && cmd2` 与 `cmd1 || cmd2` 时的真实判断路径：

```mermaid
flowchart LR
    A["执行 cmd1"] --> B{"检查退出码 $? 是否等于 0"}
    B -- "是（成功）" --> C["如果是 && ：继续执行 cmd2"]
    B -- "是（成功）" --> D["如果是 || ：短路跳过 cmd2"]
    B -- "否（失败）" --> E["如果是 && ：短路跳过 cmd2"]
    B -- "否（失败）" --> F["如果是 || ：触发兜底执行 cmd2"]
```

> [!WARNING]
> **避坑指南：`cmd1 && cmd2 || cmd3` 并不完全等价于 `if-else`！**
> 很多初学者喜欢用 `cmd1 && cmd2 || cmd3` 来偷懒代替 `if cmd1; then cmd2; else cmd3; fi`。在 `cmd2` 必定成功（如简单 `echo`）时它看似正常，但请记住：**在 Bash 中，`&&` 和 `||` 具有完全相同的优先级，是从左向右依次结合的！**
> 看看下面这个经典翻车现场：
> ```bash
> # 假设 cmd1 成功了（true），但 cmd2 自己执行失败了（false）
> true && false || echo "糟糕，else 分支竟然也执行了！"
> ```
> 执行过程是：先算 `true && false` → `true` 成功于是跑了 `false` → 整个左半边的结果变成了退出码 `1` → 右边的 `||` 看到前面是 `1`，于是把 `echo` 也给跑了！
> **结论**：仅当 `cmd2` 极其简单且不会失败时，才适合简写 `&& ... || ...`；一旦逻辑稍复杂，请老老实实使用本课第五章要学的标准 `if / else / fi` 语句！

避开上述组合陷阱后，命令链就会成为日常终端编译、调试与逆向自动化中的顺手利器：

> [!TIP]
> **逆向视角衔接：命令链是二进制分析与调试的“效率倍增器”**
> 在后续进入阶段 1（C 语言与底层编译）和阶段 3（二进制逆向与 GDB 调试）后，你会每天在终端里敲出大量像下面这样的“一键编译—测试—调试”命令链：
> - **编译成功才运行，免得跑成旧版本二进制**：`gcc -g crackme.c -o crackme && ./crackme`
> - **工具缺失自动兜底提示**：`which objdump > /dev/null || echo "请先安装 binutils"`
> - **GDB / 漏洞脚本快速复现**：`python3 gen_payload.py > input.bin && ./target < input.bin`
> 养成用 `&&` 替代 `;` 的习惯，可以避免无数次“其实新代码根本没编译过，自己却对着旧二进制调试了半小时”的惨痛教训。

---

## 三、把命令写进文件：你的第一个 Shell 脚本与输出重定向（关卡 4–5）

### 3.1 从冗长命令行到脚本文件（关卡 4：Your First Shell Script）

当你只想串 2 条命令时，`cmd1; cmd2` 非常顺手；但如果要连续执行 10 条、30 条命令，还夹杂着变量、路径和条件判断，全挤在终端里一行敲出来不仅眼花缭乱，改错一个字母都极其折磨人。

解决方案非常朴素：**把原本要敲给 Shell 的命令，一行一条写进一个普通文本文件里，然后让 Shell 读这个文件来自动执行！** 这个文本文件，就是大名鼎鼎的 **Shell 脚本（Shell Script）**。按照惯例，Shell 脚本文件名常以 **`.sh`** 结尾（注意：Linux 里扩展名只是给人看的提示，并非强制要求）。

还记得前面那个两步示例吗？

```bash
echo COLLEGE > pwn; cat pwn
```

我们可以把这两条命令写进一个名为 `pwn.sh` 的文件里，再用 `bash pwn.sh` 把它作为参数传给一个新的 `bash` 进程。当 `bash` 收到一个脚本文件参数时，它不再等待你在键盘上交互式输入，而是按从上到下的顺序逐行读取并执行文件里的每一条命令：

```bash
# 1. 使用 Here-Document（<< 'EOF'）一次性写入脚本文件 pwn.sh
#    注意给 EOF 加上单引号 'EOF'，可以防止里面的 $变量 或命令在写入阶段被提前展开！
cat << 'EOF' > /tmp/pwn.sh
echo COLLEGE > /tmp/pwn_data
cat /tmp/pwn_data
EOF

# 2. 查看刚写好的脚本内容
cat /tmp/pwn.sh

# 3. 把脚本传给 bash 解释器执行
bash /tmp/pwn.sh

# 4. 清理临时文件
rm -f /tmp/pwn.sh /tmp/pwn_data
```

典型终端输出：

```text
echo COLLEGE > /tmp/pwn_data
cat /tmp/pwn_data
COLLEGE
```

**🎯 关卡 4（Your First Shell Script）实操解法**：
本关要求你创建一个名为 `x.sh` 的脚本文件，在里面依次调用 `/challenge/pwn` 和 `/challenge/college`，然后用 `bash x.sh` 执行它。你可以使用 `nano x.sh` 编辑，也可以直接在终端用重定向快速生成：

```bash
# 创建 x.sh 并写入两条命令
cat << 'EOF' > x.sh
/challenge/pwn
/challenge/college
EOF

# 检查文件内容无误后，交给 bash 执行
cat x.sh
bash x.sh
```

---

### 3.2 把脚本整体当作一条命令：重定向与管道（关卡 5：Redirecting Script Output）

理解这一关的关键在于建立一个重要的进程观念：**当你运行 `bash myscript.sh` 时，整个脚本在外部看来就是一条普通的单一命令！**

因此，你在[模块 6：Practicing Piping](./09-dojo-practicing-piping.md)里学过的所有重定向（`>`、`>>`、`2>`）和管道（`|`），都可以**直接套在整个脚本执行命令的外部**！

在操作系统底层，这是因为子进程会**继承父进程打开的文件描述符（File Descriptors）**：
- 当你运行 `bash report.sh > all_output.txt` 时，外壳 Shell 先把 `bash` 进程的标准输出（FD 1）重定向到了 `all_output.txt`；
- 接着 `report.sh` 内部启动的每一条子命令（比如第 1 行的 `echo`、第 2 行的 `date`、第 3 行的 `uname`）只要没有单独改写自己的重定向，就会统统继承同一个 FD 1；
- 最终，脚本里所有命令的标准输出会**按执行顺序无缝拼接成一条完整的数据流**，一起流入文件或下一级管道程序！

来本地亲手运行一个完整示例，感受“脚本整体重定向”与“脚本输出送入管道”的威力：

```bash
# 1. 创建一个包含多条输出命令的脚本 /tmp/sys_report.sh
cat << 'EOF' > /tmp/sys_report.sh
echo "=== 系统基础侦察报告 ==="
echo "当前用户: $(whoami)"
echo "内核版本: $(uname -r)"
echo "工作目录: $(pwd)"
EOF

# 2. 将整个脚本的全部输出一次性重定向保存到文件
bash /tmp/sys_report.sh > /tmp/report.txt
echo "--- 文件 /tmp/report.txt 内容 ---"
cat /tmp/report.txt

# 3. 将整个脚本的输出通过管道直接交给 grep 过滤，再用 wc -l 统计行数
echo "--- 管道过滤包含冒号的行数 ---"
bash /tmp/sys_report.sh | grep ":" | wc -l

# 4. 清理临时文件
rm -f /tmp/sys_report.sh /tmp/report.txt
```

典型终端输出：

```text
--- 文件 /tmp/report.txt 内容 ---
=== 系统基础侦察报告 ===
当前用户: hacker
内核版本: 6.8.0-generic
工作目录: /home/hacker
--- 管道过滤包含冒号的行数 ---
3
```

**🎯 关卡 5（Redirecting Script Output）解题思路**：
在 pwn.college 本关中，你需要将多条靶场命令（或脚本生成的输出）写入脚本，再通过**整体重定向（`bash x.sh > 目标文件`）**或**管道（`bash x.sh | 目标程序`）**将脚本聚合后的完整输出送给关卡指定的目标。实战时请先仔细阅读本关终端内的提示，确认目标文件名或接收管道的程序路径（例如 `/challenge/` 下的校验程序），切忌只给脚本里某一条命令单独重定向而漏掉另一条的输出。

---

## 四、让脚本像原生程序一样运行：可执行权限与 Shebang 内核揭秘（关卡 6–7）

每次运行脚本都要在前面多敲一遍 `bash x.sh`，听起来有点啰嗦——你运行 `ls`、`grep` 或 `/challenge/pwn` 时可从来不用敲解释器名字！能不能把我们写的脚本也变成直接 `./x.sh` 就能跑的“一等公民”？

答案是可以，而且只需两把钥匙：**可执行权限（`chmod +x`）** + **文件头 Shebang（`#!`）**。

### 4.1 赋予可执行权限（关卡 6：Executable Shell Scripts）

在上一课[模块 11：Perceiving Permissions](./14-dojo-perceiving-permissions.md)中你刚学过，Linux 新建的普通文本文件默认权限通常是 `-rw-r--r--`（644），**没有 `x`（可执行）权限位**。如果此时强行用 `./x.sh` 执行，内核会直接拦下来并报错 `Permission denied`。

给脚本加上执行权限只需一条命令：

```bash
# 1. 创建脚本
cat << 'EOF' > /tmp/hello.sh
echo "我现在可以直接运行啦！"
EOF

# 2. 未加执行权限时直接运行 -> 报错
/tmp/hello.sh

# 3. 使用 chmod +x 赋予可执行权限，查看权限变化
chmod +x /tmp/hello.sh
ls -l /tmp/hello.sh

# 4. 直接通过路径运行！
/tmp/hello.sh

# 5. 清理
rm -f /tmp/hello.sh
```

典型终端输出：

```text
bash: /tmp/hello.sh: Permission denied
-rwxrwxr-x 1 hacker hacker 41 Dec  5 03:00 /tmp/hello.sh
我现在可以直接运行啦！
```

> [!NOTE]
> **为什么在当前目录下要写 `./hello.sh` 而不是直接写 `hello.sh`？**
> 当你不带任何斜杠 `/` 直接敲命令名时，Shell 只会在环境变量 **`PATH`** 列出的系统目录（如 `/usr/bin`、`/bin`）里寻找程序，**不会**自动搜索当前目录（`.`）。这是为了防止黑客在 `/tmp` 等公共目录里偷偷放一个恶意 `ls` 脚本诱骗你误执行。加上 `./` 明确告诉 Shell“就运行当前目录下的这个文件”。（关于 `PATH` 的更多攻防细节，我们会在第 17 课[模块 14：Pondering PATH](./17-dojo-pondering-path.md)中深入剖析！）

**🎯 关卡 6（Executable Shell Scripts）解题思路**：
按照本关要求写好脚本（如 `x.sh`）后，使用 `chmod +x x.sh`（或 `chmod u+x x.sh`）赋予可执行权限，再直接运行 `./x.sh`（或按关卡要求的路径如 `/home/hacker/x.sh` 执行），不要再写成 `bash x.sh`。

---

### 4.2 深入 Linux 内核：Shebang `#!` 到底发生了什么？（关卡 7：Understanding Shebangs）

刚才我们在 `/tmp/hello.sh` 里明明**没有写**任何特殊头部，直接运行 `/tmp/hello.sh` 居然也成功了！那为什么关卡 7 还要专门讲 **Shebang（`#!`）** 呢？

这里藏着一个极其重要、甚至很多老手都一知半解的 Linux 底层真相：

1. **Linux 内核并不认识 `.sh`、`.py` 这些文件名后缀**！
2. 当你运行一个可执行文件时，进程会向 Linux 内核发起 **`execve(path, argv, envp)`** 系统调用。
3. 内核打开文件后，会检查文件**最开头的几个字节——称为魔数（Magic Bytes）**：
   - 如果开头 4 个字节是 **`0x7f 0x45 0x4c 0x46`**（即 `\x7fELF`），内核知道这是一个编译好的本地机器码程序（ELF 二进制），于是加载 ELF 并直接让 CPU 执行机器指令；
   - 如果开头 2 个字节是 **`0x23 0x21`**（即 ASCII 字符 **`#!`**，读作 **Shebang** 或 Hashbang），内核知道这是一个**解释型脚本**，于是读取第一行 `#!` 后面写着的解释器路径（例如 `/bin/bash` 或 `/usr/bin/python3`），然后**在内核里自动替换执行目标**，等价于替你执行：`<解释器路径> <脚本路径> [原本传入的参数...]`！
   - **那如果开头既不是 `\x7fELF` 也不是 `#!` 呢？** 内核会直接拒绝执行，返回错误码 **`ENOEXEC`（Exec format error，可执行文件格式错误）**！

下面的 ASCII 图解清晰地展示了内核 `execve` 在收到不同文件时的两条分发路径：

```text
用户敲下:  ./myscript.sh arg1 arg2
                 │
                 ▼
       调用内核系统调用 execve("./myscript.sh", ["./myscript.sh", "arg1", "arg2"])
                 │
                 ▼
      ┌─── 内核读取文件头前几个字节 (Magic Bytes) ───┐
      │                                              │
      ▼ 开头是 7f 45 4c 46 (\x7fELF)                 ▼ 开头是 23 21 (#!)
┌───────────────────────────┐            ┌────────────────────────────────────┐
│  ELF 二进制加载器          │            │  脚本加载器 (binfmt_script)        │
│  直接将机器码映射进内存    │            │  读取首行解释器路径，如 /bin/bash  │
│  跳转至入口点执行          │            │  自动改写并重新调用 execve:        │
└───────────────────────────┘            │  /bin/bash ./myscript.sh arg1 arg2 │
                                         └────────────────────────────────────┘
      │
      ▼ 既不是 ELF 也不是 #! (无 Shebang 的纯文本脚本)
┌────────────────────────────────────────────────────────────────────┐
│  内核直接拒绝并返回 ENOEXEC (Exec format error)！                   │
│  · 如果调用者是交互式 Bash：Bash 会善意兜底，启动子 Bash 硬跑它    │
│  · 如果调用者是 C 程序 / Python / 系统服务 / 靶场评测器：直接崩溃！ │
└────────────────────────────────────────────────────────────────────┘
```

现在你彻底明白了！刚才 `/tmp/hello.sh` 没写 `#!` 也能跑，纯属因为**你当时正处在交互式 Bash 里**，Bash 看到内核返回 `ENOEXEC` 后顺手帮它兜了底。但只要换一个调用者（比如 Python、C 程序、定时任务 `cron`，或者 pwn.college 的评测程序）直接去 `execve` 一个没有 `#!` 的脚本，立刻就会报错失败！

更妙的是，Shebang 不仅能指定 `/bin/bash`，还能指定**任何可执行程序作为解释器**——比如 Python、Perl，甚至是靶场自定义的工具！让我们在本地同时做一个 **Bash Shebang**、**Python Shebang** 与 **无 Shebang 翻车对比实验**：

```bash
# 1. 创建没有 Shebang 的脚本
printf 'echo "没有 Shebang"\n' > /tmp/no_shebang.sh
chmod +x /tmp/no_shebang.sh

# 2. 创建带标准 Bash Shebang 的脚本
cat << 'EOF' > /tmp/with_bash.sh
#!/bin/bash
echo "我有标准 Bash Shebang，内核直接认识我！"
EOF
chmod +x /tmp/with_bash.sh

# 3. 创建带 Python3 Shebang 的可执行脚本（用 /usr/bin/env 提升跨系统可移植性）
cat << 'EOF' > /tmp/with_py.py
#!/usr/bin/env python3
print("我甚至是个 Python 脚本，但可以直接像命令一样运行！")
EOF
chmod +x /tmp/with_py.py

# 4. 用 xxd 查看文件头前 16 字节（亲眼验证 23 21 就是 #!）
head -c 16 /tmp/with_bash.sh | xxd

# 5. 用 Python 的 subprocess 直接触发内核 execve，验证有无 Shebang 的天壤之别！
python3 -c '
import subprocess
for path in ["/tmp/no_shebang.sh", "/tmp/with_bash.sh", "/tmp/with_py.py"]:
    try:
        out = subprocess.check_output([path], text=True).strip()
        print(f"[成功] {path} -> {out}")
    except OSError as e:
        print(f"[失败] {path} -> {e}")
'

# 6. 清理临时文件
rm -f /tmp/no_shebang.sh /tmp/with_bash.sh /tmp/with_py.py
```

典型终端输出：

```text
00000000: 2321 2f62 696e 2f62 6173 680a 6563 686f  #!/bin/bash.echo
[失败] /tmp/no_shebang.sh -> [Errno 8] Exec format error: '/tmp/no_shebang.sh'
[成功] /tmp/with_bash.sh -> 我有标准 Bash Shebang，内核直接认识我！
[成功] /tmp/with_py.py -> 我甚至是个 Python 脚本，但可以直接像命令一样运行！
```

看看第一行十六进制转储中的 **`2321`**（`#!`）和底下鲜明的 `[Errno 8] Exec format error` 报错——一次实验，胜过死记硬背一百遍！

**🎯 关卡 7（Understanding Shebangs）解题思路**：
编写可执行脚本时，务必保证**文件第 1 行第 1 列**（前面不能有任何空行或空格！）写上本关要求的 Shebang（例如 `#!/bin/bash`、`/bin/sh` 或关卡指定的解释器路径），然后使用 `chmod +x` 赋予执行权限并直接执行脚本或交由关卡验证。

> [!TIP]
> **逆向视角衔接：文件头魔数（Magic Bytes）是逆向分析的第一眼线索**
> 当你以后拿到一个没有后缀名的陌生样本文件（例如叫 `payload` 或 `update_bin`），千万不要盲目猜测它是什么，而是第一时间用 `file` 或 `xxd` 看它的头部魔数：
> - 看到 `7f 45 4c 46`（`\x7fELF`）→ Linux 编译产物，交给 `readelf` / `objdump` / Ghidra / IDA；
> - 看到 `23 21`（`#!`）→ 可执行脚本文本，直接用 `cat` / `less` 静态阅读源码！
> 另外，在未来的二进制漏洞利用与逆向自动化中，给自己的 Python 脚本顶部加上 `#!/usr/bin/env python3` 并 `chmod +x solve.py`，就能直接 `./solve.py` 一键出 flag，这是安全研究员的标准工作流。

---

## 五、让脚本拥有“大脑”：位置参数与条件分支（关卡 8–11）

到现在为止，我们的脚本还是“死板”的：每次运行都机械地执行一模一样的命令。要让脚本真正成为灵活的程序，必须给它装上两样东西：**接收动态输入的能力（参数）**和**做判断的能力（条件分支）**。

### 5.1 接收外部输入：位置参数（关卡 8：Scripting with Arguments）

在终端运行一个命令时，我们经常在后面跟参数，比如 `cp src.txt dst.txt`。同样地，当你运行 `./myscript.sh foo bar` 时，Bash 会自动把命令行上的每一段文本依次装进一组内置的**位置参数（Positional Parameters）**变量里：

| 内置变量 | 含义说明 | 当执行 `./demo.sh alpha "beta gamma"` 时的值 |
| :---: | :--- | :--- |
| **`$0`** | 脚本本身被调用时的路径/名字 | `./demo.sh` |
| **`$1`** | 传入的第 1 个参数 | `alpha` |
| **`$2`** | 传入的第 2 个参数 | `beta gamma` |
| **`$3` … `${10}`** | 第 3 个及后续参数（超过 9 位须用花括号 `${10}`） | 空 |
| **`$#`** | 传入的参数**总个数**（不含 `$0`） | `2` |
| **`"$@"`** | 所有参数的列表（**保留每个参数的独立引号边界**，最推荐） | `"alpha"` `"beta gamma"` |
| **`"$*"`** | 所有参数拼接成的单个字符串（默认用空格连接） | `"alpha beta gamma"` |
| **`$?`** | 上一条命令的退出码 | `0`（若上一条成功） |

来动手写一个完整可运行的脚本 `/tmp/show_args.sh` 观察这些变量的实际表现：

```bash
# 1. 创建脚本 /tmp/show_args.sh
cat << 'EOF' > /tmp/show_args.sh
#!/bin/bash
# 打印脚本自身名称与传入的参数统计
echo "脚本名称 (\$0): $0"
echo "参数总数 (\$#): $#"
echo "第 1 个参数 (\$1): $1"
echo "第 2 个参数 (\$2): $2"
echo "全部参数 (\$@): $@"
EOF

# 2. 赋予可执行权限并传入不同参数测试
chmod +x /tmp/show_args.sh
/tmp/show_args.sh pwn "linux luminarium" 2026

# 3. 清理临时文件
rm -f /tmp/show_args.sh
```

典型终端输出：

```text
脚本名称 ($0): /tmp/show_args.sh
参数总数 ($#): 3
第 1 个参数 ($1): pwn
第 2 个参数 ($2): linux luminarium
全部参数 ($@): pwn linux luminarium 2026
```

注意在写脚本时，请养成**给变量加上双引号（如 `"$1"`、`"$@"`）**的铁律——如果第 2 个参数里包含空格（`"linux luminarium"`），不加双引号会导致它被再次按空格拆成两个词，引发各种隐蔽 Bug。

**🎯 关卡 8（Scripting with Arguments）解题思路**：
本关通常要求你编写一个脚本，读取传入的位置参数（例如 `$1`、`$2`），并把它们打印出来或转发传给靶场指定命令（如 `/challenge/... "$1"`）。务必注意保留双引号 `"$1"`，并在完成后按关卡要求运行或交由评测器调用。

---

### 5.2 单分支条件判断：`if ... then ... fi`（关卡 9：Scripting with Conditionals）

学会了传参，下一步就是让脚本根据参数值（或文件是否存在、命令是否成功）决定要不要干某件事。

Bash 中最基础的条件分支结构写作 **`if ... then ... fi`**（注意结尾是把 `if` 倒过来拼写的 **`fi`**！）：

```bash
if 条件命令
then
    # 当“条件命令”的退出码为 0 时执行这里的语句
    命令...
fi
```

你也可以用前面刚学过的分号 `;`，把 `then` 写到同一行（这是实际工程中最常见的紧凑写法）：

```bash
if 条件命令; then
    命令...
fi
```

#### 揭秘关键底层概念：`[` 其实是一条真实命令！

初学 Bash 时，几乎所有人都会疑惑：为什么 `if [ "$1" = "pwn" ]` 里，方括号 `[` 后面和 `]` 前面**必须打空格**？少了空格就报错？

来，在你的终端里敲一下 `type [` 和 `which [`，真相瞬间大白：

```bash
# 查看 [ 在 Shell 里的真实身份
type [
which [
ls -l /usr/bin/[
```

典型输出：

```text
[ is a shell builtin
/usr/bin/[
-rwxr-xr-x 1 root root 55672 ... /usr/bin/[
```

惊讶吗？**`[` 根本不是像 Python/C 里那样的语法符号，它是一条名字就叫 `[` 的命令**（等价于 `test` 命令），而末尾的 `]` 只是这条命令要求的最后一个参数！正因为 `[` 是命令名，所以它后面必须用空格隔开参数，就像 `echo hello` 不能写成 `echohello` 一样。

下面这张表整理了 `[ ... ]`（`test` 命令）中最常用的比较与文件测试运算符，建议收藏速查：

| 类别 | 运算符 | 含义（为真时退出码为 `0`） | 标准写法示例 |
| :--- | :---: | :--- | :--- |
| **字符串比较** | **`=`** 或 **`==`** | 两个字符串完全相等 | `[ "$1" = "pwn" ]` |
| **字符串比较** | **`!=`** | 两个字符串不相等 | `[ "$1" != "exit" ]` |
| **字符串空值** | **`-z`** / **`-n`** | `-z` 长度为 0（空串）；`-n` 长度非 0（非空） | `[ -z "$1" ]` / `[ -n "$1" ]` |
| **整数比较** | **`-eq`** / **`-ne`** | 等于（Equal） / 不等于（Not Equal） | `[ "$#" -eq 2 ]` |
| **整数比较** | **`-gt`** / **`-ge`** | 大于（Greater Than） / 大于等于 | `[ "$count" -gt 10 ]` |
| **整数比较** | **`-lt`** / **`-le`** | 小于（Less Than） / 小于等于 | `[ "$count" -le 5 ]` |
| **文件检测** | **`-e`** / **`-f`** | `-e` 路径存在；`-f` 存在且是普通文件 | `[ -f "/etc/passwd" ]` |
| **文件检测** | **`-d`** / **`-x`** | `-d` 存在且是目录；`-x` 存在且当前用户可执行 | `[ -x "./solve.sh" ]` |

动手测试一段标准的 `if` 脚本（关卡 9 风格）：

```bash
cat << 'EOF' > /tmp/check_one.sh
#!/bin/bash
# 如果第 1 个参数等于 "pwn"，则输出 "college"
if [ "$1" = "pwn" ]; then
    echo "college"
fi
EOF

chmod +x /tmp/check_one.sh
echo "--- 传入 pwn ---"
/tmp/check_one.sh pwn
echo "--- 传入 other ---"
/tmp/check_one.sh other
rm -f /tmp/check_one.sh
```

典型终端输出：

```text
--- 传入 pwn ---
college
--- 传入 other ---
```

可以看到，传入 `other` 时条件不满足（`[ "other" = "pwn" ]` 返回退出码 `1`），所以 `then` 里面的语句被跳过，什么也没输出。

---

### 5.3 兜底默认分支：`else`（关卡 10：Scripting with Default Cases）

在真实脚本里，条件不满足时我们通常不想让程序一声不吭地结束，而是希望给用户一个默认的兜底反馈（例如打印“参数错误”或执行默认操作）。这时只需在 `if` 块末尾加上 **`else`** 分支：

```bash
if [ 条件 ]; then
    # 条件成立（退出码 0）时执行
    ...
else
    # 条件不成立（退出码非 0）时的默认兜底分支
    # 注意：else 后面既不跟条件，也不加 then！
    ...
fi
```

来运行一个完整示例（关卡 10 风格）：

```bash
cat << 'EOF' > /tmp/check_default.sh
#!/bin/bash
# 检查传入的第 1 个参数是否为 "pwn"
if [ "$1" = "pwn" ]; then
    echo "欢迎来到 pwn.college！"
else
    # 当 $1 不是 "pwn"（包括根本没传参数）时，一律走默认分支
    echo "未知口令：'$1'（请传入 pwn）"
fi
EOF

chmod +x /tmp/check_default.sh
/tmp/check_default.sh pwn
/tmp/check_default.sh hello
/tmp/check_default.sh
rm -f /tmp/check_default.sh
```

典型终端输出：

```text
欢迎来到 pwn.college！
未知口令：'hello'（请传入 pwn）
未知口令：''（请传入 pwn）
```

留意最后一次不传任何参数调用 `/tmp/check_default.sh` 时，正因为我们在条件里把 `$1` 用双引号包成了 **`"$1"`**，脚本才优雅地走入了 `else` 分支而没有语法崩溃！

---

### 5.4 多路条件分支：`elif` 与复合条件（关卡 11：Scripting with Multiple Conditions）

当脚本需要区分 **3 种及以上**情况时，比如参数是 `pwn` 就输出 A、是 `hack` 就输出 B、是 `learn` 就输出 C、其他一律输出默认提示，我们可以使用 **`elif`**（`else if` 的缩写）串联任意多个判断分支：

```bash
if [ 条件1 ]; then
    # 分支 1
elif [ 条件2 ]; then
    # 分支 2（仅当条件 1 不成立时才会检查条件 2）
elif [ 条件3 ]; then
    # 分支 3
else
    # 以上全都不成立时的兜底分支
fi
```

另外，如果你需要在**同一个条件里同时检查两件事**（比如“参数个数等于 2 **且**第 1 个参数是 `admin`”），可以直接把本课第二章学的 `&&` 和 `||` 拿来连接两个 `[ ... ]` 测试命令（或者使用 Bash 专属增强语法 `[[ ... && ... ]]`）：

```bash
# 写法 A：标准 POSIX 风格，用 && 连接两个 [ ... ] 命令（兼容性最好）
if [ "$#" -eq 2 ] && [ "$1" = "admin" ]; then
    echo "校验通过"
fi

# 写法 B：Bash 增强双中括号 [[ ... ]]（支持在内部直接写 && / ||，且无需担心空变量报错）
if [[ "$#" -eq 2 && "$1" == "admin" ]]; then
    echo "校验通过"
fi
```

来运行一个完整的多条件脚本 `/tmp/multi_check.sh`，体验 `if / elif / else` + 复合条件的实战写法：

```bash
cat << 'EOF' > /tmp/multi_check.sh
#!/bin/bash
# 演示多路条件分支与参数校验

# 分支 1：先检查用户是否忘了传参数（$# 等于 0）
if [ "$#" -eq 0 ]; then
    echo "用法: $0 <模式> [可选密钥]"
    exit 1
# 分支 2：同时满足两个条件（模式为 secret 且第 2 个参数为 1337）
elif [ "$1" = "secret" ] && [ "$2" = "1337" ]; then
    echo "[+] 高级模式已解锁！"
# 分支 3：单条件匹配 pwn
elif [ "$1" = "pwn" ]; then
    echo "[*] 你选择了 pwn 模式 -> college!"
# 分支 4：单条件匹配 hack
elif [ "$1" = "hack" ]; then
    echo "[*] 你选择了 hack 模式 -> the planet!"
# 兜底分支：其余任意输入
else
    echo "[-] 未知模式: $1"
fi
EOF

chmod +x /tmp/multi_check.sh

# 依次测试 5 种不同输入路径
/tmp/multi_check.sh
/tmp/multi_check.sh pwn
/tmp/multi_check.sh hack
/tmp/multi_check.sh secret 1337
/tmp/multi_check.sh unknown

# 清理
rm -f /tmp/multi_check.sh
```

典型终端输出：

```text
用法: /tmp/multi_check.sh <模式> [可选密钥]
[*] 你选择了 pwn 模式 -> college!
[*] 你选择了 hack 模式 -> the planet!
[+] 高级模式已解锁！
[-] 未知模式: unknown
```

> [!NOTE]
> **拓展认识 `case ... esac` 语法**：在阅读系统脚本（例如 `/etc/init.d/` 或软件安装脚本）时，你还会经常见到一种专门针对单一变量做多值匹配的 `case` 写法（作用类似 C 语言的 `switch`），其中 `*)` 就是默认兜底分支：
> ```bash
> case "$1" in
>     pwn)
>         echo "college"
>         ;;
>     hack)
>         echo "the planet"
>         ;;
>     *)
>         echo "unknown"
>         ;;
> esac
> ```
> 在 pwn.college 的关卡 9–11 中，重点训练的是 `if` → `else` → `elif` 体系，不过顺手认得 `case ... esac`，能让你在关卡 12 及日后阅读别人脚本时畅通无阻。

动手编写带条件判断的 Bash 脚本前，先提前扫清下面这四个新手最高频的语法雷区：

> [!WARNING]
> **Bash 脚本新手四大高频踩雷区（90% 的报错都源于此！）**
> 1. **方括号 `[` / `]` 漏掉空格**：写成 `if ["$1"="pwn"]` 会直接报错 `command not found`。记住口诀：**`[` 后、`]` 前、运算符两侧，统统要有空格**（例如 `if [ "$1" = "pwn" ]; then`）。
> 2. **变量不加双引号**：如果写成 `if [ $1 = "pwn" ]`，一旦调用者没传参数（`$1` 展开为空），整句会变成 `if [ = "pwn" ]`，立刻触发 `[: =: unary operator expected` 语法崩溃！**永远写成 `"$1"`**。
> 3. **在 `[ ... ]` 里用 `>` / `<` 比较大小**：在单中括号 `[ "$a" > "$b" ]` 中，`>` **不会被当成大于号，而是被 Bash 当成输出重定向符**，直接在当前目录凭空创建一个名为 `$b` 的空文件，且只要 `$a` 非空就会误判为真（等价于 `[ "$a" ]`）！比较整数必须用 **`-gt` / `-lt` / `-ge` / `-le`**。
> 4. **Windows 换行符（CRLF）幽灵报错**：如果在 Windows 记事本写好脚本再传到 Linux，第一行 `#!/bin/bash\r` 末尾多出的回车符 `\r` 会让内核去寻找一个不存在的 `/bin/bash^M` 解释器，报出经典错题：`bad interpreter: No such file or directory`。遇到时用 `file script.sh` 检查是否含 `CRLF`，再用 `sed -i 's/\r$//' script.sh` 或 `dos2unix script.sh` 一键修复！

---

## 六、从“写脚本”到“审脚本”：阅读与逆向分析 Shell 脚本（关卡 12）

学完前面 11 关，你已经能自己写脚本了。而本模块的压轴关卡 **关卡 12：Reading Shell Scripts** 视角一转，提出了一个极具安全与逆向思维的现实真相：

> **在 Linux 系统里，大量你以为是“黑盒程序”的命令和工具，实际上根本不是编译后的机器码，而是纯文本的 Shell 脚本！**

例如，你可以现在就在自己的 Linux 终端里跑一条 `file $(which ldd)` 或 `file /usr/bin/which` 看看——连每天用来查动态链接库的 `ldd`，本质上都是一段几百行的 Bash 脚本！

同样，在 pwn.college 的 **Reading Shell Scripts** 关卡中，靶场程序（例如 `/challenge/run`）本身就是一个可读的 Shell 脚本，里面藏着硬编码的口令、检查逻辑或特定执行条件。与其像无头苍蝇一样盲猜输入，不如直接**读它的源码**！

### 6.1 静态审计 Shell 脚本的四步标准流程

无论是在靶场解题，还是日后在工作中审查来路不明的脚本，请始终遵循下面这套**安全、专业、不踩坑**的四步分析法：

1. **第一步：先侦察文件类型（`file`），切忌盲目 `cat`！**
   如果目标其实是 ELF 二进制，直接 `cat` 会把一堆乱码控制字符刷进终端，甚至把终端显示搞花。先运行 `file /challenge/run`：
   - 如果输出包含 `shell script, ASCII text executable`（或 `Bourne-Again shell script`），说明是明文脚本，可以放心阅读！
2. **第二步：带行号通读源码（`cat -n` / `less`）**
   用 `cat -n /challenge/run` 或 `less -N /challenge/run` 逐行查看，脚本较长时在 `less` 中按 `/` 搜索关键字（如 `flag`、`if`、`pass`、`secret`）。
3. **第三步：顺藤摸瓜还原控制流与判定条件**
   重点圈出四类关键语句：
   - **Shebang 与变量定义**：脚本开头定义了哪些常量或动态拼出来的字符串？
   - **输入来源**：脚本是通过位置参数（`$1`、`$2`）、标准输入（`read`），还是环境变量（`$SECRET`）读取你的输入？
   - **条件判断**：`if` / `elif` / `case` 到底在比对什么？有没有取反 `!` 或 `&&` / `||` 组合条件？
   - **目标出口**：哪一条分支最终会执行读取 `/flag` 或打印成功的动作？
4. **第四步：先审后跑，构造精准输入验证**
   把满足所有前置条件的参数/输入构造好，再执行脚本拿下结果。（**安全铁律**：面对网上下载的未知脚本，**永远先读懂它干了什么，再决定是否运行**，切勿直接 `curl ... | sudo bash`！）

### 6.2 动手演练：亲手“静态逆向”一个本地模拟靶场脚本

下面我们在 `/tmp` 下亲手创建一个模拟关卡 12 风格的“锁门脚本” `/tmp/mock_challenge.sh`，并完整演练一次四步静态审计与破解流程：

```bash
# 1. 生成模拟靶场脚本（假设你事先不知道里面的密码逻辑）
cat << 'EOF' > /tmp/mock_challenge.sh
#!/bin/bash
# 模拟一个需要通过多重脚本校验的靶场程序

PART_A="pwn"
PART_B="2026"
EXPECTED="${PART_A}_${PART_B}"

if [ "$#" -ne 2 ]; then
    echo "[-] 错误：需要恰好传入 2 个参数！"
    exit 1
fi

if [ "$1" = "unlock" ] && [ "$2" = "$EXPECTED" ]; then
    echo "[+] 校验通过！模拟 Flag: pwn.college{demo_reading_shell_scripts}"
else
    echo "[-] 校验失败，请继续分析源码！"
    exit 1
fi
EOF
chmod +x /tmp/mock_challenge.sh

# 2. 【审计步骤 1】先用 file 确认文件类型，确认是明文脚本而非二进制
file /tmp/mock_challenge.sh

# 3. 【审计步骤 2】带行号静态阅读源码
cat -n /tmp/mock_challenge.sh

# 4. 【审计步骤 3 & 4】分析源码得出：
#    - 必须传 2 个参数（$# -eq 2）
#    - $1 必须是 "unlock"
#    - $2 必须是 "$EXPECTED"，即 "pwn_2026"
#    直接构造输入验证！
/tmp/mock_challenge.sh unlock pwn_2026

# 5. 清理测试脚本
rm -f /tmp/mock_challenge.sh
```

典型终端输出：

```text
/tmp/mock_challenge.sh: Bourne-Again shell script, UTF-8 Unicode text executable
     1  #!/bin/bash
     2  # 模拟一个需要通过多重脚本校验的靶场程序
     3
     4  PART_A="pwn"
     5  PART_B="2026"
     6  EXPECTED="${PART_A}_${PART_B}"
     ...
[+] 校验通过！模拟 Flag: pwn.college{demo_reading_shell_scripts}
```

> [!TIP]
> **逆向视角衔接：恭喜你完成了人生第一次“静态代码逆向”！**
> 别小看读懂一段 Bash 脚本这件事——你刚刚执行的思维动作，与以后用 Ghidra / IDA Pro 逆向分析一个百万行级的 C/C++ 二进制程序，**在方法论上完全同构**：
> - 今天你看到的是 `if [ "$1" = "unlock" ] && [ "$2" = "$EXPECTED" ]`；
> - 三个月后你在反编译器里看到的只是它的“机器码翻译版”：`if (argc == 3 && strcmp(argv[1], "unlock") == 0 && strcmp(argv[2], expected) == 0)`。
> 此外，在真实的 Linux 应急响应与恶意软件分析中，大量攻击载荷（Dropper）、挖矿木马守护脚本、SSH 后门持久化脚本都直接写成 Shell 脚本（藏在 `~/.bashrc`、`/etc/profile` 或定时任务里）。能快速看穿一段混淆或嵌套的 Shell 脚本，是每一位逆向与安全工程师的看家本领。

---

## 七、全模块 12 关实战地图与通关自查

现在，打开浏览器前往 pwn.college 的 [**Chaining Commands** 模块页面](https://pwn.college/linux-luminarium/chaining/)，对照下表逐关实战演练吧！

| 关卡 | 官方英文名称 | 本关核心考点 | 核心命令 / 编写思路 |
| :---: | :--- | :--- | :--- |
| **01** | **Chaining with Semicolons** | 分号 `;` 无条件顺序链式执行 | `/challenge/pwn; /challenge/college` |
| **02** | **Building on Success** | 逻辑与 `&&`（前序退出码为 `0` 才继续） | `/challenge/first-success && /challenge/second` |
| **03** | **Handling Failure** | 逻辑或 `\|\|`（前序退出码非 `0` 才兜底） | `/challenge/first-failure \|\| /challenge/second` |
| **04** | **Your First Shell Script** | 将多条命令写入 `x.sh` 并用 `bash` 执行 | 将 `/challenge/pwn` 与 `/challenge/college` 写入 `x.sh`，运行 `bash x.sh` |
| **05** | **Redirecting Script Output** | 将整个脚本的汇聚输出重定向或管道转发 | 把脚本整体作为单条命令，执行 `bash x.sh > 文件` 或 `bash x.sh \| 目标程序` |
| **06** | **Executable Shell Scripts** | 用 `chmod +x` 赋予执行权限并直接运行 | `chmod +x x.sh` 后，使用 `./x.sh`（或指定路径）直接执行 |
| **07** | **Understanding Shebangs** | 首行编写 `#!<解释器路径>` 让内核直接解析 | 确保第 1 行第 1 列写 `#!/bin/bash`（或关卡指定解释器），加 `+x` 后直接执行 |
| **08** | **Scripting with Arguments** | 使用位置参数 `$1`、`$2` 等接收外部输入 | 在脚本中用双引号安全引用 `"$1"` 等参数并按关卡要求输出或转发 |
| **09** | **Scripting with Conditionals** | 单分支条件判断 `if [ ... ]; then ... fi` | 严守 `[` / `]` 内侧空格规范与变量双引号，匹配条件后执行对应动作 |
| **10** | **Scripting with Default Cases** | 兜底分支 `if ... then ... else ... fi` | 在 `if` 不成立时通过 `else` 处理默认/未匹配情况 |
| **11** | **Scripting with Multiple Conditions** | 多路分支 `elif` 与复合条件判断 | 使用 `if ... elif ... else ... fi` 按顺序精准分流多个不同输入条件 |
| **12** | **Reading Shell Scripts** | 静态阅读并逆向分析已有 Shell 脚本 | 先 `file` 确认类型，再用 `cat -n` / `less` 读懂 `/challenge/` 脚本逻辑并构造正确输入 |

---

## 课后动手小练习

以下 3 道练习均可在你的本地 Linux 终端（或 pwn.college 练习环境）直接复现。先独立思考并在脑中推演结果，再展开答案验证！

### 练习 1：火眼金睛——预测命令链的短路输出

在不运行终端的情况下，请先在大脑中逐条推演下面 4 条命令分别会**在屏幕上打印出什么文字**（提示：内置命令 `true` 什么也不输出且退出码恒为 `0`；`false` 什么也不输出且退出码恒为 `1`）：

```bash
# 题目 A
false; echo "A1" && echo "A2"

# 题目 B
false && echo "B1" || echo "B2"

# 题目 C
true || echo "C1" && echo "C2"

# 题目 D
true && false || echo "D1"
```

<details>
<summary>点击查看参考答案与解析</summary>

你可以直接在终端里把这 4 条命令跑一遍验证，正确输出依次为：

- **题目 A 输出**：
  ```text
  A1
  A2
  ```
  **解析**：分号 `;` 的优先级低于 `&&` / `||`（相当于把命令拆成了前后两句）。先执行 `false`（失败，但因为后面是 `;` 所以无视）；接着执行 `echo "A1" && echo "A2"`，`echo "A1"` 成功（退出码 `0`），于是继续执行 `echo "A2"`。

- **题目 B 输出**：
  ```text
  B2
  ```
  **解析**：`&&` 与 `||` 同优先级且**从左到右结合**。先算 `false && echo "B1"`：`false` 退出码为 `1`，短路跳过 `B1`，整个左半边结果仍为 `1`；再算 `(1) || echo "B2"`：前面是失败状态，触发兜底执行 `echo "B2"`。

- **题目 C 输出**：
  ```text
  C2
  ```
  **解析**：最容易看走眼的一题！因为从左到右结合，先算 `true || echo "C1"`：`true` 成功（`0`），所以短路跳过 `C1`，但此时左半边整体退出码是 `0`；紧接着右边的 `&& echo "C2"` 看到左边退出码是 `0`，于是 **`C2` 依然会被执行**！

- **题目 D 输出**：
  ```text
  D1
  ```
  **解析**：这就是正文警告过的经典陷阱！`true` 成功（`0`）触发 `false`（返回 `1`）；左侧整体变成 `1` 后，竟然触发了右侧的 `|| echo "D1"`！

</details>

---

### 练习 2：逆向实用工具实战——编写二进制快检脚本 `inspect_bin.sh`

请你把本课学到的 **Shebang + 可执行权限 + 位置参数 + `if / elif / else` + 文件测试**全部融会贯通，在 `/tmp/inspect_bin.sh` 编写一个能在后续逆向学习中真正用上的文件快检小脚本，满足以下需求：

1. 顶部使用标准 Bash Shebang，赋予可执行权限，能用 `/tmp/inspect_bin.sh <路径>` 直接运行；
2. 如果传入的参数个数不等于 `1`（`$# -ne 1`），打印用法提示并以退出码 `1` 退出；
3. 如果目标路径不存在（`! -e "$1"`），打印“文件不存在”并以退出码 `2` 退出；
4. 如果目标是目录（`-d "$1"`），打印“这是一个目录”并列出里面文件数量；
5. 如果目标是普通文件且具有可执行权限（`-f "$1"` 且 `-x "$1"`），打印“可执行文件”，并调用 `file "$1"` 展示它的底层类型（区分是 ELF 还是脚本）；
6. 其余情况（例如普通不可执行文本文件），走 `else` 默认分支打印“普通不可执行文件”并同样调用 `file "$1"`。

<details>
<summary>点击查看参考答案与解析</summary>

完整可运行的创建、测试与清理命令如下：

```bash
# 1. 编写带完整注释的 inspect_bin.sh
cat << 'EOF' > /tmp/inspect_bin.sh
#!/bin/bash
# 逆向入门实用脚本：快速检查目标路径的属性与底层文件类型

# 检查参数数量是否恰好为 1
if [ "$#" -ne 1 ]; then
    echo "用法: $0 <目标文件或目录路径>"
    exit 1
fi

TARGET="$1"

# 多路条件判断目标状态
if [ ! -e "$TARGET" ]; then
    echo "[-] 错误：路径不存在 -> $TARGET"
    exit 2
elif [ -d "$TARGET" ]; then
    # 统计目录内条目数
    COUNT=$(ls -1A "$TARGET" | wc -l)
    echo "[*] 目录: $TARGET（包含 $COUNT 个条目）"
elif [ -f "$TARGET" ] && [ -x "$TARGET" ]; then
    echo "[+] 可执行文件: $TARGET"
    file "$TARGET"
else
    echo "[*] 普通不可执行文件: $TARGET"
    file "$TARGET"
fi
EOF

# 2. 赋予可执行权限
chmod +x /tmp/inspect_bin.sh

# 3. 覆盖全部 5 条分支进行测试
/tmp/inspect_bin.sh
/tmp/inspect_bin.sh /no/such/file
/tmp/inspect_bin.sh /tmp
/tmp/inspect_bin.sh /bin/ls
/tmp/inspect_bin.sh /tmp/inspect_bin.sh
/tmp/inspect_bin.sh /etc/passwd

# 4. 测试完成后清理临时脚本
rm -f /tmp/inspect_bin.sh
```

**典型终端输出**：

```text
用法: /tmp/inspect_bin.sh <目标文件或目录路径>
[-] 错误：路径不存在 -> /no/such/file
[*] 目录: /tmp（包含 18 个条目）
[+] 可执行文件: /bin/ls
/bin/ls: ELF 64-bit LSB pie executable, x86-64, ...
[+] 可执行文件: /tmp/inspect_bin.sh
/tmp/inspect_bin.sh: Bourne-Again shell script, UTF-8 Unicode text executable
[*] 普通不可执行文件: /etc/passwd
/etc/passwd: ASCII text
```

留意输出里 `/bin/ls` 与 `/tmp/inspect_bin.sh` 的对比：同样都是 `[+] 可执行文件`，但 `file` 一眼就能通过魔数把 ELF 机器码程序与 Bash 脚本区分开来！

</details>

---

### 练习 3：微型脚本静态逆向——不靠瞎猜破解 `gatekeeper.sh`

假设你在某道 CTF 热身题中拿到了如下一段可读的门禁脚本 `gatekeeper.sh`：

```bash
#!/bin/bash

KEY_1="rev"
KEY_2="erse"
TOKEN="${KEY_1}${KEY_2}_42"

if [ "$#" -lt 2 ]; then
    echo "DENIED: need at least 2 args"
    exit 1
fi

if [ "$1" != "open" ]; then
    echo "DENIED: wrong action"
    exit 1
elif [ "$2" = "$TOKEN" ] && [ -n "$MAGIC_ENV" ]; then
    echo "ACCESS GRANTED: flag{shell_static_analysis_ok}"
else
    echo "DENIED: missing token or magic env"
    exit 1
fi
```

请你仅通过阅读代码回答：
1. 要让脚本打印出 `ACCESS GRANTED`，在终端执行 `./gatekeeper.sh` 时需要同时满足哪 **3 个条件**？
2. 写出一条在终端里**单行即可通关**的完整执行命令（提示：回顾模块 7，如何在单条命令前临时设置一个环境变量并传给该程序？）。

<details>
<summary>点击查看参考答案与解析</summary>

1. **静态分析得出的 3 个必备条件**：
   - **条件 1（参数数量与 `$1`）**：`$#` 至少为 `2`，且第 1 个参数 `$1` 必须严格等于字符串 `open`（否则落入第一个 `if` 退出）。
   - **条件 2（第 2 个参数 `$2`）**：必须等于变量 `TOKEN` 展开后的值。看第 3–5 行拼接：`KEY_1="rev"`、`KEY_2="erse"`，因此 `TOKEN` 为 **`reverse_42`**。
   - **条件 3（环境变量 `MAGIC_ENV`）**：`[ -n "$MAGIC_ENV" ]` 要求环境变量 `MAGIC_ENV` 必须**非空**（赋任意非空值如 `1` 或 `yes` 均可）。

2. **单行通关验证命令**：
   在本地把脚本保存为 `/tmp/gatekeeper.sh` 并加上 `+x` 后，只需在命令前注入临时环境变量 `MAGIC_ENV=1` 即可一行拿到结果：

   ```bash
   # 在命令前临时传入非空环境变量 MAGIC_ENV，同时传入两个位置参数
   MAGIC_ENV=1 /tmp/gatekeeper.sh open reverse_42
   ```

   **预期输出**：

   ```text
   ACCESS GRANTED: flag{shell_static_analysis_ok}
   ```

   这条小练习同时综合了**变量拼接、位置参数、条件分支、非空测试 `-n` 与单次环境变量注入**，正是真实逆向与安全挑战中最常见的基础逻辑组合。

</details>

<!-- NEXT_STEP_NAV_START -->
---

> ⬅️ 上一课：[Perceiving Permissions（洞察 Linux 文件权限、归属与 S…](./14-dojo-perceiving-permissions.md) ｜ 📖 [本课目录](./README.md) ｜ ➡️ 下一课：[Terminal Multiplexing（终端复用：`screen` 与 `tmu…](./16-dojo-terminal-multiplexing.md)
