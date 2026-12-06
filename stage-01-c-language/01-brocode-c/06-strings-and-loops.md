# 第 6 课：字符串处理函数与循环控制（for / while / do-while / break — string functions & loops）

> 📍 **当前位置**：[首页](../../README.md) › [🧭 通关向导](../../LEARNING-PATH.md) › [阶段 1](../README.md) › [1.1 C 语言指针、堆内存与过关实战](./README.md) › 第 6 / 15 课

> | 项目 | 内容 |
> | :--- | :--- |
> | **所属阶段** | [阶段 1：C 语言基础（指针与内存）](../README.md) |
> | **所属课程** | [1.1 C 语言完整入门与过关实战 — Bro Code C Programming](./README.md)（第 6 / 15 课） |
> | **原视频/课程直达链接** | [Bro Code C Programming Full Course (01:45:57–02:09:14)](https://www.youtube.com/watch?v=87SH2Cn0s9A&t=6357s) |
> | **时长/章节范围** | `01:45:57–02:09:14`（共 23 分 17 秒，覆盖字符串函数与 C 全部循环结构） |
> | **前置知识** | 变量与字符数组（[第 2 课](./02-variables-datatypes-format-specifiers.md)）、`fgets`/`scanf` 输入（[第 3 课](./03-operators-and-user-input.md)）、`if/else` 分支（[第 4 课](./04-conditionals-and-logical-operators.md)）、函数基础（[第 5 课](./05-functions-arguments-and-prototypes.md)） |
> | **资料溯源与严谨度标注** | 基于本集原视频元数据、ISO C11/C17 标准库规范与 Linux x86-64 GCC 实测编写；原视频中 Windows/MinGW 非标准函数已注明并提供标准 C 等价实现，原视频逐帧细节请对照原视频。 |

### 原视频精确时间戳小节列表

- `01:45:57` string functions 🔠
- `01:51:00` for loops 🔁
- `01:54:22` while loops ♾️
- `01:58:12` do while loop 🤸‍♂️
- `02:01:35` nested loops ➰
- `02:06:53` break vs continue 🥊

---

## 本节学习目标

1. **理解 C 字符串的内存本质**：掌握“以 `'\0'`（`0x00`）结尾的连续字节数组”模型，准确区分 `strlen` 与 `sizeof`。
2. **熟练使用标准 `<string.h>` 函数并规避跨平台坑点**：掌握 `strlen`、`strncpy`、`strncat`、`strcmp`、`strncmp`、`memset` 的安全写法，明晰 Windows 扩展函数与 Linux GCC 的差异。
3. **区分三种循环的控制流语义**：掌握 `for`（计数型）、`while`（前测试型）与 `do-while`（后测试型）的执行顺序与适用场景。
4. **掌握嵌套循环与 `break` / `continue` 的精确跳转**：能避免 `while` 中 `continue` 引起的死循环，理解 `break` 的最内层作用域限制。
5. **建立逆向反编译初阶直觉**：能够识别 `strcmp == 0` 校验点、编译器对 `for` 循环的底层优化改写以及 `.rodata` 明文特征。

---

## 核心英文术语对照表

| 英文术语 | 中文含义 | 本课核心理解 |
| :--- | :--- | :--- |
| **C-Style String** | C 风格字符串 | C 无内置字符串对象，本质为连续存放的 `char` 数组。 |
| **Null Terminator (`'\0'`)** | 空字符终止符 | 值为 `0x00` 的结束字节，`<string.h>` 全靠它判定边界。 |
| **Buffer Overflow** | 缓冲区溢出 | 写入字节超出数组容量（如滥用 `strcpy`），破坏相邻内存。 |
| **Lexicographical Order** | 字典序 | `strcmp` 逐字节对比首个不同字符 ASCII 值的先后顺序。 |
| **Control Flow Graph (CFG)** | 控制流图 | 逆向工具展示分支与循环基本块跳转关系的核心视图。 |
| **For Loop** | `for` 循环 | 集中书写初始化、条件与步进的计数/遍历循环结构。 |
| **Pre-test Loop (`while`)** | 前测试循环 | 先判条件再进循环体；条件初值为假时执行 0 次。 |
| **Post-test Loop (`do-while`)** | 后测试循环 | 先执行一次循环体再判条件；保证至少执行 1 次。 |
| **Infinite Loop** | 死循环 | 条件恒为真且无有效退出路径，导致程序卡死。 |
| **Nested Loop** | 嵌套循环 | 循环体内嵌套另一循环；总迭代次数为外层乘以内层。 |
| **Break Statement** | `break` 语句 | 立即退出当前**最内层**循环或 `switch`。 |
| **Continue Statement** | `continue` 语句 | 跳过本轮剩余代码；`for` 跳去更新步进，`while` 直接回判条件。 |

---

## 一、C 字符串本质与 `<string.h>` 常用函数（01:45:57）

C 语言没有高层字符串对象，字符串只是一段以 `0x00`（`'\0'`）结尾的连续字节。以 `char first[8] = "Bro";` 为例，其栈内存布局如下：

```text
变量声明：char first[8] = "Bro";   (sizeof(first) == 8, strlen(first) == 3)

内存下标:   [0]     [1]     [2]     [3]     [4]     [5]     [6]     [7]
          +-------+-------+-------+-------+-------+-------+-------+-------+
字符内容: |  'B'  |  'r'  |  'o'  | '\0'  | '\0'  | '\0'  | '\0'  | '\0'  |
十六进制: | 0x42  | 0x72  | 0x6F  | 0x00  | 0x00  | 0x00  | 0x00  | 0x00  |
          +-------+-------+-------+-------+-------+-------+-------+-------+
            ^                       ^
            |                       +-- NUL 终止符 (0x00)：strlen / printf 读到此停止
            +-- 字符串首地址（索引 0）
```

由此立即可分清两个高频操作：`sizeof(first)` 返回**编译期**数组总容量（`8` 字节）；`strlen(first)` 在**运行期**从索引 `0` 向后逐字节扫描到第一个 `0x00` 为止，返回有效字符数（`3`，不含 `'\0'`）。如果因为越界写入不小心破坏了末尾的 `0x00`，`printf("%s")` 和 `strlen` 就不会在预期位置停下，而是继续沿着栈内存向高地址狂读，直到碰巧遇到下一个 `0x00` 或触发段错误（Segmentation Fault）——这也是 C 语言信息泄露漏洞的经典成因之一。

另外，理解 `strcmp(s1, s2)` 的底层机制也十分重要：它从索引 `0` 开始同时对比两个字符串的对应字节，遇到第一对不相等的字符（或同时遇到 `'\0'`）时停止，按**无符号字节的 ASCII 码大小**返回比较结果——相等返回 `0`，`s1` 较小返回负数（如 `'B'` 对应 `0x42`，`'C'` 对应 `0x43`，`0x42 - 0x43 = -1`），`s1` 较大返回正数。注意 ISO C 标准只保证符号（`< 0`、`== 0`、`> 0`），不要硬编码假设返回值一定是 `-1` 或 `1`。

### 1.1 标准 `<string.h>` 与 Windows/MinGW 扩展对照

原视频在 Windows + MinGW 环境下演示了一批字符串函数，其中部分属于微软历史扩展，**在 Linux GCC 下无法直接编译**。下表给出完整跨平台映射：

| 函数名 | 标准归属 | 功能与核心注意点 | Linux GCC 标准写法 |
| :--- | :--- | :--- | :--- |
| `strlen(s)` | ISO C | 返回不含 `'\0'` 的字符长度（类型 `size_t`） | `<string.h>` 直接使用 |
| `strcpy` / `strncpy` | ISO C | 拷贝字符串；优先用 `strncpy` 限制长度 | 拷贝后手动在末尾补 `'\0'` |
| `strcat` / `strncat` | ISO C | 追加拼接字符串；优先用 `strncat` 防越界 | `n` 设为剩余容量减 1 |
| `strcmp` / `strncmp` | ISO C | 按字节比对，**相等返回 `0`**，小于返回负数 | `<string.h>` 直接使用 |
| `strlwr` / `strupr` | Windows 扩展 | 原地转全小写 / 全大写 | 循环 + `<ctype.h>` 的 `tolower`/`toupper` |
| `strset` / `strnset` | Windows 扩展 | 用字符 `c` 覆写全部或前 `n` 字节 | 标准函数 `memset(s, c, n)` |
| `strrev` | Windows 扩展 | 原地反转字符串 | 首尾双下标循环交换（见练习 1） |
| `strcmpi` / `strnicmp` | Windows 扩展 | 忽略大小写比较字符串 | POSIX `<strings.h>` 的 `strcasecmp` |

> [!TIP]
> **逆向视角衔接（`strcmp == 0` 是 CrackMe 黄金特征）**：在 Ghidra/IDA 反编译结果中，见到 `if (strcmp(input, "secret") == 0)` 往往就是核心校验入口。熟悉上表后，你在分析 Windows PE（常见 `_stricmp`/`strlwr`）与 Linux ELF（常见 `strcmp`/`strncmp`/`strcasecmp`）时都能一眼识破其语义。

### 1.2 可编译实验：`string_demo.c`

```c
#include <stdio.h>   // printf
#include <string.h>  // strlen, strncpy, strncat, strcmp, strncmp, memset
#include <ctype.h>   // tolower（ISO C 标准大小写转换）

// 标准 C 小写转换函数（替代 Windows 非标准函数 strlwr）
void to_lowercase(char str[]) {
    for (size_t i = 0; str[i] != '\0'; i++) {              // 遇 '\0' 终止
        str[i] = (char)tolower((unsigned char)str[i]);     // 转 unsigned char 避开负值 UB
    }
}

int main(void) {
    char first[32] = "Bro";      // 预留 32 字节防拼接溢出
    char last[16]  = "Code";     // 编译器自动补结尾 '\0'
    char copy[32]  = {0};        // 全部清零

    // 1. strlen（%zu 对应 size_t）vs sizeof
    printf("1. strlen(first) = %zu, sizeof(first) = %zu\n", strlen(first), sizeof(first));

    // 2. strncpy 安全拷贝并手动补 '\0'
    strncpy(copy, first, sizeof(copy) - 1);
    copy[sizeof(copy) - 1] = '\0';
    printf("2. copy after strncpy = \"%s\"\n", copy);

    // 3. strncat 按剩余空间安全拼接
    strncat(copy, " ", sizeof(copy) - strlen(copy) - 1);
    strncat(copy, last, sizeof(copy) - strlen(copy) - 1);
    printf("3. copy after strncat = \"%s\"\n", copy);

    // 4. strcmp / strncmp 字典序比较（相等为 0）
    printf("4. strcmp(\"Bro\", \"Code\")   = %d\n", strcmp(first, last));
    printf("   strcmp(\"Bro\", \"Bro\")    = %d\n", strcmp(first, "Bro"));
    printf("   strncmp(\"Bro Code\", \"Bro\", 3) = %d\n", strncmp(copy, "Bro", 3));

    // 5. 跨平台转小写与 memset 批量覆写（替代 strlwr / strnset）
    to_lowercase(copy);
    printf("5. after to_lowercase = \"%s\"\n", copy);

    memset(copy, '*', 3);        // 前 3 字节覆写为 '*'
    printf("   after memset('*',3) = \"%s\"\n", copy);
    return 0;
}
```

编译与运行结果（Linux x86-64 GCC）：

```bash
gcc -std=c17 -Wall -Wextra string_demo.c -o string_demo
./string_demo
```

```text
1. strlen(first) = 3, sizeof(first) = 32
2. copy after strncpy = "Bro"
3. copy after strncat = "Bro Code"
4. strcmp("Bro", "Code")   = -1
   strcmp("Bro", "Bro")    = 0
   strncmp("Bro Code", "Bro", 3) = 0
5. after to_lowercase = "bro code"
   after memset('*',3) = "*** code"
```

> [!WARNING]
> **字符串两大高频雷区**：
> 1. **`strcmp` 返回 `0` 才是相等！** C 中 `0` 为假，写成 `if (strcmp(a, b))` 会导致逻辑完全反转，务必显式写作 `if (strcmp(a, b) == 0)`。
> 2. **溢出与缺 `'\0'` 隐患**：`strcpy`/`strcat` 不检查长度，极易触发栈缓冲区溢出；而当源串长度 $\ge n$ 时，`strncpy(dst, src, n)` **不会**补写 `'\0'`，必须像上面那样手动兜底赋值 `'\0'`。

---

## 二、计数型循环：`for` 循环的执行时序（01:51:00）

`for (初始化; 条件; 更新) { 循环体; }` 将控制要素集中在一行，CPU 的严格执行顺序为：
1. **初始化**（如 `int i = 0`）：仅首次进入时执行一次；
2. **检查条件**（如 `i < 10`）：为真进入循环体，为假立即退出；
3. **执行循环体**；
4. **执行更新**（如 `i++` 或 `i += 2`），然后跳回第 2 步。

### 可编译实验：`for_loop_demo.c`

```c
#include <stdio.h>   // printf
#include <string.h>  // strlen

int main(void) {
    // 1. 步长为 2 的递增循环
    printf("递增步长 2: ");
    for (int i = 1; i <= 10; i += 2) {
        printf("%d ", i);
    }
    printf("\n");

    // 2. 倒数递减循环
    printf("倒计时: ");
    for (int i = 5; i >= 1; i--) {
        printf("%d ", i);
    }
    printf("Go!\n");

    // 3. 逆向最常见模式：逐字节打印字符串的十六进制 ASCII 码
    const char word[] = "ELF";           // 内存字节: 0x45, 0x4C, 0x46, 0x00
    size_t len = strlen(word);           // 提前缓存长度，避免每轮重复扫描
    printf("逐字节查看 \"%s\":\n", word);
    for (size_t i = 0; i < len; i++) {
        printf("  word[%zu] = '%c' (0x%02X)\n", i, word[i], (unsigned char)word[i]);
    }
    return 0;
}
```

编译与运行结果：

```bash
gcc -std=c17 -Wall -Wextra for_loop_demo.c -o for_loop_demo
./for_loop_demo
```

```text
递增步长 2: 1 3 5 7 9 
倒计时: 5 4 3 2 1 Go!
逐字节查看 "ELF":
  word[0] = 'E' (0x45)
  word[1] = 'L' (0x4C)
  word[2] = 'F' (0x46)
```

把 `size_t len = strlen(word);` 提到循环外可以避免每轮重复遍历 `'\0'`（或者直接写 `word[i] != '\0'` 作为条件），这也是高质量 C 代码和逆向审计的常见习惯。

> [!TIP]
> **逆向视角衔接（为什么 Ghidra 常把 `for` 反编译成 `while` 或 `do-while`？）**：汇编里没有 `for` 指令，所有循环底层都是 `cmp` + 条件跳转 + 回跳 `jmp`。开启 `-O2` 优化后，GCC 还会做**循环反转（Loop Inversion）**——外层加一个前置 `if`，内层改写为底部判断的 `do-while` 以减少跳转开销。以后在反编译器中看到 `do { ... i++; } while (i < len);`，要立即联想到它源码里很可能原本就是一条标准 `for` 循环。

---

## 三、条件驱动循环：`while` 与 `do-while` 的区别（01:54:22 & 01:58:12）

事先不知道精确迭代次数、只依赖运行时条件结束循环时，选用 `while` 或 `do-while`。两者的控制流图（CFG）对比如下：

```mermaid
flowchart TD
    subgraph W["while 前测试循环 (可能执行 0 次)"]
        WStart["进入 while"] --> WCond{"条件成立?"}
        WCond -- "是 (True)" --> WBody["执行循环体"]
        WBody --> WCond
        WCond -- "否 (False)" --> WEnd["退出 while"]
    end

    subgraph D["do-while 后测试循环 (至少执行 1 次)"]
        DStart["进入 do-while"] --> DBody["先执行循环体"]
        DBody --> DCond{"条件成立?"}
        DCond -- "是 (True)" --> DBody
        DCond -- "否 (False)" --> DEnd["退出 do-while"]
    end
```

- **`while`（前测试）**：先判后跑，若初始条件为假则 **0 次执行**（适合校验初始为空的字符串、读取未知长度流）。
- **`do-while`（后测试）**：先跑后判，保证**至少执行 1 次**（适合交互式菜单或至少提示一次的输入重试）。

### 可编译实验：`while_dowhile_demo.c`

下面复现原视频的两个经典示例（`while` 强制非空姓名 + 去 `'\n'`，`do-while` 累加正整数），并补齐了边界防护：

```c
#include <stdio.h>   // printf, fgets, scanf
#include <string.h>  // strlen

int main(void) {
    char name[32] = "";   // 初始为空串，strlen(name) == 0

    // 示例 1：while 前测试循环，输入为空则反复提示
    while (strlen(name) == 0) {
        printf("请输入你的代号（不能为空）: ");
        if (fgets(name, sizeof(name), stdin) == NULL) {
            return 1;                                // 遇 EOF 安全退出
        }
        size_t len = strlen(name);
        if (len > 0 && name[len - 1] == '\n') {      // 安全剥离末尾换行符
            name[len - 1] = '\0';
        }
    }
    printf("欢迎进入实验环境，%s！\n\n", name);

    // 示例 2：do-while 后测试循环，至少读入一次整数
    int number = 0;
    int sum = 0;
    do {
        printf("请输入一个大于 0 的整数（输入 <= 0 结束累加）: ");
        if (scanf("%d", &number) != 1) {             // 防御非法非数字输入
            break;
        }
        if (number > 0) {
            sum += number;
        }
    } while (number > 0);                            // 注意末尾必须带分号 ';'

    printf("正整数累加结果 sum = %d\n", sum);
    return 0;
}
```

编译与运行示例（依次输入空行、`Alice`、`10`、`25`、`0`）：

```bash
gcc -std=c17 -Wall -Wextra while_dowhile_demo.c -o while_dowhile_demo
./while_dowhile_demo
```

```text
请输入你的代号（不能为空）: 
请输入你的代号（不能为空）: Alice
欢迎进入实验环境，Alice！

请输入一个大于 0 的整数（输入 <= 0 结束累加）: 10
请输入一个大于 0 的整数（输入 <= 0 结束累加）: 25
请输入一个大于 0 的整数（输入 <= 0 结束累加）: 0
正整数累加结果 sum = 35
```

> [!WARNING]
> **循环与输入三大坑点**：
> 1. **分号错位**：`do { ... } while (cond);` 末尾**必须加分号**；相反，`while (cond); { ... }` 多写分号会导致程序死卡在空语句中。
> 2. **无符号下溢**：直接写 `name[strlen(name) - 1] = '\0'` 时，若字符串长度为 `0`，无符号 `size_t` 会回绕成极大值并越界写崩程序，务必先判断 `len > 0`。
> 3. **死循环**：忘记更新条件变量或 `scanf` 读到字母未清理缓冲区都会导致死循环（终端中按 `Ctrl + C` 强停）。

---

## 四、嵌套循环（Nested Loops）与二维遍历（02:01:35）

**嵌套循环**指外层循环体内再放一个内层循环。外层每迭代 1 次，内层都会完整运行一整轮；若外层 $M$ 次、内层 $N$ 次，核心语句共执行 $M \times N$ 次。

### 可编译实验：`nested_loop_demo.c`

```c
#include <stdio.h>   // printf, scanf

int main(void) {
    int rows = 0;
    int cols = 0;
    char symbol = '#';

    printf("请输入行数 rows: ");
    if (scanf("%d", &rows) != 1) return 1;

    printf("请输入列数 cols: ");
    if (scanf("%d", &cols) != 1) return 1;

    // " %c" 前导空格用于自动吃掉上一次 scanf 留在缓冲区中的 '\n'
    printf("请输入填充字符 symbol: ");
    if (scanf(" %c", &symbol) != 1) return 1;

    printf("\n打印 %d x %d 字符矩阵:\n", rows, cols);
    for (int i = 0; i < rows; i++) {                 // 外层控制行
        for (int j = 0; j < cols; j++) {             // 内层控制列
            printf("%c ", symbol);
        }
        printf("\n");                                // 每行末尾换行
    }
    return 0;
}
```

编译与运行结果（输入 `3`、`5`、`*`）：

```bash
gcc -std=c17 -Wall -Wextra nested_loop_demo.c -o nested_loop_demo
./nested_loop_demo
```

```text
请输入行数 rows: 3
请输入列数 cols: 5
请输入填充字符 symbol: *

打印 3 x 5 字符矩阵:
* * * * * 
* * * * * 
* * * * * 
```

`scanf(" %c", &symbol)` 中的空格不可省略：前一次 `scanf("%d", &cols)` 不会消耗你按下的回车符 `'\n'`，若写成 `"%c"` 会直接把残留换行符当作填充字符读入。

观察上面 3 行 5 列的执行轨迹可以更直观地理解嵌套循环：当外层 `i = 0` 时，内层 `j` 会依次取遍 `0, 1, 2, 3, 4` 并打印 5 个 `*`，随后跳出内层执行 `printf("\n")` 换行；接着外层递增到 `i = 1`，内层 `j` 重新从 `0` 跑到 `4`；最后 `i = 2` 再完整执行一轮。这种“外层定行、内层扫列”的双重循环结构，正是下一课遍历二维数组以及后续实现冒泡排序、图像/矩阵处理与分组密码运算的核心骨架。

---

## 五、跳转控制：`break` 与 `continue` 的精确语义（02:06:53）

需要提前结束循环或跳过单轮迭代时，使用 `break` 与 `continue`。下图展示了它们在 `for` 循环中的精确跳转去向：

```mermaid
flowchart TD
    Init["1. 初始化循环变量 (仅执行一次)"] --> Cond{"2. 检查循环条件"}
    Cond -- "假 (False)" --> Exit["退出循环，继续后续语句"]
    Cond -- "真 (True)" --> Body["3. 执行循环体语句"]
    Body -- "触发 break" --> Exit
    Body -- "触发 continue" --> Update["4. 执行更新步进 (如 i++)"]
    Body -- "顺序执行完毕" --> Update
    Update --> Cond
```

务必牢记两条铁律：
1. **`for` 与 `while` 中 `continue` 的差别**：`for` 中 `continue` 会先去执行**更新步进（`i++`）**再判条件；而 `while` 中没有步进区，`continue` **直接跳回条件判断**，若把 `i++` 写在后面就会死循环！
2. **`break` 只跳一层**：在嵌套循环的内层触发 `break`，仅退出内层循环，外层照常继续。

### 可编译实验：`break_continue_demo.c`

```c
#include <stdio.h>   // printf, putchar

int main(void) {
    // 1. continue 跳过偶数
    printf("1~10 跳过偶数 (continue): ");
    for (int i = 1; i <= 10; i++) {
        if (i % 2 == 0) {
            continue;                // 直接跳至 i++
        }
        printf("%d ", i);
    }
    printf("\n");

    // 2. break 遇到 6 立即终止循环
    printf("1~10 遇到 6 停止 (break): ");
    for (int i = 1; i <= 10; i++) {
        if (i == 6) {
            break;                   // 立刻跳出循环
        }
        printf("%d ", i);
    }
    printf("\n");

    // 3. 协议/配置解析典型写法：跳过空格，遇到 '#' 注释提前停止
    const char line[] = "KEY = 42 # hidden comment";
    printf("清洗配置行: \"");
    for (size_t i = 0; line[i] != '\0'; i++) {
        if (line[i] == ' ') continue;
        if (line[i] == '#') break;
        putchar(line[i]);
    }
    printf("\"\n");
    return 0;
}
```

编译与运行结果：

```bash
gcc -std=c17 -Wall -Wextra break_continue_demo.c -o break_continue_demo
./break_continue_demo
```

```text
1~10 跳过偶数 (continue): 1 3 5 7 9 
1~10 遇到 6 停止 (break): 1 2 3 4 5 
清洗配置行: "KEY=42"
```

> [!TIP]
> **逆向视角衔接（多轮加密嵌套循环与早退 `break` 特征）**：逆向加密算法时，嵌套循环通常对应“外层轮数（Rounds）+ 内层逐字节异或/查表变换”；而在手写口令校验循环中，遇首字节不匹配立刻 `break` 置失败标志既是经典识别指纹，也是安全研究中**计时侧信道攻击（Timing Side-Channel）**的根源。

---

## 六、综合实战：串联字符串函数与循环实现简易口令校验器

下面把本课 6 个小节融合成一个完整的 3 次重试口令校验程序，并在编译后用 `strings` 初步体验逆向观察：

```c
#include <stdio.h>   // printf, fgets
#include <string.h>  // strlen, strcmp
#include <ctype.h>   // tolower

// 原地转小写，实现不区分大小写的跨平台校验
static void normalize_lower(char buf[]) {
    for (size_t i = 0; buf[i] != '\0'; i++) {
        buf[i] = (char)tolower((unsigned char)buf[i]);
    }
}

int main(void) {
    // static const 数组会落入 ELF 只读数据段 .rodata
    static const char secret[] = "rev_stage1_ok";
    char input[64] = {0};
    int attempts = 0;
    const int max_attempts = 3;
    int unlocked = 0;

    do {
        printf("[尝试 %d/%d] 请输入口令: ", attempts + 1, max_attempts);
        if (fgets(input, sizeof(input), stdin) == NULL) {
            break;                           // 遇 EOF 立即结束
        }

        size_t len = strlen(input);
        if (len > 0 && input[len - 1] == '\n') {
            input[len - 1] = '\0';           // 去除结尾换行符
            len--;
        }

        if (len == 0) {                      // 空输入不计次，直接重试
            printf("  -> 输入不能为空，请重新输入。\n");
            continue;
        }

        attempts++;
        normalize_lower(input);

        if (strcmp(input, secret) == 0) {    // 相等返回 0，验证成功早退
            unlocked = 1;
            break;
        } else {
            printf("  -> 口令错误！\n");
        }
    } while (attempts < max_attempts);

    if (unlocked) {
        printf("\n[+] Access Granted! 校验通过。\n");
    } else {
        printf("\n[-] Access Denied! 已达最大尝试次数。\n");
    }
    return 0;
}
```

编译运行（依次敲空回车、输错 `wrong_pass`、输入大写 `REV_STAGE1_OK`）并用 `strings` 查看二进制明文：

```bash
gcc -std=c17 -Wall -Wextra -O0 auth_loop_lab.c -o auth_loop_lab
./auth_loop_lab
```

```text
[尝试 1/3] 请输入口令: 
  -> 输入不能为空，请重新输入。
[尝试 1/3] 请输入口令: wrong_pass
  -> 口令错误！
[尝试 2/3] 请输入口令: REV_STAGE1_OK

[+] Access Granted! 校验通过。
```

```bash
strings ./auth_loop_lab | grep -E "rev_stage1_ok|Access"
```

```text
[+] Access Granted! 
[-] Access Denied! 
rev_stage1_ok
```

可以看到，使用 `static const char secret[]` 声明的明文口令被编译器直接存放在只读数据段 `.rodata` 中，逆向分析者无需运行程序，用 `strings` 一秒即可提取明文。作为对照，如果去掉 `static` 改为短小的局部栈数组，GCC 在 x86-64 下有时会把字符拆分成多条立即数赋值指令拼装在栈上（即逆向中常说的 **Stack String，栈字符串**），从而躲过简单的 `strings` 扫描。这也正是后面第 11 课引入 XOR 位运算加密、第 15 课构建反汇编过关实战的直接动机。

---

## 课后动手小练习

### 练习 1：手写跨平台 `my_strlen` 与 `my_strrev`

仅引入 `<stdio.h>`，用 `while` 实现 `my_strlen(const char s[])`，再用 `for` 实现原地反转函数 `my_strrev(char s[])`，把 `"Ghidra"` 翻转为 `"ardihG"`。

<details><summary>点击查看参考答案与解析</summary>

```c
#include <stdio.h>

size_t my_strlen(const char s[]) {
    size_t len = 0;
    while (s[len] != '\0') {                 // 逐字节扫描直至 '\0'
        len++;
    }
    return len;
}

void my_strrev(char s[]) {
    size_t len = my_strlen(s);
    for (size_t i = 0; i < len / 2; i++) {   // 仅遍历前一半，首尾对称交换
        char tmp = s[i];
        s[i] = s[len - 1 - i];
        s[len - 1 - i] = tmp;
    }
}

int main(void) {
    char msg[] = "Ghidra";
    printf("原字符串: %s (len = %zu)\n", msg, my_strlen(msg));
    my_strrev(msg);
    printf("反转之后: %s\n", msg);
    return 0;
}
```

输出：`原字符串: Ghidra (len = 6)` 与 `反转之后: ardihG`。注意循环条件必须是 `i < len / 2`，否则换两次会还原；且末尾 `'\0'` 位置不变。

</details>

---

### 练习 2：代码审计——修复死循环与 `strcmp` 逻辑反转

下面代码的意图是打印 `1 2 4 5` 并在 `cmd` 等于 `"exit"` 时输出提示，但包含两处经典 Bug。请定位并修复：

```c
#include <stdio.h>
#include <string.h>

int main(void) {
    int i = 1;
    while (i <= 5) {
        if (i == 3) {
            continue;
        }
        printf("%d ", i);
        i++;
    }

    char cmd[] = "exit";
    if (strcmp(cmd, "exit")) {
        printf("匹配成功：准备退出。\n");
    }
    return 0;
}
```

<details><summary>点击查看参考答案与解析</summary>

**问题定位**：
1. `i == 3` 触发 `continue` 后直接跳回 `while (i <= 5)`，跳过了后面的 `i++`，造成死循环。
2. `strcmp("exit", "exit")` 返回 `0`（假），原 `if` 条件在**不相等**时才会成立。

```c
#include <stdio.h>
#include <string.h>

int main(void) {
    // 修复 1：先递增再判断 continue（或改用 for 循环）
    int i = 0;
    while (i < 5) {
        i++;
        if (i == 3) {
            continue;
        }
        printf("%d ", i);
    }
    printf("\n");

    // 修复 2：显式判断 strcmp(...) == 0
    char cmd[] = "exit";
    if (strcmp(cmd, "exit") == 0) {
        printf("匹配成功：准备退出。\n");
    }
    return 0;
}
```

输出：`1 2 4 5 ` 与 `匹配成功：准备退出。`。

</details>

---

### 练习 3：嵌套循环与双层早退——危险字符黑名单扫描

编写嵌套 `for` 循环检查 `payload = "user_01;drop#table"` 是否包含危险字符 ``forbidden = ";|&$`"``：外层遇 `'#'` 停止扫描，内层命中黑名单即打印字符与索引，并**同时跳出内外两层循环**。

<details><summary>点击查看参考答案与解析</summary>

```c
#include <stdio.h>
#include <string.h>

int main(void) {
    const char payload[] = "user_01;drop#table";
    const char forbidden[] = ";|&$`";
    size_t p_len = strlen(payload);
    size_t f_len = strlen(forbidden);
    int found = 0;

    for (size_t i = 0; i < p_len; i++) {             // 外层遍历 payload
        if (payload[i] == '#') {
            break;                                   // 遇注释符提前结束
        }
        for (size_t j = 0; j < f_len; j++) {         // 内层比对黑名单
            if (payload[i] == forbidden[j]) {
                printf("发现危险字符 '%c'，位于索引 %zu\n", payload[i], i);
                found = 1;
                break;                               // 仅跳出内层循环
            }
        }
        if (found) {
            break;                                   // 借助标志位跳出外层循环
        }
    }

    if (!found) {
        printf("未发现危险字符。\n");
    }
    return 0;
}
```

输出：`发现危险字符 ';'，位于索引 7`。关键点在于内层 `break` 只结束 `j` 循环，需要配合标志位 `found` 再退出外层 `i` 循环。

</details>

<!-- NEXT_STEP_NAV_START -->
---

> ⬅️ 上一课：[函数、参数传递、返回值、三元运算符与函数原型](./05-functions-arguments-and-prototypes.md) ｜ 📖 [本课目录](./README.md) ｜ ➡️ 下一课：[一维数组、二维数组与字符串数组](./07-arrays-and-2d-arrays.md)
