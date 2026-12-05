# 第 11 课：位运算（AND / OR / XOR / 位移）——逆向加密基础（Bitwise Operators）

> 📍 **当前位置**：[首页](../../README.md) › [🧭 通关向导](../../LEARNING-PATH.md) › [阶段 1](../README.md) › [1.1 C 语言指针、堆内存与过关实战](./README.md) › 第 11 / 15 课

> | 项目 | 内容 |
> | :--- | :--- |
> | **所属阶段** | [阶段 1：C 语言基础（指针与内存）](../README.md) |
> | **所属课程** | [1.1 C 语言完整入门与过关实战 — Bro Code C Programming](./README.md)（第 11 / 15 课） |
> | **原视频 / 课程直达链接** | [YouTube 原视频直达（从 03:14:09 开始）](https://www.youtube.com/watch?v=87SH2Cn0s9A&t=11649s) |
> | **时长 / 章节范围** | `03:14:09–03:20:55`（原课约 7 分钟，精讲 C 语言按位运算符；本讲义同步拓展逆向工程必备的位掩码、循环移位与 XOR 加解密实战） |
> | **前置知识** | 第 2 课（整数类型、有符号/无符号与十六进制格式化输出）、第 4 课（逻辑运算符 `&&` / `\|\|` / `!`）、第 6 课（循环与字符数组遍历） |
> | **资料溯源与严谨度标注** | 基于 Bro Code《C Programming Full Course for free》对应章节元数据（`03:14:09 bitwise operators 🔣`）与公开教学大纲编写，忠实还原原课经典的 `x = 6`、`y = 12` 位运算演示，并结合逆向工程核心技术原理展开延伸；所有 C 代码与 `objdump` 反汇编示例均为本地 Linux x86-64（GCC 13.3.0，`-std=c11 -Wall -Wextra -Werror`）实测可复现教学示例，原视频逐帧演示与细节请对照上方直达链接。 |

**本课涵盖的 Bro Code C 原视频精确时间戳小节列表**：
- `03:14:09` — `bitwise operators 🔣`（按位与 `&`、按位或 `|`、按位异或 `^`、左移 `<<`、右移 `>>`，并补全 C 语言按位取反 `~`、位掩码操作、有符号移位陷阱、循环移位 `ROL`/`ROR` 与轻量级 XOR 加解密实战）

---

## 本节学习目标

完成本课学习与全部代码上机复现后，你应当能够独立做到以下 5 点：

1. **熟练在二进制与十六进制之间心算互转**：理解字节（Byte）、半字节（Nibble）与固定宽度无符号整数（`uint8_t` / `uint32_t`）的位布局，能够用 C 语言手写逐位二进制打印工具。
2. **精通 C 语言六大按位运算符的逐位推演**：彻底掌握 `&`、`|`、`^`、`~`、`<<`、`>>` 的运算规则，严格区分按位运算符与逻辑运算符（`&&`、`||`、`!`），并牢记运算符优先级加括号铁律。
3. **掌握位掩码（Bitmask）四大标准操作与位域解包**：能用一行 C 代码完成标志位的置 1、清 0、翻转与状态检测，并能打包/解包类似二进制协议头或内存页权限字的紧凑数据结构。
4. **识别有符号移位与整型提升陷阱，掌握循环移位（ROL / ROR）**：说清逻辑右移（`SHR`）与算术右移（`SAR`）的本质区别，规避 C11 移位未定义行为（UB），并能写出可被 GCC 优化为单条 `rol`/`ror` 汇编指令的循环移位函数。
5. **掌握 XOR（异或）自反性并实现对称加解密与逆向还原**：利用 `(P ^ K) ^ K == P` 与 `P ^ C == K` 编写单字节及多字节重复密钥加解密程序，为第 15 课过关实战与未来 Ghidra/IDA 密码算法逆向打牢底座。

---

## 核心英文术语对照表

| 英文术语 | 中文含义 | 本课核心理解 |
| :--- | :--- | :--- |
| **Bitwise Operator** | 按位运算符 | 直接针对整数在内存中的每一个二进制位（0 或 1）并行计算的运算符 |
| **Bit / Nibble / Byte** | 比特 / 半字节 / 字节 | 1 bit 为 1 个二进制位；4 bit 组成 1 个半字节（恰好对应 1 位十六进制数）；8 bit 为 1 字节 |
| **MSB / LSB** | 最高有效位 / 最低有效位 | MSB（Most Significant Bit）在最左侧，有符号数中代表符号位；LSB（Least Significant Bit）在最右侧，决定奇偶性 |
| **Bitmask** | 位掩码 | 精心构造的二进制图案（如 `0x0F`、`1U << 2`），配合 `&`/`\|`/`^` 精准读写目标比特位 |
| **Bit Flag** | 位标志 | 用单个比特（0 或 1）代表一项开关属性（如读写执行权限 `R/W/X`），把多个布尔值压缩进 1 个整数 |
| **Bitwise AND / OR / XOR / NOT** | 按位与 / 或 / 异或 / 取反 | 四种核心逻辑位运算：`&` 用于过滤清零，`\|` 用于合并置位，`^` 用于翻转加密，`~` 用于全位反转 |
| **Logical Shift** | 逻辑移位 | 针对无符号数的移位，移出的位丢弃，空出的高位或低位一律补 `0`（x86 对应 `SHL`/`SHR`） |
| **Arithmetic Right Shift** | 算术右移 | 针对有符号负数的右移，空出的高位复制原符号位 `1` 以保持负数语义（x86 对应 `SAR`） |
| **Bit Rotation (ROL / ROR)** | 循环左移 / 循环右移 | 移出边界的比特不丢弃，而是绕回另一端补入，是 SHA-256、MD5、Shellcode 哈希的标志性操作 |
| **Two's Complement** | 二进制补码 | 现代计算机表示有符号负整数的标准编码，满足 `-x == (~x) + 1`，决定了 `~6 == -7` |
| **Integer Promotion** | 整型提升 | C 语言中小于 `int` 的类型（如 `uint8_t`）参与 `~` 或移位运算前会自动拓宽为有符号 `int` |
| **Self-Inverse Property** | 自反性 | XOR 运算的核心代数性质：任意数据连续与同一密钥异或两次即还原为自身，即 `(A ^ K) ^ K == A` |
| **Known-Plaintext Attack (KPA)** | 已知明文攻击 | 若已知 XOR 密文对应的部分明文前缀（如 `"CTF{"`），只需 `明文 ^ 密文` 即可瞬间还原密钥 |
| **Strength Reduction** | 强度削弱优化 | 编译器将耗时的乘除法或取模（如 `* 8`、`/ 4`、`% 16`）自动替换为廉价的位移与按位与指令 |

---

## 一、二进制、十六进制与字节视图：逆向工程师的“透视眼”

在日常写业务代码时，我们习惯把整数 `6` 和 `12` 看作十进制数字；但在 CPU 寄存器、内存条和 Ghidra/IDA 反编译界面里，**一切数据本质上都是一串 `0` 和 `1` 组成的二进制比特流（Bit Stream）**。

之所以逆向工具（GDB、x64dbg、Ghidra、Hex 编辑器）默认全部用**十六进制（Hexadecimal，以 `0x` 开头）**而不是十进制显示内存，是因为 **4 个二进制位（1 个 Nibble / 半字节）刚好完美对应 1 个十六进制字符（`0`–`F`）**，因此 **1 个字节（8 bit）永远恰好是 2 位十六进制数**：

```text
位编号 (Bit Index):    7   6   5   4     3   2   1   0
                      MSB                               LSB
位权重 (2^n):        128  64  32  16     8   4   2   1
                    +---+---+---+---+   +---+---+---+---+
示例字节 0xB3 (179): | 1 | 0 | 1 | 1 |   | 0 | 0 | 1 | 1 |
                    +---+---+---+---+   +---+---+---+---+
                     \_____ _____/       \_____ _____/
                           V                   V
                     高 4 位 (High)       低 4 位 (Low)
                     8+2+1 = 11 -> 'B'    2+1 = 3 -> '3'
                     合并结果: 0xB3 (二进制 1011_0011)
```

为了让你看一眼十六进制就能在脑中还原出对应的 4 位二进制开关状态，建议背熟下面这张 **4-bit 十六进制速查表**（逆向分析高频必备）：

| Hex | 二进制 | 十进制 | Hex | 二进制 | 十进制 |
| :---: | :---: | :---: | :---: | :---: | :---: |
| `0x0` | `0000` | 0 | `0x8` | `1000` | 8 |
| `0x1` | `0001` | 1 | `0x9` | `1001` | 9 |
| `0x2` | `0010` | 2 | `0xA` | `1010` | 10 |
| `0x3` | `0011` | 3 | `0xB` | `1011` | 11 |
| `0x4` | `0100` | 4 | `0xC` | `1100` | 12 |
| `0x5` | `0101` | 5 | `0xD` | `1101` | 13 |
| `0x6` | `0110` | 6 | `0xE` | `1110` | 14 |
| `0x7` | `0111` | 7 | `0xF` | `1111` | 15 |

> [!NOTE]
> **工程与逆向习惯（为什么优先使用 `<stdint.h>` 定长无符号类型）**
> 普通 C 教材常直接用 `int` 做位运算，但在真实系统编程与逆向工程中，**强烈建议引入 `<stdint.h>` 并优先使用定长无符号类型**（`uint8_t`、`uint16_t`、`uint32_t`、`uint64_t`）。一方面，不同平台下 `int` 与 `long` 宽度可能变化；另一方面，无符号类型没有符号位干扰，在做右移与位掩码操作时语义完全确定，恰好对应 Ghidra 反编译界面中常见的 `byte`、`ushort`、`uint`、`ulong` 类型。

---

## 二、C 语言六大按位运算符精讲（03:14:09）

对应原视频 `03:14:09 bitwise operators 🔣`：Bro Code 在原课中选取了两个非常直观的小整数 `x = 6`（二进制 `0000_0110`）和 `y = 12`（二进制 `0000_1100`），逐一演示了 `&`、`|`、`^`、`<<`、`>>` 五种二元位运算符的效果。本节在忠实还原原课演示的基础上，同步补全 C 语言第 6 个按位运算符——**一元按位取反 `~`**。

### 2.1 六大运算符速览与单比特真值表

| 运算符 | 英文名称 | 中文含义 | 核心逐位规则 | 逆向工程最常见用途 |
| :---: | :--- | :--- | :--- | :--- |
| `&` | Bitwise AND | 按位与 | 两位**同为 1** 时结果为 `1`，否则为 `0` | 掩码过滤（清零指定位、检测标志位、奇偶判断） |
| `\|` | Bitwise OR | 按位或 | 两位**只要有一个 1** 时结果为 `1`，全 0 才为 `0` | 合并标志位（将指定比特置 `1`） |
| `^` | Bitwise XOR | 按位异或 | 两位**不相同**时结果为 `1`，相同为 `0` | 翻转指定位、寄存器清零、对称加解密与校验和 |
| `~` | Bitwise NOT | 按位取反 | 单目运算，`0` 变 `1`，`1` 变 `0` | 配合 `&` 构造“反掩码”清除特定位（`x &= ~MASK`） |
| `<<` | Left Shift | 左移 | 所有位向左移 `n` 格，右侧空位补 `0` | 构造掩码（`1U << n`）、无符号乘以 $2^n$、高位拼接 |
| `>>` | Right Shift | 右移 | 所有位向右移 `n` 格，低位丢弃 | 提取高位位域、无符号除以 $2^n$（向下取整） |

对于任意单个比特 `A` 和 `B`，逻辑型位运算的真值表如下：

| `A` | `B` | `A & B`（与） | `A \| B`（或） | `A ^ B`（异或） | `~A`（取反） |
| :---: | :---: | :---: | :---: | :---: | :---: |
| `0` | `0` | `0` | `0` | `0` | `1` |
| `0` | `1` | `0` | `1` | `1` | `1` |
| `1` | `0` | `0` | `1` | `1` | `0` |
| `1` | `1` | `1` | `1` | `0` | `0` |

### 2.2 逐位对齐手工推演（复现 `x = 6`, `y = 12`）

把 `x = 6` 与 `y = 12` 写成 8 位二进制竖式，每一列独立计算、**互不产生进位或借位**（这也是按位运算与算术加减法的根本区别）：

```text
  (1) 按位与 x & y               (2) 按位或 x | y               (3) 按位异或 x ^ y
    x = 0000_0110 (6)              x = 0000_0110 (6)              x = 0000_0110 (6)
  & y = 0000_1100 (12)           | y = 0000_1100 (12)           ^ y = 0000_1100 (12)
  --------------------           --------------------           --------------------
    z = 0000_0100 (4)              z = 0000_1110 (14)             z = 0000_1010 (10)
        只有 bit 2 同为 1             bit 1,2,3 至少有一个 1         bit 1 与 bit 3 不同

  (4) 8位按位取反 (uint8_t)~x     (5) 左移 x << 1 与 x << 2       (6) 右移 x >> 1 与 x >> 2
    x = 0000_0110 (6)              x      = 0000_0110 (6)          x      = 0000_0110 (6)
  ~ x = 1111_1001 (249 / 0xF9)     x << 1 = 0000_1100 (12 = 6*2)   x >> 1 = 0000_0011 (3 = 6/2)
                                   x << 2 = 0001_1000 (24 = 6*4)   x >> 2 = 0000_0001 (1 = 6/4)
                                           右侧空位一律补 0                  低位直接截断丢弃
```

观察右移 `6 >> 2`：十进制 `6 / 4 = 1.5`，而在二进制右移中，原本位于最低位的 `1` 被直接推过边界丢弃，自然得到向下取整的整数商 `1`。

### 2.3 完整可复现代码示例：`bitwise_basics.c`

标准 C11 的 `printf` 原生支持十进制 `%u` 与十六进制 `%X`，但直到 C23 才引入二进制格式符 `%b`。因此我们在下面亲手编写一个 `print_bits8()` 辅助函数——它本身就是利用右移与 `& 1U` 从高位到低位逐个“抠出”比特的绝佳示范！

将以下代码保存为 `bitwise_basics.c`：

```c
#include <stdint.h>
#include <stdio.h>

// 辅助函数：将 8 位无符号整数按 4-4 分组打印为二进制字符串（如 0000_0110）
void print_bits8(uint8_t value) {
    for (int bit = 7; bit >= 0; bit--) {
        // 将目标位右移到最低位，再用 & 1 取出该位是 0 还是 1
        printf("%u", (unsigned int)((value >> bit) & 1U));
        if (bit == 4) {
            printf("_"); // 每 4 位（1 个十六进制字符）加下划线方便肉眼对齐
        }
    }
}

// 辅助函数：统一格式打印标签、十进制、十六进制与 8 位二进制
void show_row(const char *label, uint8_t value) {
    printf("%-10s | dec = %3u | hex = 0x%02X | bin = ", label, value, value);
    print_bits8(value);
    printf("\n");
}

int main(void) {
    // 复现原视频 03:14:09 经典初始值：x = 6 (0000_0110), y = 12 (0000_1100)
    uint8_t x = 6;
    uint8_t y = 12;

    printf("=== 原始操作数 ===\n");
    show_row("x", x);
    show_row("y", y);

    printf("\n=== 逻辑型按位运算（&, |, ^, ~） ===\n");
    show_row("x & y",  (uint8_t)(x & y));  // 按位与：同为 1 才为 1 -> 4
    show_row("x | y",  (uint8_t)(x | y));  // 按位或：有 1 就为 1  -> 14
    show_row("x ^ y",  (uint8_t)(x ^ y));  // 按位异或：不同为 1   -> 10
    show_row("~x",     (uint8_t)(~x));     // 按位取反（截断为8位）-> 249 (0xF9)

    printf("\n=== 移位运算（<<, >>） ===\n");
    show_row("x << 1", (uint8_t)(x << 1)); // 左移 1 位（相当于 * 2）-> 12
    show_row("x << 2", (uint8_t)(x << 2)); // 左移 2 位（相当于 * 4）-> 24
    show_row("x >> 1", (uint8_t)(x >> 1)); // 右移 1 位（相当于 / 2）-> 3
    show_row("x >> 2", (uint8_t)(x >> 2)); // 右移 2 位（相当于 / 4）-> 1

    // 补充观察：有符号 32 位 int 对 6 做按位取反（二补码表示）
    int signed_x = 6;
    printf("\n[有符号 int 视角] ~6 = %d (32位十六进制: 0x%08X)\n",
           ~signed_x, (unsigned int)(~signed_x));

    return 0;
}
```

编译运行与本地实测输出（Linux x86-64, GCC 13.3.0）：

```bash
gcc -std=c11 -Wall -Wextra -Werror bitwise_basics.c -o bitwise_basics && ./bitwise_basics
```

```text
=== 原始操作数 ===
x          | dec =   6 | hex = 0x06 | bin = 0000_0110
y          | dec =  12 | hex = 0x0C | bin = 0000_1100

=== 逻辑型按位运算（&, |, ^, ~） ===
x & y      | dec =   4 | hex = 0x04 | bin = 0000_0100
x | y      | dec =  14 | hex = 0x0E | bin = 0000_1110
x ^ y      | dec =  10 | hex = 0x0A | bin = 0000_1010
~x         | dec = 249 | hex = 0xF9 | bin = 1111_1001

=== 移位运算（<<, >>） ===
x << 1     | dec =  12 | hex = 0x0C | bin = 0000_1100
x << 2     | dec =  24 | hex = 0x18 | bin = 0001_1000
x >> 1     | dec =   3 | hex = 0x03 | bin = 0000_0011
x >> 2     | dec =   1 | hex = 0x01 | bin = 0000_0001

[有符号 int 视角] ~6 = -7 (32位十六进制: 0xFFFFFFF9)
```

注意到最后一行：`~6` 在 32 位有符号 `int` 下等于 `-7`（十六进制 `0xFFFFFFF9`）！原因在于现代计算机采用**二进制补码（Two's Complement）**表示负数，恒等式为 `-x == (~x) + 1`，移项即可得出 `~x == -(x + 1)`，所以 `~6 == -(6 + 1) == -7`。下次在反编译代码里看到 `~0` 等于 `-1`（`0xFFFFFFFF`），你一眼就能反应过来！

> [!TIP]
> **逆向视角衔接（位运算与 x86-64 汇编指令的一一对应 & 编译器强度削弱）**
> 1. C 语言的六大按位运算符几乎 1:1 映射到 CPU 硬件指令：`&` → `AND`、`|` → `OR`、`^` → `XOR`、`~` → `NOT`、`<<` → `SHL`、`>>` → 无符号 `SHR` / 有符号 `SAR`。
> 2. 编译器为了追求极致性能，会自动做**强度削弱优化（Strength Reduction）**：当你写 `unsigned int a = n * 8;`、`b = n / 16;`、`c = n % 8;` 时，GCC 在汇编与 Ghidra 反编译伪代码中常常把它们变成 `n << 3`、`n >> 4`、`n & 7`！尤其是判断奇偶性 `n % 2 == 0`，在反编译代码里几乎永远呈现为 `(n & 1) == 0`。

---

## 三、位掩码（Bitmask）与标志位（Flags）：读懂系统 API 与二进制协议

在逆向分析真实软件时，你会无数次在反编译窗口里见到类似 `open(path, 0x241)`、`VirtualAlloc(..., 0x3000, 0x40)` 或者 `if ((header->flags & 0x04) != 0)` 的表达式。这些神秘的十六进制常量并不是普通数字，而是**位掩码（Bitmask）**组合而成的**位标志（Bit Flags）**。

如果一个程序有 8 个布尔开关（可读、可写、可执行、隐藏、系统、压缩、加密、锁定），用 8 个 `bool` 变量要浪费 8 字节；而用 1 个 `uint8_t` 字节的 8 个比特分别代表这 8 个开关，只需 **1 字节**，并且一条 CPU 指令就能同时修改或测试多个开关！

### 3.1 逆向工程师必背的“位掩码四大金刚”

假设我们要操作整数 `flags` 的第 `n` 位（从右往左数，最低位编号 `n = 0`），掩码记为 `MASK = (1U << n)`：

| 操作意图 | 标准 C 写法 | 底层原理解析 |
| :--- | :--- | :--- |
| **1. 置 1（Set）** | `flags \|= (1U << n);` | 任意位与 `1` 相或必为 `1`，与 `0` 相或保持原值不变 |
| **2. 清 0（Clear）** | `flags &= ~(1U << n);` | `~(1U << n)` 仅第 `n` 位为 `0`、其余全 `1`；与 `0` 相与必清零，与 `1` 相与保持不变 |
| **3. 翻转（Toggle）** | `flags ^= (1U << n);` | 任意位与 `1` 异或必然反转（`0↔1`），与 `0` 异或保持原值不变 |
| **4. 检测（Test）** | `if ((flags & (1U << n)) != 0)` | 过滤掉除第 `n` 位外的全部位；结果非零说明第 `n` 位为 `1`，等于 `0` 说明为 `0` |

除了操作单个比特，在解析 ELF/PE 文件头、网络协议包（IP/TCP/UDP）或 RGB 颜色值时，还频繁用到**位域提取公式**：
- **提取连续 `k` 位字段（起始位置 `pos`）**：`field = (word >> pos) & ((1U << k) - 1U);`
  - 例如提取 32 位整数的高 8 位（bit 31..24）：`(word >> 24) & 0xFFU`；
  - 提取中间 8 位（bit 23..16）：`(word >> 16) & 0xFFU`；
  - 提取低 16 位（bit 15..0）：`word & 0xFFFFU`。

### 3.2 完整可复现代码示例：`bitmask_flags.c`

下面的程序模拟了操作系统中常见的**内存页权限管理（R/W/X 权限位与 W^X 安全检测）**以及 **32 位紧凑二进制协议头的打包与解包**。保存为 `bitmask_flags.c` 并运行：

```c
#include <stdint.h>
#include <stdio.h>

// 使用左移定义互不重叠的 1-bit 权限掩码（对应二进制 0001, 0010, 0100, 1000）
#define PERM_READ   (1U << 0) // 0x01: 0000_0001 可读 (R)
#define PERM_WRITE  (1U << 1) // 0x02: 0000_0010 可写 (W)
#define PERM_EXEC   (1U << 2) // 0x04: 0000_0100 可执行 (X)
#define PERM_HIDDEN (1U << 3) // 0x08: 0000_1000 隐藏属性 (H)

// 辅助函数：将权限字节解析为类似 Linux/逆向调试器的 "RWXH" 视图
void print_permissions(const char *stage, uint8_t flags) {
    printf("[%s] 0x%02X -> %c%c%c%c\n",
           stage,
           flags,
           (flags & PERM_READ)   ? 'R' : '-',
           (flags & PERM_WRITE)  ? 'W' : '-',
           (flags & PERM_EXEC)   ? 'X' : '-',
           (flags & PERM_HIDDEN) ? 'H' : '-');
}

int main(void) {
    // 1. 组合权限：使用按位或 '|' 将“可读”和“可写”合并进同一个字节
    uint8_t page_flags = PERM_READ | PERM_WRITE;
    print_permissions("初始权限 (R|W)   ", page_flags);

    // 2. 置 1（Set）：开启可执行权限（类似逆向中将内存页改为 RWX）
    page_flags |= PERM_EXEC;
    print_permissions("开启 EXEC 后     ", page_flags);

    // 3. 清 0（Clear）：遵循安全原则（W^X），关闭可写权限，仅保留 RX
    page_flags &= (uint8_t)(~PERM_WRITE);
    print_permissions("关闭 WRITE 后    ", page_flags);

    // 4. 翻转（Toggle）：切换隐藏标志位（开 <-> 关）
    page_flags ^= PERM_HIDDEN;
    print_permissions("第 1 次翻转 HIDDEN", page_flags);
    page_flags ^= PERM_HIDDEN;
    print_permissions("第 2 次翻转 HIDDEN", page_flags);

    // 5. 检测（Test）：注意必须用括号把 (page_flags & MASK) 括起来！
    if ((page_flags & PERM_EXEC) != 0) {
        printf("权限检测: 当前内存页允许执行代码 (X=1)\n");
    }
    if ((page_flags & (PERM_WRITE | PERM_EXEC)) == (PERM_WRITE | PERM_EXEC)) {
        printf("安全警告: 检测到高危 RWX 可写可执行页！\n");
    } else {
        printf("安全检查: 未同时具备 W 与 X，符合 W^X 缓解策略。\n");
    }

    // 6. 位域打包与解包实战：32 位紧凑二进制协议头
    // 布局：[31..24: 版本 8bit] [23..16: 标志 8bit] [15..0: 载荷长度 16bit]
    uint32_t version = 0x02U;    // 版本 2
    uint32_t flags   = 0xA5U;    // 标志 0xA5
    uint32_t length  = 0x0400U;  // 长度 1024 字节

    // 打包：左移到目标位段后用 '|' 拼装
    uint32_t header = (version << 24) | (flags << 16) | (length & 0xFFFFU);
    printf("\n=== 32 位协议头打包与解包 ===\n");
    printf("打包后的 32 位头: 0x%08X\n", header);

    // 解包：先右移对齐到最低位，再用 '& 掩码' 截去高位干扰
    uint32_t parsed_ver   = (header >> 24) & 0xFFU;
    uint32_t parsed_flags = (header >> 16) & 0xFFU;
    uint32_t parsed_len   = header & 0xFFFFU;
    printf("解包结果 -> version = %u, flags = 0x%02X, length = %u 字节\n",
           parsed_ver, parsed_flags, parsed_len);

    return 0;
}
```

编译运行与实测输出：

```bash
gcc -std=c11 -Wall -Wextra -Werror bitmask_flags.c -o bitmask_flags && ./bitmask_flags
```

```text
[初始权限 (R|W)   ] 0x03 -> RW--
[开启 EXEC 后     ] 0x07 -> RWX-
[关闭 WRITE 后    ] 0x05 -> R-X-
[第 1 次翻转 HIDDEN] 0x0D -> R-XH
[第 2 次翻转 HIDDEN] 0x05 -> R-X-
权限检测: 当前内存页允许执行代码 (X=1)
安全检查: 未同时具备 W 与 X，符合 W^X 缓解策略。

=== 32 位协议头打包与解包 ===
打包后的 32 位头: 0x02A50400
解包结果 -> version = 2, flags = 0xA5, length = 1024 字节
```

> [!WARNING]
> **高频踩坑指南（一）：按位 vs 逻辑运算符混淆 & 优先级大坑**
> 1. **千万别把 `&` / `|` / `~` 与第 4 课的 `&&` / `||` / `!` 混用！**
>    - 逻辑运算只看“零或非零”，结果永远是布尔值 `0` 或 `1`：`6 && 12` 结果是 `1`（两者皆非零），而 `6 & 12` 结果是 `4`（逐位求与）。
>    - 逻辑运算具备**短路求值**（`0 && func()` 不会调用 `func()`），而按位运算两边**必定全部求值**！
>    - `!6` 的结果是 `0`，而 `~6` 的结果是 `-7`（全位反转）。
> 2. **C 语言著名的历史遗留优先级坑：`==` 和 `!=` 的优先级高于 `&`、`^`、`|`！**
>    - 如果你漏掉括号写成 `if (flags & PERM_EXEC == PERM_EXEC)`，编译器实际会解析为 `if (flags & (PERM_EXEC == PERM_EXEC))`，也就是 `if (flags & 1)`——原本想检测 bit 2，结果错测了 bit 0！
>    - **铁律**：凡是把 `&`、`|`、`^`、`<<`、`>>` 与任何比较或算术运算符混写时，**一律显式加小括号**，如 `if ((flags & PERM_EXEC) != 0)`！

---

## 四、移位进阶、有符号陷阱与循环移位（ROL / ROR）

初级教程往往只告诉你“`<< 1` 是乘 2，`>> 1` 是除 2”，但一旦进入真实逆向分析或密码学源码阅读，你立刻会遇到三个必须跨越的深水区：**逻辑右移与算术右移的分化**、**C11 移位未定义行为与整型提升**，以及密码算法中无处不在的**循环移位（Bit Rotation）**。

### 4.1 逻辑右移（无符号） vs 算术右移（有符号负数）

同样是二进制比特图案 `1111_0000`（`0xF0`）：
- 如果变量类型是**无符号 `uint8_t`**，它代表正数 `240`。右移 2 位时执行**逻辑右移（Logical Right Shift，x86 指令 `SHR`）**，左侧空出的两位**补 `0`**，得到 `0011_1100`（`60`）。
- 如果变量类型是**有符号 `int8_t`**，它的最高位（MSB）为 `1`，在二补码下代表负数 `-16`。在 x86-64 GCC 等主流平台上，对有符号负数右移执行的是**算术右移（Arithmetic Right Shift，x86 指令 `SAR`）**，左侧空位**复制原符号位 `1`**，得到 `1111_1100`（`-4`），从而保持“负数右移依然是负数”的算术含义！

```text
原始字节 (同为 0xF0):    1 1 1 1 _ 0 0 0 0

[情况 A] uint8_t (无符号 240) >> 2  -->  逻辑右移 (SHR): 高位补 0
         [0 0] 1 1 _ 1 1 0 0  = 0x3C (十进制 60)

[情况 B] int8_t  (有符号 -16) >> 2  -->  算术右移 (SAR): 高位复制符号位 1
         [1 1] 1 1 _ 1 1 0 0  = 0xFC (十进制 -4)
```

> [!WARNING]
> **高频踩坑指南（二）：C11 移位未定义行为（UB）与整型提升陷阱**
> 1. **对有符号负数做左移，或有符号正数左移导致 1 溢出进入符号位**：在 C11 标准中属于**未定义行为（Undefined Behavior）**；做位运算与加密计算时请**始终使用无符号类型**（`uint8_t`、`uint32_t`、`unsigned int`）。
> 2. **移位位数 `< 0` 或 `>= 类型总位数`**：例如对 32 位 `uint32_t x` 执行 `x << 32` 或 `x >> 32` 同样是 C11 未定义行为！在 x86-64 硬件上，CPU 的移位指令实际上会自动把移位量与 `31` 做按位与（`shift & 31`），导致 `x << 32` 在运行时悄悄变成 `x << 0`（完全没移位！），而不是清零！
> 3. **整型提升（Integer Promotion）陷阱**：`uint8_t mask = 0x0F;` 在执行 `~mask` 时，C 语言会先把 `mask` 自动提升为 32 位有符号 `int`（`0x0000000F`）再按位取反，得到 `0xFFFFFFF0`（`-16`）。如果你直接拿 `~mask` 和 `0xF0` 比较：`if (~mask == 0xF0)` 结果竟然是**假**！正确写法必须显式截断：`if ((uint8_t)(~mask) == 0xF0)` 或 `if (((~mask) & 0xFFU) == 0xF0)`。

### 4.2 循环移位（ROL / ROR）：密码学与反编译的常客

普通的 `<<` 与 `>>` 会把移出边界的比特直接丢弃，属于**有损操作**（信息丢了就还原不回来了）。而加密算法（如 SHA-256、MD5、ChaCha20、AES 辅助变换）与恶意软件 Shellcode 常用的 API 哈希算法（如经典的 **ROR13**）要求数据被彻底打乱的同时保留全部信息熵，这就需要**循环移位（Bit Rotation）**：

```text
8 位循环左移示例: ROL8(0xB3, 3)

原始字节 0xB3:   [1 0 1]  1 0 0 1 1
                  \___/   \_______/
              即将移出左端   向左平移 3 位
                   |           |
                   |     +-----+
                   |     V
                   |  1 0 0 1 1 [1 0 1]   <-- 左端移出的 101 无缝绕回右端！
                   +------------->
结果字节 0x9D:        1 0 0 1 _ 1 1 0 1   (0x9D)
```

C 语言没有内置 `rol` / `ror` 运算符，但我们可以用**左移 + 右移 + 按位或**完美合成：
- 8 位循环左移 `n` 位（`0 < n < 8`）：`(uint8_t)((x << n) | (x >> (8U - n)))`
- 32 位循环右移 `n` 位（安全防 `n == 0` 触发 UB 写法）：`n &= 31U; (x >> n) | (x << ((32U - n) & 31U))`

### 4.3 完整可复现代码示例与 GCC `-O2` 真实汇编观察：`shift_and_rotate.c`

将下面的代码保存为 `shift_and_rotate.c`：

```c
#include <stdint.h>
#include <stdio.h>

// 8 位无符号循环左移（ROL8）：左端移出的位无缝补回右端
// 写法 (shift & 7U) 避免移位量 >= 8 触发未定义行为（UB）
uint8_t rol8(uint8_t val, unsigned int shift) {
    shift &= 7U;
    if (shift == 0U) {
        return val;
    }
    return (uint8_t)((val << shift) | (val >> (8U - shift)));
}

// 8 位无符号循环右移（ROR8）：右端移出的位无缝补回左端
uint8_t ror8(uint8_t val, unsigned int shift) {
    shift &= 7U;
    if (shift == 0U) {
        return val;
    }
    return (uint8_t)((val >> shift) | (val << (8U - shift)));
}

// 32 位无符号循环右移（ROR32）：常见于 SHA-256 与 Windows Shellcode Hash (ROR13)
uint32_t ror32(uint32_t val, unsigned int shift) {
    shift &= 31U;
    return (val >> shift) | (val << ((32U - shift) & 31U));
}

int main(void) {
    printf("=== 1. 逻辑右移 (无符号) vs 算术右移 (有符号负数) ===\n");
    uint8_t u_val = 0xF0U; // 无符号 240 (1111_0000)
    int8_t  s_val = -16;   // 有符号 -16 (二补码同样是 1111_0000)

    // 无符号右移 2 位：高位补 0 -> 0011_1100 (60 / 0x3C)
    uint8_t u_shr = (uint8_t)(u_val >> 2);
    // 有符号负数右移 2 位（x86-64 GCC 执行算术右移 SAR）：高位补符号位 1 -> 1111_1100 (-4)
    int8_t  s_sar = (int8_t)(s_val >> 2);

    printf("无符号 0x%02X (%3u) >> 2 = 0x%02X (%3u)  [高位补 0，逻辑右移]\n",
           u_val, u_val, u_shr, u_shr);
    printf("有符号 0x%02X (%3d) >> 2 = 0x%02X (%3d)  [高位补 1，算术右移]\n",
           (uint8_t)s_val, s_val, (uint8_t)s_sar, s_sar);

    printf("\n=== 2. 整型提升陷阱：uint8_t 取反 ===\n");
    uint8_t mask = 0x0FU; // 0000_1111
    int promoted_not = ~mask; // mask 先提升为 32 位 int (0x0000000F)，取反成 0xFFFFFFF0 (-16)
    uint8_t truncated_not = (uint8_t)(~mask); // 显式截断回 8 位 -> 0xF0 (240)
    printf("~0x0F 未截断 (int)    : %d (0x%08X)\n",
           promoted_not, (unsigned int)promoted_not);
    printf("~0x0F 截断为 uint8_t  : %u (0x%02X)\n",
           truncated_not, truncated_not);

    printf("\n=== 3. 循环移位（ROL8 / ROR8 / ROR32）验证 ===\n");
    uint8_t byte_in = 0xB3U; // 二进制 1011_0011
    uint8_t rotated = rol8(byte_in, 3); // 循环左移 3 位 -> 1001_1101 (0x9D)
    uint8_t restored = ror8(rotated, 3); // 再循环右移 3 位 -> 还原为 0xB3
    printf("原始字节       : 0x%02X\n", byte_in);
    printf("ROL8(x, 3)     : 0x%02X\n", rotated);
    printf("ROR8(结果, 3)  : 0x%02X (完美无损还原)\n", restored);

    uint32_t hash_seed = 0x12345678U;
    printf("ROR32(0x%08X, 8) = 0x%08X\n", hash_seed, ror32(hash_seed, 8));

    return 0;
}
```

编译运行与实测输出：

```bash
gcc -std=c11 -Wall -Wextra -Werror shift_and_rotate.c -o shift_and_rotate && ./shift_and_rotate
```

```text
=== 1. 逻辑右移 (无符号) vs 算术右移 (有符号负数) ===
无符号 0xF0 (240) >> 2 = 0x3C ( 60)  [高位补 0，逻辑右移]
有符号 0xF0 (-16) >> 2 = 0xFC ( -4)  [高位补 1，算术右移]

=== 2. 整型提升陷阱：uint8_t 取反 ===
~0x0F 未截断 (int)    : -16 (0xFFFFFFF0)
~0x0F 截断为 uint8_t  : 240 (0xF0)

=== 3. 循环移位（ROL8 / ROR8 / ROR32）验证 ===
原始字节       : 0xB3
ROL8(x, 3)     : 0x9D
ROR8(结果, 3)  : 0xB3 (完美无损还原)
ROR32(0x12345678, 8) = 0x78123456
```

更精彩的是，如果我们开启 `-O2` 优化并用 `objdump` 提前偷看一眼编译器为 `rol8` 和 `ror32` 生成的 x86-64 汇编指令（为阶段 2 预热！）：

```bash
gcc -std=c11 -O2 -c shift_and_rotate.c -o shift_and_rotate.o
objdump -d -M intel shift_and_rotate.o | awk '/<rol8>:/,/^$/'
objdump -d -M intel shift_and_rotate.o | awk '/<ror32>:/,/^$/'
```

本地 GCC 13.3.0 实测反汇编输出：

```text
0000000000000000 <rol8>:
   0:   f3 0f 1e fa             endbr64
   4:   89 f8                   mov    eax,edi
   6:   89 f1                   mov    ecx,esi
   8:   d2 c0                   rol    al,cl
   a:   c3                      ret

0000000000000020 <ror32>:
  20:   f3 0f 1e fa             endbr64
  24:   89 f8                   mov    eax,edi
  26:   89 f1                   mov    ecx,esi
  28:   d3 c8                   ror    eax,cl
  2a:   c3                      ret
```

> [!TIP]
> **逆向视角衔接（看懂反编译器里的循环移位指纹）**
> 现代编译器非常聪明：它识别出 `(val << shift) | (val >> (8 - shift))` 的惯用模式后，直接将其折叠成了单条硬件循环移位指令 `rol al, cl` 和 `ror eax, cl`！反过来，当你以后用 Ghidra/IDA 反编译二进制文件时，看到 `((bVar1 << 3) | (bVar1 >> 5))` 或者内置宏 `ROL1(bVar1, 3)`、`ROR4(uVar2, 13)`，要立刻条件反射地认出：“这是 8 位循环左移 3 位 / 32 位循环右移 13 位，八成遇到了自定义加密、混淆器或 API 哈希算法！”

---

## 五、逆向加密基石：XOR（异或）的自反性与对称加解密实战

如果说在全部位运算符中选出**逆向工程、CTF CrackMe、恶意软件分析与密码学出镜率最高的一号主角**，那非 **按位异或 `^`（XOR）** 莫属。从最简单的字符串隐藏、流密码（RC4、ChaCha20）到高级加密标准（AES 的 `AddRoundKey` 轮密钥加），底层全部离不开 XOR 的四大代数性质：

1. **归零律**：`A ^ A == 0`（任何数与自身异或必为 `0`）。
2. **恒等律**：`A ^ 0 == A`（任何数与 `0` 异或保持原值不变）。
3. **交换律与结合律**：`A ^ B == B ^ A`，`(A ^ B) ^ C == A ^ (B ^ C)`。
4. **自反性（核心加解密魔法）**：

$$
\text{Cipher} = \text{Plain} \oplus \text{Key}
$$

$$
\text{Cipher} \oplus \text{Key} = (\text{Plain} \oplus \text{Key}) \oplus \text{Key} = \text{Plain} \oplus (\text{Key} \oplus \text{Key}) = \text{Plain} \oplus 0 = \text{Plain}
$$

而且把两边同时再异或一次 $\text{Plain}$，立刻得到逆向破解最常用的**已知明文反推密钥公式**：

$$
\text{Plain} \oplus \text{Cipher} = \text{Key}
$$

下面用流程图直观展示 XOR 对称加解密与逆向密钥还原的完整闭环：

```mermaid
flowchart LR
    P["明文 Plaintext (例如 'A' = 0x41)"] --> ENC["按位异或 XOR (^)"]
    K1["密钥 Key (例如 0x5A)"] --> ENC
    ENC --> C["密文 Ciphertext (0x41 ^ 0x5A = 0x1B)"]
    C --> DEC["再次按位异或 XOR (^)"]
    K2["同一密钥 Key (0x5A)"] --> DEC
    DEC --> P2["无损还原明文 ('A' = 0x41)"]
    P --> KPA["逆向反推: 明文 ^ 密文"]
    C --> KPA
    KPA --> RK["直接还原出密钥 Key (0x5A)"]
```

### 5.1 完整可复现代码示例：`xor_cipher_demo.c`

下面的程序演示了逆向实战中最常见的两种 XOR 形态：**单字节 XOR 字符串混淆**，以及**多字节重复密钥（Repeating-Key）XOR 加解密与已知明文密钥反推**。保存为 `xor_cipher_demo.c`：

```c
#include <stddef.h>
#include <stdint.h>
#include <stdio.h>
#include <string.h>

// 辅助函数：以十六进制字节流打印缓冲区（逆向分析中观察密文/载荷的标准视图）
void print_hex(const char *label, const uint8_t *buf, size_t len) {
    printf("%s: ", label);
    for (size_t i = 0; i < len; i++) {
        printf("%02X ", buf[i]);
    }
    printf("\n");
}

// 重复密钥 XOR 加解密函数：由于 XOR 的自反性，加密与解密完全共用同一个函数！
void xor_crypt(uint8_t *data, size_t data_len, const uint8_t *key, size_t key_len) {
    for (size_t i = 0; i < data_len; i++) {
        // i % key_len 实现多字节密钥循环复用
        data[i] ^= key[i % key_len];
    }
}

int main(void) {
    // 1. 单字节 XOR 字符串混淆演示（常见于 CTF 与恶意软件隐藏可读字符串）
    char secret[] = "AdminPass!";
    size_t secret_len = strlen(secret);
    uint8_t single_key = 0x5AU;

    printf("=== 1. 单字节 XOR 加密与解密（Key = 0x%02X） ===\n", single_key);
    printf("原始明文      : %s\n", secret);
    print_hex("明文 Hex      ", (const uint8_t *)secret, secret_len);

    // 加密：每个字节与 0x5A 异或
    xor_crypt((uint8_t *)secret, secret_len, &single_key, 1);
    print_hex("XOR 密文 Hex  ", (const uint8_t *)secret, secret_len);

    // 解密：用同一个 0x5A 再异或一次，无损还原
    xor_crypt((uint8_t *)secret, secret_len, &single_key, 1);
    printf("解密还原明文  : %s\n\n", secret);

    // 2. 多字节重复密钥 XOR 与“已知明文反推密钥”演示
    const char *plain_text = "RE_IS_FUN!";
    size_t len = strlen(plain_text);
    const uint8_t multi_key[] = {0x4B, 0x33, 0x59}; // 3 字节密钥 "K3Y"
    uint8_t buffer[32];
    memcpy(buffer, plain_text, len);

    printf("=== 2. 多字节重复密钥 XOR（3 字节 Key） ===\n");
    print_hex("原始明文 Hex  ", buffer, len);

    // 加密
    xor_crypt(buffer, len, multi_key, sizeof(multi_key));
    print_hex("多字节密文 Hex", buffer, len);

    // 逆向视角：假如分析者知道前 3 个明文字节是 "RE_"，直接 明文 ^ 密文 即可还原密钥！
    printf("已知明文反推密钥: ");
    for (size_t i = 0; i < 3; i++) {
        uint8_t recovered_key_byte = (uint8_t)plain_text[i] ^ buffer[i];
        printf("0x%02X('%c') ", recovered_key_byte, recovered_key_byte);
    }
    printf("\n");

    // 用密钥解密还原
    xor_crypt(buffer, len, multi_key, sizeof(multi_key));
    buffer[len] = '\0';
    printf("多字节解密还原: %s\n", (char *)buffer);

    return 0;
}
```

编译运行与实测输出：

```bash
gcc -std=c11 -Wall -Wextra -Werror xor_cipher_demo.c -o xor_cipher_demo && ./xor_cipher_demo
```

```text
=== 1. 单字节 XOR 加密与解密（Key = 0x5A） ===
原始明文      : AdminPass!
明文 Hex      : 41 64 6D 69 6E 50 61 73 73 21 
XOR 密文 Hex  : 1B 3E 37 33 34 0A 3B 29 29 7B 
解密还原明文  : AdminPass!

=== 2. 多字节重复密钥 XOR（3 字节 Key） ===
原始明文 Hex  : 52 45 5F 49 53 5F 46 55 4E 21 
多字节密文 Hex: 19 76 06 02 60 06 0D 66 17 6A 
已知明文反推密钥: 0x4B('K') 0x33('3') 0x59('Y') 
多字节解密还原: RE_IS_FUN!
```

> [!TIP]
> **逆向视角衔接（XOR 在真实逆向分析中的三大经典“马脚”与后续实战预告）**
> 1. **汇编里的寄存器清零惯用法**：在 x86-64 汇编中，把寄存器设为 `0` 很少写 `mov eax, 0`（占 5 字节机器码），几乎全部写成 `xor eax, eax`（仅占 2 字节且利用归零律 `A ^ A == 0`），千万别把它误判为加密逻辑！
> 2. **零字节泄露密钥弱点**：因为恒等律 `0x00 ^ Key == Key`，如果恶意软件用重复密钥 XOR 加密了一个包含大量 `0x00` 填充字节的 PE 文件或结构体，打开密文的 Hex 视图就会直接看到循环重复出现的原始密钥明文！
> 3. **无临时变量 XOR 交换识别**：你还记得第 8 课的三步交换吗？老派程序或混淆器偶尔会写出 `a ^= b; b ^= a; a ^= b;` 来原地交换两个整型变量。在工程中**不要**使用这种写法（一旦 `a` 和 `b` 指向同一块内存地址，`a ^= a` 会瞬间把原值清零销毁），但在 Ghidra 反编译代码里见到连续三条交叉异或语句时，要能一眼认出它只是个 `swap(a, b)`！
>
> 在第 15 课阶段 1 终局实战中，我们将把这里学到的 XOR 校验打包编译成独立二进制程序，亲手用 `strings` 和 `objdump` 验证为什么明文密码“一眼暴露”，而经过 XOR 混淆后的密文字节数组却能躲过静态字符串扫描。

---

## 课后动手小练习

### 练习 1：状态标志寄存器管理工具（位掩码四大操作综合）

**题目要求**：
使用 1 个 `uint8_t status = 0;` 变量存储某个后台服务的 4 个状态位：
- `FLAG_AUTH`（bit 0，`0x01`）：已通过身份认证
- `FLAG_ADMIN`（bit 1，`0x02`）：具备管理员权限
- `FLAG_DEBUG`（bit 2，`0x04`）：处于调试模式
- `FLAG_LOCKED`（bit 3，`0x08`）：账户已锁定

请编写一个完整 C 程序，依次完成以下操作并在每一步打印 `status` 的十六进制值与各标志位状态（0 或 1）：
1. 一条语句同时开启 `FLAG_AUTH` 与 `FLAG_DEBUG`；
2. 翻转 `FLAG_ADMIN`；
3. 关闭 `FLAG_DEBUG`（不能影响其余位）；
4. 编写判定条件：仅当 `AUTH == 1`、`ADMIN == 1` **且** `LOCKED == 0` 时输出 `"校验通过: 允许进入管理员控制台。"`（注意运算符优先级括号！）。

<details>
<summary>点击查看参考答案与解析</summary>

完整可编译参考代码（`ex1_status_flags.c`）：

```c
#include <stdint.h>
#include <stdio.h>

#define FLAG_AUTH   (1U << 0) // 0x01: 已认证
#define FLAG_ADMIN  (1U << 1) // 0x02: 管理员权限
#define FLAG_DEBUG  (1U << 2) // 0x04: 调试模式
#define FLAG_LOCKED (1U << 3) // 0x08: 账户锁定

void dump_status(const char *step, uint8_t status) {
    printf("%s -> 0x%02X (AUTH=%u, ADMIN=%u, DEBUG=%u, LOCKED=%u)\n",
           step,
           status,
           (unsigned int)((status >> 0) & 1U),
           (unsigned int)((status >> 1) & 1U),
           (unsigned int)((status >> 2) & 1U),
           (unsigned int)((status >> 3) & 1U));
}

int main(void) {
    uint8_t status = 0; // 初始全部标志位为 0
    dump_status("初始状态      ", status);

    // 1. 同时开启 AUTH 与 DEBUG
    status |= (FLAG_AUTH | FLAG_DEBUG);
    dump_status("开启 AUTH+DBG ", status);

    // 2. 翻转 ADMIN（0 -> 1）
    status ^= FLAG_ADMIN;
    dump_status("翻转 ADMIN    ", status);

    // 3. 关闭 DEBUG（仅清零 bit 2，不影响其余位）
    status &= (uint8_t)(~FLAG_DEBUG);
    dump_status("关闭 DEBUG    ", status);

    // 4. 安全判定：必须同时满足 AUTH=1、ADMIN=1 且 LOCKED=0
    if (((status & (FLAG_AUTH | FLAG_ADMIN)) == (FLAG_AUTH | FLAG_ADMIN)) &&
        ((status & FLAG_LOCKED) == 0)) {
        printf("校验通过: 允许进入管理员控制台。\n");
    } else {
        printf("校验拒绝: 权限不足或账户已锁定。\n");
    }

    return 0;
}
```

编译运行与实测输出：

```bash
gcc -std=c11 -Wall -Wextra -Werror ex1_status_flags.c -o ex1_status_flags && ./ex1_status_flags
```

```text
初始状态       -> 0x00 (AUTH=0, ADMIN=0, DEBUG=0, LOCKED=0)
开启 AUTH+DBG  -> 0x05 (AUTH=1, ADMIN=0, DEBUG=1, LOCKED=0)
翻转 ADMIN     -> 0x07 (AUTH=1, ADMIN=1, DEBUG=1, LOCKED=0)
关闭 DEBUG     -> 0x03 (AUTH=1, ADMIN=1, DEBUG=0, LOCKED=0)
校验通过: 允许进入管理员控制台。
```

**解析**：检测多个标志位是否**同时**开启时，最优雅的写法是 `(status & (FLAG_A | FLAG_B)) == (FLAG_A | FLAG_B)`；注意千万不要写成 `!= 0`，因为 `!= 0` 只要两者之一为 1 就会成立。

</details>

---

### 练习 2：逆向加密实战——破解单字节 XOR 隐藏 Flag

**题目要求**：
你在逆向分析一个 CrackMe 程序的数据段时，提取出一段长度为 12 字节的神秘密文数组：

```c
const uint8_t cipher[] = {
    0x16, 0x01, 0x13, 0x2E, 0x0D, 0x1A,
    0x07, 0x0A, 0x02, 0x1C, 0x1B, 0x28
};
```

已知该程序使用了**单字节固定密钥 XOR** 加密一段 Flag，且按照比赛惯例，明文一定以 `"CTF{"` 开头（`'C'` 的 ASCII 码为 `0x43`）。
请不要暴力猜解，直接利用 XOR 的自反性编写一段 C 程序：
1. 根据首字节反推出加密使用的单字节密钥 `key`；
2. 用该密钥解出完整 12 字符明文 Flag 并打印验证。

<details>
<summary>点击查看参考答案与解析</summary>

完整可编译参考代码（`ex2_xor_crack.c`）：

```c
#include <stddef.h>
#include <stdint.h>
#include <stdio.h>

int main(void) {
    // 题目给出的未知单字节 XOR 密文字节数组（共 12 字节）
    const uint8_t cipher[] = {
        0x16, 0x01, 0x13, 0x2E, 0x0D, 0x1A,
        0x07, 0x0A, 0x02, 0x1C, 0x1B, 0x28
    };
    size_t len = sizeof(cipher) / sizeof(cipher[0]);

    // 第 1 步：利用已知明文前缀 'C' (0x43) 与密文首字节异或反推密钥
    // 原理：(Plain ^ Key) ^ Plain = Key
    uint8_t key = cipher[0] ^ (uint8_t)'C';
    printf("反推出的单字节密钥: 0x%02X (十进制 %u)\n", key, key);

    // 第 2 步：用反推出的密钥解密全部字节并补齐 '\0'
    char plain[32];
    for (size_t i = 0; i < len; i++) {
        plain[i] = (char)(cipher[i] ^ key);
    }
    plain[len] = '\0';

    printf("还原出的完整 Flag : %s\n", plain);
    return 0;
}
```

编译运行与实测输出：

```bash
gcc -std=c11 -Wall -Wextra -Werror ex2_xor_crack.c -o ex2_xor_crack && ./ex2_xor_crack
```

```text
反推出的单字节密钥: 0x55 (十进制 85)
还原出的完整 Flag : CTF{XOR_WIN}
```

**解析**：
- 密文首字节 `0x16` 与已知明文首字符 `'C'`（`0x43`）异或：`0x16 ^ 0x43 = 0x55`（二进制 `0101_0101`）。
- 再拿密文第 2–4 字节快速交叉验证：`0x01 ^ 0x55 = 0x54 ('T')`、`0x13 ^ 0x55 = 0x46 ('F')`、`0x2E ^ 0x55 = 0x7B ('{')`，完美吻合 `"CTF{"`，立即确认密钥就是 `0x55`！这就是逆向分析中极其高效的**已知明文攻击（Known-Plaintext Attack）**。

</details>

---

### 练习 3：Ghidra 反编译读码初体验——逆向复合位变换校验函数

**题目要求**：
下面是一段模仿 Ghidra 反编译风格编写的教学示例校验函数（目标是对 4 字节用户口令 `param_1` 进行位变换并比对内置密文）：

```c
int check_token(const uint8_t *param_1, int param_2) {
    const uint8_t target[4] = {0x3F, 0x67, 0x8F, 0xB7};
    uint8_t bVar1;
    int iVar2;

    if (param_2 != 4) {
        return 0;
    }
    for (iVar2 = 0; iVar2 < 4; iVar2 = iVar2 + 1) {
        bVar1 = param_1[iVar2] ^ 0xA5U;
        bVar1 = (uint8_t)((bVar1 << 3) | (bVar1 >> 5));
        if (bVar1 != target[iVar2]) {
            return 0;
        }
    }
    return 1;
}
```

请回答以下 3 个问题：
1. 循环体内对每个输入字节依次做了哪两步位运算变换？其中 `(bVar1 << 3) | (bVar1 >> 5)` 是什么经典操作？
2. 要逆向求出能让 `check_token` 返回 `1` 的 4 字节正确口令，应该按照什么**先后顺序**执行逆变换？请算出完整的 4 字符口令！
3. **延伸思考**：如果你在另一份 Ghidra 反编译代码里看到 `if ((uVar1 & 1) == 0)` 和 `uVar2 = uVar1 >> 3;`（其中 `uVar1` 为无符号整数），它们最可能对应原始 C 代码中的哪两条普通算术语句？

<details>
<summary>点击查看参考答案与解析</summary>

1. **正向算法拆解**：
   - 第 1 步：`bVar1 = param_1[i] ^ 0xA5` —— 将输入字节与固定密钥 `0xA5` 做按位异或。
   - 第 2 步：`bVar1 = (bVar1 << 3) | (bVar1 >> 5)` —— 由于 `3 + 5 = 8`，这是标准的 **8 位循环左移 3 位（`ROL8(bVar1, 3)`）**。

2. **逆向顺序与完整求解（“穿鞋袜原则”：先穿的后脱！）**：
   - 正向过程是先 `XOR 0xA5`、再 `ROL8(..., 3)`；因此逆向还原必须**严格倒序**：
     - 逆变换第 1 步：对 `target[i]` 做 **8 位循环右移 3 位** `ROR8(target[i], 3) = (uint8_t)((target[i] >> 3) | (target[i] << 5))`；
     - 逆变换第 2 步：将结果再做一次 **`^ 0xA5`**（利用 XOR 自反性还原）。
   - 逐字节求解验证：
     - `target[0] = 0x3F` (`0011_1111`) → `ROR8(3)` = `1110_0111` (`0xE7`) → `0xE7 ^ 0xA5 = 0x42` → `'B'`
     - `target[1] = 0x67` (`0110_0111`) → `ROR8(3)` = `1110_1100` (`0xEC`) → `0xEC ^ 0xA5 = 0x49` → `'I'`
     - `target[2] = 0x8F` (`1000_1111`) → `ROR8(3)` = `1111_0001` (`0xF1`) → `0xF1 ^ 0xA5 = 0x54` → `'T'`
     - `target[3] = 0xB7` (`1011_0111`) → `ROR8(3)` = `1111_0110` (`0xF6`) → `0xF6 ^ 0xA5 = 0x53` → `'S'`
   - 最终还原出的正确 4 字符口令为：**`"BITS"`**！

   附一键验证逆向脚本（`ex3_solve.c`）：

```c
#include <stdint.h>
#include <stdio.h>

static uint8_t ror8(uint8_t x, unsigned int n) {
    return (uint8_t)((x >> n) | (x << (8U - n)));
}

int main(void) {
    const uint8_t target[4] = {0x3F, 0x67, 0x8F, 0xB7};
    char token[5];

    for (int i = 0; i < 4; i++) {
        // 先撤消 ROL8(3) -> ROR8(3)，再撤消 ^ 0xA5
        token[i] = (char)(ror8(target[i], 3) ^ 0xA5U);
    }
    token[4] = '\0';

    printf("逆向还原出的正确口令: %s\n", token);
    return 0;
}
```

   编译运行实测输出：

```text
逆向还原出的正确口令: BITS
```

3. **编译器强度削弱识别**：
   - `if ((uVar1 & 1) == 0)` 对应原始代码中的**偶数判断** `if (uVar1 % 2 == 0)`（二进制最低位为 `0` 即为偶数）。
   - `uVar2 = uVar1 >> 3;` 对应原始代码中的**无符号整除 8** `uVar2 = uVar1 / 8;`（右移 3 位等价于除以 $2^3 = 8$）。

</details>

<!-- NEXT_STEP_NAV_START -->
---

> ⬅️ 上一课：[伪随机数机制与控制台交互小程序](./10-random-numbers-and-mini-games.md) ｜ 📖 [本课目录](./README.md) ｜ ➡️ 下一课：[内存地址、指针、动态堆内存（malloc/free）与大小端](./12-memory-addresses-and-pointers.md)
