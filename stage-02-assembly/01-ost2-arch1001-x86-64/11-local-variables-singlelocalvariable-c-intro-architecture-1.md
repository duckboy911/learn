# 第 11 课：局部变量导学与 `SingleLocalVariable.c` 实操任务（Local Variables: SingleLocalVariable.c Intro - Architecture 1001: x86-64 Assembly）

> 📍 **当前位置**：[首页](../../README.md) › [🧭 通关向导](../../LEARNING-PATH.md) › [阶段 2](../README.md) › [2.1 x86-64 汇编主课（OST2 Arch1001）](./README.md) › 第 11 / 69 课

> | 项目 | 内容 |
> | :--- | :--- |
> | **所属阶段** | [阶段 2：汇编入门（x86-64 主线 & ARM 选修）](../README.md) |
> | **所属课程** | [2.1 x86-64 汇编主课 — OST2 Architecture 1001](./README.md)（第 11 / 69 课） |
> | **原视频 / 课程直达** | [Local Variables: SingleLocalVariable.c Intro（YouTube）](https://www.youtube.com/watch?v=I4esp6c9ZIo&list=PLUFkSN0XLZ-m9B0DhHjkXd8foIMuZO1Gd&index=11) ｜ [OST2 官方免费课程页](https://ost2.fyi/Arch1001) |
> | **时长 / 章节范围** | `1:22`（原课程「Local Variables 局部变量」模块开篇导学与动手实验布置） |
> | **前置知识** | 第 3–4 课（x86-64 通用寄存器与约定）、第 6–8 课（栈机制与 `push`/`pop`/`add`/`sub`/`call`/`ret`/`mov`）、第 9–10 课（单步追踪与 Visual Studio 调试入门） |
> | **资料溯源与严谨度** | 基于本集原视频元数据与对应核心逆向技术原理编写，原样本逐帧细节与偏移请对照原视频；文内教学示例 `SingleLocalVariable.c` 的 Linux 反汇编、机器码字节与 GDB 调试输出均在本地 Linux x86-64（GCC 13.3 / GNU objdump 2.42 / GDB 15.0）下实测验证，Windows x64 MSVC 行为按官方 ABI 与课程标准教学模型对照说明。 |

> **为什么一段只有 1 分 22 秒的 Intro 课值得单开一篇教材讲透？**
> 在 OST2 Architecture 1001 的教学设计中，Xeno Kovah 坚持**“先自己动手单步调试并发现困惑，再听原理拆解（Active Learning）”**的心法。第 10 课之前，你接触的程序只做了一件事——直接把常量塞进 `EAX` 返回，几乎不涉及读写内存；而从本课的 `SingleLocalVariable.c` 开始，**C 语言的“局部变量”首次进入视野，汇编世界里的两大核心概念——栈上内存分配（Stack Allocation）与内存间接寻址（`[...]` + `PTR` 宽度修饰符）——将同时登场**。本课为你备齐全部前置概念与跨平台实验手册，确保你在进入第 12 课逐行拆解之前，已经能亲手把代码编译出来、单步走完，并带着精准的问题意识去观察每一个栈字节的变化。

---

## 本节学习目标

完成本课阅读与前置动手实验后，你应当能够：

1. **看懂局部变量带来的汇编范式跃迁**：理解为什么在 C 代码中多写一句 `int i = 0xbeef;`，编译器就不再只用寄存器，而是必须在当前函数的**栈帧（Stack Frame）**中开辟内存槽位。
2. **掌握 Intel 语法的内存寻址核心记号 `r/m` 与 `[...]`**：能一眼区分寄存器直读写（`mov eax, ebx`）与内存解引用（`mov eax, DWORD PTR [rsp]`），并能流畅对照 **Intel 语法**与 **AT&T 语法**的写法差异。
3. **建立数据宽度修饰符与寄存器别名的映射直觉**：熟练区分 `BYTE PTR`（1 字节）、`WORD PTR`（2 字节）、`DWORD PTR`（4 字节）、`QWORD PTR`（8 字节）分别对应的 C 类型及 `AL/AX/EAX/RAX` 寄存器切片。
4. **独立完成 `SingleLocalVariable.c` 的无优化编译与单步调试实验**：能够在 Visual Studio（Windows x64）或 Linux `gcc -O0` + `objdump` + `gdb` 环境中下断点、单步执行并查看 `RSP`/`RBP` 指向的栈内存原始字节。
5. **形成逆向观察清单（发现“悬念”）**：在自己单步跟踪的过程中，主动捕捉编译器多分配栈空间（如给 4 字节 `int` 分配 16 或 24 字节）、Linux Red Zone 与 Windows Shadow Space 差异、以及 `-O0` 与 `-O2` 优化天壤之别等关键现象，为第 12 课讲解与第 13–16 课的 *Mystery Listery 3* 做好铺垫。

---

## 核心英文术语对照表

| 英文术语 | 中文含义 | 本课核心理解 |
| :--- | :--- | :--- |
| **Local Variable** | 局部变量 | 在函数体内声明、作用域仅限该函数内部、生命周期随函数调用开始与返回结束的变量，未优化时通常存放在栈上 |
| **Stack Frame** | 栈帧 | 每次函数调用在栈上划分出的专属活动记录区域，用于存放返回地址、保存的寄存器与局部变量 |
| **Stack Allocation** | 栈空间分配 | 通过减小栈顶指针（`sub rsp, N`）向低地址方向拓展栈空间的过程；回收时则反向加上相同值（`add rsp, N`） |
| **Operand (`r/m`)** | 操作数（寄存器/内存） | Intel 手册中常见的通用记号，`r/m32` 表示该位置既可以是 32 位寄存器（如 `eax`），也可以是 32 位内存地址（如 `DWORD PTR [rsp]`） |
| **Memory Dereference (`[...]`)** | 内存解引用 | Intel 汇编中方括号表示“取出寄存器或表达式所指地址处的内存内容”，语义等价于 C 语言的指针解引用 `*ptr` |
| **Size Directive (`PTR`)** | 数据宽度修饰符 | 如 `BYTE PTR` / `WORD PTR` / `DWORD PTR` / `QWORD PTR`，向汇编器与阅读者明确本次内存读写的字节数 |
| **Immediate Value (`imm`)** | 立即数 | 直接硬编码在指令机器码里的常量数字（如 `0xbeef`、`0x10`），不来自寄存器也不来自内存 |
| **Leaf Function** | 叶函数 | 函数体内部不再调用任何其他函数的“调用链末端函数”，编译器常对其应用更精简的栈帧策略 |
| **Shadow Space / Home Space** | 影子空间（主空间） | Windows x64 调用约定要求调用者在 `call` 前额外预留的 32 字节（`0x20`）栈空间，供被调用者保存前 4 个寄存器参数 |
| **Red Zone** | 红区 | System V AMD64（Linux/macOS）ABI 规定位于 `RSP` 下方的 128 字节安全区，叶函数可直接在此存局部变量而无需 `sub rsp` |
| **Unoptimized Build (`/Od` / `-O0`)** | 零优化编译 | 禁用编译器优化的构建模式，强迫编译器把每个 C 局部变量老实落盘到栈内存中，最适合初学汇编与源码逐行对照 |
| **Little-Endian** | 小端字节序 | x86-64 架构采用的多字节存储规则：数值的最低有效字节（LSB）存放在最低内存地址，例如 `0x0000beef` 存为 `ef be 00 00` |

---

## 一、从“裸返回值”到“局部变量”：`SingleLocalVariable.c` 长什么样？

回顾第 9–10 课的最简示例：当时函数体只有一行 `return 0xbeef;`（或类似的常量返回），编译器根本不需要往内存里写任何数据——只需一条 `mov eax, 0xbeef` 把立即数放进返回值寄存器 `EAX`，紧接着 `ret` 即可结束。

进入第 11 课「Local Variables（局部变量）」模块后，OST2 Arch1001 引入了新的教学样本 **`SingleLocalVariable.c`**。它在 C 源码层面只比上一章多了一行变量声明，却瞬间打开了“内存与栈帧”的大门：

```c
// SingleLocalVariable.c —— OST2 Arch1001 局部变量模块入门示例
int func(void) {
    int i = 0xbeef;   // 声明并初始化一个 32 位有符号整型局部变量 i（占 4 字节）
    return i;         // 读取局部变量 i 的值作为函数返回值
}

int main(void) {
    return func();    // 调用 func()，并将其返回值作为进程退出码返回
}
```

### 为什么偏偏选 `0xbeef` 作为测试值？

在逆向工程与底层教学（尤其是 Xeno Kovah 的 OST2 课程）中，你经常会看到 `0xbeef`、`0xdeadbeef`、`0xcafebabe`、`0x1337` 这类**十六进制“魔数”（Magic Values）**，而不是 `1` 或 `42`：

1. **在内存十六进制转储（Hex Dump）中极其显眼**：栈内存中往往混杂着大量 `0x00`、`0x01` 和指针地址，而 `ef be 00 00`（小端序的 `0x0000beef`）能在满屏字节里让你一秒锁定局部变量 `i` 的藏身之处。
2. **直观检验字节序与宽度**：`0xbeef` 的高字节是 `0xbe`、低字节是 `0xef`，而且作为 32 位 `int` 时前面还补了两个 `0x00` 字节；观察内存时，你能立刻确认它到底是占 2 字节（`WORD`）还是 4 字节（`DWORD`），以及是否按小端序倒排。

### 整体学习与实验路线图

为了把本课（Intro）与第 12 课（Explanation）衔接成完整的自学闭环，整个“局部变量初探”遵循下面这条标准逆向分析链路：

```mermaid
flowchart LR
    A["1. 阅读 SingleLocalVariable.c"] --> B["2. 零优化编译 (-O0 或 /Od)"]
    B --> C["3. 静态反汇编观察 RSP 与 RBP 寻址"]
    C --> D["4. 调试器单步追踪 RSP 与栈字节"]
    D --> E["5. 记录编译器怪癖与待解悬念"]
    E --> F["6. 进入第 12 课逐行原理精讲"]
```

---

## 二、迎接新语法：内存操作数（`r/m`）、方括号解引用与 `PTR` 宽度

在动手编译之前，必须先提前解锁你在反汇编窗口里马上会碰到的**全新 `mov` 形态**。

在第 8 课学习 `mov` 指令时，你主要见过两种最基础的组合：
- **寄存器 ← 立即数**（`mov r, imm`）：例如 `mov eax, 0xbeef`
- **寄存器 ← 寄存器**（`mov r, r`）：例如 `mov rbp, rsp`

而在 `SingleLocalVariable.c` 的反汇编里，你会首次密集见到**涉及内存的操作数**——Intel 官方手册称之为 **`r/m`（Register or Memory）**：
- **内存 ← 立即数**（`mov m, imm`）：把局部变量初值写入栈槽，例如 `mov DWORD PTR [rsp], 0xbeef`
- **寄存器 ← 内存**（`mov r, m`）：把局部变量从栈槽读回返回值寄存器，例如 `mov eax, DWORD PTR [rsp]`
- **内存 ← 寄存器**（`mov m, r`）：把寄存器里的数据存回栈槽，例如 `mov QWORD PTR [rsp+0x8], rax`

> [!WARNING]
> **x86-64 的铁律：绝不存在 `mov [mem1], [mem2]`！**
> x86-64 架构下的单条 `mov` 指令**禁止两个操作数同时访问内存**（内存到内存的拷贝必须借助通用寄存器中转，或者使用后续第 57 课才会学到的专用串操作指令 `rep movs`）。同时，除了极少数特例（如 `movabs rax, imm64`），`mov QWORD PTR [mem], imm` 只能编码**32 位带符号扩展的立即数**，不能直接把一个完整的 64 位大立即数（如 `0x1122334455667788`）一条指令塞进内存——必须先加载到 64 位寄存器 `RAX`，再 `mov QWORD PTR [mem], rax`。

### 1. 读懂 Intel 语法的 `[...]`：它就是 C 语言的指针 `*`

在 Intel 语法（Visual Studio、IDA Pro、Ghidra、x64dbg 以及 `objdump -M intel` 的默认/推荐风格）中，**方向永远是 `目标, 源`（`dest, src`）**，而**方括号 `[...]` 的含义就是“把里面的数值当成内存地址去解引用”**：

| 汇编指令（Intel 语法） | 含义拆解 | 等价的 C 语言指针语义 |
| :--- | :--- | :--- |
| `mov rax, rsp` | 把 `rsp` 寄存器里保存的**地址数字本身**复制给 `rax`（不访问内存） | `uint64_t rax = (uint64_t)rsp;` |
| `mov eax, DWORD PTR [rsp]` | 到 `rsp` 指向的内存地址读取 **4 字节**放入 `eax` | `uint32_t eax = *(uint32_t *)rsp;` |
| `mov DWORD PTR [rsp+0xc], 0xbeef` | 先算出地址 `rsp + 0xc`，再往该地址写入 **4 字节** `0x0000beef` | `*(uint32_t *)((uint8_t *)rsp + 0xc) = 0xbeef;` |
| `mov DWORD PTR [rbp-0x4], 0xbeef` | 先算出地址 `rbp - 0x4`，再往该地址写入 **4 字节** `0x0000beef` | `*(uint32_t *)((uint8_t *)rbp - 0x4) = 0xbeef;` |

### 2. 为什么必须写 `DWORD PTR`？——宽度修饰符与寄存器切片全表

思考一个问题：假设汇编器看到下面这条指令：

```asm
mov [rsp], 0xbeef    ; 错误！歧义写法，汇编器无法确定要写几个字节！
```

`0xbeef` 既可以当成 2 字节（`0xbeef`）、也可以当成 4 字节（`0x0000beef`），甚至可以当成 8 字节（`0x000000000000beef`）写入 `[rsp]`！由于目标 `[rsp]` 只是一个内存地址（没有自带宽度信息），源操作数 `0xbeef` 又是立即数（也没有固定宽度），CPU 必须知道到底要覆盖从 `rsp` 开始的连续几个字节，否则可能把旁边别的变量踩坏。

因此，Intel 语法用 **`<宽度> PTR`** 来消除歧义：

| Intel 宽度修饰符 | AT&T 指令后缀 | 字节数 | 位数 | 常见对应 C 类型（x86-64） | 对应 `RAX` 家族寄存器别名 |
| :--- | :---: | :---: | :---: | :--- | :--- |
| **`BYTE PTR`** | `b` (`movb`) | 1 字节 | 8-bit | `char` / `int8_t` / `uint8_t` | `AL`（低 8 位） / `AH`（次低 8 位） |
| **`WORD PTR`** | `w` (`movw`) | 2 字节 | 16-bit | `short` / `int16_t` / `uint16_t` | `AX`（低 16 位） |
| **`DWORD PTR`** | `l` (`movl`) | 4 字节 | 32-bit | `int` / `int32_t` / `uint32_t` / `float` | `EAX`（低 32 位；**写入时自动清零高 32 位**） |
| **`QWORD PTR`** | `q` (`movq`) | 8 字节 | 64-bit | `long long` / `int64_t` / 指针 `void *` | `RAX`（完整 64 位） |

```text
64 位寄存器 RAX 与不同 PTR 宽度的视觉对应关系：
位编号: 63                              32 31              16 15      8 7       0
       +----------------------------------+------------------+---------+---------+
RAX:   |     高 32 位 (写 EAX 时清零)     |   EAX 高 16 位   |   AH    |   AL    |  <- QWORD PTR (8 B)
       +----------------------------------+------------------+---------+---------+
                                          |<---------- EAX (32-bit) ------------>|  <- DWORD PTR (4 B)
                                                             |<-- AX (16-bit) -->|  <- WORD  PTR (2 B)
                                                                       |<- AL -->|  <- BYTE  PTR (1 B)
```

> [!TIP]
> **逆向视角衔接：用 `PTR` 宽度直接反推原始 C 变量类型！**
> 当你分析一个被去除了调试符号（Stripped）的二进制文件时，源码里的 `int`、`short`、`char`、`void *` 名字全都消失了。你在 Ghidra 或 IDA 的汇编列表里看到 `mov DWORD PTR [rbp-0x4], 0xbeef`，就能立刻推断出偏移 `-0x4` 处大概率是一个 **4 字节整数**；如果看到 `mov QWORD PTR [rbp-0x10], rax`，就能迅速怀疑这是一个 **64 位整数或指针**。后续在反编译器里手动修正变量类型（`Ctrl+L` / `Y`）时，`PTR` 宽度是最直接的一手证据。

### 3. Intel 语法 vs AT&T 语法快速对照

由于 OST2 Arch1001 全程使用 **Intel 语法**，而 Linux 下的 `objdump` 与 `gdb` 默认输出 **AT&T 语法**，在开始实验前务必把两者最容易看反的 4 处差异刻进脑海：

| 对比维度 | Intel 语法（本课主线 / MSVC / IDA / x64dbg） | AT&T 语法（GNU `objdump` / `gdb` 默认） |
| :--- | :--- | :--- |
| **操作数顺序** | **`目标, 源`**（`dest, src`） | **`源, 目标`**（`src, dest`） |
| **寄存器前缀** | 无前缀：`eax`、`rsp`、`rbp` | 必须加 `%`：`%eax`、`%rsp`、`%rbp` |
| **立即数前缀** | 无前缀：`0xbeef` 或 `0BEEFh` | 必须加 `$`：`$0xbeef` |
| **内存解引用** | 方括号加减：`DWORD PTR [rbp-0x4]` | 圆括号前置偏移：`-0x4(%rbp)`，宽度写在助记符后缀 `movl` |
| **完整示例** | `mov DWORD PTR [rbp-0x4], 0xbeef` | `movl $0xbeef, -0x4(%rbp)` |

---

## 三、提前预览：四种常见整型局部变量在反汇编中长什么样？

为了让你在动手实验时一眼认出不同大小的局部变量，我们用本地 `gcc 13.3` 编译一段包含 `int8_t`、`int16_t`、`int32_t`、`int64_t` 的对照代码（使用 `-O0 -mno-red-zone -fomit-frame-pointer` 让它采用经典的 `sub rsp` / `add rsp` 模式），直接观察 `objdump -d -M intel` 的真实输出：

```c
// types_demo.c —— 四种宽度局部变量的栈存储对照
#include <stdint.h>

int8_t  f_byte(void)  { int8_t  a = 0x42; return a; }
int16_t f_word(void)  { int16_t b = 0x1234; return b; }
int32_t f_dword(void) { int32_t c = 0xbeef; return c; }
int64_t f_qword(void) { int64_t d = 0x1122334455667788LL; return d; }

int main(void) {
    return (int)(f_byte() + f_word() + f_dword() + f_qword());
}
```

编译与反汇编命令：

```bash
gcc -O0 -mno-red-zone -fomit-frame-pointer -fno-pie -no-pie types_demo.c -o types_demo
objdump -d -M intel types_demo | awk '/<f_(byte|word|dword|qword)>:/,/^$/'
```

**实测反汇编输出（Linux x86-64 GCC 13.3，Intel 语法）**：

```asm
0000000000401106 <f_byte>:
  401106: f3 0f 1e fa             endbr64                          ; Intel CET 间接跳转保护标记（可先忽略）
  40110a: 48 83 ec 10             sub    rsp,0x10                  ; 栈顶下移 16 字节，开辟栈帧
  40110e: c6 44 24 0f 42          mov    BYTE PTR [rsp+0xf],0x42   ; 写入 1 字节 0x42 到 [rsp+0xf]
  401113: 0f b6 44 24 0f          movzx  eax,BYTE PTR [rsp+0xf]    ; 零扩展读取 1 字节到 eax
  401118: 48 83 c4 10             add    rsp,0x10                  ; 回收 16 字节栈帧
  40111c: c3                      ret                              ; 返回调用者

000000000040111d <f_word>:
  40111d: f3 0f 1e fa             endbr64
  401121: 48 83 ec 10             sub    rsp,0x10
  401125: 66 c7 44 24 0e 34 12    mov    WORD PTR [rsp+0xe],0x1234 ; 写入 2 字节（机器码末两字节 34 12 为小端序）
  40112c: 0f b7 44 24 0e          movzx  eax,WORD PTR [rsp+0xe]    ; 零扩展读取 2 字节到 eax
  401131: 48 83 c4 10             add    rsp,0x10
  401135: c3                      ret

0000000000401136 <f_dword>:
  401136: f3 0f 1e fa             endbr64
  40113a: 48 83 ec 10             sub    rsp,0x10
  40113e: c7 44 24 0c ef be 00 00 mov    DWORD PTR [rsp+0xc],0xbeef ; 写入 4 字节（ef be 00 00 小端序）
  401146: 8b 44 24 0c             mov    eax,DWORD PTR [rsp+0xc]    ; 读取 4 字节到 eax（并清零 rax 高 32 位）
  40114a: 48 83 c4 10             add    rsp,0x10
  40114e: c3                      ret

000000000040114f <f_qword>:
  40114f: f3 0f 1e fa             endbr64
  401153: 48 83 ec 10             sub    rsp,0x10
  401157: 48 b8 88 77 66 55 44    movabs rax,0x1122334455667788     ; 64 位大立即数必须先经由 rax 中转
          33 22 11
  401161: 48 89 44 24 08          mov    QWORD PTR [rsp+0x8],rax    ; 再把 rax 的 8 字节写入 [rsp+0x8]
  401166: 48 8b 44 24 08          mov    rax,QWORD PTR [rsp+0x8]    ; 读回 8 字节到 rax 返回
  40116b: 48 83 c4 10             add    rsp,0x10
  40116f: c3                      ret
```

仔细看上面 4 个函数，你会瞬间捕捉到两个耐人寻味的细节：
1. **无论局部变量是 1 字节、2 字节、4 字节还是 8 字节，编译器清一色执行了 `sub rsp, 0x10`（分配了 16 字节）**，并且分别放在了 `rsp+0xf`、`rsp+0xe`、`rsp+0xc`、`rsp+0x8`（各自末尾恰好贴着 `rsp+0x10` 边界）！
2. 观察 `f_word` 和 `f_dword` 的机器码尾端：`0x1234` 在指令里编码为 `34 12`，`0xbeef` 编码为 `ef be 00 00`，这就是 **Little-Endian 小端序** 在指令流和栈内存中的双重现身！

---

## 四、本课实操任务手册：在你的机器上亲手复现 `SingleLocalVariable.c`

OST2 第 11 课的核心目的是让你**先自己跑一遍实验、再带着问题进第 12 课**。下面同时给出 **方案 A（Windows + Visual Studio，贴近原视频环境）** 与 **方案 B（Linux + GCC + objdump + GDB，零依赖本地复现）**。

### 方案 A：Windows + Visual Studio（复刻原课演示环境）

1. **打开工程与项目配置**：
   - 在 Visual Studio（如 VS 2019 / VS 2022）中打开 OST2 课程工程（或新建一个空的 C 控制台项目，添加 `SingleLocalVariable.c` 并贴入本课第一章源码）。
   - 顶部工具栏切换为 **`Debug`** + **`x64`**（务必确认不是 `x86`/32 位，也不是 `Release`）。
   - 右键项目 → `Properties` → `C/C++` → `Optimization` → 确认优化为 **`Disabled (/Od)`**；同时在 `C/C++` → `Code Generation` 中，OST2 课程通常还会关闭 `Basic Runtime Checks (/RTC1)` 与 `Security Check (/GS-)`，以消除多余的调试填充指令（如 `rep stos` 填充 `0xCCCCCCCC` 与 Stack Cookie 检查），让汇编保持最干净的教学形态。
2. **下断点并开启关键调试窗口**：
   - 在 `main()` 中的 `return func();` 处按 **`F9`** 下断点，按 **`F5`** 启动调试。
   - 命中断点后，按 **`Ctrl+Alt+D`**（或菜单 `Debug → Windows → Disassembly`）打开反汇编窗口；右键反汇编窗口，确认勾选 `Show Address`、`Show Code Bytes`（推荐取消勾选 `Show Symbol Names`，以便直接看原始寄存器偏移 `[rsp]` 而不是 Visual Studio 自动替换成的变量名 `[i]`！）。
   - 依次打开 **`Registers`（寄存器窗口：`Ctrl+Alt+G`）** 与 **`Memory 1`（内存窗口：`Ctrl+Alt+M, 1`）**，在 Memory 1 地址栏输入 `rsp`，右键选择 **4-byte Integer** 或 **1-byte Integer**（默认开启 Hexadecimal Display）视图。
3. **单步追踪（Step Into）**：
   - 在反汇编窗口获得焦点时，反复按 **`F11`（Step Into）** 逐条执行汇编指令，盯紧 `RIP`、`RSP`、`RAX` 和 Memory 1 中栈顶区域数值的变化。

> [!TIP]
> **逆向视角衔接：Visual Studio 的“符号替换陷阱”**
> Visual Studio 的反汇编窗口默认会开启 `Show Symbol Names`，把底层真实的 `mov dword ptr [rsp], 0BEEFh` 渲染成 `mov dword ptr [i], 0BEEFh`。对于刚学汇编的人来说，这会掩盖掉“局部变量本质上就是 `[rsp + 偏移]`”这一真相！实战逆向没有源码符号（PDB），你在反汇编器里看到的永远是冷冰冰的 `[rsp+0x20]` 或 `[rbp-0x14]`，所以强烈建议**在练习时关闭 `Show Symbol Names`**。

### 方案 B：Linux + GCC + objdump + GDB（推荐零成本精确复现）

如果你使用的是 Linux（或 WSL / macOS Docker 容器），只需 3 分钟就能复现出几乎一模一样的栈帧行为，而且还能对比 **带红区（默认）**、**禁用红区（`-mno-red-zone`）** 和 **禁用帧指针（`-fomit-frame-pointer`）** 三种真实编译器输出！

#### 第 1 步：创建源码并编译两个对照版本

```bash
# 1. 创建 SingleLocalVariable.c
cat << 'EOF' > SingleLocalVariable.c
int func(void) {
    int i = 0xbeef;
    return i;
}

int main(void) {
    return func();
}
EOF

# 2. 版本一：默认 GCC -O0（带 RBP 帧指针，利用 Linux 128B Red Zone）
gcc -O0 -g -fno-pie -no-pie SingleLocalVariable.c -o slv_default

# 3. 版本二：更贴近 Windows MSVC 形态（禁用红区 + 省略 RBP 帧指针，直接用 sub rsp / [rsp+offset]）
gcc -O0 -g -mno-red-zone -fomit-frame-pointer -fno-pie -no-pie SingleLocalVariable.c -o slv_rsp_style

# 4. 版本三：开启 -O2 优化（看看编译器如何“变魔术”干掉局部变量）
gcc -O2 -fno-pie -no-pie SingleLocalVariable.c -o slv_O2
```

> **编译参数说明**：`-fno-pie -no-pie` 让程序加载到固定的非随机化虚拟地址（如 `0x401106`），便于你对照笔记和单步观察；实际生产环境默认启用 PIE（地址随机化）。

#### 第 2 步：用 `objdump -d -M intel` 静态反汇编对比

```bash
# 查看默认 -O0 版本（Intel 语法）
objdump -d -M intel slv_default | awk '/<(func|main)>:/,/^$/'

# 查看类似 MSVC 的 RSP 相对寻址版本（Intel 语法）
objdump -d -M intel slv_rsp_style | awk '/<(func|main)>:/,/^$/'

# 查看 -O2 优化版本（Intel 语法）
objdump -d -M intel slv_O2 | awk '/<(func|main)>:/,/^$/'
```

**实测对比输出（Linux x86-64 GCC 13.3）**：

```asm
; ===== 版本一：slv_default（GCC -O0 默认，System V AMD64 Red Zone） =====
0000000000401106 <func>:
  401106: f3 0f 1e fa             endbr64
  40110a: 55                      push   rbp                      ; 保存调用者的帧指针
  40110b: 48 89 e5                mov    rbp,rsp                  ; 建立当前函数的帧指针基准
  40110e: c7 45 fc ef be 00 00    mov    DWORD PTR [rbp-0x4],0xbeef ; 直接在红区 [rbp-4] 写 i（没有 sub rsp！）
  401115: 8b 45 fc                mov    eax,DWORD PTR [rbp-0x4]  ; 读回 i 放入 eax 返回
  401118: 5d                      pop    rbp                      ; 恢复调用者的帧指针
  401119: c3                      ret                             ; 弹出返回地址并跳回 main

; ===== 版本二：slv_rsp_style（GCC -O0 -mno-red-zone -fomit-frame-pointer） =====
0000000000401106 <func>:
  401106: f3 0f 1e fa             endbr64
  40110a: 48 83 ec 10             sub    rsp,0x10                 ; 显式向低地址开辟 16 字节栈空间
  40110e: c7 44 24 0c ef be 00 00 mov    DWORD PTR [rsp+0xc],0xbeef ; 把 0xbeef 写入 [rsp+0xc]
  401116: 8b 44 24 0c             mov    eax,DWORD PTR [rsp+0xc]  ; 从 [rsp+0xc] 读回 4 字节至 eax
  40111a: 48 83 c4 10             add    rsp,0x10                 ; 回收 16 字节栈空间
  40111e: c3                      ret                             ; 返回 main

; ===== 版本三：slv_O2（GCC -O2 优化） =====
0000000000401120 <func>:
  401120: f3 0f 1e fa             endbr64
  401124: b8 ef be 00 00          mov    eax,0xbeef               ; 局部变量和栈帧被彻底优化消失！
  401129: c3                      ret
```

#### 第 3 步：在 GDB 中开启 Intel 语法并手动单步走一遍

启动 GDB 调试 `slv_rsp_style`，输入以下交互命令（每行附中文注释）：

```gdb
# 启动命令：gdb -q ./slv_rsp_style

# 1. 切换为 Intel 语法（与课程保持一致）
set disassembly-flavor intel

# 2. 在 func 函数第一条机器指令处下断点（注意用 *func 而非 func，避免 GDB 自动跳过序言）
break *func

# 3. 运行程序，停在 func 入口
run

# 4. 查看当前即将执行的 6 条指令
x/6i $rip

# 5. 查看当前 RSP 栈顶存放的 8 字节（即 call func 压入的返回地址）
x/1gx $rsp

# 6. 单步执行（si = step instruction）跳过 endbr64 和 sub rsp, 0x10
si
si
info registers rip rsp rax

# 7. 单步执行 mov DWORD PTR [rsp+0xc], 0xbeef，立刻检查该内存的 4 个原始字节和 32 位整数视图
si
x/4bx $rsp+0xc
x/1wx $rsp+0xc

# 8. 单步执行 mov eax, DWORD PTR [rsp+0xc]，观察 RAX/EAX 变化
si
info registers rax eax

# 9. 单步执行 add rsp, 0x10 后，偷看一眼“已被回收”的旧栈槽 [rsp-0x4]！
si
x/1wx $rsp-0x4

# 10. 执行 ret 返回 main，观察 RIP 和 RSP 的变化
si
info registers rip rsp rax
```

**实测关键 GDB 输出摘录**：

```text
Breakpoint 1, 0x0000000000401106 in func ()
(gdb) x/1gx $rsp
0x7fffffffcce0: 0x0000000000401128     # <- main 函数中紧跟 call func 后的返回地址

# 执行完 sub rsp, 0x10 后：
RIP = 0x40110e, RSP = 0x7fffffffccd0   # <- RSP 精确减少了 0x10（16 字节）

# 执行完 mov DWORD PTR [rsp+0xc], 0xbeef 后：
(gdb) x/4bx $rsp+0xc
0x7fffffffccdc: 0xef  0xbe  0x00  0x00 # <- 小端序存储的 4 个原始字节！
(gdb) x/1wx $rsp+0xc
0x7fffffffccdc: 0x0000beef             # <- 按 32 位十六进制整数解读即为 0x0000beef

# 执行完 mov eax, DWORD PTR [rsp+0xc] 后：
RAX = 0x000000000000beef               # <- 写入 EAX 同时自动清零了 RAX 的高 32 位！

# 执行完 add rsp, 0x10 后：
RSP = 0x7fffffffcce0                   # <- 栈顶回到进入 func 时的位置
(gdb) x/1wx $rsp-0x4
0x7fffffffccdc: 0x0000beef             # <- 惊人发现：数据并没有被擦除，依然残留在内存中！
```

> [!WARNING]
> **GDB 新手最容易踩的两个坑**
> 1. **`break func` vs `break *func`**：直接写 `b func` 时，GDB 会利用 DWARF 调试信息自动**跳过函数序言（Prologue）**（比如直接停在 `mov DWORD PTR` 而不是 `sub rsp`），导致你错过栈空间分配的关键一步！要从函数第一条汇编指令开始跟，务必加星号写成 **`b *func`**。
> 2. **忘记切 Intel 语法**：GDB 默认使用 AT&T 语法，如果不输入 `set disassembly-flavor intel`（或把这行写进 `~/.gdbinit`），你看到的源操作数和目标操作数是完全颠倒的，极易读错数据流向。

---

## 五、带着这 5 个“待解悬念”进入第 12 课

在 OST2 的教学节奏里，第 11 课的终极价值不是直接把标准答案喂给你，而是让你通过上面的实操自己撞出“问号”。请对照你的实验记录，检查你是否发现了以下 5 个关键现象（第 12 课以及第 13–16 课的 *Mystery Listery 3* 将把它们逐一击破）：

1. **悬念一（栈空间超额分配之谜 — *Mystery Listery 3* 的引子）**：
   一个 `int i` 明明只需要 **4 字节**，为什么在 Windows MSVC x64 下 `func` 会执行 `sub rsp, 18h`（**24 字节**），而在 Linux GCC `-mno-red-zone` 下也会执行 `sub rsp, 0x10`（**16 字节**）？多出来的那些字节究竟干什么用了？
2. **悬念二（`main` 与 `func` 分配策略为何不同？）**：
   在 Windows MSVC x64 下，`main` 调用了 `func`，通常会出现 `sub rsp, 28h`（40 字节 = 32 字节 Shadow Space + 8 字节对齐）；而 `func` 没有调用任何子函数（叶函数），为什么不需要 `0x20` 字节的 Shadow Space？
3. **悬念三（Linux 的 `slv_default` 为什么连 `sub rsp` 都消失了？）**：
   同样是 `-O0` 无优化编译，为什么 Linux 默认的 `func` 只写了 `push rbp; mov rbp, rsp`，紧接着就敢往 `[rbp-0x4]`（比当前 `RSP` 还要低的地址！）写数据？难道不怕被覆盖吗？
4. **悬念四（`add rsp` 之后，旧局部变量去哪了？）**：
   你在 GDB 最后一步看到 `0x7fffffffccdc` 处依然残留着 `0x0000beef`。既然释放栈帧不会清零内存，这在真实软件安全中会引发什么漏洞？
5. **悬念五（为什么 `mov eax, DWORD PTR [...]` 改变了整个 64 位 `RAX`？）**：
   明明只往 32 位寄存器 `EAX` 写入了 4 字节，为什么原先 `RAX` 高 32 位里可能存在的脏数据全变成了 `0`？如果是往 16 位 `AX` 或 8 位 `AL` 写呢？

> [!TIP]
> **逆向视角衔接：先猜后证，是顶尖逆向工程师的日常**
> 真正面对未知恶意软件或闭源固件时，没有人会给你讲“Explanation”。训练自己在看到一段陌生汇编（哪怕只有 6 行）时，先独立列出“我看懂了什么”“我觉得反常的地方是什么”“寄存器和栈在每一步怎么变”，再去验证或查阅 ABI 手册，比被动看十个小时视频都管用。

---

## 课后动手小练习

### 练习 1：一眼识别寄存器读写 vs 内存解引用（Intel ↔ AT&T 互译）

判断下面 4 条 Intel 语法指令分别做了什么（是否访问内存？访问多少字节？），并把第 (2) 和第 (3) 条改写成 **AT&T 语法**：

1. `mov rbp, rsp`
2. `mov DWORD PTR [rsp+0x4], 0x1337`
3. `mov eax, DWORD PTR [rbp-0x8]`
4. `mov QWORD PTR [rsp], [rbp-0x8]`

<details>
<summary>点击查看参考答案与解析</summary>

1. **`mov rbp, rsp`**：**不访问内存**。仅把 64 位寄存器 `rsp` 的值复制到 `rbp` 中（纯寄存器间拷贝）。
2. **`mov DWORD PTR [rsp+0x4], 0x1337`**：**写入内存 4 字节**。计算地址 `rsp + 0x4`，将 32 位立即数 `0x00001337` 按小端序（`37 13 00 00`）写入该地址开始的 4 个连续字节。
   - **AT&T 语法**：`movl $0x1337, 0x4(%rsp)`（注意：源在前、目标在后，立即数加 `$`，寄存器加 `%`，偏移写在圆括号外，宽度 `l` 挂在指令末尾）。
3. **`mov eax, DWORD PTR [rbp-0x8]`**：**读取内存 4 字节**。从地址 `rbp - 0x8` 读取 4 字节放入 `eax`，同时 x86-64 硬件会自动把 `rax` 的高 32 位清零。
   - **AT&T 语法**：`movl -0x8(%rbp), %eax`（因为目标寄存器 `%eax` 已隐含 32 位宽度，GNU `objdump` 有时也会省略 `l` 直接打印 `mov -0x8(%rbp), %eax`）。
4. **`mov QWORD PTR [rsp], [rbp-0x8]`**：**非法指令！** x86-64 禁止单条 `mov` 同时有两个内存操作数。正确做法是经由通用寄存器中转：
   ```asm
   mov rax, QWORD PTR [rbp-0x8]   ; 先从内存读入寄存器 rax
   mov QWORD PTR [rsp], rax       ; 再从寄存器 rax 写入目标内存
   ```

</details>

---

### 练习 2：在 `SingleLocalVariable.c` 中新增第 2 个局部变量，预测并验证栈布局

修改 `SingleLocalVariable.c`，让 `func()` 包含两个局部变量：

```c
int func(void) {
    int i = 0xbeef;
    short s = 0x1234;
    return i + s;
}
```

请先**不看反汇编**做两个预测：
1. 写入 `s = 0x1234` 时，Intel 语法中的宽度修饰符会是什么？它在内存中的原始字节顺序（从低地址到高地址）是什么？
2. 在 Linux 上用 `gcc -O0 -mno-red-zone -fomit-frame-pointer -fno-pie -no-pie` 编译并用 `objdump -d -M intel` 验证你的预测，看看 `i` 和 `s` 分别落在了 `[rsp + ?]`，以及读取 `s` 与 `i` 相加前编译器用了哪条指令把 16 位有符号数扩展成 32 位？

<details>
<summary>点击查看参考答案与解析</summary>

1. **预测分析**：
   - `short` 在 x86-64 下占 **2 字节（16 位）**，因此写入指令会使用 **`WORD PTR`**（例如 `mov WORD PTR [rsp+...], 0x1234`）。
   - 受 x86-64 小端序影响，`0x1234` 在内存中从低地址到高地址的 2 个字节依次是 **`0x34`、`0x12`**。
2. **本地验证命令与核心原理**：
   ```bash
   gcc -O0 -mno-red-zone -fomit-frame-pointer -fno-pie -no-pie test_two_vars.c -o test_two_vars
   objdump -d -M intel test_two_vars | awk '/<func>:/,/^$/'
   ```
   观察反汇编你会看到：
   - 两个变量分别被分配在互不重叠的对齐偏移处（例如 `DWORD PTR [rsp+0xc]` 放 4 字节 `i`，`WORD PTR [rsp+0xa]` 放 2 字节 `s`），仍然共用同一个 `sub rsp, 0x10`（16 字节栈帧已经绰绰有余）。
   - 由于 `s` 是**有符号 16 位整数**（`short`），在与 32 位 `int i` 相加前会发生 C 语言的整数提升（Integer Promotion），编译器会使用 **`movsx eax, WORD PTR [rsp+0xa]`**（符号扩展传送，Sign-Extend）先把 16 位 `s` 扩展为 32 位，再与 `DWORD PTR [rsp+0xc]` 相加！

</details>

---

### 练习 3：思考题——为什么“单步执行时关闭优化（`-O0` / `/Od`）”对初学逆向既是帮手也是错觉？

对比本课第四章中 `slv_rsp_style`（`-O0`）与 `slv_O2`（`-O2`）的反汇编结果，思考：为什么现实中你用 Ghidra 打开商业软件或恶意样本时，经常“找不到 C 源码里写过的某些局部变量”？

<details>
<summary>点击查看参考答案与解析</summary>

1. **为什么初学必须关优化（`-O0` / `/Od`）**：关闭优化后，编译器会忠实把每一个 C 局部变量映射到一块固定的栈槽上，读写一一对应，让你能清晰建立“C 变量 ↔ 栈内存偏移 ↔ `PTR` 宽度”的心智模型。
2. **为什么开启 `-O2` 后局部变量“人间蒸发”**：在 `SingleLocalVariable.c` 里，`i = 0xbeef; return i;` 属于典型的**常量传播（Constant Propagation）+ 死存储消除（Dead Store Elimination）**。编译器证明了没人取过 `&i` 的地址，也没必要绕一圈写进内存再读出来，于是直接折叠成 `mov eax, 0xbeef; ret`——连 `func()` 本身在 `main()` 里都会被**内联（Inline）**掉！
3. **逆向启示**：分析真实 Release 程序时，**很多 C 局部变量根本不会落盘到栈上，而是全程活在寄存器里，甚至被彻底折叠成常量**；只有当寄存器不够用（Register Spilling）、变量被取地址（`&x`）、或是数组/结构体这类复合对象时，它们才一定会现身于栈帧之中。

</details>

<!-- NEXT_STEP_NAV_START -->
---

> ⬅️ 上一课：[在 Visual Studio 中单步调试汇编代码](./10-stepping-through-the-code-in-visual-studio-architecture-10.md) ｜ 📖 [本课目录](./README.md) ｜ ➡️ 下一课：[`SingleLocalVariable.c` 逐行精讲与栈帧生命周期剖析](./12-local-variables-singlelocalvariable-c-explanation-architec.md)
