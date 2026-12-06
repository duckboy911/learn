# 新指令解析：MOV、ADD、SUB 与函数调用 CALL、RET（New Instructions: Add/Sub/Call/Ret/Mov）

> 📍 **当前位置**：[首页](../../README.md) › [🧭 通关向导](../../LEARNING-PATH.md) › [阶段 2](../README.md) › [2.1 x86-64 汇编主课（OST2 Arch1001）](./README.md) › 第 8 / 69 课

> | 项目 | 内容 |
> | :--- | :--- |
> | **所属阶段** | [阶段 2：汇编入门（x86-64 主线 & ARM 选修）](../README.md) |
> | **所属课程** | [2.1 x86-64 汇编主课 — OST2 Architecture 1001](./README.md)（第 8 / 69 课） |
> | **原视频 / 课程直达链接** | [YouTube 原视频（OpenSecurityTraining2）](https://www.youtube.com/watch?v=ZoK_-b-njRU&list=PLUFkSN0XLZ-m9B0DhHjkXd8foIMuZO1Gd&index=8) ｜ [OST2 官方免费课程平台](https://ost2.fyi/Arch1001) |
> | **时长 / 章节范围** | 7:44（第 8 / 69 课，紧接第 7 课《Push & Pop》，直通第 9 课单步代码演练） |
> | **前置知识** | 第 3 课通用寄存器及位宽别名（`RAX/EAX/AX/AL`）、第 6 课栈模型、第 7 课 `PUSH` 与 `POP` 入栈出栈机制 |
> | **资料溯源与严谨度标注** | 基于本集原视频元数据与对应核心逆向技术原理编写，原样本逐帧细节与偏移请对照原视频；文中的 C 语言对照源码、Intel/AT&T 反汇编清单与 GDB 调试输出均基于本地 Linux x86-64（GCC + objdump + GDB）实测复现，并补充 Windows x64（MSVC）调用约定与栈帧布局对比 |

---

## 本节学习目标

学完本课后，你将能够做到：

1. **熟练读懂 `MOV` 指令的 Intel 语法（`dest, src`）与内存解引用方括号 `[...]`**，清晰辨别它与 AT&T 语法的方向差异，牢记“禁止内存到内存直接 `mov`”以及 **32 位写寄存器自动零扩展高 32 位** 的 x86-64 核心硬件铁律。
2. **全面掌握 `ADD` 与 `SUB` 的双重职责**：既能分析算术运算对 `RFLAGS` 标志位（`ZF`/`SF`/`CF`/`OF`）的精确影响，又能一眼识别它们作用于 `RSP` 时的**栈帧开辟（`sub rsp, N`）与释放（`add rsp, N`）**语义。
3. **彻底解开 Windows x64 常见指令 `sub rsp, 0x28` 的来历**，并对比 **Windows x64（MSVC）** 与 **System V AMD64（Linux GCC）** 在传参寄存器、Shadow Space 与 Red Zone 上的关键区别。
4. **从栈与 `RIP` 的硬件视角理解 `CALL` 与 `RET` 的本质**：明确 `CALL = PUSH 下一条指令地址 + JMP 目标函数`，`RET = POP 栈顶地址到 RIP`。
5. **亲手通过本地 GCC + objdump + GDB 复现完整的两函数调用程序**，为下一课（第 9 课《Single Stepping Through the Code in Slides》）的逐行单步追踪打通全部指令障碍。

---

## 核心英文术语对照表

| 英文术语 | 中文含义 | 本课核心理解 |
| :--- | :--- | :--- |
| **`MOV` (Move / Copy)** | 数据传送（复制）指令 | 将源操作数的值**复制**到目标操作数（`dest = src`），源操作数内容保持不变 |
| **Zero-Extension (32-to-64)** | 32 位写入自动零扩展 | 在 x86-64 中，任何写入 32 位寄存器（如 `EAX`）的指令都会自动把高 32 位清零；写 16/8 位则保留高位 |
| **Memory Dereference (`[...]`)** | 内存解引用 | Intel 语法中 `[rbx]` 表示“去 `RBX` 存放的地址处读写内存”，等价于 C 语言中的 `*ptr` |
| **`ADD` / `SUB`** | 加法 / 减法指令 | 执行 `dest = dest ± src`，会同步更新 `RFLAGS` 状态标志位；作用于 `RSP` 时用于分配/回收栈空间 |
| **`RFLAGS` (`ZF`/`SF`/`CF`/`OF`)** | 标志寄存器与四大状态位 | 记录算术结果是否为零（`ZF`）、为负（`SF`）、无符号进借位（`CF`）、有符号溢出（`OF`） |
| **`RIP` (Instruction Pointer)** | 指令指针寄存器 | 始终指向 CPU **下一条即将执行**的指令地址；无法用 `mov rip, ...` 直接改写 |
| **`CALL` (Call Procedure)** | 函数调用指令 | 原子化完成两步：把返回地址（`CALL` 紧后一条指令地址）压栈，然后把 `RIP` 改为目标函数地址 |
| **`RET` (Return from Procedure)** | 函数返回指令 | 原子化从栈顶弹出 8 字节并直接写入 `RIP`（`RIP = [RSP]; RSP += 8`），回到调用点继续执行 |
| **Return Address** | 返回地址 | `CALL` 压入栈中的调用者下一条指令地址，是程序正常返回与栈溢出劫持（ROP）的焦点 |
| **Caller / Callee** | 调用者 / 被调用者 | 发起 `call` 的函数是 Caller（如 `main`），被跳入执行的函数是 Callee（如 `calc_value`） |
| **Shadow Space (Home Space)** | 影子空间（Windows x64） | Windows x64 ABI 规定调用者在 `call` 前必须在栈上为 `RCX/RDX/R8/R9` 预留 32 字节（`0x20`）空间 |
| **Red Zone** | 红区（System V AMD64） | Linux/macOS x64 ABI 规定 `RSP` 下方 128 字节不会被信号覆盖，叶函数可直接借用而免去 `sub rsp` |

---

## 一、本课全景：凑齐读懂第一个完整 C 程序的 5 条核心指令

如果把前几课串起来看，OST2 Architecture 1001 的教学节奏极其精炼：
- 第 5 课：`NOP`（认识指令与 `RIP` 前进）；
- 第 7 课：`PUSH`、`POP`（掌握栈的硬件压栈与弹栈）；
- **第 8 课（本课）：`MOV`、`ADD`、`SUB`、`CALL`、`RET`**！

只要把这 5 条指令吃透，你就已经凑齐了**单步读懂第一个完整多函数 C 程序**所需的全部“乐高积木”。下面这张流程图展示了当 `main` 调用一个子函数 `calc_value` 时，这 5 条指令是如何协同驱动寄存器、栈与 `RIP` 的：

```mermaid
flowchart TD
    S1["1. 调用者 main: 用 MOV 准备参数 (Linux: RDI/RSI, Windows: RCX/RDX)"] --> S2["2. 执行 CALL calc_value: 硬件先压栈返回地址 (RSP -= 8, *(RSP) = next_RIP)"]
    S2 --> S3["3. CALL 跳转: 硬件改写 RIP 为 calc_value 入口地址"]
    S3 --> S4["4. 子函数 calc_value: 用 SUB RSP 分配栈帧 (Linux 叶函数可借用 Red Zone 省略)"]
    S4 --> S5["5. 核心计算: 用 ADD / SUB 执行加减运算并同步更新 RFLAGS (ZF/SF/CF/OF)"]
    S5 --> S6["6. 写入返回值: 用 MOV 将结果放入 EAX / RAX, 再用 ADD RSP 释放栈帧"]
    S6 --> S7["7. 执行 RET: 硬件从栈顶弹出返回地址写入 RIP (RIP = *(RSP), RSP += 8)"]
    S7 -.->|"无缝回到 main 中 CALL 紧后的下一条指令"| S8["8. 调用者 main: 从 EAX / RAX 取出返回值继续执行"]
```

接下来，我们把这 5 条指令按三大功能组逐一拆解到比特级别。

---

## 二、`MOV` 指令：数据复制、语法方向与 32 位清零铁律

### 1. 基本语义：名为“Move”，实为“Copy”

`MOV` 是所有 x86-64 程序中出现频率最高的指令。虽然助记符叫 Move（移动），但它在硬件上做的是**纯复制（Copy）**：

```nasm
mov dest, src    ; Intel 语法：dest ← src（把 src 的值复制给 dest，src 原值保持不变！）
```

### 2. Intel 语法 vs. AT&T 语法：操作数方向截然相反！

这是跨平台逆向最容易看反的地方，务必在一开始就刻入肌肉记忆：

| 操作意图（C 语义） | Intel 语法（OST2 / IDA / Ghidra / WinDbg） | AT&T 语法（GNU `objdump` / GDB 默认） |
| :--- | :--- | :--- |
| `rbp = rsp` | `mov rbp, rsp` | `mov %rsp, %rbp` |
| `edi = 0x30` | `mov edi, 0x30` | `mov $0x30, %edi` |
| `eax = *(int *)(rbp - 0x18)` | `mov eax, DWORD PTR [rbp-0x18]` | `mov -0x18(%rbp), %eax` |
| `*(int *)(rbp - 0x4) = eax` | `mov DWORD PTR [rbp-0x4], eax` | `mov %eax, -0x4(%rbp)` |

**快速分辨口诀**：看到寄存器带 `%`、常数带 `$` 就是 AT&T 语法（**左源右目，从左往右流**）；不带 `%` 和 `$` 且内存用方括号 `[...]` 就是 Intel 语法（**左目右源，和 C 语言的 `dest = src` 赋值方向完全一致**）！

### 3. 合法组合、内存解引用 `[...]` 与“禁止内存到内存”规则

在 Intel 语法中，方括号 `[...]` 的含义和 C 语言里的解引用运算符 `*` 几乎完全一致：
- `mov rax, rbx`：把 `RBX` 寄存器里的**数值本身**复制给 `RAX`（类似 C：`a = b;`）；
- `mov rax, qword ptr [rbx]`：把 `RBX` 当作内存地址，去该地址读出 **8 字节**数据送进 `RAX`（类似 C：`a = *(uint64_t *)b;`）；
- `mov dword ptr [rbp-0x4], eax`：把 `EAX` 里的 **4 字节**写入地址 `RBP - 0x4` 处的内存（类似 C：`*(int *)(rbp - 4) = a;`）。

x86-64 允许的 `MOV` 操作数组合如下表所示：

| 源 \ 目标 | 寄存器 (`reg`) | 内存 (`[mem]`) | 立即数 (`imm`) |
| :--- | :---: | :---: | :---: |
| **寄存器 (`reg`)** | ✅ `mov rax, rbx` | ✅ `mov [rdi], rax` | ❌ 不能给常数赋值 |
| **内存 (`[mem]`)** | ✅ `mov rax, [rdi]` | **❌ 严禁内存→内存！** | ❌ 不能给常数赋值 |
| **立即数 (`imm`)** | ✅ `mov eax, 0x30` | ✅ `mov dword ptr [rdi], 5` | ❌ 不能给常数赋值 |

**为什么不能 `mov [rax], [rbx]`？** x86 指令格式编码里只有一组内存寻址编码字段（ModR/M + SIB），单条 `MOV` 最多只允许出现**一个内存操作数**。想把一处内存复制到另一处内存，必须借道一个寄存器分两步完成：
```nasm
mov rcx, qword ptr [rbx]    ; 第 1 步：内存 → 寄存器
mov qword ptr [rax], rcx    ; 第 2 步：寄存器 → 内存
```

### 4. x86-64 寄存器别名与“32 位写清零高 32 位”铁律

这是 x86-64 区别于 32 位 x86 最重要的微架构规则之一。假设执行前 `RAX` 装满了非零数据 `0x1122334455667788`：

```text
63                              31              15      7       0
+-------------------------------+---------------+-------+-------+
|        高 32 位 (无独立名)     |   EAX 高 16位  |  AH   |  AL   |   ← RAX (64位)
+-------------------------------+---------------+-------+-------+
                                |<---------- EAX (32位) ------->|
                                                |<-- AX (16位)->|
初始值:   0x11223344                 0x5566        0x77    0x88
```

对比三条不同位宽的 `MOV` 对 `RAX` 完整 64 位造成的截然不同的结果：

```text
1) 执行 mov al, 0xFF        （8 位写）
   结果 RAX = 0x11223344_556677FF   ← 高 56 位原封不动保留！

2) 执行 mov ax, 0xBEEF      （16 位写）
   结果 RAX = 0x11223344_5566BEEF   ← 高 48 位原封不动保留！

3) 执行 mov eax, 0x00000030 （32 位写 —— 特殊黄金法则！）
   结果 RAX = 0x00000000_00000030   ← 高 32 位被硬件强制全部清零（Zero-Extended）！
```

**为什么要这样设计？** 为了消除现代超标量 CPU 流水线中的“部分寄存器写入伪依赖（Partial Register Stall）”，AMD 在设计 x86-64 时硬性规定：**任何向 32 位寄存器（`EAX`–`EDI`、`R8D`–`R15D`）写入结果的指令（包括 `mov`、`add`、`sub` 等），都会自动把对应 64 位寄存器的高 32 位清零！**

这也是为什么在后文实测的反汇编中，给 64 位寄存器赋小常数 `0x30` 时，编译器会生成 `mov edi, 0x30`（机器码 5 字节：`bf 30 00 00 00`）而不是 `mov rdi, 0x30`（需要额外的 REX.W 前缀，占 7 字节）——效果对 64 位 `RDI` 完全一样，但代码更短更快！

另外，**`MOV` 绝不会修改 `RFLAGS` 中的任何标志位**（`ZF`/`SF`/`CF`/`OF` 全都不变）。

---

## 三、`ADD` 与 `SUB` 指令：算术运算、标志位与栈帧开闭

### 1. 基本语法与算术行为

在 Intel 语法下：
- `add dest, src`：执行 `dest = dest + src`
- `sub dest, src`：执行 `dest = dest - src`

它们与 `MOV` 一样遵循“**最多一个内存操作数**”（不允许 `add [rax], [rbx]`）以及“**32 位目标寄存器结果自动清零高 32 位**”。

> [!WARNING]
> **AT&T 语法下的 `sub` 极易看反符号！**
> 在 Intel 语法中，`sub eax, 0xa` 表示 `eax = eax - 0xa`；而在 AT&T 语法中，同一条机器码被打印成 `sub $0xa, %eax`，含义**依然是 `eax = eax - 0xa`**（目标在右边，用右边减去左边），**绝对不是 `0xa - eax`**！阅读默认 Linux 反汇编时一定要先确认语法风格，否则整个算术逻辑的正负号会全部反掉。

### 2. 对 `RFLAGS` 四大核心状态标志位的精确影响

与 `NOP`、`PUSH`、`POP`、`MOV` 不同，**`ADD` 和 `SUB` 会真实改写 `RFLAGS` 状态标志位**（这正是后续课程实现 `if`/`else` 条件跳转的硬件基石！）。我们用 8 位寄存器 `AL`（无符号范围 `0~255`，有符号补码范围 `-128~+127`）举例，彻底看清四个标志位的精确触发条件：

| 指令与执行前值 | 运算结果 (`AL`) | `ZF` (零) | `SF` (符号) | `CF` (无符号进/借位) | `OF` (有符号溢出) | 硬件判定解析 |
| :--- | :---: | :---: | :---: | :---: | :---: | :--- |
| `AL=0x05`; `sub al, 0x05` | `0x00` (`0`) | **1** | 0 | 0 | 0 | 结果为 0，故 `ZF=1` |
| `AL=0xFF`; `add al, 0x01` | `0x00` (`0`) | **1** | 0 | **1** | 0 | 无符号 `255+1=256` 产生进位 (`CF=1`)；有符号 `-1+1=0` 未溢出 (`OF=0`) |
| `AL=0x7F`; `add al, 0x01` | `0x80` (`-128`) | 0 | **1** | 0 | **1** | 最高位变 1 (`SF=1`)；有符号 `+127+1` 溢出变负 (`OF=1`)；无符号 `127+1=128` 无进位 (`CF=0`) |
| `AL=0x03`; `sub al, 0x05` | `0xFE` (`-2`) | 0 | **1** | **1** | 0 | 无符号 `3-5` 需要借位 (`CF=1`)；有符号 `3-5=-2` 合法无溢出 (`OF=0`) |

一句话分清最容易混淆的 `CF` 与 `OF`：**CPU 并不知道你把寄存器当无符号数还是有符号数，它干脆同时算两套账——无符号超界就置位 `CF`，有符号正负翻转超界就置位 `OF`**，留给后面的条件跳转指令按需挑选！

### 3. `SUB` / `ADD` 操作 `RSP`：分配与释放栈帧（破解 Windows `sub rsp, 0x28` 之谜）

在阅读真实反汇编时，你看到 `sub` 和 `add` 出现最多的地方，甚至不是业务加减法，而是**函数开头和结尾对 `RSP` 的调整**：

```nasm
sub rsp, 0x28    ; 栈顶向低地址下移 40 字节 → 开辟 40 字节栈帧空间！
...
add rsp, 0x28    ; 栈顶向高地址回升 40 字节 → 释放 40 字节栈帧空间！
```

学习 OST2 Architecture 1001 时，几乎所有人在看到 Visual Studio（Windows x64 MSVC）编译出的最简 `main` 函数时都会产生一个经典疑问：
**“我的 `main` 函数里一个局部变量都没写，为什么编译器偏偏在开头生成 `sub rsp, 0x28`（40 字节）？”**

答案正好由 **Windows x64 调用约定（ABI）的两条硬性规定** 相加而成：
1. **32 字节（`0x20`）的 Shadow Space（又称 Home Space / 影子空间）**：Windows x64 规定前 4 个整数参数通过 `RCX`、`RDX`、`R8`、`R9` 传入，但调用者在执行 `call` 之前，**必须在栈上为被调用者额外预留 `4 × 8 = 32` 字节的“槽位”**（方便被调用者在调试或需要取参数地址时，把这 4 个寄存器落盘到栈里）。哪怕被调用函数只有 0 个参数，只要你在函数内发起了 `call`，就必须预留这 `0x20` 字节！
2. **8 字节（`0x08`）的 16 字节栈对齐补齐**：刚进入函数时，上一层的 `call` 刚压入了一个 8 字节返回地址，导致此时 `RSP % 16 == 8`。为了保证本函数发起下一次 `call` 之前 `RSP % 16 == 0`，必须再多减 `8` 字节（`0x08`）。
3. **合计：`0x20 + 0x08 = 0x28`（40 字节）！**

而换到 **Linux System V AMD64（GCC）** 平台，这两条规则画风截然不同：
- **没有 Shadow Space**（前 6 个整数参数走 `RDI`、`RSI`、`RDX`、`RCX`、`R8`、`R9`，不强制栈上预留 32 字节）；
- 具备 **128 字节 Red Zone（红区）**：如果一个函数内部不再调用其他函数（称为**叶函数 / Leaf Function**），它可以直接读写 `RSP - 1` 到 `RSP - 128` 之间的内存存放局部变量，**连 `sub rsp, N` 都可以省掉**！我们在第五节的实测反汇编中马上就能亲眼见到这一现象。

---

## 四、`CALL` 与 `RET` 指令：基于栈的控制流转移机制

在 x86-64 架构里，存放当前执行位置的指令指针寄存器 **`RIP`** 是受保护的——你**不能**写 `mov rip, 0x401136` 或 `pop rip` 来修改它。改变程序执行轨迹必须依靠专门的控制转移指令，而函数机制的核心就是成对出现的 **`CALL`** 与 **`RET`**。

### 1. `CALL` 指令：硬件级的“压栈返回地址 + 跳转”

当你执行 `call target` 时，CPU 在硬件层面把第 7 课的 `PUSH` 和跳转融合成一条原子指令：

```text
步骤 1：PUSH next_RIP
        ├─ RSP ← RSP - 8
        └─ QWORD PTR [RSP] ← (CALL 指令紧后下一条指令的地址)
步骤 2：RIP ← target （把指令指针修改为被调用函数的入口地址）
```

> **特别注意**：压入栈中的是 **`CALL` 下一条指令的地址**，而不是 `CALL` 自身的地址！否则函数 `ret` 回来之后岂不是又重新 `call` 了一遍、陷入无限死循环了吗？

在反汇编中你会见到两种常见 `CALL` 形态：
- **近相对调用（Near Relative Call，操作码 `E8 rel32`）**：最常见。机器码里并不直接写目标绝对地址，而是写一个 32 位有符号相对偏移量 `rel32`，目标地址 = `next_RIP + rel32`。比如后文实测中地址 `0x401173` 处的 5 字节指令 `e8 be ff ff ff`：
  - `next_RIP = 0x401173 + 5 = 0x401178`；
  - 小端序字节 `be ff ff ff` 还原为 32 位有符号整数 `0xFFFFFFBE = -0x42`；
  - `target = 0x401178 - 0x42 = 0x401136`（精确命中 `<calc_value>` 入口！）。
- **间接调用（Indirect Call，如 `call rax`、`call qword ptr [rip+...]`）**：目标地址动态存储在寄存器或内存中，广泛用于 C 语言函数指针、C++ 虚函数表（vtable）派发以及 Windows PE 文件的导入地址表（IAT）API 调用。

### 2. `RET` 指令：硬件级的“弹出栈顶到 `RIP`”

当子函数执行完毕、清理完自己的局部变量并恢复完所有保存过的寄存器后，栈顶 `[RSP]` 此刻理应正好指回当初 `CALL` 压进去的那 8 字节返回地址。此时执行 1 字节指令 **`ret`**（机器码 `0xC3`）：

```text
步骤 1：RIP ← QWORD PTR [RSP]    （从当前栈顶读出 8 字节返回地址，直接装入 RIP！）
步骤 2：RSP ← RSP + 8            （栈顶指针回升 8 字节，彻底恢复到 CALL 之前的位置）
```

*(补充：在 32 位 Windows `stdcall` 代码里偶尔会看到带立即数的 `ret 0x8`，它在弹出 `RIP` 后还会额外执行 `RSP += 8` 来替调用者清理栈参数；在 64 位程序中标准无参 `ret` 占绝对主导。)*

与 `PUSH`/`POP` 一样，**`CALL` 与 `RET` 均不修改 `RFLAGS` 标志位**。

### 3. ASCII 栈帧与寄存器微观图解：`CALL` 到 `RET` 的完整往返

我们直接采用第五节真实编译后的内存地址（`main` 中 `call` 位于 `0x401173`，下一条指令位于 `0x401178`，`calc_value` 入口位于 `0x401136`，`ret` 位于 `0x40115c`），看清每一步的物理状态：

```text
【阶段 A：刚要执行 0x401173: call 0x401136 <calc_value> 之前】
  RIP = 0x0000000000401173    RDI = 0x30 (参数a)    RSI = 0x20 (参数b)
  RSP = 0x00007FFFFFFFD130    (16 字节对齐，末尾为 0)

  高地址
  +--------------------+----------------------------------+
  | 0x7FFFFFFFD130     | main 栈帧顶部旧数据               | <-- RSP
  +--------------------+----------------------------------+
  | 0x7FFFFFFFD128     | (尚未使用的空闲槽位)              |
  +--------------------+----------------------------------+
  低地址

===========================================================================

【阶段 B：执行完 call 0x401136 瞬间（已落入 calc_value 入口）】
  RIP = 0x0000000000401136    (已跳转至 calc_value 第一条指令!)
  RSP = 0x00007FFFFFFFD128    (↓ 减 8，此时 RSP % 16 == 8)

  高地址
  +--------------------+----------------------------------+
  | 0x7FFFFFFFD130     | main 栈帧顶部旧数据               |
  +--------------------+----------------------------------+
  | 0x7FFFFFFFD128     | 0x0000000000401178 (返回地址!)   | <-- RSP
  +--------------------+----------------------------------+
  低地址

===========================================================================

【阶段 C：calc_value 完成计算并将 0x46 放入 RAX，执行完 0x40115c: ret 后】
  RIP = 0x0000000000401178    (从栈顶弹出并无缝回到 main 的下一条指令!)
  RSP = 0x00007FFFFFFFD130    (↑ 加 8，精确恢复到调用前高度!)
  RAX = 0x0000000000000046    (十进制 70，返回值安全带回 main!)

  高地址
  +--------------------+----------------------------------+
  | 0x7FFFFFFFD130     | main 栈帧顶部旧数据               | <-- RSP
  +--------------------+----------------------------------+
  | 0x7FFFFFFFD128     | 0x0000000000401178 (残留脏数据)  | (已出栈但未清零)
  +--------------------+----------------------------------+
  低地址
```

---

## 五、C 代码 → 双平台汇编对照与 GDB 全流程实测

现在我们把本课的 5 条核心指令（`MOV`/`ADD`/`SUB`/`CALL`/`RET`）连同第 7 课的 `PUSH`/`POP` 一起放进一个简洁的 C 程序里，亲手编译、反汇编并用 GDB 逐点验收。

### 1. 实验 C 源码（`core_insns_lab.c`）

```c
#include <stdio.h>

// 禁止内联，确保生成真实的 call / ret 与独立函数体
__attribute__((noinline))
int calc_value(int a, int b) {
    int sum = a + b;        // 对应 add 指令
    int result = sum - 10;  // 对应 sub 指令
    return result;          // 对应 mov eax, ... 与 ret
}

int main(void) {
    int x = calc_value(0x30, 0x20); // 48 + 32 - 10 = 70 (0x46)
    printf("result = 0x%x (%d)\n", x, x);
    return 0;
}
```

### 2. Linux x86-64（GCC `-O0`）编译与 Intel 语法反汇编实测

执行以下命令编译（`-O0` 关闭优化以清晰保留每条 C 语句与汇编的一一对应关系，`-no-pie` 让地址固定易读）：

```bash
gcc -O0 -no-pie -g core_insns_lab.c -o core_insns_lab
./core_insns_lab
objdump -d -M intel core_insns_lab | awk '/<calc_value>:/,/^$/'
objdump -d -M intel core_insns_lab | awk '/<main>:/,/^$/'
```

运行结果与真实反汇编（附逐行中文注释）：

```text
result = 0x46 (70)
```

```nasm
0000000000401136 <calc_value>:
  401136: f3 0f 1e fa           endbr64
  40113a: 55                    push   rbp                      ; 保存 main 的帧基址 RBP
  40113b: 48 89 e5              mov    rbp,rsp                  ; 建立 calc_value 的 RBP（叶函数借助 Red Zone，省略了 sub rsp!）
  40113e: 89 7d ec              mov    DWORD PTR [rbp-0x14],edi ; 把第 1 参数 a (EDI=0x30) 存入栈槽
  401141: 89 75 e8              mov    DWORD PTR [rbp-0x18],esi ; 把第 2 参数 b (ESI=0x20) 存入栈槽
  401144: 8b 55 ec              mov    edx,DWORD PTR [rbp-0x14] ; EDX = a (0x30)
  401147: 8b 45 e8              mov    eax,DWORD PTR [rbp-0x18] ; EAX = b (0x20)
  40114a: 01 d0                 add    eax,edx                  ; EAX = b + a = 0x50 (80)，同步更新 RFLAGS
  40114c: 89 45 f8              mov    DWORD PTR [rbp-0x8],eax  ; 局部变量 sum = 0x50
  40114f: 8b 45 f8              mov    eax,DWORD PTR [rbp-0x8]  ; EAX = sum (0x50)
  401152: 83 e8 0a              sub    eax,0xa                  ; EAX = 0x50 - 0xa = 0x46 (70)，同步更新 RFLAGS
  401155: 89 45 fc              mov    DWORD PTR [rbp-0x4],eax  ; 局部变量 result = 0x46
  401158: 8b 45 fc              mov    eax,DWORD PTR [rbp-0x4]  ; 按 ABI 约定，将返回值放入 EAX (自动零扩展高 32 位!)
  40115b: 5d                    pop    rbp                      ; 恢复 main 的 RBP
  40115c: c3                    ret                             ; 弹出栈顶 0x401178 到 RIP，返回 main

000000000040115d <main>:
  40115d: f3 0f 1e fa           endbr64
  401161: 55                    push   rbp
  401162: 48 89 e5              mov    rbp,rsp
  401165: 48 83 ec 10           sub    rsp,0x10                 ; 为局部变量 x 分配 16 字节栈空间并保持 16 字节对齐
  401169: be 20 00 00 00        mov    esi,0x20                 ; 第 2 参数 b = 0x20 放入 ESI (System V ABI)
  40116e: bf 30 00 00 00        mov    edi,0x30                 ; 第 1 参数 a = 0x30 放入 EDI (System V ABI)
  401173: e8 be ff ff ff        call   401136 <calc_value>      ; 压入返回地址 0x401178，并跳转到 0x401136
  401178: 89 45 fc              mov    DWORD PTR [rbp-0x4],eax  ; 接住返回值 EAX (0x46)，存入局部变量 x
  40117b: 8b 55 fc              mov    edx,DWORD PTR [rbp-0x4]  ; 准备 printf 第 3 参数 x (%d)
  40117e: 8b 45 fc              mov    eax,DWORD PTR [rbp-0x4]
  401181: 89 c6                 mov    esi,eax                  ; 准备 printf 第 2 参数 x (0x%x)
  401183: 48 8d 05 7a 0e 00 00  lea    rax,[rip+0xe7a]          ; 取得格式字符串 "result = 0x%x (%d)\n" 的地址
  40118a: 48 89 c7              mov    rdi,rax                  ; 准备 printf 第 1 参数（格式串指针）
  40118d: b8 00 00 00 00        mov    eax,0x0                  ; System V 变参函数约定：AL=0 表示未使用 XMM 浮点寄存器
  401192: e8 a9 fe ff ff        call   401040 <printf@plt>      ; 调用库函数 printf
  401197: b8 00 00 00 00        mov    eax,0x0                  ; main 返回值 0
  40119c: c9                    leave                           ; 等价于 mov rsp, rbp; pop rbp（清理 main 栈帧）
  40119d: c3                    ret
```

### 3. 对照视角：同一份 C 代码在 Windows x64（MSVC）下的典型形态

为了让你无缝衔接 OST2 Arch1001 原视频里的 Visual Studio 演示画面，下面对照写出同等逻辑遵循 **Windows x64 ABI（MSVC `/Od` 未优化）** 时的典型汇编形态（教学示意对比，具体栈偏移随 MSVC 版本与安全检查开关微调）：

```nasm
; 【Windows x64 MSVC 教学对比：注意与上面 Linux GCC 的 3 处关键差异】
; 1) 前 2 个整数参数改用 ECX、EDX（而非 Linux 的 EDI、ESI）
; 2) 无 Red Zone：即使 calc_value 是叶函数，也必须显式 sub rsp 分配局部变量空间
; 3) main 调用子函数前必须预留 0x20 字节 Shadow Space + 对齐空间（常见 sub rsp, 0x28 或 0x38）

calc_value:
    mov    DWORD PTR [rsp+0x10], edx   ; 利用调用者预留的 Shadow Space 保存第 2 参数 b (EDX)
    mov    DWORD PTR [rsp+0x08], ecx   ; 利用调用者预留的 Shadow Space 保存第 1 参数 a (ECX)
    sub    rsp, 0x18                   ; 显式开辟局部变量 sum 与 result 的栈空间（无 Red Zone！）
    mov    eax, DWORD PTR [rsp+0x20]   ; 读取参数 a
    mov    ecx, DWORD PTR [rsp+0x28]   ; 读取参数 b
    add    eax, ecx                    ; sum = a + b
    mov    DWORD PTR [rsp+0x00], eax
    mov    eax, DWORD PTR [rsp+0x00]
    sub    eax, 0x0a                   ; result = sum - 10
    mov    DWORD PTR [rsp+0x04], eax
    mov    eax, DWORD PTR [rsp+0x04]   ; 返回值依然走 EAX（两大平台完全一致！）
    add    rsp, 0x18                   ; 回收局部变量栈空间
    ret

main_call_snippet:
    sub    rsp, 0x38                   ; 0x20(Shadow Space) + 局部变量与 16 字节对齐空间
    mov    edx, 0x20                   ; 第 2 参数 b → EDX
    mov    ecx, 0x30                   ; 第 1 参数 a → ECX
    call   calc_value                  ; 压入返回地址并跳转
    mov    DWORD PTR [rsp+0x20], eax   ; 接收返回值
    ...
    add    rsp, 0x38                   ; 释放栈帧
    ret
```

你看，两大平台的指令语义（`mov`/`add`/`sub`/`call`/`ret` 与 `EAX` 返回值）**100% 相同**，唯一区别仅在于“参数放哪个寄存器”和“谁来腾栈空间”！

### 4. GDB 实时单步实测：亲眼验证 `CALL` 压栈、`SUB` 改标志位与 `RET` 弹栈

运行以下 GDB 批处理脚本，逐个检查关键节点：

```bash
gdb -batch \
  -ex "set disassembly-flavor intel" \
  -ex "break *0x401173" -ex "run" \
  -ex "info registers rip rsp rdi rsi" \
  -ex "si" -ex "info registers rip rsp" -ex "x/2gx \$rsp" \
  -ex "break *0x401152" -ex "continue" \
  -ex "info registers eax eflags" \
  -ex "si" -ex "info registers eax eflags" \
  -ex "break *0x40115c" -ex "continue" \
  -ex "info registers rip rsp rax" -ex "x/gx \$rsp" \
  -ex "si" -ex "info registers rip rsp rax" \
  ./core_insns_lab
```

真实 GDB 输出（已加关键注释）：

```text
=== 1. 执行 CALL calc_value 之前 (main 内 0x401173) ===
rip            0x401173            <main+22>
rsp            0x7fffffffd130      # 16 字节对齐
rdi            0x30                # 参数 a = 48
rsi            0x20                # 参数 b = 32

=== 2. 单步执行 CALL 后 (si 落入 calc_value 入口) ===
rip            0x401136            <calc_value>
rsp            0x7fffffffd128      # RSP 自动减 8 (d130 -> d128)
0x7fffffffd128: 0x0000000000401178   0x00007fffffffd220
                ^^^^^^^^^^^^^^^^^^
                铁证！CALL 自动把下一条指令地址 0x401178 压到了栈顶！

=== 3. 执行 sub eax, 0xa 之前 (0x401152) ===
eax            0x50                # 80 (0x30 + 0x20)
eflags         0x206               [ PF IF ]

=== 4. 执行 sub eax, 0xa 之后 (si) ===
eax            0x46                # 70 (0x50 - 0xa)
eflags         0x212               [ AF IF ]  # 铁证！SUB 真实修改了标志寄存器！

=== 5. 执行 RET 之前 (calc_value 末尾 0x40115c) ===
rip            0x40115c            <calc_value+38>
rsp            0x7fffffffd128      # 栈已完全平衡，重新指回返回地址
rax            0x46                # 70
0x7fffffffd128: 0x0000000000401178 # 栈顶正是当初压入的返回地址

=== 6. 单步执行 RET 之后 (si) ===
rip            0x401178            <main+27>  # 精确回到 main 中 CALL 紧后的指令！
rsp            0x7fffffffd130      # RSP 自动加 8，彻底恢复调用前状态！
rax            0x46                # 返回值 70 成功带回 main！
```

---

## 六、逆向实战视角与常见避坑指南

> [!TIP]
> **逆向视角衔接 1——栈溢出与 ROP（面向返回编程）的底层漏洞根源**：
> `RET` 指令在硬件上极其“盲目且天真”——它从不校验 `[RSP]` 里到底是不是合法的返回地址，而是**无条件把栈顶 8 字节弹进 `RIP` 并立即执行**！如果函数内部发生局部数组越界写（Buffer Overflow），攻击者就能覆盖掉栈上保存的返回地址；一旦函数走到末尾执行 `ret`，CPU 就会乖乖跳到攻击者指定的 Shellcode 或一系列以 `ret` 结尾的代码片段（Gadgets，即 **ROP 链**）中执行，彻底劫持程序控制流！

---

> [!TIP]
> **逆向视角衔接 2——静态分析读反汇编的两大速读技巧**：
> 1. **盯紧 `call` 之后的 `EAX` / `RAX`**：在 Ghidra、IDA Pro 或裸汇编中，绝大多数函数调用刚返回时，返回值就躺在 `EAX`/`RAX` 里。看到 `call check_password` 紧跟 `mov dword ptr [rbp-4], eax` 或 `test eax, eax`，立刻就能顺藤摸瓜锁定验证结果的分叉点。
> 2. **用 `call $+5; pop rax` 识破位置无关 Shellcode**：既然无法直接 `mov rax, rip`，早期和现代的 Shellcode / 恶意代码经常故意 `call` 到紧挨着的下一条指令（偏移为 0，即 `call` 自己正下方 `e8 00 00 00 00`），让 `CALL` 把当前 `RIP` 压上栈，然后立刻用 `pop rax` 把自己的运行时绝对地址捞出来！逆向中看到“有 `call` 却不配 `ret`、紧跟 `pop reg`”，十有八九是在**动态获取当前代码地址（GetPC 技巧）**。

---

> [!WARNING]
> **本课最容易栽跟头的 4 个实战坑点**：
> 1. **32 位写与 16/8 位写的“高比特幽灵”**：假设 `RAX = 0xFFFFFFFFFFFFFFFF`。执行 `mov eax, 1` 后 `RAX` 干净利落地变成 `0x0000000000000001`；但如果你只执行了 `mov ax, 1` 或 `mov al, 1`，`RAX` 依然带着高位的 `0xFFFFFFFFFFFF0001`！后续若把 `RAX` 当作 64 位指针或 64 位整数参与运算，就会引发隐蔽的逻辑错误甚至崩溃。
> 2. **把 `CALL` 后的易失寄存器当成“安全保险箱”**：`RAX`、`RCX`、`RDX`、`R8`–`R11`（以及 Linux 下的 `RDI`/`RSI`）都是**调用者保存（易失）寄存器**。只要执行了一条 `call`，这些寄存器里原来的值大概率会被子函数覆盖（尤其 `RAX` 必然被返回值覆盖），读汇编时绝不能假设它们跨 `call` 后仍保持原值。
> 3. **试图写内存到内存的 `mov` / `add` / `sub`**：`mov [rdi], [rsi]` 或 `add [rbp-4], [rbp-8]` 都是非法指令，必须通过中间寄存器中转。
> 4. **混淆 `sub rsp, N` 与 `add rsp, N` 的语义**：再次强调——栈向低地址生长，因此 **`sub rsp, 0x28` 是“申请/增大”栈空间，而 `add rsp, 0x28` 才是“释放/缩小”栈空间**，千万别按直觉把减号当成释放！

---

## 课后动手小练习

### 练习 1：追踪 32 位与 8 位 `MOV` 及 `ADD`/`SUB` 的标志位

假设初始状态下 `RAX = 0x1122334455667788`，`RBX = 0x0000000000000010`。请依次写出每条 Intel 语法指令执行后 **`RAX` 的完整 64 位十六进制值**，并判断最后一条指令执行后 `ZF` 与 `SF` 标志位分别是 `0` 还是 `1`：

```nasm
mov al, 0x00        ; 第 1 条
mov eax, 0x00000005 ; 第 2 条
add eax, ebx        ; 第 3 条
sub eax, 0x15       ; 第 4 条
```

<details><summary>点击查看参考答案与解析</summary>

1. **`mov al, 0x00`**（8 位写）：只修改最低 8 位，高 56 位原封不动保留 → `RAX = 0x1122334455667700`。
2. **`mov eax, 0x00000005`**（32 位写）：触发 x86-64 **32 位写自动零扩展规则**，高 32 位全部被硬件清零 → `RAX = 0x0000000000000005`。
3. **`add eax, ebx`**：`EAX = 0x05 + 0x10 = 0x15`（十进制 21），高 32 位维持 0 → `RAX = 0x0000000000000015`。
4. **`sub eax, 0x15`**：`EAX = 0x15 - 0x15 = 0x00` → `RAX = 0x0000000000000000`。
   - 因为运算结果精确等于 `0`，所以 **`ZF = 1`**（Zero Flag 置位）；
   - 结果最高位（第 31 位）为 `0`（非负），所以 **`SF = 0`**（Sign Flag 清零）。

</details>

### 练习 2：读懂 AT&T 语法并手工翻译成 Intel 语法与等价 C 逻辑

在 Linux 下不加 `-M intel` 运行 `objdump -d` 时，你看到如下一段 AT&T 语法函数片段。请把它准确翻译成 **Intel 语法**，并写出它等价的 **C 函数原型与功能**（提示：Linux System V AMD64 传参顺序为 `EDI` 第 1 参数、`ESI` 第 2 参数，返回值在 `EAX`）：

```asm
mystery:
    mov    %edi, %eax
    sub    %esi, %eax
    add    $0x2a, %eax
    ret
```

<details><summary>点击查看参考答案与解析</summary>

记住 AT&T 语法是 `op src, dest`（左源右目），翻成 Intel 语法只需去掉 `%` 和 `$` 并**交换两个操作数顺序**：

```nasm
mystery:
    mov    eax, edi       ; EAX = 参数 1 (a)
    sub    eax, esi       ; EAX = EAX - 参数 2 (b)，即 a - b（千万别写成 b - a！）
    add    eax, 0x2a      ; EAX = (a - b) + 42 (0x2a = 42)
    ret                   ; 返回 EAX
```

等价的 C 语言函数为：

```c
int mystery(int a, int b) {
    return (a - b) + 42;
}
```

</details>

### 练习 3：手算相对调用 `CALL` 的目标地址与栈帧变化

某段 x86-64 程序中有如下一条 5 字节的 `CALL` 指令：

```text
0000000000401200:  e8 2b 00 00 00   call ???
0000000000401205:  89 c3            mov  ebx, eax
```

已知执行该 `CALL` 之前 `RSP = 0x7FFFFFFFE200`。请计算：
1. 执行该 `CALL` 后，`RSP` 的新值是多少？栈顶 `[RSP]` 中压入的 8 字节数据是什么？
2. 根据小端序相对偏移 `2b 00 00 00`，这条 `CALL` 实际跳转到的目标函数入口地址是多少？

<details><summary>点击查看参考答案与解析</summary>

1. **栈指针与返回地址**：
   - `CALL` 先令 `RSP = 0x7FFFFFFFE200 - 8 = 0x7FFFFFFFE1F8`；
   - 压入 `[0x7FFFFFFFE1F8]` 的是 `CALL` 紧后下一条指令的地址，即 **`0x0000000000401205`**（对应 `mov ebx, eax`）。
2. **相对偏移目标地址计算**：
   - 小端序字节 `2b 00 00 00` 对应的 32 位有符号整数是 `+0x0000002B`；
   - x86-64 相对调用始终以 **`next_RIP`（即下一条指令地址 `0x401205`）** 为基准相加：
     `目标地址 = 0x401205 + 0x2B = 0x401230`！
   - 因此执行完该 `CALL` 后，`RIP = 0x0000000000401230`。

</details>

<!-- NEXT_STEP_NAV_START -->
---

> ⬅️ 上一课：[新指令解析：PUSH 与 POP 入栈出栈机制](./07-new-instructions-push-and-pop-architecture-1001-x86-64-ass.md) ｜ 📖 [本课目录](./README.md) ｜ ➡️ 下一课：[在幻灯片中逐指令单步推演代码](./09-single-stepping-through-the-code-in-slides-architecture-10.md)
