# 第 58 课：Journey2memcpy.c 深度拆解（上）：穿越跳板深入 memcpy 追踪 REP MOVSB（Cool Instructions: REP MOVS: Journey2memcpy.c Explanation 1）

> 📍 **当前位置**：[首页](../../README.md) › [🧭 通关向导](../../LEARNING-PATH.md) › [阶段 2](../README.md) › [2.1 x86-64 汇编主课（OST2 Arch1001）](./README.md) › 第 58 / 69 课

> | 项目 | 内容 |
> | :--- | :--- |
> | **所属阶段** | [阶段 2：汇编入门（x86-64 主线 & ARM 选修）](../README.md) |
> | **所属课程** | [2.1 x86-64 汇编主课 — OST2 Architecture 1001](./README.md)（第 58 / 69 课） |
> | **原视频 / 课程直达** | [YouTube 第 58 课原视频](https://www.youtube.com/watch?v=nB56398L8X8&list=PLUFkSN0XLZ-m9B0DhHjkXd8foIMuZO1Gd&index=58) ｜ [OST2 官网课程主页](https://ost2.fyi/Arch1001) |
> | **时长 / 章节范围** | `21:39`（Cool Instructions 炫酷指令模块 — `Journey2memcpy.c` 深度反汇编与动态单步实战拆解第一部分） |
> | **前置知识** | 第 57 课（`REP MOVS` 四种粒度、隐式寄存器、`DF` 方向标志、双平台 ABI 对比及 `Journey2memcpy.c` 源码与实验预测）、第 52–56 课（`REP STOS`）、第 35–38 课（无符号条件跳转 `jb`/`ja`） |
> | **资料溯源与严谨度** | 基于本集原视频元数据与对应核心逆向技术原理编写，原样本逐帧细节与偏移请对照原视频；本文全部反汇编指令、机器码字节、glibc `__memcpy_avx_unaligned_erms` 源码级分支路径以及 GDB 单步寄存器/内存快照，均基于第 57 课等价教学代码 `Journey2memcpy.c` 在本地 Linux x86-64 GCC 13 (`-O0`/`-Os`/`-O2`/`ms_abi`) 与 GDB 15 环境下实测采集，并同步完整对照 Windows MSVC（ILT/IAT/`VCRUNTIME140.dll`）的真实调试路径。 |

---

## 本节学习目标

完成本课长达 21 分钟原视频对应的全链路反汇编剖析与 GDB 实战追踪后，你应当能够做到：

1. **看透同一份 C 拷贝代码在不同优化级别（`-O0`/`-Os`/`-O2`）与双平台 ABI 下的汇编演变**：精准解读 `copy_packet_struct`、`journey_memcpy` 与 `journey_memcpy_win64` 的真实机器码，理解为何 `-Os` 钟爱 `rep movsd`/`rep movsb`，而 Windows x64 `ms_abi` 必须额外保存 `RDI`/`RSI`（及调用外部函数时的 `XMM6`–`XMM15`）。
2. **走通并画清跨模块调用 `memcpy` 的多跳跳板链路**：在实战调试中从容穿越 **Windows（ILT 增量链接跳板 → IAT 间接跳转 → `VCRUNTIME140.dll!memcpy`）** 与 **Linux（`memcpy@plt` → `.got.plt` → GNU IFUNC → `libc.so.6!__memcpy_avx_unaligned_erms`）** 两套动态链接机制，不再在步入标准库时迷路。
3. **逐行读懂真实世界工业级 `memcpy` 内部抵达 `rep movsb` 前的全部逻辑**：理解入口 `mov rax, rdi` 备份返回值、按长度多级分流（`__x86_rep_movsb_threshold`）、3 指令无符号重叠检测（`sub rcx, rsi; cmp rcx, rdx; jb`）以及 64 字节缓存行对齐与头部延后回写技巧。
4. **亲手复现并掌控调试器中 `rep movsb` 的单步陷阱（Single-Step Trap）**：在 GDB 中实证一次 `si` 仅令 `RCX -= 1`、`RSI += 1`、`RDI += 1` 且 `RIP` 与 `eflags` 原地不动，熟练使用 `until *next_addr`（或 WinDbg/x64dbg 的 Step Over）一键跨过成千上万次迭代。
5. **从现代 CPU 微架构层面回答“为什么现代 `memcpy` 选 `rep movsb` 而非 `rep movsq`”**：掌握 **ERMS（Enhanced REP MOVSB/STOSB）** 与 **FSRM（Fast Short REP MOVSB）** 硬件加速原理。

---

## 核心英文术语对照表

| 英文术语 | 中文含义 | 本课核心理解 |
| :--- | :--- | :--- |
| **Incremental Linking Thunk (ILT)** | 增量链接跳板（Windows MSVC） | Visual Studio Debug 默认生成的单条 `jmp` 中转表，单步步入 `memcpy` 时遇到的第一道跳转门 |
| **Import Address Table (IAT)** | 导入地址表（Windows PE） | 存放外部 DLL 函数（如 `VCRUNTIME140!memcpy`）真实运行地址的指针表，经 `jmp [__imp_memcpy]` 跳转 |
| **PLT / GOT (`.plt` / `.got.plt`)** | 过程链接表 / 全局偏移表（Linux ELF） | Linux 动态链接对应机制：`call memcpy@plt` 通过 `.got.plt` 中的函数指针间接跳入 `libc.so.6` |
| **GNU Indirect Function (IFUNC)** | GNU 间接函数解析机制 | glibc 在程序加载阶段检测当前 CPU 特性（AVX/ERMS/FSRM），动态把 `memcpy` 绑定到最优微架构实现 |
| **VCRuntime (`VCRUNTIME140.dll`)** | Visual C++ 运行时库 | Windows MSVC 编译程序默认依赖的底层运行时 DLL，内置高度优化的 `memcpy`/`memset`/`memmove` |
| **Tail Call Optimization (TCO)** | 尾调用优化 | `-O2` 将 `return memcpy(...)` 直接编译成单条 `jmp memcpy@plt`，省去整个栈帧建立与返回开销 |
| **Unsigned Wrap-Around Overlap Check** | 无符号回绕重叠检测 | `mov rcx, rdi; sub rcx, rsi; cmp rcx, rdx; jb`：仅用 4 条指令判断 `dst` 是否落入 `[src, src+n)` 重叠区间 |
| **Cache-Line Alignment** | 64 字节缓存行对齐 | 现代 x86-64 L1/L2 缓存行固定为 64 字节（`0x40`）；对齐起点可显著提升大块 `rep movsb` 吞吐量 |
| **Single-Step Trap Flag (`TF`)** | 单步陷阱标志（`RFLAGS` Bit 8） | 调试器执行 `si` 时置位；CPU 在 `REP` 串指令的**每一次单轮迭代后**都会触发异常暂停，导致 `RIP` 停留原处 |
| **ERMS (Enhanced REP MOVSB/STOSB)** | 增强型 `REP MOVSB/STOSB` | 自 Intel Ivy Bridge 起引入的微码加速特性：大块拷贝时把 `rep movsb` 内部放大为宽总线缓存行搬运 |
| **FSRM (Fast Short REP MOVSB)** | 快速短块 `REP MOVSB` | 自 Intel Ice Lake 起进一步降低短长度（1–128 字节）`rep movsb` 启动延迟的新微架构特性 |
| **`vzeroupper`** | 清零 YMM 高 128 位指令 | AVX 函数使用 `ymm0`–`ymm15` 后返回前执行的收尾指令，防止切回传统 SSE 代码时产生昂贵的过渡惩罚 |

---

## 一、揭晓编译期谜底：`-O0`、`-Os`、`-O2` 与双平台 ABI 下的反汇编对比

先揭晓我们在第 57 课末尾留下的前 3 个预测题！将同一份 `Journey2memcpy.c` 用本地 GCC 13 分别以 `-Os`、`-O0`、`-O2` 编译后，使用 `objdump -d -M intel` 检查反汇编，你会看到一幅教科书级清晰的画面。

### 1. `-Os`（体积优化）：`REP MOVS` 与双平台 ABI 差异的“终极 X 光片”

运行命令：

```bash
objdump -d -M intel j2m_os | sed -n '/<copy_packet_struct>:/,/<_fini>:/p'
```

实测真实反汇编输出（附逐行中文注释）：

```asm
; === 场景 1：固定 256 字节结构体赋值 (*dst = *src) ===
0000000000001209 <copy_packet_struct>:
    1209:   f3 0f 1e fa             endbr64                                         ; Intel CET 间接跳转着陆点
    120d:   b9 40 00 00 00          mov    ecx, 0x40                                ; ★ 预测揭晓：256 / 4 = 64 (0x40) 个 DWORD！写 ECX 自动清零 RCX 高 32 位
    1212:   f3 a5                   rep movs DWORD PTR es:[rdi], DWORD PTR ds:[rsi] ; ★ 仅 2 字节机器码 f3 a5！直接把 [RSI] 搬 64 个 DWORD 到 [RDI]
    1214:   c3                      ret                                             ; 无需保留原始 dst，直接返回！

; === 场景 2：Linux System V AMD64 下的 memcpy(dst, src, n) ===
; 参数映射：RDI = dst（易失），RSI = src（易失），RDX = n（易失）
0000000000001215 <journey_memcpy>:
    1215:   f3 0f 1e fa             endbr64
    1219:   48 89 f8                mov    rax, rdi                                 ; ★ 关键！在 rep movsb 推进 RDI 前，先把原始 dst 备份进返回值 RAX！
    121c:   48 89 d1                mov    rcx, rdx                                 ; 第 3 参 n (RDX) -> 计数器 RCX
    121f:   f3 a4                   rep movs BYTE PTR es:[rdi], BYTE PTR ds:[rsi]   ; ★ 仅 2 字节 f3 a4！逐字节拷贝 RCX 次（RDI/RSI 本就就位！）
    1221:   c3                      ret                                             ; 返回 RAX (= 原始 dst)

; === 场景 3：Windows x64 (ms_abi) 下的 memcpy(dst, src, n) ===
; 参数映射：RCX = dst，RDX = src，R8 = n；注意 RDI 与 RSI 为非易失寄存器！
0000000000001222 <journey_memcpy_win64>:
    1222:   f3 0f 1e fa             endbr64
    1226:   57                      push   rdi                                      ; ★ Windows ABI 铁律：改动 RDI 前必须压栈保护！
    1227:   48 89 c8                mov    rax, rcx                                 ; 备份原始 dst (第 1 参 RCX) -> 返回值 RAX
    122a:   48 89 cf                mov    rdi, rcx                                 ; RCX (dst) -> 目的指针 RDI
    122d:   4c 89 c1                mov    rcx, r8                                  ; R8  (n)   -> 计数器 RCX（注意顺序：必须先搬走 RCX 里的 dst 再覆写 RCX！）
    1230:   56                      push   rsi                                      ; ★ Windows ABI 铁律：改动 RSI 前必须压栈保护！
    1231:   48 89 d6                mov    rsi, rdx                                 ; RDX (src) -> 源指针 RSI
    1234:   f3 a4                   rep movs BYTE PTR es:[rdi], BYTE PTR ds:[rsi]   ; ★ 核心串拷贝（2 字节 f3 a4）
    1236:   5e                      pop    rsi                                      ; 恢复调用者的非易失寄存器 RSI
    1237:   5f                      pop    rdi                                      ; 恢复调用者的非易失寄存器 RDI（LIFO 逆序弹出！）
    1238:   c3                      ret                                             ; 返回 RAX (= 原始 dst)
```

把这 3 个函数放在一起对照，简直把第 57 课全部理论变成了眼见为实的铁证：
- **对比函数 1 与函数 2**：`copy_packet_struct` 返回 `void`，所以压根不需要 `mov rax, rdi`；而 `journey_memcpy` 必须返回原始 `dst`，因此紧贴函数入口多出一条 `mov rax, rdi`（3 字节 `48 89 f8`）。同时，因为 `Packet256` 是已知的 256 字节且按 4 字节对齐，编译器果断选用 4 字节步长的 **`rep movsd`（`f3 a5`，`ECX = 0x40`）**；而 `journey_memcpy` 面对运行期未知长度 `n`，只能选用通用 1 字节步长的 **`rep movsb`（`f3 a4`，`RCX = n`）**。
- **对比函数 2 与函数 3**：同样的 C 函数体 `return memcpy(dst, src, n);`，不含 `endbr64` 时，Linux System V 只需要 **4 条核心指令（9 字节，含 `endbr64` 共 13 字节）**，而 Windows x64 需要 **10 条核心指令（19 字节，含 `endbr64` 共 23 字节）**，不仅多了 `push rdi / push rsi / pop rsi / pop rdi` 保护非易失寄存器，而且在搬运 `RCX`（`dst`）和 `R8`（`n`）时必须先腾空 `RCX` 再把 `R8` 装入 `RCX`！

顺便附上前两个函数在 **AT&T 语法（默认 `objdump -d j2m_os`）** 中的对应形态，方便你在 GDB 默认视图或类 Unix 文档里一秒切换：

```asm
; AT&T 语法对照（源在前、目的在后，32 位串指令叫 movsl 而非 movsd！）
120d:   b9 40 00 00 00      mov    $0x40, %ecx
1212:   f3 a5               rep movsl %ds:(%rsi), %es:(%rdi)    ; 对应 Intel 的 rep movsd

1219:   48 89 f8            mov    %rdi, %rax
121c:   48 89 d1            mov    %rdx, %rcx
121f:   f3 a4               rep movsb %ds:(%rsi), %es:(%rdi)    ; 对应 Intel 的 rep movsb
```

### 2. `-O0`（未优化 Debug 版）：老朋友 `rep stosq` 客串登场 + 触发真正的 `call memcpy@plt`

当你关闭优化（`-O0`，最贴近 OST2 在 Visual Studio Debug 模式下教学的场景）查看 `j2m_o0` 时，会发现两个意料之外又情理之中的现象：

**现象 A：`main()` 初始化局部结构体 `p_src` 时，第 52–56 课刚学过的 `rep stosq` 果然重出江湖！**

```asm
; j2m_o0 的 main() 片段（初始化 Packet256 p_src = { 0x1337C0DEu, { 1, 2, 3, 4 } };）
    13a7:   48 81 ec 20 02 00 00    sub    rsp, 0x220               ; 为两个 256B 结构体等局部变量开辟 544 字节栈帧
    13ae:   48 8d 95 f0 fe ff ff    lea    rdx, [rbp-0x110]         ; p_src 首地址
    13b5:   b8 00 00 00 00          mov    eax, 0x0                 ; 填充值 RAX = 0
    13ba:   b9 20 00 00 00          mov    ecx, 0x20                ; 0x20 = 32 次，每次 8 字节 -> 共清零 256 字节！
    13bf:   48 89 d7                mov    rdi, rdx                 ; RDI = &p_src
    13c2:   f3 48 ab                rep stos QWORD PTR es:[rdi], rax ; ★ 先用 rep stosq 把整个 256B 结构体清零！
    13c5:   c7 85 f0 fe ff ff de c0 37 13
                                    mov    DWORD PTR [rbp-0x110], 0x1337c0de ; 再单独填前 5 个非零字段
    13cf:   c7 85 f4 fe ff ff 01 00 00 00
                                    mov    DWORD PTR [rbp-0x10c], 0x1
```

**现象 B：`journey_memcpy()` 不再内联 `rep movsb`，而是规规矩矩地发出一条外部库调用 `call 1050 <memcpy@plt>`！**

```asm
00000000000012cb <journey_memcpy>:
    12cb:   f3 0f 1e fa             endbr64
    12cf:   55                      push   rbp
    12d0:   48 89 e5                mov    rbp, rsp
    12d3:   48 83 ec 20             sub    rsp, 0x20                ; 开辟 32 字节栈槽存 3 个参数副本
    12d7:   48 89 7d f8             mov    QWORD PTR [rbp-0x8], rdi ; 存 dst
    12db:   48 89 75 f0             mov    QWORD PTR [rbp-0x10], rsi; 存 src
    12df:   48 89 55 e8             mov    QWORD PTR [rbp-0x18], rdx; 存 n
    12e3:   48 8b 55 e8             mov    rdx, QWORD PTR [rbp-0x18]; 重新装填第 3 参 RDX = n
    12e7:   48 8b 4d f0             mov    rcx, QWORD PTR [rbp-0x10]
    12eb:   48 8b 45 f8             mov    rax, QWORD PTR [rbp-0x8]
    12ef:   48 89 ce                mov    rsi, rcx                 ; 重新装填第 2 参 RSI = src
    12f2:   48 89 c7                mov    rdi, rax                 ; 重新装填第 1 参 RDI = dst
    12f5:   e8 56 fd ff ff          call   1050 <memcpy@plt>        ; ★ “通往 memcpy 之旅”的真正起点！
    12fa:   c9                      leave
    12fb:   c3                      ret
```

### 3. `-O2`（性能优化）：尾调用 `jmp` 与 Windows `ms_abi` 跨 ABI 保存 `XMM6`–`XMM15`

再看一眼 `j2m_o2`（`-O2`）：
- `journey_memcpy` 被优化成了极致的 **尾调用（Tail Call）**：直接 `jmp 1050 <memcpy@plt>`（甚至省去了 `call` 与 `ret`，直接借用原返回地址让 `libc` 的 `memcpy` 返回给 `main`！）；
- 而 `journey_memcpy_win64` 在 `-O2` 调用 Linux 的 `memcpy@plt` 时，GCC 不仅 `push rdi; push rsi`，还在栈上一次性开辟 `sub rsp, 0xa8` 保存了 **`xmm6` 到 `xmm15`** 共 10 个 128 位向量寄存器！原因正是：**Windows x64 ABI 规定 `XMM6`–`XMM15` 为非易失寄存器**，而 Linux System V `libc` 的 `memcpy` 视所有 `XMM/YMM` 为易失寄存器，为了跨 ABI 安全，编译器不得不全部保护起来！

---

## 二、踏上“通往 `memcpy` 之旅”：为什么步入 `call memcpy` 要穿过好几道门？

现在把目光聚焦到 `j2m_o0` 的 **`0x12f5: call 1050 <memcpy@plt>`**——这正是 OST2 本课视频长达 21 分 39 秒的真正主线：**当你在调试器里对 `call memcpy` 按下 Step Into（Visual Studio `F11` / GDB `si`）后，寻找真正 `rep movs` 的完整旅程！**

初学者最常见的困惑就是：“我明明按了步入 `memcpy`，为什么蹦出来的是一堆 `jmp` 跳板，跳完之后又是一大堆 `cmp`/`ja`/`jb`/`vmovdqu` 分支，根本不见 `rep movsb` 的踪影？”

其实，无论是 **Windows（Visual Studio MSVC）** 还是 **Linux（GCC + glibc）**，由于标准库 `memcpy` 位于外部动态链接库中（且现代库需要根据当前主机 CPU 指令集动态挑选最优实现），你的步入路径都必然经过下面这条“多跳旅程”：

```mermaid
flowchart TD
    S["程序代码: call memcpy 或 call memcpy@plt"] --> W1["Windows Debug 路径: ILT 增量链接跳板 jmp"]
    S --> L1["Linux ELF 路径: PLT 桩代码 endbr64 与 jmp [rip+offset]"]
    W1 --> W2["Windows PE IAT 表: jmp QWORD PTR [__imp_memcpy]"]
    L1 --> L2["Linux .got.plt 表: 启动时由 GNU IFUNC 绑定目标地址"]
    W2 --> W3["进入 VCRUNTIME140.dll 或 VCRUNTIME140D.dll 的 memcpy"]
    L2 --> L3["进入 libc.so.6 的 __memcpy_avx_unaligned_erms"]
    W3 --> D["按拷贝长度 n 与重叠情况进行多级条件分流"]
    L3 --> D
    D -->|"小块拷贝"| B1["标量 mov 或 SSE/AVX 向量指令直接拷贝返回"]
    D -->|"大块无重叠且支持 ERMS"| B2["64 字节对齐处理后命中核心指令 rep movsb (f3 a4)"]
    D -->|"dst 与 src 重叠"| B3["转入反向拷贝分支 (详见第 59 课)"]
```

把 Windows 与 Linux 的前两跳摆在一起核对一下，你就彻底打通双平台动态链接逆向直觉：

- **Windows MSVC（Visual Studio 调试 `Journey2memcpy.c` 常见路径）**：
  1. `main` 中执行 `call @ILT+xxx(memcpy)`；
  2. 落入 **ILT（Incremental Linking Table）跳板**：一条 5 字节 `e9 xx xx xx xx  jmp memcpy`，专门给增量链接器修改跳转目标用；
  3. 再跳入 **IAT 桩**：`ff 25 xx xx xx xx  jmp QWORD PTR [__imp_memcpy]`，从 PE 导入地址表取出操作系统加载器填好的 `VCRUNTIME140D.dll!memcpy` 真实地址；
  4. 终于进入 `VCRUNTIME140D.dll`（或 Release 下的 `VCRUNTIME140.dll`）里的汇编版 `memcpy`！
- **Linux ELF（本机 `j2m_o0` 实测路径）**：
  1. `journey_memcpy` 中执行 `0x5555555552f5: call 0x555555555050 <memcpy@plt>`；
  2. 落入 **`.plt.sec` 桩代码**（仅两条有效指令）：
     ```asm
     0x555555555050 <memcpy@plt>:     f3 0f 1e fa        endbr64
     0x555555555054 <memcpy@plt+4>:   ff 25 76 2f 00 00  jmp QWORD PTR [rip+0x2f76] ; 查 0x555555557fd0 <memcpy@got.plt>
     ```
  3. 动态链接器 `ld-linux-x86-64.so.2` 在进程启动时已通过 **GNU IFUNC** 检测了本机 CPU 的 `CPUID` 标志位（支持 AVX2 与 ERMS），因此 `.got.plt` 槽位 `0x555555557fd0` 里已经直接写好了 **`0x7ffff7d88a00 <__memcpy_avx_unaligned_erms>`** 的真实地址！
  4. 单步执行完 `jmp QWORD PTR [rip+0x2f76]`，我们正式降落在 `libc.so.6` 的核心汇编函数 **`__memcpy_avx_unaligned_erms`** 入口！

> [!TIP]
> **逆向视角衔接（一）：识别“跳板（Thunk）”能为你省下 50% 的静态分析时间！**
> 在 IDA Pro、Ghidra、x64dbg 或 WinDbg 中看到只包含单条 `jmp QWORD PTR [...]` 或 `jmp <symbol>` 的极短函数，不要试图给它写复杂注释——它就是典型的 **PLT / IAT / ILT 跳板（Thunk）**！在静态分析里只要双击跟进或看它的导入符号名，就能立刻确认调用的是哪个外部库函数；在动态调试中只需再按一两次 `si`/`F11` 即可穿过跳板进入真正实现体。

---

## 三、潜入真实 `libc.so.6` 源码级反汇编：一步步抵达 `rep movsb` 的完整路线图

下面这段汇编**不是手工捏造的玩具示例**，而是我们在本机 GDB 中从真实 `libc.so.6`（`../sysdeps/x86_64/multiarch/memmove-vec-unaligned-erms.S`）现场抓出的、当 `journey_memcpy(g_dst, g_src, 4096)` 实际跑过的**完整指令路线**！我们把它拆解成 5 个逻辑清晰的路段，让你彻底读懂工业级 `memcpy` 的设计智慧。

### 路段 1：入口保存返回值 & 超小块快车道（`+0` 至 `+21`）

进入 `__memcpy_avx_unaligned_erms` 时，寄存器状态为：`RDI = g_dst (0x555555559040)`，`RSI = g_src (0x555555558040)`，`RDX = 0x1000 (4096)`。

```asm
; === 路段 1：备份返回值 + 判断长度是否 <= 64 字节 ===
0x7ffff7d88a00 <+0>:    endbr64
0x7ffff7d88a04 <+4>:    mov    rax, rdi                      ; ★ 第 1 件正事：把原始 dst 锁进 RAX 作返回值！
0x7ffff7d88a07 <+7>:    cmp    rdx, 0x20                     ; n < 32 字节吗？(4096 vs 32 -> 否)
0x7ffff7d88a0b <+11>:   jb     0x7ffff7d88a30 <+48>          ; 若 n < 32，跳去标量/XMM 小块分支（不走 rep movsb）
0x7ffff7d88a0d <+13>:   vmovdqu ymm0, YMMWORD PTR [rsi]      ; ★ 提前把源区前 32 字节 [0..31] 载入 AVX 寄存器 ymm0！
0x7ffff7d88a11 <+17>:   cmp    rdx, 0x40                     ; n > 64 字节吗？(4096 vs 64 -> 是！)
0x7ffff7d88a15 <+21>:   ja     0x7ffff7d88ac0 <+192>         ; ★ 跳转成立！跳往 +192 处理大于 64 字节的中/大块拷贝
```

为什么 `n <= 64` 根本不用 `rep movsb`？看紧跟在后面的 `+27..+46`（当 `32 <= n <= 64` 时执行）你就秒懂了：它只需要再载入最后 32 字节到 `ymm1`（`[rsi + rdx - 0x20]`），然后把 `ymm0` 写到 `[rdi]`、`ymm1` 写到 `[rdi + rdx - 0x20]`——两条写指令允许中间重叠覆盖，总共不到 8 条指令零循环直接收工，比启动 `rep movsb` 微码快得多！

### 路段 2：跨越 ERMS 阈值门槛（`+192` 至 `+199`）

跳到 `+192` 后，函数立刻拿 `RDX`（`0x1000 = 4096`）去和 glibc 启动时探测写入的全局变量 **`__x86_rep_movsb_threshold`** 比较（本机实测该变量值为 **`0x840 = 2112` 字节**）：

```asm
; === 路段 2：判断是否达到 ERMS 硬件加速阈值（本机为 0x840 = 2112 字节） ===
0x7ffff7d88ac0 <+192>:  cmp    rdx, QWORD PTR [rip+0x7a751]  ; 比较 4096 与 __x86_rep_movsb_threshold (2112)
0x7ffff7d88ac7 <+199>:  ja     0x7ffff7d88cc0 <+704>         ; ★ 4096 > 2112，无符号大于成立！直奔 +704 ERMS 快车道！
```

> 也就是说：在 `65` 到 `2112` 字节区间内，glibc 会走下面的 256 位 AVX2 `vmovdqu`/`vmovdqa` 循环；一旦超过 `2112` 字节（且小于非临时存储阈值 `__x86_rep_movsb_stop_threshold = 0x80000 = 512 KB`），就切换给硬件加速的 **`rep movsb`**！

### 路段 3：3 指令无符号重叠检测神技（`+704` 至 `+738`）

抵达 `+704` 后，在放手让正向 `rep movsb` 开跑之前，glibc（由于在现代实现中 `memcpy` 与 `memmove` 共享核心防错路径）做了一道极度精妙的**内存重叠检查**：

```asm
; === 路段 3：检查 dst 与 src 是否发生正向覆盖重叠，以及 ERMS 上限/控制位 ===
0x7ffff7d88cc0 <+704>:  mov    rcx, rdi                      ; rcx = dst (0x555555559040)
0x7ffff7d88cc3 <+707>:  sub    rcx, rsi                      ; ★ rcx = (uintptr_t)(dst - src) = 0x1000
0x7ffff7d88cc6 <+710>:  cmp    rcx, rdx                      ; ★ 无符号比较 (dst - src) < n ? (0x1000 < 0x1000 为假！)
0x7ffff7d88cc9 <+713>:  jb     0x7ffff7d88bf0 <+496>         ; 若 0 <= dst - src < n，说明 dst 落在 [src, src+n) 内，跳去反向拷贝！
0x7ffff7d88ccf <+719>:  mov    r8, rdi                       ; 备份原始 dst 到 r8，留给末尾回写前 64 字节用
0x7ffff7d88cd2 <+722>:  cmp    rdx, QWORD PTR [rip+0x8154f]  ; n >= __x86_rep_movsb_stop_threshold (512 KB) ?
0x7ffff7d88cd9 <+729>:  jae    0x7ffff7d88d20 <+800>         ; 若极大 (>512KB) 则改走非临时流式写 (vmovntdq)，避免冲刷缓存
0x7ffff7d88cdb <+731>:  test   BYTE PTR [rip+0x8153e], 0x1   ; 检测 __x86_string_control Bit 0（本机实测值为 0x00）
0x7ffff7d88ce2 <+738>:  je     0x7ffff7d88c80 <+640>         ; ★ 值为 0，跳转至 +640 的源地址 64 字节对齐 ERMS 路径！
```

暂停 10 秒欣赏一下 **`+704..+713`** 这 4 条指令的数学之美！
假设 `n = 4096`（`0x1000`），三种位置关系用**一次无符号减法 + 一次无符号比较 `jb`** 一网打尽：
1. **情况 1：`dst >= src + n`（不重叠，`dst` 在后）**：本例中 `g_dst = 0x555555559040`，`g_src = 0x555555558040`，`rcx = dst - src = 0x1000`，`0x1000 < 0x1000` 为假 → 正向拷贝安全！
2. **情况 2：`dst < src`（无论是否重叠，`dst` 在前）**：无符号减法发生**下溢回绕**，例如 `dst - src = -0x100 = 0xffffffffffffff00`，在无符号比较 `jb` 眼中它是一个天文数字，必然 `>= n` → 正向拷贝安全！（因为写的是低地址，绝不会提前破坏尚未读取的高地址源数据！）
3. **情况 3：`src <= dst < src + n`（危险重叠！）**：`0 <= dst - src < n`，无符号 `jb` **立刻命中跳转**，改走反向拷贝分支（具体展开留待第 59 课深入剖析）！

### 路段 4 & 路段 5：64 字节缓存行对齐序言 → 命中 `rep movsb` → 头部回写收工（`+640` 至 `+692`）

跳到 `+640` 后，终极目标终于赫然出现在眼前：

```asm
; === 路段 4：预加载 [32..63] + 将 RSI/RDI 推进到 64 字节对齐边界 ===
0x7ffff7d88c80 <+640>:  vmovdqu ymm1, YMMWORD PTR [rsi+0x20] ; ★ 预加载源区第 32..63 字节到 ymm1（至此 [0..63] 已全在 ymm0/ymm1！）
0x7ffff7d88c85 <+645>:  test   ecx, 0xe00                    ; 检查 dst-src 偏移是否会触发 4KB 别名冲突（本例 ecx=0x1000，0x1000 & 0xe00 == 0）
0x7ffff7d88c8b <+651>:  jne    0x7ffff7d88cf2 <+754>         ; 不跳转，继续向下
0x7ffff7d88c8d <+653>:  mov    r9, rcx                       ; r9 = dst - src = 0x1000
0x7ffff7d88c90 <+656>:  lea    rcx, [rsi+rdx*1-0x1]          ; rcx = g_src + 4096 - 1 = 0x55555555903f (源区末字节地址)
0x7ffff7d88c95 <+661>:  or     rsi, 0x3f                     ; ★ 位运算妙招：把 rsi 低 6 位全置 1 -> 0x55555555807f (对齐边界前 1 字节)
0x7ffff7d88c99 <+665>:  lea    rdi, [rsi+r9*1+0x1]           ; rdi = (0x55555555807f + 0x1000) + 1 = 0x555555559080 (g_dst + 64!)
0x7ffff7d88c9e <+670>:  sub    rcx, rsi                      ; ★ rcx = 0x55555555903f - 0x55555555807f = 0xfc0 (4032 字节!)
0x7ffff7d88ca1 <+673>:  inc    rsi                           ; rsi = 0x555555558080 (g_src + 64，严格 64 字节对齐!)

; === 路段 5：★ 圣杯指令！硬件加速搬运剩余 4032 字节，再把前 64 字节写回头部 ===
0x7ffff7d88ca4 <+676>:  rep movs BYTE PTR es:[rdi], BYTE PTR ds:[rsi] ; ★★ 机器码 f3 a4！核心主角登场！
0x7ffff7d88ca6 <+678>:  vmovdqu YMMWORD PTR [r8], ymm0       ; 把早已存好的前 32 字节 (DE AD BE EF ...) 写入 g_dst[0..31]
0x7ffff7d88cab <+683>:  vmovdqu YMMWORD PTR [r8+0x20], ymm1  ; 把早已存好的 32..63 字节写入 g_dst[32..63]
0x7ffff7d88cb1 <+689>:  vzeroupper                           ; 清零 YMM 高 128 位，避免 AVX-SSE 切换惩罚
0x7ffff7d88cb4 <+692>:  ret                                  ; 返回！RAX 仍稳稳保持着入口备份的 g_dst (0x555555559040)！
```

用一张精确对齐的 **ASCII 内存分区图** 一眼看懂这段 4096 字节是如何被 glibc 拆分协作搬运的：

```text
g_src (4096 字节，0x555555558040 .. 0x55555555903f):
+----------------------------+----------------------------+--------------------------------------------+
| [0 .. 31] (32B)            | [32 .. 63] (32B)           | [64 .. 4095] (4032B = 0xfc0 字节)          |
| 首部特征: DE AD BE EF ...  | 其余全 0                   | 起始: 11 22 33 44 55 66 77 88 ... CA FE BA BE |
+-------------+--------------+-------------+--------------+----------------------+---------------------+
              |                            |                                     |
   (+13) vmovdqu ymm0           (+640) vmovdqu ymm1                   (+676) rep movsb (f3 a4)
   先暂存进寄存器 ymm0          先暂存进寄存器 ymm1                   RSI=..8080 -> RDI=..9080, RCX=0xfc0
              |                            |                          ★ 先把后 4032 字节全搬完！
              v                            v                                     v
+----------------------------+----------------------------+--------------------------------------------+
| (+678) vmovdqu [r8], ymm0  | (+683) vmovdqu [r8+0x20]   | [64 .. 4095] 已由 rep movsb 全部就位！      |
| ★ 最后才补写头部 64B！      |                            |                                            |
+----------------------------+----------------------------+--------------------------------------------+
g_dst (4096 字节，0x555555559040 .. 0x55555555a03f)        RAX = R8 = 0x555555559040 (原值返给调用者)
```

---

## 四、GDB 实战单步追踪实录：亲眼见证 `rep movsb` 的单步陷阱与状态演化

光看静态反汇编还不够过瘾！下面我们把整个 **GDB 实战追踪命令** 与在本机 `j2m_o0` 上采集到的**真实运行输出**完整呈现出来，你可以在自己的 Linux 终端里原样复现每一步。

### 1. 可复现 GDB 交互/批处理命令

```bash
gdb -q ./j2m_o0
```

在 GDB 提示符下依次输入：

```gdb
set disassembly-flavor intel
# 1. 停在 journey_memcpy 中 call memcpy@plt 处
b *journey_memcpy+42
run
i r rdi rsi rdx rax rip eflags

# 2. 单步穿过 memcpy@plt (2 次 si) 与 .got.plt 间接跳转 (第 3 次 si)，进入 libc
si
x/2i $rip
si
si
x/8i $rip

# 3. 结合反汇编在 rep movsb (偏移 +676) 处下断点并直接运行到它面前
b *(__memcpy_avx_unaligned_erms+676)
continue

# 4. 观察执行 rep movsb 前 (Iter 0) 的寄存器与内存
x/5i $rip
i r rax rcx rdx rsi rdi r8 rip eflags
x/8bx $rsi
x/8bx $rdi

# 5. ★ 核心实验：对 rep movsb 连续执行两次 si，观察 RIP、RCX、RSI、RDI 与目的内存！
si
i r rcx rsi rdi rip eflags
x/8bx 0x555555559080

si
i r rcx rsi rdi rip eflags
x/8bx 0x555555559080

# 6. 删除 rep movsb 上的断点，并用 until 一键跑完剩余 4030 次迭代！
delete 2
until *(__memcpy_avx_unaligned_erms+678)
i r rax rcx rsi rdi rip eflags
x/8bx 0x555555559040        # 查看 g_dst[0..7]：此时头部还没回写！
x/8bx 0x555555559080        # 查看 g_dst[64..71]：已全部搬完！
x/8bx 0x55555555a038        # 查看 g_dst[4088..4095]：尾部 CA FE BA BE 已就位！

# 7. 单步走过两条 vmovdqu 头部回写，见证 DE AD BE EF 出现，然后返回 journey_memcpy
si
si
x/8bx 0x555555559040
si
si
i r rax rip
```

### 2. 实测 GDB 输出关键片段精选（逐阶段核对！）

**阶段 A：停在 `rep movsb` 面前（Iter 0，一字节都还没搬）**

```text
=> 0x7ffff7d88ca4 <__memcpy_avx_unaligned_erms+676>: rep movs BYTE PTR es:[rdi],BYTE PTR ds:[rsi]
rax    0x555555559040   ; 原始 g_dst，稳妥备份
rcx    0xfc0            ; 剩余迭代次数 = 4032 (4096 - 64)
rsi    0x555555558080   ; g_src + 64 (64 字节对齐)
rdi    0x555555559080   ; g_dst + 64 (64 字节对齐)
r8     0x555555559040   ; 原始 g_dst，待会儿给 vmovdqu 写头部用
rip    0x7ffff7d88ca4
eflags 0x212 [ AF IF ]  ; ★ 注意：DF=0 (无 DF 标志显示)

0x555555558080 <g_src+64>:  0x11  0x22  0x33  0x44  0x55  0x66  0x77  0x88
0x555555559080 <g_dst+64>:  0x00  0x00  0x00  0x00  0x00  0x00  0x00  0x00
```

**阶段 B：敲下第 1 次 `si` 与第 2 次 `si` 后（揭晓第 57 课第 4 个预测！）**

```text
=== 第 1 次 si 后 (Iter 1) ===
rcx    0xfbf            ; ★ 4032 -> 4031，精确减 1！
rsi    0x555555558081   ; ★ +1！
rdi    0x555555559081   ; ★ +1！
rip    0x7ffff7d88ca4   ; ★ RIP 纹丝不动！仍指着同一条 rep movsb！
eflags 0x212 [ AF IF ]  ; ★ eflags 丝毫未变！
0x555555559080 <g_dst+64>:  0x11  0x00  0x00  0x00  0x00  0x00  0x00  0x00  <-- 仅搬了 0x11！

=== 第 2 次 si 后 (Iter 2) ===
rcx    0xfbe            ; ★ 4031 -> 4030，又减 1！
rsi    0x555555558082   ; ★ 再 +1！
rdi    0x555555559082   ; ★ 再 +1！
rip    0x7ffff7d88ca4   ; ★ RIP 依然停留在 0x7ffff7d88ca4！
eflags 0x212 [ AF IF ]  ; ★ eflags 依然纹丝不动！
0x555555559080 <g_dst+64>:  0x11  0x22  0x00  0x00  0x00  0x00  0x00  0x00  <-- 第 2 字节 0x22 到位！
```

**阶段 C：`until *0x7ffff7d88ca6` 一次性跑完剩余 4030 字节 + 头部回写 + 返回**

```text
=== rep movsb 全部结束瞬间 (RIP 首次推进到 +678) ===
=> 0x7ffff7d88ca6 <__memcpy_avx_unaligned_erms+678>: vmovdqu YMMWORD PTR [r8],ymm0
rax    0x555555559040   ; 仍是原始 g_dst！
rcx    0x0              ; ★ 计数器归零！
rsi    0x555555559040   ; 0x555555558080 + 0xfc0 = g_src + 4096（已越过源区末尾）
rdi    0x55555555a040   ; 0x555555559080 + 0xfc0 = g_dst + 4096（已越过目的区末尾）
eflags 0x212 [ AF IF ]  ; ★ 跑完 4032 轮后，ZF 依然为 0，整个 eflags 一个比特都没动！

0x555555559040 <g_dst>:       0x00  0x00  0x00  0x00  0x00  0x00  0x00  0x00  <-- 头部尚未回写！
0x555555559080 <g_dst+64>:    0x11  0x22  0x33  0x44  0x55  0x66  0x77  0x88  <-- 中段全到位！
0x55555555a038 <g_dst+4088>:  0x00  0x00  0x00  0x00  0xca  0xfe  0xba  0xbe  <-- 尾部全到位！

=== 执行完两句 vmovdqu 头部回写后 ===
0x555555559040 <g_dst>:       0xde  0xad  0xbe  0xef  0x00  0x00  0x00  0x00  <-- 首部 DE AD BE EF 完美落袋！

=== 执行完 vzeroupper; ret 回到 journey_memcpy 后 ===
=> 0x5555555552fa <journey_memcpy+47>: leave
rax    0x555555559040   ; ★ 返回值精确等于 g_dst！
```

> [!WARNING]
> **调试器实战大坑：千万不要对着大块 `rep movs` 狂按 `si` / `F11`！**
> x86-64 硬件设计规定：`REP` 串指令是**可中断的（Interruptible）**——每执行完一轮拷贝，CPU 就会检查外部中断和单步陷阱标志 `TF`。因此，在 GDB（`si`）、WinDbg（`t`）、Visual Studio（`F11`）或 x64dbg（`F7`）里对着一条 `RCX = 4032` 的 `rep movsb` 做 Step Into，**你按一下它只搬 1 个字节，`RIP` 根本不会往下走**！如果你试图用 `si` 走完 1 MB 拷贝，手指按断都走不出去！
>
> **正确脱身姿势**：
> - **GDB**：先删掉当前 `rep movsb` 处的断点（否则断点仍会每轮命中！），再执行 **`until *<下一条指令地址>`**，或在无断点时直接用 **`ni`**（注意部分 GDB 版本 `ni` 仍会步进单轮，最稳妥永远是 `tbreak *<下一条地址>; continue` 或 `until *<下一条地址>`）；
> - **Visual Studio / x64dbg / WinDbg**：直接把光标点到 `rep movs` **正下方那一条指令**，使用 **Run to Cursor（`Ctrl+F10` / `F4`）** 或 **Step Over（`F10` / `F8` / `p`）** 一键跨过整轮循环！

---

## 五、现代微架构揭秘：为什么标准库偏爱 `rep movsb` 而不是 `rep movsq`？（ERMS & FSRM）

读完上面的真实 `libc.so.6` 反汇编，敏锐的你一定会冒出一个绝妙的问题：
> “老师，明明一次搬 8 字节的 `rep movsq` 看起来比一次搬 1 字节的 `rep movsb` 快 8 倍，为什么不管是 Linux `glibc` 还是 Windows `VCRUNTIME140.dll`，在拷贝几千字节的大块内存时反而都写 **`rep movsb`**，根本不写 `rep movsq` 呢？”

这个问题堪称 x86-64 现代体系结构最经典的一次“历史大反转”：

1. **老式 x86 时代（2012 年之前）**：早期的 `rep movsb` 确实老老实实逐字节搬运，吞吐量很低；所以老代码必须把总字节数除以 8 先用 `rep movsq`（或 `rep movsd`）搬主干，再用 `and ecx, 7` 搭配 `rep movsb` 扫尾——代码又臭又长。
2. **ERMS 时代（Enhanced REP MOVSB/STOSB，Intel Ivy Bridge 2012+ 及现代 AMD Zen）**：
   - Intel 和 AMD 在 CPU 硬件微码里给 **`rep movsb`（与 `rep stosb`）** 开了超级外挂！
   - 当 CPU 检测支持 `CPUID.(EAX=07H, ECX=0H):EBX[bit 9] == 1`（即 **ERMS**）且拷贝长度较大、内存类型正常（Write-Back）时，**CPU 内部硬件会自动把 `rep movsb` 翻译成 32 字节或 64 字节整缓存行（Cache Line）宽度的内部高速流水线搬运**，甚至支持无读分配写（No-RFO）优化！
   - 反观 `rep movsd` / `rep movsq`，不仅还要自己写对齐和余数扫尾逻辑，而且硬件优化通道往往优先甚至专门围绕 `rep movsb` 打造！因此现代工业级 `memcpy`（无论是 Linux `glibc` 还是 Windows `VCRUNTIME140.dll`）在大块路径下几乎清一色选用简洁优雅的 **`rep movsb`**！
3. **FSRM 时代（Fast Short REP MOVSB，Intel Ice Lake 2019+ 及 AMD Zen 3+）**：
   - 进一步把原本只在大块（> 2 KB）才划算的 `rep movsb` 启动延迟压缩到极低，让 1–128 字节短拷贝也能享受硬件微码加速！

| 对比维度 | 传统手工拆分（`rep movsq` + 扫尾 `rep movsb`） | 现代 ERMS/FSRM 方案（对齐预热 + `rep movsb`） |
| :--- | :--- | :--- |
| **代码体积与分支数** | 较繁琐（需要右移算 `n/8`、取余算 `n%8`、两次 `rep`） | 极其精简（单条 2 字节 `f3 a4` 覆盖任意余数长度） |
| **硬件实际数据通路宽度** | 最多 8 字节/轮（受制于架构指令粒度） | CPU 内部自动放大至 **32 / 64 字节整缓存行** 吞吐！ |
| **典型出没位置** | 早期编译器（如老版 MSVC / GCC `-Os` 固定大小结构体） | 现代 `glibc`、`VCRUNTIME140.dll`、Linux/Windows 内核 |

> [!TIP]
> **逆向视角衔接（二）：遇到极其复杂的 `memcpy` / `memmove` 函数，怎样一秒认出它并停止浪费时间？**
> 实战逆向剥离了符号表（Stripped Binary）的静态链接程序（如 Go/Rust/C 静态二进制或嵌入式固件）时，你常常会碰到一个长达数百行、满屏 `cmp rdx, 0x20`、`vmovdqu`/`movups`、尾部藏着一条 `rep movsb` 并且入口第一句是 `mov rax, rdi`（或 Windows 下 `mov rax, rcx`）的庞大函数。
> **识别指纹三连击**：
> 1. 入口备份第 1 参数到 `RAX`；
> 2. 开头紧接 `cmp len, 0x10 / 0x20 / 0x40` 多级长度瀑布分流；
> 3. 深处藏有 `(dst - src) < n` 重叠检测与 `rep movsb` + `vzeroupper`。
> 一旦命中这三个指纹，直接在 IDA/Ghidra 里按 `N` 把它重命名为 **`memcpy_or_memmove`** 然后果断跳过，把宝贵精力留给真正的业务逻辑或加密算法！

### 下集预告：第 59 课（`Journey2memcpy.c Explanation 2`）将带我们看什么？

本课我们走完了从 `main()` → 跳板 → 真实库函数 → 阈值分流 → **无重叠正向 `rep movsb`** → 头部回写并安全返回 `g_dst` 的主干大旅程。但在路段 3 的 **`0x7ffff7d88cc9: jb +496`** 处，我们故意埋下了一个悬念：
- 如果源区域与目的区域**真的重叠了**（例如 `dst = src + 16`），或者遇到更刁钻的拷贝边界条件、`DF = 1` 反向搬运，以及 `memcpy` 与 `memmove` 的深层区别，汇编层面又会发生什么？
这正是我们下一课——**第 59 课（`Journey2memcpy.c Explanation 2`，8:02）** 要继续收尾深挖的精彩内容！

---

## 课后动手小练习

### 练习 1：破解无符号重叠检测的 4 条经典汇编

回顾本课从真实 `libc.so.6` 提取出的重叠检测片段（`RDI = dst`，`RSI = src`，`RDX = n`）：

```asm
    mov    rcx, rdi          ; rcx = dst
    sub    rcx, rsi          ; rcx = dst - src (64 位无符号减法)
    cmp    rcx, rdx          ; 比较 rcx 与 n
    jb     backward_copy     ; 若 CF == 1 (无符号 rcx < n)，跳转到反向拷贝！
```

请逐一计算以下 3 组调用参数下，执行 `sub rcx, rsi` 后 `RCX` 的 64 位十六进制值，以及 `jb backward_copy` **是否会跳转**（并说明理由）：
1. `dst = 0x1000`, `src = 0x2000`, `n = 0x200`（不重叠，`dst` 在低地址）
2. `dst = 0x1080`, `src = 0x1000`, `n = 0x200`（重叠，`dst` 在高地址）
3. `dst = 0x1000`, `src = 0x1080`, `n = 0x200`（重叠，但 `dst` 在低地址）

<details><summary>点击查看参考答案与解析</summary>

1. **`dst = 0x1000, src = 0x2000, n = 0x200`**：
   - `RCX = 0x1000 - 0x2000 = 0xfffffffffffff000`（64 位无符号下溢回绕）；
   - 无符号比较 `0xfffffffffffff000 < 0x200` 为**假** → **`jb` 不跳转**，走正向拷贝（两区间完全不相交，绝对安全）。

2. **`dst = 0x1080, src = 0x1000, n = 0x200`**：
   - `RCX = 0x1080 - 0x1000 = 0x0000000000000080`；
   - 无符号比较 `0x80 < 0x200` 为**真** → **`jb` 跳转至 `backward_copy`**！因为 `[0x1080..0x11ff]` 尚未读完就会被正向写入覆盖，必须从高地址往低地址反向拷贝！

3. **`dst = 0x1000, src = 0x1080, n = 0x200`**：
   - `RCX = 0x1000 - 0x1080 = 0xffffffffffffff80`（再次无符号下溢回绕）；
   - 无符号比较 `0xffffffffffffff80 < 0x200` 为**假** → **`jb` 不跳转**，直接走正向拷贝！
   - **关键洞察**：虽然两块内存确实重叠了 `[0x1080..0x11ff]`，但因为 `dst < src`，正向拷贝每次写的是 `dst + i`（比当前读取位置 `src + i` 低 `0x80` 字节），写入的字节都是**早就读完的旧位置**，绝不会污染尚未读取的源字节！这正是无符号减法回绕检测的绝妙之处：**它精准筛选出唯一真正危险的 `0 <= dst - src < n` 场景**！

</details>

---

### 练习 2：读懂 64 字节对齐位运算，手算 `rep movsb` 的实际迭代次数

回顾路段 4 中 `libc.so.6` 在执行 `rep movsb` 之前的 5 条精妙对齐代码：

```asm
    lea    rcx, [rsi + rdx*1 - 1]   ; 1) rcx = src 最后一个字节的地址
    or     rsi, 0x3f                ; 2) rsi 低 6 位置 1（向上贴近 64B 边界减 1）
    lea    rdi, [rsi + r9*1 + 1]    ; 3) r9 = dst - src，算出对齐后的新 rdi
    sub    rcx, rsi                 ; 4) rcx = 剩余待拷贝字节数
    inc    rsi                      ; 5) rsi 正式迈入 64B 对齐边界！
```

假设本次调用传入的是一个**未对齐**地址：`src = 0x1005`，`dst = 0x3005`（故 `r9 = dst - src = 0x2000`），总长度 `rdx = 0x1000`（4096 字节）。
请一步步算出执行到 `rep movsb` 前一瞬间的 **`RSI`、`RDI`、`RCX`**，并核对“前段已缓存字节 + `rep movsb` 拷贝字节”是否刚好覆盖完整 4096 字节（允许头部与 `rep movsb` 在 `[0..63]` 内有安全重叠写）！

<details><summary>点击查看参考答案与解析</summary>

逐行手算：
1. `rcx = 0x1005 + 0x1000 - 1 = 0x2004`（源区最后一个字节的地址）；
2. `rsi = 0x1005 | 0x3f = 0x103f`（因为 `0x05 | 0x3f = 0x3f`）；
3. `rdi = 0x103f + 0x2000 + 1 = 0x3040`（`0x3040` 恰好是 64 字节对齐边界！）；
4. `rcx = 0x2004 - 0x103f = 0x0fc5`（十进制 **4037** 字节）；
5. `rsi = 0x103f + 1 = 0x1040`（`0x1040` 恰好是 64 字节对齐边界！）。

**覆盖完整性核对**：
- `rep movsb` 负责搬运的源地址范围：`[0x1040 .. 0x1040 + 0xfc5 - 1] = [0x1040 .. 0x2004]`（共 4037 字节，直达末尾！）；
- 事先载入 `ymm0`/`ymm1`、最后写回的源地址范围：`[0x1005 .. 0x1005 + 63] = [0x1005 .. 0x1044]`（共 64 字节）；
- 两段在 `[0x1040 .. 0x1044]` 处优雅地重叠了 5 个字节，合起来无缝覆盖了整个 `[0x1005 .. 0x2004]` 共 4096 字节，同时彻底消除了分支判断！

</details>

---

### 练习 3：动手改写 `Journey2memcpy.c` 验证 glibc 阈值分流

基于第 57 课的 `Journey2memcpy.c`，在本地修改 `dyn_len` 分别测试两个数值：**`dyn_len = 512`** 与 **`dyn_len = 4096`**，用 GDB 单步进入 `__memcpy_avx_unaligned_erms` 并回答：
1. 当 `dyn_len = 512` 时，执行到 `cmp rdx, [__x86_rep_movsb_threshold]`（`+192`）后，程序还会跳向 `rep movsb` 吗？如果不会，它实际使用了哪一类指令完成 512 字节拷贝？
2. 为什么这解释了你在真实逆向中“明明调用了 `memcpy`，有时能断在 `rep movsb` 上，有时却根本断不到”的常见现象？

<details><summary>点击查看参考答案与解析</summary>

1. **`dyn_len = 512`（`0x200`）时的执行路径**：
   - 因为 `512 < 2112`（`0x200 < 0x840`），`+199` 处的 `ja` **不跳转**！
   - 程序落入 `+205`（`cmp rdx, 0x100` → `512 > 256` 跳向 `+309`），经过重叠检查与对齐准备后，进入 **`+416..+465` 的 128 字节/轮 AVX2 向量循环**（4 条 `vmovdqu ymm1..ymm4` 读 + 4 条 `vmovdqa` 写），**全程根本不会执行 `rep movsb`！**

2. **逆向实战启示**：
   - 现代标准库（`glibc` 与 `VCRUNTIME140.dll`）都是**长度敏感的多策略调度器**：小块靠标量/向量无循环展开，中块靠 SSE/AVX 循环，大块（超过 ERMS 阈值）才交给 `rep movsb`，超大块（超过 L2/L3 非临时阈值）还会切换到 `vmovntdq` 流式写！
   - 因此，在动态调试或编写 Frida/GDB Hook 时，**不要盲目只在 `rep movsb` 一处下断点来监控所有内存拷贝**——想捕获任意长度的 `memcpy`，应当把断点下在函数入口（如 `memcpy@plt` 或 `VCRUNTIME140!memcpy`）！

</details>

<!-- NEXT_STEP_NAV_START -->
---

> ⬅️ 上一课：[REP MOVS 串传送指令详解与 Journey2memcpy.c 导学](./57-cool-instructions-rep-movs-journey2memcpy-c-intro-architec.md) ｜ 📖 [本课目录](./README.md) ｜ ➡️ 下一课：[炫酷指令 `REP MOVS` 深度收束——`Journey2memcpy.c` 进…](./59-cool-instructions-rep-movs-journey2memcpy-c-explanation-2.md)
