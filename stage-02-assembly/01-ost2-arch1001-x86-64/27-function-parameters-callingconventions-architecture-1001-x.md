# 第 27 课：函数调用约定全景剖析——Windows x64 与 System V AMD64 ABI 深度对比（Function Parameters: CallingConventions - Architecture 1001: x86-64 Assembly）

> 📍 **当前位置**：[首页](../../README.md) › [🧭 通关向导](../../LEARNING-PATH.md) › [阶段 2](../README.md) › [2.1 x86-64 汇编主课（OST2 Arch1001）](./README.md) › 第 27 / 69 课

> | 项目 | 内容 |
> | :--- | :--- |
> | **所属阶段** | [阶段 2：汇编入门（x86-64 主线 & ARM 选修）](../README.md) |
> | **所属课程** | [2.1 x86-64 汇编主课 — OST2 Architecture 1001](./README.md)（第 27 / 69 课） |
> | **原视频 / 课程直达** | [YouTube 第 27 课原视频](https://www.youtube.com/watch?v=A-Djy0TLI9c&list=PLUFkSN0XLZ-m9B0DhHjkXd8foIMuZO1Gd&index=27) ｜ [OST2 官网免费课程页（无广告+测验）](https://ost2.fyi/Arch1001) |
> | **时长 / 章节范围** | `8:58`（Function Parameters 函数参数模块：x86-64 调用约定系统总结） |
> | **前置知识** | 第 03–08 课（通用寄存器、寄存器约定与栈操作）、第 22–26 课（`Pass1Parameter.c`、`TooManyParameters.c` 与 Mystery Listery #2 悬疑揭秘） |
> | **资料溯源与严谨度标注** | 基于本集原视频元数据与对应核心逆向技术原理编写，原样本逐帧细节与偏移请对照原视频；本文完整 C 实验、Intel/AT&T 反汇编与 GDB 寄存器/栈内存快照均在 Linux x86-64（GCC 13.3 + GNU objdump 2.42 + GDB 15）环境下利用 `sysv_abi` 与 `ms_abi` 属性实测采集，对照 Microsoft x64 ABI 与 System V AMD64 ABI 官方规范。 |

## 本节学习目标

完成本课学习与实操复现后，你应当能够独立做到以下 5 点：

1. **建立调用约定的五维分析框架**：能够从“参数传递位置与顺序、返回值存放、栈清理责任方、易失/非易失寄存器分工、栈对齐与特殊预留区”五个维度系统拆解任意调用约定（Calling Convention）。
2. **精准背诵并区分两大 64 位主流 ABI**：脱口而出 **Microsoft x64（Windows：`RCX/RDX/R8/R9` + 32 字节 Shadow Space）** 与 **System V AMD64（Linux/macOS/BSD：`RDI/RSI/RDX/RCX/R8/R9` + 128 字节 Red Zone）** 在传参顺序、浮点传参、可变参数处理以及 `RSI`/`RDI` 易失性上的全部核心差异。
3. **看懂并手绘双平台栈帧内存布局**：面对一个包含 8 个参数的跨函数调用，能够准确画出执行 `call` 后两种 ABI 各自的栈帧布局，解释为何 Windows x64 下前 4 个寄存器参数可以无缝“归位（Home）”到 `[rbp+0x10 .. rbp+0x28]`，与第 5–8 个栈参数连成连续数组。
4. **追踪指令对子寄存器、标志位与栈指针的精确影响**：说清 `mov edi, 0x11` 为何自动清零 `RDI` 高 32 位、`sub rsp, 0x20` 与 `add rsp, 0x40` 对 `RSP` 和 `RFLAGS`（`ZF/SF/CF/OF`）的影响，以及 Intel 与 AT&T 语法之间的准确互译。
5. **在实战逆向中应用调用约定知识**：能够仅靠反汇编入口寄存器读取与 `sub rsp, 0x20` 特征在 3 秒内判断目标函数所属平台与 ABI，并知道如何在 IDA Pro、Ghidra、Frida 与 ROP 利用中正确处理调用约定。

## 核心英文术语对照表

| 英文术语 | 中文含义 | 本课核心理解 |
| :--- | :--- | :--- |
| **Calling Convention** | 调用约定 | 规定主调函数（Caller）与被调函数（Callee）之间如何传参、返回值、清理栈与保护寄存器的底层二进制协议 |
| **Application Binary Interface (ABI)** | 应用程序二进制接口 | 比调用约定更宏大的平台规范，涵盖调用约定、数据类型大小对齐、结构体布局、目标文件格式与系统调用接口 |
| **Caller / Callee** | 主调函数 / 被调函数 | 发起 `call` 指令的一方是 Caller，被跳转进入并以 `ret` 返回的一方是 Callee |
| **Caller-Cleaned / Callee-Cleaned** | 调用者清理 / 被调用者清理 | 指 `call` 返回后由谁把压入栈的参数空间弹回（修正 `RSP`）；两大 64 位主流 ABI 均由 Caller 清理 |
| **Volatile (Caller-Saved) Register** | 易失 / 调用者保存寄存器 | 被调函数可自由覆写的寄存器；若调用者想在 `call` 之后继续使用原值，必须在调用前自行压栈保存 |
| **Non-Volatile (Callee-Saved) Register** | 非易失 / 被调用者保存寄存器 | 跨函数调用必须保持原值的寄存器；被调函数若想使用，必须在序言（Prologue）压栈、尾声（Epilogue）恢复 |
| **Shadow Space (Home Space)** | 影子空间（归位区） | Windows x64 强制要求调用者在每次 `call` 前在栈顶预留的 **32 字节（`0x20`）** 空间，用于给 `RCX/RDX/R8/R9` 备份归位 |
| **Red Zone** | 红区 | System V AMD64（Linux/macOS）允许叶函数不调整 `RSP` 直接使用的 `[rsp-1]` 到 `[rsp-128]` 共 **128 字节** 栈顶下方安全区 |
| **16-Byte Stack Alignment** | 16 字节栈对齐 | 两大 x86-64 ABI 的硬性规定：执行 `call` 指令瞬间，`RSP` 必须是 `16`（`0x10`）的整数倍，保障 128 位 SSE/XMM 指令不崩溃 |
| **Variadic Function** | 可变参数函数 | 参数个数在编译期不固定的函数（如 `printf(fmt, ...)`），在 System V 下须用 `AL` 告知 XMM 浮点参数个数 |
| **Parameter Spilling / Homing** | 参数溢出 / 参数归位 | 未优化（`-O0` / `/Od`）或调试编译时，被调函数将通过寄存器传入的参数写回栈内存槽位以便调试器统一查看 |
| **Leaf Function** | 叶函数 | 函数体内不再调用其他任何子函数的终端函数；在调用栈树中处于叶子节点，可享受省略帧开辟等优化 |

---

## 一、为什么必须系统掌握“调用约定”？从前几课的零散观察到统一理论

在前面第 22–26 课中，我们先后通过 `Pass1Parameter.c` 与 `TooManyParameters.c` 亲眼观察到了几个极具启发性的汇编现象：
- 传递 1–4 个参数时，参数并没有压栈，而是直接塞进了寄存器；
- 当参数数量暴涨（比如 5 个、6 个、8 个）时，超出寄存器承载上限的多余参数开始“溢出”到栈上；
- 在 Windows x64 汇编里，就算函数参数很少，栈上也总是神秘地空出 `0x20`（32 字节）的“空白地带”（第 26 课 Mystery Listery #2 揭秘了参数槽位排布与栈空间预留的来龙去脉）。

现在，第 27 课（`CallingConventions`）正式把这些零散拼图收束成一套完整的底层架构理论：**调用约定（Calling Convention）**。

CPU 硬件本身并不知道什么是 C 语言的“函数参数”。对 x86-64 处理器而言，执行 `call 0x401190` 时硬件只干两件机械的事情：
1. 把下一条指令的地址（返回地址，8 字节）压入栈中（`RSP -= 8`，`[RSP] = RIP_next`）；
2. 把指令指针 `RIP` 改成目标地址 `0x401190`。

至于“参数放哪个寄存器还是放栈上”“谁负责把栈复原”“`RSI` 里的旧数据会不会被破坏”，CPU 一概不管！这些规则完全是由**操作系统厂商、编译器作者与架构委员会**共同签下的“二进制契约（ABI）”来规定的。只要你的程序（例如用 MSVC 或 GCC 编译的 `.exe`/ELF）需要调用操作系统动态库（`kernel32.dll`、`ntdll.dll`、`libc.so.6`）或第三方静态库，双方就必须严丝合缝地遵守同一套调用约定，否则程序会在第一个函数调用就瞬间崩溃。

任意一种调用约定，都可以用下面这 **5 个核心维度**彻底刻画清楚：

```mermaid
flowchart TD
    CC["调用约定 Calling Convention 五维分析模型"]
    D1["维度 1: 参数传递位置与顺序"]
    D2["维度 2: 返回值存放位置"]
    D3["维度 3: 栈参数清理责任方"]
    D4["维度 4: 寄存器易失性分工"]
    D5["维度 5: 栈对齐与特殊预留区"]

    CC --> D1
    CC --> D2
    CC --> D3
    CC --> D4
    CC --> D5

    D1 --> D1A["寄存器优先还是纯栈传递"]
    D1 --> D1B["栈上参数从右向左入栈"]
    D2 --> D2A["整数或指针放 RAX 与 EAX"]
    D2 --> D2B["浮点数放 XMM0"]
    D3 --> D3A["Caller 清理: call 后 add rsp"]
    D3 --> D3B["Callee 清理: 32位常见 ret imm16"]
    D4 --> D4A["Volatile 易失: Caller-Saved"]
    D4 --> D4B["Non-Volatile 非易失: Callee-Saved"]
    D5 --> D5A["call 前 RSP 必须 16 字节对齐"]
    D5 --> D5B["Win64 影子空间 32B vs SysV 红区 128B"]
```

---

## 二、x86-64 双雄对决：Microsoft x64 ABI vs System V AMD64 ABI

相比 32 位时代（下一课第 28 课我们会看到 `cdecl`、`stdcall`、`fastcall`、`thiscall` 等五花八门的混战局面），64 位 x86-64 架构大幅统一了江湖。在当今几乎所有桌面、服务器与云端 x86-64 二进制程序中，你只需要吃透**两套统治级调用约定**：

1. **Microsoft x64 调用约定（Microsoft x64 Calling Convention）**：统治 **Windows x64** 生态（PE64 可执行文件、DLL、Windows 内核驱动、UEFI 固件接口）。
2. **System V AMD64 ABI**：统治 **Linux、macOS（x86-64）、FreeBSD、Solaris** 等全部类 Unix 生态（ELF64 / Mach-O 64）。

### 1. 全维度终极对照表（逆向工程师案头速查表）

| 对比维度 | Microsoft x64 ABI（Windows / UEFI） | System V AMD64 ABI（Linux / macOS / BSD） |
| :--- | :--- | :--- |
| **整数 / 指针前 N 个参数寄存器** | **前 4 个**：`RCX`, `RDX`, `R8`, `R9`（32 位：`ECX`, `EDX`, `R8D`, `R9D`） | **前 6 个**：`RDI`, `RSI`, `RDX`, `RCX`, `R8`, `R9`（32 位：`EDI`, `ESI`, `EDX`, `ECX`, `R8D`, `R9D`） |
| **浮点 / 向量参数寄存器** | **前 4 个**：`XMM0`, `XMM1`, `XMM2`, `XMM3`（与整数**共享位置编号**，例如第 1 参为整数占 `RCX`，第 2 参为浮点占 `XMM1` 而跳过 `XMM0`！） | **前 8 个**：`XMM0`–`XMM7`（与整数**独立编号**，第 1 个整数用 `RDI`，第 1 个浮点用 `XMM0`，互不抢占） |
| **超出上限的溢出参数** | 第 5 个及以后通过**栈**传递，**从右向左**压栈，位于 Shadow Space 上方（`[rsp+0x28]` 起） | 第 7 个及以后通过**栈**传递，**从右向左**压栈，紧贴返回地址上方（`[rsp+0x08]` 起） |
| **返回值存放位置** | 整数/指针：`RAX`（≤64 位）；浮点：`XMM0`；大结构体由调用者在 `RCX` 传入隐式隐藏指针 | 整数/指针：`RAX`（128 位扩展到 `RDX:RAX`）；浮点：`XMM0`（及 `XMM1`） |
| **栈参数清理责任方** | **Caller（调用者）**负责清理（`call` 返回后执行 `add rsp, N`） | **Caller（调用者）**负责清理（`call` 返回后执行 `add rsp, N`） |
| **易失寄存器（Caller-Saved / Volatile）** | `RAX`, `RCX`, `RDX`, `R8`, `R9`, `R10`, `R11`（共 **7** 个 GPR）+ `XMM0`–`XMM5` | `RAX`, `RCX`, `RDX`, **`RSI`**, **`RDI`**, `R8`, `R9`, `R10`, `R11`（共 **9** 个 GPR）+ `XMM0`–`XMM15` |
| **非易失寄存器（Callee-Saved / Non-Volatile）** | `RBX`, `RBP`, **`RDI`**, **`RSI`**, `RSP`, `R12`, `R13`, `R14`, `R15`（共 **9** 个 GPR）+ `XMM6`–`XMM15` | `RBX`, `RBP`, `RSP`, `R12`, `R13`, `R14`, `R15`（共 **7** 个 GPR）；XMM 全部易失 |
| **关键差异陷阱：`RSI` 与 `RDI`** | **非易失（Callee-Saved）**！被调函数敢动必须先 `push` 后 `pop` | **易失（Caller-Saved）**！因为它们是第 1、第 2 参数寄存器，被调函数可随意覆写 |
| **特殊栈区域机制** | **32 字节 Shadow Space（Home Space）**：每次 `call` 前无论参数几个，Caller 必预留 `[rsp .. rsp+0x1f]` | **128 字节 Red Zone（红区）**：无 Shadow Space；叶函数可直接借用 `[rsp-128 .. rsp-1]` 而不减 `RSP`（内核态除外） |
| **栈对齐要求** | 执行 `call` 指令前 `RSP % 16 == 0`（进入 Callee 第一条指令时 `RSP % 16 == 8`） | 执行 `call` 指令前 `RSP % 16 == 0`（进入 Callee 第一条指令时 `RSP % 16 == 8`） |
| **可变参数函数（如 `printf`）处理** | 浮点变参须同时把二进制位镜像到对应整数寄存器（如 `XMM1` 与 `RDX` 同时存一份） | **必须用 `AL`（`RAX` 低 8 位）告知被调函数传入了多少个 `XMM` 向量寄存器参数**（常见 `mov eax, 0` 或 `xor eax, eax`） |

> [!TIP]
> **逆向视角衔接（口诀秒记两大 64 位传参顺序）**
> 很多初学者总把 `RDI/RSI/RDX/RCX` 和 `RCX/RDX/R8/R9` 记混。分享一个在逆向圈广为流传的记忆钩子：
> - **Linux（System V）前 6 参**：**`RDI`, `RSI`, `RDX`, `RCX`, `R8`, `R9`** → 记忆词 **"Diane's Silk Dress Costs $89"**（**DI**, **SI**, **D**, **C**, **8**, **9**）。
> - **Windows（MS x64）前 4 参**：**`RCX`, `RDX`, `R8`, `R9`** → 记忆词 **"CD 89"**（**C**, **D**, **8**, **9**），外加铁打不动的 **32 字节 Shadow Space（`sub rsp, 0x20`）**。
> - 一旦在反汇编里看到 `call` 之前给 `edi`/`rdi` 赋值，或者看到 `printf` 前有一句突兀的 `mov eax, 0` → 99% 是 **System V AMD64（Linux/macOS）**；一旦看到函数一开头 `mov [rsp+8], rcx` 或 `call` 前强行 `sub rsp, 0x20` → 100% 是 **Microsoft x64（Windows）**！

---

## 三、本地同台实测：一份 C 代码同时编译出 System V 与 Microsoft x64 汇编

纸上得来终觉浅。Linux 上的 GCC 提供了一个极其适合逆向学习者做对照实验的扩展属性：**`__attribute__((sysv_abi))`** 与 **`__attribute__((ms_abi))`**。我们可以把两个完全一模一样的 8 参数加法函数，以及两个故意修改 `RSI` 的小函数放进同一份 C 程序中，在本地同台编译、反汇编并运行 GDB 抓拍真实的栈内存！

### 1. 完整可复现实验代码（`abi_demo2.c`）

```c
// abi_demo2.c —— 在 Linux GCC 上同台实测 System V AMD64 与 Microsoft x64 调用约定
#include <stdio.h>

// 函数 1：采用 Linux / macOS 默认的 System V AMD64 调用约定（6 寄存器 + 2 栈参数）
__attribute__((sysv_abi, noinline))
long sum8_sysv(long a, long b, long c, long d, long e, long f, long g, long h) {
    return a + b + c + d + e + f + g + h;
}

// 函数 2：强制采用 Windows 的 Microsoft x64 调用约定（4 寄存器 + 32B Shadow Space + 4 栈参数）
__attribute__((ms_abi, noinline))
long sum8_ms(long a, long b, long c, long d, long e, long f, long g, long h) {
    return a + b + c + d + e + f + g + h;
}

// 函数 3 & 4：故意使用 RSI 寄存器，验证 RSI 在两种 ABI 中“易失 vs 非易失”的截然相反规则
__attribute__((sysv_abi, noinline))
long clobber_sysv(long x) {
    register long t __asm__("rsi") = x + 1;
    __asm__ volatile("" : "+r"(t));   // 阻止编译器优化掉对 rsi 的赋值
    return t;
}

__attribute__((ms_abi, noinline))
long clobber_ms(long x) {
    register long t __asm__("rsi") = x + 1;
    __asm__ volatile("" : "+r"(t));   // 阻止编译器优化掉对 rsi 的赋值
    return t;
}

int main(void) {
    long r1 = sum8_sysv(0x11, 0x22, 0x33, 0x44, 0x55, 0x66, 0x77, 0x88);
    long r2 = sum8_ms(0x11, 0x22, 0x33, 0x44, 0x55, 0x66, 0x77, 0x88);
    long r3 = clobber_sysv(10) + clobber_ms(10);
    printf("sysv=0x%lx, ms=0x%lx, clobber=%ld\n", r1, r2, r3);
    return 0;
}
```

### 2. 编译、运行与反汇编命令

```bash
# 关闭优化、栈保护、红区与 CET endbr64 干扰，便于观察纯粹的 ABI 栈帧机制
gcc -O0 -fno-stack-protector -mno-red-zone -fcf-protection=none -g /tmp/abi_demo2.c -o /tmp/abi_demo2
/tmp/abi_demo2

# 使用 Intel 语法反汇编三个关键函数
objdump -d -M intel --no-show-raw-insn /tmp/abi_demo2 | sed -n '/<sum8_sysv>:/,/^$/p; /<sum8_ms>:/,/^$/p; /<main>:/,/^$/p'
```

实测运行输出（`0x11+0x22+0x33+0x44+0x55+0x66+0x77+0x88 = 0x264`）：

```text
sysv=0x264, ms=0x264, clobber=22
```

### 3. 主调函数 `main()` 实测反汇编逐行注释（Intel 语法）

下面这段来自 `objdump -d -M intel` 的真实反汇编，把两种 ABI 的调用现场对比得淋漓尽致：

```asm
0000000000001214 <main>:
    ; === 函数序言：保护非易失寄存器 RBX，并确保 call 前 RSP 16 字节对齐 ===
    ; 进入 main 瞬间 RSP % 16 == 8（因为调用 main 的指令压入了 8 字节返回地址）
    1214:   push   rbp                      ; RSP -= 8 -> 此时 RSP % 16 == 0
    1215:   mov    rbp, rsp                 ; 建立 main 帧基址
    1218:   push   rbx                      ; 保存 Callee-Saved 寄存器 RBX（RSP -= 8 -> 末位为 8）
    1219:   sub    rsp, 0x28                ; 再减 40 字节（0x28），总计减去 0x30(48) -> RSP 恢复 16 字节对齐！

    ; === 调用 1：sum8_sysv(0x11, 0x22, 0x33, 0x44, 0x55, 0x66, 0x77, 0x88) ===
    ; System V AMD64：第 7、8 个参数从右向左压栈（共 16 字节，保持 RSP 16 字节对齐）
    121d:   push   0x88                     ; 压入第 8 参数 h (0x88)，RSP -= 8
    1222:   push   0x77                     ; 压入第 7 参数 g (0x77)，RSP -= 8
    ; 前 6 个参数装入 RDI/RSI/RDX/RCX/R8/R9（写 32 位子寄存器自动将对应 64 位寄存器高 32 位清零！）
    1224:   mov    r9d, 0x66                ; 第 6 参数 f = 0x0000000000000066（自动零扩展 R9 高 32 位）
    122a:   mov    r8d, 0x55                ; 第 5 参数 e = 0x0000000000000055（自动零扩展 R8 高 32 位）
    1230:   mov    ecx, 0x44                ; 第 4 参数 d = 0x0000000000000044（自动零扩展 RCX 高 32 位）
    1235:   mov    edx, 0x33                ; 第 3 参数 c = 0x0000000000000033（自动零扩展 RDX 高 32 位）
    123a:   mov    esi, 0x22                ; 第 2 参数 b = 0x0000000000000022（自动零扩展 RSI 高 32 位）
    123f:   mov    edi, 0x11                ; 第 1 参数 a = 0x0000000000000011（自动零扩展 RDI 高 32 位）
    1244:   call   1139 <sum8_sysv>         ; 压入返回地址 0x1249（RSP -= 8）并跳入 sum8_sysv
    1249:   add    rsp, 0x10                ; Caller 负责清理刚才压栈的 2 个参数（16 字节），同时更新 RFLAGS
    124d:   mov    QWORD PTR [rbp-0x18], rax; 从返回值寄存器 RAX 取出 r1 (0x264) 存入局部变量

    ; === 调用 2：sum8_ms(0x11, 0x22, 0x33, 0x44, 0x55, 0x66, 0x77, 0x88) ===
    ; Microsoft x64：第 5~8 参数从右向左压栈（4*8 = 32 字节），再额外开辟 32 字节 Shadow Space！
    1251:   push   0x88                     ; 压入第 8 参数 h (0x88)
    1256:   push   0x77                     ; 压入第 7 参数 g (0x77)
    1258:   push   0x66                     ; 压入第 6 参数 f (0x66)
    125a:   push   0x55                     ; 压入第 5 参数 e (0x55)
    125c:   sub    rsp, 0x20                ; 【核心特征】为前 4 参预留 32 字节 Shadow Space！（总计 0x40 字节，对齐 16）
    1260:   mov    r9d, 0x44                ; 第 4 参数 d -> R9
    1266:   mov    r8d, 0x33                ; 第 3 参数 c -> R8
    126c:   mov    edx, 0x22                ; 第 2 参数 b -> RDX
    1271:   mov    ecx, 0x11                ; 第 1 参数 a -> RCX
    1276:   call   1190 <sum8_ms>           ; 压入返回地址 0x127b 并跳入 sum8_ms
    127b:   add    rsp, 0x40                ; Caller 一次性清理 Shadow Space(0x20) + 4 个栈参(0x20) = 0x40 字节
    127f:   mov    QWORD PTR [rbp-0x20], rax; 从 RAX 取出 r2 (0x264) 存入局部变量

    ; === 调用 3 & 4：哪怕只有 1 个参数，Windows x64 照样必须预留 32 字节 Shadow Space！===
    1283:   mov    edi, 0xa                 ; SysV 单参：放入 EDI，无需预留 Shadow Space
    1288:   call   11db <clobber_sysv>      ; 调用 clobber_sysv(10)
    128d:   mov    rbx, rax                 ; 把结果暂存在非易失寄存器 RBX 中（保证跨越下一个 call 不被破坏！）
    1290:   sub    rsp, 0x20                ; 【注意】即使只有 1 个参数，MS x64 仍必须预留 0x20 字节 Shadow Space！
    1294:   mov    ecx, 0xa                 ; MS x64 单参：放入 ECX
    1299:   call   11f7 <clobber_ms>        ; 调用 clobber_ms(10)
    129e:   add    rsp, 0x20                ; Caller 清理 32 字节 Shadow Space
    12a2:   add    rax, rbx                 ; 将两次返回值相加（RBX 安然无恙！），结果 22 存入 RAX
    12a5:   mov    QWORD PTR [rbp-0x28], rax; 存入局部变量 r3

    ; === 调用 5：Linux 下可变参数函数 printf(...) 的经典标志 ===
    12a9:   mov    rcx, QWORD PTR [rbp-0x28]; 第 4 参数 r3 -> RCX
    12ad:   mov    rdx, QWORD PTR [rbp-0x20]; 第 3 参数 r2 -> RDX
    12b1:   mov    rax, QWORD PTR [rbp-0x18]
    12b5:   mov    rsi, rax                 ; 第 2 参数 r1 -> RSI
    12b8:   lea    rax, [rip+0xd49]         ; 取格式字符串地址（RIP 相对寻址）
    12bf:   mov    rdi, rax                 ; 第 1 参数 fmt -> RDI
    12c2:   mov    eax, 0x0                 ; 【SysV 变参铁律】AL = 0，告知 printf 本次传入了 0 个 XMM 浮点参数！
    12c7:   call   1030 <printf@plt>        ; 调用标准库 printf
    12cc:   mov    eax, 0x0                 ; main 返回值 0 -> EAX（自动清零 RAX 高 32 位）
    12d1:   mov    rbx, QWORD PTR [rbp-0x8] ; 恢复之前保存的非易失寄存器 RBX
    12d5:   leave                           ; 等价于 mov rsp, rbp; pop rbp
    12d6:   ret                             ; 返回给 libc 启动代码
```

#### 附：寄存器位宽别名与 `RFLAGS` 标志位精确影响说明

请特别留意上面反汇编中几个容易被忽略的硬件细节：
1. **32 位子寄存器写入的自动零扩展（Implicit Zero-Extension）**：
   虽然 `sum8_sysv` 的参数类型是 64 位 `long`，编译器传参 `0x11` 时却生成了 `mov edi, 0x11`（5 字节机器码）而非 `mov rdi, 0x11`（7 或 10 字节机器码）。这是因为 x86-64 规定：**任何对 32 位寄存器（`EAX`/`EDI`/`ECX`/`R8D` 等）的写入都会自动把对应 64 位寄存器（`RAX`/`RDI`/`RCX`/`R8`）的高 32 位全部清零**！编译器借此省下了 REX.W 前缀字节。但若改写 16 位（`DI`/`CX`）或 8 位（`DIL`/`CL`/`CH`），高 48/56 位则会**保持原值不变**。
2. **指令对 `RFLAGS`（`ZF/SF/CF/OF`）的副作用**：
   - `push`、`pop`、`mov`、`lea`、`call`、`ret` **完全不修改任何算术标志位**；
   - `sub rsp, 0x20` 与 `add rsp, 0x40` 属于算术指令，会改写 `ZF/SF/CF/OF/PF/AF`！以 `127b: add rsp, 0x40` 为例，在用户态栈高地址（如 `0x7fffffffd3c0`）加 `0x40` 得到 `0x7fffffffd400`：结果非零（`ZF=0`）、最高位 bit63 为 0（`SF=0`）、无无符号进位（`CF=0`）、无有符号溢出（`OF=0`）。

---

## 四、深入被调函数内部：为什么 Shadow Space 让 Windows 栈帧如此特别？

看完主调函数 `main()`，我们再把镜头切进两个被调函数 `sum8_sysv` 和 `sum8_ms` 的内部反汇编，你会瞬间彻底悟透 **Shadow Space（Home Space）** 存在的设计哲学！

### 1. `sum8_sysv` vs `sum8_ms` 内部汇编逐行对照（Intel 语法）

```asm
; ==================== Linux System V AMD64 版本 ====================
0000000000001139 <sum8_sysv>:
    1139:   push   rbp                      ; 保存旧帧指针
    113a:   mov    rbp, rsp                 ; RBP 指向当前栈帧基准
    113d:   sub    rsp, 0x30                ; 必须自己向下开辟 48 字节（6*8）局部栈空间，用来存放溢出的寄存器参数！
    1141:   mov    QWORD PTR [rbp-0x8], rdi ; 把第 1 参 a 备份到本函数栈帧内部 [rbp-0x08]
    1145:   mov    QWORD PTR [rbp-0x10], rsi; 把第 2 参 b 备份到 [rbp-0x10]
    1149:   mov    QWORD PTR [rbp-0x18], rdx; 把第 3 参 c 备份到 [rbp-0x18]
    114d:   mov    QWORD PTR [rbp-0x20], rcx; 把第 4 参 d 备份到 [rbp-0x20]
    1151:   mov    QWORD PTR [rbp-0x28], r8 ; 把第 5 参 e 备份到 [rbp-0x28]
    1155:   mov    QWORD PTR [rbp-0x30], r9 ; 把第 6 参 f 备份到 [rbp-0x30]
    ; ...（依次累加 [rbp-0x8] 到 [rbp-0x30]，即 a..f）...
    1180:   mov    rax, QWORD PTR [rbp+0x10]; 跨过 Saved RBP(+0x0) 和 RetAddr(+0x8)，读取第 7 参 g！
    1184:   add    rdx, rax                 ; 累加 g（同时更新 ZF/SF/CF/OF）
    1187:   mov    rax, QWORD PTR [rbp+0x18]; 读取第 8 参 h！
    118b:   add    rax, rdx                 ; 得到最终总和 0x264 放入返回值寄存器 RAX
    118e:   leave                           ; mov rsp, rbp; pop rbp（回收 0x30 字节局部空间）
    118f:   ret                             ; 弹出返回地址跳回 main

; ==================== Windows Microsoft x64 版本 ====================
0000000000001190 <sum8_ms>:
    1190:   push   rbp                      ; 保存旧帧指针
    1191:   mov    rbp, rsp                 ; 【惊艳细节】完全不需要 sub rsp！直接白嫖 Caller 给的 Shadow Space！
    1194:   mov    QWORD PTR [rbp+0x10], rcx; 第 1 参 a 归位到 Shadow Space 第 1 槽 [rbp+0x10]
    1198:   mov    QWORD PTR [rbp+0x18], rdx; 第 2 参 b 归位到 Shadow Space 第 2 槽 [rbp+0x18]
    119c:   mov    QWORD PTR [rbp+0x20], r8 ; 第 3 参 c 归位到 Shadow Space 第 3 槽 [rbp+0x20]
    11a0:   mov    QWORD PTR [rbp+0x28], r9 ; 第 4 参 d 归位到 Shadow Space 第 4 槽 [rbp+0x28]
    ; 接下来从 [rbp+0x10] 到 [rbp+0x48] 像数组一样一路连续读取 a, b, c, d, e, f, g, h！
    11a4:   mov    rdx, QWORD PTR [rbp+0x10]; 读 a (0x11)
    11a8:   mov    rax, QWORD PTR [rbp+0x18]; 读 b (0x22)
    11ac:   add    rdx, rax
    11af:   mov    rax, QWORD PTR [rbp+0x20]; 读 c (0x33)
    11b3:   add    rdx, rax
    11b6:   mov    rax, QWORD PTR [rbp+0x28]; 读 d (0x44)
    11ba:   add    rdx, rax
    11bd:   mov    rax, QWORD PTR [rbp+0x30]; 读第 5 参 e (0x55) —— 紧挨着 Shadow Space！
    11c1:   add    rdx, rax
    11c4:   mov    rax, QWORD PTR [rbp+0x38]; 读第 6 参 f (0x66)
    11c8:   add    rdx, rax
    11cb:   mov    rax, QWORD PTR [rbp+0x40]; 读第 7 参 g (0x77)
    11cf:   add    rdx, rax
    11d2:   mov    rax, QWORD PTR [rbp+0x48]; 读第 8 参 h (0x88)
    11d6:   add    rax, rdx                 ; 最终和 0x264 放入 RAX
    11d9:   pop    rbp                      ; 因为没动过 RSP，甚至不需要 leave，直接 pop rbp！
    11da:   ret
```

#### AT&T 语法快速对照（以 `sum8_ms` 前 5 行为例）

如果你在 GDB 默认配置或 macOS/Linux 默认 `objdump -d` 中遇到 AT&T 语法，请牢记**源在前、目的在后、寄存器带 `%`、偏移写在括号外**：

```asm
; AT&T 语法（src, dst）                    <==>   Intel 语法（dst, src）
push   %rbp                                <==>   push   rbp
mov    %rsp, %rbp                          <==>   mov    rbp, rsp
mov    %rcx, 0x10(%rbp)                    <==>   mov    QWORD PTR [rbp+0x10], rcx
mov    %rdx, 0x18(%rbp)                    <==>   mov    QWORD PTR [rbp+0x18], rdx
mov    0x30(%rbp), %rax                    <==>   mov    rax, QWORD PTR [rbp+0x30]
```

### 2. GDB 实测内存快照 + 精确定位 ASCII 栈帧图解

我们在 GDB 中分别在 `sum8_sysv` 和 `sum8_ms` 完成参数归位后停下，执行 `x/10gx $rsp` 查看真实内存，得到如下**一字未改的实测输出**：

```text
=== IN sum8_sysv (after spills) ===
rsp = 0x7fffffffd3b0,  rbp = 0x7fffffffd3e0
0x7fffffffd3b0:  0x0000000000000066   0x0000000000000055
0x7fffffffd3c0:  0x0000000000000044   0x0000000000000033
0x7fffffffd3d0:  0x0000000000000022   0x0000000000000011
0x7fffffffd3e0:  0x00007fffffffd430   0x0000555555555249
0x7fffffffd3f0:  0x0000000000000077   0x0000000000000088

=== IN sum8_ms (after spills) ===
rsp = 0x7fffffffd3b0,  rbp = 0x7fffffffd3b0
0x7fffffffd3b0:  0x00007fffffffd430   0x000055555555527b
0x7fffffffd3c0:  0x0000000000000011   0x0000000000000022
0x7fffffffd3d0:  0x0000000000000033   0x0000000000000044
0x7fffffffd3e0:  0x0000000000000055   0x0000000000000066
0x7fffffffd3f0:  0x0000000000000077   0x0000000000000088
```

把这两份实测内存快照绘制成高地址在上、低地址在下的并排 ASCII 栈帧图，**Shadow Space 的设计奥秘一目了然**：

```text
   System V AMD64 (sum8_sysv)                  Microsoft x64 (sum8_ms)
           [高地址 High]                               [高地址 High]
  +------------------------------+            +------------------------------+
  | [rbp+0x18] = 0x88 (第8参 h)  |            | [rbp+0x48] = 0x88 (第8参 h)  |
  +------------------------------+            +------------------------------+
  | [rbp+0x10] = 0x77 (第7参 g)  |            | [rbp+0x40] = 0x77 (第7参 g)  |
  +==============================+            +------------------------------+
  | [rbp+0x08] = 0x555555555249  | <- RetAddr | [rbp+0x38] = 0x66 (第6参 f)  |
  +------------------------------+            +------------------------------+
  | [rbp+0x00] = 0x7fffffffd430  | <- RBP     | [rbp+0x30] = 0x55 (第5参 e)  |
  +==============================+            +~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~+
  | [rbp-0x08] = 0x11 (溢出 a)   |            | [rbp+0x28] = 0x44 (Home R9)  | \
  +------------------------------+            +------------------------------+  |
  | [rbp-0x10] = 0x22 (溢出 b)   |            | [rbp+0x20] = 0x33 (Home R8)  |  | 32 字节
  +------------------------------+            +------------------------------+  | Shadow Space
  | [rbp-0x18] = 0x33 (溢出 c)   |            | [rbp+0x18] = 0x22 (Home RDX) |  | (由 Caller
  +------------------------------+            +------------------------------+  |  提前预留!)
  | [rbp-0x20] = 0x44 (溢出 d)   |            | [rbp+0x10] = 0x11 (Home RCX) | /
  +------------------------------+            +==============================+
  | [rbp-0x28] = 0x55 (溢出 e)   |            | [rbp+0x08] = 0x55555555527b  | <- RetAddr
  +------------------------------+            +------------------------------+
  | [rbp-0x30] = 0x66 (溢出 f)   | <- RSP     | [rbp+0x00] = 0x7fffffffd430  | <- RBP & RSP
  +------------------------------+            +------------------------------+
           [低地址 Low]                                [低地址 Low]
```

看看右侧 Microsoft x64 栈帧从 `[rbp+0x10]` 到 `[rbp+0x48]`：`0x11, 0x22, 0x33, 0x44, 0x55, 0x66, 0x77, 0x88` —— **全部 8 个参数在栈上无缝拼成了一整块连续数组！**
这就是 Microsoft 强行规定 32 字节 Shadow Space（又名 Home Space / Register Parameter Area）的两大核心工程原因：
1. **简化调试与无优化代码**：调试模式下把 `RCX/RDX/R8/R9` 往 `[rsp+0x08 .. rsp+0x20]` 一存，函数不需要调整自己的栈帧就能让所有参数按统一正偏移排列；
2. **极简实现可变参数（`va_list`）**：在 Windows x64 下实现 `printf(fmt, ...)` 时，只要把 `RCX/RDX/R8/R9` 顺序存进 Shadow Space，全部变参就立刻变成了一块连续内存，用一个简单的指针 `va_list` 每次 `+8` 就能遍历所有参数！（相比之下，System V AMD64 的 `va_list` 是一个复杂的 24 字节结构体，要分别维护 `gp_offset`、`fp_offset`、`overflow_arg_area` 和 `reg_save_area`！）

---

## 五、易失 vs 非易失寄存器契约：`RSI` 的惊天反转实证

很多初学者认为“调用约定 = 参数放哪几个寄存器”，这其实只看懂了一半！另一半同样致命的规则是：**哪些寄存器被调函数可以随便弄脏（Volatile / Caller-Saved），哪些寄存器被调函数绝对必须完好归还（Non-Volatile / Callee-Saved）**。

让我们用 `-O1` 优化编译前面的 `abi_demo2.c`，看看同一个“强行修改 `RSI` 寄存器”的 C 函数在两种 ABI 下生成的真实机器码有多大区别：

```bash
gcc -O1 -fno-stack-protector -mno-red-zone -fcf-protection=none /tmp/abi_demo2.c -o /tmp/abi_demo2_o1
objdump -d -M intel --no-show-raw-insn /tmp/abi_demo2_o1 | sed -n '/<clobber_sysv>:/,/^$/p; /<clobber_ms>:/,/^$/p'
```

实测反汇编输出：

```asm
0000000000001173 <clobber_sysv>:
    1173:   lea    rsi, [rdi+0x1]   ; SysV 下 RSI 是易失寄存器！直接往里写 RDI+1，完全不保存旧值
    1177:   mov    rax, rsi         ; 把结果放入返回值寄存器 RAX
    117a:   ret                     ; 潇洒返回（RSI 旧值已被破坏，Caller 自己负责！）

000000000000117b <clobber_ms>:
    117b:   push   rsi              ; 【关键差异】MS x64 下 RSI 是非易失寄存器！动它之前必须先压栈保存！
    117c:   lea    rsi, [rcx+0x1]   ; 注意第 1 参也变成了 RCX！计算 RCX+1 放入 RSI
    1180:   mov    rax, rsi         ; 把结果放入返回值寄存器 RAX
    1183:   pop    rsi              ; 返回前必须弹出恢复 RSI 原值，确保 Caller 的 RSI 纹丝不动！
    1184:   ret
```

这就是为什么你在逆向大型函数（尤其是开启 `-O2` 的释放版程序）时，经常在函数最开头看到一排整齐的 `push` 指令，而在 `ret` 之前看到完全对称倒序的一排 `pop` 指令：

```asm
; 典型的复杂函数序言与尾声（保护 Callee-Saved 寄存器）
complex_func:
    push   r15          ; 保存非易失寄存器 R15
    push   r14          ; 保存非易失寄存器 R14
    push   r13          ; 保存非易失寄存器 R13
    push   r12          ; 保存非易失寄存器 R12
    push   rbp          ; 保存帧指针 RBP
    push   rbx          ; 保存非易失寄存器 RBX
    sub    rsp, 0x28    ; 开辟局部空间并保障 16 字节对齐
    ; ... 函数主体自由使用 RBX/R12-R15 存放跨越子函数调用的长寿命变量 ...
    add    rsp, 0x28    ; 释放局部空间
    pop    rbx          ; 严格按 LIFO 逆序恢复所有非易失寄存器
    pop    rbp
    pop    r12
    pop    r13
    pop    r14
    pop    r15
    ret
```

> [!TIP]
> **逆向视角衔接（从寄存器保存与传参一眼识别恶意代码、修复反编译伪代码与构造 ROP）**
> 1. **修复 IDA Pro / Ghidra 失真的反编译原型**：反编译器有时会因为手写汇编、混淆或优化（如 LTO 内部自定义调用约定）误判函数参数个数或 ABI（例如把 `ms_abi` 的 UEFI 模块按 Linux 规则解译）。在 IDA 中光标停在函数名上按 `Y`（Set Type），可以手动指定 `__fastcall`（Windows x64 默认记法）或 `__usercall`；在 Ghidra 中右键函数名/函数签名选择 `Edit Function Signature`（或 Listing 窗口右键 `Edit Function`）即可切换 `Calling Convention` 下拉框，反编译伪代码会瞬间从一堆 `in_RCX`/`unaff_RSI` 变成清晰可读的 C 参数！
> 2. **快速排查跨调用存活变量**：逆向复杂循环时，若看到某个值被存进 `RBX`、`R12`–`R15`（Windows 还包括 `RSI`/`RDI`），说明这个变量**一定需要跨越函数内部的子 `call` 调用长期存活**（比如结构体指针、循环计数器或文件句柄）。
> 3. **漏洞利用（ROP 链）与 Frida Hook 的直接指引**：
>    - 在 Linux x86-64 写 ROP 调用 `system("/bin/sh")` 时，你需要找 `pop rdi; ret` gadget；而在 Windows x64 上，你需要找的是 `pop rcx; ret` gadget，并且还要记得预留 32 字节 Shadow Space 和对齐 `RSP`！
>    - 在 Frida 中使用 `Interceptor.attach` 拦截目标函数 `onEnter(args)` 时，`args[0], args[1]...` 正是 Frida 根据当前平台 ABI 自动帮你从 `RDI/RSI/...`（Linux/macOS）或 `RCX/RDX/...`（Windows）以及对应栈偏移中提取出来的！

在真正上手编写跨平台内联汇编、Shellcode 或修改调用栈帧时，下面这三条高频踩坑点同样值得反复警醒：

> [!WARNING]
> **常见坑点与避坑指南（实战中 90% 的手写汇编崩溃都栽在这三件事上）**
> 1. **忘记 16 字节栈对齐导致 `movaps` 直接段错误（SIGSEGV / Access Violation）**：
>    现代编译器和 glibc/ucrt 的 `printf`、`memcpy` 等库函数内部大量使用 SSE 指令 `movaps xmmword ptr [rsp+...], xmm0`，该指令**在硬件层面强制要求内存地址必须是 16 字节对齐**。只要你在手写汇编、Shellcode 或 ROP 链中执行 `call` 前让 `RSP` 末位是 `8` 而不是 `0`，程序就会在看似无害的 `printf` 内部瞬间崩掉！修复方法是在 `call` 之前插入一条 `sub rsp, 8`（或 ROP 链里垫一个单条 `ret` gadget）。
> 2. **Windows x64 下省略 32 字节 Shadow Space 引发静默栈破坏**：
>    即便你调用的 Windows API（例如 `Sleep(1000)`）只有 1 个参数，调用者**依然必须在栈上预留完整的 `0x20`（32 字节）Shadow Space**！否则 `Sleep` 内部只要顺手执行 `mov [rsp+0x10], rdx` 备份寄存器，就会直接踩毁调用者自己的局部变量甚至返回地址！
> 3. **混淆两个平台的 `RSI`/`RDI` 易失性与参数位置**：
>    千万不要把 Linux 的 `RDI` 当成 Windows 的第 1 参数，也千万不要在手写 Windows x64 汇编函数里不经 `push rdi`/`push rsi` 就直接执行 `rep movsb` 串拷贝！在 Linux 下这完全合法，但在 Windows x64 下这直接违反了非易失寄存器契约，返回后极易导致上层调用者指针飞掉。

---

## 课后动手小练习

### 练习 1：一眼识破平台与参数（静态反汇编阅读）

观察下面一段脱离了符号表的未知 64 位函数调用片段（Intel 语法），请回答：
1. 这段代码大概率来自哪个操作系统平台（Windows 还是 Linux/macOS）？给出至少 **2 条** 铁证。
2. 函数 `sub_140001500` 一共接收了多少个参数？写出从第 1 参数到最后一个参数的值（按 C 函数调用形参从左到右排列）。

```asm
0x140001020:  sub    rsp, 0x38
0x140001024:  mov    QWORD PTR [rsp+0x28], 0x600
0x14000102d:  mov    QWORD PTR [rsp+0x20], 0x500
0x140001036:  mov    r9d, 0x400
0x14000103c:  mov    r8d, 0x300
0x140001042:  mov    edx, 0x200
0x140001047:  mov    ecx, 0x100
0x14000104c:  call   sub_140001500
0x140001051:  add    rsp, 0x38
0x140001055:  ret
```

<details><summary>点击查看参考答案与解析</summary>

1. **所属平台：Windows x64（Microsoft x64 调用约定）**。铁证如下：
   - **传参寄存器组为 `ECX/EDX/R8D/R9D`**（完全未使用 Linux 的 `EDI/ESI`）；
   - **栈顶 `[rsp+0x00 .. rsp+0x1f]` 共 32 字节（`0x20`）被刻意留空**，栈参数从 `[rsp+0x20]` 开始写入，这正是 Windows x64 的 **32 字节 Shadow Space** 铁证；
   - 顺带一提，镜像基址 `0x140000000` 也是 Windows 64 位 PE 文件（`.exe`）的经典默认加载基址；且 `sub rsp, 0x38`（`0x20` Shadow Space + `0x10` 两个栈参 + `0x08` 补齐进入函数时 `RSP%16==8` 的 16 字节对齐）完美符合 Microsoft x64 栈帧算术！
2. **共 6 个参数**，按 C 语言从左到右依次为：
   - 第 1 参：`0x100`（来自 `ECX`）
   - 第 2 参：`0x200`（来自 `EDX`）
   - 第 3 参：`0x300`（来自 `R8D`）
   - 第 4 参：`0x400`（来自 `R9D`）
   - 第 5 参：`0x500`（来自 `[rsp+0x20]`，进入 `sub_140001500` 后变成 `[rsp+0x28]`）
   - 第 6 参：`0x600`（来自 `[rsp+0x28]`，进入 `sub_140001500` 后变成 `[rsp+0x30]`）
   - 对应 C 调用等价于：`sub_140001500(0x100, 0x200, 0x300, 0x400, 0x500, 0x600);`

</details>

---

### 练习 2：混合整数与浮点参数的寄存器分配（双 ABI 对比）

假设有如下 C 函数声明：

```c
double calc(int a, double x, long long b, float y, int c);
```

请分别写出在 **Linux System V AMD64 ABI** 与 **Windows Microsoft x64 ABI** 下，调用 `calc(1, 2.5, 3, 4.5f, 5)` 时，这 5 个参数各自存放在哪个寄存器或栈槽中？返回值存放在哪个寄存器？

<details><summary>点击查看参考答案与解析</summary>

这道题专门检验你是否真正掌握了两种 ABI 在**“混合整数与浮点参数编号规则”**上的隐藏差异！

1. **Linux System V AMD64 ABI（整数与浮点寄存器各自独立计数）**：
   - 第 1 参 `int a`（第 1 个整数）→ **`EDI`**
   - 第 2 参 `double x`（第 1 个浮点）→ **`XMM0`**
   - 第 3 参 `long long b`（第 2 个整数）→ **`RSI`**
   - 第 4 参 `float y`（第 2 个浮点）→ **`XMM1`**
   - 第 5 参 `int c`（第 3 个整数）→ **`EDX`**
   - **全部 5 个参数都通过寄存器传递，无需压栈！**
   - 返回值 `double` → **`XMM0`**

2. **Windows Microsoft x64 ABI（前 4 个槽位由整数与浮点共享编号，第 5 参必走栈！）**：
   - 第 1 参 `int a`（槽位 1，整数）→ **`ECX`**（此时 `XMM0` 被占用跳过）
   - 第 2 参 `double x`（槽位 2，浮点）→ **`XMM1`**（注意不是 `XMM0`！此时 `RDX` 被占用跳过）
   - 第 3 参 `long long b`（槽位 3，64 位整数）→ **`R8`**（此时 `XMM2` 被占用跳过；注意：若原型写 `long b`，在 Windows LLP64 模型下 `sizeof(long) == 4`，实际会使用 32 位寄存器 `R8D`）
   - 第 4 参 `float y`（槽位 4，浮点）→ **`XMM3`**（此时 `R9` 被占用跳过）
   - 第 5 参 `int c`（超出前 4 槽！）→ **栈上 `[rsp+0x20]`**（Shadow Space 正上方）
   - 返回值 `double` → **`XMM0`**

</details>

---

### 练习 3：本地动手复现——验证 Linux `printf` 的 `AL` 寄存器规则与 Red Zone

请在本地 Linux 终端（临时文件放在 `/tmp` 并在实验后删除）完成以下小实验：
1. 写一个仅含 `printf("sum = %.2f\n", 1.25 + 2.75);` 的极简 C 文件，用 `gcc -O1 -fcf-protection=none /tmp/var_test.c -o /tmp/var_test` 编译；
2. 用 `objdump -d -M intel /tmp/var_test` 查看 `main()`，观察调用 `printf` 之前 `eax`/`al` 的值变成了多少？为什么不再是 `0`？
3. 再写一个只有 2 个局部 `long` 变量的叶函数，分别用默认参数（开启红区）和 `-mno-red-zone` 编译，对比两条反汇编是否省略了 `sub rsp` 指令。

<details><summary>点击查看参考答案与解析</summary>

在终端执行以下可一键复现的命令（末尾自动清理 `/tmp`）：

```bash
cat << 'EOF' > /tmp/var_test.c
#include <stdio.h>

__attribute__((noinline))
long leaf_demo(long a, long b) {
    long x = a * 2;
    long y = b * 3;
    return x + y;
}

int main(void) {
    printf("sum = %.2f, leaf = %ld\n", 1.25 + 2.75, leaf_demo(3, 4));
    return 0;
}
EOF
gcc -O1 -fcf-protection=none /tmp/var_test.c -o /tmp/var_test
objdump -d -M intel --no-show-raw-insn /tmp/var_test | sed -n '/<main>:/,/^$/p'
gcc -O0 -fno-stack-protector -fcf-protection=none /tmp/var_test.c -o /tmp/var_rz
gcc -O0 -fno-stack-protector -mno-red-zone -fcf-protection=none /tmp/var_test.c -o /tmp/var_nrz
echo "--- WITH RED ZONE ---"
objdump -d -M intel --no-show-raw-insn /tmp/var_rz | sed -n '/<leaf_demo>:/,/^$/p'
echo "--- WITHOUT RED ZONE ---"
objdump -d -M intel --no-show-raw-insn /tmp/var_nrz | sed -n '/<leaf_demo>:/,/^$/p'
rm -f /tmp/var_test.c /tmp/var_test /tmp/var_rz /tmp/var_nrz
```

**关键观察结论**：
1. 在 `main()` 调用 `printf`（在 Ubuntu 等默认开启 `_FORTIFY_SOURCE` 的发行版上，`-O1` 会将其替换为 `__printf_chk(2, fmt, ...)`）之前，你会清晰看到 **`mov eax, 0x1`**（即 `AL = 1`），同时浮点常量 `4.0` 通过 `movsd xmm0, ...` 装入 **`XMM0`**！这是因为本次向可变参数函数传递了 **1 个向量/浮点寄存器参数**（`XMM0`），而 `leaf_demo(3, 4)` 的整数返回值通过通用寄存器（`__printf_chk` 下为 `RDX`，关闭 fortify 时为 `RSI`）传递，不计入 `AL`。
2. 对比 `leaf_demo` 的 `-O0` 反汇编：
   - **默认开启红区（Red Zone）**：函数序言只有 `push rbp; mov rbp, rsp`，**完全没有 `sub rsp, ...`**，直接读写 `[rbp-0x8]`、`[rbp-0x10]`、`[rbp-0x18]`、`[rbp-0x20]`，利用的正是 System V AMD64 允许叶函数免费使用的 128 字节红区！
   - **加上 `-mno-red-zone`**：编译器被迫显式生成 `sub rsp, ...` 开辟栈帧，并在结尾改用 `leave` 释放栈帧。

</details>

<!-- NEXT_STEP_NAV_START -->
---

> ⬅️ 上一课：[函数参数悬疑清单 #2 终极破案](./26-function-parameters-mystery-listery-2-solved-architecture.md) ｜ 📖 [本课目录](./README.md) ｜ ➡️ 下一课：[32 位 x86 调用约定（上）——栈传参机制、`cdecl` 与 `stdcall…](./28-function-parameters-32-bit-calling-conventions-part-1-arch.md)
