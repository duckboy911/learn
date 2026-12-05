# Bomb Lab 第四关复盘：递归函数的汇编识别与栈帧分析（2013 Day1 P13: Intro to REing Software - Phase 4 Walkthrough）

> 📍 **当前位置**：[首页](../../README.md) › [🧭 通关向导](../../LEARNING-PATH.md) › [阶段 4](../README.md) › [4.4 经典软件逆向方法论（OST 2013）](./README.md) › 第 13 / 24 课

> | 项目 | 内容 |
> | :--- | :--- |
> | **所属阶段** | [阶段 4：系统化静态/动态分析 + Windows PE/x64dbg 过渡 + 刷题通关](../README.md) |
> | **所属课程** | [4.4 OST — Intro Reverse Engineering Software](./README.md)（第 13 / 24 课） |
> | **原视频 / 课程直达链接** | [2013 Day1 P13: Intro to REing Software - Phase 4 Walkthrough](https://www.youtube.com/watch?v=vWPkcu8H-UI&list=PLUFkSN0XLZ-nXcDG89jS9iqKBnNHmz7Qw&index=13)（YouTube · OpenSecurityTraining2，14:08） |
> | **时长 / 章节范围** | 14:08（Day 1 第 13 讲：Bomb Lab Phase 4 静态拆解与复盘） |
> | **前置知识** | Intel x86 函数调用与栈帧基础（`EBP`/`ESP`/`EAX`）、`cdecl` 调用约定、第 12 课 Phase 4 引导内容 |
> | **资料溯源与严谨度标注** | 基于本集原视频元数据与对应核心逆向技术原理编写，原样本逐帧细节与偏移请对照原视频；本文采用自编译本地无害教学程序 `recursive_model.c`（Ubuntu 24.04，GCC 13.3 + `objdump` 实测）还原递归汇编识别规律，不捏造原样本内存偏移或通关口令 |

> [!NOTE]
> **架构与工具演进提示**：OpenSecurityTraining 2013 原课基于 **32 位 x86**（`EAX/ESP/EBP`、`cdecl`/`stdcall`）与经典 IDA Pro 界面演示 Bomb Lab。本教材在忠实保留原课逆向方法论的同时，补充现代 **64 位 x86-64**（`RAX/RSP/RBP`、`RDI`/`RCX` 寄存器传参）与 **Ghidra** 反编译对照视角，帮助你无缝衔接当代逆向实践。

## 本节学习目标

1. 能够在反汇编控制流图（CFG）中一眼区分**函数内循环跳转（`jmp`）**与**函数自调用递归（`call`）**的本质差异。
2. 理解递归函数在栈上逐层创建独立**栈帧（Stack Frame）**的机理，明确返回地址、参数与被调用者保存寄存器（`EBX`/`RBX`）如何跨层保存。
3. 掌握拆解递归校验模块的通用静态流程：定位入口校验、提取递归基线条件（Base Case）、归纳递推关系并衔接返回值比对。
4. 能够对照 32 位 `cdecl` 与 64 位 System V AMD64 / Windows x64 调用约定，并从软件安全防御视角识别无界递归引发的栈耗尽风险。

## 核心英文术语对照表

| 英文术语 | 中文含义 | 本课核心理解 |
| :--- | :--- | :--- |
| **Recursive Function** | 递归函数 | 在函数体内直接或间接 `call` 自身的函数，是 Phase 4 的核心汇编模式 |
| **Base Case** | 基线条件 / 终止条件 | 不再继续自调用、直接向 `EAX`/`RAX` 写回常量并 `ret` 的出口分支 |
| **Recursive Step** | 递推分支 | 缩小输入规模、再次 `call` 自身并合并子调用返回值的核心逻辑 |
| **Stack Frame** | 栈帧 / 活动记录 | 每次函数调用在栈上开辟的独立私有空间，保证多层递归局部变量互不覆盖 |
| **Callee-Saved Register** | 被调用者保存寄存器 | 如 `EBX`/`ESI`/`EDI`（64 位为 `RBX`/`R12`–`R15`），编译器常借其跨递归调用暂存中间结果 |
| **`cdecl` Calling Convention** | `cdecl` 调用约定 | 32 位 x86 经典约定：参数自右向左压栈、返回值经 `EAX` 返回、由调用者平衡栈指针 |
| **Control Flow Graph (CFG)** | 控制流图 | IDA Pro / Ghidra 将基本块与跳转关系可视化的图形视图，便于识别递归与分支 |
| **Function Prologue / Epilogue** | 函数序言 / 尾声 | 入口保存旧帧指针并开栈，出口恢复保存寄存器与栈指针并执行 `ret` |
| **Input Bounds Check** | 输入边界校验 | 进入递归前检查参数个数与合法取值区间（如非负约束）的守卫分支 |
| **Stack Exhaustion** | 栈耗尽 | 递归深度失控导致调用栈越界并触发程序崩溃的常见软件可靠性与安全风险 |

## 一、Phase 4 逆向主线：从输入守卫到递归调用图

在 OST 课程的 Bomb Lab 体系中，前三关依次训练了字符串比对、循环数组与 `switch` 跳转表；到了 **Phase 4**，静态分析的核心对象转向**带输入守卫的递归辅助函数**（经典命名为 `func4`）。遵循课程强调的“自顶向下识别结构、自底向上还原语义”原则，整关静态拆解可压缩为清晰的控制流骨架：

```mermaid
flowchart TD
    A["进入 phase_4 入口"] --> B["解析输入并检查参数个数"]
    B --> C{"格式与取值范围是否合法?"}
    C -->|"否"| D["跳转至失败处理分支"]
    C -->|"是"| E["调用递归辅助函数 func4"]
    E --> F{"func4 基线条件是否满足?"}
    F -->|"是: 命中 Base Case"| G["返回常量结果至 EAX / RAX"]
    F -->|"否: 缩小参数规模"| E
    G --> H{"最终返回值是否匹配预期条件?"}
    H -->|"是"| I["阶段校验通过"]
    H -->|"否"| D
```

从逆向方法论看，面对递归关卡切忌逐条指令硬算，而应抓住三个锚点：
1. **前置守卫锚点**：先看 `sscanf` 或等价解析调用后的返回值判断与范围比较（例如排除负数或过大参数），确定输入域边界。
2. **自调用锚点**：进入辅助函数后，若在指令流中看到 `call` 的目标地址正是当前函数首地址，即可立即定性为直接递归。
3. **基线与合成锚点**：优先定位最先跳向 `ret` 的短分支（Base Case），再观察两次或单次自调用之间如何暂存上一次返回值并合并结果。

> [!TIP]
> **逆向视角衔接**：在 IDA Pro 或 Ghidra 的函数交叉引用（Xrefs）与控制流图中，直接递归函数会呈现出“指向自身的调用边”。在分析真实软件中的表达式解析器、JSON/XML 解析器或目录遍历代码时，这套识别方法完全通用。

## 二、递归函数的栈帧布局与 32/64 位汇编实测对照

为什么递归函数每层调用都使用相同的寄存器和局部变量偏移，却不会把外层计算到一半的值覆盖掉？答案在于每次执行 `call` 时，CPU 都会在栈上压入新的返回地址，函数序言再为其开辟独立栈帧：

```text
高地址 (Higher Addresses)
+-----------------------------------------+
| 外层调用者栈帧 (phase_4 / main)          |
+-----------------------------------------+
| [第 1 层递归] 参数 / 返回地址 (EIP/RIP)  |
| [第 1 层递归] Saved EBP/RBP & Saved EBX | <--- 第 1 层帧指针 (EBP_1 / RBP_1)
| [第 1 层递归] 局部变量 n                |
+-----------------------------------------+
| [第 2 层递归] 参数 / 返回地址 (EIP/RIP)  |
| [第 2 层递归] Saved EBP/RBP & Saved EBX | <--- 第 2 层帧指针 (EBP_2 / RBP_2)
| [第 2 层递归] 局部变量 n-1              | <--- 当前栈顶 (ESP / RSP) 向低地址增长
+-----------------------------------------+
低地址 (Lower Addresses)
```

### 本地等价教学模型与实测反汇编

为了脱离特定题目细节、纯粹演示递归函数的编译器生成模式，我们编写最小无害教学程序 `recursive_model.c`（演示经典双分支递推结构及安全范围守卫）：

```c
/* recursive_model.c：演示递归函数栈帧与跨调用寄存器保存的本地教学示例 */
#include <stdio.h>

/* 经典双分支递归：包含基线条件（Base Case）与两次自调用（Recursive Step） */
int calc_recur(int n) {
    if (n <= 1) {
        return 1; /* 基线条件：终止递归并返回常量 1 */
    }
    /* 两次自调用结果相加，迫使编译器跨第二次 call 保存第一次结果 */
    return calc_recur(n - 1) + calc_recur(n - 2);
}

int main(void) {
    int input = 4; /* 演示用受控输入，实际审计时此处对应外部输入校验 */
    if (input < 0 || input > 15) {
        puts("[!] Input out of safe recursion bound.");
        return 1;
    }
    int res = calc_recur(input);
    printf("[*] calc_recur(%d) = %d\n", input, res);
    return 0;
}
```

在 Linux x86-64 环境编译并反汇编 `calc_recur`（保留帧指针以便清晰对照 OST 原课栈帧结构）：

```bash
# 编译并在终端验证运行输出，随后提取 calc_recur 的 Intel 语法反汇编
gcc -O0 -fno-omit-frame-pointer -o recursive_model recursive_model.c
./recursive_model
objdump -d -M intel --disassemble=calc_recur recursive_model
```

实测运行输出与关键反汇编如下：

```text
[*] calc_recur(4) = 5
```

```asm
0000000000001169 <calc_recur>:
    1169: f3 0f 1e fa           endbr64                         ; CET 控制流保护着陆指令
    116d: 55                    push   rbp                      ; 保存调用者帧指针
    116e: 48 89 e5              mov    rbp,rsp                  ; 建立当前递归层栈帧
    1171: 53                    push   rbx                      ; 保存被调用者保存寄存器 RBX
    1172: 48 83 ec 18           sub    rsp,0x18                 ; 分配当前层局部变量空间
    1176: 89 7d ec              mov    DWORD PTR [rbp-0x14],edi ; 64位首参 EDI 存入当前栈帧
    1179: 83 7d ec 01           cmp    DWORD PTR [rbp-0x14],0x1 ; 比较 n 与 1
    117d: 7f 07                 jg     1186 <calc_recur+0x1d>   ; 若 n > 1 进入递推分支
    117f: b8 01 00 00 00        mov    eax,0x1                  ; 基线条件：返回值设为 1
    1184: eb 1e                 jmp    11a4 <calc_recur+0x3b>   ; 跳至函数尾声返回
    1186: 8b 45 ec              mov    eax,DWORD PTR [rbp-0x14] ; 读取本层参数 n
    1189: 83 e8 01              sub    eax,0x1                  ; 计算 n - 1
    118c: 89 c7                 mov    edi,eax                  ; 装入首参寄存器 EDI
    118e: e8 d6 ff ff ff        call   1169 <calc_recur>        ; 第一次递归自调用 calc_recur(n-1)
    1193: 89 c3                 mov    ebx,eax                  ; 将返回值暂存至 EBX（防下次调用覆写 EAX）
    1195: 8b 45 ec              mov    eax,DWORD PTR [rbp-0x14] ; 再次读取本层未受影响的 n
    1198: 83 e8 02              sub    eax,0x2                  ; 计算 n - 2
    119b: 89 c7                 mov    edi,eax                  ; 装入首参寄存器 EDI
    119d: e8 c7 ff ff ff        call   1169 <calc_recur>        ; 第二次递归自调用 calc_recur(n-2)
    11a2: 01 d8                 add    eax,ebx                  ; 合并两次结果：eax = eax + ebx
    11a4: 48 8b 5d f8           mov    rbx,QWORD PTR [rbp-0x8]  ; 恢复调用前保存的 RBX
    11a8: c9                    leave                           ; 等价于 mov rsp, rbp; pop rbp
    11a9: c3                    ret                             ; 弹出返回地址回到上一层
```

> [!TIP]
> **逆向视角衔接**：注意 `1193: mov ebx, eax` 这一典型编译器习惯——由于 `EAX` 是易失性返回值寄存器，第二次 `call` 会覆盖它，因此编译器借助**被调用者保存寄存器 `EBX`**（并在入口 `push rbx`、出口恢复）安全暂存第一次递归返回值。读懂这一套路，看任何双分支递归反汇编都能瞬间提速。

### 32 位 OST 原课（`cdecl`）与现代 64 位 / Ghidra 视角对照

| 对比维度 | OST 2013 原课（32 位 x86 `cdecl`） | 现代 Linux x86-64（System V） | 现代 Windows x64 / Ghidra 视角 |
| :--- | :--- | :--- | :--- |
| **参数传递** | `push` 压栈，函数内以 `[ebp+8]` 读取首参 | 首参经 `RDI`/`EDI` 传入，必要时溢出至栈 | 首参经 `RCX`/`ECX` 传入，调用者预留 32 字节 Shadow Space |
| **返回值寄存器** | `EAX` | `RAX` / `EAX` | `RAX` / `EAX` |
| **栈平衡责任** | 调用者在 `call` 后执行 `add esp, N` | 寄存器传参无需频繁平栈，须保持 16 字节对齐 | 调用者统一在序言一次性预留参数区 |
| **反编译还原** | IDA Pro 需手动标注参数名与栈变量 | Ghidra Decompiler 直接还原出递归 `if (...) return ...` 结构 | 将形参重命名为 `n` 后即可核对数学递推式 |

## 三、递归逻辑推导原则与蓝队防御视角

针对包含多约束校验的递归代码，静态分析的核心机理在于**将低层栈帧操作抽象回高阶数学递推模型**：先确认外层入口对输入范围的约束条件，再从 `func4` 的基线出口向上归纳返回值随输入变化的规律，从而理解返回值门控的判定本质，而无需逐层手工模拟庞大调用树或依赖猜测输入。

从软件安全工程与防御视角审视，本课涉及的递归实现对应两类高层安全风险：

1. **资源耗尽与可用性风险（Stack Exhaustion）**：若程序对来自外部的递归深度参数缺乏严格上界校验，异常输入会导致栈帧持续增长直至触及栈空间上限，引发进程崩溃（拒绝服务）。
2. **输入校验边界缺失（Input Validation Weakness）**：在进入递归运算前，必须同步验证参数类型解析结果与上下界范围；在性能与高可靠场景中，工程加固通常采用**显式递归深度上限**或将递归改写为**显式迭代/尾递归**以实现恒定栈空间开销。

> [!WARNING]
> **常见坑点与避坑指南**：初学者在静态分析时最容易把“函数内的条件回跳循环（`jle` / `jmp` 跳回函数内部某条标签）”误判为递归，或忽略 32 位 `cdecl` 中 `call` 之后的 `add esp, N` 栈平衡指令。记住一条硬标准：**循环复用同一个栈帧，只有 `call` 指令才会压入新返回地址并开启新的递归栈帧**。

## 课后动手小练习

### 练习 1：为何编译器要在递归函数入口执行 `push rbx`？

观察上文 `calc_recur` 的反汇编代码，函数在执行两次自调用之间把第一次的 `eax` 存入了 `ebx`。如果编译器不保存也不恢复 `rbx`，直接拿 `ebx` 当临时变量会发生什么？

<details><summary>点击查看参考答案与解析</summary>

`rbx`/`ebx` 属于被调用者保存寄存器，调用方假定跨函数调用后其值保持不变。若递归函数直接改写 `ebx` 而不压栈保存，内层递归就会覆写外层暂存的第一次子调用结果，导致最终累加值彻底错乱并破坏外层调用者上下文。

</details>

### 练习 2：静态区分单分支尾递归与双分支递归

在不借助反编译器（仅看反汇编控制流图）的情况下，如何快速判断一个递归辅助函数是单路递推（如阶乘）还是多路树状递归（如斐波那契）？

<details><summary>点击查看参考答案与解析</summary>

核心判据是观察递推分支中自调用 `call` 指令的数量以及是否存在跨调用结果暂存。单路递推通常只包含一次自调用并直接将返回值参与简单算术运算，而多路树状递归会多次 `call` 自身并利用被调用者保存寄存器或栈槽合并多路返回值。

</details>

### 练习 3：从静态推导走向下一课动态调试

当递归函数包含复杂位运算或多层条件分支、静态心算耗时过长时，进入下一课《Debugging》后可如何借助调试器安全验证静态假设？

<details><summary>点击查看参考答案与解析</summary>

可在递归函数入口与返回值检查处设置断点，配合调用栈回溯（Backtrace）观察每层栈帧的参数递减轨迹与 `EAX`/`RAX` 返回值变化。通过静态结构假设加动态状态核验，既能快速确认递推规律，又能避免纯手工推演引入算术失误。

</details>

<!-- NEXT_STEP_NAV_START -->
---

> ⬅️ 上一课：[Bomb Lab 第四关前导：递归函数、嵌套栈帧与逆向拆解策略](./12-2013-day1-p12-intro-to-reing-software-phase-4-introduction.md) ｜ 📖 [本课目录](./README.md) ｜ ➡️ 下一课：[动态调试核心原理与逆向协同实践](./14-2013-day1-p14-intro-to-reing-software-debugging.md)
