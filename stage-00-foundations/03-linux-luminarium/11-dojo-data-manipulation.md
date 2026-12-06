# 靶场模块 8：Data Manipulation（命令行数据清洗与流水线处理）

> 📍 **当前位置**：[首页](../../README.md) › [🧭 通关向导](../../LEARNING-PATH.md) › [阶段 0](../README.md) › [0.3 Linux 命令行实操（Linux Luminarium）](./README.md) › 第 11 / 20 课

> | 项目 | 内容 |
> | :--- | :--- |
> | **所属阶段** | [阶段 0：通用打底——Python、计算机通识与 Linux](../README.md) |
> | **所属课程** | [0.3 Linux 命令行实操 — pwn.college Linux Luminarium](./README.md)（第 11 / 20 课） |
> | **原视频 / 课程链接** | [Linux Luminarium Dojo Module 8: Data Manipulation（在线靶场模块）](https://pwn.college/linux-luminarium/data/) |
> | **官方参考资料** | [pwn.college Linux Luminarium 总入口](https://pwn.college/linux-luminarium/) ｜ [模块 6：Practicing Piping](./09-dojo-practicing-piping.md) ｜ [模块 7：Shell Variables](./10-dojo-shell-variables.md) ｜ [GNU Coreutils 官方手册](https://www.gnu.org/software/coreutils/manual/) |
> | **前置知识** | 已完成 [模块 6：Practicing Piping](./09-dojo-practicing-piping.md) 与 [模块 7：Shell Variables](./10-dojo-shell-variables.md)，理解标准输入/输出（`stdin`/`stdout`）、管道 `\|` 以及 Shell 引号的基本作用 |
> | **资料溯源** | 基于 pwn.college Linux Luminarium 官方模块《Data Manipulation》全部 6 个实操关卡正文、“Further Programs to Learn” 延伸书单及 GNU Coreutils 标准行为系统编写 |

---

## 本节学习目标

学完并亲手练完本模块的全部 6 个关卡后，你将能够：

1. 深刻理解 **Unix 哲学（Unix Philosophy）** 的核心理念——将“只做一件事”的小型过滤器程序通过管道 `|` 串联成复合数据处理流水线。
2. 熟练使用 `tr` 对标准输入流执行逐字符映射（含大小写互换）、使用 `-d` 精准剔除干扰字符，并能借助引号与转义序列（如 `"\n"`、`'\\'`）安全清洗换行符与特殊字符。
3. 熟练使用 `head`（及其镜像工具 `tail`）截取海量输出的前 `N` 行或后 `N` 行，能够独立构建包含多个管道的三段式复合命令。
4. 熟练使用 `cut -d <分隔符> -f <列号>` 从多列结构化文本中精准切出指定字段，并串联 `tr` 将分散在多行的单字符拼回完整字符串。
5. 掌握 `sort` 的默认字典序排序及常用标志（`-r` 倒序、`-n` 数值序、`-u` 去重），了解官方推荐的 9 个进阶文本工具（`awk`、`sed`、`uniq`、`paste`、`less`、`more` 等）的定位与逆向分析实战场景。

---

## 核心英文术语对照表

> [!NOTE]
> 在 Linux 世界里，几乎所有文本处理命令都遵循“读入字符流 -> 加工 -> 吐出字符流”的统一契约。掌握下面 12 个核心术语，阅读任何命令行手册（`man` page）和英文 CTF Writeup 都会立刻通顺。

| 英文术语 | 中文含义 | 本课核心理解 |
| :--- | :--- | :--- |
| **Data Manipulation** | 数据操纵 / 数据清洗 | 对原始文本或字节流进行替换、删除、切分、截取与重排，将其整理成目标格式的过程 |
| **Unix Philosophy** | Unix 哲学 | Linux/Unix 工具链的设计信条：“每个程序只做一件事并做到极致”，通过文本流与管道组合成复杂逻辑 |
| **Filter** | 过滤器程序 | 从标准输入（`stdin`）读取数据、加工后再写向标准输出（`stdout`）的小工具（如 `tr`、`head`、`cut`、`sort`） |
| **Translate (`tr`)** | 字符映射 / 转换 | `tr` 命令的英文原词，按位置将第 1 组字符集中的每个字符一对一替换成第 2 组对应字符 |
| **Character Set / Range** | 字符集 / 字符范围 | 传给 `tr` 的字符清单或简写区间，例如 `'a-z'` 代表全部小写字母，`'A-Z'` 代表全部大写字母 |
| **Escape Sequence** | 转义序列 | 以反斜杠 `\` 开头的特殊写法，用来表示键盘无法直接输入的控制字符（如 `\n` 换行、`\t` 制表符、`\\` 反斜杠本身） |
| **Newline (`\n`)** | 换行符 | Linux 系统中标示“一行结束”的不可见控制字符（ASCII 码为 `0x0A`），在终端直接按回车会执行命令而非输入它 |
| **Quoting** | 引号包裹 | 使用单引号 `''` 或双引号 `""` 包住参数，防止 Shell 提前吃掉或误解析其中的反斜杠、空格或通配符 |
| **Composite Command / Pipeline** | 复合命令 / 管道流水线 | 用一个或多个竖线 `\|` 把多条独立命令首尾相接，让前一条的输出自动变成后一条的输入 |
| **Delimiter** | 分隔符 | 按列切分文本时用于划分字段边界的单个字符（如空格 `" "`、逗号 `,`、冒号 `:` 或默认的制表符 `\t`） |
| **Field / Column** | 字段 / 列 | 一行文本按分隔符切开后的第 `N` 段内容；在 `cut -f` 中列号从 `1` 开始计数 |
| **Lexicographical Order** | 字典序（字符编码序） | `sort` 默认采用的排序方式，逐字符按编码先后比较（因此字符串 `"100"` 会排在 `"2"` 前面，数值排序需加 `-n`） |

---

## 一、模块全景：Unix 哲学与命令行数据流水线

在前面的 [模块 6：Practicing Piping](./09-dojo-practicing-piping.md) 中，你已经学会了搭建“传送带”——也就是用管道符 `|` 把一个程序的标准输出（`stdout`）直接送进另一个程序的标准输入（`stdin`）。但光有传送带还不够：如果上游吐出来的数据混杂着大小写颠倒、干扰乱码、多余换行、成千上万行冗余日志，或者目标字符被藏在表格的某一列里，你就需要往传送带中间安插不同的“加工工位”。

这正是 **Module 8: Data Manipulation** 的核心使命，也是 **Unix 哲学（Unix Philosophy）** 最迷人的地方：

1. **每个程序只专注做一件小事，并且做到极致**（Do one thing and do it well）。
2. **用统一、轻量的纯文本流作为通用接口**，让任意小工具都能像乐高积木一样通过 `|` 自由拼接，演化出极其强大的复合逻辑。

本模块在 pwn.college 上共有 **6 个递进关卡**，恰好覆盖了日常终端处理与二进制逆向中最常用的四大核心工具（`tr`、`head`、`cut`、`sort`）：

```mermaid
flowchart TD
    M["Data Manipulation 6 关核心工具全景"] --> G1["字符级加工（tr）"]
    M --> G2["行级截取（head 与 tail）"]
    M --> G3["列级切片（cut）"]
    M --> G4["全局排序（sort）"]

    G1 --> L1["第 1 关：Translating characters（字符映射与大小写翻转）"]
    G1 --> L2["第 2 关：Deleting characters（tr -d 剔除干扰符）"]
    G1 --> L3["第 3 关：Deleting newlines（转义换行符并拼接单行）"]

    G2 --> L4["第 4 关：Extracting the first lines with head（三段管道截前 7 行）"]

    G3 --> L5["第 5 关：Extracting specific sections of text（cut 切列并串联 tr）"]

    G4 --> L6["第 6 关：Sorting data（sort 排序筛选目标行）"]
```

先建立一个直观的“流水线心智模型”：当你把三个命令通过两根管道串联起来时，数据就像装配线上的零件一样，每经过一个工位就被打磨掉一层杂质，最终在末端变成干净可读的结果：

```text
原始程序输出（多行多列、混杂噪声）
  │
  │  例如：
  │    001 noise_01 p tail_01
  │    002 noise_02 w tail_02
  │    003 noise_03 n tail_03
  ▼
[ 管道 | ] ──► 工位 1：cut -d " " -f 3   （按空格切列，只留下第 3 列）
  │
  │  中间数据流（每行只剩 1 个字母，但仍带着换行符 \n）：
  │    p\n
  │    w\n
  │    n\n
  ▼
[ 管道 | ] ──► 工位 2：tr -d "\n"        （删掉全部换行符，首尾无缝拼接）
  │
  ▼
最终标准输出（终端屏幕上的一整行干净结果）：
  pwn
```

下面我们严格按照 pwn.college 官方关卡的顺序，把每个工具的底层规则、常见陷阱和通关思路彻底讲透。

---

## 二、字符级变换大师：`tr` 的映射、删除与换行符清洗（第 1–3 关）

前 3 关全部围绕同一个短小精悍的命令——**`tr`**（源自 **tr**anslate，意为“逐字符转换”）。

在动手之前，务必先记牢 `tr` 的一条铁律：**`tr` 是一个纯粹的标准输入过滤器，它永远只从 `stdin` 读数据、向 `stdout` 写结果，绝不接受文件名作为命令行参数。** 因此你几乎总是以 `上游命令 | tr ...` 或 `tr ... < 文件名` 的形式调用它。

### 2.1 第 1 关：`Translating characters`（字符映射与大小写翻转）

- **官方关卡目标**：运行 `/challenge/run` 会打印出 flag，但所有字母的大小写都被对调了（大写变小写，小写变大写）。你需要用 `tr` 把大小写还原回来。

#### 原理解析：按位置一对一映射

`tr` 最基础的语法是传入两个字符集参数：

```text
tr SET1 SET2
```

它的工作方式非常机械而精准：从 `stdin` 逐个读取字符，如果某个字符出现在 `SET1` 的第 $k$ 个位置，就把它替换成 `SET2` 的第 $k$ 个字符；如果没出现在 `SET1` 中，就原样放行。

来看官方给出的两个经典示例：

```bash
# 示例 1：把所有大写字母 O 替换成大写字母 P
echo OWN | tr O P

# 示例 2：同时映射多个字符——位置严格一一对应
#   SET1: M  A
#         │  │
#         ▼  ▼
#   SET2: N  E
# 即 M -> N，同时 A -> E
echo PWM.COLLAGE | tr MA NE
```

终端实测输出：

```text
PWN
PWN.COLLEGE
```

#### 关键进阶：用“区间写法”一步完成大小写互换

如果要把 26 个小写字母和 26 个大写字母全部互换，难道要手敲 52 个字母吗？完全不必！`tr` 支持用连字符 `-` 表示连续字符范围：

- `'a-z'` 等价于 `abcdefghijklmnopqrstuvwxyz`
- `'A-Z'` 等价于 `ABCDEFGHIJKLMNOPQRSTUVWXYZ`

于是把两组区间拼在一起，就能构造出一张完美的“大小写镜像映射表”：

```text
SET1:  a b c ... z   A B C ... Z
       │ │ │     │   │ │ │     │
       ▼ ▼ ▼     ▼   ▼ ▼ ▼     ▼
SET2:  A B C ... Z   a b c ... z
```

来看一个极其重要的对比实验——为什么**必须在一个 `tr` 里一次互换**，而不能写成两条串联的 `tr`？

```bash
# 正确写法：在一次扫描中同步完成“小写变大写 + 大写变小写”
echo "pwn.COLLEGE{Demo_Case}" | tr 'a-zA-Z' 'A-Za-z'

# 等价的 POSIX 字符类写法（更不依赖区域设置，同样优雅）
echo "pwn.COLLEGE{Demo_Case}" | tr '[:lower:][:upper:]' '[:upper:][:lower:]'

# 经典错误写法：试图分两步管道转换
# 第 1 个 tr 先把所有字符全部变成了大写 "PWN.COLLEGE{DEMO_CASE}"
# 第 2 个 tr 紧接着又把全部大写变成了小写，原始大小写信息彻底丢失！
echo "pwn.COLLEGE{Demo_Case}" | tr 'a-z' 'A-Z' | tr 'A-Z' 'a-z'
```

终端实测输出：

```text
PWN.college{dEMO_cASE}
PWN.college{dEMO_cASE}
pwn.college{demo_case}
```

#### 第 1 关在线靶场实战命令

回到 pwn.college 的 `Translating characters` 关卡终端，直接把 `/challenge/run` 的输出送进上述映射管道即可看到还原后的 `pwn.college{...}`：

```bash
# 将 /challenge/run 输出的反转大小写 flag 一次性还原
/challenge/run | tr 'a-zA-Z' 'A-Za-z'
```

---

### 2.2 第 2 关：`Deleting characters`（使用 `-d` 精准剔除干扰字符）

- **官方关卡目标**：`/challenge/run` 会在 flag 字符之间混入许多干扰字符（decoy characters），具体是 `^` 和 `%`。请使用 `tr -d` 把它们全部删掉。

#### 原理解析：把字符映射成“虚无”

给 `tr` 加上 **`-d`**（`--delete`）选项后，它只需要 **1 个字符集参数** `SET1`。凡是落在 `SET1` 里的字符，都会被直接丢弃，不输出到 `stdout`：

```bash
# 官方基础示例：从 "PAWN" 中删除字符 A
echo PAWN | tr -d A

# 同时删除多种干扰字符：只要是 ^ 或 %，无论出现在哪里都会被剔除
echo 'p^w%n.^c%o^l%l^e%g^e%{^d%e^m%o^}' | tr -d '^%'
```

终端实测输出：

```text
PWN
pwn.college{demo}
```

这里要建立一个关键认知：`tr -d '^%'` 的意思是“**删掉每一个 `^` 字符，以及每一个 `%` 字符**”，而不是“只删连续出现的字符串 `^%`”。无论 `^` 和 `%` 是挨在一起、分开出现，还是连续重复出现十次，都会被扫荡得一干二净。

#### 第 2 关在线靶场实战命令

```bash
# 用单引号包住 ^% 防止 Shell 误解析，彻底清除两种干扰字符
/challenge/run | tr -d '^%'
```

---

### 2.3 第 3 关：`Deleting newlines`（转义序列 `\n`、引号保护与去换行拼接）

- **官方关卡目标**：`/challenge/run` 往 flag 里面塞入了大量换行符，导致原本一行的 flag 被打碎成了竖着排的好多行。请结合 `tr -d` 与转义换行符 `\n` 把它重新粘成完整的一行。

#### 原理解析：如何把“回车”写进命令行？

在 Linux 文本世界里，“换行”并不是某种魔法排版效果，而是一个真实存在的字节——ASCII 码 `0x0A`（十进制 `10`），称为 **换行符（Newline）**。

问题来了：如果你在写命令时直接敲键盘上的 `Enter` 键，Shell 会以为你输完了整条命令并立刻执行它，根本没机会把“换行符”作为参数传给 `tr`。为了解决这类不可打印字符的输入难题，Unix 工具约定了一套 **转义序列（Escape Sequence）**，用反斜杠 `\` 充当“特殊信号前缀”：

| 转义序列 | 对应真实字符 | ASCII 十六进制 | 常见用途 |
| :---: | :--- | :---: | :--- |
| `\n` | 换行符（Newline / LF） | `0x0A` | 删除换行拼成单行，或把分隔符拆成多行 |
| `\t` | 水平制表符（Tab） | `0x09` | 清理或替换 Tab 对齐空白 |
| `\r` | 回车符（Carriage Return / CR） | `0x0D` | 清洗 Windows CRLF 文本里多余的 `\r` |
| `\\` | 字面上的反斜杠 `\` 字符本身 | `0x5C` | 替换或删除路径/字符串中的反斜杠 |

先看官方演示的“反向操作”——把下划线 `_` 替换成换行符 `\n`：

```bash
# 把下划线 _ 替换成换行符，将一行拆成两行
echo "hello_world!" | tr _ "\n"
```

终端实测输出：

```text
hello
world!
```

#### 致命细节：为什么 `\n` 必须加引号？

官方文档特别强调：**`\n` 必须放进引号里（`"\n"` 或 `'\n'`）！** 如果偷懒不加引号，会发生什么？看看下面这组实测对比：

```bash
# 情况 A（正确）：加了引号，Bash 原样把两个字符 \ 和 n 传给 tr，tr 把它识别为“换行符”并删除
printf "pwn\ncollege\n" | tr -d "\n"
echo ""

# 情况 B（灾难）：没加引号！Bash 自己先把 \n 解释成了“普通字母 n”，
# 于是 tr 实际收到的指令变成了 tr -d n —— 换行符一个没删，反倒把 flag 里的字母 n 删没了！
printf "pwn\ncollege\n" | tr -d \n
```

终端实测输出：

```text
pwncollege
pw
college
```

看明白那个惨痛的 `pw` 了吗？在 pwn.college 靶场里，如果你忘了给 `\n` 加引号，结果不仅依然是碎成多行的，还会把 `pwn.college{...}` 里所有的字母 `n` 统统吃掉，交上去永远报错！

#### 官方彩蛋（Fun Fact）：怎么替换真正的反斜杠 `\`？

既然 `\` 是转义前缀，那如果我们真想把文本里的反斜杠 `\` 替换成正斜杠 `/`（比如处理 Windows 路径 `a\b\c`），该怎么写？官方给出了答案：**用 `\\` 给反斜杠自己做转义**。

不过这里藏着一个连很多老手都会踩的 **Shell 双引号 vs 单引号** 细节——请务必看清两者的区别：

```bash
# 推荐写法（单引号）：单引号屏蔽 Bash 的一切转义，tr 完整收到两个字符 \\
echo 'a\b\c' | tr '\\' '/'

# 双引号写法：Bash 会先把双引号里的 \\ 折叠成一个 \，所以要给 Bash 写四个反斜杠 \\\\，
# 折叠后 tr 才能真正收到两个反斜杠 \\（只写 "\\" 会触发 GNU tr 的可移植性警告！）
echo 'a\b\c' | tr "\\\\" "/"
```

终端实测输出：

```text
a/b/c
a/b/c
```

养成一个好习惯：**给 `tr` 传特殊符号或转义序列时，优先使用单引号 `''`**，能省去 90% 的“Shell 提前解析”烦恼。

#### 第 3 关在线靶场实战命令

```bash
# 删除全部换行符；末尾顺手补一个 ; echo 让终端提示符另起一行，看起来更清爽
/challenge/run | tr -d '\n'; echo ""
```

> [!TIP]
> **逆向视角衔接（一）：`tr` 在二进制逆向与 CTF 中的三大高频妙用**
> 1. **秒解古典置换与 ROT13 混淆**：不少入门级逆向题（CrackMe）会在程序里用 ROT13 隐藏提示字符串，一行 `echo "cja.pbyyrtr" | tr 'A-Za-z' 'N-ZA-Mn-za-m'` 就能瞬间还原出 `pwn.college`，连 Python 脚本都不用写。
> 2. **清洗从反汇编/内存转储复制的 Hex 与 Base64**：从 GDB、IDA 或固件日志里拷出来的十六进制字节流或 Base64 密文常常夹杂着换行、空格或冒号，先经过 `tr -d ' \n:'` 清洗，就能直接喂给 `xxd -r -p` 或 `base64 -d` 还原原始二进制。
> 3. **干掉 Windows 回车符 `\r`（CRLF 坑）**：分析跨平台脚本或网络协议抓包时，经常遇到肉眼看不见的 `\r` 导致路径报错或哈希对不上，一行 `tr -d '\r'` 立马见效。

---

> [!WARNING]
> **常见坑点与避坑指南（一）：使用 `tr` 的三大高频翻车点**
> 1. **直接把文件名传给 `tr`**：执行 `tr a b file.txt` 会直接报错 `tr: extra operand 'file.txt'`。记住 `tr` 只能吃标准输入，正确写法是 `tr a b < file.txt` 或 `cat file.txt | tr a b`。
> 2. **漏写引号导致 `\n` 变 `n`**：写 `tr -d \n` 时 Shell 会吞掉反斜杠，变成删除所有小写字母 `n`。请永远写成 `tr -d '\n'` 或 `tr -d "\n"`。
> 3. **把 `tr` 当成“单词替换工具”**：`tr` 只能做**单字符到单字符**替换。比如 `echo "cat" | tr "cat" "dog"` 碰巧输出 `dog` 只是因为 `c->d, a->o, t->g`；如果是 `echo "tac" | tr "cat" "dog"`，它会输出 `god`，而不是保留 `tac`！要做整词/子串替换，应该用下一章介绍的 `sed`。

---

## 三、行级截取与多级管道：`head` 与 `tail`（第 4 关）

学会了按“字符”清洗数据后，第 4 关把视野放大到了“**行（Line）**”的维度。

### 3.1 第 4 关：`Extracting the first lines with head`

- **官方关卡目标**：`/challenge/pwn` 会输出大量数据，你需要用 `head` 只截取它的**前 7 行**，然后再通过管道送给 `/challenge/college` 进行校验；校验通过后 `/challenge/college` 就会打印出 flag。

#### 原理解析：`head` 的默认行为与 `-n` 参数

在 Linux 中，很多程序或日志动辄吐出几万行内容，直接打印会把终端屏幕刷飞。**`head`** 的职责简单纯粹：**只保留输入的前若干行，其余全部截断丢弃。**

- 不带选项直接运行 `head`：默认输出**前 10 行**。
- 加上 **`-n N`**（`--lines=N`）：精确指定只输出前 `N` 行（例如 `head -n 2` 只留前 2 行，`head -n 7` 只留前 7 行）。

与 `tr` 不同，`head` 既可以从管道接收 `stdin`，也可以直接接收文件路径作为参数：

```bash
# 方式 1：从管道接收上游输出（官方示例：截取前 10 行 / 前 2 行）
seq 1 100 | head
seq 1 100 | head -n 2

# 方式 2：直接读取文件的前 3 行（查看大文件表头或系统配置时最省事）
head -n 3 /etc/passwd
```

终端实测输出（以 `seq 1 100 | head -n 2` 与 `head -n 3 /etc/passwd` 为例）：

```text
1
2
root:x:0:0:root:/root:/bin/bash
daemon:x:1:1:daemon:/usr/sbin:/usr/sbin/nologin
bin:x:2:2:bin:/bin:/usr/sbin/nologin
```

#### 第 4 关核心突破：三命令、两管道的复合流水线

官方在本关特意提醒：**你的解法将是一条用两个管道连接三个命令的复合命令（composite command）。**

让我们用 ASCII 数据流图把这三段进程之间的接力看得明明白白：

```text
┌───────────────────┐          ┌───────────────────┐          ┌───────────────────────┐
│  /challenge/pwn   │  stdout  │    head -n 7      │  stdout  │   /challenge/college  │
│  （产生海量行数据） │ ───────► │ （只放行前 7 行）   │ ───────► │ （核验是否为精确前 7 行） │
└───────────────────┘  管道 1   └───────────────────┘  管道 2   └───────────────────────┘
                                                                          │
                                                                          ▼ stdout
                                                                 pwn.college{...}
```

#### 第 4 关在线靶场实战命令

```bash
# 上游 /challenge/pwn 输出海量文本 -> 中游 head -n 7 截留前 7 行 -> 下游 /challenge/college 验票发 flag
/challenge/pwn | head -n 7 | /challenge/college
```

#### 顺带掌握镜像兄弟：`tail`

官方在模块开头的 “Further Programs to Learn” 中专门把 **`tail`** 称为 `head` 的反向工具（inverse of `head`），并且它马上就会在第 6 关大放异彩：

```bash
# 1. 默认查看最后 10 行；加上 -n N 查看最后 N 行
seq 1 100 | tail -n 3

# 2. 实用进阶：-n +K 表示“从第 K 行开始一直输出到末尾”（常用来跳过 CSV/日志的第一行表头！）
printf "ID,NAME\n1,alice\n2,bob\n" | tail -n +2
```

终端实测输出：

```text
98
99
100
1,alice
2,bob
```

此外，在服务器运维与动态分析中，`tail -f app.log`（`-f` = follow）可以持续盯住不断追加新日志的文件尾部，实时刷新最新输出。

> [!TIP]
> **逆向视角衔接（二）：面对十万行反汇编输出，`head` 与 `tail` 是保命神器**
> 在后续阶段分析真实 Linux 二进制程序（ELF 文件）时，`objdump -d target`（反汇编）、`strings target`（提取全部可见字符串）或 `strace ./target`（跟踪系统调用）随随便便就会吐出几万行结果。
> - 想知道二进制里前 20 条可疑字符串长什么样？直接 `strings ./target | head -n 20`，不用眼睁睁看终端滚屏十秒。
> - 想知道程序崩溃前最后执行了哪 15 个系统调用？直接 `strace ./target 2>&1 | tail -n 15`，瞬间锁定崩溃现场！

---

## 四、按列切片与排序筛选：`cut` 与 `sort`（第 5–6 关）

当数据既有“很多行”，每一行里又包含“很多列”时，单靠 `tr` 和 `head` 就不够用了。最后两关引入了命令行表格处理的两把瑞士军刀：**`cut`（纵向切列）** 与 **`sort`（全局重排）**。

### 4.1 第 5 关：`Extracting specific sections of text`（`cut` 按分隔符切列 + 串联 `tr`）

- **官方关卡目标**：程序会按行输出由分隔符隔开的多列数据（如随机噪声列与夹杂其中的 flag 字符列）。你需要用 `cut` 精准切出包含 flag 字符的那一列，再结合前面学过的 `tr` 将其拼成完整的单行 flag。

#### 原理解析：横向分隔符 `-d` + 纵向列号 `-f`

想象一张由行和列组成的表格（比如系统用户表 `/etc/passwd` 用冒号 `:` 分隔每一列，CSV 文件用逗号 `,` 分隔，命令行表格常以空格 `" "` 或制表符 `\t` 分隔）。`cut` 就像一把竖着切下去的菜刀：

```text
cut -d "<单个分隔字符>" -f <要保留的列号>
```

核心参数速记：
- **`-d`（`--delimiter`）**：告诉 `cut` 靠哪个字符分列。**注意两点**：① 只能是**单个字符**；② 如果不写 `-d`，`cut` 的默认分隔符是**制表符 Tab（`\t`）**，**不是空格**！所以切空格分隔的文本时必须显式写 `-d " "` 或 `-d ' '`（必须加引号保护空格）。
- **`-f`（`--fields`）**：指定要提取第几列（从 `1` 开始编号）。支持灵活语法：
  - 单列：`-f 2`（只取第 2 列）
  - 多列：`-f 1,7`（同时取第 1 列和第 7 列）
  - 连续区间：`-f 2-4`（取第 2 到第 4 列）或 `-f 3-`（从第 3 列取到行尾）
- **补充选项 `-c`（`--characters`）**：如果不靠分隔符，而是按固定字符位置切片，可以用 `-c`，例如 `cut -c 1-8` 截取每行前 8 个字符。

来看两个立即可运行的实操案例：

```bash
# 示例 1：从系统用户文件 /etc/passwd 中，按冒号 ":" 切分，只看前 3 行的“第 1 列（用户名）”和“第 7 列（默认 Shell）”
head -n 3 /etc/passwd | cut -d ":" -f 1,7

# 示例 2：从空格分隔的 3 列表格中提取第 2 列水果名
printf "101 apple red\n102 banana yellow\n103 cherry crimson\n" | cut -d " " -f 2
```

终端实测输出：

```text
root:/bin/bash
daemon:/usr/sbin/nologin
bin:/usr/sbin/nologin
apple
banana
cherry
```

#### 第 5 关在线靶场实战思路（先侦察，再组装流水线）

在 pwn.college 的真实关卡里，不要盲猜列号或分隔符，养成“**先用 `head` 侦察样本，再精准写流水线**”的工程师习惯：

```bash
# 第 1 步：先预览前 5 行输出，肉眼确认“分隔符是什么”以及“flag 单字符藏在第几列”
/challenge/run | head -n 5

# 第 2 步：假设侦察发现分隔符为空格 " "，且 flag 字符位于第 N 列（例如第 2 列）
# 先用 cut 切出该列，再用 tr -d '\n' 去掉换行符拼成完整单行
/challenge/run | cut -d " " -f 2 | tr -d '\n'; echo ""
```

> 请以你在 pwn.college 关卡中实际观察到的分隔符与目标列号为准，把命令中的 `-d " "` 和 `-f 2` 替换为对应值即可通关。

---

### 4.2 第 6 关：`Sorting data`（`sort` 字典序排序与极值定位）

- **官方关卡目标**：靶场提供一个包含大量乱序行（如真假混杂的 flag 文件 `/challenge/flags.txt`）的数据源，请你使用 `sort` 对数据排序（并可按题目提示配合 `head`/`tail` 或 `sort` 选项）迅速定位出真正的 flag。

#### 原理解析：`sort` 的核心模式与必背选项

`sort` 会把输入的所有行读入内存，按照指定规则重新排队后输出。它既能直接读文件（`sort file.txt`），也能放在管道中接收 `stdin`（`cmd | sort`）。

| 常用选项 | 英文含义 | 实际效果与适用场景 |
| :--- | :--- | :--- |
| 无选项（默认） | Lexicographical ascending | 按字符字典序**升序**排列（A → Z，编码小的在前） |
| **`-r`** | Reverse | **倒序**排列（Z → A，把原本排在最末尾的行翻到第 1 行！） |
| **`-n`** | Numeric sort | 按**数学数值大小**排序（解决 `"100"` 排在 `"2"` 前面的问题） |
| **`-u`** | Unique | 排序的同时**去除重复行**（等价于 `sort \| uniq`） |
| **`-R`** | Random sort | 随机打乱所有行的顺序 |
| **`-t` 与 `-k`** | Field separator / Key | 指定分隔符并按**第 N 列**排序，如 `sort -t "," -k 2 -n` |

亲自看看默认字典序与 `-n` 数值序、`-rn` 数值降序的区别：

```bash
# 1. 默认排序：按字符串逐字比较，'1' 在 '2' 前面，所以 100 竟然排在 2 前面！
printf "10\n2\n100\n25\n3\n" | sort

# 2. 加上 -n：按真实数值从小到大排
printf "10\n2\n100\n25\n3\n" | sort -n

# 3. 组合 -rn：按数值从大到小降序排（做排行榜、统计 Top N 频率时必用！）
printf "10\n2\n100\n25\n3\n" | sort -rn
```

终端实测输出：

```text
# 默认 sort：
10
100
2
25
3

# sort -n：
2
3
10
25
100

# sort -rn：
100
25
10
3
2
```

#### 第 6 关在线靶场实战思路

在 pwn.college 的 `Sorting data` 关卡中，根据题目说明（例如题目指出真正的 flag 在按字母排序后位于最末尾、最开头，或要求反向/随机排序），你可以组合出极简的一行解法：

```bash
# 如果题目说明：按字母升序排好后，真 flag 在最末尾（最后一行）
# 做法 A：升序排序后，用 tail -n 1 取出最后一行
sort /challenge/flags.txt | tail -n 1

# 做法 B：直接用 sort -r 倒序排，把最后一行翻到最上面，再用 head -n 1 取出第 1 行
sort -r /challenge/flags.txt | head -n 1

# 如果你想先看排在最前面和最后面的各 5 行心里有底：
sort /challenge/flags.txt | head -n 5
sort /challenge/flags.txt | tail -n 5
```

（若具体关卡要求其他排序方式，如去重 `-u` 或随机 `-R`，只需对照上表切换对应选项，或用 [模块 4：Digesting Documentation](./07-dojo-digesting-documentation.md) 学过的 `man sort` 快速查阅。）

> [!WARNING]
> **常见坑点与避坑指南（二）：`cut` 与 `sort` 最容易让人抓狂的三个隐藏陷阱**
> 1. **连续多个空格会让 `cut -d " "` 切出“空列”**：`cut` 把**每一个单独的空格**都当成一次分隔。面对 `101  apple`（中间有 2 个空格）时，`cut -d " " -f 2` 切出来的其实是**空字符串**，`apple` 被挤到了第 3 列！
>    - **解法**：先用 **`tr -s " "`**（`-s` = squeeze-repeats，把连续重复的空格压缩成 1 个空格）预处理，再喂给 `cut`！验证如下：
>      ```bash
>      # 压缩连续空格后再切第 2 列，精准拿到 apple
>      printf "101  apple\n" | tr -s " " | cut -d " " -f 2
>      ```
> 2. **排序数字忘记加 `-n`**：看到端口号、文件大小、出现次数或内存偏移时，永远记得用 `sort -n`（升序）或 `sort -rn`（降序），否则 `1000` 会稳稳排在 `2` 的前面。
> 3. **区域设置（Locale）会偷偷改变 `sort` 的大小写顺序**：在常见的 `en_US.UTF-8` 环境下，`sort` 默认按词典习惯忽略大小写和部分标点；而在写自动化脚本或做二进制字符精确比对时，加上 **`LC_ALL=C sort`** 可以强制按纯粹的 **ASCII 字节编码序** 排序（此时所有大写字母 `A-Z` 严格排在小写字母 `a-z` 之前，如 `Apple -> Banana -> apple -> cherry`），结果 100% 确定且跨机器一致。

---

## 五、本地零依赖沙盒演练：一键复现全部 6 关

即便此刻暂时没有打开 pwn.college 网页，你也可以在自己的 Linux / WSL / macOS 终端里直接运行下面这段沙盒初始化脚本。它会在 `/tmp/luminarium_mod8` 中一次性搭建出**完整模拟全部 6 个关卡的本地演练场**，让你亲手把每一条管道命令跑通并立刻看到验证反馈。

### 第一步：一键生成 6 关模拟环境

```bash
# 创建独立的临时演练目录（先清理旧目录保证干净）
rm -rf /tmp/luminarium_mod8
mkdir -p /tmp/luminarium_mod8

# 关卡 1 模拟：输出大小写反转后的本地测试 flag
cat << 'EOF' > /tmp/luminarium_mod8/lv1_swap.sh
#!/usr/bin/env bash
echo "PWN.COLLEGE{LOCAL_TR_SWAP_OK}"
EOF

# 关卡 2 模拟：在 flag 中混入 ^ 和 % 干扰字符
cat << 'EOF' > /tmp/luminarium_mod8/lv2_decoy.sh
#!/usr/bin/env bash
echo "p^w%n.c^o%l^l%e^g%e{l^o%c^a%l_d^e%l_o^k%}"
EOF

# 关卡 3 模拟：每个字符后面都硬塞一个换行符
cat << 'EOF' > /tmp/luminarium_mod8/lv3_newlines.sh
#!/usr/bin/env bash
printf "p\nw\nn\n.\nc\no\nl\nl\ne\ng\ne\n{\nl\no\nc\na\nl\n_\nn\nl\n_\no\nk\n}\n"
EOF

# 关卡 4 模拟：lv4_pwn.sh 输出 50 行，lv4_college.sh 严格校验是否恰好收到前 7 行
cat << 'EOF' > /tmp/luminarium_mod8/lv4_pwn.sh
#!/usr/bin/env bash
for i in $(seq 1 50); do
    echo "line_${i}_payload"
done
EOF

cat << 'EOF' > /tmp/luminarium_mod8/lv4_college.sh
#!/usr/bin/env bash
# 读取标准输入的全部内容
input=$(cat)
# 统计行数、第 1 行与最后 1 行
line_count=$(printf "%s\n" "$input" | wc -l)
first_line=$(printf "%s\n" "$input" | head -n 1)
last_line=$(printf "%s\n" "$input" | tail -n 1)
# 校验是否恰好为前 7 行
if [ "$line_count" -eq 7 ] && [ "$first_line" = "line_1_payload" ] && [ "$last_line" = "line_7_payload" ]; then
    echo "pwn.college{local_head_pipeline_ok}"
else
    echo "校验失败：需要恰好前 7 行，实际收到 ${line_count} 行。" >&2
    exit 1
fi
EOF

# 关卡 5 模拟：输出 4 列空格分隔的噪声数据，第 3 列纵向藏着单个 flag 字符
cat << 'EOF' > /tmp/luminarium_mod8/lv5_columns.sh
#!/usr/bin/env bash
flag="pwn.college{local_cut_ok}"
idx=1
while [ "$idx" -le "${#flag}" ]; do
    ch="${flag:$((idx-1)):1}"
    printf "%03d noise_%02d %s tail_%02d\n" "$idx" "$idx" "$ch" "$idx"
    idx=$((idx + 1))
done
EOF

# 关卡 6 模拟：乱序真假 flags 文件（按字典序升序排在最后一行的是真 flag）
cat << 'EOF' > /tmp/luminarium_mod8/flags.txt
pwn.college{fake_alpha_9281}
pwn.college{fake_mango_1044}
pwn.college{fake_beta_3301}
pwn.college{zzz_real_local_sort_ok}
pwn.college{fake_delta_7712}
pwn.college{fake_kappa_5590}
EOF

# 赋予全部模拟脚本可执行权限
chmod +x /tmp/luminarium_mod8/*.sh
```

### 第二步：逐关通关实操与清理

```bash
# 通关演练 1（Translating characters）：同步翻转大小写
/tmp/luminarium_mod8/lv1_swap.sh | tr 'a-zA-Z' 'A-Za-z'

# 通关演练 2（Deleting characters）：删除 ^ 和 %
/tmp/luminarium_mod8/lv2_decoy.sh | tr -d '^%'

# 通关演练 3（Deleting newlines）：删除所有换行符并补一个结尾换行
/tmp/luminarium_mod8/lv3_newlines.sh | tr -d '\n'; echo ""

# 通关演练 4（Extracting the first lines with head）：两根管道串联三个命令
/tmp/luminarium_mod8/lv4_pwn.sh | head -n 7 | /tmp/luminarium_mod8/lv4_college.sh

# 通关演练 5（Extracting specific sections of text）：先用 head 侦察，再 cut 切第 3 列并去换行
/tmp/luminarium_mod8/lv5_columns.sh | head -n 4
/tmp/luminarium_mod8/lv5_columns.sh | cut -d " " -f 3 | tr -d '\n'; echo ""

# 通关演练 6（Sorting data）：两种等价姿势取出按字典序排在最后的那一行
sort /tmp/luminarium_mod8/flags.txt | tail -n 1
sort -r /tmp/luminarium_mod8/flags.txt | head -n 1

# 演练完成后清理临时沙盒目录
rm -rf /tmp/luminarium_mod8
```

典型终端实测输出：

```text
pwn.college{local_tr_swap_ok}
pwn.college{local_del_ok}
pwn.college{local_nl_ok}
pwn.college{local_head_pipeline_ok}
001 noise_01 p tail_01
002 noise_02 w tail_02
003 noise_03 n tail_03
004 noise_04 . tail_04
pwn.college{local_cut_ok}
pwn.college{zzz_real_local_sort_ok}
pwn.college{zzz_real_local_sort_ok}
```

看到这 6 个本地模拟 flag 依次干净打印出来后，强烈建议你立刻登录 [pwn.college Data Manipulation 模块](https://pwn.college/linux-luminarium/data/)，把官方的 6 颗绿点全部收入囊中！

---

## 六、官方延伸工具箱：`Further Programs to Learn` 全景速览

在官方模块的开篇 **Further Programs to Learn** 一节中，作者专门点名了 **9 个** 命令行高手（Shell Wizards）最常组合使用的数据处理神器，并建议你在完成 Linux Luminarium 后逐步把它们纳入武器库。其中 `cut` 和 `sort` 本课已经上手，其余 7 个也值得你现在就记住它们各自的“绝活”：

| 命令 | 官方定位 | 一句话核心能力 | 经典实用示例 |
| :--- | :--- | :--- | :--- |
| **`awk`** | 复杂文本处理与列计算 | 迷你列处理编程语言，天然把任意多个连续空白当分隔符，擅长提取、筛选与统计 | `awk '{print $1, $3}' access.log`（提取第 1 和第 3 列） |
| **`cut`** | 按列或字符位置切片 | 极轻量的单字符分隔切列工具（本课第 5 关主角） | `cut -d ":" -f 1 /etc/passwd` |
| **`less`** | 交互式分页阅读器 | 上下自由翻页、按 `/` 搜索关键词、按 `q` 退出，打开几百 MB 日志不卡顿 | `objdump -d ./app \| less` |
| **`more`** | 基础分页阅读器 | 比 `less` 更古老的逐屏阅读工具（Linux 圈常调侃 *“less is more”*，日常优先用 `less`） | `more /var/log/syslog` |
| **`paste`** | 横向合并多文件 | 与 `cat`（上下纵向拼接）相反，把多个文件按行号**左右并排**粘在一起 | `paste keys.txt values.txt` |
| **`sed`** | 流编辑器与正则替换 | 支持整词替换、正则匹配删除、按行号精确提取的流式文本编辑器 | `sed 's/old_word/new_word/g' file.txt` |
| **`sort`** | 行级排序 | 按字典序、数值序、倒序或指定列重排数据（本课第 6 关主角） | `sort -rn scores.txt` |
| **`tail`** | `head` 的镜像工具 | 查看末尾 `N` 行、跳过表头（`-n +2`）或实时追踪日志（`-f`） | `tail -n 20 error.log` |
| **`uniq`** | 过滤连续重复行 | 去除或统计**相邻**重复行（加 `-c` 计数）；**必须先 `sort` 再 `uniq`**！ | `sort words.txt \| uniq -c` |

> [!TIP]
> **逆向视角衔接（三）：逆向工程与日志研判中的“黄金六连管道”**
> 为什么学逆向工程之前要花力气打牢这些“文本小工具”？因为它们组合起来就是一套无需编译、随手可用的**二进制情报提取流水线**。举个以后做 Linux ELF 逆向时会反复用到的真实套路：
> ```bash
> # 从二进制反汇编中提取所有 call 指令调用的目标函数名，统计调用次数排行榜前 10 名
> objdump -d ./target | grep "call" | awk '{print $NF}' | sort | uniq -c | sort -rn | head -n 10
> ```
> 看一眼这条流水线：`grep` 筛出函数调用行 → `awk` 取最后一列函数名 → `sort` 把同名函数聚到一起 → `uniq -c` 统计每个函数被调了几次 → `sort -rn` 按次数从高到低排 → `head -n 10` 聚焦最核心的高频函数！
> 你在本课打下的 `tr`、`head`、`cut`、`sort` 地基，正是驾驭这种高阶分析流水线的起点。

---

## 课后动手小练习

### 练习 1：火眼金睛——找出三条“看似能跑、实则有 Bug”的命令

下面三条命令表面上都不会报语法错误，但在实际数据处理中都会得到**错误结果**。请在不查资料的前提下，分别指出每条命令错在哪里，并写出正确写法：

1. 想把一段文本里的所有大小写字母互换：
   ```bash
   echo "Flag{AbCd}" | tr 'a-z' 'A-Z' | tr 'A-Z' 'a-z'
   ```
2. 想把多行 flag 的换行符全部删掉，拼成一行：
   ```bash
   /challenge/run | tr -d \n
   ```
3. 想把一组内存大小（单位 KB：`64`、`8`、`1024`、`256`）从小到大排序，取出最小的那一个：
   ```bash
   printf "64\n8\n1024\n256\n" | sort | head -n 1
   ```

<details>
<summary>点击查看参考答案与解析</summary>

1. **第 1 条的 Bug（分步管道导致原始信息被覆盖）**：
   - 第一个 `tr 'a-z' 'A-Z'` 会先把整串变成全大写 `FLAG{ABCD}`，此时已经分不清谁原本是大写、谁原本是小写；第二个 `tr 'A-Z' 'a-z'` 又把所有字母全变回小写，最终输出错误的 `flag{abcd}`。
   - **正确写法**（在单次 `tr` 中同步建立双向映射）：
     ```bash
     echo "Flag{AbCd}" | tr 'a-zA-Z' 'A-Za-z'
     # 正确输出：fLAG{aBcD}
     ```

2. **第 2 条的 Bug（转义符 `\n` 未加引号，被 Shell 提前吃掉了反斜杠）**：
   - 没有引号保护时，Bash 把 `\n` 解析成普通字符 `n` 传给 `tr`，结果这条命令等价于 `tr -d n`——换行符一个没删，反倒把文本里所有小写字母 `n` 删光了！
   - **正确写法**（用单引号或双引号包住 `\n`）：
     ```bash
     /challenge/run | tr -d '\n'
     ```

3. **第 3 条的 Bug（`sort` 漏加 `-n`，按字典序而非数值排序）**：
   - 默认字典序逐字符比较，`'1'` 小于 `'2'`、`6`、`8`，于是 `1024` 排在最前面成了“最小值”，而真正的最小值 `8` 反而排在最后！
   - **正确写法**（加上 `-n` 开启数值排序）：
     ```bash
     printf "64\n8\n1024\n256\n" | sort -n | head -n 1
     # 正确输出：8
     ```

</details>

---

### 练习 2：逆向热身——用纯流水线清洗“带噪十六进制转储”并还原 ASCII

假设你从一段逆向题目的输出日志 `dump.txt` 里截取到如下 4 行原始数据（每行由空格分成 3 列，真正的十六进制字节藏在**第 2 列**，但每个字节前面被插入了干扰字符 `#`，且分布在 4 行里）：

```text
0001 #45#4c#46 ok
0002 #5f#50#49 ok
0003 #50#45#5f ok
0004 #4f#4b#21 ok
```

请在本地 `/tmp/ex_mod8` 目录创建 `dump.txt`，并用一条管道命令完成以下两步：
1. 用 `cut` 和 `tr` 切出第 2 列，并一次性剔除所有的 `#` 和换行符 `\n`，得到连续的纯十六进制字符串；
2. 顺手通过管道把这串纯十六进制交给一行 Python（或 `xxd -r -p`），解码出隐藏在里面的 ASCII 明文！

<details>
<summary>点击查看参考答案与解析</summary>

完整可运行的实验与解题命令如下：

```bash
# 1. 创建临时实验目录并写入原始带噪数据
mkdir -p /tmp/ex_mod8 && cd /tmp/ex_mod8
cat << 'EOF' > dump.txt
0001 #45#4c#46 ok
0002 #5f#50#49 ok
0003 #50#45#5f ok
0004 #4f#4b#21 ok
EOF

# 2. 第一阶段：cut 按空格切出第 2 列，tr -d 一次同时删除 '#' 与 '\n'
cut -d " " -f 2 dump.txt | tr -d '#\n'; echo ""

# 3. 第二阶段：把洗干净的十六进制流直接送进 Python bytes.fromhex 解码为明文
cut -d " " -f 2 dump.txt | tr -d '#\n' | python3 -c "import sys; print(bytes.fromhex(sys.stdin.read()).decode())"

# 4. 清理临时目录
cd /tmp && rm -rf /tmp/ex_mod8
```

**典型终端输出**：

```text
454c465f504950455f4f4b21
ELF_PIPE_OK!
```

**解析要点**：
- `tr -d '#\n'` 展示了 `tr -d` 的组合威力——把普通干扰符 `#` 和转义控制符 `\n` 放在同一个单引号字符集里，一次扫描同时清掉两类噪声，减少多余的管道环节。
- 如果本机装有 `xxd`，也可以把最后的 Python 替换为 `| xxd -r -p; echo ""`，同样能瞬间还原出 `ELF_PIPE_OK!`。

</details>

---

### 练习 3：逆向动态分析热身——统计函数调用日志的 Top 3 高频函数

在后续学习 `ltrace` / `strace` 动态追踪程序行为时，你经常会面对类似下面的调用记录 `trace.log`（每行 4 列，用单个空格分隔，**第 3 列**是被调用的函数名）：

```text
[0.001] CALL strcmp 0x401120
[0.002] CALL malloc 0x401140
[0.003] CALL memcpy 0x401160
[0.004] CALL strcmp 0x401120
[0.005] CALL printf 0x401180
[0.006] CALL memcpy 0x401160
[0.007] CALL strcmp 0x401120
[0.008] CALL strcmp 0x401120
[0.009] CALL malloc 0x401140
[0.010] CALL memcpy 0x401160
[0.011] CALL free 0x4011a0
```

请组合运用本课学习的 **`cut`、`sort`、`uniq -c`、`head`**，写出一条复合管道命令，统计出被调用次数最多的**前 3 个函数**及其调用次数（按次数从高到低排列），并思考：**为什么中间必须出现两次 `sort`？**

<details>
<summary>点击查看参考答案与解析</summary>

完整复现与解题命令如下：

```bash
# 1. 创建测试日志文件
mkdir -p /tmp/ex_mod8 && cd /tmp/ex_mod8
cat << 'EOF' > trace.log
[0.001] CALL strcmp 0x401120
[0.002] CALL malloc 0x401140
[0.003] CALL memcpy 0x401160
[0.004] CALL strcmp 0x401120
[0.005] CALL printf 0x401180
[0.006] CALL memcpy 0x401160
[0.007] CALL strcmp 0x401120
[0.008] CALL strcmp 0x401120
[0.009] CALL malloc 0x401140
[0.010] CALL memcpy 0x401160
[0.011] CALL free 0x4011a0
EOF

# 2. 五段式频率统计黄金流水线
cut -d " " -f 3 trace.log | sort | uniq -c | sort -rn | head -n 3

# 3. 清理临时目录
cd /tmp && rm -rf /tmp/ex_mod8
```

**典型终端输出**：

```text
      4 strcmp
      3 memcpy
      2 malloc
```

**为什么必须出现两次 `sort`？（核心理解）**
1. **第一次 `sort`（紧跟在 `cut` 之后）**：`uniq -c` 只会合并**相邻的**相同行！如果直接把乱序的函数名喂给 `uniq -c`，分散在不同位置的 `strcmp` 会被拆成好几条 `1 strcmp`。第一次 `sort` 的作用是把相同的函数名全部聚拢到相邻行。
2. **第二次 `sort -rn`（紧跟在 `uniq -c` 之后）**：`uniq -c` 统计完之后，输出结果仍然是按函数名字母序排的（`free`、`malloc`、`memcpy`、`printf`、`strcmp`），并没有按出现次数排序。第二次 `sort -rn` 才会把前面的计数数字当成**真实数值从大到小降序重排**，最后由 `head -n 3` 稳稳切出 Top 3！

</details>

<!-- NEXT_STEP_NAV_START -->
---

> ⬅️ 上一课：[Shell Variables（Shell 变量与环境变量）](./10-dojo-shell-variables.md) ｜ 📖 [本课目录](./README.md) ｜ ➡️ 下一课：[Processes and Jobs（进程管理、信号与作业控制）](./12-dojo-processes-and-jobs.md)
