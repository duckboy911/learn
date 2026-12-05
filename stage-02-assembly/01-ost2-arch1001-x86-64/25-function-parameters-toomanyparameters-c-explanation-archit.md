# 第 25 课：TooManyParameters.c 逐行反汇编详解——当参数撑爆寄存器，第 5 / 第 7 个参数如何落栈？（Function Parameters: TooManyParameters.c Explanation）

> 📍 **当前位置**：[首页](../../README.md) › [🧭 通关向导](../../LEARNING-PATH.md) › [阶段 2](../README.md) › [2.1 x86-64 汇编主课（OST2 Arch1001）](./README.md) › 第 25 / 69 课

> | 项目 | 内容 |
> | :--- | :--- |
> | **所属阶段** | [阶段 2：汇编入门（x86-64 主线 & ARM 选修）](../README.md) |
> | **所属课程** | [2.1 x86-64 汇编主课 — OST2 Architecture 1001](./README.md)（第 25 / 69 课） |
> | **原视频 / 课程直达** | [Function Parameters: TooManyParameters.c Explanation - Architecture 1001: x86-64 Assembly](https://www.youtube.com/watch?v=tp9ZQDJ-raw&list=PLUFkSN0XLZ-m9B0DhHjkXd8foIMuZO1Gd&index=25)（[OST2 官网课程页](https://ost2.fyi/Arch1001)） |
> | **时长 / 章节范围** | `3:00`（`Function Parameters` 模块：`TooManyParameters.c` 逐行汇编原理解析） |
> | **前置知识** | 第 03–24 课（x86-64 通用寄存器与 32 位零扩展特性、栈帧与 16 字节对齐、`MOV/ADD/SUB/CALL/RET`、`Pass1Parameter.c` 与 `TooManyParameters.c` 实验导入） |
> | **资料溯源与严谨度标注** | 基于本集原视频元数据与对应核心逆向技术原理编写，原样本逐帧细节与偏移请对照原视频；本文全部可复现 C 代码、Intel/AT&T 双语法反汇编（含 `__attribute__((ms_abi))` 模拟 Windows x64 与原生 Linux System V AMD64 双对比）、`-O0`/`-O2` 对比及 GDB 寄存器/栈/标志位实测快照，均在 Ubuntu Linux x86-64（`gcc 13.3.0` + `objdump` + `gdb`）下真实编译运行验证。 |

## 本节学习目标

完成本课精读与本地双 ABI 实验后，你应当能够做到以下 5 点：

1. **彻底掌握 x86-64“寄存器优先、超出落栈”的传参机制**：精确背诵并区分 **Windows x64 ABI（前 4 个整数/指针参数走 `RCX, RDX, R8, R9`，第 5 个起落栈）** 与 **Linux System V AMD64 ABI（前 6 个走 `RDI, RSI, RDX, RCX, R8, R9`，第 7 个起落栈）** 的参数分配边界。
2. **逐行读懂 `TooManyParameters.c` 的调用方（Caller）与被调方（Callee）反汇编**：看清 `caller` 如何在 `CALL` 之前把第 5 个参数写入 `[rsp+0x20]`，并解释为什么 `[rsp+0x00 .. rsp+0x1F]` 会留出一段 32 字节的“神秘空白区”。
3. **精准追踪跨函数调用前后的栈指针与偏移换算**：手绘 `caller` 在 `CALL` 之前、刚进入 `callee`、以及 `callee` 开辟局部变量栈帧并完成**参数归位（Parameter Homing）**后的三阶段 ASCII 栈帧图，彻底告别“同一个 `[rsp+0x20]` 怎么一会是第 5 参数、一会是第 1 参数”的偏移错觉。
4. **验证指令级的寄存器位宽与标志位变化**：理解用 `mov ecx, 0x11` 传递 64 位参数 `uint64_t` 为何不仅合法而且更省字节（32 位写入自动零扩展高 32 位），并能在 GDB 中实测 `add`/`sub` 计算 `0x11 + 0x22 - 0x33 + 0x44 - 0x55` 时 `ZF`/`SF`/`CF`/`OF` 的每一次精确翻转。
5. **从逆向视角辨认优化前后的多参数函数指纹**：对比 `-O0`（参数归位到栈内存）与 `-O2`（寄存器参数不落地，仅溢出参数从 `[rsp+0x28]` 或 `[rsp+0x08]` 直接读取），为第 26 课《Mystery Listery 2 Solved》揭开 Shadow Space 终极奥秘做好铺垫。

## 核心英文术语对照表

| 英文术语 | 中文含义 | 本课核心理解 |
| :--- | :--- | :--- |
| **Calling Convention** | 调用约定 | 编译器与操作系统共同遵守的“函数传参、返回值、栈清理、寄存器保存”二进制契约（ABI 核心） |
| **Register Parameters** | 寄存器传参 | 现代 x86-64 优先用高速 CPU 寄存器传递前 4 个（Windows）或前 6 个（Linux）整数/指针参数 |
| **Argument Spilling (Stack Parameters)** | 参数溢出落栈 | 当实参个数超过约定寄存器上限时，多余参数必须通过栈内存传递（Windows 第 5 个起，Linux 第 7 个起） |
| **Shadow Space / Home Space** | 影子空间 / 归位区 | Windows x64 强制要求调用方在栈顶预留的 32 字节（`0x20`）区域，紧贴在第 5 个栈参数下方 |
| **Parameter Homing** | 参数归位 | 被调函数在无优化（`-O0`/`/Od`）或变参场景下，把 `RCX/RDX/R8/R9` 转存进调用方预留的 Shadow Space |
| **Caller / Callee** | 调用方 / 被调方 | 执行 `CALL` 指令发起调用的函数称为 Caller（如 `main`），被跳转进入执行的函数称为 Callee（如 `func`） |
| **Caller Cleanup** | 调用方清理栈 | 64 位 x86-64 下由 Caller 在 `CALL` 返回后执行 `add rsp, N` 回收栈参数空间，维护栈平衡 |
| **Right-to-Left Order** | 从右向左压栈/装填 | 栈上参数从右向左入栈（低地址放靠前的溢出参数，高地址放靠后的溢出参数），便于按正偏移顺序索引 |
| **Positive Stack Offset** | 正栈偏移（`[rsp+X]` / `[rbp+X]`） | 在被调函数视角下，访问**高于返回地址**的内存区域，专门用于读取调用方传入的栈参数或 Shadow Space |
| **Implicit Zero-Extension** | 隐式 32 位零扩展 | 向 32 位寄存器（如 `ECX`/`R9D`）写入时，x86-64 硬件自动将对应 64 位寄存器高 32 位全部清零 |
| **Red Zone** | 红区 | Linux System V AMD64 专属的 `RSP` 下方 128 字节免分配区，叶函数可将寄存器参数暂存于 `[rbp-0x18..-0x40]` 而不 `sub rsp` |
| **Volatile (Scratch) Registers** | 易失（调用者保存）寄存器 | `RAX, RCX, RDX, R8, R9, R10, R11`（Linux 另含 `RDI, RSI`）；被调函数可自由改写，无需在返回前恢复 |

---

## 一、从 `Pass1Parameter.c` 到 `TooManyParameters.c`：为什么寄存器不够用了？

在前面第 22–23 课的 `Pass1Parameter.c` 中，我们只向子函数传递了 **1 个参数**：
- 在 Windows x64 下，它轻轻松松放进 **`RCX`（或 `ECX`）**；
- 在 Linux System V AMD64 下，它轻轻松松放进 **`RDI`（或 `EDI`）**。

整个过程根本不需要在栈上额外“摆参数”。然而真实世界的 C/C++ 程序（尤其是 Windows API，如 `CreateFileW` 有 7 个参数、`CreateProcessW` 有 10 个参数、`CreateWindowExW` 更是高达 12 个参数！）绝不可能只传 1 个参数。

x86-64 架构虽然拥有 16 个通用寄存器，但并非所有寄存器都能用来传参（`RSP` 必须管栈顶，`RAX` 要留给返回值，`RBX`/`RBP`/`R12`–`R15` 等要留作非易失寄存器保护现场）。因此，两大主流 64 位操作系统各自划定了**寄存器传参上限**：

```mermaid
flowchart TD
    A["C 函数调用: func(p1, p2, ..., pN)"] --> B{"目标平台 ABI 是哪一套?"}
    B -- "Windows x64 ABI (MSVC / MinGW / ms_abi)" --> C["前 4 个整数/指针参数依次装入 RCX, RDX, R8, R9"]
    C --> D["Caller 强制在栈顶预留 32 字节 Shadow Space: rsp+0x00..rsp+0x1F"]
    D --> E{"参数总数 N 是否大于 4?"}
    E -- "否: N 小于等于 4" --> F["无额外栈参数, 补齐 16 字节对齐后执行 CALL"]
    E -- "是: N 大于 4" --> G["第 5 个参数写入 rsp+0x20, 第 6 个写入 rsp+0x28, 依次向高地址排列"]
    B -- "Linux/macOS System V AMD64 ABI (GCC / Clang)" --> H["前 6 个整数/指针参数依次装入 RDI, RSI, RDX, RCX, R8, R9"]
    H --> I["无 Shadow Space! 栈顶不留 32 字节空位"]
    I --> J{"参数总数 N 是否大于 6?"}
    J -- "否: N 小于等于 6" --> K["无额外栈参数, 确保 RSP 16 字节对齐后直接执行 CALL"]
    J -- "是: N 大于 6" --> L["第 7 个起从右向左 PUSH 落栈: 第 7 参数位于 rsp+0x00, 第 8 位于 rsp+0x08"]
```

OST2 Architecture 1001 的 **`TooManyParameters.c`** 正是为此设计的经典教学样本：它定义了一个接收 **5 个 64 位无符号整数参数**（`a, b, c, d, e`）的函数 `func`，在 Windows x64 下恰好把 4 个参数寄存器全部塞满，**逼迫第 5 个参数 `e` 溢出落到栈上**！

为了让你在 Linux 本地一台机器上就能**同时亲手复现 Windows x64 与 Linux System V 两套 ABI 的溢出落栈行为**，我们利用 GCC 内置的 `__attribute__((ms_abi))` 扩展编写等价教学程序 `/tmp/lesson25_demo.c`：
- `func_win`（5 个参数 `0x11..0x55`）：严格遵循 **Windows x64 ABI**，第 5 参数 `e` 落栈；
- `func_sysv`（8 个参数 `0x11..0x88`）：严格遵循 **Linux System V AMD64 ABI**，第 7 参数 `g` 与第 8 参数 `h` 落栈。

### 1.1 完整可复现双 ABI 实验源码

```c
// 文件路径: /tmp/lesson25_demo.c
// 目的: 复现 OST2 Arch1001 TooManyParameters.c 的核心逻辑，并同步对比 Windows x64 与 Linux System V 栈传参
#include <stdint.h>
#include <stdio.h>

// -------------------------------------------------------------------------
// 路线 A: Windows x64 ABI (前 4 参数走 RCX/RDX/R8/R9，第 5 参数 e 溢出到栈上)
// -------------------------------------------------------------------------
__attribute__((noinline, ms_abi))
int func_win(uint64_t a, uint64_t b, uint64_t c, uint64_t d, uint64_t e) {
    int i = (int)(a + b - c + d - e);  // 0x11 + 0x22 - 0x33 + 0x44 - 0x55 = -17 (0xffffffef)
    return i;
}

__attribute__((noinline, ms_abi))
int caller_win(void) {
    return func_win(0x11, 0x22, 0x33, 0x44, 0x55);
}

// -------------------------------------------------------------------------
// 路线 B: Linux System V AMD64 ABI (前 6 参数走 RDI/RSI/RDX/RCX/R8/R9，第 7、8 参数落栈)
// -------------------------------------------------------------------------
__attribute__((noinline))
int func_sysv(uint64_t a, uint64_t b, uint64_t c, uint64_t d,
              uint64_t e, uint64_t f, uint64_t g, uint64_t h) {
    int i = (int)(a + b - c + d - e + f - g + h);  // 0x11+0x22-0x33+0x44-0x55+0x66-0x77+0x88 = 102 (0x66)
    return i;
}

__attribute__((noinline))
int caller_sysv(void) {
    return func_sysv(0x11, 0x22, 0x33, 0x44, 0x55, 0x66, 0x77, 0x88);
}

int main(void) {
    int r1 = caller_win();
    int r2 = caller_sysv();
    printf("Windows x64 (ms_abi)  func_win(0x11..0x55)  = %d (0x%08x)\n", r1, (unsigned int)r1);
    printf("Linux SysV  (AMD64)   func_sysv(0x11..0x88) = %d (0x%08x)\n", r2, (unsigned int)r2);
    return 0;
}
```

在 Linux 终端分别按三种常见编译形态编译（Windows 无帧指针风格、Linux 默认帧指针风格、以及 `-O2` 发布优化版）：

```bash
# 1. 贴近 MSVC x64 /Od 的无帧指针 (-fomit-frame-pointer) 版本，便于逐行对照 OST2 视频结构
gcc -O0 -fno-pie -no-pie -fomit-frame-pointer -fno-stack-protector -g \
    /tmp/lesson25_demo.c -o /tmp/lesson25_win_style

# 2. 标准 Linux GCC -O0 (带 RBP 帧指针) 版本
gcc -O0 -fno-pie -no-pie -fno-stack-protector -g \
    /tmp/lesson25_demo.c -o /tmp/lesson25_sysv_style

# 3. 发布级优化 (-O2) 版本，用于观察寄存器直算与去归位行为
gcc -O2 -fno-pie -no-pie -fomit-frame-pointer -fno-stack-protector \
    /tmp/lesson25_demo.c -o /tmp/lesson25_o2

# 运行验证计算结果
/tmp/lesson25_win_style
```

**实测运行输出**：

```text
Windows x64 (ms_abi)  func_win(0x11..0x55)  = -17 (0xffffffef)
Linux SysV  (AMD64)   func_sysv(0x11..0x88) = 102 (0x00000066)
```

---

## 二、Windows x64（MSVC / GCC `ms_abi`）逐行反汇编深度解剖

现在，我们用 `objdump -d -M intel` 导出 `/tmp/lesson25_win_style` 中 `caller_win` 和 `func_win` 的完整 Intel 语法反汇编，每一条指令都加上精准的中文注释与状态说明。

### 2.1 调用方 `caller_win`：如何在 `CALL` 前把 5 个参数各就各位？

```bash
objdump -d -M intel --disassemble=caller_win /tmp/lesson25_win_style
```

**实测反汇编（Intel 语法：`目标, 源`）**：

```nasm
0000000000401182 <caller_win>:
  401182: f3 0f 1e fa             endbr64                              ; CET 间接跳转保护标记，功能等同于 NOP
  401186: 48 83 ec 38             sub    rsp,0x38                      ; RSP 向下移动 56 字节 (0x38) 开辟调用栈空间:
                                                                       ;   - 入口时因返回地址压栈，RSP 末位为 8
                                                                       ;   - 减去 0x38 后，(0x38 + 8) = 0x40 (16 字节对齐，末位变 0!)
                                                                       ;   - 其中 [rsp+0x00..0x1F] 为 32 字节 Shadow Space
                                                                       ;   - [rsp+0x20..0x27] 存放第 5 个参数 e
                                                                       ;   - [rsp+0x28..0x37] 为 16 字节对齐与栈槽补齐区
  40118a: 48 c7 44 24 20 55 00    mov    QWORD PTR [rsp+0x20],0x55     ; 【关键!】第 5 个参数 e = 0x55 写入 [rsp+0x20] (8 字节)
          00 00                                                        ;   注意: [rsp+0x00 .. rsp+0x1F] 这 32 字节完全空着没写!
  401193: 41 b9 44 00 00 00       mov    r9d,0x44                      ; 第 4 参数 d = 0x44 装入 R9D (硬件自动将 R9 高 32 位清零!)
  401199: 41 b8 33 00 00 00       mov    r8d,0x33                      ; 第 3 参数 c = 0x33 装入 R8D (自动零扩展至 64 位 R8)
  40119f: ba 22 00 00 00          mov    edx,0x22                      ; 第 2 参数 b = 0x22 装入 EDX (自动零扩展至 64 位 RDX)
  4011a4: b9 11 00 00 00          mov    ecx,0x11                      ; 第 1 参数 a = 0x11 装入 ECX (自动零扩展至 64 位 RCX)
  4011a9: e8 88 ff ff ff          call   401136 <func_win>             ; 压入返回地址 0x4011ae (RSP -= 8)，跳转进入 func_win
  4011ae: 48 83 c4 38             add    rsp,0x38                      ; 调用方清理栈空间 (RSP += 0x38)，保持栈平衡
  4011b2: c3                      ret                                  ; 弹出 caller_win 的返回地址跳回 main (返回值已在 EAX 中)
```

请先停下来细品 `caller_win` 里藏着的 **3 个极其关键的硬件与编译器细节**：

1. **为什么传递 `uint64_t`（64 位参数），指令却写 `mov ecx, 0x11`（32 位寄存器）？**
   观察机器码长度就恍然大悟：
   - `b9 11 00 00 00`（`mov ecx, 0x11`）只需要 **5 字节**；
   - 如果硬写 64 位立即数装载 `movabs rcx, 0x11`，需要 `48 b9 11 00 00 00 00 00 00 00` 整整 **10 字节**！
   - 因为 x86-64 硬件有一条铁律：**任何写入 32 位通用寄存器（`EAX/ECX/EDX/R8D/R9D` 等）的指令，都会自动把对应 64 位寄存器的高 32 位清零（Implicit Zero-Extension）**。只要常量值在 `0 .. 0xFFFFFFFF` 范围内，用 `mov ecx, 0x11` 就与 `mov rcx, 0x0000000000000011` **效果 100% 等价**，体积直接省一半！（如果是 16 位 `mov cx, 0x11` 或 8 位 `mov cl, 0x11` 则**不会**清零高位，会保留脏数据——这是 x86-64 经典坑点！）
2. **为什么第 5 个参数 `0x55` 写进了 `[rsp+0x20]`，却把 `[rsp+0x00]` 到 `[rsp+0x1F]` 整整 32 字节空了出来？**
   在 `0x40118a` 这行，`caller_win` 明明把栈顶降到了 `RSP`，却偏偏跳过开头的 `0x20`（32）字节，把第 5 个参数放在 `[rsp+0x20]`。这 32 字节（正好是 `4 × 8` 字节）正是 Windows x64 ABI 的 **Shadow Space**——至于它为何必须存在，下一节看 `func_win` 如何反客为主地往里写数据，你就立刻明白一半，第 26 课则会彻底揭开它的全部设计哲学！
3. **为什么 `sub rsp` 从 0–4 参数函数常见的 `0x28`（40 字节）跳到了 `0x38`（56 字节）？**
   - `0x20`（Shadow Space）+ `0x08`（第 5 参数 `e`）= `0x28` 字节；
   - 编译器将出栈参数区向上按 16 字节阶梯对齐为 `0x30`（48 字节，因此传入第 6 个参数时也无需再扩栈！），再加上抵消入口 8 字节返回地址错位的 `0x08`，最终得出 `0x30 + 0x08 = 0x38`（56 字节）！

### 2.2 被调方 `func_win`：跨帧归位、读取第 5 参数与算术标志位精析

```bash
objdump -d -M intel --disassemble=func_win /tmp/lesson25_win_style
```

**实测反汇编（Intel 语法）**：

```nasm
0000000000401136 <func_win>:
  401136: f3 0f 1e fa             endbr64                              ; CET 间接跳转保护标记
  40113a: 48 83 ec 18             sub    rsp,0x18                      ; 为局部变量 int i 开辟 24 字节 (0x18) 栈帧:
                                                                       ;   入口 RSP 末位为 8 (返回地址), 减 0x18 后末位为 0 (16B 对齐!)

  ; === 阶段 A: 参数归位 (Parameter Homing) —— 把 4 个寄存器参数写入调用方的 Shadow Space! ===
  40113e: 48 89 4c 24 20          mov    QWORD PTR [rsp+0x20],rcx      ; a (0x11) -> [rsp+0x20] (即进入 func 前的 [rsp_caller+0x00]!)
  401143: 48 89 54 24 28          mov    QWORD PTR [rsp+0x28],rdx      ; b (0x22) -> [rsp+0x28] (即 [rsp_caller+0x08]!)
  401148: 4c 89 44 24 30          mov    QWORD PTR [rsp+0x30],r8       ; c (0x33) -> [rsp+0x30] (即 [rsp_caller+0x10]!)
  40114d: 4c 89 4c 24 38          mov    QWORD PTR [rsp+0x38],r9       ; d (0x44) -> [rsp+0x38] (即 [rsp_caller+0x18]!)

  ; === 阶段 B: 逐项计算 int i = (int)(a + b - c + d - e); ===
  401152: 48 8b 44 24 20          mov    rax,QWORD PTR [rsp+0x20]      ; RAX = a = 0x11
  401157: 89 c2                   mov    edx,eax                       ; EDX = 0x11 (高 32 位清零, 因为最终要强转成 32 位 int)
  401159: 48 8b 44 24 28          mov    rax,QWORD PTR [rsp+0x28]      ; RAX = b = 0x22
  40115e: 01 d0                   add    eax,edx                       ; EAX = 0x22 + 0x11 = 0x33 (ZF=0, SF=0, CF=0, OF=0)
  401160: 48 8b 54 24 30          mov    rdx,QWORD PTR [rsp+0x30]      ; RDX = c = 0x33
  401165: 29 d0                   sub    eax,edx                       ; EAX = 0x33 - 0x33 = 0x00 (ZF=1!, SF=0, CF=0, OF=0)
  401167: 48 8b 54 24 38          mov    rdx,QWORD PTR [rsp+0x38]      ; RDX = d = 0x44
  40116c: 01 d0                   add    eax,edx                       ; EAX = 0x00 + 0x44 = 0x44 (ZF=0, SF=0, CF=0, OF=0)
  40116e: 48 8b 54 24 40          mov    rdx,QWORD PTR [rsp+0x40]      ; 【重点!】从 [rsp+0x40] 读取第 5 参数 e = 0x55!
                                                                       ;   0x40 = 0x18(本地帧) + 0x08(返回地址) + 0x20(Shadow Space)
  401173: 29 d0                   sub    eax,edx                       ; EAX = 0x44 - 0x55 = 0xFFFFFFEF (-17)
                                                                       ;   硬件清零 RAX 高 32 位 -> RAX = 0x00000000FFFFFFEF
                                                                       ;   标志位: ZF=0, SF=1(负), CF=1(无符号借位), OF=0(未有符号溢出)
  401175: 89 44 24 0c             mov    DWORD PTR [rsp+0xc],eax       ; 存入局部变量 i (位于 func_win 本地帧 [rsp+0x0c])
  401179: 8b 44 24 0c             mov    eax,DWORD PTR [rsp+0xc]       ; 从局部变量 i 读回返回值 EAX = 0xFFFFFFEF (-17)

  ; === 函数尾声 (Function Epilogue) ===
  40117d: 48 83 c4 18             add    rsp,0x18                      ; 释放 24 字节局部栈帧, RSP 回到返回地址处
  401181: c3                      ret                                  ; 弹出 0x4011ae 到 RIP，返回 caller_win
```

> [!TIP]
> **逆向视角衔接：为什么 MSVC `/Od` 经常把归位写在 `sub rsp` 之前，而 GCC 写在 `sub rsp` 之后？**
> 在原视频使用的 Visual Studio MSVC x64 `/Od` 中，你常会看到 `func` 入口**先归位、再开辟局部帧**：
> ```nasm
> mov  qword ptr [rsp+20h], r9    ; 此时还没 sub rsp，偏移相对“刚进函数时的 RSP”
> mov  qword ptr [rsp+18h], r8
> mov  qword ptr [rsp+10h], rdx
> mov  qword ptr [rsp+8],   rcx
> sub  rsp, 18h                   ; 开辟 24 字节本地帧，此后第 5 参数位于 [rsp+40h]
> ```
> 而在上面 GCC 的反汇编中，是**先 `sub rsp, 0x18`、再归位**，因此每个偏移都整体加上了 `0x18`：`+0x08 → +0x20`、`+0x10 → +0x28`、`+0x18 → +0x30`、`+0x20 → +0x38`，第 5 参数最终同样落在 **`[rsp+0x40]`**！
> **两者操作的是内存中完全相同的 5 个物理地址**！逆向工程师必须养成“把 `RSP` 偏移折算回函数入口基线 `RSP_entry`”的习惯：只要公式满足 `offset - frame_size == 0x08/0x10/0x18/0x20/0x28`，就一眼认出这是第 1/2/3/4/5 个参数！

### 2.3 三阶段 ASCII 栈帧演变图：彻底看穿 `[rsp+0x20]` 的“变身魔术”

初学者读 `TooManyParameters.c` 时最容易晕头转向的问题就是：**“明明在 `caller_win` 里 `[rsp+0x20]` 装的是第 5 个参数 `0x55`，怎么进了 `func_win` 以后 `[rsp+0x20]` 又变成了第 1 个参数 `0x11`？！”**

原因只有一个：**物理内存地址从未动过，动的是基准标尺 `RSP`！** 下面用真实 GDB 实测地址（`0x7fffffffd230`–`0x7fffffffd288`）画出三阶段栈帧变化图，一目了然：

```text
=====================================================================================
  物理地址 (高 -> 低)     [阶段 1: CALL 前]        [阶段 2: 刚进 func]       [阶段 3: sub+归位后]
                         RSP = ...d250           RSP = ...d248            RSP = ...d230
=====================================================================================
0x7fffffffd288  |  caller_win 的返回地址   |  caller_win 的返回地址    |  caller_win 的返回地址
----------------+-------------------------+--------------------------+-----------------------
0x7fffffffd280  |  [对齐填充 8B]           |  [对齐填充 8B]            |  [对齐填充 8B]
0x7fffffffd278  |  [预留槽位 / 填充 8B]    |  [预留槽位 / 填充 8B]     |  [预留槽位 / 填充 8B]
----------------+-------------------------+--------------------------+-----------------------
0x7fffffffd270  |  e = 0x55  ([rsp+0x20]) |  e = 0x55   ([rsp+0x28]) |  e = 0x55 ([rsp+0x40])  <-- 第 5 参数
----------------+-------------------------+--------------------------+-----------------------
0x7fffffffd268  |  <Shadow空>([rsp+0x18]) |  <Shadow空> ([rsp+0x20]) |  d = 0x44 ([rsp+0x38])  <-- R9 归位!
0x7fffffffd260  |  <Shadow空>([rsp+0x10]) |  <Shadow空> ([rsp+0x18]) |  c = 0x33 ([rsp+0x30])  <-- R8 归位!
0x7fffffffd258  |  <Shadow空>([rsp+0x08]) |  <Shadow空> ([rsp+0x10]) |  b = 0x22 ([rsp+0x28])  <-- RDX 归位!
0x7fffffffd250  |  <Shadow空>([rsp+0x00]) |  <Shadow空> ([rsp+0x08]) |  a = 0x11 ([rsp+0x20])  <-- RCX 归位!
                |  ^-- 阶段 1 RSP (16B对齐)|                          |  (上方 5 槽连成完整参数数组!)
----------------+-------------------------+--------------------------+-----------------------
0x7fffffffd248  |  (未分配区域)            |  返回地址 0x4011ae([rsp])|  返回地址 0x4011ae([rsp+0x18])
                |                         |  ^-- 阶段 2 RSP (末位8!) |
----------------+-------------------------+--------------------------+-----------------------
0x7fffffffd240  |  (未分配区域)            |  (未分配区域)             |  [本地填充 8B]    ([rsp+0x10])
0x7fffffffd238  |  (未分配区域)            |  (未分配区域)             |  [高4B: i=-17]    ([rsp+0x0c])
0x7fffffffd230  |  (未分配区域)            |  (未分配区域)             |  [本地填充 8B]    ([rsp+0x00])
                |                         |                          |  ^-- 阶段 3 RSP (16B对齐!)
=====================================================================================
```

请用手指着 **`0x7fffffffd270`** 这一行从左看到右：
- 阶段 1（`RSP = ...d250`）：`0x7fffffffd270 - 0x7fffffffd250 = +0x20` → **`[rsp+0x20]`**；
- 阶段 2（`CALL` 压入 8 字节返回地址，`RSP = ...d248`）：`0x7fffffffd270 - 0x7fffffffd248 = +0x28` → **`[rsp+0x28]`**；
- 阶段 3（`sub rsp, 0x18` 后，`RSP = ...d230`）：`0x7fffffffd270 - 0x7fffffffd230 = +0x40` → **`[rsp+0x40]`**！

### 2.4 Intel 语法 vs AT&T 语法快速对照

在 Linux 逆向分析中，默认 `objdump -d` 或未配置时的 GDB 会输出 **AT&T 语法**（源在前、目标在后，寄存器带 `%`，立即数带 `$`，内存偏移写成 `offset(%reg)`）。下表将本课核心指令逐一对照：

| 语义说明 | Intel 语法（OST2 / IDA / x64dbg / `objdump -M intel`） | AT&T 语法（GNU `as` / 默认 `objdump -d`） |
| :--- | :--- | :--- |
| 开辟 56 字节栈空间 | `sub rsp, 0x38` | `sub $0x38, %rsp` |
| 写第 5 参数到栈槽 | `mov QWORD PTR [rsp+0x20], 0x55` | `movq $0x55, 0x20(%rsp)` |
| 32 位传参（零扩展至 64 位） | `mov ecx, 0x11` | `mov $0x11, %ecx` |
| 寄存器归位至 Shadow Space | `mov QWORD PTR [rsp+0x20], rcx` | `mov %rcx, 0x20(%rsp)` |
| 从栈槽读取第 5 参数 | `mov rdx, QWORD PTR [rsp+0x40]` | `mov 0x40(%rsp), %rdx` |
| 32 位减法（更新标志位） | `sub eax, edx` | `sub %edx, %eax` |

---

## 三、Linux System V AMD64 跨平台实战对比：6 个寄存器 + `PUSH` 传参 + 无 Shadow Space

如果你在 Linux 上直接按默认规则编译 OST2 原版 5 参数 `TooManyParameters.c`，你会惊奇地发现：**栈上连一个参数影子都没有！** 因为 Linux/macOS 采用 **System V AMD64 ABI**，前 **6 个**整数/指针参数全部由寄存器承担：

> 记忆口诀（按顺序对应第 1–6 参数）：**`RDI → RSI → RDX → RCX → R8 → R9`**（英文社区经典助记法：**"Diane's Silk Dress Costs $89"**：`DI-SI-DX-CX-8-9`）。

因此，我们的实验代码专门写了接收 **8 个参数（`0x11..0x88`）** 的 `func_sysv`，迫使第 7 参数 `g=0x77` 和第 8 参数 `h=0x88` 溢出落栈！现在看看 `/tmp/lesson25_sysv_style` 的实测反汇编：

### 3.1 `caller_sysv` 与 `func_sysv` 逐行解析

```bash
objdump -d -M intel --disassemble=caller_sysv /tmp/lesson25_sysv_style
objdump -d -M intel --disassemble=func_sysv   /tmp/lesson25_sysv_style
```

**实测反汇编（`caller_sysv`）**：

```nasm
0000000000401202 <caller_sysv>:
  401202: f3 0f 1e fa             endbr64
  401206: 55                      push   rbp                      ; 保存旧 RBP (入口末位 8 -> 减 8 后末位变 0, 已 16B 对齐!)
  401207: 48 89 e5                mov    rbp,rsp                  ; 建立当前栈帧基址
  ; === 溢出参数从右向左 PUSH 入栈（注意: 绝没有 32 字节 Shadow Space!）===
  40120a: 68 88 00 00 00          push   0x88                     ; 先压入第 8 参数 h = 0x88 (压入 8 字节, RSP -= 8)
  40120f: 6a 77                   push   0x77                     ; 再压入第 7 参数 g = 0x77 (压入 8 字节, RSP -= 8, 重新 16B 对齐!)
  ; === 前 6 个参数装入 System V 约定寄存器 ===
  401211: 41 b9 66 00 00 00       mov    r9d,0x66                 ; 第 6 参数 f -> R9
  401217: 41 b8 55 00 00 00       mov    r8d,0x55                 ; 第 5 参数 e -> R8
  40121d: b9 44 00 00 00          mov    ecx,0x44                 ; 第 4 参数 d -> RCX
  401222: ba 33 00 00 00          mov    edx,0x33                 ; 第 3 参数 c -> RDX
  401227: be 22 00 00 00          mov    esi,0x22                 ; 第 2 参数 b -> RSI
  40122c: bf 11 00 00 00          mov    edi,0x11                 ; 第 1 参数 a -> RDI
  401231: e8 74 ff ff ff          call   4011aa <func_sysv>       ; 压入返回地址 0x401236 并跳转
  401236: 48 83 c4 10             add    rsp,0x10                 ; Caller Cleanup! 回收刚才压入的 2 个栈参数 (2 × 8 = 16 = 0x10)
  40123a: c9                      leave                           ; mov rsp, rbp; pop rbp
  40123b: c3                      ret
```

**实测反汇编（`func_sysv`）**：

```nasm
00000000004011aa <func_sysv>:
  4011aa: f3 0f 1e fa             endbr64
  4011ae: 55                      push   rbp                      ; 保存调用方 RBP (此时 [rbp] = Saved RBP, [rbp+0x08] = 返回地址)
  4011af: 48 89 e5                mov    rbp,rsp                  ; 建立帧指针! (叶函数且本地需求 <= 128B, 利用 Red Zone 免去 sub rsp!)

  ; === 前 6 个寄存器参数存入“负偏移”本地红区 (绝不往调用方栈帧里写!) ===
  4011b2: 48 89 7d e8             mov    QWORD PTR [rbp-0x18],rdi ; a = 0x11 -> 本地帧 [rbp-0x18]
  4011b6: 48 89 75 e0             mov    QWORD PTR [rbp-0x20],rsi ; b = 0x22 -> 本地帧 [rbp-0x20]
  4011ba: 48 89 55 d8             mov    QWORD PTR [rbp-0x28],rdx ; c = 0x33 -> 本地帧 [rbp-0x28]
  4011be: 48 89 4d d0             mov    QWORD PTR [rbp-0x30],rcx ; d = 0x44 -> 本地帧 [rbp-0x30]
  4011c2: 4c 89 45 c8             mov    QWORD PTR [rbp-0x38],r8  ; e = 0x55 -> 本地帧 [rbp-0x38]
  4011c6: 4c 89 4d c0             mov    QWORD PTR [rbp-0x40],r9  ; f = 0x66 -> 本地帧 [rbp-0x40]

  ; === 计算 a + b - c + d - e + f ===
  4011ca: 48 8b 45 e8             mov    rax,QWORD PTR [rbp-0x18] ; RAX = a (0x11)
  4011ce: 89 c2                   mov    edx,eax                  ; EDX = 0x11
  4011d0: 48 8b 45 e0             mov    rax,QWORD PTR [rbp-0x20] ; RAX = b (0x22)
  4011d4: 01 d0                   add    eax,edx                  ; EAX = 0x33
  4011d6: 48 8b 55 d8             mov    rdx,QWORD PTR [rbp-0x28] ; RDX = c (0x33)
  4011da: 29 d0                   sub    eax,edx                  ; EAX = 0x00
  4011dc: 48 8b 55 d0             mov    rdx,QWORD PTR [rbp-0x30] ; RDX = d (0x44)
  4011e0: 01 d0                   add    eax,edx                  ; EAX = 0x44
  4011e2: 48 8b 55 c8             mov    rdx,QWORD PTR [rbp-0x38] ; RDX = e (0x55)
  4011e6: 29 d0                   sub    eax,edx                  ; EAX = 0xFFFFFFEF (-17)
  4011e8: 48 8b 55 c0             mov    rdx,QWORD PTR [rbp-0x40] ; RDX = f (0x66)
  4011ec: 01 d0                   add    eax,edx                  ; EAX = 0x00000055 (85)

  ; === 【重点!】读取落栈的第 7、8 参数: 直接位于正偏移 [rbp+0x10] 和 [rbp+0x18]! ===
  4011ee: 48 8b 55 10             mov    rdx,QWORD PTR [rbp+0x10] ; g = 0x77 (跳过 [rbp]Saved RBP 与 [rbp+0x08]返回地址!)
  4011f2: 29 d0                   sub    eax,edx                  ; EAX = 0x55 - 0x77 = 0xFFFFFFDE (-34)
  4011f4: 48 8b 55 18             mov    rdx,QWORD PTR [rbp+0x18] ; h = 0x88 (紧贴在 g 上方 8 字节处)
  4011f8: 01 d0                   add    eax,edx                  ; EAX = -34 + 136 = 102 (0x00000066)

  4011fa: 89 45 fc                mov    DWORD PTR [rbp-0x4],eax  ; 存入局部变量 i
  4011fd: 8b 45 fc                mov    eax,DWORD PTR [rbp-0x4]  ; 返回值放入 EAX = 0x66 (102)
  401200: 5d                      pop    rbp                      ; 恢复旧 RBP
  401201: c3                      ret
```

### 3.2 `func_sysv` 栈帧图解与双 ABI 核心差异总表

```text
          Linux System V AMD64: func_sysv() 栈帧布局 (高地址 -> 低地址)
  +-------------------------------------------------------------------+
  |  [rbp + 0x18]  |  第 8 参数 h = 0x88  (caller 先 push 0x88 压入)   |  <-- 正偏移:
  |  [rbp + 0x10]  |  第 7 参数 g = 0x77  (caller 后 push 0x77 压入)   |      溢出栈参数
  +----------------+--------------------------------------------------+
  |  [rbp + 0x08]  |  返回地址 Return Address = 0x401236 (CALL 压入)    |  <-- 帧边界墙
  |  [rbp + 0x00]  |  Saved RBP (push rbp 压入)       <-- RBP & RSP   |
  +----------------+--------------------------------------------------+
  |  [rbp - 0x04]  |  局部变量 int i = 0x66 (102)                      |  <-- 负偏移:
  |  [rbp - 0x18]  |  a = 0x11 (来自 RDI，存在本函数 Red Zone 内)       |      本函数私有区
  |  [rbp - 0x20]  |  b = 0x22 (来自 RSI)                              |      (非连续!)
  |  [rbp - 0x28]  |  c = 0x33 (来自 RDX)                              |
  |  [rbp - 0x30]  |  d = 0x44 (来自 RCX)                              |
  |  [rbp - 0x38]  |  e = 0x55 (来自 R8)                               |
  |  [rbp - 0x40]  |  f = 0x66 (来自 R9)                               |
  +-------------------------------------------------------------------+
```

对比完两套汇编，下面这张 **Windows x64 vs Linux System V AMD64 多参数传递速查表** 值得你永久铭记：

| 对比维度 | Windows x64 ABI（MSVC / MinGW / `ms_abi`） | Linux / macOS System V AMD64 ABI（GCC / Clang） |
| :--- | :--- | :--- |
| **整数/指针参数寄存器** | 4 个：**`RCX, RDX, R8, R9`** | 6 个：**`RDI, RSI, RDX, RCX, R8, R9`** |
| **首个落栈参数序号** | **第 5 个参数** | **第 7 个参数** |
| **Caller 预留 Shadow Space** | **强制预留 32 字节（`0x20`）** | **无（0 字节）** |
| **CALL 前首个栈参数位置** | **`[rsp + 0x20]`**（跳过 32B Shadow Space） | **`[rsp + 0x00]`**（就在栈顶！） |
| **Callee 入口首个栈参数位置** | **`[rsp + 0x28]`**（8B 返回地址 + 32B Shadow Space） | **`[rsp + 0x08]`**（仅跳过 8B 返回地址；有 `RBP` 时为 `[rbp + 0x10]`） |
| **无优化下寄存器参数落脚点** | **正偏移**写入 Caller 的 Shadow Space（与第 5 参数连成连续数组！） | **负偏移**写入 Callee 自己的局部栈帧 / Red Zone（与第 7 参数被返回地址隔开） |
| **叶函数 Red Zone** | **无**（Windows 中断/异常处理会直接覆写 `RSP` 以下内存） | **有**（`RSP` 下方 128 字节安全区） |
| **栈参数清理责任** | Caller 负责（通常合并在 `add rsp, N` 函数尾声中） | Caller 负责（`call` 后立即 `add rsp, 0x10` 或合并在尾声） |

> [!TIP]
> **逆向视角衔接：拿到一份无符号（Stripped）汇编切片，3 秒判断目标操作系统与参数个数！**
> 在 CTF、恶意软件分析或固件逆向中，看到一段函数调用就能直接做“OS 指纹识别”与“函数原型还原”：
> 1. 看到 `CALL` 前给 **`RCX, RDX, R8, R9`** 赋值且往 **`[rsp+0x20]`、`[rsp+0x28]`** 写值 → **100% 是 Windows x64 PE 二进制**，参数个数 = `4 + (最高写入偏移 - 0x18) / 8`（例如最高写到 `[rsp+0x30]`，就是 `4 + 3 = 7` 个参数）！
> 2. 看到 `CALL` 前给 **`RDI, RSI, RDX, RCX, R8, R9`** 赋值且连续 **`push`** 后紧跟 `add rsp, 0x10` → **100% 是 Linux ELF / macOS Mach-O 二进制**，本次调用传递了 `6 + 2 = 8` 个参数！

---

## 四、GDB 实测单步验证与 `-O2` 优化形态揭秘

纸上谈兵不如亲眼盯着内存变化。下面我们用 GDB 对 `/tmp/lesson25_win_style` 打 5 个精准断点，亲眼见证：
1. `CALL` 前 Shadow Space 的“脏数据”状态与 `[rsp+0x20]` 里的 `0x55`；
2. 刚进入 `func_win`（尚未归位）时，连 GDB 自己都读出乱码的奇观；
3. 4 条归位指令执行完毕瞬间，`0x11, 0x22, 0x33, 0x44, 0x55` 五连排无缝合体；
4. `sub eax, edx` 执行时 `ZF`、`SF`、`CF` 标志位的真实硬件翻转！

### 4.1 完整 GDB 复现命令与真实输出

```bash
gdb -batch \
  -ex "set disassembly-flavor intel" \
  -ex "b *0x4011a9" \
  -ex "b *0x401136" \
  -ex "b *0x401152" \
  -ex "b *0x401167" \
  -ex "b *0x401175" \
  -ex "run" \
  -ex "info registers rsp rcx rdx r8 r9" -ex "x/8gx \$rsp" -ex "c" \
  -ex "info registers rip rsp rcx rdx r8 r9" -ex "x/8gx \$rsp" -ex "c" \
  -ex "info registers rsp" -ex "x/10gx \$rsp" -ex "c" \
  -ex "info registers rax rdx eflags" -ex "c" \
  -ex "info registers rax rdx eflags" \
  /tmp/lesson25_win_style
```

**实测 GDB 输出精选（附逆向批注）**：

```text
=== [快照 1: caller_win 即将执行 call func_win (0x4011a9)] ===
rsp            0x7fffffffd250      ; 末位为 0 -> 严格满足 16 字节对齐!
rcx            0x11                ; 第 1 参数 a
rdx            0x22                ; 第 2 参数 b
r8             0x33                ; 第 3 参数 c
r9             0x44                ; 第 4 参数 d
0x7fffffffd250: 0x0000000000008000  0x00007fffffffd288   ; <-- Shadow Space 前 16B: 全是旧栈残留垃圾!
0x7fffffffd260: 0x0000005000000019  0x0000000000000000   ; <-- Shadow Space 后 16B: 仍是垃圾!
0x7fffffffd270: 0x0000000000000055  0x0000000000000000   ; <-- [rsp+0x20]: 第 5 参数 e = 0x55 已就位!

=== [快照 2: 刚踩进 func_win 入口 0x401136 (尚未执行归位!)] ===
Breakpoint 2, func_win (a=32768, b=140737488343688, c=343597383705, d=0, e=85)
rip            0x401136 <func_win>
rsp            0x7fffffffd248      ; 减去 8 字节! 栈顶 [rsp] 现在是返回地址 0x4011ae
0x7fffffffd248: 0x00000000004011ae  0x0000000000008000   ; <-- 返回地址紧挨着未初始化的 Shadow Space!

=== [快照 3: func_win 执行完 sub rsp,0x18 与 4 条归位 mov (0x401152)] ===
Breakpoint 3, func_win (a=17, b=34, c=51, d=68, e=85)    ; 归位后 GDB 瞬间读出全部正确值!
rsp            0x7fffffffd230      ; 再次回到末位 0 (16 字节对齐!)
0x7fffffffd230: 0x0000000000008000  0x0000000001000000   ; func_win 局部帧前 16B
0x7fffffffd240: 0x0000000001000000  0x00000000004011ae   ; 局部帧后 8B + [d248] 返回地址
0x7fffffffd250: 0x0000000000000011  0x0000000000000022   ; [rsp+0x20]=a(0x11), [rsp+0x28]=b(0x22)
0x7fffffffd260: 0x0000000000000033  0x0000000000000044   ; [rsp+0x30]=c(0x33), [rsp+0x38]=d(0x44)
0x7fffffffd270: 0x0000000000000055  0x0000000000000000   ; [rsp+0x40]=e(0x55) —— 5 个参数严丝合缝连成一片!

=== [快照 4: 执行完 0x401165 sub eax, edx (0x33 - 0x33 = 0) 后] ===
rax            0x0                 0
rdx            0x33                51
eflags         0x246               [ PF ZF IF ]          ; 运算结果为 0 -> ZF=1 置位!

=== [快照 5: 执行完 0x401173 sub eax, edx (0x44 - 0x55 = -17) 后] ===
rax            0xffffffef          4294967279            ; 注意! 高 32 位是 00000000 而非 FFFFFFFF (32 位零扩展!)
rdx            0x55                85
eflags         0x293               [ CF AF SF IF ]       ; 0x44 < 0x55 触发无符号借位 CF=1; 最高位为 1 触发 SF=1;
                                                         ; 有符号 68 - 85 = -17 未越界 -> OF=0!
```

看看快照 2 那行令人拍案叫绝的细节：`func_win (a=32768, b=140737488343688, c=343597383705, d=0, e=85)`！
因为 DWARF 调试信息记录的是“归位后 `a, b, c, d` 位于 Shadow Space 地址 `0x7fffffffd250..d268`”，在入口第一条指令尚未归位时，GDB 按调试符号去翻栈内存，读出来的全都是旧栈垃圾（`0x8000 = 32768`），唯有调用方早已放好的第 5 参数 `e=85`（`0x55`）是正确的！直到 4 条归位指令执行完毕（快照 3），`a, b, c, d, e` 才在内存里连成 `0x11, 0x22, 0x33, 0x44, 0x55`！

### 4.2 发布版 `-O2` 优化对比：归位消失了，但 ABI 偏移铁律永不妥协！

现实中逆向商业软件或恶意样本，99% 面对的都是开启优化（`-O2` / `/O2`）的 Release 二进制。看看 `/tmp/lesson25_o2` 中同一个 `func_win` 与 `func_sysv` 的反汇编：

```nasm
; === Windows x64 (-O2): func_win ===
0000000000401190 <func_win>:
  401190: f3 0f 1e fa          endbr64
  401194: 44 2b 4c 24 28       sub    r9d,DWORD PTR [rsp+0x28]   ; 直接从 [rsp+0x28] 读第 5 参数 e! (8B返回地址 + 32B Shadow)
  401199: 41 01 d1             add    r9d,edx                    ; r9d = (d - e) + b (前 4 参数全程在寄存器，零写栈!)
  40119c: 45 29 c1             sub    r9d,r8d                    ; r9d = (d - e + b) - c
  40119f: 41 8d 04 09          lea    eax,[r9+rcx*1]             ; 用 LEA 一步完成 + a 并写入返回值 EAX，且不污染标志位!
  4011a3: c3                   ret                               ; 连 sub rsp 都不需要!

; === Linux System V (-O2): func_sysv ===
00000000004011f0 <func_sysv>:
  4011f0: f3 0f 1e fa          endbr64
  4011f4: 44 2b 4c 24 08       sub    r9d,DWORD PTR [rsp+0x8]    ; 直接从 [rsp+0x08] 读第 7 参数 g! (仅跳过 8B 返回地址)
  4011f9: 44 03 4c 24 10       add    r9d,DWORD PTR [rsp+0x10]   ; 直接从 [rsp+0x10] 读第 8 参数 h!
  4011fe: 41 01 c9             add    r9d,ecx                    ; + d
  401201: 45 29 c1             sub    r9d,r8d                    ; - e
  401204: 41 01 f1             add    r9d,esi                    ; + b
  401207: 41 29 d1             sub    r9d,edx                    ; - c
  40120a: 41 8d 04 39          lea    eax,[r9+rdi*1]             ; + a -> EAX
  40120e: c3                   ret
```

这两段不足 10 行的 `-O2` 汇编把双 ABI 的核心差别浓缩到了极致：
- **Windows x64 (`func_win`)**：即便完全不把 `RCX/RDX/R8/R9` 写进 Shadow Space，**第 5 参数依然铁打不动地躺在 `[rsp+0x28]`**（中间必须空出 32 字节 Shadow Space）；
- **Linux System V (`func_sysv`)**：第 7、8 参数直接紧贴在返回地址上方 **`[rsp+0x08]` 和 `[rsp+0x10]`**！

> [!WARNING]
> **本课三大高频避坑指南**
> 1. **混淆 Caller 视角与 Callee 视角的 `[rsp+X]` 偏移**：在 Windows x64 下，Caller 执行 `CALL` 前写第 5 参数用的是 `[rsp+0x20]`；一旦 `CALL` 压入 8 字节返回地址，Callee 刚进门时它就变成了 `[rsp+0x28]`；如果 Callee 又执行了 `sub rsp, 0x18`，它就变成了 `[rsp+0x40]`！逆向时**绝对不能只看 `+0x20` 这个数字就下结论**，必须把 `CALL`（+8）和当前 `sub rsp`（+frame_size）一并算清楚！
> 2. **搞反栈参数的压栈/存放顺序**：在 Linux System V 下传递 8 个参数时，汇编先 `push 0x88`（第 8 参数）再 `push 0x77`（第 7 参数）。因为栈向低地址生长，**最后压入的第 7 参数在低地址 `[rsp+0x08]`（`[rbp+0x10]`），最先压入的第 8 参数在高地址 `[rsp+0x10]`（`[rbp+0x18]`）**——千万别把 `g` 和 `h` 标反！
> 3. **误以为 `-O2` 没归位就可以省掉 Caller 的 Shadow Space**：哪怕你确定被调叶函数 `func_win` 在 `-O2` 下根本不碰 Shadow Space，**Caller 依然必须老老实实预留 32 字节（`sub rsp, 0x28` 或 `0x38`）**！因为 ABI 是跨模块、跨编译器、跨 DLL 的硬契约——Caller 永远无法假设另一侧的 Callee（比如系统 DLL 或后续升级版函数）不会往 `[rsp+0x08..0x20]` 写入数据，一旦偷懒不留 Shadow Space，轻则破坏 Caller 自己的局部变量，重则直接覆写 Caller 的返回地址导致崩溃或安全漏洞！

---

## 五、留给下一课的悬疑引线：Mystery Listery #2 即将破案

学完 `TooManyParameters.c` 的逐行反汇编，你的脑海里一定浮现出了三个极其尖锐的“为什么”——这正是 OST2 Arch1001 紧接着在第 26 课（`Mystery Listery 2 Solved`）要正面击破的悬疑清单：

1. **悬疑 A**：为什么被调函数 `func_win` 敢大摇大摆地往**高于返回地址的栈空间**（属于调用方 `caller_win` 的领地！）里写 `RCX/RDX/R8/R9`？这难道不算“越界写栈”吗？
2. **悬疑 B**：为什么 Windows x64 宁愿在**每一次**函数调用前白白浪费 32 字节栈空间，也要让第 1–4 个寄存器参数在内存里与第 5 个栈参数“无缝拼成连续数组”？它在 `printf` 这类可变参数函数里到底有什么惊天妙用？
3. **悬疑 C**：为什么传递 4、5、6、7、8 个参数时，`caller` 的 `sub rsp` 不是线性加 8，而是呈现出 **`0x28 → 0x38 → 0x38 → 0x48 → 0x48`** 的阶梯跳变？

带着这三个问题，下一课 [第 26 课：Mystery Listery 2 Solved](./26-function-parameters-mystery-listery-2-solved-architecture.md) 我们将用控制变量实验与可变参数双 ABI 拆解，一次把悬疑 #2 彻底破案！

---

## 课后动手小练习

### 练习 1：逆向偏移速算（Windows x64 无帧指针函数）
你在 IDA Pro 中分析一个 Windows x64 PE 程序的无优化函数 `mystery_calc`，其开头指令如下：

```nasm
mystery_calc:
    sub    rsp, 0x28
    mov    QWORD PTR [rsp+0x30], rcx
    mov    QWORD PTR [rsp+0x38], rdx
    mov    QWORD PTR [rsp+0x40], r8
    mov    QWORD PTR [rsp+0x48], r9
    mov    rax, QWORD PTR [rsp+0x50]
    add    rax, QWORD PTR [rsp+0x58]
    sub    rax, QWORD PTR [rsp+0x30]
    add    rsp, 0x28
    ret
```

请问：
1. 该函数至少接收了几个参数？请写出每个被访问的栈偏移（`+0x30`, `+0x50`, `+0x58`）分别对应第几个参数。
2. 请还原出与之等价的 C 语言函数源码。

<details><summary>点击查看参考答案与解析</summary>

1. **参数个数与偏移换算**：
   - 函数开头执行了 `sub rsp, 0x28`（开辟 `0x28` = 40 字节局部栈帧），加上 `CALL` 压入的 `0x08` 字节返回地址，因此**调用方栈顶 `RSP_caller` 对应本函数的 `[rsp + 0x28 + 0x08] = [rsp + 0x30]`**！
   - 于是各偏移与参数一一对应：
     - `[rsp + 0x30]` = `RCX` 归位槽 = **第 1 参数 `p1`**
     - `[rsp + 0x38]` = `RDX` 归位槽 = **第 2 参数 `p2`**
     - `[rsp + 0x40]` = `R8`  归位槽 = **第 3 参数 `p3`**
     - `[rsp + 0x48]` = `R9`  归位槽 = **第 4 参数 `p4`**
     - `[rsp + 0x50]` = 调用方 `[rsp_caller + 0x20]` = **第 5 参数 `p5`**
     - `[rsp + 0x58]` = 调用方 `[rsp_caller + 0x28]` = **第 6 参数 `p6`**
   - 因此，该函数至少接收了 **6 个 64 位参数**！

2. **等价 C 语言还原**：

```c
#include <stdint.h>

uint64_t mystery_calc(uint64_t p1, uint64_t p2, uint64_t p3,
                      uint64_t p4, uint64_t p5, uint64_t p6) {
    return (p5 + p6) - p1;
}
```

</details>

### 练习 2：Linux System V AMD64 反汇编还原与栈清理诊断
下面是一段 Linux x86-64 ELF 程序中某调用方的反汇编片段：

```nasm
caller_demo:
    push   rbp
    mov    rbp, rsp
    sub    rsp, 0x8
    push   0x70
    mov    r9d, 0x60
    mov    r8d, 0x50
    mov    ecx, 0x40
    mov    edx, 0x30
    mov    esi, 0x20
    mov    edi, 0x10
    call   target_fn
    add    rsp, 0x10
    leave
    ret
```

请回答：
1. `caller_demo` 一共给 `target_fn` 传了几个参数？实参列表从左到右是什么？
2. 明明只 `push` 了 1 个参数（8 字节），为什么在 `push 0x70` 之前多了一条 `sub rsp, 0x8`，而且 `call` 之后用的是 `add rsp, 0x10` 而不是 `add rsp, 0x8`？

<details><summary>点击查看参考答案与解析</summary>

1. **参数个数与顺序**：
   - Linux System V AMD64 前 6 个整数参数依次为 `RDI=0x10`, `RSI=0x20`, `RDX=0x30`, `RCX=0x40`, `R8=0x50`, `R9=0x60`；
   - 第 7 个参数通过 `push 0x70` 压栈传递；
   - 因此等价 C 调用为：`target_fn(0x10, 0x20, 0x30, 0x40, 0x50, 0x60, 0x70)`，共 **7 个参数**。

2. **`sub rsp, 0x8` 与 `add rsp, 0x10` 的原因（16 字节栈对齐律！）**：
   - `push rbp` 之后，`RSP` 恰好处于 **16 字节对齐状态**（末位为 `0`）；
   - 如果直接只执行一条 `push 0x70`（减 8 字节），那么执行 `call target_fn` 瞬间 `RSP` 末位会变成 `8`，**违反了 System V AMD64 ABI 规定的“CALL 前 RSP 必须 16 字节对齐”铁律**（若 `target_fn` 内部调用 `printf` 或执行 `movaps` 将当场段错误崩溃！）；
   - 因此编译器在 `push 0x70` 之前先用 `sub rsp, 0x8` 垫入 **8 字节对齐填充**，再 `push 0x70`（累计减 `0x10` = 16 字节，重新对齐！）；
   - 返回后，用 `add rsp, 0x10` 一次性把“8 字节第 7 参数 + 8 字节对齐填充”全部清理干净。

</details>

### 练习 3：动手实操——在 GDB 中亲手改写栈上的第 5 参数（热补丁体验）
请基于本课 `/tmp/lesson25_demo.c` 编译出的 `/tmp/lesson25_win_style`，在 GDB 中停在 `caller_win` 执行 `call func_win` 之前（`b *0x4011a9`），**不修改任何 C 代码**，只用 GDB 的 `set` 命令将内存 `[rsp+0x20]` 处的第 5 参数从 `0x55` 篡改为 `0x11`，继续运行观察程序最终打印的 `func_win` 返回值变成了多少？为什么？

<details><summary>点击查看参考答案与解析</summary>

**操作命令（可在本地直接复现）**：

```bash
gdb -batch \
  -ex "b *0x4011a9" \
  -ex "run" \
  -ex "x/gx \$rsp+0x20" \
  -ex "set *(unsigned long long *)(\$rsp+0x20) = 0x11" \
  -ex "x/gx \$rsp+0x20" \
  -ex "c" \
  /tmp/lesson25_win_style
```

**结果与原理分析**：
- 篡改前，`a + b - c + d - e = 0x11 + 0x22 - 0x33 + 0x44 - 0x55 = -17 (0xffffffef)`；
- 在 `CALL` 前把 `[rsp+0x20]` 改为 `0x11` 后，进入 `func_win` 时 `[rsp+0x40]` 读出的 `e` 就变成了 `0x11`；
- 最终结果为 `0x11 + 0x22 - 0x33 + 0x44 - 0x11 = 0x33 = 51 (0x00000033)`！
- **逆向意义**：这就是动态调试打内存补丁（Live Patching / Argument Tampering）的雏形——无论是修改寄存器参数（`set $rcx = ...`）还是修改栈上溢出参数（`set *(uint64_t*)($rsp+0x20) = ...`），只要在 `CALL` 边界动手，就能无痛控制任意闭源函数的输入。

</details>

<!-- NEXT_STEP_NAV_START -->
---

> ⬅️ 上一课：[多参数溢出导入与双 ABI 栈传参预测](./24-function-parameters-toomanyparameters-c-intro-architecture.md) ｜ 📖 [本课目录](./README.md) ｜ ➡️ 下一课：[函数参数悬疑清单 #2 终极破案](./26-function-parameters-mystery-listery-2-solved-architecture.md)
