# 第 50 课：乘除法模块导入与 IMUL/MUL/IDIV/DIV 指令全景（Multiplication & Division: MulDivExample1.c Intro）

> 📍 **当前位置**：[首页](../../README.md) › [🧭 通关向导](../../LEARNING-PATH.md) › [阶段 2](../README.md) › [2.1 x86-64 汇编主课（OST2 Arch1001）](./README.md) › 第 50 / 69 课

> | 项目 | 内容 |
> | :--- | :--- |
> | **所属阶段** | [阶段 2：汇编入门（x86-64 主线 & ARM 选修）](../README.md) |
> | **所属课程** | [2.1 x86-64 汇编主课 — OST2 Architecture 1001](./README.md)（第 50 / 69 课） |
> | **原视频 / 课程直达** | [YouTube 第 50 课原视频](https://www.youtube.com/watch?v=AAMC5-jk8gg&list=PLUFkSN0XLZ-m9B0DhHjkXd8foIMuZO1Gd&index=50) ｜ [OST2 官网课程主页](https://ost2.fyi/Arch1001) |
> | **时长 / 章节范围** | `3:57`（Multiplication & Division 乘除法模块 — `MulDivExample1.c` 导学与指令全景篇） |
> | **前置知识** | 第 3–8 课（通用寄存器 64/32/16/8 位别名与 `add`/`sub`）、第 27 课（Windows x64 与 System V AMD64 调用约定）、第 45–49 课（位移位优化与 `cdq` 符号扩展） |
> | **资料溯源与严谨度** | 基于本集原视频元数据与对应核心逆向技术原理编写，原样本逐帧细节与偏移请对照原视频；本文围绕 OST2 Architecture 1001 乘除法模块核心主题（`MUL`/`IMUL`/`DIV`/`IDIV`、`EDX:EAX`/`RDX:RAX` 拼接对与 `#DE` 除法异常），采用等价可复现教学代码 `MulDivExample1.c` 及专项验证程序在本地 Linux x86-64 GCC 13 (`-O0`/`-O2`/`ms_abi`) 与 GDB 15 下实测采集输出，并同步对比 Windows MSVC x64 行为差异。 |

---

## 本节学习目标

完成本课的指令体系研读、硬件异常实测与 `MulDivExample1.c` 课前手算预测后，你应当能够做到：

1. **吃透 `MUL` 与 `IMUL` 的全部操作数形态及寄存器规则**：分清单操作数 `mul`/`imul` 的硬编码双倍位宽乘积（`EDX:EAX`、`RDX:RAX`）与 `imul` 独有的双操作数/三操作数截断形式，并从数学上解释**为何编译器连 `unsigned int` 乘法也普遍选用双操作数 `imul`**。
2. **精准掌握 `DIV` 与 `IDIV` 的硬编码拼接寄存器契约**：熟练背诵 8/16/32/64 位除法对应的被除数输入对、商（`AL`/`AX`/`EAX`/`RAX`）与余数（`AH`/`DX`/`EDX`/`RDX`）输出位，做到绝不错混 `div` 前的 **`xor edx, edx`（零扩展）** 与 `idiv` 前的 **`cdq`/`cqo`（符号扩展）**。
3. **识别除法指令与双平台调用约定冲突以及 `#DE` 硬件崩溃根源**：讲清为何 **Windows x64** 下双参除法函数必须先把第 2 参数从 `EDX` 挪走再执行 `cdq; idiv`；并用 GDB 亲眼验证“除零、商溢出、`INT32_MIN / -1`”三大触发 `#DE`（`SIGFPE`）的致命条件。
4. **完成等价教学代码 `MulDivExample1.c` 的课前手算预测与 `-O2` 优化前瞻**：为第 51 课逐行拆解反汇编做好准备，同时提前认识编译器把“除以非 2 的幂常量（如 `/ 6`）”替换为“魔数乘法（`imul 0x2aaaaaab`）”的高阶逆向特征。

---

## 核心英文术语对照表

| 英文术语 | 中文含义 | 本课核心理解 |
| :--- | :--- | :--- |
| **Unsigned Multiply (`MUL`)** | 无符号乘法指令 | 仅支持单操作数（`mul r/m`），把隐式寄存器 `AL/AX/EAX/RAX` 与源操作数相乘，产出双倍位宽无符号乘积 |
| **Signed Multiply (`IMUL`)** | 有符号乘法指令 | 拥有 1/2/3 操作数三种形态；2/3 操作数形态仅保留低 $N$ 位且不污染 `EDX`，是现代编译器最常用的乘法指令 |
| **Unsigned Divide (`DIV`)** | 无符号除法指令 | 单操作数（除数 `r/m`）；将被除数 `EDX:EAX`（或 `RDX:RAX`）无符号相除，商入 `EAX/RAX`，余数入 `EDX/RDX` |
| **Signed Divide (`IDIV`)** | 有符号除法指令 | 单操作数（除数 `r/m`）；执行前必用 `cdq`/`cqo` 符号扩展被除数，结果商向零截断、余数与被除数同号 |
| **Implicit Register Operands** | 隐式硬编码操作数 | 汇编文本中未显式写出、但由 CPU 硬件强制读写的固定寄存器（如 `div ecx` 隐式读写 `EDX` 与 `EAX`） |
| **Concatenated Register Pair** | 拼接寄存器对 | 将两个 $N$ 位寄存器首尾拼作一个 $2N$ 位整数，写作 `高:低`（如 64 位拼接对 `EDX:EAX`、128 位 `RDX:RAX`） |
| **Quotient & Remainder** | 商与余数 | 硬件单次 `div`/`idiv` 会同时产出 C 语言的 `/`（商，入 `EAX/RAX`）与 `%`（余数，入 `EDX/RDX`） |
| **Sign-Extension Prep (`CDQ`/`CQO`)** | 有符号除法符号扩展准备 | `cdq`（AT&T 称 `cltd`）将 `EAX` 符号位铺满 `EDX`；`cqo`（AT&T 称 `cqto`）将 `RAX` 符号位铺满 `RDX` |
| **Zero-Extension Prep (`XOR EDX, EDX`)** | 无符号除法零扩展准备 | 执行 32/64 位 `div` 前必须清零 `EDX`（`xor edx, edx` 或 `mov edx, 0`），防止旧脏数据拼出天文数字被除数 |
| **Divide Error (`#DE` / `SIGFPE`)** | 除法错误硬件异常 | x86 0 号中断异常：在除数为 0、商超出目标位宽或执行 `INT_MIN / -1` 时由 CPU 直接抛出，Linux 表现为 `SIGFPE` |
| **Multiplicative Inverse** | 乘法逆元（魔数除法） | 编译器遇到除以非 2 的幂常量（如 `/ 6`）时，用高位定点数乘法（如 `imul 0x2aaaaaab`）取代慢速 `idiv` 的优化技术 |
| **ABI Register Clobbering** | 调用约定寄存器冲突 | `cdq`/`div`/`idiv` 必定覆写 `EDX`；Windows x64 第 2 参恰好在 `EDX`，编译器必须先转移该参数以防数据被毁 |

---

## 一、课程脉络衔接：当乘数或除数不再是 2 的幂时，CPU 怎么办？

回顾第 45–49 课（Bit Shifting 模块），我们彻底揭开了编译器处理“2 的幂”乘除法的套路：
- 乘以 $2^k$ → 单条 `shl`（或利用 `lea` 甚至搞定 `* 3`、`* 5`、`* 9`、`* 13` 等小常数）；
- 无符号除以 $2^k$ → 单条 `shr`；
- 有符号除以 $2^k$ → 偏置修正（MSVC 的 `cdq + and + add` 或 GCC 的 `lea + test + cmovs`）加 `sar`。

从本课（第 50 课）起，OST2 Architecture 1001 进入 **Multiplication & Division（乘除法）** 模块（第 50–51 课 `MulDivExample1.c`），正面回答一个绕不开的问题：**当乘数或除数不是 2 的幂（尤其是运行期才确定的变量 `a * b`、`a / b`、`a % b`）时，x86-64 处理器如何用硬件乘除法器完成计算？**

相比此前学过的 `add`、`sub`、`and`、`or`、`xor`，初次接触 x86-64 的 `MUL`/`IMUL`/`DIV`/`IDIV` 时，几乎所有学习者都会觉得它们“画风突变、极其怪异”。其实一切设计背后都有朴素的数学原因：

1. **乘法结果会膨胀到双倍位宽（$N \times N \to 2N$）**：两个 32 位最大值相乘 `0xFFFFFFFF * 0xFFFFFFFF = 0xFFFFFFFE_00000001`，需要整整 **64 位**才能完整装下；两个 64 位整数相乘更是需要 **128 位**！单个通用寄存器装不下，所以 x86 架构从 8086 时代起就硬编码规定用**一对寄存器（`EDX:EAX` 或 `RDX:RAX`）**拼接承接完整乘积。
2. **除法天然需要双倍位宽输入与双输出（$2N \div N \to \text{商 } N + \text{余 } N$）**：为了与乘法互逆，硬件除法器默认把 `EDX:EAX`（64 位）作为被除数，除以一个 32 位除数，**一次运算同时吐出两个 32 位结果**：商放进 `EAX`，余数放进 `EDX`！

下图完整呈现了现代编译器在看到 C 语言 `*`、`/`、`%` 运算符时的底层指令决策全景：

```mermaid
flowchart TD
    Start["C 源码出现整数乘法 * 或除法 / 与取模 %"] --> Kind{"操作数类型与乘/除数是否为编译期常量?"}
    Kind -->|"乘以 2 的幂 (如 * 8)"| Shl["左移 shl 或 lea 缩放地址"]
    Kind -->|"无符号除以 2 的幂 (如 u / 8)"| Shr["单条逻辑右移 shr (第 47 课)"]
    Kind -->|"有符号除以 2 的幂 (如 s / 8)"| BiasSar["偏置修正 cdq/cmovs + 算术右移 sar (第 48-49 课)"]
    Kind -->|"普通变量乘法或非 2 的幂乘法"| MulPath["通用乘法: 2/3 操作数 imul (高位完整积用单操作数 mul/imul)"]
    Kind -->|"除以非 2 的幂编译期常量 (如 / 6)"| MagicPath["优化器常用魔数乘法 imul + 移位替代慢速除法"]
    Kind -->|"除以运行期变量 (如 a / b, a % b)"| SignCheck{"被除数与除数是否有符号?"}
    SignCheck -->|"有符号 signed"| IdivPath["cdq/cqo 符号扩展 + idiv (商入 EAX/RAX, 余入 EDX/RDX)"]
    SignCheck -->|"无符号 unsigned"| DivPath["xor edx, edx 零扩展 + div (商入 EAX/RAX, 余入 EDX/RDX)"]
```

---

## 二、乘法双雄：`MUL`（无符号）与 `IMUL`（有符号三形态）全解析

### 1. 无符号乘法 `MUL`：只有单操作数形态

`mul` 指令只接受 **1 个显式操作数**（寄存器或内存地址，**绝对不能是立即数**！），另一个乘数硬编码在累加器 `AL`/`AX`/`EAX`/`RAX` 中，双倍宽度的完整乘积写入对应的目标寄存器对：

| 位宽 | Intel 语法 | AT&T 语法 | 隐式运算公式（高半部 : 低半部） | 对 64 位寄存器高位的影响 |
| :---: | :--- | :--- | :--- | :--- |
| **8 位** | `mul r/m8` | `mulb r/m8` | `AX = AL * src`（高 8 位在 `AH`，低 8 位在 `AL`） | 保留 `RAX` 高 48 位 |
| **16 位** | `mul r/m16` | `mulw r/m16` | `DX:AX = AX * src` | 保留 `RAX` 与 `RDX` 高 48 位 |
| **32 位** | `mul r/m32` | `mull r/m32` | `EDX:EAX = EAX * src` | **自动清零 `RAX` 与 `RDX` 的高 32 位** |
| **64 位** | `mul r/m64` | `mulq r/m64` | `RDX:RAX = RAX * src`（完整 128 位无符号积） | 覆盖完整 64 位 `RAX` 与 `RDX` |

- **`RFLAGS` 影响**：
  - 若乘积的高半部（`AH` / `DX` / `EDX` / `RDX`）**全为 `0`**（即结果能塞进低半部而不发生无符号溢出），硬件置 **`CF = 0, OF = 0`**；
  - 若高半部**非零**，硬件置 **`CF = 1, OF = 1`**；
  - `SF`、`ZF`、`AF`、`PF` 全部处于**未定义（Undefined）**状态！

什么时候在现代 x86-64 C 代码里能见到真正的单操作数 `mul`？典型场景就是需要获取 **128 位完整无符号乘积的高 64 位**（例如大整数运算、密码学模乘或魔数除法）。实测 GCC 13 `-O2`：

```c
// 计算两个 uint64_t 相乘后的 128 位积的高 64 位
uint64_t mul_u64_hi(uint64_t a, uint64_t b) {
    __uint128_t full = (__uint128_t)a * (__uint128_t)b;
    return (uint64_t)(full >> 64);
}
```

实测反汇编（Intel 语法，Linux System V：`a` 在 `RDI`，`b` 在 `RSI`）：

```asm
0000000000001150 <mul_u64_hi>:
    1150:   f3 0f 1e fa    endbr64
    1154:   48 89 f8       mov    rax, rdi       ; 把第 1 参 a 放入硬编码乘数寄存器 RAX
    1157:   48 f7 e6       mul    rsi            ; ★ 单操作数 64 位无符号乘：RDX:RAX = RAX * RSI
    115a:   48 89 d0       mov    rax, rdx       ; 取高 64 位 RDX 作为返回值送入 RAX
    115d:   c3             ret
```

### 2. 有符号乘法 `IMUL`：功能强大的三种语法形态

相比“古板”的单操作数 `mul`，Intel 为 `imul` 扩展出了**三种形态**，使其成为编译器最偏爱的乘法指令：

| 形态 | Intel 语法 | 运算语义 | 是否污染 `EDX/RDX`？ | 典型机器码（实测） |
| :--- | :--- | :--- | :---: | :--- |
| **单操作数** | `imul r/m32`（或 8/16/64 位） | `EDX:EAX = EAX * src`（完整双倍位宽有符号积） | **是**（写高半部） | `f7 e9` (`imul ecx`) |
| **双操作数** | `imul r32, r/m32`（支持 16/32/64 位） | `dest = trunc_N(dest * src)`（仅保留低 $N$ 位） | **否**（自由选目标寄存器） | `0f af 45 e4` (`imul eax, DWORD PTR [rbp-0x1c]`) |
| **三操作数** | `imul r32, r/m32, imm8/imm32` | `dest = trunc_N(src * imm)`（支持非破坏性赋值！） | **否** | `6b c7 17`（imm8: `imul eax, edi, 0x17`）；`69 c7 e8 03 00 00`（imm32: `imul eax, edi, 0x3e8`） |

*(说明：三操作数立即数在 `[-128, +127]` 范围内使用 3 字节短编码 `6b`，超出该范围使用 6 字节编码 `69`，如上表实测 `x * 23` 用 `6b c7 17`，`x * 1000` 用 `69 c7 e8 03 00 00`。另外 `imul` 的 `CF/OF` 判定规则是：若真实有符号积超出低 $N$ 位有符号表示范围，则 `CF = OF = 1`，否则 `CF = OF = 0`。)*

### 3. 反直觉冷知识：为什么 `uint32_t a * b` 也编译成 `imul`？

细心的读者在动手编译无符号 C 代码时，往往会大吃一惊：

```c
uint32_t ua = 100U, ub = 7U;
uint32_t u_mul = ua * ub;    // 两个无符号整数相乘！
```

然而 GCC 13 `-O0` 生成的汇编竟然是**有符号乘法助记符 `imul`**：

```asm
116e:   8b 45 e8          mov    eax, DWORD PTR [rbp-0x18]    ; EAX = ua
1171:   0f af 45 e4       imul   eax, DWORD PTR [rbp-0x1c]    ; ★ 竟然用了双操作数 imul！
1175:   89 45 e0          mov    DWORD PTR [rbp-0x20], eax    ; u_mul = EAX
```

这并不是编译器出错，而是**二进制补码算术的一条优美定理**：
- 设两个 $N$ 位位模式 $A, B$ 的无符号值为 $u_A, u_B$，有符号补码值为 $s_A = u_A - \alpha \cdot 2^N$ 与 $s_B = u_B - \beta \cdot 2^N$（其中 $\alpha, \beta \in \{0, 1\}$）。
- 展开有符号乘积：
  $$s_A \cdot s_B = u_A u_B - (\alpha u_B + \beta u_A) \cdot 2^N + \alpha \beta \cdot 2^{2N} \equiv u_A u_B \pmod{2^N}$$
- **结论**：只要最终结果只取**低 $N$ 位**（C 语言 32 位乘 32 位返回 32 位正是如此！），**无符号乘法与有符号补码乘法的低 $N$ 位比特序列在数学上 100% 完全相同！**（只有高 $N$ 位不同。）
- 由于 `mul` 强行霸占 `EAX` 与 `EDX` 且不能接立即数，而双/三操作数 `imul` 允许任选寄存器、绝不破坏 `EDX`，因此 GCC、Clang、MSVC 面对普通 32/64 位无符号乘法，统统优先选用双/三操作数 `imul`！
- 顺带一提，遇到像 `x * 13` 这样的小常数，优化器甚至连 `imul` 都省了——本地 GCC 13 `-O2` 实测把 `x * 13` 拆成了两条 1 周期的 `lea`：
  ```asm
  lea    eax, [rdi+rdi*2]    ; EAX = 3 * x
  lea    eax, [rdi+rax*4]    ; EAX = x + (3*x)*4 = 13 * x
  ```

> [!TIP]
> **逆向视角衔接：千万别看到双/三操作数 `imul` 就断定变量是 `signed`！**
> 在 IDA Pro / Ghidra 还原 C 结构体字段或函数参数类型时：
> - **双/三操作数 `imul` 是“符号中性”的**——它既可能来自 `int * int`，也完全可能来自 `uint32_t * uint32_t`（例如计算数组字节偏移 `index * sizeof(Struct)`）！
> - 真正能充当**铁证类型指纹**的是：**单操作数 `mul` vs `imul`**、**`div` vs `idiv`**、**`shr` vs 偏置 `sar`**，以及条件跳转 **`ja/jb`（无符号）vs `jg/jl`（有符号）**！

---

## 三、除法双煞：`DIV` 与 `IDIV` 的硬编码寄存器契约与 `#DE` 异常机制

与灵活的 `imul` 相反，x86-64 的硬件整数除法指令 **`DIV`（无符号）** 与 **`IDIV`（有符号）** 至今**只有唯一一种单操作数形态**，并且执行延迟高达 15–40+ 个时钟周期，是整型 ALU 中最昂贵、约束最严苛的指令。

### 1. `DIV` / `IDIV` 全位宽硬件契约对照表

`div r/m` 与 `idiv r/m` 的唯一显式操作数永远是**除数（Divisor，只能是寄存器或内存，不能是立即数）**；被除数（Dividend）、商（Quotient）与余数（Remainder）全部硬编码：

| 除数位宽 | Intel 语法 | 被除数（双倍位宽输入） | 除法前必需准备指令 | 商输出（`/`） | 余数输出（`%`） |
| :---: | :--- | :---: | :--- | :---: | :---: |
| **8 位** | `div/idiv r/m8` | `AX`（16 位） | 无符号：`mov ah, 0` / 有符号：`cbw` | `AL` | `AH` |
| **16 位** | `div/idiv r/m16` | `DX:AX`（32 位） | 无符号：`xor dx, dx` / 有符号：`cwd` | `AX` | `DX` |
| **32 位** | `div/idiv r/m32` | **`EDX:EAX`（64 位）** | 无符号：**`xor edx, edx`** / 有符号：**`cdq`** | **`EAX`**（高 32 位清零） | **`EDX`**（高 32 位清零） |
| **64 位** | `div/idiv r/m64` | **`RDX:RAX`（128 位）** | 无符号：**`xor edx, edx`** / 有符号：**`cqo`** | **`RAX`** | **`RDX`** |

*(注意一个极易忽略的编码细节：准备 64 位无符号除法 `div rsi` 时，编译器清零 64 位 `RDX` 写的往往仍是 2 字节的 **`xor edx, edx`**（`31 d2`），而不是 3 字节的 `xor rdx, rdx`（`48 31 d2`），因为写入 32 位 `EDX` 会由硬件自动清零 `RDX` 的高 32 位！)*

### 2. ASCII 拼接寄存器图解：`CDQ + IDIV` 与 `XOR EDX, EDX + DIV` 全过程

以本地实测的 `(-100) / 7`（有符号）与 `100U / 7U`（无符号）为例，直观透视 CPU 内部的 64 位拼接被除数如何拆出商与余数：

```text
================= 场景 1: 有符号除法 (-100) / 7 与 (-100) % 7 =================
步骤 1: mov eax, 0xffffff9c (-100)     (注意此时 EDX 里装着上次遗留的脏数据!)
        EDX = [ 0xffffd308 (脏数据!) ]    EAX = [ 0xffffff9c (-100) ]

步骤 2: cdq  (单字节 99; AT&T 写 cltd —— 将 EAX Bit 31 的 1 铺满整个 EDX!)
        +----------------------------+----------------------------+
        |     EDX = 0xffffffff       |     EAX = 0xffffff9c       |  = 64 位有符号 -100
        +----------------------------+----------------------------+
                                     |
                                     v  除以 32 位有符号除数 0x00000007 (+7)
                        [ idiv DWORD PTR [rbp-0x8] ]
                                     |
                   +-----------------+-----------------+
                   v                                   v
        +---------------------+             +---------------------+
        | EAX = 0xfffffff2    |             | EDX = 0xfffffffe    |
        | 商 Quotient = -14   |             | 余 Remainder = -2   |
        +---------------------+             +---------------------+
        验算: (-14) * 7 + (-2) = -98 + (-2) = -100  (余数与被除数同号！)

================= 场景 2: 无符号除法 100U / 7U 与 100U % 7U ===================
步骤 1 & 2: mov eax, 0x00000064 (100) ; xor edx, edx (或 mov edx, 0)
        +----------------------------+----------------------------+
        |     EDX = 0x00000000       |     EAX = 0x00000064       |  = 64 位无符号 100
        +----------------------------+----------------------------+
                                     |
                                     v  除以 32 位无符号除数 0x00000007 (7U)
                        [ div  DWORD PTR [rbp-0x1c] ]
                                     |
                   +-----------------+-----------------+
                   v                                   v
        +---------------------+             +---------------------+
        | EAX = 0x0000000e    |             | EDX = 0x00000002    |
        | 商 Quotient = 14    |             | 余 Remainder = 2    |
        +---------------------+             +---------------------+
```

### 3. 双平台调用约定碰撞实测：Windows x64 的 `EDX` 参数避让艺术

这里隐藏着一个在 Linux 与 Windows 逆向切换时极易看晕的 ABI 经典差异！思考最简单的两参数整数除法函数：

```c
int32_t sdiv(int32_t a, int32_t b) {
    return a / b;
}
```

- 在 **Linux System V AMD64** 下：第 1 参 `a` 在 `EDI`，第 2 参 `b` 在 `ESI`——**两者都不占用 `EDX`**！所以执行 `cdq` 时完全不会伤到除数 `b`。
- 在 **Windows x64 (`ms_abi`)** 下：第 1 参 `a` 在 `ECX`，**第 2 参 `b` 恰好就在 `EDX`！** 如果直接 `mov eax, ecx; cdq; idiv edx`，`cdq` 会在除法前把除数 `b` 一把覆写成 `0` 或 `-1`！因此编译器**必须先把 `EDX` 挪到别的寄存器（如空闲下来的 `ECX`）**！

本地 GCC 13 `-O2`（配合 `__attribute__((ms_abi))`）的真实反汇编直接印证了这一差异（同时对照 Intel 与 AT&T 写法）：

```asm
; === Linux System V AMD64 (Intel) ===          ; === Linux System V AMD64 (AT&T) ===
sysv_sdiv:                                      sysv_sdiv:
    mov    eax, edi       ; 89 f8 (a -> EAX)        mov    %edi, %eax
    cdq                   ; 99    (扩至 EDX:EAX)    cltd                  ; ★ 注意 AT&T 助记符 cltd
    idiv   esi            ; f7 fe (b 稳居 ESI!)     idiv   %esi
    ret                   ; c3                      ret

; === Windows x64 ABI (Intel, 调用者预留 32B Shadow Space) ===
win64_sdiv:
    mov    eax, ecx       ; 89 c8  第 1 参 a (ECX) 搬入 EAX，ECX 至此腾空
    mov    ecx, edx       ; 89 d1  ★ 关键避让：立刻把第 2 参 b 从 EDX 转移到 ECX！
    cdq                   ; 99     此时放心地用符号位覆写 EDX！
    idiv   ecx            ; f7 f9  以 ECX 作除数：EDX:EAX / ECX -> 商 EAX, 余 EDX
    ret                   ; c3
```

*(扩展思考：如果是 64 位有符号除法 `int64_t sdiv64(int64_t a, int64_t b)`，上述指令会升级为 `mov rax, rdi; cqo; idiv rsi`——注意 `cqo` 的机器码是 `48 99`，在 AT&T 语法中写作 **`cqto`**！而在 Linux System V 下只有出现**第 3 参数**（恰好占 `RDX`）做除数时，才会触发类似的避让搬移。)*

> [!WARNING]
> **常见坑点与避坑指南：除法指令的四大“引爆程序”致命雷区**
> 1. **漏写 `cdq` / `xor edx, edx`**：如果除法前 `EDX` 里残留着上一条指令的垃圾值（例如下文 GDB 实测中的 `0xffffd308`），`EDX:EAX` 就变成一个巨大的 64 位天文数字，相除后商根本装不进 32 位 `EAX`，CPU 直接抛出 `#DE` 异常崩溃！
> 2. **在有符号负数 `idiv` 前错用 `xor edx, edx`**：设 `EAX = -100`（`0xffffff9c`）。若错用 `xor edx, edx`，拼接后的 64 位被除数 `EDX:EAX = 0x00000000_ffffff9c = +4,294,967,196`！此时除以 `2` 虽因商 `+2,147,483,598`（`0x7fffffce`）仍小于 `INT32_MAX`（`+2,147,483,647`）而不会崩溃，但会静默算出荒谬的正商；一旦除以 `1`（商为 `+4,294,967,196 > INT32_MAX`，或除以 `-1` 得 `-4,294,967,196 < INT32_MIN`），就会当场触发 `#DE` 商溢出崩溃！
> 3. **臭名昭著的 `INT32_MIN / -1` 崩溃漏洞（拒绝服务攻击经典点！）**：
>    在 32 位有符号补码中，`INT32_MIN = -2,147,483,648`（`0x80000000`），而最大正数 `INT32_MAX = +2,147,483,647`（`0x7FFFFFFF`）。计算 `(-2147483648) / (-1)` 得到的数学商 `+2,147,483,648` 比 `INT32_MAX` 多出 1，装不进 32 位有符号 `EAX`！即使除数 `-1` **根本不是 0**，x86-64 CPU 依然会直接触发 `#DE` 异常杀死进程（实测 GDB 捕获如下）：
>    ```text
>    Program received signal SIGFPE, Arithmetic exception.
>    => 0x55555555505d <main+29>:    idiv   ecx
>    eax  0x80000000  (-2147483648)   edx  0xffffffff (-1)   ecx  0xffffffff (-1)
>    ```
>    因此审计 C/C++ 网络服务代码时，凡是用户可控参数参与 `a / b` 或 `a % b`，不仅要查 `b == 0`，还必须查 `a == INT_MIN && b == -1`！
> 4. **标志位全毁与余数符号陷阱**：`div` 与 `idiv` 执行后，**`CF/OF/SF/ZF/AF/PF` 全部变为未定义**，绝不能在 `idiv` 后直接跟 `jz`/`js` 判断商或余数是否为零（必须先 `test eax, eax` 或 `test edx, edx`）！此外，x86 `idiv` 与 C99 的余数符号随被除数（`-100 % 7 == -2`），而 Python 的 `%` 结果随除数（`-100 % 7 == 5`），用 Python 写逆向验证脚本时务必留意差异！

---

## 四、`MulDivExample1.c` 导学实验与课前手算预测（第 51 课预热）

为了承接 OST2 原课 `MulDivExample1.c` 的“先预测、后验证”节奏，我们设计了下面这份等价可复现教学代码 `MulDivExample1.c`，集中覆盖 3 操作数 `imul`、2 操作数 `imul`（用于无符号乘法）、有符号 `cdq + idiv`（商与余数）以及无符号 `mov edx, 0 + div`（商与余数）：

```c
// MulDivExample1.c — 等价可复现教学示例（为第 51 课精讲预热）
#include <stdint.h>

int main(void) {
    int32_t  a = -100;             // [rbp-0x04] = 0xffffff9c
    int32_t  b = 7;                // [rbp-0x08] = 0x00000007
    int32_t  s_mul = a * 23;       // 预测 1：3 操作数 imul -> 值 = ?
    int32_t  s_div = a / b;        // 预测 2：cdq + idiv -> 取 EAX 还是 EDX？值 = ?
    int32_t  s_mod = a % b;        // 预测 3：cdq + idiv -> 取 EAX 还是 EDX？值 = ?

    uint32_t ua = 100U;            // [rbp-0x18] = 0x00000064
    uint32_t ub = 7U;              // [rbp-0x1c] = 0x00000007
    uint32_t u_mul = ua * ub;      // 预测 4：会生成 mul 还是 2 操作数 imul？值 = ?
    uint32_t u_div = ua / ub;      // 预测 5：清零 EDX + div -> 取 EAX，值 = ?
    uint32_t u_mod = ua % ub;      // 预测 6：清零 EDX + div -> 取 EDX，值 = ?

    return s_mul + s_div + s_mod + (int32_t)(u_mul + u_div + u_mod);
}
```

### 1. 课前手算预测核对表（先自己算，再对照实测！）

| 语句 | 预期核心汇编指令 | 结果寄存器 | 十进制结果 | 32 位十六进制结果 |
| :--- | :--- | :---: | :---: | :---: |
| `s_mul = a * 23` | `imul eax, eax, 0x17`（`6b c0 17`） | `EAX` | `-2300` | `0xfffff704` |
| `s_div = a / b` | `cdq`（`99`）+ `idiv DWORD PTR [rbp-0x8]`（`f7 7d f8`） | `EAX`（商） | `-14` | `0xfffffff2` |
| `s_mod = a % b` | `cdq`（`99`）+ `idiv DWORD PTR [rbp-0x8]`（`f7 7d f8`） | `EDX`（余数） | `-2` | `0xfffffffe` |
| `u_mul = ua * ub` | `imul eax, DWORD PTR [rbp-0x1c]`（`0f af 45 e4`） | `EAX` | `700` | `0x000002bc` |
| `u_div = ua / ub` | `mov edx, 0x0` + `div DWORD PTR [rbp-0x1c]`（`f7 75 e4`） | `EAX`（商） | `14` | `0x0000000e` |
| `u_mod = ua % ub` | `mov edx, 0x0` + `div DWORD PTR [rbp-0x1c]`（`f7 75 e4`） | `EDX`（余数） | `2` | `0x00000002` |
| **`return` 总和** | `-2300 + (-14) + (-2) + 700 + 14 + 2` | `EAX` | **`-1600`** | **`0xfffff9c0`** |

### 2. 本地编译与 GDB 实测快照（验证预测全中！）

```bash
gcc -Wall -Wextra -O0 -fno-stack-protector -mno-red-zone -g MulDivExample1.c -o muldiv_o0
```

在 GDB 中跟踪关键节点（`imul`、`cdq + idiv`、`mov edx, 0 + div` 与最终返回值）的实测采集结果：

```text
BEFORE imul eax,eax,0x17: EAX=0xffffff9c (-100)
AFTER  imul eax,eax,0x17: EAX=0xfffff704 (-2300)    eflags 0x206 [ PF IF ]  <-- 未溢出，CF=OF=0

BEFORE cdq              : EAX=0xffffff9c (-100) EDX=0xffffd308              <-- 注意 EDX 原本装着随机残留值！
AFTER  cdq              : EAX=0xffffff9c (-100) EDX=0xffffffff              <-- cdq 一举将其规范化为全 1
AFTER  idiv [rbp-0x8]   : EAX=0xfffffff2 (-14)  EDX=0xfffffffe (-2)         <-- 一条指令同时产出商与余数！

AFTER  mov edx,0x0      : EAX=0x00000064 (100)  EDX=0x00000000
AFTER  div  [rbp-0x1c]  : EAX=0x0000000e (14)   EDX=0x00000002 (2)

FINAL  return EAX       : 0xfffff9c0 (-1600)
```

### 3. 提前揭秘 `-O2` 的两大神级优化：合并商余与“魔数除法”

在 `-O0` 下，由于 `s_div = a / b;` 和 `s_mod = a % b;` 写在两行里，编译器傻乎乎地生成了两次 `cdq; idiv`。但只要开启 `-O2`，编译器会立刻展示两手绝活（以下为 GCC 13 `-O2` 实测）：

1. **绝活一：商余合并（单条 `div`/`idiv` 一石二鸟）**
   对于 `uint32_t sysv_udiv_mod(uint32_t a, uint32_t b) { return (a / b) + (a % b); }`：
   ```asm
   sysv_udiv_mod:
       mov    eax, edi        ; EAX = a
       xor    edx, edx        ; ★ -O2 用 2 字节 xor 替代 5 字节 mov edx, 0！
       div    esi             ; ★ 单条 div 同时算出商 (EAX) 与余数 (EDX)
       add    eax, edx        ; 直接把商和余数相加返回！
       ret
   ```

2. **绝活二：非 2 的幂常量除法 → 魔数乘法（Magic Number Division）**
   当你写 `int div_by_const6(int x) { return x / 6; }` 时，即便在 GCC `-O0` 和 `-O2` 下，编译器都**拒绝生成昂贵的 `idiv`**，转而生成一个神秘的十六进制常量 **`0x2aaaaaab`**：
   ```asm
   div_by_const6:
       movsxd rax, edi               ; 32 位有符号 x 扩展至 64 位 RAX
       sar    edi, 0x1f              ; 抽取 x 符号掩码（非负 0，负数 -1）
       imul   rax, rax, 0x2aaaaaab   ; ★ 魔数乘法！0x2aaaaaab ≈ (2^32) / 6 = 715,827,882.67
       shr    rax, 0x20              ; 右移 32 位，等价于除以 2^32 => 综合效果即 x / 6！
       sub    eax, edi               ; 负数时减去 -1（即 +1），完成向零截断修正！
       ret
   ```

> [!TIP]
> **逆向视角衔接：遇到 `imul reg, 0x2aaaaaab` / `0x66666667` / `0x55555556` 别慌，它在做除法！**
> 在实战分析 Release 版本（`-O2`/`/O2`）的商业软件或恶意样本时，只要看到一个看似毫无规律的 32/64 位大魔数（如 `0x2aaaaaab` 对应 `/ 6`、`0x66666667` 配合 `sar 2` 对应 `/ 10`、`0x55555556` 对应 `/ 3`）紧跟高位右移 `shr`/`sar`，请立刻反应：**这不是哈希或加密常量，而是编译器把“除以非 2 的幂常数”转换成的乘法逆元！** 现代反编译器（IDA Hex-Rays / Ghidra）通常能自动将其还原为 `/ 6`、`/ 10`，但亲眼看懂原理能让你在读纯汇编或手动脱混淆时游刃有余。

---

## 课后动手小练习

### 练习 1：一眼揪出隐藏在汇编中的除法 Crash 漏洞

某同学自己手写了一段 Linux x86-64 Intel 语法函数，试图计算两个 32 位有符号整数的余数 `int32_t mod(int32_t a, int32_t b)`，代码如下：

```asm
buggy_mod:
    mov    eax, edi       ; 第 1 参 a 存入 EAX
    xor    edx, edx       ; 清零 EDX
    idiv   esi            ; 用有符号除法除以第 2 参 b (ESI)
    mov    eax, edx       ; 把余数搬到 EAX 返回
    ret
```

请回答：
1. 当调用 `buggy_mod(100, 7)` 时，返回值正确吗？
2. 当调用 `buggy_mod(-10, 2)` 时，CPU 实际执行的 64 位被除数 `EDX:EAX` 是多少？执行 `idiv esi` 会发生什么结果？
3. 只需修改哪 **1 条指令**就能彻底修复上述有符号扩展 Bug？修复后，哪一组合法非零除数输入依然会让该函数触发 `SIGFPE`？

<details><summary>点击查看参考答案与解析</summary>

1. **调用 `buggy_mod(100, 7)`**：
   - 返回值**碰巧正确（`2`）**！因为 `100` 是正数，其符号位为 `0`，`xor edx, edx` 与 `cdq` 对非负数恰好都把 `EDX` 设为 `0`。这种“测正数全过、一进负数就崩”的隐蔽 Bug 在手写汇编中极具迷惑性。

2. **调用 `buggy_mod(-10, 2)` 的灾难后果**：
   - `-10` 的 32 位补码为 `0xFFFFFFF6`；配合错误的 `xor edx, edx`，拼接得到的 64 位被除数是 `EDX:EAX = 0x00000000_FFFFFFF6`（十进制正数 **`+4,294,967,286`**）！
   - 执行 `idiv esi`（除以 `2`），真实商为 `+2,147,483,643`（`0x7FFFFFFB`），虽然没有超过 `INT32_MAX`（`0x7FFFFFFF`）侥幸未触发 `#DE`，但结果变成了完全荒谬的商 `+2,147,483,643`、余数 `0`；而若传入 `buggy_mod(-10, 1)`，商为 `+4,294,967,286 > 0x7FFFFFFF`，CPU 将直接抛出 **`#DE` 异常（`SIGFPE` 崩溃）**！

3. **修复方式与剩余边界雷区**：
   - 只需把第 2 行的 `xor edx, edx` 改为 **`cdq`**（AT&T 语法写 `cltd`），将 `EAX` 的符号位正确扩展到 `EDX`！
   - 修复后，传入 **`buggy_mod(-2147483648, -1)`（即 `INT32_MIN % -1`）** 依然会触发硬件 **`#DE`（`SIGFPE`）**，因为 `idiv` 在同一条指令中必须先算出商 `+2,147,483,648`，它超出 32 位有符号整数上限 `INT32_MAX`，在产出余数 `0` 之前就会先触发异常！

</details>

---

### 练习 2：读懂 Windows x64 反汇编并识别 ABI 寄存器腾挪

你在分析一个 Windows x64 恶意样本的配置解码函数时，截取到如下汇编片段（Intel 语法）：

```asm
sub_140002410:
    mov    eax, ecx
    mov    r8d, edx
    xor    edx, edx
    div    r8d
    imul   eax, eax, 0x11
    add    eax, edx
    ret
```

请完成以下分析任务：
1. 为什么第 2 行要多此一举地执行 `mov r8d, edx`？
2. 该函数的两个输入参数是有符号还是无符号整数？依据是什么？
3. 还原该函数的等价 C 语言源码，并计算调用 `sub_140002410(100, 9)` 时的返回值。

<details><summary>点击查看参考答案与解析</summary>

1. **为何执行 `mov r8d, edx`**：
   - 在 Windows x64 ABI 中，第 1 参位于 `ECX`，第 2 参位于 `EDX`。因为紧接着的 `xor edx, edx`（无符号除法高 32 位清零）与 `div`（写入余数）都会**覆写 `EDX`**，编译器必须先把第 2 参数转移到临时易失寄存器 `R8D` 保存，才能作为 `div r8d` 的除数。

2. **参数类型判定**：
   - **32 位无符号整数 `uint32_t`**！
   - 铁证：除法前使用了 `xor edx, edx`（零扩展）配合无符号除法 **`div r8d`**（而非 `cdq` + `idiv`）。注意第 5 行的三操作数 `imul eax, eax, 0x11` 对无符号乘法完全合法，不能凭它误判为有符号！

3. **还原等价 C 源码与手算结果**：
   - `0x11 = 17`，`div` 后 `EAX = a / b`、`EDX = a % b`，随后 `EAX = EAX * 17 + EDX`：
   ```c
   #include <stdint.h>

   uint32_t decode_pair(uint32_t a, uint32_t b) {
       return (a / b) * 17U + (a % b);
   }
   ```
   - 代入 `(100, 9)`：`100 / 9 = 11`（`EAX`），`100 % 9 = 1`（`EDX`）→ `11 * 17 + 1 = 187 + 1 =` **`188`**（`0x000000bc`）。

</details>

---

### 练习 3：从 `MUL` 的 `CF`/`OF` 判断 32 位乘法溢出

假设当前寄存器状态为 `EAX = 0x00010000`（$2^{16} = 65536$），`EBX = 0x00010000`（$65536$），`ECX = 0x00000002`（$2$）。请分别推演以下两条独立指令执行后的寄存器内容及 `CF`/`OF` 状态：
1. `mul ebx`
2. `mul ecx`
3. 如果把第 1 题换成双操作数 `imul eax, ebx`，`EAX` 与 `EDX` 分别是什么？`CF`/`OF` 会是 `0` 还是 `1`？

<details><summary>点击查看参考答案与解析</summary>

1. **执行 `mul ebx`（`0x10000 * 0x10000`）**：
   - 数学乘积为 $2^{16} \times 2^{16} = 2^{32} = \text{0x00000001\_00000000}$。
   - 结果写入 `EDX:EAX`：**`EDX = 0x00000001`**，**`EAX = 0x00000000`**（且 `RDX`、`RAX` 高 32 位均清零）。
   - 由于高半部 `EDX != 0`，硬件置 **`CF = 1, OF = 1`**（表示乘积已超出 32 位无符号范围）。

2. **执行 `mul ecx`（`0x10000 * 2`）**：
   - 数学乘积为 `0x00000000_00020000`（`131072`）。
   - 结果写入 `EDX:EAX`：**`EDX = 0x00000000`**，**`EAX = 0x00020000`**。
   - 由于高半部 `EDX == 0`，硬件置 **`CF = 0, OF = 0`**。

3. **执行双操作数 `imul eax, ebx`（`0x10000 * 0x10000`）**：
   - 双操作数 `imul` 只保留低 32 位结果写入 `EAX`，因此 **`EAX = 0x00000000`**；
   - **`EDX` 保持原值完全不被修改**；
   - 由于真实有符号乘积 $+4,294,967,296$ 超出了 32 位有符号整数能表示的范围（截断后的 `0x00000000` 与真实积不等），硬件置 **`CF = 1, OF = 1`**（实战中常用 `imul` 后紧跟 `jo overflow_handler` 来检测 `malloc(count * size)` 的整数溢出漏洞！）。

</details>

<!-- NEXT_STEP_NAV_START -->
---

> ⬅️ 上一课：[ShiftExample3Signed.c 逐行反汇编拆解与有符号 2 的幂除法偏置修正](./49-bit-shifting-shiftexample3signed-c-explanation-architectur.md) ｜ 📖 [本课目录](./README.md) ｜ ➡️ 下一课：[MulDivExample1.c 逐行反汇编详解与乘除优化揭秘](./51-multiplication-and-division-muldivexample1-c-explanation-a.md)
