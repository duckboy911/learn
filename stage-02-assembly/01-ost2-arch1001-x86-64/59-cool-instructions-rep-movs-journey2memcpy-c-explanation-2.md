# 第 59 课：炫酷指令 `REP MOVS` 深度收束——`Journey2memcpy.c` 进阶解析（下）（Cool Instructions: REP MOVS: Journey2memcpy.c Explanation 2 - Architecture 1001: x86-64 Assembly）

> 📍 **当前位置**：[首页](../../README.md) › [🧭 通关向导](../../LEARNING-PATH.md) › [阶段 2](../README.md) › [2.1 x86-64 汇编主课（OST2 Arch1001）](./README.md) › 第 59 / 69 课

> | 项目 | 内容 |
> | :--- | :--- |
> | **所属阶段** | [阶段 2：汇编入门（x86-64 主线 & ARM 选修）](../README.md) |
> | **所属课程** | [2.1 x86-64 汇编主课 — OST2 Architecture 1001](./README.md)（第 59 / 69 课） |
> | **原视频 / 课程直达** | [YouTube 第 59 课原视频](https://www.youtube.com/watch?v=I3Xjb0L-SHA&list=PLUFkSN0XLZ-m9B0DhHjkXd8foIMuZO1Gd&index=59) ｜ [OST2 官网免费课程页（无广告+测验）](https://ost2.fyi/Arch1001) |
> | **时长 / 章节范围** | `8:02`（Cool Instructions 炫酷 CISC 指令模块：`REP MOVS` 与 `Journey2memcpy.c` 源码/路径剖析下半场） |
> | **前置知识** | 第 19–21 课（结构体与对齐）、第 27 课（Windows x64 与 System V AMD64 调用约定）、第 52–58 课（`REP STOS`、`REP MOVS` 与 `Journey2memcpy.c` Intro 及 Explanation 1） |
> | **资料溯源与严谨度标注** | 基于本集原视频元数据与对应核心逆向技术原理编写，原样本逐帧细节与偏移请对照原视频；本文等价教学实验源码、Intel/AT&T 双语法反汇编、双平台 ABI 对比及 GDB 寄存器/内存单步快照均在 Linux x86-64（GCC 13.3 + GNU objdump 2.42 + GDB 15）环境下实测采集，对照 Intel SDM Volume 2 与 Microsoft x64 / System V AMD64 ABI 官方规范。 |

## 本节学习目标

完成本课学习与实操复现后，你应当能够独立做到以下 5 点：

1. **贯通 `memcpy` 多路径分发全貌**：理解为什么编译器和运行库（MSVC CRT / glibc）不会用单一指令包打天下，而是按拷贝尺寸、内存对齐与 CPU 特性（SSE/AVX、ERMSB）在“首尾重叠拷贝、SIMD 向量展开、硬件加速 `rep movsb`、反向保护拷贝”之间动态切道。
2. **吃透结构体紧缩（`#pragma pack(1)`）与余数尾块处理技巧**：能够看懂反汇编中“16 字节 `XMM` + 偏移 `0xf` 重叠写 4 字节”这一经典无分支技巧，并理解为什么调整结构体大小能触发不同汇编路径。
3. **精准追踪方向标志 `DF`（`STD`/`CLD`）与内存重叠拷贝机制**：能够用无符号减法 `(dst - src) < count` 一条比较指令判断危险重叠区间，并手绘执行 `std` + `rep movsb` + `cld` 前后 `RSI`、`RDI`、`RCX`、`RFLAGS` 与字节内存的精确演化。
4. **看穿 Windows x64 与 Linux System V 下 `REP MOVS` 的 ABI 鸿沟**：准确解释为何同样一段 `rep movsb`，在 Linux 下只需 5 条指令零压栈，而在 Windows x64 下却必须先 `push rdi; push rsi` 并倒腾 `RCX/RDX/R8`。
5. **避开调试器单步 `REP` 指令与忘记 `CLD` 的致命陷阱**：理解 x86 硬件下 `REP MOVS` 单步中断（每次 `si` 仅走 1 次迭代、`RIP` 原地不动）的本质，并在真实逆向与漏洞分析中迅速识别内联内存拷贝与潜在缓冲区溢出点。

## 核心英文术语对照表

| 英文术语 | 中文含义 | 本课核心理解 |
| :--- | :--- | :--- |
| **`REP MOVS` (`MOVSB/W/D/Q`)** | 重复串传送指令家族 | 配合 `REP` 前缀循环将 `[RSI]` 处数据搬运到 `[RDI]`，循环次数由 `RCX` 指定，单步步长分别为 1/2/4/8 字节 |
| **Direction Flag (`DF`)** | 方向标志位（`RFLAGS` 第 10 位） | 控制串指令指针增减方向：`DF=0`（`CLD`）使 `RSI/RDI` 递增（正向拷贝）；`DF=1`（`STD`）使其递减（反向拷贝） |
| **ERMSB (Enhanced `REP MOVSB`)** | 增强型 `REP MOVSB` 硬件优化 | Intel 自 Ivy Bridge 起引入的微架构特性，大块拷贝时 CPU 内部自动以缓存行粒度并行搬运，打破“逐字节很慢”的旧认知 |
| **FSRM (Fast Short `REP MOVSB`)** | 快速短串 `REP MOVSB` | Intel 自 Ice Lake 起进一步优化 1–128 字节短拷贝的硬件机制，降低 `rep movsb` 启动微码开销 |
| **Overlapping Buffers** | 内存重叠缓冲区 | 源区间 `[src, src+n)` 与目的区间 `[dst, dst+n)` 存在交集；当 `src < dst < src+n` 时正向拷贝会踩坏未读源数据 |
| **Overlapping Head/Tail Copy** | 首尾重叠拷贝（无分支尾块技巧） | 面对 19 字节等非对齐尺寸，先拷前 16 字节再从偏移 `15` 拷 4 字节，故意重写重叠字节以彻底消除条件分支 |
| **`#pragma pack(1)`** | 1 字节结构体紧缩对齐指令 | 强制编译器取消结构体成员间的对齐填充字节（Padding），常用来精准制造任意奇偶字节数以探测 `memcpy` 各分支 |
| **Struct Padding** | 结构体内存填充 | 编译器为满足自然对齐而在结构体字段之间或尾部插入的隐藏空洞字节，会导致 `sizeof(struct)` 大于各字段之和 |
| **SIMD (`XMM` / `YMM`)** | 单指令多数据向量寄存器 | 128 位 `XMM`（SSE）与 256 位 `YMM`（AVX）寄存器，常用于中等尺寸（16–256 字节）或非 ERMSB 路径的高速批搬运 |
| **ABI Direction Flag Invariant** | ABI 方向标志契约 | Windows x64 与 System V AMD64 均硬性规定：函数调用与返回时必须保证 `DF=0`；使用 `std` 后必以 `cld` 善后 |
| **Interruptible String Instruction** | 可中断串指令 | x86 硬件允许在 `REP` 的任意一次迭代后响应外部中断或单步陷阱（`TF=1`），故调试器按 `si` 每次仅前进一步 |
| **Inline Expansion / Intrinsic** | 内联展开 / 编译器内建函数 | 当拷贝长度在编译期已知时，编译器直接把 `memcpy` 或结构体赋值翻译为内联 `movups` 或 `rep movsd/movsb`，省略 `call` |

---

## 一、承上启下：为什么 `Journey2memcpy.c` 要拆成上下两集讲？

在上一课（第 58 课 `Journey2memcpy.c Explanation 1`）中，我们顺着 C 语言的结构体拷贝与 `memcpy()` 调用一头扎进了真实的底层实现，第一次见识到看似只有一行代码的“内存拷贝”，在反汇编世界里竟然像一座布满岔路的立交桥。

而在本课（第 59 课 `Journey2memcpy.c Explanation 2`）中，我们要把这座立交桥的**后半程关键拼图全部合拢**。很多初学者学完第 57–58 课后会留下四个挥之不去的疑问：

1. **为什么课程实验要特意用 `#pragma pack(1)` 或反复改拷贝长度（比如 19 字节、32 字节、256 字节、4096 字节）？**
2. **如果拷贝长度不是 8 字节或 16 字节的整数倍，剩下的“零头字节（Tail/Remainder）”在汇编里到底是怎么处理才既不越界又不用写丑陋循环的？**
3. **既然 `REP MOVS` 这么好用，如果源地址和目的地址发生了重叠（Overlap），正向搬运把原数据覆盖了怎么办？`RFLAGS` 的 `DF` 位到底怎么参与拯救？**
4. **同样执行 `rep movsb`，为什么 Windows x64（MSVC）下的汇编前面总是多出好几条 `push rdi`/`push rsi` 和寄存器倒腾，而 Linux（GCC）下却干净得像教科书？**

为了把全局脉络先装进脑海，我们先用一张流程图俯瞰现代 x86-64 运行库（如 MSVC `VCRUNTIME` 与 Linux `glibc`）内部完整的 `memcpy` / `memmove` 分发决策树：

```mermaid
flowchart TD
    Start["进入 memcpy 或 memmove(dst, src, n)"] --> SaveRet["保存原始 dst 到 RAX 作为返回值"]
    SaveRet --> SizeCheck{"判断拷贝长度 n"}

    SizeCheck -->|"n == 0 或 dst == src"| RetNow["直接返回 RAX"]
    SizeCheck -->|"小块: 1 到 32 字节"| SmallPath["首尾重叠读写 Overlapping Load-Store"]
    SizeCheck -->|"中等块: 32 到 256 字节"| MidPath["展开的 XMM 或 YMM 向量搬运"]
    SizeCheck -->|"大块: 大于阈值"| OverlapCheck{"检查危险重叠: (dst - src) < n ?"}

    OverlapCheck -->|"否 (无冲突或 dst < src)"| FwdChoice{"CPU 支持 ERMSB 且尺寸达标?"}
    FwdChoice -->|"是"| FwdRep["CLD(DF=0) + 硬件加速 REP MOVSB"]
    FwdChoice -->|"否"| FwdSimd["对齐后的 SSE/AVX 循环 + 尾部重叠收尾"]

    OverlapCheck -->|"是 (src < dst < src + n)"| RevPath["指向末尾字节: STD(DF=1) 反向 REP MOVSB 或反向 SIMD"]
    RevPath --> RestoreDF["必须执行 CLD 恢复 DF=0"]

    SmallPath --> Done["恢复非易失寄存器 (Win64 须恢复 RDI/RSI) 并 RET"]
    MidPath --> Done
    FwdRep --> Done
    FwdSimd --> Done
    RestoreDF --> Done
```

看清这张全景图之后，你就会瞬间明白 OST2 课程把这组实验命名为 **`Journey2memcpy.c`（深入 `memcpy` 腹地之旅）** 的良苦用心：你不仅是在学 `REP MOVS` 这一条指令，更是在学习**编译器与运行时库如何权衡代码体积、分支预测惩罚、微架构硬件加速（ERMSB/SIMD）以及内存安全**！

---

## 二、`REP MOVS` 家族的精确硬件语义：寄存器、步长与标志位

在拆解具体代码路径之前，我们先用逆向工程师的显微镜，把 `REP MOVS` 家族的四兄弟及其对 CPU 状态的精确影响钉死在脑子里。

### 1. 四种粒度与机器码对照（Intel 语法 vs AT&T 语法）

| Intel 语法（简写） | `objdump -M intel` 完整输出 | AT&T 语法（`objdump` 默认） | 机器码字节 | 单次步长 | 每次迭代 `RSI` / `RDI` 变化 |
| :--- | :--- | :--- | :--- | :---: | :--- |
| `rep movsb` | `rep movs BYTE PTR es:[rdi], BYTE PTR ds:[rsi]` | `rep movsb %ds:(%rsi), %es:(%rdi)` | `F3 A4` | 1 字节 | `±1`（`DF=0` 加，`DF=1` 减） |
| `rep movsw` | `rep movs WORD PTR es:[rdi], WORD PTR ds:[rsi]` | `rep movsw %ds:(%rsi), %es:(%rdi)` | `66 F3 A5` | 2 字节 | `±2` |
| `rep movsd` | `rep movs DWORD PTR es:[rdi], DWORD PTR ds:[rsi]` | `rep movsl %ds:(%rsi), %es:(%rdi)` | `F3 A5` | 4 字节 | `±4` |
| `rep movsq` | `rep movs QWORD PTR es:[rdi], QWORD PTR ds:[rsi]` | `rep movsq %ds:(%rsi), %es:(%rdi)` | `F3 48 A5` | 8 字节 | `±8` |

> [!TIP]
> **逆向视角衔接（一眼辨认 `F3 A4` / `F3 A5` 与 AT&T 的 `movsl` 陷阱）**
> 1. 在十六进制反汇编窗口或 shellcode 分析中，**`F3 A4`** 就是 `rep movsb`，**`F3 A5`** 就是 `rep movsd`，**`F3 48 A5`** 就是 `rep movsq`。仅需 2–3 字节机器码就能实现整段内存拷贝，因此它不仅是 `-Os` 体积优化的宠儿，也是恶意软件 Shellcode 和内联解壳器里极高频的指纹！
> 2. 特别注意 AT&T 语法把 32 位 `movsd` 写作 **`movsl`**（`l` = long 32-bit），千万别把它和 SSE 标量双精度浮点指令 `movsd xmm0, xmm1`（机器码 `F2 0F 10 ...`）搞混！在 Intel 语法里，`rep movsd` 带 `rep` 前缀且无显式操作数（或带 `DWORD PTR es:[rdi], DWORD PTR ds:[rsi]`），而浮点的 `movsd` 必带 `xmm` 寄存器操作数。

### 2. 精确硬件状态模型：哪些寄存器和标志位会变？

在 64 位长模式（64-bit Mode）下，执行一次完整的 `rep movs{b|w|d|q}`（设单次元素字节数为 `STEP ∈ {1, 2, 4, 8}`）等价于以下硬件循环：

```text
while (RCX != 0) {
    *(uint<STEP*8>_t *)RDI = *(const uint<STEP*8>_t *)RSI;   // 内存到内存直接搬运！
    if (RFLAGS.DF == 0) {                                    // CLD 状态：低地址 -> 高地址
        RSI = RSI + STEP;
        RDI = RDI + STEP;
    } else {                                                 // STD 状态：高地址 -> 低地址
        RSI = RSI - STEP;
        RDI = RDI - STEP;
    }
    RCX = RCX - 1;                                           // 注意：每次搬 1 个元素，非总字节数！
}
```

请务必记住关于**寄存器宽度与标志位**的 3 条铁律：

1. **64 位模式下强制使用完整的 `RCX` / `RSI` / `RDI`**：在常见汇编里你常会看到 `mov ecx, 0x40` 后面紧跟 `rep movsd`。之所以只写 32 位 `ECX` 就安全，是因为 x86-64 架构规定**向 32 位通用寄存器写入会自动清零其高 32 位**，所以 `mov ecx, 0x40` 瞬间就让完整的 64 位 `RCX = 0x0000000000000040`！切记不要用 `mov cx, 0x40`（16 位写入不会清零 `RCX` 高 48 位，会导致灾难性越界拷贝！）。
2. **`REP MOVS` 本身完全不修改算术状态标志位**：它**只读取 `DF`**，绝对不会修改 **`ZF`、`SF`、`CF`、`OF`、`PF`、`AF`** 中的任何一位！即使 `RCX` 递减到了 `0`，`ZF` 也不会因此变 `1`！真正改写 `ZF/CF/SF/OF` 的是它前面的长度判断 `cmp`/`test` 或重叠判断 `sub`/`cmp`。
3. **执行完毕后的指针残留值**：拷贝结束时 `RCX` 恒为 `0`，而 `RSI` 与 `RDI` 已经**越过了最后一个被拷贝元素的边界**（正向拷贝后指向 `src + total_bytes` 和 `dst + total_bytes`；反向拷贝后指向 `src - STEP` 和 `dst - STEP`）。这也是为什么遵循 C 标准的 `memcpy`/`memmove` **必须在进入 `rep movs` 之前先把原始 `dst` 备份到 `RAX`**，否则拷贝完 `RDI` 已经跑偏，没法返回首地址了！

---

## 三、本地完整实验：一网打尽紧缩结构体、编译优化策略、双平台 ABI 与重叠拷贝

为了让你不用靠“脑补”理解 `Journey2memcpy.c` 下半程的每一个细节，我们编写了一套完全可复现的 C 实验程序 `journey2memcpy_lab.c`，一次性验证 4 大核心主题：
- **实验 1（`#pragma pack(1)` 精确控字节）**：19 字节奇异结构体（`copy_19_bytes`）与 256 字节大结构体（`copy_256_bytes`），对比 `-O2`（性能优先）与 `-Os`（体积优先）下编译器如何在 `XMM` 与 `REP MOVSD` 之间做抉择；
- **实验 2（双平台 ABI 同台对照）**：借助 GCC 的 `sysv_abi` 与 `ms_abi` 属性，在同一台 Linux 机器上真实编译出 Linux 与 Windows x64 两套 `REP MOVSB` 汇编；
- **实验 3（内存重叠破坏 vs `STD`/`CLD` 反向拯救）**：直观复现正向重叠拷贝把 `"ABCDEFGH"` 踩成 `"ABABABAB"` 的惨案，并用无符号减法技巧 + `STD` 反向 `REP MOVSB` 修复为 `"ABABCDEF"`。

### 1. 完整可复现实验源码（`journey2memcpy_lab.c`）

```c
#include <stdint.h>
#include <stdio.h>
#include <string.h>

/* =====================================================================
 * 实验 1：使用 #pragma pack(1) 取消对齐填充，精确控制结构体字节数
 * 1) PackedPacket19 恰好 19 字节（8+4+7），逼出“非 8/16 倍数”余数处理技巧
 * 2) PackedBlock256 恰好 256 字节，用来观察 -O2 (XMM展开) vs -Os (REP MOVSD)
 * ===================================================================== */
#pragma pack(push, 1)
typedef struct {
    uint64_t magic;        /* 偏移 0x00..0x07：8 字节 */
    uint32_t version;      /* 偏移 0x08..0x0b：4 字节 */
    uint8_t  tag[7];       /* 偏移 0x0c..0x12：7 字节 -> 总计 19 字节 (0x13) */
} PackedPacket19;

typedef struct {
    uint64_t header[4];    /* 32 字节 */
    uint8_t  payload[224]; /* 224 字节 -> 总计 256 字节 (0x100) */
} PackedBlock256;
#pragma pack(pop)

/* 禁止内联，方便用 objdump 独立观察每个函数的真实汇编 */
__attribute__((noinline))
void copy_19_bytes(PackedPacket19 *dst, const PackedPacket19 *src) {
    *dst = *src;           /* C 结构体整体赋值：编译器会自动展开为最优拷贝指令 */
}

__attribute__((noinline))
void copy_256_bytes(PackedBlock256 *dst, const PackedBlock256 *src) {
    *dst = *src;
}

/* =====================================================================
 * 实验 2：手写等价 REP MOVSB，同台对比 System V AMD64 与 Microsoft x64 ABI
 * ===================================================================== */
__attribute__((noinline, sysv_abi))
void *my_rep_memcpy_sysv(void *dst, const void *src, size_t n) {
    void *ret = dst;       /* 先备份原始 dst，因为 rep movsb 会推进 RDI */
    __asm__ volatile (
        "cld\n\t"          /* 确保方向标志 DF=0（正向递增） */
        "rep movsb"        /* 搬运 RCX 字节：[RSI] -> [RDI] */
        : "+D"(dst), "+S"(src), "+c"(n)
        :
        : "memory"
    );
    return ret;            /* 返回原始 dst (存入 RAX) */
}

__attribute__((noinline, ms_abi))
void *my_rep_memcpy_ms(void *dst, const void *src, size_t n) {
    void *ret = dst;
    __asm__ volatile (
        "cld\n\t"
        "rep movsb"
        : "+D"(dst), "+S"(src), "+c"(n)
        :
        : "memory"
    );
    return ret;
}

/* =====================================================================
 * 实验 3：带重叠方向检测的安全 memmove（无符号回绕技巧 + STD/CLD）
 * ===================================================================== */
__attribute__((noinline))
void *my_rep_memmove(void *dst, const void *src, size_t n) {
    void *ret = dst;
    uintptr_t d = (uintptr_t)dst;
    uintptr_t s = (uintptr_t)src;
    if (d == s || n == 0) {
        return ret;
    }

    /* 关键技巧：无符号减法 (d - s) < n
     * - 若 d > s 且重叠，d - s 落在 [1, n-1]，条件为真 -> 必须反向拷贝！
     * - 若 d < s，无符号减法下溢成极大正数 (>= n)，条件为假 -> 可安全正向拷贝！ */
    if (d - s < n) {
        uint8_t *d_end = (uint8_t *)dst + n - 1; /* 指向目的区最后一个字节 */
        uint8_t *s_end = (uint8_t *)src + n - 1; /* 指向源区最后一个字节 */
        __asm__ volatile (
            "std\n\t"      /* DF = 1：切换为高地址 -> 低地址递减模式 */
            "rep movsb\n\t"
            "cld"          /* 铁律：立刻恢复 DF = 0，遵守 ABI 契约！ */
            : "+D"(d_end), "+S"(s_end), "+c"(n)
            :
            : "memory"
        );
    } else {
        __asm__ volatile (
            "cld\n\t"
            "rep movsb"
            : "+D"(dst), "+S"(src), "+c"(n)
            :
            : "memory"
        );
    }
    return ret;
}

int main(void) {
    PackedPacket19 p_src = { 0x1122334455667788ULL, 0xAABBCCDDu, {'O','S','T','2','_','5','9'} };
    PackedPacket19 p_dst = { 0 };
    copy_19_bytes(&p_dst, &p_src);

    PackedBlock256 b_src;
    PackedBlock256 b_dst;
    memset(&b_src, 0x5A, sizeof(b_src));
    memset(&b_dst, 0x00, sizeof(b_dst));
    copy_256_bytes(&b_dst, &b_src);

    char buf1[32] = "ABCDEFGH12345678";
    char out_sysv[32] = {0};
    char out_ms[32] = {0};
    my_rep_memcpy_sysv(out_sysv, buf1, 16);
    my_rep_memcpy_ms(out_ms, buf1, 16);

    /* 将 "ABCDEFGH" 前 6 字节 ("ABCDEF") 向右平移 2 字节到索引 2..7 */
    char overlap_bad[16]  = "ABCDEFGH";
    char overlap_good[16] = "ABCDEFGH";
    my_rep_memcpy_sysv(overlap_bad + 2, overlap_bad, 6);   /* 故意正向重叠踩坏数据 */
    my_rep_memmove(overlap_good + 2, overlap_good, 6);     /* 反向安全拷贝 */

    printf("sizeof(PackedPacket19) = %zu, tag = %.7s\n", sizeof(PackedPacket19), p_dst.tag);
    printf("sizeof(PackedBlock256) = %zu, b_dst.payload[223] = 0x%02X\n", sizeof(PackedBlock256), b_dst.payload[223]);
    printf("sysv = %s | ms = %s\n", out_sysv, out_ms);
    printf("overlap forward (BROKEN): %s\n", overlap_bad);
    printf("overlap reverse (SAFE)  : %s\n", overlap_good);
    return 0;
}
```

### 2. 编译与实测运行输出

在 Linux x86-64 终端中分别用 `-O2`（速度优先）和 `-Os`（代码体积优先）编译并运行：

```bash
gcc -O2 -fno-omit-frame-pointer -g journey2memcpy_lab.c -o j2m_O2
gcc -Os -fno-omit-frame-pointer -g journey2memcpy_lab.c -o j2m_Os
./j2m_O2
```

实际终端输出：

```text
sizeof(PackedPacket19) = 19, tag = OST2_59
sizeof(PackedBlock256) = 256, b_dst.payload[223] = 0x5A
sysv = ABCDEFGH12345678 | ms = ABCDEFGH12345678
overlap forward (BROKEN): ABABABAB
overlap reverse (SAFE)  : ABABCDEF
```

先盯着最后两行惊叹一下：把 `"ABCDEFGH"` 前 6 字节向右搬 2 格，正向 `rep movsb` 居然把原字符串彻底毁成了 **`ABABABAB`**，而反向 `rep movsb` 则丝滑输出了 **`ABABCDEF`**！接下来我们逐一拆开这 4 段反汇编，把每一个字节背后的底层智慧全部挖透。

---

## 四、核心拆解（一）：非对齐尾块的首尾重叠技巧与 `-O2` vs `-Os` 策略博弈

### 1. 19 字节紧缩结构体：为什么编译器“故意多覆盖 1 个字节”？

对 `j2m_O2` 执行 `objdump -d -M intel` 查看 `copy_19_bytes`：

```asm
00000000000013c0 <copy_19_bytes>:
    13c0: f3 0f 1e fa    endbr64                             ; Intel CET 间接跳转着陆点保护
    13c4: f3 0f 6f 06    movdqu xmm0, XMMWORD PTR [rsi]      ; 1) 非对齐读取 src[0..15] 共 16 字节入 xmm0
    13c8: 0f 11 07       movups XMMWORD PTR [rdi], xmm0      ; 2) 非对齐写入 dst[0..15] 共 16 字节
    13cb: 8b 46 0f       mov    eax, DWORD PTR [rsi+0xf]     ; 3) 读取 src[15..18] 共 4 字节入 eax（自动清零 RAX 高32位）
    13ce: 89 47 0f       mov    DWORD PTR [rdi+0xf], eax     ; 4) 写入 dst[15..18]（故意重写字节 15，同时补齐 16,17,18！）
    13d1: c3             ret                                 ; 零分支、零循环、4 条搬运指令搞定 19 字节！
```

（若切换为 AT&T 语法 `objdump -d`，这两对指令写作 `movdqu (%rsi),%xmm0`、`movups %xmm0,(%rdi)`、`mov 0xf(%rsi),%eax`、`mov %eax,0xf(%rdi)`——注意源和目的位置正好相反，偏移量 `0xf` 写在括号外侧！）

如果不懂这个套路，你在 IDA/Ghidra 反汇编里看到 `[rsi]`（16 字节）紧接着 `[rsi+0xf]`（4 字节），第一反应肯定会困惑：“`0 + 16 = 0x10`，为什么下一条不是 `[rsi+0x10]` 而是退回一格从 `0xf` 开始读 4 字节？是不是编译器出 Bug 了？”

绝对不是 Bug！这是现代 `memcpy` 实现中最精妙的**首尾重叠拷贝（Overlapping Head/Tail Copy）**。看看下面的内存覆盖图解你就豁然开朗：

```text
结构体 PackedPacket19 共 19 字节（下标 0x00 ~ 0x12）：
下标:   00 01 02 03 04 05 06 07 08 09 0a 0b 0c 0d 0e 0f 10 11 12
        |<------------ 第 1 次拷贝: 16 字节 [0x00..0x0f] ---------->|
                                                     |<-- 第 2 次: 4 字节 [0x0f..0x12] -->|
                                                     ^^
                                               字节 0x0f 被重写一次（幂等、无害！）
```

- **笨办法（逐级折半）**：先拷 16 字节（剩 3 字节）→ 再拷 2 字节（`mov ax`）→ 再拷 1 字节（`mov al`），需要 6 条访存指令；
- **天才办法（首尾重叠）**：只要总长度 `n ∈ [17, 31]`，就先从头部拷 16 字节 `[0 .. 15]`，再从末尾倒推 4/8/16 字节拷 `[n-4 .. n-1]` 或 `[n-16 .. n-1]`！对于 `n = 19`：
  - `19 - 4 = 15 = 0xf`，所以 `[0xf .. 0x12]` 恰好贴齐末尾第 18 字节，**绝不越界读到第 19 字节之后（避免跨页 `#PF` 段错误！）**；
  - 第 `0x0f` 字节虽然被写了两遍，但两次写入的值完全相同（因为不重叠或已在读取前稳定），换来的是**省掉 2 条指令且全程 0 分支**！

> [!TIP]
> **逆向视角衔接（从重叠偏移秒算神秘结构体的精确大小！）**
> 当你在分析没有调试符号（Stripped）的二进制样本时，看到如下相邻的拷贝指令组合：
> ```asm
> movdqu xmm0, XMMWORD PTR [rsi]        ; 16 字节
> movups XMMWORD PTR [rdi], xmm0
> mov    eax, DWORD PTR [rsi+0xf]       ; 偏移 0xf + 4 字节 = 0x13 (19 字节)
> mov    DWORD PTR [rdi+0xf], eax
> ```
> 你可以直接用公式 **`最大偏移量 + 最后一条指令的访存宽度`** 秒算出源结构体的真实字节数：`0x0f + 4 = 0x13 = 19 字节`！在逆向还原网络协议包头（往往带 `#pragma pack(1)`）或文件格式结构体时，这一招极其精准。

### 2. 256 字节大结构体：`-O2` 暴力展开 vs `-Os` 极简 `REP MOVSD`

现在对比 `copy_256_bytes` 在 `-O2`（速度优先）和 `-Os`（体积优先）下的真实反汇编：

**（1）`-O2` 版本（节选，共 195 字节机器码）：**

```asm
00000000000013e0 <copy_256_bytes>:
    13e0: f3 0f 1e fa             endbr64
    13e4: f3 0f 6f 06             movdqu xmm0, XMMWORD PTR [rsi]
    13e8: 0f 11 07                movups XMMWORD PTR [rdi], xmm0
    13eb: f3 0f 6f 4e 10          movdqu xmm1, XMMWORD PTR [rsi+0x10]
    13f0: 0f 11 4f 10             movups XMMWORD PTR [rdi+0x10], xmm1
    ...                           ; 连续展开 16 组 16 字节 XMM 读写（0x00 .. 0xf0）
    1493: f3 0f 6f be f0 00 00 00 movdqu xmm7, XMMWORD PTR [rsi+0xf0]
    149b: 0f 11 bf f0 00 00 00    movups XMMWORD PTR [rdi+0xf0], xmm7
    14a2: c3                      ret
```

**（2）`-Os` 版本（完整函数，仅 12 字节机器码！）：**

```asm
000000000000137a <copy_256_bytes>:
    137a: f3 0f 1e fa    endbr64
    137e: b9 40 00 00 00 mov    ecx, 0x40     ; ECX = 64（自动清零 RCX 高 32 位 -> RCX = 64）
    1383: f3 a5          rep movs DWORD PTR es:[rdi], DWORD PTR ds:[rsi] ; 64 * 4 = 256 字节！
    1385: c3             ret                  ; 仅用 2 字节机器码 f3 a5 替代了 190 字节 XMM 展开！
```

看看这组触目惊心的数字对比：
- **为什么 `-Os` 选 `rep movsd` 而不是 `rep movsq`？** 因为 `rep movsd` 机器码是 `F3 A5`（2 字节），而 `rep movsq` 多一个 `REX.W` 前缀 `48`（`F3 48 A5`，3 字节）！在 `-Os`（死抠每一个代码字节）模式下，GCC 宁可让 `ECX = 0x40`（64 次 × 4 字节）而非 `0x20`（32 次 × 8 字节），也要省出这 1 个字节的 `REX.W`！
- **那现代真正在超大块拷贝（如 4 KB 以上）时，为什么 MSVC 和 glibc 反而优先用 `rep movsb`（1 字节粒度）而不是 `rep movsq`？**
  - 这就回到了 **ERMSB（Enhanced `REP MOVSB`）**！在支持 ERMSB 的现代 Intel/AMD 处理器上，CPU 解码器专门为 `rep movsb` 打造了高速微架构流水线：硬件会自动探测缓存行对齐并一次搬运 32/64 字节（甚至内部借用 AVX/缓存行通道），而且**完全不需要额外写“先搬 8 字节再搬剩余 1~7 字节”的收尾代码**！相反，很多旧的 `rep movsd`/`rep movsq` 在某些微架构上并没有享受到同等级别的 ERMSB 快速通道优化。

---

## 五、核心拆解（二）：Windows x64 与 Linux System V 下 `REP MOVS` 的 ABI 鸿沟

这是整个 x86-64 汇编学习中**最容易让跨平台逆向新手栽跟头**的考点之一。回顾第 27 课（Calling Conventions），回忆一下 `RDI` 和 `RSI` 在两大 64 位 ABI 中的身份地位：

- **Linux / macOS（System V AMD64 ABI）**：
  - 参数顺序：`RDI`（第 1 参 `dst`）、`RSI`（第 2 参 `src`）、`RDX`（第 3 参 `n`）；
  - `RDI`、`RSI` 属于 **易失寄存器（Caller-Saved / Volatile）**——被调函数随便改，不用保存恢复！
- **Windows x64（Microsoft x64 ABI）**：
  - 参数顺序：`RCX`（第 1 参 `dst`）、`RDX`（第 2 参 `src`）、`R8`（第 3 参 `n`）；
  - **`RDI`、`RSI` 属于非易失寄存器（Callee-Saved / Non-Volatile）**——被调函数只要敢用 `REP MOVS`，就**必须**在序言保存并在尾声恢复 `RDI` 和 `RSI`！

现在直接看刚才 GCC 13.3 对完全相同的 C 函数体实测生成的双平台反汇编对照：

### 1. System V AMD64 版本（`my_rep_memcpy_sysv`）

```asm
00000000000014b0 <my_rep_memcpy_sysv>:
    14b0: f3 0f 1e fa    endbr64
    14b4: 48 89 f8       mov    rax, rdi     ; 返回值 RAX = dst（RDI 已是第 1 参！）
    14b7: 48 89 d1       mov    rcx, rdx     ; 计数器 RCX = n（RDX 是第 3 参；RSI 已是第 2 参 src！）
    14ba: fc             cld                 ; 确保 DF = 0
    14bb: f3 a4          rep movs BYTE PTR es:[rdi], BYTE PTR ds:[rsi]
    14bd: c3             ret                 ; 零栈操作、零 push/pop，干净到极致！
```

### 2. Microsoft x64 版本（`my_rep_memcpy_ms`）

```asm
00000000000014c0 <my_rep_memcpy_ms>:
    14c0: f3 0f 1e fa    endbr64
    14c4: 55             push   rbp          ; 序言：保存调用者帧指针（RSP -= 8）
    14c5: 48 89 c8       mov    rax, rcx     ; 返回值 RAX = dst（Win64 下 RCX 才是第 1 参！）
    14c8: 48 89 e5       mov    rbp, rsp
    14cb: 57             push   rdi          ; 【生死关键】保存非易失寄存器 RDI（RSP -= 8）
    14cc: 48 89 cf       mov    rdi, rcx     ; 寄存器倒腾①：RDI <- dst (来自 RCX)
    14cf: 4c 89 c1       mov    rcx, r8      ; 寄存器倒腾②：RCX <- n   (来自 R8)
    14d2: 56             push   rsi          ; 【生死关键】保存非易失寄存器 RSI（RSP -= 8）
    14d3: 48 89 d6       mov    rsi, rdx     ; 寄存器倒腾③：RSI <- src (来自 RDX)
    14d6: fc             cld                 ; 确保 DF = 0
    14d7: f3 a4          rep movs BYTE PTR es:[rdi], BYTE PTR ds:[rsi]
    14d9: 5e             pop    rsi          ; 尾声严格恢复 RSI（RSP += 8）
    14da: 5f             pop    rdi          ; 尾声严格恢复 RDI（RSP += 8）
    14db: 5d             pop    rbp          ; 恢复 RBP（RSP += 8）
    14dc: c3             ret                 ; 返回 RAX（原始 dst）
```

（AT&T 语法下，这段倒腾写为 `mov %rcx,%rdi`、`mov %r8,%rcx`、`mov %rdx,%rsi`、`rep movsb %ds:(%rsi),%es:(%rdi)`。）

### 3. ASCII 栈帧与寄存器流转对照图

把执行 `rep movsb` 瞬间两套 ABI 的栈帧与寄存器状态画在一起，一目了然：

```text
  [ System V AMD64 (Linux) ]               [ Microsoft x64 (Windows) ]
  高地址                                   高地址
  +-------------------------+              +-------------------------+
  |   Caller 栈帧            |              |   Caller Shadow Space   | [rbp+0x10..0x2f] (32B)
  +-------------------------+              +-------------------------+
  |   返回地址 (RIP_ret)     | <-- RSP      |   返回地址 (RIP_ret)     | [rbp+0x08]
  +-------------------------+              +-------------------------+
  低地址 (全程未动 RSP!)                   |   已保存的旧 RBP         | [rbp+0x00] <-- RBP
                                           +-------------------------+
  参数映射（天生契合！）:                   |   已保存的非易失 RDI     | [rbp-0x08]
    RDI (param1) -> RDI (无需移动)         +-------------------------+
    RSI (param2) -> RSI (无需移动)         |   已保存的非易失 RSI     | [rbp-0x10] <-- RSP
    RDX (param3) -> RCX                    +-------------------------+
    RAX          <- RDI (原 dst)           低地址 (额外花费 3 次 push / 3 次 pop!)

                                           参数映射（必须三连倒腾！）:
                                             RCX (param1) -> RAX (留作返回值) & RDI
                                             RDX (param2) -> RSI
                                             R8  (param3) -> RCX
```

> [!TIP]
> **逆向视角衔接（为什么 Windows x64 的 `memcpy` 往往把 `RDI`/`RSI` 存进 Shadow Space 而不是 `push`？）**
> 在真实的 Visual Studio（MSVC `vcruntime140.dll`）汇编中——正如 OST2 Arch1001 课程视频所演示的 Windows 环境——你可能会看到 `memcpy` 甚至不用 `push rdi; push rsi`，而是直接利用调用者预先在栈上留好的 32 字节 Shadow Space（`[rsp+0x08]`、`[rsp+0x10]`）写成：
> ```asm
> mov QWORD PTR [rsp+0x08], rdi   ; 借用 Shadow Space 槽位 1 保存 RDI（不移动 RSP！）
> mov QWORD PTR [rsp+0x10], rsi   ; 借用 Shadow Space 槽位 2 保存 RSI
> ...                             ; 执行 rep movsb
> mov rdi, QWORD PTR [rsp+0x08]   ; 恢复 RDI
> mov rsi, QWORD PTR [rsp+0x10]   ; 恢复 RSI
> ret
> ```
> 这样做的好处是**连 `RSP` 都不必加减**，而且让函数保持叶函数（Leaf Function）特性，在 Windows x64 SEH 异常展开表（`.pdata`）里更轻量！同时，这也解释了为什么在 Windows x64 下做短拷贝（比如 32 字节以下）时，MSVC 尽量用易失寄存器 `RAX/RCX/RDX/R8/R9/R10/R11` 和 `XMM0–XMM5` 完成，**只有到了真正值得启动 ERMSB 的大尺寸分支才去保存 `RDI`/`RSI` 并调用 `rep movsb`**！

---

## 六、核心拆解（三）：内存重叠惨案、无符号判断技巧与 `STD`/`CLD` 单步实录

### 1. 为什么正向 `REP MOVSB` 会把 `"ABCDEFGH"` 踩成 `"ABABABAB"`？

假设有一块连续内存 `buf[0..7]` 存着 `"ABCDEFGH"`，现在我们要把前 6 个字节 `buf[0..5]`（`"ABCDEF"`）向右移动 2 字节到 `buf[2..7]`，期望结果是 `"ABABCDEF"`。

看看如果强行使用 **`DF=0`（正向 `rep movsb`）**，前 4 轮迭代发生了什么可怕的“自食其尾”现象：

```text
初始内存:  [0]='A'  [1]='B'  [2]='C'  [3]='D'  [4]='E'  [5]='F'  [6]='G'  [7]='H'
            ^RSI              ^RDI                                              (RCX=6, DF=0)

第 1 步: 读 [0]='A' -> 写 [2]='A'  ==>  A  B  A  D  E  F  G  H   (原本的 'C' 被提前踩毁!)
第 2 步: 读 [1]='B' -> 写 [3]='B'  ==>  A  B  A  B  E  F  G  H   (原本的 'D' 被提前踩毁!)
第 3 步: 读 [2]='A' -> 写 [4]='A'  ==>  A  B  A  B  A  F  G  H   (读到的是刚写进去的 'A'!)
第 4 步: 读 [3]='B' -> 写 [5]='B'  ==>  A  B  A  B  A  B  G  H   (循环复制旧影子!)
...
第 6 步结束:                            A  B  A  B  A  B  A  B   ==> "ABABABAB" 彻底崩坏!
```

### 2. 逆向必认神技：一条 `sub` + `cmp` + `jae` 如何同时判重叠与方向？

再看 `my_rep_memmove` 在 `-O2` 下的真实反汇编（`objdump -d -M intel j2m_O2`）：

```asm
00000000000014e0 <my_rep_memmove>:
    14e0: f3 0f 1e fa       endbr64
    14e4: 48 89 f8          mov    rax, rdi       ; 备份原始 dst 到 RAX（最终返回值）
    14e7: 48 89 d1          mov    rcx, rdx       ; RCX = n（拷贝字节数）
    14ea: 48 39 f7          cmp    rdi, rsi       ; 计算 dst - src，更新 ZF/CF/SF/OF
    14ed: 74 24             je     1513           ; 若 dst == src (ZF=1)，无需拷贝直接 ret
    14ef: 48 85 d2          test   rdx, rdx       ; 计算 n & n，更新 ZF/SF/PF（清零 CF/OF）
    14f2: 74 1f             je     1513           ; 若 n == 0 (ZF=1)，直接 ret
    14f4: 48 89 fa          mov    rdx, rdi       ; RDX = dst
    14f7: 48 29 f2          sub    rdx, rsi       ; RDX = dst - src（无符号 64 位差值）
    14fa: 48 39 ca          cmp    rdx, rcx       ; 无符号比较 (dst - src) 与 n：设置 CF！
    14fd: 73 11             jae    1510           ; 若无符号 >= (CF=0)，跳去安全正向路径！

    ; --- 危险重叠路径：src < dst < src + n（此时 CF=1），必须反向拷贝！---
    14ff: 48 8d 51 ff       lea    rdx, [rcx-0x1] ; RDX = n - 1（LEA 不修改任何标志位！）
    1503: 48 8d 3c 17       lea    rdi, [rdi+rdx] ; RDI = dst + n - 1（指向目的尾字节）
    1507: 48 01 d6          add    rsi, rdx       ; RSI = src + n - 1（指向源尾字节）
    150a: fd                std                   ; 【置位方向标志】RFLAGS.DF = 1 (位 10)
    150b: f3 a4             rep movs BYTE PTR es:[rdi], BYTE PTR ds:[rsi]
    150d: fc                cld                   ; 【必须清零】RFLAGS.DF = 0，遵守 ABI 契约！
    150e: c3                ret

    ; --- 安全正向路径：无重叠 或 dst < src（此时 CF=0）---
    1510: fc                cld                   ; DF = 0
    1511: f3 a4             rep movs BYTE PTR es:[rdi], BYTE PTR ds:[rsi]
    1513: c3                ret
```

仔细品味 `14f4`–`14fd` 这四条在几乎所有工业级 `memmove`/`memcpy`（包括 MSVC 与 glibc）里都会撞见的经典指令：
- 假如 `src = 0x1000`，`dst = 0x1002`，`n = 6`（危险重叠）：
  - `rdx = 0x1002 - 0x1000 = 2`；
  - `cmp rdx, 6` 计算 `2 - 6` 产生借位 → **`CF = 1`**；
  - `jae`（Jump if Above or Equal，检查 `CF == 0`）**不跳转**，落入反向拷贝路径！
- 假如 `src = 0x1002`，`dst = 0x1000`，`n = 6`（虽然区间重叠，但 `dst < src`，正向拷贝正好先读再盖，**完全安全**！）：
  - `rdx = 0x1000 - 0x1002 = 0xFFFFFFFFFFFFFFFE`（无符号下溢成极大数！）；
  - `cmp rdx, 6` 无符号比较 `0xFFFFFFFFFFFFFFFE >= 6` → 无借位 → **`CF = 0`**；
  - `jae` **跳转**至 `1510` 走高速正向拷贝！
- 假如 `src = 0x1000`，`dst = 0x2000`，`n = 6`（完全不重叠）：
  - `rdx = 0x1000 >= 6` → **`CF = 0`** → `jae` 走正向拷贝！

一条无符号 `sub` + `cmp` + `jae` 就把 3 种几何位置关系压缩成 1 次分支，这就是逆向老手见到 `sub reg, rsi; cmp reg, rcx; jae` 就能瞬间认出 `memmove` 重叠判定的原因！

### 3. GDB 真机单步实录：亲眼目睹 `DF=1` 变位与 `REP MOVSB` 逐字节退行！

在 GDB 15 中对 `j2m_O2` 的 `my_rep_memmove+0x2a`（即 `std` 指令处）下断点并单步跟踪，实测采集的寄存器与内存快照如下：

```text
Breakpoint 1, my_rep_memmove (dst=0x7fffffffd232, src=0x7fffffffd230, n=6)

=== 1. 执行 std 之前 (DF=0，RDI/RSI 均已指向末尾字节) ===
=> 0x55555555550a <my_rep_memmove+42>:  std
   0x55555555550b <my_rep_memmove+43>:  rep movs BYTE PTR es:[rdi],BYTE PTR ds:[rsi]
   0x55555555550d <my_rep_memmove+45>:  cld
rdi    0x7fffffffd237   (dst + 5)     rsi    0x7fffffffd235   (src + 5，存着 'F')
rcx    0x6              (剩 6 字节)    rax    0x7fffffffd232   (保留原始 dst)
eflags 0x206            [ PF IF ]
内存 [0x7fffffffd230..d237]: 41 42 43 44 45 46 47 48   ("ABCDEFGH")

(gdb) si
=== 2. 执行 std 之后 (DF 位被置 1：eflags 从 0x206 -> 0x606，增加 0x400 = 1<<10！) ===
=> 0x55555555550b <my_rep_memmove+43>:  rep movs BYTE PTR es:[rdi],BYTE PTR ds:[rsi]
rdi    0x7fffffffd237                 rsi    0x7fffffffd235
rcx    0x6                            eflags 0x606            [ PF IF DF ]

(gdb) si
=== 3. 单步 1 次 rep movsb 后 (注意！RIP 原地不动，仅完成 1 轮迭代！) ===
=> 0x55555555550b <my_rep_memmove+43>:  rep movs BYTE PTR es:[rdi],BYTE PTR ds:[rsi]
rdi    0x7fffffffd236   (减 1！)       rsi    0x7fffffffd234   (减 1！)
rcx    0x5              (6 -> 5！)     eflags 0x606            [ PF IF DF ] (算术标志全未动!)
内存 [0x7fffffffd230..d237]: 41 42 43 44 45 46 47 46   ("ABCDEFGF"：末尾 'H' 已被安全覆写为 'F')

(gdb) si 5
=== 4. 再走 5 次迭代后 (RCX 归零，RIP 终于推进到 cld) ===
=> 0x55555555550d <my_rep_memmove+45>:  cld
rdi    0x7fffffffd231   (dst - 1)     rsi    0x7fffffffd22f   (src - 1)
rcx    0x0              (拷贝完成)     eflags 0x606            [ PF IF DF ]
内存 [0x7fffffffd230..d237]: 41 42 41 42 43 44 45 46   ("ABABCDEF"：完美安全搬运！)

(gdb) si
=== 5. 执行 cld 之后 (DF 清零，eflags 回到 0x206，满足 ABI 契约) ===
=> 0x55555555550e <my_rep_memmove+46>:  ret
eflags 0x206            [ PF IF ]
```

把上面的状态迁移浓缩成一份寄存器快照表，方便你复习核对：

| 阶段 | `RIP` 所在指令 | `RSI`（源） | `RDI`（目的） | `RCX` | `RFLAGS`（`DF` 位） | 内存内容 `[d230..d237]` |
| :--- | :--- | :---: | :---: | :---: | :---: | :--- |
| `std` 执行前 | `std` | `...d235` | `...d237` | `6` | `0x206` (`DF=0`) | `A B C D E F G H` |
| `std` 执行后 | `rep movsb` | `...d235` | `...d237` | `6` | `0x606` (`DF=1`) | `A B C D E F G H` |
| 第 1 次 `si` 后 | `rep movsb`（**未变！**） | `...d234` | `...d236` | `5` | `0x606` (`DF=1`) | `A B C D E F G F` |
| 第 6 次 `si` 后 | `cld` | `...d22f` | `...d231` | `0` | `0x606` (`DF=1`) | `A B A B C D E F` |
| `cld` 执行后 | `ret` | `...d22f` | `...d231` | `0` | `0x206` (`DF=0`) | `A B A B C D E F` |

> [!WARNING]
> **两大高危实操坑点与避坑指南**
> 1. **调试器单步卡在 `rep movsb` 的错觉**：如上面 GDB 实录第 3 步所示，因为 x86 串指令是**每次迭代都可响应硬件单步陷阱（`TF=1`）**的，你在 GDB、WinDbg 或 Visual Studio 中按 `si`（Step Into）时，`RIP` 会“钉”在 `rep movsb` 上原地不动，每次只让 `RCX` 减 1！如果 `RCX = 0x100000`（1 MB），傻按 `si` 会按到天荒地老！**正确做法**：在 GDB 中对 `rep movsb` 的下一条指令下临时断点并继续（例如 `tbreak *($rip+2); c`），或者在 Visual Studio / x64dbg 中右键下一行执行“Run to Cursor（运行到光标处）”。
> 2. **使用 `std` 后忘记 `cld` 是灾难级系统 Bug**：无论是 Windows x64 ABI 还是 System V AMD64 ABI，所有编译出来的普通函数和库函数都**默认假设入口时 `DF=0`**（所以常规 `rep movs`/`rep stos` 前甚至省略了 `cld`）。历史上曾发生过真实的内核与运行库 CVE 漏洞：某段汇编/信号处理程序置位 `DF=1` 后未执行 `cld` 就返回，结果后续无辜的 `memcpy` 全部反向倒写栈内存，瞬间引发内核崩溃或任意内存破坏！

### 4. 逆向与漏洞审计中的 `REP MOVS` 实战信号

把 `Journey2memcpy.c` 两集的经验带入真实的二进制审计与恶意代码分析时，请养成两个条件反射：

- **栈/堆缓冲区溢出高危信号**：在反编译代码（IDA/Ghidra）或裸汇编中，只要看到 `rep movsb`/`rep movsq` 的 **`RCX` 来自外部不可信输入（文件头长度、网络包 `len` 字段）**，而 **`RDI` 指向固定大小的栈缓冲区（如 `lea rdi, [rbp-0x80]`）**，且前面缺少对 `RCX` 上界的无符号检查（`cmp rcx, 0x80; ja err`），你大概率刚命中一个经典的栈溢出漏洞！
- **识破 MSVC `memcpy` 与 `memmove` 的“底层合体”**：C 语言标准虽然规定 `memcpy` 对重叠区间属于未定义行为（UB）、只有 `memmove` 保证重叠安全，但在现代 MSVC x64 运行库以及部分 Linux glibc 版本里，**`memcpy` 与 `memmove` 在底层被合并指向了同一个高度优化的汇编入口**（多一条 `sub/cmp/jae` 几乎零成本，却能避免大量老旧软件升级后突然崩溃）。逆向分析看到 `memcpy` 内部带有反向拷贝路径时不必诧异；但自己编写安全 C 代码时仍须严格遵守标准——凡可能重叠一律显式调用 `memmove`！

---

## 课后动手小练习

### 练习 1：从反汇编精确反推隐秘结构体大小与编译选项

你在逆向分析一个 Linux x86-64 无符号 ELF 程序时，抓到以下两个相邻的数据拷贝辅助函数（Intel 语法）：

```asm
sub_401200:
    movdqu xmm0, XMMWORD PTR [rsi]
    movups XMMWORD PTR [rdi], xmm0
    mov    rax, QWORD PTR [rsi+0x0f]
    mov    QWORD PTR [rdi+0x0f], rax
    ret

sub_401220:
    mov    ecx, 0x25
    rep movs DWORD PTR es:[rdi], DWORD PTR ds:[rsi]
    movzx  eax, WORD PTR [rsi]
    mov    WORD PTR [rdi], ax
    ret
```

请计算：
1. `sub_401200` 实际拷贝的结构体精确大小是多少字节？为什么第二组拷贝从偏移 `0x0f` 开始而不是 `0x10`？
2. `sub_401220` 总共拷贝了多少字节？拷贝结束后，`RDI` 指向相对于初始 `dst` 的哪个偏移？

<details><summary>点击查看参考答案与解析</summary>

1. **`sub_401200` 拷贝的结构体精确大小是 `23` 字节（`0x17`）**：
   - 第一组 `movdqu`/`movups` 拷贝 `16` 字节，覆盖 `[0x00 .. 0x0f]`；
   - 第二组 `mov rax, QWORD PTR [rsi+0x0f]` / `mov QWORD PTR [rdi+0x0f], rax` 拷贝 `8` 字节，覆盖 `[0x0f .. 0x16]`；
   - 两段区间在偏移 `0x0f` 处无缝衔接并**故意重叠 1 字节**，总覆盖连续区间为 `[0x00 .. 0x16]`，精确大小 = `0x0f + 8 = 0x17 = 23` 字节！
   - **为什么从 `0x0f` 开始而不是 `0x10`？** 这是典型的**首尾重叠拷贝（Overlapping Head/Tail Copy）**：23 字节扣掉前 16 字节后只剩 7 字节（`0x10..0x16`）。若直接从 `0x10` 开始做 8 字节 `QWORD` 拷贝，就会越界读写第 24 字节 `0x17`（可能破坏紧邻变量，甚至跨页触发 `#PF` 段错误）；若不用重叠技巧，则必须拆成 `4B + 2B + 1B` 三组共 6 条访存指令。编译器改为从末尾倒推 8 字节（`23 - 8 = 15 = 0x0f`），仅用 2 条 `QWORD` 指令、0 分支且绝不越界地完成尾块拷贝，只多重写一次幂等无害的 `0x0f` 字节！
   - **逆向避坑提示**：套用 `最大偏移量 + 末次宽度` 估算结构体大小时，务必同步核对两段区间是否连续或重叠（例如 `0x0f <= 0x10` 无空洞）；若发现后段偏移大于前段末尾（如出现 `0x15 > 0x10`），则说明中间跳过了填充空洞或未拷贝字段，并非整块连续 `memcpy`。
2. **`sub_401220` 总共拷贝了 `150` 字节**：
   - `mov ecx, 0x25`：`0x25 = 37`，执行 `rep movsd`（每次 4 字节）共拷贝 `37 × 4 = 148` 字节（覆盖 `[0..147]`）；
   - `rep movsd` 结束后，`RSI` 指向 `src + 148`，`RDI` 指向 `dst + 148`，`RCX = 0`；
   - 紧接着 `movzx eax, WORD PTR [rsi]` 与 `mov WORD PTR [rdi], ax` 利用推进后的 `RSI`/`RDI` 补拷贝最后 `2` 字节（`[148..149]`），合计 `148 + 2 = 150` 字节！
   - 注意最后这两条 `mov` **不会修改 `RDI` 的值**，因此函数返回时 `RDI` 仍然停留在 **`dst + 148`（`dst + 0x94`）**，而不是 `dst + 150`！

</details>

---

### 练习 2：手写跨平台安全排错——找出这段 Windows x64 `REP MOVSB` 汇编的 3 个致命 Bug

某同学尝试手写一个遵循 **Microsoft x64 ABI（Windows）** 的 `void *win_memcpy(void *dst, const void *src, size_t n)`，结果在调用方执行 `ret` 后程序直接崩溃。请找出下面 6 行汇编中的 **3 处致命错误**并给出修复版：

```asm
win_memcpy:
    mov rdi, rcx        ; 参数 1: dst
    mov rsi, rdx        ; 参数 2: src
    mov cx,  r8w        ; 参数 3: n
    rep movsb
    mov rax, rdi        ; 返回 dst
    ret
```

<details><summary>点击查看参考答案与解析</summary>

这段看似简短的代码藏着 **3 个教科书级别的致命错误**：

1. **破坏了 Windows x64 非易失寄存器 `RDI` 和 `RSI`**：在 Microsoft x64 ABI 中，`RDI` 和 `RSI` 属于 **Callee-Saved（非易失）** 寄存器！直接覆写而不先保存，会导致主调函数保存的指针或循环变量被毁，返回后必然崩溃。
2. **用 16 位 `mov cx, r8w` 破坏计数器高位**：向 16 位 `CX` 写入**不会清零 `RCX` 的高 48 位**！而 64 位 `rep movsb` 读取的是完整的 64 位 `RCX`。因为 `RCX` 原本存着 64 位指针 `dst`（比如 `0x000001a2b3c40010`），改了低 16 位后 `RCX` 变成天文数字，瞬间触发访问违例（Access Violation）崩溃！正确写法应为 `mov rcx, r8`。
3. **返回值 `mov rax, rdi` 位置放错**：`rep movsb` 执行完毕后 `RDI` 已经推进到了 `dst + n`（尾部之后），此时再 `mov rax, rdi` 返回的是错误地址！必须在执行 `rep movsb` 之前就把初始 `dst`（即 `rcx`）存入 `rax`。

**正确修复版（Microsoft x64 ABI）**：

```asm
win_memcpy:
    push rdi            ; 1) 保存非易失寄存器 RDI
    push rsi            ; 2) 保存非易失寄存器 RSI
    mov  rax, rcx       ; 3) 提前备份原始 dst 到 RAX 作为返回值
    mov  rdi, rcx       ; 4) RDI = dst
    mov  rsi, rdx       ; 5) RSI = src
    mov  rcx, r8        ; 6) 完整 64 位赋值 RCX = n
    cld                 ; 7) 防御性确保 DF = 0
    rep  movsb          ; 8) 执行拷贝
    pop  rsi            ; 9) 恢复 RSI
    pop  rdi            ; 10) 恢复 RDI
    ret                 ; 11) 返回 RAX (原始 dst)
```

</details>

---

### 练习 3：动手魔改 `journey2memcpy_lab.c` 探测你的本机编译器阈值

将本文第三节的 `journey2memcpy_lab.c` 保存到 `/tmp/lab59.c`，新增两个结构体：`PackedBlock64`（64 字节）和 `PackedBlock4096`（4096 字节），分别使用以下 3 组命令编译并用 `objdump -d -M intel` 观察编译器在什么字节阈值放弃内联展开、转而生成 `rep movs` 或 `call memcpy@plt`：

```bash
gcc -O2 /tmp/lab59.c -o /tmp/lab59_O2
gcc -Os /tmp/lab59.c -o /tmp/lab59_Os
gcc -O2 -mstringop-strategy=rep_byte /tmp/lab59.c -o /tmp/lab59_repb
```

思考：为什么哪怕在 `-O2` 下强制指定 `-mstringop-strategy=rep_byte`，小尺寸（如 19 字节）依然可能不被改成 `rep movsb`？

<details><summary>点击查看参考答案与解析</summary>

1. **观察规律（GCC x86-64 典型行为）**：
   - **64 字节**：在 `-O2` 下通常展开为 4 对 `movdqu`/`movups`（8 条指令，极快且无分支）；在 `-Os` 下往往会收缩为 `mov ecx, 0x10; rep movsd`（因为 2 字节的 `f3 a5` 远比 4 对 XMM 指令短）。
   - **4096 字节**：在 `-O2` 下展开会造成严重指令缓存（I-Cache）膨胀，GCC 通常会直接发出 **`call memcpy@plt`** 交由 glibc 运行时根据 CPU 型号（是否支持 ERMSB / AVX2 / AVX-512）动态挑选最优路径；而在 `-Os` 下，若无需对齐补偿，GCC 可能生成极短的 `mov ecx, 0x400; rep movsd`（这两条核心指令仅 7 字节机器码：`b9 00 04 00 00` + `f3 a5`；计入末尾 `ret` 为 8 字节，含 `endbr64` 整函数共 12 字节！）。
2. **为什么 19 字节即使加 `-mstringop-strategy=rep_byte` 仍保持 `XMM + DWORD`**：
   - `-mstringop-strategy` 控制的是**达到内联串操作门槛之后的块拷贝策略**；对于 19 字节这类极小且编译期完全已知的常量长度，GCC 成本模型判定“2 次 Load + 2 次 Store 的无分支首尾重叠拷贝”在延迟和代码体积上全面碾压微码启动开销较高的 `rep movsb`，因此直接由前端/RTL 展开为固定访存指令，不进入块串操作策略选择阶段。
   - 实验结束后记得执行 `rm -f /tmp/lab59*` 清理临时文件。

</details>

<!-- NEXT_STEP_NAV_START -->
---

> ⬅️ 上一课：[Journey2memcpy.c 深度拆解（上）：穿越跳板深入 memcpy 追踪…](./58-cool-instructions-rep-movs-journey2memcpy-c-explanation-1.md) ｜ 📖 [本课目录](./README.md) ｜ ➡️ 下一课：[授人以渔——手把手精读 Intel 软件开发者手册（Read The Fun (In…](./60-read-the-fun-intel-software-development-manual-architectur.md)
