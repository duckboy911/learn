# 靶场模块 5：File Globbing（文件名通配展开与 Tab 补全）

> 📍 **当前位置**：[首页](../../README.md) › [🧭 通关向导](../../LEARNING-PATH.md) › [阶段 0](../README.md) › [0.3 Linux 命令行实操（Linux Luminarium）](./README.md) › 第 8 / 20 课

> | 项目 | 内容 |
> | :--- | :--- |
> | **所属阶段** | [阶段 0：通用打底——Python、计算机通识与 Linux](../README.md) |
> | **所属课程** | [0.3 Linux 命令行实操 — pwn.college Linux Luminarium](./README.md)（第 8 / 20 课） |
> | **原视频 / 课程链接** | [Linux Luminarium Dojo Module 5: File Globbing（在线靶场模块）](https://pwn.college/linux-luminarium/globbing/) |
> | **官方参考资料** | [pwn.college Linux Luminarium 总入口](https://pwn.college/linux-luminarium/) ｜ [GNU Bash Reference Manual: Shell Expansions](https://www.gnu.org/software/bash/manual/html_node/Shell-Expansions.html) ｜ [GNU Bash Reference Manual: Filename Expansion](https://www.gnu.org/software/bash/manual/html_node/Filename-Expansion.html) |
> | **前置知识** | 已完成 [模块 1：Hello Hackers](./04-dojo-hello-hackers.md) 至 [模块 4：Digesting Documentation](./07-dojo-digesting-documentation.md)，熟悉工作目录切换（`cd`/`pwd`）、文件列举与读取（`ls`/`cat`）以及命令与参数的基本结构 |
> | **资料溯源** | 基于 pwn.college Linux Luminarium 官方模块《File Globbing》全部 10 个实操关卡正文与 GNU Bash 官方参考手册系统编写 |

---

## 本节学习目标

学完并亲手通关本模块的全部 10 道关卡后，你将能够：

1. 彻底理解 **Shell 展开（Expansion）** 的底层执行时机：明确通配符是由 Shell（Bash）在执行目标命令**之前**替换为真实文件列表的，而不是由目标程序自己解析的。
2. 熟练运用四大文件名通配（Globbing）语法：`*`（任意长度）、`?`（单字符）、`[...]`（字符集合与范围）以及 `[!...]`/`[^...]`（排除型字符集合），并能在同一路径或同一参数中自由组合它们。
3. 准确把握通配符的三条边界规则：零匹配默认原样保留、不跨越路径分隔符 `/`、默认不匹配以 `.` 开头的隐藏文件。
4. 熟练使用 **Tab 自动补全**（单候选一次补全、多候选双击列出、以及可执行命令名补全），在提升敲命令速度的同时大幅降低误操作风险。
5. 识破命令行通配符的五大经典陷阱（`rm` 空格误删、`find`/`grep` 忘记加引号、点文件展开、引号与历史展开冲突、以及连字符文件名的**通配符参数注入**）。

---

## 核心英文术语对照表

> [!NOTE]
> 在英文 Linux 资料与安全文档中，“通配符展开”最地道的词叫 **Globbing**（起源于早期 Unix 负责展开 `*` 的独立程序 `/etc/glob`，意为 global）。记住这些高频术语，读 Bash 手册和国外 Writeup 会顺畅很多。

| 英文术语 | 中文含义 | 本课核心理解 |
| :--- | :--- | :--- |
| **Shell Expansion** | Shell 展开 | 在真正运行你输入的命令之前，Shell 对命令行文本进行的预处理替换步骤（路径通配只是其中之一） |
| **Globbing / Pathname Expansion** | 文件名通配 / 路径名展开 | Shell 把包含 `*`、`?`、`[]` 等模式的参数，替换为文件系统里匹配成功的真实文件路径列表的过程 |
| **Wildcard** | 通配符 | 代表“一类或一串未知字符”的特殊占位符号，最核心的是 `*`、`?` 和 `[]` |
| **Asterisk (`*`)** | 星号通配符 | 匹配任意数量的任意字符（包括 **0 个字符**），但不匹配路径斜杠 `/` 和文件名开头的 `.` |
| **Question Mark (`?`)** | 问号通配符 | 单字符通配符，严格匹配且**只能匹配 1 个字符**（不能是 0 个，也不能是 2 个） |
| **Bracket Expression (`[]`)** | 方括号字符集 | 受限版单字符通配符，匹配方括号内列出的任意**一个**字符（支持 `[a-z]` 等区间简写） |
| **Exclusionary Globbing** | 排除型通配 | 在方括号首位加上 `!`（POSIX 标准）或 `^`（Bash 扩展），表示匹配“除了所列字符之外的任何单个字符” |
| **Leading Dot / Dotfile** | 前导点 / 点文件 | 文件名以 `.` 开头的文件（Linux 隐藏文件），通配符 `*`、`?`、`[]` 默认都不会匹配它们 |
| **Argument Vector (`argv`)** | 参数向量数组 | 操作系统传递给程序的字符串数组；Globbing 展开出来的多个文件名会变成 `argv` 里的多个独立元素 |
| **Tab Completion** | Tab 自动补全 | 按键盘 `Tab` 键让 Shell 自动补齐剩余路径、文件名或命令名，既省力又避免通配符误伤 |
| **Point of Ambiguity** | 分歧点 / 歧义点 | 多个候选文件名分叉的位置；首次按 `Tab` 会停在这里，第二次按 `Tab` 会打印所有候选项 |
| **Quoting / Escaping** | 引用 / 转义 | 使用单引号 `''`、双引号 `""` 或反斜杠 `\` 阻止 Shell 提前展开通配符，让字面符号原样传给命令 |

---

## 一、底层机制：Shell 展开（Expansion）与通配符全景

做完前面 4 个模块后，你可能已经开始觉得手敲一长串路径既枯燥又容易拼错。Shell 早就为人类准备了两大利器：**文件名通配（File Globbing）** 和 **Tab 自动补全（Tab Completion）**。

在学习具体符号之前，有一条堪称整个 Linux 命令行最关键的底层心法，必须先刻在脑子里：

> **通配符不是 `ls`、`cat`、`echo` 或 `/challenge/run` 解析的，而是由你的 Shell（Bash）在启动命令之前先“偷偷替换”好的！**

### 1.1 一张图看懂 Bash 展开的全过程

假设你当前目录里有三个文件：`file_a`、`file_b`、`file_c`。当你在终端敲下 `echo Look: file_*` 并按下回车时，后台究竟发生了什么？看下面这张执行链路图：

```mermaid
flowchart TD
    U["1. 用户输入：echo Look: file_*"] --> B["2. Bash 词法拆分：得到 3 个词"]
    B --> W1["词 0：echo"]
    B --> W2["词 1：Look:"]
    B --> W3["词 2：file_*（检测到通配符 *）"]
    W3 --> S["3. Bash 扫描当前目录并按字典序匹配"]
    S --> M["4. 路径展开替换：file_a、file_b、file_c"]
    W1 --> A["5. 组装最终 argv 参数数组并启动进程"]
    W2 --> A
    M --> A
    A --> E["6. echo 收到 4 个参数：Look: / file_a / file_b / file_c"]
    E --> O["7. 终端输出：Look: file_a file_b file_c"]
```

请仔细品味第 5 步和第 6 步：**目标程序 `echo` 从出生到退出，根本连星号 `*` 的影子都没见过！** 哪怕你把命令换成 `cat file_*` 或 `/challenge/run file_*`，目标程序实际收到的都是已经展开完毕的多个独立文件路径。

### 1.2 通配符展开的 3 条铁律

理解了“Bash 先行替换”后，以下三条默认行为就会变得非常合乎逻辑：

1. **展开结果按字典序排序，且可能变成 1 个或多个参数**：匹配到 3 个文件，原本的 1 个 glob 词就会分裂成 3 个独立参数；匹配到 1 个文件，就替换成那 1 个文件名。
2. **零匹配时，默认原样保留（Non-matching Glob Stays Literal）**：如果目录里压根没有文件能匹配 `nope_*`，Bash 默认不会删掉它，也不会报错，而是把字面字符串 `nope_*` 原封不动交给后面的命令。
3. **两大硬性边界——不跨 `/`，不碰开头 `.`**：
   - 通配符只匹配“某一级路径内部的文件名或目录名”，**永远不会跨越目录分隔符 `/`**。所以 `/h*` 只能匹配根目录下的 `/home`，绝不会跨过斜杠去匹配 `/home/hacker`。
   - 以英文句点 `.` 开头的隐藏文件（如 `.bashrc`、`.secret`）默认受到保护，**`*`、`?`、`[]` 不会匹配文件名的前导 `.`**，除非你在模式里显式写出点号（如 `.*`）。

### 1.3 本模块 10 个官方关卡全景地图

pwn.college 的 **File Globbing** 模块共有 **10 个渐进式关卡**，逻辑层层递进，覆盖了从单符号通配到交互式 Tab 补全的全部核心技能：

```mermaid
flowchart LR
    M["File Globbing 10 关全景"] --> G1["第一梯队：基础三剑客"]
    M --> G2["第二梯队：多通配与排除"]
    M --> G3["第三梯队：Tab 自动补全"]

    G1 --> L1["第 1 关：Matching with *"]
    G1 --> L2["第 2 关：Matching with ?"]
    G1 --> L3["第 3 关：Matching with []"]
    G1 --> L4["第 4 关：Matching paths with []"]

    G2 --> L5["第 5 关：Multiple globs"]
    G2 --> L6["第 6 关：Mixing globs"]
    G2 --> L7["第 7 关：Exclusionary globbing"]

    G3 --> L8["第 8 关：Tab completion"]
    G3 --> L9["第 9 关：Multiple options for tab completion"]
    G3 --> L10["第 10 关：Tab completion on commands"]
```

> [!TIP]
> **逆向视角衔接 1：为什么逆向与二进制调试必须懂 Shell 展开？**
> 后续你用 C 语言写完程序，或者用 GDB / `strace` 调试一个接收命令行参数的 ELF 二进制文件（`int main(int argc, char *argv[])`）时，很多人会困惑：“我明明只传了一个参数 `./crackme *`，为什么程序里 `argc` 变成了 12？”答案就在这里——**Bash 在创建子进程 `execve` 之前，早已把 `*` 替换成了当前目录的所有文件名**！如果你想把真正的字面星号传进待测程序，必须写成 `./crackme '*'`。理解“Shell 层预处理”与“程序层 `argv` 接收”的边界，是排查命令行传参 Bug、编写自动化逆向脚本以及分析恶意 Shell 脚本的第一道门槛。

---

## 二、通配符三剑客：`*`、`?` 与 `[]`（第 1–4 关精讲）

下面我们严格按照 pwn.college 官方模块的节奏，逐关吃透最常用的三大通配符。

### 2.1 任意长度通配符 `*`（第 1 关：`Matching with *`）

`*`（Asterisk）是日常使用频率最高的通配符，它代表：**匹配 0 个、1 个或任意多个字符**（只要不是 `/` 或前导 `.`）。

来看官方讲义中非常直观的三组对比实验——多匹配、单匹配与零匹配：

```bash
# 实验 1：匹配多个文件（一个 glob 展开为 3 个参数）
touch file_a file_b file_c
ls
echo Look: file_*

# 实验 2：当目录里只有 file_a 时，同一个 glob 只展开为 1 个参数
rm file_b file_c
ls
echo Look: file_*

# 实验 3：零匹配——没有任何文件以 nope_ 开头，Bash 原样保留模式文本
echo Look: nope_*
```

典型终端输出：

```text
hacker@dojo:~$ touch file_a file_b file_c
hacker@dojo:~$ ls
file_a  file_b  file_c
hacker@dojo:~$ echo Look: file_*
Look: file_a file_b file_c
hacker@dojo:~$ rm file_b file_c
hacker@dojo:~$ ls
file_a
hacker@dojo:~$ echo Look: file_*
Look: file_a
hacker@dojo:~$ echo Look: nope_*
Look: nope_*
```

虽然单个 `*` 不能跨越 `/`，但你可以在路径的**每一级**分别放置 `*`，甚至搭配相对路径 `..`：

```bash
# 分别在第一级目录名和第二级目录名里使用 *
echo ONE: /ho*/*ck*

# 第一级完全用 * 通配，只锁定第二级名为 hacker 的目录
echo TWO: /*/hacker

# 配合父目录相对路径 ..，列出上一级目录（/home）下的所有非隐藏条目
echo THREE: ../*
```

典型终端输出：

```text
hacker@dojo:~$ echo ONE: /ho*/*ck*
ONE: /home/hacker
hacker@dojo:~$ echo TWO: /*/hacker
TWO: /home/hacker
hacker@dojo:~$ echo THREE: ../*
THREE: ../hacker
```

#### 第 1 关实操与通关思路（`Matching with *`）

- **官方任务要求**：从你的家目录（`/home/hacker`）出发，切换到 `/challenge` 目录，但**传给 `cd` 的参数长度不得超过 4 个字符**；切换进去之后，运行 `/challenge/run` 获取 flag。
- **解法推演**：
  1. 先用 `echo /ch*`（或 `ls -d /c*`）确认根目录下以 `ch` 开头的目录是不是只有 `/challenge`（因为有些 Linux 系统根目录下可能存在 `/cdrom` 等以 `c` 开头的目录，`/ch*` 恰好 4 个字符，精准且万无一失；如果根目录下没有别的 `c` 开头条目，`/c*` 这 3 个字符也能工作）。
  2. 切换目录并触发验证程序：

```bash
# 预览展开结果，确认 /ch* 唯一匹配到 /challenge
echo /ch*

# 使用不超过 4 字符的通配路径切换目录
cd /ch*

# 确认当前目录已经是 /challenge，然后运行验证程序拿 flag
pwd
/challenge/run
```

典型终端输出：

```text
hacker@dojo:~$ echo /ch*
/challenge
hacker@dojo:~$ cd /ch*
hacker@dojo:/challenge$ pwd
/challenge
hacker@dojo:/challenge$ /challenge/run
You got it! Here is your flag:
pwn.college{...}
```

---

### 2.2 单字符通配符 `?`（第 2 关：`Matching with ?`）

`*` 很豪放，多长都能吞；而 `?`（Question Mark）是一位极其严格的“格子工”——**每个 `?` 必须且只能吃掉恰好 1 个字符**（既不能是 0 个，也不能是 2 个及以上，同样不匹配 `/` 和前导 `.`）。

来看官方演示对比 `file_?` 与 `file_??`：

```bash
# 创建三个后缀长度不同的文件：单字符 a、b 和双字符 cc
touch file_a file_b file_cc
ls

# 一个 ?：只匹配 file_ 后恰好跟 1 个字符的文件
echo Look: file_?

# 两个 ??：只匹配 file_ 后恰好跟 2 个字符的文件
echo Look: file_??
```

典型终端输出：

```text
hacker@dojo:~$ touch file_a file_b file_cc
hacker@dojo:~$ ls
file_a  file_b  file_cc
hacker@dojo:~$ echo Look: file_?
Look: file_a file_b
hacker@dojo:~$ echo Look: file_??
Look: file_cc
```

可以看到：`file_?` 干净利落地排除了两字符结尾的 `file_cc`，而 `file_??` 精准锁定了 `file_cc`。

#### 第 2 关实操与通关思路（`Matching with ?`）

- **官方任务要求**：从家目录出发，使用 `cd` 切换到 `/challenge`，但要求在传给 `cd` 的参数中，把所有字母 `c` 和 `l` 都替换成 `?`；进去后运行 `/challenge/run` 获取 flag。
- **解法推演**：逐字母核对 `/challenge` 的拼写——注意 `challenge` 里有 **1 个 `c` 和 2 个连续的 `l`**！
  - 原路径：`/` `c` `h` `a` `l` `l` `e` `n` `g` `e`
  - 替换后：`/` `?` `h` `a` `?` `?` `e` `n` `g` `e` → **`/?ha??enge`**

```bash
# 用 ? 替换掉 /challenge 中的 c 和两个 l，切换目录
cd /?ha??enge

# 核对位置并执行验证程序
pwd
/challenge/run
```

---

### 2.3 字符集合 `[]` 与路径级匹配（第 3–4 关：`Matching with []` & `Matching paths with []`）

如果 `?` 是“任意 1 个字符”，那 `[]`（Bracket Expression，方括号字符集）就是**“白名单限定版的 `?`”**：它依然**只匹配单个字符**，但这个字符必须是你写在方括号里的候选成员之一。

例如：
- `[pwn]`：只匹配单个字符 `p`、`w` 或 `n`（注意不是匹配整个单词 `"pwn"`！）。
- `[ab]`：只匹配 `a` 或 `b`。
- **字符范围简写**：用连字符 `-` 可以表示连续区间，例如 `[0-9]` 匹配任意 1 位数字，`[a-z]` 匹配任意 1 个小写字母，`[0-9a-f]` 匹配任意 1 个小写十六进制字符。

来看官方示例：

```bash
# 创建三个测试文件
touch file_a file_b file_c

# 方括号 [ab] 只允许最后一位是 a 或 b，自动过滤掉 file_c
echo Look: file_[ab]

# Globbing 按整条路径（path basis）展开，目录前缀保持不变
echo Look: /home/hacker/file_[ab]
```

典型终端输出：

```text
hacker@dojo:~$ touch file_a file_b file_c
hacker@dojo:~$ echo Look: file_[ab]
Look: file_a file_b
hacker@dojo:~$ echo Look: /home/hacker/file_[ab]
Look: /home/hacker/file_a /home/hacker/file_b
```

#### 第 3 关与第 4 关实操对比

这两关构成了一组非常巧妙的“相对路径 vs 绝对路径”双胞胎：

| 关卡名 | 起点与目录要求 | 官方核心任务 | 正确命令 |
| :--- | :--- | :--- | :--- |
| **第 3 关：`Matching with []`** | 必须先 `cd /challenge/files` | 用**单个参数**搭配 `[]` 匹配 `file_b`、`file_a`、`file_s`、`file_h`，传给 `/challenge/run` | `cd /challenge/files` 后执行 `/challenge/run file_[bash]` |
| **第 4 关：`Matching paths with []`** | **留在家目录**，不要 `cd` | 用**单个参数**搭配 `[]` 直接展开出上述 4 个文件的**绝对路径**，传给 `/challenge/run` | `/challenge/run /challenge/files/file_[bash]` |

> [!NOTE]
> **细节观察**：官方特意挑了 `b`、`a`、`s`、`h` 四个字母（拼在一起正好是 `bash`！）。有趣的是，不管你方括号里写的是 `[bash]` 还是 `[abhs]`，Bash 展开后都会按字典序整齐输出 `file_a file_b file_h file_s`——因为方括号代表的是**无序字符集合**，展开顺序取决于排序规则而非你在括号里写的先后顺序。

---

## 三、多通配符、混合匹配与排除型通配（第 5–7 关精讲）

掌握了单个符号后，真正让命令行威力倍增的是把多个通配符像乐高积木一样拼接起来，以及学会用“反向排除”过滤噪声文件。

### 3.1 单参数多通配符（第 5 关：`Multiple globs`）

Bash 允许你在**同一个参数（word）**里任意放置多个通配符。来看官方讲义里极其经典的一行命令：

```bash
# 在根目录下匹配任何名字里包含连续字母 "fl" 的文件
cat /*fl*
```

典型终端输出（假设根目录下只有 `/flag` 符合且你有权限读取）：

```text
hacker@dojo:~$ cat /*fl*
pwn.college{...}
```

为什么 `/*fl*` 能命中 `/flag`？拆开来看：
- 开头的 `/` 锁定根目录；
- 第一个 `*` 匹配了**0 个字符**（空字符串！初学者常忘掉 `*` 可以匹配空串）；
- `fl` 精确匹配 `flag` 的前两个字母；
- 第二个 `*` 匹配剩余的 `ag`。

所以，`*X*` 就是 Linux 里表达**“文件名中任意位置包含 `X`”**的最短通用模板！

#### 第 5 关实操与通关思路（`Multiple globs`）

- **官方任务要求**：`/challenge/files` 里放着一批五花八门的文件。先 `cd /challenge/files`，再用**单个不超过 3 个字符、且包含两个 `*` 的参数**调用 `/challenge/run`，匹配目录里所有**名称包含字母 `p`** 的文件。
- **解法推演**：两个 `*` 占 2 个字符，中间夹一个 `p`，总长度恰好 3 个字符——正是 `*p*`！

```bash
# 进入目标目录，先 ls 观察，再用 echo 预览展开结果
cd /challenge/files
ls
echo *p*

# 确认无误后传给验证程序
/challenge/run *p*
```

---

### 3.2 混合多种通配符（第 6 关：`Mixing globs`）

现实工作中，我们经常需要把 `[]`、`?` 和 `*` 混搭在一个模式里，既做到精确筛选，又保持命令短小精悍。

#### 第 6 关实操与通关思路（`Mixing globs`）

- **官方任务要求**：依然在 `/challenge/files` 目录中，写出一个**不超过 6 个字符的单个通配参数**传给 `/challenge/run`，使其**只匹配** `challenging`、`educational`、`pwning` 这三个文件（不能混入目录里的其他干扰文件）。
- **解法推演**：面对这类“精准圈选子集”的任务，推荐三步观察法：
  1. 先 `ls` 看清全部文件名，找出目标文件与干扰文件的差异特征。
  2. 观察三个目标文件的首字母：`c`（challenging）、`e`（educational）、`p`（pwning）。如果目录里其他干扰文件都不以 `c`、`e`、`p` 开头，那么 `[cep]*` 刚好是 **6 个字符**（`[` `c` `e` `p` `]` `*`），完美符合长度限制！
  3. 先用 `echo [cep]*` 校验展开列表是不是不多不少恰好是这三个文件，再交给 `/challenge/run`。

```bash
cd /challenge/files
# 第一步：先看目录全貌
ls

# 第二步：用 echo 预览混合通配符的匹配结果
echo [cep]*

# 第三步：确认仅命中 challenging、educational、pwning 后运行通关
/challenge/run [cep]*
```

---

### 3.3 排除型通配符 `[!...]` 与 `[^...]`（第 7 关：`Exclusionary globbing`）

有时候，你要选的文件有几十个，不想选的只有两三个。逐个列举白名单太麻烦，这时就该祭出**黑名单（排除型通配符）**。

规则非常简单：只要方括号里的**第一个字符**是英文感叹号 **`!`**（POSIX 标准写法，所有 Unix/Linux Shell 通用，最推荐）或脱字符 **`^`**（Bash 等现代 Shell 借鉴正则表达式提供的等价写法），整个方括号的含义就立刻**取反**：

- `[pwn]`：匹配单个字符 `p`、`w` 或 `n`。
- `[!pwn]`（等价于 `[^pwn]`）：匹配**除了 `p`、`w`、`n` 之外的任意单个字符**。
- `[!pwn]*`：匹配所有**不以 `p`、`w`、`n` 开头**的任意非隐藏文件名！

来看一个小例子对比正面匹配与反向排除：

```bash
# 假设当前目录有 apple、banana、penguin、whale、ninja
# 注意：左侧打印提示含感叹号 !，在交互式 Bash 中用单引号包裹可避免触发历史展开
echo '白名单 [pwn]*  =>' [pwn]*
echo '黑名单 [!pwn]* =>' [!pwn]*
```

典型终端输出：

```text
白名单 [pwn]*  => ninja penguin whale
黑名单 [!pwn]* => apple banana
```

#### 第 7 关实操与通关思路（`Exclusionary globbing`）

- **官方任务要求**：进入 `/challenge/files`，将目录中所有**不以 `p`、`w`、`n` 开头**的文件作为参数传递给 `/challenge/run`。
- **解法命令**：

```bash
cd /challenge/files
# 先预览确认排除了所有 p/w/n 开头的文件
echo [!pwn]*

# 提交给验证程序获取 flag
/challenge/run [!pwn]*
```

> [!TIP]
> **逆向视角衔接 2：批量样本筛选与 CTF Bash 沙箱绕过**
> 1. **固件与二进制批量初筛**：解包路由器固件后，`lib/` 目录下常有上百个动态库和符号链接，用 `file lib*.so.[0-9]` 可以只检查带版本号的真实共享库；用 `ls [!.]*.elf` 或 `strings bin/[!t]*` 可以迅速排除噪声文件，批量定位核心程序。
> 2. **CTF 命令注入与无字母 Bash 绕过**：在后续 Web/Pwn/Misc 的受限命令执行题里，出题人有时会过滤掉字母 `c`、`a`、`t`、`f`、`l`、`g` 等关键词。由于 Bash 在执行命令名本身时**同样会做 Globbing 展开**，攻击者甚至可以不用任何字母，直接敲 `/???/??? /????` 或 `/???/c?t /fl?g`（`/bin/cat /flag`），让 Bash 自动把通配符展开成系统可执行路径并执行！今天练熟的 `?` 和 `[]`，日后看懂这类安全 Payload 时一眼就能秒懂。

---

## 四、精准提速与防误操作：Tab 自动补全（第 8–10 关精讲）

既然 Globbing 这么方便，为什么本模块的最后 3 关专门要教 **Tab 自动补全（Tab Completion）**？

原因有两个：**第一是效率，第二是安全。**

用 `*` 确实少敲字母，但它是“盲打”——你敲完回车才由 Shell 展开。如果是 `cat` 看看内容还好，万一是 `rm` 删文件，手滑多匹配了一个重要文件就彻底无法挽回。而 **Tab 补全** 会直接把真实存在的文件名、目录名或命令名**明文填进你的命令行输入框里**，按回车之前你亲眼能核对每一个字母，既快又稳！

### 4.1 单一候选的路径补全（第 8 关：`Tab completion`）

当你的输入前缀在目标目录下**只对应唯一一个匹配项**时，按下键盘左侧的 **`Tab`** 键，Bash 会瞬间把剩下的全部字符补齐。如果补全的目标是一个目录，Bash 还会贴心地在末尾自动补上一个斜杠 `/`，方便你接着往下一层目录继续按 `Tab`。

- **第 8 关通关思路（`Tab completion`）**：关卡在 `/challenge/` 下放了一个名字很长（如 `/challenge/pwncollege...`）的文件，不需要自己逐字拼写，也不必用 `*`，只需敲 `cat /challenge/pwn` 然后按一下 `Tab` 键，看着它自动补全出完整路径后再按回车即可读出 flag。

### 4.2 多重候选与双击 `Tab`（第 9 关：`Multiple options for tab completion`）

如果同一个前缀对应了**多个文件**（例如目录里有 `pwncollege-alpha`、`pwncollege-beta`、`pwncollege-flag`），按 `Tab` 会怎样？

Bash 的交互行为遵循一套非常优雅的状态流转，看下面这张 ASCII 交互推演图：

```text
[状态 1] 你输入前缀并按第 1 次 <Tab>：
hacker@dojo:~$ cat /challenge/files/p<Tab>
                       │
                       ▼  Bash 自动补全到所有候选的“最长公共前缀”（分歧点），然后停下！
[状态 2] 命令行自动变成：
hacker@dojo:~$ cat /challenge/files/pwncollege-█
                       │
                       ▼  你再按一次 <Tab>（也就是连按两次 Tab）！
[状态 3] Bash 在下方列出全部冲突候选项，并把光标原样放回输入框：
pwncollege-alpha   pwncollege-beta   pwncollege-flag
hacker@dojo:~$ cat /challenge/files/pwncollege-█
                       │
                       ▼  你补敲 1 个能区分它们的字符 f，再按 <Tab>！
[状态 4] 候选变成唯一，瞬间补全到位，直接回车执行：
hacker@dojo:~$ cat /challenge/files/pwncollege-flag
```

- **第 9 关通关思路（`Multiple options for tab completion`）**：`/challenge/files` 里塞了一批前缀相同但后续不同的文件。只需输入前缀按 `Tab` 推进到公共前缀处，**双击 `Tab`** 查看所有分支，继续敲 1–2 个区分字母再按 `Tab`，像走迷宫导航一样轻松定位目标文件并用 `cat` 读出 flag。

### 4.3 命令名的 Tab 补全（第 10 关：`Tab completion on commands`）

很多人以为 `Tab` 只能补全文件路径，其实当你的光标位于整行命令的**第一个词（命令名位置）**时，按下 `Tab` 键，Bash 会自动扫描你环境变量 `PATH` 覆盖的所有系统可执行目录（如 `/usr/bin`、`/bin` 等），帮你补全**可执行命令的名称**！

- **第 10 关通关思路（`Tab completion on commands`）**：关卡在系统命令路径里部署了一个以 `pwncollege` 开头、后面带随机后缀的可执行命令（形如 `pwncollege-xxxx`）。你在空白提示符下直接输入 `pwncollege`，按下 **`Tab`**，Bash 会自动把随机后缀补全完整，直接敲回车运行这个命令即可拿到 flag！

> [!TIP]
> **逆向视角衔接 3：用“命令双击 Tab”快速盘点逆向工具链**
> 在真实 Linux 逆向分析机（尤其是装了交叉编译工具链的嵌入式/IoT 逆向环境）里，工具名常常长到令人崩溃，比如 `aarch64-linux-gnu-objdump`、`mipsel-linux-gnu-readelf`、`arm-none-eabi-gdb`。老手从来不手敲这些名字——敲 `aarch64` 然后**双击 `Tab`**，不仅 0.5 秒补全命令，还能一眼列出这台机器上所有可用的 `aarch64-*` 逆向、汇编与调试工具！同样，在分析前敲 `gdb` 双击 `Tab` 或 `obj` 双击 `Tab`，也是极快摸清环境配置的实战习惯。

---

## 五、常见坑点与安全铁律（必读避坑指南）

通配符虽然好用，但因为它发生在命令执行之前，而且悄悄改动了参数数量，初学者极容易在这里翻车。下面 5 条坑点请务必牢记：

> [!WARNING]
> **高危避坑清单：使用通配符的 5 大致命陷阱**
>
> 1. **`rm` 手抖多敲一个空格 = 删光当前目录**：
>    想删掉所有 `.bak` 备份文件，本来要敲 `rm *.bak`，结果手滑敲成了 `rm * .bak`（`*` 和 `.bak` 中间多了空格）！Bash 会先展开独立的 `*`，把当前目录**所有文件**一起送给 `rm`，瞬间清空目录！
>    **黄金习惯**：凡是配合 `rm`、`mv`、`chmod` 等会修改或删除文件的命令使用通配符，**永远先用 `echo 模式` 或 `ls -d 模式` 预览展开结果**，亲眼确认列表无误后，再按方向键 `↑` 把 `echo` 改成 `rm`。
>
> 2. **把 Glob 交给 `find` 或 `grep` 时忘记加引号**：
>    假设你想用 `find` 递归搜索所有子目录里的 `.c` 源码文件，结果写了 `find . -name *.c`（没加引号）。如果当前目录刚好有 `main.c` 和 `util.c`，Bash 会先把它展开成 `find . -name main.c util.c`，`find` 立刻报错 `paths must precede expression`；如果当前目录恰好只有一个 `main.c`，更可怕——它不会报错，而是静默变成了只搜索名叫 `main.c` 的文件，漏掉子目录里其他所有 `.c` 文件！
>    **正确写法**：凡是要把通配符/正则模式交给目标程序**自己内部去匹配**的，必须用引号包住，例如 `find . -name "*.c"` 和 `grep "a*b" log.txt`。
>
> 3. **误以为 `*` 包含隐藏文件，或盲目执行 `rm -rf .*`**：
>    - `*` 默认不匹配 `.hidden` 这类点文件。
>    - 反过来，也**绝对不要**随意使用 `rm -rf .*` 或 `cp -r .*`！虽然较新的 Bash 5.2+（默认开启 `globskipdots`）会让 `.*` 跳过 `.` 和 `..`，但在 Bash 5.1 及更早版本或 `/bin/sh`（`dash`）中，`.*` 会把代表上级目录的 **`..`** 也一起展开出来，后果极其危险！跨 Shell 安全匹配隐藏文件的写法是 `.[!.]*`（以 `.` 开头、第二个字符不是 `.` 的文件）。
>
> 4. **引号规则与 `!` 历史展开冲突**：
>    - 用单引号 `'[!pwn]*'` 或双引号 `"[!pwn]*"` 包住通配符，都会**禁用路径通配展开**（通配符只有在引号之外才生效）。
>    - 更隐蔽的是：在交互式 Bash 终端中，双引号内部如果出现普通的 `!` 后跟字母（如 `echo "!pwn"` 或 `echo "hello!pwn"`），会触发 Bash 的**历史命令展开**并报错 `bash: !pwn: event not found`（Bash 4.3+ 对闭合的 `[!...]` 做了豁免，但双引号内普通的 `!字母` 仍会触发历史展开，因此打印含 `!` 的纯文本仍推荐使用单引号）。需要通配时，**不要给通配符加引号**；如果路径前缀含空格，只给空格部分加引号，通配符露在外面，如 `ls "my folder/"*.txt`。
>
> 5. **以连字符 `-` 开头的文件名引发“通配符参数注入”（Wildcard Injection）**：
>    如果目录里存在一个名为 `-l` 或 `-rf` 的怪异文件，当你执行 `ls *` 或 `rm *` 时，Bash 把它展开为 `ls -l ...` 或 `rm -rf ...`，命令会误以为这个文件名是你输入的命令行选项！
>    **防御铁律**：处理不可信目录（如刚解包的第三方压缩包、CTF 附件、恶意样本目录）时，使用 **`--`** 明确告诉命令“后面全是文件名，不再解析任何选项”（如 `ls -- *`、`rm -- *`），或者给通配符加上 `./` 路径前缀（如 `ls ./*`，因为 `./-l` 以 `.` 开头，绝不会被误当成选项）。

---

## 六、本地零门槛复现演练场

即便你此刻暂时没有登录 `pwn.college`，也可以直接在自己电脑的 Linux 终端（或 WSL / 虚拟机）中运行下面这套完整的本地演练脚本。它会在 `/tmp/luminarium_mod5` 下构建模拟靶场，带你一口气验证本模块前 7 关的核心通配效果，以及上面提到的“通配符参数注入”安全实验。

> [!NOTE]
> 在本机演练完后，别忘了到官方模块页 <https://pwn.college/linux-luminarium/globbing/> 逐关实操拿齐全部 10 枚在线关卡 flag（特别是第 8–10 关的交互式 Tab 补全，一定要亲手在交互终端里敲出肌肉记忆）。

```bash
# ============================================================
# pwn.college Linux Luminarium - Module 5 本地复现演练脚本
# 作用：模拟第 1-7 关的通配符场景 + 演示通配符参数注入与防御
# ============================================================

# 1. 清理旧实验目录并创建 3 个隔离场景目录
rm -rf /tmp/luminarium_mod5
mkdir -p /tmp/luminarium_mod5/basic /tmp/luminarium_mod5/mix /tmp/luminarium_mod5/inject

# ------------------------------------------------------------
# 场景 A：验证 *、?、[]、路径级 []、多通配符与排除通配（第 1-5、7 关）
# ------------------------------------------------------------
cd /tmp/luminarium_mod5/basic
touch file_a file_b file_c file_cc file_h file_s apple banana penguin whale ninja .hidden_flag

echo "--- [场景 A] * / ? / [] / 多通配符 / 排除通配 ---"
echo "file_*     =>" file_*
echo "nope_*     =>" nope_*
echo "file_?     =>" file_?
echo "file_??    =>" file_??
echo "file_[bash]=>" file_[bash]
echo "abs path   =>" /tmp/luminarium_mod5/basic/file_[bash]
echo '*p*        =>' *p*
echo '[!pwn]*    =>' [!pwn]*

# ------------------------------------------------------------
# 场景 B：验证混合通配 [cep]*（第 6 关）
# ------------------------------------------------------------
cd /tmp/luminarium_mod5/mix
touch challenging educational pwning awesome hacking fun linux

echo "--- [场景 B] 混合通配 [cep]* ---"
echo "[cep]*     =>" [cep]*

# ------------------------------------------------------------
# 场景 C：逆向与安全热身——通配符参数注入（Wildcard Injection）
# ------------------------------------------------------------
cd /tmp/luminarium_mod5/inject
# 注意创建 -l 文件时也要用 ./-l，防止 touch 把 -l 当成选项
touch ./-l alpha.elf beta.elf

echo "--- [场景 C] 通配符参数注入演示 ---"
echo "ls * 的实际效果（-l 被当成选项！）:"
ls *
echo "ls -- * 的安全效果（-- 终止选项解析）:"
ls -- *
echo "ls ./* 的安全效果（加 ./ 前缀）:"
ls ./*

# 2. 实验完毕，退回 /tmp 并干净删除临时目录
cd /tmp
rm -rf /tmp/luminarium_mod5
```

典型终端输出（在标准 Linux Bash 环境下实测结果）：

```text
--- [场景 A] * / ? / [] / 多通配符 / 排除通配 ---
file_*     => file_a file_b file_c file_cc file_h file_s
nope_*     => nope_*
file_?     => file_a file_b file_c file_h file_s
file_??    => file_cc
file_[bash]=> file_a file_b file_h file_s
abs path   => /tmp/luminarium_mod5/basic/file_a /tmp/luminarium_mod5/basic/file_b /tmp/luminarium_mod5/basic/file_h /tmp/luminarium_mod5/basic/file_s
*p*        => apple penguin
[!pwn]*    => apple banana file_a file_b file_c file_cc file_h file_s
--- [场景 B] 混合通配 [cep]* ---
[cep]*     => challenging educational pwning
--- [场景 C] 通配符参数注入演示 ---
ls * 的实际效果（-l 被当成选项！）:
-rw-rw-r-- 1 hacker hacker 0 Dec  5 02:53 alpha.elf
-rw-rw-r-- 1 hacker hacker 0 Dec  5 02:53 beta.elf
ls -- * 的安全效果（-- 终止选项解析）:
alpha.elf  beta.elf  -l
ls ./* 的安全效果（加 ./ 前缀）:
./alpha.elf  ./beta.elf  ./-l
```

仔细对比场景 C 的三段输出：执行 `ls *` 时，`-l` 竟然从文件名列表里“隐身”了，并强行把 `ls` 切换成了长列表详情模式！而一旦加上 `--` 或 `./` 前缀，`-l` 立刻恢复普通文件身份，不再具备任何命令行选项魔力。

---

## 课后动手小练习

### 练习 1：火眼金睛——预判 Bash 的实际展开结果

假设你的当前工作目录 `/tmp/proj` 中只有以下 4 个条目：
- `main.c`（普通文件）
- `.env`（隐藏文件）
- `src/`（子目录，里面存放着 `helper.c` 和 `crypto.c`）
- `README.md`（普通文件）

请在不运行命令的情况下，写出以下 4 条命令各自会发生什么（输出什么、或为什么产生意外）：
1. `echo *`
2. `echo *.py`
3. `find . -name *.c`
4. `find . -name "*.c"`

<details>
<summary>点击查看参考答案与解析</summary>

1. **`echo *`**：输出 `README.md main.c src`（顺序取决于本地语言排序规则，如 `LC_ALL=C` 或 `en_US.UTF-8`）。注意两点：`*` **不会匹配隐藏文件 `.env`**，也**不会深入 `src/` 内部**（不跨 `/`）。
2. **`echo *.py`**：输出字面文本 `*.py`。因为当前目录没有任何 `.py` 文件，Bash 在默认配置下**零匹配会原样保留模式本身**。
3. **`find . -name *.c`**：**暗藏逻辑 Bug！** 在 `find` 启动之前，Bash 先把没加引号的 `*.c` 展开成了当前目录唯一匹配的 `main.c`，于是实际执行的命令悄悄变成了 `find . -name main.c`！最终只会输出 `./main.c`，而**彻底漏掉了 `src/helper.c` 和 `src/crypto.c`**（如果当前目录原本有 2 个以上 `.c` 文件，`find` 甚至会直接报语法错误）。
4. **`find . -name "*.c"`**：**正确写法！** 双引号阻止了 Bash 提前展开，真正的模式字符串 `*.c` 被完好无损地送进 `find` 内部，由 `find` 递归匹配全部子目录，正确输出：

```text
./main.c
./src/helper.c
./src/crypto.c
```

</details>

### 练习 2：逆向工作目录精准筛选实战

你刚刚解包了一份嵌入式设备的固件目录，执行 `ls -a` 看到如下文件列表：

```text
.  ..  .config  boot_0.bin  boot_1.bin  boot_2.bin  boot_10.bin  kernel.elf  libc.so.6  libm.so.6  notes.txt  patch.bak
```

请为下面 4 个筛选需求，分别写出**单个最简洁的 Bash Glob 表达式**（不需要任何管道或 `grep`）：
1. 只匹配一位数编号的引导分区文件（`boot_0.bin`、`boot_1.bin`、`boot_2.bin`），**排除**两位数的 `boot_10.bin`。
2. 匹配所有的共享库文件 `libc.so.6` 和 `libm.so.6`，且不匹配其他任何文件。
3. 匹配目录中所有**不以 `b` 或 `l` 开头**的非隐藏文件（即 `kernel.elf`、`notes.txt`、`patch.bak`）。
4. 仅匹配扩展名为 3 个字母的非隐藏文件（提示：`.elf`、`.bin`、`.txt`、`.bak` 都是 3 字母扩展名，而 `.so.6` 末尾只有 1 位数字）。

<details>
<summary>点击查看参考答案与解析</summary>

1. **`boot_?.bin`** 或 **`boot_[0-9].bin`**：
   - `?` 和 `[0-9]` 都严格只匹配**单个字符**，因此都能精准命中 `boot_0.bin`、`boot_1.bin`、`boot_2.bin`，并自动排掉两位数字的 `boot_10.bin`（其中 `boot_[0-9].bin` 更严谨，可防止误匹配像 `boot_a.bin` 这样的字母文件）。
2. **`lib?.so.6`** 或 **`lib*.so.*`**（或更精确的 **`lib[cm].so.6`**）：
   - 利用单字符 `?` 或字符集 `[cm]` 可以将范围死死锁在 `libc.so.6` 和 `libm.so.6`。
3. **`[!bl]*`**（Bash 中也可写 `[^bl]*`）：
   - 排除型字符集 `[!bl]` 要求首字符不能是 `b` 或 `l`，后面的 `*` 匹配剩余任意字符；且前导 `.` 天然被跳过，因此 `.config` 也不会混进来，展开结果恰好是 `kernel.elf notes.txt patch.bak`。
4. **`*.???`**：
   - 最后一个点号后面跟三个 `?`，要求扩展名恰好为 3 个字符。`libc.so.6` 和 `libm.so.6` 的最后一个点后只有 `6`（1 个字符），所以会被排除，精准匹配 `boot_0.bin`、`boot_1.bin`、`boot_2.bin`、`boot_10.bin`、`kernel.elf`、`notes.txt`、`patch.bak`。

</details>

### 练习 3：逆向与安全热身——用 Python 亲眼观察 Bash 传给程序的真实 `argv`

为了彻底印证“通配符是 Bash 展开后再塞进程序 `argv` 里的”，请在你自己的 Linux 终端里做完这个 30 秒小实验：
1. 创建临时目录 `/tmp/argv_lab` 并进入，建 3 个空文件：`sample_1.bin`、`sample_2.bin`、`sample_3.bin`。
2. 分别运行以下两条 Python 单行命令（`sys.argv` 会原封不动打印程序收到的参数数组）：
   - `python3 -c 'import sys; print(sys.argv)' sample_*.bin`
   - `python3 -c 'import sys; print(sys.argv)' 'sample_*.bin'`
3. 对比两次输出的列表长度和内容，并在结束后删除 `/tmp/argv_lab`。

<details>
<summary>点击查看参考答案与解析</summary>

完整可运行实验命令如下：

```bash
# 1. 创建实验目录与样本文件
mkdir -p /tmp/argv_lab && cd /tmp/argv_lab
touch sample_1.bin sample_2.bin sample_3.bin

# 2. 不加引号：由 Bash 提前完成通配符展开
python3 -c 'import sys; print("无引号:", len(sys.argv), sys.argv)' sample_*.bin

# 3. 加上单引号：禁止 Bash 展开，把字面模式直接传给 Python
python3 -c 'import sys; print("单引号:", len(sys.argv), sys.argv)' 'sample_*.bin'

# 4. 清理实验目录
cd /tmp && rm -rf /tmp/argv_lab
```

**典型终端输出**：

```text
无引号: 4 ['-c', 'sample_1.bin', 'sample_2.bin', 'sample_3.bin']
单引号: 2 ['-c', 'sample_*.bin']
```

**核心结论**：
- **无引号时**：Bash 先把 `sample_*.bin` 展开为 3 个独立字符串，Python 进程的 `sys.argv` 长度为 4（`argv[0]` 是 `-c`，`argv[1..3]` 分别是三个真实文件名），Python 根本不知道你原本敲的是 `*`。
- **单引号时**：Bash 放弃展开，`sys.argv` 长度为 2，`argv[1]` 就是原汁原味的字符串 `'sample_*.bin'`。
- **逆向启示**：以后无论你是在命令行给 `gdb --args ./target ...` 传参，还是写 Python 逆向分析脚本接收文件模式，只要出现“参数数量莫名其妙暴增”或“通配符没按预期生效”，第一反应就是把 `sys.argv`（或 C 里的 `argc`/`argv`）打出来，检查到底是 **Bash 提前展开了**还是**引号挡住了展开**。

</details>

<!-- NEXT_STEP_NAV_START -->
---

> ⬅️ 上一课：[Digesting Documentation（研读文档与查阅手册）](./07-dojo-digesting-documentation.md) ｜ 📖 [本课目录](./README.md) ｜ ➡️ 下一课：[Practicing Piping（精通管道、重定向与进程数据流）](./09-dojo-practicing-piping.md)
