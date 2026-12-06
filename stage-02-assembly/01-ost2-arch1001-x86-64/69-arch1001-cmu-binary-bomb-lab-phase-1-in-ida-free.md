# 第 69 课：CMU Binary Bomb Lab 第一关实战——用 IDA Free 静态与动态拆解 Phase 1（Arch1001 CMU binary bomb lab phase 1 in IDA Free）

> 📍 **当前位置**：[首页](../../README.md) › [🧭 通关向导](../../LEARNING-PATH.md) › [阶段 2](../README.md) › [2.1 x86-64 汇编主课（OST2 Arch1001）](./README.md) › 第 69 / 69 课

> | 项目 | 内容 |
> | :--- | :--- |
> | **所属阶段** | [阶段 2：汇编入门（x86-64 主线 & ARM 选修）](../README.md) |
> | **所属课程** | [2.1 x86-64 汇编主课 — OST2 Architecture 1001](./README.md)（第 69 / 69 课） |
> | **原视频 / 课程直达** | [YouTube 第 69 课原视频](https://www.youtube.com/watch?v=AeLSSx7sips&list=PLUFkSN0XLZ-m9B0DhHjkXd8foIMuZO1Gd&index=69) ｜ [OST2 官网免费课程页（Arch1001）](https://ost2.fyi/Arch1001) |
> | **时长 / 章节范围** | `22:36`（结课加餐实战：OST2 Option 5 — 在 IDA Free 中完成 CMU Binary Bomb Lab Phase 1 的控制流图静态分析、参数配置与本地调试拆弹） |
> | **前置知识** | 第 01–68 课全部内容（x86-64 通用寄存器与别名、栈帧与 16 字节对齐、System V AMD64 与 Windows x64 调用约定、`LEA` / `CMP` / `TEST` / `Jcc` / `CALL` / `RET`、RTFM 查手册法及第 65–67 课 Binary Bomb 导论） |
> | **资料溯源与严谨度标注** | 基于本集原视频元数据与对应核心逆向技术原理编写，原样本逐帧细节与偏移请对照原视频；本文紧扣 OST2 Arch1001 课程路径 “Option 5: Do the Bomb Lab in IDA Free” 与 CMU CS:APP 经典 Binary Bomb Lab（`bomb.c`、`phase_1`、`strings_not_equal`、`explode_bomb`）核心机制，构建了完全等价可复现的本地自编译 C 实验靶场（`mini_bomb_p1.c`），所有 Intel/AT&T 双语法反汇编、`.rodata` 十六进制转储、Windows x64 ABI 对比汇编与 GDB 调试快照均在本地 Linux x86-64（GCC 13.3 + GNU Binutils 2.42 + GDB 15）环境下实测采集。 |

## 本节学习目标

完成本课学习与动手复现后，你应当能够独立做到以下 5 点：

1. **掌握 IDA Free 逆向分析标准工作流**：能够熟练使用 IDA Free 加载 x86-64 二进制，运用函数列表、字符串窗口（`Shift+F12`）、交叉引用（`X`）和图形视图（`Space` 切换 Graph View / Text View）在 1 分钟内定位核心校验函数 `phase_1`。
2. **从纯汇编读懂 `phase_1` 与 `strings_not_equal` 的全部语义**：不借助任何反编译器（如 F5 伪代码），仅凭控制流图与 Intel 语法汇编，精准推导 `sub rsp, 0x8` 栈对齐、RIP 相对寻址（`lea rsi, [rip+disp32]`）、`test eax, eax` 标志位变化与条件跳转走向。
3. **打通 Linux System V AMD64 与 Windows x64 两大调用约定**：面对同一个 `phase_1` 函数，能瞬间区分 ELF（`RDI`/`RSI` 传参 + 无 Shadow Space）与 PE（`RCX`/`RDX` 传参 + 32 字节 Shadow Space），避免跨平台看错寄存器。
4. **熟练配置 IDA Free 本地调试与防爆断点**：懂得在运行炸弹前先给 `explode_bomb` 下断点（`F2`），并会通过 `Debugger -> Process options -> Parameters` 传入答案文本文件（如 `answers.txt`），实现高效免重复敲键盘的多轮调试。
5. **规避 Binary Bomb 实战中的四大高频翻车坑**：包括“未先下防爆断点误炸”“在 `LEA` 执行前过早查看 `RSI` 读到残余垃圾值”“Windows CRLF `\r\n` 换行符导致字符串长度多 1 字节”以及“跨操作系统无法直接启动 IDA Free 本地调试器”。

## 核心英文术语对照表

| 英文术语 | 中文含义 | 本课核心理解 |
| :--- | :--- | :--- |
| **IDA Free (Interactive DisAssembler Freeware)** | 交互式反汇编器免费版 | Hex-Rays 推出的免费专业反汇编器，支持 x86-64 静态图分析、交叉引用与本机原生局部调试器，是 OST2 Option 5 的核心工具 |
| **Graph View / CFG (Control Flow Graph)** | 图形视图 / 控制流图 | IDA 按 `Space` 切换的核心视图，把线性汇编拆成基本块，用绿/红/蓝箭头直观呈现条件真假分支 |
| **Basic Block** | 基本块 | 只有一个入口、只有一个出口、中间不含任何跳转指令的连续指令序列，是 CFG 里的最小节点 |
| **Xrefs (Cross-References)** | 交叉引用 | IDA 按 `X` 弹出的双向关系网，可反查“哪些函数调用了 `explode_bomb`”或“哪行代码引用了某个 `.rodata` 字符串” |
| **Local Debugger** | 本地调试器 | IDA Free 内置的本机原生调试引擎（Linux 下为 Local Linux debugger，Windows 下为 Local Windows debugger），用于动态单步与看寄存器 |
| **Process Options / Parameters** | 进程选项 / 命令行参数 | IDA 菜单 `Debugger -> Process options` 中的 `Parameters` 栏，用于向被调试程序传递 `argv[1]`（如 `answers.txt` 答案文件） |
| **RIP-Relative Addressing** | 指令指针相对寻址 | x86-64 招牌寻址模式 `[rip + disp32]`，以**下一条指令的 `RIP`** 为基准加偏移，定位 `.rodata` 常量或全局变量 |
| **System V AMD64 ABI** | Linux/macOS x86-64 调用约定 | 经典 CMU ELF 炸弹采用的 ABI：前 6 个整数/指针参数依次放 `RDI, RSI, RDX, RCX, R8, R9`，无 Shadow Space |
| **Windows x64 ABI & Shadow Space** | Windows 64 位调用约定与影子空间 | OST2 前半程 Visual Studio/WinDbg 使用的 ABI：前 4 参数用 `RCX, RDX, R8, R9`，调用者须在栈上预留 32 字节（`0x20`）影子空间 |
| **Callee-Saved / Non-Volatile Register** | 被调用者保存寄存器 | 被调函数若要使用它必须先 `push` 保存、返回前 `pop` 恢复（如 `RBX`, `RBP`, `R12–R15`）；Windows 下 `RDI`/`RSI` 也属此类 |
| **`.rodata` (Read-Only Data Section)** | 只读数据节 | ELF 文件中存放字符串字面量与常量的内存节（Windows PE 对应 `.rdata`），`phase_1` 的通关暗语就静静躺在这里 |
| **Defuse / `explode_bomb`** | 拆弹 / 引爆炸弹函数 | Binary Bomb 靶场术语：输入满足校验跳过 `explode_bomb` 即为拆弹成功（Defuse）；调试铁律是永远先在 `explode_bomb` 入口设断点 |

---

## 一、本课定位与工具换挡：为什么结课后还要专门做一期 IDA Free 实战？

走到第 69 课，你已经走完了 **OST2 Architecture 1001: x86-64 Assembly** 的全部 68 节正课，从零掌握了寄存器、栈帧、调用约定、控制流、位运算、乘除法、串指令、`Intel SDM` 手册查阅以及第 65–67 课的 **CMU Binary Bomb Lab（卡内基梅隆大学 CS:APP 经典二进制炸弹实验）**。

在第 66 课中，课程使用 Windows 下的 **WinDbg** 示范了如何拆解 Phase 1；而在第 68 课总结之后，讲师 Xeno Kovah 专门追加了本集长达 **22 分 36 秒**的收官实战课，对应 OST2 官网实验手册中的 **Option 5: Do the Bomb Lab in IDA Free**。原因非常现实：

1. **纯命令行调试器看不到全局森林**：无论是 Linux 下的 `GDB` 还是 Windows 下的 `WinDbg`，默认都只吐出线性滚动的汇编文本，当后续 Phase 2–6 出现嵌套循环、`switch` 跳转表、递归函数与链表指针时，仅靠线性视图极易迷路。
2. **IDA Free 是真实逆向工程师的行业标配入口**：IDA 的 **Control Flow Graph（控制流图 CFG）**、**自动符号与字符串注释**、**交叉引用（Xrefs）**、**变量/函数自定义重命名（`N` 键）** 能让你在“不动一行源码”的前提下，把二进制程序还原成一张清晰可读的逻辑蓝图。
3. **坚持“汇编裸读”而非盲信反编译器**：虽然较新版本的 IDA Free 提供了基于云端的 Hex-Rays x86-64 反编译辅助，但 OST2 Arch1001 刻意强调在本实验阶段**直接阅读纯汇编与控制流图**——只有亲手把 6 关炸弹的汇编摸透，你才真正具备了进入下一阶段逆向工程的硬底气。

### 逆向工具定位速览：IDA Free vs WinDbg vs GDB

| 维度 | IDA Free（本课主角） | WinDbg（第 66 课） | GDB（Linux 经典） |
| :--- | :--- | :--- | :--- |
| **核心强项** | 顶级静态反汇编、图形化 CFG、Xrefs 交叉引用、注释持久化（`.i64` 数据库） | Windows 符号服务器（PDB）、内核/驱动调试、精细内存命令（`da`/`dq`/`dd`） | Linux 轻量极速、脚本化强（配合 `pwndbg`/`GEF`）、无 GUI 服务器直接跑 |
| **默认汇编语法** | **Intel 语法**（`dest, src`） | **Intel 语法**（`dest, src`） | 默认 AT&T（需 `set disassembly-flavor intel` 切换） |
| **动态调试能力** | 支持**本机原生 Local Debugger**（无法像 IDA Pro 那样无缝挂接第三方 WinDbg/远程多样调试器） | 原生 Windows 强调试器 | 原生 Linux 强调试器 |
| **最适合 Binary Bomb 哪一步？** | 先静态看穿全局控制流与数据结构，再开 Local Debugger 印证动态寄存器值 | 动态下断、单步跟踪 Windows 版炸弹 | 动态下断、快速用 `r answers.txt` 或 `r < answers.txt` 反复验证 Linux ELF 炸弹 |

下面这张流程图概括了本课贯穿始终的 **“IDA Free 静态 + 动态双轨拆解 Phase 1 标准作战流程”**：

```mermaid
flowchart TD
    Start["1. 启动 IDA Free 加载 Binary Bomb 可执行文件"] --> Locate["2. 静态定位: Functions 搜 phase_1 或 Strings 搜 BOOM 后按 X 查引用"]
    Locate --> Graph["3. 按 Space 切入 Graph View 观察基本块与红绿条件跳转边"]
    Graph --> TraceArg["4. 识别调用约定: 追踪传入 strings_not_equal 的两个字符串指针寄存器"]
    TraceArg --> ReadRodata["5. 追踪 RIP 相对寻址目标进入 .rodata 读取硬编码参考字符串"]
    ReadRodata --> VerifyFunc["6. 双击步入 strings_not_equal 确认返回值语义: 0=相等, 1=不等"]
    VerifyFunc --> SetBP["7. 切入动态验证: 先在 explode_bomb 和 phase_1 按 F2 设防爆断点"]
    SetBP --> SetParam["8. 配置 Debugger → Process options → Parameters 填入 answers.txt"]
    SetParam --> RunDebug["9. 按 F9 启动 Local Debugger 并 F8 单步核对寄存器与 ZF 标志位"]
    RunDebug --> Defused["10. 确认 test eax, eax 后 ZF=1 跳过 explode_bomb: Phase 1 成功拆除"]
```

---

## 二、动手搭一个 100% 等价可复现的本地拆弹靶场

由于 CMU Binary Bomb 的每个课程实例都有不同的随机暗语字符串与偏移，且本教材严格遵循“不编造原视频私有偏移与虚假截屏”的严谨原则，我们先在本地用 70 行标准 C 代码编写一个结构、函数名、`argc == 2` 文件读取逻辑与编译产物特征**高度忠实于原版 CMU Binary Bomb** 的教学靶场 `mini_bomb_p1.c`。

> **动手提示**：你可以直接在 Linux 终端（或 WSL2）里编译它，并**把生成的可执行文件 `mini_bomb_p1` 拖进 IDA Free** 跟着本课一步一步实操，也可以用 `objdump` 和 `gdb` 同步对照！

### 1. 完整靶场源码 `mini_bomb_p1.c`（附逐行中文注释）

```c
// 文件名: mini_bomb_p1.c
// 编译命令: gcc -O1 -no-pie -fno-stack-protector -o mini_bomb_p1 mini_bomb_p1.c
#include <stdio.h>
#include <stdlib.h>
#include <string.h>

static FILE *infile; // 模仿 CMU bomb.c 的全局输入文件指针（默认 stdin 或 argv[1]）

// 阻止 GCC 内联，确保反汇编中保留与原版 Binary Bomb 一致的独立函数边界
__attribute__((noinline))
void explode_bomb(void) {
    printf("\nBOOM!!!\n");
    printf("The bomb has blown up.\n");
    exit(8); // 与 CMU 原版一致，炸弹引爆后以状态码 8 异常退出
}

__attribute__((noinline))
int string_length(const char *s) {
    int len = 0;
    while (*s != '\0') { // 逐字节扫描直到遇到 C 字符串空终止符 0x00
        s++;
        len++;
    }
    return len;
}

// CMU Binary Bomb 招牌辅助函数：相等返回 0，不等返回 1
__attribute__((noinline))
int strings_not_equal(const char *s1, const char *s2) {
    int len1 = string_length(s1); // 先算第一个字符串长度
    int len2 = string_length(s2); // 再算第二个字符串长度
    if (len1 != len2) {           // 长度不同直接短路返回 1（不等）
        return 1;
    }
    const char *p1 = s1;
    const char *p2 = s2;
    while (*p1 != '\0') {         // 长度相等后逐字节比对
        if (*p1 != *p2) {
            return 1;             // 任意一字节不等立即返回 1
        }
        p1++;
        p2++;
    }
    return 0;                     // 完全一致返回 0
}

__attribute__((noinline))
void phase_1(const char *input) {
    // 经典 CS:APP 示例风格的参考暗语，将由编译器自动放入 .rodata 只读数据节
    if (strings_not_equal(input, "Border relations with Canada have never been better.")) {
        explode_bomb();
    }
}

__attribute__((noinline))
char *read_line(void) {
    static char buf[128];         // 静态缓冲区位于 .bss 节，返回给 phase_1 作输入指针
    if (!fgets(buf, sizeof(buf), infile)) {
        printf("Error: Premature EOF on stdin\n");
        exit(8);
    }
    size_t n = strlen(buf);
    if (n > 0 && buf[n - 1] == '\n') { // 去掉末尾换行符 '\n'（注意不去除 '\r'！）
        buf[n - 1] = '\0';
    }
    return buf;
}

__attribute__((noinline))
void phase_defused(void) {
    printf("Phase 1 defused. How about the next one?\n");
}

int main(int argc, char *argv[]) {
    char *input;

    // 核心技巧：支持无参从 stdin 读，也支持传 1 个文件路径参数自动按行读！
    if (argc == 1) {
        infile = stdin;
    } else if (argc == 2) {
        infile = fopen(argv[1], "r");
        if (!infile) {
            printf("%s: Error: Couldn't open %s\n", argv[0], argv[1]);
            exit(8);
        }
    } else {
        printf("Usage: %s [<input_file>]\n", argv[0]);
        exit(8);
    }

    printf("Welcome to my fiendish little bomb. You have 6 phases with\n");
    printf("which to blow yourself up. Have a nice day!\n");

    input = read_line(); // 读取第一关输入
    phase_1(input);      // 校验第一关：不通过则直接 explode_bomb() 退出
    phase_defused();     // 只有安全从 phase_1 返回后才会打印通关提示

    return 0;
}
```

### 2. 编译并观察“引爆”与“拆弹”的直观现象

在终端执行以下命令（使用 `-O1` 优化级别，生成的代码既没有 `-O0` 的冗长栈变量搬运，又保留了清晰的函数框架，最贴近真实 CMU Binary Bomb 的编译风格）：

```bash
# 编译生成非 PIE 64 位 ELF 可执行文件（固定基址 0x400000，方便手算地址与对照原版）
gcc -O1 -no-pie -fno-stack-protector -o /tmp/mini_bomb_p1 /tmp/mini_bomb_p1.c

# 场景 A：乱猜一句输入 -> 炸弹引爆，返回退出码 8
printf "wrong guess\n" | /tmp/mini_bomb_p1 ; echo "exit=$?"

# 场景 B：通过命令行参数传入答案文件 answers.txt -> 成功拆弹，返回退出码 0
printf "Border relations with Canada have never been better.\n" > /tmp/answers.txt
/tmp/mini_bomb_p1 /tmp/answers.txt ; echo "exit=$?"
```

本地实测运行输出如下：

```text
Welcome to my fiendish little bomb. You have 6 phases with
which to blow yourself up. Have a nice day!

BOOM!!!
The bomb has blown up.
exit=8

Welcome to my fiendish little bomb. You have 6 phases with
which to blow yourself up. Have a nice day!
Phase 1 defused. How about the next one?
exit=0
```

注意场景 B 的启动方式 `/tmp/mini_bomb_p1 /tmp/answers.txt`！这正是后文在 IDA Free 菜单 **`Debugger -> Process options -> Parameters`** 里填写答案文件名的底层原因——原版 CMU `bomb.c` 的 `main` 函数自带 `if (argc == 2) infile = fopen(argv[1], "r");` 逻辑，专门方便学习者把已破译的关卡答案逐行写进文件，避免每次重开调试都手敲前几关！

---

## 三、IDA Free 静态分析实战：像外科医生一样解剖 `phase_1`

现在假设你**完全没有上面的 C 源码**，手里只有一个陌生二进制文件 `mini_bomb_p1`（或真正的 CMU `bomb`）。我们用 IDA Free 打开它，按正规逆向工程流程从零破译 Phase 1。

### 第一步：加载文件与快速定位目标函数的两条黄金路径

启动 IDA Free，点击 `New` 选择目标二进制文件，加载选项保持默认（ELF64 for x86-64 / Portable Executable for AMD64）点击 `OK`，等待顶部导航条分析完成（左下角出现 `The initial autoanalysis has been finished.`）。

接下来，如何迅速找到第一关入口？推荐同时掌握**有符号**和**无符号**两条路径：

1. **路径 A（利用函数窗口快速直达——适用于保留了符号表的 CMU Binary Bomb）**：
   - 将鼠标点进左侧 **Functions（函数列表）** 窗口，按 `Ctrl + F` 打开筛选框，输入 `phase_1`，双击进入该函数；
   - 同理搜 `main` 查看主流程，确认 `main` 依次调用 `read_line` → `phase_1` → `phase_defused`；
   - 顺便搜 `explode_bomb` 记下它的地址，准备稍后给它上防爆断点！
2. **路径 B（利用 Strings + Xrefs 逆向定位——真实无符号 Stripped 样本也能秒定位！）**：
   - 按 `Shift + F12` 打开 **Strings（字符串）** 窗口，按 `Ctrl + F` 搜索炸弹运行时的显眼提示语，例如 `"BOOM!!!"` 或 `"Phase 1 defused"`；
   - 双击 `"BOOM!!!"` 跳转到 `.rodata` 中的字符串定义处；
   - 光标停在字符串标签上按 **`X` 键（Jump to xref to operand）**，IDA 会立刻弹出交叉引用列表，指向 `explode_bomb` 中加载该字符串的 `lea rdi, aBoom` 指令；
   - 跳进 `explode_bomb` 后，光标停在函数名上再按一次 **`X` 键**，所有调用 `explode_bomb` 的关卡函数（`phase_1`、`phase_2` … `phase_6`）瞬间无所遁形！

> [!TIP]
> **逆向视角衔接（Strings + Xrefs 是穿透混淆与去符号二进制的万能钥匙）**
> 在真实的 CTF 逆向题、CrackMe 或恶意软件样本中，出题人或攻击者通常会执行 `strip` 抹除 `phase_1`、`explode_bomb` 这类直观函数名，IDA 左侧只会剩下 `sub_401283`、`sub_4011D6`。此时路径 B 的 **“明文错误提示 → 按 `X` 查数据引用定位报错函数 → 再按 `X` 查代码引用顺藤摸瓜定位全部校验点”** 就是最稳健、最高效的破局套路！顺手按下 **`N` 键（Rename）** 把 `sub_4011D6` 手动重命名为 `explode_bomb`，按 **`;` 键** 写上注释，IDA 会自动同步更新所有调用点并存入 `.i64` 数据库。

---

### 第二步：解剖 `phase_1` 完整反汇编（Intel 语法主讲 + AT&T 对照）

在 IDA Free 主反汇编窗口中（默认即 **Intel 语法** `dest, src`，可在 `Options -> General -> Disassembly` 中勾选 `Number of opcode bytes: 8` 同时显示机器码字节），我们将看到与本地实测完全一致的 `phase_1` 反汇编。

#### 1. Intel 语法反汇编（IDA Free / WinDbg / `objdump -d -M intel` 实测）

```asm
; 函数入口: 0x0000000000401283 <phase_1>
; 依据 System V AMD64 ABI，进入 phase_1 时：
;   RDI = 第 1 个参数（main 调用 read_line() 返回的用户输入缓冲区指针 buf）
;   RSP = 调用指令 call phase_1 压入 8 字节返回地址后的栈顶（此时 RSP % 16 == 8）
0000000000401283 <phase_1>:
  401283:  f3 0f 1e fa             endbr64                    ; Intel CET 间接跳转合法着陆点标记（普通 CPU 当 NOP）
  401287:  48 83 ec 08             sub    rsp, 0x8            ; 栈顶下移 8 字节，重新将 RSP 对齐到 16 字节边界
  40128b:  48 8d 35 ee 0d 00 00    lea    rsi, [rip+0xdee]    ; 计算有效地址 0x401292 + 0x0dee = 0x402080 放入 RSI（第 2 参数）
  401292:  e8 8c ff ff ff          call   401223 <strings_not_equal> ; 调用 strings_not_equal(RDI=用户输入, RSI=0x402080)
  401297:  85 c0                   test   eax, eax            ; 按位与 EAX & EAX（不改 EAX，只更新标志位 ZF/SF/PF，清零 CF/OF）
  401299:  75 05                   jne    4012a0 <phase_1+0x1d> ; 若 ZF==0（即 EAX != 0，字符串不相等），跳往 0x4012a0 引爆！
  40129b:  48 83 c4 08             add    rsp, 0x8            ; 若 ZF==1（即 EAX == 0，相等），归还 8 字节对齐空间
  40129f:  c3                      ret                        ; 弹出返回地址回到 main，安全拆弹！
  4012a0:  e8 31 ff ff ff          call   4011d6 <explode_bomb> ; 死亡分支：调用 explode_bomb() 并在其内部 exit(8)
```

#### 2. AT&T 语法对照（默认 GNU `objdump -d` / 未改配置的 GDB 实测）

如果你偶尔在 Linux 终端直接跑不带 `-M intel` 的 `objdump -d`，会看到下面这套等价写法——务必注意**操作数顺序相反（`src, dest`）、寄存器带 `%`、立即数带 `$`**！

```asm
0000000000401283 <phase_1>:
  401283:  f3 0f 1e fa             endbr64
  401287:  48 83 ec 08             sub    $0x8,%rsp           ; 对应 Intel: sub rsp, 0x8
  40128b:  48 8d 35 ee 0d 00 00    lea    0xdee(%rip),%rsi    ; 对应 Intel: lea rsi, [rip+0xdee]
  401292:  e8 8c ff ff ff          call   401223 <strings_not_equal>
  401297:  85 c0                   test   %eax,%eax           ; 对应 Intel: test eax, eax
  401299:  75 05                   jne    4012a0 <phase_1+0x1d>
  40129b:  48 83 c4 08             add    $0x8,%rsp           ; 对应 Intel: add rsp, 0x8
  40129f:  c3                      ret
  4012a0:  e8 31 ff ff ff          call   4011d6 <explode_bomb>
```

#### 3. 逐条拆解关键底层细节（把 68 节课的功底串成一线！）

1. **为什么开头是 `sub rsp, 0x8` 而不是 `push rbp; mov rbp, rsp`？**
   - 编译器开启 `-O1` 后省略了栈帧指针（`-fomit-frame-pointer`），`phase_1` 自己也没有局部变量，理论上根本不需要栈空间；
   - 但 **System V AMD64 ABI 铁律**要求：执行任何 `call` 指令**之前的一瞬间**，`RSP` 必须是 **16 字节对齐**（`RSP % 16 == 0`），否则被调函数或其底层 `libc`（如 `puts`/`printf` 内部的 SSE `movaps` 指令）会直接触发段错误 `SIGSEGV`！
   - `main` 在 `call phase_1` 前已把 `RSP` 对齐到 16 字节（例如 `0x7fffffffd0b0`），`call` 自动压入 8 字节返回地址后，进入 `phase_1` 时 `RSP = 0x7fffffffd0a8`（余数为 8）；因此 `phase_1` 必须执行 `sub rsp, 0x8` 把 `RSP` 变成 `0x7fffffffd0a0`（余数为 0），再安全执行 `call strings_not_equal`！
2. **手算 RIP 相对寻址 `48 8d 35 ee 0d 00 00`（`lea rsi, [rip+0xdee]`）**：
   - 记住第 60 课强调的 x86-64 黄金公式：**RIP 相对偏移永远以“下一条指令的地址”为基准**！
   - 当前 `lea` 指令位于 `0x40128b`，长度 7 字节，因此下一条指令（`call`）的地址是 `0x40128b + 7 = 0x401292`；
   - 机器码末尾 4 字节 `ee 0d 00 00` 按小端序（Little-Endian）拼装为 `0x00000dee`；
   - 计算有效地址：`0x401292 + 0x00000dee = 0x402080`！
   - IDA Free 在静态分析阶段就已经替你算好这个地址，并且直接把 `0x402080` 处的字符串作为行尾灰色注释贴在旁边：`lea rsi, aBorderRelation ; "Border relations with Canada have never..."`！
3. **`test eax, eax` + `jne 4012a0` 对标志位 `RFLAGS` 的精确影响**：
   - `strings_not_equal` 的返回值是 32 位 `int`，按 ABI 约定存放在 **`EAX`**（`RAX` 的低 32 位）；
   - `test eax, eax` 执行逻辑与 `EAX & EAX`，**丢弃运算结果、不改变 `EAX` 本身**，只更新标志位：
     - 强制清零 `CF = 0`、`OF = 0`；
     - `SF` 等于 `EAX` 的最高位（bit 31）；
     - **`ZF`（Zero Flag）**：当且仅当 `EAX == 0` 时置 `1`，只要 `EAX != 0` 则清 `0`！
   - 紧随其后的 **`jne`（Jump if Not Equal，与 `jnz` 同一机器码 `0x75`）** 检查 `ZF == 0`：
     - **字符串不相等**（`EAX = 1`）→ `test` 后 `ZF = 0` → `jne` 条件为 **True** → 跳转 `0x4012a0` 调用 `explode_bomb()`；
     - **字符串相等**（`EAX = 0`）→ `test` 后 `ZF = 1` → `jne` 条件为 **False** → 顺流直落到 `0x40129b` 执行 `add rsp, 0x8; ret`！

---

### 第三步：IDA Free Graph View（控制流图）与栈帧/寄存器演化图解

在 IDA Free 里按下 **`Space`（空格键）**，原本平铺直叙的 9 行汇编瞬间变成了极其直观的 **3 个基本块（Basic Blocks）** 与 **绿/红双色条件跳转箭头**。记住 IDA Graph View 的经典配色规则：
- **绿色箭头**：条件跳转**成立（Taken）**时走的路径；
- **红色箭头**：条件跳转**不成立（Not Taken / Fall-through）**时顺流直落的路径；
- **蓝色箭头**：无条件跳转（如 `jmp`）。

```text
                +----------------------------------------------------------+
                |  Basic Block 1: phase_1 入口与校验 (0x401283 - 0x401299)  |
                |----------------------------------------------------------|
                |  401283: endbr64                                         |
                |  401287: sub    rsp, 0x8          ; RSP 16 字节对齐       |
                |  40128b: lea    rsi, [rip+0xdee]  ; RSI -> 0x402080 暗语  |
                |  401292: call   strings_not_equal ; 比较 RDI 与 RSI       |
                |  401297: test   eax, eax          ; 若 EAX==0 则 ZF=1     |
                |  401299: jne    0x4012a0          ; ZF==0 时跳往引爆块    |
                +----------------------------------------------------------+
                             /                                 \
            [红线: False / Not Taken]             [绿线: True / Taken]
             EAX == 0, ZF == 1                     EAX != 0, ZF == 0
            (两字符串完全一致!)                   (长度或内容不匹配!)
                           /                                     \
                          v                                       v
     +-----------------------------------+      +-----------------------------------+
     |  Basic Block 2: 安全拆弹返回块     |      |  Basic Block 3: 死亡引爆块         |
     |        (0x40129b - 0x40129f)      |      |            (0x4012a0)             |
     |-----------------------------------|      |-----------------------------------|
     |  40129b: add rsp, 0x8             |      |  4012a0: call explode_bomb        |
     |  40129f: ret     ; 返回 main!      |      |          ; 输出 BOOM!!! & exit(8)|
     +-----------------------------------+      +-----------------------------------+
```

再来看看**栈帧内存（高地址 → 低地址向下增长）**与关键寄存器在 `phase_1` 执行前后的精确状态变化（地址来自下文实测 GDB 会话）：

```text
  [进入 phase_1 瞬间 (RIP=0x401283)]               [执行 sub rsp, 8 与 lea rsi 后 (RIP=0x401292)]
  高地址                                           高地址
  +-------------------------------------+          +-------------------------------------+
  | main 的栈帧 (保存 RBX 等)            | 0x..d0b0 | main 的栈帧 (保存 RBX 等)            | 0x..d0b0
  +-------------------------------------+          +-------------------------------------+
  | 返回地址: 0x000000000040137e (main) | 0x..d0a8 | 返回地址: 0x000000000040137e (main) | 0x..d0a8
  +-------------------------------------+ <- RSP   +-------------------------------------+
                                        (%16 == 8) | 8 字节对齐填充槽 (未初始化)          | 0x..d0a0
                                                   +-------------------------------------+ <- RSP
                                                                                           (%16 == 0!)
  寄存器快照 (执行前):                              寄存器快照 (call strings_not_equal 前):
    RDI = 0x0000000000404060 -> "hello bomb"         RDI = 0x0000000000404060 -> "hello bomb" (用户输入)
    RSI = 0x6d6f62206f6c6c65 (上次调用残留垃圾!)      RSI = 0x0000000000402080 -> "Border relations..."
    RSP = 0x00007fffffffd0a8 (未 16 字节对齐)         RSP = 0x00007fffffffd0a0 (已满足 16 字节对齐!)
```

---

### 第四步：切勿“看函数名猜逻辑”——双击步入 `strings_not_equal` 验证真相！

很多新手看到 `call strings_not_equal` 就直接拍脑袋认为“它肯定相等返回 0”。在真实逆向工程（特别是对抗加了误导性函数名的恶意软件或 CTF 魔改题）里，**绝不能轻信函数名，必须双击跳进去确认返回值约定！**

在 IDA Free 中双击 `strings_not_equal`（或光标悬停按 `Enter`，看完按 `Esc` 一键跳回 `phase_1`），实测反汇编如下：

```asm
0000000000401223 <strings_not_equal>:
  401223:  f3 0f 1e fa             endbr64
  401227:  41 54                   push   r12                  ; 保存被调用者保存寄存器 R12（用于存 len1）
  401229:  55                      push   rbp                  ; 保存 RBP（用于持久化 s2 指针）
  40122a:  53                      push   rbx                  ; 保存 RBX（用于持久化 s1 指针）
                                                               ; [栈对齐校验] call 压 8B + 3 次 push 24B = 32B，天然 16B 对齐！
  40122b:  48 89 fb                mov    rbx, rdi             ; RBX = s1（备份用户输入指针，防止后续 call 破坏 RDI）
  40122e:  48 89 f5                mov    rbp, rsi             ; RBP = s2（备份参考暗语指针，防止后续 call 破坏 RSI）
  401231:  e8 cc ff ff ff          call   401202 <string_length> ; RDI 仍是 s1，计算 len1 = string_length(s1)
  401236:  41 89 c4                mov    r12d, eax            ; R12D = len1（注意：写 32 位 R12D 会自动清零 R12 高 32 位）
  401239:  48 89 ef                mov    rdi, rbp             ; RDI = s2（准备第 1 参数）
  40123c:  e8 c1 ff ff ff          call   401202 <string_length> ; 计算 len2 = string_length(s2)
  401241:  89 c2                   mov    edx, eax             ; EDX = len2
  401243:  b8 01 00 00 00          mov    eax, 0x1             ; 预设返回值 EAX = 1（默认“不相等”）
  401248:  41 39 d4                cmp    r12d, edx            ; 比较 len1 与 len2（计算 len1 - len2 置标志位）
  40124b:  75 31                   jne    40127e <strings_not_equal+0x5b> ; 长度不同 -> 直接跳尾声返回 EAX=1！

  ; --- 长度相同，进入逐字节比对 ---
  40124d:  0f b6 13                movzx  edx, BYTE PTR [rbx]  ; 读 s1[0] 无符号零扩展到 EDX（同时清空 RDX 高 32 位）
  401250:  84 d2                   test   dl, dl               ; 判断 s1[0] 是否为 '\0'（空字符串特判）
  401252:  74 1e                   je     401272 <strings_not_equal+0x4f> ; 都是空串 -> 跳 401272 返回 EAX=0
  401254:  b8 00 00 00 00          mov    eax, 0x0             ; RAX = 0（兼作数组下标索引 i = 0）

  ; --- 核心循环体 (0x401259 - 0x401269) ---
  401259:  38 54 05 00             cmp    BYTE PTR [rbp+rax*1+0x0], dl ; 比较 s2[i] 与 s1[i]（DL 为 EDX 低 8 位）
  40125d:  75 1a                   jne    401279 <strings_not_equal+0x56> ; 任意一字节不等 -> 跳 401279 返回 EAX=1
  40125f:  48 83 c0 01             add    rax, 0x1             ; i++
  401263:  0f b6 14 03             movzx  edx, BYTE PTR [rbx+rax*1] ; 取下一字节 s1[i] 放入 DL（并零扩展整个 RDX）
  401267:  84 d2                   test   dl, dl               ; 遇到结尾 '\0' 了吗？
  401269:  75 ee                   jne    401259 <strings_not_equal+0x36> ; 未到末尾 -> 跳回 401259 继续循环！

  ; --- 全部字节完全匹配 ---
  40126b:  b8 00 00 00 00          mov    eax, 0x0             ; 返回值 EAX = 0（表示“并非不等”，即完全相等！）
  401270:  eb 0c                   jmp    40127e <strings_not_equal+0x5b>
  401272:  b8 00 00 00 00          mov    eax, 0x0             ; 空串分支返回 EAX = 0
  401277:  eb 05                   jmp    40127e <strings_not_equal+0x5b>
  401279:  b8 01 00 00 00          mov    eax, 0x1             ; 失配分支返回 EAX = 1

  ; --- 函数尾声（逆序弹出保存寄存器）---
  40127e:  5b                      pop    rbx                  ; 恢复 RBX
  40127f:  5d                      pop    rbp                  ; 恢复 RBP
  401280:  41 5c                   pop    r12                  ; 恢复 R12
  401282:  c3                      ret                         ; 返回 phase_1 (0x401297)
```

看懂上面短短 30 行，你就把 Arch1001 整门课最核心的 5 项技能全部验收完毕了：
1. **被调用者保存寄存器策略**：`RDI`/`RSI` 在调用 `string_length` 后可能被改写（属于 Caller-Saved），所以编译器把 `s1`/`s2` 搬进 `RBX`/`RBP`，把 `len1` 放进 `R12D`；
2. **`MOVZX` 零扩展防污染**：`movzx edx, BYTE PTR [rbx]` 把 1 字节字符干净地扩展成 32 位 `EDX` 并顺带把 `RDX` 高 32 位清零，避免旧残留字节干扰；
3. **8 位子寄存器低字节操作**：`test dl, dl` 与 `cmp BYTE PTR [rbp+rax*1+0x0], dl` 精准只读 `RDX` 最低 8 位 `DL`；
4. **SIB 复杂寻址**：`[rbx+rax*1]` 是典型的 `Base + Index * Scale` 数组遍历模式；
5. **实锤确认返回值语义**：只有所有字节完全一致才返回 `EAX = 0`，否则返回 `EAX = 1`！

---

### 第五步：查看 `.rodata` 只读数据节，锁定通关暗语

回到 `phase_1` 的 `0x40128b: lea rsi, [rip+0xdee]`，在 IDA Free 中双击操作数指向的符号（地址 `0x402080`），视图会直接跳入 `.rodata` 节（如果看到的是零散的 `db 42h, 6Fh...` 字节序列，只需光标停在起始地址 `0x402080` 按下 **`A` 键**，IDA 就会立刻将其格式化为完整的 C 字符串！）。

用本地 `objdump -s -j .rodata /tmp/mini_bomb_p1` 实测查看 `.rodata` 的原始十六进制转储，结果如下：

```text
Contents of section .rodata:
 402000 01000200 0a424f4f 4d212121 00546865  .....BOOM!!!.The
 402010 20626f6d 62206861 7320626c 6f776e20   bomb has blown 
 402020 75702e00 4572726f 723a2050 72656d61  up..Error: Prema
 ...
 402080 426f7264 65722072 656c6174 696f6e73  Border relations
 402090 20776974 68204361 6e616461 20686176   with Canada hav
 4020a0 65206e65 76657220 6265656e 20626574  e never been bet
 4020b0 7465722e 00000000 00000000 00000000  ter.............
 4020c0 50686173 65203120 64656675 7365642e  Phase 1 defused.
```

从地址 `0x402080` 一直读到第一个 `0x00`（位于 `0x4020b4`），我们不费吹灰之力便提取出了本靶场 Phase 1 的完整通关密语（共 52 字节，含末尾句号 `.`）：

```text
Border relations with Canada have never been better.
```

---

## 四、关键架构对照：Linux System V AMD64 vs Windows x64 同台拆解

这是 OST2 Arch1001 学员在做 Binary Bomb Lab 时**最容易懵圈的地方**！
- Arch1001 第 01–66 课全程主要使用 **Visual Studio + WinDbg（Windows x64 ABI）** 演示；
- 但经典的 CMU Binary Bomb 原版是 **Linux x86-64 ELF（System V AMD64 ABI）**，而 OST2 同时也提供了跨平台环境选项！

为了让你在任何平台上看到 `phase_1` 都能一秒反应过来，下面我们用 GCC 的 `__attribute__((ms_abi))` 在本地直接实测生成**同一份 C 代码在 Windows x64 ABI 下的真实汇编**，与上面的 Linux System V AMD64 版本逐行并排对照：

```c
// 本地对照验证文件 win64_phase1.c
// 编译命令: gcc -O1 -S -masm=intel -o - win64_phase1.c
__attribute__((ms_abi)) int strings_not_equal_ms(const char *s1, const char *s2);
__attribute__((ms_abi)) void explode_bomb_ms(void);

__attribute__((ms_abi))
void phase_1_ms(const char *input) {
    if (strings_not_equal_ms(input, "Border relations with Canada have never been better.")) {
        explode_bomb_ms();
    }
}
```

### 双平台真实编译汇编逐行并排对比

| 逻辑步骤 | Linux x86-64 ELF（System V AMD64 ABI） | Windows x64 PE（Microsoft x64 ABI，实测） | 核心差异解读 |
| :--- | :--- | :--- | :--- |
| **开辟栈空间** | `sub rsp, 0x8` | `sub rsp, 0x28`（即 `sub rsp, 40`） | Linux 只需 8B 做 16 字节对齐；Windows 必须多预留 **32B（`0x20`）Shadow Space** + 8B 对齐 = `0x28`！ |
| **第 1 参数（用户输入）** | 已在 **`RDI`** 中 | 已在 **`RCX`** 中 | 由上游 `main` 传入，`phase_1` 无需搬运直接透传给 `strings_not_equal` |
| **第 2 参数（参考暗语）** | `lea rsi, [rip+0xdee]` | `lea rdx, [rip+.LC0]` | Linux 装进 **`RSI`**；Windows 装进 **`RDX`**！ |
| **调用字符串比对** | `call strings_not_equal` | `call strings_not_equal_ms` | 两者都把 32 位整型返回值放在 **`EAX`** |
| **检查返回值** | `test eax, eax` / `jne 4012a0` | `test eax, eax` / `jne .L4` | 判断逻辑完全一致：`EAX == 0`（`ZF = 1`）走安全分支 |
| **释放栈空间并返回** | `add rsp, 0x8` / `ret` | `add rsp, 0x28` / `ret` | 严格与入口的 `sub rsp` 字节数对称 |

### 两大调用约定寄存器角色速查表（务必刻进肌肉记忆！）

| 维度 | System V AMD64（Linux / macOS ELF） | Microsoft x64（Windows PE） |
| :--- | :--- | :--- |
| **前 6 个整数/指针参数** | **`RDI, RSI, RDX, RCX, R8, R9`** | **`RCX, RDX, R8, R9`**（第 5 个起放栈上：`CALL` 前位于 `[RSP+0x20]`，进入被调函数瞬间位于 `[RSP+0x28]`） |
| **Shadow Space（影子空间）** | **无**（0 字节） | **必须预留 32 字节**（`0x20`），位于返回地址上方（高地址侧，进入被调函数瞬间为 `[RSP+0x08..0x27]`），供被调函数暂存 4 个参数寄存器 |
| **返回值寄存器** | `RAX`（64 位）/ `EAX`（32 位） | `RAX`（64 位）/ `EAX`（32 位） |
| **Caller-Saved（易失寄存器）** | `RAX, RCX, RDX, RSI, RDI, R8–R11` | `RAX, RCX, RDX, R8–R11` |
| **Callee-Saved（非易失寄存器）** | `RBX, RBP, R12–R15` | `RBX, RBP, RDI, RSI, R12–R15`（**注意：`RDI`/`RSI` 在 Windows 下必须保存！**） |

> [!TIP]
> **逆向视角衔接（一秒辨别未知二进制的调用约定）**
> 拿到一段没有文件头信息的裸 Shellcode 或陌生函数反汇编，怎么瞬间判定它是 Linux 还是 Windows 编译的？**看函数开头两眼就够了**：
> 1. 如果刚进函数就 `sub rsp, 0x28`（或 `0x38`/`0x48` 等 `0x28 + 0x10*n`，即 `0x20` 影子空间 + 8 字节对齐 + 16 字节整数倍），随后给 `RCX`/`RDX` 填参数，99% 是 **Windows x64**；
> 2. 如果只见 `sub rsp, 0x8`（甚至无 `sub`），随后给 `RDI`/`RSI` 填参数，几乎必定是 **Linux/macOS System V AMD64**！

---

## 五、IDA Free 本地动态调试与自动化参数配置实战

静态分析已经让我们拿到了明文暗语，为什么原视频还要演示在 IDA Free 中动态跑起来？因为在真正的 Binary Bomb 后续关卡（Phase 2 循环数组、Phase 3 `switch` 跳转表、Phase 4 递归二分、Phase 5 查表加密、Phase 6 链表重排）里，光靠人脑干算很容易漏掉某个偏移或符号位，**“静态看懂架构 + 动态验证寄存器与内存”**才是逆向工程的最强组合拳！

### 1. IDA Free 本地调试四步标准配置

1. **选择本机原生调试器**：
   - 点击顶部菜单 **`Debugger -> Select debugger...`**；
   - 在 Linux 上运行 IDA Free 调试 ELF 炸弹时，选择 **`Local Linux debugger`**；
   - 在 Windows 上运行 IDA Free 调试 Windows 移植版 PE 炸弹时，选择 **`Local Windows debugger`**。
2. **第一铁律：先给 `explode_bomb` 下防爆断点！**
   - 在左侧 Functions 列表跳到 `explode_bomb` 入口（本例 `0x4011d6`），按 **`F2`**，该行背景变红表示软件断点（底层原理是 IDA 将首字节临时替换为单字节陷阱指令 `0xCC` / `INT 3`）已就绪；
   - 再跳回 `phase_1` 入口（`0x401283`）和 `call strings_not_equal` 处（`0x401292`）按 **`F2`** 下断点。
3. **配置 `Process options -> Parameters` 自动喂入答案文件**：
   - 在同一目录新建纯文本文件 `answers.txt`（每行放一关答案，例如第 1 行写测试词 `hello bomb` 或正解 `Border relations with Canada have never been better.`）；
   - 点击顶部菜单 **`Debugger -> Process options...`**；
   - 保持 `Application`（程序路径）和 `Directory`（工作目录）不变，在底部 **`Parameters`** 输入框中填入答案文件路径（例如 `answers.txt` 或 `/tmp/answers.txt`），点击 `OK` 保存！
   - 原理回顾：IDA Free 启动进程时，会把 `Parameters` 作为 `argv[1]` 传给 `main(int argc, char *argv[])`，触发 `argc == 2` 分支自动 `fopen` 该文件，从此再也不用在黑框终端里反复手敲长句子！
4. **启动调试与常用快捷键速查**：

| 快捷键 | 英文功能名 | 拆弹实战用途 |
| :---: | :--- | :--- |
| **`F2`** | Toggle Breakpoint | 在 `phase_1`、`call strings_not_equal`、尤其是 `explode_bomb` 下断/取消断点 |
| **`F9`** | Start Process / Continue | 启动目标进程或全速运行直到命中断点 |
| **`F8`** | Step Over（单步步过） | 逐条执行汇编指令，遇到 `call` 时整块执行不跳进去（适合直接跨过 `strings_not_equal` 看 `EAX`） |
| **`F7`** | Step Into（单步步入） | 遇到 `call` 时钻进被调函数内部（适合亲眼跟踪 `strings_not_equal` 逐字节比对） |
| **`F4`** | Run to Cursor | 全速运行到当前光标所在指令处停下 |
| **`Ctrl + F2`** | Terminate Process | **紧急熔断键！**一旦命中断点发现已停在 `explode_bomb` 入口，立刻按它强杀进程，绝不按 `F9` 让炸弹炸掉！ |

### 2. 完整动态调试实测追踪（从失配拦截到一次拆弹成功）

为了让你在没有安装 IDA Free 的终端环境也能逐指令复现完全一致的动态状态变化，下面给出我们在本地对 `mini_bomb_p1` 执行等价 GDB 调试会话的**真实采集输出**（你在 IDA Free 右侧的 `General registers`、`Stack view` 和 `Hex View` 窗口看到的数值与之完全对应）：

#### 实验 A：喂入错误答案 `"hello bomb"`，亲眼验证 `RSI` 加载前后、`ZF` 标志位与防爆断点拦截

```text
# 准备错误测试文件: printf "hello bomb\n" > /tmp/wrong.txt
# 对应 IDA Free 在 Process options -> Parameters 填入 /tmp/wrong.txt
# 并在 0x40128b, 0x401292, 0x401297, 0x401299, explode_bomb(0x4011d6) 按 F2 下断

Breakpoint 1, 0x000000000040128b in phase_1 ()
--- [断点 1] 执行 lea rsi, [rip+0xdee] 之前 ---
rip            0x40128b            0x40128b <phase_1+8>
rsp            0x7fffffffd0a0      0x7fffffffd0a0          # sub rsp, 8 后已 16 字节对齐!
rdi            0x404060            4210784                 # 用户输入缓冲区指针
rsi            0x6d6f62206f6c6c65  7885629363996879973     # 注意! 此时 RSI 是上次调用残留的 ASCII "ello bom"!

Breakpoint 2, 0x0000000000401292 in phase_1 ()
--- [断点 2] 执行完 lea rsi 后、call strings_not_equal 之前 ---
rip            0x401292            0x401292 <phase_1+15>
rsp            0x7fffffffd0a0      0x7fffffffd0a0
rdi            0x404060            4210784
rsi            0x402080            4202624                 # RSI 已变为 0x402080!
(gdb) x/s $rdi
0x404060 <buf.0>:   "hello bomb"                           # 参数 1: 我们的错误输入
(gdb) x/s $rsi
0x402080:           "Border relations with Canada have never been better."  # 参数 2: 真正的通关暗语!

Breakpoint 3, 0x0000000000401297 in phase_1 ()
--- [断点 3] 按 F8 步过 strings_not_equal 后 ---
rip            0x401297            0x401297 <phase_1+20>
rax            0x1                 1                       # 返回值 EAX == 1（不相等!）
eflags         0x283               [ CF SF IF ]

Breakpoint 4, 0x0000000000401299 in phase_1 ()
--- [断点 4] 执行完 test eax, eax 后、执行 jne 0x4012a0 之前 ---
rip            0x401299            0x401299 <phase_1+22>
rax            0x1                 1
eflags         0x202               [ IF ]                  # 观察标志位: CF/SF/OF 被清零, 且 ZF=0!

Breakpoint 5, 0x00000000004011d6 in explode_bomb ()
--- [断点 5] jne 跳转成立，但被防爆断点成功拦停在 explode_bomb 第 1 条指令! ---
rip            0x4011d6            0x4011d6 <explode_bomb>
rsp            0x7fffffffd098      0x7fffffffd098
(gdb) bt
#0  0x00000000004011d6 in explode_bomb ()
#1  0x00000000004012a5 in phase_1 ()
#2  0x000000000040137e in main ()
```

看到断点 5 的神奇效果了吗？虽然输入错了、程序也走进了死亡分支，但因为我们提前在 `explode_bomb` 入口按了 **`F2`**，程序在打印 `"BOOM!!!"`（以及真实 CMU 作业里向评分服务器发送扣分报文）**之前**被死死冻住！此时在 IDA Free 中只需按 `Ctrl + F2` 终止进程，毫发无损！

#### 实验 B：将正确暗语写入 `answers.txt`，动态验证通关路径

把断点 2 提取到的字符串完整写入 `/tmp/answers.txt`，重新运行并在 `0x401297`（`test eax, eax`）处观察寄存器与标志位：

```text
Breakpoint 1, 0x0000000000401297 in phase_1 ()
rip            0x401297            0x401297 <phase_1+20>
rax            0x0                 0                       # strings_not_equal 返回 0!
rdi            0x4020b4            4202676
rsi            0x402080            4202624
eflags         0x246               [ PF ZF IF ]            # 注意 ZF 已经置 1!

# 单步执行 test eax, eax 到达 0x401299 (jne 0x4012a0)
rip            0x401299            0x401299 <phase_1+22>
rax            0x0                 0
eflags         0x246               [ PF ZF IF ]            # ZF=1 -> jne 条件不成立 -> 顺流执行 add rsp, 8; ret!

# 按 F9 继续运行:
Phase 1 defused. How about the next one?
[Inferior 1 (process 37082) exited normally]
```

#### 拓展思考：直接在调试器里把 `EAX` 改成 `0` 强制“作弊”过关行不行？

在 IDA Free 的 `General registers` 窗口里右键 `EAX` 选择 `Modify value` 改成 `0`（等价于在 GDB 中执行 `set $eax = 0`），哪怕我们喂入的是错误输入 `"hello bomb"`，程序也会瞬间跳过 `explode_bomb` 并打印通关提示（本地实测如下）：

```text
Breakpoint 1, 0x0000000000401297 in phase_1 ()
(gdb) p/x $eax
$1 = 0x1
(gdb) set $eax = 0
(gdb) c
Phase 1 defused. How about the next one?
[Inferior 1 (process 37135) exited normally]
```

但请务必分清**两种场景的本质区别**：
- **在 CMU Binary Bomb 作业中不能只靠改寄存器/Patch**：第一，你的目标是算出**真实输入串**放进 `answers.txt` 才能永久通过验证并解锁隐藏彩蛋关（Secret Phase）；第二，强行绕过前几关会破坏后续依赖前面状态（或评分校验）的流程。
- **在真实逆向与漏洞/恶意软件分析中，改寄存器/改标志位（ZF）却是顶级神技**：例如分析带反调试检测（`IsDebuggerPresent()` / `ptrace()`）的木马，或在动态验证某个未触发分支逻辑时，在 `test eax, eax` 后直接翻转 `ZF` 标志位，能让你 1 秒绕过授权检查或反调试暗桩，直达核心恶意载荷！

---

> [!WARNING]
> **常见坑点与避坑指南（Binary Bomb + IDA Free 四大高频翻车现场）**
>
> 1. **未先在 `explode_bomb` 下断点就盲按 `F9`**：很多初学者把断点只下在 `phase_2` 上，结果 `answers.txt` 里第一行少了个标点，程序刚一跑就在 `phase_1` 直接引爆！**铁律：每次新建/重启调试会话，第一眼先检查 `explode_bomb` 入口的红色断点图标是否激活。**
> 2. **在 `lea rsi, [rip+0xdee]` 执行“之前”就去查看 `RSI` 内存**：正如我们上面实验 A 断点 1 实测拍到的惊人画面——在 `0x40128b` 这一行停住时，`lea` **尚未执行**，`RSI` 里装着上一个函数 `strlen` 留下的残余数据 `0x6d6f62206f6c6c65`（去解引用直接报错 `Cannot access memory`）！**必须再按一次 `F8` 让指令执行完毕，停在 `call strings_not_equal` 那一行再去查看参数寄存器。**
> 3. **Windows 记事本编辑 `answers.txt` 混入 CRLF（`\r\n`）导致永远报错**：这是 Linux VM / WSL 学员最高频的“灵异事件”！在 Windows 下保存的文本文件行尾是两字节 `\r\n`（`0x0d 0x0a`），而 Linux 版 `read_line()` 通常只去掉末尾的 `\n`（`0x0a`），导致你输入的字符串末尾偷偷黏着一个看不见的 `\r`（`0x0d`），`string_length` 永远比参考串多 1 个字节！解决方法：用 `file answers.txt` 检查，若出现 `CRLF line terminators`，立即执行 `sed -i 's/\r$//' answers.txt` 或 `dos2unix answers.txt` 转为纯 LF 换行！
> 4. **试图在 Windows 宿主机直接用 IDA Free 本地运行 Linux ELF 炸弹**：IDA Free 可以完美**静态反汇编** Linux ELF（在 Windows 上看 CFG 和 `.rodata` 完全没问题！），但 Windows 内核无法原生执行 Linux ELF 程序，因此 `Local Windows debugger` 不能直接跑 ELF 文件。若想同时在 IDA Free 里动态调试 Linux ELF 炸弹，请在 Linux 虚拟机（如 Ubuntu VM）里安装 Linux 版 IDA Free 并启用 `Local Linux debugger`，或采用“宿主机 IDA Free 静态看图 + 终端 GDB 动态验证”的黄金双屏组合！

---

> [!TIP]
> **逆向视角衔接（从 OST2 Arch1001 迈向阶段 3：你的真正征程才刚刚开始！）**
> 恭喜你学完 **OST2 Architecture 1001: x86-64 Assembly** 的全部 69 课！如果此刻你打算独立打通剩余的 **Phase 2–Phase 6**，不妨记住这份“降维打击清单”：
> - **Phase 2**：在 IDA Graph View 里寻找向回指的循环边，重点盯紧 `sscanf` 传参（6 个整数存进栈数组 `[rsp+0x00]` 到 `[rsp+0x14]`）与递推规律；
> - **Phase 3**：一眼识别 `jmp QWORD PTR [rax*8 + jump_table]`（第 38 课 `SwitchExample.c` 的真实化身！）；
> - **Phase 4**：画出递归函数 `func4` 的参数寄存器 `EDI / ESI / EDX` 变化树（经典二分搜索递归）；
> - **Phase 5**：关注 `and al, 0x0f` 位掩码取低 4 位作为 16 字节码表索引（第 43–44 课 `BitmaskExample.c` 实战复现！）；
> - **Phase 6**：画内存草图追踪结构体链表节点指针（`[rax+0x08]` 指向 `next` 节点，第 19–21 课 `StructLocalVariable.c` 终极考验！）。
>
> 当你亲手靠读汇编拆除全部 6 关炸弹后，无论是后面进阶学习 **Ghidra / IDA Pro / x64dbg / Frida** 还是剖析真实恶意软件与 CVE 漏洞，你都已经拥有了绝大多数初学者所欠缺的“透过字节看穿逻辑”的底层内功！

---

## 课后动手小练习

### 练习 1：纯手工破译 RIP 相对寻址与 `.rodata` 小端字节

假设你在 IDA Free 的 Text View 中截获了一段疑似 Phase 1 变体的 x86-64 汇编（Intel 语法）以及对应地址处的内存十六进制转储，请**纯手工计算**出参考字符串的起始虚拟地址，并还原出完整的通关字符串：

```asm
0000000000401400 <phase_1_custom>:
  401400:  48 83 ec 08             sub    rsp, 0x8
  401404:  48 8d 35 15 1c 00 00    lea    rsi, [rip+0x1c15]
  40140b:  e8 13 fe ff ff          call   401223 <strings_not_equal>
  401410:  85 c0                   test   eax, eax
  401412:  74 05                   je     401419 <phase_1_custom+0x19>
  401414:  e8 bd fd ff ff          call   4011d6 <explode_bomb>
  401419:  48 83 c4 08             add    rsp, 0x8
  40141d:  c3                      ret
```

已知 `.rodata` 在 `0x403020` 附近的原始字节为：

```text
00403020:  49 44 41 20 46 72 65 65  20 52 6f 63 6b 73 21 00
```

思考以下 3 个问题：
1. `lea rsi, [rip+0x1c15]` 计算得到的目标虚拟地址精确是多少？
2. `0x403020` 处隐藏的 ASCII 字符串是什么？
3. 对比本课正文里的 `jne 4012a0`，这段代码改成了 `je 401419`，那么在 IDA Graph View 中，**通往安全返回块（`0x401419`）的箭头是什么颜色（绿还是红）？**

<details><summary>点击查看参考答案与解析</summary>

1. **计算目标虚拟地址**：
   - `lea` 指令起始地址为 `0x401404`，长度 7 字节，因此**下一条指令（`call`）的地址**为 `0x40140b`；
   - RIP 相对寻址以**下一条指令地址**为基准：`0x40140b + 0x1c15 = 0x403020`！
   - （*验算技巧*：`0x0b + 0x15 = 0x20`，`0x1400 + 0x1c00 = 0x3000`，拼起来正好是 `0x403020`。）
2. **还原 ASCII 字符串**（逐字节查 ASCII 码表，直到 `0x00` 结束）：
   - `49 44 41 20` = `"IDA "`
   - `46 72 65 65 20` = `"Free "`
   - `52 6f 63 6b 73 21` = `"Rocks!"`
   - `00` = `'\0'`
   - 完整通关字符串为：**`IDA Free Rocks!`**。
3. **IDA Graph View 箭头颜色判断**：
   - 在本段代码中，`je 401419` 的跳转目标直接就是安全返回块 `0x401419`（当 `EAX == 0`、`ZF == 1` 时跳转**成立 / Taken**）；
   - 依据 IDA 配色规则（绿线 = Taken，红线 = Not Taken / Fall-through），此时通往安全返回块的变成了**绿色箭头**，而直落执行 `call explode_bomb` 的变成了**红色箭头**！这也提醒我们：逆向时千万别死背“红线安全、绿线爆炸”，必须结合具体跳转指令（`je` vs `jne`）判断逻辑方向！

</details>

---

### 练习 2：火眼金睛辨 ABI——一眼判断平台、传参寄存器与栈帧对齐

下面给出一段从未知 64 位二进制中提取的校验函数反汇编片段（未告知操作系统平台）：

```asm
sub_140001050:
  sub    rsp, 0x28
  lea    rdx, [rip+0x2fa4]      ; 指向 "OpenSecurityTraining2"
  call   sub_140001100
  test   eax, eax
  jne    loc_140001070
  add    rsp, 0x28
  ret
loc_140001070:
  call   sub_140001200
  int    3
```

请回答：
1. 该二进制是 **Linux ELF（System V AMD64）** 还是 **Windows PE（Microsoft x64）**？请列出至少 **3 条铁证**。
2. 当执行到 `call sub_140001100` 时，**用户输入的字符串指针**存放在哪个寄存器中？
3. 为什么开头要减去 `0x28`（40 字节）而不是 `0x20`（32 字节）？

<details><summary>点击查看参考答案与解析</summary>

1. **这是 Windows x64 PE 二进制（Microsoft x64 ABI）**，3 条铁证如下：
   - **铁证 1（栈帧特征）**：函数无局部变量却开辟了 `0x28`（40 字节）栈空间，正是 Windows x64 标志性的 **32 字节 Shadow Space + 8 字节对齐**；
   - **铁证 2（传参寄存器）**：第 2 个参数（硬编码字符串地址）装入了 **`RDX`**（Windows 顺序为 `RCX, RDX, R8, R9`），而非 Linux 的 `RSI`；
   - **铁证 3（默认镜像基址特征）**：函数虚拟地址 `0x140001050` 是 Windows 64 位 MSVC 默认 PE 镜像基址 `0x140000000` 附近的典型地址（而 Linux 非 PIE ELF 通常位于 `0x401000` 附近）。
2. **用户输入指针位于 `RCX` 中**：
   - Microsoft x64 ABI 规定第 1 个整数/指针参数由 **`RCX`** 传递；`sub_140001050` 没有修改 `RCX`，直接将其透传作为 `sub_140001100(RCX=用户输入, RDX=参考串)` 的第 1 个参数。
3. **为什么是 `0x28` 而不是 `0x20`**：
   - 上游调用方执行 `call sub_140001050` 压入了 8 字节返回地址，使 `RSP` 偏离 16 字节边界 8 字节；
   - 如果只执行 `sub rsp, 0x20`，虽然腾出了 32 字节 Shadow Space，但 `RSP % 16` 依然等于 `8`（违反 16 字节对齐规定）；
   - 再多减 `0x8` 凑成 `0x28`（`8 + 40 = 48 = 16 * 3`），便同时满足了 **32 字节 Shadow Space** 与 **16 字节栈对齐**两大硬性要求！

</details>

---

### 练习 3：进阶动手挑战——编译去符号（Stripped）+ 简单异或加密版 Phase 1 并独立拆解

请把本课第二节的 `mini_bomb_p1.c` 做一个迷你升级挑战：
1. 修改 `phase_1`，不再把明文字符串直接放在 `.rodata`，而是存放一个经过单字节异或（例如每个字节与 `0x55` 异或）加密后的字节数组，在 `phase_1` 中临时解码到局部栈数组后再传给 `strings_not_equal`；
2. 使用 `gcc -O1 -no-pie -s -o /tmp/mini_bomb_stripped /tmp/mini_bomb_p1_xor.c` 编译（注意 **`-s` 参数会彻底抹除全部函数名符号表**！）；
3. 假装自己完全忘了明文是什么，分别尝试用 **静态法**（`strings` + `objdump`/IDA Free 找 `"BOOM!!!"` 交叉引用）与 **动态法**（在 `strings_not_equal` 对应的未知函数处下断，待解码完成后直接读取参数寄存器指向的明文内存）把它拆解出来！

<details><summary>点击查看参考答案与解析</summary>

这道实战题模拟了真实逆向工程里最常见的**“静态明文隐藏 + 动态内存现形”**对抗场景！完整参考实验代码与拆解思路如下：

1. **改造 `phase_1` 的异或解码片段**（将明文 `"OST2_Done!"` 逐字节与 `0x55` 异或后存入局部或全局数组）：

```c
// "OST2_Done!" 每个字节 ^ 0x55 的结果:
// 'O'(0x4f)^0x55=0x1a, 'S'(0x53)^0x55=0x06, 'T'(0x54)^0x55=0x01, '2'(0x32)^0x55=0x67,
// '_'(0x5f)^0x55=0x0a, 'D'(0x44)^0x55=0x11, 'o'(0x6f)^0x55=0x3a, 'n'(0x6e)^0x55=0x3b,
// 'e'(0x65)^0x55=0x30, '!'(0x21)^0x55=0x74
static const unsigned char enc_secret[] = {
    0x1a, 0x06, 0x01, 0x67, 0x0a, 0x11, 0x3a, 0x3b, 0x30, 0x74
};

__attribute__((noinline))
void phase_1(const char *input) {
    char decoded[16];
    for (size_t i = 0; i < sizeof(enc_secret); i++) {
        decoded[i] = (char)(enc_secret[i] ^ 0x55);
    }
    decoded[sizeof(enc_secret)] = '\0';
    if (strings_not_equal(input, decoded)) {
        explode_bomb();
    }
}
```

2. **用 `strings` 检验隐藏效果**：编译加上 `-s`（strip）后，运行 `strings /tmp/mini_bomb_stripped | grep OST2` 将一无所获——说明静态裸搜字符串已失效！
3. **IDA Free / GDB 双轨破局套路**：
   - **第一步定位函数（无符号突破口）**：按 `Shift + F12` 搜 `"BOOM!!!"` → 按 `X` 跳入 `explode_bomb`（此时叫 `sub_4011d6`）→ 再按 `X` 顺藤摸瓜定位 `phase_1`（`sub_4012xx`）；
   - **第二步动静结合秒杀异或加密**：在 `phase_1` 的 Graph View 中，即使不想手算 `xor reg, 0x55` 循环，只要在解密循环**之后**紧接着的 `call sub_xxx`（即 `strings_not_equal`）处按 **`F2`** 下断，启动调试运行到该断点时，程序已经替我们完成了全部异或解密——此时直接查看 **`RSI`**（Linux）或 **`RDX`**（Windows）指向的栈内存，`decoded` 缓冲区里就会清清楚楚躺着明文 **`"OST2_Done!"`**！
   - *核心心法*：静态分析帮你找到“明文必然浮出水面的咽喉要道”，动态调试让你坐享程序自己算好的明文结果——这正是后续恶意软件脱壳与加壳 CrackMe 分析的通用终极哲学！

</details>

<!-- NEXT_STEP_NAV_START -->
---

> ⬅️ 上一课：[课程结语与 x86-64 结业总复习手册](./68-class-conclusion-architecture-1001-x86-64-assembly.md) ｜ 📖 [本课目录](./README.md) ｜ ➡️ 下一站：[主线推荐下一站](../../stage-03-re-mindset-and-tools/01-liveoverflow-binary-exploitation/01-liveoverflow-channel-introduction-and-backstory-bin-0x00.md)

> [!TIP]
> **🧭 🎉 恭喜完成【2.1 OST2 x86-64 汇编主课（69 课）】！**
>
> - **主线推荐下一站**：[直接进入 **阶段 3：LiveOverflow 逆向思维启蒙（先看第 01–20 课）** 与 Ghidra/GDB 实战](../../stage-03-re-mindset-and-tools/01-liveoverflow-binary-exploitation/01-liveoverflow-channel-introduction-and-backstory-bin-0x00.md)
> - **移动端/嵌入式选修**：[如果你打算专攻 Android Native 或嵌入式固件，可顺手学完 **2.2 ARM 汇编（11 课）** 再进阶段 3](../02-lauriewired-arm-assembly/01-arm-assembly-lesson-1-mov-exit-syscall.md)
