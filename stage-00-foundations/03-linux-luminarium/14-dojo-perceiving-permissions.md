# 靶场模块 11：Perceiving Permissions（洞察 Linux 文件权限、归属与 SUID 机制）

> 📍 **当前位置**：[首页](../../README.md) › [🧭 通关向导](../../LEARNING-PATH.md) › [阶段 0](../README.md) › [0.3 Linux 命令行实操（Linux Luminarium）](./README.md) › 第 14 / 20 课

> | 项目 | 内容 |
> | :--- | :--- |
> | **所属阶段** | [阶段 0：通用打底——Python、计算机通识与 Linux](../README.md) |
> | **所属课程** | [0.3 Linux 命令行实操 — pwn.college Linux Luminarium](./README.md)（第 14 / 20 课） |
> | **原视频 / 课程链接** | [Linux Luminarium Dojo Module 11: Perceiving Permissions（在线靶场模块）](https://pwn.college/linux-luminarium/permissions/) |
> | **官方参考资料** | [pwn.college Linux Luminarium 总入口](https://pwn.college/linux-luminarium/) ｜ 官方配套讲义 *Access Control: Introduction / Modeling / Implementing / POSIX Access Control* ｜ [Chmod Calculator](https://chmod-calculator.com/) ｜ Linux 手册页 `man 1 ls`、`man 1 chown`、`man 1 chgrp`、`man 1 chmod`、`man 2 stat` |
> | **前置知识** | 已完成前序模块（特别是 [模块 10：Untangling Users](./13-dojo-untangling-users.md) 与 [模块 3：Comprehending Commands](./06-dojo-comprehending-commands.md)），熟悉 `root` 与普通用户、`UID`/`GID`、`/etc/passwd` 及 `id`、`ls -l` 基础命令 |
> | **资料溯源** | 基于 pwn.college Linux Luminarium 官方模块《Perceiving Permissions》模块正文与全部 8 个实操关卡（`Changing File Ownership` 至 `The SUID Bit`），结合 POSIX 自主访问控制（DAC）、文件模式位、符号/八进制权限语法及 SUID 提权原理系统编写 |

---

## 本节学习目标

学完并亲手攻克本模块的全部 8 个关卡后，你将能够：

1. 准确解读 `ls -l` 输出中的每一列核心信息，特别是 **1 位文件类型 + 9 位权限字符（`u` / `g` / `o`）+ 属主与属组（Owner / Group）**，并说清 `r`、`w`、`x` 对**普通文件**与**目录**的不同含义。
2. 熟练使用 **`chown`** 和 **`chgrp`** 修改文件的属主与属组，结合 `id` / `groups` 排查多用户组环境下的访问控制问题，理解 Linux 内核按 `属主 → 属组 → 其他人` 顺序匹配权限的裁决规则。
3. 精通 **`chmod`** 的两种表达方式——**符号模式**（`+` 添加、`-` 移除、`=` 精确覆写及逗号组合）与**八进制数字模式**（如 `755`、`644`、`600`、`400`），做到在 9 位权限字符串与 3 位八进制数之间秒级心算互转。
4. 彻底理解 **SUID（Set User ID）** 特殊权限位（`ls -l` 中的 `s` 与八进制前缀 `4`）的工作原理，说清进程 **Real UID** 与 **Effective UID** 的切换机制，明白 pwn.college 靶场以及真实 Linux 提权挑战背后的底层逻辑。

---

## 核心英文术语对照表

> [!NOTE]
> Linux 权限体系（POSIX Access Control）几乎贯穿了所有系统管理、CTF 实战与二进制漏洞利用场景。下表整理了本模块及官方配套讲义中最高频的 13 个核心英文术语。

| 英文术语 | 中文含义 | 本课核心理解 |
| :--- | :--- | :--- |
| **File Permissions / File Mode** | 文件权限 / 文件模式 | 记录在文件系统元数据中的二进制标志位，决定了不同用户对某个文件或目录能否读、写、执行 |
| **Access Control** | 访问控制 | 操作系统用来裁决“某个主体（Subject，如进程/用户）能否对某个客体（Object，如文件）执行某项操作”的安全机制 |
| **POSIX** | 可移植操作系统接口 | 类 Unix 系统共同遵循的标准规范；Linux 文件的 `rwx` 三组权限模型正是经典 POSIX 访问控制的实现 |
| **File Type** | 文件类型 | `ls -l` 输出每行最开头的第 1 个字符：`-` 代表普通文件，`d` 代表目录，`l` 代表符号链接（软链接） |
| **Owner (`u` / User)** | 文件属主 | 拥有该文件的用户账号；在自主访问控制模型下，属主（及 `root`）有权使用 `chmod` 调整该文件的权限 |
| **Group (`g`)** | 文件属组 | 关联到该文件的用户组；凡是属于该组的用户在访问文件时（若其并非属主）都按属组权限位进行裁决 |
| **Others / World (`o`)** | 其他用户 | 既不是文件属主、也不在文件属组里的所有其他系统账号；给 `o` 开权限意味着向全系统敞开大门 |
| **`chown` (Change Owner)** | 更改文件属主命令 | 修改文件或目录所有者（也可同时改属组）的命令；在正常 Linux 系统中通常仅限 `root` 调用 |
| **`chgrp` (Change Group)** | 更改文件属组命令 | 修改文件或目录所属用户组的命令；普通用户通常只能将自己名下文件的属组改为自己已加入的组 |
| **`chmod` (Change Mode)** | 更改文件模式命令 | 修改文件读写执行权限及 SUID 等特殊位的核心工具，支持符号模式（如 `u+x`）和八进制模式（如 `755`） |
| **Symbolic vs. Octal Mode** | 符号模式与八进制模式 | `chmod` 的两种语法：符号模式直观可读（`u=rw,g=r,o=`），八进制模式将 `r=4, w=2, x=1` 按位相加（`640`） |
| **SUID (Set User ID)** | 设置用户 ID 特殊位 | 施加在可执行文件上的特殊位（`u+s` / `4xxx`），让普通人运行该程序时进程临时获得文件属主的权限 |
| **Effective UID (EUID)** | 有效用户 ID | Linux 内核在检查文件权限时**真正依据**的进程身份；触发 SUID 后进程的 EUID 会变为文件属主的 UID |

---

## 一、模块全景与解剖 `ls -l`：十个字符看穿一切权限

在上一课 [模块 10：Untangling Users](./13-dojo-untangling-users.md) 中，我们搞清楚了 Linux 机器里住着许多不同身份的用户（`root`、`hacker` 以及各类服务账号）。但光有“身份证”还不够——如果每个用户都能随心所欲地读取别人的私人文档、篡改系统二进制文件，多用户隔离就成了一纸空文。

因此，Linux 引入了至关重要的守门人机制——**文件权限（File Permissions / File Modes）**。正如 pwn.college 官方在本模块开篇所说：

> *“This module will expose you to Linux permissions, which is one of the most important parts of your journey going ahead, and mediates the access to files across different users.”*
> （本模块将带你深入 Linux 权限——这是你未来旅程中最重要的基石之一，它负责在不同用户之间仲裁对文件的访问。）

本模块围绕 **POSIX 访问控制（Access Control）** 精心设计了 **8 个层层递进的在线实操关卡**，从“换属主、换属组”一路打通到“符号与八进制改权限”，最后直击黑客最关心的“SUID 提权位”：

```mermaid
flowchart TD
    Start["模块 11：Perceiving Permissions（8 个实战关卡）"] --> P1["第一阶段：文件归属（Ownership）"]
    P1 --> L1["关卡 1：Changing File Ownership（chown 改属主）"]
    L1 --> L2["关卡 2：Groups and Files（chgrp 改属组）"]
    L2 --> L3["关卡 3：Fun With Groups Names（id 查随机组名 + chgrp）"]
    L3 --> P2["第二阶段：文件模式（File Modes & chmod）"]
    P2 --> L4["关卡 4：Changing Permissions（chmod 开放读权限）"]
    L4 --> L5["关卡 5：Executable Files（chmod +x 赋予执行权限）"]
    L5 --> L6["关卡 6：Permission Tweaking Practice（+/- 微调连续考核）"]
    L6 --> L7["关卡 7：Permissions Setting Practice（= 精确覆写与八进制实战）"]
    L7 --> P3["第三阶段：特殊权限位（Special Bits）"]
    P3 --> L8["关卡 8：The SUID Bit（chmod u+s 激活 SUID 提权拿 root）"]
```

### 1. 复现官方开篇实验：一眼看透 `ls -l`

要观察任意文件或目录的权限与归属，最常用的命令就是 `ls -l`（long listing format，长列表格式）。照着官方引导，我们先新建一个目录和一个空文件，再看看 `ls -l` 吐出的信息：

```bash
# 创建一个测试目录
mkdir pwn_directory

# 创建一个空普通文件
touch college_file

# 以长格式列出当前目录内容（包含文件类型、权限位、属主与属组）
ls -l
```

典型终端输出如下（与官方示例完全一致）：

```text
hacker@dojo:~$ mkdir pwn_directory
hacker@dojo:~$ touch college_file
hacker@dojo:~$ ls -l
total 4
-rw-r--r-- 1 hacker hacker 0 May 22 13:42 college_file
drwxr-xr-x 2 hacker hacker 4096 May 22 13:42 pwn_directory
hacker@dojo:~$
```

对零基础学习者来说，最左边那串 `-rw-r--r--` 和 `drwxr-xr-x` 宛如天书，其实拆开之后结构极其工整！请看下面的逐位解剖图：

```text
  drwxr-xr-x   2   hacker   hacker   4096   May 22 13:42   pwn_directory
  │├─┘├─┘├─┘   │     │        │       │          │               │
  │ │  │  │    │     │        │       │          │               └─ 文件/目录名
  │ │  │  │    │     │        │       │          └─ 最后修改时间 (mtime)
  │ │  │  │    │     │        │       └─ 大小（字节，目录显示元数据块大小）
  │ │  │  │    │     │        └─ 所属用户组 (Group)
  │ │  │  │    │     └─ 所有者 / 属主 (User / Owner)
  │ │  │  │    └─ 硬链接计数 (Hard Link Count)
  │ │  │  └─ 第 8~10 位：其他人权限 (Others / World, o) -> r-x
  │ │  └──── 第 5~7  位：属组权限 (Group, g)            -> r-x
  │ └─────── 第 2~4  位：属主权限 (Owner / User, u)     -> rwx
  └───────── 第 1    位：文件类型 (File Type)           -> d (目录) / - (普通文件)
```

我们把最关键的三大部分逐一拆解清楚：

1. **第 1 位：文件类型（The File Type）**
   - **`-`**：普通文件（Regular File），例如文本、源码、图片、编译好的 ELF 可执行程序，上例中的 `college_file` 就是 `-`。
   - **`d`**：目录（Directory），例如上例中的 `pwn_directory`。
   - **`l`**：符号链接（Symbolic Link / 软链接），我们在 [视频课 3：Symbolic Links](./03-video-linux-luminarium-3-symbolic-links.md) 中学过，它类似于指向另一个路径的快捷方式。
   - 此外在 `/dev` 等系统目录下，以后还会见到 **`c`**（字符设备，如终端 `/dev/tty`）、**`b`**（块设备，如硬盘 `/dev/sda`）、**`p`**（命名管道 FIFO）与 **`s`**（本地套接字 Socket）。

2. **第 2~10 位：九位访问权限（The Permissions）**
   这 9 个字符严格分成**三组，每组 3 位**，永远按照 **读（`r`）- 写（`w`）- 执行（`x`）** 的顺序排列；如果某项权限未开启，就用短横线 **`-`** 占位：
   - **前 3 位（`u` / Owner）**：文件所有者（属主）拥有的权限。
   - **中 3 位（`g` / Group）**：文件所属用户组里的成员拥有的权限。
   - **后 3 位（`o` / Others）**：既不是属主、也不在属组里的**其他所有用户**拥有的权限。

3. **归属信息两列（Ownership Information）**
   紧跟在硬链接数字后面的两列，左边是**属主用户名（User）**，右边是**属组名（Group）**。在上面的输出里，`college_file` 归属用户 `hacker` 和用户组 `hacker`。

### 2. 零基础必分清：`r`、`w`、`x` 对“文件”和“目录”完全不同！

很多人以为 `r` 就是看、`w` 就是改、`x` 就是运行程序——这对普通文件没错，但套用到**目录（`d`）**上时就会大错特错！因为目录在 Linux 底层本质上是一张“文件名 → inode 编号”的映射表。请务必牢记下面这张对照表：

| 权限字符 | 英文全称 | 对**普通文件（`-`）**的意义 | 对**目录（`d`）**的意义 |
| :---: | :--- | :--- | :--- |
| **`r`** | Read（读） | 可以读取文件内容（如 `cat`、`less`、`head`） | 可以**列出**目录里的文件名列表（如 `ls`），但单靠 `r` 无法查看文件元数据或进入目录 |
| **`w`** | Write（写） | 可以修改、追加或清空文件内容（**注意：能否删除该文件不取决于文件本身的 `w`，而取决于它所在目录的 `w`！**） | 可以在该目录中**新建、删除或重命名**其中的文件与子目录（需配合 `x` 权限） |
| **`x`** | Execute（执行） | 可以把该文件当作程序直接加载运行（如 `./app`） | 可以**进入/穿越（Search/Traverse）**该目录（如 `cd` 进入，或通过路径访问目录内已知名称的文件） |

> [!NOTE]
> **官方讲义延伸：POSIX 访问控制（Access Control）模型**
> 在模块页面的 *Resources* 栏中，pwn.college 提供了 4 份配套幻灯片（*Introduction*、*Modeling*、*Implementing*、*POSIX Access Control*）。它们用形式化安全理论总结了这套机制：
> - **主体（Subject）**：发起操作请求的活动实体（在 Linux 中就是带着 UID/GID 运行的**进程**）。
> - **客体（Object）**：被保护的资源（文件、目录、设备等）。
> - **自主访问控制（DAC, Discretionary Access Control）**：每个客体都有一个属主（Owner），属主可以“自主决定”把读/写/执行权限分享给哪些组或其他人。POSIX 的 `rwx` + `u/g/o` 权限位矩阵，正是 DAC 最经典、最轻量的工程实现。

---

## 二、文件归属三部曲：`chown`、`chgrp` 与用户组实战（关卡 1–3）

前三个关卡专门带你吃透 `ls -l` 中那两列 **Ownership Information（属主与属组）**，以及为何普通用户平时动不了 `/flag`。

### 1. 关卡 1：Changing File Ownership（用 `chown` 更改文件属主）

在 pwn.college 几乎所有的挑战里，最终目标都是读取根目录下的 `/flag`。为什么我们不能在终端里直接一把梭 `cat /flag` 呢？看看它的权限和归属就一目了然了：

```bash
# 查看 /flag 的详细权限与归属
ls -l /flag

# 以普通用户 hacker 尝试读取 /flag
cat /flag
```

终端输出（对应官方讲义实录）：

```text
hacker@dojo:~$ ls -l /flag
-r-------- 1 root root 53 Jul 4 04:47 /flag
hacker@dojo:~$ cat /flag
cat: /flag: Permission denied
hacker@dojo:~$
```

仔细看这行信息：`-r-------- 1 root root`。
- 文件属主是 **`root`**，属主权限是 **`r--`**（仅可读）；
- 文件属组是 **`root`**，属组权限是 **`---`**（无任何权限）；
- 其他用户（`o`）权限也是 **`---`**（无任何权限）。

由于我们当前是 `hacker`，既不是 `root` 也不在 `root` 组，命中了最后三位 `---`，内核直接甩出一句冷冰冰的 `Permission denied`！反之，如果此时我们的身份是 `root`，就能畅通无阻地读取：

```text
root@dojo:~# cat /flag
pwn.college{demo_flag}
root@dojo:~#
```

那么，有没有办法改变一个文件的“主人”呢？有！用的正是 **`chown`（Change Owner）** 命令：

```bash
# 基本语法：将指定文件的属主改为 username
chown [username] [file]

# 进阶语法：用冒号同时更改属主和属组（在日常管理与脚本中非常常用）
chown [username]:[groupname] [file]
```

> [!IMPORTANT]
> **真实系统权限限制提醒**：在正常运行的 Linux 系统上，**`chown` 通常只能由 `root` 用户调用**（否则任何普通人只要把 `/etc/shadow` 或 `/flag` 改归自己所有，安全体系就瞬间崩塌了）。官方也在演示中先模拟 `root` 执行 `chown hacker college_file`，然后特意在 **Changing File Ownership** 这一关里破例放宽限制，允许 `hacker` 对 `/flag` 使用 `chown` 进行教学演练。

**关卡 1 通关步骤与终端演示**：

```bash
# 1. 先观察 /flag 当前的权限和属主（确认是 -r-------- 1 root root）
ls -l /flag

# 2. 使用 chown 将 /flag 的属主改为当前用户 hacker
chown hacker /flag

# 3. 再次检查，确认属主已变为 hacker，此时前三位 r-- 对 hacker 生效！
ls -l /flag

# 4. 顺理成章读取 flag
cat /flag
```

典型输出：

```text
hacker@dojo:~$ ls -l /flag
-r-------- 1 root root 53 Jul 4 04:47 /flag
hacker@dojo:~$ chown hacker /flag
hacker@dojo:~$ ls -l /flag
-r-------- 1 hacker root 53 Jul 4 04:47 /flag
hacker@dojo:~$ cat /flag
pwn.college{...}
```

### 2. 关卡 2：Groups and Files（用 `chgrp` 更改文件属组）

仅有“单人属主”和“全世界其他人”两档权限显然太粗糙了。假设一台开发服务器上有 50 名员工，其中只有 `alice`、`bob`、`charlie` 三个人属于逆向分析小组，他们需要共同读写一个共享样本库，但不能让其余 47 人偷看。这时就需要**用户组（Group）**登场！

在 Linux 中，每个文件除了有“属主（Owner）”，还绑定了一个“属组（Group）”。修改文件属组的专用命令是 **`chgrp`（Change Group）**：

```bash
# 基本语法：将指定文件的所属用户组改为 groupname
chgrp [groupname] [file]
```

在默认配置下（比如 Ubuntu 和 pwn.college 容器），每创建一个普通用户（如 `hacker`），系统都会贴心地为他创建一个同名主组（`hacker` 组）。

在 **关卡 2：Groups and Files** 中，`/flag` 的权限不再只给属主开读权限，而是同时给**属组**开了读权限（典型形如 `-r--r----- 1 root root` 或 `----r----- 1 root root`），并且本关开放了 `chgrp` 命令的权限给你操作：

```bash
# 1. 查看 /flag 的权限位，确认“属组”位置包含 r（读权限）
ls -l /flag

# 2. 确认自己所属的用户组（默认包含 hacker）
groups

# 3. 使用 chgrp 将 /flag 的属组修改为 hacker
chgrp hacker /flag

# 4. 验证属组已切换为 hacker，然后读取 flag
ls -l /flag
cat /flag
```

典型输出：

```text
hacker@dojo:~$ ls -l /flag
-r--r----- 1 root root 53 Jul 4 04:50 /flag
hacker@dojo:~$ chgrp hacker /flag
hacker@dojo:~$ ls -l /flag
-r--r----- 1 root hacker 53 Jul 4 04:50 /flag
hacker@dojo:~$ cat /flag
pwn.college{...}
```

### 3. 关卡 3：Fun With Groups Names（破除惯性思维：查询随机组名）

很多人练完关卡 2 会产生一个错觉：“哦，用户名叫 `hacker`，那组名肯定也叫 `hacker` 吧？”

**关卡 3：Fun With Groups Names** 专门来打破这个思维定式！在真实服务器里，一个用户可以同时加入 `sudo`、`docker`、`www-data`、`adm` 等许多个和自己用户名毫无关系的用户组。在这一关里，靶场故意给你分配了一个**随机生成的用户组名**（每次启动环境都可能不同，不再是简单的 `hacker`），如果你闭着眼睛敲 `chgrp hacker /flag`，要么提示组不存在，要么改完依然没法读！

正确的侦察与通关流程非常简单——**永远先用 `id` 或 `groups` 查清自己究竟在哪些组里**：

```bash
# 1. 查看当前用户 UID、主组 GID 以及所有附加用户组名称
id

# 2. 观察输出中类似 grp12345 的随机组名（请以你终端实际输出为准）
#    假设 id 输出显示你属于随机组 grp_example，则将其设为 /flag 的属组：
chgrp grp_example /flag

# 3. 确认修改成功并读取 flag
ls -l /flag
cat /flag
```

典型输出示例（其中随机组名以 `grp_a1b2c3` 示意，实战请替换为你自己 `id` 查出的真实名称）：

```text
hacker@dojo:~$ id
uid=1000(hacker) gid=1000(grp_a1b2c3) groups=1000(grp_a1b2c3)
hacker@dojo:~$ chgrp grp_a1b2c3 /flag
hacker@dojo:~$ cat /flag
pwn.college{...}
```

> [!TIP]
> **逆向视角衔接 1：内核的 `u → g → o` “匹配即停止”裁决法则**
> 很多初学者以为 Linux 检查文件权限时是把属主、属组、其他人三组权限“取并集”，**大错特错**！Linux 内核在 `inode_permission()` 中采用的是严格**排他短路（First Match Wins）**逻辑：
> 1. 若进程的 `euid == 0`（`root`），几乎直接放行（读/写直接过，执行仍需至少有一个 `x` 位）；
> 2. 否则，**先检查 `euid == 文件属主 UID`**：一旦命中，**只看前 3 位（`u`）**，哪怕属主位是 `---` 而属组/其他人位是 `rwx`，内核也会立刻拒绝，**绝不会继续往下看 `g` 和 `o`**！
> 3. 若不是属主，再检查进程的组列表中是否包含文件属组 GID：一旦命中，**只看中间 3 位（`g`）**，不再看 `o`；
> 4. 前两者都不匹配，最后才看后 3 位（`o`）。
>
> 在未来分析 CTF 权限配置、审计恶意程序落地文件，或者排查“明明 `chmod o+r` 了为什么我自己反而读不了”的诡异报错时，这条内核底层规则能帮你一秒定位真相！

---

## 三、掌控文件模式：`chmod` 的符号模式与八进制数字表示法（关卡 4–7）

前面三关我们改的是“文件属于谁”，但更常见的需求是：**不换主人，直接修改文件本身那 9 个权限位**。这就是 Linux 最核心的权限修改命令——**`chmod`（Change Mode）**。

`chmod` 提供了两套并行不悖的语法：**符号模式（Symbolic Mode）** 与 **八进制数字模式（Octal / Numeric Mode）**。只要花五分钟彻底理解它们，你一辈子都不会再被 `chmod` 难住。

### 1. 符号模式（Symbolic Mode）：像写英文句子一样改权限

符号模式的完整语法结构极其清晰：

```text
chmod [作用对象][操作符][权限字符] 文件路径
        │        │       │
        │        │       └── r (读), w (写), x (执行), s (SUID/SGID), t (Sticky)
        │        └────────── + (添加), - (移除), = (精确覆写并清空该对象其余位)
        └─────────────────── u (属主), g (属组), o (其他人), a (全部 ugo，默认缺省)
```

请重点体会 **`+`、`-`、`=`** 三个操作符的微妙差异：

```bash
# 1. 【添加 +】：保留原有权限，只额外打开指定位
chmod u+x script.sh          # 给属主加上执行权限
chmod go+r report.txt        # 同时给属组和其他人加上读权限

# 2. 【移除 -】：保留其余权限，只关闭指定位
chmod o-w shared.txt         # 剥夺其他人的写权限
chmod a-x readme.txt         # 移除所有人的执行权限

# 3. 【精确覆写 =】：不管原来有什么权限，强制改写为等号右边指定的样子！
chmod u=rw,g=r,o= secret.txt # 属主设为 rw-，属组设为 r--，其他人设为 ---（空即清零）
chmod a=r /flag              # 属主、属组、其他人全部精确设为只读 r--（即 r--r--r--）
```

注意上面那条 **`chmod u=rw,g=r,o= secret.txt`**：用**英文逗号 `,`**（中间**不能有空格**）就可以在一条 `chmod` 命令里同时设定 `u`、`g`、`o` 三组的精确权限！这正是后面**关卡 7** 的杀手锏。

### 2. 八进制数字模式（Octal Mode）：二进制位权的优雅魔法

在逆向工程与计算机底层中，一切权限位本质上都是**二进制开关（Bit）**：开启是 `1`，关闭是 `0`。每一组 `rwx` 恰好占 **3 个比特位（3 bits）**，而 3 个二进制位刚好对应 **1 位八进制数字（`0` 到 `7`）**！

它们的权重非常容易记忆：
- **`r`（读） = `4`**（二进制 `100`）
- **`w`（写） = `2`**（二进制 `010`）
- **`x`（执行） = `1`**（二进制 `001`）
- **`-`（无） = `0`**（二进制 `000`）

把每一组开启的权限数字直接相加，就得到了该组对应的八进制位：

| 八进制数字 | 二进制表示 | 权限字符 | 含义说明 |
| :---: | :---: | :---: | :--- |
| **`0`** | `000` | `---` | 没有任何权限 |
| **`1`** | `001` | `--x` | 仅执行（或目录仅穿越） |
| **`2`** | `010` | `-w-` | 仅写（较少单独使用） |
| **`3`** | `011` | `-wx` | 写 + 执行 |
| **`4`** | `100` | `r--` | 只读 |
| **`5`** | `101` | `r-x` | 读 + 执行（常见的程序与目录共享权限） |
| **`6`** | `110` | `rw-` | 读 + 写（常见的普通文本/数据文件权限） |
| **`7`** | `111` | `rwx` | 读 + 写 + 执行（全权限） |

三组拼在一起，就是你经常见到的三位神秘数字（如 `755`、`644`、`600`）：

```text
  权限字符串：  r w x   r - x   r - x
  二进制位：    1 1 1   1 0 1   1 0 1
  位权求和：   4+2+1   4+0+1   4+0+1
  八进制数：      7       5       5    ===> chmod 755 <file>
```

下面 4 个经典八进制组合在日常开发与安全审计中出现率超过 90%，强烈建议形成肌肉记忆：
- **`644`（`rw-r--r--`）**：普通文本、配置文件默认权限（自己能读写，别人只能看）。
- **`755`（`rwxr-xr-x`）**：可执行程序与公共目录默认权限（自己全权掌控，别人能看能运行/进入，但不能改）。
- **`600`（`rw-------`）**：高度私密文件（例如 SSH 私钥 `~/.ssh/id_rsa`，只有自己能读写，其他人一概拒之门外）。
- **`400`（`r--------`）**：只读机密文件（例如 pwn.college 里的 `/flag`，连属主自己也防误改）。

### 3. 逐关攻破：关卡 4 到 关卡 7 实战详解

掌握了符号与八进制两把利剑后，关卡 4–7 简直行云流水：

#### 关卡 4：Changing Permissions（给 `/flag` 开放读权限）
本关允许你直接对 `/flag` 运行 `chmod`。此时 `/flag` 属主和属组都是 `root`，而你是 `hacker`（落入 `others` 类别），所以只需给 `o`（或 `a`）加上读权限即可：

```bash
# 查看初始权限
ls -l /flag

# 方式一（符号模式）：给其他人（o）或所有人（a）加上读权限
chmod o+r /flag
# 等价写法：chmod a+r /flag  或  chmod 444 /flag

# 验证权限位已变为 -r-----r-- 并读取 flag
ls -l /flag
cat /flag
```

#### 关卡 5：Executable Files（让文件变得“可执行”）
很多新手刚在 Linux 下写完脚本，或者刚从 CTF 平台下载完一道逆向题目的 ELF 二进制文件，兴冲冲敲下 `./program` 却遭遇迎头一棒：`Permission denied`！原因几乎永远只有一个——**它没有 `x`（执行）权限位**。

在 **关卡 5：Executable Files** 中，靶场目录下有一个负责给你吐出 flag 的程序 **`/challenge/run`**，但它初始缺少执行权限。你需要给它加上执行权限再运行：

```bash
# 1. 检查 /challenge/run 的初始权限，会发现缺少 x 位
ls -l /challenge/run

# 2. 为其添加执行权限（+x 或 a+x 或 u+x，视文件属主与本关配置而定，+x / a+x 最稳妥）
chmod +x /challenge/run

# 3. 再次查看确认出现 x 位，然后直接执行它获取 flag
ls -l /challenge/run
/challenge/run
```

> [!NOTE]
> **深入一点：ELF 二进制程序 vs. 脚本文件的执行权限差异**
> - 对编译好的 **ELF 二进制程序**（如 C 语言编译产物），只要拥有 **`x`** 权限（即便没有 `r` 权限，如 `--x`），Linux 内核就能把它加载进内存执行——这也是很多 CTF 题目把二进制设成 `111` 或 `511`（不让你直接 `cat` 偷看，却允许你运行）的原因！
> - 对 **Shell 脚本 / Python 脚本**（开头带 `#!/bin/bash` 或 `#!/usr/bin/env python3`），你**必须同时拥有 `r` 和 `x` 权限**才能直接运行，因为内核启动的是 `/bin/bash` 或 `python3` 解释器，解释器必须“读取（`r`）”脚本文本内容才能逐行解释执行。

#### 关卡 6：Permission Tweaking Practice（权限微调连续实战）
进入这一关后，靶场要求你运行 **`/challenge/run`** 启动交互式实战考核。程序会不断出题，要求你对目标文件 **`/challenge/pwn`** 的权限位进行微调（例如“给用户组增加写权限，同时移除其他人的读权限”），并且要求**连续答对多轮（如 8 轮）不出错**；只要错一次，连胜计数就会清零重来！全部通过后，考核程序会放开 `/flag` 或输出 flag。

应对这种连胜考核的稳妥策略是：
1. 每看到一轮题目提示，先花两秒确认：**当前权限是什么**、**目标权限是什么**、**只需要改哪个角色（`u`/`g`/`o`/`a`）的哪一位（`r`/`w`/`x`）**；
2. 用 `chmod` 的 `+`/`-` 微调（例如 `chmod g+w,o-r /challenge/pwn`），完成后再输入 `/challenge/run` 提交验证（或直接在另一行 `ls -l /challenge/pwn` 肉眼复核无误后再验证，绝不手滑断连胜！）。

#### 关卡 7：Permissions Setting Practice（权限精确设置实战）
如果说关卡 6 考验的是“在旧权限基础上加加减减（`+`/`-`）”，那么 **关卡 7：Permissions Setting Practice** 考验的就是**不管文件原来是什么乱七八糟的权限，一招精准覆写到位**！

在这一关里，`/challenge/run` 会直接给出目标权限状态（例如 `rw-r-----` 或 `r-x--x---`），同样要求你连续多次把 `/challenge/pwn` 设为分毫不差的目标状态。此时你有两种同样丝滑的高手解法：

```bash
# 假设本轮题目要求将 /challenge/pwn 精确设置为：rw-r-----（属主读写，属组只读，其他人无权限）

# 解法 A：符号覆写模式（= 会自动清掉未列出的位，逗号连接三组）
chmod u=rw,g=r,o= /challenge/pwn

# 解法 B：八进制数字模式（秒算 rw-=6, r--=4, ---=0，敲起来最快且绝不漏清旧权限！）
chmod 640 /challenge/pwn

# 肉眼复核结果是否与题目要求逐字符一致，再提交验证
ls -l /challenge/pwn
/challenge/run
```

实测你会发现：**八进制模式（如 `640`、`751`、`400`）在“全量精确设定”场景下既短又稳**，因为哪怕原文件之前残留了各种杂七杂八的权限位，三位八进制数字也会直接覆盖全部 9 个普通权限位，绝无残留隐患！

> [!TIP]
> **逆向视角衔接 2：从文件 `rwx` 到内存段 `R/W/X` 与 `NX` 保护**
> 当你进入后续阶段的二进制逆向（ELF 解析、GDB 调试、Ghidra 反编译）与漏洞利用时，你会惊喜地发现 `rwx` 三个字母无处不在：
> 1. 刚拿到 CTF 逆向题附件或自己生成的测试样本时，第一条命令几乎永远是 `chmod +x ./crackme`，否则连 `./crackme` 和 `gdb ./crackme` 都跑不起来；
> 2. 更底层地看，ELF 可执行文件加载到内存后，每个内存页也同样带有 **`R`（可读）、`W`（可写）、`X`（可执行）** 三位硬件保护标志（在 GDB 里用 `vmmap` 就能看到）。现代操作系统默认强制实施 **W^X（Write XOR Execute，写与执行互斥，即著名的 NX/DEP 保护）**——代码段是 `r-x`（可执行但不能改），栈和堆是 `rw-`（可读写但不能当机器码执行）。你今天在文件系统上建立的“最小权限直觉”，正是明天理解内存安全与漏洞攻防的底层思维同源！

### 4. 权限操作高频避坑清单

在实际使用 `chmod` 与 `chown` 时，下面这四类坑点几乎每个初学者都会踩中至少一次，务必提前避开：

> [!WARNING]
> **常见坑点与避坑指南（血泪总结）**
> 1. **绝对不要养成“报错就 `chmod -R 777`”的恶习！** `777` 会把读写执行权限敞开给全系统每一个账号（甚至包括被攻破的低权限 Web 服务账号）。不仅极其危险，而且很多注重安全的程序会**直接拒绝权限过宽的文件**——最著名的例子就是 OpenSSH：如果你的私钥 `~/.ssh/id_rsa` 权限不是 `600`（或 `400`），`ssh` 会直接报错 `WARNING: UNPROTECTED PRIVATE KEY FILE!` 并拒绝连接。
> 2. **警惕目录缺少 `x` 位导致的“薛定谔的文件”**：如果你给一个目录设置了 `r--`（`400`，有读无执行），运行 `ls dir/` 时你会诡异地看到文件名列表，但紧接着报 `Permission denied`，既无法 `ls -l dir/` 查看属性，也无法 `cd dir` 或 `cat dir/file`。记住：**目录要能正常访问，几乎必须带着 `x` 位**（常见为 `755` 或 `700`）。
> 3. **警惕 `chmod +x` 与 `chmod a+x` 的细微差别**：不写作用对象直接写 `chmod +x file` 时，权限变更会受到当前 Shell 的 **`umask`**（默认权限掩码，通常为 `0022` 或 `0002`）过滤；而明确写出 **`chmod a+x file`** 则会无视 `umask`，强制给 `u`、`g`、`o` 三者全部加上 `x`。做靶场和写自动化脚本时，显式写明 `u` / `g` / `o` / `a` 更不容易踩坑。
> 4. **安全特性：`chown` 会自动清空 SUID/SGID 位**：在真实 Linux 内核里，为了防止恶意用户钻空子，一旦对带 SUID 位的文件执行 `chown` 更改属主，内核会自动剥离它原本的 SUID/SGID 特殊位。

---

## 四、皇冠上的明珠：SUID 特殊权限位与权限提升揭秘（关卡 8）

现在，我们来揭晓从上一课一直埋到现在的终极谜题！

还记得关卡 1 里的那个反常识现象吗？
- `/flag` 的权限是 `-r-------- 1 root root`，普通用户 `hacker` 根本无权读取；
- 可是前面每一关，为什么我们以 `hacker` 身份去运行 `/challenge/run` 或 `passwd`、`su`、`sudo` 这些命令时，**它们却能堂而皇之地读取 `/flag` 或修改只属于 `root` 的 `/etc/shadow`？**

答案就藏在普通 9 位权限之上的“第 4 组神秘开关”——**特殊权限位（Special Permission Bits）**，其中最耀眼、也是安全攻防最核心的一位，就是 **SUID（Set User ID）**！

### 1. SUID 到底施了什么魔法？Real UID vs. Effective UID

在 Linux 内核看来，每一个正在运行的进程其实同时挂着两块（严格说是三块，含 Saved UID）身份牌：
- **Real UID（RUID，真实用户 ID）**：记录“**到底是谁启动了这个进程**”（例如你以 `hacker` 登录并运行程序，RUID 就是 `1000`）。
- **Effective UID（EUID，有效用户 ID）**：记录“**内核做权限检查时真正认的身份**”。平时运行普通程序时，`EUID == RUID`（还是 `1000`）。

但是，如果一个**可执行文件**被打开了 **SUID 位**，当你运行它时，Linux 内核在 `execve` 加载程序的一瞬间会触发一个特殊动作：

> **将新进程的 Effective UID（EUID）临时切换为该可执行文件的“属主（Owner）”的 UID！**

如果这个可执行文件的属主恰好是 **`root`（UID 0）**，那么即便启动它的是普通用户 `hacker`，这个程序运行起来之后也会瞬间披上 `root` 的尚方宝剑（`EUID = 0`），拥有读取 `/flag` 乃至接管整个系统的权限！

用下面这张时序图，你可以一眼看清普通用户通过 SUID 二进制完成提权的全过程：

```mermaid
sequenceDiagram
    participant H as "普通用户 hacker (UID=1000)"
    participant K as "Linux 内核 (execve 与权限检查)"
    participant P as "目标程序 /challenge/getroot (属主 root)"
    participant F as "机密文件 /flag (-r-------- root:root)"

    H->>K: "1. 直接尝试 cat /flag"
    K->>F: "检查权限：进程 EUID=1000，非 root 属主且 o=---"
    K-->>H: "拒绝访问：Permission denied"

    H->>K: "2. 执行 chmod u+s /challenge/getroot（本关允许）"
    K-->>P: "文件模式更新为 -rwsr-xr-x (4755)，激活 SUID 位"

    H->>K: "3. 运行 /challenge/getroot"
    K->>P: "检测到 SUID 位且文件属主为 root (UID=0)"
    K->>P: "启动进程：RUID=1000，但强制将 EUID 提升为 0 (root)!"
    P-->>H: "拉起一个特权 root Shell (root@dojo:~#)"

    H->>K: "4. 在 root Shell 中执行 cat /flag"
    K->>F: "检查权限：进程 EUID=0 (root)，匹配属主/特权放行!"
    K-->>H: "成功输出 pwn.college{...}"
```

### 2. 如何识别与设置 SUID（以及它的两位兄弟 SGID 与 Sticky Bit）

在 `ls -l` 的输出中，SUID 位并不会多占一个字符，而是**叠加显示在属主（`u`）的第 3 位（原本放 `x` 的位置）**，变成字母 **`s`**（或大写 `S`）：
- **`-rwsr-xr-x`（小写 `s`）**：属主**既有 `x`（执行）权限，又开启了 SUID 位**——这是有效且正常工作的 SUID 程序（例如 `/usr/bin/passwd`、`/usr/bin/sudo`）。
- **`-rwSr-xr-x`（大写 `S`）**：开启了 SUID 位，但属主**缺少 `x`（执行）权限**！这通常意味着配置失误，连可执行都没有，SUID 自然也无法发挥作用。

用 `chmod` 设置 SUID 有两种完全等价的方式：
- **符号模式**：`chmod u+s <文件>`（移除则是 `chmod u-s <文件>`）
- **4 位八进制模式**：在原本 3 位数字前面再加 **第 1 位特殊位数字**！SUID 占权重 **`4`**，所以 `-rwsr-xr-x` 对应的就是 **`4755`**！

为了知识体系完整，我们顺便认识另外两个同样位于第 1 位八进制数字的兄弟特殊位：

| 特殊权限位 | 符号写法 | 八进制前缀权重 | `ls -l` 显示位置 | 典型作用与常见实例 |
| :--- | :---: | :---: | :--- | :--- |
| **SUID** (Set User ID) | `u+s` | **`4`**（如 `4755`） | 属主执行位 `s`/`S`（`-rwsr-xr-x`） | 运行该程序时进程 `EUID` 临时变为文件属主（如 `/usr/bin/sudo`、`/usr/bin/passwd`） |
| **SGID** (Set Group ID) | `g+s` | **`2`**（如 `2755`） | 属组执行位 `s`/`S`（`-rwxr-sr-x`） | 对程序：运行时 `EGID` 变为文件属组；对目录：在其中新建的文件自动继承该目录的属组 |
| **Sticky Bit** (粘滞位) | `+t` | **`1`**（如 `1777`） | 其他人执行位 `t`/`T`（`drwxrwxrwt`） | 仅对目录有实际意义：所有人都能在目录里建文件，但**只能删除自己拥有的文件**（典型代表就是 `/tmp`！） |

不信你现在就可以在任何 Linux 终端里跑 `ls -ld /tmp` 和 `ls -l /usr/bin/passwd`，立刻能亲眼见到 `drwxrwxrwt`（`1777`）和 `-rwsr-xr-x`（`4755`）！

### 3. 关卡 8：The SUID Bit（亲手激活 SUID 拿下 `root` Shell）

来到本模块的压轴大关 **The SUID Bit**！靶场在 `/challenge/getroot` 放置了一个属主为 `root` 的程序，它的功能是给你弹出一个高权限 Shell——但初始状态下，它**没有开启 SUID 位**！如果你直接运行 `/challenge/getroot`，因为进程依然是普通用户 `hacker`（`EUID=1000`），它根本提不了权。

本关特意赋予了你对 `/challenge/getroot` 运行 `chmod` 的权限，让你亲手给它贴上 SUID 标签，感受权限边界被撬开的瞬间：

```bash
# 1. 先检查 /challenge/getroot 的初始权限（属主 root，尚未带 s 位）
ls -l /challenge/getroot

# 2. 尝试直接运行（观察它因缺少 SUID 位而无法变成 root）
/challenge/getroot

# 3. 为 /challenge/getroot 添加 SUID 位（也可使用 chmod 4755 /challenge/getroot）
chmod u+s /challenge/getroot

# 4. 再次查看，确认属主执行位已变成闪亮的小写 s（-rwsr-xr-x）
ls -l /challenge/getroot

# 5. 再次执行 /challenge/getroot，成功拉起 root Shell！
/challenge/getroot
```

进入 `root` Shell 后，检查当前身份并读取最终的 `/flag`：

```bash
# 在弹出的 root Shell 中确认身份并夺旗
id
cat /flag
```

典型终端输出示意：

```text
hacker@dojo:~$ ls -l /challenge/getroot
-rwxr-xr-x 1 root root 16632 Jul 4 05:00 /challenge/getroot
hacker@dojo:~$ chmod u+s /challenge/getroot
hacker@dojo:~$ ls -l /challenge/getroot
-rwsr-xr-x 1 root root 16632 Jul 4 05:00 /challenge/getroot
hacker@dojo:~$ /challenge/getroot
root@dojo:~# id
uid=0(root) gid=1000(hacker) groups=1000(hacker)
root@dojo:~# cat /flag
pwn.college{...}
```

看到命令行提示符从 `hacker@dojo:~$` 变成 `root@dojo:~#` 的那一刻，你就彻底打通了 Linux 多用户、文件权限、以及后续所有二进制提权挑战（PWN）的底层脉络！

> [!TIP]
> **逆向视角衔接 3：为什么 SUID 二进制是逆向工程与本地提权的“头号猎物”？**
> 1. **渗透与 CTF 信息搜集第一招**：当你拿到一台目标 Linux 机器的普通用户 Shell，想找突破口提权到 `root` 时，最经典的一条侦察命令就是全盘搜索带 SUID 位的程序：
>    ```bash
>    find / -perm -4000 -type f 2>/dev/null
>    ```
>    一旦在输出结果里发现除了系统自带工具之外的“自定义/第三方 SUID 二进制文件”，它就是你扔进 Ghidra / IDA Pro 反编译、寻找缓冲区溢出或命令注入漏洞的**首要逆向目标**！因为只要你能劫持一个 `root` 属主的 SUID 程序的控制流，你就直接拿到了 `root`！
> 2. **为什么内核默认忽略脚本上的 SUID 位？** 如果你给一个 `#!/bin/bash` 或 `#!/usr/bin/env python3` 文本脚本设了 `chmod u+s`，Linux 内核在执行时会**刻意无视它的 SUID 位**（历史上的 TOCTOU 竞争条件与环境变量劫持风险极高）。正因如此，真实系统里真正带有 SUID 权限的几乎清一色都是 **C/C++ 编译出的原生 ELF 二进制文件**——这也正是为什么做系统安全必须学好 C 语言和二进制逆向的根本原因！

---

## 五、综合演练：本地沙箱实验与 Python 底层权限位解析

在去 `pwn.college` 线上通关之前（或通关之后想进一步吃透原理），强烈推荐你在自己的 Linux 终端里亲手跑一遍下面两个**100% 安全、仅在 `/tmp` 下执行**的小实验。

### 实验 1：用 Bash 直观验证 `chmod`、`stat` 与“目录缺少 `x` 权限”陷阱

```bash
#!/usr/bin/env bash
# 在 /tmp 下创建独立沙箱目录，避免污染工作区
mkdir -p /tmp/perm_lab/secret_box
cd /tmp/perm_lab

# 1. 创建测试文件并写入内容
echo "Hello Reverse Engineering!" > /tmp/perm_lab/secret_box/note.txt

# 2. 用 stat 命令同时打印 4 位八进制权限(%a)、符号权限(%A) 与 属主:属组(%U:%G)
echo "=== 初始状态 ==="
stat -c '%a %A %U:%G %n' secret_box secret_box/note.txt

# 3. 故意剥夺目录的 x（穿越）权限，仅保留 r（读）权限（chmod 400）
chmod 400 secret_box
echo "=== 目录仅设 400 (r--------) 后尝试列出与读取 ==="
ls secret_box 2>&1 || true
cat secret_box/note.txt 2>&1 || true

# 4. 恢复目录为 700 (rwx------)，并将文件权限收紧为八进制 600 (rw-------)
chmod 700 secret_box
chmod 600 secret_box/note.txt
echo "=== 恢复目录 700 且文件设为 600 后 ==="
stat -c '%a %A %U:%G %n' secret_box secret_box/note.txt
cat secret_box/note.txt

# 5. 演示给普通文件设置 SUID 位（注意：属主是当前用户自己，仅演示权限位显示效果）
chmod 4755 secret_box/note.txt
echo "=== 设置 4755 后（观察属主执行位变为小写 s） ==="
stat -c '%a %A %U:%G %n' secret_box/note.txt

# 6. 演示“设了 SUID 却忘了给 x 权限”会出现大写 S
chmod 4644 secret_box/note.txt
echo "=== 设置 4644 后（无执行位时显示大写 S） ==="
stat -c '%a %A %U:%G %n' secret_box/note.txt

# 7. 清理临时沙箱目录
cd /tmp && rm -rf /tmp/perm_lab
```

典型终端输出如下：

```text
=== 初始状态 ===
755 drwxr-xr-x hacker:hacker secret_box
644 -rw-r--r-- hacker:hacker secret_box/note.txt
=== 目录仅设 400 (r--------) 后尝试列出与读取 ===
note.txt
cat: secret_box/note.txt: Permission denied
=== 恢复目录 700 且文件设为 600 后 ===
700 drwx------ hacker:hacker secret_box
600 -rw------- hacker:hacker secret_box/note.txt
Hello Reverse Engineering!
=== 设置 4755 后（观察属主执行位变为小写 s） ===
4755 -rwsr-xr-x hacker:hacker secret_box/note.txt
=== 设置 4644 后（无执行位时显示大写 S） ===
4644 -rwSr--r-- hacker:hacker secret_box/note.txt
```

看到第 3 步的结果了吗？目录只有 `r` 没有 `x` 时，`ls secret_box` 竟然能看见 `note.txt` 这个名字，但 `cat secret_box/note.txt` 立刻报错 `Permission denied`！亲手跑完这一遍，你再也不会忘记目录 `x` 位的真正含义。

### 实验 2：用 Python 剖析 Linux 内核的 `st_mode` 二进制位掩码

前面我们说过，文件权限在操作系统底层其实就是一个**整数的二进制比特位**。下面我们写一段不到 35 行的 Python 脚本，直接调用 `os.stat()` 读取系统文件的 `st_mode` 整数，用**位运算（`&` 按位与）**把它拆成二进制、八进制、符号权限串，并自动检测是否带有 SUID / SGID / Sticky 位！

你可以将以下脚本保存为 `/tmp/inspect_perm.py` 并运行：

```python
#!/usr/bin/env python3
"""使用 Python os.stat 与位运算剖析 Linux 文件的底层权限位（st_mode）"""
import os
import stat
import sys


def inspect_path(path: str) -> None:
    """读取指定路径的 inode 元数据，并拆解其 12 位权限位掩码"""
    st = os.lstat(path)  # 使用 lstat 避免自动跟随符号链接
    mode = st.st_mode    # 完整的 16 位文件类型 + 权限模式整数
    perm_bits = stat.S_IMODE(mode)  # 提取低 12 位（3 位特殊位 + 9 位 rwx 位）

    # 使用位掩码（Bitmask）分别检测 SUID / SGID / Sticky 特殊位
    flags = []
    if perm_bits & stat.S_ISUID:
        flags.append("SUID(04000)")
    if perm_bits & stat.S_ISGID:
        flags.append("SGID(02000)")
    if perm_bits & stat.S_ISVTX:
        flags.append("Sticky(01000)")

    print(f"路径: {path}")
    print(f"  符号模式 : {stat.filemode(mode)}")
    print(f"  八进制数 : {oct(perm_bits)}  (4位简写: {perm_bits:04o})")
    print(f"  12位二进制: {perm_bits:012b}  (前3位特殊位 | 属主 | 属组 | 其他人)")
    print(f"  特殊标记 : {', '.join(flags) if flags else '无'}")
    print(f"  UID / GID: uid={st.st_uid}, gid={st.st_gid}\n")


if __name__ == "__main__":
    # 默认检测几个极具代表性的 Linux 系统路径，也支持通过命令行参数传入自定义路径
    targets = sys.argv[1:] or ["/etc/passwd", "/tmp", "/usr/bin/passwd"]
    for target in targets:
        if os.path.exists(target):
            inspect_path(target)
```

运行命令：

```bash
python3 /tmp/inspect_perm.py
```

典型终端输出（不同 Linux 发行版上 `/usr/bin/passwd` 的权限可能略有细微差异，主流 Ubuntu/Debian 上为 `4755`）：

```text
路径: /etc/passwd
  符号模式 : -rw-r--r--
  八进制数 : 0o644  (4位简写: 0644)
  12位二进制: 000110100100  (前3位特殊位 | 属主 | 属组 | 其他人)
  特殊标记 : 无
  UID / GID: uid=0, gid=0

路径: /tmp
  符号模式 : drwxrwxrwt
  八进制数 : 0o1777  (4位简写: 1777)
  12位二进制: 001111111111  (前3位特殊位 | 属主 | 属组 | 其他人)
  特殊标记 : Sticky(01000)
  UID / GID: uid=0, gid=0

路径: /usr/bin/passwd
  符号模式 : -rwsr-xr-x
  八进制数 : 0o4755  (4位简写: 4755)
  12位二进制: 100111101101  (前3位特殊位 | 属主 | 属组 | 其他人)
  特殊标记 : SUID(04000)
  UID / GID: uid=0, gid=0
```

看最后一行 `100 111 101 101`：最高位那个 `100`（八进制 `4`）就是 SUID，后面紧跟着 `111`（`7`）、`101`（`5`）、`101`（`5`）！当你用 Python 亲眼把 `4755` 还原成 `100111101101` 那一刻，Linux 文件权限在你脑子里就再也不是死记硬背的字符，而是清清楚楚的 **12 个二进制比特位**！

---

## 课后动手小练习

> 建议先自己独立思考或在本地终端验证，再展开参考答案核对。同时别忘了打开 [pwn.college — Perceiving Permissions](https://pwn.college/linux-luminarium/permissions/) 亲自拿下全部 8 面绿旗！

### 练习 1：符号权限、八进制数字与特殊位互转速测

请完成以下 4 个互转与排错小题：
1. 将权限字符串 `-rwxr-x---` 转换为 **3 位八进制数字**，并写出用符号模式 `=` 一次性精确设定的 `chmod` 命令（假设目标文件名为 `tool`）。
2. 将权限字符串 `drwxrwxrwt` 转换为 **4 位八进制数字**，并说明末尾的 `t` 是什么权限位、起什么作用。
3. 将八进制模式 **`4750`** 还原为 10 位 `ls -l` 风格的普通文件权限字符串。
4. 某管理员执行完一条 `chmod` 后，看到文件权限显示为 `-rwSr-xr-x`（注意大写的 **`S`**）。请解释为什么会出现大写 `S`，以及应该运行哪条 `chmod` 命令修复它？

<details>
<summary>点击查看参考答案与解析</summary>

1. **`-rwxr-x---` 转换**：
   - 拆组计算：`rwx` = `4+2+1` = **`7`**，`r-x` = `4+0+1` = **`5`**，`---` = **`0`**，因此 3 位八进制数是 **`750`**。
   - 符号覆写命令：`chmod u=rwx,g=rx,o= tool`（或直接 `chmod 750 tool`）。
2. **`drwxrwxrwt` 转换**：
   - 特殊位只有 Sticky Bit（`t`，权重 `1`），后面三组均为 `rwx`（`7`、`7`、`7`），因此 4 位八进制数是 **`1777`**。
   - 末尾的 `t` 是 **Sticky Bit（粘滞位）**，作用在公共可写目录（如 `/tmp`）上，防止普通用户随意删除或重命名其他用户在该目录中创建的文件。
3. **`4750` 还原**：
   - 第 1 位 `4` 代表 **SUID 位**；属主 `7`（`rwx`）叠加 SUID 变成 **`rws`**；属组 `5` 是 **`r-x`**；其他人 `0` 是 **`---`**。
   - 完整普通文件权限串为：**`-rwsr-x---`**。
4. **大写 `S` 排错**：
   - 原因：该文件被设置了 SUID 位，但**属主缺少执行（`x`）权限**（原本是 `4655` 而不是 `4755`）。对于不能执行的文件，SUID 不会生效。
   - 修复命令：`chmod u+x <文件名>`（或者直接用八进制覆盖为 `chmod 4755 <文件名>`），修复后大写 `S` 会变为小写 `s`（`-rwsr-xr-x`）。

</details>

### 练习 2：内核 `u → g → o` 权限裁决陷阱诊断

假设某台 Linux 机器上存在一个普通文件 `/tmp/puzzle.txt`，用 `ls -l` 查看结果如下：

```text
----r--r-- 1 hacker analysts 42 May 22 14:00 /tmp/puzzle.txt
```

已知用户 `hacker` 同时也是用户组 `analysts` 的成员。请问：
1. 用户 `hacker` 执行 `cat /tmp/puzzle.txt` 会成功输出内容，还是报 `Permission denied`？**为什么？**
2. 另一位同样在 `analysts` 组里、但用户名叫 `alice` 的普通用户执行 `cat /tmp/puzzle.txt`，结果又是什么？
3. 在**不切换 `root` 身份**的前提下，用户 `hacker` 能不能自己把权限改回可读并查看这个文件？该用哪条命令？

<details>
<summary>点击查看参考答案与解析</summary>

1. **`hacker` 会报 `Permission denied`！**
   - 原因：Linux 内核按严格顺序 **`属主(u) → 属组(g) → 其他人(o)`** 做**匹配即停止（短路）**检查。因为 `hacker` 是 `/tmp/puzzle.txt` 的**属主**，内核匹配到属主位 `---` 后直接裁决“无读权限并拒绝”，**绝不会再去参考后面的属组位 `r--` 或其他人位 `r--`**！
2. **`alice` 会成功读出文件内容！**
   - 原因：`alice` 不是文件属主（跳过 `u`），接着匹配到她属于文件属组 `analysts`，于是套用中间三位 `r--`，拥有读权限，成功读取。
3. **可以！**
   - 原因：在 POSIX 自主访问控制（DAC）下，**文件属主始终有权修改自己名下文件的权限位**（哪怕当前属主位是 `---`）。
   - 修复并读取命令：
     ```bash
     chmod u+r /tmp/puzzle.txt
     cat /tmp/puzzle.txt
     ```

</details>

### 练习 3：逆向与安全热身——审计系统中的 SUID 可执行文件

在本地 Linux 终端中，使用一条只读的 `find` 命令找出 `/usr/bin` 目录下所有带 **SUID 位**的普通文件，并用 `ls -lh` 打印出它们的权限与归属；然后用本课的思路写一段简短的 Python 代码，只扫描 `/usr/bin` 目录（不递归子目录），打印出所有带 SUID 位且属于 `root`（`uid == 0`）的程序路径及 4 位八进制权限。

<details>
<summary>点击查看参考答案与解析</summary>

**方法一：使用 `find` 命令一键侦察（渗透与安全审计高频命令）**

```bash
# 在 /usr/bin 中查找普通文件(-type f)且包含 SUID 位(-perm -4000)的程序
# -exec ls -lh {} + 用于批量打印详细权限与属主；2>/dev/null 屏蔽无权访问目录的报错
find /usr/bin -maxdepth 1 -type f -perm -4000 -exec ls -lh {} + 2>/dev/null
```

**方法二：使用 Python 标准库编写小型 SUID 审计脚本**

```python
#!/usr/bin/env python3
"""扫描 /usr/bin 中属主为 root 且开启了 SUID 位的普通可执行文件"""
import os
import stat

target_dir = "/usr/bin"
print(f"[*] 正在审计 {target_dir} 下的 root SUID 程序：")

for entry in sorted(os.scandir(target_dir), key=lambda e: e.name):
    try:
        # follow_symlinks=False 等价于 lstat，只检查真实文件而非软链接
        st = entry.stat(follow_symlinks=False)
    except OSError:
        continue

    # 必须同时满足：1) 是普通文件  2) 属主是 root (uid == 0)  3) 开启了 SUID 位
    is_regular = stat.S_ISREG(st.st_mode)
    is_root_owned = st.st_uid == 0
    has_suid = bool(st.st_mode & stat.S_ISUID)

    if is_regular and is_root_owned and has_suid:
        mode_oct = f"{stat.S_IMODE(st.st_mode):04o}"
        mode_str = stat.filemode(st.st_mode)
        print(f"  {mode_oct}  {mode_str}  {entry.path}")
```

运行后你会在终端看到 `passwd`、`su`、`sudo`、`mount`、`chsh` 等经典的系统特权二进制程序。将来在真实 CTF 提权环境或嵌入式固件镜像里跑类似的审计脚本，一旦列表里冒出一个陌生的自定义程序，你就立刻锁定了逆向与漏洞挖掘的黄金入口！

</details>

<!-- NEXT_STEP_NAV_START -->
---

> ⬅️ 上一课：[Untangling Users（理清 Linux 多用户体系与提权基础）](./13-dojo-untangling-users.md) ｜ 📖 [本课目录](./README.md) ｜ ➡️ 下一课：[Chaining Commands（命令链式组合与 Shell 脚本编程入门）](./15-dojo-chaining-commands.md)
