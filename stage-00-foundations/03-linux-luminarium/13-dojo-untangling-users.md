# 靶场模块 10：Untangling Users（理清 Linux 多用户体系与提权基础）

> 📍 **当前位置**：[首页](../../README.md) › [🧭 通关向导](../../LEARNING-PATH.md) › [阶段 0](../README.md) › [0.3 Linux 命令行实操（Linux Luminarium）](./README.md) › 第 13 / 20 课

> | 项目 | 内容 |
> | :--- | :--- |
> | **所属阶段** | [阶段 0：通用打底——Python、计算机通识与 Linux](../README.md) |
> | **所属课程** | [0.3 Linux 命令行实操 — pwn.college Linux Luminarium](./README.md)（第 13 / 20 课） |
> | **原视频 / 课程链接** | [Linux Luminarium Dojo Module 10: Untangling Users（在线靶场模块）](https://pwn.college/linux-luminarium/users/) |
> | **官方参考资料** | [pwn.college Linux Luminarium 总入口](https://pwn.college/linux-luminarium/) ｜ Linux 手册页 `man 5 passwd`、`man 5 shadow`、`man 1 su`、`man 8 sudo` |
> | **前置知识** | 已完成前序模块（特别是 [模块 3：Comprehending Commands](./06-dojo-comprehending-commands.md)、[模块 8：Data Manipulation](./11-dojo-data-manipulation.md) 与 [模块 9：Processes and Jobs](./12-dojo-processes-and-jobs.md)），熟悉 `cat`、`grep`、`ls -l` 与基础进程概念 |
> | **资料溯源** | 基于 pwn.college Linux Luminarium 官方模块《Untangling Users》全部 4 个实操关卡正文，结合 Linux 标准多用户认证机制（`/etc/passwd`、`/etc/shadow`、SUID、`su`、John the Ripper 与 `sudo`）系统编写 |

---

## 本节学习目标

学完并亲手练完本模块的全部 4 个关卡后，你将能够：

1. 看懂 `/etc/passwd` 的 7 个冒号分隔字段，准确区分 `root` 管理员账号、普通交互用户（如 `hacker`）以及系统服务/工具账号（如 `www-data`、`sshd`、`nobody`）。
2. 解释 `su`（Substitute User）为何能把普通用户切换为 `root` 或其他用户，理解其可执行文件上 **SUID 位**（`-rwsr-xr-x` 中的 `s`）所起的关键作用。
3. 说清 Linux 为何将密码从 `/etc/passwd` 迁移至仅限高权限读取的 `/etc/shadow`，读懂 `$id$salt$hash` 单向加盐哈希格式，并能使用 **John the Ripper（`john`）** 对泄露的影子文件实施离线密码破解。
4. 掌握现代 Linux 提权标准 **`sudo`（Substitute User, Do）** 的核心用法（`sudo <cmd>`、`sudo -u`、`sudo -l`），说清 `sudo` 相比传统 `su` 在安全与审计上的压倒性优势。

---

## 核心英文术语对照表

> [!NOTE]
> Linux 的权限与安全模型高度围绕“用户身份（Identity）”展开。本表整理了本模块及后续权限、逆向与漏洞利用章节中反复出现的 12 个核心英文术语。

| 英文术语 | 中文含义 | 本课核心理解 |
| :--- | :--- | :--- |
| **Multi-User System** | 多用户操作系统 | Linux 与生俱来的设计模型：一台机器同时存在管理员、普通人与大量后台服务账号，彼此通过权限边界隔离 |
| **root (Superuser)** | 超级用户 / 系统管理员 | Linux 系统中权限最高的账号，其用户编号（UID）恒为 `0`，几乎不受常规文件权限限制 |
| **UID (User ID)** | 用户标识符 | Linux 内核真正用来识别用户身份的纯数字编号（例如 `root` 是 `0`，`hacker` 是 `1000`）；用户名只是给人看的别名 |
| **GID (Group ID)** | 组标识符 | 用户所属默认用户组的数字编号，用于批量管理一类用户的共享权限（下一课将展开权限与用户组） |
| **`/etc/passwd`** | 系统用户账户列表文件 | 因历史原因得名，现今已不存密码，仅以冒号分隔保存全系统所有账号的基础档案（全员可读） |
| **`/etc/shadow`** | 影子密码文件 | 专门存放各用户单向密码哈希及口令过期策略的敏感文件，严格限制仅 `root` 等高权限主体可读 |
| **Service / Utility Account** | 服务账号 / 工具账号 | 供特定后台程序运行的隔离账号（如 `mysql`、`www-data`、`nobody`），通常禁止直接交互登录 |
| **Privilege Escalation** | 权限提升（提权） | 从低权限账号（如 `hacker`）跨越安全边界获取高权限身份（如 `root`）的过程，是攻防对抗的核心目标 |
| **SUID (Set User ID)** | 设置用户 ID 特殊权限位 | 施加在可执行文件上的特殊权限标志（`ls -l` 中显示为 `s`），使普通人运行它时临时拥有文件属主（如 `root`）的权限 |
| **`su` (Substitute User)** | 切换用户命令 | 老牌身份切换工具；不带参数默认切换为 `root`，带用户名则切换为指定用户，需验证目标账号的密码 |
| **Password Hash & Salt** | 密码哈希与盐值 | 不可逆单向摘要算法的结果；在计算前混入随机字符串“盐值（Salt）”可防止相同密码产生相同哈希，抵御彩虹表攻击 |
| **`sudo` (Substitute User, Do)** | 代理执行命令工具 | 现代 Linux 提权标准，本义为“以另一用户身份执行单条命令”，依托细粒度策略文件 `/etc/sudoers` 实现可审计授权 |

---

## 一、模块全景：你并不是机器里唯一的“幽灵”

打开 pwn.college 的 **Untangling Users** 模块首页，官方第一句就抛出了一个极具黑客电影感的反问：

> *“Did you think you, `hacker`, are the sole ghost in the machine? There are MANY users on a typical Linux system!”*
> （你以为你——`hacker`——是这台机器里唯一的“幽灵”吗？一台典型的 Linux 系统上其实住着**许许多多**用户！）

很多刚从个人 Windows 或 macOS 过渡到 Linux 的学习者，常常默认“电脑是我一个人的，所以系统里只有我一个账号”。但 Linux 脱胎于 1970 年代的大型分时主机系统 Unix——从诞生第一天起，它就假设“几十个人和几十个后台服务同时共用一台计算机”。为了防止某个普通用户误删核心文件，也为了防止某个对外提供服务的网页服务器程序一旦被攻破就顺带接管整台机器，Linux 为不同的“角色”分别设立了独立的用户身份。

在 **Untangling Users** 模块中，官方安排了 **4 个循序渐进的实操关卡**，带你完整走一遍“认识用户 → 切换用户 → 密码存储与破解 → 现代授权提权”的知识闭环：

```mermaid
flowchart TD
    M["模块 10：Untangling Users 学习路线"] --> S0["基础认知：解剖 /etc/passwd 多用户体系"]
    S0 --> L1["关卡 1：Becoming root with su（用 su + root 密码提权）"]
    L1 --> L2["关卡 2：Other users with su（用 su 切换指定普通用户）"]
    L2 --> L3["关卡 3：Cracking passwords（破解泄露的 shadow 哈希后切换用户）"]
    L3 --> L4["关卡 4：Using sudo（用现代 sudo 机制按次提权）"]
```

在开始逐一剖析这些关卡之前，先掌握三条在任何 Linux 终端里“确认自己当前是谁”的侦察命令：`whoami`、`id` 与 `groups`。你可以直接在自己的 Linux 终端或 pwn.college 容器里运行它们：

```bash
# 1. 打印当前生效的用户名
whoami

# 2. 打印完整的用户数字编号（uid）、主组编号（gid）以及所属的所有附加组（groups）
id

# 3. 仅打印当前用户所属的全部用户组名称
groups
```

典型终端输出如下：

```text
hacker@dojo:~$ whoami
hacker
hacker@dojo:~$ id
uid=1000(hacker) gid=1000(hacker) groups=1000(hacker)
hacker@dojo:~$ groups
hacker
```

请格外留意 `id` 输出里的两个核心数字：**`uid=1000`** 和 **`gid=1000`**。对 Linux 内核而言，它根本不关心你的名字叫 `hacker` 还是 `alice`——在内核数据结构里，身份是用纯数字 **UID（User ID）** 来裁决的。只要一个进程的 UID 等于 **`0`**，它就是至高无上的 **`root`**。

---

## 二、解剖 `/etc/passwd`：Linux 用户花名册里的 7 个字段

既然一台 Linux 机器上藏着几十个账号，那全系统的“用户花名册”存放在哪里？答案是 **`/etc/passwd`**。

别被它的文件名误导了：它之所以叫 `passwd`（password 的缩写），纯属**历史遗留**——在早期的 Unix 系统中，加密后的密码确实直接躺在这个文件里；但在现代 Linux 中，密码早已搬家到了更隐秘的 `/etc/shadow`，`/etc/passwd` 如今只负责记录系统里有哪些用户以及他们的基础配置。

下面就是 pwn.college 官方 dojo 容器中一段真实的 `/etc/passwd` 内容（你可以随时执行 `cat /etc/passwd` 查看）：

```text
root:x:0:0:root:/root:/bin/bash
daemon:x:1:1:daemon:/usr/sbin:/usr/sbin/nologin
bin:x:2:2:bin:/bin:/usr/sbin/nologin
sys:x:3:3:sys:/dev:/usr/sbin/nologin
sync:x:4:65534:sync:/bin:/bin/sync
games:x:5:60:games:/usr/games:/usr/sbin/nologin
man:x:6:12:man:/var/cache/man:/usr/sbin/nologin
lp:x:7:7:lp:/var/spool/lpd:/usr/sbin/nologin
mail:x:8:8:mail:/var/mail:/usr/sbin/nologin
news:x:9:9:news:/var/spool/news:/usr/sbin/nologin
uucp:x:10:10:uucp:/var/spool/uucp:/usr/sbin/nologin
proxy:x:13:13:proxy:/bin:/usr/sbin/nologin
www-data:x:33:33:www-data:/var/www:/usr/sbin/nologin
backup:x:34:34:backup:/var/backups:/usr/sbin/nologin
list:x:38:38:Mailing List Manager:/var/list:/usr/sbin/nologin
irc:x:39:39:ircd:/var/run/ircd:/usr/sbin/nologin
gnats:x:41:41:Gnats Bug-Reporting System (admin):/var/lib/gnats:/usr/sbin/nologin
nobody:x:65534:65534:nobody:/nonexistent:/usr/sbin/nologin
_apt:x:100:65534::/nonexistent:/usr/sbin/nologin
systemd-timesync:x:101:101:systemd Time Synchronization,,,:/run/systemd:/usr/sbin/nologin
systemd-network:x:102:103:systemd Network Management,,,:/run/systemd:/usr/sbin/nologin
systemd-resolve:x:103:104:systemd Resolver,,,:/run/systemd:/usr/sbin/nologin
mysql:x:104:105:MySQL Server,,,:/nonexistent:/bin/false
messagebus:x:105:106::/nonexistent:/usr/sbin/nologin
sshd:x:106:65534::/run/sshd:/usr/sbin/nologin
hacker:x:1000:1000::/home/hacker:/bin/bash
```

### 2.1 一张图看透每一行的 7 个字段

`/etc/passwd` 中的每一行都代表一个用户账号，整行用英文冒号 **`:`** 严格切分成 **7 个字段**。我们把最后一行 `hacker` 拿出来逐段解剖：

```text
  hacker  :   x   :  1000  :  1000  :  (空)  :  /home/hacker  :  /bin/bash
    │         │       │        │        │            │               │
    ▼         ▼       ▼        ▼        ▼            ▼               ▼
  字段 1    字段 2  字段 3   字段 4   字段 5       字段 6          字段 7
  用户名   密码占位   UID     GID    用户详情      家目录         默认 Shell
```

逐个字段拆解如下：

1. **字段 1 — 用户名（Username）**：登录和命令行显示用的名字，如 `root`、`www-data`、`hacker`。
2. **字段 2 — 密码占位符（Password Placeholder）**：几乎总是单个字母 **`x`**，意思就是“真实密码哈希不在这里，请去 `/etc/shadow` 里找”。
3. **字段 3 — 用户编号（UID）**：内核唯一认准的身份 ID。`root` 永远是 `0`；Debian/Ubuntu 系中普通人类用户一般从 `1000` 起步。
4. **字段 4 — 默认组编号（Primary GID）**：该用户所属主用户组的数字编号。创建新文件时，文件默认归属于这个组。
5. **字段 5 — 用户详细说明（GECOS / Comment）**：可为空（因此会出现 `::` 两个连续冒号），常用来写全名或服务描述，例如 `MySQL Server,,,`。
6. **字段 6 — 家目录（Home Directory）**：用户登录后默认所在的目录（即 `~` 展开的路径）。`root` 是 `/root`，`hacker` 是 `/home/hacker`，而很多纯后台账号则是根本不存在的路径 `/nonexistent`。
7. **字段 7 — 默认登录 Shell（Login Shell）**：用户登录后自动启动的命令行解释器。正常可交互账号通常是 `/bin/bash` 或 `/bin/sh`；而后台服务账号则会被设为 `/usr/sbin/nologin` 或 `/bin/false`——一旦有人试图交互登录这些账号，程序会立刻拒绝并退出。

### 2.2 系统里的三类账号与最小权限思想

看着上面那二十多行账号，其实按用途划分只需要记住三大类：

| 账号类别 | 典型代表 | 常见 UID 范围 | 默认 Shell | 核心作用与安全含义 |
| :--- | :--- | :--- | :--- | :--- |
| **超级管理员** | `root` | 固定为 **`0`** | `/bin/bash` | 掌控整台主机生杀大权，可读写任意文件、加载内核模块、切换任意用户；是所有提权攻击的终极目标 |
| **服务与工具账号** | `www-data`、`mysql`、`sshd`、`nobody` | `1–999` 及 `65534`（`nobody`） | `/usr/sbin/nologin` 或 `/bin/false` | 遵循**最小权限原则（Principle of Least Privilege）**：例如 Web 服务用 `www-data` 运行，即便网站代码存在漏洞，攻击者也只能拿到低权限，无法直接改写系统核心文件；`nobody` 则专门用于运行“不应拥有任何特权”的进程 |
| **普通交互用户** | `hacker`、`zardus` | 通常 **`>= 1000`** | `/bin/bash`、`/bin/zsh` 等 | 供人类操作者日常登录工作，活动范围主要限制在自己的家目录 `/home/<user>` 和 `/tmp` 等公共区域 |

结合你在前面模块学过的管道和文本过滤工具，我们可以用一条命令快速筛出本机**所有拥有交互式 Bash Shell 的账号**，或者审计是否存在**隐蔽的 `UID=0` 账号**：

```bash
# 筛选默认 Shell 以 bash 结尾的用户行
grep '/bash$' /etc/passwd

# 使用 cut 按冒号切分，仅提取第 1 列（用户名）、第 3 列（UID）和第 7 列（默认 Shell）
cut -d ':' -f 1,3,7 /etc/passwd | grep -E ':(0|1[0-9]{3}):'
```

典型终端输出如下：

```text
hacker@dojo:~$ grep '/bash$' /etc/passwd
root:x:0:0:root:/root:/bin/bash
hacker:x:1000:1000::/home/hacker:/bin/bash

hacker@dojo:~$ cut -d ':' -f 1,3,7 /etc/passwd | grep -E ':(0|1[0-9]{3}):'
root:0:/bin/bash
hacker:1000:/bin/bash
```

> [!TIP]
> **逆向视角衔接：固件解包后的“第一眼”为什么总看 `/etc/passwd`？**
> 当你将来学习嵌入式/物联网（IoT）设备逆向（如分析路由器、摄像头固件）时，使用 `binwalk` 解开 SquashFS 根文件系统后，最经典的起手动作之一就是检查固件里的 `etc/passwd` 和 `etc/shadow`：
> 1. 很多老旧物联网设备甚至没有启用 `/etc/shadow`，直接把硬编码密码哈希写在了 `etc/passwd` 的第 2 字段；
> 2. 某些厂商留下的调试后门账号，可能会被伪装成一个不起眼的名字（比如 `support` 或 `diag`），但把第 3 字段 UID 悄悄写成了 **`0`**——只要看懂这 7 个字段，一眼就能把它揪出来！

---

## 三、关卡 1 与关卡 2：`su` 切换用户与 SUID 提权初探

前面我们看到 `hacker` 只是 UID 为 `1000` 的普通用户，而靶场里的 `/flag` 文件通常只有 `root`（或特定关卡目标用户）才有权读取。不仅黑客想变成 `root`，一台机器的合法所有者在安装软件、修改系统配置、排查网络故障时，也经常需要临时获取管理员权限。

Linux 历史上最经典的两个切用户/提权工具就是 **`su`** 和 **`sudo`**。关卡 1 和关卡 2 先带你吃透老牌前辈——**`su`**（**s**ubstitute **u**ser，替换/切换用户）。

### 3.1 灵魂一问：普通人运行 `su`，凭什么能变身 `root`？

稍微动脑想一想就会发现一个很有意思的“先有鸡还是先有蛋”悖论：
- 我现在是普通用户 `hacker`，我连 `/etc/shadow` 都读不了，更没有权限把自己的进程身份改成 `root`；
- 可是当我敲下 `su` 时，它既能去读取 `/etc/shadow` 校验密码，又能在验证通过后直接给我弹出一个 `root` Shell！

秘密就藏在 `/usr/bin/su` 这个可执行文件本身的权限位里。执行 `ls -l /usr/bin/su`，仔细看最前面那一串权限字符：

```bash
# 查看 su 程序文件的权限、属主与大小
ls -l /usr/bin/su
```

官方 dojo 中的典型输出如下：

```text
hacker@dojo:~$ ls -l /usr/bin/su
-rwsr-xr-x 1 root root 232416 Dec 1 11:45 /usr/bin/su
```

请注意前 4 个字符不是常见的 `-rwxr-xr-x`，而是 **`-rwsr-xr-x`**——原本属主可执行位上的 `x` 变成了小写的 **`s`**！

这个 **`s`** 就是 Linux 权限体系中最著名、也是安全界最关注的特殊标志之一：**SUID（Set User ID）位**。

当一个可执行文件同时满足以下两个条件时：
1. 它的文件所有者（Owner）是 `root`；
2. 它的所有者执行权限位上设置了 **SUID 位（`s`）**；

那么，无论系统里哪个普通用户（比如 `hacker`）去运行它，Linux 内核在加载这个进程时，都会把进程的**有效用户 ID（Effective UID，简称 EUID）**临时设为文件所有者的 UID（也就是 **`0`，即 `root`**），而进程的**真实用户 ID（Real UID，简称 RUID）**仍保持为启动者 `hacker`（`1000`）。

于是，`/usr/bin/su` 在运行期间就拥有了 `root` 级执行能力：
- 第一步，利用 `EUID=0` 的身份去读取普通人无权查看的 `/etc/shadow`，核对你输入的密码；
- 第二步，如果密码错了，立刻打印 `su: Authentication failure` 并退出，绝不给权限；
- 第三步，如果密码对了，它就调用内核系统调用将身份彻底切换为目标用户，并启动一个全新的交互式 Shell 交给你！

> [!NOTE]
> 关于 `rwx`、权限数字、文件属主与 SUID/SGID 的完整底层机制，下一课 [模块 11：Perceiving Permissions](./14-dojo-perceiving-permissions.md) 会专门拆开精讲。本课你只需牢牢建立一个核心直觉：**`su` 之所以能合法地完成“平民变管理员”的权限跨越，全靠它的可执行文件贴着一枚由系统授予的 `root` SUID 徽章。**

### 3.2 关卡 1 实战：Becoming root with su

**关卡背景与要点**：
- 不带任何参数直接运行 `su`，默认目标就是 **`root`**。
- 现代 Linux 发行版（如 Ubuntu、pwn.college 的常规环境）为了安全，默认很少设置可用的 `root` 密码，因此日常管理基本不再使用 `su` 直接切 `root`。
- 不过正如官方强调的那样：**只有在本关卡里**，系统特意为 `root` 设置了一个密码——**`hack-the-planet`**。

**完整操作流程与预期输出**：

```bash
# 1. 查看当前用户身份，确认自己是普通用户 hacker
whoami

# 2. 不带参数运行 su，默认请求切换为 root
su
# 此时终端会提示 Password: ，请输入 hack-the-planet 后按回车
# （注意：输入密码时屏幕完全不会显示任何字符！）

# 3. 切换成功后，提示符从 $ 变为 #，再次确认身份并读取 flag
whoami
id
cat /flag

# 4. 完成任务后，输入 exit 退出 root shell，回到原本的 hacker shell
exit
```

典型终端交互过程如下：

```text
hacker@dojo:~$ whoami
hacker
hacker@dojo:~$ su
Password:
root@dojo:/home/hacker# whoami
root
root@dojo:/home/hacker# id
uid=0(root) gid=0(root) groups=0(root)
root@dojo:/home/hacker# cat /flag
pwn.college{...}
root@dojo:/home/hacker# exit
exit
hacker@dojo:~$
```

观察两个极容易忽略但非常实用的视觉信号：
1. **提示符前缀**：从 `hacker@dojo` 变成了 `root@dojo`；
2. **提示符尾标**：普通用户的命令行提示符默认以 **`$`** 结尾，而 `root` 用户的提示符默认以 **`#`** 结尾！以后不管在任何 Linux 终端里看到提示符末尾变成了 `#`，大脑就要立刻拉响警报——你现在正手握最高权限，敲下的每一条 `rm` 命令都不会有人拦你。

> [!WARNING]
> **避坑指南 #1：为什么我敲密码时终端“毫无反应”？**
> 1. **无回显（No Echo）是刻意的保护机制**：在 Linux 终端输入 `su` 或 `sudo` 密码时，屏幕既不会显示明文字母，也**不会显示星号 `*`**，光标看起来一动不动。这不是终端卡死或键盘失灵，而是为了防止旁观者连你的密码长度都数出来。只需沉着敲完 `hack-the-planet` 并按回车即可；如果不确定是否输错，按 `Ctrl+U` 清空当前行或按 `Ctrl+C` 取消重来。
> 2. **输错密码会报 `su: Authentication failure`**：注意大小写和连字符 `-`（`hack-the-planet`），且切勿把前后的空格复制进去。
> 3. **别在 `su` 里面反复套娃**：每次运行 `su` 都会在当前 Shell 下面新派生一个子进程 Shell（回想上一课讲的进程树！）。用完高权限后务必输入 **`exit`**（或按 `Ctrl+D`）退回上一层，而不要再执行一次 `su hacker` 把自己包进三层嵌套 Shell 里。

### 3.3 关卡 2 实战：Other users with su

`su` 不仅能切到 `root`，只要在后面附带一个**目标用户名**，就能切换到系统上的任何其他可登录用户：

```bash
# 语法：su <目标用户名>
su some-user
```

在关卡 2（**Other users with su**）中，官方要求你切换到 `zardus` 用户（顺带一提，Zardus 正是 pwn.college 联合创始人、ASU 教授 Yan Shoshitaishvili 的著名黑客代号），密码为 **`dont-hack-me`**，切换成功后再运行 `/challenge/run` 即可吐出 flag。

**完整操作命令与典型输出**：

```bash
# 1. 指定目标用户名 zardus 进行切换
su zardus
# 看到 Password: 提示后，输入 dont-hack-me 并按回车

# 2. 确认身份已经变为 zardus
whoami

# 3. 执行本关验证程序获取 flag
/challenge/run

# 4. 退出 zardus 的子 Shell
exit
```

典型终端输出如下：

```text
hacker@dojo:~$ su zardus
Password:
zardus@dojo:/home/hacker$ whoami
zardus
zardus@dojo:/home/hacker$ /challenge/run
pwn.college{...}
zardus@dojo:/home/hacker$ exit
exit
hacker@dojo:~$
```

#### 延伸细节：`su zardus` 和 `su - zardus` 有什么区别？

在实际运维和渗透测试中，你经常会看到有人在 `su` 和用户名之间加一个短横线 `-`（等价于 `-l` 或 `--login`）：

| 命令写法 | 启动的 Shell 类型 | 工作目录变化 | `$HOME`、`$PATH` 等环境变量 |
| :--- | :--- | :--- | :--- |
| `su zardus` | 非登录 Shell（Non-login Shell） | **留在原目录**（如 `/home/hacker`） | 保留大部分原用户的环境变量 |
| `su - zardus` | 完整登录 Shell（Login Shell） | **自动切换到目标用户家目录**（如 `/home/zardus`） | 清空并按目标用户重新初始化干净的环境变量 |

日常如果想彻底以另一用户的干净环境工作，通常推荐使用 `su - <username>`；而在本关中，直接运行 `su zardus` 或 `su - zardus` 都能顺利切换到 `zardus` 并运行绝对路径 `/challenge/run`。

---

## 四、关卡 3：`/etc/shadow`、加盐单向哈希与离线密码破解

做完前两关，好奇的你一定会追问一个直击本质的问题：**`su` 到底把密码存在哪里？我敲入 `dont-hack-me` 时，它又是怎么判断对错的？**

### 4.1 为什么要有 `/etc/shadow`？

你可能会想：既然已经有了 `/etc/passwd`，为什么不把密码放进去？

原因非常实际：**`/etc/passwd` 必须是全系统所有用户都能读的（权限为 `-rw-r--r--`）**。因为系统里无数普通程序都需要把数字 UID 翻译成人类可读的用户名——比如你每次执行 `ls -l`，它都要读 `/etc/passwd` 才能告诉你“文件属于 `hacker`”而不是只给你打印冷冰冰的数字 `1000`。

如果密码（哪怕是加密后的哈希）直接写在 `/etc/passwd` 里，任何一个低权限用户只要敲一句 `cat /etc/passwd`，就能把全机所有人的密码哈希抄回家慢慢破解！

因此，现代 Linux 把账户信息和密码信息彻底拆成了两个文件：
- **`/etc/passwd`**：公开花名册，所有人可读，密码列只留一个占位符 `x`；
- **`/etc/shadow`**：机密影子库，权限严格收紧（通常为 `-rw-r-----` 属于 `root:shadow`，甚至 `-rw-------` 仅限 `root`），普通用户尝试读取会直接吃闭门羹：

```bash
# 查看两个文件的权限差异
ls -l /etc/passwd /etc/shadow

# 普通用户尝试读取 /etc/shadow，必然被内核拒绝
cat /etc/shadow
```

典型终端输出如下：

```text
hacker@dojo:~$ ls -l /etc/passwd /etc/shadow
-rw-r--r-- 1 root root   1428 Dec  1 11:45 /etc/passwd
-rw-r----- 1 root shadow  812 Dec  1 11:45 /etc/shadow
hacker@dojo:~$ cat /etc/shadow
cat: /etc/shadow: Permission denied
```

### 4.2 拆解 `/etc/shadow` 中的“加盐单向哈希”

即便哪天攻击者通过某种失误偷看到了 `/etc/shadow`，里面存的也**绝对不是明文密码**，而是经过**单向密码哈希函数（One-way Cryptographic Hash）**计算后的摘要字符串。

一条典型的 `/etc/shadow` 记录长这样（同样用冒号 `:` 分隔，共 9 个字段，最关键的就是前两个字段）：

```text
zardus : $6$demoSalt$x5Y6lxaI8tam8OZLoiPeQYoDRuGXAiinH5embN.tO/0VY9LganOUNXRnq71u8AFVhpejS8rTYI2pab0rhbEp// : 19700 : 0 : 99999 : 7 : : :
  │        │    │                                          │                                                   └─────── 后 7 列：口令修改日期与有效期策略
  │        │    │                                          ▼
  │        │    │                                  实际单向哈希摘要值（Hash）
  │        │    ▼
  │        │  随机盐值（Salt）
  │        ▼
  │      哈希算法编号（$6$ 表示 SHA-512 crypt）
  ▼
用户名
```

第 2 字段的常见标记含义如下表所示，读懂它就能一眼看透某个账号的密码状态：

| 第 2 字段开头或取值 | 对应算法 / 含义 | 说明 |
| :--- | :--- | :--- |
| **`$1$`** | MD5 crypt | 已被淘汰的弱哈希算法，现代显卡可极速爆破 |
| **`$5$`** | SHA-256 crypt | 较安全的加盐多轮迭代哈希 |
| **`$6$`** | **SHA-512 crypt** | Linux 长期广泛使用的经典标准哈希（默认 5000 轮迭代） |
| **`$y$`** | **yescrypt** | 新版 Ubuntu / Debian 默认采用的内存困难型算法，抗 GPU/ASIC 爆破能力更强 |
| **`!`** 或 **`*`** | **密码已锁定 / 未设密码** | 无法通过任何密码经 `su` 登录（这正是现代 Ubuntu 默认 `root` 账号的状态！） |

下面这张时序图完整展现了 `su` 验证密码时的底层闭环：

```mermaid
sequenceDiagram
    actor User as "普通用户 hacker"
    participant SU as "/usr/bin/su (SUID root)"
    participant Shadow as "/etc/shadow (仅 root 可读)"
    participant Crypt as "单向哈希函数 crypt()"

    User->>SU: "执行 su zardus 并输入明文密码"
    SU->>Shadow: "以 EUID=0 读取 zardus 的哈希记录"
    Shadow-->>SU: "返回 $算法ID$盐值$目标哈希"
    SU->>Crypt: "将 (用户输入的明文, 盐值, 算法ID) 送入计算"
    Crypt-->>SU: "输出本次计算得到的哈希字符串"
    SU->>SU: "比对计算哈希与目标哈希是否完全一致"
    alt "哈希完全一致"
        SU-->>User: "认证成功：切换身份并启动 zardus Shell"
    else "哈希不一致"
        SU-->>User: "认证失败：输出 su: Authentication failure"
    end
```

为什么不能把哈希“解密”回明文？因为哈希函数像一台**绞肉机**——把猪肉（明文）绞成肉馅（哈希）极其容易，但不可能把肉馅逆向还原回原来的整块肉。而且为了防止“两个人都设了 `123456`，结果哈希一模一样被彩虹表秒查”，Linux 在计算前还会给每个用户单独塞入一段随机字符串——**盐值（Salt）**。

不信？在任何 Linux 终端里运行下面两条 `openssl passwd` 命令，亲眼验证“同样密码、不同盐值、哈希天差地别”：

```bash
# 用 SHA-512 crypt (-6) 算法，指定盐值 demoSalt 计算 "hack-the-planet" 的哈希
openssl passwd -6 -salt "demoSalt" "hack-the-planet"

# 密码完全不变，仅把盐值换成 diffSalt，观察结果变化
openssl passwd -6 -salt "diffSalt" "hack-the-planet"
```

真实终端输出如下：

```text
$6$demoSalt$x5Y6lxaI8tam8OZLoiPeQYoDRuGXAiinH5embN.tO/0VY9LganOUNXRnq71u8AFVhpejS8rTYI2pab0rhbEp//
$6$diffSalt$XCcvc7BcTVpmTHHrfnSHDIl/3XKIuc5qt0JXPxzOJzf6Krjnv58SVNrEUHyYi092m.h/hoCnvyS9kA8PRx0sh1
```

可以看到，仅仅改了盐值，后面的哈希串就发生了彻底的雪崩式变化！

### 4.3 既然不可逆，密码破解工具是怎么“破解”的？

答案其实非常直白，甚至可以用 20 行 Python 自己写出来——既然单向哈希无法逆推，那就**正向穷举猜测（Offline Cracking）**！

只要攻击者拿到了泄露的哈希字符串（里面自带了算法编号和明文盐值），他就完全不需要再去和目标系统的 `su` 交互（也不怕输错三次被锁账号），而是直接在自己的电脑上拿一本包含成千上万常见口令的字典（Wordlist），把每个候选词和相同的 `salt` 拼在一起算一遍哈希，拿结果跟目标哈希比对：一旦撞上，就证明猜中了原始明文！

你可以把下面这段仅依赖 Python 标准库与系统 `openssl` 的教学脚本保存为 `mini_cracker.py` 运行，亲手体验离线字典破解的完整核心逻辑：

```python
#!/usr/bin/env python3
"""演示 Linux /etc/shadow ($6$ SHA-512 crypt) 离线字典破解的核心原理"""
import subprocess  # 用于调用系统自带的 openssl 命令计算真实 crypt 哈希

# 假设这是从泄露的 shadow 文件中提取出的一条目标哈希记录
target_hash = (
    "$6$demoSalt$"
    "x5Y6lxaI8tam8OZLoiPeQYoDRuGXAiinH5embN.tO/0VY9LganOUNXRnq71u8AFVhpejS8rTYI2pab0rhbEp//"
)

# 按 '$' 切分字段：["", "6", "demoSalt", "摘要值"]
_, algo_id, salt, _ = target_hash.split("$")

# 模拟一本极简弱口令字典（真实破解工具会使用包含数百万词条的字典如 rockyou.txt）
wordlist = ["123456", "password", "qwerty", "hack-the-planet", "admin"]

# 逐个尝试字典中的候选明文
for guess in wordlist:
    # 使用相同的算法编号和盐值，正向计算候选密码的哈希
    computed = subprocess.check_output(
        ["openssl", "passwd", f"-{algo_id}", "-salt", salt, guess],
        text=True,
    ).strip()

    # 将计算结果与目标哈希进行精确比对
    if computed == target_hash:
        print(f"[+] 破解成功！明文密码为: {guess}")
        break
    else:
        print(f"[-] 尝试失败: {guess}")
```

运行该脚本：

```bash
# 运行迷你离线破解演示脚本
python3 mini_cracker.py
```

真实终端输出如下：

```text
[-] 尝试失败: 123456
[-] 尝试失败: password
[-] 尝试失败: qwerty
[+] 破解成功！明文密码为: hack-the-planet
```

看，工业级的离线密码审计工具 **John the Ripper（简称 `john`）**，底层做的就是完全一样的循环——只不过它用高度优化的 C/汇编代码与多线程、规则变形（如把 `password` 自动变形尝试 `P@ssw0rd123`）以及内置大型密码字典，把速度提升了成千上万倍！

> [!TIP]
> **逆向视角衔接：CrackMe 与软件校验中的“单向哈希比对”**
> 本节演示的思维方式在后续二进制逆向中几乎原封不动地重现。许多 CrackMe 练习题和商业软件的本地校验模块，为了防止你直接用 `strings` 命令搜出明文密码，会把你的输入送进一段哈希函数（如 SHA-256、MD5 或自定义魔改哈希），再把输出跟程序里硬编码的一串十六进制常量做 `memcmp` 比对。在 Ghidra / IDA 中识别出哈希算法和盐值后，逆向工程师做的下一步动作，正是像上面这段 Python 脚本一样把哈希抽取出来，用自写脚本或 `john` / `hashcat` 做离线字典/爆破还原！

### 4.4 关卡 3 实战：Cracking passwords

在关卡 3（**Cracking passwords**）中，官方模拟了一个现实世界极常见的安全事故：系统管理员不小心把 `/etc/shadow` 的备份文件漏放在了普通用户可读的位置——**`/challenge/shadow-leak`**。

我们的目标非常清晰：
1. 查看泄露文件 `/challenge/shadow-leak`，确认里面包含 `zardus` 的密码哈希；
2. 使用靶场预装的 **John the Ripper**（命令名 `john`）对它进行离线破解；
3. 拿到还原出来的明文密码后，用 `su zardus` 切换身份；
4. 运行 `/challenge/run` 获取本关 flag。

**完整通关命令流程**：

```bash
# 1. 先看看泄露的 shadow 文件里有什么内容
cat /challenge/shadow-leak

# 2. 使用 John the Ripper 自动识别哈希格式并启动离线破解
john /challenge/shadow-leak

# 3. 如果屏幕滚动太快或之后需要再次查看已破解结果，使用 --show 参数
john --show /challenge/shadow-leak

# 4. 用破解出来的明文密码切换到 zardus 用户
su zardus

# 5. 在 zardus 身份下运行验证程序，读取 flag
/challenge/run
```

`john` 运行时的典型输出风格如下（具体明文密码以你当前关卡容器实际破解结果为准）：

```text
hacker@dojo:~$ john /challenge/shadow-leak
Using default input encoding: UTF-8
Loaded 1 password hash (sha512crypt, crypt(3) $6$ [SHA512 256/256 AVX2 4x])
Cost 1 (iteration count) is 5000 for all loaded hashes
Will run 4 OpenMP threads
Proceeding with single, rules:Single
Press 'q' or Ctrl-C to abort, almost any other key for status
Almost done: Processing the remaining buffered candidate passwords, if any.
Proceeding with wordlist:/usr/share/john/password.lst
<破解出的明文密码>   (zardus)
1g 0:00:00:01 DONE 2/3 (...) 0.8928g/s 1250p/s 1250c/s 1250C/s ...
Use the "--show" option to display all of the cracked passwords reliably
Session completed.
```

看到 `<破解出的明文密码>   (zardus)` 这行字时，括号左边就是 `zardus` 的明文口令！输入 `su zardus` 并键入该密码，再运行 `/challenge/run` 即可通关。

> [!WARNING]
> **避坑指南 #2：重跑 `john` 时提示 `No password hashes left to crack` 怎么办？**
> 1. **不是失败了，而是已经破解过了！** John the Ripper 每破解成功一个哈希，就会自动把结果缓存到 `~/.john/john.pot` 文件里。如果你再次运行 `john /challenge/shadow-leak`，它会发现所有哈希都已在缓存中，于是直接提示 `No password hashes left to crack (see FAQ)`。此时只需运行 **`john --show /challenge/shadow-leak`**，它就会立刻把缓存里的 `用户名:明文密码` 打印出来！
> 2. **合法边界提醒**：`john` 等口令审计工具仅可用于 pwn.college 等授权靶场、CTF 竞赛或你拥有书面授权的安全评估环境，严禁对任何未授权主机的凭证文件进行窃取或破解。

---

## 五、关卡 4：现代提权标准 `sudo`——从“共享万能钥匙”到“按次授权”

练完前三个关卡，你应该能切身感受到老牌工具 `su` 在现代团队协作与服务器运维中的三大硬伤：
1. **必须共享 `root` 万能密码**：如果一台服务器有 5 名运维工程师，大家都靠 `su` 切 `root`，那就必须把同一个 `root` 密码告诉 5 个人；一旦其中 1 人离职，就必须紧急更换全网机器的 `root` 密码。
2. **权限“全有或全无”**：用 `su` 拿到的是完整的 `root` Shell，没办法规定“实习生小张只能重启 Nginx 服务，但绝不能删数据库”。
3. **误操作与审计黑洞**：所有人切进 `root` 后，日志里只看得到 `root` 干了坏事，很难追责到底是谁；而且人很容易忘记自己正停留在 `#` 提示符下，随手敲错一条命令就把整个系统毁了。

为了彻底解决这些痛点，现代 Linux 全面普及了 **`sudo`**。

### 5.1 词源揭秘与 `su` vs `sudo` 全面对比

官方课程中特别分享了一个很有意思的小知识：
- **`sudo`** 最早常被解释为 **superuser do**（以超级用户身份执行）；
- 但在现代 Linux 中，它更准确的含义其实是 **“substitute user, do”**（即 `su` + `do`：**以某个指定替代用户的身份，执行某一条命令**）。因为它不仅能以 `root` 身份执行命令，也能以任意授权用户的身份执行命令！

我们来把 `su` 和 `sudo` 的核心差异放进一张表里彻底看清：

| 对比维度 | `su`（Substitute User） | `sudo`（Substitute User, Do） |
| :--- | :--- | :--- |
| **默认行为** | 启动一个**全新的交互式目标用户 Shell** | 仅以高权限执行**紧跟其后的单条命令**，执行完立刻回到普通身份 |
| **认证谁的密码** | 需要知道**目标账号**（如 `root`）的密码 | 默认只需验证**你自己当前账号**的密码（或经策略配置免密 `NOPASSWD`） |
| **是否需要开启 `root` 密码** | 是（若 `root` 密码锁定则无法 `su` 成 `root`） | **否**（Ubuntu 等现代系统可彻底锁定 `root` 密码，只留 `sudo`） |
| **权限精细度** | 粗放（拿到即全部 `root` 权限） | 极精细：可通过 `/etc/sudoers` 限定某人只能以某身份运行某条具体命令 |
| **底层提权机制** | 同样是 SUID-root 二进制文件（`/usr/bin/su`） | 同样是 SUID-root 二进制文件（`/usr/bin/sudo`） |
| **安全审计日志** | 较弱，切入后操作归属模糊 | 完备，系统日志会清晰记录“谁在何时通过 `sudo` 执行了什么命令” |

### 5.2 关卡 4 实战：Using sudo 与四大高频用法

回到关卡 4（**Using sudo**），我们来体验一下“没有 `sudo` 被拦在门外”与“加上 `sudo` 瞬间放行”的鲜明对比。

只需要把你原本想执行的命令前面加上 **`sudo `**（注意有个空格），这条命令就会在 `root` 权限上下文中运行：

```bash
# 1. 对比普通执行与 sudo 执行的身份变化
whoami
sudo whoami

# 2. 对比读取敏感文件 /etc/shadow：普通用户被拒，加 sudo 立刻可读
grep hacker /etc/shadow
sudo grep hacker /etc/shadow

# 3. 关卡 4 核心通关命令：直接以 root 权限读取 /flag
sudo cat /flag
```

典型终端输出如下：

```text
hacker@dojo:~$ whoami
hacker
hacker@dojo:~$ sudo whoami
root

hacker@dojo:~$ grep hacker /etc/shadow
grep: /etc/shadow: Permission denied
hacker@dojo:~$ sudo grep hacker /etc/shadow
hacker:$6$...:19700:0:99999:7:::

hacker@dojo:~$ sudo cat /flag
pwn.college{...}
```

> [!NOTE]
> 在 pwn.college 的本关环境中，系统已经为 `hacker` 配置了免密 `sudo` 策略，因此执行 `sudo` 时不会要求你输入密码；而在你自己的日常 Ubuntu 虚拟机或物理机上，首次执行 `sudo` 时系统会提示 `[sudo] password for <你的用户名>:`——记住，那里要求输入的是**你自己当前用户的登录密码**，而不是 `root` 密码！

除了最基础的 `sudo <command>`，以下 3 个高频参数在日常 Linux 开发和渗透/逆向实战中极有用处：

```bash
# 用法 1：查看“我当前这个用户到底被允许用 sudo 运行哪些命令？”（极其重要！）
sudo -l

# 用法 2：以指定普通用户（而非 root）身份执行单条命令，印证 "substitute user, do"
sudo -u zardus whoami

# 用法 3：当你确实需要连续执行十几条管理命令时，临时进入一个干净的 root 登录 Shell
sudo -i
# （切记：操作结束后立刻输入 exit 退回普通用户！）
```

### 5.3 幕后规则手册：`/etc/sudoers` 与 `visudo`

`sudo` 怎么知道 `hacker` 有没有资格提权、要不要输密码、能运行哪些程序？它全靠读取系统管理员编写的策略文件——**`/etc/sudoers`**（以及扩展目录 `/etc/sudoers.d/`）。

一条典型的授权规则看起来像这样：

```text
# 用户名   允许登录的主机  = (可切换的目标用户:目标组)   选项        允许执行的命令列表
hacker     ALL             = (ALL:ALL)                   NOPASSWD:   ALL
```

逐段翻译成大白话就是：
- **`hacker`**：这条规则授予用户 `hacker`（如果前面带 `%`，例如 `%sudo`，则表示授予整个 `sudo` 用户组）；
- 第一个 **`ALL`**：在所有主机名上均生效；
- **`(ALL:ALL)`**：允许切换为任意目标用户与任意目标组；
- **`NOPASSWD:`**：执行 `sudo` 时无需再次输入密码；
- 最后的 **`ALL`**：允许以高权限执行任何命令（在生产环境中，管理员通常会收紧为精确的绝对路径，例如 `/usr/bin/systemctl restart nginx`）。

**重要工程常识**：永远不要直接用 `vim /etc/sudoers` 或 `nano /etc/sudoers` 硬改这份文件！因为哪怕你在里面多打了一个错别字或漏了一个冒号，整个系统的 `sudo` 就会直接瘫痪报错，导致再也无法提权去把文件改回来。Linux 专门提供了一个带语法检查的安全封装命令——**`sudo visudo`**，它会在你保存退出前严格校验语法，发现语法错误就会拒绝写入并提示你修正。

> [!TIP]
> **逆向视角衔接：本地提权（LPE）与二进制漏洞实战的两大起手式**
> 当你进入后续阶段的二进制安全（Pwn）与 Linux 权限提升实战时，拿到一个普通用户的低权限 Shell 后，几乎所有安全研究员第一时间都会执行两条经典侦察命令：
> 1. **`sudo -l`**：检查管理员是否在 `/etc/sudoers` 里错误地放行了某个高危命令（例如允许免密 `sudo` 运行 `python3`、`find`、`vim` 或某个自研工具）。
> 2. **`find / -perm -4000 2>/dev/null`**：扫描全盘所有带 **SUID 位** 的可执行文件（就像 `/usr/bin/su` 和 `/usr/bin/sudo` 一样）。如果你发现系统里躺着一个带 SUID-root 的自定义二进制程序，接下来把它的 ELF 文件拉进 Ghidra / GDB 里逆向分析、寻找缓冲区溢出或命令注入漏洞，从而挟持它的 `EUID=0` 拿到完整 `root` Shell——这正是我们后面整个逆向与漏洞利用学习路线的核心魅力所在！

---

## 六、本模块 4 个关卡通关速查表

理论已经完全打通，强烈建议你现在就打开浏览器登录 [pwn.college — Untangling Users](https://pwn.college/linux-luminarium/users/)，亲手把 4 个关卡全部打穿！下面这张表供你在实操卡壳时快速对照：

| 关卡序号 | 官方关卡名称 | 核心机制与知识点 | 核心通关命令骨架 | 常见卡点提醒 |
| :---: | :--- | :--- | :--- | :--- |
| **1** | **Becoming root with su** | SUID 机制、`su` 默认切 `root` | `su`（密码 `hack-the-planet`）→ `cat /flag` | 输入密码时终端无任何字符回显，切勿误以为卡死 |
| **2** | **Other users with su** | `su <user>` 切换指定普通用户 | `su zardus`（密码 `dont-hack-me`）→ `/challenge/run` | 本关不是直接 `cat /flag`，而是切完用户后执行 `/challenge/run` |
| **3** | **Cracking passwords** | `/etc/shadow` 哈希结构与 `john` 离线字典破解 | `john /challenge/shadow-leak` → `su zardus` → `/challenge/run` | 重跑 `john` 提示无哈希可破时，用 `john --show /challenge/shadow-leak` 查看已破结果 |
| **4** | **Using sudo** | `sudo` 按次授权与细粒度提权 | `sudo cat /flag`（或按关卡提示执行 `sudo /challenge/run`） | 留意 `whoami` 与 `sudo whoami` 的区别，理解“只提升单条命令权限”的理念 |

---

## 课后动手小练习

### 练习 1：火眼金睛审计 `/etc/passwd`

你在对一台可疑 Linux 服务器做安全排查时，从 `/etc/passwd` 中截取了以下 4 行记录：

```text
root:x:0:0:root:/root:/bin/bash
www-data:x:33:33:www-data:/var/www:/usr/sbin/nologin
backup-svc:x:0:1000:Backup Helper:/tmp:/bin/sh
alice:x:1001:1001:Alice:/home/alice:/bin/bash
```

请回答：
1. 这 4 个账号中，哪些可以通过常规终端交互式登录获得 Shell？哪些不行？
2. 哪一行极可能是攻击者留下的**隐蔽提权后门账号**？请指出最核心的证据字段。
3. 写出一条单行 Linux 命令（结合 `awk` 或 `cut` + `grep`），自动筛出 `/etc/passwd` 中所有 **UID 等于 `0`** 的用户名。

<details>
<summary>点击查看参考答案与解析</summary>

1. **交互登录能力判断**：
   - **可以获得交互式 Shell**：`root`（`/bin/bash`）、`backup-svc`（`/bin/sh`）和 `alice`（`/bin/bash`）。
   - **不能交互登录**：`www-data`，因为它的第 7 字段（默认登录 Shell）被设置为 `/usr/sbin/nologin`。
2. **隐蔽后门账号**：**`backup-svc`** 极其可疑！
   - 最致命的证据在第 3 字段（UID）：它伪装成了一个听起来人畜无害的“备份服务账号”，但它的 **UID 竟然是 `0`**！对 Linux 内核而言，UID=0 就等同于 **`root`**，完全无视它的名字叫什么；而且它的家目录被设在人人可写的 `/tmp`，默认 Shell 还是可交互的 `/bin/sh`，这是非常典型的后门持久化手法。
3. **自动筛选所有 `UID=0` 账号的单行命令**：

```bash
# 方法一：使用 awk 精确判断第 3 字段是否等于 0，并打印第 1 字段（用户名）
awk -F ':' '$3 == 0 {print $1}' /etc/passwd

# 方法二：使用 cut 提取用户名与 UID，再用 grep 严格匹配 ":0$"，最后再截取第 1 列纯用户名
cut -d ':' -f 1,3 /etc/passwd | grep ':0$' | cut -d ':' -f 1
```

正常干净的 Linux 系统上，上述命令应该**只输出 `root` 一行**。一旦多出第二个名字，立刻说明存在异常特权账号！

</details>

### 练习 2：读懂 `/etc/shadow` 状态与 `su`/`sudo` 排错

某台 Ubuntu 24.04 主机上的 `/etc/shadow` 里有如下三行片段（哈希已截断）：

```text
root:!:19800:0:99999:7:::
sshd:*:19800:0:99999:7:::
bob:$y$j9T$abc123...$xyz789...:19800:0:99999:7:::
```

请结合本课知识回答：
1. `root` 行第 2 字段的 **`!`** 与 `bob` 行第 2 字段开头的 **`$y$`** 分别代表什么意思？
2. 假如 `bob` 属于 `sudo` 用户组，他在终端直接运行 `su`（不带参数）能否输入自己的密码切换到 `root`？如果不能，他应该用哪条命令完成提权？

<details>
<summary>点击查看参考答案与解析</summary>

1. **字段含义解析**：
   - `root` 行的 **`!`** 表示该账号的密码已被**锁定（Locked）**，没有任何明文密码能与它匹配，因此无法通过密码认证直接登录或 `su` 成为 `root`（这正是 Ubuntu 等现代 Linux 发行版的默认安全配置）。
   - `bob` 行的 **`$y$`** 表示该用户的密码使用了现代内存困难型算法 **yescrypt** 进行加盐单向哈希存储。
2. **`su` 与 `sudo` 排错解析**：
   - **不能！** 因为 `su` 验证的是**目标账号（`root`）的密码**，而 `root` 密码被 `!` 锁定了，输入 `bob` 自己的密码必定报错 `su: Authentication failure`。
   - **正确做法**：由于 `bob` 拥有 `sudo` 权限，他应该用 **`sudo <要执行的命令>`**（需要输入 **`bob` 自己的密码**），或者如果确实需要进入交互式 `root` Shell，可以运行 **`sudo -i`**（同样只需输入 `bob` 自己的密码）。

</details>

### 练习 3：逆向与安全热身——亲手构造并破解一条属于自己的影子文件

在你的本地 Linux 环境的 `/tmp/hash_lab` 目录下，亲手走一遍“生成加盐 SHA-512 哈希 → 伪造泄露的 shadow 文件 → 用 Python 离线字典脚本还原明文”的完整实验：

1. 创建目录 `/tmp/hash_lab` 并进入。
2. 用 `openssl passwd -6 -salt "lab2026" "reverse-me"` 生成一条真实哈希，拼成一条标准格式的模拟影子行 `student:<哈希>:19700:0:99999:7:::` 写入 `/tmp/hash_lab/fake-shadow`。
3. 编写一个简短的 Python 脚本 `crack_lab.py`，从 `fake-shadow` 中**自动读取并解析**出用户名与第 2 字段的哈希，再遍历字典 `["admin", "letmein", "reverse-me", "pwn123"]` 成功还原出密码。
4. 实验完成后删除 `/tmp/hash_lab` 保持环境整洁。

<details>
<summary>点击查看参考答案与解析</summary>

完整可运行的 Bash 与 Python 实验步骤如下：

```bash
# 1. 创建实验目录并进入
mkdir -p /tmp/hash_lab && cd /tmp/hash_lab

# 2. 生成真实 SHA-512 crypt 哈希并写入模拟泄露文件 fake-shadow
HASH=$(openssl passwd -6 -salt "lab2026" "reverse-me")
echo "student:${HASH}:19700:0:99999:7:::" > fake-shadow

# 查看生成的文件内容
cat fake-shadow
```

接下来创建 `/tmp/hash_lab/crack_lab.py`：

```python
#!/usr/bin/env python3
"""从模拟 shadow 文件中自动解析哈希并执行离线字典还原"""
import subprocess

# 1. 读取模拟泄露的 shadow 文件首行
with open("/tmp/hash_lab/fake-shadow", "r", encoding="utf-8") as f:
    line = f.readline().strip()

# 2. 按冒号拆分，提取第 1 字段（用户名）和第 2 字段（完整哈希串）
fields = line.split(":")
username = fields[0]
target_hash = fields[1]

# 3. 从哈希串 $algo$salt$digest 中解析算法编号与盐值
_, algo_id, salt, _ = target_hash.split("$")
print(f"[*] 正在离线破解用户 '{username}' 的密码（算法: ${algo_id}$, 盐值: {salt}）...")

# 4. 遍历候选字典逐一比对
wordlist = ["admin", "letmein", "reverse-me", "pwn123"]
for guess in wordlist:
    computed = subprocess.check_output(
        ["openssl", "passwd", f"-{algo_id}", "-salt", salt, guess],
        text=True,
    ).strip()
    if computed == target_hash:
        print(f"[+] 破解成功！{username} 的明文密码是: {guess}")
        break
```

运行脚本并清理实验目录：

```bash
# 3. 运行破解脚本
python3 /tmp/hash_lab/crack_lab.py

# 4. 清理临时目录
cd /tmp && rm -rf /tmp/hash_lab
```

**典型终端输出**：

```text
student:$6$lab2026$...:19700:0:99999:7:::
[*] 正在离线破解用户 'student' 的密码（算法: $6$, 盐值: lab2026）...
[+] 破解成功！student 的明文密码是: reverse-me
```

通过这个小实验，你不仅彻底理解了 `/etc/shadow` 的存储结构与加盐哈希的不可逆性，还用十几行 Python 亲手复现了离线破解器的核心骨架——以后无论是在靶场用 `john`，还是在逆向 CrackMe 时写自定义哈希爆破脚本，背后都是这套一通百通的原理！

</details>

<!-- NEXT_STEP_NAV_START -->
---

> ⬅️ 上一课：[Processes and Jobs（进程管理、信号与作业控制）](./12-dojo-processes-and-jobs.md) ｜ 📖 [本课目录](./README.md) ｜ ➡️ 下一课：[Perceiving Permissions（洞察 Linux 文件权限、归属与 S…](./14-dojo-perceiving-permissions.md)
