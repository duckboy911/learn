# 寄存器使用约定与 ABI 契约（Register Conventions - Architecture 1001: x86-64 Assembly）

> 📍 **当前位置**：[首页](../../README.md) › [🧭 通关向导](../../LEARNING-PATH.md) › [阶段 2](../README.md) › [2.1 x86-64 汇编主课（OST2 Arch1001）](./README.md) › 第 4 / 69 课

> | 项目 | 内容 |
> | :--- | :--- |
> | **所属阶段** | [阶段 2：汇编入门（x86-64 主线 & ARM 选修）](../README.md) |
> | **所属课程** | [2.1 x86-64 汇编主课 — OST2 Architecture 1001](./README.md)（第 4 / 69 课） |
> | **原视频 / 课程直达** | [YouTube 原视频](https://www.youtube.com/watch?v=iZbPmQJXqL8&list=PLUFkSN0XLZ-m9B0DhHjkXd8foIMuZO1Gd&index=4) ｜ [OST2 官方免费课程页（无广告+小测）](https://ost2.fyi/Arch1001) |
> | **时长 / 章节范围** | 1:56（寄存器基础模块：Intel 推荐寄存器惯例与调用约定前瞻） |
> | **前置知识** | [第 3 课：x86-64 通用寄存器详解](./03-x86-64-general-purpose-registers-architecture-1001-x86-64.md)、函数调用与参数/返回值概念 |
> | **资料溯源与严谨度** | 基于本集原视频元数据、Intel SDM 规范、System V AMD64 ABI 及 Microsoft x64 ABI 官方文档编写，原课程测验与逐帧细节请对照原视频与 [ost2.fyi/Arch1001](https://ost2.fyi/Arch1001) |

## 本节学习目标

完成本课学习后，你应当能够独立做到以下 5 点：

1. **分清“硬件约束”与“软件约定”**：理解为什么 16 个寄存器虽叫“通用寄存器”，在真实指令和跨函数调用中却有明确的职责分工。
2. **熟记传统 8 个寄存器的经典惯例**：掌握 `RAX`、`RBX`、`RCX`、`RDX`、`RSI`、`RDI`、`RSP`、`RBP` 的历史用途以及哪些 x86-64 指令会隐式绑定它们。
3. **透彻掌握易失与非易失寄存器的保存契约**：清楚 **Caller-Saved（易失 / 调用者保存）** 与 **Callee-Saved（非易失 / 被调用者保存）** 的分工逻辑及栈上保存/恢复过程。
4. **精准区分两大 64 位主流调用约定**：能脱口而出 **Windows x64（`RCX/RDX/R8/R9` + 32 字节 Shadow Space）** 与 **Linux System V AMD64（`RDI/RSI/RDX/RCX/R8/R9` + 128 字节 Red Zone）** 在传参、保护列表和栈布局上的核心差异。
5. **同台编译实测两种 ABI 的真实反汇编**：能使用 Linux 上的 `gcc`（通过 `sysv_abi` 与 `ms_abi` 属性）亲自编译出两种约定的机器码并逐行解读其差异。

## 核心英文术语对照表

| 英文术语 | 中文含义 | 本课核心理解 |
| :--- | :--- | :--- |
| **Register Convention** | 寄存器使用约定 | CPU 厂商推荐以及操作系统/编译器共同遵守的寄存器职责分工规则 |
| **Application Binary Interface (ABI)** | 应用程序二进制接口 | 规定不同编译单元与系统库之间如何在机器码层面传参、返回值、对齐栈和保存寄存器的二进制合同 |
| **Calling Convention** | 调用约定 | ABI 中专门针对函数调用参数传递、栈清理和寄存器保护的子规范 |
| **Caller** | 调用者（主调函数） | 发起 `call` 指令去调用其他函数的那一方（例如 `main` 调用 `printf` 中的 `main`） |
| **Callee** | 被调用者（被调函数） | 被 `call` 跳转进去执行、最后通过 `ret` 返回的那一方（例如被调用的 `printf`） |
| **Volatile / Caller-Saved Register** | 易失 / 调用者保存寄存器 | 被调用者可以随意覆写的“草稿纸”寄存器；若调用者想保留其值，必须在 `call` 之前自行保存 |
| **Non-Volatile / Callee-Saved Register** | 非易失 / 被调用者保存寄存器 | 跨越函数调用必须保持原值的寄存器；若被调用者想借用，必须在入口压栈保存、返回前出栈恢复 |
| **Return Value Register** | 返回值寄存器 | 约定用于存放函数返回结果的寄存器，x86-64 下整数与指针返回值统一放在 `RAX` |
| **Stack Frame** | 栈帧 | 每个正在执行的函数在调用栈上独占的一块内存区域，存放返回地址、保存的寄存器与局部变量 |
| **Shadow Space (Home Space)** | 影子空间（预留区） | Windows x64 强制要求调用者在栈上为前 4 个寄存器参数预留的 **32 字节（`0x20`）** 空间 |
| **Red Zone** | 红区 | System V AMD64（Linux/macOS）允许叶子函数不移动 `RSP` 直接使用的栈顶下方 **128 字节** 安全区 |
| **Function Prologue / Epilogue** | 函数序言 / 函数尾声 | 函数开头保存非易失寄存器与开辟栈帧的代码段（序言），以及结尾恢复寄存器与退栈的代码段（尾声） |

---

## 一、既然叫“通用寄存器”，为什么还要讲“约定”？

上一课我们学到，x86-64 拥有 16 个 64 位通用寄存器（`RAX`–`RSP`、`R8`–`R15`）。很多初学者紧接着就会问：**既然硬件允许我把一个整数随便放进 `RBX` 或者 `R12` 做加法，为什么还要死记硬背“寄存器约定（Register Conventions）”？**

设想一个极其现实的工程场景：你用 GCC 写了一个主函数 `main()`，里面调用了操作系统提供的标准库函数 `printf()`（由别人的编译器在半年前提前编译好放进 `libc.so` 或 `ucrtbase.dll`）。整个 CPU 核心里**只有这一套 16 个物理寄存器**，你的 `main()` 和系统库 `printf()` 必须共用它们！如果没有一份白纸黑字的“交通规则”，就会立刻出现三个灾难性问题：

1. **参数放哪儿？** `main()` 把字符串指针塞进了 `RBX`，结果 `printf()` 傻傻地跑去 `RDI` 里找参数，直接触发空指针崩溃。
2. **返回值去哪拿？** `printf()` 辛辛苦苦算完打印字符数放进了 `RCX`，结果 `main()` 跑去读 `RAX`，拿到一堆垃圾数。
3. **谁动了我的数据？** `main()` 好不容易算出的循环变量存在 `R12` 里，调了一下 `printf()`，回来发现 `R12` 被 `printf()` 顺手清零覆盖了，整个程序陷入死循环！

为了解决这些协作冲突，x86-64 世界形成了**两层互相叠加的寄存器约定**：

```mermaid
flowchart LR
    ROOT["x86-64 寄存器使用约定"]
    L1["第一层：硬件与 Intel 指令级惯例"]
    L2["第二层：操作系统与编译器 ABI 调用约定"]
    H1["隐式操作数绑定：如 RSP 管栈、RCX 管循环计数、RDX:RAX 管乘除"]
    H2["历史助记命名：Accumulator / Counter / Source Index 等"]
    S1["参数传递与返回值规则：RAX 放返回值，按平台顺序传参"]
    S2["寄存器保护契约：Volatile 易失 vs Non-Volatile 非易失"]

    ROOT --> L1
    ROOT --> L2
    L1 --> H1
    L1 --> H2
    L2 --> S1
    L2 --> S2
```

> 虽然本课程后面的第 27 课还会专门深入剖析各类调用约定，但在你学第一条汇编指令（第 5 课 `NOP`）之前，先在脑中建立“寄存器分工图谱”，后面看任何反汇编代码都会有种“开天眼”的通透感。

---

## 二、第一层约定：历史命名与 Intel 指令级惯例

虽然现代编译器可以在大部分算术指令（如 `add`、`sub`、`mov`）里自由挑选任意寄存器，但 Intel 官方架构手册（Intel SDM）与多条 x86 经典指令**在硬件电路层面仍然对特定传统寄存器存在隐式偏爱或强制绑定**。

下表汇总了全部 16 个通用寄存器的历史身份、硬件强制绑定指令以及在现代逆向中最常扮演的角色：

| 寄存器 | 历史英文全称 | 硬件/指令级隐式绑定场景（不可替换） | 现代软件与逆向高频角色 |
| :---: | :--- | :--- | :--- |
| **`RAX`** | **A**ccumulator（累加器） | `MUL`/`IMUL`/`DIV`/`IDIV` 隐式存放被乘数/商与低 64 位积；`CPUID`/`SYSCALL` 传功能号/系统调用号 | **几乎所有平台统一的整数/指针返回值寄存器**；也是最常用的临时运算累加器 |
| **`RBX`** | **B**ase（基址寄存器） | `CPUID` 返回厂商信息；`XLATB` 查表基址 | 跨函数调用长期存活的局部变量或结构体基址指针（非易失） |
| **`RCX`** | **C**ounter（计数器） | `LOOP` 指令隐式递减；`REP MOVS`/`REP STOS` 串操作隐式计数；可变位移 `shl rax, cl` **强制用 `CL`** | 循环计数器；Windows x64 **第 1 参数** / Linux **第 4 参数** |
| **`RDX`** | **D**ata（数据寄存器） | 配合 `RAX` 构成 128 位对 `RDX:RAX` 参与 `MUL`/`DIV`/`CQO`（放高位积或余数）；`RDTSC` 高 32 位 | 乘除法余数与高位结果；Linux **第 3 参数** / Windows x64 **第 2 参数** |
| **`RSI`** | **S**ource **I**ndex（源变址） | 串拷贝/比较指令（`MOVS`/`CMPS`/`LODS`）隐式作为**源内存指针** | 内存拷贝源地址；Linux **第 2 参数（易失）** / Windows x64 **非易失寄存器** |
| **`RDI`** | **D**estination **I**ndex（目的变址） | 串拷贝/填充/扫描指令（`MOVS`/`STOS`/`SCAS`）隐式作为**目的内存指针** | 内存写入目的地址；Linux **第 1 参数（易失）** / Windows x64 **非易失寄存器** |
| **`RSP`** | **S**tack **P**ointer（栈顶指针） | `PUSH`/`POP`/`CALL`/`RET` **全部隐式增减 `RSP`** 并读写 `[RSP]` | **绝对神圣不可侵犯的栈顶指针**；绝不可挪作普通变量，否则栈瞬间坍塌 |
| **`RBP`** | **B**ase **P**ointer（帧基址指针） | `ENTER`/`LEAVE` 指令隐式操作 `RBP` | 传统上指向当前函数栈帧底部（用于 `[rbp-8]` 找局部变量、`[rbp+16]` 找栈参数）；开启 `-fomit-frame-pointer` 优化后可释放为普通非易失寄存器 |
| **`R8`–`R15`** | Register 8–15 | 无任何历史遗留指令强制绑定（仅 `SYSCALL` 会用 `R11` 暂存旧 `RFLAGS`） | 完全由编译器与 ABI 自由调配，分担传参（`R8`/`R9`）、临时计算（`R10`/`R11`）和长寿命变量（`R12`–`R15`） |

> [!TIP]
> **逆向视角衔接（用硬件惯例 1 秒猜出无名代码的意图）**
> 当你在 IDA 或 Ghidra 中分析没有符号名的恶意代码或固件时，这些硬件级约定就是天然的“语义路标”：
> - 看到 `rep movsb` / `rep stosq` 前面在给 `rdi`、`rsi`、`rcx` 赋值 → 不必怀疑，这 100% 是编译器内联展开的 `memcpy()`（拷贝 `rcx` 字节，从 `rsi` 到 `rdi`）或 `memset()`（用 `al`/`rax` 填充 `rdi` 指向的 `rcx` 单元）！
> - 看到 `div` 或 `idiv` 之前先执行了 `xor edx, edx` 或 `cqo` → 这是在清空/符号扩展 `RDX:RAX` 的高半部分以防除法异常（`#DE`）。
> - 看到函数即将 `ret` 前最后一条指令是 `mov eax, ...` 或 `xor eax, eax` → 这几乎铁定对应 C 语言里的 `return ...;` 语句！

---

## 三、第二层约定：Caller-Saved（易失）vs Callee-Saved（非易失）

理解寄存器约定最核心的门槛，就是搞懂 **Caller-Saved（易失 / Volatile）** 和 **Callee-Saved（非易失 / Non-Volatile）** 这对孪生概念。

你可以用一个极好懂的生活比喻来瞬间记住它们：假设函数 A（**Caller，调用者**）要请函数 B（**Callee，被调用者**）帮忙办件事，两人共享一间办公室：

- **Caller-Saved / Volatile（易失寄存器）= 走廊上的公共白板**
  - 规则：谁用谁擦，**被调用者 B 可以随手擦掉上面的一切内容来打草稿，完全不用道歉，也不用帮 A 复原**。
  - 推论：如果调用者 A 在白板上写了重要公式，还想在 B 回来后继续看，**必须由 A 自己在叫 B 进来之前先拍照存底（压栈或挪走）**。
- **Callee-Saved / Non-Volatile（非易失寄存器）= 调用者 A 的私人物品办公桌**
  - 规则：**调用者 A 可以 100% 放心把贵重数据放在这些寄存器里去调用 B**，等 B 返回时，里面的值必须与调用前一模一样！
  - 推论：如果被调用者 B 自己寄存器不够用、非得借用这张办公桌（比如 `RBX`、`R12`），**必须由 B 自己在入口处先把桌上东西原样装箱保存（`push rbx`），干完活离开前再一模一样摆回原位（`pop rbx`）**！

下面这张 Mermaid 时序图完整展示了这一场跨越 `call` / `ret` 边界的双向契约：

```mermaid
sequenceDiagram
    participant C as Caller（调用者）
    participant E as Callee（被调用者）

    Note over C: 调用前：若 Volatile 寄存器存有重要数据，Caller 需自行备份或转移到 Non-Volatile
    C->>E: 装填参数寄存器并执行 call 指令
    Note over E: 函数序言：push 保存自己打算用到的 Non-Volatile 寄存器（如 rbp、rbx、r12）
    Note over E: 函数主体：可肆意覆盖任意 Volatile 寄存器（如 rax、r10、r11），将返回值写入 RAX
    Note over E: 函数尾声：按逆序 pop 恢复所有借用过的 Non-Volatile 寄存器
    E-->>C: 执行 ret 返回到调用点下一条指令
    Note over C: 返回后：读取 RAX 获取返回值，确信 Non-Volatile 寄存器完好无损，假设所有 Volatile 已被改写
```

### 为什么不干脆全设为 Non-Volatile，或者全设为 Volatile？

这是一个非常经典的体系结构性能权衡：
1. **为什么需要 Volatile（易失）寄存器？** 大量短小精悍的“叶子函数”（Leaf Function，内部不再调用其他函数，如 `int add(int a, int b) { return a + b; }`）只使用几个 Volatile 寄存器就能算完直接 `ret`，**全程零次压栈、零次出栈、零次内存读写**，执行速度极快！如果所有寄存器都要求被调用者保存，哪怕写一个 `a + b` 都要先 `push` 再 `pop`，性能会暴跌。
2. **为什么需要 Non-Volatile（非易失）寄存器？** 对于大函数（内部循环调用 `printf`、`malloc` 等子函数 100 次），把循环变量 `i` 放在 Non-Volatile 寄存器（如 `RBX` 或 `R12`）里，只需在函数进出时总共保存/恢复 **1 次**，循环里的 100 次 `call` 全程都不用重复读写栈内存！

### ASCII 栈帧透视：Callee-Saved 寄存器的压栈与逆序恢复

假设 `Callee` 需要建立 `RBP` 栈帧，并且要借用两个非易失寄存器 `RBX` 和 `R12`。记住栈是**从高地址向低地址生长**的（每 `push` 一个 64 位寄存器，`RSP` 减 `8`；每 `pop` 一次，`RSP` 加 `8`，严格遵循后进先出 LIFO）：

```text
[阶段 1：刚进入 Callee 瞬间]     [阶段 2：执行完函数序言]            [阶段 3：执行完函数尾声，ret 前]
高地址                           高地址                             高地址
+-------------------------+     +-------------------------+        +-------------------------+
|    Caller 的栈帧数据      |     |    Caller 的栈帧数据      |        |    Caller 的栈帧数据      |
+-------------------------+     +-------------------------+        +-------------------------+
|    返回地址 (8 字节)      |<RSP |    返回地址 (8 字节)      |        |    返回地址 (8 字节)      |<RSP
+-------------------------+     +-------------------------+        +-------------------------+
                                |    旧 RBP (push rbp)     |<RBP    （旧 RBP、RBX、R12 已按
                                +-------------------------+          pop r12 -> pop rbx -> pop rbp
                                |    旧 RBX (push rbx)     |          严格逆序全部恢复回寄存器！）
                                +-------------------------+
                                |    旧 R12 (push r12)     |<RSP
                                +-------------------------+
低地址                           低地址                             低地址
```

---

## 四、两大主流 64 位 ABI 全景对比：Windows x64 vs Linux System V AMD64

OST2 Architecture 1001 是一门跨平台视角极强的课程（主讲环境涵盖 Windows Visual Studio / WinDbg 以及 Linux 对比）。在 64 位 x86-64 生态中，虽然大家跑在**一模一样的 Intel/AMD CPU** 上，但两大操作系统阵营各自制定了不同的 ABI 标准：

- **Windows 阵营**：**Microsoft x64 Calling Convention**（几乎所有 64 位 Windows `.exe` / `.dll` 及 UEFI 固件统一采用，告别了 32 位时代 `cdecl`/`stdcall`/`fastcall` 的混乱局面）。
- **类 Unix 阵营**：**System V AMD64 ABI**（Linux、macOS、FreeBSD、Solaris 等全部采用）。

下面这张**黄金对照表**是每位逆向工程师桌面必备的速查卡，建议反复对比背诵（尤其是标红高亮的差异项）：

| 对比维度 | Windows x64（Microsoft x64 ABI） | Linux / macOS（System V AMD64 ABI） |
| :--- | :--- | :--- |
| **前 N 个整数/指针参数寄存器** | **前 4 个**：`RCX`, `RDX`, `R8`, `R9` | **前 6 个**：`RDI`, `RSI`, `RDX`, `RCX`, `R8`, `R9` |
| **超出部分的额外参数** | 第 5 个起从右到左入栈 | 第 7 个起从右到左入栈 |
| **浮点/向量参数寄存器** | 前 4 个：`XMM0`–`XMM3`（与整数共用前 4 个位置槽） | 前 8 个：`XMM0`–`XMM7`（与整数寄存器独立计数） |
| **整数/指针返回值** | `RAX` | `RAX`（128 位结构体可联合使用 `RDX:RAX`） |
| **Volatile（Caller-Saved，易失）** | `RAX`, `RCX`, `RDX`, `R8`, `R9`, `R10`, `R11` | `RAX`, `RCX`, `RDX`, **`RSI`**, **`RDI`**, `R8`, `R9`, `R10`, `R11` |
| **Non-Volatile（Callee-Saved，非易失）** | `RBX`, `RBP`, **`RDI`**, **`RSI`**, `RSP`, `R12`, `R13`, `R14`, `R15` | `RBX`, `RBP`, `RSP`, `R12`, `R13`, `R14`, `R15` |
| **XMM 非易失寄存器** | `XMM6`–`XMM15` 必须由被调用者保存！ | 全部 `XMM0`–`XMM15` 均为易失，无需保存 |
| **栈上预留特殊区域** | **32 字节 Shadow Space（Home Space）**：每次 `call` 前调用者必须多扣 `sub rsp, 0x20` | **无 Shadow Space**；但叶子函数可使用栈顶下方 **128 字节 Red Zone** |
| **栈对齐规则** | 执行 `call` 指令前 `RSP` 必须 16 字节对齐 | 执行 `call` 指令前 `RSP` 必须 16 字节对齐 |

### 深度解析两大最容易混淆的专属机制

#### 1. 什么是 Windows x64 的 32 字节 Shadow Space（影子空间）？
在 Windows x64 下，即便被调用函数只接收 1 个参数甚至 **0 个参数**，调用者也**必须在执行 `call` 之前在栈上额外预留 `4 * 8 = 32` 字节（`0x20`）的空白区域**（紧贴返回地址上方）。为什么微软要这样设计？
- 方便被调用函数（尤其是 `printf` 这类可变参数函数或调试版未优化代码）把前 4 个寄存器参数 `RCX`、`RDX`、`R8`、`R9` 直接顺手“倒进”这 4 个固定栈槽里（因此也叫 Home Space / Register Parameter Area），使第 1~4 个参数和第 5、6 个栈参数在内存上拼成完全连续的数组！
- 这也导致一个在逆向 Windows x64 栈帧时**极其关键的偏移规律**：当被调用函数执行 `push rbp; mov rbp, rsp` 后，第 5 个参数不在 `[rbp+0x10]`，而是在 **`[rbp+0x30]`**（跨过了旧 `rbp` 8 字节 + 返回地址 8 字节 + Shadow Space 32 字节 = `0x30`）！

#### 2. 什么是 Linux System V 的 128 字节 Red Zone（红区）？
Linux / macOS 的 System V ABI 规定：当前 `RSP` 指针正下方（更低地址方向）的 **128 字节内存区域被称为 Red Zone**，操作系统信号处理程序和中断绝不会覆盖这片区域。因此，如果一个函数不再调用其他函数（叶子函数），它甚至不需要执行 `sub rsp, 0x20` 来开辟栈空间，直接用 `[rsp - 8]`、`[rsp - 16]` 读写局部变量即可，省掉了两条调整栈指针的指令！**注意：Windows x64 以及 Linux 内核态代码均没有 Red Zone。**

#### 双平台 6 参数函数栈帧布局精确对照图

当调用 `sum(a, b, c, d, e, f)` 进入函数并执行标准序言 `push rbp; mov rbp, rsp` 后，两个平台上的参数位置对比一目了然：

```text
=== Linux System V AMD64 ===                   === Windows x64 (Microsoft x64) ===
参数 1~6 全在寄存器中，栈上无参数！               前 4 个在寄存器，第 5、6 个在栈上且中间隔着 Shadow Space！
a -> RDI   b -> RSI   c -> RDX                 a -> RCX   b -> RDX   c -> R8    d -> R9
d -> RCX   e -> R8    f -> R9

高地址                                         高地址
+-----------------------------+                +-------------------------------------+
|        Caller 栈帧          |                |  参数 6 (f = 6)       [rbp + 0x38]  |
+-----------------------------+                +-------------------------------------+
|   返回地址     [rbp + 0x08]  |                |  参数 5 (e = 5)       [rbp + 0x30]  |
+-----------------------------+                +-------------------------------------+
|   旧 RBP       [rbp + 0x00]  |<-- RBP        |  Shadow Space (R9槽)  [rbp + 0x28]  |
+-----------------------------+                |  Shadow Space (R8槽)  [rbp + 0x20]  |
|   被保存的 Callee-Saved 槽位  |                |  Shadow Space (RDX槽) [rbp + 0x18]  |
|   (r15, r14, r13, r12, rbx) |<-- RSP         |  Shadow Space (RCX槽) [rbp + 0x10]  |
+-----------------------------+                +-------------------------------------+
| (若为叶子函数，下方 128B 为   |                |  返回地址             [rbp + 0x08]  |
|  Red Zone，可免 sub rsp 使用) |                +-------------------------------------+
低地址                                         |  旧 RBP               [rbp + 0x00]  |<-- RBP
                                               +-------------------------------------+
                                               |  被保存的 Callee-Saved 槽位           |
                                               |  (rdi, rsi, rbx) + 新的 0x20 影子区  |<-- RSP
                                               +-------------------------------------+
                                               低地址
```

> [!WARNING]
> **常见坑点与避坑指南**
> 1. **跨平台死记错 `RDI` 和 `RSI` 的易失性**：这是从 Linux 转去逆向 Windows（或反之）最容易翻车的地方！在 **Linux** 上 `RDI`、`RSI` 是**易失的**（传第 1、2 参数，随便覆盖）；而在 **Windows x64** 上 `RDI`、`RSI` 是**非易失的**！如果你在写 Windows x64 汇编或内联 Hook 补丁时顺手改写了 `RDI`/`RSI` 却忘了 `push`/`pop` 恢复，外层调用者返回后就会莫名其妙崩溃。
> 2. **Windows x64 调用 API 漏掉 32 字节 Shadow Space**：即使你调用一个无参函数（如 `GetCurrentProcessId()`），在 Windows x64 中依然必须在 `call` 之前确保栈上预留了 32 字节 Shadow Space 且 `RSP` 16 字节对齐，否则被调 Windows 系统函数内部可能会直接把寄存器写入 `[rsp+0x08]`~`[rsp+0x27]`（对应 4 个 8 字节归属槽 `[rsp+0x08]`、`[rsp+0x10]`、`[rsp+0x18]`、`[rsp+0x20]`），瞬间破坏你自己的返回地址或局部变量！
> 3. **编译器内部函数可以“打破约定”**：ABI 契约只强制约束跨模块/导出的函数边界。对于带 `static` 关键字的内部私有函数，编译器在 `-O2` / LTO 优化下可能会执行过程间优化（IPA），故意改用非标准寄存器传参甚至把函数完全内联。分析高度优化的二进制时切忌机械套用模板，务必结合上下文验证。

---

> [!TIP]
> **逆向视角衔接（3 秒盲测未知二进制切片的所属平台）**
> 当你只拿到一段裸二进制机器码（比如一段无文件头 Shellcode 或内存 Dump 出来的函数切片），如何瞬间判断它是为 Windows x64 还是 Linux x86-64 编译的？
> - 看到调用前密集出现 `sub rsp, 0x20`（或 `0x28`/`0x38`），传参顺序是 `rcx → rdx → r8 → r9`，函数序言里频繁 `push rdi; push rsi` → **基本锁定 Windows x64（或 UEFI 固件）**！
> - 看到调用前完全没有多余的 `0x20` 预留，传参顺序是 `rdi → rsi → rdx → rcx → r8 → r9`，函数序言只 `push rbx`/`r12`–`r15` 而从不保存 `rdi`/`rsi` → **基本锁定 Linux / macOS System V AMD64**！

---

## 五、动手实操：在 Linux 上用 GCC 同台对比 System V 与 Windows x64 汇编

你甚至不需要准备两台电脑（一台 Windows + 一台 Linux）就能亲眼目睹两种 ABI 的所有细节差异！因为 Linux 上的 GCC 编译器原生支持函数属性 **`__attribute__((sysv_abi))`** 和 **`__attribute__((ms_abi))`**，能让我们在同一个 `.c` 文件里同时编译出两种规范的真实 x86-64 机器码！

### 1. 编写跨 ABI 对比源码 `abi_compare.c`

设计两个逻辑完全一模一样的 6 参数函数 `sum_sysv` 和 `sum_win64`：它们接收 `a..f` 共 6 个 64 位整数，先调用子函数 `helper(a)`（刻意制造一次跨函数调用，逼迫编译器保护跨 `call` 存活的变量！），再把返回值与剩余 5 个参数相加返回：

```c
// 文件名：abi_compare.c
#include <stdint.h>
#include <stdio.h>

/* 禁止内联，强制产生真实的函数调用边界 */
__attribute__((noinline, sysv_abi))
uint64_t helper_sysv(uint64_t x) {
    return x * 3 + 1;
}

__attribute__((noinline, ms_abi))
uint64_t helper_win64(uint64_t x) {
    return x * 3 + 1;
}

/* 使用 Linux System V AMD64 调用约定的 6 参数函数 */
__attribute__((noinline, sysv_abi))
uint64_t sum_sysv(uint64_t a, uint64_t b, uint64_t c,
                  uint64_t d, uint64_t e, uint64_t f) {
    uint64_t t = helper_sysv(a);
    return t + b + c + d + e + f;
}

/* 使用 Windows x64 (Microsoft x64) 调用约定的 6 参数函数 */
__attribute__((noinline, ms_abi))
uint64_t sum_win64(uint64_t a, uint64_t b, uint64_t c,
                   uint64_t d, uint64_t e, uint64_t f) {
    uint64_t t = helper_win64(a);
    return t + b + c + d + e + f;
}

int main(void) {
    printf("sysv  = %lu\n", sum_sysv(1, 2, 3, 4, 5, 6));
    printf("win64 = %lu\n", sum_win64(1, 2, 3, 4, 5, 6));
    return 0;
}
```

### 2. 编译、运行并导出 Intel 语法反汇编

```bash
gcc -O1 -fno-omit-frame-pointer -fcf-protection=none -o abi_compare abi_compare.c
./abi_compare
objdump -d -M intel abi_compare | sed -n '/<sum_sysv>:/,/^$/p'
objdump -d -M intel abi_compare | sed -n '/<sum_win64>:/,/^$/p'
objdump -d -M intel abi_compare | sed -n '/<main>:/,/^$/p'
```

*(注：`objdump` 默认输出 AT&T 语法，必须加上 `-M intel` 切换为 `dest, src` 的 Intel 语法。)*

运行结果（`1*3+1 + 2+3+4+5+6 = 24`）：

```text
sysv  = 24
win64 = 24
```

### 3. 逐行解剖真实反汇编（三大亮点一次看全）

#### 对比 A：调用端 `main` 如何装填参数与管理 Shadow Space

```asm
00000000000011c5 <main>:
    11c5: push   rbp
    11c6: mov    rbp, rsp

    ; --- 1) 调用 sum_sysv(1, 2, 3, 4, 5, 6) [Linux System V ABI] ---
    ; 全部 6 个参数塞进寄存器！注意用 32 位写入自动清零高 32 位（第 3 课知识点）
    11c9: mov    r9d, 0x6            ; 第 6 参数 f = 6 -> R9
    11cf: mov    r8d, 0x5            ; 第 5 参数 e = 5 -> R8
    11d5: mov    ecx, 0x4            ; 第 4 参数 d = 4 -> RCX
    11da: mov    edx, 0x3            ; 第 3 参数 c = 3 -> RDX
    11df: mov    esi, 0x2            ; 第 2 参数 b = 2 -> RSI
    11e4: mov    edi, 0x1            ; 第 1 参数 a = 1 -> RDI
    11e9: call   1145 <sum_sysv>     ; 无需 Shadow Space，直接 call！返回值存入 RAX
    ; ... (此处省略打印 sum_sysv 返回值的 printf 调用指令) ...

    ; --- 2) 调用 sum_win64(1, 2, 3, 4, 5, 6) [Windows x64 ABI] ---
    1207: push   0x6                 ; 第 6 参数 f = 6 入栈（最终位于 [rbp+0x38]）
    1209: push   0x5                 ; 第 5 参数 e = 5 入栈（最终位于 [rbp+0x30]）
    120b: sub    rsp, 0x20           ; 【核心！】预留 32 字节（0x20）Shadow Space！
    120f: mov    r9d, 0x4            ; 第 4 参数 d = 4 -> R9
    1215: mov    r8d, 0x3            ; 第 3 参数 c = 3 -> R8
    121b: mov    edx, 0x2            ; 第 2 参数 b = 2 -> RDX
    1220: mov    ecx, 0x1            ; 第 1 参数 a = 1 -> RCX
    1225: call   118c <sum_win64>    ; 调用 Windows ABI 函数，返回值依然在 RAX
    122a: add    rsp, 0x30           ; 一次性回收 32B Shadow Space + 16B 栈参数 = 48B (0x30)
```

#### 对比 B：被调用端 `sum_sysv`（Linux）的寄存器保护策略

```asm
0000000000001145 <sum_sysv>:
    ; 函数序言：因为调用 helper_sysv 会破坏 Volatile 参数寄存器 rsi/rdx/rcx/r8/r9，
    ; 编译器决定借用 5 个 Callee-Saved 寄存器（r15, r14, r13, r12, rbx）来暂存 b..f！
    1145: push   rbp                 ; 保存旧帧指针
    1146: mov    rbp, rsp            ; 建立当前栈帧
    1149: push   r15                 ; 保存 Non-Volatile：R15
    114b: push   r14                 ; 保存 Non-Volatile：R14
    114d: push   r13                 ; 保存 Non-Volatile：R13
    114f: push   r12                 ; 保存 Non-Volatile：R12
    1151: push   rbx                 ; 保存 Non-Volatile：RBX
    1152: sub    rsp, 0x8            ; 补齐 8 字节使 call 前 RSP 严格保持 16 字节对齐

    ; 把易失寄存器里的 b..f 转移到绝对安全的非易失寄存器里避难（a 已在 rdi，直接传给 helper_sysv）
    1156: mov    r12, rsi            ; 暂存 b -> r12
    1159: mov    r13, rdx            ; 暂存 c -> r13
    115c: mov    r14, rcx            ; 暂存 d -> r14
    115f: mov    rbx, r8             ; 暂存 e -> rbx
    1162: mov    r15, r9             ; 暂存 f -> r15
    1165: call   1139 <helper_sysv>  ; 调用子函数，返回值 t 存入 RAX（此时 r12..r15, rbx 毫发无伤）

    ; 汇总 t + b + c + d + e + f 并放入返回值寄存器 RAX
    116a: mov    rdx, rax            ; rdx = t
    116d: lea    rax, [rbx+r15*1]    ; rax = e + f
    1171: add    rax, r14            ; rax += d
    1174: add    rax, r13            ; rax += c
    1177: add    rax, r12            ; rax += b
    117a: add    rax, rdx            ; rax += t（最终返回值就位）

    ; 函数尾声：严格按压栈的相反顺序恢复所有 Non-Volatile 寄存器
    117d: add    rsp, 0x8            ; 回收 8 字节对齐填充
    1181: pop    rbx
    1182: pop    r12
    1184: pop    r13
    1186: pop    r14
    1188: pop    r15
    118a: pop    rbp
    118b: ret
```

#### 对比 C：被调用端 `sum_win64`（Windows x64）的惊人反差

```asm
000000000000118c <sum_win64>:
    ; 函数序言：注意看！！！RDI 和 RSI 赫然出现在了 push 保护列表中！
    ; 因为在 Windows x64 下，RDI 和 RSI 是 Non-Volatile（被调用者保存）寄存器！
    118c: push   rbp
    118d: mov    rbp, rsp
    1190: push   rdi                 ; 【核心差异】保存 Windows 非易失寄存器 RDI！
    1191: push   rsi                 ; 【核心差异】保存 Windows 非易失寄存器 RSI！
    1192: push   rbx                 ; 保存非易失寄存器 RBX
    1193: sub    rsp, 0x28           ; 为下面调用 helper_win64 预留 0x20 影子空间 + 0x8 对齐！

    ; 把易失寄存器里的 b(rdx)、c(r8)、d(r9) 挪到 Windows 非易失寄存器 rbx、rsi、rdi 中避难
    ; 参数 a 本就在 rcx 中，正好作为第 1 参数直接传给 helper_win64！
    1197: mov    rbx, rdx            ; 暂存 b -> rbx
    119a: mov    rsi, r8             ; 暂存 c -> rsi
    119d: mov    rdi, r9             ; 暂存 d -> rdi
    11a0: call   113f <helper_win64> ; 调用子函数，返回值 t 存入 RAX

    ; 从栈上精确跨过 32 字节 Shadow Space 取出第 5、6 个参数！
    11a5: mov    rdx, rax            ; rdx = t
    11a8: mov    rax, QWORD PTR [rbp+0x38] ; 读取第 6 参数 f（0x10 帧头与返回地址 + 0x20 影子区 + 0x08）
    11ac: add    rax, QWORD PTR [rbp+0x30] ; 加上第 5 参数 e（0x10 + 0x20 = 0x30）
    11b0: add    rax, rdi            ; rax += d
    11b3: add    rax, rsi            ; rax += c
    11b6: add    rax, rbx            ; rax += b
    11b9: add    rax, rdx            ; rax += t（最终返回值放入 RAX）

    ; 函数尾声：释放影子空间并逆序恢复 rbx、rsi、rdi、rbp
    11bc: add    rsp, 0x28
    11c0: pop    rbx
    11c1: pop    rsi
    11c2: pop    rdi
    11c3: pop    rbp
    11c4: ret
```

把上面的两段真实汇编放在一起细看，几乎把本课所有抽象规则全都“拍成 X 光片”呈现出来了：
- `sum_sysv` 绝不保存 `RDI`/`RSI`；而 `sum_win64` 规规矩矩地 `push rdi; push rsi` 又 `pop rsi; pop rdi`！
- `sum_win64` 在自己调用 `helper_win64` 前，也不忘 `sub rsp, 0x28`（`0x20` 影子空间 + `0x08` 栈对齐），并在 `[rbp+0x30]` 和 `[rbp+0x38]` 准确捞回第 5、6 个参数！

> [!TIP]
> **逆向视角衔接（修复反编译器“参数错乱”的终极武器）**
> 当你用 IDA Pro 或 Ghidra 逆向 **UEFI BIOS 固件**（虽然在 ELF/PE 混合环境，但统一采用 Microsoft x64 ABI）、**Wine 兼容层** 或手工编写的跨平台壳代码时，如果反编译器错误地套用了另一套 ABI，你会看到生成的伪代码里参数数量对不上、甚至凭空冒出很多未初始化变量（如 `v3 = a1;` 却找不到 `a1` 来源）。此时在 IDA 中可通过 `Options → Compiler` 选择对应编译器与 ABI 配置（如 Visual C++ / GNU C++）进行全局切换，针对单个跨 ABI 函数则可在 `Y`（Set Type）中使用 `__usercall` 显式标注寄存器位置（如 `arg1@<rcx>` 或 `arg1@<rdi>`）；在 Ghidra 中可通过 `Edit Function Signature` 切换 Calling Convention，整段反编译伪代码往往会瞬间恢复清晰！

---

## 课后动手小练习

### 练习 1：根据匿名反汇编片段破案（判断 ABI 与参数原型）

你在内存取证中提取出下面一段无符号 x86-64 Intel 语法反汇编代码（位于调用点）。请回答：
1. 这段代码最可能运行在 **Windows x64** 还是 **Linux x86-64** 平台？依据是什么（请至少列出 2 条证据）？
2. 被调用函数 `sub_140001800` 接收了几个整数/指针参数？它们的值分别是什么？调用后返回值去了哪里？

```asm
sub    rsp, 0x28
mov    r9d, 0x40
mov    r8d, 0x1000
mov    edx, 0x2000
xor    ecx, ecx
call   sub_140001800
mov    rdi, rax
add    rsp, 0x28
```

<details><summary>点击查看参考答案与解析</summary>

1. **所属平台：Windows x64（Microsoft x64 ABI）**。
   - **证据 1**：在 `call` 前专门执行了 `sub rsp, 0x28`（其中 `0x20` = 32 字节为 Windows 强制要求的 Shadow Space，`0x08` 用于保证 `call` 前 `RSP` 16 字节对齐），调用后立刻 `add rsp, 0x28` 回收。
   - **证据 2**：参数寄存器严格按 **`RCX` → `RDX` → `R8` → `R9`** 的顺序装填，完全没有动用 Linux 的 `RDI`/`RSI` 来传参（甚至反而在调用后把返回值存进了 `RDI`）。
2. **参数个数与数值**：
   - 共接收 **4 个参数**：
     - 第 1 参数（`RCX`）= `0`（由 `xor ecx, ecx` 零扩展清零得到，通常是 `NULL`）；
     - 第 2 参数（`RDX`）= `0x2000`；
     - 第 3 参数（`R8`）= `0x1000`；
     - 第 4 参数（`R9`）= `0x40`。
   - *(彩蛋：熟悉 Windows 逆向的人一眼就能认出，这组经典参数 `(NULL, 0x2000, MEM_COMMIT=0x1000, PAGE_EXECUTE_READWRITE=0x40)` 正是恶意软件申请可执行内存常用的 `VirtualAlloc` 调用模式！)*
3. **返回值去向**：`sub_140001800` 的返回值通过 **`RAX`** 返回，随后 `mov rdi, rax` 将其存入 Windows 非易失寄存器 `RDI` 中以便跨后续函数调用安全保存。

</details>

### 练习 2：代码审查——找出下面手写汇编中的 ABI 违约 Bug

某位新手在 **Linux x86-64（System V AMD64 ABI）** 下手写了一个汇编函数 `calc(uint64_t a, uint64_t b)`，功能是计算 `a * 2 + b` 并返回。请检查以下 5 行代码是否违反了寄存器约定？如果把它链接进 C 程序被调用，可能会发生什么？

```asm
; Linux System V AMD64: a 在 rdi，b 在 rsi，返回值在 rax
calc:
    mov rbx, rdi
    add rbx, rbx
    add rbx, rsi
    mov rax, rbx
    ret
```

<details><summary>点击查看参考答案与解析</summary>

- **违约 Bug 定位**：该函数修改了 **`RBX`** 寄存器，但在入口没有 `push rbx`、返回前也没有 `pop rbx` 恢复原值！在 System V AMD64（以及 Windows x64）中，**`RBX` 属于 Non-Volatile（Callee-Saved，被调用者保存）寄存器**。
- **实际后果**：调用者（例如 GCC 编译出来的 `main()` 函数）可能正在用 `RBX` 保存一个关键指针或外层循环计数器；调用 `calc()` 返回后，调用者会默认 `RBX` 完好无损，继续解引用已被 `calc()` 改成 `a*2+b` 的 `RBX`，从而导致极难排查的随机段错误（Segmentation Fault）或数据损坏。
- **两种正确修复方案**：
  1. **最优方案（改用 Volatile 寄存器，零压栈开销）**：直接用易失寄存器 `RAX` 运算，根本不碰 `RBX`：
     ```asm
     calc:
         lea rax, [rdi + rdi]   ; rax = a * 2
         add rax, rsi           ; rax += b
         ret
     ```
  2. **保守方案（遵守保存契约）**：在开头 `push rbx`，在 `ret` 之前 `pop rbx`。

</details>

### 练习 3：动手扩展实验——验证 Linux 下第 7 个参数的栈偏移

在实验代码 `abi_compare.c` 的基础上，给 `sum_sysv` 新增第 7 个参数 `uint64_t g`（即 `sum_sysv(1, 2, 3, 4, 5, 6, 7)`），重新用 `gcc -O1 -fno-omit-frame-pointer -fcf-protection=none` 编译并用 `objdump -d -M intel` 查看反汇编。
请验证：
1. 调用端 `main` 是如何把第 7 个参数 `7` 传递过去的？
2. `sum_sysv` 内部是通过 `[rbp + 0x??]` 的哪个偏移量读取第 7 个参数 `g` 的？为什么这个偏移量和 Windows x64 读取第 5 个参数的 `[rbp + 0x30]` 差了整整 `0x20`？

<details><summary>点击查看参考答案与解析</summary>

1. **调用端传参**：前 6 个参数 `1..6` 仍然装入 `edi, esi, edx, ecx, r8d, r9d`，第 7 个参数 `7` 通过栈传入（常见为 `push 0x7` 或调整 `rsp` 后写入 `[rsp]`），调用返回后清理栈。
2. **被调用端取参偏移**：执行 `push rbp; mov rbp, rsp` 后，第 7 个参数 `g` 位于 **`[rbp + 0x10]`**！
   - `[rbp + 0x00]`：保存的旧 `RBP`（8 字节）
   - `[rbp + 0x08]`：`call` 压入的返回地址（8 字节）
   - `[rbp + 0x10]`：紧贴返回地址上方的第一个栈参数（即第 7 参数 `g`）
3. **为何与 Windows 的 `[rbp + 0x30]` 相差 `0x20`**：因为 Linux System V AMD64 **没有 32 字节（`0x20`）的 Shadow Space**！而 Windows x64 在返回地址与首个栈参数之间硬塞了 32 字节影子空间，`0x10 + 0x20 = 0x30`，一切严丝合缝！

</details>

<!-- NEXT_STEP_NAV_START -->
---

> ⬅️ 上一课：[x86-64 通用寄存器详解](./03-x86-64-general-purpose-registers-architecture-1001-x86-64.md) ｜ 📖 [本课目录](./README.md) ｜ ➡️ 下一课：[你的第一条汇编指令](./05-your-first-assembly-instruction-no-operation-nop-architect.md)
