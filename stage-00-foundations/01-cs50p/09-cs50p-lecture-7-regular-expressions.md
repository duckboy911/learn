# CS50P Lecture 7：正则表达式（Regular Expressions）

> 📍 **当前位置**：[首页](../../README.md) › [🧭 通关向导](../../LEARNING-PATH.md) › [阶段 0](../README.md) › [0.1 Python 基础（CS50P）](./README.md) › 第 9 / 11 课

> | 项目 | 内容 |
> | :--- | :--- |
> | **所属阶段** | [阶段 0：通用打底——Python、计算机通识与 Linux](../README.md) |
> | **所属课程** | [0.1 Python 基础 — Harvard CS50P](./README.md)（第 9 / 11 课） |
> | **原视频 / 课程链接** | [CS50P - Lecture 7 - Regular Expressions（02:05:00）](https://www.youtube.com/watch?v=hy3sd9MOAcc&list=PLhQjrBD2T3817j24-GogXmWqO5Q5vYy0V&index=9) |
> | **官方参考资料** | [CS50P Lecture 7 Notes](https://cs50.harvard.edu/python/2022/notes/7/) ｜ [Problem Set 7](https://cs50.harvard.edu/python/2022/psets/7/) ｜ [Python `re` 模块官方文档](https://docs.python.org/3/library/re.html) |
> | **前置知识** | 已完成 CS50P Lecture 0–6（掌握字符串常用方法、条件判断、函数与标准库导入） |
> | **资料溯源** | 基于 Harvard CS50P Lecture 7（2022 版）官方课程讲义、大纲及 Python 3 `re` 标准库文档系统编写 |

---

## 本节学习目标

学完这一课，你将能够：

1. 理解**正则表达式（Regular Expressions）**的本质与**有限状态机（Finite State Machine）**工作模型，明白为何手工编写 `if/split` 难以应对复杂文本校验。
2. 熟练运用 Python 内置 `re` 模块的核心函数（`re.search`、`re.match`、`re.fullmatch`、`re.sub`、`re.findall`）以及**原始字符串（`r"..."`）**与转义规则。
3. 掌握常用元字符、量词（`.`、`*`、`+`、`?`、`{m,n}`）、锚点（`^`、`$`）、字符集（`[...]`、`[^...]`）、速记字符类（`\w`、`\d`、`\s`）及常用标志位（`re.IGNORECASE`、`re.MULTILINE`、`re.DOTALL`）。
4. 运用**捕获组 `(...)`**、**非捕获组 `(?:...)`** 与**海象运算符 `:=`**，完成数据校验（`validate.py`）、输入清洗重组（`format.py`）和信息提取（`twitter.py`）。
5. 将正则思维迁移至逆向工程热身场景：从反汇编文本、程序字符串表或日志流中精准批量提取函数调用、地址与特征模式。

---

## 核心英文术语对照表

> [!NOTE]
> 正则表达式不仅存在于 Python，更是 Linux 命令行（`grep`、`sed`、`awk`）、代码编辑器以及 IDA / Ghidra / YARA 等逆向工具的通用“文本搜索引擎”。建议直接记牢以下英文原词。

| 英文术语 | 中文含义 | 本课核心理解 |
| :--- | :--- | :--- |
| **Regular Expression (Regex)** | 正则表达式 | 一套用特殊符号描述文本结构“规则/模式”的迷你语言 |
| **Pattern** | 模式（匹配规则） | 传给 `re.search(pattern, string)` 的第一个参数，定义目标文本长什么样 |
| **Adversarial Input** | 对抗性输入 | 故意钻程序逻辑漏洞的异常输入（如在邮箱框里只输 `@@` 或 `@.`） |
| **Finite State Machine (FSM)** | 有限状态机 | 正则引擎底层的抽象计算模型：逐字符读取输入并在有限状态间跳转 |
| **Quantifier** | 量词 | 指定前一个字符或分组重复次数的符号，如 `*`、`+`、`?`、`{m,n}` |
| **Escape Character** | 转义字符 | 反斜杠 `\`，用于剥离特殊符号的语法含义（如 `\.` 表示普通小数点） |
| **Raw String** | 原始字符串 | 以 `r"..."` 书写的 Python 字符串，不提前解释 `\n` 等转义序列，原样交给正则引擎 |
| **Anchor** | 锚点 | 不消耗实际字符、只限定匹配位置的符号，如 `^`（开头）和 `$`（结尾） |
| **Character Set / Class** | 字符集合 / 字符类 | 用方括号 `[...]` 定义的一组允许字符（或 `\w`、`\d` 等预定义简写） |
| **Negated Set** | 取反字符集 | 以 `[^...]` 开头，表示“除了括号内字符之外的任意字符”（如 `[^@]`） |
| **Flag** | 标志位 | 改变正则引擎匹配行为的开关选项，如 `re.IGNORECASE`（忽略大小写） |
| **Capturing Group** | 捕获组 | 用圆括号 `(...)` 括起的部分，匹配成功后可通过 `match.group(n)` 提取内容 |
| **Non-capturing Group** | 非捕获组 | 用 `(?:...)` 括起的部分，只用于整体分组运算，不占捕获编号 |
| **Walrus Operator (`:=`)** | 海象运算符 | Python 3.8+ 引入的赋值表达式运算符，允许在 `if` 条件中边赋值边判断 |

---

## 一、从手写校验的困境出发：为什么要学正则表达式？

在编写任何接收外部数据的程序时，我们经常要回答一个问题：**“用户给的这段文本，格式到底合不合法？”**

CS50P Lecture 7 用一个最经典的场景切入——**校验电子邮箱地址（`validate.py`）**。我们先不借助任何高级工具，只用前面学过的字符串操作一步步硬写，亲眼看看“手工校验”会在哪里崩盘。

### 1.1 第一版到第三版：不断打补丁的手工校验

最直觉的想法是检查字符串里有没有 `@` 符号：

```python
# validate.py（第 1 版：仅检查 "@"）
# 读入用户输入并用 strip() 去掉首尾空白字符
email = input("What's your email? ").strip()

# 只要字符串中出现 "@" 就判为合法
if "@" in email:
    print("Valid")
else:
    print("Invalid")
```

运行测试：

```bash
python3 validate.py
```

```text
What's your email? malan@harvard.edu
Valid
```

看起来似乎能跑，但如果用户是个调皮的“对抗性测试者（Adversarial User）”，直接输入 `@@`，程序依然会输出 `Valid`！

于是我们打上第一个补丁：要求同时包含 `@` 和 `.`：

```python
# validate.py（第 2 版：同时检查 "@" 和 "."）
email = input("What's your email? ").strip()

if "@" in email and "." in email:
    print("Valid")
else:
    print("Invalid")
```

然而用户输入 `@.` 两个字符，照样轻松绕过！我们继续打补丁——用 `split("@")` 把邮箱拆成用户名和域名，检查用户名非空且域名以 `.edu` 结尾：

```python
# validate.py（第 3 版：使用 split 与 endswith）
email = input("What's your email? ").strip()

# 按 "@" 切分出用户名与域名两部分
username, domain = email.split("@")

# 检查 username 非空，且 domain 以 ".edu" 结尾
if username and domain.endswith(".edu"):
    print("Valid")
else:
    print("Invalid")
```

这个版本拦住了 `malan@harvard`（没有 `.edu`），但依然漏洞百出：
- 如果用户输入 `malan@.edu`，`username` 是 `"malan"`、`domain` 是 `".edu"`，程序居然判为 `Valid`；
- 如果用户输入一个根本不含 `@` 的字符串（比如 `"hello"`），或者包含两个 `@`（比如 `"a@b@c.edu"`），`username, domain = email.split("@")` 会直接抛出 `ValueError` 导致程序崩溃！

你可以继续写几十行 `if / elif` 补丁，但代码很快会变成一团无法维护的乱麻。为了解决“用简洁、精确的语言描述文本模式”这一通用难题，计算机科学诞生了**正则表达式（Regular Expressions）**。

### 1.2 引入 Python `re` 模块与 `re.search()`

Python 标准库内置了专门处理正则表达式的 `re` 模块。其中最常用、最核心的函数是 `re.search`，其函数签名为：

```python
re.search(pattern, string, flags=0)
```

- `pattern`：描述规则的正则表达式字符串；
- `string`：待检查的目标文本；
- `flags`：可选标志位（默认 `0`，第三节详讲）；
- **返回值**：如果匹配成功，返回一个 **`Match` 对象**（在布尔判断中视为 `True`）；如果未找到匹配，返回 **`None`**（在布尔判断中视为 `False`）。

先把 `validate.py` 改写成调用 `re.search` 的骨架：

```python
# validate.py（第 4 版：引入 re.search）
import re

email = input("What's your email? ").strip()

# 在 email 字符串中搜索字面量 "@"
if re.search("@", email):
    print("Valid")
else:
    print("Invalid")
```

目前这版功能和第 1 版完全一样，因为我们的 `pattern` 还只是一个普通字面量 `"@"`。接下来，我们正式解锁正则表达式的“符号词汇表”。

---

## 二、正则表达式核心语法与状态机本质

### 2.1 通配符与量词（Quantifiers）

正则表达式的威力来自一批具有特殊含义的**元字符（Metacharacters）**。先掌握最核心的 6 个符号：

| 符号 | 英文说明 | 中文含义 | 示例与匹配结果 |
| :---: | :--- | :--- | :--- |
| `.` | any character except a newline | 除换行符 `\n` 外的**任意单个字符** | `a.c` 匹配 `abc`、`a1c`、`a@c` |
| `*` | 0 or more repetitions | 前面那一项重复 **0 次或多次** | `ab*` 匹配 `a`、`ab`、`abbb` |
| `+` | 1 or more repetitions | 前面那一项重复 **1 次或多次** | `ab+` 匹配 `ab`、`abbb`，不匹配 `a` |
| `?` | 0 or 1 repetition | 前面那一项出现 **0 次或 1 次**（即可选） | `https?` 匹配 `http` 或 `https` |
| `{m}` | `m` repetitions | 前面那一项精确重复 **`m` 次** | `a{3}` 只匹配 `aaa` |
| `{m,n}` | `m` to `n` repetitions | 前面那一项重复 **`m` 到 `n` 次** | `a{2,4}` 匹配 `aa`、`aaa`、`aaaa` |

现在我们把 `validate.py` 中的 `"@"` 升级为 `".+@.+"`：

```python
# validate.py（第 5 版：使用 .+ 要求 @ 左右至少各有 1 个字符）
import re

email = input("What's your email? ").strip()

# ".+" 表示“1 个或多个任意非换行字符”
if re.search(".+@.+", email):
    print("Valid")
else:
    print("Invalid")
```

运行测试：输入 `malan@` 会得到 `Invalid`，输入 `malan@harvard.edu` 得到 `Valid`。

### 2.2 底层原理：正则引擎是如何工作的？（有限状态机）

为什么写成 `".+@.+"` 而不是 `".*@.*"`？CS50P 在课堂上专门画出了**有限状态机（Finite State Machine, FSM）**来揭示正则引擎的底层运行机制。

当你把一个正则表达式交给 `re.search` 时，正则引擎会在内部把它编译成一台“按状态流转的小机器”，从左到右逐个吞入输入字符：

- 如果你写的是 `.*@.*`：状态 `q0` 允许 0 个字符直接跳转到 `@`，因此即使输入单独一个 `"@"` 也能一路走到终态，判为 `Valid`；
- 而当你写的是 `.+@.+`：引擎在进入 `@` 之前**必须强制消耗至少 1 个非换行字符**，跨过 `@` 之后也**必须再消耗至少 1 个非换行字符**，才能到达终态！

下面用流程图直观展示 `.+@.+` 的有限状态机流转过程：

```mermaid
flowchart LR
    Q0(["q0: 起始状态"]) -->|"读入第 1 个非换行字符"| Q1["q1: 用户名阶段"]
    Q1 -->|"继续读入 0 或多个非换行字符"| Q1
    Q1 -->|"读入字面量 @"| Q2["q2: 已跨过 @ 分隔符"]
    Q2 -->|"读入第 1 个非换行字符"| Q3["q3: 域名阶段"]
    Q3 -->|"继续读入 0 或多个非换行字符"| Q3
    Q3 -->|"路径闭合"| Q4(["q4: 终态 匹配成功"])
```

从状态机视角看，正则表达式根本不是玄学——它本质上就是一张**字符驱动的状态转移图**。

### 2.3 转义字符 `\` 与原始字符串 `r"..."`

接着我们希望限定邮箱以 `.edu` 结尾。新手最容易顺手写成：

```python
if re.search(".+@.+.edu", email):
```

但是测试一下就会发现：`malan@harvard?edu` 竟然输出了 `Valid`！原因很简单——在正则语法里，`.` 代表“任意字符”，所以 `".edu"` 匹配了 `"?edu"`！

要想让 `.` 回归普通的“小数点”含义，必须在它前面加反斜杠 `\` 进行**转义（Escaping）**，写成 `\.`。与此同时，CS50P 引入了 Python 正则编程的黄金习惯——**原始字符串（Raw String）**，即在引号前面加字母 `r`：

```python
# validate.py（第 6 版：使用原始字符串 r"..." 与转义字符 \.）
import re

email = input("What's your email? ").strip()

# r"..." 告诉 Python 解释器不要提前解释反斜杠，原样把 "\." 交给 re 引擎
if re.search(r".+@.+\.edu", email):
    print("Valid")
else:
    print("Invalid")
```

**为什么要坚持写 `r"..."`？** 因为 Python 解释器读取普通字符串时，会抢在 `re` 模块之前先解释一遍反斜杠：
- 普通字符串 `"\n"` 会被 Python 变成**1 个换行符**；而原始字符串 `r"\n"` 保留为 **`\` 和 `n` 两个字符**；
- 如果不加 `r`，你在正则里想写单词边界 `\b`，Python 会先把它变成 ASCII 退格控制字符（Backspace, `0x08`），导致正则静默失效！加上 `r"..."` 可以彻底杜绝这种“双重转义灾难”。

### 2.4 锚点（Anchors）：锁死开头 `^` 与结尾 `$`

测试第 6 版代码时，如果我们输入一整句话：

```text
What's your email? My email address is malan@harvard.edu.
Valid
```

居然又判为 `Valid` 了！原因在于 **`re.search` 只要在字符串的任意子串里找到了匹配，就会返回成功**——它在句子中间找到了 `malan@harvard.edu`，完全忽略了前后的垃圾文本！

要强制要求**整个字符串**从头到尾严格符合模式，我们需要两个**锚点（Anchors）**：
- `^`：匹配字符串的**开头**；
- `$`：匹配字符串的**结尾**（或字符串末尾换行符之前）。

加上锚点后：

```python
# validate.py（第 7 版：用 ^ 和 $ 锁定整串边界）
import re

email = input("What's your email? ").strip()

if re.search(r"^.+@.+\.edu$", email):
    print("Valid")
else:
    print("Invalid")
```

现在再输入 `"My email address is malan@harvard.edu."`，因为开头不是单纯的用户名、结尾多了一个句号，程序会果断返回 `Invalid`。

### 2.5 字符集合 `[...]`、取反集合 `[^...]` 与预定义字符类

第 7 版仍然可以被对抗性输入攻破：如果用户输入 `malan@@@harvard.edu`，因为 `.+` 也能匹配 `@` 字符，前面一个 `.+` 吞掉了 `malan@@`，紧接着匹配第 3 个 `@`，最后匹配 `harvard.edu`，结果还是 `Valid`！

我们需要把过于宽松的 `.` 替换为更精确的**字符集合（Character Set）**：

- **`[...]`**：匹配方括号里列出的**任意一个**字符（支持用 `-` 表示范围，例如 `[a-zA-Z0-9_]`）；
- **`[^...]`**：注意 `^` 放在方括号**内部最前面**时，不再表示开头锚点，而是表示**取反（Negation）**——匹配**除了括号内字符之外**的任意单个字符。例如 `[^@]` 表示“不是 `@` 的任意字符”。

一步步收紧规则：

```python
# 第 8 版：用 [^@] 禁止用户名和域名部分再次出现 "@"
if re.search(r"^[^@]+@[^@]+\.edu$", email):
    ...

# 第 9 版：只允许英文字母、数字和下划线
if re.search(r"^[a-zA-Z0-9_]+@[a-zA-Z0-9_]+\.edu$", email):
    ...
```

像 `[a-zA-Z0-9_]` 和 `[0-9]` 这种组合在日常编程中太常见了，因此正则引擎提供了以下**预定义字符类速记符**（注意规律：小写代表“属于某类”，对应的大写代表“不属于某类”）：

| 速记符 | 含义 | 等价写法（ASCII 语义） | 常见用途 |
| :---: | :--- | :--- | :--- |
| `\d` | 数字字符（decimal digit） | `[0-9]` | 匹配端口号、年份、IPv4 数字段 |
| `\D` | 非数字字符 | `[^0-9]` | 过滤掉所有数字 |
| `\s` | 空白字符（whitespace） | `[ \t\n\r\f\v]` | 匹配空格、制表符、换行符 |
| `\S` | 非空白字符 | `[^ \t\n\r\f\v]` | 匹配连续的词或 Token |
| `\w` | 单词字符（word character） | `[a-zA-Z0-9_]`（含 Unicode 字母数字） | 匹配变量名、用户名、函数符号名 |
| `\W` | 非单词字符 | `[^a-zA-Z0-9_]` | 匹配标点、运算符、分隔符 |

有了 `\w`，第 9 版立刻变得清爽无比：

```python
# validate.py（第 10 版：使用 \w 简化单词字符集）
import re

email = input("What's your email? ").strip()

if re.search(r"^\w+@\w+\.edu$", email):
    print("Valid")
else:
    print("Invalid")
```

如果我们还想支持多级子域名（比如 `malan@cs50.harvard.edu`），或者允许 `.com` / `.edu` / `.gov` / `.net` / `.org` 多种后缀，可以引入**分组 `(...)`** 与 **逻辑或 `|`**（表示“左或右任选其一”）：

- `(\w+\.)?`：把“一段域名单词 + 一个小数点”打包成一个整体，再用 `?` 修饰为“出现 0 次或 1 次”，于是 `harvard.edu` 和 `cs50.harvard.edu` 都能匹配；
- `\.(com|edu|gov|net|org)$`：支持五种常见顶级域名后缀。

> [!TIP]
> **逆向视角衔接 1——二进制特征搜寻与状态机直觉**：在逆向分析一个陌生的 ELF 或 PE 可执行文件时，第一轮信息收集往往是运行 `strings binary | grep -E ...` 或用 Python `re` 扫描原始字节流，快速捞出硬编码的 URL、IP 地址、邮箱、路径、加密常量或 CTF 中的 `flag{[a-zA-Z0-9_-]+}` 特征。此外，恶意软件检测广泛使用的 **YARA 规则**就原生内置了正则表达式匹配引擎；而你在本节学到的**有限状态机（FSM）**模型，更是日后在反汇编代码里识别网络协议解析器、词法分析器以及控制流平坦化（CFF）混淆分发器的核心思维工具。

---

## 三、大小写敏感与正则标志位（Case Sensitivity & Flags）

在 `validate.py` 第 10 版中，如果你输入大写邮箱 `MALAN@HARVARD.EDU`，程序会输出什么？

```text
What's your email? MALAN@HARVARD.EDU
Invalid
```

为什么？因为 `\w` 虽然同时包含大小写字母，但末尾写死的 `\.edu` **默认严格区分大小写（Case-Sensitive）**，无法匹配 `.EDU`！

### 3.1 使用 `flags` 参数：三大常用标志位

诚然，你可以把输入改成 `email.lower()`，但这会破坏原始输入的大小写形态。更地道的正则做法是给 `re.search` 传入第三个参数 **`flags`**，开启 `re.IGNORECASE`：

```python
# validate.py（最终版：支持子域名 + 忽略大小写）
import re

email = input("What's your email? ").strip()

# (\w+\.)? 允许可选的一级子域名，例如 cs50.harvard.edu
# re.IGNORECASE 让整个正则匹配忽略大小写
if re.search(r"^\w+@(\w+\.)?\w+\.edu$", email, re.IGNORECASE):
    print("Valid")
else:
    print("Invalid")
```

运行多种测试用例验证：

```text
输入 'malan@harvard.edu'              -> Valid
输入 'MALAN@CS50.HARVARD.EDU'         -> Valid
输入 'malan@@@harvard.edu'            -> Invalid
输入 'malan@harvard?edu'              -> Invalid
输入 'My email is malan@harvard.edu'  -> Invalid
```

Python `re` 模块中最常用的三个内置标志位如下：

| 标志位（全称 / 简写） | 核心作用 | 典型使用场景 |
| :--- | :--- | :--- |
| `re.IGNORECASE` / `re.I` | 忽略英文字母大小写 | 校验邮箱、域名、十六进制前缀（`0x` / `0X`） |
| `re.MULTILINE` / `re.M` | 让 `^` 和 `$` 不仅匹配整串首尾，还匹配**每一行的行首和行尾** | 逐行扫描多行日志文件、多行反汇编输出 |
| `re.DOTALL` / `re.S` | 让 `.` 也能匹配换行符 `\n`（默认 `.` 不匹配 `\n`） | 跨多行提取 HTML 标签块、多行注释或协议报文 |

如果需要同时开启多个标志位，可以使用**按位或运算符 `|`** 组合，例如：

```python
re.search(pattern, text, re.IGNORECASE | re.MULTILINE)
```

### 3.2 `re.search`、`re.match`、`re.fullmatch` 与 `re.findall` 辨析

CS50P 讲义特别提醒我们：`re` 模块除了 `re.search`，还有几个名字非常像的兄弟函数，它们的匹配边界截然不同：

| 函数 | 匹配范围 | 失败返回值 | 典型用途 |
| :--- | :--- | :--- | :--- |
| `re.search(pat, s)` | 扫描整个字符串，返回**第一个**匹配的子串 | `None` | 在长文本中搜索是否存在目标模式，或配合 `^...$` 做整串校验 |
| `re.match(pat, s)` | **自动从字符串开头**开始匹配（相当于隐含 `^`，但不要求到结尾） | `None` | 校验字符串是否以某种特定前缀开头 |
| `re.fullmatch(pat, s)` | 要求**整个字符串**完全匹配（相当于隐含 `^...$`） | `None` | 严格的整串格式校验（如密码、邮箱、IP 格式） |
| `re.findall(pat, s)` | 扫描整个字符串，返回**所有不重叠匹配项的列表** | `[]`（空列表） | 从日志、网页、反汇编代码中一次性批量提取全部目标 |

> [!WARNING]
> **常见坑点与避坑指南**：
> 1. **漏写锚点导致校验被绕过**：使用 `re.search` 做合法性校验却忘写 `^` 和 `$`（或未改用 `re.fullmatch`），会导致 `"合法邮箱; rm -rf /"` 这类拼接了恶意载荷的输入被误判为合法！在安全开发与漏洞审计中，这是高频出现的输入校验绕过漏洞。
> 2. **默认“贪婪匹配（Greedy）”吞噬过多内容**：量词 `*`、`+` 默认尽可能**往长了吃**。例如对文本 `"<b>hello</b><b>world</b>"` 使用 `r"<b>.+</b>"`，它会一口气从第一个 `<b>` 匹配到最后一个 `</b>`，而不是在第一个 `</b>` 停下！若需改为**非贪婪（懒惰）匹配**，在量词后加 `?` 即可，写成 `r"<b>.+?</b>"`。
> 3. **别在生产环境徒手复刻 RFC 邮箱标准**：CS50P 课堂专门展示过浏览器官方 HTML 规范采用的完整邮箱正则，长达上百个字符且极其晦涩（需要兼顾点号、加号、引号、域名标签长度限制等）。自己练习写 `validate.py` 用来理解正则极好，但真正上线业务时，应优先选用经过充分审计的成熟校验库，或者直接发送验证邮件。

---

## 四、清洗与规范化用户输入（`format.py`）

正则表达式不仅能回答“对不对（Valid / Invalid）”，还能帮你**拆解、重组并清洗杂乱无章的用户数据**。

### 4.1 场景：统一姓名格式

假设程序请用户输入英文姓名。大多数人会输入 `"David Malan"`（名在前、姓在后），但也总有人习惯按花名册格式输入 `"Malan, David"`，甚至漏打空格写成 `"Malan,David"` 或多打好几个空格写成 `"Malan,   David"`。

先看看只用普通字符串方法的写法：

```python
# format.py（第 1 版：手工 split 清洗）
name = input("What's your name? ").strip()

if "," in name:
    # 强行按 ", "（逗号+单个空格）切分
    last, first = name.split(", ")
    name = f"{first} {last}"

print(f"hello, {name}")
```

只要用户输入 `"Malan,David"`（逗号后面没有空格），`name.split(", ")` 就只返回 1 个元素的列表，立刻引发 `ValueError: not enough values to unpack (expected 2, got 1)` 崩溃！

### 4.2 捕获组 `(...)` 与 `Match` 对象

借助正则表达式中的**圆括号 `(...)`**，我们可以把模式中关心的子部分“圈起来”单独抓取出来，这叫做**捕获组（Capturing Groups）**。

```python
# format.py（第 2 版：利用捕获组提取姓与名）
import re

name = input("What's your name? ").strip()

# 第 1 个 (.+) 捕获逗号前的姓氏，第 2 个 (.+) 捕获逗号和任意数量空格后的名字
matches = re.search(r"^(.+), *(.+)$", name)
if matches:
    # group(1) 对应第 1 对圆括号，group(2) 对应第 2 对圆括号
    last = matches.group(1)
    first = matches.group(2)
    name = f"{first} {last}"

print(f"hello, {name}")
```

请仔细观察 `matches` 对象如何切分输入字符串 `"Malan,   David"`：

```text
原始字符串:   "Malan,   David"
正则模式:     ^ ( . + ) ,  *  ( . + ) $
                └──┬──┘       └──┬──┘
                   │             │
  group(0) ────────┴─────────────┴──▶  "Malan,   David"  (整个匹配结果)
  group(1) ────────┘                ▶  "Malan"           (第 1 个捕获组)
  group(2) ──────────────────────┘  ▶  "David"           (第 2 个捕获组)
  groups()                          ▶  ("Malan", "David") (全部捕获组构成的元组)
```

> [!NOTE]
> **重要细节：捕获组编号从 `1` 开始！**
> 在 Python 里列表索引从 `0` 开始，但 `Match` 对象的 `group(0)` 永远保留给**整条正则匹配到的完整子串**，用户自己写的圆括号捕获组从 **`group(1)`**、**`group(2)`** 依次编号！如果你需要一次性拆包全部捕获组，也可以写 `last, first = matches.groups()`。

为了让空白符兼容制表符等各种空白，并防止类似 `"Malan, David, Jr."` 触发第一个 `.+` 过度贪婪吞掉第一个逗号，可以进一步优化为 `r"^(.+?),\s*(.+)$"`：
- `.+?`：非贪婪匹配到**第一个逗号**即停；
- `\s*`：匹配逗号后 0 个或多个任意空白字符。

### 4.3 海象运算符（Walrus Operator `:=`）

观察第 2 版代码里的这两行：

```python
matches = re.search(r"^(.+),\s*(.+)$", name)
if matches:
```

先赋值、再在下一行判断这个变量是不是真值，在写正则代码时几乎无处不在。从 Python 3.8 开始，语言引入了**海象运算符 `:=`**（因为横过来看像一只长着眼睛和两颗獠牙的海象），它允许你在 `if` 条件表达式内部**先赋值，再立刻把赋得的值拿来判断真假**：

```python
# format.py（最终版：结合捕获组与海象运算符）
import re

name = input("What's your name? ").strip()

# 边把 re.search() 的返回值赋给 matches，边判断其是否非 None
if matches := re.search(r"^(.+?),\s*(.+)$", name):
    # 直接交换第 2 组和第 1 组的位置并重新拼接
    name = f"{matches.group(2)} {matches.group(1)}"

print(f"hello, {name}")
```

终端运行测试：

```bash
python3 format.py
```

```text
What's your name? Malan,   David
hello, David Malan
```

再试一次无空格和正常语序：

```text
What's your name? Malan,David
hello, David Malan

What's your name? David Malan
hello, David Malan
```

短小精悍，逻辑清晰，没有任何冗余代码。

---

## 五、从非结构化文本中精准提取信息（`twitter.py`）

接下来看 CS50P Lecture 7 的第三个实战项目 `twitter.py`：**用户输入他的 Twitter（现 X）主页链接，程序精准提取出用户名**。

现实中用户输入五花八门，可能包括：
- `https://twitter.com/davidjmalan`
- `http://www.twitter.com/davidjmalan`
- `twitter.com/davidjmalan`
- 甚至不小心粘贴错的其他网站：`https://google.com/`

### 5.1 尝试一：普通字符串替换（漏洞重重）

如果只用 `str.replace` 或 `str.removeprefix`：

```python
# twitter.py（第 1 版：removeprefix 的局限）
url = input("URL: ").strip()

# removeprefix 比 replace 更安全（只在开头匹配时剥离），但只能处理固定前缀
username = url.removeprefix("https://twitter.com/")
print(f"Username: {username}")
```

只要用户少打了一个 `s`（输入 `http://twitter.com/davidjmalan`），或者加了 `www.`，前缀剥离就彻底失效。

### 5.2 尝试二：使用 `re.sub()` 做正则替换（警惕静默放行坑！）

`re` 模块提供了一个类似加强版 `replace` 的函数——**`re.sub(pattern, repl, string, count=0, flags=0)`**，它能在 `string` 中找到匹配 `pattern` 的部分，并全部替换为 `repl`：

```python
# twitter.py（第 2 版：使用 re.sub 剥离多种可能的前缀）
import re

url = input("URL: ").strip()

# (https?://)? 表示协议部分可选，且 s 可有可无
# (www\.)?     表示 www. 可选
username = re.sub(r"^(https?://)?(www\.)?twitter\.com/", "", url)
print(f"Username: {username}")
```

这一版已经能完美兼容 `https://`、`http://`、`www.` 和省略协议四种写法。**但它隐藏着一个致命的逻辑缺陷！**

试着输入一个完全不相关的网址：

```text
URL: https://google.com/
Username: https://google.com/
```

为什么？因为 `re.sub` 的语义是“**找到就替换，找不到就原样返回原字符串**”。用户明明输入了非法域名，`re.sub` 却既不报错也不返回 `None`，而是把 `https://google.com/` 堂而皇之地当成了用户名！

### 5.3 尝试三：回归 `re.search()` + 非捕获组 `(?:...)`

既然既要**验证来源域名合法**，又要**精准提取用户名**，就必须回到 `re.search` + 捕获组！

如果我们这样写：

```python
if matches := re.search(r"^(https?://)?(www\.)?twitter\.com/(.+)$", url, re.IGNORECASE):
    print(f"Username: {matches.group(3)}")
```

注意一个别扭的地方：为了给 `https?://` 和 `www\.` 加上 `?`（可选），我们给它们套了圆括号，导致它们霸占了 `group(1)` 和 `group(2)`，真正想要的用户名被迫顺延成了 `group(3)`！以后一旦在前面多加一个括号，所有下标都会跟着错位。

解决办法正是**非捕获组（Non-capturing Group）`(?:...)`**：在左括号后面紧跟 `?:`，告诉正则引擎“**这个括号只负责逻辑分组，不要把它算进捕获组编号**”！同时把用户名限制为 Twitter 实际允许的字符集 `[a-z0-9_]+`：

```python
# twitter.py（最终版：非捕获组 + 精准提取 + 拦截非法域名）
import re

url = input("URL: ").strip()

# (?:https?://)? 和 (?:www\.)? 仅做分组，不占捕获编号
# 唯一的捕获组 ([a-z0-9_]+) 稳稳对应 matches.group(1)
if matches := re.search(r"^(?:https?://)?(?:www\.)?twitter\.com/([a-z0-9_]+)$", url, re.IGNORECASE):
    print(f"Username: {matches.group(1)}")
else:
    print("Invalid Twitter URL")
```

整套提取与拦截流程如下所示：

```mermaid
flowchart TD
    IN["读取用户输入的 url"] --> STRIP["url.strip() 去除首尾空白"]
    STRIP --> SEARCH["re.search 匹配协议与域名并捕获用户名"]
    SEARCH --> CHECK{"是否匹配成功?"}
    CHECK -->|"是 (返回 Match 对象)"| GROUP["读取 matches.group(1)"]
    GROUP --> OUT["输出合法 Username"]
    CHECK -->|"否 (返回 None)"| REJECT["拒绝非法域名或异常格式"]
```

实测终端输出：

```text
URL: https://twitter.com/davidjmalan      -> Username: davidjmalan
URL: http://www.twitter.com/davidjmalan   -> Username: davidjmalan
URL: twitter.com/david_malan              -> Username: david_malan
URL: https://google.com/davidjmalan       -> Invalid Twitter URL
```

> [!TIP]
> **逆向视角衔接 2——批量解析日志与反汇编文本**：在逆向工程与 CTF 实战中，你经常面对成千上万行 `objdump` 反汇编输出、GDB 调试记录或网络抓包转储。用 `re.findall` / `re.finditer` 搭配非捕获组 `(?:...)` 与捕获组 `(...)`，几十秒就能写出自动化解析脚本：
> ```python
> import re
>
> # 模拟从二进制 strings 输出中提取隐藏的 IP:Port 通信地址
> dump_text = "init ok; connect to 192.168.10.42:4444; backup 10.0.0.8:8080; done"
> endpoints = re.findall(r"\b(\d{1,3}(?:\.\d{1,3}){3}):(\d{1,5})\b", dump_text)
> for ip, port in endpoints:
>     print(f"发现可疑外联端点 -> IP: {ip}, Port: {port}")
> # 输出:
> # 发现可疑外联端点 -> IP: 192.168.10.42, Port: 4444
> # 发现可疑外联端点 -> IP: 10.0.0.8, Port: 8080
> ```
> 注意这里 `(?:\.\d{1,3}){3}` 正是用非捕获组避免 `re.findall` 把最后一段小数点内容单独拆出来，只留下干净的 `(ip, port)` 元组！

---

## 六、本节核心语法速查（Summing Up）

学完本课，你可以把下表当作日常写脚本的速查手册：

| 分类 | 语法 | 含义与作用 |
| :--- | :--- | :--- |
| **通配与转义** | `.` / `\.` | 任意非换行字符 / 字面量小数点（配合 `r"..."` 原始字符串使用） |
| **量词** | `*` / `+` / `?` | 0 或多次 / 1 或多次 / 0 或 1 次（后加 `?` 变为非贪婪，如 `.+?`） |
| **精确次数** | `{m}` / `{m,n}` | 精确 `m` 次 / `m` 到 `n` 次重复 |
| **边界锚点** | `^` / `$` / `\b` | 字符串开头 / 字符串结尾 / 单词边界 |
| **字符集合** | `[a-z]` / `[^@]` | 允许的字符范围 / 排除 `@` 之外的任意字符 |
| **预定义类** | `\w` `\d` `\s` | 单词字符 / 数字 / 空白符（对应大写 `\W` `\D` `\S` 为取反） |
| **分组与分支** | `(...)` / `(?:...)` / `A\|B` | 捕获组 / 非捕获组 / 二选一分支 |
| **常用函数** | `re.search` / `re.fullmatch` / `re.sub` / `re.findall` | 搜索首项 / 整串匹配 / 模式替换 / 提取全部匹配列表 |
| **标志位** | `re.IGNORECASE` / `re.MULTILINE` / `re.DOTALL` | 忽略大小写 / 多行锚点模式 / `.` 匹配换行符 |

> [!TIP]
> **逆向视角衔接 3——安全审计中的 ReDoS（正则拒绝服务）**：Python 的 `re` 引擎底层采用**回溯（Backtracking）算法**实现 NFA 状态机。当你在审计别人写的服务端程序或二进制内嵌脚本时，如果看到嵌套量词（例如 `r"^(a+)+$"`）去校验用户可控输入，一旦攻击者构造 `"aaaaaaaaaaaaaaaaaaaaaaaaaaaa!"`，引擎的回溯次数会呈指数级爆炸，瞬间把 CPU 跑满到 100%——这就是著名的 **ReDoS（Regular Expression Denial of Service）** 漏洞。今后自己写正则也要避免重叠嵌套量词，保持模式简洁确定。

---

## 课后动手小练习

请务必自己动手编写并测试边界用例，再展开参考答案核对。

### 练习 1：IPv4 地址校验器（改编自 CS50P Problem Set 7 *NUMB3RS*）

编写函数 `validate_ip(ip)`，接收一个字符串，判断其是否为合法的 IPv4 地址（返回 `True` 或 `False`）：
- 格式必须为四段十进制数并用 `.` 分隔（如 `127.0.0.1`、`255.255.255.0`）；
- 每段数字范围必须在 `0` 到 `255` 之间；
- 不允许出现多余的前导零（如 `192.168.01.1` 应返回 `False`，但单独的 `0` 合法）；
- 前后不允许夹杂多余字符（如 `cat`、`275.3.6.28` 均返回 `False`）。

<details>
<summary>点击查看参考答案与解析</summary>

```python
import re


def main():
    ip = input("IPv4 Address: ")
    print(validate_ip(ip))


def validate_ip(ip: str) -> bool:
    # 步骤 1：先用正则严格校验“四段 1~3 位数字用点号连接”的结构，并捕获 4 个数字段
    matches = re.search(r"^(\d{1,3})\.(\d{1,3})\.(\d{1,3})\.(\d{1,3})$", ip.strip())
    if not matches:
        return False

    # 步骤 2：遍历 4 个捕获组，用清晰易懂的 Python 逻辑校验数值范围与前导零
    for part in matches.groups():
        # 长度大于 1 且以 "0" 开头视为非法前导零（如 "01"、"00"）
        if len(part) > 1 and part.startswith("0"):
            return False
        # 检查十进制数值是否落在 0~255 之间
        if not (0 <= int(part) <= 255):
            return False

    return True


if __name__ == "__main__":
    main()
```

**要点解析**：
1. 这道题体现了极重要的工程权衡：**不要把所有数值范围校验都硬塞进一条极难读懂的正则里**。先用 `re.search` 锁定格式骨架并捕获字段，再交给 Python `int()` 做范围校验，可读性与可维护性远胜纯正则写法。
2. 别忘了给 `.` 转义为 `\.`，并加上 `^` 与 `$` 锁死边界。

</details>

### 练习 2：HTML YouTube 嵌入链接提取器（改编自 CS50P Problem Set 7 *Watch on YouTube*）

编写函数 `parse_youtube(html)`：从一段包含 `<iframe>` 的 HTML 字符串中提取出嵌入的 YouTube 视频 ID，并转换为短链接格式 `https://youtu.be/<视频ID>`；如果输入不包含合法的 YouTube 嵌入地址则返回 `None`。

示例输入：
```html
<iframe width="560" height="315" src="https://www.youtube.com/embed/xvFZjo5PgG0" title="YouTube"></iframe>
```
期望返回：`"https://youtu.be/xvFZjo5PgG0"`（需同时兼容 `http://`、`https://`、有无 `www.`）。

<details>
<summary>点击查看参考答案与解析</summary>

```python
import re


def main():
    sample_1 = '<iframe width="560" height="315" src="https://www.youtube.com/embed/xvFZjo5PgG0" title="YouTube"></iframe>'
    sample_2 = '<iframe src="http://youtube.com/embed/hy3sd9MOAcc"></iframe>'
    sample_3 = '<iframe src="https://example.com/embed/12345"></iframe>'

    print(parse_youtube(sample_1))  # https://youtu.be/xvFZjo5PgG0
    print(parse_youtube(sample_2))  # https://youtu.be/hy3sd9MOAcc
    print(parse_youtube(sample_3))  # None


def parse_youtube(html: str):
    # [^>]* 保证 src 属性一定位于当前 <iframe ...> 标签内部，不会跨标签乱匹配
    # \ssrc= 要求 src= 前面必须是空白字符，避免误匹配 data-src= 等自定义属性
    # (?:www\.)? 为非捕获组，([a-zA-Z0-9_-]+) 捕获视频 ID 到 group(1)
    pattern = r'<iframe[^>]*\ssrc="https?://(?:www\.)?youtube\.com/embed/([a-zA-Z0-9_-]+)"'
    if matches := re.search(pattern, html):
        return f"https://youtu.be/{matches.group(1)}"
    return None


if __name__ == "__main__":
    main()
```

**要点解析**：
1. 外层字符串改用单引号 `'...'`，这样内部 HTML 的双引号 `"` 就不必写成 `\"`，整条正则更清爽。
2. 灵活运用取反集合 `[^>]*` 限制匹配停留在当前标签闭合符 `>` 之前，这是解析半结构化文本时的实用技巧。

</details>

### 练习 3：逆向热身——反汇编文本中的 `call` 指令提取器

下面是一段模拟 `objdump -d` 输出的 x86-64 反汇编多行文本。请编写 Python 脚本，利用 `re.findall` 配合 `re.MULTILINE` 标志位和捕获组，提取出**每一条 `call` 指令**的：
1. 该指令所在的十六进制地址；
2. 被调用的目标地址；
3. 尖括号 `<...>` 里的目标函数名。

并按 `0x<指令地址> -> call 0x<目标地址> (<函数名>)` 的格式打印出来：

```python
disasm = """
  401136:	55                   	push   rbp
  401137:	48 89 e5             	mov    rbp,rsp
  40113a:	48 8d 3d c3 0e 00 00 	lea    rdi,[rip+0xec3]
  401141:	e8 ba fe ff ff       	call   401000 <puts@plt>
  401146:	bf 2a 00 00 00       	mov    edi,0x2a
  40114b:	e8 30 00 00 00       	call   401180 <check_flag>
  401150:	b8 00 00 00 00       	mov    eax,0x0
"""
```

<details>
<summary>点击查看参考答案与解析</summary>

```python
import re

disasm = """
  401136:	55                   	push   rbp
  401137:	48 89 e5             	mov    rbp,rsp
  40113a:	48 8d 3d c3 0e 00 00 	lea    rdi,[rip+0xec3]
  401141:	e8 ba fe ff ff       	call   401000 <puts@plt>
  401146:	bf 2a 00 00 00       	mov    edi,0x2a
  40114b:	e8 30 00 00 00       	call   401180 <check_flag>
  401150:	b8 00 00 00 00       	mov    eax,0x0
"""

# ^\s*([0-9a-f]+):       在每行开头跳过空白，捕获冒号前的十六进制指令地址
# .*?\bcall\s+           非贪婪跳过机器码字节，匹配独立的 call 助记符及后续空白
# ([0-9a-f]+)\s+         捕获目标函数十六进制地址
# <([^>]+)>              捕获尖括号内的函数符号名（用 [^>]+ 匹配直到 > 结束）
pattern = r"^\s*([0-9a-f]+):.*?\bcall\s+([0-9a-f]+)\s+<([^>]+)>"

# 开启 re.MULTILINE 让 ^ 匹配每一行的开头
calls = re.findall(pattern, disasm, re.MULTILINE)

for src_addr, dst_addr, func_name in calls:
    print(f"0x{src_addr} -> call 0x{dst_addr} ({func_name})")
```

典型输出：

```text
0x401141 -> call 0x401000 (puts@plt)
0x40114b -> call 0x401180 (check_flag)
```

**要点解析**：
1. 在多行反汇编文本里，`re.MULTILINE` 至关重要——如果不开启它，`^` 只会匹配整个字符串最开头的那一行，后续行统统匹配不到。
2. 当正则表达式包含多个捕获组时，`re.findall()` 会直接返回由**元组**组成的列表 `[('401141', '401000', 'puts@plt'), ...]`，非常适合直接用 `for a, b, c in calls:` 优雅解包。

</details>

<!-- NEXT_STEP_NAV_START -->
---

> ⬅️ 上一课：[File I/O（文件输入与输出）](./08-cs50p-lecture-6-file-i-o.md) ｜ 📖 [本课目录](./README.md) ｜ ➡️ 下一课：[Object-Oriented Programming（面向对象编程）](./10-cs50p-lecture-8-object-oriented-programming.md)
