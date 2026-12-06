# 第 10 课：伪随机数机制与控制台交互小程序（Random Numbers, Number Guessing Game & Quiz Game）

> 📍 **当前位置**：[首页](../../README.md) › [🧭 通关向导](../../LEARNING-PATH.md) › [阶段 1](../README.md) › [1.1 C 语言指针、堆内存与过关实战](./README.md) › 第 10 / 15 课

> | 项目 | 内容 |
> | :--- | :--- |
> | **所属阶段** | [阶段 1：C 语言基础（指针与内存）](../README.md) |
> | **所属课程** | [1.1 C 语言完整入门与过关实战 — Bro Code C Programming](./README.md)（第 10 / 15 课） |
> | **原视频 / 课程直达链接** | [YouTube 原视频直达（从 02:55:08 开始）](https://www.youtube.com/watch?v=87SH2Cn0s9A&t=10508s) |
> | **时长 / 章节范围** | `02:55:08–03:14:09`（约 19 分钟，覆盖伪随机数生成、猜数字游戏与控制台问答游戏三大主题） |
> | **前置知识** | 第 3 课（`scanf` 用户输入与缓冲区基础）、第 4 课（`if/else` 条件分支）、第 6 课（`for`/`do-while` 循环）、第 7 课（一维数组与二维字符数组） |
> | **资料溯源与严谨度标注** | 基于 Bro Code《C Programming Full Course for free》公开章节大纲与精确时间戳编写，忠实还原原课核心代码示例与教学脉络；所有 C 代码均在 Linux x86-64（GCC 13.3.0，`-std=c11 -Wall -Wextra -Werror`）下实测编译通过并附真实运行输出；逆向视角中的 PRNG 种子预测实验、跨平台算法对比与反编译伪代码分析均使用本地可复现教学示例编写，原视频逐帧演示请对照上方直达链接。 |

**本课涵盖的 Bro Code C 原视频精确时间戳小节列表**：
- `02:55:08` — `random numbers 🎲`（伪随机数机制：`srand()`、`time(0)`、`rand()` 与区间映射公式）
- `02:58:23` — `number guessing game 🔢`（猜数字交互小游戏：`do-while` 猜测循环、高低提示与尝试次数统计）
- `03:04:45` — `quiz game 💯`（控制台问答小游戏：二维字符数组存题库与选项、平行答案数组、`stdin` 换行符清理与 `toupper()` 大小写标准化）

---

## 本节学习目标

完成本课学习与上机复现后，你应当能够独立做到以下 4 点：

1. **吃透 C 语言伪随机数（PRNG）的本质与映射公式**：理解 `srand()`、`time(NULL)`、`rand()` 与 `RAND_MAX` 之间的配合关系，能熟练写出任意闭区间 `[MIN, MAX]` 的无越界映射公式 `(rand() % (MAX - MIN + 1)) + MIN`。
2. **驾驭 `do-while` 交互循环与安全输入清理**：独立实现具备非法输入容错能力的猜数字小游戏，并彻底解决 `scanf("%c")` 读取单个字符时被标准输入缓冲区残留换行符 `'\n'` 跳过的经典坑点。
3. **掌握二维字符数组步长索引与平行数组组织方式**：看懂并手写控制台问答游戏中的 `j = i * 4` 扁平化选项映射逻辑，能够把二维数组的逻辑下标换算为内存字节偏移。
4. **建立 PRNG 逆向分析直觉**：在 Ghidra/IDA 反编译结果中看到 `time(0)` 配合 `srand()` 和 `rand()` 时，能立刻识别出“可预测伪随机弱点”，并明白 Linux glibc 与 Windows MSVCRT 之间 `rand()` 算法差异带来的逆向复现注意点。

---

## 核心英文术语对照表

| 英文术语 | 中文含义 | 本课核心理解 |
| :--- | :--- | :--- |
| **PRNG (Pseudo-Random Number Generator)** | 伪随机数生成器 | 基于确定性数学递推公式生成“看起来随机”的数列，只要初始种子相同，输出序列 100% 相同 |
| **Seed** | 随机数种子 | 喂给 PRNG 内部状态的起始数值；C 语言中通过 `srand(unsigned int seed)` 设置 |
| **Unix Epoch Time** | Unix 时间戳 | 自 1970-01-01 00:00:00 UTC 起经过的秒数，由 `<time.h>` 的 `time(NULL)` 返回 |
| **`RAND_MAX`** | `rand()` 最大返回值宏 | `<stdlib.h>` 定义的上限常量；Windows MSVCRT 为 `32767`，Linux glibc 为 `2147483647` |
| **Modulo Operator (`%`)** | 取模（求余）运算符 | 将 `[0, RAND_MAX]` 的大范围伪随机数压缩到 `[0, N - 1]` 区间内 |
| **Modulo Bias** | 取模偏差 | 当 `RAND_MAX + 1` 不能被 `N` 整除时，直接 `rand() % N` 会使较小余数出现概率略高 |
| **CSPRNG** | 密码学安全伪随机数生成器 | 专为密钥、令牌、盐值设计的安全随机源（如 Linux `getrandom()` / `/dev/urandom`），不可预测 |
| **Game Loop** | 游戏主循环 | 持续接收用户输入、更新状态并反馈结果的控制循环，控制台小程序常用 `do-while` 实现 |
| **Parallel Arrays** | 平行数组 | 用多个独立数组通过相同下标 `i` 关联同一条记录的不同属性（如 `questions[i]` 与 `answers[i]`） |
| **Row Stride** | 行步长 | 二维数组相邻两行在内存起始地址上的字节跨度（如 `char options[][100]` 的行步长为 `100` 字节 / `0x64`） |
| **Input Buffer (`stdin`)** | 标准输入缓冲区 | 键盘输入敲下回车后暂存字符（含末尾 `'\n'`）的内存队列，`scanf` 从中按格式消费字节 |
| **Case Normalization** | 大小写标准化 | 使用 `<ctype.h>` 的 `toupper()` 或 `tolower()` 统一字符大小写，避免 `'a'` 与 `'A'` 比对失败 |

---

## 一、伪随机数机制：`srand()`、`time(NULL)` 与 `rand()`（02:55:08）

很多初学者第一次在 C 语言里调用 `rand()` 时，会惊讶地发现：**每次重新运行程序，生成的“随机数”竟然一模一样！** 这正是 C 标准库随机数的核心本质——它并不是真正的物理随机（True Randomness），而是**伪随机数（Pseudo-Random Numbers）**。

### 1.1 为什么说它是“伪”随机？

计算机本质上是严格确定性的状态机。如果没有外部物理噪声源（如热噪声、时钟抖动、硬件指令 `RDRAND`），纯数学代码无法凭空“掷骰子”。C 标准库 `<stdlib.h>` 中的 `rand()` 内部维护着一个隐藏的状态变量（State）：

1. 每次调用 `rand()`，它把当前内部状态代入一个固定的数学递推公式（例如经典的线性同余生成器 LCG 或 glibc 的加性反馈移位寄存器），算出一个新状态，并返回一个 `[0, RAND_MAX]` 范围内的非负整数。
2. 如果你从未调用 `srand()` 设置种子，C 标准明确规定**默认种子等于 `1`**。因此，每次启动程序都相当于从同一本“随机数词典”的第 1 页第 1 行开始往下念，结果自然丝毫不差！
3. 为了让每次运行程序时都翻到“不同的一页”，我们通常引入 `<time.h>`，用当前系统秒级 Unix 时间戳 `time(NULL)`（等价于 `time(0)`）作为种子传给 `srand((unsigned int)time(NULL))`。

下面用流程图直观展示一次从“系统时间”到“目标区间随机数”的完整数据流水线：

```mermaid
flowchart LR
    T["系统时钟 time(NULL)"] -->|"返回秒级 Unix 时间戳"| S["播种 srand(seed)"]
    S -->|"初始化内部隐藏状态"| ST["PRNG 内部状态机"]
    ST -->|"每次调用 rand() 递推更新"| R["原始伪随机数 0 ~ RAND_MAX"]
    R -->|"取模 % (MAX - MIN + 1)"| M["归零区间 0 ~ (MAX - MIN)"]
    M -->|"偏移 + MIN"| OUT["目标闭区间 MIN ~ MAX"]
```

### 1.2 从“骰子公式”到通用闭区间映射

在原视频 `02:55:08` 中，Bro Code 以 6 面骰子为例演示了区间映射：

- `rand() % 6` 的余数只会落在 `{0, 1, 2, 3, 4, 5}`；
- 整体加 `1`，即 `(rand() % 6) + 1`，结果就精确落在 `{1, 2, 3, 4, 5, 6}`。

推而广之，如果我们需要任意闭区间 `[MIN, MAX]`（包含两端点）的整数，区间内一共有 `MAX - MIN + 1` 个整数，因此**通用标准公式**是：

```c
int value = (rand() % (MAX - MIN + 1)) + MIN;
```

> [!WARNING]
> **常见坑点与避坑指南：伪随机数的三大高频翻车现场**
> 1. **绝对不要把 `srand(time(NULL))` 放进高速循环内部！** 因为 `time(NULL)` 的最小精度是 **1 秒**，而 CPU 1 秒能执行上亿次循环。如果在 `for` 循环里每次都重新调用 `srand(time(NULL))`，同一秒内成千上万次迭代会拿到同一个种子，结果 `rand()` 吐出来的数字全部一模一样！**铁律：整个程序启动时在 `main()` 开头只调用一次 `srand()`**。
> 2. **绝不可将 `rand()` 用于密码学与安全场景**：`rand()` 的状态空间极小且输出可逆推。真实安全开发必须使用操作系统提供的 CSPRNG（如 Linux 的 `getrandom()` / `/dev/urandom`，Windows 的 `BCryptGenRandom`）。
> 3. **警惕 `RAND_MAX` 平台差异与取模偏差（Modulo Bias）**：在 Windows（MinGW/MSVC 使用 MSVCRT）上，`RAND_MAX` 仅为 `32767`（`0x7FFF`），如果你试图用 `rand() % 100000` 生成 5 位随机数，结果永远不可能超过 `32767`！此外，当区间长度 `N` 不能整除 `RAND_MAX + 1` 时，`rand() % N` 对较小余数存在轻微概率倾斜（日常小游戏可忽略，但严格统计抽样需采用拒绝采样 Rejection Sampling）。

### 1.3 完整可复现代码示例：`pseudo_random_demo.c`

将下面的代码保存为 `pseudo_random_demo.c`。程序先打印当前平台的 `RAND_MAX`，再通过固定种子 `srand(42)` 亲眼验证伪随机数的“100% 可复现性”，最后用 `time(NULL)` 动态播种掷出三颗骰子：

```c
#include <stdio.h>
#include <stdlib.h> // 提供 rand()、srand() 和 RAND_MAX
#include <time.h>   // 提供 time()

int main(void) {
    // 1. 查看当前平台（Linux glibc）的 RAND_MAX 上限
    printf("当前平台的 RAND_MAX = %d (0x%X)\n\n", RAND_MAX, RAND_MAX);

    // 2. 演示伪随机的“确定性”：固定种子 srand(42) 每次生成的序列完全一致
    printf("=== 固定种子 srand(42) 连续生成 5 个 1~6 骰子点数 ===\n");
    srand(42);
    printf("第 1 轮: ");
    for (int i = 0; i < 5; i++) {
        printf("%d ", (rand() % 6) + 1);
    }
    printf("\n");

    // 重新播下同一个种子 42，序列将逐位复现
    srand(42);
    printf("第 2 轮: ");
    for (int i = 0; i < 5; i++) {
        printf("%d ", (rand() % 6) + 1);
    }
    printf("\n\n");

    // 3. 标准用法：以当前 Unix 时间戳（秒级）作为种子
    time_t now = time(NULL); // 等价于 time(0)
    srand((unsigned int)now);

    int dice1 = (rand() % 6) + 1;
    int dice2 = (rand() % 6) + 1;
    int dice3 = (rand() % 6) + 1;

    printf("=== 使用当前时间戳播种 srand(%u) ===\n", (unsigned int)now);
    printf("掷出三颗 6 面骰子: %d, %d, %d\n", dice1, dice2, dice3);

    return 0;
}
```

使用 GCC 编译并运行：

```bash
gcc -std=c11 -Wall -Wextra -Werror pseudo_random_demo.c -o pseudo_random_demo && ./pseudo_random_demo
```

实测运行输出（注：第 3 部分的时间戳与骰子结果会随你的运行时间而变，但第 2 部分的 `1 1 6 4 5` 在 Linux glibc 环境下永远完全一致）：

```text
当前平台的 RAND_MAX = 2147483647 (0x7FFFFFFF)

=== 固定种子 srand(42) 连续生成 5 个 1~6 骰子点数 ===
第 1 轮: 1 1 6 4 5 
第 2 轮: 1 1 6 4 5 

=== 使用当前时间戳播种 srand(1796481608) ===
掷出三颗 6 面骰子: 4, 6, 6
```

> [!TIP]
> **逆向视角衔接：为什么 `srand(time(0))` 在 CTF 与软件逆向中是“送分漏洞”？**
> 在 Ghidra 或 IDA 中反编译一个 CrackMe、简易勒索软件加密器或游戏抽奖模块时，如果你看到经典的调用链 `tVar1 = time((time_t *)0x0); srand((uint)tVar1); iVar2 = rand();`，立刻打起十二分精神！这意味着目标程序生成的“随机密钥 / 验证码 / 掩码字节”**毫无密码学安全性可言**：
> 1. 如果程序在启动瞬间生成密钥，分析者只需在自己本机记录启动时间（精确到秒，或前后枚举 ±60 秒，仅 121 个候选种子），就能在 1 毫秒内离线还原出与目标程序**完全一致的密钥流**！
> 2. 某些早期恶意软件甚至用 `srand(time(0))` 生成文件加密密钥，导致安全研究员直接读取被加密文件的“最后修改时间戳（mtime）”就免费解密了所有受害者文件。

---

## 二、实战项目 1：猜数字交互小游戏（Number Guessing Game，02:58:23）

理解了伪随机数之后，原视频在 `02:58:23` 将我们之前学过的变量、常量、`if / else if / else` 条件判断、`scanf` 输入以及 `do-while` 循环串联起来，编写了一个经典的控制台猜数字游戏。

### 2.1 避开原视频里一个隐藏的区间公式小坑

在很多入门教程（包括原视频 `02:58:23`）中，因为设定了 `MIN = 1, MAX = 100`，作者顺手写出了：

```c
answer = (rand() % MAX) + MIN; // 当 MIN = 1, MAX = 100 时恰好是 (0..99) + 1 = 1..100
```

这里必须提醒大家：**这种写法只在 `MIN == 1` 时碰巧成立！** 如果哪天你想把游戏难度改成猜 `50 ~ 100` 之间的数字（`MIN = 50, MAX = 100`）：
- 错误公式 `(rand() % 100) + 50` 算出的范围是 `(0..99) + 50 = 50..149`——直接越界超出 `MAX`！
- 正确公式 `(rand() % (MAX - MIN + 1)) + MIN` 算出的是 `(rand() % 51) + 50 = 50..100`——无论 `MIN` 和 `MAX` 怎么改，永远严丝合缝。

养成直接写通用公式的习惯，未来在看别人反编译出的范围校验代码时，你也能一眼识破类似的边界错误（Off-by-One / Range Bug）。

### 2.2 `do-while` 交互状态流图

为什么猜数字游戏优先选择 `do-while` 而不是 `while`？因为玩家**至少必须先猜一次**，才能把 `guess` 和 `answer` 做比较；用 `do-while` 无需在进入循环前刻意给 `guess` 赋一个“保证不等于 `answer` 的假初值”。此外，我们在原视频基础上增加了一层输入合法性检查（防止玩家手滑输入字母导致 `scanf("%d")` 失败并陷入无限死循环）：

```mermaid
flowchart TD
    START["程序启动: srand(time(NULL)) 生成 answer"] --> PROMPT["打印提示并读取用户输入 scanf"]
    PROMPT --> VALID{"scanf 返回 1 且在 MIN~MAX 范围内?"}
    VALID -->|"否: 非数字或越界"| CLEAN["清空本行残留输入缓冲区"]
    CLEAN --> PROMPT
    VALID -->|"是: 有效猜测"| INC["guesses++ 计数加 1"]
    INC --> CMP{"比较 guess 与 answer"}
    CMP -->|"guess 大于 answer"| HIGH["打印 Too high 猜大了"]
    CMP -->|"guess 小于 answer"| LOW["打印 Too low 猜小了"]
    CMP -->|"guess 等于 answer"| WIN["打印 CORRECT 猜对了"]
    HIGH --> PROMPT
    LOW --> PROMPT
    WIN --> SUMMARY["输出正确答案与总猜测次数并结束"]
```

### 2.3 完整可复现代码示例：`number_guessing_game.c`

将下面的代码保存为 `number_guessing_game.c`：

```c
#include <stdio.h>
#include <stdlib.h>
#include <time.h>

// 辅助函数：清空当前行残留的无效输入，防止 scanf 陷入死循环
static void clearInputBuffer(void) {
    int ch;
    while ((ch = getchar()) != '\n' && ch != EOF) {
        // 丢弃本行剩余字符
    }
}

int main(void) {
    const int MIN = 1;
    const int MAX = 100;
    int guess = 0;
    int guesses = 0;
    int answer = 0;

    // 1. 使用当前时间作为伪随机数种子（整个程序只需播种一次）
    srand((unsigned int)time(NULL));

    // 2. 通用区间映射公式：确保结果严格落在 [MIN, MAX] 闭区间内
    answer = (rand() % (MAX - MIN + 1)) + MIN;

    printf("=====================================\n");
    printf("  欢迎来到猜数字小游戏 (%d ~ %d)\n", MIN, MAX);
    printf("=====================================\n");

    // 3. 使用 do-while 循环：保证至少让玩家猜一次
    do {
        printf("请输入你的猜测 (%d-%d): ", MIN, MAX);

        // 检查 scanf 返回值：成功读入 1 个整数才算有效输入
        if (scanf("%d", &guess) != 1) {
            printf("[提示] 输入无效，请输入纯数字！\n");
            clearInputBuffer();
            continue;
        }
        clearInputBuffer(); // 清理数字后的换行符或多余字符

        if (guess < MIN || guess > MAX) {
            printf("[提示] 超出范围，请输入 %d 到 %d 之间的整数！\n", MIN, MAX);
            continue;
        }

        guesses++; // 仅统计合法猜测次数

        if (guess > answer) {
            printf("-> 猜大了 (Too high)！再试一次。\n");
        } else if (guess < answer) {
            printf("-> 猜小了 (Too low)！再试一次。\n");
        } else {
            printf("\n恭喜你，猜对了 (CORRECT)！\n");
        }
    } while (guess != answer);

    printf("*************************************\n");
    printf("正确答案 (answer) : %d\n", answer);
    printf("总猜测次数 (guesses): %d\n", guesses);
    printf("*************************************\n");

    return 0;
}
```

使用 GCC 编译并运行：

```bash
gcc -std=c11 -Wall -Wextra -Werror number_guessing_game.c -o number_guessing_game && ./number_guessing_game
```

一次真实的交互运行实测输出（故意先输入非数字 `hello` 测试容错，再用二分法 7 步猜中）：

```text
=====================================
  欢迎来到猜数字小游戏 (1 ~ 100)
=====================================
请输入你的猜测 (1-100): hello
[提示] 输入无效，请输入纯数字！
请输入你的猜测 (1-100): 50
-> 猜小了 (Too low)！再试一次。
请输入你的猜测 (1-100): 75
-> 猜大了 (Too high)！再试一次。
请输入你的猜测 (1-100): 62
-> 猜大了 (Too high)！再试一次。
请输入你的猜测 (1-100): 56
-> 猜小了 (Too low)！再试一次。
请输入你的猜测 (1-100): 59
-> 猜小了 (Too low)！再试一次。
请输入你的猜测 (1-100): 60
-> 猜小了 (Too low)！再试一次。
请输入你的猜测 (1-100): 61

恭喜你，猜对了 (CORRECT)！
*************************************
正确答案 (answer) : 61
总猜测次数 (guesses): 7
*************************************
```

> [!TIP]
> **逆向视角衔接：交互式猜数字游戏与“CrackMe 密码校验程序”同源同构**
> 从控制流图（CFG）的角度看，这个猜数字程序和你在阶段 3、阶段 4 会逆向的绝大多数 CrackMe 几乎一模一样：
> - **目标值存放在栈上**：局部变量 `answer` 在 `rand()` 返回并完成取模加偏移后，才会被写入 `main` 函数的栈帧中（比如 `[rbp - 0x10]`）。在 GDB 或 x64dbg 动态调试时，如果在 `rand()` 返回处下断点，读取返回值寄存器 `EAX` 拿到的是尚未取模和加偏移的原始伪随机数，需按 `(EAX % (MAX - MIN + 1)) + MIN` 换算才能得到答案；或者单步执行完取模、加偏移并写入栈槽的指令后，再直接查看 `[rbp - 0x10]`，甚至不用猜一次就能读出最终 `answer`！
> - **三分支跳转指纹**：`if (guess > answer)` / `else if (guess < answer)` / `else` 编译成 x86-64 汇编后，对应一条 `cmp` 指令紧跟 `jg`（大于跳转）与 `jl`（小于跳转）；而在循环末尾的 `while (guess != answer)` 对应一条向低地址回跳的 `jne` 指令。认出这种“先执行、末尾回跳”的结构，就能一眼判断源码用的是 `do-while` 循环！

---

## 三、实战项目 2：控制台问答小游戏（Quiz Game，03:04:45）

原视频的最后一个实战项目（`03:04:45`）是一个经典的控制台选择题问答程序。它虽然只有 60 余行代码，却一次性融合了 **二维字符数组、平行数组设计、步长嵌套索引、`stdin` 缓冲区清理、`<ctype.h>` 字符标准化**五大高频 C 语言工程技巧。

### 3.1 数据组织结构与内存步长映射图解

原视频没有使用结构体，而是采用了非常典型的**平行数组（Parallel Arrays）**风格来组织题库：

1. `char questions[][100]`：保存 3 道题干，每行固定占 `100` 字节（`0x64`），总计 `3 × 100 = 300` 字节。
2. `char options[][100]`：保存全部 `3 × 4 = 12` 个选项，按顺序平铺成 12 行，每行固定占 `100` 字节，总计 `12 × 100 = 1200` 字节。
3. `char answers[3]`：保存 3 道题对应的标准答案字符 `{'B', 'A', 'B'}`，占 `3` 字节。

那么，外层循环遍历到第 `i` 道题（`i = 0, 1, 2`）时，如何从平铺的 12 行 `options` 中精准取出属于第 `i` 题的那 4 个选项呢？答案就是**线性步长公式**：

- 第 `0` 题（`i = 0`）：选项下标从 `0 * 4 = 0` 到 `0 * 4 + 3 = 3`（即 `0, 1, 2, 3`）
- 第 `1` 题（`i = 1`）：选项下标从 `1 * 4 = 4` 到 `1 * 4 + 3 = 7`（即 `4, 5, 6, 7`）
- 第 `2` 题（`i = 2`）：选项下标从 `2 * 4 = 8` 到 `2 * 4 + 3 = 11`（即 `8, 9, 10, 11`）

写成内层 `for` 循环就是：`for (int j = (i * 4); j < (i * 4) + 4; j++)`。下面这张 ASCII 内存与索引对齐图，清晰揭示了这三张表在逻辑和字节偏移上的对应关系：

```text
[1] questions[3][100] (每行步长 = 100 字节 / 0x64)
+---------+------------------------------------------------------+-----------+
| 下标 i  | 相对起始字节偏移                                     | 行内容    |
+---------+------------------------------------------------------+-----------+
| i = 0   | +0x000 (+0)                                          | "1. C..." |
| i = 1   | +0x064 (+100)                                        | "2. C..." |
| i = 2   | +0x0C8 (+200)                                        | "3. C..." |
+---------+------------------------------------------------------+-----------+
     |
     +---> 映射到 options[12][100] 的区间 [i * 4, i * 4 + 3]
     |
[2] options[12][100] (每行步长 = 100 字节 / 0x64，共 1200 字节)
+---------+----------------+-------------------------------------+-----------+
| 下标 j  | 相对起始偏移   | 所属题目分组                        | 选项文本  |
+---------+----------------+-------------------------------------+-----------+
| j = 0   | +0x000 (+0)    | <-- i = 0, j = 0*4 + 0              | "A. 1969" |
| j = 1   | +0x064 (+100)  |     i = 0, j = 0*4 + 1              | "B. 1972" |
| j = 2   | +0x0C8 (+200)  |     i = 0, j = 0*4 + 2              | "C. 1975" |
| j = 3   | +0x12C (+300)  |     i = 0, j = 0*4 + 3              | "D. 1999" |
+---------+----------------+-------------------------------------+-----------+
| j = 4   | +0x190 (+400)  | <-- i = 1, j = 1*4 + 0              | "A. Denn."|
| j = 5   | +0x1F4 (+500)  |     i = 1, j = 1*4 + 1              | "B. Niko."|
| j = 6   | +0x258 (+600)  |     i = 1, j = 1*4 + 2              | "C. John."|
| j = 7   | +0x2BC (+700)  |     i = 1, j = 1*4 + 3              | "D. Doc.."|
+---------+----------------+-------------------------------------+-----------+
| j = 8   | +0x320 (+800)  | <-- i = 2, j = 2*4 + 0              | "A. ObjC" |
| j = 9   | +0x384 (+900)  |     i = 2, j = 2*4 + 1              | "B. B"    |
| j = 10  | +0x3E8 (+1000) |     i = 2, j = 2*4 + 2              | "C. C++"  |
| j = 11  | +0x44C (+1100) |     i = 2, j = 2*4 + 3              | "D. C#"   |
+---------+----------------+-------------------------------------+-----------+

[3] answers[3] (每元素 1 字节，与 questions 下标 i 平行对应)
偏移:   +0x00   +0x01   +0x02
内容:   [ 'B' ] [ 'A' ] [ 'B' ]
ASCII:   0x42    0x41    0x42
```

### 3.2 完整可复现代码示例：`quiz_game.c`

将下面的代码保存为 `quiz_game.c`，它完整还原了原视频 `03:04:45` 的三道 C 语言历史题目，并在输入读取与 `toupper()` 类型安全上做了工业级加固：

```c
#include <stdio.h>
#include <ctype.h> // 提供 toupper() 函数

// 清空标准输入流当前行剩余字符（包括末尾的 '\n'）
static void clearInputBuffer(void) {
    int ch;
    while ((ch = getchar()) != '\n' && ch != EOF) {
    }
}

int main(void) {
    // 1. 题库表：每题占一行，最多容纳 99 个字符 + 1 个 '\0'
    char questions[][100] = {
        "1. C 语言诞生于哪一年 (What year did the C language debut)?",
        "2. C 语言的主要设计者是谁 (Who is credited with creating C)?",
        "3. C 语言的前身是哪门语言 (What is the predecessor of C)?"
    };

    // 2. 选项表：共 3 题 × 4 选项 = 12 行，按顺序平铺存放
    char options[][100] = {
        "A. 1969", "B. 1972", "C. 1975", "D. 1999",
        "A. Dennis Ritchie", "B. Nikola Tesla", "C. John Carmack", "D. Doc Brown",
        "A. Objective-C", "B. B", "C. C++", "D. C#"
    };

    // 3. 标准答案平行数组：与 questions 下标一一对应
    char answers[3] = {'B', 'A', 'B'};

    // 编译期自动计算题目总数：总字节数 / 单行字节数
    int numberOfQuestions = (int)(sizeof(questions) / sizeof(questions[0]));

    char guess = '\0';
    int score = 0;

    printf("==================================================\n");
    printf("             C 语言知识问答挑战 (QUIZ GAME)       \n");
    printf("==================================================\n");

    // 外层循环：遍历每一道题
    for (int i = 0; i < numberOfQuestions; i++) {
        printf("\n--------------------------------------------------\n");
        printf("%s\n", questions[i]);
        printf("--------------------------------------------------\n");

        // 内层循环：第 i 题对应的 4 个选项位于 [i * 4, i * 4 + 3]
        for (int j = (i * 4); j < (i * 4) + 4; j++) {
            printf("  %s\n", options[j]);
        }

        printf("你的答案 (A/B/C/D): ");
        // 格式串前导空格 " %c" 自动跳过残留空白字符（空格、制表符、换行符）
        if (scanf(" %c", &guess) != 1) {
            printf("输入流异常结束，提前退出。\n");
            break;
        }
        // 清空该行多余字符（例如用户误输 "abc" 时避免影响下一题）
        clearInputBuffer();

        // 统一转为大写字母；强转为 (unsigned char) 避免 C11 未定义行为
        guess = (char)toupper((unsigned char)guess);

        if (guess == answers[i]) {
            printf("-> 回答正确 (CORRECT)！\n");
            score++;
        } else {
            printf("-> 回答错误 (WRONG)！正确答案是 %c。\n", answers[i]);
        }
    }

    printf("\n==================================================\n");
    printf("最终得分 (FINAL SCORE): %d / %d (正确率: %.1f%%)\n",
           score, numberOfQuestions, ((double)score / numberOfQuestions) * 100.0);
    printf("==================================================\n");

    return 0;
}
```

使用 GCC 编译并运行：

```bash
gcc -std=c11 -Wall -Wextra -Werror quiz_game.c -o quiz_game && ./quiz_game
```

实测交互运行输出（依次输入小写 `b`、`a`、`c` 验证 `toupper()` 自动转大写与错误反馈）：

```text
==================================================
             C 语言知识问答挑战 (QUIZ GAME)       
==================================================

--------------------------------------------------
1. C 语言诞生于哪一年 (What year did the C language debut)?
--------------------------------------------------
  A. 1969
  B. 1972
  C. 1975
  D. 1999
你的答案 (A/B/C/D): b
-> 回答正确 (CORRECT)！

--------------------------------------------------
2. C 语言的主要设计者是谁 (Who is credited with creating C)?
--------------------------------------------------
  A. Dennis Ritchie
  B. Nikola Tesla
  C. John Carmack
  D. Doc Brown
你的答案 (A/B/C/D): a
-> 回答正确 (CORRECT)！

--------------------------------------------------
3. C 语言的前身是哪门语言 (What is the predecessor of C)?
--------------------------------------------------
  A. Objective-C
  B. B
  C. C++
  D. C#
你的答案 (A/B/C/D): c
-> 回答错误 (WRONG)！正确答案是 B。

==================================================
最终得分 (FINAL SCORE): 2 / 3 (正确率: 66.7%)
==================================================
```

> [!WARNING]
> **常见坑点与避坑指南：`stdin` 换行符残留与 `toupper()` 的隐蔽陷阱**
> 1. **为什么循环里写 `scanf("%c", &guess)` 会直接跳过第二题？**
>    当你回答第 1 题敲下 `B` 再按回车时，进入 `stdin` 缓冲区的是**两个字节**：`'B'`（`0x42`）和 `'\n'`（`0x0A`）。不带前导空格的 `scanf("%c", &guess)` 只会拿走 `'B'`，把 `'\n'` 留在缓冲区里；到了第 2 题，`scanf("%c", &guess)` 看到缓冲区里已经有现成的 `'\n'`，立刻读走并判定你答错了，压根不等待你敲键盘！
> 2. **为什么我们改用 `" %c"` + `clearInputBuffer()` 而不是原视频的双 `scanf("%c")`？**
>    原视频里写了一条 `scanf("%c", &guess);` 后紧跟 `scanf("%c");`（甚至省略了第二个参数，这在 C11 严格模式下属于未定义行为且会触发 `-Wformat` 编译报错！）来吞掉单个 `'\n'`。即使补上 dummy 变量，如果用户手抖输入了 `"ab"` 再回车，单次吞字符依然会把 `'b'` 漏到下一题。而 **`scanf(" %c", &guess)` 跳过前导空白 + `clearInputBuffer()` 冲刷整行剩余字符**，无论用户敲多少多余空格或字母，下一题都绝对干净！
> 3. **为什么 `toupper()` 建议强转 `(unsigned char)`？**
>    根据 C11 标准，`<ctype.h>` 系列函数（`toupper`、`tolower`、`isdigit` 等）要求实参的值要么是 `EOF`，要么能表示为 `unsigned char`（即 `0 ~ 255`）。在 x86-64 Linux 上，`char` 默认是有符号的（`-128 ~ 127`）；如果用户误输入了一个多字节 UTF-8 中文字符，其字节值最高位为 1，作为有符号 `char` 会变成负数，直接传给 `toupper(guess)` 属于**未定义行为（UB）**。加上 `(unsigned char)` 强转后即可彻底杜绝风险。

---

## 四、逆向视角进阶：时间戳种子预测、跨平台差异与静态表识别

学完本课的三个 C 语言模块后，让我们切换回“逆向工程师”的视角，提前演练两个在未来阶段 3（Ghidra 静态分析）与阶段 4（动态调试与脱壳）中极其常见的真实场景。

### 4.1 本地可复现实验：预测 `srand(time(NULL))` 口令 & 对比 glibc/MSVCRT 差异

很多逆向新手在 Linux 上分析一个 Windows 编译的 CrackMe 时，常常疑惑：“我明明在 Ghidra 里看清楚它是 `srand(12345)`，为什么我在自己 Ubuntu 上写 C 程序调用 `srand(12345); rand();` 算出来的随机数完全对不上？”

原因在于：**C 语言标准只规定了 `rand()` 和 `srand()` 的函数接口，并没有规定底层必须使用哪一套具体算法！**
- **Linux（glibc）** 默认采用 31 阶非线性加性反馈生成算法（`RAND_MAX = 2147483647`）；
- **Windows（MSVCRT / MSVC 运行库）** 采用经典的 32 位线性同余生成器（LCG）：

```c
state = state * 214013U + 2531011U;
return (state >> 16) & 0x7FFF; // 范围 0 ~ 32767
```

下面的教学实验程序 `prng_predict_demo.c` 同时演示两件事：
1. **场景 A**：模拟目标程序在特定时间戳 `1700000000` 生成 6 位动态口令，证明只要知道时间戳且使用同一运行库，即可 100% 精准复现；
2. **场景 B**：输入完全相同的种子 `12345`，并排对比 Linux glibc `rand()` 与 Windows MSVCRT LCG 算法的前 4 个输出值。

```c
#include <stdio.h>
#include <stdlib.h>
#include <stdint.h>
#include <time.h>

// 模拟 Windows MSVCRT 标准的 rand() 线性同余实现（供跨平台逆向对比）
static uint32_t msvcrt_state = 1;

static void msvcrt_srand(uint32_t seed) {
    msvcrt_state = seed;
}

static int msvcrt_rand(void) {
    msvcrt_state = msvcrt_state * 214013U + 2531011U;
    return (int)((msvcrt_state >> 16) & 0x7FFFU); // 范围 0..32767
}

int main(void) {
    // 场景 A：假设某 CrackMe 在特定时间戳调用 srand(time(NULL)) 生成 6 位动态口令
    unsigned int capturedTimestamp = 1700000000U; // 2023-11-14 22:13:20 UTC

    // “目标程序”生成动态口令
    srand(capturedTimestamp);
    int targetPin = (rand() % 900000) + 100000; // 生成 100000 ~ 999999

    // “逆向分析者”使用相同时间戳 + 相同运行库(glibc) 复现
    srand(capturedTimestamp);
    int predictedPin = (rand() % 900000) + 100000;

    printf("=== [场景 A] 同平台时间戳种子预测实验 (seed = %u) ===\n", capturedTimestamp);
    printf("目标程序生成的动态口令: %d\n", targetPin);
    printf("逆向脚本预测的动态口令: %d\n", predictedPin);
    printf("命中状态: %s\n\n", (targetPin == predictedPin) ? "100% 精准命中！" : "未命中");

    // 场景 B：同一份种子在 Linux glibc vs Windows MSVCRT 下的输出差异
    printf("=== [场景 B] 同一种子 (seed = 12345) 的跨平台输出差异 ===\n");
    srand(12345U);
    printf("Linux glibc  rand() 前 4 个值: ");
    for (int i = 0; i < 4; i++) {
        printf("%d ", rand());
    }
    printf("\n");

    msvcrt_srand(12345U);
    printf("Win MSVCRT   rand() 前 4 个值: ");
    for (int i = 0; i < 4; i++) {
        printf("%d ", msvcrt_rand());
    }
    printf("\n");

    return 0;
}
```

编译运行与实测输出：

```bash
gcc -std=c11 -Wall -Wextra -Werror prng_predict_demo.c -o prng_predict_demo && ./prng_predict_demo
```

```text
=== [场景 A] 同平台时间戳种子预测实验 (seed = 1700000000) ===
目标程序生成的动态口令: 691303
逆向脚本预测的动态口令: 691303
命中状态: 100% 精准命中！

=== [场景 B] 同一种子 (seed = 12345) 的跨平台输出差异 ===
Linux glibc  rand() 前 4 个值: 383100999 858300821 357768173 455528251 
Win MSVCRT   rand() 前 4 个值: 7584 19164 25795 22125 
```

### 4.2 读懂反编译中的“二维定长字符表”与 `.rodata` 静态提取

当你把本课的 `quiz_game.c` 编译后丢进 Ghidra 反编译，因为源码变量名在剥离符号（Strip）后会消失，原本的 `options[j]` 在伪代码里通常会现出底层的字节偏移原形：

```c
// Ghidra 风格反编译伪代码片段（等价教学还原）
for (iVar1 = 0; iVar1 < 3; iVar1 = iVar1 + 1) {
    puts(local_questions + (long)iVar1 * 0x64);
    for (iVar2 = iVar1 * 4; iVar2 < iVar1 * 4 + 4; iVar2 = iVar2 + 1) {
        printf("  %s\n", local_options + (long)iVar2 * 0x64);
    }
    __isoc99_scanf(" %c", &local_guess);
    iVar3 = toupper((int)(byte)local_guess);
    if ((char)iVar3 == local_answers[iVar1]) {
        score = score + 1;
    }
}
```

留意这几个关键反编译线索：
- **`* 0x64`**：十六进制 `0x64` 就是十进制 `100`！它直接暴露了二维字符数组的列宽是 `char [...][100]`。
- **`iVar1 * 4` 与 `iVar1 * 4 + 4`**：一眼就能还原出外层每条记录对应内层 4 个连续槽位。
- **`__isoc99_scanf`**：Linux glibc 在 C99/C11 模式下会把 `scanf` 映射为符号 `__isoc99_scanf`，在反编译器里见到它不必陌生，它就是 `scanf`。
- **`strings` 直接暴露静态字符串表**：对刚刚编译出的本地 `quiz_game` 可执行文件运行 `strings quiz_game | grep -E "1972|Dennis Ritchie|Objective-C"`，无需运行程序就能直接从 `.rodata` 只读数据段读出全部明文题库与选项：

```bash
strings quiz_game | grep -E "1972|Dennis Ritchie|Objective-C|QUIZ GAME"
```

实测输出：

```text
 (QUIZ GAME)       
B. 1972
A. Dennis Ritchie
A. Objective-C
```

> [!TIP]
> **逆向视角衔接：跨平台复现 PRNG 与只读表（`.rodata`）静态分析**
> 1. **写逆向解密脚本前先确认目标运行库**：看到程序导入了 `msvcrt.dll!rand` 或 `ucrtbase.dll!rand` 时，即便你在 Linux 上用 Python/C 写解密脚本，也必须手写上面展示的 2 行 MSVCRT LCG 公式（`214013` 与 `2531011` 这两个常数也是逆向识别 Windows LCG 的“魔数指纹”！），而不要直接调本机 glibc 的 `rand()`。
> 2. **静态明文表的局限性**：像 `quiz_game.c` 这样把题目、选项、答案直接明文写在数组里的程序，编译器会把字符串原封不动放进 ELF 的 `.rodata` 段（每行末尾以 `0x00` 补齐到 100 字节），分析者用 `strings` 或十六进制编辑器几秒就能看完整个题库。下一课（第 11 课：位运算 XOR）开始，我们将看到真实程序是如何用异或加密隐藏这些明文数据的！

---

## 课后动手小练习

### 练习 1：修复区间映射 Bug 并做 10,000 次分布验证

**题目要求**：
编写一个独立的 C 程序 `ex1_range_sim.c`，要求：
1. 设定 `MIN = 50`、`MAX = 55`；
2. 固定种子 `srand(2026U)`，使用**正确的通用闭区间公式**连续生成 `10000` 个随机数；
3. 使用一个长度为 `6` 的计数数组 `counts[6]`，统计 `50, 51, 52, 53, 54, 55` 各自出现的次数与百分比，同时统计是否发生任何越界（`< 50` 或 `> 55`）。
4. 思考：如果把公式错写成 `(rand() % MAX) + MIN`，程序会产生什么范围内的错误数值？

<details>
<summary>点击查看参考答案与解析</summary>

完整可编译参考代码（`ex1_range_sim.c`）：

```c
#include <stdio.h>
#include <stdlib.h>

int main(void) {
    const int MIN = 50;
    const int MAX = 55;
    const int RANGE = MAX - MIN + 1; // 共 6 个整数：50, 51, 52, 53, 54, 55
    const int TRIALS = 10000;

    int counts[6] = {0}; // 分别统计 50..55 出现的次数
    int outOfBounds = 0;

    // 使用固定种子 2026 便于复现与核对统计结果
    srand(2026U);

    for (int i = 0; i < TRIALS; i++) {
        // 正确公式：(rand() % (MAX - MIN + 1)) + MIN
        int val = (rand() % RANGE) + MIN;

        if (val < MIN || val > MAX) {
            outOfBounds++;
        } else {
            counts[val - MIN]++;
        }
    }

    printf("测试范围 [%d, %d]，总抽样次数: %d，越界次数: %d\n",
           MIN, MAX, TRIALS, outOfBounds);
    for (int i = 0; i < RANGE; i++) {
        printf("  数值 %d : 出现 %4d 次 (占比 %.2f%%)\n",
               MIN + i, counts[i], ((double)counts[i] / TRIALS) * 100.0);
    }

    return 0;
}
```

编译运行与实测输出：

```bash
gcc -std=c11 -Wall -Wextra -Werror ex1_range_sim.c -o ex1_range_sim && ./ex1_range_sim
```

```text
测试范围 [50, 55]，总抽样次数: 10000，越界次数: 0
  数值 50 : 出现 1686 次 (占比 16.86%)
  数值 51 : 出现 1680 次 (占比 16.80%)
  数值 52 : 出现 1674 次 (占比 16.74%)
  数值 53 : 出现 1687 次 (占比 16.87%)
  数值 54 : 出现 1653 次 (占比 16.53%)
  数值 55 : 出现 1620 次 (占比 16.20%)
```

**解析**：
- 理论上 6 个数字均匀分布时每个占比约 `100% / 6 ≈ 16.67%`，实测 10,000 次全部落在 `[16.20%, 16.87%]` 附近且越界次数为 `0`。
- 如果错写成 `(rand() % MAX) + MIN` 即 `(rand() % 55) + 50`，余数范围是 `0 ~ 54`，加上 `50` 后结果会落在 **`50 ~ 104`**，绝大部分结果都严重超出上限 `55`，若直接用 `counts[val - MIN]++` 且不做边界检查，还会立刻触发**栈缓冲区越界写入漏洞**！

</details>

---

### 练习 2：联动第 9 课——用结构体数组重构问答小游戏

**题目要求**：
本课的 `quiz_game.c` 使用了三个独立的平行数组（`questions`、`options`、`answers`），增删题目时必须同时小心维护三处位置，而且还要手动计算 `i * 4`。请你结合第 9 课学过的 `typedef struct` 知识：
1. 定义一个 `QuizItem` 结构体，把 `question[100]`、`options[4][100]`、`answer` 打包到同一个结构体里；
2. 用 `QuizItem quiz[]` 结构体数组重写 3 道与本课相关的问答题目并计算总分；
3. 在程序末尾打印 `sizeof(QuizItem)`，并思考为什么这个结构体的大小恰好等于三个成员大小之和（没有字节对齐填充）。

<details>
<summary>点击查看参考答案与解析</summary>

完整可编译参考代码（`ex2_struct_quiz.c`）：

```c
#include <stdio.h>
#include <ctype.h>

#define MAX_TEXT 100
#define OPTION_COUNT 4

// 使用第 9 课学过的 typedef + struct，将单道题目的全部属性打包在一起
typedef struct {
    char question[MAX_TEXT];
    char options[OPTION_COUNT][MAX_TEXT];
    char answer;
} QuizItem;

static void clearInputBuffer(void) {
    int ch;
    while ((ch = getchar()) != '\n' && ch != EOF) {
    }
}

int main(void) {
    // 结构体数组（Array of Structs）：新增或删除题目时无需手动对齐三个独立数组
    QuizItem quiz[] = {
        {
            "1. 在 Linux x86-64 (glibc) 下，RAND_MAX 的值通常是？",
            {"A. 32767", "B. 65535", "C. 2147483647", "D. 4294967295"},
            'C'
        },
        {
            "2. 在 C 语言中，调用 time(NULL) 默认返回的时间单位是？",
            {"A. 毫秒 (ms)", "B. 秒 (s)", "C. 微秒 (us)", "D. 纳秒 (ns)"},
            'B'
        },
        {
            "3. 哪条格式化读取写法会自动跳过缓冲区残留的换行符 '\\n'？",
            {"A. scanf(\"%c\", &c)", "B. scanf(\" %c\", &c)", "C. getchar()", "D. gets(&c)"},
            'B'
        }
    };

    int total = (int)(sizeof(quiz) / sizeof(quiz[0]));
    int score = 0;
    char guess = '\0';

    for (int i = 0; i < total; i++) {
        printf("\n%s\n", quiz[i].question);
        for (int k = 0; k < OPTION_COUNT; k++) {
            printf("  %s\n", quiz[i].options[k]);
        }

        printf("你的选择 (A-D): ");
        if (scanf(" %c", &guess) != 1) {
            break;
        }
        clearInputBuffer();

        guess = (char)toupper((unsigned char)guess);
        if (guess == quiz[i].answer) {
            printf("-> 正确！\n");
            score++;
        } else {
            printf("-> 错误！正确答案是 %c。\n", quiz[i].answer);
        }
    }

    printf("\n总分: %d / %d\n", score, total);
    printf("单个 QuizItem 结构体大小: %zu 字节\n", sizeof(QuizItem));
    return 0;
}
```

编译运行与实测输出（依次输入 `c`、`b`、`b`）：

```bash
gcc -std=c11 -Wall -Wextra -Werror ex2_struct_quiz.c -o ex2_struct_quiz && ./ex2_struct_quiz
```

```text
1. 在 Linux x86-64 (glibc) 下，RAND_MAX 的值通常是？
  A. 32767
  B. 65535
  C. 2147483647
  D. 4294967295
你的选择 (A-D): c
-> 正确！

2. 在 C 语言中，调用 time(NULL) 默认返回的时间单位是？
  A. 毫秒 (ms)
  B. 秒 (s)
  C. 微秒 (us)
  D. 纳秒 (ns)
你的选择 (A-D): b
-> 正确！

3. 哪条格式化读取写法会自动跳过缓冲区残留的换行符 '\n'？
  A. scanf("%c", &c)
  B. scanf(" %c", &c)
  C. getchar()
  D. gets(&c)
你的选择 (A-D): b
-> 正确！

总分: 3 / 3
单个 QuizItem 结构体大小: 501 字节
```

**解析**：
1. 对比平行数组与结构体数组（AoS, Array of Structs）：重构后不再需要手动维护 `i * 4` 偏移公式，代码可读性与可维护性大幅提升；在未来的反编译场景中，你会看到循环每次地址步进 `0x1F5`（即 `501` 字节），而结构体内的 `answer` 字段始终位于每条记录末尾偏移 `+0x1F4`（`500`）处。
2. 为什么 `sizeof(QuizItem)` 恰好是 `100 + 400 + 1 = 501` 字节而没有填充（Padding）？因为结构体中所有成员的底层元素类型都是 `char`（对齐要求为 `1` 字节），整个结构体的最大对齐系数也是 `1`，所以编译器无需插入任何对齐空洞。

</details>

---

### 练习 3：逆向读码实战——破解一段基于 `srand(time(0))` 的验证码校验函数

**题目要求**：
下面是一段模拟 Ghidra 反编译生成的教学示例伪代码（假设运行于 Linux x86-64 glibc 环境）：

```c
int check_challenge(void) {
    time_t tVar1;
    int iVar2;
    char local_token[5];
    char local_input[16];

    tVar1 = time((time_t *)0x0);
    srand((unsigned int)tVar1);
    for (iVar2 = 0; iVar2 < 4; iVar2 = iVar2 + 1) {
        local_token[iVar2] = (char)((rand() % 26) + 0x41);
    }
    local_token[4] = '\0';

    printf("Enter 4-letter code: ");
    scanf("%15s", local_input);
    for (iVar2 = 0; iVar2 < 4; iVar2 = iVar2 + 1) {
        local_input[iVar2] = (char)toupper((unsigned char)local_input[iVar2]);
    }
    return strcmp(local_input, local_token) == 0;
}
```

请回答以下 3 个问题并动手验证：
1. `0x41` 对应 ASCII 字符表中的哪个字符？`(rand() % 26) + 0x41` 生成的是什么字符集合？
2. 假如你通过抓包或本地时钟确认目标程序在 Unix 时间戳 `1700000000` 那一秒启动并执行了 `check_challenge()`，请编写一小段 C 代码在 Linux glibc 下推算出 `local_token` 的确切 4 位字符串！
3. 如果输入小写形式的正确令牌，能否通过校验？从软件安全角度看，应该如何修复这个验证码生成逻辑？

<details>
<summary>点击查看参考答案与解析</summary>

1. **字符范围还原**：
   - 十六进制 `0x41` 等于十进制 `65`，在 ASCII 编码中正好是大写字母 `'A'`。
   - `rand() % 26` 生成 `0 ~ 25`，加上 `0x41` 后恰好均匀映射到 **`'A' ~ 'Z'`（26 个大写英文字母）**；循环 4 次并在下标 `4` 写入 `'\0'`，因此 `local_token` 是一个 4 位随机大写字母字符串。

2. **编写离线预测代码还原时间戳 `1700000000` 的令牌（`ex3_re_verify.c`）**：

```c
#include <stdio.h>
#include <stdlib.h>

void generate_token(unsigned int seed, char out_buf[5]) {
    int iVar1;
    srand(seed);
    for (iVar1 = 0; iVar1 < 4; iVar1 = iVar1 + 1) {
        out_buf[iVar1] = (char)((rand() % 26) + 0x41); // 0x41 == 'A'
    }
    out_buf[4] = '\0';
}

int main(void) {
    char token[5];
    unsigned int fixed_time = 1700000000U;

    generate_token(fixed_time, token);
    printf("时间戳 %u 在 Linux glibc 下生成的 4 位大写令牌为: %s\n", fixed_time, token);

    return 0;
}
```

编译运行与实测输出：

```bash
gcc -std=c11 -Wall -Wextra -Werror ex3_re_verify.c -o ex3_re_verify && ./ex3_re_verify
```

```text
时间戳 1700000000 在 Linux glibc 下生成的 4 位大写令牌为: BAUI
```

因此，目标程序在 `1700000000` 秒生成的准确校验码是 **`BAUI`**！

3. **大小写兼容性与安全修复方案**：
   - **能通过校验**：代码在 `strcmp` 前遍历 `local_input[0..3]` 调用了 `toupper()`，只要前 4 个字母输入 `baui`（或 `BaUi`）且长度恰好为 4（第 5 字节为 `'\0'`），转换后就与 `"BAUI"` 完全一致，返回 `1`（校验通过）。
   - **安全修复方案**：切勿使用 `srand(time(0))` + `rand()` 生成任何安全口令、令牌或会话密钥。在 Linux 下应改用系统调用 `getrandom()` 或读取 `/dev/urandom` 获取密码学安全随机字节，再通过无偏差采样（Rejection Sampling）映射到目标字符集；同时增加令牌长度（至少 16~32 字节）并采用恒定时间比较函数防范时序侧信道攻击。

</details>

<!-- NEXT_STEP_NAV_START -->
---

> ⬅️ 上一课：[结构体（struct）、typedef、结构体数组与枚举（enum）](./09-structs-typedef-and-enums.md) ｜ 📖 [本课目录](./README.md) ｜ ➡️ 下一课：[位运算（AND / OR / XOR / 位移）——逆向加密基础](./11-bitwise-operators.md)
