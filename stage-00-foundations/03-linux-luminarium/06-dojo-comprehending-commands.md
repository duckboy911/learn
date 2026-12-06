# 靶场模块 3：Comprehending Commands（掌握常用 Linux 命令）

> 📍 **当前位置**：[首页](../../README.md) › [🧭 通关向导](../../LEARNING-PATH.md) › [阶段 0](../README.md) › [0.3 Linux 命令行实操（Linux Luminarium）](./README.md) › 第 6 / 20 课

> | 项目 | 内容 |
> | :--- | :--- |
> | **所属阶段** | [阶段 0：通用打底——Python、计算机通识与 Linux](../README.md) |
> | **所属课程** | [0.3 Linux 命令行实操 — pwn.college Linux Luminarium](./README.md)（第 6 / 20 课） |
> | **原视频 / 课程链接** | [Linux Luminarium Dojo Module 3: Comprehending Commands（在线靶场模块）](https://pwn.college/linux-luminarium/commands/) |
> | **官方参考资料** | [pwn.college Linux Luminarium 总入口](https://pwn.college/linux-luminarium/) ｜ [视频课 2：The File System](./02-video-linux-luminarium-2-the-file-system.md) ｜ [视频课 3：Symbolic Links](./03-video-linux-luminarium-3-symbolic-links.md) |
> | **前置知识** | 已完成 [模块 1：Hello Hackers](./04-dojo-hello-hackers.md) 与 [模块 2：Pondering Paths](./05-dojo-pondering-paths.md)，理解命令行提示符、工作目录（`pwd`/`cd`）、绝对路径与相对路径 |
> | **资料溯源** | 基于 pwn.college Linux Luminarium 官方模块《Comprehending Commands》全部 15 个实操关卡正文与 GNU Coreutils / Findutils 标准行为系统编写 |

---

## 本节学习目标

学完并亲手练完本模块的全部关卡后，你将能够：

1. 熟练使用 `cat`、`grep` 与 `diff` 读取文件内容、从海量文本中精准检索目标字符串，并读懂逐行差异报告。
2. 熟练使用 `ls` 与 `ls -a` 探查目录结构、识别以英文句点 `.` 开头的隐藏文件，并能结合 `cd`、`ls`、`cat` 完成多层级目录追踪任务。
3. 准确区分并安全运用文件与目录管理五大基础命令：`touch`（新建空文件/刷新时间戳）、`rm`（永久删除）、`mv`（移动/重命名）、`cp`（复制）和 `mkdir`（创建目录）。
4. 掌握 `find` 的路径与名称检索语法，在不知道目标位于哪一层目录时快速定位文件。
5. 理解 Linux 符号链接（Symbolic Link）与硬链接（Hard Link）的底层区别，能正确写出 `ln -s TARGET LINK_NAME`，避免参数写反或相对路径断链。

---

## 核心英文术语对照表

> [!NOTE]
> Linux 命令几乎全部源自英文单词或缩写（例如 `cat` 来自 **cat**enate，`ls` 来自 **l**i**s**t）。记住每个命令背后的英文原词，比死记硬背字母组合高效十倍。

| 英文术语 | 中文含义 | 本课核心理解 |
| :--- | :--- | :--- |
| **Command** | 命令 | 告诉 Shell 要执行的具体程序名称，通常位于整行输入的最前面（如 `cat`、`grep`、`ls`） |
| **Argument** | 参数 | 跟在命令后面的操作对象，例如要读取的文件路径或要搜索的关键词 |
| **Option / Flag** | 选项 / 标志 | 以 `-` 或 `--` 开头的修饰开关，用来改变命令的默认行为（如 `ls -a`、`ln -s`） |
| **Concatenate** | 拼接 / 串联 | `cat` 命令的英文全称来源，本意是把多个文件的内容首尾相连并连续输出 |
| **Standard Input (stdin)** | 标准输入 | 程序默认接收键盘输入的通道；例如不带参数运行 `cat` 时，它会等待并回显你的终端输入 |
| **Needle in a Haystack** | 大海捞针 | 英文习语，官方用它形容“在十万行杂乱文本里用 `grep` 精确揪出一条目标记录” |
| **Diff / Unified Diff** | 差异比对 / 统一差异格式 | `diff` 输出的文本变更报告；默认用 `c`/`a`/`d` 标记，加上 `-u` 则输出现代补丁常用的 `+`/`-` 格式 |
| **Hidden File / Dotfile** | 隐藏文件 / 点文件 | Linux 中以 `.` 开头命名的文件或目录（如 `.bashrc`），普通 `ls` 不会显示，必须使用 `ls -a` |
| **Timestamp** | 时间戳 | 记录文件创建时间、最后修改时间（mtime）和最后访问时间（atime）的元数据，`touch` 可刷新它 |
| **Recursive** | 递归的 | 沿着目录树一层层深入所有子目录执行同一操作（如 `cp -r`、`rm -r`、`find` 默认行为） |
| **Inode** | 索引节点 | Linux 文件系统中记录文件实际元数据与磁盘数据块地址的唯一编号，文件名只是指向它的“门牌” |
| **Symbolic Link (Symlink)** | 符号链接（软链接） | 一种特殊文件，内部只保存另一个目标文件的路径字符串，类似快捷方式，由 `ln -s` 创建 |

---

## 一、模块全景：15 个关卡与 11 个高频核心命令

如果说模块 2（[Pondering Paths](./05-dojo-pondering-paths.md)）教会了你如何在 Linux 文件系统这张“地图”上辨认坐标和走路（`pwd`、`cd`），那么模块 3 **Comprehending Commands** 就是发给你一整套趁手的“基础工具箱”。

官方页面在开篇这样说明：本模块远不是 Linux 命令的全部清单，但它精选了后续整个学习旅程中最常用、最基础的一批核心命令。把官方的 **15 个关卡**按工作场景拆开，其实恰好对应四大类日常与逆向操作：

```mermaid
flowchart TD
    M["Comprehending Commands 15 关核心命令工具箱"] --> G1["1. 阅读、检索与比对"]
    M --> G2["2. 目录浏览与寻宝"]
    M --> G3["3. 增删改移文件与目录"]
    M --> G4["4. 全盘搜索与符号链接"]

    G1 --> C1["cat 读取与拼接（第 1-3 关）"]
    G1 --> C2["grep 关键词过滤（第 4 关）"]
    G1 --> C3["diff 逐行差异对比（第 5 关）"]

    G2 --> C4["ls 列出普通文件（第 6 关）"]
    G2 --> C5["ls -a 显示隐藏文件（第 11 关）"]
    G2 --> C6["cd + ls + cat 迷宫追踪（第 12 关）"]

    G3 --> C7["touch 创建空文件（第 7 关）"]
    G3 --> C8["rm 删除文件（第 8 关）"]
    G3 --> C9["mv 移动与重命名（第 9 关）"]
    G3 --> C10["cp 复制文件（第 10 关）"]
    G3 --> C11["mkdir 创建目录（第 13 关）"]

    G4 --> C12["find 递归寻文件（第 14 关）"]
    G4 --> C13["ln -s 创建符号链接（第 15 关）"]
```

在动手之前，先记住一条贯通全部 11 个命令的 **Linux 通用语法骨架**：

```text
命令名称  [选项 Options]  [参数 Arguments ...]
  │          │               │
  ▼          ▼               ▼
 grep       -n          "pwn.college"   /challenge/data.txt
 ls         -la         /challenge
 ln         -s          /flag           /home/hacker/not-the-flag
```

几乎所有命令都遵循“**命令名 + 可选的 `-选项` + 一个或多个操作目标（文件/目录/关键词）**”的格式，各部分之间用空格分隔。接下来，我们严格按照 pwn.college 官方关卡的脉络，逐组拆解底层原理、真实用法和通关要点。

---

## 二、文件内容读取、检索与差异对比：`cat`、`grep`、`diff`

这一组对应本模块最开始的 5 个关卡，解决的核心问题是：**怎么把文件里的内容看出来、从大文件里筛出来、以及把两个相似文件的不同之处找出来。**

### 2.1 `cat`：不只是“看文件”，更是“拼接文件”

- **对应关卡**：
  1. `cat: not the pet, but the command!`
  2. `catting absolute paths`
  3. `more catting practice`

很多初学者以为 `cat` 是“小猫”，其实它源自英文单词 **con`cat`enate（串联、拼接）**。它的核心功能有三种：

1. **传入 1 个文件路径**：直接把该文件的全部内容打印到终端。
2. **传入多个文件路径**：按参数从左到右的顺序，将多个文件内容首尾拼接后连续输出（甚至可以重复传入同一个文件）。
3. **不传任何参数**：直接执行 `cat` 时，程序会停下来等待你从键盘（标准输入 `stdin`）输入文字，你敲一行回车，它就原样吐回一行（按 `Ctrl + D` 发送文件结束符 EOF 即可退出）。

来看官方演示的多文件拼接效果（假设当前目录下已有 `myfile` 和 `yourfile`）：

```bash
# 1. 读取单个文件 myfile 的内容
cat myfile

# 2. 读取单个文件 yourfile 的内容
cat yourfile

# 3. 传入多个参数：把 myfile 和 yourfile 的内容按顺序拼接输出
cat myfile yourfile

# 4. 甚至可以重复拼接同一个文件
cat myfile yourfile myfile
```

典型终端输出：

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

#### 三道 `cat` 关卡的递进设计与通关要点

| 关卡名 | 官方核心设定 | 解法思路与命令 |
| :--- | :--- | :--- |
| **1. `cat: not the pet, but the command!`** | 靶场把 flag 复制成了你家目录（Shell 默认起点）下的 `flag` 文件 | 直接使用相对路径读取：`cat flag` |
| **2. `catting absolute paths`** | 不再把 flag 复制到家目录，而是直接让你拥有 `/flag` 的读权限 | 直接传入绝对路径：`cat /flag` |
| **3. `more catting practice`** | 靶场把 flag 放在一个很深的随机路径里，并**禁用 `cd` 命令** | 仔细查看启动关卡时终端打印的路径提示，不切换目录，直接 `cat /关卡给出的/绝对/路径` |

> [!NOTE]
> **pwn.college 的黄金常识**：第 2 关里官方特意留了一个 Fun Fact——在 pwn.college 几乎所有靶场挑战中，真正的 flag **永远**存放在根目录下的 `/flag` 里！只不过在普通实战关卡中，`/flag` 的权限被锁死（只有 `root` 可读），你平时无法直接 `cat /flag`，必须通过完成任务让具备特权的 `/challenge/...` 校验程序帮你读出它，或者在以后的安全漏洞课里利用漏洞读出它。

### 2.2 `grep`：在十万行日志里“大海捞针”

- **对应关卡**：第 4 关 `grepping for a needle in a haystack`

当一个文件只有几十行时，`cat` 一览无余；可如果像第 4 关那样，`/challenge/data.txt` 里足足塞了 **100,000 行**文本，直接 `cat` 只会看到屏幕疯狂滚屏，根本没法用肉眼找。

这时就轮到 Linux 文本检索之王 **`grep`**（全称 **G**lobal **R**egular **E**xpression **P**rint）登场了。它最基础的用法极其直白：

```bash
# 基本语法：grep 要搜索的字符串 目标文件路径
# 在 /challenge/data.txt 的十万行中，只筛选出包含 "pwn.college" 的那一行
grep pwn.college /challenge/data.txt
```

典型终端输出（`{...}` 代表每次启动关卡动态生成的随机字符串）：

```text
hacker@dojo:~$ grep pwn.college /challenge/data.txt
pwn.college{...}
```

官方特意给了提示：pwn.college 的 flag 永远以 `pwn.college` 开头，因此把 `pwn.college` 作为 `SEARCH_STRING` 交给 `grep`，不到一秒钟就能从十万行干扰项里把真正的 flag 精准揪出来。

除了这一关的基础用法，下面这几个 `grep` 高频选项在后续逆向与开发中几乎天天用到，建议顺手记牢：

```bash
# -n：在匹配行前面同时打印出“行号”，方便定位源码或日志位置
grep -n "pwn.college" /challenge/data.txt

# -i：忽略大小写（Ignore case），同时匹配 Flag、FLAG、flag
grep -i "flag" notes.txt

# -r：递归搜索整个目录下的所有文件（比如在大型源码仓库里搜某个函数名）
grep -rn "check_password" ./src/

# -v：反向匹配（Invert），过滤掉包含指定字符串的行（如去掉注释行或干扰日志）
grep -v "DEBUG" app.log
```

### 2.3 `diff`：像显微镜一样揪出两份文件的逐行差异

- **对应关卡**：第 5 关 `comparing files`

设想这样一个场景：你手里有两份高度相似的文件，每份都有上百行，内容几乎一模一样，只多了一行或改了一个单词。肉眼逐行核对不仅效率极低，而且极易看漏。

**`diff`** 命令专门用来**逐行比对两个文件的差异**，语法为 `diff <文件1> <文件2>`。初看 `diff` 的默认输出可能会有点发懵，其实它的格式非常有规律。我们直接拆解官方给出的两个经典示例：

#### 示例 A：某一行被修改（`c` = change）

```bash
# 准备两个仅有第 2 行不同的文件
cat file1
# 输出：
# hello
# world

cat file2
# 输出：
# hello
# universe

# 对比 file1（旧/左）与 file2（新/右）
diff file1 file2
```

终端输出与逐行解读：

```text
2c2          <-- 第 1 个文件的第 2 行，需要【修改 (c = change)】为第 2 个文件的第 2 行
< world      <-- "<" 表示出自【左边/第 1 个文件】的内容
---          <-- 分隔线
> universe   <-- ">" 表示出自【右边/第 2 个文件】的内容
```

#### 示例 B：新增了行（`a` = add）或删除了行（`d` = delete）

```bash
# old 只有 1 行 "pwn"，new 有 2 行 "pwn" 和 "college"
diff old new
```

终端输出与逐行解读：

```text
1a2          <-- 在第 1 个文件的第 1 行之后，【追加 (a = add)】第 2 个文件的第 2 行
> college    <-- ">" 表示这条新增内容来自第 2 个文件
```

如果你反过来写 `diff new old`，输出就会变成：

```text
2d1          <-- 将第 1 个文件的第 2 行【删除 (d = delete)】，使其对齐第 2 个文件的第 1 行
< college    <-- "<" 表示被删掉的这行来自第 1 个文件
```

回到第 5 关 `comparing files`：官方在 `/challenge` 下放了两个文件：
- `/challenge/decoys_only.txt`：包含 100 条假 flag；
- `/challenge/decoys_and_real.txt`：包含同样的 100 条假 flag，外加 1 条真正的 flag。

只需要一行 `diff` 命令就能直接把那条多出来的真 flag 拎出来：

```bash
# 比对只有假 flag 的文件和混入真 flag 的文件
diff /challenge/decoys_only.txt /challenge/decoys_and_real.txt

# 拓展：加上 -u（Unified Diff）参数，输出更现代、带上下文和 +/- 标记的差异视图
diff -u /challenge/decoys_only.txt /challenge/decoys_and_real.txt
```

典型输出（以具体关卡中真 flag 所在行号为准）：

```text
42a43
> pwn.college{...}
```

> [!TIP]
> **逆向视角衔接：`grep` 与 `diff` 是二进制分析与补丁对比的左膀右臂**
> 以后在逆向一个陌生 ELF 可执行程序时，你经常会用 `strings target_bin | grep -i "pass"` 从几万条提取出的字符串里瞬间定位密码校验提示；而当你面对“漏洞修复前”和“修复后”两个版本的反汇编代码或配置文件时，`diff -u old.asm new.asm`（以及进阶工具 BinDiff）能让你几秒钟就锁定开发者到底修补了哪一条跳转指令——这就是安全研究里著名的 **Patch Diffing（补丁比对，俗称“1-day 漏洞挖掘”）**。

---

## 三、目录浏览、隐藏文件与文件系统寻宝：`ls` 与综合实战

知道了怎么读文件，下一个现实问题是：**如果没人提前告诉你文件名，你怎么知道文件夹里藏了什么？** 第 6 关、第 11 关和第 12 关正是为了让你练成“摸黑探索陌生目录树”的本领。

### 3.1 `ls`：打开目录的“手电筒”

- **对应关卡**：第 6 关 `listing files`

**`ls`** 来自英文 **l**i**s**t（列出）。
- 不带参数运行 `ls`：列出**当前工作目录**下的可见文件与子目录。
- 带一个或多个目录路径运行 `ls /challenge`：列出指定目录下的内容。

来看官方示例与常用增强选项：

```bash
# 1. 列出 /challenge 目录下的文件（不切换当前目录）
ls /challenge

# 2. 不带参数：列出当前目录（通常是家目录 ~）下的可见内容
ls

# 3. 进阶常用：-l（long format）以长格式列出详细信息（权限、属主、大小、时间、名称）
ls -l /challenge

# 4. 进阶常用：-lh 中的 -h（human-readable）把字节大小显示为更易读的 K / M / G
ls -lh /challenge
```

典型终端输出：

```text
hacker@dojo:~$ ls /challenge
run
hacker@dojo:~$ ls
Desktop    Downloads  Pictures  Templates
Documents  Music      Public    Videos
```

在第 6 关 `listing files` 中，关卡通常会把可执行程序或目标文件改成一个你不认识的随机名字放在 `/challenge` 目录里。你只需要先 `ls /challenge` 看到它的真实文件名，再执行或读取它即可过关。

### 3.2 隐藏文件（Hidden Files / Dotfiles）与 `ls -a`

- **对应关卡**：第 11 关 `hidden files`

在 Windows 里，“隐藏文件”是靠勾选文件属性复选框实现的；而在 Linux/Unix 世界里，隐藏规则简单到令人发指——**只要文件或目录的名字以英文句点 `.` 开头，它就是隐藏文件！**

之所以设计这套机制，初衷是为了让用户的家目录保持整洁：像 `.bashrc`（Shell 启动配置）、`.profile`（环境变量配置）、`.ssh`（SSH 密钥目录）、`.git`（Git 仓库元数据）这类平时不需要手动翻看的配置文件，全都会被普通 `ls` 自动藏起来。

想要让所有隐藏文件无所遁形，只需给 `ls` 加上 **`-a`**（all，全部）：

```bash
# 默认 ls：看不到任何以 "." 开头的文件
ls /

# 加上 -a：显示所有文件，包括以 "." 开头的隐藏文件以及 "." 和 ".."
ls -a /

# 实战黄金组合：同时看隐藏文件和完整元数据（权限、大小、链接指向）
ls -la
```

`ls -la` 的典型输出结构如下：

```text
total 28
drwxr-xr-x 1 hacker hacker 4096 Dec  5 02:40 .
drwxr-xr-x 1 root   root   4096 Dec  5 02:30 ..
-rw-r--r-- 1 hacker hacker  220 Apr  4  2023 .bash_logout
-rw-r--r-- 1 hacker hacker 3771 Apr  4  2023 .bashrc
-rw-r--r-- 1 hacker hacker  807 Apr  4  2023 .profile
-rw-r--r-- 1 hacker hacker   36 Dec  5 02:40 .secret_flag
```

请注意上面输出头两行的 `.` 和 `..`：
- `.` 代表**当前目录本身**；
- `..` 代表**上一级父目录**。
它们本身也是以句点开头的特殊目录项，所以只有加了 `-a` 才会出现（如果你不想看到 `.` 和 `..`，只看真正的隐藏文件，可以用大写 `-A`，即 `ls -A`）。

在第 11 关 `hidden files` 中，目标文件或隐藏线索就以 `.` 开头藏在指定目录（如 `/` 或 `/challenge`）下。直接 `ls` 根本看不见它，但 `ls -a` 一照就立刻原形毕露，随后用 `cat` 读取（记得文件名开头的 `.` 也要原样敲进去，例如 `cat /.hidden_file`）即可过关。

### 3.3 综合实战：`An Epic Filesystem Quest`（史诗级文件系统寻宝）

- **对应关卡**：第 12 关 `An Epic Filesystem Quest`

这一关是前半程最有趣的一道综合验收题：靶场在整个 Linux 文件系统里铺设了一条由多个目录串联而成的“藏宝线索链”。每次启动环境，路径和线索文件名都可能变化，但通关方法论万变不离其宗——不断重复 **“四步探索循环”**：

```bash
# 第 1 步：进入线索指定的目录（最开始通常从根目录 / 开始）
cd /

# 第 2 步：用 ls -a 查看当前目录的所有文件（千万别漏掉隐藏文件！）
ls -a

# 第 3 步：找出看起来像线索的文件（例如 HINT、CLUE、NOTE 或隐藏的 .clue 等），用 cat 阅读
cat HINT

# 第 4 步：根据线索文字里的下一步提示，cd 到下一个目录（或检查隐藏文件），循环直到拿到 flag！
```

> [!TIP]
> **打这一关时一定要养成两个极佳习惯**：
> 1. **永远优先用 `ls -la` 而不是裸 `ls`**——迷宫中段常常会故意把下一条线索做成 `.` 开头的隐藏文件，只用 `ls` 会让你以为走到了死胡同；
> 2. **善用 `Tab` 键自动补全**——面对奇奇怪怪的长文件名或深层路径，敲前两三个字母就按 `Tab`，既省力又避免拼写错误。

---

## 四、文件与目录的“增、删、改、移”：`touch`、`rm`、`mv`、`cp`、`mkdir`

掌握了“看”和“找”，接下来第 7、8、9、10、13 关要练的是**动手修改文件系统状态**。这五个命令构成了 Linux 日常文件管理的绝对主力。

### 4.1 `touch`：创建空文件与刷新时间戳

- **对应关卡**：第 7 关 `touching files`

`touch` 字面意思是“轻触、摸一下”。它在不同情况下的行为非常优雅：
- **目标文件不存在时**：立刻创建一个大小为 `0` 字节的空文件。
- **目标文件已存在时**：**不会**清空或修改文件内容，仅仅把它的最后访问/修改时间戳（Timestamp）刷新为当前系统时间。

```bash
# 在 /tmp 目录下创建两个空文件（touch 支持一次传多个路径参数）
touch /tmp/pwn /tmp/college

# 用 ls -l 验证文件已创建且大小为 0 字节
ls -l /tmp/pwn /tmp/college
```

典型输出：

```text
-rw-r--r-- 1 hacker hacker 0 Dec  5 02:45 /tmp/college
-rw-r--r-- 1 hacker hacker 0 Dec  5 02:45 /tmp/pwn
```

在第 7 关 `touching files` 中，靶场会要求你在指定路径下创建若干个指定名字的空文件（例如 `/tmp/pwn`、`/tmp/college` 等，具体路径以关卡页面说明为准），创建完毕后运行校验程序 `/challenge/run` 即可通过。

### 4.2 `rm`：永久删除文件（没有回收站！）

- **对应关卡**：第 8 关 `removing files`

**`rm`** 是 **r**e**m**ove 的缩写，用来删除文件或目录：

```bash
# 删除当前目录下的 delete_me 文件
rm delete_me

# 一次删除多个文件
rm file1.txt file2.txt

# 递归删除一个非空目录及其内部的全部子文件（-r = recursive）
rm -r ./old_workspace
```

在 `removing files` 关卡中，系统会预先在你的家目录（或指定路径）放置一个不需要的文件（如 `delete_me`），用 `rm` 删掉它之后按关卡指示执行验证即可过关。

> [!WARNING]
> **高危避坑指南 1：Linux 的 `rm` 没有回收站！**
> 1. 图形界面里按 Delete 只是把文件挪进“回收站”，而命令行里的 `rm` 会直接调用系统的 `unlink()` 把目录项从磁盘索引中抹除——**执行完几乎无法靠“撤销”找回**。
> 2. 永远不要对来路不明的命令盲目复制粘贴 `rm -rf ...`（`-f` 表示强制且不询问），尤其要警惕变量为空或空格误敲导致的灾难（例如把 `rm -rf ./build` 不小心多敲了个空格变成 `rm -rf . /build`）。
> 3. 新手期如果不放心，可以加上 `-i`（interactive，交互确认）：`rm -i target.txt`，它会在真正删除前问你一句 `remove regular file 'target.txt'?`，输入 `y` 才删。

### 4.3 `mv` 与 `cp`：移动/重命名 vs 复制

- **对应关卡**：第 9 关 `moving files`、第 10 关 `copying files`

初学者最常对 Linux 产生的一个小困惑是：“怎么没有专门的 `rename`（重命名）命令？”答案是：**在 Linux 看来，“把文件 A 改名为 B”和“把文件 A 移动到路径 B”本质上是同一件事**，都由 **`mv`**（**m**o**v**e）一把梭完成！

而 **`cp`**（**c**o**p**y）则是完完整整克隆出一份新副本，原文件保持原封不动。两者的对比一目了然：

| 维度 | `mv <源> <目标>` | `cp <源> <目标>` |
| :--- | :--- | :--- |
| **核心语义** | 移动（剪切）或重命名 | 复制（拷贝） |
| **操作后源文件** | 原位置**消失** | 原位置**保留不变** |
| **同目录改名示例** | `mv old.txt new.txt` | `cp old.txt backup.txt`（得到两份内容相同的文件） |
| **移入/拷入目录示例** | `mv report.txt /tmp/` | `cp report.txt /tmp/` |
| **处理目录时** | 直接 `mv dir1 dir2` 即可 | **必须加 `-r`**：`cp -r dir1 dir2` |

来看这两个关卡的典型实操演示（注意：`mv` 和 `cp` 执行成功后默认静默无输出，在官方第 9 关与第 10 关中完成移动或复制后，**必须再运行校验程序 `/challenge/check`** 才能验证结果并打印 Flag；实际源路径与目标路径请以当关实时提示为准）：

```bash
# [第 9 关 moving files 示例] 将 /flag 移动到目标路径，再运行校验程序领取 flag
mv /flag /tmp/hack-the-planet
/challenge/check

# [第 10 关 copying files 示例] 将 /flag 复制到目标路径（典型目标路径同样为 /tmp/hack-the-planet，保留原文件），再运行校验程序
cp /flag /tmp/hack-the-planet
/challenge/check

# 拓展：如果要复制整个文件夹及其内部所有子文件，必须加上 -r（递归）
cp -r ./my_project ./my_project_backup
```

> [!WARNING]
> **高危避坑指南 2：`mv` 与 `cp` 默认会静默覆盖同名目标文件！**
> 假设 `/tmp/notes.txt` 里存着你辛辛苦苦写了三小时的逆向笔记，此时你执行了 `mv draft.txt /tmp/notes.txt` 或 `cp draft.txt /tmp/notes.txt`，Linux **不会弹任何确认提示**，会直接把原来的 `/tmp/notes.txt` 彻底覆盖掉！
> 养成在重要文件操作时加 `-i`（覆盖前询问）或 `-n`（不覆盖已有文件）的习惯，或者先用 `ls` 看一眼目标路径是不是已经存在同名文件。

### 4.4 `mkdir`：创建目录与递归建多层目录

- **对应关卡**：第 13 关 `making directories`

**`mkdir`** 是 **m**a**k**e **dir**ectory 的缩写，用于新建空文件夹：

```bash
# 1. 创建单层目录 /tmp/pwn
mkdir /tmp/pwn

# 2. 在新创建的目录里再建一个空文件 college
touch /tmp/pwn/college

# 3. 实用进阶：使用 -p（parents）一次性创建不存在的多级父目录，且目录已存在时不报错
mkdir -p /tmp/lab/stage0/samples/elf
```

在 `making directories` 关卡中，典型任务就是让你先用 `mkdir` 创建目标目录（例如 `/tmp/pwn`），再用 `touch` 在里面创建指定文件（例如 `/tmp/pwn/college`），随后运行 `/challenge/run` 验证目录树结构并领取 flag。

---

## 五、全盘搜索与符号链接：`find` 与 `ln -s`

来到本模块的最后两关（第 14 关与第 15 关），难度和含金量同时上了一个台阶——这两项技能在真实逆向工程、渗透测试与 Linux 漏洞利用中出场率极高。

### 5.1 `find`：不靠线索也能掘地三尺搜文件

- **对应关卡**：第 14 关 `finding files`

在前面第 12 关 `An Epic Filesystem Quest` 里，我们是顺着提示牌一层层 `cd` + `ls` 找过去的；可现实中遇到一个几百个目录组成的庞大文件系统（比如解包出来的物联网路由器固件），根本没有人给你留路标。

**`find`** 就是专门递归遍历整个目录树、按条件筛选文件的利器。它的基本语法是：

```text
find  [起始搜索目录]  [匹配条件]
```

如果什么参数都不给，直接敲 `find`，它会默认把**当前目录 `.` 及其所有子目录里的每一个文件和文件夹**全部列出来。而在实战中，我们最常配合 `-name`（按文件名匹配）和 `-type`（按文件类型过滤）使用：

```bash
# 1. 在整个根目录 "/" 下，精确搜索文件名叫做 "flag" 的文件
find / -name "flag"

# 2. 忽略文件名大小写搜索（-iname），例如同时匹配 Flag、flag、FLAG
find /tmp -iname "*flag*"

# 3. 结合 -type 过滤类型：f 表示普通文件（file），d 表示目录（directory），l 表示符号链接（link）
find /challenge -type f -name "*.txt"

# 4. 进阶小技巧：全盘搜索 "/" 时普通用户对很多系统目录没权限，屏幕会刷出大量 "Permission denied"
# 加上 "2>/dev/null" 可把报错信息丢进黑洞，只保留真正找到的结果（下一阶段的管道与重定向模块会详细讲原理）
find / -name "flag" 2>/dev/null
```

> [!TIP]
> **逆向视角衔接：固件分析与恶意样本排查第一剑**
> 当你用工具（如 `binwalk`）把一个嵌入式摄像头或路由器的固件解包成 `squashfs-root/` 目录后，里面动辄有几千个文件。逆向分析师拿到手的第一批命令往往就是：
> - `find squashfs-root -name "*.so*"`（找出所有动态链接库）
> - `find squashfs-root -type f -name "*httpd*"`（定位 Web 服务主程序）
> - `find squashfs-root -name ".*"`（排查是否藏有隐藏的后门脚本或配置文件）

### 5.2 符号链接（Symbolic Links）：`ln -s` 的底层原理与实战

- **对应关卡**：第 15 关 `Symbolic Links` / `linking files`

这是本模块最容易让新手写错、但同时又最关键的概念（也对应 [视频课 3：Symbolic Links](./03-video-linux-luminarium-3-symbolic-links.md) 的实操落地）。

要彻底搞懂“链接”，必须先看一眼 Linux 文件系统存放文件的两层结构：
- **目录项（Filename）**：你看到的文件名字和路径（比如 `/flag`）。
- **索引节点（Inode）与数据块（Data Blocks）**：真正存放文件内容和权限的地方，每个文件都有一个唯一的 inode 编号。

Linux 中有两种链接：

```mermaid
flowchart LR
    subgraph HL["硬链接 Hard Link (ln)"]
        F1["文件名 A (/tmp/orig)"] --> IN1["Inode #10086"]
        F2["硬链接 B (/tmp/hard)"] --> IN1
        IN1 --> D1["磁盘实际数据块"]
    end

    subgraph SL["符号链接 / 软链接 Symlink (ln -s)"]
        S1["符号链接 (/home/hacker/not-the-flag)"] -->|"内部仅存路径文本: /flag"| F3["目标路径 (/flag)"]
        F3 --> IN2["Inode #20042"]
        IN2 --> D2["磁盘实际数据块"]
    end
```

用最生活化的比喻来区分它们（这也是官方视频里的经典类比）：
- **硬链接（Hard Link，`ln TARGET LINK`）**：好比**同一套房子装了两扇前门和后门**。两个文件名平起平坐，直接指向同一个 inode。哪怕拆掉其中一扇门（`rm` 掉原文件），从另一扇门照样能进屋读到完好无损的数据（只有所有门都拆光，数据才会被释放）。但硬链接不能跨分区，通常也不能给目录建硬链接。
- **符号链接 / 软链接（Symbolic Link，`ln -s TARGET LINK`）**：好比**在门上贴了一张“快递请转寄到 XX 地址”的纸条**。软链接本身是一个独立的极小文件，里面记录的仅仅是目标文件的路径字符串（例如 `/flag`）。当任何程序试图打开这个软链接时，Linux 内核会自动顺着纸条上写的路径，透明地跳转到真正的目标文件去！但如果原文件被删除或改名，这张纸条就会指向空气，变成**悬空链接 / 断链（Dangling / Broken Symlink）**。

#### `ln -s` 的标准用法与验证

```bash
# 黄金语法：ln -s <真正存在的目标路径 TARGET> <你想新建的链接名字 LINK_NAME>
# 例如：创建一个名为 /home/hacker/not-the-flag 的符号链接，让它指向 /flag
ln -s /flag /home/hacker/not-the-flag

# 使用 ls -l 查看符号链接，注意首字母 "l" 和右侧的指向箭头 "->"
ls -l /home/hacker/not-the-flag
```

典型终端输出：

```text
lrwxrwxrwx 1 hacker hacker 5 Dec  5 02:50 /home/hacker/not-the-flag -> /flag
```

仔细看这一行 `ls -l` 的三个细节：
1. 最左侧第一个字符是 **`l`**（link），普通文件是 `-`，目录是 `d`。
2. 文件大小是 **`5`** 字节——数一下 `/flag` 这个字符串的长度：`/` `f` `l` `a` `g`，不多不少正好 5 个字节！这直接印证了“软链接里存的就是目标路径文本”。
3. 右侧明确用箭头 `->` 标出了它的指向：`/home/hacker/not-the-flag -> /flag`。

#### 第 15 关 `linking files` 的通关思路

在 `linking files` 关卡中，靶场程序（例如 `/challenge/catflag`）被硬编码为只去读取某个固定的路径（即 `/home/hacker/not-the-flag`），而你无法直接修改靶场程序，却对 `/home/hacker` 目录有写权限。于是只需要执行：

```bash
# 如果 /home/hacker/not-the-flag 已经存在，先用 rm 删除它（否则 ln 会报错 File exists）
rm -f /home/hacker/not-the-flag

# 建立指向 /flag 的符号链接
ln -s /flag /home/hacker/not-the-flag

# 运行靶场程序：当它按部就班打开 /home/hacker/not-the-flag 时，内核会自动把它重定向到 /flag！
/challenge/catflag
```

（注：具体关卡中的目标路径与校验程序名请以 pwn.college 关卡启动时的实时提示为准。）

> [!WARNING]
> **高频踩坑避坑指南 3：`ln -s` 与 `find` 的三大经典失误**
> 1. **把 `ln -s` 的两个参数写反！** 记忆口诀：**“和 `cp` / `mv` 顺序完全一致——先写已有的旧目标，再写要造的新名字”**（`cp 原文件 新文件`、`ln -s 原目标 新链接`）。写反成 `ln -s /home/hacker/not-the-flag /flag` 会报错权限不足或文件已存在。
> 2. **用相对路径建软链接导致断链！** 软链接里存的相对路径是**相对于软链接自己所在的目录**去解析的，而不是相对于你敲命令时的当前目录。例如你在家目录 `~` 里敲 `ln -s flag /tmp/my_link`，系统会去找 `/tmp/flag` 而不是 `~/flag`！**最佳实践：目标路径尽量一律写绝对路径（以 `/` 开头）**。
> 3. **给 `find -name` 传通配符忘记加引号！** 如果你在当前目录已有 `a.txt` 的情况下直接敲 `find /tmp -name *.txt`（不加引号），Shell 会抢在 `find` 运行前就把 `*.txt` 替换成 `a.txt`，导致实际执行的是 `find /tmp -name a.txt`！**最佳实践：凡是带 `*`、`?` 的 `-name` 模式，一律用双引号或单引号包起来**（如 `find /tmp -name "*.txt"`）。

除了用于打通靶场关卡，符号链接在真实 Linux 系统的底层架构和安全攻防中更是无处不在。

> [!TIP]
> **逆向视角衔接：系统里的动态链接库 `.so` 与符号链接劫持**
> 在你的 Linux 终端里跑一下 `ls -l /lib64/ld-linux-x86-64.so.2 /usr/lib/x86_64-linux-gnu/libz.so.1 /usr/bin/python3`，你会立刻看到真实世界里随处可见的符号链接：
> ```text
> lrwxrwxrwx 1 root root 44 Nov 19 02:33 /lib64/ld-linux-x86-64.so.2 -> ../lib/x86_64-linux-gnu/ld-linux-x86-64.so.2
> lrwxrwxrwx 1 root root 11 Oct 21 13:56 /usr/lib/x86_64-linux-gnu/libz.so.1 -> libz.so.1.3
> lrwxrwxrwx 1 root root 10 Nov 19 02:32 /usr/bin/python3 -> python3.12
> ```
> Linux 靠符号链接实现**库版本平滑升级**：程序编译时只依赖稳定名字 `libz.so.1`，系统升级到 `libz.so.1.3` 时只需改一下软链接指向，所有老程序无需重新编译。同时，在二进制安全领域，如果某个特权程序（如 root 权限的定时任务）不加检查就去读写 `/tmp` 下固定路径的文件，攻击者就能用你刚学会的 **`ln -s` 符号链接攻击（Symlink Attack）**诱导特权程序泄露敏感文件甚至覆盖系统配置！

---

## 六、pwn.college 在线实战指南与本地一键模拟沙盒

强烈建议你现在就打开 [Comprehending Commands 在线靶场](https://pwn.college/linux-luminarium/commands/)，登录账号后逐个点击 **Start**（使用网页内置 Terminal 或连接 SSH），把全部 15 个关卡亲手刷成绿色勾号！

如果你暂时无法访问在线靶场，或者想在自己的 Ubuntu / WSL2 Linux 终端里随时加练，下面是一段完整、安全的本地演练环境搭建脚本（全部限制在 `/tmp/luminarium_mod3` 内，不会碰你的任何个人文件）：

```bash
#!/usr/bin/env bash
# setup_mod3_lab.sh：在 /tmp/luminarium_mod3 中搭建模块 3 本地模拟演练场
set -euo pipefail

LAB="/tmp/luminarium_mod3"

# 1. 如果已有旧演练目录，先清理重建（仅限 /tmp 下的实验目录）
rm -rf "$LAB"
mkdir -p "$LAB/haystack" "$LAB/diff_lab" "$LAB/quest/alpha/beta/.gamma" "$LAB/clean_me"

# 2. 模拟第 4 关（grep）：生成 5000 行干扰文本，并在中间藏入一条模拟 flag
for i in $(seq 1 5000); do
    echo "line_${i}: random_noise_data_$(printf '%05d' "$i")" >> "$LAB/haystack/data.txt"
    if [ "$i" -eq 3456 ]; then
        echo "pwn.college{local_grep_practice_ok}" >> "$LAB/haystack/data.txt"
    fi
done

# 3. 模拟第 5 关（diff）：生成两份几乎相同的文件，只在第 2 份里多塞入一条真 flag
for i in $(seq 1 20); do
    echo "FAKE_FLAG{decoy_number_${i}}" >> "$LAB/diff_lab/decoys_only.txt"
    echo "FAKE_FLAG{decoy_number_${i}}" >> "$LAB/diff_lab/decoys_and_real.txt"
    if [ "$i" -eq 13 ]; then
        echo "pwn.college{local_diff_practice_ok}" >> "$LAB/diff_lab/decoys_and_real.txt"
    fi
done

# 4. 模拟第 11、12、14 关（隐藏文件 + 寻宝迷宫 + find）
echo "Clue 1: Go into ./alpha/beta and look carefully with ls -a!" > "$LAB/quest/HINT"
echo "pwn.college{local_quest_and_find_ok}" > "$LAB/quest/alpha/beta/.gamma/.hidden_flag"

# 5. 模拟第 8 关（rm）：准备一个待删除文件
echo "Please remove me!" > "$LAB/clean_me/delete_me"

echo "演练场已就绪！请进入目录开始练习：cd $LAB"
```

在终端保存并运行该脚本：

```bash
# 赋予脚本可执行权限并运行（或者直接 bash setup_mod3_lab.sh）
bash setup_mod3_lab.sh
```

典型终端输出：

```text
演练场已就绪！请进入目录开始练习：cd /tmp/luminarium_mod3
```

随后你可以在 `/tmp/luminarium_mod3` 里依次验证全部核心命令：

```bash
# 进入本地演练场
cd /tmp/luminarium_mod3

# 练习 grep：从 5001 行数据中带行号找出模拟 flag
grep -n "pwn.college" haystack/data.txt

# 练习 diff：找出 decoys_and_real.txt 多出的那一行
diff diff_lab/decoys_only.txt diff_lab/decoys_and_real.txt

# 练习 find：不靠线索，直接全目录搜出名字包含 "flag" 的隐藏文件
find . -name "*flag*"

# 练习 mkdir、touch、cp、mv、ln -s 与 ls -l
mkdir -p workspace/sub
touch workspace/sub/note.txt
cp workspace/sub/note.txt workspace/sub/note.bak
mv workspace/sub/note.bak workspace/note_moved.bak
ln -s /tmp/luminarium_mod3/quest/alpha/beta/.gamma/.hidden_flag workspace/flag_link
ls -l workspace/flag_link
cat workspace/flag_link

# 练习完毕后，先切出实验目录再清理，避免终端滞留在已删除目录中
cd /tmp && rm -rf /tmp/luminarium_mod3
```

典型验证输出：

```text
3457:pwn.college{local_grep_practice_ok}
13a14
> pwn.college{local_diff_practice_ok}
./quest/alpha/beta/.gamma/.hidden_flag
lrwxrwxrwx 1 hacker hacker 57 Dec  5 03:00 workspace/flag_link -> /tmp/luminarium_mod3/quest/alpha/beta/.gamma/.hidden_flag
pwn.college{local_quest_and_find_ok}
```

---

## 课后动手小练习

### 练习 1：一眼读懂 `diff` 输出并排查配置文件改动
假设你比对了一份程序修改前后的配置 `config_old.ini` 和 `config_new.ini`，执行 `diff config_old.ini config_new.ini` 后终端输出如下：

```text
3c3
< debug_mode=false
---
> debug_mode=true
7d6
< max_retry=3
10a10
> allow_guest=true
```

请在不运行命令的情况下，写出这三块差异分别代表什么含义：
1. `3c3` 表示什么？哪一行属于 `config_new.ini`？
2. `7d6` 表示 `max_retry=3` 是被新增了还是被删掉了？
3. `10a10` 表示发生了什么变化？如果想看带 `+`/`-` 标记和上下文的现代补丁格式，应该加什么选项？

<details>
<summary>点击查看参考答案与解析</summary>

1. **`3c3`（change）**：表示 `config_old.ini` 的第 3 行被**修改**成了 `config_new.ini` 的第 3 行。其中 `<` 指向左侧（第 1 个文件 `config_old.ini`）的旧内容 `debug_mode=false`，`>` 指向右侧（第 2 个文件 `config_new.ini`）的新内容 `debug_mode=true`。
2. **`7d6`（delete）**：表示 `config_old.ini` 的第 7 行 `max_retry=3` 在新文件中被**删除**了（删掉之后恰好对齐新文件的第 6 行）。
3. **`10a10`（add）**：表示在 `config_old.ini` 第 10 行之后，新文件**新增**了第 10 行 `allow_guest=true`（注意因为前面删了 1 行，新旧行号产生了偏移）。
4. **现代补丁格式选项**：使用 `diff -u config_old.ini config_new.ini`（Unified Diff），它会用 `-` 表示旧文件删去的行、用 `+` 表示新文件新增的行，并在前后附带 3 行上下文，这正是 `git diff` 默认采用的格式。

</details>

### 练习 2：为什么我的 `ln -s` 变成了断链？
一位同学正在 `/home/hacker` 目录下工作，家目录里有一个真实存在的文件 `secret.txt`。他想在 `/tmp` 目录下创建一个指向 `secret.txt` 的软链接 `/tmp/link_secret`，于是敲了下面两条命令：

```bash
cd /home/hacker
ln -s secret.txt /tmp/link_secret
cat /tmp/link_secret
```

结果 `cat` 却报错：`cat: /tmp/link_secret: No such file or directory`。
1. 请解释为什么会出现这个报错？
2. 请给出正确的修复命令（提示：注意先处理已存在的损坏软链接）。

<details>
<summary>点击查看参考答案与解析</summary>

1. **原因解析**：符号链接内部只是原封不动地保存了你传入的第一个参数字符串——在这里就是相对路径 `secret.txt`。当你访问 `/tmp/link_secret` 时，Linux 内核会**以符号链接自身所在的目录（`/tmp`）为基准**去拼接相对路径，于是它实际寻找的是 `/tmp/secret.txt` 而不是 `/home/hacker/secret.txt`！因为 `/tmp/secret.txt` 不存在，这个软链接就成了一条悬空断链（Dangling Symlink）。
2. **正确修复命令**：删掉损坏的软链接，并改用**绝对路径**重新创建：

```bash
# 先删除损坏的旧软链接（不会影响原文件）
rm /tmp/link_secret

# 目标路径务必使用绝对路径 /home/hacker/secret.txt
ln -s /home/hacker/secret.txt /tmp/link_secret

# 验证指向与内容
ls -l /tmp/link_secret
cat /tmp/link_secret
```

（进阶技巧：也可以用 `ln -sf /home/hacker/secret.txt /tmp/link_secret`，其中 `-f` 表示强制覆盖已存在的同名链接。）

</details>

### 练习 3：逆向热身——亲手对比硬链接与软链接的“删除原文件实验”
在自己 Linux 环境的 `/tmp/link_lab` 目录里，动手完成下面这个经典实验，并用 `ls -li`（`-i` 会打印每个文件对应的 **Inode 编号**！）观察底层变化：
1. 创建目录 `/tmp/link_lab` 并进入，写入一个原始文件 `origin.txt`（内容为 `ELF_MAGIC_7F454C46`）。
2. 为 `origin.txt` 分别创建一个硬链接 `hard.txt`（`ln`）和一个符号链接 `soft.txt`（`ln -s`，使用绝对路径）。
3. 执行 `ls -li`，观察三个文件的 inode 编号与第 3 列（硬链接计数）有什么不同。
4. 执行 `rm origin.txt` 删除原文件后，分别尝试 `cat hard.txt` 和 `cat soft.txt`，观察哪个还能读出数据、哪个失效了，并在结束后清理 `/tmp/link_lab`。

<details>
<summary>点击查看参考答案与解析</summary>

完整实验命令如下：

```bash
# 1. 创建实验目录并生成原始文件
mkdir -p /tmp/link_lab && cd /tmp/link_lab
echo "ELF_MAGIC_7F454C46" > origin.txt

# 2. 分别创建硬链接与绝对路径符号链接
ln origin.txt hard.txt
ln -s /tmp/link_lab/origin.txt soft.txt

# 3. 查看 inode 编号（第一列）和链接计数（第三列）
ls -li

# 4. 删除原文件 origin.txt，测试两个链接的存活状态
rm origin.txt
cat hard.txt
cat soft.txt || true

# 5. 清理实验目录
cd /tmp && rm -rf /tmp/link_lab
```

**典型终端输出与现象解析**：

```text
# 删除前的 ls -li 输出（inode 编号因磁盘而异，重点看是否相同）：
1310725 -rw-r--r-- 2 hacker hacker 19 Dec  5 03:10 hard.txt
1310725 -rw-r--r-- 2 hacker hacker 19 Dec  5 03:10 origin.txt
1310728 lrwxrwxrwx 1 hacker hacker 24 Dec  5 03:10 soft.txt -> /tmp/link_lab/origin.txt

# 删除 origin.txt 后：
ELF_MAGIC_7F454C46
cat: soft.txt: No such file or directory
```

- **核心结论**：
  - `origin.txt` 和 `hard.txt` 的 **Inode 编号完全相同**（示例中的 `1310725`），硬链接计数都是 `2`。删除 `origin.txt` 只是把计数从 `2` 减到 `1`，底层数据块纹丝不动，所以 `cat hard.txt` 依然能读出 `ELF_MAGIC_7F454C46`。
  - `soft.txt` 有自己独立的 Inode（示例中的 `1310728`），它只记录了路径文本 `/tmp/link_lab/origin.txt`。原路径一消失，`soft.txt` 就立刻失效报错。
- **逆向与取证启发**：在 Linux 应急响应与恶意软件分析中，有时攻击者会给恶意可执行文件创建硬链接或启动后立刻 `unlink` 删除磁盘上的原文件（进程仍在运行、文件句柄未关），理解“文件名只是指向 Inode 的入口”是看懂 Linux 内存驻留与 `/proc/<pid>/exe` 取证的关键基础。

</details>

<!-- NEXT_STEP_NAV_START -->
---

> ⬅️ 上一课：[Pondering Paths（深入理解 Linux 文件路径）](./05-dojo-pondering-paths.md) ｜ 📖 [本课目录](./README.md) ｜ ➡️ 下一课：[Digesting Documentation（研读文档与查阅手册）](./07-dojo-digesting-documentation.md)
