# 底层 C 数据类型（下）：数组连续内存、退化机制与汇编寻址模式（Arrays in C - Low Level C Programming）

> 📍 **当前位置**：[首页](../../../README.md) › [🧭 通关向导](../../../LEARNING-PATH.md) › [阶段 5](../../README.md) › [方向目录](../README.md) › [5.6.2 Windows 系统底层机制（Windows Internals）](./README.md) › 第 10 / 11 课

> | 项目 | 内容 |
> | :--- | :--- |
> | **所属阶段** | [阶段 5：细分方向进阶（6 大方向全深度展开）](../../README.md) |
> | **所属课程** | [5.6.3 Guided Hacking — Rexir's Windows Internals](./README.md)（第 10 / 11 课） |
> | **原视频 / 课程直达** | [YouTube: Arrays in C - Low Level C Programming](https://www.youtube.com/watch?v=FN5_By9vQfM&list=PLt9cUwGw6CYF6Kj19mBZpfhQPsRIC5vGl&index=10) ｜ [Guided Hacking 配套文字教程](https://guidedhacking.com/threads/low-level-data-types-in-c-programming.20712/) |
> | **时长 / 章节范围** | 8:29（Rexir's Windows Internals — Low Level C Data Types 系列第 3 篇：C 语言数组的内存模型、退化规律与汇编表示） |
> | **前置知识** | 第 9 课 C 结构体对齐与浮点底层机制、第 7 课函数调用约定、进程虚拟内存分区（栈/堆/`.data`/`.bss`）、x86-64 基础寻址 |
> | **资料溯源与严谨度标注** | 基于本集原视频元数据与对应核心逆向技术原理编写，原样本逐帧细节与偏移请对照原视频；文中用于演示四类存储区数组分布、数组退化、真二维数组 vs 指针数组、SIB 寻址与 Stack Canary 保护机制的本地 C 实验均在 Linux x86-64（GCC 13.3）实测验证 |

## 本节学习目标

学完本课后，你将能够：

1. 深刻理解 C 语言数组在虚拟内存中的本质——**不含长度元数据的连续内存块（Contiguous Memory）**，并掌握基址加步长公式 `&arr[i] == Base + i * sizeof(T)` 与 **数组退化为指针（Array-to-Pointer Decay）** 的规则及例外情形。
2. 清晰辨别 **栈静态数组（Stack）**、**全局静态数组（`.data`/`.bss`）** 与 **堆动态数组（Heap）** 的内存分布与生命周期差异，并能从内存拓扑和反汇编层面一眼区分 **真二维行主序数组（`T[R][C]`）** 与 **指针数组（`T*[]` / Jagged Array）**。
3. 熟练识读 x86-64 汇编中访问数组的三大标志性模式：**硬件 SIB 寻址（`[base + index * scale + disp]`）**、非 2 的幂结构体数组步长合成（`lea` / `imul`），以及循环遍历时的指针递增强度削弱（Strength Reduction）。
4. 从系统防御与安全审计视角理解 C 数组缺乏自动边界检查引发的 **越界读/写（OOB Read/Write）** 根源，以及现代编译器与操作系统提供的 **Stack Canary（`/GS` / `-fstack-protector-strong`）**、**ASLR**、**DEP/NX** 与安全边界校验防护体系。

## 核心英文术语对照表

| 英文术语 | 中文含义 | 本课核心理解 |
| :--- | :--- | :--- |
| **Contiguous Memory** | 连续内存排布 | 数组中所有同类型元素在虚拟地址空间中无缝紧邻存放，这是实现 $O(1)$ 随机索引的物理基石 |
| **Zero-Based Indexing** | 零基下标索引 | C 数组从 `0` 开始编号，原因极为朴素：`arr[0]` 恰好表示“相对首地址偏移 `0` 个元素步长” |
| **Array-to-Pointer Decay** | 数组向指针退化 | 除 `sizeof`、`&` 等极少数语境外，数组名在表达式和函数传参中自动转换为指向首元素的指针 `T *` |
| **Static Array (Stack / Global)** | 静态数组（栈 / 全局区） | 元素个数在编译期确定、内存直接划拨于函数栈帧或 PE/ELF 的 `.data`/`.bss` 段中的定长数组 |
| **Dynamic Array (Heap)** | 堆动态数组 | 运行时通过 `malloc`/`calloc`/`HeapAlloc` 在堆上按需申请的连续块，栈上仅保存其 8 字节首地址指针 |
| **Row-Major Order** | 行主序存储 | C/C++ 多维数组的物理展平规则：第 0 行所有列紧接第 1 行所有列，构成一整块一维连续内存 |
| **Jagged Array / Array of Pointers** | 锯齿数组 / 指针数组 | 外层数组存放若干行指针，各行独立分配在不同地址，访问元素需要两次间接内存解引用 |
| **Stride** | 步长 / 元素跨度 | 数组中相邻两个元素首地址之间的字节距离，等于 `sizeof(Element)`（结构体数组含尾部 Padding） |
| **SIB Addressing Mode** | 比例-变址-基址寻址 | x86-64 硬件原生指令编码 `[Base + Index * Scale + Disp]`，其中 `Scale` 仅支持 `1`、`2`、`4`、`8` |
| **Strength Reduction** | 强度削弱优化 | 编译器将循环内重复的“乘法计算下标偏移”优化为每次迭代直接把指针加上常量步长（`add ptr, stride`） |
| **Out-of-Bounds (OOB)** | 数组越界访问 | 下标小于 `0` 或大于等于数组长度时读写相邻栈/堆内存的行为，是信息泄露与缓冲区溢出的核心成因 |
| **Stack Canary / GS Cookie** | 栈金丝雀 / 安全 Cookie | 编译器在栈数组与保存的返回地址之间埋设的随机校验值（Linux `fs:0x28`，Windows `/GS`），用于拦截栈溢出 |

---

## 一、C 数组的内存本质：无元数据连续块与数组退化

在 Python（`list`）、Java（`int[]`）或 Rust（`Vec<T>` / `[T]`）等现代语言里，数组对象在内存中通常会携带一个隐藏头部字段来记录“当前长度”，每次访问 `arr[i]` 运行时都会自动核对 `0 <= i < len`。**但 C 语言彻底抛弃了这层开销**：声明 `int32_t arr[4];` 时，编译器只在虚拟内存中划出一块严丝合缝的 **`4 × 4 = 16` 字节**，前后不附带任何长度标记，也不在生成的机器码里插入任何越界检测。

### 1.1 地址计算公式与下标语法糖

因为元素连续存放，CPU 访问第 `i` 个元素只需要一条简单的线性公式：

$$\text{Address}(\texttt{arr[i]}) = \text{BaseAddress}(\texttt{arr}) + i \times \texttt{sizeof}(T)$$

这也直接解释了为什么 C 语言采用 **零基索引（Zero-Based Indexing）**：下标 `i` 本质上就是“跳过前面多少个元素”的偏移计数。事实上，C 语言标准把中括号运算符定义得极其纯粹——`arr[i]` 完全等价于指针算术解引用 `*(arr + i)`（甚至根据加法交换律，写成 `i[arr]` 都能通过编译，当然工程中严禁这种炫技写法）。

### 1.2 数组退化（Array-to-Pointer Decay）与三大例外

初学 C 语言与逆向工程时最容易混淆的概念，就是“数组到底是不是指针”？答案是：**数组不是指针，但在绝大多数表达式中会自动退化（Decay）为指向其首元素的指针 `T *`！**

请务必分清以下三种**不会发生退化**的例外场景：
1. **`sizeof(arr)`**：返回整个数组占用的总字节数（例如 `int32_t a[4]` 返回 `16`）；但一旦 `a` 作为参数传进函数 `void foo(int32_t a[4])`，形参 `a` 在编译期就被静默改写为 `int32_t *a`，函数内部 `sizeof(a)` 返回的是指针宽度（64 位平台恒为 **`8`**）！
2. **取地址运算 `&arr`**：`arr` 退化后的类型是 `int32_t *`（执行 `arr + 1` 前进 **4 字节**），而 `&arr` 的类型是指向整个数组的指针 `int32_t (*)[4]`（执行 `&arr + 1` 一次性跳过整块数组前进 **16 字节**！）。
3. **字符串字面量初始化字符数组**：`char name[] = "rexir";` 会把 6 个字节（含结尾 `'\0'`）拷贝到栈上数组，而不是把 `name` 变成指针。

在规划程序数据结构或逆向分析一段二进制时，你可以用下面的决策流快速判定一个 C 数组究竟落在了进程虚拟地址空间的哪一块区域：

```mermaid
flowchart TD
    A["分析一个 C 数组变量"] --> B{"声明作用域在函数外部 或带有 static 关键字"}
    B -- "是 全局或静态生命周期" --> C{"是否显式初始化为非零值"}
    C -- "是" --> D["存放在可执行文件 .data 段 汇编常用 RIP 相对寻址"]
    C -- "否 全零或未显式赋值" --> E["存放在 .bss 段 不占磁盘体积 运行时由加载器映射为零页"]
    B -- "否 位于函数内部局部作用域" --> F{"长度是否在编译期确定 且未使用堆分配 API"}
    F -- "是 如 int buf[8]" --> G["栈上静态数组 位于当前栈帧 rsp 偏移处 随函数返回自动释放"]
    F -- "否 调用 malloc 或 HeapAlloc" --> H["堆上动态数组 栈上只存 8 字节首地址指针 需手动释放"]
```

---

## 二、四类存储区的数组与“真二维数组 vs 指针数组”

### 2.1 四种常见数组分配方式对比

| 数组形态 | 所属内存区域 | 长度确定时机 | 分配 / 释放开销 | 典型限制与逆向特征 |
| :--- | :--- | :--- | :--- | :--- |
| **栈静态数组**（`int a[64]`） | 线程栈（Stack） | 编译期常量 | 极快（仅 `sub rsp, N`） | 受线程栈大小限制（Windows 默认 1 MB，Linux 默认 8 MB），超大数组会直接触发栈溢出（Stack Overflow）；汇编中表现为 `[rsp + disp]` 或 `[rbp - disp]` |
| **全局已初始化数组** | `.data` 数据段 | 编译期常量 | 零运行时开销 | 占据磁盘 PE/ELF 文件体积；x86-64 下通过 `[rip + offset]` 定位 |
| **全局零初始化数组** | `.bss` 段 | 编译期常量 | 零磁盘开销（按需缺页置零） | 在磁盘上仅占元信息长度，加载到内存后表现为固定静态地址 |
| **堆动态数组**（`malloc`/`HeapAlloc`） | 进程堆（Heap） | 运行时动态 | 中等（走堆分配器管理链） | 容量可高达数 GB；汇编中先见到分配函数调用，随后基址保存在寄存器或栈槽指针中 |

> 补充说明：C99 曾引入过**变长数组（VLA，如 `int arr[n];`）**，编译器通过动态调整 `rsp` 在栈上分配运行期大小。由于无法捕获分配失败且极易被攻击者传入超大 `n` 引发栈碰撞（Stack Clash），C11 已将其降级为可选特性，**Windows 下的 MSVC 编译器默认并不支持 C99 VLA**，工程中应始终使用堆分配代替。

### 2.2 内存拓扑巅峰对决：真二维数组 `int mat[2][4]` vs 指针数组 `int *jagged[2]`

很多初学者误以为二维数组 `int mat[2][4]` 在内存里是“先有一个指针数组，再分别指向两行”，这是一个极具误导性的错误认知！在 C 语言中，**真二维数组在物理内存里完全展平为一维连续内存（行主序 Row-Major Order）**，不存在任何行指针；而 **指针数组（`int *jagged[2]` 或堆上构造的 `int **`）** 才包含一层额外的指针跳转表：

```text
[模型 A：真二维数组 int32_t mat[2][4] —— 一整块 32 字节无缝连续内存]
地址递增 --->
+------+------+------+------+------+------+------+------+
| [0][0]| [0][1]| [0][2]| [0][3]| [1][0]| [1][1]| [1][2]| [1][3]|
|   1   |   2   |   3   |   4   |   5   |   6   |   7   |   8   |
+------+------+------+------+------+------+------+------+
+0x00   +0x04   +0x08   +0x0C   +0x10   +0x14   +0x18   +0x1C
|<-------- 第 0 行 (16B) ------->|<-------- 第 1 行 (16B) ------->|

访问 mat[r][c] 只需【1 次内存读取】：
    Address = Base + (r * 4 + c) * 4 = Base + r * 16 + c * 4

------------------------------------------------------------------------

[模型 B：指针数组 int32_t *jagged[2] —— 栈/表存指针，各行分散在堆的不同位置]
指针表 (16 字节, 2 个 8 字节指针):
+------------------+------------------+
| jagged[0] (8B)   | jagged[1] (8B)   |
+--------+---------+---------+--------+
         |                   |
         v (堆块 A)          v (堆块 B, 中间存在堆元数据头等间隙，并不连续!)
+----+----+----+----+       +----+----+----+----+
|  1 |  2 |  3 |  4 |       |  5 |  6 |  7 |  8 |
+----+----+----+----+       +----+----+----+----+

访问 jagged[r][c] 必须执行【2 次内存解引用】：
    第 1 次：row_ptr = *(uint64_t *)(jagged + r * 8)
    第 2 次：value   = *(int32_t  *)(row_ptr + c * 4)
```

> [!TIP]
> **逆向视角衔接（3 秒区分二维数组与 `T**` 指针表）**
> 在 IDA Pro 或 Ghidra 中面对双下标访问（传入 `base`, `row`, `col`）时，只需盯住内存解引用的次数：
> - 如果只见到一次 `mov eax, [rdi + rdx*4]`，之前全是针对 `row` 的纯算术缩放（例如 `shl rsi, 4; add rdi, rsi` 或 `imul rsi, 0x18`），那源码 **100% 是连续的真二维数组 `T[R][C]`**，而且乘数 `16 / sizeof(T) = 4` 直接暴露了列数 `C = 4`！
> - 如果连续出现两条访存指令——先用 `*8`（64 位指针宽度）读出中间地址 `mov rax, qword ptr [rdi + rsi*8]`，再以 `rax` 为基址做第二次读取 `mov eax, dword ptr [rax + rdx*4]`——那源码必然是 **指针数组 `T*[]` 或二级指针 `T**`**（例如游戏引擎中常见的“实体对象指针列表 `Entity* entities[]`”）。

---

## 三、数组访问在 x86-64 汇编层的三大经典指印

为什么逆向工程师扫一眼汇编就能判断“这里正在遍历数组”以及“每个元素占多少字节”？秘密全在 x86-64 强大的 **SIB 寻址（Scale-Index-Base Addressing）** 与编译器步长合成技巧里。

### 3.1 硬件原生 SIB 寻址：`[Base + Index * Scale + Disp]`

x86-64 指令编码中内置了一个专门的 **SIB 字节**，允许 CPU 在一条指令内完成“基址 + 下标 × 比例因子 + 常量位移”的地址计算。硬件规定 `Scale` 只能取 2 位编码对应的 4 个值：**`1`、`2`、`4`、`8`**，恰好完美覆盖所有 C 基本数据类型：

| C 数组元素类型 | `sizeof(T)` | 典型 x86-64 SIB 读取指令（`rdi=基址`, `rsi=下标`） | 逆向解码结论 |
| :--- | :---: | :--- | :--- |
| `uint8_t[]` / `char[]` | 1 字节 | `movzx eax, BYTE PTR [rdi + rsi*1]` | 1 字节无符号数组（有符号用 `movsx`） |
| `int16_t[]` / `uint16_t[]` | 2 字节 | `movsx eax, WORD PTR [rdi + rsi*2]` | 2 字节有符号整型用 `movsx`；无符号 `uint16_t` / `char16_t` 及 Windows 下 2 字节 UTF-16 `wchar_t` 用零扩展 `movzx`（注：Linux/macOS 下 `wchar_t` 为 4 字节 UTF-32） |
| `int32_t[]` / `uint32_t[]` | 4 字节 | `mov eax, DWORD PTR [rdi + rsi*4]` | 4 字节整型数组 |
| `float[]` | 4 字节 | `movss xmm0, DWORD PTR [rdi + rsi*4]` | 4 字节单精度浮点数组 |
| `int64_t[]` / `void*[]` | 8 字节 | `mov rax, QWORD PTR [rdi + rsi*8]` | 8 字节整型或 64 位指针数组 |
| `double[]` | 8 字节 | `movsd xmm0, QWORD PTR [rdi + rsi*8]` | 8 字节双精度浮点数组 |

### 3.2 非 `1/2/4/8` 步长的结构体数组：`lea` 移位加法与 `imul`

在真实工程（尤其是游戏引擎、图形渲染与操作系统内核对象表）中，绝大多数结构体数组的元素大小并不是 1、2、4、8 字节，例如 3D 坐标结构体 `struct Vec3 { float x, y, z; }` 占 **`12` 字节**，实体节点可能占 **`24`、`48` 或 `0x120` 字节**。

由于硬件 SIB 的 `Scale` 最大只到 `8`，编译器会施展极其经典的“乘法拆解术”：
- **12 字节结构体（`12 = 3 × 4`）**：先用一条低延迟的 `lea rax, [rsi + rsi*2]` 算出 `idx * 3`，再送入原生 SIB `[rdi + rax*4 + 0x8]` 完成 `arr + idx * 12 + 8`（访问第 `idx` 个 `Vec3` 的 `.z` 字段）！
- **24 字节结构体（`24 = 3 × 8`）**：同样是 `lea rax, [rsi + rsi*2]` 后接 `[rdi + rax*8 + offset]`！
- **任意非常规步长（如 `56` 或 `104` 字节）**：直接使用三操作数乘法 `imul rax, rsi, 0x68`，再读取 `[rdi + rax + offset]`。

### 3.3 循环遍历优化：索引累加 vs 指针递增（Strength Reduction）

编写 `for (size_t i = 0; i < n; i++) sum += arr[i];` 时：
- 在 `-O0` / `-O1` 级别，汇编通常保持清晰的下标循环：`mov edx, [rdi + rax*4]` → `add rax, 1` → `cmp rax, rsi` → `jb loop`。
- 在 `-O2` / `-O3` 高度优化级别，编译器常常启用 **强度削弱（Strength Reduction）**，彻底消灭下标寄存器 `i`：先算好结束哨兵地址 `end = arr + n * 4`，循环体内只做 `add eax, [rdi]` → `add rdi, 4` → `cmp rdi, end` → `jne loop`。如果元素大小是 `0x38` 字节的结构体数组，你就会在循环末尾看到标志性的 `add rbx, 0x38`——这个常数 **`0x38`** 直接告诉你整个结构体精确占 56 字节！

> [!TIP]
> **逆向视角衔接（用 Stride 反推结构体真实大小）**
> 当你在分析未知结构体数组却拿不准结构体末尾究竟有没有 Padding 时，最权威的证据**不是靠肉眼猜，而是去找遍历该数组的循环指令**！只要找到 `lea rax, [rsi + rsi*2]; ... [rdi + rax*4]`（步长 = 12）或 `add rbx, 0x20`（步长 = 32），你就拿到了编译器在编译期计算出的精确 `sizeof(Element)`，然后直接填进 ReClass / IDA Structures 即可无误差展开整张数组表。

---

## 四、动手实操验证：四区地址、退化实验、SIB 汇编与 Stack Canary

下面通过两个完整的本地 C 实验，在 GCC 13.3 + `objdump` 下逐条验证本课的全部底层原理。

### 实验 1：四类存储区、数组退化、二维数组 vs 指针数组与 SIB 反汇编

将以下代码保存为 `arrays_memory_lab.c`：

```c
/* 文件名：arrays_memory_lab.c（四类存储区、数组退化、二维 vs 锯齿数组与 SIB 汇编实验） */
#include <stdio.h>
#include <stdint.h>
#include <stdlib.h>
#include <stddef.h>

/* 全局数组：分别位于 .data（已初始化非零）与 .bss（未初始化全零） */
static int32_t g_init_arr[4] = {10, 20, 30, 40};
static int32_t g_zero_arr[4];

/* 12 字节结构体（大小非 1/2/4/8，用于观察编译器用 lea 合成步长 12） */
typedef struct {
    float x;    // +0x00
    float y;    // +0x04
    float z;    // +0x08
} Vec3;

/* 演示数组作为函数参数时发生 Array-to-Pointer Decay（退化为指针） */
__attribute__((noinline))
static void inspect_param_decay(int32_t arr[4]) {
    /* 尽管形参写作 int32_t arr[4]，编译器实际将其等价改写为 int32_t *arr */
    printf("  函数内部 sizeof(arr) = %zu 字节（已退化为指针，而非 16 字节！）\n",
           sizeof(arr));
    (void)arr;
}

/* 1. 原生 SIB 寻址（Scale = 4）：读取 int32_t 数组元素 */
__attribute__((noinline))
int32_t read_i32_elem(const int32_t *arr, size_t idx) {
    return arr[idx];
}

/* 2. 非原生 SIB 步长（Stride = 12）：读取 Vec3 结构体数组的 z 分量 */
__attribute__((noinline))
float read_vec3_z(const Vec3 *arr, size_t idx) {
    return arr[idx].z;
}

/* 3. 真二维数组（行主序连续内存）：单次内存访问 */
__attribute__((noinline))
int32_t read_mat2d(const int32_t (*mat)[4], size_t row, size_t col) {
    return mat[row][col];
}

/* 4. 指针数组 / 二级指针（Jagged Array）：两次内存解引用 */
__attribute__((noinline))
int32_t read_jagged(int32_t *const *rows, size_t row, size_t col) {
    return rows[row][col];
}

int main(void) {
    int32_t stack_arr[4] = {100, 200, 300, 400};
    int32_t *heap_arr = (int32_t *)malloc(4 * sizeof(int32_t));
    if (!heap_arr) {
        return 1;
    }
    for (int i = 0; i < 4; i++) {
        heap_arr[i] = (i + 1) * 1000;
    }

    printf("=== [1] 四类存储区的数组起始地址对比 ===\n");
    printf("  .data 全局数组 g_init_arr : %p\n", (void *)g_init_arr);
    printf("  .bss  全局数组 g_zero_arr : %p\n", (void *)g_zero_arr);
    printf("  Heap  动态数组 heap_arr   : %p\n", (void *)heap_arr);
    printf("  Stack 静态数组 stack_arr  : %p\n", (void *)stack_arr);

    printf("\n=== [2] 数组退化与 &arr 步长差异 ===\n");
    printf("  作用域内 sizeof(stack_arr)  = %zu 字节\n", sizeof(stack_arr));
    printf("  stack_arr     = %p, stack_arr + 1     = %p (步长 +%td 字节)\n",
           (void *)stack_arr, (void *)(stack_arr + 1),
           (uint8_t *)(stack_arr + 1) - (uint8_t *)stack_arr);
    printf("  &stack_arr    = %p, &stack_arr + 1    = %p (步长 +%td 字节)\n",
           (void *)&stack_arr, (void *)(&stack_arr + 1),
           (uint8_t *)(&stack_arr + 1) - (uint8_t *)&stack_arr);
    inspect_param_decay(stack_arr);

    printf("\n=== [3] 真二维数组（行主序连续）vs 指针数组（非连续） ===\n");
    int32_t mat[2][4] = {
        {1, 2, 3, 4},
        {5, 6, 7, 8}
    };
    printf("  真二维数组 mat[2][4] 总大小 = %zu 字节\n", sizeof(mat));
    printf("  &mat[0][3] = %p, &mat[1][0] = %p (相邻跨行差值 = +%td 字节)\n",
           (void *)&mat[0][3], (void *)&mat[1][0],
           (uint8_t *)&mat[1][0] - (uint8_t *)&mat[0][3]);

    int32_t *row0 = (int32_t *)malloc(4 * sizeof(int32_t));
    int32_t *row1 = (int32_t *)malloc(4 * sizeof(int32_t));
    if (!row0 || !row1) {
        free(row0);
        free(row1);
        free(heap_arr);
        return 1;
    }
    for (int i = 0; i < 4; i++) {
        row0[i] = i + 1;
        row1[i] = i + 5;
    }
    int32_t *jagged[2] = {row0, row1};
    printf("  指针数组 jagged[0][3] = %p, jagged[1][0] = %p (跨行差值 = %+td 字节，不连续！)\n",
           (void *)&jagged[0][3], (void *)&jagged[1][0],
           (uint8_t *)&jagged[1][0] - (uint8_t *)&jagged[0][3]);

    printf("\n=== [4] 辅助函数调用结果校验 ===\n");
    Vec3 pts[3] = {{1.0f, 2.0f, 3.5f}, {4.0f, 5.0f, 6.5f}, {7.0f, 8.0f, 9.5f}};
    printf("  read_i32_elem(stack_arr, 2) = %d\n", read_i32_elem(stack_arr, 2));
    printf("  read_vec3_z(pts, 2)         = %.1f\n", read_vec3_z(pts, 2));
    printf("  read_mat2d(mat, 1, 2)       = %d\n", read_mat2d(mat, 1, 2));
    printf("  read_jagged(jagged, 1, 2)   = %d\n", read_jagged(jagged, 1, 2));

    free(row0);
    free(row1);
    free(heap_arr);
    return 0;
}
```

编译运行并提取 4 个读取函数的反汇编（注：由于演示故意对数组形参调用 `sizeof`，附加 `-Wno-sizeof-array-argument` 抑制该预期告警）：

```bash
gcc -Wall -Wextra -O1 -Wno-sizeof-array-argument arrays_memory_lab.c -o arrays_memory_lab
./arrays_memory_lab
for fn in read_i32_elem read_vec3_z read_mat2d read_jagged; do
    echo "--- $fn ---"
    objdump -d -M intel arrays_memory_lab | awk "/<$fn>:/,/^$/"
done
```

本地实测输出（注：由于现代系统默认开启 **ASLR 地址空间布局随机化**，每次运行打印的绝对虚拟地址前缀会变化，但相对偏移与步长完全恒定）：

```text
=== [1] 四类存储区的数组起始地址对比 ===
  .data 全局数组 g_init_arr : 0x5fe5a9e8f010
  .bss  全局数组 g_zero_arr : 0x5fe5a9e8f030
  Heap  动态数组 heap_arr   : 0x5fe5e88082a0
  Stack 静态数组 stack_arr  : 0x7ffe7de1c2a0

=== [2] 数组退化与 &arr 步长差异 ===
  作用域内 sizeof(stack_arr)  = 16 字节
  stack_arr     = 0x7ffe7de1c2a0, stack_arr + 1     = 0x7ffe7de1c2a4 (步长 +4 字节)
  &stack_arr    = 0x7ffe7de1c2a0, &stack_arr + 1    = 0x7ffe7de1c2b0 (步长 +16 字节)
  函数内部 sizeof(arr) = 8 字节（已退化为指针，而非 16 字节！）

=== [3] 真二维数组（行主序连续）vs 指针数组（非连续） ===
  真二维数组 mat[2][4] 总大小 = 32 字节
  &mat[0][3] = 0x7ffe7de1c2cc, &mat[1][0] = 0x7ffe7de1c2d0 (相邻跨行差值 = +4 字节)
  指针数组 jagged[0][3] = 0x5fe5e88086dc, jagged[1][0] = 0x5fe5e88086f0 (跨行差值 = +20 字节，不连续！)

=== [4] 辅助函数调用结果校验 ===
  read_i32_elem(stack_arr, 2) = 300
  read_vec3_z(pts, 2)         = 9.5
  read_mat2d(mat, 1, 2)       = 7
  read_jagged(jagged, 1, 2)   = 7
```

四个核心函数的真实 x86-64 反汇编输出（`rdi` = 第 1 参数，`rsi` = 第 2 参数，`rdx` = 第 3 参数）：

```asm
--- read_i32_elem ---
00000000000011ed <read_i32_elem>:
    11ed: endbr64
    11f1: mov    eax,DWORD PTR [rdi+rsi*4]       ; 原生 SIB 寻址：Base(rdi) + idx(rsi) * 4
    11f4: ret

--- read_vec3_z ---
00000000000011f5 <read_vec3_z>:
    11f5: endbr64
    11f9: lea    rax,[rsi+rsi*2]                 ; 巧妙算术：rax = idx * 3（避免慢速乘法指令）
    11fd: movss  xmm0,DWORD PTR [rdi+rax*4+0x8]  ; 再乘 4 并加成员偏移 8 -> arr + idx*12 + 8 (.z)
    1203: ret

--- read_mat2d ---
0000000000001204 <read_mat2d>:
    1204: endbr64
    1208: shl    rsi,0x4                         ; 行偏移：row * 16（每行 4 个 int32 = 16 字节）
    120c: add    rdi,rsi                         ; 定位到第 row 行的起始地址
    120f: mov    eax,DWORD PTR [rdi+rdx*4]       ; 仅 1 次内存读取：*(base + row*16 + col*4)
    1212: ret

--- read_jagged ---
0000000000001213 <read_jagged>:
    1213: endbr64
    1217: mov    rax,QWORD PTR [rdi+rsi*8]       ; 第 1 次解引用：从指针表取出第 row 行首地址
    121b: mov    eax,DWORD PTR [rax+rdx*4]       ; 第 2 次解引用：读取该行的第 col 列元素
    121e: ret
```

请仔细端详 `read_vec3_z` 中的这两行黄金指令——`lea rax, [rsi+rsi*2]` 配 `movss xmm0, DWORD PTR [rdi+rax*4+0x8]`——以及 `read_mat2d` 与 `read_jagged` 之间“1 次访存 vs 2 次解引用”的天壤之别！掌握这四段汇编，你在阅读真实大型二进制的数组访问代码时就相当于开启了“透视镜”。

### 实验 2：安全栈数组边界校验与 Stack Canary 保护机制反汇编

将以下代码保存为 `canary_demo.c`，观察安全边界检查写法以及编译器在 `-fstack-protector-strong` 下为栈数组自动插入的防溢出哨兵（Stack Canary）：

```c
/* 文件名：canary_demo.c（演示栈数组显式边界校验、安全索引检查与 Stack Canary 汇编特征） */
#include <stdio.h>
#include <stdint.h>
#include <stddef.h>

__attribute__((noinline))
static int32_t sum_buffer(const int32_t *buf, size_t n) {
    int32_t total = 0;
    for (size_t i = 0; i < n; i++) {
        total += buf[i];
    }
    return total;
}

/* 将栈数组传入外部函数，迫使编译器在栈上真实分配 32 字节数组并自动插入 Stack Canary */
__attribute__((noinline))
int32_t safe_stack_copy_and_sum(const int32_t *input, size_t count) {
    int32_t local_buf[8] = {0};              // 位于栈帧的 32 字节静态数组
    size_t n = (count <= 8) ? count : 8;     // 显式上限截断，彻底阻断越界写入
    for (size_t i = 0; i < n; i++) {
        local_buf[i] = input[i];
    }
    return sum_buffer(local_buf, n);
}

/* 演示安全索引校验：必须同时防御负数下界与超长上界（或直接使用 size_t） */
__attribute__((noinline))
int32_t lookup_checked(const int32_t *arr, size_t len, int idx, int32_t *out_val) {
    if (idx < 0 || (size_t)idx >= len) {     // 若漏写 idx < 0，传入 -1 将越界读取 arr 之前的内存！
        return -1;
    }
    *out_val = arr[idx];
    return 0;
}

int main(void) {
    int32_t src[4] = {10, 20, 30, 40};
    printf("safe_stack_copy_and_sum = %d\n", safe_stack_copy_and_sum(src, 4));

    int32_t val = 0;
    printf("lookup idx=-1 -> ret=%d\n", lookup_checked(src, 4, -1, &val));
    int rc = lookup_checked(src, 4, 2, &val);
    printf("lookup idx=2  -> ret=%d, val=%d\n", rc, val);
    return 0;
}
```

编译运行并反汇编 `safe_stack_copy_and_sum`：

```bash
gcc -Wall -Wextra -O1 -fstack-protector-strong canary_demo.c -o canary_demo && ./canary_demo
objdump -d -M intel canary_demo | awk '/<safe_stack_copy_and_sum>:/,/^$/'
```

实测运行输出：

```text
safe_stack_copy_and_sum = 100
lookup idx=-1 -> ret=-1
lookup idx=2  -> ret=0, val=30
```

实测 Stack Canary 反汇编核心片段（附逐行解析）：

```asm
000000000000118f <safe_stack_copy_and_sum>:
    118f: endbr64
    1193: sub    rsp,0x38                        ; 开辟 56 字节栈帧（[rsp+0x00..0x1F] 放 32B 数组）
    1197: mov    rdx,rsi
    119a: mov    rax,QWORD PTR fs:0x28           ; 【防御序言】从线程局部存储 TLS 读取随机 Stack Canary
    11a3: mov    QWORD PTR [rsp+0x28],rax        ; 将 Canary 埋设在栈数组之后、返回地址之前的位置
    11a8: xor    eax,eax
    11aa: pxor   xmm0,xmm0                       ; 准备 16 字节全零向量
    11ae: movaps XMMWORD PTR [rsp],xmm0          ; 快速清零 local_buf[0..3]
    11b2: movaps XMMWORD PTR [rsp+0x10],xmm0     ; 快速清零 local_buf[4..7]
    11b7: mov    eax,0x8
    11bc: cmp    rsi,rax                         ; 边界截断比较：count <= 8 ?
    11bf: cmovbe rax,rsi                         ; 无分支取 min(count, 8)
    11c3: mov    rsi,rax
    11c6: test   rdx,rdx
    11c9: je     11df <safe_stack_copy_and_sum+0x50>
    11cb: mov    eax,0x0
    11d0: mov    edx,DWORD PTR [rdi+rax*4]       ; 循环体：SIB 读取 input[i]
    11d3: mov    DWORD PTR [rsp+rax*4],edx       ; 循环体：SIB 写入栈数组 local_buf[i]
    11d6: add    rax,0x1
    11da: cmp    rax,rsi
    11dd: jb     11d0 <safe_stack_copy_and_sum+0x41>
    11df: mov    rdi,rsp                         ; 传递栈数组首地址给 sum_buffer
    11e2: call   1169 <sum_buffer>
    11e7: mov    rdx,QWORD PTR [rsp+0x28]        ; 【防御尾声】取回栈中保存的 Canary 副本
    11ec: sub    rdx,QWORD PTR fs:0x28           ; 与 TLS 原始真值比对是否遭数组越界篡改
    11f5: jne    11fc <safe_stack_copy_and_sum+0x6d> ; 若不一致，立即跳转终止进程！
    11f7: add    rsp,0x38                        ; 校验通过，安全回收栈帧并返回
    11fb: ret
    11fc: call   1060 <__stack_chk_fail@plt>     ; 检测到栈缓冲区溢出，强制中止程序防止控制流劫持
```

在 **Windows 平台（MSVC 默认开启 `/GS` 编译选项）** 下，你会看到原理完全等价的防护模式：序言从全局随机变量 `__security_cookie` 读取 64 位 Cookie 并与当前 `rsp` 异或（`xor rax, rsp`）后写入栈数组末尾，返回前再调用 `__security_check_cookie` 校验。

---

## 五、防御性安全视角：数组越界（OOB）成因与系统级加固

正是因为 C 数组既不存储长度也不自动校验边界，**数组越界（Out-of-Bounds, OOB）** 在过去四十年里始终高居内存安全漏洞（CWE-119 / CWE-125 / CWE-787）榜首：

- **越界读（OOB Read）**：读取数组边界之外的相邻栈帧或堆内存，可能将敏感数据（如密钥、会话令牌、或用于绕过 ASLR 的模块基址指针）泄露给外部调用者（著名的 OpenSSL Heartbleed 即源于边界长度未校验的堆越界读）。
- **越界写（OOB Write / 缓冲区溢出）**：向超出数组容量的位置写入数据，会直接覆写紧邻其后的其他局部变量、堆分配器元数据、函数指针乃至栈上保存的返回地址。

> [!WARNING]
> **高危代码审计陷阱：三大经典数组边界漏洞与防御修复**
> 1. **有符号负索引绕过（Signed Index Bypass）**：如果只写 `if (idx < ARRAY_LEN)` 而 `idx` 是有符号 `int`，当外部输入 `-1` 或 `-100` 时，`-1 < 8` 竟然成立！随后 `arr[-1]` 会直接访问数组**之前**的内存。**修复**：索引统一使用无符号 `size_t`，若接口必为有符号整数，必须写 `if (idx < 0 || (size_t)idx >= ARRAY_LEN)`。
> 2. **动态数组分配时的整数乘法溢出（Integer Overflow in Allocation）**：编写 `malloc(count * sizeof(Vec3))` 时，若攻击者控制 `count` 使 `count * 12` 发生 32/64 位无符号回绕，结果可能变成一个很小的数导致申请到极小堆块，随后的写入立刻引发严重堆越界。**修复**：使用内置溢出检查的 `calloc(count, sizeof(Vec3))` 或在乘法前判断 `if (count > SIZE_MAX / sizeof(Vec3)) return NULL;`。
> 3. **把指针当作数组求元素个数**：写宏 `sizeof(arr) / sizeof(arr[0])` 时，绝对不能对函数形参或 `malloc` 返回的指针使用——因为退化后 `sizeof(ptr)` 永远是 `8`！**修复**：在 C 语言中始终将数组指针与元素数量成对传递 `void process(const int *arr, size_t count)`；在现代 C++ 中优先使用 `std::array`、`std::vector` 与 `std::span`，并在开发测试期开启 **AddressSanitizer（`-fsanitize=address`）** 自动捕获一切微小的越界读写。

在二进制与操作系统层面，现代防御纵深由多层机制共同构筑：**Stack Canary（`/GS`）** 检测栈数组线性溢出，**DEP / NX（数据执行保护）** 禁止把数据数组内存当作机器指令执行，**ASLR（地址空间布局随机化）** 打乱栈、堆与代码段基址，**CFG（Control Flow Guard，控制流防护）** 校验间接跳转目标合法性。逆向安全研究员只有先吃透 C 数组的底层内存布局，才能准确审计边界逻辑缺陷并评估这些缓解机制的覆盖范围。

---

## 课后动手小练习

### 练习 1：反汇编步长侦探——还原未知结构体大小与数组类型
你在分析某 64 位二进制程序时，看到下面一段仅 4 行的函数反汇编（System V AMD64 调用约定，`rdi` = 第 1 参数，`rsi` = 第 2 参数）：

```asm
get_item_tag:
    lea    rax, [rsi + rsi*4]          ; rax = rsi * 5
    movzx  eax, WORD PTR [rdi + rax*8 + 0x18]
    ret
```

请回答：
1. 参数 `rdi` 指向的结构体数组，每个元素的精确步长（`sizeof(Element)`）是多少字节？
2. 本函数读取的是该结构体中哪个偏移处、什么宽度、有符号还是无符号的字段？

<details>
<summary>点击查看参考答案与解析</summary>

1. **元素步长 = `40` 字节（`0x28` 字节）**：
   - 第一行 `lea rax, [rsi + rsi*4]` 计算出 `rax = idx * 5`；
   - 第二行 SIB 表达式 `[rdi + rax*8 + 0x18]` 再把 `rax` 乘以 `8`，合起来就是 `rdi + idx * (5 * 8) + 0x18 = rdi + idx * 40 + 0x18`！
   - 因此每个数组元素精确占据 **`40` 字节**。
2. **读取字段特征**：
   - 偏移量：**`+0x18`**（十进制 `24`）；
   - 宽度与符号性：`WORD PTR` 表示 **2 字节（16 位）**，`movzx`（Zero-Extend 零扩展）说明它是**无符号整型 `uint16_t`**（若是有符号 `int16_t`，编译器会生成符号扩展指令 `movsx`）。
   - 等价 C 函数原型：`uint16_t get_item_tag(const Unknown40ByteStruct *arr, size_t idx) { return arr[idx].tag; }`。

</details>

### 练习 2：三维连续数组的行主序偏移计算
假设在 C 语言中定义了一个真三维静态数组：`int32_t cube[3][4][5];`，已知其首地址 `cube` 位于虚拟地址 `0x7FFF00001000`。请手动计算：
1. 整个数组 `sizeof(cube)` 占多少字节？
2. 元素 `cube[2][1][3]` 的精确虚拟内存地址（十六进制）是多少？

<details>
<summary>点击查看参考答案与解析</summary>

1. **总大小**：
   - 元素总数 = `3 × 4 × 5 = 60` 个 `int32_t`；
   - 每个 `int32_t` 占 `4` 字节，因此 `sizeof(cube) = 60 × 4 = 240` 字节（`0xF0` 字节）。
2. **`cube[2][1][3]` 的行主序地址计算**：
   - 在三维行主序 `cube[D0][D1][D2]` 中，元素 `[i][j][k]` 之前的元素个数为：
     $$\text{Index} = i \times (4 \times 5) + j \times 5 + k = 2 \times 20 + 1 \times 5 + 3 = 40 + 5 + 3 = 48$$
   - 字节偏移 = `48 × 4 = 192` 字节 = **`0xC0`**；
   - 最终地址 = `0x7FFF00001000 + 0xC0` = **`0x7FFF000010C0`**。

</details>

### 练习 3：代码安全审计——找出并修复数组索引与退化缺陷
阅读下面这段存在**两处经典底层缺陷**的 C 函数代码，请指出这两处漏洞的成因，并给出彻底修复后的安全版本：

```c
#include <stdint.h>
#include <stddef.h>

int32_t read_score_buggy(int32_t scores[16], int index) {
    size_t count = sizeof(scores) / sizeof(scores[0]);
    if (index < (int)count) {
        return scores[index];
    }
    return -1;
}
```

<details>
<summary>点击查看参考答案与解析</summary>

1. **缺陷一：数组形参退化导致 `count` 计算彻底错误**：
   - 函数参数 `int32_t scores[16]` 在编译期退化为 `int32_t *scores`。在 64 位平台上 `sizeof(scores)` 等于 `8`，`sizeof(scores[0])` 等于 `4`，因此 `count` 永远被算成 `8 / 4 = 2`（而非调用方期望的 `16`）！
2. **缺陷二：有符号负索引越界读（Signed Index OOB Read）**：
   - 条件 `if (index < (int)count)` 没有校验下界 `index >= 0`。如果外部传入 `index = -5`，`-5 < 2` 为真，函数会直接执行 `scores[-5]` 越界读取调用方栈帧或堆块之前的非法内存！

3. **安全修复版本**（显式传入长度参数、判空、并采用无符号 `size_t` 下标）：

```c
#include <stdint.h>
#include <stddef.h>
#include <stdbool.h>

bool read_score_safe(const int32_t *scores, size_t count, size_t index, int32_t *out_score) {
    if (scores == NULL || out_score == NULL || index >= count) {
        return false; // 指针无效或下标越界，安全拒绝
    }
    *out_score = scores[index];
    return true;
}
```

（若因历史 API 限制 `index` 必须保持 `int` 类型，则校验条件必须改为 `if (index < 0 || (size_t)index >= count) return false;`。）

</details>

<!-- NEXT_STEP_NAV_START -->
---

> ⬅️ 上一课：[底层 C 数据类型（中）：结构体内存布局与浮点数的二进制及汇编本质](./09-low-level-c-data-types-structs-floats-and-doubles.md) ｜ 📖 [本课目录](./README.md) ｜ ➡️ 下一课：[C 语言整数类型的底层表示与汇编映射](./11-integer-data-types-in-c-low-level-programming.md)
