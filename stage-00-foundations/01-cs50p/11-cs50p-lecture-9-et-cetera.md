# CS50P - Lecture 9 - Et Cetera

> 📍 **当前位置**：[首页](../../README.md) › [🧭 通关向导](../../LEARNING-PATH.md) › [阶段 0](../README.md) › [0.1 Python 基础（CS50P）](./README.md) › 第 11 / 11 课

> | 项目 | 内容 |
> | :--- | :--- |
> | **所属阶段** | [阶段 0：通用打底——Python、计算机通识与 Linux](../README.md) |
> | **所属课程** | [0.1 Python 基础 — Harvard CS50P](./README.md)（第 11 / 11 课） |
> | **原视频 / 课程链接** | [CS50P - Lecture 9 - Et Cetera（02:29:04）](https://www.youtube.com/watch?v=6pgodt1mezg&list=PLhQjrBD2T3817j24-GogXmWqO5Q5vYy0V&index=11) |
> | **官方参考资料** | [CS50P Lecture 9 官方讲义](https://cs50.harvard.edu/python/2022/notes/9/) ｜ [Python 3 官方文档](https://docs.python.org/3/) |
> | **前置知识** | 已完成 CS50P Lecture 0–8（熟悉函数、列表、字典、异常、`sys.argv`、第三方库与面向对象编程） |
> | **资料溯源** | 基于 Harvard CS50P Lecture 9 官方讲义（Et Cetera）系统编写，并补充二进制逆向与自动化脚本开发视角 |

---

## 本节学习目标

“Et Cetera” 源自拉丁语，意为“以及其余部分（and the rest）”。作为 CS50P 的收官大课，本节集中补齐日常工程与安全脚本开发中最常用、但前八讲尚未展开的 Python 进阶特性。学完这一课，你将能够：

1. 使用**集合（`set`）**高效去重，并理解**全局变量（Global Variables）**的潜在风险与用类封装状态、以全大写声明**常量（Constants）**的工程规范。
2. 编写清晰的**类型提示（Type Hints）**与**文档字符串（Docstrings）**，并使用静态检查工具 `mypy` 在程序运行前提前捕获类型错误。
3. 使用标准库 **`argparse`** 构建支持选项标志（Flag）、默认值和自动帮助菜单的专业命令行脚本，替代脆弱的 `sys.argv` 手动解析。
4. 熟练运用**解包（Unpacking）**语法（`*` / `**`）、可变参数（`*args` / `**kwargs`），以及 **`map`、`filter`、列表/字典推导式与 `enumerate`** 写出地道、简洁的 Pythonic 代码。
5. 理解**生成器（Generator）与迭代器（Iterator）**的惰性求值原理，会用 `yield` 流式处理超大规模数据以避免内存耗尽（OOM）。

---

## 核心英文术语对照表

> [!NOTE]
> 阅读开源逆向工具（如 pwntools、Capstone、Angr、IDA Python 插件）源码时，下面这些词汇几乎每份代码都会出现。建议结合代码示例记住英文原词。

| 英文术语 | 中文含义 | 本课核心理解 |
| :--- | :--- | :--- |
| **`set`** | 集合 | 不包含重复元素的无序容器，底层基于哈希表，去重与查重速度极快 |
| **Global Variable** | 全局变量 | 定义在所有函数外部、理论上可被整个模块访问的变量，修改需声明 `global` |
| **`UnboundLocalError`** | 未绑定局部变量错误 | 在函数内未声明 `global` 却试图重新赋值同名全局变量时触发的异常 |
| **Constant** | 常量 | 约定程序运行期间不应被修改的值；Python 中通过全大写命名靠“君子协定”约束 |
| **Type Hints** | 类型提示（类型注解） | 为变量、参数和返回值标注预期类型（如 `def meow(n: int) -> str:`），不强制影响运行时 |
| **Static Type Checker** | 静态类型检查器 | 在不执行代码的情况下扫描类型注解并提前报错的工具，代表为 `mypy` |
| **Docstring** | 文档字符串 | 紧跟在函数/类/模块定义行下的三引号说明文本，可被工具自动生成文档 |
| **CLI Flag / Option** | 命令行标志 / 选项 | 如 `-n 3`、`--help`，用于控制命令行工具行为的参数开关，常由 `argparse` 解析 |
| **Unpacking** | 解包 | 将序列（列表/元组）或字典自动拆分为独立变量或函数参数（使用 `*` 和 `**`） |
| **`*args` / `**kwargs`** | 可变位置参数 / 可变关键字参数 | 允许函数接收任意数量的位置参数（打包为 `tuple`）和关键字参数（打包为 `dict`） |
| **Functional Programming** | 函数式编程 | 将函数视为一等数据（可作为参数传递），利用 `map`、`filter` 等对数据做变换的范式 |
| **Comprehension** | 推导式 | 用一行紧凑表达式生成列表或字典的 Python 特色语法（如 `[x for x in ...]`） |
| **Generator** | 生成器 | 包含 `yield` 关键字的函数，每次调用按需产出一个值并暂停执行状态 |
| **Iterator / Lazy Evaluation** | 迭代器 / 惰性求值 | 支持逐个取出元素的对象；只在真正需要下一个元素时才计算，极大节省内存 |

---

## 一、集合（`set`）：天生去重的数学容器

在数学中，**集合（Set）**是一组**不包含任何重复元素**的数据。在 Python 里，`set` 同样是一种内置容器类型。

假设我们有一组霍格沃茨学生记录，想统计他们来自哪些不同的学院（按字母排序输出，且不能重复）。只用列表（`list`）时，你不得不手动写 `if ... not in ...` 判重：

```python
# houses_list.py：使用普通列表手动去重
students = [
    {"name": "Hermione", "house": "Gryffindor"},
    {"name": "Harry", "house": "Gryffindor"},
    {"name": "Ron", "house": "Gryffindor"},
    {"name": "Draco", "house": "Slytherin"},
    {"name": "Padma", "house": "Ravenclaw"},
]

# 初始化一个空列表，用于存放不重复的学院名
houses = []
for student in students:
    # 每次插入前，都必须从头扫描一遍 houses 检查是否已存在
    if student["house"] not in houses:
        houses.append(student["house"])

# 按字母顺序打印所有学院
for house in sorted(houses):
    print(house)
```

改用 `set()` 后，代码不仅更短，而且彻底不需要手写判重逻辑：

```python
# houses_set.py：使用 set 自动去重
students = [
    {"name": "Hermione", "house": "Gryffindor"},
    {"name": "Harry", "house": "Gryffindor"},
    {"name": "Ron", "house": "Gryffindor"},
    {"name": "Draco", "house": "Slytherin"},
    {"name": "Padma", "house": "Ravenclaw"},
]

# 注意：空集合必须写 set()，因为 {} 创建的是空字典（dict）！
houses = set()
for student in students:
    # set 使用 .add() 添加元素，重复值会被自动忽略
    houses.add(student["house"])

# sorted() 可以接收任何可迭代对象，并返回一个排好序的新列表
for house in sorted(houses):
    print(house)
```

在终端运行：

```bash
python3 houses_set.py
```

输出结果：

```text
Gryffindor
Ravenclaw
Slytherin
```

**为什么要优先用 `set` 而不是 `list` 查重？**
`x in list` 每次都要从头到尾逐个比对（时间复杂度 $O(n)$），数据量达到十万条时性能会骤降；而 `set` 底层采用哈希表（Hash Table），`houses.add()` 和 `x in houses` 几乎只需一步定位（平均时间复杂度 $O(1)$）。此外，`set` 还原生支持数学集合运算：交集 `&`、并集 `|`、差集 `-`。

---

## 二、全局变量（Global Variables）与常量（Constants）

### 2.1 全局变量与 `UnboundLocalError` 陷阱

在模块顶层（所有函数之外）定义的变量叫做**全局变量（Global Variable）**。函数内部可以**直接读取**它：

```python
# bank_read.py：函数内仅读取全局变量（正常运行）
balance = 0  # 全局变量：银行账户余额


def main():
    # 只读取 balance，没有修改它，Python 会向外层全局作用域查找
    print("Balance:", balance)


if __name__ == "__main__":
    main()
```

但如果你尝试在 `deposit()` 和 `withdraw()` 函数内部直接修改 `balance`，程序会立刻崩溃：

```python
# bank_bug.py：错误示范——在函数内直接修改全局变量
balance = 0


def main():
    print("Balance:", balance)
    deposit(100)
    withdraw(50)
    print("Balance:", balance)


def deposit(n):
    # 报错！Python 看到赋值语句 "+="，默认把 balance 视为本函数的局部变量
    balance += n


def withdraw(n):
    balance -= n


if __name__ == "__main__":
    main()
```

运行报错输出（Python 3.11+）：

```text
Balance: 0
Traceback (most recent call last):
  File "bank_bug.py", line 22, in <module>
    main()
  File "bank_bug.py", line 7, in main
    deposit(100)
  File "bank_bug.py", line 14, in deposit
    balance += n
    ^^^^^^^
UnboundLocalError: cannot access local variable 'balance' where it is not associated with a value
```

*(注：Python 3.10 及更早版本的提示文字为 `UnboundLocalError: local variable 'balance' referenced before assignment`，本质原因完全相同。)*

为什么会报错？因为 `balance += n` 等价于 `balance = balance + n`。只要函数体内出现了对某变量名的赋值操作，Python 编译器在解析该函数时就会把它判定为**局部变量**；结果在计算右边的 `balance + n` 时，这个局部变量还没被赋过初值，于是触发 `UnboundLocalError`。

解决办法之一，是在修改前使用 **`global`** 关键字显式告知解释器：“我操作的是外面的全局 `balance`”：

```python
# bank_global.py：使用 global 关键字修改全局变量
balance = 0


def main():
    print("Balance:", balance)
    deposit(100)
    withdraw(50)
    print("Balance:", balance)


def deposit(n):
    # 声明此处的 balance 指向模块级全局变量
    global balance
    balance += n


def withdraw(n):
    global balance
    balance -= n


if __name__ == "__main__":
    main()
```

运行输出：

```text
Balance: 0
Balance: 50
```

### 2.2 更优雅的方案：用面向对象替代全局变量

在真实项目中，**全局变量应当尽量少用甚至不用**。因为任何函数都能随时篡改全局状态，一旦程序变大，追踪“到底是谁改坏了这个值”会变成噩梦；而且你也无法同时管理两个互相独立的银行账户。

借助上一讲学过的面向对象编程（OOP），我们把 `balance` 封装进 `Account` 类中，让所有方法通过 `self` 共享实例状态：

```python
# bank_oop.py：使用类封装状态，彻底摆脱全局变量
class Account:
    def __init__(self):
        # 单下划线前缀表示受保护的内部属性，建议通过属性/方法访问
        self._balance = 0

    @property
    def balance(self):
        # 只读属性（getter），防止外部随意写出 account.balance = 999999
        return self._balance

    def deposit(self, n):
        self._balance += n

    def withdraw(self, n):
        self._balance -= n


def main():
    account = Account()
    print("Balance:", account.balance)
    account.deposit(100)
    account.withdraw(50)
    print("Balance:", account.balance)


if __name__ == "__main__":
    main()
```

运行结果同样是 `Balance: 0` 和 `Balance: 50`，但现在你可以轻松创建 `alice_acc = Account()` 和 `bob_acc = Account()`，彼此状态完全隔离。

> [!TIP]
> **逆向视角衔接**：在二进制逆向中，“局部变量”和“全局变量”有着截然不同的物理存放位置——局部变量存放在函数专属的**栈（Stack）**或 CPU 寄存器中，函数返回即失效；而全局变量则静态存放在可执行文件的 **`.data`（已初始化数据段）** 或 **`.bss`（未初始化数据段）** 中，拥有固定的内存偏移地址。当你用 IDA Pro 或 Ghidra 分析反编译代码时，往往能看到形如 `dword_404020` 的全局状态变量（比如全局密钥表、解密开关或全局上下文结构体），这与本节讨论的全局状态管理本质上是同一件事。

### 2.3 常量（Constants）：Python 中的“君子协定”

在 C、Java 等语言中，可以用 `const` 或 `final` 关键字让编译器强制禁止某个值被二次修改。但 **Python 在语法层面并没有真正不可变的常量机制**。Python 社区遵循一个约定俗成的规范（Honor System，君子协定）：**全部使用大写字母加下划线命名的变量，代表常量，请不要在后续代码中修改它**。

```python
# meows_const.py：模块级常量与类级常量
# 模块顶部定义全大写常量，提高可读性、消除“魔法数字（Magic Number）”
MEOWS = 3

for _ in range(MEOWS):
    print("meow")
```

也可以把常量放在类的定义体内，作为“类常量”供所有实例方法共享：

```python
# cat_const.py：类常量示例
class Cat:
    # 定义在类体内、方法之外的变量属于类本身
    MEOWS = 3

    def meow(self):
        # 通过 类名.常量名 访问，语义清晰
        for _ in range(Cat.MEOWS):
            print("meow")


cat = Cat()
cat.meow()
```

运行输出：

```text
meow
meow
meow
```

> [!WARNING]
> **常见坑点与避坑指南**：
> 1. **不要误以为全大写就能防止修改**：在 Python 中写出 `MEOWS = 3` 后紧接着写 `MEOWS = 5`，解释器不会报任何错误！大写只是一种写给人看的工程约定（配合代码检查工具可以发出警告）。
> 2. **可变全局变量更容易悄悄出 Bug**：如果你定义了一个全局列表 `ITEMS = []`，在函数里调用 `ITEMS.append(1)` 甚至不需要 `global` 关键字就能直接修改它（因为没有重新绑定变量名，只是原地改动了列表对象），这极易导致跨函数隐蔽污染。

---

## 三、类型提示（Type Hints）、`mypy` 与文档字符串（Docstrings）

### 3.1 动态类型的隐患与类型提示

Python 是**动态类型语言（Dynamically Typed Language）**，你无需预先声明变量类型，解释器会在运行时自动推断。这写起来很省事，但也容易埋下隐患。来看下面这段看似无害的代码：

```python
# meows_bug.py：忘记把 input() 返回的 str 转换为 int
def meow(n):
    for _ in range(n):
        print("meow")


# input() 永远返回字符串 str，即使你输入的是数字 3
number = input("Number: ")
meow(number)
```

只有当你真正运行到 `range(n)` 那一行时，程序才会抛出 `TypeError: 'str' object cannot be interpreted as an integer`。在一个上万行的程序里，如果某条异常分支平时很少触发，这种类型错误可能会潜伏很久。

为了让代码更自解释、并借助工具提前排雷，Python 3.5+ 引入了**类型提示（Type Hints）**：
- 参数注解：`def meow(n: int)`
- 返回值注解：`def meow(n: int) -> None:` 或 `-> str:`
- 变量注解：`number: int = ...`

### 3.2 用 `mypy` 做静态类型检查

注意：**Python 解释器本身在运行时会完全忽略类型提示**！真正让类型提示发挥“排雷雷达”威力的，是第三方静态类型检查器 **`mypy`**。

```mermaid
flowchart LR
    A["编写带 Type Hints 的源码 meows.py"] --> B["静态检查: mypy meows.py"]
    B -- "发现类型不匹配" --> C["不运行代码即报错并定位行号"]
    C --> A
    B -- "Success: no issues found" --> D["交由 python3 解释器正常执行"]
    D --> E["稳定输出预期结果"]
```

先通过 `pip` 安装 `mypy`：

```bash
pip install mypy
```

现在我们在 `meows.py` 里加上类型注解，故意保留 `input()` 未转整数以及函数忘记 `return` 的两个经典错误：

```python
# meows_type_check.py：演示 mypy 捕获两类常见错误
def meow(n: int) -> None:
    for _ in range(n):
        print("meow")


# 错误 1：声称 number 是 int，但 input() 返回的是 str
number: int = input("Number: ")
# 错误 2：meow() 返回 None，却试图把它赋给类型为 str 的变量
meows: str = meow(number)
print(meows)
```

在终端中不要直接运行，先用 `mypy` 扫描它：

```bash
mypy meows_type_check.py
```

`mypy` 无需运行程序，就能立刻精准指出两处隐患：

```text
meows_type_check.py:8: error: Incompatible types in assignment (expression has type "str", variable has type "int")  [assignment]
meows_type_check.py:10: error: "meow" does not return a value (it only ever returns None)  [func-returns-value]
Found 2 errors in 1 file (checked 1 source file)
```

根据提示，我们修复类型转换，并让 `meow()` 返回拼接好的字符串（而不是直接产生打印副作用），使函数更易于复用和单元测试：

```python
# meows_fixed.py：通过 mypy 静态检查的规范版本
def meow(n: int) -> str:
    # 返回包含 n 行 "meow\n" 的完整字符串
    return "meow\n" * n


# 显式将用户输入转为 int
number: int = int(input("Number: "))
meows: str = meow(number)
# 因为 meows 末尾已自带 "\n"，设置 end="" 避免多打印一行空行
print(meows, end="")
```

再次运行检查并执行：

```bash
mypy meows_fixed.py
python3 meows_fixed.py
```

输出：

```text
Success: no issues found in 1 source file
Number: 3
meow
meow
meow
```

### 3.3 文档字符串（Docstrings）：写给工具和协作者的说明书

普通的 `#` 注释是给读源码的人看的，而紧跟在函数、类或模块定义下方、用**三引号 `"""..."""`** 包裹的字符串叫做 **Docstring（文档字符串）**。Python 会把它保存在对象的 `__doc__` 属性中，VS Code 悬停提示、内置 `help()` 函数以及 Sphinx 等文档生成器都能自动读取它。

CS50P 讲义展示了 Python 官方生态最经典的 reStructuredText（Sphinx）风格写法：

```python
# meows_docstring.py：带完整类型提示与规范 Docstring 的函数
def meow(n: int) -> str:
    """
    Meow n times.

    :param n: Number of times to meow
    :type n: int
    :raise TypeError: If n is not an int
    :return: A string of n meows, one per line
    :rtype: str
    """
    return "meow\n" * n


if __name__ == "__main__":
    # 可以在交互模式或脚本中调用 help(meow) 查看自动排版好的文档
    number: int = int(input("Number: "))
    meows: str = meow(number)
    print(meows, end="")
```

---

## 四、命令行参数解析：`argparse` 取代手写 `sys.argv`

在前面的课程里，我们学过用 `sys.argv` 读取命令行参数。但如果想让程序支持类似 Linux 命令的选项标志（例如 `python3 meows.py -n 3`），手写 `sys.argv` 很快就会变得支离破碎：

```python
# meows_sysargv.py：手写 sys.argv 解析选项（扩展性极差）
import sys

if len(sys.argv) == 1:
    # 未传任何参数时默认叫 1 次
    print("meow")
elif len(sys.argv) == 3 and sys.argv[1] == "-n":
    # 强行要求第 1 个参数必须是 "-n"，第 2 个是次数
    n = int(sys.argv[2])
    for _ in range(n):
        print("meow")
else:
    print("usage: meows_sysargv.py [-n NUMBER]")
```

想象一下：如果以后程序新增了 `-a`、`-b`、`-v`、`-o output.txt` 等五六个参数，用户还可能以任意顺序组合输入，或者传入 `-n abc` 这种非法值，甚至敲 `-h` 想看帮助说明——手写 `if/elif` 判断会彻底失控。

Python 标准库内置的 **`argparse`** 就是专门为此而生的：

```python
# meows_argparse.py：使用标准库 argparse 优雅解析命令行参数
import argparse

# 1. 创建参数解析器，description 会显示在自动生成的帮助信息顶部
parser = argparse.ArgumentParser(description="Meow like a cat")

# 2. 注册选项 "-n"：默认值为 1，附带帮助描述，并自动尝试将参数转换为 int
parser.add_argument("-n", default=1, help="number of times to meow", type=int)

# 3. 解析当前终端传入的参数（默认读取 sys.argv[1:]）
args = parser.parse_args()

# 4. 通过 args.n 直接获取已经转换好类型的整数值
for _ in range(args.n):
    print("meow")
```

看看 `argparse` 免费送给我们的强大体验：

```bash
# 查看自动生成的帮助文档（支持 -h 和 --help）
python3 meows_argparse.py -h
```

终端输出：

```text
usage: meows_argparse.py [-h] [-n N]

Meow like a cat

options:
  -h, --help  show this help message and exit
  -n N        number of times to meow
```

再测试不传参、传 `-n 3` 以及传入错误类型：

```bash
python3 meows_argparse.py
# 输出 1 行: meow

python3 meows_argparse.py -n 3
# 输出 3 行: meow

python3 meows_argparse.py -n cat
# 自动拦截错误并提示:
# error: argument -n: invalid int value: 'cat'
```

> [!TIP]
> **逆向视角衔接**：逆向工程中你会写大量一次性或可复用的辅助脚本——比如固件解包器、自定义 XOR/RC4 解密器、ELF 节区提取器或 CTF 漏洞利用脚本。养成从一开始就用 `argparse` 定义 `-f/--file`（目标二进制文件）、`-k/--key`（密钥）、`-o/--offset`（起始偏移）的习惯，能让你在几个月后回头用自己写的工具时，只需敲一个 `-h` 就立刻想起用法，而不用重新读源码。

---

## 五、解包（Unpacking）与可变参数（`*args` / `**kwargs`）

### 5.1 序列解包与 `*` / `**` 参数解包

你其实早就见过最基础的**解包（Unpacking）**：把一个包含两个元素的列表直接拆开赋给两个变量：

```python
# 把 "Harry Potter" 按空格切分为 ["Harry", "Potter"]，并同时解包赋给两个变量
# 单下划线 "_" 是 Python 惯例，表示“我不关心、不打算使用这个值”
first, _ = input("What's your name? ").split(" ")
print(f"hello, {first}")
```

现在来看一个更巧妙的场景：哈利波特世界里的巫师货币换算（1 加隆 Galleon = 17 西可 Sickle，1 西可 = 29 纳特 Knut）。假设我们的硬币数量原本装在一个列表 `coins = [100, 50, 25]` 里：

```python
# unpack_list.py：使用单个星号 * 将列表解包为位置参数
def total(galleons: int, sickles: int, knuts: int) -> int:
    return (galleons * 17 + sickles) * 29 + knuts


coins = [100, 50, 25]

# 传统写法：啰嗦地按索引逐个取出
# print(total(coins[0], coins[1], coins[2]), "Knuts")

# 解包写法：*coins 会自动把列表拆成 3 个独立的位置参数传入 total(100, 50, 25)
print(total(*coins), "Knuts")
```

如果数据原本存在**字典（`dict`）**里呢？用**双星号 `**`** 可以直接把字典解包成**关键字参数（Keyword Arguments）**：

```python
# unpack_dict.py：使用双星号 ** 将字典解包为关键字参数
def total(galleons: int, sickles: int, knuts: int) -> int:
    return (galleons * 17 + sickles) * 29 + knuts


coins = {"galleons": 100, "sickles": 50, "knuts": 25}

# **coins 等价于调用 total(galleons=100, sickles=50, knuts=25)
# 注意：字典的键名必须与函数的形参名完全一致！
print(total(**coins), "Knuts")
```

两段代码都会输出：

```text
50775 Knuts
```

### 5.2 `*args` 与 `**kwargs`：接收任意数量的参数

刚才 `*` 和 `**` 用在**函数调用处**表示“把容器拆散”；而当它们写在**函数定义处**时，作用恰好相反——表示**“把任意数量的参数打包收拢起来”**：
- `*args`：收集所有额外的位置参数，打包成一个**元组（`tuple`）**。
- `**kwargs`：收集所有额外的关键字参数，打包成一个**字典（`dict`）**。

*(注：`args` 和 `kwargs` 只是行业约定俗成的参数名，真正起语法作用的是前面的 `*` 和 `**`，比如你完全可以写成 `*words`。)*

```python
# args_kwargs.py：观察 *args 和 **kwargs 收集到的实际数据结构
def f(*args, **kwargs):
    print("Positional:", args)
    print("Keyword:", kwargs)


# 传入纯位置参数
f(100, 50, 25)
print("---")
# 传入纯关键字参数
f(galleons=100, sickles=50, knuts=25)
print("---")
# 混合传入（位置参数必须排在关键字参数之前）
f(100, 50, knuts=25)
```

运行输出：

```text
Positional: (100, 50, 25)
Keyword: {}
---
Positional: ()
Keyword: {'galleons': 100, 'sickles': 50, 'knuts': 25}
---
Positional: (100, 50)
Keyword: {'knuts': 25}
```

回想一下你在 Lecture 0 第一次见到的内置函数 `print()`，它的官方函数签名其实是：

```python
print(*objects, sep=" ", end="\n", file=sys.stdout, flush=False)
```

正是因为 `print` 的第一个形参用了 `*objects`，你才能随心所欲地传入 0 个、1 个还是 10 个参数，它都能全部收进元组里逐个打印！

---

## 六、函数式编程与推导式：`map`、`filter`、推导式与 `enumerate`

在 Python 中，函数本身也是对象——你可以把一个函数（**不加括号**）像普通数据一样传给另一个函数。这种编程风格称为**函数式编程（Functional Programming）**。

### 6.1 `map`：对每个元素批量应用同一个函数

假设我们要实现一个 `yell()` 函数，把传入的任意多个单词全部转成大写并大声喊出来：

```python
# yell_map.py：结合 *words 与内置函数 map
def main():
    yell("This", "is", "CS50")


def yell(*words: str) -> None:
    # map(函数, 可迭代对象)：将 str.upper 依次作用于 words 中的每一个字符串
    # 注意：这里写的是 str.upper 而不是 str.upper()，我们传递的是函数本身！
    uppercased = map(str.upper, words)
    # 用 * 解包 map 返回的迭代器，作为多个参数交给 print 打印（默认以空格分隔）
    print(*uppercased)


if __name__ == "__main__":
    main()
```

输出：

```text
THIS IS CS50
```

### 6.2 列表推导式（List Comprehensions）：更地道的 Python 写法

上面的 `map(str.upper, words)` 还可以用**列表推导式（List Comprehension）**写得更加直观，这也是 Python 开发者最推崇的写法：

```python
# yell_comprehension.py：用一行列表推导式生成新列表
def main():
    yell("This", "is", "CS50")


def yell(*words: str) -> None:
    # 语法：[对元素的变换表达式 for 元素 in 可迭代对象]
    uppercased = [word.upper() for word in words]
    print(*uppercased)


if __name__ == "__main__":
    main()
```

列表推导式还支持在末尾加上 `if` 条件做筛选。比如从学生列表中挑出所有格兰芬多学院学生的姓名并排序：

```python
# gryffindors_listcomp.py：带条件过滤的列表推导式
students = [
    {"name": "Hermione", "house": "Gryffindor"},
    {"name": "Harry", "house": "Gryffindor"},
    {"name": "Ron", "house": "Gryffindor"},
    {"name": "Draco", "house": "Slytherin"},
]

# 仅保留 house 等于 "Gryffindor" 的学生，并提取其 name 字段
gryffindors = [
    student["name"] for student in students if student["house"] == "Gryffindor"
]

for gryffindor in sorted(gryffindors):
    print(gryffindor)
```

输出：

```text
Harry
Hermione
Ron
```

### 6.3 `filter`：按条件过滤数据

与 `map` 相对应，内置函数 **`filter(判定函数, 可迭代对象)`** 会保留所有让“判定函数”返回 `True` 的元素。

```python
# gryffindors_filter.py：使用 filter 与匿名函数 lambda
students = [
    {"name": "Hermione", "house": "Gryffindor"},
    {"name": "Harry", "house": "Gryffindor"},
    {"name": "Ron", "house": "Gryffindor"},
    {"name": "Draco", "house": "Slytherin"},
]


# 写法 A：定义具名辅助函数
def is_gryffindor(s: dict[str, str]) -> bool:
    return s["house"] == "Gryffindor"


# filter 保留 is_gryffindor(s) 为 True 的完整学生字典
gryffindors = filter(is_gryffindor, students)

# 写法 B（更简洁）：若判定逻辑只用一次，可直接用匿名函数 lambda 替代
# gryffindors = filter(lambda s: s["house"] == "Gryffindor", students)

# 按学生姓名排序后输出
for gryffindor in sorted(gryffindors, key=lambda s: s["name"]):
    print(gryffindor["name"])
```

输出结果同样是 `Harry`、`Hermione`、`Ron`。

**实操选型建议**：当转换或筛选逻辑简单清晰时，**列表推导式**通常比 `map` / `filter` + `lambda` 更易读；当已有一个现成的工具函数（如 `int`、`str.strip`、`is_valid_addr`）可直接复用时，`map` / `filter` 则非常干净利落。

### 6.4 字典推导式（Dictionary Comprehensions）

类似列表推导式，用花括号 `{键表达式: 值表达式 for 元素 in 可迭代对象}` 可以一行构造出字典：

```python
# gryffindors_dictcomp.py：字典推导式快速构建键值映射
students = ["Hermione", "Harry", "Ron"]

# 对比：如果想构造“字典组成的列表”，外层用方括号 []
# gryffindors = [{"name": student, "house": "Gryffindor"} for student in students]

# 字典推导式：构造一个以学生名为键、学院名为值的单一字典
gryffindors = {student: "Gryffindor" for student in students}

print(gryffindors)
```

输出：

```text
{'Hermione': 'Gryffindor', 'Harry': 'Gryffindor', 'Ron': 'Gryffindor'}
```

### 6.5 `enumerate`：优雅地同时获取下标与元素

以前为了在遍历列表的同时打印序号，我们经常写出略显笨拙的 `for i in range(len(students)):`。Python 内置的 **`enumerate()`** 可以直接把每个元素和它的编号配对吐出来：

```python
# gryffindors_enum.py：使用 enumerate 同时迭代索引和值
students = ["Hermione", "Harry", "Ron"]

# 默认从 0 开始编号；也可以传入 start=1 让编号直接从 1 开始
for i, student in enumerate(students, start=1):
    print(i, student)
```

输出：

```text
1 Hermione
2 Harry
3 Ron
```

---

## 七、生成器与迭代器（Generators & Iterators）：用 `yield` 拯救内存

### 7.1 失眠数羊引发的“内存爆炸”

假设你写了一个帮人入睡的数羊程序 `sleep.py`：用户输入整数 `n`，第 `i` 行打印 `i` 只绵羊 `🐑`。如果用普通函数把所有行先装进列表再一次性返回：

```python
# sleep_list.py：把所有结果塞进列表一次性返回（大输入时内存崩溃！）
def main():
    n = int(input("What's n? "))
    for s in sheep(n):
        print(s)


def sheep(n: int) -> list[str]:
    flock = []
    for i in range(n):
        flock.append("🐑" * i)
    # 必须等全部 n 行都造完、占满内存后，才一次性交回给调用者
    return flock


if __name__ == "__main__":
    main()
```

当 `n = 3` 或 `n = 10` 时一切正常。但如果你输入 `n = 1000000`（一百万），列表里总共要存放 $0 + 1 + 2 + \dots + 999999 \approx 5 \times 10^{11}$ 个绵羊字符，占用数百 GB 内存！程序会彻底卡死，甚至被操作系统以 OOM（Out Of Memory）直接强杀。

### 7.2 `yield` 生成器：按需生产、随用随丢

解决办法极其震撼——只把 `return` 换成 **`yield`**（产出），甚至连列表 `flock` 都不用建：

```python
# sleep_generator.py：使用 yield 创建生成器，恒定极低内存流式输出
from collections.abc import Iterator


def main():
    n = int(input("What's n? "))
    # for 循环每次迭代，才会向生成器索要下一批数据
    for s in sheep(n):
        print(s)


def sheep(n: int) -> Iterator[str]:
    for i in range(n):
        # yield 会交出当前这一行的字符串并“暂停”函数执行，保留变量 i 的状态
        # 下一次迭代时从 yield 的下一行继续运行
        yield "🐑" * i


if __name__ == "__main__":
    main()
```

运行 `python3 sleep_generator.py`，哪怕你输入 `1000000`，终端也会**零等待、瞬间开始一行行流畅打印**（按 `Ctrl + C` 可随时中断），因为内存里同一时刻永远只保存当前这一行！

下面这张内存数据流对比图直观展示了普通列表与生成器的本质区别：

```text
  普通函数 return list（急切求值 Eager Evaluation）
  ┌──────────────────────────────────────────────────────────┐
  │ RAM 内存：[ "", "🐑", "🐑🐑", "🐑🐑🐑", ... 第 100 万行 ]  │ ──▶ 内存耗尽崩溃 (OOM)
  └──────────────────────────────────────────────────────────┘
                                    ▲ 等全部算完才能打印第 1 行

  生成器函数 yield（惰性求值 Lazy Evaluation）
  ┌──────────────────┐   每次只算 1 条   ┌──────────────────┐
  │ sheep(1000000)   │ ─────yield──────▶ │ for s in ...:    │ ──▶ 立刻打印，旧行随即释放
  │ 仅记住当前状态 i   │ ◀──索要下一条────  │     print(s)     │     内存占用始终极低！
  └──────────────────┘                   └──────────────────┘
```

> [!TIP]
> **逆向视角衔接**：在二进制分析、取证与安全研究里，你经常面对 **GB 级固件镜像、内存转储（Memory Dump）、海量网络抓包（pcap）或数千万行的爆破字典**。绝对不能用 `f.read()` 或列表推导式把整个文件一次性吞进内存！使用 `yield` 编写分块（Chunked）流式读取器或懒加载字典生成器，是写出工业级逆向与安全自动化脚本的分水岭。

在底层，包含 `yield` 的函数调用后不会立刻执行函数体，而是返回一个**生成器对象（Generator）**，它是**迭代器（Iterator）**的一种。`for` 循环背后实际上在不断对迭代器调用内置函数 `next()`，每调一次就运行到下一个 `yield` 暂停；直到循环结束，生成器抛出 `StopIteration` 异常，`for` 循环便优雅退出。

> [!WARNING]
> **常见坑点与避坑指南**：
> **生成器是一次性的（Single-pass）！** `map()`、`filter()` 以及自己写的 `yield` 生成器都属于迭代器，一旦被 `for` 循环或 `list()` 遍历消耗完毕，它就走到了终点。如果你对同一个生成器变量执行第二次 `for` 循环，里面将什么也读不出来（空结果），而且不会报错！如果需要反复遍历同一批小规模结果，请先转成 `list(...)` 保存；如果数据太大不能转 `list`，则需要重新调用生成器函数创建一个新的生成器实例。

---

## 八、结语：This was CS50! 与下一阶段衔接

在 CS50P Lecture 9 的最后，David Malan 教授写了一个趣味彩蛋程序 `say.py`，结合第三方库 `cowsay`（终端字符画小牛）和 `pyttsx3`（离线文字转语音引擎），让电脑亲口说出 CS50 的经典谢幕词：

```python
# say.py：CS50P 结课彩蛋（需在本地带扬声器的电脑运行）
import cowsay
import pyttsx3

# 初始化本地离线语音合成引擎
engine = pyttsx3.init()

# 提示输入一句话，例如 "This was CS50!"
this = input("What's this? ")

# 1. 在终端用小牛字符画输出文字
cowsay.cow(this)

# 2. 调动本机系统语音引擎朗读出来
engine.say(this)
engine.runAndWait()
```

若想在自己的本地 Linux / macOS / Windows 电脑上试跑（注意：云端无声卡环境如 GitHub Codespaces 无法发声），可以先安装两个依赖：

```bash
pip install cowsay pyttsx3
python3 say.py
```

输入 `This was CS50!`，你会看到终端弹出小牛对话框并伴随语音播报：

```text
  ______________
| This was CS50! |
  ==============
              \
               \
                 ^__^
                 (oo)\_______
                 (__)\       )\/\
                     ||----w |
                     ||     ||
```

🎉 **恭喜你学完整个 Harvard CS50P（Python 基础）全部 11 课！**
至此，你已经掌握了编写逆向辅助脚本、自动化解析器和数据处理工具所需的全部 Python 核心能力——从变量、循环、异常、正则、文件读写、面向对象，一直到今天的集合、类型提示、`argparse`、解包、推导式与生成器。

但逆向工程不仅需要会写高阶脚本，更要看懂计算机底层是如何用**二进制、C 语言指针、内存布局和 Linux 系统调用**运转的。接下来，回到阶段 0 主线目录，准备开启 **Harvard CS50x（计算机科学通识）** 与 **pwn.college Linux Luminarium（Linux 命令行实战靶场）**，真正揭开机器底层的第一层面纱！

---

## 课后动手小练习

请务必亲手在终端敲完代码并运行测试（有条件可同时跑一遍 `mypy`），再展开参考答案核对。

### 练习 1：带 `argparse` 与类型提示的单词去重统计器
编写脚本 `unique_words.py`：
1. 使用 `argparse` 接收位置参数 `words`（提示：使用 `nargs="+"` 接收一个或多个单词）以及可选标志 `-s` / `--sort`（提示：`action="store_true"`，传入该标志时按字母排序输出）。
2. 定义带有完整 **Type Hints** 和 **Docstring** 的函数 `deduplicate(words: list[str], sort_result: bool = False) -> list[str]`，利用 `set` 忽略大小写去重（统一转为小写）。
3. 示例运行：`python3 unique_words.py Apple banana APPLE cherry -s` 输出去重排序后的结果。

<details>
<summary>点击查看参考答案与解析</summary>

```python
import argparse


def deduplicate(words: list[str], sort_result: bool = False) -> list[str]:
    """
    Remove duplicate words (case-insensitive).

    :param words: Input list of words
    :type words: list[str]
    :param sort_result: Whether to sort the deduplicated words alphabetically
    :type sort_result: bool
    :return: A list of unique lowercase words
    :rtype: list[str]
    """
    # 利用集合推导式（Set Comprehension）一步完成转小写 + 去重
    unique_set: set[str] = {w.lower() for w in words}
    if sort_result:
        return sorted(unique_set)
    return list(unique_set)


def main() -> None:
    parser = argparse.ArgumentParser(description="Deduplicate input words")
    # nargs="+" 表示至少接收 1 个位置参数，解析后自动存为 list[str]
    parser.add_argument("words", nargs="+", help="one or more words to process")
    # action="store_true" 表示命令行出现 -s/--sort 时值为 True，否则为 False
    parser.add_argument("-s", "--sort", action="store_true", help="sort output alphabetically")
    args = parser.parse_args()

    result = deduplicate(args.words, sort_result=args.sort)
    for i, word in enumerate(result, start=1):
        print(f"{i}. {word}")


if __name__ == "__main__":
    main()
```

**要点解析**：
- `{w.lower() for w in words}` 是**集合推导式（Set Comprehension）**，写起来和列表/字典推导式如出一辙，能同时完成归一化与去重。
- 在 `argparse` 中，`action="store_true"` 是编写布尔开关选项（如 `-v`、`--verbose`、`-s`）的标准做法。

</details>

### 练习 2：推导式与 `filter` 重构数据清洗逻辑
下面有一组从日志中解析出的网络连接记录：

```python
connections = [
    {"ip": "192.168.1.10", "port": 22, "status": "OPEN"},
    {"ip": "10.0.0.5", "port": 80, "status": "CLOSED"},
    {"ip": "192.168.1.15", "port": 443, "status": "OPEN"},
    {"ip": "172.16.0.8", "port": 8080, "status": "OPEN"},
]
```

请用一行**列表推导式**筛选出所有 `status == "OPEN"` 的条目并格式化为 `"IP:PORT"` 字符串列表；再用一行**字典推导式**生成 `{ip: port}` 映射表（仅保留 `OPEN` 状态）。

<details>
<summary>点击查看参考答案与解析</summary>

```python
connections = [
    {"ip": "192.168.1.10", "port": 22, "status": "OPEN"},
    {"ip": "10.0.0.5", "port": 80, "status": "CLOSED"},
    {"ip": "192.168.1.15", "port": 443, "status": "OPEN"},
    {"ip": "172.16.0.8", "port": 8080, "status": "OPEN"},
]

# 1. 列表推导式：过滤 + f-string 格式化
open_endpoints: list[str] = [
    f"{c['ip']}:{c['port']}" for c in connections if c["status"] == "OPEN"
]

# 2. 字典推导式：过滤 + 构建 {ip: port} 映射
open_map: dict[str, int] = {
    c["ip"]: c["port"] for c in connections if c["status"] == "OPEN"
}

print("Open endpoints:", open_endpoints)
print("Open map:", open_map)
```

典型输出：

```text
Open endpoints: ['192.168.1.10:22', '192.168.1.15:443', '172.16.0.8:8080']
Open map: {'192.168.1.10': 22, '192.168.1.15': 443, '172.16.0.8': 8080}
```

**要点解析**：列表推导式和字典推导式都可以在末尾接 `if` 过滤条件。注意如果同一 IP 开放多个端口，字典的键会发生覆盖，此时应保留列表或用 `dict[str, list[int]]` 存储。

</details>

### 练习 3：逆向热身——流式二进制可打印字符串提取器（迷你版 `strings`）
在 Linux 逆向分析中，拿到陌生二进制程序的第一步往往是运行 `strings` 命令，查看文件里藏着哪些可读 ASCII 字符串（例如错误提示、URL、疑似硬编码密码）。请你综合运用本课的 **`yield` 生成器、`argparse`、`set` 去重和 Type Hints**，编写一个迷你版 `mini_strings.py`：
- 分块（例如每次读 `4096` 字节）读取任意二进制文件，避免大文件撑爆内存；
- 用生成器 `extract_strings(filepath: str, min_len: int = 4)` 逐条产出长度 `>= min_len` 的连续可打印 ASCII 字符串（字节值范围 `0x20` 到 `0x7E`）；
- 支持命令行参数 `file`、`-m/--min-len`（默认 4）和 `-u/--unique`（开启时用 `set` 去重，不重复打印相同字符串）。

<details>
<summary>点击查看参考答案与解析</summary>

```python
import argparse
from collections.abc import Iterator

# 定义常量：每次从文件流读取的块大小，以及 ASCII 可打印字符边界
CHUNK_SIZE = 4096
ASCII_PRINTABLE_MIN = 0x20  # 空格 ' '
ASCII_PRINTABLE_MAX = 0x7E  # 波浪号 '~'


def extract_strings(filepath: str, min_len: int = 4) -> Iterator[str]:
    """
    Stream printable ASCII strings from a binary file using a generator.

    :param filepath: Path to the target binary file
    :type filepath: str
    :param min_len: Minimum string length to emit
    :type min_len: int
    :return: An iterator yielding discovered ASCII strings
    :rtype: Iterator[str]
    """
    buffer = bytearray()

    # 以二进制只读模式 "rb" 打开文件，分块读取以保持低内存占用
    with open(filepath, "rb") as f:
        while chunk := f.read(CHUNK_SIZE):
            for byte in chunk:
                if ASCII_PRINTABLE_MIN <= byte <= ASCII_PRINTABLE_MAX:
                    buffer.append(byte)
                else:
                    if len(buffer) >= min_len:
                        # 按需产出一条字符串，绝不把所有结果堆积在列表里
                        yield buffer.decode("ascii")
                    buffer.clear()

    # 处理文件恰好以可打印字符结尾的边界情况
    if len(buffer) >= min_len:
        yield buffer.decode("ascii")


def main() -> None:
    parser = argparse.ArgumentParser(
        description="Extract printable ASCII strings from a binary file"
    )
    parser.add_argument("file", help="path to target binary file")
    parser.add_argument(
        "-m", "--min-len", type=int, default=4, help="minimum string length (default: 4)"
    )
    parser.add_argument(
        "-u", "--unique", action="store_true", help="suppress duplicate strings"
    )
    args = parser.parse_args()

    seen: set[str] = set()
    for s in extract_strings(args.file, min_len=args.min_len):
        if args.unique:
            if s in seen:
                continue
            seen.add(s)
        print(s)


if __name__ == "__main__":
    main()
```

你可以直接拿系统里的任意可执行文件（例如 `/bin/ls`）试跑一下：

```bash
python3 mini_strings.py /bin/ls -m 8 -u | head -n 15
```

**要点解析**：
- `while chunk := f.read(CHUNK_SIZE):` 使用了 Python 3.8+ 的海象运算符（赋值表达式），每次仅读 4 KB，配合 `yield` 可以平稳扫完几个 GB 的固件镜像。
- `seen: set[str] = set()` 实现流式去重：边扫边记、边打边忘，既保证输出无重复，又不用等待文件全部扫描结束。
- `bytearray` 拼接字节后再 `.decode("ascii")` 比频繁拼接不可变 `str` 效率高得多——这是写二进制解析脚本的经典技巧。

</details>

<!-- NEXT_STEP_NAV_START -->
---

> ⬅️ 上一课：[Object-Oriented Programming（面向对象编程）](./10-cs50p-lecture-8-object-oriented-programming.md) ｜ 📖 [本课目录](./README.md) ｜ ➡️ 下一站：[主线推荐下一站](../02-cs50x-core/01-lecture-0-binary-and-scratch.md)

> [!TIP]
> **🧭 恭喜通关 0.1 Python 基础（CS50P）！**
>
> - **主线推荐下一站**：[进入 **0.2 计算机底层通识（CS50x 核心 4 讲）**，打通二进制、编译与内存指针概念](../02-cs50x-core/01-lecture-0-binary-and-scratch.md)
