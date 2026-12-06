# 视频课 3：Linux Luminarium - 3  Symbolic Links（符号链接与硬链接）

> 📍 **当前位置**：[首页](../../README.md) › [🧭 通关向导](../../LEARNING-PATH.md) › [阶段 0](../README.md) › [0.3 Linux 命令行实操（Linux Luminarium）](./README.md) › 第 3 / 20 课

> | 项目 | 内容 |
> | :--- | :--- |
> | **所属阶段** | [阶段 0：通用打底——Python、计算机通识与 Linux](../README.md) |
> | **所属课程** | [0.3 Linux 命令行实操 — pwn.college Linux Luminarium](./README.md)（第 3 / 20 课） |
> | **原视频 / 课程链接** | [Linux Luminarium - 3  Symbolic Links（7:38）](https://www.youtube.com/watch?v=m55AtwjBXpE&list=PL-ymxv0nOtqqRAz1x90vxNbhmSkeYxHVC&index=1) |
> | **官方参考资料** | [pwn.college Linux Luminarium](https://pwn.college/linux-luminarium/) ｜ [Pondering Paths](https://pwn.college/linux-luminarium/paths/) ｜ [Comprehending Commands](https://pwn.college/linux-luminarium/commands/) ｜ [Perceiving Permissions](https://pwn.college/linux-luminarium/permissions/) |
> | **前置知识** | 已学习视频课 1（命令行基础）与视频课 2（Linux 文件系统树 `/`、绝对路径与相对路径、`cd` 与 `ls -l` 文件属性基础） |
> | **资料溯源** | 基于 pwn.college Linux Luminarium 视频课 3（Symbolic Links）、官方靶场模块讲义及 Linux 官方手册（`man 1 ln`、`man 7 symlink`）系统编写 |

---

## 本节学习目标

学完这一课，你将能够：

1. 从底层理解 Linux 文件系统中**目录项（Directory Entry）**、**索引节点（Inode）**与**物理数据块（Data Blocks）**的三层分离模型，破除“文件名就是文件本身”的直觉误区。
2. 清晰辨别**硬链接（Hard Link）**与**符号链接 / 软链接（Symbolic Link）**在 inode 编号、硬链接计数、跨文件系统、目录支持以及删除原文件后的核心差异。
3. 熟练使用 `ln`、`ln -s`、`ln -sfn`、`ls -li`、`stat`、`readlink`、`realpath` 与 `rm` / `unlink` 创建、检查、追踪与安全清理链接。
4. 彻底避开符号链接实操中最常见的**相对路径解析陷阱**、**悬空链接（Dangling Link）**、**循环链接（`ELOOP`）**以及目录软链接末尾斜杠误删事故。
5. 理解 Linux 内核自动解引用符号链接的机制，掌握 pwn.college 靶场中典型的**符号链接路径重定向**解题思路，并初步建立二进制逆向与系统安全中的“符号链接漏洞（Symlink Following）”防御意识。

---

## 核心英文术语对照表

> [!NOTE]
> 在后续 Linux 实操、pwn.college 靶场与二进制逆向调试中，报错信息（如 `No such file or directory`、`Too many levels of symbolic links`）以及系统调用文档都使用英文术语。先对照下表把核心概念一次理清。

| 英文术语 | 中文含义 | 本课核心理解 |
| :--- | :--- | :--- |
| **Symbolic Link (Symlink / Soft Link)** | 符号链接 / 软链接 | 一种特殊文件（类型标识 `l`），拥有独立 inode，其内容仅保存指向目标文件或目录的**路径文本** |
| **Hard Link** | 硬链接 | 目录中新增的另一条“文件名 → inode”映射记录，与原文件共享**同一个 inode** 和同一份磁盘数据 |
| **Inode (Index Node)** | 索引节点 | 磁盘上存放文件元信息（权限、属主、大小、时间戳、链接数、数据块地址）的核心数据结构，**不保存文件名** |
| **Directory Entry (Dentry)** | 目录项 | 目录内部存储的一条映射记录，将人类可读的文件名与对应的 inode 编号绑定在一起 |
| **Link Count** | 硬链接计数 | 记录有多少个目录项正指向同一个 inode；只有链接数归零且无进程打开该文件时，磁盘数据才会真正释放 |
| **Target / Referent** | 目标文件 / 被指对象 | 符号链接所指向的原始文件或目录路径（例如 `soft_link -> /flag` 中的 `/flag`） |
| **Dangling Link / Broken Link** | 悬空链接 / 断链 | 符号链接指向的目标路径不存在（已被删除、移动，或尚未创建），读取时会报错 `No such file or directory` |
| **Dereference / Follow Link** | 解引用 / 追踪链接 | 操作系统或程序在访问符号链接时，自动顺着内部保存的路径跳转到真正目标文件的过程 |
| **Canonical Path** | 规范绝对路径 | 展开所有 `.`、`..` 和多层符号链接后得到的唯一真实绝对路径，可用 `realpath` 或 `readlink -f` 获取 |
| **Circular Symlink (`ELOOP`)** | 循环符号链接 | 符号链接彼此首尾相指形成死循环（如 `a -> b -> a`），内核超出跳转上限后返回错误 `ELOOP` |
| **`lstat()` vs `stat()`** | 不解引用与解引用查询 | 两种 Linux 系统调用：`stat()` 返回符号链接最终目标的属性，`lstat()` 返回符号链接文件本身的属性 |
| **Symlink Attack / Redirection** | 符号链接攻击 / 路径重定向 | 利用程序自动解引用符号链接的特性，将程序原本要读写的无害路径重定向到敏感文件（如 `/flag`） |

---

## 一、Linux 文件的“真身”与“别名”：从文件系统树深入到 Inode

在上一课（视频课 2 *The File System*，也是后续第 5 课 **Pondering Paths** 实战模块的前置导学）中，我们建立了 Linux 文件系统的第一层认知：整个文件系统是一棵以根目录 `/` 为起点的倒挂树，目录下面嵌套目录和文件，例如 `/pwn` 或 `/challenge/run` 都是从 `/` 出发、用 `/` 分隔每一层目录名的**绝对路径（Absolute Path）**。

同时，在上一课用 `ls -l` 查看文件详情时，我们已经见过了最常见的两类文件输出：

```text
-rw-r--r-- 1 hacker hacker    0 May 22 13:42 college_file
drwxr-xr-x 2 hacker hacker 4096 May 22 13:42 pwn_directory
```

在后续第 14 课的 **Perceiving Permissions** 官方讲义中，也会特别针对这一输出埋下一个伏笔：

> *"The first character of each line represents the file type. In `pwn_directory`'s case, the `d` indicates that it's a directory, and in `college_file`'s case, the `-` represents that it's a normal file. There are other types as well, and you will encounter some of them later in your pwn.college journey."*

今天，我们就要揭开 Linux 中最常见、也是黑客与逆向工程师每天都要打交道的第三种文件类型——以字母 **`l`** 开头的 **Symbolic Link（符号链接）**，以及它背后的底层文件系统架构。

### 1.1 颠覆直觉的真相：文件名并不属于文件本身

很多从 Windows 转来的初学者会默认：“一个文件 = 文件名 + 文件内容，它们打包存放在一起。”

但在 Linux（以及所有类 Unix 系统）的文件系统里，**文件名**和**文件本身的数据**是彻底拆分开的！一个文件在磁盘上实际上由三部分协同构成：

1. **目录项（Directory Entry）**：目录本身就像一张“通讯录表格”，里面只记录两列关键信息——`文件名` 和它对应的 `Inode 编号`。
2. **索引节点（Inode）**：每个文件都有一个唯一的编号（Inode Number，在同一分区内唯一）。Inode 里存放着这个文件的所有**元信息（Metadata）**：文件类型、读写执行权限、所有者（UID/GID）、文件字节大小、修改时间戳、**硬链接计数（Link Count）**，以及指向真正数据块的磁盘指针。**注意：Inode 里面不存文件名！**
3. **数据块（Data Blocks）**：磁盘上真正存放文件正文内容（字节序列）的区域。

正因为“文件名”和“文件内容”之间隔了一层 **Inode**，Linux 就能自然地支持两种截然不同的“多路径访问同一份数据”的机制：

- **硬链接（Hard Link）**：在目录通讯录里再写一行新名字，直接指向**同一个 Inode 编号**。两个名字地位完全平等，都是这份数据的“真身入口”。
- **符号链接 / 软链接（Symbolic Link）**：创建一个**全新的、独立的小文件**（拥有自己的新 Inode），它的数据块里不存原文件正文，而是只存一串**路径文本**（比如 `"origin.txt"` 或 `"/flag"`）。当你访问这个小文件时，Linux 内核会帮你按图索骥，顺着路径文本跳转到真正的目标。

```mermaid
flowchart LR
    subgraph Dir["目录项表 (Directory Entries)"]
        D1["origin.txt -> Inode 1324905"]
        D2["hard_link.txt -> Inode 1324905"]
        D3["soft_link.txt -> Inode 1325039"]
    end

    subgraph Inodes["索引节点区 (Inodes)"]
        I1["Inode 1324905（普通文件 - ，硬链接数 2）"]
        I2["Inode 1325039（符号链接 l ，硬链接数 1，大小 10 字节）"]
    end

    subgraph Data["物理数据块 (Data Blocks)"]
        B1["正文数据：hello pwn.college"]
        B2["目标路径字符串：origin.txt"]
    end

    D1 --> I1
    D2 --> I1
    I1 --> B1

    D3 --> I2
    I2 --> B2
    B2 -. "按路径名重新查找" .-> D1
```

请盯着上面这张图思考 10 秒钟：一旦你看懂了这张图，关于硬链接和软链接的所有特性、限制和奇异现象，全都能靠逻辑直接推导出来，根本不需要死记硬背！

---

## 二、硬链接与软链接的本质区别：动手实验逐项验证

纸上得来终觉浅。现在请你打开自己的 Linux 终端（或 pwn.college 在线终端），跟着下面的实验一步步敲一遍，亲眼观察硬链接和软链接在 `ls -li`、`file`、`stat` 和 `rm` 下的真实表现。

### 2.1 创建实验环境与两种链接

我们使用 `ln`（**l**i**n**k 的缩写）命令来创建链接：
- **不加选项** `ln <目标> <链接名>`：创建**硬链接**。
- **加上 `-s`**（`--symbolic`）`ln -s <目标> <链接名>`：创建**符号链接（软链接）**。

```bash
# 1. 创建独立的实验目录并进入，避免弄乱家目录
mkdir -p ~/symlink_lab
cd ~/symlink_lab

# 2. 创建一个普通文本文件 origin.txt（内容 17 字符 + 1 个换行符 = 18 字节）
echo "hello pwn.college" > origin.txt

# 3. 为 origin.txt 创建一个硬链接 hard_link.txt
ln origin.txt hard_link.txt

# 4. 为 origin.txt 创建一个符号链接（软链接）soft_link.txt
ln -s origin.txt soft_link.txt

# 5. 使用 ls -li 查看详细信息（-l 显示长格式，-i 在最左侧显示 Inode 编号）
ls -li
```

典型终端输出（Inode 编号、用户名和日期会随你的机器不同而变化，关注结构与数值规律）：

```text
total 8
1324905 -rw-rw-r-- 2 hacker hacker 18 Dec  5 02:44 hard_link.txt
1324905 -rw-rw-r-- 2 hacker hacker 18 Dec  5 02:44 origin.txt
1325039 lrwxrwxrwx 1 hacker hacker 10 Dec  5 02:44 soft_link.txt -> origin.txt
```

这一小段 `ls -li` 输出信息量巨大，我们逐列拆解：

1. **第 1 列（Inode 编号）**：
   - `origin.txt` 和 `hard_link.txt` 的 Inode 编号**完全一致**（都是 `1324905`）！它们在内核眼里就是同一个文件的两个名字。
   - `soft_link.txt` 拥有一个**截然不同的 Inode 编号**（`1325039`），证明它是一个独立存在的文件。
2. **第 2 列首字符（文件类型）**：
   - `origin.txt` 与 `hard_link.txt` 都是 `-`（普通文件，Regular File）。
   - `soft_link.txt` 的首字符是 **`l`**，代表 **Symbolic Link**！并且末尾会用 `-> origin.txt` 标明它指向的目标路径。
3. **第 3 列（硬链接计数 Link Count）**：
   - `origin.txt` 和 `hard_link.txt` 的数字从 `1` 变成了 **`2`**，因为现在有两个目录项同时指向 `Inode 1324905`。
   - `soft_link.txt` 的链接计数仍是 `1`，而且**创建软链接并不会增加 `origin.txt` 的链接计数**。
4. **第 6 列（文件大小，单位：字节）**：
   - `origin.txt` 和 `hard_link.txt` 都是 `18` 字节（`"hello pwn.college\n"` 的长度）。
   - 为什么 `soft_link.txt` 的大小恰好是 **`10` 字节**？数一下字符串 `origin.txt` 的字符个数：`o-r-i-g-i-n-.-t-x-t`，不多不少正好 10 个字节！因为符号链接保存的就是这段路径字符串本身。

用 `file` 和 `stat` 进一步验证：

```bash
# file 命令可以快速辨认文件真实类型
file origin.txt hard_link.txt soft_link.txt

# stat 命令可以查看 Inode 级别的完整元信息
stat soft_link.txt
```

典型终端输出：

```text
origin.txt:    ASCII text
hard_link.txt: ASCII text
soft_link.txt: symbolic link to origin.txt
  File: soft_link.txt -> origin.txt
  Size: 10        	Blocks: 0          IO Block: 4096   symbolic link
Device: 8,3	Inode: 1325039     Links: 1
Access: (0777/lrwxrwxrwx)  Uid: ( 1000/  hacker)   Gid: ( 1000/  hacker)
```

> 细心的读者可能注意到了 `Blocks: 0`：因为 `origin.txt` 路径很短（小于 60 字节），现代 Linux 文件系统（如 ext4）会使用“快速符号链接（Fast Symlink）”优化，直接把这段短字符串塞进 Inode 结构体内部，连额外的数据块都不需要分配！

### 2.2 同步修改与“删除原文件”生死测试

接下来做两个最关键的实验：通过链接写入内容，以及删掉最初的 `origin.txt`。

```bash
# 1. 通过硬链接向文件末尾追加一行文字
echo "line 2" >> hard_link.txt

# 2. 通过软链接读取内容：你会看到两行内容都出现了！
cat soft_link.txt

# 3. 现在删除最初创建的 origin.txt
rm origin.txt

# 4. 再次观察目录里剩下的两个文件
ls -li

# 5. 分别尝试读取硬链接和软链接
cat hard_link.txt
cat soft_link.txt
```

典型终端输出：

```text
hello pwn.college
line 2
total 4
1324905 -rw-rw-r-- 1 hacker hacker 25 Dec  5 02:44 hard_link.txt
1325039 lrwxrwxrwx 1 hacker hacker 10 Dec  5 02:44 soft_link.txt -> origin.txt
hello pwn.college
line 2
cat: soft_link.txt: No such file or directory
```

看看发生了什么惊人的分化：

- **对硬链接而言**：执行 `rm origin.txt` 本质上调用的是系统调用 `unlink("origin.txt")`——它并没有立刻抹除磁盘数据，只是把目录项 `origin.txt` 删掉，并把 `Inode 1324905` 的链接计数从 `2` 减到 `1`。只要计数还大于 `0`，数据就安然无恙，`hard_link.txt` 照常可读可写！只有当你把最后一个硬链接也删掉（计数降为 `0`），且没有任何运行中的进程还持有该文件句柄时，内核才会真正回收磁盘空间。
- **对软链接而言**：`soft_link.txt` 内部死死记着路径字符串 `"origin.txt"`。当 `origin.txt` 消失后，顺着路径名再也找不到任何东西，`soft_link.txt` 就变成了一个**悬空链接（Dangling Link / Broken Link）**（在很多彩色终端里会闪烁或标红警告），读取它时系统直接报错 `No such file or directory`。

### 2.3 硬链接 vs 符号链接核心对比速查表

| 对比维度 | 硬链接（Hard Link） | 符号链接 / 软链接（Symbolic Link） |
| :--- | :--- | :--- |
| **创建命令** | `ln <目标> <链接名>` | `ln -s <目标> <链接名>` |
| **底层指向对象** | 直接指向目标的 **Inode 编号** | 存储目标的**路径字符串** |
| **是否拥有独立 Inode** | 否（与原文件共享同一个 Inode） | 是（拥有全新的独立 Inode） |
| **`ls -l` 首字符类型** | `-`（与普通文件外观无异） | `l`（并在末尾显示 `-> 目标路径`） |
| **对原文件链接计数的影响** | 使链接计数 `+1` | 不影响原文件的链接计数 |
| **删除原文件名后的表现** | **完全不受影响**，数据依然完好 | **立即失效**，变为悬空链接（Dangling Link） |
| **能否指向目录** | **不能**（防止文件系统树出现目录环路导致递归死循环） | **可以**（广泛用于目录快捷入口与版本切换） |
| **能否跨文件系统/分区** | **不能**（Inode 编号只在单个文件系统内唯一） | **可以**（路径文本可以指向任意挂载点） |
| **能否指向尚不存在的文件** | **不能**（创建时目标 Inode 必须存在） | **可以**（允许预先创建，等待目标稍后生成） |
| **现实使用频率** | 较少（主要用于备份系统快照如 `rsync`） | **极高**（系统命令、动态库版本、容器、靶场随处可见） |

> [!TIP]
> **逆向视角衔接（Linux 系统里无处不在的真实符号链接）**：在开始二进制逆向与动态调试之前，你可以立刻用 `ls -l` 观察真实 Linux 系统中三类最经典的符号链接场景：
> 1. **命令解释器与版本切换**：运行 `ls -l /bin/sh /usr/bin/python3 /usr/bin/awk`，你会看到类似 `/bin/sh -> dash`、`/usr/bin/python3 -> python3.12`，甚至是两跳链式链接 `/usr/bin/awk -> /etc/alternatives/awk -> /usr/bin/mawk`。在 Pwn/逆向写 exploit 调用 `system()` 时，`/bin/sh` 究竟指向 `dash` 还是 `bash` 会直接影响脚本行为！
> 2. **动态链接库（`.so`）版本管理**：运行 `ls -l /lib/x86_64-linux-gnu/libz.so*`，你会看到 `libz.so -> libz.so.1.3` 和 `libz.so.1 -> libz.so.1.3`。ELF 可执行文件只记录大版本名（`SONAME`，如 `libz.so.1`），加载器靠软链接自动找到最新小版本实现无缝升级。
> 3. **内核虚拟进程视图 `/proc/self/exe`**：运行 `ls -l /proc/self/exe`，输出是 `/proc/self/exe -> /usr/bin/ls`（因为此刻查询的是 `ls` 进程自己）。在 Linux 恶意软件分析与取证中，即使病毒删掉了磁盘上的可执行文件，我们依然可以通过 `/proc/<PID>/exe` 和 `/proc/<PID>/fd/` 里的符号链接把仍在内存中运行的二进制样本完整提取（dump）出来！

---

## 三、精通 `ln -s` 与符号链接的日常实操工具箱

实际工作中 95% 以上打交道的都是符号链接。下面把最实用的一套命令组合一次性掌握扎实。

### 3.1 参数顺序黄金记忆法

初学者用 `ln -s` 最常犯的错误就是把两个参数写反。记住一句话就能永不混淆：

```text
ln -s  <TARGET 真实目标>  <LINK_NAME 新建的软链接名字>
```

它的参数顺序与 `cp <源> <目标>`、`mv <源> <目标>` **完全一致**——**先写已经存在（或将要指向）的原物，再写你要新造出来的名字**。

- 正确示例：我想新建一个叫 `my_shortcut` 的快捷方式，让它指向 `/etc/passwd`：
  ```bash
  ln -s /etc/passwd my_shortcut
  ```
- 如果省略第二个参数 `<LINK_NAME>`，则会在当前目录创建一个与目标同名的软链接：
  ```bash
  # 在当前目录创建 passwd -> /etc/passwd
  ln -s /etc/passwd
  ```

### 3.2 安全替换已有软链接：`ln -sfn`

如果 `current_app` 这个软链接已经存在（指向 `v1`），现在你想把它改成指向 `v2`，直接执行 `ln -s v2 current_app` 会报错 `File exists`，或者如果 `current_app` 是目录软链接，还会一不小心跑到 `v1` 目录里面新建一个叫 `v1/v2` 的嵌套链接！

生产环境和运维脚本中的标准写法是三连选项 **`ln -sfn`**：

```bash
# 创建两个模拟版本目录
mkdir -p ~/symlink_lab/v1 ~/symlink_lab/v2

# 首次创建指向 v1 的目录软链接
ln -s ~/symlink_lab/v1 ~/symlink_lab/current

# 查看当前指向
ls -ld ~/symlink_lab/current

# 安全切换指向 v2：
# -s (--symbolic)       创建符号链接
# -f (--force)          若目标链接名已存在，先强制移除旧链接
# -n (--no-dereference) 若旧链接指向的是一个目录，把旧链接当作普通文件替换，而不是钻进那个目录里面！
ln -sfn ~/symlink_lab/v2 ~/symlink_lab/current

# 再次查看，已干净切换到 v2
ls -ld ~/symlink_lab/current
```

典型终端输出：

```text
lrwxrwxrwx 1 hacker hacker 27 Dec  5 02:50 /home/hacker/symlink_lab/current -> /home/hacker/symlink_lab/v1
lrwxrwxrwx 1 hacker hacker 27 Dec  5 02:50 /home/hacker/symlink_lab/current -> /home/hacker/symlink_lab/v2
```

### 3.3 追踪多层软链接：`readlink` 与 `realpath`

当遇到像 `/usr/bin/awk -> /etc/alternatives/awk -> /usr/bin/mawk` 这样的多层嵌套软链接时，靠 `ls -l` 一层层肉眼翻找非常低效。Linux 提供了两个专职追踪工具：

```bash
# 1. readlink（不加参数）：只打印该软链接内部保存的原始单跳目标文本
readlink /usr/bin/awk

# 2. readlink -f（--canonicalize）：沿着整条链路一直追到底，输出最终真实文件的绝对路径
readlink -f /usr/bin/awk

# 3. realpath：与 readlink -f 效果等价，语义更直观，也会解析 "." 和 ".."
realpath /usr/bin/awk

# 4. stat 默认不解引用（等同 lstat）；加上 -L (--dereference) 才查看最终目标的属性
stat -L /usr/bin/awk | head -n 3
```

典型终端输出：

```text
/etc/alternatives/awk
/usr/bin/mawk
/usr/bin/mawk
  File: /usr/bin/awk
  Size: 162168    	Blocks: 320        IO Block: 4096   regular file
```

### 3.4 解开 `lrwxrwxrwx` 权限迷思（衔接 Perceiving Permissions）

在查看 `ls -l` 时，你肯定注意到了一个奇怪的现象：**每一个符号链接的权限位永远显示为 `lrwxrwxrwx`（八进制 `0777`，所有人可读可写可执行）**！哪怕它指向的是只有 `root` 才能读的 `/etc/shadow` 或 `/flag`，软链接本身依然显示 `lrwxrwxrwx`。

这是否意味着任何人只要给 `/flag` 建一个软链接就能偷看 `/flag` 呢？**绝对不是！**

- 在 Linux 上，**符号链接本身的权限位完全不参与访问控制**（内核之所以统一显示 `rwxrwxrwx`，只是一种历史兼容约定）。
- 真正决定你能否读、写、执行该文件的，是**符号链接最终指向的真实目标文件本身的权限**，以及沿途所有父目录的执行（`x`，进入目录）权限。
- 顺带一提，如果你对符号链接执行 `chmod 600 soft_link`，Linux 会自动解引用，实际修改的是**原目标文件**的权限，软链接自身依然保持 `lrwxrwxrwx`！

### 3.5 安全删除符号链接

想撤掉一个符号链接，使用 `rm` 或专用命令 `unlink` 即可，**删除符号链接绝不会影响原目标文件**：

```bash
# 方式 1：使用 rm（删除单个软链接，无论它指向文件还是目录，都不要加 -r，也不要加末尾斜杠）
rm ~/symlink_lab/current

# 方式 2：使用更克制的 unlink（一次只能删一个路径，且拒绝删除真实目录，误操作风险更低）
unlink ~/symlink_lab/soft_link.txt
```

### 3.6 实测对比：相对路径软链接为什么经常断链？

在创建符号链接时，有一个让无数 Linux 新手困惑的“反直觉规则”：**`ln -s <相对路径> <链接位置>` 中的相对路径，不是以你执行命令时所在的 `pwd` 为起点，而是以“符号链接文件本身最终所在的目录”为起点解析的！**

动手复现一次就能彻底记住：

```bash
# 准备一个文件 real.txt 和一个子目录 sub/
mkdir -p ~/symlink_lab/sub
echo "secret" > ~/symlink_lab/real.txt
cd ~/symlink_lab

# ❌ 错误写法：虽然当前目录下有 real.txt，但链接放在 sub/ 里面！
# 访问 sub/bad_link 时，内核会去寻找 sub/real.txt（根本不存在！）
ln -s real.txt sub/bad_link
ls -l sub/bad_link
cat sub/bad_link

# ✅ 正确写法 A：站在 sub/ 目录的视角，往上一级找 ../real.txt
ln -s ../real.txt sub/good_rel_link
cat sub/good_rel_link

# ✅ 正确写法 B（最稳妥推荐）：直接使用绝对路径（$HOME 会自动展开为你的家目录绝对路径）
ln -s "$HOME/symlink_lab/real.txt" sub/good_abs_link
cat sub/good_abs_link
```

典型终端输出：

```text
lrwxrwxrwx 1 hacker hacker 8 Dec  5 02:52 sub/bad_link -> real.txt
cat: sub/bad_link: No such file or directory
secret
secret
```

*(进阶技巧：GNU 版本的 `ln` 还提供了 `-r` / `--relative` 参数，例如 `ln -sr real.txt sub/auto_rel_link`，它会自动帮你计算出正确的相对路径 `../real.txt`。)*

> [!WARNING]
> **常见坑点与避坑指南（新手最容易踩爆的三大符号链接雷区）**：
> 1. **相对路径参照系错位**：牢记符号链接里的相对路径是**相对于链接自身所在目录**解析的。如果不想烧脑算 `../`，在日常与靶场实战中**优先使用以 `/` 开头的绝对路径**（如 `ln -s /flag /home/hacker/not-the-flag`），既清晰又永远不会断链。
> 2. **删除目录软链接时千万别手滑加尾部斜杠 `/`**：当你按 `Tab` 键补全一个目录软链接（如 `dir_link`）时，Shell 常常自动补成 `dir_link/`。直接 `rm dir_link` 只删链接本身；但如果你敲成 `rm -rf dir_link/` 或 `rm -rf dir_link/*`，末尾的 `/` 会强制内核解引用钻进源目录，极易误删**真实源目录里的全部文件**！养成肌肉记忆：删目录软链接一律去掉末尾斜杠，优先使用 `unlink dir_link` 或 `rm dir_link`。
> 3. **把 `ln -s` 参数写反并顺手加 `-f`**：想把新链接 `link` 指向已有文件 `important.txt`，却写反成 `ln -sf link important.txt`——`-f` 会先把珍贵的 `important.txt` 强制删掉，再把它变成一个指向不存在文件 `link` 的死链！敲 `ln -sf` 前务必默念一遍：**先目标，后新名**。

---

## 四、悬空链接、循环链接与内核路径解析机制

明白了日常操作后，我们再往底层深入半步，看看当一个程序调用 `open()` / `openat()` 打开路径时，Linux 内核的虚拟文件系统（VFS）究竟在幕后做了什么。

### 4.1 悬空链接的两面性：不仅是“失效”，还能“提前埋点”

前面我们看到，删掉原文件会让软链接变成悬空链接。但反过来想：**Linux 允许你指向一个目前还不存在的路径**。

```bash
cd ~/symlink_lab

# /tmp/future_output.txt 目前还不存在，但 ln -s 依然会成功创建！
ln -s /tmp/future_output.txt pre_planted_link
ls -l pre_planted_link

# 现在假设某个程序往 pre_planted_link 里写入数据（等价于 open(..., O_WRONLY | O_CREAT)）
echo "written via dangling symlink" > pre_planted_link

# 看看发生了什么：内核自动在目标路径创建了真实文件！
cat /tmp/future_output.txt
rm -f pre_planted_link /tmp/future_output.txt
```

典型终端输出：

```text
lrwxrwxrwx 1 hacker hacker 22 Dec  5 02:55 pre_planted_link -> /tmp/future_output.txt
written via dangling symlink
```

这个特性在安全领域极其关键——如果一个高权限程序准备向一个临时文件写入内容，而该路径恰好被人提前放了一个指向敏感位置的悬空软链接，程序就会在毫无察觉的情况下把文件写到攻击者指定的地方（我们在第五节会详细讨论这种安全陷阱）。

### 4.2 循环符号链接与内核的防死循环保护（`ELOOP`）

既然软链接可以指向另一个软链接，如果有人故意让 `loop_a` 指向 `loop_b`，再让 `loop_b` 指回 `loop_a`，Linux 会卡死吗？我们来实测：

```bash
cd ~/symlink_lab

# 构造互相指向的循环软链接
ln -s loop_b loop_a
ln -s loop_a loop_b

# 尝试读取，观察内核报错
cat loop_a

# 清理实验文件
rm -f loop_a loop_b
```

典型终端输出：

```text
cat: loop_a: Too many levels of symbolic links
```

Linux 内核在解析路径时维护了一个跳转深度计数器（默认上限通常是 **40 层**，即 `MAXSYMLINKS`）。一旦解析层数超过上限，内核就会立刻中止解析并返回错误码 `ELOOP`（errno = 40），对应的英文提示就是 `Too many levels of symbolic links`。

### 4.3 内核 VFS 解引用全过程图解

当一个进程尝试打开路径 `/home/hacker/not-the-flag` 时，操作系统内部的真实流转如下：

```text
用户态进程 (例如 /challenge/catflag)
   │
   │ 1. 发起系统调用: openat(AT_FDCWD, "/home/hacker/not-the-flag", O_RDONLY)
   ▼
Linux 内核 VFS (虚拟文件系统路径解析器)
   │
   │ 2. 逐级查找目录: "/" -> "home" -> "hacker" -> "not-the-flag"
   │ 3. 检查 Inode 类型: 发现是 'l' (符号链接), 且未设置 O_NOFOLLOW 标志
   │ 4. 读取链接内部路径字符串: "/flag"
   │ 5. 跳转计数 +1 (未超 40 层) -> 重置起点，重新解析路径 "/flag"
   │ 6. 找到 /flag 的真实 Inode (普通文件 '-'), 检查当前进程有效权限 (EUID)
   ▼
权限通过！内核返回文件描述符 (如 FD = 3)
   │
   │ 7. 进程调用 read(3, ...) 读出内容并输出到屏幕
   ▼
屏幕打印出 /flag 的真实内容！
```

请注意第 3 步里的细节：**默认情况下，几乎所有普通程序调用 `open()`、`fopen()`、`cat`、Python 的 `open()` 时，都不会传入 `O_NOFOLLOW` 标志**，也就是说，符号链接对应用程序来说是**完全透明的（Transparent）**——程序以为自己打开的是 `/home/hacker/not-the-flag`，实际上内核默默把 `/flag` 递到了它手里！

---

## 五、安全与逆向实战：符号链接陷阱与 pwn.college 靶场思路

现在，我们把今天学到的所有底层原理，直接应用到 **pwn.college Linux Luminarium** 靶场实战以及真实的逆向/安全场景中。

### 5.1 pwn.college 经典靶场题型：符号链接路径重定向

在 pwn.college 的 Linux Luminarium（如 *Comprehending Commands* 等模块）中，有一道专门考验符号链接理解的经典挑战关卡：

- 场景设定：
  - 系统根目录下的 `/flag` 存放着本关的 Flag，但它的文件权限只允许 `root` 读取（你当前的普通用户 `hacker` 直接运行 `cat /flag` 会收到 `Permission denied`，完整的权限模型将在后续第 14 课 *Perceiving Permissions* 模块中展开细讲）。
  - 而在 `/challenge/` 目录下，官方放了一个拥有高权限（SetUID）的挑战程序（例如 `/challenge/catflag`）。当你运行它时，它不会让你自由指定路径，而是**硬编码（Hardcoded）去读取你家目录下的某个固定路径**，比如 `/home/hacker/not-the-flag`，然后把该文件的内容打印出来。
- 破题思路：
  1. **观察现状**：先用 `ls -la /home/hacker` 检查 `/home/hacker/not-the-flag` 是否已经存在。如果已经存在一个普通的占位文件，直接 `ln -s` 会报错 `File exists`，需要先删除它。
  2. **布置符号链接**：利用普通用户对 `/home/hacker` 目录拥有写权限的特点，创建一个指向 `/flag` 的符号链接，并把链接命名为程序要读的那个固定名字：
     ```bash
     # 1. 移除原有的占位普通文件（如果存在）
     rm -f /home/hacker/not-the-flag

     # 2. 创建指向 /flag 的符号链接（记住：先写目标 /flag，再写新链接名）
     ln -s /flag /home/hacker/not-the-flag

     # 3. 检查链接是否正确指向 /flag
     ls -l /home/hacker/not-the-flag
     ```
     预期检查输出：
     ```text
     lrwxrwxrwx 1 hacker hacker 5 ... /home/hacker/not-the-flag -> /flag
     ```
  3. **触发高权限程序读取**：使用绝对路径调用挑战程序：
     ```bash
     /challenge/catflag
     ```
  4. **拿到 Flag**：由于 `/challenge/catflag` 进程具备读取 `/flag` 的高权限，当它打开 `/home/hacker/not-the-flag` 时，内核顺着软链接透明跳转到 `/flag`，权限校验通过，屏幕随即输出本关动态生成的 `pwn.college{...}`！（请亲自登录 [pwn.college Linux Luminarium](https://pwn.college/linux-luminarium/) 靶场完成在线实战体验。）

> [!TIP]
> **逆向视角衔接（现实世界的高危提权漏洞：Symlink Following 与 TOCTOU）**：
> 别以为上面的靶场题只是“教学玩具”！在真实 Linux 安全史上，无数高危本地提权漏洞（CVE）的核心原理与它一模一样：
> - **符号链接跟随（Symlink Following）**：某些以 `root` 身份运行的守护进程、定时任务（Cron Job）或安装脚本，会往所有用户都能写的公共目录（如 `/tmp/app.log`）写文件。如果程序打开文件时没有加上 `O_NOFOLLOW` 标志，普通攻击者只需提前在 `/tmp` 下放一个指向 `/etc/cron.d/evil` 或重要系统文件的悬空软链接，就能借 `root` 之手完成任意文件覆写！
> - **TOCTOU 竞态条件（Time-of-Check to Time-of-Use）**：哪怕程序先用 `lstat()` 检查了某路径“不是软链接”，再在下一毫秒调用 `open()` 打开它，攻击者仍可能在“检查”和“打开”的微小时间窗口内把普通文件偷换成软链接。
> - **内核防御机制**：正因如此，现代 Linux 内核默认开启了 `fs.protected_symlinks = 1`（你可以运行 `cat /proc/sys/fs/protected_symlinks` 验证，输出通常为 `1`）——在设置了粘滞位（Sticky Bit）的全局可写目录（如 `/tmp`）中，内核会阻止高权限进程跟随由其他低权限用户创建的符号链接。

### 5.2 用 Python 编写自动化符号链接审计脚本（联动 CS50P）

在逆向分析固件（如提取出来的路由器/IoT Linux 根文件系统 SquashFS）或者排查 Linux 服务器后门时，我们常常需要批量审计一个目录里的符号链接，找出哪些指向了意料之外的路径、哪些是悬空链接、哪些构成了死循环。

结合你在 0.1 课程 CS50P 学过的 Python 知识，我们可以用不到 40 行代码写出一个非常实用的审计小工具 `symlink_audit.py`：

```python
# symlink_audit.py：扫描指定目录中的所有符号链接，识别正常、悬空与循环链接
import errno
import os
import sys


def inspect_symlinks(target_dir):
    # 按字母顺序遍历目标目录中的所有条目
    for name in sorted(os.listdir(target_dir)):
        full_path = os.path.join(target_dir, name)

        # os.path.islink() 底层调用 lstat()，不会解引用，只判断条目本身是不是符号链接
        if not os.path.islink(full_path):
            continue

        # os.readlink() 读取符号链接内部保存的原始目标路径字符串
        raw_target = os.readlink(full_path)

        try:
            # os.stat() 底层调用 stat()，会沿着符号链接一直解引用到最终目标
            os.stat(full_path)
            # os.path.realpath() 解析出最终的规范绝对路径
            resolved = os.path.realpath(full_path)
            print(f"[OK]       {name} -> {raw_target}  (real: {resolved})")
        except OSError as err:
            # 区分循环链接 (ELOOP) 与悬空链接 (ENOENT 等)
            if err.errno == errno.ELOOP:
                print(f"[LOOP]     {name} -> {raw_target}  (error: {err.strerror})")
            else:
                print(f"[DANGLING] {name} -> {raw_target}  (error: {err.strerror})")


def main():
    # 未传参数时默认扫描当前目录 "."
    target_dir = sys.argv[1] if len(sys.argv) > 1 else "."
    inspect_symlinks(target_dir)


if __name__ == "__main__":
    main()
```

在包含正常链接、悬空链接和循环链接的实验目录中运行它：

```bash
# 准备测试样本
mkdir -p ~/symlink_lab/audit_demo
cd ~/symlink_lab/audit_demo
echo "hello" > ok_target.txt
ln -s ok_target.txt good_link
ln -s /nonexistent/secret.txt broken_link
ln -s loop_b loop_a
ln -s loop_a loop_b

# 假设你已将上面的代码保存为 ~/symlink_lab/symlink_audit.py，现在对当前目录运行审计
python3 ~/symlink_lab/symlink_audit.py .
```

典型终端输出：

```text
[DANGLING] broken_link -> /nonexistent/secret.txt  (error: No such file or directory)
[OK]       good_link -> ok_target.txt  (real: /home/hacker/symlink_lab/audit_demo/ok_target.txt)
[LOOP]     loop_a -> loop_b  (error: Too many levels of symbolic links)
[LOOP]     loop_b -> loop_a  (error: Too many levels of symbolic links)
```

> [!TIP]
> **逆向视角衔接（用 `strace` 看穿二进制程序的路径访问）**：当你后续用 `strace ./unknown_binary` 动态追踪一个陌生的 Linux ELF 程序时，如果看到程序反复调用 `lstat()`、`readlink()` 或带有 `O_NOFOLLOW` 标志的 `openat()`，那通常意味着该程序正在主动防御符号链接攻击，或者正在通过 `readlink("/proc/self/exe", ...)` 获取自身可执行文件所在路径（常见于反调试自校验、资源定位或病毒自我复制到系统目录）。学会区分 `stat` 和 `lstat`，能让你读 `strace` 日志的速度提升一个档次！

最后，别忘了先切回安全目录，再清理掉刚才在 `~/symlink_lab` 里建的练习目录，保持环境整洁：

```bash
cd ~ && rm -rf ~/symlink_lab
```

---

## 课后动手小练习

### 练习 1：硬链接与软链接的“生死与 Inode”完整验证

请在 `/tmp/link_ex1` 目录中完成以下操作，并在执行每一步后记录你的观察结论：
1. 创建文件 `base.txt`，写入 `"reverse engineering"`。
2. 为 `base.txt` 创建一个硬链接 `h_link.txt` 和一个软链接 `s_link.txt`。
3. 使用一条命令同时查看三者的 **Inode 编号、硬链接计数、权限和字节大小**，验证为何 `s_link.txt` 的字节大小正好等于 `8`。
4. 删除 `base.txt`，然后测试 `cat h_link.txt` 与 `cat s_link.txt` 各自的结果。
5. 重新创建一个全新的同名文件 `echo "new data" > base.txt`，此时再运行 `cat h_link.txt` 和 `cat s_link.txt`，**思考并验证它们输出的内容是否相同？为什么？**

<details>
<summary>点击查看参考答案与解析</summary>

```bash
# 1. 创建实验目录与原始文件
mkdir -p /tmp/link_ex1 && cd /tmp/link_ex1
echo "reverse engineering" > base.txt

# 2. 分别创建硬链接与软链接
ln base.txt h_link.txt
ln -s base.txt s_link.txt

# 3. 查看 Inode、链接数与大小（"base.txt" 恰好 8 个字符，所以 s_link.txt 大小为 8 字节）
ls -li

# 4. 删除原文件名并对比读写表现
rm base.txt
cat h_link.txt    # 正常输出：reverse engineering
cat s_link.txt    # 报错：No such file or directory（悬空链接）

# 5. 重新创建同名新文件 base.txt，再次对比！
echo "new data" > base.txt
ls -li
cat h_link.txt    # 输出旧数据：reverse engineering
cat s_link.txt    # “起死回生”，输出新数据：new data

# 清理练习目录（先切出当前目录再删除）
cd /tmp && rm -rf /tmp/link_ex1
```

**核心原理解析（第 5 步是面试与逆向高频考题）**：
- 重新创建的 `base.txt` 获得了一个**全新的 Inode 编号**。
- `h_link.txt` 绑定的是**旧 Inode**，所以它读到的依然是最初的 `"reverse engineering"`，与新 `base.txt` 已毫无关系。
- `s_link.txt` 绑定的是**文件名路径 `"base.txt"`**，所以当同名文件重新出现时，原本悬空的软链接会立刻“复活”，并指向这份新文件 `"new data"`！

</details>

### 练习 2：排查“相对路径断链”与追踪真实系统多跳链路

假设你在 `/tmp/link_ex2` 目录下执行了如下错误命令：

```bash
mkdir -p /tmp/link_ex2/docs /tmp/link_ex2/bin
echo "manual v1" > /tmp/link_ex2/docs/guide.txt
cd /tmp/link_ex2
ln -s docs/guide.txt bin/latest_guide
```

1. 解释为什么此时执行 `cat /tmp/link_ex2/bin/latest_guide` 会失败？内核实际去找的是哪个错误路径？
2. 请用 **`ln -sfn`** 原地把 `bin/latest_guide` 修复为一个**正确的相对符号链接**，再用 `readlink` 和 `realpath` 分别验证其原始指向与最终绝对路径。
3. 在你的 Linux 系统中运行 `readlink -f /lib64/ld-linux-x86-64.so.2`（或 `realpath /bin/sh`），观察动态加载器 / 默认 Shell 在底层真正指向哪个二进制文件。

<details>
<summary>点击查看参考答案与解析</summary>

1. **失败原因**：符号链接内的相对路径是相对于**软链接本身所在目录**（即 `/tmp/link_ex2/bin/`）解析的。因此 `docs/guide.txt` 会被内核拼成 `/tmp/link_ex2/bin/docs/guide.txt`，而该路径并不存在。
2. **修复与验证命令**：

```bash
# 使用 ln -sfn 原地替换旧软链接，相对路径应以 bin/ 目录为起点往上一级找 docs/guide.txt
ln -sfn ../docs/guide.txt /tmp/link_ex2/bin/latest_guide

# 验证内容可读
cat /tmp/link_ex2/bin/latest_guide
# 输出：manual v1

# 对比 readlink（原始相对路径）与 realpath（完整规范绝对路径）
readlink /tmp/link_ex2/bin/latest_guide
# 输出：../docs/guide.txt

realpath /tmp/link_ex2/bin/latest_guide
# 输出：/tmp/link_ex2/docs/guide.txt

# 清理练习目录（先切出当前目录再删除）
cd /tmp && rm -rf /tmp/link_ex2
```

3. **系统真实多跳链查看示例（以常见 Ubuntu/Debian x86_64 为例）**：

```bash
# 查看 ELF 动态链接器 ld-linux 的真实落盘文件
ls -l /lib64/ld-linux-x86-64.so.2
readlink -f /lib64/ld-linux-x86-64.so.2

# 查看 /bin/sh 的真实指向
realpath /bin/sh
```

典型输出（不同发行版路径可能略有差异）：

```text
lrwxrwxrwx 1 root root 44 ... /lib64/ld-linux-x86-64.so.2 -> ../lib/x86_64-linux-gnu/ld-linux-x86-64.so.2
/usr/lib/x86_64-linux-gnu/ld-linux-x86-64.so.2
/usr/bin/dash
```

</details>

### 练习 3：逆向与安全热身——本地模拟符号链接重定向与防御改造

为了深刻理解 pwn.college 靶场题和防御写法，请用 Python 在本地安全模拟一次“易受攻击的固定路径读取程序”及其“安全修复版”：

1. 在 `/tmp/link_ex3` 下创建受保护的目标文件 `vault.txt`（写入 `SECRET_DEMO_PAYLOAD`），以及普通占位文件 `public_note.txt`（写入 `nothing special`）。
2. 编写 `vuln_reader.py`，只做一件事：直接 `open("/tmp/link_ex3/public_note.txt", "r")` 并打印内容。
3. 在不修改 `vuln_reader.py` 代码的前提下，通过命令行操作让运行 `python3 vuln_reader.py` 时打印出 `vault.txt` 里的 `SECRET_DEMO_PAYLOAD`。
4. 再编写一个防御版 `safe_reader.py`，使用 `os.open()` 配合 **`os.O_RDONLY | os.O_NOFOLLOW`** 打开文件，验证当目标路径被替换成符号链接时，程序能立刻拒绝读取并给出清晰的安全告警！

<details>
<summary>点击查看参考答案与解析</summary>

```bash
# 1. 准备本地安全模拟环境
mkdir -p /tmp/link_ex3 && cd /tmp/link_ex3
echo "SECRET_DEMO_PAYLOAD" > vault.txt
echo "nothing special" > public_note.txt
```

```python
# vuln_reader.py：直接 open()，内核会自动解引用符号链接
with open("/tmp/link_ex3/public_note.txt", "r", encoding="utf-8") as f:
    print(f.read().rstrip())
```

```bash
# 2. 先运行未攻击前的结果
python3 vuln_reader.py
# 输出：nothing special

# 3. 实施符号链接重定向：删掉原普通文件，替换为指向 vault.txt 的软链接
rm /tmp/link_ex3/public_note.txt
ln -s /tmp/link_ex3/vault.txt /tmp/link_ex3/public_note.txt

# 再次运行同一程序，成功重定向读出目标内容！
python3 vuln_reader.py
# 输出：SECRET_DEMO_PAYLOAD
```

```python
# safe_reader.py：通过 O_NOFOLLOW 在内核打开瞬间原子性拒绝符号链接（同时杜绝 TOCTOU）
import errno
import os

target = "/tmp/link_ex3/public_note.txt"

try:
    # O_NOFOLLOW 指示 Linux 内核：如果路径最后一级是符号链接，直接拒绝打开并返回 ELOOP
    fd = os.open(target, os.O_RDONLY | os.O_NOFOLLOW)
except OSError as err:
    if err.errno == errno.ELOOP:
        print(f"[BLOCKED] Refusing to follow symbolic link: {target}")
    else:
        print(f"[ERROR] {err}")
else:
    # os.fdopen 将底层文件描述符包装成标准 Python 文件对象，配合 with 自动关闭
    with os.fdopen(fd, "r", encoding="utf-8") as f:
        print(f.read().rstrip())
```

运行防御版脚本验证：

```bash
python3 safe_reader.py
# 输出：[BLOCKED] Refusing to follow symbolic link: /tmp/link_ex3/public_note.txt

# 实验完毕先切出当前目录再清理
cd /tmp && rm -rf /tmp/link_ex3
```

**要点解析**：
- 相比先 `if os.path.islink(target): ...` 再 `open(target)` 的两步检查法，直接把 `os.O_NOFOLLOW` 传给 `os.open()` 是**原子操作（Atomic）**——检查和打开在内核一次系统调用内完成，彻底消除 TOCTOU 竞态窗口。在后续学习 C 语言与 Linux 系统编程（以及审计开源 C/C++ 程序漏洞）时，这条原则会反复出现！

</details>

<!-- NEXT_STEP_NAV_START -->
---

> ⬅️ 上一课：[视频导学 2：Linux 树状文件系统](./02-video-linux-luminarium-2-the-file-system.md) ｜ 📖 [本课目录](./README.md) ｜ ➡️ 下一课：[Hello Hackers —— 初识 Linux 命令行、参数与历史记录](./04-dojo-hello-hackers.md)
