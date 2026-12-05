# CS50P - Lecture 8 - Object-Oriented Programming（面向对象编程）

> 📍 **当前位置**：[首页](../../README.md) › [🧭 通关向导](../../LEARNING-PATH.md) › [阶段 0](../README.md) › [0.1 Python 基础（CS50P）](./README.md) › 第 10 / 11 课

> | 项目 | 内容 |
> | :--- | :--- |
> | **所属阶段** | [阶段 0：通用打底——Python、计算机通识与 Linux](../README.md) |
> | **所属课程** | [0.1 Python 基础 — Harvard CS50P](./README.md)（第 10 / 11 课） |
> | **原视频/课程链接** | [CS50P - Lecture 8 - Object-Oriented Programming（2:47:42）](https://www.youtube.com/watch?v=e4fwY9ZsxPw&list=PLhQjrBD2T3817j24-GogXmWqO5Q5vYy0V&index=10) |
> | **官方参考资料** | [CS50P Lecture 8 Notes](https://cs50.harvard.edu/python/2022/notes/8/) ｜ [Problem Set 8](https://cs50.harvard.edu/python/2022/psets/8/) ｜ [Python Data Model 官方文档](https://docs.python.org/3/reference/datamodel.html) |
> | **前置知识** | 已学完 CS50P 前 7 讲，熟练掌握函数、异常（`try/except`）、元组（`tuple`）、列表（`list`）与字典（`dict`） |
> | **资料溯源** | 严格基于 Harvard CS50P Lecture 8 官方课程讲义与核心源码（`student.py`、`type.py`、`hat.py`、`wizard.py`、`vault.py`）系统编写，并补充逆向工程衔接视角 |

---

## 本节学习目标

学完这一课，你将能够：

1. 理解**过程式编程（Procedural Programming）**与**面向对象编程（OOP）**的思维差异，能说清何时该从 `tuple` / `list` / `dict` 升级为自定义 `class`。
2. 熟练定义类（`class`）、构造函数（`__init__`）、字符串表示（`__str__`）与自定义实例方法，并利用 `raise` 在对象创建时执行防御性校验。
3. 使用 `@property` 与 `@<attr>.setter` 装饰器保护对象属性，彻底搞懂 `_attr` 下划线约定与避免无限递归的写法。
4. 区分并正确运用**实例方法**、**类方法（`@classmethod`）**与**静态方法（`@staticmethod`）**，理解内置类型（`int`、`str`、`list`、`dict`）本身也是类。
5. 掌握**继承（Inheritance）**、`super()` 调用、Python 异常类继承体系以及**运算符重载（Operator Overloading，如 `__add__`）**。

---

## 核心英文术语对照表

> [!NOTE]
> 在后续学习 C++ 逆向、阅读 IDA/Ghidra 反编译伪代码以及编写 `pwntools` / `angr` 脚本时，下面这些 OOP 英文术语几乎每天都会出现。建议结合概念一次记牢。

| 英文术语 | 中文含义 | 本课核心理解 |
| :--- | :--- | :--- |
| **Paradigm** | 编程范式 | 组织代码的风格与思维方式，如过程式编程、面向对象编程、函数式编程 |
| **Object-Oriented Programming (OOP)** | 面向对象编程 | 把“数据”和“操作数据的函数”打包成自定义类型（类）来建模现实问题的范式 |
| **Class** | 类 | 自定义数据类型的“蓝图”或“模具”，定义了对象应具备哪些属性和方法 |
| **Object / Instance** | 对象 / 实例 | 根据“类”这个模具在内存中具体造出来的实体，如 `student = Student(...)` |
| **Attribute / Instance Variable** | 属性 / 实例变量 | 绑定在具体某个对象内部的数据字段，通过点号访问，如 `student.name` |
| **Method** | 方法 | 定义在类内部的函数，描述该类对象能执行的动作，如 `student.charm()` |
| **Constructor (`__init__`)** | 构造函数 / 初始化方法 | 创建新对象时自动触发的特殊方法，用于初始化实例变量并校验合法性 |
| **`self` / `cls`** | 当前实例 / 当前类 | 实例方法的第一个参数 `self` 指向调用对象本身；类方法的第一个参数 `cls` 指向类本身 |
| **Decorator** | 装饰器 | 以 `@` 开头的语法糖，用于修改或增强函数行为（如 `@property`、`@classmethod`） |
| **Getter / Setter** | 获取器 / 设置器 | 分别负责“读取”和“修改”受控属性的方法，用来拦截非法赋值 |
| **Class Variable** | 类变量 | 属于类本身、被所有实例共享的数据（如分院帽唯一的四个学院列表 `Hat.houses`） |
| **Inheritance** | 继承 | 子类（Subclass）自动复用父类（Superclass）的属性与方法，避免重复代码 |
| **`super()`** | 父类代理函数 | 在子类中显式调用父类的方法（最常用于 `super().__init__(...)`） |
| **Operator Overloading** | 运算符重载 | 通过 `__add__` 等双下划线魔术方法，让自定义对象支持 `+`、`-` 等运算符 |

---

## 一、从过程式编程到面向对象：为什么要发明自己的数据类型？

在 CS50P 的前 7 讲里，我们一直采用的是**过程式编程（Procedural Programming）**：把任务拆成一步接一步的指令和函数，自上而下依次执行。当程序规模不大时，过程式编程非常直白；但随着数据结构越来越复杂，把“数据”和“处理数据的规则”四处散落很快就会变得难以维护。

CS50P Lecture 8 从一个极简的霍格沃茨学生录入程序 `student.py` 出发，一步步带你经历五次演进，亲眼看到“类（Class）”为什么呼之欲出。

### 1.1 第 1 版：纯脚本与函数拆分

最原始的 `student.py` 只有三行：

```python
# 直接按顺序读取输入并打印（纯过程式风格）
name = input("Name: ")
house = input("House: ")
print(f"{name} from {house}")
```

用函数做初步抽象后，主逻辑 `main()` 变得更清晰：

```python
# student.py（函数拆分版）
def main():
    # 分别获取姓名与学院
    name = get_name()
    house = get_house()
    print(f"{name} from {house}")


def get_name():
    # 封装获取姓名的细节
    return input("Name: ")


def get_house():
    # 封装获取学院的细节
    return input("House: ")


# 只有作为主程序直接运行时才调用 main()
if __name__ == "__main__":
    main()
```

问题来了：姓名（`name`）和学院（`house`）明明描述的是**同一个学生**，为什么要分成两个独立函数分别获取呢？我们很自然地想合并成一个 `get_student()` 函数，一次把学生完整返回。

### 1.2 第 2 版：元组（`tuple`）与不可变性（Immutability）

在 Python 中，函数看似可以“返回两个值”，其实底层是把它们打包成了一个**元组（`tuple`）**：

```python
# student.py（元组版）
def main():
    # 接收一个包含两个元素的元组
    student = get_student()
    # 通过数字下标 0 和 1 分别读取姓名与学院
    print(f"{student[0]} from {student[1]}")


def get_student():
    name = input("Name: ")
    house = input("House: ")
    # 显式加上圆括号，提醒读者返回的是一个元组（不加括号的 return name, house 效果完全一致）
    return (name, house)


if __name__ == "__main__":
    main()
```

如果你需要直接拆包，也可以写成 `name, house = get_student()`。不过元组有一个重要特性：**不可变（Immutable）**。假设我们想对《哈利·波特》原著里的 Padma Patil 做个特殊纠错——不管用户输入什么学院，只要名字是 `"Padma"`，就把学院改成 `"Ravenclaw"`：

```python
# student.py（尝试修改元组，会触发 TypeError）
def main():
    student = get_student()
    # 如果学生叫 Padma，尝试强行修改她的学院
    if student[0] == "Padma":
        student[1] = "Ravenclaw"  # 错误！tuple 不支持按索引重新赋值
    print(f"{student[0]} from {student[1]}")


def get_student():
    name = input("Name: ")
    house = input("House: ")
    return (name, house)


if __name__ == "__main__":
    main()
```

运行并输入 `Padma` 和 `Gryffindor` 后，终端直接报错：

```text
Name: Padma
House: Gryffindor
Traceback (most recent call last):
  File "student.py", line 17, in <module>
    main()
  File "student.py", line 6, in main
    student[1] = "Ravenclaw"
TypeError: 'tuple' object does not support item assignment
```

这正是元组的**防御性编程（Defensive Programming）**价值：如果你明确不希望数据被后续代码意外改写，就用 `tuple`。

### 1.3 第 3 版：列表（`list`）与字典（`dict`）

如果确实需要修改学生信息，把 `return (name, house)` 改成列表 `return [name, house]` 就能通过 `student[1] = "Ravenclaw"` 修改。但列表依然有个痛点：**`student[0]`、`student[1]` 是毫无语义的数字下标**。一旦学生多了年龄、魔杖、守护神等 10 个字段，没人能记得住下标 `6` 到底代表什么。

于是我们自然过渡到**字典（`dict`）**，用有语义的字符串键（Key）来替代数字索引：

```python
# student.py（字典版）
def main():
    # get_student() 返回一个包含 "name" 和 "house" 键的字典
    student = get_student()
    # 使用键名访问字段，可读性比 student[0] 强得多
    if student["name"] == "Padma":
        student["house"] = "Ravenclaw"
    # 注意 f-string 外层用了双引号，内层字典键名需改用单引号
    print(f"{student['name']} from {student['house']}")


def get_student():
    name = input("Name: ")
    house = input("House: ")
    # 直接在 return 语句中构造并返回字典，省去多余的空字典变量
    return {"name": name, "house": house}


if __name__ == "__main__":
    main()
```

运行结果：

```bash
python3 student.py
```

```text
Name: Padma
House: Gryffindor
Padma from Ravenclaw
```

字典已经很好用了，但它仍然有两个硬伤：
1. **缺少约束**：任何代码都可以往这个字典里塞进毫无关系的键（比如 `student["pizza"] = "cheese"`），或者把 `student["house"]` 改成根本不存在的学院，字典本身不会拦截。
2. **数据与行为分离**：所有针对学生的校验、格式化、行为逻辑依然只能写成散落在外部的普通函数，没有和“学生”这个概念绑定在一起。

```mermaid
flowchart LR
    A["tuple: 不可变但只能用数字下标"] --> B["list: 可变但仍依赖数字下标"]
    B --> C["dict: 有语义键名但缺乏结构与校验约束"]
    C --> D["class Student: 自定义类型, 统一封装数据、校验与行为"]
```

为了彻底解决这两个问题，Python 允许我们用 `class` **发明属于自己的全新数据类型**。

---

## 二、类（`class`）、对象、`__init__` 与 `raise`

在面向对象编程中，**类（Class）**就像一块饼干模具或建筑蓝图，它规定了一种新数据类型叫什么名字、内部有哪些字段、能做哪些事情；而根据这个模具造出来的具体数据，叫做**对象（Object）**或**实例（Instance）**。

### 2.1 最简类的定义与点号访问（Dot Notation）

```python
# student.py（最简类定义版）
# 按 PEP 8 规范，类名首字母必须大写（大驼峰命名法 CapWords）
class Student:
    # "..."（Ellipsis 占位符）表示类体暂时留空，稍后再补充细节
    ...


def main():
    student = get_student()
    # 使用点号（Dot Notation）访问对象的属性，而不是字典的方括号
    print(f"{student.name} from {student.house}")


def get_student():
    # 调用 Student() 根据模具创建一个空的 Student 实例对象
    student = Student()
    # 动态给该对象挂上 name 和 house 两个实例属性
    student.name = input("Name: ")
    student.house = input("House: ")
    return student


if __name__ == "__main__":
    main()
```

现在 `student` 不再是一个泛泛的 `dict`，而是一个货真价实的 `Student` 类型对象。但上面的空类还太自由——我们在 `get_student()` 里手动给它贴属性，无法保证每个 `Student` 对象一出生就规范地拥有 `name` 和 `house`。

### 2.2 `__init__` 构造函数与 `raise` 主动抛异常

为了让每次调用 `Student(name, house)` 时自动完成初始化和数据校验，我们在类里定义一个特殊方法 **`__init__`**（前后各两个下划线，英文常简称 **dunder init**，即 double-underscore init）。

同时，当传入的数据不合法（例如名字为空，或者学院不是霍格沃茨四大学院之一）时，我们可以用 **`raise`** 关键字主动抛出异常，拒绝构造残缺或非法对象：

```python
# student.py（构造函数 __init__ + raise 参数校验版）
class Student:
    # __init__ 在创建对象时由 Python 自动调用
    # self 指向刚刚在内存中分配好的那个新 Student 对象
    def __init__(self, name, house):
        # 校验姓名不能为空字符串（在 Python 中 "" 布尔值为 False）
        if not name:
            raise ValueError("Missing name")
        # 校验学院必须在合法集合内
        if house not in ["Gryffindor", "Hufflepuff", "Ravenclaw", "Slytherin"]:
            raise ValueError("Invalid house")
        # 把传入的参数保存为该对象的实例变量（Instance Variables）
        self.name = name
        self.house = house


def main():
    student = get_student()
    print(f"{student.name} from {student.house}")


def get_student():
    name = input("Name: ")
    house = input("House: ")
    # 调用构造函数 Student(name, house)，Python 会先分配空对象，再自动传入 self 调用 __init__
    return Student(name, house)


if __name__ == "__main__":
    main()
```

试着分别输入合法数据与非法数据，观察终端输出：

```bash
python3 student.py
```

```text
Name: Harry
House: Gryffindor
Harry from Gryffindor
```

如果直接回车不填姓名：

```text
Name: 
House: Gryffindor
Traceback (most recent call last):
  File "student.py", line 30, in <module>
    main()
  File "student.py", line 18, in main
    student = get_student()
  File "student.py", line 26, in get_student
    return Student(name, house)
  File "student.py", line 8, in __init__
    raise ValueError("Missing name")
ValueError: Missing name
```

看到没？现在**校验逻辑被牢牢锁在了 `Student` 类内部**。任何地方想创建 `Student`，哪怕是在别的团队成员写的脚本里，只要数据非法就会立刻被 `ValueError` 拦下，调用方只需用 `try ... except ValueError:` 捕获处理即可。

### 2.3 `__str__` 方法与自定义实例方法 `charm()`

如果在 `main()` 中不写 `print(f"{student.name} from {student.house}")`，而是直接写 `print(student)`，会发生什么？默认情况下，Python 只会打印出对象的类名和十六进制内存地址，形如：

```text
<__main__.Student object at 0x7f8a1c2d3e80>
```

只要在类里定义 **`__str__(self)`** 特殊方法，每当外部把对象当作字符串使用（比如传给 `print(student)` 或 `str(student)`）时，Python 就会自动调用 `__str__` 获取人类可读的文本描述。

此外，类里面不仅能写特殊方法，还可以定义任意普通方法——在 CS50P Lecture 8 中，大卫教授给 `Student` 增加了 `patronus`（守护神）属性和 `charm()`（施展守护神咒）方法：

```python
# student.py（添加 __str__ 与自定义实例方法 charm）
class Student:
    # 为 patronus 提供默认值 None，表示它是一个可选参数
    def __init__(self, name, house, patronus=None):
        if not name:
            raise ValueError("Missing name")
        if house not in ["Gryffindor", "Hufflepuff", "Ravenclaw", "Slytherin"]:
            raise ValueError("Invalid house")
        self.name = name
        self.house = house
        self.patronus = patronus

    # 当 print(student) 被调用时，Python 自动调用此方法并打印其返回的字符串
    def __str__(self):
        return f"{self.name} from {self.house}"

    # 自定义实例方法：所有实例方法的第一个形参都必须是 self
    def charm(self):
        # 根据当前学生对象的守护神返回对应的 Emoji
        match self.patronus:
            case "Stag":
                return "🐴"
            case "Otter":
                return "🦦"
            case "Jack Russell terrier":
                return "🐶"
            case _:
                return "🪄"


def main():
    student = get_student()
    # 直接打印对象，自动触发 __str__
    print(student)
    print("Expecto Patronum!")
    # 调用自定义实例方法，Python 会自动把 student 作为 self 传进去
    print(student.charm())


def get_student():
    name = input("Name: ")
    house = input("House: ")
    patronus = input("Patronus: ")
    return Student(name, house, patronus)


if __name__ == "__main__":
    main()
```

运行测试：

```bash
python3 student.py
```

```text
Name: Harry
House: Gryffindor
Patronus: Stag
Harry from Gryffindor
Expecto Patronum!
🐴
```

### 2.4 图解 `self` 的本质：对象在内存里长什么样？

很多初学者会被每个方法括号里都要写的 `self` 绕晕：“调用 `student.charm()` 时我明明没传参数，为什么定义时写成 `def charm(self):`？”

其实，`student.charm()` 只是 Python 提供的语法糖，底层等价于 **`Student.charm(student)`**——类里的代码在内存中**只存一份**，而千千万万个学生对象各自在堆内存（Heap）中拥有独立的数据空间。调用方法时，Python 悄悄把“当前对象自己的地址”作为第 1 个参数 `self` 塞进方法，方法才知道该去读哪个学生的 `patronus`：

```text
内存中的类定义（共享方法代码，只有 1 份）
+-----------------------------------+
| class Student                     |
|   __init__(self, name, house)     |
|   __str__(self)                   |
|   charm(self)                     |
+-----------------------------------+
        ^                    ^
        | (类型指针)         | (类型指针)
+--------------------+  +--------------------+
| 实例 harry (0x1000)|  | 实例 hermione(0x2000)|
| .name = "Harry"    |  | .name = "Hermione" |
| .house = "Gryff.." |  | .house = "Gryff.." |
| .patronus = "Stag" |  | .patronus = "Otter"|
+--------------------+  +--------------------+

当你执行 harry.charm() 时：
  Python 实际执行 -> Student.charm(self=0x1000) -> 读 0x1000 的 patronus -> "🐴"
当你执行 hermione.charm() 时：
  Python 实际执行 -> Student.charm(self=0x2000) -> 读 0x2000 的 patronus -> "🦦"
```

> [!TIP]
> **逆向视角衔接（一）：Python 的 `self` 就是 C++ 反编译里的 `this` 指针**
> 当你进入二进制逆向阶段、用 IDA Pro 或 Ghidra 反编译 C++ 程序时，经常会看到类似 `Student::charm(Student *this)` 或 `sub_401280(void *a1)` 的函数签名。在底层汇编（如 x86-64 Linux 的 System V 调用约定用 `rdi`、Windows x64 用 `rcx`）里，成员函数就是把**对象内存首地址**作为隐藏的第一个参数传进来——C++ 管它叫 `this`，Python 干脆让你明明白白写成 `self`。理解了上面的内存图，你以后看 C++ 对象反编译代码会瞬间豁然开朗！

---

## 三、属性保护与装饰器：`@property`、Getter 与 Setter

刚才我们在 `__init__` 里加上了严格校验，看起来万无一失。但请看下面这段 `main()` 代码：

```python
def main():
    student = get_student()
    # 绕过 __init__，创建完成后直接篡改属性！
    student.house = "Number Four, Privet Drive"
    print(student)
```

如果用户输入合法的 `Harry` 和 `Gryffindor`，`__init__` 会正常放行；紧接着下一行代码直接把 `student.house` 改成了女贞路 4 号，程序竟然毫无报错地打印出 `Harry from Number Four, Privet Drive`！

问题出在哪？`__init__` 只在对象**出生那一刻**把门，之后任何人直接执行 `student.house = ...` 就等于翻墙绕过了保安。

### 3.1 用 `@property` 与 `@house.setter` 给属性加上“门禁”

Python 的优雅解法是使用**属性装饰器（Properties）**：把对 `student.house` 的读取和赋值，暗中拦截并转发给两个专门的方法：
- **Getter（获取器）**：在方法上方贴上 `@property`，当你读取 `student.house` 时自动运行；
- **Setter（设置器）**：在同名方法上方贴上 `@house.setter`，当你执行 `student.house = ...` 时自动运行。

来看完整的 `student.py` 属性保护版本：

```python
# student.py（使用 @property 和 setter 全面保护 name 与 house）
class Student:
    def __init__(self, name, house):
        # 注意：这里写 self.name = name（不带下划线）！
        # 它会自动触发下面的 @name.setter 和 @house.setter，从而避免把校验代码写两遍
        self.name = name
        self.house = house

    def __str__(self):
        return f"{self.name} from {self.house}"

    # ---- name 属性的 Getter 与 Setter ----
    @property
    def name(self):
        # 返回真正保存数据的内部实例变量 _name
        return self._name

    @name.setter
    def name(self, name):
        if not name:
            raise ValueError("Missing name")
        # 校验通过后，存入带单下划线的内部变量 _name
        self._name = name

    # ---- house 属性的 Getter 与 Setter ----
    @property
    def house(self):
        # 读取 student.house 时返回内部变量 _house
        return self._house

    @house.setter
    def house(self, house):
        # 只要有任何代码试图修改 student.house，都会被此函数拦截检查
        if house not in ["Gryffindor", "Hufflepuff", "Ravenclaw", "Slytherin"]:
            raise ValueError("Invalid house")
        self._house = house


def main():
    student = get_student()
    # 现在如果试图强行篡改 house，会立刻触发 @house.setter 并抛出 ValueError！
    student.house = "Number Four, Privet Drive"
    print(student)


def get_student():
    name = input("Name: ")
    house = input("House: ")
    return Student(name, house)


if __name__ == "__main__":
    main()
```

运行并输入合法的 `Harry` 和 `Gryffindor`，程序会在 `student.house = "Number Four, Privet Drive"` 这一行精准拦截：

```text
Name: Harry
House: Gryffindor
Traceback (most recent call last):
  File "student.py", line 53, in <module>
    main()
  File "student.py", line 42, in main
    student.house = "Number Four, Privet Drive"
  File "student.py", line 35, in house
    raise ValueError("Invalid house")
ValueError: Invalid house
```

更妙的是：**在 `__init__` 里我们直接写 `self.house = house`，而不是把 `if house not in ...` 再抄一遍**。因为给 `self.house` 赋值时，Python 同样会走 `@house.setter`，于是无论初始化还是后续修改，全部归口到同一处校验逻辑（单一真相来源）！

> [!WARNING]
> **常见坑点与避坑指南：为什么内部变量必须叫 `_house` 而不是 `house`？**
> 1. **防止无限递归（`RecursionError`）**：如果你在 `@house.setter` 里不小心写成了 `self.house = house`，那么给 `self.house` 赋值会再次调用 `@house.setter`，`@house.setter` 又给自己赋值……如此死循环约 1000 层后程序会直接崩溃，报错 `RecursionError: maximum recursion depth exceeded`。因此底层存储必须换一个不同的名字（行业规范是在前面加一个下划线 `self._house`）。
> 2. **理解 Python 的“君子协定”**：和 Java / C++ 中的 `private` 关键字不同，Python **并不在语法层面强行禁止**外部直接写 `student._house = "Number Four, Privet Drive"`。在 Python 社区里，**单下划线 `_var`** 表示“请勿直接碰我（内部实现细节）”，**双下划线 `__var`** 会触发名称改写（Name Mangling，变成 `_Student__var`）以防子类意外覆盖，但同样无法阻止铁了心要改的人。Python 的哲学是 *"We're all consenting adults here"*（我们都是能对自己行为负责的成年人）——用命名规范标明边界，而不是把门焊死。

---

## 四、恍然大悟：前面学过的 `int`、`str`、`list`、`dict` 全都是类

读到这里，大卫教授在讲义的 *Connecting to Previous Work in this Course* 一节抛出了一个让人拍案叫绝的事实：**其实从 CS50P 第 0 讲开始，你就一直在用面向对象编程，只是当时还没揭晓名字！**

新建一个测试脚本 `type.py`，用内置函数 `type()` 查看我们早已滚瓜烂熟的各种数据类型：

```python
# type.py（验证 Python 内置类型的真面目）
# 查看整数、字符串、列表、字典所属的类
print(type(50))
print(type("hello, world"))
print(type([]))
print(type(list()))
print(type({}))
print(type(dict()))
```

运行 `python3 type.py`：

```text
<class 'int'>
<class 'str'>
<class 'list'>
<class 'list'>
<class 'dict'>
<class 'dict'>
```

每一个输出结果的前面都清清楚楚地写着 **`<class '...'>`**！
- 当你写 `"hello".strip().lower()` 时，`"hello"` 就是 `str` 类的一个**实例对象**，`.strip()` 和 `.lower()` 就是定义在 `str` 类里的**实例方法**；
- 当你写 `names.append("Harry")` 时，`names` 是 `list` 类的实例，`.append()` 是 `list` 类的方法；
- 当你写 `int("42")` 或 `list()` 时，你调用的其实就是 `int` 类和 `list` 类的**构造函数**。

理解了“Python 中一切皆对象（Everything is an object）”，你以后查 Python 官方文档看到 `class str(object='')`、`str.split(sep=None)` 时，就再也不会发懵了。

---

## 五、类方法与静态方法：`@classmethod` 与 `@staticmethod`

到目前为止，我们写的方法（如 `student.charm()`）都必须先造出一个对象实例才能调用。但现实世界里，有些概念天生是**全局唯一**的，或者某些操作是在**还没有造出对象之前**就要执行的。这时就要请出 `@classmethod`（类方法）和 `@staticmethod`（静态方法）。

### 5.1 从 `hat.py` 理解类变量与 `@classmethod`

在《哈利·波特》中，霍格沃茨的分院帽（Sorting Hat）用来给新生随机分配学院。如果我们按前面学的方法先写一版 `hat.py`：

```python
# hat.py（第 1 版：实例方法版）
import random


class Hat:
    def __init__(self):
        # 把四个学院存为实例变量
        self.houses = ["Gryffindor", "Hufflepuff", "Ravenclaw", "Slytherin"]

    def sort(self, name):
        # 从实例变量中随机抽选一个学院
        print(name, "is in", random.choice(self.houses))


# 先实例化一顶分院帽，再调用 sort 方法
hat = Hat()
hat.sort("Harry")
```

这段代码能跑通，但细想有点别扭：**霍格沃茨全校只有一顶分院帽**，完全没有必要像学生那样创建 `hat1 = Hat()`、`hat2 = Hat()` 很多顶分院帽对象！

我们可以直接把 `Hat` 类本身当作那顶唯一的分院帽：
1. 把 `houses` 直接写在类体里，使它成为**类变量（Class Variable）**，无需实例化就存在；
2. 给 `sort` 加上 **`@classmethod`** 装饰器，并把第一个参数从 `self` 改为 **`cls`**（代表 `Hat` 这个类本身）。

```python
# hat.py（第 2 版：使用类变量与 @classmethod）
import random


class Hat:
    # 类变量：归属于 Hat 类本身，所有地方共享这一份列表
    houses = ["Gryffindor", "Hufflepuff", "Ravenclaw", "Slytherin"]

    # @classmethod 声明这是一个类方法，第一个参数按惯例命名为 cls（指代类本身）
    @classmethod
    def sort(cls, name):
        # 通过 cls.houses 访问类变量
        print(name, "is in", random.choice(cls.houses))


# 无需实例化 hat = Hat()，直接通过类名调用类方法！
Hat.sort("Harry")
```

运行输出（学院为随机结果）：

```bash
python3 hat.py
```

```text
Harry is in Gryffindor
```

### 5.2 用 `@classmethod` 彻底重构 `student.py`

回头看前面的 `student.py`，你有没有觉得 `get_student()` 这个函数孤零零地写在 `Student` 类外面很不优雅？它干的明明是“向用户收集信息并构造一个 `Student` 对象”的事，按封装原则，它理应属于 `Student` 类！

可如果把它变成普通实例方法，就会陷入“先有鸡还是先有蛋”的死结：**必须先有 `Student` 对象才能调用实例方法，但这个方法本身就是为了造出 `Student` 对象的！**

用 `@classmethod` 就能完美解开这个死结——我们在 `Student` 里定义一个工厂类方法 `get(cls)`，在内部调用 `cls(name, house)` 返回新实例：

```python
# student.py（使用 @classmethod 实现完美封装）
class Student:
    def __init__(self, name, house):
        self.name = name
        self.house = house

    def __str__(self):
        return f"{self.name} from {self.house}"

    # 工厂类方法：无需先创建学生对象，直接调用 Student.get() 即可创建并返回新学生
    @classmethod
    def get(cls):
        name = input("Name: ")
        house = input("House: ")
        # cls(name, house) 等价于调用当前类（如 Student 或其子类）的构造函数
        return cls(name, house)


def main():
    # 所有与 Student 相关的逻辑现在全部干净地收拢在 Student 类内部
    student = Student.get()
    print(student)


if __name__ == "__main__":
    main()
```

### 5.3 顺带掌握 `@staticmethod`（静态方法）

在 CS50P Lecture 8 讲义的 *Static Methods* 一节中，还提到了第三种方法类型：**静态方法（`@staticmethod`）**。它既不接收 `self`，也不接收 `cls`——本质上就是一个**为了逻辑归类而借住在类里面的普通工具函数**。

来看一个简明对比示例：

```python
# static_demo.py（三种方法的直观对比）
class WizardTool:
    school = "Hogwarts"

    def __init__(self, owner):
        self.owner = owner

    # 1. 实例方法：依赖具体某个对象的数据（self.owner）
    def greet(self):
        return f"Hello, {self.owner} from {self.school}"

    # 2. 类方法：依赖类本身（cls.school 或构造 cls 实例），不依赖单个实例
    @classmethod
    def school_info(cls):
        return f"School name: {cls.school}"

    # 3. 静态方法：既不需要 self 也不需要 cls，只是逻辑上属于这个类的辅助函数
    @staticmethod
    def is_valid_house(house):
        return house in {"Gryffindor", "Hufflepuff", "Ravenclaw", "Slytherin"}


print(WizardTool.school_info())              # School name: Hogwarts
print(WizardTool.is_valid_house("Ravenclaw"))  # True
tool = WizardTool("Luna")
print(tool.greet())                          # Hello, Luna from Hogwarts
```

三种方法一句话选型表：

| 方法类型 | 装饰器 | 第一个参数 | 何时选用 |
| :--- | :--- | :--- | :--- |
| **实例方法** | 无 | `self`（实例对象） | 需要读取或修改某个具体对象的属性（最常用） |
| **类方法** | `@classmethod` | `cls`（类本身） | 访问类变量、编写替代构造函数（如 `Student.get()`、`from_bytes()`） |
| **静态方法** | `@staticmethod` | 无 | 不依赖类也不依赖实例的纯工具函数，放进类里只是为了命名空间整洁 |

> [!TIP]
> **逆向视角衔接（二）：看懂安全工具库里的工厂类方法与属性封装**
> 日后写逆向或漏洞利用脚本时，你会频繁接触 `pwntools`、`pyelftools`、`scapy`、`angr` 等 Python 框架，里面遍地都是 `@classmethod` 和 `@property`。例如解析一段裸字节构造自定义结构体时，常会写出 `Packet.from_bytes(raw_data)`（`@classmethod`），而访问 `elf.plt`、`elf.got` 时，底层往往是 `@property` 按需解析二进制节表再返回字典。今天吃透这两种装饰器，以后读安全框架源码几乎零障碍！

---

## 六、继承（Inheritance）与 Python 异常体系

随着程序扩大，霍格沃茨不仅有学生（`Student`），还有教授（`Professor`）。学生有 `name` 和 `house`，教授有 `name` 和 `subject`。你会发现：**两者都需要 `name`，而且都要检查 `if not name: raise ValueError("Missing name")`！**

复制粘贴同一份校验代码是工程大忌——将来如果姓名校验规则改了（比如禁止纯空格），你必须记得去所有类里同步修改。面向对象的解决方案叫做**继承（Inheritance）**：把共性抽出来做成**父类（Superclass / Parent Class）**，让不同的**子类（Subclass / Child Class）**去继承它。

### 6.1 `wizard.py`：用 `super()` 复用父类初始化

学生和教授都是巫师（`Wizard`），因此我们定义父类 `Wizard`，再让 `Student` 和 `Professor` 在类名后的圆括号里写上 `(Wizard)` 来继承它：

```python
# wizard.py（类继承与 super() 示例）
class Wizard:
    def __init__(self, name):
        # 公共的姓名校验只写这一次，所有子类自动受益
        if not name:
            raise ValueError("Missing name")
        self.name = name

    def __str__(self):
        return f"Wizard: {self.name}"


# Student 继承自 Wizard（括号内写父类名）
class Student(Wizard):
    def __init__(self, name, house):
        # 调用父类 Wizard 的 __init__ 完成 name 的校验与赋值
        super().__init__(name)
        # 再初始化 Student 自己独有的属性
        self.house = house


# Professor 同样继承自 Wizard
class Professor(Wizard):
    def __init__(self, name, subject):
        # 复用父类 Wizard.__init__
        super().__init__(name)
        # 再初始化 Professor 独有的属性
        self.subject = subject


# 分别实例化父类与两个子类
wizard = Wizard("Albus")
student = Student("Harry", "Gryffindor")
professor = Professor("Severus", "Defense Against the Dark Arts")

print(wizard.name)                          # Albus
print(student.name, "->", student.house)    # Harry -> Gryffindor
print(professor.name, "->", professor.subject)  # Severus -> Defense Against the Dark Arts
```

运行结果：

```bash
python3 wizard.py
```

```text
Albus
Harry -> Gryffindor
Severus -> Defense Against the Dark Arts
```

如果尝试执行 `Student("", "Gryffindor")`，哪怕 `Student` 里一行 `if not name` 都没写，`super().__init__(name)` 也会把非法空名字转交给父类 `Wizard`，照样精准抛出 `ValueError: Missing name`！

### 6.2 Python 内置异常体系：继承的教科书级范例

在 CS50P Lecture 3 学异常处理时，我们用过 `ValueError`、`ZeroDivisionError`、`IndexError`、`KeyError`。其实，Python 所有内置异常正是一棵庞大的**类继承树**，根节点叫做 **`BaseException`**：

```mermaid
flowchart TD
    A["BaseException (所有异常的根父类)"] --> B["KeyboardInterrupt (Ctrl+C 中断)"]
    A --> C["SystemExit (sys.exit 退出)"]
    A --> D["Exception (常规程序异常的基类)"]
    D --> E["ValueError (值不合法)"]
    D --> F["ArithmeticError (算术错误基类)"]
    F --> G["ZeroDivisionError (除以零)"]
    D --> H["LookupError (查找错误基类)"]
    H --> I["IndexError (序列下标越界)"]
    H --> J["KeyError (字典键不存在)"]
```

这张继承图直接解释了两个极实用的 Python 编程常识：
1. 当你写 `except LookupError:` 时，它能同时捕获子类 `IndexError` 和 `KeyError`；当你写 `except Exception:` 时，它能捕获几乎所有常规程序错误；
2. **永远不要乱写光秃秃的 `except:`**（不指明异常类），因为它默认捕获根父类 `BaseException`——连你按 `Ctrl+C` 触发的 `KeyboardInterrupt` 都会被它吞掉，导致程序卡死关不掉！真正兜底捕获常规异常时，应当写 `except Exception:`。

你甚至只需两行代码就能继承 `Exception` 发明自己的异常类，比如 `class InvalidHouseError(Exception): pass`。

> [!TIP]
> **逆向视角衔接（三）：从类继承直觉过渡到 C++ 对象的内存布局与虚表（vtable）**
> 在二进制逆向工程中，C++ 是最硬的骨头之一，而核心难点就是**继承与多态**。当你分析一个继承自 `Wizard` 的 `Student` C++ 对象时，它在内存中并不是两块分离的数据，而是**把父类 `Wizard` 的成员变量摆在最前面，紧接着在后面拼接子类 `Student` 新增的字段**；如果类里包含虚函数（Virtual Function），对象开头还会多出一个指向**虚函数表（vtable）**的指针 `vptr`。今天搞懂“子类 = 父类结构 + 子类扩展”，将来在 IDA/Ghidra 里看结构体偏移（如 `*(this + 0x08)`、`*(this + 0x10)`）以及还原类继承图时，你心里就会有一张无比清晰的地图。

---

## 七、运算符重载（Operator Overloading）

学完封装和继承，来看本课最后一个极具表现力的特性：**运算符重载（Operator Overloading）**。

在 Python 里，同样一个加号 `+`：
- 遇到整数 `1 + 2` 做加法，得到 `3`；
- 遇到字符串 `"a" + "b"` 做拼接，得到 `"ab"`；
- 遇到列表 `[1] + [2]` 做合并，得到 `[1, 2]`。

能不能让我们自己写的类也支持 `+` 号呢？CS50P Lecture 8 用古灵阁金库 `vault.py` 给出了示范。魔法世界的货币包含三种单位：金加隆（Galleons）、银西可（Sickles）和铜纳特（Knuts）。

### 7.1 传统做法：手动把每个字段相加

```python
# vault.py（未重载运算符版）
class Vault:
    # 默认值为 0，支持只传部分币种，例如 Vault(100)
    def __init__(self, galleons=0, sickles=0, knuts=0):
        self.galleons = galleons
        self.sickles = sickles
        self.knuts = knuts

    def __str__(self):
        return f"{self.galleons} Galleons, {self.sickles} Sickles, {self.knuts} Knuts"


potter = Vault(100, 50, 25)
print("Potter :", potter)

weasley = Vault(25, 50, 100)
print("Weasley:", weasley)

# 想要合并两个金库，只能笨拙地把三个属性逐个取出来相加，再造一个新 Vault
galleons = potter.galleons + weasley.galleons
sickles = potter.sickles + weasley.sickles
knuts = potter.knuts + weasley.knuts
total = Vault(galleons, sickles, knuts)
print("Total  :", total)
```

如果你此时直接写 `total = potter + weasley`，Python 会立刻抛出：

```text
TypeError: unsupported operand type(s) for +: 'Vault' and 'Vault'
```

### 7.2 实现 `__add__(self, other)` 重载 `+` 运算符

只要在 `Vault` 类里实现特殊方法 **`__add__(self, other)`**，当 Python 看到 `potter + weasley` 时，就会自动把它翻译为 `potter.__add__(weasley)`——其中 **`self` 是加号左边的操作数（`potter`）**，**`other` 是加号右边的操作数（`weasley`）**，返回值就是运算结果：

```python
# vault.py（使用 __add__ 实现运算符重载）
class Vault:
    def __init__(self, galleons=0, sickles=0, knuts=0):
        self.galleons = galleons
        self.sickles = sickles
        self.knuts = knuts

    def __str__(self):
        return f"{self.galleons} Galleons, {self.sickles} Sickles, {self.knuts} Knuts"

    # 重载 "+" 运算符：self 为左操作数，other 为右操作数
    def __add__(self, other):
        # 良好的防御性习惯：如果右边不是 Vault 实例，返回 NotImplemented 让 Python 正常报 TypeError
        if not isinstance(other, Vault):
            return NotImplemented
        galleons = self.galleons + other.galleons
        sickles = self.sickles + other.sickles
        knuts = self.knuts + other.knuts
        # 返回一个全新的 Vault 对象，不破坏原来两个金库的数据
        return Vault(galleons, sickles, knuts)


potter = Vault(100, 50, 25)
print("Potter :", potter)

weasley = Vault(25, 50, 100)
print("Weasley:", weasley)

# 现在可以直接用 "+" 优雅地合并两个金库！
total = potter + weasley
print("Total  :", total)
```

运行结果：

```bash
python3 vault.py
```

```text
Potter : 100 Galleons, 50 Sickles, 25 Knuts
Weasley: 25 Galleons, 50 Sickles, 100 Knuts
Total  : 125 Galleons, 100 Sickles, 125 Knuts
```

在 Python 数据模型（Data Model）中，除了 `__add__`，还有很多常用的双下划线魔术方法（Dunder Methods），举一反三即可：

| 魔术方法 | 对应语法 | 典型用途 |
| :--- | :--- | :--- |
| `__init__(self, ...)` | `MyClass(...)` | 构造并初始化新对象 |
| `__str__(self)` | `str(obj)` / `print(obj)` | 返回给用户看的可读字符串 |
| `__add__(self, other)` | `a + b` | 定义加法或合并行为 |
| `__sub__(self, other)` | `a - b` | 定义减法或差值行为 |
| `__eq__(self, other)` | `a == b` | 定义两个对象“值相等”的判定规则 |
| `__len__(self)` | `len(obj)` | 定义容器长度或区间大小 |

> [!WARNING]
> **避坑提醒：自定义类的 `==` 默认比较的是内存地址，不是内容！**
> 如果你没有为 `Vault` 实现 `__eq__`，那么即使两个金库钱数完全一样，`Vault(10, 0, 0) == Vault(10, 0, 0)` 也会返回 **`False`**（因为它们是内存中两个不同的对象实例）。只有显式定义了 `__eq__(self, other)`，Python 才会按你指定的属性去比对它们是否相等。

---

## 八、本课全景复盘

回顾整节将近 3 小时的 Lecture 8，我们其实只围绕着一件事层层推进——**如何用面向对象思维把复杂数据和规则关进清晰、安全、可复用的“蓝图”里**：

1. **数据建模升级**：当 `tuple`（不可变但无字段名）、`list`（无字段名）和 `dict`（缺少类型与校验约束）力不从心时，用 `class` 定义专属类型。
2. **数据与防御性封装**：用 `__init__` + `raise` 把好对象诞生的入口；用 `@property` 与 `@attr.setter`（配合 `_attr` 内部变量）把好后续修改的门禁；用 `__str__` 和自定义方法赋予对象行为。
3. **方法归属分级**：操作单个对象用**实例方法（`self`）**，操作类或充当工厂构造用 **`@classmethod`（`cls`）**，纯工具函数用 **`@staticmethod`**。
4. **复用与表达力**：用**继承**与 `super()` 消除多类之间的重复代码（并看懂 Python 异常体系）；用**运算符重载**（`__add__` 等）让自定义对象像内置类型一样自然参与运算。

---

## 课后动手小练习

请务必自己新建 `.py` 文件运行测试，遇到报错先看 traceback 自己排查，再展开参考答案对照思路。

### 练习 1：饼干罐类 `Jar`（改编自 CS50P PSet 8 *Cookie Jar*）

实现一个饼干罐类 `Jar`，满足以下全部要求：
1. `__init__(self, capacity=12)`：初始化饼干罐的最大容量 `capacity`（默认 `12`）与当前饼干数 `size`（初始为 `0`）。若 `capacity` 不是非负整数（小于 `0` 或不是 `int`），抛出 `ValueError`。
2. `__str__(self)`：返回当前饼干数量对应个数的 `"🍪"` 字符串（例如 3 块饼干返回 `"🍪🍪🍪"`）。
3. `deposit(self, n)`：往罐里放 `n` 块饼干；如果 `n < 0` 或放入后超出 `capacity`，抛出 `ValueError`。
4. `withdraw(self, n)`：从罐里取 `n` 块饼干；如果 `n < 0` 或罐内剩余不足，抛出 `ValueError`。
5. 使用 `@property` 提供只读的 `capacity` 和 `size` 属性，防止外部直接乱改 `jar.size = 999`。

<details>
<summary>点击查看参考答案与解析</summary>

```python
# jar.py
class Jar:
    def __init__(self, capacity=12):
        # 检查容量必须是非负整数（注意在 Python 中 bool 是 int 的子类，排除 bool 更严谨）
        if not isinstance(capacity, int) or isinstance(capacity, bool) or capacity < 0:
            raise ValueError("Capacity must be a non-negative integer")
        self._capacity = capacity
        self._size = 0

    def __str__(self):
        # 利用字符串乘法生成对应数量的饼干符号
        return "🍪" * self._size

    def deposit(self, n):
        if not isinstance(n, int) or n < 0:
            raise ValueError("Deposit amount must be a non-negative integer")
        if self._size + n > self._capacity:
            raise ValueError("Exceeds jar capacity")
        self._size += n

    def withdraw(self, n):
        if not isinstance(n, int) or n < 0:
            raise ValueError("Withdraw amount must be a non-negative integer")
        if n > self._size:
            raise ValueError("Not enough cookies in the jar")
        self._size -= n

    # 只定义 @property 而不定义 setter，即可把属性设为“只读”
    @property
    def capacity(self):
        return self._capacity

    @property
    def size(self):
        return self._size


if __name__ == "__main__":
    jar = Jar(5)
    jar.deposit(3)
    print(jar, f"({jar.size}/{jar.capacity})")  # 🍪🍪🍪 (3/5)
    jar.withdraw(1)
    print(jar, f"({jar.size}/{jar.capacity})")  # 🍪🍪 (2/5)
```

**要点解析**：只提供 `@property` Getter 而**不提供 Setter** 是 Python 实现“只读属性”的标准手法；如果外部尝试执行 `jar.size = 100`，Python 会直接抛出 `AttributeError: property 'size' of 'Jar' object has no setter`，从而强制所有增减操作都必须经过 `deposit()` 和 `withdraw()` 的合法性校验。

</details>

### 练习 2：给 `Vault` 金库加上“进制换算类方法”与 `==` 比较

在《哈利·波特》设定中，`1 Galleon = 17 Sickles`，`1 Sickle = 29 Knuts`（即 `1 Galleon = 493 Knuts`）。请扩展本课的 `Vault` 类：
1. 添加一个类方法 `@classmethod def from_knuts(cls, total_knuts):`，输入总铜纳特数（非负整数），自动向上换算为最简的 `(galleons, sickles, knuts)` 并返回一个 `Vault` 对象；
2. 实现 `__eq__(self, other)`：只要两个金库的**总价值（折合铜纳特）相等**，就判定为 `True`（例如 `Vault(1, 0, 0) == Vault(0, 17, 0)` 应返回 `True`）。

<details>
<summary>点击查看参考答案与解析</summary>

```python
# vault_ext.py
class Vault:
    KNUTS_PER_SICKLE = 29
    SICKLES_PER_GALLEON = 17
    KNUTS_PER_GALLEON = KNUTS_PER_SICKLE * SICKLES_PER_GALLEON  # 493

    def __init__(self, galleons=0, sickles=0, knuts=0):
        self.galleons = galleons
        self.sickles = sickles
        self.knuts = knuts

    def __str__(self):
        return f"{self.galleons} Galleons, {self.sickles} Sickles, {self.knuts} Knuts"

    # 用 @property 动态计算总铜纳特价值，无需额外维护同步字段
    @property
    def total_knuts(self):
        return (
            self.galleons * self.KNUTS_PER_GALLEON
            + self.sickles * self.KNUTS_PER_SICKLE
            + self.knuts
        )

    # 工厂类方法：从总铜纳特数反向换算并构造 Vault 实例
    @classmethod
    def from_knuts(cls, total_knuts):
        if total_knuts < 0:
            raise ValueError("Total knuts cannot be negative")
        galleons, rem = divmod(total_knuts, cls.KNUTS_PER_GALLEON)
        sickles, knuts = divmod(rem, cls.KNUTS_PER_SICKLE)
        return cls(galleons, sickles, knuts)

    # 重载 "==" 运算符：按总价值比较
    def __eq__(self, other):
        if not isinstance(other, Vault):
            return NotImplemented
        return self.total_knuts == other.total_knuts


if __name__ == "__main__":
    v1 = Vault(1, 0, 0)
    v2 = Vault(0, 17, 0)
    v3 = Vault.from_knuts(1000)
    print("v1 == v2:", v1 == v2)  # True
    print("v3      :", v3)        # 2 Galleons, 0 Sickles, 14 Knuts
```

**要点解析**：这里综合运用了类变量（换算常量）、计算型 `@property`、`@classmethod` 替代构造函数以及 `__eq__` 运算符重载。内置函数 `divmod(a, b)` 一次返回 `(a // b, a % b)`，非常适合进制拆分。

</details>

### 练习 3：逆向热身——用 OOP 建模二进制程序内存段（`MemoryRegion` 与 `ElfSection`）

在分析 Linux ELF 可执行文件时，程序加载到内存后会划分为多个连续区间（如 `.text` 代码段、`.rodata` 只读数据段、`.data` 数据段）。请你编写一套迷你建模类：
1. 定义父类 `MemoryRegion`，包含 `start`（起始地址，整数）和 `size`（大小，正整数，通过 `@property` 和 setter 保证 `size > 0`）；
   - 提供只读属性 `end`（返回 `start + size`）；
   - 实现 `__len__(self)` 返回 `size`；
   - 实现 `contains(self, addr)` 判断某个内存地址是否落在 `[start, end)` 左闭右开区间内；
2. 定义子类 `ElfSection(MemoryRegion)`，新增 `name`（如 `".text"`）和 `perms`（如 `"r-x"`），用 `super().__init__(start, size)` 复用父类初始化；
   - 实现 `__str__(self)`，输出类似 `[.text] 0x00401000 - 0x00402000 (size=0x1000, perms=r-x)`；
   - 添加类方法 `from_hex(cls, name, start_hex, size_hex, perms="r--")`，支持直接传十六进制字符串（如 `"0x401000"`, `"0x1000"`）构造对象。

<details>
<summary>点击查看参考答案与解析</summary>

```python
# elf_section.py
class MemoryRegion:
    def __init__(self, start, size):
        if not isinstance(start, int) or start < 0:
            raise ValueError("Start address must be a non-negative integer")
        self._start = start
        # 通过 setter 执行合法性检查
        self.size = size

    @property
    def start(self):
        return self._start

    @property
    def size(self):
        return self._size

    @size.setter
    def size(self, value):
        if not isinstance(value, int) or value <= 0:
            raise ValueError("Section size must be a positive integer")
        self._size = value

    # 结束地址是动态派生属性，设为只读 @property
    @property
    def end(self):
        return self._start + self._size

    # 支持 len(region)
    def __len__(self):
        return self._size

    # 判断目标地址是否落在该内存区间内（左闭右开 [start, end)）
    def contains(self, addr):
        return self._start <= addr < self.end


class ElfSection(MemoryRegion):
    def __init__(self, name, start, size, perms="r--"):
        # 调用父类构造函数校验并初始化 start 和 size
        super().__init__(start, size)
        if not name:
            raise ValueError("Section name cannot be empty")
        self.name = name
        self.perms = perms

    def __str__(self):
        return (
            f"[{self.name}] 0x{self.start:08x} - 0x{self.end:08x} "
            f"(size=0x{self.size:x}, perms={self.perms})"
        )

    # 工厂类方法：自动解析十六进制字符串，方便逆向脚本调用
    @classmethod
    def from_hex(cls, name, start_hex, size_hex, perms="r--"):
        start = int(start_hex, 16)
        size = int(size_hex, 16)
        return cls(name, start, size, perms)


if __name__ == "__main__":
    text_sec = ElfSection.from_hex(".text", "0x401000", "0x1000", "r-x")
    print(text_sec)
    print("Section bytes:", len(text_sec))
    print("Contains 0x4012a0?", text_sec.contains(0x4012A0))
    print("Contains 0x402000?", text_sec.contains(0x402000))
```

预期终端输出：

```text
[.text] 0x00401000 - 0x00402000 (size=0x1000, perms=r-x)
Section bytes: 4096
Contains 0x4012a0? True
Contains 0x402000? False
```

**要点解析**：这段不到 60 行的代码把本课几乎所有核心概念串成了一套真实的逆向分析数据结构雏形——父类 `MemoryRegion` 负责通用地址区间运算，子类 `ElfSection` 扩展段名与读写执行权限（`r-x`），`@classmethod` 让十六进制字符串解析变得一行搞定。你以后阅读 GDB 插件（如 `pwndbg`）或 `pyelftools` 源码时，会看到大量一模一样的设计模式！

</details>

<!-- NEXT_STEP_NAV_START -->
---

> ⬅️ 上一课：[正则表达式（Regular Expressions）](./09-cs50p-lecture-7-regular-expressions.md) ｜ 📖 [本课目录](./README.md) ｜ ➡️ 下一课：[Python 进阶特性与工程技巧（Et Cetera）](./11-cs50p-lecture-9-et-cetera.md)
