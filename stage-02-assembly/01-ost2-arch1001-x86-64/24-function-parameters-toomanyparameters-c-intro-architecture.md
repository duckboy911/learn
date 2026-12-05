# 第 24 课：多参数溢出导入与双 ABI 栈传参预测（Function Parameters: TooManyParameters.c Intro）

> 📍 **当前位置**：[首页](../../README.md) › [🧭 通关向导](../../LEARNING-PATH.md) › [阶段 2](../README.md) › [2.1 x86-64 汇编主课（OST2 Arch1001）](./README.md) › 第 24 / 69 课

> | 项目 | 内容 |
> | :--- | :--- |
> | **所属阶段** | [阶段 2：汇编入门（x86-64 主线 & ARM 选修）](../README.md) |
> | **所属课程** | [2.1 x86-64 汇编主课 — OST2 Architecture 1001](./README.md)（第 24 / 69 课） |
> | **原视频 / 课程直达** | [YouTube 第 24 课原视频](https://www.youtube.com/watch?v=2rlbSf2SmEw&list=PLUFkSN0XLZ-m9B0DhHjkXd8foIMuZO1Gd&index=24) ｜ [OST2 官网课程主页](https://ost2.fyi/Arch1001) |
> | **时长 / 章节范围** | `0:20`（Function Parameters 函数传参模块 — `TooManyParameters.c` 导学篇） |
> | **前置知识** | 第 3–8 课（x86-64 通用寄存器与栈指令 `push`/`pop`/`sub`/`add`/`call`/`ret`）、第 22–23 课（`Pass1Parameter.c` 单参数传递、Windows `RCX` + Shadow Space 与 Linux `RDI` 调用约定对比） |
> | **资料溯源与严谨度** | 基于本集原视频元数据与对应核心逆向技术原理编写，原样本逐帧细节与偏移请对照原视频；本文围绕 OST2 经典 `TooManyParameters.c` 多参数溢栈主题，同步构建 5 参（Windows x64 溢出阈值）与 8 参（跨平台双 ABI 溢出验证）等价可复现教学实验，所有运行时地址探针与偏移数据均在 Linux x86-64 GCC 13.3（含 `__attribute__((ms_abi))`）环境下实测验证。 |

---

## 本节学习目标

完成本课原理预习、栈帧布局推演与运行时地址探针实验后，你应当能够做到：

1. **说清“多少个参数算太多（Too Many）”的跨平台分界线**：准确区分 Windows x64 ABI 的 **4 寄存器上限**（`RCX, RDX, R8, R9`，第 5 参起溢栈）与 Linux System V AMD64 ABI 的 **6 寄存器上限**（`RDI, RSI, RDX, RCX, R8, R9`，第 7 参起溢栈），理解同一份 5 参 C 代码在两个平台上为何会产生截然不同的栈行为。
2. **在打开反汇编器前徒手预测完整多参栈帧**：根据参数个数与调用约定，独立画出 `call` 前后栈上每一个 8 字节槽位的归属——包括对齐填充、自右向左排列的溢出栈参、32 字节 Shadow Space、返回地址与 Saved RBP，并精准换算出每个参数相对 `RBP` 与 `RSP` 的偏移公式。
3. **建立 `[rbp - X]` 与 `[rbp + X]` 的逆向分水岭直觉**：深刻理解为什么寄存器传参在 Linux `-O0` 中落栈于负偏移，而溢出到栈上的参数必然位于正偏移；同时看透 Microsoft x64 的 Shadow Space 设计如何让所有参数在内存中连成一段无断层的连续数组。
4. **独立完成多参数实验环境搭建与混合类型避坑**：能用本地 GCC 同时编译 System V 与 `ms_abi` 双版本测试程序并用地址探针验证预测，掌握 8 字节栈槽规则、奇数栈参的 16 字节对齐补偿以及整数/浮点混合传参的双平台差异，为第 25 课逐行拆解汇编做好万全准备。

---

## 核心英文术语对照表

| 英文术语 | 中文含义 | 本课核心理解 |
| :--- | :--- | :--- |
| **Register Budget / Exhaustion** | 寄存器配额 / 传参寄存器耗尽 | x86-64 仅有 16 个通用寄存器，ABI 仅划出其中 4 个（Windows）或 6 个（Linux）专供快速传参，超出即耗尽 |
| **Stack Argument Spilling** | 栈参数溢出传递 | 当实参个数超过 ABI 寄存器配额时，剩余参数被迫由调用者写入栈内存传递给被调函数 |
| **Right-to-Left Stack Order** | 自右向左压栈顺序 | 溢出参数中编号更大者先入栈（放高地址），编号更小者后入栈（放低地址，最贴近栈顶 `RSP`） |
| **8-Byte Stack Argument Slot** | 8 字节统一栈参槽位 | x86-64 栈上传递的每个标量参数（即便只是 `char` 或 `int`）均按 8 字节（QWORD）步长对齐占位 |
| **Caller-Cleaned Stack** | 调用者清理栈 | 函数返回后，由调用者负责用 `add rsp, ...` 回收其压入的溢出栈参（及 Windows Shadow Space） |
| **Positive RBP Offset (`[rbp+X]`)** | `RBP` 正偏移区域 | 指向当前函数栈帧“上方”（高地址，调用者区域），依次存放 Saved RBP、返回地址、Shadow Space 及栈传参数 |
| **Negative RBP Offset (`[rbp-X]`)** | `RBP` 负偏移区域 | 指向当前函数栈帧“下方”（低地址，自身区域），存放局部变量以及 Linux `-O0` 下落栈的寄存器形参副本 |
| **Shadow Space Contiguity** | 影子空间连续性 | Windows x64 将 32B Shadow Space 紧贴在第 5 参正下方，使 1~4 参落栈后与 5~N 参天然组成连续数组 |
| **Variadic Function (`...` / `va_list`)** | 可变参数函数 | 如 `printf(fmt, ...)`，在编译期不知参数总数；Windows 依靠 Shadow Space 可让 `va_list` 简化为线性指针 |
| **Stack Alignment Padding** | 栈对齐填充槽 | 当溢出栈参个数为奇数（导致 `RSP` 偏移为 `16k + 8`）时，调用者需额外预留 8 字节空白以维持 16 字节对齐 |
| **Floating-Point Arg Registers (`XMM`)** | 浮点参数寄存器 | 传递 `float`/`double` 实参的向量寄存器：Windows 用 `XMM0–XMM3`，Linux 用 `XMM0–XMM7` |
| **Unspecified Evaluation Order** | 未指定的实参求值顺序 | C 语言标准**不保证**函数实参表达式（如 `f(g(), h())`）是从左到右还是从右到左求值，与压栈顺序无关 |

---

## 一、当寄存器不够用时：为什么引入 `TooManyParameters.c`？

在上一课（第 23 课 `Pass1Parameter.c Explanation`）中，我们见证了 x86-64 寄存器传参的极致优雅：调用 `func(0x1111)` 时，Linux 只需一条 `mov edi, 0x1111`，Windows 只需一条 `mov ecx, 0x1111`（加 Shadow Space），参数就以最高速的片内寄存器直达被调函数，完全不必先把参数压栈。

但一个显而易见的工程问题立刻浮出水面：**x86-64 一共只有 16 个通用整数寄存器**（还要扣除专用栈指针 `RSP`、返回值 `RAX`、帧指针 `RBP` 以及一批必须由被调函数保存的非易失寄存器 `RBX/R12–R15`）。如果在真实的 C 程序里，某个函数像 Windows API `CreateProcessW` 那样一口气接收 10 个参数，或者像网络协议解析器一样需要传入 8 个字段——**传参寄存器彻底用光了怎么办？**

答案是回归最经典、容量几乎无限的兜底方案：**“寄存器为主、栈内存兜底”的混合传参模型**！当参数序号超过 ABI 的寄存器上限时，多出来的参数就会溢出（Spill）到栈上，由调用者在 `call` 之前按严格约定的内存位置摆放整齐：

```mermaid
flowchart LR
    A["调用者准备第 k 个整数参数"] --> B{"判断平台 ABI 与参数序号 k"}
    B -->|"Windows x64 且 k ≤ 4"| C["装入 RCX / RDX / R8 / R9"]
    B -->|"Windows x64 且 k ≥ 5"| D["放入 Shadow Space 之上的栈槽"]
    B -->|"Linux SysV 且 k ≤ 6"| E["装入 RDI / RSI / RDX / RCX / R8 / R9"]
    B -->|"Linux SysV 且 k ≥ 7"| F["自右向左放入返回地址之上的栈槽"]
    C --> G["执行 call 并由被调函数读取"]
    D --> G
    E --> G
    F --> G
    G --> H["ret 返回后由调用者 add rsp 清理栈"]
```

### 极其关键的跨平台认知：5 个参数在 Windows 上“太多”，在 Linux 上“刚刚好”！

OST2 Architecture 1001 的原视频以 **Windows Visual Studio（MSVC x64）** 为主要演示环境。因为 Microsoft x64 ABI 只提供 **4 个**整数传参寄存器（`RCX, RDX, R8, R9`），所以只要一个函数有 **5 个参数**，第 5 个参数就已经“太多了”（装不进寄存器，必须溢栈）！

但是，如果你正在 Linux 上跟着本教材用 GCC 动手做实验，只写 5 个参数会让你大跌眼镜——在 Linux System V AMD64 ABI 下，有 **6 个**整数传参寄存器（`RDI, RSI, RDX, RCX, R8, R9`），5 个参数全都能轻松塞进寄存器，**一个都不会溢栈**！

因此，为了让你同时吃透原课的 Windows 5 参场景与 Linux 实战的 7+ 参场景，本课同步提供两份等价教学代码作为第 24–25 课的共同实验靶标：

```c
// 范式 1：5 参数经典版（对应 OST2 Windows x64 原课阈值：第 5 参 e 溢出到栈！）
int func5(int a, int b, int c, int d, int e) {
    return a + b + c + d + e;
}

// 范式 2：8 参数跨平台双 ABI 版（TooManyParameters8.c：在 Windows 溢出 4 个，在 Linux 溢出 2 个！）
long long func8(long long a, long long b, long long c, long long d,
                long long e, long long f, long long g, long long h) {
    return a + b + c + d + e + f + g + h;
}

int main(void) {
    int r1 = func5(1, 2, 3, 4, 5);
    long long r2 = func8(0x1111, 0x2222, 0x3333, 0x4444,
                         0x5555, 0x6666, 0x7777, 0x8888);
    return (int)(r1 + r2);
}
```

> [!TIP]
> **逆向视角衔接：现实世界中哪些函数真的会触发“参数太多”？**
> 统计学表明，超过 90% 的普通 C 函数参数个数在 4 个以内，这也是微软只分配 4 个寄存器（而把 `RDI`/`RSI` 留作非易失性 Callee-Saved 寄存器）的工程考量。但在实战逆向中，多参溢栈依然极其高频：
> - **Windows 恶意软件分析**：几乎每个核心 Win32 API 都是“多参大户”——例如 `VirtualAllocEx(hProcess, lpAddress, dwSize, flAllocationType, flProtect)`（5 参，权限 `PAGE_EXECUTE_READWRITE = 0x40` 正好是第 5 参走栈槽 `[rsp+0x20]`！）、`CreateFileW`（7 参）、`CreateRemoteThread`（7 参）、`CreateProcessW`（10 参）。学会一眼锁定 `[rsp+0x20]`、`[rsp+0x28]`，你就能秒杀 Shellcode 注入与进程创建分析！
> - **Linux 二进制与底层库**：`mmap`（6 参，刚好填满 `RDI..R9`）、大型结构体构造函数、图形/加密库内部函数经常达到 7~10 个参数，在反汇编里立刻呈现 `push` 链或 `[rsp+0x00]`/`[rsp+0x08]` 写栈模式。

---

## 二、双 ABI 全参数路由规则表：Windows x64 vs Linux System V AMD64

在敲下第一条 `objdump` 命令之前，先用下面这张**双平台 1~8 参总控对照表**把规则彻底刻进脑海。这张表将在整个第 2 阶段乃至未来你读 IDA/Ghidra 伪代码时反复派上用场：

| 参数序号 | Linux System V AMD64（整数/指针） | Linux System V（浮点 `float`/`double`） | Windows x64 ABI（整数/指针） | Windows x64 ABI（浮点 `float`/`double`） |
| :---: | :--- | :--- | :--- | :--- |
| **第 1 参 (`a`)** | **`RDI`** (`EDI`/`DI`/`DIL`) | `XMM0` | **`RCX`** (`ECX`/`CX`/`CL`) | `XMM0`（与 `RCX` 共享第 1 槽） |
| **第 2 参 (`b`)** | **`RSI`** (`ESI`/`SI`/`SIL`) | `XMM1` | **`RDX`** (`EDX`/`DX`/`DL`) | `XMM1`（与 `RDX` 共享第 2 槽） |
| **第 3 参 (`c`)** | **`RDX`** (`EDX`/`DX`/`DL`) | `XMM2` | **`R8`** (`R8D`/`R8W`/`R8B`) | `XMM2`（与 `R8` 共享第 3 槽） |
| **第 4 参 (`d`)** | **`RCX`** (`ECX`/`CX`/`CL`) | `XMM3` | **`R9`** (`R9D`/`R9W`/`R9B`) | `XMM3`（与 `R9` 共享第 4 槽） |
| **第 5 参 (`e`)** | **`R8`** (`R8D`/`R8W`/`R8B`) | `XMM4` | **栈槽 0**：`call` 前 `[rsp+0x20]` / 进函数 `[rbp+0x30]` | **栈槽 0**：同左（超过 4 参一律走栈） |
| **第 6 参 (`f`)** | **`R9`** (`R9D`/`R9W`/`R9B`) | `XMM5` | **栈槽 1**：`call` 前 `[rsp+0x28]` / 进函数 `[rbp+0x38]` | **栈槽 1**：同左 |
| **第 7 参 (`g`)** | **栈槽 0**：`call` 前 `[rsp+0x00]` / 进函数 `[rbp+0x10]` | `XMM6`（第 7 个浮点仍走寄存器！） | **栈槽 2**：`call` 前 `[rsp+0x30]` / 进函数 `[rbp+0x40]` | **栈槽 2**：同左 |
| **第 8 参 (`h`)** | **栈槽 1**：`call` 前 `[rsp+0x08]` / 进函数 `[rbp+0x18]` | `XMM7`（第 9 个浮点起才走栈！） | **栈槽 3**：`call` 前 `[rsp+0x38]` / 进函数 `[rbp+0x48]` | **栈槽 3**：同左 |
| **Shadow Space** | **无（0 字节）** | 无 | **强制 32 字节（`[rsp+0x00..0x1f]`）** | 同左 |
| **栈参清理方** | **Caller（调用者）** | Caller | **Caller（调用者）** | Caller |

### 必须吃透的 4 条栈传参底层铁律

光背表格还不够，真正看反汇编时，以下 4 条“隐形规则”决定你能不能算准每一个偏移字节：

1. **8 字节统一栈槽法则（8-Byte Slot Granularity）**：
   - 哪怕溢出到栈上的参数是 1 字节 `char`、2 字节 `short` 或 4 字节 `int`，在 x86-64 栈上它们**绝不会紧密打包**！每个标量参数都独占整整 **8 字节（1 个 QWORD）**。
   - 例如 Linux 下 `func8(int a, ..., int g, int h)` 中的 `g` 和 `h` 虽都是 4 字节 `int`，但 `g` 在 `[rbp+0x10]`，`h` 必然在 **`[rbp+0x18]`**（相差 8 字节，绝不是 `[rbp+0x14]`）！这既符合 64 位 `push` 指令每次递减 8 字节的硬件特性，也保证了栈上每个参数都天然满足 8 字节对齐。
2. **自右向左压栈顺序（Right-to-Left Stack Placement）**：
   - 假设 Linux 下需要把第 7 参 `g` 与第 8 参 `h` 放到栈上，因为栈向**低地址**增长，编译器会**先压第 8 参 `push 0x8`（放高地址 `[rbp+0x18]`），再压第 7 参 `push 0x7`（放低地址 `[rbp+0x10]`）**。
   - 这样一来，无论总共传了多少个溢出参数，**排在最前面的溢出参数永远位于固定偏移**（Linux 恒为 `[rbp+0x10]`，Windows 有帧指针恒为 `[rbp+0x30]`），后续参数按 `+0x08` 线性递增，被调函数无需知道总参数数量就能准确索引任意一个参数！
3. **奇数个溢出栈参必触发 8 字节对齐补偿（16-Byte Stack Alignment Padding）**：
   - 还记得铁律“执行 `call` 之前 `RSP` 必须是 16 字节的整数倍”吗？
   - **偶数个栈参**（如 Linux 8 参 → 溢出 2 个 = `16` 字节 `0x10`）：压完 2 个 8 字节参数后 `RSP` 减去 `0x10`，依然保持 16 字节对齐，**无需额外填充**！
   - **奇数个栈参**（如 Windows 5 参 → 溢出 1 个 = `8` 字节 + 32 字节 Shadow Space = `40` 字节 `0x28`）：`0x28` **不是** 16 的倍数！因此调用者必须在 `push 0x5` 之前先执行一条 **`sub rsp, 0x8`** 插入 8 字节对齐空槽，使总栈空间变为 `0x08 + 0x08 + 0x20 = 0x30`（48 字节 = 16×3），调用结束后再一次性 `add rsp, 0x30` 回收！
4. **全线采用调用者清栈（Caller-Cleaned Stack）**：
   - 在古老的 32 位 Windows x86 逆向中，你可能会遇到 `stdcall` 的 `ret 0x10`（被调函数自己清栈）。但在 64 位 x86-64 世界里，无论是 Windows x64 还是 Linux System V AMD64，都**统一由调用者清理栈参**（`add rsp, 0x10` 或在序言一次性预留最大栈传参区、由尾声 `leave` 统一释放），被调函数永远只用干净的 `ret` 返回。

> [!WARNING]
> **常见坑点与避坑指南：多参数传参中最易翻车的 3 个误区**
> 1. **把“自右向左压栈”误解为“C 语言先算最右边的实参”**：很多教程含糊地说“C 参数从右往左计算”，这是**严重错误**！C 语言标准明确规定函数实参的**求值顺序是未指定的（Unspecified）**——写 `func(i++, i++)` 或 `func(get_a(), get_b())` 时，编译器完全可以先算左边再算右边，只是最后放进栈槽的位置满足右参在高地址、左参在低地址。
> 2. **混合整数与浮点参数的编号陷阱（Windows vs Linux 完全不同！）**：
>    - 假设签名是 `void mix(int a, double b, int c, double d)`：
>    - 在 **Windows x64** 下，整数与浮点**共享第 1~4 号位置**：`a` 占位置 1（`ECX`），`b` 占位置 2（必须用 **`XMM1`**，跳过 `XMM0`！），`c` 占位置 3（必须用 **`R8D`**，跳过 `EDX`！），`d` 占位置 4（必须用 **`XMM3`**）！
>    - 在 **Linux System V AMD64** 下，整数组与浮点组**各自独立计数**：`a` 是第 1 个整数（`EDI`），`b` 是第 1 个浮点（**`XMM0`**），`c` 是第 2 个整数（**`ESI`**），`d` 是第 2 个浮点（**`XMM1`**）！逆向混合浮点函数时若搞反这套规则，读出来的参数会全盘错位！
> 3. **栈槽高 32 位的未初始化垃圾字节**：当调用者以 `mov DWORD PTR [rsp+0x20], 0x5` 方式向 8 字节栈槽写入 4 字节 `int` 时，该槽位的高 4 字节（`[rsp+0x24..0x27]`）可能残留脏数据。因此被调函数读取 32 位栈参时必须使用 `DWORD PTR`（如 `mov eax, DWORD PTR [rbp+0x30]`），绝不可直接用 `QWORD PTR` 整块读取后当 64 位整数比较！

---

## 三、徒手预测栈帧布局：画清 `[rbp - X]` 与 `[rbp + X]` 的楚河汉界

这是本课最核心的“纸上建模”环节。在下一课（第 25 课）正式打开反汇编核对之前，我们先用精确对齐的 ASCII 栈帧图，把 **Windows x64 5 参调用** 与 **Linux System V AMD64 8 参调用** 在刚完成被调函数序言那一刻的完整栈内存拓扑彻底画清楚！

### 预测图 A：Windows x64 调用 5 参函数 `func5_ms(1, 2, 3, 4, 5)`

调用前 `main` 需要依次腾出：8 字节对齐空槽 → 第 5 参 `0x5`（8 字节）→ 32 字节 Shadow Space（4×8 字节），然后 `mov` 装入 `RCX=1, RDX=2, R8=3, R9=4` 并 `call func5_ms`。进入 `func5_ms` 并执行 `push rbp; mov rbp, rsp` 后，栈布局预测如下（高地址在上、低地址在下）：

```text
  【Windows x64 (GCC ms_abi 有 RBP 帧指针)】                 【MSVC /Od 无 RBP 时的入口偏移】
  相对 RBP 偏移      8 字节槽位内容                            (刚进入 func5_ms，未 sub rsp 前)
  =============    ========================================    ==============================
  [rbp + 0x38]     |   8 字节对齐填充槽 (sub rsp, 0x8)     |   [rsp + 0x30]  (对齐填充)
  [rbp + 0x30]     | ★ 第 5 参 e = 0x00000000_00000005     |   [rsp + 0x28]  <-- 第 5 参 e!
  -------------+-------------------------------------------+---------------------------------
  [rbp + 0x28]     |   Shadow Slot 3 <-- r9d  (第 4 参 d=4)|   [rsp + 0x20]  }
  [rbp + 0x20]     |   Shadow Slot 2 <-- r8d  (第 3 参 c=3)|   [rsp + 0x18]  } 32 字节
  [rbp + 0x18]     |   Shadow Slot 1 <-- edx  (第 2 参 b=2)|   [rsp + 0x10]  } Shadow Space
  [rbp + 0x10]     |   Shadow Slot 0 <-- ecx  (第 1 参 a=1)|   [rsp + 0x08]  } (Home Space)
  -------------+-------------------------------------------+---------------------------------
  [rbp + 0x08]     |   返回地址 Return Address (main+??)   |   [rsp + 0x00]  <-- call 压入
  [rbp + 0x00]     |   Saved RBP (main 的 RBP)             |   (MSVC 无 push rbp 时不存在)
  =============    ========================================    <-- func5_ms 的 RBP
```

**停下来凝视这张图 5 秒钟！** 你发现了 Microsoft x64 架构师藏在 Shadow Space 里的**终极彩蛋**吗？
当 `func5_ms` 在开头把 `ECX(1), EDX(2), R8D(3), R9D(4)` 依次归位写进 `[rbp+0x10]`、`[rbp+0x18]`、`[rbp+0x20]`、`[rbp+0x28]` 后：
- `[rbp+0x10]` = 第 1 参 `a`
- `[rbp+0x18]` = 第 2 参 `b`
- `[rbp+0x20]` = 第 3 参 `c`
- `[rbp+0x28]` = 第 4 参 `d`
- **`[rbp+0x30]` = 第 5 参 `e`（天然紧挨着 `[rbp+0x28]`，一步不差！）**

**全部 5 个（乃至 8 个、20 个）参数在内存里无缝拼接成了一整条步长为 8 字节的连续数组！** 这正是微软宁愿让每次函数调用都多占 32 字节栈空间也要发明 Shadow Space 的深层原因之一：不仅方便调试器统一定位参数，更让 `printf` 等可变参数函数（Variadic Functions）的 `va_list` 彻底退化为一个简单的指针 `p += 8`，彻底省去了 Linux System V 下复杂沉重的 24 字节 `va_list` 结构体！

### 预测图 B：Linux System V AMD64 调用 8 参函数 `func8_sysv(1, 2, 3, 4, 5, 6, 7, 8)`

再看 Linux System V AMD64：因为没有 Shadow Space，前 6 参（`a..f`）通过 `RDI, RSI, RDX, RCX, R8, R9` 传入并在 `-O0` 下被 `func8_sysv` 备份到自己的**负偏移**栈帧；而第 7 参 `g` 与第 8 参 `h` 由 `main` 按自右向左顺序（先 `push 0x8`，再 `push 0x7`）放在返回地址正上方的**正偏移**区域：

```text
  【Linux System V AMD64 (GCC -O0 -mno-red-zone)】
  相对 RBP 偏移      8 字节 / 4 字节槽位内容                      归属区域与逆向分水岭
  =============    ==========================================    ===========================
  [rbp + 0x18]     | ★ 第 8 参 h = 0x00000000_00000008       |   <-- 正偏移: 调用者压栈 (先 push)
  [rbp + 0x10]     | ★ 第 7 参 g = 0x00000000_00000007       |   <-- 正偏移: 调用者压栈 (后 push)
  -------------+---------------------------------------------+-------------------------------
  [rbp + 0x08]     |   返回地址 Return Address (main+??)     |   <-- 分水岭: call 自动压栈
  [rbp + 0x00]     |   Saved RBP (main 的 RBP)               |   <-- 分水岭: func8 的 RBP 基准
  -------------+---------------------------------------------+-------------------------------
  [rbp - 0x04]     |   第 1 参 a 副本 <-- edi (0x1)  (4 B)   |   }
  [rbp - 0x08]     |   第 2 参 b 副本 <-- esi (0x2)  (4 B)   |   }
  [rbp - 0x0c]     |   第 3 参 c 副本 <-- edx (0x3)  (4 B)   |   } 负偏移: func8 自己的栈帧
  [rbp - 0x10]     |   第 4 参 d 副本 <-- ecx (0x4)  (4 B)   |   } (sub rsp, 0x18 共 24 字节)
  [rbp - 0x14]     |   第 5 参 e 副本 <-- r8d (0x5)  (4 B)   |   }
  [rbp - 0x18]     |   第 6 参 f 副本 <-- r9d (0x6)  (4 B)   |   } <-- func8 的 RSP
  =============    ==========================================
```

### 逆向黄金记忆法则：`[rbp - X]` vs `[rbp + X]`

只要你记住以 `RBP` 为中轴线的这条“楚河汉界”，以后看任何保留帧指针的 x86-64 反汇编都绝不会迷路：
- **`[rbp + 0x00]`** 永远是 Saved RBP；**`[rbp + 0x08]`** 永远是返回地址（Return Address）。
- **在 Linux ELF64 中**：
  - 看到 **`[rbp - 0x??]`** → 局部变量，或者前 6 个寄存器参数在 `-O0` 下的落栈副本；
  - 看到 **`[rbp + 0x10]`、`[rbp + 0x18]`、`[rbp + 0x20]`...** → 铁板钉钉是**第 7、8、9... 个溢出栈参**！
- **在 Windows PE64 中**（若保留 `RBP`）：
  - 看到 **`[rbp - 0x??]`** → 局部变量；
  - 看到 **`[rbp + 0x10]` ~ `[rbp + 0x28]`** → 32 字节 Shadow Space（第 1~4 个寄存器参数的归位槽）；
  - 看到 **`[rbp + 0x30]`、`[rbp + 0x38]`、`[rbp + 0x40]`...** → 铁板钉钉是**第 5、6、7... 个溢出栈参**！

---

## 四、动手验证与实验环境准备：用真实地址探针证实预测

在进入第 25 课逐行阅读完整反汇编之前，我们先用一段极具说服力的 C 语言**栈地址探针实验（`ParamProbe.c`）**，不靠猜、直接让 CPU 在运行时把每一个参数的真实内存地址打印出来，亲眼验证我们刚才画出的两张栈帧蓝图！

### 1. 运行时栈地址探针：`ParamProbe.c`

```c
// ParamProbe.c — 实测 Linux System V AMD64 与 Microsoft x64 ABI 下 8 个参数的真实内存分布
#include <stdio.h>

// 实验组 A：Linux System V AMD64（6 寄存器 + 第 7、8 参溢栈）
__attribute__((noinline))
long long probe_sysv(long long a, long long b, long long c, long long d,
                     long long e, long long f, long long g, long long h) {
    long long local_anchor = 0xdeadbeef; // 定义一个局部变量作为当前栈帧的坐标锚点
    printf("=== System V AMD64 (Linux x86-64, 8 参数) ===\n");
    printf("  &local_anchor = %p (基准 +0)\n", (void *)&local_anchor);
    printf("  &a (第1参 RDI) = %p (相对 %+td 字节)\n", (void *)&a, (char *)&a - (char *)&local_anchor);
    printf("  &b (第2参 RSI) = %p (相对 %+td 字节)\n", (void *)&b, (char *)&b - (char *)&local_anchor);
    printf("  &f (第6参 R9 ) = %p (相对 %+td 字节)\n", (void *)&f, (char *)&f - (char *)&local_anchor);
    printf("  &g (第7参 栈 ) = %p (相对 %+td 字节)  <-- 跳到高地址!\n", (void *)&g, (char *)&g - (char *)&local_anchor);
    printf("  &h (第8参 栈 ) = %p (相对 %+td 字节)  <-- 紧邻 &g + 8!\n", (void *)&h, (char *)&h - (char *)&local_anchor);
    return a + b + c + d + e + f + g + h;
}

// 实验组 B：Microsoft x64 ABI（4 寄存器落 Shadow Space + 第 5~8 参溢栈）
__attribute__((ms_abi, noinline))
long long probe_ms(long long a, long long b, long long c, long long d,
                   long long e, long long f, long long g, long long h) {
    long long local_anchor = 0xdeadbeef;
    printf("=== Microsoft x64 ABI (Windows x64, 8 参数) ===\n");
    printf("  &local_anchor = %p (基准 +0)\n", (void *)&local_anchor);
    printf("  &a (第1参 RCX->Shadow+0) = %p (相对 %+td 字节)\n", (void *)&a, (char *)&a - (char *)&local_anchor);
    printf("  &d (第4参 R9 ->Shadow+24)= %p (相对 %+td 字节)\n", (void *)&d, (char *)&d - (char *)&local_anchor);
    printf("  &e (第5参 栈 溢出槽 0)   = %p (相对 %+td 字节)  <-- 紧接 Shadow Space 之上!\n", (void *)&e, (char *)&e - (char *)&local_anchor);
    printf("  &h (第8参 栈 溢出槽 3)   = %p (相对 %+td 字节)\n", (void *)&h, (char *)&h - (char *)&local_anchor);
    return a + b + c + d + e + f + g + h;
}

int main(void) {
    long long s1 = probe_sysv(0x1111, 0x2222, 0x3333, 0x4444,
                              0x5555, 0x6666, 0x7777, 0x8888);
    long long s2 = probe_ms(0x1111, 0x2222, 0x3333, 0x4444,
                            0x5555, 0x6666, 0x7777, 0x8888);
    printf("求和校验：s1 = 0x%llx, s2 = 0x%llx\n", s1, s2);
    return 0;
}
```

在 Linux x86-64（GCC 13.3）下编译运行：

```bash
gcc -O0 -fno-stack-protector -mno-red-zone -g ParamProbe.c -o param_probe
./param_probe
```

实测运行输出（注意观察两组指针地址的惊人规律！）：

```text
=== System V AMD64 (Linux x86-64, 8 参数) ===
  &local_anchor = 0x7ffdf371ff68 (基准 +0)
  &a (第1参 RDI) = 0x7ffdf371ff58 (相对 -16 字节)
  &b (第2参 RSI) = 0x7ffdf371ff50 (相对 -24 字节)
  &f (第6参 R9 ) = 0x7ffdf371ff30 (相对 -56 字节)
  &g (第7参 栈 ) = 0x7ffdf371ff80 (相对 +24 字节)  <-- 跳到高地址!
  &h (第8参 栈 ) = 0x7ffdf371ff88 (相对 +32 字节)  <-- 紧邻 &g + 8!
=== Microsoft x64 ABI (Windows x64, 8 参数) ===
  &local_anchor = 0x7ffdf371fe88 (基准 +0)
  &a (第1参 RCX->Shadow+0) = 0x7ffdf371ff50 (相对 +200 字节)
  &d (第4参 R9 ->Shadow+24)= 0x7ffdf371ff68 (相对 +224 字节)
  &e (第5参 栈 溢出槽 0)   = 0x7ffdf371ff70 (相对 +232 字节)  <-- 紧接 Shadow Space 之上!
  &h (第8参 栈 溢出槽 3)   = 0x7ffdf371ff88 (相对 +256 字节)
求和校验：s1 = 0x26664, s2 = 0x26664
```

仔细核对上面两组实测地址：
1. **System V 组出现了明显的“断层跳跃”**：前 6 参 `a..f` 住在局部锚点下方的负偏移低地址（`...ff58` 一路向下到 `...ff30`），而到了第 7 参 `g`（`...ff80`）突然向上越过 Saved RBP 和返回地址跳到高地址，`&h`（`...ff88`）恰好等于 `&g + 8`！
2. **Microsoft x64 组实现“8 参大一统无缝连续”**：算一下 `&a` 到 `&h` 的差值——`0x...ff88 - 0x...ff50 = 0x38 = 56 = 7 × 8` 字节！特别是第 4 参 `&d`（`...ff68`）与第 5 参 `&e`（`...ff70`）之间**正好相差 8 字节**，完美印证了 Shadow Space 的连续性设计！（顺便解释为何 `probe_ms` 里 `&local_anchor` 距离 `&a` 达 `+200` 字节：因为 `probe_ms` 遵守 `ms_abi` 且内部调用了 System V 的 `printf`，GCC 在序言中额外保存了被 `ms_abi` 视为非易失性的寄存器如 `RDI/RSI/XMM6–XMM15`！）

### 2. 备好第 25 课精讲靶标：纯算法极简版 `TooManyMinimal.c`

为了排除 `printf` 调用带来的寄存器保存干扰、像 OST2 原课一样看到最纯粹的多参汇编，请把下面这份极简代码准备好，并用 GCC 编译（实验完成后记得删除临时文件）：

```c
// TooManyMinimal.c — 第 25 课精讲对照靶标（同时包含 5 参双 ABI 与 8 参 SysV）
__attribute__((noinline))
int func5_sysv(int a, int b, int c, int d, int e) {
    return a + b + c + d + e;
}

__attribute__((ms_abi, noinline))
int func5_ms(int a, int b, int c, int d, int e) {
    return a + b + c + d + e;
}

__attribute__((noinline))
int func8_sysv(int a, int b, int c, int d, int e, int f, int g, int h) {
    return a + b + c + d + e + f + g + h;
}

int main(void) {
    int r1 = func5_sysv(1, 2, 3, 4, 5);
    int r2 = func5_ms(1, 2, 3, 4, 5);
    int r3 = func8_sysv(1, 2, 3, 4, 5, 6, 7, 8);
    return r1 + r2 + r3; // 15 + 15 + 36 = 66 (0x42)
}
```

编译与反汇编命令（同时附上 Intel 与 AT&T 语法对照提示）：

```bash
gcc -O0 -fno-stack-protector -mno-red-zone -g TooManyMinimal.c -o too_many_min

# 以 Intel 语法查看四个核心函数（推荐主视图）
objdump -d -M intel --no-show-raw-insn too_many_min \
  | sed -n '/<func5_sysv>:/,/^$/p; /<func5_ms>:/,/^$/p; /<func8_sysv>:/,/^$/p; /<main>:/,/^$/p'

# 若在默认 AT&T 语法工具中查看，记住核心等价写法：
# Intel: mov eax, DWORD PTR [rbp+0x10]  <==>  AT&T: mov 0x10(%rbp), %eax
# Intel: mov eax, DWORD PTR [rbp+0x30]  <==>  AT&T: mov 0x30(%rbp), %eax
# Intel: push 0x8; push 0x7             <==>  AT&T: push $0x8; push $0x7
```

### 3. 进入第 25 课（`TooManyParameters.c Explanation`）前的自主预测清单

原视频第 24 课（`0:20`）同样把“先猜后看”的主动权交给了学习者。现在请你对着自己编译出来的 `too_many_min` 反汇编，尝试先独立回答以下 4 个问题，再到第 25 课核对逐行精讲：

1. **为什么 `main` 调用 `func5_ms(1, 2, 3, 4, 5)` 时出现了 `sub rsp, 0x8` → `push 0x5` → `sub rsp, 0x20` → `call` → `add rsp, 0x30`？** 这三段加起来为什么刚好是 `0x30`（48 字节）？
2. **为什么 `func5_ms` 里压根没有 `sub rsp, ...` 指令，结尾也没有 `leave` 而是直接 `pop rbp; ret`？** 它的 5 个参数全部存放在哪里？
3. **观察 `main` 调用 `func8_sysv(1..8)` 时，`push 0x8` 和 `push 0x7` 的先后顺序是什么？** 为什么这里没有出现 `sub rsp, 0x8` 对齐填充，而是返回后直接 `add rsp, 0x10`？
4. **对比 `func8_sysv` 读取参数 `f`（第 6 参）、`g`（第 7 参）、`h`（第 8 参）的三条 `mov` 指令**：为什么 `f` 的偏移带负号（`[rbp-0x18]`），而 `g` 和 `h` 突然翻转成了正号（`[rbp+0x10]`、`[rbp+0x18]`）？

> [!TIP]
> **逆向视角衔接：5 秒速读任意多参 API 调用（以 Windows `VirtualAllocEx` 为例）**
> 当你在 x64dbg 或 IDA 中分析一段进程注入恶意代码、遇到 `call VirtualAllocEx`（5 参）时，不必逐行慢吞吞地读完整个函数，直接抬头看 `call` 上方的指令集群：
> - 找 **`RCX`** → 第 1 参 `hProcess`（目标进程句柄）
> - 找 **`RDX`** → 第 2 参 `lpAddress`（期望基址，常为 `0` 即 `xor edx, edx`）
> - 找 **`R8`** → 第 3 参 `dwSize`（申请的 Shellcode 内存大小）
> - 找 **`R9`** → 第 4 参 `flAllocationType`（常为 `0x3000` 即 `MEM_COMMIT | MEM_RESERVE`）
> - 找 **`[rsp+0x20]`** → 第 5 参 `flProtect`（看到 `0x40` 即 `PAGE_EXECUTE_READWRITE`——高危 RWX 内存，警报拉响！）
> 熟悉这套“4 寄存器 + `[rsp+0x20]` 起步”的速查直觉后，你阅读真实恶意样本和大型商业软件的速度会直接跃升一个数量级。

---

## 课后动手小练习

### 练习 1：双 ABI 全参数落位预测（7 参函数）

假设有如下 C 函数签名（所有参数均为 64 位整数）：

```c
long long sum7(long long p1, long long p2, long long p3, long long p4,
               long long p5, long long p6, long long p7);
```

请分别在 **Linux System V AMD64** 与 **Windows x64 ABI**（假设 `sum7` 开头执行了 `push rbp; mov rbp, rsp`）下填写完整映射：
1. 哪些参数通过寄存器传入？分别进入哪个寄存器？
2. 哪些参数溢出到栈上？在 `call sum7` 即将执行的一瞬间，它们相对调用者 `RSP` 的偏移分别是多少？
3. 进入 `sum7` 并完成 `push rbp; mov rbp, rsp` 后，那些溢出栈参相对 `RBP` 的偏移分别是多少？

<details><summary>点击查看参考答案与解析</summary>

1. **Linux System V AMD64（6 寄存器配额）**：
   - **寄存器参数（前 6 参）**：`p1 → RDI`，`p2 → RSI`，`p3 → RDX`，`p4 → RCX`，`p5 → R8`，`p6 → R9`。
   - **溢出栈参（仅第 7 参 `p7`）**：
     - `call` 之前相对调用者 `RSP`：**`[rsp+0x00]`**（注意：因只溢出 1 个栈参即 8 字节，调用者需在其高地址上方垫入 8 字节对齐填充槽 `[rsp+0x08]` 以维持 16 字节对齐！）。
     - 进入 `sum7` 执行 `push rbp; mov rbp, rsp` 后相对 `RBP`：**`[rbp+0x10]`**（越过 `[rbp+0x00]` Saved RBP 和 `[rbp+0x08]` 返回地址）。

2. **Windows x64 ABI（4 寄存器配额 + 32 字节 Shadow Space）**：
   - **寄存器参数（前 4 参）**：`p1 → RCX`，`p2 → RDX`，`p3 → R8`，`p4 → R9`。
   - **溢出栈参（第 5、6、7 参 `p5, p6, p7`）**：
     - `call` 之前相对调用者 `RSP`（前 `0x00..0x1f` 是 32 字节 Shadow Space）：
       - `p5` → **`[rsp+0x20]`**
       - `p6` → **`[rsp+0x28]`**
       - `p7` → **`[rsp+0x30]`**
       - （注：Shadow Space 32B + 3 个栈参 24B = 56B `0x38`，不是 16 的倍数，故还需在 `[rsp+0x38]` 垫 8 字节对齐空槽，总计 `0x40` = 64 字节！）
     - 进入 `sum7` 执行 `push rbp; mov rbp, rsp` 后相对 `RBP`（全部加 `+0x10`）：
       - `p5` → **`[rbp+0x30]`**
       - `p6` → **`[rbp+0x38]`**
       - `p7` → **`[rbp+0x40]`**

</details>

---

### 练习 2：精准计算 16 字节对齐补偿（`sub rsp` 到底减多少？）

假设调用者 `main` 当前的 `RSP` 已经严格对齐到 16 字节边界（末尾为 `0`），接下来准备以“临时压栈 / 减栈 → `call` → `add rsp` 回收”的方式发起函数调用。请计算以下 4 种情形中，为了同时容纳溢出栈参、（若适用）32 字节 Shadow Space 以及满足 `call` 前 16 字节对齐，调用者在 `call` 前总共需要让 `RSP` 向下移动多少字节（十六进制与十进制），其中是否包含 8 字节对齐填充？

1. Linux System V AMD64，调用 **7 参** 函数
2. Linux System V AMD64，调用 **8 参** 函数
3. Windows x64 ABI，调用 **5 参** 函数
4. Windows x64 ABI，调用 **6 参** 函数

<details><summary>点击查看参考答案与解析</summary>

判断公式：设所需原始字节数为 $B_{\text{raw}} = \text{ShadowSpace} + 8 \times N_{\text{stack\_args}}$。由于 `RSP` 初始已是 16 的倍数，只要 $B_{\text{raw}}$ 不是 16 的倍数（即 $N_{\text{stack\_args}}$ 为奇数），就必须向上补齐 8 字节对齐填充！

1. **Linux SysV，7 参**（$N_{\text{stack}} = 7 - 6 = 1$ 个，无 Shadow Space）：
   - $B_{\text{raw}} = 8$ 字节（奇数槽，不对齐）→ 须补 **8 字节填充** → 共移动 **`0x10`（16 字节）**。
2. **Linux SysV，8 参**（$N_{\text{stack}} = 8 - 6 = 2$ 个，无 Shadow Space）：
   - $B_{\text{raw}} = 16$ 字节（偶数槽，天然对齐）→ **无需填充** → 共移动 **`0x10`（16 字节）**。
3. **Windows x64，5 参**（$N_{\text{stack}} = 5 - 4 = 1$ 个，32 字节 Shadow Space）：
   - $B_{\text{raw}} = 32 + 8 = 40$ 字节（`0x28`，不对齐）→ 须补 **8 字节填充** → 共移动 **`0x30`（48 字节）**（正是正文 `func5_ms` 实测的 `add rsp, 0x30`！）。
4. **Windows x64，6 参**（$N_{\text{stack}} = 6 - 4 = 2$ 个，32 字节 Shadow Space）：
   - $B_{\text{raw}} = 32 + 16 = 48$ 字节（`0x30`，天然对齐）→ **无需填充** → 共移动 **`0x30`（48 字节）**。

> 规律速记：在 `RSP` 已对齐的前提下，**奇数个栈参必然需要多垫 8 字节填充，偶数个栈参天然对齐零浪费！**

</details>

---

### 练习 3：混合整数与浮点参数——双 ABI 寄存器路由陷阱实战

观察下面这个同时包含整数与双精度浮点数的 C 函数：

```c
double compute(int a, double b, int c, double d, int e);
```

请分别写出在 **Linux System V AMD64** 与 **Windows x64 ABI** 下，这 5 个参数 `a, b, c, d, e` 各自存放在哪个寄存器或哪个栈槽（标明 `call` 前相对 `RSP` 的偏移），以及最终 `double` 返回值通过哪个寄存器带回？

<details><summary>点击查看参考答案与解析</summary>

1. **Linux System V AMD64（整数寄存器组与 `XMM` 浮点寄存器组各自独立计数！）**：
   - `a`（第 1 个整数）→ **`EDI`**（`RDI` 低 32 位）
   - `b`（第 1 个浮点）→ **`XMM0`**
   - `c`（第 2 个整数）→ **`ESI`**（`RSI` 低 32 位）
   - `d`（第 2 个浮点）→ **`XMM1`**
   - `e`（第 3 个整数）→ **`EDX`**（`RDX` 低 32 位）
   - **是否溢栈**：**否！** 全部 5 个参数都走寄存器！
   - **返回值**：`double` 通过 **`XMM0`** 返回。

2. **Windows x64 ABI（前 4 个位置槽由整数与浮点共享编号，第 5 参起一律溢栈！）**：
   - `a`（位置 1，整数）→ **`ECX`**（`XMM0` 槽被跳过不用于后续参数）
   - `b`（位置 2，浮点）→ **`XMM1`**（`RDX` 槽被跳过不用于后续参数）
   - `c`（位置 3，整数）→ **`R8D`**（`XMM2` 槽被跳过）
   - `d`（位置 4，浮点）→ **`XMM3`**（`R9` 槽被跳过）
   - `e`（位置 5，超出 4 槽上限！）→ **溢栈，位于 `call` 前的 `[rsp+0x20]`**（进入函数保留 `RBP` 后为 `[rbp+0x30]`）！
   - **返回值**：`double` 同样通过 **`XMM0`** 返回。

> 对比可见：仅仅因为规则不同，同一个参数 `e` 在 Linux 里轻松放进 `EDX`，在 Windows 里却被迫溢出到栈上；而 `b` 和 `c` 在两个平台里用的寄存器（`XMM0/ESI` vs `XMM1/R8D`）更是完全不同！这是逆向跨平台浮点/图形代码时的必考细节。

</details>

<!-- NEXT_STEP_NAV_START -->
---

> ⬅️ 上一课：[单参数函数调用的汇编逐行拆解与双 ABI 对照](./23-function-parameters-pass1parameter-c-explanation-architect.md) ｜ 📖 [本课目录](./README.md) ｜ ➡️ 下一课：[TooManyParameters.c 逐行反汇编详解](./25-function-parameters-toomanyparameters-c-explanation-archit.md)
