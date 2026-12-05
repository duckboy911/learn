# CS50P - Introduction：Python 入门导论与本地开发环境搭建

> 📍 **当前位置**：[首页](../../README.md) › [🧭 通关向导](../../LEARNING-PATH.md) › [阶段 0](../README.md) › [0.1 Python 基础（CS50P）](./README.md) › 第 1 / 11 课

> | 项目 | 内容 |
> | :--- | :--- |
> | **所属阶段** | [阶段 0：通用打底——Python、计算机通识与 Linux](../README.md) |
> | **所属课程** | [0.1 Python 基础 — Harvard CS50P](./README.md)（第 1 / 11 课） |
> | **原视频/课程链接** | [CS50P - Introduction（04:17）](https://www.youtube.com/watch?v=OvKCESUCWII&list=PLhQjrBD2T3817j24-GogXmWqO5Q5vYy0V&index=1) |
> | **官方参考资料** | [CS50P 课程官网](https://cs50.harvard.edu/python/2022/) ｜ [CS50P 官方大纲（Syllabus）](https://cs50.harvard.edu/python/2022/syllabus/) ｜ [Python 3 官方下载](https://www.python.org/downloads/) |
> | **前置知识** | 零基础可学，无需任何编程基础；准备一台可联网的 Linux / Windows / macOS 电脑即可 |
> | **资料溯源** | 基于 Harvard CS50P 开篇导论视频（CS50P - Introduction，主讲 David J. Malan）及 CS50P 官方课程大纲系统整理，并结合本教材库逆向工程学习路线与本地环境配置实战编写 |

---

## 本节学习目标

学完这一课，你将能够：

1. 准确理解 **Harvard CS50P** 的课程定位、教学风格，以及它与计算机科学通识课 **CS50x** 的分工与互补关系。
2. 说清**为什么逆向工程路线要先学 Python**，了解 Python 在解密脚本、二进制文件处理以及 Ghidra / GDB / `pwntools` / `angr` 生态中的核心角色。
3. 掌握 CS50P 全课 10 讲（**Lecture 0 – Lecture 9**）的完整知识地图，提前知道每一讲对应未来的哪些逆向场景。
4. 在本地电脑（Linux / Windows / macOS）独立完成 **Python 3** 与 **VS Code** 零基础环境搭建，避开 `PATH` 环境变量和版本冲突等经典新手坑。
5. 熟练使用终端验证 Python 安装、通过 **REPL 交互模式**做简单进制计算，并亲手编写、运行你的第一个环境检测脚本 `verify_env.py`。

---

## 核心英文术语对照表

> [!NOTE]
> 本教材库面向英文逆向工程生态。从第一课开始，请习惯把英文原词和中文概念绑在一起记忆——未来你在终端报错、VS Code 菜单、Ghidra 文档和 GDB 调试器里看到的都将是这些原词。

| 英文术语 | 中文含义 | 本课核心理解 |
| :--- | :--- | :--- |
| **Programming Language** | 编程语言 | 人类用来向计算机精确下达指令的形式化语言，如 Python、C、汇编 |
| **Interpreter** | 解释器 | 逐行读取并执行 Python 源代码的程序（Linux/macOS 上通常为 `python3`） |
| **Source Code** | 源代码 | 开发者用编程语言编写的纯文本代码文件，Python 源文件以 `.py` 结尾 |
| **Terminal / Shell** | 终端 / 命令行外壳 | 通过输入文字命令与操作系统交互的窗口（如 Linux Bash、Windows PowerShell） |
| **REPL** | 交互式解释器环境 | Read-Eval-Print Loop（读取-求值-打印-循环），敲一行 Python 代码立刻出结果的实时环境 |
| **IDE** | 集成开发环境 | 集代码编辑、语法高亮、终端、调试于一体的开发工具，本课推荐 VS Code |
| **PATH** | 系统环境变量 PATH | 操作系统用来查找命令行程序（如 `python3`）所在文件夹的路径清单 |
| **Package / Library** | 包 / 代码库 | 别人已经写好、可直接拿来复用的代码集合（Python 官方标准库或通过 `pip` 安装的第三方库） |
| **Reverse Engineering (RE)** | 逆向工程 | 在没有源代码的情况下，分析编译后的程序行为、还原核心逻辑与算法的技术 |
| **Binary** | 二进制文件 | 源代码经编译后生成的机器可执行程序（如 Linux 下的 ELF、Windows 下的 `.exe`） |
| **Decompiler** | 反编译器 | 把底层机器码重新翻译成接近 C 语言的伪代码以辅助人工分析的工具（如 Ghidra、IDA） |
| **Symbolic Execution** | 符号执行 | 用数学符号代替具体输入，借助求解器自动寻找能触发目标分支输入值的高级逆向技术（如 `angr`） |

---

## 一、认识 CS50P：为什么它是零基础学 Python 的黄金起点？

在 4 分多钟的开篇导论视频 *CS50P - Introduction* 中，哈佛大学教授 **David J. Malan** 开宗明义地介绍了这门课的全称——**CS50's Introduction to Programming with Python**（简称 **CS50P**）。

它是一门专门面向**完全没有编程经验的新手**、同时也适合想系统补齐 Python 工程化底座的学习者的开源课程。与市面上很多“只教语法碎片、不讲工程习惯”的速成教程不同，CS50P 有三个极其突出的特点：

1. **不只教“写代码”，更教“读代码、测代码、改 Bug”**：课程从第 0 讲起就反复强调代码可读性、查阅官方文档、拆解伪代码、处理异常以及编写单元测试。对于逆向工程学习者来说，**阅读与理解代码**的能力甚至比写代码更关键。
2. **全程实战驱动**：每一讲都配有精心设计的课后作业集（**Problem Sets**，简称 PSet 0 到 PSet 8）以及最终的综合项目（Final Project），所有题目都贴近真实问题，而不是枯燥的语法填空。
3. **世界一流的免费配套生态**：哈佛官方在 [cs50.harvard.edu/python](https://cs50.harvard.edu/python/2022/) 免费公开了全套高清视频、逐字稿、文字讲义（Notes）、示例代码、作业说明，以及基于浏览器运行的云端开发环境 **CS50 Codespace**（`cs50.dev`，底层由 GitHub Codespaces 驱动，内置 `check50` 自动判题工具和 `style50` 代码规范检查工具）。

### CS50P 与 CS50x 有什么区别？为什么要按顺序学？

很多同学看到阶段 0 里同时出现了 **CS50P** 和 **CS50x**，容易困惑它们是不是重复的。其实两者定位完全不同、相辅相成：

| 对比维度 | 0.1 CS50P（本课程） | 0.2 CS50x（下一门课） |
| :--- | :--- | :--- |
| **核心定位** | **Python 编程专精课** | **计算机科学广度通识课** |
| **涉及语言与主题** | 全程聚焦 Python 一门语言，由浅入深覆盖函数、异常、库、单测、文件、正则、面向对象等 | 跨越 Scratch、C 语言、内存、数据结构、算法、Python、SQL、Web 等多个计算机基础领域 |
| **上手难度** | **最平缓**：屏蔽内存管理细节，先让你轻松学会“像程序员一样思考” | **偏硬核**：第 1 周就切入 C 语言和内存概念，零基础直接学容易被指针劝退 |
| **在本路线中的作用** | 打造未来写逆向脚本的**第一把趁手武器**，先建立编程手感 | 补齐二进制、ASCII、内存布局、算法复杂度等**底层计算机通识** |

先用 CS50P 把 Python 这一门高级语言用顺手，再去学 CS50x 的计算机底层原理和 Linux Luminarium 的命令行实战，你的学习曲线会平滑得多，不会在第一周就被过多底层细节同时击垮。

---

## 二、为什么逆向工程要先学 Python？（逆向工具箱视角）

刚踏入逆向工程大门的新手常有一个疑问：“逆向不是看汇编代码、拆解 `.exe` 或 Linux 可执行文件吗？为什么不直接去学 C 语言和 x86-64 汇编，反而在阶段 0 先花时间学 Python？”

答案非常直接：**在真实的逆向工程工作流中，C 和汇编决定你“能不能看懂目标程序”，而 Python 决定你“能不能高效地把目标程序拿下”。**

绝大多数逆向工程师每天打交道最频繁的编程语言并不是汇编，而是 **Python**。它在逆向工程里承担着四大不可替代的核心作用：

### 1. 快速编写加解密与算法还原脚本

当你用反编译器（如 Ghidra）打开一个 Crackme 练习题或软件模块，辛苦读懂了里面的校验算法——比如“把用户输入的每个字符先和 `0x2A` 做异或（XOR），再比对内存里存好的 19 个字节”——你绝对不会拿计算器把 19 个字节挨个手算一遍。

用 Python，短短几行代码就能把整个解密过程自动化，几毫秒内验证你的分析结论是否正确。对于更复杂的 RC4、自定义 Base64、位运算移位加密，Python 更是省时百倍。

### 2. 自动化批量处理与修补二进制文件

逆向分析经常需要直接读写原始字节（`bytes`）：
- 从一个体积几 MB 的二进制文件中，按偏移地址批量提取隐藏的配置块或加密载荷；
- 批量解析文件头结构（例如 ELF / PE 文件头中的魔数、节区偏移与大小）；
- 编写脚本自动定位某条跳转指令并将其修补（Patching）成空指令，省去手工反复修改的失误。

### 3. 驱动几乎所有主流逆向与安全生态工具

Python 是当今二进制安全与逆向工程领域事实上的**通用扩展语言（Glue Language）**。几乎所有你会陆续用到的重量级免费/专业工具，底层都以 Python 作为脚本接口：

- **Ghidra（免费开源反编译器）**：支持通过内置 Jython 或 **PyGhidra** 编写 Python 脚本，自动批量重命名混淆函数、解密程序内所有加密字符串并自动打上注释。
- **IDA Pro（商业逆向工具）**：核心脚本引擎 **IDAPython** 同样基于 Python。
- **GDB（Linux 动态调试器）**：逆向与漏洞分析常用的现代 GDB 增强插件（如 **pwndbg**、**GEF**）全部由 Python 编写，你也可以在 GDB 内部直接跑 Python 脚本，在断点处自动抓取并打印复杂内存链表。
- **`pwntools`**：CTF 竞赛与二进制安全交互的标准 Python 库，用来自动启动本地目标程序或连接远程靶机、打包 64 位内存地址、发送精心构造的字节输入。
- **`angr` 与 `z3`**：前沿的自动化逆向利器。面对几百行绕来绕去的数学校验方程，可以通过 Python 调用 `z3` 约束求解器或 `angr` 符号执行引擎，让计算机替你反向解出唯一合法的输入（Flag）。

### 4. 先看一段 10 行“迷你逆向体验脚本”

为了让你直观感受到 Python 在逆向里的威力，下面是一段**真实可运行**的迷你解密脚本 `xor_preview.py`。假设你在未来分析一个程序时，发现它把一段密文字节存进了内存，并用单字节密钥 `0x2A` 做了异或加密：

```python
# xor_preview.py —— 感受 Python 在逆向解密中的直观威力
# （看不懂语法完全没关系，它们都会在 Lecture 0–6 逐一讲透！）

# 1. 模拟从目标二进制文件中提取出的 19 个十六进制密文字节
encrypted_bytes = [
    0x4C, 0x46, 0x4B, 0x4D, 0x51, 0x5A, 0x53, 0x5E, 0x42, 0x45,
    0x44, 0x75, 0x4C, 0x45, 0x58, 0x75, 0x58, 0x4F, 0x57,
]

# 2. 模拟从反编译代码中发现的单字节异或（XOR）密钥
xor_key = 0x2A

# 3. 对每个字节执行异或运算（^），再用 chr() 转回可读字符并拼成完整字符串
recovered = "".join(chr(byte ^ xor_key) for byte in encrypted_bytes)

# 4. 在终端打印还原后的明文
print(f"解密结果: {recovered}")
```

在终端运行它：

```bash
python3 xor_preview.py
```

输出立竿见影：

```text
解密结果: flag{python_for_re}
```

哪怕今天你还没学过列表、循环或推导式，只要读完中文注释就能感受到：**不需要复杂的项目配置，写完保存、敲一行命令，Python 就能立刻把冷冰冰的十六进制字节还原成人类可读的明文。** 这正是为什么我们要把 CS50P 放在整个学习路线的最前面。

> [!TIP]
> **逆向视角衔接**：上面脚本里出现的 `0x` 前缀表示**十六进制（Hexadecimal）**，`^` 表示**按位异或（Bitwise XOR）**。异或有一个逆向人最爱利用的数学性质：同一个数异或同一个密钥两次会还原成自己（`(A ^ K) ^ K == A`）。所以恶意软件和 CTF 题目极其喜欢用 XOR 隐藏明文字符串，而你也即将用 Python 轻松解开它们！

---

## 三、CS50P 全课 10 讲（Lecture 0–9）知识地图与逆向映射

CS50P 除了本节开篇导论之外，正文共包含 **10 讲（从 Lecture 0 编号到 Lecture 9，程序员习惯从 0 开始计数）**。为了让你学每一讲时都清楚“我现在在哪、学这个以后干嘛用”，先看全课与整个逆向路线的衔接关系：

```mermaid
flowchart TD
    L0["Lecture 0-1: 函数、变量与条件分支 (语法地基)"]
    L2["Lecture 2-3: 循环、列表字典与异常处理 (批处理与健壮性)"]
    L4["Lecture 4-5: 标准库、pip 与单元测试 (工具生态与验证)"]
    L6["Lecture 6-7: 文件 I/O 与正则表达式 (二进制读写与特征提取)"]
    L8["Lecture 8-9: 面向对象与进阶语法 (工程封装与 C++ 思维铺垫)"]
    NEXT["阶段 0 后半段: CS50x 计算机底层 + Linux 命令行"]
    RE["阶段 1-4: C 语言 → 汇编 → Ghidra/GDB → 逆向脚本实战"]

    L0 --> L2 --> L4 --> L6 --> L8 --> NEXT --> RE
```

下面这张 **10 讲全量知识地图**，把 CS50P 官方大纲的每一讲和它对应的逆向工程实战场景逐一打通：

| 课节编号 | 官方讲题 | 核心编程知识点 | 在未来逆向工程中的直接用处 |
| :---: | :--- | :--- | :--- |
| **Lecture 0** | **Functions, Variables**（函数与变量） | 解释器运行、`print`/`input`、`str`/`int`/`float`、字符串方法、自定义函数 `def` 与作用域 | 十六进制与十进制转换、计算内存偏移地址、封装可复用的辅助函数 |
| **Lecture 1** | **Conditionals**（条件分支） | `if`/`elif`/`else`、比较与逻辑运算符（`and`/`or`）、布尔值、`match` 模式匹配 | 理解反编译伪代码里的校验分支（`if (check(input))`）、编写过滤与判断逻辑 |
| **Lecture 2** | **Loops**（循环） | `while` 与 `for` 循环、`range()`、`list`（列表）、`dict`（字典）、嵌套循环 | **逆向最高频武器之一**：遍历字节数组解密、单字节密钥爆破（Brute-force）、建立字符映射表 |
| **Lecture 3** | **Exceptions**（异常处理） | `try`/`except`/`else`、捕获 `ValueError`/`IndexError` 等错误、`pass` 与主动抛错 | 编写批量扫描或模糊测试（Fuzzing）脚本时防止单次非法输入导致整个程序崩溃 |
| **Lecture 4** | **Libraries**（库与模块） | `import`、`random`/`statistics`、`sys.argv` 命令行参数、`pip` 安装第三方包、自定义模块 | 用 `sys.argv` 接收目标文件路径；安装并使用 `pwntools`、`z3-solver`、`capstone`、`angr` 等逆向神库 |
| **Lecture 5** | **Unit Tests**（单元测试） | `assert` 断言、使用 `pytest` 自动化测试函数边界条件与异常行为 | 逆向还原复杂加密算法后，用已知明密文测试集验证自己写的解密脚本 100% 准确无误 |
| **Lecture 6** | **File I/O**（文件读写） | `open()`、`with` 上下文管理器、文本/CSV/二进制文件读写、图像或字节流处理 | **逆向核心刚需**：以二进制模式（`"rb"` / `"wb"`）读取目标程序、提取嵌入数据、写出修补后的二进制文件 |
| **Lecture 7** | **Regular Expressions**（正则表达式） | `re` 模块、元字符、量词、分组捕获与字符串清洗验证 | 从海量反汇编日志、内存转储（Memory Dump）或恶意样本字符串中一键提取 Flag、IP、域名和 URL |
| **Lecture 8** | **Object-Oriented Programming**（面向对象） | `class`（类）、实例属性与方法、`__init__`、属性校验、继承与运算符重载 | 读懂并扩展 `pwntools`/Ghidra 中的对象接口；提前建立“类与对象”心智模型，为阶段 5 的 **C++ 逆向**打底 |
| **Lecture 9** | **Et Cetera**（进阶特性集锦） | `set`（集合）、`global`、常量约定、类型提示（Type Hints）、`argparse`、解包、`map`/`filter`、列表推导式、生成器 | 用 `argparse` 打造专业命令行逆向小工具；用推导式和生成器高效处理超大二进制样本 |

> [!TIP]
> **逆向视角衔接**：如果你觉得 10 讲内容看起来很长，请放心——按照每天 1–1.5 小时的节奏，2 到 3 周即可扎实打通全部 10 讲。其中 **Lecture 2（循环与列表字典）**、**Lecture 4（库与命令行参数）**、**Lecture 6（文件 I/O）** 和 **Lecture 7（正则表达式）** 在逆向中出镜率最高；而 **Lecture 5（单元测试）** 和 **Lecture 8（面向对象）** 千万不要跳过——前者帮你少走排查弯路，后者会让你以后读 `pwntools` 源码和 C++ 反编译代码时轻松数倍。

---

## 四、零基础本地环境搭建：Python 3 与 VS Code

### 4.1 云端 CS50 Codespace vs 本地开发环境：我该用哪个？

在 CS50P 官方原课里，老师会提到可以登录 `cs50.dev` 使用免费的云端浏览器版 VS Code（需要 GitHub 账号）。它非常适合跟着交官方作业，但对于走**逆向工程路线**的自学者，我们**强烈建议从今天起就在自己电脑上搭好本地 Python 3 + VS Code 环境**：

- 后续进入阶段 0.3（Linux）、阶段 1（C 语言）和阶段 3（Ghidra / GDB），你都需要频繁在本地终端运行脚本、读写本地二进制样本；
- 本地环境离线可用、响应极快，而且亲手配置一次终端和解释器，本身就是建立工程直觉的第一步。

动手安装前，先用一张简图看清你电脑上**编辑器、代码文件、终端、Python 解释器**四者是如何配合工作的：

```text
  ┌──────────────────────────┐        保存为纯文本        ┌──────────────────────┐
  │   VS Code 代码编辑器      │ ───────────────────────▶  │  verify_env.py       │
  │  （写代码、语法高亮）       │                           │ （你的 Python 源代码） │
  └──────────────────────────┘                           └──────────┬───────────┘
               │                                                    │
         打开内置终端                                          交给解释器读取
               ▼                                                    ▼
  ┌──────────────────────────┐      输入 python3 命令      ┌──────────────────────┐
  │  Terminal / Shell 终端   │ ───────────────────────▶  │  Python 3 解释器      │
  │ （输入命令、查看运行输出）  │ ◀───────────────────────  │ （翻译执行并输出结果）  │
  └──────────────────────────┘        打印回终端屏幕        └──────────────────────┘
```

### 4.2 安装 Python 3（按操作系统选择你的对应步骤）

请根据你当前使用的操作系统，选择对应的一节操作即可（推荐使用 **Python 3.10 或更高版本**，例如 3.12 / 3.13）。

#### 方案 A：Linux（Ubuntu / Debian，逆向工程最推荐的主力环境）

绝大多数现代 Linux 发行版都已预装 Python 3，但常常缺少包管理工具 `pip` 和虚拟环境模块 `venv`。打开终端（快捷键 `Ctrl + Alt + T`），依次运行：

```bash
# 1. 先检查系统是否已有 Python 3
python3 --version

# 2. 更新软件源列表（输入用户密码时屏幕不会显示星号，输完直接按回车即可）
sudo apt update

# 3. 安装或补全 Python 3、pip 包管理器与 venv 虚拟环境工具
sudo apt install -y python3 python3-pip python3-venv

# 4. 再次核对 Python 3 与 pip3 版本
python3 --version
pip3 --version
```

典型终端输出（版本号随系统发行版略有差异，只要主版本是 `3.10+` 即正常）：

```text
Python 3.12.3
pip 24.0 from /usr/lib/python3/dist-packages/pip (python 3.12)
```

#### 方案 B：Windows 10 / 11

1. 打开浏览器访问 Python 官方网站下载页：[https://www.python.org/downloads/](https://www.python.org/downloads/)。
2. 点击页面顶部的黄色按钮下载最新的 **Python 3.x** Windows 安装包（如 `python-3.12.x-amd64.exe`）。
3. 双击运行安装程序。**在第一个安装界面最底部，务必先勾选 `Add python.exe to PATH`**，然后再点击上方的 **`Install Now`**！
4. 等待进度条走完，出现 `Setup was successful` 后关闭窗口。
5. 按 `Win + S` 搜索并打开 **PowerShell**（或 Windows Terminal），运行命令验证：

```powershell
# 查看 Windows 上安装的 Python 版本（Windows 下通常用 python 或 py 命令）
python --version
# 查看 pip 包管理器版本
pip --version
```

典型输出：

```text
Python 3.12.x
pip 24.x from C:\Users\<你的用户名>\AppData\Local\Programs\Python\Python312\Lib\site-packages\pip (python 3.12)
```

> [!NOTE]
> **Windows 逆向学习者的提前预告**：目前学 CS50P 用原生 Windows 完全足够；等阶段 0 学完 CS50P 与 CS50x、进入 Linux 和二进制调试阶段时，可以安装 Windows 自带的 **WSL2（Ubuntu）** 或 Linux 虚拟机，体验和原生 Linux 几乎完全一致。

#### 方案 C：macOS

macOS 推荐以下两种方式之一（二选一即可）：

- **官方安装包（最省心）**：访问 [https://www.python.org/downloads/](https://www.python.org/downloads/) 下载 macOS `.pkg` 安装包，一路默认下一步完成安装。
- **Homebrew（适合已安装 Homebrew 的用户）**：打开“终端（Terminal）”执行：

```bash
# 使用 Homebrew 安装最新版 Python 3
brew install python

# 验证安装结果（macOS 统一使用 python3 命令）
python3 --version
pip3 --version
```

> [!WARNING]
> **常见坑点与避坑指南 1：Windows 漏勾 `PATH` 与 `python` / `python3` 命令混淆**
> 1. **Windows 报错 `'python' is not recognized` 或敲 `python` 弹出微软商店（Microsoft Store）**：99% 是安装时漏勾了 **`Add python.exe to PATH`**。最简单的修复办法是重新双击安装包，选择 **Modify**，在 *Advanced Options* 中勾选 **`Add Python to environment variables`** 后完成修复，再**重新打开一个新的终端窗口**即可生效。
> 2. **为什么教程有时写 `python3`，有时写 `python`？**：在 **Linux 和 macOS** 上，历史遗留原因导致标准命令几乎一律是 `python3`（直接输入 `python` 往往提示找不到命令）；在 **Windows** 上，官方安装包注册的命令通常是 `python`（或启动器 `py`）。你在自己电脑上跟着敲命令时，**只要记住自己系统能跑通的那一个**（本教材后续示例默认按 Linux/macOS 通用习惯写作 `python3`，Windows 用户直接替换为 `python` 即可）。
> 3. **切勿安装古老的 Python 2.7**：Python 2 已于 2020 年停止官方维护，且与 CS50P 的 f-string、`match` 等现代语法不兼容，务必确认版本号以 **`3.`** 开头。

---

### 4.3 安装并最小化配置 VS Code

你不需要装几十个花哨插件，零基础只需要把 **Visual Studio Code（VS Code）** 配置到“干净、顺手、能写能跑”即可：

1. **下载安装**：访问 [https://code.visualstudio.com/](https://code.visualstudio.com/)，下载对应操作系统的稳定版并完成安装（Windows 安装时建议勾选“添加到 PATH”及右键菜单“通过 Code 打开”）。
2. **安装官方 Python 扩展**：
   - 打开 VS Code，点击左侧栏的**扩展图标**（四个小方块，快捷键 `Ctrl + Shift + X`，macOS 为 `Cmd + Shift + X`）；
   - 在顶部搜索框输入 `Python`；
   - 认准发布者为 **Microsoft** 的官方 **Python** 扩展，点击 **Install（安装）**。它会为你提供语法高亮、自动缩进、代码补全与错误波浪线提示。
3. **建立专属学习文件夹**：
   - 尽量不要把 `.py` 文件散落在桌面！点击顶部菜单 `File -> Open Folder...`（文件 -> 打开文件夹），新建并打开一个英文纯路径目录，例如 `cs50p-study`（避免中文和空格路径，防止部分工具后续抽风）。
4. **学会打开集成终端与核对解释器**：
   - 在 VS Code 中按快捷键 `` Ctrl + ` ``（键盘左上角 `Esc` 下方的反引号键），或点击菜单 `Terminal -> New Terminal`，底部就会弹出终端窗口；
   - 如果需要切换 Python 解释器，按 `Ctrl + Shift + P`（macOS 为 `Cmd + Shift + P`）打开命令面板，输入 `Python: Select Interpreter` 并选中刚刚安装的 Python 3 版本。

> [!WARNING]
> **常见坑点与避坑指南 2：路径不一致与脚本文件名冲突**
> 1. **报错 `can't open file ... [Errno 2] No such file or directory`**：这通常不是代码写错了，而是**终端当前所在目录**和**你保存 `.py` 文件的目录**不一致。在终端里输入 `pwd` 查看当前所在路径、输入 `ls` 查看当前目录里有哪些文件，确认能看到你的 `.py` 文件后再运行！
> 2. **绝对不要给自己的练习文件起标准库的名字**：例如不要把文件命名为 `sys.py`、`random.py`、`re.py`、`math.py` 或 `platform.py`。当你以后写 `import sys` 时，Python 会优先导入你当前文件夹里的同名文件，导致一系列令人摸不着头脑的 `AttributeError`（俗称模块遮蔽 / Shadowing）。
> 3. **养成随时保存的习惯**：在 VS Code 里编辑完代码后，文件标签页旁如果还亮着一个白色小圆点，说明文件**尚未保存**——此时去终端运行，跑的还是旧代码！按 `Ctrl + S`（macOS 为 `Cmd + S`）保存后再运行。

---

## 五、第一个终端运行验证：REPL 与 `verify_env.py` 实战

环境装好后，我们通过**三步实操验收**，确保你的终端、解释器和编辑器全部打通。

### 5.1 第一步：核对解释器版本与位置

打开 VS Code 集成终端（或系统终端），输入以下命令检查当前生效的是哪一个 Python 解释器：

```bash
# 查看 Python 3 版本号（Windows 用户可将 python3 换为 python）
python3 --version

# 查看 python3 可执行文件实际安装路径（Windows PowerShell 请使用: where.exe python）
which python3
```

典型输出（以 Linux 为例）：

```text
Python 3.12.3
/usr/bin/python3
```

### 5.2 第二步：体验交互式解释器（REPL）

在终端直接输入 `python3`（不跟任何文件名）并回车，你就进入了 Python 的 **REPL（Read-Eval-Print Loop）** 实时交互环境。看到 `>>>` 提示符后，你可以逐行敲入表达式并立刻看到结果：

```python
>>> 2 + 3 * 4
14
>>> hex(255)
'0xff'
>>> ord('A')
65
>>> chr(65)
'A'
>>> exit()
```

刚才几行小实验已经让你提前体验了四个逆向常用内置函数：
- `hex(255)`：把十进制整数 `255` 转成十六进制字符串 `'0xff'`；
- `ord('A')`：查询字符 `'A'` 对应的 ASCII 十进制编码 `65`；
- `chr(65)`：反过来，把数字 `65` 还原为 ASCII 字符 `'A'`；
- `exit()`（或快捷键 `Ctrl + D` / Windows 下 `Ctrl + Z` 再回车）：退出 REPL，回到普通命令行。

> [!TIP]
> **逆向视角衔接**：无数资深逆向工程师在打开 Ghidra 或 GDB 分析程序时，旁边永远常驻一个开着 `python3` REPL 的终端窗口，把它当成**“程序员超级计算器”**！比如突然想算两个内存地址之间差多少字节（`0x4012a0 - 0x401000`），或者看看栈里一串十六进制 `0x41424344` 对应什么字母，随手在 `>>>` 里一敲立刻出答案，根本不需要新建 `.py` 文件。

### 5.3 第三步：编写并运行第一个脚本 `verify_env.py`

现在正式走一遍完整的“建目录 -> 写源码 -> 终端运行”标准开发流程。

先在终端创建并进入学习目录：

```bash
# 创建名为 cs50p-study 的学习文件夹（-p 表示目录已存在也不报错）
mkdir -p cs50p-study

# 切换进入该目录
cd cs50p-study
```

接着在 VS Code 中打开 `cs50p-study` 文件夹，新建文件 `verify_env.py`，输入以下完整代码并按 `Ctrl + S` 保存：

```python
# verify_env.py —— 本地 Python 3 开发环境验收脚本

# 导入标准库模块：platform 用于读取操作系统信息，sys 用于读取解释器信息
import platform
import sys

# 打印标题分隔行
print("=== Python 环境检查 ===")

# sys.version 包含详细版本字符串，用 split()[0] 提取最前面的版本号（如 3.12.3）
print(f"Python 版本: {sys.version.split()[0]}")

# sys.executable 显示当前正在运行的 python 解释器完整路径
print(f"解释器路径 : {sys.executable}")

# platform.system() 返回操作系统名（Linux / Windows / Darwin），machine() 返回 CPU 架构
print(f"操作系统   : {platform.system()} ({platform.machine()})")

# 逆向小彩蛋：一段十六进制编码的 UTF-8 字节字符串
hex_message = "48656c6c6f2c20435335305021"

# bytes.fromhex() 把十六进制文本还原为原始字节，再用 UTF-8 解码成可读文字
decoded_message = bytes.fromhex(hex_message).decode("utf-8")

# 输出解码后的欢迎语，验证整个脚本执行成功
print(f"解码结果   : {decoded_message}")
```

回到终端（确认当前就在 `cs50p-study` 目录内），运行脚本：

```bash
# 使用 Python 3 解释器运行 verify_env.py（Windows 用户可用 python verify_env.py）
python3 verify_env.py
```

典型终端输出（Linux x86-64 环境）：

```text
=== Python 环境检查 ===
Python 版本: 3.12.3
解释器路径 : /usr/bin/python3
操作系统   : Linux (x86_64)
解码结果   : Hello, CS50P!
```

只要你的屏幕上顺利印出了自己的 Python 版本号以及 `解码结果   : Hello, CS50P!`，恭喜你——你的本地编程与逆向脚本开发环境已经 100% 准备就绪！

### 5.4 开启 CS50P 自学的三条高效建议

1. **所有代码必须亲手敲一遍**：编程和逆向一样是“动手技能”，看懂代码和能独立写出不报错的代码之间隔着巨大的鸿沟。
2. **把报错当线索，而不是失败**：Python 的报错信息（Traceback）非常友好，每次出错先看**最后一行错误类型与提示**，再看它指出的**行号**，这就是最原汁原味的调试（Debugging）训练。
3. **坚持每讲复现课后练习**：本教材每课末尾都结合了 CS50P 原课习题与逆向热身题；学有余力时，强烈建议同步去 [CS50P 官网](https://cs50.harvard.edu/python/2022/) 多刷几道官方 Problem Set 巩固手感。

---

## 课后动手小练习

请先合上答案，亲手打开终端和 VS Code 完成下面 3 道热身练习，再点击展开核对参考答案。

### 练习 1：终端环境自检与 REPL 逆向速算

请打开终端进入 Python REPL（输入 `python3` 或 `python`），不新建文件，直接通过交互式命令算出以下三个在底层系统与逆向中高频出现的结果，最后安全退出 REPL：

1. 十进制 `4096`（Linux / Windows 常见的 4KB 内存页大小）对应的十六进制表示是什么？
2. 十六进制 `0x41`、`0x42`、`0x43` 分别对应哪三个 ASCII 字符？
3. 数字字符 `'0'` 对应的十进制和十六进制 ASCII 码分别是多少？（提示：字符 `'0'` 的编码并不是数字 `0`！）

<details>
<summary>点击查看参考答案与解析</summary>

在终端输入 `python3`（Windows 为 `python`）后依次执行：

```python
>>> hex(4096)
'0x1000'
>>> chr(0x41), chr(0x42), chr(0x43)
('A', 'B', 'C')
>>> ord('0')
48
>>> hex(ord('0'))
'0x30'
>>> exit()
```

**要点解析**：
- `4096 == 0x1000` 是逆向和系统编程里最经典的数字之一——你会反复在 GDB 和 Ghidra 里看到内存段基址以 `0x...000` 对齐，因为操作系统按 4096 字节（`0x1000`）分页管理内存；
- `'A'` = `0x41`（65）、`'0'` = `0x30`（48）也是高频锚点，以后在十六进制转储窗口（Hex Dump）里一眼看到 `41 42 43`，立刻就能反应出那是 `"ABC"`！

</details>

### 练习 2：编写自定义环境自检与 ASCII 对照脚本 `first_re_check.py`

请在你的 `cs50p-study` 目录中新建文件 `first_re_check.py`，要求实现两个功能：

1. 使用 `sys.version_info` 打印当前 Python 的主版本号和次版本号（例如 `Python 3.12`），并判断是否大于等于 `(3, 10)`，给出对应提示；
2. 逐个输出单词 `"CS50P"` 中每个字符的十进制与十六进制 ASCII 码表。

<details>
<summary>点击查看参考答案与解析</summary>

```python
# first_re_check.py —— 版本校验与 ASCII/十六进制速查小工具
import sys

# 提取主版本号（major）与次版本号（minor）
major = sys.version_info.major
minor = sys.version_info.minor
print(f"当前主版本: Python {major}.{minor}")

# 元组比较会自动先比主版本、再比次版本
if sys.version_info >= (3, 10):
    print("环境状态: 完全满足本教材库要求")
else:
    print("环境状态: 建议升级至 Python 3.10 或更高版本")

# 输出 "CS50P" 每个字符的十进制与十六进制编码
word = "CS50P"
print("\n字符 | 十进制 | 十六进制")
print("-----|--------|---------")
for ch in word:
    # :3d 表示占 3 位右对齐十进制，:02X 表示占 2 位补零的大写十六进制
    print(f"  {ch}  |  {ord(ch):3d}   |  0x{ord(ch):02X}")
```

终端运行命令：

```bash
python3 first_re_check.py
```

典型输出：

```text
当前主版本: Python 3.12
环境状态: 完全满足本教材库要求

字符 | 十进制 | 十六进制
-----|--------|---------
  C  |   67   |  0x43
  S  |   83   |  0x53
  5  |   53   |  0x35
  0  |   48   |  0x30
  P  |   80   |  0x50
```

**要点解析**：这段脚本用到了 `if` 分支、`for` 循环和 f-string 格式化，这些都会在接下来的 Lecture 0、1、2 里系统讲透。先跑通它，建立正反馈！

</details>

### 练习 3：逆向热身体验——解密第二段隐藏提示语

参考本课第二节的 `xor_preview.py`，新建一个脚本 `xor_warmup.py`。下面这串 19 字节的数据是用单字节密钥 `0x55` 异或加密后的结果：

```python
secret_bytes = [
    0x27, 0x30, 0x34, 0x31, 0x2C, 0x0A, 0x33, 0x3A, 0x27, 0x0A,
    0x39, 0x30, 0x36, 0x21, 0x20, 0x27, 0x30, 0x0A, 0x65,
]
```

请编写并运行 `xor_warmup.py`，把隐藏在其中的英文短语还原并打印到终端。

<details>
<summary>点击查看参考答案与解析</summary>

```python
# xor_warmup.py —— 单字节 XOR 解密热身
secret_bytes = [
    0x27, 0x30, 0x34, 0x31, 0x2C, 0x0A, 0x33, 0x3A, 0x27, 0x0A,
    0x39, 0x30, 0x36, 0x21, 0x20, 0x27, 0x30, 0x0A, 0x65,
]

# 题目给出的单字节异或密钥
key = 0x55

# 将每个密文字节与 0x55 异或后转回字符，拼成明文
plaintext = "".join(chr(b ^ key) for b in secret_bytes)

# 输出还原结果
print(f"隐藏提示语: {plaintext}")
```

终端运行命令：

```bash
python3 xor_warmup.py
```

输出：

```text
隐藏提示语: ready_for_lecture_0
```

**要点解析**：你已经亲手运行了人生中第一个“输入密文字节 -> 还原明文”的逆向解密脚本！正如解码出的结果所示——你已经准备好进入正式的 **Lecture 0：函数与变量** 了。

</details>

<!-- NEXT_STEP_NAV_START -->
---

> ⬅️ 上一课：本课起点（[查看通关向导](../../LEARNING-PATH.md)） ｜ 📖 [本课目录](./README.md) ｜ ➡️ 下一课：[函数与变量（Functions & Variables）](./02-cs50p-lecture-0-functions-variables.md)
