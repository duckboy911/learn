# 第 23 课：单参数函数调用的汇编逐行拆解与双 ABI 对照（Function Parameters: Pass1Parameter.c Explanation）

> 📍 **当前位置**：[首页](../../README.md) › [🧭 通关向导](../../LEARNING-PATH.md) › [阶段 2](../README.md) › [2.1 x86-64 汇编主课（OST2 Arch1001）](./README.md) › 第 23 / 69 课

> | 项目 | 内容 |
> | :--- | :--- |
> | **所属阶段** | [阶段 2：汇编入门（x86-64 主线 & ARM 选修）](../README.md) |
> | **所属课程** | [2.1 x86-64 汇编主课 — OST2 Architecture 1001](./README.md)（第 23 / 69 课） |
> | **原视频 / 课程直达** | [YouTube 第 23 课原视频](https://www.youtube.com/watch?v=E8-XRHgyhAk&list=PLUFkSN0XLZ-m9B0DhHjkXd8foIMuZO1Gd&index=23) ｜ [OST2 官网课程主页](https://ost2.fyi/Arch1001) |
> | **时长 / 章节范围** | `1:22`（Function Parameters 函数传参模块 — `Pass1Parameter.c` 精讲篇） |
> | **前置知识** | 第 3–8 课（x86-64 通用寄存器别名、`push`/`pop`/`call`/`ret`/`mov`/`add`/`sub`）、第 11–21 课（栈帧布局与局部变量）、第 22 课（`Pass1Parameter.c` 导学与传参问题引入） |
> | **资料溯源与严谨度** | 基于本集原视频元数据与对应核心逆向技术原理编写，原样本逐帧细节与偏移请对照原视频；本文围绕 OST2 经典 `Pass1Parameter.c` 单参数函数调用主题设计等价可复现教学代码，所有 Linux System V AMD64 与 Microsoft x64（`__attribute__((ms_abi))`）反汇编及 GDB 寄存器/栈内存/标志位快照均在 Linux x86-64 GCC 13.3 + GDB 15.0 环境下实测验证，并同步对照原课 Windows MSVC x64 (`/Od`) 汇编特征。 |

---

## 本节学习目标

完成本课逐行反汇编分析与双 ABI 实测后，你应当能够做到：

1. **逐条读懂单参数函数调用的完整汇编闭环**：能够将 `main` 装载参数、`call` 压入返回地址、`func` 接收并保存参数、完成运算、写入返回值寄存器 `EAX/RAX` 以及 `ret` 返回 `main` 的每一条指令精确映射回 C 源码，并无障碍对照 Intel 与 AT&T 两种语法。
2. **彻底厘清 Windows x64 与 Linux System V AMD64 的首参传递差异**：牢记 Linux 下第 1 个整数参数走 `RDI/EDI` 且无影子空间，被调函数将参数保存到自身负偏移栈帧（如 `[rbp-0x14]`）；Windows x64 下第 1 个整数参数走 `RCX/ECX` 且调用者须预留 32 字节 **Shadow Space（影子空间）**，被调函数常向**正偏移**（`[rbp+0x10]` 或 MSVC 无帧指针下的 `[rsp+0x08]`）回写参数。
3. **精准追踪寄存器位宽副作用、栈帧对齐与 `RFLAGS` 状态**：解释 `mov edi, 0x1111` / `mov ecx, 0x1111` 为何会自动清零对应 64 位寄存器的高 32 位，算清 `call` 前后 `RSP` 的 16 字节对齐规律，并验证 `mov`、`sub rsp` 与 `add eax` 对标志寄存器 `RFLAGS`（`CF/PF/AF/ZF/SF/OF`）的不同影响。
4. **看穿不同编译选项下的“变身术”**：能够在 GDB 中独立单步追踪参数与栈帧状态，并识别出 Linux **Red Zone（红区）** 省略 `sub rsp` 以及 `-O2` 优化下 **尾调用（Tail-Call `jmp`）** 与 **`lea` 算术替代** 等实战逆向高频模式。

---

## 核心英文术语对照表

| 英文术语 | 中文含义 | 本课核心理解 |
| :--- | :--- | :--- |
| **Caller / Callee** | 调用者 / 被调函数 | 发起 `call` 的一方（如 `main`）称为 Caller，被调用执行的一方（如 `func`）称为 Callee |
| **Argument vs. Parameter** | 实参 vs. 形参 | 调用点传入的具体值（如 `0x1111`）称 Argument；函数定义中接收该值的变量（如 `int a`）称 Parameter |
| **Calling Convention (ABI)** | 调用约定（应用二进制接口） | 编译器与系统共同遵守的底层契约，规定参数放哪个寄存器/栈位、谁清理栈、返回值放哪、哪些寄存器必须保存 |
| **Register Parameter Passing** | 寄存器传参 | x86-64 架构摒弃了传统 32 位全栈压参习惯，优先将前 4 个（Windows）或前 6 个（Linux）整数参数直接装入通用寄存器 |
| **Parameter Spilling / Homing** | 参数溢写 / 落栈备份 | 未优化模式（`-O0` / `/Od`）下，Callee 在函数开头把寄存器里的参数拷回栈内存，方便调试器按地址观察和修改 |
| **Shadow Space (Home Space)** | 影子空间（归位空间） | Windows x64 ABI 强制要求 Caller 在 `call` 前于栈顶额外预留的 32 字节（`0x20`）空白区，供 Callee 备份 `RCX/RDX/R8/R9` |
| **Return Address** | 返回地址 | `call` 指令自动压入栈顶的下一条待执行指令地址（原 `RIP`），供 `ret` 弹出以跳回 Caller |
| **Return Value Register (`RAX`)** | 返回值寄存器 | 无论是 Windows x64 还是 Linux System V AMD64，64/32/16/8 位整数返回值均统一通过 `RAX/EAX/AX/AL` 带回 |
| **Implicit Zero-Extension (32→64)** | 32 位写入自动零扩展 | x86-64 硬性架构规定：任何写 32 位子寄存器（如 `EDI`/`ECX`/`EAX`）的指令都会自动将高 32 位清零；写 16/8 位则保留高位 |
| **Volatile (Caller-Saved) Register** | 易失性（调用者保存）寄存器 | 如 `RAX/RCX/RDX/RDI/RSI/R8–R11`（不同 ABI 略有差异），Callee 可自由覆盖而不必恢复 |
| **Leaf Function & Red Zone** | 叶子函数与红区 | 内部不再调用其他函数的称为叶子函数；Linux ABI 允许其直接使用 `RSP` 下方 128 字节（Red Zone）而免调 `RSP` |
| **Tail-Call Optimization (TCO)** | 尾调用优化 | 当函数最后一步只是直接返回另一函数的调用结果时，编译器优化为 `jmp` 复用当前栈帧而非 `call + ret` |

---

## 一、完整反汇编总览：C 源码与双语法对照

在前面的第 11–21 课中，我们一直待在单个函数 `main` 的内部，观察标量、数组与结构体局部变量如何在栈帧里排布。从第 22 课开始，课程正式跨过“单函数边界”，进入逆向工程中占比最高的场景——**函数间的数据交接（Function Parameters）**。

本课聚焦最基础却最关键的起点：**只传递 1 个整数参数并接收返回值**。下面这份等价教学程序 `Pass1Parameter.c` 严格复现了 OST2 `Pass1Parameter.c` 的核心结构：主函数 `main` 传入十六进制特征值 `0x1111`，被调函数 `func` 接收参数 `a`，在局部运算 `a + 0x2222` 后存入局部变量 `i` 并返回给 `main`（额外加上 `0x2222` 既能让结果 `0x3333` 在内存转储中一眼可辨，也能让我们同时实测算术指令对标志位 `RFLAGS` 的影响）：

```c
// Pass1Parameter.c — 单参数传递与返回值教学示例（OST2 Arch1001 等价可复现范式）
__attribute__((noinline))   // 仅在实验编译时防止 -O2 将 func 直接内联进 main
int func(int a) {
    int i = a + 0x2222;     // 使用第 1 个参数 a 参与计算，结果存入局部变量 i
    return i;               // 返回 0x1111 + 0x2222 = 0x3333
}

int main(void) {
    int ret = func(0x1111); // 向 func 传入单个 32 位整型实参 0x1111
    return ret;             // 将返回值继续返回给运行时启动代码
}
```

我们先在 Linux x86-64（GCC 13.3）下关闭优化、关闭栈金丝雀并显式关闭红区（`-mno-red-zone`，便于看清完整栈帧开辟与回收过程），编译并导出 Intel 语法反汇编：

```bash
gcc -O0 -fno-stack-protector -mno-red-zone -g Pass1Parameter.c -o pass1_sysv
objdump -d -M intel --no-show-raw-insn pass1_sysv | sed -n '/<func>:/,/^$/p; /<main>:/,/^$/p'
```

### 1. Linux System V AMD64 — Intel 语法完整反汇编（附逐行中文注释）

```asm
0000000000001129 <func>:
    ; === 1. 被调函数序言 (Callee Prologue) ===
    1129:   endbr64                         ; Intel CET 间接跳转着陆标记（现代 Linux GCC 默认生成，无数据副作用）
    112d:   push   rbp                      ; 将调用者 main 的 RBP 压栈保存（RSP -= 8）
    112e:   mov    rbp, rsp                 ; 建立 func 自己的栈帧基准：RBP = RSP
    1131:   sub    rsp, 0x18                ; 为 func 开辟 24 字节局部栈空间（RSP -= 0x18，更新 RFLAGS）

    ; === 2. 参数溢写落栈 (Parameter Spilling)：保存来自 EDI 的第 1 参 a ===
    1135:   mov    DWORD PTR [rbp-0x14], edi ; ★ 核心：把第 1 参寄存器 EDI (0x1111) 备份到自身栈帧 [rbp-0x14]

    ; === 3. 执行 int i = a + 0x2222; ===
    1138:   mov    eax, DWORD PTR [rbp-0x14] ; 从栈槽读回参数 a (0x1111) 至 EAX（自动清零 RAX 高 32 位）
    113b:   add    eax, 0x2222              ; EAX = 0x1111 + 0x2222 = 0x3333（更新 RFLAGS）
    1140:   mov    DWORD PTR [rbp-0x4], eax  ; 将结果 0x3333 存入局部变量 i（位于 [rbp-0x4]）

    ; === 4. 执行 return i; 并收尾 (Callee Epilogue) ===
    1143:   mov    eax, DWORD PTR [rbp-0x4]  ; ★ 返回值约定：将待返回的 i (0x3333) 装入 EAX/RAX
    1146:   leave                           ; 等价于 mov rsp, rbp; pop rbp（回收 0x18 字节并恢复 main 的 RBP）
    1147:   ret                             ; 从栈顶弹出返回地址 0x...115e 写入 RIP，跳回 main

0000000000001148 <main>:
    ; === 1. 调用者序言 (Caller Prologue) ===
    1148:   endbr64
    114c:   push   rbp                      ; 保存启动代码 (__libc_start_main) 的 RBP
    114d:   mov    rbp, rsp                 ; 建立 main 的栈帧基准
    1150:   sub    rsp, 0x10                ; 为 main 的局部变量 ret 开辟 16 字节栈空间（保持 16 字节对齐！）

    ; === 2. 装载实参并调用 func(0x1111) ===
    1154:   mov    edi, 0x1111              ; ★ 核心：按 System V ABI，将第 1 参放入 32 位 EDI（RDI 高 32 位自动清零）
    1159:   call   1129 <func>              ; 自动压入下一条地址 0x...115e 至栈顶（RSP -= 8），并跳转到 func

    ; === 3. 接收返回值并退出 ===
    115e:   mov    DWORD PTR [rbp-0x4], eax ; ★ 接收 func 留下的返回值 EAX (0x3333)，存入局部变量 ret
    1161:   mov    eax, DWORD PTR [rbp-0x4] ; 将 ret 再次装入 EAX，作为 main 自己的返回值
    1164:   leave                           ; 回收 main 的栈帧并恢复旧 RBP
    1165:   ret                             ; 弹出 main 的返回地址，结束程序
```

用一张 Mermaid 流程图可以把 `main` 与 `func` 之间“交接棒”的完整数据流一目了然地串起来：

```mermaid
flowchart TD
    M1["main 序言: 开辟 0x10 字节并保持 RSP 16 字节对齐"] --> M2["main 装参: mov edi, 0x1111"]
    M2 --> M3["main 调用: call func 压入返回地址并跳转"]
    M3 --> F1["func 序言: push rbp / mov rbp, rsp / sub rsp, 0x18"]
    F1 --> F2["func 落栈备份: mov DWORD [rbp-0x14], edi"]
    F2 --> F3["func 运算: 读 [rbp-0x14] 加 0x2222 写入局部 i [rbp-0x4]"]
    F3 --> F4["func 装返回值: mov eax, DWORD [rbp-0x4] 得 0x3333"]
    F4 --> F5["func 尾声: leave 回收栈帧 / ret 弹返回地址回 main"]
    F5 --> M4["main 接棒: mov DWORD [rbp-0x4], eax 存入 ret 并返回"]
```

### 2. 对照组：AT&T 语法等价输出

如果你在 Linux 下直接运行不带 `-M intel` 的 `objdump -d pass1_sysv`，看到的是源操作数在前、目标操作数在后的 **AT&T 语法**（寄存器带 `%`，立即数带 `$`）：

```asm
; AT&T 语法对照（objdump -d --no-show-raw-insn pass1_sysv 实测输出）
0000000000001129 <func>:
    1129:   endbr64
    112d:   push   %rbp
    112e:   mov    %rsp,%rbp
    1131:   sub    $0x18,%rsp               ; 对应 Intel: sub rsp, 0x18
    1135:   mov    %edi,-0x14(%rbp)         ; ★ 方向反转！把 %edi 写入 -0x14(%rbp)
    1138:   mov    -0x14(%rbp),%eax         ; 从 -0x14(%rbp) 读到 %eax
    113b:   add    $0x2222,%eax             ; %eax = %eax + 0x2222
    1140:   mov    %eax,-0x4(%rbp)
    1143:   mov    -0x4(%rbp),%eax
    1146:   leave
    1147:   ret

0000000000001148 <main>:
    1148:   endbr64
    114c:   push   %rbp
    114d:   mov    %rsp,%rbp
    1150:   sub    $0x10,%rsp
    1154:   mov    $0x1111,%edi             ; ★ 立即数带 $ 前缀，目标 %edi 在右
    1159:   call   1129 <func>
    115e:   mov    %eax,-0x4(%rbp)
    1161:   mov    -0x4(%rbp),%eax
    1164:   leave
    1165:   ret
```

---

## 二、逐指令微架构拆解：栈帧、寄存器宽度与标志位精确演变

别看 `Pass1Parameter.c` 只有十几条指令，它暗藏了四个初学者最容易一笔带过、却直接决定你能否看懂复杂二进制的底层细节：**子寄存器写入清零规则、`call` 前后的 16 字节对齐、参数与局部变量的栈帧分层、`RFLAGS` 精确变化**。我们按时间轴逐阶段放大检查。

### 阶段 1：`mov edi, 0x1111` — 寄存器位宽别名与高 32 位自动清零

回顾第 3 课学过的通用寄存器子视图，`RDI`（Destination Index）按位宽拆分为四级别名：

```text
位号   63 ............................ 32 | 31 ............ 16 | 15 .... 8 | 7 .... 0
     +------------------------------------+--------------------+-----------+----------+
RDI  |             高 32 位               |       低 32 位 (EDI)                      |
     |    (写 EDI 时强制全部清零 0x0)     |     16~31 位       |     低 16 位 (DI)    |
     |                                    |                    |           | 低8位DIL |
     +------------------------------------+--------------------+-----------+----------+
```

- 因为 C 形参 `int a` 是 32 位整数，编译器生成 `mov edi, 0x1111`（而非 `mov rdi, 0x1111`）。这样既省下了 1 字节的 REX.W 前缀，又利用了 x86-64 的硬性规定：**向 32 位寄存器 `EDI` 写入任何值，硬件都会自动把 `RDI` 的 Bit 32–63 清零**！
  - 假设执行前 `RDI = 0x00005555_12345678`，执行 `mov edi, 0x1111` 后，`RDI` 必然干净地变成 `0x00000000_00001111`。
  - 相反，如果函数参数是 `short` 且编译器只执行 `mov di, 0x1111`（16 位写入），`RDI` 的高 48 位会**原样保留**残留垃圾值！
- **标志位影响**：`mov` 是纯数据传送指令，**完全不修改 `RFLAGS` 中的任何标志位**（`CF/PF/AF/ZF/SF/OF` 全部维持原状）。

### 阶段 2：`call 1129 <func>` 与 `func` 序言 — 栈帧动态生长与 16 字节对齐

假设在 GDB 实测中，`main` 完成 `sub rsp, 0x10` 后：
- `main` 的 `RBP = 0x7fffffffcf10`，`RSP = 0x7fffffffcf00`（末尾为 `0`，**精准满足 16 字节对齐**）。
- 接下来执行 `call 1129 <func>`。记住：`call` 在 CPU 内部是一条**复合原子操作**，严格等价于：
  1. `RSP = RSP - 8`（`0x7fffffffcf00` → `0x7fffffffcef8`）
  2. `QWORD PTR [RSP] = 下一条指令地址`（`0x55555555515e`，即 `main+22`）
  3. `RIP = 0x555555555129`（跳转到 `func` 第一条指令）
- 刚踏进 `func` 入口的那一瞬间，`RSP = 0x7fffffffcef8`（末尾是 `8`，即 `16k + 8`！这是所有 x86-64 函数刚被 `call` 进入时的**铁律状态**）。
- 紧接着 `func` 执行 `push rbp`（`RSP` 从 `...cef8` 减 8 变成 `...cef0`，**瞬间重新对齐回 16 字节边界**！），然后 `mov rbp, rsp`（`RBP = 0x7fffffffcef0`），最后 `sub rsp, 0x18`（`RSP = 0x7fffffffced8`）。

> **细心的同学会问：`func` 里的 `RSP = 0x7fffffffced8`（末尾是 `8`），不是 16 字节对齐啊，会不会违背 ABI？**
> 完全不会！x86-64 ABI 规定的是**执行 `call` 指令之前** `RSP` 必须是 16 字节的整数倍。`func` 是一个**叶子函数（Leaf Function）**，它内部不会再 `call` 任何其他函数（也不使用要求 16 字节对齐的 SSE 栈访存），因此 GCC 只需分配实际需要的 `0x18`（24 字节）即可，不必额外多扣 8 字节去凑 `0x20`。相反，如果 `func` 里再调用 `printf`，你会立刻看到 `sub rsp, 0x20`！

下面用精确对齐的 ASCII 栈帧演变图，把**执行 `mov DWORD PTR [rbp-0x4], eax` 之后**（`func` 返回前夕）的完整栈内存状态呈现在你眼前（高地址在上、低地址在下，栈向下增长）：

```text
  内存地址 (实测 GDB)      相对 func RBP        8 字节槽位内容                     归属区域
  ====================    =============    ==================================    ==================
  0x7fffffffcf10          [rbp + 0x20]     |     main 的旧 RBP (Saved RBP)    |  <-- main 的 RBP
  0x7fffffffcf08          [rbp + 0x18]     |   (待写入) main 局部 ret / 填充  |  } main 栈帧 (0x10 B)
  0x7fffffffcf00          [rbp + 0x10]     |        main 栈帧保留槽位         |  <-- call 前的 RSP
  --------------------+-------------------+----------------------------------+--------------------
  0x7fffffffcef8          [rbp + 0x08]     |  返回地址: 0x000055555555515e    |  <-- call 自动压栈!
  0x7fffffffcef0          [rbp + 0x00]     |  Saved RBP: 0x00007fffffffcf10   |  <-- func 的 RBP
  --------------------+-------------------+----------------------------------+--------------------
  0x7fffffffcee8          [rbp - 0x08]     | [低4B: 未用] | [高4B: i=0x3333] |  <-- [rbp-0x04] = i
  0x7fffffffcee0          [rbp - 0x10]     |         未使用的 8 字节          |  } func 栈帧 (0x18 B)
  0x7fffffffced8          [rbp - 0x18]     | [低4B: 未用] | [高4B: a=0x1111] |  <-- [rbp-0x14] = a
  ====================    =============    ==================================    <-- func 的 RSP
```

请重点观察 `[rbp-0x14]` 和 `[rbp-0x04]` 在同一张栈帧中的位置：
- **为什么 `-O0` 下明明 `EDI` 里已经有 `0x1111` 了，还要多此一举先 `mov [rbp-0x14], edi` 再立刻 `mov eax, [rbp-0x14]` 读回来？**
  - 这是未优化编译（`-O0` / `/Od`）的经典特征：**“内存为王（Memory-Backed Debugging）”**。编译器的 `-O0` 模式把形参 `a` 当成普通栈变量对待，先把它从易失性寄存器 `EDI` 溢写（Spill）到固定栈槽 `[rbp-0x14]`，确保你在 GDB 里随时执行 `print a`、`print &a`（取参数地址！）甚至 `set var a = 999` 修改它时，都有一个稳定不变的内存地址可读写。
  - 而且每条 C 语句之间在 `-O0` 下互不跨句保留寄存器值，所以上一句刚写进 `[rbp-0x14]`，下一句计算 `a + 0x2222` 时又老老实实从 `[rbp-0x14]` 重新读进 `EAX`！

### 阶段 3：`sub rsp, 0x18` 与 `add eax, 0x2222` 对 `RFLAGS` 标志位的精确影响

在 x86-64 中，凡是算术指令（`sub`、`add`）都会如实刷新标志寄存器 `RFLAGS`（在 GDB 中显示为 `eflags`），而 `mov`、`push`、`pop`、`call`、`leave`、`ret` 都**不会**修改算术状态标志位。我们对照实测值检查两次算术指令：

| 指令 | 操作数与结果 | `CF` (进/借位) | `PF` (低字节偶校验) | `AF` (低 4 位进/借位) | `ZF` (零) | `SF` (符号) | `OF` (有符号溢出) |
| :--- | :--- | :---: | :---: | :---: | :---: | :---: | :---: |
| `mov edi, 0x1111` | `EDI = 0x1111` | 不变 (`0`) | 不变 (`1`) | 不变 (`0`) | 不变 (`0`) | 不变 (`0`) | 不变 (`0`) |
| `sub rsp, 0x18` | `0x7fffffffcef0 - 0x18 = 0x7fffffffced8` | **`0`**（无 64 位借位） | **`1`**（`0xd8=11011000`，4 个 `1` 偶校验） | **`1`**（低半字节 `0x0 - 0x8` 发生借位!） | **`0`** | **`0`** | **`0`** |
| `add eax, 0x2222` | `0x00001111 + 0x00002222 = 0x00003333` | **`0`**（无 32 位进位） | **`1`**（`0x33=00110011`，4 个 `1` 偶校验） | **`0`**（低半字节 `0x1 + 0x2 = 0x3` 无进位） | **`0`** | **`0`** | **`0`** |

> [!TIP]
> **逆向视角衔接：如何一眼在反汇编中区分“形参落栈”与“普通局部变量初始化”？**
> 在未优化的二进制文件中，如果在函数序言（`push rbp; mov rbp, rsp; sub rsp, ...`）之后紧跟着出现 `mov [rbp-0x??], edi` / `esi` / `edx` / `ecx` / `r8d` / `r9d`（Linux）或 `mov [rsp+0x8], ecx` / `mov [rbp+0x10], ecx`（Windows），注意**右侧是传参寄存器，左侧是栈地址**，而且之前没有任何指令给这些寄存器赋过值——这就是铁打的**形参落栈（Parameter Homing）**！你甚至不需要看任何调用点，光数函数开头往栈上存了几个传参寄存器，就能瞬间反推出这个函数的参数个数与每个参数的位宽（`BYTE`/`WORD`/`DWORD`/`QWORD`）。

---

## 三、核心重头戏：Windows x64（MSVC）vs Linux System V AMD64 传参机制深度对比

OST2 Architecture 1001 的原视频在 **Windows + Visual Studio（MSVC x64 `/Od`）** 环境下演示 `Pass1Parameter.c`，而大量逆向分析、Pwn 与内核实验运行在 **Linux System V AMD64** 上。如果你只背了其中一种调用约定，换到另一个平台看反汇编时立刻会一头雾水！

好消息是：Linux 上的 GCC 原生支持 **`__attribute__((ms_abi))`** 函数属性，允许我们在本地 Linux 机器上**真刀真枪地编译出完全遵守 Microsoft x64 调用约定的机器码**，与 System V AMD64 逐指令面对面对照！

### 1. 实测代码：`Pass1Parameter_ms.c`（强制使用 Microsoft x64 ABI）

```c
// Pass1Parameter_ms.c — 使用 GCC ms_abi 属性在 Linux 下复现 Windows x64 调用约定
__attribute__((ms_abi, noinline))
int func_win(int a) {
    int i = a + 0x2222;
    return i;
}

int main(void) {
    int ret = func_win(0x1111);
    return ret;
}
```

编译并导出 Intel 反汇编：

```bash
gcc -O0 -fno-stack-protector -mno-red-zone -g Pass1Parameter_ms.c -o pass1_ms
objdump -d -M intel --no-show-raw-insn pass1_ms | sed -n '/<func_win>:/,/^$/p; /<main>:/,/^$/p'
```

### 2. 实测反汇编：亲眼见证 `ECX` 传参与 32 字节 Shadow Space！

```asm
0000000000001129 <func_win>:
    1129:   endbr64
    112d:   push   rbp
    112e:   mov    rbp, rsp
    1131:   sub    rsp, 0x10                ; func_win 为自己的局部变量 i 开辟 16 字节栈空间
    1135:   mov    DWORD PTR [rbp+0x10], ecx ; ★★★ 震撼细节！把第 1 参 ECX 写进了正偏移 [rbp+0x10]（调用者的 Shadow Space！）
    1138:   mov    eax, DWORD PTR [rbp+0x10] ; 从 Shadow Space 读回参数 a (0x1111)
    113b:   add    eax, 0x2222              ; EAX = 0x3333
    1140:   mov    DWORD PTR [rbp-0x4], eax  ; 写入自身局部栈槽 i ([rbp-0x4])
    1143:   mov    eax, DWORD PTR [rbp-0x4]  ; 装载返回值到 EAX
    1146:   leave
    1147:   ret

0000000000001148 <main>:
    1148:   endbr64
    114c:   push   rbp
    114d:   mov    rbp, rsp
    1150:   sub    rsp, 0x10                ; main 自己的局部栈空间（保存 ret）
    1154:   sub    rsp, 0x20                ; ★★★ 核心！为即将调用的 func_win 额外开辟 32 字节 Shadow Space！
    1158:   mov    ecx, 0x1111              ; ★★★ Windows x64 第 1 参必须走 ECX（而非 EDI！）
    115d:   call   1129 <func_win>          ; 压入返回地址并跳入 func_win
    1162:   add    rsp, 0x20                ; ★★★ Caller 负责回收 32 字节 Shadow Space！
    1166:   mov    DWORD PTR [rbp-0x4], eax  ; 接收返回值 EAX (0x3333)
    1169:   mov    eax, DWORD PTR [rbp-0x4]
    116c:   leave
    116d:   ret
```

### 3. 一图看穿：Linux 负偏移自留地 vs Windows 正偏移 Shadow Space

把刚才两份实测汇编对应的栈帧并排画出来，所有疑惑瞬间烟消云散：

```text
  【Linux System V AMD64 (GCC)】                【Windows x64 (GCC ms_abi / MSVC)】
        高地址                                          高地址
  +------------------------------+              +--------------------------------------+
  |  main 局部栈帧               |              |  main 局部栈帧                       |
  |  (无 Shadow Space!)          |              +--------------------------------------+
  |                              |              |  [rbp+0x28] Shadow Slot 3 (预留 R9)  |
  |                              |              |  [rbp+0x20] Shadow Slot 2 (预留 R8)  |
  |                              |              |  [rbp+0x18] Shadow Slot 1 (预留 RDX) |
  |                              |              |  [rbp+0x10] Shadow Slot 0 <-- ECX!   |  <-- 32B Shadow Space
  +------------------------------+              +--------------------------------------+      (归属 main 分配，
  |  [rbp+0x08] 返回地址 (RIP)   |              |  [rbp+0x08] 返回地址 (RIP)           |       授权 func 随便写!)
  |  [rbp+0x00] Saved RBP        | <-- RBP      |  [rbp+0x00] Saved RBP                | <-- RBP
  +------------------------------+              +--------------------------------------+
  |  [rbp-0x04] 局部 i = 0x3333  |              |  [rbp-0x04] 局部 i = 0x3333          |
  |  [rbp-0x10] (空闲)           |              |  [rbp-0x10] (空闲)                   |
  |  [rbp-0x14] 参数 a <-- EDI!  | <-- 写进自己 |                                      |
  +------------------------------+     的负偏移  +--------------------------------------+
        低地址 (RSP)                                    低地址 (RSP)
```

### 4. 原课 Visual Studio（MSVC x64 `/Od`）的经典特征补充说明

如果你对照 OST2 Arch1001 原视频里的 Visual Studio 反汇编窗口，还会注意到 MSVC x64 有两个与上面 GCC `ms_abi` 略有区别、但在 Windows 逆向中无处不在的标志性写法：

1. **MSVC x64 默认省略 `RBP` 帧指针，直接以 `RSP` 正向寻址**：
   - 上面 GCC `ms_abi` 因为执行了 `push rbp; mov rbp, rsp`，所以返回地址在 `[rbp+0x08]`，Shadow Space 第 1 槽在 `[rbp+0x10]`。
   - 而在原课 MSVC `/Od` 下，`func` 往往**不执行 `push rbp`**！刚进函数时栈顶 `[rsp+0x00]` 就是返回地址，紧贴着返回地址上方的 **`[rsp+0x08]`** 就是 Shadow Space 第 1 槽（被调函数竟然越过返回地址向正偏移回写参数——**预告第 26 课 Mystery Listery 2！**）。因此你在 MSVC 反汇编的第一条指令常常直接看到：
     ```asm
     ; Windows Visual Studio MSVC x64 (/Od) 典型无帧指针形态示意
     func:
         mov    DWORD PTR [rsp+0x8], ecx    ; 直接把 ECX 存进 Shadow Space 首槽（此时尚未 sub rsp！）
         sub    rsp, 0x18                   ; 开辟局部变量空间（注意：之后参数 a 的偏移随 RSP 移动变成 [rsp+0x20]！）
         mov    eax, DWORD PTR [rsp+0x20]   ; 0x08 + 0x18 = 0x20！读回刚才存的 a
         add    eax, 0x2222
         mov    DWORD PTR [rsp+0x0], eax    ; 存入局部变量 i
         mov    eax, DWORD PTR [rsp+0x0]
         add    rsp, 0x18                   ; 回收局部栈帧
         ret
     ```
2. **神秘的 `sub rsp, 0x28`（40 字节）现象（预告第 30 课 Mystery Listery 1！）**：
   - 在 MSVC 编译的 `main` 中，哪怕 `main` 没有任何局部变量、只调用一个单参数函数 `func(0x1111)`，开头也几乎总是出现 **`sub rsp, 0x28`** 而不是 `sub rsp, 0x20`！
   - 原因很简单：进入 `main` 时 `call main` 已经压入了 8 字节返回地址，导致 `RSP` 是 `16k + 8`（未对齐）；因为 MSVC 没有执行 `push rbp`（否则 `push rbp` 会再减 8 凑成对齐），所以它必须在 32 字节（`0x20`）Shadow Space 的基础上再多减 **8 字节对齐填充**，合计 `0x20 + 0x08 = 0x28`（40 字节），从而保证 `call func` 时 `RSP` 恰好落在 16 字节边界上！

### 5. 双平台核心规则速查表

| 对比维度 | Linux System V AMD64（GCC / Clang） | Windows x64 / Microsoft x64 ABI（MSVC / GCC `ms_abi`） |
| :--- | :--- | :--- |
| **第 1 个整数/指针参数寄存器** | **`RDI`**（32 位 `EDI`，16 位 `DI`，8 位 `DIL`） | **`RCX`**（32 位 `ECX`，16 位 `CX`，8 位 `CL`） |
| **全部整数传参寄存器顺序** | `RDI, RSI, RDX, RCX, R8, R9`（共 **6** 个） | `RCX, RDX, R8, R9`（共 **4** 个） |
| **返回值寄存器** | `RAX` / `EAX` / `AX` / `AL` | `RAX` / `EAX` / `AX` / `AL`（两者完全一致） |
| **Shadow Space（影子空间）** | **无**（0 字节） | **强制 32 字节（`0x20`）**，即使只传 1 个甚至 0 个参数也必须由 Caller 预留！ |
| **`-O0`/`/Od` 参数落栈位置** | 被调函数自己的负偏移栈帧（如 `[rbp-0x14]`） | 调用者的 Shadow Space 正偏移（有 `RBP` 为 `[rbp+0x10]`，无 `RBP` 为入口 `[rsp+0x08]`） |
| **叶子函数 Red Zone** | 支持 `RSP` 下方 128 字节免 `sub rsp` | **不支持**（Windows 内核中断/异步事件可能覆盖 `RSP` 下方内存） |
| **首参寄存器的易失性** | `RDI` 是 Caller-Saved（Callee 可随意修改） | `RCX` 是 Caller-Saved（Callee 可随意修改） |

> [!WARNING]
> **常见坑点与避坑指南：单参数逆向最容易踩的 3 个雷**
> 1. **误把 Windows 的 `[rbp+0x10]` 当成“第 7 个栈传参数”**：在 Linux 逆向习惯了“负偏移是局部变量、正偏移 `[rbp+0x10]` 是栈上多出来的第 7 参”的同学，第一次分析 Windows PE 程序看到 `mov [rbp+0x10], ecx` 时常常大惊失色：“怎么往栈传参数里**写**寄存器？”其实那是 Windows 独有的 **Shadow Space 归位（Homing）**——写入 `[rbp+0x10]` ~ `[rbp+0x28]` 对应的是第 1~4 个寄存器参数，真正的第 5 个栈传参数要等到 `[rbp+0x30]` 才开始！（下一课第 24 课会详细展开。）
> 2. **搞混 `RCX` 的角色**：`RCX` 在 Windows x64 下是**第 1 个参数**，但在 Linux System V AMD64 下是**第 4 个参数**！分析跨平台样本前，先看文件头格式（PE32+ vs ELF64）或函数首条参数读取指令，千万别凭直觉乱猜。
> 3. **以为调用结束后 `EDI` / `ECX` 里还保留着原实参**：无论在 Linux 还是 Windows，`RDI` 和 `RCX` 都是**易失性（Volatile / Caller-Saved）寄存器**。`call func` 返回之后，绝对不要假设 `EDI` 或 `ECX` 仍等于 `0x1111`——`func` 内部可能已经把它们挪作他用！

---

## 四、GDB 实测追踪与编译器优化变体（Red Zone 与 `-O2`）

纸上推演必须接受调试器的检验。下面我们分别在 GDB 15.0 中实测 `pass1_sysv` 与 `pass1_ms`，亲眼捕捉寄存器清零、栈帧切换、Shadow Space 写入与 `RFLAGS` 演变。

### 1. GDB 单步实测：`pass1_sysv` 完整执行快照

使用如下命令一键在 GDB 中以 Intel 语法单步跟踪 `pass1_sysv`：

```bash
gdb -q -ex "set disassembly-flavor intel" -ex "break *main+12" -ex "run" ./pass1_sysv
```

在关键指令处使用 `si`（单步汇编）、`info reg rip rsp rbp rdi rax eflags` 与 `x/6wx $rbp-0x14` 采集到的真实输出摘录如下（已按步骤整理注释）：

```text
# 步骤 A：在 main 中执行 mov edi, 0x1111 之前（此时 RSP = 0x...cf00，严格 16 字节对齐）
=> 0x555555555154 <main+12>:    mov    edi,0x1111
   0x555555555159 <main+17>:    call   0x555555555129 <func>
   0x55555555515e <main+22>:    mov    DWORD PTR [rbp-0x4],eax
rip    0x555555555154    rsp    0x7fffffffcf00    rbp    0x7fffffffcf10
rdi    0x1               rax    0x555555555148    eflags 0x206 [ PF IF ]

# 步骤 B：单步执行 mov edi, 0x1111 后 -> RDI 变为 0x1111，eflags 丝毫未动！
rip    0x555555555159    rsp    0x7fffffffcf00    rbp    0x7fffffffcf10
rdi    0x1111            rax    0x555555555148    eflags 0x206 [ PF IF ]

# 步骤 C：单步执行 call func 后，刚进入 func 第一条指令！
# 注意 RSP 从 0x...cf00 骤降 8 字节到 0x...cef8，栈顶存放返回地址 0x55555555515e！
=> 0x555555555129 <func>:       endbr64
rip    0x555555555129    rsp    0x7fffffffcef8    rbp    0x7fffffffcf10
rdi    0x1111            eflags 0x206 [ PF IF ]
(gdb) x/2gx $rsp
0x7fffffffcef8:  0x000055555555515e   0x00007fffffffcff0

# 步骤 D：执行完 push rbp; mov rbp, rsp; sub rsp, 0x18 之后
# RBP = 0x...cef0, RSP = 0x...ced8, sub rsp 触发了低半字节借位 -> eflags 新增 AF (0x216)！
=> 0x555555555135 <func+12>:    mov    DWORD PTR [rbp-0x14],edi
rip    0x555555555135    rsp    0x7fffffffced8    rbp    0x7fffffffcef0
rdi    0x1111            eflags 0x216 [ PF AF IF ]

# 步骤 E：执行完 add eax, 0x2222 并写入 [rbp-0x4] 之后，查看 func 栈帧内存！
rip    0x555555555143    rax    0x3333            eflags 0x206 [ PF IF ]
(gdb) x/6wx $rbp-0x14
0x7fffffffcedc:  0x00001111  0x00000000  0x00000000  0x00000000
0x7fffffffceec:  0x00003333  0xffffcf10
                 ^^^^^^^^^^  ^^^^^^^^^^
                 [rbp-0x04]  [rbp+0x00] Saved RBP 低 32 位
                 局部 i      (参数 a = 0x1111 正躺在首地址 0x...cedc 即 [rbp-0x14]!)

# 步骤 F：执行完 leave 与 ret 回到 main，RSP 与 RBP 完美复原，RAX 携带着 0x3333 凯旋！
=> 0x55555555515e <main+22>:    mov    DWORD PTR [rbp-0x4],eax
rip    0x55555555515e    rsp    0x7fffffffcf00    rbp    0x7fffffffcf10
rax    0x3333            eflags 0x206 [ PF IF ]
```

### 2. GDB 实测证据：`pass1_ms` 的高 32 位清零与 Shadow Space 现场

再看一眼对 `pass1_ms` 执行单步跟踪时捕获到的两个教科书级证据：

```text
# 证据 1：执行 mov ecx, 0x1111 前，RCX 的高 32 位是非零地址片段 0x00005555！
=> 0x555555555158 <main+16>:    mov    ecx,0x1111
rcx    0x555555557df8      (高 32 位为 0x00005555)

# 执行完 32 位指令 mov ecx, 0x1111 并进入 func_win 后，RCX 高 32 位被硬件彻底清零！
rcx    0x1111              (完整 64 位值为 0x0000000000001111)

# 证据 2：执行完 func_win 的 mov DWORD PTR [rbp+0x10], ecx 后，从 $rbp 起检查 6 个 QWORD：
(gdb) x/6gx $rbp
0x7fffffffd4d0:  0x00007fffffffd510  0x0000555555555162   # [rbp+0x00] Saved RBP | [rbp+0x08] RetAddr
0x7fffffffd4e0:  0x0000000000001111  0x0000000000000000   # [rbp+0x10] Shadow[0]=a | [rbp+0x18] Shadow[1]
0x7fffffffd4f0:  0x0000000000000000  0x00007ffff7fe5af0   # [rbp+0x20] Shadow[2]   | [rbp+0x28] Shadow[3](未初始化残留)
```

请注意 `0x7fffffffd4f8`（Shadow Space 的第 4 槽）里还留着一个像指针一样的栈残留值 `0x00007ffff7fe5af0`——因为 `main` 只是执行 `sub rsp, 0x20` 划出了 32 字节地盘，并不会花时间把影子空间清零！

### 3. 实战进阶：当开启默认 Red Zone 或 `-O2` 优化时，代码如何大变样？

真实世界里的 Release 发行版软件几乎不会用 `-O0 -mno-red-zone` 编译。我们用同一份 `Pass1Parameter.c`，分别测试 Linux 默认 `-O0`（启用 Red Zone）与生产级 `-O2` 优化，对比实测反汇编：

```bash
# 变体 1：不加 -mno-red-zone，允许叶子函数使用 128 字节 Red Zone
gcc -O0 -fno-stack-protector -g Pass1Parameter.c -o pass1_rz
# 变体 2：开启 -O2 生产级优化
gcc -O2 -fno-stack-protector Pass1Parameter.c -o pass1_O2
```

两份实测反汇编对比如下：

```asm
; === 变体 1：GCC -O0 默认开启 Red Zone（观察 func 的变化）===
0000000000001129 <func>:
    1129:   endbr64
    112d:   push   rbp
    112e:   mov    rbp, rsp
    ; ★ 注意：sub rsp, 0x18 彻底消失了！因为 [rbp-0x14] 落在 RSP 下方 128 字节红区内，直接读写合法！
    1131:   mov    DWORD PTR [rbp-0x14], edi
    1134:   mov    eax, DWORD PTR [rbp-0x14]
    1137:   add    eax, 0x2222
    113c:   mov    DWORD PTR [rbp-0x4], eax
    113f:   mov    eax, DWORD PTR [rbp-0x4]
    1142:   pop    rbp                      ; 没减过 RSP，所以无需 leave，直接 pop rbp！
    1143:   ret

; === 变体 2：GCC -O2 生产级优化（逆向实战中最常见的真实形态！）===
0000000000001040 <main>:
    1040:   endbr64
    1044:   mov    edi, 0x1111              ; 依然遵守 System V ABI，第 1 参装入 EDI
    1049:   jmp    1140 <func>              ; ★ 尾调用优化 (TCO)：不是 call 而是 jmp！func 的 ret 直接回启动代码！

0000000000001140 <func>:
    1140:   endbr64
    1144:   lea    eax, [rdi+0x2222]        ; ★ 经典神技：用 LEA 在一条指令里完成 EAX = RDI + 0x2222 且不碰 RFLAGS！
    114a:   ret                             ; 零栈帧、零落栈、零局部变量，总共 2 条有效指令！
```

> [!TIP]
> **逆向视角衔接：在 IDA Pro / Ghidra 中识别 `-O2` 优化函数的调用约定与尾调用**
> 1. 看到 `lea eax, [rdi+0x2222]` 时，千万别被中括号 `[...]` 骗以为它在解引用指针读内存！`lea`（Load Effective Address）只做地址算术不访存，编译器最喜欢用它把 `mov eax, edi; add eax, 0x2222` 压缩成一条指令，同时顺便避开修改 `RFLAGS`。
> 2. 看到函数末尾不是 `call target; ret` 而是直接 `jmp target` 时，立刻联想到 **尾调用优化（Tail-Call Optimization）**。此时 `jmp` 之前给 `EDI`/`ECX` 赋的值就是传给 `target` 的参数，IDA/Ghidra 的反编译器通常会将其正确还原为 `return target(0x1111);`；如果反编译器因缺少符号而误判参数个数，可以在目标函数上按 `Y`（IDA）或 `Edit Function Signature`（Ghidra）手动修正函数原型，整个调用链的伪代码会瞬间变得无比清爽。

---

## 课后动手小练习

### 练习 1：侦探实战——仅凭 9 行反汇编识别平台 ABI 并还原 C 源码

你在分析一份去除了全部符号（Stripped）的 x86-64 未知二进制时，提取出两个相邻函数的 Intel 汇编如下：

```asm
sub_401100:
    mov    DWORD PTR [rsp+0x8], ecx
    sub    rsp, 0x18
    mov    eax, DWORD PTR [rsp+0x20]
    add    eax, eax
    mov    DWORD PTR [rsp+0x0], eax
    mov    eax, DWORD PTR [rsp+0x0]
    add    rsp, 0x18
    ret

sub_401130:
    sub    rsp, 0x28
    mov    ecx, 0x2a
    call   sub_401100
    add    rsp, 0x28
    ret
```

请回答：
1. 这份二进制文件最可能来自哪个操作系统与编译器（Linux GCC 还是 Windows MSVC）？请列出至少 **3 条铁证**。
2. 为什么 `sub_401100` 开头往 `[rsp+0x8]` 写入 `ecx`，而在 `sub rsp, 0x18` 之后却从 `[rsp+0x20]` 读回它？
3. 还原出这两个函数等价的 C 语言源码，并算出 `sub_401130` 最终在 `EAX` 中的返回值（十进制与十六进制）。

<details><summary>点击查看参考答案与解析</summary>

1. **平台与编译器判定**：最可能来自 **Windows x64 + MSVC（`/Od` 未优化模式）**。铁证如下：
   - **铁证 1（首参寄存器）**：调用点 `sub_401130` 用 `mov ecx, 0x2a` 传递第 1 个参数（而非 Linux 的 `edi`）。
   - **铁证 2（Shadow Space 与 `0x28` 对齐）**：`sub_401130` 在 `call` 之前执行 `sub rsp, 0x28`（32 字节 Shadow Space + 8 字节对齐填充），返回后 `add rsp, 0x28` 回收。
   - **铁证 3（无 `RBP` 帧指针且正偏移落栈）**：`sub_401100` 未使用 `push rbp`，直接将第 1 参 `ecx` 备份到调用者 Shadow Space 首槽 `[rsp+0x8]`。

2. **偏移从 `+0x8` 变成 `+0x20` 的数学原理**：
   - 刚进入 `sub_401100` 时，设当前栈顶为 $S_0$，则 `[rsp+0x8]` 指向物理地址 $S_0 + \text{0x08}$。
   - 执行 `sub rsp, 0x18` 后，新的栈顶指针变成 $S_1 = S_0 - \text{0x18}$。
   - 此时若要访问原来的同一个物理地址 $S_0 + \text{0x08}$，相对新栈顶 $S_1$ 的偏移就是：
     $$(S_0 + \text{0x08}) - (S_0 - \text{0x18}) = \text{0x08} + \text{0x18} = \mathbf{+\text{0x20}}$$
   - 所以 `[rsp+0x20]` 与入口处的 `[rsp+0x8]` 指向的是**完全同一块 4 字节内存**！

3. **等价 C 语言还原与返回值**：
   ```c
   int sub_401100(int a) {
       int x = a + a;   // add eax, eax 等价于 a * 2
       return x;
   }

   int sub_401130(void) {
       return sub_401100(42); // 0x2a = 42
   }
   ```
   - 返回值：`0x2a + 0x2a = 0x54`（十进制 **`84`**），存放在 `EAX`（`RAX = 0x0000000000000054`）。

</details>

---

### 练习 2：寄存器清零、栈指针与 `RFLAGS` 全链路推演

假设在 Linux System V AMD64 环境下，当前各寄存器初始状态如下：
- `RIP = 0x401150`（指向 `mov edi, 0xfffffff0`，该指令占 5 字节；下一条 `call 0x401120` 占 5 字节，位于 `0x401155`）
- `RSP = 0x7fffffffe000`
- `RDI = 0xdeadbeef_12345678`
- `RAX = 0x11223344_55667788`

紧接着连续执行以下 4 条指令：
```asm
; 在 main 中：
0x401150:  mov  edi, 0xfffffff0     ; (5 字节)
0x401155:  call 0x401120            ; (5 字节)
; 跳入 0x401120 后：
0x401120:  mov  eax, edi
0x401122:  add  eax, 0x10
```

请逐项写出执行完这 4 条指令之后：
1. `RDI` 和 `RAX` 各自的完整 64 位十六进制值。
2. `RSP` 的值，以及栈顶 `[RSP]` 中存放的 8 字节内容。
3. 执行最后一条 `add eax, 0x10` 后，四大标志位 **`CF`、`ZF`、`SF`、`OF`** 分别为多少？

<details><summary>点击查看参考答案与解析</summary>

1. **`RDI` 与 `RAX` 的完整 64 位值**：
   - 执行 `mov edi, 0xfffffff0`：向 32 位 `EDI` 写入会自动清零 `RDI` 高 32 位，因此 `RDI` = **`0x00000000_fffffff0`**（原本的 `0xdeadbeef` 被彻底清除！）。
   - 执行 `mov eax, edi`：同样自动清零 `RAX` 高 32 位，`RAX` 变为 `0x00000000_fffffff0`。
   - 执行 `add eax, 0x10`：32 位计算 `0xfffffff0 + 0x00000010 = 0x1_00000000`，32 位结果截断为 `0x00000000` 并清零高 32 位，因此最终 `RAX` = **`0x00000000_00000000`**。

2. **`RSP` 与栈顶 `[RSP]` 内容**：
   - `call 0x401120` 位于 `0x401155`，长度为 5 字节，故下一条待返回指令地址为 `0x401155 + 5 = 0x40115a`。
   - `call` 使 `RSP = 0x7fffffffe000 - 8 =` **`0x7fffffffdff8`**，并将返回地址 **`0x000000000040115a`** 写入 `[0x7fffffffdff8]`。
   - 后续两条 `mov`/`add` 不修改栈，故最终状态不变。

3. **执行 `add eax, 0x10` 后的四大标志位**：
   - **`CF = 1`**：按 32 位无符号加法，`4294967280 + 16 = 4294967296 = 2^32`，产生最高位无符号进位！
   - **`ZF = 1`**：32 位结果 `EAX == 0x00000000`，零标志置 `1`。
   - **`SF = 0`**：结果 `0x00000000` 的最高位（Bit 31）为 `0`。
   - **`OF = 0`**：按 32 位有符号数解释，`0xfffffff0` 是 `-16`，`0x10` 是 `+16`，`-16 + (+16) = 0`，一负一正相加**绝不会**发生有符号溢出！

</details>

---

### 练习 3：动手跨 ABI 移植——把单参数调用改写为合规范的 Windows x64 汇编

下面是一段完整的 Linux System V AMD64 汇编片段（`caller` 调用接受 1 个 64 位指针参数的函数 `read_val`）：

```asm
; Linux System V AMD64 版本
read_val:
    push   rbp
    mov    rbp, rsp
    mov    QWORD PTR [rbp-0x8], rdi
    mov    rax, QWORD PTR [rbp-0x8]
    mov    eax, DWORD PTR [rax]
    pop    rbp
    ret

caller:
    push   rbp
    mov    rbp, rsp
    sub    rsp, 0x10
    mov    DWORD PTR [rbp-0x4], 0x1337
    lea    rdi, [rbp-0x4]
    call   read_val
    leave
    ret
```

请将 `read_val` 与 `caller` 改写为**符合 Windows x64（Microsoft x64 ABI，保留 `RBP` 帧指针风格）**的 Intel 语法汇编，要求：
1. 使用正确的第 1 参寄存器；
2. `caller` 正确分配并回收 Shadow Space 且满足 `call` 前 16 字节栈对齐；
3. `read_val` 将参数归位到调用者提供的 Shadow Space 中并从中读取。

<details><summary>点击查看参考答案与解析</summary>

要点检查：
- 第 1 参从 `RDI` 改为 **`RCX`**；
- `caller` 已有 `push rbp`（使 `RSP` 对齐 16 字节）+ `sub rsp, 0x10`（仍对齐 16 字节），在此基础上再 `sub rsp, 0x20` 开辟 32 字节 Shadow Space（或合并为 `sub rsp, 0x30`），仍严格满足 16 字节对齐！
- `read_val` 进入后执行 `push rbp; mov rbp, rsp`，此时 `[rbp+0x00]` 为 Saved RBP、`[rbp+0x08]` 为返回地址、**`[rbp+0x10]`** 即为 Shadow Space 第 1 槽（8 字节宽，足够存放 64 位指针 `RCX`）。

完整改写后的 Windows x64 Intel 汇编：

```asm
; Windows x64 ABI 版本（保留 RBP 帧指针风格）
read_val:
    push   rbp
    mov    rbp, rsp
    mov    QWORD PTR [rbp+0x10], rcx    ; 将第 1 参指针 RCX 备份到 Caller 的 Shadow Space 首槽
    mov    rax, QWORD PTR [rbp+0x10]    ; 从 Shadow Space 读回指针地址
    mov    eax, DWORD PTR [rax]         ; 解引用读取 32 位 int (0x1337) 放入返回值 EAX
    pop    rbp
    ret

caller:
    push   rbp
    mov    rbp, rsp
    sub    rsp, 0x10                    ; 为局部 int 预留 16 字节（RSP 保持 16 字节对齐）
    mov    DWORD PTR [rbp-0x4], 0x1337  ; 初始化局部变量
    sub    rsp, 0x20                    ; 为 read_val 预留 32 字节 Shadow Space（仍为 16 字节对齐）
    lea    rcx, [rbp-0x4]               ; 第 1 参指针装入 RCX（而非 RDI）
    call   read_val
    add    rsp, 0x20                    ; Caller 回收 Shadow Space
    leave                               ; 回收局部 0x10 字节并恢复旧 RBP（若前面合并为 sub rsp, 0x30，leave 可一并回收）
    ret
```

</details>

<!-- NEXT_STEP_NAV_START -->
---

> ⬅️ 上一课：[函数参数传递入门与双平台 ABI 预演](./22-function-parameters-pass1parameter-c-intro-architecture-10.md) ｜ 📖 [本课目录](./README.md) ｜ ➡️ 下一课：[多参数溢出导入与双 ABI 栈传参预测](./24-function-parameters-toomanyparameters-c-intro-architecture.md)
