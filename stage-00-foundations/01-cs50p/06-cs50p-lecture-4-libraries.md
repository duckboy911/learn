# CS50P - Lecture 4 - Libraries（库与模块）

> 📍 **当前位置**：[首页](../../README.md) › [🧭 通关向导](../../LEARNING-PATH.md) › [阶段 0](../README.md) › [0.1 Python 基础（CS50P）](./README.md) › 第 6 / 11 课

> | 项目 | 内容 |
> | :--- | :--- |
> | **所属阶段** | [阶段 0：通用打底——Python、计算机通识与 Linux](../README.md) |
> | **所属课程** | [0.1 Python 基础 — Harvard CS50P](./README.md)（第 6 / 11 课） |
> | **原视频/课程链接** | [CS50P - Lecture 4 - Libraries（01:17:29）](https://www.youtube.com/watch?v=MztLZWibctI&list=PLhQjrBD2T3817j24-GogXmWqO5Q5vYy0V&index=6) |
> | **官方参考资料** | [CS50P Lecture 4 Notes](https://cs50.harvard.edu/python/2022/notes/4/) ｜ [Problem Set 4](https://cs50.harvard.edu/python/2022/psets/4/) ｜ [Python 标准库官方文档](https://docs.python.org/3/library/) |
> | **前置知识** | 已掌握 CS50P Lecture 0–3（函数、条件分支、循环、列表与字典、`try`/`except` 异常处理） |
> | **资料溯源** | 基于 Harvard CS50P（2022 版）Lecture 4 官方讲义大纲与 Python 3 标准库规范编写 |

---

## 本节学习目标

学完这一课，你将能够：

1. 理解**库（Library）**、**模块（Module）**与**包（Package）**的层次区别，熟练使用 `import` 与 `from ... import ...` 加载代码。
2. 掌握 Python 内置标准库 `random`（`choice`、`randint`、`shuffle`）与 `statistics`（`mean` 等）的核心用法及注意事项。
3. 使用 `sys.argv` 获取命令行参数，配合 `sys.exit()` 实现优雅的错误处理，并用**切片（Slice）**灵活截取参数列表。
4. 学会通过 `pip` 从 PyPI 安装并调用第三方包（如 `cowsay`、`requests`），理解 HTTP API 请求与 `json` 数据解析流程。
5. 编写属于自己的可复用 Python 模块，彻底理解 `if __name__ == "__main__":` 守卫语句的底层原理。

---

## 核心英文术语对照表

> [!NOTE]
> 在后续学习二进制逆向、漏洞脚本开发与 Linux 系统编程时，几乎所有工具文档（如 `pwntools`、`capstone`、`angr`）都围绕“模块、包、命令行参数、API、JSON”展开。建议牢记下表中的英文原词。

| 英文术语 | 中文含义 | 本课核心理解 |
| :--- | :--- | :--- |
| **Library** | 库 | 别人或自己事先写好、可供其他程序直接复用的代码集合（广义概念） |
| **Module** | 模块 | Python 中单个可被导入的 `.py` 文件，是代码复用的最小组织单元 |
| **Package** | 包 | 由多个模块目录组织而成的第三方库，通常打包发布供全局安装使用 |
| **Standard Library** | 标准库 | 随 Python 安装自带的官方模块集合（如 `random`、`statistics`、`sys`、`json`） |
| **Namespace** | 命名空间 | 存放变量名与函数名的作用域容器，防止不同模块里的同名函数互相覆盖 |
| **PyPI** | Python 包索引 | Python Package Index（`pypi.org`），全球开源 Python 第三方包的官方仓库 |
| **`pip`** | Python 包管理器 | 官方命令行安装工具（如 `pip install requests`），负责从 PyPI 下载并安装包 |
| **Command-Line Arguments** | 命令行参数 | 运行程序时紧跟在命令后面的附加输入，在 Python 中保存在列表 `sys.argv` 里 |
| **Slice** | 切片 | 使用 `list[start:stop]` 语法截取列表或字符串的连续子区间 |
| **Exit Status** | 退出状态码 | 程序结束时返回给操作系统的整数信号（`0` 表示正常成功，非零通常表示出错） |
| **API** | 应用程序编程接口 | Application Programming Interface，不同软件或服务器之间交换数据的约定接口 |
| **JSON** | JavaScript 对象表示法 | 一种轻量级、跨语言的纯文本数据交换格式，结构与 Python 字典和列表高度对应 |
| **`__name__`** | 模块内置名称属性 | Python 自动为每个模块设置的特殊变量；直接运行时为 `"__main__"`，被导入时为模块名 |

---

## 一、什么是库（Libraries）与模块（Modules）？

在前面几节课里，我们写的每一个程序都是“从零手搓”。但在真实开发中，程序员绝不会每次都重新造轮子——例如每次需要生成随机数、算平均值、发网络请求，都要自己去实现底层数学公式或网络协议。

**库（Library）**的核心思想很简单：**站在前人的肩膀上（Stand on the shoulders of prior coders）**。当你发现自己在不断复制粘贴旧项目里的代码，或者需要某项通用能力时，就可以把这些功能封装起来，以**模块（Module）**的形式导入新程序。

在 Python 中，你用 `import` 语句能加载的代码来源主要分为三层：

```mermaid
flowchart LR
    A["你的 Python 脚本 (app.py)"] --> B["import / from ... import"]
    B --> C["1. Python 内置标准库 (random, statistics, sys, json)"]
    B --> D["2. PyPI 第三方包 (通过 pip 安装: cowsay, requests)"]
    B --> E["3. 本地自定义模块 (同目录下的 sayings.py)"]
```

这三层构成了 Python 极其强大的生态系统——而 CS50P 第 4 讲正是带你自底向上把这三层全部打通。

---

## 二、内置标准库实战：`random` 与 `statistics`

Python 安装完成后就自带了一整套“开箱即用”的**标准库（Standard Library）**，无需额外下载，直接用关键字 `import` 就能调用。

### 2.1 `import` 与 `from ... import`：抛硬币模拟器（`generate.py`）

标准库 `random` 专门负责生成伪随机数据。我们先看最经典的抛硬币例子：模块里内置了 `random.choice(seq)` 函数，它会从一个序列（如列表 `list`）中等概率随机抽取一个元素并返回。

新建文件 `generate.py`：

```python
# 导入整个 random 标准库模块
import random

# 调用 random 模块里的 choice 函数，传入包含 2 个字符串的列表
# 每个元素被选中的概率各为 50%
coin = random.choice(["heads", "tails"])

# 打印本次抛硬币的随机结果
print(coin)
```

在终端中多次运行：

```bash
python3 generate.py
python3 generate.py
python3 generate.py
```

典型输出（每次运行结果随机）：

```text
heads
tails
heads
```

观察上面的写法：因为我们写的是 `import random`，所以调用函数时必须加上模块名前缀 `random.choice(...)`。如果程序里只需要用到 `random` 中的 `choice` 这一个函数，可以使用更精准的 `from ... import ...` 语法：

```python
# 只从 random 模块中把 choice 函数单独引入当前作用域
from random import choice

# 引入后可以直接写 choice(...)，无需再加 "random." 前缀
coin = choice(["heads", "tails"])
print(coin)
```

两种导入方式如何抉择？
- **`import random`**（保留命名空间前缀）：适合大型项目或使用多个函数的场景。别人读到 `random.choice(...)` 一眼就知道它来自 `random` 模块，而且不会和你自己写的同名函数 `def choice():` 冲突。
- **`from random import choice`**（按需导入）：适合脚本短小、频繁调用某个函数且确定不会产生命名冲突的场景，写起来更简洁。

### 2.2 生成随机整数：`random.randint(a, b)`

如果想模拟掷骰子或者猜数字游戏（生成 `1` 到 `10` 之间的随机整数），可以使用 `random.randint(a, b)`。注意它是一个**双闭区间 `[a, b]`**，即最小值 `a` 和最大值 `b` 都有可能被抽中：

```python
# 导入 random 模块
import random

# 生成一个满足 1 <= number <= 10 的随机整数（包含 1 和 10）
number = random.randint(1, 10)

# 输出随机生成的整数
print(number)
```

运行测试：

```bash
python3 generate.py
```

典型输出：

```text
7
```

### 2.3 原地洗牌：`random.shuffle(x)`

假如我们有一组扑克牌 `["jack", "queen", "king"]`，想把它们的顺序随机打乱，可以使用 `random.shuffle(x)`：

```python
# 导入 random 模块
import random

# 初始化待洗牌的列表
cards = ["jack", "queen", "king"]

# 原地（in-place）打乱 cards 列表中元素的顺序；注意它不返回新列表！
random.shuffle(cards)

# 逐张打印洗牌后的结果
for card in cards:
    print(card)
```

运行测试：

```bash
python3 generate.py
```

典型输出（顺序每次不同）：

```text
queen
king
jack
```

请务必记住 `random.shuffle(cards)` 的一个关键特性：**它是原地修改（in-place modification）**，直接重排原列表 `cards` 里的元素，函数的返回值是 `None`。不要误写成 `cards = random.shuffle(cards)`！

### 2.4 数据统计库：`statistics`（`average.py`）

Python 还内置了用于基础统计计算的 `statistics` 模块，例如求算术平均数 `mean()`、中位数 `median()`、众数 `mode()` 等。

新建 `average.py`：

```python
# 导入内置统计模块 statistics
import statistics

# 计算列表 [100, 90] 的算术平均值并打印
print(statistics.mean([100, 90]))
```

运行测试：

```bash
python3 average.py
```

终端输出：

```text
95
```

（注：如果列表中元素均值不能整除，例如 `statistics.mean([100, 91])`，结果会自动返回浮点数 `95.5`。）

> [!TIP]
> **逆向视角衔接**：`random` 模块生成的并不是“真随机”，而是基于梅森旋转算法（Mersenne Twister）的**伪随机数（PRNG）**。只要提前固定种子（`random.seed(42)`），它产生的随机数序列就完全可复现！在逆向工程与 CTF 实战中，这一点极其关键：
> - 分析恶意软件的 **DGA（域名生成算法）** 或破解使用伪随机数的加密/抽奖程序时，一旦逆向出它的随机数算法和种子（如以当前时间戳为种子），就能精准预测所有“随机”输出；
> - 相反，如果你在写漏洞挖掘的模糊测试脚本（Fuzzer）想复现某个崩溃用例，固定 `random.seed(...)` 就能让随机测试输入 100% 重放；而涉及真正的密码学密钥或 Token 生成时，则必须改用 Python 的密码学安全标准库 `secrets`。

---

## 三、命令行参数（Command-Line Arguments）与列表切片（`slice`）

到目前为止，我们想给程序喂数据，要么硬编码在源码里，要么在运行后通过 `input()` 一步步手动输入。但在 Linux 终端与逆向工程工具链里，更常见、更高效的用法是在**启动命令的同一行直接传入参数**——例如你熟悉的 `python3 average.py 100 90` 或 `ls -la /tmp`。

### 3.1 认识 `sys` 模块与 `sys.argv`

Python 的内置系统模块 `sys`（System）提供了与解释器和操作系统交互的接口。其中最重要的属性之一就是 **`sys.argv`**（Argument Vector，参数向量）。

每当你在终端敲下命令启动 Python 脚本时，Python 解释器会自动把命令行按空格拆分成一个**字符串列表**，装进 `sys.argv` 里：

```text
终端输入命令:  python3   name.py   David   Malan
                           │         │       │
                           ▼         ▼       ▼
sys.argv 列表:         [ "name.py", "David", "Malan" ]
列表索引 index:              0         1        2
元素类型 type:              str       str      str
```

请特别留意两个细节：
1. **`sys.argv[0]` 永远是当前脚本的文件名**（如 `"name.py"`），用户真正传入的第一个参数是从索引 **`1`** 开始的（`sys.argv[1]`）！
2. 命令行传进来的所有参数在 `sys.argv` 中**全都是字符串（`str`）**，如果需要拿来做数学计算，必须手动用 `int()` 或 `float()` 转换。

### 3.2 四步演进：写出健壮的 `name.py`

下面我们沿着 CS50P 讲义的真实演进思路，一步步把命令行参数处理写到工业级规范。

#### 第 1 步：最简单的读取（存在崩溃隐患）

新建 `name.py`：

```python
# 导入系统模块 sys
import sys

# 读取命令行传入的第一个用户参数（索引 1）
print("hello, my name is", sys.argv[1])
```

传入参数运行时一切正常：

```bash
python3 name.py David
```

输出：

```text
hello, my name is David
```

但如果用户忘记传名字，直接运行 `python3 name.py`，列表 `sys.argv` 此时只有 1 个元素 `["name.py"]`，访问索引 `1` 就会立刻崩溃：

```text
Traceback (most recent call last):
  File "name.py", line 5, in <module>
    print("hello, my name is", sys.argv[1])
                               ~~~~~~~~^^^
IndexError: list index out of range
```

#### 第 2 步：结合第 3 讲的 `try / except` 捕获越界异常

```python
import sys

try:
    # 尝试访问第一个用户参数
    print("hello, my name is", sys.argv[1])
except IndexError:
    # 若用户没有传入任何参数，捕获列表索引越界异常并给出提示
    print("Too few arguments")
```

#### 第 3 步：用 `len(sys.argv)` 精确校验参数个数

`try / except` 只能兜住参数过少的情况；如果用户多传了参数（如 `python3 name.py David Malan`），程序不会报错，却会悄悄忽略 `"Malan"`。我们可以主动检查 `len(sys.argv)`（如果用户希望传入带空格的全名，在终端里应写成 `python3 name.py "David Malan"`，引号内会被视为单个参数）：

```python
import sys

# 校验命令行参数总数（包含索引 0 的脚本名本身，所以期望长度为 2）
if len(sys.argv) < 2:
    print("Too few arguments")
elif len(sys.argv) > 2:
    print("Too many arguments")
else:
    print("hello, my name is", sys.argv[1])
```

#### 第 4 步（推荐范式）：用 `sys.exit()` 把错误检查与主逻辑解耦

第 3 步虽然逻辑正确，但主业务逻辑被缩进藏在了 `else` 分支里。当参数校验条件变多时，代码会层层嵌套、越来越难读。更好的工程习惯是使用 **`sys.exit()`** 在程序开头做“卫语句（Guard Clauses）”检查——只要参数不合法，就立即打印提示并终止程序：

```python
import sys

# 阶段 1：前置错误检查——不符合条件时立即输出信息并退出程序
if len(sys.argv) < 2:
    sys.exit("Too few arguments")
elif len(sys.argv) > 2:
    sys.exit("Too many arguments")

# 阶段 2：走到这里可以 100% 确信参数数量合法，安心执行核心业务
print("hello, my name is", sys.argv[1])
```

运行测试：

```bash
python3 name.py
echo $?
python3 name.py David
echo $?
```

终端输出：

```text
Too few arguments
1
hello, my name is David
0
```

注意上面的 `echo $?`（Linux/Bash 中查看上一条命令的**退出状态码 Exit Status**）：
- 当 `sys.exit("Too few arguments")` 传入字符串时，Python 会把提示打印到标准错误流，同时向操作系统返回退出码 **`1`**（表示“运行失败”）；
- 正常执行完或调用 `sys.exit(0)` 时，返回退出码 **`0`**（表示“执行成功”）。这在编写 Linux 自动化脚本和逆向批处理流水线时非常有用。

### 3.3 列表切片（`slice`）：一次向多个人打招呼

现在换一个需求：如果我们希望用户可以传入任意多个名字（例如 `python3 name.py David Brian Carter`），并对每个人都打一声招呼，该怎么写？

如果你直接写 `for arg in sys.argv:`，就会出现一个尴尬的 Bug：

```python
import sys

if len(sys.argv) < 2:
    sys.exit("Too few arguments")

# 错误示范：sys.argv[0] 是脚本文件名 "name.py"，也会被遍历进去！
for arg in sys.argv:
    print("hello, my name is", arg)
```

运行 `python3 name.py David Brian` 会多输出一行 `hello, my name is name.py`！

为了优雅地跳过索引 `0`，Python 提供了极其强大的**切片（Slice）**语法：**`列表[起始索引:结束索引]`**（规则为**左闭右开**：包含起始索引，不包含结束索引；省略起始表示从头开始，省略结束表示一直取到末尾）。

先用一张索引刻度图看透正负索引与切片范围：

```text
sys.argv:   [ "name.py",  "David",  "Brian",  "Carter" ]
正数索引:         0          1         2          3
负数索引:        -4         -3        -2         -1

sys.argv[1:]   ──▶ [ "David", "Brian", "Carter" ]  （从索引 1 取到末尾）
sys.argv[1:-1] ──▶ [ "David", "Brian" ]            （从索引 1 取到倒数第 1 个之前）
```

用 `sys.argv[1:]` 改造 `name.py`：

```python
import sys

# 至少需要传入 1 个名字（即 sys.argv 长度至少为 2）
if len(sys.argv) < 2:
    sys.exit("Too few arguments")

# 使用切片 sys.argv[1:] 跳过索引 0 的脚本名，只遍历真正的用户参数
for arg in sys.argv[1:]:
    print("hello, my name is", arg)
```

运行测试：

```bash
python3 name.py David Brian Carter
```

终端输出：

```text
hello, my name is David
hello, my name is Brian
hello, my name is Carter
```

如果你想同时去掉开头的文件名和最后一个参数，就可以像讲义中演示的那样写 `sys.argv[1:-1]`——负数索引 `-1` 代表倒数第一个元素，因为切片右端不包含结束索引，所以恰好把最后一个元素排除在外。

> [!TIP]
> **逆向视角衔接**：Python 的 `sys.argv` 并非凭空发明，它直接对应 C 语言和 Linux 操作系统底层的入口函数签名：
> ```c
> int main(int argc, char *argv[]);
> ```
> 当你进入阶段 1（C 语言）和阶段 2（x86-64 汇编逆向）反编译一个 Linux ELF 二进制程序时，看到 `main` 函数的第一个参数 `argc`（放在 `RDI` 寄存器）就是 `len(sys.argv)`，第二个参数 `argv`（放在 `RSI` 寄存器）就是字符串指针数组 `sys.argv`——同样满足 `argv[0]` 是程序路径、`argv[1]` 是第一个命令行参数！现在弄透 `sys.argv`，将来在 IDA / Ghidra 里看 `if (argc < 2)` 就能瞬间秒懂程序用法。

---

## 四、第三方包（Packages）、PyPI 与 `pip` 包管理器

标准库虽然丰富，但不可能涵盖全世界所有需求（比如二进制反汇编、解析 ELF 文件头、绘制字符画、发送复杂 HTTP 请求）。于是全世界的开发者把自己写好的模块打包分享出来，这就是**第三方包（Third-Party Packages）**。

### 4.1 什么是 PyPI 与 `pip`？

- **Package（包）**：在 Python 中，单个 `.py` 文件叫模块（Module），而把多个相关模块整理进目录并打包成可分发的完整功能库，通常称为包（Package）。
- **PyPI（Python Package Index，网址 <https://pypi.org>）**：Python 官方的开源包仓库，上面托管着数十万个由社区维护的第三方包（比如未来逆向高频用到的 `pwntools`、`capstone`、`keystone-engine`、`frida`、`pycryptodome` 全部托管在这里）。
- **`pip`**：Python 自带的命令行包管理器，一条命令就能自动从 PyPI 下载并安装对应的包及其依赖。

### 4.2 安装并体验 `cowsay`（`say.py`）

CS50P 用一个趣味十足的第三方包 **`cowsay`** 演示了如何安装和调用外部包——它可以在终端里画出一只 ASCII 字符小牛（或者霸王龙），替你喊出指定台词。

首先在终端安装 `cowsay`：

```bash
# 使用 pip 从 PyPI 下载并安装 cowsay 包
pip install cowsay
```

> [!NOTE]
> **Linux 环境小贴士**：在较新的 Ubuntu / Debian 系统（如 Ubuntu 24.04）中，直接全局运行 `pip install` 可能会触发系统保护报错 `error: externally-managed-environment`。此时推荐先创建并激活一个项目隔离的**虚拟环境（Virtual Environment）**再安装：
> ```bash
> python3 -m venv .venv
> source .venv/bin/activate
> pip install cowsay requests
> ```
> 在某些环境中，也可以使用 `python3 -m pip install cowsay` 确保安装到当前使用的 Python 3 解释器里。

安装完成后，编写 `say.py` 调用 `cowsay.cow()`：

```python
# 导入刚刚安装的第三方包 cowsay，以及内置模块 sys
import cowsay
import sys

# 仅当用户恰好传入 1 个参数时，让小牛开口打招呼
if len(sys.argv) == 2:
    cowsay.cow("hello, " + sys.argv[1])
```

在终端运行：

```bash
python3 say.py David
```

典型输出（不同版本 `cowsay` 的对话气泡边框样式可能略有差异）：

```text
  ____________
| hello, David |
  ============
            \
             \
               ^__^
               (oo)\_______
               (__)\       )\/\
                   ||----w |
                   ||     ||
```

如果把 `cowsay.cow(...)` 换成 `cowsay.trex(...)`，还能召唤一只霸王龙开口说话：

```python
import cowsay
import sys

if len(sys.argv) == 2:
    # 改用 cowsay 包提供的霸王龙（T-Rex）函数
    cowsay.trex("hello, " + sys.argv[1])
```

运行 `python3 say.py David`，终端就会打印出一只说着 `hello, David` 的 ASCII 霸王龙！通过这个轻松的例子，你可以清晰感受到第三方生态的威力：自己画一只字符画恐龙要写几十行字符串排版，而借助 PyPI 和 `pip`，只需要两行代码。

> [!WARNING]
> **新手高频踩坑与避坑指南**：
> 1. **致命的文件命名冲突（Module Shadowing）**：**绝对不要**把你自己的练习文件起名为 `random.py`、`sys.py`、`json.py`、`requests.py` 或 `cowsay.py`！因为 Python 执行 `import random` 时会**优先搜索当前目录**，结果把你自己写的 `random.py` 当成了标准库导入，进而抛出令人摸不着头脑的 `AttributeError: partially initialized module 'random' has no attribute 'choice'`。解决方法：把自己的文件改成 `my_random.py` 或 `generate.py`。
> 2. **把原地操作函数当成返回值赋给变量**：`cards = random.shuffle(cards)` 会把 `cards` 覆盖成 `None`！正确写法是单独占一行执行 `random.shuffle(cards)`。
> 3. **警惕 `pip` 拼写劫持（Typosquatting）**：PyPI 是开放平台，攻击者有时会上传与热门库仅差一个字母的恶意包（例如把 `requests` 拼错成 `reqeusts`）。安装第三方包前务必核对拼写，优先查阅官方主页或文档确认包名。

---

## 五、API 交互与 JSON 数据解析（`requests` + `json`）

第三方包不只是用来画小牛的，它们最大的价值在于让你的 Python 程序连上整个互联网与外部服务。在现代软件架构中，程序与外部服务器对话的通用桥梁就是 **API（Application Programming Interface，应用程序编程接口）**。

### 5.1 什么是 API？从 URL 请求到 JSON 响应

你可以把 Web API 理解成“专门给程序访问的网页”：
- 人类用浏览器打开网站，服务器返回给人看的漂亮 HTML 页面；
- Python 程序用 HTTP 客户端请求 API 网址，服务器返回给程序读的结构化纯文本数据——最常见的格式就是 **JSON（JavaScript Object Notation）**。

Python 中最著名的 HTTP 客户端第三方包叫 **`requests`**，几乎是每个 Python 工程师与安全研究员的必装工具。整个调用流程如下：

```mermaid
flowchart LR
    A["本地脚本 itunes.py"] -->|"1. requests.get(API网址)"| B["Apple iTunes API 服务器"]
    B -->|"2. 返回 HTTP 响应 (JSON文本)"| C["response.json() 自动解析"]
    C -->|"3. 转为 Python 字典与列表"| D["遍历 results 提取 trackName"]
```

### 5.2 用 `requests` 请求 Apple iTunes Search API（`itunes.py`）

先用 `pip` 安装 `requests`：

```bash
pip install requests
```

Apple 提供了一个公开免密钥的 iTunes 搜索 API，只要向如下 URL 发起 GET 请求，就能按关键字搜索歌曲：
`https://itunes.apple.com/search?entity=song&limit=1&term=weezer`

其中问号 `?` 后面是查询参数（Query Parameters），用 `&` 分隔：
- `entity=song`：只搜索歌曲；
- `limit=1`：最多返回 1 条结果；
- `term=weezer`：搜索关键字（例如美国乐队 Weezer）。

我们先写第 1 版 `itunes.py`，看看服务器返回的原始数据长什么样，并用 Python 内置的 **`json`** 标准库里的 `json.dumps(..., indent=2)` 把它格式化缩进打印出来：

```python
# 导入内置 json 模块（用于格式化/序列化 JSON）、第三方 requests 包、内置 sys 模块
import json
import requests
import sys

# 必须且只能传入 1 个搜索词（例如乐队名）
if len(sys.argv) != 2:
    sys.exit("Usage: python3 itunes.py <artist>")

# 向 iTunes Search API 发送 HTTP GET 请求，拼接命令行传入的搜索词
response = requests.get(
    "https://itunes.apple.com/search?entity=song&limit=1&term=" + sys.argv[1]
)

# response.json() 把服务器返回的 JSON 文本转成 Python 字典
# json.dumps(..., indent=2) 再将其格式化为缩进 2 空格的易读字符串打印出来
print(json.dumps(response.json(), indent=2))
```

联网运行：

```bash
python3 itunes.py weezer
```

典型终端输出（节选关键字段）：

```json
{
  "resultCount": 1,
  "results": [
    {
      "wrapperType": "track",
      "kind": "song",
      "artistId": 115234,
      "artistName": "Weezer",
      "trackName": "Say It Ain't So",
      "collectionName": "Weezer",
      "trackPrice": 1.29,
      "currency": "USD"
    }
  ]
}
```

如果不用 `json.dumps(..., indent=2)`，直接 `print(response.json())`，所有字段会挤成一整坨毫无缩进的单行文本，根本看不出层级！通过缩进视图，我们一眼就能看穿数据结构：
- 最外层是一个 **JSON 对象**（在 Python 里就是字典 `dict`），包含 `"resultCount"` 和 `"results"` 两个键；
- `"results"` 对应的值是一个 **JSON 数组**（在 Python 里就是列表 `list`）；
- 列表里的每一个元素又是一个字典，里面装着 `"artistName"`、`"trackName"` 等详细信息。

### 5.3 JSON 与 Python 数据类型映射速查

尽管 JSON 名字里带着 JavaScript，但它其实是完全独立于编程语言的通用数据格式。调用 `response.json()` 或 `json.loads()` 时，Python 会按如下规则自动完成类型转换：

| JSON 类型 | 示例 | 对应的 Python 类型 | Python 示例 |
| :--- | :--- | :--- | :--- |
| Object（对象） | `{"key": "val"}` | `dict`（字典） | `{"key": "val"}` |
| Array（数组） | `[1, 2, 3]` | `list`（列表） | `[1, 2, 3]` |
| String（字符串） | `"hello"` | `str`（字符串） | `"hello"` |
| Number（数字） | `42` / `3.14` | `int` / `float` | `42` / `3.14` |
| Boolean（布尔） | `true` / `false` | `bool` | `True` / `False` |
| Null（空值） | `null` | `NoneType` | `None` |

### 5.4 遍历提取 50 首歌曲名（完善 `itunes.py`）

看清数据结构后，我们就可以把 `limit=1` 改成 `limit=50`，不再打印整份 JSON，而是精准遍历 `o["results"]` 列表，把每一首歌曲的 `"trackName"` 优雅地打印出来：

```python
import requests
import sys

# 检查命令行参数个数
if len(sys.argv) != 2:
    sys.exit("Usage: python3 itunes.py <artist>")

# 请求最多 50 首匹配歌曲
response = requests.get(
    "https://itunes.apple.com/search?entity=song&limit=50&term=" + sys.argv[1]
)

# 将 JSON 响应反序列化为 Python 字典 o
o = response.json()

# 遍历字典中 "results" 键对应的列表，提取每首歌的 "trackName"
for result in o["results"]:
    print(result["trackName"])
```

运行测试：

```bash
python3 itunes.py weezer
```

典型输出（节选）：

```text
Say It Ain't So
Buddy Holly
Island In the Sun
Beverly Hills
Undone - The Sweater Song
...
```

> [!TIP]
> **逆向视角衔接**：`requests` + `json` 是安全分析与协议逆向中最常用的脚本组合之一：
> - **App / 游戏 / 协议逆向**：当你反编译完客户端的接口签名算法后，第一件事就是用 Python 的 `requests.get()` / `requests.post()` 构造带自定义 Header 和签名的 HTTP 请求，直接向目标 API 发包验证自己的逆向推导是否正确；
> - **恶意软件与威胁情报自动化**：用 `requests` 调用 VirusTotal、MalwareBazaar 等平台的 REST API，自动批量查询可疑样本的 SHA-256 哈希，再从返回的 JSON 里提取恶意家族标签；
> - **反编译工具联动**：Ghidra、IDA Python 或 Frida 脚本常将提取出的函数符号表、Hook 日志导出为 JSON，再用标准库 `json` 读进 Python 做进一步统计与筛查。

---

## 六、编写你自己的库（Making Your Own Libraries）与 `__name__ == "__main__"`

学完了如何使用标准库和第三方包，本课的压轴技能是：**把你自己写的通用函数做成模块（库），供其他脚本导入复用**。

### 6.1 封装第一个自定义模块：`sayings.py`

假设我们在多个项目里都要用到打招呼 `hello()` 和道别 `goodbye()` 函数。于是新建一个独立文件 `sayings.py`：

```python
# sayings.py（初版——包含一个隐藏的经典陷阱！）
def main():
    hello("world")
    goodbye("world")


def hello(name):
    print(f"hello, {name}")


def goodbye(name):
    print(f"goodbye, {name}")


# 为了方便单独测试 sayings.py，我们在末尾直接调用了 main()
main()
```

直接运行 `python3 sayings.py` 进行自测：

```text
hello, world
goodbye, world
```

看起来很完美？现在我们在**同一个文件夹**下新建另一个程序 `say.py`，只导入 `sayings` 里的 `hello` 函数：

```python
# say.py
import sys
# 从同目录的 sayings.py 中导入 hello 函数（注意不要写 .py 后缀！）
from sayings import hello

if len(sys.argv) == 2:
    hello(sys.argv[1])
```

运行 `python3 say.py David`，你会惊讶地看到以下输出：

```text
hello, world
goodbye, world
hello, David
```

**怎么回事？！** 我明明只导入了 `hello`，为什么 `sayings.py` 里的 `hello("world")` 和 `goodbye("world")` 也跟着跑了一遍？

原因在于 Python 导入模块的底层机制：**当你执行 `from sayings import hello` 时，Python 解释器会把 `sayings.py` 从第 1 行到最后一行完整执行一遍**，以此创建里面的函数对象。正因为末尾裸写了一行无条件执行的 `main()`，它也在被导入的瞬间顺带执行了！

### 6.2 终极解法：`if __name__ == "__main__":`

为了区分“这个文件是被用户直接运行的”还是“被别的文件当作库导入的”，Python 解释器在加载任何 `.py` 文件时，都会自动创建一个特殊的内置变量 **`__name__`**（前后各有两个下划线，英文常读作 *dunder name*，即 double underscore name）。

它的取值遵循一条铁律：

```text
情况 A：直接在终端运行 python3 sayings.py
  └──▶ Python 自动设置 __name__ = "__main__"
  └──▶ if __name__ == "__main__": 条件为 True ──▶ 执行 main() 自测代码！

情况 B：在 say.py 中执行 from sayings import hello
  └──▶ Python 自动设置 sayings 模块里的 __name__ = "sayings"
  └──▶ if __name__ == "__main__": 条件为 False ──▶ 跳过 main()，只加载函数定义！
```

现在用这条守卫语句修正 `sayings.py`：

```python
# sayings.py（规范可复用的自定义模块）
def main():
    # 仅在直接运行本文件时触发的本地演示/自测代码
    hello("world")
    goodbye("world")


def hello(name):
    # 对外提供的问候函数
    print(f"hello, {name}")


def goodbye(name):
    # 对外提供的道别函数
    print(f"goodbye, {name}")


# 经典守卫写法：只有直接执行 sayings.py 时才调用 main()
if __name__ == "__main__":
    main()
```

再次分别测试两个文件：

```bash
# 1. 直接运行库文件本身：__name__ == "__main__"，触发 main() 自测
python3 sayings.py
```

终端输出：

```text
hello, world
goodbye, world
```

再运行调用方脚本 `say.py`：

```bash
# 2. 运行调用方脚本：sayings 的 __name__ == "sayings"，跳过 main()
python3 say.py David
```

终端输出：

```text
hello, David
```

对比前后的输出可以清楚看到：现在单独跑 `sayings.py` 可以正常自测，而被 `say.py` 导入时输出完全干净，彻底杜绝了副作用！

从这一课开始，请把 `if __name__ == "__main__":` 刻进肌肉记忆。你在之后几乎所有专业 Python 项目、自动化漏洞脚本以及下一课 **Lecture 5 - Unit Tests（单元测试）** 中导入待测函数时，都离不开这行守卫代码。

### 6.3 本课知识闭环小结（Summing Up）

回看整节 CS50P Lecture 4，我们完成了从“写单文件小脚本”到“融入 Python 完整软件生态”的关键跨越：
1. 用 `import` 与 `from ... import ...` 复用 Python 内置标准库（`random`、`statistics`、`sys`、`json`）；
2. 用 `sys.argv` + `sys.exit()` + 切片 `sys.argv[1:]` 写出像专业 Linux 工具一样接收命令行参数的程序；
3. 用 `pip` 从 PyPI 引入第三方包（`cowsay`、`requests`），并通过 HTTP API 与 JSON 让程序和互联网世界对话；
4. 用自定义 `.py` 模块 + `if __name__ == "__main__":` 把自己的代码变成可复用的工具库。

---

## 课后动手小练习

请务必亲自在终端编写并运行测试，再展开核对参考答案与解析。

### 练习 1：命令行成绩统计工具（整合 `sys.argv`、切片、`sys.exit` 与 `statistics`）

编写一个程序 `stats_cli.py`，允许用户通过命令行一次性传入任意多个数字（例如 `python3 stats_cli.py 85 90 100 95`），完成以下功能：
1. 若未传入任何数字（`len(sys.argv) < 2`），使用 `sys.exit()` 打印用法提示并退出；
2. 利用切片跳过脚本名，将所有参数转为 `float`；若其中包含非数字字符（如 `abc`），捕获 `ValueError` 并使用 `sys.exit()` 给出明确报错；
3. 使用 `statistics` 标准库计算并输出这组数字的**平均值（`mean`）**和**中位数（`median`）**，保留 2 位小数。

<details>
<summary>点击查看参考答案与解析</summary>

```python
import statistics
import sys


def main():
    # 1. 卫语句检查：至少需要传入 1 个数值参数
    if len(sys.argv) < 2:
        sys.exit("Usage: python3 stats_cli.py <num1> [num2 ...]")

    numbers = []
    # 2. 使用切片 sys.argv[1:] 跳过索引 0 的脚本名
    for arg in sys.argv[1:]:
        try:
            # 命令行参数默认都是字符串，必须显式转为浮点数
            numbers.append(float(arg))
        except ValueError:
            sys.exit(f"Invalid number: {arg}")

    # 3. 调用 statistics 标准库函数计算统计指标
    avg_val = statistics.mean(numbers)
    med_val = statistics.median(numbers)

    print(f"Count : {len(numbers)}")
    print(f"Mean  : {avg_val:.2f}")
    print(f"Median: {med_val:.2f}")


if __name__ == "__main__":
    main()
```

**运行示例**：
```bash
python3 stats_cli.py 85 90 100 95
# 输出：
# Count : 4
# Mean  : 92.50
# Median: 92.50

python3 stats_cli.py 85 oops
# 输出：Invalid number: oops（且退出状态码为 1）
```

**要点解析**：这道题把第 3 讲的 `try`/`except ValueError` 与本讲的 `sys.argv`、切片、`sys.exit()` 和 `statistics` 融为一体，是编写 CLI 命令行工具的标准模板。

</details>

### 练习 2：编写逆向工具模块 `hextools.py`（自定义库 + `if __name__ == "__main__"`）

在逆向分析和 CTF 中，**单字节异或（XOR）**是最常见的简单混淆/加密手段（特点：对明文异或一次密钥得到密文，对密文再异或同一密钥就还原明文）。请你编写两个文件：
1. 自定义库 `hextools.py`，提供两个函数：
   - `xor_bytes(data, key)`：接收一个 `bytes` 对象和一个整数密钥 `key`（`0`–`255`），逐字节做异或运算（`b ^ key`），返回新的 `bytes` 对象；
   - `to_hex(data)`：接收 `bytes` 对象，返回用空格分隔的大写十六进制字符串（如 `b"AB"` 转为 `"41 42"`）。
   - 在 `hextools.py` 中写一个 `main()` 自测函数，并用 `if __name__ == "__main__":` 保护它。
2. 调用脚本 `xor_cli.py`，导入 `hextools` 中的两个函数，接收命令行传入的一段明文与十进制密钥（如 `python3 xor_cli.py hello 42`），打印加密后的十六进制字节和再次异或还原的文本，确认运行时**不会**触发 `hextools.py` 的自测输出。

<details>
<summary>点击查看参考答案与解析</summary>

文件 1：`hextools.py`

```python
def main():
    # 自测代码：仅在直接运行 python3 hextools.py 时执行
    sample = b"CS50P"
    enc = xor_bytes(sample, 0x2A)
    print("[Self-Test] Hex:", to_hex(enc))
    print("[Self-Test] Dec:", xor_bytes(enc, 0x2A).decode("utf-8"))


def xor_bytes(data, key):
    # 对 bytes 中每个字节与整数 key 做按位异或（^），并确保结果在 0..255 内
    return bytes(b ^ (key & 0xFF) for b in data)


def to_hex(data):
    # 将每个字节格式化为 2 位大写十六进制并用空格拼接
    return " ".join(f"{b:02X}" for b in data)


# 必须加守卫，防止被其他脚本 import 时误跑自测代码
if __name__ == "__main__":
    main()
```

文件 2：`xor_cli.py`

```python
import sys
# 从同目录的自定义模块 hextools 导入需要的函数
from hextools import xor_bytes, to_hex


def main():
    if len(sys.argv) != 3:
        sys.exit("Usage: python3 xor_cli.py <text> <key_int>")

    text = sys.argv[1]
    try:
        key = int(sys.argv[2])
    except ValueError:
        sys.exit("Key must be an integer (0-255)")
    if not 0 <= key <= 255:
        sys.exit("Key must be an integer (0-255)")

    # 将字符串按 UTF-8 编码为字节序列后进行异或加密
    raw = text.encode("utf-8")
    encrypted = xor_bytes(raw, key)
    # 再次使用相同密钥异或，验证可无损还原
    decrypted = xor_bytes(encrypted, key).decode("utf-8")

    print("Encrypted Hex:", to_hex(encrypted))
    print("Decrypted Txt:", decrypted)


if __name__ == "__main__":
    main()
```

**运行验证**：
```bash
python3 xor_cli.py hello 42
# 输出：
# Encrypted Hex: 42 4F 46 46 45
# Decrypted Txt: hello
```

**要点解析**：将常用的十六进制转换、异或解码抽离成独立模块后，你在做几十道逆向题时就可以直接 `from hextools import xor_bytes`，不必每次重敲，这正是“Making Your Own Libraries”的核心工程价值。

</details>

### 练习 3：逆向热身——离线 JSON 符号表筛查器（`json` + 命令行过滤）

假设你用反编译脚本从某可疑二进制文件里导出了一份 JSON 格式的函数清单（数据结构和本课的 iTunes API 返回非常相似）。请补全下面的 `scan_symbols.py`，实现：
1. 通过 `json.loads()` 解析给定的 JSON 字符串；
2. 从命令行接收一个可选的最小函数体积阈值（例如 `python3 scan_symbols.py 100`；若不传参数，默认阈值为 `0`）；
3. 筛选出所有满足 `suspicious == True` **且** `size >= 阈值` 的函数，最后用 `json.dumps(..., indent=2)` 漂亮地打印筛选结果。

```python
import json
import sys

SAMPLE_JSON = """
{
  "binary": "crackme.elf",
  "functionCount": 4,
  "functions": [
    {"name": "main", "address": "0x401130", "size": 96, "suspicious": false},
    {"name": "decrypt_flag", "address": "0x401200", "size": 240, "suspicious": true},
    {"name": "anti_debug_ptrace", "address": "0x401350", "size": 64, "suspicious": true},
    {"name": "check_license", "address": "0x401400", "size": 180, "suspicious": true}
  ]
}
"""
```

<details>
<summary>点击查看参考答案与解析</summary>

```python
import json
import sys

SAMPLE_JSON = """
{
  "binary": "crackme.elf",
  "functionCount": 4,
  "functions": [
    {"name": "main", "address": "0x401130", "size": 96, "suspicious": false},
    {"name": "decrypt_flag", "address": "0x401200", "size": 240, "suspicious": true},
    {"name": "anti_debug_ptrace", "address": "0x401350", "size": 64, "suspicious": true},
    {"name": "check_license", "address": "0x401400", "size": 180, "suspicious": true}
  ]
}
"""


def main():
    # 处理可选命令行参数：允许 0 个或 1 个用户参数
    if len(sys.argv) > 2:
        sys.exit("Usage: python3 scan_symbols.py [min_size]")

    min_size = 0
    if len(sys.argv) == 2:
        try:
            min_size = int(sys.argv[1])
        except ValueError:
            sys.exit("min_size must be an integer")

    # 1. 将 JSON 文本反序列化为 Python 字典（类似 response.json()）
    data = json.loads(SAMPLE_JSON)

    # 2. 遍历嵌套的 "functions" 列表，按条件筛选目标函数
    matched = []
    for func in data["functions"]:
        if func["suspicious"] and func["size"] >= min_size:
            matched.append(func)

    # 3. 使用 json.dumps(..., indent=2) 以人类可读的缩进格式输出结果
    print(f"Binary: {data['binary']} (matched {len(matched)} functions)")
    print(json.dumps(matched, indent=2))


if __name__ == "__main__":
    main()
```

**运行示例**：
```bash
python3 scan_symbols.py 100
```
输出：
```text
Binary: crackme.elf (matched 2 functions)
[
  {
    "name": "decrypt_flag",
    "address": "0x401200",
    "size": 240,
    "suspicious": true
  },
  {
    "name": "check_license",
    "address": "0x401400",
    "size": 180,
    "suspicious": true
  }
]
```

**要点解析**：`json.loads()`（load string）负责把 JSON 字符串读成 Python 字典/列表，`json.dumps()`（dump string）负责把 Python 对象转回 JSON 字符串——记住字母 `s` 代表 `string`。把本课在 iTunes API 上学到的嵌套 JSON 解析能力迁移到二进制符号表处理，就是完全相同的编程套路！

</details>

<!-- NEXT_STEP_NAV_START -->
---

> ⬅️ 上一课：[Exceptions（异常处理）](./05-cs50p-lecture-3-exceptions.md) ｜ 📖 [本课目录](./README.md) ｜ ➡️ 下一课：[Unit Tests（单元测试）](./07-cs50p-lecture-5-unit-tests.md)
