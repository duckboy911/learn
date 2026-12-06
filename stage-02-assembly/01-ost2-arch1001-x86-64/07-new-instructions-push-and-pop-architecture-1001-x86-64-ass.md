# 新指令解析：PUSH 与 POP 入栈出栈机制（New Instructions: Push & Pop）

> 📍 **当前位置**：[首页](../../README.md) › [🧭 通关向导](../../LEARNING-PATH.md) › [阶段 2](../README.md) › [2.1 x86-64 汇编主课（OST2 Arch1001）](./README.md) › 第 7 / 69 课

> | 项目 | 内容 |
> | :--- | :--- |
> | **所属阶段** | [阶段 2：汇编入门（x86-64 主线 & ARM 选修）](../README.md) |
> | **所属课程** | [2.1 x86-64 汇编主课 — OST2 Architecture 1001](./README.md)（第 7 / 69 课） |
> | **原视频 / 课程直达链接** | [YouTube 原视频（OpenSecurityTraining2）](https://www.youtube.com/watch?v=Ii2RT19ljI4&list=PLUFkSN0XLZ-m9B0DhHjkXd8foIMuZO1Gd&index=7) ｜ [OST2 官方免费课程平台](https://ost2.fyi/Arch1001) |
> | **时长 / 章节范围** | 10:45（第 7 / 69 课，紧接第 6 课《The Stack》） |
> | **前置知识** | 第 3 课通用寄存器（`RAX–R15`、`RSP`/`RBP` 别名体系）、第 5 课 `NOP` 指令、第 6 课栈模型（LIFO 与高地址向低地址生长） |
> | **资料溯源与严谨度标注** | 基于本集原视频元数据与对应核心逆向技术原理编写，原样本逐帧细节与偏移请对照原视频；文中的 C 语言对照案例、反汇编清单与 GDB 调试输出均为本地 Linux x86-64（GCC + objdump + GDB）实测复现结果，并补充 Windows x64（MSVC）调用约定差异说明 |

---

## 本节学习目标

学完本课后，你将能够做到：

1. **精确背诵并推导 `PUSH` 与 `POP` 的硬件两步微操作顺序**，清晰区分“先减 `RSP` 再写入”与“先读取再加 `RSP`”，不再把栈生长方向和指针移动顺序搞反。
2. **掌握 `PUSH` / `POP` 在 x86-64 模式下的合法操作数与位宽限制**，理解为什么 64 位模式下默认操作 8 字节且不存在 `push eax` / `pop eax`，并明确它们对标志寄存器 `RFLAGS`（`ZF`/`SF`/`CF`/`OF`）的零影响特性。
3. **建立“栈残留（脏数据）”安全直觉**，通过 ASCII 内存图与真实 GDB 调试输出验证 `POP` 并不会清空原栈槽内存。
4. **看懂真实编译器生成的 `push` / `pop` 序列**，理解函数序言/尾声中保存**被调用者保存寄存器（Callee-Saved Registers）**的对称 LIFO 规律，以及 **Windows x64** 与 **System V AMD64（Linux）** 在保存寄存器集合和 16 字节栈对齐上的关键区别。

---

## 核心英文术语对照表

| 英文术语 | 中文含义 | 本课核心理解 |
| :--- | :--- | :--- |
| **Stack Pointer (`RSP`)** | 栈顶指针寄存器 | 始终指向当前栈顶**已占用**的最低地址槽位；压栈时减小，弹栈时增大 |
| **LIFO (Last-In, First-Out)** | 后进先出 | 栈的根本访问规则：最后被 `PUSH` 进去的数据，一定最先被 `POP` 出来 |
| **`PUSH` (Push onto Stack)** | 入栈 / 压栈指令 | 硬件依次执行 `RSP = RSP - 8` 和 `[RSP] = src`，将数据压入栈顶 |
| **`POP` (Pop from Stack)** | 出栈 / 弹栈指令 | 硬件依次执行 `dst = [RSP]` 和 `RSP = RSP + 8`，取出栈顶数据但不清零原内存 |
| **Stack Growth Direction** | 栈生长方向 | x86-64 中栈从**高地址向低地址**生长，因此压入越多数据，`RSP` 数值越小 |
| **Operand Size** | 操作数位宽 | 64 位长模式下 `PUSH`/`POP` 默认操作 64 位（8 字节）；不支持 32 位压栈/弹栈 |
| **Stale Data / Stack Residue** | 栈残留数据 / 脏数据 | `POP` 移动 `RSP` 后遗留在 `[RSP - 8]` 处的旧字节，常引发未初始化变量泄露 |
| **Function Prologue / Epilogue** | 函数序言 / 函数尾声 | 函数开头批量 `push` 保存现场、结尾以完全相反顺序 `pop` 恢复现场的固定模板 |
| **Callee-Saved (Non-Volatile) Register** | 被调用者保存（非易失）寄存器 | 函数内部若要修改它们，必须先 `push` 备份并在返回前 `pop` 原样还原 |
| **Stack Alignment (16-Byte)** | 16 字节栈对齐 | x86-64 ABI 要求执行 `call` 前 `RSP` 必须是 16 的倍数，常需配合额外 `push` 或 `sub rsp, 8` 补齐 |
| **Stack Imbalance** | 栈不平衡 | 函数内 `push` 与 `pop`（或 `sub`/`add rsp`）未配对，导致 `ret` 弹出错误返回地址而崩溃 |
| **Intel vs. AT&T Syntax** | Intel 语法与 AT&T 语法 | 本课主用 Intel 语法（如 `push rbp`），Linux 默认 `objdump`/GDB 的 AT&T 语法常带 `%` 前缀与 `q` 后缀（`pushq %rbp`） |

---

## 一、从“栈概念”到“栈指令”：`PUSH` 与 `POP` 的定位

在第 5 课学完第一条汇编指令 `NOP`（空操作）、第 6 课建立起 **栈（The Stack）** 的内存模型之后，本课正式进入第一组真正会**搬运数据并修改寄存器/内存**的实用指令：**`PUSH`** 与 **`POP`**。

先用一句话回顾第 6 课最核心的硬件约定：
- 在 x86-64 架构下，栈是一块位于进程高地址区域的连续内存，**从高地址向低地址生长**；
- 通用寄存器 **`RSP`（Stack Pointer）** 永远指向当前“栈顶（Top of Stack）”，也就是**最近一次压入、当前正在使用的那个 8 字节内存单元的首地址**。

正因为 `RSP` 指向的是“已占用的栈顶”，而不是“下一个空闲槽位”，CPU 在硬件层面设计 `PUSH` 与 `POP` 时，**两者的操作顺序恰好互为镜像**：

```mermaid
flowchart LR
    subgraph PUSH_FLOW["PUSH src 的硬件两步微操作"]
        P1["1. 先减小栈顶指针: RSP = RSP - 8"] --> P2["2. 再把源数据写入新栈顶: *(RSP) = src"]
    end

    subgraph POP_FLOW["POP dst 的硬件两步微操作"]
        O1["1. 先从当前栈顶读取数据: dst = *(RSP)"] --> O2["2. 再增大栈顶指针: RSP = RSP + 8 (原内存不清零)"]
    end

    PUSH_FLOW -.->|"严格互逆 (LIFO 后进先出)"| POP_FLOW
```

### Intel 语法与 AT&T 语法快速对照

OST2 Architecture 1001 课程与 Windows 调试器（WinDbg / Visual Studio / x64dbg）、IDA Pro、Ghidra 默认均使用 **Intel 语法**，本教材全篇严格采用 Intel 语法；但因为 Linux 下的 `objdump`、`gdb` 默认是 **AT&T 语法**，遇到时只需记住以下对应关系即可秒懂：

| 操作含义 | Intel 语法（本教材主用） | AT&T 语法（GNU 默认） | 关键差异说明 |
| :--- | :--- | :--- | :--- |
| 将 `RBP` 压栈 | `push rbp` | `pushq %rbp` | AT&T 寄存器前加 `%`，指令常加位宽后缀 `q`（64 位 quadword） |
| 弹出栈顶到 `RBX` | `pop rbx` | `popq %rbx` | 同上；单操作数指令顺序无歧义 |
| 立即数压栈 | `push 0x10` | `pushq $0x10` | AT&T 立即数前必须加 `$` |
| 内存值压栈 | `push qword ptr [rax]` | `pushq (%rax)` | Intel 用方括号 `[...]` 与 `qword ptr` 表示解引用，AT&T 用圆括号 `(...)` |

> [!NOTE]
> 在 Linux 上使用 `objdump` 或 `gdb` 时，只需分别加上 `-M intel` 参数或执行 `set disassembly-flavor intel`，就能立刻切换成和本课程完全一致的 Intel 语法，省去大脑来回翻译的负担。

---

## 二、`PUSH` 指令深度拆解：先减 `RSP`，再写内存

### 1. 硬件语义与精准公式

在 64 位模式（Long Mode）下，执行 `push src` 时，CPU 会在单条指令内完成以下两步动作：

```text
步骤 1：RSP ← RSP - 8            （栈顶向低地址扩展 8 字节，开辟新槽位）
步骤 2：QWORD PTR [RSP] ← src    （将 64 位源操作数写入新 RSP 指向的 8 字节内存）
```

为什么要**先减 `RSP`、再写内存**？
反过来想就明白了：执行 `push` 之前，`[RSP]` 里已经存着上一个压入的有效数据（比如上层函数的返回地址或保存的 `RBP`）。如果先写 `[RSP]` 再减 `RSP`，就会直接把旧栈顶数据冲毁！因此硬件必须先腾出低地址的新空间（`RSP - 8`），再落盘写入。

### 2. 合法操作数与 64 位模式的“隐藏硬规则”

根据《Intel 64 and IA-32 Architectures Software Developer's Manual》（简称 Intel SDM），64 位模式下 `PUSH` 支持以下常见形式：

| 写法示例（Intel 语法） | 操作数类型 | `RSP` 变化 | 行为细节 |
| :--- | :--- | :---: | :--- |
| `push rax` / `push r12` | 64 位通用寄存器（`r64`） | `- 8` | 最常见形态；编码极短（`push rax` 仅 1 字节 `0x50`，`push rbp` 为 `0x55`） |
| `push qword ptr [rdi+8]` | 64 位内存操作数（`m64`） | `- 8` | 先从内存读出 8 字节，再压入栈顶 |
| `push 0x2a` | 8 位立即数（`imm8`） | `- 8` | **符号扩展（Sign-Extended）**为 64 位后压栈（如 `push -1` 压入 `0xFFFFFFFFFFFFFFFF`） |
| `push 0x12345678` | 32 位立即数（`imm32`） | `- 8` | 同样**符号扩展**为 64 位后压栈；**注意**：x86-64 没有直接 `push imm64` 的单条指令！ |
| `push ax` | 16 位通用寄存器（`r16`） | `- 2` | 需加 `0x66` 前缀，**破坏 8/16 字节对齐**，现代编译器几乎从不使用 |
| ~~`push eax`~~ | ~~32 位寄存器（`r32`）~~ | **非法！** | **64 位长模式下无法编码！**汇编器会直接报错 |

请特别留意最后两条：
- **没有 `push eax`！** 在 32 位 x86 模式下操作码 `0x50` 表示 `push eax`；进入 64 位 x86-64 长模式后，同一个操作码 `0x50` 的默认操作数位宽自动升级为 64 位（`push rax`），且架构规定不允许用前缀将其降回 32 位。因此哪怕你只想保存 `EAX` 里的 32 位整数，在 x86-64 下也必须 `push rax`（整体压入 64 位）。
- **没有 `push 0x1122334455667788`（64 位立即数压栈）！** 立即数压栈最大只能编码 32 位带符号整数（`imm32`），由 CPU 自动符号扩展成 64 位写入栈中。若真的要把一个任意 64 位大常数压栈，必须分两步：先 `mov rax, 0x1122334455667788`，再 `push rax`。

### 3. 对寄存器别名与 `RFLAGS` 标志位的影响

- **源寄存器完全不受影响**：执行 `push rax` 后，`RAX`（以及其低 32 位 `EAX`、低 16 位 `AX`、低 8 位 `AL`）的值保持原封不动——`push` 是**复制一份**到栈内存，不是把寄存器“掏空”。
- **唯一改变的寄存器是 `RSP`**（精确减少 `8` 字节）。
- **对状态标志位零影响**：`PUSH` **不会修改** `RFLAGS` 中的 `ZF`（零标志）、`SF`（符号标志）、`CF`（进位标志）、`OF`（溢出标志）、`PF`、`AF` 等任何算术/状态标志位。这意味着你可以在两条条件判断指令之间放心地插入 `push` 保护现场，而不用担心破坏刚刚算出来的标志位！
  *(补充：如果你专门想把 `RFLAGS` 寄存器本身压入栈保存，x86-64 提供了专用指令 `PUSHFQ` / `POPFQ`。)*

---

## 三、`POP` 指令深度拆解：先读内存，再加 `RSP`

### 1. 硬件语义与精准公式

`POP` 是 `PUSH` 的严格逆操作。在 64 位模式下执行 `pop dst` 时，CPU 依次执行：

```text
步骤 1：dst ← QWORD PTR [RSP]    （把当前 RSP 指向的 8 字节内存读入目标操作数）
步骤 2：RSP ← RSP + 8            （栈顶指针向高地址回退 8 字节，逻辑上释放该栈槽）
```

### 2. 合法操作数与限制

| 写法示例（Intel 语法） | 操作数类型 | `RSP` 变化 | 行为细节 |
| :--- | :--- | :---: | :--- |
| `pop rbx` / `pop rbp` | 64 位通用寄存器（`r64`） | `+ 8` | 最常见形态；`pop rbp` 机器码仅 1 字节 `0x5d` |
| `pop qword ptr [rdi]` | 64 位内存操作数（`m64`） | `+ 8` | 将栈顶 8 字节弹出并写入 `[rdi]` 所指内存 |
| `pop ax` | 16 位通用寄存器（`r16`） | `+ 2` | 同样会破坏栈对齐，极少见 |
| ~~`pop eax`~~ | ~~32 位寄存器（`r32`）~~ | **非法！** | 与 `push eax` 一样，在 64 位长模式下不可编码 |
| ~~`pop 0x10`~~ | ~~立即数（`imm`）~~ | **非法！** | 常量不能作为写入目标 |
| ~~`pop rip`~~ | ~~指令指针（`RIP`）~~ | **非法！** | 不可直接显式 `pop rip`；把栈顶弹入 `RIP` 是下一课 `RET` 指令的专属特权 |

### 3. 极其关键的底层真相：`POP` 绝不会清空栈内存！

新手最容易产生的误解是：“我把数据 `POP` 出来了，栈上原来那个格子里是不是就变回 `0` 了？”

**答案是：绝对不会！**

为了追求极致的硬件执行速度，x86-64 CPU 在执行 `pop` 时，**只做了一次内存读 + 一次 `RSP += 8`**，根本不会多此一举再去向旧地址写 0。那个刚刚被“弹出”的 8 字节数据，依然完好无损地躺在如今位于 **`RSP - 8`** 的内存位置里，只是在逻辑上被标记为“已超出当前活跃栈范围（无效区域）”，直到将来某次新的 `PUSH`、`CALL` 或局部栈写操作再次覆盖它为止。

> [!TIP]
> **逆向与漏洞分析视角——栈残留数据（Stack Residue）与信息泄露**：
> 许多初学者在写 C 语言时忘记初始化局部变量（例如 `int secret;`），发现程序运行时打印出了一串莫名其妙的十六进制大数——甚至有时会意外泄露前一个函数刚处理过的密码、密钥或内存地址（绕过 ASLR 的关键一步！）。其物理根源正是 `POP` 与栈帧释放（`add rsp, N`）**只移动 `RSP` 指针、不擦除旧栈内容**。在安全审计（如密码学库实现）中，敏感密钥离开栈帧前必须显式调用 `explicit_bzero` / `SecureZeroMemory` 覆写清零，绝不能指望函数 `pop` + `ret` 自动清理。

### 4. 两个有趣的边缘特例：`push rsp` 与 `pop rsp`

在看 Intel SDM 手册或分析极少数混淆样本时，偶尔会碰到以 `RSP` 自身为操作数的情况，硬件对其有明确定义：
- **`push rsp`**：压入栈中的是 **`RSP` 减 8 之前的原始值**（即先记住旧 `RSP`，再 `RSP -= 8`，再把旧 `RSP` 写入 `[RSP]`）。
- **`pop rsp`**：把当前 `[RSP]` 里的 8 字节直接加载到 `RSP` 中，**不再额外加 8**（相当于 `mov rsp, [rsp]`，常用于内核或 ROP 的**栈迁移 / Stack Pivot** 技巧）。

---

## 四、逐条演练：ASCII 栈帧与寄存器状态完整追踪

光看文字规则还不够直观。下面我们用一组经典的 4 条指令序列，像慢动作显微镜一样追踪**每执行 1 条指令后，栈内存与 4 个寄存器的精确变化**。

假设初始状态如下：
- 寄存器：`RAX = 0x1122334455667788`，`RBX = 0xAABBCCDDEEFF0011`，`RCX = 0x0`，`RDX = 0x0`
- 栈顶指针：`RSP = 0x7FFFFFFFE020`（且地址 `0x7FFFFFFFE020` 处已存放着上层数据 `0xDEADBEEFCAFECAFE`）
- 标志位：`RFLAGS` 保持不变（`ZF=0, SF=0, CF=0, OF=0`）

待执行指令序列（Intel 语法）：
```nasm
push rax        ; 第 1 步：压入 RAX
push rbx        ; 第 2 步：压入 RBX
pop  rcx        ; 第 3 步：弹出栈顶到 RCX
pop  rdx        ; 第 4 步：弹出栈顶到 RDX
```

### 状态 0：初始状态（执行前）

```text
  内存地址 (高 → 低)       8 字节内容 (64-bit QWORD)           状态说明
+--------------------+----------------------------------+-----------------------+
| 0x7FFFFFFFE020     | 0xDEADBEEFCAFECAFE               | <-- RSP (当前栈顶)    |
+--------------------+----------------------------------+-----------------------+
| 0x7FFFFFFFE018     | 0x???????????????? (未定义旧值)  | (活跃栈外)            |
+--------------------+----------------------------------+-----------------------+
| 0x7FFFFFFFE010     | 0x???????????????? (未定义旧值)  | (活跃栈外)            |
+--------------------+----------------------------------+-----------------------+

寄存器：RAX=0x1122334455667788  RBX=0xAABBCCDDEEFF0011  RCX=0x0  RDX=0x0
       RSP=0x7FFFFFFFE020
```

### 状态 1：执行 `push rax` 后

硬件动作：`RSP = 0x7FFFFFFFE020 - 8 = 0x7FFFFFFFE018`，然后将 `RAX` 写入 `[0x7FFFFFFFE018]`。

```text
  内存地址 (高 → 低)       8 字节内容 (64-bit QWORD)           状态说明
+--------------------+----------------------------------+-----------------------+
| 0x7FFFFFFFE020     | 0xDEADBEEFCAFECAFE               | 上层原有数据          |
+--------------------+----------------------------------+-----------------------+
| 0x7FFFFFFFE018     | 0x1122334455667788               | <-- RSP (刚压入 RAX)  |
+--------------------+----------------------------------+-----------------------+
| 0x7FFFFFFFE010     | 0x???????????????? (未定义旧值)  | (活跃栈外)            |
+--------------------+----------------------------------+-----------------------+

寄存器：RAX=0x1122334455667788  RBX=0xAABBCCDDEEFF0011  RCX=0x0  RDX=0x0
       RSP=0x7FFFFFFFE018  (↓ 减小了 8 字节)
```

### 状态 2：执行 `push rbx` 后

硬件动作：`RSP = 0x7FFFFFFFE018 - 8 = 0x7FFFFFFFE010`，然后将 `RBX` 写入 `[0x7FFFFFFFE010]`。

```text
  内存地址 (高 → 低)       8 字节内容 (64-bit QWORD)           状态说明
+--------------------+----------------------------------+-----------------------+
| 0x7FFFFFFFE020     | 0xDEADBEEFCAFECAFE               | 上层原有数据          |
+--------------------+----------------------------------+-----------------------+
| 0x7FFFFFFFE018     | 0x1122334455667788               | 先压入的 RAX          |
+--------------------+----------------------------------+-----------------------+
| 0x7FFFFFFFE010     | 0xAABBCCDDEEFF0011               | <-- RSP (刚压入 RBX)  |
+--------------------+----------------------------------+-----------------------+

寄存器：RAX=0x1122334455667788  RBX=0xAABBCCDDEEFF0011  RCX=0x0  RDX=0x0
       RSP=0x7FFFFFFFE010  (↓ 再次减小 8 字节)
```

### 状态 3：执行 `pop rcx` 后

硬件动作：先读取 `[0x7FFFFFFFE010]`（即 `0xAABBCCDDEEFF0011`）送入 `RCX`，再令 `RSP = 0x7FFFFFFFE010 + 8 = 0x7FFFFFFFE018`。

```text
  内存地址 (高 → 低)       8 字节内容 (64-bit QWORD)           状态说明
+--------------------+----------------------------------+-----------------------+
| 0x7FFFFFFFE020     | 0xDEADBEEFCAFECAFE               | 上层原有数据          |
+--------------------+----------------------------------+-----------------------+
| 0x7FFFFFFFE018     | 0x1122334455667788               | <-- RSP (当前栈顶)    |
+--------------------+----------------------------------+-----------------------+
| 0x7FFFFFFFE010     | 0xAABBCCDDEEFF0011 (残留脏数据!) | 逻辑已出栈，字节仍在! |
+--------------------+----------------------------------+-----------------------+

寄存器：RAX=0x1122334455667788  RBX=0xAABBCCDDEEFF0011
       RCX=0xAABBCCDDEEFF0011  RDX=0x0
       RSP=0x7FFFFFFFE018  (↑ 增大了 8 字节)
```

### 状态 4：执行 `pop rdx` 后

硬件动作：先读取 `[0x7FFFFFFFE018]`（即 `0x1122334455667788`）送入 `RDX`，再令 `RSP = 0x7FFFFFFFE018 + 8 = 0x7FFFFFFFE020`。

```text
  内存地址 (高 → 低)       8 字节内容 (64-bit QWORD)           状态说明
+--------------------+----------------------------------+-----------------------+
| 0x7FFFFFFFE020     | 0xDEADBEEFCAFECAFE               | <-- RSP (回到初始位置)|
+--------------------+----------------------------------+-----------------------+
| 0x7FFFFFFFE018     | 0x1122334455667788 (残留脏数据!) | 逻辑已出栈，字节仍在! |
+--------------------+----------------------------------+-----------------------+
| 0x7FFFFFFFE010     | 0xAABBCCDDEEFF0011 (残留脏数据!) | 逻辑已出栈，字节仍在! |
+--------------------+----------------------------------+-----------------------+

寄存器：RAX=0x1122334455667788  RBX=0xAABBCCDDEEFF0011
       RCX=0xAABBCCDDEEFF0011  RDX=0x1122334455667788
       RSP=0x7FFFFFFFE020  (栈已恢复平衡!)
```

观察上面的结果，立刻能提炼出两个非常重要的规律：
1. **后进先出（LIFO）顺序反转**：压入顺序是 `RAX → RBX`，弹出到 `RCX → RDX` 后，`RCX` 拿到的是**后压入的 `RBX`**，`RDX` 拿到的是**先压入的 `RAX`**。如果你执行 `push rax; push rbx; pop rax; pop rbx`，甚至无需第三方临时寄存器就能完成 `RAX` 与 `RBX` 的值互换！
2. **两次 `push` 必须配两次 `pop`**：`RSP` 从 `0x7FFFFFFFE020` 下降 16 字节到 `0x7FFFFFFFE010`，再回升 16 字节回到 `0x7FFFFFFFE020`，这叫做**栈平衡（Stack Balance）**。

---

## 五、C 代码 → x86-64 反汇编与 GDB 实测：真实函数中的 `PUSH` / `POP`

前面我们手动画了栈帧变化，现在用本地 `gcc` + `objdump` + `gdb` 亲手编译一个真实 C 程序，看看**编译器到底在什么地方、以什么规律生成 `PUSH` 和 `POP`**。

### 1. 实验 C 源码（`push_pop_lab.c`）

当一个函数需要调用另一个子函数、同时又要跨调用保留多个变量时，编译器会选择**被调用者保存寄存器（如 `RBP`、`RBX`、`R12`、`R13`）**来暂存数据，因此必须在函数入口批量 `push` 保存原值，并在出口按**严格逆序** `pop` 恢复：

```c
#include <stdio.h>

// 使用 noinline 防止编译器把函数内联优化掉，保留真实调用边界
__attribute__((noinline))
long helper(long x) {
    return x + 0x10;
}

__attribute__((noinline))
long save_regs_demo(long a, long b) {
    // a、b、r1 都需要在跨过 helper() 调用后继续使用，
    // 编译器会自动启用 callee-saved 寄存器，并生成对称的 push / pop 序列
    long r1 = helper(a);
    long r2 = helper(b);
    return r1 + r2 + a + b;
}

int main(void) {
    long ans = save_regs_demo(0x100, 0x200);
    printf("ans = 0x%lx (%ld)\n", ans, ans);
    return 0;
}
```

### 2. 编译与 Intel 语法反汇编实测

在 Linux x86-64 环境下使用 `-O1 -fno-omit-frame-pointer -no-pie -g` 编译并查看 `save_regs_demo` 的 Intel 语法反汇编：

```bash
gcc -O1 -fno-omit-frame-pointer -no-pie -g push_pop_lab.c -o push_pop_lab
./push_pop_lab
objdump -d -M intel --no-show-raw-insn push_pop_lab | awk '/<save_regs_demo>:/,/^$/'
```

真实运行与反汇编输出（附逐行中文注释）：

```text
ans = 0x620 (1568)
```

```nasm
000000000040113f <save_regs_demo>:
  40113f: endbr64            ; Intel CET 安全指令（间接跳转目标标记，普通执行时等价于 NOP）
  401143: push   rbp         ; 【序言 1】保存调用者的栈底指针 RBP（RSP -= 8）
  401144: mov    rbp,rsp     ; 建立当前函数的栈帧基址 RBP
  401147: push   r13         ; 【序言 2】保存非易失寄存器 R13（RSP -= 8）
  401149: push   r12         ; 【序言 3】保存非易失寄存器 R12（RSP -= 8）
  40114b: push   rbx         ; 【序言 4】保存非易失寄存器 RBX（RSP -= 8）
  40114c: sub    rsp,0x8     ; 【栈对齐】额外下移 8 字节，确保调用 helper 前 RSP 为 16 字节对齐！
  401150: mov    r13,rdi     ; 把第 1 参数 a (RDI=0x100) 存入安全的 R13
  401153: mov    r12,rsi     ; 把第 2 参数 b (RSI=0x200) 存入安全的 R12
  401156: call   401136 <helper>  ; 调用 helper(a)，返回值在 RAX (0x110)
  40115b: mov    rbx,rax     ; 把 r1=0x110 存入安全的 RBX
  40115e: mov    rdi,r12     ; 准备参数 b=0x200 放入 RDI
  401161: call   401136 <helper>  ; 调用 helper(b)，返回值在 RAX (0x210)
  401166: add    rax,rbx     ; RAX = r2 + r1  (0x210 + 0x110 = 0x320)
  401169: add    rax,r13     ; RAX += a       (0x320 + 0x100 = 0x420)
  40116c: add    rax,r12     ; RAX += b       (0x420 + 0x200 = 0x620)
  40116f: add    rsp,0x8     ; 【释放对齐】撤销之前的 sub rsp, 0x8，RSP 重新指回保存的 RBX
  401173: pop    rbx         ; 【尾声 4】与最后压入的 RBX 严格配对弹出（RSP += 8）
  401174: pop    r12         ; 【尾声 3】弹出恢复 R12（RSP += 8）
  401176: pop    r13         ; 【尾声 2】弹出恢复 R13（RSP += 8）
  401178: pop    rbp         ; 【尾声 1】弹出恢复调用者的 RBP（RSP += 8）
  401179: ret                ; 从栈顶弹出返回地址回到 main
```

请注意这里面两个极其精妙的细节：
1. **完美的镜像对称（LIFO）**：
   - 压栈顺序：`push rbp` → `push r13` → `push r12` → `push rbx`
   - 弹栈顺序：`pop rbx` → `pop r12` → `pop r13` → `pop rbp`
   - 在逆向工程中，这种“头部连串 `push`、尾部倒序连串 `pop`”被称为函数现场保护的三明治结构。
2. **为什么多出一条 `sub rsp, 0x8`？——16 字节栈对齐数学账**：
   - 刚进入 `save_regs_demo` 时，`main` 里的 `call` 指令刚压入了一个 8 字节返回地址，此时 `RSP` 对 16 取余等于 **8**（例如末尾是 `...8`）。
   - 连续 4 次 `push`（`rbp/r13/r12/rbx`）共减去 `4 × 8 = 32` 字节，`RSP` 末尾依然是 `...8`（未 16 字节对齐）。
   - 因为 x86-64 ABI 规定在执行下一条 `call helper` 之前，`RSP` 必须是 **16 的整数倍**（末尾为 `...0`），所以编译器在 `40114c` 插入 `sub rsp, 0x8` 补齐 8 字节，并在退出前用 `add rsp, 0x8` 还原。

### 3. GDB 动态实测：亲眼见证 `RSP` 移动与“栈残留脏数据”

我们用 GDB 在 `push rbp`（`0x401143`）与 `pop rbx`（`0x401173`）处下断点，单步执行（`si`）并打印寄存器与栈内存：

```bash
gdb -batch \
  -ex "set disassembly-flavor intel" \
  -ex "break *0x401143" -ex "run" \
  -ex "info registers rsp rbp r13 r12 rbx" \
  -ex "si" -ex "info registers rsp" -ex "x/2gx \$rsp" \
  -ex "break *0x401173" -ex "continue" \
  -ex "info registers rsp rbx" -ex "x/4gx \$rsp" \
  -ex "si" -ex "info registers rsp rbx" -ex "x/4gx \$rsp-8" \
  ./push_pop_lab
```

真实 GDB 调试输出摘录（注意观察地址与数值的精确变化）：

```text
=== 1. 执行 push rbp 之前 (0x401143) ===
rsp            0x7fffffffd438      # 注意末尾是 8：因为 call 刚压入 8 字节返回地址
rbp            0x7fffffffd440      # 调用者 main 的 RBP
r13            0x0
r12            0x1
rbx            0x7fffffffd568      # 调用者原来的 RBX

=== 2. 单步执行 push rbp 之后 (si) ===
rsp            0x7fffffffd430      # RSP 精确减 8 (d438 -> d430)，恢复 16 字节对齐！
0x7fffffffd430: 0x00007fffffffd440   0x0000000000401191
                ^^^^^^^^^^^^^^^^^^   ^^^^^^^^^^^^^^^^^^
                刚压入的旧 RBP        紧挨在高地址的返回地址 (main 中 call 的下一条指令)

=== 3. 执行 pop rbx 之前 (0x401173) ===
rsp            0x7fffffffd418
rbx            0x110               # 函数内部刚刚用 RBX 存放过 r1 = 0x110
0x7fffffffd418: 0x00007fffffffd568   0x0000000000000001   # 栈顶分别是备份的 RBX、R12
0x7fffffffd428: 0x0000000000000000   0x00007fffffffd440   # 接着是备份的 R13、RBP

=== 4. 单步执行 pop rbx 之后 (si) ===
rsp            0x7fffffffd420      # RSP 精确加 8 (d418 -> d420)
rbx            0x7fffffffd568      # RBX 已完美恢复为调用者原值！
# 从 $rsp-8 (即 0x7fffffffd418) 查看内存：
0x7fffffffd418: 0x00007fffffffd568   0x0000000000000001
                ^^^^^^^^^^^^^^^^^^
                铁证！旧栈槽 0x7fffffffd418 里的原值并未被清零，仍原样残留在内存中！
```

### 4. Windows x64（MSVC）与 Linux System V AMD64（GCC）差异对照

OST2 Architecture 1001 课程同时面向 Windows（Visual Studio / WinDbg）和 Linux（GCC / GDB）学习者。在看到函数开头的 `push` 列表时，有一个极其有用的跨平台差异必须记牢：

| 对比维度 | Windows x64（MSVC / PE `.exe`） | System V AMD64（Linux GCC / ELF） |
| :--- | :--- | :--- |
| **前几个整数传参寄存器** | `RCX`, `RDX`, `R8`, `R9`（共 4 个） | `RDI`, `RSI`, `RDX`, `RCX`, `R8`, `R9`（共 6 个） |
| **被调用者保存寄存器（常见于函数开头 `push`）** | `RBX`, `RBP`, **`RDI`**, **`RSI`**, `RSP`, `R12`–`R15` | `RBX`, `RBP`, `RSP`, `R12`–`R15`（**不含 `RDI`/`RSI`**） |
| **易失 / 调用者保存寄存器** | `RAX`, `RCX`, `RDX`, `R8`–`R11` | `RAX`, `RCX`, `RDX`, `RSI`, `RDI`, `R8`–`R11` |
| **典型函数序言 `push` 特征** | 经常能看到 **`push rdi`**、**`push rsi`**（因为它们不是参数寄存器，属于非易失寄存器） | 几乎看不到用 `push rdi; push rsi` 保存现场，因为它们本身就是第 1、2 参数寄存器 |
| **栈空间特殊区域** | 调用子函数前必须预留 **32 字节 Shadow Space（Home Space）**（常与 8 字节对齐合并成 `sub rsp, 0x28`） | 无 Shadow Space；叶函数可使用 `RSP` 以下 **128 字节 Red Zone** |

> [!TIP]
> **逆向视角衔接 1——一眼识别二进制文件的目标平台与函数边界**：
> 当你拿到一段没有任何文件头（比如从内存 dump 出来的 shellcode 或固件碎片）的纯 x86-64 机器码时，如果频繁看到函数开头出现 `push rdi; push rsi; push rbx` 且伴随着 `sub rsp, 0x20` / `sub rsp, 0x28`，基本可以立刻断定这是按照 **Windows x64 调用约定** 编译的代码；反之若只见 `push rbp; push r12; push rbx` 且大量用 `rdi`/`rsi` 传参，则是 **System V AMD64（Linux/macOS）** 风格。

---

## 六、逆向实战视角与常见避坑指南

> [!TIP]
> **逆向视角衔接 2——Shellcode、加壳程序与混淆代码中的 `PUSH` / `POP` 花式玩法**：
> 1. **无空字节（Null-Free）极简赋值**：在漏洞利用编写 Shellcode 时，直接写 `mov rax, 0x3b`（Linux `execve` 系统调用号 59）会编译出带大量 `0x00` 字节的机器码（会被 `strcpy` 截断）；黑客常改写成 `push 0x3b; pop rax`，仅占 **3 字节**（`6a 3b 58`）且不含任何 `0x00`！
> 2. **伪装跳转（反反汇编 / 混淆）**：有些恶意软件不用正常的 `jmp target`，而是写成 `push target_addr; ret`——先把目标地址压栈，再借助 `ret` 弹出到 `RIP` 完成跳转，用来干扰静态分析工具的控制流图（CFG）重建。
> 3. **脱壳找 OEP（原始入口点）**：在 32 位经典 UPX 壳中，壳代码入口第一条常是 `pushad`（一次性把所有 32 位通用寄存器压栈保护），解压缩完成后执行对应的 `popad` 恢复现场再跳转到 OEP；x86-64 取消了 `pushad`/`popad`，因此 64 位壳往往会手写一整排 `push rax; push rcx; push rdx; ...` 与对应的逆序 `pop`，看到这组“长龙对称压栈/弹栈”就是寻找脱壳 OEP 的黄金地标！

---

> [!WARNING]
> **初学者必踩的 4 个高频大坑（避坑指南）**：
> 1. **栈不平衡（Stack Imbalance）导致程序瞬间崩溃**：如果在函数里写了 3 次 `push` 却只写了 2 次 `pop`（或中间某条分支 `return` 跳过了 `pop`），到达函数结尾执行 `ret` 时，栈顶 `[RSP]` 指向的就不再是返回地址，而是你忘记弹出的旧寄存器值——CPU 会直接把那个数值当代码地址跳过去，立即触发 `SIGSEGV`（Segmentation Fault / Access Violation）！
> 2. **试图在 64 位汇编中写 `push eax` / `pop eax`**：x86-64 架构在指令编码层面**彻底移除了 32 位压栈/弹栈**。哪怕源变量是 C 语言的 32 位 `int`，在 64 位模式下压栈也必须操作 64 位寄存器（`push rax` / `pop rax`）。
> 3. **把 `RSP` 增大/减小方向记反**：永远牢记 **栈向低地址生长**——`PUSH` 越压越多，`RSP` **数值越小**（减 8）；`POP` 越弹越少，`RSP` **数值越大**（加 8）。把 `0x7fffffffd438` 变成 `0x7fffffffd430` 才是“入栈”！
> 4. **误以为 `PUSH` / `POP` 会清零寄存器或影响标志位**：`push rax` 后 `RAX` 原值还在；`pop rbx` 后原内存 `[RSP-8]` 里的旧值也还在；两者都不会改动 `ZF`/`SF`/`CF`/`OF` 标志位。

---

## 课后动手小练习

### 练习 1：手算寄存器与栈顶指针变化

假设执行前寄存器状态为：`RSP = 0x7FFFFFFFE100`，`RAX = 0x10`，`RBX = 0x20`，`RCX = 0x30`。请问连续执行完以下 5 条 Intel 语法指令后，`RSP`、`RAX`、`RBX`、`RCX` 的最终值分别是多少？并且地址 `0x7FFFFFFFE0F0` 处残留的值是什么？

```nasm
push rax
push rbx
push rcx
pop  rax
pop  rbx
```

<details><summary>点击查看参考答案与解析</summary>

1. 逐条追踪：
   - 初始：`RSP = 0x7FFFFFFFE100`
   - `push rax`：`RSP = 0x7FFFFFFFE0F8`，`[0x7FFFFFFFE0F8] = 0x10`
   - `push rbx`：`RSP = 0x7FFFFFFFE0F0`，`[0x7FFFFFFFE0F0] = 0x20`
   - `push rcx`：`RSP = 0x7FFFFFFFE0E8`，`[0x7FFFFFFFE0E8] = 0x30`
   - `pop rax`：`RAX = [0x7FFFFFFFE0E8] = 0x30`，`RSP = 0x7FFFFFFFE0F0`
   - `pop rbx`：`RBX = [0x7FFFFFFFE0F0] = 0x20`，`RSP = 0x7FFFFFFFE0F8`
2. **最终结果**：
   - `RSP = 0x7FFFFFFFE0F8`（压入 3 次 `-24`，弹出 2 次 `+16`，净减少 `8` 字节，栈上仍留着最初压入的 `0x10`——**注意此时栈未恢复平衡！**）
   - `RAX = 0x30`
   - `RBX = 0x20`
   - `RCX = 0x30`（`push rcx` 只是复制，原 `RCX` 值不变）
   - 地址 `0x7FFFFFFFE0F0` 处虽然逻辑上已被 `pop rbx` 弹出，但因为 `POP` 不清零内存，该位置依然残留着 **`0x20`**（同样 `0x7FFFFFFFE0E8` 处残留着 `0x30`）。

</details>

### 练习 2：为什么这段手写汇编一运行就崩了？

某位初学者在写一个 x86-64 函数时，想保存并恢复 `RBX` 和 `R12`，但运行到 `ret` 时程序立即发生段错误（SIGSEGV）。请找出其中的 **2 处错误** 并修正：

```nasm
my_func:
    push rbx
    push r12
    mov  rbx, 0x1234
    mov  r12, 0x5678
    add  rax, rbx
    pop  rbx        ; 隐患 1
    ret             ; 隐患 2
```

<details><summary>点击查看参考答案与解析</summary>

这里藏着 **2 处严重问题**：
1. **错误 1：缺少一次 `pop` 导致栈不平衡（直接崩溃根源）**。函数开头执行了 2 次 `push`（`RSP -= 16`），但结尾只执行了 1 次 `pop`（`RSP += 8`）。当执行 `ret` 时，栈顶 `[RSP]` 里装的其实是最初保存的旧 `RBX` 值，而不是调用者的返回地址！CPU 把旧 `RBX` 当成指令地址跳转，立刻触发段错误。
2. **错误 2：`pop` 顺序没有与 `push` 构成 LIFO 镜像**。先 `push rbx`、后 `push r12`，结果却先 `pop rbx`——这样会把原来 `R12` 的备份错装进 `RBX` 里，破坏了调用者的寄存器现场！

**正确修复写法**：

```nasm
my_func:
    push rbx
    push r12
    mov  rbx, 0x1234
    mov  r12, 0x5678
    add  rax, rbx
    pop  r12        ; 后压入的 R12 必须先弹出
    pop  rbx        ; 先压入的 RBX 后弹出，栈完全平衡
    ret
```

</details>

### 练习 3：动手用 GCC + GDB 亲手验证 `POP` 不清零内存

请将本文第五节的 `push_pop_lab.c` 保存到你的实验目录，按文中命令编译，并用 GDB 在 `save_regs_demo` 函数末尾的 4 条 `pop` 指令（`pop rbx` → `pop r12` → `pop r13` → `pop rbp`）处连续单步执行 `si` 4 次，然后用 `x/4gx $rsp-32` 观察被弹出的 32 字节栈内存。思考：
1. 4 次 `pop` 完成后，`RSP` 总共增加了多少字节？
2. 此时 `[RSP]` 指向的 8 字节数据是什么？它接下来会被哪条指令消费？

<details><summary>点击查看参考答案与解析</summary>

1. 连续执行 4 次 64 位 `pop` 后，`RSP` 总共增加了 **`4 × 8 = 32` 字节（`0x20`）**。用 `x/4gx $rsp-32` 可以看到原本保存的 `rbx`、`r12`、`r13`、`rbp` 四个 8 字节旧值仍然原封不动地停留在栈顶之下的 32 字节内存中，印证了 `POP` 只移动 `RSP` 不擦除内存。
2. 4 次 `pop` 全部结束后，`RSP` 恰好回到了刚进入 `save_regs_demo` 时的初始位置（即 `0x7fffffffd438`），此时栈顶 `[RSP]` 存放的正是 **`main` 函数中 `call save_regs_demo` 下一条指令的返回地址**（在本文实测中为 `0x0000000000401191`）。紧接着下一条指令 **`ret`** 就会把这个返回地址弹出到 `RIP`，让程序无缝回到 `main` 继续执行——而这正是我们在下一课（第 8 课）要深入拆解的 `CALL` 与 `RET` 机制！

</details>

<!-- NEXT_STEP_NAV_START -->
---

> ⬅️ 上一课：[程序运行的骨架——栈（The Stack）](./06-the-stack-architecture-1001-x86-64-assembly.md) ｜ 📖 [本课目录](./README.md) ｜ ➡️ 下一课：[新指令解析：MOV、ADD、SUB 与函数调用 CALL、RET](./08-new-instructions-add-sub-call-ret-mov-architecture-1001-x8.md)
