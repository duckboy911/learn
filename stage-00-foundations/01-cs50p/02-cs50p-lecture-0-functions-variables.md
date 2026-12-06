# CS50P Lecture 0：函数与变量（Functions, Variables）

> 📍 **当前位置**：[首页](../../README.md) › [🧭 通关向导](../../LEARNING-PATH.md) › [阶段 0](../README.md) › [0.1 Python 基础（CS50P）](./README.md) › 第 2 / 11 课

> | 项目 | 内容 |
> | :--- | :--- |
> | **所属阶段** | [阶段 0：通用打底——Python、计算机通识与 Linux](../README.md) |
> | **所属课程** | [0.1 Python 基础 — Harvard CS50P](./README.md)（第 2 / 11 课） |
> | **原视频** | [CS50P - Lecture 0 - Functions, Variables（01:45:38）](https://www.youtube.com/watch?v=JP7ITIXGpHk&list=PLhQjrBD2T3817j24-GogXmWqO5Q5vYy0V&index=2) |
> | **官方讲义与习题** | [CS50P Lecture 0 Notes](https://cs50.harvard.edu/python/2022/notes/0/) ｜ [Problem Set 0](https://cs50.harvard.edu/python/2022/psets/0/) |
> | **前置知识** | 零基础可学，只需安装 Python 3 与任意文本编辑器（推荐 VS Code） |
> | **资料溯源** | 基于 Harvard CS50P Lecture 0 官方课程讲义与大纲系统编写 |

---

## 本节学习目标

学完这一课，你将能够：

1. 理解 Python 解释器（Interpreter）如何运行 `.py` 脚本，写出并执行你的第一个程序。
2. 掌握**函数（Function）**、**参数（Argument / Parameter）**与**返回值（Return Value）**的概念。
3. 熟练使用**变量（Variable）**、**注释（Comment）**与**伪代码（Pseudocode）**组织程序思路。
4. 掌握三大核心基础数据类型：**字符串（`str`）**、**整数（`int`）**与**浮点数（`float`）**的常用操作、格式化与类型转换。
5. 使用 `def` 自定义函数，理解**变量作用域（Scope）**以及 `main()` 入口习惯。

---

## 核心英文术语对照表

> [!NOTE]
> 逆向工程的官方文档、调试器报错和脚本工具全部使用英文术语。从第 0 阶段起就建议把英文原词和中文意思绑定记忆。

| 英文术语 | 中文含义 | 本课核心理解 |
| :--- | :--- | :--- |
| **Interpreter** | 解释器 | 逐行读取并执行 Python 源代码的程序（如 `python3`） |
| **Function** | 函数 | 封装了一段特定功能、可反复调用的代码块（如 `print()`、`input()`） |
| **Argument** | 实参（传入参数） | 调用函数时实际传进去的数据，例如 `print("hello")` 里的 `"hello"` |
| **Parameter** | 形参（定义参数） | 定义函数时声明的变量占位符，例如 `def hello(to):` 里的 `to` |
| **Return Value** | 返回值 | 函数执行结束后交回给调用者的结果（用 `return` 返回） |
| **Side Effect** | 副作用 | 函数除返回值外对外界产生的影响，如在屏幕打印文字、读写文件 |
| **Variable** | 变量 | 内存中保存数据的一个带名字的“容器” |
| **Syntax Error** | 语法错误 | 代码不符合语言语法规则（如漏写引号或括号），程序无法运行 |
| **Pseudocode** | 伪代码 | 用人类自然语言写出的程序逻辑步骤，用于编码前理清思路 |
| **String (`str`)** | 字符串 | 一串文本字符，用单引号 `'...'` 或双引号 `"..."` 包裹 |
| **Method** | 方法 | 归属于某类数据对象的专用函数，用点号调用，如 `name.strip()` |
| **Scope** | 作用域 | 变量能够被访问的有效范围（函数内定义的局部变量外部不可见） |

---

## 一、编写并运行你的第一个 Python 程序

Python 是一门**解释型语言**。你把人类可读的源代码写进扩展名为 `.py` 的纯文本文件，再交给命令行里的 `python3` 解释器去翻译执行。

```mermaid
flowchart LR
    A["源代码文件 hello.py"] --> B["Python 解释器 (python3)"]
    B --> C["词法/语法检查"]
    C --> D["编译为字节码并执行"]
    D --> E["终端输出: hello, world"]
```

### 1.1 创建 `hello.py`

在终端中新建文件 `hello.py`，写入下面这一行代码：

```python
# 调用内置函数 print，向终端输出字符串 "hello, world"
print("hello, world")
```

在 Linux / macOS 终端中运行：

```bash
python3 hello.py
```

输出：

```text
hello, world
```

### 1.2 函数、参数与副作用

在 `print("hello, world")` 这一行里：
- `print` 是 Python 自带的**内置函数（Built-in Function）**；
- 括号里的 `"hello, world"` 是传给它的**实参（Argument）**；
- 屏幕上出现文字 `hello, world`，这在计算机科学中叫做函数的**副作用（Side Effect）**。

### 1.3 什么是 Bug 与语法错误（Syntax Error）

如果你不小心少写了一个右括号：

```python
print("hello, world"
```

运行时 Python 会直接报错并指出错误行号：

```text
SyntaxError: '(' was never closed
```

这就是典型的 **Bug**（程序缺陷）中的 **Syntax Error（语法错误）**。调试（Debugging）的第一步，永远是**认真读完最后一行报错信息**。

---

## 二、变量（Variables）、用户输入与注释

只打印固定文字的程序太死板了。我们希望程序能向用户提问、记住用户的回答，再把回答拼进问候语里。

### 2.1 `input()` 与返回值（Return Value）

`input()` 函数不仅会打印提示语（副作用），还会等待用户敲完回车，然后把用户输入的内容作为**返回值**交还给程序。我们需要用**变量**把返回值接住：

```python
# 1. 询问用户姓名；"=" 在编程中不是数学里的“等于”，而是“赋值”（从右往左存）
name = input("What's your name? ")

# 2. 打印固定文本与变量内容
print("hello,")
print(name)
```

数据流动过程如下：

```text
  用户输入 "Alice" + 回车
           │
           ▼
   input("What's your name? ")  ──返回值──▶  赋值给变量 name
                                                  │
                                                  ▼
                                             内存中保存:
                                          name ──▶ "Alice"
```

### 2.2 注释（Comments）与伪代码（Pseudocode）

在 Python 中，`#` 后面的内容是注释，解释器会完全忽略它。CS50P 非常提倡在写代码前先用注释写**伪代码（Pseudocode）**拆解步骤：

```python
# 步骤 1：询问用户姓名
name = input("What's your name? ")

# 步骤 2：向用户打招呼
print("hello, " + name)
```

> [!TIP]
> **逆向视角衔接**：养成写注释的习惯对逆向极其重要。以后你在 Ghidra 或 IDA 里分析陌生二进制程序时，给反编译出的 `FUN_004011a0`、`local_18` 写注释和重命名变量，本质上就是在把机器代码“还原”成人类可读的伪代码。

---

## 三、深入理解字符串（`str`）与 `print` 参数

### 3.1 拼接字符串的多种写法

如果想把 `"hello, "` 和 `name` 打印在同一行，常见有三种写法：

```python
name = input("What's your name? ")

# 写法 1：使用 + 号拼接（只能把字符串和字符串拼在一起，不会自动加空格）
print("hello, " + name)

# 写法 2：给 print 传入多个参数（print 会自动在参数之间插入一个空格！）
print("hello,", name)

# 写法 3（最推荐）：f-string（格式化字符串，在引号前加 f，大括号内写变量或表达式）
print(f"hello, {name}")
```

### 3.2 `print()` 的具名参数（Named Parameters）

查阅 Python 官方文档，你会看到 `print` 的完整函数签名：

```python
print(*objects, sep=' ', end='\n', file=None, flush=False)
```

- `*objects`：可以传入任意多个位置参数（Positional Parameters）；
- `sep=' '`：多个参数之间的分隔符，默认是一个空格 `' '`；
- `end='\n'`：打印结束后的结尾字符，默认是换行符 `'\n'`。

我们可以覆盖这些默认值来精细控制输出格式：

```python
name = input("What's your name? ")

# 将 end 改为空字符串，取消自动换行
print("hello, ", end="")
print(name)

# 修改分隔符 sep，例如用 "???" 连接两个参数
print("hello,", name, sep="???")
```

### 3.3 引号冲突与转义字符（Escaping）

如果字符串内容本身包含双引号，直接嵌套会导致语法错误。有两种解决方式：

```python
# 方法 1：外层用单引号，内层用双引号（反之亦然）
print('hello, "friend"')

# 方法 2：使用反斜杠 \ 进行转义（Escape Character）
print("hello, \"friend\"")
```

### 3.4 字符串内置方法（String Methods）与链式调用

用户的输入往往不规范，例如多打了前后空格或大小写混乱（`"   david malan   "`）。Python 的 `str` 类型自带大量实用**方法（Methods）**：

```python
# 一步步清洗用户输入
name = input("What's your name? ")

# 去除字符串首尾的空白字符（空格、制表符、换行符）
name = name.strip()

# 将每个单词的首字母转为大写（注意：capitalize() 只把整句第一个字母大写）
name = name.title()

print(f"hello, {name}")
```

更简洁的 Python 惯用法是**链式调用（Method Chaining）**，从左向右依次执行：

```python
# 直接在 input() 返回的字符串上连续调用 strip() 和 title()
name = input("What's your name? ").strip().title()

# 用 split(" ") 按空格拆分成多个部分，并解包赋值给 first 和 last
first, last = name.split(" ")

print(f"hello, {first}")
```

> [!WARNING]
> **常见坑点 1（字符串不可变性）**：`name.strip()` **不会**原地修改 `name` 本身，而是返回一个去掉空格后的**新字符串**。如果你只写 `name.strip()` 却忘了写 `name = name.strip()`，原变量不会发生任何变化！
>
> **常见坑点 2（`split` 解包报错）**：上面 `first, last = name.split(" ")` 假设用户恰好输入了 2 个词。如果用户只输入 1 个词或 3 个词，程序会抛出 `ValueError`（我们在第 3 讲 Exceptions 会专门学习如何安全捕获）。

---

## 四、整数（`int`）与交互式计算器

接下来在 CS50P 里会新建一个 `calculator.py`，演示数字运算和类型转换。

### 4.1 为什么 `input()` 相加会变成 `"12"`？

先看一段新手 100% 踩过的坑：

```python
x = input("What's x? ")  # 假设用户输入 1
y = input("What's y? ")  # 假设用户输入 2

z = x + y
print(z)                 # 输出居然是 12，而不是 3！
```

原因在于：**`input()` 永远返回字符串（`str`）**。对两个字符串使用 `+`，执行的是**文本拼接**而非数学加法。

### 4.2 使用 `int()` 进行类型转换（Type Conversion）

我们需要用 `int()` 把数字字符串转换成真正的整数（`int`）：

```python
# 嵌套函数调用：先执行内层的 input()，再把返回值立刻传给外层的 int()
x = int(input("What's x? "))
y = int(input("What's y? "))

print(x + y)
```

Python 常见算术运算符速查：

| 运算符 | 含义 | 示例 | 结果 |
| :---: | :--- | :--- | :--- |
| `+` / `-` | 加 / 减 | `5 + 3` | `8` |
| `*` | 乘 | `4 * 2` | `8` |
| `/` | 浮点除法（永远返回 `float`） | `6 / 2` | `3.0` |
| `//` | 整除（向下取整） | `7 // 2` | `3` |
| `%` | 取模 / 求余（Modulo） | `7 % 2` | `1` |
| `**` | 幂运算 | `2 ** 8` | `256` |

> [!TIP]
> **逆向视角衔接**：在逆向工程里，`int()` 还有一个极常用的隐藏技能——**进制转换**！传入第二个参数 `base` 即可把十六进制或二进制字符串转成整数：
> ```python
> addr = int("0x401000", 16)  # 4198400
> byte = int("01000001", 2)   # 65 (ASCII 'A')
> print(f"十六进制输出: {byte:#x}")  # 0x41
> ```
> 写 CTF 解密脚本、算内存偏移（offset）时几乎每天都会用到。

### 4.3 可读性胜过炫技（Readability Wins）

你甚至可以把整个计算器压缩成一行：

```python
print(int(input("What's x? ")) + int(input("What's y? ")))
```

虽然合法，但**可读性极差**。CS50P 强调一条核心工程准则：代码不仅是写给机器跑的，更是写给未来的自己和协作者读的——适当拆分清晰命名的中间变量，比强行写成一行高明得多。

---

## 五、浮点数（`float`）、四舍五入与数字格式化

如果需要处理小数，就把 `int()` 换成 `float()`：

```python
x = float(input("What's x? "))
y = float(input("What's y? "))

# round(number[, ndigits])：不传第二参数则四舍五入为最接近的整数
z = round(x + y)

# :, 格式化规范：自动添加千位分隔符（如 1,000）
print(f"{z:,}")
```

再看除法精度控制——有两种常用方式保留 2 位小数：

```python
x = float(input("What's x? "))  # 例如输入 2
y = float(input("What's y? "))  # 例如输入 3

# 方式 1：用 round(值, 小数位数) 在数值层面舍入
z = round(x / y, 2)
print(z)          # 0.67

# 方式 2：保留原始精度，只在 f-string 输出时按 .2f 格式化
z_raw = x / y
print(f"{z_raw:.2f}")  # 0.67
```

> [!NOTE]
> Python 中的 `int` 没有固定上限（支持任意精度大整数，不会像 C 语言那样 32/64 位整数溢出）；而 `float` 遵循 IEEE-754 双精度浮点数标准，**存在精度上限**（例如 `0.1 + 0.2 == 0.30000000000000004`）。这一点我们会在阶段 0.2（CS50x）和阶段 1（C 语言）深入底层二进制表示。

---

## 六、自定义函数（`def`）、作用域与返回值

当一段逻辑需要重复使用，或者程序变长时，我们用关键字 `def`（define）定义自己的函数。

### 6.1 定义函数与默认参数值

```python
# 定义函数 hello，形参 to 的默认值为 "world"
def hello(to="world"):
    # 注意：函数体必须统一缩进 4 个空格！
    print("hello,", to)


# 不传参数时，to 自动取默认值 "world"
hello()  # 输出: hello, world

name = input("What's your name? ")
# 传入实参 name，覆盖默认值
hello(name)
```

### 6.2 `main()` 惯例：解决“先调用后定义”问题

Python 解释器从上到下顺序读取代码。如果你在文件顶部就调用还没定义的函数 `hello()`，会触发 `NameError`。

为了把程序主逻辑清晰地放在文件最上方，工程上普遍采用 `main()` 入口模式：

```python
def main():
    name = input("What's your name? ")
    hello(name)


def hello(to="world"):
    print("hello,", to)


# 此时 main 和 hello 都已经定义完毕，再从顶部启动程序
main()
```

### 6.3 作用域（Scope）与 `return` 返回值

在函数内部创建的变量，属于**局部变量（Local Variable）**，只存在于该函数执行期间。函数外无法直接访问它！

正确的数据传递方式不是强行跨函数抢变量，而是通过**参数传入 + `return` 返回**：

```python
def main():
    x = int(input("What's x? "))
    print("x squared is", square(x))


def square(n):
    # 使用 return 将计算结果交还给调用者 main()
    # 等价写法：n * n、n ** 2 或 pow(n, 2)
    return n * n


main()
```

对比函数调用时的调用栈与数据流：

```text
  main()                              square(n)
  ┌─────────────────────────┐         ┌──────────────────────┐
  │ x = 5                   │         │                      │
  │ 调用 square(5) ─────────┼──传参──▶│ n = 5                │
  │                         │         │ 计算 n * n = 25      │
  │ 收到结果 25 ◀───────────┼─return──│ return 25            │
  │ print("x squared is",25)│         └──────────────────────┘
  └─────────────────────────┘
```

> [!TIP]
> **逆向视角衔接**：请牢记上面这张图！当你学到阶段 2（x86-64 汇编）时，会发现这张图几乎就是底层 CPU 执行 `call square` 和 `ret` 的真实写照——调用者把参数放进寄存器（如 `RDI`），跳进被调函数；被调函数算完把返回值放进 `RAX` 寄存器，再通过 `ret` 返回给调用者。同时，为什么 `n` 离开 `square` 就消失？因为它存在函数专属的**栈帧（Stack Frame）**里，函数返回时栈帧就被回收了！

---

## 七、课后动手小练习

请务必亲手打开终端敲代码跑通，再点开参考答案核对。

### 练习 1：室内声量转换器（Indoor Voice，改编自 CS50P PSet 0）
编写程序 `indoor.py`：提示用户输入一句英文，将所有大写字母全部转为小写并去除首尾多余空格后输出。

<details>
<summary>点击查看参考答案与解析</summary>

```python
def main():
    text = input("Enter text: ").strip().lower()
    print(text)


main()
```

**要点解析**：`str.lower()` 返回全小写副本，配合 `.strip()` 形成链式调用。类似地，`str.replace(" ", "...")` 可以实现 CS50P 同期的 *Playback Speed* 习题（把空格替换为省略号）。

</details>

### 练习 2：小费计算器（Tip Calculator，改编自 CS50P PSet 0）
补全下方程序，使其输入 `$50.00` 和 `15%` 时输出 `Leave $7.50`：

```python
def main():
    dollars = dollars_to_float(input("How much was the meal? "))
    percent = percent_to_float(input("What percentage would you like to tip? "))
    tip = dollars * percent
    print(f"Leave ${tip:.2f}")


def dollars_to_float(d):
    # TODO: 去掉开头的 "$" 并转为 float
    pass


def percent_to_float(p):
    # TODO: 去掉结尾的 "%"、转为 float 并除以 100
    pass


main()
```

<details>
<summary>点击查看参考答案与解析</summary>

```python
def main():
    dollars = dollars_to_float(input("How much was the meal? "))
    percent = percent_to_float(input("What percentage would you like to tip? "))
    tip = dollars * percent
    print(f"Leave ${tip:.2f}")


def dollars_to_float(d):
    # removeprefix("$") 仅移除开头单个 "$" 前缀（Python 3.9+），比 replace/lstrip 更精准
    return float(d.strip().removeprefix("$"))


def percent_to_float(p):
    return float(p.strip().removesuffix("%")) / 100


main()
```

**要点解析**：`removeprefix()` / `removesuffix()`（Python 3.9+）比 `replace()` 更安全，能清晰表达只剥离前后缀的意图。

</details>

### 练习 3：逆向热身——内存地址偏移计算器
在逆向分析中，经常已知基地址（Base Address，如 `0x400000`）和偏移量（Offset，如 `0x11a5`），需要算出目标绝对地址。请写一个函数 `calc_addr(base_hex, offset_hex)`，接收两个十六进制字符串，返回大写的十六进制结果字符串（例如 `"0x4011A5"`）。

<details>
<summary>点击查看参考答案与解析</summary>

```python
def main():
    base = input("Base address (hex, e.g. 0x400000): ").strip()
    offset = input("Offset (hex, e.g. 0x11a5): ").strip()
    print("Target address:", calc_addr(base, offset))


def calc_addr(base_hex, offset_hex):
    # int(s, 16) 可自动兼容带 "0x" 和不带 "0x" 的十六进制字符串
    target = int(base_hex, 16) + int(offset_hex, 16)
    # :X 表示大写十六进制格式化，手动加 "0x" 前缀避免 "0X"
    return f"0x{target:X}"


main()
```

**要点解析**：如果你用 `f"{target:#X}"`，前缀会变成大写 `0X`；因此逆向脚本里常用 `f"0x{target:X}"` 或 `f"0x{target:08x}"`（固定 8 位补零对齐）。

</details>

<!-- NEXT_STEP_NAV_START -->
---

> ⬅️ 上一课：[Python 入门导论与本地环境搭建](./01-cs50p-introduction.md) ｜ 📖 [本课目录](./README.md) ｜ ➡️ 下一课：[Conditionals（条件语句）](./03-cs50p-lecture-1-conditionals.md)
