# 第 51 课：MulDivExample1.c 逐行反汇编详解与乘除优化揭秘（Multiplication & Division: MulDivExample1.c Explanation）

> 📍 **当前位置**：[首页](../../README.md) › [🧭 通关向导](../../LEARNING-PATH.md) › [阶段 2](../README.md) › [2.1 x86-64 汇编主课（OST2 Arch1001）](./README.md) › 第 51 / 69 课

> | 项目 | 内容 |
> | :--- | :--- |
> | **所属阶段** | [阶段 2：汇编入门（x86-64 主线 & ARM 选修）](../README.md) |
> | **所属课程** | [2.1 x86-64 汇编主课 — OST2 Architecture 1001](./README.md)（第 51 / 69 课） |
> | **原视频 / 课程直达** | [Multiplication & Division: MulDivExample1.c Explanation - Architecture 1001: x86-64 Assembly](https://www.youtube.com/watch?v=dQcdrmMosGo&list=PLUFkSN0XLZ-m9B0DhHjkXd8foIMuZO1Gd&index=51)（[OST2 官网课程页](https://ost2.fyi/Arch1001)） |
> | **时长 / 章节范围** | `0:28`（OST2 Arch1001 乘除法模块收官篇：`MulDivExample1.c` 反汇编揭晓与核心结论提炼） |
> | **前置知识** | 第 45–49 课（移位指令 `SHL`/`SHR`/`SAR` 与 2 的幂乘除优化）、第 50 课（`MulDivExample1.c Intro`：`MUL`/`IMUL`/`DIV`/`IDIV`/`CDQ`/`CQO` 指令规则）、第 27 课（x86-64 调用约定） |
> | **资料溯源与严谨度** | 基于本集原视频元数据与对应核心逆向技术原理编写，原样本逐帧细节与偏移请对照原视频；本文所有可复现 C 源码、Intel/AT&T 双语法反汇编、`-O0`/`-O2` 优化对比、Windows x64 (`ms_abi`) 对照与 GDB 寄存器/`eflags` 快照均在 Ubuntu Linux x86-64 `gcc 13.3.0`、`objdump 2.42` 与 `gdb 15.0` 下实测采集验证。 |

---

## 本节学习目标

完成本课学习并亲手在本地编译与 GDB 单步验证全部实验后，你应当能够做到：

1. **吃透 `MulDivExample1.c` 的 C → x86-64 逐行映射**：能够把 C 语言中的有符号/无符号乘法（`*`）、除法（`/`）与取余（`%`）精准还原为 `imul`、`cdq`+`idiv`、`mov edx, 0`+`div` 或 `shl`/`sar`，并能在 Intel 语法与 AT&T 语法（`cdq` vs `cltd`、`cqo` vs `cqto`、`idiv` vs `idivl`）之间无障碍互译。
2. **精确追踪硬编码寄存器配对与标志位演变**：掌握 `EDX:EAX`（64 位被除数）和 `RDX:RAX`（128 位被除数）在 `cdq`/`cqo` 与 `div`/`idiv` 执行前后的比特级变化，并用 GDB 实证负数除法时 `EDX = 0xffffffff` 的符号扩展机理，以及 `DIV`/`IDIV` 执行后算术标志位**未定义**的硬件事实。
3. **辨析“单次 `idiv` 同时产出商和余数”与双平台 ABI 寄存器冲突**：看懂 `-O2` 如何把 `/` 与 `%` 合并为一次除法，并理解为何在 **Windows x64 ABI**（第 2 参数在 `RDX`）与 **Linux System V AMD64 ABI**（第 3 参数在 `RDX`）中，编译器必须在 `cdq` 之前紧急腾挪 `RDX`。
4. **识破逆向实战最高频的除法优化——魔数乘法（Magic Number Division）**：理解为何常量除法（如 `x / 5`）在现代编译器中不会生成昂贵的 `idiv`，而是变成看似神秘的 `imul rax, rax, 0x66666667` + `sar`，掌握在 IDA/Ghidra 反汇编中快速反推出原除数的直觉。

---

## 核心英文术语对照表

| 英文术语 | 中文含义 | 本课核心理解 |
| :--- | :--- | :--- |
| **Hardcoded / Implicit Operand** | 硬编码 / 隐式操作数 | `DIV`/`IDIV` 与单操作数 `MUL`/`IMUL` 强制绑定 `RAX`/`RDX`（或 `EAX`/`EDX`），无需也不允许在汇编中自由替换 |
| **Register Pair (`EDX:EAX` / `RDX:RAX`)** | 寄存器对（双倍宽被除数/乘积） | 把两个通用寄存器拼接成一个双倍宽度整数，高半部在 `EDX`/`RDX`，低半部在 `EAX`/`RAX` |
| **`CDQ` / `CLTD`** | 双字符号扩展为四字 | Intel 称 `cdq`，AT&T 称 `cltd`（机器码 `99`）；将 32 位 `EAX` 的符号位复制到 `EDX` 全 32 位，备战 32 位 `idiv` |
| **`CQO` / `CQTO`** | 四字符号扩展为八字 | Intel 称 `cqo`，AT&T 称 `cqto`（机器码 `48 99`）；将 64 位 `RAX` 的符号位复制到 `RDX` 全 64 位，备战 64 位 `idiv` |
| **Quotient & Remainder** | 商与余数 | 一次 `DIV`/`IDIV` 同时产出两个结果：商存入 `AL`/`AX`/`EAX`/`RAX`，余数存入 `AH`/`DX`/`EDX`/`RDX` |
| **Truncation Toward Zero** | 向零截断取整 | x86 `IDIV` 与 C99/C11 共同遵循的负数除法规则：`-23 / 5 = -4`（而非 `-5`），余数 `-3` 与被除数同号 |
| **Divide Error (`#DE`)** | 除法错误硬件异常 | 除数为 `0` **或** 商超出目标寄存器容纳范围（如 `INT_MIN / -1`）时由 CPU 触发，Linux 下表现为 `SIGFPE` |
| **Undefined Flags** | 未定义标志位 | Intel 手册明确规定：`DIV`/`IDIV` 执行后 `CF/OF/SF/ZF/AF/PF` 全部处于未定义状态，绝不可在其后直接跟条件跳转 |
| **Magic Number Division** | 魔数乘法除法优化 | 编译器用“乘以倒数定点数近似值 + 右移”（如 `imul 0x66666667` 替代 `/ 5`）消灭极慢的硬件 `idiv` 指令 |
| **Strength Reduction** | 强度削减 | 将高延迟运算（`imul`/`idiv`）替换为低延迟等价指令序列（`shl`/`sar`/`lea`/`sub`）的经典编译优化 |
| **Register Clobbering** | 寄存器覆写冲突 | 指令隐式改写某个仍在服役的寄存器（如 `cdq` 覆盖携带着函数参数的 `RDX`），迫使编译器提前备份该寄存器 |
| **Shadow Space (Home Space)** | 影子空间 | Windows x64 ABI 中由调用者在栈上预留的 32 字节（`0x20`）空间，`[rbp+0x10]`/`[rbp+0x18]` 常被用于转存 `RCX`/`RDX` 参数 |

---

## 一、为什么原视频只有 28 秒？——承上启下的验证闭环

在第 50 课《`MulDivExample1.c Intro`》（3 分 57 秒）中，OST2 课程已经把 x86-64 整数乘除的核心机械规则铺垫完毕：为什么必须使用**非 2 的幂**（例如 `* 3`、`/ 5`）才能逼出真正的 `imul`/`idiv`（防止编译器退化成第 45–49 课学过的 `shl`/`shr`/`sar`），以及 `DIV`/`IDIV` 令人头疼的硬编码寄存器规则。

因此第 51 课的原视频非常精炼（仅 `0:28`），它的课堂角色是**快速核对 `MulDivExample1.c` 的真实反汇编答案**：确认有符号乘法落为 `imul`、有符号除法落为 `cdq` + `idiv`、商从 `EAX` 取出、余数从 `EDX` 取出，并宣告“乘除法模块”正式收官。

但在真实的逆向工程战场（Linux ELF、Windows PE、恶意软件与 CTF 二进制）中，仅仅在 `-O0` 下认出 `imul` 和 `idiv` 还远远不够。为了让你学完本课就能独立应对实战中所有整数乘除反汇编形态，我们用一套**完整可复现的等价实验程序**，一口气打通以下五个递进层次：

1. **基础对照**：`mul_div_example()` 在 `-O0` 下如何将 `*`、`/`、`%` 和 `* 8` 分别映射为 `imul`、`cdq`+`idiv`（取 `eax`/`edx`）与 `shl`（含 Intel 与 AT&T 双语法）。
2. **负数实测**：用 GDB 单步追踪 `signed_div_mod(-23, 5)`，亲眼验证 `cdq` 把 `EDX` 填成 `0xffffffff`（而不是清零！）、`idiv` 产出商 `-4` / 余数 `-3`，以及 `eflags` 不可预测变化的实证。
3. **无符号 64 位对照**：`unsigned64_div_mod()` 如何用 `mov edx, 0x0` 清空 `RDX` 全 64 位并调用 64 位 `div`。
4. **双平台 ABI 冲突剖析**：为什么 `RDX` 撞车会同时发生在 Linux System V AMD64（第 3 参数）和 Windows x64（第 2 参数）中，编译器在 `-O0` 与 `-O2` 下分别怎样救场。
5. **Release 优化大 Boss 拆解**：为什么常量 `/ 5` 会变成神秘的 `imul rax, rax, 0x66666667` + `sar rax, 0x21`？

先看下面这张编译器翻译决策流程图，建立宏观地图：

```mermaid
flowchart TD
    A["C 源码整数乘除运算: a * b / a / b / a % b"] --> B{"除数或乘数是否为编译期常量?"}
    B -- "是, 且为 2 的幂" --> C["强度削减: 转为 SHL / SHR / SAR / AND"]
    B -- "是, 非 2 的幂" --> D{"具体运算类型?"}
    D -- "乘法" --> E["多操作数 IMUL 或 LEA+SHL+SUB 组合"]
    D -- "除法或取余" --> F["魔数乘法优化: IMUL 魔数 + SAR/SHR + 符号修正"]
    B -- "否, 运行期变量" --> G{"运算类型与符号性?"}
    G -- "乘法 (有符号/无符号)" --> H["2/3 操作数 IMUL (低位截断与无符号一致)"]
    G -- "有符号除法/取余" --> I["CDQ/CQO 符号扩展至 RDX:RAX 后执行 IDIV"]
    G -- "无符号除法/取余" --> J["XOR EDX, EDX 清零高半部后执行 DIV"]
    I --> K["结果提取: 商在 EAX/RAX, 余数在 EDX/RDX"]
    J --> K
```

---

## 二、完整可复现实验程序与 `MulDivExample1` 逐行反汇编

把下面的完整 C 代码保存为 `/tmp/muldiv_lab.c`。注意我们在 `mul_div_example()` 中特意将 `b = 3`、`d = 5` 设为局部变量而非直接写字面量 `prod / 5`，原因很快会在第五节揭晓——即使在 `-O0` 下，GCC 13 遇到字面量 `/ 5` 也会跳过 `idiv` 直接上魔数乘法！而使用变量除数能让我们在 Linux 下干净复现 OST2 课堂上最标准的 `imul` + `cdq` + `idiv` 教学形态。

### 1. 实验源码（`/tmp/muldiv_lab.c`）

```c
#include <stdio.h>
#include <stdint.h>

// 实验 1：与 OST2 Arch1001 MulDivExample1.c 核心语义等价的有符号乘除与取余
int mul_div_example(void) {
    int a = 0x100d;         // 4109（OST2 课程经典十六进制魔数）
    int b = 3;              // 非 2 的幂变量乘数 -> 触发 imul
    int d = 5;              // 非 2 的幂变量除数 -> 触发 cdq + idiv
    int prod = a * b;       // 4109 * 3 = 12327 (0x3027)
    int quot = prod / d;    // 12327 / 5 = 2465 (0x9a1)
    int rem  = prod % d;    // 12327 % 5 = 2
    int shift_mul = a * 8;  // 常量 2 的幂 -> 对比触发 shl eax, 3 (= 32872)
    return quot + rem + shift_mul; // 2465 + 2 + 32872 = 35339 (0x8a0b)
}

// 实验 2：有符号负数除法与取余（验证 CDQ 将 EDX 置为 0xFFFFFFFF 而非 0）
int signed_div_mod(int dividend, int divisor, int *rem_out) {
    int q = dividend / divisor;
    *rem_out = dividend % divisor;
    return q;
}

// 实验 3：无符号 64 位除法与取余（验证 128 位被除数 RDX:RAX 与 DIV）
uint64_t unsigned64_div_mod(uint64_t dividend, uint64_t divisor, uint64_t *rem_out) {
    uint64_t q = dividend / divisor;
    *rem_out = dividend % divisor;
    return q;
}

// 实验 4：常量除法（揭秘魔数乘法 0x66666667 如何替代 idiv 5）
int div_by_const5(int x) {
    return x / 5;
}

// 实验 5：Windows x64 ABI (ms_abi) 对照：第 2 参数在 RDX，与 idiv 硬编码冲突
__attribute__((ms_abi))
int div_win64(int dividend, int divisor) {
    return dividend / divisor;
}

int main(void) {
    int r1 = mul_div_example();
    int rem_s = 0;
    int q_s = signed_div_mod(-23, 5, &rem_s);
    uint64_t rem_u = 0;
    uint64_t q_u = unsigned64_div_mod(0x100000005ULL, 7ULL, &rem_u);
    int r_c5 = div_by_const5(12327);
    int r_w64 = div_win64(100, 7);

    printf("mul_div_example()            = %d (0x%x)\n", r1, r1);
    printf("signed_div_mod(-23, 5)       = q:%d, r:%d\n", q_s, rem_s);
    printf("unsigned64_div_mod(0x100000005, 7) = q:%llu (0x%llx), r:%llu\n",
           (unsigned long long)q_u, (unsigned long long)q_u, (unsigned long long)rem_u);
    printf("div_by_const5(12327)         = %d\n", r_c5);
    printf("div_win64(100, 7)            = %d\n", r_w64);
    return 0;
}
```

### 2. 编译与运行结果

```bash
gcc -Wall -Wextra -O0 -fno-stack-protector -mno-red-zone -g /tmp/muldiv_lab.c -o /tmp/muldiv_lab_o0
gcc -Wall -Wextra -O2 -fno-stack-protector -mno-red-zone /tmp/muldiv_lab.c -o /tmp/muldiv_lab_o2
/tmp/muldiv_lab_o0
```

**实测终端输出**：

```text
mul_div_example()            = 35339 (0x8a0b)
signed_div_mod(-23, 5)       = q:-4, r:-3
unsigned64_div_mod(0x100000005, 7) = q:613566757 (0x24924925), r:2
div_by_const5(12327)         = 2465
div_win64(100, 7)            = 14
```

### 3. `mul_div_example()` 完整逐行反汇编（Intel 语法主线）

执行 `objdump -d -M intel --disassemble=mul_div_example /tmp/muldiv_lab_o0` 得到如下实测汇编：

```nasm
0000000000001149 <mul_div_example>:
    ; === 函数序言：建立栈帧并开辟 32 字节局部变量区（7 个 int 共 28B + 4B 对齐空槽） ===
    1149:  f3 0f 1e fa            endbr64                              ; Intel CET 间接分支目标标记
    114d:  55                     push   rbp                           ; 保存旧帧指针 (RSP -= 8)
    114e:  48 89 e5               mov    rbp, rsp                      ; 建立当前栈帧基准 RBP = RSP
    1151:  48 83 ec 20            sub    rsp, 0x20                     ; 分配 32 字节栈空间（保持 16 字节对齐）

    ; === 初始化三个局部整数：a = 0x100d, b = 3, d = 5 ===
    1155:  c7 45 fc 0d 10 00 00   mov    DWORD PTR [rbp-0x4], 0x100d   ; a = 0x100d (4109)
    115c:  c7 45 f8 03 00 00 00   mov    DWORD PTR [rbp-0x8], 0x3      ; b = 3
    1163:  c7 45 f4 05 00 00 00   mov    DWORD PTR [rbp-0xc], 0x5      ; d = 5

    ; === C: int prod = a * b; (4109 * 3 = 12327 = 0x3027) ===
    ; 使用 2 操作数 IMUL：dest = dest * src，结果截断保留低 32 位存入 EAX（同时清零 RAX 高 32 位）
    116a:  8b 45 fc               mov    eax, DWORD PTR [rbp-0x4]      ; EAX = a = 0x0000100d
    116d:  0f af 45 f8            imul   eax, DWORD PTR [rbp-0x8]      ; ★ EAX = EAX * b = 0x00003027 (CF=0, OF=0)
    1171:  89 45 f0               mov    DWORD PTR [rbp-0x10], eax     ; prod = 12327

    ; === C: int quot = prod / d; (12327 / 5 = 2465 = 0x9a1) ===
    1174:  8b 45 f0               mov    eax, DWORD PTR [rbp-0x10]     ; 1) 被除数装入 EAX = 0x00003027
    1177:  99                     cdq                                  ; 2) ★ 符号扩展 EAX -> EDX:EAX (EDX = 0x00000000)
    1178:  f7 7d f4               idiv   DWORD PTR [rbp-0xc]           ; 3) ★ 有符号除法: (EDX:EAX) / d
                                                                       ;    商 -> EAX (0x9a1 = 2465), 余数 -> EDX (0x2)
    117b:  89 45 ec               mov    DWORD PTR [rbp-0x14], eax     ; 4) 取 EAX (商) 存入 quot

    ; === C: int rem = prod % d; (12327 % 5 = 2) ===
    ; 注意！-O0 未做公共子表达式消除，会笨拙地再执行一次完全相同的 cdq + idiv，但这次取的是 EDX！
    117e:  8b 45 f0               mov    eax, DWORD PTR [rbp-0x10]     ; 1) 再次加载被除数 EAX = 0x00003027
    1181:  99                     cdq                                  ; 2) 再次符号扩展 EDX = 0x00000000
    1182:  f7 7d f4               idiv   DWORD PTR [rbp-0xc]           ; 3) 再次有符号除法
    1185:  89 55 e8               mov    DWORD PTR [rbp-0x18], edx     ; 4) ★ 关键区别：取 EDX (余数 = 2) 存入 rem！

    ; === C: int shift_mul = a * 8; (4109 * 8 = 32872 = 0x8068) ===
    ; 乘数为编译期常量 2^3，即使 -O0 也直接优化为逻辑左移 3 位，根本不生成 imul！
    1188:  8b 45 fc               mov    eax, DWORD PTR [rbp-0x4]      ; EAX = a = 0x0000100d
    118b:  c1 e0 03               shl    eax, 0x3                      ; ★ EAX <<= 3 (等价于 * 8，仅 1 周期)
    118e:  89 45 e4               mov    DWORD PTR [rbp-0x1c], eax     ; shift_mul = 32872

    ; === C: return quot + rem + shift_mul; ===
    1191:  8b 55 ec               mov    edx, DWORD PTR [rbp-0x14]     ; EDX = quot (2465)
    1194:  8b 45 e8               mov    eax, DWORD PTR [rbp-0x18]     ; EAX = rem (2)
    1197:  01 c2                  add    edx, eax                      ; EDX = 2467
    1199:  8b 45 e4               mov    eax, DWORD PTR [rbp-0x1c]     ; EAX = shift_mul (32872)
    119c:  01 d0                  add    eax, edx                      ; EAX = 35339 (0x8a0b) 作为返回值
    119e:  c9                     leave                                ; mov rsp, rbp; pop rbp
    119f:  c3                     ret                                  ; 返回调用者
```

### 4. Intel 语法 vs AT&T 语法关键差异对照

如果你用默认 `objdump -d`（不加 `-M intel`）或在未切换语法的 GDB 里看同一段代码，会遇到乘除指令最容易让初学者懵圈的 **AT&T 助记符改名现象**：

| 机器码 | Intel 语法（OST2 / IDA / x64dbg） | AT&T 语法（GNU `objdump` 默认） | 核心差异说明 |
| :--- | :--- | :--- | :--- |
| `0f af 45 f8` | `imul eax, DWORD PTR [rbp-0x8]` | `imul -0x8(%rbp), %eax` | AT&T **源在前、目标在后**；目标寄存器 `%eax` 在右侧 |
| `99` | `cdq` | **`cltd`** | Convert Doubleword to Quadword vs Convert Long to Double (Long) |
| `48 99` | `cqo` | **`cqto`** | Convert Quadword to Octword（64 位版符号扩展到 `RDX:RAX`） |
| `f7 7d f4` | `idiv DWORD PTR [rbp-0xc]` | **`idivl -0xc(%rbp)`** | 内存操作数无寄存器指明宽度时，AT&T 用后缀 `b/w/l/q` 代替 `PTR` 修饰符 |
| `48 f7 75 e0` | `div QWORD PTR [rbp-0x20]` | **`divq -0x20(%rbp)`** | 64 位无符号除法，机器码带 `0x48`（`REX.W`）前缀 |

> [!TIP]
> **逆向视角衔接：一秒分辨反汇编里到底是除法 `/` 还是取余 `%`！**
> 在硬件层面，x86-64 **根本没有单独的取余指令**（不像高级语言有 `/` 和 `%` 两个运算符），无论是除法还是取余，底层执行的都是同一条 `DIV` 或 `IDIV`！
> 逆向分析时只需盯紧 **`div`/`idiv` 之后紧跟着哪一个寄存器被读取**：
> - 紧接着读 **`AL` / `AX` / `EAX` / `RAX`** → 原 C 代码求的是**商（`/`）**（如上文 `117b: mov [rbp-0x14], eax`）；
> - 紧接着读 **`AH` / `DX` / `EDX` / `RDX`** → 原 C 代码求的是**余数（`%`）**（如上文 `1185: mov [rbp-0x18], edx`）；
> - 两者都被后续指令读取（常见于 `-O2` 优化代码）→ 原 C 代码同时用了 `/` 和 `%`（例如进制转换、哈希桶定位、时间拆分 `sec / 60` 与 `sec % 60`）！

---

## 三、深潜硬件机理：`EDX:EAX` 寄存器配对、负数符号扩展与 GDB 实证

### 1. 为什么 `DIV`/`IDIV` 非要配对成双倍宽度？

在 x86 家族设计哲学里，乘法和除法互为精确逆运算：
- 两个 32 位整数相乘，最大可能得到 **64 位**乘积（因此单操作数 `mul r/m32` 把结果放进 `EDX:EAX`）；
- 相应地，32 位除法 `div`/`idiv r/m32` 要求被除数必须是 **64 位**（存放在 `EDX:EAX`），除以 32 位除数，得到 32 位商（`EAX`）和 32 位余数（`EDX`）。

下表总结了 x86-64 全部四个数据宽度的 `DIV`/`IDIV` 寄存器绑定规则与符号扩展指令：

| 除数宽度 (`r/mX`) | 被除数寄存器（双倍宽） | 商存放位置 | 余数存放位置 | 有符号前置扩展指令 (Intel / AT&T) | 无符号前置清零做法 |
| :--- | :--- | :--- | :--- | :--- | :--- |
| **8 位** (`r/m8`) | `AX` (16 位) | `AL` | `AH` | `cbw` / `cbtw` (`AL -> AX`) | `mov ah, 0` 或 `movzx ax, al` |
| **16 位** (`r/m16`) | `DX:AX` (32 位) | `AX` | `DX` | `cwd` / `cwtd` (`AX -> DX:AX`) | `xor dx, dx` |
| **32 位** (`r/m32`) | `EDX:EAX` (64 位) | `EAX` | `EDX` | **`cdq` / `cltd`** (`EAX -> EDX:EAX`) | `xor edx, edx` 或 `mov edx, 0` |
| **64 位** (`r/m64`) | `RDX:RAX` (128 位) | `RAX` | `RDX` | **`cqo` / `cqto`** (`RAX -> RDX:RAX`) | `xor edx, edx`（写 32 位自动清零高 32 位！） |

### 2. ASCII 比特级状态图：`-23 / 5` 在 `CDQ` 与 `IDIV` 前后的精准演变

很多初学者会误以为“除法前把 `EDX` 清零就行了”——这对**无符号除法 `DIV`** 是对的，但对**有符号负数 `IDIV`** 是毁灭性的错误！看看执行 `signed_div_mod(-23, 5, &rem_s)` 时寄存器里的每一个比特：

```text
=========================== 步骤 1：刚把 -23 装入 EAX，尚未执行 CDQ ===========================
  RDX (高 32 位 | 低 32 位 EDX)          RAX (高 32 位 | 低 32 位 EAX)
  +------------+------------+            +------------+------------+
  | 0x00007fff | 0xffffcea4 |            | 0x00000000 | 0xffffffe9 |  <-- EAX = -23 (Bit 31 = 1!)
  +------------+------------+            +------------+------------+
                 ^^^^^^^^^^                                           <-- 脏数据! 是残存的第 3 参数指针!
                 若此时直接 idiv，64 位被除数会变成 0xffffcea4_ffffffe9，直接触发商溢出崩溃 (#DE)!!

=========================== 步骤 2：执行 cdq (机器码 99) 之后 =================================
  动作：硬件读取 EAX 最高位 Bit 31 (= 1)，复制填满 EDX 的全部 32 位，同时清零 RDX 高 32 位!
  RDX (高 32 位 | 低 32 位 EDX)          RAX (高 32 位 | 低 32 位 EAX)
  +------------+------------+            +------------+------------+
  | 0x00000000 | 0xffffffff |            | 0x00000000 | 0xffffffe9 |
  +------------+------------+            +------------+------------+
                 |_______________________________________________|
                 拼接为 64 位有符号补码被除数 EDX:EAX = 0xffffffff_ffffffe9 (= -23)
  RFLAGS: 保持不变 (cdq 不修改任何标志位)

=========================== 步骤 3：执行 idiv DWORD PTR [rbp-0x18] (除数 = 5) 之后 =============
  数学计算（向零截断）：-23 = (-4) * 5 + (-3)
  RDX (余数写入 EDX，清零高 32 位)        RAX (商写入 EAX，清零高 32 位)
  +------------+------------+            +------------+------------+
  | 0x00000000 | 0xfffffffd | (= -3)     | 0x00000000 | 0xfffffffc | (= -4)
  +------------+------------+            +------------+------------+
  RFLAGS: CF/OF/SF/ZF/AF/PF 全部变为 UNDEFINED（实测从 [PF IF] 变成 [AF IF]）
```

### 3. 真实 GDB 单步调试实证

下面是在本地对 `/tmp/muldiv_lab_o0` 运行 GDB 采集的真实单步输出，精确印证上面 ASCII 图的每一个十六进制数字：

```bash
gdb -q /tmp/muldiv_lab_o0 \
  -ex "set disassembly-flavor intel" \
  -ex "b *signed_div_mod+25" -ex "run" \
  -ex "i r eax edx rdx rax eflags" -ex "si" \
  -ex "i r eax edx rdx rax eflags" -ex "si" \
  -ex "i r eax edx rdx rax eflags"
```

**实测 GDB 快照**：

```text
--- 1) 执行 cdq 之前（位于 0x5555555551b9: cdq） ---
eax            0xffffffe9          -23
edx            0xffffcea4          -12636              ; <-- 脏数据！第 3 参数 rem_out 指针低 32 位
rdx            0x7fffffffcea4      140737488342692
rax            0xffffffe9          4294967273
eflags         0x206               [ PF IF ]

--- 2) 执行 cdq 之后，执行 idiv 之前（位于 0x5555555551ba: idiv DWORD PTR [rbp-0x18]） ---
eax            0xffffffe9          -23
edx            0xffffffff          -1                  ; ★ 32 位全 1 符号扩展完成！
rdx            0xffffffff          4294967295          ; ★ 注意：写 32 位 EDX 自动清空了 RDX 高 32 位！
rax            0xffffffe9          4294967273
eflags         0x206               [ PF IF ]           ; ★ eflags 纹丝未动

--- 3) 执行 idiv 之后（位于 0x5555555551bd: mov DWORD PTR [rbp-0x4], eax） ---
eax            0xfffffffc          -4                  ; ★ 商 (Quotient) = -4
edx            0xfffffffd          -3                  ; ★ 余数 (Remainder) = -3
rdx            0xfffffffd          4294967293
rax            0xfffffffc          4294967292
eflags         0x212               [ AF IF ]           ; ★ 标志位不可预测变化（Intel SDM 定义为 Undefined）
```

### 4. 顺手核对：`MUL` / `IMUL` 与 `DIV` / `IDIV` 对 `RFLAGS` 标志位的完整规则

- **`MUL` / `IMUL` 对标志位的影响**：
  - **`CF` 和 `OF` 有明确定义且永远同步相等**：
    - 对于无符号 `MUL`：如果乘积的高半部（例如 `EDX`）为 `0`，则 `CF = OF = 0`；只要高半部非零（说明结果放不进低半部），就置 **`CF = OF = 1`**。
    - 对于有符号 `IMUL`（无论 1/2/3 操作数形式）：如果完整双倍宽乘积**恰好等于**截断后低半部的符号扩展结果（即没有发生有符号溢出），则 `CF = OF = 0`；一旦发生有符号溢出，立即置 **`CF = OF = 1`**。
  - `SF`、`ZF`、`AF`、`PF` 均为**未定义（Undefined）**！因此不要在 `imul` 之后指望用 `jz` 判断乘积是否为 0（应使用 `test eax, eax`），但可以用 `jo` / `jno`（Jump if Overflow）检测整数乘法溢出——现代安全编译器的 `__builtin_mul_overflow` 与 Rust Debug 溢出检查底层正是靠 `imul` + `jo` 实现的！
- **`DIV` / `IDIV` 对标志位的影响**：
  - `CF`、`OF`、`SF`、`ZF`、`AF`、`PF` **全部未定义**！
  - `DIV` / `IDIV` 不会通过 `OF=1` 来报告溢出，而是直接抛出硬件异常 **`#DE`（Divide Error，中断向量 0）**！

> [!WARNING]
> **常见坑点与真实漏洞：`#DE` 异常不止在“除以 0”时触发，`INT_MIN / -1` 也会让进程当场崩溃！**
> 许多 C/C++ 程序员（甚至资深开发者）做除法前只检查了 `if (divisor == 0) return -1;`，却彻底忘了 32 位有符号补码的不对称范围：`INT_MIN = -2147483648`（`0x80000000`），而最大正数 `INT_MAX = +2147483647`（`0x7fffffff`）。
> 当执行 `(-2147483648) / (-1)` 时，数学上的商是 `+2147483648`（`0x80000000`），**超出了 32 位有符号整数能表达的上限**！此时 CPU 执行 `idiv` 会立即触发硬件 `#DE` 异常，导致 Linux 进程收到 `SIGFPE (Floating point exception)` 崩溃、Windows 抛出 `STATUS_INTEGER_OVERFLOW`（或内核态直接 BSOD 蓝屏）！
> 在漏洞挖掘与模糊测试（Fuzzing）中，向协议解析器或图像处理库的 `a / b` 传入 `0x80000000` 与 `0xffffffff` 是极常见的 DoS（拒绝服务）崩溃向量；同时，手写汇编时若错把无符号清零 `xor edx, edx` 用在有符号负数 `idiv` 前，`-23` 就会变成正数 `0x00000000_ffffffe9`（`4294967273`），除以 `5` 算出荒谬的正商 `858993454` 甚至直接触发 `#DE` 商溢出！

---

## 四、无符号 64 位除法与双平台调用约定（System V vs Windows x64）冲突剖析

### 1. 无符号 64 位除法：为什么用 `mov edx, 0x0` 就能清零整个 64 位 `RDX`？

观察 `unsigned64_div_mod()` 的实测反汇编（`-O0`）：

```nasm
00000000000011d2 <unsigned64_div_mod>:
    11d6:  55                     push   rbp
    11d7:  48 89 e5               mov    rbp, rsp
    11da:  48 83 ec 28            sub    rsp, 0x28
    ; === System V AMD64 调用约定：参数 1=RDI(dividend), 参数 2=RSI(divisor), 参数 3=RDX(rem_out) ===
    11de:  48 89 7d e8            mov    QWORD PTR [rbp-0x18], rdi     ; 保存 dividend
    11e2:  48 89 75 e0            mov    QWORD PTR [rbp-0x20], rsi     ; 保存 divisor
    11e6:  48 89 55 d8            mov    QWORD PTR [rbp-0x28], rdx     ; ★ 保存第 3 参数指针 rem_out（马上会覆盖 RDX!）

    ; === C: uint64_t q = dividend / divisor; ===
    11ea:  48 8b 45 e8            mov    rax, QWORD PTR [rbp-0x18]     ; 低 64 位装入 RAX = 0x100000005
    11ee:  ba 00 00 00 00         mov    edx, 0x0                      ; ★ 巧妙！写 32 位 EDX 自动清零高 32 位 -> RDX = 0！
    11f3:  48 f7 75 e0            div    QWORD PTR [rbp-0x20]          ; ★ 128 位无符号除法 (RDX:RAX) / divisor
                                                                       ;    商 -> RAX (0x24924925), 余数 -> RDX (2)
    11f7:  48 89 45 f8            mov    QWORD PTR [rbp-0x8], rax      ; q = 商
```

看 `11ee` 行的机器码 `ba 00 00 00 00`（5 字节，`mov edx, 0x0`；在 `-O2` 下还会进一步缩短为 2 字节的 `31 d2`，即 `xor edx, edx`）！由于 x86-64 规定**任意写入 32 位子寄存器的指令都会隐式清零高 32 位**，所以编译器压根不需要带 `REX.W` 前缀的 `mov rdx, 0` 或 `xor rdx, rdx` 来清零 64 位被除数的高半部。

### 2. `-O2` 优化如何一箭双雕 + 双平台调用约定的 `RDX` 抢位大战！

当我们在 `-O2` 下同时对比 **Linux System V AMD64**（`signed_div_mod`）与 **Windows x64 ABI**（`div_win64`，使用 GCC 的 `__attribute__((ms_abi))` 精确模拟 MSVC x64 调用约定）时，你会看到一幕极具美感的编译器“寄存器腾挪术”：

**Linux System V AMD64 (`signed_div_mod` `-O2` 实测)**：
- 入口参数分布：`EDI = dividend`，`ESI = divisor`，**`RDX = rem_out`**（第 3 参数恰好占用 `RDX`！）

```nasm
0000000000001200 <signed_div_mod>:
    1200:  f3 0f 1e fa            endbr64
    1204:  89 f8                  mov    eax, edi                      ; 第 1 参数 dividend -> EAX
    1206:  48 89 d1               mov    rcx, rdx                      ; ★ 紧急避让！把第 3 参数指针 RDX 转移到 RCX
    1209:  99                     cdq                                  ; 现在可以放心覆盖 EDX: EAX 符号扩展 -> EDX:EAX
    120a:  f7 fe                  idiv   esi                           ; ★ 仅执行一次 idiv! 商 -> EAX，余数 -> EDX
    120c:  89 11                  mov    DWORD PTR [rcx], edx          ; 把余数 EDX 写入 *rem_out ([rcx])
    120e:  c3                     ret                                  ; 返回值商已经稳稳躺在 EAX 里！
```

**Windows x64 ABI (`div_win64` `-O0` 与 `-O2` 实测对照)**：
- 入口参数分布：`ECX = dividend`，**`EDX = divisor`**（第 2 参数恰好占用 `RDX`！），调用方还在栈上预留了 32 字节 **Shadow Space**。

```nasm
; --- Windows x64 ABI (-O0 实测)：利用调用方预留的 Shadow Space 转存参数 ---
0000000000001240 <div_win64>:
    1240:  f3 0f 1e fa            endbr64
    1244:  55                     push   rbp
    1245:  48 89 e5               mov    rbp, rsp
    1248:  89 4d 10               mov    DWORD PTR [rbp+0x10], ecx     ; ★ 把第 1 参数 ECX 存入 Shadow Space 第 1 槽！
    124b:  89 55 18               mov    DWORD PTR [rbp+0x18], edx     ; ★ 把第 2 参数 EDX(除数) 存入 Shadow Space 第 2 槽！
    124e:  8b 45 10               mov    eax, DWORD PTR [rbp+0x10]     ; EAX = dividend
    1251:  99                     cdq                                  ; 安全覆盖 EDX（除数已备份在 [rbp+0x18]）
    1252:  f7 7d 18               idiv   DWORD PTR [rbp+0x18]          ; 除以备份在 Shadow Space 的除数
    1255:  5d                     pop    rbp
    1256:  c3                     ret

; --- Windows x64 ABI (-O2 实测)：零栈操作，寄存器原地接力换位 ---
0000000000001250 <div_win64>:
    1250:  f3 0f 1e fa            endbr64
    1254:  89 c8                  mov    eax, ecx                      ; 第 1 参数 ECX(被除数) -> EAX，腾出 ECX！
    1256:  89 d1                  mov    ecx, edx                      ; ★ 第 2 参数 EDX(除数) -> ECX，保护除数不被 cdq 破坏！
    1258:  99                     cdq                                  ; EAX -> EDX:EAX（正式覆写 EDX）
    1259:  f7 f9                  idiv   ecx                           ; (EDX:EAX) / ECX -> 商入 EAX
    125b:  c3                     ret
```

把这两个 ABI 的 `div` 场景并列对比，你以后看任何跨平台二进制都能一眼识破：

| 对比维度 | Linux System V AMD64 ABI | Windows x64 ABI (`ms_abi` / MSVC) |
| :--- | :--- | :--- |
| **前 4 个整数参数寄存器** | `RDI`, `RSI`, **`RDX`**, `RCX`（后接 `R8`, `R9`） | `RCX`, **`RDX`**, `R8`, `R9` |
| **与 `DIV`/`IDIV` 冲突的参数** | **第 3 参数**（`RDX`） | **第 2 参数**（`RDX`，双参除法函数几乎 100% 必撞车！） |
| **未优化 (`-O0`/`/Od`) 参数转存地** | 本函数栈帧负偏移（`[rbp-0x14]` 等） | 调用方预留的 **Shadow Space** 正偏移（`[rbp+0x10]`、`[rbp+0x18]` 或 `[rsp+0x8]`、`[rsp+0x10]`） |
| **优化 (`-O2`) 常见避让特征** | 除法前常见 `mov rcx, rdx` 或 `mov r8, rdx` | 几乎标配两连拍：`mov eax, ecx` 紧跟 `mov ecx, edx` 再接 `cdq` + `idiv ecx` |

---

## 五、逆向实战高能预警：为什么真实 Release 程序里几乎见不到 `idiv 5`？

还记得第二节开头留下的伏笔吗？在现代 x86-64 CPU 上，一条整数乘法 `imul` 延迟大约只有 **3 个时钟周期**，而一条硬件 `idiv` 的延迟高达 **20–90 个时钟周期**且难以流水线化！

因此，只要除数是**编译期已知常量**（例如 `x / 5`、`x / 10`、`x / 3`），GCC、Clang 和 MSVC 都会动用数学武器——**魔数乘法（Magic Number Division，由 Granlund & Montgomery 在 1994 年系统提出）**：把除以常量 $d$ 改写成“乘以预先算好的定点倒数 $M \approx \lceil 2^k / d \rceil$，再右移 $k$ 位”！

来看我们实测的 `div_by_const5(int x)` 在 `-O2` 下的反汇编（只有 6 条指令，连一条 `idiv` 都没有！）：

```nasm
0000000000001230 <div_by_const5>:
    1230:  f3 0f 1e fa            endbr64
    1234:  48 63 c7               movsxd rax, edi                      ; RAX = (int64_t)x（符号扩展 32 -> 64 位）
    1237:  c1 ff 1f               sar    edi, 0x1f                     ; EDI = 符号掩码（x >= 0 时为 0；x < 0 时为 -1）
    123a:  48 69 c0 67 66 66 66   imul   rax, rax, 0x66666667          ; ★ 核心魔数！0x66666667 = 1,717,986,919
    1241:  48 c1 f8 21            sar    rax, 0x21                     ; ★ 算术右移 33 位 (0x21 = 33)，等价于除以 2^33
    1245:  29 f8                  sub    eax, edi                      ; 负数修正：x < 0 时减去 -1 (即 +1)，实现向零截断
    1247:  c3                     ret                                  ; 返回值 EAX = x / 5
```

这个神秘数字 `0x66666667` 到底是怎么来的？拿计算器一算就瞬间祛魅：

$$\frac{2^{33}}{5} = \frac{8,589,934,592}{5} = 1,717,986,918.4 \xrightarrow{\text{向上取整}} 1,717,986,919 = \texttt{0x66666667}$$

于是，对任意 32 位整数 $x$（代入本实验 `x = 12327`）：
1. `12327 * 0x66666667 = 21,177,624,750,513`
2. 算术右移 33 位（除以 $2^{33} = 8,589,934,592$）：`21,177,624,750,513 >> 33 = 2465`
3. 因为 `12327 >= 0`，符号掩码 `EDI = 0`，`2465 - 0 = 2465` —— 与 `12327 / 5` 精确相等！
4. 如果是负数 `x = -23`：`-23 * 0x66666667 = -39,513,699,137`，算术右移 33 位向负无穷舍入得到 `-5`，最后 `sub eax, -1`（即 `-5 - (-1) = -4`），完美还原向零截断的 `-4`！

> [!TIP]
> **逆向视角衔接：在反汇编中秒杀魔数除法的速查公式**
> 当你在 IDA、Ghidra 或调试器里突然看到一段没有明显业务含义的“**乘以一个长相工整的 32 位十六进制大常数 + 右移 32+k 位**”，八成不是加密算法，而是编译器生成的**常量整数除法**！
> 反推原除数 $d$ 的心算公式极其简单：
> $$d \approx \frac{2^{\text{总右移位数}}}{\text{魔数}}$$
> 记住几个逆向实战里出场率最高的“常客魔数”，下次一眼认出：
> - **`0x55555556`** + 右移 `32` 位 → $2^{32} / \texttt{0x55555556} = 3$ → **`/ 3`**
> - **`0x66666667`** + 右移 `33` 位（`0x21`）→ $2^{33} / \texttt{0x66666667} = 5$ → **`/ 5`**
> - **`0x66666667`** + 右移 `34` 位（`0x22`）→ $2^{34} / \texttt{0x66666667} = 10$ → **`/ 10`**（十进制转字符串 `itoa`、`printf` 的标志性特征！）
> - **`0x2aaaaaab`** + 右移 `32` 位 → $2^{32} / \texttt{0x2aaaaaab} = 6$ → **`/ 6`**
> - **`0xcccccccd`**（无符号）+ 右移 `35` 位 → $2^{35} / \texttt{0xcccccccd} = 10$ → **无符号 `/ 10`**
> 同样地，如果你看到 `shl rax, 3; sub rax, rdx`（先乘 8 再减自身），或者 `lea eax, [rax + rax*2]`（自身加自身的 2 倍），那是编译器在用移位和 `LEA` 做 `* 7` 和 `* 3` 的乘法强度削减！

---

## 课后动手小练习

### 练习 1：手工推演有符号与无符号除法的寄存器状态

假设进入下面两段汇编片段前，寄存器初始值为：`RAX = 0x00000000_ffffffe7`（其中 `EAX = -25` 补码 / 无符号 `4294967271`），`RDX = 0xdeadbeef_12345678`，`ECX = 0x00000004`（`4`）。

```nasm
; 片段 A（有符号）
cdq
idiv ecx

; 片段 B（无符号，假设从同一初始状态开始）
xor edx, edx
div ecx
```

请不借助调试器，分别写出片段 A 与片段 B 执行完毕后 `RAX` 和 `RDX` 的完整 64 位十六进制值，并解释如果粗心在片段 A 里误把 `cdq` 写成了 `xor edx, edx` 会发生什么。

<details><summary>点击查看参考答案与解析</summary>

1. **片段 A（`cdq` + `idiv ecx`）**：
   - `EAX = 0xffffffe7` 最高位为 `1`（有符号值为 `-25`），`cdq` 把 `EDX` 填满 `0xffffffff` 并自动清零 `RDX` 高 32 位，此时 64 位有符号被除数 `EDX:EAX = 0xffffffff_ffffffe7 = -25`。
   - 有符号除以 `ECX = 4`（向零截断）：商 `-25 / 4 = -6`（32 位补码 `0xfffffffa`），余数 `-25 % 4 = -1`（32 位补码 `0xffffffff`）。
   - 由于 32 位 `idiv` 写入 `EAX` 和 `EDX` 时会清零高 32 位，最终：
     - **`RAX = 0x00000000_fffffffa`**（有符号 `-6`）
     - **`RDX = 0x00000000_ffffffff`**（有符号 `-1`）
2. **片段 B（`xor edx, edx` + `div ecx`）**：
   - `xor edx, edx` 将整个 `RDX` 清零，此时 64 位无符号被除数 `EDX:EAX = 0x00000000_ffffffe7 = 4,294,967,271`。
   - 无符号除以 `4`：`4,294,967,271 = 1,073,741,817 × 4 + 3`（十六进制 `0xffffffe7 >> 2 = 0x3ffffff9`，余 `3`）。
   - 最终：
     - **`RAX = 0x00000000_3ffffff9`**
     - **`RDX = 0x00000000_00000003`**
3. **如果在片段 A 误将 `cdq` 写成 `xor edx, edx`**：
   - `idiv` 会把 `EDX:EAX = 0x00000000_ffffffe7` 当成一个巨大的**正数** `+4,294,967,271` 去除以 `4`，算出的商是 `+1,073,741,817`（`0x3ffffff9`，仍在 32 位正数范围内所以不会崩溃，而是**静默产出完全错误的商与正余数 `+3`**）！而若除数是 `1` 或 `2`，商将超过 `0x7fffffff`，直接触发 `#DE`（`SIGFPE`）异常崩溃！

</details>

---

### 练习 2：反汇编破案——还原这段 `-O2` 函数的 C 源码

在一次逆向分析中，你在 Linux x86-64 ELF 文件里看到了如下短短 9 条指令（8 条运算指令 + `ret`）的无符号函数（Intel 语法）：

```nasm
mystery_func:
    mov    eax, edi
    mov    ecx, 0xcccccccd
    imul   rax, rcx
    shr    rax, 0x23
    lea    edx, [rax + rax*4]
    add    edx, edx
    sub    edi, edx
    mov    eax, edi
    ret
```

请逐行注释它的数学含义，并还原出对应的单行 C 语言函数源码！

<details><summary>点击查看参考答案与解析</summary>

1. **逐行数学拆解**：
   - `mov eax, edi`：把第 1 参数（无符号 32 位 `uint32_t x`）装入 `EAX`，同时利用 32 位写入清零 `RAX` 高 32 位，实现零扩展 `uint64_t(x)`。
   - `mov ecx, 0xcccccccd` + `imul rax, rcx` + `shr rax, 0x23`：魔数乘法！`0x23 = 35`，用速查公式计算 $2^{35} / \texttt{0xcccccccd} = 34,359,738,368 / 3,435,973,837 \approx 10.0$。因此这一步精确算出商 **`q = x / 10`** 存放在 `RAX`！
   - `lea edx, [rax + rax*4]`：利用 `LEA` 一步算出 `EDX = q * 5`。
   - `add edx, edx`：`EDX = (q * 5) * 2 = q * 10`。
   - `sub edi, edx`：`EDI = x - (x / 10) * 10` —— 这正是 **`x % 10`**！
   - `mov eax, edi` + `ret`：将余数作为返回值返回。

2. **还原出的原始 C 代码**：

```c
#include <stdint.h>

uint32_t mystery_func(uint32_t x) {
    return x % 10;
}
```

这是编译器在 `-O2` 下对常量取模 `x % 10` 的教科书级套路：**先用魔数乘法算出商 `q = x / 10`，再用 `LEA`/`ADD` 算出 `q * 10`，最后用原值减去 `q * 10` 得到余数**，全程避开昂贵的硬件 `div` 指令！

</details>

---

### 练习 3：动手实测 `INT_MIN / -1` 的 `#DE` 异常行为

请在 `/tmp/test_de.c` 编写一个包含 `volatile int a = -2147483648; volatile int b = -1; return a / b;` 的最小程序（使用 `volatile` 防止编译器在编译期折叠优化），编译运行并在 GDB 中捕捉崩溃信号，观察触发异常时 `RIP` 指向哪一条指令以及 `EAX`/`EDX` 的值。（实验结束后记得 `rm -f /tmp/test_de*` 清理临时文件。）

<details><summary>点击查看参考答案与解析</summary>

1. **实验代码与编译运行命令**：

```bash
cat << 'EOF' > /tmp/test_de.c
#include <stdio.h>
#include <limits.h>

int main(void) {
    volatile int a = INT_MIN;   // -2147483648 (0x80000000)
    volatile int b = -1;        // 0xffffffff
    int c = a / b;              // 商 +2147483648 溢出 32 位有符号上限 -> 触发 #DE！
    printf("%d\n", c);
    return 0;
}
EOF
gcc -O0 -g /tmp/test_de.c -o /tmp/test_de
gdb -batch -q /tmp/test_de -ex "set disassembly-flavor intel" -ex "run" -ex "x/2i \$rip" -ex "i r eax edx ecx"
rm -f /tmp/test_de.c /tmp/test_de
```

2. **预期观察到的核心现象**：
   - GDB 会报告 **`Program received signal SIGFPE, Arithmetic exception.`**；
   - `$rip` 精确停在 **`idiv ecx`**（或 `idiv DWORD PTR [rbp-...]`，视编译器是否先将 `volatile` 除数载入寄存器而定；因为 `#DE` 属于 Fault 类型异常，异常发生时指令未完成提交，保存的 `RIP` 指向触发故障的 `idiv`）；
   - 此时用 `i r eax edx ecx` 可看到 `EAX = 0x80000000`（`INT_MIN`），`EDX = 0xffffffff`（由前一条 `cdq` 符号扩展得到），除数寄存器 `ECX`（若生成的是内存操作数则对应栈内存）为 `0xffffffff`（`-1`）。尽管除数并不为 0，硬件依然因商溢出抛出 `#DE`！

</details>

<!-- NEXT_STEP_NAV_START -->
---

> ⬅️ 上一课：[乘除法模块导入与 IMUL/MUL/IDIV/DIV 指令全景](./50-multiplication-and-division-muldivexample1-c-intro-archite.md) ｜ 📖 [本课目录](./README.md) ｜ ➡️ 下一课：[CISC 特色指令之 REP STOS 与 ArrayLocalVariable2.…](./52-cool-instructions-rep-stos-arraylocalvariable2-c-intro-arc.md)
