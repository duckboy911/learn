# 第 37 课：无符号条件分支与有符号/无符号跳转指令辨析（Control Flow: IfExample2.c）

> 📍 **当前位置**：[首页](../../README.md) › [🧭 通关向导](../../LEARNING-PATH.md) › [阶段 2](../README.md) › [2.1 x86-64 汇编主课（OST2 Arch1001）](./README.md) › 第 37 / 69 课

> | 项目 | 内容 |
> | :--- | :--- |
> | **所属阶段** | [阶段 2：汇编入门（x86-64 主线 & ARM 选修）](../README.md) |
> | **所属课程** | [2.1 x86-64 汇编主课 — OST2 Architecture 1001](./README.md)（第 37 / 69 课） |
> | **原视频 / 课程直达** | [YouTube 第 37 课原视频](https://www.youtube.com/watch?v=4LXI0xmTuv4&list=PLUFkSN0XLZ-m9B0DhHjkXd8foIMuZO1Gd&index=37) ｜ [OST2 官网课程主页](https://ost2.fyi/Arch1001) |
> | **时长 / 章节范围** | `2:43`（Control Flow 控制流模块 — `IfExample2.c` 无符号比较精讲） |
> | **前置知识** | 第 33–36 课（`jmp`、`cmp`、`RFLAGS` 标志位、`IfExample.c` 有符号条件跳转）、第 3–8 课（x86-64 通用寄存器别名与栈帧）、第 27 课（Linux System V AMD64 与 Windows x64 调用约定） |
> | **资料溯源与严谨度** | 基于本集原视频元数据与对应核心逆向技术原理编写，原样本逐帧细节与偏移请对照原视频；本文依据 OST2 官方课程仓库 `IfExample2.c` 源码结构，在 Ubuntu Linux x86-64（GCC 13.3.0 `-O0 -fno-stack-protector -mno-red-zone -g`、GNU `objdump` 2.42、GDB 15.0.50）下完成实测反汇编与寄存器/标志位快照采集，并同步对照说明 Windows MSVC x64 (`/Od`) 下的典型生成差异。 |

---

## 本节学习目标

完成本课学习与本地实操复现后，你应当能够做到：

1. **彻底理解“硬件无符号概念，编译器赋予语义”的核心哲学**：解释为什么 `int a = -1` 与 `unsigned int a = -1` 在栈内存中写入的机器字节完全相同（`0xFFFFFFFF`），且生成的 `cmp` 比较指令也完全一致，但程序最终返回值却截然不同。
2. **熟练区分并默写出有符号与无符号两套条件跳转（`Jcc`）助记符**：精准对应 `Above/Below`（`ja/jae/jb/jbe`，无符号，查 `CF`/`ZF`）与 `Greater/Less`（`jg/jge/jl/jle`，有符号，查 `SF`/`OF`/`ZF`）各自判定的 `RFLAGS` 逻辑表达式。
3. **能够逐位手算 `cmp` 减法后的 `RFLAGS` 标志位并识破编译器操作数翻转技巧**：读懂 GCC 为何将 `if (a > b)` 的反向跳转写成 `cmp [rbp-0x8], eax` + `jae`（单标志位判定）而非 `cmp eax, [rbp-0x8]` + `jbe`，并避免在阅读 AT&T 语法时把比较顺序看反。
4. **建立从汇编反推变量类型与审计整数符号漏洞的逆向直觉**：能在反汇编代码或 GDB 调试中通过跳转指令反推 C 语言原始变量的 `signed`/`unsigned` 属性，并理解 Linux System V AMD64 与 Windows x64 下带参比较函数的汇编差异。

---

## 核心英文术语对照表

| 英文术语 | 中文含义 | 本课核心理解 |
| :--- | :--- | :--- |
| **Unsigned Integer (`unsigned int`)** | 无符号整数 | 所有 32 个二进制位均用于表示非负数值，范围 `0` 至 `4,294,967,295`（`0xFFFFFFFF`），不含符号位 |
| **Two's Complement** | 二进制补码 | 现代计算机表示有符号负数的标准编码；32 位下 `-1` 的补码为全 1（`0xFFFFFFFF`），与无符号最大值位模式完全重合 |
| **Sign-Agnostic Hardware** | 符号无关硬件 | x86-64 CPU 的 `add`/`sub`/`cmp` 电路本身不关心操作数“有没有符号”，只统一执行二进制运算并同时刷新全部状态标志位 |
| **Compare Instruction (`cmp`)** | 比较指令 | 对两个操作数执行减法 `op1 - op2`（Intel 语法），**丢弃运算结果**不写回寄存器或内存，仅更新 `RFLAGS` 标志位 |
| **Conditional Jump (`Jcc`)** | 条件跳转指令簇 | 根据 `RFLAGS` 中特定标志位组合决定是否修改 `RIP` 的跳转指令家族，分为有符号（`G`/`L`）与无符号（`A`/`B`）两套 |
| **Above / Below (`ja`/`jae`/`jb`/`jbe`)** | 无符号高于 / 低于 | 专用于**无符号整数**大小比较的条件跳转助记符，仅依据 `CF`（借位）和 `ZF`（零标志）做出分支决策 |
| **Greater / Less (`jg`/`jge`/`jl`/`jle`)** | 有符号大于 / 小于 | 专用于**有符号整数**大小比较的条件跳转助记符，依据 `SF`（符号标志）、`OF`（溢出标志）和 `ZF` 做出分支决策 |
| **Carry Flag (`CF`)** | 进位 / 借位标志 | `RFLAGS` 第 0 位（掩码 `0x01`）；在减法/`cmp` 中，若发生无符号借位（被减数 < 减数）则置 `1`，否则置 `0` |
| **Overflow Flag (`OF`)** | 有符号溢出标志 | `RFLAGS` 第 11 位（掩码 `0x800`）；当有符号补码运算结果超出目标位宽可表示范围时置 `1`，否则置 `0` |
| **Sign Flag (`SF`)** | 符号标志 | `RFLAGS` 第 7 位（掩码 `0x80`）；直接复制运算结果的最高有效位（32 位运算看 bit 31），为 `1` 表示补码视角下为负 |
| **Inverted Branch Logic** | 反向条件分支 | 编译器为让 `if` 语句块顺序向下执行（Fall-through），通常生成与 C 条件**相反**的跳转指令来“跳过”分支体 |
| **Signedness Bug** | 整数符号混淆漏洞 | 经典的二进制安全漏洞类型：程序用有符号比较校验长度/索引，却将负数隐式当作超大无符号数传给拷贝或分配函数 |

---

## 一、从 `IfExample.c` 到 `IfExample2.c`：只多一个 `unsigned`，返回值竟从 `3` 变成 `2`

在上一课（第 35–36 课）的 `IfExample.c` 中，我们看到程序定义了两个有符号整数 `int a = -1, b = 2;`。因为 `-1 < 2`，程序跳过前两个 `if`，命中第三个分支 `if (a < b)` 并返回 `3`。

而在本课的 `IfExample2.c` 中，Xeno Kovah 只做了一个极其微小的改动——在变量声明前加上了 **`unsigned`** 关键字：

```c
// IfExample2.c（OST2 Arch1001 Control Flow 经典示例）
int main(void) {
    unsigned int a = -1, b = 2;   // 仅比 IfExample.c 多了一个 unsigned 关键字！

    if (a == b) {                 // 分支 1：相等判断
        return 1;
    }
    if (a > b) {                  // 分支 2：大于判断（无符号语境下变为“高于 Above”）
        return 2;
    }
    if (a < b) {                  // 分支 3：小于判断（无符号语境下变为“低于 Below”）
        return 3;
    }

    return 0xdefea7ed;            // 兜底返回值（黑客黑话 "DEFEATED"，逻辑上不可达）
}
```

### 1. 为什么 `unsigned int a = -1;` 是合法的？它在内存里长什么样？

在 C 语言中，把有符号字面量 `-1` 赋值给 32 位 `unsigned int` 并不是语法错误，而是按照 C 标准执行**模 $2^{32}$ 转换（Wrap-around）**：

- `-1` 的 32 位二进制补码表示是全 `1`：
  $$\text{二进制：}\texttt{1111\_1111\_1111\_1111\_1111\_1111\_1111\_1111}_2 = \texttt{0xFFFFFFFF}$$
- 当以 **有符号 32 位整数（`int`）** 解读这 32 个比特时，最高位 bit 31 为负权重 $-2^{31}$，总值为 **$-1$**；
- 当以 **无符号 32 位整数（`unsigned int`）** 解读**完全相同的 32 个比特**时，最高位 bit 31 变成正权重 $+2^{31}$，总值暴涨为 **$2^{32} - 1 = 4{,}294{,}967{,}295$**！

因此，尽管内存中存储的字节流一模一样（小端序均为 `ff ff ff ff`），但逻辑上的大小关系瞬间倒转：

- **有符号视角（`IfExample.c`）**：`-1 < 2` → 命中 `if (a < b)` → 返回 **`3`**；
- **无符号视角（`IfExample2.c`）**：`4,294,967,295 > 2` → 命中 `if (a > b)` → 返回 **`2`**。

### 2. 本地编译运行验证

你可以在 Linux 终端中同时编译有符号版（`IfExample.c`）和无符号版（`IfExample2.c`），直接查看退出码 `$?` 验证这一现象：

```bash
# 编译无符号版 IfExample2.c（关闭优化、关闭栈保护、关闭红区，保留调试符号以方便逐行观察）
gcc -O0 -fno-stack-protector -mno-red-zone -g IfExample2.c -o if_unsigned

# 编译有符号对照版 IfExample.c（把 unsigned int 改回 int 即可）
gcc -O0 -fno-stack-protector -mno-red-zone -g IfExample.c -o if_signed

# 运行并打印进程退出码（即 main 返回值 EAX 的低 8 位）
./if_signed;   echo "IfExample.c (signed) exit code = $?"
./if_unsigned; echo "IfExample2.c (unsigned) exit code = $?"
```

实际运行输出：

```text
IfExample.c (signed) exit code = 3
IfExample2.c (unsigned) exit code = 2
```

### 3. 控制流图（CFG）直觉对比

在深入反汇编指令之前，先通过下面这张 Mermaid 流程图对比同一组比特位 `0xFFFFFFFF` 与 `0x00000002` 在两套程序中的实际执行路径差异：

```mermaid
flowchart TD
    S["入口: a = 0xFFFFFFFF / b = 0x00000002"] --> C1["比较 1: cmp a, b (判断 a == b)"]
    C1 -->|"ZF=1 相等"| R1["return 1"]
    C1 -->|"ZF=0 不等 (执行 jne)"| C2["比较 2: 判断 a > b"]
    C2 -->|"有符号版 IfExample.c: jle 检查 SF!=OF 成立 -> 跳过"| C3["比较 3: 判断 a < b"]
    C2 -->|"无符号版 IfExample2.c: jae 检查 CF=0 不成立 -> 顺序进入"| R2["return 2 (无符号版出口)"]
    C3 -->|"有符号版: jge 不成立 -> 顺序进入"| R3["return 3 (有符号版出口)"]
    C3 -->|"若未命中"| R4["return 0xdefea7ed (不可达兜底)"]
```

---

## 二、x86-64 完整反汇编逐行精讲（Intel vs AT&T 与编译器操作数翻转揭秘）

现在我们用 `objdump` 反汇编刚才生成的 `if_unsigned`（无符号版）并与 `if_signed`（有符号版）逐指令比对。

```bash
objdump -d -M intel --no-show-raw-insn if_unsigned | sed -n '/<main>:/,/^$/p'
```

### 1. `IfExample2.c` 完整 Intel 语法反汇编（GCC 13.3.0 `-O0` 实测）

```asm
0000000000001129 <main>:
    ; === 函数序言 (Function Prologue)：建立栈帧并为局部变量 a、b 分配 16 字节对齐空间 ===
    1129:   endbr64                              ; Intel CET 间接跳转着陆点标记（现代 Linux GCC 默认生成，无数据副作用）
    112d:   push   rbp                           ; 保存调用者帧指针 RBP（RSP -= 8）
    112e:   mov    rbp, rsp                      ; 建立本函数栈帧基准 RBP = RSP
    1131:   sub    rsp, 0x10                     ; 开辟 16 字节（0x10）栈空间，保持 16 字节栈对齐

    ; === 变量初始化：unsigned int a = -1, b = 2; ===
    ; 注意：与有符号版 IfExample.c 相比，这两条 mov 指令一字不差！
    1135:   mov    DWORD PTR [rbp-0x4], 0xffffffff ; a = 0xFFFFFFFF（4 字节写入栈槽 [rbp-0x4]）
    113c:   mov    DWORD PTR [rbp-0x8], 0x2        ; b = 0x00000002（4 字节写入栈槽 [rbp-0x8]）

    ; === 分支 1：if (a == b) { return 1; } ===
    1143:   mov    eax, DWORD PTR [rbp-0x4]      ; 读取 a (0xFFFFFFFF) 到 32 位 EAX（自动清零 RAX 高 32 位）
    1146:   cmp    eax, DWORD PTR [rbp-0x8]      ; 计算 a - b = 0xFFFFFFFF - 0x00000002 = 0xFFFFFFFD，刷新 RFLAGS
    1149:   jne    1152 <main+0x29>              ; 若不相等（ZF == 0），跳过 return 1，跳至 1152
    114b:   mov    eax, 0x1                      ; 若相等：设置返回值 EAX = 1
    1150:   jmp    1175 <main+0x4c>              ; 无条件跳转到函数尾声 leave

    ; === 分支 2：if (a > b) { return 2; } ===
    ; 【重点观察！】GCC 在这里交换了 cmp 操作数，把 !(a > b) 即 a <= b 等价变形为 b >= a！
    1152:   mov    eax, DWORD PTR [rbp-0x4]      ; 重新加载 a (0xFFFFFFFF) 到 EAX
    1155:   cmp    DWORD PTR [rbp-0x8], eax      ; 计算 b - a = 0x00000002 - 0xFFFFFFFF = 0x00000003（产生借位 CF=1！）
    1158:   jae    1161 <main+0x38>              ; 无符号 Above or Equal（CF == 0 时跳）：若 b >= a 则跳过 return 2
    115a:   mov    eax, 0x2                      ; 因 CF == 1（b < a 即 a > b 成立），顺序滑落到这里，设置 EAX = 2！
    115f:   jmp    1175 <main+0x4c>              ; 无条件跳转到函数尾声 leave

    ; === 分支 3：if (a < b) { return 3; } ===
    1161:   mov    eax, DWORD PTR [rbp-0x4]      ; 重新加载 a 到 EAX
    1164:   cmp    eax, DWORD PTR [rbp-0x8]      ; 计算 a - b，刷新 RFLAGS
    1167:   jae    1170 <main+0x47>              ; 无符号 Above or Equal（CF == 0 时跳）：若 a >= b 则跳过 return 3
    1169:   mov    eax, 0x3                      ; 若 a < b：设置返回值 EAX = 3
    116e:   jmp    1175 <main+0x4c>              ; 无条件跳转到函数尾声 leave

    ; === 兜底语句：return 0xdefea7ed; ===
    1170:   mov    eax, 0xdefea7ed               ; 仅当上述三个条件全假时执行（在数学上不可达）

    ; === 函数尾声 (Function Epilogue) ===
    1175:   leave                                ; 等价于 mov rsp, rbp; pop rbp（回收局部栈并恢复调用者 RBP）
    1176:   ret                                  ; 弹出返回地址给 RIP，携带 EAX = 0x2 返回调用者
```

### 2. 并列 diff：`IfExample.c`（有符号）vs `IfExample2.c`（无符号）到底差在哪？

把两份反汇编并排一放，真相立刻水落石出——整个函数 24 条指令里，**有 21 条指令完全一模一样**，唯一发生变化的只有 `1155`、`1158` 和 `1167` 这三条指令（对应 `1155–1158` 和 `1167` 两段“大于/小于”比较与条件跳转）！

| 地址偏移 | 对应 C 语句 | `IfExample.c`（有符号 `int`） | `IfExample2.c`（无符号 `unsigned int`） | 关键差异解析 |
| :--- | :--- | :--- | :--- | :--- |
| `1135` | `a = -1;` | `mov DWORD PTR [rbp-0x4], 0xffffffff` | `mov DWORD PTR [rbp-0x4], 0xffffffff` | **完全一致！** 硬件不区分有/无符号常量 |
| `1146–1149` | `if (a == b)` | `cmp eax, [rbp-0x8]` + **`jne 1152`** | `cmp eax, [rbp-0x8]` + **`jne 1152`** | **完全一致！** “相等/不等”只看全位相同与否（`ZF`），与符号无关 |
| `1155–1158` | `if (a > b)` | `cmp eax, [rbp-0x8]` + **`jle 1161`** | `cmp [rbp-0x8], eax` + **`jae 1161`** | 有符号用 **`jle`**（`a <= b` 跳过）；无符号 GCC 将 `a <= b` 翻转为 `b >= a` 用 **`jae`** |
| `1164–1167` | `if (a < b)` | `cmp eax, [rbp-0x8]` + **`jge 1170`** | `cmp eax, [rbp-0x8]` + **`jae 1170`** | 有符号用 **`jge`**（`a >= b` 跳过）；无符号用 **`jae`**（`a >= b` 跳过） |

### 3. 深度揭秘：为什么 GCC 13 把 `if (a > b)` 编译成 `cmp [rbp-0x8], eax` + `jae`，而 MSVC `/Od` 常见 `cmp eax, [rbp-0x8]` + `jbe`？

很多同学对照 OST2 原视频（Visual Studio / MSVC x64 `/Od` 编译环境）与自己在 Linux GCC 下的实验结果时，会惊讶地发现：

- **Windows MSVC `/Od` 常见形态**：保持 `a` 在左、`b` 在右，直接翻译“若 `a <= b`（无符号）则跳过 `return 2`”：
  ```asm
  mov    eax, DWORD PTR [rsp+...]    ; 读取 a
  cmp    eax, DWORD PTR [rsp+...]    ; 计算 a - b
  jbe    skip_return_2               ; Jump if Below or Equal（CF == 1 || ZF == 1）
  ```
- **Linux GCC 13 `-O0` 实测形态**：故意把操作数倒过来，把 `a <= b` 改写成数学上完全等价的 **`b >= a`**，再生成：
  ```asm
  mov    eax, DWORD PTR [rbp-0x4]    ; 读取 a
  cmp    DWORD PTR [rbp-0x8], eax    ; 计算 b - a
  jae    1161                        ; Jump if Above or Equal（仅检查 CF == 0！）
  ```

**GCC 为什么要多此一举翻转操作数？** 答案藏在硬件标志位检查成本中：
- `jbe`（Below or Equal）需要检查 **两个标志位**的逻辑或：`CF == 1 || ZF == 1`；
- `jae`（Above or Equal，也叫 `jnc`，Jump if Not Carry）只需要检查 **单个标志位**：`CF == 0`！

在编译器后端的指令选择模板中，通过交换 `cmp` 两个操作数的位置，GCC 把“双标志位跳转 `jbe`”化简成了更精简的“单标志位跳转 `jae`”。在逆向工程中，遇到 `cmp [mem], reg`（内存操作数在左、寄存器在右）一定要打起十二分精神，**千万不要凭惯性以为左边永远是寄存器！**

### 4. Intel 语法 vs AT&T 语法关键差异对照

同一份 `if_unsigned` 可执行文件，使用默认 `objdump -d`（AT&T 语法）反汇编 `1152–1167` 段如下：

```asm
; AT&T 语法（objdump 默认输出，无 -M intel）
1152:   mov    -0x4(%rbp), %eax      ; 源 -> 目的：把 [rbp-0x4] 读入 eax
1155:   cmp    %eax, -0x8(%rbp)      ; 【极易看反！】AT&T 的 cmp src, dst 计算的是 dst - src，即 [rbp-0x8] - eax（b - a）！
1158:   jae    1161 <main+0x38>      ; 若 b >= a（无符号）则跳走
1161:   mov    -0x4(%rbp), %eax
1164:   cmp    -0x8(%rbp), %eax      ; AT&T 的 cmp src, dst 计算的是 eax - [rbp-0x8]（a - b）！
1167:   jae    1170 <main+0x47>      ; 若 a >= b（无符号）则跳走
```

> [!WARNING]
> **逆向新手头号翻车陷阱：AT&T 语法下 `cmp` 的减法顺序是“右减左”！**
> 在 Intel 语法中，`cmp A, B` 永远计算 **`A - B`**，紧跟其后的 `ja` 意味着“如果 **`A > B`**（无符号）就跳”，完全符合从左到右的自然阅读直觉。
> 但在 AT&T 语法（GDB/objdump/macOS `otool` 的默认输出）中，`cmp B, A` 实际计算的是 **`A - B`**（第二个操作数减去第一个操作数），紧跟其后的 `ja` 意味着“如果 **`A > B`** 就跳”，与字面左右顺序正好相反！强烈建议在 GDB 中执行 `set disassembly-flavor intel`（或写入 `~/.gdbinit`），并始终给 `objdump` 加上 `-M intel` 参数。

---

## 三、硬件真相：CPU 没有“类型”概念，`RFLAGS` 标志位与 `Jcc` 全家桶逐位演算

### 1. x86-64 有符号 vs 无符号条件跳转指令（`Jcc`）速查矩阵

记住一条铁律即可永不混淆：**Above/Below（高/低）管无符号，看 `CF`；Greater/Less（大/小）管有符号，看 `SF` 和 `OF`；Equal/Zero（等/零）两者通用，看 `ZF`。**

| 逻辑关系 | 通用 / 有符号助记符 | 同义别名 | 触发跳转的标志位条件 | 无符号助记符 | 同义别名 | 触发跳转的标志位条件 |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- |
| `op1 == op2` | `je` | `jz` | `ZF == 1` | `je` | `jz` | `ZF == 1` |
| `op1 != op2` | `jne` | `jnz` | `ZF == 0` | `jne` | `jnz` | `ZF == 0` |
| `op1 > op2` | **`jg`** (Greater) | `jnle` | `ZF == 0 && SF == OF` | **`ja`** (Above) | `jnbe` | `CF == 0 && ZF == 0` |
| `op1 >= op2` | **`jge`** (Greater or Equal) | `jnl` | `SF == OF` | **`jae`** (Above or Equal) | `jnb`, `jnc` | `CF == 0` |
| `op1 < op2` | **`jl`** (Less) | `jnge` | `SF != OF` | **`jb`** (Below) | `jnae`, `jc` | `CF == 1` |
| `op1 <= op2` | **`jle`** (Less or Equal) | `jng` | `ZF == 1 \|\| SF != OF` | **`jbe`** (Below or Equal) | `jna` | `CF == 1 \|\| ZF == 1` |

> **如何直觉理解有符号条件 `SF != OF` 表示 `op1 < op2`？**
> - 若没有发生有符号溢出（`OF == 0`）：`op1 - op2 < 0` 等价于结果符号位为负（`SF == 1`），此时 `SF(1) != OF(0)` 成立！
> - 若发生了有符号溢出（`OF == 1`）：例如 32 位最小负数 `0x80000000 (-2147483648)` 减去 `+1`，真实数学结果应为负，但 32 位回绕成了正数 `0x7FFFFFFF`（`SF == 0`）。此时单看 `SF` 会误判，而 `SF(0) != OF(1)` 完美修正了溢出翻转，依然准确判定 `op1 < op2`！

### 2. 栈帧、寄存器与 `RFLAGS` 逐位演算图解

下面我们用对齐的 ASCII 内存与状态图，精确追踪 `IfExample2.c` 在 `main()` 中的栈布局以及**两次关键 `cmp` 执行前后**的寄存器与 `RFLAGS` 演变：

```text
=========================== 1. main() 局部栈帧布局 ===========================
高地址
  +-----------------------------------+  <-- 旧栈帧（调用者）
  | 返回地址 (Saved RIP, 8 bytes)     |  [rbp + 0x08]
  +-----------------------------------+
  | 旧帧指针 (Saved RBP, 8 bytes)     |  [rbp + 0x00]  <-- RBP = 0x7fffffffd350
  +-----------------------------------+
  | a = 0xFFFFFFFF (小端: ff ff ff ff)|  [rbp - 0x04]  (4 bytes, unsigned int a)
  +-----------------------------------+
  | b = 0x00000002 (小端: 02 00 00 00)|  [rbp - 0x08]  (4 bytes, unsigned int b)
  +-----------------------------------+
  | 栈对齐填充 / 未使用空间 (8 bytes) |  [rbp - 0x10 .. rbp - 0x09] <-- RSP = 0x7fffffffd340
  +-----------------------------------+
低地址（栈向低地址增长，sub rsp, 0x10 维持 16 字节对齐）

=================== 2. 两次 cmp 指令的精确二进制与标志位演算 ===================

【第一次 cmp @ 1146】 cmp eax, DWORD PTR [rbp-0x8]    (计算 a - b)
  操作数 1 (EAX)       : 0xFFFFFFFF  (无符号 4294967295 / 有符号 -1)
- 操作数 2 ([rbp-0x8]) : 0x00000002  (无符号 2          / 有符号 +2)
---------------------------------------------------------------------------
= 临时结果 (丢弃)       : 0xFFFFFFFD  (低字节 0xFD = 1111_1101b，含 7 个 1)
  * CF = 0 (无符号 4294967295 >= 2，无借位)
  * PF = 0 (低字节 0xFD 有 7 个 1，奇数个 -> 奇偶标志清零)
  * AF = 0 (低半字节 0xF - 0x2 = 0xD，无半字节借位)
  * ZF = 0 (结果非零)
  * SF = 1 (bit 31 为 1)
  * OF = 0 (有符号 (-1) - (+2) = -3，未超出 [-2^31, 2^31-1])
  --> RFLAGS = 0x00000282  [ SF IF ]  (IF=0x200 中断允许位常为 1，SF=0x80)
  --> 紧随 jne 1152：检查 ZF == 0 -> 成立！跳至 1152！
  (对照：若这是有符号版 IfExample.c 的 jle 1161，检查 ZF==1 || SF!=OF -> 1!=0 成立，跳走！)

【第二次 cmp @ 1155】 cmp DWORD PTR [rbp-0x8], eax    (计算 b - a，GCC 翻转操作数！)
  操作数 1 ([rbp-0x8]) : 0x00000002  (无符号 2          / 有符号 +2)
- 操作数 2 (EAX)       : 0xFFFFFFFF  (无符号 4294967295 / 有符号 -1)
---------------------------------------------------------------------------
= 临时结果 (丢弃)       : 0x00000003  (低字节 0x03 = 0000_0011b，含 2 个 1)
  * CF = 1 (无符号 2 < 4294967295，向第 32 位借位！借位标志置 1)
  * PF = 1 (低字节 0x03 有 2 个 1，偶数个 -> 奇偶标志置 1)
  * AF = 1 (低半字节 0x2 - 0xF 发生半字节借位 -> 辅助进位标志置 1)
  * ZF = 0 (结果 0x00000003 非零)
  * SF = 0 (bit 31 为 0)
  * OF = 0 (有符号 (+2) - (-1) = +3，未溢出)
  --> RFLAGS = 0x00000217  [ CF PF AF IF ] (0x200 + 0x10 + 0x04 + 0x02(保留位1) + 0x01 = 0x217)
  --> 紧随 jae 1161：检查 CF == 0 -> 不成立！(当前 CF == 1)
  --> 不跳转！顺序执行 115a: mov eax, 0x2 -> 115f: jmp 1175 -> 返回 2！
```

请注意 `RFLAGS` 的十六进制值 `0x217` 的精确比特组成，连保留位都丝毫不差：
- Bit 0 (`0x001`) = `CF = 1`
- Bit 1 (`0x002`) = 硬件固定保留位，恒为 `1`
- Bit 2 (`0x004`) = `PF = 1`
- Bit 4 (`0x010`) = `AF = 1`
- Bit 9 (`0x200`) = `IF = 1`（用户态程序运行时中断允许标志恒为 `1`）
- 求和：`0x200 + 0x010 + 0x004 + 0x002 + 0x001 = 0x217`！

> [!TIP]
> **逆向视角衔接 1：在 IDA Pro / Ghidra 中一秒还原失落的变量类型**
> 编译成 Stripped（去符号）二进制文件后，C 源码里的 `int`、`unsigned int`、`size_t`、`uint32_t` 类型声明全部灰飞烟灭，反汇编窗口里只剩下光秃秃的 `DWORD PTR [rbp-0x4]`。
> 此时，**条件跳转指令就是反编译器（Hex-Rays / Ghidra Decompiler）与逆向工程师重建符号类型的头号路标**：
> - 看到 `cmp` 后紧跟 `ja` / `jae` / `jb` / `jbe`（或无分支指令 `seta` / `setb` / `cmova` / `cmovb`），几乎可以 100% 确定参与比较的操作数在源码中是**无符号类型**（如数组下标、缓冲区长度 `size_t`、无符号哈希/魔数或指针地址比较）；
> - 看到 `jg` / `jge` / `jl` / `jle`，则直接表明操作数在源码中被视作**有符号整数**（如错误码 `ret < 0`、坐标差值、带符号计数器）。
> - 在 IDA/Ghidra 中手工修正反编译伪代码类型时（例如按 `Y` 键把 `int v1` 改成 `unsigned int v1`），首先检查的依据正是它参与的跳转指令族！

---

## 四、GDB 动态实测与跨优化/跨 ABI（Linux System V vs Windows x64）对照

纸上得来终觉浅，下面我们用 GDB 亲自单步停在每一次 `cmp` 前后，亲眼见证 `eflags` 从 `0x282` 跳变成 `0x217`！

### 1. GDB 实时单步验证命令与真实输出

```bash
gdb -q ./if_unsigned
```

在 GDB 交互界面依次输入以下命令（也可以用 `-batch` 批处理复现）：

```gdb
set disassembly-flavor intel
b *main+0x2c        # 断点 1：停在 1155 (cmp DWORD PTR [rbp-0x8], eax) 之前
b *main+0x2f        # 断点 2：停在 1158 (jae 1161) 之前，即第二次 cmp 刚执行完
b *main+0x36        # 断点 3：停在 115f (jmp 1175)，确认 EAX 已写入 2
run
x/3i $rip
x/2wx $rbp-8        # 查看栈上的两个 4 字节变量 b ([rbp-8]) 和 a ([rbp-4])
info reg eax eflags
continue
x/2i $rip
info reg eax eflags
continue
x/2i $rip
info reg eax eflags
```

实测真实 GDB 输出（已精简无关启动提示）：

```text
Breakpoint 1, 0x0000555555555155 in main () at IfExample2.c:6
6           if (a > b) {
=> 0x555555555155 <main+44>:    cmp    DWORD PTR [rbp-0x8],eax
   0x555555555158 <main+47>:    jae    0x555555555161 <main+56>
   0x55555555515a <main+49>:    mov    eax,0x2
0x7fffffffd348: 0x00000002      0xffffffff
eax            0xffffffff          -1
eflags         0x282               [ SF IF ]       <-- 上一次 cmp (a - b) 留下的标志位！

Breakpoint 2, 0x0000555555555158 in main () at IfExample2.c:6
6           if (a > b) {
=> 0x555555555158 <main+47>:    jae    0x555555555161 <main+56>
   0x55555555515a <main+49>:    mov    eax,0x2
eax            0xffffffff          -1
eflags         0x217               [ CF PF AF IF ] <-- 本次 cmp (b - a) 置位 CF=1，导致 jae 不跳转！

Breakpoint 3, 0x000055555555515f in main () at IfExample2.c:7
7               return 2;
=> 0x55555555515f <main+54>:    jmp    0x555555555175 <main+76>
   0x555555555161 <main+56>:    mov    eax,DWORD PTR [rbp-0x4]
eax            0x2                 2               <-- 成功进入 return 2 分支！
eflags         0x217               [ CF PF AF IF ]
```

你还可以留意到一个有趣的小细节：`x/2wx $rbp-8` 显示 `0x7fffffffd348: 0x00000002 0xffffffff`（低地址是 `b`，高地址是 `a`），且 GDB 打印 `eax` 时默认同时给出十六进制 `0xffffffff` 和**按有符号解释的十进制 `-1`**——再次提醒我们：调试器并不知道寄存器里的比特有没有符号，永远以十六进制位模式和紧随其后的 `Jcc` 指令为准！

### 2. 开启 `-O2` 优化后会发生什么？以及跨 ABI 函数传参对照

如果用 `gcc -O2 -fno-stack-protector IfExample2.c -o if_unsigned_o2` 编译，由于 `a` 和 `b` 都是编译期已知常量，GCC 会直接执行**常量折叠（Constant Folding）**与死代码消除，把整个 `main` 压缩成区区两行：

```asm
0000000000001040 <main>:
    1040:   endbr64
    1044:   mov    eax, 0x2    ; 编译器已在编译期算出 (unsigned)-1 > 2 恒为真，所有 cmp/jcc 全部消失！
    1049:   ret
```

为了让编译器保留真实的运行时比较逻辑，同时对比 **Linux System V AMD64** 与 **Windows x64** 两种调用约定在传入无符号参数时的汇编形态，我们编写一个等价的带参函数实验 `IfCompareFunc.c`：

```c
// IfCompareFunc.c：通过函数参数传入 a、b，防止编译器把比较折叠掉
int compare_unsigned(unsigned int a, unsigned int b) {
    if (a == b) return 1;
    if (a > b)  return 2;
    if (a < b)  return 3;
    return 0xdefea7ed;
}

int main(void) {
    return compare_unsigned((unsigned int)-1, 2);
}
```

#### (1) Linux System V AMD64 实测反汇编（GCC 13 `-O0` 与 `-O2`）

```asm
; === Linux System V AMD64：GCC -O0 实测 ===
; 约定：前 6 个整数参数依次经 RDI(EDI), RSI(ESI), RDX, RCX, R8, R9 传递，无 Shadow Space
0000000000001129 <compare_unsigned>:
    1129:   endbr64
    112d:   push   rbp
    112e:   mov    rbp, rsp
    1131:   sub    rsp, 0x8                     ; 仅为 2 个 4 字节局部溢出槽预留空间
    1135:   mov    DWORD PTR [rbp-0x4], edi     ; 第 1 参数 a 来自 EDI（System V 约定）
    1138:   mov    DWORD PTR [rbp-0x8], esi     ; 第 2 参数 b 来自 ESI（System V 约定）
    113b:   mov    eax, DWORD PTR [rbp-0x4]
    113e:   cmp    eax, DWORD PTR [rbp-0x8]
    1141:   jne    114a <compare_unsigned+0x21>
    1143:   mov    eax, 0x1
    1148:   jmp    116d <compare_unsigned+0x44>
    114a:   mov    eax, DWORD PTR [rbp-0x4]
    114d:   cmp    DWORD PTR [rbp-0x8], eax     ; 计算 b - a
    1150:   jae    1159 <compare_unsigned+0x30> ; 无符号 b >= a 则跳过 return 2
    1152:   mov    eax, 0x2
    1157:   jmp    116d <compare_unsigned+0x44>
    1159:   mov    eax, DWORD PTR [rbp-0x4]
    115c:   cmp    eax, DWORD PTR [rbp-0x8]
    115f:   jae    1168 <compare_unsigned+0x3f> ; 无符号 a >= b 则跳过 return 3
    1161:   mov    eax, 0x3
    1166:   jmp    116d <compare_unsigned+0x44>
    1168:   mov    eax, 0xdefea7ed
    116d:   leave
    116e:   ret

; === Linux System V AMD64：GCC -O2 实测（惊艳的无分支优化！）===
0000000000001140 <compare_unsigned>:
    1140:   endbr64
    1144:   mov    eax, 0x1                     ; 先假设返回 1
    1149:   cmp    edi, esi                     ; 直接在寄存器中比较 a (EDI) 与 b (ESI)
    114b:   je     1157 <compare_unsigned+0x17> ; 相等直接返回 1
    114d:   xor    eax, eax                     ; 清零 EAX（EAX = 0）
    114f:   cmp    esi, edi                     ; 计算 b - a（无符号：若 b >= a 则 CF=0；若 b < a 即 a > b 则 CF=1）
    1151:   setae  al                           ; 【无分支指令！】若 b >= a（即 a < b，因已排除相等）令 AL = 1，否则 AL = 0
    1154:   add    eax, 0x2                     ; 巧妙算出返回值：a > b -> 0+2=2；a < b -> 1+2=3！（完全消除 return 0xdefea7ed 死分支）
    1157:   ret
```

#### (2) Windows x64（MSVC `/Od`）调用约定等价对照

若将同一个 `compare_unsigned` 在 OST2 原课使用的 Visual Studio（Windows x64 ABI）下未优化编译，关键形态差异如下表和示例所示：

| 对比维度 | Linux System V AMD64 (GCC/Clang) | Windows x64 (MSVC / Visual Studio) |
| :--- | :--- | :--- |
| **前 2 个参数寄存器** | 第 1 参数 `EDI` (`RDI`)，第 2 参数 `ESI` (`RSI`) | 第 1 参数 **`ECX` (`RCX`)**，第 2 参数 **`EDX` (`RDX`)** |
| **调用者 Shadow Space** | **无**（不需要预留 32 字节） | **必须预留 32 字节 (`0x20`)** 供被调函数把 `RCX/RDX/R8/R9` 备份回 `[rsp+0x08]`、`[rsp+0x10]` 等 Home Space |
| **未优化 `if (a > b)` 常见形态** | GCC 13 偏好翻转操作数：`cmp [rbp-0x8], eax` + `jae` | MSVC `/Od` 通常保持左 `a` 右 `b`：`cmp eax, [rsp+0x10]` + **`jbe`** |

Windows x64（MSVC `/Od`）等价示意汇编（教学说明，未在当前 Linux 宿主机编译）：

```asm
; Windows x64 调用者（main）调用 compare_unsigned(-1, 2)：
sub    rsp, 0x28                 ; 32 字节 Shadow Space + 8 字节对齐
mov    edx, 0x2                  ; 第 2 参数 b = 2 放入 EDX
mov    ecx, 0xffffffff           ; 第 1 参数 a = -1 (0xFFFFFFFF) 放入 ECX
call   compare_unsigned
add    rsp, 0x28

; Windows x64 被调函数（compare_unsigned，利用调用者提供的 Shadow Space 备份参数）：
mov    DWORD PTR [rsp+0x10], edx ; 把 b 存入调用者预留的 Home Space (+0x10)
mov    DWORD PTR [rsp+0x08], ecx ; 把 a 存入调用者预留的 Home Space (+0x08)
mov    eax, DWORD PTR [rsp+0x08] ; 读取 a
cmp    eax, DWORD PTR [rsp+0x10] ; 计算 a - b
jbe    label_check_less          ; 无符号 Below or Equal（CF=1 || ZF=1）：若 a <= b 跳过 return 2
mov    eax, 0x2
ret
```

> [!TIP]
> **逆向与漏洞挖掘视角衔接 2：从 `jge` 到 `jae`，一字之差就是高危漏洞（Signedness Bug）！**
> 理解无符号跳转不只是为了通过课程测验，它更是二进制漏洞审计中最常见的突破口之一：
> 1. **有符号校验绕过（经典漏洞模式）**：
>    ```c
>    void copy_packet(int len, const char *src) {
>        char buf[64];
>        if (len > 64) return;     // 汇编生成 cmp edi, 0x40; jg fail（有符号比较！）
>        memcpy(buf, src, len);    // memcpy 第 3 参数是无符号 size_t！
>    }
>    ```
>    若攻击者传入 `len = -1`（`0xFFFFFFFF`），有符号跳转 `jg` 认为 `-1 <= 64` 放行通过；随后 `memcpy` 将 `-1` 符号扩展为 `size_t` 的 `0xFFFFFFFFFFFFFFFF`，瞬间引发毁灭性栈溢出！
> 2. **无符号单步双边界检查（经典编译器优化惯用法）**：
>    在逆向真实程序（尤其是解析器、内核驱动与下一课要讲的 `switch` 跳转表）时，你经常会看到明明源码写了 `if (x >= 10 && x <= 20)`，汇编却只做了一次减法和一次**无符号 `ja`**：
>    ```asm
>    sub    eax, 0xa        ; 计算 x - 10
>    cmp    eax, 0xa        ; 与区间宽度 (20 - 10 = 10) 比较
>    ja     out_of_range    ; 【无符号高于！】若 x < 10，减法回绕成超大无符号数（如 0xFFFFFFFF > 10）自动被 ja 拦截！
>    ```
>    一条 `cmp` + `ja` 同时挡住了下界 `< 10` 和上界 `> 20`！以后在反汇编中看到“先减常数、再用 `ja`/`jbe` 比较”，立刻就能秒懂这是双边界范围校验！

### 3. 开发与逆向中的隐式类型转换陷阱

除了显式声明两个 `unsigned int` 之外，真实 C/C++ 代码中还有一种更加隐蔽的情况：**有符号变量与无符号变量混在一起比较**。这类代码在源码层面往往极具迷惑性，但在反汇编里却会毫不留情地暴露出 `ja`/`jb` 系列指令。

> [!WARNING]
> **C 语言隐式算术转换暗坑：`int` 与 `unsigned int` 混比会悄悄变成无符号跳转！**
> 哪怕你只把其中一个变量写成了无符号（例如 `int a = -1; unsigned int b = 2; if (a > b)`），C 语言标准中的**寻常算术转换（Usual Arithmetic Conversions）**规则会强制将有符号的 `int a` 隐式提升为 `unsigned int`（`-1` 变成 `0xFFFFFFFF`），编译器最终依然会生成无符号的 `ja`/`jae`/`jbe` 指令！
> 同样，当你把 `int i = -1;` 与 `sizeof(buf)` 或 `strlen(s)`（返回值类型为 `size_t`，即 64 位无符号整数）直接比较 `if (i < sizeof(buf))` 时，`-1` 会被提升为 `0xFFFFFFFFFFFFFFFF`，导致 `i < sizeof(buf)` 竟判定为**假**！编译时强烈建议开启 `-Wall -Wextra -Wsign-compare` 捕获这类隐蔽 bug。

---

## 课后动手小练习

### 练习 1：手工演算 `cmp` 标志位与跳转流向

假设 `EAX = 0x80000000`，`EBX = 0x7FFFFFFF`，CPU 依次执行下列两条指令（Intel 语法）：

```asm
cmp    eax, ebx
???    target_label
```

请先不查资料，手工计算 `cmp eax, ebx` 后的 4 个核心标志位 **`CF`、`ZF`、`SF`、`OF`** 分别为 `0` 还是 `1`；然后分别判断当 `???` 为以下 4 条指令时，是否会跳转到 `target_label`：
1. `ja target_label`
2. `jb target_label`
3. `jg target_label`
4. `jl target_label`

<details>
<summary>点击查看参考答案与解析</summary>

1. **逐位计算减法结果**：
   $$\texttt{0x80000000} - \texttt{0x7FFFFFFF} = \texttt{0x00000001}$$
   - 无符号视角：`0x80000000 (2,147,483,648) - 0x7FFFFFFF (2,147,483,647) = +1`，**没有发生借位** → **`CF = 0`**；
   - 结果 `0x00000001 != 0` → **`ZF = 0`**；
   - 结果最高位 bit 31 为 `0` → **`SF = 0`**；
   - 有符号视角：`0x80000000` 是 `-2,147,483,648`，`0x7FFFFFFF` 是 `+2,147,483,647`。数学真值 `(-2,147,483,648) - (+2,147,483,647) = -4,294,967,295`，远超 32 位有符号下限 `-2,147,483,648`（负减正却得到了正结果 `0x00000001`），**发生了有符号溢出** → **`OF = 1`**！

2. **4 条条件跳转指令判定结果**：
   - `ja`（无符号 `>`，条件 `CF==0 && ZF==0`）：`0==0 && 0==0` 为**真 → 跳转**！（无符号 `2147483648 > 2147483647`）
   - `jb`（无符号 `<`，条件 `CF==1`）：`0==1` 为**假 → 不跳转**！
   - `jg`（有符号 `>`，条件 `ZF==0 && SF==OF`）：`SF(0) == OF(1)` 为**假 → 不跳转**！
   - `jl`（有符号 `<`，条件 `SF!=OF`）：`SF(0) != OF(1)` 为**真 → 跳转**！（有符号 `-2147483648 < +2147483647`）

这道题堪称测试是否真正吃透 `OF`（溢出标志）意义的试金石：如果只看结果符号位 `SF=0`，你会误以为 `-2147483648 > +2147483647`；正是 `SF != OF` 拯救了有符号比较的正确性！

</details>

---

### 练习 2：逆向读图还原 C 函数原型与逻辑

下面是从某 Linux x86-64 可执行文件中反汇编出的一段完整函数（Intel 语法，System V AMD64 调用约定）。请还原出等价的 C 语言函数源码（包括精确的**参数类型**与**返回值逻辑**）：

```asm
0000000000001160 <mystery_check>:
    endbr64
    sub    edi, 0x30
    cmp    edi, 0x9
    jbe    1170 <mystery_check+0x10>
    xor    eax, eax
    ret
1170:
    mov    eax, 0x1
    ret
```

<details>
<summary>点击查看参考答案与解析</summary>

这是一个经典的 **ASCII 数字字符判定函数（类似 `isdigit`）**！

1. **逐步还原**：
   - 参数经 `EDI` 传入（32 位整数 `int c` 或 `unsigned int c`）；
   - `sub edi, 0x30`：计算 `c - '0'`（字符 `'0'` 的 ASCII 码正是 `0x30` = `48`）；
   - `cmp edi, 0x9` 后紧跟 **`jbe`**（**无符号**低于或等于，即 `<= 9`）：
     - 若 `c` 在 `'0'` (`0x30`) 到 `'9'` (`0x39`) 之间，`c - 0x30` 落在 `[0, 9]`，满足无符号 `<= 9` → 跳至 `1170` 返回 `1`；
     - 若 `c < 0x30`（例如 `0x20` 空格），`0x20 - 0x30 = 0xFFFFFFF0`，按无符号解读远大于 `9` → `jbe` 不跳 → `xor eax, eax` 返回 `0`；
     - 若 `c > 0x39`（例如 `'A'` = `0x41`），`0x41 - 0x30 = 0x11 > 9` → `jbe` 不跳 → 返回 `0`。

2. **等价 C 语言源码**：
```c
int mystery_check(int c) {
    // 编译器会把 (c >= '0' && c <= '9') 自动优化为单次无符号比较 (unsigned)(c - '0') <= 9
    if (c >= '0' && c <= '9') {
        return 1;
    }
    return 0;
}
```
由此可见，看到“先 `sub` 一个偏移常量，再 `cmp` 区间宽度并接无符号 `jbe`/`ja`”，就是编译器把双边范围检查折叠成单分支的标志性手法！

</details>

---

### 练习 3：动手实验——在 GDB 中篡改 `RFLAGS` 强制改变程序控制流

利用本课编译的 `./if_unsigned`（`IfExample2.c`），**在不修改源码也不重新编译的前提下**，通过 GDB 在 `1158` 行（`jae 1161`）处下断点并手动修改 `$eflags` 寄存器，迫使程序：
1. 跳过 `return 2`，进入 `if (a < b)` 所在的比较块；
2. 继续执行至 `1167: jae 1170`，观察此时的 `eflags` 并判断为何（以及是否需要再次修改标志位）能够一路落入原本“数学上永远不可达”的 `return 0xdefea7ed;`！

请写出关键的 GDB 命令并解释你修改了 `eflags` 中的哪一个比特位。

<details>
<summary>点击查看参考答案与解析</summary>

核心原理：`1158` 行的 `jae 1161` 和 `1167` 行的 `jae 1170` 都只检查 **`CF == 0`** 就会触发跳转！因此只需在 `1158` 处把 `$eflags` 的 bit 0（`CF`，掩码 `0x1`）强行清零一次（`$eflags & ~1`），使第一次 `jae` 命中跳过 `return 2`；随后到达 `1167` 时，前一条 `cmp eax, [rbp-0x8]` 计算 `0xFFFFFFFF - 2` 无借位，`CF` 本就为 `0`，**无需第二次修改标志位**即可让第二次 `jae` 自动命中，直接落入 `1170: mov eax, 0xdefea7ed`！

完整可复现 GDB 操作流程：

```bash
gdb -q ./if_unsigned
```

```gdb
set disassembly-flavor intel
b *main+0x2f          # 停在 1158: jae 1161 处
b *main+0x3e          # 停在 1167: jae 1170 处
b *main+0x4c          # 停在 1175: leave 处检查最终 EAX
run

# 此时 eflags = 0x217 (CF=1)，按正常逻辑 jae 不会跳
# 强制清除 CF 位（bit 0），迫使 jae 1161 跳转，跳过 return 2！
set $eflags = $eflags & ~1
info reg eflags       # 确认 CF 已消失（变为 0x216 [ PF AF IF ]）
continue

# 现在停在了 1167: jae 1170（刚刚执行的 cmp eax, [rbp-0x8] 计算 0xFFFFFFFF - 2，CF 本来就是 0！）
# 因此直接 continue 就会再次触发 jae 1170，跳进不可达的 0xdefea7ed！
info reg eflags       # 确认此时 eflags = 0x282 [ SF IF ]，CF 已经是 0
continue

# 停在 1175: leave，检查返回值寄存器 EAX
p/x $eax              # 输出：$1 = 0xdefea7ed ！成功抵达“不可达”代码！
```

**逆向实战意义**：这种在调试器中“单步停在 `Jcc` 前翻转 `CF`/`ZF` 标志位”（在 x64dbg/OllyDbg/GDB 中俗称“改标志位爆破/绕过检测”）正是动态分析软件授权校验、绕过反调试检测（如 `IsDebuggerPresent` / `ptrace` 返回值分支）最常用的免 Patch 临时调试技巧！

</details>

<!-- NEXT_STEP_NAV_START -->
---

> ⬅️ 上一课：[`IfExample.c` 逐行精讲——条件反转、CFG 控制流图与分支劫持实战](./36-control-flow-ifexample-c-explanation-architecture-1001-x86.md) ｜ 📖 [本课目录](./README.md) ｜ ➡️ 下一课：[Switch 多路分支、命令行传参与编译器跳转表机制](./38-control-flow-switchexample-c-architecture-1001-x86-64-asse.md)
