# 第 53 课：ArrayLocalVariable2.c 逐行反汇编详解——REP STOS 全零初始化、指令级追踪与双平台 ABI 差异（Cool Instructions: REP STOS: ArrayLocalVariable2.c Explanation）

> 📍 **当前位置**：[首页](../../README.md) › [🧭 通关向导](../../LEARNING-PATH.md) › [阶段 2](../README.md) › [2.1 x86-64 汇编主课（OST2 Arch1001）](./README.md) › 第 53 / 69 课

> | 项目 | 内容 |
> | :--- | :--- |
> | **所属阶段** | [阶段 2：汇编入门（x86-64 主线 & ARM 选修）](../README.md) |
> | **所属课程** | [2.1 x86-64 汇编主课 — OST2 Architecture 1001](./README.md)（第 53 / 69 课） |
> | **原视频 / 课程直达** | [Cool Instructions: REP STOS: ArrayLocalVariable2.c Explanation - Architecture 1001: x86-64 Assembly](https://www.youtube.com/watch?v=MMa0XQskDRQ&list=PLUFkSN0XLZ-m9B0DhHjkXd8foIMuZO1Gd&index=53) ｜ [OST2 官网课程页](https://ost2.fyi/Arch1001) |
> | **时长 / 章节范围** | `1:57`（OST2 Arch1001 `Cool Instructions` 模块第 2 节：`REP STOS` 在 `ArrayLocalVariable2.c` 中的完整反汇编精讲） |
> | **前置知识** | 第 17–18 课（`ArrayLocalVariable.c` 栈帧布局与数组下标寻址）、第 27 课（Windows x64 与 System V AMD64 调用约定）、第 52 课（`REP` 前缀与 `STOS` 指令语法导学） |
> | **资料溯源与严谨度** | 基于本集原视频元数据与对应核心逆向技术原理编写，原样本逐帧细节与偏移请对照原视频；本文全部可复现 C 代码、Intel/AT&T 双语法反汇编、双平台 ABI（`sysv_abi`/`ms_abi`）对照以及 GDB 逐轮单步寄存器/内存快照均在 Ubuntu Linux x86-64 `gcc 13.3.0` 与 `gdb 15.0.50` 环境下实测验证，并同步剖析 OST2 课程所使用的 Windows MSVC x64 `/Od` 编译形态。 |

---

## 本节学习目标

完成本课学习并跟着 GDB 亲手跑完 `REP STOS` 的逐轮单步追踪后，你应当能够做到：

1. **吃透 C 局部数组初始化 `= {0}` 的底层编译形态**：解释为什么仅仅多写了一个 `= {0}`，编译器就会生成批量清零代码（小数组展开为 `mov`/SSE 指令，大数组或 MSVC `/Od` 场景直接生成 `REP STOS` 硬件循环），并掌握“部分初始化（Partial Initialization）”的自动补零语义。
2. **逐行读懂 `ArrayLocalVariable2.c` 的 Intel 与 AT&T 反汇编**：能够准确识别 `REP STOS` 的“三要素准备动作”（目标地址 `RDI`、填充值 `RAX/EAX/AL`、重复次数 `RCX/ECX`），解释反汇编中 `es:[rdi]` 段的 64 位历史遗留含义，并准确区分 Intel 与 AT&T 写法。
3. **追踪 `REP STOS` 每一轮迭代的寄存器、内存与标志位精确变化**：用 GDB 实证 `si` 单步时 `RIP` 停留在原位、`RDI` 按宽度递增、`RCX` 递减至 `0` 的硬件循环行为，**牢记 `REP STOS` 读取方向标志 `DF` 但绝不修改 `ZF/SF/CF/OF/PF` 等任何算术标志位**。
4. **辨别双平台 ABI 与编译优化对 `REP STOS` 函数形态的影响**：通过 `ms_abi` 与 `sysv_abi` 实测，一眼看出 Windows x64 下因 `RDI` 为非易失寄存器（Callee-Saved）而多出的 `push rdi` 与栈对齐调整，并理解 `-Os`/`-O2` 常量折叠及现代 CPU 的 ERMS 硬件加速机制。

---

## 核心英文术语对照表

| 英文术语 | 中文含义 | 本课核心理解 |
| :--- | :--- | :--- |
| **`REP` Prefix (`0xF3`)** | 重复指令前缀 | 机器码首字节 `0xF3`，令后随的字符串指令以 `RCX` 为计数器在硬件层自动循环直至 `RCX == 0` |
| **`STOS` (`STOSB/W/D/Q`)** | 串存储指令 | Store String：把累加器 `AL/AX/EAX/RAX` 中的值写入 `[RDI]`，并按 `DF` 自动增减 `RDI`（1/2/4/8 字节） |
| **Zero-Initialization** | 零初始化 | C 语法 `short b[6] = {0};` 要求将局部数组全部元素清零，消除栈上旧数据残留 |
| **Partial Initialization** | 部分初始化 | C 标准规定：聚合初始化器若只提供前 `k` 个值（如 `{5, 10}`），其余元素必须由编译器自动补 `0` |
| **Direction Flag (`DF`)** | 方向标志位 | `RFLAGS` 第 10 位（`0x400`）；`DF=0`（ABI 默认）时 `RDI` 向高地址递增，`DF=1` 时向低地址递减 |
| **Hardware Loop** | 硬件内建循环 | CPU 微码在单条 `rep stos` 指令内部完成的隐式循环，不依赖 `cmp`+`jne` 分支指令 |
| **Callee-Saved `RDI`** | 被调者保存 `RDI` | Windows x64 ABI 规定 `RDI` 为非易失寄存器，函数若用 `rep stos` 修改 `RDI` 必须先 `push rdi` 保存 |
| **Caller-Saved `RDI`** | 调用者保存 `RDI` | Linux System V AMD64 ABI 规定 `RDI` 是第 1 整数参数（易失），函数用 `rep stos` 改写 `RDI` 无需保存 |
| **32-to-64 Zero-Extension** | 32 位写入高 32 位清零 | x86-64 铁律：`mov eax, 0` / `xor eax, eax` 与 `mov ecx, 0x10` 会自动将 `RAX`/`RCX` 高 32 位清零 |
| **`ES` Segment Override** | `ES` 段寄存器前缀 | 反汇编 `es:[rdi]` 是 16/32 位时代的遗留记号；在 64 位长模式下 `ES` 基址恒为 `0`，等价于 `[rdi]` |
| **Trap Flag (`TF`) Single-Step** | 单步陷阱中断 | GDB 执行 `si` 时每完成 `rep stos` 的**一轮迭代**即暂停一次，`RIP` 仍指向 `rep stos` 本身 |
| **ERMS** | 增强型快速串操作 | Enhanced `REP MOVSB/STOSB`：现代 Intel/AMD CPU 在微架构层把 `rep stosb` 自动放大为缓存行级高速填充 |

---

## 一、从 `ArrayLocalVariable.c` 到 `ArrayLocalVariable2.c`：多了一个 `= {0}`，汇编世界发生了什么？

回顾第 17–18 课的 `ArrayLocalVariable.c`：当时我们声明了未初始化的局部数组 `short b[6];`，编译器只做了 `sub rsp, 0x20` 预留栈空间，**没有往数组里写哪怕一个字节的初始值**——只要你的 C 代码不主动覆盖 `b[0]`、`b[2]`、`b[3]`，里面躺着的就是上一个函数调用退栈后留下的“随机脏数据（Stack Garbage）”。

在第 52 课导入、本课（第 53 课）精讲的 `ArrayLocalVariable2.c` 中，核心变化只有短短几个字符——给局部数组加上了初始化器 `= {0}`：

```c
// OST2 Arch1001 ArrayLocalVariable2.c 核心结构回顾
short main(void) {
    int a;
    short b[6] = {0};   // ★ 关键变化：仅靠 "= {0}" 要求将全部 6 个 short (12 字节) 清零！
    a = 0x100d;
    b[1] = (short)a;
    return b[1];
}
```

### 1. C 语言标准的隐式清零契约

许多初学者以为 `short b[6] = {0};` 只是把 `b[0]` 赋为 `0`。**大错特错！** 根据 ISO C99/C11 聚合初始化规则（Aggregate Initialization）：

- 只要你为局部数组写了花括号初始化列表（哪怕里面只写了 1 个元素），**所有未在列表中显式写出的剩余元素，编译器都必须保证在运行期将其初始化为 `0`**。
- 例如：
  - `short b[6] = {0};` ⇒ `b[0] = 0`，且 `b[1..5]` 全部自动补 `0`（总计清零 12 字节）。
  - `short b[6] = {5, 10};` ⇒ `b[0] = 5, b[1] = 10`，且 `b[2..5]` 全部自动补 `0`（剩余 8 字节清零）。

### 2. 编译器面对 `= {0}` 时的四种生成策略

既然要在函数一开头就把一片连续栈内存刷成 `0`，编译器绝不会傻傻地写 64 条 `mov WORD PTR [rbp-xx], 0`（代码体积会瞬间爆炸）。它会根据**数组字节大小、目标平台、优化级别与编译器家族**自动选择最优策略：

```mermaid
flowchart TD
    A["C 源码声明局部数组初始化 b[N] = {0}"] --> B{"是否开启 Release 优化 (-O2 / /O2)?"}
    B -- "是且结果编译期可确定" --> C["常量折叠: 整个数组被消除, 直接 mov eax, imm"]
    B -- "否 (-O0 / /Od) 或数组不可消除" --> D{"编译器类型与数组字节长度"}
    D -- "GCC/Clang 小数组 (如 12 字节)" --> E["展开为少量定宽写零: mov QWORD/DWORD PTR ..., 0"]
    D -- "GCC/Clang 中等数组 (如 32-64 字节)" --> F["SIMD 向量清零: pxor xmm0, xmm0 + 多条 movaps"]
    D -- "MSVC /Od 或 GCC 大数组 (如 >=128 字节)" --> G["硬件串填充循环: 设置 RDI/RAX/RCX + REP STOS"]
```

这正是为什么你在看不同编译器反汇编同一份 `ArrayLocalVariable2.c` 时会发现有趣差异的根本原因：

- 在 **OST2 原课使用的 Visual Studio（MSVC x64 `/Od`）** 中，即便 `short b[6] = {0}` 只有 12 字节，MSVC 也非常喜欢将其拆成“先显式写 `b[0] = 0`，再用 `rep stos byte ptr [rdi]`（`rep stosb`）把剩余 10 字节刷零”。
- 在 **Linux GCC 13 `-O0`** 中，12 字节会被直接展开成两条 `mov`（8 字节 + 4 字节）；而当数组增大到 `short b[64] = {0}`（128 字节 = `0x80`）时，**GCC 13 `-O0` 会原生生成最经典的 `rep stos QWORD PTR es:[rdi], rax`（`rep stosq`）**！

下面我们把两种尺寸、部分初始化以及 GCC/MSVC 双平台形态全部放在显微镜下逐行拆解！

---

## 二、`ArrayLocalVariable2.c` 逐行反汇编拆解：GCC 实测（Intel & AT&T）与 MSVC 对照

### 1. 完整可复现实验代码

把下面这份包含三个对照函数（紧凑 12 字节版、原生触发 `REP STOSQ` 的 128 字节版、部分初始化版）的 C 代码保存到 `/tmp/array_local2.c`：

```c
#include <stdio.h>
#include <stdint.h>

// 实验 1：与 OST2 Arch1001 ArrayLocalVariable2.c 完全同型的紧凑版（6 × 2 = 12 字节）
short array_local2_small(void) {
    int a;
    short b[6] = {0};               // 12 字节局部数组全零初始化
    a = 0x100d;                     // 十六进制魔数 0x100d (= 4109)
    b[1] = (short)a;                // 截断写入 b[1]
    return b[1];                    // 返回 0x100d
}

// 实验 2：放大为 64 个 short（128 字节 = 0x80），在 Linux GCC 13 -O0 下原生触发 REP STOSQ！
short array_local2_rep(void) {
    int a;
    short b[64] = {0};              // 128 字节全零初始化 -> GCC 生成 rep stosq
    a = 0x100d;
    b[1] = (short)a;
    b[63] = (short)(b[0] + b[1]);   // 故意读取未单独赋值的 b[0]（依赖 REP STOS 清零后的 0）
    return b[63];                   // 0 + 0x100d = 0x100d
}

// 实验 3：部分初始化对照（只显式写前 2 项，后 4 项由编译器自动补 0）
__attribute__((noinline))
short sum_partial(const short *arr, size_t n) {
    short s = 0;
    for (size_t i = 0; i < n; i++) s += arr[i];
    return s;
}

short array_local2_partial(void) {
    short b[6] = {0x0005, 0x000a};  // b[0]=5, b[1]=10, b[2..5]=0
    return sum_partial(b, 6);
}

int main(void) {
    printf("small   = 0x%04hx (%hd)\n", array_local2_small(), array_local2_small());
    printf("rep     = 0x%04hx (%hd)\n", array_local2_rep(), array_local2_rep());
    printf("partial = 0x%04hx (%hd)\n", array_local2_partial(), array_local2_partial());
    return 0;
}
```

使用以下命令在 Linux x86-64 编译运行并导出 Intel / AT&T 反汇编（关闭栈保护与 Red Zone，让栈帧结构最清晰）：

```bash
gcc -O0 -fno-stack-protector -mno-red-zone -g /tmp/array_local2.c -o /tmp/array_local2_o0
/tmp/array_local2_o0
objdump -d -M intel /tmp/array_local2_o0 | awk '/<array_local2_small>:/,/^$/'
objdump -d -M intel /tmp/array_local2_o0 | awk '/<array_local2_rep>:/,/^$/'
```

**实测运行输出**：

```text
small   = 0x100d (4109)
rep     = 0x100d (4109)
partial = 0x000f (15)
```

### 2. GCC `-O0` 实测反汇编（一）：12 字节展开形态 `array_local2_small`

```nasm
0000000000001149 <array_local2_small>:
    ; === 函数序言 ===
    1149:  f3 0f 1e fa            endbr64                              ; Intel CET 间接分支保护
    114d:  55                     push   rbp                           ; 保存旧帧指针
    114e:  48 89 e5               mov    rbp, rsp                      ; 建立当前栈帧基址
    1151:  48 83 ec 10            sub    rsp, 0x10                     ; 分配 16 字节栈槽（12B 数组 + 4B 变量 a）

    ; === C: short b[6] = {0};（GCC 对 12 字节直接用 8B + 4B 两条写零指令展开） ===
    1155:  48 c7 45 f0 00 00 00   mov    QWORD PTR [rbp-0x10], 0x0     ; 清零 b[0..3]（[rbp-0x10 .. rbp-0x09], 8 字节）
    115c:  00
    115d:  c7 45 f8 00 00 00 00   mov    DWORD PTR [rbp-0x8], 0x0      ; 清零 b[4..5]（[rbp-0x08 .. rbp-0x05], 4 字节）

    ; === C: a = 0x100d; b[1] = (short)a; return b[1]; ===
    1164:  c7 45 fc 0d 10 00 00   mov    DWORD PTR [rbp-0x4], 0x100d   ; a = 0x100d（位于 [rbp-0x04]）
    116b:  8b 45 fc               mov    eax, DWORD PTR [rbp-0x4]      ; EAX = 0x0000100d（高 32 位清零）
    116e:  66 89 45 f2            mov    WORD PTR [rbp-0xe], ax        ; b[1] = AX = 0x100d（rbp-0x10 + 1*2 = rbp-0x0e）
    1172:  0f b7 45 f2            movzx  eax, WORD PTR [rbp-0xe]       ; 零扩展装载 b[1] 作为 16 位返回值
    1176:  c9                     leave                                ; 等价于 mov rsp, rbp; pop rbp
    1177:  c3                     ret                                  ; 返回调用方
```

### 3. GCC `-O0` 实测反汇编（二）：原生 `REP STOSQ` 完整逐行解析 `array_local2_rep`

当局部数组扩大到 `short b[64] = {0}`（128 字节）时，GCC 13 `-O0` 不再逐条展开 `mov`，而是果断生成了本课主角 **`REP STOSQ`**！请逐字节细读每一条指令：

```nasm
0000000000001178 <array_local2_rep>:
    ; === 函数序言 ===
    1178:  f3 0f 1e fa            endbr64                              ; CET 落地标记
    117c:  55                     push   rbp                           ; 保存调用者 RBP
    117d:  48 89 e5               mov    rbp, rsp                      ; RBP = RSP
    1180:  48 81 ec 90 00 00 00   sub    rsp, 0x90                     ; 开辟 144 字节局部栈帧（128B 数组 + 4B a + 12B 对齐间隙）

    ; === ★ 核心段：C: short b[64] = {0}; 的 REP STOS 三要素准备与执行 ===
    1187:  48 8d 95 70 ff ff ff   lea    rdx, [rbp-0x90]               ; [要素1-准备] 计算数组首地址 &b[0] = rbp - 0x90
    118e:  b8 00 00 00 00         mov    eax, 0x0                      ; [要素2-填值] EAX = 0 -> 触发 32->64 自动零扩展，整个 RAX = 0!
    1193:  b9 10 00 00 00         mov    ecx, 0x10                     ; [要素3-计数] ECX = 0x10 (16) -> RCX = 16（16 × 8B = 128B!）
    1198:  48 89 d7               mov    rdi, rdx                      ; [要素1-就位] RDI = &b[0]（STOS 隐式写死的唯一目标指针寄存器）
    119b:  f3 48 ab               rep stos QWORD PTR es:[rdi], rax     ; ★ 硬件循环：重复 16 次把 8 字节 RAX(0) 写入 [RDI]，每次 RDI+=8, RCX-=1!

    ; === C: a = 0x100d; ===
    119e:  c7 45 fc 0d 10 00 00   mov    DWORD PTR [rbp-0x4], 0x100d   ; a = 0x100d（紧贴 saved RBP 下方 4 字节）

    ; === C: b[1] = (short)a; ===
    11a5:  8b 45 fc               mov    eax, DWORD PTR [rbp-0x4]      ; EAX = a = 0x0000100d
    11a8:  66 89 85 72 ff ff ff   mov    WORD PTR [rbp-0x8e], ax       ; 写 2 字节到 &b[1] = (rbp - 0x90) + 2 = rbp - 0x8e

    ; === C: b[63] = (short)(b[0] + b[1]); ===
    11af:  0f b7 85 70 ff ff ff   movzx  eax, WORD PTR [rbp-0x90]      ; 读取 b[0]（得益于 rep stosq，确定为 0x0000!）
    11b6:  89 c2                  mov    edx, eax                      ; 暂存到 EDX = 0
    11b8:  0f b7 85 72 ff ff ff   movzx  eax, WORD PTR [rbp-0x8e]      ; 读取 b[1] = 0x100d
    11bf:  01 d0                  add    eax, edx                      ; EAX = 0x100d + 0 = 0x100d
    11c1:  66 89 45 ee            mov    WORD PTR [rbp-0x12], ax       ; 写入 &b[63] = (rbp - 0x90) + 63*2 = rbp - 0x12

    ; === C: return b[63]; ===
    11c5:  0f b7 45 ee            movzx  eax, WORD PTR [rbp-0x12]      ; 装入返回寄存器 EAX = 0x0000100d
    11c9:  c9                     leave                                ; 恢复 RSP 与 RBP
    11ca:  c3                     ret                                  ; 返回
```

**仔细观察地址 `119b` 的 3 字节机器码 `f3 48 ab`**：

- `f3`：`REP` 重复前缀；
- `48`：`REX.W` 前缀，将原本 32 位的 `STOSD`（`ab`）提升为 64 位的 **`STOSQ`**；
- `ab`：`STOSW/STOSD/STOSQ` 基础操作码（注意若改为 `rep stosd`，则省掉 `48`，仅占 2 字节 `f3 ab`；若为 `rep stosb`，则是 2 字节 `f3 aa`）。

> 补充验证：如果你把同一份代码加上 `-mno-sse -mstringop-strategy=rep_byte` 编译，GCC 13 会把 `array_local2_rep` 的清零指令切换为 32 位版本——`mov ecx, 0x20`（32 次）+ `f3 ab: rep stos DWORD PTR es:[rdi], eax`（`32 × 4 = 128` 字节），总填充字节数纹丝不动！

### 4. Intel 语法 vs. AT&T 语法关键对照

在 Linux `objdump -d`（未加 `-M intel`）或 GDB 默认视图中，上述核心序列会以 **AT&T 语法**出现，注意**操作数顺序完全相反**且带有 `%`、`$` 符号：

| 逻辑动作 | Intel 语法（OST2 / IDA / x64dbg 主流） | AT&T 语法（GNU `as` / `objdump` 默认） |
| :--- | :--- | :--- |
| 计算数组首地址 | `lea rdx, [rbp-0x90]` | `lea -0x90(%rbp), %rdx` |
| 填充值清零 | `mov eax, 0x0` | `mov $0x0, %eax` |
| 设置循环次数 16 | `mov ecx, 0x10` | `mov $0x10, %ecx` |
| 设置目标指针 | `mov rdi, rdx` | `mov %rdx, %rdi` |
| **硬件重复存储 8 字节** | **`rep stos QWORD PTR es:[rdi], rax`** | **`rep stos %rax, %es:(%rdi)`** |
| 写入 `b[1]` | `mov WORD PTR [rbp-0x8e], ax` | `mov %ax, -0x8e(%rbp)` |

### 5. 与 OST2 原课 Visual Studio（MSVC x64 `/Od`）形态对比

OST2 Arch1001 视频演示采用的是 Windows 平台 Visual Studio（MSVC x64）。对于 `short b[6] = {0};`（12 字节），MSVC `/Od` 下最典型的编译器惯用法与 GCC 的“两条 `mov`”略有不同，它通常会先显式写出花括号里的第 1 项，再把剩余部分打包交给 `rep stosb`（下列为 MSVC `/Od` 典型教学形态，原视频精确帧偏移请对照原视频）：

```nasm
; === MSVC x64 /Od 对 "short b[6] = {0};" 的典型生成形态 ===
xor    eax, eax                   ; EAX = 0（2 字节清零惯用法，同时将 AL 置 0）
mov    WORD PTR [rsp+0x20], ax    ; 先把花括号中显式写的 b[0] 填成 0（占 2 字节）
lea    rdi, [rsp+0x22]            ; RDI = &b[1]（紧跟在 b[0] 后面的剩余 10 字节起始地址）
mov    ecx, 0xa                   ; ECX = 10（剩余 5 个 short = 10 字节！）
rep    stos BYTE PTR [rdi]        ; 逐字节循环 10 次把 AL(0) 写入 [RDI]，每次 RDI+=1, RCX-=1
```

看懂了吗？无论是 GCC 13 的 `rep stos QWORD PTR es:[rdi], rax`（`16 × 8 = 128B`），还是 MSVC `/Od` 的 `rep stos BYTE PTR [rdi]`（`10 × 1 = 10B`），背后的**核心公式永远只有一条**：

```text
总清零字节数 = RCX 初始值 × 单次写入宽度（B=1 / W=2 / D=4 / Q=8）
起始写入地址 = RDI 初始值（前提：方向标志 DF == 0）
写入目标区间 = [RDI_init,  RDI_init + RCX_init * width - 1]
循环结束状态 = RCX == 0，且 RDI == RDI_init + RCX_init * width（指向缓冲区末尾之后第 1 个字节！）
```

> [!TIP]
> **逆向视角衔接：在 IDA / Ghidra 中识别 `REP STOS` 与消除对 `es:` 的恐惧**
> 1. **为什么反汇编总显示 `es:[rdi]`？** 在 16 位 8086 和 32 位保护模式下，`STOS` 规范硬性绑定 `ES:DI` / `ES:EDI` 段；进入 64 位长模式（Long Mode）后，CPU 强制把 `CS/DS/ES/SS` 四个段的基地址视为 **`0`**，因此 `es:[rdi]` 实际访问的就是平坦虚拟地址 `[rdi]`，逆向时直接忽略 `es:` 即可。
> 2. **反编译器如何还原它？** IDA Hex-Rays 与 Ghidra 反编译器看到“装载地址到 `RDI` + 常数到 `RAX` + 计数到 `RCX` + `rep stos`”这个经典四件套时，通常会直接将其提升为 **`memset(buf, 0, 0x80)`**！当你以后在反编译伪代码里看见函数开头莫名出现 `memset(v4, 0, sizeof(v4))`，别以为原作者真的调了 `<string.h>` 的 `memset`——那大概率只是源码里写了 `short b[64] = {0};`！

---

## 三、指令级微架构状态推演：ASCII 栈帧图与 GDB 逐轮单步实测

为了让 `rep stosq` 的“清脏数据”效果肉眼可见，我们在 `/tmp/array_local2_demo.c` 里先定义一个 `pollute_stack()` 函数，提前把即将被 `array_local2_rep()` 复用的栈空间涂满魔数 `0xdeadbeefcafebabe`，随后再调用 `array_local2_rep()` 观察 `rep stosq` 如何像推土机一样一格一格把脏内存铲平为 `0`！

### 1. 带“脏栈污染”的可复现 GDB 实验代码

```c
#include <stdio.h>
#include <stdint.h>

// 先故意把下方栈帧涂满魔数，模拟真实程序运行后残留的旧栈垃圾
__attribute__((noinline))
void pollute_stack(void) {
    volatile uint64_t trash[32];
    for (int i = 0; i < 32; i++) {
        trash[i] = 0xdeadbeefcafebabeULL;
    }
}

__attribute__((noinline))
short array_local2_rep(void) {
    int a;
    short b[64] = {0};              // 128 字节 (0x80) 全零初始化 -> 触发 REP STOSQ
    a = 0x100d;
    b[1] = (short)a;
    b[63] = (short)(b[0] + b[1]);   // 依赖 REP STOS 清零的 b[0] == 0
    return b[63];
}

int main(void) {
    pollute_stack();
    short res = array_local2_rep();
    printf("ArrayLocalVariable2 result = 0x%04hx (%hd)\n", res, res);
    return 0;
}
```

编译并在 GDB 中打临时断点（**注意使用 `tb` 而非 `b`，原因见下文避坑指南！**）：

```bash
gcc -O0 -fno-stack-protector -mno-red-zone -g /tmp/array_local2_demo.c -o /tmp/array_local2_demo
gdb -q /tmp/array_local2_demo
```

在 GDB 交互界面中依次执行：

```gdb
set disassembly-flavor intel
tb *array_local2_rep+35            # 停在 rep stos QWORD PTR es:[rdi], rax 执行前
run
info registers rbp rdi rcx rax eflags
x/4gx $rbp-0x90                    # 查看 b[0..15] 清零前的脏数据
si                                 # ★ 只执行 1 次指令单步！观察 RIP/RDI/RCX/内存变化
info registers rbp rdi rcx rax eflags
x/4gx $rbp-0x90
si                                 # 再执行 1 次 si，观察第 2 轮迭代
info registers rbp rdi rcx rax eflags
x/4gx $rbp-0x90
tb *array_local2_rep+38            # 在 rep stosq 紧接着的下一条指令下临时断点
c                                  # 一次性跑完剩下 14 轮循环！
info registers rbp rdi rcx rax eflags
x/4gx $rbp-0x90
x/4gx $rbp-0x20                    # 核对数组末端与紧邻未清零区域
ni 3                               # 步过 a = 0x100d 与 b[1] = (short)a
x/8hx $rbp-0x90                    # 按 16 位 short 查看 b[0..7]
```

### 2. 真实 GDB 实测输出摘录

```text
=== [状态 0] 执行 rep stosq 之前 (iter 0/16) ===
=> 0x5555555551a9 <array_local2_rep+35>: rep stos QWORD PTR es:[rdi],rax
rbp            0x7fffffffd160      0x7fffffffd160
rdi            0x7fffffffd0d0      140737488343248     <-- 指向 &b[0] = rbp - 0x90
rcx            0x10                16                  <-- 剩余迭代次数 = 16
rax            0x0                 0                   <-- 待填充的 64 位零值
eflags         0x202               [ IF ]              <-- DF(Bit 10)=0，正向向高地址填充
0x7fffffffd0d0: 0xdeadbeefcafebabe  0xdeadbeefcafebabe <-- 满屏脏数据！
0x7fffffffd0e0: 0xdeadbeefcafebabe  0xdeadbeefcafebabe

=== [状态 1] 执行 1 次 si 后 (iter 1/16，注意 RIP 仍在原地!) ===
=> 0x5555555551a9 <array_local2_rep+35>: rep stos QWORD PTR es:[rdi],rax
rbp            0x7fffffffd160      0x7fffffffd160
rdi            0x7fffffffd0d8      140737488343256     <-- RDI 自动 +8!
rcx            0xf                 15                  <-- RCX 自动 -1!
rax            0x0                 0
eflags         0x202               [ IF ]              <-- 标志位纹丝不动!
0x7fffffffd0d0: 0x0000000000000000  0xdeadbeefcafebabe <-- 第 1 个 QWORD (b[0..3]) 已清零!
0x7fffffffd0e0: 0xdeadbeefcafebabe  0xdeadbeefcafebabe

=== [状态 2] 再执行 1 次 si 后 (iter 2/16) ===
=> 0x5555555551a9 <array_local2_rep+35>: rep stos QWORD PTR es:[rdi],rax
rbp            0x7fffffffd160      0x7fffffffd160
rdi            0x7fffffffd0e0      140737488343264     <-- RDI 再 +8!
rcx            0xe                 14                  <-- RCX 再 -1!
rax            0x0                 0
eflags         0x202               [ IF ]
0x7fffffffd0d0: 0x0000000000000000  0x0000000000000000 <-- 前 16 字节 (b[0..7]) 已清零!
0x7fffffffd0e0: 0xdeadbeefcafebabe  0xdeadbeefcafebabe

=== [状态 3] rep stosq 全部 16 轮结束后 (iter 16/16) ===
=> 0x5555555551ac <array_local2_rep+38>: mov DWORD PTR [rbp-0x4],0x100d
rbp            0x7fffffffd160      0x7fffffffd160
rdi            0x7fffffffd150      140737488343376     <-- RDI = 0x7fffffffd0d0 + 0x80 = rbp - 0x10!
rcx            0x0                 0                   <-- RCX 归零，循环终止!
rax            0x0                 0
eflags         0x202               [ IF ]              <-- 注意：即使 RCX==0，ZF 依然为 0!
0x7fffffffd0d0: 0x0000000000000000  0x0000000000000000
0x7fffffffd0e0: 0x0000000000000000  0x0000000000000000
0x7fffffffd140: 0x0000000000000000  0x0000000000000000 <-- b[56..63] 全部归零
0x7fffffffd150: 0x0000000000000000  0x0000002000000000 <-- rbp-0x10..rbp-0x01 不在数组范围内!

=== [状态 4] 执行完 a = 0x100d 与 b[1] = (short)a 后 ===
=> 0x5555555551bd <array_local2_rep+55>: movzx eax,WORD PTR [rbp-0x90]
0x7fffffffd0d0: 0x0000  0x100d  0x0000  0x0000  0x0000  0x0000  0x0000  0x0000
                 b[0]    b[1]    b[2]    b[3]    b[4]    b[5]    b[6]    b[7]
0x7fffffffd15c: 0x0000100d  (局部变量 a 位于 rbp-0x4)
```

### 3. 精确栈帧布局与 `REP STOSQ` 执行前后状态对比图

下面这张 ASCII 图将 `array_local2_rep` 的 144 字节（`0x90`）栈帧与寄存器状态在 `rep stosq` **执行前 / 第 1 轮后 / 完成后** 的演变浓缩到同一视角：

```text
高地址 (High Address)
+------------------------+------------------------------------+------------------------------------+
| 栈地址 (相对 RBP)      | [状态 0] rep stosq 执行前          | [状态 3/4] rep stosq + 赋值完成    |
+------------------------+------------------------------------+------------------------------------+
| RBP + 0x08             | Return Address (返回 main)         | Return Address (不变)              |
| RBP + 0x00  <-- RBP    | Saved RBP (旧帧指针)               | Saved RBP (不变)                   |
+------------------------+------------------------------------+------------------------------------+
| RBP - 0x04  (0x...15c) | (旧栈残留: int a 未赋值)           | 0x0000100d  (int a = 0x100d)       |
| RBP - 0x10 .. -0x05    | (12 字节栈对齐间隙 Padding)        | 未被 rep stosq 触碰                |
+------------------------+------------------------------------+------------------------------------+
| RBP - 0x12  (0x...14e) | 0xdead (脏数据, b[63])             | 0x0000 -> 稍后写入 b[0]+b[1]=100d  |
| ...                    | ... 全部为 0xdeadbeefcafebabe ...  | ... 全部被推平为 0x0000 ...        |
| RBP - 0x80  (0x...0e0) | 0xdeadbeefcafebabe (b[8..11])      | 0x0000000000000000 (iter 3 清零)   |
| RBP - 0x88  (0x...0d8) | 0xdeadbeefcafebabe (b[4..7])       | 0x0000000000000000 (iter 2 清零)   |
| RBP - 0x8e  (0x...0d2) | 0xdead (脏数据, b[1])              | 0x100d  <-- b[1] = (short)a 覆写   |
| RBP - 0x90  <-- RSP    | 0xbeef (脏数据, b[0])              | 0x0000  <-- iter 1 清零, b[0]=0    |
+------------------------+------------------------------------+------------------------------------+
低地址 (Low Address)

寄存器与标志位逐轮快照对比：
+----------+--------------------+--------------------+--------------------+--------------------+
| 寄存器   | 状态 0 (iter 0/16) | 状态 1 (iter 1/16) | 状态 2 (iter 2/16) | 状态 3 (iter 16/16)|
+----------+--------------------+--------------------+--------------------+--------------------+
| RIP      | 0x...51a9 (原地)   | 0x...51a9 (仍在!)  | 0x...51a9 (仍在!)  | 0x...51ac (推进!)  |
| RDI      | 0x7fffffffd0d0     | 0x7fffffffd0d8(+8) | 0x7fffffffd0e0(+8) | 0x7fffffffd150     |
| RCX      | 0x0000000000000010 | 0x000000000000000f | 0x000000000000000e | 0x0000000000000000 |
| RAX      | 0x0000000000000000 | 0x0000000000000000 | 0x0000000000000000 | 0x0000000000000000 |
| RFLAGS   | 0x202 [ IF ] DF=0  | 0x202 [ IF ] (不变)| 0x202 [ IF ] (不变)| 0x202 [ IF ] (ZF=0)|
+----------+--------------------+--------------------+--------------------+--------------------+
```

> [!WARNING]
> **常见坑点与调试避坑指南（实战中 90% 的新手都踩过这 4 个坑！）**
> 1. **在 `rep stos` 上按 `si` 怎么“卡死了”？** 这不是卡死，而是 x86-64 硬件单步陷阱（Trap Flag）的标准行为：**单步 `si` 每次只跑一轮迭代**，`RIP` 故意停在原地址直到 `RCX` 减到 `0`！若 `RCX = 0x10000`，按 `si` 会按到怀疑人生——正确做法是在下一条指令设临时断点（GDB 用 `tb *next_addr; c`，或直接 `until *next_addr`；x64dbg 用 F4“运行到选定处”）。
> 2. **绝对不要在 `rep stos` 本身上留着永久软件断点再按 `c`！** 如果你用 `b *array_local2_rep+35` 下了永久断点，单步一次后再按 `c`（Continue），因为 `RIP` 还在原位且下一次迭代会重新取指，GDB 会**每一轮迭代都再次触发断点**！调试 `rep` 指令请务必用一次性断点 `tb`（Temporary Breakpoint）或先 `disable` 掉原断点。
> 3. **`RCX` 归零但 `ZF` 绝不会变 `1`！** 与 `sub rcx, 1` 或 `dec rcx` 不同，**`REP STOS` 不修改 `RFLAGS` 中的任何算术标志位（`ZF/SF/CF/OF/PF/AF` 全部保持原状）**。逆向打补丁或手写汇编时，千万不要在 `rep stos` 后面紧跟 `jz`/`jnz` 以为它在测试 `RCX`！
> 4. **如果进入 `rep stos` 时 `RCX == 0` 会怎样？** Intel 手册规定 `REP` 是“先判零再执行（While-Loop 语义，而非 Do-While）”：若 `RCX == 0`，则写入 0 字节、`RDI` 纹丝不动、直接跳过进入下一条指令，**不会**下溢成 `0xffffffffffffffff` 写爆内存！

---

## 四、双平台 ABI 深度对照：为什么 Windows x64 一用 `REP STOS` 就会多出 `push rdi`？

OST2 Architecture 1001 全程强调 **Windows x64 ABI** 与 **Linux System V AMD64 ABI** 的差异。而在 `REP STOS` 这一课，两套调用约定之间有一个**极其经典、肉眼秒辨的实战差异**——那就是 **`RDI` 寄存器的保存责任**！

让我们在本地 Linux 上利用 GCC 内建的 `__attribute__((ms_abi))` 与 `__attribute__((sysv_abi))` 亲自编译同一份 `short b[64] = {0}` 函数并直接对比实测反汇编！

### 1. 双 ABI 同场竞技实验代码

```c
#include <stdio.h>

// 强制按 Windows x64 ABI 编译：前 4 参 RCX/RDX/R8/R9，RDI/RSI 为非易失寄存器
__attribute__((ms_abi, noinline))
short array_local2_win(void) {
    int a;
    short b[64] = {0};
    a = 0x100d;
    b[1] = (short)a;
    return b[1];
}

// 按 Linux System V AMD64 ABI 编译：前 6 参 RDI/RSI/RDX/RCX/R8/R9，RDI 为易失寄存器
__attribute__((sysv_abi, noinline))
short array_local2_linux(void) {
    int a;
    short b[64] = {0};
    a = 0x100d;
    b[1] = (short)a;
    return b[1];
}

int main(void) {
    printf("win=0x%hx linux=0x%hx\n", array_local2_win(), array_local2_linux());
    return 0;
}
```

### 2. 实测反汇编逐行对比

```nasm
; =================== Windows x64 ABI (ms_abi) 实测反汇编 ===================
0000000000001149 <array_local2_win>:
    1149:  f3 0f 1e fa            endbr64
    114d:  55                     push   rbp
    114e:  48 89 e5               mov    rbp, rsp
    1151:  57                     push   rdi                           ; ★ 多出 1 条！Windows 规定 RDI 是 Callee-Saved!
    1152:  48 81 ec 98 00 00 00   sub    rsp, 0x98                     ; ★ 0x98 + 0x08(push rdi) = 0xa0，严守 16 字节对齐!
    1159:  48 8d 95 60 ff ff ff   lea    rdx, [rbp-0xa0]
    1160:  b8 00 00 00 00         mov    eax, 0x0
    1165:  b9 10 00 00 00         mov    ecx, 0x10
    116a:  48 89 d7               mov    rdi, rdx                      ; 即将破坏 RDI，幸好前面已压栈保存！
    116d:  f3 48 ab               rep stos QWORD PTR es:[rdi], rax     ; 硬件循环清零 128 字节
    1170:  c7 45 ec 0d 10 00 00   mov    DWORD PTR [rbp-0x14], 0x100d
    1177:  8b 45 ec               mov    eax, DWORD PTR [rbp-0x14]
    117a:  66 89 85 62 ff ff ff   mov    WORD PTR [rbp-0x9e], ax
    1181:  0f b7 85 62 ff ff ff   movzx  eax, WORD PTR [rbp-0x9e]
    1188:  48 8b 7d f8            mov    rdi, QWORD PTR [rbp-0x8]      ; ★ 尾声必须从栈上恢复调用方的 RDI!
    118c:  c9                     leave
    118d:  c3                     ret

; =============== Linux System V AMD64 ABI (sysv_abi) 实测反汇编 ===============
000000000000118e <array_local2_linux>:
    118e:  f3 0f 1e fa            endbr64
    1192:  55                     push   rbp
    1193:  48 89 e5               mov    rbp, rsp                      ; ★ 无需 push rdi！Linux 规定 RDI 是 Caller-Saved!
    1196:  48 81 ec 90 00 00 00   sub    rsp, 0x90                     ; 0x90 本身已是 16 字节整数倍
    119d:  48 8d 95 70 ff ff ff   lea    rdx, [rbp-0x90]
    11a4:  b8 00 00 00 00         mov    eax, 0x0
    11a9:  b9 10 00 00 00         mov    ecx, 0x10
    11ae:  48 89 d7               mov    rdi, rdx                      ; 随意改写 RDI，不用负责恢复！
    11b1:  f3 48 ab               rep stos QWORD PTR es:[rdi], rax
    11b4:  c7 45 fc 0d 10 00 00   mov    DWORD PTR [rbp-0x4], 0x100d
    11bb:  8b 45 fc               mov    eax, DWORD PTR [rbp-0x4]
    11be:  66 89 85 72 ff ff ff   mov    WORD PTR [rbp-0x8e], ax
    11c5:  0f b7 85 72 ff ff ff   movzx  eax, WORD PTR [rbp-0x8e]
    11cc:  c9                     leave                                ; 直接离开，无需恢复 RDI
    11cd:  c3                     ret
```

### 3. 双平台 ABI 关键规则对照表（涉及 `REP STOS` 与传参场景）

| 维度 | Windows x64 ABI（MSVC / `ms_abi`） | Linux System V AMD64 ABI（GCC / Clang） |
| :--- | :--- | :--- |
| **整数前序传参寄存器** | `RCX, RDX, R8, R9`（共 4 个） | `RDI, RSI, RDX, RCX, R8, R9`（共 6 个） |
| **`RDI`（`STOS` 目标指针）归属** | **Callee-Saved（非易失）**，被调函数修改前必须保存 | **Caller-Saved（易失）**，被调函数可自由覆写 |
| **`RCX`（`REP` 计数器）归属** | Caller-Saved（第 1 参数，若函数有参数须先转存再做计数器） | Caller-Saved（第 4 参数，若 ≥4 参须先转存再做计数器） |
| **`RAX`（`STOS` 填充值）归属** | Caller-Saved（兼作返回值） | Caller-Saved（兼作返回值） |
| **Shadow Space（影子空间）** | **强制要求**：调用方为每次 `call` 预留 `0x20`（32 字节） | **不存在** |
| **Red Zone（红区）** | **不存在**（任何局部数组都必须先 `sub rsp`） | 叶子函数享有 `RSP-128 .. RSP-1` 红区（但本例 `0x80` 刚好需要栈帧） |

> [!TIP]
> **逆向视角衔接：用 `push rdi` + `rep stos` 秒判二进制 ABI 与带参函数陷阱**
> 1. **无头 Shellcode / 裸固件 ABI 指纹**：在分析一段没有 PE/ELF 文件头的原始 Shellcode 时，如果你发现多个函数序言都极其规矩地出现 `push rdi`（和 `push rsi`）然后执行 `rep stos` / `rep movs`，尾声又配对 `pop rdi`，这几乎可以确定它是面向 **Windows x64 ABI** 编译或手写的！
> 2. **带参函数中的寄存器冲突**：在 Linux 下，如果你的函数是 `void init_and_copy(int *out)`，第 1 参数 `out` 进来时正躺在 `RDI` 里！一旦函数内部想对局部数组做 `rep stos`，GCC 就必须先把参数 `RDI` 存到栈槽 `[rbp-0x98]`，腾出 `RDI` 给 `rep stos` 用；而在 Windows x64 下，第 1 参数在 `RCX` 里，反而是 `RCX`（计数器）会跟第 1 参数撞车，编译器得先把 `RCX` 备份到 Shadow Space `[rsp+0x08]`！

---

## 五、编译优化与现代 CPU 硬件加速：从 `-Os`/`-O2` 到 ERMS

真实逆向工程里很少遇到纯 `-O0` 代码。我们来用同一份 `/tmp/array_local2.c` 看看开启 **`-Os`（体积优化）** 和 **`-O2`（速度优化）** 后，编译器如何重构数组初始化。

### 1. `-Os` 下的部分初始化合并技巧（`array_local2_partial`）

运行 `gcc -Os -fno-stack-protector -mno-red-zone -g /tmp/array_local2.c -o /tmp/array_local2_os` 后，`array_local2_partial`（源码 `short b[6] = {0x0005, 0x000a};`）的真实反汇编为：

```nasm
00000000000011d6 <array_local2_partial>:
    11d6:  f3 0f 1e fa            endbr64
    11da:  48 83 ec 10            sub    rsp, 0x10
    11de:  31 d2                  xor    edx, edx                      ; EDX = 0（用来清零 b[4..5]）
    11e0:  be 06 00 00 00         mov    esi, 0x6                      ; 第 2 参 n = 6（System V: ESI）
    11e5:  48 8d 7c 24 04         lea    rdi, [rsp+0x4]                ; 第 1 参 &b[0]（System V: RDI）
    11ea:  89 54 24 0c            mov    DWORD PTR [rsp+0xc], edx      ; 写 4 字节 0 -> 一次清零 b[4] 和 b[5]!
    11ee:  48 c7 44 24 04 05 00   mov    QWORD PTR [rsp+0x4], 0xa0005  ; ★ 神来之笔！1 条 64 位写入同时搞定 4 个 short:
    11f5:  0a 00                                                       ;   b[0]=0x0005, b[1]=0x000a, b[2]=0x0000, b[3]=0x0000!
    11f7:  e8 c1 ff ff ff         call   11bd <sum_partial>
    11fc:  48 83 c4 10            add    rsp, 0x10
    1200:  c3                     ret
```

看那条 `mov QWORD PTR [rsp+0x4], 0xa0005`！在小端序内存里，`0x00000000000a0005` 展开的 8 个字节正好是 `05 00 | 0a 00 | 00 00 | 00 00`——一条指令干完了两个显式赋值 + 两个自动补零！逆向时看到奇怪的“拼接魔数”（如 `0x000a0005`），一定要立刻按 16 位/8 位切开看，它往往是编译器合并的小数组或结构体初始化！

### 2. `-O2` 下的常量折叠与现代 CPU 的 ERMS 机制

- **在 `-O2` 下**：由于 `array_local2_rep` 没有任何外部输入，GCC 直接算出返回值 `0x100d`，把整段 128 字节栈帧和 `rep stosq` 彻底删光，最终只剩 `mov eax, 0x100d; ret`！
- **为什么现代编译器反而经常爱用 1 字节的 `rep stosb`（`f3 aa`）？**
  早期 x86 CPU 执行 `rep stosb` 真的是 1 字节 1 字节慢慢写，比 `rep stosq` 慢 8 倍；但从 Intel Ivy Bridge 世代开始引入了 **ERMS（Enhanced `REP MOVSB/STOSB`）**，后续又增加了 **FSRM（Fast Short REP MOV）**：CPU 硬件微码看到 `rep stosb` 且填充长度较大时，会自动在内部按 **16/32/64 字节缓存行宽度**全速写入，同时省去了编译器在前后手写“头部对齐 + 主体 8 字节循环 + 尾部零头字节”的繁琐代码！

> [!TIP]
> **逆向视角衔接：恶意软件分析与安全编程中的 `REP STOS`**
> 在密码学库、勒索软件与内存马样本中，你会频繁在函数退出前看到一段看似“毫无意义”的 `xor eax, eax; mov ecx, ...; rep stosb`——数组马上就要随栈帧销毁了，为什么还要费劲清零？因为这是安全擦除操作（如 Windows 的 `RtlSecureZeroMemory` 或 `explicit_bzero`），专门用于在退栈前**销毁明文密钥、密码或解密后的 Shellcode 配置**，防止内存取证工具或后续函数的未初始化栈读取把机密捡走！

---

## 课后动手小练习

### 练习 1：徒手推演 `REP STOSW` 的最终寄存器与写入边界

假设某 x86-64 函数在执行以下片段前，`RFLAGS` 中 `DF = 0`，`ZF = 1`：

```nasm
lea    rdi, [rbp-0x30]
mov    eax, 0x12345678
mov    ecx, 0x06
rep    stos WORD PTR es:[rdi], ax
```

已知当前 `RBP = 0x7fffffffd200`，请回答：
1. 这条 `rep stosw` 总共向栈内存写入了多少字节？写入的精确地址范围 `[起, 止]` 是什么？
2. 内存中 `0x7fffffffd1d0` 起始的前 6 个字节（按 16 进制单字节列出）分别是什么？
3. 指令完全结束后，`RDI`、`RCX`、`RAX` 与标志位 `ZF` 的精确值分别是多少？

<details><summary>点击查看参考答案与解析</summary>

1. **写入总字节数与精确区间**：
   - 指令宽度为 `WORD PTR`（2 字节，`stosw`），循环次数 `RCX = 0x06`（6 次），因此总写入字节数 = `6 × 2 = 12` 字节（`0x0c`）。
   - 起始地址 `RDI_init = RBP - 0x30 = 0x7fffffffd200 - 0x30 = 0x7fffffffd1d0`。
   - 由于 `DF = 0`（向高地址递增），精确写入区间为 **`[0x7fffffffd1d0, 0x7fffffffd1db]`**（共 12 字节）。

2. **小端序内存字节内容**：
   - `stosw` 只取 `RAX` 的低 16 位 `AX = 0x5678`（高 16 位 `0x1234` 不会被写入！）。
   - 在 x86-64 小端序（Little-Endian）下，`0x5678` 按字节存放为低字节在前、高字节在后：`78 56`。
   - 因此 `0x7fffffffd1d0` 起始的前 6 个字节为：**`78 56 78 56 78 56`**。

3. **结束后寄存器与标志位状态**：
   - **`RDI`** = `0x7fffffffd1d0 + 0x0c` = **`0x7fffffffd1dc`**（指向被写入区域末尾之后的第 1 个字节）。
   - **`RCX`** = **`0x0000000000000000`**。
   - **`RAX`** = **`0x0000000012345678`**（`STOS` 只读不改累加器，且前面 `mov eax, ...` 已清零高 32 位）。
   - **`ZF`** = **`1`**（保持执行前的原值不变！`REP STOS` 绝不修改 `ZF/SF/CF/OF/PF`）。

</details>

---

### 练习 2：根据无源码反汇编逆向还原 C 数组声明与操作

你在分析一个 Linux x86-64 可执行文件时，看到如下 `-O0` 反汇编片段：

```nasm
push   rbp
mov    rbp, rsp
sub    rsp, 0x110
lea    rdx, [rbp-0x110]
mov    eax, 0x0
mov    ecx, 0x20
mov    rdi, rdx
rep    stos QWORD PTR es:[rdi], rax
mov    DWORD PTR [rbp-0x4], 0x42
mov    eax, DWORD PTR [rbp-0x4]
mov    DWORD PTR [rbp-0x104], eax
mov    eax, DWORD PTR [rbp-0x104]
leave
ret
```

请逆向还原出等价的 C 函数：
1. 被 `rep stosq` 清零的局部数组一共占多少字节？
2. 结合指令 `mov DWORD PTR [rbp-0x104], eax`，推断该数组最可能的元素类型与长度，以及这条语句访问的是数组第几号元素（下标 `i`）？
3. 写出完整还原后的 C 函数代码。

<details><summary>点击查看参考答案与解析</summary>

1. **数组总字节数**：
   - `rep stos QWORD PTR` 每次写 8 字节，`ECX = 0x20`（十进制 32 次），总计清零 `32 × 8 = 256` 字节（`0x100`），覆盖范围 `[rbp-0x110 .. rbp-0x11]`。

2. **元素类型、长度与下标推断**：
   - 写入与读取均使用 `DWORD PTR`（4 字节），说明元素类型为 `int`（或 `unsigned int`）。
   - 总容量 256 字节 ÷ 每元素 4 字节 = **64 个元素**，即 `int arr[64] = {0};`。
   - 首元素 `&arr[0]` 位于 `rbp - 0x110`，被访问地址为 `rbp - 0x104`，偏移差为 `(-0x104) - (-0x110) = +0x0c = 12` 字节。
   - 下标 `i = 12 / 4 = 3`，即 **`arr[3]`**！

3. **还原后的等价 C 函数**：

   ```c
   int mystery_func(void) {
       int a;
       int arr[64] = {0};
       a = 0x42;
       arr[3] = a;
       return arr[3];
   }
   ```

</details>

---

### 练习 3：动手实测 GDB 单步与 `ms_abi` 寄存器保存

将本文第三节的 `/tmp/array_local2_demo.c` 中的 `array_local2_rep` 加上 `__attribute__((ms_abi))` 重新用 `gcc -O0 -fno-stack-protector -mno-red-zone -g` 编译，然后在 GDB 中：
1. 在调用 `array_local2_rep` 前记下 `$rdi` 的值；
2. 步入 `array_local2_rep` 执行完 `rep stosq`，确认此时 `$rdi` 已经变成了栈地址；
3. 继续步过 `ret` 回到 `main`，检查 `$rdi` 是否自动恢复成了步骤 1 的旧值，并指出是哪两条汇编指令完成了保存与恢复！

<details><summary>点击查看参考答案与解析</summary>

- **操作命令示例**：

  ```bash
  # 修改函数声明加上 __attribute__((ms_abi, noinline)) 后编译
  gcc -O0 -fno-stack-protector -mno-red-zone -g /tmp/array_local2_demo.c -o /tmp/array_local2_win
  objdump -d -M intel /tmp/array_local2_win | awk '/<array_local2_rep>:/,/^$/'
  ```

- **预期观测现象与原理解析**：
  1. 进入 `array_local2_rep` 时，序言多出一条 **`push rdi`**（紧跟 `mov rbp, rsp` 之后，将调用方的 `RDI` 存放在 `[rbp-0x8]`），同时 `sub rsp` 从 `0x90` 变为 **`0x98`** 以保持 16 字节对齐。
  2. 执行完 `rep stosq` 后，`$rdi` 确实被改写成栈地址 `rbp - 0x20`（`&b[64]` 末尾之后），`$rcx` 变为 `0`。
  3. 在函数尾声 `leave` 之前，多出一条 **`mov rdi, QWORD PTR [rbp-0x8]`**（或者等价的 `pop rdi`），将调用方原来的 `RDI` 精准恢复。步过 `ret` 回到 `main` 后，`$rdi` 与调用前完全一致——这就是 Windows x64 ABI 对非易失寄存器（Callee-Saved）的严格履行！
  4. 实验完毕后别忘了执行 `rm -f /tmp/array_local2*` 清理临时文件。

</details>

<!-- NEXT_STEP_NAV_START -->
---

> ⬅️ 上一课：[CISC 特色指令之 REP STOS 与 ArrayLocalVariable2.…](./52-cool-instructions-rep-stos-arraylocalvariable2-c-intro-arc.md) ｜ 📖 [本课目录](./README.md) ｜ ➡️ 下一课：[ThereWillBe0xb100d.c 导入——编译器“隐式刷栈”、0xCCCCC…](./54-cool-instructions-rep-stos-therewillbe0xb100d-c-intro-arch.md)
