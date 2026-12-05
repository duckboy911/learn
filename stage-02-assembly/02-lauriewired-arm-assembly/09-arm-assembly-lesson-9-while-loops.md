# 第 9 课：While 循环的汇编实现（ARM Assembly: Lesson 9 - While Loops）

> 📍 **当前位置**：[首页](../../README.md) › [🧭 通关向导](../../LEARNING-PATH.md) › [阶段 2](../README.md) › [2.2 ARM 汇编入门（移动端/嵌入式选修）](./README.md) › 第 9 / 11 课

> | 项目 | 内容 |
> | :--- | :--- |
> | **所属阶段** | [阶段 2：汇编入门（x86-64 主线 & ARM 选修）](../README.md) |
> | **所属课程** | [2.2 ARM 汇编选修 — LaurieWired Practical ARM Assembly](./README.md)（第 9 / 11 课） |
> | **原视频 / 课程直达链接** | [ARM Assembly: Lesson 9 (While Loops) — LaurieWired](https://www.youtube.com/watch?v=rg3aBTjsUms&list=PLn_It163He32Ujm-l_czgEBhbJjOUgFhg&index=9) |
> | **时长 / 章节范围** | `8:34`（涵盖 Intro、Example C Code、Creating Equivalent ASM、Conditional Execution、Labels、Unconditional Branching、Stepping through、Recap 共 8 个小节） |
> | **前置知识** | 第 1–8 课（`MOV`/`ADD`/`SUB`、`CPSR` 状态标志 `N/Z/C/V`、`CMP` 比较指令、无条件分支 `B` 与条件分支 `BEQ`/`BNE`/`BGE`/`BLT`）；阶段 1 C 语言 `while` 循环基础 |
> | **资料溯源与严谨度标注** | 基于本集原视频元数据（标题、简介、精确章节时间戳与 CPULator 链接）及 ARMv7-A 体系结构参考手册编写，采用等价可直接在 [CPULator ARMv7 模拟器](https://cpulator.01xz.net/?sys=arm) 复现的教学示例展开原理与单步追踪；原样本逐帧细节与偏移请对照原视频。 |

**本课涵盖的原视频精确时间戳导航：**

- [`00:00`](https://www.youtube.com/watch?v=rg3aBTjsUms&t=0s) — `Intro`（课程导入：用分支构建循环）
- [`00:46`](https://www.youtube.com/watch?v=rg3aBTjsUms&t=46s) — `Example C Code`（C 语言 `while` 循环原型剖析）
- [`01:30`](https://www.youtube.com/watch?v=rg3aBTjsUms&t=90s) — `Creating Equivalent ASM`（编写等价的 ARMv7 汇编代码）
- [`02:53`](https://www.youtube.com/watch?v=rg3aBTjsUms&t=173s) — `Conditional Execution`（条件执行与条件码后缀）
- [`03:29`](https://www.youtube.com/watch?v=rg3aBTjsUms&t=209s) — `Labels`（标签的本质与跳转目标）
- [`05:01`](https://www.youtube.com/watch?v=rg3aBTjsUms&t=301s) — `Unconditional Branching`（无条件跳转 `B` 形成闭环回边）
- [`06:08`](https://www.youtube.com/watch?v=rg3aBTjsUms&t=368s) — `Stepping through`（在 CPULator 中单步跟踪执行状态）
- [`07:49`](https://www.youtube.com/watch?v=rg3aBTjsUms&t=469s) — `Recap`（核心知识点复盘）

---

## 本节学习目标

完成本课学习与 CPULator 单步实验后，你应当能够做到：

1. **掌握高级语言 `while` 循环到 ARMv7 汇编的映射规律**：理解为什么汇编实现 `while` 循环时通常会**对循环条件取反**（不满足条件时跳出循环），并能熟练手写完整的入口判定循环。
2. **理解并正确运用 ARMv7 条件码与 `CPSR` 标志位**：能够结合 `CMP` 指令对 `N`、`Z`、`C`、`V` 四位标志的影响，准确区分有符号条件（`LT`/`GE`/`LE`/`GT`）与无符号条件（`LO`/`HS`/`LS`/`HI`），并认识 ARM 独有的通用指令条件执行特性。
3. **理清标签（Label）与无条件分支（`B`）的协作机制**：理解标签在机器码阶段如何解析为 PC 相对偏移，以及无条件跳转如何构造控制流图中的**回边（Back Edge）**。
4. **具备在逆向工具中快速识别 ARM 循环结构的能力**：能在 CPULator、Ghidra 或 IDA Pro 的反汇编视图中，快速定位循环初始值、循环体操作、步进更新与退出边界，并警惕常见的差一错误（Off-by-One）与死循环陷阱。

---

## 核心英文术语对照表

| 英文术语 | 中文含义 | 本课核心理解 |
| :--- | :--- | :--- |
| **While Loop** | `while` 循环 | 入口判定型循环：先检查条件，成立才进入循环体，执行完毕后跳回重新判断 |
| **Condition Inversion** | 条件取反 | 汇编实现 `while (cond)` 时的经典手法：改为判断 `!(cond)`，一旦满足即跳出循环 |
| **Loop Counter** | 循环计数器 | 控制循环迭代次数的变量（如 C 中的 `i`），在 ARM 汇编中常驻留在通用寄存器（如 `R0`） |
| **Label** | 标签 | 汇编源码中标记代码位置的符号（如 `loop:`、`end_loop:`），不占用任何机器码字节 |
| **Conditional Branch** | 条件分支 | 仅当 `CPSR` 满足指定条件码时才修改 `PC` 的跳转指令（如 `BGE`、`BLT`、`BEQ`） |
| **Unconditional Branch** | 无条件分支 | 无论标志位状态如何都强制跳转到目标标签的指令（`B label`），用于构成循环回跳 |
| **Conditional Execution** | 条件执行（谓词化） | ARMv7（32 位 ARM）核心特性：几乎所有数据处理指令都能加条件后缀（如 `ADDLT`）按标志决定是否执行 |
| **CPSR (Current Program Status Register)** | 当前程序状态寄存器 | 保存运算结果标志位 `N`（负）、`Z`（零）、`C`（进位/无借位）、`V`（有符号溢出） |
| **Back Edge** | 回边 | 控制流图（CFG）中从高地址基本块指回低地址循环头的跳转边，是逆向识别循环的头号特征 |
| **Program Counter (`PC` / `R15`)** | 程序计数器 | 指向指令执行流的特殊寄存器；ARMv7 模式下每条指令定长 4 字节，顺序执行时 `PC` 每次 `+4` |
| **Off-by-One Error** | 差一错误 | 循环边界多执行或少执行一次的经典 Bug，常由混淆 `BGE`（`>=`）与 `BGT`（`>`）引发 |
| **Infinite Loop** | 死循环 | 循环终止条件永远无法满足（如忘记更新计数器）或误写成自跳转导致的永不停止循环 |

---

## 一、从高级语言看 While 循环：C 语言原型拆解（`Example C Code`，00:46）

在 CPU 的硬件世界里，**根本没有名为 `while`、`for` 或 `do-while` 的原生机器指令**。所有你在 C 语言或 Python 里写下的循环语句，在编译为 ARM 汇编后，本质上都是上一课学过的三件老朋友的组合：

1. **比较指令（`CMP`）** —— 检测循环条件并刷新 `CPSR` 标志位；
2. **条件分支（如 `BGE`、`BEQ`）** —— 条件不再满足时，跳出循环；
3. **无条件分支（`B`）** —— 循环体执行到末尾时，强制跳回开头再测一次。

为了让你直观看到整个转换过程，我们先构建一段清晰且便于手工追踪的等价 C 语言教学原型（计算 `0 + 1 + 2` 的累加和）：

```c
// 等价教学示例：使用 while 循环计算 0 到 2 的整数和
int main(void) {
    int i = 0;          // ① 初始化循环计数器 i
    int sum = 0;        // ① 初始化累加器 sum

    while (i < 3) {     // ② 入口条件检查：只要 i < 3 就继续执行
        sum = sum + i;  // ③ 循环体核心逻辑：将当前 i 累加到 sum
        i = i + 1;      // ③ 步进更新：修改循环变量，推动循环向终止迈进
    }                   // ④ 到达右花括号，无条件回到第 ② 步重新判断

    return sum;         // 循环结束后 sum = 0 + 1 + 2 = 3
}
```

把这段 C 代码按控制流拆开，你会发现一个极其重要的转换心法——**条件取反（Condition Inversion）**：

- 在 C 语言里，我们站在“**留下来**”的视角写条件：`while (i < 3)`（如果 `i < 3`，就进入循环体）。
- 但在汇编里，指令默认是从上往下顺序执行的（`PC = PC + 4`）。如果我们让 `i < 3` 时**自然掉进**紧跟在后面的循环体，那么需要显式跳转的恰恰是“**离开循环**”的那条路！
- 因此，C 语言的 `while (i < 3)` 在汇编中会自然翻转为：**“比较 `i` 和 `3`，如果 `i >= 3`（不小于 3），立刻跳转到 `end_loop` 离开！”**

> [!TIP]
> **逆向视角衔接：阅读反汇编时的“反直觉矫正”**
> 当你在 Ghidra、IDA Pro 或 objdump 中分析真实 ARM 二进制文件（如 Android `libnative.so` 或路由器 ELF 固件）时，如果看到一段循环头部写着：
> `CMP R0, #0x10` 紧跟 `BGE loc_exit`
> 请立刻在大脑中做一次逻辑取反：跳走的条件是 `R0 >= 16`，说明**留在循环内部执行的条件是 `while (R0 < 16)`**！养成看到退出跳转就顺手取反的习惯，你还原高级语言条件式的速度会直接翻倍。

---

## 二、用 ARMv7 汇编等价实现 While 循环（`Creating Equivalent ASM`，01:30）

ARM 属于经典的 **RISC（精简指令集计算机）** 架构，遵循 **Load/Store 哲学**：算术与比较指令只能直接操作寄存器，而且在 32 位 ARM 模式下，**每条指令固定占用 4 字节（32 bits）**。

下面我们把上一节的 C 语言 `while` 循环逐行翻译成**完整、可直接在 [CPULator ARMv7 模拟器](https://cpulator.01xz.net/?sys=arm) 编译运行**的 GNU ARM 汇编代码（注意：ARM 汇编的操作数顺序与 x86 Intel 语法一致，均为 **`目标寄存器在前，源操作数在后`**，例如 `ADD Rd, Rn, Operand2`；立即数前面必须加 `#`，注释使用 `@`）。

### 1. 标准入口判定型（Top-Tested Loop，与源码逐行对应）

```armasm
@ 文件示例：while_loop_demo.s（适用于 CPULator ARMv7 / ARMv7 Linux）
@ 功能：等价实现 C 代码 int i = 0, sum = 0; while (i < 3) { sum += i; i++; }

.global _start              @ 声明程序入口符号 _start，供链接器/模拟器定位起点
.text                       @ 指定以下代码放入只读代码段 (.text)

_start:
    MOV R0, #0              @ ① 初始化循环计数器 i = 0（存入 R0）
    MOV R1, #0              @ ① 初始化累加器 sum = 0（存入 R1）

loop:                       @ 【标签】循环入口头（Loop Header）
    CMP R0, #3              @ ② 计算 R0 - 3（不改 R0），根据结果更新 CPSR 的 N/Z/C/V
    BGE end_loop            @ ② 条件取反：若有符号 R0 >= 3（即不满足 i < 3），跳出循环

    ADD R1, R1, R0          @ ③ 循环体：sum = sum + i（R1 = R1 + R0）
    ADD R0, R0, #1          @ ③ 步进更新：i = i + 1（R0 = R0 + 1）
    B   loop                @ ④ 无条件跳转回 loop 标签，构成循环闭环（Back Edge）

end_loop:                   @ 【标签】循环出口（Loop Exit）
    MOV R7, #1              @ 准备 Linux ARM EABI 的 exit 系统调用号 1（便于观察停机）
    SWI 0                   @ 触发软件中断停止执行（在 CPULator 裸机模式下也可改用 B . 原地停机）
```

### 2. 控制流图（CFG）可视化

让我们用 Mermaid 流程图直观呈现上面这段 ARM 汇编的控制流。你会一眼看到构成循环的“回边”箭头：

```mermaid
flowchart TD
    Init["初始化阶段: MOV R0, #0 与 MOV R1, #0"] --> LoopHead["loop 标签: CMP R0, #3"]
    LoopHead --> BranchCheck{"BGE end_loop: 有符号 R0 >= 3 ?"}
    BranchCheck -->|"否 (R0 < 3, 顺序掉入)"| Body["循环体: ADD R1, R1, R0 与 ADD R0, R0, #1"]
    Body --> BackEdge["B loop: 无条件跳回循环头 (Back Edge)"]
    BackEdge --> LoopHead
    BranchCheck -->|"是 (R0 >= 3, 跳出循环)"| Exit["end_loop 标签: 循环结束, R1 = 3"]
```

### 3. 进阶对比：为什么编译器 `-O2` 常把 `while` 改写成“底测型循环”？

如果你把同样的 C 代码交给 `arm-linux-gnueabihf-gcc -O2` 编译，再用 Ghidra 反汇编，你会惊讶地发现编译器常常生成如下布局（称为 **Loop Inversion / 底部条件回跳**）：

```armasm
@ 编译器优化风格（每次迭代仅执行 1 条分支指令，而非 2 条）
    MOV R0, #0              @ i = 0
    MOV R1, #0              @ sum = 0
    B   loop_check          @ 首次进入直接跳到末尾的条件检查（确保 i>=3 时 0 次执行）

loop_body:                  @ 【循环体】
    ADD R1, R1, R0          @ sum += i
    ADD R0, R0, #1          @ i++

loop_check:                 @ 【底部条件检查】
    CMP R0, #3              @ 比较 i 与 3
    BLT loop_body           @ 若 i < 3，直接条件跳回循环体！（正向条件，无需额外的 B）

end_loop:
    MOV R7, #1
    SWI 0
```

**为什么要这样折腾？**
数一下每次迭代经过的跳转指令数你就明白了：
- **顶测型（教学直译版）**：每一轮循环都要执行 **2 条分支指令**（头部一次 `BGE end_loop`，尾部一次 `B loop`）。
- **底测型（编译器优化版）**：除了首次进入前的 `B loop_check`，后续每一轮循环内部**只执行 1 条分支指令**（底部的 `BLT loop_body`）！对于执行数百万次的加密、解码或图像处理循环，减少一半分支指令对流水线性能提升巨大。

---

## 三、深入机制：条件执行、标签与无条件跳转（02:53–05:01）

### 1. 条件执行与 ARM 条件码（`Conditional Execution`，02:53）

在 x86 架构中，条件码主要用在跳转指令（如 `je`、`jge`）和极少数条件传送指令（`cmov`）上。但 **32 位 ARMv7 架构有一项极其著名的设计美学——条件执行（Conditional Execution / Predication）**：

每条 32 位 ARM 机器码的最高 4 位（Bit `[31:28]`）都是**条件字段（Condition Field）**！这意味着**不仅 `B` 分支指令可以加条件后缀，连 `ADD`、`SUB`、`MOV`、`LDR` 等普通运算指令也可以直接挂上条件后缀**。当 `CPSR` 标志位满足该后缀时，CPU 正常执行该指令；不满足时，CPU 自动把它当作一条空操作（`NOP`）跳过，从而避免短分支引发的流水线冲刷！

首先，牢记 `CMP Rn, Operand2` 在底层做的精确运算：

```text
CMP Rn, Operand2   等价于   丢弃结果的 (Rn - Operand2)   即   Rn + (~Operand2) + 1
```

运算结果不会写回任何通用寄存器，但会精确刷新 `CPSR` 的高 4 位条件标志：
- **`N`（Negative，负标志）**：结果的第 31 位（符号位）为 `1` 时置 `1`，否则为 `0`。
- **`Z`（Zero，零标志）**：32 位结果全为 `0` 时置 `1`，否则为 `0`。
- **`C`（Carry，进位/无借位标志）**：**极其关键的 ARM 细节！** 在减法和 `CMP` 中，`C = 1` 表示**无借位**（即无符号数 `Rn >= Operand2`）；`C = 0` 表示**发生了借位**（即无符号数 `Rn < Operand2`）。这与 x86 的 `CF`（减法借位时 `CF = 1`）**正好相反**！
- **`V`（Overflow，有符号溢出标志）**：有符号补码运算超出 `[-2^31, 2^31 - 1]` 范围时置 `1`，否则为 `0`。

下表整理了 ARMv7 最常用的条件码后缀（Mnemonic Extensions，对应官方 ARM DDI0406 文档）：

| 后缀 | 英文全称 | 标志位判定条件 | 适用场景（紧跟 `CMP R0, R1` 后） |
| :---: | :--- | :--- | :--- |
| **`EQ`** | Equal | `Z == 1` | 相等：`R0 == R1` |
| **`NE`** | Not Equal | `Z == 0` | 不等：`R0 != R1` |
| **`LT`** | Signed Less Than | `N != V` | **有符号**小于：`R0 < R1` |
| **`LE`** | Signed Less or Equal | `Z == 1` 或 `N != V` | **有符号**小于等于：`R0 <= R1` |
| **`GT`** | Signed Greater Than | `Z == 0` 且 `N == V` | **有符号**大于：`R0 > R1` |
| **`GE`** | Signed Greater or Equal | `N == V` | **有符号**大于等于：`R0 >= R1` |
| **`LO` / `CC`** | Unsigned Lower (Carry Clear) | `C == 0` | **无符号**小于：`R0 < R1` |
| **`LS`** | Unsigned Lower or Same | `C == 0` 或 `Z == 1` | **无符号**小于等于：`R0 <= R1` |
| **`HI`** | Unsigned Higher | `C == 1` 且 `Z == 0` | **无符号**大于：`R0 > R1` |
| **`HS` / `CS`** | Unsigned Higher or Same (Carry Set) | `C == 1` | **无符号**大于等于：`R0 >= R1` |
| **`AL`** | Always（默认，通常省略） | 总是成立 | 无条件执行（普通 `MOV` 实质就是 `MOVAL`） |

**感受 ARMv7 条件执行的威力：**
看下面这段极简的条件执行版循环——我们在指令本身加上了 `LT` 后缀，甚至省掉了 `end_loop` 跳转分支：

```armasm
@ 利用 ARMv7 条件执行后缀（Predication）实现的精简循环
    MOV R0, #0              @ i = 0
    MOV R1, #0              @ sum = 0

loop:
    CMP   R0, #3            @ 刷新 CPSR 标志位（注意：后面的 ADD 不带 S 后缀，不会破坏标志！）
    ADDLT R1, R1, R0        @ 仅当 R0 < 3 (LT) 时才执行 sum += i
    ADDLT R0, R0, #1        @ 仅当 R0 < 3 (LT) 时才执行 i++
    BLT   loop              @ 仅当刚才的 CMP 满足 LT 时才跳回 loop；否则自然掉入下一行退出！

    MOV R7, #1              @ 当 R0 == 3 时，上面三条带 LT 的指令全部变 NOP，直接落到这里！
    SWI 0
```

这段代码的精妙之处在于：**`ADDLT` 没有加 `S` 后缀**，所以它修改了 `R1` 和 `R0`，却**完全不会覆盖 `CMP` 刚设置好的 `CPSR` 标志位**！因此紧随其后的第二条 `ADDLT` 和 `BLT` 依然共享同一次 `CMP` 的判断结果！

> [!NOTE]
> **ARMv7（32 位）与 AArch64（ARM64）的架构演进差异**
> 这种“几乎所有指令都支持条件后缀”的特性属于 **32 位 ARMv7（AArch32）** 的经典设计。到了现代 Android 旗舰机和 Apple Silicon 使用的 **64 位 AArch64（ARM64）** 时，为了节省宝贵的指令编码空间并简化乱序超标量执行，ARM 官方**取消了普通运算指令的通用条件执行**，改为使用条件分支（`B.LT`、`B.GE`）、零比较跳转（`CBZ`/`CBNZ`）和条件选择指令（`CSEL`）。但在逆向大量存量 Android `armeabi-v7a` `.so` 库和嵌入式 32 位 ARM 固件时，`ADDLT`/`MOVNE`/`STREQB` 这类条件执行指令依然随处可见！

### 2. 标签的本质（`Labels`，03:29）

在源码里，我们写了 `_start:`、`loop:`、`end_loop:` 三个标签。很多初学者会误以为标签像变量一样占内存，其实**标签完全不占用任何字节的机器码空间**！

标签只是写给汇编器（Assembler）看的**地址书签**：
1. 汇编器扫描代码段，发现每条 ARM 指令固定占 4 字节，于是记下：`_start = 0x00000000`、`loop = 0x00000008`、`end_loop = 0x0000001C`。
2. 当汇编器编码 `BGE end_loop`（位于 `0x0000000C`）和 `B loop`（位于 `0x00000018`）时，它并不是把绝对地址硬编码进去，而是计算一个**PC 相对偏移量（PC-Relative Offset）**写入指令的低 24 位立即数中。
3. **ARM 硬件历史小细节（面试与逆向高频考点）**：由于早期 ARM 三级流水线（取指-译码-执行）的架构约定，当 CPU 正在执行地址 `A` 处的 ARM 指令时，`PC` 寄存器读出的值实际上是 **`A + 8`**！
   - 例如位于 `0x0000000C` 的 `BGE end_loop`（目标 `0x0000001C`）：其相对偏移 `offset = 0x1C - (0x0C + 8) = +8` 字节（即向前跳 `+2` 条指令）。
   - 位于 `0x00000018` 的 `B loop`（目标 `0x00000008`）：其相对偏移 `offset = 0x08 - (0x18 + 8) = -24` 字节（即向回跳 `-6` 条指令）。
   - 好消息是：写汇编时你完全不需要手工算 `+8`，只要写清标签名，汇编器会自动处理一切；而在反汇编工具（CPULator、Ghidra、objdump）里，工具也会帮你把相对偏移还原成易读的目标地址！

### 3. 无条件分支如何闭合循环（`Unconditional Branching`，05:01）

在我们的标准 `while` 循环中，`B loop` 是灵魂所在：
- 它不检查 `CPSR` 的任何标志位，无条件将 `PC` 拉回 `loop` 的地址（`0x00000008`）。
- 试想一下：如果删掉末尾的 `B loop`，整段程序瞬间就退化成了一个只判断一次的 `if (i < 3) { sum += i; i++; }`！
- 反过来，如果保留了 `B loop`，却不小心忘写了 `ADD R0, R0, #1`，那么 `R0` 永远停留在 `0`，每次跳回 `loop` 后 `CMP R0, #3` 永远小于 3，`BGE end_loop` 永远不成立，CPU 就会陷入**死循环（Infinite Loop）**，直到被强制暂停。

> [!WARNING]
> **常见坑点与避坑指南（编写与逆向 ARM 循环的 3 个高频雷区）**
>
> 1. **差一错误（Off-by-One）：混淆 `BGE` 与 `BGT`、`BLE` 与 `BLT`**
>    - C 代码写 `while (i < 3)`，条件取反后是 `i >= 3` → 必须用 **`BGE`**！若误写成 `BGT`（`i > 3`），那么 `i = 3` 时仍会多跑一轮循环，结果从 `3` 错变成 `6`！
>    - C 代码写 `while (i <= 3)`，条件取反后是 `i > 3` → 必须用 **`BGT`**。
> 2. **有符号与无符号后缀混用**
>    - 如果你在遍历一个内存地址指针或长度（无符号 32 位整数），地址超过 `0x80000000`（如 Linux 用户态栈地址 `0xBEFFF000`）时，最高位是 `1`。若误用有符号比较 `BLT`/`BGE`，CPU 会把 `0xBEFFF000` 当成**负数**看待，导致循环条件彻底失灵！比较地址与 `size_t` 长度时，务必使用无符号后缀 `BLO`/`BHS`/`BLS`/`BHI`。
> 3. **误加 `S` 后缀意外冲刷 `CPSR` 标志位**
>    - 在 ARMv7 中，普通 `ADD R0, R0, #1` 不会改变 `CPSR`，但带 `S` 的 `ADDS R0, R0, #1` 会更新 `N/Z/C/V`。如果在 `CMP` 之后、条件跳转之前不小心插入了带 `S` 后缀的指令，原先 `CMP` 留下的标志就会被覆盖，分支逻辑将完全跑偏！

---

## 四、CPULator 单步跟踪实战：逐周期观察寄存器、PC 与 CPSR（`Stepping through`，06:08）

### 1. CPULator 复现操作步骤

1. 浏览器打开免费在线 ARM 模拟器 **[CPULator ARMv7](https://cpulator.01xz.net/?sys=arm)**（默认即可选择 `ARMv7` / `ARMv7 Generic` 或 `ARMv7 DE1-SoC`）。
2. 在左侧 `Editor` 代码框中，将本文“第二节·标准入口判定型”的完整汇编代码完整粘贴进去（如果使用裸机 `ARMv7 DE1-SoC`，可将末尾两行 `MOV R7, #1` 与 `SWI 0` 保留，执行到 `SWI 0` 会停在异常向量或触发中断提示；也可替换为 `halt: B halt` 实现安全原地停机）。
3. 点击上方菜单栏的 **`Compile and Load (F5)`**。编译成功后，界面会自动切换到 **`Disassembly`（反汇编视图）**。
4. 保持目光盯住左侧的 **Registers 面板**（`r0`、`r1`、`pc` 以及 **`cpsr`** 栏的 `N Z C V` 四个字母指示灯），连续点击 **`Step Into (F2)`** 逐条单步执行！

### 2. 代码段内存布局（固定 4 字节定长指令）

ARMv7 模式下每条指令严格占 4 字节，我们的程序在内存中呈现出极其整齐的等距排布：

```text
内存地址        指令长度    汇编指令             说明与标签定位
───────────────────────────────────────────────────────────────────────
0x00000000     [4 Bytes]   MOV R0, #0           <-- _start 入口 (i = 0)
0x00000004     [4 Bytes]   MOV R1, #0           (sum = 0)
0x00000008     [4 Bytes]   CMP R0, #3           <-- loop 标签 (循环头)
0x0000000C     [4 Bytes]   BGE end_loop         (若 R0 >= 3, 跳到 0x0000001C)
0x00000010     [4 Bytes]   ADD R1, R1, R0       (sum += i)
0x00000014     [4 Bytes]   ADD R0, R0, #1       (i++)
0x00000018     [4 Bytes]   B   loop             (回边: 强制将 PC 拉回 0x00000008)
0x0000001C     [4 Bytes]   MOV R7, #1           <-- end_loop 标签 (循环出口)
0x00000020     [4 Bytes]   SWI 0                (系统调用/停机)
```

### 3. 完整 20 步单步状态追踪表

以下是本程序从启动到跳出循环共 20 步的精确状态演进（所有十六进制结果与 `N Z C V` 标志位均按 ARMv7 补码减法规则严格校验）：

| Step | 当前 `PC` | 执行指令 | 执行后 `R0` (`i`) | 执行后 `R1` (`sum`) | `CPSR` (`N Z C V`) | 下一条 `PC` | 本步关键观察 |
| :---: | :---: | :--- | :---: | :---: | :---: | :---: | :--- |
| 1 | `0x00` | `MOV R0, #0` | `0` | `0` | `0 0 0 0` | `0x04` | 初始化 `i = 0` |
| 2 | `0x04` | `MOV R1, #0` | `0` | `0` | `0 0 0 0` | `0x08` | 初始化 `sum = 0` |
| 3 | `0x08` | `CMP R0, #3` | `0` | `0` | **`1 0 0 0`** | `0x0C` | `0 - 3 = -3 (0xFFFFFFFD)`：`N=1`（负），`C=0`（有借位） |
| 4 | `0x0C` | `BGE end_loop` | `0` | `0` | `1 0 0 0` | `0x10` | `N != V` (`1 != 0`)，不跳转，**第 1 轮进入循环体** |
| 5 | `0x10` | `ADD R1, R1, R0` | `0` | `0` | `1 0 0 0` | `0x14` | `sum = 0 + 0 = 0`（注意 `ADD` 不改 `CPSR`） |
| 6 | `0x14` | `ADD R0, R0, #1` | **`1`** | `0` | `1 0 0 0` | `0x18` | `i` 递增为 `1` |
| 7 | `0x18` | `B loop` | `1` | `0` | `1 0 0 0` | **`0x08`** | **回边跳转！** `PC` 回到 `0x08` |
| 8 | `0x08` | `CMP R0, #3` | `1` | `0` | **`1 0 0 0`** | `0x0C` | `1 - 3 = -2 (0xFFFFFFFE)`：`N=1, Z=0, C=0, V=0` |
| 9 | `0x0C` | `BGE end_loop` | `1` | `0` | `1 0 0 0` | `0x10` | `N != V`，不跳转，**第 2 轮进入循环体** |
| 10 | `0x10` | `ADD R1, R1, R0` | `1` | **`1`** | `1 0 0 0` | `0x14` | `sum = 0 + 1 = 1` |
| 11 | `0x14` | `ADD R0, R0, #1` | **`2`** | `1` | `1 0 0 0` | `0x18` | `i` 递增为 `2` |
| 12 | `0x18` | `B loop` | `2` | `1` | `1 0 0 0` | **`0x08`** | **回边跳转！** `PC` 回到 `0x08` |
| 13 | `0x08` | `CMP R0, #3` | `2` | `1` | **`1 0 0 0`** | `0x0C` | `2 - 3 = -1 (0xFFFFFFFF)`：`N=1, Z=0, C=0, V=0` |
| 14 | `0x0C` | `BGE end_loop` | `2` | `1` | `1 0 0 0` | `0x10` | `N != V`，不跳转，**第 3 轮进入循环体** |
| 15 | `0x10` | `ADD R1, R1, R0` | `2` | **`3`** | `1 0 0 0` | `0x14` | `sum = 1 + 2 = 3` |
| 16 | `0x14` | `ADD R0, R0, #1` | **`3`** | `3` | `1 0 0 0` | `0x18` | `i` 递增为 `3` |
| 17 | `0x18` | `B loop` | `3` | `3` | `1 0 0 0` | **`0x08`** | **回边跳转！** `PC` 回到 `0x08` |
| 18 | `0x08` | `CMP R0, #3` | `3` | `3` | **`0 1 1 0`** | `0x0C` | `3 - 3 = 0`：**`N=0, Z=1, C=1`（无借位！）, `V=0`** |
| 19 | `0x0C` | `BGE end_loop` | `3` | `3` | `0 1 1 0` | **`0x1C`** | **`N == V` (`0 == 0`) 成立！跳出循环直达 `0x1C`** |
| 20 | `0x1C` | `MOV R7, #1` | `3` | **`3`** | `0 1 1 0` | `0x20` | 循环正式结束，最终结果 `R1 = 3` 准确无误 |

请特别留意 **Step 18** 中 `CPSR` 的变化：`CMP R0, #3` 在 `R0 = 3` 时让 **`Z` 变为 `1`、同时 `C` 也变为 `1`**！在 CPULator 左侧寄存器栏中，你会亲眼看到大写字母 `ZC` 亮起，这就是前面强调的“ARM 减法无借位时 `C=1`”的现场铁证。

### 4. 跨架构迁移：ARMv7 vs AArch64 vs x86-64（Intel 语法）对照

你正在同时攻克 x86-64 主线与 ARM 选修，把同一段 `while` 循环并排放在一起看，可以瞬间打通三大架构的任督二脉：

| 逻辑步骤 | ARMv7（32 位，本课） | AArch64（ARM64，64 位） | x86-64（Intel 语法） |
| :--- | :--- | :--- | :--- |
| 初始化 | `MOV R0, #0` / `MOV R1, #0` | `MOV W0, #0` / `MOV W1, #0` | `xor eax, eax` / `xor edx, edx` |
| 比较条件 | `CMP R0, #3` | `CMP W0, #3` | `cmp eax, 3` |
| 退出跳转 | `BGE end_loop` | `B.GE end_loop` | `jge end_loop` |
| 累加与步进 | `ADD R1, R1, R0` / `ADD R0, R0, #1` | `ADD W1, W1, W0` / `ADD W0, W0, #1` | `add edx, eax` / `inc eax` |
| 回边跳回 | `B loop` | `B loop` | `jmp loop` |

你看，除了寄存器名字（`R0` / `W0` / `eax`）、操作数个数（ARM 经典三操作数 `ADD Rd, Rn, Rm` vs x86 二操作数 `add dst, src`）和跳转助记符首字母（ARM 用 `B`，x86 用 `J`），底层的控制流思想 **100% 相通**！

> [!TIP]
> **逆向视角衔接：在 Android `.so` 与 IoT 固件中秒杀 XOR 字符串解密循环**
> 实战逆向（例如分析 Android 恶意 App 的 `libcheck.so` 或嵌入式摄像头的登录校验程序）时，你遇到最多的 `while` 循环不是简单累加，而是**逐字节解密/校验循环**！以后在 Ghidra 里看到 **`CMP` + `BGE/BHS` + `LDRB` + `EOR` + `STRB` + `ADD ..., #1` + `B 回边`** 这套组合拳，甚至不用等反编译器出伪代码，你 3 秒就能断言：“这是一个单字节 XOR 解密循环！”

下面是该模式在 Android `armeabi-v7a` `.so` 中最典型的反汇编原型（含逐行注释，便于与本课 `while` 循环结构对照）：

```armasm
@ Android armeabi-v7a 常见 XOR 解密循环反汇编原型
@ 约定：R0 = 密文缓冲区指针 buf, R1 = 缓冲区长度 len
    MOV  R2, #0                 @ 索引 i = 0
decrypt_loop:
    CMP  R2, R1                 @ 检查 i 与 len
    BGE  decrypt_done           @ 若 i >= len，解密结束
    LDRB R3, [R0, R2]           @ 按字节加载密文：R3 = buf[i]（Load/Store 架构特征）
    EOR  R3, R3, #0x5A          @ 与密钥 0x5A 做异或运算（ARM 中异或叫 EOR，不是 XOR！）
    STRB R3, [R0, R2]           @ 写回明文：buf[i] = R3
    ADD  R2, R2, #1             @ i++
    B    decrypt_loop           @ 回边跳回继续解密下一个字节
decrypt_done:
```

---

## 五、本课核心复盘（`Recap`，07:49）

本课核心知识可以浓缩为一句口诀：**“先初始化，标签打头，比较取反跳出口，循环体里改变量，无条件 `B` 回循环头。”**

1. **`while` 循环的 4 个核心构件**：初始化（`MOV`）→ 条件判定（`CMP` + 取反后的条件分支 `B<cond>`）→ 循环体与变量更新（`ADD`/`SUB` 等）→ 回边（`B loop`）。
2. **ARMv7 的独特视角**：固定 32 位定长指令（`PC` 每次 `+4`）；`CMP` 不改寄存器只更新 `CPSR (N/Z/C/V)`；几乎所有 ARM 指令都能附带条件执行后缀（如 `ADDLT`）。
3. **逆向读图技巧**：在反汇编中抓回边（指向低地址的 `B` 或条件回跳），找齐“初值、步进、边界”三要素，即可秒还原 C 语言循环逻辑。

---

## 课后动手小练习

### 练习 1：把“正向递增”改为“倒计时循环”，并巧用 `SUBS` 省掉 `CMP`

将下面的 C 语言倒计时循环改写为完整的 CPULator ARMv7 汇编代码：

```c
int count = 5;
int total = 0;
while (count > 0) {
    total += count;   // 最终 total 应为 5 + 4 + 3 + 2 + 1 = 15 (0x0F)
    count--;
}
```

**进阶思考**：能否利用带 `S` 后缀的 `SUBS R0, R0, #1` 直接更新 `CPSR` 的 `Z`（零）标志，写出一版在循环内部**完全不需要 `CMP` 指令**的极简倒计时循环？

<details><summary>点击查看参考答案与解析</summary>

**方案 A：标准入口判定版（带 `CMP`，完全忠实于 `while` 语义，即使初值 `count = 0` 也安全）**

```armasm
.global _start
.text

_start:
    MOV R0, #5              @ count = 5
    MOV R1, #0              @ total = 0

loop:
    CMP R0, #0              @ 比较 count 与 0
    BLE end_loop            @ 条件取反：while (count > 0) -> 若 count <= 0 则跳出
    ADD R1, R1, R0          @ total += count
    SUB R0, R0, #1          @ count--
    B   loop                @ 无条件跳回循环头

end_loop:
    MOV R7, #1              @ 此时 R0 = 0, R1 = 15 (0x0F)
    SWI 0
```

**方案 B：编译器最爱的 `SUBS + BNE` 极简倒计时版（逆向实战高频出现！）**

```armasm
.global _start
.text

_start:
    MOV R0, #5              @ count = 5（已知 > 0）
    MOV R1, #0              @ total = 0
    CMP R0, #0              @ 入口防御检查（防止 count 初始为 0 或负数）
    BLE end_loop

loop_fast:
    ADD  R1, R1, R0         @ total += count
    SUBS R0, R0, #1         @ count-- 且加上 S 后缀刷新 CPSR 标志位！
    BNE  loop_fast          @ 只要刚减完的结果不等于 0 (Z == 0)，直接跳回循环！

end_loop:
    MOV R7, #1              @ 此时 R0 = 0, R1 = 15 (0x0F)
    SWI 0
```

**解析要点**：ARM 编译器遇到固定次数的计数循环时，非常喜欢把递增循环改写成“递减到 0”的倒计时循环，因为 `SUBS` 一条指令同时干了“步进减 1”和“与 0 比较”两件事，既省下了一条 `CMP` 指令，又省下了一条无条件 `B` 指令！

</details>

---

### 练习 2：结合 Load/Store，用 `while` 循环求数组元素之和

已知数据段 `.data` 中存放了一个包含 4 个 32 位整数的数组 `arr: .word 10, 20, 30, 40`。请编写一段 ARMv7 汇编 `while` 循环，依次从内存中读取每个元素并累加到 `R2` 中（最终 `R2 = 100 = 0x64`）。提示：每个 `.word` 占 4 字节，可以使用后变址寻址 `LDR R3, [R0], #4`（先取值，再让指针 `R0` 自动加 4）或索引寻址 `LDR R3, [R0, R1, LSL #2]`。

<details><summary>点击查看参考答案与解析</summary>

```armasm
.global _start

.data
arr:
    .word 10, 20, 30, 40    @ 4 个 32 位整数，共占 16 字节

.text
_start:
    LDR R0, =arr            @ R0 = 数组首地址指针 (&arr[0])
    MOV R1, #0              @ R1 = 循环下标 i = 0
    MOV R2, #0              @ R2 = 累加和 sum = 0

sum_loop:
    CMP R1, #4              @ 检查 i 与数组长度 4
    BGE sum_done            @ 若 i >= 4，跳出循环

    LDR R3, [R0], #4        @ 后变址加载：R3 = *R0，然后自动执行 R0 = R0 + 4（指向下一个 word）
    ADD R2, R2, R3          @ sum += R3
    ADD R1, R1, #1          @ i++
    B   sum_loop            @ 跳回循环头

sum_done:
    MOV R7, #1              @ 结束时 R1 = 4, R2 = 100 (0x64)
    SWI 0
```

**解析要点**：
1. 这是 ARM RISC **Load/Store 架构**最经典的数组遍历模式：必须先用 `LDR` 把内存数据搬进寄存器 `R3`，才能用 `ADD` 参与算术运算。
2. `LDR R3, [R0], #4` 中的后变址自动递增（Post-indexed Addressing）是 ARM 汇编在逆向中极高频的指令模式，相当于 C 语言里的 `val = *ptr++;`！
3. 你也可以把 `LDR R3, [R0], #4` 换成 `LDR R3, [R0, R1, LSL #2]`（移位索引寻址：`R0 + (i << 2)` 即 `arr[i]`），效果完全等价。

</details>

---

### 练习 3：逆向读图排错题 —— 还原 C 源码并找出隐藏的 Bug

假设你在反汇编一个嵌入式设备固件时，截取到了下面这段无符号名的 ARMv7 代码片段（假设调用前 `R0 = 1`，`R1 = 1`）：

```armasm
0x00001000:  CMP R0, #4
0x00001004:  BGT 0x00001014
0x00001008:  LSL R1, R1, #1
0x0000100C:  ADD R0, R0, #1
0x00001010:  B   0x00001000
0x00001014:  MOV R0, R1
```

请回答以下三个问题：
1. 这段代码等价的 C 语言 `while` 循环是什么？
2. 执行到 `0x00001014` 之后，`R0` 的最终数值是多少（十进制与十六进制）？
3. 如果开发者的原意是计算 `2^3 = 8`（即只循环 3 次：`i = 1, 2, 3`），那么这里犯了什么经典错误？应修改哪一条指令？

<details><summary>点击查看参考答案与解析</summary>

1. **还原等价 C 语言源码**：
   - `0x00001000` 和 `0x00001004` 的跳出条件是 `R0 > 4`（`BGT`），对其取反可得循环条件为 `while (i <= 4)`。
   - `LSL R1, R1, #1` 是逻辑左移 1 位，等价于乘以 2（`res = res << 1;` 或 `res *= 2;`）。
   - 因此等价 C 代码为：

     ```c
     int i = 1;
     int res = 1;
     while (i <= 4) {
         res = res * 2;
         i++;
     }
     return res;
     ```

2. **追踪最终结果**：
   - 初始：`R0 = 1, R1 = 1`
   - 第 1 轮（`R0 = 1 <= 4`）：`R1 = 2`，`R0 = 2`
   - 第 2 轮（`R0 = 2 <= 4`）：`R1 = 4`，`R0 = 3`
   - 第 3 轮（`R0 = 3 <= 4`）：`R1 = 8`，`R0 = 4`
   - 第 4 轮（`R0 = 4 <= 4`）：`R1 = 16`，`R0 = 5`
   - 第 5 次检查：`CMP 5, #4` → `5 > 4` 成立，`BGT` 跳转至 `0x00001014`，执行 `MOV R0, R1`。
   - 因此最终 **`R0 = 16`（十六进制 `0x10`）**。

3. **经典 Bug 与修复方案**：
   - 开发者犯了经典的 **Off-by-One（差一错误）**：原意是 `while (i < 4)`（循环 3 次：`1, 2, 3`），条件取反应当是 `i >= 4`（`BGE`），却误写成了 `BGT`（`i > 4`），导致 `i = 4` 时多左移了一次！
   - **修复方法**：将 `0x00001004` 处的 `BGT 0x00001014` 修改为 **`BGE 0x00001014`**。

</details>

<!-- NEXT_STEP_NAV_START -->
---

> ⬅️ 上一课：[无条件与条件分支跳转（ARM Assembly: Lesson 8 (Branchi…](./08-arm-assembly-lesson-8-branching.md) ｜ 📖 [本课目录](./README.md) ｜ ➡️ 下一课：[函数调用、调用约定与寄存器现场保护](./10-arm-assembly-lesson-10-function-calls.md)
