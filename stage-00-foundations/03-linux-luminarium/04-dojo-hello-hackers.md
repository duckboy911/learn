# 靶场模块 1：Hello Hackers —— 初识 Linux 命令行、参数与历史记录

> 📍 **当前位置**：[首页](../../README.md) › [🧭 通关向导](../../LEARNING-PATH.md) › [阶段 0](../README.md) › [0.3 Linux 命令行实操（Linux Luminarium）](./README.md) › 第 4 / 20 课

> | 项目 | 内容 |
> | :--- | :--- |
> | **所属阶段** | [阶段 0：通用打底——Python、计算机通识与 Linux](../README.md) |
> | **所属课程** | [0.3 Linux 命令行实操 — pwn.college Linux Luminarium](./README.md)（第 4 / 20 课） |
> | **原视频/课程链接** | [Linux Luminarium Dojo Module 1: Hello Hackers（在线靶场模块）](https://pwn.college/linux-luminarium/hello/) |
> | **官方参考资料** | [pwn.college Linux Luminarium 主页](https://pwn.college/linux-luminarium/) ｜ [Hello Hackers 官方模块页](https://pwn.college/linux-luminarium/hello/) ｜ [pwn.college 平台官网](https://pwn.college/) |
> | **前置知识** | 建议已完成前 3 节视频导论课（尤其是第 1 课《The Command Line》）；零基础也可直接跟随本课上手，准备一个免费注册的 pwn.college 账号和现代浏览器即可 |
> | **资料溯源** | 基于亚利桑那州立大学（ASU）pwn.college 平台 Linux Luminarium 模块 1（*Hello Hackers*）官方讲义与 3 个实战关卡（*Intro to Commands*、*Intro to Arguments*、*Command History*）系统整理，并结合本地 Linux Shell 实验与逆向工程实战视角深度编写 |

---

## 本节学习目标

学完这一课，你将能够：

1. 熟悉 **pwn.college** 靶场（Dojo）的基本工作流程，能够独立在浏览器中启动关卡、打开终端、获取并提交 **Flag**。
2. 准确解剖 Linux 命令行提示符 `hacker@dojo:~$` 的每一部分含义，尤其能一眼区分普通用户提示符 `$` 与管理员（`root`）提示符 `#`。
3. 理解 Shell 读取输入、切分词元、执行命令、返回提示符的完整工作循环，牢固建立 **Linux 命令严格区分大小写（Case-Sensitive）** 的肌肉记忆。
4. 分清**命令（Command）**与**参数（Argument）**的边界，掌握使用 `whoami`、`echo` 与靶场专用命令 `hello` 传参，并理解命令行参数如何对应底层程序的 `argc` / `argv`。
5. 熟练运用方向键（`↑` / `↓`）、`history` 命令和 `Ctrl+R` 检索历史命令，顺利通关 *Hello Hackers* 全部 3 个关卡。

---

## 核心英文术语对照表

> [!NOTE]
> 在 pwn.college 靶场、Linux 系统报错以及后续 GDB 调试器里，所有提示信息都是英文。请把下面 12 个高频术语记牢，它们会伴随你整个逆向工程学习生涯。

| 英文术语 | 中文含义 | 本课核心理解 |
| :--- | :--- | :--- |
| **Terminal** | 终端 | 显示文字并接收键盘输入的窗口或网页界面，是人类与 Shell 对话的“外壳窗口” |
| **Shell** | 命令行解释器（外壳） | 运行在终端背后的核心程序（Linux 常见为 `bash`），负责解析你敲下的命令并调度执行 |
| **Prompt** | 命令提示符 | Shell 打印在行首的等待输入标志（如 `hacker@dojo:~$`），提示你现在可以输入下一条命令 |
| **Username** | 用户名 | 当前登录操作系统的账户身份；在 pwn.college 靶场普通环境中固定为 `hacker` |
| **Hostname** | 主机名 | 当前所处机器或容器的名字；在 pwn.college 中会根据你正在挑战的关卡名称动态生成 |
| **Administrative User (`root`)** | 管理员 / 超级用户 | Linux 中拥有最高系统权限的用户，其命令行提示符末尾通常以 `#` 代替 `$` |
| **Command** | 命令 | 命令行中输入的第一个词元，告诉 Shell 你要调用哪个具体程序或内置功能（如 `whoami`、`echo`、`hello`） |
| **Argument** | 参数 | 跟在命令后面、以空白字符分隔的附加数据，用来告诉命令“操作什么对象或传入什么信息” |
| **Case-Sensitive** | 大小写敏感 | 严格区分英文字母大小写的规则；在 Linux 中 `hello`、`Hello` 与 `HELLO` 是完全不同的名字 |
| **Command History** | 命令历史 | Shell 自动记录你曾执行过的命令列表，可用 `↑`/`↓` 方向键快速回溯，避免重复输入 |
| **Flag** | 旗帜 / 通关凭证 | CTF 与 pwn.college 靶场中证明你解出关卡的特定格式字符串，形如 `pwn.college{...}` |
| **SSH (Secure Shell)** | 安全外壳协议 | 用于从本地电脑加密连接到远程 Linux 服务器的网络协议，pwn.college 支持绑定公钥后用 `ssh` 直连靶场 |

---

## 一、走进 pwn.college 靶场：从“看视频”到“动手拿 Flag”

前三节视频课为你铺平了命令行、文件系统与符号链接的概念底座；从本课开始，我们将正式踏入 **pwn.college Linux Luminarium** 的在线实战靶场（**Dojo**，意为“武道馆”）。

与“只看不练”的传统教材不同，pwn.college 为每一个知识点都准备了独立的 Linux 容器环境与循序渐进的实战关卡（**Challenge**）。作为整个 Linux Luminarium 的第一个实战模块，**Hello Hackers**（[模块直达链接](https://pwn.college/linux-luminarium/hello/)）的定位非常明确——**教你与命令行交互的最核心基石**，一共包含 3 个关卡：

| 关卡序号 | 官方英文关卡名 | 中文主题 | 核心目标 |
| :---: | :--- | :--- | :--- |
| 关卡 1 | **Intro to Commands** | 命令入门 | 学会在提示符后输入并执行最基础的命令（调用 `hello`） |
| 关卡 2 | **Intro to Arguments** | 参数入门 | 学会在命令后附带额外参数（向 `hello` 传入单个参数 `hackers`） |
| 关卡 3 | **Command History** | 命令历史 | 学会使用方向键翻阅 Shell 历史记录，找回注入其中的 Flag |

### 如何在 pwn.college 启动你的第一个关卡？

1. **打开模块页面并登录**：访问 [https://pwn.college/linux-luminarium/hello/](https://pwn.college/linux-luminarium/hello/)，使用免费注册的 pwn.college 账号登录。
2. **展开关卡并点击 `Start`**：点开第一个关卡 *Intro to Commands*，你会看到两个启动按钮——`Start` 与 `Privileged`：
   - **`Start`（推荐，正式解题模式）**：以普通用户 `hacker` 身份启动真实的靶场环境，通关后拿到的是**可提交计分的真实 Flag**。
   - **`Privileged`（练习/特权调试模式）**：赋予更高权限（允许 `sudo` 等操作）方便你在难题中排查程序内部逻辑，但该模式用于练习与调试，通常不会给出可提交得分的正式 Flag。本模块 3 个基础关卡全部直接点 **`Start`** 即可。
3. **选择工作区入口进入终端**：容器启动后，页面提供四种连接方式：
   - **`Terminal`（网页终端，新手首选）**：点开即在浏览器里弹出一个现成的 Linux Shell，无需配置任何本地软件。
   - **`Code`（网页版 VS Code）**：内置文件浏览器、编辑器和底部终端，适合后续写脚本的模块。
   - **`Desktop`（云端图形桌面）**：完整的 Linux 桌面界面，可在里面打开终端应用。
   - **`SSH`（本地终端直连）**：在 pwn.college 个人设置中绑定你的 SSH 公钥（SSH key）后，即可直接在自己电脑的终端执行页面提供的 `ssh` 连接命令，获得最丝滑的输入延迟与本地复制粘贴体验。
4. **获取并提交 Flag**：每当你按要求完成关卡任务，终端（或命令历史）里就会出现一串形如 `pwn.college{...}` 的完整字符串。将它完整复制并粘贴回该关卡页面的输入框提交，看到通过提示即可继续下一关！

---

## 二、解剖命令行提示符：读懂 `hacker@dojo:~$` 的每一寸信息

当你点击 `Terminal` 打开终端时，终端会自动启动一个命令行 **Shell**（Linux 环境中默认通常是 **Bash**，即 Bourne-Again SHell）。很快，你会看到屏幕左上角停着这样一行文字，光标在末尾闪烁：

```text
hacker@dojo:~$
```

这一行并不是报错，也不是装饰，它的专业名称叫 **提示符（Prompt）**——意思是：“Shell 已经准备就绪，正在提示（prompting）你输入一条命令。”

很多新手把提示符当成一串无意义的乱码直接跳过，但实际上，这短短十几个字符浓缩了操作系统当前最关键的 4 条上下文情报：

```text
hacker  @  dojo  :  ~  $
  │     │    │   │  │  └─ 权限标志：$ 代表普通用户；# 代表管理员用户（root）
  │     │    │   │  └──── 当前所在目录：~ 是用户家目录（Home Directory）的简写
  │     │    │   └─────── 分隔符：把主机名和路径隔开
  │     │    └─────────── 主机名（Hostname）：当前 Shell 所在的机器/关卡环境名
  │     └──────────────── 英文 "at"，表示“在……这台机器上”
  └────────────────────── 用户名（Username）：当前登录的系统账户名
```

我们结合 pwn.college 官方讲义，逐段拆解每个组成部分：

1. **用户名 `hacker`（Username）**
   表示此刻是谁在操作这个 Shell。在 pwn.college Dojo 的常规环境中，你的用户名固定为 `hacker`；如果你在自己安装的 Ubuntu / WSL / Debian 电脑上打开终端，这里显示的则是你自己设置的登录用户名。
2. **主机名 `dojo`（Hostname）**
   表示你当前连在哪一台机器上。对于每天需要同时 SSH 登录十几台服务器的系统管理员或安全研究员来说，一眼瞄到主机名能避免“把测试机命令误敲到生产服务器”的惨剧。
   > 在官方示例里主机名简写成了 `dojo`，但在真实进入 pwn.college 关卡后，你会发现 `@` 后面的主机名实际上会**根据你当前正在挑战的关卡名动态派生**，方便你一眼确认自己连对了环境。
3. **当前路径简写 `~`**
   官方文档在这里俏皮地卖了个关子（*"We will cover what `~` means later :-)"*）。我们这里先做一个轻量剧透：`~` 代表当前用户的**家目录（Home Directory）**，在下一课《靶场模块 2：Pondering Paths》里我们会彻底讲透路径与 `~` 的全部奥秘。
4. **权限符号 `$` 与 `#`（最关键的安全信号）**
   - **`$`**：代表当前用户 `hacker` **不是**系统管理员，只拥有受限的普通用户权限。
   - **`#`**：代表当前用户已经是系统的**管理员 / 超级用户（`root`）**，拥有对整台 Linux 机器生杀予夺的最高控制权。

> [!TIP]
> **逆向视角衔接：为什么提示符末尾的 `$` 变成 `#` 会让安全研究员欢呼？**
>
> 在后续更高阶的 Linux 二进制逆向与漏洞利用（Pwn / Exploitation）学习中，你的终极目标常常是分析一个存在缺陷的高权限二进制程序，构造特定输入去劫持它的控制流，最终完成**权限提升（Privilege Escalation）**。当你运行完攻击脚本、看到原本的 `$` 突然变成 `#` 的那一瞬间——正如 pwn.college 官方所说：**“and you'll know that you've won!”**（你就知道自己彻底拿下了目标系统）。此外，在真实逆向调试中，养成随时看一眼 `用户名@主机名` 的习惯，也能防止你在本机、Docker 容器、虚拟机和远程靶机之间切换时误操作文件。

---

## 三、命令是怎么被执行的？—— 关卡 1（Intro to Commands）原理与实战

认识了提示符之后，我们来看第一关 **Intro to Commands** 的核心机制：**敲下一条命令并按下回车（Enter）时，Shell 背后究竟发生了什么？**

### 1. Shell 的“读取—解析—执行—再提示”循环

每当你在提示符后面输入一行文字并敲下回车，Shell 都会按一套严格且周而复始的流程工作：

```mermaid
flowchart TD
    A["终端显示提示符 hacker@dojo:~$"] --> B["用户输入一行命令并按下 Enter"]
    B --> C["Shell 按空白字符切分词元（Token）"]
    C --> D["第 1 个词元解析为命令名（Command）"]
    C --> E["其余词元解析为参数列表（Arguments）"]
    D --> F{"命令是否存在且大小写完全匹配？"}
    F -- "否" --> G["输出错误：command not found"]
    F -- "是" --> H["启动目标程序并将参数传入（argc / argv）"]
    E --> H
    H --> I["程序执行并在终端打印输出结果"]
    I --> J["程序运行结束，Shell 将该行写入 History"]
    G --> J
    J --> A
```

注意图中的闭环特性：**只要当前执行的命令运行结束（terminate），Shell 就会立刻重新打印提示符 `hacker@dojo:~$`，等待你的下一条指令。** 如果提示符没有回来，通常说明刚才那条命令还在运行（或者在等待你进一步输入）。

### 2. 第一个标准 Linux 命令：`whoami`

pwn.college 官方用 `whoami`（字面意思就是 "who am I"，即“我是谁”）来演示最纯粹的无参数命令调用。你可以在自己本地 Linux 终端或靶场终端里亲手敲一遍：

```bash
# 在提示符后输入 whoami 并按回车，查询当前生效的用户名
whoami
```

在 pwn.college 靶场中的典型终端交互过程如下：

```text
hacker@dojo:~$ whoami
hacker
hacker@dojo:~$
```

拆解这一瞬间发生的 3 件事：
1. 你在提示符后输入了命令 `whoami` 并按下回车；
2. Shell 找到并执行了 `whoami` 程序，该程序向终端打印出当前用户名 `hacker`；
3. `whoami` 执行完毕退出，Shell 再次打印 `hacker@dojo:~$`，宣告准备好接收下一条命令。

### 3. Linux 铁律：命令严格区分大小写（Case-Sensitive）

对于习惯了 Windows 命令行（`cmd` 里敲 `DIR` 和 `dir` 都能跑）的初学者，Linux 的第一道“下马威”就是**严格区分大小写**：

- `whoami` 是一个合法命令；
- `WHOAMI`、`Whoami`、`WhoAmI` 在 Linux 眼里全是**完全不同的未知名字**！

在本地 Bash 终端验证大小写错误时的典型表现：

```bash
# 正确写法：全小写 whoami
whoami

# 错误写法：全大写 WHOAMI（Bash 找不到名为 WHOAMI 的命令）
WHOAMI
```

典型终端输出（以靶场用户 `hacker` 为例）：

```text
hacker@dojo:~$ whoami
hacker
hacker@dojo:~$ WHOAMI
bash: WHOAMI: command not found
hacker@dojo:~$
```

看到 `command not found` 不要慌——90% 的新手初次遇到它，原因只有两个：**拼写漏了字母**，或者**大小写敲错了**。

### 4. 关卡 1（Intro to Commands）通关思路

回到 pwn.college 的 **Intro to Commands** 关卡：
- **关卡要求**：调用靶场内置的 `hello` 命令，即可拿到 Flag。
- **操作步骤**：
  1. 在 [Hello Hackers 模块页](https://pwn.college/linux-luminarium/hello/) 启动 **Intro to Commands** 关卡，点击 `Terminal` 打开终端。
  2. 确认终端已显示 `hacker@...:~$` 提示符。
  3. 严格以**全小写**输入 `hello` 并按回车：

```bash
# 关卡 1 解法：以全小写形式直接调用靶场提供的 hello 命令
hello
```

典型终端交互示意（真实 Flag 字符串因账号与关卡实例而异，此处用 `pwn.college{...}` 占位表示）：

```text
hacker@hello-hackers:~$ hello
Success! Here is your flag:
pwn.college{...}
hacker@hello-hackers:~$
```

> 记住：**千万不要输入 `HELLO` 或 `Hello`**，否则 Shell 会无情地回复 `bash: HELLO: command not found`。复制终端输出的完整 `pwn.college{...}` 字符串提交，第一关就顺利拿下了！

---

## 四、向命令传递数据：参数解析与关卡 2（Intro to Arguments）实战

第一关里的 `whoami` 和 `hello` 都不需要任何额外信息，但现实中的绝大多数命令行工具——比如“查看某个文件的内容”、“反汇编某个二进制程序”、“编译某份源代码”——都需要你告诉它们**具体要处理什么数据**。这些附加数据，就叫做**参数（Arguments）**。

### 1. Shell 如何切分“命令”和“参数”？

当你输入一整行文字并按下回车时，Shell 并不是把整行原封不动扔给操作系统，而是先做一次**词法切分（Parsing / Tokenization）**：
- 默认以**空格（以及制表符等空白字符）**作为分隔符，把一行文本切成一个个独立的词（Word / Token）；
- **第 1 个词**被认定为**命令（Command）**；
- **后面的所有词**依次被打包成**参数（Arguments）**，传递给该命令程序。

### 2. 用 `echo` 命令亲眼见证“单参数”与“多参数”

`echo`（字面意思是“回声”）是 Linux 中最经典、最直白的内置/基础命令之一：它的工作非常简单——**把你传给它的所有参数，依次原样“回声”打印回终端屏幕上**。

先看官方的**单参数**例子：

```bash
# 命令是 echo，后面只跟了 1 个参数：Hello
echo Hello
```

终端输出：

```text
hacker@dojo:~$ echo Hello
Hello
hacker@dojo:~$
```

再看官方的**多参数**例子：

```bash
# 命令是 echo，后面跟了 2 个参数：第 1 个是 Hello，第 2 个是 Hackers!
echo Hello Hackers!
```

终端输出：

```text
hacker@dojo:~$ echo Hello Hackers!
Hello Hackers!
hacker@dojo:~$
```

我们可以把上面两条命令和即将用于关卡 2 的命令放在一起，画一张 Shell 词元切分对照表：

```text
用户输入整行              │ 第 1 个词（Command） │ 第 2 个词（Arg 1） │ 第 3 个词（Arg 2）
──────────────────────────┼──────────────────────┼────────────────────┼────────────────────
whoami                    │ whoami               │ （无）             │ （无）
echo Hello                │ echo                 │ Hello              │ （无）
echo Hello Hackers!       │ echo                 │ Hello              │ Hackers!
hello hackers             │ hello                │ hackers            │ （无）
echo    Hello    Hackers! │ echo                 │ Hello              │ Hackers!
```

注意最后一行！即使你在 `Hello` 和 `Hackers!` 中间敲了 4 个空格，Shell 依然会把连续的空白字符当作**分隔符**吞掉，传给 `echo` 的仍然是干净的 2 个参数 `Hello` 和 `Hackers!`（因此 `echo` 打印出来中间只有 1 个空格）。

### 3. 本地实操验证：用 Python 透视 Shell 到底传了哪些参数

光看 `echo` 的屏幕输出，你可能还感受不到“一个参数”和“两个参数”在程序内部的真实区别。我们可以借用你在前面 CS50P 学过的 Python，在自己的 Linux 终端里写一个 10 行小脚本 `inspect_args.py`，把 Shell 交给程序的原始参数列表 `sys.argv` 彻底照出来！

创建并保存 `inspect_args.py`（完整可运行代码，附逐行注释）：

```python
# inspect_args.py —— 透视 Shell 传递给程序的命令行参数数组
import sys  # 导入标准库 sys，sys.argv 保存了命令行传入的全部词元

# len(sys.argv) 对应 C 语言里的 argc（参数总个数，包含程序名本身）
print(f"参数总数 (argc): {len(sys.argv)}")

# 遍历 sys.argv，打印每个位置下标和精确的字符串内容（用 repr 显示边界引号）
for index, arg in enumerate(sys.argv):
    print(f"argv[{index}] = {arg!r}")
```

现在在本地终端分别用“单参数”、“多参数”和“多空格”来运行它：

```bash
# 实验 1：传入 1 个参数 hackers
python3 inspect_args.py hackers

# 实验 2：传入 2 个参数 Hello 和 Hackers!
python3 inspect_args.py Hello Hackers!

# 实验 3：故意在参数之间敲多个空格，观察 Shell 如何折叠空白分隔符
python3 inspect_args.py    Hello     Hackers!
```

真实终端输出如下：

```text
$ python3 inspect_args.py hackers
参数总数 (argc): 2
argv[0] = 'inspect_args.py'
argv[1] = 'hackers'

$ python3 inspect_args.py Hello Hackers!
参数总数 (argc): 3
argv[0] = 'inspect_args.py'
argv[1] = 'Hello'
argv[2] = 'Hackers!'

$ python3 inspect_args.py    Hello     Hackers!
参数总数 (argc): 3
argv[0] = 'inspect_args.py'
argv[1] = 'Hello'
argv[2] = 'Hackers!'
```

看到 `argv[1]` 和 `argv[2]` 了吧？这就是你敲下回车那一瞬间，Shell 解析完空格后真正交到程序手里的数据结构！

> [!TIP]
> **逆向视角衔接：Shell 参数就是 C 语言的 `argc` / `argv`！**
>
> 在你后续使用 Ghidra、IDA 或 GDB 逆向分析 Linux ELF 二进制程序时，几乎每个命令行程序（包括大量入门级 CrackMe 和 CTF Reverse 题）的入口函数签名都是：
> ```c
> int main(int argc, char *argv[])
> ```
> 当你在反编译器里看到类似 `if (argc != 2)` 或 `if (strcmp(argv[1], "hackers") == 0)` 的伪代码时，现在你立刻就能明白它的含义——**它在检查用户是不是只传了 1 个命令行参数，并且该参数是不是严格等于 `"hackers"`！**
> 更进一步，以后你在 GDB 调试器里输入 `run hackers` 测试程序，或者用 Python 的 `pwntools` 库写 `process(["./crackme", "hackers"])` 自动化运行二进制文件时，本质上全都是在精准构造这套 `argv` 数组。

### 4. 关卡 2（Intro to Arguments）通关思路

回到 pwn.college 的 **Intro to Arguments** 关卡：
- **关卡要求**：运行 **`hello` 命令（注意：不是 `echo` 命令！）**，并给它传入**唯一一个参数 `hackers`**。
- **操作步骤**：
  1. 启动 **Intro to Arguments** 关卡并打开 `Terminal`。
  2. 先可以自己随便敲两遍 `echo Hello` 和 `echo Hello Hackers!` 练练手，感受命令和参数的交互。
  3. 接着输入正确的通关命令并按回车：

```bash
# 关卡 2 解法：命令名是 hello，后接一个空格，再传入单个全小写参数 hackers
hello hackers
```

典型终端交互示意：

```text
hacker@hello-hackers:~$ hello hackers
Success! Here is your flag:
pwn.college{...}
hacker@hello-hackers:~$
```

> [!WARNING]
> **常见坑点与避坑指南（Module 1 新手最高频踩坑 TOP 4）**
>
> 1. **误把 `echo` 当成通关命令**：不少同学刚照着讲义敲完 `echo Hello Hackers!`，顺手就敲了一句 `echo hello hackers`。结果屏幕乖乖打印出 `hello hackers`，却死活不出 Flag！原因很简单——你调用的命令是 `echo`，根本没有运行靶场用来校验并吐出 Flag 的 `hello` 程序。
> 2. **大小写混淆导致校验失败**：Linux 命令名区分大小写，而且绝大多数程序对参数内容也严格区分大小写。`Hello hackers`（命令大写）、`hello Hackers`（参数首字母大写）或 `hello HACKERS` 都会失败，必须一字不差地输入 `hello hackers`。
> 3. **连着提示符一起复制粘贴**：从教材或网页复制命令时，千万不要把行首的 `hacker@dojo:~$` 或 `$` 一起粘进终端！如果你把 `$ hello hackers` 粘进去，Shell 会试图执行一个名叫 `$` 的命令，直接报错 `bash: $: command not found`。
> 4. **中英文输入法混用**：在中文输入法状态下敲出的全角空格、中文叹号 `！` 或引号，在肉眼上有时与英文半角符号极像，但对 Linux Shell 来说完全是另一串 UTF-8 字节，会导致切分参数失败或字符串比对不通过。敲命令行前请务必切换为**英文半角输入法**。

---

## 五、告别重复敲字：命令历史机制与关卡 3（Command History）实战

随着你学习不断深入，你会发现自己在终端里敲的命令越来越长、越来越频繁。比如在逆向调试时，你可能要反复运行同一个带长路径、长参数的分析命令几十次。如果每次都从头一个字母一个字母重新敲，不仅效率极低，而且极易手误。

Linux Shell 早就为你准备好了偷懒神器——**命令历史（Command History）**。

### 1. 命令历史是怎么保存与翻阅的？

你在 Shell 里每执行一条命令，Shell 都会按时间先后顺序把这条命令记在内存的历史列表里；当你正常退出 Bash 会话时，这些记录还会被持久化保存到当前用户家目录下的隐藏文件 `~/.bash_history` 中，等你下次重新打开终端时再次加载回来。

最直观的使用方式，就是键盘右下角的**上下方向键**：
- 按 **上方向键 `↑`**：向更早的方向翻出上一条历史命令（每多按一次，就再往前翻一条）；
- 按 **下方向键 `↓`**：如果你翻过头了，按 `↓` 可以往更新的方向翻回来，一直回到最初的空白输入行。

当你把某条历史命令翻到当前提示符行后，你可以：
- 直接按 `Enter` 重新执行它；
- 用左/右方向键 `←` / `→` 移动光标，**修改其中几个字符**再按 `Enter`（例如把刚才敲错的 `hello Hackers` 改一个字母变成 `hello hackers`，省去重打全行的麻烦）；
- 如果只想看看它而**不想执行它**，直接抄下来或按 `Ctrl+C` 清空当前输入行即可！

### 2. 关卡 3（Command History）通关思路

理解了原理，第 3 关 **Command History** 就会显得既巧妙又轻松：
- **关卡机制**：正如 pwn.college 官方说明，这一关在启动容器时，特意提前把包含 Flag 的记录**直接注入（inject）到了你的 Shell 命令历史里**。
- **操作步骤**：
  1. 启动 **Command History** 关卡，点击 `Terminal` 打开终端。
  2. 什么都不用敲，直接在键盘上按一下 **上方向键 `↑`**！
  3. 此时，当前命令行的提示符后面会立刻浮现出历史记录中被注入的那一行内容，其中就包含了本关的 `pwn.college{...}` Flag！
  4. 直接选中复制这串 `pwn.college{...}`（在网页终端或常见 Linux 终端中，复制快捷键通常是 `Ctrl+Shift+C`，或右键 Copy），粘贴到页面提交即可。

> [!NOTE]
> **如果不小心在翻出 Flag 后按了回车怎么办？**
> 完全不用担心，系统不会炸掉！Shell 只会把那串 Flag 文本当成命令尝试执行，然后报一句无害的 `command not found`，而 Flag 字符串依然清晰地留在屏幕和历史记录里，直接复制提交就行。此外，你也可以在终端里输入内置命令 `history` 并回车，一次性把整个历史记录列表打印出来查看。

### 3. 进阶必备：4 个让你效率翻倍的终端历史与编辑技巧

除了最基础的 `↑` / `↓` 方向键，下面这 4 个在真实 Linux 环境下完全通用的快捷键/命令，建议从今天第一堂实战课就开始刻意练习：

```bash
# 技巧 1：查看全部命令历史（带编号）
history

# 技巧 2：只查看最近执行的 5 条命令，避免刷屏
history 5
```

典型终端输出示例：

```text
hacker@dojo:~$ history 5
    1  whoami
    2  echo Hello
    3  echo Hello Hackers!
    4  hello hackers
    5  history 5
hacker@dojo:~$
```

除了 `history` 命令，再记住 3 个高频键盘组合键（在 Bash 中默认生效）：

| 快捷键 | 名称 | 核心作用 | 使用场景举例 |
| :--- | :--- | :--- | :--- |
| **`↑` / `↓`** | 上/下翻历史 | 逐条前后翻阅刚敲过的命令 | 刚敲错一个参数，按 `↑` 改完再跑 |
| **`Ctrl + R`** | 反向增量搜索（`reverse-i-search`） | 按下后输入任意关键词，实时匹配历史中包含该词的最近一条命令；再按一次 `Ctrl + R` 继续往前匹配 | 忘记 20 分钟前敲过的那条超长命令，按 `Ctrl+R` 输入 `echo` 瞬间定位 |
| **`Ctrl + C`** | 中断当前输入/进程（`SIGINT`） | 如果当前行敲了一堆乱码想彻底清空重来，或某个程序卡住不退，按 `Ctrl+C` 立刻拿回干净提示符 | **注意**：终端里 `Ctrl+C` 不是“复制”，而是“取消/中断”！复制请用 `Ctrl+Shift+C` |
| **`Ctrl + L`** | 清屏（等价于 `clear` 命令） | 把滚满文字的终端画面清理干净，保留当前正在输入的命令行内容 | 屏幕太乱找不清最新输出时顺手清屏 |

> [!TIP]
> **逆向视角衔接：命令历史在调试提速与取证分析中的双重价值**
>
> 1. **调试器通用手感**：Linux 下的 Bash、Python 交互式解释器、以及你未来天天要用的二进制调试器 **GDB / pwndbg**，底层大都复用相同的 **GNU Readline** 行编辑引擎。也就是说，你今天练熟的 `↑`/`↓` 和 `Ctrl+R`，以后进了 GDB 查内存、下断点、翻阅复杂表达式时**全部无缝通用**！
> 2. **安全取证与 CTF 线索源**：在蓝队应急响应（DFIR）和 Linux 渗透/逆向混合型 CTF 赛题中，分析师拿到一台机器的访问权后，首批必查的高价值线索之一就是 `~/.bash_history`（以及 `~/.python_history`、`~/.gdb_history`）。许多粗心的操作者甚至会把带明文密码或敏感参数的命令留在历史文件里——第 3 关把 Flag 藏进 History 的设计，正是对这一真实安全场景的趣味致敬！

---

## 六、本模块实操速查与本地复现指南

在关闭本课、继续冲刺下一模块之前，我们把 *Hello Hackers* 模块的全部核心操作浓缩成一张速查表，并附上一份可以在任意本地 Linux 终端一键体验的综合实验命令，帮助你把知识真正内化。

### Module 1 全部关卡通关速查表

| 关卡名 | 核心考点 | 关键操作 / 命令 | 预期现象 |
| :--- | :--- | :--- | :--- |
| **1. Intro to Commands** | 无参数调用命令、区分大小写 | 输入 `hello` 并按回车 | 终端输出关卡 1 的 `pwn.college{...}` |
| **2. Intro to Arguments** | 区分命令与参数、传递单参数 | 输入 `hello hackers` 并按回车（切勿写成 `echo hello hackers`） | 终端输出关卡 2 的 `pwn.college{...}` |
| **3. Command History** | 翻阅 Shell 历史记录 | 打开终端后按上方向键 `↑`（或运行 `history`） | 历史记录中浮现被注入的关卡 3 `pwn.college{...}` |

### 本地 Linux 终端 1 分钟热身复现脚本

如果你暂时手边没有打开 pwn.college 网页，也可以在自己的本地 Linux / WSL 终端逐行敲下面这组命令，亲手感受提示符、大小写敏感、`echo` 多参数和 `history` 查看：

```bash
# 1. 查看当前用户名（对比提示符 @ 左边的名字）
whoami

# 2. 查看当前主机名（对比提示符 @ 右边的名字）
hostname

# 3. 体验单参数与多参数的 echo 回声效果
echo Hello
echo Hello Hackers!

# 4. 刻意触发一次大小写错误，记住 command not found 的长相
WHOAMI

# 5. 查看刚才敲过的最近 6 条命令历史（包含 history 6 本身）
history 6
```

在标准 Linux 环境（假设本地用户为 `hacker`、主机名为 `dojo`）下的典型终端输出如下：

```text
hacker@dojo:~$ whoami
hacker
hacker@dojo:~$ hostname
dojo
hacker@dojo:~$ echo Hello
Hello
hacker@dojo:~$ echo Hello Hackers!
Hello Hackers!
hacker@dojo:~$ WHOAMI
bash: WHOAMI: command not found
hacker@dojo:~$ history 6
    1  whoami
    2  hostname
    3  echo Hello
    4  echo Hello Hackers!
    5  WHOAMI
    6  history 6
hacker@dojo:~$
```

---

## 课后动手小练习

纸上得来终觉浅，下面 3 道小练习紧扣本课知识点，并把 Linux 命令行与逆向工程底层的 `argv` 逻辑串联起来。请先独立思考或在终端动手实验，再展开参考答案核对。

### 练习 1：命令行“故障诊断师”——找出 3 段终端操作中的问题

请仔细阅读下面 3 段模拟终端场景，分别回答每段末尾的问题：

- **场景 A**：某同学在调试环境中看到提示符为 `root@re-lab:~#`。请问：当前用户名是什么？主机名是什么？这个 Shell 是普通用户还是管理员权限？
- **场景 B**：某同学在 pwn.college 第 1 关输入了 `Hello`，终端回复 `bash: Hello: command not found`。为什么失败？如何修正？
- **场景 C**：某同学在 pwn.college 第 2 关输入了 `echo hello hackers`，终端只打印了一行 `hello hackers`，没有给出 Flag。原因是什么？应该输入什么命令？

<details>
<summary>点击查看参考答案与解析</summary>

- **场景 A 解答**：
  - 用户名：`root`
  - 主机名：`re-lab`
  - 权限级别：**管理员（超级用户）权限**。最直接的双重证据是用户名显示为 `root`，且提示符末尾是 `#` 而不是 `$`。在此状态下执行删除或修改系统文件的命令风险极高，务必格外小心。
- **场景 B 解答**：
  - 失败原因：**Linux 命令严格区分大小写**。首字母大写的 `Hello` 与目标命令 `hello` 在系统看来完全不是同一个程序，因此 Bash 报 `command not found`。
  - 修正命令：输入全小写的 `hello` 并按回车。
- **场景 C 解答**：
  - 失败原因：Shell 总是把**第一个词**当作要执行的命令。输入 `echo hello hackers` 时，实际执行的是 `echo` 命令，而 `hello` 和 `hackers` 只是被当作普通文本参数原样打印到了屏幕上，靶场的 `hello` 程序根本没有被调用。
  - 修正命令：直接输入 `hello hackers` 并按回车。

</details>

### 练习 2：预测并实测 Shell 的参数切分结果

假设你已经保存了本课第四节的 `inspect_args.py`。请**先用大脑预测**以下两条命令运行后，`argc`（参数总数）分别是多少、`argv[1]` 等元素分别是什么，然后再用本地终端运行验证你的猜测：

```bash
# 命令 1
python3 inspect_args.py   hello    hackers

# 命令 2
python3 inspect_args.py hello hackers 2026
```

<details>
<summary>点击查看参考答案与解析</summary>

先看实测运行输出：

```text
$ python3 inspect_args.py   hello    hackers
参数总数 (argc): 3
argv[0] = 'inspect_args.py'
argv[1] = 'hello'
argv[2] = 'hackers'

$ python3 inspect_args.py hello hackers 2026
参数总数 (argc): 4
argv[0] = 'inspect_args.py'
argv[1] = 'hello'
argv[2] = 'hackers'
argv[3] = '2026'
```

**要点解析**：
1. 在 Python 脚本中，`sys.argv[0]` 始终是脚本名称本身（`'inspect_args.py'`），所以传了 2 个外部参数时，`len(sys.argv)` 为 `3`；传了 3 个外部参数时，`len(sys.argv)` 为 `4`。
2. 命令 1 中间虽然故意敲了很多个空格，但 Shell 会把连续的空格全部视为分隔符，不会把多余空格塞进 `argv[1]` 或 `argv[2]`。
3. **预告**：如果你真的想让带空格的一整句话（如 `Hello Hackers!`）被当作**同一个参数**传入，就需要用到引号（如 `"Hello Hackers!"`）——这会在后续 Shell 进阶模块和变量/引用章节里深入展开！

</details>

### 练习 3：逆向热身小模拟——亲手写一个微型 `hello` 靶场校验程序

站在“出题人 / 逆向分析者”的视角看问题，能让你瞬间看透关卡背后的程序逻辑！请你用 Python 编写一个名为 `mini_hello.py` 的本地模拟程序，复刻 pwn.college 中 `hello` 命令在前两关的校验逻辑：

- 当不传任何参数运行 `python3 mini_hello.py` 时，打印 Level 1 模拟通关提示；
- 当传入**恰好 1 个参数**且内容**严格等于** `"hackers"`（区分大小写）运行 `python3 mini_hello.py hackers` 时，打印 Level 2 模拟通关提示；
- 其他任何情况（如传了 `Hackers` 或传了 2 个参数）均打印报错提示，并列出程序实际收到的参数列表方便排查。

<details>
<summary>点击查看参考答案与解析</summary>

完整可运行代码 `mini_hello.py`（附逐行注释）：

```python
# mini_hello.py —— 模拟 pwn.college Hello Hackers 关卡 1 与关卡 2 的参数校验逻辑
import sys  # 导入 sys 模块以读取 Shell 传入的参数列表


def main():
    # 切片取出除脚本名（sys.argv[0]）之外的所有命令行参数
    args = sys.argv[1:]

    # 关卡 1 逻辑：检查是否未传入任何参数（对应 hello）
    if len(args) == 0:
        print("[Level 1 模拟通关] 收到无参数调用 -> pwn.college{practice_level_1_intro_to_commands}")
    # 关卡 2 逻辑：检查是否恰好传入 1 个参数，且严格等于全小写 "hackers"（对应 hello hackers）
    elif len(args) == 1 and args[0] == "hackers":
        print("[Level 2 模拟通关] 收到精确参数 hackers -> pwn.college{practice_level_2_intro_to_arguments}")
    # 其他所有不满足条件的调用（大小写不符或参数个数不对）
    else:
        print(f"[未通关] 收到的参数列表为 {args}，请检查参数数量与大小写！")


# 作为主脚本运行时执行 main()
if __name__ == "__main__":
    main()
```

本地终端测试命令：

```bash
# 测试 1：模拟关卡 1（无参数）
python3 mini_hello.py

# 测试 2：模拟关卡 2（单参数 hackers）
python3 mini_hello.py hackers

# 测试 3：测试大小写错误（Hackers 首字母大写）
python3 mini_hello.py Hackers
```

实测终端输出：

```text
$ python3 mini_hello.py
[Level 1 模拟通关] 收到无参数调用 -> pwn.college{practice_level_1_intro_to_commands}

$ python3 mini_hello.py hackers
[Level 2 模拟通关] 收到精确参数 hackers -> pwn.college{practice_level_2_intro_to_arguments}

$ python3 mini_hello.py Hackers
[未通关] 收到的参数列表为 ['Hackers']，请检查参数数量与大小写！
```

**要点解析**：以后你在 Ghidra 反编译一个 C 语言 ELF 靶场程序时，看到的 `if (argc == 2 && strcmp(argv[1], "hackers") == 0)` 与上面这行 `elif len(args) == 1 and args[0] == "hackers":` 在核心逻辑上**一模一样**！通过自己动手写一遍校验程序，你已经悄悄完成了从“命令行使用者”到“程序逻辑审视者”的第一步思维跨越。

</details>

<!-- NEXT_STEP_NAV_START -->
---

> ⬅️ 上一课：[视频导学 3：符号链接与硬链接](./03-video-linux-luminarium-3-symbolic-links.md) ｜ 📖 [本课目录](./README.md) ｜ ➡️ 下一课：[Pondering Paths（深入理解 Linux 文件路径）](./05-dojo-pondering-paths.md)
