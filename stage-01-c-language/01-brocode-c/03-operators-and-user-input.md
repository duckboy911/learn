# 第 3 课：算术/复合赋值运算符、用户输入与数学函数（Operators, User Input & Math Functions）

> 📍 **当前位置**：[首页](../../README.md) › [🧭 通关向导](../../LEARNING-PATH.md) › [阶段 1](../README.md) › [1.1 C 语言指针、堆内存与过关实战](./README.md) › 第 3 / 15 课

> | 项目 | 内容 |
> | :--- | :--- |
> | **所属阶段** | [阶段 1：C 语言基础（指针与内存）](../README.md) |
> | **所属课程** | [1.1 C 语言完整入门与过关实战 — Bro Code C Programming](./README.md)（第 3 / 15 课） |
> | **原视频/课程直达** | [Bro Code C Programming Full Course (00:42:43–01:02:40)](https://www.youtube.com/watch?v=87SH2Cn0s9A&t=2563s) |
> | **时长/章节范围** | `00:42:43–01:02:40`（约 20 分钟，涵盖 6 个小节） |
> | **前置知识** | 第 1 课（GCC 编译与终端运行）、第 2 课（`int` / `float` / `double` / `char` 数据类型、`printf` 格式说明符与 `const` 常量） |
> | **资料溯源与严谨度标注** | 基于本集原视频公开章节元数据与标准 C11/C17（Linux x86-64 GCC）规范编写，所有示例代码均经本地 `gcc -std=c17 -Wall -Wextra` 实测验证；原视频逐帧演示与界面细节请对照原视频 |

### 本课涵盖的原视频精确时间戳

| 原视频时间戳 | 原视频小节标题 | 对应本课核心内容 |
| :---: | :--- | :--- |
| [`00:42:43`](https://www.youtube.com/watch?v=87SH2Cn0s9A&t=2563s) | `arithmetic operators ➗` | 算术运算符、整数除法截断、强制类型转换与自增/自减 |
| [`00:46:15`](https://www.youtube.com/watch?v=87SH2Cn0s9A&t=2775s) | `augmented assignment operators 🧮` | 复合赋值运算符（`+=` `-=` `*=` `/=` `%=`）与运算优先级 |
| [`00:48:18`](https://www.youtube.com/watch?v=87SH2Cn0s9A&t=2898s) | `user input ⌨️` | `scanf` 与 `fgets` 读取标准输入、缓冲区残留 `\n` 清理 |
| [`00:55:16`](https://www.youtube.com/watch?v=87SH2Cn0s9A&t=3316s) | `math functions 📚` | `<math.h>` 常用数学函数与 Linux GCC `-lm` 链接机制 |
| [`00:57:57`](https://www.youtube.com/watch?v=87SH2Cn0s9A&t=3477s) | `circle circumference program ⚪` | 综合实战一：圆的周长与面积计算器（`%lf` 输入要点） |
| [`01:00:46`](https://www.youtube.com/watch?v=87SH2Cn0s9A&t=3646s) | `hypotenuse calculator program 📐` | 综合实战二：直角三角形斜边计算器（`sqrt` / `pow` 联动） |

---

## 本节学习目标

完成本课学习并敲完所有示例后，你应当能够做到：

1. **精准掌控算术运算细节**：熟练使用 `+`、`-`、`*`、`/`、`%`、`++`、`--` 与复合赋值运算符，清晰区分**整数除法截断**与**浮点强制类型转换**、**前置自增**与**后置自增**的行为差异。
2. **安全处理标准输入（`stdin`）**：理解键盘输入缓冲区的运作机制，掌握 `scanf` 读取数值与 `fgets` 安全读取带空格字符串的标准写法，彻底解决混用时“跳过输入”和末尾残留 `\n` 的问题。
3. **正确调用并链接 `<math.h>`**：熟练使用 `sqrt`、`pow`、`round`、`ceil`、`floor`、`fabs`、`log` 与三角函数，理解在 Linux GCC 环境下必须在命令末尾追加 `-lm` 才能链接数学库 `libm` 的原因。
4. **建立逆向代码阅读直觉**：在未来使用 Ghidra/IDA 分析二进制程序时，能一眼认出 `__isoc99_scanf`、无边界 `%s` 引发的栈溢出风险、`fgets` + `strcspn` 标准输入套路，以及反编译代码中的整数算术校验逻辑。

---

## 核心英文术语对照表

| 英文术语 | 中文含义 | 本课核心理解 |
| :--- | :--- | :--- |
| `Arithmetic Operator` | 算术运算符 | 执行加、减、乘、除、取模及自增/自减运算的符号（`+` `-` `*` `/` `%` `++` `--`） |
| `Integer Division` | 整数除法 | 两个整数执行 `/` 运算时直接丢弃小数部分（向零截断），如 `5 / 2` 结果为 `2` |
| `Modulo / Modulus (%)` | 取模（求余）运算符 | 计算两个整数相除后的余数（如 `5 % 2 == 1`），不能直接用于浮点数 |
| `Type Casting` | 强制类型转换 | 用 `(double)x` 等语法显式转换表达式类型，常用于触发浮点除法避免精度丢失 |
| `Increment / Decrement` | 自增 / 自减 | `++` 与 `--`；前置（`++a`）先改值后参与表达式，后置（`a++`）先取旧值再改值 |
| `Augmented Assignment` | 复合赋值运算符 | 将算术运算与赋值合并的简写形式（`+=` `-=` `*=` `/=` `%=`） |
| `Standard Input (stdin)` | 标准输入流 | 程序默认接收键盘输入的字节流，底层带行缓冲（通常在按下回车后提交数据） |
| `Address-of Operator (&)` | 取地址运算符 | 获取变量在内存中的地址，`scanf` 必须拿到地址才能把用户输入写回该变量 |
| `Input Buffer` | 输入缓冲区 | 暂存键盘字符（包括换行符 `\n`）的临时内存区，`scanf` 与 `fgets` 混用时的核心关注点 |
| `Buffer Overflow` | 缓冲区溢出 | 写入的数据超过字符数组预留容量，覆盖相邻栈内存，是二进制安全中最经典的漏洞之一 |
| `Null Terminator ('\0')` | 空字符终止符 | 值为 `0x00` 的单字节标记，C 语言字符串依靠它判断文本在哪里结束 |
| `Math Library (libm / -lm)` | 数学函数库 | Linux 下独立于标准 C 库 `libc` 的数学动态库 `libm.so`，编译 `<math.h>` 程序须显式链接 `-lm` |

---

## 一、算术运算符与整数截断（Arithmetic Operators）

在 C 语言中，数值计算依赖 7 个最常用的算术运算符：

| 运算符 | 英文名称 | 作用说明 | 示例（设 `x = 5, y = 2`） | 结果 |
| :---: | :--- | :--- | :--- | :---: |
| `+` | Addition | 加法 | `x + y` | `7` |
| `-` | Subtraction | 减法 | `x - y` | `3` |
| `*` | Multiplication | 乘法 | `x * y` | `10` |
| `/` | Division | 除法（整数相除会截断小数） | `x / y` | `2` |
| `%` | Modulus | 取模 / 求余（仅限整数） | `x % y` | `1` |
| `++` | Increment | 变量自身加 `1` | `x++` 或 `++x` | `x` 变为 `6` |
| `--` | Decrement | 变量自身减 `1` | `y--` 或 `--y` | `y` 变为 `1` |

### 1.1 最容易踩坑的“整数除法截断”与强制类型转换

在数学里 $5 \div 2 = 2.5$，但在 C 语言中，**只要 `/` 左右两侧的操作数都是整型（如 `int`），CPU 执行的就是整数除法指令**，结果的小数部分会被**直接向零截断**（`5 / 2` 得到 `2`，`-5 / 2` 得到 `-2`），绝对不会四舍五入。

更隐蔽的错误写法是：

```c
int x = 5;
int y = 2;
double wrong = x / y;        // 错误！右边先算出整数 2，再转成 2.0 赋给 wrong
double also_wrong = (double)(x / y); // 仍然错误！括号里已经先截断成 2 了
double right = (double)x / y;        // 正确！先把 x 转为 double，y 随之隐式提升为 double，结果为 2.5
```

### 1.2 取模运算符 `%` 的适用范围

取模运算符 `%` 返回整数相除的余数，常用于判断奇偶性（`n % 2 == 0`）、循环索引回绕（`index % length`）以及拆分进制位（如 `num % 10` 取个位数）。

- **只能用于整型**（`int`、`long`、`unsigned int` 等）；对 `float` 或 `double` 直接写 `5.5 % 2.0` 会直接编译报错，浮点数求余需使用 `<math.h>` 中的 `fmod(5.5, 2.0)`。
- **符号规则（C99/C11 标准）**：余数的符号与**被除数（左侧操作数）**一致，满足 `(a / b) * b + (a % b) == a`（例如 `-7 % 3 == -1`）。

### 1.3 前置自增（`++c`）与后置自增（`a++`）

当 `a++` 或 `++a` 单独占一行语句时，二者最终效果完全一致（都是让变量加 `1`）。但一旦把它放进赋值或复合表达式中，求值顺序就截然不同：

- **后置 `a++`（先用旧值，后加 1）**：`int b = a++;` 等价于先把 `a` 当前的值赋给 `b`，然后再把 `a` 加 `1`。
- **前置 `++c`（先加 1，后用新值）**：`int d = ++c;` 等价于先把 `c` 加 `1`，再把加完后的新值赋给 `d`。

### 1.4 完整可复现代码示例

保存为 `arithmetic_demo.c`：

```c
#include <stdio.h>

int main(void) {
    int x = 5;
    int y = 2;

    printf("x + y = %d\n", x + y);
    printf("x - y = %d\n", x - y);
    printf("x * y = %d\n", x * y);

    // 整数除法：小数部分直接截断（向零取整），而非四舍五入
    int int_div = x / y;
    // 强制类型转换：先将 x 转为 double，再触发隐式提升进行浮点除法
    double real_div = (double)x / y;
    int remainder = x % y;

    printf("整数除法 x / y       = %d\n", int_div);
    printf("浮点除法 (double)x/y = %.2f\n", real_div);
    // 注意：printf 中输出字面量百分号 % 需要写成 %%
    printf("取模运算 x %% y       = %d\n", remainder);

    // 前置自增 vs 后置自增
    int a = 10;
    int b = a++;  // 先取 a 的旧值 10 赋给 b，再把 a 变为 11
    int c = 10;
    int d = ++c;  // 先把 c 变为 11，再取新值 11 赋给 d

    printf("后置 a++: a = %d, b = %d\n", a, b);
    printf("前置 ++c: c = %d, d = %d\n", c, d);

    return 0;
}
```

编译并运行：

```bash
gcc -std=c17 -Wall -Wextra arithmetic_demo.c -o arithmetic_demo
./arithmetic_demo
```

实测运行输出：

```text
x + y = 7
x - y = 3
x * y = 10
整数除法 x / y       = 2
浮点除法 (double)x/y = 2.50
取模运算 x % y       = 1
后置 a++: a = 11, b = 10
前置 ++c: c = 11, d = 11
```

> [!TIP]
> **逆向视角衔接：编译器对除法、取模与自增的“变身术”**
> 以后在 Ghidra 或 IDA 中阅读反编译代码时，你会经常遇到两类与算术运算符强相关的现象：
> 1. **2 的幂次优化**：源码中的 `x * 2`、`x / 2`、`x % 2`（尤其是无符号整型 `unsigned int`）在编译优化后通常会变成位运算 `x << 1`、`x >> 1`、`x & 1`；而除以非 2 的幂（如 `x / 10`）在底层汇编里往往会被编译器替换成**魔数乘法 + 右移**（例如乘以 `0x66666667` 再右移），不要被反编译器偶尔暴露出的神秘大十六进制常数吓到——它本质上就是一次常量整数除法！
> 2. **循环与校验特征**：反编译代码中高频出现的 `iVar1 = iVar1 + 1`、`*(byte *)(key + (i % 8))` 分别对应循环计数器和循环密钥加密（如循环 XOR），养成看到 `%` 就联想“周期/余数/哈希桶”的直觉非常关键。

---

## 二、复合赋值运算符（Augmented Assignment Operators）

当我们需要对一个变量执行某种运算，并把结果**重新存回这个变量自身**时，可以使用复合赋值运算符让代码更紧凑、更易读：

| 复合赋值写法 | 严格等价展开 | 说明 |
| :---: | :--- | :--- |
| `x += expr;` | `x = x + (expr);` | 累加 |
| `x -= expr;` | `x = x - (expr);` | 累减 |
| `x *= expr;` | `x = x * (expr);` | 累乘 |
| `x /= expr;` | `x = x / (expr);` | 累除 |
| `x %= expr;` | `x = x % (expr);` | 累模 |

**特别注意右侧隐含的括号**：复合赋值运算符的优先级非常低（与 `=` 相同），**右边整个表达式会先计算完毕**，再与左边做运算。因此 `score *= 2 + 1;` 等价于 `score = score * (2 + 1);`，**而不是** `score * 2 + 1`。

保存为 `augmented_demo.c`：

```c
#include <stdio.h>

int main(void) {
    int score = 10;

    score += 5;      // 等价于 score = score + 5      -> 15
    printf("score += 5   -> %d\n", score);

    score -= 3;      // 等价于 score = score - 3      -> 12
    printf("score -= 3   -> %d\n", score);

    score *= 2 + 1;  // 等价于 score = score * (2 + 1) -> 36
    printf("score *= 2+1 -> %d\n", score);

    score /= 4;      // 等价于 score = score / 4      -> 9
    printf("score /= 4   -> %d\n", score);

    score %= 4;      // 等价于 score = score % 4      -> 1
    printf("score %%= 4   -> %d\n", score);

    return 0;
}
```

编译并运行：

```bash
gcc -std=c17 -Wall -Wextra augmented_demo.c -o augmented_demo
./augmented_demo
```

实测运行输出：

```text
score += 5   -> 15
score -= 3   -> 12
score *= 2+1 -> 36
score /= 4   -> 9
score %= 4   -> 1
```

在反编译工具（如 Ghidra / Hex-Rays）的伪 C 代码中，累加校验和（Checksum）、自定义哈希计算经常以 `uVar1 = uVar1 * 0x1f + bVar2;` 或 `local_18 += 4;` 的形式密集出现，理解复合赋值与优先级能帮你迅速理清算法递推公式。

---

## 三、标准用户输入：`scanf` 与 `fgets`（User Input）

前两课的所有数据都是写死在源码里的（硬编码）。从本节开始，我们通过标准输入流 `stdin` 读取用户从键盘输入的数据。C 语言初学者最常使用两个输入函数：**`scanf`** 和 **`fgets`**。

### 3.1 `scanf`：读取格式化数据，以及为什么必须写 `&`

读取整数或浮点数时，通常使用 `scanf`：

```c
int age = 0;
scanf("%d", &age);
```

这里有两个必须理解透彻的要点：

1. **为什么 `age` 前面必须加 `&`？**  
   `&` 是**取地址运算符（Address-of Operator）**。在 C 语言中，函数调用默认是“按值传递”（只把变量的值拷贝一份给函数）。如果直接传 `age`，`scanf` 根本不知道调用者变量 `age` 在内存的哪个位置，无法修改它。传 `&age` 相当于把 `age` 的**内存门牌号**交给 `scanf`，它就能把解析出的数字直接写入那块内存。（关于指针和内存地址的完整原理，第 12 课会彻底展开。）
2. **为什么读取字符数组（字符串）时通常不加 `&`？**  
   如果你定义 `char word[32];`，数组名 `word` 在作为函数参数传递时，会自动退化为数组首元素的内存地址（等价于 `&word[0]`），因此写 `scanf("%31s", word)` 即可。
3. **`scanf` 的返回值**：`scanf` 会返回**成功匹配并赋值的字段个数**。比如 `if (scanf("%d", &age) != 1)` 就能检测用户是否误输入了非数字字符（如 `"abc"`）。

### 3.2 为什么读取姓名/整行文本应该用 `fgets` 而不是 `scanf("%s", ...)`

`scanf("%s", name)` 有两大硬伤：
- **遇到空白字符就停**：输入 `"Ada Lovelace"` 时，`scanf("%s", name)` 只会读走 `"Ada"`，后面的 `"Lovelace"` 留在缓冲区里污染下一次读取。
- **没有长度上限极易溢出**：如果数组只有 32 字节，用户一口气输入 100 个字符，`scanf("%s", name)` 会毫不客气地写穿数组边界，直接触发**栈缓冲区溢出（Stack Buffer Overflow）**。

相比之下，**`fgets(缓冲区, 缓冲区字节大小, stdin)`** 是安全读取整行文本的标准武器：
- 允许包含空格；
- 最多读取 `sizeof(name) - 1` 个字符，并**自动在末尾补上字符串结束符 `'\0'`**，杜绝越界写入；
- 唯一需要注意的是：只要缓冲区装得下，**`fgets` 会把用户按下的回车换行符 `'\n'` 一并存进数组里**，通常需要手动去掉。

### 3.3 核心原理：`stdin` 输入缓冲区与“换行符残留”机制

几乎所有 C 新手都遇到过这个灵异现象：先用 `scanf("%d", &age)` 输入完年龄按回车，紧接着的 `fgets(name, sizeof(name), stdin)` **根本不等待键盘输入就直接跳过了**！

原因在于标准输入流 `stdin` 的行缓冲机制——下面这张流程图展示了完整过程：

```mermaid
flowchart LR
    A["键盘输入: 21 并按回车"] --> B["stdin 缓冲区存入字符 2 1 和换行符"]
    B --> C["scanf 读走整数 21"]
    C --> D["缓冲区仍残留一个换行符"]
    D --> E["直接调用 fgets: 立即读到换行符并返回空行"]
    D --> F["先用 getchar 循环清空本行"]
    F --> G["再调用 fgets: 正常等待并读取含空格整行"]
```

再来看 `fgets` 读取 `"Ada Lovelace"` 并按回车后，字符数组在内存中的真实布局，以及如何把末尾的 `'\n'` 替换成字符串结束符 `'\0'`：

```text
调用 fgets(name, sizeof(name), stdin) 后（假设 char name[16]）:
索引:  [0] [1] [2] [3] [4] [5] [6] [7] [8] [9] [10][11][12] [13] [14][15]
内容:  'A' 'd' 'a' ' ' 'L' 'o' 'v' 'e' 'l' 'a' 'c' 'e' '\n' '\0'  ?   ?
                                                        ▲
                                        fgets 保留的换行符 (0x0A)

执行 name[strcspn(name, "\n")] = '\0' 后:
索引:  [0] [1] [2] [3] [4] [5] [6] [7] [8] [9] [10][11][12] [13] [14][15]
内容:  'A' 'd' 'a' ' ' 'L' 'o' 'v' 'e' 'l' 'a' 'c' 'e' '\0' '\0'  ?   ?
                                                        ▲
                                        原地替换为结束符 (0x00)
```

> **细节对比**：原视频中使用的是 `name[strlen(name) - 1] = '\0';`（需要 `#include <string.h>`）。这种写法在正常短输入时有效，但存在两个边界隐患：如果输入过长被截断（缓冲区里根本没有 `'\n'`），它会误删最后一个有效字符；如果输入为空串（`strlen == 0`），`0 - 1` 会无符号下溢导致越界写内存。相比之下，**`name[strcspn(name, "\n")] = '\0';`**（同样来自 `<string.h>`）会精准定位第一个 `'\n'` 的索引；若不存在 `'\n'`，则返回末尾 `'\0'` 的索引，无论任何输入都绝对安全！

### 3.4 常见坑点与避坑指南

> [!WARNING]
> **用户输入三大高危坑点（务必避开）**
> 1. **`scanf` 漏写 `&`**：写成 `scanf("%d", age);` 会把未初始化或为 `0` 的变量值当成内存地址去写入，程序几乎必然当场崩溃并报错 `Segmentation fault (core dumped)`。开启 `-Wall` 编译时 GCC 会立刻给出格式不匹配警告。
> 2. **无边界 `scanf("%s", buf)` 引发缓冲区溢出**：永远不要对未知输入使用裸 `%s`！若确实只需要读单个无空格单词，请显式限制最大宽度（例如对 `char buf[32]` 写 `scanf("%31s", buf)`，留 1 字节给 `'\0'`）；更推荐统一使用 `fgets`。
> 3. **混用 `scanf` 与 `fgets` 忘记清空缓冲区**：`scanf("%d", &age)` 会在 `stdin` 中留下 `'\n'`（甚至用户多敲的空格），务必在调用 `fgets` 前通过 `while ((ch = getchar()) != '\n' && ch != EOF) {}` 彻底排空当前行。

### 3.5 完整可复现代码示例

保存为 `user_input_demo.c`：

```c
#include <stdio.h>
#include <string.h>

int main(void) {
    char name[32];  // 预留 32 字节缓冲区（最多存 31 个可见字符 + 1 个 '\0'）
    int age = 0;

    printf("请输入你的年龄: ");
    // 读取整型必须传 &age；检查返回值是否为 1 以防非数字输入
    if (scanf("%d", &age) != 1) {
        printf("输入格式无效！\n");
        return 1;
    }

    // 关键步骤：清空 stdin 中残留的换行符 '\n' 及同行多余字符
    int ch;
    while ((ch = getchar()) != '\n' && ch != EOF) {
        // 空循环体：逐字符丢弃直到行尾或输入结束
    }

    printf("请输入你的全名（支持空格）: ");
    if (fgets(name, sizeof(name), stdin) != NULL) {
        // 安全移除 fgets 保留在末尾的 '\n'
        name[strcspn(name, "\n")] = '\0';
    }

    printf("\n你好，%s！你今年 %d 岁。\n", name, age);
    return 0;
}
```

编译并运行：

```bash
gcc -std=c17 -Wall -Wextra user_input_demo.c -o user_input_demo
./user_input_demo
```

交互运行输出（依次输入 `21` 回车、`Ada Lovelace` 回车）：

```text
请输入你的年龄: 21
请输入你的全名（支持空格）: Ada Lovelace

你好，Ada Lovelace！你今年 21 岁。
```

> [!TIP]
> **逆向视角衔接：在 Ghidra / IDA 中识别标准输入与漏洞特征**
> 在 Linux（glibc）上编译的程序放进 Ghidra 反编译后，你会频繁看到下面两种极其经典的模式：
> 1. **`__isoc99_scanf` 名字映射**：源码里的 `scanf("%d", &age)` 在 Linux ELF 二进制中常被解析为 `__isoc99_scanf("%d", &local_14)`，它就是标准 C99/C11 版 `scanf`，不必疑惑。如果发现 `__isoc99_scanf("%s", local_48)` 或 `gets(local_48)`，这就是审计与 CTF Pwn 中最典型的**栈缓冲区溢出入口点**。
> 2. **安全输入惯用指纹**：绝大多数现代 CrackMe 或命令行工具的 `main()` 开头，都会出现 `fgets(local_48, 0x20, stdin); sVar1 = strcspn(local_48, "\n"); local_48[sVar1] = '\0';`——以后一看到这三行连招，你就可以直接跳过细节，心里默念“这里安全读取了一行用户输入到 `local_48`”。

---

## 四、标准数学库函数与 `-lm` 链接（Math Functions & `<math.h>`）

C 语言本身没有内置求幂运算符（注意：`^` 在 C 里是**按位异或 XOR**，不是乘方！）。开方、求幂、取整、对数与三角函数都定义在标准数学头文件 **`#include <math.h>`** 中，默认参数和返回值类型均为高精度浮点数 **`double`**：

| 函数调用 | 数学含义 | 示例 | 返回结果 | 易错提醒 |
| :--- | :--- | :--- | :---: | :--- |
| `sqrt(x)` | 平方根 $\sqrt{x}$ | `sqrt(9.0)` | `3.0` | 负数输入会返回 `NaN` |
| `pow(a, b)` | 幂运算 $a^b$ | `pow(2.0, 4.0)` | `16.0` | 整数平方直接用 `a * a` 更快 |
| `round(x)` | 四舍五入到最近整数 | `round(3.14)` | `3.0` | 返回类型仍是 `double` |
| `ceil(x)` | 向上取整 $\lceil x \rceil$ | `ceil(3.14)` | `4.0` | 哪怕小数是 `.01` 也会进位 |
| `floor(x)` | 向下取整 $\lfloor x \rfloor$ | `floor(3.99)` | `3.0` | 负数 `floor(-3.1)` 为 `-4.0` |
| `fabs(x)` | 浮点数绝对值 $\lvert x \rvert$ | `fabs(-100.5)` | `100.5` | 整型绝对值用 `<stdlib.h>` 的 `abs()` |
| `log(x)` | 自然对数 $\ln(x)$ | `log(3.0)` | `1.098612` | 以 $e$ 为底；以 10 为底是 `log10(x)` |
| `sin(x)` | 正弦 $\sin(x)$ | `sin(45.0)` | `0.850904` | **参数单位是弧度（rad），不是角度！** |
| `cos(x)` | 余弦 $\cos(x)$ | `cos(45.0)` | `0.525322` | 角度转弧度：`deg * PI / 180.0` |
| `tan(x)` | 正切 $\tan(x)$ | `tan(45.0)` | `1.619775` | 同样使用弧度制 |

### 4.1 完整可复现代码示例

保存为 `math_demo.c`：

```c
#include <stdio.h>
#include <math.h>

int main(void) {
    double a = sqrt(9.0);        // 平方根: 3.0
    double b = pow(2.0, 4.0);    // 幂运算 2^4: 16.0
    double c = round(3.14);      // 四舍五入: 3.0
    double d = ceil(3.14);       // 向上取整: 4.0
    double e = floor(3.99);      // 向下取整: 3.0
    double f = fabs(-100.5);     // 浮点数绝对值: 100.5
    double g = log(3.0);         // 自然对数 ln(3)
    double h = sin(45.0);        // 正弦值（注意：参数为 45 弧度，而非 45 度）
    double i = cos(45.0);        // 余弦值（45 弧度）
    double j = tan(45.0);        // 正切值（45 弧度）

    printf("sqrt(9.0)    = %.2f\n", a);
    printf("pow(2, 4)    = %.2f\n", b);
    printf("round(3.14)  = %.1f\n", c);
    printf("ceil(3.14)   = %.1f\n", d);
    printf("floor(3.99)  = %.1f\n", e);
    printf("fabs(-100.5) = %.1f\n", f);
    printf("log(3.0)     = %.6f\n", g);
    printf("sin(45 rad)  = %.6f\n", h);
    printf("cos(45 rad)  = %.6f\n", i);
    printf("tan(45 rad)  = %.6f\n", j);

    return 0;
}
```

编译并运行（**务必在命令最后加上 `-lm`**）：

```bash
gcc -std=c17 -Wall -Wextra math_demo.c -o math_demo -lm
./math_demo
```

实测运行输出：

```text
sqrt(9.0)    = 3.00
pow(2, 4)    = 16.00
round(3.14)  = 3.0
ceil(3.14)   = 4.0
floor(3.99)  = 3.0
fabs(-100.5) = 100.5
log(3.0)     = 1.098612
sin(45 rad)  = 0.850904
cos(45 rad)  = 0.525322
tan(45 rad)  = 1.619775
```

> [!WARNING]
> **Linux GCC 经典链接报错：为什么只写 `#include <math.h>` 还不够？**
> 如果你在 Linux 下省略 `-lm` 直接执行 `gcc hypotenuse_calc.c -o hypotenuse_calc`，当调用的参数是运行期变量（无法被编译器直接常量折叠）时，链接器 `ld` 会抛出如下真实错误：
> ```text
> /usr/bin/ld: ...: undefined reference to `pow'
> /usr/bin/ld: ...: undefined reference to `sqrt'
> collect2: error: ld returned 1 exit status
> ```
> **底层原因**：`#include <math.h>` 只在**编译阶段**提供函数声明；而这些数学函数的机器码在 Linux 上存放在独立的数学动态库 `libm.so.6` 中（与默认自动链接的标准 C 库 `libc.so.6` 分离）。`-lm` 告诉链接器去链接 `libm`，且必须放在 `.c` 文件**之后**，因为 GNU 链接器按从左到右的顺序解析未定义符号。

---

## 五、综合实战一：圆的周长与面积计算器（Circle Circumference & Area）

结合第 2 课的 `const double` 常量和本课的 `scanf` + 算术运算，我们编写一个计算圆周长（$C = 2\pi r$）与面积（$A = \pi r^2$）的实用程序。

**格式说明符关键提醒**：
- 在 `printf` 中，`float` 会自动提升为 `double`，所以 `%f` 和 `%lf` 都能打印 `double`；
- 在 **`scanf` 中绝不能混用**：`float` 必须用 `%f`（写入 4 字节），**`double` 必须用 `%lf`（写入 8 字节）**！如果把 `double` 变量错写成 `scanf("%f", &radius)`，只会写入错误的 4 字节浮点数编码，导致读出的结果完全失真。

保存为 `circle_calc.c`：

```c
#include <stdio.h>

int main(void) {
    const double PI = 3.14159;  // 使用 const 防止误修改圆周率常量
    double radius = 0.0;
    double circumference = 0.0;
    double area = 0.0;

    printf("请输入圆的半径: ");
    // 注意：scanf 读取 double 必须使用 %lf，同时校验输入为有效非负数
    if (scanf("%lf", &radius) != 1 || radius < 0.0) {
        printf("请输入有效的非负数字！\n");
        return 1;
    }

    circumference = 2.0 * PI * radius;
    area = PI * radius * radius;

    printf("圆的周长 (Circumference): %.4f\n", circumference);
    printf("圆的面积 (Area):          %.4f\n", area);

    return 0;
}
```

编译并运行：

```bash
gcc -std=c17 -Wall -Wextra circle_calc.c -o circle_calc
./circle_calc
```

实测交互输出（输入半径 `10`）：

```text
请输入圆的半径: 10
圆的周长 (Circumference): 62.8318
圆的面积 (Area):          314.1590
```

---

## 六、综合实战二：直角三角形斜边计算器（Hypotenuse Calculator）

根据勾股定理 $c = \sqrt{a^2 + b^2}$，本实战综合运用 `scanf("%lf", ...)`、`pow()` 与 `sqrt()`。

保存为 `hypotenuse_calc.c`：

```c
#include <stdio.h>
#include <math.h>

int main(void) {
    double a = 0.0;
    double b = 0.0;
    double c = 0.0;

    printf("请输入直角边 A 的长度: ");
    if (scanf("%lf", &a) != 1 || a <= 0.0) {
        printf("输入无效，请输入正数！\n");
        return 1;
    }

    printf("请输入直角边 B 的长度: ");
    if (scanf("%lf", &b) != 1 || b <= 0.0) {
        printf("输入无效，请输入正数！\n");
        return 1;
    }

    // 勾股定理：c = sqrt(a^2 + b^2)
    // 注：工程中对简单平方也常直接写 sqrt(a * a + b * b)，性能更优
    c = sqrt(pow(a, 2.0) + pow(b, 2.0));

    printf("斜边 C 的长度: %.4f\n", c);

    return 0;
}
```

编译并运行（记得加 `-lm`）：

```bash
gcc -std=c17 -Wall -Wextra hypotenuse_calc.c -o hypotenuse_calc -lm
./hypotenuse_calc
```

实测交互输出（依次输入 `3`、`4`）：

```text
请输入直角边 A 的长度: 3
请输入直角边 B 的长度: 4
斜边 C 的长度: 5.0000
```

> [!TIP]
> **逆向视角衔接：数学库函数在二进制里的两种面孔（`-O0` vs `-O2`）**
> 当你用 Linux 下的 `ldd hypotenuse_calc` 查看依赖库时，会看到除了 `libc.so.6` 之外，多出了一行 `libm.so.6`。在反汇编层面：
> - **未开启优化（`-O0`）**时，`pow(a, 2.0)` 和 `sqrt(...)` 会老老实实生成对外部动态链接桩的调用：`call <pow@plt>` 与 `call <sqrt@plt>`；
> - **开启优化（`-O2`）**后，GCC 会识别出 `pow(a, 2.0)` 的指数是常数 `2.0`，直接把耗时的库函数调用优化为一条 x86-64 SSE2 浮点乘法指令 `mulsd xmm0, xmm0`！以后在逆向分析带数学计算的程序（如坐标校验、游戏外挂防作弊距离检测）时，遇到 `xmm0`/`xmm1` 寄存器和 `mulsd`/`addsd`/`sqrtsd`，就能立刻定位到对应的浮点运算公式。

---

## 课后动手小练习

### 练习 1：秒数拆分器与精确平均分（整数截断 vs 强转）

编写一个完整的 C 程序：
1. 让用户输入一个非负总秒数（例如 `3665`），利用整数除法 `/` 与取模 `%` 将其换算为 `X 小时 Y 分钟 Z 秒` 并输出；
2. 给定三门整型成绩 `85`、`90`、`91`，分别演示“直接整数相除”和“强制类型转换为 `double` 后相除”的结果差异（保留 2 位小数）。

<details>
<summary>点击查看参考答案与解析</summary>

完整参考代码（`ex1_solution.c`）：

```c
#include <stdio.h>

int main(void) {
    int total_seconds = 0;
    printf("请输入总秒数: ");
    if (scanf("%d", &total_seconds) != 1 || total_seconds < 0) {
        printf("输入无效！\n");
        return 1;
    }

    int hours = total_seconds / 3600;           // 1 小时 = 3600 秒
    int minutes = (total_seconds % 3600) / 60;  // 扣除整小时后的剩余秒数再除以 60
    int seconds = total_seconds % 60;           // 最终不足 1 分钟的余数

    printf("%d 秒 = %d 小时 %d 分钟 %d 秒\n", total_seconds, hours, minutes, seconds);

    int score1 = 85, score2 = 90, score3 = 91;
    int wrong_avg = (score1 + score2 + score3) / 3;            // 266 / 3 -> 88（小数截断）
    double exact_avg = (double)(score1 + score2 + score3) / 3; // 266.0 / 3 -> 88.67
    printf("错误整数平均分: %d\n", wrong_avg);
    printf("精确浮点平均分: %.2f\n", exact_avg);

    return 0;
}
```

编译运行（输入 `3665`）输出：

```text
请输入总秒数: 3665
3665 秒 = 1 小时 1 分钟 5 秒
错误整数平均分: 88
精确浮点平均分: 88.67
```

**关键解析**：求 `exact_avg` 时必须把 `(double)` 写在求和括号之前，先将总和 `266` 转为 `266.0` 再除以 `3`；若错写成 `(double)((score1 + score2 + score3) / 3)`，括号内仍会先发生整数截断得到 `88.00`。

</details>

---

### 练习 2：捉虫实战——找出下面输入程序的 3 个经典 Bug

下面这段用于读取用户编号和昵称的 C 代码存在 **3 处典型错误**（分别会导致段错误崩溃、跳过输入、输出错行）。请先不运行，靠肉眼排查并写出修复后的版本：

```c
#include <stdio.h>

int main(void) {
    int id = 0;
    char nickname[24];

    printf("请输入编号: ");
    scanf("%d", id);

    printf("请输入昵称（可含空格）: ");
    fgets(nickname, sizeof(nickname), stdin);

    printf("注册成功 -> ID: %d | 昵称: [%s]\n", id, nickname);
    return 0;
}
```

<details>
<summary>点击查看参考答案与解析</summary>

**3 处 Bug 定位**：
1. **Bug 1（致命崩溃）**：`scanf("%d", id);` 漏写了取地址符 `&`，把整数 `0` 当作空指针地址传给 `scanf`，运行时必现 `Segmentation fault`。应改为 `scanf("%d", &id)` 并校验返回值。
2. **Bug 2（跳过昵称输入）**：`scanf` 读完整数后在 `stdin` 中留下了一个 `'\n'`，紧随其后的 `fgets` 立刻读到这个残留的 `'\n'` 就返回了，导致程序根本不等待用户输入昵称。应在两者之间加入 `while ((ch = getchar()) != '\n' && ch != EOF) {}` 清空缓冲区。
3. **Bug 3（末尾残留换行符导致输出错行）**：`fgets` 会把换行符存进 `nickname`，导致打印 `昵称: [%s]` 时右括号 `]` 被挤到下一行。应引入 `#include <string.h>` 并使用 `nickname[strcspn(nickname, "\n")] = '\0';` 移除换行符。

**修复后的完整代码（`ex2_solution.c`）**：

```c
#include <stdio.h>
#include <string.h>

int main(void) {
    int id = 0;
    char nickname[24];

    printf("请输入编号: ");
    if (scanf("%d", &id) != 1) {
        printf("编号格式错误！\n");
        return 1;
    }

    // 清空 stdin 残留换行符与多余字符
    int ch;
    while ((ch = getchar()) != '\n' && ch != EOF) {
    }

    printf("请输入昵称（可含空格）: ");
    if (fgets(nickname, sizeof(nickname), stdin) != NULL) {
        nickname[strcspn(nickname, "\n")] = '\0';
    }

    printf("注册成功 -> ID: %d | 昵称: [%s]\n", id, nickname);
    return 0;
}
```

编译运行（输入 `1001` 与 `Cyber Ninja`）输出：

```text
请输入编号: 1001
请输入昵称（可含空格）: Cyber Ninja
注册成功 -> ID: 1001 | 昵称: [Cyber Ninja]
```

</details>

---

### 练习 3：逆向初体验——还原“反编译伪代码”的唯一正确 PIN 码

假设你用 Ghidra 反编译了一个小型 CrackMe 程序，看到如下风格的核心校验代码。请问输入什么**整数**能让程序输出 `ACCESS GRANTED`？这个解是否唯一？

```c
int local_14 = 0;
int local_10;

printf("PIN: ");
scanf("%d", &local_14);
local_10 = local_14;
local_10 *= 3;
local_10 += 5;
if ((local_10 / 2 == 20) && (local_10 % 2 == 1)) {
    puts("ACCESS GRANTED");
} else {
    puts("ACCESS DENIED");
}
```

<details>
<summary>点击查看参考答案与解析</summary>

**唯一正确答案**：**`12`**

**逆向倒推步骤**：
1. 先看最终校验条件：`(local_10 / 2 == 20) && (local_10 % 2 == 1)`。
   - 在 C 语言整数除法与取模规则下，商为 `20`（非负）且余数为 `1`，说明 `local_10` 必然满足：
     $$\text{local\_10} = 20 \times 2 + 1 = 41$$
   - （注意：如果只有 `local_10 / 2 == 20`，`40` 和 `41` 都能满足整数截断；但加上 `local_10 % 2 == 1` 就唯一锁定了奇数 `41`！）
2. 再逆推前面的复合赋值运算：
   - 原逻辑：`local_10 = local_14 * 3 + 5`
   - 倒推方程：$3 \times \text{local\_14} + 5 = 41 \implies 3 \times \text{local\_14} = 36 \implies \text{local\_14} = 12$。
3. **验证**：输入 `12` → `12 * 3 = 36` → `36 + 5 = 41` → `41 / 2 == 20` 且 `41 % 2 == 1` → 输出 `ACCESS GRANTED`。且该整数解严格唯一。

这就是最基础的“静态逆向分析 + 数学逆推”思维——等学完第 4 课的条件分支与第 11 课的位运算，你就能破解结构复杂得多的校验逻辑！

</details>

<!-- NEXT_STEP_NAV_START -->
---

> ⬅️ 上一课：[变量、数据类型、格式化输出与常量](./02-variables-datatypes-format-specifiers.md) ｜ 📖 [本课目录](./README.md) ｜ ➡️ 下一课：[条件分支（if / switch）与逻辑运算符](./04-conditionals-and-logical-operators.md)
