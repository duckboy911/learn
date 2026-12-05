# 第 22 课：函数参数传递入门与双平台 ABI 预演（Function Parameters: Pass1Parameter.c Intro）

> 📍 **当前位置**：[首页](../../README.md) › [🧭 通关向导](../../LEARNING-PATH.md) › [阶段 2](../README.md) › [2.1 x86-64 汇编主课（OST2 Arch1001）](./README.md) › 第 22 / 69 课

> | 项目 | 内容 |
> | :--- | :--- |
> | **所属阶段** | [阶段 2：汇编入门（x86-64 主线 & ARM 选修）](../README.md) |
> | **所属课程** | [2.1 x86-64 汇编主课 — OST2 Architecture 1001](./README.md)（第 22 / 69 课） |
> | **原视频 / 课程直达** | [YouTube 第 22 课原视频](https://www.youtube.com/watch?v=I5vp9Y1MzNY&list=PLUFkSN0XLZ-m9B0DhHjkXd8foIMuZO1Gd&index=22) ｜ [OST2 官网课程主页（免费无广告+测验）](https://ost2.fyi/Arch1001) |
> | **时长 / 章节范围** | `0:23`（Function Parameters 函数参数模块开篇 — `Pass1Parameter.c` 导学篇） |
> | **前置知识** | 第 3–4 课（x86-64 通用寄存器与寄存器约定）、第 6–8 课（栈机制与 `push/pop/call/ret/mov/add`）、第 11–21 课（局部变量与栈帧布局） |
> | **资料溯源与严谨度** | 基于本集原视频元数据与对应核心逆向技术原理编写，原样本逐帧细节与偏移请对照原视频；本集原视频为 23 秒模块导学片段，本文围绕 OST2 Arch1001 `Pass1Parameter.c` 等价教学范式展开完整自学精讲，所有 Linux System V AMD64 与 Windows x64（`ms_abi`）双平台汇编与 GDB 单步快照均在 Ubuntu 24.04 `GCC 13.3.0` + `GDB 15.0` 下真实编译验证。 |

---

## 本节学习目标

欢迎正式进入 OST2 Architecture 1001 的全新核心模块——**Function Parameters（函数参数传递，第 22–32 课）**！完成本课导学与双 ABI 实操后，你应当能够做到：

1. **建立“寄存器优先传参”的 x86-64 架构直觉**：理解为什么 64 位架构放弃了 32 位 x86 默认“全靠 `push` 压栈传参”的旧习惯，改用通用寄存器直接运送前几个参数，并能描述数据跨越 `call`/`ret` 边界的完整生命周期。
2. **精准区分两大主流 64 位调用约定下的单参数传递**：脱口而出 **Windows x64**（第 1 参走 **`RCX/ECX`** + 调用者必须预留 **32 字节 Shadow Space** + 调试模式常“回家”存入 `[rbp+0x10]`）与 **Linux System V AMD64**（第 1 参走 **`RDI/EDI`** + 无 Shadow Space + 128 字节 Red Zone + 存入本地 `[rbp-0x??]`）的每一处差异。
3. **掌握不同参数位宽在寄存器中的表现规则**：说清楚传入 `char`、`short`、`int`、`long long`（或指针）时对应的 8/16/32/64 位子寄存器别名（`DIL/DI/EDI/RDI` 与 `CL/CX/ECX/RCX`），以及 32 位写入如何自动清零高 32 位。
4. **亲手完成双 ABI 编译、Intel/AT&T 语法对照与 GDB 跨调用边界追踪**：能够在同一台 Linux 机器上通过 `sysv_abi` 与 `ms_abi` 编译并观察真实栈帧、返回地址、`RFLAGS` 状态变化，带着明确的问题清单进入第 23 课（`Pass1Parameter.c Explanation`）。

---

## 核心英文术语对照表

| 英文术语 | 中文含义 | 本课核心理解 |
| :--- | :--- | :--- |
| **Function Parameter / Argument** | 形参 / 实参 | 函数定义中声明的输入变量为形参（Parameter），调用点实际传入的值为实参（Argument） |
| **Caller / Callee** | 调用者 / 被调用者 | 发起 `call` 指令的主调函数（如 `main`）为 Caller，被跳转执行的目标函数（如 `func`）为 Callee |
| **Calling Convention** | 调用约定 | 约束 Caller 与 Callee 之间参数位置、返回值位置、栈平衡责任与寄存器保护规则的二进制协议 |
| **Microsoft x64 ABI** | Windows 64 位调用约定 | OST2 原课 Visual Studio 使用的规范：前 4 整数参走 **`RCX, RDX, R8, R9`**，且强制预留 **32 字节 Shadow Space** |
| **System V AMD64 ABI** | Linux / macOS 64 位调用约定 | GCC/Clang 在 Linux 下默认规范：前 6 整数参走 **`RDI, RSI, RDX, RCX, R8, R9`**，无 Shadow Space，有 128 字节 Red Zone |
| **Shadow Space (Home Space)** | 影子空间（回家预留区） | Windows x64 要求调用者在 `call` 前于栈顶额外留出的 `0x20`（32 字节）空间，即使只传 1 个参数也不可省略 |
| **Parameter Homing / Spilling** | 参数落栈 / 溢出转存 | 未优化（`-O0`/`/Od`）代码把寄存器参数写回栈内存槽位，便于调试器查看且腾出寄存器做后续运算 |
| **Red Zone** | 红区 | System V AMD64 专属的 `RSP` 下方 128 字节免分配安全区，叶子函数可省略 `sub rsp` 直接读写负偏移 |
| **Return Address** | 返回地址 | `call` 指令隐式压入栈顶的下一条指令地址（8 字节），供被调函数执行 `ret` 时弹回 `RIP` |
| **Volatile (Caller-Saved) Register** | 易失（调用者保存）寄存器 | `RDI`（Linux）与 `RCX`（Windows）均属于易失寄存器，被调函数可自由修改而无需复原 |
| **16-Byte Stack Alignment** | 16 字节栈对齐 | 两大 64 位 ABI 共同硬性要求：执行 `call` 指令**之前** `RSP` 必须是 16 的倍数；进入被调函数瞬间 `RSP % 16 == 8` |
| **Leaf Function** | 叶子函数 | 函数体内不再调用任何其他函数的终端函数（如本课的 `func`），编译器常对其栈对齐或 Red Zone 做简化 |

---

## 一、开启新模块：从“孤立栈帧”迈向“跨函数协作”

在刚刚结束的 **Local Variables（第 11–21 课）** 模块里，我们拆解了单变量、局部数组与局部结构体，但所有函数几乎都像一座座“孤岛”——要么不接收任何参数，要么只靠 `RAX` 返回一个结果。真实软件的世界绝不可能由无参函数组成：`memcpy(dst, src, n)`、`printf(fmt, val)`、`CreateFileW(...)` 每一行都在跨函数传递数据！

从本课（第 22 课）开始，我们正式踏入 **Function Parameters（函数参数传递）** 模块，课程编排层层递进：
- **第 22–23 课（`Pass1Parameter.c`）**：最简场景——传递 **1 个整数参数**，摸清“寄存器传参 + 返回值 + 栈帧协作”的最小闭环；
- **第 24–25 课（`TooManyParameters.c`）**：当参数个数超过寄存器配额（Windows > 4 个、Linux > 6 个）时，多出来的参数如何溢出到栈上？
- **第 26–30 课（Calling Conventions & 32-bit 对比）**：系统总结 64 位与 32 位经典调用约定（`cdecl`/`stdcall`/`fastcall`）的演进脉络。

### 1. 为什么 x86-64 改用“寄存器传参”而不是继续全部压栈？

如果你曾看过老式 32 位 x86 汇编，一定记得调用函数前有一排 `push arg2; push arg1; call func`。到了 x86-64 时代，两大主流操作系统（Windows 与 Linux/macOS）不约而同地转向了**“优先用寄存器传参”**，核心原因有两点：
1. **硬件红利**：x86-64 把通用寄存器数量直接翻倍（从 8 个扩充到 16 个，新增 `R8`–`R15`），终于有充裕的寄存器专门用来运送参数；
2. **性能鸿沟**：访问 CPU 内部寄存器只需不到 **1 个时钟周期**，而往内存栈里 `push` 再在被调函数里读出来，即使命中 L1 Cache 也需要 **3–5 个时钟周期**。既然绝大多数 C/C++ 函数的参数都不超过 4 个，直接放进寄存器就能砍掉海量无谓的栈访存！

### 2. `Pass1Parameter.c` 经典教学范式与数据流全景

与第 11/17/19 课的 Intro 导学模式一致，原视频通过一个极简的 C 程序 `Pass1Parameter.c` 把一切无关干扰剥离干净，只留下“主调函数向被调函数传入 **1 个 `int` 参数**、被调函数结合局部变量计算后返回结果”这一最纯净的骨架：

```c
// Pass1Parameter.c — OST2 Arch1001 单参数函数调用等价教学实验代码
int func(int a) {          // Callee（被调用者）：接收 1 个 32 位整型参数 a
    int i = 0x1337;        // 局部变量 i，使用高辨识度十六进制魔数 0x1337 (4919)
    return a + i;          // 将传入参数与局部变量相加，结果放入 EAX 返回
}

int main(void) {           // Caller（调用者）
    return func(0x1111);   // 传入实参 0x1111 (4369)，期望返回 0x1111 + 0x1337 = 0x2448 (9288)
}
```

数据跨越 `main` 与 `func` 边界的完整接力过程，可以用下面的 Mermaid 流程图一目了然地串起来：

```mermaid
flowchart LR
    A["Caller(main): 准备第 1 参 0x1111"] --> B["装入约定寄存器 (Linux:EDI / Win64:ECX)"]
    B --> C["执行 call func: 压入 8B 返回地址并跳转"]
    C --> D["Callee(func): 建立栈帧并将参数落栈备份"]
    D --> E["执行加法: a(0x1111) + i(0x1337) = 0x2448"]
    E --> F["将结果 0x2448 放入 EAX/RAX 并 leave 释放栈帧"]
    F --> G["执行 ret: 弹出返回地址回到 main 接收 EAX"]
```

---

## 二、核心对决：Windows x64 vs Linux System V AMD64 单参数规则

这是整个 OST2 Architecture 1001 课程中最容易让自学党“看视频和自己动手对不上号”的分岔路口：**OST2 原视频主要在 Windows Visual Studio（Microsoft x64 ABI）下演示，而许多安全学习者在 Linux（System V AMD64 ABI）下用 GCC/GDB 复现。**

现在就把两套规则一次性摊开对比，以后无论面对 PE（`.exe`/`.dll`）还是 ELF 可执行文件，你都能瞬间切换频道！

### 1. 双平台单参数调用约定核心对照表

| 对比维度 | Windows x64（Microsoft x64 ABI — 原课环境） | Linux / macOS（System V AMD64 ABI — 本机环境） |
| :--- | :--- | :--- |
| **第 1 个整数/指针参数** | **`RCX`**（32 位用 **`ECX`**，16 位 `CX`，8 位 `CL`） | **`RDI`**（32 位用 **`EDI`**，16 位 `DI`，8 位 `DIL`） |
| **完整寄存器传参顺序** | 前 4 参：`RCX`, `RDX`, `R8`, `R9` | 前 6 参：`RDI`, `RSI`, `RDX`, `RCX`, `R8`, `R9` |
| **调用者 Shadow Space** | **强制要求**：`call` 前必须在栈上预留 **32 字节（`0x20`）** | **无 Shadow Space**（调用前无需额外 `sub rsp, 0x20`） |
| **被调方未优化参数落栈位置** | 直接“回家”写入调用者 Shadow Space：**`[rbp+0x10]`**（或 `[rsp+0x08]`） | 写入被调方自己栈帧的负偏移局部槽位：如 **`[rbp-0x14]`** |
| **Red Zone（红区）支持** | **无 Red Zone**，只要有局部变量必须 `sub rsp` | **有 128 字节 Red Zone**，叶子函数可省略 `sub rsp` |
| **整数返回值寄存器** | **`RAX` / `EAX`**（两者完全一致！） | **`RAX` / `EAX`**（两者完全一致！） |
| **第 1 参寄存器保护属性** | `RCX` 为 **Volatile（易失）**，被调方随便改 | `RDI` 为 **Volatile（易失）**，被调方随便改（但在 Win64 里 `RDI` 却是**非易失**！） |

### 2. 参数位宽与子寄存器映射：传入不同 C 类型时寄存器里装了什么？

哪怕同样是“第 1 个参数”，C 源码写的是 `char`、`short`、`int` 还是 `long long`/`int *`，汇编中使用的寄存器别名与高位处理也大有讲究：

| C 形参类型 | 字节宽度 | System V 第 1 参 | Windows x64 第 1 参 | 调用点典型指令示例（Intel 语法） | 寄存器高位状态说明 |
| :--- | :---: | :---: | :---: | :--- | :--- |
| `char` / `uint8_t` | 1 B | `DIL` | `CL` | `mov edi, 0xffffffff` 或 `mov dil, 0x41` | 编译器常直接写 32 位 `EDI/ECX`，避免部分寄存器依赖 |
| `short` / `uint16_t` | 2 B | `DI` | `CX` | `mov edi, 0x100d` / `movzx edi, ax` | 同上，写 32 位 `EDI/ECX` 自动将高 32 位清零 |
| **`int` / `uint32_t`** | **4 B** | **`EDI`** | **`ECX`** | **`mov edi, 0x1111`** / **`mov ecx, 0x1111`** | **硬件强制规则：写 32 位自动把 `RDI`/`RCX` 高 32 位清零！** |
| `long long` / 指针 | 8 B | **`RDI`** | **`RCX`** | `movabs rax, imm64; mov rdi, rax` 或 `lea rdi, [...]` | 写入完整 64 位地址或大整数 |

> 特别注意：以本课 `mov edi, 0x1111` 为例，即便调用前 `RDI` 里装着垃圾值 `0xdeadbeef_cafebabe`，执行完 `mov edi, 0x1111` 后，整个 64 位寄存器 `RDI` 会被硬件干净地置为 **`0x00000000_00001111`**！但如果你写的是 `mov di, 0x1111`（16 位），高 48 位垃圾会原样残留。

### 3. 双 ABI 跨函数栈帧 ASCII 并排图解（进入 `func` 完成序言并落栈参数后）

这张对照图是整节课的“灵魂地图”！请逐行对比左边（Linux System V）与右边（Windows x64），看透**为什么同样是保存参数 `a = 0x1111`，Linux 往 `RBP` 下方（负偏移）写，而 Windows 却往 `RBP` 上方（正偏移 `+0x10`）写**：

```text
  【Linux System V AMD64: func_sysv】                【Windows x64 (ms_abi): func_win64】
  传参寄存器: EDI = 0x00001111                       传参寄存器: ECX = 0x00001111
  高地址 (High Address)                              高地址 (High Address)
  +-----------------------------------------+        +-----------------------------------------+
  |  Caller (call_sysv) 栈帧                |        |  Caller (call_win64) 栈帧主体           |
  +=========================================+        +-----------------------------------------+
  |                                         |        | [rbp+0x28] Shadow Space 槽 3 (供 R9, 8B)|
  |  (System V 无 Shadow Space!)            |        | [rbp+0x20] Shadow Space 槽 2 (供 R8, 8B)|
  |                                         |        | [rbp+0x18] Shadow Space 槽 1 (供 RDX,8B)|
  |                                         |        | [rbp+0x10] ★ Shadow Space 槽 0 (供 RCX) |
  |                                         |        |            已写入参数 a = 0x00001111！  |
  +-----------------------------------------+        +=========================================+
  | [rbp+0x08] 返回地址 (Saved RIP, 8B)     |        | [rbp+0x08] 返回地址 (Saved RIP, 8B)     |
  +-----------------------------------------+        +-----------------------------------------+
  | [rbp+0x00] 旧帧指针 (Saved RBP, 8B)     | <--RBP | [rbp+0x00] 旧帧指针 (Saved RBP, 8B)     | <--RBP
  +=========================================+        +=========================================+
  | [rbp-0x04] 局部变量 i = 0x00001337 (4B) |        | [rbp-0x04] 局部变量 i = 0x00001337 (4B) |
  +-----------------------------------------+        +-----------------------------------------+
  | [rbp-0x10] 未使用局部空闲空间 (12B)     |        | [rbp-0x10] 局部对齐空余空间 (12B)       | <--RSP
  +-----------------------------------------+        +=========================================+
  | [rbp-0x14] ★ 参数 a = 0x00001111 (4B)   |        (总计 sub rsp, 0x10；参数留在调用者帧里！)
  +-----------------------------------------+        低地址 (Low Address)
  | [rbp-0x18] 对齐余量 (4B)                | <--RSP
  +=========================================+
  (总计 sub rsp, 0x18；参数存于自己帧内！)
  低地址 (Low Address)
```

> [!TIP]
> **逆向视角衔接：2 秒盲测二进制目标平台的“指纹法则”**
> 拿到一段没有任何文件头信息的裸机壳代码（Shellcode）或固件片段，怎么在 2 秒内判断它是为 **Windows x64** 还是 **Linux x86-64** 编写的？
> - 看到 `call` 之前频繁出现 **`sub rsp, 0x20`** 配 **`mov ecx, ...`** / **`lea rcx, [...]`**，被调函数开头把 `rcx` 往 **`[rbp+0x10]`** 或 `[rsp+0x08]` 存 → **100% 是 Windows x64**！
> - 看到 `call` 之前直接 **`mov edi, ...`** / **`lea rdi, [...]`** 而没有任何 32 字节预留，被调函数把 `edi` 存入 **`[rbp-0x??]`** → **100% 是 System V AMD64（Linux / macOS / BSD）**！

---

## 三、动手实测：同机编译双 ABI 反汇编对照（Intel / AT&T 与 `-O0` / `-O2`）

纸上得来终觉浅。神奇的是，Linux 上的 GCC 原生支持函数属性 `__attribute__((sysv_abi))` 与 `__attribute__((ms_abi))`——这意味着你**不需要切换操作系统**，在 Ubuntu Linux 终端里就能一口气编译出**货真价实的 Linux 与 Windows x64 两套机器码**同屏对照！

### 1. 完整可复现实验代码（保存至 `/tmp/pass1_abi.c`）

```c
// pass1_abi.c — 同台实测 Linux System V AMD64 与 Windows x64 (ms_abi) 单参数调用
#include <stdint.h>

// 强制使用 Linux System V AMD64 调用约定（第 1 参 EDI/RDI）
__attribute__((noinline, sysv_abi))
int func_sysv(int a) {
    int i = 0x1337;
    return a + i;
}

// 强制使用 Windows x64 调用约定（第 1 参 ECX/RCX + 32 字节 Shadow Space）
__attribute__((noinline, ms_abi))
int func_win64(int a) {
    int i = 0x1337;
    return a + i;
}

__attribute__((noinline))
int call_sysv(void) {
    return func_sysv(0x1111);
}

__attribute__((noinline))
int call_win64(void) {
    return func_win64(0x1111);
}

int main(void) {
    return call_sysv() + call_win64();
}
```

编译与 Intel 语法反汇编命令：

```bash
gcc -O0 -fno-stack-protector -mno-red-zone -g /tmp/pass1_abi.c -o /tmp/pass1_abi
objdump -d -M intel --no-show-raw-insn /tmp/pass1_abi | sed -n '/<func_sysv>:/,/^$/p; /<call_sysv>:/,/^$/p'
objdump -d -M intel --no-show-raw-insn /tmp/pass1_abi | sed -n '/<func_win64>:/,/^$/p; /<call_win64>:/,/^$/p'
```

### 2. 实测 Intel 语法反汇编逐行注释：System V AMD64 组

```asm
0000000000001169 <call_sysv>:
    1169:   endbr64
    116d:   push   rbp                       ; 保存旧 RBP，此时 RSP % 16 == 0（已满足 16 字节对齐！）
    116e:   mov    rbp, rsp                  ; 建立栈帧（无 Shadow Space，无需 sub rsp！）
    1171:   mov    edi, 0x1111               ; ★ System V 第 1 参放入 EDI（硬件自动将 RDI 高 32 位清零！）
    1176:   call   1129 <func_sysv>          ; 将返回地址 0x117b 压栈（RSP -= 8），跳转至 func_sysv
    117b:   pop    rbp                       ; 收到返回值 EAX = 0x2448，直接恢复旧 RBP
    117c:   ret                              ; 将 EAX = 0x2448 原样返给 main

0000000000001129 <func_sysv>:
    1129:   endbr64
    112d:   push   rbp                       ; 保存 call_sysv 的 RBP（RSP 再减 8，回到 16 字节对齐）
    112e:   mov    rbp, rsp                  ; 建立 func_sysv 自己的栈帧基准
    1131:   sub    rsp, 0x18                 ; 叶子函数分配 24 字节局部空间（无嵌套 call，免强求 16B 对齐）
    1135:   mov    DWORD PTR [rbp-0x14], edi ; ★ 参数落栈（Spill）：将第 1 参 EDI 备份到本帧 [rbp-0x14]
    1138:   mov    DWORD PTR [rbp-0x4], 0x1337 ; 初始化局部变量 i = 0x1337
    113f:   mov    edx, DWORD PTR [rbp-0x14] ; 重新加载参数 a (0x1111) 到 EDX
    1142:   mov    eax, DWORD PTR [rbp-0x4]  ; 加载局部变量 i (0x1337) 到 EAX
    1145:   add    eax, edx                  ; EAX = 0x1337 + 0x1111 = 0x2448（更新 RFLAGS = 0x206）
    1147:   leave                            ; 等价于 mov rsp, rbp; pop rbp（回收 0x18 字节并恢复 RBP）
    1148:   ret                              ; 弹出 0x117b 到 RIP，携 EAX = 0x2448 返回 call_sysv
```

### 3. 实测 Intel 语法反汇编逐行注释：Windows x64 (`ms_abi`) 组

```asm
000000000000117d <call_win64>:
    117d:   endbr64
    1181:   push   rbp                       ; 保存旧 RBP，RSP % 16 == 0
    1182:   mov    rbp, rsp
    1185:   sub    rsp, 0x20                 ; ★ Windows x64 铁律：调用前必须预留 32 字节 Shadow Space！
    1189:   mov    ecx, 0x1111               ; ★ Windows x64 第 1 参放入 ECX（硬件自动将 RCX 高 32 位清零！）
    118e:   call   1149 <func_win64>         ; 压入返回地址 0x1193，跳入 func_win64
    1193:   add    rsp, 0x20                 ; ★ 调用者亲自回收刚刚预留的 32 字节 Shadow Space！
    1197:   leave
    1198:   ret

0000000000001149 <func_win64>:
    1149:   endbr64
    114d:   push   rbp
    114e:   mov    rbp, rsp
    1151:   sub    rsp, 0x10                 ; 仅为局部变量 i 分配 16 字节（比 System V 少占 8 字节！）
    1155:   mov    DWORD PTR [rbp+0x10], ecx ; ★ 参数“回家”（Home）：直接写入调用者的 Shadow Space [rbp+0x10]！
    1158:   mov    DWORD PTR [rbp-0x4], 0x1337 ; 初始化局部变量 i = 0x1337
    115f:   mov    edx, DWORD PTR [rbp+0x10] ; 从 [rbp+0x10] 读回参数 a (0x1111)
    1162:   mov    eax, DWORD PTR [rbp-0x4]  ; 读入局部变量 i (0x1337)
    1165:   add    eax, edx                  ; EAX = 0x1337 + 0x1111 = 0x2448（RFLAGS = 0x206）
    1167:   leave
    1168:   ret
```

### 4. 三大延伸对照：AT&T 语法、Linux Red Zone 与 `-O2` 极简形态

为了确保你在任何调试环境（默认 AT&T 的 GDB、默认开启 Red Zone 的 GCC、以及 Release 优化版二进制）都能一眼认出 `Pass1Parameter.c`，下面给出三份实测对照：

```asm
; 【对照 1：AT&T 语法版 func_sysv 与 call_sysv（objdump -d 默认输出）】
; 注意操作数顺序与 Intel 完全相反（源在前、目的在后），立即数带 $，寄存器带 %：
    mov    $0x1111, %edi           ; Intel: mov edi, 0x1111
    call   1129 <func_sysv>
    ...
    sub    $0x18, %rsp             ; Intel: sub rsp, 0x18
    mov    %edi, -0x14(%rbp)       ; Intel: mov DWORD PTR [rbp-0x14], edi
    movl   $0x1337, -0x4(%rbp)     ; Intel: mov DWORD PTR [rbp-0x4], 0x1337
    add    %edx, %eax              ; Intel: add eax, edx

; 【对照 2：Linux 默认开启 Red Zone（编译不加 -mno-red-zone）的 func】
0000000000001129 <func>:
    1129:   endbr64
    112d:   push   rbp
    112e:   mov    rbp, rsp        ; ★ 没有 sub rsp, 0x18！直接使用 RSP 下方 128 字节 Red Zone！
    1131:   mov    DWORD PTR [rbp-0x14], edi
    1134:   mov    DWORD PTR [rbp-0x4], 0x1337
    113b:   mov    edx, DWORD PTR [rbp-0x14]
    113e:   mov    eax, DWORD PTR [rbp-0x4]
    1141:   add    eax, edx
    1143:   pop    rbp             ; ★ 因为没减过 RSP，尾声连 leave 都省了，直接 pop rbp！
    1144:   ret

; 【对照 3：GCC -O2 优化版 Pass1Parameter.c（极致精炼！）】
0000000000001140 <func>:
    1140:   endbr64
    1144:   lea    eax, [rdi+0x1337] ; ★ 绝妙优化！借用 LEA 一次完成 EAX = EDI + 0x1337，零栈访问且不改 RFLAGS！
    114a:   ret

0000000000001040 <main>:
    1040:   endbr64
    1044:   mov    eax, 0x2448       ; ★ main 直接把 func(0x1111) 内联常量折叠为 0x2448！
    1049:   ret
```

> [!WARNING]
> **新手三大高频坑点与避坑指南**
> 1. **误以为 Windows x64 只传 1 个参数就只需要 `sub rsp, 0x8`**：错！Microsoft x64 ABI 铁律规定，只要一个函数内部包含 `call` 指令，就必须为被调函数预留完整的 **32 字节（`0x20`，即 4 × 8 字节）Shadow Space**，哪怕被调函数只有 1 个甚至 0 个参数！此外，`call` 执行前 `RSP` 仍须保持 16 字节对齐（常见在无 `push rbp` 的 MSVC 函数里看到 `sub rsp, 0x28`——即 `0x20` 影子空间 + `0x08` 补齐 16 字节对齐！）。
> 2. **把 Linux 与 Windows 的 `RDI`/`RCX` 记混，甚至搞错易失性**：记住一个铁律顺口溜——**“Linux 传参从 `RDI/RSI` 起步，Windows 传参从 `RCX/RDX` 起步”**。尤其要小心：`RDI` 和 `RSI` 在 Linux 下是**易失寄存器（被调方随便改）**，但在 Windows x64 下却是**非易失寄存器（被调方用前必须 `push` 保存）**！
> 3. **疑惑 `func_sysv` 为何执行 `sub rsp, 0x18`（24 字节，不是 16 的倍数）**：16 字节栈对齐约束要求的是**“即将执行 `call` 指令之前 `RSP % 16 == 0`”**。`func_sysv` 是一个**叶子函数（Leaf Function）**，内部不会调用其他函数也没使用要求 16 字节对齐的 SSE 栈访存，因此 GCC 只需按 8 字节分配 `0x18` 即可安全运行！

---

## 四、GDB 实机单步追踪：跨越 `call` 边界的状态快照与第 23 课前瞻

光看静态汇编还不够，现在我们启动 GDB，分别在 `call_sysv -> func_sysv` 与 `call_win64 -> func_win64` 的三个最关键瞬间定格拍照——**`call` 执行前、`func` 入口第一条指令、`add eax, edx` 执行后**——亲眼验证每一个寄存器、栈地址与标志位的精确数值！

### 1. 一键复现 GDB 批处理脚本

```bash
gdb -batch \
  -ex "set disassembly-flavor intel" \
  -ex "file /tmp/pass1_abi" \
  -ex "break *call_sysv+8" \
  -ex "break *func_sysv" \
  -ex "break *func_sysv+30" \
  -ex "break *call_win64+17" \
  -ex "break *func_win64" \
  -ex "break *func_win64+30" \
  -ex "run" \
  -ex "x/2i \$rip" -ex "p/x \$rsp" -ex "stepi" -ex "p/x \$rdi" \
  -ex "continue" \
  -ex "x/2i \$rip" -ex "p/x \$rsp" -ex "x/2gx \$rsp" -ex "p/x \$rdi" \
  -ex "continue" \
  -ex "p/x \$rax" -ex "p/x \$rdx" -ex "p/x \$eflags" \
  -ex "continue" \
  -ex "x/2i \$rip" -ex "p/x \$rsp" -ex "p/x \$rcx" \
  -ex "continue" \
  -ex "x/2i \$rip" -ex "p/x \$rsp" -ex "p/x \$rcx" \
  -ex "continue" \
  -ex "p/x \$rbp" -ex "x/1wx \$rbp+0x10" -ex "p/x \$rax" -ex "p/x \$eflags" \
  -ex "quit"
```

### 2. 实测 GDB 输出与逐项核对（Ubuntu 24.04 x86-64）

```text
# === 阶段 A：System V AMD64 (call_sysv -> func_sysv) ===
# 1) 执行 mov edi, 0x1111 前后：
=> 0x555555555171 <call_sysv+8>:   mov    edi, 0x1111
   0x555555555176 <call_sysv+13>:  call   0x555555555129 <func_sysv>
$rsp = 0x7fffffffcdc0              # 末位 0x0 -> 严格 16 字节对齐！
(stepi 后) $rdi = 0x1111           # 高 32 位自动清零，低 32 位 EDI = 0x00001111

# 2) 进入 func_sysv 第一条指令瞬间：
=> 0x555555555129 <func_sysv>:     endbr64
$rsp = 0x7fffffffcdb8              # ★ call 将 RSP 减 8 (0xcdc0 -> 0xcdb8)，此刻 RSP % 16 == 8！
0x7fffffffcdb8:  0x000055555555517b  0x00007fffffffcde0   # ★ 栈顶 [rsp] 正是返回地址 call_sysv+18！
$rdi = 0x1111                      # 参数完好无损送达 func_sysv

# 3) 执行完 add eax, edx (0x1337 + 0x1111) 后，即将 leave：
$rax    = 0x2448                   # ★ 返回值 0x2448 (9288) 就位！
$rdx    = 0x1111
$eflags = 0x206                    # ★ 见下方精确比特拆解！

# === 阶段 B：Windows x64 ms_abi (call_win64 -> func_win64) ===
# 1) 执行完 sub rsp, 0x20 和 mov ecx, 0x1111，即将 call func_win64：
=> 0x55555555518e <call_win64+17>: call   0x555555555149 <func_win64>
   0x555555555193 <call_win64+22>: add    rsp, 0x20
$rsp = 0x7fffffffcda0              # ★ 已下移 0x20，[0x7fffffffcda0..0x7fffffffcdbf] 即 Shadow Space！
$rcx = 0x1111                      # 第 1 参数装入 RCX/ECX

# 2) 进入 func_win64 第一条指令瞬间：
=> 0x555555555149 <func_win64>:    endbr64
$rsp = 0x7fffffffcd98              # call 压入返回地址 0x555555555193，RSP = 0x7fffffffcd98
$rcx = 0x1111

# 3) 在 func_win64 内部执行完 mov [rbp+0x10], ecx 与 add eax, edx 后：
$rbp = 0x7fffffffcd90              # push rbp 压入旧 RBP 于 0x7fffffffcd90
x/1wx $rbp+0x10 -> 0x7fffffffcda0: 0x00001111  # ★ 精准命中调用者预留的 Shadow Space 首地址 0x7fffffffcda0！
$rax    = 0x2448
$eflags = 0x206
```

### 3. 精确核对 `add eax, edx` 后的标志寄存器 `$eflags = 0x206`

`0x1337 + 0x1111 = 0x2448`（32 位加法），将 GDB 打印出的 `$eflags = 0x206` 展开为二进制 **`0b0010_0000_0110`**，逐位验收：

| 标志位 | 比特位 | 本次值 | 精准原因 |
| :--- | :---: | :---: | :--- |
| **`CF`（无符号进位）** | Bit 0 | **`0`** | `0x1337 + 0x1111 = 0x2448 < 2^32`，无最高位进位 |
| **保留位（固定 1）** | Bit 1 | **`1`** | x86-64 架构恒定置 `1` |
| **`PF`（低字节偶校验）** | Bit 2 | **`1`** | 最低字节 `0x48 = 0100_1000b` 恰好含 **2 个 `1`**（偶数个 `1` → **`PF=1`**！） |
| **`AF`（半字节进位）** | Bit 4 | **`0`** | 低 4 位 `0x7 + 0x1 = 0x8`，未产生向 Bit 4 的进位 |
| **`ZF`（零标志）** | Bit 6 | **`0`** | 运算结果 `0x2448 != 0` |
| **`SF`（符号标志）** | Bit 7 | **`0`** | 32 位结果 `0x00002448` 的 Bit 31 为 `0` |
| **`IF`（中断允许）** | Bit 9 | **`1`** | 用户态进程正常运行恒为 `1` |
| **`OF`（有符号溢出）** | Bit 11 | **`0`** | 两正数相加结果仍为正数，未发生有符号溢出 |

相加验证：`2^1 (2) + 2^2 (4) + 2^9 (512) = 518 = 0x206`，丝毫不差！

### 4. 第 23 课（`Pass1Parameter.c Explanation`）破案前瞻清单

带着下面三个思考题进入下一课（第 23 课逐行详讲），你的吸收效率将直接翻倍：
1. 如果在 Visual Studio MSVC `/Od` 中查看 `Pass1Parameter.c` 的未优化汇编，调用者在 `sub rsp, 0x28`（为什么是 `0x28` 而不是 `0x20`？）与 `mov ecx, ...` 之后进入 `func`，`func` 在没有 `push rbp` 时会用什么 `[rsp + ?]` 偏移来把 `ECX` 存入 Shadow Space？
2. 当被调函数 `func` 修改了自己的形参 `a`（例如 `a = a + 1;`）时，为什么调用者 `main` 里的实参变量不会被改变？（结合**按值传递 Pass-by-Value**与寄存器/栈副本机制思考！）
3. 为什么编译器在 `-O0` 下明明已经把参数拿在 `EDI`/`ECX` 里了，却还脱裤子放屁地先 `mov [rbp-0x14], edi` 存进栈，下一秒又 `mov edx, [rbp-0x14]` 读出来？如果换成传入一个 64 位指针 `int *p`（**按址传递 Pass-by-Reference**），汇编又会发生什么质变？

> [!TIP]
> **逆向与动态插桩视角衔接：Frida 的 `args[0]` 与 GDB 条件断点是怎么工作的？**
> 以后你在阶段 5/6 使用 **Frida** Hook 某验证函数 `Interceptor.attach(addr, { onEnter(args) { console.log(args[0]); } })` 时，Frida 引擎底层干的事情其实朴素得惊人——在目标函数入口暂停 CPU，如果在 Linux x86-64 上就直接读取 **`RDI`** 作为 `args[0]`，如果在 Windows x64 上就直接读取 **`RCX`** 作为 `args[0]`！同理，在 GDB 中你可以直接用 `break *func_sysv if $edi == 0x1111` 精准拦截特定参数的调用，或在 x64dbg 中直接修改入口处的 `ECX` 来一键绕过密码长度或权限校验！

---

## 课后动手小练习

### 练习 1：火眼金睛辨 ABI 与手算返回值

你在逆向分析中截获了下面两段无符号函数的 Intel 语法汇编（地址已简化）：

```asm
caller:
    push   rbp
    mov    rbp, rsp
    sub    rsp, 0x20
    mov    ecx, 0x7fff0001
    call   callee
    add    rsp, 0x20
    leave
    ret

callee:
    push   rbp
    mov    rbp, rsp
    sub    rsp, 0x10
    mov    DWORD PTR [rbp+0x10], ecx
    mov    DWORD PTR [rbp-0x4], 0x00010000
    mov    eax, DWORD PTR [rbp+0x10]
    add    eax, DWORD PTR [rbp-0x4]
    leave
    ret
```

请回答：
1. 这段代码遵守的是 **Windows x64** 还是 **Linux System V AMD64** 调用约定？请列出至少 **3 个铁证**。
2. 执行完 `callee` 中的 `add eax, DWORD PTR [rbp-0x4]` 后，`RAX` 的完整 64 位十六进制值是多少？四大标志位 **`CF`、`ZF`、`SF`、`OF`** 分别是什么？
3. 将 `caller` 与 `callee` 还原为简洁等价的 C 语言源码。

<details><summary>点击查看参考答案与解析</summary>

1. **调用约定判定**：**Windows x64（Microsoft x64 ABI）**。三个铁证如下：
   - 第 1 个整型参数通过 **`ECX`**（`RCX` 低 32 位）传递，而非 System V 的 `EDI`；
   - `caller` 在 `call` 之前执行了 **`sub rsp, 0x20`** 预留 32 字节 Shadow Space，并在 `call` 返回后用 `add rsp, 0x20` 回收；
   - `callee` 将参数 `ECX` 存入正偏移 **`[rbp+0x10]`**（正是调用者的 Shadow Space 槽 0），而不是负偏移局部槽位。

2. **寄存器与标志位推演**：
   - 计算：`0x7fff0001 + 0x00010000 = 0x80000001`（32 位加法）。
   - 向 32 位 `EAX` 写入会自动将 `RAX` 高 32 位清零，因此 **`RAX = 0x00000000_80000001`**。
   - 32 位加法标志位：
     - **`CF = 0`**（无符号和 `0x80000001 < 2^32`，无进位）；
     - **`ZF = 0`**（结果非零）；
     - **`SF = 1`**（32 位结果 `0x80000001` 的最高位 Bit 31 为 `1`，有符号视角为负数 `-2147483647`）；
     - **`OF = 1`**（两个 32 位正数 `0x7fff0001` 与 `0x00010000` 相加越过 `0x7fffffff`，结果变成负数，发生**32 位有符号溢出**！）。

3. **等价 C 语言还原**：
   ```c
   int callee(int a) {
       int b = 0x10000;
       return a + b;
   }

   int caller(void) {
       return callee(0x7fff0001);
   }
   ```

</details>

---

### 练习 2：为什么 MSVC 无 `push rbp` 时常看到 `sub rsp, 0x28`？

在 Windows x64 下，当调用者 `main` **不使用 `RBP` 帧指针**（没有 `push rbp; mov rbp, rsp`）直接调用单参数函数 `func(0x1111)` 时，MSVC 往往会生成如下代码：

```asm
main:
    sub    rsp, 0x28          ; ★ 为什么不是 0x20，而是 0x28（40 字节）？
    mov    ecx, 0x1111
    call   func
    add    rsp, 0x28
    ret
```

请结合 **16 字节栈对齐规则** 与 **32 字节 Shadow Space 规则**，算出进入 `main` 前后每一步的 `RSP % 16` 余数，说明那多出来的 **8 字节（`0x08`）** 到底起了什么生死攸关的作用！

<details><summary>点击查看参考答案与解析</summary>

逐步追踪 `RSP` 模 16 的变化即可瞬间破案：

1. **进入 `main` 之前（启动代码 `call main` 瞬间）**：
   - 调用者执行 `call main` 前满足 `RSP % 16 == 0`；
   - `call main` 自动把 8 字节返回地址压栈，因此**刚进入 `main` 第一条指令时，必然满足 `RSP % 16 == 8`**！
2. **如果 `main` 执行了 `push rbp`**：
   - `push rbp` 再减 8 字节，恰好使 `RSP % 16 == 0`；随后只需 `sub rsp, 0x20` 预留 32 字节 Shadow Space，`RSP` 依然保持 16 字节对齐。
3. **但本例 `main` 省略了 `push rbp`**：
   - 若直接 `sub rsp, 0x20`，那么执行 `call func` 时 `RSP % 16` 仍是 `8`，**直接违反 Windows x64 ABI 的 16 字节栈对齐强制要求**（一旦 `func` 或其调用的系统 API 执行 16 字节对齐的 SSE 指令如 `movaps`，进程会瞬间崩溃！）。
   - 因此 MSVC 必须多减 8 字节凑成 **`sub rsp, 0x28`（`0x20` 字节 Shadow Space + `0x08` 字节对齐填充）**，使 `RSP % 16` 精准回到 **`0`**，安全发起 `call func`！

> 顺带一提：在 `func` 内部省略 `RBP` 时，进入 `func` 瞬间 `[rsp+0x00]` 是返回地址，**`[rsp+0x08]`** 就是调用者预留的 Shadow Space 第 0 槽位——这就是你将在第 23 课原视频里看到的经典 `mov DWORD PTR [rsp+8], ecx`！

</details>

---

### 练习 3：手写并验证单参数宽窄类型转换实验

在本地 `/tmp` 编写一个简短 C 文件，定义两个函数：
- `int pass_schar(signed char c) { return c; }`
- `int pass_uchar(unsigned char c) { return c; }`

并在 `main` 中分别传入 `0xff`（有符号 `-1` / 无符号 `255`），使用 `gcc -O0 -fno-stack-protector -mno-red-zone` 编译并用 `objdump -d -M intel` 观察：
1. 两个函数在落栈参数时都用 `mov BYTE PTR [rbp-0x4], al`（仅保存低 8 位），那返回给 `EAX` 时它们各自生成的扩展指令有何本质不同？
2. 分别打印两个函数的返回值，核对你的判断。

<details><summary>点击查看参考答案与解析</summary>

可在终端执行以下一次性实验命令（自动运行并在结束后清理 `/tmp`）：

```bash
cat << 'EOF' > /tmp/ex3_char.c
#include <stdio.h>

__attribute__((noinline)) int pass_schar(signed char c)   { return c; }
__attribute__((noinline)) int pass_uchar(unsigned char c) { return c; }

int main(void) {
    printf("pass_schar(0xff) = %d (0x%08x)\n", pass_schar((signed char)0xff), pass_schar((signed char)0xff));
    printf("pass_uchar(0xff) = %d (0x%08x)\n", pass_uchar((unsigned char)0xff), pass_uchar((unsigned char)0xff));
    return 0;
}
EOF
gcc -O0 -fno-stack-protector -mno-red-zone /tmp/ex3_char.c -o /tmp/ex3_char
/tmp/ex3_char
objdump -d -M intel --no-show-raw-insn /tmp/ex3_char | sed -n '/<pass_schar>:/,/^$/p; /<pass_uchar>:/,/^$/p'
rm -f /tmp/ex3_char.c /tmp/ex3_char
```

**关键观察结论**：
- **`pass_schar`**：使用 **`movsx eax, BYTE PTR [rbp-0x4]`**（符号扩展），将 `0xff` 的最高位 `1` 复制到高 24 位，返回 **`0xffffffff`（`-1`）**。
- **`pass_uchar`**：使用 **`movzx eax, BYTE PTR [rbp-0x4]`**（零扩展），高位全补 `0`，返回 **`0x000000ff`（`255`）**。
- **逆向启示**：调用点传入的寄存器低 8 位都是相同的比特流 `0xff`，决定这个参数究竟是 `signed char` 还是 `unsigned char` 的真正铁证，藏在被调函数读取它时使用的是 **`movsx`** 还是 **`movzx`**！

</details>

<!-- NEXT_STEP_NAV_START -->
---

> ⬅️ 上一课：[结构体局部变量的进阶拆解——栈重排禁忌、编译器优化差异与按值返回](./21-local-variables-structlocalvariable-c-explanation-2-archit.md) ｜ 📖 [本课目录](./README.md) ｜ ➡️ 下一课：[单参数函数调用的汇编逐行拆解与双 ABI 对照](./23-function-parameters-pass1parameter-c-explanation-architect.md)
