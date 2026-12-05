# Bomb Lab 第三关全流程实战拆解：Switch 语句与跳转表（2013 Day1 P11: Intro to REing Software - Phase 3 Walkthrough）

> 📍 **当前位置**：[首页](../../README.md) › [🧭 通关向导](../../LEARNING-PATH.md) › [阶段 4](../README.md) › [4.4 经典软件逆向方法论（OST 2013）](./README.md) › 第 11 / 24 课

> | 项目 | 内容 |
> | :--- | :--- |
> | **所属阶段** | [阶段 4：系统化静态/动态分析 + Windows PE/x64dbg 过渡 + 刷题通关](../README.md) |
> | **所属课程** | [4.4 OST — Intro Reverse Engineering Software](./README.md)（第 11 / 24 课） |
> | **原视频 / 课程直达** | [YouTube 原视频（22:21）](https://www.youtube.com/watch?v=mfITPEp4Xew&list=PLUFkSN0XLZ-nXcDG89jS9iqKBnNHmz7Qw&index=11) ｜ [OST 课程播放列表](http://bit.ly/1bkY6T4) |
> | **时长 / 范围** | 22:21（Day 1 Part 11：Phase 3 Walkthrough） |
> | **前置知识** | 32 位 x86 汇编基础、`cdecl` 栈传参与函数栈帧、IDA Pro 基础视图切换、本课程第 4 课《基本逆向算法》及第 10 课《Phase 3 Introduction》 |
> | **资料溯源与严谨度标注** | 基于本集原视频元数据与对应核心逆向技术原理编写，原样本逐帧细节与偏移请对照原视频；文中实操代码为本地自编译的等价教学版 `phase3_lab.c`，其 32 位 x86 与 64 位 x86-64 反汇编、跳转表字节及 GDB 调试输出均在 Ubuntu 24.04（GCC 13.3）下实测验证 |

---

> [!NOTE]
> **经典 32 位与现代 64 位对照提示**：原课基于 2013 年的 **32 位 x86**（`EAX`/`ESP`/`EBP` 寄存器、`cdecl`/`stdcall` 调用约定）与经典 IDA Pro 静态视图演示。本教材在忠实还原原课 32 位跳转表分析方法论的同时，补充现代 **64 位 x86-64（PIE 相对偏移跳转表）** 与 **GDB / Ghidra** 对照视角，帮助你把古老但永不过时的底层规律直接迁移到现代二进制样本中。

## 本节学习目标

学完本课后，你将能够：

1. 将 OST 课程提出的**基本逆向算法（Basic RE Algorithm）**完整应用于 Bomb Lab Phase 3，按“输入解析 → 边界过滤 → 分支分发 → 终态校验”的顺序快速拆解多分支逻辑，避免逐行死读汇编。
2. 熟练识破 C 语言 `switch-case` 语句在编译后生成的两种核心跳转表形态——**32 位绝对地址跳转表**（`jmp DWORD PTR [eax*4 + base]`）与**现代 64 位相对偏移跳转表**（`movsxd` + `add` + `jmp rax`）。
3. 理解编译器为何用一条无符号条件跳转 `ja` 同时完成下界（`< 0`）与上界（`> max_case`）检查，并能手动结合小端序（Little-Endian）从 `.rodata` 节解码任意 `case` 的真实跳转目标地址。
4. 独立定位 `phase_3` 中的多组有效通关输入（Multiple Valid Solutions），在本地借助 `objdump`、`answers.txt` 与 GDB 完成静态推导与动态交叉验证。

## 核心英文术语对照表

| 英文术语 | 中文含义 | 本课核心理解 |
| :--- | :--- | :--- |
| **Switch Statement** | 多路分支语句 | C 语言中基于整型表达式值进行多路选择的控制流结构，是 Phase 3 的核心考查对象 |
| **Jump Table** | 跳转表 | 编译器在只读数据节中生成的一张地址或偏移数组，用于实现 $O(1)$ 时间复杂度的 `switch` 分发 |
| **Indirect Jump** | 间接跳转 | 跳转目标并非硬编码立即数，而是运行时从寄存器或内存表项中动态计算得出的 `jmp` 指令 |
| **Scaled-Index Addressing** | 比例变址寻址 | 如 `[eax*4 + table_base]` 的 x86 寻址模式，天然契合按 4 字节或 8 字节表项查表的场景 |
| **Unsigned Bounds Check** | 无符号边界检查 | 利用无符号比较指令 `ja`（Jump if Above）一步拦截负数与越界正数的经典编译优化手法 |
| **cdecl Calling Convention** | C 默认调用约定 | 32 位 x86 常见约定：参数从右向左压栈、返回值放 `EAX`、由调用者（Caller）执行 `add esp, N` 清理栈 |
| **Control Flow Graph (CFG)** | 控制流图 | IDA Pro / Ghidra 中将基本块按跳转关系连线而成的有向图；`switch` 在 CFG 中呈典型的“高扇出放射状” |
| **Switch Idiom** | 跳转表习惯模式 | 反汇编器用来自动识别间接跳转并恢复 `switch` 图形连线的指令模板；识别失败时需手动指定 |
| **Convergence Block** | 汇合基本块 | 多个 `case` 分支执行完各自逻辑后，通过 `jmp` 统一跳回执行后续公共校验或返回的代码块 |
| **Fall-through** | 分支贯穿 | `switch` 某分支漏写 `break` 时，控制流继续顺序落入下一个 `case` 执行的语法特性与常见陷阱 |
| **Relative Offset Table** | 相对偏移跳转表 | 现代 PIE/x86-64 二进制中常用的跳转表：表项存 32 位有符号偏移，运行时加上表基址得到真实代码地址 |
| **Multiple Valid Solutions** | 多解特性 | 由于 `switch` 每个合法 `case` 都有独立对应的校验条件，Phase 3 往往存在多组等价的合法通关答案 |

## 一、复盘“基本逆向算法”：拆解 Phase 3 的四步路线图

在上一课（Phase 3 Introduction）中，我们已经从概念上认识了 `switch-case` 语句在控制流图（CFG）中的“扇形爆发”特征。然而，真正面对一个包含上百条指令的 `phase_3` 函数时，初学者最容易犯的错误是**一头扎进第 1 行汇编，试图把所有 8 个分支一字不漏地翻译完**。

在 Frank Poz 的 OST 逆向方法论中，拆解 Phase 3 必须严格遵循**先主干、后枝叶**的四步拆解路线图：

1. **找入口与输入契约**：定位格式化输入函数（如 `sscanf`），还原格式字符串与参数个数校验，明确输入长什么样（例如“整数 + 字符 + 整数”）。
2. **找守门员（Bounds Check）与分发器（Dispatcher）**：锁定 `cmp` + `ja` 边界检查和紧随其后的间接跳转指令，确定合法 `case` 的取值范围（如 `0..7`）以及跳转表在 `.rodata` 中的基址。
3. **择一路径穿透（或全表建档）**：无需把所有分支同时塞进大脑。只需从跳转表挑出任意一条合法表项（例如 `case 3`），追踪它对剩余变量的校验约束。
4. **追踪汇合块与动态验证**：看清各 `case` 跳出后是否还有**公共收尾校验**（例如对字符 `ch` 的统一比较），将推导出的答案写入 `answers.txt` 并用调试器交叉验证。

下面这张流程图完整展示了经典 `phase_3` 的运行时控制流骨架：

```mermaid
flowchart TD
    A["入口: phase_3(input)"] --> B["调用 sscanf 解析三个输入: idx, ch, val"]
    B --> C{"返回值是否小于等于 2?"}
    C -- "是 (参数不足)" --> Z["调用 explode_bomb 终止"]
    C -- "否 (成功解析 3 项)" --> D{"无符号比较: idx 是否大于 7?"}
    D -- "是 (负数或大于 7)" --> Z
    D -- "否 (0 到 7 合法)" --> E["查 .rodata 跳转表并间接跳转"]
    E --> F0["case 0: 校验 val 并设期望字符"]
    E --> F3["case 3: 校验 val 并设期望字符"]
    E --> F7["case 7: 校验 val 并设期望字符"]
    F0 -- "val 不符" --> Z
    F3 -- "val 不符" --> Z
    F7 -- "val 不符" --> Z
    F0 -- "val 匹配" --> G["汇合块: 比较输入字符 ch 与期望字符"]
    F3 -- "val 匹配" --> G
    F7 -- "val 匹配" --> G
    G -- "字符不符" --> Z
    G -- "字符匹配" --> H["拆除成功: 清理栈帧并 ret 返回"]
```

看懂了这张宏观骨架图，再去看反汇编代码，你会发现原本密密麻麻的指令瞬间被切分成了 4 个职责单一的小模块。

## 二、搭建本地等价教学实验：同时生成 32 位经典视图与 64 位现代视图

为了让你不依赖原视频截图也能亲手编译、反汇编并单步验证每一个字节偏移，我们编写一份与经典 Bomb Lab Phase 3 机制完全等价的教学程序 `phase3_lab.c`。你可以将其保存到本地实验目录并复现下文全部命令。

> 注意：以下常量（如 `412`/`'k'`、`640`/`'t'` 等）均为本教材等价教学样本的专属参数，原视频 OST 样本的具体常量请以原视频或官方课件为准。

```c
// phase3_lab.c —— Bomb Lab Phase 3 等价教学实验程序
#include <stdio.h>
#include <stdlib.h>

// 使用 noreturn 属性告知编译器该函数不会返回，避免生成冗余收尾代码
__attribute__((noreturn))
void explode_bomb(void) {
    puts("BOOM!!! The bomb has blown up."); // 打印引爆提示
    exit(1);                                // 非零退出码终止进程
}

void phase_3(const char *input) {
    int idx = 0;        // 第 1 个输入：switch 分支索引（预期 0..7）
    char ch = 0;        // 第 2 个输入：待校验的单个字符
    int val = 0;        // 第 3 个输入：分支专属整型校验值
    char expected = 0;  // 存放当前分支期望匹配的字符

    // 1. 解析格式 "%d %c %d"，必须成功匹配全部 3 项
    if (sscanf(input, "%d %c %d", &idx, &ch, &val) < 3) {
        explode_bomb();
    }

    // 2. 8 路稠密 switch：编译器优化为 .rodata 跳转表
    switch (idx) {
        case 0: expected = 'k'; if (val != 412) explode_bomb(); break;
        case 1: expected = 'm'; if (val != 825) explode_bomb(); break;
        case 2: expected = 'r'; if (val != 193) explode_bomb(); break;
        case 3: expected = 't'; if (val != 640) explode_bomb(); break;
        case 4: expected = 'p'; if (val != 307) explode_bomb(); break;
        case 5: expected = 'w'; if (val != 951) explode_bomb(); break;
        case 6: expected = 'd'; if (val != 518) explode_bomb(); break;
        case 7: expected = 'z'; if (val != 274) explode_bomb(); break;
        default: explode_bomb(); // 越界或负数直接引爆
    }

    // 3. 公共汇合校验：核对输入字符是否与对应分支一致
    if (ch != expected) {
        explode_bomb();
    }
}

int main(int argc, char **argv) {
    FILE *fp = stdin;   // 默认从标准输入读取
    char buf[128];      // 行缓冲区

    // 支持类似 Bomb Lab 的 answers.txt 文件传参模式
    if (argc > 1) {
        fp = fopen(argv[1], "r");
        if (!fp) { perror("fopen"); return 1; }
    }
    if (!fgets(buf, sizeof(buf), fp)) {
        explode_bomb();
    }
    phase_3(buf);
    puts("Phase 3 defused! Halfway there!");
    if (fp != stdin) fclose(fp);
    return 0;
}
```

在 Ubuntu 24.04（GCC 13.3）下，我们可以用两条命令分别得到**经典 32 位 x86 目标文件**（无需安装 32 位 libc 也能用 `-c` 编出纯粹的 32 位机器码来对照原课！）和**现代 64 位可执行文件**：

```bash
# 1. 编译 64 位可执行文件（关闭 PIE 与金丝雀，便于初学者清晰观察地址与栈布局）
gcc -O1 -no-pie -fno-stack-protector phase3_lab.c -o phase3_lab64

# 2. 若想观察纯 32 位 x86 汇编（还原 OST 2013 风格）：
#    将上述 phase_3 与 extern 声明单独存为 phase3_32.c，再用 -m32 -c 编译为目标文件
gcc -m32 -O1 -fno-pic -fno-stack-protector -fno-omit-frame-pointer -c phase3_32.c -o phase3_32.o

# 3. 分别反汇编并查看 .rodata 跳转表内容
objdump -dr -M intel phase3_32.o
objdump -s -j .rodata phase3_32.o
```

## 三、逐段精读 32 位 x86 汇编：还原 OST 原课的分析现场

现在假设我们看不到源代码，只面对 `objdump -dr -M intel phase3_32.o`（或 IDA Pro 的 32 位反汇编窗口）。我们严格按四步法把它彻底拆解干净。

### 第一步：还原 `sscanf` 参数布局与 32 位 `cdecl` 栈帧

先看函数入口到 `sscanf` 返回值判断这一段真实编译输出：

```asm
00000000 <phase_3>:
   0: 55                    push   ebp                      ; 保存旧栈帧基址
   1: 89 e5                 mov    ebp,esp                  ; 建立当前函数栈帧
   3: 83 ec 24              sub    esp,0x24                 ; 为局部变量与对齐预留 36 字节栈空间
   6: c7 45 f4 00 00 00 00  mov    DWORD PTR [ebp-0xc],0x0  ; 局部变量 A (4 字节 int) = 0
   d: c6 45 f3 00           mov    BYTE PTR [ebp-0xd],0x0   ; 局部变量 B (1 字节 char) = 0
  11: c7 45 ec 00 00 00 00  mov    DWORD PTR [ebp-0x14],0x0 ; 局部变量 C (4 字节 int) = 0
  18: 8d 45 ec              lea    eax,[ebp-0x14]           ; 取变量 C 的地址 (&val)
  1b: 50                    push   eax                      ; 第 5 参（最右）入栈：&val
  1c: 8d 45 f3              lea    eax,[ebp-0xd]            ; 取变量 B 的地址 (&ch)
  1f: 50                    push   eax                      ; 第 4 参入栈：&ch
  20: 8d 45 f4              lea    eax,[ebp-0xc]            ; 取变量 A 的地址 (&idx)
  23: 50                    push   eax                      ; 第 3 参入栈：&idx
  24: 68 00 00 00 00        push   0x0                      ; 第 2 参入栈：格式串地址（重定位指向 "%d %c %d"）
  29: ff 75 08              push   DWORD PTR [ebp+0x8]      ; 第 1 参（最左）入栈：传入的 input 指针
  2c: e8 fc ff ff ff        call   2d <phase_3+0x2d>        ; 调用 sscanf(input, "%d %c %d", &idx, &ch, &val)
  31: 83 c4 20              add    esp,0x20                 ; cdecl 调用者清栈
  34: 83 f8 02              cmp    eax,0x2                  ; 比较 sscanf 返回值与 2
  37: 7e 14                 jle    4d <phase_3+0x4d>        ; 若返回值 <= 2（有符号），跳去 explode_bomb
```

逆向老手在这一小段中立刻可以画出如下栈帧映射图，并**第一时间在 IDA Pro / Ghidra 中把栈偏移重命名为可读变量名**（按快捷键 `N` 或 `L`）：

```text
高地址
+---------------------------------------+
|  [ebp + 0x08]  input (const char *)   | <-- 调用 phase_3 时压入的实参
+---------------------------------------+
|  [ebp + 0x04]  Saved EIP (返回地址)   |
+---------------------------------------+
|  [ebp + 0x00]  Saved EBP (旧帧指针)   | <-- 当前 EBP 指向此处
+---------------------------------------+
|  [ebp - 0x0c]  idx   (int, 4 bytes)   | <-- 对应 "%d" 第 1 项
+---------------------------------------+
|  [ebp - 0x0d]  ch    (char, 1 byte)   | <-- 对应 "%c" 第 2 项
+---------------------------------------+
|  [ebp - 0x14]  val   (int, 4 bytes)   | <-- 对应 "%d" 第 3 项
+---------------------------------------+
|     ... 对齐填充与函数调用参数区 ...   |
|  push &val   (第 5 参，最先压栈)       |
|  push &ch    (第 4 参)                |
|  push &idx   (第 3 参)                |
|  push fmt    (第 2 参: "%d %c %d")    |
|  push input  (第 1 参，最后压栈)       | <-- call sscanf 前 ESP 指向此处
+---------------------------------------+
低地址
```

仅仅通过 `MOV DWORD PTR`（4 字节）、`MOV BYTE PTR`（1 字节）和压栈顺序（`cdecl` 从右向左压栈），哪怕符号完全被剥离，我们也已经 100% 确定了三个局部变量的**类型、大小和含义**！

### 第二步：识破“无符号上界检查”与“32 位经典绝对地址跳转表”

紧接着 `sscanf` 校验通过后，映入眼帘的是整个 Phase 3 最具标志性的四条指令：

```asm
  39: 83 7d f4 07           cmp    DWORD PTR [ebp-0xc],0x7  ; 将 idx 与 7 比较
  3d: 0f 87 c6 00 00 00     ja     109 <phase_3+0x109>      ; 若 (unsigned)idx > 7，跳至 default -> explode_bomb
  43: 8b 45 f4              mov    eax,DWORD PTR [ebp-0xc]  ; eax = idx（此时已确保 0 <= idx <= 7）
  46: ff 24 85 00 00 00 00  jmp    DWORD PTR [eax*4+0x0]    ; 间接跳转！重定位表指向 .rodata 跳转表基址
                            ; 49: R_386_32 .rodata
```

这里暗藏两个编译器“神级惯用手法”，在逆向生涯中会遇到成百上千次：

1. **为什么是无符号跳转 `ja`（Jump if Above），而不是有符号跳转 `jg`（Jump if Greater）？**
   假设用户在输入中填了一个负数 `idx = -1`。在 32 位补码表示下，`-1` 的二进制位模式是 `0xFFFFFFFF`。当 CPU 执行无符号比较 `ja` 时，它把 `0xFFFFFFFF` 视为无符号整数 `4,294,967,295`，显然远大于 `7`，于是直接触发 `ja` 跳往 `default`（引爆）！编译器用**一条比较 + 一条跳转**就同时把 `idx < 0` 和 `idx > 7` 两个非法区间一网打尽。如果原 C 代码写的是 `case 10..17`，编译器则会先执行 `sub eax, 0xa`，再比较 `cmp eax, 0x7; ja default`——本质完全相同！
2. **比例变址间接跳转 `jmp DWORD PTR [eax*4 + base]`**：
   在 32 位平台上，每个代码指针占 4 字节，因此地址计算公式就是 `*(uint32_t *)(table_base + idx * 4)`。CPU 从 `.rodata` 中取出第 `idx` 个 4 字节目标地址，直接装入 `EIP` 完成 $O(1)$ 跳转。

> [!TIP]
> **逆向视角衔接（IDA Pro / Ghidra 跳转表识别）**：在 IDA Pro 的图形视图（Graph View）中，成功识别跳转表后，分发基本块下方会整齐垂下 8 条标着 `case 0`、`case 1` … `case 7` 的彩色箭头。如果你在分析加壳、混淆或非标准编译器生成的样本时，发现反汇编器卡在 `jmp [eax*4 + base]` 无法展开后续分支，可以在 IDA Pro 中选中该间接跳转指令，使用菜单 `Edit -> Other -> Specify switch idiom` 手动指定表基址、表项字节数与 `case` 总数；在 Ghidra 中则可右键调用 `References -> Add/Edit` 或运行脚本修正 `SwitchOverride`。

### 第三步：手工解码 `.rodata` 跳转表与全部 8 条分支

让我们查看 `objdump -s -j .rodata phase3_32.o` 输出的真实字节内容：

```text
Contents of section .rodata:
 0000 52000000 70000000 85000000 9a000000  R...p...........
 0010 af000000 c4000000 d9000000 f1000000  ................
```

记住 x86 是**小端序（Little-Endian，低字节存低地址）**：每 4 个字节反序读出，就是对应 `case` 在 `.text` 中的偏移量！例如前 4 字节 `52 00 00 00` 读作 `0x00000052`，第 4 组（`idx = 3`，位于偏移 `3 * 4 = 0x0c`）的 `9a 00 00 00` 读作 `0x0000009a`。

现在我们对照 `.text` 中每个跳转目标偏移处的真实指令（节选 `case 0`、汇合块与 `case 3`）：

```asm
; --- case 0（跳转表索引 0 -> 0x52）---
  52: 81 7d ec 9c 01 00 00  cmp    DWORD PTR [ebp-0x14],0x19c ; 比较 val 与 0x19c (十进制 412)
  59: 75 10                 jne    6b <phase_3+0x6b>          ; 不等则跳去 explode_bomb
  5b: b8 6b 00 00 00        mov    eax,0x6b                   ; expected = 0x6b (ASCII 'k')
; --- 公共汇合块（位于 0x60，case 0 直接顺序落入！）---
  60: 38 45 f3              cmp    BYTE PTR [ebp-0xd],al      ; 比较输入字符 ch 与 expected(al)
  63: 0f 85 a5 00 00 00     jne    10e <phase_3+0x10e>        ; 不等则跳去 explode_bomb
  69: c9                    leave                             ; 恢复 esp 与 ebp
  6a: c3                    ret                               ; 通关返回！

; --- case 3（跳转表索引 3 -> 0x9a）---
  9a: 81 7d ec 80 02 00 00  cmp    DWORD PTR [ebp-0x14],0x280 ; 比较 val 与 0x280 (十进制 640)
  a1: 75 07                 jne    aa <phase_3+0xaa>          ; 不等则跳去 explode_bomb
  a3: b8 74 00 00 00        mov    eax,0x74                   ; expected = 0x74 (ASCII 't')
  a8: eb b6                 jmp    60 <phase_3+0x60>          ; 跳回 0x60 处的公共汇合块核对字符！
```

细心观察 `0x5b` 到 `0x60`：编译器非常聪明地把**公共汇合块（Convergence Block）**紧挨着 `case 0` 摆放，因此 `case 0` 省掉了一条 `jmp 60`，直接顺序执行进入 `cmp BYTE PTR [ebp-0xd], al`；而 `case 1` 到 `case 7` 则在给 `eax` 赋完期望字符后，统一 `jmp 60` 汇合！

顺着跳转表的 8 个表项依次检查，我们可以把全部 8 组有效通关解完整建档：

| `idx`（分支号） | `.rodata` 小端字节 | 跳转目标偏移 | `val` 十六进制 / 十进制 | `eax` 十六进制 / ASCII | 完整合法通关输入 |
| :---: | :---: | :---: | :---: | :---: | :--- |
| `0` | `52 00 00 00` | `0x52` | `0x19c` / `412` | `0x6b` / `'k'` | `0 k 412` |
| `1` | `70 00 00 00` | `0x70` | `0x339` / `825` | `0x6d` / `'m'` | `1 m 825` |
| `2` | `85 00 00 00` | `0x85` | `0xc1` / `193` | `0x72` / `'r'` | `2 r 193` |
| `3` | `9a 00 00 00` | `0x9a` | `0x280` / `640` | `0x74` / `'t'` | `3 t 640` |
| `4` | `af 00 00 00` | `0xaf` | `0x133` / `307` | `0x70` / `'p'` | `4 p 307` |
| `5` | `c4 00 00 00` | `0xc4` | `0x3b7` / `951` | `0x77` / `'w'` | `5 w 951` |
| `6` | `d9 00 00 00` | `0xd9` | `0x206` / `518` | `0x64` / `'d'` | `6 d 518` |
| `7` | `f1 00 00 00` | `0xf1` | `0x112` / `274` | `0x7a` / `'z'` | `7 z 274` |

> [!WARNING]
> **Phase 3 实战三大高频避坑指南**：
> 1. **警惕 `switch` 漏写 `break` 造成的分支贯穿（Fall-through）**：不少 Bomb Lab 变体或 CTF 逆向题会故意在某个 `case` 末尾省略 `break`，导致控制流先修改 `eax` 或累加器，再直接滑入下一个 `case` 继续运算。分析任意 `case` 时，**务必一路跟到 `jmp`（跳出汇合）或 `ret` 为止**，千万别只看前两条指令就下结论！
> 2. **警惕十六进制与十进制混用**：`sscanf` 格式串是 `%d`（十进制输入），而反汇编器默认以十六进制打印立即数（如 `0x280`）。如果把 `280` 直接填进 `answers.txt`，程序实际读入的是 `0x118`，必然引爆！养成在终端用 `python3 -c 'print(0x280, chr(0x74))'` 快速换算的习惯。
> 3. **警惕 `%c` 与空格的微妙交互**：当格式串是 `"%d %c %d"` 时，中间的空格会吃掉任意空白符；但若某样本格式串是 `"%d%c%d"`，输入 `3 t 640` 时 `%c` 会把空格 `' '`（`0x20`）读进变量导致失败！必须原封不动核对 `.rodata` 里的格式字符串。

## 四、现代 64 位 x86-64 / PIE 对照与 GDB 动态验证

在现代 Linux（以及启用了 ASLR/PIE 的现代 Windows/macOS 程序）中，编译器生成跳转表的方式发生了重要演进。让我们对比同一份 `phase3_lab.c` 编译出的 64 位可执行文件 `phase3_lab64` 的核心分发段（`objdump -d -M intel phase3_lab64` 实测结果）：

```asm
  401258: 83 7c 24 0c 07        cmp    DWORD PTR [rsp+0xc],0x7    ; 无符号边界检查：idx <= 7?
  40125d: 0f 87 dd 00 00 00     ja     401340 <phase_3+0x12a>     ; 越界跳去 explode_bomb
  401263: 8b 44 24 0c           mov    eax,DWORD PTR [rsp+0xc]    ; eax = idx（高 32 位自动清零）
  401267: 48 8d 15 ee 0d 00 00  lea    rdx,[rip+0xdee]            ; rdx = 0x40205c（跳转表基址）
  40126e: 48 63 04 82           movsxd rax,DWORD PTR [rdx+rax*4]  ; 取出 32 位有符号偏移并符号扩展到 64 位
  401272: 48 01 d0              add    rax,rdx                    ; 目标地址 = 跳转表基址 + 相对偏移
  401275: 3e ff e0              notrack jmp rax                   ; 间接跳转至目标 case 块
```

把经典 32 位与现代 64 位放到同一张表里对比，一切差异瞬间清晰：

| 对比维度 | 经典 32 位 x86（OST 2013 原课） | 现代 64 位 x86-64（GCC 13 / PIE 时代） |
| :--- | :--- | :--- |
| **`sscanf` 传参方式** | `cdecl`：5 个参数从右向左依次 `push` 入栈 | System V AMD64：前 6 参依次放入 `RDI, RSI, RDX, RCX, R8, R9` |
| **跳转表表项内容** | 4 字节**绝对虚拟地址**（如 `0x08048c9a`） | 4 字节**有符号相对偏移**（相对表基址 `rdx` 的差值，常为负数） |
| **为何改用相对偏移** | 32 位非 PIE 加载基址固定，可直接填绝对地址 | 兼容 PIE/ASLR 无需重定位修改 `.rodata`，且比 8 字节指针省一半空间 |
| **间接跳转指令** | `jmp DWORD PTR [eax*4 + base]` | `movsxd rax, DWORD PTR [rdx+rax*4]; add rax, rdx; notrack jmp rax` |
| **安全前缀细节** | 无 | `notrack` 为 Intel CET 间接分支追踪特性前缀，表明此处是编译器受控跳转表 |

让我们手算一次 `case 3` 的相对偏移地址，并用 GDB 在运行时亲自核验！先看 `phase3_lab64` 的 `.rodata` 在 `0x40205c` 处的 8 个 32 位整数，再单步执行到 `0x401275`：

```bash
# 准备答案文件（复现 OST 第 7 课的 answers.txt 习惯）
echo "3 t 640" > answers.txt

# 在 GDB 中下断于 movsxd 处，检查跳转表并单步验证跳转目标
gdb -q -batch \
  -ex "set disassembly-flavor intel" \
  -ex "b *0x40126e" \
  -ex "run answers.txt" \
  -ex "p/x \$rdx" \
  -ex "p/d \$eax" \
  -ex "x/8dw 0x40205c" \
  -ex "si" \
  -ex "si" \
  -ex "p/x \$rax" \
  -ex "x/4i \$rax" \
  -ex "c" \
  ./phase3_lab64
```

本地实测输出如下：

```text
Breakpoint 1, 0x000000000040126e in phase_3 ()
$1 = 0x40205c
$2 = 3
0x40205c:       -3551   -3516   -3494   -3472
0x40206c:       -3450   -3428   -3406   -3381
0x0000000000401272 in phase_3 ()
0x0000000000401275 in phase_3 ()
$3 = 0x4012cc
   0x4012cc <phase_3+182>:      cmp    DWORD PTR [rsp+0x4],0x280
   0x4012d4 <phase_3+190>:      jne    0x4012dd <phase_3+199>
   0x4012d6 <phase_3+192>:      mov    eax,0x74
   0x4012db <phase_3+197>:      jmp    0x40128c <phase_3+118>
Phase 3 defused! Halfway there!
[Inferior 1 (process 57191) exited normally]
```

完美吻合！算一下：`0x40205c + (-3472) = 0x40205c - 0xd90 = 0x4012cc`！正好落在校验 `0x280`（640）和设定 `0x74`（`'t'`）的 `case 3` 分支，最终顺利输出 `Phase 3 defused! Halfway there!`。

> [!TIP]
> **逆向视角衔接（为什么不该只依赖反编译伪代码？）**：在 Ghidra 或 IDA Hex-Rays 中，干净编译的 `phase_3` 通常会被直接反编译成近似原版的 `switch (idx)`。但一旦遇到**手工汇编编写的跳转表、加壳样本或经过控制流平坦化（Control Flow Flattening）混淆的二进制**，反编译器常常会把间接跳转误判为报错或直接截断。掌握今天这套“识别边界检查 → 定位表基址 → 用 `x/Ndw` 或 `x/Nxw` 导出表项 → 还原每个 `case` 地址”的硬核底层技能，即使反编译器完全失灵，你依然能一剑封喉！

## 五、延伸视角：从 Bomb Lab Switch 到真实软件与蓝队分析

在真实世界的软件逆向和蓝队恶意代码分析中，你刚刚拆解过的跳转表模式几乎无处不在：

1. **网络协议与远控指令分发器（Command Dispatcher）**：恶意软件或工业协议服务端通常会读取一个 1 字节的 `opcode`，然后用一个庞大的 `switch (opcode)` 跳转表分发至下载、截屏、心跳、自毁等几十个子功能函数。在安全分析时，与 Bomb Lab “任选一解即可过关”截然不同——**蓝队必须遍历跳转表的每一个有效表项**，否则漏掉一个隐蔽分支（例如隐藏的持久化命令）就可能导致应急响应不彻底。
2. **字节码虚拟机与解释器（VM Dispatch Loop）**：Python/Lua 解释器以及某些商业加壳软件内部的自定义虚拟机，核心都是一个 `while` 循环包裹超大跳转表，每轮取出一条虚拟指令码并通过间接跳转分发执行。
3. **编译器并非总是用跳转表实现 `switch`**：当你看到 `case` 值特别稀疏（如 `case 1`, `case 100`, `case 50000`）时，直接建跳转表会浪费数百 KB 内存，此时编译器会自动退化为**二分比较决策树（Binary Decision Tree）**或线性 `if-else` 链；只有当分支数量较多且键值相对稠密时，才会触发跳转表优化。
4. **安全缓解视角（为什么有 `notrack` 与 CFI）**：历史上攻击者曾尝试篡改内存中的函数指针或可写跳转表来劫持控制流。现代编译器一方面把跳转表放置在**只读的 `.rodata` 段**（映射后具备 `R--` 权限，无法被写覆盖），另一方面结合 **Intel CET / Clang CFI（控制流完整性）** 严格限制间接跳转目标只能落在合法入口点，从而构筑起针对控制流劫持的底层防线。

## 课后动手小练习

### 练习 1：偏移量非零时的无符号边界检查还原

你在某 32 位 x86 二进制文件中看到如下汇编片段：

```asm
mov    eax, DWORD PTR [ebp-0x8]   ; 取出局部变量 cmd
sub    eax, 0x14                  ; cmd = cmd - 0x14
cmp    eax, 0x5
ja     0x08049200                 ; 跳往 default 错误处理
jmp    DWORD PTR [eax*4 + 0x0804a100]
```

请问：原 C 语言 `switch (cmd)` 语句中合法的 `case` 整数范围是多少（十进制）？跳转表位于 `0x0804a100` 处总共包含几个 4 字节表项？为什么输入 `cmd = 10` 会直接跳往 `0x08049200`？

<details><summary>点击查看参考答案与解析</summary>

1. **合法 `case` 范围**：`0x14` 等于十进制 `20`。减去 `20` 后允许的索引范围是 `0..5`（因为 `ja` 拦截严格大于 `5` 的值），因此原 `switch (cmd)` 覆盖的合法分支范围是 **20 到 25（包含两端，共 6 个 `case`：20, 21, 22, 23, 24, 25）**。
2. **表项总数**：跳转表共有 **6 个** 4 字节表项，占用 `6 * 4 = 24`（`0x18`）字节，地址范围从 `0x0804a100` 到 `0x0804a117`。
3. **为何 `cmd = 10` 触发 `ja`**：执行 `sub eax, 0x14` 后，`10 - 20 = -10`，在 32 位补码中表示为 `0xFFFFFFF6`。随后的 `ja` 按**无符号整数**解释 `0xFFFFFFF6`（即 `4,294,967,286`），远大于 `5`，因此立刻跳转到 `default` 分支 `0x08049200`。

</details>

### 练习 2：手工解码现代 64 位相对偏移跳转表

参考本文第四节的 `phase3_lab64` 实测数据：跳转表基址 `rdx = 0x40205c`，GDB 打印出 `.rodata` 中 8 个有符号 32 位表项依次为：
`-3551, -3516, -3494, -3472, -3450, -3428, -3406, -3381`。

请不运行 GDB，纯手工（或仅用 Python 计算器）算出 `idx = 5` 时 `add rax, rdx` 最终跳转到的十六进制代码地址，并与 `objdump` 反汇编对照验证。

<details><summary>点击查看参考答案与解析</summary>

1. **确定表项索引**：数组下标从 `0` 开始，因此 `idx = 5` 对应第 6 个有符号整数，即 **`-3428`**。
2. **计算绝对目标地址**：
   - 将 `-3428` 转为十六进制：`-3428 = -0xd64`（32 位补码为 `0xfffff29c`）。
   - 相加：`0x40205c + (-0xd64) = 0x40205c - 0xd64 = 0x4012f8`。
3. **验证命令**：

```bash
python3 -c 'print(hex(0x40205c - 3428))'
# 输出：0x4012f8
```

对照 `phase3_lab64` 的 `objdump` 输出，`0x4012f8` 处正是 `case 5` 的首条指令 `cmp DWORD PTR [rsp+0x4], 0x3b7`（十进制 `951`），随后将 `eax` 设为 `0x77`（`'w'`）。

</details>

### 练习 3：动手改造并观察 Fall-through（分支贯穿）的汇编变化

将本文 `phase3_lab.c` 的 `case 2` 修改为省略 `break` 且对 `val` 做累加的变体：

```c
case 2: expected = 'r'; val += 100; /* 故意省略 break! */
case 3: expected = 't'; if (val != 640) explode_bomb(); break;
```

重新使用 `gcc -O1 -no-pie -fno-stack-protector` 编译后，用 `objdump -d -M intel` 观察 `case 2` 的末尾指令发生了什么变化？此时当 `idx = 2` 时，通关输入应该变成什么？

<details><summary>点击查看参考答案与解析</summary>

1. **汇编变化**：
   - 原本 `case 2` 结尾的 `jmp <汇合块>` 消失了，取而代之的是执行 `add DWORD PTR [rsp+0x4], 0x64`（`+100`），然后**顺序落入** `case 3` 的代码地址继续执行；
   - 更有趣的是，由于 `expected = 'r'` 在落入 `case 3` 后会被立刻覆写为 `expected = 't'`，GCC `-O1` 的死存储消除优化（Dead Store Elimination）甚至会直接把 `expected = 'r'` 这条赋值彻底删掉！
2. **新的通关输入**：
   - 输入 `idx = 2` 后，程序先计算 `val + 100`，再在 `case 3` 处检查结果是否等于 `640`，同时要求字符匹配 `'t'`；
   - 因此新的通关解为 **`2 t 540`**（因为 `540 + 100 = 640`，且最终期望字符被 `case 3` 覆盖为 `'t'`）。

</details>

<!-- NEXT_STEP_NAV_START -->
---

> ⬅️ 上一课：[Bomb Lab Phase 3 导学：Switch 分支与跳转表逆向识别](./10-2013-day1-p10-intro-to-reing-software-phase-3-introduction.md) ｜ 📖 [本课目录](./README.md) ｜ ➡️ 下一课：[Bomb Lab 第四关前导：递归函数、嵌套栈帧与逆向拆解策略](./12-2013-day1-p12-intro-to-reing-software-phase-4-introduction.md)
