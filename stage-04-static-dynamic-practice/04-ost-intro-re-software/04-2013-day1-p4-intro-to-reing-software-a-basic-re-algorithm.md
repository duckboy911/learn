# 从盲人摸象到按图索骥：基础逆向工程算法（2013 Day1 P4: Intro to REing Software - A Basic RE Algorithm）

> 📍 **当前位置**：[首页](../../README.md) › [🧭 通关向导](../../LEARNING-PATH.md) › [阶段 4](../README.md) › [4.4 经典软件逆向方法论（OST 2013）](./README.md) › 第 4 / 24 课

> | 项目 | 内容 |
> | :--- | :--- |
> | **所属阶段** | [阶段 4：系统化静态/动态分析 + Windows PE/x64dbg 过渡 + 刷题通关](../README.md) |
> | **所属课程** | [4.4 OST — Intro Reverse Engineering Software](./README.md)（第 4 / 24 课） |
> | **原视频 / 课程直达** | [YouTube 原视频（2:23）](https://www.youtube.com/watch?v=FDq_ZmFXfgk&list=PLUFkSN0XLZ-nXcDG89jS9iqKBnNHmz7Qw&index=4) ｜ [OpenSecurityTraining 原课程归档页](http://www.OpenSecurityTraining.info/IntroductionToReverseEngineering.html) |
> | **时长 / 范围** | 2:23（Day 1 Part 4：A Basic RE Algorithm） |
> | **前置知识** | 上一课 Know Your Tools（反汇编器、CFG、XREF 与 GDB 基本操作）、x86/x86-64 基本汇编指令与栈帧概念 |
> | **资料溯源与严谨度标注** | 基于本集原视频元数据与对应核心逆向技术原理编写，原样本逐帧细节与偏移请对照原视频；原视频为精炼的 2 分 23 秒方法论总纲，本教材将其展开为可落地的六步工程闭环，并配以本地自编译的等价教学“微型拆弹（Mini-Bomb）”实验在 Ubuntu 24.04 x86-64（GCC 13.3、Binutils 2.42、GDB 15.0）实测验证 |

---

> [!NOTE]
> **架构与时代背景说明**：本课程（OpenSecurityTraining 2013，讲师 Frank Poz）原课基于 **32 位 x86（`EAX/ESP/EBP`、`cdecl`/`stdcall`）** 与经典 IDA Pro / Bomb Lab 实验演示逆向方法论。本教材在忠实提炼原课“基础逆向工程算法”思想的基础上，同步补充 **现代 64 位 x86-64（`RAX/RSP/RBP`、`RDI/RSI/RDX/RCX` 传参）** 与 Ghidra/GDB 实操对照，帮助你直接把这套通用算法带入下一课的 CMU Binary Bomb Lab 及各类现代逆向实战中。

---

## 本节学习目标

学完本课后，你将能够：

1. 剖析初学者在二进制分析中最常踩中的三大效率陷阱（逐行硬读、陷入标准库泥潭、只凭记忆不标注），理解为什么**方法论**比单纯记住更多汇编指令更重要。
2. 完整掌握并复述**基础逆向工程算法（A Basic RE Algorithm）的六步闭环**——从全局初筛、锚点定位、控制流剪枝、增量标注，到动态假设验证与结论抽象。
3. 根据分析目标灵活选用**自顶向下（Top-Down）**、**自底向上（Bottom-Up）**或**双向夹击（Meet-in-the-Middle）**策略，在几分钟内把注意力锁定在真正关键的 1% 代码上。
4. 掌握应对类似 Bomb Lab 关卡型程序的经典**“陷阱反查 + 控制流剪枝”**技巧，并在本地去符号（Stripped）的“微型拆弹”靶标上独立走通从 `strings`/XREF 到反汇编推导、再到 GDB 安全断点验证的完整闭环。
5. 建立规范的**逆向分析笔记习惯**，学会用结构化表格沉淀函数映射、栈帧变量与约束方程，为后续攻克多阶段复杂二进制打下工程基础。

---

## 核心英文术语对照表

| 英文术语 | 中文含义 | 本课核心理解 |
| :--- | :--- | :--- |
| **RE Algorithm / Methodology** | 逆向工程算法 / 方法论 | 面对未知二进制时可重复执行的系统化分析流程，核心在于不断缩小搜索空间并验证假设 |
| **Triage** | 快速初筛 / 分诊 | 深入读代码前的全局侦察步骤（检查格式、架构、保护、字符串与导入函数），决定优先切入方向 |
| **Anchor / Pivot Point** | 锚点 / 切入支点 | 能瞬间把分析师带到核心业务逻辑的显著线索，例如错误提示字符串、特定常量或关键系统 API |
| **Top-Down Analysis** | 自顶向下分析 | 从程序入口（`main`）及高层调用图出发，先理解宏观模块分工再逐层钻取关键子函数的策略 |
| **Bottom-Up Analysis** | 自底向上分析 | 从叶子线索（如报错字符串、陷阱函数、加密常量或敏感 API）通过 XREF 反向追溯调用者的策略 |
| **Call Graph** | 函数调用图 | 展示函数之间“谁调用谁”的全局关系图，用于在进入指令细节前先看清程序骨架 |
| **Control Flow Pruning** | 控制流剪枝 | 在 CFG 中迅速区分“正常主路径”与“报错/退出分支”，先忽略异常分支以降低阅读负担的技巧 |
| **Black-Box Summarization** | 黑盒摘要 | 暂时不深究辅助函数（如 `read_line`、日志打印）的内部细节，仅根据输入输出将其抽象成一句语义标签 |
| **Hypothesis-Driven Debugging** | 假设驱动调试 | 先通过静态分析形成明确猜想，再带着具体问题到调试器中打断点验证，而非漫无目的地单步乱跑 |
| **Binary Bomb Lab** | 二进制拆弹实验 | 源自卡内基梅隆大学（CMU CS:APP）的经典逆向教学实验，也是 OST 课程下一集起的主力实战靶场 |
| **Strength Reduction** | 强度削弱优化 | 编译器用廉价指令替代昂贵算术指令的技术，例如用 `add` 组合代替 `imul 3`，或用 `lea` 完成加法 |

---

## 一、为什么新手总在汇编海洋里迷失？

上一课（Day1 P3: *Know Your Tools*）刚刚带你熟悉了 IDA Pro、Ghidra、GDB 等神兵利器；而紧接着的下一课（Day1 P5）就要正式把你投入赫赫有名的 **CMU Binary Bomb Lab（二进制拆弹实验）**。在这两者之间，讲师 Frank Poz 专门插入了这节虽然只有 2 分多钟、却极其关键的 **Day1 P4: *A Basic RE Algorithm***。

为什么要在实战前急刹车讲“算法”？因为即使工具已经滚瓜烂熟，缺乏系统流程的新手一打开陌生二进制，往往会立刻掉进以下三个经典反模式（Anti-patterns）：

1. **“从第一行读到最后一行”综合征**：打开程序后直接从入口点 `_start` 开始逐条翻译汇编，花了一小时结果一直在读编译器自动生成的 C 运行时初始化（`__libc_start_main`、`_init`、`_fini`）和异常处理桩代码，连核心逻辑的边还没摸到。
2. **“遇函数必点进去”的无底洞递归**：读 `main` 时看到 `call read_line` 点进去看，里面调用了 `fgets` 和 `strcspn` 又想钻进去看，顺着调用链钻了五层，彻底忘了自己最初到底要查什么。
3. **“纯靠脑子硬扛”的认知过载**：既不重命名 `sub_401278`，也不写注释，更不画草稿笔记，同时在脑子里硬记 6 个 `[rbp-0x...]` 栈偏移的含义，不到十分钟就会前后混淆。

**逆向工程不是“把所有汇编翻译成 C 语言”的体力活，而是“用最小成本回答特定工程问题”的侦探工作。** 所谓 **Basic RE Algorithm（基础逆向算法）**，本质上是一套**持续缩小搜索空间（Search Space Reduction）+ 静态/动态假设验证闭环**的标准作业程序（SOP）。

---

## 二、基础逆向工程算法（A Basic RE Algorithm）六步闭环详解

将 OST 课程中提炼的通用逆向流程工程化展开，可以沉淀为一个清晰、可循环迭代的**六步闭环算法**：

```mermaid
flowchart TD
    S1["Step 1 全局初筛与目标界定\n明确问题 检查格式 保护 字符串 导入表"] --> S2["Step 2 寻找锚点与锁定目标函数\n通过 Strings Imports 与 XREF 跳过无关代码"]
    S2 --> S3["Step 3 观察宏观形状与控制流剪枝\n浏览 Call Graph 与 CFG 区分主干与陷阱分支"]
    S3 --> S4["Step 4 由粗到细阅读与增量标注\n先认调用和条件 边读边改名与写注释"]
    S4 --> Q{"逻辑是否清晰\n还是存在复杂计算或疑问?"}
    Q -->|"静态已清晰"| S6["Step 6 抽象总结与脚本验证\n写出等价伪代码 求解脚本并记录笔记"]
    Q -->|"需要运行时实证"| S5["Step 5 假设驱动动态调试\n在关键分支与陷阱处下断点 观察寄存器与内存"]
    S5 -->|"推翻或修正认知"| S4
    S5 -->|"假设获得证实"| S6
    S6 --> NEXT{"是否还有下一关卡\n或更深层模块?"}
    NEXT -->|"继续下一目标"| S2
    NEXT -->|"全部目标达成"| DONE["输出完整逆向分析报告"]
```

下面逐一拆解每一步的核心动作与落地心法：

### Step 1：全局初筛与目标界定（Triage & Goal Definition）
在看任何一条汇编指令之前，先用 1 分钟回答两个问题：
- **我的分析目标是什么？**（例如：找出第 1 关通关输入？识别恶意样本的 C2 域名？评估某个解析函数是否存在整数溢出？）——**目标决定你需要看多深，也决定你可以放心跳过哪些代码**。
- **样本的基本画像是什么？** 用 `file`、`strings`、`readelf`/`PE-bear` 快速摸清架构（32/64 位）、是否 `stripped`、是否加壳、有哪些明文提示字符串和外部导入函数。

### Step 2：寻找锚点与锁定目标函数（Locate Anchors）
拿到字符串表和导入表后，用 **XREF（交叉引用）** 作为跳板，直接“空降”到最相关的代码区。
针对不同样本，最佳锚点选择策略如下表所示：

| 分析推进方向 | 核心思路 | 最适用场景 | 典型操作举例 |
| :--- | :--- | :--- | :--- |
| **自顶向下（Top-Down）** | 从 `main` 入口出发，按执行顺序梳理高层调用图（Call Graph） | 结构规整的命令行程序、多阶段靶场（如 Bomb Lab 的 `phase_1`~`phase_6`） | 先定位 `main`，一眼看清“读输入 → 调关 1 → 调关 2 → 成功”的全局骨架 |
| **自底向上（Bottom-Up）** | 从结果/叶子线索（报错文案、陷阱函数、关键 API）沿 XREF 倒推调用者 | 去符号大程序、GUI 事件驱动程序、只想查某个具体功能点（如解密/发包） | 搜索 `"BOOM!!!"` 找到陷阱函数，再查所有调用它的地方，一次性列出全部校验关卡 |
| **双向夹击（Meet-in-the-Middle）** | 先用 Top-Down 看清 `main` 全貌，再用 Bottom-Up 通过字符串直达关键判定块 | **绝大多数真实逆向与安全审计任务的首选** | 先在 `main` 中标出模块边界，再直接从成功/失败提示字符串反推分支条件 |

### Step 3：观察宏观形状与控制流剪枝（Scope & Prune CFG）
进入目标函数后，**千万别急着读第一条指令**！先缩小图形视图（Graph View），用 10 秒钟看清它的“拓扑形状”：
- 有没有明显的“必死/报错出口”（如 `fail_trap()`、`explode_bomb()`、`exit(1)`）？
- 哪些基本块组成了一连串“串联过关通道”，哪些小块只是报错后退出？
- 存在几个循环回边？有没有 `switch` 扇形分叉？

先识别并忽略那些只负责“打印错误并退出”的枝节，把注意力全部集中在**通向目标出口的主干路径**上，这就是**控制流剪枝（Control Flow Pruning）**。

> [!TIP]
> **逆向视角衔接**：在大型商业软件或企业级蓝队恶意软件分析中，一个二进制动辄包含 5,000+ 个函数，其中往往超过 90% 是静态链接的库代码（如 OpenSSL、C++ STL、CRT）。初级分析师与资深专家的本质差距，就体现在能否借助 **Step 1–3** 在前 5 分钟内干净利落地过滤掉 99% 的噪音代码，把精力全部倾注在最核心的几十行指令上。

### Step 4：由粗到细阅读与增量标注（Iterative Reading & Annotation）
阅读主干基本块时遵循 **“先看 `call` 和 `cmp`/`jcc`，再补算术细节”** 的原则：
1. 先扫一遍块内调用了哪些已知库函数（如 `strcmp`、`sscanf`、`strlen`），把辅助函数做成**黑盒摘要**（例如确定 `0x401337` 只是读一行字符串并去换行后，立即重命名为 `read_line`，后面再也不点进去！）；
2. 紧盯决定生死的 `cmp`/`test` 与条件跳转（`je`/`jne`/`jb`/`jg`），明确“为了不跳进陷阱，寄存器必须满足什么条件”；
3. 每确认一个栈变量或寄存器含义，立刻在工具或笔记中重命名（如 `[rbp-0x14]` → `num_a`）。

### Step 5：假设驱动的动态验证（Hypothesis-Driven Debugging）
当你对某段算术变换、循环索引或内存布局有 80% 把握但不太确定边界细节，或者碰到复杂混淆时，立刻启动调试器（GDB / x64dbg）。
**黄金法则**：
- 永远先在“失败陷阱函数”（如 `fail_trap` / `explode_bomb`）入口下断点，防止输错测试样例直接导致进程退出（在真实 Bomb Lab 校园计分环境中还能防止扣分！）；
- 带着具体问题下断点：例如“我想确认 `sscanf` 返回时 `eax` 是不是 `3`，以及 `[rbp-0x14]` 起的三个 32 位整数是不是我输入的 `a, b, c`”。看完立刻记录并推进，绝不做无意义的单步刷屏。

### Step 6：抽象总结与迭代推进（Synthesize & Iterate）
一个函数分析完毕，用 3～5 行类 C 伪代码或数学约束方程写下它的核心功能，并用 Python/输入测试验证结论 100% 成立，然后立刻关闭这一层的细节包袱，带着高层抽象进入下一个函数或下一阶段！

> [!WARNING]
> **常见坑点与避坑指南：警惕“静态死磕症”与“动态盲跑症”两个极端！**
>
> - **极端一（静态死磕症）**：遇到一段 40 行的位移+查表变换，拒绝开调试器，硬拿纸笔手算半小时，结果因为漏看一条有符号扩展指令（`movsx` vs `movzx`）全盘算错。正确做法：静态摸清输入/输出边界后，用 GDB 喂一个探测输入观察中间状态，30 秒就能校验自己的理解是否跑偏。
> - **极端二（动态盲跑症）**：连函数结构都没看一眼就直接开 GDB 一路按 `ni`/`si` 单步走几百步，不知不觉掉进 `printf` 内部或直接触发 `exit()` 退出，全程只见树木不见森林。正确做法：**静态负责选断点、定假设，动态负责测数据、做裁判**。

---

## 三、衔接下一课 Bomb Lab：控制流剪枝与 32 位 / 64 位识别清单

下一课（Day1 P5）起，OST 课程将正式把这套基础逆向算法应用到经典的 **CMU Binary Bomb Lab** 中。无论是在 32 位原课样本还是现代 64 位靶标里，典型的关卡函数都呈现出极其规整的**“串联哨卡”CFG 形状**：

```text
                ┌──────────────────────────────┐
                │  stage_N(const char *input)  │
                │  解析输入 (如 sscanf / strlen) │
                └──────────────┬───────────────┘
                               │
                     [检查 1: 格式/数量匹配?]
                        ┌──────┴──────┐
                   不满足 (跳转/落空)  满足 (安全通行)
                        ▼             ▼
           ┌─────────────────┐  [检查 2: 首项/关键约束?]
           │ call fail_trap! │    ┌───────┴───────┐
           │ (立即剪枝避开!)   │  不满足           满足
           └─────────────────┘    ▼               ▼
                          ┌──────────────┐  [检查 3: 递推/循环校验?]
                          │ call fail... │    ┌───────┴───────┐
                          └──────────────┘  不满足           满足
                                              ▼               ▼
                                      ┌──────────────┐ ┌──────────────┐
                                      │ call fail... │ │  关卡通过!    │
                                      └──────────────┘ │  puts("OK")  │
                                                       └──────────────┘
```

面对这种“串联哨卡”结构，**控制流剪枝**会让分析速度翻倍：每遇到一个条件跳转 `je safe_next`，紧跟着的往往就是 `call fail_trap`——你甚至不需要再看失败块内部，直接顺着每一个“绕开 `fail_trap` 的条件”一路往下收集数学方程，拼起来就是完整解！

此外，由于 OST 2013 原课视频中的 Bomb Lab 基于 **32 位 x86**，而你在现代 Linux/Windows 上演练的通常是 **64 位 x86-64**，下表为你整理好了在套用 RE 算法时的核心对照清单：

| 观察点 | OST 2013 原课（32 位 x86 `cdecl`） | 现代 Linux 64 位（x86-64 `SysV AMD64`） | 逆向识别要点 |
| :--- | :--- | :--- | :--- |
| **`sscanf(buf, "%d %d %d", &a, &b, &c)` 传参** | 参数从右向左依次 `push` 压栈（`&c` → `&b` → `&a` → fmt → `buf`） | 前 6 参数依次进寄存器：`rdi=buf`, `rsi=fmt`, `rdx=&a`, `rcx=&b`, `r8=&c` | 先找格式串地址，再数后面的输出指针偏移，立即标出 `a/b/c` 对应哪个 `[rbp-X]` |
| **检查 `sscanf` / `strcmp` 返回值** | `cmp eax, 3; je ...` 或 `test eax, eax; jz ...` | 同样看 32 位 `eax`（`cmp eax, 3; je ...`） | `strcmp` 相等返回 `0`（`test eax, eax; je`）；`sscanf` 返回成功解析的字段个数 |
| **编译器算术强度削弱（Strength Reduction）** | 常见 `lea edx, [eax+eax*2]` 表示 `3*a` | 常见 `mov eax, edx; add eax, eax; add edx, eax`（`=3*a`）或 `lea edx, [rax+9]`（`=b+9`） | **重要**：`lea` 不一定是在取内存地址！编译器极爱借 `lea` 做不修改标志位的快速整数加法/乘加 |
| **栈保护 Canary 检查** | 早期部分老题未开启；开启时检查 `gs:0x14` | 现代 GCC 默认开启：`fs:0x28` 存入 `[rbp-0x8]`，返回前核对并可能调用 `__stack_chk_fail` | 属于编译器模板噪音，分析业务约束时直接**剪枝跳过**即可！ |

---

## 四、完整实操演练：在本地教学“微型拆弹（Mini-Bomb）”上走完 RE 算法闭环

为了让你在进入下一课真正的 Bomb Lab 之前，先用自己的双手把**六步 RE 算法**完整跑通一遍，下面我们构造一个无害的、2 关卡本地教学靶标 `mini_bomb.c`，并且**故意用 `strip` 删掉全部自定义函数名**，严格按 Step 1 → Step 6 一步步破解它！

### 0. 编译与准备去符号靶标

将下方代码保存至 `/tmp/mini_bomb.c` 并编译去符号（实验完成后请删除 `/tmp` 下的临时文件）：

```c
// 文件名：/tmp/mini_bomb.c（仿 Bomb Lab 结构的本地教学靶标，完全无害）
#include <stdio.h>
#include <stdlib.h>
#include <string.h>

/* 模拟拆弹失败陷阱函数（等价于 Bomb Lab 中的 explode_bomb） */
static void fail_trap(void) {
    puts("BOOM!!! Triggered fail_trap(). Try analyzing the constraints again.");
    exit(1);
}

/* 第 1 关：校验固定口令字符串（类似 Bomb Lab Phase 1） */
static void stage_1(const char *line) {
    if (strcmp(line, "RE-ALGO-2013") != 0) {
        fail_trap();
    }
    puts("[Stage 1 Defused] Nice string XREF work!");
}

/* 第 2 关：校验 3 个递推整数（类似 Bomb Lab Phase 2 的数值约束） */
static void stage_2(const char *line) {
    int a = 0, b = 0, c = 0;
    if (sscanf(line, "%d %d %d", &a, &b, &c) != 3) {
        fail_trap();
    }
    if (a != 4) {
        fail_trap();
    }
    if (b != a * 3) {
        fail_trap();
    }
    if (c != b + 9) {
        fail_trap();
    }
    puts("[Stage 2 Defused] Arithmetic constraints solved!");
}

/* 辅助函数：安全读取一行输入并去除末尾换行符 */
static void read_line(char *buf, size_t size) {
    if (fgets(buf, (int)size, stdin) == NULL) {
        puts("Unexpected EOF.");
        exit(2);
    }
    buf[strcspn(buf, "\r\n")] = '\0';
}

int main(void) {
    char input[128];

    puts("=== Mini-Bomb Teaching Lab (OST Lesson 04) ===");
    printf("Stage 1 input> ");
    read_line(input, sizeof(input));
    stage_1(input);

    printf("Stage 2 input> ");
    read_line(input, sizeof(input));
    stage_2(input);

    puts("ALL STAGES DEFUSED! Methodology verified.");
    return 0;
}
```

编译并剥离符号（假装我们从未见过上面的源码，现在只面对黑盒程序 `/tmp/mini_bomb`）：

```bash
gcc -O0 -no-pie -Wall -Wextra /tmp/mini_bomb.c -o /tmp/mini_bomb
strip --strip-all /tmp/mini_bomb
```

---

### Step 1：全局初筛与目标界定（Triage）

**明确目标**：找出能让 `/tmp/mini_bomb` 绕过所有失败陷阱并打印通关提示的两行标准输入。

执行侦察命令：

```bash
file /tmp/mini_bomb
strings -t x /tmp/mini_bomb | grep -E "BOOM|Stage|RE-ALGO|%d|Mini-Bomb|ALL STAGES"
readelf -W --dyn-syms /tmp/mini_bomb | grep "FUNC"
```

实测输出：

```text
/tmp/mini_bomb: ELF 64-bit LSB executable, x86-64, version 1 (SYSV), dynamically linked, ..., stripped

   2008 BOOM!!! Triggered fail_trap(). Try analyzing the constraints again.
   204c RE-ALGO-2013
   2060 [Stage 1 Defused] Nice string XREF work!
   2089 %d %d %d
   2098 [Stage 2 Defused] Arithmetic constraints solved!
   20e0 === Mini-Bomb Teaching Lab (OST Lesson 04) ===
   210f Stage 1 input> 
   211f Stage 2 input> 
   2130 ALL STAGES DEFUSED! Methodology verified.

     1: 0000000000000000     0 FUNC    GLOBAL DEFAULT  UND __libc_start_main@GLIBC_2.34 (2)
     2: 0000000000000000     0 FUNC    GLOBAL DEFAULT  UND puts@GLIBC_2.2.5 (3)
     3: 0000000000000000     0 FUNC    GLOBAL DEFAULT  UND __stack_chk_fail@GLIBC_2.4 (4)
     4: 0000000000000000     0 FUNC    GLOBAL DEFAULT  UND printf@GLIBC_2.2.5 (3)
     5: 0000000000000000     0 FUNC    GLOBAL DEFAULT  UND strcspn@GLIBC_2.2.5 (3)
     6: 0000000000000000     0 FUNC    GLOBAL DEFAULT  UND fgets@GLIBC_2.2.5 (3)
     7: 0000000000000000     0 FUNC    GLOBAL DEFAULT  UND strcmp@GLIBC_2.2.5 (3)
     9: 0000000000000000     0 FUNC    GLOBAL DEFAULT  UND __isoc99_sscanf@GLIBC_2.7 (5)
    10: 0000000000000000     0 FUNC    GLOBAL DEFAULT  UND exit@GLIBC_2.2.5 (3)
```

不到 10 秒，初筛结论就极其清晰：
- 64 位去符号 ELF，无加壳；
- 存在明显的失败提示字符串 `0x402008`（`BOOM!!!...`）；
- 导入函数包含 `strcmp` 和 `__isoc99_sscanf`，而字符串列表中紧跟着就出现了 `"RE-ALGO-2013"`（`0x40204c`）和 `"%d %d %d"`（`0x402089`）——高度疑似两关的核心输入格式！

---

### Step 2：Bottom-Up 锚点定位——先抓“爆炸陷阱”，再一网打尽所有关卡

我们不需要翻看上百行启动代码，直接查谁引用了 `BOOM!!!` 字符串（`0x402008`），找到陷阱函数地址，再反查谁调用了陷阱函数！

```bash
# 1. 查找引用 0x402008 ("BOOM!!!") 的函数（锁定陷阱函数）
objdump -d -M intel /tmp/mini_bomb | grep -C 4 "402008"
```

实测输出：

```asm
  401216: f3 0f 1e fa          endbr64                    ; <--- 陷阱函数入口地址: 0x401216 !
  40121a: 55                   push   rbp
  40121b: 48 89 e5             mov    rbp,rsp
  40121e: 48 8d 05 e3 0d 00 00 lea    rax,[rip+0xde3]     # 402008 -> "BOOM!!!..."
  401225: 48 89 c7             mov    rdi,rax
  401228: e8 83 fe ff ff       call   4010b0 <puts@plt>   ; 打印爆炸提示
  40122d: bf 01 00 00 00       mov    edi,0x1
  401232: e8 e9 fe ff ff       call   401120 <exit@plt>   ; 以退出码 1 强行终止
```

立刻记下映射：`0x401216` = **`fail_trap`**！
接着利用 XREF 思路，全文件搜索所有 `call 401216` 的指令，瞬间锁定所有会触发失败的校验关卡：

```bash
# 2. 查找所有调用 fail_trap (0x401216) 的位置
objdump -d -M intel /tmp/mini_bomb | grep -B 2 "call   401216"
```

我们立刻看到两处集中调用 `0x401216` 的代码区间：`0x401237` 起（对应 Stage 1）和 `0x401278` 起（对应 Stage 2）！

---

### Step 3 & Step 4：控制流剪枝 + 由粗到细解读与标注

#### 解读 Stage 1（`0x401237` ~ `0x401277`）

```bash
objdump -d -M intel --start-address=0x401237 --stop-address=0x401278 /tmp/mini_bomb
```

实测反汇编与增量标注：

```asm
  401237: endbr64                                         ; 重命名为 stage_1(char *line)
  40123b: push   rbp
  40123c: mov    rbp,rsp
  40123f: sub    rsp,0x10
  401243: mov    QWORD PTR [rbp-0x8],rdi                  ; 保存参数 line
  401247: mov    rax,QWORD PTR [rbp-0x8]
  40124b: lea    rdx,[rip+0xdfa]                          # 40204c -> "RE-ALGO-2013"
  401252: mov    rsi,rdx                                  ; 第 2 参数 rsi = "RE-ALGO-2013"
  401255: mov    rdi,rax                                  ; 第 1 参数 rdi = 用户输入 line
  401258: call   401100 <strcmp@plt>                      ; 调用 strcmp(line, "RE-ALGO-2013")
  40125d: test   eax,eax                                  ; 判断返回值是否为 0（相等）
  40125f: je     401266                                   ; 相等 -> 跳过陷阱，安全通往 0x401266 !
  401261: call   401216                                   ; [剪枝] 不相等 -> 触发 fail_trap()
  401266: lea    rax,[rip+0xdf3]                          # 402060 -> "[Stage 1 Defused]..."
  40126d: mov    rdi,rax
  401270: call   4010b0 <puts@plt>
  401276: leave
  401277: ret
```

**Stage 1 结论**：只要 `strcmp(line, "RE-ALGO-2013") == 0` 就能跳过 `0x401261` 的陷阱，因此 **Stage 1 答案 = `RE-ALGO-2013`**。

#### 解读 Stage 2（`0x401278` ~ `0x401336`）

```bash
objdump -d -M intel --start-address=0x401278 --stop-address=0x401337 /tmp/mini_bomb
```

实测核心反汇编与逐块剪枝注释（跳过开头的栈保护 Canary 模板）：

```asm
  ; --- [块 1] 初始化 3 个 32 位局部整数并调用 sscanf ---
  401297: mov    DWORD PTR [rbp-0x14],0x0                 ; int a = 0  (标注 [rbp-0x14] -> a)
  40129e: mov    DWORD PTR [rbp-0x10],0x0                 ; int b = 0  (标注 [rbp-0x10] -> b)
  4012a5: mov    DWORD PTR [rbp-0xc],0x0                  ; int c = 0  (标注 [rbp-0xc]  -> c)
  4012ac: lea    rsi,[rbp-0xc]                            ; 临时取 &c
  4012b0: lea    rcx,[rbp-0x10]                           ; 第 4 参数 rcx = &b
  4012b4: lea    rdx,[rbp-0x14]                           ; 第 3 参数 rdx = &a
  4012b8: mov    rax,QWORD PTR [rbp-0x28]                 ; 取出输入字符串 line
  4012bc: mov    r8,rsi                                   ; 第 5 参数 r8  = &c
  4012bf: lea    rsi,[rip+0xdc3]                          # 402089 -> "%d %d %d" (第 2 参数)
  4012c6: mov    rdi,rax                                  ; 第 1 参数 rdi = line
  4012c9: mov    eax,0x0                                  ; 变参函数规范：无浮点参数 AL=0
  4012ce: call   401110 <__isoc99_sscanf@plt>             ; sscanf(line, "%d %d %d", &a, &b, &c)

  ; --- [哨卡 1] 必须成功解析出 3 个整数 ---
  4012d3: cmp    eax,0x3                                  ; 返回值 == 3 ?
  4012d6: je     4012dd                                   ; 满足 -> 进入哨卡 2
  4012d8: call   401216                                   ; [剪枝] 否则 fail_trap()

  ; --- [哨卡 2] 检查第 1 个数 a ---
  4012dd: mov    eax,DWORD PTR [rbp-0x14]                 ; eax = a
  4012e0: cmp    eax,0x4                                  ; a == 4 ?
  4012e3: je     4012ea                                   ; 满足 -> 进入哨卡 3 (约束: a = 4)
  4012e5: call   401216                                   ; [剪枝] 否则 fail_trap()

  ; --- [哨卡 3] 检查第 2 个数 b（注意编译器强度削弱！）---
  4012ea: mov    edx,DWORD PTR [rbp-0x14]                 ; edx = a
  4012ed: mov    eax,edx                                  ; eax = a
  4012ef: add    eax,eax                                  ; eax = 2 * a
  4012f1: add    edx,eax                                  ; edx = a + 2 * a = 3 * a !
  4012f3: mov    eax,DWORD PTR [rbp-0x10]                 ; eax = b
  4012f6: cmp    edx,eax                                  ; 3 * a == b ?
  4012f8: je     4012ff                                   ; 满足 -> 进入哨卡 4 (约束: b = 12)
  4012fa: call   401216                                   ; [剪枝] 否则 fail_trap()

  ; --- [哨卡 4] 检查第 3 个数 c（注意用 lea 做加法！）---
  4012ff: mov    eax,DWORD PTR [rbp-0x10]                 ; eax = b
  401302: lea    edx,[rax+0x9]                            ; edx = b + 9（并非解引用内存！）
  401305: mov    eax,DWORD PTR [rbp-0xc]                  ; eax = c
  401308: cmp    edx,eax                                  ; b + 9 == c ?
  40130a: je     401311                                   ; 满足 -> 过关! (约束: c = 21)
  40130c: call   401216                                   ; [剪枝] 否则 fail_trap()

  ; --- [通关出口] ---
  401311: lea    rax,[rip+0xd80]                          # 402098 -> "[Stage 2 Defused]..."
  401318: mov    rdi,rax
  40131b: call   4010b0 <puts@plt>
```

通过控制流剪枝，我们彻底忽略了 4 次 `fail_trap()` 调用和函数尾部的 Canary 核对，干净利落地抽出三条数学约束：
- $a = 4$
- $b = 3a = 12$
- $c = b + 9 = 21$

---

### Step 5 & Step 6：GDB 动态验证假设 + Python 自动化校验

按照假设驱动调试原则，我们同时设置两个精准断点：
1. `b *0x401216`：在 `fail_trap` 上加安全保险，如果程序意外命中它，立刻停下排查而非退出；
2. `b *0x4012d3`：停在 `sscanf` 返回瞬间，验证 `$eax` 是否等于 `3`，并直接检查栈上 `[rbp-0x14]` 连续三个 32 位十进制整数（`x/3dw $rbp-0x14`）。

```bash
gdb -q -batch \
  -ex "set disassembly-flavor intel" \
  -ex "b *0x401216" \
  -ex "b *0x4012d3" \
  -ex "run <<< \$'RE-ALGO-2013\n4 12 21'" \
  -ex "p/d \$eax" \
  -ex "x/3dw \$rbp-0x14" \
  -ex "continue" \
  /tmp/mini_bomb
```

实测 GDB 输出：

```text
Breakpoint 1 at 0x401216
Breakpoint 2 at 0x4012d3
=== Mini-Bomb Teaching Lab (OST Lesson 04) ===
Stage 1 input> [Stage 1 Defused] Nice string XREF work!

Breakpoint 2, 0x00000000004012d3 in ?? ()
$1 = 3
0x7fffffffd4fc:	4	12	21
Stage 2 input> [Stage 2 Defused] Arithmetic constraints solved!
ALL STAGES DEFUSED! Methodology verified.
[Inferior 1 (process 57220) exited normally]
```

再写一段极简 Python 脚本把推导出的求解逻辑固化下来并做端到端回归测试（记住实验完删除 `/tmp/mini_bomb*`）：

```python
# 文件名：solve_mini_bomb.py（验证推导约束的自动化脚本）
import subprocess

# 根据静态分析提取的约束生成两关输入
stage1_answer = "RE-ALGO-2013"
a = 4
b = a * 3
c = b + 9
stage2_answer = f"{a} {b} {c}"

payload = f"{stage1_answer}\n{stage2_answer}\n"
print(f"[*] Stage 1 = {stage1_answer}")
print(f"[*] Stage 2 = {stage2_answer}")

# 调用本地教学程序验证
res = subprocess.run(
    ["/tmp/mini_bomb"],
    input=payload,
    text=True,
    capture_output=True,
    check=False,
)
print(res.stdout, end="")
print(f"[*] Exit code: {res.returncode}")
```

实测输出：

```text
[*] Stage 1 = RE-ALGO-2013
[*] Stage 2 = 4 12 21
=== Mini-Bomb Teaching Lab (OST Lesson 04) ===
Stage 1 input> [Stage 1 Defused] Nice string XREF work!
Stage 2 input> [Stage 2 Defused] Arithmetic constraints solved!
ALL STAGES DEFUSED! Methodology verified.
[*] Exit code: 0
```

> [!TIP]
> **逆向视角衔接（直通下一课 Bomb Lab）**：刚刚这套“找 `BOOM!!!` 字符串 → 定位陷阱函数 → 查所有 `call` XREF 列出全部关卡 → 对每关剪枝提约束 → GDB 先在陷阱函数下断点再验证”的打法，与下一课（Day1 P5: *Applying the RE Algorithm to the Bomb Lab*）攻克真实 CMU Binary Bomb Lab 的思路**如出一辙**。提前跑通这一遍，你明天看原课时会有“降维打击”的畅快感！

---

## 五、可直接复用的逆向分析复盘模板

从下一课开始进入多阶段实战，强烈建议你为每一个新样本建一份如下结构的 Markdown 分析卡片，严格把 Step 1–6 的产物沉淀下来：

```markdown
## 样本分析卡片：<样本名称>
- **基本信息**：格式（ELF/PE）、位数（32/64）、保护机制（PIE/Canary/NX）、是否 Stripped
- **分析目标**：<一句话写清你要回答什么问题>
- **核心锚点清单**：
  - 关键字符串：`0x402008` ("BOOM!!!")、`0x402089` ("%d %d %d")
  - 关键导入函数：`strcmp`、`sscanf`、`fgets`、`exit`
- **函数重命名映射表**：
  | 虚拟地址 | 工具默认名 | 自定义语义名 | 一句话黑盒摘要 |
  | :--- | :--- | :--- | :--- |
  | `0x401216` | `sub_401216` | `fail_trap` | 打印爆炸提示并 `exit(1)`，调试必下断点 |
  | `0x401237` | `sub_401237` | `stage_1` | `strcmp` 比对固定口令 `"RE-ALGO-2013"` |
  | `0x401278` | `sub_401278` | `stage_2` | `sscanf` 读 3 整数，校验 `a=4, b=3a, c=b+9` |
- **验证结论与复现命令**：`printf "RE-ALGO-2013\n4 12 21\n" | ./mini_bomb` → Exit 0
```

---

## 课后动手小练习

### 练习 1：策略选型——Top-Down 还是 Bottom-Up？

请为下面两个真实安全分析场景选择最合适的切入策略（Top-Down / Bottom-Up / 双向夹击），并说明前两步具体操作：
1. **场景 A**：你收到一个 8 MB 大小、包含 6,000 个函数的去符号 Linux 服务程序，安全审计任务是“核查它读取 `/etc/app/license.key` 文件后是如何验证签名的”。
2. **场景 B**：你拿到一个 20 KB 的教学向多阶段 CrackMe 程序，运行后依次提示用户输入 5 个阶段密码，你需要全部通关。

<details><summary>点击查看参考答案与解析</summary>

1. **场景 A（8 MB 大程序，单一精准目标）→ 强烈推荐 Bottom-Up（自底向上）**：
   - 从 `main` 逐层往下看 6,000 个函数毫无效率。
   - **前两步操作**：① 在 Strings 窗口搜索 `"/etc/app/license.key"`，或在 Imports 窗口搜索 `fopen`/`open`；② 对命中字符串按 XREF 直接空降到读取该文件的函数，再向上追溯 1～2 层调用者找到接收文件缓冲区并执行验签的核心逻辑。
2. **场景 B（20 KB 小程序，多阶段顺序结构）→ 推荐双向夹击（先 Top-Down 搭骨架，再 Bottom-Up 进关卡）**：
   - **前两步操作**：① 先找到 `main` 函数，快速看清 5 个关卡函数的调用顺序与公共失败陷阱地址（Top-Down）；② 在每个关卡内部，利用失败分支或 `sscanf`/`strcmp` 等关键调用做控制流剪枝，快速倒推每关输入约束（Bottom-Up）。

</details>

---

### 练习 2：读懂“强度削弱”汇编并套用剪枝法手算约束

在某个 64 位关卡函数中，假设程序先用 `sscanf(input, "%d %d", &x, &y)` 读取了两个整数，分别保存在 `[rbp-0x10]`（`x`）和 `[rbp-0xc]`（`y`）。随后出现如下汇编片段（其中 `0x401216` 为 `fail_trap`）：

```asm
  401500: mov    eax, DWORD PTR [rbp-0x10]
  401503: shl    eax, 0x2
  401506: cmp    eax, 0x1c
  401509: je     401510
  40150b: call   401216
  401510: mov    eax, DWORD PTR [rbp-0x10]
  401513: lea    edx, [rax+rax*4]
  401516: sub    edx, 0x3
  401519: mov    eax, DWORD PTR [rbp-0xc]
  40151c: cmp    edx, eax
  40151e: je     401525
  401520: call   401216
  401525: nop
```

请写出能够安全到达 `0x401525` 的两个十进制整数 `x` 和 `y`，并解释 `shl eax, 0x2` 与 `lea edx, [rax+rax*4]` 对应的算术含义。

<details><summary>点击查看参考答案与解析</summary>

1. **求解 `x`（`[rbp-0x10]`）**：
   - `shl eax, 0x2` 将 `x` 左移 2 位，等价于算术运算 `x * 4`（强度削弱：用移位代替乘以 2 的幂）；
   - `cmp eax, 0x1c` 比较 `4 * x` 与 `0x1c`（十进制 `28`）；
   - 要满足 `je 401510` 避开 `fail_trap`，必须有 $4x = 28 \Rightarrow \mathbf{x = 7}$。
2. **求解 `y`（`[rbp-0xc]`）**：
   - `lea edx, [rax+rax*4]` 利用地址计算单元计算 `x + 4 * x = 5 * x`（注意 `lea` 并不访问内存！）；
   - 当 `x = 7` 时，`edx = 5 * 7 = 35`；
   - `sub edx, 0x3` 计算 `35 - 3 = 32`；
   - `cmp edx, eax` 比较 `edx`（`32`）与 `y`（`[rbp-0xc]`），要满足 `je 401525`，必须有 $\mathbf{y = 32}$。
3. **最终输入答案**：`7 32`。

</details>

---

### 练习 3：动手扩展 Mini-Bomb 实验并演练防炸断点

请复制第四节的 `/tmp/mini_bomb.c`，为其新增第 3 关 `stage_3(const char *line)`：要求用户输入一个 4 字符字符串，使前两个字符的 ASCII 码之和等于 `131`（例如 `'A'(65) + 'B'(66)`），且第 3、4 个字符相等。编译并 `strip` 后：
1. 在不看源码的前提下，用 `objdump` 找到新关卡地址并核对生成的比较指令；
2. 在 GDB 中故意输入一组错误答案，验证提前在 `fail_trap` 下断点能否成功在程序调用 `exit(1)` 前拦截住执行流；
3. 实验结束后执行 `rm -f /tmp/mini_bomb*` 保持环境整洁。

<details><summary>点击查看参考答案与解析</summary>

新增 `stage_3` 参考实现：

```c
static void stage_3(const char *line) {
    if (strlen(line) != 4) {
        fail_trap();
    }
    if ((unsigned char)line[0] + (unsigned char)line[1] != 131) {
        fail_trap();
    }
    if (line[2] != line[3]) {
        fail_trap();
    }
    puts("[Stage 3 Defused] Custom stage passed!");
}
```

**GDB 拦截验证要点**：
- 在 `fail_trap` 入口下断点（`b *0x<fail_trap地址>`）后运行错误输入，GDB 会立即停在 `fail_trap` 第一条指令处，此时执行 `bt`（`backtrace`）或查看栈顶返回地址 `x/gx $rsp`，可以一眼看出**究竟是哪一关、哪一条校验指令触发了失败**！
- 这个“在陷阱函数下断点 + 看返回地址定位失败哨卡”的技巧，在分析复杂多分支程序和 CMU Bomb Lab 中极其实用。

合法通关示例输入（多解之一）：`ABzz`（`65 + 66 = 131`，且 `'z' == 'z'`）。

</details>

<!-- NEXT_STEP_NAV_START -->
---

> ⬅️ 上一课：[工欲善其事：逆向核心工具链与 IDA / Ghidra 交互式导览](./03-2013-day1-p3-intro-to-reing-software-know-your-tools.md) ｜ 📖 [本课目录](./README.md) ｜ ➡️ 下一课：[将基本逆向算法应用于 Bomb Lab 实战](./05-2013-day1-p5-intro-to-reing-software-applying-the-re-algor.md)
