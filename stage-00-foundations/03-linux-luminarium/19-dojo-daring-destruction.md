# 靶场模块 16：Daring Destruction（高危破坏命令、资源耗尽与“删根”后求生）

> 📍 **当前位置**：[首页](../../README.md) › [🧭 通关向导](../../LEARNING-PATH.md) › [阶段 0](../README.md) › [0.3 Linux 命令行实操（Linux Luminarium）](./README.md) › 第 19 / 20 课

> | 项目 | 内容 |
> | :--- | :--- |
> | **所属阶段** | [阶段 0：通用打底——Python、计算机通识与 Linux](../README.md) |
> | **所属课程** | [0.3 Linux 命令行实操 — pwn.college Linux Luminarium](./README.md)（第 19 / 20 课） |
> | **原视频 / 课程链接** | [Linux Luminarium Dojo Module 16: Daring Destruction（在线靶场模块）](https://pwn.college/linux-luminarium/destruction/) |
> | **官方参考资料** | [pwn.college Linux Luminarium 总入口](https://pwn.college/linux-luminarium/) ｜ [GNU Coreutils: `rm` invocation](https://www.gnu.org/software/coreutils/manual/html_node/rm-invocation.html) ｜ [GNU Bash Manual: Shell Builtin Commands](https://www.gnu.org/software/bash/manual/html_node/Shell-Builtin-Commands.html) ｜ Linux 手册页 `man 1 rm`、`man 1 yes`、`man 2 fork`、`man 2 unlink` |
> | **前置知识** | 已完成前序靶场模块（特别是 [模块 4：Digesting Documentation](./07-dojo-digesting-documentation.md)、[模块 5：File Globbing](./08-dojo-file-globbing.md)、[模块 6：Practicing Piping](./09-dojo-practicing-piping.md)、[模块 7：Shell Variables](./10-dojo-shell-variables.md)、[模块 9：Processes and Jobs](./12-dojo-processes-and-jobs.md)、[模块 11：Perceiving Permissions](./14-dojo-perceiving-permissions.md) 与 [模块 12：Chaining Commands](./15-dojo-chaining-commands.md)），理解输出重定向、后台任务 `&`、脚本权限、通配符展开与 Shell 内建命令 |
> | **资料溯源** | 基于 pwn.college Linux Luminarium 官方模块《Daring Destruction》全部 5 个实操关卡正文，结合 Linux 内核进程派生、文件系统 inode 引用计数、GNU `rm` 根目录保护与 Bash 内建命令机制系统编写 |

---

## 本节学习目标

学完并亲手在 pwn.college 安全沙箱中通关本模块的全部 5 个关卡后，你将能够：

1. 解释 **Fork 炸弹（Fork Bomb）** 指数级耗尽系统进程表的底层机理，读懂脚本式写法与经典一行式 `:(){ :|:& };:` 的每个符号含义，并学会使用 `ulimit -u` 与容器配额防范此类拒绝服务（DoS）事故。
2. 理解 **磁盘空间耗尽（`ENOSPC`）** 为何会让看似无关的程序集体瘫痪，掌握使用 `yes`、`df -h`、`du -ahd 1` 与 `rm` 完成“占满 -> 检测 -> 清理恢复”的完整排查闭环，并知道持久化家目录写满时如何借助 SSH 抢救。
3. 逐项拆解 **`rm -rf /`** 各参数的破坏语义，理解现代 GNU `rm` 的默认防呆护栏 **`--preserve-root`** 与 **`--no-preserve-root`**，并识别脚本中比直接敲 `rm -rf /` 更致命的隐藏陷阱（如空变量展开与 `rm -rf /*`）。
4. 从操作系统**虚拟内存映射**与**文件系统引用计数**的解耦视角，说清为什么整块根目录被清空后，已经运行的 `bash` 依然存活，而 `ls`、`cat` 等外部命令会立刻失效。
5. 综合运用 **Shell 内建命令（`read`、`echo`、`printf`）**、**输入重定向（`<`）**、**通配符展开（File Globbing）** 与 **Tab 自动补全**，在完全没有 `ls`、`cat`、`find` 的受损或极简 Linux 环境中定位并读取目标文件。

---

## 核心英文术语对照表

> [!NOTE]
> 本模块是整个 Linux Luminarium 的“高能实操压轴篇”。它用受控破坏的方式，把你之前学过的进程、磁盘、权限、通配符、重定向和内建命令串成一条完整的操作系统底层认知链。

| 英文术语 | 中文含义 | 本课核心理解 |
| :--- | :--- | :--- |
| **Denial of Service (DoS)** | 拒绝服务 | 通过耗尽 CPU、内存、进程数或磁盘空间等关键资源，导致合法用户或正常程序无法继续获得系统服务的故障或攻击状态 |
| **Fork Bomb** | Fork 炸弹 / 进程炸弹 | 一种自我复制的恶意或实验代码：每个进程不断派生多个自身副本，呈指数级迅速塞满进程表，使系统彻底无法启动新进程 |
| **Process Table** | 进程表 | Linux 内核维护的全局活跃进程记录结构（由 `task_struct` 等组成）；一旦槽位耗尽或触及配额上限，所有新的 `fork()` 调用都会失败 |
| **fork()** | 进程派生系统调用 | Linux 中创建新进程的核心系统调用：从现有父进程克隆出一个几乎完全相同的子进程，是 Shell 启动外部程序与 Fork 炸弹的共同基石 |
| **Resource Limit (`ulimit`)** | 资源限制 | 内核对单个用户或进程施加的资源天花板（如 `RLIMIT_NPROC` 限制最大进程数），用于防止单个失控程序拖垮整台机器 |
| **ENOSPC** | 设备无剩余空间错误 | Linux 内核错误码（Error No Space），对应报错信息 `No space left on device`；磁盘容量或 inode 耗尽时任何创建/写入操作都会触发它 |
| **Container** | 容器 | 借助 Linux 命名空间（Namespaces）与控制组（cgroups）构建的轻量级隔离运行环境；pwn.college 的每个靶场实例都是一个可随时推倒重建的容器 |
| **Recursive (`-r`)** | 递归操作 | 命令在遇到目录时不会停在表面，而是自动钻入所有子目录和孙目录逐层执行相同操作；配合 `rm` 使用时威力极大 |
| **Force (`-f`)** | 强制执行 | 要求 `rm` 忽略不存在的文件参数、跳过所有交互式删除确认，并尽可能静默跳过只读提示，不再给操作者后悔的机会 |
| **Preserve Root (`--preserve-root`)** | 保护根目录护栏 | 现代 GNU `rm` 默认开启的安全防呆机制：拒绝直接对根目录 `/` 执行递归删除，除非显式传入 `--no-preserve-root` 强行解锁 |
| **External Command** | 外部命令 | 以独立可执行文件形式存放在磁盘（如 `/usr/bin/ls`、`/usr/bin/cat`）上的程序；每次执行都依赖 `bash` 通过 `fork` + `execve` 从磁盘加载 |
| **Shell Builtin** | Shell 内建命令 | 直接编译在 `bash` 自身程序代码内部的命令（如 `read`、`echo`、`printf`、`cd`）；只要当前 `bash` 还在内存里活着，即使硬盘文件被删光也能照常执行 |
| **Unlink / Reference Count** | 解除链接 / 引用计数 | `rm` 本质上只是调用 `unlink()` 删除文件名到 inode 的目录链接；只要仍有运行中的进程打开或映射着该文件（引用计数大于 0），其数据在内存中依然存活 |

---

## 一、能力越大，责任越大：本模块 5 关全景与绝对安全红线

pwn.college 官方在 **Daring Destruction** 模块的开篇，送给所有即将从 Linux Luminarium 毕业的学习者一句电影《蜘蛛侠》里的经典名言：

> **“With great power comes great responsibility.”（能力越大，责任越大。）**

在前 15 个模块里，你已经掌握了如何导航 Linux 文件系统、编写可执行脚本、重定向数据流、管理前后台进程以及操作系统权限。但在把你真正放归“真实世界的 Linux 荒野”之前，课程设计者安排了这一场**受控的混沌演练（A Little Mayhem）**：让你亲手触发几类在真实系统中看似简单、却足以造成**灾难性数据丢失（Catastrophic Data Loss）**、**拒绝服务（Denial of Service）**甚至**不可恢复的系统毁灭**的操作。

为什么一定要亲手炸一次？因为**在可一键重置的沙箱容器里亲眼见过系统是如何死掉的，你才会对生产环境生出真正的敬畏，并在未来遇到极端故障时保持冷静**。更精彩的是，本模块的后两关并不是单纯地“看烟花”，而是把你扔进刚被 `rm -rf /` 炸成一片废墟的终端里，逼着你用操作系统底层原理**空手求生**！

先通过下面这张全景图，建立对本模块 5 个官方关卡的全局认知：

```mermaid
flowchart TD
    M["Daring Destruction 5 关全景"] --> P1["第一类：资源耗尽型 DoS"]
    M --> P2["第二类：文件系统毁灭与废墟求生"]

    P1 --> L1["第 1 关：The Fork Bomb"]
    P1 --> L2["第 2 关：Disk-Space Doomsday"]

    P2 --> L3["第 3 关：rm -rf /"]
    L3 --> L4["第 4 关：Life after rm -rf /"]
    L4 --> L5["第 5 关：Finding meaning after rm -rf /"]

    L1 --> S1["指数级派生进程塞满进程表"]
    L2 --> S2["yes 重定向填满 1GB 磁盘并学会清理"]
    L3 --> S3["绕过 preserve-root 护栏清空根目录"]
    L4 --> S4["无 cat 环境用内建 read 读取 /flag"]
    L5 --> S5["无 ls 环境用 echo 通配符或 Tab 找随机文件"]
```

> [!WARNING]
> **绝对安全红线：本章所有破坏性命令仅限在 pwn.college 在线容器内执行！**
> 1. **严禁在自己的个人 Linux 电脑、macOS 终端、Windows WSL、云服务器或公司主机上尝试 Fork 炸弹、写满磁盘或 `rm -rf --no-preserve-root /`**！在 pwn.college 里，炸毁环境只需要点一下按钮重启容器就能满血复活；但在你自己的机器上，轻则立刻死机丢光未保存代码，重则系统彻底报废、多年资料瞬间归零。
> 2. **警惕现实中更隐蔽的“一空格灭世”**：绝大多数真实运维事故都不是有人故意敲 `rm -rf /`，而是敲命令时多打了一个空格——例如想删当前目录的临时构建文件夹 `rm -rf /tmp/build`，手一抖敲成了 `rm -rf / tmp/build`（中间多出空格，变成了删除 `/` 和 `tmp/build` 两个目标！）；或者在自动化脚本里写了 `rm -rf $WORKDIR/`，结果 `$WORKDIR` 变量忘记定义展开为空字符串，直接变成了 `rm -rf /`！后文会在第 4 节专门教你如何从语法层面彻底杜绝这种惨剧。

---

## 二、第 1 关：The Fork Bomb（进程表炸弹与指数级 DoS）

### 2.1 底层原理：进程是如何像细胞分裂一样撑爆系统的？

在 [模块 9：Processes and Jobs](./12-dojo-processes-and-jobs.md) 中我们学过：每当你在 Shell 里运行一个外部命令（例如 `ls`），Linux 并不是把 `bash` 替换掉，而是由父进程（`bash`）调用内核的 **`fork()`** 系统调用，**派生（fork）**出一个新进程，再由新进程去加载执行目标程序。

内核为了管理计算机里同时运行的成百上千个进程，需要在内存中维护一张**进程表（Process Table）**，为每个活着的进程分配唯一的 PID（Process ID）和内核结构体（`task_struct`）。操作系统对同时存在的进程总数设有硬上限（包括全系统上限 `/proc/sys/kernel/pid_max`、单用户配额 `RLIMIT_NPROC` 以及容器控制组 cgroup 的 `pids.max`）。

正常情况下，你敲一次 `ls`，只多出 1 个进程，毫秒间跑完就退出回收了。但如果一个程序故意**在后台启动两份自己的副本**，这两份副本又各自在后台启动两份自己的副本……会发生什么？

```text
第 0 代（1 个进程）:        [ bomb.sh ]
                            /         \
第 1 代（2 个进程）:    [bomb.sh]   [bomb.sh]
                        /     \     /     \
第 2 代（4 个进程）:   [b]   [b]   [b]   [b]
                      / \   / \   / \   / \
第 3 代（8 个进程）:  b  b  b  b  b  b  b  b
...
第 10 代:  1,024 个进程
第 15 代: 32,768 个进程  <-- 瞬间撞穿进程表上限，fork() 全部失败，系统完全冻结！
```

这就是臭名昭著的 **Fork 炸弹（Fork Bomb）**。短短一两秒内，成千上万个子进程呈 $2^n$ 指数级爆发，迅速把进程表塞满、把 CPU 调度队列塞满。一旦撞上进程数量天花板，内核就会拒绝一切新的 `fork()` 请求（返回错误码 `EAGAIN`：`Resource temporarily unavailable`）。此时：

- 你在终端里敲 `ls`、`ps`、`killall` 全部无法启动（因为它们自己也需要 `fork` 新进程！）；
- 连管理员想通过 SSH 登录进来救火都登不进去（因为 `sshd` 接受新连接也需要 `fork` 子进程！）；
- 这就是教科书级的本地**拒绝服务（Denial of Service, DoS）**。

### 2.2 第 1 关实战思路与完整通关步骤

pwn.college 的第 1 关 **The Fork Bomb** 专门引导你把前面几个模块的知识拼装起来，亲手造一颗“教学版脚本炸弹”：

1. 写一个小脚本（来自 [模块 12：Chaining Commands](./15-dojo-chaining-commands.md)）；
2. 给它加上可执行权限 `chmod +x`（来自 [模块 11：Perceiving Permissions](./14-dojo-perceiving-permissions.md)）；
3. 让它在后台启动一份自己的副本（来自 [模块 9：Processes and Jobs](./12-dojo-processes-and-jobs.md) 的 `&`）；
4. 再紧接着在后台启动**另一份**自己的副本！

> [!IMPORTANT]
> **本关最关键的先后顺序：务必先启动 `/challenge/check`，再引爆炸弹！**
> 关卡内置的判定程序 `/challenge/check` 会不断尝试创建新进程；一旦它发现自己也无法创建新进程了，就说明你的 Fork 炸弹成功瘫痪了环境，并立即输出 flag。如果你先引爆了炸弹再想敲 `/challenge/check`，此时进程表已经满了，你连 `/challenge/check` 自己都启动不起来！

在 **pwn.college 靶场容器**内，标准通关流程如下（需要两个终端窗口，或用 [模块 13：Terminal Multiplexing](./16-dojo-terminal-multiplexing.md) 学过的 `tmux` 切出左右两个窗格）：

**第一步：打开终端 B（第二个终端或 tmux 窗格），提前启动检测器**

```bash
# 在终端 B 中先运行检测程序，让它进入等待与探测状态
/challenge/check
```

**第二步：回到终端 A，编写并引爆 Fork 炸弹脚本（仅限 pwn.college 靶场执行！）**

```bash
# 1. 创建炸弹脚本 bomb.sh（利用 $0 表示当前脚本自身路径）
cat << 'EOF' > /tmp/bomb.sh
#!/usr/bin/env bash
# 在后台启动第一份自身副本
"$0" &
# 在后台启动第二份自身副本，由此触发 1 -> 2 -> 4 -> 8 指数爆炸
"$0" &
EOF

# 2. 赋予脚本可执行权限
chmod +x /tmp/bomb.sh

# 3. 确认终端 B 的 /challenge/check 已经跑起来后，在终端 A 点火！
/tmp/bomb.sh
```

引爆后，终端 A 很快会被内核拒绝派生的错误刷屏，典型输出如下：

```text
/tmp/bomb.sh: fork: retry: Resource temporarily unavailable
/tmp/bomb.sh: fork: retry: Resource temporarily unavailable
/tmp/bomb.sh: fork: Resource temporarily unavailable
```

此时切换到**终端 B**，你会看到早已在内存中待命的 `/challenge/check` 检测到无法派生新进程，成功吐出 flag：

```text
Checking if fork bomb is active...
Unable to spawn new processes! Fork bomb succeeded!
Here is your flag:
pwn.college{...}
```

拿到 flag 后，这个容器已经被你的 Fork 炸弹彻底卡死了——正如官方提示的那样，直接点击页面上的重启关卡按钮（或切换到下一关），pwn.college 就会销毁这个残废容器，几秒钟还你一个崭新的干净环境！

### 2.3 顺手拆解“史上最著名的黑客咒语”：`:(){ :|:& };:`

你在技术社区或梗图里一定见过这串宛如颜文字的神秘字符：

```bash
# 警告：绝对不要在真实主机运行这行命令！它就是经典的 Bash 一行 Fork 炸弹
:(){ :|:& };:
```

学完本关，你已经完全有能力一秒看穿它的伪装！在 Bash 语法里，**冒号 `:` 其实是一个合法的函数名**（就像你平时给函数起名 `foo` 一样）。把冒号换成普通单词 `bomb` 并加上换行缩进，这 13 个字符的真面目瞬间一览无余：

```bash
# 等价可读版展开（仅供阅读理解，切勿在真机运行！）
bomb() {           # 定义一个名为 bomb 的函数（原版函数名就叫 :）
    bomb | bomb &  # 用管道同时启动两个 bomb 子进程，并整体放到后台 & 执行
};                 # 函数定义结束，分号用于分隔下一条命令（多行写法中也可省略改用换行）
bomb               # 调用一次 bomb，扣动扳机引爆指数级复制！
```

之所以原版用 `:|:&` 而不是 `:& :&`，是因为管道 `|` 左右两端会各自派生一个子 Shell 并发执行，配合末尾的 `&` 既不阻塞父函数，又把每一代都精准地一分为二，写法极其紧凑。

### 2.4 无害安全演练：查看本机的进程上限防线（可在自己 Linux 机器安全运行）

现代 Linux 早就不是任由 Fork 炸弹宰割的年代了。我们可以在自己的 Linux 电脑上**绝对安全地**检查系统是如何防范进程爆炸的（只读取配置，绝不创建炸弹）：

```bash
# 1. 查看当前用户被内核允许同时拥有的最大进程/线程数（RLIMIT_NPROC）
ulimit -u

# 2. 查看全系统内核层面的 PID 上限
cat /proc/sys/kernel/pid_max

# 3. 查看当前环境是否受 cgroup v2 的 pids.max 限制（容器内常见）
if [ -r /sys/fs/cgroup/pids.max ]; then
    echo "cgroup pids.max = $(cat /sys/fs/cgroup/pids.max)"
else
    echo "当前环境未暴露 cgroup v2 pids.max 文件"
fi
```

典型终端输出（不同机器具体数值略有差异）：

```text
31261
4194304
cgroup pids.max = max
```

在多用户服务器或竞赛靶场中，管理员通常会通过 `/etc/security/limits.conf` 或 Docker 参数 `--pids-limit 256` 限制单用户/单容器的进程数。这样即使有人手滑触发了 Fork 炸弹，灾难也会被死死锁在那个配额笼子里，绝不会波及宿主机和其他用户。

> [!TIP]
> **逆向视角衔接：面对“恶意资源炸弹样本”的沙箱防护与静态识别**
> 在未来的二进制逆向工程中，当你拿到一个来历不明的 ELF 可执行文件准备动态调试（比如用 GDB 运行或跟踪系统调用 `strace`）时，千万不要直接裸跑在自己的主力机上！部分恶意软件或反分析样本故意埋入 `while (1) { fork(); }` 或无限 `malloc()` 逻辑，一旦发现自己处于分析环境就试图卡死分析员的机器。
> 1. **静态先扫一眼**：动手跑之前先用反编译工具（IDA / Ghidra）或 `nm` / `objdump` 检查导入表里有没有可疑的 `fork`、`clone`、`vfork` 调用，以及它们是否被包在死循环里。
> 2. **动态加安全笼**：动态分析时务必使用带快照的虚拟机或隔离容器，并提前用 `ulimit -u 100`、`ulimit -v 524288`（限制虚拟内存）给待测样本套上紧箍咒。

---

## 三、第 2 关：Disk-Space Doomsday（磁盘空间末日、两阶段清理与 SSH 抢救）

### 3.1 为什么磁盘满 100% 是最阴险的“系统瘫痪杀手”？

很多初学者以为：“硬盘满了顶多是我存不了新电影而已，已经装好的程序应该还能正常工作吧？”——在 Linux 世界里，答案是**大错特错**！

当某个分区（尤其是存放用户配置的家目录 `/home/hacker` 或根目录 `/`）可用空间归零后，任何试图申请新磁盘块的操作都会立刻被内核驳回，抛出错误码 **`ENOSPC`**（`No space left on device`）。这会引发连锁崩溃：

- **图形桌面与 VS Code 无法启动或直接假死**：它们启动时必须在 `~/.config`、`~/.local`、`~/.vscode-server` 下写入锁文件、会话状态和日志；
- **命令行体验残缺**：Bash 的某些临时重定向、命令历史保存（`~/.bash_history`）、`vim` 交换文件、Tab 补全缓存都会疯狂报错；
- **数据库与服务崩溃**：后台守护进程写不进日志或 PID 文件而直接异常退出。

pwn.college 官方在讲义中特意用加粗感叹道：**把家目录磁盘空间写满，是 pwn.college 上出现各种莫名其妙故障的头号元凶（by far the most common cause of weird issues）！**

### 3.2 认识 `yes` 命令：原本用来“自动点头”，也能用来“造垃圾山”

在本关 **Disk-Space Doomsday** 中，官方专门为你的 `/home/hacker` 准备了一个**临时的、仅 1 GB 大小**的隔离空间（本关不会改动你平时持久化的真实家目录，退出关卡后数据也会自动消失），并趁机教你一个非常有趣的经典 Linux 小工具——**`yes`**。

`yes` 的功能简单到极致：它会永无止境地向标准输出（stdout）反复打印字母 `y` 加一个换行符（每行 2 字节），直到被管道下游关闭或你按 `Ctrl + C` 打断：

```bash
# 用管道把 yes 接给 head，只截取前 10 行观察（千万别单独直接敲 yes 不接管道，会疯狂刷屏！）
yes | head
```

典型终端输出（与官方讲义一致）：

```text
y
y
y
y
y
y
y
y
y
y
```

- **它的正常正经用途**：早期很多命令行工具在批量执行时会不断弹出 `"Are you sure? [y/N]"`，你可以用 `yes | some_interactive_tool` 自动替你一路狂按回车确认（或者用 `yes "no" | ...` 自动全部回答 `no`）。
- **它在本关的“破坏用法”**：`yes` 的输出吞吐速度极快（每秒可达数百 MB）。只要用重定向符号 `>` 把它接进家目录里的一个普通文件，1–2 分钟（甚至几秒钟）就能把 1 GB 的空间彻底塞爆！

### 3.3 第 2 关两阶段通关实操（占满 -> 验证 -> 清理 -> 拿 Flag）

官方特意把本关设计成了**两阶段通关**，目的就是强制你练熟“捅了篓子要自己收拾干净”，防止你在以后的真实关卡里把持久化家目录写满后束手无策。

在 **pwn.college 本关容器**中，完整步骤与注释如下：

```bash
# 【阶段 0：观察初始空间】用 df -h 查看 /home/hacker 所在挂载点的总容量与可用空间
df -h /home/hacker

# 【阶段 1：制造 1 GB 垃圾文件塞满家目录】
# 把 yes 源源不断的输出重定向到 ~/junk.txt，静等它把空间写满后自动报错停止
yes > ~/junk.txt
```

几秒到一两分钟后，当最后 1 个空闲磁盘块被吃光，内核向 `yes` 返回 `ENOSPC`，命令会自动终止并打印：

```text
yes: standard output: No space left on device
```

此时验证空间并运行第一阶段检测：

```bash
# 确认 /home/hacker 使用率已经飙到 100%（Avail 几乎为 0）
df -h /home/hacker

# 查看垃圾文件体积（约 1G）
ls -lh ~/junk.txt

# 第一次运行 /challenge/check：它会尝试创建 1 MB 临时文件，失败即通过阶段 1
/challenge/check
```

典型终端输出：

```text
Filesystem      Size  Used Avail Use% Mounted on
...             1.0G  1.0G     0 100% /home/hacker
-rw-r--r-- 1 hacker hacker 1.0G ... /home/hacker/junk.txt
Stage 1 passed! The disk is full. Now clean up the space and run /challenge/check again!
```

接下来进入**阶段 2：清理空间并领取 flag**：

```bash
# 【阶段 2：删除刚刚制造的超大垃圾文件，立刻释放 1 GB 空间】
rm ~/junk.txt

# 再次检查剩余空间，确认已经恢复清爽
df -h /home/hacker

# 第二次运行 /challenge/check：此时它能成功创建 1 MB 临时文件，直接发放 flag！
/challenge/check
```

典型终端输出：

```text
Stage 2 passed! You cleaned up the home directory.
Here is your flag:
pwn.college{...}
```

> [!WARNING]
> **避坑指南：区分“本关临时沙箱”与“平时持久化家目录”**
> 官方特意强调：**只有本关的 `/home/hacker` 是临时的 1 GB 独立空间**；你在本关看不到平时保存的文件，本关结束后写入的内容也不会保留。但在 pwn.college 的**其他所有普通关卡**里，你的 `/home/hacker` 都是**跨关卡持久挂载**的！如果不小心在普通关卡把家目录写爆，单纯重启关卡容器是救不回来的。

### 3.4 真实故障抢救：不慎写满持久化家目录后如何靠 SSH 脱困

如果你某天在其他关卡不小心把死循环输出重定向到了 `~/out.log`，导致网页端的 Desktop 或 VS Code 直接卡死打不开，千万不要慌——只需绕过图形界面，通过 SSH 直接连进靶场命令行清理大文件即可恢复（前提是按入门指南在 pwn.college 个人设置中绑定过 SSH 公钥）：

```bash
# 1. 从本机终端通过 SSH 直接连入靶场（跳过受磁盘满影响的网页桌面/VS Code）
ssh hacker@dojo.pwn.college

# 2. 按文件/目录体积从小到大排序，揪出吃光空间的罪魁祸首（含隐藏文件与目录，且避免扫入父目录）
du -ahd 1 ~ 2>/dev/null | sort -h

# 3. 确认是无用的超大日志或垃圾文件后立刻删除
rm -f ~/你找到的超大垃圾文件名

# 4. 确认空间已释放，随后重新刷新网页端即可恢复正常
df -h /home/hacker
```

> [!TIP]
> **逆向视角衔接：Fuzzing 与动态调试中的“磁盘静默爆炸”与 inode 耗尽**
> 当你以后进入二进制漏洞挖掘阶段，使用 AFL++ / libFuzzer 跑模糊测试，或者开启 `ulimit -c unlimited` 抓取崩溃时的 **Core Dump（内存核心转储文件）**、用 Intel Pin / DynamoRIO 记录指令级执行轨迹（Trace）时，动辄几个小时就能刷出几十 GB 的文件把虚拟机硬盘彻底塞满！
> 养成两个逆向工程师的肌肉记忆排查命令：
> 1. `df -h`：查**磁盘字节容量**是否 100%；
> 2. `df -i`：查 **inode（索引节点）数量**是否 100%！有时候你的脚本疯狂生成了 200 万个只有 10 字节的小崩溃样本文件，此时 `df -h` 显示还剩几十 GB 空间，程序却依然报 `No space left on device`——元凶正是文件系统能编号的 inode 数量被小文件耗光了！

---

## 四、第 3 关：`rm -rf /`（毁灭根目录与 GNU `--preserve-root` 防呆护栏）

### 4.1 逐字解剖 Linux 界最臭名昭著的 8 个字符

无论有没有学过 Linux，很多人都在程序员段子里听过“删库跑路，一键 `rm -rf /`”。今天我们站在严谨的系统视角，把它的每一块拆开看透：

| 组成部分 | 英文全称 | 实际执行行为 |
| :--- | :--- | :--- |
| `rm` | remove | 调用 Linux 内核的 `unlink()` / `unlinkat()` 系统调用，把文件名从目录项里抹除 |
| `-r` | recursive | **递归删除**：遇到文件夹时不再报错跳过，而是深度优先钻进每一层子目录，把里面的文件全部删光后再删掉文件夹本身 |
| `-f` | force | **强制静默**：不询问任何确认（覆盖掉交互提示）、忽略不存在的参数，并在遇到只读文件或部分权限错误时继续往下硬删不中断 |
| `/` | root directory | **根目录**：Linux 单根文件系统树的唯一总顶点；`/bin`、`/usr`、`/lib`、`/etc`、`/var`、`/home` 统统挂载在它下面 |

把这四者合在一起对准系统开火，就相当于从整棵文件系统大树的树根处拿电锯齐根砍断：所有命令二进制（`ls`、`cat`、`rm` 自己）、所有 C 标准库（`libc.so.6`）、所有配置文件（`/etc/passwd`）都会在几秒钟内灰飞烟灭！

### 4.2 揭秘官方伏笔：现代 Linux 为什么不让你轻松删掉 `/`？

回顾官方讲义里一句耐人寻味的话：

> *"On a modern system, things aren't that simple, but you'll figure that out when you see it."*
> （在现代系统上，事情没那么简单，但你一试便知。）

为什么？因为历史上实在有太多倒霉的管理员因为手滑多敲了一个空格把整台生产服务器清空了！于是在 2006 年发布的 GNU Coreutils 6.4 中，开发者为 `rm` 加上了一道默认启用的“安全保险栓”——**`--preserve-root`**（保护根目录）。

当你在现代 Linux（包括 pwn.college 容器）里直接敲下：

```bash
rm -rf /
```

`rm` 根本不会动手删除任何文件，而是会立刻拦截并给你弹出一记醒目的警告：

```text
rm: it is dangerous to operate recursively on '/'
rm: use --no-preserve-root to override this failsafe
```

翻译成大白话就是：“老兄，递归删除 `/` 太危险了！如果你**铁了心**要自毁，必须亲手加上 **`--no-preserve-root`** 选项来主动解除这道防呆保险栓！”

此外，在真实多用户 Linux 系统里还有第二道防线——**文件权限**：普通用户对 `/`、`/usr`、`/etc` 没有写权限，删不动系统核心文件，只有 `root`（或拥有高权限的 `sudo` / 特殊配置环境）才能真正把整盘抹平。而在 pwn.college 的这一关里，官方特意调整了容器权限并**专门保护了你的真实家目录**，让你能够毫无后顾之忧地亲眼见证一次完整的系统自毁！

### 4.3 第 3 关实战：观看烟花并收获 Flag

和第 1 关 Fork 炸弹完全一样的铁律：**一定要先启动 `/challenge/check`，再按下毁灭按钮！** 因为一旦你清空了根目录，硬盘上的 `/challenge/check` 程序文件本身也会被你一并删掉，事后根本没法再启动它！

**第一步：打开终端 B（第二个终端或 tmux 窗格），提前启动 `/challenge/check`**

```bash
# 让检测器先加载进内存并开始监听系统状态
/challenge/check
```

**第二步：切回终端 A，先试探护栏，再正式解除保险栓（仅限 pwn.college 本关容器执行！）**

```bash
# 1. 先看看毁灭前的根目录都有哪些熟悉的老朋友
ls /

# 2. 直接敲 rm -rf /，亲眼验证 GNU --preserve-root 防呆护栏如何拦下你
rm -rf /

# 3. 确认终端 B 的 /challenge/check 已运行后，加上 --no-preserve-root 解除保护，清空根目录！
rm -rf --no-preserve-root /
```

执行第 3 条命令时，终端可能会刷出一些针对 `/proc`、`/sys`、`/dev` 等**内核虚拟文件系统**或只读挂载点的 `Operation not permitted` / `Device or resource busy` 提示——这完全正常，因为 `/proc` 和 `/sys` 本质上是内核实时投射出来的虚拟窗口，并不是真正的磁盘文件。

等待命令运行结束，你再敲一次 `ls /`，奇迹般的画面出现了：

```text
hacker@dojo:~$ ls /
bash: ls: command not found
hacker@dojo:~$ cat /etc/passwd
bash: cat: command not found
```

你的命令行提示符居然**还稳稳地亮着**，但几乎所有你认识的命令都凭空蒸发了！此时切回终端 B，早已常驻内存的 `/challenge/check` 会确认系统已被抹除，大方地为你打印出 flag：`pwn.college{...}`。

### 4.4 真实世界的血泪教训：`--preserve-root` 绝对不是免死金牌！

千万不要以为有了 `--preserve-root`，以后写 `rm -rf` 就可以高枕无忧。下面这两种**极其常见**的写法，都能轻松绕过 `--preserve-root` 直接毁掉你的电脑：

1. **写法一：`rm -rf /*`（带星号通配符）**
   - 为什么护栏失效？因为通配符 `*` 是由 **`bash` 提前展开**的！传给 `rm` 的参数根本不是 `/`，而是 `/bin /boot /dev /etc /home /lib /usr /var ...`。`rm` 一看：“嗯？这些都不是 `/` 呀！”于是开开心心地把根目录底下的**每一个一级目录**全给你删了个精光！
2. **写法二：脚本里写 `rm -rf $BUILD_DIR/*` 且变量为空**
   - 如果 `$BUILD_DIR` 因为拼写错误或环境变量丢失变成了空字符串，Shell 展开之后立刻变成上面那句致命的 `rm -rf /*`！

**工程级防呆铁律**：在任何 Bash 脚本里对变量路径执行 `rm -rf` 前，务必使用 **`${VAR:?报错提示}`** 参数展开保护——一旦变量未设置或为空，Shell 会立刻中止脚本，绝不执行删除：

```bash
#!/usr/bin/env bash
# 开启严格模式：遇到未定义变量立刻报错退出
set -u

# 安全清理写法：如果 BUILD_DIR 为空或未定义，直接打印错误并终止，绝不会变成 rm -rf /*
BUILD_DIR="/tmp/my_safe_build"
rm -rf -- "${BUILD_DIR:?错误：BUILD_DIR 未设置，已拒绝执行删除！}"/*
```

---

## 五、第 4 & 5 关：删根之后的世界——`Life after rm -rf /` 与 `Finding meaning after rm -rf /`

第 3 关结束后，你的脑海里一定会冒出一个无比深刻的灵魂拷问：

> **“我刚刚不是把硬盘上所有的东西——连 `/bin/bash` 自己——都删光了吗？为什么面前的 `bash` 终端还没死，还能给我打印 `bash: ls: command not found`？！”**

回答清楚这个问题，你就真正迈进了**操作系统底层原理**的大门，同时也就直接拿到了通杀第 4 关和第 5 关的金钥匙！

### 5.1 操作系统核心秘密：内存中的活进程 vs 硬盘上的目录项

在 Linux 眼里，**文件的数据本体（inode + 数据块）**和**你在目录里看到的文件名（Directory Entry）**其实是分开存放的；而一个**正在运行的进程**，与它**躺在硬盘上的可执行文件**更是两个阶段的存在：

```text
【硬盘 / 文件系统层】                           【内核与物理内存 RAM 层】
  /usr/bin/ls   (已被 unlink 删除 ❌)            (未在运行，无法再加载)
  /usr/bin/cat  (已被 unlink 删除 ❌)            (未在运行，无法再加载)
  /bin/bash     (目录项已被 unlink 删除 ❌)  --->  [ 进程 bash (PID 571) 依然存活！✅ ]
                                                 ├── 代码段 (.text)：完整驻留在内存中
                                                 ├── 已加载的 libc.so：页表映射仍有效
                                                 ├── 内建命令代码：read / echo / printf / cd
                                                 └── inode 引用计数 refcount >= 1（暂不回收）
```

当你执行 `rm -rf --no-preserve-root /` 时，到底发生了什么？

1. `rm` 只是把磁盘目录树里的文件名链接（`unlink`）一个个撕掉了；
2. 你的 `bash` 进程早在删根之前就已经启动，它的机器指令和依赖的动态库早已映射到**物理内存（RAM）**中，并且内核给它对应的底层 inode 维持着**大于 0 的引用计数（Reference Count）**。按照 POSIX 标准，只要还有进程打开或映射着某个文件，即使文件名被删除，内核也**不会**立刻销毁它的数据——直到最后一个持有它的进程退出！
3. 因此，删根之后的 `bash` 陷入了一种奇妙的“孤岛求生”状态——看下面这张执行路径对比图就能瞬间秒懂：

```mermaid
flowchart LR
    B["已驻留内存的 bash 进程"] --> C1["用户输入外部命令：ls 或 cat"]
    B --> C2["用户输入内建命令：read 或 echo"]

    C1 --> E1["按 PATH 查找磁盘二进制"]
    E1 --> E2["磁盘目录项已全被 unlink"]
    E2 --> E3["execve 失败：command not found"]

    C2 --> I1["直接在 bash 自身内存代码段执行"]
    I1 --> I2["直接向 Linux 内核发起系统调用"]
    I2 --> I3["openat / read / getdents64 全部成功！"]
```

简而言之：**凡是需要去硬盘上找独立程序的“外部命令”（`ls`、`cat`、`find`、`grep`、`head`、`python3`）全都死了；但所有编译在 `bash` 肚子里、直接与内核对话的“Shell 内建命令（Builtins）”以及 Shell 自身的重定向/通配符功能，全部活蹦乱跳！**

---

### 5.2 第 4 关实战：`Life after rm -rf /`（没有 `cat`，怎么读取 `/flag`？）

第 4 关把难度抬高了一格：

- 和第 3 关一样，你必须先开一个终端启动 `/challenge/check`，再执行 `rm -rf --no-preserve-root /` 清空整个系统；
- 不同之处在于：这一次 `/challenge/check` 检测到系统被毁后，**不会好心地替你打印 flag**，而是只负责把 `/flag` 文件重新恢复到根目录下并赋予你可读权限——然后甩给你一句话：**自己想办法读吧！**

此时 `cat`、`less`、`more`、`head`、`tail`、`python3` 统统已经灰飞烟灭。怎么读 `/flag`？

回忆我们在 [模块 4：Digesting Documentation](./07-dojo-digesting-documentation.md) 和 [模块 7：Shell Variables](./10-dojo-shell-variables.md) 学过的两大内建法宝：
- **`read` 是 Bash 内建命令**（你可以平时用 `type read` 验证：`read is a shell builtin`）；
- **输入重定向 `<`** 是由 `bash` 自己调用内核 `open()` 系统调用打开文件并绑定到标准输入（fd 0）完成的，全程不需要任何外部命令；
- **`echo` 与 `printf` 同样是 Bash 内建命令**！

因此，在 **pwn.college 第 4 关容器**中，完整通关步骤如下：

```bash
# 1. 在终端 B 提前启动检测程序（一定要先开！）
/challenge/check
```

```bash
# 2. 在终端 A 毁灭整个文件系统（仅限 pwn.college 本关容器执行！）
rm -rf --no-preserve-root /

# 3. 观察终端 B 提示 /flag 已恢复并可读后，回到终端 A
#    此时 cat /flag 会报 command not found，直接改用纯 Bash 内建命令 read + 重定向！

# 【方法 A：读入自定义变量 flag 并打印】
read flag < /flag
echo "$flag"

# 【方法 B：省去变量名，利用 read 默认存入内置变量 REPLY 的特性】
read < /flag
echo "$REPLY"
```

典型终端输出：

```text
hacker@dojo:~$ cat /flag
bash: cat: command not found
hacker@dojo:~$ read flag < /flag
hacker@dojo:~$ echo "$flag"
pwn.college{...}
```

> [!NOTE]
> **进阶补充：如果待读取的文件不止一行怎么办？**
> 单次 `read` 默认只读取文件的第一行（对于只有一行的 `/flag` 刚好够用）。在真实应急排查中，如果要在没有 `cat` 的环境下完整读出多行文件（比如 `/etc/passwd` 或多行日志），可以用下面这个**零外部依赖的纯 Bash `cat` 替代模板**：
>
> ```bash
> # IFS= 保留行首行尾空格；-r 禁止反斜杠转义；|| [ -n "$line" ] 防止最后一行缺少换行符时被漏掉
> while IFS= read -r line || [ -n "$line" ]; do
>     printf '%s\n' "$line"
> done < /flag
> ```

---

### 5.3 第 5 关实战：`Finding meaning after rm -rf /`（没有 `ls` 也没有 `cat`，在废墟里找随机文件！）

来到本模块的终极 Boss 关——**`Finding meaning after rm -rf /`**！

这一次，`/challenge/check` 在你毁灭文件系统之后，虽然依然会把 flag 恢复出来，但**不再把它放回 `/flag`**，而是放进了一个**随机命名**的文件里（通常就在 `/` 目录下），而且它也不会告诉你这个文件叫什么名字！

你面临双重绝境：
1. **没有 `ls`、`find`、`tree`**：你不知道那个随机命名的文件叫什么！
2. **没有 `cat`、`head`、`grep`**：就算找到了名字，也不能用外部命令读它！

如何破局？请把 [模块 5：File Globbing](./08-dojo-file-globbing.md) 刻在脑海里的第一原则调出来：

> **通配符（`*`、`?`、`[...]`）的展开根本不是 `ls` 的功劳，而是 `bash` 自己在解析命令参数时，直接向内核发起 `openat()` + `getdents64()` 系统调用遍历目录完成的！**

这意味着，只要把 `/*` 交给任意一个**依然活在内存里的内建命令**（比如 `echo` 或 `printf`），`bash` 就会乖乖帮你扫描根目录、把所有文件和目录名全部展开打印出来！除此之外，Bash 内置的 **Readline Tab 自动补全**也会直接读取目录列表。

在 **pwn.college 第 5 关容器**中，完整通关流程如下：

```bash
# 1. 在终端 B 提前启动检测程序（一定要先开！）
/challenge/check
```

```bash
# 2. 在终端 A 执行毁灭操作（仅限 pwn.college 本关容器执行！）
rm -rf --no-preserve-root /

# 3. 看到终端 B 提示随机命名的 flag 文件已恢复后，在终端 A 无 ls 侦察根目录：

# 【找文件方式 A：内建命令 echo + 根目录通配符展开】
echo /*

# 【找文件方式 B：内建命令 printf 逐行打印（效果最像 ls -1 /，最清晰！）】
printf '%s\n' /*

# 【找文件方式 C：如果怀疑是点开头的隐藏文件，一并扫描隐藏项】
printf '%s\n' /.* /*

# 【找文件方式 D：Tab 补全侦察法】
# 直接输入 "read flag < /" 后不要按回车，连续按两次 Tab 键，Bash 会直接列出 / 下的所有候选文件名！
```

假设你在 `printf '%s\n' /*` 的输出里看到了类似下面的结果（残留的是删不掉的虚拟文件系统挂载点和受保护目录，其中突然冒出一个陌生的随机文件名）：

```text
/dev
/home
/proc
/sys
/x9a7k2m4_flag
```

一眼锁定那个格格不入的新文件后，立刻用第 4 关的纯内建大法读出 flag：

```bash
# 4. 将下面路径替换成你实际在终端看到的随机文件名
read flag < /x9a7k2m4_flag
echo "$flag"
```

典型终端输出：

```text
pwn.college{...}
```

恭喜你！当你仅凭一个光秃秃的 `bash` 进程、不借助任何外部程序，从一片焦土里亲手把随机藏匿的 flag 挖出来并打印到屏幕上的那一刻，你就已经彻底理解了 Linux Shell 与操作系统内核的边界所在！

---

### 5.4 安全本地实验：不删根，在自己电脑上 100% 复现“无外部命令求生”与“已删文件内存存活”

千万不要在自己电脑上跑 `rm -rf /`，但我们可以用两个**完全无害**的小实验，在你自己的 Linux 电脑（或 WSL）的 `/tmp` 目录里亲手验证上述全部底层原理！

#### 实验 A：清空 `PATH` 模拟“所有外部命令消失”（纯 Bash 零风险演练）

```bash
# 1. 创建安全的临时实验目录，放入一个随机名文件和一个隐藏文件
mkdir -p /tmp/survival_lab && cd /tmp/survival_lab
printf "pwn.college{builtin_survival_demo}\nsecond_line_here\n" > secret_9f3a.txt
printf "hidden_clue\n" > .hidden_note

# 2. 开启一个子 Shell（用圆括号包裹，退出后自动恢复原 PATH，绝不影响当前终端！）
(
    # 清空 PATH 环境变量，模拟 /usr/bin 下的 ls、cat 等外部命令全部找不到
    PATH=""

    echo "--- 尝试调用外部命令 ls（预期失败） ---"
    ls 2>&1 || true

    echo "--- 改用内建命令 echo 与 printf 配合通配符找文件（含隐藏文件） ---"
    echo *
    printf '%s\n' .* *

    echo "--- 改用内建命令 read 循环无 cat 读取多行文件内容 ---"
    while IFS= read -r line || [ -n "$line" ]; do
        printf 'READ> %s\n' "$line"
    done < secret_9f3a.txt
)

# 3. 清理实验目录
cd ~ && rm -rf /tmp/survival_lab
```

典型终端输出：

```text
--- 尝试调用外部命令 ls（预期失败） ---
bash: ls: No such file or directory
--- 改用内建命令 echo 与 printf 配合通配符找文件（含隐藏文件） ---
secret_9f3a.txt
.hidden_note
secret_9f3a.txt
--- 改用内建命令 read 循环无 cat 读取多行文件内容 ---
READ> pwn.college{builtin_survival_demo}
READ> second_line_here
```

*(小细节：`PATH=""` 时 Bash 会报告 `No such file or directory`，而在删根场景下 `PATH` 依然指向 `/usr/bin` 但文件已不存在，Bash 会报告 `command not found` 或缓存命中后报 `No such file or directory`，两者背后都是外部命令无法加载。)*

#### 实验 B：25 行 C 语言实证“文件名被 `unlink` 后，进程内数据依然存活”

为了让你亲眼看到 Linux 内核的 inode 引用计数与 `/proc/self/fd` 中的 `(deleted)` 标记，我们在 `/tmp` 写一个完全无害的 C 小程序：

```bash
# 创建安全实验目录并写入 C 源码
mkdir -p /tmp/unlink_lab && cd /tmp/unlink_lab
cat << 'EOF' > deleted_alive.c
#include <stdio.h>
#include <stdlib.h>
#include <unistd.h>
#include <fcntl.h>

int main(void) {
    const char *path = "/tmp/unlink_lab/ghost.txt";

    // 1. 创建并打开一个临时文件，内核为此打开句柄增加 inode 引用计数
    int fd = open(path, O_RDWR | O_CREAT | O_TRUNC, 0600);
    if (fd < 0) { perror("open"); return 1; }

    // 2. 向文件写入一段测试文本
    const char *msg = "Hello from an unlinked file still alive in memory!\n";
    if (write(fd, msg, 51) < 0) { perror("write"); return 1; }

    // 3. 趁文件还打开着，立刻调用 unlink() 从目录中删掉它（等价于 rm）
    if (unlink(path) < 0) { perror("unlink"); return 1; }
    printf("1. 已调用 unlink() 删除硬盘目录项: %s\n", path);

    // 4. 检查文件系统目录，确认按路径已经完全找不到它
    if (access(path, F_OK) != 0) {
        printf("2. access() 检查结果: 目录中已找不到该文件！\n");
    }

    // 5. 读取 /proc/self/fd/<fd> 软链接，亲眼见证 Linux 经典的 "(deleted)" 标记
    char linkbuf[256];
    char procpath[64];
    snprintf(procpath, sizeof(procpath), "/proc/self/fd/%d", fd);
    ssize_t n = readlink(procpath, linkbuf, sizeof(linkbuf) - 1);
    if (n > 0) {
        linkbuf[n] = '\0';
        printf("3. %s -> %s\n", procpath, linkbuf);
    }

    // 6. 将文件指针拨回开头，通过未关闭的 fd 依然能完整读出全部内容！
    lseek(fd, 0, SEEK_SET);
    char buf[128] = {0};
    ssize_t r = read(fd, buf, sizeof(buf) - 1);
    if (r > 0) {
        printf("4. 通过已打开的 fd 依然完整读出内容: %s", buf);
    }

    // 7. 直到 close(fd) 后引用计数归零，内核才会真正回收磁盘块
    close(fd);
    return 0;
}
EOF

# 编译、运行并清理
gcc deleted_alive.c -o deleted_alive
./deleted_alive
cd ~ && rm -rf /tmp/unlink_lab
```

典型终端输出：

```text
1. 已调用 unlink() 删除硬盘目录项: /tmp/unlink_lab/ghost.txt
2. access() 检查结果: 目录中已找不到该文件！
3. /proc/self/fd/3 -> /tmp/unlink_lab/ghost.txt (deleted)
4. 通过已打开的 fd 依然完整读出内容: Hello from an unlinked file still alive in memory!
```

> [!TIP]
> **逆向视角衔接：自删除恶意软件的 `/proc/<PID>/exe` 内存提取 & 极简 IoT 固件应急**
> 你刚刚在第 4、5 关和实验 B 里掌握的原理，在实战二进制逆向与应急响应中价值千金：
> 1. **抓捕“运行即自删”的 Linux 恶意软件**：大量 Linux 木马与挖矿程序启动后的第一行代码就是 `unlink(argv[0])`，把自己在磁盘上的 ELF 文件瞬间销毁，试图让安全员抓不到样本。但你现在知道了：**只要进程还没死，它的完整二进制镜像就还活在内存与内核引用里！** 应急人员只需看一眼 `ls -l /proc/<PID>/exe`（会醒目地显示 `/tmp/malware (deleted)`），然后直接 `cp /proc/<PID>/exe /tmp/recovered.elf`，就能把“已经从硬盘消失”的恶意程序原封不动提取出来，丢进 Ghidra / IDA Pro 慢慢反编译！
> 2. **极简 Docker 容器与嵌入式路由器固件分析**：逆向 IoT 设备固件（如摄像头、路由器里的裁剪版 BusyBox）或攻防演练进入最小化容器时，目标系统经常压根没装 `ls`、`cat`、`ps`、`netstat`。此时用本课的纯 Shell 内建技能——例如 `printf '%s\n' /proc/[0-9]*/cmdline`、`read` 读 `/proc/net/tcp`——完全不需要任何外部工具，照样能摸清目标机器上的进程与网络连接！

---

## 六、本模块 5 关速查总表

前往 [pwn.college Daring Destruction 靶场](https://pwn.college/linux-luminarium/destruction/) 动手通关前，可以先对照下面这张总表确认每一关的顺序和要点：

| 关卡序号 | 官方关卡名称 | 核心命令 / 底层机制 | 关键前置注意 | 通关核心思路 |
| :---: | :--- | :--- | :--- | :--- |
| **1** | `The Fork Bomb` | 递归后台脚本 `&`（或 `:(){ :\|:& };:`）耗尽进程表 | **必须先在另一终端启动 `/challenge/check`** | 写可执行脚本在后台连续启动两份自身副本引爆，等检测器确认无法 `fork` 并输出 flag，之后重启容器 |
| **2** | `Disk-Space Doomsday` | `yes > ~/junk.txt` 触发 `ENOSPC` + `rm` 清理 | 本关 `/home/hacker` 是临时 1 GB 空间 | 先写满空间跑 `/challenge/check` 通过阶段 1，再 `rm` 删掉大文件释放空间，重跑 `/challenge/check` 拿 flag |
| **3** | `rm -rf /` | `rm -rf --no-preserve-root /` 绕过防呆护栏 | **必须先在另一终端启动 `/challenge/check`** | 先观察默认 `--preserve-root` 拦截，再加 `--no-preserve-root` 清空根目录，在检测器终端收获 flag |
| **4** | `Life after rm -rf /` | 内建命令 `read` + 输入重定向 `<` + `echo` | **先开 `/challenge/check`**，删根后 `/flag` 恢复但不自动打印 | 利用仍在内存存活的 `bash` 执行 `read flag < /flag; echo "$flag"` 绕过缺失的 `cat` 读取 flag |
| **5** | `Finding meaning after rm -rf /` | 内建 `echo /*` / `printf '%s\n' /*` / Tab 补全 + `read` | **先开 `/challenge/check`**，删根后 flag 被放进随机名文件 | 先用 `echo /*` 或 `printf '%s\n' /*` 无 `ls` 找出随机文件名，再用 `read flag < /<随机名>; echo "$flag"` 读出 |

---

## 课后动手小练习

### 练习 1：高危代码安全审计——揪出隐藏的 Fork 炸弹与“灭世清理脚本”

请阅读下面 3 段 Bash 代码片段（**严禁在真实主机直接运行以下任意一段！**），分别指出它们隐藏的致命危害，并写出第 2 段的工程级安全修复方案：

```bash
# 片段 A
f() { f | f & }; f

# 片段 B（某初学者写的自动清理编译目录脚本）
#!/usr/bin/env bash
rm -rf $OUTPUT_DIR/*

# 片段 C（某人想清空当前目录的所有文件，却多敲了一个斜杠）
rm -rf /*
```

<details>
<summary>点击查看参考答案与解析</summary>

1. **片段 A（标准 Fork 炸弹）**：
   - 它与经典 `:(){ :|:& };:` 完全等价，只是把函数名从 `:` 换成了 `f`。一旦调用末尾的 `f`，就会在后台通过管道呈 $2^n$ 指数级派生无限子进程，瞬间耗尽进程表导致系统拒绝服务（DoS）。
2. **片段 B（空变量展开惨案）**：
   - 脚本既没有设置 `set -u`，也没有检查 `$OUTPUT_DIR` 是否非空。一旦 `$OUTPUT_DIR` 未定义或为空字符串，Bash 展开后命令会直接退化成 `rm -rf /*`，且**绕过 `--preserve-root` 护栏**，如果恰好以 `root` 权限运行，整台服务器会被当场清空！
   - **安全修复方案**：使用 `set -euo pipefail` + `${VAR:?...}` 强制非空校验，并用双引号包裹变量防止空格拆分：

```bash
#!/usr/bin/env bash
set -euo pipefail

# 明确指定目录，并通过 :? 确保变量一旦为空就立刻报错中止
OUTPUT_DIR="/tmp/demo_build"
rm -rf -- "${OUTPUT_DIR:?错误：OUTPUT_DIR 未定义或为空，拒绝删除！}"/*
```

3. **片段 C（绕过 `--preserve-root` 的通配符误删）**：
   - 作者原本想删当前目录下的内容（应为 `rm -rf ./*`），却写成了 `/*`。由于通配符 `*` 由 Bash 在传给 `rm` 之前就展开成 `/bin /etc /home /usr ...`，`rm` 看到的并不是单独的 `/` 参数，因此 GNU `rm` 默认的 `--preserve-root` 防呆保险栓**完全不会触发**，造成灾难性全盘删除。

</details>

---

### 练习 2：无害实战——在“零外部命令”环境下完成多文件侦察与统计

在你自己的 Linux 环境里，进入 `/tmp/no_path_lab` 目录，先用正常命令创建 3 个测试文件（包含 1 个以 `.` 开头的隐藏文件 `secret` 与 2 个普通文件，里面各自写入 2–3 行文本）。
接着开启一个子 Shell 并执行 `PATH=""` 彻底封死所有外部命令（禁用 `ls`、`cat`、`wc`、`grep`）。请**仅使用 Bash 内建命令**完成以下任务：
1. 列出当前目录下所有文件（**必须包含隐藏文件**）；
2. 读取隐藏文件的全部内容，并统计打印出它的总行数（不能用 `wc -l`！）。

<details>
<summary>点击查看参考答案与解析</summary>

完整可运行的无害实验脚本如下：

```bash
# 1. 准备安全实验目录与测试文件
mkdir -p /tmp/no_path_lab && cd /tmp/no_path_lab
printf "alpha\nbeta\n" > file1.txt
printf "gamma\n" > file2.txt
printf "clue line 1\nclue line 2\nclue line 3\n" > .hidden_flag

# 2. 在子 Shell 中清空 PATH，纯内建命令完成侦察与行数统计
(
    PATH=""

    echo "=== 1. 无 ls 列出全部文件（含隐藏文件） ==="
    # 开启 dotglob 选项，让 * 自动匹配隐藏文件（同时避开 . 和 ..）
    shopt -s dotglob
    printf '%s\n' *

    echo "=== 2. 无 cat 与无 wc 统计隐藏文件内容与行数 ==="
    count=0
    while IFS= read -r line || [ -n "$line" ]; do
        count=$((count + 1))
        printf '第 %d 行: %s\n' "$count" "$line"
    done < .hidden_flag
    printf '总行数: %d\n' "$count"
)

# 3. 清理实验环境
cd ~ && rm -rf /tmp/no_path_lab
```

典型终端输出：

```text
=== 1. 无 ls 列出全部文件（含隐藏文件） ===
.hidden_flag
file1.txt
file2.txt
=== 2. 无 cat 与无 wc 统计隐藏文件内容与行数 ===
第 1 行: clue line 1
第 2 行: clue line 2
第 3 行: clue line 3
总行数: 3
```

核心知识点：`shopt`、`printf`、`read` 和算术展开 `$((...))` 全都是 Bash 内建机制，哪怕整个 `/usr/bin` 被删光也能精确运行！

</details>

---

### 练习 3：逆向热身——从内存中抢救“运行后自删除”的 ELF 可执行样本

结合本课学到的“磁盘 `unlink` 与内存存活解耦”原理，在 `/tmp/mem_forensics` 目录里完成一次真实的 Linux 内存取证微演练：
1. 编写一个极简 C 程序 `self_delete.c`，它在打印自己的 PID 后立刻调用 `unlink(argv[0])` 把硬盘上的自己删掉，然后 `sleep(10)` 在内存中继续存活；
2. 将它编译后放到后台运行（`./self_delete &`），记录它的 PID；
3. 确认当前目录下 `./self_delete` 已经消失，再通过 `ls -l /proc/<PID>/exe` 观察 `(deleted)` 状态，并将它完整复制提取为 `recovered_elf`，最后用 `file` 和 `strings` 验证样本完整无损，并清理实验目录。

<details>
<summary>点击查看参考答案与解析</summary>

完整可运行的实验命令如下：

```bash
# 1. 创建实验目录并编写“自删除”演示程序
mkdir -p /tmp/mem_forensics && cd /tmp/mem_forensics
cat << 'EOF' > self_delete.c
#include <stdio.h>
#include <unistd.h>

int main(int argc, char *argv[]) {
    // 故意埋入一个特征字符串，方便恢复后用 strings 验证
    const char *marker = "SECRET_MARKER_FROM_DELETED_ELF";
    printf("进程 PID = %d，即将删除自身磁盘文件: %s\n", getpid(), argv[0]);
    if (unlink(argv[0]) == 0) {
        printf("磁盘上的自身二进制已删除，但我仍在内存中运行！(%c)\n", marker[0]);
    }
    fflush(stdout);
    sleep(10);
    return 0;
}
EOF

# 2. 编译并放到后台运行，立即记下后台进程 PID ($!)
gcc self_delete.c -o self_delete
./self_delete &
TARGET_PID=$!
sleep 0.5

# 3. 确认硬盘目录里已经找不到 ./self_delete
ls -l ./self_delete 2>&1 || true

# 4. 查看内核 /proc 暴露的进程可执行镜像链接（注意末尾的 (deleted)！）
ls -l "/proc/$TARGET_PID/exe"

# 5. 直接从内核映射把已删除的完整 ELF 提取回磁盘！
cp "/proc/$TARGET_PID/exe" ./recovered_elf

# 6. 验证恢复出的 ELF 完好无损，且能搜出内置特征字符串
file ./recovered_elf
strings ./recovered_elf | grep SECRET_MARKER

# 7. 终止后台演示进程并清理实验目录
kill "$TARGET_PID" 2>/dev/null || true
wait "$TARGET_PID" 2>/dev/null || true
cd ~ && rm -rf /tmp/mem_forensics
```

典型终端输出：

```text
进程 PID = 26825，即将删除自身磁盘文件: ./self_delete
磁盘上的自身二进制已删除，但我仍在内存中运行！(S)
ls: cannot access './self_delete': No such file or directory
lrwxrwxrwx 1 user user 0 ... /proc/26825/exe -> '/tmp/mem_forensics/self_delete (deleted)'
./recovered_elf: ELF 64-bit LSB pie executable, x86-64, version 1 (SYSV), dynamically linked, ...
SECRET_MARKER_FROM_DELETED_ELF
```

**逆向启发**：只要你真正吃透了 Linux 进程内存与文件系统 `unlink` 之间的解耦关系，“运行即自毁”的小伎俩在你眼里就变成了透明玻璃——`/proc/<PID>/exe` 永远能帮你把样本抓个正着！

</details>

<!-- NEXT_STEP_NAV_START -->
---

> ⬅️ 上一课：[Silly Shenanigans（Linux 多用户配置陷阱与安全机制演练）](./18-dojo-silly-shenanigans.md) ｜ 📖 [本课目录](./README.md) ｜ ➡️ 下一课：[Further Learning（Linux 进阶拓展资源、综合自检与逆向衔接指南）](./20-dojo-further-learning.md)
