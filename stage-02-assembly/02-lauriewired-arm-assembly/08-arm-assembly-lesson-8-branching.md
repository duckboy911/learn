# 第 8 课：无条件与条件分支跳转（ARM Assembly: Lesson 8 (Branching)）

> 📍 **当前位置**：[首页](../../README.md) › [🧭 通关向导](../../LEARNING-PATH.md) › [阶段 2](../README.md) › [2.2 ARM 汇编入门（移动端/嵌入式选修）](./README.md) › 第 8 / 11 课

> | 项目 | 内容 |
> | :--- | :--- |
> | **所属阶段** | [阶段 2：汇编入门（x86-64 主线 & ARM 选修）](../README.md) |
> | **所属课程** | [2.2 ARM 汇编选修 — LaurieWired Practical ARM Assembly](./README.md)（第 8 / 11 课） |
> | **原视频 / 课程直达链接** | [ARM Assembly: Lesson 8 (Branching) — YouTube](https://www.youtube.com/watch?v=VeDPnWA_GVI&list=PLn_It163He32Ujm-l_czgEBhbJjOUgFhg&index=8) |
> | **时长 / 章节范围** | `13:49`（涵盖 ARM `B` 指令手册解读、无条件跳转、条件助记符扩展、`BEQ` 多分支实验、`BNE`、`BGT` 与条件标志判定） |
> | **前置知识** | 第 1 课（`MOV` 与标签 `_start`）、第 5 课（二进制补码与有符号数）、第 7 课（`CMP` 比较指令与 CPSR 的 `N, Z, C, V` 标志位） |
> | **资料溯源与严谨度标注** | 基于本集原视频元数据（标题、简介、时间戳大纲、ARM 官方 `B` 指令与条件执行参考手册链接及 CPUlator 实验环境）与对应核心逆向技术原理编写，原样本逐帧细节与偏移请对照原视频。文中的所有 ARMv7 汇编示例均可在 [CPUlator ARMv7 DE1-SoC 模拟器](https://cpulator.01xz.net/?sys=arm) 直接复现，所有 ARM32 分支机器码编码与小端序字节计算均经本地 Python 3 实测校验。 |

**本课涵盖的原视频精确时间戳章节列表**：
- `00:00` — `Intro`（引言：如何用分支指令打破顺序执行、控制程序走向）
- `00:48` — `ARM Reference Manual`（查阅 ARM 官方参考手册中 `B` 指令与条件后缀定义）
- `01:42` — `Unconditional Branches`（无条件跳转 `B label` 原理与 CPUlator 演示）
- `02:42` — `Mnemonic Extensions`（给指令附加助记符条件扩展：`EQ`、`NE`、`GT` 等）
- `04:02` — `Branch Equal Example`（`CMP` + `BEQ` 相等分支实战）
- `06:30` — `Branching to Condition 2`（多条件分流与避免代码意外向下穿透）
- `08:21` — `Branch Not Equal`（`BNE` 不相等分支实战与逆向常见模式）
- `10:04` — `Condition Flags`（回顾 `N, Z, C, V` 标志位如何驱动不同条件码）
- `11:52` — `Branch Greater Than`（`BGT` 有符号大于跳转与有符号/无符号区分）
- `13:00` — `Recap`（全课总结与过渡到第 9 课 `While Loops` 循环结构）

---

## 本节学习目标

完成本课学习与全部代码上机复现后，你应当能够独立做到以下 5 点：

1. **掌握无条件分支 `B` 与 PC 相对寻址底层机制**：理解分支如何修改程序计数器 `PC`（`R15`），搞懂标签（Label）在汇编阶段的偏移换算、ARM32 32 位机器码的高 4 位条件编码，以及 `B` / `BL` / `BX` 三者的职责边界。
2. **熟记全量 ARM 条件码（Mnemonic Extensions）及其标志位公式**：熟练区分相等判断（`EQ`/`NE`）、有符号大小判断（`GT`/`GE`/`LT`/`LE`）与无符号大小判断（`HI`/`HS`/`LO`/`LS`），并能与阶段 2.1 的 x86-64 条件跳转指令（`JE`/`JG`/`JA` 等）秒级互译。
3. **独立编写并调试多分支控制流且彻底杜绝“控制流穿透”**：能够在 CPUlator 中用 `CMP` 搭配 `BEQ`、`BNE`、`BGT`、`BHI` 与收尾 `B done` 实现完整的 `if / else if / else` 结构。
4. **看懂 Ghidra / IDA 中的控制流图（CFG）并还原 C 代码**：能够从反汇编的“条件取反 + 尾部无条件跳转汇合”形态中一眼认出 `if / else` 逻辑，识别由“有符号与无符号分支混用”引发的经典安全漏洞。
5. **理解 ARM32 二进制热补丁（Binary Patching）原理**：明白为什么在逆向破解 Android `.so` 或固件校验时，只需改动 `B<cond>` 机器码最高 4 位（如将 `BEQ` 的 `0x0A...` 改为 `BNE` 的 `0x1A...` 或 `B` 的 `0xEA...`）就能瞬间反转或绕过关键逻辑。

---

## 核心英文术语对照表

| 英文术语 | 中文含义 | 本课核心理解 |
| :--- | :--- | :--- |
| **Branch (`B`)** | 分支 / 跳转指令 | 对应 x86 的 `JMP`，通过改写程序计数器 `PC`（`R15`）将执行流转移到目标标签地址 |
| **Unconditional Branch** | 无条件分支 | 不检查任何 CPSR 标志位、每次执行必定跳转的指令（`B label`，等价于 `BAL label`） |
| **Conditional Branch** | 条件分支 | 在 `B` 后附加条件后缀（如 `BEQ`、`BNE`、`BGT`），仅当 CPSR 满足指定标志组合时才跳转 |
| **Mnemonic Extension** | 助记符条件扩展 | ARM 手册中对条件码后缀（`EQ`/`NE`/`GT`/`HI` 等）的称呼，位于 ARM32 指令编码的高 4 位 |
| **Label** | 标签 | 汇编源码中以冒号结尾的符号名（如 `equal:`、`done:`），代表其后第一条指令的内存地址 |
| **PC (Program Counter / `R15`)** | 程序计数器 | ARMv7 中的 15 号通用寄存器，保存 CPU 即将取指的地址；分支指令的本质就是修改 `PC` |
| **PC-Relative Addressing** | PC 相对寻址 | `B` 指令不在机器码里写死 32 位绝对地址，而是存储相对当前 `PC` 的有符号字偏移（±32 MB） |
| **Fall-Through** | 顺序穿透 / 落空 | 条件分支不成立（或分支末尾漏写 `B done`）时，CPU 自然继续执行紧挨在下一行的指令 |
| **Control Flow Graph (CFG)** | 控制流图 | 反汇编器（Ghidra / IDA）将函数按跳转拆分成的有向图，节点为基本块，边为真/假分支路径 |
| **Basic Block** | 基本块 | 只有一个入口和一个出口、内部不包含跳转目标或分支指令的连续直线指令序列 |
| **Conditional Execution** | 条件执行 | ARM32 标志性特性：不仅 `B`，几乎所有算术/传送指令也可带条件后缀（如 `ADDEQ`、`MOVGT`） |
| **Binary Patching** | 二进制补丁修改 | 在逆向工程中直接修改目标程序字节码（如将 `BEQ` 改成 `BNE` 或 `NOP`）以改变控制流走向 |

---

## 一、分支如何改写程序控制流？ARM `B` 指令与 PC 相对寻址

在第 1 课到第 7 课里，我们写出的所有汇编代码都是“一条道走到黑”的直线执行：在 ARM32 状态下，每条指令定长 **4 字节**，CPU 执行完地址 `0x00000000` 的指令后，硬件自动把程序计数器 **`PC`（即 `R15`）加 4**，接着去取 `0x00000004`、`0x00000008`……周而复始。

一旦引入 **分支指令（Branch，`B`）**，程序就获得了“跨步跳跃”与“分岔抉择”的能力——`if / else`、`switch`、`while`、`for` 乃至函数调用，全部建立在分支之上！

### 1.1 ARM 参考手册中的 `B` 指令与分支家族三兄弟

查阅 ARMv7 Architecture Reference Manual，`B` 指令的标准语法极为简洁：

```armasm
B{<c>}{<q>} <label>     @ 若满足条件 <c>（不写则默认为 AL 总是满足），则跳转到 <label>
```

在进一步实验前，先花 30 秒分清 ARM 分支家族的“三兄弟”，避免与后续第 10 课混淆：

| 指令 | 全称 | 是否保存返回地址到 `LR` (`R14`)？ | 是否可切换 ARM/Thumb 状态？ | 核心用途 |
| :--- | :--- | :---: | :---: | :--- |
| **`B <label>`** | **Branch**（本课主角） | **否**（一去不回） | 否 | 函数内部的 `if / else`、循环（第 9 课）、尾调用 |
| `BL <label>` | Branch with Link | **是**（`LR = 下条指令地址`） | 否 | 调用子函数（第 10 课核心） |
| `BX <Rm>` | Branch and Exchange | 否 | **是**（按 `Rm[0]` 设置 `CPSR.T`） | 函数返回（`BX LR`）或通过函数指针间接跳转 |

### 1.2 解剖 ARM32 `B<cond>` 的 32 位机器码编码

为什么汇编里写的是人类可读的标签 `B skip`，而 CPU 真正执行的却是一串 32 位二进制机器码？下面这张精确对齐的位结构图直接揭示了 **ARM32 分支指令编码的秘密**：

```text
位编号: 31  30  29  28 | 27  26  25  24 | 23 ........................................... 0
       +---+---+---+---+---+---+---+---+--------------------------------------------------+
机器码:|    cond[3:0]  | 1 | 0 | 1 | 0 |                   imm24 (有符号 24 位字偏移)      |
       +---+---+---+---+---+---+---+---+--------------------------------------------------+
        \______ ______/ \______ ______/ \_______________________ ________________________/
               V               V                                V
          4 位条件码       固定为 0xA (1010)          目标地址 = (当前指令地址 + 8)
          0x0 = EQ        表示 B 指令本身               + SignExtend(imm24 << 2)
          0x1 = NE        (若为 0xB 则是 BL)         支持前后 ±32 MB 相对跳转范围！
          0xC = GT
          0xE = AL (无条件 B)
```

这里暗藏两个逆向工程师必须掌握的底层硬知识：
1. **PC 相对寻址（PC-Relative Addressing）**：机器码里存的不是绝对地址，而是**偏移量 `imm24`**（因为 ARM32 指令永远 4 字节对齐，偏移量低 2 位必为 `00`，省下来白赚 2 位，把 24 位扩成了 26 位即 ±32 MB 跳转跨度！），这也让代码天然支持**位置无关代码（PIC，如 Android `.so` 动态库）**。
2. **ARM 经典流水线 `+8` 偏移**：受早期 ARM 三级流水线（取指-译码-执行）历史设计约定，在 ARM32 状态下执行地址 `A` 处的指令时，读取 `PC` 看到的值始终是 **`A + 8`**（Thumb 状态下为 `A + 4`）。汇编器会自动替你扣除这 8 字节，因此手写汇编时只需写标签名即可，但在手工逆向解码或写 Shellcode / Patch 时必须算上这 `+8`！

### 1.3 实验 1（CPUlator）：无条件跳转 `B` 跳过死代码

把下面这段对应原视频 `01:42 Unconditional Branches` 的实验代码粘贴到 [CPUlator ARMv7](https://cpulator.01xz.net/?sys=arm) 中单步执行（`F5` 编译加载后反复按 `F2`）：

```armasm
.global _start

.text
_start:
    MOV R0, #1                  @ 步骤 1：R0 = 1
    MOV R1, #2                  @ 步骤 2：R1 = 2
    B   skip_block              @ 步骤 3：无条件跳转！CPU 直接改写 PC 指向 skip_block

    @ --- 以下两条指令在本次运行中永远不会被执行（Dead Code）---
    MOV R0, #99                 @ 被跳过！R0 不会变成 99
    ADD R2, R0, R1              @ 被跳过！R2 保持 0

skip_block:
    MOV R3, #0xAA               @ 步骤 4：PC 直接落在这里，R3 = 0x000000AA

done:
    B   done                    @ 原地自跳，安全停机（模拟裸机固件末尾）
```

**预期单步调试观察结果**：
- 执行完 `B skip_block` 的瞬间，观察左侧 Registers 面板中的 **`pc`（`r15`）**：它没有按 `+4` 顺序落到 `MOV R0, #99`，而是直接跳过了 8 字节落在 `skip_block` 的 `MOV R3, #0xAA` 上！
- 最终寄存器定格为：`R0 = 0x00000001`、`R1 = 0x00000002`、`R2 = 0x00000000`、`R3 = 0x000000AA`。

---

## 二、助记符扩展（Mnemonic Extensions）：全量 15 种 ARM 条件码深度解析

光有无条件跳转 `B` 还不够，我们真正需要的是**根据第 7 课 `CMP` 点亮的 `CPSR` 标志位，有选择地跳转**。在 ARM 语法里，只需把 2 个字母的**条件助记符扩展（Mnemonic Extension）**直接粘在 `B` 后面即可（例如 `B` + `EQ` -> `BEQ`）。

### 2.1 ARMv7 全量条件码速查与 x86-64 对照罗塞塔石碑

ARM32 指令高 4 位 `cond[3:0]` 共定义了 15 种标准条件码（`0b0000` 至 `0b1110`，`0b1111` 保留给特殊无条件扩展指令）。**请将下表设为案头常备速查表**：

| 编码 `cond` | ARM 后缀 | 搭配 `B` | 英文含义（在 `CMP Rn, Op2` 后） | 精确 CPSR 标志判定条件 | 适用类型 | 等价 x86-64 跳转 |
| :---: | :---: | :---: | :--- | :--- | :---: | :---: |
| `0000` (`0x0`) | **`EQ`** | `BEQ` | Equal（等于 `==`） | `Z == 1` | 通用 | `JE` / `JZ` |
| `0001` (`0x1`) | **`NE`** | `BNE` | Not Equal（不等于 `!=`） | `Z == 0` | 通用 | `JNE` / `JNZ` |
| `0010` (`0x2`) | **`CS` / `HS`** | `BCS` / `BHS` | Carry Set / Unsigned Higher or Same（无符号 `>=`） | `C == 1` | **无符号** | `JAE` / `JNB` |
| `0011` (`0x3`) | **`CC` / `LO`** | `BCC` / `BLO` | Carry Clear / Unsigned Lower（无符号 `<`） | `C == 0` | **无符号** | `JB` / `JNAE` |
| `0100` (`0x4`) | **`MI`** | `BMI` | Minus / Negative（结果为负 `< 0`） | `N == 1` | 标志位 | `JS` |
| `0101` (`0x5`) | **`PL`** | `BPL` | Plus / Positive or Zero（结果非负 `>= 0`） | `N == 0` | 标志位 | `JNS` |
| `0110` (`0x6`) | **`VS`** | `BVS` | Overflow Set（发生有符号溢出） | `V == 1` | 标志位 | `JO` |
| `0111` (`0x7`) | **`VC`** | `BVC` | Overflow Clear（未发生有符号溢出） | `V == 0` | 标志位 | `JNO` |
| `1000` (`0x8`) | **`HI`** | `BHI` | Unsigned Higher（无符号 `>`） | `C == 1 && Z == 0` | **无符号** | `JA` / `JNBE` |
| `1001` (`0x9`) | **`LS`** | `BLS` | Unsigned Lower or Same（无符号 `<=`） | `C == 0 \|\| Z == 1` | **无符号** | `JBE` / `JNA` |
| `1010` (`0xA`) | **`GE`** | `BGE` | Signed Greater Than or Equal（有符号 `>=`） | `N == V` | **有符号** | `JGE` / `JNL` |
| `1011` (`0xB`) | **`LT`** | `BLT` | Signed Less Than（有符号 `<`） | `N != V` | **有符号** | `JL` / `JNGE` |
| `1100` (`0xC`) | **`GT`** | `BGT` | Signed Greater Than（有符号 `>`） | `Z == 0 && N == V` | **有符号** | `JG` / `JNLE` |
| `1101` (`0xD`) | **`LE`** | `BLE` | Signed Less Than or Equal（有符号 `<=`） | `Z == 1 \|\| N != V` | **有符号** | `JLE` / `JNG` |
| `1110` (`0xE`) | **`AL`** | `B` (`BAL`) | Always（无条件总是执行，后缀通常省略） | 任意状态 | 无条件 | `JMP` |

**一秒记住有符号 vs 无符号后缀的绝妙口诀**（与 x86-64 的 `Greater/Less` vs `Above/Below` 异曲同工）：
- 看到 **G / L（Greater / Less：`GT`, `GE`, `LT`, `LE`）** -> 一定是 **有符号整数（`int`）** 比较，底层看 `N`、`V`、`Z`；
- 看到 **H / L（Higher / Lower：`HI`, `HS`, `LO`, `LS`）** -> 一定是 **无符号整数（`unsigned int` / 指针 / `size_t`）** 比较，底层看 `C`、`Z`！

### 2.2 为什么 `BGT` 看 `Z == 0 && N == V`，而 `BHI` 看 `C == 1 && Z == 0`？

把第 7 课的硬核结论无缝串联起来，这两条公式立刻变得天经地义：
1. **无符号大于 `BHI`（Higher）**：在第 7 课我们证明了 ARM 减法中 **`C = 1` 表示无借位（`Rn >= Op2`）**。只要再加上“两数不相等”（`Z == 0`），就严格等价于无符号 **`Rn > Op2`**！因此 `BHI` 条件就是 `C == 1 && Z == 0`。
2. **有符号大于 `BGT`（Greater Than）**：在第 7 课我们证明了无论是否溢出，**`N == V` 永远严格等价于有符号 `Rn >= Op2`**（没溢出时 `V=0, N=0`；正向溢成负数时 `V=1, N=1`）。再加上 `Z == 0` 排除相等，就严格等价于有符号 **`Rn > Op2`**！因此 `BGT` 条件就是 `Z == 0 && N == V`。

### 2.3 ARM32 独门绝技：不跳转也能做 `if` 的条件执行（Conditional Execution）

前面看到 ARM32 **几乎每条指令的高 4 位都是 `cond[3:0]`**！这造就了 ARM32 极具辨识度的 RISC 绝活——**把条件扩展直接贴在 `MOV`、`ADD`、`SUB` 甚至 `LDR` 后面**，省去分支跳转带来的 CPU 流水线清空开销：

```armasm
@ 用 C 代码表示：if (r0 == r1) { r2 = 1; } else { r2 = 0; }
CMP   R0, R1            @ 比较 R0 与 R1，更新 CPSR
MOVEQ R2, #1            @ 仅当 Z == 1 (EQ) 时执行 R2 = 1；否则当成一条 NOP 掠过
MOVNE R2, #0            @ 仅当 Z == 0 (NE) 时执行 R2 = 0；否则掠过
```

在反汇编 Android `armeabi-v7a` 的 `.so`（若是 Thumb-2 模式则会配合 `ITE EQ` 块指令，即 If-Then-Else 指令）时，你会经常遇到这种**零跳转指令却实现了完整 `if / else`** 的紧凑代码！

---

## 三、CPUlator 实战演练：从 `BEQ`、`BNE` 到 `BGT` 的完整控制流实验

紧扣原视频 `04:02`–`11:52` 的递进节奏，我们在 CPUlator 上依次完成 3 个层层深入的完整实验。

### 3.1 实验 2：`BEQ` 多路分流与防穿透（对应 `04:02` & `06:30`）

下面这段代码演示一个经典的“两数相等走分支 1，不相等走分支 2（或默认分支），最后全部汇合到 `done`”结构。你可以亲自修改开头 `MOV R0, #5` 的数值（比如改成 `#5` 或 `#3`）在 CPUlator 中重新编译单步测试两条路径：

```armasm
.global _start

.text
_start:
    MOV R0, #5                  @ 测试用例 A：设为 #5（相等）；测试用例 B：改为 #3（不等）
    MOV R1, #5                  @ 基准值 R1 = 5
    CMP R0, R1                  @ 计算 R0 - R1 并刷新 CPSR

    BEQ branch_equal            @ 若 Z == 1 (R0 == R1)，跳转到 branch_equal
    B   branch_not_equal        @ 否则无条件跳转到 branch_not_equal（Condition 2）

branch_equal:
    MOV R2, #1                  @ 相等分支：把标志结果 R2 置为 1
    B   done                    @ 【极其关键！】必须跳过 branch_not_equal，防止向下穿透！

branch_not_equal:
    MOV R2, #2                  @ 不相等分支（Condition 2）：把结果 R2 置为 2
    B   done                    @ 跳转到统一出口

done:
    MOV R7, #0xFF               @ 汇合点：无论走哪条路，最终都会执行这一行
halt:
    B   halt                    @ 安全停机
```

**两条路径单步追踪结果对照**：
- **当 `R0 = 5, R1 = 5`**：`CMP` 置 `Z = 1, C = 1`（CPSR 高位 `0x6`） -> `BEQ` 命中，直接跳到 `branch_equal` -> 执行 `MOV R2, #1` -> 执行 `B done` 越过 `branch_not_equal` -> `MOV R7, #0xFF` -> 最终 **`R2 = 1, R7 = 0xFF`**。
- **当 `R0 = 3, R1 = 5`**：`CMP` 置 `N = 1, Z = 0, C = 0`（CPSR 高位 `0x8`） -> `BEQ` 不成立，落空（Fall-Through）到下一句 `B branch_not_equal` -> 跳到 `branch_not_equal` -> 执行 `MOV R2, #2` -> `B done` -> 最终 **`R2 = 2, R7 = 0xFF`**。

如果把上面 `branch_equal:` 末尾那句 `B done` 漏掉了，代码就会退化成下面这样：

```armasm
branch_equal:
    MOV R2, #1                  @ 本意是让 R2 = 1 就结束
    @ <-- 惨案：漏写了 B done！
branch_not_equal:
    MOV R2, #2                  @ CPU 根本不管标签分界线，顺着往下直接把 R2 覆盖成 2！
```

> [!WARNING]
> **避坑指南 1：警惕最常见的“控制流穿透（Fall-Through）”Bug**
> 请牢记：**汇编里的标签（Label）仅仅是地址路标，绝对不是高级语言的 `{ }` 代码块墙壁！** 只要你不在某个互斥分支末尾显式写上 `B done` 把控制流送往统一出口，CPU 就会沿着内存地址 `+4` 毫不留情地一头扎进紧挨在后面的另一个标签分支里。

### 3.2 实验 3：`BNE` 与编译器最爱的“条件取反”写法（对应 `08:21`）

在实验 2 里，我们用了 `BEQ` 加一条 `B` 一共两条跳转指令。但在实际 C 编译器（GCC / Clang）眼里，写单分支 `if (r0 == r1) { r2 = 100; }` 时，**编译器几乎从不用 `BEQ`，而是反过来用 `BNE` 跳过 `if` 主体！**

```armasm
.global _start

.text
_start:
    MOV R0, #7                  @ 尝试改 #7（不等）或 #10（相等）观察区别
    MOV R1, #10
    MOV R2, #0                  @ 默认值 R2 = 0

    @ 等价 C 代码：if (R0 == R1) { R2 = 100; }
    CMP R0, R1                  @ 比较 R0 与 R1
    BNE skip_if_body            @ 条件取反！只要 R0 != R1 (Z == 0)，立刻跳过 if 主体！

    @ --- if (R0 == R1) 主体开始 ---
    MOV R2, #100                @ 只有当 R0 == R1 时才会落空执行到这里
    @ --- if 主体结束 ---

skip_if_body:
    ADD R3, R2, #1              @ 后续公共代码：若 R0==10 则 R3=101；若 R0==7 则 R3=1

halt:
    B   halt
```

看见其中的精妙了吗？用 `BNE` 反转条件后，**整个 `if` 语句只用了 1 条跳转指令**，无需额外的无条件 `B` 来兜底！这正是你在 Ghidra / IDA 中读反汇编时最常见的基本模式。

### 3.3 实验 4：`BGT`（有符号大于）vs `BHI`（无符号大于）生死对决（对应 `11:52`）

本实验直接验证一个令无数新手栽跟头的经典场景：**面对完全相同的寄存器比特值 `R0 = 0xFFFFFFFF` 和 `R1 = 1`，执行同一条 `CMP R0, R1`，`BGT` 和 `BHI` 的选择截然相反！**

```armasm
.global _start

.text
_start:
    LDR R0, =0xFFFFFFFF         @ 有符号视角 = -1；无符号视角 = 4,294,967,295
    MOV R1, #1                  @ 两个视角下都是 1
    MOV R2, #0                  @ 记录 BGT 是否跳转（1=跳了，0=没跳）
    MOV R3, #0                  @ 记录 BHI 是否跳转（1=跳了，0=没跳）

    CMP R0, R1                  @ 0xFFFFFFFF - 1 = 0xFFFFFFFE
                                @ CPSR: N=1, Z=0, C=1, V=0 (高 4 位 = 0xA)

    @ --- 测试 1：有符号大于 BGT (要求 Z==0 && N==V) ---
    @ 当前 Z=0 (满足), 但 N=1 != V=0 (不满足!) -> 判定 -1 不大于 1 -> 不跳转！
    BGT signed_greater
    B   test_unsigned           @ BGT 未命中，继续去测试无符号 BHI

signed_greater:
    MOV R2, #1                  @ 这行不会被执行！

test_unsigned:
    @ 注意：前面的 B 指令不修改 CPSR，所以此时 N=1, Z=0, C=1, V=0 依然有效！
    @ --- 测试 2：无符号大于 BHI (要求 C==1 && Z==0) ---
    @ 当前 C=1 (满足), Z=0 (满足) -> 判定 4294967295 > 1 -> 命中跳转！
    BHI unsigned_higher
    B   halt

unsigned_higher:
    MOV R3, #1                  @ 这行成功执行！最终 R2 = 0, R3 = 1

halt:
    B   halt
```

在 CPUlator 中跑完后检查寄存器：**`R2 = 0`（`BGT` 未跳转），`R3 = 1`（`BHI` 成功跳转）**！这就是“数据本身没有类型，只有指令赋予它有符号或无符号的灵魂”的最佳写照。

> [!WARNING]
> **避坑指南 2：混淆有符号/无符号分支的真实漏洞危害 & 防止标志位被污染**
> 1. **有符号/无符号混用**：在固件或系统内核做数组下标或长度校验时，如果写成了 `CMP R0, #64; BGT error`（有符号大于），攻击者只需传入 `-1`（`0xFFFFFFFF`），就能因为 `-1 <= 64` 轻松绕过上限检查，随后在无符号内存拷贝中被解释为 `4 GB` 引发严重缓冲区溢出！
> 2. **分支前意外污染 CPSR**：虽然普通 `MOV` / `ADD` / `B` 不会破坏 CPSR，但若在 `CMP` 和 `B<cond>` 之间不小心插入了 `SUBS`、`ADDS`、`MOVS` 或函数调用 `BL`，原有比较标志将荡然无存。

---

## 四、逆向工程核心映射：C `if / else if / else`、CFG 控制流图与一字节 Patch 绕过

现在把我们学到的 `CMP`（第 7 课）和 `Branching`（第 8 课）放进真实的逆向工程场景中：假设我们在分析一个嵌入式锁或 Android CrackMe 的 PIN 码校验函数。

### 4.1 C 源码与 ARMv7 反汇编逐行对照

```c
// 教学等价示例：三分支 PIN 校验函数（C 语言）
int verify_pin(int input_pin) {
    if (input_pin == 1337) {        // 分支 1：命中正确密码
        return 1;                   // 返回 1：解锁成功
    } else if (input_pin > 1337) {  // 分支 2：猜大了（有符号比较）
        return 2;                   // 返回 2：提示过高
    } else {                        // 分支 3：猜小了
        return 0;                   // 返回 0：提示过低
    }
}
```

按 ARMv7 AAPCS 调用约定（第 10 课会详讲：第 1 个参数在 `R0`，返回值也通过 `R0` 返回，函数返回用 `BX LR`），编译器生成的典型 ARMv7 汇编如下：

```armasm
verify_pin:
    LDR R1, =1337               @ 因为 1337 (0x539) 无法作为 ARM32 合法立即数，先装入 R1
    CMP R0, R1                  @ 比较 input_pin (R0) 与 1337 (R1)，一次比较即可服务多次分支！
    BNE check_greater           @ 若 R0 != 1337，跳过“解锁成功”块去检查是否大于

    @ --- 基本块 2：input_pin == 1337 ---
    MOV R0, #1                  @ 返回值 = 1 (解锁成功)
    B   epilogue                @ 跳到函数统一出口，避免穿透

check_greater:
    @ 注意：上一条 BNE 没修改 CPSR，因此刚才 CMP R0, R1 的标志位依然新鲜可用！
    BLE pin_too_low             @ 条件取反！如果 R0 <= 1337，跳到 else 块

    @ --- 基本块 4：input_pin > 1337 ---
    MOV R0, #2                  @ 返回值 = 2 (猜大了)
    B   epilogue                @ 跳到函数统一出口

pin_too_low:
    @ --- 基本块 5：input_pin < 1337 ---
    MOV R0, #0                  @ 返回值 = 0 (猜小了)

epilogue:
    BX  LR                      @ 跳回调用者（LR 保存返回地址）
```

### 4.2 Ghidra / IDA 视角：控制流图（CFG）可视化

在 Ghidra 的 **Function Graph** 或 IDA Pro 按空格切换的 **Graph View** 中，上述汇编会自动渲染成下面这种极其规整的**控制流图（CFG）**：

```mermaid
flowchart TD
    BB1["基本块 1: verify_pin 入口 / LDR R1, =1337 / CMP R0, R1 / BNE check_greater"]
    BB2["基本块 2: 密码正确 / MOV R0, #1 / B epilogue"]
    BB3["基本块 3: check_greater / BLE pin_too_low"]
    BB4["基本块 4: 猜大了 / MOV R0, #2 / B epilogue"]
    BB5["基本块 5: pin_too_low / MOV R0, #0"]
    BB6["基本块 6: epilogue 汇合出口 / BX LR"]

    BB1 -->|"False (Z == 1, 相等)"| BB2
    BB1 -->|"True (Z == 0, 不等)"| BB3
    BB2 -->|"无条件 B"| BB6
    BB3 -->|"False (R0 > 1337)"| BB4
    BB3 -->|"True (R0 <= 1337)"| BB5
    BB4 -->|"无条件 B"| BB6
    BB5 -->|"顺序穿透 Fall-Through"| BB6
```

> [!TIP]
> **逆向视角衔接 1：在 Ghidra / IDA 中 3 秒识破 `if / else` 菱形骨架**
> 以后打开任意一个陌生二进制函数的 Graph View，只要看到“**顶部长条基本块末尾是 `CMP + B<cond>`，分出左右两条支路，左边支路末尾是一条无条件 `B` 直接汇合到最底部的出口基本块**”，你就瞬间知道这是 C 语言里的 `if / else`！而且，反汇编图里往往会出现“**一次 `CMP`，连续紧跟多个条件分支**”（比如上面先 `BNE` 再 `BLE`），因为跳转指令本身绝不修改 CPSR！

### 4.3 ARM32 二进制一字节 Patch（热补丁）实战原理

假设上面的 `verify_pin` 是某软件的授权校验函数，我们在分析时希望**无论用户输入什么错误密码都直接解锁**，该如何最小代价地 Patch 机器码？

回顾第一节的 ARM32 分支编码图：`[31:28] = cond` | `[27:24] = 0xA` | `[23:0] = imm24`。下面这段经过本地 Python 3 实测校验的编码脚本，演示了假设一条分支指令位于地址 `0x00000008`、跳转目标为 `0x00000018` 时，不同条件分支对应的精确 32 位机器码与小端序磁盘字节：

```python
#!/usr/bin/env python3
"""ARM32 B<cond> 分支指令机器码编码与 Patch 演示"""

COND_CODES = {
    "EQ": 0x0, "NE": 0x1, "CS": 0x2, "HS": 0x2,
    "CC": 0x3, "LO": 0x3, "MI": 0x4, "PL": 0x5,
    "VS": 0x6, "VC": 0x7, "HI": 0x8, "LS": 0x9,
    "GE": 0xA, "LT": 0xB, "GT": 0xC, "LE": 0xD,
    "AL": 0xE,
}


def encode_arm32_branch(cond: str, cur_addr: int, target_addr: int) -> int:
    # ARM32 流水线特性：执行当前指令时，PC 实际指向 cur_addr + 8
    offset = target_addr - (cur_addr + 8)
    assert offset % 4 == 0, "ARM32 分支目标地址必须 4 字节对齐"
    imm24 = (offset >> 2) & 0xFFFFFF
    opcode = 0xA  # 二进制 1010 表示 B 指令（BL 为 1011 即 0xB）
    return (COND_CODES[cond] << 28) | (opcode << 24) | imm24


for name, cond in [("BEQ", "EQ"), ("BNE", "NE"), ("BGT", "GT"), ("B (BAL)", "AL")]:
    word = encode_arm32_branch(cond, 0x00000008, 0x00000018)
    le_bytes = word.to_bytes(4, byteorder="little").hex(" ").upper()
    print(f"{name:<8} 0x00000018 (位于 0x00000008) -> 机器码: 0x{word:08X} | 小端序字节: {le_bytes}")
```

运行输出：

```text
BEQ      0x00000018 (位于 0x00000008) -> 机器码: 0x0A000002 | 小端序字节: 02 00 00 0A
BNE      0x00000018 (位于 0x00000008) -> 机器码: 0x1A000002 | 小端序字节: 02 00 00 1A
BGT      0x00000018 (位于 0x00000008) -> 机器码: 0xCA000002 | 小端序字节: 02 00 00 CA
B (BAL)  0x00000018 (位于 0x00000008) -> 机器码: 0xEA000002 | 小端序字节: 02 00 00 EA
```

> [!TIP]
> **逆向视角衔接 2：4 比特定胜负 —— ARM32 热补丁三大常用手法**
> 1. **反转条件**：把 `BEQ` 改成 `BNE`，只需把小端序第 4 个字节从 `0A` 改成 `1A`（仅仅改动了高 4 位条件半字节！）；
> 2. **强制跳转**：把任意条件跳转改成无条件 `B`，只需把第 4 个字节高半字节改成 `E`（`EA`）；
> 3. **彻底废除跳转（NOP 掉）**：把 4 字节整体替换为 ARMv6K+ 架构标准 `NOP` **`0xE320F000`**（小端序 `00 F0 20 E3`）或经典空操作 `MOV R0, R0` **`0xE1A00000`**（小端序 `00 00 A0 E1`），这样 `verify_pin` 中的 `BNE check_greater` 就彻底失效，无论输入什么密码都会穿透进 `MOV R0, #1` 解锁成功！

### 4.4 进阶视野：Thumb-2 与 AArch64（Android `arm64-v8a`）中的现代分支变体

当你将来逆向现代 64 位 Android App 的 `lib/arm64-v8a/*.so` 或 STM32/Cortex-M Thumb-2 固件时，除了本课的 `CMP + B<cond>`，还会高频遇到几条更紧凑的分支指令：

- **`CBZ Rn, label`**（Compare and Branch on Zero）：若 `Rn == 0` 直接跳转，**且完全不修改标志位**（等价于 `if (Rn == 0) goto label;`）；
- **`CBNZ Rn, label`**（Compare and Branch on Non-Zero）：若 `Rn != 0` 直接跳转，同样不修改标志位；
- **AArch64 条件分支写法**：在 64 位 ARM64 中，条件跳转在字母 `B` 后多了一个点号，写作 **`B.EQ`**、**`B.NE`**、**`B.GT`**、**`B.HI`**（同时 AArch64 取消了通用算术指令的任意条件后缀，改用专门的 `CSEL` 条件选择指令）。

> [!TIP]
> **逆向视角衔接 3：无缝迁移到现代 Android ARM64 逆向**
> 只要吃透本课的 15 种 ARM 条件码逻辑（尤其是 `GT/GE/LT/LE` 有符号与 `HI/HS/LO/LS` 无符号的分界），你在 Ghidra 中打开任意一份 64 位 `arm64-v8a` 的 `.so` 动态库看到 `CMP W0, #0; B.NE ...` 或 `CBNZ X0, ...` 时都能做到无缝秒读！下一步在第 9 课中，我们将把分支指向**前面的标签（向后跳转）**，亲手构造出 `while` 循环！

---

## 课后动手小练习

### 练习 1：手工将 C `if / else if / else` 翻译为 CPUlator ARMv7 汇编

将下面的 C 语言分段评分函数翻译为可在 **CPUlator ARMv7** 中运行的汇编代码（假设成绩存放在 `R0`，返回等级字符 ASCII 码存入 `R1`：`'A' = 65`、`'B' = 66`、`'F' = 70`），要求**杜绝任何控制流穿透 Bug**：

```c
// 假设 score 在 R0（有符号整数），结果 grade 写入 R1
if (score >= 90) {
    grade = 'A';    // 65
} else if (score >= 60) {
    grade = 'B';    // 66
} else {
    grade = 'F';    // 70
}
```

<details><summary>点击查看参考答案与解析</summary>

参考实现（利用“条件取反”写法，结构紧凑且完全对应编译器风格）：

```armasm
.global _start

.text
_start:
    MOV R0, #75                 @ 测试用例：分别尝试 #95 -> 65('A'), #75 -> 66('B'), #40 -> 70('F')

    CMP R0, #90                 @ 比较 score 与 90
    BLT check_pass              @ 若 score < 90 (有符号)，跳去检查是否 >= 60
    MOV R1, #65                 @ score >= 90 -> grade = 'A' (0x41)
    B   done                    @ 必须跳到出口，防止穿透进 check_pass！

check_pass:
    CMP R0, #60                 @ 比较 score 与 60
    BLT fail_grade              @ 若 score < 60 (有符号)，跳去执行 else 块
    MOV R1, #66                 @ 60 <= score < 90 -> grade = 'B' (0x42)
    B   done                    @ 跳到出口，防止穿透进 fail_grade！

fail_grade:
    MOV R1, #70                 @ score < 60 -> grade = 'F' (0x46)

done:
    B   done                    @ 停机观察 R1
```

**要点解析**：
- 因为 `score` 是有符号整数，所以 `>=` 的反面必须使用有符号小于 **`BLT`**（而非无符号 `BLO`），这样即使传入负分（如 `-10`），也能正确进入 `fail_grade` 返回 `'F'`；
- 前两个分支末尾都必须有 `B done` 防止顺序穿透。

</details>

---

### 练习 2：安全漏洞审计 —— 找出 ARM 汇编中的缓冲区上限绕过漏洞

某物联网路由器固件中有一段检查数据包长度 `len`（放在 `R0`，外部网络输入可控，32 位值）的 ARMv7 反汇编片段如下：

```armasm
check_packet_len:
    CMP R0, #64                 @ 检查包长度是否超过 64 字节缓冲区
    BGT packet_too_large        @ 如果超过 64 字节，报错拒绝
    BL  copy_to_64byte_buf      @ 否则调用拷贝函数（内部把 R0 当作无符号 size_t）
    B   end_check

packet_too_large:
    MOV R0, #-1                 @ 返回错误码 -1
end_check:
    BX  LR
```

请回答：
1. 攻击者发送一个 `R0 = 0xFFFFFFF0`（有符号 `-16`，无符号 `4,294,967,280`）的恶意包，能绕过 `BGT packet_too_large` 吗？请用 `N, Z, C, V` 标志位精确推导！
2. 只需改动**一条指令**即可彻底堵住该漏洞，应怎么改？

<details><summary>点击查看参考答案与解析</summary>

1. **可以轻松绕过！精确标志位推演如下**：
   - 执行 `CMP 0xFFFFFFF0, #64`（即 `0xFFFFFFF0 - 0x00000040`）：
     - `0xFFFFFFF0 + (~0x00000040 = 0xFFFFFFBF) + 1 = 0x1_FFFFFFB0`。
     - 结果 `0xFFFFFFB0` 非零且最高位为 `1`，第 32 位产生进位（无借位），负数减正数仍为负数未溢出：
     - **`N = 1, Z = 0, C = 1, V = 0`**。
   - 紧接着执行 **`BGT packet_too_large`**：`BGT` 检查有符号条件 `Z == 0 && N == V`。由于 `N (1) != V (0)`，条件为 **False**！CPU 认为 `-16 <= 64`，直接放行去执行 `BL copy_to_64byte_buf`，造成约 4 GB 的灾难性栈/堆缓冲区溢出！

2. **修复方案**：
   - 将有符号大于 **`BGT packet_too_large`** 修改为无符号大于 **`BHI packet_too_large`**！
   - 当 `R0 = 0xFFFFFFF0` 时，`BHI` 检查无符号条件 `C == 1 && Z == 0` -> `1 && 1` 为 **True**，立刻精准拦截跳入 `packet_too_large`！

</details>

---

### 练习 3：ARM32 机器码手工 Patch 实战

你在十六进制编辑器中打开一个 ARM32（小端序）ELF 二进制文件，在虚拟地址 `0x00000008` 处看到一条关键分支指令 `BEQ 0x00000018`，其 32 位机器码为 **`0x0A000002`**，磁盘上对应的 4 个小端序字节为 **`02 00 00 0A`**。

请分别写出把它 Patch 成以下三种指令后的 **32 位十六进制机器码** 与 **4 字节小端序磁盘序列**：
1. 反转为 `BNE 0x00000018`
2. 改为无条件跳转 `B 0x00000018`
3. 改为不跳转的架构空指令 `NOP`（ARMv6K+ 编码 `0xE320F000`）

<details><summary>点击查看参考答案与解析</summary>

ARM32 `B<cond>` 指令中，低 28 位（操作码 `0xA` + 偏移 `imm24 = 0x000002`）保持不变，只需修改高 4 位 `cond[3:0]`（在小端序中位于**第 4 个字节的高半字节**）：

1. **反转为 `BNE 0x00000018`**（`NE` 对应 `cond = 0001 = 0x1`）：
   - 32 位机器码：**`0x1A000002`**
   - 小端序字节：**`02 00 00 1A`**

2. **改为无条件 `B 0x00000018`**（`AL` 对应 `cond = 1110 = 0xE`）：
   - 32 位机器码：**`0xEA000002`**
   - 小端序字节：**`02 00 00 EA`**

3. **改为 `NOP` 彻底消除跳转**：
   - 32 位机器码：**`0xE320F000`**（或经典 `MOV R0, R0` 的 `0xE1A00000`）
   - 小端序字节：**`00 F0 20 E3`**（对应 `MOV R0, R0` 则是 `00 00 A0 E1`）

</details>

<!-- NEXT_STEP_NAV_START -->
---

> ⬅️ 上一课：[比较指令与状态标志位（ARM Assembly: Lesson 7 (CMP)）](./07-arm-assembly-lesson-7-cmp.md) ｜ 📖 [本课目录](./README.md) ｜ ➡️ 下一课：[While 循环的汇编实现](./09-arm-assembly-lesson-9-while-loops.md)
