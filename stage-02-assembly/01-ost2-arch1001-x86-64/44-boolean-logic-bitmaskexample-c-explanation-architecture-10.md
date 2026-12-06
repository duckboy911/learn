# 第 44 课：BitmaskExample.c 逐行反汇编拆解与 TEST 实战惯用法（Boolean Logic: BitmaskExample.c Explanation）

> 📍 **当前位置**：[首页](../../README.md) › [🧭 通关向导](../../LEARNING-PATH.md) › [阶段 2](../README.md) › [2.1 x86-64 汇编主课（OST2 Arch1001）](./README.md) › 第 44 / 69 课

> | 项目 | 内容 |
> | :--- | :--- |
> | **所属阶段** | [阶段 2：汇编入门（x86-64 主线 & ARM 选修）](../README.md) |
> | **所属课程** | [2.1 x86-64 汇编主课 — OST2 Architecture 1001](./README.md)（第 44 / 69 课） |
> | **原视频 / 课程直达** | [YouTube 第 44 课原视频](https://www.youtube.com/watch?v=J7o_KUn1XFI&list=PLUFkSN0XLZ-m9B0DhHjkXd8foIMuZO1Gd&index=44) ｜ [OST2 官网课程主页](https://ost2.fyi/Arch1001) |
> | **时长 / 章节范围** | `2:40`（Boolean Logic 布尔逻辑模块 — `BitmaskExample.c` 精讲与 `TEST` 优化惯用法篇） |
> | **前置知识** | 第 43 课（位掩码四大操作、`TEST` 指令规范与 `RFLAGS` 矩阵、`BitmaskExample.c` 手算预测）、第 27 课（x86-64 调用约定）、第 39–40 课（`AND`/`OR`/`XOR`/`NOT`） |
> | **资料溯源与严谨度** | 基于本集原视频元数据与对应核心逆向技术原理编写，原样本逐帧细节与偏移请对照原视频；本文所有反汇编指令、机器码字节、GDB 寄存器/栈内存/`eflags` 快照与 `-O2` / `ms_abi` 对比均基于第 43 课等价教学代码 `BitmaskExample.c` 及扩展实验 `BitmaskPatterns.c` 在本地 Linux x86-64 GCC 13 (`-O0` / `-O2`) + `objdump` + GDB 下实测采集，并同步对照 Windows MSVC x64 差异。 |

---

## 本节学习目标

完成本课逐行反汇编拆解、GDB 实测验证与编译器优化惯用法剖析后，你应当能够做到：

1. **逐条读懂 `BitmaskExample.c` 的完整 x86-64 Intel 与 AT&T 反汇编**：看清 C 语言 `if (perms & mask)` 为何在 `-O0` 下先生成 `and` 再生成 `test eax, eax` + `je`，而多比特全命中检查 `if ((perms & 0x21) == 0x21)` 为何生成 `and` + `cmp` + `jne`，并理解背后的机器码编码细节。
2. **通过真实 GDB 单步快照印证 `RFLAGS` 演变与非破坏性铁律**：亲眼核对 4 次检查中的 `ZF`/`SF`/`PF` 真实十六进制值（特别是 `0x1000` 触发 `PF=1` 的硬件铁律），并实证 `-O2` 下 `test edi, esi` 与 `test bh, 0x10` 绝不改动任何原寄存器内容。
3. **一眼识破真实二进制中优化器生成的四大 `TEST` 高频惯用法**：彻底吃透 **寄存器直接融合（`test edi, esi`）**、**8 位高字节子寄存器缩窄（`test bh, 0x10` 等价于 `& 0x1000`）**、**最高位/符号位速查（`test ebx, ebx` + `js`/`jns`）** 以及 **德摩根定律全位校验（`not` + `and` + `je`）**。
4. **对比 Linux System V AMD64 与 Windows x64（`ms_abi`）在位掩码函数中的真实汇编差异**：准确识别 `EDI/ESI` vs `ECX/EDX`、栈内负偏移溢出 vs 正偏移 32 字节 Shadow Space（`[rbp+0x10]`/`[rbp+0x18]`），并顺利衔接到下一模块（第 45 课位运算移位 `ShiftExample1.c`）。

---

## 核心英文术语对照表

| 英文术语 | 中文含义 | 本课核心理解 |
| :--- | :--- | :--- |
| **Instruction Fusion** | 指令融合 | 优化器把未优化代码中的 `and eax, mask; test eax, eax` 合并为单条非破坏性 `test reg, mask`，省去寄存器破坏与冗余步骤 |
| **Sub-Register Narrowing** | 子寄存器缩窄优化 | 编译器把 `test ebx, 0x1000`（6 字节）自动缩窄为 `test bh, 0x10`（3 字节），利用 8 位高字节子寄存器直接探测 Bit 8–15 |
| **Sign-Bit Testing Idiom** | 符号位检测惯用法 | 用 2 字节 `test reg, reg` + `js`/`jns` 替代 6 字节 `test reg, 0x80000000`，同时适用于 `< 0` 判断与 MSB 检测 |
| **De Morgan's Law Optimization** | 德摩根定律优化 | 编译器将 `(x & M) == M` 改写为 `((~x) & M) == 0`（`not` + `and` + `je`），免去额外 `cmp` 指令 |
| **Constant Folding** | 常量折叠 | `-O2` 下编译器在编译期直接算完 `BitmaskExample.c` 全部 4 个 `if`，整函数压缩成 `mov eax, 0x16; ret` |
| **Branchless Code (`setcc`/`cmovcc`)** | 无分支代码生成 | `-O2` 将简单 `if` 改写为 `test` + `setne`/`cmovne`，消除分支预测失败（Branch Misprediction）开销 |
| **Tail Call Optimization** | 尾调用优化 | 函数末尾的 `call func; ret` 被优化成先恢复栈帧再直接 `jmp func`，减少一次栈压入与返回 |
| **Shadow Space / Home Space** | 影子空间（32 字节） | Windows x64 ABI 规定调用者在 `call` 前必须在栈顶预留 `0x20` 字节，被调用者常将 `ECX/EDX/R8/R9` 溢出到 `[rbp+0x10]` 起 |
| **Short Accumulator Encoding** | 累加器短编码 | x86-64 为 `AL/AX/EAX/RAX` 提供专属短操作码（如 `25 00 10 00 00` 对应 `and eax, 0x1000`，省去 1 字节 ModR/M） |
| **Sign-Extended `imm8`** | 符号扩展 8 位立即数 | 当立即数落在 `-128 ~ +127` 时（如 `0x21`），`and eax, 0x21` 仅需 3 字节 `83 e0 21`，而非 5 字节完整 `imm32` |
| **Callee-Saved Register** | 被调用者保存寄存器 | 如 `RBX`，跨函数 `call` 不会丢失；优化器把 `perms` 从 `EDI` 备份进 `EBX` 以便多次 `call` 后继续测掩码 |
| **Anti-Debugging Flag Check** | 反调试标志位检测 | 实战中高频出现的 `test BYTE PTR [rax+0xbc], 0x70` 模式，用于探测 Windows `PEB.NtGlobalFlag` 是否被调试器置位 |

---

## 一、`BitmaskExample.c` 完整反汇编逐行拆解（Intel & AT&T 双语法对照）

回顾第 43 课编写并完成手算预测的等价教学代码 `BitmaskExample.c`：

```c
// BitmaskExample.c — 等价可复现教学示例
#include <stdint.h>

#define FLAG_READ    0x00000001U  // Bit 0
#define FLAG_WRITE   0x00000008U  // Bit 3
#define FLAG_EXEC    0x00000020U  // Bit 5
#define FLAG_HIDDEN  0x00001000U  // Bit 12

int main(void) {
    uint32_t perms    = 0x00001337U; // [rbp-0x08]
    uint32_t mask_hit = FLAG_EXEC;   // [rbp-0x0c] = 0x20
    uint32_t mask_mis = FLAG_WRITE;  // [rbp-0x10] = 0x08
    int score = 0;                   // [rbp-0x04] = 0x00

    if (perms & mask_hit)                                      score += 0x10;
    if (perms & mask_mis)                                      score += 0x20;
    if (perms & FLAG_HIDDEN)                                   score += 0x04;
    if ((perms & (FLAG_READ | FLAG_EXEC)) == (FLAG_READ | FLAG_EXEC)) score += 0x02;

    return score;                    // 预测返回 0x16 (十进制 22)
}
```

在本地 Linux x86-64 GCC 13 下执行：

```bash
gcc -Wall -Wextra -O0 -fno-stack-protector -mno-red-zone -g BitmaskExample.c -o bitmask_o0
objdump -d -M intel bitmask_o0 | sed -n '/<main>:/,/^$/p'
```

### 1. Intel 语法完整反汇编（含真实机器码与逐行中文注释）

```asm
0000000000001129 <main>:
    ; === 函数序言：建立栈帧并分配 16 字节局部空间（4 个 4 字节变量恰好填满，严丝合缝！） ===
    1129:   f3 0f 1e fa             endbr64                              ; Intel CET 间接分支保护
    112d:   55                      push   rbp                           ; 保存旧 RBP（RSP -= 8）
    112e:   48 89 e5                mov    rbp, rsp                      ; 建立新栈帧基准 RBP = RSP
    1131:   48 83 ec 10             sub    rsp, 0x10                     ; 开辟 16 字节局部栈空间

    ; === 初始化 4 个 32 位局部变量（留意机器码末尾的小端序字节！） ===
    1135:   c7 45 f8 37 13 00 00    mov    DWORD PTR [rbp-0x8], 0x1337   ; perms    = 0x00001337 (37 13 00 00)
    113c:   c7 45 f4 20 00 00 00    mov    DWORD PTR [rbp-0xc], 0x20     ; mask_hit = 0x00000020 (Bit 5)
    1143:   c7 45 f0 08 00 00 00    mov    DWORD PTR [rbp-0x10], 0x8     ; mask_mis = 0x00000008 (Bit 3)
    114a:   c7 45 fc 00 00 00 00    mov    DWORD PTR [rbp-0x4], 0x0      ; score    = 0

    ; === 检查 1：if (perms & mask_hit) { score += 0x10; } ===
    1151:   8b 45 f8                mov    eax, DWORD PTR [rbp-0x8]      ; EAX = perms (0x1337)
    1154:   23 45 f4                and    eax, DWORD PTR [rbp-0xc]      ; EAX = 0x1337 & 0x20 = 0x20 (ZF=0, PF=0)
    1157:   85 c0                   test   eax, eax                      ; ★ 测试 EAX 是否为 0（0x20 & 0x20 = 0x20, ZF=0）
    1159:   74 04                   je     115f <main+0x36>              ; 若 ZF==1（未命中）跳过下一条；此处 ZF=0 不跳！
    115b:   83 45 fc 10             add    DWORD PTR [rbp-0x4], 0x10     ; 执行！score = 0x00 + 0x10 = 0x10

    ; === 检查 2：if (perms & mask_mis) { score += 0x20; } ===
    115f:   8b 45 f8                mov    eax, DWORD PTR [rbp-0x8]      ; EAX = perms (0x1337)
    1162:   23 45 f0                and    eax, DWORD PTR [rbp-0x10]     ; EAX = 0x1337 & 0x08 = 0x00 (ZF=1, PF=1)
    1165:   85 c0                   test   eax, eax                      ; ★ 测试 EAX 是否为 0（0 & 0 = 0, ZF=1, PF=1）
    1167:   74 04                   je     116d <main+0x44>              ; 若 ZF==1 跳转！此处命中跳转，直接越过 1169！
    1169:   83 45 fc 20             add    DWORD PTR [rbp-0x4], 0x20     ; （被跳过，不执行！）

    ; === 检查 3：if (perms & FLAG_HIDDEN) { score += 0x04; } ===
    116d:   8b 45 f8                mov    eax, DWORD PTR [rbp-0x8]      ; EAX = perms (0x1337)
    1170:   25 00 10 00 00          and    eax, 0x1000                   ; ★ EAX 专属短编码 0x25：EAX = 0x1000 (ZF=0, PF=1!)
    1175:   85 c0                   test   eax, eax                      ; ★ 测试 EAX（低字节 0x00 -> PF=1, ZF=0）
    1177:   74 04                   je     117d <main+0x54>              ; ZF=0 不跳！
    1179:   83 45 fc 04             add    DWORD PTR [rbp-0x4], 0x4      ; 执行！score = 0x10 + 0x04 = 0x14

    ; === 检查 4：if ((perms & 0x21) == 0x21) { score += 0x02; } ===
    117d:   8b 45 f8                mov    eax, DWORD PTR [rbp-0x8]      ; EAX = perms (0x1337)
    1180:   83 e0 21                and    eax, 0x21                     ; ★ 3 字节短编码 83 e0 21：EAX = 0x1337 & 0x21 = 0x21
    1183:   83 f8 21                cmp    eax, 0x21                     ; ★ 注意！多比特全命中用 CMP 替代 TEST：0x21 - 0x21 = 0 (ZF=1)
    1186:   75 04                   jne    118c <main+0x63>              ; 若 ZF==0（不相等）跳过；此处 ZF=1 不跳！
    1188:   83 45 fc 02             add    DWORD PTR [rbp-0x4], 0x2      ; 执行！score = 0x14 + 0x02 = 0x16 (十进制 22)

    ; === 返回值加载与函数尾声 ===
    118c:   8b 45 fc                mov    eax, DWORD PTR [rbp-0x4]      ; EAX = score = 0x16（高 32 位清零）
    118f:   c9                      leave                                ; 等价于 mov rsp, rbp; pop rbp
    1190:   c3                      ret                                  ; 返回调用者
```

整个函数的执行控制流如下面的 Mermaid 流程图所示：

```mermaid
flowchart TD
    S["入口初始化: perms=0x1337, mask_hit=0x20, mask_mis=0x08, score=0"] --> C1["检查1: and + test eax, eax (0x20 -> ZF=0)"]
    C1 -->|"ZF=0 不跳 je"| A1["score += 0x10 (score=0x10)"]
    A1 --> C2["检查2: and + test eax, eax (0x00 -> ZF=1)"]
    C2 -->|"ZF=1 触发 je 跳过 0x20"| C3["检查3: and eax, 0x1000 + test eax, eax (0x1000 -> ZF=0, PF=1)"]
    C3 -->|"ZF=0 不跳 je"| A3["score += 0x04 (score=0x14)"]
    A3 --> C4["检查4: and eax, 0x21 + cmp eax, 0x21 (0x21==0x21 -> ZF=1)"]
    C4 -->|"ZF=1 不跳 jne"| A4["score += 0x02 (score=0x16)"]
    A4 --> R["mov eax, [rbp-0x4] 返回 0x16 (22) 并 leave/ret"]
```

### 2. Intel 与 AT&T 语法核心语句速览对照

如果你在 Linux 下直接用默认 `objdump -d bitmask_o0` 查看，四个检测块对应的 AT&T 写法如下（注意 `%` 寄存器前缀、`$` 立即数前缀、`l` 宽度后缀与源/目标反向）：

```asm
; Intel 语法                             | AT&T 语法
mov    eax, DWORD PTR [rbp-0x8]          ; mov    -0x8(%rbp), %eax
and    eax, DWORD PTR [rbp-0xc]          ; and    -0xc(%rbp), %eax
test   eax, eax                          ; test   %eax, %eax
je     115f <main+0x36>                  ; je     115f <main+0x36>
add    DWORD PTR [rbp-0x4], 0x10         ; addl   $0x10, -0x4(%rbp)
and    eax, 0x1000                       ; and    $0x1000, %eax
and    eax, 0x21                         ; and    $0x21, %eax
cmp    eax, 0x21                         ; cmp    $0x21, %eax
```

### 3. 精读 `-O0` 反汇编里的三个黄金细节

1. **为什么 `-O0` 下先做了 `and eax, ...`，紧接着还要多做一条“看似多余”的 `test eax, eax`？**
   - 敏锐的同学一定一眼就发现了：`1154` 行的 `and eax, DWORD PTR [rbp-0xc]` **本身就已经按结果刷新了 `ZF`**，后面 `1157` 行的 `test eax, eax`（机器码 `85 c0`）似乎多此一举！
   - **原因极其经典**：在 `-O0`（完全禁用优化）模式下，GCC 严格按 C 语法树（AST）分两阶段傻瓜式翻译：
     - 阶段一：把表达式 `perms & mask_hit` 算出一个临时值放进 `EAX`（`mov` + `and`）；
     - 阶段二：翻译外层的 `if (expr)`，机械地检查 `EAX` 是否非零（`test eax, eax` + `je`），完全不回头看上一条指令是不是已经设好了 `ZF`！
   - 同样地，在 Windows Visual Studio Debug (`/Od`) 下也常看到类似结构；但只要开启任何优化（如 `-O1`/`-O2` 或 `/O1`/`/O2`），编译器会立刻把这两条融合为**单条非破坏性 `test`**（第三节我们马上实测展示！）。
2. **检查 3 与检查 4 的两条 `and` 为何机器码长度完全不同？**
   - `1170: 25 00 10 00 00`（`and eax, 0x1000`，**5 字节**）：`0x1000` 超出了有符号 8 位范围（`-128 ~ +127`），只能用 4 字节立即数 `00 10 00 00`（小端序），但因为目标恰好是累加器 `EAX`，x86 启用了专属短操作码 `0x25`（比普通 `81 e0 ...` 省了 1 字节）。
   - `1180: 83 e0 21`（`and eax, 0x21`，**3 字节**）：`0x21`（33）落在 `-128 ~ +127` 内，CPU 启用符号扩展 `imm8` 短格式（操作码 `0x83`），相比通用 6 字节 `81` 格式直接省掉 3 字节（即便相比 `EAX` 专属 5 字节 `25` 格式也再省 2 字节）！
3. **检查 1–3 与检查 4 的根本分界线**：
   - 检查 1–3 只关心“有没有任一目标比特为 1”（即 `(x & M) != 0`），因此条件跳过统一用 **`test` + `je`**（`ZF=1` 表示全 0 未命中 → 跳过 `if` 块）；
   - 检查 4 要求多比特“全部为 1”（即 `(x & 0x21) == 0x21`），因此条件跳过变成了 **`and eax, 0x21` + `cmp eax, 0x21` + `jne`**（`ZF=0` 表示不相等 → 跳过 `if` 块）！

---

## 二、栈帧内存布局与 GDB 实测：逐指令验证 `RFLAGS` 与小端序

### 1. `main` 函数栈帧图（高地址在上，低地址在下）

执行完 `114a` 四条初始化指令后，栈帧内 16 字节局部空间被 4 个变量完美填满：

```text
高地址
+--------------------------------------------+
| 返回地址 Return Address         (8 字节)    | [rbp + 0x08]
+--------------------------------------------+
| 调用者保存的旧 RBP               (8 字节)    | [rbp + 0x00]  <-- RBP 指向此处
+--------------------------------------------+
| score    = 0x00000000           (4 字节)    | [rbp - 0x04]  小端字节: 00 00 00 00
+--------------------------------------------+
| perms    = 0x00001337           (4 字节)    | [rbp - 0x08]  小端字节: 37 13 00 00
+--------------------------------------------+
| mask_hit = 0x00000020 (Bit 5)   (4 字节)    | [rbp - 0x0c]  小端字节: 20 00 00 00
+--------------------------------------------+
| mask_mis = 0x00000008 (Bit 3)   (4 字节)    | [rbp - 0x10]  小端字节: 08 00 00 00 <-- RSP 指向此处
+--------------------------------------------+
低地址
```

### 2. 本地 GDB 动态单步实测记录（逐格印证第 43 课手算预测）

下面是在本地使用 GDB 15 对 `bitmask_o0` 实际采集的真实调试输出（关键行附中文注释）：

```text
Breakpoint 1, main () at BitmaskExample.c:16
16      if (perms & mask_hit) {

=== [1] 初始化完成，进入检查 1 前的栈内存（从低地址 [rbp-0x10] 到 [rbp-0x04]） ===
(gdb) x/4wx $rbp-0x10
0x7fffffffcf60: 0x00000008  0x00000020  0x00001337  0x00000000
                ^mask_mis   ^mask_hit   ^perms      ^score

=== [2] 检查 1：执行 and eax, [rbp-0xc] 与 test eax, eax 之后 ===
(gdb) info registers rax eflags
rax            0x20                32
eflags         0x202               [ IF ]
=> 0x555555555159 <main+48>: je 0x55555555515f <main+54>
   ; ★ 核对预测：ZF=0, SF=0, PF=0！je 不跳转，进入 score += 0x10！

=== [3] 执行完 score += 0x10，核对栈槽 [rbp-0x4] ===
(gdb) x/1wx $rbp-0x4
0x7fffffffcf6c: 0x00000010         ; score 成功变为 0x10 (16)

=== [4] 检查 2：执行 and eax, [rbp-0x10] 与 test eax, eax 之后 ===
(gdb) info registers rax eflags
rax            0x0                 0
eflags         0x246               [ PF ZF IF ]
=> 0x555555555167 <main+62>: je 0x55555555516d <main+68>
   ; ★ 核对预测：0x246 包含 ZF=1 (Bit 6) 与 PF=1 (Bit 2)！je 触发跳转，跳过 += 0x20！

=== [5] 检查 3：执行 and eax, 0x1000 与 test eax, eax 之后 ===
(gdb) info registers rax eflags
rax            0x1000              4096
eflags         0x206               [ PF IF ]
   ; ★ 铁证！EAX=0x1000 虽整体只有 1 个 1，但低字节 AL=0x00 有 0 个 1（偶数），
   ;   所以 eflags = 0x206 赫然点亮了 PF=1，且 ZF=0 -> 不跳 je，进入 score += 0x04！

=== [6] 检查 4：执行 and eax, 0x21 与 cmp eax, 0x21 之后 ===
(gdb) info registers rax eflags
rax            0x21                33
eflags         0x246               [ PF ZF IF ]
   ; ★ cmp 计算 0x21 - 0x21 = 0 -> ZF=1, PF=1，但 EAX 保持 0x21 未被破坏！
   ;   紧接着的 jne (ZF==0 才跳) 不会跳转，进入 score += 0x02！

=== [7] 函数返回前核对最终返回值与全部 4 个局部栈槽 ===
(gdb) info registers rax
rax            0x16                22
(gdb) x/4wx $rbp-0x10
0x7fffffffcf60: 0x00000008  0x00000020  0x00001337  0x00000016
```

第 43 课手算表格里的每一个值——`0x20` (`[ IF ]`)、`0x0` (`[ PF ZF IF ]`)、`0x1000` (`[ PF IF ]`)、`0x21` (`[ PF ZF IF ]`) 与最终返回 `0x16` (22)——全部一比特不差地得到了硬件实证！

> [!WARNING]
> **常见坑点与避坑指南：读反汇编时把 `test` 后面的 `je` 和 `jne` 逻辑彻底读反！**
> 这是零基础同学做逆向分析最容易犯的“方向感眩晕症”：
> - 看到 `if (perms & 0x20)`，脑子里会下意识觉得“命中（相等）就 `je`”。**大错特错！**
> - 请记住 **`je` 的真名是 `jz`（Jump if Zero，按位与结果为 0 时跳转）**！
>   - `test eax, 0x20` 后跟 **`je skip_branch`** → 当 Bit 5 **为 0（未命中）** 时才跳过 `if` 块，因此**顺序往下落入的才是 `if` 成立分支**！
>   - `test eax, 0x20` 后跟 **`jne hit_branch`** → 当 Bit 5 **为 1（命中）** 时直接跳去 `hit_branch`！
> - **逆向防晕铁律**：在脑海里永远把 `test` 后面的 `je` 翻译成 **`jz`（全零跳 / 未命中跳）**，把 `jne` 翻译成 **`jnz`（非零跳 / 命中跳）**，一辈子都不会看反！

---

## 三、揭开优化器的真正面目：`-O2` 下的 `TEST` 融合、子寄存器缩窄与四大实战惯用法

刚才的 `-O0` 反汇编固然清晰，但在真实的软件逆向、恶意样本分析与 CTF 赛题中，**99% 的目标程序都是开启优化（`-O2` / `/O2`）编译的**。

如果我们直接用 `-O2` 编译 `BitmaskExample.c`，因为 4 个局部变量全都是编译期已知常量，GCC 会施展**常量折叠（Constant Folding）**，把整份代码直接压扁成两条指令：

```asm
; gcc -O2 BitmaskExample.c -o bitmask_o2 的 main 反汇编结果
0000000000001040 <main>:
    1040:   f3 0f 1e fa             endbr64
    1044:   b8 16 00 00 00          mov    eax, 0x16      ; 编译期已算死：直接返回 22！
    1049:   c3                      ret
```

要想看到编译器在真实程序里对**运行时动态变量**施展的全部 `TEST` 绝技，我们必须把 `perms` 和 `dyn_mask` 变成**函数参数**，并让各个 `if` 分支触发外部调用。下面这份 `BitmaskPatterns.c` 在本地 GCC 13 `-O2` 下生成的汇编，堪称逆向工程师的“宝藏标本”：

### 1. 参数化位掩码实验 `BitmaskPatterns.c` 与 `-O2` 真实反汇编

```c
// BitmaskPatterns.c — 展示 -O2 下的真 TEST 融合、子寄存器缩窄、MSB 速查与德摩根优化
#include <stdint.h>

extern void on_exec(void);
extern void on_hidden(void);
extern void on_msb_set(void);
extern void on_read_and_exec(void);

// Linux System V AMD64: 第 1 参 perms 在 EDI，第 2 参 dyn_mask 在 ESI
void dispatch_by_flags(uint32_t perms, uint32_t dyn_mask) {
    if (perms & dyn_mask)                        on_exec();          // 模式 A: 动态掩码
    if (perms & 0x00001000U)                     on_hidden();        // 模式 B: Bit 12 掩码
    if (perms & 0x80000000U)                     on_msb_set();       // 模式 C: Bit 31 符号位
    if ((perms & 0x00000021U) == 0x00000021U)    on_read_and_exec(); // 模式 D: 多比特全命中
}
```

执行 `gcc -O2 -fno-stack-protector -mno-red-zone -c BitmaskPatterns.c -o pat_o2.o && objdump -d -M intel pat_o2.o`，我们得到了下面这段令人拍案叫绝的真实机器码：

```asm
0000000000000000 <dispatch_by_flags>:
   0:   f3 0f 1e fa             endbr64
   4:   53                      push   rbx              ; 保存 callee-saved 寄存器 RBX
   5:   89 fb                   mov    ebx, edi         ; 将 perms 备份到 EBX，确保跨 call 存活
   ; === 模式 A：if (perms & dyn_mask) ===
   7:   85 f7                   test   edi, esi         ; ★ 绝技 1：直接寄存器间非破坏性 AND！2 字节搞定！
   9:   75 15                   jne    20 <+0x20>       ; 命中(ZF=0) -> 跳去调用 on_exec()
   ; === 模式 B：if (perms & 0x00001000U) ===
   b:   f6 c7 10                test   bh, 0x10         ; ★ 绝技 2：8 位高字节子寄存器缩窄！BH 的 Bit 4 就是 EBX 的 Bit 12！
   e:   75 1a                   jne    2a <+0x2a>       ; 命中(ZF=0) -> 跳去调用 on_hidden()
   ; === 模式 C：if (perms & 0x80000000U) ===
  10:   85 db                   test   ebx, ebx         ; ★ 绝技 3：测 Bit 31 无需 0x80000000 立即数，2 字节直接刷新 SF！
  12:   78 1f                   js     33 <+0x33>       ; SF==1 (Bit 31 == 1) -> 跳去调用 on_msb_set()
   ; === 模式 D：if ((perms & 0x21) == 0x21) ===
  14:   f7 d3                   not    ebx              ; ★ 绝技 4：德摩根定律！(x & 0x21)==0x21 <=> (~x & 0x21)==0！
  16:   83 e3 21                and    ebx, 0x21        ; 检查目标位里有没有任意一位原本是 0（取反后变 1）
  19:   74 24                   je     3f <+0x3f>       ; 结果全为 0(ZF=1) -> 说明原本全是 1！跳去尾调用 on_read_and_exec()
  1b:   5b                      pop    rbx
  1c:   c3                      ret

   ; === 各命中分支的冷路径（调用外部函数后跳回继续执行后续检查） ===
  20:   e8 00 00 00 00          call   on_exec          ; 调用 on_exec()
  25:   f6 c7 10                test   bh, 0x10         ; 回来后立即测模式 B（注意 EBX 跨 call 毫发无损！）
  28:   74 e6                   je     10 <+0x10>
  2a:   e8 00 00 00 00          call   on_hidden        ; 调用 on_hidden()
  2f:   85 db                   test   ebx, ebx         ; 回来后立即测模式 C
  31:   79 e1                   jns    14 <+0x14>       ; SF==0 则跳过 on_msb_set
  33:   e8 00 00 00 00          call   on_msb_set       ; 调用 on_msb_set()
  38:   f7 d3                   not    ebx
  3a:   83 e3 21                and    ebx, 0x21
  3d:   75 dc                   jne    1b <+0x1b>
  3f:   5b                      pop    rbx              ; 恢复 RBX
  40:   e9 00 00 00 00          jmp    on_read_and_exec ; 尾调用优化（Tail Call）：用 jmp 替代 call+ret！
```

### 2. 逐条解剖四大逆向“必考绝技”

#### 绝技 1：真·非破坏性融合（`test edi, esi`）
在 `-O0` 里要写 `mov` + `and` + `test eax, eax` 三条指令；开启 `-O2` 后，编译器看穿了 `perms & dyn_mask` 的数值结果根本没存进任何变量，直接一条 **2 字节** `85 f7`（`test edi, esi`）同时完成按位与和置标志，**且 `EDI` 和 `ESI` 纹丝不动**！

#### 绝技 2：8 位高字节子寄存器缩窄（`test bh, 0x10` ≡ `perms & 0x1000`）
这是新手看反汇编最容易懵圈的地方——“源码里明明写着 `0x1000`，怎么反汇编变成了 `test bh, 0x10`？！”
画一张 `RBX` 寄存器切片图，瞬间豁然开朗：

```text
64位 RBX : [        高 32 位 (Bits 63..32)        |              32位 EBX (Bits 31..0)               ]
                                                  +-----------------+---------------+---------------+
32位 EBX :                                        |   Bits 31..16   |  BH (15..8)   |  BL (7..0)    |
                                                  +-----------------+---------------+---------------+
                                                                     ^
                                                                     |
             EBX 的 Bit 12 (0x00001000) == BH 的 Bit 4 (0x10) -------+

   写法对比：
   • test ebx, 0x1000  --> 机器码 f7 c3 00 10 00 00  (6 字节)
   • test bh,  0x10    --> 机器码 f6 c7 10           (3 字节！体积直接砍半，语义完全等价！)
```

只有 **`EAX/EBX/ECX/EDX`** 四个经典寄存器拥有 8 位高字节别名 **`AH/BH/CH/DH`**（对应 Bit 8–15），因此当你逆向看到 `test ah, 0x10` / `test bh, 0x04` / `test ch, 0x80` 时，**立刻把立即数左移 8 位（末尾补两个零）**还原回真实 32 位掩码：`test bh, 0x10` → `0x1000`；`test bh, 0x04` → `0x0400`；`test ch, 0x80` → `0x8000`！

#### 绝技 3：最高位/符号位速查（`test ebx, ebx` + `js`/`jns`）
源码写的是 `if (perms & 0x80000000U)`（检测 Bit 31），但编译器根本不屑生成 6 字节的 `test ebx, 0x80000000`！它只用 **2 字节** `85 db`（`test ebx, ebx`）把 `EBX` 与自身相与，结果就是 `EBX` 自己，其 Bit 31 会自动拷贝进 **`SF`（Sign Flag）**，随后一条 **`js`（Jump if Sign，`SF == 1`）** 或 **`jns`（`SF == 0`）** 干净利落地完成分流！

#### 绝技 4：德摩根定律全位检测（`not ebx; and ebx, 0x21; je`）
为什么检查 `(perms & 0x21) == 0x21` 变成了 `not` + `and` + `je`？
推一下真值表就懂了：
```text
perms 的 Bit 0 与 Bit 5 全部为 1
  <==>  (~perms) 的 Bit 0 与 Bit 5 全部为 0
  <==>  ((~perms) & 0x21) == 0
```
于是编译器用 `not ebx` + `and ebx, 0x21` 顺带刷新了 `ZF`，直接省掉一条 `cmp ebx, 0x21`！（注意前提是后面不再需要 `EBX` 的原值了，所以它可以放心执行破坏性的 `not` 和 `and`。）

### 3. GDB 实测铁证：亲眼见证 `-O2` 下 `TEST` 的非破坏性！

我们将 `pat_o2.o` 链接一个测试主函数，传入 `dispatch_by_flags(0x80001337U, 0x00000020U)`，在 GDB 中于 3 条 `test` 指令前后抓取真实寄存器与标志位：

```text
=== 实测 1：test edi, esi (0x80001337 & 0x20 = 0x20) ===
执行前: rdi = 0x80001337, rsi = 0x20, eflags = 0x246 [ PF ZF IF ]
执行后: rdi = 0x80001337, rsi = 0x20, eflags = 0x202 [ IF ]
  -> ★ RDI 丝毫未变！ZF 从 1 清为 0 -> jne 跳转执行 on_exec()！

=== 实测 2：test bh, 0x10 (0x13 & 0x10 = 0x10) ===
执行前: rbx = 0x80001337, eflags = 0x206 [ PF IF ]
执行后: rbx = 0x80001337, eflags = 0x202 [ IF ]
  -> ★ RBX (含 BH=0x13) 丝毫未变！0x10 仅含 1 个 1 -> PF=0, ZF=0 -> 不跳 je，执行 on_hidden()！

=== 实测 3：test ebx, ebx (检测 0x80001337 的 Bit 31) ===
执行前: rbx = 0x80001337, eflags = 0x206 [ PF IF ]
执行后: rbx = 0x80001337, eflags = 0x282 [ SF IF ]
  -> ★ eflags = 0x282 点亮了 SF (Bit 7)！jns 不跳转，执行 on_msb_set()！
```

> [!TIP]
> **逆向视角衔接：`test reg, reg` 搭配全家族 `Jcc` 的秒杀速查表**
> 在真实反汇编里，`test reg, reg` 的出场率甚至远高于 `test reg, imm`。以后看到 `test reg, reg`，请直接按后面的跳转指令一秒心算原 C 语义：
> - `test rax, rax` + `je` / `jne` → **`ptr == NULL`** / **`ptr != NULL`**（或 `ret == 0` / `ret != 0`）
> - `test eax, eax` + `js` / `jns` → **`(int)x < 0`** / **`(int)x >= 0`**（或无符号检测最高位 `x & 0x80000000`）
> - `test eax, eax` + `jg` / `jle` → **`(int)x > 0`** / **`(int)x <= 0`**（因为 `TEST` 恒清 `OF=0`，所以 `SF == OF` 退化成 `SF == 0`！）

---

## 四、双平台 ABI 实测对照：Linux System V AMD64 vs Windows x64（`ms_abi`）

OST2 Architecture 1001 强调学员必须同时具备阅读 **Windows x64（MSVC）** 与 **Linux System V AMD64（GCC/Clang）** 反汇编的双栖能力。我们在同一份 `BitmaskPatterns.c` 中用完全相同的函数体编写了两个版本，一个采用默认 Linux System V ABI，另一个加上 `__attribute__((ms_abi))` 强制按 Windows x64 ABI 生成，并写了一个桥接调用者 `caller_win64_bridge`：

```c
// 纯计算位掩码函数：完全一致的 C 逻辑，仅调用约定不同
__attribute__((noinline))
int eval_flags_sysv(uint32_t perms, uint32_t mask) {
    int out = 0;
    if (perms & mask)        out |= 1;
    if (perms & 0x00001000U) out |= 2;
    return out;
}

__attribute__((ms_abi, noinline))
int eval_flags_win64(uint32_t perms, uint32_t mask) {
    int out = 0;
    if (perms & mask)        out |= 1;
    if (perms & 0x00001000U) out |= 2;
    return out;
}

__attribute__((noinline))
int caller_win64_bridge(uint32_t a, uint32_t b) {
    return eval_flags_win64(a, b);
}
```

### 1. `-O0` 下双平台参数落栈与 Shadow Space 实测对比

```asm
; ========== [Linux System V AMD64 (-O0)] 参数经 EDI/ESI 传入，溢出到自身栈帧负偏移 ==========
0000000000000051 <eval_flags_sysv>:
  55:   55                      push   rbp
  56:   48 89 e5                mov    rbp, rsp
  59:   48 83 ec 18             sub    rsp, 0x18                ; 自己多开空间存放溢出的参数
  5d:   89 7d ec                mov    DWORD PTR [rbp-0x14], edi ; ★ 第 1 参 perms 存入 [rbp-0x14]
  60:   89 75 e8                mov    DWORD PTR [rbp-0x18], esi ; ★ 第 2 参 mask  存入 [rbp-0x18]
  63:   c7 45 fc 00 00 00 00    mov    DWORD PTR [rbp-0x4], 0x0  ; out = 0
  6a:   8b 45 ec                mov    eax, DWORD PTR [rbp-0x14]
  6d:   23 45 e8                and    eax, DWORD PTR [rbp-0x18]
  70:   85 c0                   test   eax, eax
  72:   74 04                   je     78 <eval_flags_sysv+0x27>
  74:   83 4d fc 01             or     DWORD PTR [rbp-0x4], 0x1  ; 原地 RMW 置位 Bit 0
  ...

; ========== [Windows x64 ms_abi (-O0)] 参数经 ECX/EDX 传入，溢出到调用者的 Shadow Space！ ==========
000000000000008d <eval_flags_win64>:
  91:   55                      push   rbp
  92:   48 89 e5                mov    rbp, rsp
  95:   48 83 ec 10             sub    rsp, 0x10                ; 只需为局部变量 out 开空间
  99:   89 4d 10                mov    DWORD PTR [rbp+0x10], ecx ; ★ 第 1 参直接写入正偏移 Shadow Space！
  9c:   89 55 18                mov    DWORD PTR [rbp+0x18], edx ; ★ 第 2 参直接写入正偏移 Shadow Space！
  9f:   c7 45 fc 00 00 00 00    mov    DWORD PTR [rbp-0x4], 0x0  ; out = 0
  a6:   8b 45 10                mov    eax, DWORD PTR [rbp+0x10]
  a9:   23 45 18                and    eax, DWORD PTR [rbp+0x18]
  ac:   85 c0                   test   eax, eax
  ae:   74 04                   je     b4 <eval_flags_win64+0x27>
  b0:   83 4d fc 01             or     DWORD PTR [rbp-0x4], 0x1
  ...

; ========== 调用者如何为 Windows x64 预留 32 字节 Shadow Space (-O0) ==========
00000000000000c9 <caller_win64_bridge>:
  ...
  db:   8b 55 f8                mov    edx, DWORD PTR [rbp-0x8] ; 第 2 参进 EDX
  de:   8b 45 fc                mov    eax, DWORD PTR [rbp-0x4]
  e1:   48 83 ec 20             sub    rsp, 0x20                ; ★ 必须在 call 前预留 32 字节 Shadow Space！
  e5:   89 c1                   mov    ecx, eax                 ; 第 1 参进 ECX
  e7:   e8 00 00 00 00          call   eval_flags_win64
  ec:   48 83 c4 20             add    rsp, 0x20                ; 调用完毕回收 32 字节 Shadow Space
```

### 2. `-O2` 下的无分支优化与意想不到的寄存器彩蛋！

再看完全相同的两个函数在 `-O2` 下生成的无分支（Branchless）版本：

```asm
; Linux System V (-O2): EDI, ESI
0000000000000050 <eval_flags_sysv>:
  54:   31 c0                   xor    eax, eax         ; out = 0 (2 字节清零惯用法)
  56:   85 f7                   test   edi, esi         ; 检测 perms & mask
  58:   0f 95 c0                setne  al               ; ★ 无分支！ZF==0 时 AL=1，否则 AL=0
  5b:   89 c2                   mov    edx, eax
  5d:   83 ca 02                or     edx, 0x2         ; 预先算好“如果命中 Bit 12 时的候选值 out|2”
  60:   81 e7 00 10 00 00       and    edi, 0x1000      ; ★ 6 字节！(因为 EDI 没有 8 位高字节别名！)
  66:   0f 45 c2                cmovne eax, edx         ; ★ 条件传送：若结果非零则采纳 out|2
  69:   c3                      ret

; Windows x64 ms_abi (-O2): ECX, EDX
0000000000000070 <eval_flags_win64>:
  74:   31 c0                   xor    eax, eax         ; out = 0
  76:   85 d1                   test   ecx, edx         ; 检测 perms & mask
  78:   0f 95 c0                setne  al               ; AL = (perms & mask) != 0
  7b:   89 c2                   mov    edx, eax
  7d:   83 ca 02                or     edx, 0x2
  80:   80 e5 10                and    ch, 0x10         ; ★ 仅 3 字节！因为 ECX 拥有高字节别名 CH！
  83:   0f 45 c2                cmovne eax, edx
  86:   c3                      ret

; Windows x64 调用者 (-O2): 无帧指针时预留 0x28 = 0x20 Shadow Space + 0x08 栈对齐
0000000000000090 <caller_win64_bridge>:
  94:   48 83 ec 28             sub    rsp, 0x28        ; 32B Shadow Space + 8B 对齐补齐
  98:   89 f9                   mov    ecx, edi         ; System V 第 1 参 -> Win64 第 1 参
  9a:   89 f2                   mov    edx, esi         ; System V 第 2 参 -> Win64 第 2 参
  9c:   e8 00 00 00 00          call   eval_flags_win64
  a1:   48 83 c4 28             add    rsp, 0x28
  a5:   c3                      ret
```

发现那个隐藏彩蛋了吗？在 `-O2` 下，**Windows x64 的 `eval_flags_win64` 竟然比 Linux System V 版本还短了 3 个字节**——正因为第 1 参数恰好落在 `ECX`（拥有高 8 位子寄存器 **`CH`**），编译器把 `and ecx, 0x1000`（6 字节）极限压榨成了 **`and ch, 0x10`（3 字节）**，而 Linux 的 `EDI` 没有高 8 位子寄存器（只有低 8 位 `DIL`），只能老老实实生成 6 字节的 `and edi, 0x1000`！

双平台核心对照一览表：

| 对比维度 | Linux System V AMD64 | Windows x64 (`ms_abi` / MSVC) |
| :--- | :--- | :--- |
| **整数参数寄存器顺序** | `RDI, RSI, RDX, RCX, R8, R9`（前 6 个） | `RCX, RDX, R8, R9`（前 4 个） |
| **32 位参数写法** | `EDI, ESI, EDX, ECX, R8D, R9D` | `ECX, EDX, R8D, R9D` |
| **Shadow Space（32 字节）** | **无** | **强制要求**：调用者在 `call` 前必须 `sub rsp, 0x20`（无 `push rbp` 时 `0x28`） |
| **`-O0` 参数溢出位置** | 被调用者自身局部栈帧负偏移（`[rbp-0x14]` 等） | 调用者预留的正偏移 Shadow Space（`[rbp+0x10]`, `[rbp+0x18]`） |
| **高字节缩窄优势（第 1 参）** | `EDI` 无高 8 位别名，测 Bit 8–15 需 32 位立即数 | `ECX` 有 `CH` 高 8 位别名，测 Bit 8–15 常缩窄成 `test/and ch, imm8` |

---

## 五、真实逆向现场映射与下节前瞻（第 45 课 `ShiftExample1.c`）

### 1. 在实战逆向工具（IDA / Ghidra / x64dbg / GDB）中遇到 `TEST` 的三大经典场景

学完本课，以后你在真实的 PE 或 ELF 二进制里看到下面这些模式，不需要看 F5 反编译伪代码就能直接秒懂：

1. **反调试检测（Windows 恶意软件分析）**：
   ```asm
   mov    rax, QWORD PTR gs:[0x60]     ; 读取当前进程 PEB（Process Environment Block）地址
   test   BYTE PTR [rax+0xbc], 0x70    ; 检测 PEB->NtGlobalFlag 是否含堆调试标志 0x70
   jne    anti_debug_exit              ; 任意一位被置位 -> 发现调试器，触发反制或退出！
   ```
   **绕过手法**：动态调试时在 `x64dbg` 中把 `[rax+0xbc]` 处内存清零，或在 `jne` 前手动修改 `ZF = 1`（或把 `jne` Patch 成 `nop`）。
2. **内存页权限与壳代码分析**：
   - 在 Windows 脱壳分析中，定位到 `VirtualProtect` 返回或参数构造处若出现 `test edx, 0x40`（`PAGE_EXECUTE_READWRITE`），或 Linux ELF 加载器里出现 `test eax, 0x4`（`PROT_EXEC`），通常直指代码自修改或动态解密载荷入口。
3. **操作系统内核与漏洞利用（Kernel Exploit）**：
   - 审查 x86-64 页表项（PTE）时，`test rax, 0x1` 检查 Present 位（页是否在内存），`test rax, 0x2` 检查 Read/Write 位，`test rax, 0x4` 检查 User/Supervisor 位（用户态是否可访问），`test rax, rax; js` 则检测 Bit 63（**NX / XD 不可执行位**！）。

### 2. 承前启后：布尔逻辑模块圆满收官，为何下一课紧接着学 **Bit Shifting（位移）**？

至此，OST2 Architecture 1001 的整个 **Boolean Logic（布尔逻辑，第 39–44 课）** 模块已经全部通关！我们手里已经握紧了五大按位利器：`AND`、`OR`、`XOR`、`NOT` 与 `TEST`。

但思考一个真实工程问题：**如果我们想检测第 `n` 位（`n` 是一个运行时变量，而不是写死的 `0x20`），或者想把状态字里 Bit 8–11 这 4 个连续比特提取出来当成 `0~15` 的普通整数使用，只靠 `AND`/`TEST` 够用吗？**

显然不够！你必须能把 `1` 往左推 `n` 格构造动态掩码（`1U << n`），也能把提取出来的 `(flags & 0x0f00) >> 8` 往右推 8 格对齐到最低位——这就是下一模块 **第 45 课 `Bit Shifting: ShiftExample1.c Intro`** 即将登场的 `SHL` / `SHR` / `SAR` 位移指令！

> [!TIP]
> **逆向视角衔接（第 45 课前瞻）**：
> 在真实反汇编中，**位掩码（`AND`/`TEST`）与位移（`SHL`/`SHR`/`SAR`）几乎形影不离**：
> - `shl eax, cl` + `test edx, eax` → 动态检测第 `n` 个比特位 `flags & (1U << n)`；
> - `shr eax, 8` + `and eax, 0xf` → 提取位域（Bitfield）中 Bit 8–11 的 4 位子字段！
> 带着本课建立的位平面直觉进入第 45 课，你会学得无比轻松。

---

## 课后动手小练习

### 练习 1：破译 `-O2` 优化后的“怪异”位掩码反汇编

你在逆向分析一个 Linux x86-64 ELF 二进制文件（System V AMD64 ABI，参数在 `EDI`、`ESI`）时，在某校验函数里看到如下 10 行精简汇编（Intel 语法）：

```asm
check_token:
    xor    eax, eax
    test   dil, 0x04
    je     done
    test   edi, edi
    jns    done
    mov    ecx, edi
    not    ecx
    test   ecx, 0x00000300
    jne    done
    mov    eax, 1
done:
    ret
```

请完成以下逆向还原任务：
1. 分别解释 `test dil, 0x04`、`test edi, edi` + `jns`、`not ecx; test ecx, 0x00000300; jne` 三段指令各自检查了 `EDI`（32 位无符号整数 `token`）的哪些比特位、要求它们是 `0` 还是 `1`？
2. 写出完全等价的 C 语言函数 `int check_token(uint32_t token)`。
3. 给出**最小的**能使 `check_token(token)` 返回 `1` 的 32 位十六进制输入值 `token`！

<details><summary>点击查看参考答案与解析</summary>

1. **逐段逆向剖析**：
   - **`test dil, 0x04` + `je done`**：
     - `DIL` 是 `EDI` 的最低 8 位（Bits 0–7）；`0x04` 是 Bit 2。
     - 若 Bit 2 为 `0`（`ZF=1`）则跳去 `done` 返回 `0`；因此必须满足 **`Bit 2 == 1`**（即 `(token & 0x00000004U) != 0`）。
   - **`test edi, edi` + `jns done`**：
     - `test edi, edi` 把 `EDI` 的 Bit 31 刷新进 `SF`；`jns` 在 `SF == 0` 时跳去 `done` 返回 `0`。
     - 因此必须满足 **`Bit 31 == 1`**（即 `(token & 0x80000000U) != 0`）。
   - **`mov ecx, edi; not ecx; test ecx, 0x00000300; jne done`**：
     - 经典的**德摩根定律全位检测**！`0x00000300` 对应 Bit 8（`0x100`）和 Bit 9（`0x200`）。
     - 若 `(~token) & 0x300 != 0`（`ZF=0`）则触发 `jne` 返回 `0`；因此要求 `(~token)` 的 Bit 8 和 Bit 9 必须**全为 0**，换言之 `token` 原本的 **Bit 8 与 Bit 9 必须全部为 `1`**（即 `(token & 0x00000300U) == 0x00000300U`）！

2. **等价 C 语言函数**：
   ```c
   #include <stdint.h>

   int check_token(uint32_t token) {
       if ((token & 0x00000004U) &&
           (token & 0x80000000U) &&
           ((token & 0x00000300U) == 0x00000300U)) {
           return 1;
       }
       return 0;
   }
   ```
   （其实这 4 个必为 1 的位合并起来也可以写成单句 `return (token & 0x80000304U) == 0x80000304U;`！）

3. **使函数返回 `1` 的最小无符号 32 位十六进制值**：
   - 将要求必须为 `1` 的 Bit 31、Bit 9、Bit 8、Bit 2 置 `1`，其余所有无关比特全部置 `0`：
   - `0x80000000 | 0x00000300 | 0x00000004` = **`0x80000304`**！

</details>

---

### 练习 2：看穿子寄存器缩窄陷阱（`CH` / `BH` / `AH` 还原）

某 Windows x64 二进制中（MSVC `/O2`，参数在 `ECX`, `EDX`, `R8D`, `R9D`），你在反汇编器里看到下面这段极短的权限判断函数：

```asm
is_special_mode:
    xor    eax, eax
    test   ch, 0x24
    setne  al
    ret
```

请回答：
1. `test ch, 0x24` 实际测试的是第 1 个 32 位参数 `ECX` 中的哪两个比特位？还原成 32 位十六进制掩码是多少？
2. 当调用者传入 `is_special_mode(0x00000400)` 和 `is_special_mode(0x00000024)` 时，返回值 `EAX` 分别是多少？
3. 如果同样一段 C 代码在 Linux System V AMD64 下编译（参数进 `EDI`），GCC 还能生成等价的 `test dh, 0x24` 吗？为什么？

<details><summary>点击查看参考答案与解析</summary>

1. **还原 `CH` 对应的 32 位位号与掩码**：
   - `CH` 是 `ECX` 的 **Bits 8–15**（次低字节）。
   - `0x24` 的二进制是 `0010_0100`，包含 `CH` 的 **Bit 2** 与 **Bit 5**。
   - 加上偏移 8，它们对应 32 位 `ECX` 的 **Bit 10（`2+8`）** 与 **Bit 13（`5+8`）**！
   - 32 位十六进制掩码只需把 `0x24` 左移 8 位（末尾补两个 `0`）：**`0x00002400U`**！
   - 等价 C 代码：`return (flags & 0x00002400U) != 0;`。

2. **两个输入的返回值**：
   - `is_special_mode(0x00000400)`：此时 `CH = 0x04`，`0x04 & 0x24 = 0x04 != 0`（`ZF=0`）→ `setne al` 置 `AL = 1` → **返回 `1`**！
   - `is_special_mode(0x00000024)`：注意 `0x24` 落在低字节 `CL` 里，此时高字节 `CH = 0x00`！`0x00 & 0x24 = 0`（`ZF=1`）→ `setne al` 置 `AL = 0` → **返回 `0`**！

3. **Linux System V AMD64 下为什么不能直接用 `DH`？**
   - 首先，`DH` 是 **`EDX`** 的高字节，根本不是 `EDI` 的一部分！
   - 其次，x86-64 架构中 **`EDI` 只有低 8 位别名 `DIL`，没有高 8 位（Bits 8–15）子寄存器别名**（历史上仅 `A/B/C/D` 四个 16 位寄存器拆出了 `AH/BH/CH/DH`）。因此 GCC 在 Linux 下要么直接用 6 字节 `test edi, 0x2400`，要么把 `EDI` 复制到 `EAX` 后再 `test ah, 0x24`。

</details>

---

### 练习 3：动手实操——在本地改写 `BitmaskExample.c` 触发符号位与反调试补丁模拟

请在本机临时目录完成以下两步小实验（做完后记得清理临时目录）：
1. 在 `BitmaskExample.c` 中新增第 5 项检查：把 `perms` 改为 `0x80001337U`，增加 `if (perms & 0x80000000U) { score += 0x40; }`，用 `-O0` 编译并在 GDB 中停在检查 5 的 `test eax, eax` 之后，验证 `eflags` 中 **`SF` 是否被点亮**，以及程序退出码是否变为 `86`（`0x56`）。
2. 在不修改 C 源码、不重新编译的前提下，仅用 GDB 在检查 2（`mask_mis = 0x08`）的 `je` 指令之前执行 `set $eflags &= ~(1 << 6)`（手动把 `ZF` 清零，模拟逆向中的动态爆破/绕过检测），观察 `score` 最终是否变成 `118`（`0x76`）！

<details><summary>点击查看参考答案与解析</summary>

1. **新增检查 5 的验证要点**：
   - 在本机 Linux x86-64 GCC 13 下，即使开启 `-O0`，编译器对最高位（Bit 31）检测 `if (perms & 0x80000000U)` 也会直接翻译为 `mov eax, DWORD PTR [rbp-0x8]; test eax, eax; jns ...`（不生成 `and eax, 0x80000000`）。因此停在检查 5 的 `test eax, eax` 之后时，`RAX` 仍为 `0x80001337`：
     - Bit 31 为 `1` → **`SF = 1`**；
     - 非零 → **`ZF = 0`**；
     - 低字节 `AL = 0x37`（二进制 `0011_0111`）含 **5** 个 `1`（奇数）→ **`PF = 0`**；
     - GDB 中 `info registers eflags` 实际显示 **`0x282 [ SF IF ]`**（其中 `0x80` 是 `SF`，`0x02` 是保留位，`0x200` 是 `IF`）。
     - *(补充：若换用其他显式保留 `and eax, 0x80000000` 指令的编译器，`EAX` 结果变为 `0x80000000`，低字节 `0x00` 含 0 个 `1`（偶数）才会点亮 `PF = 1`，此时 `eflags` 才会显示 `0x286 [ PF SF IF ]`。)*
   - 原 `score` 为 `0x16` (22)，加上 `0x40` (64) 得 **`0x56`（十进制 86）**。

2. **用 GDB 手动改 `ZF` 绕过检查 2 的动态调试命令示范**：
   ```bash
   # 启动 GDB 并设置 Intel 语法
   gdb -q ./bitmask_o0
   (gdb) set disassembly-flavor intel
   (gdb) disassemble main
   # 找到检查 2 的 je 指令地址（例如 *main+62）并下断点
   (gdb) b *main+62
   (gdb) run
   # 此时停在 je 前，eflags 应显示 [ PF ZF IF ]（ZF=1，原本会跳过 += 0x20）
   (gdb) info registers eflags
   # 手动将 RFLAGS 的 Bit 6 (ZF) 清零，阻止 je 跳转，强迫程序进入原本未命中的 if 分支（伪造“命中”执行 score += 0x20）！
   (gdb) set $eflags = $eflags & ~(1 << 6)
   (gdb) info registers eflags    # 确认 ZF 已消失：[ PF IF ]
   (gdb) continue
   # 程序正常退出，退出码从 86 (0x56) 变成了 86 + 32 = 118 (0x76)！
   ```
   这个小实验正是所有动态逆向破解（如绕过 `IsDebuggerPresent` / `NtGlobalFlag` 检查、绕过软件授权位校验）最核心的底层操作原理——**你刚刚亲手用一行标志位修改骗过了 CPU 的条件跳转！**

</details>

<!-- NEXT_STEP_NAV_START -->
---

> ⬅️ 上一课：[位掩码原理与 TEST 指令导学](./43-boolean-logic-bitmaskexample-c-intro-architecture-1001-x86.md) ｜ 📖 [本课目录](./README.md) ｜ ➡️ 下一课：[位移模块导入与 SHL/SHR 逻辑位移核心指令](./45-bit-shifting-shiftexample1-c-intro-architecture-1001-x86-6.md)
