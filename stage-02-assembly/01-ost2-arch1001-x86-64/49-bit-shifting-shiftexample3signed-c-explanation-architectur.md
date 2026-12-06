# 第 49 课：ShiftExample3Signed.c 逐行反汇编拆解与有符号 2 的幂除法偏置修正（Bit Shifting: ShiftExample3Signed.c Explanation）

> 📍 **当前位置**：[首页](../../README.md) › [🧭 通关向导](../../LEARNING-PATH.md) › [阶段 2](../README.md) › [2.1 x86-64 汇编主课（OST2 Arch1001）](./README.md) › 第 49 / 69 课

> | 项目 | 内容 |
> | :--- | :--- |
> | **所属阶段** | [阶段 2：汇编入门（x86-64 主线 & ARM 选修）](../README.md) |
> | **所属课程** | [2.1 x86-64 汇编主课 — OST2 Architecture 1001](./README.md)（第 49 / 69 课） |
> | **原视频 / 课程直达** | [YouTube 第 49 课原视频](https://www.youtube.com/watch?v=OTfW-VKcrr8&list=PLUFkSN0XLZ-m9B0DhHjkXd8foIMuZO1Gd&index=49) ｜ [OST2 官网课程主页](https://ost2.fyi/Arch1001) |
> | **时长 / 章节范围** | `1:07`（Bit Shifting 位移位模块 — `ShiftExample3Signed.c` 精讲与结论深化篇） |
> | **前置知识** | 第 45–48 课（`SHL`/`SAL`、`SHR`、`SAR` 移位语义、无符号 2 的幂乘除优化及 `ShiftExample3Signed.c` 导学）、第 27 课（x86-64 调用约定）、第 35–40 课（`RFLAGS` 与按位逻辑） |
> | **资料溯源与严谨度** | 基于本集原视频元数据与对应核心逆向技术原理编写，原样本逐帧细节与偏移请对照原视频；本文所有反汇编清单、机器码字节、GDB 寄存器/`eflags` 快照与边界验证结果均基于等价可复现教学代码 `ShiftExample3Signed.c` 与 `msvc_cdq_demo.c` 在本地 Linux x86-64 GCC 13 (`-O0`/`-O2`/`ms_abi`) 下实测采集，并系统还原对照 OST2 原课使用的 Windows MSVC x64 `CDQ` 偏置序列。 |

---

## 本节学习目标

完成本课的逐行反汇编拆解、双编译器实现对比与 GDB 动态实证后，你应当能够做到：

1. **讲清“有符号 `x >> k`”与“有符号 `x / 2^k`”的本质数学差异**：准确解释为什么 `SAR`（算术右移）是向负无穷取整（Floor Division），而 C 语言整数除法 `/` 强制要求向零截断（Truncation Toward Zero），并能独立推导负被除数加偏置 $2^k - 1$ 的通用修正公式。
2. **逐条读懂 `ShiftExample3Signed.c` 的 Intel 与 AT&T 反汇编**：能够精准辨认显式移位（单条 `shl` / `sar`）与有符号 2 的幂除法（偏置修正 + `sar`）在未优化与优化汇编中的形态，并在 GDB 中验证 `EAX`/`EDX`、栈内存与 `RFLAGS`（`CF`/`SF`/`ZF`/`PF`/`OF`）的逐指令演变。
3. **同时看懂两大主流编译器的无分支偏置修正惯用法**：一眼识别 **MSVC（OST2 Visual Studio 原课）的 `cdq + and edx, (2^k-1) + add eax, edx + sar eax, k`**（以及 `/ 2` 的 `cdq + sub eax, edx + sar eax, 1`）与 **GCC/Clang 的 `lea + test + cmovs + sar`**（以及 `/ 2` 的 `shr edx, 0x1f + add + sar`）。
4. **把位移位特征转化为逆向类型还原利器**：在无符号调试信息的二进制（IDA Pro / Ghidra）中，仅靠几条移位和符号扩展指令就能反推出变量是 `signed` 还是 `unsigned`、原代码写的是 `/` 还是 `>>`，并清晰区分 Linux System V AMD64 与 Windows x64 调用约定下的参数寄存器布局。

---

## 核心英文术语对照表

| 英文术语 | 中文含义 | 本课核心理解 |
| :--- | :--- | :--- |
| **Shift Arithmetic Right (`SAR`)** | 算术右移 | 专为有符号数设计的右移指令：右侧移出位送入 `CF`，左侧空位用**原最高位（符号位）**填充以保持正负号 |
| **Shift Logical Right (`SHR`)** | 逻辑右移 | 无符号右移指令：左侧空位一律补 `0`；用于负数时会把符号位变成 `0`，瞬间将负数翻成巨大正数 |
| **Shift Left (`SHL` / `SAL`)** | 左移（逻辑/算术同码） | 在 x86-64 中 `SHL` 与 `SAL` 是完全相同的机器码（如 `c1 e0`），右侧一律补 `0`，适用于有/无符号乘 $2^k$ |
| **Sign Bit Extension** | 符号位扩展 | 将较窄有符号数的最高位（MSB）复制到所有新增高位中，保持补码数值完全不变 |
| **Truncation Toward Zero** | 向零截断 | C99 及后续标准规定的整数除法舍入规则：直接丢弃小数部分（如 `-15 / 8 == -1`，`-5 / 2 == -2`） |
| **Floor Division** | 向下取整除法（向 $-\infty$） | 硬件 `SAR` 的数学等价行为：总是朝更小（更负）的整数取整（如 `-15 >> 3 == -2`，`-5 >> 1 == -3`） |
| **Bias Correction** | 偏置修正 | 为使负数 `SAR` 结果向零截断，在右移前仅对负数加上 $2^k - 1$，非负数加 `0` 的无分支数学技巧 |
| **`CDQ` / `CLTD`** | 双字转四字符号扩展 | Intel 写作 `cdq`（AT&T 写作 `cltd`，机器码 `99`）：将 `EAX` 的符号位 Bit 31 铺满整个 `EDX`（`0` 或 `0xFFFFFFFF`） |
| **`CMOVS` / `CMOVNS`** | 按符号标志条件传送 | 无分支传送指令：`cmovs` 在 `SF==1`（负数）时执行传送，`cmovns` 在 `SF==0`（非负）时执行传送 |
| **Shift Count Masking** | 移位计数硬件掩码 | x86-64 硬件会自动对移位次数取模：8/16/32 位操作数按 `& 0x1f`（0–31），64 位按 `& 0x3f`（0–63） |
| **Short Encoding (`D1`)** | 移位 1 位短编码 | 移位次数恰好为 `1` 时，x86-64 提供 2 字节专属短编码（如 `d1 f8` 表示 `sar eax, 1`），比通用 3 字节 `c1 f8 01` 更紧凑 |
| **System V vs. Windows x64 ABI** | 双平台调用约定差异 | Linux 前 6 参用 `RDI/RSI/RDX/RCX/R8/R9`；Windows 前 4 参用 `RCX/RDX/R8/R9` 并由调用者预留 32 字节 Shadow Space |

---

## 一、为什么有符号 `x / 2^k` 不能直接编译成一条 `SAR`？

在第 47 课（`ShiftExample2Unsigned.c`）中，我们看到无符号整数除以 $2^k$（例如 `uint32_t u = x / 8;`）会被编译器干净利落地替换成**单条 `shr eax, 3`**——既省去了昂贵的除法器延迟，数学结果又分毫不差。

但一旦变量变成**有符号整数 `int32_t`**，编译器就撞上了一堵硬墙：**硬件 `SAR` 的舍入方向与 C 语言标准除法 `/` 的舍入方向在负数上不一致！**

- **C99/C11/C17 标准的铁律**：整数除法 `a / b` 必须**向零截断（Truncation Toward Zero）**。
  - `(-15) / 8 = -1.875` → 丢弃小数部分 → **`-1`**（`0xFFFFFFFF`）
  - `(-5) / 2 = -2.5` → 丢弃小数部分 → **`-2`**（`0xFFFFFFFE`）
  - `(-1) / 8 = -0.125` → 丢弃小数部分 → **`0`**（`0x00000000`）
- **硬件 `SAR` 的数学本质**：算术右移 `k` 位等价于**向下取整（Floor Division，$\lfloor x / 2^k \rfloor$）**。
  - `(-15) >> 3` → $\lfloor -1.875 \rfloor$ = **`-2`**（`0xFFFFFFFE`，比 `-1` 少了 `1`！）
  - `(-5) >> 1` → $\lfloor -2.5 \rfloor$ = **`-3`**（`0xFFFFFFFD`，比 `-2` 少了 `1`！）
  - `(-1) >> 3` → $\lfloor -0.125 \rfloor$ = **`-1`**（`0xFFFFFFFF`，永远移不到 `0`！）

### 1. 比特级 ASCII 图解：`-15` 在 `SHR`、`SAR` 与“偏置修正 + `SAR`”下的命运

以 32 位有符号数 `a = -15`（补码 `0xFFFFFFF1`）为例，直观对比三种操作移位 3 比特的全过程：

```text
原始值 a = -15 = 0xFFFFFFF1:
  Bit 31..28   ...   Bit 7..4    Bit 3..0
  [1111]       ...   [1111]      [0001]      (低 3 位 001 为余数部分，Bit 31 = 1 表负数)

(1) 误用逻辑右移 SHR eax, 3 (左侧强制补 0 —— 彻底破坏符号！):
  [0001] 1111  ...   1111 1111   [1110]      = 0x1FFFFFFE = +536,870,910  <-- 灾难性错误！
   ^^^ 新补入的三个 0

(2) 直接算术右移 SAR eax, 3 (左侧复制符号位 1 —— 对应 C 语言 a >> 3):
  [1111] 1111  ...   1111 1111   [1110]      = 0xFFFFFFFE = -2            <-- 向 -∞ 取整，移出位为 001 (CF=0)
   ^^^ 复制原符号位 1                                 (注意：最后移出的是 Bit 2 = 0，故 CF=0)

(3) 偏置修正后再 SAR (先加偏置 2^3 - 1 = +7 —— 对应 C 语言 a / 8):
  步骤 A: a + 7 = 0xFFFFFFF1 + 0x00000007
        = [1111] ... [1111] [1000]           = 0xFFFFFFF8 = -8
  步骤 B: SAR eax, 3
        = [1111] ... [1111] [1111]           = 0xFFFFFFFF = -1            <-- 精准向零截断！
```

### 2. 负被除数偏置修正公式与边界完备性证明

为了不破坏正数、也不破坏**恰好能被 $2^k$ 整除的负数**（例如 `-8 / 8 == -1`，绝不能变成 `0`！），数学上只需对**负数**在算术右移前加上偏置 $2^k - 1$：

$$\text{trunc}\left(\frac{x}{2^k}\right) = \begin{cases} x \gg_{\text{arith}} k & (x \ge 0) \\ (x + 2^k - 1) \gg_{\text{arith}} k & (x < 0) \end{cases}$$

为什么偏置恰好是 $2^k - 1$ 而不是 $2^k$？看低 $k$ 位就豁然开朗：
- 若负数 $x$ **恰好是 $2^k$ 的倍数**（如 `-8 = ...1000`），其低 $k$ 位全为 `0`。加上 $2^k - 1$（低 $k$ 位全为 `1`，即 `+7 = 0111`）后，低 $k$ 位变成全 `1`，**不会向第 $k$ 位产生进位**，右移 $k$ 位把低 $k$ 位丢弃后，商保持 `-1` 纹丝不动！
- 若负数 $x$ **不能被 $2^k$ 整除**（低 $k$ 位至少有一个 `1`，如 `-15 = ...0001` 或 `-7 = ...1001`），加上低 $k$ 位全 `1` 的 $2^k - 1$ 必定**恰好向第 $k$ 位产生 `+1` 进位**，从而在右移 $k$ 位后把 Floor 结果精准抬升 `+1`，恰好等于向零截断！

| 测试值 `x` | 十六进制补码 | 仅 `x >> 3` (`SAR`) | 偏置值（负数加 7） | 修正后 `x + bias` | 修正后 `SAR 3` | C 语言 `x / 8` | 结论 |
| :---: | :---: | :---: | :---: | :---: | :---: | :---: | :--- |
| **`-15`** | `0xFFFFFFF1` | `-2` (`0xFFFFFFFE`) | `+7` | `-8` (`0xFFFFFFF8`) | **`-1`** | **`-1`** | 非整除负数：成功抬升 `+1` |
| **`-8`** | `0xFFFFFFF8` | `-1` (`0xFFFFFFFF`) | `+7` | `-1` (`0xFFFFFFFF`) | **`-1`** | **`-1`** | 整除负数：低 3 位无进位，商不变 |
| **`-7`** | `0xFFFFFFF9` | `-1` (`0xFFFFFFFF`) | `+7` | `0` (`0x00000000`) | **`0`** | **`0`** | 介于 `-8` 与 `0` 之间：正确归零 |
| **`-1`** | `0xFFFFFFFF` | `-1` (`0xFFFFFFFF`) | `+7` | `+6` (`0x00000006`) | **`0`** | **`0`** | 修复 `SAR` 对 `-1` 死循环的经典问题 |
| **`0`** | `0x00000000` | `0` (`0x00000000`) | `+0` | `0` (`0x00000000`) | **`0`** | **`0`** | 零值不加偏置 |
| **`+7`** | `0x00000007` | `0` (`0x00000000`) | `+0` | `+7` (`0x00000007`) | **`0`** | **`0`** | 正数不加偏置，结果 `0` |
| **`+15`** | `0x0000000F` | `+1` (`0x00000001`) | `+0` | `+15` (`0x0000000F`) | **`+1`** | **`+1`** | 正数不加偏置，结果 `+1` |

---

## 二、`ShiftExample3Signed.c` 完整反汇编逐行拆解（Intel & AT&T 对照）

为了让你在不依赖原视频逐帧画面的情况下亲手复现全部现象，我们使用下面这份等价可复现教学代码 `ShiftExample3Signed.c`，一次性覆盖有符号左移、显式算术右移、非整除负数 `/ 8`、整除负数 `/ 8`、负数 `/ 2` 以及正数 `/ 8` 六种核心场景：

```c
// ShiftExample3Signed.c — 等价可复现教学示例
#include <stdint.h>

int main(void) {
    int32_t a = -15;        // [rbp-0x04] = 0xfffffff1（负数，非 8 的倍数）
    int32_t b = -8;         // [rbp-0x08] = 0xfffffff8（负数，恰好是 8 的倍数）
    int32_t c = -5;         // [rbp-0x0c] = 0xfffffffb（负数，演示 / 2 专属偏置）
    int32_t d = 15;         // [rbp-0x10] = 0x0000000f（正数对照）

    int32_t r_shl   = a << 2;   // [rbp-0x14] 预期：-60  (0xffffffc4) -> 单条 shl
    int32_t r_sar   = a >> 3;   // [rbp-0x18] 预期：-2   (0xfffffffe) -> 单条 sar（向 -∞）
    int32_t r_div8a = a / 8;    // [rbp-0x1c] 预期：-1   (0xffffffff) -> 偏置 +7 后 sar 3
    int32_t r_div8b = b / 8;    // [rbp-0x20] 预期：-1   (0xffffffff) -> (-8+7)>>3 == -1
    int32_t r_div2c = c / 2;    // [rbp-0x24] 预期：-2   (0xfffffffe) -> 偏置 +1 后 sar 1
    int32_t r_div8d = d / 8;    // [rbp-0x28] 预期： 1   (0x00000001) -> 正数不触发偏置

    return r_shl + r_sar + r_div8a + r_div8b + r_div2c + r_div8d; // 预期返回 -65 (0xffffffbf)
}
```

在本地 Linux x86-64 环境使用 GCC 13 关闭优化并关闭红区（Red Zone）编译，使栈帧与 OST2 教学风格高度一致：

```bash
gcc -Wall -Wextra -O0 -fno-stack-protector -mno-red-zone -g ShiftExample3Signed.c -o shift3_o0
objdump -d -M intel shift3_o0 | sed -n '/<main>:/,/^$/p'
```

### 1. Intel 语法完整反汇编（含真实机器码与逐行中文注释）

```asm
0000000000001129 <main>:
    ; === 函数序言：建立栈帧并分配 48 字节（0x30，16 字节对齐，容纳 10 个 int32_t + 8B 填充） ===
    1129:   f3 0f 1e fa             endbr64                                 ; Intel CET 间接跳转保护
    112d:   55                      push   rbp                              ; 保存调用者帧指针 RBP
    112e:   48 89 e5                mov    rbp, rsp                         ; 设置当前栈帧基址 RBP = RSP
    1131:   48 83 ec 30             sub    rsp, 0x30                        ; 开辟 48 字节局部变量栈空间

    ; === 初始化 4 个有符号 32 位局部变量（机器码末尾可见小端序补码字节） ===
    1135:   c7 45 fc f1 ff ff ff    mov    DWORD PTR [rbp-0x4], 0xfffffff1  ; a = -15
    113c:   c7 45 f8 f8 ff ff ff    mov    DWORD PTR [rbp-0x8], 0xfffffff8  ; b = -8
    1143:   c7 45 f4 fb ff ff ff    mov    DWORD PTR [rbp-0xc], 0xfffffffb  ; c = -5
    114a:   c7 45 f0 0f 00 00 00    mov    DWORD PTR [rbp-0x10], 0xf        ; d = +15

    ; === 语句 1：r_shl = a << 2;（单条 shl，无偏置） ===
    1151:   8b 45 fc                mov    eax, DWORD PTR [rbp-0x4]         ; EAX = a = 0xfffffff1 (-15)
    1154:   c1 e0 02                shl    eax, 0x2                         ; ★ EAX = 0xffffffc4 (-60)，更新 CF=1, SF=1
    1157:   89 45 ec                mov    DWORD PTR [rbp-0x14], eax        ; r_shl = -60

    ; === 语句 2：r_sar = a >> 3;（显式右移：仅单条 sar，向 -∞ 取整！） ===
    115a:   8b 45 fc                mov    eax, DWORD PTR [rbp-0x4]         ; EAX = a = 0xfffffff1 (-15)
    115d:   c1 f8 03                sar    eax, 0x3                         ; ★ EAX = 0xfffffffe (-2)，无任何偏置！
    1160:   89 45 e8                mov    DWORD PTR [rbp-0x18], eax        ; r_sar = -2

    ; === 语句 3：r_div8a = a / 8;（GCC 无分支偏置修正模式：lea + test + cmovs + sar） ===
    1163:   8b 45 fc                mov    eax, DWORD PTR [rbp-0x4]         ; EAX = -15 (0xfffffff1)
    1166:   8d 50 07                lea    edx, [rax+0x7]                   ; ★ 预计算候选偏置值 EDX = a + 7 = -8 (0xfffffff8)
    1169:   85 c0                   test   eax, eax                         ; ★ 非破坏性检测 EAX 符号位（-15 < 0 => SF=1）
    116b:   0f 48 c2                cmovs  eax, edx                         ; ★ 若 SF==1，将 EAX 替换为 EDX (-8)！
    116e:   c1 f8 03                sar    eax, 0x3                         ; ★ EAX = -8 >> 3 = 0xffffffff (-1)
    1171:   89 45 e4                mov    DWORD PTR [rbp-0x1c], eax        ; r_div8a = -1

    ; === 语句 4：r_div8b = b / 8;（精确倍数 -8 同样走偏置：(-8+7)=-1, (-1)>>3=-1） ===
    1174:   8b 45 f8                mov    eax, DWORD PTR [rbp-0x8]         ; EAX = -8 (0xfffffff8)
    1177:   8d 50 07                lea    edx, [rax+0x7]                   ; EDX = -8 + 7 = -1 (0xffffffff)
    117a:   85 c0                   test   eax, eax                         ; SF = 1
    117c:   0f 48 c2                cmovs  eax, edx                         ; EAX = -1 (0xffffffff)
    117f:   c1 f8 03                sar    eax, 0x3                         ; EAX = -1 >> 3 = 0xffffffff (-1)
    1182:   89 45 e0                mov    DWORD PTR [rbp-0x20], eax        ; r_div8b = -1

    ; === 语句 5：r_div2c = c / 2;（除以 2 的超精巧优化：shr 31 抽取符号位当偏置！） ===
    1185:   8b 45 f4                mov    eax, DWORD PTR [rbp-0xc]         ; EAX = -5 (0xfffffffb)
    1188:   89 c2                   mov    edx, eax                         ; 拷贝一份到 EDX = 0xfffffffb
    118a:   c1 ea 1f                shr    edx, 0x1f                        ; ★ 逻辑右移 31 位！负数得 EDX=1，非负得 EDX=0
    118d:   01 d0                   add    eax, edx                         ; ★ 负数 +1（-5+1=-4），非负 +0！
    118f:   d1 f8                   sar    eax, 1                           ; ★ 2 字节短编码 d1 f8！-4 >> 1 = -2 (0xfffffffe)
    1191:   89 45 dc                mov    DWORD PTR [rbp-0x24], eax        ; r_div2c = -2

    ; === 语句 6：r_div8d = d / 8;（正数 +15：test 后 SF=0，cmovs 不生效！） ===
    1194:   8b 45 f0                mov    eax, DWORD PTR [rbp-0x10]        ; EAX = +15 (0x0000000f)
    1197:   8d 50 07                lea    edx, [rax+0x7]                   ; EDX = 22（虽已算好，但将被弃用）
    119a:   85 c0                   test   eax, eax                         ; +15 > 0 => SF = 0
    119c:   0f 48 c2                cmovs  eax, edx                         ; SF==0，不传送！EAX 保持 15
    119f:   c1 f8 03                sar    eax, 0x3                         ; EAX = 15 >> 3 = 1 (0x00000001)
    11a2:   89 45 d8                mov    DWORD PTR [rbp-0x28], eax        ; r_div8d = +1

    ; === 求和返回：-60 + (-2) + (-1) + (-1) + (-2) + 1 = -65 (0xffffffbf) ===
    11a5:   8b 55 ec                mov    edx, DWORD PTR [rbp-0x14]        ; EDX = r_shl (-60)
    11a8:   8b 45 e8                mov    eax, DWORD PTR [rbp-0x18]        ; EAX = r_sar (-2)
    11ab:   01 c2                   add    edx, eax                         ; EDX = -62
    11ad:   8b 45 e4                mov    eax, DWORD PTR [rbp-0x1c]        ; EAX = r_div8a (-1)
    11b0:   01 c2                   add    edx, eax                         ; EDX = -63
    11b2:   8b 45 e0                mov    eax, DWORD PTR [rbp-0x20]        ; EAX = r_div8b (-1)
    11b5:   01 c2                   add    edx, eax                         ; EDX = -64
    11b7:   8b 45 dc                mov    eax, DWORD PTR [rbp-0x24]        ; EAX = r_div2c (-2)
    11ba:   01 c2                   add    edx, eax                         ; EDX = -66
    11bc:   8b 45 d8                mov    eax, DWORD PTR [rbp-0x28]        ; EAX = r_div8d (+1)
    11bf:   01 d0                   add    eax, edx                         ; EAX = -65 (0xffffffbf)
    11c1:   c9                      leave                                   ; 恢复 RSP、弹出旧 RBP
    11c2:   c3                      ret                                     ; 返回调用者
```

整个函数从输入到各类移位/除法分支的数据变换路径如下：

```mermaid
flowchart TD
    Init["序言分配 0x30 栈帧并初始化 a=-15, b=-8, c=-5, d=15"] --> Left["a 左移 2 位: 单条 shl eax, 0x2 得 -60"]
    Left --> RawSar["a 算术右移 3 位: 单条 sar eax, 0x3 得 -2 (向负无穷取整)"]
    RawSar --> Div8["a / 8 与 b / 8: lea edx,[rax+7] + test + cmovs + sar eax, 3"]
    Div8 --> Div2["c / 2: shr edx, 0x1f 抽符号位 + add + sar eax, 1 得 -2"]
    Div2 --> PosDiv8["d / 8: test 置 SF=0 故 cmovs 不生效, sar eax, 3 得 +1"]
    PosDiv8 --> Ret["六项累加得 EAX = 0xffffffbf (-65) 并 leave/ret 返回"]
```

### 2. Intel 语法 vs AT&T 语法关键指令速查对照

当你用默认模式的 `objdump -d` 或部分 Linux 工具查看上述代码时，看到的是 **AT&T 语法**（源在前、目标在后、寄存器带 `%`、立即数带 `$`）。特别留意下面这几条本课核心指令的双语法写法：

| 机器码 | Intel 语法（OST2 主课标准） | AT&T 语法（`objdump` 默认） | 核心注意点 |
| :--- | :--- | :--- | :--- |
| `c1 e0 02` | `shl eax, 0x2` | `shl $0x2, %eax` | 移位次数在 Intel 中位于右侧，在 AT&T 中位于左侧并带 `$` |
| `c1 f8 03` | `sar eax, 0x3` | `sar $0x3, %eax` | 注意区分 `c1 f8`（`sar`）与 `c1 ea`（`shr`）的 ModR/M 扩展位 |
| `d1 f8` | `sar eax, 1` | `sar $1, %eax` | 移位 1 位的 2 字节短编码，省去 1 字节立即数 |
| `8d 50 07` | `lea edx, [rax+0x7]` | `lea 0x7(%rax), %edx` | 地址偏移在 AT&T 中写在括号左侧 |
| `0f 48 c2` | `cmovs eax, edx` | `cmovs %edx, %eax` | AT&T 源寄存器 `%edx` 在前、目标 `%eax` 在后 |
| `99` | `cdq` | `cltd` | **最容易看蒙的差异！** Intel 叫 `cdq`，AT&T 叫 `cltd`（Convert Long to Double） |

### 3. `ShiftExample3Signed.c` 栈帧布局 ASCII 图解（执行至 `leave` 前实测快照）

```text
高地址
  +-------------------------+----------------------+------------------------+
  | RBP + 0x08              | 返回地址 (8 字节)     | 指向 __libc_start_main |
  +-------------------------+----------------------+------------------------+
  | RBP + 0x00  <-- RBP     | 保存的旧 RBP (8 字节) |                        |
  +-------------------------+----------------------+------------------------+
  | RBP - 0x04              | 0xfffffff1 (-15)     | 变量 a (小端 f1 ff ff ff) |
  | RBP - 0x08              | 0xfffffff8 (-8)      | 变量 b                 |
  | RBP - 0x0c              | 0xfffffffb (-5)      | 变量 c                 |
  | RBP - 0x10              | 0x0000000f (+15)     | 变量 d                 |
  +-------------------------+----------------------+------------------------+
  | RBP - 0x14              | 0xffffffc4 (-60)     | r_shl   = a << 2       |
  | RBP - 0x18              | 0xfffffffe (-2)      | r_sar   = a >> 3 (SAR) |
  | RBP - 0x1c              | 0xffffffff (-1)      | r_div8a = a / 8        |
  | RBP - 0x20              | 0xffffffff (-1)      | r_div8b = b / 8        |
  | RBP - 0x24              | 0xfffffffe (-2)      | r_div2c = c / 2        |
  | RBP - 0x28              | 0x00000001 (+1)      | r_div8d = d / 8        |
  +-------------------------+----------------------+------------------------+
  | RBP - 0x30  <-- RSP     | 8 字节栈对齐填充空槽  | 保证 RSP 为 16 字节对齐 |
  +-------------------------+----------------------+------------------------+
低地址
```

---

## 三、MSVC（OST2 原课）的 `CDQ` 偏置惯用法 vs GCC 实现深度对比

在 OST2 Architecture 1001 原课（Visual Studio / MSVC x64 环境）中，`ShiftExample3Signed.c` 之所以特意引入一条新指令 **`CDQ`（Convert Doubleword to Quadword）**，正是因为 **MSVC 在处理有符号除以 $2^k$ 时，并不采用 GCC 的 `lea + test + cmovs`，而是采用极其经典的 `CDQ` 掩码偏置四连招！**

### 1. 吃透新指令 `CDQ` 及其全位宽符号扩展家族

`cdq`（单字节机器码 `99`）没有任何显式操作数——它硬编码读取 **`EAX` 的最高位（Bit 31，即符号位）**，并将该比特原封不动地复制到 **`EDX` 的全部 32 个比特位**中，从而将 32 位有符号整数 `EAX` 符号扩展为 64 位拼接对 `EDX:EAX`：

- 若 `EAX >= 0`（Bit 31 为 `0`）→ `EDX = 0x00000000`（`0`），`RDX` 高 32 位清零；
- 若 `EAX < 0`（Bit 31 为 `1`）→ `EDX = 0xFFFFFFFF`（`-1`），`RDX` 高 32 位清零（因为 `cdq` 是 32 位操作数尺寸写 `EDX`！）；
- **`RFLAGS` 影响**：`cdq` **不修改任何标志位**！

x86-64 提供了一整套同源的“符号扩展家族”指令，提前记牢它们能为你扫清第 50 课 `IDIV` 的全部障碍：

| Intel 助记符 | AT&T 助记符 | 机器码 | 源 → 目标（位宽变化） | 典型用途 |
| :--- | :--- | :--- | :--- | :--- |
| **`cbw`** | `cbtw` | `66 98` | `AL` (8 位) → `AX` (16 位) | 8 位有符号扩展至 16 位 |
| **`cwde`** | `cwtl` | `98` | `AX` (16 位) → `EAX` (32 位) | 16 位有符号扩展至 32 位 |
| **`cdqe`** | `cltq` | `48 98` | `EAX` (32 位) → `RAX` (64 位) | 32 位有符号索引扩展为 64 位指针偏移 |
| **`cwd`** | `cwtd` | `66 99` | `AX` (16 位) → `DX:AX` (32 位) | 16 位 `idiv` 前准备被除数 |
| **`cdq`** | **`cltd`** | **`99`** | **`EAX` (32 位) → `EDX:EAX` (64 位)** | **MSVC 有符号 `/ 2^k` 偏置掩码；32 位 `idiv` 前准备被除数** |
| **`cqo`** | **`cqto`** | **`48 99`** | **`RAX` (64 位) → `RDX:RAX` (128 位)** | **64 位 `idiv` 前准备被除数** |

### 2. MSVC 如何用 `CDQ` 在 4 条指令内完成无分支偏置修正？

观察 MSVC 对 `int x / 8`（$k=3$，偏置 $2^3 - 1 = 7$）生成的经典四连招，仅占 9 字节且完全无跳转分支：

```asm
; MSVC x64 对有符号 (x / 8) 生成的标志性模式（OST2 原课核心！）
cdq                   ; 99        | x>=0 => EDX=0x00000000; x<0 => EDX=0xFFFFFFFF
and    edx, 7         ; 83 e2 07  | x>=0 => EDX=0;          x<0 => EDX=7 (即 2^3 - 1)
add    eax, edx       ; 01 d0     | x>=0 => EAX=x+0;        x<0 => EAX=x+7
sar    eax, 3         ; c1 f8 03  | 算术右移 3 位，向零截断！
```

而面对 `int x / 2`（$k=1$，偏置 `1`），MSVC 会祭出更省 1 条指令的“减负一等于加一”神来之笔：

```asm
; MSVC x64 对有符号 (x / 2) 生成的超短 3 指令模式
cdq                   ; 99        | x>=0 => EDX=0;    x<0 => EDX=-1 (0xFFFFFFFF)
sub    eax, edx       ; 29 d0     | x>=0 => EAX - 0;  x<0 => EAX - (-1) = EAX + 1 !!
sar    eax, 1         ; d1 f8     | 算术右移 1 位
```

用 ASCII 状态演进图并排追踪 `x = -15` 与 `x = +15` 穿过 MSVC `cdq` 四连招的每一步：

```text
场景 A: x = -15 (0xFFFFFFF1)                 场景 B: x = +15 (0x0000000F)
----------------------------------           ----------------------------------
初始:      EAX=0xFFFFFFF1  EDX=????????      初始:      EAX=0x0000000F  EDX=????????
cdq      : EAX=0xFFFFFFF1  EDX=0xFFFFFFFF    cdq      : EAX=0x0000000F  EDX=0x00000000
and edx,7: EAX=0xFFFFFFF1  EDX=0x00000007    and edx,7: EAX=0x0000000F  EDX=0x00000000
add eax,e: EAX=0xFFFFFFF8  EDX=0x00000007    add eax,e: EAX=0x0000000F  EDX=0x00000000
sar eax,3: EAX=0xFFFFFFFF  (-1)  [命中!]     sar eax,3: EAX=0x00000001  (+1)  [命中!]
```

### 3. 在 Linux 本地实测验证 MSVC `CDQ` 序列

虽然我们在 Linux 上使用 GCC，但可以通过内联汇编把 MSVC 的 4 条指令原样运行并和原生 C 语言 `x / 8` 逐项核对：

```c
// msvc_cdq_demo.c — 本地验证 OST2/MSVC 经典 CDQ 偏置序列
#include <stdio.h>
#include <stdint.h>

int32_t msvc_style_div8(int32_t x) {
    int32_t res;
    __asm__ (
        ".intel_syntax noprefix\n\t"
        "mov eax, %[in]\n\t"     // 载入被除数 x
        "cdq\n\t"                // 符号扩展 EAX -> EDX:EAX (0 或 0xFFFFFFFF)
        "and edx, 7\n\t"         // 负数取偏置 7，非负数归零
        "add eax, edx\n\t"       // 给负数加上偏置 7
        "sar eax, 3\n\t"         // 算术右移 3 位
        "mov %[out], eax\n\t"
        ".att_syntax prefix\n\t"
        : [out] "=r" (res)
        : [in] "r" (x)
        : "eax", "edx", "cc"
    );
    return res;
}

int main(void) {
    int32_t tests[] = {-15, -8, -7, -1, 0, 7, 8, 15};
    for (int i = 0; i < 8; i++) {
        int32_t x = tests[i];
        printf("x=%4d (0x%08x) | x>>3=%3d | C x/8=%3d | MSVC cdq+sar=%3d\n",
               x, (uint32_t)x, x >> 3, x / 8, msvc_style_div8(x));
    }
    return 0;
}
```

编译运行实测输出（8 组边界值 100% 与 C 除法吻合，同时凸显 `x >> 3` 在 `-15/-7/-1` 上的偏差）：

```bash
$ gcc -Wall -Wextra -O2 msvc_cdq_demo.c -o msvc_cdq_demo && ./msvc_cdq_demo
x= -15 (0xfffffff1) | x>>3= -2 | C x/8= -1 | MSVC cdq+sar= -1
x=  -8 (0xfffffff8) | x>>3= -1 | C x/8= -1 | MSVC cdq+sar= -1
x=  -7 (0xfffffff9) | x>>3= -1 | C x/8=  0 | MSVC cdq+sar=  0
x=  -1 (0xffffffff) | x>>3= -1 | C x/8=  0 | MSVC cdq+sar=  0
x=   0 (0x00000000) | x>>3=  0 | C x/8=  0 | MSVC cdq+sar=  0
x=   7 (0x00000007) | x>>3=  0 | C x/8=  0 | MSVC cdq+sar=  0
x=   8 (0x00000008) | x>>3=  1 | C x/8=  1 | MSVC cdq+sar=  1
x=  15 (0x0000000f) | x>>3=  1 | C x/8=  1 | MSVC cdq+sar=  1
```

> [!TIP]
> **逆向视角衔接：仅凭移位模式，一秒还原源码变量类型与运算符！**
> 在 IDA Pro 或 Ghidra 面对剥离了符号表的陌生函数时，把下面这张“移位指纹速查表”刻进直觉里，能让你瞬间重建高保真的 C 语义：
> - 只见单条 **`shr reg, k`** → 100% 是**无符号整数**的 `u >> k` 或 `u / 2^k`；
> - 只见单条 **`sar reg, k`**（前后无偏置）→ 100% 是**有符号整数**的显式位操作 `s >> k`；
> - 见到 **`cdq; and edx, (2^k-1); add eax, edx; sar eax, k`**（MSVC）或 **`lea edx, [rax + (2^k-1)]; test eax, eax; cmovs eax, edx; sar eax, k`**（GCC/Clang）→ 100% 是**有符号整数的除法 `s / 2^k`**！甚至不用看变量定义，你已经同时知道了它的**数据类型（`signed`）**和**准确除数（$2^k$）**！

---

## 四、GDB 动态单步实证：`RFLAGS` 细节与双平台 ABI 对比

### 1. GDB 逐步验证 `ShiftExample3Signed.c` 的寄存器与标志位演变

使用 GDB 在关键移位指令处下断点并单步跟踪（实际采集于 GCC 13 编译的 `shift3_o0`）：

```bash
gdb -batch \
  -ex "set disassembly-flavor intel" -ex "start" \
  -ex "b *(main+0x2b)" -ex "c" \
  -ex "printf \"BEFORE shl eax,2 : EAX=0x%08x (%d)\n\", \$eax, \$eax" \
  -ex "si" -ex "printf \"AFTER  shl eax,2 : EAX=0x%08x (%d)\n\", \$eax, \$eax" -ex "info reg eflags" \
  -ex "b *(main+0x34)" -ex "c" \
  -ex "printf \"BEFORE sar eax,3 : EAX=0x%08x (%d)\n\", \$eax, \$eax" \
  -ex "si" -ex "printf \"AFTER  sar eax,3 : EAX=0x%08x (%d)\n\", \$eax, \$eax" -ex "info reg eflags" \
  -ex "b *(main+0x3d)" -ex "c" \
  -ex "si" -ex "printf \"AFTER lea   edx,[rax+7]: EAX=0x%08x EDX=0x%08x\n\", \$eax, \$edx" \
  -ex "si" -ex "info reg eflags" \
  -ex "si" -ex "printf \"AFTER cmovs eax,edx    : EAX=0x%08x (%d)\n\", \$eax, \$eax" \
  -ex "si" -ex "printf \"AFTER sar   eax,3      : EAX=0x%08x (%d)\n\", \$eax, \$eax" -ex "info reg eflags" \
  -ex "b *(main+0x5f)" -ex "c" \
  -ex "si" -ex "si" -ex "printf \"AFTER shr edx,0x1f     : EAX=0x%08x (%d) EDX=0x%08x\n\", \$eax, \$eax, \$edx" \
  -ex "si" -ex "printf \"AFTER add eax,edx      : EAX=0x%08x (%d)\n\", \$eax, \$eax" \
  -ex "si" -ex "printf \"AFTER sar eax,1        : EAX=0x%08x (%d)\n\", \$eax, \$eax" -ex "info reg eflags" \
  ./shift3_o0
```

实测输出摘要与标志位逐条解码：

```text
BEFORE shl eax,2 : EAX=0xfffffff1 (-15)
AFTER  shl eax,2 : EAX=0xffffffc4 (-60)
eflags         0x293               [ CF AF SF IF ]   <-- Bit 30(1)最后从左侧移出，故 CF=1；低字节 0xc4 有3个1，PF=0

BEFORE sar eax,3 : EAX=0xfffffff1 (-15)
AFTER  sar eax,3 : EAX=0xfffffffe (-2)
eflags         0x292               [ AF SF IF ]      <-- 低3位为 001，最后移出的是 Bit 2(0)，故 CF=0！

AFTER lea   edx,[rax+7]: EAX=0xfffffff1 EDX=0xfffffff8
eflags         0x282               [ SF IF ]         <-- test eax,eax 将 SF 置 1（负数！）
AFTER cmovs eax,edx    : EAX=0xfffffff8 (-8)         <-- SF==1 触发条件传送，完成 +7 偏置
AFTER sar   eax,3      : EAX=0xffffffff (-1)
eflags         0x296               [ PF AF SF IF ]   <-- 低字节 0xff 有8个1（偶数），PF=1；Bit 2 为 0，CF=0

AFTER shr edx,0x1f     : EAX=0xfffffffb (-5) EDX=0x00000001  <-- 仅用逻辑右移 31 位就抽出符号位 1！
AFTER add eax,edx      : EAX=0xfffffffc (-4)
AFTER sar eax,1        : EAX=0xfffffffe (-2)
eflags         0x292               [ AF SF IF ]      <-- 移位 1 次：最后移出 Bit 0(0) 故 CF=0，且硬件保证 OF=0！
```

### 2. 位移位与 `CDQ` 的 `RFLAGS` 及寄存器位宽影响规范表

| 指令 | 操作数位宽写入规则 | `CF`（进位标志） | `OF`（溢出标志） | `SF / ZF / PF` |
| :--- | :--- | :--- | :--- | :--- |
| **`SHL` / `SAL`** | 32 位写入清零高 32 位；16/8 位保留高位 | 等于**最后移出左侧**的比特 | 仅当 `count == 1` 时定义：`MSB(结果) ^ CF`；`count > 1` 时**未定义** | `count > 0` 时按结果更新 |
| **`SHR`** | 同上 | 等于**最后移出右侧**的比特 | 仅当 `count == 1` 时定义：等于**原操作数 MSB**；`count > 1` 时**未定义** | `count > 0` 时按结果更新 |
| **`SAR`** | 同上 | 等于**最后移出右侧**的比特 | 仅当 `count == 1` 时定义：**恒清零 `OF = 0`**（符号位不变）；`count > 1` 时**未定义** | `count > 0` 时按结果更新 |
| **`CDQ` / `CQO`** | `cdq` 写 32 位 `EDX`（清 `RDX` 高 32 位）；`cqo` 写 64 位 `RDX` | **不修改** | **不修改** | **全部不修改** |

*(注：若移位次数放在寄存器 `CL` 中且运行时 `CL & 0x1f == 0`，则指令等价于空操作，**任何标志位都不会被修改**。)*

### 3. 双平台调用约定对照：Linux System V AMD64 vs Windows x64 (`ms_abi`)

当有符号除法位于**带参函数**且开启 `-O2` 优化时，编译器会直接对参数寄存器做偏置修正，且两个平台的寄存器选择截然不同。下面是在本地 GCC 13 `-O2` 下对同一逻辑 `return (a / 8) + (b / 2);` 分别使用默认 System V 与 `__attribute__((ms_abi))` 编译的实测对比：

```asm
; === Linux System V AMD64（第 1 参 a 在 EDI，第 2 参 b 在 ESI，无 Shadow Space） ===
shift_signed_sysv:
    test   edi, edi                ; 检查第 1 参 a 的符号位
    lea    eax, [rdi+0x7]          ; 预计算 a + 7
    cmovns eax, edi                ; ★ 若 a >= 0 (SF==0)，覆写回原值 a（反向 cmovns 减少指令数！）
    mov    edx, esi                ; 拷贝第 2 参 b 到 EDX
    shr    edx, 0x1f               ; 抽出 b 的符号位（0 或 1）
    add    edx, esi                ; b + sign(b)
    sar    eax, 0x3                ; a / 8
    sar    edx, 1                  ; b / 2
    add    eax, edx                ; 返回 (a / 8) + (b / 2)
    ret

; === Windows x64 ABI（第 1 参 a 在 ECX，第 2 参 b 在 EDX；调用者须预留 32B Shadow Space） ===
shift_signed_win64:
    test   ecx, ecx                ; 检查第 1 参 a (ECX) 的符号位
    lea    eax, [rcx+0x7]          ; 预计算 a + 7
    cmovns eax, ecx                ; 若 a >= 0，覆写回 ECX
    mov    ecx, edx                ; 拷贝第 2 参 b (EDX) 到 ECX（此时 ECX 旧值已用完，安全复用！）
    shr    ecx, 0x1f               ; 抽出 b 的符号位
    add    edx, ecx                ; b + sign(b)
    sar    eax, 0x3                ; a / 8
    sar    edx, 1                  ; b / 2
    add    eax, edx                ; 返回值统一放 EAX
    ret
```

> [!WARNING]
> **常见坑点与避坑指南：有符号移位的四大暗雷**
> 1. **C 语言中对负数执行左移（`a << 2`）属于未定义行为（UB）**：在 C99/C11 标准中，对负值有符号整数左移是严格意义上的未定义行为（尽管 x86-64 GCC/MSVC 在 `-O0` 下会老实生成 `shl`，但在 `-O2`/`-O3` 下编译器有权假设它绝不发生并激进删减分支；C23（以及 C++20）虽将补码定为唯一表示，写生产级 C 代码时仍应先转为 `uint32_t` 左移）。
> 2. **移位次数硬件取模陷阱（Shift Count Masking）**：如果误把 32 位整数右移 32 位（`sar eax, cl` 且 `cl = 32`），x86-64 硬件会先做 `32 & 0x1f == 0`，结果变成**移位 0 位（原值纹丝不动）**，而非清零或全 1！
> 3. **永远不要依赖 `count > 1` 时的 `OF` 标志**：Intel 手册明确规定 `SHL`/`SHR`/`SAR` 只有在移位次数为 `1` 时才定义 `OF`；在多位移位后用 `jo`/`jno` 跳转溢出属于架构级 Bug。
> 4. **逆向打补丁时切勿错把 `sar` 写成 `shr`**：两者的机器码仅差一个 ModR/M 扩展字段（`c1 f8` 为 `sar eax, imm8`，`c1 e8` 为 `shr eax, imm8`），一旦在负数路径里改错，会导致数组越界或整数下溢漏洞！

### 4. 承前启后：从“2 的幂位移位”迈向“通用硬件乘除法”

到这里，你已经彻底打通了无符号与有符号整数在位移位与“2 的幂”乘除优化中的全部底层细节，也为接下来的通用算术运算打好了 `CDQ` 基础。

> [!TIP]
> **逆向视角衔接（第 50 课 `MulDivExample1.c` 前瞻）**：
> 到本课为止，整个 **Bit Shifting（位移位）** 模块圆满收官——我们彻底掌握了编译器如何用 `SHL`、`SHR`、`CDQ` 与 `SAR` 搞定所有“2 的幂”乘除法。那么一旦乘数或除数变成 **非 2 的幂**（例如 `* 23`、`/ 7` 或运行期变量 `a / b`）怎么办？下一课（第 50 课）我们将正式进入 **Multiplication & Division** 模块，而今天刚认识的 `cdq` 马上就要作为 `idiv` 的铁杆搭档再度登场！

---

## 课后动手小练习

### 练习 1：手算边界值并识破 `SAR` 与 `/` 的分歧

给定 32 位有符号整数 `int32_t x = -17;`（十六进制补码为 `0xFFFFFFEF`）。请不使用计算器，直接按二进制补码推演以下 4 个表达式的 32 位十六进制结果与十进制结果：
1. `x >> 4`（x86-64 下由单条 `sar eax, 4` 执行）
2. `x / 16`（C 语言向零截断，先加偏置再 `sar eax, 4`）
3. 若不慎把 `sar eax, 4` 写错成逻辑右移 `shr eax, 4`，`EAX` 的十六进制值会变成什么？
4. 如果 `x = -16`（`0xFFFFFFF0`），`x >> 4` 与 `x / 16` 的结果还会出现分歧吗？为什么？

<details><summary>点击查看参考答案与解析</summary>

1. **`x >> 4`（单条 `sar eax, 4`）**：
   - `0xFFFFFFEF` 算术右移 4 位（左侧补 4 个 `1`，即十六进制高位补 `F`，右侧丢弃低 4 位 `F`）：
   - 得 **`0xFFFFFFFE`**，十进制为 **`-2`**（验证：$\lfloor -17 / 16 \rfloor = \lfloor -1.0625 \rfloor = -2$）。

2. **`x / 16`（加偏置 $2^4 - 1 = 15 = \text{0xF}$ 后再 `sar eax, 4`）**：
   - 先加偏置：`0xFFFFFFEF + 0x0000000F = 0xFFFFFFFE`（十进制 `-2`，注意低 4 位从 `0xF` 加 `0xF` 产生进位变成 `0xE` 并向第 4 位进 `1`，但此处 `-17 + 15 = -2 = 0xFFFFFFFE`）。
   - 再算术右移 4 位：`0xFFFFFFFE >> 4` → **`0xFFFFFFFF`**，十进制为 **`-1`**（精准向零截断！）。

3. **误用 `shr eax, 4`**：
   - 逻辑右移在最高 4 位补 `0`（十六进制首位填 `0`），丢弃末位 `F`：
   - 得 **`0x0FFFFFFE`**（十进制 `+268,435,454`，符号彻底翻转！）。

4. **`x = -16`（`0xFFFFFFF0`）时是否还有分歧？**
   - **没有分歧，两者均为 `-1`（`0xFFFFFFFF`）！**
   - 原因：`-16` 恰好是 $16 = 2^4$ 的精确倍数，其低 4 位全为 `0`（`0000`）。加上偏置 `15`（`1111`）后变成 `0xFFFFFFFF`（`-1`），低 4 位不会向第 4 位产生进位；再执行 `sar eax, 4` 依然得到 `0xFFFFFFFF`（`-1`）。

</details>

---

### 练习 2：反汇编实战——还原未知函数的参数类型与原始 C 表达式

你在分析一个 Windows x64 无符号 PE 程序时，提取到一个极短的函数反汇编（Intel 语法）：

```asm
sub_140001820:
    mov    eax, ecx
    cdq
    and    edx, 0x1f
    add    eax, edx
    sar    eax, 5
    ret
```

请回答以下问题：
1. 该函数有几个参数？传入参数是有符号还是无符号类型？
2. 还原该函数的等价 C 语言源码。
3. 如果将该函数用 GCC `-O2` 编译到 Linux x86-64（System V AMD64）平台，这段汇编通常会改写成什么形态？

<details><summary>点击查看参考答案与解析</summary>

1. **参数个数与类型**：
   - 在 Windows x64 ABI 下，第 1 个 32 位整数参数经由 `ECX` 传入，且函数中未读取 `EDX`/`R8D`/`R9D` 作为输入，因此只有 **1 个 32 位整数参数**；
   - 由于使用了 `cdq` 符号扩展、`and edx, 0x1f` 偏置修正与 `sar` 算术右移，可以 100% 确定该参数是 **有符号 32 位整数 `int32_t`（`int`）**！

2. **还原等价 C 源码**：
   - 偏置掩码为 `0x1f = 31 = 2^5 - 1`，右移位数为 `5`（$2^5 = 32$），因此这就是有符号整数除以 32：
   ```c
   #include <stdint.h>

   int32_t div_by_32(int32_t x) {
       return x / 32;
   }
   ```

3. **Linux x86-64 GCC `-O2` 下的典型形态**：
   - 第 1 参数改由 `EDI` 传入，且 GCC 偏好 `lea + test + cmovns + sar` 无分支写法：
   ```asm
   div_by_32:
       lea    eax, [rdi+0x1f]     ; 预计算 x + 31
       test   edi, edi            ; 检测 x 符号位
       cmovns eax, edi            ; 若 x >= 0 (SF==0)，覆写回原值 x
       sar    eax, 0x5            ; 算术右移 5 位
       ret
   ```

</details>

---

### 练习 3：看穿 `/ 2` 的两种无分支奇技淫巧

对比下面两段针对 32 位有符号整数 `EAX` 的汇编片段：
- **片段 A（MSVC 风格）**：
  ```asm
  cdq
  sub    eax, edx
  sar    eax, 1
  ```
- **片段 B（GCC 风格）**：
  ```asm
  mov    edx, eax
  shr    edx, 0x1f
  add    eax, edx
  sar    eax, 1
  ```

请回答：
1. 当输入 `EAX = -1`（`0xFFFFFFFF`）时，分别逐步写出片段 A 与片段 B 每条指令后的 `EAX` 与 `EDX` 值，证明两者结果完全等价。
2. 当输入 `EAX = INT32_MIN`（`-2147483648 = 0x80000000`）时，两段代码在 `sub`/`add` 之后 `EAX` 会变成什么？最终 `sar eax, 1` 会产生溢出错误吗？

<details><summary>点击查看参考答案与解析</summary>

1. **`EAX = -1`（`0xFFFFFFFF`）逐步验证**：
   - **片段 A（MSVC）**：
     - `cdq` → `EAX = 0xFFFFFFFF`, `EDX = 0xFFFFFFFF` (`-1`)
     - `sub eax, edx` → `0xFFFFFFFF - 0xFFFFFFFF = 0x00000000` (`0`)
     - `sar eax, 1` → **`0x00000000` (`0`)**
   - **片段 B（GCC）**：
     - `mov edx, eax` → `EDX = 0xFFFFFFFF`
     - `shr edx, 0x1f` → `EDX = 0x00000001` (`+1`，逻辑右移 31 位只保留最高位)
     - `add eax, edx` → `0xFFFFFFFF + 0x00000001 = 0x00000000` (`0`)
     - `sar eax, 1` → **`0x00000000` (`0`)**
   - 两者精确等价于 C 语言的 `(-1) / 2 == 0`！

2. **极端边界 `EAX = INT32_MIN`（`0x80000000 = -2147483648`）检验**：
   - `sub eax, -1` 与 `add eax, +1` 都会把 `EAX` 变为 **`0x80000001`**（十进制 `-2147483647`，注意它是向 `0` 靠近 1 步，**根本不会向下溢出**！）。
   - 执行 `sar eax, 1`：最高位补 `1`，最低位 `1` 移出，得 **`0xC0000000`**（十进制 `-1073741824`，恰好等于 `-2147483648 / 2`！）。
   - 结论：**即使面对最小 32 位负数 `INT32_MIN`，偏置修正也完全安全、绝不溢出！**

</details>

<!-- NEXT_STEP_NAV_START -->
---

> ⬅️ 上一课：[有符号算术右移 SAR、符号扩展 CDQ 与负数除法偏置原理](./48-bit-shifting-shiftexample3signed-c-intro-architecture-1001.md) ｜ 📖 [本课目录](./README.md) ｜ ➡️ 下一课：[乘除法模块导入与 IMUL/MUL/IDIV/DIV 指令全景](./50-multiplication-and-division-muldivexample1-c-intro-archite.md)
