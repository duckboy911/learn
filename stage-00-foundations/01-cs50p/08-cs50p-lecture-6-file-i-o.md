# CS50P - Lecture 6 - File I/O（文件输入与输出）

> 📍 **当前位置**：[首页](../../README.md) › [🧭 通关向导](../../LEARNING-PATH.md) › [阶段 0](../README.md) › [0.1 Python 基础（CS50P）](./README.md) › 第 8 / 11 课

> | 项目 | 内容 |
> | :--- | :--- |
> | **所属阶段** | [阶段 0：通用打底——Python、计算机通识与 Linux](../README.md) |
> | **所属课程** | [0.1 Python 基础 — Harvard CS50P](./README.md)（第 8 / 11 课） |
> | **原视频 / 课程链接** | [CS50P - Lecture 6 - File I/O（1:32:25）](https://www.youtube.com/watch?v=KD-Yoel6EVQ&list=PLhQjrBD2T3817j24-GogXmWqO5Q5vYy0V&index=8) |
> | **官方参考资料** | [CS50P Lecture 6 Notes](https://cs50.harvard.edu/python/2022/notes/6/) ｜ [Problem Set 6](https://cs50.harvard.edu/python/2022/psets/6/) |
> | **前置知识** | 已掌握 CS50P Lecture 0–5（变量、列表、字典、函数、循环、异常处理、标准库与命令行参数 `sys.argv`） |
> | **资料溯源** | 基于 Harvard CS50P Lecture 6 官方讲义（File I/O）与 Python 官方文档系统编写 |

---

## 本节学习目标

学完这一课，你将能够：

1. 理解**易失性内存（RAM）**与**持久化文件存储（Disk）**的区别，掌握使用内置函数 `open()` 读写纯文本文件的基本流程。
2. 熟练使用 **`with` 上下文管理器**自动安全关闭文件，并能准确区分 `"r"`、`"w"`、`"a"` 以及二进制模式 `"rb"`、`"wb"` 的行为差异。
3. 掌握读取、清洗（`rstrip()`）与排序文件数据的方法，能借助高阶参数 `key` 与匿名函数 **`lambda`** 对复杂字典列表排序。
4. 熟练使用 Python 标准库 **`csv`**（`csv.reader`、`csv.DictReader`、`csv.writer`、`csv.DictWriter`）防御性地解析与生成结构化表格文件。
5. 理解**文本文件**与**二进制文件（Binary File）**的本质差异，能使用第三方库 **Pillow（`PIL`）**合成动画 GIF，并能用 `"rb"` 模式读取任意文件的原始字节头（Magic Bytes）。

---

## 核心英文术语对照表

> [!NOTE]
> 在后续 Linux 调试与二进制逆向中，系统调用（`open`、`read`、`write`、`close`）和文件解析报错全部以英文呈现。建议结合本课案例把这些高频术语一次记牢。

| 英文术语 | 中文含义 | 本课核心理解 |
| :--- | :--- | :--- |
| **File I/O** | 文件输入/输出 | 程序从磁盘文件读取数据（Input）或将数据写入磁盘文件（Output）的能力 |
| **Persistence** | 持久化 | 数据保存到硬盘等非易失性介质中，程序退出或断电后依然存在 |
| **File Object / Handle** | 文件对象 / 文件句柄 | `open()` 返回的操作接口，程序通过它调用 `.read()`、`.write()` 等方法 |
| **File Mode** | 文件打开模式 | 决定以只读（`"r"`）、覆写（`"w"`）、追加（`"a"`）还是二进制（`"rb"`/`"wb"`）方式操作文件 |
| **Context Manager** | 上下文管理器 | 配合 `with` 关键字使用，在代码块结束后自动执行清理动作（如自动 `close()`） |
| **Newline (`\n`)** | 换行符 | 文本文件中表示一行的结束标记，读写时若未妥善处理容易出现粘连或多余空行 |
| **CSV (Comma-Separated Values)** | 逗号分隔值文件 | 用纯文本保存二维表格数据的通用格式，每行一条记录，列之间通常用逗号分隔 |
| **Header Row** | 表头行 | CSV 文件的第一行，用来声明每一列的字段名（如 `name,home`） |
| **Defensive Programming** | 防御性编程 | 提前预防数据格式变化或异常边界（如使用 `DictReader` 按列名取值而非死记下标） |
| **Lambda Function** | 匿名函数 | 用 `lambda 参数: 表达式` 写出的单行一次性小函数，常作为 `sorted()` 的 `key` 参数 |
| **Binary File** | 二进制文件 | 直接按原始字节（0 和 1 序列）存储的非纯文本文件，如图片、音频、可执行程序 |
| **PIL / Pillow** | Python 图像处理库 | 经典库 PIL 的现代维护分支（包名 `Pillow`，导入名仍为 `PIL`），用于读写与合成图像 |

---

## 一、从“易失内存”到“持久文件”：为什么需要 File I/O

在 CS50P 的前五讲里，我们写的所有程序都有一个共同特点：**所有数据都只活在内存（Memory / RAM）里**。一旦程序运行结束，用户输入的一切信息、程序辛苦算出的所有结果，都会立刻灰飞烟灭。

让我们先跟着官方讲义，从最简单的 `names.py` 出发，一步步感受这个痛点。

### 1.1 在内存中暂存并排序姓名

最开始，程序只接收一个名字：

```python
# names.py（版本 1：仅处理单个姓名）
name = input("What's your name? ")
print(f"hello, {name}")
```

如果想一次收集三个人的名字，并在最后按字母顺序打招呼，我们可以用列表 `list` 配合内置函数 `sorted()`：

```python
# names.py（版本 2：用列表暂存多个姓名并排序）
names = []

# 循环 3 次；下划线 "_" 是 Python 惯例，表示“只关心循环次数，不使用循环变量”
for _ in range(3):
    names.append(input("What's your name? "))

# sorted(names) 会返回一个按字母顺序排列的新列表，不修改原列表
for name in sorted(names):
    print(f"hello, {name}")
```

在终端运行：

```bash
python3 names.py
```

典型终端交互与输出：

```text
What's your name? Hermione
What's your name? Harry
What's your name? Ron
hello, Harry
hello, Hermione
hello, Ron
```

问题来了：当你再次运行 `python3 names.py`，或者关掉终端重新打开时，刚才输入的 `Hermione`、`Harry`、`Ron` 已经彻底消失了。为了让数据能够跨越程序的生命周期留存下来，就需要 **File I/O（文件输入与输出）**——把数据落盘（Disk），并在需要时重新读回内存。

```mermaid
flowchart LR
    A["用户输入 (stdin)"] --> B["Python 程序运行"]
    B --> C["易失内存 RAM (变量与列表)"]
    C -->|"程序退出后释放"| D["数据消失"]
    B -->|"with open(..., 'a') 写入"| E["操作系统文件系统"]
    E --> F["持久存储 Disk (names.txt)"]
    F -->|"with open(..., 'r') 读取"| B
```

---

## 二、使用 `open()` 读写文件与 `with` 上下文管理器

Python 内置了 `open()` 函数，它相当于向操作系统申请一把打开指定文件的“钥匙”，并返回一个**文件对象（File Object / File Handle）**。

### 2.1 初试写入：`"w"`（覆盖写）与 `"a"`（追加写）

先看最基础的写入写法：

```python
# names.py（版本 3：使用 "w" 模式写入文件）
name = input("What's your name? ")

# 以写入模式 ("w") 打开 names.txt；文件不存在则自动创建
file = open("names.txt", "w")
# 将字符串写入文件
file.write(name)
# 显式关闭文件，确保缓冲区数据真正刷入磁盘并释放系统资源
file.close()
```

如果你连续运行三次 `python3 names.py`，依次输入 `Hermione`、`Harry`、`Ron`，再用 `cat names.txt` 查看文件内容，会发现文件里**只剩下最后一个 `Ron`**！

原因在于：**`"w"`（write）模式每次打开文件都会先清空（截断）原有内容**。如果我们想在文件末尾不断新增记录，必须先删掉旧文件（`rm names.txt`），再把模式改成 **`"a"`（append，追加模式）**：

```python
# names.py（版本 4：使用 "a" 模式追加，但漏掉了换行符）
name = input("What's your name? ")

file = open("names.txt", "a")
file.write(name)
file.close()
```

再次运行三次，依次输入 `Hermione`、`Harry`、`Ron`，查看 `names.txt`：

```text
HermioneHarryRon
```

新的小问题出现了：`file.write()` 并不像 `print()` 那样自带自动换行，所以三个名字紧紧粘在了一起！解决办法很简单——手动在末尾拼上一个换行符 **`\n`**（记得先 `rm names.txt` 清理脏数据）：

```python
# names.py（版本 5：追加写入并手动添加换行符）
name = input("What's your name? ")

file = open("names.txt", "a")
# 使用 f-string 在每个名字后显式写入换行符 \n
file.write(f"{name}\n")
file.close()
```

此时再连续运行三次，`names.txt` 里就会工整地分成三行：

```text
Hermione
Harry
Ron
```

### 2.2 用 `with` 告别“忘记 `close()`”

手动调用 `file.close()` 隐藏着两个风险：
1. 写代码一忙很容易**忘记写 `file.close()`**；
2. 就算写了 `file.close()`，如果中间某行代码突然抛出异常崩溃，程序会直接跳过后面的 `file.close()`，导致文件缓冲区未刷新或文件句柄泄露。

Python 提供了更优雅、也更安全的 **`with` 语句（上下文管理器，Context Manager）**：

```python
# names.py（版本 6：推荐写法，使用 with 自动管理文件开关）
name = input("What's your name? ")

# 进入缩进块时自动打开文件；无论正常结束还是报错退出，离开缩进块时都会自动关闭文件
with open("names.txt", "a") as file:
    file.write(f"{name}\n")
```

以后在绝大多数 Python 场景中，**只要涉及 `open()`，都请把 `with open(...) as file:` 当成肌肉记忆来写**。

### 2.3 读取文件：避开“双重换行”并实现排序

现在 `names.txt` 已经躺在磁盘上了，我们该如何把它读回来？只需把模式改为 `"r"`（read，只读模式；同时 `"r"` 也是 `open()` 的默认模式，可以省略）。

先看一个新手最常遇到的输出排版 Bug：

```python
# read_names_buggy.py（演示双重换行问题）
with open("names.txt", "r") as file:
    # readlines() 会一次性读取所有行，返回一个字符串列表
    # 注意：列表中的每个元素末尾都自带原文件里的 "\n"！
    lines = file.readlines()

for line in lines:
    # print() 默认会在结尾再追加一个 "\n"，造成“双重换行”
    print("hello,", line)
```

运行输出会显得支离破碎（每行之间多出一个空行）：

```text
hello, Hermione

hello, Harry

hello, Ron

```

为什么会这样？因为 `lines` 实际上是 `['Hermione\n', 'Harry\n', 'Ron\n']`——每个字符串自带一个 `\n`，而 `print()` 默认参数 `end='\n'` 又添了一个 `\n`！

修正方法是用字符串方法 **`line.rstrip()`** 去掉行尾的空白与换行符；更进一步，我们甚至不需要调用 `file.readlines()` 把整个文件一次性塞进内存，而是可以**直接用 `for line in file:` 逐行迭代文件对象**：

```python
# read_names_clean.py（更简洁、更省内存的逐行读取）
with open("names.txt", "r") as file:
    for line in file:
        # rstrip() 剥离行尾的 "\n"（及多余空格）
        print("hello,", line.rstrip())
```

但如果还想把读出来的名字**按字母顺序排序**再打印呢？由于磁盘文件是顺序读取的，我们可以在读取阶段先把清洗好的名字收集进内存列表 `names`，等文件关闭后再排序输出：

```python
# read_names_sorted.py（读取 -> 清洗 -> 排序输出）
names = []

# 省略第二个参数时，open() 默认使用 "r"（只读文本模式）
with open("names.txt") as file:
    for line in file:
        names.append(line.rstrip())

# 若想倒序排列（Z -> A），可以写成 sorted(names, reverse=True)
for name in sorted(names):
    print(f"hello, {name}")
```

运行输出：

```text
hello, Harry
hello, Hermione
hello, Ron
```

### 2.4 Python `open()` 常用文件模式速查表

| 模式字符串 | 含义 | 文件不存在时 | 文件已存在时 | 典型用途 |
| :---: | :--- | :--- | :--- | :--- |
| `"r"` | 只读文本（默认） | 抛出 `FileNotFoundError` | 从开头读取 | 读取配置、日志、代码 |
| `"w"` | 写入文本（覆写） | 自动新建空文件 | **清空原内容**再写 | 生成全新报告或导出文件 |
| `"a"` | 追加文本 | 自动新建空文件 | 保留原内容，从末尾续写 | 持续记录日志、追加数据 |
| `"rb"` | 只读二进制 | 抛出 `FileNotFoundError` | 按原始字节（`bytes`）读取 | 读取图片、压缩包、ELF/PE 程序 |
| `"wb"` | 写入二进制（覆写） | 自动新建空文件 | **清空原内容**按字节写入 | 保存解密产物、修补二进制文件 |

> [!WARNING]
> **常见坑点与避坑指南**：
> 1. **`"w"` 模式极度危险**：只要执行了 `open("important.txt", "w")`，就算你一行 `.write()` 都没调用，原文件内容也会瞬间被清空归零！追加内容务必确认用的是 `"a"`。
> 2. **大文件慎用 `file.readlines()`**：`readlines()` 会把整个文件全部载入 RAM。如果读取几个 GB 的日志或内存转储文件，程序会直接因内存耗尽（OOM）崩溃；使用 `for line in file:` 逐行流式处理才是生产级习惯。
> 3. **文件不存在报错**：用 `"r"` 打开不存在的文件会触发 `FileNotFoundError`，编写健壮工具时可配合 Lecture 3 学过的 `try ... except FileNotFoundError:` 处理。

---

> [!TIP]
> **逆向视角衔接（Linux 文件描述符与 `strace` 追踪）**：Python 的 `open()` 底层并不是魔法，在 Linux 上它最终会调用操作系统的 `openat()` 系统调用，内核会返回一个非负整数——**文件描述符（File Descriptor, FD）**。每个进程默认占用 `0`（标准输入 `stdin`）、`1`（标准输出 `stdout`）、`2`（标准错误 `stderr`），你用 `open()` 打开的新文件通常从 `3` 开始编号。日后逆向分析陌生 Linux 二进制程序时，用 `strace ./target` 观察它的 `openat` / `read` / `write` / `close` 调用链，往往一眼就能揪出程序悄悄读取了哪个密钥文件或写入了什么后门！

---

## 三、处理结构化表格：CSV 文件与 `sorted()` 高阶排序

现实中的数据很少只有孤零零的一列“姓名”。更多时候，我们需要同时保存多列关联信息，比如霍格沃茨学生的“姓名”和“学院”。这就轮到最经典的纯文本表格格式——**CSV（Comma-Separated Values，逗号分隔值）**登场了。

### 3.1 手动拆分 CSV：`split(",")` 与列表解包

先新建一个 `students.csv`，写入以下内容（每一行是一条记录，逗号分隔两列）：

```csv
Hermione,Gryffindor
Harry,Gryffindor
Ron,Gryffindor
Draco,Slytherin
```

如果只靠前面学过的字符串方法，我们可以逐行剥离换行符，再用 `.split(",")` 切成列表：

```python
# students.py（版本 1：基础 split 解析）
with open("students.csv") as file:
    for line in file:
        # rstrip() 去掉行尾 \n，split(",") 按逗号拆成两元素列表，再直接解包给两个变量
        name, house = line.rstrip().split(",")
        print(f"{name} is in {house}")
```

运行输出：

```text
Hermione is in Gryffindor
Harry is in Gryffindor
Ron is in Gryffindor
Draco is in Slytherin
```

### 3.2 对“字典列表”排序：`key` 参数与 `lambda` 匿名函数

假设我们要把所有学生**按姓名（或按学院）排序**后再打印。

如果把整句输出 `"Hermione is in Gryffindor"` 塞进列表去排序，虽然碰巧能按姓名排，但要是想改成“按学院排序”，就无能为力了——因为数据和展示文案混在了一起。

更合理的工程做法，是把每个学生存成一个**字典（`dict`）**，所有学生组成一个“字典列表”：

```python
# students.py（版本 2：用字典保存结构化记录，并用命名函数作为排序依据）
students = []

with open("students.csv") as file:
    for line in file:
        name, house = line.rstrip().split(",")
        # 用清晰的键值对保存每一行记录
        student = {"name": name, "house": house}
        students.append(student)


# 定义辅助函数：告诉 sorted() 从每个学生字典里提取哪个字段参与比较
def get_name(student):
    return student["name"]


# 关键细节：传入的是函数名 get_name 本身，千万不要加括号写成 get_name()！
# sorted() 会在内部自动对列表里的每一个字典依次调用 get_name(student)
for student in sorted(students, key=get_name):
    print(f"{student['name']} is in {student['house']}")
```

这里有一个 Python 非常重要的特性：**函数本身也是数据对象，可以作为参数传给另一个函数**（在计算机科学中称为高阶函数）。如果想改成按学院倒序排，只需定义一个 `get_house(student)` 并加上 `reverse=True`。

不过，为了只用一次的 `return student["name"]` 专门写两行 `def get_name`，未免有点啰嗦。Python 提供了单行**匿名函数 `lambda`** 来优雅替代它：

```python
# students.py（版本 3：使用 lambda 匿名函数精简 key 参数）
students = []

with open("students.csv") as file:
    for line in file:
        name, house = line.rstrip().split(",")
        students.append({"name": name, "house": house})

# lambda student: student["name"] 等价于上面的 def get_name(student): return student["name"]
# 冒号左边是参数名，冒号右边是直接返回的表达式（不需要写 return）
for student in sorted(students, key=lambda student: student["name"]):
    print(f"{student['name']} is in {student['house']}")
```

运行输出：

```text
Draco is in Slytherin
Harry is in Gryffindor
Hermione is in Gryffindor
Ron is in Gryffindor
```

> [!NOTE]
> 注意上面 `f"{student['name']} is in {student['house']}"` 中的引号搭配：在 Python 3.12 之前的版本里，f-string 外层用了双引号 `"`，内层字典键名就必须用单引号 `'`（反之亦然），以免造成引号提前闭合的语法错误。

### 3.3 当字段里自带逗号时：`split(",")` 翻车现场

现实世界的数据永远比理想情况复杂。假设我们现在把 `students.csv` 改成记录学生的“姓名”和“家庭住址”，而哈利·波特的住址本身就包含一个逗号（`"Number Four, Privet Drive"`）：

```csv
Harry,"Number Four, Privet Drive"
Ron,The Burrow
Draco,Malfoy Manor
```

如果你继续拿刚才的 `name, home = line.rstrip().split(",")` 去跑，程序立刻就会崩溃：

```text
ValueError: too many values to unpack (expected 2)
```

因为第一行出现了**两个逗号**，`.split(",")` 不懂双引号的转义规则，硬生生把它切成了 3 段：`['Harry', '"Number Four', ' Privet Drive"']`！

### 3.4 标准库 `csv`：`csv.reader` 与防御性的 `csv.DictReader`

千万不要自己从零写复杂的引号解析器——Python 标准库自带工业级解析模块 **`csv`**，它原生遵循 CSV 规范，能自动识别带双引号的字段、嵌套逗号与转义符号。

先看 **`csv.reader`**（把每一行解析为列表）：

```python
# students_reader.py：使用 csv.reader 正确处理带逗号的字段
import csv

students = []

with open("students.csv") as file:
    # csv.reader 自动处理引号包裹的逗号，每行返回一个 list
    reader = csv.reader(file)
    for name, home in reader:
        students.append({"name": name, "home": home})

for student in sorted(students, key=lambda student: student["name"]):
    print(f"{student['name']} is from {student['home']}")
```

输出完美无缺：

```text
Draco is from Malfoy Manor
Harry is from Number Four, Privet Drive
Ron is from The Burrow
```

还能再进一步吗？假设某天同事把 `students.csv` 的两列调换了顺序，变成了“住址在前、姓名在后”，上面的 `for name, home in reader:` 就会悄悄把名字和住址读反！

解决办法是 CS50P 重点强调的**防御性编程（Defensive Programming）**思路：
1. 在 `students.csv` 的第一行加上**表头行（Header Row）**明确列名；
2. 改用 **`csv.DictReader`**，它会自动把第一行当成键名，把后续每一行直接解析成一个字典！

更新 `students.csv`（注意新增第一行表头）：

```csv
name,home
Harry,"Number Four, Privet Drive"
Ron,The Burrow
Draco,Malfoy Manor
```

`csv.DictReader` 的内部映射过程非常直观：

```text
  students.csv 文件内容                       csv.DictReader 逐行产出的内存字典
  ┌──────────────────────────────────┐       ┌───────────────────────────────────────────────┐
  │ 第1行(表头): name,home            │ ──┐   │                                               │
  ├──────────────────────────────────┤   ├──▶│ {"name": "Harry", "home": "Number Four, ..."} │
  │ 第2行: Harry,"Number Four, ..."  │ ──┘   │                                               │
  │ 第3行: Ron,The Burrow            │ ─────▶│ {"name": "Ron",   "home": "The Burrow"}       │
  │ 第4行: Draco,Malfoy Manor        │ ─────▶│ {"name": "Draco", "home": "Malfoy Manor"}     │
  └──────────────────────────────────┘       └───────────────────────────────────────────────┘
```

代码也随之变得异常健壮——即使未来文件里新增了 `house`、`age` 列，或者把 `name` 和 `home` 列对调，只要列名不变，下面这段代码一行都不用改：

```python
# students_dict_reader.py：使用 csv.DictReader 防御性读取
import csv

students = []

with open("students.csv") as file:
    # DictReader 自动读取首行表头作为字典的 key
    reader = csv.DictReader(file)
    for row in reader:
        students.append({"name": row["name"], "home": row["home"]})

for student in sorted(students, key=lambda student: student["name"]):
    print(f"{student['name']} is from {student['home']}")
```

### 3.5 写入 CSV：`csv.writer` 与 `csv.DictWriter`

既然有读，自然也有写。如果用户输入的内容本身包含逗号（比如 `Number Four, Privet Drive`），直接用 `file.write(f"{name},{home}\n")` 写进去又会破坏 CSV 格式。而 `csv.writer` 和 `csv.DictWriter` 会自动为包含逗号的字段套上双引号！

方式 1：使用 `csv.writer` 按列表写入一行：

```python
# write_students_list.py：使用 csv.writer 追加写入
import csv

name = input("What's your name? ")
home = input("Where's your home? ")

# 工程最佳实践：配合 csv 模块打开文件时传入 newline=""，可避免 Windows 下出现多余空行
with open("students.csv", "a", newline="") as file:
    writer = csv.writer(file)
    # 若 home 中含有逗号，writer 会自动为其加上双引号
    writer.writerow([name, home])
```

方式 2：使用 **`csv.DictWriter`** 按字典字段名写入（与 `DictReader` 成对，可读性最高）：

```python
# write_students_dict.py：使用 csv.DictWriter 按字段名写入
import csv

name = input("What's your name? ")
home = input("Where's your home? ")

with open("students.csv", "a", newline="") as file:
    # fieldnames 必须明确指定各列在文件中的排列顺序
    writer = csv.DictWriter(file, fieldnames=["name", "home"])
    # 传入字典时，键的顺序无关紧要，DictWriter 会按 fieldnames 顺序自动对齐落盘
    writer.writerow({"home": home, "name": name})
```

> [!NOTE]
> 如果是新建一个全新的 CSV 文件（使用 `"w"` 模式），记得在写入数据行之前先调用一次 **`writer.writeheader()`**，把 `fieldnames` 自动写成首行表头。

---

> [!TIP]
> **逆向视角衔接（安全日志与分析结果批处理）**：在动态调试和恶意软件分析中，你经常要面对成千上万行的结构化导出数据——例如 Windows Process Monitor 导出的行为追踪 CSV、Wireshark 导出的数据包 CSV、或者你用 Ghidra/IDA 脚本导出的函数符号与交叉引用表。用 `csv.DictReader` 读取，再用 `sorted(..., key=lambda row: int(row["Address"], 16))` 按内存地址排序过滤，几行 Python 就能秒杀人工翻表格。

---

## 四、二进制文件（Binary Files）与 PIL（Pillow）图像处理

到目前为止，我们接触的 `names.txt` 和 `students.csv` 都是**纯文本文件（Text Files）**——它们的每个字节都对应 ASCII 或 UTF-8 字符，直接用记事本打开就能读懂。

但在计算机世界里，还有另一大类极其重要的文件：**二进制文件（Binary Files）**。

### 4.1 什么是二进制文件？

从硬盘物理层面看，**所有文件本质上都是一串 0 和 1 组成的字节序列（Bytes）**。区别在于“我们如何解释这些字节”：
- **纯文本文件**：严格按照文本编码规则（如 UTF-8）排列字节，每字节（或每几个字节）代表一个人类可读字符；
- **二进制文件**：字节直接编码了像素颜色、音频波形、压缩数据或 CPU 机器指令（如 `.gif`、`.png`、`.mp3`、Linux 的 ELF 可执行文件、Windows 的 `.exe`）。如果你强行用文本编辑器打开一张 GIF 图片，屏幕上只会充斥着一堆无法解码的乱码。

### 4.2 使用 PIL（Pillow）合成动画 GIF：`costumes.py`

为了直观演示如何用 Python 操作二进制文件，CS50P Lecture 6 介绍了经典的图像处理库 **PIL（Python Imaging Library）**。现代 Python 中需安装它的社区继任者 **Pillow**：

```bash
pip install pillow
```

假设当前目录下准备了两张尺寸一致的静态图片 `costume1.gif` 和 `costume2.gif`（你可以从 CS50P 官网示例下载，或准备任意两张同尺寸 GIF 图片）。下面的 `costumes.py` 会从命令行参数读入这些图片，并将它们合成为一张循环播放的动画 GIF `costumes.gif`：

```python
# costumes.py：读取多张二进制图片并合成为循环动画 GIF
import sys
from PIL import Image

images = []

# sys.argv[0] 是脚本名 "costumes.py"，所以切片 sys.argv[1:] 获取用户传入的所有图片路径
for arg in sys.argv[1:]:
    # Image.open() 负责解析底层二进制图像格式，返回 Image 对象
    image = Image.open(arg)
    images.append(image)

# 以第 1 帧为基础保存新文件：
# - save_all=True：保存所有帧，而不只保存第 1 帧
# - append_images=images[1:]：把后续所有帧依次拼接进来（两张图时等价于 [images[1]]）
# - duration=200：每帧停留 200 毫秒
# - loop=0：无限循环播放（0 表示无限次）
images[0].save(
    "costumes.gif",
    save_all=True,
    append_images=images[1:],
    duration=200,
    loop=0,
)
```

在终端中运行：

```bash
python3 costumes.py costume1.gif costume2.gif
```

运行后当前目录就会生成 `costumes.gif`——你甚至不需要了解 GIF 格式复杂的 LZW 压缩算法，借助专门的二进制解析库，十几行代码就能完成图像的读取、拼装与编码落盘。

### 4.3 亲手窥探底层字节：`"rb"` 模式与文件头（Magic Bytes）

如果不用 Pillow，直接用 Python 内置的 `open()` 打开刚才生成的 `costumes.gif`，里面到底长什么样呢？我们可以用 **`"rb"`（只读二进制模式）**读出它最开头的 10 个字节看看：

```python
# inspect_gif.py：以二进制模式读取文件开头的原始字节
with open("costumes.gif", "rb") as file:
    # read(10) 只读取前 10 个字节，返回类型为 bytes（而非 str）
    header = file.read(10)

print("原始 bytes 对象:", header)
print("十六进制表示:  ", header.hex(" ").upper())
```

典型终端输出（以标准 GIF89a 文件为例）：

```text
原始 bytes 对象: b'GIF89a\x00\x02\x00\x02'
十六进制表示:   47 49 46 38 39 61 00 02 00 02
```

仔细看前 6 个字节！

```text
  偏移量 (Offset) :  0x00  0x01  0x02  0x03  0x04  0x05  | 0x06  0x07 | 0x08  0x09
  十六进制 (Hex)  :   47    49    46    38    39    61   |  00    02  |  00    02
  ASCII / 含义    :   'G'   'I'   'F'   '8'   '9'   'a'  | 宽度(小端) | 高度(小端)
                     └────────── GIF 文件魔数 ──────────┘  (0x0200 = 512 像素宽 × 512 像素高)
```

原来操作系统和图片浏览器并不靠后缀名 `.gif` 认文件——就算你把 `costumes.gif` 改名为 `secret.txt`，它开头那 6 个字节 `47 49 46 38 39 61`（`GIF89a`）依然清清楚楚地宣告着它的真实身份！这种位于二进制文件开头的特征签名，就叫做**魔数（Magic Bytes / File Signature）**。

> [!WARNING]
> **常见坑点（切勿用文本模式 `"r"` 打开二进制文件）**：
> 如果你误用 `open("costumes.gif", "r")`（文本模式）去读图片或可执行文件，Python 会试图把每一个字节按 UTF-8 解码成人类文字，几乎必然在遇到非法字节序列（如 `0x80`、`0xff`）时抛出 **`UnicodeDecodeError`** 崩溃；即便侥幸没崩，跨平台换行符自动转换（`\r\n` ↔ `\n`）也会悄悄篡改原始字节数据。**凡是处理非纯文本文件，必须无条件使用 `"rb"` / `"wb"`！**

---

> [!TIP]
> **逆向视角衔接（二进制逆向的第一行脚本）**：欢迎正式敲开逆向工程的大门！在未来的所有逆向实战里，你面对的目标文件几乎清一色是二进制文件——Linux 可执行文件（ELF）开头一定是 `7F 45 4C 46`（`b"\x7fELF"`），Windows 可执行文件（PE / `.exe` / `.dll`）开头一定是 `4D 5A`（`b"MZ"`），ZIP/APK 压缩包开头则是 `50 4B 03 04`（`b"PK\x03\x04"`）。无论是给加密的样本做异或（XOR）解密、提取内嵌壳代码，还是直接给程序打二进制补丁（Binary Patching），你的 Python 脚本第一行几乎永远都是：
> ```python
> with open("target.bin", "rb") as f:
>     data = bytearray(f.read())
> ```
> 把 `open(..., "rb")` 和 `open(..., "wb")` 练到滚瓜烂熟，你就拥有了批量改造二进制文件的武器库。

---

## 五、核心知识串联与总结（Summing Up）

让我们把本课从纯文本、CSV 表格到二进制文件的完整知识脉络收束到一张决策表里，日后写脚本时按场景直接对号入座：

| 文件类型 | 推荐工具 / 写法 | 核心注意点 | 常见应用场景 |
| :--- | :--- | :--- | :--- |
| **普通纯文本** | `with open(path, "r"/"a"/"w") as f:` | 逐行迭代 `for line in f:`、用 `.rstrip()` 清换行、写入时补 `\n`、慎用 `"w"` | 配置文件、名单记录、程序日志 |
| **结构化表格 (CSV)** | `csv.DictReader` / `csv.DictWriter` | 首行保留表头、打开时加 `newline=""`、配合 `sorted(..., key=lambda ...)` 排序 | 统计报表、Wireshark/Procmon 导出分析 |
| **特定格式二进制** | 专用第三方库（如 `PIL.Image`） | 善用成熟库封装，避免重复造轮子 | 图像处理、PDF/音频解析、ELF 解析（后续会学 `pyelftools`） |
| **原始字节流 / 未知二进制** | `with open(path, "rb"/"wb") as f:` | 返回 `bytes` 而非 `str`，绝不混用文本模式 | 检查 Magic Bytes、CTF 解密脱壳、二进制打补丁 |

---

## 课后动手小练习

请打开终端新建 `.py` 文件亲手编写并运行测试，做完后再展开参考答案核对。

### 练习 1：统计有效代码行数（Lines of Code，改编自 CS50P PSet 6）
编写程序 `lines.py`：从命令行接收一个 Python 文件路径（`sys.argv[1]`），统计该文件中**有效代码的行数**并打印。统计规则如下：
- 忽略纯空白行（去掉空白字符后为空的行）；
- 忽略以 `#` 开头的整行注释（包括前面有缩进空格的注释行）；
- 若文件不存在，友好提示 `File does not exist` 而不是让未捕获的异常刷屏。

<details>
<summary>点击查看参考答案与解析</summary>

```python
# lines.py：统计指定 .py 文件的有效代码行数
import sys


def main():
    # 检查命令行参数数量是否正确
    if len(sys.argv) != 2:
        sys.exit("Usage: python3 lines.py <filename.py>")

    filepath = sys.argv[1]
    if not filepath.endswith(".py"):
        sys.exit("Not a Python file")

    count = 0
    try:
        with open(filepath, "r", encoding="utf-8") as file:
            for line in file:
                # strip() 同时去掉行首缩进和行尾空白/换行符（仅判断空行与行首 # 时用 lstrip() 也可）
                stripped = line.strip()
                # 跳过空行和以 "#" 开头的注释行
                if stripped == "" or stripped.startswith("#"):
                    continue
                count += 1
    except FileNotFoundError:
        sys.exit("File does not exist")

    print(count)


if __name__ == "__main__":
    main()
```

**要点解析**：
- 这里用了 `line.strip()` 而不是 `line.rstrip()`，因为缩进后的注释行（例如 `"    # 注释"`）必须先去掉左侧空格，才能用 `.startswith("#")` 准确识别。
- `encoding="utf-8"` 是跨平台读取含中文注释代码文件时的好习惯。

</details>

### 练习 2：CSV 字段清洗与重组（Scourgify 风格，改编自 CS50P PSet 6）
假设 `before.csv` 的格式如下（姓名列包含 `"姓, 名"`，带逗号）：

```csv
name,house
"Abbott, Hannah",Hufflepuff
"Granger, Hermione",Gryffindor
"Potter, Harry",Gryffindor
```

请编写 `scourgify.py`，使用 `csv.DictReader` 读取 `before.csv`，把 `name` 拆分成 `first` 和 `last` 两列，再用 `csv.DictWriter` 写入新文件 `after.csv`（需包含表头 `first,last,house`）。

<details>
<summary>点击查看参考答案与解析</summary>

```python
# scourgify.py：读取 before.csv，拆分姓名字段后写入 after.csv
import csv


def main():
    cleaned_rows = []

    # 1. 使用 DictReader 读取，自动剥离 "Potter, Harry" 外层的 CSV 引号
    with open("before.csv", "r", encoding="utf-8", newline="") as infile:
        reader = csv.DictReader(infile)
        for row in reader:
            # row["name"] 形如 "Potter, Harry"，按 ", " 拆分为姓和名
            last, first = row["name"].split(", ")
            cleaned_rows.append(
                {
                    "first": first.strip(),
                    "last": last.strip(),
                    "house": row["house"].strip(),
                }
            )

    # 2. 使用 DictWriter 写出带表头的新 CSV 文件
    with open("after.csv", "w", encoding="utf-8", newline="") as outfile:
        fieldnames = ["first", "last", "house"]
        writer = csv.DictWriter(outfile, fieldnames=fieldnames)
        # 写入首行表头：first,last,house
        writer.writeheader()
        for student in cleaned_rows:
            writer.writerow(student)

    print(f"Done! Wrote {len(cleaned_rows)} rows to after.csv.")


if __name__ == "__main__":
    main()
```

**运行后生成的 `after.csv`**：

```csv
first,last,house
Hannah,Abbott,Hufflepuff
Hermione,Granger,Gryffindor
Harry,Potter,Gryffindor
```

**要点解析**：如果不用 `csv.DictReader` 而直接 `line.split(",")`，`"Potter, Harry"` 里的逗号会立刻导致列错位；借助 `csv` 模块后，拿到手的 `row["name"]` 已经是干净的字符串 `"Potter, Harry"`。

</details>

### 练习 3：逆向热身——极简文件魔数识别器（Magic Bytes Inspector）
在逆向分析中，文件后缀名经常被恶意伪造（比如把一个可执行文件改成 `.jpg`）。请编写 `file_id.py`，从命令行接收任意文件路径，用 **`"rb"` 模式**读取文件前 8 个字节，打印其十六进制内容，并根据前几个字节判断它属于哪种常见二进制格式：
- `b"\x7fELF"` → Linux ELF 可执行文件
- `b"MZ"` → Windows PE 可执行文件（EXE / DLL）
- `b"\x89PNG\r\n\x1a\n"` → PNG 图片
- `b"GIF87a"` 或 `b"GIF89a"` → GIF 图片
- `b"PK\x03\x04"` → ZIP 归档（或 DOCX / APK / JAR）
- 其他 → 输出 `Unknown / Plain Text`

试着用它检测一下你系统里的 `/bin/ls`（Linux 下）或者你本地的一张 `.png` / `.gif` 图片！

<details>
<summary>点击查看参考答案与解析</summary>

```python
# file_id.py：通过读取前 8 个原始字节识别真实文件类型
import sys

# 定义常见文件魔数（Magic Bytes）映射表
SIGNATURES = [
    (b"\x7fELF", "Linux ELF Executable"),
    (b"\x89PNG\r\n\x1a\n", "PNG Image"),
    (b"GIF89a", "GIF Image (89a)"),
    (b"GIF87a", "GIF Image (87a)"),
    (b"PK\x03\x04", "ZIP Archive (or APK/DOCX/JAR)"),
    (b"MZ", "Windows PE Executable (EXE/DLL)"),
]


def identify_file(filepath):
    # 必须使用 "rb" 二进制只读模式，防止 UTF-8 解码报错
    with open(filepath, "rb") as file:
        header = file.read(8)

    # 将 bytes 转为大写十六进制字符串，字节间用空格分隔，方便对照 Hex 编辑器
    hex_preview = header.hex(" ").upper()
    file_type = "Unknown / Plain Text"

    # bytes 对象同样支持 startswith() 方法！
    for magic, label in SIGNATURES:
        if header.startswith(magic):
            file_type = label
            break

    return hex_preview, file_type


def main():
    if len(sys.argv) != 2:
        sys.exit("Usage: python3 file_id.py <filepath>")

    try:
        hex_preview, file_type = identify_file(sys.argv[1])
    except FileNotFoundError:
        sys.exit("Error: File not found.")

    print(f"First 8 bytes (Hex): {hex_preview}")
    print(f"Detected Type      : {file_type}")


if __name__ == "__main__":
    main()
```

**在 Linux 终端实测 `/bin/ls` 的典型输出**：

```bash
python3 file_id.py /bin/ls
```

```text
First 8 bytes (Hex): 7F 45 4C 46 02 01 01 00
Detected Type      : Linux ELF Executable
```

**要点解析**：
- Linux 上大名鼎鼎的 `file` 命令，其核心原理之一就是查询类似的魔数数据库（`/usr/share/misc/magic`）。
- 上面输出的 `7F 45 4C 46 02 01` 里不仅藏着 `ELF` 标识，第 5 字节 `02` 还表示这是 **64 位程序（ELF64）**，第 6 字节 `01` 表示采用**小端序（Little Endian）**——这些知识点我们将在阶段 2 和阶段 3 的 ELF 结构分析中彻底拆解！

</details>

<!-- NEXT_STEP_NAV_START -->
---

> ⬅️ 上一课：[Unit Tests（单元测试）](./07-cs50p-lecture-5-unit-tests.md) ｜ 📖 [本课目录](./README.md) ｜ ➡️ 下一课：[正则表达式（Regular Expressions）](./09-cs50p-lecture-7-regular-expressions.md)
