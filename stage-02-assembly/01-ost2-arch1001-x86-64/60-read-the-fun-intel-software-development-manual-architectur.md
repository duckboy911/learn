# 第 60 课：授人以渔——手把手精读 Intel 软件开发者手册（Read The Fun (Intel Software Development) Manual! - Architecture 1001: x86-64 Assembly）

> 📍 **当前位置**：[首页](../../README.md) › [🧭 通关向导](../../LEARNING-PATH.md) › [阶段 2](../README.md) › [2.1 x86-64 汇编主课（OST2 Arch1001）](./README.md) › 第 60 / 69 课

> | 项目 | 内容 |
> | :--- | :--- |
> | **所属阶段** | [阶段 2：汇编入门（x86-64 主线 & ARM 选修）](../README.md) |
> | **所属课程** | [2.1 x86-64 汇编主课 — OST2 Architecture 1001](./README.md)（第 60 / 69 课） |
> | **原视频 / 课程直达** | [YouTube 第 60 课原视频](https://www.youtube.com/watch?v=M9nonbu7tHA&list=PLUFkSN0XLZ-m9B0DhHjkXd8foIMuZO1Gd&index=60) ｜ [OST2 官网免费课程页（无广告+测验）](https://ost2.fyi/Arch1001) |
> | **时长 / 章节范围** | `36:31`（核心方法论大课：Intel SDM 四卷导航、Volume 2 指令表精读、x86-64 机器码编码结构与陌生指令自查工作流） |
> | **前置知识** | 第 03–59 课全部核心指令（寄存器、栈帧、调用约定、控制流、位运算、移位、乘除、`REP STOS` / `REP MOVS`） |
> | **资料溯源与严谨度标注** | 基于本集原视频元数据与对应核心逆向技术原理编写，原样本逐帧细节与偏移请对照原视频；本文手册规则对照官方 *Intel® 64 and IA-32 Architectures Software Developer's Manual (SDM)* Volume 1 & Volume 2 编写，全部实验源码、机器码字节验证、Intel/AT&T 双语法反汇编与 GDB 单步快照均在 Linux x86-64（GCC 13.3 + GNU Binutils 2.42 + GDB 15）环境下实测采集。 |

## 本节学习目标

完成本课学习与实操复现后，你应当能够独立做到以下 5 点：

1. **掌握 Intel SDM 四卷架构地图与高效检索策略**：准确说出 Intel SDM Volume 1–4 各自负责的知识疆域，知道遇到陌生汇编指令、标志位疑惑或系统异常时该直奔哪一卷、哪一章（或借助 `felixcloutier.com/x86/` 在线镜像秒查）。
2. **完全读懂 Volume 2 指令条目的 8 大标准板块**：彻底破译指令总表里的“黑话”——`r/m64`、`imm32`、`rel8`、`REX.W`、`/r`、`/0`–`/7`、`+rd`、`Op/En (MR/RM/MI/OI)`、`64-Bit Mode`、`Operation` 伪代码以及 `Flags Affected`（含 `Undefined` 陷阱）。
3. **打通“汇编指令 ↔ 机器码字节”的编码底层**：理解 x86-64 指令字节布局（`Legacy Prefix | REX | Opcode | ModR/M | SIB | Disp | Imm`），能够手算拆解 `48 89 e5`、`49 01 d8`、`8b 44 b7 10`、`40 0f 94 c7` 等真实机器码。
4. **熟练运用 RTFM 四步法独立拿下任意陌生指令**：在没有任何教程提示的前提下，仅靠 Intel SDM 与 10 行本地 C/GDB 实验，5 分钟内彻底吃透 `MOVSXD`、`CMOVcc`、`BSF`、`LOCK CMPXCHG` 等逆向高频陌生指令。
5. **规避四大经典 Intel SDM 误读深坑**：包括 32 位写操作（含条件不满足时的 `CMOVcc`）隐式清零高 32 位、空 REX 前缀 `0x40` 把 `BH` 切换为 `DIL`、隐藏操作数（如 `CMPXCHG` 暗中读取/覆写 `EAX`）以及 AT&T 与 Intel 语法查表方向颠倒陷阱。

## 核心英文术语对照表

| 英文术语 | 中文含义 | 本课核心理解 |
| :--- | :--- | :--- |
| **Intel SDM (Software Developer's Manual)** | Intel 软件开发者手册 | x86/x86-64 架构的终极权威圣经，共分 4 卷（合集近 5000 页），任何反汇编疑难的最终仲裁者 |
| **RTFM ("Read The Fun Manual")** | 善读官方文档（课程幽默化表述） | OST2 Arch1001 的核心自学习惯：不必死记上千条指令，但必须拥有 2 分钟内精准查阅权威手册的能力 |
| **Opcode** | 操作码 | 机器码中决定“执行什么操作”的核心字节（1–3 字节），常与前缀和 ModR/M 扩展位共同唯一确定一条指令 |
| **REX Prefix (`0x40`–`0x4F`)** | 64 位寄存器扩展前缀 | x86-64 专属单字节前缀 `0100 W R X B`：`W=1` 启用 64 位操作数，`R/X/B` 扩展访问 `R8–R15`，纯 `0x40` 解锁 `SPL/BPL/SIL/DIL` |
| **ModR/M Byte** | 寻址模式/寄存器/内存字节 | 紧跟 Opcode 的 1 字节（`Mod 2b \| Reg 3b \| R/M 3b`），用于编码寄存器操作数、内存寻址方式，或充当 `/0`–`/7` 操作码扩展 |
| **SIB Byte (Scale-Index-Base)** | 比例-变址-基址字节 | 当 ModR/M 的 `R/M=100` 时紧跟的 1 字节（`Scale 2b \| Index 3b \| Base 3b`），实现 `[base + index*scale + disp]` 复杂寻址 |
| **Op/En (Operand Encoding)** | 操作数编码表 | Intel SDM 中连接指令总表与底层比特位的桥梁（如 `MR`、`RM`、`MI`、`OI`），指明每个操作数藏在 ModR/M 还是立即数字段中 |
| **`r/m64` / `imm32` / `rel32`** | 寄存器或内存 / 立即数 / 相对偏移 | SDM 标准操作数记号：`r/m64` 表示 64 位寄存器或内存；`imm32` 为 32 位常量；`rel32` 为相对下条 `RIP` 的 32 位有符号偏移 |
| **Opcode Extension (`/0`–`/7`)** | 操作码扩展斜杠记号 | 多个指令共用同一 Opcode（如 `0x83`）时，借用 ModR/M 中间 3 位 `Reg` 区分具体指令（`/0=ADD`、`/5=SUB`、`/7=CMP`） |
| **Operation Pseudocode** | 操作伪代码段 | SDM 每条指令最核心的权威定义，用类伪代码逐行写出 CPU 硬件对寄存器、内存、符号/零扩展的全部精确动作 |
| **Implicit Operand** | 隐式操作数 | 汇编文本或机器码中不显式写出、但硬件暗中读写的关键寄存器（如 `CMPXCHG` 隐式使用 `AL/AX/EAX/RAX`，`MUL` 使用 `RDX:RAX`） |
| **Undefined Flag** | 未定义标志位 | Intel SDM 在 `Flags Affected` 中标为 `Undefined` 的标志位，不同代 CPU 结果可能不一致，逆向时切忌依赖其值 |

---

## 一、为什么这节 36 分钟的“读手册大课”是逆向入门的分水岭？

回顾从第 01 课走到第 59 课的旅程，我们通过精讲不到 30 条核心指令（`MOV`、`LEA`、`PUSH`/`POP`、`ADD`/`SUB`、`CALL`/`RET`、`CMP`/`TEST`/`Jcc`、`AND`/`OR`/`XOR`、`SHL`/`SHR`/`SAR`、`MUL`/`IMUL`/`DIV`/`IDIV`、`REP STOS`/`REP MOVS`），就已经能读懂日常程序里 **85%–90%** 的汇编代码。

但真实世界的逆向工程（包括接下来第 65–69 课的经典实战 **CMU Binary Bomb Lab**，以及未来的恶意软件分析、漏洞挖掘、游戏反作弊对抗）绝不会只停留在你背过的这 30 条指令上！x86-64 指令集历经四十余年演进，指令条目早已突破上千条：你随时会撞见 `MOVSXD`、`CDQE`、`CMOVGE`、`BSF`、`TZCNT`、`BT`/`BTS`、`ROL`/`ROR`、`XCHG`、`LOCK CMPXCHG`、`RDTSC`、`CPUID`、`SYSCALL`、`ENDBR64`……

此时，普通初学者与专业逆向工程师的分水岭就出现了：
- **初级做法**：遇到不认识的指令，盲目去搜索引擎找零散博客，结果博客漏写了“32 位写操作会清零高 32 位”或者“这个指令隐式改写 `EAX`”，导致整段逆向逻辑全部推反！
- **专业做法（RTFM）**：30 秒打开权威的 **Intel® 64 and IA-32 Architectures Software Developer's Manual（简称 Intel SDM）**，直奔对应词条，核对 **Op/En → Operation 伪代码 → Flags Affected → Exceptions**，一锤定音！

### Intel SDM 四卷全景地图：去哪找、看哪卷？

Intel 官方将整套手册拆分为 **4 卷（也可下载单个近 5000 页的 Combined Volumes 1–4 合并 PDF，检索极快）**，下载入口在 Intel 官网搜索 `Intel 64 and IA-32 Architectures Software Developer Manuals`；平时为了极速按指令名检索，逆向圈也极常用自动同步提取自官方 PDF 的在线镜像站 **`https://www.felixcloutier.com/x86/`**（注意：该站只含 Volume 2 的指令词条，系统架构与编码总章仍需看原版 PDF）。

| 卷号 | 英文原名 | 中文定位 | 逆向工程师何时翻它？ |
| :--- | :--- | :--- | :--- |
| **Volume 1** | *Basic Architecture* | **基础架构篇** | 查通用寄存器别名（`RAX/EAX/AX/AH/AL`）、`RFLAGS` 每一位定义（如第 10 位 `DF`、第 8 位 `TF`）、小端字节序、SIMD/SSE/AVX 寄存器模型与内存寻址基础 |
| **Volume 2 (2A–2D)** | *Instruction Set Reference, A–Z* | **指令集百科全书（本课绝对主角！）** | **日常 95% 时间都在翻这一卷！** 重点包含 **Chapter 2（Instruction Format 指令编码规则）**、**Chapter 3–5（按 A–Z 字母表排列的全部指令权威条目）** 及附录 Opcode Map |
| **Volume 3 (3A–3D)** | *System Programming Guide* | **系统编程指南** | 查内核态特权指令、分段与分页（CR3/PML4）、中断描述符表（IDT）、硬件调试寄存器（DR0–DR7，硬件断点原理！）、虚拟化（VT-x）与安全特性（SMEP/SMAP/CET） |
| **Volume 4** | *Model-Specific Registers (MSRs)* | **型号专属寄存器列表** | 查 `RDMSR`/`WRMSR` 访问的底层硬件寄存器（如 `IA32_LSTAR` 系统调用入口、`IA32_EFER` 长模式控制位），驱动逆向与 Rootkit 分析必备 |

> [!TIP]
> **逆向视角衔接（别忘了 AMD64 手册作为交叉印证）**
> 记住：64 位 x86 架构（`x86-64` / `AMD64`）最初是由 AMD 发明的！虽然 Intel SDM 与 AMD64 Architecture Programmer's Manual 在绝大多数指令上高度兼容，但遇到极少数细微差异（例如 `SYSCALL`/`SYSRET` 边界条件、部分 `BSF` 硬件未定义行为或 `AMD-V` vs `Intel VT-x`）时，两本手册交叉对照能让你彻底杜绝盲区。

---

## 二、解剖 Intel SDM Volume 2 指令词条的 8 大标准板块

当你翻开 Volume 2 查任意一条指令（比如 `MOV`、`ADD`、`IMUL`、`CMOVcc`、`CMPXCHG`）时，每一页都遵循高度规范化的工业级排版。下面这张流程图汇总了我们推荐的 **RTFM 高效查表四步流** 与手册 8 大板块的对应关系：

```mermaid
flowchart LR
    Meet["反汇编遇到陌生指令"] --> Step1["1. 核对语法: AT&T 须先转为 Intel 顺序 DEST, SRC"]
    Step1 --> Step2["2. 查 Instruction Summary 表与 Op/En"]
    Step2 --> Check1["确认操作数宽度 r/m64 与 64-Bit Mode 有效性"]
    Step2 --> Step3["3. 精读 Operation 伪代码与 Description"]
    Step3 --> Check2["揪出隐式操作数与 32 位自动零扩展规则"]
    Step3 --> Step4["4. 核对 Flags Affected 与 Exceptions"]
    Step4 --> Check3["辨别 Modified / Cleared / Unchanged / Undefined"]
    Check3 --> Verify["5. 必要时用 10 行 C 代码 + GDB 单步实测印证"]
```

接下来，我们把 Volume 2 一张标准指令词条里的 **6 个最容易把新手看晕的记号系统**彻底破译！

### 1. 指令总表（Instruction Summary Table）五列逐一解密

以真实 Intel SDM Volume 2 中的 `ADD` 与 `MOV` 词条节选为例：

| Opcode | Instruction | Op/En | 64-Bit Mode | Compat/Leg Mode | Description |
| :--- | :--- | :---: | :---: | :---: | :--- |
| `REX.W + 01 /r` | `ADD r/m64, r64` | `MR` | Valid | N.E. | Add `r64` to `r/m64`. |
| `REX.W + 83 /0 ib` | `ADD r/m64, imm8` | `MI` | Valid | N.E. | Add sign-extended `imm8` to `r/m64`. |
| `REX.W + B8+ rd io` | `MOV r64, imm64` | `OI` | Valid | N.E. | Move `imm64` to `r64`. |
| `REX.W + 63 /r` | `MOVSXD r64, r/m32` | `RM` | Valid | N.E. | Move doubleword to quadword with sign-extension. |

别被这些缩写吓到，对照下面这份**速查密码本**，1 分钟全部看懂：

#### （1）`Instruction` 列（操作数类型与宽度记号）

| 记号 | 含义 | 逆向读表要点 |
| :--- | :--- | :--- |
| `r8` / `r16` / `r32` / `r64` | 对应宽度的**通用寄存器** | 例如 `r64` 可为 `RAX..R15`；`r8` 在无 REX 前缀时含 `AH/CH/DH/BH`，有 REX 前缀时换成 `SPL/BPL/SIL/DIL` |
| `m8` / `m16` / `m32` / `m64` | 对应宽度的**内存操作数** | 例如 `DWORD PTR [rdi+0x10]` 匹配 `m32` |
| `r/m8` … `r/m64` | **寄存器或内存**（二选一） | **x86 架构核心规则**：几乎所有双操作数指令最多只有**一个**操作数是 `r/m`，绝不允许 `mov [rax], [rbx]` 这种双内存操作（极少数串指令如 `MOVS` 例外！） |
| `imm8` / `imm16` / `imm32` / `imm64` | 立即数（常量） | **关键事实**：64 位指令大多数只支持**符号扩展的 `imm32` 或 `imm8`**！全指令集只有 `MOV r64, imm64`（`REX.W + B8+ rd io`）能直接编码完整 64 位立即数！ |
| `rel8` / `rel32` | 相对跳转偏移量 | 有符号偏移，基准是**下一条指令的 `RIP`**（而非当前指令地址！），用于 `JMP`/`Jcc`/`CALL` |
| `AL` / `AX` / `EAX` / `RAX` / `CL` | **写死的特定寄存器** | 例如 `SHL r/m64, CL` 只能用 `CL` 装可变移位位数，不能换成 `BL` 或 `DL`！ |

#### （2）`Opcode` 列（机器码后缀暗语）

| 记号 | 含义 | 真实案例 |
| :--- | :--- | :--- |
| `REX.W +` | 需要 64 位扩展前缀（`0x48`–`0x4F`，第 3 位 `W=1`） | `48 01 d0`（`add rax, rdx`） |
| `/r` | 指令后面的 ModR/M 字节同时编码了一个寄存器操作数（`Reg` 字段）和一个 `r/m` 操作数（`Mod + R/M` 字段） | `48 89 e5`（`mov rbp, rsp`：`89 /r`） |
| `/0` 到 `/7` | **操作码扩展**：ModR/M 字节的中间 3 位 `Reg` 不存寄存器，而是存常量数字 `0..7` 来区分共用同一个 Opcode 的不同指令！ | Opcode `0x83` 家族：`/0` 是 `ADD`、`/4` 是 `AND`、`/5` 是 `SUB`、`/7` 是 `CMP`！如 `48 83 ec 20`（`sub rsp, 0x20`）的 `0xec = 11_101_100`，中间 `101 = 5` 正对应 `/5`！ |
| `+rb` / `+rw` / `+rd` / `+ro` | 寄存器编号（`0..7`）**直接加到 Opcode 字节低 3 位**（省掉 ModR/M 字节！） | `B8+ rd`：`mov eax, imm32` 是 `B8`，`mov ecx, imm32` 是 `B9`（`B8+1`），`mov edx, imm32` 是 `BA`（`B8+2`）；再加 `REX.B=1`（`41`）则 `41 BA` 就是 `mov r10d, imm32`！ |
| `ib` / `iw` / `id` / `io` | 紧跟在机器码末尾的 1 / 2 / 4 / 8 字节立即数（**小端序 Little-Endian**！） | `48 b8 88 77 66 55 44 33 22 11` → `movabs rax, 0x1122334455667788` |
| `cb` / `cw` / `cd` | 紧跟在末尾的 1 / 2 / 4 字节相对代码偏移量 | `74 24`（`je +0x24`）中的 `0x24` 即 `cb` |

#### （3）`Op/En`（操作数编码表）与 `64-Bit Mode` 列

- **`Op/En`（Instruction Operand Encoding）**：紧跟在指令总表下方的小表格。例如：
  - **`MR`**：Operand 1（目的）在 `ModRM:r/m`，Operand 2（源）在 `ModRM:reg`（典型如 `89 /r`：`MOV r/m64, r64`）；
  - **`RM`**：Operand 1（目的）在 `ModRM:reg`，Operand 2（源）在 `ModRM:r/m`（典型如 `8B /r`：`MOV r64, r/m64`）；
  - **`MI`**：Operand 1 在 `ModRM:r/m`，Operand 2 是立即数 `imm`；
  - **`OI`**：Operand 1 编码在 `Opcode + rd` 中，Operand 2 是立即数 `imm`；
  - **`ZO`**：Zero Operands（无显式操作数，如 `RET`、`CLD`、`NOP`）。
  - 注意小括号里的 **`(r)` / `(w)` / `(r, w)`**：精确告诉你该操作数是被只读、只写还是先读后写！
- **`64-Bit Mode` vs `Compat/Leg Mode`**：
  - `Valid`：该模式下合法；
  - `Invalid`：该模式下执行直接触发 `#UD` 非法指令异常（例如 32 位时代的 `PUSHA`/`POPA`/`AAA` 在 64 位已废除）；
  - `N.E.`（Not Encodable）：无法在该模式下编码（例如需要 `REX.W` 的 64 位指令在 32 位兼容模式下不存在 `REX` 前缀，故为 `N.E.`；反过来，32 位单字节 `INC eax` = `0x40` 在 64 位模式被征用为 `REX` 前缀，也是 `N.E.`！）。

### 2. 永远不可跳过的灵魂板块：`Operation`、`Flags Affected` 与 `Exceptions`

1. **`Operation`（操作伪代码）**：如果 `Description` 文字让你觉得模棱两可，**无条件以 `Operation` 伪代码为准**！例如看 `CMPXCHG` 的 `Operation` 伪代码，你会立刻发现一行 `accumulator := EAX;`——这行代码直接揭露了汇编字面上压根没写出来的隐式 `EAX` 比较与失败回写！
2. **`Flags Affected`（标志位影响）**：请严格区分四种措辞：
   - **Modified according to the result**：按标准算术/逻辑规则更新；
   - **Cleared to 0 / Set to 1**：无论结果如何都强制清零或置 1（例如 `TEST` / `AND` / `OR` / `XOR` 强制把 `CF` 和 `OF` 清零！）；
   - **Unchanged / None**：完全不碰（例如 `MOV`、`LEA`、`XCHG`、`REP MOVS` 均不改任何算术标志位；`INC`/`DEC` 不改 `CF`！）；
   - **Undefined**：未定义！例如 `BSF` 在输入为 `0` 时把 `ZF` 置 `1`，而目的寄存器的值在手册里标为 **Undefined**；`MUL`/`IMUL` 乘完后只有 `CF` 和 `OF` 有定义，`ZF`/`SF`/`PF`/`AF` 全部是 **Undefined**！
3. **`Exceptions`（异常列表）**：当你在调试器里撞上崩溃（Crash）时，这里能瞬间告诉你死因。例如看到某条 SSE `movaps` 报 `#GP(0)`，查手册 `Exceptions` 一眼看到“If a memory operand is not aligned on a 16-byte boundary, regardless of segment”，立刻破案是栈或指针未 16 字节对齐！

---

## 三、打通底层任督二脉：x86-64 机器码编码与手算解码实战（Volume 2 Chapter 2）

为什么逆向工程师一定要能看懂 Volume 2 第 2 章的指令编码格式？因为当你分析自修改代码（SMC）、Shellcode、花指令（Junk Bytes 干扰反汇编器）或者手工 Patch 二进制字节时，你面对的是一串裸露的十六进制字节，而不是干净的源码！

### 1. x86-64 可变长指令完整字节布局（1 至 15 字节）

```text
+------------------+------------+----------+----------+----------+--------------+--------------+
| Legacy Prefixes  | REX Prefix |  Opcode  |  ModR/M  |   SIB    | Displacement |  Immediate   |
|  (可选 0~4 字节)  | (可选 0~1B) | (1~3 字节)| (可选 1B) | (可选 1B) | (0/1/2/4 字节)| (0/1/2/4/8 B)|
+------------------+------------+----------+----------+----------+--------------+--------------+
  例: F0 (LOCK)      0100 W R X B            Mod|Reg|RM  SS|Idx|Bas  小端有符号偏移  小端常量
      F3 (REP)       [7..4] 3 2 1 0          7:6 5:3 2:0 7:6 5:3 2:0
      66 (16-bit)
```

三个最核心字节的位域展开表（建议收藏为案头速查卡）：

```text
1) REX 前缀字节 (固定高 4 位 = 0100，即 0x40 ~ 0x4F):
   Bit:   7  6  5  4 |  3  |  2  |  1  |  0
         [0  1  0  0]| [W] | [R] | [X] | [B]
                        |     |     |     +-- 扩展 ModR/M.R/M、SIB.Base 或 Opcode+rd (0->0..7, 1->R8..R15)
                        |     |     +-------- 扩展 SIB.Index 字段 (1 -> R8..R15)
                        |     +-------------- 扩展 ModR/M.Reg 字段 (1 -> R8..R15)
                        +-------------------- 1 = 启用 64 位操作数宽度 (如 RAX 而非 EAX)

2) ModR/M 字节:
   Bit:   7  6 | 5  4  3 | 2  1  0
         [ Mod ] [  Reg  ] [  R/M  ]
          |       |         +-- 寄存器编号，或内存基址；当 Mod!=11 且 R/M=100 时表示后面跟 SIB 字节！
          |       +------------ 寄存器操作数编号，或在 /0../7 指令中充当 Opcode 扩展！
          +-------------------- 00=[reg] (R/M=101特例为 [RIP+disp32]!) | 01=[reg+disp8]
                                10=[reg+disp32]                        | 11=纯寄存器 (无访存)

3) SIB 字节 (仅当 Mod != 11 且 R/M == 100 时存在):
   Bit:   7  6 | 5  4  3 | 2  1  0
         [Scale] [ Index ] [ Base  ]
          00=*1   变址寄存器  基址寄存器   --> 有效地址 = [Base + Index * (1<<Scale) + Disp]
          01=*2   (100=无变址)
          10=*4
          11=*8

4) 3 位寄存器编号表 (配合 REX.R / REX.X / REX.B 作为最高第 4 位):
   编码(0+3b) | 64位 | 32位 | 16位 | 8位(无REX) | 8位(有REX)  ||  编码(1+3b) | 64位 | 32位  | 8位
   0_000 (0)  | RAX  | EAX  | AX   | AL         | AL          ||  1_000 (8)  | R8   | R8D   | R8B
   0_001 (1)  | RCX  | ECX  | CX   | CL         | CL          ||  1_001 (9)  | R9   | R9D   | R9B
   0_010 (2)  | RDX  | EDX  | DX   | DL         | DL          ||  1_010 (10) | R10  | R10D  | R10B
   0_011 (3)  | RBX  | EBX  | BX   | BL         | BL          ||  1_011 (11) | R11  | R11D  | R11B
   0_100 (4)  | RSP  | ESP  | SP   | AH (!)     | SPL (!)     ||  1_100 (12) | R12  | R12D  | R12B
   0_101 (5)  | RBP  | EBP  | BP   | CH (!)     | BPL (!)     ||  1_101 (13) | R13  | R13D  | R13B
   0_110 (6)  | RSI  | ESI  | SI   | DH (!)     | SIL (!)     ||  1_110 (14) | R14  | R14D  | R14B
   0_111 (7)  | RDI  | EDI  | DI   | BH (!)     | DIL (!)     ||  1_111 (15) | R15  | R15D  | R15B
```

### 2. 手把手实战解码 3 组经 GNU `as`/`gcc` 实测验证的真实机器码！

#### 案例 ①：`49 01 d8` → 为什么它是 `add r8, rbx`？
- **`49`** = `0100_1001` → `REX` 前缀：**`W=1`**（64 位操作数），`R=0`，`X=0`，**`B=1`**（扩展 `R/M` 到 `R8..R15`）；
- **`01`** → 查 SDM Volume 2：`REX.W + 01 /r` = `ADD r/m64, r64`（Op/En = **`MR`**，即 `ModRM:r/m` 是目的，`ModRM:reg` 是源）；
- **`d8`** = `11_011_000` →
  - `Mod = 11`（纯寄存器操作）；
  - `Reg = 011` + `REX.R(0)` = `0_011 (3)` → 源操作数 **`RBX`**；
  - `R/M = 000` + `REX.B(1)` = `1_000 (8)` → 目的操作数 **`R8`**；
- 拼合结果（Intel 语法 `DEST, SRC`）：**`add r8, rbx`**！

#### 案例 ②：`8b 44 b7 10` → 为什么它是 `mov eax, DWORD PTR [rdi+rsi*4+0x10]`？
- **无 `REX` 前缀** → 默认 32 位操作数宽度（注意：写入 `EAX` 自动零扩展清零 `RAX` 高 32 位！）；
- **`8b`** → 查 SDM：`8B /r` = `MOV r32, r/m32`（Op/En = **`RM`**，`Reg` 是目的，`R/M` 是源）；
- **`44`** = `01_000_100` →
  - `Mod = 01`（内存寻址 + 1 字节有符号偏移 `Disp8`）；
  - `Reg = 000 (0)` → 目的操作数 **`EAX`**；
  - `R/M = 100`（且 `Mod != 11`）→ **触发 SIB 字节跟随！**
- **`b7`**（SIB 字节）= `10_110_111` →
  - `Scale = 10` → 倍数 **`*4`**（`2^2`）；
  - `Index = 110 (6)` → 变址寄存器 **`RSI`**；
  - `Base = 111 (7)` → 基址寄存器 **`RDI`**；
- **`10`** → 1 字节有符号位移 **`+0x10`**；
- 拼合结果：**`mov eax, DWORD PTR [rdi + rsi*4 + 0x10]`**！

#### 案例 ③：`40 0f 94 c7` → 为什么出现一个看似“全零”的 `REX` 前缀 `0x40`？
- **`40`** = `0100_0000` → `W=0, R=0, X=0, B=0`！明明四个扩展位全是 0，编译器为什么要多浪费 1 字节放一个 `0x40`？
- **`0f 94`** → 双字节 Opcode：`SETE r/m8`（若 `ZF=1` 则把 8 位目的操作数置 1，否则置 0）；
- **`c7`** = `11_000_111` → `Mod = 11`，`R/M = 111 (7)`；
- **破案瞬间**：对照上面那张 8 位寄存器编码表！**如果不加 `0x40` REX 前缀，8 位编码 `111` 代表的是 `BH`（`RBX` 的次低字节）；一旦加上哪怕全零的 REX 前缀 `0x40`，编码 `4..7` 立刻从 `AH/CH/DH/BH` 切换为 `SPL/BPL/SIL/DIL`**！所以 `40 0f 94 c7` 精确编码为 **`sete dil`**（写 `RDI` 的最低 8 位）！这就是“不读 Intel SDM 永远猜不透”的底层绝妙设计！

---

## 四、本地完整实操：用 RTFM 四步法逐一驯服 4 条逆向高频陌生指令

光说不练假把式。现在假设我们在实际逆向中迎面撞上了 4 条课程前 59 集尚未系统精讲的真实指令：**`MOVSXD`**、**`CMOVGE`**、**`BSF`**、**`LOCK CMPXCHG`**。下面我们编写一个完整可复现的实验程序 `sdm_decode_lab.c`，把 **C 源码 → GCC 13.3 真实反汇编（含精确机器码字节 + Intel/AT&T 双语法）→ Intel SDM 权威核查 → GDB 实机单步验证** 全流程走一遍！

### 1. 完整可复现实验源码（`sdm_decode_lab.c`）

```c
#include <stdint.h>
#include <stdio.h>

/* 实验 A：验证 SIB 复杂寻址 (8b 44 b7 10) 与 32 位自动零扩展 */
__attribute__((noinline))
uint64_t sib_demo(const uint32_t *base, uint64_t idx, uint64_t extra) {
    uint64_t val = base[idx + 4];   /* 字节偏移 = (idx + 4) * 4 = idx*4 + 0x10 */
    return val + extra;
}

/* 实验 B1：32 位有符号整数转 64 位 -> 触发 MOVSXD */
__attribute__((noinline))
int64_t sign_extend_demo(int32_t x) {
    return (int64_t)x;
}

/* 实验 B2：三目最大值 -> -O2 消除跳转分支，触发 CMOVGE */
__attribute__((noinline))
int64_t branchless_max(int64_t a, int64_t b) {
    return (a > b) ? a : b;
}

/* 实验 B3：位扫描 BSF（查找最低位为 1 的比特索引，检验输入为 0 时 ZF=1 行为） */
__attribute__((noinline))
int find_lowest_set_bit(uint32_t mask) {
    uint32_t idx = 99;
    uint8_t is_zero = 0;
    __asm__ volatile (
        "bsf %[in], %[out]\n\t"     /* 扫描 mask 中最低位 1 的下标写入 idx；若 mask==0 则 ZF=1 */
        "sete %[z]"                 /* 若 ZF=1（输入为 0），is_zero = 1 */
        : [out] "+r"(idx), [z] "=r"(is_zero)
        : [in] "rm"(mask)
        : "cc"
    );
    return is_zero ? -1 : (int)idx;
}

/* 实验 B4：原子比较交换 LOCK CMPXCHG（验证隐式 EAX 比较与失败回填行为） */
__attribute__((noinline))
int atomic_cas_u32(uint32_t *target, uint32_t *expected, uint32_t desired) {
    uint8_t ok = 0;
    __asm__ volatile (
        "lock cmpxchg %[des], %[mem]\n\t" /* 隐式比较 EAX 与 *target：等则 *target=desired 且 ZF=1；不等则 EAX=*target 且 ZF=0 */
        "sete %[ok]"
        : [mem] "+m"(*target), "+a"(*expected), [ok] "=q"(ok)
        : [des] "r"(desired)
        : "memory", "cc"
    );
    return (int)ok;
}

int main(void) {
    uint32_t arr[8] = {10, 20, 30, 40, 50, 60, 70, 80};
    printf("sib_demo = %lu\n", sib_demo(arr, 1, 5));
    printf("sign_extend(-1) = 0x%016lx\n", (uint64_t)sign_extend_demo(-1));
    printf("branchless_max(42, 99) = %ld\n", branchless_max(42, 99));
    printf("bsf(0x0010) = %d | bsf(0) = %d\n",
           find_lowest_set_bit(0x0010), find_lowest_set_bit(0));

    uint32_t shared = 100;
    uint32_t exp1 = 100, exp2 = 999;
    int r1 = atomic_cas_u32(&shared, &exp1, 200);
    int r2 = atomic_cas_u32(&shared, &exp2, 300);
    printf("CAS#1: ok=%d, shared=%u, exp1=%u\n", r1, shared, exp1);
    printf("CAS#2: ok=%d, shared=%u, exp2=%u (自动回填实际旧值!)\n", r2, shared, exp2);
    return 0;
}
```

### 2. 编译与实测运行输出

```bash
gcc -O2 -fno-omit-frame-pointer -g sdm_decode_lab.c -o sdm_lab
./sdm_lab
```

实际终端输出：

```text
sib_demo = 65
sign_extend(-1) = 0xffffffffffffffff
branchless_max(42, 99) = 99
bsf(0x0010) = 4 | bsf(0) = -1
CAS#1: ok=1, shared=200, exp1=100
CAS#2: ok=0, shared=200, exp2=200 (自动回填实际旧值!)
```

### 3. 逐个对照 Intel SDM 精读真实反汇编（附 Intel / AT&T 对比）

下面我们把 `objdump -d -M intel sdm_lab` 的真实输出与 Intel SDM Volume 2 规范逐条对表：

#### 指令 1：`MOVSXD`（64 位模式专属的符号扩展指令）

```asm
00000000000012e0 <sign_extend_demo>:
    12e0: f3 0f 1e fa    endbr64
    12e4: 48 63 c7       movsxd rax, edi     ; 把 32 位有符号数 EDI (System V 第 1 参) 符号扩展为 64 位写入 RAX
    12e7: c3             ret
```

- **查 Intel SDM Volume 2 收获**：
  - **Opcode & 模式差异**：`REX.W + 63 /r` 在 `64-Bit Mode` 为 **`Valid`（`MOVSXD`）**，在 `Compat/Leg Mode` 下 Opcode `0x63` 其实是古老的特权级调整指令 `ARPL`（故 `MOVSXD` 标为 `N.E.`）！
  - **Operation**：`DEST := SignExtend(SRC);`——当 `EDI = 0xFFFFFFFF`（`-1`）时，第 31 位符号位为 `1`，`RAX` 高 32 位全补 `1` 变成 `0xFFFFFFFFFFFFFFFF`；若换成普通 `mov eax, edi`，则是**零扩展**成 `0x00000000FFFFFFFF`！
  - **Flags Affected**：`None`（不影响任何标志位）。
  - **跨平台提示**：在 Windows x64 下第 1 个参数在 `ECX`，所以同等代码会变成 `movsxd rax, ecx`（`48 63 c1`）。

#### 指令 2：`CMOVGE`（无分支条件传送，现代编译器最爱！）

```asm
00000000000012f0 <branchless_max>:
    ; System V 传参: RDI = a, RSI = b (若在 Windows x64 则为 RCX = a, RDX = b)
    12f0: f3 0f 1e fa    endbr64
    12f4: 48 39 fe       cmp    rsi, rdi     ; 计算 b - a，设置 SF/OF/ZF/CF（注意！AT&T 写为 cmp %rdi,%rsi！）
    12f7: 48 89 f8       mov    rax, rdi     ; 先预设返回值 RAX = a
    12fa: 48 0f 4d c6    cmovge rax, rsi     ; 若 b >= a（有符号：SF == OF），则 RAX = b；否则保留 a！
    12fe: c3             ret
```

- **查 Intel SDM Volume 2 收获**：
  - **Opcode**：`REX.W + 0F 4D /r`（`CMOVGE r64, r/m64`，Op/En = `RM`）；
  - **为什么编译器用 `cmovge` 干掉了 `jg`/`jle`？**：CPU 遇到随机数据驱动的条件跳转（`Jcc`）容易分支预测失败（损失 15–20 个时钟周期流水线冲刷），而 `CMOVcc` 把控制依赖转化为数据依赖，彻底消除分支预测惩罚！
  - **Flags Affected**：`None`（只读取标志位 `SF`/`OF`，不修改任何标志位）。

> [!WARNING]
> **Intel SDM 藏得极深的 `CMOVcc` 两大逆向暗坑！**
> 1. **32 位 `CMOVcc` 即使条件不满足，仍会清零目的寄存器高 32 位！**
>    翻开 Intel SDM Volume 2 `CMOVcc` 的 `Operation` 伪代码你会震惊地发现：当操作数为 32 位（例如 `cmovge eax, esi`）且条件为 **FALSE** 时，CPU 依然会执行 `DEST := ZeroExtend(DEST[31:0])`——也就是说，**`RAX` 的高 32 位会被无情清零**！千万不要天真地以为“条件不满足就什么都没发生”！
> 2. **内存源操作数即使条件不满足，依然会被读取并触发页错误（`#PF`）！**
>    例如 `cmovne rax, QWORD PTR [rbx]`——哪怕此时 `ZF=1`（条件为假，不会写入 `RAX`），如果 `RBX == 0`（空指针），硬件仍会尝试加载 `[rbx]` 并直接崩溃！这在 SDM 的 `Description` 中有明确警示，审计指针判空代码时切记！

#### 指令 3：`BSF`（正向位扫描 + `Undefined` 标志位陷阱实战）

```asm
0000000000001300 <find_lowest_set_bit>:
    1300: f3 0f 1e fa       endbr64
    1304: b8 63 00 00 00    mov    eax, 0x63       ; idx = 99 (0x63)
    1309: 0f bc c7          bsf    eax, edi        ; 从低位向高位扫描 EDI 中首个为 1 的位下标存入 EAX
    130c: 40 0f 94 c7       sete   dil             ; 【前文解剖过的 0x40 REX 前缀！】若 ZF=1 (输入为0)，DIL=1
    1310: ba ff ff ff ff    mov    edx, 0xffffffff ; EDX = -1
    1315: 40 84 ff          test   dil, dil        ; 检查 DIL 是否非 0（同样带 0x40 前缀以选中 DIL 而非 BH！）
    1318: 0f 45 c2          cmovne eax, edx        ; 若输入为 0，用 -1 覆盖 EAX
    131b: c3                ret
```

- **查 Intel SDM Volume 2 收获**：
  - **Operation**：从 bit 0 开始往高位找第一个 `1` 比特的索引。`0x0010` 二进制是 `0001_0000`，第 `4` 位是 `1`，所以 `bsf` 将 `EAX` 设为 `4` 且清零 `ZF=0`；
  - **Flags Affected**：`ZF` 在源操作数为 `0` 时置 `1`，否则清 `0`；**`CF`、`OF`、`SF`、`AF`、`PF` 全部为 `Undefined`**！
  - **特别注意**：当 `mask == 0` 时，Intel SDM 明确规定 **目的操作数（`EAX`）的内容是 Undefined（尽管多数现代 Intel/AMD CPU 实际保持原值 `0x63`，但规范不保证！）**，所以安全代码必须像上面那样在 `bsf` 后立刻检查 `ZF`（`sete` / `jz`），绝不能盲信 `idx` 的旧值！

#### 指令 4：`LOCK CMPXCHG`（并发编程核心 + 隐式 `EAX` 实机 GDB 验证）

```asm
0000000000001320 <atomic_cas_u32>:
    ; System V 传参: RDI = target*, RSI = expected*, EDX = desired
    1320: f3 0f 1e fa    endbr64
    1324: 8b 06          mov    eax, DWORD PTR [rsi]          ; 1) 必须先把期望旧值 *expected 装进隐式操作数 EAX！
    1326: f0 0f b1 17    lock cmpxchg DWORD PTR [rdi], edx    ; 2) 原子比较 EAX 与 [rdi]：等则写 EDX 进 [rdi] 并 ZF=1；否则改写 EAX=[rdi] 并 ZF=0！
    132a: 0f 94 c2       sete   dl                            ; 3) 保存 CAS 是否成功 (ZF) 到 DL
    132d: 89 06          mov    DWORD PTR [rsi], eax          ; 4) 把可能被回填的 EAX 写回 *expected
    132f: 0f b6 c2       movzx  eax, dl                       ; 5) 零扩展返回 0 或 1
    1332: c3             ret
```

（AT&T 语法下，`1326` 写作 **`lock cmpxchg %edx,(%rdi)`**——注意操作数顺序反转，且源和目的两侧依然都**看不见 `EAX` 的影子**！）

来看 Intel SDM Volume 2 中 `CMPXCHG` 的核心 `Operation` 伪代码：

```text
(* Accumulator = AL, AX, EAX, or RAX depending on operand size *)
TEMP := DEST
IF accumulator = TEMP
    THEN
        ZF := 1;
        DEST := SRC;
    ELSE
        ZF := 0;
        accumulator := TEMP;    // <-- 不查手册最容易漏看的隐藏副作用：失败时强行改写 EAX！
        DEST := TEMP;
FI;
```

现在我们在 GDB 15 中对 `atomic_cas_u32+6`（`lock cmpxchg` 处）下断点，亲眼验证两次调用（CAS#1 成功 vs CAS#2 失败）的真实寄存器与 `eflags` 变化：

```text
=== CAS #1：期望匹配 ([rdi] == 100, eax == 100, edx == 200) ===
执行前: eax = 0x64 (100)  | edx = 0xc8 (200) | [rdi] = 100 | eflags = 0x246 [ PF ZF IF ]
(gdb) si  ; 执行 lock cmpxchg DWORD PTR [rdi], edx
执行后: eax = 0x64 (100)  | edx = 0xc8 (200) | [rdi] = 200 | eflags = 0x246 [ PF ZF IF ]  <-- 成功！ZF=1，内存更新为 200！

=== CAS #2：期望不匹配 ([rdi] == 200, eax == 999, edx == 300) ===
执行前: eax = 0x3e7 (999) | edx = 0x12c (300)| [rdi] = 200 | eflags = 0x246 [ PF ZF IF ]
(gdb) si  ; 执行 lock cmpxchg DWORD PTR [rdi], edx
执行后: eax = 0xc8 (200!) | edx = 0x12c (300)| [rdi] = 200 | eflags = 0x212 [ AF IF ]     <-- 失败！ZF清零，EAX被暗中改为200！
```

看最后一行 `eflags = 0x212 [ AF IF ]`：连 `AF`（辅助进位标志）都严丝合缝地印证了 Intel SDM 所说的“内部用 `accumulator - TEMP`（`0x3e7 - 0x0c8 = 0x31f`，低 4 位 `7 - 8` 产生借位故 `AF=1`）更新 `CF/PF/AF/ZF/SF/OF`”！

---

## 五、实战避坑与效率指南：让 Intel SDM 真正成为你的逆向加速器

### 1. AT&T 语法转 Intel 语法查手册的“三秒转换表”

因为 **Intel SDM 全书 100% 采用 Intel 语法**（`DEST, SRC`），而你在 Linux 下使用默认 `objdump`、默认 GDB 或阅读 GCC 内联汇编时经常碰到 **AT&T 语法**（`SRC, DEST`），直接按 AT&T 顺序去对 Intel SDM 的 `DEST := SRC` 极易把数据流向和减法/比较方向完全读反！

| 常见坑点指令 | AT&T 语法（`objdump` 默认） | Intel 语法（Intel SDM 标准） | 真实语义（绝不搞反！） |
| :--- | :--- | :--- | :--- |
| 数据传送 | `mov %rdi, %rax` | `mov rax, rdi` | `RAX = RDI` |
| 减法运算 | `sub %rsi, %rdx` | `sub rdx, rsi` | **`RDX = RDX - RSI`**（不是 `RSI - RDX`！） |
| 大小比较 | `cmp %rdi, %rsi` | `cmp rsi, rdi` | **计算 `RSI - RDI`**！紧接 `cmovge` 判断的是 **`RSI >= RDI`**！ |
| 复杂寻址 | `0x10(%rdi,%rsi,4)` | `[rdi + rsi*4 + 0x10]` | `Base=RDI, Index=RSI, Scale=4, Disp=0x10` |
| 宽度后缀 | `movzbl %dl, %eax` | `movzx eax, dl` | 8 位 `DL` 零扩展（Zero-Extend）至 32 位 `EAX`（并清零高 32 位） |

> [!WARNING]
> **逆向新手头号翻车点：用 AT&T 的 `cmp %a, %b` 去套 Intel 的 `jg`/`jl`！**
> 记住一个铁律：无论是 Intel 语法还是 AT&T 语法，**所有指令的底层机器码完全相同**！在上面 `branchless_max` 中，机器码 `48 39 fe` 在 Intel 语法是 `cmp rsi, rdi`（算 `rsi - rdi`），在 AT&T 语法写作 `cmp %rdi, %rsi`（**依然是算右边减左边 `rsi - rdi`**！）。因此你在阅读 AT&T 汇编查 Intel SDM 前，最稳妥的方法就是直接给工具切到 Intel 语法：
> - `objdump -d -M intel <binary>`
> - GDB 里写入 `~/.gdbinit`：`set disassembly-flavor intel`

### 2. 工具链联动与真实逆向场景落地

掌握 Intel SDM 的查表与机器码解码能力后，你不仅能看懂标准编译器生成的正常代码，还能在面对反编译器“卡壳”或人为混淆样本时游刃有余。

> [!TIP]
> **逆向视角衔接（为什么从第 60 课之后，你就可以自信地挑战 Binary Bomb 与真实 Malware 了？）**
> 1. **在 IDA Pro / Ghidra 中联动查手册**：在 IDA Pro 中可开启 `Options -> General -> Disassembly -> Auto comments` 查看行内简短指令说明，或安装第三方插件 `IdaRef`（Instruction Reference）在侧边栏实时查阅 Intel SDM 词条摘要；当反编译器（Hex-Rays / Ghidra Decompiler）遇到 `BSF`、`ROL`、`LOCK CMPXCHG`、`XADD` 或内联 SIMD 指令时，伪代码常会吐出奇怪的内建函数名（如 `_BitScanForward`、`_InterlockedCompareExchange`、`__ROL4__`）。只要切回汇编视图对照 Intel SDM 的 `Operation` 伪代码，30 秒就能彻底还原原始 C 逻辑！
> 2. **识破花指令与反反汇编混淆**：恶意软件常在死分支插入半截机器码（比如一个孤立的 `0xE8` `call` 字节）干扰线性反汇编器。懂了 Volume 2 Chapter 2 的 `Prefix + Opcode + ModR/M + SIB + Disp/Imm` 指令定长计算法后，你一眼就能算出真实指令边界，手动在 IDA 按 `U`（Undefine）和 `C`（Code）修正出真正的载荷指令！

---

## 课后动手小练习

### 练习 1：纯手工机器码解码挑战（不借助任何反汇编器！）

对照本文第三节提供的 `REX`、`ModR/M`、`SIB` 与寄存器编码表，以及 Intel SDM 常见 Opcode 提示，请**纯手工**将下面 3 组真实 x86-64 机器码还原为 Intel 语法汇编指令：

- 已知提示：
  - `89 /r`：`MOV r/m, r`（Op/En = `MR`）
  - `83 /5 ib`：`SUB r/m, imm8`（Op/En = `MI`，其中 `/5` 表示 `ModR/M.Reg = 101`）
  - `B8+ rd id`：`MOV r32, imm32`（Op/En = `OI`）

待解码字节串：
1. `48 89 e5`
2. `48 83 ec 20`
3. `41 ba 78 56 34 12`

<details><summary>点击查看参考答案与解析</summary>

1. **`48 89 e5` → `mov rbp, rsp`**（函数序言最经典指令！）：
   - `48` = `0100_1000`：`REX.W=1`（64 位操作数），`R=X=B=0`；
   - `89` = `MOV r/m64, r64`（Op/En = `MR`：`R/M` 是目的，`Reg` 是源）；
   - `e5` = `11_100_101`：`Mod=11`（纯寄存器），`Reg=100`（`RSP`，源），`R/M=101`（`RBP`，目的）；
   - 组合为 **`mov rbp, rsp`**。
2. **`48 83 ec 20` → `sub rsp, 0x20`**（Windows x64 开辟 32 字节 Shadow Space 标志性指令！）：
   - `48` = `REX.W=1`（64 位）；
   - `83` = 算术立即数家族（Opcode 扩展由 `ModR/M.Reg` 决定）；
   - `ec` = `11_101_100`：`Mod=11`，`Reg=101 (5)` → 对应 `/5` 即 **`SUB`**，`R/M=100` → **`RSP`**；
   - `20` = `imm8`（符号扩展为 64 位 `0x20`）；
   - 组合为 **`sub rsp, 0x20`**。
3. **`41 ba 78 56 34 12` → `mov r10d, 0x12345678`**：
   - `41` = `0100_0001`：`REX.W=0`（保持 32 位！），**`REX.B=1`**（扩展 `+rd` 寄存器编号最高位为 1）；
   - `ba` = `0xB8 + 2` → 3 位寄存器编码为 `010`，拼上 `REX.B=1` 得 `1_010 (10)` → 32 位寄存器 **`R10D`**（同时自动清零 `R10` 高 32 位！）；
   - `78 56 34 12` → 小端序 32 位立即数 **`0x12345678`**；
   - 组合为 **`mov r10d, 0x12345678`**。

</details>

---

### 练习 2：读懂 Intel SDM 细节——预判 32 位 `CMOVNE` 与 `XCHG` 的隐藏效应

假设进入以下两行指令前，寄存器的初始状态为：
- `RAX = 0x11223344_00000001`
- `RBX = 0xAABBCCDD_00000002`
- `RFLAGS.ZF = 1`（零标志位当前为 1）

执行完下面两条指令后，**`RAX`、`RBX` 与 `ZF` 的精确值分别是多少？**

```asm
cmovne eax, ebx
xchg   eax, ebx
```

<details><summary>点击查看参考答案与解析</summary>

这道题专门检验你是否真正掌握了 Intel SDM 的**32 位零扩展规则**与 **`Flags Affected`**：

1. **执行第 1 条 `cmovne eax, ebx`**：
   - 检查条件 `NE`（Not Equal，要求 `ZF == 0`）：当前 `ZF = 1`，**条件不满足**！
   - 很多没读过 Intel SDM 的人会以为 `RAX` 纹丝不动，大错特错！根据 Intel SDM Volume 2 `CMOVcc` 规范：**32 位目的操作数即使条件为假，依然会把目的寄存器的高 32 位清零**！
   - 因此执行后：`RAX` 变为 **`0x00000000_00000001`**（低 32 位保留 `1`，高 32 位被清零！），`RBX` 保持 `0xAABBCCDD_00000002`，`ZF` 保持 `1`（`CMOVcc` 不影响标志位）。
2. **执行第 2 条 `xchg eax, ebx`**：
   - 交换 32 位 `EAX`（`0x00000001`）和 32 位 `EBX`（`0x00000002`），并且因为两个操作数都是 32 位写入，**双方的 64 位寄存器高 32 位全部自动零扩展清零**！
   - 查 Intel SDM `XCHG` 的 `Flags Affected`：**`None`**（不修改任何标志位！）。
   - 最终结果：
     - **`RAX = 0x00000000_00000002`**
     - **`RBX = 0x00000000_00000001`**
     - **`ZF = 1`**（依然保持不变！）
   - *顺带彩蛋*：在 Intel SDM 里，单字节机器码 `90`（`NOP`）虽源自 `90+ rd`（`XCHG r32, EAX`）的编码位置，但规范明确规定 `90`、`40 90`（`rex nop`）与 `48 90`（`REX.W + 90`，即 64 位 `NOP` / `xchg rax, rax`，不带 ModR/M）均**不会**清零 `RAX` 高 32 位；唯独带 ModR/M 的 32 位编码 `87 c0`（`xchg eax, eax`）才会真正触发 32 位写操作并清零 `RAX` 高 32 位（而 `41 90` 因 `REX.B=1` 变为 `xchg r8d, eax`，会交换两者低 32 位并同时清零 `RAX` 与 `R8` 的高 32 位）！

</details>

---

### 练习 3：独立 RTFM 实操任务——查懂 `CDQE`、`CQO` 与 `ROL` 并本地验证

请不借助中文教程，直接打开 Intel SDM Volume 2（或 `https://www.felixcloutier.com/x86/`）查阅以下三条在逆向密码算法（如加密/哈希）与有符号除法中高频出现的陌生指令：
1. **`CDQE`**（机器码 `48 98`）
2. **`CQO`**（机器码 `48 99`）
3. **`ROL r/m32, imm8`**（如 `rol eax, 5`）

逐一回答：
- 它们各自的隐式操作数是什么？
- 分别如何影响 `RAX`、`RDX` 与标志位（特别注意 `ROL` 移位计数为 `1` vs 大于 `1` 时 `OF` 的区别！）？

<details><summary>点击查看参考答案与解析</summary>

通过查阅 Intel SDM Volume 2 对应词条（`CBW/CWDE/CDQE`、`CWD/CDQ/CQO`、`RCL/RCR/ROL/ROR`），可迅速得到以下权威结论：

1. **`CDQE`（Convert Doubleword to Quadword，机器码 `48 98`，AT&T 记作 `cltq`）**：
   - **隐式操作数**：仅 `EAX` → `RAX`（Op/En = `ZO`，零显式操作数）。
   - **Operation**：`RAX := SignExtend(EAX);`（把 32 位 `EAX` 符号扩展到 64 位 `RAX`，功能等同于 `movsxd rax, eax` 但少 1 字节！）。
   - **Flags Affected**：`None`（不影响任何标志位）。
2. **`CQO`（Convert Quadword to Octaword，机器码 `48 99`，AT&T 记作 `cqto`）**：
   - **隐式操作数**：读 `RAX` 符号位（第 63 位），写满整个 **`RDX`**（组成 128 位被除数 `RDX:RAX`）。
   - **Operation**：若 `RAX >= 0`（bit 63 为 0）则 `RDX := 0`；若 `RAX < 0`（bit 63 为 1）则 `RDX := 0xFFFFFFFFFFFFFFFF`。它在有符号 64 位除法 `IDIV` 前几乎必现！
   - **Flags Affected**：`None`。
3. **`ROL r/m32, imm8`（Rotate Left 循环左移）**：
   - **Operation**：把 32 位寄存器或内存的最高位循环移出并补回到最低位（SHA-256、MD5、ChaCha20、AES 及大量恶意软件字符串解密算法的招牌特征！）。
   - **Flags Affected（经典 SDM 精细规则！）**：
     - 若移位计数（经掩码 `& 0x1F` 后）等于 `0`：**所有标志位均保持不变**；
     - 若计数不为 `0`：`CF` 设为**最后一次移出的那一位**（即旋转后新的最低位 `bit 0`）；
     - **`OF` 仅在单比特循环（计数 == 1）时有定义**（`OF = MSB(result) XOR CF`）；当移位计数 **> 1**（如 `rol eax, 5`）时，**`OF` 为 `Undefined`**！
     - `SF`、`ZF`、`AF`、`PF` 始终保持不变（`Unchanged`）。

</details>

<!-- NEXT_STEP_NAV_START -->
---

> ⬅️ 上一课：[炫酷指令 `REP MOVS` 深度收束——`Journey2memcpy.c` 进…](./59-cool-instructions-rep-movs-journey2memcpy-c-explanation-2.md) ｜ 📖 [本课目录](./README.md) ｜ ➡️ 下一课：[从“读汇编”迈向“写汇编”——手写 x86-64 汇编导论与工具链全景](./61-writing-assembly-intro-architecture-1001-x86-64-assembly.md)
