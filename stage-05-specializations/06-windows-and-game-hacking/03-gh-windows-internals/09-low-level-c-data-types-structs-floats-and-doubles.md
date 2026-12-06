# 底层 C 数据类型（中）：结构体内存布局与浮点数的二进制及汇编本质（Low Level C Data Types - Structs, Floats & Doubles）

> 📍 **当前位置**：[首页](../../../README.md) › [🧭 通关向导](../../../LEARNING-PATH.md) › [阶段 5](../../README.md) › [方向目录](../README.md) › [5.6.2 Windows 系统底层机制（Windows Internals）](./README.md) › 第 9 / 11 课

> | 项目 | 内容 |
> | :--- | :--- |
> | **所属阶段** | [阶段 5：细分方向进阶（6 大方向全深度展开）](../../README.md) |
> | **所属课程** | [5.6.3 Guided Hacking — Rexir's Windows Internals](./README.md)（第 9 / 11 课） |
> | **原视频 / 课程直达** | [YouTube: Low Level C Data Types - Structs, Floats & Doubles](https://www.youtube.com/watch?v=C9DxoTGVzGg&list=PLt9cUwGw6CYF6Kj19mBZpfhQPsRIC5vGl&index=9) ｜ [Guided Hacking 配套文字教程](https://guidedhacking.com/threads/low-level-data-types-in-c-programming.20712/) |
> | **时长 / 章节范围** | 10:19（Rexir's Windows Internals — Low Level C Data Types 系列第 2 篇：结构体、单精度与双精度浮点数底层机制） |
> | **前置知识** | 第 7 课调用约定（Calling Conventions）、x86-64 基础寄存器与寻址方式、十六进制与小端字节序、C 语言基础结构体语法 |
> | **资料溯源与严谨度标注** | 基于本集原视频元数据与对应核心逆向技术原理编写，原样本逐帧细节与偏移请对照原视频；文中用于演示结构体对齐填充、Padding 脏数据、IEEE 754 位拆解与 SSE 标量浮点反汇编的 C/Python 本地教学程序均在 Linux x86-64（GCC 13.3 + Python 3.12）实测验证 |

## 本节学习目标

学完本课后，你将能够：

1. 深刻理解 C 语言 **`struct`（结构体）** 在编译后的底层本质：类型名称在二进制中完全消失，只剩下“基址寄存器 + 编译期常量偏移（`[reg + offset]`）”的内存访问模式。
2. 熟练推导 x86-64（Windows MSVC 与 Linux GCC）默认的 **自然对齐（Natural Alignment）与填充字节（Padding）** 规则，能够计算任意结构体的 `sizeof` 与成员偏移，并认识未清零 Padding 字节引发的 **信息泄露（Information Disclosure）** 安全隐患。
3. 彻底掌握 **IEEE 754 标准** 下 32 位 `float` 与 64 位 `double` 的二进制内存编码（符号位、移码指数、隐含前导 `1` 的尾数位），能够手动将十进制小数换算为小端序十六进制字节，并解释精度丢失、`+0.0/-0.0`、`Inf` 与 `NaN` 的底层成因。
4. 在反汇编视图中一眼识别现代 x86-64 **SSE/SSE2 标量浮点指令族**（`movss`/`movsd`、`addss`/`subsd`、`cvtss2sd`、`comiss`/`ucomisd`）与 `.rodata`/`.rdata` 常量池 RIP 相对加载特征，并理解为何浮点分支采用无符号风格跳转指令（`ja`/`jb`/`jp`）。

## 核心英文术语对照表

| 英文术语 | 中文含义 | 本课核心理解 |
| :--- | :--- | :--- |
| **Struct (Structure)** | 结构体 | C 语言中将多个异构字段打包为单一逻辑对象的复合类型，汇编层表现为连续内存块加固定字节偏移 |
| **Natural Alignment** | 自然对齐 | 要求长度为 $N$ 字节的基本类型变量尽量存放在能被 $N$ 整除的内存地址上，以契合 CPU 缓存行与内存总线宽度 |
| **Struct Padding** | 结构体填充字节 | 编译器为满足成员自然对齐与数组步长对齐，在字段之间（内部填充）或末尾（尾部填充）自动插入的占位字节 |
| **Packed Struct** | 紧凑打包结构体 | 通过 `#pragma pack(1)` 或 `__attribute__((packed))` 禁用对齐填充，常用于解析网络协议包与磁盘文件格式 |
| **Compile-time Offset** | 编译期偏移 | 结构体成员相对于对象首地址的固定字节距离（对应 C 宏 `offsetof`），编译后硬编码进机器码位移字段 |
| **IEEE 754 Standard** | IEEE 754 浮点标准 | 现代 CPU 通用实数编码规范，通过符号位（Sign）、偏置指数（Exponent）和尾数（Mantissa）表示浮点数 |
| **Exponent Bias** | 指数偏移量 / 移码基数 | 将有符号指数转为无符号存储的常量偏移：`float` 为 `127`，`double` 为 `1023`，便于硬件直接按无符号数比较大小 |
| **Hidden Leading Bit** | 隐含前导位 | 规格化 IEEE 754 浮点数的二进制科学计数法恒为 `1.xxxx`，最高位 `1` 不写入内存从而白赚 1 位尾数精度 |
| **Subnormal / Inf / NaN** | 次正规数 / 无穷大 / 非数值 | 指数域全 `0` 或全 `1` 保留的特殊编码，其中 `NaN` 与任何值（包括自身）比较均返回假，极易引发校验绕过 |
| **XMM Registers (SSE/SSE2)** | XMM 向量/浮点寄存器 | x86-64 处理器上 16 个 128 位寄存器（`XMM0`~`XMM15`），现代 ABI 用其低 32/64 位承担全部标量浮点运算与传参 |
| **Scalar Single / Double (`ss`/`sd`)** | 标量单精度 / 标量双精度 | SSE 指令后缀含义：`ss` 仅操作 XMM 低 32 位 `float`，`sd` 仅操作 XMM 低 64 位 `double` |
| **Unordered Comparison (`ucomiss`)** | 无序浮点比较 | 检测两浮点数大小并设置 `ZF`/`CF`/`PF` 标志位的指令；若任一操作数为 `NaN`，则将奇偶标志位 `PF` 置 `1` |

---

## 一、结构体（`struct`）的底层真相：内存偏移、对齐与 Padding

在 C/C++ 源代码里，`struct` 看起来是一种具备清晰字段名称与类型边界的高级抽象；但一旦经过编译器翻译为机器码，**结构体名称、字段名以及类型签名全部被剥离**。在 CPU 眼里，不存在所谓“Player 结构体”，只存在一段起始于某个虚拟地址（Base Address）的原始字节序列，以及一组写死在指令里的**编译期常量偏移（Compile-time Offsets）**。

### 1.1 为什么 `sizeof(struct)` 经常大于各成员之和？

现代 x86-64 CPU 访问内存并非逐字节随机抓取，而是按 **字长（4 / 8 字节）与缓存行（Cache Line，通常 64 字节）** 块状吞吐。如果一个 8 字节的 `double` 恰好横跨两个 8 字节对齐边界（甚至横跨两条 64 字节缓存行），CPU 必须执行两次总线读取再拼接移位（Split Load），轻则引发显著性能损耗，重则在某些严格对齐架构（如旧版 ARM/SPARC）直接触发硬件总线异常（`SIGBUS`），在多线程原子操作中更会破坏原子性。

因此，无论是 Windows 下的 MSVC 还是 Linux 下的 GCC/Clang，默认都严格遵循以下两条 **结构体自然对齐规则（Natural Alignment Rules）**：

1. **成员内部对齐（Internal Padding）**：每个成员的起始偏移量（`offsetof`）必须是其**自身对齐要求**（通常等于 `sizeof(member)`，嵌套结构体则取其内部最大成员对齐值）的整数倍；若不满足，编译器就在前一个成员后面插入空白填充字节（Padding）。
2. **结构体整体对齐（Trailing Padding）**：整个结构体的总大小 `sizeof(Struct)` 必须是其**所有成员中最大对齐值**的整数倍；若不满足，编译器在最后一个成员之后补齐尾部填充字节。这样做的根本目的是：当你声明一个结构体数组 `Struct arr[10]` 时，能够保证 `arr[1]`、`arr[2]` 乃至每一个后续元素的内部成员依然全部对齐。

对比下面两个成员完全一致、仅声明顺序不同的 C 结构体，体会字段排列对内存布局的惊人影响：

```text
[方案 A：未优化顺序 EntityUnoptimized —— 总大小 32 字节（浪费 16 字节 Padding！）]
偏移(Hex) | 00 | 01 02 03 | 04 05 06 07 | 08 | 09 0A 0B 0C 0D 0E 0F |
字段内容  |act |  PAD(3B) |   health    |tid |       PAD (7B)       |
          (1B)              (float 4B)   (1B)

偏移(Hex) | 10 11 12 13 14 15 16 17 | 18 19 | 1A 1B 1C 1D 1E 1F |
字段内容  |       timestamp         | flags |     PAD (6B)      |
          |       (double 8B)       | (2B)  |   (尾部对齐至 8B)  |

------------------------------------------------------------------------

[方案 B：按对齐值降序重排 EntityOptimized —— 总大小仅 16 字节（0 字节浪费！）]
偏移(Hex) | 00 01 02 03 04 05 06 07 | 08 09 0A 0B | 0C 0D | 0E  | 0F  |
字段内容  |       timestamp         |   health    | flags | act | tid |
          |       (double 8B)       |  (float 4B) | (2B)  |(1B) |(1B) |
```

### 1.2 紧凑打包（Packed Struct）的适用边界

在解析磁盘文件格式（如上一课的 ELF 头、第 6 课的 Windows PE 头）或网络协议报文时，外部字节流是逐字节紧凑排列的，不能容忍编译器偷偷插空洞。此时开发者会使用：
- **MSVC / 跨平台**：`#pragma pack(push, 1)` ... `#pragma pack(pop)`
- **GCC / Clang**：`struct __attribute__((packed)) MyHeader { ... };`

需要强调的是，**不要为了“省内存”盲目给业务结构体加 `packed`**——正确做法是按字段对齐要求从大到小重排成员（如上图的方案 B），既能消除 Padding 浪费，又能保持 CPU 高速对齐访存；只有在严格映射外部二进制协议/文件头时才使用 `packed`。

### 1.3 结构体作为函数参数与返回值时的 ABI 行为

结合第 7 课学过的调用约定，逆向中经常会遇到“把结构体传给函数”或“函数返回一个结构体”的场景，编译器在两大 64 位平台上的底层处理方式截然不同：

- **按指针传递（`Entity *ent`）**：最常见且高效。Windows x64 仅传一个 8 字节指针进 `RCX`，System V AMD64 传入 `RDI`。函数内部全部通过 `[rcx + 0x04]` 或 `[rdi + 0x10]` 访问成员。
- **按值传递（`Entity ent`）**：
  - **Windows x64 ABI**：规则极为干脆——**仅当结构体大小为 1、2、4、8 字节**（2 的幂）时，才直接塞入单个通用寄存器（`RCX`/`RDX`/`R8`/`R9`）按值传递；**凡是大于 8 字节（或非 2 的幂，如 12 字节）的结构体**，调用方会在自己的栈帧里先拷贝一份临时副本，再把该副本的**地址指针**塞进寄存器传给被调函数！
  - **System V AMD64 ABI（Linux/macOS）**：规则更激进——最大支持 **16 字节以内** 的结构体拆成最多两个寄存器传递（整数成员进 `RDI`/`RSI`，浮点成员进 `XMM0`/`XMM1`）；超过 16 字节才退回到栈上传递。
- **按值返回大结构体（Hidden Return Pointer / `sret`）**：若函数返回一个超过寄存器承载上限的结构体，调用方会在栈上预留接收区，并将接收区指针作为**隐藏的第 0 号参数**（Windows 放 `RCX`，Linux 放 `RDI`）悄悄传入被调函数，由被调函数直接往该地址写入字段，最后再把该指针放回 `RAX` 返回。

> [!TIP]
> **逆向视角衔接（IDA / Ghidra / ReClass 结构体还原）**
> 当你在 IDA Pro 或 Ghidra 的反汇编视图里看到同一个基址寄存器（例如 `rcx`、`rdi` 或被保存下来的 `rbx`）反复搭配一组固定的偏移量与不同宽度的读写指令出现时，例如：
> - `cmp byte ptr [rdi], 0` → `+0x00` 是 `uint8_t` / `bool`；
> - `movss xmm2, dword ptr [rdi+0x4]` → `+0x04` 是 4 字节 `float`（同时反推出 `+0x01 ~ +0x03` 极可能是 3 字节对齐 Padding）；
> - `addsd xmm1, qword ptr [rdi+0x10]` → `+0x10` 是 8 字节 `double`。
> 这就是反编译阶段“重建结构体定义（Struct Reconstruction）”的铁律：**指令的操作数宽度（`byte`/`word`/`dword`/`qword`）+ 指令族（整数 `mov`/`add` 还是浮点 `movss`/`movsd`）+ 偏移量间隔**，三者合起来就能严丝合缝地拼出原始 C 结构体布局。

---

> [!WARNING]
> **安全审计坑点：未初始化 Padding 字节导致的内存信息泄露（Kernel / Protocol Info Leak）**
> 当你在 C 语言中声明一个局部结构体并逐个给字段赋值时：
> ```c
> EntityUnoptimized pkt;
> pkt.is_active = 1; pkt.health = 100.25f; /* 逐个赋值其余字段 */
> ```
> 编译器**只生成写入有效字段的指令，绝不会自动清零中间的 16 个 Padding 字节**！那些填充洞里原封不动地残留着栈帧或堆块里之前遗留的敏感数据（如内核指针、密钥碎片、历史堆栈内容）。如果随后直接通过 `send()`、`write()` 或内核态 `copy_to_user()` / `RtlCopyMemory()` 将整个 `sizeof(pkt)` 拷贝到外部边界，就会触发经典的 **CVE 级未初始化内存信息泄露漏洞（CWE-908 / Uninitialized Padding Leak）**，甚至直接破坏 ASLR 随机化！
> **防御铁律**：凡是准备跨信任边界（网络、文件、内核-用户态）传输的结构体，赋值前必须显式执行 `memset(&pkt, 0, sizeof(pkt));`（注意：C11 标准并不强制要求 `EntityUnoptimized pkt = {0};` 必须清零 Padding，直到 C23 才进一步收紧语义，因此 `memset` 是跨编译器最可靠的加固方案）。

---

## 二、IEEE 754 浮点数的二进制编码本质（`float` 与 `double`）

整数可以用定长二进制补码精确表示，但程序和图形/物理引擎里无处不在的小数（如 `3.14159`、`0.000125`、或高达 $10^{30}$ 的物理常量）无法用固定小数点兼顾“极大范围”与“极高精度”。计算机工业界因此统一采用 **IEEE 754 浮点标准**——本质上就是**二进制版本的科学计数法**：

$$\text{Value} = (-1)^{S} \times (1.\text{Mantissa})_{2} \times 2^{\text{Exponent} - \text{Bias}}$$

### 2.1 `float`（32 位单精度）与 `double`（64 位双精度）位域全景图

```text
[1] IEEE 754 32-bit Single Precision (float, 4 Bytes, Bias = 127)
 31  30        23 22                                              0
+---+------------+-------------------------------------------------+
| S |  Exponent  |                 Mantissa / Fraction             |
+---+------------+-------------------------------------------------+
 1b      8 bits                        23 bits
     (移码: E+127)              (隐含前导 "1."，共 24 位有效精度)

[2] IEEE 754 64-bit Double Precision (double, 8 Bytes, Bias = 1023)
 63  62           52 51                                            0
+---+---------------+----------------------------------------------+
| S |   Exponent    |              Mantissa / Fraction             |
+---+---------------+----------------------------------------------+
 1b      11 bits                       52 bits
     (移码: E+1023)             (隐含前导 "1."，共 53 位有效精度)
```

关键参数对比一览表：

| 属性 | `float`（IEEE 754 binary32） | `double`（IEEE 754 binary64） |
| :--- | :---: | :---: |
| **内存大小** | 4 字节（32 位） | 8 字节（64 位） |
| **符号位（Sign）** | 1 位（`0` 为正，`1` 为负） | 1 位（`0` 为正，`1` 为负） |
| **指数位（Exponent）** | 8 位（移码 Bias = `127`，正常范围 `-126 ~ +127`） | 11 位（移码 Bias = `1023`，正常范围 `-1022 ~ +1023`） |
| **尾数位（Mantissa）** | 23 位（加隐含前导 `1` 共 24 位二进制精度） | 52 位（加隐含前导 `1` 共 53 位二进制精度） |
| **十进制有效数字** | 约 **6 ~ 7 位** | 约 **15 ~ 17 位** |
| **精确表示连续整数上限** | $2^{24} = 16,777,216$ | $2^{53} = 9,007,199,254,740,992$ |
| **典型量级范围** | $\pm 1.18 \times 10^{-38} \sim \pm 3.40 \times 10^{38}$ | $\pm 2.23 \times 10^{-308} \sim \pm 1.80 \times 10^{308}$ |

### 2.2 手工编码实演：将 `-13.625f` 翻译为 x86 内存字节

纸上得来终觉浅，下面分 5 步手工把十进制 `-13.625f` 编码成 4 个十六进制字节（后续实验 2 将用 Python 直接核验）：

1. **确定符号位 `S`**：负数，故 `S = 1`。
2. **拆分整数与小数部分转为二进制**：
   - 整数 `13`：$8 + 4 + 1 = (1101)_2$
   - 小数 `0.625`：不断乘 2 取整：$0.625 \times 2 = 1.25$（取 `1`）→ $0.25 \times 2 = 0.5$（取 `0`）→ $0.5 \times 2 = 1.0$（取 `1`），故 $0.625 = (0.101)_2$
   - 合并得：`13.625 = (1101.101)_2`
3. **规格化（Normalize）为 `1.xxxx × 2^e`**：
   - 小数点左移 3 位：$(1.101101)_2 \times 2^{3}$
   - 实际指数 $e = 3$；丢弃隐含前导 `1.` 后，尾数有效位为 `101101`，右侧补零凑满 23 位：`10110100000000000000000`
4. **计算移码指数 `E`**：
   - `E = e + Bias = 3 + 127 = 130 = (10000010)_2`
5. **拼接 32 位并转为小端序内存排布**：
   - 32 位完整二进制：`1` | `10000010` | `10110100000000000000000`
   - 每 4 位一组：`1100 0001 0101 1010 0000 0000 0000 0000` → **`0xC15A0000`**
   - x86/x86-64 **小端序（Little-Endian）** 内存中实际存储的 4 个字节为：**`00 00 5A C1`**！

### 2.3 必须认识的特殊编码与浮点陷阱

指数域全为 `0`（`0x00`）和全为 `1`（`0xFF`）被 IEEE 754 专门保留用于表示边界语义，硬件解码逻辑如下：

```mermaid
flowchart TD
    A["读取 32 位 IEEE 754 原始比特 S E M"] --> B{"检查 8 位指数域 E"}
    B -- "E 等于 0x00 全零" --> C{"检查 23 位尾数域 M"}
    C -- "M 等于 0" --> D["带符号零 +0.0 或 -0.0"]
    C -- "M 不等于 0" --> E["次正规数 Subnormal 渐进下溢 无隐含前导 1"]
    B -- "E 介于 1 到 254 之间" --> F["普通规格化数 隐含前导 1 指数为 E 减 127"]
    B -- "E 等于 0xFF 全一" --> G{"检查 23 位尾数域 M"}
    G -- "M 等于 0" --> H["正无穷 +Inf 或 负无穷 -Inf 例如 1.0 除以 0.0"]
    G -- "M 不等于 0" --> I["非数值 NaN 如 0.0 除以 0.0 与任何值比较皆为假"]
```

这一设计带来了三个在实际开发与逆向审计中极易踩坑的底层现象：

1. **十进制小数循环无法精确存储**：就像 `1/3` 在十进制里是 `0.3333...`，`0.1` 在二进制里也是无限循环小数 $(0.0001100110011\dots)_2$。因此双精度下 `0.1 + 0.2` 舍入后的 64 位十六进制是 `0x3FD3333333333334`，而字面量 `0.3` 是 `0x3FD3333333333333`——相差 1 个最低有效位（1 ULP $\approx 5.55 \times 10^{-17}$），导致 `0.1 + 0.2 == 0.3` 为 **`false`**！
2. **大数吃小数（Precision Loss）**：`float` 只有 24 位二进制有效精度，当数值达到 $2^{24} = 16,777,216.0\text{f}$ 时，相邻两个可表示浮点数的最小间隔（ULP）变成 `2.0`，此时执行 `16777216.0f + 1.0f` 经向偶数舍入后结果依然纹丝不动等于 **`16777216.0f`**！在游戏计时器或金融累计器里用 `float` 累加微小增量，运行数小时后就会“时间冻结”。
3. **`NaN` 破坏常规范围判断**：IEEE 754 规定任何涉及 `NaN` 的有序比较（`<`、`<=`、`>`、`>=`、`==`）一律返回 `false`（连 `NaN == NaN` 都是 `false`！）。若安全校验写成黑名单形式 `if (x < 0.0 || x > 100.0) return ERROR;`，一旦外部输入（如解析畸形二进制文件或反序列化网络浮点字段）传入 `NaN`，两条比较同时为 `false`，校验形同虚设！正确防御写法是**白名单取反**：`if (!(x >= 0.0 && x <= 100.0)) return ERROR;`。

---

## 三、浮点数在 x86-64 汇编层的真实形态（SSE / SSE2 与 XMM）

很多老旧教材还在用 1980 年代的 **x87 FPU 寄存器栈**（`fld`、`faddp`、`fstp`、`st(0)`~`st(7)`）讲解浮点汇编。你偶尔会在 32 位老旧 Windows 程序里见到 x87 指令，但在**现代 64 位架构（Windows x64 与 Linux System V AMD64）中，SSE/SSE2 指令集是绝对的主流标准**。

### 3.1 必须牢记的 SSE/SSE2 标量浮点指令速查表

128 位的 `XMM0`~`XMM15` 寄存器既可以做 SIMD 并行运算（后缀 `ps`/`pd`），也可以只使用其最低 32 位或 64 位处理普通 C 语言的单个 `float`（后缀 **`ss` = Scalar Single**）或单个 `double`（后缀 **`sd` = Scalar Double**）：

| 功能类别 | `float`（32 位单精度 `ss`） | `double`（64 位双精度 `sd`） | 典型反汇编含义 |
| :--- | :--- | :--- | :--- |
| **内存/寄存器搬运** | `movss xmm0, dword ptr [rdi+4]` | `movsd xmm1, qword ptr [rdi+0x10]` | 读取或写入结构体/栈上的 `float`/`double` 成员 |
| **四则与开方运算** | `addss` / `subss` / `mulss` / `divss` / `sqrtss` | `addsd` / `subsd` / `mulsd` / `divsd` / `sqrtsd` | 标量浮点加、减、乘、除、平方根 |
| **清零快捷指令** | `pxor xmm0, xmm0` / `xorps xmm0, xmm0` | `pxor xmm0, xmm0` / `xorpd xmm0, xmm0` | 高效构造浮点常量 `0.0f` / `0.0`，不访问内存 |
| **整数转浮点** | `cvtsi2ss xmm0, eax` | `cvtsi2sd xmm0, rax` | C 中的 `(float)i` 或 `(double)i` |
| **浮点截断转整数** | `cvttss2si eax, xmm0` | `cvttsd2si rax, xmm0` | C 中的 `(int)f`（中间双 `t` 代表 Truncate 向零截断） |
| **单/双精度互转** | `cvtss2sd xmm0, xmm1`（float→double） | `cvtsd2ss xmm0, xmm1`（double→float） | 隐式类型提升（如 `float` 与 `double` 混合运算） |
| **大小比较** | `comiss` / `ucomiss xmm0, xmm1` | `comisd` / `ucomisd xmm0, xmm1` | 比较两浮点数并更新 `EFLAGS` 的 `ZF`、`CF`、`PF` |

### 3.2 两大极易迷惑初学者的浮点汇编特征

1. **没有浮点立即数指令——浮点常量藏在只读数据段**：
   你绝不会在 x86-64 反汇编中看到类似 `movss xmm0, 3.14` 这样的机器指令。除 `0.0` 可用 `pxor xmm0, xmm0` 凭空清零外，几乎所有非零浮点常量（如 `-1.0`、`3.14159`、甚至取反符号掩码 `0x80000000`）都会被编译器放进 **`.rodata`（ELF）或 `.rdata`（PE）常量池**，然后通过 **RIP 相对寻址** 加载，例如 `movsd xmm0, qword ptr [rip + 0x10be]`。
2. **浮点比较后的条件跳转使用“无符号风格”助记符（`ja`/`jb`/`jp`）**：
   整数有符号比较（`cmp`）设置的是 `SF`/`OF`/`ZF`，随后接 `jg`/`jl`；而 SSE 的 `comiss`/`ucomiss` 设计为把结果写入 **`ZF`、`CF`、`PF`**（与无符号比较一致）：
   - `xmm0 > xmm1`：`ZF=0, CF=0, PF=0` → 对应 **`ja` / `jae`**
   - `xmm0 < xmm1`：`ZF=0, CF=1, PF=0` → 对应 **`jb` / `jbe`**
   - `xmm0 == xmm1`：`ZF=1, CF=0, PF=0` → 对应 **`je` / `jne`**
   - **任一值为 `NaN`（Unordered）**：`ZF=1, CF=1, PF=1` → 编译器经常用 **`jp`（Jump if Parity，`PF=1`）** 专门分流处理 `NaN` 异常！

> [!TIP]
> **逆向视角衔接（Windows x64 vs Linux System V 浮点传参）**
> 当你在分析 Windows 64 位二进制（如使用 x64dbg / IDA）时，请务必记住 Windows x64 ABI 的**槽位绑定规则**：前 4 个参数共享 4 个槽位——如果第 1 个参数是结构体指针（放 `RCX`），第 2 个参数是 `float`（放 **`XMM1`**，而不是 `XMM0`！），第 3 个参数是 `double`（放 **`XMM2`**）。而 Linux System V AMD64 则把整数与浮点寄存器池完全分开：指针放 `RDI`，第 1 个浮点放 **`XMM0`**，第 2 个浮点放 **`XMM1`**。看清这一差异，就不会在跨平台反汇编时找错参数寄存器。

---

## 四、动手实操验证：结构体 Padding、SSE 汇编与 IEEE 754 解码

下面我们在本地使用 C + GCC + `objdump` 和 Python 构建两个完全自包含的无害教学实验，亲眼验证前述每一条理论。

### 实验 1：结构体对齐、Padding 脏数据与 SSE 反汇编对照

将以下代码保存为 `struct_float_lab.c`：

```c
/* 文件名：struct_float_lab.c（结构体对齐填充、Padding 脏数据与 SSE 浮点反汇编实验） */
#include <stdio.h>
#include <stdint.h>
#include <stddef.h>
#include <string.h>

/* 1. 未优化成员顺序的结构体：产生大量内部与尾部 Padding */
typedef struct {
    uint8_t  is_active;   // 1 字节 (+0x00)
    // 编译器在此插入 3 字节 padding (+0x01 ~ +0x03)，使 float 按 4 字节对齐
    float    health;      // 4 字节 (+0x04)
    uint8_t  team_id;     // 1 字节 (+0x08)
    // 编译器在此插入 7 字节 padding (+0x09 ~ +0x0F)，使 double 按 8 字节对齐
    double   timestamp;   // 8 字节 (+0x10)
    uint16_t flags;       // 2 字节 (+0x18)
    // 编译器在此插入 6 字节尾部 padding (+0x1A ~ +0x1F)，使总大小为 8 的倍数 -> 32 字节
} EntityUnoptimized;

/* 2. 按成员对齐值从大到小重排后的结构体：零 Padding 浪费 */
typedef struct {
    double   timestamp;   // 8 字节 (+0x00)
    float    health;      // 4 字节 (+0x08)
    uint16_t flags;       // 2 字节 (+0x0C)
    uint8_t  is_active;   // 1 字节 (+0x0E)
    uint8_t  team_id;     // 1 字节 (+0x0F)
} EntityOptimized;        // 总大小仅 16 字节

/* 3. 强制 1 字节紧缩打包（常用于协议报文头 / 二进制文件格式映射） */
typedef struct __attribute__((packed)) {
    uint8_t  is_active;
    float    health;
    uint8_t  team_id;
    double   timestamp;
    uint16_t flags;
} EntityPacked;           // 总大小 1+4+1+8+2 = 16 字节（但成员处于未对齐偏移）

/* 打印任意内存块的原始小端序十六进制字节 */
static void hex_dump(const char *label, const void *ptr, size_t size) {
    const uint8_t *bytes = (const uint8_t *)ptr;
    printf("%s (%zu 字节):\n  ", label, size);
    for (size_t i = 0; i < size; i++) {
        printf("%02X ", bytes[i]);
        if ((i + 1) % 8 == 0 && i + 1 < size) {
            printf("\n  ");
        }
    }
    printf("\n");
}

/* 禁止内联，便于使用 objdump 清晰观察结构体偏移与 SSE 标量浮点汇编 */
__attribute__((noinline))
double update_entity_state(EntityUnoptimized *ent, float damage, double dt) {
    if (ent->is_active == 0) {
        return -1.0;                              // 触发从 .rodata 加载 double 常量 -1.0
    }
    ent->health = ent->health - damage;           // float 减法 -> subss
    if (ent->health < 0.0f) {                     // 浮点比较 -> comiss + ja
        ent->health = 0.0f;
    }
    ent->timestamp = ent->timestamp + dt;         // double 加法 -> addsd
    return (double)ent->health + ent->timestamp;  // float 转 double -> cvtss2sd
}

int main(void) {
    printf("=== [1] 结构体 sizeof 与成员偏移量对比 ===\n");
    printf("sizeof(EntityUnoptimized) = %zu 字节\n", sizeof(EntityUnoptimized));
    printf("  offsetof(is_active) = +0x%02zx\n", offsetof(EntityUnoptimized, is_active));
    printf("  offsetof(health)    = +0x%02zx\n", offsetof(EntityUnoptimized, health));
    printf("  offsetof(team_id)   = +0x%02zx\n", offsetof(EntityUnoptimized, team_id));
    printf("  offsetof(timestamp) = +0x%02zx\n", offsetof(EntityUnoptimized, timestamp));
    printf("  offsetof(flags)     = +0x%02zx\n", offsetof(EntityUnoptimized, flags));

    printf("\nsizeof(EntityOptimized)   = %zu 字节\n", sizeof(EntityOptimized));
    printf("sizeof(EntityPacked)      = %zu 字节\n\n", sizeof(EntityPacked));

    printf("=== [2] 观察 Padding 脏数据（未清零结构体 vs memset 清零） ===\n");
    EntityUnoptimized dirty;
    /* 用 0xAA 显式模拟栈上遗留的历史数据，演示逐字段赋值不会擦除 Padding */
    memset(&dirty, 0xAA, sizeof(dirty));
    dirty.is_active = 1;
    dirty.health    = 100.25f;
    dirty.team_id   = 2;
    dirty.timestamp = 12.5;
    dirty.flags     = 0x1337;
    hex_dump("逐字段赋值但未清零 Padding 的 EntityUnoptimized", &dirty, sizeof(dirty));

    EntityUnoptimized clean;
    memset(&clean, 0, sizeof(clean));             // 防御性做法：先整块清零
    clean.is_active = 1;
    clean.health    = 100.25f;
    clean.team_id   = 2;
    clean.timestamp = 12.5;
    clean.flags     = 0x1337;
    hex_dump("先 memset 清零再赋值的 EntityUnoptimized", &clean, sizeof(clean));

    printf("\n=== [3] 浮点运算与精度陷阱实测 ===\n");
    double res = update_entity_state(&clean, 25.5f, 0.5);
    printf("扣除 25.5f 后 health = %.2f, timestamp = %.2f, 返回值 = %.2f\n",
           clean.health, clean.timestamp, res);

    double d1 = 0.1, d2 = 0.2;
    printf("double 0.1 + 0.2 = %.17f (== 0.3 ? %s)\n",
           d1 + d2, ((d1 + d2) == 0.3) ? "true" : "false");

    float big = 16777216.0f;                      // 2^24，触发 float 23 位尾数大数吃小数边界
    printf("16777216.0f + 1.0f = %.1f (精度丢失！)\n", big + 1.0f);

    return 0;
}
```

使用 `-O1` 编译运行（`-O1` 既能消除 `-O0` 冗长的栈槽来回搬运，又保留清晰的函数骨架），再使用 `objdump` 反汇编核心函数：

```bash
gcc -Wall -Wextra -O1 struct_float_lab.c -o struct_float_lab && ./struct_float_lab
objdump -d -M intel struct_float_lab | awk '/<update_entity_state>:/,/^$/'
```

本地实测程序输出如下：

```text
=== [1] 结构体 sizeof 与成员偏移量对比 ===
sizeof(EntityUnoptimized) = 32 字节
  offsetof(is_active) = +0x00
  offsetof(health)    = +0x04
  offsetof(team_id)   = +0x08
  offsetof(timestamp) = +0x10
  offsetof(flags)     = +0x18

sizeof(EntityOptimized)   = 16 字节
sizeof(EntityPacked)      = 16 字节

=== [2] 观察 Padding 脏数据（未清零结构体 vs memset 清零） ===
逐字段赋值但未清零 Padding 的 EntityUnoptimized (32 字节):
  01 AA AA AA 00 80 C8 42 
  02 AA AA AA AA AA AA AA 
  00 00 00 00 00 00 29 40 
  37 13 AA AA AA AA AA AA 
先 memset 清零再赋值的 EntityUnoptimized (32 字节):
  01 00 00 00 00 80 C8 42 
  02 00 00 00 00 00 00 00 
  00 00 00 00 00 00 29 40 
  37 13 00 00 00 00 00 00 

=== [3] 浮点运算与精度陷阱实测 ===
扣除 25.5f 后 health = 74.75, timestamp = 13.00, 返回值 = 87.75
double 0.1 + 0.2 = 0.30000000000000004 (== 0.3 ? false)
16777216.0f + 1.0f = 16777216.0 (精度丢失！)
```

请注意第 `[2]` 部分的十六进制转储：`dirty` 中的 16 个 `AA` 字节一目了然地暴露了全部三个填充洞（`+0x01~0x03`、`+0x09~0x0F`、`+0x1A~0x1F`），而 `health = 100.25f` 对应小端字节 `00 80 C8 42`，`timestamp = 12.5` 对应 `00 00 00 00 00 00 29 40`，`flags = 0x1337` 对应 `37 13`。

再看 `update_entity_state` 的真实 x86-64（System V ABI：`rdi = ent`, `xmm0 = damage`, `xmm1 = dt`）反汇编输出，附逐行中文解析：

```asm
000000000000123e <update_entity_state>:
    123e: endbr64                                    ; Intel CET 间接跳转保护着陆垫
    1242: cmp    BYTE PTR [rdi],0x0                  ; 检查 ent->is_active (+0x00, 1 字节) 是否为 0
    1245: je     127a <update_entity_state+0x3c>     ; 若为 0，跳转至返回 -1.0 的分支
    1247: movss  xmm2,DWORD PTR [rdi+0x4]            ; 从 +0x04 加载 4 字节 float (ent->health)
    124c: subss  xmm2,xmm0                           ; 标量单精度减法：xmm2 = health - damage
    1250: pxor   xmm0,xmm0                           ; 高效清零 xmm0，构造常量 0.0f
    1254: comiss xmm0,xmm2                           ; 比较 0.0f 与新 health（无符号标志位风格）
    1257: ja     1275 <update_entity_state+0x37>     ; 若 0.0f > health (即 health < 0.0f)，跳去归零
    1259: movss  DWORD PTR [rdi+0x4],xmm2            ; 写回 ent->health (+0x04)
    125e: addsd  xmm1,QWORD PTR [rdi+0x10]           ; 标量双精度加法：dt + ent->timestamp (+0x10)
    1263: movsd  QWORD PTR [rdi+0x10],xmm1           ; 写回 ent->timestamp (+0x10)
    1268: pxor   xmm0,xmm0                           ; 清除 xmm0 历史依赖，避免部分寄存器停顿
    126c: cvtss2sd xmm0,xmm2                         ; 将单精度 float (health) 提升转换为 double
    1270: addsd  xmm0,xmm1                           ; 返回值 xmm0 = (double)health + timestamp
    1274: ret
    1275: movaps xmm2,xmm0                           ; health < 0.0f 分支：将 xmm2 置为 0.0f
    1278: jmp    1259 <update_entity_state+0x1b>     ; 跳回写回逻辑
    127a: movsd  xmm0,QWORD PTR [rip+0x10be]         ; 从 .rodata 常量池加载 double 常量 -1.0
    1282: ret
```

每一条汇编指令都与我们前文总结的规律严丝合缝：`[rdi]`、`[rdi+0x4]`、`[rdi+0x10]` 精准勾勒出了结构体的真实骨架，`movss`/`subss`/`comiss`/`ja`/`addsd`/`cvtss2sd` 和 `[rip+0x10be]` 常量池加载则完整展现了现代 SSE 浮点代码的标志性指印。

### 实验 2：Python IEEE 754 拆解器与 `NaN` 校验绕过演示

将以下脚本保存为 `ieee754_inspector.py` 并运行，用于核验手工推演结果并直观观察 `0.1 + 0.2 != 0.3` 与 `NaN` 行为：

```python
# 文件名：ieee754_inspector.py（IEEE 754 单/双精度二进制位结构拆解与边界行为验证）
import struct

def inspect_float32(val: float, label: str = "") -> None:
    """将浮点数打包为 IEEE 754 32 位单精度 float 并拆解 S/E/M 位域"""
    raw_le = struct.pack("<f", val)                 # 小端序 4 字节（x86/x64 内存真实排布）
    bits_u32 = struct.unpack("<I", raw_le)[0]       # 按 32 位无符号整数读取以便位运算拆解

    sign = (bits_u32 >> 31) & 0x1                   # 第 31 位：符号位 (1 bit)
    exp_raw = (bits_u32 >> 23) & 0xFF               # 第 30~23 位：移码指数 (8 bits, Bias=127)
    mantissa = bits_u32 & 0x7FFFFF                  # 第 22~0 位：尾数域 (23 bits)

    if exp_raw == 0xFF:
        kind = "Inf" if mantissa == 0 else "NaN"
        exp_desc = f"raw=255 ({kind})"
    elif exp_raw == 0:
        kind = "Zero" if mantissa == 0 else "Subnormal"
        exp_desc = f"raw=0 ({kind}, 实际指数=-126)"
    else:
        exp_desc = f"raw={exp_raw} (实际指数={exp_raw - 127})"

    le_hex = " ".join(f"{b:02X}" for b in raw_le)
    tag = f" [{label}]" if label else ""
    print(f"float32({val!r}){tag}:")
    print(f"  32-bit Hex : 0x{bits_u32:08X} | 内存小端字节: {le_hex}")
    print(f"  Bit Split  : S={sign} | E={exp_raw:08b} ({exp_desc}) | M={mantissa:023b}")

def inspect_float64(val: float, label: str = "") -> None:
    """将浮点数打包为 IEEE 754 64 位双精度 double 并拆解 S/E/M 位域"""
    raw_le = struct.pack("<d", val)                 # 小端序 8 字节
    bits_u64 = struct.unpack("<Q", raw_le)[0]       # 转为 64 位无符号整数

    sign = (bits_u64 >> 63) & 0x1                   # 第 63 位：符号位 (1 bit)
    exp_raw = (bits_u64 >> 52) & 0x7FF              # 第 62~52 位：移码指数 (11 bits, Bias=1023)
    mantissa = bits_u64 & 0xFFFFFFFFFFFFF           # 第 51~0 位：尾数域 (52 bits)

    le_hex = " ".join(f"{b:02X}" for b in raw_le)
    tag = f" [{label}]" if label else ""
    print(f"float64({val!r}){tag}:")
    print(f"  64-bit Hex : 0x{bits_u64:016X} | 内存小端字节: {le_hex}")
    print(f"  Bit Split  : S={sign} | E={exp_raw} (unbiased={exp_raw - 1023}) | M=0x{mantissa:013X}")

if __name__ == "__main__":
    print("=== [1] 典型单精度 float 内存编码拆解 ===")
    inspect_float32(-13.625, "手工推演验证")
    inspect_float32(100.25, "对应实验1中 health=100.25f")
    inspect_float32(0.0, "+0.0")
    inspect_float32(-0.0, "-0.0")
    inspect_float32(float("inf"), "正无穷")
    inspect_float32(float("nan"), "Quiet NaN")

    print("\n=== [2] 双精度 double 0.1 + 0.2 != 0.3 根源揭示 ===")
    a, b, c = 0.1, 0.2, 0.3
    inspect_float64(a + b, "0.1 + 0.2")
    inspect_float64(c, "字面量 0.3")
    print(f"  (0.1 + 0.2) == 0.3 ? {a + b == c} (差值 = {(a + b) - c:.3e})")

    print("\n=== [3] 安全审计警示：NaN 绕过不安全区间校验 ===")
    x = float("nan")
    unsafe_rejected = (x < 0.0 or x > 100.0)        # 危险：NaN 令两侧全为 False，直接漏过！
    safe_rejected   = not (0.0 <= x <= 100.0)       # 安全：白名单取反，NaN 必然被拦截
    print(f"  输入 NaN 时: 不安全黑名单 (x < 0 || x > 100) 拦截? {unsafe_rejected}")
    print(f"  输入 NaN 时: 安全白名单  !(0 <= x <= 100)   拦截? {safe_rejected}")
```

运行 `python3 ieee754_inspector.py` 的实测输出：

```text
=== [1] 典型单精度 float 内存编码拆解 ===
float32(-13.625) [手工推演验证]:
  32-bit Hex : 0xC15A0000 | 内存小端字节: 00 00 5A C1
  Bit Split  : S=1 | E=10000010 (raw=130 (实际指数=3)) | M=10110100000000000000000
float32(100.25) [对应实验1中 health=100.25f]:
  32-bit Hex : 0x42C88000 | 内存小端字节: 00 80 C8 42
  Bit Split  : S=0 | E=10000101 (raw=133 (实际指数=6)) | M=10010001000000000000000
float32(0.0) [+0.0]:
  32-bit Hex : 0x00000000 | 内存小端字节: 00 00 00 00
  Bit Split  : S=0 | E=00000000 (raw=0 (Zero, 实际指数=-126)) | M=00000000000000000000000
float32(-0.0) [-0.0]:
  32-bit Hex : 0x80000000 | 内存小端字节: 00 00 00 80
  Bit Split  : S=1 | E=00000000 (raw=0 (Zero, 实际指数=-126)) | M=00000000000000000000000
float32(inf) [正无穷]:
  32-bit Hex : 0x7F800000 | 内存小端字节: 00 00 80 7F
  Bit Split  : S=0 | E=11111111 (raw=255 (Inf)) | M=00000000000000000000000
float32(nan) [Quiet NaN]:
  32-bit Hex : 0x7FC00000 | 内存小端字节: 00 00 C0 7F
  Bit Split  : S=0 | E=11111111 (raw=255 (NaN)) | M=10000000000000000000000

=== [2] 双精度 double 0.1 + 0.2 != 0.3 根源揭示 ===
float64(0.30000000000000004) [0.1 + 0.2]:
  64-bit Hex : 0x3FD3333333333334 | 内存小端字节: 34 33 33 33 33 33 D3 3F
  Bit Split  : S=0 | E=1021 (unbiased=-2) | M=0x3333333333334
float64(0.3) [字面量 0.3]:
  64-bit Hex : 0x3FD3333333333333 | 内存小端字节: 33 33 33 33 33 33 D3 3F
  Bit Split  : S=0 | E=1021 (unbiased=-2) | M=0x3333333333333
  (0.1 + 0.2) == 0.3 ? False (差值 = 5.551e-17)

=== [3] 安全审计警示：NaN 绕过不安全区间校验 ===
  输入 NaN 时: 不安全黑名单 (x < 0 || x > 100) 拦截? False
  输入 NaN 时: 安全白名单  !(0 <= x <= 100)   拦截? True
```

> [!TIP]
> **逆向视角衔接（如何在反汇编中快速识别浮点取负 `-x` 与绝对值 `fabs(x)`）**
> 因为 IEEE 754 的符号位就是最高位（`float` 第 31 位 `0x80000000`，`double` 第 63 位 `0x8000000000000000`），现代编译器几乎从不用乘法 `-1.0 * x` 来取相反数，而是直接做位运算！当你在反汇编中看到：
> - `xorps xmm0, xmmword ptr [rip + mask_0x80000000]` → 翻转符号位，等价于 C 代码 **`-x`**；
> - `andps xmm0, xmmword ptr [rip + mask_0x7FFFFFFF]` → 强制将符号位清零，等价于 C 代码 **`fabsf(x)`**！
> 遇到这类看似莫名其妙的 128 位常量掩码异或/按位与指令时，千万别当成加密算法，先查一下常量池是不是 `0x80000000` 或 `0x7FFFFFFF`！

---

## 课后动手小练习

### 练习 1：手动推导复杂结构体的偏移量、总大小与优化方案
在 64 位 x86-64 默认对齐规则下（`void *` 占 8 字节），给出以下 C 结构体定义：

```c
struct PacketMeta {
    char     tag;       // 1 字节
    void    *payload;   // 8 字节
    uint16_t port;      // 2 字节
    float    rtt_ms;    // 4 字节
    uint8_t  retries;   // 1 字节
};
```

1. 请手算 `PacketMeta` 中每个成员的十六进制偏移量，以及 `sizeof(struct PacketMeta)` 的值（指出所有 Padding 洞的位置与总字节数）。
2. 在不启用 `#pragma pack(1)` 的前提下，通过重排字段顺序，最小能将 `sizeof(struct PacketMeta)` 压缩到多少字节？请写出重排后的定义。

<details>
<summary>点击查看参考答案与解析</summary>

1. **原始布局推导（`sizeof = 32` 字节，含 16 字节 Padding）**：
   - `tag`（1 字节）：偏移 **`+0x00`**；为令接下来的 8 字节指针 `payload` 按 8 字节对齐，编译器在 `+0x01 ~ +0x07` 插入 **7 字节内部 Padding**。
   - `payload`（8 字节）：偏移 **`+0x08 ~ +0x0F`**。
   - `port`（2 字节）：偏移 **`+0x10 ~ +0x11`**；为令 4 字节 `float rtt_ms` 按 4 字节对齐，编译器在 `+0x12 ~ +0x13` 插入 **2 字节内部 Padding**。
   - `rtt_ms`（4 字节）：偏移 **`+0x14 ~ +0x17`**。
   - `retries`（1 字节）：偏移 **`+0x18`**；此时已用 25 字节，而结构体最大成员对齐值为 8 字节，需向上圆整到 8 的倍数 **`32` 字节**！因此末尾 `+0x19 ~ +0x1F` 再补 **7 字节尾部 Padding**。
   - 汇总：有效字段总和为 `1 + 8 + 2 + 4 + 1 = 16` 字节，Padding 高达 `7 + 2 + 7 = 16` 字节，因此原始 **`sizeof(struct PacketMeta) = 32` 字节**（整整浪费了一半内存！）。

2. **按对齐值降序重排（`sizeof = 16` 字节，0 字节浪费）**：

```c
struct PacketMetaOptimized {
    void    *payload;   // +0x00 ~ +0x07 (8 字节)
    float    rtt_ms;    // +0x08 ~ +0x0B (4 字节)
    uint16_t port;      // +0x0C ~ +0x0D (2 字节)
    char     tag;       // +0x0E         (1 字节)
    uint8_t  retries;   // +0x0F         (1 字节)
}; // 总计正好 16 字节，且是最大对齐值 8 的整数倍
```

</details>

### 练习 2：根据原始小端字节还原 IEEE 754 单精度浮点数
你在调试器内存窗口中看到某个结构体 `+0x04` 偏移处存放着以下 4 个小端字节：

```text
00 00 94 41
```

请不运行代码，按 IEEE 754 binary32 规则手动将其解码为十进制实数。

<details>
<summary>点击查看参考答案与解析</summary>

1. **小端字节还原为 32 位十六进制值**：`00 00 94 41` 逆序拼接为 **`0x41940000`**。
2. **展开为 32 位二进制并切分 S / E / M**：
   - `0x41940000` = `0100 0001 1001 0100 0000 0000 0000 0000`
   - 符号位 **`S = 0`**（正数）
   - 移码指数 **`E = 10000011`（二进制）** = $128 + 2 + 1 = 131$ → 实际指数 $e = 131 - 127 = 4$
   - 尾数域 **`M = 0010100...0`**（后 18 位全 0）
3. **带入规格化公式计算**：
   - 加上隐含前导 `1.`：$(1.00101)_2 \times 2^{4} = (10010.1)_2$
   - 整数部分 $(10010)_2 = 16 + 2 = 18$
   - 小数部分 $(0.1)_2 = 0.5$
   - 最终结果：**`+18.5f`**（可用 `python3 -c 'import struct; print(struct.unpack("<f", bytes.fromhex("00009441"))[0])'` 秒验）。

</details>

### 练习 3：从纯反汇编片段还原原始 C 结构体与函数逻辑
观察下面这段 Linux x86-64（System V ABI）反汇编代码片段，请推测参数 `rdi` 指向的结构体包含哪些成员及大致类型，并用等价的 C 语言写出该函数源码：

```asm
check_unit:
    mov    eax, DWORD PTR [rdi+0x8]
    test   eax, eax
    jle    .L_fail
    movss  xmm0, DWORD PTR [rdi+0x10]
    addss  xmm0, DWORD PTR [rdi+0x14]
    ucomiss xmm0, DWORD PTR [rip+0x2000]   ; 假设 [rip+0x2000] 处存放 float 常量 100.0f
    ja     .L_ok
.L_fail:
    xor    eax, eax
    ret
.L_ok:
    mov    eax, 0x1
    ret
```

<details>
<summary>点击查看参考答案与解析</summary>

1. **结构体字段与类型推断**：
   - `+0x00 ~ +0x07`：本函数未访问，可能是 8 字节未知成员（如指针或两个 4 字节字段）；
   - `+0x08`：`mov eax, DWORD PTR [rdi+0x8]` 紧接有符号分支 `jle`（Jump if Less or Equal，<= 0 失败），可确认为 4 字节有符号整型 **`int32_t`**（例如 `level` 或 `count`）；
   - `+0x0C ~ +0x0F`：未访问的 4 字节空隙或未知字段；
   - `+0x10` 与 `+0x14`：分别被 `movss` 和 `addss` 按 4 字节读取并相加，可确认为两个紧邻的 4 字节单精度浮点数 **`float`**（例如 `base_score` 与 `bonus_score`）。

2. **还原后的等价 C 代码**：

```c
#include <stdint.h>

typedef struct {
    uint8_t pad0[8];     // +0x00 ~ +0x07 未知字段
    int32_t count;       // +0x08
    uint8_t pad1[4];     // +0x0C ~ +0x0F 未知字段
    float   val_a;       // +0x10
    float   val_b;       // +0x14
} Unit;

int check_unit(const Unit *u) {
    if (u->count <= 0) {
        return 0;
    }
    if ((u->val_a + u->val_b) > 100.0f) {
        return 1;
    }
    return 0;
}
```

（注意：`ucomiss` 搭配 `ja` 在操作数为 `NaN` 时会因 `CF=1, ZF=1` 而不跳转至 `.L_ok`，自然落入 `.L_fail` 返回 `0`，完美符合 IEEE 754 `NaN > 100.0f` 为假的语义。）

</details>

<!-- NEXT_STEP_NAV_START -->
---

> ⬅️ 上一课：[Linux 可执行文件的解剖图：ELF 文件格式详解](./08-elf-file-format-explained.md) ｜ 📖 [本课目录](./README.md) ｜ ➡️ 下一课：[底层 C 数据类型（下）：数组连续内存、退化机制与汇编寻址模式](./10-arrays-in-c-low-level-c-programming.md)
