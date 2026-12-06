# Bomb Lab 实验大纲、程序架构与多阶段解题路线图（2013 Day1 P6: Lab Outline）

> 📍 **当前位置**：[首页](../../README.md) › [🧭 通关向导](../../LEARNING-PATH.md) › [阶段 4](../README.md) › [4.4 经典软件逆向方法论（OST 2013）](./README.md) › 第 6 / 24 课

> | 项目 | 内容 |
> | :--- | :--- |
> | **所属阶段** | [阶段 4：系统化静态/动态分析 + Windows PE/x64dbg 过渡 + 刷题通关](../README.md) |
> | **所属课程** | [4.4 OST — Intro Reverse Engineering Software](./README.md)（第 6 / 24 课） |
> | **原视频 / 课程直达链接** | [2013 Day1 P6: Intro to REing Software - Lab Outline（YouTube 原视频）](https://www.youtube.com/watch?v=wW09Jq3lzAY&list=PLUFkSN0XLZ-nXcDG89jS9iqKBnNHmz7Qw&index=6) |
> | **时长 / 章节范围** | 22:29（Day 1 第 6 部分：Bomb Lab 全局架构拆解、`main()` 双模式输入机制、Phase 1–6 知识路线图与实验工作流规范） |
> | **前置知识** | 第 1–5 课（基本逆向算法与 Phase 1 初探）、C 语言 `argc/argv` 与标准文件 I/O、常见控制结构（循环、`switch`、递归、链表结构体） |
> | **资料溯源与严谨度标注** | 基于本集原视频元数据与对应核心逆向技术原理编写，原样本逐帧细节与偏移请对照原视频；文中等价教学骨架程序 `bomb_outline_demo.c`、32 位 x86（`gcc -m32`）与 64 位 x86-64（GCC 13.3 / GNU Binutils 2.42）双架构反汇编（含 `main` 分发、跳转表与链表指针解引用）及双模式实测输出均经本地 Linux 环境实测复现 |

> [!NOTE]
> **时代与架构对照提示**：原课基于 **2013 年 32 位 x86**（`EAX/ESP/EBP`、`cdecl`/`stdcall`、4 字节指针）与经典工具（IDA Pro / OllyDbg / WinDbg）讲解实验大纲。本教材在忠实还原 OST 实验设计思路与方法论的同时，补充现代 **64 位 x86-64（8 字节指针、RIP 相对寻址、System V AMD64）与 Ghidra / GDB** 对照视角，帮助你建立跨时代、跨平台的逆向全景视野。

---

## 本节学习目标

学完本课后，你将能够：

1. **俯瞰 Bomb Lab 完整程序架构**：把二进制文件中的函数划分为“总控调度（`main`）、基础输入设施（`read_line`）、关卡挑战（`phase_1`–`phase_6`）、状态裁决（`explode_bomb` / `phase_defused`）”四大角色，避免迷失在局部细节里。
2. **彻底看懂 `main()` 的双模式命令行输入机制**：在 32 位 x86 与 64 位 x86-64 汇编中准确辨认 `argc`/`argv` 分支、`fopen(argv[1], "r")` 与 EOF 自动回退 `stdin` 的逻辑，自然衔接第 7 课的答案文件自动化技巧。
3. **掌握 Phase 1–6 的汇编特征地标（Landmarks）**：提前熟悉循环展开、`switch` 跳转表（Jump Table）、递归栈帧、掩码查表与结构体链表指针追踪在反汇编中的典型样貌。
4. **建立工程化的逆向实验工作流**：掌握 IDA `.idb` / Ghidra 工程管理、统一命名注释规范与调试器防爆脚本（`.gdbinit`），为接下来连续两天的高强度通关打牢底座。

---

## 核心英文术语对照表

| 英文术语 | 中文含义 | 本课核心理解 |
| :--- | :--- | :--- |
| **Lab Outline** | 实验大纲 | 在动手深挖各关细节前，对目标二进制架构、工具链、阶段目标与评测规则所做的全局蓝图梳理 |
| **Call Graph / Call Tree** | 函数调用图 / 调用树 | 展示“谁调用了谁”的层级关系图，是理解多阶段程序整体骨架的最高效鸟瞰视图 |
| **Main Dispatch Loop** | 主控调度流程 | `main()` 中按固定顺序反复执行 `read_line → phase_N → phase_defused` 的骨架结构 |
| **`argc` / `argv`** | 命令行参数计数与向量 | `main(int argc, char *argv[])` 的入口参数；32 位下 `argv[1]` 偏移为 `+0x4`，64 位下为 `+0x8` |
| **Answers File (`infile`)** | 答案输入文件 | 通过命令行参数传给 Bomb 的纯文本文件，用于自动回放已解出的前序关卡答案，避免重复手动输入 |
| **EOF Fallback** | 文件尾自动回退 | 经典 Bomb Lab 的贴心设计：当答案文件读到末尾（EOF）时，自动把 `infile` 切回 `stdin` 等待交互输入 |
| **Jump Table** | 跳转表 | 编译器为稠密 `switch-case` 生成的地址/偏移查找表，常位于 `.rodata`/`.rdata`，搭配边界检查 `ja` 与间接跳转使用 |
| **Loop Unrolling** | 循环展开 | 编译器在开启优化（如 `-O1`/`-O2`）时把固定小次数循环直接平铺成顺序比较指令的常见优化现象 |
| **Pointer Chasing** | 指针追踪 | 汇编中反复出现 `mov reg, [reg + offset]` 遍历链表或树节点（`node = node->next`）的标志性模式 |
| **Bitmasking** | 位掩码操作 | 利用 `and reg, 0xf` 等按位与指令截取低位比特作为查表索引的技术（Phase 5 核心特征） |
| **Secret Phase Hook** | 隐藏关卡触发钩子 | 传统 Bomb Lab 藏在 `phase_defused()` 中的隐藏判断逻辑，通过额外附加字符串解锁附加挑战 |
| **Analysis Hygiene** | 分析工程卫生 | 保持原样本只读、定期备份反汇编数据库（`.idb`/`.gpr`）、规范重命名与撰写复盘日志的职业习惯 |

---

## 一、Bomb Lab 整体程序骨架：从 `main()` 俯瞰全局控制流

上一课（P5）我们只用了 7 分钟就以 `phase_1` 为例走通了基本逆向算法，为什么这一课（P6：Lab Outline）反而花了整整 **22 分 29 秒**？

原因很简单：**在真正扎进 Phase 2 到 Phase 6 的深水区之前，资深逆向工程师绝不会“蒙头撞墙”，而是先花 15–20 分钟把整个可执行文件的架构地图画出来。**

在 Bomb Lab 中，哪怕二进制文件包含几十个符号，按工程职责划分其实只有清晰的**四大角色**：

1. **总控调度器（Driver / Orchestrator）**：`main(argc, argv)`。负责解析命令行参数、决定输入源（键盘还是文件），并按顺序串联全部 6 个关卡。
2. **输入与初始化基础设施（Infrastructure Helpers）**：`initialize_bomb()`（注册信号处理或打印欢迎语）、`read_line()`（读取一行文本、跳过空行、剥离换行符，并在文件读完时自动切回键盘输入）。
3. **核心关卡与算法辅助函数（Challenge Phases & Helpers）**：`phase_1` 至 `phase_6`，以及服务于它们的专用辅助函数（例如第 1 关的 `strings_not_equal`、第 2 关常见的 `read_six_numbers`、第 4 关的递归函数 `func4`）。
4. **状态裁决与进度追踪（Oracles & State）**：失败汇聚点 `explode_bomb()` 与通关计数器 `phase_defused()`（传统版本中，检查是否解锁 `secret_phase` 的隐藏钩子也埋在这里）。

下面这张流程图清晰展现了整个 Bomb Lab 从启动到通关的全局控制流：

```mermaid
flowchart TD
    S["程序启动 main(argc, argv)"] --> C1{"检查命令行参数 argc"}
    C1 -- "argc 等于 1" --> M1["设置 infile = stdin 交互输入模式"]
    C1 -- "argc 等于 2" --> M2["调用 fopen(argv[1], r) 答案文件模式"]
    C1 -- "argc 大于 2" --> ERR["打印 Usage 用法并退出"]
    M2 --> C2{"文件打开是否成功?"}
    C2 -- "NULL 失败" --> ERR
    C2 -- "成功" --> INIT["调用 initialize_bomb 初始化环境"]
    M1 --> INIT
    INIT --> L1["read_line 读取第 1 行并去换行符"]
    L1 --> P1["执行 phase_1 字符串比对"]
    P1 -- "失败" --> BOOM["调用 explode_bomb 终止程序"]
    P1 -- "成功" --> D1["phase_defused 记录进度"]
    D1 --> L2["依次推进 phase_2 至 phase_6"]
    L2 -- "任一关失败" --> BOOM
    L2 -- "全部通过" --> D6["phase_defused 检查全部通关与隐藏钩子"]
    D6 --> WIN["关闭文件并正常返回 0"]
```

> [!TIP]
> **逆向视角衔接**：养成“先看 `main()` 画全局调用树（Call Graph）”的习惯，价值远不止于做实验。在真实恶意软件分析或物联网固件逆向中，读懂 `main()` 往往就能直接发现隐藏的命令行开关（如 `--debug`、`-f config.bin`）、配置文件路径以及整体状态机，省去大量盲猜时间。

---

## 二、实战解剖 `main()` 的双模式输入机制（交互模式 vs. 文件模式）

许多刚接触 Bomb Lab 的同学在啃到第 3、4 关时最头疼的一件事就是：每次重启调试器测试第 4 关，难道都要手动重新敲一遍第 1、2、3 关的长句子和数字吗？

只要你老老实实阅读 `main()` 的反汇编，就会发现程序作者早就内置了“偷懒神器”——**当 `argc == 2` 时，程序把 `argv[1]` 当作答案文件逐行读取；更妙的是，读到文件末尾（EOF）时不会直接炸掉，而是自动切回 `stdin` 让你继续交互调试当前正在攻克的那一关！**（这正是下一课 P7《创建 Bomb Lab 答案文件》的底层原理。）

### 2.1 等价教学骨架程序 `bomb_outline_demo.c`

为了让你亲手编译并观察完整的多阶段骨架（包含 `main` 双模式分发、`phase_1` 字符串、`phase_2` 数组循环、`phase_3` 跳转表以及 `sum_linked_nodes` 链表指针特征），下面提供完整可运行的教学代码：

```c
#include <stdio.h>
#include <stdlib.h>
#include <string.h>

static FILE *infile = NULL;
static int num_input_strings = 0;

/* 预告 Phase 6：典型单向链表节点结构 */
struct node {
    int value;
    int id;
    struct node *next;
};

__attribute__((noinline))
void explode_bomb(void) {
    puts("\nBOOM!!!");
    puts("The bomb has blown up.");
    exit(8);
}

__attribute__((noinline))
void initialize_bomb(void) {
    puts("Welcome to the local Bomb Lab Outline demo (3 teaching phases).");
    puts("Try passing an answers file as argv[1], or type interactively.");
}

/* 经典 read_line：支持答案文件读到 EOF 后自动切回键盘 stdin */
__attribute__((noinline))
char *read_line(char *buf, size_t size) {
    if (!fgets(buf, (int)size, infile)) {
        if (infile != stdin) {
            puts("[info] Answers file reached EOF; switching back to stdin.");
            infile = stdin;
            if (!fgets(buf, (int)size, infile)) {
                explode_bomb();
            }
        } else {
            explode_bomb();
        }
    }
    num_input_strings++;
    size_t len = strlen(buf);
    while (len > 0 && (buf[len - 1] == '\n' || buf[len - 1] == '\r')) {
        buf[--len] = '\0';
    }
    return buf;
}

/* Phase 1 地标：常量字符串比对 */
__attribute__((noinline))
void phase_1(const char *input) {
    if (strcmp(input, "Outline before diving in.") != 0) {
        explode_bomb();
    }
}

/* Phase 2 地标：sscanf 多整数解析 + 递推数组循环 */
__attribute__((noinline))
void phase_2(const char *input) {
    int nums[4];
    if (sscanf(input, "%d %d %d %d", &nums[0], &nums[1], &nums[2], &nums[3]) != 4) {
        explode_bomb();
    }
    if (nums[0] != 1) {
        explode_bomb();
    }
    for (int i = 1; i < 4; i++) {
        if (nums[i] != nums[i - 1] * 2) {
            explode_bomb();
        }
    }
}

/* Phase 3 地标：稠密多分支 switch（编译器自动生成 Jump Table） */
__attribute__((noinline))
void phase_3(const char *input) {
    int idx = 0, val = 0;
    if (sscanf(input, "%d %d", &idx, &val) != 2) {
        explode_bomb();
    }
    int expected = 0;
    switch (idx) {
        case 0: expected = 107; break;
        case 1: expected = 214; break;
        case 2: expected = 321; break;
        case 3: expected = 428; break;
        case 4: expected = 535; break;
        case 5: expected = 642; break;
        default: explode_bomb();
    }
    if (val != expected) {
        explode_bomb();
    }
}

/* Phase 6 预热地标：结构体单向链表指针遍历 */
__attribute__((noinline))
int sum_linked_nodes(const struct node *head) {
    int total = 0;
    while (head != NULL) {
        total += head->value;
        head = head->next;
    }
    return total;
}

__attribute__((noinline))
void phase_defused(int stage) {
    printf("Phase %d defused! (total lines read: %d)\n", stage, num_input_strings);
    if (num_input_strings == 3) {
        puts("All demo phases defused! Ready to scale up to Phase 4-6.");
    }
}

int main(int argc, char *argv[]) {
    char line[128];

    if (argc == 1) {
        infile = stdin;
    } else if (argc == 2) {
        infile = fopen(argv[1], "r");
        if (!infile) {
            printf("%s: Error: Couldn't open %s\n", argv[0], argv[1]);
            return 8;
        }
    } else {
        printf("Usage: %s [<input_file>]\n", argv[0]);
        return 8;
    }

    initialize_bomb();

    read_line(line, sizeof(line));
    phase_1(line);
    phase_defused(1);

    read_line(line, sizeof(line));
    phase_2(line);
    phase_defused(2);

    read_line(line, sizeof(line));
    phase_3(line);
    phase_defused(3);

    if (infile != stdin) {
        fclose(infile);
    }
    return 0;
}
```

### 2.2 编译并实测“完整答案文件”与“部分答案文件 + EOF 自动切回键盘”

```bash
gcc -no-pie -O1 -fno-omit-frame-pointer -Wall -Wextra bomb_outline_demo.c -o bomb_outline_demo

# 1. 列出自定义函数表，感受清晰的四大功能区划分
nm -n bomb_outline_demo | grep ' T ' | grep -Ev '00401000|_start|_fini|_init'

# 2. 测试完整答案文件模式（argc == 2）
printf "Outline before diving in.\n1 2 4 8\n2 321\n" > demo_ans.txt
./bomb_outline_demo demo_ans.txt

# 3. 测试“只写前两关答案 + 第 3 关自动切回 stdin 交互”模式
printf "Outline before diving in.\n1 2 4 8\n" > demo_partial.txt
echo "4 535" | ./bomb_outline_demo demo_partial.txt
```

实测输出：

```text
0000000000401256 T explode_bomb
0000000000401280 T initialize_bomb
00000000004012a2 T read_line
0000000000401342 T phase_1
0000000000401361 T phase_2
00000000004013da T phase_3
0000000000401488 T sum_linked_nodes
00000000004014a8 T phase_defused
00000000004014e7 T main

--- 完整答案文件模式输出 ---
Welcome to the local Bomb Lab Outline demo (3 teaching phases).
Try passing an answers file as argv[1], or type interactively.
Phase 1 defused! (total lines read: 1)
Phase 2 defused! (total lines read: 2)
Phase 3 defused! (total lines read: 3)
All demo phases defused! Ready to scale up to Phase 4-6.

--- 部分答案文件 + EOF 回退模式输出 ---
Welcome to the local Bomb Lab Outline demo (3 teaching phases).
Try passing an answers file as argv[1], or type interactively.
Phase 1 defused! (total lines read: 1)
Phase 2 defused! (total lines read: 2)
[info] Answers file reached EOF; switching back to stdin.
Phase 3 defused! (total lines read: 3)
All demo phases defused! Ready to scale up to Phase 4-6.
```

### 2.3 双架构汇编对照：在 `main()` 中一眼识别 `argc` 与 `argv[1]`

对比原课 32 位 x86 与现代 64 位 x86-64 下 `main()` 开头处理 `argc`/`argv` 的真实汇编，你会看到一个极其经典且高频的架构差异——**指针数组元素步长（4 字节 vs. 8 字节）**！

#### 32 位 x86（OST 2013 原课 `cdecl`，独立分发函数 `main_dispatch` 经 `gcc -m32 -O1 -fno-pic -c` 实测）

> 说明：为避免 GCC 在 32 位 `main` 入口自动插入额外的 `and esp, 0xfffffff0` 栈对齐序言干扰阅读，此处将上文 `main()` 中的参数分发逻辑抽离为独立目标文件函数 `main_dispatch(int argc, char *argv[])` 编译反汇编；因系未链接的 `.o` 目标文件，外部字符串与全局符号偏移在指令中以重定位占位 `0x0` 呈现。

```nasm
   6:  8b 45 08             mov    eax,DWORD PTR [ebp+0x8]    ; 取出第 1 参数 argc
   9:  83 f8 01             cmp    eax,0x1                    ; 判断 argc == 1 ?
   c:  74 30                je     3e <main_dispatch+0x3e>    ; 若相等，设置 infile = stdin
   e:  83 f8 02             cmp    eax,0x2                    ; 判断 argc == 2 ?
  11:  75 56                jne    69 <main_dispatch+0x69>    ; 否则跳去打印 Usage 报错
  13:  83 ec 08             sub    esp,0x8                    ; 16 字节栈对齐预留空间
  16:  68 00 00 00 00       push   0x0                        ; [参数2] 模式字符串 "r"（重定位占位）
  1b:  8b 45 0c             mov    eax,DWORD PTR [ebp+0xc]    ; 取出第 2 参数 argv（char **）
  1e:  ff 70 04             push   DWORD PTR [eax+0x4]        ; [参数1] 取出 argv[1]（32位指针占 4 字节！）
  21:  e8 fc ff ff ff       call   22 <main_dispatch+0x22>    ; 调用 fopen(argv[1], "r")（重定位项指向 fopen）
  26:  a3 00 00 00 00       mov    ds:0x0,eax                 ; 保存返回的 FILE* 到全局变量 infile（重定位占位）
  2b:  83 c4 10             add    esp,0x10                   ; cdecl 调用者平栈（回收 2 个参数 + 8 字节对齐空间）
  2e:  85 c0                test   eax,eax                    ; 检查文件是否打开失败（NULL）
  30:  74 18                je     4a <main_dispatch+0x4a>    ; 失败则报错退出
```

#### 64 位 x86-64（现代 Linux System V AMD64，`bomb_outline_demo` 实测）

```nasm
  401506:  83 ff 01                cmp    edi,0x1                  ; 第 1 参数 argc 在 EDI 中，判断 == 1 ?
  401509:  0f 84 cd 00 00 00       je     4015dc <main+0xf5>       ; 跳转设置 infile = stdin
  40150f:  48 89 f3                mov    rbx,rsi                  ; 备份第 2 参数 argv（RSI）到被调用者保存寄存器 RBX
  401512:  83 ff 02                cmp    edi,0x2                  ; 判断 argc == 2 ?
  401515:  0f 85 f3 00 00 00       jne    40160e <main+0x127>      ; 否则打印 Usage 退出
  40151b:  48 8b 7e 08             mov    rdi,QWORD PTR [rsi+0x8]  ; 取出 argv[1]（64位指针占 8 字节！）放入 RDI
  40151f:  48 8d 35 24 0b 00 00    lea    rsi,[rip+0xb24]          ; 加载模式字符串 "r" 到 RSI
  401526:  e8 25 fc ff ff          call   401150 <fopen@plt>       ; 调用 fopen(argv[1], "r")
  40152b:  48 89 05 46 2b 00 00    mov    QWORD PTR [rip+0x2b46],rax ; 保存 FILE* 到全局 infile (0x404078)
  401532:  48 85 c0                test   rax,rax                  ; 判空检查
  401535:  0f 84 b4 00 00 00       je     4015ef <main+0x108>      ; 失败报错
  40153b:  e8 40 fd ff ff          call   401280 <initialize_bomb> ; 进入三段式通关调度循环：
  40154f:  e8 4e fd ff ff          call   4012a2 <read_line>       ;   1) 读一行
  401557:  e8 e6 fd ff ff          call   401342 <phase_1>         ;   2) 验一关
  401561:  e8 42 ff ff ff          call   4014a8 <phase_defused>   ;   3) 记进度（随后对 phase_2、phase_3 重复）
```

用一张内存步长对照图彻底记住 `argv` 在两种架构中的寻址公式：

```text
32 位 x86 内存布局（指针宽度 = 4 字节）：        64 位 x86-64 内存布局（指针宽度 = 8 字节）：
argv = [ebp + 0x0c]                             argv = RSI
  +--------+---------------------------+          +--------+---------------------------+
  | +0x00  | argv[0] -> "./bomb" (4B)  |          | +0x00  | argv[0] -> "./bomb" (8B)  |
  +--------+---------------------------+          +--------+---------------------------+
  | +0x04  | argv[1] -> "ans.txt" (4B) |  <---    | +0x08  | argv[1] -> "ans.txt" (8B) |
  +--------+---------------------------+          +--------+---------------------------+
  | +0x08  | NULL (4B)                 |          | +0x10  | NULL (8B)                 |
  +--------+---------------------------+          +--------+---------------------------+
```

---

## 三、六大关卡全景地图：C 语言语法结构与汇编模式的对应大纲

OST《Intro Reverse Engineering Software》的 Day 1（P8–P15）与 Day 2（P1–P7，即全课第 16–22 讲）全部围绕 Bomb Lab 的 6 大关卡展开。讲师在 Lab Outline 中提前铺开全局地图的目的，是让你**在进入每一关前就知道“这一关要训练我识别哪一种编译器代码生成模式”**，从而建立结构化的模式识别库（Pattern Library）。

### 3.1 Bomb Lab Phase 1–6 (+ Secret Phase) 课程全景对照表

| 关卡阶段 | OST 课程对应进度 | 核心训练的 C 语言结构 | 高频汇编特征地标（x86 / x86-64） | 推荐主攻策略 |
| :--- | :--- | :--- | :--- | :--- |
| **Phase 1** | Day 1 P5–P6 | 常量字符串与基本函数调用 | `strings_not_equal` / `strcmp`、`.rodata` 指针、`test eax, eax; jne` | 纯静态 XREF 1 分钟定位，GDB 验证 |
| **Phase 2** | Day 1 P8–P9 | `sscanf` 读多整数、栈数组与 `for`/`while` 循环 | `read_six_numbers`、栈数组基址 `[rbp-0x20]`、下标步进 `add reg, 4` 与回边跳转 `jl`/`jne`（或循环展开） | 静态还原递推公式（如倍增/阶乘/等差） |
| **Phase 3** | Day 1 P10–P11 | 多分支 `switch-case` 与字符/整数解析 | 上界检查 `cmp reg, N; ja default` + `.rodata` **跳转表**间接跳转 `jmp [table + reg*4]` / `jmp rax` | 静态查跳转表，任选一条合法 `case` 路径 |
| **Phase 4** | Day 1 P12–P13 | 递归函数（`func4`）与基础算术/移位运算 | 函数内部出现**自调用** `call func4`、终止条件（Base Case）早退分支、`shr`/`sar` 折半运算 | 静态写出递归数学定义，用 Python 脚本穷举验证输入 |
| **Phase 5** | Day 2 P2–P3 | 字符串长度校验、位掩码（`& 0x0f`）与查表映射 | `and eax, 0xf`、基址+变址查表 `movzx eax, BYTE PTR [table + rax]`、构造目标串再比对 | 静态提取 16 字节映射表，逆向反推满足低 4 位的 ASCII 字符 |
| **Phase 6** | Day 2 P4–P7 | `struct` 结构体、单向链表重排与嵌套双重循环 | 固定偏移解引用 `[reg + 0x8]`（`node->next`）、去重嵌套循环、按节点 `value` 排序校验 | 静态画结构体内存布局图 + 动态调试器观察链表指针重连 |
| **Secret Phase** | 拓展探索 | 隐藏触发钩子 + 二叉搜索树（BST）递归查找 | 隐藏在 `phase_defused()` 中的额外 `sscanf` 检测与二叉树节点左右子树指针（`left`/`right`） | 审读 `phase_defused()` 完整 CFG 发现彩蛋入口 |

### 3.2 提前眼熟三大核心汇编地标（基于本地实测反汇编）

光看表格还不够直观——下面直接提取我们在第二节编译的 `bomb_outline_demo` 真实反汇编片段，提前带你认清三个接下来最常碰面的“老熟人”：

#### 地标 A：编译器优化后的“循环展开（Loop Unrolling）”（摘自 `phase_2`）

我们在 C 源码中明明写了一个 `for (int i = 1; i < 4; i++)` 循环，但打开 `-O1` 反汇编一看，循环竟然消失了：

```nasm
  401393:  call   401130 <__isoc99_sscanf@plt>   ; 解析 4 个整数到 [rbp-0x20 .. rbp-0x14]
  401398:  cmp    eax,0x4                        ; 检查是否成功读满 4 个数
  40139b:  jne    4013c6 <phase_2+0x65>          ; 不足 4 个直接引爆
  40139d:  cmp    DWORD PTR [rbp-0x20],0x1       ; nums[0] == 1 ?
  4013a1:  jne    4013cb <phase_2+0x6a>
  4013a3:  cmp    DWORD PTR [rbp-0x1c],0x2       ; nums[1] == 2 ?（编译器常数传播 + 循环展开！）
  4013a7:  jne    4013d0 <phase_2+0x6f>
  4013a9:  cmp    DWORD PTR [rbp-0x18],0x4       ; nums[2] == 4 ?
  4013ad:  jne    4013d0 <phase_2+0x6f>
  4013af:  cmp    DWORD PTR [rbp-0x14],0x8       ; nums[3] == 8 ?
  4013b3:  jne    4013d0 <phase_2+0x6f>
```

这是一个极其宝贵的逆向实战认知：**编译器不是翻译机，而是激进的等价变换引擎。** 遇到短小固定次数的循环，它常会展开并做常量折叠；而当迭代次数较大或逻辑依赖动态输入时，你则会看到经典的“计数器自增 + 回跳条件分支”。

#### 地标 B：`switch` 语句的“跳转表（Jump Table）三件套”（摘自 `phase_3`）

遇到下面这组标志性的五条指令，不用怀疑，100% 是 C 语言的 `switch` 语句：

```nasm
  40141c:  cmp    DWORD PTR [rbp-0x10],0x5        ; [三件套 1] 无符号上界检查：idx > 5（含负数！）？
  401420:  ja     40146b <phase_3+0x91>           ; ja（无符号大于）直接跳去 default: explode_bomb()
  401422:  mov    eax,DWORD PTR [rbp-0x10]        ; 取出合法的 case 索引 idx (0..5)
  401425:  lea    rdx,[rip+0xd90]                 ; [三件套 2] 加载 .rodata 跳转表基址 0x4021bc
  40142c:  movsxd rax,DWORD PTR [rdx+rax*4]       ; 按 idx*4 取出相对偏移并符号扩展为 64 位
  401430:  add    rax,rdx                         ; 计算目标 case 代码块的真实地址
  401433:  notrack jmp rax                        ; [三件套 3] 间接跳转至对应的 case 分支！
```

其中 `cmp` 搭配 **`ja`（Jump if Above，无符号比较）** 是一处极其精妙的编译器惯用法：负数在无符号视角下是非常大的正数（如 `-1` 是 `0xffffffff`），所以一条 `ja` 就能同时拦截 `idx < 0` 和 `idx > 5` 两种越界情况！

#### 地标 C：结构体单向链表的“指针追踪（Pointer Chasing）”（摘自 `sum_linked_nodes`）

预热一下 Day 2 压轴的 Phase 6——当你看到寄存器反复用自己指向的内存来覆盖自己时，那就是链表遍历：

```nasm
  40148c:  test   rdi,rdi                         ; 检查 head != NULL
  40148f:  je     4014a2 <sum_linked_nodes+0x1a>  ; 空链表直接返回 0
  401491:  mov    eax,0x0                         ; total = 0
  401496:  add    eax,DWORD PTR [rdi]             ; total += head->value  (偏移 +0x00，4 字节 int)
  401498:  mov    rdi,QWORD PTR [rdi+0x8]         ; head = head->next     (偏移 +0x08，8 字节指针！)
  40149c:  test   rdi,rdi                         ; 检查下一个节点是否为 NULL
  40149f:  jne    401496 <sum_linked_nodes+0xe>   ; 非空则回跳循环继续累加
  4014a1:  ret
```

仔细看偏移细节：`value` 占 `[rdi+0x00 .. +0x03]`，`id` 占 `[rdi+0x04 .. +0x07]`，紧接着 `next` 指针正好对齐在 `[rdi+0x08]`！在 32 位 x86 下同样如此，只不过 `next` 是 `DWORD PTR [reg+0x8]`（4 字节指针）而非 `QWORD PTR`（8 字节指针）。

> [!TIP]
> **逆向视角衔接**：提前熟悉“循环展开、`ja` 跳转表、结构体偏移指针追踪”三大地标，会极大加速你在 IDA / Ghidra 中的扫图速度。面对陌生的大函数时，先扫一眼这些高信噪比特征，30 秒内就能判断该函数核心处理的是数组、状态机还是链表，而不必逐行陷入细节。

---

## 四、专业逆向实验工作流：环境隔离、注释规范与防爆清单

在 22 分钟的 Lab Outline 中，除了程序结构与关卡路线，另一大重点是建立**可持续两整天不混乱的逆向实验工程规范**。随着关卡从 Phase 1 推进到 Phase 6，单靠“脑子记住所有寄存器和临时地址”一定会崩溃。

### 4.1 经典工具链与现代工具链无缝映射

| 分析环节 | OST 2013 原课环境（32 位 Windows） | 现代推荐环境（64 位 Linux / 跨平台） | 关键用途 |
| :--- | :--- | :--- | :--- |
| **静态反汇编 / 注释库** | IDA Pro Free 5.0 / IDA Pro（`.idb`） | **Ghidra**（`.gpr`）/ Binary Ninja / IDA Free 8+ | 永久保存函数重命名、结构体定义与控制流注释 |
| **动态调试与断点验证** | OllyDbg / WinDbg | **GDB**（搭配 pwndbg / GEF）或 Windows 下 **x64dbg** | 拦截 `explode_bomb`、动态核验栈数组与链表内存 |
| **快速初筛与脚本辅助** | Sysinternals `strings` / Python 2 | `file` / `strings` / `objdump` / `readelf` / **Python 3** | 批量提表、还原递归/掩码数学约束、自动生成答案文件 |

### 4.2 四个立竿见影的实验工程习惯

1. **原件只读 + 独立工作目录**：永远不要直接在原始实验样本上打补丁覆盖；新建 `work/` 目录，保留原始副本，把 IDA `.idb`、Ghidra 工程、`answers.txt` 以及每关复盘笔记 `notes.md` 集中管理。
2. **统一命名与注释前缀规范**：
   - 自定义函数：`fn_check_array` / `fn_recursive_calc`
   - 常量表/全局变量：`g_jump_table_p3` / `g_char_lookup_p5` / `g_node_head`
   - 局部变量：`var_idx` / `var_arr_nums`
3. **随手准备调试器防爆初始化脚本（`.gdbinit` 实战模板）**：
   每次启动 GDB 都要手工敲 `set disassembly-flavor intel` 和 `b explode_bomb` 既麻烦又容易忘。你可以在当前实验目录写一个局部 GDB 命令文件 `lab.gdb`：

```gdb
# lab.gdb — Bomb Lab 标准化防爆调试初始化脚本
set disassembly-flavor intel      # 统一使用 Intel 汇编语法，与 IDA / Ghidra 保持一致
set pagination off                # 关闭长输出分页提示，方便连续查看汇编
break explode_bomb                # 第一铁律：永久守护爆炸入口，防止误触发直接退出
break phase_defused               # 观察每关成功通过时的全局状态与隐藏钩子
```

启动调试时通过 `-x` 显式加载（避免修改全局配置或被系统安全策略拦截）：

```bash
gdb -q -x lab.gdb --args ./bomb_outline_demo demo_partial.txt
```

4. **“每解一关立刻落盘验证”原则**：每推导出一个阶段的答案，马上追加写入 `answers.txt`（下一课 P7 详述细节），然后用 `./bomb answers.txt` 从头回归测试一次，确保没有任何多余空格、大小写错误或换行符问题。这套“固定初始化脚本 + 失败点全局断点 + 回归验证输入文件”的工作法，同样适用于后续的模糊测试复现与 CTF 复杂逆向题脚本开发。

> [!WARNING]
> **常见坑点与避坑指南**：
> 1. **跳过 `main()` 与 `read_line()` 直接看关卡，容易在输入格式上栽跟头**：`read_line()` 会自动去除行尾 `\r\n`，部分版本还会跳过空行或限制单行最大长度（如 80 字节）。不先看清输入预处理逻辑，有时答案明明算对了却因为多了一个尾随空格或空行被拒之门外。
> 2. **把 32 位与 64 位指针偏移混为一谈**：对照 2013 原视频做现代 64 位实验时，切记 32 位 `argv[1]` 是 `[reg+0x4]`、结构体指针占 4 字节，而 64 位 `argv[1]` 是 `[reg+0x8]`、指针占 8 字节，且 64 位编译器会自动插入结构体内存对齐填充（Padding）。
> 3. **过度依赖反编译伪代码而忽略汇编边界条件**：Ghidra/Hex-Rays 对 `switch` 跳转表、位运算符号扩展（`movsx` vs. `movzx`）或无符号比较（`ja` vs. `jg`）偶尔会还原得不够直观，务必以汇编指令语义为最终仲裁标准。

---

## 课后动手小练习

### 练习 1：用 `objdump` 从 `bomb_outline_demo` 中手动解码 `phase_3` 的全部 6 组有效答案

按照第二节编译出 `bomb_outline_demo` 后，请假装你没有 `bomb_outline_demo.c` 源码：使用 `objdump -d -M intel` 查看 `phase_3`，并结合 `objdump -s -j .rodata` 观察跳转表 `0x4021bc` 中的 6 个 32 位有符号偏移项，手动还原 `idx = 0..5` 分别对应的 `expected` 十六进制与十进制值。

<details><summary>点击查看参考答案与解析</summary>

1. **查看 `phase_3` 汇编与 `.rodata` 跳转表**：
   ```bash
   objdump -d -M intel bomb_outline_demo | awk '/<phase_3>:/,/^$/'
   objdump -s -j .rodata bomb_outline_demo
   ```
2. **理解跳转目标计算公式**：
   汇编核心逻辑为：
   ```nasm
   lea    rdx, [rip+0xd90]             ; rdx = 0x4021bc (跳转表起始地址)
   movsxd rax, DWORD PTR [rdx+rax*4]   ; 取出第 idx 个 32 位小端有符号偏移
   add    rax, rdx                     ; 目标地址 = 0x4021bc + 偏移（通常为负数，回指 .text）
   notrack jmp rax
   ```
3. **对应 6 个 case 分支中赋值到 `eax` 的十六进制立即数**（随后统一与 `[rbp-0xc]` 即 `val` 比对）：
   - `idx = 0` → 跳至 `0x401470`：`mov eax, 0x6b` → 十进制 **`107`**（答案：`0 107`）
   - `idx = 1` → 跳至 `0x401477`：`mov eax, 0xd6` → 十进制 **`214`**（答案：`1 214`）
   - `idx = 2` → 跳至 `0x40143b`：`mov eax, 0x141` → 十进制 **`321`**（答案：`2 321`）
   - `idx = 3` → 跳至 `0x401456`：`mov eax, 0x1ac` → 十进制 **`428`**（答案：`3 428`）
   - `idx = 4` → 跳至 `0x40145d`：`mov eax, 0x217` → 十进制 **`535`**（答案：`4 535`）
   - `idx = 5` → 跳至 `0x401464`：`mov eax, 0x282` → 十进制 **`642`**（答案：`5 642`）
4. **验证**：把任意一组（如 `5 642`）写入 `demo_ans.txt` 第 3 行并运行 `./bomb_outline_demo demo_ans.txt`，即可看到 3 关全部顺利拆除！

</details>

### 练习 2：观察 `-O0` 与 `-O1` 对 `phase_2` 循环汇编形态的巨大影响

将 `bomb_outline_demo.c` 分别用 `-O0`（关闭优化）和 `-O1`（基础优化）编译成两个二进制文件 `demo_O0` 与 `demo_O1`，对比两者 `phase_2` 的 `objdump -d -M intel` 输出。回答：在 `-O0` 下你看到了哪几条典型的 `for` 循环特征指令？为什么在真实逆向中必须同时适应优化前后的代码形态？

<details><summary>点击查看参考答案与解析</summary>

1. **执行对比命令**：
   ```bash
   gcc -no-pie -O0 -fno-omit-frame-pointer bomb_outline_demo.c -o demo_O0
   gcc -no-pie -O1 -fno-omit-frame-pointer bomb_outline_demo.c -o demo_O1
   objdump -d -M intel demo_O0 | awk '/<phase_2>:/,/^$/'
   objdump -d -M intel demo_O1 | awk '/<phase_2>:/,/^$/'
   ```
2. **`-O0` 下的经典循环骨架**：
   - 循环变量初始化在栈上（例如 `mov DWORD PTR [rbp-0x4], 0x1` 对应 `i = 1`）；
   - 尾部/头部出现循环条件判定（`cmp DWORD PTR [rbp-0x4], 0x3; jle ...`）；
   - 循环体内出现左移或翻倍运算（`add eax, eax` 或 `shl eax, 1` 对应 `nums[i-1] * 2`）以及步进自增（`add DWORD PTR [rbp-0x4], 0x1`）；
   - 控制流图（CFG）中存在一条明显的**向上回跳边（Back-Edge）**。
3. **逆向启示**：教学实验或调试构建常接近 `-O0`/`-O1`，而真实商业软件与恶意代码多为 `-O2`/`-O3` 发布构建（充满循环展开、函数内联、常量折叠与寄存器复用）。尽早习惯同一段 C 代码在不同优化级别下的等价汇编形态，是迈向实战逆向工程师的关键分水岭。

</details>

### 练习 3：设计你的专属“多阶段实验复盘日志模板”

为了迎接从下一课（P7）开始的连续 6 关实战，请为自己设计一份简洁的 Markdown 复盘卡片结构（包含每关必须记录的 5 项核心信息），并思考为什么在逆向复杂软件时“写下假设与偏移”比单纯截图更有价值。

<details><summary>点击查看参考答案与解析</summary>

一份高效的单阶段逆向复盘卡片模板如下：

```markdown
### Phase N 复盘卡
- **函数地址 / 关键辅助函数**：`phase_N @ 0x...`；辅助函数：`...`
- **输入格式与约束**：例如 `sscanf` 读取 6 个十进制整数（`"%d %d %d %d %d %d"`）
- **核心算法与汇编地标**：例如 `switch` 跳转表 / 递归函数 `func4` / 链表按 `value` 降序重排
- **推导出的合法输入**：`<答案内容>`（是否唯一解：是 / 否）
- **踩坑与经验**：例如忘记注意 `ja` 是无符号比较，或某处寄存器被函数调用覆盖
```

**为什么文字化建模远胜单纯截图**：截图只能定格某一瞬间的汇编像素，无法检索也无法直接复用；而把函数地址、输入约束、等价数学公式与反推脚本以结构化文本沉淀下来，不仅能在跨天（Day 1 → Day 2）续做时 10 秒恢复上下文，更是在真实漏洞审计与恶意软件分析报告中交付高质量结论的核心能力。

</details>

<!-- NEXT_STEP_NAV_START -->
---

> ⬅️ 上一课：[将基本逆向算法应用于 Bomb Lab 实战](./05-2013-day1-p5-intro-to-reing-software-applying-the-re-algor.md) ｜ 📖 [本课目录](./README.md) ｜ ➡️ 下一课：[构建 Bomb Lab 自动化答案文件与命令行输入机制剖析](./07-2013-day1-p7-intro-to-reing-software-creating-the-bomb-lab.md)
