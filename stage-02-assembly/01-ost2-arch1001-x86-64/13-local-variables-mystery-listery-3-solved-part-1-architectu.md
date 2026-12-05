# 局部变量悬疑清单 #3 揭秘（上）：为什么 4 字节 `int` 要分配 24 字节栈空间？（Local Variables: Mystery Listery 3 Solved Part 1）

> 📍 **当前位置**：[首页](../../README.md) › [🧭 通关向导](../../LEARNING-PATH.md) › [阶段 2](../README.md) › [2.1 x86-64 汇编主课（OST2 Arch1001）](./README.md) › 第 13 / 69 课

> | 项目 | 内容 |
> | :--- | :--- |
> | **所属阶段** | [阶段 2：汇编入门（x86-64 主线 & ARM 选修）](../README.md) |
> | **所属课程** | [2.1 x86-64 汇编主课 — OST2 Architecture 1001](./README.md)（第 13 / 69 课） |
> | **原视频 / 课程直达** | [Local Variables: Mystery Listery 3 Solved Part 1 - Architecture 1001: x86-64 Assembly](https://www.youtube.com/watch?v=02Z0RFl-4x8&list=PLUFkSN0XLZ-m9B0DhHjkXd8foIMuZO1Gd&index=13)（[OST2 官网课程页](https://ost2.fyi/Arch1001)） |
> | **时长 / 章节范围** | 2:43（Local Variables 单元：Mystery Listery #3 揭秘 第 1 部分） |
> | **前置知识** | x86-64 通用寄存器、栈的向下增长特性、`PUSH/POP/MOV/ADD/SUB/CALL/RET` 指令、`SingleLocalVariable.c`（第 03–12 课） |
> | **资料溯源与严谨度标注** | 基于本集原视频元数据与对应核心逆向技术原理编写，原样本逐帧细节与偏移请对照原视频；文中本地实操实验均基于等价 C 源码在 x86-64 Linux（GCC 13.3 + objdump + GDB）环境下实测验证，可直接复现。 |

## 本节学习目标

完成本节学习与实操后，你应当能够做到以下 5 点：

1. **建立“逆向控制变量实验法”思维**：理解 OST2 Arch1001 的 **Mystery Listery（悬疑清单）** 教学逻辑——面对编译器生成的“反直觉”栈分配数字，能主动修改 C 源码变量数量、对比反汇编来反推编译器规则。
2. **彻底解释“超额分配”之谜**：从 x86-64 ABI 的 **16 字节栈对齐（16-Byte Stack Alignment）** 约束出发，精确推算出为什么声明一个 4 字节 `int` 不会生成 `sub rsp, 4`，而是生成 `sub rsp, 18h`（MSVC 无帧指针典型模式）或 `sub rsp, 0x10`（GCC 带帧指针模式）。
3. **精准追踪指令对硬件状态的影响**：能够逐条说明 `SUB`、`ADD`、`MOV` 对栈指针 `RSP`、帧指针 `RBP`、标志位（`ZF`/`SF`/`CF`/`OF`）以及 64/32/16/8 位寄存器别名（如 `RAX`/`EAX`/`AX`/`AL` 隐式零扩展）的精确变化。
4. **看懂并手绘指令执行前后的栈帧图**：清晰区分 Windows MSVC 默认的 `RSP` 相对寻址栈帧与 Linux GCC 默认的 `RBP` 相对寻址栈帧，并认出 Linux System V AMD64 独有的 **Red Zone（红区）** 行为。
5. **熟练切换 Intel 与 AT&T 汇编语法**：能够将 Intel 语法中的 `mov dword ptr [rbp-0x4], 0xbeef` 无障碍映射为 AT&T 语法中的 `movl $0xbeef, -0x4(%rbp)`。

## 核心英文术语对照表

| 英文术语 | 中文含义 | 本课核心理解 |
| :--- | :--- | :--- |
| **Mystery Listery** | 悬疑清单 | OST2 Arch1001 课程中收集“初见反汇编时无法立刻解释的编译器怪现象”的待解清单，按知识进度逐一破案 |
| **Stack Frame** | 栈帧 | 函数执行期间在栈上独占的一块内存区域，存放返回地址、保存的寄存器、局部变量和溢出参数 |
| **Stack Alignment** | 栈对齐 | x86-64 ABI 硬性规定：执行 `CALL` 指令瞬间，`RSP` 必须是 16 字节的整数倍（十六进制末位为 `0`） |
| **Over-allocation / Padding** | 超额分配 / 填充对齐 | 编译器为满足对齐要求、调试便利或 ABI 规则，申请比局部变量总字节数更大的栈空间 |
| **Leaf Function** | 叶函数 | 函数体内不再调用其他任何子函数的函数；编译器常对其做特殊栈优化（例如 Linux 下启用 Red Zone） |
| **Non-Leaf Function** | 非叶函数 | 内部包含 `CALL` 指令的函数；必须严格保障调用前 `RSP` 16 字节对齐，且在 Windows x64 下须预留 Shadow Space |
| **Frame Pointer (`RBP`)** | 帧指针 | 指向当前栈帧固定基准位置的寄存器；开启帧指针时，局部变量通常以 `[rbp - offset]` 负偏移访问 |
| **Zero-Extension** | 零扩展 | x86-64 架构铁律：向 32 位通用寄存器（如 `EAX`）写入结果时，硬件会自动将对应 64 位寄存器（`RAX`）的高 32 位全部清零 |
| **`DWORD PTR`** | 双字指针修饰符 | Intel 语法内存操作数宽度说明，指明本次读写长度为 4 字节（32 位，对应常见 C 的 `int`） |
| **Red Zone** | 红区 | Linux System V AMD64 ABI 独有特性：叶函数可直接使用 `[rsp-1]` 至 `[rsp-128]` 的 128 字节空间而无需先 `sub rsp` |
| **Shadow Space (Home Space)** | 影子空间（归位区） | Windows x64 ABI 独有要求：调用者在 `CALL` 前必须在栈顶预留 32 字节（`0x20`），供被调用者保存前 4 个寄存器参数 |
| **Prologue / Epilogue** | 函数序言 / 尾声 | 函数开头建立栈帧（如 `push rbp; mov rbp, rsp; sub rsp, ...`）与结尾释放栈帧恢复现场的固定指令序列 |

---

## 一、悬疑清单回顾：从 `SingleLocalVariable.c` 引发的“栈空间之谜”

在上一节（第 11–12 课 `SingleLocalVariable.c`）中，我们第一次把一个包含局部变量的极简 C 函数编译成了 x86-64 汇编。其核心 C 代码结构非常直观：

```c
// 等价教学示例：最简单局部变量函数（对应 SingleLocalVariable.c 核心结构）
int func(void) {
    int i = 0xbeef;    // 在栈上定义一个 4 字节（32 位）的局部变量 i
    return i;          // 将局部变量的值作为函数返回值（放入 EAX）
}

int main(void) {
    return func();     // 调用 func() 并直接返回其结果
}
```

当你在 Windows 平台的 Visual Studio（MSVC x64、关闭优化 `/Od`）中观察这段代码的反汇编时，往往会看到类似下面这样的经典 Intel 语法指令序列（此处以标准无优化 MSVC x64 模式为例说明核心结构，原视频具体虚拟地址请以原视频为准）：

```nasm
; 典型的 MSVC x64（无优化 /Od）func() 反汇编结构（Intel 语法：目标在前，源在后）
func:
    sub     rsp, 18h                ; 向栈低地址移动 24 字节（0x18），开辟栈帧空间
    mov     dword ptr [rsp], 0BEEFh ; 将 4 字节立即数 0x0000BEEF 写入栈顶 [rsp] 处（变量 i）
    mov     eax, dword ptr [rsp]    ; 从 [rsp] 读出 4 字节到 EAX（返回值，并自动清零 RAX 高 32 位）
    add     rsp, 18h                ; 将栈指针回调 24 字节，释放本次开辟的栈帧空间
    ret                             ; 弹出栈顶 8 字节返回地址到 RIP，跳回 main()
```

任何一个细心的逆向初学者看到第一行 `sub rsp, 18h` 都会立刻皱起眉头：

> **悬疑 #3（Mystery Listery #3）**：`int i` 在 x86-64 Windows 和 Linux 上明明都只占 **4 个字节（`sizeof(int) == 4`）**，为什么编译器没有生成 `sub rsp, 4`，而是大手一挥直接减去了 `18h`（十进制 **24 字节**）？那凭空多出来的 **20 个字节**到底去哪了？

顺带一提，OST2 Arch1001 之所以把课程中的未解疑问编号为 **Mystery Listery #1、#2、#3**，并且**先在第 13–16 课解 #3，随后在第 26 课解 #2，最后在第 30 课才解 #1**，是有严谨的知识依赖顺序的：

| 悬疑编号 | 观察到的“反直觉”汇编现象 | 所在破案课节 | 涉及的核心底层机制 |
| :---: | :--- | :--- | :--- |
| **Mystery #3** | 只有 1 个 4 字节局部变量，为什么 `func()` 却要 `sub rsp, 18h`（或按大块分配）？ | **第 13–16 课（本系列）** | **16 字节栈对齐规则**、局部变量槽位排布、编译器填充与栈分配策略 |
| **Mystery #2** | 传递超过 4 个参数时，栈上多出的参数与空间是如何排布的？ | 第 26 课 | 寄存器传参溢出后的栈帧参数槽位约定 |
| **Mystery #1** | `main()` 明明没有局部变量、也没有传参，为什么一上来就 `sub rsp, 28h`（40 字节）？ | 第 30 课 | Windows x64 调用约定的 **32 字节 Shadow Space（`0x20`）+ 8 字节对齐（`0x08`）** |

面对一个陌生的编译器行为（尤其是没有编译器内部源码可读时），逆向工程师绝不会靠“死记硬背”或“瞎猜”，而是采用**科学控制变量实验法**。其核心推理闭环如下：

```mermaid
flowchart TD
    A["观察反常汇编: 1个int却分配24字节"] --> B["提出候选假设: 固定浪费? 16字节对齐? 调试填充?"]
    B --> C["设计控制变量实验: 依次修改为 1 / 2 / 4 / 5 个int"]
    C --> D["重新编译并反汇编: 记录每次 sub rsp 数值变化"]
    D --> E{"数值是否随变量增加线性每次加4?"}
    E -- "否: 保持不变直到跨过阈值后阶跃增加16" --> F["证实规律: 按16字节边界对齐且未满槽位可复用"]
    E -- "是: 每次严格加4" --> G["推翻对齐假设并重新排查编译选项"]
    F --> H["交叉验证平台差异: 对比 MSVC x64 与 Linux GCC"]
```

Part 1 的核心任务，就是先揭开最底层、最普适的第一重真相——**硬件与 ABI 强加给所有 x86-64 编译器的“16 字节栈对齐律”**，再结合指令对寄存器/标志位的底层影响，用本地 GCC + GDB 实验亲眼验证它！

---

## 二、核心真相一：x86-64 的 16 字节栈对齐律与指令状态剖析

### 2.1 为什么不能 `sub rsp, 4`？—— 从 `CALL` 压栈那一刻算起

在 x86-64 架构中，无论是 **Windows x64 ABI** 还是 **Linux/macOS 的 System V AMD64 ABI**，都写死了一条铁律：

> **16 字节栈对齐律**：在执行任何 `CALL` 指令**之前的一瞬间**，栈指针 `RSP` 的值必须是 **16 字节的整数倍**，即 `RSP % 16 == 0`（十六进制地址的最后一位必须是 `0`，例如 `0x7fffffffd240`）。

为什么 ABI 要如此苛刻？根本原因在于现代 x86-64 处理器内置了 **128 位（16 字节）SIMD 向量指令集（SSE / SSE2，例如 `MOVAPS` 指令）**。许多系统库函数（例如 `printf`、`memcpy` 或 Windows API）内部都会使用 `MOVAPS` 直接读写栈上的 16 字节对齐数据；如果 `RSP` 没有对齐到 16 字节边界，CPU 会直接抛出 **通用保护异常（General Protection Fault, `#GP`）** 导致程序当场崩溃！

现在，让我们用算术一步步追踪 `RSP` 末位十六进制数字的变化：

1. **调用前（`main` 即将执行 `call func`）**：
   `main` 已经保证了 `RSP` 16 字节对齐。假设此时 `RSP = 0x...0040`（末位为 **`0`**，`0x40 % 16 == 0`）。
2. **执行 `call func` 瞬间**：
   `CALL` 指令本质上等价于 `push <下一条指令地址 RIP>` + `jmp func`。由于 64 位地址占 **8 字节**，`RSP` 自动减去 `8`，变成 `0x...0038`（末位变成 **`8`**，`0x38 % 16 == 8`）。
3. **进入 `func` 的第一条指令**：
   此时栈天生处于**“差 8 字节就对齐”**的半对齐状态！为了在函数体内保持栈帧 16 字节对齐（以便后续万一需要调用子函数或满足栈展开表 `.pdata` 要求），编译器有两条完全不同的建帧路线：

- **路线 A：不保存 `RBP`，直接用 `RSP` 定位（Windows MSVC x64 默认风格，或 GCC `-fomit-frame-pointer`）**
  进入时 `RSP` 已经偏移了 `8` 字节（返回地址）。因此，`sub rsp, N` 中的 **`N` 必须满足 `(N + 8) % 16 == 0`**！
  换句话说，`N` 只能取以下离散的“奇数倍 8”序列：
  $$\text{合法的 } N \in \{ \texttt{0x08}\ (8),\ \texttt{0x18}\ (24),\ \texttt{0x28}\ (40),\ \texttt{0x38}\ (56),\ \dots \}$$
  - 为什么单单一个 `int`（4 字节）在 MSVC `/Od` 下不是 `sub rsp, 0x08`（8 字节）而是 `sub rsp, 0x18`（24 字节）？
    原因有两层：首先 `0x08` 和 `0x18` 都满足 `(+8) % 16 == 0` 的 16 字节对齐要求；其次在无优化调试编译下，MSVC 往往会在局部槽位之外额外保留对齐/内部临时空间（或 16 字节局部槽位块 + 8 字节对齐补齐，合计 `16 + 8 = 24 = 0x18` 字节）。而在更复杂的多变量实验（下一课 Part 2 会继续展开）中，你会发现继续往里塞 1–2 个 `int` 时，这个 `0x18` 根本不需要扩大！
- **路线 B：先 `push rbp; mov rbp, rsp` 建立帧指针（Linux GCC `-O0` 默认风格）**
  - 进入时 `CALL` 压入返回地址（-8 字节，`RSP` 末位为 `8`）；
  - 第一条 `push rbp` 又压入 8 字节的旧 `RBP`（再 -8 字节，`RSP` 末位重新回到 **`0`**，已经 16 字节对齐！）；
  - 因此，接下来 `sub rsp, N` 中的 **`N` 必须是 16 的整数倍**：
    $$\text{合法的 } N \in \{ \texttt{0x00}\ (0),\ \texttt{0x10}\ (16),\ \texttt{0x20}\ (32),\ \texttt{0x30}\ (48),\ \dots \}$$
  - 所以一个 4 字节 `int` 哪怕禁用 Red Zone，也会一次性被向上取整分配 **`sub rsp, 0x10`（16 字节）**，绝不会出现 `sub rsp, 0x04`！

### 2.2 逐条指令追踪：栈帧 ASCII 图、标志位变化与寄存器位宽陷阱

为了彻底看清 `func()` 每一步究竟改变了 CPU 和内存的哪些状态，我们以路线 A（类 MSVC 无 `RBP` 模式，`sub rsp, 18h`）为例，假设调用前 `RSP = 0x00007FF0_00001040`，且进入 `func` 前 `RAX = 0x11223344_55667788`（故意填入非零高位脏数据）：

```text
[ 步骤 0: main 中刚执行完 call func，进入 func 第一条指令前 ]
高地址
  +-----------------------------------------------+
  | ... main() 的栈帧内容 ...                      |  0x...1040  <-- CALL 前 RSP (16B对齐, 末位0)
  +-----------------------------------------------+
  | 返回地址 Return Address (8 字节)               |  0x...1038  <-- 当前 RSP (末位8, 差8B对齐)
  +-----------------------------------------------+
低地址

[ 步骤 1: 执行 sub rsp, 18h  (0x...1038 - 0x18 = 0x...1020) ]
  - RSP 变化: 0x...1038 -> 0x...1020 (末位为0, 重新满足16字节对齐!)
  - 标志位 RFLAGS: SUB 是算术指令，会更新 ZF/SF/CF/OF/PF/AF!
    (此处结果为正且无借位无溢出 -> ZF=0, SF=0, CF=0, OF=0)

高地址
  +-----------------------------------------------+
  | 返回地址 Return Address (8 字节)               |  0x...1038
  +-----------------------------------------------+
  | [rsp+0x10 .. rsp+0x17] 8 字节未用/填充区       |  0x...1030  \
  +-----------------------------------------------+               |
  | [rsp+0x08 .. rsp+0x0F] 8 字节未用/填充区       |  0x...1028   |-- 共 0x18 (24 字节)
  +-----------------------------------------------+               |
  | [rsp+0x04 .. rsp+0x07] 4 字节未用/填充区       |  0x...1024   |
  +-----------------------------------------------+               |
  | [rsp+0x00 .. rsp+0x03] 4 字节局部槽位 (脏数据) |  0x...1020  /  <-- 当前 RSP (16B对齐)
  +-----------------------------------------------+
低地址

[ 步骤 2: 执行 mov dword ptr [rsp], 0BEEFh ]
  - 内存写入: 小端序 (Little-Endian) 写入 4 字节: EF BE 00 00
  - 标志位 RFLAGS: MOV 绝不修改任何标志位 (ZF/SF/CF/OF 全部保持不变!)

  地址 0x...1020  0x...1021  0x...1022  0x...1023
       +--------+  +--------+  +--------+  +--------+
       |  0xEF  |  |  0xBE  |  |  0x00  |  |  0x00  |   <-- int i = 0x0000BEEF
       +--------+  +--------+  +--------+  +--------+
         低字节                              高字节

[ 步骤 3: 执行 mov eax, dword ptr [rsp] ]
  - 寄存器变化 (极其重要! 32位写操作触发 x86-64 自动零扩展!):
    执行前 RAX: | 11 22 33 44 | 55 66 77 88 |
                |<-- 高32位 ->|<--- EAX --->|
    执行后 RAX: | 00 00 00 00 | 00 00 BE EF |  <-- 高32位自动清零!
                |<-- 自动归零 >|<--- EAX --->|
                              |     |<--AX->|
                                       |<AL>| (0xEF)
  - 标志位 RFLAGS: 依然完全不变!

[ 步骤 4: 执行 add rsp, 18h  (0x...1020 + 0x18 = 0x...1038) ]
  - RSP 恢复指向返回地址 0x...1038 (注意: 内存中的 EF BE 00 00 并未被擦除, 只是逻辑上失效!)
  - 标志位 RFLAGS: ADD 是算术指令，再次更新 ZF/SF/CF/OF (此处均置 0)

[ 步骤 5: 执行 ret ]
  - 从 [rsp] 弹出 8 字节返回地址写入 RIP，RSP 再 +8 回到 0x...1040
  - 标志位 RFLAGS: RET 不修改标志位
```

请特别留意步骤 3 中的 **64/32/16/8 位寄存器别名写入差异**，这是初学者在逆向时最容易踩坑的硬件特性之一：

```text
63                              31              15       7       0
+-------------------------------+---------------+--------+-------+
|         RAX 高 32 位           |   EAX 高16位  |   AH   |  AL   |
+-------------------------------+---------------+--------+-------+
|                               |<------------- EAX ------------>|  写入 EAX -> 高 32 位全部清零!
|                                               |<----- AX ----->|  写入 AX  -> 高 48 位保持原值不变!
|                                                        |<- AL ->| 写入 AL  -> 高 56 位保持原值不变!
|<----------------------------- RAX ---------------------------->|  写入 RAX -> 覆盖全部 64 位
```

> [!TIP]
> **逆向视角衔接（IDA Pro / Ghidra 反编译还原）**：当你在 IDA Pro 或 Ghidra 中看到一个函数开头是 `sub rsp, 0x18`，千万不要下意识认为源码里声明了 24 字节的数组或 6 个 `int`！你必须结合函数体内实际访问的内存偏移（例如只访问了 `[rsp+0x0]` 到 `[rsp+0x3]`，共 4 字节）来判断真正的局部变量大小。其余未被引用的字节属于 **对齐填充（Alignment Padding）** 或 **编译器预留槽位**，反编译器（Hex-Rays / Ghidra Decompiler）会自动把它们折叠忽略，只还原出 `int v1 = 0xBEEF;`。

---

## 三、本地实操复现：用 GCC + Objdump + GDB 亲手做控制变量实验

为了让你不依赖 Visual Studio 也能在 Linux 终端里亲眼验证上述所有规律，我们编写一个包含 **1 个、2 个、4 个、5 个 `int` 局部变量** 的控制变量实验程序 `exp_part1.c`，并在三种不同编译条件下对比反汇编与 GDB 运行态内存！

### 3.1 准备完整可复现的 C 实验源码

将以下代码保存为 `exp_part1.c`：

```c
// exp_part1.c —— 局部变量栈分配“阶跃规律”控制变量实验
#include <stdio.h>

// 实验组 1：仅 1 个 int（理论需要 4 字节）
int func_1_int(void) {
    int a = 0xbeef;             // 4 字节局部变量
    return a;                   // 返回给调用者（EAX）
}

// 实验组 2：2 个 int（理论需要 8 字节）
int func_2_ints(void) {
    int a = 0x1111;             // 第 1 个 4 字节局部变量
    int b = 0x2222;             // 第 2 个 4 字节局部变量
    return a + b;
}

// 实验组 3：4 个 int（理论刚好填满 16 字节）
int func_4_ints(void) {
    int a = 1;                  // 4 字节
    int b = 2;                  // 4 字节
    int c = 3;                  // 4 字节
    int d = 4;                  // 4 字节（累计 16 字节）
    return a + b + c + d;
}

// 实验组 4：5 个 int（理论需要 20 字节，刚好跨过 16 字节边界！）
int func_5_ints(void) {
    int a = 1;
    int b = 2;
    int c = 3;
    int d = 4;
    int e = 5;                  // 第 5 个 int，触发新的一级 16 字节对齐阶跃
    return a + b + c + d + e;
}

int main(void) {
    int r1 = func_1_int();
    int r2 = func_2_ints();
    int r4 = func_4_ints();
    int r5 = func_5_ints();
    printf("r1=0x%x r2=0x%x r4=%d r5=%d\n", r1, r2, r4, r5);
    return 0;
}
```

### 3.2 编译并对比三种模式的 Intel 语法反汇编

在 Linux 终端运行以下命令（这里用 `-fno-stack-protector` 暂时关闭栈保护 Cookie，以便纯净观察局部变量本身；栈保护的影响我们将在下一课详细剖析）：

```bash
# 1) 默认模式（Linux System V ABI 默认开启 128 字节 Red Zone）
gcc -O0 -g -fno-stack-protector exp_part1.c -o exp_part1_default
objdump -d -M intel exp_part1_default | awk '/<func_1_int>:/,/^$/'

# 2) 禁用红区，保留 RBP 帧指针（清晰观察 16 字节阶跃）
gcc -O0 -g -mno-red-zone -fno-stack-protector exp_part1.c -o exp_part1_nored
for fn in func_1_int func_2_ints func_4_ints func_5_ints; do
    objdump -d -M intel exp_part1_nored | awk "/<$fn>:/,/^$/"
done

# 3) 运行程序验证逻辑输出
./exp_part1_nored
```

**实测运行结果**：

```text
r1=0xbeef r2=0x3333 r4=10 r5=15
```

#### 观察 A：为什么默认编译下的 `func_1_int` 根本没有 `sub rsp`？（Linux Red Zone 现象）

```nasm
0000000000001149 <func_1_int>:
    1149:   f3 0f 1e fa             endbr64                         ; Intel CET 间接跳转保护标记（可忽略）
    114d:   55                      push   rbp                      ; 保存调用者 RBP，RSP 减 8 后回到 16B 对齐
    114e:   48 89 e5                mov    rbp,rsp                  ; 建立当前栈帧基准 RBP = RSP
    1151:   c7 45 fc ef be 00 00    mov    DWORD PTR [rbp-0x4],0xbeef ; 直接向 RSP 下方的红区写入 0xbeef！
    1158:   8b 45 fc                mov    eax,DWORD PTR [rbp-0x4]  ; 读入 EAX 作为返回值（清零 RAX 高 32 位）
    115b:   5d                      pop    rbp                      ; 恢复调用者 RBP
    115c:   c3                      ret                             ; 返回调用者
```

注意看！这里甚至**连一条 `sub rsp` 都没有**，程序竟然直接把数据写进了 `[rbp-0x4]`（也就是低于当前 `RSP` 指针 4 字节的地方）！这正是 **Linux System V AMD64 ABI** 赋予叶函数的特权——**128 字节红区（Red Zone）**：操作系统内核和信号处理程序承诺绝不会破坏 `[rsp-1]` 到 `[rsp-128]` 的内存，所以只要你的函数不调用别的函数且局部变量不超过 128 字节，GCC 干脆省掉 `sub rsp` 和 `add rsp` 两条指令！

而在 **Windows x64 ABI** 下，**完全没有红区**（硬件中断/异常处理随时可能压栈覆盖 `[rsp]` 以下的内存），所以 MSVC 无论函数多小，只要用到了栈内存，就必须先 `sub rsp` 显式声明领地！

#### 观察 B：禁用红区后，亲眼见证“16 字节阶梯式分配”！

加上 `-mno-red-zone` 后，四个函数的真实反汇编结果如下（请死死盯住每个函数的 `sub rsp, ...`）：

```nasm
; === 1 个 int（需 4 字节） -> sub rsp, 0x10（16 字节） ===
0000000000001149 <func_1_int>:
    1149:   endbr64
    114d:   push   rbp                        ; RSP - 8（对齐到 16B）
    114e:   mov    rbp,rsp                    ; RBP = RSP
    1151:   sub    rsp,0x10                   ; 分配 16 字节栈空间（仅用了顶部 4 字节！）
    1155:   mov    DWORD PTR [rbp-0x4],0xbeef ; a 存放在 [rbp-0x4 .. rbp-0x1]
    115c:   mov    eax,DWORD PTR [rbp-0x4]    ; 返回值存入 EAX
    115f:   leave                             ; 等价于 mov rsp, rbp; pop rbp（释放栈帧）
    1160:   ret

; === 2 个 int（需 8 字节） -> 依然是 sub rsp, 0x10（16 字节）！ ===
0000000000001161 <func_2_ints>:
    1161:   endbr64
    1165:   push   rbp
    1166:   mov    rbp,rsp
    1169:   sub    rsp,0x10                   ; 仍是 16 字节！直接复用原先空余槽位
    116d:   mov    DWORD PTR [rbp-0x4],0x1111 ; a -> [rbp-0x4]
    1174:   mov    DWORD PTR [rbp-0x8],0x2222 ; b -> [rbp-0x8]
    117b:   mov    edx,DWORD PTR [rbp-0x4]    ; edx = a
    117e:   mov    eax,DWORD PTR [rbp-0x8]    ; eax = b
    1181:   add    eax,edx                    ; eax = a + b（更新 ZF/SF/CF/OF）
    1183:   leave
    1184:   ret

; === 4 个 int（需 16 字节） -> 依然是 sub rsp, 0x10（16 字节刚好塞满！） ===
0000000000001185 <func_4_ints>:
    1185:   endbr64
    1189:   push   rbp
    118a:   mov    rbp,rsp
    118d:   sub    rsp,0x10                   ; 4×4 = 16 字节，刚好填满整个 16B 区块
    1191:   mov    DWORD PTR [rbp-0x4],0x1    ; a -> [rbp-0x4]
    1198:   mov    DWORD PTR [rbp-0x8],0x2    ; b -> [rbp-0x8]
    119f:   mov    DWORD PTR [rbp-0xc],0x3    ; c -> [rbp-0xc]
    11a6:   mov    DWORD PTR [rbp-0x10],0x4   ; d -> [rbp-0x10]（已抵当前 RSP 底部！）
    ; ...（相加求和指令略，完整指令见下方 func_5_ints 相同结构）...
    11bf:   leave
    11c0:   ret

; === 5 个 int（需 20 字节） -> 瞬间跃升为 sub rsp, 0x20（32 字节）！ ===
00000000000011c1 <func_5_ints>:
    11c1:   endbr64
    11c5:   push   rbp
    11c6:   mov    rbp,rsp
    11c9:   sub    rsp,0x20                   ; 20 字节超出 16B，直接向上对齐跳到 32 字节！
    11cd:   mov    DWORD PTR [rbp-0x4],0x1    ; a -> [rbp-0x4]
    11d4:   mov    DWORD PTR [rbp-0x8],0x2    ; b -> [rbp-0x8]
    11db:   mov    DWORD PTR [rbp-0xc],0x3    ; c -> [rbp-0xc]
    11e2:   mov    DWORD PTR [rbp-0x10],0x4   ; d -> [rbp-0x10]
    11e9:   mov    DWORD PTR [rbp-0x14],0x5   ; e -> [rbp-0x14]（多出 12 字节尾部对齐空间）
    11f0:   mov    edx,DWORD PTR [rbp-0x4]    ; edx = a
    11f3:   mov    eax,DWORD PTR [rbp-0x8]    ; eax = b
    11f6:   add    edx,eax                    ; edx = a + b
    11f8:   mov    eax,DWORD PTR [rbp-0xc]    ; eax = c
    11fb:   add    edx,eax                    ; edx = a + b + c
    11fd:   mov    eax,DWORD PTR [rbp-0x10]   ; eax = d
    1200:   add    edx,eax                    ; edx = a + b + c + d
    1202:   mov    eax,DWORD PTR [rbp-0x14]   ; eax = e
    1205:   add    eax,edx                    ; eax = a + b + c + d + e
    1207:   leave                             ; mov rsp, rbp; pop rbp
    1208:   ret
```

#### 观察 C：在 Linux 上亲手复现出 MSVC 式的 `sub rsp, 0x18`！

如果你想在 Linux GCC 下亲眼看到和 Windows MSVC 一模一样的 `sub rsp, 0x18`（24 字节），只需要同时满足两个条件：**去掉 `RBP` 帧指针（`-fomit-frame-pointer`）** 且 **调用一个要求严格 16 字节对齐的外部函数（如 `printf`）**：

```c
// exp_align2.c —— 在 Linux GCC 下复现 sub rsp, 0x18
#include <stdio.h>

int caller_printf(void) {
    int a = 0xbeef;             // 4 字节局部变量
    printf("0x%x\n", a);        // 调用外部库函数，强制触发 16 字节栈对齐
    return a;
}

int main(void) { return caller_printf(); }
```

使用 `gcc -O0 -g -mno-red-zone -fomit-frame-pointer -fno-stack-protector exp_align2.c -o exp_align2` 编译后反汇编：

```nasm
0000000000001149 <caller_printf>:
    1149:   endbr64
    114d:   sub    rsp,0x18                  ; 看！精准出现 sub rsp, 0x18（8B返回地址 + 24B = 32B，16B对齐！）
    1151:   mov    DWORD PTR [rsp+0xc],0xbeef ; 将局部变量 a 存入 [rsp+0xc]
    1159:   mov    eax,DWORD PTR [rsp+0xc]   ; 读出 a 到 eax
    115d:   mov    esi,eax                   ; System V 第 2 参数 -> ESI（对应 printf 的 %x）
    115f:   lea    rax,[rip+0xe9e]           ; 加载格式化字符串 "0x%x\n" 的地址
    1166:   mov    rdi,rax                   ; System V 第 1 参数 -> RDI（格式串指针）
    1169:   mov    eax,0x0                   ; 变参函数约定：AL=0 表示本次调用使用 0 个 XMM 浮点寄存器
    116e:   call   1050 <printf@plt>         ; 调用 printf 时，RSP 严格 16 字节对齐！
    1173:   mov    eax,DWORD PTR [rsp+0xc]   ; 再次读出 a 作为返回值
    1177:   add    rsp,0x18                  ; 释放 24 字节栈帧
    117b:   ret                              ; 返回
```

> [!TIP]
> **逆向视角衔接（跨平台调用约定速辨）**：对比上面的 `caller_printf` 与 Windows x64 代码，你可以一眼看出两大平台的核心区别：
> - **Linux System V AMD64**：前 6 个整数参数依次放进 **`RDI`、`RSI`、`RDX`、`RCX`、`R8`、`R9`**，无需 Shadow Space，因此 `sub rsp, 0x18` 仅用于存放局部变量与 16 字节对齐；
> - **Windows x64**：前 4 个整数参数依次放进 **`RCX`、`RDX`、`R8`、`R9`**，且调用任何函数前必须在栈顶预留 32 字节（`0x20`）Shadow Space，所以哪怕是同样调用 `printf` 的函数，Windows 下最少也要 `sub rsp, 0x28`（无局部变量）或 `sub rsp, 0x38`（含局部变量）。

### 3.3 Intel 语法与 AT&T 语法快速对照

如果你在使用 Linux 原生 `objdump -d`（未加 `-M intel`）或默认 GDB 时看到 `%` 和 `$`，不要慌，同一段 `func_1_int` 的两种语法一一对应如下：

| 对比维度 | Intel 语法（OST2 / IDA / WinDbg / x64dbg 默认） | AT&T 语法（GNU `objdump` / GAS 默认） |
| :--- | :--- | :--- |
| **操作数顺序** | **`目标, 源`**（`dest, src`） | **`源, 目标`**（`src, dest`） |
| **寄存器与立即数** | 无前缀：`rsp`, `0x10`（或 `10h`） | 寄存器加 `%`，立即数加 `$`：`%rsp`, `$0x10` |
| **操作数宽度标识** | 内存处写 `DWORD PTR` | 指令助记符加后缀 `b/w/l/q`（如 `movl`） |
| **内存间接寻址** | `[rbp-0x4]` | `-0x4(%rbp)` |
| **本课核心示例** | `sub rsp, 0x10` / `mov DWORD PTR [rbp-0x4], 0xbeef` | `sub $0x10, %rsp` / `movl $0xbeef, -0x4(%rbp)` |

### 3.4 GDB 动态实操验证：亲眼盯紧 `RSP` 末位、小端序与 `RAX` 高 32 位清零

在终端运行以下批处理 GDB 命令，单步穿过 `func_1_int` 的序言与赋值语句：

```bash
gdb -batch -ex "set disassembly-flavor intel" \
  -ex "b *func_1_int+4" \
  -ex "run" \
  -ex "p/x \$rsp" \
  -ex "ni" -ex "ni" -ex "ni" \
  -ex "info registers rsp rbp rax eflags" \
  -ex "ni" \
  -ex "x/4wx \$rsp" \
  -ex "x/16bx \$rsp" \
  -ex "set \$rax = 0x1122334455667788" \
  -ex "ni" \
  -ex "info registers rax" \
  ./exp_part1_nored
```

**实测调试输出（关键行解析）**：

```text
Breakpoint 1, 0x000055555555514d in func_1_int () at exp_part1.c:3
$1 = 0x7fffffffd238              <-- [1] CALL 刚压入 8 字节返回地址，RSP 末位恰好是 8！

# 连续单步执行 push rbp -> mov rbp, rsp -> sub rsp, 0x10 后：
rsp            0x7fffffffd220    <-- [2] 0x...d238 - 8(rbp) - 0x10(locals) = 0x...d220（末位 0，16B 对齐！）
rbp            0x7fffffffd230    <--     帧指针指向保存旧 RBP 的位置
rax            0x555555555209
eflags         0x202             [ IF ]  <-- SUB 执行后更新了标志位（ZF=0, SF=0, CF=0, OF=0）

# 单步执行 mov DWORD PTR [rbp-0x4], 0xbeef 后检查栈上全部 16 字节：
0x7fffffffd220: 0x00000000  0x00000000  0x00000000  0x0000beef  <-- 仅最高 4 字节被写入
0x7fffffffd220: 0x00 0x00 0x00 0x00 0x00 0x00 0x00 0x00
0x7fffffffd228: 0x00 0x00 0x00 0x00 0xef 0xbe 0x00 0x00         <-- [3] 小端序存储：EF BE 00 00

# 人为把 RAX 污染成 0x1122334455667788，再单步执行 mov eax, DWORD PTR [rbp-0x4]：
rax            0xbeef            48879  <-- [4] 32 位写入 EAX 后，高 32 位 0x11223344 被硬件瞬间清零！
```

> [!WARNING]
> **常见坑点与避坑指南**：
> 1. **切勿按“总字节数 ÷ 4”倒推变量个数**：看到 `sub rsp, 0x18` 或 `sub rsp, 0x20` 时，绝不能直接断言源码里有 6 个或 8 个 `int`——大量字节可能只是 16 字节对齐空洞或编译器预留区。
> 2. **警惕 Linux 叶函数的“隐身栈帧”**：在 Linux x86-64 下逆向时，如果你看到一个叶函数没有 `sub rsp`，却在读写 `[rbp-0x4]`、`[rsp-0x10]`，不要误以为这是栈越界漏洞！那是完全合法的 **128 字节 Red Zone** 局部变量访问。
> 3. **小心 `ADD/SUB RSP` 的延迟释放幻觉**：函数结尾执行 `add rsp, 0x18` 或 `leave` 只是移动指针，**不会把栈内存清零**！你在调试器里往低地址看，旧的 `0xdeadbeef` 依然留在内存里，直到下一次函数调用把它覆盖（这也是“未初始化局部栈变量信息泄露漏洞”的物理根源）。

---

## 课后动手小练习

### 练习 1：快速口算对齐后的栈分配值
假设你在分析一段 **Windows x64** 二进制程序，某叶函数开头**没有** `push rbp`，而是直接使用 `RSP` 管理栈帧，其开头指令为 `sub rsp, X`。下列哪几个十六进制数可能是符合 16 字节对齐规则的 `X`？
- A. `0x04`
- B. `0x08`
- C. `0x10`
- D. `0x18`
- E. `0x28`

<details><summary>点击查看参考答案与解析</summary>

**答案：B（`0x08`）、D（`0x18`）、E（`0x28`）**。

**解析**：
- 执行 `CALL` 指令前，调用者保证 `RSP % 16 == 0`。
- `CALL` 指令自动压入 8 字节返回地址，因此刚进入被调用函数时 `RSP % 16 == 8`。
- 因为该函数没有执行 `push rbp`（未再减 8），所以 `sub rsp, X` 必须满足 `(X + 8) % 16 == 0`，即 `X` 除以 16 余 8：
  - `0x04 + 8 = 0x0C`（12，不是 16 的倍数 ❌）
  - `0x08 + 8 = 0x10`（16，对齐 ✅）
  - `0x10 + 8 = 0x18`（24，不是 16 的倍数 ❌——这是有 `push rbp` 时才会出现的数字）
  - `0x18 + 8 = 0x20`（32，对齐 ✅）
  - `0x28 + 8 = 0x30`（48，对齐 ✅）

</details>

### 练习 2：寄存器 32 位 vs 16 位写入追踪
假设当前 `RAX = 0xAABBCCDD_11223344`，栈地址 `[rbp-0x4]` 处以小端序存放着 4 字节 `EF BE 00 00`（即 `0x0000BEEF`）。请分别写出下面两条互不相关的指令执行完毕后，**完整 64 位 `RAX`** 的值以及 `ZF` 标志位是否会被改变：
1. `mov eax, dword ptr [rbp-0x4]`
2. `mov ax, word ptr [rbp-0x4]`

<details><summary>点击查看参考答案与解析</summary>

**答案**：
1. 执行 `mov eax, dword ptr [rbp-0x4]` 后：`RAX = 0x00000000_0000BEEF`，`ZF` **不变**。
2. 执行 `mov ax, word ptr [rbp-0x4]` 后：`RAX = 0xAABBCCDD_1122BEEF`，`ZF` **不变**。

**解析**：
- 在 x86-64 架构中，写入 **32 位寄存器**（`EAX`）会由硬件自动零扩展至整个 64 位寄存器（高 32 位 `0xAABBCCDD` 被彻底清零）。
- 为了向后兼容 16 位/8 位旧软件，写入 **16 位寄存器**（`AX`）或 **8 位寄存器**（`AL`/`AH`）时，高 48 位（或高 56 位）**原封不动保留**，因此仅低 16 位从 `0x3344` 变为 `0xBEEF`。
- `MOV` 指令属于纯数据传送指令，无论操作数是否为 0，都**绝对不会修改 `RFLAGS` 中的任何标志位**。

</details>

### 练习 3：动手扩展控制变量实验
请将本文中的 `exp_part1.c` 复制到本地 `/tmp/test_my_stack.c`，新增一个包含 **9 个 `int`** 的函数 `func_9_ints()`，使用 `gcc -O0 -mno-red-zone -fno-stack-protector` 编译并用 `objdump -d -M intel` 预测和验证：
1. 它的 `sub rsp` 数值会是多少？
2. 栈底最后 1 个变量距离 `RBP` 的偏移是多少？末尾还剩下多少字节未使用的对齐空间？

<details><summary>点击查看参考答案与解析</summary>

**答案**：
1. `sub rsp, 0x30`（十进制 48 字节）。
2. 第 9 个 `int` 的偏移是 `[rbp-0x24]`（即 `-36`），从 `[rbp-0x25]` 到 `[rbp-0x30]` 末尾剩余 **12 字节**对齐填充空间。

**推导验证**：
- 9 个 `int` 共需 $9 \times 4 = 36$ 字节（`0x24`）。
- 由于函数开头已有 `push rbp`，`RSP` 在 `sub rsp` 前已 16 字节对齐，因此所需字节数须向上取整到 16 的倍数：
  $$\lceil 36 / 16 \rceil \times 16 = 3 \times 16 = 48 = \texttt{0x30}$$
- 48 字节减去实际占用的 36 字节，剩余 12 字节尾部填充空间；这意味如果你再新增 1～3 个 `int`（第 10、11、12 个），`sub rsp, 0x30` 都不会继续增长！

复现命令参考：
```bash
gcc -O0 -mno-red-zone -fno-stack-protector /tmp/test_my_stack.c -o /tmp/test_my_stack
objdump -d -M intel /tmp/test_my_stack | awk '/<func_9_ints>:/,/^$/'
rm -f /tmp/test_my_stack /tmp/test_my_stack.c
```

</details>

<!-- NEXT_STEP_NAV_START -->
---

> ⬅️ 上一课：[`SingleLocalVariable.c` 逐行精讲与栈帧生命周期剖析](./12-local-variables-singlelocalvariable-c-explanation-architec.md) ｜ 📖 [本课目录](./README.md) ｜ ➡️ 下一课：[局部变量悬疑清单 #3 揭秘（下）：混合类型自然对齐、栈空洞与多变量栈帧布局](./14-local-variables-mystery-listery-3-solved-part-2-architectu.md)
