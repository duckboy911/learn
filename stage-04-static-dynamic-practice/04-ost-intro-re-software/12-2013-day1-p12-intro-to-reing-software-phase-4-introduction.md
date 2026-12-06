# Bomb Lab 第四关前导：递归函数、嵌套栈帧与逆向拆解策略（2013 Day1 P12: Intro to REing Software - Phase 4 Introduction）

> 📍 **当前位置**：[首页](../../README.md) › [🧭 通关向导](../../LEARNING-PATH.md) › [阶段 4](../README.md) › [4.4 经典软件逆向方法论（OST 2013）](./README.md) › 第 12 / 24 课

> | 项目 | 内容 |
> | :--- | :--- |
> | **所属阶段** | [阶段 4：系统化静态/动态分析 + Windows PE/x64dbg 过渡 + 刷题通关](../README.md) |
> | **所属课程** | [4.4 OST — Intro Reverse Engineering Software](./README.md)（第 12 / 24 课） |
> | **原视频 / 课程直达** | [YouTube 原视频（8:57）](https://www.youtube.com/watch?v=k90bw7DPtIY&list=PLUFkSN0XLZ-nXcDG89jS9iqKBnNHmz7Qw&index=12) ｜ [OST 课程播放列表](http://bit.ly/1bkY6T4) |
> | **时长 / 范围** | 8:57（Day 1 Part 12：Phase 4 Introduction） |
> | **前置知识** | 函数栈帧与调用约定（`cdecl` / System V AMD64）、调用者保存与被调用者保存寄存器、本课程第 11 课《Phase 3 Walkthrough》 |
> | **资料溯源与严谨度标注** | 基于本集原视频元数据与对应核心逆向技术原理编写，原样本逐帧细节与偏移请对照原视频；文中实操代码为本地自编译的等价教学递归示例 `phase4_intro_lab.c` 与 `tco_demo.c`，其 32 位 x86 / 64 位 x86-64 反汇编与 GDB 调用栈输出均在 Ubuntu 24.04（GCC 13.3）实测验证 |

---

> [!NOTE]
> **经典 32 位与现代 64 位对照提示**：原课基于 2013 年的 **32 位 x86**（`EAX`/`ESP`/`EBP`、`cdecl`/`stdcall`）与 IDA Pro 演示递归函数的静态识别方法。本教材在忠实还原 32 位栈帧嵌套与寄存器保护机制的同时，补充现代 **64 位 x86-64（System V AMD64 / 紧缩包裹优化 / 尾递归优化）** 与 **Ghidra / GDB** 视角，助你在进入下一课《Phase 4 Walkthrough》前先独立攻克第四关。

## 本节学习目标

学完本课后，你将能够：

1. 准确说出 Bomb Lab **Phase 4** 在程序结构上与前三个关卡的本质区别——从单层循环与多路跳转跨越到**递归辅助函数（`func4`）与多层嵌套调用栈帧**。
2. 在反汇编视图或控制流图（CFG）中一眼识破递归函数的**三大底层指纹**：函数调用图自环（Self-Call）、无调用的基准出口（Base Case Early Return）以及跨递归调用的被调用者保存寄存器保护（`EBX`/`ESI` 或 `RBX`/`RBP`）。
3. 掌握**“四步反恐慌递归逆向法”**：不靠人脑死记十层栈帧，而是快速提炼外层输入契约、基准条件与数学递推式，并借助简短 Python 脚本或 GDB 条件断点交叉验证。
4. 认识 Bomb Lab Phase 4 的两大经典递归原型（类斐波那契线性递推型与二分搜索路径编码型），同时识破 `-O2` **尾递归优化（Tail Call Optimization）**将递归“伪装”成循环的编译现象。

## 核心英文术语对照表

| 英文术语 | 中文含义 | 本课核心理解 |
| :--- | :--- | :--- |
| **Recursion** | 递归 | 函数在执行过程中直接或间接调用自身的编程范式，是 Bomb Lab Phase 4 的核心机制 |
| **Base Case** | 基准情形 / 终止条件 | 递归不再继续自我调用、直接返回确定结果的出口分支；缺少它会导致无限递归与栈溢出 |
| **Recursive Step** | 递推步骤 | 将当前问题拆解为更小规模的子问题并再次调用自身，最后合并返回值的核心逻辑 |
| **Call Stack / Stack Frame** | 调用栈 / 栈帧 | 每次函数调用在栈内存中分配的独立工作区；递归执行时会在栈上同时存在多个同名函数的独立栈帧 |
| **Callee-Saved Register** | 被调用者保存寄存器 | 如 32 位 `EBX`/`ESI`/`EDI` 或 64 位 `RBX`/`RBP`/`R12-R15`；子函数使用前必须压栈保存、返回前恢复，常用来跨递归调用暂存中间结果 |
| **Caller-Saved Register** | 调用者保存（易失）寄存器 | 如 `EAX`/`ECX`/`EDX`（64 位含 `RAX`/`RDI`/`RSI` 等）；函数调用后内容随时可能被覆写，不能直接跨越 `call` 保存状态 |
| **Function Call Graph** | 函数调用图 | IDA Pro / Ghidra 中展示函数间 `call` 关系的有向图；直接递归函数表现为指向自身节点的闭环边 |
| **Recurrence Relation** | 递推关系式 | 用数学公式表达 $f(n)$ 与更小规模 $f(n-1)$、$f(n-2)$ 等之间关系的抽象模型，是破解递归逆向题的终极武器 |
| **Stack Unwinding** | 栈帧展开 / 逐层回溯 | 当最深层调用命中 Base Case 执行 `ret` 后，调用栈自顶向下依次弹出各层栈帧并合并计算结果的过程 |
| **Shrink-Wrapping** | 紧缩包裹优化 | 现代编译器的一种优化：先检查快速退出条件（如 Base Case），只有真正进入复杂/递归路径时才压栈保存寄存器 |
| **Tail Call Optimization (TCO)** | 尾调用 / 尾递归优化 | 当递归调用是函数最后一步动作且无需后续运算时，编译器用 `jmp` 覆盖当前栈帧将其改写为循环的优化 |
| **Stack Overflow** | 栈溢出 | 递归层数过深或缺失终止条件导致栈指针持续向低地址增长并触碰栈空间底部的致命崩溃（安全上的典型 DoS 缺陷） |

## 一、为什么 Phase 4 是逆向思维的分水岭？

回顾 OST 课程前三个 Bomb Lab 关卡，你会发现它们的控制流虽然越来越丰富，却始终停留在**“平面空间”**里：

- **Phase 1**：线性字符串比对（调用 `strings_not_equal` 后一次性判定）。
- **Phase 2**：`for` 循环遍历 6 元整数数组（基本块内向后跳转形成环路，始终停留在同一个栈帧里）。
- **Phase 3**：`switch-case` 跳转表分发（单层多路分支，选定一条路走完汇合即可）。

而从 **Phase 4** 开始，程序引入了**纵向维度的复杂度——递归辅助函数（通常命名为 `func4`）**。`phase_4` 主体本身往往极其简短：读入 1 个或 2 个整数，做简单范围校验，然后调用 `func4`，最后检查 `func4` 的返回值是否等于某个目标常量（例如 `0x15` 即 21，或 `0x37` 即 55）。真正的“谜题心脏”藏在 `func4` 内部。

初学者第一次分析递归汇编时，最常陷入的死胡同是**“人脑单步模拟症”**：拿着纸笔从 `n = 7` 开始一层层往下画 `call func4(6)`、`call func4(5)`……不到 3 分钟就会在几十个分支和被覆盖的寄存器里彻底迷失。

逆向递归函数的正确心态恰好相反——**绝对不要展开执行树，而要抽象递推式**！把下面这套“四步反恐慌递归逆向法”刻进脑海：

```mermaid
flowchart TD
    S1["第一步: 审查外层 phase_4 调用契约"] --> S2["确定 sscanf 格式、入参范围与期望返回值"]
    S2 --> S3["第二步: 锁定 func4 的无调用基准出口 Base Case"]
    S3 --> S4["识别 cmp 与早退路径, 明确何种输入直接返回常数"]
    S4 --> S5["第三步: 提取递归分支的参数变换与结果合并逻辑"]
    S5 --> S6["关注 callee-saved 寄存器如何跨越 call 保存中间值"]
    S6 --> S7["第四步: 写 5 行 Python 递推脚本反推输入并用 GDB 验证"]
```

记住这个核心原则：**只要你准确还原了“Base Case”和“单层 Recursive Step”，哪怕函数在运行时嵌套 1000 层，在你的脑子里它也永远只有 1 层！**

## 二、汇编与反编译视角下的“递归三大指纹”

在 IDA Pro 或 Ghidra 中打开一个陌生函数，如何只需 3 秒就确认它是不是递归函数，并看懂它的寄存器保护策略？请牢记以下三大结构指纹。

### 指纹 1：自调用指令与调用图自环（Self-Call）

在汇编代码中，如果函数 `rec_eval` 的函数体内部出现指向**自身入口标签**的 `call rec_eval` 指令，这就是最直接的递归铁证。在 IDA Pro 中按下 `View -> Graphs -> Function calls`（或在 Ghidra 中打开 `Window -> Function Call Graph`），你会看到 `rec_eval` 节点上长出一条**指向自己的闭环箭头**。

### 指纹 2：无 `call` 的基准出口（Base Case Early Return）

一个合法、可终止的递归函数，必然至少有一条从函数入口通往 `ret` 且**完全不经过任何自调用 `call`** 的路径。分析递归函数时，**永远第一时间找这条“最短逃生通道”**——它直接告诉你递推的起点！

### 指纹 3：跨递归调用的被调用者保存寄存器保护

为了亲眼看清递归函数在 32 位和 64 位平台上的真实指令形态，我们先来看一个极简的等价教学函数 `rec_eval`（类斐波那契双分支递归）：

```c
// rec_32.c —— 用于观察双分支递归栈帧与寄存器保存机制的等价教学函数
int rec_eval(int n) {
    if (n <= 1) {               // 基准条件（Base Case）：n <= 1 时直接返回 1
        return 1;
    }
    int a = rec_eval(n - 1);    // 第 1 次自调用：结果通过 EAX/RAX 返回
    int b = rec_eval(n - 2);    // 第 2 次自调用：同样会覆盖 EAX/RAX！
    return a + b;               // 合并两次递归的返回值
}
```

先看使用 `gcc -m32 -O1 -fno-pic -fno-stack-protector -fno-omit-frame-pointer -c rec_32.c -o rec_32.o` 编译后得到的**经典 32 位 x86 汇编**（完美对应 OST 2013 原课风格）：

```asm
00000000 <rec_eval>:
   0: 55                push   ebp                    ; 建立 32 位栈帧
   1: 89 e5             mov    ebp,esp
   3: 56                push   esi                    ; 保存被调用者保存寄存器 ESI（待会存第 1 次返回值 a）
   4: 53                push   ebx                    ; 保存被调用者保存寄存器 EBX（待会存参数 n）
   5: 8b 5d 08          mov    ebx,DWORD PTR [ebp+0x8]; 从栈帧读取形参 n 到 EBX
   8: b8 01 00 00 00    mov    eax,0x1                ; 预先准备 Base Case 返回值 1
   d: 83 fb 01          cmp    ebx,0x1                ; 比较 n 与 1
  10: 7e 1e             jle    30 <rec_eval+0x30>     ; 若 n <= 1，直接跳到尾声返回 eax=1（Base Case！）
  12: 83 ec 0c          sub    esp,0xc                ; 栈对齐填充（维持 16 字节对齐）
  15: 8d 43 ff          lea    eax,[ebx-0x1]          ; 计算 n - 1
  18: 50                push   eax                    ; 压入第 1 次递归调用的实参 (n - 1)
  19: e8 fc ff ff ff    call   1a <rec_eval+0x1a>     ; 第 1 次自调用：a = rec_eval(n - 1)
  1e: 89 c6             mov    esi,eax                ; 关键！立刻把易失的 EAX 转存到安全寄存器 ESI
  20: 83 eb 02          sub    ebx,0x2                ; 计算 n - 2（注意：第 1 次调用保证不破坏 EBX！）
  23: 89 1c 24          mov    DWORD PTR [esp],ebx    ; 复用栈顶槽位，写入实参 (n - 2)
  26: e8 fc ff ff ff    call   27 <rec_eval+0x27>     ; 第 2 次自调用：b = rec_eval(n - 2)
  2b: 83 c4 10          add    esp,0x10               ; cdecl 调用者清理参数栈空间
  2e: 01 f0             add    eax,esi                ; eax = b + a（合并两次返回值）
  30: 8d 65 f8          lea    esp,[ebp-0x8]          ; 还原栈顶指向已保存的 EBX
  33: 5b                pop    ebx                    ; 恢复外层调用者的 EBX
  34: 5e                pop    esi                    ; 恢复外层调用者的 ESI
  35: 5d                pop    ebp                    ; 恢复外层栈帧基址
  36: c3                ret                           ; 返回给上一层递归或 phase_4
```

仔细品味地址 `0x19` 到 `0x2e` 的精妙协作！为什么编译器非要劳师动众地 `push esi; push ebx`？
因为 `EAX` 是**调用者保存（易失）寄存器**——每一次 `call rec_eval` 都会用新的返回值覆盖 `EAX`。如果不把参数 `n` 放进 `EBX`、不把第一次调用的结果 `a` 放进 `ESI`，第二次 `call rec_eval` 执行完回来时，原始的 `n` 和第一次的结果 `a` 早就灰飞烟灭了！而正因为每一层递归都在自己专属的栈帧里执行了 `push esi; push ebx`，**不同深度的递归调用虽然共用同一套物理 CPU 寄存器 `EBX`/`ESI`，却在内存栈上各自拥有完全隔离的快照副本**：

```text
高地址（外层调用先压栈）
+===============================================+
| [帧 #3] rec_eval(4):  n=4, 等待 rec_eval(3)   |
|   Saved EIP -> phase_4_preview                |
|   Saved EBP / ESI / EBX (外层旧值)            |
+-----------------------------------------------+
| [帧 #2] rec_eval(3):  EBX=4 已备份, 当前 n=3  |
|   Saved EIP -> 0x1e (第 1 次 call 后一条指令) |
|   Saved EBP / ESI / EBX (存着上一层的 EBX=4)  |
+-----------------------------------------------+
| [帧 #1] rec_eval(2):  EBX=3 已备份, 当前 n=2  |
|   Saved EIP -> 0x1e                           |
|   Saved EBP / ESI / EBX (存着上一层的 EBX=3)  |
+-----------------------------------------------+
| [帧 #0] rec_eval(1):  n=1 <= 1 命中 Base Case!|
|   Saved EIP -> 0x1e                           |
|   直接置 EAX=1 并 ret -> 开始逐层栈展开！     |
+===============================================+
低地址（ESP 向低地址增长）
```

现在再对比同一段代码在 **64 位 x86-64（GCC 13.3 `-O1 -no-pie`）** 下的真实汇编输出：

```asm
00000000004011b6 <rec_eval>:
  4011b6: f3 0f 1e fa        endbr64
  4011ba: b8 01 00 00 00     mov    eax,0x1             ; 先设好 Base Case 返回值 1
  4011bf: 83 ff 01           cmp    edi,0x1             ; 第 1 参 n 直接在 EDI 中（不再从栈读！）
  4011c2: 7e 23              jle    4011e7 <rec_eval+0x31> ; 紧缩包裹优化：若 n <= 1 直接跳到裸 ret！
  4011c4: 55                 push   rbp                 ; 只有真正递归时才压栈保存 RBP 与 RBX
  4011c5: 53                 push   rbx
  4011c6: 48 83 ec 08        sub    rsp,0x8             ; 维持 System V AMD64 的 16 字节栈对齐
  4011ca: 89 fb              mov    ebx,edi             ; ebx = n（被调用者保存）
  4011cc: 8d 7f ff           lea    edi,[rdi-0x1]       ; 第 1 参设为 n - 1
  4011cf: e8 e2 ff ff ff     call   4011b6 <rec_eval>   ; a = rec_eval(n - 1)
  4011d4: 89 c5              mov    ebp,eax             ; ebp = a（借用通用 callee-saved 寄存器 RBP！）
  4011d6: 8d 7b fe           lea    edi,[rbx-0x2]       ; 第 1 参设为 n - 2
  4011d9: e8 d8 ff ff ff     call   4011b6 <rec_eval>   ; b = rec_eval(n - 2)
  4011de: 01 e8              add    eax,ebp             ; eax = b + a
  4011e0: 48 83 c4 08        add    rsp,0x8
  4011e4: 5b                 pop    rbx
  4011e5: 5d                 pop    rbp
  4011e6: c3                 ret
  4011e7: c3                 ret                        ; Base Case 零压栈开销极速出口！
```

看到 `0x4011c2 -> 0x4011e7` 了吗？GCC 在 64 位下启用了**紧缩包裹优化（Shrink-Wrapping）**——当 `edi <= 1` 命中 Base Case 时，甚至连 `push rbp; push rbx` 都省掉了，直接跳转到 `0x4011e7` 的裸 `ret` 返回，极大地减少了叶节点递归的栈操作开销！同时注意 `RBP` 在这里已不再用作帧指针，而是被编译器当作普通被调用者保存寄存器来暂存变量 `a`。

> [!TIP]
> **逆向视角衔接（跨平台被调用者保存寄存器速查）**：读懂递归函数能否“跨 `call` 存活”，全靠对调用约定的肌肉记忆。
> - **32 位 x86 (`cdecl`/`stdcall`)**：`EBX, ESI, EDI, EBP` 跨调用安全；`EAX, ECX, EDX` 易失。
> - **64 位 Linux (System V AMD64)**：`RBX, RBP, R12, R13, R14, R15` 跨调用安全；`RAX, RCX, RDX, RSI, RDI, R8–R11` 易失。
> - **64 位 Windows (Win64 ABI，将在 4.5 课详解)**：除了上述 6 个之外，**`RSI` 与 `RDI` 在 Windows x64 下也是被调用者保存寄存器**！分析 Windows 递归样本时千万别搞混。

## 三、识别 Bomb Lab Phase 4 的两大经典递归原型

在不同版本的 OST / CMU Bomb Lab 中，Phase 4 的 `func4` 主要有两种最经典的数学原型。提前熟悉这两种“题型模板”，下一课做 Walkthrough 或自己刷题时你就能秒杀 90% 的同类结构。

### 原型 A：类斐波那契线性递推型（经典 32 位 OST / CMU 版本常见）

先看一份可本地直接编译运行的完整教学示例 `phase4_intro_lab.c`：

```c
// phase4_intro_lab.c —— Bomb Lab Phase 4 预习用等价教学程序（原型 A）
#include <stdio.h>
#include <stdlib.h>

__attribute__((noreturn))
void explode_bomb(void) {
    puts("BOOM!!! The bomb has blown up.");
    exit(1);
}

// 禁止内联，确保保留清晰的递归调用栈结构供静态与动态分析
__attribute__((noinline))
int rec_eval(int n) {
    if (n <= 1) {
        return 1;
    }
    int a = rec_eval(n - 1);
    int b = rec_eval(n - 2);
    return a + b;
}

void phase_4_preview(const char *input) {
    int num = 0;
    // 外层契约：只解析 1 个正整数
    if (sscanf(input, "%d", &num) != 1 || num <= 0) {
        explode_bomb();
    }
    // 校验递归函数返回值是否等于目标常量 21 (0x15)
    if (rec_eval(num) != 21) {
        explode_bomb();
    }
}

int main(void) {
    char buf[64];
    if (!fgets(buf, sizeof(buf), stdin)) {
        explode_bomb();
    }
    phase_4_preview(buf);
    puts("Phase 4 preview passed!");
    return 0;
}
```

编译运行并查看外层 `phase_4_preview` 的核心汇编（`gcc -O1 -no-pie -fno-stack-protector phase4_intro_lab.c -o phase4_intro_lab64`）：

```asm
  401209: call   401090 <__isoc99_sscanf@plt> ; 按 "%d" 解析 1 个整数到 [rsp+0xc]
  40120e: cmp    eax,0x1                      ; 必须恰好解析 1 项
  401211: jne    40122a <phase_4_preview+0x42>; 否则引爆
  401213: mov    edi,DWORD PTR [rsp+0xc]      ; edi = num
  401217: test   edi,edi                      ; 检查 num 的符号与零标志
  401219: jle    40122a <phase_4_preview+0x42>; 若 num <= 0 引爆
  40121b: call   4011b6 <rec_eval>            ; 调用递归辅助函数 rec_eval(num)
  401220: cmp    eax,0x15                     ; 校验返回值是否等于 0x15 (十进制 21)
  401223: jne    40122f <phase_4_preview+0x47>; 不等则引爆
```

按我们的“四步反恐慌法”，我们提炼出递推式：
- 当 $n \le 1$ 时，$f(n) = 1$；
- 当 $n > 1$ 时，$f(n) = f(n - 1) + f(n - 2)$；
- 外层要求 $n > 0$ 且 $f(n) = 21$。

根本不用手工画递归树，只需 6 行 Python 就能瞬间反推出精确答案：

```python
# solve_phase4_preview.py —— 根据逆向还原的递推式反推输入
def rec_eval(n: int) -> int:
    if n <= 1:                        # 对应 Base Case: cmp edi, 1; jle
        return 1
    return rec_eval(n - 1) + rec_eval(n - 2)  # 对应双分支自调用与 add eax, ebp

for candidate in range(1, 15):        # 枚举满足外层契约 num > 0 的候选整数
    val = rec_eval(candidate)
    print(f"n = {candidate:2d} -> rec_eval(n) = {val}")
    if val == 0x15:                   # 对应外层 cmp eax, 0x15
        print(f"[+] 命中合法输入: {candidate}")
        break
```

运行验证：

```bash
python3 solve_phase4_preview.py
# 输出片段：
# n =  1 -> rec_eval(n) = 1
# n =  2 -> rec_eval(n) = 2
# n =  3 -> rec_eval(n) = 3
# n =  4 -> rec_eval(n) = 5
# n =  5 -> rec_eval(n) = 8
# n =  6 -> rec_eval(n) = 13
# n =  7 -> rec_eval(n) = 21
# [+] 命中合法输入: 7

echo "7" | ./phase4_intro_lab64
# 输出：Phase 4 preview passed!
```

### 原型 B：二分搜索路径编码型（现代 64 位 CS:APP Bomb Lab 常见）

许多新版 64 位 Bomb Lab 将 `func4` 升级成了带三个参数的二分搜索递归函数 `rec_search(target, low, high)`（例如外层调用 `func4(x, 0, 14)`）。以下是本地 GCC `-O1` 实测生成的真实核心汇编：

```asm
0000000000000000 <rec_search>:
   0: f3 0f 1e fa        endbr64
   4: 48 83 ec 08        sub    rsp,0x8                 ; 序言：call 前维持 16 字节栈对齐（与 22: add rsp,0x8 配对）
   8: 89 d0              mov    eax,edx                 ; eax = high
   a: 29 f0              sub    eax,esi                 ; eax = high - low
   c: 89 c1              mov    ecx,eax
   e: c1 e9 1f           shr    ecx,0x1f                ; 取符号位（负数补 1，正数补 0）
  11: 01 c1              add    ecx,eax                 ; 修正向零舍入的有符号除以 2 惯用序列！
  13: d1 f9              sar    ecx,1                   ; ecx = (high - low) / 2
  15: 01 f1              add    ecx,esi                 ; mid = low + (high - low) / 2
  17: 39 f9              cmp    ecx,edi                 ; 比较 mid 与 target
  19: 7f 0c              jg     27 <rec_search+0x27>    ; 若 mid > target，往左半区 [low, mid-1] 递归
  1b: b8 00 00 00 00     mov    eax,0x0                 ; 预置 Base Case 返回值 0（mid == target）
  20: 7c 11              jl     33 <rec_search+0x33>    ; 若 mid < target，往右半区 [mid+1, high] 递归
  22: 48 83 c4 08        add    rsp,0x8
  26: c3                 ret                            ; 命中目标直接返回 0！
  27: 8d 51 ff           lea    edx,[rcx-0x1]           ; high = mid - 1
  2a: e8 00 00 00 00     call   2f <rec_search+0x2f>    ; 递归左半区
  2f: 01 c0              add    eax,eax                 ; return 2 * rec_search(...)
  31: eb ef              jmp    22 <rec_search+0x22>
  33: 8d 71 01           lea    esi,[rcx+0x1]           ; low = mid + 1
  36: e8 00 00 00 00     call   3b <rec_search+0x3b>    ; 递归右半区
  3b: 8d 44 00 01        lea    eax,[rax+rax*1+0x1]     ; return 2 * rec_search(...) + 1
  3f: eb e1              jmp    22 <rec_search+0x22>
```

一眼就能认出它的三大经典编译器习惯用法：`shr 0x1f + add + sar 1` 是有符号整型 `/ 2`；`add eax, eax` 是乘以 `2`；`lea eax, [rax+rax*1+0x1]` 是 `2*x + 1`。不管原题是原型 A 还是原型 B，都可以用完全相同的“四步反恐慌法”还原成 8 行 Python 代码直接求解！

## 四、动态观察递归栈帧：GDB 条件断点与尾递归优化陷阱

### 1. 用 GDB 条件断点与 `bt` 透视多层递归调用栈

动态调试递归函数时，千万别傻傻地一直敲 `si`！最专业的方法是利用**条件断点（Conditional Breakpoint）**，让程序直接飞奔到第一次命中 Base Case（例如 `edi == 1`）的瞬间暂停，再用 `bt`（backtrace）和 `info frame` 一览整座调用栈大楼：

```bash
gdb -q -batch \
  -ex "set disassembly-flavor intel" \
  -ex "b rec_eval if \$edi == 1" \
  -ex "run <<< '4'" \
  -ex "bt" \
  -ex "info registers rdi rbx rbp rsp" \
  -ex "info frame" \
  ./phase4_intro_lab64
```

本地实测输出如下：

```text
Breakpoint 1, 0x00000000004011b6 in rec_eval ()
#0  0x00000000004011b6 in rec_eval ()
#1  0x00000000004011d4 in rec_eval ()
#2  0x00000000004011d4 in rec_eval ()
#3  0x00000000004011d4 in rec_eval ()
#4  0x0000000000401220 in phase_4_preview ()
#5  0x000000000040125d in main ()
rdi            0x1                 1
rbx            0x2                 2
rbp            0x7fffffffd1d0      0x7fffffffd1d0
rsp            0x7fffffffd068      0x7fffffffd068
Stack level 0, frame at 0x7fffffffd070:
 rip = 0x4011b6 in rec_eval; saved rip = 0x4011d4
 called by frame at 0x7fffffffd090
 Saved registers:
  rip at 0x7fffffffd068
```

看 `bt` 的结果简直一目了然！输入 `4` 之后，调用链沿着左支一口气向下深入：`main -> phase_4_preview -> rec_eval(4) -> rec_eval(3) -> rec_eval(2) -> rec_eval(1)`，栈帧 `#1`、`#2`、`#3` 的返回地址全是 `0x4011d4`（正是 `call rec_eval` 之后紧挨着的 `mov ebp, eax`），而且每深入一层，栈帧地址就向低地址移动 `0x20`（32 字节，例如 `0x7fffffffd090 -> 0x7fffffffd070`）！

### 2. 识破编译器的“隐形伪装”：尾递归优化（TCO）

并非所有源码里的递归函数在汇编里都会出现自调用 `call`！如果函数在返回前直接把自调用结果原样返回（不做额外的加法或乘法），高优化级别（`-O2`）的编译器会直接把它改写成**零栈开销的循环**。看本地 `tco_demo.c` 中欧几里得最大公约数函数 `tail_gcd(a, b)` 的 `-O1` 与 `-O2` 真实反汇编对比：

```c
// tco_demo.c —— 演示尾递归在 -O1 与 -O2 下的汇编剧变
int tail_gcd(int a, int b) {
    if (b == 0) return a;          // Base Case
    return tail_gcd(b, a % b);     // 尾调用：返回前没有任何后续计算！
}
```

```asm
; === GCC -O1：仍保留明显的自调用 call ===
  41: endbr64
  45: mov    eax,edi
  47: test   esi,esi
  49: jne    4c <tail_gcd+0xb>
  4b: ret                          ; b == 0 时返回 a
  4c: sub    rsp,0x8
  50: mov    edi,esi               ; 新第 1 参 = b
  52: cdq
  53: idiv   esi                   ; eax = a / b, edx = a % b
  55: mov    esi,edx               ; 新第 2 参 = a % b
  57: call   5c <tail_gcd+0x1b>    ; 明显的自调用 call tail_gcd！
  5c: add    rsp,0x8
  60: ret

; === GCC -O2：尾递归消除（TCO）彻底消灭了 call！===
  50: endbr64
  54: mov    eax,edi
  56: test   esi,esi
  58: jne    62 <tail_gcd+0x12>
  5a: jmp    70 <tail_gcd+0x20>    ; 若初始 b == 0，跳往基准出口 0x70 直接返回 a
  5c: nop    DWORD PTR [rax+0x0]   ; 循环入口 16 字节对齐填充
  60: mov    esi,edx               ; 循环入口：把余数赋给 b
  62: cdq
  63: idiv   esi                   ; 算 a % b（商在 eax，余数在 edx）
  65: mov    eax,esi               ; 把旧的 b 赋给新被除数 a
  67: test   edx,edx               ; 余数是否为 0？
  69: jne    60 <tail_gcd+0x10>    ; 不为 0 则向后跳回 0x60——变成了纯 while 循环！
  6b: mov    eax,esi
  6d: ret
  6e: xchg   ax,ax                 ; 2 字节对齐填充（NOP）
  70: mov    esi,edi               ; b == 0 基准出口落点（5a: jmp 70 目标）
  72: mov    eax,esi               ; 返回初始参数 a
  74: ret
```

> [!WARNING]
> **Phase 4 与真实软件逆向的三大避坑与安全防御提醒**：
> 1. **警惕指数级时间爆炸与人脑模拟误区**：像 `rec_eval(n)` 这样的无记忆化双分支递归，时间复杂度高达 $O(2^n)$。在动态调试或编写验证脚本时，如果把 `n = 50` 喂给无缓存版本，程序会卡死很久；正确做法是在 Python 还原脚本上加 `@functools.lru_cache(maxsize=None)` 记忆化缓存，或直接转写成迭代循环。
> 2. **警惕 `-O2` 尾递归优化带来的“误判”**：看到函数里没有自调用 `call`，并不代表原开发者没写递归——它可能被 TCO 压扁成了向后跳转循环。反过来，在分析 `rec_eval(n-1) + rec_eval(n-2)` 这类**非尾递归**函数时，即使开启 `-O2`，第一个自调用也绝不可能被完全消除，因为必须在栈上保留状态以完成最后的加法。
> 3. **安全研发与蓝队审计视角（递归深度引发的栈溢出 DoS）**：正如你在 GDB 中看到的，每深入一层非尾递归就要消耗 `0x20` 甚至上百字节栈内存。在真实软件安全审计中（如解析不受信任网络数据的 JSON / XML / ASN.1 / 压缩格式解析器），如果递归函数**缺乏显式的最大深度上限校验（`max_depth`）**，恶意构造的深层嵌套畸形输入就会耗尽默认 8 MB（Linux）或 1 MB（Windows）的线程栈空间，瞬间触发 `SIGSEGV`（Stack Overflow）导致服务拒绝服务崩溃！加固时必须限制递归深度或改用显式堆栈迭代。

## 五、Phase 4 动手前自查清单（衔接下一课 Walkthrough）

在进入下一课《13 Phase 4 Walkthrough》看老师揭晓完整解答之前，强烈建议你先把自己的 Bomb Lab 或等价练习程序加载到 IDA Pro / Ghidra 中，亲手完成以下 5 项侦察任务：

1. **查看 `phase_4` 的输入格式串**：确认是 1 个整数（`"%d"`）还是 2 个整数（`"%d %d"`）？是否存在显式范围检查（如 `x > 0` 或 `0 <= x <= 14`）？
2. **定位辅助函数 `func4` 与目标比对值**：记下 `call func4` 之前传入了几个实参、各自是什么初始值，以及 `call func4` 返回后 `cmp eax, <target>` 比较的十六进制目标值是多少。
3. **打开调用图或 CFG 确认递归形态**：`func4` 内部调用自身 1 次还是 2 次？先画出不经过 `call` 的 Base Case 出口条件与返回值。
4. **给寄存器和局部变量贴语义标签**：记下哪几个 callee-saved 寄存器负责保存入参和中间返回值，然后写出单层数学递推关系式。
5. **写一段 10 行以内的 Python 还原脚本**：枚举合法范围内的输入，看看哪些输入能让 `func4` 返回期望的目标值，最后放进 `answers.txt` 实测验证！

> [!TIP]
> **逆向视角衔接（Ghidra / IDA 重命名提效技巧）**：打开 `func4` 的反编译窗口后，第一时间将函数名改为贴合语义的名称（如 `fib_like_func4` 或 `bsearch_func4`），把参数 `param_1, param_2, param_3` 重命名为 `target, low, high`，把保存第一次递归结果的局部变量 `iVar1` 重命名为 `left_res`。仅仅做完这三步重命名，原本晦涩难懂的伪代码可读性立刻提升十倍！

## 课后动手小练习

### 练习 1：根据汇编快速还原递归函数并求解输入

假设你在某 64 位 ELF 的 `phase_4` 中看到外层约束为 `num >= 0` 且 `mystery_rec(num) == 31`，其中 `mystery_rec` 的核心汇编如下：

```asm
mystery_rec:
  cmp    edi, 0x0
  jne    .L_rec
  mov    eax, 0x1
  ret
.L_rec:
  sub    rsp, 0x8
  sub    edi, 0x1
  call   mystery_rec
  lea    eax, [rax + rax + 0x1]
  add    rsp, 0x8
  ret
```

请问：
1. 该函数的 Base Case 与数学递推公式是什么？
2. 为什么这里编译器没有 `push rbx` 或 `push rbp`？
3. 当外层要求返回值为 `31`（`0x1f`）时，合法输入 `num` 是多少？

<details><summary>点击查看参考答案与解析</summary>

1. **Base Case 与递推公式**：
   - Base Case：当 `edi == 0` 时直接返回 `1`，即 $f(0) = 1$。
   - Recursive Step：当 `edi != 0` 时调用 `mystery_rec(edi - 1)`，然后将返回值执行 `lea eax, [rax + rax + 0x1]`，即 $f(n) = 2 \cdot f(n - 1) + 1$。
   - 顺便可以发现其闭式解为 $f(n) = 2^{n+1} - 1$。
2. **为何无需保存 `rbx`/`rbp`**：
   - 因为该函数在 `call mystery_rec` 之后**不再需要原始入参 `n`**，也不存在第二次递归调用去覆盖第一次的结果，只需对刚返回的 `eax` 直接做 `2 * eax + 1`，因此没有任何状态需要跨越 `call` 存活！
   - 仅有的 `sub rsp, 0x8` 是为了在 `call` 前维持 System V AMD64 要求的 16 字节栈对齐（进入函数时返回地址占 8 字节，再减 8 字节凑齐 16 字节）。
3. **求解 `num`**：
   - 依次递推：$f(0)=1, f(1)=3, f(2)=7, f(3)=15, f(4)=31$。
   - 因此合法输入 **`num = 4`**。

</details>

### 练习 2：读懂原型 B（`rec_search`）并反推输入

参考本文第三节原型 B 的 `rec_search(target, low, high)` 真实汇编代码。假设外层 `phase_4` 调用了 `rec_search(x, 0, 14)` 并检查返回值是否等于 `0`（要求 $0 \le x \le 14$）。
请问：
1. 哪些输入 `x` 能让 `rec_search(x, 0, 14)` 返回 `0`？
2. 如果外层改为要求返回值等于 `3`，输入 `x` 应该是多少？

<details><summary>点击查看参考答案与解析</summary>

1. **何时返回 `0`**：
   - 观察返回逻辑：命中 `mid == target` 返回 `0`；走左支返回 `2 * left`；走右支返回 `2 * right + 1`（必然是奇数，永不为 `0`！）。
   - 因此，只有当搜索路径**从未向右转弯**（每次要么直接命中 `mid`，要么一路向左走）时，返回值才恒等于 `0`！
   - 追踪纯向左路径的中点 `mid = low + (high - low) // 2`：
     - 第 1 层 `[0, 14]`：`mid = 7`（直接命中 -> 返回 `0`）
     - 第 2 层左支 `[0, 6]`：`mid = 3`（向左 1 次命中 -> `2 * 0 = 0`）
     - 第 3 层左支 `[0, 2]`：`mid = 1`（向左 2 次命中 -> `0`）
     - 第 4 层左支 `[0, 0]`：`mid = 0`（向左 3 次命中 -> `0`）
   - 因此 **`x ∈ {0, 1, 3, 7}`** 全部都能返回 `0`！（注意这和 Phase 3 一样，也具有多解特性！）
2. **何时返回 `3`（完整解集 `x ∈ {12, 13}`）**：
   - 因为每次向左乘 2（`2 * sub`）、向右乘 2 加 1（`2 * sub + 1`），要使最外层返回 `3`（`2 * 1 + 1`），前两层必须连续向右转弯进入 `[12, 14]`，再令 `[12, 14]` 这一层的子调用返回 `0`！
   - 与第 1 小问完全相同，**在命中基准条件（返回 `0`）之前的额外向左分支只会对 `0` 反复乘以 `2`，结果仍恒为 `0`**，因此 `[12, 14]` 内部同样会产生多解：
     - **路径一（`x = 13`：右 → 右 → 命中）**：
       - 第 1 层 `[0, 14]`：`mid = 7 < 13`，向右进入 `[8, 14]`；
       - 第 2 层 `[8, 14]`：`mid = 11 < 13`，向右进入 `[12, 14]`；
       - 第 3 层 `[12, 14]`：`mid = 13 == 13`，直接命中返回 `0`；
       - 回溯计算：`2 * (2 * 0 + 1) + 1 = 3`。
     - **路径二（`x = 12`：右 → 右 → 左 → 命中）**：
       - 第 1 层 `[0, 14]`：`mid = 7 < 12`，向右进入 `[8, 14]`；
       - 第 2 层 `[8, 14]`：`mid = 11 < 12`，向右进入 `[12, 14]`；
       - 第 3 层 `[12, 14]`：`mid = 13 > 12`，向左进入 `[12, 12]`；
       - 第 4 层 `[12, 12]`：`mid = 12 == 12`，直接命中返回 `0`；
       - 回溯计算：`2 * (2 * (2 * 0) + 1) + 1 = 3`！
   - （而 `x = 14` 会走“右 → 右 → 右 → 命中”，回溯结果为 `2 * (2 * (2 * 0 + 1) + 1) + 1 = 7`。）
   - 用 Python 枚举 `0..14` 可验证：`[x for x in range(15) if rec_search(x, 0, 14) == 3] == [12, 13]`，因此完整合法解集为 **`x ∈ {12, 13}`**。

</details>

### 练习 3：动手对比 `-O1` 与 `-O2` 对递归栈帧的影响

请将本文的 `phase4_intro_lab.c` 中的 `rec_eval` 分别以 `-O0`、`-O1` 和 `-O2` 编译（保留 `__attribute__((noinline))`），使用 `objdump -d -M intel` 对比三个优化级别下的 `rec_eval` 指令数量与结构差异，并思考为什么 GCC `-O2` 下只剩下了 **1 个** `call rec_eval` 指令而非 2 个？

<details><summary>点击查看参考答案与解析</summary>

1. **`-O0`（无优化）**：严格遵守标准序言 `push rbp; mov rbp, rsp; sub rsp, ...`，每次递归都把形参 `n` 和局部变量 `a`、`b` 全部写回栈内存槽位，保留 2 次 `call rec_eval`，指令最冗长但与 C 源码逐行对应。
2. **`-O1`（基础优化）**：启用了紧缩包裹（Shrink-Wrapping）和寄存器分配，把 `n` 和 `a` 放进 `rbx`/`rbp`，保留 2 次 `call rec_eval`（如本文第二节所示）。
3. **`-O2`（高阶优化的惊人变化——累加器循环转换）**：
   - 在 `-O2` 下，GCC 会识别出 `return rec_eval(n - 1) + rec_eval(n - 2)` 中的**第二次递归调用处于“尾累加”形态**！
   - 编译器会把第二次递归转换成一个 `while (n > 1)` 循环：循环体里只对 `n - 1` 执行**1 次**真正的 `call rec_eval`，把返回值累加到 `ebp` 中（`add ebp, eax`），然后把 `ebx` 减去 `2`（`sub ebx, 0x2`），只要 `ebx > 1` 就直接用 `jg` 跳回循环顶部，最后退出循环时返回 `ebp + 1`（对应最终落入 Base Case 的 `1`）！
   - 这一实战观察非常宝贵：今后在 `-O2` 优化的现代真实二进制中，如果你看到一个循环体内不断调用自身并累加返回值，它极有可能源自源码里的双分支递归！

</details>

<!-- NEXT_STEP_NAV_START -->
---

> ⬅️ 上一课：[Bomb Lab 第三关全流程实战拆解：Switch 语句与跳转表](./11-2013-day1-p11-intro-to-reing-software-phase-3-walkthrough.md) ｜ 📖 [本课目录](./README.md) ｜ ➡️ 下一课：[Bomb Lab 第四关复盘：递归函数的汇编识别与栈帧分析](./13-2013-day1-p13-intro-to-reing-software-phase-4-walkthrough.md)
