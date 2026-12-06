# 第 67 课：CMU 二进制炸弹实验复盘——六阶段拆弹通法与双平台实战总结（CMU Binary Bomb Lab: Outro - Architecture 1001: x86-64 Assembly）

> 📍 **当前位置**：[首页](../../README.md) › [🧭 通关向导](../../LEARNING-PATH.md) › [阶段 2](../README.md) › [2.1 x86-64 汇编主课（OST2 Arch1001）](./README.md) › 第 67 / 69 课

> | 项目 | 内容 |
> | :--- | :--- |
> | **所属阶段** | [阶段 2：汇编入门（x86-64 主线 & ARM 选修）](../README.md) |
> | **所属课程** | [2.1 x86-64 汇编主课 — OST2 Architecture 1001](./README.md)（第 67 / 69 课） |
> | **原视频 / 课程直达** | [YouTube 第 67 课原视频](https://www.youtube.com/watch?v=9LphuoZIcPc&list=PLUFkSN0XLZ-m9B0DhHjkXd8foIMuZO1Gd&index=67) ｜ [OST2 官网免费课程页（无广告+测验）](https://ost2.fyi/Arch1001) |
> | **时长 / 章节范围** | `3:01`（CMU Binary Bomb Lab 结语复盘：Phase 2–6 与 Secret Phase 汇编模式总览、WinDbg vs GDB 双平台拆弹对照、自制等价迷你炸弹完整复现） |
> | **前置知识** | 第 03–66 课（寄存器、栈帧、Windows x64 / Linux SysV 调用约定、控制流、位运算、Intel SDM 查表、第 65 课 Bomb Intro、第 66 课 Phase 1 WinDbg 演示） |
> | **资料溯源与严谨度标注** | 基于本集原视频元数据与对应核心逆向技术原理编写，原样本逐帧细节与偏移请对照原视频；本文拆弹通法、经典 CMU 15-213 Bomb Lab 六阶段结构分析以及等价教学实验 `mini_bomb.c` 的反汇编与 GDB 调试输出，均在 Linux x86-64（GCC 13.3 + GNU Binutils 2.42 + GDB 15）环境下实测验证，未编造任何原课程特定样本的内存偏移或固定拆弹密码。 |

## 本节学习目标

完成本课复盘与动手实验后，你应当能够独立达成以下 5 项实战能力：

1. **建立标准化的二进制拆弹工作流（Defusal Methodology）**：不再漫无目的地逐行单步，而是熟练运用“拦截 `explode_bomb` → 识别参数与返回值 → 划分基本块 → 动态印证 → 还原等价 C 逻辑”的五步拆弹法。
2. **掌握 CMU Binary Bomb Lab 六大常规阶段与 Secret Phase 的典型汇编特征**：能够一眼识别字符串校验、栈数组循环递推、`switch` 跳转表与无符号越界防御、递归调用栈帧、位掩码查表（LUT）以及结构体链表节点遍历。
3. **打通 Windows x64（WinDbg）与 Linux System V AMD64（GDB）双平台拆弹差异**：面对 `sscanf` 等多参数库函数调用时，能准确区分 `RCX/RDX/R8/R9` + 32 字节 Shadow Space 栈布局与 `RDI/RSI/RDX/RCX/R8/R9` 寄存器布局，并熟练互译 WinDbg 与 GDB 高频命令。
4. **独立拆解并验证本地三阶段等价教学炸弹 `mini_bomb`**：能逐行读懂 `LEA` 算术优化、PIC 相对跳转表（`movsxd` + `add` + `jmp rax`）以及链表偏移 `[rax+0x8]` 访存，并用 GDB 核验寄存器与内存状态。
5. **规避二进制拆弹与逆向入门的四大高频深坑**：避免陷入库函数源码泥潭、误判有符号与无符号比较、仅靠修改 `RIP` 补丁逃避逻辑分析，以及误读 AT&T 与 Intel 语法的 `CMP` 比较方向。

## 核心英文术语对照表

| 英文术语 | 中文含义 | 本课核心理解 |
| :--- | :--- | :--- |
| **Binary Bomb Lab** | 二进制炸弹实验 | 源自卡内基梅隆大学（CMU）CS:APP 15-213 的经典逆向实验，由多个密码关卡组成，输入错误会触发 `explode_bomb` |
| **Defuse / Detonate** | 拆弹 / 引爆 | 成功满足某阶段全部校验条件并安全返回称为拆弹；触发 `explode_bomb` 导致程序终止称为引爆 |
| **Breakpoint (`bp` / `b`)** | 断点 | 拆弹的第一条铁律：启动程序前务必在 `explode_bomb` 入口下断点，防止误触引爆丢失现场 |
| **Control Flow Graph (CFG)** | 控制流图 | 将线性汇编按条件跳转切分为基本块（Basic Block）与有向边，是识别循环、`if-else` 与 `switch` 结构的利器 |
| **Jump Table** | 跳转表 | 编译器为密集 `switch` 分支生成的目标地址（或相对偏移）数组，常伴随 `cmp` + `ja` 边界检查与间接跳转 `jmp` |
| **Shadow Space (Home Space)** | 影子空间（预留区） | Windows x64 ABI 强制调用者在栈上为前 4 个寄存器参数（`RCX/RDX/R8/R9`）预留的 `0x20`（32）字节区域 |
| **Variadic Function** | 可变参数函数 | 如 `sscanf`/`printf`；在 System V AMD64 下调用前常把 `EAX` 清零以指明传入的浮点向量寄存器（`XMM`）数量 |
| **Lookup Table (LUT)** | 查找表 | 预先存放在 `.rodata`/`.rdata` 的常量数组，常配合位掩码（如 `and eax, 0x0f`）将输入字节映射为目标字符 |
| **Struct Field Offset** | 结构体字段偏移 | 汇编层面不存在成员名，结构体成员访问完全表现为“基址寄存器 + 固定字节偏移”（如 `[rax+0x0]`、`[rax+0x8]`） |
| **Cross-Reference (Xref)** | 交叉引用 | 追踪某个函数（如 `secret_phase`）或字符串在哪些位置被调用/引用，是发现隐藏关卡的核心逆向技巧 |
| **Patching vs. Reversing** | 补丁绕过 vs. 逻辑逆向 | 强行改写 `RIP` 或把 `call explode_bomb` 改为 `NOP` 只能欺骗检查，真正逆向要求推导等价的输入约束与算法 |
| **Step Over vs. Step Into** | 步过 vs. 步入 | 面对 `sscanf`/`puts` 等标准库函数应使用步过（WinDbg `p` / GDB `ni`），避免迷失在几千行 libc 内部实现中 |

---

## 一、为什么 Binary Bomb Lab Outro 是汇编入门的真正“成人礼”？

在上一课（第 66 课）中，我们跟着讲师 Xeno Kovah 在 WinDbg 中完成了 Binary Bomb 的 **Phase 1** 热身：打断点、看参数、读内存中的明文字符串，一切显得水到渠成。但进入真正的 Phase 2 至 Phase 6 乃至隐藏的 **Secret Phase** 后，再也没有明晃晃躺在 `.rdata` 段里等你抄的答案字符串了——你必须靠自己把前 64 课学过的所有积木真正拼成一台机器。

这也是第 67 课 `CMU Binary Bomb Lab: Outro` 虽然时长只有 `3:01`，却在整门 OST2 Architecture 1001 课程中分量极重的原因：它标志着你完成了从**“被动看懂示范汇编”**到**“主动对抗无源码二进制程序”**的身份蜕变。

下面这张流程图浓缩了你在拆解全部 6 个关卡以及今后分析任意真实软件时，都应该严格执行的**标准五步拆弹工作流**：

```mermaid
flowchart TD
    Start["拿到目标二进制 bomb"] --> Step1["1. 防爆起手: 在 explode_bomb 与 phase_N 入口下断点"]
    Step1 --> Step2["2. 识别输入接口: 观察 sscanf 或 read_six_numbers 参数与栈缓冲区"]
    Step2 --> Step3["3. 静态切分结构: 找循环回边、跳转表、递归 call 与结构体偏移"]
    Step3 --> Step4["4. 动态单步印证: 对库函数 Step Over, 对核心校验逻辑检查寄存器与 RFLAGS"]
    Step4 --> Step5["5. 逆推等价 C 逻辑: 求解数学约束, 填入测试输入验证安全返回"]
    Step5 --> Check{"是否触发 explode_bomb?"}
    Check -- "是" --> Trace["检查调用栈回溯 bt / k, 定位是哪条分支跳转引爆"]
    Trace --> Step3
    Check -- "否" --> Next["记录本关拆弹口令与分析笔记, 进入下一阶段或寻找 Secret Phase"]
```

> [!TIP]
> **逆向视角衔接（拆弹思维 = 恶意软件分析 & CTF 逆向思维）**
> 别小看 CMU Binary Bomb Lab 这道诞生于高校课堂的实验题——真实世界里的软件许可证校验（KeygenMe）、CTF 逆向赛题、恶意软件的沙箱反检测分支，以及嵌入式固件里的隐藏调试后门，底层套路与 Binary Bomb 的 6 个关卡几乎一模一样：都是**读取输入 → 经过数学/位运算/表驱动/数据结构变换 → 与目标不变量比对 → 决定放行还是终止**。把这 6 种模式刻进肌肉记忆，你以后在 Ghidra 或 IDA 中扫一眼反汇编就能秒懂函数意图！

---

## 二、CMU Binary Bomb 六大阶段 + Secret Phase 汇编模式全景复盘

由于不同版本的 CMU Binary Bomb（以及 OST2 适配版本）会为每份实例生成不同的常量、字符串或节点数值，本节不依赖任何特定样本的硬编码偏移，而是系统复盘**每一关背后稳定不变的底层汇编范式**，并标出它精准对应了 OST2 Arch1001 前面哪几课的知识：

| 关卡阶段 | 核心算法/数据结构主题 | 标志性 x86-64 汇编指纹（Intel 语法） | 对应 Arch1001 前置课程 |
| :--- | :--- | :--- | :--- |
| **Phase 1** | 字符串相等比较 | `lea rdx/rsi, [rip+...]` 传入常量串，调用 `strings_not_equal`，随后 `test eax, eax; jne explode_bomb` | 第 22–27 课（函数传参）、第 35–36 课（`if` 分支） |
| **Phase 2** | 栈数组 + 循环递推数列 | 调用 `read_six_numbers` 往栈上写入 6 个 `int`（24 字节）；出现 `lea` 算术/加倍/乘加与向低地址回跳的循环边（`jne` / `jl`） | 第 17–18 课（栈数组）、第 41–42 课（循环）、第 50–51 课（乘除） |
| **Phase 3** | `switch-case` 多分支与跳转表 | `sscanf` 读两个参数；经典无符号双重拦截 `cmp eax, N; ja explode_bomb`；紧跟间接跳转 `jmp qword ptr [...]` 或 `movsxd + add + jmp rax` | 第 37–38 课（`if-else` 与 `switch` 跳转表）、无符号 `JA` |
| **Phase 4** | 递归函数与二分搜索 | 内部调用辅助函数 `func4`；该函数体内再次 `call func4` 形成递归，大量保存/恢复被调用者保存寄存器（`RBX/RBP`），通过调整中点 `(low+high)/2` 逼近目标返回值 | 第 06–08 课（栈帧与 `CALL/RET`）、第 48–49 课（有符号右移 `SAR`） |
| **Phase 5** | 位掩码查表映射（LUT） | 校验输入长度（常为 6 字符）；循环体内出现 `movzx eax, byte ptr [rbx+rcx]`、`and eax, 0x0f` 提取低 4 位作为 16 字节常量表的索引，拼接出目标串后再比对 | 第 39–40 课（布尔位运算）、第 43–44 课（位掩码）与零扩展（`MOVZX`） |
| **Phase 6** | 结构体数组与单向链表重排 | 多层嵌套循环校验 6 个数字互不相等且在 `1..6` 之间；紧接着出现成组的结构体偏移访问（如 `[rax+0x0]` 值、`[rax+0x4]` 编号、`[rax+0x8]` `next` 指针），重建链表并检查节点值严格降序/升序 | 第 19–21 课（结构体偏移）、指针追踪与内存布局 |
| **Secret Phase** | 隐藏入口发现 + 二叉搜索树（BST） | 不会直接出现在 `main` 主流程中！需在 `phase_defused` 中发现额外读取隐藏口令的 `sscanf` 调用（通常附在 Phase 4 输入末尾）；内部递归函数 `fun7` 按 `[rdi+0x0]`（值）、`[rdi+0x8]`（左子树）、`[rdi+0x10]`（右子树）遍历 BST | 第 60 课（RTFM 查陌生指令）+ 全局函数交叉引用意识 |

### 关键进阶亮点拆解：为什么 `JA` 能一句代码防住负数？

在 Phase 3（以及几乎所有带范围检查的 C 程序）中，你一定会反复见到这两条指令：

```asm
cmp    dword ptr [rbp-0x4], 0x5   ; 用输入 idx 与上界 5 做减法比较（设置 ZF, SF, CF, OF）
ja     explode_bomb               ; Jump if Above：无符号大于 5 时跳转（CF == 0 且 ZF == 0）
```

很多初学者看到 `cmp eax, 5` 会疑惑：“C 代码里的 `idx` 是有符号 `int`，如果我输入 `-1`，`-1` 明明小于 `5`，为什么没有漏进去？”

关键在于 **`JA`（Jump if Above）是无符号比较跳转**，它检查的是 **`CF == 0 && ZF == 0`**，把 32 位操作数当成 `0x00000000` 到 `0xFFFFFFFF` 的无符号整数看待：
- 若输入 `idx = -1`，其 32 位补码表示为 **`0xFFFFFFFF`（无符号值 `4,294,967,295`）**；
- 执行 `0xFFFFFFFF - 0x00000005 = 0xFFFFFFFA`：没有产生无符号借位（`CF = 0`），结果非零（`ZF = 0`）；
- 因此 `JA` 条件**成立**，立刻跳向 `explode_bomb`！
- 编译器仅用**一条 `CMP` + 一条 `JA`**，就把 `idx < 0 || idx > 5` 两个判断合并成了一次无符号区间检查！

---

## 三、双平台拆弹对照：WinDbg（Windows x64） vs. GDB（Linux System V AMD64）

OST2 Architecture 1001 的一大特色，是讲师在 Windows 环境下用 Visual Studio / WinDbg 演示（如第 66 课），而 CMU 原版 Binary Bomb 与大量 CTF 靶场运行在 Linux x86-64（ELF + GDB）环境中。**两套平台使用完全相同的 x86-64 指令集，但在“函数传参调用约定（ABI）”与“调试器命令”上存在必须牢记的差异！**

### 1. 调用 6 参数 `sscanf(line, "%d %d %d %d", &a[0], &a[1], &a[2], &a[3])` 的双平台栈帧大对比

以拆弹中最常见的多参数调用 `sscanf`（共 6 个参数）为例，对比 **Windows x64 ABI** 与 **Linux System V AMD64 ABI** 在执行 `call sscanf` 那一瞬间，寄存器与栈内存的精确布局：

```text
================================================================================
   Windows x64 ABI (MSVC / WinDbg)       |   Linux System V AMD64 ABI (GCC / GDB)
   前 4 个整数参数进寄存器, 其余压栈     |   前 6 个整数参数全部进寄存器!
   强制预留 0x20 (32 字节) Shadow Space  |   无 Shadow Space (变参函数需清零 EAX)
================================================================================
[寄存器传参]                             | [寄存器传参]
  RCX = 第 1 参: line                    |   RDI = 第 1 参: line
  RDX = 第 2 参: "%d %d %d %d"           |   RSI = 第 2 参: "%d %d %d %d"
  R8  = 第 3 参: &a[0]                   |   RDX = 第 3 参: &a[0]
  R9  = 第 4 参: &a[1]                   |   RCX = 第 4 参: &a[1]
  (第 5、6 参必须放在栈上!)              |   R8  = 第 5 参: &a[2]
                                         |   R9  = 第 6 参: &a[3]
                                         |   EAX = 0 (表示传入 0 个 XMM 浮点参数)
-----------------------------------------+--------------------------------------
[执行 call sscanf 刚进入被调函数时的栈]  | [执行 call sscanf 刚进入被调函数时的栈]
高地址                                   | 高地址 (以第 4 节 stage_loop 栈帧为例)
  +-----------------------------------+  |   (6 个参数全在寄存器, 栈上无参数与 Shadow Space)
  | [RSP+0x30] 第 6 参: &a[3] (8 B)   |  |   (返回地址上方紧接调用者局部栈帧)
  +-----------------------------------+  |   +--------------------------------------+
  | [RSP+0x28] 第 5 参: &a[2] (8 B)   |  |   | [RSP+0x18] Saved RBP (8 B) [RBP+0x0] |
  +-----------------------------------+  |   +--------------------------------------+
  | [RSP+0x20] Shadow Space (R9 槽位) |  |   | [RSP+0x14] a[3] (4 B)     [RBP-0x04] |
  | [RSP+0x18] Shadow Space (R8 槽位) |  |   | [RSP+0x10] a[2] (4 B)     [RBP-0x08] |
  | [RSP+0x10] Shadow Space (RDX槽位) |  |   | [RSP+0x0C] a[1] (4 B)     [RBP-0x0C] |
  | [RSP+0x08] Shadow Space (RCX槽位) |  |   | [RSP+0x08] a[0] (4 B)     [RBP-0x10] |
  +-----------------------------------+  |   +--------------------------------------+
  | [RSP+0x00] Return Address (8 B)   |  |   | [RSP+0x00] Return Address (8 B)      | <-- RSP
  +-----------------------------------+  |   +--------------------------------------+
低地址  ^-- RSP 指向此处                 | 低地址  ^-- RSP 指向此处
================================================================================
注: 两个平台在执行 CALL 指令前都强制要求 RSP 保持 16 字节对齐 (RSP % 16 == 0);
    CALL 将 8 字节返回地址压栈后, 被调函数入口处恒有 RSP % 16 == 8。
```

### 2. WinDbg 与 GDB 高频拆弹命令速查对照表

| 拆弹操作需求 | WinDbg 命令（Windows x64） | GDB 命令（Linux x86-64，Intel 语法） | 实战说明 |
| :--- | :--- | :--- | :--- |
| 切换为 Intel 反汇编语法 | 默认即为 Intel 语法 | `set disassembly-flavor intel` | GDB 默认是 AT&T，进场务必先切 Intel（或写入 `~/.gdbinit`） |
| 在函数入口下断点 | `bp bomb!explode_bomb` | `b explode_bomb` | 拆弹防爆必下第一条断点 |
| 在指定地址下断点 | `bp 0x0040120f` | `b *0x40120f` | GDB 按地址下断点前面**必须加 `*`** |
| 查看当前函数反汇编 | `uf bomb!phase_2` | `disassemble phase_2` | `uf`（Unassemble Function）按函数全貌展开 |
| 继续运行到下一断点 | `g`（Go） | `c`（Continue） | 配合断点快速跳过已通过的关卡 |
| 步过 / 步入一条指令 | `p`（Step Over） / `t`（Trace Into） | `ni`（Nexti） / `si`（Stepi） | 遇到 `sscanf`/`puts` 一定用 `p` 或 `ni` |
| 查看通用寄存器与标志位 | `r` / `r rax, rdx, efl` | `info registers` / `i r rax eflags` | `eflags` 直接显示 `[ ZF SF CF OF ]` 等生效标志 |
| 以 ASCII 查看字符串 | `da @rdx` | `x/s $rsi` | Phase 1 / Phase 5 查看 `.rodata` 目标字符串利器 |
| 查看栈上 6 个 32 位整数 | `dd @rsp L6` | `x/6dw $rsp` | Phase 2 核对 `read_six_numbers` 读入的数组内容 |
| 查看结构体指针（64 位） | `dq @rax L3` | `x/3gx $rax` | Phase 6 追踪链表节点值和 `[rax+0x8]` 下一跳地址 |
| 查看函数调用栈回溯 | `k` / `kp` | `bt` | 一旦断在 `explode_bomb`，立刻 `k` / `bt` 看是谁引爆的！ |

---

## 四、本地可复现综合拆弹实验：编写并亲手拆解 `mini_bomb.c`

为了在不泄露原课程特定答案的前提下，让你在本地亲手走完 **Phase 2（栈数组循环）→ Phase 3（`switch` 跳转表）→ Phase 5/6（结构体链表 + 位掩码查表）** 的完整逆向拆弹流程，下面我们编写一个完全自包含的 3 阶段教学迷你炸弹 `mini_bomb.c`，并在 Linux x86-64 下用 GCC 编译、使用 `objdump -d -M intel` 逐行解剖，最后用 GDB 实测核验。

### 1. 实验源码（`/tmp/mini_bomb.c`）

> 如你在本地复现，建议把源码放在 `/tmp/mini_bomb.c`，实验结束后清理 `/tmp/mini_bomb*`，保持工作目录整洁。

```c
#include <stdio.h>
#include <stdlib.h>
#include <stdint.h>

// 模拟 Phase 6 的链表节点结构体（总大小 16 字节，自然对齐无额外空洞）
typedef struct Node {
    int value;          // 偏移 +0x0 (4 字节)
    int tag;            // 偏移 +0x4 (4 字节)
    struct Node *next;  // 偏移 +0x8 (8 字节)
} Node;

static Node n3 = { 0x15, 3, NULL }; // 21
static Node n2 = { 0x2A, 2, &n3  }; // 42
static Node n1 = { 0x09, 1, &n2  }; // 9

__attribute__((noinline, noreturn))
void explode_bomb(void) {
    puts("BOOM!!! The bomb has blown up.");
    exit(1);
}

// 关卡 1（模拟 Phase 2）：栈数组 + 循环递推关系
__attribute__((noinline))
void stage_loop(const char *line) {
    int a[4];
    if (sscanf(line, "%d %d %d %d", &a[0], &a[1], &a[2], &a[3]) != 4) {
        explode_bomb();
    }
    if (a[0] != 3) {
        explode_bomb();
    }
    for (int i = 1; i < 4; i++) {
        if (a[i] != a[i - 1] * 2 + i) {
            explode_bomb();
        }
    }
}

// 关卡 2（模拟 Phase 3）：switch 跳转表 + 无符号 JA 双重越界检查
__attribute__((noinline))
void stage_switch(const char *line) {
    int idx = 0, val = 0;
    if (sscanf(line, "%d %d", &idx, &val) != 2) {
        explode_bomb();
    }
    int expect;
    switch (idx) {
        case 0: expect = 109; break;
        case 1: expect = 217; break;
        case 2: expect = 305; break;
        case 3: expect = 412; break;
        case 4: expect = 528; break;
        case 5: expect = 619; break;
        default: explode_bomb();
    }
    if (val != expect) {
        explode_bomb();
    }
}

// 关卡 3（模拟 Phase 5/6）：链表结构体偏移遍历 + 位掩码查表
__attribute__((noinline))
void stage_list(const char *line) {
    static const char lut[16] = "maduiersnfotvbyl";
    int expect_sum = 0;
    char expect_ch = 0;
    if (sscanf(line, "%d %c", &expect_sum, &expect_ch) != 2) {
        explode_bomb();
    }
    int sum = 0;
    for (Node *p = &n1; p != NULL; p = p->next) {
        sum += p->value;
    }
    char ch = lut[sum & 0x0F];
    if (sum != expect_sum || ch != expect_ch) {
        explode_bomb();
    }
}

int main(void) {
    stage_loop("3 7 16 35");
    puts("[OK] Stage 1 (Loop/Array) defused!");
    stage_switch("3 412");
    puts("[OK] Stage 2 (Switch/JumpTable) defused!");
    stage_list("72 n");
    puts("[OK] Stage 3 (Struct/List + LUT) defused!");
    puts("Congratulations! All stages defused.");
    return 0;
}
```

### 2. 编译与运行命令

```bash
gcc -O1 -fno-omit-frame-pointer -no-pie -fcf-protection=none -fno-stack-protector -g /tmp/mini_bomb.c -o /tmp/mini_bomb
/tmp/mini_bomb
```

实测终端输出：

```text
[OK] Stage 1 (Loop/Array) defused!
[OK] Stage 2 (Switch/JumpTable) defused!
[OK] Stage 3 (Struct/List + LUT) defused!
Congratulations! All stages defused.
```

### 3. 逐关精读真实 Intel 语法反汇编（`objdump -d -M intel`）

假设你此刻没有上面的 C 源码，只能看到 `objdump -d -M intel /tmp/mini_bomb` 的反汇编结果，我们逐关实战拆解！

#### 关卡 1：`stage_loop`（识别栈数组、`sscanf` 6 参传递与 `LEA` 递推公式）

```asm
0000000000401160 <stage_loop>:
  401160: push   rbp                       ; 保存调用者帧指针
  401161: mov    rbp,rsp                   ; 建立当前函数栈帧基址
  401164: sub    rsp,0x10                  ; 分配 16 字节局部栈空间：int a[4] 位于 [rbp-0x10 .. rbp-0x01]
  401168: lea    rdx,[rbp-0x10]            ; 第 3 参 RDX = &a[0]
  40116c: lea    rcx,[rbp-0xc]             ; 第 4 参 RCX = &a[1]（偏移 +4 字节）
  401170: lea    r9,[rbp-0x4]              ; 第 6 参 R9  = &a[3]（偏移 +12 字节）
  401174: lea    r8,[rbp-0x8]              ; 第 5 参 R8  = &a[2]（偏移 +8 字节）
  401178: lea    rsi,[rip+0xf5e]           ; 第 2 参 RSI = "%d %d %d %d"（第 1 参 RDI 已由调用者传入 line）
  40117f: mov    eax,0x0                   ; SysV 变参函数规范：传入 0 个 XMM 浮点寄存器参数
  401184: call   401040 <__isoc99_sscanf@plt> ; 解析 4 个整数存入栈数组 a[0..3]
  401189: cmp    eax,0x4                   ; 返回值 EAX 是否等于 4？（成功解析 4 个整数）
  40118c: jne    4011b5 <stage_loop+0x55>  ; 不是 4 个 → 跳去 call explode_bomb！
  40118e: cmp    DWORD PTR [rbp-0x10],0x3  ; 校验 a[0] == 3 ？
  401192: jne    4011ba <stage_loop+0x5a>  ; 不等于 3 → 跳去引爆！
  401194: lea    rax,[rbp-0x10]            ; RAX = 游标指针 p，初始指向 &a[0]
  401198: mov    edx,0x1                   ; EDX = 循环计数器 i = 1
  ; ----- 循环体开始 (40119d) -----
  40119d: mov    ecx,DWORD PTR [rax]       ; ECX = *p（即 a[i-1]）
  40119f: lea    ecx,[rdx+rcx*2]           ; 经典 LEA 算术优化！ECX = i + a[i-1] * 2（不改标志位！）
  4011a2: cmp    DWORD PTR [rax+0x4],ecx   ; 比较下一元素 a[i] 与 (a[i-1]*2 + i)
  4011a5: jne    4011bf <stage_loop+0x5f>  ; 不相等 → 引爆！
  4011a7: add    edx,0x1                   ; i++
  4011aa: add    rax,0x4                   ; p 指针前进 4 字节（指向下一个 int）
  4011ae: cmp    edx,0x4                   ; i == 4 了吗？
  4011b1: jne    40119d <stage_loop+0x3d>  ; 未满 4 次则回跳循环体！
  ; ----- 循环体结束 -----
  4011b3: leave                            ; 等价于 mov rsp, rbp; pop rbp
  4011b4: ret                              ; 拆弹成功，安全返回！
  4011b5: call   401146 <explode_bomb>     ; 分支 1 引爆点（sscanf != 4）
  4011ba: call   401146 <explode_bomb>     ; 分支 2 引爆点（a[0] != 3）
  4011bf: call   401146 <explode_bomb>     ; 分支 3 引爆点（递推校验失败）
```

> 逆推拆弹过程：`a[0] = 3` → `a[1] = 3*2 + 1 = 7` → `a[2] = 7*2 + 2 = 16` → `a[3] = 16*2 + 3 = 35`，答案 **`3 7 16 35`**！注意 `40119f` 的 `lea ecx, [rdx+rcx*2]`——如果把它当成“取内存地址”就会瞬间迷路，它纯粹是编译器借 `LEA` 的地址计算单元完成的单周期乘加运算！

#### 关卡 2：`stage_switch`（识别 `JA` 越界防护与相对偏移跳转表）

```asm
00000000004011c4 <stage_switch>:
  4011c4: push   rbp                       ; 保存旧 RBP
  4011c5: mov    rbp,rsp                   ; 建立新栈帧
  4011c8: sub    rsp,0x10                  ; 分配局部空间：[rbp-0x4]=idx, [rbp-0x8]=val
  4011cc: mov    DWORD PTR [rbp-0x4],0x0   ; idx = 0
  4011d3: mov    DWORD PTR [rbp-0x8],0x0   ; val = 0
  4011da: lea    rcx,[rbp-0x8]             ; 第 4 参 RCX = &val
  4011de: lea    rdx,[rbp-0x4]             ; 第 3 参 RDX = &idx
  4011e2: lea    rsi,[rip+0xefa]           ; 第 2 参 RSI = "%d %d"
  4011e9: mov    eax,0x0                   ; 变参函数：XMM 参数数为 0
  4011ee: call   401040 <__isoc99_sscanf@plt>
  4011f3: cmp    eax,0x2                   ; 必须成功读取 2 个整数
  4011f6: jne    401211 <stage_switch+0x4d>; 否则引爆
  4011f8: cmp    DWORD PTR [rbp-0x4],0x5   ; ★ 核心检查：比较 idx 与 5
  4011fc: ja     401237 <stage_switch+0x73>; ★ 无符号大于 5（自动拦住负数与 >5）→ 跳 default 引爆！
  4011fe: mov    eax,DWORD PTR [rbp-0x4]   ; EAX = idx（32 位写操作自动将 RAX 高 32 位清零！）
  401201: lea    rdx,[rip+0xf08]           ; RDX = 0x402110（只读数据段 .rodata 中的跳转表基址）
  401208: movsxd rax,DWORD PTR [rdx+rax*4] ; 读取第 idx 项 32 位有符号相对偏移并符号扩展为 64 位
  40120c: add    rax,rdx                   ; 目标代码地址 = 跳转表基址 0x402110 + 相对偏移
  40120f: jmp    rax                       ; ★ 间接跳转至对应 case 分支！
  401211: call   401146 <explode_bomb>     ; sscanf 失败引爆点
  401216: mov    eax,0x131                 ; case 2: expect = 0x131 (305)
  40121b: cmp    DWORD PTR [rbp-0x8],eax   ; 统一汇聚点：比较 val 与 expect
  40121e: jne    40124a <stage_switch+0x86>; 不等则引爆
  401220: leave                            ; 恢复栈帧
  401221: ret                              ; 安全返回！
  401222: mov    eax,0x19c                 ; case 3: expect = 0x19c (412)
  401227: jmp    40121b <stage_switch+0x57>; 跳回统一比较点
  401229: mov    eax,0x210                 ; case 4: expect = 0x210 (528)
  40122e: jmp    40121b <stage_switch+0x57>
  401230: mov    eax,0x26b                 ; case 5: expect = 0x26b (619)
  401235: jmp    40121b <stage_switch+0x57>
  401237: call   401146 <explode_bomb>     ; default 分支引爆点
  40123c: mov    eax,0x6d                  ; case 0: expect = 0x6d (109)
  401241: jmp    40121b <stage_switch+0x57>
  401243: mov    eax,0xd9                  ; case 1: expect = 0xd9 (217)
  401248: jmp    40121b <stage_switch+0x57>
  40124a: call   401146 <explode_bomb>     ; val != expect 引爆点
```

> 注意 GCC 在 64 位下采用的是**相对偏移跳转表**（`table[idx]` 存的是 32 位负偏移量，加上表基址 `0x402110` 才得到真实目标地址），而不是直接存 64 位绝对地址——这样做既省一半空间，又天然兼容位置无关代码（PIE）！比如当 `idx = 3` 时，`table[3] = -3822`（`-0xeee`），`0x402110 - 0xeee = 0x401222`，正好命中 `mov eax, 0x19c`（十进制 `412`）！

#### 关卡 3：`stage_list`（识别链表结构体偏移与位掩码查表）

```asm
000000000040124f <stage_list>:
  40124f: push   rbp                       ; 建立栈帧
  401250: mov    rbp,rsp
  401253: sub    rsp,0x10                  ; [rbp-0x4]=expect_sum(int), [rbp-0x5]=expect_ch(char)
  401257: mov    DWORD PTR [rbp-0x4],0x0   ; expect_sum = 0
  40125e: mov    BYTE PTR [rbp-0x5],0x0    ; expect_ch = '\0'
  401262: lea    rcx,[rbp-0x5]             ; 第 4 参 RCX = &expect_ch
  401266: lea    rdx,[rbp-0x4]             ; 第 3 参 RDX = &expect_sum
  40126a: lea    rsi,[rip+0xe78]           ; 第 2 参 RSI = "%d %c"
  401271: mov    eax,0x0
  401276: call   401040 <__isoc99_sscanf@plt>
  40127b: cmp    eax,0x2                   ; 是否读入 2 项
  40127e: jne    4012b7 <stage_list+0x68>
  401280: lea    rax,[rip+0x2db9]          ; RAX = &n1 (0x404040)，链表头指针 p
  401287: mov    ecx,0x0                   ; ECX = sum = 0
  ; ----- 链表遍历循环开始 (40128c) -----
  40128c: mov    edx,ecx                   ; EDX = sum
  40128e: add    edx,DWORD PTR [rax]       ; ★ 读取结构体偏移 +0x0 字段：sum += p->value
  401290: mov    ecx,edx
  401292: mov    rax,QWORD PTR [rax+0x8]   ; ★ 读取结构体偏移 +0x8 字段：p = p->next
  401296: test   rax,rax                   ; 判断 p == NULL？（等价于 rax & rax 设置 ZF）
  401299: jne    40128c <stage_list+0x3d>  ; p != NULL 则继续遍历下一节点！
  ; ----- 位掩码查表校验 -----
  40129b: mov    eax,edx                   ; EAX = 最终累加和 sum
  40129d: and    eax,0xf                   ; ★ 位掩码取低 4 位（范围 0..15）
  4012a0: lea    rcx,[rip+0xe89]           ; RCX = 0x402130 (<lut.0> 16 字节查表字符串)
  4012a7: movzx  eax,BYTE PTR [rcx+rax*1]  ; ★ 零扩展读取查表字符 ch = lut[sum & 0xF]
  4012ab: cmp    DWORD PTR [rbp-0x4],edx   ; 校验 expect_sum == sum
  4012ae: jne    4012bc <stage_list+0x6d>
  4012b0: cmp    BYTE PTR [rbp-0x5],al     ; 校验 expect_ch == ch（仅比较低 8 位 AL）
  4012b3: jne    4012bc <stage_list+0x6d>
  4012b5: leave
  4012b6: ret                              ; 全部通过，拆弹完成！
  4012b7: call   401146 <explode_bomb>
  4012bc: call   401146 <explode_bomb>
```

下面用 ASCII 内存布局图直观呈现 `stage_list` 遍历的 3 个非连续链表节点（地址来自真实编译产物）：

```text
    n1 (0x404040)                  n2 (0x404050)                  n3 (0x404030)
  +------------------+           +------------------+           +------------------+
  | +0x0: value = 9  |           | +0x0: value = 42 |           | +0x0: value = 21 |
  | +0x4: tag   = 1  |           | +0x4: tag   = 2  |           | +0x4: tag   = 3  |
  | +0x8: next  -----+---------->| +0x8: next  -----+---------->| +0x8: next = 0x0 | (NULL)
  +------------------+           +------------------+           +------------------+
                                                                  ↑ 注意: n3 地址反而低于 n1!
  累加和 sum = 9 + 42 + 21 = 72 (0x48)                              链表节点未必按地址顺序排布,
  位掩码 idx = 0x48 & 0x0F = 8                                      只能严格沿 [rax+0x8] 追踪!
  查表   ch  = "maduiersnfotvbyl"[8] = 'n'  ==>  拆弹输入: "72 n"
```

### 4. GDB 实测核验（真实终端调试会话摘录）

运行以下 GDB 批处理命令，同时验证 `stage_loop` 的栈数组、`stage_switch` 的跳转表偏移计算与 `stage_list` 的链表指针链：

```bash
gdb -batch \
  -ex "set disassembly-flavor intel" \
  -ex "b explode_bomb" \
  -ex "b *0x401189" \
  -ex "b *0x40120f" \
  -ex "b *0x40128c" \
  -ex "run" \
  -ex "info registers eax rbp rsp" \
  -ex "x/4dw \$rbp-0x10" \
  -ex "c" \
  -ex "info registers rax rdx" \
  -ex "x/6dw 0x402110" \
  -ex "x/2i \$rax" \
  -ex "c" \
  -ex "x/2dw \$rax" -ex "x/gx \$rax+8" -ex "c" \
  -ex "x/2dw \$rax" -ex "x/gx \$rax+8" -ex "c" \
  -ex "x/2dw \$rax" -ex "x/gx \$rax+8" -ex "c" \
  /tmp/mini_bomb
```

真实采集的关键输出节选（完整复现一致）：

```text
Breakpoint 2, 0x0000000000401189 in stage_loop (line=0x4020ef "3 7 16 35")
eax            0x4                 4            <-- sscanf 成功解析 4 个整数
rbp            0x7fffffffd360      0x7fffffffd360
rsp            0x7fffffffd350      0x7fffffffd350
0x7fffffffd350: 3   7   16  35                  <-- 栈数组 a[0..3] 紧贴 [rbp-0x10]
[OK] Stage 1 (Loop/Array) defused!

Breakpoint 3, 0x000000000040120f in stage_switch (line=0x4020f9 "3 412")
rax            0x401222            4198946      <-- 计算结果：0x402110 + (-3822) = 0x401222
rdx            0x402110            4202768      <-- .rodata 中的跳转表基址
0x402110: -3796  -3789  -3834  -3822            <-- case 0, 1, 2, 3 的 32 位有符号相对偏移
0x402120: -3815  -3808                          <-- case 4, 5 的相对偏移
   0x401222 <stage_switch+94>: mov eax,0x19c    <-- 即将跳往的目标：expect = 0x19c (412)
   0x401227 <stage_switch+99>: jmp 0x40121b
[OK] Stage 2 (Switch/JumpTable) defused!

Breakpoint 4, stage_list (line=0x4020ff "72 n")
0x404040 <n1>:   9   1      |  0x404048 <n1+8>: 0x0000000000404050  --> 指向 n2
0x404050 <n2>:  42   2      |  0x404058 <n2+8>: 0x0000000000404030  --> 指向 n3
0x404030 <n3>:  21   3      |  0x404038 <n3+8>: 0x0000000000000000  --> NULL 结束循环
[OK] Stage 3 (Struct/List + LUT) defused!
Congratulations! All stages defused.
```

---

## 五、拆弹复盘的四大避坑指南与进阶跃迁

> [!WARNING]
> **Binary Bomb 与汇编实战最容易踩的 4 个深坑**
> 1. **在 `sscanf`/`printf`/`strcmp` 处误按 `si`/`t`（Step Into）**：一旦步入标准库内部，你会瞬间被上千行 PLT/GOT 延迟绑定代码和 SSE 优化字符串扫描指令淹没！正确做法是直接 **`ni`/`p`（Step Over）**，或者若不小心掉进去立刻用 GDB 的 `finish`（WinDbg 的 `gu` — Go Up）一键跳回当前函数。
> 2. **忘记下断点 `b explode_bomb` 或仅靠修改 `RIP` 糊弄自己**：把 `call explode_bomb` 改成 `NOP` 或者在调试器里硬改 `RIP` 跳过检查只需 3 秒，但它会让你错过本课最宝贵的训练价值——只有亲手算出合法输入，才证明你真正读懂了数据流与约束方程。
> 3. **把 AT&T 语法下的 `cmp` 方向套用到 Intel 语法上（或反之）**：这是初学 GDB 时致死率最高的坑！例如同一条机器码 `83 f8 04`：
>    - **Intel 语法**：`cmp eax, 0x4` → 计算 **`EAX - 4`**，若后续是 `jg`，含义是 `EAX > 4`；
>    - **AT&T 语法**：`cmpl $0x4, %eax` → 依然计算 **`EAX - 4`**（右侧减左侧！），千万不要从左往右误读成 `4 > EAX`！
> 4. **忽略 `LEA` 的纯算术用法与 32 位写入自动清零规则**：例如 `lea ecx, [rdx+rcx*2]` 根本不访问内存；而 `mov eax, DWORD PTR [rbp-0x4]` 在 64 位模式下会自动把 `RAX` 高 32 位清零，所以紧跟的 `[rdx+rax*4]` 不必再单独做 64 位扩展。

---

> [!TIP]
> **逆向视角衔接：从“纯调试器文本流”迈向第 69 课“IDA Free 静态控制流图（CFG）”**
> 在完成 Binary Bomb Phase 1–6 后，你一定深刻体会到了纯命令行调试器（WinDbg/GDB）的痛点：当函数超过 50 行、包含嵌套循环与多路跳转时，盯着一维线性反汇编很容易跳晕。这正是课程压轴彩蛋（第 69 课 `IDA Free`）与后续第 3 阶段工具（Ghidra / IDA Pro / Binary Ninja）存在的意义——**静态反汇编器把基本块画成二维控制流图（CFG），再配合交叉引用（Xrefs）一眼揪出 `secret_phase` 的隐藏入口，配合动态调试验证寄存器与栈，这就是现代逆向工程的“静动结合”王道！**

---

## 课后动手小练习

### 练习 1：手算拆解跳转表与无符号越界防御

下面是一段模拟 Binary Bomb Phase 3 的 Intel 语法 x86-64 汇编片段（Linux System V AMD64，`RDI` 为 `int x`，`RSI` 为 `int y`）：

```asm
check_p3:
    sub    edi, 2
    cmp    edi, 4
    ja     explode
    lea    rdx, [rip + jump_table]
    movsxd rax, DWORD PTR [rdx + rdi*4]
    add    rax, rdx
    jmp    rax
case_a:
    mov    eax, 0x42
    jmp    verify
case_b:
    mov    eax, 0x7f
verify:
    cmp    esi, eax
    jne    explode
    xor    eax, eax
    ret
```

请回答：
1. 输入的 `x`（原始 `EDI`）在什么闭区间范围内，才**不会**在第 3 行 `ja explode` 处直接引爆？
2. 如果输入 `x = 1`，执行 `sub edi, 2` 后 `EDI` 的 32 位十六进制值是多少？为什么会被 `ja explode` 拦截？
3. 为什么 `movsxd rax, DWORD PTR [rdx + rdi*4]` 处可以直接把 64 位 `RDI` 当作索引，而不用担心 `RDI` 高 32 位残留垃圾数据？

<details><summary>点击查看参考答案与解析</summary>

1. **合法区间为 `x ∈ [2, 6]`（即 `2, 3, 4, 5, 6` 共 5 个整数）**：
   - 第一步先做平移 `t = x - 2`；
   - 第二步用无符号比较拦截 `t > 4`（即只有无符号 `0 <= t <= 4` 能通过），还原回 `x` 即 `2 <= x <= 6`。这是编译器处理**非零起始 `switch`（`case 2..6`）**时的标准减法平移优化！
2. **输入 `x = 1` 时的精确状态**：
   - `1 - 2 = -1`，32 位补码表示为 **`0xFFFFFFFF`**；
   - 在无符号语义下，`0xFFFFFFFF = 4,294,967,295 > 4`，`cmp edi, 4` 计算 `0xFFFFFFFF - 4 = 0xFFFFFFFB`，无借位（`CF = 0`）且非零（`ZF = 0`），满足 `JA`（`CF==0 && ZF==0`），立刻跳向 `explode`！
3. **32 位写操作自动零扩展**：
   - 第一行 `sub edi, 2` 写入了 32 位寄存器 `EDI`；根据 x86-64 架构铁律，**任何写入 32 位通用寄存器的操作都会自动将对应 64 位寄存器（`RDI`）的高 32 位清零**！
   - 因此执行完 `sub edi, 2` 且通过 `ja` 后，64 位 `RDI` 的值必定干净地落在 `0x00000000_00000000` 到 `0x00000000_00000004` 之间，可直接用于 64 位变址寻址 `[rdx + rdi*4]`。

</details>

---

### 练习 2：读懂模拟 Phase 4 的递归汇编并反推输入

观察以下一段采用 System V AMD64 调用约定的 Intel 语法递归函数 `func4`（参数：`EDI = x`，`ESI = low`，`EDX = high`）：

```asm
func4:
    mov    eax, edx
    sub    eax, esi
    mov    ecx, eax
    shr    ecx, 31
    add    eax, ecx
    sar    eax, 1
    lea    ecx, [rax + rsi]    ; mid = low + (high - low) / 2
    cmp    ecx, edi
    jg     go_left             ; 若 mid > x，往左半区递归
    jl     go_right            ; 若 mid < x，往右半区递归
    xor    eax, eax            ; mid == x：直接返回 0
    ret
go_left:
    sub    rsp, 8              ; 保持 16 字节栈对齐
    lea    edx, [rcx - 1]      ; high = mid - 1
    call   func4
    add    eax, eax            ; 返回 2 * func4(x, low, mid - 1)
    add    rsp, 8
    ret
go_right:
    sub    rsp, 8
    lea    esi, [rcx + 1]      ; low = mid + 1
    call   func4
    lea    eax, [rax + rax + 1]; 返回 2 * func4(x, mid + 1, high) + 1
    add    rsp, 8
    ret
```

假设主关卡调用 `func4(x, 0, 14)` 并要求返回值为 **`0`** 且只允许 `x ∈ [0, 14]`：
1. 为什么开头 4 条指令（`shr ecx, 31; add eax, ecx; sar eax, 1`）不是简单的一条 `sar eax, 1`？
2. 至少写出 **2 个** 使 `func4(x, 0, 14) == 0` 的合法整数 `x`；如果要让 `func4(x, 0, 14) == 1`，`x` 应该等于多少？
3. 如果这段函数编译在 **Windows x64** 平台上，哪三个参数寄存器会发生变化？`call func4` 之前至少还要在栈上多分配多少字节空间？

<details><summary>点击查看参考答案与解析</summary>

1. **有符号整数除以 2 的向零截断修正（第 48–49 课经典知识点！）**：
   - C 语言规定有符号除法向零取整（如 `-1 / 2 == 0`），而 `sar eax, 1` 是向下取整（`-1 >> 1 == -1`）；
   - `shr ecx, 31` 提取符号位（负数得 `1`，非负数得 `0`），加到 `eax` 上后再 `sar eax, 1`，就能保证负数也能正确向零截断！
2. **手工模拟二分递归路径**：
   - 初始调用：`low = 0, high = 14`，`mid = 0 + (14 - 0) / 2 = 7`：
     - 若 **`x = 7`**：直接命中 `mid == x`，返回 **`0`**！
     - 若 **`x < 7`**（往左递归 `go_left`，返回值翻倍 `2 * ret`）：要使 `2 * ret == 0`，只需子调用返回 `0`！
       - 子区间 `[0, 6]`：`mid = 3` → **`x = 3`** 返回 `0` → 顶层 `2 * 0 = 0`！
       - 继续往左 `[0, 2]`：`mid = 1` → **`x = 1`** 返回 `0` → `2 * (2 * 0) = 0`！
       - 继续往左 `[0, 0]`：`mid = 0` → **`x = 0`** 返回 `0`！
     - 因此使返回值为 `0` 的全部解是 **`x ∈ {0, 1, 3, 7}`**（答出任意 2 个即可）。
   - 若要求 **`func4(x, 0, 14) == 1`**（奇数！）：
     - 顶层 `go_left` 永远返回偶数 `2 * ret`，只有顶层走 **`go_right`**（返回 `2 * ret + 1`）才能得到奇数 `1`，且要求子调用 `func4(x, 8, 14) == 0`！
     - 子区间 `[8, 14]` 的 `mid = 8 + (14 - 8) / 2 = 11` → 当 **`x = 11`** 时子调用直接返回 `0`，顶层返回 `2*0 + 1 = 1`！（沿着 `[8, 14]` 一路向左递归的 `x = 9`、`x = 8` 同样使子调用返回 `0`，故 `x ∈ {8, 9, 11}` 均满足返回值等于 `1`！）
3. **Windows x64 差异**：
   - 参数寄存器从 `EDI, ESI, EDX` 变为 **`ECX, EDX, R8D`**；
   - 每次 `call func4` 之前，除了保持 16 字节对齐的 8 字节外，**必须额外在栈上预留 `0x20`（32 字节）Shadow Space**，因此原本的 `sub rsp, 8` 在 Windows x64 下会变成 **`sub rsp, 0x28`**（40 字节 = 32 字节 Shadow Space + 8 字节对齐填充）！

</details>

---

### 练习 3：从访存偏移还原结构体对齐与链表逻辑

假设你在分析类似 Phase 6 的函数时，看到如下一段循环汇编（Intel 语法，`RAX` 为指向某结构体数组的当前节点指针）：

```asm
loop_check:
    mov    rcx, QWORD PTR [rax + 0x10]
    test   rcx, rcx
    je     done_ok
    mov    edx, DWORD PTR [rax]
    cmp    edx, DWORD PTR [rcx]
    jl     explode_bomb
    mov    rax, rcx
    jmp    loop_check
```

并且你通过查看内存发现 `[rax + 0x08]` 存放着一个 `char` 标志位，而 `[rax + 0x04]` 存放着一个 `int` 节点编号。请回答：
1. 请写出该链表节点对应的等价 C 语言 `struct` 定义，并说明偏移 `+0x09` 到 `+0x0F` 的 7 个字节是什么。
2. 这段循环正在验证链表的什么顺序条件？（升序还是降序？允许相邻相等吗？）

<details><summary>点击查看参考答案与解析</summary>

1. **等价 C 结构体定义与内存对齐（Padding）**：
   ```c
   typedef struct ListNode {
       int   value;            // 偏移 +0x00 .. +0x03 (4 字节)
       int   id;               // 偏移 +0x04 .. +0x07 (4 字节)
       char  flag;             // 偏移 +0x08 (1 字节)
       // 编译器自动插入 7 字节结构体对齐填充 (Padding: +0x09 .. +0x0F)，
       // 以保证 8 字节指针 next 满足 8 字节自然对齐！
       struct ListNode *next;  // 偏移 +0x10 .. +0x17 (8 字节)
   } ListNode;                 // 总大小 sizeof(ListNode) == 0x18 (24 字节)
   ```
   - 偏移 `+0x09` 到 `+0x0F` 是编译器为了满足 64 位指针 `next` 的 **8 字节自然对齐要求**而自动插入的 **7 字节结构体填充空洞（Struct Padding）**！逆向时如果忘记对齐空洞，往往会误以为 `next` 在 `+0x09`。
2. **链表顺序校验条件**：
   - `edx = cur->value`，与 `next->value`（`[rcx]`）比较；
   - `jl explode_bomb`（有符号小于时引爆）：只要出现 `cur->value < next->value` 就爆炸；
   - 反之安全放行的条件是 **`cur->value >= next->value`** ——即链表节点按 **`value` 有符号非递增（降序，且允许相邻节点值相等）** 排列！

</details>

<!-- NEXT_STEP_NAV_START -->
---

> ⬅️ 上一课：[WinDbg 实战拆解第一关——Phase 1 汇编精读、内存提密与控制流劫持](./66-cmu-binary-bomb-lab-phase-1-example-in-windbg-architecture.md) ｜ 📖 [本课目录](./README.md) ｜ ➡️ 下一课：[课程结语与 x86-64 结业总复习手册](./68-class-conclusion-architecture-1001-x86-64-assembly.md)
