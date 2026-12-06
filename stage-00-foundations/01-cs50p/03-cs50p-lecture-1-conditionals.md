# CS50P - Lecture 1 - Conditionals（条件语句）

> 📍 **当前位置**：[首页](../../README.md) › [🧭 通关向导](../../LEARNING-PATH.md) › [阶段 0](../README.md) › [0.1 Python 基础（CS50P）](./README.md) › 第 3 / 11 课

> | 项目 | 内容 |
> | :--- | :--- |
> | **所属阶段** | [阶段 0：通用打底——Python、计算机通识与 Linux](../README.md) |
> | **所属课程** | [0.1 Python 基础 — Harvard CS50P](./README.md)（第 3 / 11 课） |
> | **原视频** | [CS50P - Lecture 1 - Conditionals（56:08）](https://www.youtube.com/watch?v=_b6NgY_pMdw&list=PLhQjrBD2T3817j24-GogXmWqO5Q5vYy0V&index=3) |
> | **官方参考资料** | [CS50P Lecture 1 Notes](https://cs50.harvard.edu/python/2022/notes/1/) ｜ [Problem Set 1](https://cs50.harvard.edu/python/2022/psets/1/) |
> | **前置知识** | 已掌握 [Lecture 0：函数与变量](./02-cs50p-lecture-0-functions-variables.md)（`input()`、`print()`、`int()`、`str` 方法与 `def` 自定义函数），建议安装 Python 3.10+ |
> | **资料溯源** | 基于 Harvard CS50P Lecture 1 官方讲义、课堂示例（`compare.py`、`grade.py`、`parity.py`、`house.py`）与 Problem Set 1 整理编写 |

---

## 本节学习目标

学完这一课，你将能够：

1. 熟练运用 Python 的六大**比较运算符（Comparison Operators）**，理解**布尔值（`bool`：`True` / `False`）**如何驱动条件分支。
2. 掌握 **`if` / `elif` / `else`** 的控制流差异，能够从冗余的多重 `if` 逐步重构出高效、互斥的条件逻辑。
3. 正确组合 **`or`**、**`and`** 与 Python 特色的**链式比较（Chained Comparisons）**，避免常见逻辑漏洞。
4. 掌握**取模运算符 `%`（Modulo）**，学会编写返回布尔值的自定义函数，并用 **Pythonic**（符合 Python 惯用法）的简洁写法重构代码。
5. 使用 Python 3.10+ 引入的 **`match` / `case`** 模式匹配语法（含 `|` 多值合并与 `case _:` 兜底分支）处理清晰的多路分支。

---

## 核心英文术语对照表

> [!NOTE]
> 在后续阅读反编译伪代码（Ghidra / IDA）和调试器输出时，“控制流”“布尔判断”“取模”“模式匹配”几乎每分钟都会出现。建议直接记住这些英文原词。

| 英文术语 | 中文含义 | 本课核心理解 |
| :--- | :--- | :--- |
| **Conditional** | 条件语句 | 让程序根据条件真假选择不同执行路径的语法结构（如 `if`、`match`） |
| **Comparison Operator** | 比较运算符 | 比较左右两个值关系并返回布尔值的符号：`>`、`>=`、`<`、`<=`、`==`、`!=` |
| **Boolean (`bool`)** | 布尔类型 | 仅包含 `True`（真）与 `False`（假）两种逻辑状态的基础数据类型 |
| **Control Flow** | 控制流 | 程序从上到下执行时，在各个判断岔路口所走的实际路径顺序 |
| **Indentation** | 缩进 | Python 用来划分代码块的机制（标准为 4 个空格），决定哪些语句归属某个条件分支 |
| **Mutually Exclusive** | 互斥的 | 多个条件最多只有一个成立，适合用 `if / elif / else` 串联而非独立 `if` |
| **Logical Operator** | 逻辑运算符 | 连接或翻转布尔条件的关键词：`and`（且）、`or`（或）、`not`（非） |
| **Short-circuit Evaluation** | 短路求值 | 在 `and` / `or` 表达式中，若左侧已能决定最终真假，则跳过右侧不再求值 |
| **Chained Comparison** | 链式比较 | Python 特有的数学区间写法，如 `90 <= score <= 100`，等价于 `and` 连接 |
| **Modulo (`%`)** | 取模 / 求余 | 计算两数相除后的余数，常用于奇偶判断、循环索引与地址对齐校验 |
| **Parity** | 奇偶性 | 整数是偶数（Even，余数为 0）还是奇数（Odd，余数为 1）的属性 |
| **Pythonic** | 符合 Python 风格的 | 既简洁优雅、又充分利用 Python 语言特性且高度可读的代码风格 |
| **Pattern Matching** | 模式匹配 | Python 3.10+ 的 `match / case` 结构，用于将值与多组模式逐一比对 |
| **Wildcard (`_`)** | 通配符 | 在 `match` 中写成 `case _:`，表示匹配任何未被前面分支捕获的剩余情况 |

---

## 一、条件语句与比较运算符（Conditionals & Operators）

在上一课（Lecture 0）中，我们写出的所有程序都是**一条路走到黑**的直线结构：第一行跑完跑第二行，没有任何“做决定”的能力。

而现实世界的程序——无论是判断登录密码是否正确、决定软件是否过期，还是反汇编时看到的各种跳转检查——核心都在于**条件语句（Conditionals）**。你可以把它想象成站在一条岔路口：程序根据当前满足的条件，决定走左边那条路，还是走右边那条路。

### 1.1 六大比较运算符

Python 内置了六个比较运算符，用来向计算机提出“数学是非题”。它们会把左边的值与右边的值进行比较，然后得出一个**布尔值（`bool`）**：要么是 `True`（真），要么是 `False`（假）。注意首字母必须大写！

| 运算符 | 英文读法 | 中文含义 | 示例 | 求值结果 |
| :---: | :--- | :--- | :--- | :---: |
| `>` | greater than | 大于 | `5 > 3` | `True` |
| `>=` | greater than or equal to | 大于等于 | `5 >= 5` | `True` |
| `<` | less than | 小于 | `5 < 3` | `False` |
| `<=` | less than or equal to | 小于等于 | `4 <= 3` | `False` |
| `==` | equals | 等于（**双等号**） | `5 == 5` | `True` |
| `!=` | not equal to | 不等于 | `5 != 3` | `True` |

请特别注意 **`=` 与 `==` 的本质区别**：
- **单等号 `=`** 是**赋值（Assignment）**：把右边的值存进左边的变量里，例如 `x = 10`。
- **双等号 `==`** 是**比较（Comparison）**：询问左右两边是否相等，返回 `True` 或 `False`，例如 `x == 10`。

### 1.2 第一个条件程序：`compare.py`

在终端中新建文件 `compare.py`（在 CS50 环境中输入 `code compare.py`，本地用你习惯的编辑器即可），输入以下代码：

```python
# compare.py（版本 1：单个 if 判断）
# 提示用户输入两个整数，并用 int() 将 input() 返回的字符串转换为整数类型
x = int(input("What's x? "))
y = int(input("What's y? "))

# 如果 x < y 求值结果为 True，就执行下方缩进 4 个空格的代码块
if x < y:
    print("x is less than y")
```

在终端运行它，分别尝试两组输入：

```bash
python3 compare.py
```

典型输出：

```text
# 测试 1：满足条件 x < y
What's x? 1
What's y? 2
x is less than y

# 测试 2：不满足条件，if 下方的缩进块被跳过，程序安静结束
What's x? 2
What's y? 1
```

观察这里的两个语法铁律：
1. `if` 条件的末尾必须有一个英文冒号 `:`，表示“接下来是条件成立后要执行的代码块”；
2. 属于该分支的语句必须统一向右**缩进 4 个空格**。当代码退回顶格时，意味着 `if` 代码块结束。

---

## 二、控制流演进：从多个 `if` 到 `elif` 与 `else`（Control Flow）

单个 `if` 只能处理“小于”这一种情况。为了让程序能完整回答 `x` 与 `y` 的大小关系，CS50P 带着我们一步步对 `compare.py` 做了三次极具启发性的重构。

### 2.1 版本 2：连续写三个独立的 `if`

新手最直觉的写法，就是把三种情况依次各写一个 `if`：

```python
# compare.py（版本 2：三个独立的 if 语句）
x = int(input("What's x? "))
y = int(input("What's y? "))

# 第 1 个判断：检查 x 是否小于 y
if x < y:
    print("x is less than y")

# 第 2 个判断：无论第 1 个是否成立，都会再次检查 x 是否大于 y
if x > y:
    print("x is greater than y")

# 第 3 个判断：无论前两个是否成立，依然会检查 x 是否等于 y
if x == y:
    print("x is equal to y")
```

这段代码**结果完全正确**，但设计上有明显的浪费：假如用户输入 `x = 1, y = 2`，第一句 `if x < y:` 已经为 `True` 并打印了结果；按数学常识，一个数既然小于 `y`，就**绝不可能**同时大于或等于 `y`。但因为后面是两个独立的 `if`，Python 解释器还是会老老实实把 `x > y` 和 `x == y` 各算一遍！

### 2.2 版本 3：引入 `elif`，建立互斥分支

在 Python 中，`elif` 是 **else if**（“否则如果”）的缩写。用它串联起来的分支是**互斥的（Mutually Exclusive）**——只要上面的某一个条件为 `True`，后续所有的 `elif` 都会被直接跳过：

```python
# compare.py（版本 3：使用 elif 消除多余判断）
x = int(input("What's x? "))
y = int(input("What's y? "))

# 首先检查 x < y；一旦成立，打印后直接跳过下面的两个 elif
if x < y:
    print("x is less than y")
# 只有当 x < y 为 False 时，才会检查 x > y
elif x > y:
    print("x is greater than y")
# 只有当前两个条件都为 False 时，才会检查 x == y
elif x == y:
    print("x is equal to y")
```

在个人电脑上运行一次，你可能完全感受不到少了 2 次比较带来的速度提升；但正如 CS50P 讲师 David Malan 所强调的：如果这段逻辑部署在每天处理数十亿次请求的服务器上，或者放进每秒执行几百万次循环的加密破解脚本里，无谓的条件判断就会累积成实实在在的性能开销。

### 2.3 版本 4：用 `else` 兜底，省去最后一次判断

再往深想一层：既然 `x` 既不小于 `y`，也不大于 `y`，那从逻辑上讲 `x` **必然**等于 `y`！最后那句 `elif x == y:` 其实完全没必要再问计算机一次。我们可以用 **`else:`** 来承接所有前面条件都不满足的“剩余兜底情况”：

```python
# compare.py（版本 4：最终版 if / elif / else）
x = int(input("What's x? "))
y = int(input("What's y? "))

if x < y:
    print("x is less than y")
elif x > y:
    print("x is greater than y")
else:
    # 无需任何条件表达式：只要走到这里，必然满足 x == y
    print("x is equal to y")
```

运行验证三种边界情况：

```bash
python3 compare.py
```

```text
What's x? 1
What's y? 2
x is less than y

What's x? 2
What's y? 1
x is greater than y

What's x? 2
What's y? 2
x is equal to y
```

### 2.4 可视化对比：独立 `if` 与 `if / elif / else` 的控制流差异

程序执行时的判断走向被称为**控制流（Control Flow）**。对比下面两张流程图，你能一眼看出为什么 `if / elif / else` 的路径更干脆利落：

**三个独立 `if`（版本 2）——即使第一个成立，依然要穿过后续所有菱形判断框：**

```mermaid
flowchart TD
    A(["开始: 读取整数 x 和 y"]) --> B{"x < y ?"}
    B -->|True| C["输出: x is less than y"]
    C --> D{"x > y ?"}
    B -->|False| D
    D -->|True| E["输出: x is greater than y"]
    E --> F{"x == y ?"}
    D -->|False| F
    F -->|True| G["输出: x is equal to y"]
    G --> H(["结束"])
    F -->|False| H
```

**优化后的 `if / elif / else`（版本 4）——最多只需 2 次判断，命中即直达终点：**

```mermaid
flowchart TD
    A(["开始: 读取整数 x 和 y"]) --> B{"x < y ?"}
    B -->|True| C["输出: x is less than y"]
    B -->|False| D{"x > y ?"}
    D -->|True| E["输出: x is greater than y"]
    D -->|False| F["输出: x is equal to y"]
    C --> G(["结束"])
    E --> G
    F --> G
```

> [!TIP]
> **逆向视角衔接（控制流图 CFG 与条件跳转）**：你刚刚看到的这两张 Mermaid 流程图，就是二进制逆向分析里最核心的视图——**控制流图（CFG, Control Flow Graph）**！当你将来打开 IDA Pro、Ghidra 或 Binary Ninja 查看一个未知程序时，软件会把机器码自动还原成类似的方块和连线（绿线通常代表条件跳转生效，红线代表未跳转、继续顺序执行；注意当编译器生成反向跳转指令如 `jge` 时，绿/红线对应的分支可能与源码 `if` 的真假直觉相反）。
>
> 在 C/C++ 等编译型语言生成的底层 x86-64 汇编中，与 `if x < y:` 等价的条件判断通常会对应两条核心指令（而 Python 代码则是先编译为字节码，再交由解释器执行）：先用 `cmp`（Compare）比较两个寄存器，再用 `jl`（Jump if Less，小于则跳转）或 `jge`（Jump if Greater or Equal，大于等于则跳转）决定跳去哪一段代码。很多新手入门的第一道 CrackMe（逆向破解题），本质上就是找到检查密码的条件分支，把 `je`（相等跳转）直接改写（Patch）成 `jne`（不等跳转），从而翻转整个 `if / else` 逻辑！

---

## 三、复合逻辑：`or`、`and` 与区间判定的三层重构

现实中的条件往往不只问一个问题，而是需要把多个条件组合起来。Python 用最贴近英文自然语言的关键词 **`or`**（或）、**`and`**（且）和 **`not`**（非）来实现逻辑组合。

### 3.1 逻辑或 `or`：化繁为简的思路

假设现在需求变了：我们**不关心** `x` 到底是大于还是小于 `y`，只想知道它们**是否相等**。用 `or` 可以这样合并条件：

```python
# compare.py（使用 or 判断是否不等）
x = int(input("What's x? "))
y = int(input("What's y? "))

# 只要 "x < y" 或 "x > y" 中至少有一个为 True，整体就为 True
if x < y or x > y:
    print("x is not equal to y")
else:
    print("x is equal to y")
```

停下来审视一下这行代码：`if x < y or x > y:` 问了两次比较运算。但“小于或者大于”在数学上不就是“**不等于**”吗？于是我们可以彻底去掉 `or`，只问计算机一个问题：

```python
# compare.py（最简版：直接用 != 或 ==）
x = int(input("What's x? "))
y = int(input("What's y? "))

# 写法 1：使用不等于运算符 !=
if x != y:
    print("x is not equal to y")
else:
    print("x is equal to y")
```

或者正向表达，可读性往往更好（人脑理解肯定句比否定句更快）：

```python
# compare.py（正向表达：使用 ==）
x = int(input("What's x? "))
y = int(input("What's y? "))

if x == y:
    print("x is equal to y")
else:
    print("x is not equal to y")
```

### 3.2 逻辑与 `and`：`grade.py` 成绩分级的三步精炼

接下来我们新建 `grade.py`，需求是根据输入的百分制分数输出对应等级（90–100 为 A，80–89 为 B，70–79 为 C，60–69 为 D，60 以下为 F）。

**版本 1：用 `and` 显式写出上下界**

只有当 `and` 左右两侧的条件**同时为 `True`** 时，整个条件才成立：

```python
# grade.py（版本 1：使用 and 限定区间上下界）
score = int(input("Score: "))

if score >= 90 and score <= 100:
    print("Grade: A")
elif score >= 80 and score < 90:
    print("Grade: B")
elif score >= 70 and score < 80:
    print("Grade: C")
elif score >= 60 and score < 70:
    print("Grade: D")
else:
    print("Grade: F")
```

**版本 2：Python 特色——链式比较（Chained Comparisons）**

C、Java 等传统语言必须写 `score >= 90 && score <= 100`，但 Python 允许你像写中学数学不等式一样把比较运算符连起来写，变量 `score` 只出现一次，清晰得多：

```python
# grade.py（版本 2：利用 Python 链式比较，直观且减少重复变量名）
score = int(input("Score: "))

if 90 <= score <= 100:
    print("Grade: A")
elif 80 <= score < 90:
    print("Grade: B")
elif 70 <= score < 80:
    print("Grade: C")
elif 60 <= score < 70:
    print("Grade: D")
else:
    print("Grade: F")
```

**版本 3：善用 `elif` 的互斥性，把判断量直接砍半**

假设输入分数不超过 100 分，再仔细想一想控制流顺序：如果程序走到了第 2 个分支 `elif`，说明什么？说明 `score >= 90` **已经失败**了，也就是说 `score` 必然 `< 90`！既然必然小于 90，我们完全不需要在 `elif` 里再重复检查 `< 90`！依此类推，整个程序可以精简到极致：

```python
# grade.py（版本 3：利用 elif 自上而下的排除特性，每个分支只做一次比较）
score = int(input("Score: "))

if score >= 90:
    print("Grade: A")
elif score >= 80:
    # 能走到这里，隐含前提一定是 score < 90
    print("Grade: B")
elif score >= 70:
    # 能走到这里，隐含前提一定是 score < 80
    print("Grade: C")
elif score >= 60:
    # 能走到这里，隐含前提一定是 score < 70
    print("Grade: D")
else:
    # 其余所有 score < 60 的情况
    print("Grade: F")
```

终端运行测试：

```bash
python3 grade.py
```

```text
Score: 95
Grade: A

Score: 80
Grade: B

Score: 59
Grade: F
```

### 3.3 布尔真值表与短路求值

为了彻底吃透 `and`、`or`、`not`，请把下面这张布尔逻辑真值表印在脑海里：

```text
  A       B      │  A and B  │  A or B  │  not A
  ───────────────┼───────────┼──────────┼────────
  True    True   │   True    │   True   │  False
  True    False  │   False   │   True   │  False
  False   True   │   False   │   True   │  True
  False   False  │   False   │   False  │  True
```

同时，Python 执行逻辑运算遵循**短路求值（Short-circuit Evaluation）**：
- 计算 `A and B` 时，如果 `A` 已经是 `False`，整个结果注定为 `False`，Python 会**直接跳过 `B`** 不再求值；
- 计算 `A or B` 时，如果 `A` 已经是 `True`，整个结果注定为 `True`，Python 同样会**直接跳过 `B`**。

> [!WARNING]
> **常见坑点与避坑指南（一）**
>
> 1. **在 `grade.py` 版本 3 中把 `elif` 错写成独立 `if`**：如果你写成连续四个 `if score >= 90:`、`if score >= 80:`、`if score >= 70:`、`if score >= 60:`，当用户输入 `95` 时，四个条件**全部为真**，终端会一次性输出 `Grade: A`、`Grade: B`、`Grade: C`、`Grade: D` 四行！这就是忘记互斥关系的经典逻辑 Bug。
> 2. **把 `==` 误写成 `=`**：如果你写成 `if x = y:`，Python 会直接报 `SyntaxError: invalid syntax. Maybe you meant '==' or ':=' instead of '='?`（还好 Python 禁止在 `if` 里直接用单等号赋值，帮你挡掉了 C 语言里最臭名昭著的静默 Bug 之一！）。
> 3. **缩进不一致或漏冒号**：忘记行尾 `:` 会报 `SyntaxError`；在同一个代码块中混用 Tab 键和空格缩进会报 `IndentationError` / `TabError`，强烈建议编辑器统一设置为 **4 个空格**。

---

## 四、取模运算（Modulo `%`）、自定义布尔函数与“Pythonic”写法

在编程中，我们经常需要判断一个数是奇数还是偶数，也就是判断它的**奇偶性（Parity）**。CS50P 用经典的 `parity.py` 引入了三个关键概念：取模运算符 `%`、自定义布尔函数，以及什么才算真正的 **Pythonic** 代码。

### 4.1 什么是取模运算符 `%`？

在 Lecture 0 我们见过加减乘除（`+`、`-`、`*`、`/`），而百分号 **`%`** 在编程语言里不代表“百分比”，它代表**取模（Modulo）**——也就是小学学过的**带余除法中的“余数”**：

- `4 % 2` 的结果是 `0`（4 除以 2 商 2 余 **0** → 能整除，是偶数）
- `5 % 2` 的结果是 `1`（5 除以 2 商 2 余 **1** → 不能整除，是奇数）
- `10 % 3` 的结果是 `1`（10 除以 3 商 3 余 **1**）
- `16 % 16` 的结果是 `0`（16 是 16 的整数倍）

据此，我们立刻可以写出第一版 `parity.py`：

```python
# parity.py（版本 1：基础取模判断奇偶）
x = int(input("What's x? "))

# 如果 x 除以 2 的余数等于 0，则为偶数（Even），否则为奇数（Odd）
if x % 2 == 0:
    print("Even")
else:
    print("Odd")
```

终端运行效果：

```bash
python3 parity.py
```

```text
What's x? 4
Even

What's x? 5
Odd
```

### 4.2 封装自己的奇偶判定函数 `is_even(n)`

结合上一课学到的 `def` 与 `main()` 惯例，我们可以把“判断一个数是不是偶数”抽象成独立函数 `is_even(n)`，让它返回布尔值 `True` 或 `False`：

```python
# parity.py（版本 2：自定义返回 bool 的函数）
def main():
    x = int(input("What's x? "))
    # is_even(x) 返回 True 或 False，可直接放进 if 后面，无需写成 if is_even(x) == True:
    if is_even(x):
        print("Even")
    else:
        print("Odd")


def is_even(n):
    # 若余数为 0，显式返回布尔值 True
    if n % 2 == 0:
        return True
    # 否则返回布尔值 False
    else:
        return False


main()
```

注意一个小细节：按照 Python 命名规范，返回布尔值的函数通常以 `is_`、`has_`、`can_` 开头（如 `is_even`），这样写成 `if is_even(x):` 时，读起来就像一句流畅的英文：“如果 x 是偶数”。

### 4.3 什么是 “Pythonic”？三步提炼 `is_even(n)`

上面的 `is_even(n)` 用了 4 行代码，逻辑毫无问题，但在 Python 社区里，老手会追求更 **Pythonic**（符合 Python 语言哲学与习惯、既简洁又清晰）的写法。

**第一步提炼：单行条件表达式（Ternary Conditional Expression）**

Python 允许把简单的二选一 `if / else` 写成一行英文语序的表达式：`<为真时的值> if <条件> else <为假时的值>`：

```python
def is_even(n):
    # 条件成立返回 True，否则返回 False
    return True if n % 2 == 0 else False
```

**第二步提炼（终极 Pythonic）：直接返回布尔表达式本身！**

再仔细看上面那一行：`n % 2 == 0` 自己本身求值出来是什么？**它本身就已经是一个布尔值（`True` 或 `False`）了！** 写成“如果它为 `True` 就返回 `True`，如果它为 `False` 就返回 `False`”，就像在问“今天下雨了吗？如果下雨了就回答‘是’，如果没下雨就回答‘否’”一样多此一举！

因此，最地道、最优雅的写法只有简短的一行：

```python
# parity.py（版本 3：终极 Pythonic 写法）
def main():
    x = int(input("What's x? "))
    if is_even(x):
        print("Even")
    else:
        print("Odd")


def is_even(n):
    # 比较运算 n % 2 == 0 的结果本身就是 True 或 False，直接 return 即可
    return n % 2 == 0


main()
```

> [!TIP]
> **逆向视角衔接（取模 `%` 是 CTF 与逆向脚本的万金油）**：不要以为 `%` 只能用来判断奇偶！在未来的逆向分析与 Python 写解密脚本时，你会极其高频地用到取模运算：
> 1. **内存与栈对齐检查**：x86-64 架构的函数调用规范要求栈指针 `RSP` 在调用前必须 16 字节对齐，校验逻辑就是 `rsp % 16 == 0`；
> 2. **循环密钥异或（Repeating-Key XOR）解密**：恶意软件或 CTF 题目常用短密钥（例如 4 字节密钥）循环加密长密文，解密脚本里的核心索引写法正是 `key[i % len(key)]`——靠 `%` 让下标在 `0, 1, 2, 3, 0, 1, 2, 3...` 之间循环回绕；
> 3. **凯撒密码与校验和**：字母表回绕 `(pos + shift) % 26`、自定义校验字节 `total % 256`。

---

## 五、多分支利器：`match` 模式匹配（Python 3.10+）

当你面对的需求不是比较大小区间，而是**把同一个变量与许多离散的固定值逐一比对**时，一长串 `if / elif / elif / ...` 会显得很啰嗦。CS50P 用哈利·波特霍格沃茨分院程序 `house.py` 来引出 Python 3.10 新增的现代语法——**`match`**。

### 5.1 从冗长的 `if / elif` 到 `or` 合并

先看最原始的 `house.py`：输入人名，判断属于哪个学院。

```python
# house.py（版本 1：连续重复写 name == ...）
name = input("What's your name? ")

if name == "Harry":
    print("Gryffindor")
elif name == "Hermione":
    print("Gryffindor")
elif name == "Ron":
    print("Gryffindor")
elif name == "Draco":
    print("Slytherin")
else:
    print("Who?")
```

前三个角色都属于 `Gryffindor`，于是我们可以用 `or` 合并它们：

```python
# house.py（版本 2：使用 or 合并相同输出分支）
name = input("What's your name? ")

if name == "Harry" or name == "Hermione" or name == "Ron":
    print("Gryffindor")
elif name == "Draco":
    print("Slytherin")
else:
    print("Who?")
```

> [!WARNING]
> **常见坑点与避坑指南（二）——全网零基础最高频的 `or` 陷阱！**
>
> 90% 的初学者在把上面三个条件合并时，会受英语/中文口语习惯影响，写成这样：
> ```python
> # ❌ 严重逻辑错误！无论用户输入什么（哪怕输入 "Draco" 或 "Tom"），都会打印 Gryffindor！
> if name == "Harry" or "Hermione" or "Ron":
>     print("Gryffindor")
> ```
> **为什么会出错？** 因为 Python 解析这段代码时，会按运算符优先级把它理解成：
> `(name == "Harry") or ("Hermione") or ("Ron")`
>
> 在 Python 中，任何**非空字符串**在布尔语境下都被视为真值（**Truthy**）。所以即使 `name == "Harry"` 为 `False`，后面的 `"Hermione"` 永远等价于 `True`，导致整个 `if` 分支**永远成立**！
>
> **正确做法**：要么每次都完整写出比较式 `name == "Harry" or name == "Hermione" or name == "Ron"`，要么直接使用下面更优雅的 `match` 语句！

### 5.2 用 `match` / `case` 优雅重构 `house.py`

从 **Python 3.10** 开始，Python 引入了类似其他语言 `switch` 的 **`match`** 语句（结构化模式匹配）。在终端中你可以先运行 `python3 --version` 确认版本号不低于 `3.10`。

使用 `match` 重写 `house.py`：

```python
# house.py（版本 3：使用 match / case 语句，需 Python 3.10+）
name = input("What's your name? ")

# 将变量 name 依次与下方的每个 case 模式进行匹配
match name:
    case "Harry":
        print("Gryffindor")
    case "Hermione":
        print("Gryffindor")
    case "Ron":
        print("Gryffindor")
    case "Draco":
        print("Slytherin")
    # 下划线 _ 是通配符（Wildcard），匹配前面未命中的所有其他值，作用相当于 else
    case _:
        print("Who?")
```

### 5.3 用竖线 `|` 合并同类模式

在 `match` 的 `case` 分支里，可以直接用单个竖线 **`|`** 表示“或者”，把多个匹配值优雅地写在同一行，彻底告别重复写 `name ==` 的烦恼：

```python
# house.py（版本 4：最终版，使用 | 合并多值与 case _ 兜底）
name = input("What's your name? ")

match name:
    # 只要 name 等于 "Harry"、"Hermione" 或 "Ron" 中的任意一个，即命中此分支
    case "Harry" | "Hermione" | "Ron":
        print("Gryffindor")
    case "Draco":
        print("Slytherin")
    case _:
        print("Who?")
```

在终端运行并测试不同输入：

```bash
python3 house.py
```

```text
What's your name? Harry
Gryffindor

What's your name? Hermione
Gryffindor

What's your name? Draco
Slytherin

What's your name? Padma
Who?
```

> [!TIP]
> **逆向视角衔接（`match` vs C 语言 `switch` 与底层跳转表 Jump Table）**：在进入阶段 1（C 语言）和阶段 2（汇编逆向）后，你会遇到 `match` 的远房亲戚——C 语言的 `switch / case`。两者有两点极其关键的对比值得提前记住：
> 1. **是否穿透（Fall-through）**：Python 的 `match` 在命中一个 `case` 后会**自动结束**，绝不会继续往下执行下一个 `case`；而 C 语言的 `switch` 如果忘了写 `break;`，程序会一路“掉进”下面的分支继续执行——这在真实软件里产生过大量安全漏洞。
> 2. **底层跳转表（Jump Table）**：当你反汇编一个拥有几十个分支的大型 `switch`（例如虚拟机指令分发器 VM Dispatcher、网络协议指令码解析器或文件格式解析器）时，编译器通常不会生成几十次低效的 `if / elif` 比较，而是会在只读数据段（`.rodata`）生成一张**跳转表（Jump Table）**，直接根据输入值一步算址跳过去！学会识别这种多路分派模式，是逆向复杂程序的重要里程碑。

---

## 六、本节核心知识速查（Summing Up）

写代码时面对一个判断需求，该选哪种写法？直接对照下面这棵决策树：

```text
  需要做条件判断
       │
       ├── 只有一种情况需要执行额外操作 ────────────▶ 单个 if
       │
       ├── 二选一（非此即彼） ─────────────────────▶ if / else
       │     └── 只是为了返回 True / False？ ───────▶ 直接 return 条件表达式！（Pythonic）
       │
       ├── 连续数值区间 / 多个互斥条件 ─────────────▶ if / elif / else + 链式比较（如 80 <= x < 90）
       │
       └── 把同一个变量与多个离散固定值比对 ────────▶ match / case + "|" 合并 + case _: 兜底
```

---

## 课后动手小练习

下面三道练习前两题改编自 Harvard CS50P 官方 **Problem Set 1**，第三题结合了本课知识与二进制逆向基础场景。请先在终端自己写完并测试多种边界输入，再展开参考答案核对。

### 练习 1：银行问候语分流器（`bank.py`，改编自 CS50P PSet 1）

编写程序 `bank.py`：提示用户输入一句问候语（`Greeting: `），忽略首尾多余空格且**不区分大小写**：
- 如果问候语以 `"hello"` 开头，输出 `$0`；
- 否则如果问候语以字母 `"h"` 开头，输出 `$20`；
- 其余所有情况，输出 `$100`。

> 提示：结合上一课的 `.strip()`、`.lower()`，再配合字符串方法 `.startswith(...)`，注意 `if` 和 `elif` 的先后顺序！

<details>
<summary>点击查看参考答案与解析</summary>

```python
# bank.py
def main():
    # 先清洗用户输入：去除首尾空白并统一转为小写，方便统一判断
    greeting = input("Greeting: ").strip().lower()

    # 必须先判断更具体的 "hello"，再判断更宽泛的 "h"
    if greeting.startswith("hello"):
        print("$0")
    elif greeting.startswith("h"):
        print("$20")
    else:
        print("$100")


main()
```

**典型运行输出**：
```text
Greeting:   Hello, Newman!
$0

Greeting: How you doing?
$20

Greeting: What's happening?
$100
```

**要点解析**：这道题专门检验你对 `if / elif` **顺序敏感性**的理解。如果你把 `elif greeting.startswith("h"):` 放到了前面，那么 `"hello"` 因为也以 `"h"` 开头，会被提前截胡并错误输出 `$20`！编写互斥条件时，永远记住**“更具体、范围更小的条件排在前面”**。

</details>

### 练习 2：文件扩展名 MIME 类型识别器（`extensions.py`，改编自 CS50P PSet 1）

编写程序 `extensions.py`：提示用户输入一个文件名（`File name: `），忽略首尾空格和大小写，根据最后一个点号 `.` 后面的扩展名，使用 **`match` / `case`** 输出对应的标准媒体类型（MIME Type）：
- `.gif` → `image/gif`
- `.jpg` 或 `.jpeg` → `image/jpeg`
- `.png` → `image/png`
- `.pdf` → `application/pdf`
- `.txt` → `text/plain`
- `.zip` → `application/zip`
- 其他扩展名或没有扩展名 → `application/octet-stream`

<details>
<summary>点击查看参考答案与解析</summary>

```python
# extensions.py
def main():
    # 去除首尾空白并转为小写，兼容 "REPORT.PDF" 或 "  cat.jpg  "
    filename = input("File name: ").strip().lower()

    # 判断文件名中是否包含点号 "."
    if "." in filename:
        # rsplit(".", 1) 从右侧最多分割 1 次，能正确处理 "archive.tar.zip" 这类多点文件名
        _, ext = filename.rsplit(".", 1)
    else:
        ext = ""

    # 使用 match / case 匹配扩展名，并用 "|" 将 jpg 与 jpeg 合并到同一分支
    match ext:
        case "gif":
            print("image/gif")
        case "jpg" | "jpeg":
            print("image/jpeg")
        case "png":
            print("image/png")
        case "pdf":
            print("application/pdf")
        case "txt":
            print("text/plain")
        case "zip":
            print("application/zip")
        case _:
            print("application/octet-stream")


main()
```

**典型运行输出**：
```text
File name: happy.JPG
image/jpeg

File name: backup.tar.zip
application/zip

File name: README
application/octet-stream
```

**要点解析**：
1. 为什么用 `rsplit(".", 1)` 而不是上一课的 `split(".")`？因为像 `archive.tar.zip` 这样的文件名里有两个点，`rsplit(".", 1)` 保证只从最右边切一刀，精准拿到真正的后缀 `"zip"`；
2. 解包时的 `_` 是 Python 社区用来“丢弃不需要的变量”的约定，与 `case _:` 的通配符习惯相呼应。

</details>

### 练习 3：逆向热身——二进制文件头魔数（Magic Bytes）识别与内存对齐检查器

在逆向工程中，文件后缀名很容易被伪造（比如把病毒改成 `.jpg`），逆向人员真正信任的是文件最开头的几个十六进制字节——**魔数（Magic Bytes）**；同时在调试内存时也经常检查地址是否满足 16 字节对齐。

请编写 `bin_check.py`，实现两个函数并在 `main()` 中调用它们：
1. `identify_magic(magic_hex)`：接收一个十六进制魔数字符串（忽略空格、大小写和可选的 `0x` 前缀），使用 `match / case` 返回对应格式说明：
   - `"7f454c46"` → `"ELF (Linux 可执行文件)"`
   - `"4d5a"` → `"PE / MZ (Windows 可执行文件)"`
   - `"504b0304"` → `"ZIP 归档 (含 APK / DOCX / JAR)"`
   - `"feedfacf"` 或 `"cffaedfe"` → `"Mach-O 64-bit (macOS 可执行文件)"`
   - 其他 → `"Unknown Format (未知二进制格式)"`
2. `is_aligned(addr, align=16)`：用**一行 Pythonic 写法**判断整数地址 `addr` 是否能被 `align` 整除（返回 `True` 或 `False`）。

<details>
<summary>点击查看参考答案与解析</summary>

```python
# bin_check.py
def main():
    # 1. 输入十六进制魔数并识别文件格式
    magic = input("Magic bytes (hex, e.g. 7f454c46): ")
    print("File format:", identify_magic(magic))

    # 2. 输入十六进制内存地址，使用 int(..., 16) 转整数并检查 16 字节对齐
    addr_hex = input("Memory address (hex, e.g. 0x7fffffffe010): ").strip()
    addr = int(addr_hex, 16)

    if is_aligned(addr):
        print(f"Address 0x{addr:x} is 16-byte aligned.")
    else:
        print(f"Address 0x{addr:x} is NOT 16-byte aligned (remainder: {addr % 16}).")


def identify_magic(magic_hex):
    # 清洗格式：去除所有空白（含字节间空格）、转小写、去掉可能存在的 "0x" 前缀
    cleaned = "".join(magic_hex.split()).lower().removeprefix("0x")
    match cleaned:
        case "7f454c46":
            return "ELF (Linux 可执行文件)"
        case "4d5a":
            return "PE / MZ (Windows 可执行文件)"
        case "504b0304":
            return "ZIP 归档 (含 APK / DOCX / JAR)"
        case "feedfacf" | "cffaedfe":
            return "Mach-O 64-bit (macOS 可执行文件)"
        case _:
            return "Unknown Format (未知二进制格式)"


def is_aligned(addr, align=16):
    # 终极 Pythonic 写法：直接返回取模比较得到的布尔值
    return addr % align == 0


main()
```

**典型运行输出**：
```text
Magic bytes (hex, e.g. 7f454c46): 0x7F454C46
File format: ELF (Linux 可执行文件)
Memory address (hex, e.g. 0x7fffffffe010): 0x7fffffffe010
Address 0x7fffffffe010 is 16-byte aligned.
```

**要点解析**：Linux 下常用的 `file` 命令底层做的正是魔数匹配——例如 `7f 45 4c 46` 对应的 ASCII 字符正是 `\x7fELF`，而 Windows PE 文件开头的 `4d 5a` 对应字符 `MZ`（微软架构师 Mark Zbikowski 的姓名缩写）。这道练习把 Lecture 0 的 `int(..., 16)`、默认参数 `align=16`、字符串清洗，与 Lecture 1 的 `match`、`|`、`%` 和 Pythonic 布尔返回值完整串联了起来。

</details>

<!-- NEXT_STEP_NAV_START -->
---

> ⬅️ 上一课：[函数与变量（Functions & Variables）](./02-cs50p-lecture-0-functions-variables.md) ｜ 📖 [本课目录](./README.md) ｜ ➡️ 下一课：[Loops（循环、列表与字典）](./04-cs50p-lecture-2-loops.md)
