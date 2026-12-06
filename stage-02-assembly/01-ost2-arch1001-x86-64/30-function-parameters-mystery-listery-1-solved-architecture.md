# 悬疑清单 #1 终极揭秘：为什么空 `main()` 也要 `sub rsp, 28h`？（Function Parameters: Mystery Listery 1 Solved）

> 📍 **当前位置**：[首页](../../README.md) › [🧭 通关向导](../../LEARNING-PATH.md) › [阶段 2](../README.md) › [2.1 x86-64 汇编主课（OST2 Arch1001）](./README.md) › 第 30 / 69 课

> | 项目 | 内容 |
> | :--- | :--- |
> | **所属阶段** | [阶段 2：汇编入门（x86-64 主线 & ARM 选修）](../README.md) |
> | **所属课程** | [2.1 x86-64 汇编主课 — OST2 Architecture 1001](./README.md)（第 30 / 69 课） |
> | **原视频 / 课程直达** | [Function Parameters: Mystery Listery 1 Solved - Architecture 1001: x86-64 Assembly](https://www.youtube.com/watch?v=CNRlNjCP2Qk&list=PLUFkSN0XLZ-m9B0DhHjkXd8foIMuZO1Gd&index=30)（[OST2 官网课程页](https://ost2.fyi/Arch1001)） |
> | **时长 / 章节范围** | 5:50（Function Parameters 单元：悬疑清单 #1 终极破案） |
> | **前置知识** | x86-64 通用寄存器与栈操作、单步追踪示例 `main() -> func()`（第 09–10 课）、悬疑清单 #3 栈对齐规则（第 13–16 课）、`TooManyParameters.c` 与 64 位双 ABI 调用约定（第 24–27 课） |
> | **资料溯源与严谨度标注** | 基于本集原视频元数据与对应核心逆向技术原理编写，原样本逐帧细节与偏移请对照原视频；文中本地实操实验均基于等价 C 源码在 x86-64 Linux（GCC 13.3 `-mabi=ms` + `objdump` + `GDB`）环境下实测验证，可直接复现。 |

## 本节学习目标

完成本节学习与实操后，你应当能够做到以下 5 点：

1. **彻底终结“悬疑清单 #1”**：清晰拆解为什么一个既无局部变量、又不向子函数传递任何参数的 Windows x64 `main()` 函数，在开头依然必须执行 `sub rsp, 28h`（40 字节）并在结尾执行 `add rsp, 28h`——精准将其还原为 **`0x20`（32 字节强制 Shadow Space）+ `0x08`（8 字节 16 字节栈对齐补偿）**。
2. **理解 Shadow Space 的“所有权转移”本质**：明白这 32 字节虽然由**调用者（Caller）**开辟并回收，但在 `CALL` 发生后其使用权归**被调用者（Callee）**所有；即使被调用者声明为 0 参数，调用者也绝不能省去这 32 字节。
3. **掌握 Windows x64 非叶函数的“统一栈帧奇偶公式”**：一眼看穿为什么 Windows x64 函数序言有时是 `sub rsp, 28h`，有时是 `push rbx; sub rsp, 20h`，有时是 `sub rsp, 38h`（传 6 个参数），并能通过 `sub rsp` 数值瞬间反推函数结构。
4. **精准区分 Windows x64 与 Linux System V AMD64 栈帧差异**：用同一份 4 行 C 代码在两种 ABI 下对照编译，实证 Linux 下仅需 `sub rsp, 0x08` 而 Windows 下需要 `sub rsp, 0x28`（差值恰好就是 32 字节 Shadow Space）。
5. **在 Linux 本地用 GCC `-mabi=ms` 与 GDB 亲手抓包 Shadow Space**：能独立编译并单步调试带 `__attribute__((ms_abi))` 的可执行文件，实时观察 `RSP % 16` 从 `8 → 0 → 8` 的周期变化，并在栈内存中亲眼看到被调用者将 `RCX`/`RDX`/`R8`/`R9` 溢写进调用者的 32 字节影子空间。

## 核心英文术语对照表

| 英文术语 | 中文含义 | 本课核心理解 |
| :--- | :--- | :--- |
| **Mystery Listery #1** | 悬疑清单 #1 | OST2 Arch1001 第 09 课埋下的首号悬案：无局部变量、无传参的 `main()` 为何一上来就 `sub rsp, 28h`？本课正式结案 |
| **Shadow Space (Home Space)** | 影子空间（归位区） | Windows x64 ABI 强制规定：任何非叶函数在 `CALL` 前必须在栈顶预留 32 字节（`0x20`），供被调用者保存前 4 个寄存器参数或作临时区 |
| **16-Byte Stack Alignment** | 16 字节栈对齐 | x86-64 双 ABI 铁律：执行 `CALL` 指令前瞬间 `RSP % 16 == 0`（末位十六进制为 `0`），防止 SIMD 指令（如 `MOVAPS`）触发 `#GP` 崩溃 |
| **Leaf Function** | 叶函数 | 函数体内部不再 `CALL` 任何其他函数的函数；在 Windows x64 下不需要为子调用预留 32 字节 Shadow Space |
| **Non-Leaf Function** | 非叶函数 | 内部包含至少一条 `CALL` 指令的函数；在 Windows x64 下必须始终满足 32 字节 Shadow Space + 16 字节对齐双约束 |
| **Register Spilling** | 寄存器溢写（落地） | 编译器（尤其在无优化 `/Od` 或变参函数中）将寄存器参数 `RCX/RDX/R8/R9` 写回内存（即调用者预留的 Shadow Space）的过程 |
| **Prologue / Epilogue** | 函数序言 / 函数尾声 | 函数入口建立栈帧、保存非易失寄存器的指令段（如 `sub rsp, 28h`）与出口释放栈帧恢复现场的指令段（如 `add rsp, 28h; ret`） |
| **Stack Unwinding (`.pdata`)** | 栈展开与异常表 | Windows x64 基于静态元数据表实现无帧指针异常处理（SEH）与调试回溯的机制，要求序言/尾声遵循规范的栈分配布局 |
| **Microsoft x64 ABI** | 微软 x64 应用二进制接口 | Windows 64 位统一调用约定：前 4 参 `RCX/RDX/R8/R9`，强制 32B Shadow Space，无 Red Zone，`RDI`/`RSI` 为非易失寄存器 |
| **System V AMD64 ABI** | System V AMD64 接口 | Linux/macOS/BSD 64 位统一调用约定：前 6 参 `RDI/RSI/RDX/RCX/R8/R9`，无 Shadow Space，叶函数享 128B Red Zone |
| **Red Zone** | 红区 | System V AMD64 独有特性：叶函数可直接使用 `[rsp-128 .. rsp-1]` 而免去 `sub rsp`；Windows x64 因异步中断/异常机制严格禁用红区 |
| **Zero-Extension** | 32 位写入隐式零扩展 | x86-64 硬件铁律：修改 32 位寄存器（如 `sub esp, 0x28`）会将对应 64 位寄存器（`RSP`）高 32 位全部清零，对指针极度危险 |

---

## 一、跨越 21 课的伏笔收束：重温“悬疑清单 #1”与三桩悬案全景

还记得你在本课程第 09 课（*Single Stepping Through the Code in Slides*）和第 10 课（*Visual Studio 单步调试*）中看到的第一个完整 C 程序吗？那段代码简单得不能再简单了：

```c
// 对应 OST2 Arch1001 最初的极简双函数示例核心结构
int func(void) {
    return 0xbeef;    // 叶函数：不调用任何子函数，无局部变量
}

int main(void) {
    return func();    // 非叶函数：无局部变量、无形参、调用 func() 也传 0 个实参
}
```

可当我们把它放进 Visual Studio（Windows x64，关闭内联或开启默认栈帧生成）里反汇编时，`main()` 函数却冷不丁蹦出了让每个零基础学员满头问号的四条指令：

```nasm
; Windows x64 下极简 main() 的经典反汇编（Intel 语法）
main:
    sub     rsp, 28h        ; 【悬疑 #1】没局部变量、也没传参，为什么要减 0x28（40 字节）？！
    call    func            ; 调用 0 参数子函数 func()
    add     rsp, 28h        ; 归还 40 字节栈空间
    ret                     ; 返回到 C 运行时启动代码 (CRT)
```

从第 09 课开始，讲师 Xeno Kovah 故意把这个问题挂上了课堂的 **Mystery Listery（悬疑清单）** 第一位，要求大家先按兵不动，直到把局部变量、栈对齐、多参数传参和 64 位调用约定全部学完，才终于在第 30 课亲手揭晓最终谜底！

随着本课结案，OST2 Architecture 1001 著名的 **Mystery Listery 三部曲** 全部圆满收官：

| 悬疑编号 | 初见汇编时的“反直觉怪象” | 破案课节 | 终极真相（一句话总结） |
| :---: | :--- | :---: | :--- |
| **Mystery #3** | 只有一个 4 字节 `int` 局部变量，为什么 `func()` 却要 `sub rsp, 18h`（24 字节）？ | 第 13–16 课 | **16 字节栈对齐律**（无 `push` 时 `sub` 只能取 `0x08 / 0x18 / 0x28...`）+ MSVC 局部槽位填充与对齐规则 |
| **Mystery #2** | 传递超过 4 个参数时，为什么第 5 个参数放在 `[rsp+20h]` 而不是栈顶 `[rsp+0h]`？ | 第 26 课 | Windows x64 在栈顶留出 **`[rsp+0x00 .. rsp+0x1F]` 共 32 字节 Shadow Space**，第 5 参起只能顺延排在 `+0x20` 之后 |
| **Mystery #1** | `main()` 既没有局部变量，调用 `func()` 也传 0 个参数，为什么还要 `sub rsp, 28h`（40 字节）？ | **第 30 课（本课）** | **`0x28 = 0x20`（Windows x64 强制 32 字节 Shadow Space）+ `0x08`（补齐 `call main` 压入返回地址导致的 8 字节栈错位）** |

下面这张原理拆解图，将 `sub rsp, 28h` 的每一分每一厘（40 个字节）彻底摊开在阳光下：

```mermaid
flowchart TD
    A["CRT 执行 call main 压入 8 字节返回地址"] --> B["进入 main 瞬间: RSP 末位为 8 (未 16 字节对齐)"]
    B --> C["判断 main 属性: 内部含 call func -> 属于非叶函数"]
    C --> D["约束一: Windows x64 ABI 强制预留 Shadow Space = 32 字节 (0x20)"]
    C --> E["约束二: call func 前必须满足 RSP % 16 == 0"]
    D --> F["若只减 0x20: 末位仍为 8 (违规! 将致 SSE 崩溃)"]
    E --> F
    F --> G["追加 8 字节对齐填充 (Alignment Padding = 0x08)"]
    G --> H["总分配量: 0x20 + 0x08 = 0x28 (40 字节)"]
    H --> I["执行 sub rsp, 0x28 后: RSP 末位归 0 且栈顶有完整 32B Shadow Space"]
    I --> J["安全执行 call func"]
```

---

## 二、解剖 `0x28`（40 字节）的两重铁律：Shadow Space 与 16 字节栈对齐

为什么 `0x28` 偏偏是 `0x20 + 0x08`，缺一不可？我们从软硬件底层把这两条铁律彻底讲透。

### 2.1 第一重铁律：`0x20`（32 字节）Shadow Space 为什么连 0 参数调用也不能省？

许多刚接触 Windows x64 ABI 的学习者会产生一个非常合理的质疑：“我明明知道 `func(void)` 一个参数都不要，为什么 `main()` 还要白白给它开辟 32 字节（`4 × 8` 字节）的 Shadow Space（微软官方文档亦称 *Home Space* 或 *Parameter Homing Area*）？”

原因有三层，层层紧扣：

1. **ABI 契约的绝对统一性（不依赖调用点猜测被调函数实现）**：
   Windows x64 ABI 白纸黑字规定：**只要一个函数准备执行 `CALL`，调用者就必须在 `CALL` 之前把栈顶最低的 32 字节 `[rsp+0x00 .. rsp+0x1F]` 完整划拨给被调用者**，不管被调用者在 C 语言原型里写了 0 个、1 个、2 个还是 10 个参数。
2. **所有权转移——被调用者可以拿这 32 字节干任何事！**
   一旦 `call func` 执行完毕，原本属于调用者的 `[rsp+0x00 .. rsp+0x1F]`（从被调用者视角看，因为 `call` 压入了 8 字节返回地址，这块区域立刻变成了 **`[rsp+0x08 .. rsp+0x27]`**）就合法地归属 `func` 自由支配！被调用者常见有三种合法用法：
   - **Debug 模式溢写参数（Register Spilling）**：把 `RCX`、`RDX`、`R8`、`R9` 依次写进 `[rsp+0x08]`、`[rsp+0x10]`、`[rsp+0x18]`、`[rsp+0x20]`，让调试器随时按地址查看所有参数；
   - **可变参数函数（`va_list` / `printf`）的连续内存拼接**：把 4 个寄存器参数依次落盘到 `[rsp+0x08 .. rsp+0x20]` 后，它们正好与调用者放在 `[rsp+0x28]` 起的第 5、第 6……个栈参数**首尾无缝相连，拼成一整块连续数组**！于是 `va_arg` 只需要简单做指针 `+8` 就能顺畅遍历所有变参，极其优雅！
   - **Release 优化模式的“免费临时保存区（Free Scratch Space）”**：即使一个函数根本没有 4 个参数（甚至只有 0 个参数！），优化器（MSVC `/O2`、Clang、GCC `-mabi=ms`）完全可以合法地把 `[rsp+0x08]`、`[rsp+0x10]` 当作免费槽位来保存非易失寄存器（例如 `mov [rsp+0x08], rbx; mov [rsp+0x10], rsi`）或存放局部变量，从而省去一次 `push`/`pop` 或 `sub rsp`！**如果调用者自作聪明因为对方是 0 参数而偷工减料没分配 Shadow Space，被调用者一旦往 `[rsp+0x08]` 写入，就会直接踩爆调用者自己的局部变量甚至返回地址！**
3. **支持无帧指针（Frameless）调试与 `.pdata` 异常展开**：
   Windows x64 默认省略 `RBP` 帧指针，靠 PE 文件中的 `.pdata` / `.xdata` 静态展开表追踪每一层栈帧，统一且规范的调用者预留区极大简化了堆栈回溯与结构化异常处理（SEH）。

### 2.2 第二重铁律：`0x08`（8 字节）对齐补偿与指令级硬件影响

现在来看另外 **8 个字节（`0x08`）** 从何而来。

回想我们在第 13 课推演过的 **16 字节栈对齐律**：在执行任何 `CALL` 指令的**前一瞬间**，必须保证 `RSP % 16 == 0`（十六进制地址末位是 `0`）。原因在于 x86-64 的 128 位 SSE/AVX 指令（例如 `movaps xmmword ptr [rsp+0x10], xmm0`）要求内存操作数地址必须 16 字节对齐，否则 CPU 硬件立刻抛出 **通用保护异常（`#GP`, General Protection Fault）** 杀死进程。

让我们精确追踪 `main()` 执行期间的每一条指令对 `RSP` 与标志位 `RFLAGS` 的影响（假设进入 CRT 调用 `main` 前，`RSP = 0x00007FFFFFFFCFF0`，末位为 `0`）：

1. **CRT 执行 `call main`**：
   - CPU 压入 8 字节返回地址（`RSP ← 0x7FFFFFFFCFF0 - 8 = 0x7FFFFFFFCFE8`）。
   - **刚进入 `main()` 第 1 条指令时**：`RSP` 末位变成 **`8`**（`0x...FE8 % 16 == 8`，处于“差 8 字节对齐”状态）。
2. **`main()` 执行 `sub rsp, 0x28`（机器码 `48 83 EC 28`）**：
   - 算术运算：`RSP ← 0x7FFFFFFFCFE8 - 0x28 = 0x7FFFFFFFCFC0`。
   - **检查末位**：`0x...FC0 % 16 == 0`（**完美恢复 16 字节对齐！**）。
   - **检查标志位 `RFLAGS`**：`SUB` 是算术减法指令，会更新 `ZF`、`SF`、`CF`、`OF`、`PF`、`AF`。在正常用户态栈地址范围（如 `0x7FFFFFFF...`）内相减不会得到 0、不会变成负数（最高位 bit 63 为 0）、不会发生无符号借位或有符号溢出，因此结果通常为 **`ZF=0, SF=0, CF=0, OF=0`**。
   - **注意位宽**：指令前缀 `48`（`REX.W`）确保操作对象是 64 位寄存器 **`RSP`**，绝非 32 位 `ESP`！
3. **`main()` 执行 `call func`**：
   - 此时 `RSP = 0x7FFFFFFFCFC0`（16 字节对齐），且 `[rsp+0x00 .. rsp+0x1F]`（即 `0x...FC0 .. 0x...FDF`）正是完整的 32 字节 Shadow Space！
   - `call func` 压入 8 字节返回地址，`RSP` 变为 `0x7FFFFFFFCFB8`（末位又回到 `8`，完美交给 `func`！）。
4. **`func` 执行 `ret` 返回后，`main()` 执行 `add rsp, 0x28`（机器码 `48 83 C4 28`）**：
   - `RSP ← 0x7FFFFFFFCFC0 + 0x28 = 0x7FFFFFFFCFE8`（精准回到 `main()` 入口时指向 CRT 返回地址的位置！）。
   - `ADD` 同样更新 `RFLAGS`（正常栈地址下 `ZF=0, SF=0, CF=0, OF=0`），**不影响 `RAX`/`EAX` 中的返回值 `0xbeef`**！
5. **`main()` 执行 `ret`（机器码 `C3`）**：
   - 弹出 `[0x7FFFFFFFCFE8]` 处的 CRT 返回地址到 `RIP`，`RSP ← 0x7FFFFFFFCFF0`，栈完美平衡！

### 2.3 全景对齐栈帧图：`main()` 与 `func()` 交接瞬间的每一字节

把上面的动态过程定格成一张精确到 8 字节槽位的栈帧解剖图（以我们下文第 4 节实测 GDB 捕获的真实地址模型为例）：

```text
高地址 (High Memory)
+====================+========================+====================================================+
|    栈内存地址       |       内存内容 (8B)     |   栈帧归属与语义解释                                 |
+====================+========================+====================================================+
|  0x7fffffffcff0    |  [CRT 调用者栈帧...]    | <--- call main 前 RSP (末位 0, 16B 对齐!)           |
+--------------------+------------------------+----------------------------------------------------+
|  0x7fffffffcfe8    |  RetAddr -> CRT        | <--- 进入 main 瞬间 RSP (末位 8, 未对齐)             |
+====================+========================+====================================================+
|  0x7fffffffcfe0    |  [8B Alignment Pad]    | <--+ main 视角 [rsp+0x20] / func 视角 [rsp+0x28]   |
+--------------------+------------------------+    |   8 字节对齐填充 (0x08)                        |
|  0x7fffffffcfd8    |  Shadow Slot 4 (R9)    |    | main 视角 [rsp+0x18] / func 视角 [rsp+0x20]     |
|  0x7fffffffcfd0    |  Shadow Slot 3 (R8)    |    | main 视角 [rsp+0x10] / func 视角 [rsp+0x18]     |
|  0x7fffffffcfc8    |  Shadow Slot 2 (RDX)   |    | main 视角 [rsp+0x08] / func 视角 [rsp+0x10]     |
|  0x7fffffffcfc0    |  Shadow Slot 1 (RCX)   | <--+ main 视角 [rsp+0x00] / func 视角 [rsp+0x08]     |
|                    |                        |      === 上方共 0x20 (32B) Shadow Space ===        |
|                    |                        |      === 总计 sub rsp, 0x28 (40B), RSP 末位 0! ===  |
+====================+========================+====================================================+
|  0x7fffffffcfb8    |  RetAddr -> main       | <--- call func 后进入 func 瞬间 RSP (末位 8)        |
+====================+========================+====================================================+
低地址 (Low Memory)
```

> [!TIP]
> **逆向视角衔接：看一眼序言的 `sub rsp` 末位十六进制数字，就能秒算是否漏看了 `push`！**
> 在 Windows x64 二进制中，由于进入函数瞬间 `RSP` 末位永远是 `8`：
> - 若序言有 **偶数个（0、2、4…）** `push reg` 指令，每条 `push` 减 8 字节，压完后 `RSP` 末位**仍是 `8`**，因此随后的 `sub rsp, N` 中的 `N` **必定以 `8` 结尾**（`0x28`、`0x38`、`0x48`、`0x58`…）！
> - 若序言有 **奇数个（1、3、5…）** `push reg` 指令（例如经典的 `push rbp; mov rbp, rsp` 或 `push rbx`），压完后 `RSP` 末位**已经变成 `0`**，因此随后的 `sub rsp, N` 中的 `N` **必定以 `0` 结尾**（`0x20`、`0x30`、`0x40`、`0x50`…）！
> 这个“奇偶互补律”在 IDA Pro / x64dbg 静态分析中极其好用——如果你看到某个 Windows x64 函数开头既没 `push` 又只 `sub rsp, 20h`，且后面还 `call` 了 API，那几乎可以断定它是一段手写汇编或有 Bug 的 Shellcode！

---

## 三、为什么 `sub rsp` 有时是 `20h`，有时是 `28h`，有时是 `38h`？—— 统一栈帧公式

理解了 `0x28` 的本质后，我们可以一次性把 Windows x64 所有非叶函数的栈帧大小纳入一条**统一数学公式**，把 Mystery #1、#2、#3 融会贯通！

### 3.1 Windows x64 非叶函数统一栈帧公式

设一个非叶函数在序言中压入了 $N_{\text{push}}$ 个 8 字节非易失寄存器（如 `RBX`、`RBP`、`RDI`、`RSI`、`R12`–`R15`），函数体内局部变量需要 $L$ 字节，且函数内所有 `CALL` 调用中**最多**需要通过栈传递 $K$ 个额外参数（即总参数数超过 4 个时，$K = \max(0, \text{MaxArgs} - 4)$）：

$$\text{MinAlloc} = \underbrace{32}_{\text{Shadow Space (0x20)}} + \underbrace{8 \times K}_{\text{第 5+ 栈参数槽}} + \underbrace{L}_{\text{局部变量与填充}}$$

随后，编译器将 $\text{MinAlloc}$ 向上取整为满足 **16 字节对齐奇偶律** 的最小 `FrameAlloc`：

$$(8 + 8 \times N_{\text{push}} + \text{FrameAlloc}) \equiv 0 \pmod{16}$$

代入几个在真实 Windows PE 文件里天天见到的经典组合，立刻豁然开朗：

| 场景编号 | 序言保存寄存器数 $N_{\text{push}}$ | 局部变量 $L$ | 最大调用实参数（溢出栈参 $K$） | 理论最小需求 $\text{MinAlloc}$ | 对齐后实际指令 | 逐项拆解 |
| :---: | :---: | :---: | :---: | :---: | :--- | :--- |
| **场景 A（Mystery #1）** | 0 个 | 0 B | 0～4 参（$K=0$） | `0x20` (32 B) | **`sub rsp, 0x28`** | `0x20` Shadow + `0x08` 对齐 |
| **场景 B（保存 `RBX` 或 `RBP`）** | 1 个（如 `push rbx`） | 0 B | 0～4 参（$K=0$） | `0x20` (32 B) | **`push rbx; sub rsp, 0x20`** | `push` 已对齐，仅需 `0x20` Shadow |
| **场景 C（Mystery #2 联结）** | 0 个 | 0 B | 6 参（$K=2$） | `0x30` (48 B) | **`sub rsp, 0x38`** | `0x20` Shadow + `0x10`（第 5/6 参）+ `0x08` 对齐 |
| **场景 D（Mystery #3 联结）** | 0 个 | 4 B（1 个 `int`） | 叶函数（无 `CALL`） | `0x04` (4 B) | **`sub rsp, 0x18`**（MSVC `/Od`）或 **`0x08`** | 叶函数无 Shadow Space！只需满足 `(8+N)%16==0` 及编译器局部块策略 |

### 3.2 双 ABI 终极横评：为什么 Linux 同样的 `main()` 只要 `sub rsp, 0x08`？

为了让“Windows x64 vs Linux System V AMD64”的差异深深印在脑子里，下面给出两套 64 位主流 ABI 在相同任务下的核心机制对比表：

| 对比维度 | Windows x64（Microsoft x64 ABI） | Linux / macOS x86-64（System V AMD64 ABI） |
| :--- | :--- | :--- |
| **前几个整型/指针参数寄存器** | **4 个**：`RCX`, `RDX`, `R8`, `R9` | **6 个**：`RDI`, `RSI`, `RDX`, `RCX`, `R8`, `R9` |
| **前几个浮点参数寄存器** | **4 个**：`XMM0`–`XMM3`（与整型按位序共享槽位） | **8 个**：`XMM0`–`XMM7`（与整型独立计数） |
| **强制 Shadow Space（影子空间）** | **有！32 字节（`0x20`）**，所有非叶调用必留 | **无（0 字节）** |
| **Red Zone（叶函数红区）** | **无（0 字节，严禁使用 `[rsp-N]`）** | **有！128 字节（`[rsp-128 .. rsp-1]`）** |
| **调用前 16 字节栈对齐** | **强制要求**（`RSP % 16 == 0`） | **强制要求**（`RSP % 16 == 0`） |
| **空非叶 `main()` 仅调用外部 0 参函数（无帧指针）** | **`sub rsp, 0x28`**（32B Shadow + 8B 对齐） | **`sub rsp, 0x08`**（仅 8B 对齐！） |
| **非易失（Callee-Saved）通用寄存器** | `RBX`, `RBP`, **`RDI`, `RSI`**, `R12`–`R15` | `RBX`, `RBP`, `R12`–`R15`（注意 `RDI`/`RSI` 为易失！） |

看表里倒数第二行：**同样一段调用外部 0 参函数的极简 `main()`，Linux 是 `sub rsp, 0x08`，Windows 是 `sub rsp, 0x28`，两者恰好相差 `0x20`（32 字节）——这就是 Shadow Space 最赤裸、最无可辩驳的实验证明！**

---

## 四、本地可复现双 ABI 实验：在 Linux 上用 GCC `-mabi=ms` 与 GDB 亲眼捉住 `sub rsp, 28h` 与 Shadow Space

你可能正在 Linux 环境下自学本教程，手头并没有安装庞大的 Visual Studio。好消息是：**Linux 下的 GCC 原生支持 `-mabi=ms` 编译选项和 `__attribute__((ms_abi))` 函数属性！** 我们可以直接在普通 Linux 终端里同时生成 System V 与 Windows x64 两种 ABI 的原生汇编，甚至直接把 `ms_abi` 函数编译进 Linux 可执行程序里用 **GDB 单步运行并直接查看 Shadow Space 里的真实内存数据**！

### 4.1 实验一：4 行代码一锤定音——实证 `0x28 - 0x08 = 0x20`

在 `/tmp` 目录新建 `/tmp/abi_diff.c`：

```c
// /tmp/abi_diff.c — 极简外部函数调用：排除同文件叶函数优化干扰，精准暴露 ABI 栈分配差异
extern int external_func(void);

int main(void) {
    return external_func();
}
```

分别以 **Linux System V 默认 ABI** 与 **Windows x64 ABI（`-mabi=ms`）** 编译并反汇编（`-fcf-protection=none` 用于关闭 Ubuntu 24.04 默认插入的 `endbr64` 指令，使核心序言一目了然）：

```bash
# 1. Linux System V AMD64 ABI (无帧指针模式)
gcc -O1 -fomit-frame-pointer -fcf-protection=none \
    -fno-asynchronous-unwind-tables -fno-stack-protector \
    -c /tmp/abi_diff.c -o /tmp/abi_sysv.o
objdump -d -r -M intel /tmp/abi_sysv.o

# 2. Windows x64 ABI (-mabi=ms，无帧指针模式，等价于 MSVC x64)
gcc -mabi=ms -O1 -fomit-frame-pointer -fcf-protection=none \
    -fno-asynchronous-unwind-tables -fno-stack-protector \
    -c /tmp/abi_diff.c -o /tmp/abi_ms.o
objdump -d -r -M intel /tmp/abi_ms.o
```

以下是 GCC 13.3 实测生成的精确反汇编对照（附 Intel 与 AT&T 双语法标注）：

```nasm
; === 结果 1：Linux System V AMD64 ABI (/tmp/abi_sysv.o) ===
0000000000000000 <main>:
   0: 48 83 ec 08          sub    rsp,0x8         ; 仅需 8 字节恢复 16B 对齐 (AT&T: sub $0x8, %rsp)
   4: e8 00 00 00 00       call   9 <main+0x9>    ; R_X86_64_PLT32 external_func-0x4
   9: 48 83 c4 08          add    rsp,0x8         ; 恢复栈指针 (AT&T: add $0x8, %rsp)
   d: c3                   ret                    ; 返回

; === 结果 2：Windows x64 ABI (/tmp/abi_ms.o) ===
0000000000000000 <main>:
   0: 48 83 ec 28          sub    rsp,0x28        ; 0x20 (32B Shadow Space) + 0x08 (对齐) = 0x28! (AT&T: sub $0x28, %rsp)
   4: e8 00 00 00 00       call   9 <main+0x9>    ; R_X86_64_PLT32 external_func-0x4
   9: 48 83 c4 28          add    rsp,0x28        ; 归还 40 字节栈空间 (AT&T: add $0x28, %rsp)
   d: c3                   ret                    ; 返回
```

一字不差！同一个 4 行 C 文件，仅仅切换一个 `-mabi=ms` 开关，机器码里唯一变化的字节就是 `08` 变成了 `28`（`48 83 ec 08` → `48 83 ec 28`）！

### 4.2 实验二：GDB 活体解剖——亲眼看见 `RSP % 16` 跳变与 Shadow Space 写入实况

下面我们写一个真正可以运行的程序 `/tmp/mystery1_gdb.c`：在标准 Linux `main()` 里调用两个使用 `__attribute__((ms_abi))` 编译的 Windows x64 风格非叶函数：
- `win64_caller_sim()`：完全复刻 Mystery #1，无参调用 `win64_leaf()`；
- `win64_call_sum4()`：同样执行 `sub rsp, 0x28`，然后把 `0x11, 0x22, 0x33, 0x44` 装入 `RCX/RDX/R8/R9` 调用无优化的 `win64_sum4_spill()`，让我们在 GDB 里亲眼抓拍到被调用者如何直接把这 4 个值写进调用者刚开辟出来的 32 字节 Shadow Space！

```c
// /tmp/mystery1_gdb.c — 可在 Linux 直接编译运行与 GDB 单步调试的 Windows x64 Shadow Space 实测实验
#include <stdio.h>

// 使用 ms_abi + O0，触发被调用者将 4 个寄存器参数溢写到调用者 Shadow Space 的经典行为
__attribute__((ms_abi, noinline, optimize("O0")))
int win64_sum4_spill(int a, int b, int c, int d) {
    return a + b + c + d;
}

// 0 参数叶函数（对应原课 func()）
__attribute__((ms_abi, noinline))
int win64_leaf(void) {
    return 0xbeef;
}

// 0 参数非叶调用者（完整复现 Mystery Listery #1: sub rsp, 0x28）
__attribute__((ms_abi, noinline))
int win64_caller_sim(void) {
    return win64_leaf();
}

// 4 参数非叶调用者（同样 sub rsp, 0x28，验证 32B Shadow Space 的真实去向）
__attribute__((ms_abi, noinline))
int win64_call_sum4(void) {
    return win64_sum4_spill(0x11, 0x22, 0x33, 0x44);
}

int main(void) {
    int x = win64_caller_sim();
    int y = win64_call_sum4();
    printf("leaf=0x%x, sum4=0x%x\n", x, y);
    return 0;
}
```

编译、反汇编并运行 GDB 批处理脚本：

```bash
gcc -O1 -fomit-frame-pointer -fcf-protection=none \
    -fno-asynchronous-unwind-tables -fno-stack-protector -no-pie \
    /tmp/mystery1_gdb.c -o /tmp/mystery1_gdb

# 先运行确认输出结果
/tmp/mystery1_gdb

# 查看 4 个 ms_abi 函数的 Intel 语法反汇编
objdump -d -M intel /tmp/mystery1_gdb | sed -n '/<win64_sum4_spill>:/,/<main>:/p'

# 启动 GDB 自动单步追踪 RSP 对齐变化并转储 Shadow Space 内存
gdb -batch -ex "set disassembly-flavor intel" \
    -ex "b *win64_caller_sim" \
    -ex "b *win64_sum4_spill" \
    -ex "run" \
    -ex "printf \"[1] Entry win64_caller_sim: RSP = 0x%lx (mod 16 = %lu)\n\", (unsigned long)\$rsp, (unsigned long)\$rsp % 16" \
    -ex "si" \
    -ex "printf \"[2] After sub rsp, 0x28:    RSP = 0x%lx (mod 16 = %lu)\n\", (unsigned long)\$rsp, (unsigned long)\$rsp % 16" \
    -ex "si" \
    -ex "printf \"[3] Entry win64_leaf:       RSP = 0x%lx (mod 16 = %lu)\n\", (unsigned long)\$rsp, (unsigned long)\$rsp % 16" \
    -ex "c" \
    -ex "printf \"[4] Entry win64_sum4_spill: RSP = 0x%lx (mod 16 = %lu)\n\", (unsigned long)\$rsp, (unsigned long)\$rsp % 16" \
    -ex "si 4" \
    -ex "printf \"[5] After spilling RCX/RDX/R8/R9 to [rsp+0x8..0x20]:\n\"" \
    -ex "x/6gx \$rsp" \
    /tmp/mystery1_gdb
```

以下是本机实测输出（含逐行中文注解）：

**1. 关键反汇编输出**：

```nasm
0000000000401126 <win64_sum4_spill>:
  ; 注意！win64_sum4_spill 完全没有执行 sub rsp！它直接往调用者的 Shadow Space 里写数据！
  401126: 89 4c 24 08          mov    DWORD PTR [rsp+0x8],ecx   ; 写入 Shadow Slot 1 (参数 a = 0x11)
  40112a: 89 54 24 10          mov    DWORD PTR [rsp+0x10],edx  ; 写入 Shadow Slot 2 (参数 b = 0x22)
  40112e: 44 89 44 24 18       mov    DWORD PTR [rsp+0x18],r8d  ; 写入 Shadow Slot 3 (参数 c = 0x33)
  401133: 44 89 4c 24 20       mov    DWORD PTR [rsp+0x20],r9d  ; 写入 Shadow Slot 4 (参数 d = 0x44)
  401138: 8b 54 24 08          mov    edx,DWORD PTR [rsp+0x8]   ; 从 Shadow Slot 1 读回 a
  40113c: 8b 44 24 10          mov    eax,DWORD PTR [rsp+0x10]  ; 从 Shadow Slot 2 读回 b
  401140: 01 c2                add    edx,eax                   ; edx = a + b
  401142: 8b 44 24 18          mov    eax,DWORD PTR [rsp+0x18]  ; 从 Shadow Slot 3 读回 c
  401146: 01 c2                add    edx,eax                   ; edx = a + b + c
  401148: 8b 44 24 20          mov    eax,DWORD PTR [rsp+0x20]  ; 从 Shadow Slot 4 读回 d
  40114c: 01 d0                add    eax,edx                   ; eax = 0xaa (自动清零 RAX 高 32 位)
  40114e: c3                   ret                              ; 返回

000000000040114f <win64_leaf>:
  40114f: b8 ef be 00 00       mov    eax,0xbeef                ; 叶函数：无需 sub rsp，直接赋值返回
  401154: c3                   ret

0000000000401155 <win64_caller_sim>:
  401155: 48 83 ec 28          sub    rsp,0x28                  ; 【Mystery #1 原型复现】0x20 Shadow + 0x08 对齐
  401159: e8 f1 ff ff ff       call   40114f <win64_leaf>       ; 即使调用 0 参数叶函数也必须预留 0x28！
  40115e: 48 83 c4 28          add    rsp,0x28                  ; 栈平衡归还 40 字节
  401162: c3                   ret

0000000000401163 <win64_call_sum4>:
  401163: 48 83 ec 28          sub    rsp,0x28                  ; 同样开辟 40 字节 (32B Shadow + 8B 对齐)
  401167: 41 b9 44 00 00 00    mov    r9d,0x44                  ; 第 4 参数 -> R9D (零扩展至 R9)
  40116d: 41 b8 33 00 00 00    mov    r8d,0x33                  ; 第 3 参数 -> R8D
  401173: ba 22 00 00 00       mov    edx,0x22                  ; 第 2 参数 -> EDX
  401178: b9 11 00 00 00       mov    ecx,0x11                  ; 第 1 参数 -> ECX
  40117d: e8 a4 ff ff ff       call   401126 <win64_sum4_spill> ; 调用，把 Shadow Space 交接给被调者
  401182: 48 83 c4 28          add    rsp,0x28                  ; 回收 40 字节
  401186: c3                   ret
```

**2. GDB 实测运行与内存转储输出**：

```text
leaf=0xbeef, sum4=0xaa

Breakpoint 1, 0x0000000000401155 in win64_caller_sim ()
[1] Entry win64_caller_sim: RSP = 0x7fffffffcfe8 (mod 16 = 8)   <-- 进入瞬间末位为 8！
0x0000000000401159 in win64_caller_sim ()
[2] After sub rsp, 0x28:    RSP = 0x7fffffffcfc0 (mod 16 = 0)   <-- sub 0x28 后末位归 0 (16B 对齐)！
0x000000000040114f in win64_leaf ()
[3] Entry win64_leaf:       RSP = 0x7fffffffcfb8 (mod 16 = 8)   <-- call 压入返回地址，末位变回 8！

Breakpoint 2, 0x0000000000401126 in win64_sum4_spill ()
[4] Entry win64_sum4_spill: RSP = 0x7fffffffcfb8 (mod 16 = 8)
0x0000000000401138 in win64_sum4_spill ()
[5] After spilling RCX/RDX/R8/R9 to [rsp+0x8..0x20]:
0x7fffffffcfb8: 0x0000000000401182  0x0000000000000011          <-- [rsp+0x00] RetAddr | [rsp+0x08] Slot 1 (0x11)
0x7fffffffcfc8: 0x0000000000000022  0x0000000000000033          <-- [rsp+0x10] Slot 2  | [rsp+0x18] Slot 3 (0x33)
0x7fffffffcfd8: 0x0000000000000044  0x0000000000000000          <-- [rsp+0x20] Slot 4  | [rsp+0x28] 8B 对齐填充!
```

请驻足盯着最后三行 GDB 内存转储：
- `0x7fffffffcfb8`：`0x401182` —— 指向 `win64_call_sum4` 中 `add rsp, 0x28` 的返回地址；
- `0x7fffffffcfc0` ～ `0x7fffffffcfdf`：整整齐齐躺着 `0x11`、`0x22`、`0x33`、`0x44` —— 这正是被调用者往调用者 **32 字节（`0x20`）Shadow Space** 里落盘的铁证！
- `0x7fffffffcfe0` ～ `0x7fffffffcfe7`：紧邻上方的 **8 字节（`0x08`）对齐填充槽**，确保了 `0x7fffffffcfe8 - 0x28 = 0x7fffffffcfc0` 严格 16 字节对齐！

### 4.3 实验三：三变体验证统一公式（`0x28` vs `push rbx + 0x20` vs `0x38`）

最后，我们再通过一个 15 行的实验 `/tmp/m1_variants.c`，亲眼验证第 3 节推导的“统一栈帧奇偶公式”：

```c
// /tmp/m1_variants.c — 验证 Windows x64 序言 sub rsp 数值随 push 数与参数个数变化的精确规律
extern int __attribute__((ms_abi)) ext0(void);
extern int __attribute__((ms_abi)) ext6(int a, int b, int c, int d, int e, int f);

// 变体 A: 0 次 push + 0 栈参 -> 0x20 Shadow + 0x08 对齐 = 0x28
__attribute__((ms_abi)) int var_a(void) {
    return ext0();
}

// 变体 B: 1 次 push (保存 x 到非易失寄存器 RBX 跨越 call) -> push 已对齐，仅需 0x20 Shadow!
__attribute__((ms_abi)) int var_b(int x) {
    int t = ext0();
    return t + x;
}

// 变体 C: 0 次 push + 6 参数调用 (2 个溢出栈参) -> 0x20 Shadow + 0x10 栈参 + 0x08 对齐 = 0x38!
__attribute__((ms_abi)) int var_c(void) {
    return ext6(1, 2, 3, 4, 5, 6);
}
```

编译与反汇编命令：

```bash
gcc -O1 -fomit-frame-pointer -fcf-protection=none \
    -fno-asynchronous-unwind-tables -fno-stack-protector \
    -c /tmp/m1_variants.c -o /tmp/m1_variants.o
objdump -d -r -M intel /tmp/m1_variants.o
```

实测反汇编输出：

```nasm
0000000000000000 <var_a>:
   0: 48 83 ec 28          sub    rsp,0x28                  ; 0 push -> 0x20 + 0x08 = 0x28
   4: e8 00 00 00 00       call   9 <var_a+0x9>             ; ext0
   9: 48 83 c4 28          add    rsp,0x28
   d: c3                   ret

000000000000000e <var_b>:
   e: 53                   push   rbx                       ; 1 push -> RSP 已对齐至末位 0！
   f: 48 83 ec 20          sub    rsp,0x20                  ; 仅需 0x20 (32B Shadow Space)！
  13: 89 cb                mov    ebx,ecx                   ; 用非易失寄存器 EBX 暂存第 1 参数 x
  15: e8 00 00 00 00       call   1a <var_b+0xc>            ; ext0（返回值进 EAX，EBX 保证不被破坏）
  1a: 01 d8                add    eax,ebx                   ; eax = ext0() + x
  1c: 48 83 c4 20          add    rsp,0x20
  20: 5b                   pop    rbx                       ; 恢复调用者的 RBX
  21: c3                   ret

0000000000000022 <var_c>:
  22: 48 83 ec 38          sub    rsp,0x38                  ; 0x20 Shadow + 0x10 (第5/6参) + 0x08 对齐 = 0x38!
  26: c7 44 24 28 06 00 00 mov    DWORD PTR [rsp+0x28],0x6  ; 第 6 参数写入 [rsp+0x28]
  2d: 00
  2e: c7 44 24 20 05 00 00 mov    DWORD PTR [rsp+0x20],0x5  ; 第 5 参数写入 [rsp+0x20]
  35: 00
  36: 41 b9 04 00 00 00    mov    r9d,0x4                   ; 第 4 参数 -> R9D
  3c: 41 b8 03 00 00 00    mov    r8d,0x3                   ; 第 3 参数 -> R8D
  42: ba 02 00 00 00       mov    edx,0x2                   ; 第 2 参数 -> EDX
  47: b9 01 00 00 00       mov    ecx,0x1                   ; 第 1 参数 -> ECX
  4c: e8 00 00 00 00       call   51 <var_c+0x2f>           ; ext6
  51: 48 83 c4 38          add    rsp,0x38
  55: c3                   ret
```

验证完所有实验后，请及时清理 `/tmp` 目录中的临时文件：

```bash
rm -f /tmp/abi_diff.c /tmp/abi_sysv.o /tmp/abi_ms.o \
      /tmp/mystery1_gdb.c /tmp/mystery1_gdb \
      /tmp/m1_variants.c /tmp/m1_variants.o
```

> [!TIP]
> **逆向与漏洞开发实战价值：`sub rsp, 28h` 是 Windows x64 恶意软件与 Shellcode 的“生命线”**
> 1. **静态逆向快速勾勒函数画像**：在 IDA Pro 或 Ghidra 中打开一个 64 位 Windows PE 文件，如果看到某函数一上来就是 `sub rsp, 28h` 且没有 `push`，你立刻可以推断出两点高价值信息：它是**非叶函数**，且**自身局部栈帧极小**（除调用子函数必需的 32B Shadow Space `[rsp+0x00..0x1F]` 外，仅余 8 字节槽位 `[rsp+0x20..0x27]`）。在未优化（`/Od`）或 GCC 常见布局下，这类函数往往没有栈局部变量且内部调用实参不超过 4 个；但在 `/O2` 优化编译的真实 Windows PE 中**切忌一概而论**——仍需进一步检查函数体是否借用了调用方预留的 Shadow Space（`sub rsp` 之前的 `[rsp+0x08..0x20]`，或 `sub rsp, 28h` 之后的 `[rsp+0x30..0x48]`）保存 `RBX`/`RSI`/`RDI` 等非易失寄存器或暂存局部变量，以及是否将 `[rsp+0x20..0x27]` 复用为单个 ≤8 字节局部变量或传给子函数的第 5 个栈参数（代入 3.1 节公式，$N_{\text{push}}=0, K=1, L=0$ 时同样恰好对齐到 `0x28`）。
> 2. **编写 Windows x64 Shellcode / API Hook 必守铁律**：无数初学者写 64 位 Windows Shellcode 调用 `WinExec` 或 `MessageBoxA` 时一跑就崩，90% 都是因为忘了两件事——**没在 `call` 前预留 `0x20` Shadow Space**（导致 Windows DLL 覆写你自己的栈数据），或者**没让 `RSP % 16 == 0`**（导致 `kernel32`/`ntdll` 内部的 `movaps` SIMD 指令直接触发 `EXCEPTION_ACCESS_VIOLATION` 崩溃）。记住口诀：**调用任何 Win64 API 前，先确保 `RSP` 16 字节对齐，再空出 32 字节 Shadow Space（或直接 `and rsp, -16; sub rsp, 0x20`）！**

### 4.4 Windows x64 栈帧与 Shadow Space 常见避坑指南

在实际反汇编阅读、动态调试以及编写 64 位汇编补丁时，以下三个细节最容易引发偏移误算或进程崩溃，请务必牢记：

> [!WARNING]
> **三大高频致命坑点与避坑指南**
> 1. **混淆调用者视角与被调用者视角的 `[rsp+0x20]` 偏移！**
>    请务必反复核对第 2.3 节栈图和 `var_c` 反汇编：
>    - 在**调用者 `var_c` 内部（`call` 之前）**：`[rsp+0x00..0x1F]` 是 Shadow Space，因此**第 5 个参数放在 `[rsp+0x20]`**，第 6 个参数放在 `[rsp+0x28]`；
>    - 在**被调用者 `ext6` 入口（`call` 之后）**：由于 `call` 又压入了 8 字节返回地址，所有偏移整体 `+8`！因此 `[rsp+0x08..0x27]` 才是 Shadow Space（`[rsp+0x20]` 变成了第 4 参数 `R9` 的归位槽！），**第 5 个参数位于 `[rsp+0x28]`**，第 6 个参数位于 `[rsp+0x30]`！看反汇编时差这 8 个字节就会把第 4 参和第 5 参张冠李戴！
> 2. **误以为“调用 0 参数函数可以跳过 Shadow Space”**：
>    哪怕被调用函数原型是 `void foo(void)`，在 Windows x64 下它依然合法拥有 `[rsp+0x08 .. rsp+0x27]` 的写入权限。优化器经常借用这 32 字节暂存 `RBX`/`RSI`/`RDI` 或 `XMM` 寄存器，偷省 Shadow Space 会造成极其隐蔽的随机内存踩踏！
> 3. **在 64 位代码中误写 `sub esp, 0x28` 替代 `sub rsp, 0x28`**：
>    受 x86-64 **32 位写入隐式零扩展（Zero-Extension）**规则约束，执行 `sub esp, 0x28` 会把 64 位栈指针 `RSP` 的高 32 位瞬间清零（例如把 `0x00007FFFFFFFCFE8` 变成 `0x00000000FFFFCFC0`），下一条任何访问栈的指令都会立即触发段错误（Segmentation Fault）！操作栈指针时必须始终使用 64 位寄存器名 **`RSP`**。

---

## 课后动手小练习

### 练习 1：Windows x64 栈帧大侦探

下面给出三个在 Windows x64 二进制（无优化或轻度优化，且均包含子函数 `CALL`）中观察到的函数序言。已知刚进入每个函数第一条指令时，`RSP = 0x000000F41020FE08`（末位为 `8`）：

```nasm
; 序言 1
func1:
    sub     rsp, 28h

; 序言 2
func2:
    push    rdi
    push    rsi
    sub     rsp, 38h

; 序言 3
func3:
    push    rbp
    mov     rbp, rsp
    sub     rsp, 20h
```

请逐一回答：
1. 三个序言执行完毕后，`RSP` 的精确十六进制值分别是多少？是否都满足 `CALL` 前的 16 字节对齐要求？
2. 在 **`func2`** 内部（执行完 `sub rsp, 38h` 之后），如果调用者在调用 `func2` 时传入了 5 个整型参数，那么 **`func2` 的第 1 参数的 Shadow Space 槽** 以及 **第 5 参数** 分别位于 `[rsp + ?]`？

<details><summary>点击查看参考答案与解析</summary>

1. **各序言执行后的精确 `RSP` 与对齐校验**：
   - **`func1`**：`0x000000F41020FE08 - 0x28 = 0x000000F41020FDE0`（末位 `0`，`% 16 == 0`，对齐！）。
   - **`func2`**：`push rdi`（`-8`）+ `push rsi`（`-8`）+ `sub rsp, 0x38`（`-0x38`），总计减去 `0x48`（72 字节）：
     `0x000000F41020FE08 - 0x48 = 0x000000F41020FDC0`（末位 `0`，`% 16 == 0`，对齐！因为 2 次 `push` 是偶数，所以 `sub rsp` 仍以 `8` 结尾）。
   - **`func3`**：`push rbp`（`-8`）+ `sub rsp, 0x20`（`-0x20`），总计减去 `0x28`（40 字节）：
     `0x000000F41020FE08 - 0x28 = 0x000000F41020FDE0`（末位 `0`，`% 16 == 0`，对齐！因为 1 次 `push` 是奇数，所以 `sub rsp` 以 `0` 结尾）。

2. **定位 `func2` 的入参槽位（极其经典的逆向偏移计算！）**：
   - 进入 `func2` 瞬间（`RSP_entry = 0x...FE08`）：
     - `[RSP_entry + 0x00]` = 返回地址
     - `[RSP_entry + 0x08]` = 第 1 参数（`RCX`）的 Shadow Space 槽
     - `[RSP_entry + 0x10]` = 第 2 参数（`RDX`）槽
     - `[RSP_entry + 0x18]` = 第 3 参数（`R8`）槽
     - `[RSP_entry + 0x20]` = 第 4 参数（`R9`）槽
     - `[RSP_entry + 0x28]` = **第 5 参数**
   - 执行完 `push rdi; push rsi; sub rsp, 0x38` 后，当前 `RSP` 向下移动了 `0x08 + 0x08 + 0x38 = 0x48` 字节，因此 `RSP_entry = rsp + 0x48`！
   - 代入得：
     - **第 1 参数 Shadow Space 槽**：`[rsp + 0x48 + 0x08] = [rsp + 0x50]`；
     - **第 5 参数**：`[rsp + 0x48 + 0x28] = [rsp + 0x70]`！

</details>

### 练习 2：手写 Windows x64 Shellcode 的崩溃排查

一位安全研究员编写了一段极简 Windows x64 汇编片段，准备在入口函数（刚由 `call shellcode` 进入，此时 `RSP % 16 == 8`）中调用 `ExitProcess(0)`。他记得 Windows x64 需要 32 字节 Shadow Space，于是写下：

```nasm
shellcode:
    sub     rsp, 0x20       ; 预留 32 字节 Shadow Space
    xor     ecx, ecx        ; 第 1 参数 uExitCode = 0 (同时清零 RCX 高 32 位)
    call    rax             ; 假设 RAX 中已保存 kernel32!ExitProcess 地址
```

结果在真实 Windows 10/11 环境下调试运行，进程在 `ntdll.dll` 深处执行一条 `movaps xmmword ptr [rsp+0x30], xmm0` 时当场触发访问冲突（`0xC0000005`）崩溃！请解释崩溃的精确根因，并给出两种正确的修复方案。

<details><summary>点击查看参考答案与解析</summary>

- **精确根因**：
  刚通过 `call shellcode` 进入时，`RSP % 16 == 8`（末位为 `8`）。执行 `sub rsp, 0x20` 后，由于 `0x20` 是 16 的倍数，`RSP` 末位**仍然是 `8`**！带着未对齐的 `RSP` 执行 `call rax` 进入 `ExitProcess` 后，系统 DLL 内部假定调用者遵守了 Windows x64 ABI 并在栈上做 16 字节对齐的 `movaps` 向量写入，结果目标地址 `[rsp+0x30]` 末位为 `8`（非 16 字节对齐），触发硬件 `#GP` 异常（在 Windows 用户态表现为 `0xC0000005` Access Violation）。
- **修复方案 1（已知入口 `RSP % 16 == 8`）**：
  将 `sub rsp, 0x20` 改为 **`sub rsp, 0x28`**（32B Shadow Space + 8B 对齐），使 `call rax` 前 `RSP % 16 == 0`。
- **修复方案 2（通用防御式 Shellcode 写法——即使不知道入口 `RSP` 是否对齐也 100% 安全）**：
  ```nasm
  shellcode:
      and     rsp, -16        ; 强行将 RSP 向下对齐到 16 字节边界 (0xFFFFFFFFFFFFFFF0)
      sub     rsp, 0x20       ; 此时已对齐，再留 32 字节 Shadow Space，依然保持 16B 对齐！
      xor     ecx, ecx        ; uExitCode = 0
      call    rax             ; 安全调用 ExitProcess(0)
  ```
  （注意：如果该片段之后还需要 `ret` 返回，则需先保存原 `RSP` 到非易失寄存器如 `RBP` 并在 `ret` 前恢复。）

</details>

### 练习 3：跨平台 ABI 翻译演练（Windows x64 → Linux System V AMD64）

回顾第 4.3 节实测得到的 Windows x64 六参数调用函数 `var_c`：

```nasm
; Windows x64 ABI (调用 ext6(1, 2, 3, 4, 5, 6))
var_c_win64:
    sub     rsp, 0x38
    mov     DWORD PTR [rsp+0x28], 0x6
    mov     DWORD PTR [rsp+0x20], 0x5
    mov     r9d, 0x4
    mov     r8d, 0x3
    mov     edx, 0x2
    mov     ecx, 0x1
    call    ext6
    add     rsp, 0x38
    ret
```

请手动将其“翻译”为等价的 **Linux System V AMD64 ABI**（无帧指针优化模式、Intel 语法）汇编代码，并说明为什么栈空间从 `0x38`（56 字节）骤降到了仅需 **`0x08`（8 字节）**！

<details><summary>点击查看参考答案与解析</summary>

- **等价 Linux System V AMD64 汇编（Intel 语法）**：
  ```nasm
  var_c_sysv:
      sub     rsp, 0x8        ; 仅需 8 字节恢复 16B 栈对齐！无 Shadow Space、无溢出栈参！
      mov     r9d, 0x6        ; 第 6 参数 -> R9D
      mov     r8d, 0x5        ; 第 5 参数 -> R8D
      mov     ecx, 0x4        ; 第 4 参数 -> ECX
      mov     edx, 0x3        ; 第 3 参数 -> EDX
      mov     esi, 0x2        ; 第 2 参数 -> ESI
      mov     edi, 0x1        ; 第 1 参数 -> EDI
      call    ext6
      add     rsp, 0x8        ; 恢复栈指针
      ret
  ```
- **为什么狂省 48 字节（`0x38 → 0x08`）？**
  1. **省去 32 字节（`0x20`）Shadow Space**：System V AMD64 不强制要求调用者预留影子空间；
  2. **省去 16 字节（`0x10`）溢出栈参数区**：System V AMD64 提供 **6 个** 整型参数寄存器（`RDI, RSI, RDX, RCX, R8, R9`），`ext6` 的 6 个参数全部装进寄存器，一个字节都不用压栈！
  3. 剩下的仅仅是维持 `CALL` 前 `RSP % 16 == 0` 所必需的 **8 字节（`0x08`）** 对齐填充！

</details>

<!-- NEXT_STEP_NAV_START -->
---

> ⬅️ 上一课：[32 位调用约定深度解析（下）：`stdcall`、`fastcall`、`this…](./29-function-parameters-32-bit-calling-conventions-part-2-arch.md) ｜ 📖 [本课目录](./README.md) ｜ ➡️ 下一课：[函数参数实战与 `LEA` “特殊算术”导入](./31-function-parameters-specialmaths-c-intro-architecture-1001.md)
