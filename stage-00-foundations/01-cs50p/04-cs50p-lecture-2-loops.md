# CS50P - Lecture 2 - Loops（循环、列表与字典）

> 📍 **当前位置**：[首页](../../README.md) › [🧭 通关向导](../../LEARNING-PATH.md) › [阶段 0](../README.md) › [0.1 Python 基础（CS50P）](./README.md) › 第 4 / 11 课

> | 项目 | 内容 |
> | :--- | :--- |
> | **所属阶段** | [阶段 0：通用打底——Python、计算机通识与 Linux](../README.md) |
> | **所属课程** | [0.1 Python 基础 — Harvard CS50P](./README.md)（第 4 / 11 课） |
> | **原视频/课程链接** | [CS50P - Lecture 2 - Loops（01:20:47）](https://www.youtube.com/watch?v=-7xg8pGcP6w&list=PLhQjrBD2T3817j24-GogXmWqO5Q5vYy0V&index=4) |
> | **官方参考资料** | [CS50P Lecture 2 Notes](https://cs50.harvard.edu/python/2022/notes/2/) ｜ [Problem Set 2](https://cs50.harvard.edu/python/2022/psets/2/) |
> | **前置知识** | 已完成第 0–1 讲，掌握函数、变量、基本数据类型及条件判断（`if / elif / else`） |
> | **资料溯源** | 基于 Harvard CS50P Lecture 2 官方课程讲义与大纲系统编写 |

---

## 本节学习目标

学完这一课，你将能够：

1. 理解**循环（Loop）**的核心价值，熟练编写 `while` 循环与 `for` 循环，并掌握从 `0` 开始计数的编程惯例与 `range()` 的用法。
2. 灵活运用 `while True`、`continue`、`break` 及函数封装对用户输入进行循环校验，彻底避免**死循环（Infinite Loop）**与边界差一错误。
3. 掌握 Python **列表（`list`）**的创建、零基索引访问、直接迭代以及结合 `len()` 按索引遍历的方法。
4. 掌握 Python **字典（`dict`）**的键值对映射、`None` 空值语义，以及“列表嵌套字典”这种结构化数据组织方式。
5. 通过经典《超级马里奥》砖块矩阵案例，理解**嵌套循环（Nested Loop）**的执行顺序与函数**抽象（Abstraction）**思维，并能写出简单的逆向逐字节解密循环。

---

## 核心英文术语对照表

> [!NOTE]
> 在后续阅读反编译伪代码（如 Ghidra / IDA 输出）或编写自动化脚本时，你会反复遇到下表中的英文术语。建议结合本课代码将中英文绑定记忆。

| 英文术语 | 中文含义 | 本课核心理解 |
| :--- | :--- | :--- |
| **Loop** | 循环 | 让一段代码块按条件或次数重复执行的控制流结构 |
| **Iteration** | 迭代（一轮循环） | 循环体每完整执行一次称为一次迭代；编程中通常从第 0 次开始计数 |
| **Infinite Loop** | 死循环（无限循环） | 条件永远为真、无法自行退出的循环；终端中可按 `Ctrl+C` 强行中断 |
| **`while` Loop** | `while` 循环 | 只要条件表达式为 `True`，就不断重复执行循环体 |
| **`for` Loop** | `for` 循环 | 依次遍历一个序列（如 `list`、`range`、`str`）中每个元素的循环 |
| **`range()`** | 整数序列生成器 | 内置函数，`range(n)` 生成从 `0` 到 `n - 1` 的连续整数序列 |
| **`break`** | 跳出循环 | 立刻终止当前所在的整层循环，跳转到循环之后的代码继续执行 |
| **`continue`** | 跳过本轮循环 | 跳过当前迭代剩余语句，直接回到循环头部开始下一轮判断 |
| **List (`list`)** | 列表 | 有序、可变的数据集合，用方括号 `[...]` 表示，支持按数字下标访问 |
| **Index** | 索引（下标） | 列表中元素的位置编号，从 `0` 开始（称为 0-based Indexing） |
| **`len()`** | 获取长度 | 内置函数，返回列表、字符串或字典中包含的元素个数 |
| **Dictionary (`dict`)** | 字典 | 保存“键-值对（Key-Value Pair）”映射的数据结构，用花括号 `{...}` 表示 |
| **`None`** | 空值 | Python 中表示“没有值 / 数据缺失”的特殊关键字（注意首字母大写） |
| **Nested Loop** | 嵌套循环 | 在一个循环的内部再放入另一个循环，常用于处理二维网格或穷举组合 |

---

## 一、为什么需要循环（Loops）与 `while` 循环

在计算机程序里，最常见的一类需求就是**把同一件事重复做很多遍**。循环（Loops）正是为此而生的控制结构。

### 1.1 从笨办法出发：`cat.py`

在终端中新建文件 `cat.py`（官方讲义使用 `code cat.py` 打开编辑器），先写一个让“小猫叫三声”的最原始版本：

```python
# 重复手写三次 print 语句
print("meow")
print("meow")
print("meow")
```

在终端中运行：

```bash
python3 cat.py
```

输出：

```text
meow
meow
meow
```

三声听起来还好，但如果需求变成“让猫叫 500 声”甚至“叫 100 万声”呢？复制粘贴 500 行 `print("meow")` 不仅荒谬，而且一旦以后想把 `"meow"` 改成 `"woof"`，你还得修改 500 处。优秀的程序员看到重复代码时，第一反应就是用**循环**消除重复。

### 1.2 `while` 循环与“死循环”初体验

`while` 循环几乎存在于所有主流编程语言中。它的语义非常直白：**“只要（while）某个布尔条件成立，就一直重复执行缩进块里的代码。”**

尝试把 `cat.py` 改成下面这样（**先别急着盲跑，看清楚会发生什么**）：

```python
# 初始化计数器变量 i 为 3
i = 3

# 每次循环前都会询问：i 是否不等于 0？
while i != 0:
    print("meow")
```

如果你运行这段代码，终端会瞬间疯狂刷屏输出无穷无尽的 `meow`，程序永远停不下来！这就是著名的**死循环（Infinite Loop）**。

原因很简单：虽然我们在进入循环前设了 `i = 3`，但在循环体内部**从来没有改变过 `i` 的值**。每次回到 `while i != 0:` 检查时，`3 != 0` 永远是 `True`。

> [!NOTE]
> 在 Linux / macOS / Windows 终端中，如果程序卡进死循环，按下快捷键 **`Ctrl + C`** 即可向程序发送键盘中断信号（`KeyboardInterrupt`），强制停止运行。

### 1.3 修复计数器：理解“迭代（Iteration）”与从 0 计数

要让循环在合适的时候停下来，必须在循环体内逐步更新计数器 `i`，让条件最终变成 `False`。先看倒数版本：

```python
# 初始化计数器为 3
i = 3

# 当 i 不等于 0 时继续循环
while i != 0:
    print("meow")
    # 每一轮迭代将 i 减 1（从右往左计算并重新赋值给 i）
    i = i - 1
```

现在循环会执行 3 轮：
- 第 0 轮迭代：`i` 为 `3`（`3 != 0` 为真）→ 打印 `meow` → `i` 变为 `2`；
- 第 1 轮迭代：`i` 为 `2`（`2 != 0` 为真）→ 打印 `meow` → `i` 变为 `1`；
- 第 2 轮迭代：`i` 为 `1`（`1 != 0` 为真）→ 打印 `meow` → `i` 变为 `0`；
- 再次检查 `0 != 0` 为假 → 退出循环。

在计算机科学中，循环体完整走过一遍叫做一次**迭代（Iteration）**。与人类习惯从 1 开始数数不同，程序员习惯**从 0 开始往上数**。

如果我们按人类习惯从 `1` 开始递增，代码长这样：

```python
# 从 1 开始计数，需要用 <= 3 才能执行 3 次
i = 1
while i <= 3:
    print("meow")
    i = i + 1
```

但更符合编程最佳实践的写法是**从 `0` 开始，条件使用严格小于 `< 3`**，同时用更简洁的复合赋值运算符 `i += 1` 替代 `i = i + 1`：

```python
# 推荐写法：从 0 开始计数，循环条件用 < 3（循环次数一目了然就是 3）
i = 0
while i < 3:
    print("meow")
    # i += 1 等价于 i = i + 1，让计数器自增 1
    i += 1
```

这段代码的完整控制流可以用下面的流程图清晰表示：

```mermaid
flowchart TD
    A(["开始"]) --> B["初始化 i = 0"]
    B --> C{"判断条件 i < 3"}
    C -->|"True"| D["打印 meow"]
    D --> E["更新计数器 i += 1"]
    E --> C
    C -->|"False"| F(["结束循环"])
```

从图中可以清楚看到：`i` 依次取 `0`、`1`、`2`，**数到 3 但不包含 3**（即 `0, 1, 2` 共 3 次），当 `i` 变成 `3` 时条件 `3 < 3` 变为 `False`，程序顺着出口结束循环。

> [!WARNING]
> **常见坑点与避坑指南（`while` 循环三宗罪）**
> 1. **漏写计数器更新**（忘记 `i += 1`）：必然造成死循环。
> 2. **差一错误（Off-by-One Error）**：初学者常把 `i = 0` 与 `while i <= 3:` 混搭，结果 `i` 会取 `0, 1, 2, 3`，多执行了 1 次（一共 4 次）！记住口诀：**起点为 `0` 配 `< n`，起点为 `1` 配 `<= n`**，日常统一用前者最不容易出错。
> 3. **误写 `i++`**：如果你学过 C / C++ / Java，注意 **Python 中没有 `i++` 或 `i--` 语法**，直接写会报 `SyntaxError`，必须写 `i += 1` 或 `i -= 1`。

---

## 二、`for` 循环、`range()` 与 Python 惯用写法

除了根据布尔条件反复判断的 `while` 循环，Python 还提供了另一种更简洁、更安全的循环——**`for` 循环**。

### 2.1 用列表驱动 `for` 循环

要理解 `for` 循环，我们先提前认识一个新数据类型——**列表（`list`）**。就像生活中的购物清单或待办清单一样，列表用方括号 `[...]` 把多个数据按顺序装在一起，元素之间用逗号分隔。

`for` 循环的作用就是：**依次从列表里取出每一个元素，赋值给循环变量，然后执行循环体**。修改 `cat.py` 如下：

```python
# 依次将列表中的 0、1、2 赋值给变量 i，每赋值一次就执行一次 print
for i in [0, 1, 2]:
    print("meow")
```

比起前面的 `while` 循环，这段代码不需要提前写 `i = 0`，也不用自己手动写 `i += 1`，彻底杜绝了忘记自增导致死循环的风险。

### 2.2 用 `range()` 应对任意规模的循环

上面的列表写法看起来很干净，但思考一个极端情况：如果要猫叫 **100 万次**，你不可能手动敲出 `[0, 1, 2, ..., 999999]`！

为此，Python 提供了内置函数 **`range()`**。调用 `range(3)` 会按需生成 `0, 1, 2` 这三个整数（从 `0` 开始，总共 `3` 个数，不包含 `3` 本身）：

```python
# range(3) 依次产生 0, 1, 2；即使改成 range(1000000) 也同样轻松高效
for i in range(3):
    print("meow")
```

> [!NOTE]
> **补充扩展**：`range()` 最多支持 3 个参数，完整形式为 `range(start, stop, step)`：
> - `range(5)` → `0, 1, 2, 3, 4`（默认从 0 开始，步长为 1）；
> - `range(1, 5)` → `1, 2, 3, 4`（左闭右开区间，包含起点 `1`，不包含终点 `5`）；
> - `range(0, 10, 2)` → `0, 2, 4, 6, 8`（步长为 2）。

### 2.3 使用下划线 `_` 作为占位变量

仔细观察上面的 `for i in range(3):`——变量 `i` 在循环体里**根本没有被用到**！我们创建它只是因为 `for ... in ...:` 的语法强制要求放一个变量名。

在 Python 社区里，如果一个变量仅仅为了满足语法占位、后续代码完全不会用到它的值，惯例是用**单个下划线 `_`** 来命名，向读代码的人明确传达：“我只关心循环执行 3 次，不关心当前是第几次。”

```python
# 使用 _ 表示忽略迭代变量本身，程序行为与使用 i 完全一致
for _ in range(3):
    print("meow")
```

### 2.4 Pythonic 技巧：字符串乘法

为了拓展你对 Python 表达力的想象，CS50P 还展示了一种不用显式循环的写法——字符串竟然可以做“乘法”：

```python
# 将字符串 "meow" 重复拼接 3 次
print("meow" * 3)
```

运行结果是：

```text
meowmeowmeow
```

三声猫叫粘在了一起。怎么让每一声单独占一行，且末尾不多出一个空白行呢？结合第 0 讲学过的换行转义符 `\n` 与 `print()` 的具名参数 `end=""`：

```python
# 在每次 "meow" 后加 "\n" 换行，再将 print 默认结尾的 "\n" 改为空字符串 ""
print("meow\n" * 3, end="")
```

运行输出：

```text
meow
meow
meow
```

这种写法非常精炼（Pythonic），但请记住上一讲的工程原则：**并不是越短越好**，当循环体变复杂时，结构清晰的 `for` 循环依然是可读性最高的首选。

> [!TIP]
> **逆向视角衔接 1（汇编中的循环本质）**：在 Python 里我们区分 `while` 循环和 `for` 循环，但当你进入阶段 2（x86-64 汇编）和阶段 3（Ghidra / IDA 反编译）后，会发现**机器指令层面根本没有“for”或“while”的区分**！所有循环在底层都长同一个模样：
> 1. 初始化寄存器计数器（如 `mov eax, 0`）；
> 2. 比较计数器与上限（`cmp eax, 3`）；
> 3. 满足条件则执行循环体并自增（`add eax, 1`）；
> 4. 用一条**向回跳转的指令（Back-edge Jump）**跳回判断点。
>
> 在反编译工具的控制流图（CFG）里，只要看到一根箭头**从下方指回上方**形成闭环，你就能立刻断定：“这里藏着一个循环！”

---

## 三、用循环校验用户输入：`while True`、`continue`、`break` 与函数封装

在真实程序中，我们往往希望由**用户自己决定**猫叫几次。但用户输入是不可信的——如果用户输入了 `-5` 或 `0`，`range(-5)` 什么也不会打印，甚至可能破坏后续逻辑。

Python 中校验用户输入最经典的设计模式，就是 **`while True` 无限循环 + 守门员判断**。

### 3.1 初识 `continue` 与 `break`

先看一段使用两个新关键字 `continue` 和 `break` 的校验代码：

```python
# while True 故意构造一个“除非主动跳出，否则永远执行”的循环
while True:
    # 提示用户输入一个整数
    n = int(input("What's n? "))
    if n < 0:
        # 如果用户输入了负数，跳过本轮剩余代码，直接重新询问
        continue
    else:
        # 否则输入合法，立刻跳出整个 while 循环
        break
```

这两个循环控制关键字的分工极其明确：
- **`continue`**：结束**当前这一轮**迭代，忽略循环体下面还没执行的代码，直接跳回循环顶部开始下一轮；
- **`break`**：立刻终止**整个当前循环**，程序直接跳到循环块之后的第一行代码继续运行。

### 3.2 精简冗余分支：要求输入正整数

仔细审视上面这段代码，你会发现 `continue` 其实是多余的——因为如果 `if` 条件不成立，程序本来就会自动回到 `while True:` 的开头重新来一遍！

把条件改为“要求 `n` 严格大于 `0`”，代码瞬间清爽了一半：

```python
# 只要用户没有输入正整数，就一直重复提问
while True:
    n = int(input("What's n? "))
    if n > 0:
        # 一旦拿到大于 0 的合法数字，立刻打断死循环
        break

# 跳出 while 循环后，用验证过的正整数 n 控制猫叫次数
for _ in range(n):
    print("meow")
```

### 3.3 结合 `main()` 与函数封装升级 `cat.py`

把第 0 讲学到的自定义函数（`def`）与 `main()` 入口习惯融进来，我们可以把“获取合法正整数”和“打印猫叫”拆分成两个职责单一的小函数：

```python
def main():
    # 先获取一个经过校验的正整数
    number = get_number()
    # 再把该数字传给 meow 函数执行打印
    meow(number)


def get_number():
    # 持续询问直到用户输入大于 0 的整数
    while True:
        n = int(input("What's n? "))
        if n > 0:
            # return 不仅能将值返回给调用者，还会直接结束整个函数（顺带跳出循环）
            return n


def meow(n):
    # 根据传入的次数 n 重复打印 "meow"
    for _ in range(n):
        print("meow")


main()
```

注意 `get_number()` 中的 `return n`：你也可以先在 `if n > 0:` 里写 `break`，再在 `while` 循环外面写 `return n`；但直接写 `return n` 更简洁，因为 **`return` 的效力比 `break` 更强**——它会直接退出整个函数并把结果交回给 `main()`。

在终端中运行这段完整的 `cat.py`，故意先输错两次再输对，观察交互效果：

```bash
python3 cat.py
```

```text
What's n? -3
What's n? 0
What's n? 3
meow
meow
meow
```

无论用户输多少次负数或 `0`，程序都会耐心拦截并重新提问，直到收到合法正数 `3` 才打印三声 `meow`。

---

## 四、深入列表（Lists）与 `len()` 遍历

前面我们只是用 `[0, 1, 2]` 给 `for` 循环计数。事实上，列表可以存放任意类型的数据——字符串、数字，甚至嵌套其他列表和字典。接下来，CS50P 新建了 `hogwarts.py`，借《哈利·波特》里的霍格沃茨学生名单带我们深入掌握列表。

### 4.1 创建列表与零基索引（0-based Indexing）

新建文件 `hogwarts.py`，创建一个包含三名学生姓名的列表：

```python
# 创建一个包含 3 个字符串元素的列表
students = ["Hermione", "Harry", "Ron"]

# 使用方括号 + 索引（从 0 开始）逐个访问列表中的元素
print(students[0])  # 第 1 个元素：Hermione
print(students[1])  # 第 2 个元素：Harry
print(students[2])  # 第 3 个元素：Ron
```

运行结果：

```text
Hermione
Harry
Ron
```

列表在逻辑上的索引结构如下：

```text
  列表变量 students
  ┌────────────┬───────────┬───────────┐
  │ "Hermione" │  "Harry"  │   "Ron"   │
  └────────────┴───────────┴───────────┘
  索引:  0            1           2
  长度: len(students) == 3 （最大合法索引为 3 - 1 = 2）
```

### 4.2 直接遍历列表元素

手写 `students[0]`、`students[1]`、`students[2]` 同样面临“列表变长就写不动”的问题。用 `for` 循环可以直接把列表里的名字一个接一个取出来：

```python
students = ["Hermione", "Harry", "Ron"]

# 每次迭代自动从 students 中取出一个元素，赋值给语义清晰的变量 student
for student in students:
    print(student)
```

注意这里的命名技巧：列表本身用复数 `students`，循环变量用单数 `student`。读起来就像自然英语：“for every student in students, print student”。

### 4.3 结合 `len()` 与 `range()` 按索引遍历

有时候，我们不仅想打印学生名字，还想打印出每个学生在名单上的**排名编号**（例如 `1 Hermione`、`2 Harry`、`3 Ron`）。

但你不能把一个字符串列表直接塞给 `range(students)`——`range()` 只接收整数！这时就需要请出内置函数 **`len()`**（length 的缩写），它能自动计算列表的元素个数：

```python
students = ["Hermione", "Harry", "Ron"]

# len(students) 返回 3；range(3) 依次产生索引 0, 1, 2
for i in range(len(students)):
    # 给人类展示的排名从 1 开始，因此输出 i + 1；取值仍用从 0 开始的索引 i
    print(i + 1, students[i])
```

在终端运行：

```bash
python3 hogwarts.py
```

输出：

```text
1 Hermione
2 Harry
3 Ron
```

以后无论名单里增加到 100 名学生还是删减到 2 名，`len(students)` 都会自动适配最新长度，完全不需要手动修改循环上限。

> [!WARNING]
> **常见坑点（索引越界 `IndexError`）**：列表 `students` 长度为 `3`，合法的正向索引只有 `0`、`1`、`2`。如果你尝试访问 `students[3]`，Python 会立刻抛出错误并中止程序：
> ```text
> IndexError: list index out of range
> ```
> 顺带提前埋一颗逆向种子：Python 会在你越界时贴心地拦住你并报错；但等你学到阶段 1 的 **C 语言**，数组越界读写通常**不会报错**，程序会直接去读取甚至覆盖相邻的内存数据——这正是二进制安全里鼎鼎大名的**越界读写（Out-of-Bounds）与缓冲区溢出（Buffer Overflow）**漏洞的根源！

---

## 五、字典（Dictionaries）、`None` 与嵌套数据结构

现在需求升级了：霍格沃茨不止要记录学生姓名，还要记录每个学生所属的学院（House）——Hermione、Harry、Ron 属于 Gryffindor，而 Draco 属于 Slytherin。

如果只靠列表硬撑，你可能会写出两个平行列表：

```python
# 不推荐的做法：靠下标位置强行对应两个独立列表，极易错位！
students = ["Hermione", "Harry", "Ron", "Draco"]
houses = ["Gryffindor", "Gryffindor", "Gryffindor", "Slytherin"]
```

这种设计非常脆弱：只要有人在 `students` 中间插入一个新名字却忘了同步改 `houses`，后面所有人的学院就全乱套了。为了表达“**一个东西关联到另一个东西**”的映射关系，Python 提供了极其强大的数据结构——**字典（`dict`）**。

### 5.1 字典的定义与按键查询

顾名思义，字典就像现实中的词典：你通过**单词（键，Key）**直接查到对应的**释义（值，Value）**。字典用花括号 `{...}` 创建，每一项写成 `键: 值` 的形式，多项之间用逗号分隔：

```python
# 创建字典：将“学生姓名（Key）”映射到“所属学院（Value）”
students = {
    "Hermione": "Gryffindor",
    "Harry": "Gryffindor",
    "Ron": "Gryffindor",
    "Draco": "Slytherin",
}

# 用方括号传入键名（字符串），取出对应的学院值
print(students["Hermione"])
print(students["Harry"])
print(students["Ron"])
print(students["Draco"])
```

对比列表和字典的底层直觉：

```text
  列表 (list)：只能用整数下标查找         字典 (dict)：直接用有意义的键名查找
  ┌───┐     ┌────────────┐               ┌────────────┐     ┌──────────────┐
  │ 0 │ ──▶ │ "Hermione" │               │ "Hermione" │ ──▶ │ "Gryffindor" │
  │ 1 │ ──▶ │ "Harry"    │               │ "Harry"    │ ──▶ │ "Gryffindor" │
  │ 2 │ ──▶ │ "Ron"      │               │ "Ron"      │ ──▶ │ "Gryffindor" │
  └───┘     └────────────┘               │ "Draco"    │ ──▶ │ "Slytherin"  │
                                         └────────────┘     └──────────────┘
```

### 5.2 用 `for` 循环遍历字典

当你直接对一个字典使用 `for` 循环时，有一个初学者必须牢记的规则：**`for` 循环默认依次取出的是字典的所有“键（Key）”**，而不是值！

```python
students = {
    "Hermione": "Gryffindor",
    "Harry": "Gryffindor",
    "Ron": "Gryffindor",
    "Draco": "Slytherin",
}

# 每次迭代，变量 student 拿到的是键（即学生名字）
for student in students:
    # 通过 students[student] 查出对应的学院，并用 sep=", " 指定逗号空格分隔
    print(student, students[student], sep=", ")
```

运行输出：

```text
Hermione, Gryffindor
Harry, Gryffindor
Ron, Gryffindor
Draco, Slytherin
```

### 5.3 列表套字典与空值 `None`

如果每个学生不仅有姓名（`name`）、学院（`house`），还要记录他们的守护神（`patronus`）呢？一个简单的 `键 -> 单值` 字典就不够用了。

真正的工程级做法，是把**每个学生表示为一个包含多个属性键的字典**，再把**所有学生字典放进同一个列表里**（这就是极其常见的“字典列表 / List of Dictionaries”，也是未来你接触 JSON 数据、API 响应和反汇编分析报告的标准格式）：

```python
# 创建一个列表，列表中的每一个元素都是一个代表学生的字典
students = [
    {"name": "Hermione", "house": "Gryffindor", "patronus": "Otter"},
    {"name": "Harry", "house": "Gryffindor", "patronus": "Stag"},
    {"name": "Ron", "house": "Gryffindor", "patronus": "Jack Russell terrier"},
    # Draco 没有已知的守护神，使用 Python 内置关键字 None 表示“无值 / 缺失”
    {"name": "Draco", "house": "Slytherin", "patronus": None},
]

# 遍历列表，每次取出一个学生字典
for student in students:
    # 通过统一的键名分别读取每个学生的三个属性
    print(student["name"], student["house"], student["patronus"], sep=", ")
```

在终端运行 `python3 hogwarts.py`：

```text
Hermione, Gryffindor, Otter
Harry, Gryffindor, Stag
Ron, Gryffindor, Jack Russell terrier
Draco, Slytherin, None
```

请注意 Draco 这一行的 **`None`**（首字母必须大写，不能加引号）：
- `None` 是 Python 中专门表示“此处没有值”的官方关键字；
- 它既不是数字 `0`，也不是空字符串 `""`，更不是字符串 `"None"`——它清晰地告诉程序和其他阅读者：“这个字段的数据不存在”。

> [!TIP]
> **逆向视角衔接 2（列表与字典是逆向脚本的“左右手”）**：在后续分析恶意软件、编写 CTF 逆向解密脚本或写 Ghidra / IDAPython 插件时，列表与字典几乎无处不在：
> - **列表（`list`）**：用来存放从二进制文件里提取出来的**字节数组 / 密文序列 / 置换表（S-Box）**，配合 `for i in range(len(data)):` 逐字节做异或（XOR）、移位或替换还原明文；
> - **字典（`dict`）**：用来构建**字节码到指令名的查表（Opcode Table）**或字符频次统计表。例如遇到一道自研虚拟机（VM）逆向题，你可以直接写：
>   ```python
>   opcodes = {0x01: "ADD", 0x02: "SUB", 0x03: "XOR", 0xFF: "HALT"}
>   ```
>   再配上一个 `for` 循环，几行代码就能写出专属的简易反汇编器！

---

## 六、嵌套循环与抽象思想：`mario.py` 砖块矩阵

课程的最后一幕，David Malan 带我们回到任天堂经典游戏《超级马里奥》的世界——游戏里有垂直堆叠的柱子、水平排列的问号砖块，还有二维的方形砖块墙。我们将新建 `mario.py`，用循环与**抽象（Abstraction）**一步步把它们在终端里画出来。

### 6.1 一维图形：画一列柱子与一行砖块

首先，用函数封装“打印高度为 `height` 的垂直砖块柱”：

```python
def main():
    # 打印高为 3 的垂直砖块列
    print_column(3)


def print_column(height):
    # 方法 1：用 for 循环逐行打印 "#"
    for _ in range(height):
        print("#")
    # 方法 2（等价的 Python 简洁写法）：print("#\n" * height, end="")


main()
```

运行输出：

```text
#
#
#
```

接着，封装“打印宽度为 `width` 的水平问号砖块行”：

```python
def main():
    # 打印宽为 4 的水平问号行
    print_row(4)


def print_row(width):
    # 利用字符串乘法，将 "?" 水平重复 width 次
    print("?" * width)


main()
```

运行输出：

```text
????
```

为什么要把区区一两行代码特意包进 `print_column()` 和 `print_row()` 函数里？这就是软件工程里的**抽象（Abstraction）**——给具体操作起一个贴合问题域的名字。以后即使把 `print_column` 的内部实现从 `for` 循环改成字符串乘法，调用方 `main()` 也完全不需要改动一行代码。

### 6.2 二维图形：用嵌套循环（Nested Loops）画方形砖块墙

现在挑战升级：如何打印一个 `3 × 3` 的实心正方形砖块墙？

```text
###
###
###
```

把二维正方形拆解成计算机能理解的步骤，就是两层嵌套关系：
1. **外层循环**负责控制“一共画几行”（第 0 行、第 1 行、第 2 行）；
2. **内层循环**负责在“当前这一行里画几块砖”（第 0 块、第 1 块、第 2 块，且每画完一块**不要换行**）；
3. 等内层循环把当前行的砖块全画完，调用一次空的 `print()` **手动换行**，再让外层循环进入下一行。

完整代码如下（保存为 `mario.py`）：

```python
def main():
    # 打印一个 3 行 3 列的方形砖块墙
    print_square(3)


def print_square(size):
    # 外层循环：依次处理正方形的每一行（i = 0, 1, 2）
    for i in range(size):
        # 内层循环：在当前行内依次打印每一块砖（j = 0, 1, 2）
        for j in range(size):
            # end="" 取消 print 默认的换行，让砖块横向拼在同一行
            print("#", end="")

        # 当前行的所有砖块打印完毕后，输出一个默认换行符，开启下一行
        print()


main()
```

如果你是第一次接触嵌套循环，一定要顺着下面这张**逐步骤执行追踪表**在脑中走一遍（重点看清“外层走 1 步，内层走完一整圈”的节奏）：

```text
外层 i │ 内层 j │ 执行动作             │ 屏幕当前累积效果
───────┼────────┼──────────────────────┼──────────────────
 i = 0 │ j = 0  │ print("#", end="")   │ #
       │ j = 1  │ print("#", end="")   │ ##
       │ j = 2  │ print("#", end="")   │ ###
       │ (结束) │ print() 换行         │ ###\n
───────┼────────┼──────────────────────┼──────────────────
 i = 1 │ j = 0  │ print("#", end="")   │ ###\n#
       │ j = 1  │ print("#", end="")   │ ###\n##
       │ j = 2  │ print("#", end="")   │ ###\n###
       │ (结束) │ print() 换行         │ ###\n###\n
───────┼────────┼──────────────────────┼──────────────────
 i = 2 │ j = 0  │ print("#", end="")   │ ###\n###\n#
       │ j = 1  │ print("#", end="")   │ ###\n###\n##
       │ j = 2  │ print("#", end="")   │ ###\n###\n###
       │ (结束) │ print() 换行         │ ###\n###\n###\n
```

### 6.3 再次抽象：化繁为简重构 `print_square()`

既然我们前面已经学会用字符串乘法打印一整行，就可以把内层循环替换掉，甚至复用专门的辅助函数 `print_row()`，让代码层次无比清晰：

```python
def main():
    print_square(3)


def print_square(size):
    # 外层循环控制行数，每行直接委托给 print_row 打印一整行砖块
    for _ in range(size):
        print_row(size)


def print_row(width):
    # 负责单行宽度为 width 的砖块打印（自带末尾换行）
    print("#" * width)


main()
```

对比嵌套循环版和函数抽象版：前者帮你看清底层逐格渲染的通用逻辑（在 C 语言等没有字符串乘法的语言里必须这样写），后者展示了如何善用语言特性与函数分层把复杂问题切碎。

> [!TIP]
> **逆向视角衔接 3（嵌套循环与穷举复杂度）**：在逆向工程里，双层甚至三层嵌套循环有两大典型出现场景：
> 1. **读别人写的程序（反编译分析）**：分组加密算法（如 AES / TEA / 自定义混淆算法）通常长成“外层循环跑加密轮数（Rounds），内层循环逐字节处理数据块（Block）”的双层循环结构；
> 2. **写自己的破解脚本（暴力穷举 Brute-force）**：比如破解一个单字节密钥（256 种可能）对 17 字节密文解密，双层循环总计仅执行 $256 \times 17 = 4352$ 次，Python 不到 1 毫秒就能跑完；但如果是 4 字节密钥（$256^4 \approx 42.9$ 亿次），纯 Python 嵌套循环就会卡死——养成估算内外层循环总次数（$N \times M$）的直觉，能帮你立刻决定该继续爆破，还是该老老实实回去逆向算法数学逻辑！

---

## 七、本课知识串联与总结（Summing Up）

最后用一张速查表帮你把本课的核心工具按使用场景归类整理：

| 对比维度 | 工具 / 语法 | 最佳适用场景 | 典型示例 |
| :--- | :--- | :--- | :--- |
| **循环选型** | `while` 循环 | 提前不知道循环次数，需等待某个条件达成（如校验用户输入） | `while True: ... if n > 0: break` |
| **循环选型** | `for` 循环 | 已知循环次数，或需要依次遍历列表、字典、字符串等序列 | `for _ in range(3):` / `for s in students:` |
| **流程跳转** | `continue` / `break` / `return` | `continue` 跳到下一轮；`break` 退出当前循环；`return` 退出整个函数并返回值 | `if n > 0: return n` |
| **数据结构** | 列表（`list`） | 存放有序的一组同类型元素，通过 `0, 1, 2...` 位置下标访问 | `["Hermione", "Harry", "Ron"]` |
| **数据结构** | 字典（`dict`） | 表达“键 → 值”一一对应关系，或描述单个对象的多个命名属性 | `{"name": "Draco", "patronus": None}` |
| **数据结构** | 列表套字典 | 存放多条结构化记录（每条记录含多个字段），用 `None` 标记缺失项 | `[{"name": ..., "house": ...}, ...]` |

---

## 课后动手小练习

强烈建议新建 `.py` 文件亲手编写并运行验证，再展开参考答案对比思路。

### 练习 1：驼峰命名转蛇形命名（`camelCase` → `snake_case`，改编自 CS50P PSet 2）

Python 变量名推荐使用全小写加下划线的**蛇形命名（`snake_case`，如 `first_name`）**，而有些语言常用**小驼峰命名（`camelCase`，如 `firstName`、`preferredFirstName`）**。

提示：在 Python 中，**字符串也可以像列表一样直接用 `for char in text:` 逐字符遍历**，且字符串自带 `char.isupper()`（判断是否为大写字母）和 `char.lower()`（转为小写字母）方法。

请编写 `camel.py`：读取用户输入的驼峰变量名，输出对应的蛇形变量名（例如输入 `preferredFirstName`，输出 `preferred_first_name`）。

<details>
<summary>点击查看参考答案与解析</summary>

```python
def main():
    camel = input("camelCase: ").strip()
    print("snake_case: ", end="")

    # 逐字符遍历用户输入的字符串
    for char in camel:
        if char.isupper():
            # 遇到大写字母，先输出下划线，再输出其小写形式（均不换行）
            print("_" + char.lower(), end="")
        else:
            # 普通字符原样输出（不换行）
            print(char, end="")

    # 全部字符处理完毕后补一个换行
    print()


main()
```

**运行示例**：
```text
camelCase: preferredFirstName
snake_case: preferred_first_name
```

**要点解析**：
1. 字符串属于**可迭代对象（Iterable）**，`for char in camel:` 会从左到右依次取出每一个单字符。
2. 利用 `print(..., end="")` 可以像画马里奥砖块行一样把逐个处理完的字符拼在同一行输出，最后补一个空的 `print()` 收尾。

</details>

### 练习 2：水果热量速查表（Nutrition Facts，改编自 CS50P PSet 2）

编写程序 `nutrition.py`：使用字典保存以下几种水果（全小写键）对应的卡路里数值：
- `apple`: 130
- `avocado`: 50
- `banana`: 110
- `sweet cherries`: 100
- `pear`: 100

提示用户输入一种水果名称（不区分大小写，例如输入 `Apple` 或 `SWEET CHERRIES` 都能查到）。如果水果在字典中，打印 `Calories: <数值>`；如果不在字典中，则什么也不打印（避免触发 `KeyError` 崩溃）。

<details>
<summary>点击查看参考答案与解析</summary>

```python
def main():
    # 使用字典建立“水果名（小写） -> 卡路里”的映射关系
    fruits = {
        "apple": 130,
        "avocado": 50,
        "banana": 110,
        "sweet cherries": 100,
        "pear": 100,
    }

    # 清洗用户输入：去掉首尾空格并统一转为小写，确保大小写不敏感
    item = input("Item: ").strip().lower()

    # 用 in 关键字先检查键是否存在，避免直接取值引发 KeyError
    if item in fruits:
        print(f"Calories: {fruits[item]}")


main()
```

**运行示例**：
```text
Item: Sweet Cherries
Calories: 100
```

**要点解析**：
1. 直接访问字典中不存在的键（如 `fruits["chocolate"]`）会抛出 `KeyError` 导致程序崩溃；提前用 `if item in fruits:` 判断是安全查表的基本功。
2. 把字典里的键统一规范为小写，查询前对用户输入做 `.strip().lower()`，是处理人工输入时的通用清洗套路。

</details>

### 练习 3：逆向热身——单字节异或（XOR）密文批量解密器

在逆向分析入门题中，出题人经常把 flag 字符串的每个字符的 ASCII 码，与一个固定的单字节密钥做**按位异或（`^`）**加密，然后把密文字节数组硬编码在程序里。异或有一个神奇的对称性质：**同一个数异或同一个密钥两次会还原回自身**，即 `(明文 ^ 密钥) ^ 密钥 == 明文`。

现已知某程序内存里提取出的密文字节列表和密钥如下：

```python
cipher = [0x24, 0x2e, 0x23, 0x25, 0x39, 0x2e, 0x2d, 0x2d, 0x32, 0x1d, 0x2f, 0x23, 0x31, 0x36, 0x27, 0x30, 0x3f]
key = 0x42
```

请编写 `xor_decrypt.py`：
1. 使用 `for` 循环遍历 `cipher` 列表，将每个字节与 `key` 做异或运算（`byte ^ key`），并用 Python 内置函数 `chr()` 将结果转成对应的 ASCII 字符拼成完整明文输出；
2. **思考加分项**：假设逆向时你**不知道**密钥是 `0x42`，只知道明文一定以 `"flag{"` 开头且密钥是 `0` 到 `255` 之间的某个单字节整数，如何用本课学过的**嵌套循环**自动把密钥和 flag 一起爆破出来？

<details>
<summary>点击查看参考答案与解析</summary>

**基础版（已知密钥 `0x42` 直接解密）**：

```python
def main():
    cipher = [
        0x24, 0x2E, 0x23, 0x25, 0x39, 0x2E, 0x2D, 0x2D, 0x32,
        0x1D, 0x2F, 0x23, 0x31, 0x36, 0x27, 0x30, 0x3F,
    ]
    key = 0x42

    # 用空字符串累加还原出来的每个明文字符
    plaintext = ""
    for byte in cipher:
        # 对单个字节异或密钥，再用 chr() 将整数 ASCII 码转回字符
        plaintext += chr(byte ^ key)

    print("Decrypted:", plaintext)


main()
```

**进阶版（未知密钥，双层嵌套循环爆破 `0..255`）**：

```python
def main():
    cipher = [
        0x24, 0x2E, 0x23, 0x25, 0x39, 0x2E, 0x2D, 0x2D, 0x32,
        0x1D, 0x2F, 0x23, 0x31, 0x36, 0x27, 0x30, 0x3F,
    ]

    # 外层循环：穷举单字节密钥的全部 256 种可能（0x00 ~ 0xFF）
    for key in range(256):
        candidate = ""
        # 内层循环：用当前候选密钥逐字节解密整个密文列表
        for byte in cipher:
            candidate += chr(byte ^ key)

        # 用已知的明文特征 "flag{" 筛选正确结果，找到后立即 break 退出
        if candidate.startswith("flag{"):
            print(f"Found key = 0x{key:02x} -> {candidate}")
            break


main()
```

**运行输出**：
```text
Found key = 0x42 -> flag{loop_master}
```

**要点解析**：
1. Python 中 `0x24` 这样的写法就是普通的整数（`int`），只是以十六进制书写，可以直接参与异或运算 `^`。
2. 进阶版完美串起了本课的**列表遍历 + `range(256)` + 嵌套循环 + `break` 提前剪枝**，这正是你在真实 CTF 逆向赛场上最常写的第一类自动化解密脚本！

</details>

<!-- NEXT_STEP_NAV_START -->
---

> ⬅️ 上一课：[Conditionals（条件语句）](./03-cs50p-lecture-1-conditionals.md) ｜ 📖 [本课目录](./README.md) ｜ ➡️ 下一课：[Exceptions（异常处理）](./05-cs50p-lecture-3-exceptions.md)
