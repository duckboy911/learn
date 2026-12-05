# CS50P - Lecture 3 - Exceptions（异常处理）

> 📍 **当前位置**：[首页](../../README.md) › [🧭 通关向导](../../LEARNING-PATH.md) › [阶段 0](../README.md) › [0.1 Python 基础（CS50P）](./README.md) › 第 5 / 11 课

> | 项目 | 内容 |
> | :--- | :--- |
> | **所属阶段** | [阶段 0：通用打底——Python、计算机通识与 Linux](../README.md) |
> | **所属课程** | [0.1 Python 基础 — Harvard CS50P](./README.md)（第 5 / 11 课） |
> | **原视频/课程链接** | [CS50P - Lecture 3 - Exceptions（44:36）](https://www.youtube.com/watch?v=LW7g1169v7w&list=PLhQjrBD2T3817j24-GogXmWqO5Q5vYy0V&index=5) |
> | **官方参考资料** | [CS50P Lecture 3 Notes](https://cs50.harvard.edu/python/2022/notes/3/) ｜ [Problem Set 3](https://cs50.harvard.edu/python/2022/psets/3/) ｜ [Python Errors and Exceptions](https://docs.python.org/3/tutorial/errors.html) |
> | **前置知识** | 已学习 CS50P Lecture 0–2（函数与变量、条件判断、`while`/`for` 循环与字符串格式化） |
> | **资料溯源** | 基于 Harvard CS50P Lecture 3 官方课程讲义（Notes 3）与 Python 官方异常文档系统编写 |

---

## 本节学习目标

学完这一课，你将能够：

1. 清晰区分**语法错误（`SyntaxError`）**与**运行时错误（Runtime Error）**，并学会从 Python 报错回溯栈（Traceback）中快速定位出错文件、行号与原因。
2. 熟练使用 `try`、`except` 与 `else` 捕获并处理特定异常（如 `ValueError`），同时理解赋值语句自右向左求值导致的 `NameError` 根源。
3. 将 `try / except / else` 与 `while True` 循环结合，编写出遇到非法输入时不会崩溃、而是优雅重试的**防御性程序**。
4. 掌握将输入校验逻辑封装为通用函数 `get_int(prompt)` 的重构思路，并灵活运用 `return`、`pass` 以及 `raise` 控制异常流。

---

## 核心英文术语对照表

> [!NOTE]
> 在 Python 开发、Linux 调试以及后续二进制逆向分析中，报错信息与异常机制的术语全部为英文。请务必把每个英文关键词和其背后的运行机制绑定记忆。

| 英文术语 | 中文含义 | 本课核心理解 |
| :--- | :--- | :--- |
| **Exception** | 异常 | 程序运行期间发生的意外问题，若未处理会导致程序中断并报错 |
| **SyntaxError** | 语法错误 | 代码违反 Python 语法规则（如漏写引号或括号），解释器在运行前即拒绝执行 |
| **Runtime Error** | 运行时错误 | 语法完全正确，但在执行过程中因意外输入或非法操作触发的错误 |
| **Traceback** | 错误回溯栈 | 异常发生时 Python 打印的调用链路报告，最底行指明异常类型与具体原因 |
| **ValueError** | 值错误 | 传入函数的参数类型正确但内容无法解析，如 `int("cat")` |
| **NameError** | 名称错误 | 尝试读取一个尚未定义或尚未成功赋值的变量名，如 `name 'x' is not defined` |
| **Error Handling** | 错误处理 | 预判潜在故障并用代码拦截、兜底或恢复的编程机制 |
| **`try` / `except`** | 尝试 / 捕获块 | 将可能出错的代码放入 `try`，在 `except` 中针对指定异常执行补救措施 |
| **`else` (in `try`)** | 无异常执行块 | 紧跟在 `except` 之后，仅当 `try` 块**完全没有抛出异常**时才会执行 |
| **`pass`** | 空操作占位语句 | 语法上占位但什么都不做的关键字，常用于在 `except` 中静默忽略异常 |
| **Defensive Programming** | 防御性编程 | 永远假设外部输入不可信，主动校验边界并处理异常的工程思维 |
| **`raise`** | 主动抛出异常 | 程序员根据业务逻辑主动触发一个异常对象，通知上层调用者出错 |

---

## 一、什么是异常（Exceptions）：语法错误 vs 运行时错误

在前面三节课里，我们写出的程序都在“理想世界”里运行：程序问用户一个数字，用户就乖乖输入 `50`。但真实世界从不按剧本走——用户可能手抖输成单词 `"cat"`，可能什么都不输入直接敲回车，甚至恶意输入超长乱码。

在编程中，**异常（Exceptions）**指的是代码里出了岔子，导致程序无法按正常流程继续执行。要真正驾驭异常，首先要分清两大类完全不同的错误：**语法错误（Syntax Errors）**与**运行时错误（Runtime Errors）**。

### 1.1 语法错误（`SyntaxError`）：起跑前就被裁判吹停

让我们先复现 CS50P Lecture 3 开场的经典演示。在终端中创建文件 `hello.py`，**故意漏写右边的双引号**：

```python
# 故意省略结尾的双引号，制造一个语法错误
print("hello, world)
```

在终端中运行它：

```bash
python3 hello.py
```

终端输出（以 Python 3.12 为例）：

```text
  File "hello.py", line 2
    print("hello, world)
          ^
SyntaxError: unterminated string literal (detected at line 2)
```

> **新手读报错三步法**：面对英文报错不要慌，养成自下而上阅读的习惯：
> 1. **看最后一行**：`SyntaxError: unterminated string literal`——类型是语法错误，原因是“未闭合的字符串字面量”。
> 2. **看文件与行号**：`File "hello.py", line 2`——精准锁定出事文件与代码行。
> 3. **看脱字符箭头 `^`**：它指向漏掉配对引号的字符串起点附近，提醒你检查这一行（有时也可能是上一行漏了括号）。

**核心特征**：`SyntaxError` 是**程序员自己写错代码**造成的。Python 在真正执行第一行指令前，会先把整份 `.py` 文件扫一遍做语法检查；只要语法不合法，程序压根不会启动。因此，`SyntaxError` **无法也不应该**靠 `try / except` 去“兜底”，唯一的解法就是老老实实回去修代码！

### 1.2 运行时错误（Runtime Errors）：语法全对，运行翻车

再看第二种截然不同的错误。创建新文件 `number.py`，编写如下代码：

```python
# 提示用户输入一个内容，尝试将其转为整数后存入变量 x
x = int(input("What's x? "))

# 使用 f-string（格式化字符串字面量）将变量 x 的值插值到花括号中并输出
print(f"x is {x}")
```

这里的 `f"x is {x}"` 中的前缀 `f` 告诉 Python：不要把 `{x}` 当作普通花括号文字打印，而是把变量 `x` 的真实值**插值（Interpolate）**进去。

这份代码在语法上无懈可击。先用正常输入 `50` 测试：

```bash
python3 number.py
```

```text
What's x? 50
x is 50
```

一切顺利。现在再运行一次，但这一次我们故意输入 `"cat"`：

```bash
python3 number.py
```

```text
What's x? cat
Traceback (most recent call last):
  File "number.py", line 2, in <module>
    x = int(input("What's x? "))
ValueError: invalid literal for int() with base 10: 'cat'
```

如果你什么都不打、直接按回车，同样会触发崩溃：

```text
What's x? 
Traceback (most recent call last):
  File "number.py", line 2, in <module>
    x = int(input("What's x? "))
ValueError: invalid literal for int() with base 10: ''
```

哪怕输入的是小数 `3.14`，`int()` 也照样翻车：

```text
What's x? 3.14
Traceback (most recent call last):
  File "number.py", line 2, in <module>
    x = int(input("What's x? "))
ValueError: invalid literal for int() with base 10: '3.14'
```

仔细读最后一行报错：`ValueError: invalid literal for int() with base 10: 'cat'`。意思是：`int()` 函数默认按十进制（base 10）把字符串解析成整数，但 `'cat'`、空字符串 `''`、带小数点的 `'3.14'` 都不是合法的十进制整数字面量，因此 Python 在**运行期间**抛出了 `ValueError` 并强制终止了程序。

### 1.3 防御性编程（Defensive Programming）思维

把刚才的程序交给普通用户，只要对方不小心多敲了一个字母，满屏红色的 `Traceback` 就会把用户吓坏，甚至导致程序里还没保存的工作全部丢失。

因此，专业程序员必须具备**防御性编程（Defensive Programming）**意识：**永远不要假设用户会按你的预期输入数据**。既然我们无法控制用户的键盘，就必须在代码里主动构建**错误处理（Error Handling）**防线。

> [!TIP]
> **逆向视角衔接**：在二进制逆向工程与漏洞挖掘领域，“外部输入永远不可信”是一条铁律。Python 在 `int("cat")` 失败时会安全地抛出 `ValueError` 并停下来；但在没有自动异常保护的 C/C++ 二进制程序里，如果不对用户输入、文件头字段或网络报文做防御性校验，轻则引发 CPU 硬件异常（如 Linux 下的 `SIGSEGV` 段错误直接崩溃），重则演变成整数溢出、缓冲区溢出等高危漏洞。此外，你在后续编写批量分析几千个二进制样本的 Python 脚本时，只要有一个文件格式损坏没做异常捕获，跑了一整晚的脚本就会半途报废。

---

## 二、用 `try` 与 `except` 捕获异常——以及隐藏的 `NameError` 陷阱

在 Python 中，拦截运行时异常最核心的一对关键字是 **`try`** 和 **`except`**。它们的直白含义是：“**先尝试（`try`）执行这段可能会出事的代码；如果真的发生了某类异常（`except`），就别崩溃，转而执行我的补救方案**。”

### 2.1 `try / except` 的初版写法

修改 `number.py`，把可能出错的代码放进 `try` 块中，并在 `except ValueError:` 块中向用户打印友好提示：

```python
# 尝试执行可能触发异常的代码块
try:
    x = int(input("What's x? "))
    print(f"x is {x}")
# 仅当 try 块中发生 ValueError 时，才会跳转到这里执行
except ValueError:
    print("x is not an integer")
```

分别输入 `50` 和 `cat` 进行测试：

```bash
python3 number.py
```

```text
What's x? 50
x is 50
```

```bash
python3 number.py
```

```text
What's x? cat
x is not an integer
```

这一次，程序没有吐出令人恐惧的 `Traceback`，而是温和地告诉用户 `"x is not an integer"` 后优雅退出。

### 2.2 最佳实践：最小化 `try` 代码块范围

上面的写法虽然能跑，但还不够专业。仔细观察 `try:` 里面放了两行代码：

1. `x = int(input("What's x? "))` —— 真正可能触发 `ValueError` 的高危语句；
2. `print(f"x is {x}")` —— 只是打印一句话，几乎不可能触发 `ValueError`。

工程实践有一条黄金原则：**`try` 代码块里应该只放“最少数量、确实可能触发该异常”的代码行**。如果把几十行代码一股脑塞进一个大 `try` 里，一旦某一行无关代码意外抛出了同类型异常，它会被笼统地吞进同一个 `except` 里，让你排查 bug 时一头雾水。

于是我们自然会想到把 `print(f"x is {x}")` 移出 `try` 块，像下面这样写：

```python
# 尝试缩小 try 块的范围（注意：这段代码隐藏着一个经典的 NameError 坑！）
try:
    x = int(input("What's x? "))
except ValueError:
    print("x is not an integer")

# 将打印语句移到 try/except 外部
print(f"x is {x}")
```

### 2.3 意外触发的新坑：`NameError` 从何而来？

用 `50` 测试上面的代码，一切正常。但是，一旦输入 `"cat"`，程序竟然**又崩溃了**，而且报了一个全新的错误！

```bash
python3 number.py
```

```text
What's x? cat
x is not an integer
Traceback (most recent call last):
  File "number.py", line 8, in <module>
    print(f"x is {x}")
NameError: name 'x' is not defined
```

明明已经写了 `x = ...`，为什么 Python 居然说 **`NameError: name 'x' is not defined`**（变量 `x` 未定义）？

秘密藏在赋值语句的**求值顺序（Order of Operations）**里。在 Python 中，赋值语句 `变量 = 表达式` 永远是**先算等号右边，成功后再绑定到等号左边的变量名上**。我们用下面这张执行时序图一步步拆解输入 `"cat"` 时到底发生了什么：

```text
执行语句：  x  =  int(  input("What's x? ")  )
            ▲      ▲            ▲
            │      │            └─ 第 1 步：调用 input()，返回字符串 "cat"
            │      │
            │      └────────────── 第 2 步：调用 int("cat")，解析失败！
            │                               💥 立刻抛出 ValueError，中止本行执行！
            │
            └───────────────────── 第 3 步（被跳过！）：赋值操作 "x = ..." 从未执行，
                                            内存中根本没有创建名为 x 的变量！

随后流程跳转到 except ValueError:
  ├─ 打印 "x is not an integer"
  └─ except 块结束，程序继续向下执行第 8 行：print(f"x is {x}")
       └─ 查找变量 x -> 内存里压根找不到 x -> 💥 抛出 NameError!
```

看懂了这张图，你就彻底看透了 `NameError` 的本质：并不是你的变量名拼错了，而是 **`int("cat")` 在赋值完成前就中途抛了异常**，导致变量 `x` 从来没有机会诞生！

> [!WARNING]
> **常见坑点与避坑指南**：
> 1. **警惕“半截赋值”引发的 `NameError`**：永远不要在 `except` 块之后，直接假设 `try` 块里的变量赋值一定成功了。只要 `try` 中途跳出，后续代码使用该变量就会触发 `NameError`。
> 2. **严禁滥用裸 `except:`（Bare Except）**：很多初学者图省事，喜欢不写异常名、直接写成 `except:`。这是一个极危险的坏习惯！裸 `except:` 会把**所有**异常一网打尽——包括你把变量名拼错导致的 `NameError`、甚至你在终端按 `Ctrl + C` 想强行停止程序时触发的 `KeyboardInterrupt`！结果就是程序藏着 bug 却毫无提示，或者陷入死循环关都关不掉。请始终显式指明要捕获的异常类型，例如 `except ValueError:`。

---

## 三、引入 `else` 与 `while True` 循环：优雅地反复提示

怎样才能同时做到两件事——既让 `try` 块只包住最精简的那一行 `x = int(...)`，又保证只有赋值成功时才去打印 `x`？Python 为 `try / except` 准备了绝配搭档：**`else`**。

### 3.1 `try ... except ... else` 的执行规则

把 `print(f"x is {x}")` 放进 `else:` 代码块里，修改 `number.py`：

```python
# try 块里只放真正可能触发 ValueError 的那一行
try:
    x = int(input("What's x? "))
# 如果 try 块抛出 ValueError，走这条分支
except ValueError:
    print("x is not an integer")
# 如果 try 块顺顺利利、没有抛出任何异常，才走这条分支
else:
    print(f"x is {x}")
```

注意这里的 `else` **不是**配给 `if` 的，而是配给 `try` 的！它的语义非常直觉：
- 如果 `try` 失败并触发 `ValueError` → 执行 `except` 块，**跳过 `else` 块**；
- 如果 `try` 成功、没有任何异常 → 跳过 `except` 块，**执行 `else` 块**。

测试两种输入：

```bash
python3 number.py
```

```text
What's x? 50
x is 50
```

```bash
python3 number.py
```

```text
What's x? cat
x is not an integer
```

这一次，既守住了最小化 `try` 块的最佳实践，又彻底杜绝了 `NameError`！

### 3.2 结合 `while True` 与 `break`：耐心地反复重问

站在用户体验的角度审视上面的程序，它其实还有点“没礼貌”：用户不小心打错一次，程序甩下一句 `"x is not an integer"` 就直接退出了，逼着用户自己重新敲命令运行脚本。

更好的交互方式是：结合上一课（Lecture 2）学过的 **`while True` 无限循环**，只要用户输错就礼貌提醒并继续重问，直到用户给出合法整数，再在 `else` 块中用 **`break`** 跳出循环！

先通过下面这张控制流图，直观理清循环与异常分支是如何咬合运转的：

```mermaid
flowchart TD
    A["进入 while True 循环"] --> B["执行 try: 读取输入并尝试 int() 转换"]
    B --> C{"是否触发 ValueError?"}
    C -->|"触发 ValueError"| D["进入 except ValueError 块"]
    D --> E["输出错误提示: x is not an integer"]
    E --> A
    C -->|"转换成功，无异常"| F["进入 else 块"]
    F --> G["执行 break 跳出 while 循环"]
    G --> H["打印最终结果: x is {x}"]
```

对照流程图，编写完整的 `number.py`：

```python
# 开启无限循环，持续向用户索要输入，直到合法为止
while True:
    try:
        # 尝试读取输入并转换为十进制整数
        x = int(input("What's x? "))
    except ValueError:
        # 转换失败：告知用户原因，然后回到 while True 顶部重新询问
        print("x is not an integer")
    else:
        # 转换成功：说明 x 已经安全赋值，跳出循环
        break

# 能执行到这里，一定是因为上面走了 break，所以变量 x 必然已定义且是合法整数
print(f"x is {x}")
```

运行测试一次连续输错多次的场景：

```bash
python3 number.py
```

```text
What's x? cat
x is not an integer
What's x? 
x is not an integer
What's x? 3.14
x is not an integer
What's x? 50
x is 50
```

无论用户输 `"cat"`、敲空回车还是输小数 `"3.14"`，程序都会稳稳接住并耐心重问，直到收到整数 `50` 才走 `else: break`，最后安全打印 `x is 50`。而且因为只有 `break` 这一条出口，循环外的 `print(f"x is {x}")` 百分百不会再报 `NameError`！

> [!TIP]
> **逆向视角衔接**：上面那张 `try / except / else` 的控制流图（Control Flow Graph, CFG），在底层逆向中同样非常重要。当你以后用 IDA Pro 或 Ghidra 反编译 C++ 或 Windows 程序时，会遇到编译器生成的异常处理机制——比如 Windows 下的 **SEH（Structured Exception Handling，结构化异常处理）** 或 Linux 下的 **C++ 栈展开（Stack Unwinding）**。反编译器画出的控制流图同样分为“正常路径”和“异常处理分支（Exception Handler）”，甚至有些加壳软件或恶意程序会故意触发异常（如除零或非法内存访问），借机跳转到隐藏在 `Handler` 里的真正核心逻辑来对抗逆向分析！

---

## 四、封装成可复用函数 `get_int()` 与持续重构

在真实项目里，要求用户输入一个整数是非常高频的需求。如果每次需要整数都把上面 8 行 `while True / try / except / else` 复制粘贴一遍，代码很快就会变得臃肿难看。

在 Lecture 3 中，David Malan 示范了教科书级别的**渐进式重构（Refactoring）**：把输入校验封装成一个独立函数 `get_int()`，然后一版一版打磨，直到代码既简洁又优雅。我们跟着完整走一遍这 4 个演进版本。

### 4.1 版本 1：抽象为 `get_int()` 函数

先把整个循环放进自定义函数 `get_int()` 中，并在循环结束后通过 `return x` 把合法整数交还给 `main()`：

```python
def main():
    # main 函数只需要关心“拿到一个整数 x 并打印”，无需操心校验细节
    x = get_int()
    print(f"x is {x}")


def get_int():
    while True:
        try:
            x = int(input("What's x? "))
        except ValueError:
            print("x is not an integer")
        else:
            # 转换成功后先跳出循环
            break
    # 把合法整数返回给调用者 main()
    return x


# 启动程序入口
main()
```

这种封装体现了计算机科学中最重要的思想之一——**抽象（Abstraction）**：`main()` 的核心逻辑立刻浓缩成了清清爽爽的两行。

### 4.2 版本 2：用 `return` 直接替代 `break`

仔细看版本 1 的最后四行：先在 `else` 里 `break` 跳出循环，紧接着下一行立刻 `return x`。其实，**`return` 本身就比 `break` 更强——它会立刻结束整个函数并返回值，自然也就跳出了循环！**

因此可以把 `break` 删掉，直接在 `else` 中返回 `x`：

```python
def main():
    x = get_int()
    print(f"x is {x}")


def get_int():
    while True:
        try:
            x = int(input("What's x? "))
        except ValueError:
            print("x is not an integer")
        else:
            # return 既终止循环，又把整数 x 交还给调用者
            return x


main()
```

### 4.3 版本 3：进一步精简——直接在 `try` 中 `return`

还能更简洁吗？看变量 `x`：它在 `try` 里被赋值后，在 `else` 里原封不动就被 `return` 走了，甚至没有多做任何一次运算。我们可以直接省掉临时变量 `x` 和 `else` 分支：

```python
def main():
    x = get_int()
    print(f"x is {x}")


def get_int():
    while True:
        try:
            # 先算 int(input(...))；成功就直接返回，失败则立刻跳入 except 而不执行 return
            return int(input("What's x? "))
        except ValueError:
            print("x is not an integer")


main()
```

为什么这样写**依然遵守**“最小化 `try` 范围”的原则？因为 `return` 本身不会触发 `ValueError`；真正执行的表达式仍然只有 `int(input("What's x? "))` 这唯一一句！如果 `int(...)` 失败，异常会在 `return` 生效前直接跳往 `except ValueError:`，下一次循环继续重问；如果成功，函数当场干净利落地返回结果。

---

## 五、`pass` 静默忽略、参数化 `prompt` 与进阶补充

经过 3 次打磨，代码已经非常精炼了。但在真实场景中，还有两个可以进一步提升的细节：**提示信息要不要一直刷屏**，以及**提问文案能不能由调用者决定**。

### 5.1 使用 `pass` 静默忽略异常

有时你并不想在用户每次输错时都反复打印 `"x is not an integer"` 刷屏，而是希望像某些命令行工具一样，**安静地重新抛出原问题**，让用户再输一次。

如果你直接把 `except ValueError:` 下面的 `print(...)` 删掉，留空行运行，Python 会立刻报 `IndentationError: expected an indented block`（语法上 `:` 后面必须有缩进语句）。这时，Python 专门提供了一个“什么都不做，仅用来语法占位”的关键字——**`pass`**：

```python
def main():
    x = get_int()
    print(f"x is {x}")


def get_int():
    while True:
        try:
            return int(input("What's x? "))
        except ValueError:
            # 捕获到 ValueError 后不做任何输出，静默进入下一轮循环重新提问
            pass


main()
```

运行效果非常干脆：

```bash
python3 number.py
```

```text
What's x? cat
What's x? dog
What's x? 50
x is 50
```

> **什么时候打印提示，什么时候用 `pass`？**
> - 给普通用户做复杂表单校验时，明确指出错在哪里（例如“请输入 1–65535 之间的端口号”）更友好；
> - 做极简命令行交互，或者在批处理脚本里明确打算跳过不符合格式的噪声行时，用 `pass` 更清爽。

### 5.2 把硬编码提示语抽离为形参 `prompt`

回看上面的 `get_int()`，它还存在最后一个明显缺陷：问题文案 `"What's x? "` 被**写死（Hard-coded）**在了函数内部！如果 `main()` 今天想问 `"What's y? "` 或者 `"Port number: "`，这个 `get_int()` 就没法直接复用了。

终极重构方案是给 `get_int` 加上一个**形参（Parameter）** `prompt`，由调用者 `main()` 传入想显示的提示语，彻底实现调用者与工具函数的**解耦（Decoupling）**：

```python
def main():
    # 由调用者决定提示语内容，同一个 get_int 可在不同场景无限复用
    x = get_int("What's x? ")
    print(f"x is {x}")


def get_int(prompt):
    # prompt 接收调用者传来的提示字符串，不再把文案写死在函数内部
    while True:
        try:
            return int(input(prompt))
        except ValueError:
            pass


main()
```

现在如果你想让用户输入两个数 `x` 和 `y` 做加法，只需要在 `main()` 里调用两次：`x = get_int("What's x? ")` 和 `y = get_int("What's y? ")`，`get_int` 一行代码都不用改！这就是高质量函数设计的魅力。

### 5.3 进阶拓展：主动抛出异常 `raise` 与常见内置异常速查

在 Lecture 3 结尾，课程也引出了另一个重要关键字：**`raise`**。前面我们一直在**被动捕获** Python 抛出的异常；而当你编写自己的工具函数、解析器或库时，如果发现了不符合逻辑的输入（例如年龄为负数、文件头魔数不对），也可以用 `raise` **主动抛出异常**，把错误明确地汇报给调用方：

```python
def parse_port(text):
    # 先尝试转为整数（若非数字会自动触发 ValueError）
    port = int(text)
    # 端口号合法范围为 1 ~ 65535；若越界则主动抛出 ValueError 并附带说明
    if port < 1 or port > 65535:
        raise ValueError(f"port out of range: {port}")
    return port


# 测试捕获我们主动抛出的异常
try:
    p = parse_port("99999")
except ValueError as err:
    # 使用 "as err" 可以把异常对象本身接住，打印出具体报错原因
    print(f"Parse failed -> {err}")
```

运行输出：

```text
Parse failed -> port out of range: 99999
```

顺便把你在 CS50P Problem Set 3 及日常写脚本时**最高频遇到的内置异常**整理成一张速查表，方便随时查阅：

| 异常类型 | 触发场景举例 | 典型处理思路 |
| :--- | :--- | :--- |
| `ValueError` | `int("cat")`、`int("3.14")`、解包数量不匹配 | 提示重输，或跳过格式损坏的数据项 |
| `ZeroDivisionError` | `10 / 0`、`x % 0` | 捕获除零并重新要求分母，或在除法前判断 `y != 0` |
| `NameError` | 引用了未定义或因异常赋值失败的变量 `x` | 检查拼写，或用 `else` 确保赋值成功后再使用 |
| `KeyError` | 访问字典里不存在的键 `menu["pizza"]` | 捕获 `KeyError`，或改用 `menu.get("pizza")` |
| `IndexError` | 列表下标越界，如访问长度为 3 的列表的 `lst[5]` | 检查列表长度 `len(lst)` 或捕获越界异常 |
| `EOFError` | 终端输入时用户按下 `Ctrl + D`（Linux/macOS）结束输入流 | 在循环输入程序中捕获 `EOFError` 后 `break` 优雅退出 |
| `TypeError` | 对不兼容类型做运算，如 `"age: " + 18` | 检查变量类型，显式使用 `str()` / `int()` 转换 |

此外，如果同一段代码可能触发多种异常、且处理方式相同，可以用**元组**一次性捕获多个指定异常，例如：

```python
try:
    result = int(a) / int(b)
except (ValueError, ZeroDivisionError):
    print("请输入有效整数，且除数不能为 0")
```

> [!TIP]
> **逆向视角衔接**：在编写逆向工程自动化脚本（如解析二进制文件头、从内存转储中提取可打印字符串、编写协议模糊测试脚本）时，本节的两个技巧几乎天天用到：
> 1. **用 `try / except ...: pass` 过滤脏数据**：扫描二进制镜像里的原始字节块尝试按 UTF-8 解码（`chunk.decode("utf-8")`）或解析十六进制偏移时，遇到非文本字节会抛出 `UnicodeDecodeError` 或 `ValueError`，此时用 `except ...: pass` 静默跳过噪声、只保留有效结果非常高效；
> 2. **用 `raise ValueError(...)` 做严格格式断言**：写 ELF / PE 文件解析器时，读取开头 4 字节魔数（Magic Bytes，如 `\x7fELF`），如果不匹配就直接 `raise ValueError("Not a valid ELF binary")`，能第一时间阻断错误，避免把脏数据当成合法地址继续解析。

---

## 六、本课知识全景总结

回顾整个 CS50P Lecture 3，我们其实围绕一个看似简单的 `number.py`，走完了从“程序脆弱崩溃”到“工业级健壮封装”的完整闭环：

| 阶段 | 核心机制 | 解决什么问题 |
| :--- | :--- | :--- |
| 识别错误 | `SyntaxError` vs `Runtime Error` | 区分写代码时的语法低级失误与运行时的不可信输入异常 |
| 捕获异常 | `try` / `except ValueError` | 拦截运行时崩溃，用友好逻辑接管错误，避免满屏 `Traceback` |
| 规避陷阱 | `else` 与最小化 `try` | 避免赋值失败引发 `NameError`，同时不误吞无关代码的 bug |
| 循环兜底 | `while True` + `break` / `return` | 遇错不直接退出，而是持续重试直到获取合法数据 |
| 优雅重构 | `def get_int(prompt):` + `pass` | 抽象复用校验逻辑，解耦提示文案，按需静默重问 |
| 主动报错 | `raise ValueError(...)` | 在自定义工具函数中对非法业务状态主动报错，保护调用链 |

---

## 课后动手小练习

请务必打开编辑器亲手把每道题敲一遍、用各种“刁钻输入”（字母、小数、空回车、负数、0）去刻意折腾自己的程序，确认不会崩溃后再核对参考答案。

### 练习 1：油量表百分比转换器（Fuel Gauge，改编自 CS50P Problem Set 3）

编写程序 `fuel.py`：循环提示用户输入形如 `X/Y` 的分数（例如 `3/4`），计算油箱剩余百分比并四舍五入为整数输出：
- 若结果 `<= 1%`，输出 `E`（Empty）；
- 若结果 `>= 99%`，输出 `F`（Full）；
- 其他情况输出整数百分比（如 `75%`）。

**异常防护要求**：如果用户输入的不是 `X/Y` 格式、`X` 或 `Y` 不是整数、`Y` 为 `0`、出现负数、或 `X > Y`，程序都绝不能崩溃，而是重新提示输入，直到获得合法分数为止。

<details>
<summary>点击查看参考答案与解析</summary>

```python
def main():
    # 获取合法的油量百分比（0 ~ 100 的整数）
    percent = get_fuel_percent("Fraction (X/Y): ")
    if percent <= 1:
        print("E")
    elif percent >= 99:
        print("F")
    else:
        print(f"{percent}%")


def get_fuel_percent(prompt):
    while True:
        try:
            # 按 "/" 拆分为两部分；没有 "/" 或有多个 "/" 会自动触发 ValueError
            x_str, y_str = input(prompt).strip().split("/")
            # 分别转为整数；若输入小数或文字会触发 ValueError
            x = int(x_str)
            y = int(y_str)
            # 计算比值；若 y == 0 会触发 ZeroDivisionError
            ratio = x / y
        except (ValueError, ZeroDivisionError):
            print("Invalid input: please enter integers as X/Y (Y != 0).")
        else:
            # 业务边界校验：油量不能为负，且分子不能大于分母
            if x < 0 or y < 0 or x > y:
                print("Out of range: make sure 0 <= X <= Y.")
                continue
            # 四舍五入为整数百分比并返回（自动结束循环）
            return round(ratio * 100)


main()
```

**要点解析**：
1. `except (ValueError, ZeroDivisionError):` 演示了如何同时精确捕获多种预期异常，而绝不使用危险的裸 `except:`。
2. 拆包赋值 `x_str, y_str = ...split("/")` 非常巧妙——输入 `"abc"`（拆分后只有 1 项）或 `"1/2/3"`（拆分后有 3 项）都会直接抛出 `ValueError`，被同一块异常处理自然兜住。
3. 业务规则校验（`x < 0 or y < 0 or x > y`）放在 `else` 里，因为此时我们已经确保 `x`、`y`、`ratio` 均已成功计算且类型正确。

</details>

### 练习 2：带范围校验的安全整数输入器 `get_int_in_range()`

在课程的 `get_int(prompt)` 基础上进行扩展，编写文件 `port_input.py`，实现函数 `get_int_in_range(prompt, low, high)`：
- 反复提示用户输入整数，直到输入的值既是合法整数、又落在闭区间 `[low, high]` 内；
- 若输入不是整数，提示 `"Please enter a valid integer."`；
- 若是整数但超出范围，提示具体允许的区间范围（例如 `"Please enter a number between 1 and 65535."`）；
- 在 `main()` 中调用它让用户输入一个合法的 TCP 端口号（`1` 到 `65535`）并打印。

<details>
<summary>点击查看参考答案与解析</summary>

```python
def main():
    # 复用通用范围校验函数，限制端口号在 1 ~ 65535 之间
    port = get_int_in_range("Target port (1-65535): ", 1, 65535)
    print(f"Selected port: {port}")


def get_int_in_range(prompt, low, high):
    while True:
        try:
            # 只把可能抛出 ValueError 的类型转换放进 try 块
            value = int(input(prompt))
        except ValueError:
            print("Please enter a valid integer.")
        else:
            # Python 支持链式比较 low <= value <= high
            if low <= value <= high:
                return value
            print(f"Please enter a number between {low} and {high}.")


main()
```

**要点解析**：这里完美展示了 `try / except / else` 的职责分离——`try` 只负责把字符串转成整数，`except` 处理格式错误，`else` 则专注于“已经是整数之后”的业务范围判断。

</details>

### 练习 3：逆向热身——清洗脏日志中的十六进制内存地址

假设你在做动态调试或内存转储分析时，从日志里抓取到了如下混杂着乱码和空行的原始字符串列表：

```python
raw_entries = [
    "0x401000",
    "invalid_ptr",
    "0xdeadbeef",
    "",
    "0x7fff1234",
    "N/A",
    "0xGGGG",
    "0x004012a0",
]
```

请编写程序 `parse_addrs.py`，定义函数 `extract_valid_addresses(entries)`：
1. 遍历列表中的每一项，尝试用 `int(item.strip(), 16)` 将其按十六进制解析为整数；
2. 如果解析成功，格式化为小写 `0x` 前缀且至少 8 位补零的标准地址（如 `"0x00401000"`），加入合法地址列表；
3. 如果解析触发 `ValueError`，则跳过该脏数据，同时累计跳过的条数；
4. 返回 `(valid_list, skipped_count)` 并在 `main()` 中清晰打印清洗结果。

<details>
<summary>点击查看参考答案与解析</summary>

```python
def main():
    raw_entries = [
        "0x401000",
        "invalid_ptr",
        "0xdeadbeef",
        "",
        "0x7fff1234",
        "N/A",
        "0xGGGG",
        "0x004012a0",
    ]

    valid_addrs, skipped = extract_valid_addresses(raw_entries)
    print(f"Extracted {len(valid_addrs)} valid addresses (skipped {skipped} invalid):")
    for addr in valid_addrs:
        print(f"  - {addr}")


def extract_valid_addresses(entries):
    valid = []
    skipped = 0

    for item in entries:
        try:
            # int(s, 16) 按十六进制解析，自动兼容 "0x" 前缀；遇到非十六进制字符会抛出 ValueError
            addr = int(item.strip(), 16)
        except ValueError:
            # 遇到脏数据时不中断批量处理，而是记录计数并安全跳过
            skipped += 1
        else:
            # 仅在解析成功后格式化为 8 位补零的小写十六进制地址
            valid.append(f"0x{addr:08x}")

    return valid, skipped


main()
```

**预期终端输出**：

```text
Extracted 4 valid addresses (skipped 4 invalid):
  - 0x00401000
  - 0xdeadbeef
  - 0x7fff1234
  - 0x004012a0
```

**要点解析**：在真实逆向分析中，日志解析和特征提取脚本经常要面对半结构化甚至损坏的数据。把 `int(..., 16)` 放进 `try` 块，并在 `except ValueError:` 里计数跳过（如果不需要统计数量，直接写 `pass` 即可），是写出抗崩溃自动化分析脚本的核心基本功。

</details>

<!-- NEXT_STEP_NAV_START -->
---

> ⬅️ 上一课：[Loops（循环、列表与字典）](./04-cs50p-lecture-2-loops.md) ｜ 📖 [本课目录](./README.md) ｜ ➡️ 下一课：[Libraries（库与模块）](./06-cs50p-lecture-4-libraries.md)
