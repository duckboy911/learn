# 靶场模块 6：Practicing Piping（精通管道、重定向与进程数据流）

> 📍 **当前位置**：[首页](../../README.md) › [🧭 通关向导](../../LEARNING-PATH.md) › [阶段 0](../README.md) › [0.3 Linux 命令行实操（Linux Luminarium）](./README.md) › 第 9 / 20 课

> | 项目 | 内容 |
> | :--- | :--- |
> | **所属阶段** | [阶段 0：通用打底——Python、计算机通识与 Linux](../README.md) |
> | **所属课程** | [0.3 Linux 命令行实操 — pwn.college Linux Luminarium](./README.md)（第 9 / 20 课） |
> | **原视频 / 课程链接** | [Linux Luminarium Dojo Module 6: Practicing Piping（在线靶场模块）](https://pwn.college/linux-luminarium/piping/) |
> | **官方参考资料** | [pwn.college Linux Luminarium 总入口](https://pwn.college/linux-luminarium/) ｜ [GNU Bash Reference Manual: Redirections](https://www.gnu.org/software/bash/manual/html_node/Redirections.html) |
> | **前置知识** | 已完成 [模块 3：Comprehending Commands](./06-dojo-comprehending-commands.md)（熟悉 `cat`、`grep`、`diff`）与 [模块 5：File Globbing](./08-dojo-file-globbing.md)，了解基本命令行参数与路径操作 |
> | **资料溯源** | 基于 pwn.college Linux Luminarium 官方模块《Practicing Piping》全部 15 个实操关卡正文、POSIX 文件描述符规范与 GNU Bash I/O 重定向机制系统编写 |

---

## 本节学习目标

学完本课并亲手完成 [Practicing Piping](https://pwn.college/linux-luminarium/piping/) 的全部 15 个在线关卡后，你将能够：

1. 准确说出 Linux 进程默认的三大标准通信通道（`stdin` / `stdout` / `stderr`）及其对应的**文件描述符编号**（`0` / `1` / `2`），明白 Shell 在命令执行前如何改接这些通道。
2. 熟练运用 `>`（覆写输出）、`>>`（追加输出）、`2>`（错误输出）与 `<`（输入重定向）控制程序读写来源，并能避开“先截断清空再执行”与 `2>&1` 先后顺序两大经典陷阱。
3. 掌握管道符 `|` 的内存流式传输原理，能够组合 `grep`、`grep -v`、`sed` 与 `tee` 搭出零临时文件的实时过滤、清洗与流量窃听流水线。
4. 理解 Bash **进程替换**（`<(...)` 与 `>(...)`）如何将命令输出或输入伪装成 `/dev/fd/N` 路径，能够实现无临时文件 `diff`、一对多并发分发以及 `stdout`/`stderr` 双流拆管路由。
5. 掌握**命名管道（Named Pipe / FIFO）**的创建（`mkfifo`）与读写阻塞同步语义，能够让两个独立进程通过文件系统路径直接完成内存级数据通信。

---

## 核心英文术语对照表

> [!NOTE]
> 在 Linux 手册页（`man`）、Bash 报错和逆向分析工具（如 `strace`、GDB、`pwntools`）中，输入输出机制几乎都用英文简称表示。把这 13 个核心术语彻底记熟，后面读任何系统底层文档都会顺畅得多。

| 英文术语 | 中文含义 | 本课核心理解 |
| :--- | :--- | :--- |
| **Standard Input (`stdin`)** | 标准输入 | 进程默认读取输入数据的通道，文件描述符为 **FD 0**，默认连接到你的键盘 |
| **Standard Output (`stdout`)** | 标准输出 | 进程默认输出正常结果的通道，文件描述符为 **FD 1**，默认打印到终端屏幕 |
| **Standard Error (`stderr`)** | 标准错误 | 进程专门用于输出报错、提示或诊断信息的通道，文件描述符为 **FD 2**，默认也打印到终端 |
| **File Descriptor (`FD`)** | 文件描述符 | Linux 内核用来标识每个进程已打开通信通道（文件、终端、管道、网络套接字等）的非负整数编号 |
| **I/O Redirection** | 输入输出重定向 | 在程序启动前，由 Shell 把进程的某个 FD 从默认终端改接到指定文件或另一个 FD 上 |
| **Truncation** | 截断（清空覆写） | 使用 `>` 重定向到已存在文件时，Shell 会先把文件长度截断为 0 字节，原内容会立即丢失 |
| **Append Mode** | 追加模式 | 使用 `>>` 重定向输出时，保留文件原有内容，把新输出接在文件末尾 |
| **Pipe (`\|`)** | 匿名管道 | 连接前一个命令的 `stdout` 与后一个命令的 `stdin` 的内核内存通道，数据流式传输不落盘 |
| **Pipeline** | 命令流水线 | 用多个管道符 `\|` 把若干单一职责的工具串联成一条完整的数据处理链条 |
| **Invert Match** | 反向匹配 | `grep -v` 的核心行为：只保留**不包含**指定关键词的行，用于批量剔除干扰噪音 |
| **Stream Editor (`sed`)** | 流编辑器 | 逐行读入文本流并按规则做行内替换、删除或提取的工具，最常用语法为 `s/旧/新/g` |
| **Process Substitution** | 进程替换 | Bash 的 `<(cmd)` 与 `>(cmd)` 语法，把子进程数据流包装成 `/dev/fd/N` 虚拟路径传给外层命令 |
| **Named Pipe (`FIFO`)** | 命名管道（先进先出队列） | 由 `mkfifo` 在文件系统上创建的持久化管道节点（类型为 `p`），读写两端按先后顺序同步阻塞传输 |

---

## 一、模块全景与 Linux 三大标准数据流（FD 0 / 1 / 2）

为什么 Unix/Linux 命令行历经五十多年依然是工程师和安全研究员最高效的武器？核心答案并不在于某一个命令有多复杂，而在于 **Unix 哲学**：**让每个程序只专注做好一件事，然后通过标准输入输出与管道把它们像乐高积木一样自由拼装起来。**

在 pwn.college 的 **Practicing Piping** 模块中，官方安排了 **15 个循序渐进的关卡**。我们可以把它们划分为五个能力阶梯：

```mermaid
flowchart TD
    M["Practicing Piping 15 关学习全景"] --> S1["阶段 1：基础文件重定向（第 1-5 关）"]
    M --> S2["阶段 2：管道与实时检索（第 6-8 关）"]
    M --> S3["阶段 3：流过滤、清洗与窃听（第 9-11 关）"]
    M --> S4["阶段 4：进程替换与双流拆管（第 12-14 关）"]
    M --> S5["阶段 5：持久化命名管道（第 15 关）"]

    S1 --> L1["覆盖输出 > 与追加输出 >>"]
    S1 --> L2["错误重定向 2> 与输入重定向 <"]

    S2 --> L3["先落盘再 grep 与管道实时 grep"]
    S2 --> L4["合并 stderr 入管道（2>&1）"]

    S3 --> L5["反向排除 grep -v 与行内清洗 sed"]
    S3 --> L6["管道三通分流偷窥 tee"]

    S4 --> L7["输入进程替换 <(cmd) 与输出替换 >(cmd)"]
    S4 --> L8["stdout 与 stderr 拆管分流"]

    S5 --> L9["mkfifo 创建持久化 FIFO 管道"]
```

在开始逐关拆解前，先看清最底层的模型——**Linux 进程的文件描述符表（File Descriptor Table）**。

在 Linux 中，**每个正在运行的进程**一出生就会默认拥有三条现成的通信通道，它们用整数编号 **File Descriptor（文件描述符，简称 FD）** 来登记：

```text
                       +-----------------------------+
  键盘输入 (Terminal)   |  FD 0 : stdin  (标准输入)     |  <---  <  (隐式 0<)
  ===================> |                             |
                       |      Linux 进程 Process      |
  终端屏幕 (Terminal)   |  FD 1 : stdout (标准输出)     |  ===>  >  (隐式 1>) / >> / |
  <=================== |                             |
                       |  FD 2 : stderr (标准错误)     |  ===>  2> / 2>>
  终端屏幕 (Terminal)   +-----------------------------+
  <===================
```

为什么要把“正常输出（FD 1）”和“错误/提示信息（FD 2）”刻意拆成两条独立的通道，而不是全都往同一条通道里打印？

设想一下：你运行一个程序，它一方面要输出干净的结构化数据（例如一个 flag、一份 JSON 或一段反汇编结果），另一方面又想在终端上告诉你“正在处理第 3 步……”或“某目录权限不足无法读取”。因为 `stdout` 和 `stderr` 是分离的，你可以放心地把 `stdout` 重定向进文件或送给下一个程序处理，同时依然能在屏幕上看到 `stderr` 的状态提示，**绝不会让报错文字污染真正的有效数据！**

> [!TIP]
> **逆向视角衔接：为什么二进制逆向离不开 FD 与数据流控制？**
> 在后续学习二进制逆向与漏洞分析时，你会高频碰到以下场景：
> 1. **区分程序输出与调试器/追踪器日志**：例如 `strace ./target` 默认把系统调用追踪日志打印到 **FD 2 (`stderr`)**，而目标程序自身的运行结果打印到 **FD 1 (`stdout`)**。如果不懂 `2>` 和 `2>&1`，你甚至无法用 `grep` 去搜索 `strace` 的结果！
> 2. **把二进制 Payload 精准喂给目标程序**：很多逆向/Pwn 题目要求输入包含不可见字节（如 `\x00`、`\xde\xad\xbe\xef`），键盘根本敲不出来，只能用 Python 生成文件或通过管道直接灌进目标程序的 **FD 0 (`stdin`)**。

---

## 二、基础文件重定向：掌控 `>`、`>>`、`2>` 与 `<`（关卡 1–5）

这一组 5 个关卡让你亲手拨动进程的三个默认开关（FD 0 / FD 1 / FD 2），把原本连向终端屏幕或键盘的通道改接到磁盘文件上。

### 2.1 `>` 覆写输出重定向（关卡 1 `Redirecting output` & 关卡 2 `Redirecting more output`）

- **核心语法**：`命令 > 目标文件`（完整写法是 `命令 1> 目标文件`，因为省略编号时默认操作 **FD 1**）
- **底层行为**：Shell 会先打开（若不存在则创建）目标文件，如果文件已存在则**立刻清空其全部原有内容（Truncation，截断）**，然后把命令的 `stdout` 接到该文件上。

在**第 1 关 `Redirecting output`** 中，靶场要求你把大写单词 `PWN` 写入名为 `COLLEGE`（全大写）的文件中；在**第 2 关 `Redirecting more output`** 中，`/challenge/run` 只有在你把它的标准输出重定向到 `myflag` 文件时，才会把 flag 写进去。

看一个完整可复现的操作演示：

```bash
# 关卡 1 思路：将 echo 的标准输出（PWN）重定向写入名为 COLLEGE 的文件
echo PWN > COLLEGE

# 用 cat 读取文件内容，验证确实写入了 PWN
cat COLLEGE

# 关卡 2 思路：先确认当前目录下没有残留同名文件/目录/软链接 myflag
rm -rf myflag

# 将 /challenge/run 的 stdout 重定向到 myflag（注意终端上仍会显示 stderr 里的提示文字）
/challenge/run > myflag

# 查看被保存下来的 flag 文件
cat myflag
```

**典型终端输出示例**：

```text
hacker@dojo:~$ echo PWN > COLLEGE
hacker@dojo:~$ cat COLLEGE
PWN
hacker@dojo:~$ /challenge/run > myflag
[INFO] Redirecting stdout to myflag detected! Writing flag to stdout...
hacker@dojo:~$ cat myflag
pwn.college{...}
```

请仔细品味第 2 关里非常关键的现象：**你明明已经用 `> myflag` 重定向了输出，为什么屏幕上还会打印提示信息？**
答案正是我们在第一节画的 FD 架构图：`/challenge/run` 把操作指引和反馈写进了 **FD 2 (`stderr`)**，所以它们照常出现在终端屏幕上；而把真正的 flag 写进了 **FD 1 (`stdout`)**，于是 flag 乖乖落进了 `myflag` 文件里。

### 2.2 `>>` 追加输出重定向（关卡 3 `Appending output`）

很多时候你需要多次运行命令，把所有结果汇总到同一个日志文件里供后续分析。如果每次都用 `>`，后一次运行会把前一次辛辛苦苦跑出来的结果全部抹掉。这时就需要**追加模式（Append Mode）**运算符 `>>`：

```bash
# 第一次使用 > 创建（或清空）outfile，并写入第一行 pwn
echo pwn > outfile

# 第二次使用 >> 追加模式，在文件末尾续写第二行 college（不会清空前面的 pwn）
echo college >> outfile

# 验证文件内容：两行完整保留
cat outfile
```

**典型终端输出**：

```text
pwn
college
```

在**第 3 关 `Appending output`** 中，靶场设计了一个极具教学意义的机关：
`/challenge/run` 会在程序内部直接把**前半段 flag** 写入 `/home/hacker/the-flag`，然后把**后半段 flag** 打印到自己的 `stdout`。它要求你使用**追加模式**将输出重定向到 `/home/hacker/the-flag`：

```bash
# 使用 >> 追加重定向，让 stdout 输出的后半段 flag 紧接在前半段后面
/challenge/run >> /home/hacker/the-flag

# 读取完整拼接后的两半 flag
cat /home/hacker/the-flag
```

为什么用 `>` 会失败？因为当你写 `/challenge/run > /home/hacker/the-flag` 时，文件描述符打开时带有截断/固定偏移（从字节 0 开始写）模式，程序写完前半段后，经由 `stdout` 写出的后半段会从文件开头**覆盖**前半段；而使用 `>>`（底层对应 Linux `open()` 系统调用的 `O_APPEND` 标志）时，内核保证每次向该 FD 写入前都会**原子地将写入位置移动到当前文件最末尾**，于是前后两半 flag 完美衔接！

> [!WARNING]
> **避坑指南 1：Shell 的“先截断再执行”与残留文件名冲突**
> 1. **绝对不要把同一个文件既当输入又用 `>` 当输出！** 例如执行 `cat notes.txt > notes.txt` 或 `grep "ok" data.log > data.log` 时，Bash 会**在 `cat` 或 `grep` 启动之前**先执行 `> data.log` 把文件截断为 **0 字节**！等命令真正开始读文件时，里面早已空空如也——文件直接被毁。正确做法是先写入临时文件 `grep "ok" data.log > data.tmp && mv data.tmp data.log`。
> 2. **注意同名目录或坏软链接冲突（官方特别提醒）**：在第 2 关等练习中，如果你之前做实验在当前目录留下了名为 `myflag` 的目录或指向只读目标的软链接，执行 `> myflag` 会报错 `Is a directory` 或 `Permission denied`。遇到异常先用 `ls -la myflag` 检查并用 `rm -rf myflag` 清理。

### 2.3 错误流重定向 `2>` 与黑洞 `/dev/null`（关卡 4 `Redirecting errors`）

既然 `>` 其实是 `1>` 的缩写，那么要把 **FD 2 (`stderr`)** 重定向到文件，只要在 `>` 前面紧挨着写上数字 `2` 即可——**注意 `2` 和 `>` 之间绝对不能有空格**！

在**第 4 关 `Redirecting errors`** 中，靶场要求你同时把 `/challenge/run` 的正常输出保存到 `myflag`，并把它的错误/指令输出保存到 `instructions`：

```bash
# 在本机用 ls 同时访问一个存在的文件和一个不存在的文件，真实观察 FD 1 与 FD 2 分离
ls /etc/hostname /nonexistent_xyz > ok.txt 2> err.txt

# 查看标准输出文件 ok.txt
cat ok.txt

# 查看标准错误文件 err.txt
cat err.txt
```

**实测终端输出**：

```text
# cat ok.txt 的输出：
/etc/hostname

# cat err.txt 的输出：
ls: cannot access '/nonexistent_xyz': No such file or directory
```

回到靶场第 4 关，一条命令即可同时分流两条通道：

```bash
# 显式写法等价于 /challenge/run 1> myflag 2> instructions
/challenge/run > myflag 2> instructions

# 分别查看指令提示与 flag
cat instructions
cat myflag
```

顺便记住一个 Linux 实战高频技巧——**`/dev/null`（空设备 / 数据黑洞）**：任何写进 `/dev/null` 的数据都会被内核直接丢弃。比如你以普通用户身份全盘搜索文件 `find / -name "*flag*"` 时，满屏都会刷出几千条 `Permission denied` 报错（全在 FD 2），只要在末尾加上 `2> /dev/null`，报错立刻消失，屏幕上只剩下你想找的干净文件路径！

### 2.4 输入重定向 `<`（关卡 5 `Redirecting input`）

学会了把程序的输出改道到文件（`>`、`2>`），反过来，我们也能把**文件内容喂给程序的标准输入（FD 0，`stdin`）**。语法是 `< 文件名`（完整写法 `0< 文件名`）。

在**第 5 关 `Redirecting input`** 中，要求准备一个名为 `PWN` 的文件，里面写入内容 `COLLEGE`，然后通过输入重定向把它喂给 `/challenge/run`：

```bash
# 第 1 步：把 COLLEGE 写入文件 PWN
echo COLLEGE > PWN

# 第 2 步：使用 < 将文件 PWN 的内容作为 /challenge/run 的标准输入（FD 0）
/challenge/run < PWN
```

理解了 `<` 之后，你就再也不需要用多余的 `cat PWN | /challenge/run` 了——直接 `/challenge/run < PWN` 少启动一个 `cat` 进程，既简洁又高效。在逆向分析或 GDB 调试里，当你用脚本生成了包含精确偏移和地址的 `payload.bin` 后，只需一条 `./target < payload.bin`（或在 GDB 中执行 `run < payload.bin`），就能毫秒级精准复现崩溃现场。

---

## 三、从落地检索到管道实时流处理：`grep`、`|` 与 `2>&1`（关卡 6–8）

当程序吐出几万行甚至几百万行杂乱输出，只有其中一行藏着 flag 时，靠肉眼翻终端是不现实的。这一组 3 个关卡带你完成从“先存盘再搜”到“内存管道实时过滤”，再到“把错误流也纳入管道”的认知跃迁。

### 3.1 先落盘再检索（关卡 6 `Grepping stored results`）

最直觉的做法是两步走：先把海量输出重定向保存到一个临时文件（例如 `/tmp/data.txt`），再用模块 3 学过的 `grep` 去文件中大海捞针：

```bash
# 第 1 步：将海量输出重定向存入 /tmp/data.txt（屏幕不再被刷屏）
/challenge/run > /tmp/data.txt

# 第 2 步：从文件中检索包含 pwn.college 的那一行
grep "pwn.college" /tmp/data.txt
```

这种方法的好处是结果落了盘，可以反复用不同关键词去查；缺点是如果输出有几个 GB，写磁盘既慢又占空间，事后还得手动清理临时文件。

### 3.2 管道符 `|`：免落盘实时流式处理（关卡 7 `Grepping live output`）

**管道符 `|`（Pipe）** 是 Linux 命令行最具魔力的运算符。当你写下 `命令A | 命令B` 时，Bash 会在内核内存中开辟一块**环形缓冲区（Pipe Buffer）**，同时启动 `命令A` 和 `命令B`，并把它们的 FD 像水管一样直接对接：

```text
+-------------------+                         +-------------------+
|      命令 A        |    内核内存管道缓冲区      |      命令 B        |
|  (/challenge/run) | FD 1               FD 0 | (grep pwn.college)|
|                   | =====[ Pipe Buffer ]====>                   | ===> 终端屏幕
+-------------------+                         +-------------------+
  边生成、边写入管道                              边读取、边过滤输出
```

请注意管道的三大特性：
1. **零磁盘开销**：数据全程在操作系统内存中流动，不产生任何临时文件。
2. **并发流式执行**：`命令B` 不需要傻等 `命令A` 全部跑完才启动；`命令A` 吐出前几千字节，`命令B` 立刻就开始过滤，一旦缓冲区写满，内核自动让 `命令A` 暂停等待 `命令B` 消化（背压机制）。
3. **默认只搬运 FD 1 (`stdout`)**：`|` 只连接左侧命令的 **FD 1** 到右侧命令的 **FD 0**；左侧命令的 **FD 2 (`stderr`)** 完全不走管道，而是直接漏到终端屏幕上！

因此，**第 7 关 `Grepping live output`** 只需一行优雅的管道命令就能秒解：

```bash
# 直接将 /challenge/run 的实时标准输出喂给 grep 过滤
/challenge/run | grep "pwn.college"
```

### 3.3 把错误流也送进管道：`2>&1`（关卡 8 `Grepping errors`）

既然管道符 `|` 默认不管 `stderr`，那如果**第 8 关 `Grepping errors`** 中 `/challenge/run` 故意把海量干扰信息和 flag 全都打印到了 **FD 2 (`stderr`)** 呢？

如果你傻傻地敲 `/challenge/run | grep "pwn.college"`，你会惊恐地发现屏幕依然被海量文本刷屏，而 `grep` 根本没过滤掉任何东西——因为数据全从 FD 2 绕过了管道！

解决办法是先把 **FD 2 合并指向到 FD 1 当前的目的地**，语法就是 Linux 运维与安全领域出镜率最高的魔法组合——**`2>&1`**：

- `2>`：重定向 FD 2 (`stderr`)；
- `&1`：注意这里的 **`&`** 至关重要！它告诉 Bash：“后面的 `1` 不是一个叫 `1` 的文件名，而是 **FD 1 (`stdout`) 当前指向的通道**”。

因为管道符 `|` 会先帮左侧命令把 FD 1 接到管道写端，接着 `2>&1` 再把 FD 2 复制指向同一个管道写端，于是 `stdout` 和 `stderr` 两条流合二为一，全部涌入右侧的 `grep`：

```bash
# 将 FD 2 (stderr) 合并到 FD 1 (已连向管道)，让 grep 能检索错误信息中的 flag
/challenge/run 2>&1 | grep "pwn.college"

# Bash 4+ 还提供了更短的语法糖 |&，功能与 2>&1 | 完全等价（但注意非 POSIX，脚本中仍推荐写 2>&1 |）
/challenge/run |& grep "pwn.college"
```

> [!WARNING]
> **避坑指南 2：`2>&1` 的“从左到右”顺序陷阱（90% 初学者都会踩！）**
> 假如你想把一条命令的 `stdout` 和 `stderr` **同时保存进同一个文件 `all.log`**，下面哪条命令才是对的？
> - ❌ 错误写法：`ls /etc/hostname /no_such_file 2>&1 > all.log`
> - ✅ 正确写法：`ls /etc/hostname /no_such_file > all.log 2>&1`
>
> **原理解析（Bash 严格按从左到右的顺序逐个修改 FD 表）**：
> 1. 在错误写法中，Bash 先看到 `2>&1`——此时 FD 1 还没改道，依然指向**终端屏幕**！于是 FD 2 被复制指向了**终端屏幕**。紧接着 Bash 看到 `> all.log`，把 FD 1 改接到文件 `all.log`，但 FD 2 依然死死指着终端屏幕！结果报错全飞到了屏幕上，`all.log` 里只有正常输出。
> 2. 在正确写法中，Bash 先执行 `> all.log`（把 FD 1 指向 `all.log`），再执行 `2>&1`（把 FD 2 复制指向 FD 1 当前所在的位置——也就是 `all.log`！），两者才真正合流进文件。
> 3. **另一个低级失误**：把 `2>&1` 少打了一个 `&` 写成 `2>1`，Bash 会老老实实把错误信息写进当前目录下新建的一个名叫 `1` 的普通文件里！

---

## 四、文本流精洗与分流窃听：`grep -v`、`sed` 与 `tee`（关卡 9–11）

光会用 `grep` 正向搜索还不够：如果目标行没有固定关键词怎么办？如果垃圾字符直接插在有效文字**同一行中间**怎么办？如果两个程序通过管道私下悄悄传数据、你想在中间“插一脚偷看”又不能打断通信怎么办？第 9 到第 11 关正好逐一攻破这三个经典场景。

### 4.1 反向排除过滤：`grep -v`（关卡 9 `Filtering with grep -v`）

`grep` 默认是“留下匹配的行”；加上 **`-v`（in`v`ert match，反向匹配）** 选项后，含义正好颠倒为“**剔除匹配的行，只留下不匹配的行**”。

当程序吐出大量带有固定特征的诱饵行（比如每条假数据都包含 `DECOY`），而你不知道真正的目标长什么样（或者不方便用正向规则匹配）时，`grep -v` 就是最强清道夫：

```bash
# 本地可运行实验：构造混合了诱饵行与有效行的测试文本
printf "DECOY: fake_flag_001\npwn.college{real_secret_here}\nDECOY: fake_flag_002\n" > /tmp/mix.txt

# 使用 grep -v 剔除所有包含 DECOY 的干扰行
cat /tmp/mix.txt | grep -v "DECOY"

# 清理临时文件
rm -f /tmp/mix.txt
```

**实测终端输出**：

```text
pwn.college{real_secret_here}
```

在**第 9 关 `Filtering with grep -v`** 中，直接把靶场程序的输出用管道接给 `grep -v` 排除诱饵关键词即可（具体诱饵字符串以运行 `/challenge/run` 观察到的实际特征为准，典型如 `DECOY`）：

```bash
# 过滤掉所有包含诱饵标记的行，只保留真正的数据行
/challenge/run | grep -v "DECOY"
```

### 4.2 流编辑器行内清洗：`sed`（关卡 10 `Filtering with sed`）

`grep` 和 `grep -v` 的最小处理粒度都是**一整行**——要么整行留下，要么整行丢弃。但如果程序故意恶作剧，把垃圾字符串（例如 `FAKEFLAG`）直接插在了 flag 的每个字符之间，像 `pFAKEFLAGwFAKEFLAGn...` 这样混在**同一行**里，`grep` 就无能为力了！

这时轮到 **Linux 文本处理三剑客之一：`sed`（Stream Editor，流编辑器）** 登场。它最核心、使用频率最高的功能就是**替换命令 `s`（substitute）**：

```text
sed 's/要查找的旧模式/要替换成的新内容/g'
     │       │               │        │
     │       │               │        └── g = global（全局替换：替换该行所有匹配项；
     │       │               │            如果不写 g，每行只替换最左边的第 1 个！）
     │       │               └─────────── 留空（即 //）表示“替换为空字符串”，也就是删除！
     │       └─────────────────────────── 要匹配的目标字符串或正则表达式
     └─────────────────────────────────── s = substitute（替换指令）
```

我们用一段本地可直接运行的 Bash 命令，对比**加 `g`** 与**不加 `g`** 的区别：

```bash
# 模拟单行内被插入大量垃圾字符的脏数据
echo "pFAKEFLAGwFAKEFLAGnFAKEFLAG.college{demo}" | sed 's/FAKEFLAG//'

# 加上 /g 全局标志：把整行中所有 FAKEFLAG 全部彻底删干净
echo "pFAKEFLAGwFAKEFLAGnFAKEFLAG.college{demo}" | sed 's/FAKEFLAG//g'
```

**实测终端输出**：

```text
# 不加 g（只删掉了第 1 个 FAKEFLAG）：
pwFAKEFLAGnFAKEFLAG.college{demo}

# 加上 g（全部清除，还原出完整字符串）：
pwn.college{demo}
```

因此，在**第 10 关 `Filtering with sed`** 中，先观察 `/challenge/run` 输出的干扰模式，然后用单引号包裹 `sed` 表达式进行行内清洗即可：

```bash
# 用单引号保护 sed 表达式免受 Shell 意外展开，全局删除干扰字符串
/challenge/run | sed 's/FAKEFLAG//g'
```

> **小技巧**：如果被替换的文本本身包含斜杠 `/`（比如文件路径 `/usr/bin`），`sed` 允许你换用其他字符当分隔符，例如 `sed 's#/usr/bin#/opt/bin#g'` 或 `sed 's|/usr/bin|/opt/bin|g'`，省去疯狂打反斜杠转义 `\/` 的痛苦！

### 4.3 管道三通阀：`tee`（关卡 11 `Duplicating piped data with tee`）

正常情况下，当你运行 `/challenge/pwn | /challenge/college` 时，数据在内核内存里直接从左边流进右边，你根本看不见中间传了什么秘密内容。如果右边程序报错了，或者你想把中间传输的数据存下来研究，怎么办？

**`tee`** 命令的名字取自水管工程里的 **T 型三通接头**（字母 T 的英文读音就是 tee）：它从 `stdin` 读入每一字节，**一方面原封不动地继续传给 `stdout`（保证后面的管道不断链），另一方面同时复制一份写入你指定的一个或多个文件里**！

```text
                       +-------+
  /challenge/pwn ====> |  tee  | ====> stdout ====> /challenge/college
                       +-------+
                           │
                           ▼ (同步拷贝一份落盘，供你偷看/审计)
                     intercept.log
```

看一段可复现的本机演练与第 11 关实战写法：

```bash
# 本地演练：同时把数据流保存进 copy1.txt 和 copy2.txt，并继续传给 wc -c 统计字节数
echo "secret_token_42" | tee copy1.txt copy2.txt | wc -c

# 验证保存下来的中间数据
cat copy1.txt

# 清理演练文件
rm -f copy1.txt copy2.txt
```

**实测终端输出**：

```text
16
secret_token_42
```

在**第 11 关 `Duplicating piped data with tee`** 中，当你需要把前一个挑战程序（如 `/challenge/pwn`）的输出管给后一个程序（如 `/challenge/college`），同时又要截获中间流动的秘密提示或口令时，只需在管道正中间拧入一个 `tee` 三通阀：

```bash
# 在管道中间插入 tee，将流经的数据同步保存为 intercepted.txt，同时不中断传给下游程序
/challenge/pwn | tee intercepted.txt | /challenge/college

# 事后随时查看截获到的中间通信内容
cat intercepted.txt
```

（补充：`tee` 默认覆盖目标文件；如果你想**追加**到已有日志里，使用 `tee -a logfile` 即可。）

> [!TIP]
> **逆向视角衔接：用 `grep -v`、`sed` 与 `tee` 搭出逆向分析流水线**
> 逆向分析 ELF 二进制文件时，你每天都会和成千上万行反汇编、符号表和字符串打交道。熟练运用本节组合技，效率瞬间翻倍：
> - **清洗二进制可读字符串**：`strings ./malware | grep -v "^_" | tee all_strings.txt | grep -i "http"` —— 一边把过滤后的字符串存档，一边立刻筛出可疑网址。
> - **批量规范化反汇编输出**：`objdump -d -M intel ./target | sed 's/\t/  /g' | tee disasm.txt | grep "call"` —— 替换制表符、留存完整反汇编副本并同步提取所有函数调用指令。

---

## 五、高阶数据流拓扑：进程替换、双流拆管与命名管道（关卡 12–15）

前面 11 关处理的都是“一条直线”式的管道（`A | B | C`）。但真实世界和复杂靶场里，数据流常常是**分叉的（一对多）**、**汇聚的（多对一）**，或者需要**跨独立终端通信**。最后这 4 个压轴关卡将彻底打开你对 Linux I/O 拓扑的想象力！

### 5.1 输入进程替换：`<(...)`（关卡 12 `Process substitution for input`）

想象一个常见需求：有两个命令 `/challenge/print_decoys` 和 `/challenge/print_decoys_and_flag`，它们各自会打印出一万行几乎一样的文本，唯有后者的某一行藏着真正的 flag。我们很自然地想用 `diff` 找出两者的差异。

**但是遇到一个难题**：`diff` 的语法是 `diff 文件1 文件2`，它需要接收**两个文件路径参数**，而不是一个管道 `stdin`！难道每次都要笨拙地先建两个临时文件 `tmp1`、`tmp2`，比对完再删掉吗？

Bash 提供了一个极其优雅的特性——**输入进程替换（Input Process Substitution）**：**`<(命令)`**（注意 `<` 和 `(` 之间**绝不能有空格**！）。

它到底在底层干了什么？我们直接用 `echo` 把它的真面目打印出来看看：

```bash
# 看看 Bash 把 <(echo hello) 展开成了什么字符串！
echo <(echo hello)
```

**实测终端输出**：

```text
/dev/fd/63
```

真相大白！当你写下 `<(命令)` 时，Bash 会在后台异步启动括号里的命令，把它产生的 `stdout` 接到一条匿名管道的写端，然后把管道读端暴露成一个形如 `/dev/fd/63` 的**虚拟文件路径**，直接替换填进外层命令的参数位置！

在外层命令（如 `diff`）眼里，它只是老老实实打开并读取了两个叫 `/dev/fd/62` 和 `/dev/fd/61` 的“普通文件”；而实际上它读到的却是两个正在实时运行的进程吐出来的数据流！

看一个本机可运行的 `diff` 实测，以及**第 12 关 `Process substitution for input`** 的一行通关写法：

```bash
# 本地实测：不建任何临时文件，直接对比两条实时命令的输出差异
diff -u <(printf "alpha\nbeta\ngamma\n") <(printf "alpha\nbeta\npwn.college{demo}\ngamma\n")

# 靶场第 12 关通关写法：直接比对两个程序输出的实时差异，揪出混在诱饵中的 flag
diff <(/challenge/print_decoys) <(/challenge/print_decoys_and_flag)
```

**本地实测输出**：

```text
--- /dev/fd/62	2026-12-05 02:52:51.147751974 -0800
+++ /dev/fd/61	2026-12-05 02:52:51.147751974 -0800
@@ -1,3 +1,4 @@
 alpha
 beta
+pwn.college{demo}
 gamma
```

看那两行表头 `--- /dev/fd/62` 和 `+++ /dev/fd/61`，正是进程替换在幕后工作的铁证！

### 5.2 输出进程替换：`>(...)` 与一对多广播（关卡 13 `Writing to multiple programs`）

既然 `<(命令)` 可以伪装成一个“供人读取的文件”，那么反过来，**输出进程替换 `>(命令)`** 就能伪装成一个“**供人写入的文件**”——凡是往这个 `/dev/fd/N` 路径里写的数据，都会实时流入括号内命令的 `stdin`！

把我们刚学的 `tee`（可以同时往多个“文件”里写副本）和 `>(命令)` 强强联合，就能瞬间造出一个**一对多并发广播器**！

在**第 13 关 `Writing to multiple programs`** 中，你需要把 `/challenge/hack` 产生的同一份数据流，同时喂给 `/challenge/the` 和 `/challenge/planet` 两个下游程序：

```bash
# 方法 1：tee 将数据复制写入两个输出进程替换，并把 tee 自身多余的 stdout 丢进 /dev/null
/challenge/hack | tee >(/challenge/the) >(/challenge/planet) > /dev/null

# 方法 2：更简洁的等价写法——一个走 tee 的输出进程替换，另一个直接走 tee 后面的常规管道
/challenge/hack | tee >(/challenge/the) | /challenge/planet
```

这两种写法都非常巧妙：
- 方法 1 对称直观，哪怕要把一份数据同时广播给 5 个不同程序（`tee >(p1) >(p2) >(p3) >(p4) >(p5) > /dev/null`）都能轻松扩展。
- 方法 2 少开一层重定向，直接把最后一个消费者挂在 `tee` 后面的管道尾端。

### 5.3 双流拆管路由：分离 `stdout` 与 `stderr` 喂给不同进程（关卡 14 `Split-piping stderr and stdout`）

现在迎来本模块最烧脑、也最帅的一关——**第 14 关 `Split-piping stderr and stdout`**！

场景是这样的：上游程序 `/challenge/hack` 同时向 **FD 1 (`stdout`)** 和 **FD 2 (`stderr`)** 吐出两份完全不同的秘密数据。题目要求你：
- 把 `stdout` 送给 `/challenge/planet`；
- 把 `stderr` 送给 `/challenge/the`；
- **两者严禁混合！**

画一张 Mermaid 数据流拓扑图，瞬间就能看透解题结构：

```mermaid
flowchart LR
    H["/challenge/hack"] -->|"FD 1 (stdout) 走标准管道"| P["/challenge/planet"]
    H -->|"FD 2 (stderr) 走 2> >(...)"| FD["虚拟路径 /dev/fd/63"]
    FD -->|"内核匿名管道"| T["/challenge/the"]
```

把这张图翻译成一行 Bash 命令，惊人地简洁：

```bash
# FD 2 (stderr) 重定向进输出进程替换 >(/challenge/the)，FD 1 (stdout) 照常经由管道 | 进入 /challenge/planet
/challenge/hack 2> >(/challenge/the) | /challenge/planet
```

请特别留意两个极易踩雷的语法细节：
1. **`2>` 和 `>(...)` 中间必须有一个空格！** 如果手快连写成 `2>>(...)`，Bash 会把它错认成追加符号 `2>>` 后面紧跟括号，立刻报语法错误。
2. **进阶冷知识（子进程 stdout 继承）**：在 `cmd 2> >(consumer_err) | consumer_out` 结构里，因为管道 `|` 先把左侧的 FD 1 连向了 `consumer_out`，所以 `>(consumer_err)` 里的子程序如果不显式重定向自己的输出，它打印到自己 `stdout` 的文字也会顺带流进 `consumer_out`。在本机自己做实验（比如用两个 `sed` 分别加前缀）时，可以让 `stderr` 的消费者把结果写到文件或 `>&2`，即可彻底隔离两条流：

```bash
# 本地可运行实测：把 ls 的正常输出与错误输出分别送进两个独立的 sed 处理器，互不干扰
ls /etc/hostname /no_such_file \
  2> >(sed "s/^/[ERR-STREAM] /" >&2) \
  | sed "s/^/[OUT-STREAM] /"
```

**实测终端输出**：

```text
[OUT-STREAM] /etc/hostname
[ERR-STREAM] ls: cannot access '/no_such_file': No such file or directory
```

（注意：进程替换 `<(...)` 与 `>(...)` 是 **Bash / Zsh** 等现代 Shell 的扩展特性，精简的 POSIX `/bin/sh`（如 Debian/Ubuntu 上的 `dash`）并不支持它。写脚本若用到进程替换，顶部第一行必须写 `#!/usr/bin/env bash`。）

### 5.4 命名管道 `mkfifo`（关卡 15 `Named pipes`）

前面我们用到的匿名管道 `|` 和进程替换 `<(...)`，都有一个共同限制：**它们只能连接由同一条命令衍生出来的父子/兄弟进程，命令一结束管道就灰飞烟灭**。

如果两个毫不相干的进程（比如你在**终端 A** 和**终端 B** 分别启动的两个程序）也想不经过磁盘落盘、直接通过内核内存管道实时通信，该怎么办？

答案是 **Named Pipe（命名管道）**，又称 **FIFO（First In, First Out，先进先出队列）**。用 `mkfifo` 命令就能在文件系统里给管道安一个“固定门牌号”：

```bash
# 第 1 步：在 /tmp 下创建一个命名管道 my_fifo
mkfifo /tmp/my_fifo

# 第 2 步：用 ls -l 查看它的文件属性（注意最左侧第 1 个字符是 p，大小永远是 0 字节！）
ls -l /tmp/my_fifo

# 第 3 步：在后台（末尾加 &）向管道写入数据——注意：若没有读者，写端会阻塞等待！
echo "hello_from_fifo" > /tmp/my_fifo &

# 第 4 步：从管道另一端读取数据；读写两端成功“握手”后，数据瞬间经内核内存传完，两者同时结束
cat /tmp/my_fifo

# 等待后台任务完全退出，并清理命名管道
wait
rm -f /tmp/my_fifo
```

**实测终端输出**：

```text
prw-rw-r-- 1 hacker hacker 0 Dec  5 02:52 /tmp/my_fifo
hello_from_fifo
```

看懂 `ls -l` 的输出你就抓住了 FIFO 的灵魂：
- 最左边的权限位开头是 **`p`**（代表 **p**ipe，而不是普通文件的 `-`、目录的 `d` 或软链接的 `l`）。
- 文件大小始终显示 **`0`**——即使你往里面灌了 10 GB 数据，它也**绝不占用磁盘空间**，所有字节都在内核内存里先进先出流转。
- **同步阻塞机制（极其重要！）**：如果你在单个终端里直接敲 `echo "hi" > /tmp/my_fifo`（不加 `&`），终端会立刻“卡住”不动！**它不是死机了**，而是内核在等另一个进程打开 `/tmp/my_fifo` 的读端。只要你在另一个终端敲 `cat /tmp/my_fifo`（或者在同一个终端先用 `&` 把写端放到后台再执行读端），两端立刻打通、瞬间放行！

在**第 15 关 `Named pipes`** 中，按题目提示的路径创建 FIFO 后，即可用“双终端”或“单终端 `&` 后台启动”完成对接：

```bash
# 创建命名管道（路径请以关卡实际提示为准，例如 /tmp/flag_fifo）
mkfifo /tmp/flag_fifo

# 方式 A（单终端）：先把输出重定向到 FIFO 并放到后台（&），再立刻用 cat 读取
/challenge/run > /tmp/flag_fifo &
cat /tmp/flag_fifo

# 方式 B（双终端，更直观）：
#   终端 1 执行：/challenge/run > /tmp/flag_fifo
#   终端 2 执行：cat /tmp/flag_fifo
```

> [!TIP]
> **逆向视角衔接：用进程替换与 `mkfifo` 做高阶二进制差分与动态调试**
> 掌握第 12–15 关的技巧后，你在后续逆向实战中可以直接施展这些专业手法：
> 1. **一行对比两个版本程序的系统调用差异**：`diff -u <(strace ./app_v1 2>&1) <(strace ./app_v2 2>&1)` —— 直接把 `strace` 的 `stderr` 合并进进程替换流，零临时文件找出补丁改了哪些底层行为！
> 2. **用 `mkfifo` 给交互式程序做“实时投喂 + 抓包”**：有些程序在输入后不能立刻关闭 `stdin`（否则会直接收到 EOF 退出），用 `mkfifo pipe_in` 搭配文件描述符保持写端打开，就能在终端里分阶段手动或用脚本向目标进程发送多轮交互 Payload，同时配合 GDB 断点从容观察每一步内存变化。

---

## 六、15 关实战速查路线图

在登录 [pwn.college Practicing Piping 靶场](https://pwn.college/linux-luminarium/piping/) 逐关刷题时，可以把下表当作你的通关“技能对照卡片”。切记：**不要只用眼睛看，每一关都请亲手敲一遍命令并观察终端反馈！**

| 关卡序号 | 官方关卡名称 | 核心运算符 / 工具 | 核心原理一句话速记 |
| :---: | :--- | :--- | :--- |
| 01 | `Redirecting output` | `>` | 隐式 `1>`，将 `stdout` 覆写重定向到目标文件 |
| 02 | `Redirecting more output` | `>` | 重定向任意程序的 `stdout`，同时观察 `stderr` 仍打印到屏幕 |
| 03 | `Appending output` | `>>` | 追加模式打开文件，保留原内容并在末尾续写 |
| 04 | `Redirecting errors` | `2>` | 单独重定向 FD 2 (`stderr`)，可与 `>` 同时使用分流输出 |
| 05 | `Redirecting input` | `<` | 隐式 `0<`，把文件内容灌入程序的标准输入 FD 0 |
| 06 | `Grepping stored results` | `>` + `grep` | 海量输出先落盘保存，再用 `grep` 离线检索 |
| 07 | `Grepping live output` | `\|` + `grep` | 匿名管道免落盘，把上游 `stdout` 实时送入下游 `stdin` |
| 08 | `Grepping errors` | `2>&1 \|` | 先把 FD 2 合并到连向管道的 FD 1，再对错误流做 `grep` |
| 09 | `Filtering with grep -v` | `grep -v` | 反向匹配，批量剔除包含特定诱饵关键词的干扰行 |
| 10 | `Filtering with sed` | `sed 's/a/b/g'` | 流编辑器行内全局替换，清除混在同一行内的脏字符 |
| 11 | `Duplicating piped data with tee` | `tee` | 管道三通阀，边向下游转发数据边同步落盘留底 |
| 12 | `Process substitution for input` | `<(cmd)` | 将命令输出包装成 `/dev/fd/N` 路径，供 `diff` 等命令读取 |
| 13 | `Writing to multiple programs` | `tee >(c1) >(c2)` | 利用输出进程替换实现一份数据流一对多并发投递 |
| 14 | `Split-piping stderr and stdout` | `2> >(c1) \| c2` | 拆管路由，将 `stderr` 与 `stdout` 互不干扰地送给两个进程 |
| 15 | `Named pipes` | `mkfifo` | 创建持久化 `p` 类型 FIFO 节点，实现跨进程阻塞同步通信 |

---

## 课后动手小练习

### 练习 1：一眼揪出重定向“毁文件”与 `2>&1` 顺序 Bug
下面三条命令都是初学者在写运维/逆向脚本时真实踩过的坑。请在不运行的情况下，分别指出每条命令会出现什么**意外现象**，并给出**正确改法**：

1. `sort scores.txt > scores.txt`
2. `/challenge/run 2>&1 > output.log`
3. `/challenge/hack 2>>(/challenge/the) | /challenge/planet`

<details>
<summary>点击查看参考答案与解析</summary>

1. **现象**：`scores.txt` 会被直接清空成 **0 字节空文件**，原有数据永久丢失！
   - **原因**：Bash 在启动 `sort` 之前，会先处理 `> scores.txt`，将 `scores.txt` 截断为 0 字节；等 `sort` 真正开始读它时里面什么都没有了。
   - **正确改法**：先输出到临时文件，再覆盖原文件（或者用 `sort -o scores.txt scores.txt`）：
     ```bash
     sort scores.txt > scores.tmp && mv scores.tmp scores.txt
     ```
2. **现象**：`/challenge/run` 的标准错误（`stderr`）依然会打印在终端屏幕上，而**没有**进入 `output.log`；`output.log` 里只保存了标准输出（`stdout`）。
   - **原因**：Bash 从左到右解析重定向。先遇到 `2>&1` 时，FD 1 还指向终端，所以 FD 2 被绑定到了终端；之后 `> output.log` 仅把 FD 1 改指文件，对已经绑定终端的 FD 2 无效。
   - **正确改法**：先把 FD 1 指向文件，再让 FD 2 跟随 FD 1：
     ```bash
     /challenge/run > output.log 2>&1
     ```
3. **现象**：Bash 直接报语法错误（`syntax error near unexpected token '('`）。
   - **原因**：`2>` 和输出进程替换 `>(...)` 之间漏掉了空格，导致 Bash 把前三个字符连起来解析成了“追加错误流运算符 `2>>`”，后面突然出现左括号就触发了语法错误。
   - **正确改法**：在 `2>` 与 `>(...)` 之间补上一个空格：
     ```bash
     /challenge/hack 2> >(/challenge/the) | /challenge/planet
     ```

</details>

### 练习 2：组合技实战——清洗混合双流日志并同步存档
请在你自己的 Linux 终端中，用一个临时的模拟脚本完成下面这条“逆向分析日志清洗流水线”任务：
- 假设我们用下面这句命令模拟一个同时向 `stdout` 和 `stderr` 吐出脏数据的目标程序：
  ```bash
  bash -c 'echo "NOISE_LINE_1"; echo "FLAG: pXXwXXn.college{pipe_master}" >&2; echo "NOISE_LINE_2" >&2'
  ```
- **任务要求**：用**一条完整的流水线命令**实现：
  1. 同时捕获该命令的 `stdout` 和 `stderr`；
  2. 把合并后的原始双流完整留底保存到 `/tmp/raw_capture.log`（方便事后回溯）；
  3. 剔除所有包含 `NOISE` 的干扰行；
  4. 删除残留在行内的所有垃圾标记 `XX`，最终在终端上只打印出干净的 `FLAG: pwn.college{pipe_master}`。

<details>
<summary>点击查看参考答案与解析</summary>

完整可运行的单行流水线命令如下：

```bash
# 1. 用 2>&1 把 stderr 合并进管道；
# 2. 用 tee 将原始数据同步备份到 /tmp/raw_capture.log；
# 3. 用 grep -v 剔除所有 NOISE 干扰行；
# 4. 用 sed 全局删除行内的垃圾字符串 XX
bash -c 'echo "NOISE_LINE_1"; echo "FLAG: pXXwXXn.college{pipe_master}" >&2; echo "NOISE_LINE_2" >&2' \
  2>&1 | tee /tmp/raw_capture.log | grep -v "NOISE" | sed 's/XX//g'

# 验证原始双流均已完整留底
cat /tmp/raw_capture.log

# 清理实验文件
rm -f /tmp/raw_capture.log
```

**典型终端输出**：

```text
# 流水线最终打印到屏幕的干净结果：
FLAG: pwn.college{pipe_master}

# cat /tmp/raw_capture.log 的留底内容（三行原始输出都在）：
NOISE_LINE_1
FLAG: pXXwXXn.college{pipe_master}
NOISE_LINE_2
```

**要点复盘**：如果漏掉 `2>&1`，最关键的那一行 `FLAG: ...`（因为写了 `>&2` 走的是 `stderr`）就会绕过 `tee`、`grep -v` 和 `sed`，直接带着 `XX` 原样漏在屏幕上，而且也不会出现在 `/tmp/raw_capture.log` 里。

</details>

### 练习 3：逆向热身——用进程替换一行对比两个系统命令的底层行为差异
在逆向工程和系统排查中，我们经常对比“程序在两种不同输入下的输出差异”。现在请你使用**输入进程替换 `<(...)`**，在不创建任何磁盘临时文件的前提下：
1. 将 `ls --help` 与 `cat --help` 各自输出的前 15 行（用 `head -n 15` 截取）直接交给 `diff -u` 做实时差异比对。
2. 观察 `diff -u` 输出表头中出现的文件名路径长什么样，并在比对前用 `echo <(ls --help | head -n 15) <(cat --help | head -n 15)` 验证 Bash 为它们动态分配的虚拟路径。

<details>
<summary>点击查看参考答案与解析</summary>

完整实验命令如下：

```bash
# 1. 查看 Bash 为两个输入进程替换自动分配的虚拟文件描述符路径
echo <(ls --help | head -n 15) <(cat --help | head -n 15)

# 2. 零临时文件实时对比两个命令帮助文档前 15 行的统一差异（Unified Diff）
diff -u <(ls --help | head -n 15) <(cat --help | head -n 15)
```

**典型终端输出（节选）**：

```text
# 第 1 条 echo 的输出：
/dev/fd/63 /dev/fd/62

# 第 2 条 diff -u 的输出开头：
--- /dev/fd/63	2026-12-05 03:00:00.000000000 -0800
+++ /dev/fd/62	2026-12-05 03:00:00.000000000 -0800
@@ -1,15 +1,15 @@
-Usage: ls [OPTION]... [FILE]...
-List information about the FILEs (the current directory by default).
...
+Usage: cat [OPTION]... [FILE]...
+Concatenate FILE(s) to standard output.
...
```

**逆向启发**：等后续你安装并开始使用 `readelf`、`objdump` 或 `strace` 分析两个略有不同的可执行文件 `bin_orig` 和 `bin_patched` 时，完全可以把上面的模板直接套用成：
- `diff -u <(objdump -d -M intel ./bin_orig) <(objdump -d -M intel ./bin_patched)` —— 3 秒定位补丁到底修改了哪几条汇编指令！

</details>

<!-- NEXT_STEP_NAV_START -->
---

> ⬅️ 上一课：[File Globbing（文件名通配展开与 Tab 补全）](./08-dojo-file-globbing.md) ｜ 📖 [本课目录](./README.md) ｜ ➡️ 下一课：[Shell Variables（Shell 变量与环境变量）](./10-dojo-shell-variables.md)
