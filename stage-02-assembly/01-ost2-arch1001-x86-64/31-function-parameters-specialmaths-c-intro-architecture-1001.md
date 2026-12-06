# 第 31 课：函数参数实战与 `LEA` “特殊算术”导入（Function Parameters: SpecialMaths.c Intro）

> 📍 **当前位置**：[首页](../../README.md) › [🧭 通关向导](../../LEARNING-PATH.md) › [阶段 2](../README.md) › [2.1 x86-64 汇编主课（OST2 Arch1001）](./README.md) › 第 31 / 69 课

> | 项目 | 内容 |
> | :--- | :--- |
> | **所属阶段** | [阶段 2：汇编入门（x86-64 主线 & ARM 选修）](../README.md) |
> | **所属课程** | [2.1 x86-64 汇编主课 — OST2 Architecture 1001](./README.md)（第 31 / 69 课） |
> | **原视频 / 课程直达** | [YouTube 第 31 课原视频](https://www.youtube.com/watch?v=c-9zsYNbQew&list=PLUFkSN0XLZ-m9B0DhHjkXd8foIMuZO1Gd&index=31) ｜ [OST2 官网课程主页](https://ost2.fyi/Arch1001) |
> | **时长 / 章节范围** | `4:38`（Function Parameters 函数参数模块 — `SpecialMaths.c` 导学与 `LEA` 新指令篇） |
> | **前置知识** | 第 3–8 课（通用寄存器、`PUSH/POP/MOV/ADD/SUB/CALL/RET`）、第 17–20 课（数组 SIB 寻址与结构体偏移）、第 22–30 课（参数传递、64/32 位调用约定与 Mystery Listery #1/#2 影子空间揭秘） |
> | **资料溯源与严谨度标注** | 基于本集原视频元数据与对应核心逆向技术原理编写，原样本逐帧细节与偏移请对照原视频；本课围绕 OST2 官方课程仓库 `SpecialMaths.c` 教学范式展开，所有 C 验证代码与命令均在 Linux x86-64（GCC 13.3 + objdump + GDB）环境下实测核对，并同步对照 Windows x64（MSVC）调用约定。 |

---

## 本节学习目标

完成本课学习与前置预测练习后，你应当能够做到：

1. **彻底掌握 `LEA`（Load Effective Address）指令的底层语义**：清晰区分 `LEA` 与 `MOV` 在“是否真正访问内存”上的根本差异，熟记有效地址计算公式 `Base + Index * Scale + Displacement`（其中 `Scale ∈ {1, 2, 4, 8}`）。
2. **洞悉“Special Maths（特殊算术）”编译器惯用法**：理解为什么编译器明明在处理纯整数运算（如 `2 * argc + a`、`3 * x`、`5 * x`），却经常不生成 `MUL`/`IMUL` 或多条 `ADD`，而是偏爱用单条 `LEA` 指令完成乘法加偏移，并且明确 **`LEA` 绝不修改任何 `RFLAGS` 标志位**。
3. **打通 `main(int argc, char** argv)` 的底层内存模型**：能徒手画出命令行参数二级指针 `char** argv` 在内存中的两级跳转结构，说清 `argv[1]` 为何对应偏移 `+0x8` 字节，以及 `atoi()` 如何将 ASCII 字符串转换为 32 位有符号整数。
4. **精准对比 Windows x64 与 Linux System V AMD64 对 `SpecialMaths.c` 的传参差异**：准确指出 `argc`、`argv` 以及调用 `atoi(argv[1])` 时两个 ABI 各自使用的寄存器（`ECX/RDX` vs `EDI/RSI`）、Shadow Space（影子空间）需求，以及为什么跨函数调用前必须保存 `argc`。
5. **完成第 32 课拆解前的“先预测、后验证”闭环**：在不看反汇编之前，独立预判 `SpecialMaths.c` 栈帧中需要哪些槽位、会发生几次寄存器备份与内存解引用。

---

## 核心英文术语对照表

| 英文术语 | 中文含义 | 本课核心理解 |
| :--- | :--- | :--- |
| **`LEA` (Load Effective Address)** | 加载有效地址指令 | 计算方括号内寻址表达式的数值结果并存入目标寄存器，**绝不读取内存，也不修改标志位** |
| **Effective Address (EA)** | 有效地址 | 由 `Base + Index * Scale + Displacement` 算出的地址数值；在 `MOV` 中用于访存，在 `LEA` 中直接作为结果输出 |
| **SIB Addressing (`Scale-Index-Base`)** | 比例变址基址寻址 | x86-64 核心寻址模式 `[base + index*scale + disp]`，比例因子 `scale` 硬件限定仅支持 `1`、`2`、`4`、`8` |
| **Dereference** | 解引用 | 把寄存器中的数值当作内存地址，真正去 RAM 中读取或写入该地址处的数据（`MOV` 会解引用，`LEA` 不会） |
| **Command-Line Arguments (`argc`, `argv`)** | 命令行参数 | 操作系统启动程序时传入 `main` 的两个参数：`argc` 为参数个数（`int`），`argv` 为字符串指针数组（`char**`） |
| **Double Pointer (`char**`)** | 二级指针 / 指针数组 | 指向“指针数组首元素”的指针；在 x86-64 上每个元素是 8 字节的 `char*`，因此 `argv[i]` 位于 `argv + i * 8` |
| **`atoi()` (ASCII to Integer)** | 字符串转整数库函数 | C 标准库 `<stdlib.h>` 函数，接收一个以 `'\0'` 结尾的 `char*` 数字字符串，返回对应的 32 位 `int` |
| **Caller-Saved (Volatile) Register** | 调用者保存（易失）寄存器 | 被调用函数可随意覆盖的寄存器（如 `RAX/RCX/RDX` 等；注意：`RDI/RSI` 仅在 System V AMD64 下为易失寄存器，在 Windows x64 下属于非易失寄存器）；若跨 `CALL` 仍需其值，调用者须提前备份 |
| **Callee-Saved (Non-Volatile) Register** | 被调用者保存（非易失）寄存器 | 函数返回前必须恢复原值的寄存器（两套 ABI 均包含 `RBX/RBP/R12–R15`，Windows x64 还额外包含 `RDI/RSI`）；优化编译器常把跨调用变量放进 `RBX` |
| **Shadow Space (Home Space)** | 影子空间（归位区） | Windows x64 ABI 强制要求调用者在 `CALL` 前预留的 32 字节（`0x20`）栈空间，供被调函数回存前 4 个寄存器参数 |
| **System V AMD64 ABI** | Linux/macOS x86-64 调用约定 | 整数/指针前 6 参数依次用 `RDI/RSI/RDX/RCX/R8/R9` 传递，**无需 Shadow Space**，返回值存于 `RAX/EAX` |
| **Microsoft x64 ABI** | Windows x64 调用约定 | 整数/指针前 4 参数依次用 `RCX/RDX/R8/R9` 传递，**必须预留 32 字节 Shadow Space**，返回值存于 `RAX/EAX` |
| **Implicit Zero-Extension** | 32 位写入隐式零扩展 | x86-64 铁律：向 32 位寄存器（如 `EDX`/`EAX`）写入结果（包括 `lea edx, [...]`）会自动把高 32 位清零 |

---

## 一、承前启后：从 Mystery Listery #1 收官到 `SpecialMaths.c`

在上一课（第 30 课 `Mystery Listery 1 Solved`）中，我们终于解开了课程最早埋下的悬疑清单第一号谜题——为什么 Windows x64 下哪怕一个看似空无一物的 `main()` 在调用子函数前，也会莫名其妙地执行 `sub rsp, 28h`：其中 **`20h`（32 字节）是 Windows x64 ABI 强制预留的 Shadow Space**，另外 **`8h`（8 字节）则用于抵消 `CALL` 压入返回地址带来的偏移，确保 `RSP` 严格落在 16 字节边界上**。

至此，“函数参数传递”模块的所有基础拼图都已就位：
- 第 22–25 课：我们看懂了 1 个参数（`Pass1Parameter.c`）与超多参数溢出到栈上（`TooManyParameters.c`）；
- 第 27–29 课：我们系统梳理了 64 位（Microsoft x64 vs System V AMD64）与 32 位（`cdecl`/`stdcall`/`fastcall`）调用约定；
- 第 30 课：我们彻底打通了 Shadow Space 与 16 字节对齐。

现在，第 31 课与第 32 课将用一个极其经典、全篇只有 **8 行 C 代码** 的程序 **`SpecialMaths.c`**，作为函数参数模块的“压轴大考”。它一箭三雕，同时把三件在真实逆向工程中高频出现的关键技术揉进了一起：

1. **真实世界的命令行入参**：第一次把 `main(int argc, char** argv)` 带入反汇编视野，展示“传入二级指针 → 索引元素 → 再把结果作为参数传给外部标准库函数 `atoi()`”的完整链路；
2. **跨函数调用的变量生存期保护**：`main` 既要先调用 `atoi(argv[1])`，又要在 `atoi` 返回后继续使用最初传入的 `argc`——易失寄存器被子函数破坏的问题第一次真实爆发；
3. **引出 x86-64 最具迷惑性、也最常被初学者读错的王牌指令：`LEA`（Load Effective Address）**——这正是文件名为什么叫 `SpecialMaths.c`（“特殊算术”）的真正由来！

### 本课核心源码：`SpecialMaths.c`

以下是 OST2 Architecture 1001 官方课程代码仓库中的 `SpecialMaths.c` 教学范式源码（已补充逐行中文注释）：

```c
// SpecialMaths.c — OST2 Arch1001 函数参数模块收官与 LEA 指令核心示例
#include <stdlib.h>                      // 引入标准库函数 atoi() 的函数原型声明

int main(int argc, char** argv) {        // argc: 命令行参数个数(int)；argv: 参数字符串指针数组(char**)
    int a;                               // 声明 4 字节局部整型变量 a（未初始化）

    // reminder: atoi() converts an ASCII string to an integer
    a = atoi(argv[1]);                   // 取出第 1 个用户参数字符串 argv[1]，调用 atoi() 转为 int 存入 a

    return 2 * argc + a;                 // 计算 2 * argc + a，并以 32 位 int 返回（放入 EAX）
}
```

别看它只有短短几行，试着在脑海里问自己三个问题：
- 当我们在命令行敲下 `./special 42` 时，操作系统到底往 `main` 的寄存器里塞了什么？`argc` 是 `1` 还是 `2`？
- `argv[1]` 是一次内存读取，还是两次内存读取？它的字节偏移为什么是 `+8` 而不是 `+1` 或 `+4`？
- `return 2 * argc + a;` 这句简单的数学表达式，编译器会老老实实用 `imul`（乘法指令）去算 `2 * argc` 吗？如果反汇编里出现一行 `lea edx, [rax+rax*1]` 或 `lea eax, [rax+rbx*2]`，它是在读内存吗？

答案全部藏在接下来的三大核心原理中！

---

## 二、新指令核心精讲：`LEA`（Load Effective Address）——“披着访存外衣的计算器”

在 x86-64 汇编世界里，新手踩坑率最高的一条指令就是 **`LEA`**。原因很简单：**它长得太像 `MOV` 了，而且右边同样带着一对方括号 `[...]`！**

### 1. 语法形式与硬件本质

在 **Intel 语法**中，`LEA` 的标准格式为：

```nasm
; Intel 语法（目标操作数在前，源寻址表达式在后）
lea  dest_reg, [base + index*scale + displacement]

; 对照 AT&T 语法（源寻址表达式在前，目标寄存器在后，加 % 前缀与宽度后缀）
; leal displacement(%base, %index, scale), %dest_reg32
; leaq displacement(%base, %index, scale), %dest_reg64
```

x86-64 的地址生成单元（AGU，Address Generation Unit）原本就支持极其强大的 **SIB（Scale-Index-Base）有效地址计算公式**：

$$\text{Effective Address (EA)} = \text{Base} + (\text{Index} \times \text{Scale}) + \text{Displacement}$$

其中四个组成部分的硬件约束如下：

| 组成部分 | 允许取值 | 关键硬件限制与说明 |
| :--- | :--- | :--- |
| **`Base`（基址寄存器）** | 任意通用寄存器（如 `RAX`, `RBX`, `RSP`, `RBP`, `RDI` 等） | 可省略；64 位寻址下也可与 `RIP` 组合实现 RIP 相对寻址（如 `[rip+0x200a]`） |
| **`Index`（变址寄存器）** | 除 `RSP` 外的任意通用寄存器 | **硬件硬性禁止 `RSP` 作为 `Index` 寄存器**（`[rax + rsp*2]` 非法！） |
| **`Scale`（比例因子）** | **仅限 `1`、`2`、`4`、`8`** | 对应 1/2/4/8 字节元素宽度；绝不能写 `*3`、`*5`、`*6` 等非 2 的幂 |
| **`Displacement`（位移常量）** | 有符号 8 位或 32 位立即数（如 `+0x8`、`-0x10`、`+0x1234`） | 可正可负，也可省略（视为 `0`） |

### 2. 生死之别：`MOV` vs `LEA` 到底差在哪里？

请死死记住这一句话，它将在你未来几年的逆向分析中帮你省下无数排查时间：

> **对于 `mov reg, [expr]`，CPU 会先算出地址 `expr`，再去内存里把那个地址存放的值读出来放进 `reg`（相当于 C 语言的 `*ptr` 解引用）；**
> **对于 `lea reg, [expr]`，CPU 算出地址 `expr` 之后直接停手，把算出来的这个数值原封不动塞进 `reg`，全程绝对不碰 RAM（相当于 C 语言的 `&ptr` 取地址，或者纯粹的整数运算）！**

下面用 Mermaid 流程图直观对比两条指令在 CPU 内部走过的截然不同的数据路径：

```mermaid
flowchart LR
    subgraph MOV_PATH["MOV rdx, QWORD PTR [rax + 8]"]
        M1["读取 RAX = 0x7fffffffd348"] --> M2["AGU 计算有效地址 0x7fffffffd350"]
        M2 --> M3["发起 RAM 内存读取请求"]
        M3 --> M4["取出该地址存放的内容存入 RDX"]
    end
    subgraph LEA_PATH["LEA rdx, [rax + 8]"]
        L1["读取 RAX = 0x7fffffffd348"] --> L2["AGU 计算数值 0x7fffffffd350"]
        L2 --> L3["绝不访问内存 直接写入 RDX"]
    end
```

再用精确对齐的 ASCII 状态图对比同一组初始寄存器与内存下，分别执行 `mov rdx, QWORD PTR [rax+0x8]` 与 `lea rdx, [rax+0x8]` 的结果差异：

```text
假设执行前状态：
  RAX = 0x00007fffffffd348   (指向 argv[0] 的槽位地址)
  RDX = 0xdeadbeefcafebabe   (原值)

内存内容（64 位小端序指针数组 argv）：
  地址 0x00007fffffffd348 : [ 0x00007fffffffd755 ]  <-- argv[0] 指向 "/tmp/special_o0"
  地址 0x00007fffffffd350 : [ 0x00007fffffffd765 ]  <-- argv[1] 指向 "42"

--------------------------------------------------------------------------------
情况 A：执行  mov rdx, QWORD PTR [rax + 0x8]   （解引用！等价于 C 的 argv[1]）
  1. 算地址：0x7fffffffd348 + 0x8 = 0x7fffffffd350
  2. 读内存：去地址 0x7fffffffd350 取出 8 字节内容 -> 0x00007fffffffd765
  3. 写结果：RDX = 0x00007fffffffd765          （字符串 "42" 的首地址）

情况 B：执行  lea rdx, [rax + 0x8]             （不访存！等价于 C 的 &argv[1]）
  1. 算数值：0x7fffffffd348 + 0x8 = 0x7fffffffd350
  2. 读内存：【跳过！哪怕该数值根本不是合法内存地址也不会触发段错误！】
  3. 写结果：RDX = 0x00007fffffffd350          （槽位本身的地址）
--------------------------------------------------------------------------------
```

### 3. 为什么叫“Special Maths（特殊算术）”？编译器滥用 `LEA` 的四大绝技

如果 `LEA` 仅仅用来给指针取地址（比如计算 `&foo.b[1]`），那它就配不上 `SpecialMaths.c` 这个响亮的名字。

编译器设计者很快就发现了一个绝妙的硬件红利：既然 CPU 里的 AGU（地址生成单元）为了快速算数组下标，已经自带了一个**单周期完成“乘法（×1/2/4/8）+ 加法 + 常数偏移”的专用硬件加法器**，而且 **`LEA` 压根不检查计算结果是不是合法内存地址**——那如果手里有两个纯整数 `x` 和 `y`（哪怕它们根本不是指针，比如 `x = 2, y = 42`），我直接用 `LEA` 算数学题不行吗？！

**当然可以！而且有三大逆天优势：**

1. **三合一超高密度运算**：一条 `lea eax, [rdi + rsi*4 + 7]` 可以同时完成 `y * 4`、`+ x`、`+ 7` 且把结果直接写入第三寄存器 `EAX`（不破坏源寄存器 `RDI` 和 `RSI`——这是普通二操作数指令 `add eax, edx` 做不到的，因为 `add` 会覆盖目标操作数！）。
2. **极速小常数乘法**：硬件乘法指令 `IMUL` 延迟通常为 3 个时钟周期，而 `LEA` 在现代 x86-64 CPU 上往往只需 **1 个时钟周期** 就能算出乘以 `2, 3, 4, 5, 8, 9`！
3. **完全不污染标志寄存器（`RFLAGS`）**：执行 `ADD`、`SUB`、`IMUL`、`SHL` 都会改写 `CF`、`OF`、`ZF`、`SF`、`PF`、`AF`；而 **`LEA` 对 `RFLAGS` 零修改**！这使得编译器可以把算术指令自由调度到 `CMP` 和条件跳转 `JE`/`JL` 之间，而不用担心破坏比较结果。

我们在本地 GCC 13.3 (`-O2`) 下实测验证了下面 5 个极简 C 函数，每一条反汇编都是真实的“Special Maths”名场面：

```c
// lea_tricks.c — 编译器如何把纯整数运算翻译为 LEA（Linux x86-64 System V: x 在 EDI，y 在 ESI）
int mul3(int x)              { return x * 3; }              // 3*x = x + x*2
int mul5(int x)              { return x * 5; }              // 5*x = x + x*4
int mul9(int x)              { return x * 9; }              // 9*x = x + x*8
int linear_combo(int x, int y) { return y * 4 + x + 7; }    // 乘4 + 另一变量 + 立即数偏移
int mul2_plus(int argc, int a) { return 2 * argc + a; }     // 本课 SpecialMaths.c 的最终返回值公式！
```

使用 `gcc -O2 -c lea_tricks.c && objdump -d -M intel --no-show-raw-insn lea_tricks.o` 得到的真实汇编如下：

```nasm
; 1. mul3(x): 3 * x  -->  x + x*2
0000000000000000 <mul3>:
   0:   endbr64
   4:   lea    eax, [rdi+rdi*2]       ; EAX = RDI + RDI*2 = 3*x（1 条指令搞定，不用 imul！）
   7:   ret

; 2. mul5(x): 5 * x  -->  x + x*4
0000000000000010 <mul5>:
  10:   endbr64
  14:   lea    eax, [rdi+rdi*4]       ; EAX = RDI + RDI*4 = 5*x
  17:   ret

; 3. mul9(x): 9 * x  -->  x + x*8
0000000000000020 <mul9>:
  20:   endbr64
  24:   lea    eax, [rdi+rdi*8]       ; EAX = RDI + RDI*8 = 9*x
  27:   ret

; 4. linear_combo(x, y): y * 4 + x + 7
0000000000000030 <linear_combo>:
  30:   endbr64
  34:   lea    eax, [rdi+rsi*4+0x7]   ; 一条指令同时完成乘 4、双变量相加、加常量 7，且不覆盖 RDI/RSI！
  38:   ret

; 5. mul2_plus(argc, a): 2 * argc + a（第 32 课 SpecialMaths.c 的核心表达式！）
0000000000000040 <mul2_plus>:
  40:   endbr64
  44:   lea    eax, [rsi+rdi*2]       ; EAX = a(RSI) + argc(RDI) * 2
  47:   ret
```

### 4. `LEA` 对 64/32/16 位目标寄存器与标志位的精确影响

在逆向分析中，除了看懂 `lea` 的算式，还必须看清**目标寄存器的位宽**以及**寻址表达式里的寄存器位宽**：

| 汇编写法示例（Intel 语法） | 运算宽度与结果截断规则 | 对 64 位目标寄存器高位的影响 | 对 `RFLAGS`（`ZF/SF/CF/OF`）的影响 |
| :--- | :--- | :--- | :--- |
| `lea rax, [rbx + rcx*2 + 8]` | 64 位运算，完整 64 位写入 `RAX` | 全 64 位更新 | **完全不变** |
| `lea eax, [rax + rbx*2]` | 取 `RAX + RBX*2` 的低 32 位写入 `EAX` | **自动零扩展！`RAX` 高 32 位全部清零** | **完全不变** |
| `lea edx, [rax + rax*1]` | 取 `2 * RAX` 的低 32 位写入 `EDX` | **自动零扩展！`RDX` 高 32 位全部清零** | **完全不变** |
| `lea ax, [rbx + rcx*2]` | 取低 16 位写入 `AX`（极少见，需操作数大小前缀 `66h`） | **保留 `RAX` 高 48 位不变！** | **完全不变** |

> [!TIP]
> **逆向视角衔接：为什么反汇编里常常看到 `lea edx, [rax+rax*1]` 而不是 `lea edx, [eax+eax*1]`？**
> 细心的读者一定注意到了：明明我们在做 32 位 `int` 的加法，GCC 生成的指令却是 `lea edx, [rax+rax*1]`——目标寄存器是 32 位的 `edx`，方括号里却写着 64 位的 `rax`！
> 原因在于 x86-64 机器码编码效率：在 64 位长模式下，**默认地址宽度是 64 位**；如果方括号里写 32 位地址寄存器 `[eax+eax*1]`，CPU 反而需要额外插入一个 1 字节的 `67h` 地址大小覆盖前缀（Address-Size Override Prefix），白白增大代码体积！而用 `[rax+rax*1]` 算出 64 位和以后，因为目标是 32 位 `edx`，硬件直接截断取低 32 位（模 $2^{32}$ 下，低 32 位结果与 `[eax+eax*1]` 数学上完全一致！）再把 `RDX` 高 32 位清零。你在 IDA Pro / Ghidra 中看到 `lea eax, [rcx+rdx*2]` 时，绝不要误以为 `rcx` 一定是 64 位指针——先看目标寄存器是不是 32 位 `eax`、有没有后续解引用，多半就是纯粹的 `int` 算术运算！

---

## 三、解剖 `main(int argc, char** argv)` 的命令行参数内存布局

理解完 `LEA`，我们再来看 `SpecialMaths.c` 的另一半主角：**函数参数 `argc`、`argv` 与外部调用 `atoi(argv[1])`**。

很多初学者在写 C 语言时背过“命令行参数写作 `int main(int argc, char** argv)`”，但一旦进入反汇编窗口，看到先加 `0x8`、再读一次内存、把结果送进参数寄存器，就会彻底晕菜。要一眼看穿它，必须先在脑中建立清晰的**二级指针内存地图**。

### 1. 当你在终端输入 `./special 42` 时，操作系统铺好了什么？

假设我们在命令行运行：

```bash
./special 42
```

注意：**程序自身的名字 `./special` 永远算作第 0 个参数**，用户输入的 `42` 才是第 1 个参数！因此：
- **`argc = 2`**（4 字节 `int` 整数 `0x00000002`）
- **`argv`** 是一个 64 位内存地址（指针），它指向内存中一块连续存放 `char*` 指针的数组，数组末尾还有一个 `NULL`（`0x0000000000000000`）作为哨兵结束标记。

下面用对齐的 ASCII 内存布局图还原 `argc` 与 `argv` 的两级指针关系（示例地址取自我们稍后在第 32 课真实 GDB 调试时的典型栈顶高位地址区域）：

```text
寄存器入口状态（Linux System V AMD64）          寄存器入口状态（Windows x64）
  EDI = 0x00000002        (argc = 2)             ECX = 0x00000002        (argc = 2)
  RSI = 0x00007fffffffd348 (argv)                RDX = <argv 数组首地址>  (argv)

第 1 级：指针数组 argv（char* argv[]，每个元素占 8 字节）
低地址 ───────────────────────────────────────────────────────────────── 高地址
+----------------------+----------------------+----------------------+
|   argv[0] (8 字节)   |   argv[1] (8 字节)   |   argv[2] (8 字节)   |
|  0x00007fffffffd755  |  0x00007fffffffd765  |  0x0000000000000000  |
+----------------------+----------------------+----------------------+
^                      ^                      ^
argv + 0x00            argv + 0x08            argv + 0x10 (NULL 终止)
(0x7fffffffd348)       (0x7fffffffd350)       (0x7fffffffd358)
     |                      |
     | 第 2 级解引用         | 第 2 级解引用：mov rax, QWORD PTR [argv + 8]
     v                      v
+------------------------+  +----+----+----+
| '.' '/' 's' ... '\0'   |  | '4'| '2'|'\0'|   <-- ASCII 字节：0x34, 0x32, 0x00
+------------------------+  +----+----+----+
0x00007fffffffd755          0x00007fffffffd765  (传入 atoi 的 char* 指针！)
```

请特别留意图中一个极容易混淆的细节：**`argv[1]` 里存放的并不是整数 `42`（`0x2a`），而是字符串 `"42"` 的首地址，那个地址处的内存字节是 ASCII 编码 `0x34`（`'4'`）、`0x32`（`'2'`）、`0x00`（字符串结尾 `'\0'`）！**

这正是 `SpecialMaths.c` 必须调用 `atoi(argv[1])` 的原因：
- `argv` 是 `char**`（指针的指针）；
- C 指针算术规定：对 `T*` 类型指针加 `1`，底层字节地址前进 `1 * sizeof(T)`。这里 `T` 是 `char*`，在 x86-64 下 `sizeof(char*) == 8`，所以 **`&argv[1]` 的地址就是 `argv + 0x8`**；
- 读取 `QWORD PTR [argv + 0x8]` 才拿到真正的 `char*` 字符串指针 `"42"`；
- 把这个 `char*` 指针作为第 1 参数传递给 `atoi()`，`atoi()` 逐字节解析 `'4'`（`0x34 - 0x30 = 4`）和 `'2'`（`0x32 - 0x30 = 2`），算出十进制 `42`（十六进制 `0x2a`），最后通过 **`EAX`** 返回给 `main()`！

### 2. 跨函数调用的生死考验：为什么 `argc` 不能一直放在入参寄存器里？

仔细追踪 `SpecialMaths.c` 中 `argc` 的生命周期：

1. 进入 `main()` 瞬间：`argc` 位于第 1 参数寄存器（Linux 是 `EDI`，Windows 是 `ECX`）。
2. 紧接着 `main()` 要调用 **`atoi(argv[1])`**！而 `atoi` 的第 1 参数同样要占用第 1 参数寄存器（Linux 是 `RDI`，Windows 是 `RCX`）！
3. 更致命的是：无论是 Windows x64 还是 Linux System V AMD64，第 1 参数寄存器（`RCX`/`RDI`）以及 `RAX`/`RDX` 全部属于 **Caller-Saved（调用者保存 / 易失）寄存器**。也就是说，`atoi()` 在内部计算字符串转整数时，有权把这些寄存器全部踩烂，根本不会帮你恢复！
4. 然而，`atoi()` 返回之后，`main()` 还要执行 `return 2 * argc + a;`——**此时我们还需要用到原始的 `argc`！**

因此，编译器只有两条活路来保全 `argc` 平安度过 `call atoi` 这场“风暴”：

- **策略 A（未优化 `-O0` / `/Od` 默认做法）**：函数一进门就立刻把 `argc`（以及 `argv`）**备份（Spill）到栈内存里**，等 `atoi()` 返回后，再从栈槽里把 `argc` 读回寄存器；
- **策略 B（开启优化 `-O2` / `/O2` 常用做法）**：函数一进门先 `push rbx` 保存调用者的非易失寄存器 `RBX`，然后 `mov ebx, edi`（或 `mov ebx, ecx`）把 `argc` 藏进 **Callee-Saved（被调用者保存）寄存器 `EBX`**——ABI 保证 `atoi()` 绝对不敢破坏 `RBX`，等 `atoi()` 返回时 `EBX` 里的 `argc` 原封不动，直接 `lea eax, [rax + rbx*2]` 一击必杀，最后 `pop rbx` 恢复即可！

> [!TIP]
> **逆向视角衔接：通过“入参备份位置”秒辨程序编译平台与优化级别**
> 当你在 IDA Pro 或 Ghidra 里打开一个无符号（Stripped）的 64 位二进制文件的 `main` 函数时，前 5 条指令几乎就能“暴露身份”：
> - 看到 `mov [rsp+8], ecx` / `mov [rsp+10h], rdx`（先存进调用者预留的 Shadow Space，再 `sub rsp, ...`）：**几乎 100% 是 Windows MSVC x64 未优化构建**；
> - 看到 `push rbp; mov rbp, rsp; sub rsp, 0x20; mov [rbp-0x14], edi; mov [rbp-0x20], rsi`：**标准 Linux GCC `-O0` 帧指针构建**；
> - 看到 `push rbx; mov ebx, edi; mov rdi, [rsi+8]`（没有 `rbp` 也没有局部栈分配，直接用 `RBX` 跨调用保存 `argc`）：**典型 GCC/Clang `-O2` 优化构建**！

---

## 四、双 ABI 视角预演：Windows x64 vs Linux System V AMD64 传参对照

因为 OST2 Architecture 1001 原课在 Visual Studio（Windows x64）中演示，而大量安全研究员与 CTF 逆向实战在 Linux x86-64（System V AMD64）环境下进行，我们在进入第 32 课逐行反汇编之前，先用一张全景表把两种 ABI 在 `SpecialMaths.c` 里的每一个细节彻底对齐：

| 对比维度 | Windows x64（Microsoft x64 ABI，原课 VS 演示环境） | Linux x86-64（System V AMD64 ABI，本地 GCC 实测环境） |
| :--- | :--- | :--- |
| **`main` 接收 `argc` 的寄存器** | **`ECX`**（`RCX` 低 32 位） | **`EDI`**（`RDI` 低 32 位） |
| **`main` 接收 `argv` 的寄存器** | **`RDX`**（64 位 `char**`） | **`RSI`**（64 位 `char**`） |
| **未优化构建备份 `argc`/`argv` 的位置** | 借用调用者预留的 **Shadow Space**（紧贴返回地址上方 `[rsp+0x8]`、`[rsp+0x10]`） | 在本函数自己开辟的栈帧中分配局部槽位（如 `[rbp-0x14]`、`[rbp-0x20]`） |
| **调用 `atoi` 前是否需要 Shadow Space** | **必须！** `main` 本身是非叶函数，须在栈顶留出 `0x20`（32 字节）给 `atoi` | **不需要！** System V 没有 Shadow Space 概念 |
| **传入 `atoi(argv[1])` 的参数寄存器** | **`RCX`**（存放 `char*` 字符串地址） | **`RDI`**（存放 `char*` 字符串地址） |
| **`atoi()` 的返回值寄存器** | **`EAX`**（`RAX` 低 32 位；ABI 不保证 `RAX` 高 32 位清零，调用者只应按 32 位 `EAX` 读取） | **`EAX`**（`RAX` 低 32 位；ABI 不保证 `RAX` 高 32 位清零，例如 Linux glibc 下 `atoi` 尾调用 `strtol` 在负数时会返回符号扩展的 64 位 `RAX`） |
| **16 字节栈对齐要求** | **相同！** 执行 `call atoi` 瞬间 `RSP` 必须为 16 字节整数倍（末位为 `0`） | **相同！** 执行 `call atoi` 瞬间 `RSP` 必须为 16 字节整数倍（末位为 `0`） |
| **优化构建（`/O2` vs `-O2`）的 `LEA` 核心** | 常将 `2*argc + a` 合并为 `lea eax, [rax + rbx*2]`（或 `rsi`/`rdi` 非易失寄存器） | 将 `atoi` 内联为 `strtol(argv[1], NULL, 10)`，随后单条 `lea eax, [rax + rbx*2]` |

> [!WARNING]
> **常见坑点与避坑指南：三大极易导致崩溃或误判的陷阱**
> 1. **直接运行 `./special` 不带参数必发段错误（SIGSEGV）！**
>    `SpecialMaths.c` 是刻意精简的教学代码，**没有写 `if (argc < 2)` 边界检查**。如果你不传命令行参数直接运行，此时 `argc == 1`，`argv[1]` 恰好是末尾的 `NULL`（`0x0`）指针！`atoi(NULL)` 试图解引用 `0x0` 地址，程序会瞬间触发 `Segmentation fault` 崩溃。在 GDB 或 Visual Studio 中调试时，**务必显式传入至少一个数字参数**（例如 GDB 中用 `run 42`，Visual Studio 中在 *Project Properties → Debugging → Command Arguments* 填入 `42`）！
> 2. **把 `LEA` 错当成内存解引用，或把 `DWORD` 宽度错当成指针宽度！**
>    看到 `lea edx, [rax+rax*1]` 时，初学者常误以为“`rax` 是地址，把 `[2*rax]` 处的内存读进 `edx`”。请再次默念：**`LEA` 的方括号里只是数学公式，永远不会去读内存！** 如果你把 `RAX = 2` 代入 `mov edx, [rax+rax*1]`，CPU 会尝试读取虚拟地址 `0x4` 而立刻崩溃；但换成 `lea edx, [rax+rax*1]`，CPU 只是稳稳地把 `4` 写进 `EDX`。
> 3. **Linux 退出码（Exit Code）只保留低 8 位（`0–255`）！**
>    在 Linux Shell 中用 `echo $?` 检查 `main()` 的返回值时，操作系统只保留 `EAX` 的最低 8 位（即 `result & 0xff`）。如果你输入 `./special 42`（`argc=2`），`2*2 + 42 = 46`，`echo $?` 会准确输出 `46`；但如果你输入 `./special 300`（`2*2 + 300 = 304 = 0x130`），`echo $?` 只会显示 `48`（`0x30`），而在 GDB 里检查 `ret` 前的 `EAX` 仍能看到完整的 `0x130`（`304`）。同理，输入负数 `-4` 时 `2*2 + (-4) = 0`，输入 `-10` 时 `2*2 + (-10) = -6`（补码 `0xfffffffa`，Shell 显示 `250`）。

---

## 五、动手实验准备：构建本地双版本实验环境并做前置预测

遵循 OST2 Arch1001 的“先动手搭建与预测，再在下一课逐行揭晓”的学习节奏，现在请你在 Linux 终端中建立本地实验（注意：在自己练习的临时目录如 `/tmp` 中操作，不要把编译产物混入笔记仓库）：

### 1. 创建源码并编译 `-O0`（未优化）与 `-O2`（优化）两个版本

```bash
# 1. 创建 SpecialMaths.c 源码文件（放入 /tmp 临时实验目录）
cat << 'EOF' > /tmp/SpecialMaths.c
#include <stdlib.h>

int main(int argc, char** argv) {
    int a;
    // reminder: atoi() converts an ASCII string to an integer
    a = atoi(argv[1]);
    return 2 * argc + a;
}
EOF

# 2. 编译未优化带调试符号版本（关闭栈金丝雀以便聚焦核心栈帧）
gcc -O0 -fno-stack-protector -g /tmp/SpecialMaths.c -o /tmp/special_o0

# 3. 编译 O2 优化版本（用于第 32 课对比编译器如何把 2*argc + a 压缩成单条 LEA）
gcc -O2 -fno-stack-protector /tmp/SpecialMaths.c -o /tmp/special_o2

# 4. 运行验证（传入不同数量的命令行参数观察退出码）
/tmp/special_o0 42
echo "argc=2, argv[1]=42  --> 2*2 + 42  = $?"

/tmp/special_o0 100 200
echo "argc=3, argv[1]=100 --> 2*3 + 100 = $?"
```

真实运行输出示例：

```text
argc=2, argv[1]=42  --> 2*2 + 42  = 46
argc=3, argv[1]=100 --> 2*3 + 100 = 106
```

（注意第二条测试：`./special_o0 100 200` 传了两个用户参数，加上程序名本身一共 **3** 个参数，所以 `argc = 3`、`argv[1] = "100"`、`argv[2] = "200"` 未被使用，最终返回值是 `2 * 3 + 100 = 106`！）

### 2. 进入第 32 课前的“徒手预测清单”

在打开 `objdump -d -M intel /tmp/special_o0` 揭晓谜底（第 32 课）之前，请先用纸笔写下你对下面 4 个问题的预测，下一课逐一核对：

1. **栈帧大小预测（GCC `-O0` 带帧指针）**：`main` 内部至少需要保存 3 个变量——`int argc`（4 B）、`char** argv`（8 B）、`int a`（4 B），合计 16 字节。考虑到局部变量对齐与 16 字节栈对齐规则，你预计 `sub rsp, ???` 会减去 `0x10` 还是 `0x20`？
2. **`argv[1]` 访问步骤预测**：在 `-O0` 下，编译器是直接生成一条 `mov rdi, QWORD PTR [rax + 0x8]`，还是会拆成“取 `argv` → `add rax, 0x8` → `mov rax, [rax]` → `mov rdi, rax`”好几步？
3. **`2 * argc + a` 的指令预测**：在 `-O0` 和 `-O2` 下，编译器分别会用 `imul`、`add` 还是 `lea` 来算 `2 * argc`？
4. **标志位预测**：执行完计算 `2 * argc` 的那条指令后，`RFLAGS` 里的 `ZF`、`CF` 会发生变化吗？执行完最终加法 `+ a` 后呢？

---

## 课后动手小练习

### 练习 1：火眼金睛辨 `LEA` 与 `MOV`（手算寄存器与异常判定）

假设某一时刻 CPU 的寄存器与内存状态如下：
- `RAX = 0x0000000000000005`
- `RBX = 0x00007fffffffe000`
- `RCX = 0xffffffff00000003`
- 内存 `0x00007fffffffe014` 处存放 4 字节小端序整数 `0x11223344`
- 当前 `RFLAGS` 为 `ZF=1, CF=1, SF=0, OF=0`

请判断以下 4 条 Intel 语法指令**各自独立执行**后，目标寄存器的 64 位完整十六进制值、`RFLAGS` 是否变化，以及是否会触发内存访问异常（段错误）：

1. `lea edx, [rax + rax*4]`
2. `mov edx, DWORD PTR [rax + rax*4]`
3. `lea rdx, [rbx + rax*4]`
4. `lea ecx, [rcx + rax*2 + 0x1]`

<details><summary>点击查看参考答案与解析</summary>

1. **`lea edx, [rax + rax*4]`**
   - **是否异常**：不会（`LEA` 绝不访问内存）。
   - **目标寄存器**：`RAX + RAX*4 = 5 + 20 = 25 = 0x19`。由于写入 32 位寄存器 `EDX`，自动对高 32 位零扩展，最终 **`RDX = 0x0000000000000019`**。
   - **标志位**：**完全不变**（仍为 `ZF=1, CF=1, SF=0, OF=0`）。

2. **`mov edx, DWORD PTR [rax + rax*4]`**
   - **是否异常**：**会触发段错误（SIGSEGV / Access Violation）！**
   - **解析**：`MOV` 会把有效地址 `5 + 5*4 = 0x19` 当作真实的虚拟内存地址发起读内存请求；虚拟地址 `0x0000000000000019` 位于操作系统未映射的零页（Null Page）中，立刻崩溃。这就是 `MOV` 与 `LEA` 最本质的生死之别。

3. **`lea rdx, [rbx + rax*4]`**
   - **是否异常**：不会。
   - **目标寄存器**：`0x7fffffffe000 + 5 * 4 = 0x7fffffffe000 + 0x14 = 0x00007fffffffe014`。注意：**结果是地址 `0x00007fffffffe014` 本身，而不是内存里的 `0x11223344`！** 如果要拿到 `0x11223344`，必须用 `mov edx, DWORD PTR [rbx + rax*4]`。
   - **标志位**：**完全不变**。

4. **`lea ecx, [rcx + rax*2 + 0x1]`**
   - **是否异常**：不会。
   - **目标寄存器**：计算有效地址 `0xffffffff00000003 + 5*2 + 1 = 0xffffffff0000000e`。因为目标操作数是 **32 位 `ECX`**，只保留低 32 位 `0x0000000e`，同时 **x86-64 硬件自动将 `RCX` 的高 32 位清零**！因此最终 **`RCX = 0x000000000000000e`**（原先的高 32 位 `0xffffffff` 被清空！）。
   - **标志位**：**完全不变**。

</details>

---

### 练习 2：反推“Special Maths” `LEA` 表达式（逆向实战训练）

在 IDA Pro 反汇编一段无符号算法函数时，你看到如下 4 段 Intel 汇编（已知输入参数 `x` 在 `EDI`，`y` 在 `ESI`，返回值在 `EAX`）。请分别把它们还原为最简洁的 C 语言数学表达式：

```nasm
; 片段 A
lea eax, [rdi + rdi*2]
lea eax, [rax + rax*4]

; 片段 B
lea eax, [rsi + rdi*8 - 0x10]

; 片段 C
lea edx, [rdi + rdi*4]
lea eax, [rsi + rdx*2 + 0x3]

; 片段 D（AT&T 语法变体！）
; leal 0xc(%rsi, %rdi, 4), %eax
```

<details><summary>点击查看参考答案与解析</summary>

- **片段 A**：`return 15 * x;`
  - 第一句 `eax = x + 2*x = 3*x`；第二句 `eax = (3*x) + 4*(3*x) = 5 * (3*x) = 15 * x`。用两条单周期 `LEA` 组合就能实现乘以 `15`（同理 `3*3=9`、`3*5=15`、`5*5=25`、`3*9=27` 都是优化编译器极爱生成的经典组合！）。

- **片段 B**：`return 8 * x + y - 16;`（或 `y + 8 * x - 0x10`）
  - 直接套用公式 `Base(rsi) + Index(rdi) * Scale(8) + Displacement(-0x10)`，其中 `0x10 = 16`。

- **片段 C**：`return 10 * x + y + 3;`
  - 第一句 `edx = x + 4*x = 5*x`；第二句 `eax = y + (5*x)*2 + 3 = 10*x + y + 3`。这是 ASCII 字符串十进制解析（`val = val * 10 + digit`）在反汇编里最经典的“指纹”——你以后在逆向 `atoi` 自己时就会一眼认出 `lea edx, [rax+rax*4]; lea eax, [rcx+rdx*2]`！

- **片段 D**：`return 4 * x + y + 12;`
  - AT&T 语法 `disp(base, index, scale)` 严格对应 Intel 语法 `[base + index*scale + disp]`，即 `lea eax, [rsi + rdi*4 + 0xc]`，其中 `0xc = 12`。

</details>

---

### 练习 3：跨 ABI 命令行参数与 `argv` 偏移推演

假设把 `SpecialMaths.c` 改为访问第 3 个用户参数，即 `a = atoi(argv[3]);`，并且我们在终端执行 `./special 10 20 30`：

1. 此时 `argc` 的值是多少？`&argv[3]` 相对于 `argv` 首地址的字节偏移是多少？
2. 在 **Windows x64** 与 **Linux System V AMD64** 下，刚进入 `main` 时的两个入参寄存器分别是什么？调用 `atoi(argv[3])` 前，应把 `char*` 字符串 `"30"` 的地址放进哪个寄存器？
3. 如果某台 32 位 x86 机器上编译这段代码，`&argv[3]` 相对于 `argv` 的字节偏移会变成多少？为什么？

<details><summary>点击查看参考答案与解析</summary>

1. **`argc` 与偏移**：
   - 执行 `./special 10 20 30` 一共传入 4 个字符串：`argv[0] = "./special"`、`argv[1] = "10"`、`argv[2] = "20"`、`argv[3] = "30"`，因此 **`argc = 4`**。
   - 在 x86-64 上，每个 `char*` 指针占 **8 字节**，因此 `&argv[3]` 相对 `argv` 的字节偏移为 $3 \times 8 = 24 = \text{0x18}$ 字节（即 `QWORD PTR [argv + 0x18]`）。

2. **双 ABI 寄存器对照**：
   - **Windows x64（Microsoft x64）**：进入 `main` 时 `ECX = 4`（`argc`）、`RDX = argv`；调用 `atoi(argv[3])` 前，须将 `QWORD PTR [argv + 0x18]` 加载到 **`RCX`**，且调用前栈顶必须有 32 字节 Shadow Space 与 16 字节对齐。
   - **Linux x86-64（System V AMD64）**：进入 `main` 时 `EDI = 4`（`argc`）、`RSI = argv`；调用 `atoi(argv[3])` 前，须将 `QWORD PTR [argv + 0x18]` 加载到 **`RDI`**，无需 Shadow Space，仅需保持 `CALL` 前 `RSP` 16 字节对齐。

3. **32 位 x86 架构对比**：
   - 在 32 位 x86 下，指针宽度 `sizeof(char*) == 4` 字节，因此 `&argv[3]` 相对 `argv` 的字节偏移会缩减为 $3 \times 4 = 12 = \text{0x0c}$ 字节（`DWORD PTR [argv + 0xc]`）。在逆向老旧 32 位样本与现代 64 位样本时，观察指针数组步长是 `*4` 还是 `*8`，是快速区分位数与指针类型的核心直觉之一。

</details>

<!-- NEXT_STEP_NAV_START -->
---

> ⬅️ 上一课：[悬疑清单 #1 终极揭秘：为什么空 `main()` 也要 `sub rsp, 28…](./30-function-parameters-mystery-listery-1-solved-architecture.md) ｜ 📖 [本课目录](./README.md) ｜ ➡️ 下一课：[`SpecialMaths.c` 逐行汇编拆解与 `LEA` 硬件行为实证](./32-function-parameters-specialmaths-c-explanation-architectur.md)
