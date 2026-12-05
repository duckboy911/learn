# Day 1 终章知识图谱复盘：方法论、四大控制流模式与动静闭环（2013 Day1 P15: Intro to REing Software - Day 1 Review）

> 📍 **当前位置**：[首页](../../README.md) › [🧭 通关向导](../../LEARNING-PATH.md) › [阶段 4](../README.md) › [4.4 经典软件逆向方法论（OST 2013）](./README.md) › 第 15 / 24 课

> | 项目 | 内容 |
> | :--- | :--- |
> | **所属阶段** | [阶段 4：系统化静态/动态分析 + Windows PE/x64dbg 过渡 + 刷题通关](../README.md) |
> | **所属课程** | [4.4 OST — Intro Reverse Engineering Software](./README.md)（第 15 / 24 课） |
> | **原视频 / 课程直达链接** | [2013 Day1 P15: Intro to REing Software - Day 1 Review（YouTube · OpenSecurityTraining2）](https://www.youtube.com/watch?v=0xyEhgkV9P4&list=PLUFkSN0XLZ-nXcDG89jS9iqKBnNHmz7Qw&index=15) ｜ [OST 官方课程主页](http://www.OpenSecurityTraining.info/IntroductionToReverseEngineering.html) |
> | **时长 / 章节范围** | 3:32（Day 1 第 15 讲：第一天全天课程终章收束、核心知识图谱与动静协同闭环复盘） |
> | **前置知识** | 本课程第 1–14 课（x86 基础复盘、IDA/Ghidra 工具链、基础逆向算法、Bomb Lab Phase 1–4 拆解及动态调试原理） |
> | **资料溯源与严谨度标注** | 基于本集原视频元数据与对应核心逆向技术原理编写，原样本逐帧细节与偏移请对照原视频；本讲原视频为 3 分 32 秒的 Day 1 结课总览，教材将其体系化沉淀为“知识图谱 + 四大模式速查卡 + 综合实战闭环”，文中教学代码 `day1_capstone_lab.c` 的反汇编与 GDB 输出均在 Ubuntu 24.04（GCC 13.3、Binutils 2.42、GDB 15.0）本地实测验证 |

> [!NOTE]
> **架构与工具演进提示**：OpenSecurityTraining 2013 原课（讲师 Frank Poz）基于 **32 位 x86**（`EAX/ESP/EBP`、`cdecl`/`stdcall`）与经典 **IDA Pro / WinDbg / OllyDbg** 演示。本教材在忠实还原 Day 1 逆向方法论的同时，补充现代 **64 位 x86-64（System V AMD64 / Windows x64）** 与 **Ghidra / GDB** 对照视角，帮助你直接把这套知识骨架迁移到当代跨平台二进制分析中。

## 本节学习目标

学完本课后，你将能够：

1. **串起 Day 1（P1–P14）的完整能力链条**：清晰复述“初筛侦察 → 锚点定位 → CFG 剪枝 → 增量标注 → 调试验证”的基础逆向算法如何贯穿全部关卡。
2. **一秒识别四大核心控制流汇编指纹**：在 32 位 x86 与 64 位 x86-64 反汇编中迅速分辨**线性条件分支（Phase 1）**、**栈数组与循环回边（Phase 2）**、**无符号边界检查与跳转表（Phase 3）**以及**递归自调用与栈帧嵌套（Phase 4）**。
3. **跨架构核对调用约定与寄存器生命周期**：准确判断参数传递位置（栈或寄存器）、返回值所在寄存器，以及哪些寄存器能安全跨越 `call` 保存中间状态。
4. **独立完成四合一综合靶标的动静闭环验证**：运用 `strings`、`objdump`、答案文件重定向与 GDB 陷阱断点/条件断点，在本地端到端复现 Day 1 全套工程工作流。

## 核心英文术语对照表

| 英文术语 | 中文含义 | 本课核心理解 |
| :--- | :--- | :--- |
| **RE Methodology** | 逆向工程方法论 | 面对未知二进制时可复用的分诊、定位、剪枝与验证闭环，核心是不断缩小搜索空间 |
| **Static Triage** | 静态初筛 / 分诊 | 深入读汇编前用 `file`、`strings`、导入表快速摸清架构、保护与关键线索的前置步骤 |
| **Control Flow Graph (CFG)** | 控制流图 | 将函数划分为基本块并用跳转边连接的图形视图，用于从拓扑形状一眼识别分支、循环与分发器 |
| **Cross-Reference (Xref)** | 交叉引用 | 反汇编器建立的“谁引用了该字符串 / 谁调用了该函数”双向索引，是自底向上反查的跳板 |
| **Calling Convention** | 调用约定 | 规定参数传递顺序与载体、栈平衡责任方及寄存器保存义务的二进制接口规范 |
| **Callee-Saved Register** | 被调用者保存寄存器 | 子函数修改前必须压栈、返回前恢复的寄存器（如 32 位 `EBX/ESI/EDI`，64 位 `RBX/R12-R15`） |
| **Back Edge** | 循环回边 | CFG 中从下方基本块指向上方较早基本块的跳转箭头，是静态识别循环结构的直观标志 |
| **Jump Table** | 跳转表 | 位于 `.rodata` 中的目标地址或相对偏移数组，用于把稠密 `switch/case` 编译成 $O(1)$ 间接跳转 |
| **Base Case** | 递归基线条件 | 递归函数不发生自调用、直接返回确定结果的早退分支，是推导递推公式的起点 |
| **Hypothesis-Driven Debugging** | 假设驱动调试 | 先静态建立猜想，再带具体问题下断点验证寄存器与内存，避免盲目单步消耗精力 |
| **Stack Canary** | 栈金丝雀保护 | 编译器在返回地址前插入的随机校验值（如 Linux `fs:0x28`），用于检测并阻断经典栈溢出 |

## 一、Day 1 全景知识图谱：从 P1 到 P14 的能力跃迁

在 OST 经典的两天制线下集训安排中，**Day 1 P15（时长 3:32）**承担着“第一天收官定锚”的关键角色。回顾过去 14 讲，你会发现 Frank Poz 并非零散地堆砌汇编技巧，而是严格按照**“观念建立 → 底层复盘 → 工具与算法 → 控制流实战升级 → 动态调试闭环”**的五级阶梯推进。

用一张知识图谱把 Day 1 全部 14 讲的逻辑骨架串联起来：

```mermaid
flowchart TD
    M1["第一阶段 P1-P2: 逆向动机与底层复盘"] --> M2["第二阶段 P3-P4: 工具熟练与基础逆向算法"]
    M2 --> M3["第三阶段 P5-P7: Bomb Lab 环境、Phase 1 与答案文件自动化"]
    M3 --> M4["第四阶段 P8-P13: 控制流复杂度三级跳 Phase 2 到 Phase 4"]
    M4 --> M5["第五阶段 P14: 调试器原理与动静协同闭环"]
    M5 --> NEXT["通向 Day 2: 复杂数据表示、结构体链表与 C++ 逆向"]
    M5 -. "动态实证反哺静态标注" .-> M2
```

为了方便你在进入 Day 2 前查漏补缺，下表将 Day 1 每一组课节提炼为**“核心交付物”**与**“长期可复用习惯”**：

| 课节区间 | 主题模块 | 核心工程交付物 | 应内化的长期逆向习惯 |
| :--- | :--- | :--- | :--- |
| **P1–P2** | 逆向定义与 x86 复盘 | 寄存器分工、栈帧序言/尾声、`cdecl`/`stdcall` 规则 | 看到 `call` 立刻下意识定位入参载体与返回值 `EAX`/`RAX` |
| **P3–P4** | 工具掌握与基础逆向算法 | IDA/Ghidra 视图切换、Xref 反查与六步分析闭环 | 绝不从 `_start` 逐行死读，永远先做初筛与控制流剪枝 |
| **P5–P7** | Lab 框架与 Phase 1 | `main` 骨架梳理、线性字符串比对、`answers.txt` 重定向 | 尽早固化可重复输入脚本，避免手工反复键入前置关卡口令 |
| **P8–P9** | Phase 2 导论与精讲 | `sscanf` 封装识别、栈数组、SIB 变址、`lea` 算术、循环回边 | 用“红绿路径”跳过陷阱块，专注提取循环上下界与递推式 |
| **P10–P11** | Phase 3 导论与精讲 | `switch` 三种编译形态、无符号 `ja` 边界检查、跳转表换算 | 区分有符号/无符号跳转，并意识到多路分支往往存在多解 |
| **P12–P13** | Phase 4 导论与精讲 | 自调用递归图、Base Case 早退、跨调用寄存器保护 | 拒绝人脑展开十层调用栈，优先抽象“基线 + 单层递推方程” |
| **P14** | 动态调试核心原理 | `0xCC` 软件断点、`DR0–DR3` 硬件观察点、`ni`/`si` 与 `bt` | 在陷阱函数入口先设保底断点；遇库函数步过，遇未知计算步入 |

## 二、四大经典控制流与数据结构指纹总对照（Phase 1–4 速查卡）

如果把整个 Day 1 的实战训练浓缩成一张“贴在显示器旁边的速查表”，那就是 **Phase 1 到 Phase 4 对应的四种核心程序结构指纹**。在真实软件分析中，超过七成的常规业务逻辑都是这四种结构的排列组合：

| 关卡原型 | 高级语言结构 | CFG 图形拓扑特征 | 32 位 x86 典型指纹（原课视角） | 64 位 x86-64 典型指纹（现代视角） | 最优拆解策略 |
| :--- | :--- | :--- | :--- | :--- | :--- |
| **Phase 1** | 顺序执行 + 单次 `if` 字符串比对 | 线性有向无环图（DAG），单次分叉 | `push offset str` 后 `call strcmp` + `test eax, eax` | `lea rsi, [rip+off]` 后 `call strcmp@plt` + `test eax, eax` | 通过字符串 Xref 直接定位只读常量 |
| **Phase 2** | 栈数组 + `for`/`while` 递推循环 | 含明显**向上回边（Back Edge）**的闭环 | `[ebp-0x18+ebx*4]` 变址访问 + 归纳变量步进 | 游标指针 `add rax, 4` + `lea edx, [rdx+rdx*1+1]` | 先锁定首项与循环次数，再把循环体翻译成数学递推式 |
| **Phase 3** | 稠密 `switch/case` 多路分发 | “漏斗检查 → 扇形发散 → 出口汇合” | `cmp eax, N` + `ja default` + `jmp DWORD PTR [eax*4+tbl]` | `cmp` + `ja` + `movsxd rax, [rdx+rax*4]` + `add rax, rdx` + `notrack jmp rax` | 核对无符号上界后，任选一条易解 `case` 还原约束即可 |
| **Phase 4** | 直接递归辅助函数（如 `func4`） | 函数内部出现指向**自身首地址**的 `call` | 压栈传参 + `push ebx` 跨递归保存第一次返回值 | 寄存器传参 `edi` + 紧缩包裹早退 + `push r12/rbx` 暂存结果 | 找无 `call` 的 Base Case 与单层合并算式，写 5 行脚本反查 |

### 跨架构调用约定与栈帧结构总览

Day 1 贯穿始终的一条暗线，是准确辨别**调用约定（Calling Convention）**。下面先用表格对比 32 位经典约定与现代 64 位两大主流平台约定：

| 维度 | 32 位 `cdecl`（Linux/MSVC） | 32 位 `stdcall`（Win32 API） | 64 位 System V AMD64（Linux/macOS） | 64 位 Windows x64（MSVC） |
| :--- | :--- | :--- | :--- | :--- |
| **整型/指针入参** | 全部自右向左压栈 | 全部自右向左压栈 | `RDI, RSI, RDX, RCX, R8, R9`，超出入栈 | `RCX, RDX, R8, R9`，超出入栈 |
| **返回值寄存器** | `EAX`（64 位用 `EDX:EAX`） | `EAX` | `RAX`（128 位用 `RDX:RAX`） | `RAX` |
| **栈平衡责任方** | **调用者**（`add esp, N`） | **被调用者**（`ret N`） | 调用者维护 16 字节栈对齐 | 调用者维护对齐 + 预留 32 字节 Shadow Space |
| **被调用者保存寄存器** | `EBX, ESI, EDI, EBP` | `EBX, ESI, EDI, EBP` | `RBX, RBP, R12–R15` | `RBX, RBP, RDI, RSI, R12–R15` |

对比调用 `func(a, b, c)` 时，32 位 `cdecl` 与 64 位 System V AMD64 的栈帧和入参载体差异如下（高地址在上，栈向低地址增长）：

```text
   32 位 x86 (cdecl: 全栈传参)                  64 位 x86-64 (System V: 寄存器优先)
+-------------------------------+            +-----------------------------------------+
| [ebp + 0x10] 第 3 参数 c       |            | (a, b, c 分别存于 RDI, RSI, RDX 寄存器)  |
| [ebp + 0x0c] 第 2 参数 b       |            +-----------------------------------------+
| [ebp + 0x08] 第 1 参数 a       |            | [rbp + 0x08] 返回地址 (Saved RIP, 8B)    |
| [ebp + 0x04] 返回地址 (4B)     |            | [rbp + 0x00] 旧帧指针 (Saved RBP, 8B)    | <--- RBP
| [ebp + 0x00] 旧帧指针 (4B)     | <--- EBP   | [rbp - 0x08] 栈保护金丝雀 (Canary, 8B)   |
| [ebp - 0x04] 保存的 EBX / 局部 |            | [rbp - 0x10] 被调用者保存寄存器 / 局部   |
| [ebp - 0x18] 局部数组 arr[0..3]| <--- ESP   | [rbp - 0x20] 局部数组 arr[0..3] (16B)    | <--- RSP
+-------------------------------+            +-----------------------------------------+
```

> [!TIP]
> **逆向视角衔接**：在 IDA Pro 或 Ghidra 中阅读反编译伪代码时，若工具错误推断了参数个数或结构体指针，最快的修正方式永远是退回汇编视图对照上表：在 32 位程序里检查 `call` 之前有多少条 `push`（以及 `ret 0xC` 等带立即数返回）；在 64 位 Linux 程序里则检查 `call` 之前给 `RDI/RSI/RDX/RCX` 赋了哪些值。

## 三、Day 1 综合实战演练：四合一“微型拆弹”全闭环复现

为了把 Day 1 的四个关卡模型、答案文件重定向（P7）与动态调试技巧（P14）真正融会贯通，下面编写一个无害的本地教学程序 `day1_capstone_lab.c`。它在单个可执行文件中集成了 Day 1 的全部四大控制流结构，并通过统一陷阱函数 `trigger_trap` 模拟 Bomb Lab 机制。

### 1. 构建并编译四合一综合教学靶标

```c
/* day1_capstone_lab.c: 融合 OST Day 1 四大控制流模式的本地教学综合靶标 */
#include <stdio.h>
#include <stdlib.h>
#include <string.h>

/* 统一失败陷阱函数（等价于 Bomb Lab 的 explode_bomb） */
__attribute__((noinline))
static void trigger_trap(const char *stage) {
    printf("[TRAP] Verification failed at %s!\n", stage);
    exit(1);
}

/* Stage 1（Phase 1 原型）：线性控制流 + 字符串比对 */
__attribute__((noinline))
static void stage_1_string(const char *line) {
    if (strcmp(line, "RE_DAY1_OK") != 0) {
        trigger_trap("Stage 1");
    }
}

/* Stage 2（Phase 2 原型）：sscanf 辅助解析 + 栈数组 + 循环递推 */
__attribute__((noinline))
static void stage_2_loop(const char *line) {
    int arr[4] = {0};
    if (sscanf(line, "%d %d %d %d", &arr[0], &arr[1], &arr[2], &arr[3]) != 4) {
        trigger_trap("Stage 2 (format)");
    }
    if (arr[0] != 2) {
        trigger_trap("Stage 2 (seed)");
    }
    for (int i = 1; i < 4; i++) {
        if (arr[i] != arr[i - 1] * 2 + 1) {
            trigger_trap("Stage 2 (recurrence)");
        }
    }
}

/* Stage 3（Phase 3 原型）：稠密 switch/case 跳转表 + 多解校验 */
__attribute__((noinline))
static void stage_3_switch(const char *line) {
    int idx = -1;
    char ch = 0;
    char expected = 0;
    if (sscanf(line, "%d %c", &idx, &ch) != 2) {
        trigger_trap("Stage 3 (format)");
    }
    switch (idx) {
        case 0: expected = 'A'; break;
        case 1: expected = 'C'; break;
        case 2: expected = 'E'; break;
        case 3: expected = 'G'; break;
        case 4: expected = 'K'; break;
        case 5: expected = 'M'; break;
        default: trigger_trap("Stage 3 (range)");
    }
    if (ch != expected) {
        trigger_trap("Stage 3 (mismatch)");
    }
}

/* Stage 4 递归辅助函数（等价于 Phase 4 的 func4） */
__attribute__((noinline))
static int rec_calc(int n) {
    if (n <= 1) {
        return 1;
    }
    return rec_calc(n - 1) + 2 * rec_calc(n - 2);
}

/* Stage 4（Phase 4 原型）：输入范围守卫 + 递归返回值校验 */
__attribute__((noinline))
static void stage_4_recursion(const char *line) {
    int n = -1;
    if (sscanf(line, "%d", &n) != 1 || n < 0 || n > 12) {
        trigger_trap("Stage 4 (bounds)");
    }
    if (rec_calc(n) != 21) {
        trigger_trap("Stage 4 (result)");
    }
}

static void read_trimmed_line(char *buf, size_t cap) {
    if (!fgets(buf, (int)cap, stdin)) {
        trigger_trap("EOF");
    }
    buf[strcspn(buf, "\r\n")] = '\0';
}

int main(void) {
    char buf[128];
    read_trimmed_line(buf, sizeof(buf));
    stage_1_string(buf);
    puts("[OK] Stage 1 passed.");

    read_trimmed_line(buf, sizeof(buf));
    stage_2_loop(buf);
    puts("[OK] Stage 2 passed.");

    read_trimmed_line(buf, sizeof(buf));
    stage_3_switch(buf);
    puts("[OK] Stage 3 passed.");

    read_trimmed_line(buf, sizeof(buf));
    stage_4_recursion(buf);
    puts("[OK] Stage 4 passed. All Day-1 checks cleared!");
    return 0;
}
```

在 Linux 终端使用 `-O1` 编译（保留清晰控制流同时展现典型编译器习语如 `lea`、跳转表与紧缩包裹）：

```bash
# 编译带调试符号的教学样本（保留帧指针便于核对栈布局）
gcc -O1 -g -fno-omit-frame-pointer -o day1_capstone_lab day1_capstone_lab.c

# 第一步静态初筛：搜索可读字符串与陷阱线索
strings day1_capstone_lab | grep -E "RE_DAY1|TRAP|Stage"
```

### 2. 静态识别四大核心指纹（实测反汇编节选）

用 `objdump -d -M intel day1_capstone_lab` 抽取核心片段，对照上文速查表逐一核验：

```nasm
; --- [指纹 1: stage_1_string] 线性字符串比对 ---
1284: lea    rsi,[rip+0xdd4]              ; 加载 .rodata 中的 "RE_DAY1_OK"
128b: call   1100 <strcmp@plt>            ; 对比用户输入 (rdi) 与目标串 (rsi)
1290: test   eax,eax                      ; 返回值 eax == 0 表示匹配
1292: jne    1296 <stage_1_string+0x16>   ; 不等则跳转至 trigger_trap

; --- [指纹 2: stage_2_loop 核心循环] 游标遍历 + lea 算术 + 向上回边 ---
12ea: cmp    DWORD PTR [rbp-0x20],0x2     ; 校验首项 arr[0] == 2
12f0: lea    rax,[rbp-0x20]               ; 游标指针 rax = &arr[0]
12f4: lea    rcx,[rbp-0x14]               ; 终止边界 rcx = &arr[3]
12f8: mov    edx,DWORD PTR [rax]          ; 读取当前元素 arr[i-1]
12fa: lea    edx,[rdx+rdx*1+0x1]          ; 用 lea 单指令算出 arr[i-1] * 2 + 1
12fe: cmp    DWORD PTR [rax+0x4],edx      ; 比较下一元素 arr[i] 与预期值
1301: jne    1335 <stage_2_loop+0x93>     ; 不等触发陷阱
1303: add    rax,0x4                      ; 指针前移 4 字节（sizeof(int)）
1307: cmp    rax,rcx                      ; 检查是否到达末尾
130a: jne    12f8 <stage_2_loop+0x56>     ; 向上回边（Back Edge）构成循环！

; --- [指纹 3: stage_3_switch 核心分发] 无符号边界检查 + PIE 相对跳转表 ---
1381: cmp    DWORD PTR [rbp-0xc],0x5      ; 检查 idx 与最大 case 编号 5
1385: ja     13d7 <stage_3_switch+0x91>   ; 无符号大于（含负数补码）直达 default 陷阱
1387: mov    eax,DWORD PTR [rbp-0xc]      ; 取出合法 idx (0..5)
138a: lea    rdx,[rip+0xdc7]              ; 指向 .rodata 中的相对跳转表基址
1391: movsxd rax,DWORD PTR [rdx+rax*4]    ; 取出第 idx 项 32 位有符号偏移并符号扩展
1395: add    rax,rdx                      ; 跳转表基址 + 偏移 = case 代码入口
1398: notrack jmp rax                     ; 间接跳转至对应 case（如 case 3 加载 0x47='G'）

; --- [指纹 4: rec_calc] 紧缩包裹早退 + 被调用者保存寄存器 + 两次自调用 ---
1229: mov    eax,0x1                      ; 预设基线返回值 1
122e: cmp    edi,0x1                      ; 检查 n <= 1 是否命中 Base Case
1231: jle    1258 <rec_calc+0x2f>         ; 若命中，直接跳转至末尾 ret（免去压栈开帧）
1237: push   r12                          ; 保存 callee-saved 寄存器 r12（存首次递归结果）
1239: push   rbx                          ; 保存 callee-saved 寄存器 rbx（存当前参数 n）
123a: mov    ebx,edi                      ; rbx = n
123c: lea    edi,[rdi-0x1]                ; 构造第一次递归入参 n - 1
123f: call   1229 <rec_calc>              ; 自调用 rec_calc(n - 1)
1244: mov    r12d,eax                     ; 把返回值暂存到 r12d，防止下次 call 覆写 eax
1247: lea    edi,[rbx-0x2]                ; 构造第二次递归入参 n - 2
124a: call   1229 <rec_calc>              ; 自调用 rec_calc(n - 2)
124f: lea    eax,[r12+rax*2]              ; 一条指令算出 rec_calc(n-1) + 2*rec_calc(n-2)
```

按照上述静态推导，四关输入答案依次为：
- Stage 1：`RE_DAY1_OK`
- Stage 2：首项 `2`，递推 $a_i = 2 a_{i-1} + 1$，依次得到 `2 5 11 23`
- Stage 3：多解关卡，任选 `case 3` 对应 `0x47`（ASCII `'G'`），即 `3 G`
- Stage 4：递推 $f(0)=1, f(1)=1, f(2)=3, f(3)=5, f(4)=11, f(5)=21$，故 `n = 5`

### 3. 答案文件自动化 + GDB 保底断点动态实证

按照 P7（Creating the Bomb Lab Answers File）与 P14（Debugging）的协同工作流，将答案写入 `answers.txt`，并在 GDB 中先对陷阱函数下断、同时对 `rec_calc` 设条件断点验证返回值：

```bash
# 固化四关答案文件，支持重复回归测试
cat << 'EOF' > answers.txt
RE_DAY1_OK
2 5 11 23
3 G
5
EOF

# 使用 GDB 批处理验证：保底拦截 trigger_trap，并用条件断点核验 rec_calc(5) 返回值
gdb -q -batch \
  -ex "set disassembly-flavor intel" \
  -ex "b trigger_trap" \
  -ex "b rec_calc if n == 5" \
  -ex "run < answers.txt" \
  -ex "bt 3" \
  -ex "finish" \
  -ex "continue" \
  ./day1_capstone_lab
```

实测调试输出如下：

```text
Breakpoint 1 at 0x1259: file day1_capstone_lab.c, line 8.
Breakpoint 2 at 0x1229: file day1_capstone_lab.c, line 64.
[OK] Stage 1 passed.
[OK] Stage 2 passed.
[OK] Stage 3 passed.

Breakpoint 2, rec_calc (n=5) at day1_capstone_lab.c:64
64          if (n <= 1) {
#0  rec_calc (n=5) at day1_capstone_lab.c:64
#1  0x0000555555555442 in stage_4_recursion (line=line@entry=0x7fffffffd5e0 "5") at day1_capstone_lab.c:77
#2  0x0000555555555556 in main () at day1_capstone_lab.c:104
0x0000555555555442 in stage_4_recursion (line=line@entry=0x7fffffffd5e0 "5") at day1_capstone_lab.c:77
77          if (rec_calc(n) != 21) {
Value returned is $1 = 21
[OK] Stage 4 passed. All Day-1 checks cleared!
[Inferior 1 (process 57982) exited normally]
```

可以看到：`Breakpoint 1 (trigger_trap)` 全程未触发，`Breakpoint 2` 精准停在 `rec_calc(5)` 入口，`finish` 一步跑完递归并确认 `$1 = 21`，最后全关通过。

> [!TIP]
> **逆向视角衔接**：留意 `stage_2_loop` 和 `stage_3_switch` 开头编译器自动插入的 `mov rax, QWORD PTR fs:0x28` 与函数尾部的 `__stack_chk_fail@plt` 检查——这就是现代 Linux 默认开启的 **Stack Canary（栈金丝雀）**安全缓解机制。而在 `stage_3_switch` 中出现的 `notrack jmp rax` 则是 **Intel CET（控制流强制技术）**的间接跳转防护标记。读汇编时识别出这些安全保护桩代码，能帮你瞬间将其与真正业务逻辑剥离，同时培养对二进制安全加固的敏锐度。

## 四、Day 1 能力自检清单与避坑指南

在迈入 Day 2（复杂位运算查表、结构体链表与 C++ 逆向）之前，建议用下面 5 项标准做一次诚实的自我验收：

| 自检维度 | 合格达标表现 | 若尚未达标，优先回补 |
| :--- | :--- | :--- |
| **方法论纪律** | 拿到未知 ELF/PE 能自觉按“初筛 → 锚点 → CFG 剪枝 → 标注 → 验证”推进 | 回看 [第 4 课 Basic RE Algorithm](./04-2013-day1-p4-intro-to-reing-software-a-basic-re-algorithm.md) |
| **数组与循环** | 看到 `[reg+idx*4]` 或指针 `+4` 配合向上跳转边，能立刻还原数组元素类型与循环次数 | 回看 [第 8–9 课 Phase 2](./08-2013-day1-p8-intro-to-reing-software-phase-2-introduction.md) |
| **跳转表与符号性** | 能分清 `ja`（无符号）与 `jg`（有符号），能手工换算 `.rodata` 跳转表项 | 回看 [第 10–11 课 Phase 3](./10-2013-day1-p10-intro-to-reing-software-phase-3-introduction.md) |
| **递归抽象能力** | 能通过无 `call` 分支定位 Base Case，用数学递推式替代人脑展开栈帧 | 回看 [第 12–13 课 Phase 4](./12-2013-day1-p12-intro-to-reing-software-phase-4-introduction.md) |
| **动态调试素养** | 会设保底陷阱断点、条件断点与硬件观察点，遇到库函数果断按 `ni`/`F8` 步过 | 回看 [第 14 课 Debugging](./14-2013-day1-p14-intro-to-reing-software-debugging.md) |

> [!WARNING]
> **常见坑点与避坑指南**：
> 1. **切忌把反编译器伪代码当成绝对真理**：Ghidra / Hex-Rays 经常在优化后的二进制上误判变量有无符号或合并临时变量；凡是涉及边界比较（`ja` vs `jg`）与栈偏移计算，务必切回汇编窗口核对真实指令。
> 2. **动态调试前忘设保底断点**：测试带破坏性分支或扣分机制的靶标时，第一条调试命令永远是给陷阱函数或关键 `exit` 调用下断；同时切记未知来源样本必须在断网、带快照的隔离虚拟机中分析。
> 3. **混淆 32 位与 64 位传参规则**：跟着 2013 原课看惯了 `push` 传参后，切换到本地 64 位 GCC 样本时常会在栈上苦找参数却一无所获——请第一时间查看 `RDI/RSI/RDX/RCX`（Linux）或 `RCX/RDX/R8/R9`（Windows）。

## 课后动手小练习

### 练习 1：快速识别未见过的函数骨架

假设你在去符号（Stripped）二进制的某个函数中看到以下三个特征同时出现：① `cmp DWORD PTR [rbp-0x10], 0x7` 紧跟 `ja`；② `lea rdx, [rip+0x...]` 指向 `.rodata`；③ 末尾出现 `notrack jmp rax`。请判断该函数的核心高级语言结构，并说明为什么这里用 `ja` 而不是 `jg`？

<details><summary>点击查看参考答案与解析</summary>

该函数大概率包含一个具有 **8 个稠密分支（`case 0` 到 `case 7`）的 `switch/case` 跳转表结构**。

之所以编译器选择无符号大于跳转 **`ja`（Jump if Above）**而非有符号 `jg`，是因为负数在 32 位补码表示下最高位为 `1`，当作无符号数解读时会变成大于 `0x7fffffff` 的极大正数。因此一条 `cmp idx, 7` 配合 `ja default` 就能**一次性同时拦截 `idx < 0` 和 `idx > 7` 两种越界情况**，省去一次多余比较。

</details>

### 练习 2：改造 `day1_capstone_lab.c` 验证 `trigger_trap` 保底断点

请将本文 `answers.txt` 中的第 2 行改为错误的数列 `2 5 11 99`，在 GDB 中运行 `b trigger_trap` 与 `run < answers.txt`，当程序停在 `trigger_trap` 入口时，用什么 GDB 命令可以立刻查看是哪一个阶段触发了陷阱？

<details><summary>点击查看参考答案与解析</summary>

在 64 位 Linux（System V AMD64）中，`trigger_trap(const char *stage)` 的第一个字符串参数位于 **`$rdi`** 寄存器，同时调用栈记录了触发源函数。因此在 GDB 命中 `trigger_trap` 断点后，执行以下两条命令即可一秒定位原因：

```gdb
x/s $rdi
bt 3
```

- `x/s $rdi` 会直接打印出 `"Stage 2 (recurrence)"`，表明死在 Stage 2 的递推校验分支；
- `bt 3` 会打印出调用链 `#0 trigger_trap ← #1 stage_2_loop ← #2 main`，直接标出精确的返回偏移。

</details>

### 练习 3：从 `rec_calc` 反汇编中理解寄存器保存策略

回顾 `rec_calc` 的反汇编片段：`1237: push r12` 与 `1239: push rbx`。为什么编译器不能把第一次 `call rec_calc` 的结果留在 `eax` 或 `ecx` 中，而必须先压栈保存并占用 `r12d` 和 `ebx`？

<details><summary>点击查看参考答案与解析</summary>

根据 System V AMD64 调用约定，`RAX`、`RCX`、`RDX`、`RDI`、`RSI` 等属于**调用者保存（Caller-Saved / 易失）寄存器**。当执行第二次 `call rec_calc` 时，被调函数会自由改写 `EAX`（用于返回第二次结果）和 `EDI`（用于传参 `n-2`）。

如果把原始 `n` 或第一次调用的返回值放在易失寄存器中，第二次 `call` 返回后它们早已丢失。因此编译器将其存入**被调用者保存（Callee-Saved）寄存器 `RBX` 与 `R12`**，并在函数序言/尾声中成对 `push`/`pop`，确保外层调用者的寄存器现场不被破坏且跨递归调用的状态完好无损。

</details>

<!-- NEXT_STEP_NAV_START -->
---

> ⬅️ 上一课：[动态调试核心原理与逆向协同实践](./14-2013-day1-p14-intro-to-reing-software-debugging.md) ｜ 📖 [本课目录](./README.md) ｜ ➡️ 下一课：[Day 2 晨间热身与进阶复盘：编译器产物陷阱、优化汇编冷读与数据结构过渡](./16-2013-day2-p1-intro-to-reing-software-day-1-review-2.md)
