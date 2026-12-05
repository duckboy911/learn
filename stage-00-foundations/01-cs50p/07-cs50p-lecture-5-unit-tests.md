# CS50P - Lecture 5 - Unit Tests（单元测试）

> 📍 **当前位置**：[首页](../../README.md) › [🧭 通关向导](../../LEARNING-PATH.md) › [阶段 0](../README.md) › [0.1 Python 基础（CS50P）](./README.md) › 第 7 / 11 课

> | 项目 | 内容 |
> | :--- | :--- |
> | **所属阶段** | [阶段 0：通用打底——Python、计算机通识与 Linux](../README.md) |
> | **所属课程** | [0.1 Python 基础 — Harvard CS50P](./README.md)（第 7 / 11 课） |
> | **原视频/课程链接** | [CS50P - Lecture 5 - Unit Tests（50:54）](https://www.youtube.com/watch?v=tIrcxwLqzjQ&list=PLhQjrBD2T3817j24-GogXmWqO5Q5vYy0V&index=7) |
> | **官方参考资料** | [CS50P Lecture 5 Notes](https://cs50.harvard.edu/python/2022/notes/5/) ｜ [Problem Set 5](https://cs50.harvard.edu/python/2022/psets/5/) ｜ [pytest 官方文档](https://docs.pytest.org/) |
> | **前置知识** | CS50P Lecture 0–4（函数与返回值、条件判断、循环、`try/except` 异常处理、`import` 与 `if __name__ == "__main__":`） |
> | **资料溯源** | 基于 Harvard CS50P Lecture 5 官方课程讲义与大纲系统编写 |

---

## 本节学习目标

学完这一课，你将能够：

1. 理解**单元测试（Unit Test）**的核心价值，告别纯靠 `print()` 肉眼排错的低效习惯，学会写代码去自动化验证代码。
2. 掌握 Python 内置 **`assert`** 关键字与 **`AssertionError`** 机制，明白为什么不能只靠零散的边界值测试。
3. 熟练安装并使用第三方测试框架 **`pytest`**，学会按类别拆分测试函数以避免“首错即停”，并用 **`pytest.raises`** 验证预期异常。
4. 理解函数设计中的**可测试性（Testability）**原则——将纯计算返回值（`return`）与输入/输出副作用（`print` / `input`）分离，编写针对字符串的单元测试。
5. 掌握使用 **`test/` 目录**与 **`__init__.py`** 将多个测试文件组织成测试包，并通过一条命令批量运行整个测试套件。

---

## 核心英文术语对照表

> [!NOTE]
> 在 Python 工程、开源项目以及后续安全工具开发中，测试工具的报错输出与文档均为英文。建议把下表中的术语直接与本课实例对应记忆。

| 英文术语 | 中文含义 | 本课核心理解 |
| :--- | :--- | :--- |
| **Unit Test** | 单元测试 | 针对程序中最小可独立验证单元（通常是单个函数）编写的自动化检查代码 |
| **Assertion (`assert`)** | 断言 | 向 Python 解释器声明“某条条件必须为真”，不满足时立刻抛错报警 |
| **`AssertionError`** | 断言错误 | 当 `assert` 后的布尔表达式求值为 `False` 时，解释器自动抛出的内置异常 |
| **Corner Case / Edge Case** | 边界用例 / 极端情况 | 容易被常规测试漏掉的特殊输入，如 `0`、负数、空字符串、非法数据类型等 |
| **Test Runner** | 测试运行器 | 自动发现、隔离执行测试用例并生成汇总报告的程序（本课主角是 `pytest`） |
| **`pytest`** | pytest 测试框架 | Python 生态最主流的第三方测试框架，自动运行所有 `test_*` 文件与函数 |
| **Test Case / Test Suite** | 测试用例 / 测试套件 | 单项功能检验称为测试用例；把多组测试用例组织在一起称为测试套件 |
| **Exception Testing (`pytest.raises`)** | 异常测试 | 验证函数在收到非法参数时，是否**按预期抛出了指定类型的异常**（如 `TypeError`） |
| **Side Effect** | 副作用 | 函数除返回值外对外部环境产生的影响（如 `print()` 打印屏幕），过多副作用难以自动化断言 |
| **Return Value** | 返回值 | 函数通过 `return` 交回给调用者的结果；纯返回值函数最容易编写单元测试 |
| **Package** | 包 | 包含 `__init__.py` 文件的目录，用于把多个模块或测试文件组织成可统一导入运行的整体 |
| **Regression** | 回归（旧功能被改坏） | 修改代码或新增功能后，原本正常的旧逻辑意外出错；自动化单元测试是防止回归的核心防线 |

---

## 一、为什么需要单元测试（Unit Tests）？

在此之前，每写完一个 Python 程序，你可能都在用最原始的办法测试它：在终端里手动跑一遍，随便输入两三个数字，再用肉眼盯着 `print()` 输出的结果看对不对；或者干脆交给课程平台的自动评分器替你检查。

这种方式在写 10 行小练习时尚能应付，但一旦程序变大，立刻会暴露出三大硬伤：

1. **重复劳动极高**：每次你改了一行代码，为了确认没把别处改坏（即防止**回归 Bug / Regression**），都得手动重新敲一遍所有输入。
2. **极易漏掉边界情况（Corner Cases）**：人脑测试习惯挑“顺眼的正常数”（比如 `2` 和 `3`），却经常忘了测 `0`、负数、空字符串或传错数据类型。
3. **无法沉淀复用**：用完就删掉的 `print()` 不会留下任何记录，下周回头改代码时，当初验证过的细节早已忘光。

工业界的标准做法非常直白：**写专门的代码，去自动测试你写的业务代码**。针对单个函数（程序里的最小“单元”）编写的自动化验证程序，就叫做**单元测试（Unit Test）**。

整个单元测试与修复 Bug 的工程闭环如下：

```mermaid
flowchart TD
    A["编写或修改业务函数 (如 calculator.py)"] --> B["编写独立测试文件 (test_*.py)"]
    B --> C["运行 pytest 自动发现所有 test_* 函数"]
    C --> D{"逐个隔离执行断言与异常检查"}
    D -- "全部通过 (.)" --> E["测试通过，安全提交或继续重构"]
    D -- "存在失败 (F)" --> F["查看 E 行实际值与预期值差异"]
    F --> G["精准定位并修复源码 Bug"]
    G --> C
```

### 1.1 准备被测程序 `calculator.py`

我们复用前面课程写过的平方计算器，在当前工作目录创建 `calculator.py`：

```python
# calculator.py —— 被测试的业务程序

def main():
    # 从终端读取用户输入的整数
    x = int(input("What's x? "))
    # 调用 square 函数并打印结果
    print("x squared is", square(x))


def square(n):
    # 核心待测单元：计算 n 的平方并返回结果
    return n * n


# 关键守卫：仅当直接运行 calculator.py 时才执行 main()
# 被其他测试文件 import 时不会触发 input() 卡住终端
if __name__ == "__main__":
    main()
```

请特别留意文件末尾的 `if __name__ == "__main__":`（第 4 课学过的模块守卫）。这是**让程序能被单元测试导入的前提**：如果漏掉这两行，测试文件刚一执行 `from calculator import square`，Python 就会直接跑进 `main()` 并卡在 `What's x? ` 等待键盘输入。

### 1.2 编写第一个手工测试文件 `test_calculator.py`

按照 Python 社区的命名惯例，要测试 `calculator.py`，我们就新建一个名为 **`test_calculator.py`**（在原文件名前加 `test_` 前缀）的文件。先尝试用最朴素的 `if` 判断来验证 `square` 函数：

```python
# test_calculator.py —— 初版手工测试脚本

# 从 calculator.py 中只导入需要测试的 square 函数
from calculator import square


def main():
    # 调用测试入口函数
    test_square()


def test_square():
    # 人工校验：2 的平方是否等于 4
    if square(2) != 4:
        print("2 squared was not 4")
    # 人工校验：3 的平方是否等于 9
    if square(3) != 9:
        print("3 squared was not 9")


if __name__ == "__main__":
    main()
```

在终端中运行这个测试脚本：

```bash
python3 test_calculator.py
```

终端输出：

```text
（没有任何输出，直接返回命令提示符）
```

没有任何报错看起来很棒，但仔细想想这里潜藏着两个问题：
- **静默不等于绝对正确**：没报错既可能是 `square` 写对了，也可能是我们的测试用例太少，根本没撞上某个隐藏的边界 Bug（Corner Case）。
- **代码迅速膨胀**：只测了 `2` 和 `3` 两个数字就写了 4 行 `if/print`。如果要测正数、负数、零、小数甚至非法类型，测试代码很快会比被测函数本身长出十倍，维护起来极其痛苦。

如何既能大幅扩充测试覆盖面，又不把测试代码写得臃肿不堪？这就轮到 Python 的 `assert` 关键字登场了。

---

## 二、使用 `assert` 断言精简测试代码

Python 内置了关键字 **`assert`**（断言），它的意思是**向解释器斩钉截铁地声明：后面的条件表达式必须为真（`True`）**。
- 如果条件成立，`assert` 什么也不做，静默继续执行下一行；
- 如果条件不成立（求值为 `False`），Python 会立刻抛出 **`AssertionError`** 异常并中止程序，同时告诉你具体是在哪一行翻车。

### 2.1 用 `assert` 改写 `test_calculator.py`

我们将 `test_calculator.py` 中的 `if/print` 全部替换为 `assert`：

```python
# test_calculator.py —— 使用 assert 断言的版本

from calculator import square


def main():
    test_square()


def test_square():
    # 断言 square(2) 必须等于 4
    assert square(2) == 4
    # 断言 square(3) 必须等于 9
    assert square(3) == 9


if __name__ == "__main__":
    main()
```

测试逻辑立刻从 4 行压缩到了清爽的 2 行。

### 2.2 故意破坏实验：见证 `AssertionError`

好测试必须能抓到真 Bug。现在我们**故意把 `calculator.py` 改坏**——把乘号 `*` 改成加号 `+`：

```python
# calculator.py —— 故意引入 Bug 的故障版本

def main():
    x = int(input("What's x? "))
    print("x squared is", square(x))


def square(n):
    # 故意写错：把乘法 n * n 改成了加法 n + n
    return n + n


if __name__ == "__main__":
    main()
```

再次运行 `test_calculator.py`：

```bash
python3 test_calculator.py
```

终端立刻炸出红色报错（Traceback）：

```text
Traceback (most recent call last):
  File "/home/user/test_calculator.py", line 18, in <module>
    main()
  File "/home/user/test_calculator.py", line 7, in main
    test_square()
  File "/home/user/test_calculator.py", line 14, in test_square
    assert square(3) == 9
           ^^^^^^^^^^^^^^
AssertionError
```

请仔细品味上面这个输出里的一个**绝妙细节**：
`assert square(2) == 4` **居然悄悄通过了！** 因为对于输入 `2`，错误公式 `2 + 2` 恰好也等于 `4`，完美撞上了正确结果 `2 * 2`。直到执行到下一行 `assert square(3) == 9` 时，`3 + 3 = 6 != 9` 才把 Bug 揪了出来。

这就是 CS50P 反复强调**不要只测单个“幸运数字”**的原因——单个用例很容易被巧合蒙混过关！

### 2.3 为什么不该手工写满屏 `try/except AssertionError`？

既然只跑一次 `assert` 遇到第一个错误就会直接崩溃退出、看不到后面的测试结果，而且默认报错没有友好说明，有同学可能会想：“那我用第 3 课学过的 `try ... except AssertionError:` 把每一条断言包起来行不行？”

我们看看这样写会变成什么样（同时加入 `-2`、`-3`、`0` 等边界测试）：

```python
# test_calculator.py —— 反面教材：手写大量 try/except 捕获 AssertionError

from calculator import square


def main():
    test_square()


def test_square():
    # 逐条包裹 try/except，试图捕获所有失败并打印友好提示
    try:
        assert square(2) == 4
    except AssertionError:
        print("2 squared was not 4")
    try:
        assert square(3) == 9
    except AssertionError:
        print("3 squared was not 9")
    try:
        assert square(-2) == 4
    except AssertionError:
        print("-2 squared was not 4")
    try:
        assert square(-3) == 9
    except AssertionError:
        print("-3 squared was not 9")
    try:
        assert square(0) == 0
    except AssertionError:
        print("0 squared was not 0")


if __name__ == "__main__":
    main()
```

在故障版 `calculator.py`（`n + n`）下运行它：

```bash
python3 test_calculator.py
```

终端输出：

```text
3 squared was not 9
-2 squared was not 4
-3 squared was not 9
```

观察输出结果，你会收获两点重要启发：
1. **多维度边界用例的威力**：`2`（`2+2=4`）和 `0`（`0+0=0`）恰好都逃过了检测，而 `3`、`-2`、`-3` 全部暴露出错误。同时测试**正数、负数、零**才能构成可靠的测试防线。
2. **样板代码（Boilerplate）灾难**：被测函数 `square` 只有短短 1 行代码，测试脚本却被迫膨胀到了 30 多行重复的 `try/except/print`！写测试的痛苦程度远超写业务代码，这在实际开发中根本不可持续。

为了把开发者从这些重复劳动中彻底解放出来，Python 社区诞生了极其强大的第三方测试框架——**`pytest`**。

> [!TIP]
> **逆向视角衔接**：在二进制逆向中，当你通过反编译（Ghidra / IDA）还原出一个自定义加密函数（例如魔改 XOR、RC4 或自定义哈希算法）并用 Python 复现时，千万不要写完就凭感觉直接去跑解密。标准做法是先从动态调试器（GDB / x64dbg）中抓取 3–5 组真实的“明文 → 密文”样本（务必包含空输入、单字节输入、非对齐长度输入等 Corner Cases），立刻写成 `assert` 断言。只要你在重构脚本时敲错了一个位运算符号，断言就会在毫秒内报警，避免浪费数小时排查错误解密结果。

---

## 三、专业测试框架：`pytest` 实战与进阶

**`pytest`** 是 Python 世界中最受欢迎的第三方单元测试框架与**测试运行器（Test Runner）**。它能够自动帮我们完成以下繁琐工作：
- 自动发现并执行测试函数，**完全不需要你手写 `main()` 或 `if __name__ == "__main__":`**；
- 自动捕获 `AssertionError`，**不需要手写任何 `try/except`**；
- 当断言失败时，**自动反推出变量和函数的真实返回值**，打印出极其清晰的对比报告。

### 3.1 安装 `pytest` 并运行第一个自动化测试

由于 `pytest` 是第三方库，先在终端用 `pip` 安装它（Linux / macOS 环境下若直接运行 `pip` 找不到，可改用 `python3 -m pip install pytest`）：

```bash
pip install pytest
```

安装完成后，把 `test_calculator.py` 彻底瘦身——删掉所有 `try/except`、`main()` 和 `if __name__ == "__main__":`，只留下最纯粹的 `assert`：

```python
# test_calculator.py —— 交给 pytest 运行的极简版本

from calculator import square


def test_square():
    # 测试正数
    assert square(2) == 4
    assert square(3) == 9
    # 测试负数
    assert square(-2) == 4
    assert square(-3) == 9
    # 测试零值边界
    assert square(0) == 0
```

注意：**不要再用 `python3 test_calculator.py` 运行它**（因为里面已经没有调用 `test_square()` 了），而是直接把文件交给 `pytest` 命令执行（此时 `calculator.py` 仍保持故障状态 `return n + n`）：

```bash
pytest test_calculator.py
```

看看 `pytest` 给出的专业诊断报告：

```text
========================= test session starts ==========================
platform linux -- Python 3.12.3, pytest-8.3.4, pluggy-1.5.0
rootdir: /home/user
collected 1 item

test_calculator.py F                                             [100%]

=============================== FAILURES ===============================
_____________________________ test_square ______________________________

    def test_square():
        # 测试正数
        assert square(2) == 4
>       assert square(3) == 9
E       assert 6 == 9
E        +  where 6 = square(3)

test_calculator.py:9: AssertionError
======================= short test summary info ========================
FAILED test_calculator.py::test_square - assert 6 == 9
========================== 1 failed in 0.03s ===========================
```

这份报告的信息密度高得惊人，我们逐项解读：
- `collected 1 item`：`pytest` 自动扫描了文件，发现了 1 个以 `test_` 开头的测试函数。
- `test_calculator.py F`：红色 **`F`** 代表 **Failed（失败）**。
- `>       assert square(3) == 9`：箭头 `>` 精准指向失败的那一行代码。
- `E       assert 6 == 9` 与 `E        +  where 6 = square(3)`：红色 **`E`** 开头的行是 `pytest` 的杀手锏！它不仅告诉你断言失败，还主动把 `square(3)` 的实际计算结果 `6` 打印出来和预期值 `9` 并排对比，让你一眼就能猜出“3 变成了 6，多半是把乘法错写成了加法”。

现在把 `calculator.py` 修复回正确的 `return n * n`：

```python
# calculator.py —— 修复后的正确版本

def main():
    x = int(input("What's x? "))
    print("x squared is", square(x))


def square(n):
    # 修复 Bug：将 + 改回 *
    return n * n


if __name__ == "__main__":
    main()
```

重新运行 `pytest test_calculator.py`：

```bash
pytest test_calculator.py
```

输出瞬间一片清爽的绿色：

```text
========================= test session starts ==========================
platform linux -- Python 3.12.3, pytest-8.3.4, pluggy-1.5.0
rootdir: /home/user
collected 1 item

test_calculator.py .                                             [100%]

========================== 1 passed in 0.01s ===========================
```

这里的点号 **`.`** 代表 1 个测试函数 **Passed（通过）**，`1 passed in 0.01s` 确认一切正常！

### 3.2 按测试类别拆分函数：避免“首错即停”

仔细回看刚才故障时的输出，你会发现一个小遗憾：虽然我们在 `test_square()` 里写了 5 条 `assert`，但因为它们全挤在**同一个函数**里，一旦第 2 行 `assert square(3) == 9` 抛出 `AssertionError`，函数立刻中断退出，后面的 `-2`、`-3`、`0` **根本没有机会运行**。

改进方法非常优雅：**按等价类（类别）把断言拆分成多个独立的 `test_*` 函数**。`pytest` 会保证**每一个测试函数彼此隔离执行**——就算前一个函数失败，后面的函数依然会照常跑完！

修改 `test_calculator.py`：

```python
# test_calculator.py —— 按输入类别拆分多个独立测试函数

from calculator import square


def test_positive():
    # 分组 1：测试正整数
    assert square(2) == 4
    assert square(3) == 9


def test_negative():
    # 分组 2：测试负整数
    assert square(-2) == 4
    assert square(-3) == 9


def test_zero():
    # 分组 3：测试零值边界
    assert square(0) == 0
```

我们再次临时把 `calculator.py` 改回故障版 `return n + n`，然后执行 `pytest test_calculator.py`，对比两种写法的执行流程差异：

```text
  【单函数堆砌：test_square()】              【按类别拆分：3 个独立函数】
  assert square(2) == 4   (通过)             test_positive() ──▶ 2 通过, 3 失败 ──▶ 记录 F
  assert square(3) == 9   (失败 -> 中断!)    test_negative() ──▶ -2 失败       ──▶ 记录 F
  assert square(-2) == 4  (未执行 ❌)        test_zero()     ──▶ 0 通过        ──▶ 记录 .
  assert square(-3) == 9  (未执行 ❌)
  assert square(0) == 0   (未执行 ❌)        总览状态：FF. (立刻看清正负出错、零值正常)
```

终端实际输出：

```text
========================= test session starts ==========================
collected 3 items

test_calculator.py FF.                                           [100%]

=============================== FAILURES ===============================
____________________________ test_positive _____________________________

    def test_positive():
        # 分组 1：测试正整数
        assert square(2) == 4
>       assert square(3) == 9
E       assert 6 == 9
E        +  where 6 = square(3)

test_calculator.py:9: AssertionError
____________________________ test_negative _____________________________

    def test_negative():
        # 分组 2：测试负整数
>       assert square(-2) == 4
E       assert -4 == 4
E        +  where -4 = square(-2)

test_calculator.py:14: AssertionError
======================= short test summary info ========================
FAILED test_calculator.py::test_positive - assert 6 == 9
FAILED test_calculator.py::test_negative - assert -4 == 4
===================== 2 failed, 1 passed in 0.04s ======================
```

看 `test_calculator.py FF.` 这三个字符：`test_positive` 失败（`F`）、`test_negative` 失败（`F`）、`test_zero` 通过（`.`）。你一眼就能获得全局故障画像，定位问题的效率成倍提升！

### 3.3 测试预期异常：`pytest.raises`

到目前为止，我们测的都是合法整数输入。现在换个刁钻的边界场景想想：**如果有人往 `square()` 里传入了一个字符串，比如 `square("cat")`，会发生什么？**

- 在**正确版** `return n * n` 中，Python 不允许两个字符串相乘（`"cat" * "cat"`），因此解释器理应抛出 **`TypeError`**；
- 而在**故障版** `return n + n` 中，`"cat" + "cat"` 居然合法地拼接出了 `"catcat"`，不但没报错还静默返回了垃圾结果！

有时，**“在收到非法输入时按预期抛出正确的异常”**本身就是程序规格的一部分。用普通 `assert` 没法直接测试异常（因为异常一抛出，测试函数就直接炸了）。这时就需要导入 `pytest` 模块，使用它的上下文管理器 **`with pytest.raises(异常类型):`**！

在把 `calculator.py` 恢复为正确的 `return n * n` 后，给 `test_calculator.py` 新增第 4 个测试函数 `test_str()`：

```python
# test_calculator.py —— 加入异常测试的完整版本

import pytest
from calculator import square


def test_positive():
    assert square(2) == 4
    assert square(3) == 9


def test_negative():
    assert square(-2) == 4
    assert square(-3) == 9


def test_zero():
    assert square(0) == 0


def test_str():
    # 断言：调用 square("cat") 时必须抛出 TypeError 异常
    # 若确实抛出 TypeError，则本条测试通过；若未抛异常或抛出其他异常，则测试失败
    with pytest.raises(TypeError):
        square("cat")
```

运行 `pytest test_calculator.py`：

```bash
pytest test_calculator.py
```

输出：

```text
========================= test session starts ==========================
collected 4 items

test_calculator.py ....                                          [100%]

========================== 4 passed in 0.02s ===========================
```

4 个点 `....` 全部通过！现在哪怕有人不小心把 `n * n` 改坏成 `n + n`，不仅 `test_positive` 和 `test_negative` 会报警，`test_str` 也会因为 `DID NOT RAISE <class 'TypeError'>` 而果断亮起红灯。

> [!WARNING]
> **常见坑点与避坑指南**
> 1. **命名规范踩坑（`collected 0 items`）**：`pytest` 默认**只扫描**以 `test_` 开头（或 `_test.py` 结尾）的文件，且**只执行**文件内以 `test_` 开头的函数。如果你把函数命名为 `def check_square():`，`pytest` 会直接视而不见，报告 `collected 0 items`。
> 2. **忘记加 `if __name__ == "__main__":` 守卫**：如果被测文件直接在顶层调用了 `main()`（内含 `input()`），一旦测试文件 `import` 它，`pytest` 就会在采集阶段直接报错：`OSError: pytest: reading from stdin while output is captured!`。
> 3. **禁止把业务公式照抄进测试**：千万不要写成 `assert square(3) == 3 * 3` 甚至在测试里复制实现逻辑——万一你的算法本身理解错了，测试也会“跟着一起错”。断言右侧应尽量使用**人工独立算出的具体期望常量**（如 `9`）。
> 4. **测试代码必须足够简单**：单元测试的职责是做一把笔直的“尺子”。如果测试代码里塞满了复杂的嵌套条件和算法，谁来保证“尺子”本身没有 Bug 呢？

---

## 四、测试字符串与“可测试性”重构（Testing Strings）

数字运算函数容易测试，因为 `square(n)` 天生通过 `return` 返回结果。但现实中很多初学者写的函数并不是这样——我们来回顾第 0 课最经典的 `hello.py`。

### 4.1 为什么“只打印不返回”的函数无法测试？

先看最初版本的 `hello.py`：

```python
# hello.py —— 不可测试版本：hello() 只有副作用，没有返回值

def main():
    name = input("What's your name? ")
    hello(name)


def hello(to="world"):
    # 只执行了 print 副作用，没有写 return，Python 默认返回 None！
    print("hello,", to)


if __name__ == "__main__":
    main()
```

假设我们想为它写一个 `test_hello.py`：

```python
# test_hello.py —— 尝试断言 hello() 的返回值

from hello import hello


def test_hello():
    assert hello("David") == "hello, David"
```

运行 `pytest test_hello.py` 后，测试必然失败：

```text
=============================== FAILURES ===============================
______________________________ test_hello ______________________________

    def test_hello():
>       assert hello("David") == "hello, David"
E       AssertionError: assert None == 'hello, David'
E        +  where None = hello('David')

test_hello.py:7: AssertionError
======================= short test summary info ========================
FAILED test_hello.py::test_hello - AssertionError: assert None == 'hello, David'
========================== 1 failed in 0.02s ===========================
```

报错信息一针见血：`assert None == 'hello, David'`！

原因在于：`hello()` 函数里调用 `print()` 只是把文字吐到了终端屏幕上，这属于**副作用（Side Effect）**；函数体里没有任何 `return` 语句，因此它交回给调用者的返回值其实是 **`None`**。而 `assert` 检查的是函数的**返回值**，根本拿不到屏幕上打印的字符！

### 4.2 核心工程原则：分离“返回值”与“副作用”

怎么解决？不要去硬啃复杂的终端输出劫持，而是**改进被测函数自身的设计**——把“拼装问候字符串”的纯逻辑和“打印到屏幕”的 I/O 副作用彻底解耦：

```text
  【旧设计：逻辑与副作用耦合】               【新设计：纯返回值 + I/O 留在 main】
  hello("David")                            hello("David")
       │                                         │
       ├── 副作用: 屏幕打印 "hello, David"        └── return "hello, David"  ◀── pytest 直接断言!
       └── return None  ◀── pytest 测了个寂寞          │
                                                       ▼
                                            main() 拿到返回值后再 print()
```

重构后的 `hello.py` 如下：

```python
# hello.py —— 可测试版本：hello() 专注返回字符串，main() 负责输入与输出

def main():
    # 输入/输出等副作用统一留在顶层入口函数 main() 中
    name = input("What's your name? ")
    print(hello(name))


def hello(to="world"):
    # 纯函数思维：只根据输入参数返回构造好的字符串，不直接 print
    return f"hello, {to}"


if __name__ == "__main__":
    main()
```

这样重构后，程序对终端用户的表现与之前**完全一致**，但核心函数 `hello()` 立刻变得极其干净、高度可测试！

### 4.3 为字符串函数编写分组测试与循环测试

现在完善 `test_hello.py`，把“不传参的默认行为”和“传参的定制行为”拆分成独立测试函数：

```python
# test_hello.py —— 测试默认参数与自定义字符串参数

from hello import hello


def test_default():
    # 验证不传参数时，默认参数 to="world" 是否生效
    assert hello() == "hello, world"


def test_argument():
    # 验证传入具体名字时的字符串拼接结果
    assert hello("David") == "hello, David"
```

如果我们想批量验证多个不同的名字，也可以在测试函数内部使用简单的 `for` 循环（注意保持循环直观，切忌写复杂逻辑）：

```python
# test_hello.py —— 使用简洁循环覆盖多组字符串样本

from hello import hello


def test_default():
    assert hello() == "hello, world"


def test_argument():
    # 遍历多组名字样本逐一断言
    for name in ["Hermione", "Harry", "Ron"]:
        assert hello(name) == f"hello, {name}"
```

运行 `pytest test_hello.py`：

```bash
pytest test_hello.py
```

输出：

```text
========================= test session starts ==========================
collected 2 items

test_hello.py ..                                                 [100%]

========================== 2 passed in 0.01s ===========================
```

> [!TIP]
> **逆向视角衔接**：这项“分离纯计算返回值与 I/O 副作用”的原则，是写出高质量逆向工具与分析脚本的黄金法则。以后你写 ELF/PE 文件头解析器、恶意软件 C2 配置提取脚本或网络协议解包工具时，切忌把 `open(file)`、`print()` 和字节解析逻辑揉成一团。应当专门抽出纯函数（例如 `parse_header(raw_bytes) -> dict`）：接收原始 `bytes`，返回解析后的结构体字典或字符串。这样一来，你可以彻底脱离真实恶意样本，直接用构造好的正常字节串、截断字节串、畸形魔数字节串跑 `pytest`，既安全又高效。

---

## 五、用文件夹与包组织测试套件（Organizing Tests into Folders）

当项目从 2 个文件成长到几十个模块时，如果把所有 `test_*.py` 全堆在项目根目录，文件列表很快就会变得混乱不堪。CS50P 在本课最后演示了如何把测试文件统一收纳进一个专门的文件夹，并作为 **Python 包（Package）** 批量执行。

### 5.1 创建 `test/` 目录与 `__init__.py`

在项目根目录下，按以下三个步骤搭建测试包：

1. **新建测试目录 `test`**：

```bash
mkdir test
```

2. **创建包标识文件 `test/__init__.py`**：

```bash
touch test/__init__.py
```

在 Python 体系里，一个目录中只要放了一个名为 **`__init__.py`** 的文件（哪怕里面一行代码都不写、保持完全空白），就是在正式告诉 Python 解释器与 `pytest`：**“请把这个文件夹当作一个包（Package）对待，而不仅仅是普通文件夹。”**

3. **在 `test/` 目录中放入测试文件 `test/test_hello.py`**（也可以顺手把 `test_calculator.py` 移进去）：

```python
# test/test_hello.py —— 放在 test 包内的字符串测试文件

from hello import hello


def test_default():
    assert hello() == "hello, world"


def test_argument():
    assert hello("David") == "hello, David"
```

此时你的项目目录结构整洁明了：

```text
project/
├── calculator.py          # 业务模块 1
├── hello.py               # 业务模块 2
└── test/                  # 独立测试包目录
    ├── __init__.py        # 空文件，声明 test 是一个 Python 包
    ├── test_calculator.py # calculator.py 的测试套件
    └── test_hello.py      # hello.py 的测试套件
```

### 5.2 一键运行整个测试文件夹

回到项目根目录（即 `project/`），不再需要一个个手动指定文件名，直接把整个文件夹名字交给 `pytest`：

```bash
pytest test
```

> [!NOTE]
> **本地环境排错提示**：在部分本地 Linux/macOS 环境下，直接敲 `pytest test` 如果报错 `ModuleNotFoundError: No module named 'hello'`，原因在于独立命令 `pytest` 有时不会自动把当前工作目录加入模块搜索路径 `sys.path`。只需改用 **`python3 -m pytest test`** 即可完美解决——通过 `python3 -m` 启动会自动把当前目录放进 `sys.path` 首位！

运行成功后，终端会自动递归发现并执行 `test/` 下的全部测试文件：

```bash
python3 -m pytest test
```

典型输出：

```text
========================= test session starts ==========================
platform linux -- Python 3.12.3, pytest-8.3.4, pluggy-1.5.0
rootdir: /home/user/project
collected 6 items

test/test_calculator.py ....                                     [ 66%]
test/test_hello.py ..                                            [100%]

========================== 6 passed in 0.03s ===========================
```

一行命令，0.03 秒内自动跑完所有模块的 6 组单元测试！无论你今后修改了哪个文件，只要顺手敲一下 `python3 -m pytest test`，就能立刻确认整个项目有没有引入隐藏的回归缺陷。

> [!TIP]
> **逆向视角衔接**：随着你学习的深入，你会逐渐积累一套属于自己的逆向分析武器库（例如自定义加密/编码模块 `crypto_utils.py`、壳与文件结构解析器 `binary_parser.py`、汇编补丁工具 `patcher.py`）。坚持为这套个人工具库维护一个 `test/` 目录：每当你在某场 CTF 或逆向项目里魔改了一个通用函数，改完顺手跑一次 `python3 -m pytest test`，就能确保“适配了新目标，没把以前写好的经典解密函数改崩”。这是零散“一次性脚本”进化为可靠工程工具的关键一步。

---

## 六、本课知识回顾（Summing Up）

让我们用一条清晰的演进路线串起本课全部核心收获：

1. **测试思想升级**：从手工 `input/print` 肉眼验证，进阶为“写自动化代码验证业务代码”的单元测试工程习惯，并且特别警惕 **Corner Cases**（正数、负数、零、空值、非法类型）。
2. **`assert` 与 `AssertionError`**：用极简的一行 `assert 条件` 替代冗长的 `if/print`，条件为假时立即抛出 `AssertionError`。
3. **`pytest` 测试框架**：无需 `main()` 和满屏 `try/except`，自动发现 `test_*` 函数并在失败时给出 `E` 行精确求值对比；通过**拆分多个测试函数**防止首错中断；通过 **`with pytest.raises(异常类型):`** 验证非法输入是否正确抛错。
4. **可测试性设计**：让核心业务函数专注于**返回值（`return`）**，把 `input()` / `print()` 等**副作用（Side Effect）**留在 `main()` 中，使字符串与数据处理逻辑易于测试。
5. **包级目录组织**：借助 `test/` 文件夹和空文件 `__init__.py` 组织测试套件，用 `pytest test`（或 `python3 -m pytest test`）一键完成全项目回归测试。

---

## 课后动手小练习

请务必亲自建立文件夹并在终端安装运行 `pytest` 实操一遍，再点开参考答案核对。

### 练习 1：测试元音过滤函数（改编自 CS50P PSet 5 *Testing my twttr*）

下面是一个删掉英文字符串中所有元音字母（`a, e, i, o, u`，不区分大小写）的程序 `twttr.py`：

```python
# twttr.py

def main():
    text = input("Input: ")
    print("Output:", shorten(text))


def shorten(word):
    vowels = "aeiouAEIOU"
    return "".join(ch for ch in word if ch not in vowels)


if __name__ == "__main__":
    main()
```

请编写 `test_twttr.py`，要求：
1. 至少拆分出 4 个独立的 `test_*` 函数，分别覆盖：**小写字母**、**大写字母**、**混合数字与标点符号**、**边界情况（全元音字符串与空字符串）**；
2. 思考并实验：如果你把 `twttr.py` 里的 `vowels` 故意改成 `"aeiou"`（漏掉大写元音），`pytest` 的哪一个测试函数会立即揪出这个 Bug？

<details>
<summary>点击查看参考答案与解析</summary>

```python
# test_twttr.py —— 针对 twttr.shorten 的分组单元测试

from twttr import shorten


def test_lowercase():
    # 测试全小写字符串中的元音移除
    assert shorten("twitter") == "twttr"
    assert shorten("hello") == "hll"


def test_uppercase():
    # 测试全大写与大小写混合字符串，防止遗漏大写元音
    assert shorten("TWITTER") == "TWTTR"
    assert shorten("CS50P") == "CS50P"
    assert shorten("Apple") == "ppl"


def test_numbers_and_punctuation():
    # 测试数字、空格与标点符号必须原样保留
    assert shorten("Hello, 123!") == "Hll, 123!"
    assert shorten("2026-01-01") == "2026-01-01"


def test_edge_cases():
    # 边界测试：空字符串与纯元音字符串都应返回空字符串
    assert shorten("") == ""
    assert shorten("aeiouAEIOU") == ""
```

**要点解析**：
- 如果故意把 `vowels` 改成 `"aeiou"`（漏删大写元音），运行 `python3 -m pytest test_twttr.py` 时，**`test_uppercase`**（`assert 'TWITTER' == 'TWTTR'`）和 **`test_edge_cases`**（`assert 'AEIOU' == ''`）都会立刻失败报错，而 `test_lowercase` 与 `test_numbers_and_punctuation` 会保持通过，精准帮你缩小排查范围。
- 注意 `twttr.py` 已经遵守了“可测试性设计”：`shorten()` 只负责 `return` 新字符串，`input()` 与 `print()` 留在 `main()` 并由 `if __name__ == "__main__":` 保护。

</details>

### 练习 2：异常测试实战——油量分数转换器（改编自 CS50P PSet 5 *Refueling*）

下面是用于把油表分数字符串（如 `"3/4"`）转换为四舍五入百分比整数（`75`）的函数 `convert(fraction)`，保存在 `fuel.py` 中：

```python
# fuel.py

def convert(fraction):
    # 按斜杠拆分为分子和分母字符串
    x_str, y_str = fraction.split("/")
    # 转为整数（非数字字符串会抛出 ValueError）
    x = int(x_str)
    y = int(y_str)
    # 优先检查分母为 0 的情况，抛出 ZeroDivisionError
    if y == 0:
        raise ZeroDivisionError("denominator cannot be zero")
    # 检查负数或分子大于分母的非法油量，抛出 ValueError
    if x < 0 or y < 0 or x > y:
        raise ValueError("invalid fraction")
    # 计算百分比并四舍五入为整数返回
    return round((x / y) * 100)
```

请编写 `test_fuel.py`，使用 `pytest` 与 `pytest.raises` 分别测试：
1. 常规分数与四舍五入（如 `"3/4"` → `75`、`"1/3"` → `33`、`"2/3"` → `67`、`"0/4"` → `0`、`"4/4"` → `100`）；
2. 分母为 0（如 `"1/0"`、`"0/0"`）时必须抛出 `ZeroDivisionError`；
3. 非整数输入（如 `"cat/dog"`、`"1.5/3"`）、缺少斜杠（`"50"`）、分子大于分母（`"5/4"`）或负数（`"-1/4"`）时必须抛出 `ValueError`。

<details>
<summary>点击查看参考答案与解析</summary>

```python
# test_fuel.py —— 常规返回值与多种预期异常测试

import pytest
from fuel import convert


def test_normal_and_rounding():
    # 测试整除结果、四舍五入以及 0% / 100% 边界值
    assert convert("3/4") == 75
    assert convert("1/3") == 33
    assert convert("2/3") == 67
    assert convert("0/4") == 0
    assert convert("4/4") == 100


def test_zero_division():
    # 分母为 0 必须抛出 ZeroDivisionError
    with pytest.raises(ZeroDivisionError):
        convert("1/0")
    with pytest.raises(ZeroDivisionError):
        convert("0/0")


def test_value_errors():
    # 非整数、格式错误、分子大于分母、负数均应抛出 ValueError
    with pytest.raises(ValueError):
        convert("cat/dog")
    with pytest.raises(ValueError):
        convert("1.5/3")
    with pytest.raises(ValueError):
        convert("50")
    with pytest.raises(ValueError):
        convert("5/4")
    with pytest.raises(ValueError):
        convert("-1/4")
```

**要点解析**：
- 特别注意 `test_value_errors()` 中的写法：**每一条预期抛异常的调用都要单独放进各自的 `with pytest.raises(ValueError):` 代码块里！**
- 这是一个极经典的新手坑：如果你把 5 行 `convert(...)` 全塞进**同一个** `with pytest.raises(ValueError):` 块里，第一行 `convert("cat/dog")` 一抛出 `ValueError`，Python 就会立刻跳出 `with` 块并宣布通过，后面 4 行根本不会被执行！

</details>

### 练习 3：逆向热身——为单字节 XOR 解密器编写测试套件

在入门逆向题与恶意软件静态分析中，单字节异或（XOR，`^`）是最常见的字符串混淆手法。现有一个纯函数模块 `xor_tool.py`：

```python
# xor_tool.py —— 单字节 XOR 加解密工具模块

def xor_bytes(data, key):
    # 校验密钥必须是 0~255 范围内的整数（单个字节的合法取值）
    if not isinstance(key, int) or isinstance(key, bool) or not (0 <= key <= 255):
        raise ValueError("key must be an integer between 0 and 255")
    # 对输入字节串中的每个字节与 key 做异或运算，返回新 bytes
    return bytes(b ^ key for b in data)
```

已知明文 `b"flag{ok}"` 使用密钥 `0x42` 单字节异或加密后的密文为 `b"\x24\x2e\x23\x25\x39\x2d\x29\x3f"`。请将其与测试组织成一个带 `test/` 文件夹的微型工程，编写 `test/test_xor_tool.py` 验证以下 4 项性质，并写出批量运行命令：
1. **已知样本解密**：用密钥 `0x42` 解密上述密文应精确得到 `b"flag{ok}"`；
2. **XOR 自反性（可逆性）**：对任意字节串使用同一密钥连续调用两次 `xor_bytes`，必须完整还原原文；
3. **边界输入**：空字节串 `b""` 以及密钥为 `0x00`（与 0 异或值不变）和 `0xFF`（按位取反）的行为正确；
4. **非法密钥防御**：传入 `-1`、`256`、`"0x42"` 或 `True` 时必须抛出 `ValueError`。

<details>
<summary>点击查看参考答案与解析</summary>

目录结构与准备命令：

```bash
mkdir test
touch test/__init__.py
```

测试文件 `test/test_xor_tool.py`：

```python
# test/test_xor_tool.py —— 单字节 XOR 解密器的单元测试套件

import pytest
from xor_tool import xor_bytes


def test_known_sample_decrypt():
    # 使用调试器/样本中已知的密文与密钥验证解密结果
    ciphertext = b"\x24\x2e\x23\x25\x39\x2d\x29\x3f"
    assert xor_bytes(ciphertext, 0x42) == b"flag{ok}"


def test_xor_involution():
    # 验证 XOR 的数学自反性：(plain ^ key) ^ key == plain
    sample = b"\x00\x01\x7f\x80\xffReverse!"
    key = 0x5A
    encrypted = xor_bytes(sample, key)
    assert encrypted != sample
    assert xor_bytes(encrypted, key) == sample


def test_boundary_inputs():
    # 边界 1：空字节串返回空字节串
    assert xor_bytes(b"", 0x42) == b""
    # 边界 2：与 0x00 异或保持原样
    assert xor_bytes(b"ABCD", 0x00) == b"ABCD"
    # 边界 3：与 0xFF 异或等价于逐位取反（0x00 <-> 0xFF, 0x0F <-> 0xF0）
    assert xor_bytes(b"\x00\x0f\xf0\xff", 0xFF) == b"\xff\xf0\x0f\x00"


def test_invalid_keys():
    # 超出单字节范围或非法类型的密钥必须抛出 ValueError
    with pytest.raises(ValueError):
        xor_bytes(b"test", -1)
    with pytest.raises(ValueError):
        xor_bytes(b"test", 256)
    with pytest.raises(ValueError):
        xor_bytes(b"test", "0x42")
    with pytest.raises(ValueError):
        xor_bytes(b"test", True)
```

在项目根目录运行整套测试包：

```bash
python3 -m pytest test
```

**要点解析**：
- 在 Python 中 `bool` 是 `int` 的子类（`isinstance(True, int)` 为 `True`！），因此在严格校验单字节密钥的逆向工具里，排除 `isinstance(key, bool)` 并用单元测试锁定这一边界条件，是非常实用的防坑细节。
- 利用算法本身的数学不变量（如 XOR 的自反性、加密后长度不变）来写测试，在逆向验证自写解密脚本时极为高效。

</details>

<!-- NEXT_STEP_NAV_START -->
---

> ⬅️ 上一课：[Libraries（库与模块）](./06-cs50p-lecture-4-libraries.md) ｜ 📖 [本课目录](./README.md) ｜ ➡️ 下一课：[File I/O（文件输入与输出）](./08-cs50p-lecture-6-file-i-o.md)
