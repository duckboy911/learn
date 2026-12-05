# 第 20 课：结构体局部变量的汇编逐行拆解与栈帧演变（Local Variables: StructLocalVariable.c Explanation）

> 📍 **当前位置**：[首页](../../README.md) › [🧭 通关向导](../../LEARNING-PATH.md) › [阶段 2](../README.md) › [2.1 x86-64 汇编主课（OST2 Arch1001）](./README.md) › 第 20 / 69 课

> | 项目 | 内容 |
> | :--- | :--- |
> | **所属阶段** | [阶段 2：汇编入门（x86-64 主线 & ARM 选修）](../README.md) |
> | **所属课程** | [2.1 x86-64 汇编主课 — OST2 Architecture 1001](./README.md)（第 20 / 69 课） |
> | **原视频 / 课程直达** | [YouTube 第 20 课原视频](https://www.youtube.com/watch?v=VUxdpbBZo8M&list=PLUFkSN0XLZ-m9B0DhHjkXd8foIMuZO1Gd&index=20) ｜ [OST2 官网课程主页](https://ost2.fyi/Arch1001) |
> | **时长 / 章节范围** | `1:03`（Local Variables 局部变量模块 — `StructLocalVariable.c` 精讲篇 1） |
> | **前置知识** | 第 19 课（`StructLocalVariable.c` 源码、对齐与填充规则、偏移预测）、第 3–8 课（64/32/16/8 位寄存器别名与栈指令）、第 17–18 课（`ArrayLocalVariable.c` 与 SIB 寻址） |
> | **资料溯源与严谨度** | 基于本集原视频元数据与对应核心逆向技术原理编写，原样本逐帧细节与偏移请对照原视频；本文完整反汇编与 GDB 内存/寄存器/标志位快照均在 Linux x86-64 GCC 13 (`-O0 -fno-stack-protector -mno-red-zone -g`) 下实测采集，并同步对照说明 Windows MSVC x64 (`/Od`) 的栈寻址与常量下标编译差异。 |

---

## 本节学习目标

完成本课逐行拆解与 GDB 动态实测后，你应当能够做到：

1. **逐条读懂 `StructLocalVariable.c` 对应的 x86-64 Intel 反汇编**：将每一条 `mov`、`movzx`、`add`、`leave` 指令精确映射回 C 语言中的结构体成员读写与类型转换，并能无障碍对照 AT&T 语法版本。
2. **掌握栈帧分配与 16 字节对齐的底层机制**：彻底理解为什么 24 字节（`0x18`）的 `mystruct_t` 在栈上分配了 32 字节（`0x20`），以及为什么栈向低地址增长时，结构体成员却按低地址到高地址顺序排布。
3. **精准追踪子寄存器写入、符号/零扩展与标志位状态**：说清楚写 32 位 `EAX` 与写 16 位 `AX` 对高位的截然不同影响、解释 `movzx` 与 `movsx` 的选用逻辑、以及 `add eax, edx` 后 `RFLAGS`（`CF/PF/AF/ZF/SF/OF`）的精确比特变化。
4. **通过 GDB 内存转储验证小端序与未初始化栈残留，并衔接 SIB 寻址与跨 ABI 传参**：会用 `x/24xb` 核对结构体内存字节，识别未初始化字段暴露的栈残留数据，并能辨识结构体指针动态索引 `[rax+rdx*2+0x4]` 在 Linux System V AMD64 与 Windows x64 两种调用约定下的差异。

---

## 核心英文术语对照表

| 英文术语 | 中文含义 | 本课核心理解 |
| :--- | :--- | :--- |
| **Function Prologue / Epilogue** | 函数序言 / 函数尾声 | 进入函数建立栈帧（`push rbp; mov rbp, rsp; sub rsp, 0x20`）与退出函数恢复栈帧（`leave; ret`）的固定代码模式 |
| **16-Byte Stack Alignment** | 16 字节栈对齐 | x86-64 ABI 要求执行 `call` 前 `RSP` 必须是 16 字节的整数倍，因此栈帧分配常向上取整到 `0x10` 的倍数 |
| **Zero-Extension (`movzx`)** | 零扩展传送 | 将 8/16 位源操作数送入 32/64 位寄存器，并将全部高位补 `0`（如 `movzx eax, WORD PTR [rbp-0x1a]`） |
| **Sign-Extension (`movsx` / `cwde`)** | 符号扩展传送 | 将窄整数送入宽寄存器时复制最高位（符号位）填充高位，保持有符号负数的数学值不变 |
| **Implicit Zero-Extension (32→64)** | 32 位写寄存器自动零扩展 | x86-64 架构核心规则：任何向 32 位子寄存器（如 `EAX`）写入的指令都会自动将高 32 位清零；写 16/8 位则保留高位 |
| **64-Bit Immediate (`movabs`)** | 64 位绝对立即数加载 | x86-64 的 `mov [mem], imm` 仅支持 32 位符号扩展立即数；真正的 64 位大常量须先经 `movabs reg, imm64` 中转 |
| **`leave` Instruction** | 离开栈帧指令 | 单字节复合指令，严格等价于 `mov rsp, rbp` 紧接 `pop rbp`，用于一键回收局部变量并恢复旧帧指针 |
| **`RFLAGS` / `EFLAGS`** | 标志寄存器 | 保存算术逻辑指令产生的状态位，核心包含 `CF`（进位）、`ZF`（零）、`SF`（符号）、`OF`（溢出）、`AF`、`PF` |
| **SIB Addressing** | 比例变址寻址 | 形如 `[base + index*scale + disp]` 的内存寻址模式，是“结构体基址 + 内嵌数组下标 + 成员偏移”的典型形态 |
| **Stack Frame Residue / Info Leak** | 栈帧残留 / 信息泄漏 | 局部结构体未初始化的成员（或填充字节）保留先前栈帧遗留的地址或敏感数据，易成为绕过 ASLR 的信息泄漏源 |
| **Constant Folding** | 常量折叠 | 编译器在编译期将常量表达式（如 `b[1]` 的 `+0x4 + 1*2 = +0x6`）直接合并为单一立即偏移的优化手段 |
| **Shadow Space (Home Space)** | 影子空间 | Windows x64 调用约定要求调用者在栈上额外预留 32 字节（`0x20`）供被调函数备份 `RCX/RDX/R8/R9` |

---

## 一、完整反汇编总览：C 源码与 x86-64 Intel 汇编逐行对照

承接第 19 课，我们先将最纯粹的 `StructLocalVariable.c` 编译成未优化的 x86-64 可执行文件并反汇编。为了与原课中显式开辟栈空间的演示一致，这里加上 `-mno-red-zone` 关闭 Linux 叶子函数的红区优化：

```c
// StructLocalVariable.c
typedef struct mystruct {
    int a;          // offset +0x00 (4 字节)
    short b[6];     // offset +0x04 (12 字节)
    long long c;    // offset +0x10 (8 字节)
} mystruct_t;

short main(void) {
    mystruct_t foo;

    foo.a = 0x100d;
    foo.c = 0xd00d;
    foo.b[1] = foo.a;
    foo.b[4] = foo.b[1] + foo.c;

    return foo.b[4];
}
```

编译与反汇编命令：

```bash
gcc -O0 -fno-stack-protector -mno-red-zone -g StructLocalVariable.c -o struct_nrz
objdump -d -M intel --no-show-raw-insn struct_nrz | sed -n '/<main>:/,/^$/p'
```

### 1. Intel 语法完整反汇编（附逐行中文注释与 C 语句映射）

```asm
0000000000001129 <main>:
    ; === 函数序言 (Function Prologue)：建立栈帧并为局部结构体 foo 预留 32 字节 ===
    1129:   endbr64                             ; Intel CET 间接跳转保护指令（现代 Linux GCC 默认生成，无数据副作用）
    112d:   push   rbp                          ; 保存调用者的帧指针 RBP 到栈上（RSP -= 8）
    112e:   mov    rbp, rsp                     ; 建立本函数新的栈帧基准 RBP = RSP
    1131:   sub    rsp, 0x20                    ; 开辟 32 字节（0x20）局部栈空间（foo 占 [rbp-0x20 .. rbp-0x09]）

    ; === C 语句 1：foo.a = 0x100d; ===
    1135:   mov    DWORD PTR [rbp-0x20], 0x100d ; 向 &foo + 0x00 写入 4 字节整数 0x0000100d

    ; === C 语句 2：foo.c = 0xd00d; ===
    113c:   mov    QWORD PTR [rbp-0x10], 0xd00d ; 向 &foo + 0x10 写入 8 字节整数 0x000000000000d00d

    ; === C 语句 3：foo.b[1] = foo.a; ===
    1144:   mov    eax, DWORD PTR [rbp-0x20]    ; 读取 4 字节 foo.a 到 EAX（自动零扩展 RAX 高 32 位）
    1147:   mov    WORD PTR [rbp-0x1a], ax      ; 仅取低 16 位 AX（0x100d）写入 &foo + 0x06（即 foo.b[1]）

    ; === C 语句 4：foo.b[4] = foo.b[1] + foo.c; ===
    114b:   movzx  eax, WORD PTR [rbp-0x1a]     ; 读取 2 字节 foo.b[1] 并零扩展到 32 位 EAX（RAX = 0x100d）
    114f:   mov    edx, eax                     ; 暂存到 EDX（RDX = 0x100d），腾出 RAX 准备加载 foo.c
    1151:   mov    rax, QWORD PTR [rbp-0x10]    ; 读取 8 字节 foo.c 到 RAX（RAX = 0xd00d）
    1155:   add    eax, edx                     ; 32 位加法：EAX = 0xd00d + 0x100d = 0x0000e01a（更新 RFLAGS）
    1157:   mov    WORD PTR [rbp-0x14], ax      ; 仅取低 16 位 AX（0xe01a）写入 &foo + 0x0c（即 foo.b[4]）

    ; === C 语句 5：return foo.b[4]; ===
    115b:   movzx  eax, WORD PTR [rbp-0x14]     ; 从 foo.b[4] 读回 16 位返回值并零扩展至 EAX/RAX（AX = 0xe01a）

    ; === 函数尾声 (Function Epilogue)：释放栈帧并返回 ===
    115f:   leave                               ; 等价于 mov rsp, rbp; pop rbp（一键回收 0x20 字节并恢复旧 RBP）
    1160:   ret                                 ; 从栈顶弹出返回地址写入 RIP，跳回调用者
```

整个函数的执行数据流可以用下面的 Mermaid 流程图一目了然地串起来：

```mermaid
flowchart TD
    P["序言: push rbp / mov rbp, rsp / sub rsp, 0x20"] --> S1["写 foo.a: DWORD [rbp-0x20] = 0x100d"]
    S1 --> S2["写 foo.c: QWORD [rbp-0x10] = 0xd00d"]
    S2 --> S3["读 foo.a 到 EAX 并截断 AX 写入 foo.b[1] [rbp-0x1a]"]
    S3 --> S4["movzx 读 foo.b[1] 到 EDX，读 foo.c 到 RAX"]
    S4 --> S5["add eax, edx 得到 0xe01a 并写 AX 到 foo.b[4] [rbp-0x14]"]
    S5 --> S6["movzx 加载返回值 foo.b[4] 到 EAX (AX=0xe01a)"]
    S6 --> E["尾声: leave 释放栈帧 / ret 返回"]
```

### 2. 对照组 A：AT&T 语法与默认 Red Zone 形态

如果你在 Linux 下直接运行不带 `-M intel` 的 `objdump -d`，会看到下面这份等价的 **AT&T 语法**代码（注意源操作数在前、目标操作数在后，`movzwl` 对应 Intel 的 `movzx eax, WORD PTR ...`）：

```asm
; AT&T 语法对照（objdump -d 默认输出，核心指令段）
1131:   sub    $0x20, %rsp               ; 等价于 Intel: sub rsp, 0x20
1135:   movl   $0x100d, -0x20(%rbp)      ; movl = 32 位写 (DWORD PTR)
113c:   movq   $0xd00d, -0x10(%rbp)      ; movq = 64 位写 (QWORD PTR)
1144:   mov    -0x20(%rbp), %eax
1147:   mov    %ax, -0x1a(%rbp)          ; 16 位写 (WORD PTR)
114b:   movzwl -0x1a(%rbp), %eax         ; movzwl = Move Zero-extend Word(16) to Long(32)
114f:   mov    %eax, %edx
1151:   mov    -0x10(%rbp), %rax
1155:   add    %edx, %eax                ; 注意方向：eax = eax + edx！
1157:   mov    %ax, -0x14(%rbp)
115b:   movzwl -0x14(%rbp), %eax
115f:   leave
1160:   ret
```

而如果你编译时**没有**加 `-mno-red-zone`，GCC 发现 `main` 是叶子函数（内部没调用任何别的函数），会直接利用 Linux System V AMD64 ABI 提供的 **128 字节红区（Red Zone）**：你会惊讶地发现 `sub rsp, 0x20` 完全消失了，函数结尾也从 `leave` 变成了单纯的 `pop rbp`！而在 **Windows x64（MSVC）** 上因为没有 Red Zone，无论是不是叶子函数，编译器都**必须**老老实实执行 `sub rsp, ...` 开辟栈帧，并且常省略 `RBP` 直接用 `[rsp+0x??]` 正向寻址。

---

## 二、函数序言与栈帧布局：24 字节结构体为何分配 32 字节？

现在我们来正式解答第 19 课留下的前两个悬念。

### 1. 为什么 `sizeof(mystruct_t) = 24 (0x18)`，序言却是 `sub rsp, 0x20`（32 字节）？

答案在于 **x86-64 的 16 字节栈对齐约束（16-Byte Stack Alignment）**：

- 当调用者执行 `call main` 时，CPU 自动把 8 字节返回地址压栈，此时 `RSP` 满足 `RSP % 16 == 8`；
- 进入 `main` 后第一条栈指令 `push rbp` 再压入 8 字节旧 `RBP`，此时 `RSP` 恰好回到 **`RSP % 16 == 0`**（16 字节对齐）；
- 接下来要为局部结构体 `foo`（24 字节）腾出空间。如果只减 `0x18`（24 字节），`RSP` 会变成 `16k - 24`（即模 16 余 8），破坏了 16 字节对齐！一旦后续函数调用涉及 SSE/AVX 指令（如 `movaps` 要求 16 字节对齐）就会直接触发 **General Protection Fault (`#GP` / SIGSEGV)** 崩溃！
- 因此编译器把 `0x18`（24）向上圆整到下一个 16 的倍数——**`0x20`（32 字节）**，多出的 8 字节（`[rbp-0x08 .. rbp-0x01]`）作为栈帧对齐余量（Alignment Slack）留空不用。

### 2. 完整栈帧 ASCII 图解：高地址在上，低地址在下

这是整节课最值得反复盯住看透的一张图。注意体会**“栈向下（低地址）生长，结构体内部字段却向上（高地址）延伸”**的视觉反差：

```text
  高地址 (High Address)
  +-------------------------------------------------------------------+
  |  [rbp + 0x08]  返回地址 (Saved RIP, 由 call 指令压入, 8 B)          |
  +-------------------------------------------------------------------+
  |  [rbp + 0x00]  保存的旧帧指针 (Saved RBP, 由 push rbp 压入, 8 B)    | <-- RBP 指向此处
  +===================================================================+
  |  [rbp - 0x08]  未使用的 8 字节栈帧对齐余量 (Alignment Slack)        |
  |  .. rbp - 0x01 (因为 24 字节向上 16 字节对齐为 32 字节)             |
  +-------------------------------------------------------------------+
  |  [rbp - 0x10]  foo.c (long long, 8 字节, offset +0x10)            |
  |  .. rbp - 0x09 写入值: 0d d0 00 00 00 00 00 00 (QWORD PTR)        |
  +-------------------------------------------------------------------+
  |  [rbp - 0x12]  foo.b[5] (short, 2 B, offset +0x0e)  [未初始化]     |
  |  [rbp - 0x14]  foo.b[4] (short, 2 B, offset +0x0c)  写入 1a e0     |
  |  [rbp - 0x16]  foo.b[3] (short, 2 B, offset +0x0a)  [未初始化!]    |
  |  [rbp - 0x18]  foo.b[2] (short, 2 B, offset +0x08)  [未初始化!]    |
  |  [rbp - 0x1a]  foo.b[1] (short, 2 B, offset +0x06)  写入 0d 10     |
  |  [rbp - 0x1c]  foo.b[0] (short, 2 B, offset +0x04)  [未初始化]     |
  +-------------------------------------------------------------------+
  |  [rbp - 0x20]  foo.a (int, 4 字节, offset +0x00)                  | <-- RSP 指向此处
  |  .. rbp - 0x1d 写入值: 0d 10 00 00 (DWORD PTR)                    |     同时也是 &foo !
  +===================================================================+
  低地址 (Low Address)
```

核对四个关键偏移的算术关系，瞬间豁然开朗：

- `&foo` = `rbp - 0x20`
- `&foo.a` = `(rbp - 0x20) + 0x00` = **`rbp - 0x20`**
- `&foo.b[1]` = `(rbp - 0x20) + 0x04 + 1 * 2` = `(rbp - 0x20) + 0x06` = **`rbp - 0x1a`**
- `&foo.b[4]` = `(rbp - 0x20) + 0x04 + 4 * 2` = `(rbp - 0x20) + 0x0c` = **`rbp - 0x14`**
- `&foo.c` = `(rbp - 0x20) + 0x10` = **`rbp - 0x10`**

> [!TIP]
> **逆向视角衔接：用“负偏移排序法”一秒圈出栈上结构体**
> 拿到一段没有符号信息的反汇编时，只要把函数内所有 `[rbp - X]` 访问按**地址从低到高**（也就是负偏移绝对值从大到小：`-0x20` → `-0x1a` → `-0x14` → `-0x10`）排成一张清单，再把每一项减去最小地址 `-0x20`，就能立刻得到相对偏移序列 `+0x00`（4B）、`+0x06`（2B）、`+0x0c`（2B）、`+0x10`（8B）。特别是一旦看见相邻几处访问恰好把某个基址用 `lea rax, [rbp-0x20]` 传给子函数，你就能 100% 确定 `-0x20` 就是该结构体的真实起点！

---

## 三、逐条核心指令精讲：子寄存器规则、扩展指令与标志位变化

接下来我们像显微镜一样，逐段解剖最核心的 9 条数据操作指令，彻底吃透它们对**寄存器 64/32/16/8 位别名**与**标志位 `RFLAGS`**的精确影响。

### 1. 立即数直接写入成员与 64 位大立即数限制（`1135` & `113c`）

```asm
1135:   mov    DWORD PTR [rbp-0x20], 0x100d
113c:   mov    QWORD PTR [rbp-0x10], 0xd00d
```

- `mov` 指令**不影响任何 `RFLAGS` 标志位**。
- `1135` 写 4 字节，将 `0x0000100d` 以小端序写入 `[rbp-0x20 .. rbp-0x1d]`：`0d 10 00 00`。
- `113c` 写 8 字节，把 `0xd00d` 符号扩展成 64 位 `0x000000000000d00d`，以小端序写入 `[rbp-0x10 .. rbp-0x09]`：`0d d0 00 00 00 00 00 00`。

**深挖一步**：为什么 `mov QWORD PTR [rbp-0x10], 0xd00d` 可以一条指令直接搞定，但如果我们给 64 位成员赋值 `0x0102030405060708LL` 却不行？因为 x86-64 指令编码规定，内存目标的 `mov QWORD PTR [mem], imm` **只接受 32 位有符号立即数（范围 `-0x80000000` ~ `+0x7fffffff`）**。实测将第 19 课的 `struct_padded_t`（含 `s.c = 0x0102030405060708LL`）用 GCC 编译，你会看到编译器自动拆成两步——先用 `movabs` 载入 64 位寄存器，再存入内存：

```asm
; 实测对照：向结构体 64 位字段写入超过 32 位范围的常量时
0c:   mov    BYTE PTR [rbp-0x20], 0x41          ; s.tag = 'A'（offset +0x00）
10:   mov    DWORD PTR [rbp-0x1c], 0x11223344   ; s.a（offset +0x04，跳过 3B 填充）
17:   mov    WORD PTR [rbp-0x18], 0x5566        ; s.b[0]（offset +0x08）
1d:   movabs rax, 0x102030405060708             ; 唯一支持完整 64 位立即数的指令形式
27:   mov    QWORD PTR [rbp-0x8], rax           ; s.c（offset +0x18，跳过 6B 填充）
```

### 2. 跨宽度赋值与子寄存器写入法则（`1144` & `1147`）

```asm
1144:   mov    eax, DWORD PTR [rbp-0x20]   ; 从 foo.a 读入 4 字节 -> EAX = 0x0000100d
1147:   mov    WORD PTR [rbp-0x1a], ax     ; 将低 16 位 AX = 0x100d 写入 foo.b[1]
```

为什么 C 代码里的 `foo.b[1] = foo.a;` 不能用一条 `mov [rbp-0x1a], [rbp-0x20]` 完成？因为 **x86-64 不允许 `mov` 的源操作数和目标操作数同时为内存地址**（Memory-to-Memory `mov` 非法，须经由通用寄存器中转）。

这里必须牢记 x86-64 最关键的**子寄存器写入硬件规则**（对照下方的 `RAX` 比特位结构图）：

```text
比特位:  63                              32 31              16 15      8 7       0
        +----------------------------------+------------------+---------+---------+
RAX:    |             高 32 位             |     EAX 高 16 位 |   AH    |   AL    |
        +----------------------------------+------------------+---------+---------+
        |<--------------- 64 位 RAX (QWORD) ------------------------------------->|
                                           |<-------- 32 位 EAX (DWORD) --------->|
                                                              |<-- 16 位 AX ----->|
                                                              |<- 8B -> |<- 8B -> |

写入规则对照：
  - 写 64 位 RAX (如 mov rax, ...)  --> 改写全部 64 位
  - 写 32 位 EAX (如 mov eax, ...)  --> 改写 31..0 位，并【自动将 63..32 位清零！】
  - 写 16 位 AX  (如 mov ax,  ...)  --> 仅改写 15..0 位，【63..16 位保持原值不变！】
  - 写  8 位 AL  (如 mov al,  ...)  --> 仅改写  7..0 位，【63..8  位保持原值不变！】
```

因此执行 `1144: mov eax, DWORD PTR [rbp-0x20]` 之后，哪怕执行前 `RAX` 里装着 `0xdeadbeefcafebabe`，执行后整个 64 位 `RAX` 也会干净地变成 **`0x000000000000100d`**。随后的 `1147: mov WORD PTR [rbp-0x1a], ax` 仅截取最右侧的 16 位 `AX`（`0x100d`），以小端序 `0d 10` 写入 `foo.b[1]`，丝毫不触碰相邻的 `foo.b[0]` 或 `foo.b[2]`！

### 3. `movzx` 与 `add eax, edx`：为何不用 `movsx`？标志位如何变化？（`114b`–`1157`）

```asm
114b:   movzx  eax, WORD PTR [rbp-0x1a]    ; EAX = 0x0000100d（RAX 高 32 位同步清零）
114f:   mov    edx, eax                    ; EDX = 0x0000100d（RDX 高 32 位同步清零）
1151:   mov    rax, QWORD PTR [rbp-0x10]   ; RAX = 0x000000000000d00d
1155:   add    eax, edx                    ; EAX = 0x0000d00d + 0x0000100d = 0x0000e01a（RAX 高 32 位清零！）
1157:   mov    WORD PTR [rbp-0x14], ax     ; 将低 16 位 AX = 0xe01a 写入 foo.b[4]
```

这段 5 条指令藏着两个极高价值的编译器洞察：

1. **为什么 `foo.b[1]` 明明是有符号 `short`，GCC 却生成了无符号零扩展 `movzx` 和 32 位 `add eax, edx`，而不是 `movsx` 和 64 位 `add rax, rdx`？**
   - 依据补码模算术定理：对于任意两个整数 $x$ 和 $y$，$(x + y) \bmod 2^{16}$ 的结果**只取决于 $x$ 和 $y$ 各自最低的 16 个比特**，与高 48 位是补 `0`（`movzx`）还是补符号位（`movsx`）完全无关！
   - 编译器一眼看穿结果 `foo.b[4]` 只保存低 16 位 `ax`，于是大胆使用编码更短、无额外 REX.W 前缀的 `movzx eax, WORD PTR ...` 和 32 位 `add eax, edx`，生成的低 16 位结果 `0xe01a` 与按 64 位符号扩展再截断的数学结果分毫不差。
   - **反之**，如果代码写的是 `long long total = foo.b[1] + foo.c;`（要保留全部 64 位而非截断回 `short`），编译器就**必须**发射 `movsx rax, WORD PTR [rbp-0x1a]`（或 `movswq`）加 `add rax, QWORD PTR [rbp-0x10]`，否则当 `foo.b[1]` 为负数时就会算错高位！

2. **精确剖析 `1155: add eax, edx` 对标志寄存器 `RFLAGS` 的影响**：
   执行 `0x0000d00d + 0x0000100d = 0x0000e01a`（32 位加法）后，每个核心标志位状态如下（与下文 GDB 实测 `$eflags = 0x212` 逐比特吻合）：

   | 标志位 | 比特位置 | 本次值 | 精准判定理由 |
   | :--- | :---: | :---: | :--- |
   | **`CF`（Carry Flag，无符号进位）** | Bit 0 | **`0`** | `0xd00d + 0x100d = 0xe01a < 2^32`，最高位（Bit 31）未产生进位 |
   | **`PF`（Parity Flag，低字节奇偶）** | Bit 2 | **`0`** | 结果最低字节 `0x1a = 0001_1010b` 含 **3 个 `1`**（奇数个 `1` → `PF=0`） |
   | **`AF`（Adjust Flag，半进位）** | Bit 4 | **`1`** | 低半字节 `0xd + 0xd = 0x1a`，从 Bit 3 向 Bit 4 产生了进位（`0x10`）→ `AF=1` |
   | **`ZF`（Zero Flag，零标志）** | Bit 6 | **`0`** | 32 位运算结果 `0x0000e01a != 0` |
   | **`SF`（Sign Flag，符号标志）** | Bit 7 | **`0`** | 32 位结果 `0x0000e01a` 的 Bit 31 为 **`0`**（注意：若做 16 位 `add ax, dx`，Bit 15 为 `1`，`SF` 就会变成 `1`！） |
   | **`OF`（Overflow Flag，有符号溢出）** | Bit 11 | **`0`** | 两个 32 位正数相加仍为 32 位正数，未发生有符号溢出 |

   合起来加上固定位 Bit 1 (`1`) 和中断允许位 `IF` Bit 9 (`1`)：`0b0010_0001_0010` = **`0x212`**！

### 4. 返回值加载与 `leave; ret` 尾声（`115b`–`1160`）

```asm
115b:   movzx  eax, WORD PTR [rbp-0x14]    ; 加载返回结果 foo.b[4] -> RAX = 0x000000000000e01a
115f:   leave                              ; 1) mov rsp, rbp (RSP 跳回旧 RBP 处，32 字节栈帧瞬间释放)
                                           ; 2) pop rbp      (弹出旧 RBP，RSP += 8 指向返回地址)
1160:   ret                                ; pop rip         (弹出返回地址，控制权交还调用者)
```

> [!WARNING]
> **三大高频避坑指南（初学者看汇编最容易踩的雷）**
> 1. **误把 16 位写当成 32 位写**：看到 `mov eax, ...` 时 `RAX` 高 32 位自动清零，但看到 `mov ax, ...` 或 `mov al, ...` 时 `RAX` 的高 48/56 位**原封不动保留着旧垃圾**！这也是为什么编译器在 `115b` 宁愿用 `movzx eax, WORD PTR [rbp-0x14]` 也不用 `mov ax, WORD PTR [rbp-0x14]`——既清除高位垃圾，又避免现代 Intel/AMD 乱序执行流水线的部分寄存器停顿（Partial Register Stall）。
> 2. **把 `SF=0` 误判为返回值是正数**：上面 `add eax, edx` 之后 `SF=0` 是因为执行的是 **32 位**加法，`0x0000e01a` 在 32 位下确实是正数；但存入 `short` 并按 `short` 返回后，真正有效的只有低 16 位 `0xe01a`（有符号值 `-8166`）。调用者如果把该 `short` 赋给 `int`，会立刻补上一条 `cwde`（将 `AX` 符号扩展到 `EAX`），把 `0x0000e01a` 变成 `0xffffe01a`（`-8166`）！
> 3. **以为 `leave` 会把栈内存清零**：`leave` 仅仅是把 `RSP` 指针往上移回 `RBP` 并恢复旧 `RBP`，**刚刚写入的 `foo.a`、`foo.b`、`foo.c` 字节依然原样残留在内存里**，直到下一次函数调用把那片栈覆盖掉！这正是下面 GDB 实测里“未初始化栈残留”现象的根本原因。

---

## 四、GDB 实机动态验证与内存小端序快照

纸上谈兵终觉浅，下面我们用真实的 GDB 批处理脚本在程序退出前的 `leave` 处（`main+54`）下断点，亲眼检查寄存器、标志位、以及局部结构体 `foo` 全部 24 字节的真实内存内容！

```bash
gdb -batch \
  -ex "set disassembly-flavor intel" \
  -ex "file ./struct_nrz" \
  -ex "break *main+8" \
  -ex "run" \
  -ex "p/x \$rbp" \
  -ex "p/x &foo" \
  -ex "p/x &foo.a" \
  -ex "p/x &foo.b[1]" \
  -ex "p/x &foo.b[4]" \
  -ex "p/x &foo.c" \
  -ex "break *main+54" \
  -ex "continue" \
  -ex "x/24xb &foo" \
  -ex "p/x \$rax" \
  -ex "p/x \$rdx" \
  -ex "p/x \$eflags" \
  -ex "p foo" \
  -ex "quit"
```

### 实测 GDB 输出结果（Ubuntu 24.04 x86-64）

```text
Breakpoint 1, 0x0000555555555131 in main () at StructLocalVariable.c:7
$1 = 0x7fffffffd490    # $rbp
$2 = 0x7fffffffd470    # &foo       == rbp - 0x20
$3 = 0x7fffffffd470    # &foo.a     == rbp - 0x20 (+0x00)
$4 = 0x7fffffffd476    # &foo.b[1]  == rbp - 0x1a (+0x06)
$5 = 0x7fffffffd47c    # &foo.b[4]  == rbp - 0x14 (+0x0c)
$6 = 0x7fffffffd480    # &foo.c     == rbp - 0x10 (+0x10)

Breakpoint 2, main () at StructLocalVariable.c:16
0x7fffffffd470: 0x0d  0x10  0x00  0x00  0x00  0x00  0x0d  0x10
0x7fffffffd478: 0xf0  0x5a  0xfe  0xf7  0x1a  0xe0  0x00  0x00
0x7fffffffd480: 0x0d  0xd0  0x00  0x00  0x00  0x00  0x00  0x00
$7 = 0xe01a            # $rax (低 16 位 AX = 0xe01a)
$8 = 0x100d            # $rdx
$9 = 0x212             # $eflags (AF=1, IF=1; CF=PF=ZF=SF=OF=0，与手算完全一致!)
$10 = {a = 4109, b = {0, 4109, 23280, -2050, -8166, 0}, c = 53261}
```

### 逐字节解码这 24 字节内存转储

把 `x/24xb &foo` 输出的 24 个十六进制字节逐段拆开对照，惊喜就在第 2 行正中央：

```text
地址区间                 原始字节 (小端序)          对应成员     数值解读
-----------------------------------------------------------------------------------------
0x7fffffffd470 .. d473 | 0d 10 00 00             | foo.a      | 0x0000100d (4109)
0x7fffffffd474 .. d475 | 00 00                   | foo.b[0]   | 未初始化 (碰巧为 0)
0x7fffffffd476 .. d477 | 0d 10                   | foo.b[1]   | 0x100d     (4109)
0x7fffffffd478 .. d479 | f0 5a                   | foo.b[2]   | 0x5af0     (23280, 栈残留!)
0x7fffffffd47a .. d47b | fe f7                   | foo.b[3]   | 0xf7fe     (-2050, 栈残留!)
0x7fffffffd47c .. d47d | 1a e0                   | foo.b[4]   | 0xe01a     (-8166)
0x7fffffffd47e .. d47f | 00 00                   | foo.b[5]   | 未初始化 (碰巧为 0)
0x7fffffffd480 .. d487 | 0d d0 00 00 00 00 00 00 | foo.c      | 0x000000000000d00d (53261)
```

> [!TIP]
> **逆向与漏洞分析视角：亲眼抓获一次活生生的 ASLR 地址残留！**
> 盯紧 `0x7fffffffd478 .. d47b` 处未初始化的 `foo.b[2]` 和 `foo.b[3]`：`f0 5a fe f7` 按小端序拼在一起是 **`0xf7fe5af0`**——它正是在 `main` 运行之前，`ld-linux-x86-64.so` / `glibc` 启动代码残留在栈上的一个真实共享库指针（`0x00007ffff7fe5af0`）的低 32 位！如果这是一个网络服务端程序，开发者忘了用 `mystruct_t foo = {0};` 清零就直接把整个 `foo` 结构通过 `send()` 发回客户端，攻击者就能瞬间从 `foo.b[2..3]` 中提取出 `libc`/`ld.so` 基址，直接击穿 **ASLR（地址空间布局随机化）**！

---

## 五、延伸衔接：动态下标（SIB 寻址）、跨 ABI 结构体传参与第 21 课预告

在上面的 `StructLocalVariable.c` 中，`foo.b[1]` 和 `foo.b[4]` 的下标是编译期已知常量 `1` 和 `4`，所以 GCC 直接把偏移折叠成了 `[rbp-0x1a]` 和 `[rbp-0x14]`。那么：

1. **当下标变成运行期变量 `idx`、且通过结构体指针传参时，汇编长什么样？**
2. **第 21 课（`StructLocalVariable.c Explanation 2`）还会重点展开哪些进阶细节？**

让我们看一段实测扩展程序 `StructDynamic.c`（将局部结构体 `foo` 的地址 `&foo` 与下标 `4` 传给 `read_field`）：

```c
// StructDynamic.c — 展示结构体指针传参、SIB 动态下标与 short->int 符号扩展
typedef struct mystruct {
    int a;          // +0x00
    short b[6];     // +0x04
    long long c;    // +0x10
} mystruct_t;

short read_field(mystruct_t *p, int idx) {
    return p->b[idx];
}

int main(void) {
    mystruct_t foo;
    foo.a = 0x100d;
    foo.b[4] = (short)0xe01a;
    foo.c = 0xd00d;
    return read_field(&foo, 4);     // 注意：main 返回 int，将触发 short -> int 符号扩展！
}
```

Linux GCC (`-O0 -fno-stack-protector -mno-red-zone`) 实测反汇编结果：

```asm
0000000000001129 <read_field>:
    1129:   endbr64
    112d:   push   rbp
    112e:   mov    rbp, rsp
    1131:   sub    rsp, 0x10
    1135:   mov    QWORD PTR [rbp-0x8], rdi     ; 第 1 参 p (&foo) 来自 RDI（System V AMD64）
    1139:   mov    DWORD PTR [rbp-0xc], esi     ; 第 2 参 idx 来自 ESI（System V AMD64）
    113c:   mov    rax, QWORD PTR [rbp-0x8]     ; RAX = 结构体基址 p
    1140:   mov    edx, DWORD PTR [rbp-0xc]     ; EDX = 下标 idx（32 位有符号 int）
    1143:   movsxd rdx, edx                     ; 将 32 位 idx 符号扩展为 64 位 RDX，准备参与 64 位寻址
    1146:   movzx  eax, WORD PTR [rax+rdx*2+0x4]; ★ 经典 SIB 寻址：[结构体基址 + idx*sizeof(short) + offsetof(b)]
    114b:   leave
    114c:   ret

000000000000114d <main>:
    114d:   endbr64
    1151:   push   rbp
    1152:   mov    rbp, rsp
    1155:   sub    rsp, 0x20
    1159:   mov    DWORD PTR [rbp-0x20], 0x100d
    1160:   mov    WORD PTR [rbp-0x14], 0xe01a
    1166:   mov    QWORD PTR [rbp-0x10], 0xd00d
    116e:   lea    rax, [rbp-0x20]              ; ★ 计算局部结构体首地址 &foo（不访存，只算地址！）
    1172:   mov    esi, 0x4                     ; 第 2 参 idx = 4 放入 ESI
    1177:   mov    rdi, rax                     ; 第 1 参 &foo 放入 RDI
    117a:   call   1129 <read_field>            ; 调用 read_field(&foo, 4)，返回值在 AX = 0xe01a
    117f:   cwde                                ; ★ 将 16 位 AX (0xe01a) 符号扩展到 32 位 EAX = 0xffffe01a (-8166)！
    1180:   leave
    1181:   ret
```

### 重点对比：如果这段代码跑在 Windows x64（MSVC）上会有什么不同？

1. **传参寄存器与影子空间（Shadow Space）完全不同**：
   - 在 **Linux System V AMD64** 下，前 6 个整数/指针参数依次走 `RDI, RSI, RDX, RCX, R8, R9`（所以 `main` 用 `rdi = &foo`、`esi = 4`，调用前无需额外影子空间）。
   - 在 **Windows x64** 下，前 4 个整数/指针参数依次走 **`RCX, RDX, R8, R9`**（所以调用前变成 `lea rcx, [rsp+...]` 和 `mov edx, 4`），并且调用者 `main` 必须在自己的栈顶额外预留 **32 字节（`0x20`）Shadow Space** 供 `read_field` 备份寄存器参数！
2. **第 21 课（`StructLocalVariable.c Explanation 2`）前瞻**：
   - 在 OST2 原课使用的 Visual Studio MSVC `/Od` 未优化模式中，即使下标是常量 `foo.b[1]` 与 `foo.b[4]`，MSVC 也常常**不做常量折叠**，而是显式生成类似 `imul rax, rax, 1`（或 `2*1`、`2*4`）再用 SIB 形式 `[rsp + rax + ...]` 访问元素！这恰好把第 17–18 课的数组索引套路和本课的结构体偏移融为一体——下一课（第 21 课）将继续深化编译器差异与无源码结构体逆向还原技巧。

> [!TIP]
> **逆向视角衔接：反汇编里的“黄金识别公式” `[reg1 + reg2*2 + 0x4]`**
> 当你在反汇编或调试器里撞见 `movzx eax, WORD PTR [rax+rdx*2+0x4]` 这样同时具备 **基址 + 变址×比例 + 正位移** 的指令时，脑中应瞬间弹出完整的 C 类型推导链：`rax` 是一个结构体指针（`struct *`），该结构体在 `+0x4` 偏移处内嵌了一个元素大小为 `2` 字节的数组（`short[]` 或 `uint16_t[]`），而 `rdx` 是动态下标 `idx`！同时，前一条 `lea rax, [rbp-0x20]` 则直接暴露了调用者栈上局部结构体的精确起始位置。

---

## 课后动手小练习

### 练习 1：逆向还原神秘栈结构体（从纯汇编反推 C 代码）

你在分析一个无符号 Linux x86-64 二进制文件时，在一个函数内部看到下面 7 条 Intel 语法汇编指令：

```asm
sub    rsp, 0x20
mov    BYTE PTR  [rbp-0x20], 0x41
mov    DWORD PTR [rbp-0x1c], 0x11223344
mov    WORD PTR  [rbp-0x18], 0x5566
movabs rax, 0x0102030405060708
mov    QWORD PTR [rbp-0x08], rax
lea    rdi, [rbp-0x20]
```

已知 `[rbp-0x20]` 是一个局部结构体 `s` 的首地址，且 `s` 总大小不超过 32 字节。请推断：
1. 列出你能直接观察到的每个字段相对于 `&s` 的偏移量与字节宽度。
2. 指出这中间哪里出现了疑似**结构体对齐填充（Padding）**，哪里可能还藏着一个未完全赋值的数组或相邻成员？试写出一个与该汇编布局完全兼容的 C `struct` 定义。

<details><summary>点击查看参考答案与解析</summary>

1. **换算各字段相对 `&s`（`rbp - 0x20`）的偏移与宽度**：
   - `[rbp-0x20]` → 偏移 **`+0x00`**，`BYTE PTR`（**1 字节**，`char`），写入 `'A'` (`0x41`)
   - `[rbp-0x1c]` → 偏移 **`+0x04`**，`DWORD PTR`（**4 字节**，`int`），写入 `0x11223344`
   - `[rbp-0x18]` → 偏移 **`+0x08`**，`WORD PTR`（**2 字节**，`short`），写入 `0x5566`
   - `[rbp-0x08]` → 偏移 **`+0x18`**，`QWORD PTR`（**8 字节**，`long long` 或 64 位指针），写入 `0x0102030405060708`

2. **分析空洞与还原结构体**：
   - **`+0x01` ~ `+0x03`（3 字节空白）**：紧跟 1 字节 `char` 后出现 4 字节对齐的 `int`，极大概率是编译器自动插入的 **3 字节对齐填充（Padding）**。
   - **`+0x0a` ~ `+0x17`（14 字节空白）**：在 `+0x08` 写入 2 字节 `short` 后，直到 `+0x18` 才出现 8 字节成员。因为距离下一个 8 字节边界（`+0x10`）只需 6 字节填充，不可能无缘无故空出 14 字节！这说明 `+0x08` 处很可能是一个长度在 5~8 个元素之间的 `short` 数组（例如 `short b[5]` 占 `+0x08..+0x11` 共 10 字节，再加 `+0x12..+0x17` 共 6 字节填充），或者后面还跟着其他本函数未读写的成员。
   - **一种完全匹配该反汇编的 C 结构体定义**（正好是第 19 课的 `struct_padded_t`）：
     ```c
     typedef struct recovered_struct {
         char tag;       // +0x00 (1B) + 3B padding
         int a;          // +0x04 (4B)
         short b[5];     // +0x08 (10B, 本函数仅初始化了 b[0]) + 6B padding
         long long c;    // +0x18 (8B)
     } recovered_struct_t; // sizeof = 32 (0x20)
     ```

</details>

---

### 练习 2：寄存器高位清零与标志位对比推演（`add eax, edx` vs `add ax, dx`）

假设在执行加法前，两个 64 位寄存器的初始值分别为：
- `RAX = 0x11223344_00008000`
- `RDX = 0x55667788_00008000`

请分别写出执行以下两条不同位宽指令后，`RAX` 的完整 64 位十六进制值，以及四大核心标志位 **`CF`、`ZF`、`SF`、`OF`** 的值：
1. 执行 `add eax, edx`（32 位加法）
2. 执行 `add ax, dx`（16 位加法）

<details><summary>点击查看参考答案与解析</summary>

1. **执行 32 位 `add eax, edx`**：
   - 计算：`0x00008000 + 0x00008000 = 0x00010000`。
   - **关键规则**：向 32 位 `EAX` 写入会自动将 `RAX` 高 32 位清零！
   - `RAX` = **`0x00000000_00010000`**
   - 标志位（按 32 位结果 `0x00010000` 判断）：
     - `CF = 0`（无 32 位无符号进位）
     - `ZF = 0`（结果非零）
     - `SF = 0`（Bit 31 为 `0`）
     - `OF = 0`（两个 32 位正数 `+32768 + +32768 = +65536`，未超出 32 位有符号上限）

2. **执行 16 位 `add ax, dx`**：
   - 计算：`0x8000 + 0x8000 = 0x10000`，截断为 16 位结果 `AX = 0x0000`（并向第 16 位产生进位 `1`）。
   - **关键规则**：向 16 位 `AX` 写入**不会影响高 48 位**，`0x11223344_0000` 原样保留！
   - `RAX` = **`0x11223344_00000000`**
   - 标志位（按 16 位运算结果 `0x0000` 判断）：
     - **`CF = 1`**（无符号 `32768 + 32768 = 65536` 产生 16 位进位）
     - **`ZF = 1`**（16 位结果 `AX == 0x0000`！）
     - **`SF = 0`**（Bit 15 为 `0`）
     - **`OF = 1`**（在 16 位有符号视角下，`0x8000` 是 `-32768`，两个负数相加得到 `0`（正/非负），发生有符号溢出！）

> 对比这两条指令可以深刻体会：**操作数宽度不仅决定是否清零 64 位寄存器高半部分，更直接决定 `CF/ZF/SF/OF` 的全部判定结果！**

</details>

---

### 练习 3：跨调用约定翻译（Linux System V AMD64 → Windows x64）

在第 5 节的 `StructDynamic.c` 中，Linux System V AMD64 下调用 `read_field(&foo, 4)` 的核心片段如下：

```asm
; Linux System V AMD64 调用点
lea    rax, [rbp-0x20]
mov    esi, 0x4
mov    rdi, rax
call   read_field
```

请将这段**调用点汇编**改写为符合 **Windows x64 调用约定**（假设已建立栈帧且 `&foo` 仍在 `[rbp-0x20]`，且调用前后栈对齐合规）的 Intel 语法汇编，并说明在 `read_field` 入口处两个参数分别位于哪两个寄存器。

<details><summary>点击查看参考答案与解析</summary>

在 **Windows x64 调用约定**中：
1. 第 1 个整数/指针参数必须走 **`RCX`**，第 2 个参数必须走 **`RDX`**（32 位 `int` 用 `EDX`）。
2. 调用者（`main`）在 `call` 之前必须在栈顶预留至少 **32 字节（`0x20`）的 Shadow Space（Home Space）**，并在调用后视栈帧策略维护好 16 字节对齐（通常在函数序言一次性 `sub rsp, ...` 预留，或在调用点前后对称 `sub rsp, 0x20` / `add rsp, 0x20`）。

等价的 Windows x64 调用点示例：

```asm
; Windows x64 调用点（假设当前 RSP 已满足 16 字节对齐）
sub    rsp, 0x20          ; 预留 32 字节 Shadow Space（维持 16 字节对齐）
mov    edx, 0x4           ; 第 2 参 idx = 4 放入 EDX（零扩展至 RDX）
lea    rcx, [rbp-0x20]    ; 第 1 参 &foo 放入 RCX
call   read_field         ; 返回值同样通过 AX 传回
add    rsp, 0x20          ; 回收 Shadow Space
```

在 `read_field` 入口处：
- 第 1 参 `mystruct_t *p` 位于 **`RCX`**；
- 第 2 参 `int idx` 位于 **`EDX`**（`RDX` 低 32 位）；
- 如果 `read_field` 需要把这两个参数备份到栈上，它可以直接写入调用者为它预留的 Shadow Space（即进入函数未调整 `RSP` 时的 `[rsp+0x08]` 和 `[rsp+0x10]`，`[rsp+0x00]` 为返回地址）。

</details>

<!-- NEXT_STEP_NAV_START -->
---

> ⬅️ 上一课：[结构体局部变量导入与内存布局预测](./19-local-variables-structlocalvariable-c-intro-architecture-1.md) ｜ 📖 [本课目录](./README.md) ｜ ➡️ 下一课：[结构体局部变量的进阶拆解——栈重排禁忌、编译器优化差异与按值返回](./21-local-variables-structlocalvariable-c-explanation-2-archit.md)
