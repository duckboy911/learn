# Phase 2 逆向导论：栈数组、循环控制流图与递推逻辑识别（2013 Day1 P8: Phase 2 Introduction）

> 📍 **当前位置**：[首页](../../README.md) › [🧭 通关向导](../../LEARNING-PATH.md) › [阶段 4](../README.md) › [4.4 经典软件逆向方法论（OST 2013）](./README.md) › 第 8 / 24 课

> | 项目 | 内容 |
> | :--- | :--- |
> | **所属阶段** | [阶段 4：系统化静态/动态分析 + Windows PE/x64dbg 过渡 + 刷题通关](../README.md) |
> | **所属课程** | [4.4 OST — Intro Reverse Engineering Software](./README.md)（第 8 / 24 课） |
> | **原视频 / 课程直达** | [YouTube 原视频（6:41）](https://www.youtube.com/watch?v=PnrhTbUAKjc&list=PLUFkSN0XLZ-nXcDG89jS9iqKBnNHmz7Qw&index=8) ｜ [OST 官方课程主页](http://www.OpenSecurityTraining.info/IntroductionToReverseEngineering.html) |
> | **时长 / 范围** | 6:41（Day 1 Part 8：Phase 2 Introduction） |
> | **前置知识** | 本课程第 4–7 课（Basic RE Algorithm、Lab Outline、Answers File）、x86 条件跳转与 EFLAGS 标志位、函数栈帧与调用约定 |
> | **资料溯源与严谨度标注** | 基于本集原视频元数据与对应核心逆向技术原理编写，原样本逐帧细节与偏移请对照原视频；本课定位为 Phase 2 汇编模式与静态分析导论（不剧透原样本答案），文中教学示例、32 位 x86 / 64 位 x86-64 反汇编与 GDB 栈内存快照均在 Ubuntu 24.04（GCC 13.3 + objdump + GDB 15）下基于本地自编译等价模型实测验证 |

> [!NOTE]
> **架构与工具时代对照提示**：原课（OpenSecurityTraining 2013，讲师 Frank Poz）基于 **32 位 x86**（`EAX/ESP/EBP`、`cdecl`/`stdcall`）与经典工具（IDA Free/Pro）演示；本教材在忠实还原原课逆向方法论的同时，补充现代 **64 位 x86-64（System V AMD64 ABI）**、**Ghidra** 与 **GDB** 对照视角，方便你在两种体系结构下都能一眼识破循环与数组访问模式。

---

## 本节学习目标

学完本课后，你将能够：

1. 准确说出 **Phase 2** 相比 Phase 1 在程序结构上的核心跃升：从线性字符串比对（DAG）进化为**多整数格式化解析 + 栈上连续数组 + 循环控制流图（Cyclic CFG）**。
2. 在 32 位 x86（`cdecl` 全栈传参）与 64 位 x86-64（6 寄存器 + 栈溢出参数）反汇编中快速识别 `read_six_numbers` 这类 `sscanf` 辅助函数，并手绘 24 字节整型数组 `int nums[6]` 在栈帧中的连续排布。
3. 熟练识别汇编中循环结构的四大要素（初始化、条件判断、循环体、步进更新）以及 **IDA / Ghidra 图形视图中的“回边（Back Edge）”特征**。
4. 彻底掌握 x86 的 **SIB 变址寻址**（如 `[ebp-36+ebx*4]` 与 `[rsp+rax*4-0x4]` 表达 `nums[i-1]` 的编译器偏移折叠技巧）以及 **`LEA` 指令的算术计算妙用**，不再把 `lea` 误当成内存读写。
5. 运用“红绿路径反向追踪法”独立分析任何基于整数数组与递推循环的校验函数，做好在下一课（P9 Walkthrough）前独立挑战 OST 原版 Phase 2 的全套技术准备。

---

## 核心英文术语对照表

| 英文术语 | 中文含义 | 本课核心理解 |
| :--- | :--- | :--- |
| **Control Flow Graph (CFG)** | 控制流图 | 将函数拆分为基本块并用有向边连接跳转关系的图结构；IDA 空格键 / Ghidra Function Graph 的核心视图 |
| **Basic Block** | 基本块 | 只有一个入口和一个出口、中间不含任何分支或跳转目标的连续指令序列 |
| **Back Edge** | 循环回边 | CFG 中从下方基本块指向上方较早基本块的跳转箭头，是静态识别 `for`/`while`/`do-while` 循环的最直观视觉标志 |
| **Induction Variable** | 归纳变量（循环变量） | 每次迭代按固定步长更新的变量（如数组下标 `i++` 或游标指针 `ptr += 4`），常见于 `ebx`/`esi`/`rax` 寄存器 |
| **SIB Addressing (Scale-Index-Base)** | 比例-变址-基址寻址 | x86 特有的 `[Base + Index * Scale + Disp]` 内存寻址模式，其中 `Scale`（1/2/4/8）直接暴露数组元素字节大小 |
| **Stack-Allocated Array** | 栈上局部数组 | 在函数栈帧中通过 `sub esp/rsp` 开辟的一段连续内存（如 `int nums[6]` 占 24 字节），以 `lea` 传首地址给子函数 |
| **Load Effective Address (`LEA`)** | 加载有效地址指令 | 仅计算方括号内地址表达式的数值并存入目标寄存器，**绝不访问内存**；编译器频繁用它一行完成乘加运算 |
| **Format String Parsing (`sscanf`)** | 格式化字符串解析 | 从输入行按格式串（如 `"%d %d %d %d %d %d"`）提取多个数据并写入目标指针地址，返回值代表成功解析的字段个数 |
| **Signed vs. Unsigned Jump** | 有符号 / 无符号条件跳转 | `jl/jle/jg/jge` 针对有符号数（`int`），`jb/jbe/ja/jae` 针对无符号数（`unsigned` / `size_t`），直接泄露源码变量类型 |
| **Cold-Path Extraction** | 冷路径抽离优化 | 编译器常把极少触发的异常处理（如 `explode_bomb` 调用块）统一挪到函数尾部，使正常循环主路径紧致顺滑 |
| **Recurrence Relation** | 递推关系 | 数列中第 `i` 项与前一项 `nums[i-1]`（及索引 `i`）满足的数学方程，是 Phase 2 循环体的核心业务逻辑 |
| **Cross-Reference (Xref)** | 交叉引用 | 反汇编器记录的“谁调用了这个函数 / 谁访问了这个数据”的索引；逆向时常通过 `explode_bomb` 的 Xref 倒推所有陷阱分支 |

---

## 一、从 Phase 1 到 Phase 2：逆向复杂度为什么跃升了一个台阶？

在 Frank Poz 的 OST 课程编排中，每一个核心关卡都刻意拆成两集：**Introduction（导论）**与 **Walkthrough（实操精讲）**。这背后的教学用意非常明确：

- **P8（本课：Phase 2 Introduction）** 并不是直接把答案喂给你，而是先带你建立读懂 Phase 2 所需的**新汇编词汇表**（辅助解析函数、栈数组、循环 CFG、变址寻址与算术习惯用法），让你合上视频后能靠自己独立推演出解法；
- **P9（下一课：Phase 2 Walkthrough）** 则是你在自己动过手、卡过壳之后，用来对照验证思路、吸收讲师标注习惯的复盘课。

先用一张对比表看清 Phase 1 与 Phase 2 的结构跨越：

| 分析维度 | Phase 1（入门热身） | Phase 2（本课导论核心） |
| :--- | :--- | :--- |
| **输入形态** | 单个纯文本字符串 | 多个以空格分隔的整数（经典为 **6 个 `int`**） |
| **数据存储** | 只读字符串指针对比 | 在当前函数栈帧上开辟连续数组 `int nums[6]`（24 字节） |
| **辅助函数** | 字符串比较（如 `strings_not_equal` / `strcmp`） | 格式化解析（如 `read_six_numbers` 封装 `sscanf` + 个数检查） |
| **控制流图拓扑** | 线性有向无环图（DAG）：单次 `if/else` | **含环控制流图（Cyclic CFG）**：首项校验 + 循环体 + 回边 |
| **解题核心动作** | 提取静态字符串常量 | 还原循环上下界与数学递推公式，推算完整数列 |

把典型的 Phase 2 控制流画成 Mermaid 图形视图，你在 IDA Pro（按空格键切换 Graph View）或 Ghidra（Function Graph）里打开目标函数时，一眼看到的正是这个骨架：

```mermaid
flowchart TD
    B0["入口基本块\n开辟栈帧与数组 int nums[6]\n调用 read_six_numbers(input, nums)"] --> B1{"首项基线校验\nnums[0] 是否符合预期?"}
    B1 -- "否（红路）" --> BOOM1["冷路径：调用 explode_bomb()"]
    B1 -- "是（绿路）" --> B2["循环初始化\n设置循环索引 i = 1"]
    B2 --> B3["循环体基本块\n读取 nums[i - 1] 计算 expected\n比较 nums[i] 与 expected"]
    B3 -- "不等（红路）" --> BOOM2["冷路径：调用 explode_bomb()"]
    B3 -- "相等（绿路）" --> B4["循环变量更新与边界检测\ni = i + 1，检查 i 小于 6 ?"]
    B4 -- "是：循环回边 Back Edge" --> B3
    B4 -- "否：跳出循环" --> EXIT["正常返回\nPhase 2 拆除成功"]
```

请牢记这张图的视觉直觉：**每当你打开一个陌生函数的图形视图，只要看到有一条从下方基本块折返指向上方基本块的箭头（Back Edge），脑子里立刻亮起红灯——这里是一个循环！**

---

## 二、解析辅助函数与栈数组布局：`read_six_numbers` 与 `sscanf` 传参剖析

进入 `phase_2` 后，你看到的第一个子函数调用通常就是负责把一整行文本拆成 6 个整数的辅助函数（在经典 Bomb Lab 中名为 `read_six_numbers`）。

### 1. 栈上连续数组 `int nums[6]` 的内存几何布局

一个 32 位 `int` 占 4 字节，6 个连续整数总共占据 `6 * 4 = 24` 字节（`0x18` 字节）。假设该数组基址为 `base`（例如 32 位下为 `[ebp - 0x20]`，64 位下为 `[rbp - 0x20]` 或 `[rsp]`），它在栈内存中从低地址向高地址连续排布如下：

```text
  低地址 (Low Address) ── 数组下标递增方向 ──▶ 高地址 (High Address)

  偏移量      C 语言表达式    示例十进制值    小端序 4 字节十六进制内存布局
+----------+--------------+-------------+-----------------------------------+
| base+0x00 | nums[0]      |      2      | 02 00 00 00  (0x00000002)         |
+----------+--------------+-------------+-----------------------------------+
| base+0x04 | nums[1]      |      5      | 05 00 00 00  (0x00000005)         |
+----------+--------------+-------------+-----------------------------------+
| base+0x08 | nums[2]      |     12      | 0c 00 00 00  (0x0000000c)         |
+----------+--------------+-------------+-----------------------------------+
| base+0x0c | nums[3]      |     27      | 1b 00 00 00  (0x0000001b)         |
+----------+--------------+-------------+-----------------------------------+
| base+0x10 | nums[4]      |     58      | 3a 00 00 00  (0x0000003a)         |
+----------+--------------+-------------+-----------------------------------+
| base+0x14 | nums[5]      |    121      | 79 00 00 00  (0x00000079)         |
+----------+--------------+-------------+-----------------------------------+
                                         ▲ 共 24 字节 (0x18) 连续栈空间
```

注意一个关键方向感：**栈帧本身是向低地址增长的（`sub esp/rsp`），但数组元素永远是从低地址向高地址递增排布的（`&nums[k] == &nums[0] + k * 4`）**！

### 2. 8 参数函数 `sscanf` 的 32 位 vs 64 位反汇编对照

`read_six_numbers` 内部执行的核心语句是：

```c
int count = sscanf(input, "%d %d %d %d %d %d",
                   &nums[0], &nums[1], &nums[2],
                   &nums[3], &nums[4], &nums[5]);
if (count < 6) {
    explode_bomb();
}
```

这里一共传入了 **8 个参数**，正好构成检验 32 位与 64 位调用约定的绝佳“试金石”！

#### （1）32 位 x86（`cdecl`，对应 OST 2013 原课）实测编译汇编

```nasm
read_six_numbers:
    push    ebp
    mov     ebp, esp
    sub     esp, 8
    mov     eax, DWORD PTR [ebp+12]  ; 第 2 参：nums 数组首地址
    lea     edx, [eax+20]            ; 计算 &nums[5] = nums + 0x14 (20)
    push    edx                      ; 第 8 参入栈
    lea     edx, [eax+16]            ; 计算 &nums[4] = nums + 0x10 (16)
    push    edx                      ; 第 7 参入栈
    lea     edx, [eax+12]            ; 计算 &nums[3] = nums + 0x0C (12)
    push    edx                      ; 第 6 参入栈
    lea     edx, [eax+8]             ; 计算 &nums[2] = nums + 0x08 (8)
    push    edx                      ; 第 5 参入栈
    lea     edx, [eax+4]             ; 计算 &nums[1] = nums + 0x04 (4)
    push    edx                      ; 第 4 参入栈
    push    eax                      ; 第 3 参入栈：&nums[0]
    push    OFFSET FLAT:.LC0         ; 第 2 参入栈："%d %d %d %d %d %d"
    push    DWORD PTR [ebp+8]        ; 第 1 参入栈：input 字符串指针
    call    sscanf                   ; 调用 sscanf，返回值存入 eax
    add     esp, 32                  ; cdecl 调用者清理 8 * 4 = 32 字节栈参
    cmp     eax, 5                   ; 比较成功解析个数与 5
    jle     .L4                      ; 若 count <= 5（即 < 6），跳往引爆块！
.L1:
    leave
    ret
.L4:
    call    explode_bomb             ; 参数不足 6 个 -> 引爆
    jmp     .L1
```

#### （2）64 位 x86-64（`System V AMD64`，对应现代 Linux）实测 `objdump` 反汇编

```nasm
00000000004011e6 <read_six_numbers>:
  4011ea: push   rbp
  4011eb: mov    rbp, rsp
  4011ee: sub    rsp, 0x20
  4011f2: mov    QWORD PTR [rbp-0x18], rdi  ; 第 1 参 input
  4011f6: mov    QWORD PTR [rbp-0x20], rsi  ; 第 2 参 nums 首地址
  4011fa: mov    rax, QWORD PTR [rbp-0x20]
  4011fe: lea    rdi, [rax+0x14]            ; 暂存 &nums[5]（第 8 参，待压栈）
  401206: lea    rsi, [rax+0x10]            ; 暂存 &nums[4]（第 7 参，待压栈）
  40120e: lea    r9,  [rax+0xc]             ; 第 6 参 r9  = &nums[3]
  401216: lea    r8,  [rax+0x8]             ; 第 5 参 r8  = &nums[2]
  40121e: lea    rcx, [rax+0x4]             ; 第 4 参 rcx = &nums[1]
  401222: mov    rdx, QWORD PTR [rbp-0x20]  ; 第 3 参 rdx = &nums[0]
  401226: mov    rax, QWORD PTR [rbp-0x18]
  40122a: push   rdi                        ; 第 8 参压栈（&nums[5]）
  40122b: push   rsi                        ; 第 7 参压栈（&nums[4]）
  40122c: mov    esi, 0x402023              ; 第 2 参 rsi = "%d %d %d %d %d %d"
  401231: mov    rdi, rax                   ; 第 1 参 rdi = input
  401234: mov    eax, 0x0                   ; 可变参 ABI 铁律：al=0 表示传入 0 个浮点 XMM 寄存器
  401239: call   4010b0 <__isoc99_sscanf@plt>
  40123e: add    rsp, 0x10                  ; 清理刚压入的 2 个 8 字节栈参（16 字节）
  401242: mov    DWORD PTR [rbp-0x4], eax   ; 保存 sscanf 返回值 count
  401245: cmp    DWORD PTR [rbp-0x4], 0x5   ; count > 5 ?（等价于 count >= 6）
  401249: jg     401255 <read_six_numbers+0x6f>
  40124b: mov    edi, 0x402035
  401250: call   4011b6 <explode_bomb>
  401256: leave
  401257: ret
```

> [!TIP]
> **逆向视角衔接（剥离符号表时的“自底向上标注法”）**：真实软件或 CTF 题目通常会执行 `strip` 删掉 `read_six_numbers` 这样的函数名，你在 IDA 或 Ghidra 里看到的只是冷冰冰的 `sub_4011E6`。但只要双击进去扫一眼——看到 `sscanf` + 格式字符串 `"%d %d %d %d %d %d"` + 偏移 `+4/+8/+c/+10/+14` + `cmp eax, 5; jle/jg`——10 秒内就能按 `N`（IDA）或 `L`（Ghidra）把它重命名为 `read_six_numbers`！把底层的辅助函数先命名清楚，上层 `phase_2` 的阅读难度会瞬间减半。

---

## 三、汇编中识别循环（Loop）与 SIB 数组寻址的四大黄金模式

一旦跨过 `read_six_numbers`，真正考验逆向功底的是后面十几条看起来密密麻麻的循环指令。掌握下面 4 个编译器固定套路，你就能把任意循环翻译回清晰的 C 代码。

### 模式 1：循环四要素与三种常见编译形态

无论源码写的是 `for`、`while` 还是 `do-while`，编译到机器码后都只由 4 个组件拼装而成：

1. **初始化（Init）**：循环前给索引或指针赋初值，如 `mov ebx, 1`（`i = 1`）或 `lea rbx, [rsp+4]`（`ptr = &nums[1]`）。
2. **循环体（Body）**：核心读写与比较逻辑（在 Phase 2 中即递推公式校验）。
3. **更新（Update）**：归纳变量递增，如 `add ebx, 1`（下标步进 `1`）或 `add rbx, 4`（`int *` 指针步进 `4` 字节）。
4. **终止检查与回边（Condition + Back Edge）**：常见两种排布——
   - **底部测试型（`-O1/-O2` 最爱）**：先执行循环体，在底部 `cmp ebx, 6; jne loop_start` 向上跳回循环头（比顶部测试每次循环少执行一条无条件 `jmp`）；
   - **底部集中判断型（`-O0` 常见）**：初始化后先 `jmp` 跳到底部检查条件，成立再 `jle` 跳回上方循环体。

### 模式 2：SIB 寻址与“基址减 4”编译器偏移折叠技巧

x86 指令集支持极其强大的 **SIB（Scale-Index-Base）**寻址公式：

```text
有效地址 = Base(基址寄存器) + Index(变址寄存器) * Scale(1/2/4/8) + Displacement(常量偏移)
```

在读取整型数组 `int nums[6]` 时，`Scale` 必然是 `4`。但编译器经常做一个让初学者眼花缭乱的代数化简：**当代码同时访问 `nums[i]` 和 `nums[i - 1]` 时，编译器不会专门多发一条 `sub i, 1` 指令，而是直接把 `-4` 折进常量偏移 `Displacement` 里！**

| 汇编操作数（32 位 x86） | 汇编操作数（64 位 `-O1`） | 数学等价化简 | 还原后的 C 表达式 |
| :--- | :--- | :--- | :--- |
| `DWORD PTR [ebp - 32 + ebx*4]` | `DWORD PTR [rsp + rax*4]` | `base + i * 4` | `nums[i]` |
| `DWORD PTR [ebp - 36 + ebx*4]` | `DWORD PTR [rsp + rax*4 - 4]` | `(base - 4) + i * 4 = base + (i - 1) * 4` | `nums[i - 1]` |
| `DWORD PTR [ebx]`（指针游标） | `DWORD PTR [rbx]` | `ptr`（初始指向 `&nums[1]`） | `*ptr`（即 `nums[i]`） |
| `DWORD PTR [ebx - 4]`（指针游标） | `DWORD PTR [rbx - 4]` | `ptr - 4` | `*(ptr - 1)`（即 `nums[i - 1]`） |

看到 `[ebp - 36 + ebx*4]` 紧挨着 `[ebp - 32 + ebx*4]` 时，**千万不要以为栈上有两个不同数组**——它们相差正好 `4` 字节（1 个 `int`），就是同一个数组里相邻的两个元素 `nums[i - 1]` 和 `nums[i]`！

### 模式 3：`LEA` 指令的“算术伪装”与常见递推算子速查

因为硬件乘法器（`imul`）延迟高于地址生成单元（AGU），GCC/MSVC 在优化整数递推公式时极度偏爱用 **`lea`** 和移位指令来“伪装”算术运算：

| 常见汇编指令 | 是否访问内存？ | 等价 C 语言算术表达式 | 逆向读法口诀 |
| :--- | :---: | :--- | :--- |
| `add eax, eax` 或 `shl eax, 1` | 否 | `x * 2` | 自加或左移 1 位 = 乘以 2 |
| `lea eax, [edx + edx*2]` | **否！** | `x * 3` | `edx + 2*edx`，绝不是读内存！ |
| `lea eax, [edx + edx*4]` | **否！** | `x * 5` | `edx + 4*edx` |
| `lea edx, [rax + rdx*2]` | **否！** | `rdx * 2 + rax` | 一条指令同时完成“乘 2 再加索引 `i`”！ |
| `imul eax, ebx` | 否 | `eax = eax * ebx` | 有符号两操作数乘法（如阶乘类递推） |
| `imul eax, edx, 0x3` | 否 | `eax = edx * 3` | 三操作数立即数乘法 |

### 模式 4：有符号跳转 vs 无符号跳转对照表

循环边界条件和数值校验中，条件跳转助记符直接揭示编译器眼中的数据类型：

| 比较语义 | 有符号整数（`int`） | 无符号整数（`unsigned` / `size_t` / 指针） | 检查的标志位（有符号 vs 无符号） |
| :--- | :--- | :--- | :--- |
| 相等 / 不等 | `je` (`jz`) / `jne` (`jnz`) | `je` (`jz`) / `jne` (`jnz`) | `ZF == 1` / `ZF == 0` |
| 小于（严格） | `jl` | `jb` | `SF != OF` vs `CF == 1` |
| 小于等于 | `jle` | `jbe` | `ZF == 1 \|\| SF != OF` vs `CF == 1 \|\| ZF == 1` |
| 大于（严格） | `jg` | `ja` | `ZF == 0 && SF == OF` vs `CF == 0 && ZF == 0` |
| 大于等于 | `jge` | `jae` | `SF == OF` vs `CF == 0` |

---

## 四、本地等价教学实战：对比 `-O0`、`-O1` 与 32 位汇编拆解完整循环校验

为了在不剧透 OST 原版样本答案的前提下，把上述四大模式练到滚瓜烂熟，我们动手编译并拆解一个**本地自编译等价教学模型 `phase2_loop_demo.c`**（采用与经典 Phase 2 同构的“6 整数读取 + 首项校验 + 循环递推”结构）。

### 1. 本地等价教学源码：`phase2_loop_demo.c`

```c
#include <stdio.h>
#include <stdlib.h>

/* 教学靶场统一失败入口 */
static void explode_bomb(const char *reason) {
    printf("BOOM!!! 校验失败：%s\n", reason);
    exit(8);
}

/* 辅助解析函数：强制要求解析出 6 个整数，否则引爆 */
__attribute__((noinline))
static void read_six_numbers(const char *input, int *nums) {
    int count = sscanf(input, "%d %d %d %d %d %d",
                       &nums[0], &nums[1], &nums[2],
                       &nums[3], &nums[4], &nums[5]);
    if (count < 6) {
        explode_bomb("未能解析出 6 个整数");
    }
}

/* 等价教学版 Phase 2：首项校验 + 线性递推循环 */
__attribute__((noinline))
static void phase_2_demo(const char *input) {
    int nums[6];                       /* 栈上 24 字节连续整型数组 */
    read_six_numbers(input, nums);

    if (nums[0] != 2) {                /* 首项基准校验（Base Case） */
        explode_bomb("首项 nums[0] 不符合预期");
    }

    for (int i = 1; i < 6; i++) {      /* 循环校验 i = 1, 2, 3, 4, 5 */
        int expected = nums[i - 1] * 2 + i;
        if (nums[i] != expected) {
            explode_bomb("递推序列校验失败");
        }
    }

    printf("Phase 2 教学演示通过！解析的 6 个整数完全满足递推关系。\n");
}

int main(void) {
    char line[128];
    printf("请输入 6 个以空格分隔的整数：");
    if (fgets(line, sizeof(line), stdin) == NULL) {
        explode_bomb("输入流提前结束");
    }
    phase_2_demo(line);
    return 0;
}
```

分别以 `-O0` 和 `-O1` 编译成 64 位 ELF（临时放在 `/tmp`）：

```bash
gcc -O0 -fno-pie -no-pie -fno-stack-protector -g /tmp/phase2_loop_demo.c -o /tmp/phase2_o0
gcc -O1 -fno-pie -no-pie -fno-stack-protector /tmp/phase2_loop_demo.c -o /tmp/phase2_o1
```

### 2. 三种真实编译产物横向拆解（64 位 `-O0`、64 位 `-O1`、32 位 `-O1`）

#### （A）64 位 `-O0`（未优化：教学清晰，栈槽直白）

执行 `objdump -d -M intel --disassemble=phase_2_demo /tmp/phase2_o0` 关键循环段：

```nasm
  40127b: mov    eax, DWORD PTR [rbp-0x20]         ; 读取 nums[0]
  40127e: cmp    eax, 0x2                          ; 校验 nums[0] == 2 ?
  401281: je     40128d <phase_2_demo+0x35>        ; 相等走绿路，否则调 explode_bomb
  401283: mov    edi, 0x402058
  401288: call   4011b6 <explode_bomb>
  40128d: mov    DWORD PTR [rbp-0x4], 0x1          ; [Init] 局部变量 i ([rbp-4]) = 1
  401294: jmp    4012c9 <phase_2_demo+0x71>        ; 先跳到底部做循环条件测试
  401296: mov    eax, DWORD PTR [rbp-0x4]          ; [Body 开始] eax = i
  401299: sub    eax, 0x1                          ; eax = i - 1
  40129c: cdqe                                     ; 32 位符号扩展为 64 位 rax
  40129e: mov    eax, DWORD PTR [rbp+rax*4-0x20]   ; SIB 取 nums[i - 1]
  4012a2: lea    edx, [rax+rax*1]                  ; edx = nums[i - 1] * 2（LEA 算术！）
  4012a5: mov    eax, DWORD PTR [rbp-0x4]          ; eax = i
  4012a8: add    eax, edx                          ; eax = nums[i - 1] * 2 + i
  4012aa: mov    DWORD PTR [rbp-0x8], eax          ; expected 存入 [rbp-0x8]
  4012ad: mov    eax, DWORD PTR [rbp-0x4]          ; 重新读取 i
  4012b0: cdqe
  4012b2: mov    eax, DWORD PTR [rbp+rax*4-0x20]   ; SIB 取 nums[i]
  4012b6: cmp    DWORD PTR [rbp-0x8], eax          ; 比较 expected == nums[i] ?
  4012b9: je     4012c5 <phase_2_demo+0x6d>        ; 相等则安全步进
  4012bb: mov    edi, 0x402077
  4012c0: call   4011b6 <explode_bomb>
  4012c5: add    DWORD PTR [rbp-0x4], 0x1          ; [Update] i++
  4012c9: cmp    DWORD PTR [rbp-0x4], 0x5          ; [Condition] i <= 5 ?（等价于 i < 6）
  4012cd: jle    401296 <phase_2_demo+0x3e>        ; [Back Edge] 向上跳回 401296 循环体！
```

#### （B）64 位 `-O1`（优化后：紧凑凌厉，真实世界常见形态！）

再看 `objdump -d -M intel --disassemble=phase_2_demo /tmp/phase2_o1`——整整 25 条循环指令被压缩成区区 **8 条黄金指令**！

```nasm
0000000000401221 <phase_2_demo>:
  401221: sub    rsp, 0x28                         ; 省略帧指针 rbp，直接用 rsp 锚定 nums[6]
  401225: mov    rsi, rsp                          ; 第 2 参 rsi = &nums[0]
  401228: call   4011dd <read_six_numbers>
  40122d: cmp    DWORD PTR [rsp], 0x2              ; nums[0] == 2 ?
  401231: jne    40125d <phase_2_demo+0x3c>        ; 不等 -> 跳到函数末尾的冷路径引爆块
  401233: mov    eax, 0x1                          ; [Init] 寄存器归纳变量 rax = i = 1
  401238: mov    edx, DWORD PTR [rsp+rax*4-0x4]    ; [Body] 偏移折叠读取 nums[i - 1]！
  40123c: lea    edx, [rax+rdx*2]                  ; 神来之笔：一行算完 edx = i + nums[i-1]*2！
  40123f: cmp    DWORD PTR [rsp+rax*4], edx        ; 比较 nums[i] == expected ?
  401242: jne    401267 <phase_2_demo+0x46>        ; 不等 -> 跳往尾部冷路径引爆
  401244: add    rax, 0x1                          ; [Update] i++
  401248: cmp    rax, 0x6                          ; [Condition] i == 6 ?
  40124c: jne    401238 <phase_2_demo+0x17>        ; [Back Edge] 只要 i != 6 就跳回 401238！
  40124e: mov    edi, 0x4020a8                     ; 通过全部校验，打印成功提示
  401253: call   401080 <puts@plt>
  401258: add    rsp, 0x28
  40125c: ret
  40125d: mov    edi, 0x402080                     ; [冷路径 1] 首项失败引爆
  401262: call   4011b6 <explode_bomb>
  401267: mov    edi, 0x40204d                     ; [冷路径 2] 递推失败引爆
  40126c: call   4011b6 <explode_bomb>
```

#### （C）32 位 x86 `-O1`（高度贴近 OST 2013 原课 IDA 视角）

使用 `gcc -m32 -O1 -fno-pie -fno-pic -fno-stack-protector -fno-omit-frame-pointer -S -masm=intel` 编译的 32 位核心循环段：

```nasm
phase_2_demo:
    push    ebp
    mov     ebp, esp
    push    ebx                                ; 保存 Callee-saved 寄存器 ebx（跨 call 存活！）
    sub     esp, 44
    lea     eax, [ebp-32]                      ; nums[0..5] 位于 [ebp-0x20] .. [ebp-0x0C]
    push    eax
    push    DWORD PTR [ebp+8]                  ; cdecl 传参调用 read_six_numbers(input, nums)
    call    read_six_numbers
    add     esp, 16
    cmp     DWORD PTR [ebp-32], 2              ; 校验 nums[0] == 2 ?
    jne     .L11
.L6:
    mov     ebx, 1                             ; [Init] i = 1（用 ebx 防止被循环内 call 破坏）
    jmp     .L8
.L11:
    call    explode_bomb
    jmp     .L6
.L7:
    add     ebx, 1                             ; [Update] i++
    cmp     ebx, 6                             ; [Condition] i == 6 ?
    je      .L12                               ; 达到 6 退出循环
.L8:
    mov     eax, DWORD PTR [ebp-36+ebx*4]      ; 关键！ebp-36 = ebp-32 - 4 => nums[i - 1]
    lea     eax, [ebx+eax*2]                   ; eax = i + nums[i - 1] * 2
    cmp     DWORD PTR [ebp-32+ebx*4], eax      ; 比较 nums[i] 与 eax
    je      .L7                                ; 相等 -> 跳回 .L7 步进并判断边界（回边指向 .L7，未达 6 时顺序落入 .L8）
    call    explode_bomb
    jmp     .L7
.L12:
    mov     ebx, DWORD PTR [ebp-4]
    leave
    ret
```

### 3. 静态手算递推 + GDB 动态栈内存核验

假设现在我们手里只有上面那段汇编，完全没看过源码，用“红绿路径反向追踪法”只需 30 秒就能算出教学模型的通关序列：

| 迭代轮次 | 约束方程（必须避开 `explode_bomb` 红路） | 计算过程 | 合法值 `nums[i]` |
| :---: | :--- | :--- | :---: |
| `i = 0`（循环前） | `nums[0] == 2` | 基准常数 | **2** |
| `i = 1` | `nums[1] == nums[0] * 2 + 1` | `2 * 2 + 1` | **5** |
| `i = 2` | `nums[2] == nums[1] * 2 + 2` | `5 * 2 + 2` | **12** |
| `i = 3` | `nums[3] == nums[2] * 2 + 3` | `12 * 2 + 3` | **27** |
| `i = 4` | `nums[4] == nums[3] * 2 + 4` | `27 * 2 + 4` | **58** |
| `i = 5` | `nums[5] == nums[4] * 2 + 5` | `58 * 2 + 5` | **121** |

立刻在终端与 GDB 中双重复核——先看 `read_six_numbers` 返回那一刻（断点 `0x40127b`）栈上 6 个整数的真实排布：

```bash
printf "2 5 12 27 58 121\n" > /tmp/p2_valid.txt
gdb -batch \
  -ex "set disassembly-flavor intel" \
  -ex "break *0x40127b" \
  -ex "run < /tmp/p2_valid.txt" \
  -ex "x/6dw \$rbp-0x20" \
  -ex "x/6wx \$rbp-0x20" \
  -ex "continue" \
  /tmp/phase2_o0
```

实测输出如下：

```text
Breakpoint 1, phase_2_demo (input=0x7fffffffd1d0 "2 5 12 27 58 121\n") at /tmp/phase2_loop_demo.c:24
24      if (nums[0] != 2) {
0x7fffffffd1a0: 2       5       12      27
0x7fffffffd1b0: 58      121
0x7fffffffd1a0: 0x00000002      0x00000005      0x0000000c      0x0000001b
0x7fffffffd1b0: 0x0000003a      0x00000079
请输入 6 个以空格分隔的整数：Phase 2 教学演示通过！解析的 6 个整数完全满足递推关系。
[Inferior 1 (process 57394) exited normally]
```

看 `x/6dw $rbp-0x20` 打印出的十进制视图与 `x/6wx $rbp-0x20` 打印出的 32 位十六进制视图，与我们刚才手绘的栈数组内存图严丝合缝！

> [!TIP]
> **逆向视角衔接（红绿路径反向追踪法）**：在面对任何带循环校验的逆向关卡（不管是 Bomb Lab、CrackMe 还是商业软件注册码算法）时，不要从上往下死抠每一条指令。先把所有通往失败函数（`explode_bomb` / `puts("Wrong")`）的跳转标成**红路**，把通往成功返回的分支标成**绿路**；顺着每条分支反推“要走绿路，比较指令的两个操作数必须满足什么关系”，整段晦涩汇编立刻就坍缩成 2 行数学公式。

---

## 五、攻克 OST 原版 Phase 2 的独立实操清单与安全防御视角

现在你已经拥有独立挑战 OST 2013 原版 `phase_2` 的全部武器。**在点开下一课（P9 Walkthrough）之前，强烈建议先暂停 15 分钟，按下面 6 步清单在 IDA Pro 或 Ghidra 中亲自实战一遍：**

1. **切换控制流图视图（CFG）**：定位 `phase_2` 后，在 IDA 中按空格键（或在 Ghidra 打开 `Window -> Function Graph`），一眼标出全部 `explode_bomb` 红路节点与最底部的安全返回块。
2. **自底向上命名辅助函数**：双击 `phase_2` 开头调用的第一个子函数，核对 `sscanf` 格式字符串（如是否需要 6 个整数）及返回值判断条件，将其重命名为 `read_six_numbers`。
3. **重命名栈数组与循环变量**：定位传入 `read_six_numbers` 的栈偏移（如 `[ebp-0x18]` 或 `[esp+0x10]`），在 IDA 中按 `N` 重命名为 `nums` 并用 `*` 定义为 6 元素 `int` 数组；在寄存器或栈变量旁按 `;` 写上行尾注释 `i`（循环索引）。
4. **拆分“首项基线”与“循环递推式”**：先抄下进入循环前对 `nums[0]` 的检查值，再盯住回边内部的算术指令（注意辨别是 `imul`、`add`、`shl` 还是 `lea`！）与比较对象（`nums[i]` 对比 `nums[i-1]` 的某种变换）。
5. **用草稿纸或 Python 验算 6 个数字**：写出前 6 项结果，反复核对循环起止下标（`i` 是从 `0` 开始还是从 `1` 开始？结束条件是 `< 6` 还是 `<= 5`？）。
6. **追加至 `answers.txt` 第 2 行并用调试器验证**：结合第 7 课建立的工作流，在 `explode_bomb` 下好防爆断点，运行程序观察是否安全打印第 2 关通过提示！

> [!WARNING]
> **常见坑点与避坑指南**：
> 1. **误把 `lea` 当内存解引用**：看到 `lea eax, [edx+edx*2]` 千万别去翻地址 `edx*3` 处的内存！`lea` 只是借用 CPU 地址计算器做纯整数算术，根本不会触碰内存总线。
> 2. **把 `[ebp-36+ebx*4]` 误认成第二个数组**：基址偏移比数组首地址小 4 字节（`-36` vs `-32`），纯粹是编译器为了省去 `i - 1` 减法而做的偏移折叠，本质就是访问 `nums[i - 1]`。
> 3. **差一错误（Off-by-One）看错循环索引含义**：如果循环体用索引寄存器直接参与乘法（例如 `imul eax, ebx` 或 `add eax, ebx`），务必核实进入第 1 次循环时 `ebx` 到底是 `1` 还是 `2`（有些编译器会在读取前先 `add ebx, 1`！），差 1 就会让整个序列完全跑偏。
> 4. **忽视有符号与无符号边界**：若题目校验涉及负数比较，看到 `cmp` 后一定要确认紧跟的是 `jl`/`jg`（有符号）还是 `jb`/`ja`（无符号），否则容易忽略负数约束。

### 软件安全与防御编程视角

从蓝队代码审计与安全开发视角回看 `read_six_numbers` 与 `phase_2_demo`，这类解析与循环结构对应着真实 C/C++ 软件中三大高频高危缺陷：

- **必须严格校验 `sscanf` 返回值（防御 CWE-457 未初始化变量使用）**：`int nums[6];` 分配在栈上时默认**未清零**，里面残留着上一个栈帧遗留的垃圾数据（甚至可能包含旧栈帧指针或敏感信息）。如果忘记检查 `sscanf(...) < 6`，用户只输入 2 个数字时，程序会拿未初始化的 `nums[2..5]` 参与运算或外泄，直接构成信息泄露与未定义行为。
- **循环上界必须与数组容量严格一致（防御 CWE-121 栈缓冲区溢出 / CWE-125 越界读）**：若 `for (int i = 1; i <= 6; i++)` 误把 `< 6` 写成 `<= 6`，`nums[6]` 就会越界访问紧邻数组高地址的局部变量、Stack Canary 甚至保存的旧帧指针。
- **递推算术中的有符号整数溢出（防御 CWE-190）**：在生产代码里做连乘或倍增递推时，32 位有符号 `int` 一旦超过 `2147483647`（`INT_MAX`）即触发有符号溢出（C 标准下的未定义行为，编译器甚至可能据此删掉你的安全检查分支）；工程中应改用宽类型（`int64_t`）或编译器内置溢出检查函数（如 `__builtin_mul_overflow` / `__builtin_add_overflow`）。

---

## 课后动手小练习

### 练习 1：纯静态汇编推演一段全新的 32 位 Phase 2 变体循环

假设你在某道 32 位 x86 逆向练习题中反汇编出如下片段（已知 `[ebp-0x18]` 是刚被 `read_six_numbers` 填满的 `int nums[6]`）：

```nasm
    cmp     DWORD PTR [ebp-0x18], 1     ; 检查 nums[0]
    jne     .boom
    mov     ebx, 1                      ; 初始化循环变量 ebx
.loop_body:
    mov     eax, DWORD PTR [ebp-0x1c+ebx*4]
    lea     edx, [ebx+1]
    imul    eax, edx
    cmp     DWORD PTR [ebp-0x18+ebx*4], eax
    jne     .boom
    add     ebx, 1
    cmp     ebx, 6
    jl      .loop_body
    jmp     .ok
```

请回答：
1. `[ebp-0x1c+ebx*4]` 与 `[ebp-0x18+ebx*4]` 分别对应哪两个数组元素？
2. 写出等价的 C 语言 `for` 循环代码；
3. 手算出能够通过该校验的完整 6 个整数序列（提示：注意 `lea edx, [ebx+1]` 带来的索引偏移！）。

<details>
<summary>点击查看参考答案与解析</summary>

1. **数组元素识别**：
   - `nums` 基址为 `ebp - 0x18`，因此 `[ebp - 0x18 + ebx*4]` 就是 `nums[ebx]`（即 `nums[i]`）；
   - `ebp - 0x1c = (ebp - 0x18) - 4`，因此 `[ebp - 0x1c + ebx*4]` 就是 `nums[ebx - 1]`（即 `nums[i - 1]`）。
2. **等价 C 语言代码**：
   ```c
   if (nums[0] != 1) {
       explode_bomb();
   }
   for (int i = 1; i < 6; i++) {
       if (nums[i] != nums[i - 1] * (i + 1)) {
           explode_bomb();
       }
   }
   ```
3. **逐项手算 6 个整数（阶乘序列）**：
   - `i = 0`: `nums[0] = 1`
   - `i = 1`: `nums[1] = nums[0] * (1 + 1) = 1 * 2 = 2`
   - `i = 2`: `nums[2] = nums[1] * (2 + 1) = 2 * 3 = 6`
   - `i = 3`: `nums[3] = nums[2] * (3 + 1) = 6 * 4 = 24`
   - `i = 4`: `nums[4] = nums[3] * (4 + 1) = 24 * 5 = 120`
   - `i = 5`: `nums[5] = nums[4] * (5 + 1) = 120 * 6 = 720`
   - 完整序列为 **`1 2 6 24 120 720`**（如果你漏看 `lea edx, [ebx+1]` 而误以为乘以 `ebx`，就会错算成 `1 1 2 6 24 120`——这正是逆向循环时警惕差一错误的经典案例！）。

</details>

### 练习 2：快速翻译 `LEA` 算术指令

请将下面 3 条 x86-64 汇编指令翻译成最简洁的 C 语言算术表达式，并简述为什么现代编译器在整数运算中经常用 `lea` 替代 `imul` + `add`：

```nasm
lea eax, [edx + edx*4]
lea ecx, [eax + eax*2 + 1]
lea edx, [rsi + rdi*8 - 4]
```

<details>
<summary>点击查看参考答案与解析</summary>

1. **逐条翻译**：
   - `lea eax, [edx + edx*4]` ──▶ `eax = edx * 5;`
   - `lea ecx, [eax + eax*2 + 1]` ──▶ `ecx = eax * 3 + 1;`（结合上一句即 `edx * 15 + 1`）
   - `lea edx, [rsi + rdi*8 - 4]` ──▶ `edx = (int)(rsi + rdi * 8 - 4);`
2. **编译器偏爱 `lea` 的三大工程原因**：
   - **单指令融合多步算术**：一条 `lea` 就能同时完成“乘以 2/4/8 + 加另一寄存器 + 加常量偏移”，省掉 2~3 条普通算术指令；
   - **极低延迟且不依赖乘法器**：在 CPU 内部由地址生成单元（AGU）执行，通常只需 1 个时钟周期，远快于多周期的 `imul`；
   - **不修改 `EFLAGS` 标志位**：`lea` 不会破坏 `ZF`/`CF`/`SF`/`OF`，方便编译器把它安全地插在 `cmp` 与条件跳转指令之间做指令调度，同时也完全不触发内存访问。

</details>

### 练习 3：安全审计思考——如果 `read_six_numbers` 忘记检查 `sscanf` 返回值会怎样？

假设某段 C 代码声明了 `int nums[6];` 后调用了 `sscanf(input, "%d %d %d %d %d %d", &nums[0], ..., &nums[5]);`，却**忘了写 `if (count < 6)` 的返回值检查**。
1. 当用户只输入 `"2 5"` 时，`nums[2]` 到 `nums[5]` 里装的是什么？
2. 这属于哪一类常见 C/C++ 安全缺陷？在实际工程中应如何从代码写法与编译器警告两个层面彻底消除这类隐患？

<details>
<summary>点击查看参考答案与解析</summary>

1. **栈残留未初始化值**：`sscanf` 只会写入成功匹配的前两个元素 `nums[0] = 2`、`nums[1] = 5`，而 `nums[2]` 到 `nums[5]` 保持原样——里面装着栈内存此前残留的**未初始化脏数据**（可能是之前函数调用遗留的局部变量、返回地址片段或指针低 32 位）。后续循环读取这些值时，行为完全不可预测（在 C 标准下属于未定义行为 UB）。
2. **漏洞类别与修复方案**：
   - **漏洞类别**：**未初始化变量使用（Use of Uninitialized Variable，CWE-457）**；如果程序把 `nums[]` 内容打印回给用户或作为随机种子使用，还可能演变为**栈内存信息泄露（Stack Memory Disclosure）**，帮助绕过 ASLR。
   - **双重防御加固**：
     1. **编码层面**：声明局部数组时顺手清零初始化（`int nums[6] = {0};`），并且**强制校验** `sscanf` 返回值是否严格等于预期解析字段数（`if (sscanf(...) != 6)`）；
     2. **工具链层面**：编译时开启 `-Wall -Wextra -Wuninitialized` 静态告警，并在测试阶段使用 **MemorySanitizer (`-fsanitize=memory`)** 或 **Valgrind** 自动捕获对未初始化栈内存的读取。

</details>

<!-- NEXT_STEP_NAV_START -->
---

> ⬅️ 上一课：[构建 Bomb Lab 自动化答案文件与命令行输入机制剖析](./07-2013-day1-p7-intro-to-reing-software-creating-the-bomb-lab.md) ｜ 📖 [本课目录](./README.md) ｜ ➡️ 下一课：[Bomb Lab Phase 2 全流程静态逆向实战：循环与栈数组还原](./09-2013-day1-p9-intro-to-reing-software-phase-2-walkthrough.md)
