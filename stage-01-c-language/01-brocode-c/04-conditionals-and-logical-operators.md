# 第 4 课：条件分支（if / switch）与逻辑运算符（if statements, switch & logical operators）

> 📍 **当前位置**：[首页](../../README.md) › [🧭 通关向导](../../LEARNING-PATH.md) › [阶段 1](../README.md) › [1.1 C 语言指针、堆内存与过关实战](./README.md) › 第 4 / 15 课

> | 项目 | 内容 |
> | :--- | :--- |
> | **所属阶段** | [阶段 1：C 语言基础（指针与内存）](../README.md) |
> | **所属课程** | [1.1 C 语言完整入门与过关实战 — Bro Code C Programming](./README.md)（第 4 / 15 课） |
> | **原视频 / 课程直达** | [YouTube 原视频直达（01:02:40 起）](https://www.youtube.com/watch?v=87SH2Cn0s9A&t=3760s) |
> | **时长 / 章节范围** | `01:02:40–01:29:16`（约 26 分钟） |
> | **涵盖小节时间戳** | `01:02:40` if statements ✔️ · `01:06:46` switch statements 🔽 · `01:10:25` temperature conversion program 🌡️ · `01:17:15` calculator program 🖩 · `01:21:46` AND logical operator `&&` · `01:25:22` OR logical operator `\|\|` · `01:27:22` NOT logical operator `!` |
> | **前置知识** | 第 1–3 课：GCC 编译运行流程、基本数据类型（`int`/`double`/`char`/`bool`）、`scanf` 用户输入与算术运算符 |
> | **资料溯源与严谨度标注** | 基于 Bro Code《C Programming Full Course for free》对应章节时间戳大纲、C11 语言标准及本机 GCC (Linux x86-64) 实测编写；示例程序、编译命令与输出均为等价可复现教学实例，并补充逆向工程视角解析，原视频逐帧演示请对照原视频链接。 |

---

## 本节学习目标

学完本课后，你应当能够独立完成以下任务并准确检验自己的掌握程度：

1. **熟练编写 `if / else if / else` 分支结构**：理解 C 语言“非 0 即真、0 为假”的布尔语义，严格区分赋值 `=` 与相等比较 `==`。
2. **掌握 `switch` 多路分支与穿透机制**：清楚 `case`、`break`、`default` 的执行流程，能有意识地利用或防范穿透（Fall-through），并解决 `scanf` 读字符时的换行符残留问题。
3. **独立完成交互式控制流程序**：结合 `<ctype.h>` 的 `toupper()` 与分支嵌套，写出具备非法输入拦截与除零防护的温度转换器和四则运算计算器。
4. **精通逻辑运算符与短路求值**：掌握 `&&`、`||`、`!` 的真值表与短路求值（Short-Circuit Evaluation）特性，避开链式不等式与按位运算符混淆等高频坑点。
5. **建立逆向工程控制流映射直觉**：能把条件分支、跳转表与德·摩根定律，对应到未来 Ghidra/IDA 反编译伪代码与控制流图（CFG）的分析逻辑中。

---

## 核心英文术语对照表

| 英文术语 | 中文含义 | 本课核心理解 |
| :--- | :--- | :--- |
| **Conditional Statement** | 条件语句 | 根据表达式真假决定执行哪条路径的语法结构（如 `if`、`switch`） |
| **Control Flow** | 控制流 | 指令顺序执行或条件跳转的逻辑路径，是逆向分析的核心脉络 |
| **Control Flow Graph (CFG)** | 控制流图 | 将基本块按跳转关系连接成的有向图，Ghidra/IDA 图形视图的底层形态 |
| **Relational Operator** | 关系运算符 | 比较数值大小或相等关系的运算符（`==`、`!=`、`>`、`<`、`>=`、`<=`），结果为 `1` 或 `0` |
| **Boolean Expression** | 布尔表达式 | 代表真假的表达式；C 语言中 `0` 为假，任意非零值（如 `1`、`-5`）均为真 |
| **Switch Statement** | 多路分支语句 | 针对单个整型或字符型值与多个常量 `case` 做精确匹配的分支结构 |
| **Fall-through** | 分支穿透 | `switch` 命中 `case` 后因缺少 `break` 而继续顺次执行下方 `case` 代码的现象 |
| **Jump Table** | 跳转表 | 编译器为密集 `switch` 生成的地址索引表，可在汇编层实现 O(1) 多路跳转 |
| **Logical Operator** | 逻辑运算符 | 组合多个条件或对条件取反的运算符，包含逻辑与 `&&`、逻辑或 `\|\|` 和逻辑非 `!` |
| **Short-Circuit Evaluation** | 短路求值 | 在 `&&` 或 `\|\|` 运算中，左侧足以决定整体结果时直接跳过右侧求值的机制 |
| **Input Buffer** | 输入缓冲区 | 标准输入（`stdin`）暂存键盘字符的队列，残留换行符 `\n` 常引发 `scanf("%c")` 误读 |
| **De Morgan's Laws** | 德·摩根定律 | 描述逻辑与、或、非等价改写的法则，常用于还原反编译器生成的“取反式”校验 |

---

## 一、条件分支的核心：`if / else if / else` 与关系运算符

对应原视频：`01:02:40 if statements ✔️`

前面三课的程序都是从 `main()` 第一行顺次执行到底的“直线型代码”。然而真实的软件——如登录验证、输入合法性检查或软件授权校验——必须根据运行时数据决定走哪条路径。控制程序走向分叉路口的基础语句就是 **`if`**。

### 1. C 语言的真假本质与关系运算符

C 语言在底层用**整数**表达逻辑真假：

- **`0` 表示假（False）**；
- **任何非零值（如 `1`、`-1`、`42`）均表示真（True）**。

引入 `<stdbool.h>` 后，可以使用更直观的 `bool`、`true`（值为 `1`）与 `false`（值为 `0`）。构造判断条件的 6 个**关系运算符（Relational Operators）**如下：

| 运算符 | 含义 | 示例表达式 | 当 `age = 18` 时的结果 |
| :---: | :--- | :---: | :---: |
| `==` | 等于（双等号） | `age == 18` | `1`（真） |
| `!=` | 不等于 | `age != 18` | `0`（假） |
| `>` | 大于 | `age > 18` | `0`（假） |
| `<` | 小于 | `age < 20` | `1`（真） |
| `>=` | 大于等于 | `age >= 18` | `1`（真） |
| `<=` | 小于等于 | `age <= 17` | `0`（假） |

> [!WARNING]
> **高频致命坑点：`==` 误写成 `=` 与省略花括号 `{}`**
> 1. **赋值代替比较**：若把 `if (age == 0)` 误写为 `if (age = 0)`，C 语言不仅不会报语法错误，还会把 `0` 赋给 `age` 并以赋值结果 `0`（假）作为条件；而 `if (age = 18)` 会篡改变量值且分支永远为真！编译时务必开启 `-Wall` 捕获此类告警。
> 2. **悬空语句与缩进欺骗**：C 语言不靠缩进划分代码块，省略 `{}` 时只有紧跟的第一条语句归 `if` 管辖。历史上著名的苹果 SSL 证书校验漏洞（`CVE-2014-1266`，俗称 **`goto fail` 漏洞**），正是因为省略花括号且多复制了一行 `goto fail;`，导致无论证书真伪都直接跳过签名验证。**无论分支里有多少行语句，始终加上 `{}`！**

### 2. `if / else if / else` 的执行逻辑图解

多分支 `if - else if - else` 会**严格自上而下**测试条件；一旦命中第一个为真的分支，执行完其代码块后便立刻跳出整个结构，**后续所有 `else if` 和 `else` 均不再检查**。

下面的控制流图直观展示了年龄校验的决策路径（逆向分析中控制流图 CFG 的雏形）：

```mermaid
flowchart TD
    A["开始：读取整数 age"] --> B{"age >= 18 ?"}
    B -->|成立| C["输出：校验通过，允许注册"]
    B -->|不成立| D{"age == 0 ?"}
    D -->|成立| E["输出：刚刚出生，无法注册"]
    D -->|不成立| F{"age < 0 ?"}
    F -->|成立| G["输出：年龄不能为负数"]
    F -->|不成立| H["输出：尚未成年，拒绝注册"]
    C --> I["程序结束 return 0"]
    E --> I
    G --> I
    H --> I
```

### 3. 完整可复现代码示例：年龄准入校验

将代码保存为 `ex1_if_age.c`：

```c
#include <stdio.h>

int main(void) {
    int age = 0; // 存储用户输入的年龄

    printf("请输入你的年龄: ");
    if (scanf("%d", &age) != 1) { // 检查输入是否为合法整数
        printf("输入格式错误，请输入整数。\n");
        return 1; // 返回非 0 状态码表示异常退出
    }

    // 自上而下依次判定条件，命中任意分支后跳过其余分支
    if (age >= 18) {
        printf("校验通过：你已满 18 岁，可以注册账号！\n");
    } else if (age == 0) {
        printf("校验失败：你刚刚出生，无法注册！\n");
    } else if (age < 0) {
        printf("校验失败：年龄不能为负数！\n");
    } else {
        // 仅当以上所有条件均不成立（即 1 <= age <= 17）时执行
        printf("校验拒绝：你尚未成年，暂无法注册。\n");
    }

    return 0;
}
```

使用 GCC 编译并测试 4 组边界输入：

```bash
gcc -std=c11 -Wall -Wextra ex1_if_age.c -o ex1_if_age
./ex1_if_age
```

实测运行输出（依次测试 `20`、`0`、`-5`、`15`）：

```text
请输入你的年龄: 20
校验通过：你已满 18 岁，可以注册账号！

请输入你的年龄: 0
校验失败：你刚刚出生，无法注册！

请输入你的年龄: -5
校验失败：年龄不能为负数！

请输入你的年龄: 15
校验拒绝：你尚未成年，暂无法注册。
```

> [!TIP]
> **逆向视角衔接（从 `if` 到控制流图 CFG 与补丁破解）**
> CPU 汇编里没有 `if` 或 `else` 关键字。GCC 会将上述条件编译为“比较指令 + 条件跳转指令”（如 x86-64 的 `cmp` 搭配 `jge`/`jne`/`jl`），并将相邻代码块划分为**基本块（Basic Block）**。未来在 Ghidra 或 IDA Pro 图形视图中看到的绿色/红色分叉箭头，正是 `if / else` 构成的控制流图（CFG）。入门级 CrackMe 补丁修改（Patching）的本质，就是定位关键 `if (check_password())` 对应的条件跳转指令，将其反转（如 `je` 改 `jne`）或用 `nop` 覆盖，从而强行改写执行流。

---

## 二、多路精确匹配：`switch` 语句与穿透（Fall-through）机制

对应原视频：`01:06:46 switch statements 🔽`

当需要把**同一个变量**反复与多个固定常量做相等判断时（如成绩等级 `'A'`~`'F'` 或命令编号 `1`~`9`），写一长串 `else if` 非常冗长，此时应当使用 **`switch` 语句**。

### 1. `switch` 的语法要素与穿透机制

- **控制表达式**：`switch (expr)` 括号内必须是**整型兼容类型**（`int`、`char`、`short`、`long`、`enum`）。字符 `'A'` 能放进 `switch`，是因为 C 语言中字符常量本质上就是它的 ASCII 整数编码（`'A' == 65`）。
- **`case` 与 `default`**：每个 `case` 后必须接**编译期常量**且不可重复；`default` 用于兜底所有未匹配的输入。
- **穿透现象（Fall-through）**：`switch` 匹配到某个 `case` 后，会从该标签一路顺次往下执行，**直到遇到 `break;` 或 `switch` 结束**。
  - **意外穿透**：漏写 `break;` 会导致继续执行下一个 `case` 的代码，引发严重 Bug；
  - **有意穿透**：将多个 `case` 堆叠在一起（例如 `case 'A': case 'a':`），可简洁地共享同一段处理代码。

> [!WARNING]
> **`switch` 与 `scanf("%c")` 的三大常见陷阱**
> 1. **类型限制**：`switch` 不能用于 `float`/`double` 或字符串 `char[]`（字符串比较需用第 6 课的 `strcmp()`）。
> 2. **漏写 `break` 引发越权**：真实漏洞审计中常出现 `switch` 权限分支漏写 `break`，导致普通用户穿透进入管理员权限代码块。
> 3. **`scanf("%c")` 吞掉残留换行符 `\n`**：先前输入数字按回车后，`'\n'` 会残留在**输入缓冲区（Input Buffer）**中；若紧接着调用 `scanf("%c", &ch)`，它会立刻把 `'\n'` 读走导致看起来“跳过输入”。**标准解法是在 `%c` 前加一个空格写成 `scanf(" %c", &ch)`**，自动跳过所有前导空白符（空格、制表符、换行符）。

### 2. 完整可复现代码示例：成绩等级分发器

保存为 `ex2_switch_grade.c`：

```c
#include <stdio.h>

int main(void) {
    char grade = '\0'; // 存储成绩等级字符

    printf("请输入成绩等级 (A/B/C/D/F): ");
    // 注意 %c 前的空格：跳过缓冲区可能残留的空格或换行符
    scanf(" %c", &grade);

    // switch 对整型或字符型（本质是 ASCII 整数）进行精确匹配
    switch (grade) {
        case 'A':
        case 'a': // 有意利用穿透（fall-through）合并大小写分支
            printf("优秀（Perfect）！\n");
            break; // 必须用 break 跳出 switch，防止继续执行下方分支
        case 'B':
        case 'b':
            printf("良好（You did good）！\n");
            break;
        case 'C':
        case 'c':
            printf("及格（You did okay）！\n");
            break;
        case 'D':
        case 'd':
            printf("勉强通过（At least it's not an F）！\n");
            break;
        case 'F':
        case 'f':
            printf("不及格（YOU FAILED）！\n");
            break;
        default: // 兜底所有未匹配的输入
            printf("无效输入：'%c' 不是合法的成绩等级。\n", grade);
            break;
    }

    return 0;
}
```

编译与多组实测运行输出：

```bash
gcc -std=c11 -Wall -Wextra ex2_switch_grade.c -o ex2_switch_grade
./ex2_switch_grade
```

```text
请输入成绩等级 (A/B/C/D/F): a
优秀（Perfect）！

请输入成绩等级 (A/B/C/D/F): C
及格（You did okay）！

请输入成绩等级 (A/B/C/D/F): Z
无效输入：'Z' 不是合法的成绩等级。
```

### 3. 编译器底层优化：跳转表（Jump Table）

当 `switch` 分支较多且 `case` 数值较密集时，编译器会在只读数据段（`.rodata`）构造一张存放各分支目标地址的**跳转表（Jump Table）**，运行期逻辑等价于如下伪代码：

```text
index = input - min_case
if (index > range) goto default_block
goto jump_table[index]   // O(1) 时间复杂度一次间接跳转！
```

> [!TIP]
> **逆向视角衔接（用跳转表定位程序“中枢神经”）**
> 在逆向分析网络协议处理器（解析命令字 `opcode`）、加壳虚拟机（VM Interpreter）和状态机时，程序最核心的调度循环几乎总是包含一个大型 `switch` 跳转表。只要在 Ghidra/IDA 中识别出间接跳转 `jmp [table + reg*8]` 或反编译出的大 `switch`，你就精准定位到了整个程序的指令分发中枢。

---

## 三、综合实战 1：摄氏度与华氏度双向转换器

对应原视频：`01:10:25 temperature conversion program 🌡️`

本节综合运用 `if / else if / else`、`<ctype.h>` 字符处理与浮点计算，完成一个实用的温度单位转换程序。

### 1. 设计要点剖析

- **输入规范化（`toupper()`）**：引入 `<ctype.h>` 后，调用 `toupper((unsigned char)unit)` 可将小写 `'c'`/`'f'` 统一转为大写 `'C'`/`'F'`（非字母原样保留），大幅精简条件分支。强转为 `(unsigned char)` 是 C11 推荐的安全写法，可避免有符号负值 `char` 在部分平台触发未定义行为（UB）。
- **防范整数除法截断**：转换公式为 `F = C × (9 / 5) + 32` 与 `C = (F - 32) × (5 / 9)`。在 C 语言中，**绝对不能写成 `9 / 5` 或 `5 / 9`**，因为整型除法会直接丢弃小数部分（`9 / 5` 得 `1`，`5 / 9` 直接变 `0`！），必须写成 `9.0 / 5.0` 和 `5.0 / 9.0`。

### 2. 完整可复现代码示例

保存为 `ex3_temp_convert.c`：

```c
#include <stdio.h>
#include <ctype.h> // 提供 toupper() 字符转大写函数

int main(void) {
    char unit = '\0';   // 存储温度单位：C 或 F
    double temp = 0.0;  // 使用 double 提高浮点运算精度

    printf("当前温度的单位是摄氏度 (C) 还是华氏度 (F)?: ");
    scanf(" %c", &unit); // 前导空格吸收残留空白符

    // 将小写字母统一转为大写，减少后续条件分支数量
    unit = (char)toupper((unsigned char)unit);

    if (unit == 'C') {
        printf("请输入摄氏温度 (°C): ");
        scanf("%lf", &temp);
        // 必须写成 9.0 / 5.0（或 1.8），避免整数除法 9 / 5 被截断为 1
        double fahrenheit = (temp * 9.0 / 5.0) + 32.0;
        printf("转换结果: %.2f °C = %.2f °F\n", temp, fahrenheit);
    } else if (unit == 'F') {
        printf("请输入华氏温度 (°F): ");
        scanf("%lf", &temp);
        double celsius = (temp - 32.0) * 5.0 / 9.0;
        printf("转换结果: %.2f °F = %.2f °C\n", temp, celsius);
    } else {
        printf("错误：'%c' 不是有效的温度单位，请输入 C 或 F。\n", unit);
    }

    return 0;
}
```

编译并测试合法小写 `c`、大写 `F` 与非法单位 `K`：

```bash
gcc -std=c11 -Wall -Wextra ex3_temp_convert.c -o ex3_temp_convert
./ex3_temp_convert
```

```text
当前温度的单位是摄氏度 (C) 还是华氏度 (F)?: c
请输入摄氏温度 (°C): 37.5
转换结果: 37.50 °C = 99.50 °F

当前温度的单位是摄氏度 (C) 还是华氏度 (F)?: F
请输入华氏温度 (°F): 98.6
转换结果: 98.60 °F = 37.00 °C

当前温度的单位是摄氏度 (C) 还是华氏度 (F)?: K
错误：'K' 不是有效的温度单位，请输入 C 或 F。
```

---

## 四、综合实战 2：控制台四则运算计算器

对应原视频：`01:17:15 calculator program 🖩`

下面使用 `switch` 编写加、减、乘、除控制台计算器，并演示在 `case` 内部嵌套 `if / else` 做边界防护。

### 1. 防御性边界检查：拦截除数为 0

未校验除数为 `0` 是经典的运行时缺陷：

- **整型除零**（如 `10 / 0`）：Linux x86-64 下直接触发硬件异常并抛出 `SIGFPE` 信号导致进程崩溃；
- **浮点除零**（`double`）：`10.0 / 0.0` 得到 `inf`（无穷大），`0.0 / 0.0` 得到 `nan`（非数字），污染后续逻辑。

因此在 `case '/':` 内部嵌套 `if (num2 == 0.0)` 进行提前拦截。

### 2. 完整可复现代码示例

保存为 `ex4_calculator.c`：

```c
#include <stdio.h>

int main(void) {
    char op = '\0';      // 运算符：+ - * /
    double num1 = 0.0;   // 第一个操作数
    double num2 = 0.0;   // 第二个操作数
    double result = 0.0; // 运算结果

    printf("请输入运算符 (+ - * /): ");
    scanf(" %c", &op);

    printf("请输入第一个数字: ");
    scanf("%lf", &num1);

    printf("请输入第二个数字: ");
    scanf("%lf", &num2);

    // 根据运算符字符分发到对应的计算分支
    switch (op) {
        case '+':
            result = num1 + num2;
            printf("结果: %.2f + %.2f = %.2f\n", num1, num2, result);
            break;
        case '-':
            result = num1 - num2;
            printf("结果: %.2f - %.2f = %.2f\n", num1, num2, result);
            break;
        case '*':
            result = num1 * num2;
            printf("结果: %.2f * %.2f = %.2f\n", num1, num2, result);
            break;
        case '/':
            // 嵌套 if 拦截除数为 0 的边界情况
            if (num2 == 0.0) {
                printf("错误：除数不能为 0！\n");
            } else {
                result = num1 / num2;
                printf("结果: %.2f / %.2f = %.2f\n", num1, num2, result);
            }
            break;
        default:
            printf("错误：'%c' 不是支持的运算符。\n", op);
            break;
    }

    return 0;
}
```

编译并测试正常乘法、除零保护与未知运算符 `%`：

```bash
gcc -std=c11 -Wall -Wextra ex4_calculator.c -o ex4_calculator
./ex4_calculator
```

```text
请输入运算符 (+ - * /): *
请输入第一个数字: 12.5
请输入第二个数字: 4
结果: 12.50 * 4.00 = 50.00

请输入运算符 (+ - * /): /
请输入第一个数字: 10
请输入第二个数字: 0
错误：除数不能为 0！

请输入运算符 (+ - * /): %
请输入第一个数字: 10
请输入第二个数字: 3
错误：'%' 不是支持的运算符。
```

---

## 五、逻辑运算符（`&&`、`||`、`!`）与短路求值机制

对应原视频：`01:21:46 AND &&` · `01:25:22 OR ||` · `01:27:22 NOT !`

实际业务经常需要同时校验多项条件，例如“温度在 0~30°C **且** 天气晴朗”、“温度过低 **或** 过高”、“**非** 调试状态”。C 语言提供三大**逻辑运算符（Logical Operators）**组合布尔条件。

### 1. 三大逻辑运算符真值表

设 `A` 与 `B` 为任意条件表达式（非 0 为真 `1`，`0` 为假 `0`）：

| `A` | `B` | 逻辑与 `A && B`（全真才真） | 逻辑或 `A \|\| B`（一真即真） | 逻辑非 `!A`（真假反转） |
| :---: | :---: | :---: | :---: | :---: |
| `1`（真） | `1`（真） | `1` | `1` | `0` |
| `1`（真） | `0`（假） | `0` | `1` | `0` |
| `0`（假） | `1`（真） | `0` | `1` | `1` |
| `0`（假） | `0`（假） | `0` | `0` | `1` |

运算符优先级顺序：`!` > 关系运算符（`>`、`==` 等） > `&&` > `||`。混用 `&&` 与 `||` 时，务必使用圆括号 `()` 显式分组以消除歧义。

> [!WARNING]
> **逻辑运算的三大经典深坑**
> 1. **严禁写链式不等式 `0 <= temp <= 30`**：C 语言按左结合将其解析为 `(0 <= temp) <= 30`。无论 `temp` 为何值（哪怕是 `100`），`0 <= temp` 结果只能是 `0` 或 `1`，而 `0 <= 30` 与 `1 <= 30` **永远为真**！判断区间必须写成 `temp >= 0 && temp <= 30`。
> 2. **切勿混淆逻辑运算符（`&&`、`||`）与按位运算符（`&`、`|`）**：按位运算符是对二进制位逐位计算（第 11 课详解）且不具备短路特性。例如 `1 && 2` 为真（`1`），但 `1 & 2`（二进制 `01 & 10`）结果是 `0`（假）！
> 3. **警惕短路跳过副作用**：不要把必须执行的自增或赋值写在 `&&` / `||` 右侧（如 `if (flag && ++count > 0)`），当 `flag` 为假时 `++count` 根本不会执行。

### 2. 核心进阶原理：短路求值（Short-Circuit Evaluation）

C 标准规定 `&&` 与 `||` 严格**从左向右**求值，并具备**短路求值**机制：

- **`A && B`**：先计算 `A`；若 `A` 为假（`0`），整体必为假，**直接跳过 `B` 不再执行**。
- **`A || B`**：先计算 `A`；若 `A` 为真（非 `0`），整体必为真，**直接跳过 `B` 不再执行**。

短路求值是 C 语言最关键的**安全守卫（Guard）模式**。例如 `if (divisor != 0 && (100 / divisor) > 5)` 以及第 12 课将频繁使用的空指针检查 `if (ptr != NULL && *ptr == 'A')`，都依赖左侧为假时直接短路跳过右侧，彻底避免除零崩溃或非法内存访问。

```mermaid
flowchart TD
    S["开始判定 A && B"] --> A{"先计算左侧 A"}
    A -->|假 0| F["短路跳过 B：直接走 else 分支"]
    A -->|真 非0| B{"再计算右侧 B"}
    B -->|假 0| F
    B -->|真 非0| T["整体为真：进入 if 分支"]
```

### 3. 完整可复现代码示例：组合条件与短路守卫实测

保存为 `ex5_logical_ops.c`：

```c
#include <stdio.h>
#include <stdbool.h> // 引入 bool、true 和 false

int main(void) {
    double temp = 25.0;  // 当前温度（°C）
    bool sunny = true;   // 是否晴朗

    // 1. 逻辑与 (&&)：所有子条件同时为真，整体才为真
    if (temp >= 0.0 && temp <= 30.0 && sunny) {
        printf("[&& 测试] 温度适宜且阳光明媚，适合外出！\n");
    } else {
        printf("[&& 测试] 天气条件不理想。\n");
    }

    // 2. 逻辑或 (||)：只要满足任意一个极端条件，整体即为真
    double extreme_temp = -5.0;
    if (extreme_temp <= 0.0 || extreme_temp >= 30.0) {
        printf("[|| 测试] 预警：当前温度 %.1f °C 处于极端区间！\n", extreme_temp);
    }

    // 3. 逻辑非 (!)：对布尔结果取反
    bool is_raining = false;
    if (!is_raining) {
        printf("[!  测试] 当前没有下雨，无需带伞。\n");
    }

    // 4. 短路求值（Short-Circuit Evaluation）实战验证
    // 当 divisor == 0 时，左侧 (divisor != 0) 为假，右侧 (100 / divisor) 不会被执行
    int divisor = 0;
    if (divisor != 0 && (100 / divisor) > 5) {
        printf("[短路测试] 商大于 5。\n");
    } else {
        printf("[短路测试] 安全拦截：因左侧条件为假，右侧除零表达式被短路跳过，程序未崩溃！\n");
    }

    return 0;
}
```

编译并运行：

```bash
gcc -std=c11 -Wall -Wextra ex5_logical_ops.c -o ex5_logical_ops
./ex5_logical_ops
```

```text
[&& 测试] 温度适宜且阳光明媚，适合外出！
[|| 测试] 预警：当前温度 -5.0 °C 处于极端区间！
[!  测试] 当前没有下雨，无需带伞。
[短路测试] 安全拦截：因左侧条件为假，右侧除零表达式被短路跳过，程序未崩溃！
```

### 4. 反编译伪代码中的“取反迷雾”

原代码若写的是 `if (a >= 0 && a <= 30 && sunny) { success(); } else { fail(); }`，在 Ghidra / IDA 反编译结果中往往会被优化成如下“早退式取反判断”：

```c
if (a < 0 || a > 30 || !sunny) {
    fail();
    return;
}
success();
```

> [!TIP]
> **逆向视角衔接（德·摩根定律破解反编译取反条件）**
> 上述改写背后的数学基础正是**德·摩根定律（De Morgan's Laws）**：`!(A && B)` 等价于 `!A || !B`，`!(A || B)` 等价于 `!A && !B`。阅读反编译代码时，一旦遇到连续的 `if (异常条件) return 0;` 拦截块，只需把每个拦截条件整体取反并用 `&&` 连接，就能瞬间还原出程序真正放行的合法输入规则。

---

## 课后动手小练习

### 练习 1：代码审计与排错（找出 3 处隐藏 Bug）

下面这段“权限与年龄核验”代码片段存在 **3 处极其危险的逻辑 Bug**。请先不要上机，用肉眼把它们全部找出来并说明危害：

```c
int role = 2;   // 1=管理员, 2=普通用户
int age = 120;  // 用户年龄

// 片段 A：检查年龄是否在 18 到 65 岁之间
if (18 <= age <= 65) {
    printf("年龄合规\n");
}

// 片段 B：检查是否为管理员
if (role = 1) {
    printf("欢迎管理员！\n");
}

// 片段 C：按角色分发权限
switch (role) {
    case 2:
        printf("授予：普通只读权限\n");
    case 1:
        printf("授予：最高管理员权限\n");
        break;
    default:
        printf("未知角色\n");
        break;
}
```

<details><summary>点击查看参考答案与解析</summary>

1. **片段 A（链式不等式 Bug）**：`18 <= age <= 65` 按左结合先算 `18 <= 120` 得 `1`，再算 `1 <= 65` 得 `1`（真），导致 120 岁甚至负数都能通过校验。应修复为 `if (age >= 18 && age <= 65)`。
2. **片段 B（误把 `==` 写成 `=`）**：`if (role = 1)` 把赋值结果 `1`（真）当作条件，同时把普通用户的 `role` 直接篡改成了 `1`，造成逻辑提权。应修复为 `if (role == 1)`。
3. **片段 C（`switch` 漏写 `break` 穿透 Bug）**：`case 2:` 末尾缺少 `break;`，当 `role == 2` 时会穿透执行 `case 1:`，误将管理员权限授予普通用户。应在 `case 2:` 的 `printf` 后补上 `break;`。

</details>

---

### 练习 2：编程实战——简易软件授权预检器

编写完整 C 程序 `exercise2_license.c`，读取用户输入的 3 个整数：版本号 `version`、用户等级 `level`（`1`=普通用户，`2`=VIP 用户，`3`=系统管理员）、调试标志 `debug_input`（`0`=关闭，`非 0`=开启）。要求：

1. 使用 `switch (level)` 打印用户身份名称；若非 `1`/`2`/`3`，打印错误提示并 `return 1;` 提前退出；
2. 仅当同时满足“版本号在 `2` 到 `5` 之间（含边界）”、“等级为 VIP 或管理员”、“**未开启**调试模式”时，输出校验通过，否则输出校验拒绝。

<details><summary>点击查看参考答案与解析</summary>

参考实现（已通过 `gcc -std=c11 -Wall -Wextra -Werror` 编译验证）：

```c
#include <stdio.h>
#include <stdbool.h>

int main(void) {
    int version = 0;
    int level = 0;
    int debug_input = 0;

    printf("请输入版本号 (整数): ");
    scanf("%d", &version);
    printf("请输入用户等级 (1=普通, 2=VIP, 3=管理员): ");
    scanf("%d", &level);
    printf("是否开启调试模式 (0=关闭, 1=开启): ");
    scanf("%d", &debug_input);

    bool is_debug = (debug_input != 0);

    // 1. 使用 switch 打印等级信息
    switch (level) {
        case 1:
            printf("[身份识别] 当前等级：普通用户\n");
            break;
        case 2:
            printf("[身份识别] 当前等级：VIP 用户\n");
            break;
        case 3:
            printf("[身份识别] 当前等级：系统管理员\n");
            break;
        default:
            printf("[身份识别] 错误：未知等级 %d，终止校验。\n", level);
            return 1;
    }

    // 2. 使用逻辑运算符组合授权条件
    if ((version >= 2 && version <= 5) && (level == 2 || level == 3) && !is_debug) {
        printf("[授权结果] 校验通过：允许访问高级功能！\n");
    } else {
        printf("[授权结果] 校验拒绝：不满足授权策略。\n");
    }

    return 0;
}
```

测试两组输入（`3 2 0` 与 `3 2 1`）的运行结果：

```text
[身份识别] 当前等级：VIP 用户
[授权结果] 校验通过：允许访问高级功能！

[身份识别] 当前等级：VIP 用户
[授权结果] 校验拒绝：不满足授权策略。
```

</details>

---

### 练习 3：逆向伪代码阅读与德·摩根定律实战

假设你在 Ghidra 反编译窗口中看到了如下校验代码：

```c
if (!(pin >= 1000 && pin <= 9999) || is_locked != 0 || (role != 1 && role != 2)) {
    printf("Access Denied\n");
} else {
    printf("Access Granted\n");
}
```

请思考并回答：
1. 运用德·摩根定律，写出进入 `Access Granted` 分支所需的正向 C 语言条件表达式；
2. 当 `pin = 500`、`is_locked = 1`、`role = 1` 时，程序执行 `if` 条件时**会不会**计算 `is_locked != 0`？为什么？

<details><summary>点击查看参考答案与解析</summary>

1. **正向放行条件还原**：
   进入 `else` 必须让三个 `||` 子条件全为假。利用德·摩根定律取反（`!(A || B || C)` ⇔ `!A && !B && !C`）：
   - `!(!(pin >= 1000 && pin <= 9999))` ⇒ `pin >= 1000 && pin <= 9999`
   - `!(is_locked != 0)` ⇒ `is_locked == 0`（或 `!is_locked`）
   - `!(role != 1 && role != 2)` ⇒ `role == 1 || role == 2`

   合并后的正向条件表达式为：

   ```c
   (pin >= 1000 && pin <= 9999) && (is_locked == 0) && (role == 1 || role == 2)
   ```

2. **短路求值分析**：
   **不会计算 `is_locked != 0`！**
   因为最外层是逻辑或 `||`，程序从左到右先求值 `!(pin >= 1000 && pin <= 9999)`。当 `pin = 500` 时该子条件直接为真（`1`）；依据 `||` 的**短路求值机制**，程序立即跳入 `Access Denied` 分支，根本不会去评估右侧的 `is_locked != 0` 和角色校验。在动态调试下断点或打补丁时，必须先排查前置短路条件是否提前拦断了执行流。

</details>

<!-- NEXT_STEP_NAV_START -->
---

> ⬅️ 上一课：[算术/复合赋值运算符、用户输入与数学函数](./03-operators-and-user-input.md) ｜ 📖 [本课目录](./README.md) ｜ ➡️ 下一课：[函数、参数传递、返回值、三元运算符与函数原型](./05-functions-arguments-and-prototypes.md)
