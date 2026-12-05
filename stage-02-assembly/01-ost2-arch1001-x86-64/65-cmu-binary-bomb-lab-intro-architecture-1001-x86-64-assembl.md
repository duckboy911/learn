# 第 65 课：逆向终极试炼场——CMU Binary Bomb Lab 拆弹实验室全览与实战导引（CMU Binary Bomb Lab: Intro - Architecture 1001: x86-64 Assembly）

> 📍 **当前位置**：[首页](../../README.md) › [🧭 通关向导](../../LEARNING-PATH.md) › [阶段 2](../README.md) › [2.1 x86-64 汇编主课（OST2 Arch1001）](./README.md) › 第 65 / 69 课

> | 项目 | 内容 |
> | :--- | :--- |
> | **所属阶段** | [阶段 2：汇编入门（x86-64 主线 & ARM 选修）](../README.md) |
> | **所属课程** | [2.1 x86-64 汇编主课 — OST2 Architecture 1001](./README.md)（第 65 / 69 课） |
> | **原视频 / 课程直达** | [YouTube 第 65 课原视频](https://www.youtube.com/watch?v=AD2Aw9PH_Ik&list=PLUFkSN0XLZ-m9B0DhHjkXd8foIMuZO1Gd&index=65) ｜ [OST2 官网免费课程页（无广告+实验指导）](https://ost2.fyi/Arch1001) |
> | **时长 / 章节范围** | `6:29`（OST2 Arch1001 毕业大考导引：CMU Binary Bomb Lab 的渊源、运行机制、防爆守则、多工具路线选择与双平台调用约定预热） |
> | **前置知识** | 第 01–64 课全部 x86-64 核心指令、寄存器与栈帧模型、标志位与控制流、Intel SDM 查表法及基本汇编编写 |
> | **资料溯源与严谨度标注** | 基于本集原视频元数据与对应核心逆向技术原理编写，原样本逐帧细节与偏移请对照原视频；本课拆弹架构依据卡内基梅隆大学（CMU）CS:APP *Binary Bomb Lab* 公开 `bomb.c` 骨架与 OST2 Arch1001 课程大纲整理，文中等价教学实验 `mini_bomb_intro.c` 的编译反汇编与 GDB 调试输出均在 Linux x86-64（GCC 13.3 + GNU Binutils 2.42 + GDB 15）环境下实测验证。 |

## 本节学习目标

完成本课学习与实操复现后，你应当能够独立做到以下 5 点：

1. **讲清 CMU Binary Bomb Lab 的核心设计哲学与运行流**：准确描述 `bomb` 可执行文件如何串联 `main` → `initialize_bomb` → `read_line` → `phase_1..6` → `phase_defused` 以及失败触发 `explode_bomb` 的完整生命周期。
2. **建立“6 大常规关卡 + 1 个隐藏关卡”的汇编能力地图**：明确每一关重点考察的 x86-64 底层机制（字符串比较、循环与数组、跳转表 `switch`、递归栈帧、位掩码查表、链表结构体、二叉树），并将其与前 64 课知识点精准对接。
3. **养成零事故的逆向防爆操作习惯**：牢记拆弹第一铁律——**在运行任何阶段前先给 `explode_bomb` 下断点**，熟练运用命令行输入文件（如 `answers.txt` / `psol.txt`）加速多阶段迭代调试。
4. **彻底区分 Windows x64 与 System V AMD64 双平台 ABI 差异**：在阅读拆弹反汇编时，一眼辨明 Windows x64（`RCX/RDX/R8/R9` + 32 字节 Shadow Space）与 Linux x86-64（`RDI/RSI/RDX/RCX/R8/R9` + 无 Shadow Space）在参数传递、栈帧布局与非易失性寄存器保存上的精确区别。
5. **亲手完成静态初探与动态防爆演练**：独立编译并逆向本课提供的等价教学程序 `mini_bomb_intro.c`，结合 `file`、`nm`、`strings`、`objdump -d -M intel` 与 `gdb`（同时对照 WinDbg 命令）走完从“无源码黑盒”到“安全拆解”的第一步。

## 核心英文术语对照表

| 英文术语 | 中文含义 | 本课核心理解 |
| :--- | :--- | :--- |
| **Binary Bomb (Bomb Lab)** | 二进制炸弹实验 | 卡内基梅隆大学（CMU 15-213 / CS:APP）发明的逆向工程殿堂级实验，要求在无源码条件下读懂汇编并输入正确口令“拆弹” |
| **Phase (`phase_1`–`phase_6`)** | 拆弹关卡（阶段函数） | 二进制炸弹中串联的 6 个独立校验函数，每个函数考察一类经典的编译器代码生成模式，全部通过才算彻底拆除 |
| **Secret Phase (`secret_phase`)** | 隐藏第七关 | 埋藏在 `phase_defused` 逻辑深处的彩蛋关卡，仅在阅读汇编发现特殊触发口令后才会被激活 |
| **`explode_bomb`** | 引爆炸弹函数 | 当用户输入不满足某关校验逻辑时被调用的失败出口函数；逆向拆弹的第一条铁律就是立刻在其入口下断点 |
| **Defusal / `phase_defused`** | 拆弹成功 / 关卡通过检查 | 每过一关由 `main` 调用的状态更新函数，不仅打印鼓励提示，还悄悄检查是否满足触发 `secret_phase` 的隐藏条件 |
| **Solution File (`psol.txt`)** | 口令答案文件 | 传给 `bomb` 作为 `argv[1]` 的纯文本文件，每行存放一关已解出的口令，避免调试后续关卡时反复手动输入前几关 |
| **Static Analysis** | 静态分析 | 不运行目标程序，直接用 `objdump`、IDA Free、Ghidra、`strings` 查看机器码、符号表、只读数据段和控制流图 |
| **Dynamic Analysis** | 动态分析 | 在调试器（WinDbg、GDB、x64dbg）中受控运行程序，通过断点、单步执行、查看寄存器与实时内存验证静态推理 |
| **Symbol Table** | 符号表 | 可执行文件或 PDB 调试信息中记录函数名（如 `phase_1`、`explode_bomb`）与地址映射的元数据；Bomb Lab 刻意保留了函数符号以降低入门门槛 |
| **Windows x64 ABI (MSVC)** | Windows 64 位调用约定 | OST2 WinDbg 实战路线采用的 ABI：前 4 整数参数用 `RCX, RDX, R8, R9`，调用者必须在栈上预留 32 字节 Shadow Space |
| **System V AMD64 ABI** | Linux/macOS 64 位调用约定 | 原版 CMU Linux Bomb 采用的 ABI：前 6 整数参数用 `RDI, RSI, RDX, RCX, R8, R9`，无 Shadow Space，叶函数可用 128 字节 Red Zone |
| **Shadow Space (Home Space)** | 影子空间（主空间） | Windows x64 规范要求调用者在 `CALL` 之前必须保留的 32 字节栈槽（`0x20` 字节），供被调用函数按需把 `RCX/RDX/R8/R9` 溢出保存到栈上 |

---

## 一、从“看源码学汇编”到“无源码拆弹”：CMU Binary Bomb Lab 究竟是什么？

走完第 01 课到第 64 课，你已经完成了 x86-64 汇编从零到一的全部地基建设：你认识了通用寄存器与 64/32/16/8 位别名、吃透了 `PUSH`/`POP`/`CALL`/`RET` 栈帧机制、能看懂条件码与分支循环、学会了查 Intel SDM 手册，甚至亲手在 Visual Studio 里写出了可运行的汇编函数。

但前 64 课都有一根“拐杖”——**C 语言源码永远摆在你眼前**。

真正走上逆向工程（Reverse Engineering）岗位——无论是分析闭源商业软件、逆向恶意软件载荷、挖掘二进制漏洞还是打 CTF Pwn/Reverse——**你手里几乎永远只有一个编译好的二进制文件，没有源码**。

为了帮你平稳甩掉“源码拐杖”，OST2 Architecture 1001 把全课的毕业终极实战选定为计算机科学史上最负盛名的经典实验：**CMU Binary Bomb Lab（卡内基梅隆大学二进制炸弹实验室）**！

### 1. 它的传奇来历与“黑盒”设定

Binary Bomb Lab 最早由卡内基梅隆大学（Carnegie Mellon University）教授 Randal E. Bryant 与 David R. O'Hallaron 为世界名课 **15-213《深入理解计算机系统》（CS:APP）** 设计。它的玩法极具趣味性和压迫感：

- “邪恶的 Dr. Evil” 往你的电脑里投放了一颗**二进制炸弹**（Linux 下是 ELF 可执行文件 `bomb`，OST2 Arch1001 也同时支持 Windows 平台编译版 `bomb.exe` 以及多工具分析路线）；
- 这颗炸弹一共包含 **6 个主拆弹阶段（`phase_1` 到 `phase_6`）** 以及 **1 个隐藏彩蛋阶段（`secret_phase`）**；
- 你能看到的源码**只有极其简短的框架文件 `bomb.c`**（里面只写了 `main` 函数怎么读入一行字符串、依次调用 `phase_1` 到 `phase_6`），而真正决定校验逻辑的 `phases.c` 源码被彻底隐藏，**只提供编译后的机器码**；
- 每通过一关，你要向程序输入一行恰好满足该关汇编逻辑的口令字符串；**只要输错任何一个字节，程序就会立刻跳进 `explode_bomb()` 打印 `BOOM!!!` 并退出**！

### 2. 二进制炸弹的完整运行时生命周期

在动手打开任何调试器或反汇编器之前，先在脑中把 `bomb` 的整体控制流彻底刻画清楚：

```mermaid
flowchart TD
    Start["启动程序: bomb 或 bomb answers.txt"] --> ArgCheck{"检查 argc 参数个数"}
    ArgCheck -- "argc == 1" --> Stdin["infile = stdin 从键盘交互读入"]
    ArgCheck -- "argc == 2" --> OpenFile["infile = fopen argv 1 从答案文件读入"]
    ArgCheck -- "argc > 2" --> Usage["打印用法并 exit 8"]
    Stdin --> Init["initialize_bomb 初始化炸弹环境"]
    OpenFile --> Init
    Init --> Read1["input = read_line 读取第 1 行口令"]
    Read1 --> P1{"phase_1 input 校验"}
    P1 -- "不匹配" --> Boom["explode_bomb 打印 BOOM 并终止进程"]
    P1 -- "匹配成功" --> Def1["phase_defused 记录第 1 关已拆除"]
    Def1 --> NextPhases["依次循环执行 phase_2 至 phase_6"]
    NextPhases -- "任一关失败" --> Boom
    NextPhases -- "全部通过" --> SecretCheck{"phase_defused 检测隐藏触发口令"}
    SecretCheck -- "未触发" --> Win["全部 6 关拆除完成 正常退出"]
    SecretCheck -- "已触发" --> Secret["进入 secret_phase 隐藏第七关"]
    Secret -- "失败" --> Boom
    Secret -- "通过" --> TrueWin["完美通关 含隐藏关"]
```

请特别留意图中左下角和右上角两条极其关键的线索：
1. **输入源切换逻辑（`argc == 2`）**：原版 `bomb.c` 贴心地支持把一个文本文件作为命令行参数传进去（例如 `./bomb answers.txt` 或在 WinDbg 启动参数中传入 `answers.txt`）。当 `read_line()` 读完文件里的前几行已解口令并撞到文件末尾（EOF）时，原版 CMU 炸弹甚至会自动无缝切回 `stdin` 等待你手动输入当前正在攻克的关卡！
2. **单一引爆汇点（Single Failure Sink）**：无论你在第 1 关还是第 6 关犯错，所有失败分支最终全部汇聚到同一个函数——**`explode_bomb`**！

> [!TIP]
> **逆向视角衔接：为什么逆向老手拿到任何二进制都先找“报错/退出函数”？**
> Binary Bomb 的 `explode_bomb()` 完美对应了真实逆向工程中的**失败汇点（Failure Sink）**——例如商业软件里的 `"Invalid License Key"` 弹窗、游戏反作弊的 `TerminateProcess` 封号逻辑、或恶意软件检测到虚拟机后直接自我销毁的 `ExitProcess`。找到失败汇点后，逆向追踪“**谁调用了它（Cross-References / XREFs）**”，你就能在 10 秒内跳过上万行无关初始化代码，直抵最核心的校验分支！

---

## 二、拆弹全景地图：6 大经典关卡 + 隐藏关卡的汇编能力矩阵

OST2 Arch1001 之所以把 CMU Binary Bomb 当作“汇编毕业考”，是因为 6 个关卡几乎把前 64 课讲过的所有核心编译模式全部串成了一场循序渐进的实战演练。下面这张**不剧透任何具体原版答案**的能力地图，能帮你在后续自己攻克全部 6 关时始终胸有成竹：

| 关卡函数 | 典型输入形态（概览） | 核心考察的 x86-64 汇编模式 | 对应 OST2 Arch1001 前置核心知识 |
| :--- | :--- | :--- | :--- |
| **`phase_1`** | 一行英文短句字符串 | `RIP` 相对寻址加载 `.rodata`/`.rdata` 常量指针、调用 `strings_not_equal`、`TEST EAX, EAX` + `JE`/`JNE` | 寄存器传参、指针解引用、标志位 `ZF`（下一课第 66 课手把手实操！） |
| **`phase_2`** | 一组由空格分隔的 6 个整数 | 栈上局部数组分配、`sscanf`（封装在 `read_six_numbers` 中）、`FOR`/`WHILE` 循环、递推算术运算（加/乘/移位） | 栈帧局部数组、循环条件跳转、`ADD`/`IMUL`/`SHL`、指针递增 |
| **`phase_3`** | 1 个序号 + 若干整数/字符 | 编译器生成的 **`switch` 跳转表（Jump Table）**、无符号边界检查（`CMP` + `JA`）、间接跳转 `JMP QWORD PTR [base + rax*8]` | `SwitchExample.c`、SIB 比例变址寻址 `[base + idx*8]`、有符号 vs 无符号比较 |
| **`phase_4`** | 2 个整数 | **递归函数（`func4`）**、二分查找/递归算术模型、跨越 `CALL` 的寄存器保存（Callee-saved vs Caller-saved）与栈帧展开 | 栈帧压栈/退栈、返回值 `EAX`/`RAX` 传递、条件分支合并 |
| **`phase_5`** | 固定长度的 6 字符短串 | **低 4 位位掩码（`AND EAX, 0xF`）**、查表数组索引（`MOVZX` + `[base + rax]`）、循环拼接新字符串再比对 | `BitmaskExample.c`、8 位/32 位零扩展 `MOVZX`、数组查表 |
| **`phase_6`** | `1–6` 的某种排列数字 | **结构体与链表节点**（值字段 + 序号字段 + `next` 指针字段）、双重循环查重、指针重排与单调排序校验 | 复杂指针解引用（`[rax+0x8]`）、嵌套循环、内存布局还原 |
| **`secret_phase`** | 隐藏触发词 + 1 个整数 | 在 `phase_defused` 中读取隐藏字符串、进入二叉树递归查找函数 `fun7`、校验特定递归路径返回值 | 综合逆向洞察力、不要遗漏“看似无害的辅助函数” |

### 多工具路线自由选择：为什么 OST2 同时提供 WinDbg、GDB、IDA Free 与 Ghidra？

在 OST2 Arch1001 的官方实验指南中，讲师 Xeno Kovah 特别强调：**Binary Bomb 是一次“工具无关”的汇编读图训练**。你可以按自己的操作系统与职业方向任选主武器：

| 工具 | 适用平台 | 默认汇编语法 | 核心定位 | 课程对应章节 |
| :--- | :--- | :--- | :--- | :--- |
| **WinDbg (Preview / Classic)** | Windows x64 | **Intel 语法**（`dest, src`） | 微软官方底层调试器，Windows 内核/驱动/崩溃转储分析行业标准 | **下一课第 66 课**完整演示 WinDbg 拆解 Phase 1 |
| **GDB (+ pwndbg / GEF)** | Linux x86-64 / WSL | AT&T 语法（需手动切换 Intel） | Linux/ELF 生态最核心命令行调试器，原版 CMU 15-213 官方标配 | 本课与第 66 课均同步给出等价实测命令 |
| **IDA Free** | Windows / Linux / macOS | **Intel 语法** | 工业界老牌交互式静态反汇编与控制流图（CFG）分析利器 | **第 69 课**专门演示 IDA Free 拆解 Phase 1 |
| **Ghidra** | 跨平台（Java） | **Intel 语法** | NSA 开源全免费反汇编+反编译框架，逆向入门与进阶全能平台 | 阶段 3 逆向工具链专项展开 |

> [!TIP]
> **逆向视角衔接：为什么 Arch1001 阶段强烈建议你先忍住别按“F5 一键反编译”？**
> IDA/Ghidra 的伪代码反编译器（Decompiler）虽然强大，但一旦遇到未识别的调用约定、内联汇编、混淆代码或结构体偏移错位，反编译出的 C 伪代码经常出现严重失真甚至误导！CMU Binary Bomb 的 6 个关卡代码精炼、没有加壳混淆，正是人类大脑建立“**眼睛一扫汇编，脑内直接浮现 C 控制流**”肌肉记忆的黄金训练场。先读纯汇编拆完至少前 3 关，再去对照反编译器输出，你的功力会实现质的飞跃！

---

## 三、防爆铁律与双平台调用约定对照：Windows x64 vs System V AMD64

在你启动调试器拆弹之前，有两件事必须刻进本能：**第一是防爆守则，第二是看清当前二进制究竟遵循哪一套 64 位调用约定（ABI）**。

### 1. 拆弹防爆三大铁律

1. **铁律一：运行前必先给 `explode_bomb` 下断点！**
   - 在原版 CMU 大学课堂上，每次炸弹爆炸都会悄悄通过网络向评分服务器发包扣分（每次扣 0.5 分）；
   - 虽然在 OST2 离线自学版中爆炸不会真的扣分，但**如果不给 `explode_bomb` 下断点，一旦输错，进程会直接执行 `exit(8)` 退出，寄存器现场和栈回溯瞬间灰飞烟灭**！
   - 一旦下了断点，误触引爆条件时程序会稳稳停在 `explode_bomb` 入口：你可以直接敲 `k`（WinDbg）或 `bt`（GDB）看清是从哪个分支跳进来的，甚至直接重启或修改寄存器继续测试。
2. **铁律二：用 `answers.txt` 持久化已解关卡！**
   - 拆到 Phase 4 时，千万不要每次调试都手敲一遍 Phase 1、2、3 的答案（不仅慢，还极易手滑打错空格直接引爆）。把已通关的口令按行写入 `answers.txt`，调试器启动参数直接传 `answers.txt` 即可一秒直达当前关卡。
3. **铁律三：统一使用 Intel 汇编语法，警惕 AT&T 方向反转！**
   - WinDbg、Visual Studio、IDA、Ghidra 全部默认采用 **Intel 语法**（`操作码 目的操作数, 源操作数`，例如 `mov rax, rbx` 表示 `rax = rbx`）；
   - 而 Linux 下的 **GDB 与 `objdump` 默认却是 AT&T 语法**（`源操作数, 目的操作数`，寄存器带 `%` 前缀、立即数带 `$` 前缀，例如 `mov %rbx, %rax` 才表示 `rax = rbx`）！
   - 在 Linux 上开始拆弹前，务必第一句就执行 `set disassembly-flavor intel`（或写进 `~/.gdbinit` 永久生效），反汇编使用 `objdump -d -M intel`。

### 2. 核心必考：Windows x64 ABI 与 System V AMD64 ABI 逐项精对

由于 OST2 Arch1001 既有 Windows x64（Visual Studio / WinDbg）演示，又有大量使用 Linux（GCC / GDB）复现 CMU 原版 Bomb 的学习者，你在分析 `main` 调用 `phase_1(input)` 以及 `phase_1` 调用 `strings_not_equal(input, expected)` 时，**最容易看晕的就是两套 ABI 在参数寄存器和栈帧上的巨大差异**！

请牢记下面这张双平台权威对照表：

| 对比维度 | Windows x64 ABI（WinDbg / MSVC / MinGW） | System V AMD64 ABI（Linux / macOS / GCC / Clang） | 逆向拆弹时的直接影响 |
| :--- | :--- | :--- | :--- |
| **前 6 个整数/指针参数** | 1:`RCX`, 2:`RDX`, 3:`R8`, 4:`R9`，第 5 个起走栈 | 1:`RDI`, 2:`RSI`, 3:`RDX`, 4:`RCX`, 5:`R8`, 6:`R9`，第 7 个起走栈 | `phase_1(input)` 入口处：Windows 下用户输入指针在 **`RCX`**，Linux 下在 **`RDI`**！`strings_not_equal(s1, s2)` 第 2 参数：Windows 在 **`RDX`**，Linux 在 **`RSI`**！ |
| **返回值寄存器** | `RAX`（32 位 `int` 返回用 `EAX`，自动零扩展清零高 32 位） | `RAX`（32 位 `int` 返回用 `EAX`，自动零扩展清零高 32 位） | 两者一致：`read_line()` 返回的字符串指针在 `RAX`，`strings_not_equal()` 返回的 `0/1` 在 `EAX` |
| **Shadow Space（影子空间）** | **强制要求 32 字节（`0x20`）**，由调用者在 `CALL` 前预留 | **不存在**（无需预留） | Windows x64 任何非叶函数一上来常见 `sub rsp, 0x28`（`0x20` Shadow Space + `0x08` 对齐）；Linux 同样函数可能仅 `sub rsp, 0x8` 或 `push rbp`！ |
| **Red Zone（红区）** | **不存在**（异步中断/异常会破坏 `RSP` 以下内容） | 存在（`RSP` 下方 **128 字节**归叶函数自由使用） | Linux 叶函数（不调用子函数）可能不减 `RSP` 直接读写 `[rsp-0x10]`；Windows 绝不会出现 |
| **Callee-saved（非易失）寄存器** | `RBX, RBP, RDI, RSI, R12, R13, R14, R15` | `RBX, RBP, R12, R13, R14, R15` | **超级重点！`RDI` 和 `RSI` 在 Windows 上是被调用者保存的**，因此 WinDbg 里常看见函数开头 `push rdi; push rsi`；而 Linux 上它们是易失传参寄存器！ |
| **栈对齐铁律** | 执行 `CALL` 指令前瞬间 **`RSP % 16 == 0`**（进入被调用函数第一条指令时 `RSP % 16 == 8`） | 执行 `CALL` 指令前瞬间 **`RSP % 16 == 0`**（进入被调用函数第一条指令时 `RSP % 16 == 8`） | 两者完全一致！因为 `CALL` 压入 8 字节返回地址，所以被调用函数入口 `RSP` 末位必为 `...8`，再做 `sub rsp, 0x28` 或 `push rbp` 即可重新回到 `...0` 对齐！ |

### 3. 眼见为实：双平台 `CALL phase_1` 栈帧与寄存器全景 ASCII 图解

对比当 `main` 执行完 `input = read_line()`（此时 `RAX` 保存着输入字符串缓冲区指针）并调用 `phase_1(input)` 后，进入 `phase_1` 并准备调用 `strings_not_equal(input, secret_ptr)` 瞬间的内存栈帧与寄存器状态变化：

```text
================================================================================
   【左】Windows x64 ABI (OST2 WinDbg 路线)       【右】System V AMD64 ABI (Linux GDB 路线)
================================================================================

  参数寄存器状态 (即将 CALL strings_not_equal):   参数寄存器状态 (即将 CALL strings_not_equal):
  +--------------------------------------+        +--------------------------------------+
  | RCX = input_ptr   (第 1 参数: s1)     |        | RDI = input_ptr   (第 1 参数: s1)     |
  | RDX = secret_ptr  (第 2 参数: s2)     |        | RSI = secret_ptr  (第 2 参数: s2)     |
  +--------------------------------------+        +--------------------------------------+

  栈内存布局 (高地址 -> 低地址向下生长):           栈内存布局 (高地址 -> 低地址向下生长):
  高地址                                          高地址
  +--------------------------------------+        +--------------------------------------+
  | main 的栈帧局部变量                   |        | main 的栈帧局部变量                   |
  +--------------------------------------+        +--------------------------------------+
  | main 为 phase_1 预留的 32B Shadow    |        | (无 Shadow Space，直接 16B 对齐)     |
  |   [orig_rsp + 0x08 .. +0x27] (0x20B) |        |                                      |
  +--------------------------------------+        +--------------------------------------+
  | 返回地址: main 中 CALL phase_1 下行   | <--+   | 返回地址: main 中 CALL phase_1 下行   | <--+
  |   (8 字节, CALL 压栈后 RSP 末位=0x8)  |    |   |   (8 字节, CALL 压栈后 RSP 末位=0x8)  |    |
  +--------------------------------------+    |   +--------------------------------------+    |
  | 8 字节对齐填充 (Alignment Padding)    |    |   | 保存的旧 RBP (push rbp, 8 字节)       |    |
  |   [rsp + 0x20 .. +0x27]              |    |   |   压栈后 RSP 末位回到 0x0 (16B对齐!)  |    |
  +--------------------------------------+    |   +--------------------------------------+    |
  | phase_1 为 strings_not_equal 预留的   |    |   <-- 当前 RSP (16 字节对齐, 末位=0x0)        |
  | 32 字节 Shadow Space (0x20 字节):     |    |                                              |
  |   [rsp + 0x18] (留给 R9 溢出槽)       |    |   说明:                                      |
  |   [rsp + 0x10] (留给 R8 溢出槽)       |    |   1. phase_1 仅用 push rbp (8B) 即完成        |
  |   [rsp + 0x08] (留给 RDX 溢出槽)      |    |      从 0x8 到 0x0 的 16 字节重新对齐；       |
  |   [rsp + 0x00] (留给 RCX 溢出槽)      |    |   2. 无需额外 sub rsp, 0x20 预留影子空间。    |
  +--------------------------------------+    |                                              |
  <-- 当前 RSP (执行 sub rsp, 0x28 后)        |                                              |
      0x28 = 0x20 (Shadow) + 0x08 (Align) ----+                                              |
      当前 RSP 末位=0x0 (满足 16 字节对齐!)                                                   |
  低地址                                          低地址
================================================================================
```

看懂上面这张图，你就瞬间破解了无数新手在 WinDbg 里看到 `sub rsp, 0x28` 时最大的困惑——**那 40 字节（`0x28`）并不是 `phase_1` 里藏了 40 字节的隐藏局部变量，而是 `0x20`（32 字节 Shadow Space）+ `0x08`（把被 `CALL` 弄歪的 8 字节栈顶拉回 16 字节对齐）**！

---

## 四、动手搭一个属于你的“教学版 Mini-Bomb”：从编译、静态初探到动态防爆

为了让你**无需任何付费工具、无需翻找原版受版权保护的题目，现在立刻就能动手完整体验一次“拿到二进制 → 静态侦察 → 防爆下断 → 定位口令 → 拆弹通关”的标准逆向流程**，我们参照 CMU 公开的 `bomb.c` 骨架，编写一个完全透明、100% 本地可复现的教学版迷你炸弹 `mini_bomb_intro.c`。

### 1. 准备与编译教学版迷你炸弹（C 源码）

将以下代码保存为 `/tmp/mini_bomb_intro.c`（实验完成后记得删除临时目录，保持工作区整洁）：

```c
// 文件名: mini_bomb_intro.c
// 目的: 还原 CMU Binary Bomb Lab 的公开 main 骨架与极简 Phase 1 结构，用于静态与动态拆弹入门演练
#include <stdio.h>
#include <stdlib.h>
#include <string.h>

static FILE *infile = NULL; // 全局文件流指针：指向 stdin 或 argv[1] 打开的答案文件

void explode_bomb(void) {
    printf("\nBOOM!!!\n");
    printf("The bomb has blown up.\n");
    exit(8); // 引爆后直接以状态码 8 终止整个进程
}

char *read_line(void) {
    static char buf[128]; // 静态缓冲区存放当前读入的一行口令
    if (fgets(buf, sizeof(buf), infile) == NULL) {
        printf("Error: Premature EOF on stdin\n");
        exit(8);
    }
    size_t len = strlen(buf);
    // 剥离末尾换行符 '\n'，注意：若文件为 Windows CRLF (\r\n)，末尾还会残留 '\r'！
    if (len > 0 && buf[len - 1] == '\n') {
        buf[len - 1] = '\0';
    }
    return buf; // 返回指向输入字符串的指针（通过 RAX 传回 main）
}

int strings_not_equal(const char *s1, const char *s2) {
    while (*s1 != '\0' && *s2 != '\0') {
        if (*s1 != *s2) {
            return 1; // 发现任意字节不等，立刻返回 1（代表 "not equal"）
        }
        s1++;
        s2++;
    }
    return (*s1 != *s2) ? 1 : 0; // 两串同时到达 '\0' 才返回 0（完全相等）
}

void phase_1(const char *input) {
    // 真实 Bomb Lab 中你看不到这行源码，必须通过汇编分析发现这串目标口令！
    if (strings_not_equal(input, "Reverse engineering begins with assembly.")) {
        explode_bomb();
    }
}

void phase_defused(void) {
    printf("Phase 1 defused. How about the next one?\n");
}

int main(int argc, char *argv[]) {
    char *input;

    if (argc == 1) {
        infile = stdin; // 无参数时交互式读取键盘输入
    } else if (argc == 2) {
        if (!(infile = fopen(argv[1], "r"))) { // 单参数时从答案文件读取
            printf("%s: Error: Couldn't open %s\n", argv[0], argv[1]);
            exit(8);
        }
    } else {
        printf("Usage: %s [<input_file>]\n", argv[0]);
        exit(8);
    }

    printf("Welcome to my fiendish little teaching bomb.\n");
    input = read_line();   // 读入第 1 关口令
    phase_1(input);        // 进入第 1 关校验（输错则引爆）
    phase_defused();       // 拆弹成功提示

    return 0;
}
```

在 Linux x86-64 环境下使用 `-O1`（接近真实发布版汇编的干净程度）、保留帧指针且禁用 PIE（让教学地址直观易读）编译：

```bash
gcc -O1 -fno-omit-frame-pointer -fno-inline -no-pie -o /tmp/mini_bomb /tmp/mini_bomb_intro.c
```

### 2. 第一步：静态侦察（不运行程序，摸清底细！）

拿到一个陌生二进制文件，**千万不要上来就直接双击或 `./mini_bomb` 运行**！先用三大只读侦察命令做“CT 扫描”：

```bash
# 1. 确认文件架构（64 位 x86-64 ELF、小端序、是否被 strip 去掉符号）
file /tmp/mini_bomb

# 2. 列出符号表中的关键函数名与地址（T 表示位于 .text 代码段的全局函数）
nm /tmp/mini_bomb | grep -E " (main|phase_1|phase_defused|explode_bomb|read_line|strings_not_equal)$"

# 3. 提取二进制中可打印的 ASCII 字符串（仅作线索提示，切勿盲猜！）
strings /tmp/mini_bomb | grep -E "Welcome|Phase|BOOM|Reverse|bomb"
```

实测输出如下：

```text
/tmp/mini_bomb: ELF 64-bit LSB executable, x86-64, version 1 (SYSV), dynamically linked, interpreter /lib64/ld-linux-x86-64.so.2, BuildID[sha1]=74bb8fbd55af533444b67544fd8677960a8d5626, for GNU/Linux 3.2.0, not stripped

00000000004011d6 T explode_bomb
00000000004012d3 T main
000000000040129e T phase_1
00000000004012bd T phase_defused
0000000000401200 T read_line
000000000040126a T strings_not_equal

BOOM!!!
The bomb has blown up.
Reverse engineering begins with assembly.
Phase 1 defused. How about the next one?
Welcome to my fiendish little teaching bomb.
mini_bomb_intro.c
explode_bomb
```

注意两条极为关键的静态情报：
- `not stripped` 说明符号表完好保留，我们在 `nm` 输出中瞬间拿到了 `explode_bomb`（`0x4011d6`）、`phase_1`（`0x40129e`）、`strings_not_equal`（`0x40126a`）与 `main`（`0x4012d3`）的精确地址；
- `strings` 虽然能扫出明文字符串，但在真正的 CMU Bomb Lab 里，`.rodata` 中混杂了大量干扰文本、格式化串和提示语——**永远不要靠 `strings` 蒙猜输入！必须通过反汇编确认哪一条指令真正引用了哪个地址**。

### 3. 第二步：静态反汇编精读 `main` 与 `phase_1`（Intel 语法逐行对照 C 代码）

使用 `objdump -d -M intel` 查看 `main` 与 `phase_1` 的核心汇编（以下是本机实测输出，附逐行中文注释与标志位解析）：

```asm
; ======================== main 函数核心节选 (Intel 语法) ========================
00000000004012d3 <main>:
  4012d3: f3 0f 1e fa             endbr64                          ; Intel CET 间接跳转保护指令（无副作用）
  4012d7: 55                      push   rbp                       ; 保存调用者帧指针（RSP 减 8，恢复 16 字节对齐）
  4012d8: 48 89 e5                mov    rbp, rsp                  ; 建立 main 栈帧基准
  4012db: 53                      push   rbx                       ; 保存非易失寄存器 RBX（待会用它暂存 argv）
  4012dc: 48 83 ec 08             sub    rsp, 0x8                  ; 补齐 8 字节，确保 CALL 子函数前 RSP 16 字节对齐
  4012e0: 83 ff 01                cmp    edi, 0x1                  ; 比较 argc (32 位 EDI) 与 1，计算 EDI - 1 更新 ZF/SF/CF/OF
  4012e3: 74 4e                   je     401333 <main+0x60>        ; 若 ZF == 1 (argc == 1)，跳去设置 infile = stdin
  4012e5: 48 89 f3                mov    rbx, rsi                  ; 否则把 argv 指针 (RSI) 备份到非易失寄存器 RBX
  4012e8: 83 ff 02                cmp    edi, 0x2                  ; 比较 argc (EDI) 与 2
  4012eb: 75 78                   jne    401365 <main+0x92>        ; 若 ZF == 0 (argc != 2)，跳去打印 Usage 并 exit(8)
  4012ed: 48 8b 7e 08             mov    rdi, QWORD PTR [rsi+0x8]  ; 取 argv[1] (64 位指针占 8 字节) 作为 fopen 第 1 参数 RDI
  4012f1: 48 8d 35 4a 0d 00 00    lea    rsi, [rip+0xd4a]          ; 计算只读模式串 "r" 的地址 (0x402042) 放入第 2 参数 RSI
  4012f8: e8 d3 fd ff ff          call   4010d0 <fopen@plt>        ; 调用 fopen(argv[1], "r")，返回值 FILE* 放在 RAX
  4012fd: 48 89 05 dc 2d 00 00    mov    QWORD PTR [rip+0x2ddc], rax ; 把返回的 FILE* 存入全局变量 infile (0x4040e0)
  401304: 48 85 c0                test   rax, rax                  ; 对 64 位 RAX 做按位与自测：若 RAX == 0 则 ZF = 1，且清零 CF/OF
  401307: 74 3a                   je     401343 <main+0x70>        ; 若 fopen 返回 NULL (ZF == 1)，跳去打印打开失败并 exit(8)
  401309: 48 8d 3d d0 0d 00 00    lea    rdi, [rip+0xdd0]          ; 加载欢迎语地址 (0x4020e0) 到第 1 参数 RDI
  401310: e8 7b fd ff ff          call   401090 <puts@plt>         ; 打印欢迎语（编译器把无格式符的 printf 优化成 puts！）
  401315: e8 e6 fe ff ff          call   401200 <read_line>        ; 调用 read_line()，读入的字符串地址通过 RAX 返回！
  40131a: 48 89 c7                mov    rdi, rax                  ; 关键接力：把 RAX (input 指针) 交给第 1 参数 RDI！
                                                                   ; （注意：在 Windows x64 ABI 中这一行会是 mov rcx, rax！）
  40131d: e8 7c ff ff ff          call   40129e <phase_1>          ; 调用 phase_1(input)！
  401322: e8 96 ff ff ff          call   4012bd <phase_defused>    ; 若 phase_1 正常返回，则调用 phase_defused()
  401327: b8 00 00 00 00          mov    eax, 0x0                  ; main 返回值设为 0（32 位写 EAX 同时自动清零 RAX 高 32 位）
  40132c: 48 83 c4 08             add    rsp, 0x8                  ; 释放对齐填充
  401330: 5b                      pop    rbx                       ; 恢复 RBX
  401331: 5d                      pop    rbp                       ; 恢复 RBP
  401332: c3                      ret                              ; 返回 CRT 启动代码

; ======================== phase_1 完整汇编 (Intel 语法) ========================
000000000040129e <phase_1>:
  40129e: f3 0f 1e fa             endbr64                          ; CET 保护着陆点
  4012a2: 55                      push   rbp                       ; 保存 RBP（此时 RSP 重新满足 16 字节对齐！）
  4012a3: 48 89 e5                mov    rbp, rsp                  ; 建立栈帧
  4012a6: 48 8d 35 d3 0d 00 00    lea    rsi, [rip+0xdd3]          ; 传入第 2 参数 RSI = 0x4012ad + 0xdd3 = 0x402080（常量口令地址）
                                                                   ; 注意：第 1 参数 RDI 沿用 main 传进来的 input，无需改动！
  4012ad: e8 b8 ff ff ff          call   40126a <strings_not_equal>; 调用 strings_not_equal(RDI=input, RSI=0x402080)
  4012b2: 85 c0                   test   eax, eax                  ; 检验 32 位返回值 EAX 是否为 0（影响 ZF/SF，清零 CF/OF）
  4012b4: 75 02                   jne    4012b8 <phase_1+0x1a>     ; 若 EAX != 0 (ZF == 0，字符串不等)，跳到 0x4012b8 引爆！
  4012b6: 5d                      pop    rbp                       ; 否则 EAX == 0 (ZF == 1)，恢复 RBP
  4012b7: c3                      ret                              ; 拆弹成功，安全返回 main 的 0x401322！
  4012b8: e8 19 ff ff ff          call   4011d6 <explode_bomb>     ; 引爆炸弹（不返回）
```

顺便把 `phase_1` 的第 4 条指令做一个 **Intel 语法 vs AT&T 语法**直观对比，帮你彻底告别语法错乱：

| 语法风格 | 指令写法 | 源操作数（SRC） | 目的操作数（DEST） | 记忆口诀 |
| :--- | :--- | :--- | :--- | :--- |
| **Intel 语法（OST2 / WinDbg / IDA）** | `lea rsi, [rip+0xdd3]` | `[rip+0xdd3]` | `rsi` | **左目的，右源**（像 C 语言赋值 `rsi = rip + 0xdd3`） |
| **AT&T 语法（GDB 默认）** | `lea 0xdd3(%rip), %rsi` | `0xdd3(%rip)` | `%rsi` | **左源，右目的**（带 `%` 和括号，刚好跟 Intel 相反！） |

### 4. 第三步：动态防爆演练（先保护、再运行、看回溯、终拆弹）

下面是在 GDB 中演练“先给 `explode_bomb` 下断点保护，再故意喂错口令触发拦截，同时验证内存口令”的完整实测会话（旁边括号内同步注明 WinDbg 的对应命令，下一课第 66 课将全面展开 WinDbg 实操）：

```bash
# 准备一个故意错误的输入文件和一个正确口令文件
echo "wrong guess" > /tmp/wrong.txt
echo "Reverse engineering begins with assembly." > /tmp/sol_65.txt

# 启动 GDB 进行受控调试（WinDbg 对应操作见注释）
gdb -q /tmp/mini_bomb
```

在 GDB 交互终端内依次输入以下命令（本机实测输出）：

```text
(gdb) set disassembly-flavor intel        # 切换到 Intel 语法（WinDbg 原生即是 Intel）
(gdb) b explode_bomb                      # 【防爆铁律！】先给 explode_bomb 下断（WinDbg: bp bomb!explode_bomb）
Breakpoint 1 at 0x4011de
(gdb) b phase_1                           # 给第 1 关下断（WinDbg: bp bomb!phase_1）
Breakpoint 2 at 0x4012a6
(gdb) run /tmp/wrong.txt                  # 带错误文件启动（WinDbg: g）
Welcome to my fiendish little teaching bomb.

Breakpoint 2, 0x00000000004012a6 in phase_1 ()
(gdb) disas phase_1                       # 反汇编当前关卡函数（WinDbg: uf bomb!phase_1）
Dump of assembler code for function phase_1:
   0x000000000040129e <+0>:     endbr64
   0x00000000004012a2 <+4>:     push   rbp
   0x00000000004012a3 <+5>:     mov    rbp,rsp
=> 0x00000000004012a6 <+8>:     lea    rsi,[rip+0xdd3]        # 0x402080
   0x00000000004012ad <+15>:    call   0x40126a <strings_not_equal>
   0x00000000004012b2 <+20>:    test   eax,eax
   0x00000000004012b4 <+22>:    jne    0x4012b8 <phase_1+26>
   0x00000000004012b6 <+24>:    pop    rbp
   0x00000000004012b7 <+25>:    ret
   0x00000000004012b8 <+26>:    call   0x4011d6 <explode_bomb>
End of assembler dump.
(gdb) x/s $rdi                            # 查看第 1 参数用户输入（WinDbg x64: da @rcx）
0x404060 <buf.0>:       "wrong guess"
(gdb) x/s 0x402080                        # 查看即将传给第 2 参数的常量串（WinDbg x64: da 0x... 或 da @rdx）
0x402080:       "Reverse engineering begins with assembly."
(gdb) c                                   # 故意放行，验证防爆断点是否成功截停！（WinDbg: g）

Breakpoint 1, 0x00000000004011de in explode_bomb ()
(gdb) bt                                  # 打印调用栈回溯，精确定位引爆来源（WinDbg: k）
#0  0x00000000004011de in explode_bomb ()
#1  0x00000000004012bd in phase_1 ()
#2  0x0000000000401322 in main ()
```

看到 `Breakpoint 1, 0x00000000004011de in explode_bomb ()` 那一刻，你就亲眼见证了防爆断点的威力：**炸弹根本没机会打印 `BOOM!!!` 或退出进程，被我们死死按在了引爆前的最后一微秒！**

现在把查出的正确口令放进 `/tmp/sol_65.txt` 独立运行验证：

```bash
/tmp/mini_bomb /tmp/sol_65.txt
```

实测输出：

```text
Welcome to my fiendish little teaching bomb.
Phase 1 defused. How about the next one?
```

拆弹成功！

> [!WARNING]
> **常见坑点与避坑指南：拆弹新手最容易栽跟头的 3 个隐蔽细节**
> 1. **换行符 `\r\n`（CRLF）隐形刺客！** 如果你在 Windows 记事本里编辑 `answers.txt` 然后拷到 Linux 下跑 `./bomb answers.txt`，每一行末尾都会多出一个看不见的回车字节 `0x0D`（`\r`）！而 C 代码往往只剥离 `\n`（`0x0A`），导致 `strings_not_equal` 拿 `"...\r"` 去比 `"..."`，肉眼看着一模一样却次次炸得莫名其妙！务必用十六进制检查（`xxd answers.txt`）或运行 `dos2unix answers.txt` 消除 `\r`。
> 2. **尾随空格与大小写敏感！** `strings_not_equal` 逐字节对比 ASCII 码，句末少一个英文句号 `.`、多一个空格 `0x20`、或者把大写字母敲成小写，结果都会是 `EAX = 1`（直接引爆）。
> 3. **永远不要把调试器的断点“忘了重下”！** 在某些调试器中直接重新打开新会话而不保存工作区，上次的 `bp explode_bomb` 会消失；建议在 Linux 下写进 `~/.gdbinit`，在 WinDbg 中善用断点列表命令 `bl` 确认 `explode_bomb` 断点处于启用状态再按 `g` 放行。

---

## 课后动手小练习

### 练习 1：双平台调用约定翻译——从 Linux `main` 推导 Windows x64 汇编

在上面 `mini_bomb` 的 Linux System V AMD64 反汇编中，`main` 读入字符串并调用 `phase_1` 的核心三行是：

```asm
call   401200 <read_line>
mov    rdi, rax
call   40129e <phase_1>
```

如果把同一份 C 源码用 MSVC（Windows x64 ABI）编译成 `bomb.exe`，请回答：
1. `mov rdi, rax` 这一行会变成哪一条指令？
2. 在执行 `call phase_1` 之前，`main` 必须在栈上满足哪两项硬性约定？

<details><summary>点击查看参考答案与解析</summary>

1. **寄存器变化**：
   - 在 Windows x64 ABI 中，第 1 个指针/整数参数使用 **`RCX`** 而不是 `RDI`；返回值依然在 `RAX` 中。
   - 因此这行会变为：**`mov rcx, rax`**！
2. **`call phase_1` 之前 `main` 的两项硬性栈约定**：
   - **32 字节 Shadow Space（影子空间）**：`main` 必须在当前 `RSP` 上方（即 `[rsp]` 到 `[rsp+0x1f]`）预留至少 `0x20`（32）字节的可写栈空间，供 `phase_1` 按需保存 `RCX/RDX/R8/R9`（通常在 `main` 序言 `sub rsp, ...` 时一次性预留好，不会每次 `call` 都单独减一次）；
   - **16 字节栈对齐**：在执行 `call phase_1` 指令的瞬间，`RSP` 必须是 **16 的整数倍**（即 `RSP & 0xF == 0`），这样 `call` 把 8 字节返回地址压栈后，刚进入 `phase_1` 第一条指令时 `RSP` 末位恰好是 `...8`。

</details>

---

### 练习 2：为什么 Windows x64 的 `phase_1` 开头是 `sub rsp, 0x28` 而不是 `sub rsp, 0x20`？

假设某 Windows x64 程序 `bomb.exe` 的 `main` 在 `RSP = 0x000000A0_0010F800`（末尾 `0x0`，满足 16 字节对齐）处执行 `call phase_1`。`phase_1` 内部没有压入任何非易失寄存器（没有 `push rbp` 或 `push rbx`），但它内部还要调用子函数 `strings_not_equal`。
请按步骤计算：
1. 刚进入 `phase_1` 第一条指令时，`RSP` 的精确值是多少？此时是否满足 16 字节对齐？
2. 如果 `phase_1` 只执行 `sub rsp, 0x20`（只预留 32 字节 Shadow Space）就直接 `call strings_not_equal`，会发生什么架构级风险？
3. 执行 `sub rsp, 0x28` 后，`RSP` 变为多少？为什么恰好是 `0x28`？

<details><summary>点击查看参考答案与解析</summary>

1. **刚进入 `phase_1` 时的 `RSP`**：
   - `call phase_1` 会把 8 字节返回地址压入栈中，使 `RSP` 自动减 `8`。
   - 因此 `RSP = 0x000000A0_0010F800 - 0x8 = 0x000000A0_0010F7F8`。
   - 末位为 `8`（`RSP % 16 == 8`），**当前未 16 字节对齐**！
2. **只执行 `sub rsp, 0x20` 的风险**：
   - `0x000000A0_0010F7F8 - 0x20 = 0x000000A0_0010F7D8`（末位仍为 `8`，违反 ABI！）。
   - 如果 `strings_not_equal` 或更深层调用的 Windows API / CRT 函数里使用了要求 16 字节内存对齐的 SSE 指令（如 `movaps xmmword ptr [rsp+...], xmm0`），CPU 会立刻抛出 **一般保护异常 `#GP(0)` / Access Violation 崩溃**！
3. **执行 `sub rsp, 0x28` 后的结果**：
   - `0x000000A0_0010F7F8 - 0x28 = 0x000000A0_0010F7D0`（末位为 `0`，**严格 16 字节对齐**！）。
   - 拆解公式：**`0x28 (40 字节) = 0x20 (32 字节 Shadow Space) + 0x08 (8 字节对齐补齐)`**。这也是为什么在 WinDbg 中你几乎到处都能看见 `sub rsp, 0x28` / `sub rsp, 0x38` / `sub rsp, 0x48` 这种末尾带 `8` 的栈分配指令！

</details>

---

### 练习 3：制定你的拆弹前“起飞检查单（Pre-Flight Checklist）”

假设明天你拿到了一个全新的 Binary Bomb 可执行文件（未知是 Windows 版还是 Linux 版），请列出一份 **4 步标准化起飞检查单**，写出每一步的目的以及在 **WinDbg** 和 **GDB** 中各自对应的核心命令。

<details><summary>点击查看参考答案与解析</summary>

一份工业级的拆弹起飞检查单如下：

| 步骤 | 核心目的 | WinDbg (Windows x64) 命令 | GDB (Linux x86-64) 命令 |
| :--- | :--- | :--- | :--- |
| **1. 环境与语法校准** | 确认模块加载无误，统一使用 Intel 汇编语法 | `lm`（列出已加载模块，确认 `bomb` 符号就绪；原生即 Intel 语法） | `set disassembly-flavor intel`（切换为 Intel 语法）；`info files` |
| **2. 搜索关键符号** | 找到所有 `phase_*`、`explode_bomb` 与辅助函数地址 | `x bomb!*phase*` 与 `x bomb!*explode*` | `info functions phase` 与 `info functions explode` |
| **3. 部署防爆断点与目标断点** | 防止输错直接退出丢失现场，并在当前待拆关卡入口截停 | `bp bomb!explode_bomb`；`bp bomb!phase_1`；`bl` 复核 | `b explode_bomb`；`b phase_1`；`info breakpoints` 复核 |
| **4. 准备持久化答案文件并启动** | 用文件自动喂入已通过关卡，专注单步剖析当前关卡 | 启动参数传入 `answers.txt`，敲 `g` 运行至断点 | `run answers.txt` 运行至断点 |

按这份检查单养成肌肉记忆，你在后续的 Phase 1 到 Phase 6（乃至任何真实逆向目标的动态分析）中都能稳如泰山、零失误推进！

</details>

<!-- NEXT_STEP_NAV_START -->
---

> ⬅️ 上一课：[在 Visual Studio 中手写 x86-64 汇编（下）](./64-writing-assembly-in-visual-studio-part-3-architecture-1001.md) ｜ 📖 [本课目录](./README.md) ｜ ➡️ 下一课：[WinDbg 实战拆解第一关——Phase 1 汇编精读、内存提密与控制流劫持](./66-cmu-binary-bomb-lab-phase-1-example-in-windbg-architecture.md)
