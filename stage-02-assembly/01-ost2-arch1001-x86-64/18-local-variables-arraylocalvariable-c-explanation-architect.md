# 第 18 课：ArrayLocalVariable.c 逐行反汇编详解——栈重排、内存对齐、截断与 GDB 实测追踪（Local Variables: ArrayLocalVariable.c Explanation）

> 📍 **当前位置**：[首页](../../README.md) › [🧭 通关向导](../../LEARNING-PATH.md) › [阶段 2](../README.md) › [2.1 x86-64 汇编主课（OST2 Arch1001）](./README.md) › 第 18 / 69 课

> | 项目 | 内容 |
> | :--- | :--- |
> | **所属阶段** | [阶段 2：汇编入门（x86-64 主线 & ARM 选修）](../README.md) |
> | **所属课程** | [2.1 x86-64 汇编主课 — OST2 Architecture 1001](./README.md)（第 18 / 69 课） |
> | **原视频 / 课程直达** | [Local Variables: ArrayLocalVariable.c Explanation - Architecture 1001: x86-64 Assembly](https://www.youtube.com/watch?v=aB91YCzR6AY&list=PLUFkSN0XLZ-m9B0DhHjkXd8foIMuZO1Gd&index=18)（[OST2 官网课程页](https://ost2.fyi/Arch1001)） |
> | **时长 / 章节范围** | `4:31`（OST2 Arch1001 局部变量模块第 8 节：`ArrayLocalVariable.c` 完整拆解与总结） |
> | **前置知识** | 第 17 课（`r/mX` 与 SIB 寻址、`IMUL`、`MOVZX`/`MOVSX`/`CDQE`、寄存器子视图与小端序） |
> | **资料溯源与严谨度** | 基于本集原视频元数据与对应核心逆向技术原理编写，原样本逐帧细节与偏移请对照原视频；本文全部可复现 C 代码、反汇编列表（`-O0`/`-O2`/Red Zone 对照）与 GDB 单步寄存器/内存快照均在 Ubuntu Linux x86-64 `gcc 13.3.0` 与 `gdb` 环境下实测验证，并同步解析 Windows x64 MSVC `/Od` 的典型编译差异。 |

---

## 本节学习目标

完成本课学习并跟着 GDB 亲手跑完单步追踪后，你应当能够做到：

1. **打通 `ArrayLocalVariable.c` 的 C → 汇编逐行映射**：能够把每一条 `mov`/`movzx`/`add`/`movabs` 指令准确还原回对应的 C 语句，并说清常量下标为何在 GCC 下被折叠成固定偏移、而在 MSVC `/Od` 下常保留 `imul`。
2. **徒手绘制混合类型函数的精确栈帧布局图**：理解编译器为何对局部标量与数组执行**变量重排（Reordering）**与**自然对齐填充（Padding）**，并明确“栈向低地址生长、数组元素向高地址递增”的方向对立关系。
3. **追踪指令级的寄存器、内存与标志位变化**：结合真实 GDB 快照，看懂 32 位写入清零高位、整数截断（Truncation）以及 `add eax, edx` 对 `ZF/SF/CF/OF/AF/PF` 的精确影响。
4. **辨别 ABI 与编译优化对反汇编形态的塑造**：掌握调用方如何解读 16 位 `short` 返回值、Linux System V AMD64 Red Zone 与 Windows x64 栈分配的差异，以及 `-O2` 常数折叠如何让整个局部数组“人间蒸发”。

---

## 核心英文术语对照表

| 英文术语 | 中文含义 | 本课核心理解 |
| :--- | :--- | :--- |
| **Stack Frame Layout** | 栈帧布局 | 函数在栈上为局部变量、对齐填充、保存的 `RBP` 与返回地址规划的完整地址映射 |
| **Variable Reordering** | 变量重排 | 编译器不按 C 源码声明顺序摆放局部变量，而是按类型对齐与安全策略重新排布 |
| **Natural Alignment** | 自然对齐 | 大小为 `N` 字节的标量尽量存放在 `N` 的整数倍地址上（如 `long long` 按 8 字节对齐） |
| **Stack Padding** | 栈填充间隙 | 编译器为满足自然对齐或 16 字节栈帧对齐要求，在变量之间插入的未使用空白字节 |
| **Integer Truncation** | 整数截断 | 宽类型（如 `int`/`long long`）强转窄类型（`short`）时直接丢弃高位字节且不报错 |
| **Integer Promotion** | 整数提升 | C 规则：窄于 `int` 的类型（如 `short`）参与算术运算前先提升为 `int` 再计算 |
| **`MOVABS`** | 64 位立即数装载 | GNU/objdump 助记符，用于把超过 32 位的真 64 位立即数装入通用寄存器（占 10 字节） |
| **Red Zone** | 红区 | Linux System V AMD64 专属的 `RSP` 下方 128 字节安全区，叶子函数可免去 `sub rsp` |
| **Shadow Space** | 影子空间 | Windows x64 专属：调用方在栈上预留的 32 字节（`0x20`）区域，供被调方转存寄存器参数 |
| **Constant Folding** | 常量折叠 | `-O2` 优化技术在编译期直接算出常量表达式结果，彻底消除局部数组与中间指令 |
| **Caller-Side Interpretation** | 调用方视角解读 | 返回值放在 `AX`/`EAX` 后，其正负性与宽度最终由调用方使用 `movsx` 还是 `movzx` 决定 |
| **Stack Buffer Overflow** | 栈缓冲区溢出 | 局部数组向高地址越界写入时，依次覆写相邻变量、Saved `RBP` 乃至返回地址的安全漏洞 |

---

## 一、`ArrayLocalVariable.c` 源码与真实反汇编逐行对照

上一课末尾我们留下了 `ArrayLocalVariable.c` 的三个悬念。现在把它封装为一个独立可编译、可调试、带打印验证的完整 C 程序 `/tmp/array_local.c`（保留与 OST2 Arch1001 经典例题完全一致的变量类型、魔数常量与算术流程）：

### 1. 完整可复现实验代码

```c
#include <stdio.h>

// 与 OST2 Arch1001 ArrayLocalVariable.c 核心逻辑完全等价的函数
short compute_array(void) {
    int a;              // 4 字节有符号整数
    short b[6];         // 12 字节局部数组 (6 × 2 字节)
    long long c;        // 8 字节有符号长整数

    a = 0x100d;                 // 十六进制魔数 0x100d (= 4109)
    c = 0xd00d;                 // 十六进制魔数 0xd00d (= 53261; 截断为 signed short 时为 -12275)
    b[1] = (short)a;            // 32 位 int 截断存入 short 数组第 1 号元素
    b[4] = b[1] + (short)c;     // 16 位元素相加 (0x100d + 0xd00d = 0xe01a) 存入第 4 号元素
    return b[4];                // 返回 16 位有符号 short (-8166)
}

int main(void) {
    short res = compute_array();
    printf("return value (signed short): %hd (0x%04hx)\n", res, (unsigned short)res);
    return 0;
}
```

### 2. 编译运行与 `-O0` 完整反汇编逐行解析

在 Linux x86-64 下使用 `-O0 -fno-stack-protector -mno-red-zone -g` 编译（先关闭 Red Zone 让栈帧分配显式可见，第四节再对比默认开启 Red Zone 的形态）：

```bash
gcc -O0 -fno-stack-protector -mno-red-zone -g /tmp/array_local.c -o /tmp/array_local_no_rz
/tmp/array_local_no_rz
objdump -d -M intel --disassemble=compute_array /tmp/array_local_no_rz
```

**实际运行输出**：

```text
return value (signed short): -8166 (0xe01a)
```

**实测反汇编（逐行映射 C 源码）**：

```nasm
0000000000001149 <compute_array>:
    ; === 函数序言 (Function Prologue) ===
    1149:  f3 0f 1e fa            endbr64                              ; CET 间接分支保护标识
    114d:  55                     push   rbp                           ; 保存调用者帧指针 (RSP -= 8)
    114e:  48 89 e5               mov    rbp,rsp                       ; 建立新栈帧基址 RBP = RSP
    1151:  48 83 ec 20            sub    rsp,0x20                      ; 开辟 32 字节局部栈空间 (保持 16 字节对齐)

    ; === C: a = 0x100d; ===
    1155:  c7 45 fc 0d 10 00 00   mov    DWORD PTR [rbp-0x4],0x100d    ; 写 4 字节小端 0d 10 00 00 到 [rbp-0x4]

    ; === C: c = 0xd00d; ===
    115c:  48 c7 45 f0 0d d0 00   mov    QWORD PTR [rbp-0x10],0xd00d   ; 写 8 字节 (32位立即数符号扩展为64位) 到 [rbp-0x10]
    1163:  00

    ; === C: b[1] = (short)a; ===
    1164:  8b 45 fc               mov    eax,DWORD PTR [rbp-0x4]       ; EAX = a = 0x0000100d (同时自动清零 RAX 高 32 位!)
    1167:  66 89 45 e6            mov    WORD PTR [rbp-0x1a],ax        ; 取 EAX 低 16 位 AX (0x100d) 写入 b[1] ([rbp-0x1a])

    ; === C: b[4] = b[1] + (short)c; ===
    116b:  0f b7 45 e6            movzx  eax,WORD PTR [rbp-0x1a]       ; 零扩展加载 b[1]: EAX = 0x0000100d
    116f:  89 c2                  mov    edx,eax                       ; 暂存到 EDX = 0x0000100d
    1171:  48 8b 45 f0            mov    rax,QWORD PTR [rbp-0x10]      ; 加载 64 位 c: RAX = 0x000000000000d00d
    1175:  01 d0                  add    eax,edx                       ; 32 位加法: EAX = 0xd00d + 0x100d = 0x0000e01a
    1177:  66 89 45 ec            mov    WORD PTR [rbp-0x14],ax        ; 截断取低 16 位 AX (0xe01a) 写入 b[4] ([rbp-0x14])

    ; === C: return b[4]; ===
    117b:  0f b7 45 ec            movzx  eax,WORD PTR [rbp-0x14]       ; 将 b[4] 装入返回寄存器 EAX = 0x0000e01a (AX = 0xe01a)

    ; === 函数尾声 (Function Epilogue) ===
    117f:  c9                     leave                                ; 恢复栈帧: mov rsp, rbp; pop rbp
    1180:  c3                     ret                                  ; 弹出返回地址并跳回 main
```

### 3. 进阶细节：当 `long long c` 是真 64 位大常数时的 `MOVABS`

仔细观察第 `115c` 行的机器码：`48 c7 45 f0 0d d0 00 00`。指令里虽然写着 `QWORD PTR`（写 8 字节内存），但紧跟其后的立即数只有 **4 字节**（`0d d0 00 00`）！因为 x86-64 的 `mov r/m64, imm32` 指令规定：**直接写内存的立即数最多 32 位**，由 CPU 硬件自动符号扩展成 64 位写入内存。

那如果把 `c` 换成一个真正超过 32 位的大魔数（例如 OST2 常见变体中的 `c = 0x0ba1b0ab1edb100dLL;`），编译器会怎么办？我们在本地 GCC 实测如下（仅展示差异行）：

```nasm
    ; === C: c = 0x0ba1b0ab1edb100dLL; ===
    115c:  48 b8 0d 10 db 1e ab   movabs rax,0xba1b0ab1edb100d   ; ★ 10 字节指令! 先把真 64 位立即数装入 RAX
    1163:  b0 a1 0b                                              ;   注意机器码里的小端序字节: 0d 10 db 1e ab b0 a1 0b
    1166:  48 89 45 f0            mov    QWORD PTR [rbp-0x10],rax ; 再把 RAX 写入栈槽 [rbp-0x10]
```

这就是逆向里辨识 **64 位硬编码常量 / 密钥 / 魔数**的经典特征：只要看到 `movabs rax, 0x...`（在 Intel/IDA 语法下常直接显示为 `mov rax, 0ba1b0ab1edb100dh`）后紧跟 `mov QWORD PTR [rbp-xx], rax`，就说明源码里有一个超过 32 位范围的 64 位整型常量（或 64 位字符串切片）！并且执行 `(short)c` 时，后续 `add eax, edx` 与 `mov WORD PTR [rbp-0x14], ax` 会直接丢弃高 48 位，只留下低 16 位 `0x100d` 参与存储（最终 `0x100d + 0x100d = 0x201a = 8218`）。

### 4. 同题异解：Linux GCC `-O0` vs Windows MSVC `/Od`（OST2 原课环境）对照

OST2 Arch1001 原视频采用 Windows Visual Studio（MSVC `/Od`）演示 `ArrayLocalVariable.c`。即使同一份 C 源码，两大编译器在零优化模式下也会展现出截然不同的“性格指纹”：

| 对比点 | Linux GCC 13 `-O0`（上文实测） | Windows MSVC `/Od`（OST2 课堂典型范式） |
| :--- | :--- | :--- |
| **栈寻址基准** | 默认使用帧指针 `RBP` + **负偏移**（`[rbp-0x1a]`） | x64 模式默认省略 `RBP`，直接用 `RSP` + **正偏移**（`[rsp+...]`） |
| **常量下标 `b[1]`、`b[4]` 计算** | 编译期直接折叠成最终偏移：`b[0]` 在 `rbp-0x1c`，直接写出 `[rbp-0x1a]`、`[rbp-0x14]` | 极其忠实还原语法树：常先执行 `mov eax, 2` 紧接 `imul rax, rax, 1` 或 `imul rax, rax, 4` 算出字节偏移，再用 `[rsp + rax + 基址]` 访存 |
| **局部数组初始化顺序** | 常见变量重排（按对齐粒度分组，见下节） | 同样可能发生变量重排与额外对齐/调试填充，不能迷信 C 源码声明顺序 |
| **16 位加法处理** | 先 `movzx` 到 32 位 `eax/edx` 做 `add eax, edx`，最后截断写回 `ax` | 常使用 `movsx` 将 `short` 符号扩展到 32 位 `eax/ecx` 做整数提升后再相加，再写回 `WORD PTR` |

这正是为什么第 17 课把 `IMUL`、`MOVSX`、`MOVZX` 全部提前讲透——无论面对 GCC 还是 MSVC 产出的反汇编，背后的 C 语义与数据宽度规则都是完全相通的。

---

## 二、核心谜底揭晓：编译器栈变量重排、对齐填充与数组增长方向

回到上节最大的悬念：我们在 C 语言里明明是按 **`int a` → `short b[6]` → `long long c`** 的顺序声明变量的，可为什么 GCC 反汇编里它们的地址偏移竟然是：
- `a` 在 `[rbp - 0x04]`
- `c` 在 `[rbp - 0x10]`
- `b[1]` 在 `[rbp - 0x1a]`、`b[4]` 在 `[rbp - 0x14]`（反推整个 `b[0..5]` 在 `[rbp - 0x1c]` ～ `[rbp - 0x11]`）？

答案在于现代编译器的两条铁律：**自然对齐（Natural Alignment）**与 **16 字节栈对齐（16-Byte Stack Alignment）**！

1. **为什么 `c` 被提到了 `b[6]` 前面，且和 `a` 之间空出 4 字节？**
   - `a` 占 4 字节，紧贴 `rbp` 放在 `[rbp-0x04 .. rbp-0x01]`。
   - 接下来编译器优先安排需要 **8 字节自然对齐**的 `long long c`。由于 `rbp-0x0c` 不是 8 的倍数（假设 `rbp` 为 16 字节对齐，末尾为 `0`），如果硬把 `c` 塞在 `rbp-0x0c`，CPU 读取 `c` 时就可能跨缓存行（Split Cache Line）带来性能惩罚。
   - 因此编译器在 `[rbp-0x08 .. rbp-0x05]` 主动留出 **4 字节对齐填充（Padding）**，把 `c` 稳稳放在 8 字节对齐的 `[rbp-0x10 .. rbp-0x09]`！
2. **为什么 `b[6]` 紧贴在 `c` 下方，且总栈帧开了 `0x20`（32 字节）而不是 28 字节？**
   - `b[6]` 占 `6 × 2 = 12`（`0x0c`）字节，放在 `[rbp-0x1c .. rbp-0x11]`（首地址 `-0x1c` 满足 `short` 的 2 字节对齐）。
   - 此时已用栈空间为 `0x1c`（28 字节）。但 x86-64 ABI 规定栈指针 `RSP` 在调用子函数前必须保持 **16 字节对齐**，因此编译器再向下补齐 4 字节填充（`[rbp-0x20 .. rbp-0x1d]`），最终 `sub rsp, 0x20`！

### 1. 高精度栈帧全景图（高地址在上，低地址在下）

请牢记这幅图——它凝聚了栈帧分析与栈溢出漏洞研究的全部几何直觉：

```text
高地址 (High Address)
=============================================================================
[rbp + 0x08]  |  Return Address (返回 main 的指令地址, 8B)                   |
--------------+--------------------------------------------------------------+
[rbp + 0x00]  |  Saved RBP (调用者 main 的旧帧指针, 8B)         <-- RBP 指向  |
--------------+--------------------------------------------------------------+
[rbp - 0x04]  |  int a  (4B)  = 0x0000100d  [0d 10 00 00]                    |
--------------+--------------------------------------------------------------+
[rbp - 0x08]  |  [Padding 对齐填充, 4B]  (为让 long long c 按 8 字节对齐)     |
--------------+--------------------------------------------------------------+
[rbp - 0x10]  |  long long c (8B) = 0x000000000000d00d                       |
              |  字节(低->高): [0d d0 00 00 00 00 00 00]                     |
--------------+--------------------------------------------------------------+
[rbp - 0x12]  |  b[5]  (2B, 未初始化脏数据)            ▲                     |
[rbp - 0x14]  |  b[4]  (2B)  = 0xe01a  [1a e0]         │ 数组下标增长方向     |
[rbp - 0x16]  |  b[3]  (2B, 未初始化脏数据)            │ (由低地址向高地址!)  |
[rbp - 0x18]  |  b[2]  (2B, 未初始化脏数据)            │                     |
[rbp - 0x1a]  |  b[1]  (2B)  = 0x100d  [0d 10]         │                     |
[rbp - 0x1c]  |  b[0]  (2B, 未初始化脏数据)            ┴ <-- 数组首地址 &b[0] |
--------------+--------------------------------------------------------------+
[rbp - 0x20]  |  [Padding 16字节栈对齐填充, 4B]                 <-- RSP 指向  |
=============================================================================
低地址 (Low Address)  <--- 栈增长方向 (push / sub rsp 向下延伸)
```

### 2. 逆向与安全核心洞见：两个“反向”碰撞出的栈溢出攻击面

请死死盯住上面这幅图的两个箭头：
- **栈（Stack）** 是从**高地址向低地址**增长的；
- **数组（Array）** 的元素 `b[0] → b[1] → ... → b[5]` 却永远是从**低地址向高地址**递增的！

这意味着：一旦程序缺少边界检查，对 `b[i]` 写入越界（`i >= 6`），数据就会像洪水一样**沿着高地址方向逆流而上**，逐个吞噬排在它上面的所有关键数据：

```mermaid
flowchart TD
    A["合法写入区间: b[0]..b[5] (rbp-0x1c .. rbp-0x11)"] --> B["越界写 b[6]..b[9]: 覆写局部变量 long long c (rbp-0x10)"]
    B --> C["越界写 b[10]..b[13]: 穿透填充区并覆写 int a (rbp-0x04)"]
    C --> D["越界写 b[14]..b[17]: 摧毁 Saved RBP (rbp+0x00)"]
    D --> E["越界写 b[18]..b[21]: 劫持 Return Address (rbp+0x08) 控制 RIP!"]
```

> [!TIP]
> **逆向视角衔接：从局部数组偏移直接算出栈溢出 Payload 精确长度**
> 在二进制漏洞挖掘（Pwn）中，逆向分析一个带局部数组的函数时，你根本不用盲猜溢出字节数！只要从反汇编里找到数组首地址偏移（本例中 `b[0]` 在 `rbp - 0x1c`）：
> - 覆盖到 `c` 需要跳过 `0x1c - 0x10 = 0x0c`（12 字节，即 `b[6]` 的起点）；
> - 覆盖到 `Saved RBP` 需要 `0x1c`（28 字节）；
> - 精准劫持 `Return Address`（`rbp + 0x08`）需要 **`0x1c + 0x08 = 0x24`（36 字节）** 垃圾填充，紧接着的第 37–44 字节就是你注入的新跳转地址！这就是为什么扎实的栈帧读图能力是二进制安全的地基。

---

## 三、指令级动态追踪：GDB 实测快照、截断算术与标志位演进

光看静态汇编还不够，真正的高手会用调试器亲眼验证每一条指令落地后的寄存器与内存字节。下面是在本机对 `/tmp/array_local_no_rz` 执行 `gdb -batch` 抓取的**真实单步追踪过程**（你可以原样复制到终端复现）：

### 1. 可复现 GDB 追踪命令

```bash
gdb -batch \
  -ex "set disassembly-flavor intel" \
  -ex "b *compute_array" \
  -ex "run" \
  -ex "si 4" \
  -ex "info registers rbp rsp rax rdx eflags" \
  -ex "si 2" \
  -ex "x/16hx \$rsp" \
  -ex "si 2" \
  -ex "info registers rax" \
  -ex "x/16hx \$rsp" \
  -ex "si 5" \
  -ex "info registers rax rdx eflags" \
  -ex "x/16hx \$rsp" \
  /tmp/array_local_no_rz
```

### 2. 真实 GDB 运行输出与关键快照解读

```text
Breakpoint 1, compute_array () at /tmp/array_local.c:3
=== 快照 1: 执行完 sub rsp, 0x20，即将执行 a = 0x100d ===
rbp            0x7fffffffd3b0      0x7fffffffd3b0
rsp            0x7fffffffd390      0x7fffffffd390      # 0x7fffffffd3b0 - 0x20 = 0x7fffffffd390
rax            0x555555555181      93824992235905      # ★ 注意此时 RAX 高 32 位是非零值 0x00005555!
rdx            0x7fffffffd508      140737488344328
eflags         0x206               [ PF IF ]

=== 快照 2: 执行完 a = 0x100d ([rbp-0x4]) 和 c = 0xd00d ([rbp-0x10]) ===
0x7fffffffd390: 0x0000  0x0000  0x0000  0x0000  0x0000  0x0000  0x0000  0x0000
0x7fffffffd3a0: 0xd00d  0x0000  0x0000  0x0000  0x0000  0x0000  0x100d  0x0000
                ^^^^^^                                          ^^^^^^
                c 低16位 (rbp-0x10)                             a 低16位 (rbp-0x4)

=== 快照 3: 执行完 mov eax, [rbp-0x4] 与 mov WORD PTR [rbp-0x1a], ax (b[1] = a) ===
rax            0x100d              4109                # ★ 写 32 位 EAX 瞬间把高 32 位 0x5555 清零!
0x7fffffffd390: 0x0000  0x0000  0x0000  0x100d  0x0000  0x0000  0x0000  0x0000
                                        ^^^^^^
                                        b[1] 被精准写入 0x7fffffffd396 (rbp-0x1a)!

=== 快照 4: 执行完 add eax, edx 与 mov WORD PTR [rbp-0x14], ax (b[4] = b[1] + c) ===
rax            0xe01a              57370
rdx            0x100d              4109
eflags         0x212               [ AF IF ]           # ★ add eax, edx 后的真实标志位!
0x7fffffffd390: 0x0000  0x0000  0x0000  0x100d  0x0000  0x0000  0xe01a  0x0000
                                        ^^^^^^                  ^^^^^^
                                        b[1] (-0x1a)            b[4] (-0x14)
```

对照快照 4 的 16 个 16-bit 槽位（`x/16hx $rsp`），把地址从左向右数一遍，正好严丝合缝印证了第二节的栈帧图：

```text
第一行 (0x7fffffffd390 起):
  d390 (-0x20): 0x0000 [填充]  |  d392 (-0x1e): 0x0000 [填充]
  d394 (-0x1c): 0x0000 [b[0]]  |  d396 (-0x1a): 0x100d [b[1]] ★
  d398 (-0x18): 0x0000 [b[2]]  |  d39a (-0x16): 0x0000 [b[3]]
  d39c (-0x14): 0xe01a [b[4]] ★|  d39e (-0x12): 0x0000 [b[5]]

第二行 (0x7fffffffd3a0 起):
  d3a0 (-0x10): 0xd00d  d3a2: 0x0000  d3a4: 0x0000  d3a6: 0x0000  [long long c, 8B] ★
  d3a8 (-0x08): 0x0000  d3aa: 0x0000                              [4B 对齐填充]
  d3ac (-0x04): 0x100d  d3ae: 0x0000                              [int a, 4B] ★
```

### 3. 核心运算 `add eax, edx` 的标志位精确解剖

为什么快照 4 中执行完 `add eax, edx` 后，`eflags` 显示 `[ AF IF ]`（`SF=0, ZF=0, CF=0, OF=0, PF=0, AF=1`），而按理说 `0xe01a` 作为 `short` 是个负数 `-8166`？逐项检查即可豁然开朗：

| 标志位 | 32 位 `add eax, edx`（本例实测：`0x0000d00d + 0x0000100d = 0x0000e01a`） | 若改为 16 位 `add ax, dx`（`0xd00d + 0x100d = 0xe01a`） | 原因解析 |
| :---: | :---: | :---: | :--- |
| **`ZF`** | `0` | `0` | 结果非零 |
| **`SF`** | **`0`**（看 Bit 31！） | **`1`**（看 Bit 15！） | 32 位 `0x0000e01a` 的最高位 Bit 31 为 `0`；16 位 `0xe01a` 的最高位 Bit 15 为 `1`（负数） |
| **`CF`** | `0` | `0` | 无论 32 位还是 16 位，无符号加法均未向更高位进位 |
| **`OF`** | `0` | `0` | 16 位下 `+4109 + (-12275) = -8166`，未超出 `[-32768, 32767]`，无有符号溢出 |
| **`AF`** | `1` | `1` | 最低半字节 `0xd + 0xd = 0x1a`，从 Bit 3 向 Bit 4 产生了进位 |
| **`PF`** | `0` | `0` | 最低字节 `0x1a`（`0001_1010`）含 3 个 `1`（奇数个），偶校验标志 `PF = 0` |

> [!WARNING]
> **避坑指南：为何 `movzx eax, WORD PTR [rbp-0x14]` 返回 `0x0000e01a`，程序却打印 `-8166`？**
> 很多初学者在快照 4 看到 `rax = 0xe01a (57370)` 会彻底懵掉：“不是说返回值是 `-8166` 吗，怎么 `RAX` 里不是 `0xffffffffffffe01a`？”
> 原因就在 **x86-64 ABI 的返回值契约**：当函数签名声明返回 **`short`（16 位）** 时，被调函数**只保证 `AX`（低 16 位）装着合法返回值**，高 48 位是 `0x0000` 还是 `0xffff` 还是垃圾值，ABI 并不强制！真正决定这 16 个比特怎么被当成负数还是正数来用的，是**调用方（Caller）**读取 `AX` 之后执行的扩展指令！

---

## 四、返回值 ABI、Linux Red Zone 与 `-O0` vs `-O2` 优化对比

### 1. 眼见为实：调用方 `main` 如何解读 16 位返回值 `AX`

直接反汇编我们同一份二进制里的 `main` 函数，刚才的疑惑瞬间烟消云散：

```nasm
0000000000001181 <main>:
    118d:  e8 b7 ff ff ff   call   1149 <compute_array>        ; 调用 compute_array，返回时 RAX = 0x0000e01a
    1192:  66 89 45 fe      mov    WORD PTR [rbp-0x2],ax       ; ★ 只抓取低 16 位 AX (0xe01a) 存入局部变量 short res!
    1196:  0f b7 45 fe      movzx  eax,WORD PTR [rbp-0x2]      ; 加载 res 准备传给 printf
    119a:  0f b7 d0         movzx  edx,ax                      ; ★ 第 3 参数 (unsigned short)res -> EDX = 0x0000e01a (零扩展)
    119d:  0f bf 45 fe      movsx  eax,WORD PTR [rbp-0x2]      ; ★ 第 2 参数 (signed short)res   -> EAX = 0xffffe01a (-8166 符号扩展!)
    11a1:  89 c6            mov    esi,eax                     ; 放入 System V 第 2 参数寄存器 ESI
    11a3:  48 8d 05 5e ...  lea    rax,[rip+0xe5e]             ; 加载格式字符串地址 (RIP 相对寻址)
    11aa:  48 89 c7         mov    rdi,rax                     ; 放入 System V 第 1 参数寄存器 RDI
    11ad:  b8 00 00 00 00   mov    eax,0x0                     ; System V 变参约定: AL = 0 表示未使用 XMM 浮点寄存器
    11b2:  e8 99 fe ff ff   call   1050 <printf@plt>           ; 打印 "-8166 (0xe01a)"
```

请留意第 `119a` 行与第 `119d` 行这一对绝妙的同框对比：同一个栈槽 `[rbp-0x2]` 里的 2 字节 `0xe01a`，用 `movzx edx, ax` 读出传给 `%04hx` 得到无符号 `0xe01a`，用 `movsx eax, WORD PTR [rbp-0x2]` 读出传给 `%hd` 得到有符号 `-8166`（`0xffffe01a`）！同时注意 `printf` 在 Linux System V AMD64 下使用 `RDI, RSI, EDX` 传前 3 个参数；而在 Windows x64 下则会使用 `RCX, RDX, R8D` 传参，且调用方必须在函数序言中连同 16 字节对齐要求一并预留 `0x20`（32 字节）Shadow Space（例如至少 `sub rsp, 0x28`，含局部变量时常为 `sub rsp, 0x38`）。

### 2. 默认开启 Linux Red Zone 时的惊人变化

如果你去掉 `-mno-red-zone`，直接运行 `gcc -O0 -fno-stack-protector /tmp/array_local.c`，再看 `compute_array` 的开头与结尾：

```nasm
0000000000001149 <compute_array>:
    1149:  endbr64
    114d:  push   rbp
    114e:  mov    rbp,rsp
    ; ★ 注意! 这里竟然完全没有 sub rsp, 0x20!
    1151:  mov    DWORD PTR [rbp-0x4],0x100d
    1158:  mov    QWORD PTR [rbp-0x10],0xd00d
    ...
    1177:  movzx  eax,WORD PTR [rbp-0x14]
    117b:  pop    rbp                         ; 因为没动过 RSP，尾声连 leave 都省了，只需 pop rbp!
    117c:  ret
```

这就是 Linux System V AMD64 的 **128 字节 Red Zone（红区）**特性：因为 `compute_array` 是不调用任何子函数的**叶子函数（Leaf Function）**，且全部局部变量只占 `0x1c`（28 字节 ≤ 128 字节），ABI 保证信号处理程序不会破坏 `[RSP - 128 .. RSP - 1]` 区间，GCC 干脆省掉 `sub rsp` 和 `leave`！但在 **Windows x64** 上绝对不存在 Red Zone，任何使用局部栈变量的函数都必须老老实实先 `sub rsp, N`。

### 3. 当打开 `-O2` 优化时：整个局部数组如何“凭空消失”？

实际逆向真实软件（商业程序、恶意样本、游戏客户端）时，目标二进制几乎都是带优化（`-O2` / `/O2`）编译的。来看看对同一份 `array_local.c` 开启 `gcc -O2` 后的真实反汇编结果：

```nasm
0000000000001180 <compute_array>:
    1180:  f3 0f 1e fa            endbr64
    1184:  b8 1a e0 ff ff         mov    eax,0xffffe01a   ; ★ 常数折叠! 直接返回 -8166 (32 位符号扩展形式)
    1189:  c3                     ret
```

从 16 条指令、32 字节栈帧，直接坍缩成 **2 条有效指令**！因为 `a`、`c`、`b[1]`、`b[4]` 的所有值在编译期都是完全确定的常量，编译器通过**常量传播（Constant Propagation）**与**死存储消除（Dead Store Elimination）**算出了最终结果 `-8166`，连栈帧都懒得开，数组 `b[6]` 从头到尾根本没机会出现在机器码里！

> [!TIP]
> **逆向视角衔接：如何识别编译优化级别，并衔接下一课 `StructLocalVariable.c`**
> 1. **识别优化指纹**：看到大量 `[rbp-xx]` 反复读写、`mov` 来回倒腾，通常是 Debug/`-O0` 构建；看到极短的函数体、寄存器复用拉满、局部数组被直接折叠成常量或向量化（SIMD）指令，则是 Release/`-O2` 构建。这也是为什么我们在自己写 C 代码做逆向实验时，如果想观察真实的局部数组操作，常需传入外部运行期参数或加上 `volatile` 阻止常量折叠。
> 2. **衔接第 19 课 `StructLocalVariable.c`**：数组是**同类型元素**的连续排列，所有成员间距固定（`index * sizeof(T)`），故可用 SIB `Scale` 或 `IMUL` 统一寻址；而下一课要学习的**结构体（Struct）**是**不同类型成员**的打包排列，成员之间不再有统一步长，而是依赖**固定静态偏移 + 结构体内部 Padding**——你今天掌握的自然对齐与栈帧画图功底，明天立刻就能无缝迁移过去！

---

## 课后动手小练习

### 练习 1：修改数组元素类型与常量，预测栈偏移和返回值

假设将 `compute_array` 改动两处：
1. 将 `c = 0xd00d;` 改为 `c = 0x123456789abc2003LL;`；
2. 保持 `a = 0x100d;`、`b[1] = (short)a;`、`b[4] = b[1] + (short)c;` 不变。

请回答：
1. 编译后的汇编中，`c = 0x123456789abc2003LL;` 还能用单条 `mov QWORD PTR [rbp-0x10], imm32` 完成吗？会变成哪两条指令？
2. `compute_array` 最终返回的 16 位十六进制值以及有符号十进制数分别是多少？

<details><summary>点击查看参考答案与解析</summary>

1. **不能用单条 `mov QWORD PTR [mem], imm32` 完成！**
   - 因为 `0x123456789abc2003` 超出了 32 位有符号立即数的表示范围（`-2^31` ～ `2^31 - 1`）。
   - 编译器会先用 10 字节的 `movabs` 将 64 位立即数装载到通用寄存器，再写入栈内存：
     ```nasm
     movabs rax, 0x123456789abc2003
     mov    QWORD PTR [rbp-0x10], rax
     ```

2. **最终返回值计算**：
   - `b[1] = (short)0x100d = 0x100d`
   - `(short)c` 发生整数截断，只保留最低 16 位：`0x2003`
   - `b[4] = 0x100d + 0x2003 = 0x3010`
   - 观察最高位（Bit 15）：`0x3010` 的最高半字节是 `0x3`（二进制 `0011`），符号位为 `0`（正数）！
   - 转为十进制：`3 × 4096 + 1 × 16 = 12288 + 16 = +12304`。

</details>

---

### 练习 2：根据反汇编逆向还原数组容量与越界距离

你在无源码二进制中看到如下 GCC `-O0` 风格片段（函数内仅有局部数组 `arr` 和一个紧挨其上方的 `int secret`）：

```nasm
push   rbp
mov    rbp, rsp
sub    rsp, 0x30
mov    DWORD PTR [rbp-0x4], 0xdeadbeef    ; secret = 0xdeadbeef
mov    eax, DWORD PTR [rbp-0x28]          ; 加载循环下标 i
cdqe
mov    DWORD PTR [rbp+rax*4-0x24], 0x41   ; arr[i] = 0x41
```

请推断：
1. 数组 `arr` 的元素类型是什么？首元素 `arr[0]` 位于什么栈偏移？
2. 假设 `arr` 紧挨在 `secret` 下方且无多余填充，数组 `arr` 最多包含多少个合法元素？
3. 当下标 `i` 取什么值时，`arr[i] = 0x41` 会精准覆写 `secret`？当 `i` 取什么值时会开始覆写函数的 `Return Address`（`[rbp+0x8]`）？

<details><summary>点击查看参考答案与解析</summary>

1. **元素类型与首地址**：
   - 指令使用 `DWORD PTR` 且 SIB 比例因子为 `*4`，说明元素大小是 4 字节（`int` / `unsigned int`）。
   - 位移常数为 `-0x24`，因此 `arr[0]` 位于 **`[rbp - 0x24]`**。

2. **数组合法容量推断**：
   - `secret` 位于 `[rbp - 0x04]`，从 `rbp - 0x24` 到 `rbp - 0x04` 之间的字节跨度为：`0x24 - 0x04 = 0x20 = 32` 字节。
   - 每个元素占 4 字节，故 `32 / 4 = 8` 个元素，即 **`int arr[8]`**（合法下标 `0` ～ `7`，占用 `[rbp-0x24 .. rbp-0x05]`）。

3. **精准越界下标计算**：
   - 覆写 `secret`（`rbp - 0x04`）：`rbp + i*4 - 0x24 = rbp - 0x04` ⇒ `4i = 0x20 = 32` ⇒ **`i = 8`**（刚好越界 1 格！）。
   - 覆写 `Return Address`（`rbp + 0x08`）：`rbp + i*4 - 0x24 = rbp + 0x08` ⇒ `4i = 0x2c = 44` ⇒ **`i = 11`**（覆写返回地址的低 32 位）与 **`i = 12`**（覆写返回地址的高 32 位）！

</details>

---

### 练习 3：动手在 GDB 中观测开启/关闭 Red Zone 的栈指针行为

将第一节的 `array_local.c` 分别用以下两条命令编译：
- 版本 A：`gcc -O0 -fno-stack-protector -g /tmp/array_local.c -o /tmp/ver_rz`
- 版本 B：`gcc -O0 -fno-stack-protector -mno-red-zone -g /tmp/array_local.c -o /tmp/ver_norz`

在 GDB 中对两个版本的 `compute_array` 下断点并执行到 `b[4]` 赋值处，观察 `$rsp` 与 `&b[4]` 的大小关系。你能解释为什么版本 A 中会出现 `&b[4] < $rsp` 却不会崩溃吗？

<details><summary>点击查看参考答案与解析</summary>

- **实验现象**：
  - 在**版本 B（`-mno-red-zone`）**中，函数开头执行了 `sub rsp, 0x20`，因此 `$rsp = $rbp - 0x20`，所有局部数组元素都满足 `$rsp <= &b[i] < $rbp`（位于当前栈顶之上）。
  - 在**版本 A（默认开启 Red Zone）**中，函数开头只有 `push rbp; mov rbp, rsp`，没有 `sub rsp`，因此 `$rsp == $rbp`！此时 `&b[4] = $rbp - 0x14 = $rsp - 0x14`，**地址竟然在当前栈顶 `RSP` 的下方**！
- **原理解析**：
  - 这是 **Linux System V AMD64 ABI** 定义的 128 字节 **Red Zone** 契约：操作系统内核信号处理与异常处理机制在向用户态栈压栈前，会先主动将 `RSP` 向下跳过 128 字节，确保 `[RSP-128 .. RSP-1]` 不会被异步信号冲毁。
  - 由于 `compute_array` 内部没有 `call` 指令（叶子函数），不会自己把返回地址压进这片区域，GCC 便安全地把 28 字节局部变量直接存放在 Red Zone 内，省下了 `sub rsp` 和 `leave` 两条指令。
  - **逆向提醒**：在 Windows x64 下绝对不会看到 `addr < rsp` 的合法局部变量访问；只要你在逆向分析中看到不减 `rsp` 就直接写 `[rbp-0x14]`，立刻就能判断它大概率是 Linux/macOS System V ABI 编译出的叶子函数！

</details>

<!-- NEXT_STEP_NAV_START -->
---

> ⬅️ 上一课：[局部数组导学与核心指令群——SIB 寻址、IMUL、MOVSX/MOVZX 与宽度扩展](./17-local-variables-arraylocalvariable-c-intro-architecture-10.md) ｜ 📖 [本课目录](./README.md) ｜ ➡️ 下一课：[结构体局部变量导入与内存布局预测](./19-local-variables-structlocalvariable-c-intro-architecture-1.md)
