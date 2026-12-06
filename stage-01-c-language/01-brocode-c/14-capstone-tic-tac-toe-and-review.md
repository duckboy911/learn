# 第 14 课：综合实战（井字棋）与 C 语言内存视角总结（Tic Tac Toe Game & C Memory Review）

> 📍 **当前位置**：[首页](../../README.md) › [🧭 通关向导](../../LEARNING-PATH.md) › [阶段 1](../README.md) › [1.1 C 语言指针、堆内存与过关实战](./README.md) › 第 14 / 15 课

> | 项目 | 内容 |
> | :--- | :--- |
> | **所属阶段** | [阶段 1：C 语言基础（指针与内存）](../README.md) |
> | **所属课程** | [1.1 C 语言完整入门与过关实战 — Bro Code C Programming](./README.md)（第 14 / 15 课） |
> | **原视频 / 课程直达链接** | [YouTube 原视频直达（从 03:44:51 开始）](https://www.youtube.com/watch?v=87SH2Cn0s9A&t=13491s) |
> | **时长 / 章节范围** | `03:44:51–04:05:19`（约 20 分钟，Bro Code C 全课综合实战项目 + 阶段 1 C 语言内存与逆向视角大总结） |
> | **前置知识** | 第 1–13 课全部内容（重点：第 4 课条件分支、第 5 课函数原型、第 6 课循环、第 7 课二维数组、第 10 课伪随机数、第 12 课指针与内存布局） |
> | **资料溯源与严谨度标注** | 基于 Bro Code《C Programming Full Course for free》公开章节大纲、原视频元数据与精确时间戳编写，忠实还原原课井字棋的 7 函数模块化架构，并针对真实环境补充输入防卡死与越界防护；文中所有 C 源码、运行输出及 `nm`/`size` 符号段实测均在本地 Linux x86-64（GCC 13.3.0，`-std=c11 -Wall -Wextra -Werror`）编译验证；逆向剖析与课后练习 3 采用等价教学示例，原视频逐帧演示请对照上方直达链接。 |

**本课涵盖的 Bro Code C 原视频精确时间戳小节列表**：
- `03:44:51` — `Tic Tac Toe game ⭕`（井字棋综合实战：全局二维棋盘、7 大核心函数、人机对弈主循环、胜负判定与重玩机制）

---

## 本节学习目标

完成本课实战编码与全阶段复盘后，你应当能够独立做到以下 4 点：

1. **完成端到端 C 语言小项目架构设计**：掌握如何将一个完整交互程序拆解为共享状态、函数原型（Prototypes）、外层重玩循环与内层回合状态机，写出无编译警告、防异常输入卡死的井字棋程序。
2. **彻底看穿全局与局部数据的内存归宿**：结合 `nm`、`size` 与取地址实测，准确指出一个 C 程序中函数代码、常量字符串、已初始化全局变量、未初始化全局数组、动态堆内存与局部变量分别位于 ELF 进程的哪个虚拟内存段。
3. **打通二维数组与反编译一维偏移的转换**：无需猜测即可将 C 源码中的 `board[row][col]` 与反编译器中常见的 `*(base + row * 3 + col)`（行优先展平偏移）互相还原。
4. **建立阶段 1 完整的“C 源码 ↔ 反编译伪代码”映射直觉**：能把第 1–13 课学过的类型、分支、循环、数组、结构体、位运算、指针与文件 I/O 串联起来，为第 15 课过关实战和阶段 2 汇编学习做好准备。

---

## 核心英文术语对照表

| 英文术语 | 中文含义 | 本课核心理解 |
| :--- | :--- | :--- |
| **Game Loop** | 游戏主循环 | 持续驱动“渲染画面 → 读取输入 → 更新状态 → 判定胜负”的循环控制结构 |
| **State Machine** | 状态机 | 程序依据有限个状态（对弈中、玩家胜、电脑胜、平局、重玩/退出）与事件规则进行流转的模型 |
| **Global Variable** | 全局变量 | 定义在所有函数外部的变量，整个程序生命周期内常驻 `.data` 或 `.bss` 段，可被任意函数读写 |
| **`.text` Segment** | 代码段 | 存放编译后的机器指令（如 `main`、`checkWinner`），运行时通常具有可读可执行（`R-X`）权限 |
| **`.rodata` Segment** | 只读数据段 | 存放字符串字面量与只读全局常量（如 `PLAYER`、`COMPUTER`），运行时只读不可写（`R--`） |
| **`.bss` Segment** | 未初始化数据段 | 存放未显式初始化（或初始化为 0）的全局/静态变量（如 `char board[3][3]`），加载时由内核清零 |
| **Row-Major Order** | 行优先存储 | C 语言存储多维数组的规则：先完整存放第 0 行全部元素，再紧接着存放第 1 行，内存完全连续 |
| **Sentinel Value** | 哨兵值 | 约定用来表示特殊状态的标记值；本课用空格字符 `' '`（ASCII `0x20`）表示“空棋格”与“尚无胜者” |
| **Input Validation** | 输入校验 | 检查用户输入的类型合法性与数值范围，防止非法字符引起死循环或数组越界破坏内存 |
| **Bounds Checking** | 边界检查 | 访问数组 `board[x][y]` 前验证 `0 <= x < 3` 且 `0 <= y < 3`，C 语言默认不做边界检查 |
| **Control Flow Graph (CFG)** | 控制流图 | 逆向工具（Ghidra / IDA）将函数拆解为基本块与跳转箭头的图形化视图，用于识别循环与分支 |
| **Virtual Address Space** | 虚拟地址空间 | 操作系统为每个运行中进程分配的独立内存视图，自低地址向高地址排布代码、数据、堆与栈 |

---

## 一、井字棋项目架构拆解：从规则到函数模块与状态机（03:44:51）

走到第 14 课，我们已经学完了 Bro Code C 语言课程的全部基础语法。原视频在收官阶段（`03:44:51–04:05:19`）并没有堆砌零散语法，而是带着读者把**全局变量、二维字符数组、函数原型、`for` / `while` / `do-while` 循环、条件分支、伪随机数与字符大小写转换**全部揉进一个经典的控制台人机井字棋（Tic Tac Toe）项目里。

在写第一行代码之前，先像工程师（同时也像逆向分析师）一样画出程序的**模块职责**与**控制流状态机**：

### 1.1 数据状态与 7 大核心函数分工

Bro Code 的经典设计采用“**共享全局棋盘 + 单一职责函数**”架构，全局只维护 3 个符号，其余操作全部由 7 个语义清晰的函数协作完成：

| 符号 / 函数原型 | 所属分类 | 核心职责 | 对全局 `board[3][3]` 的访问方式 |
| :--- | :--- | :--- | :--- |
| `char board[3][3];` | 全局可变状态 | 存储 3×3 棋盘的 9 个格子状态（`' '`、`'X'`、`'O'`） | 被全体函数共享读写 |
| `const char PLAYER = 'X';` / `COMPUTER = 'O';` | 全局只读常量 | 统一管理玩家与电脑棋子符号，避免代码里散落魔法字符 | 仅读取比较或写入棋盘 |
| `void resetBoard(void);` | 初始化函数 | 双层循环将棋盘全部 9 个格子重置为哨兵值 `' '` | **写（全部清为空格）** |
| `void printBoard(void);` | 视图渲染函数 | 按 3×3 网格排版打印当前棋盘状态 | **只读** |
| `int checkFreeSpaces(void);` | 状态统计函数 | 从 `9` 倒数，统计棋盘中尚有多少个 `' '` 空位 | **只读** |
| `void playerMove(void);` | 玩家输入函数 | 读取 1–3 行列号，转为 0–2 下标，校验合法性后写入 `'X'` | **读 + 写** |
| `void computerMove(void);` | 电脑 AI 函数 | 若存在空位，通过 `rand() % 3` 随机探测空位并写入 `'O'` | **读 + 写** |
| `char checkWinner(void);` | 规则裁判函数 | 依次检查 3 行、3 列、2 条对角线，返回胜者字符或 `' '` | **只读** |
| `void printWinner(char winner);` | 结果输出函数 | 根据最终 `winner` 打印获胜、失败或平局提示 | 不访问 `board` |

### 1.2 双层游戏主循环控制流图（CFG 视角）

在逆向分析游戏客户端或交互式命令行程序时，最核心的工作就是找到它的**主循环（Main Loop）**。本程序的 `main()` 包含一个非常标准的**双层嵌套循环**：
- **外层 `do-while` 循环**：控制“是否再来一局（Replay）”，至少执行 1 局；
- **内层 `while` 循环**：控制“单局人机轮流落子”，只要 `winner == ' '`（尚无胜者）且 `checkFreeSpaces() != 0`（棋盘未满），就不断交替执行玩家回合与电脑回合。

```mermaid
flowchart TD
    Start["程序启动: main() 初始化 srand(time(NULL))"] --> Reset["新局初始化: resetBoard() 清空 3x3 棋盘, winner = ' '"]
    Reset --> CheckLoop{"winner == ' ' 且 剩余空位大于 0 ?"}
    CheckLoop -- "否: 已分胜负或满盘" --> ShowFinal["printBoard() + printWinner(winner)"]
    CheckLoop -- "是: 进入新回合" --> PrintTurn["printBoard() 打印当前棋盘"]
    PrintTurn --> Player["playerMove() 读取并校验坐标, 落子 'X'"]
    Player --> CheckP{"checkWinner() != ' ' 或 剩余空位 == 0 ?"}
    CheckP -- "是: 玩家胜或平局" --> ShowFinal
    CheckP -- "否: 轮到电脑" --> Cpu["computerMove() 随机寻找空位, 落子 'O'"]
    Cpu --> CheckC{"checkWinner() != ' ' 或 剩余空位 == 0 ?"}
    CheckC -- "是: 电脑胜或平局" --> ShowFinal
    CheckC -- "否: 下一回合" --> CheckLoop
    ShowFinal --> Replay{"玩家输入 Y 再来一局 ?"}
    Replay -- "是 (Y)" --> Reset
    Replay -- "否 (其他键)" --> End["输出 Thanks for playing! 并 return 0"]
```

---

## 二、完整可复现代码实现与安全加固：`tic_tac_toe.c`

Bro Code 原视频为了在 20 分钟内聚焦核心逻辑，使用了最简化的 `scanf("%d", &x)` 与 `scanf("%c")` 清理回车。但在真实 Linux/GCC 环境下，如果用户手滑输入了字母（如 `abc`）或越界数字（如 `5`），极简代码会立刻陷入**死循环刷屏**或**越界写坏内存**。

下面这份 `tic_tac_toe.c` **完整保留了原视频的全部 7 个核心函数名、棋盘设计与对弈流程**，同时加入了一个小巧的辅助函数 `clearInputLine()`，将 `playerMove()` 升级为返回 `int` 以在遇到标准输入 `EOF` 时安全退出，并补充了 `scanf` 返回值与 `0–2` 数组边界检查，既忠于原课，又符合现代安全 C 编程标准。

### 2.1 完整源码（逐行中文注释）

将以下代码保存为 `tic_tac_toe.c`：

```c
#include <ctype.h>
#include <stdio.h>
#include <stdlib.h>
#include <time.h>

// 全局游戏状态：未显式初始化的全局数组默认位于 .bss 段
char board[3][3];
// 只读全局常量：通常位于 .rodata 段（也可能在编译优化后直接作为立即数内联）
const char PLAYER = 'X';
const char COMPUTER = 'O';

// 函数原型声明（与 Bro Code 原课结构保持一致；playerMove 返回 int 以便感知 EOF）
void resetBoard(void);
void printBoard(void);
int checkFreeSpaces(void);
int playerMove(void);
void computerMove(void);
char checkWinner(void);
void printWinner(char winner);
void clearInputLine(void);

int main(void) {
    char winner = ' ';
    char response = ' ';

    // 在程序入口初始化伪随机数种子（避免每局重复相同走法）
    srand((unsigned int)time(NULL));

    // 外层游戏重玩循环（支持一局结束后选择 Y/N 再来一局）
    do {
        winner = ' ';
        response = ' ';
        resetBoard();

        // 内层单局回合主循环：既没有胜者，又还有剩余空位时继续对弈
        while (winner == ' ' && checkFreeSpaces() != 0) {
            printBoard();

            if (!playerMove()) {
                printf("\nInput ended (EOF). Thanks for playing!\n");
                return 0; // 遇到 EOF（如 Ctrl+D 或管道结束）时安全退出
            }
            winner = checkWinner();
            if (winner != ' ' || checkFreeSpaces() == 0) {
                break; // 玩家刚落子就分出胜负或棋盘已满，立即结束本局
            }

            computerMove();
            winner = checkWinner();
            if (winner != ' ' || checkFreeSpaces() == 0) {
                break; // 电脑落子后分出胜负或棋盘已满，立即结束本局
            }
        }

        printBoard();
        printWinner(winner);

        printf("\nWould you like to play again? (Y/N): ");
        if (scanf(" %c", &response) != 1) {
            break; // 遇到 EOF 时安全退出
        }
        clearInputLine();
        response = (char)toupper((unsigned char)response);
    } while (response == 'Y');

    printf("Thanks for playing!\n");
    return 0;
}

// 辅助函数：清空标准输入缓冲区当前行剩余字符，防止残留 '\n' 或非法字符污染下次 scanf
void clearInputLine(void) {
    int ch;
    while ((ch = getchar()) != '\n' && ch != EOF) {
        // 丢弃本行多余输入
    }
}

// 1. 重置 3x3 棋盘，将全部 9 个格子填充为空格哨兵值 ' '
void resetBoard(void) {
    for (int i = 0; i < 3; i++) {
        for (int j = 0; j < 3; j++) {
            board[i][j] = ' ';
        }
    }
}

// 2. 在终端打印当前 3x3 棋盘的网格画面
void printBoard(void) {
    printf(" %c | %c | %c \n", board[0][0], board[0][1], board[0][2]);
    printf("---|---|---\n");
    printf(" %c | %c | %c \n", board[1][0], board[1][1], board[1][2]);
    printf("---|---|---\n");
    printf(" %c | %c | %c \n", board[2][0], board[2][1], board[2][2]);
    printf("\n");
}

// 3. 统计棋盘中还剩多少个空格，用于判断是否平局或能否继续落子
int checkFreeSpaces(void) {
    int freeSpaces = 9;

    for (int i = 0; i < 3; i++) {
        for (int j = 0; j < 3; j++) {
            if (board[i][j] != ' ') {
                freeSpaces--;
            }
        }
    }
    return freeSpaces;
}

// 4. 玩家回合：读取 1~3 的行列号，转换为 0~2 数组下标并校验越界与占格
// 正常落子返回 1；若遇到标准输入 EOF（或流错误）返回 0，防止死循环
int playerMove(void) {
    int x = 0;
    int y = 0;

    do {
        int rc;

        printf("Enter row #(1-3): ");
        rc = scanf("%d", &x);
        if (rc == EOF) {
            return 0; // 遇到 EOF（Ctrl+D 或管道结束）时安全通知调用方退出
        }
        if (rc != 1) {
            printf("Invalid input! Please enter a number between 1 and 3.\n");
            clearInputLine();
            continue;
        }
        clearInputLine();
        x--; // 将人类习惯的 1~3 映射为 C 数组下标 0~2

        printf("Enter column #(1-3): ");
        rc = scanf("%d", &y);
        if (rc == EOF) {
            return 0;
        }
        if (rc != 1) {
            printf("Invalid input! Please enter a number between 1 and 3.\n");
            clearInputLine();
            continue;
        }
        clearInputLine();
        y--; // 将 1~3 映射为 0~2

        // 边界防御：严防越界读写破坏全局 .bss 内存
        if (x < 0 || x >= 3 || y < 0 || y >= 3) {
            printf("Out of range! Row and column must be 1-3.\n");
            continue;
        }

        if (board[x][y] != ' ') {
            printf("Invalid move! That space is already taken.\n");
        } else {
            board[x][y] = PLAYER;
            return 1;
        }
    } while (1);
}

// 5. 电脑回合：随机生成合法的空坐标并落子 'O'
void computerMove(void) {
    int x;
    int y;

    // 关键防御：只有在棋盘仍有空位时才进入随机探测循环，否则会死循环卡死
    if (checkFreeSpaces() > 0) {
        do {
            x = rand() % 3;
            y = rand() % 3;
        } while (board[x][y] != ' ');

        board[x][y] = COMPUTER;
    }
}

// 6. 胜负判定：依次检查 3 行、3 列、2 条对角线；无人获胜返回空格 ' '
char checkWinner(void) {
    // 检查 3 条横行
    for (int i = 0; i < 3; i++) {
        if (board[i][0] != ' ' &&
            board[i][0] == board[i][1] &&
            board[i][0] == board[i][2]) {
            return board[i][0];
        }
    }
    // 检查 3 条纵列
    for (int i = 0; i < 3; i++) {
        if (board[0][i] != ' ' &&
            board[0][i] == board[1][i] &&
            board[0][i] == board[2][i]) {
            return board[0][i];
        }
    }
    // 检查主对角线（左上 -> 右下）
    if (board[0][0] != ' ' &&
        board[0][0] == board[1][1] &&
        board[0][0] == board[2][2]) {
        return board[0][0];
    }
    // 检查副对角线（右上 -> 左下）
    if (board[0][2] != ' ' &&
        board[0][2] == board[1][1] &&
        board[0][2] == board[2][0]) {
        return board[0][2];
    }

    return ' '; // 哨兵值：尚未分出胜负
}

// 7. 根据胜负状态输出最终提示
void printWinner(char winner) {
    if (winner == PLAYER) {
        printf("YOU WIN!\n");
    } else if (winner == COMPUTER) {
        printf("YOU LOSE!\n");
    } else {
        printf("IT'S A TIE!\n");
    }
}
```

### 2.2 编译与实测运行输出

使用严格警告选项编译，确保零警告通过：

```bash
gcc -std=c11 -Wall -Wextra -Werror tic_tac_toe.c -o tic_tac_toe
./tic_tac_toe
```

以下为本地实测运行过程（依次故意测试了非数字输入 `abc`、越界列号 `5`，随后依次落子 `(1,1)`、`(2,2)`、`(3,3)` 主对角线获胜，最后输入 `n` 退出；由于电脑走法是伪随机的，你的终端里 `'O'` 的位置可能不同）：

```text
   |   |   
---|---|---
   |   |   
---|---|---
   |   |   

Enter row #(1-3): abc
Invalid input! Please enter a number between 1 and 3.
Enter row #(1-3): 1
Enter column #(1-3): 5
Out of range! Row and column must be 1-3.
Enter row #(1-3): 1
Enter column #(1-3): 1
 X |   |   
---|---|---
 O |   |   
---|---|---
   |   |   

Enter row #(1-3): 2
Enter column #(1-3): 2
 X |   |   
---|---|---
 O | X |   
---|---|---
   | O |   

Enter row #(1-3): 3
Enter column #(1-3): 3
 X |   |   
---|---|---
 O | X |   
---|---|---
   | O | X 

YOU WIN!

Would you like to play again? (Y/N): n
Thanks for playing!
```

> [!WARNING]
> **控制台 C 小游戏里最常见的 3 个致命坑（也是真实漏洞挖掘的高发区）**
> 1. **未检查 `scanf("%d", &x)` 返回值引发死循环**：如果用户敲入字母 `a`，`scanf` 匹配整数失败后会返回 `0`，并把 `'a'` **原封不动留在输入缓冲区里**。下一次循环再次调用 `scanf("%d")` 又撞到 `'a'`，瞬间无限死循环。正确做法永远是先判断 `scanf(...) == EOF`（遇到 `Ctrl+D` 或管道结束时及时退出）及 `!= 1`，并用 `clearInputLine()` 清空残余行。
> 2. **缺少数组边界校验导致 `.bss` 越界写（Out-of-Bounds Write）**：假如跳过 `if (x < 0 || x >= 3 || y < 0 || y >= 3)`，用户输入行 `1`、列 `20`，程序就会算出 `board[0][19]` 并把 `'X'`（`0x58`）直接写到距 `board` 首地址偏移 `+19` 字节（即越出 9 字节数组末尾 10 字节）处的相邻内存里！在真实 C 软件中，这就是典型的**数组越界写漏洞（CWE-787）**。
> 3. **未判空就调用 `computerMove()` 导致死锁**：棋盘 9 格全满时，`do { ... } while (board[x][y] != ' ');` 永远找不到空格，CPU 占用会飙升到 100% 且程序假死。因此在 `computerMove()` 入口保留 `if (checkFreeSpaces() > 0)` 是必须的防御底线。

---

## 三、深入内存视角剖析井字棋：变量住在进程哪里？

学完语法只是写代码的第一步；作为逆向学习者，我们必须问一个更底层的问题：**刚刚编译出来的 `./tic_tac_toe` 加载进内存运行时，它的 9 个函数、2 个常量、全局棋盘 `board[3][3]` 和局部变量 `winner` 分别住在哪里？**

### 3.1 用 `nm` 和 `size` 直接透视 ELF 符号段

Linux 自带的 Binutils 工具集里，`nm` 可以列出可执行文件中的符号表及其归属段，`size` 可以汇总各段大小。让我们直接对刚才编译出的 `tic_tac_toe` 运行这两条命令：

```bash
nm -n tic_tac_toe | grep -E ' (T|R|B|D) (main|clearInputLine|resetBoard|printBoard|checkFreeSpaces|playerMove|computerMove|checkWinner|printWinner|PLAYER|COMPUTER|board)$'
size tic_tac_toe
```

本地 GCC 13.3.0 实测输出如下：

```text
0000000000001269 T main
00000000000013a8 T clearInputLine
00000000000013cc T resetBoard
0000000000001424 T printBoard
00000000000014f3 T checkFreeSpaces
000000000000155b T playerMove
000000000000171c T computerMove
00000000000017eb T checkWinner
00000000000019b6 T printWinner
0000000000002008 R PLAYER
0000000000002009 R COMPUTER
0000000000004018 B board
   text    data     bss     dec     hex filename
   4848     672      24    5544    15a8 tic_tac_toe
```

盯紧中间那一列单字母标记——它们就是逆向工程的“藏宝图”：
- **`T`（`.text` 代码段）**：从偏移 `0x1269` 到 `0x19b6`，9 个函数按编译顺序紧挨着排布在可执行代码页里。
- **`R`（`.rodata` 只读数据段）**：`PLAYER`（`0x2008`）与 `COMPUTER`（`0x2009`）恰好相隔 1 字节，落在只读页面，试图强行通过指针改写它们会触发段错误（`SIGSEGV`）。
- **`B`（`.bss` 未初始化数据段）**：`board` 位于 `0x4018`，占据 9 字节，在磁盘 ELF 文件中不占实际存储空间，程序启动时由操作系统自动分配并清零。

> [!TIP]
> **逆向视角衔接 1：从 `nm` 分段直接看透“外挂改内存”与“CrackMe 爆破”的本质**
> 理解了 `T` / `R` / `B` 三段分工后，你其实已经掌握了游戏安全与二进制破解的两大经典思路：
> - **修改可写数据（内存扫描 / 外挂原理）**：`board` 位于可写 `.bss` 段（`B`）。如果在调试器或内存修改器里直接将 `board` 首址开始的连续 3 个字节覆写为 `0x58 0x58 0x58`（三个 `'X'`），下一瞬调用 `checkWinner()` 玩家就会直接获胜。
> - **修改代码逻辑（Patch / 爆破原理）**：`checkWinner()` 位于 `.text` 段（`T`）。逆向分析定位到 `.rodata` 中 `"YOU WIN!"` 字符串的交叉引用（XREF），顺藤摸瓜找到 `checkWinner()`，只需修改其返回指令让它无条件返回 `0x58`（`'X'`），无论棋盘怎么下都会弹出 `"YOU WIN!"`。另外，本程序采用 `srand(time(NULL))` 作为随机种子——在逆向与安全审计中这是典型的**弱伪随机数指纹**，攻击者只要获知启动时的秒级时间戳，就能 100% 预测电脑的每一步落子。

### 3.2 实测运行态虚拟地址空间与二维数组行优先展平

为了亲眼验证“低地址到高地址的内存分区”以及“二维数组在内存里根本不是方格、而是一条直线”，我们编写一个轻量探针程序 `ttt_memory_probe.c`：

```c
#include <stdint.h>
#include <stdio.h>
#include <stdlib.h>

// .bss 段：未初始化全局数组（默认全 0）
char board[3][3];
// .data 段：已初始化全局可变变量
int roundCounter = 1;
// .rodata 段：全局只读常量（取地址可观察到其落在只读数据段）
const char PLAYER = 'X';
const char COMPUTER = 'O';

static void sampleHelper(void) {
    // 仅用于观察代码段 (.text) 中函数地址的位置
}

int main(void) {
    // 栈区 (Stack)：函数局部变量
    char winner = ' ';
    int localRow = 1;
    int localCol = 2;

    // 堆区 (Heap)：动态分配内存
    char *heapHistory = (char *)malloc(9 * sizeof(char));
    if (heapHistory == NULL) {
        return 1;
    }

    // 填充棋盘便于观察行优先展平布局
    char fill = '1';
    for (int i = 0; i < 3; i++) {
        for (int j = 0; j < 3; j++) {
            board[i][j] = fill++;
        }
    }

    printf("=== 1. 进程五大内存区域地址实测（从低地址到高地址） ===\n");
    printf("[.text  代码段] sampleHelper 函数入口 : %p\n", (void *)(uintptr_t)sampleHelper);
    printf("[.rodata只读段] PLAYER 常量地址       : %p (值='%c')\n", (const void *)&PLAYER, PLAYER);
    printf("[.rodata只读段] 字符串字面量地址      : %p\n", (const void *)"YOU WIN!");
    printf("[.data  数据段] roundCounter 全局变量 : %p (值=%d)\n", (void *)&roundCounter, roundCounter);
    printf("[.bss   未初段] board[3][3] 首地址    : %p (总大小=%zu 字节)\n", (void *)board, sizeof(board));
    printf("[Heap   堆区  ] heapHistory 动态指针  : %p\n", (void *)heapHistory);
    printf("[Stack  栈区  ] winner 局部变量       : %p\n", (void *)&winner);

    printf("\n=== 2. 二维数组 board[3][3] 的行优先连续内存验证 ===\n");
    char *flatPtr = &board[0][0]; // 展平为一维字节指针（模拟反编译器视角）
    for (int r = 0; r < 3; r++) {
        for (int c = 0; c < 3; c++) {
            int offset = r * 3 + c;
            printf("board[%d][%d] = '%c' | 地址=%p | 相对首址偏移=+%d | *(flatPtr+%d)='%c'\n",
                   r, c, board[r][c], (void *)&board[r][c], offset, offset, *(flatPtr + offset));
        }
    }

    printf("\n验证定位公式: board[%d][%d] == *(flatPtr + %d * 3 + %d) -> '%c' == '%c'\n",
           localRow, localCol, localRow, localCol,
           board[localRow][localCol], *(flatPtr + localRow * 3 + localCol));

    free(heapHistory);
    return 0;
}
```

编译运行并观察实测输出（注：由于 Linux 启用了地址空间随机化 ASLR，每次运行的具体高位基址都会变化，但各段由低到高的相对顺序和数组字节偏移完全恒定）：

```bash
gcc -std=c11 -Wall -Wextra -Werror ttt_memory_probe.c -o ttt_memory_probe
./ttt_memory_probe
```

```text
=== 1. 进程五大内存区域地址实测（从低地址到高地址） ===
[.text  代码段] sampleHelper 函数入口 : 0x60df1f7f61c9
[.rodata只读段] PLAYER 常量地址       : 0x60df1f7f7008 (值='X')
[.rodata只读段] 字符串字面量地址      : 0x60df1f7f70d6
[.data  数据段] roundCounter 全局变量 : 0x60df1f7f9010 (值=1)
[.bss   未初段] board[3][3] 首地址    : 0x60df1f7f9020 (总大小=9 字节)
[Heap   堆区  ] heapHistory 动态指针  : 0x60df59ea82a0
[Stack  栈区  ] winner 局部变量       : 0x7ffe4974935a

=== 2. 二维数组 board[3][3] 的行优先连续内存验证 ===
board[0][0] = '1' | 地址=0x60df1f7f9020 | 相对首址偏移=+0 | *(flatPtr+0)='1'
board[0][1] = '2' | 地址=0x60df1f7f9021 | 相对首址偏移=+1 | *(flatPtr+1)='2'
board[0][2] = '3' | 地址=0x60df1f7f9022 | 相对首址偏移=+2 | *(flatPtr+2)='3'
board[1][0] = '4' | 地址=0x60df1f7f9023 | 相对首址偏移=+3 | *(flatPtr+3)='4'
board[1][1] = '5' | 地址=0x60df1f7f9024 | 相对首址偏移=+4 | *(flatPtr+4)='5'
board[1][2] = '6' | 地址=0x60df1f7f9025 | 相对首址偏移=+5 | *(flatPtr+5)='6'
board[2][0] = '7' | 地址=0x60df1f7f9026 | 相对首址偏移=+6 | *(flatPtr+6)='7'
board[2][1] = '8' | 地址=0x60df1f7f9027 | 相对首址偏移=+7 | *(flatPtr+7)='8'
board[2][2] = '9' | 地址=0x60df1f7f9028 | 相对首址偏移=+8 | *(flatPtr+8)='9'

验证定位公式: board[1][2] == *(flatPtr + 1 * 3 + 2) -> '6' == '6'
```

### 3.3 进程虚拟内存布局与 `board[3][3]` 物理排布总图

把上面的实测数据画成一张高信息密度的 ASCII 内存地图，今后你在 GDB、x64dbg、Cheat Engine 或 Ghidra 里看到的每一个十六进制地址，都会瞬间落进这张图里：

```text
高地址 (0x7ffe...)
+-------------------------------------------------------------------+
|  Stack 栈区（向下增长 ↓，函数调用创建栈帧，返回自动销毁）             |
|    winner = ' '      @ 0x7ffe4974935a                             |
|    localRow, localCol, playerMove() 中的 x, y                      |
+-------------------------------------------------------------------+
|                        （未映射虚拟内存空洞）                       |
+-------------------------------------------------------------------+
|  Heap  堆区（向上增长 ↑，malloc/calloc 手动申请，free 释放）        |
|    heapHistory[9]    @ 0x60df59ea82a0                             |
+-------------------------------------------------------------------+
|  .bss  未初始化全局/静态区（读写 RW-，加载时内核自动清零）           |
|    board[3][3]       @ 0x60df1f7f9020 (连续 9 字节，见下方展开图)   |
+-------------------------------------------------------------------+
|  .data 已初始化全局/静态区（读写 RW-）                              |
|    roundCounter = 1  @ 0x60df1f7f9010                             |
+-------------------------------------------------------------------+
|  .rodata 只读数据段（只读 R--，写入会触发 SIGSEGV）                  |
|    PLAYER = 'X'      @ 0x60df1f7f7008                             |
|    "YOU WIN!\0"      @ 0x60df1f7f70d6                             |
+-------------------------------------------------------------------+
|  .text 代码段（可读可执行 R-X，存放所有函数的机器指令）              |
|    main, resetBoard, playerMove, checkWinner, printWinner ...     |
+-------------------------------------------------------------------+
低地址 (0x60df...)

------------------- board[3][3] 在 .bss 段的真实线性排布 -------------------
逻辑 3x3 网格                内存中真实的连续 9 字节（行优先 Row-Major）
+---+---+---+
| 1 | 2 | 3 |  第 0 行       偏移:  +0   +1   +2   +3   +4   +5   +6   +7   +8
+---+---+---+               +----+----+----+----+----+----+----+----+----+
| 4 | 5 | 6 |  第 1 行  ==>  | '1'| '2'| '3'| '4'| '5'| '6'| '7'| '8'| '9'|
+---+---+---+               +----+----+----+----+----+----+----+----+----+
| 7 | 8 | 9 |  第 2 行       |<--- 第 0 行 --->|<--- 第 1 行 --->|<--- 第 2 行 --->|
+---+---+---+
任意元素定位公式: &board[r][c] == (char *)board + (r * 3 + c) * sizeof(char)
```

> [!TIP]
> **逆向视角衔接 2：为什么 Ghidra 反编译经常“看不出”二维数组？**
> 机器码里并没有 `board[r][c]` 这种语法糖，只有基址加偏移计算！如果编译后的二进制被剥离了调试符号（Stripped Binary），Ghidra 往往只会把 `board` 识别为一个全局字节数组 `DAT_00104018`，并把 `board[i][0] == board[i][1]` 反编译成类似 `(&DAT_00104018)[i * 3] == (&DAT_00104018)[i * 3 + 1]` 的形式。只要你在反编译代码里看到**“下标乘以固定常数 `N` 再加偏移”**，就应当立刻反应过来：这是一个每行宽度为 `N` 字节的二维数组或结构体数组！

---

## 四、阶段 1 全景复盘：C 语言语法到反编译伪代码映射总表

走到第 14 课，我们已经完整跨越了《阶段 1：C 语言基础（指针与内存）》的全部语法积木。本阶段的终极目标**不是刷算法竞赛题，而是让你在阶段 3 打开 Ghidra / IDA 时，一眼把满屏机器恢复的 C 伪代码看成亲切的人话**。

下面这张**阶段 1 全景映射速查表**，将第 1–13 课的核心语法、内存本质与反编译器里的真实模样一次性串成知识闭环：

| 你写下的 C 源码（对应课节） | 底层内存 / 机器执行本质 | Ghidra / IDA 反编译伪代码常见线索 | 逆向关注重点 |
| :--- | :--- | :--- | :--- |
| **变量类型与有/无符号**（第 2–3 课） | 仅区分位宽（1/2/4/8 字节）与补码解释方式 | `char` / `byte`、`int` / `uint`、`long` / `ulong`、`undefined4` | 整数溢出、有符号负数绕过长度检查（如 `len < 10` 被 `-1` 绕过） |
| **`if / else` 与 `switch`**（第 4 课） | 条件比较 + 跳转指令；密集 `switch` 生成跳转表（Jump Table） | 嵌套 `if (...) goto LAB_xxx;` 或 `switch(uVar1) { case 0: ... }` | 识别授权校验分支、命令分发器（恶意软件 C2 指令路由） |
| **函数调用与栈帧**（第 5 课） | 参数入寄存器/栈，局部变量分配在栈帧，返回值放 `RAX/EAX` | `FUN_00101269(int param_1, long param_2)` + `local_18` | 关注 `return` 返回值是否充当错误码或校验布尔值（`0`/`1`） |
| **循环与 C 字符串**（第 6 课） | 向低地址回跳的边（Back-Edge）；字符串以 `0x00` 结尾 | `while (cVar1 != '\0')`、`strcmp(local_28, "secret")` | 字符串常位于 `.rodata`，是逆向定位关键逻辑的头号突破口 |
| **一维/二维数组与排序**（第 7–8 课） | 连续同类型内存块；数组传参退化为首元素指针 | `*(int *)(param_1 + i * 4)`、`base[row * 3 + col]` | 步长（Stride）暴露元素大小；三步交换暴露排序或 RC4 调度 |
| **`struct` 与 `enum`**（第 9 课） | 按字段顺序连续排布 + **内存对齐填充字节（Padding）**；枚举编译后消失为纯整数 | `*(int *)(param_1 + 0x10)`、`if (state == 2)` | 根据偏移量重建结构体定义（Struct Recovery），大幅提升反编译可读性 |
| **伪随机数与位运算**（第 10–11 课） | `srand(time(0))` 线性同余/状态数组；CPU 单周期指令 `AND`/`OR`/`XOR`/`SHL`/`SHR` | `bVar1 ^ 0x5a`、`(uVar1 >> 4) & 0xf`、`uVar2 << 3` | **位运算高频出现 = 极大概率在看加密/解码/混淆/校验和或权限位掩码** |
| **指针、堆内存与小端序**（第 12 课） | 指针即 8 字节（x64）虚拟地址；`malloc`/`free` 管理堆块；x86-64 为**小端序** | `pvVar1 = malloc(0x20);`、整数 `0x41424344` 在内存里排作 `"DCBA"` | 警惕悬垂指针（UAF）、双重释放（Double Free）与栈缓冲区溢出 |
| **文件读写 `FILE *`**（第 13 课） | 封装系统调用 `open/read/write/close` 的缓冲流对象 | `fopen("config.bin", "rb")`、`fread(buf, 1, 0x40, fp)` | 追踪配置文件、许可证密钥文件（License Key）或恶意载荷落盘路径 |

> [!TIP]
> **逆向视角衔接 3：面对陌生反编译代码的“黄金三步读码法”（直通第 15 课）**
> 下一课（第 15 课）就是阶段 1 的压轴过关实战，你将亲手编译一个带异或加密的密码校验程序并用 `strings`/`objdump` 初步拆解它。今后每当你打开一份未知的二进制反编译伪代码，都可以按以下三步破局：
> 1. **先找锚点（Strings & Globals）**：优先搜索 `.rodata` 里的人类可读提示语（如 `"YOU WIN!"`、`"Access Granted"`）和 `.bss`/`.data` 全局缓冲区，顺着交叉引用直达核心函数；
> 2. **再修类型与改名（Rename & Retype）**：先搞清 `param_1` 是整型指针还是二维字符数组，把 `iVar1`、`DAT_00104018` 重命名为 `row`、`board`，代码瞬间清晰一半；
> 3. **最后梳控制流（CFG & Algorithms）**：剥离打印和错误处理分支，只留核心循环、比较与位运算公式，把业务/加密逻辑完整翻译回数学表达。

---

## 课后动手小练习

### 练习 1：工程重构——消除全局变量，把 `board` 放回栈帧

**题目要求**：
在大型工程或可重入（Re-entrant）库代码中，使用全局变量 `char board[3][3]` 会导致无法同时运行两盘井字棋。请你把 `board[3][3]` 改为 `main()` 内部的**栈局部变量** `localBoard[3][3]`，并编写 `resetBoardLocal`、`printBoardLocal`、`checkWinnerLocal` 三个函数，通过参数把二维数组传进去（提示：二维数组作为形参时，`char board[3][3]` 会退化为行指针 `char (*board)[3]`，**列数 `[3]` 必须显式写明**）。打印 `localBoard` 的首地址，验证它确实从 `.bss` 搬到了 `Stack` 栈区。

<details>
<summary>点击查看参考答案与解析</summary>

完整可编译参考代码（`ex1_local_board.c`）：

```c
#include <stdio.h>

#define BOARD_SIZE 3

// 二维数组作为形参时，char board[3][3] 等价于 char (*board)[3]（指向含 3 个 char 数组的指针）
void resetBoardLocal(char board[BOARD_SIZE][BOARD_SIZE]) {
    for (int i = 0; i < BOARD_SIZE; i++) {
        for (int j = 0; j < BOARD_SIZE; j++) {
            board[i][j] = ' ';
        }
    }
}

void printBoardLocal(const char board[BOARD_SIZE][BOARD_SIZE]) {
    for (int i = 0; i < BOARD_SIZE; i++) {
        printf(" %c | %c | %c \n", board[i][0], board[i][1], board[i][2]);
        if (i < BOARD_SIZE - 1) {
            printf("---|---|---\n");
        }
    }
}

char checkWinnerLocal(const char board[BOARD_SIZE][BOARD_SIZE]) {
    for (int i = 0; i < BOARD_SIZE; i++) {
        if (board[i][0] != ' ' && board[i][0] == board[i][1] && board[i][0] == board[i][2]) {
            return board[i][0];
        }
        if (board[0][i] != ' ' && board[0][i] == board[1][i] && board[0][i] == board[2][i]) {
            return board[0][i];
        }
    }
    if (board[0][0] != ' ' && board[0][0] == board[1][1] && board[0][0] == board[2][2]) {
        return board[0][0];
    }
    if (board[0][2] != ' ' && board[0][2] == board[1][1] && board[0][2] == board[2][0]) {
        return board[0][2];
    }
    return ' ';
}

int main(void) {
    // 棋盘现在位于 main() 的栈帧上，不再依赖全局 .bss 变量
    char localBoard[BOARD_SIZE][BOARD_SIZE];

    resetBoardLocal(localBoard);
    localBoard[0][0] = 'X';
    localBoard[1][1] = 'X';
    localBoard[2][2] = 'X';
    localBoard[0][2] = 'O';
    localBoard[2][0] = 'O';

    printf("局部变量棋盘地址（栈区）: %p\n", (void *)localBoard);
    printBoardLocal(localBoard);
    printf("胜者判定结果: '%c'\n", checkWinnerLocal(localBoard));

    return 0;
}
```

编译运行与实测输出：

```bash
gcc -std=c11 -Wall -Wextra -Werror ex1_local_board.c -o ex1_local_board && ./ex1_local_board
```

```text
局部变量棋盘地址（栈区）: 0x7ffe05d64f5f
 X |   | O 
---|---|---
   | X |   
---|---|---
 O |   | X 
胜者判定结果: 'X'
```

**解析**：
1. 观察地址 `0x7ffe...`，可见棋盘已经从 `.bss` 段（`0x60df...`）迁移到了高地址的栈帧内。
2. 为什么传参时可以省略第一维 `board[][3]`，却**绝对不能**省略第二维 `board[][]`？因为编译器生成寻址公式 `base + row * COL + col` 时，必须知道每一行的步长 `COL = 3` 才能算出下一行从哪一字节开始！

</details>

---

### 练习 2：AI 策略升级——给电脑加上“一步制胜”与“紧急堵截”

**题目要求**：
原版 `computerMove()` 只会盲目随机落子，显得很笨。请你结合第 12 课的**输出型指针参数（`int *outRow, int *outCol`）**，编写一个 `findWinningMove()` 辅助函数和 `smartComputerMove()`：
1. 优先级 1（进攻）：如果存在某个空位让电脑落子 `'O'` 后立即获胜，直接落在该格；
2. 优先级 2（防守）：否则，如果存在某个空位让玩家下一步落 `'X'` 就会获胜，电脑立刻抢占该格进行堵截；
3. 优先级 3（兜底）：优先占据中心 `(1, 1)`，若已被占则随机落空位。

<details>
<summary>点击查看参考答案与解析</summary>

完整可编译测试代码（`ex2_smart_ai.c`）：

```c
#include <stdio.h>
#include <stdlib.h>

const char PLAYER = 'X';
const char COMPUTER = 'O';

char checkWinnerBoard(const char board[3][3]) {
    for (int i = 0; i < 3; i++) {
        if (board[i][0] != ' ' && board[i][0] == board[i][1] && board[i][0] == board[i][2]) {
            return board[i][0];
        }
        if (board[0][i] != ' ' && board[0][i] == board[1][i] && board[0][i] == board[2][i]) {
            return board[0][i];
        }
    }
    if (board[0][0] != ' ' && board[0][0] == board[1][1] && board[0][0] == board[2][2]) {
        return board[0][0];
    }
    if (board[0][2] != ' ' && board[0][2] == board[1][1] && board[0][2] == board[2][0]) {
        return board[0][2];
    }
    return ' ';
}

// 尝试为指定棋子 target 查找“一步制胜”的坐标；找到则写入 *outRow / *outCol 并返回 1
int findWinningMove(char board[3][3], char target, int *outRow, int *outCol) {
    for (int r = 0; r < 3; r++) {
        for (int c = 0; c < 3; c++) {
            if (board[r][c] == ' ') {
                board[r][c] = target; // 试探落子
                if (checkWinnerBoard(board) == target) {
                    board[r][c] = ' '; // 还原棋盘，仅返回坐标
                    *outRow = r;
                    *outCol = c;
                    return 1;
                }
                board[r][c] = ' '; // 撤销试探
            }
        }
    }
    return 0;
}

// 升级版电脑 AI：优先级 1 自己一步赢 -> 优先级 2 堵截玩家一步赢 -> 优先级 3 占中心/随机
void smartComputerMove(char board[3][3]) {
    int r = -1;
    int c = -1;

    // 1. 进攻：寻找电脑直接获胜的落点
    if (findWinningMove(board, COMPUTER, &r, &c)) {
        board[r][c] = COMPUTER;
        printf("[AI 决策] 进攻制胜，落子 (%d, %d)\n", r, c);
        return;
    }

    // 2. 防守：若玩家下一步能赢，立即抢占该格进行堵截
    if (findWinningMove(board, PLAYER, &r, &c)) {
        board[r][c] = COMPUTER;
        printf("[AI 决策] 紧急堵截玩家，落子 (%d, %d)\n", r, c);
        return;
    }

    // 3. 兜底：优先占中心，否则随机找空格
    if (board[1][1] == ' ') {
        board[1][1] = COMPUTER;
        printf("[AI 决策] 抢占中心位 (1, 1)\n");
        return;
    }
    do {
        r = rand() % 3;
        c = rand() % 3;
    } while (board[r][c] != ' ');
    board[r][c] = COMPUTER;
    printf("[AI 决策] 随机落子 (%d, %d)\n", r, c);
}

int main(void) {
    // 场景 A：玩家第一行已有两个 X，电脑必须堵截 (0, 2)
    char boardA[3][3] = {
        {'X', 'X', ' '},
        {' ', 'O', ' '},
        {' ', ' ', ' '}
    };
    printf("--- 场景 A（测试防守堵截） ---\n");
    smartComputerMove(boardA);
    printf("落子后 boardA[0][2] = '%c'\n\n", boardA[0][2]);

    // 场景 B：玩家和电脑都差一步赢，电脑应优先选择自己直接获胜的 (2, 2)
    char boardB[3][3] = {
        {'X', 'X', ' '},
        {' ', ' ', ' '},
        {'O', 'O', ' '}
    };
    printf("--- 场景 B（测试进攻优先于防守） ---\n");
    smartComputerMove(boardB);
    printf("落子后 boardB[2][2] = '%c'，当前胜者 = '%c'\n",
           boardB[2][2], checkWinnerBoard(boardB));

    return 0;
}
```

编译运行与实测输出：

```bash
gcc -std=c11 -Wall -Wextra -Werror ex2_smart_ai.c -o ex2_smart_ai && ./ex2_smart_ai
```

```text
--- 场景 A（测试防守堵截） ---
[AI 决策] 紧急堵截玩家，落子 (0, 2)
落子后 boardA[0][2] = 'O'

--- 场景 B（测试进攻优先于防守） ---
[AI 决策] 进攻制胜，落子 (2, 2)
落子后 boardB[2][2] = 'O'，当前胜者 = 'O'
```

**解析**：
- 这里的 `findWinningMove()` 运用了经典的**试探-回溯（Try & Undo）**思路，并通过两个指针形参 `int *outRow, int *outCol` 一次性带回两个返回值（C 语言函数只能 `return` 单一值，使用指针输出参数正是 Win32 API 与 Linux C 库最常见的习惯写法）。

</details>

---

### 练习 3：逆向审计实战——读懂 Ghidra 风格伪代码并挖出逻辑漏洞

**题目要求**：
下面是一段模仿 Ghidra 反编译风格编写的教学示例伪代码（符号名已剥离，二维棋盘被反编译器展平为 `char *param_1`）：

```c
char FUN_00101420(char *param_1) {
    int iVar1;

    for (iVar1 = 0; iVar1 < 3; iVar1 = iVar1 + 1) {
        if ((param_1[iVar1 * 3] != ' ') &&
            (param_1[iVar1 * 3] == param_1[iVar1 * 3 + 1]) &&
            (param_1[iVar1 * 3] == param_1[iVar1 * 3 + 2])) {
            return param_1[iVar1 * 3];
        }
    }
    for (iVar1 = 0; iVar1 < 3; iVar1 = iVar1 + 1) {
        if ((param_1[iVar1] != ' ') &&
            (param_1[iVar1] == param_1[iVar1 + 3]) &&
            (param_1[iVar1] == param_1[iVar1 + 6])) {
            return param_1[iVar1];
        }
    }
    if ((param_1[0] != ' ') && (param_1[0] == param_1[4]) && (param_1[0] == param_1[8])) {
        return param_1[0];
    }
    if ((param_1[2] != ' ') && (param_1[2] == param_1[4]) && (param_1[2] == param_1[8])) {
        return param_1[2];
    }
    return ' ';
}
```

请运用本课学到的**行优先展平偏移公式**，回答以下 3 个问题：
1. 这个函数的原始语义是什么？`param_1` 与 `iVar1` 分别对应什么变量？
2. 第二个 `for` 循环里的 `param_1[iVar1]`、`param_1[iVar1 + 3]`、`param_1[iVar1 + 6]` 对应 3×3 棋盘的哪一部分？
3. 函数末尾隐藏了**一处严重的逻辑漏洞（Logic Bug）**！请指出具体错在哪一行、为什么会错，以及这会导致哪两种反常后果？

<details>
<summary>点击查看参考答案与解析</summary>

1. **函数与变量还原**：
   - `FUN_00101420` 原本就是井字棋的胜负判定函数 `checkWinner`；
   - `param_1` 是展平后的 3×3 棋盘首地址（`&board[0][0]`）；
   - `iVar1` 是循环下标计数器 `i`（范围 `0..2`）。
2. **第二个 `for` 循环的几何含义**：
   - 由于每行宽度为 3 字节，偏移 `+0`、`+3`、`+6` 分别落在第 0 行、第 1 行、第 2 行的**同一列 `iVar1`** 上，即 `board[0][i]`、`board[1][i]`、`board[2][i]`，因此该循环在检查 **3 条纵列**。
3. **隐藏的逻辑漏洞定位**：
   - 漏洞藏在最后一条 `if` 语句：
     ```c
     if ((param_1[2] != ' ') && (param_1[2] == param_1[4]) && (param_1[2] == param_1[8]))
     ```
   - 根据行优先映射表：
     - `param_1[2]` → `board[0][2]`（右上角）
     - `param_1[4]` → `board[1][1]`（正中心）
     - `param_1[6]` → `board[2][0]`（左下角，**正确副对角线终点**）
     - `param_1[8]` → `board[2][2]`（右下角，**写错了！**）
   - 开发者误把左下角偏移 `6` 写成了右下角偏移 `8`，直接造成两大反常后果：
     1. **真胜利被漏判**：玩家连成真正的副对角线 `(0,2)-(1,1)-(2,0)`（偏移 `2, 4, 6`）时，函数返回 `' '`（未获胜）；
     2. **假胜利被误判**：棋盘上右上 `(0,2)`、中心 `(1,1)`、右下 `(2,2)`（偏移 `2, 4, 8`，拼成一个 `<` 形折线）全为同一棋子时，竟然会被误判获胜！
   - 修复方法：将 `param_1[8]` 改为 `param_1[6]`（对应 `board[2][0]`）。在真实逆向与漏洞审计中，这类“展平数组索引偏移差 2 字节”的 Bug 极其常见，只能通过熟练的偏移换算才能一眼识破。

</details>

<!-- NEXT_STEP_NAV_START -->
---

> ⬅️ 上一课：[C 语言文件读写操作](./13-file-io-in-c.md) ｜ 📖 [本课目录](./README.md) ｜ ➡️ 下一课：[阶段 1 过关实战——编写 C 语言密码/异或校验程序并初探 GCC 编译产物](./15-stage-01-capstone-password-checker.md)
