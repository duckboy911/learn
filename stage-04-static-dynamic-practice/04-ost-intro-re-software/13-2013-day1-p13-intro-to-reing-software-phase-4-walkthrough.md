# Bomb Lab 第四关复盘：递归函数的汇编识别与栈帧分析（2013 Day1 P13: Intro to REing Software - Phase 4 Walkthrough）

> 📍 **当前位置**：[首页](../../README.md) › [🧭 通关向导](../../LEARNING-PATH.md) › [阶段 4](../README.md) › [4.4 经典软件逆向方法论（OST 2013）](./README.md) › 第 13 / 24 课

> | 项目 | 内容 |
> | :--- | :--- |
> | **所属阶段** | [阶段 4：系统化静态/动态分析 + Windows PE/x64dbg 过渡 + 刷题通关](../README.md) |
> | **所属课程** | [4.4 OST — Intro Reverse Engineering Software](./README.md)（第 13 / 24 课） |
> | **原视频 / 课程直达链接** | [2013 Day1 P13: Intro to REing Software - Phase 4 Walkthrough](https://www.youtube.com/watch?v=vWPkcu8H-UI&list=PLUFkSN0XLZ-nXcDG89jS9iqKBnNHmz7Qw&index=13)（YouTube · OpenSecurityTraining2，14:08） |
> | **时长 / 章节范围** | 14:08（Day 1 第 13 讲：Bomb Lab Phase 4 静态拆解与复盘） |
> | **前置知识** | Intel x86 函数调用与栈帧基础（`EBP`/`ESP`/`EAX`）、`cdecl` 调用约定、第 12 课 Phase 4 引导内容 |
> | **资料溯源与严谨度标注** | 基于本集原视频元数据与对应核心逆向技术原理编写，原样本逐帧细节与偏移请对照原视频；本文采用完全原创、无害且可本地复现的完整等价教学靶标 `phase4_walkthrough_lab.c`（包含 `sscanf` 参数解析、上下界守卫、双参双分支递归 `func4`、目标返回值比对、`explode_bomb` 与 `answers.txt` 读取），文中全部 32 位 x86 / 64 位 x86-64 反汇编、Python 递推逆推脚本与 GDB 条件断点/栈回溯输出均在 Ubuntu 24.04（GCC 13.3 + `objdump` 2.42 + GDB 15.0）实测验证，不捏造原样本内存偏移或通关口令 |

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

## 二、搭建本地等价教学靶标：完整 `phase_4` + `func4` 与双架构编译

在第 12 课前导中，我们只预习了孤立的单参递推 `rec_eval`。而在真正的 Phase 4 Walkthrough 实战中，外层关卡函数 `phase_4` 与递归辅助函数 `func4` 是紧密耦合的整体：外层负责解析用户输入、施加边界守卫并校验最终返回值，内层负责在多层嵌套栈帧中跨 `call` 保存参数与中间结果。

下面构建一套与 OST 2013 Bomb Lab 结构高度同构、同时支持 `answers.txt` 文件输入与标准输入的本地等价靶标 `phase4_walkthrough_lab.c`。沿用本课程的 `#ifndef ONLY_CORE` 单文件双编技巧，你可以在同一台 64 位 Linux 主机上，既编出**经典 32 位 x86 `cdecl` 目标文件**（直接还原 OST 2013 原课汇编视图），又编出**现代 64 位 x86-64 可执行文件**用于 GDB 实战拆弹。

### 1. 本地等价靶标源码（`phase4_walkthrough_lab.c`）

```c
/* phase4_walkthrough_lab.c: 本地等价教学版 Bomb Lab Phase 4（外层守卫 + 双参双分支递归） */
#ifndef ONLY_CORE
#include <stdio.h>
#include <stdlib.h>
#include <string.h>
#endif

#ifdef ONLY_CORE
extern int sscanf(const char *str, const char *format, ...);
extern void explode_bomb(void);
#else
__attribute__((noinline))
void explode_bomb(void) {
    puts("\nBOOM!!! The bomb has blown up (simulation).");
    exit(1);
}
#endif

/* 核心递归辅助函数：带基础偏置的双分支递推（禁止内联以保留真实调用栈） */
__attribute__((noinline))
int func4(int n, int base) {
    if (n <= 1) {
        return base;
    }
    int left = func4(n - 1, base);
    int right = func4(n - 2, base);
    return left + right + 1;
}

/* 核心关卡函数：sscanf 双参数解析 -> 上下界守卫 -> 递归调用 -> 返回值比对 */
__attribute__((noinline))
void phase_4(const char *input) {
    int n = 0;
    int base = 0;

    if (sscanf(input, "%d %d", &n, &base) != 2) {
        explode_bomb();
    }
    if (n < 1 || n > 12) {
        explode_bomb();
    }
    if (base < 2 || base > 5) {
        explode_bomb();
    }
    if (func4(n, base) != 0x53) { /* 目标返回值：0x53 (十进制 83) */
        explode_bomb();
    }
}

#ifndef ONLY_CORE
int main(int argc, char *argv[]) {
    FILE *fp = stdin;
    char line[128];

    if (argc == 2) {
        fp = fopen(argv[1], "r");
        if (!fp) {
            perror("fopen");
            return 1;
        }
    } else {
        printf("Enter Phase 4 answer (two integers): ");
    }

    if (!fgets(line, sizeof(line), fp)) {
        if (fp != stdin) fclose(fp);
        explode_bomb();
    }
    if (fp != stdin) {
        fclose(fp);
    }

    phase_4(line);
    puts("Phase 4 defused! Halfway there.");
    return 0;
}
#endif
```

### 2. 双架构编译与反汇编提取命令

```bash
# 1. 编译经典 32 位 x86 cdecl 目标文件（无 PIC、无 Canary、保留 EBP 栈帧，还原 OST 2013 原课视角）
gcc -m32 -DONLY_CORE -O1 -fno-pic -fno-stack-protector -fno-omit-frame-pointer \
    -c phase4_walkthrough_lab.c -o phase4_32.o

# 2. 编译现代 64 位 x86-64 可执行文件（开启 PIE、Stack Canary 与调试信息，用于 GDB 通关验证）
gcc -O1 -fno-omit-frame-pointer -fstack-protector-strong -g \
    phase4_walkthrough_lab.c -o phase4_64

# 3. 分别提取 32 位与 64 位的 phase_4 / func4 反汇编及只读格式字符串节
objdump -dr -M intel --disassemble=phase_4 phase4_32.o
objdump -dr -M intel --disassemble=func4 phase4_32.o
objdump -s -j .rodata.str1.1 phase4_32.o
objdump -d -M intel --disassemble=phase_4 phase4_64
objdump -d -M intel --disassemble=func4 phase4_64
```

## 三、逐基本块精读 32 位 x86 汇编：完整复现 OST 2013 拆弹 Walkthrough

现在请暂时“忘掉”上面的 C 源码，模拟真实拆弹现场：你手里只有刚反汇编出来的 32 位 `phase_4` 与 `func4`。遵循 **“先外层契约、再内层递推”** 的黄金顺序，逐基本块完成完整破译。

### 1. 拆解外层 `phase_4`（五大基本块）

下面是 Ubuntu 24.04（GCC 13.3）编译 `phase4_32.o` 实测提取的 `phase_4` 完整 32 位 `cdecl` 汇编：

```asm
00000041 <phase_4>:
; ==================== [块 1] 建立栈帧与 sscanf 参数解析 ====================
  41: 55                    push   ebp                      ; 建立 32 位栈帧
  42: 89 e5                 mov    ebp,esp
  44: 83 ec 18              sub    esp,0x18                 ; 分配局部变量与栈对齐空间
  47: c7 45 f4 00 00 00 00  mov    DWORD PTR [ebp-0xc],0x0  ; 局部变量 var_1 (n) = 0
  4e: c7 45 f0 00 00 00 00  mov    DWORD PTR [ebp-0x10],0x0 ; 局部变量 var_2 (base) = 0
  55: 8d 45 f0              lea    eax,[ebp-0x10]           ; 取第 2 个输出变量地址 &base
  58: 50                    push   eax                      ; cdecl 自右向左压栈：第 4 参数 &base
  59: 8d 45 f4              lea    eax,[ebp-0xc]            ; 取第 1 个输出变量地址 &n
  5c: 50                    push   eax                      ; 第 3 参数 &n
  5d: 68 00 00 00 00        push   0x0                      ; 第 2 参数格式串（见 .rodata.str1.1 -> "%d %d"）
                            5e: R_386_32 .rodata.str1.1
  62: ff 75 08              push   DWORD PTR [ebp+0x8]      ; 第 1 参数 input 字符串指针
  65: e8 fc ff ff ff        call   66 <phase_4+0x25>        ; 调用 sscanf(input, "%d %d", &n, &base)
                            66: R_386_PC32 sscanf
  6a: 83 c4 10              add    esp,0x10                 ; cdecl 调用者清理 4 * 4 = 16 字节参数
  6d: 83 f8 02              cmp    eax,0x2                  ; 守卫 1：必须恰好成功解析 2 个整数
  70: 75 2e                 jne    a0 <phase_4+0x5f>        ; 否则跳向 0xa0 引爆炸弹

; ==================== [块 2] 无符号折叠范围守卫（n 与 base 上下界） ====================
  72: 8b 45 f4              mov    eax,DWORD PTR [ebp-0xc]  ; 读取第 1 个整数 n
  75: 83 e8 01              sub    eax,0x1                  ; 计算 (unsigned)(n - 1)
  78: 83 f8 0b              cmp    eax,0xb                  ; 比较 (unsigned)(n - 1) 与 11 (0xb)
  7b: 77 2a                 ja     a7 <phase_4+0x66>        ; 无符号大于 11 -> 拦截 n <= 0 和 n > 12！
  7d: 8b 45 f0              mov    eax,DWORD PTR [ebp-0x10] ; 读取第 2 个整数 base
  80: 83 e8 02              sub    eax,0x2                  ; 计算 (unsigned)(base - 2)
  83: 83 f8 03              cmp    eax,0x3                  ; 比较 (unsigned)(base - 2) 与 3
  86: 77 26                 ja     ae <phase_4+0x6d>        ; 无符号大于 3 -> 拦截 base < 2 和 base > 5！

; ==================== [块 3] 压参调用递归辅助函数 func4 ====================
  88: 83 ec 08              sub    esp,0x8                  ; 16 字节栈对齐填充
  8b: ff 75 f0              push   DWORD PTR [ebp-0x10]     ; cdecl 自右向左压栈：第 2 参数 base
  8e: ff 75 f4              push   DWORD PTR [ebp-0xc]      ; 第 1 参数 n
  91: e8 fc ff ff ff        call   92 <phase_4+0x51>        ; 调用 func4(n, base)
                            92: R_386_PC32 func4
  96: 83 c4 10              add    esp,0x10                 ; 调用者平衡栈指针

; ==================== [块 4] 目标返回值比对与正常出口 ====================
  99: 83 f8 53              cmp    eax,0x53                 ; 守卫 4：返回值必须等于 0x53 (十进制 83)
  9c: 75 17                 jne    b5 <phase_4+0x74>        ; 不相等 -> 跳向 0xb5 引爆炸弹
  9e: c9                    leave                           ; 拆弹成功！恢复栈帧
  9f: c3                    ret                             ; 返回 main

; ==================== [块 5] 失败汇聚块（explode_bomb） ====================
  a0: e8 fc ff ff ff        call   a1 <phase_4+0x60>        ; R_386_PC32 explode_bomb (参数个数错)
  a5: eb cb                 jmp    72 <phase_4+0x31>
  a7: e8 fc ff ff ff        call   a8 <phase_4+0x67>        ; R_386_PC32 explode_bomb (n 越界)
  ac: eb cf                 jmp    7d <phase_4+0x3c>
  ae: e8 fc ff ff ff        call   af <phase_4+0x6e>        ; R_386_PC32 explode_bomb (base 越界)
  b3: eb d3                 jmp    88 <phase_4+0x47>
  b5: e8 fc ff ff ff        call   b6 <phase_4+0x75>        ; R_386_PC32 explode_bomb (返回值不匹配)
  ba: eb e2                 jmp    9e <phase_4+0x5d>
```

查看只读数据节 `.rodata.str1.1` 的实测转储，立即坐实格式字符串：

```text
Contents of section .rodata.str1.1:
 0000 25642025 6400                        %d %d.
```

> [!TIP]
> **逆向高频编译器惯用手法——无符号减法范围折叠（Unsigned Range Check Idiom）**：
> 观察 `0x75`–`0x7b` 的三条指令：`sub eax, 0x1; cmp eax, 0xb; ja explode_bomb`。原代码明明写了两个条件 `n < 1 || n > 12`，为什么汇编只剩一次比较？
> 因为 `ja`（Jump if Above）是**无符号比较跳转**：当 `n <= 0` 时，`n - 1` 会发生二进制补码下溢回绕成极大无符号数（如 `0 - 1 = 0xffffffff`），自然**无符号大于 `0xb`**；当 `n > 12` 时，`n - 1 >= 12 > 11 (0xb)`，同样触发 `ja`！只有满足 $1 \le n \le 12$ 时，`(unsigned)(n - 1)` 才落在 `0..11` 之间。同理，`sub eax, 0x2; cmp eax, 0x3; ja` 精准编码了 $2 \le \text{base} \le 5$！

至此，仅用 30 秒我们就从外层 `phase_4` 提取出完整的**输入与目标契约**：
- 输入格式：`"%d %d"` 两个整数 `(n, base)`；
- 合法输入域：$1 \le n \le 12$ 且 $2 \le \text{base} \le 5$；
- 过关条件：`func4(n, base) == 0x53`（十进制 `83`）。

### 2. 逐基本块精读 32 位递归核心 `func4`

接下来把全部注意力集中到递归辅助函数 `func4`（`phase4_32.o` 实测反汇编）：

```asm
00000000 <func4>:
; ==================== [块 A] 序言与三枚 callee-saved 寄存器保护 ====================
   0: 55                    push   ebp                      ; 保存旧帧指针
   1: 89 e5                 mov    ebp,esp                  ; 建立本层递归栈帧
   3: 57                    push   edi                      ; 保存调用者 EDI（本层用于跨 call 存 base）
   4: 56                    push   esi                      ; 保存调用者 ESI（本层用于跨 call 存 left 结果）
   5: 53                    push   ebx                      ; 保存调用者 EBX（本层用于跨 call 存 n）
   6: 83 ec 0c              sub    esp,0xc                  ; 维持 16 字节栈对齐
   9: 8b 5d 08              mov    ebx,DWORD PTR [ebp+0x8]  ; EBX = 第 1 参数 n
   c: 8b 7d 0c              mov    edi,DWORD PTR [ebp+0xc]  ; EDI = 第 2 参数 base

; ==================== [块 B] 基准条件（Base Case）判定 ====================
   f: 89 f8                 mov    eax,edi                  ; 预置返回值 EAX = base
  11: 83 fb 01              cmp    ebx,0x1                  ; 比较 n 与 1
  14: 7e 23                 jle    39 <func4+0x39>          ; 若 n <= 1，跳往尾声直接返回 base！

; ==================== [块 C] 第 1 次自调用：left = func4(n - 1, base) ====================
  16: 83 ec 08              sub    esp,0x8                  ; 对齐填充
  19: 57                    push   edi                      ; 第 2 参数 = base
  1a: 8d 43 ff              lea    eax,[ebx-0x1]            ; 计算 n - 1
  1d: 50                    push   eax                      ; 第 1 参数 = n - 1
  1e: e8 fc ff ff ff        call   1f <func4+0x1f>          ; 自调用 func4(n - 1, base)
                            1f: R_386_PC32 func4
  23: 83 c4 08              add    esp,0x8                  ; 弹出第 1 次调用的 8 字节实参，保留 0x16 处的 8 字节对齐区供第 2 次复用
  26: 89 c6                 mov    esi,eax                  ; 关键！立刻把易失的 EAX 转存到 ESI (left)

; ==================== [块 D] 第 2 次自调用与结果合并 ====================
  28: 57                    push   edi                      ; 第 2 参数 = base（EDI 跨第 1 次 call 完好无损）
  29: 83 eb 02              sub    ebx,0x2                  ; EBX = n - 2（EBX 同样跨 call 完好无损）
  2c: 53                    push   ebx                      ; 第 1 参数 = n - 2
  2d: e8 fc ff ff ff        call   2e <func4+0x2e>          ; 自调用 func4(n - 2, base)
                            2e: R_386_PC32 func4
  32: 83 c4 10              add    esp,0x10                 ; 一次性回收第 2 次调用的 8 字节实参与复用的 8 字节对齐区
  35: 8d 44 06 01           lea    eax,[esi+eax*1+0x1]      ; 核心合成：EAX = left (ESI) + right (EAX) + 1！

; ==================== [块 E] 尾声恢复上下文并 ret ====================
  39: 8d 65 f4              lea    esp,[ebp-0xc]            ; 跳过对齐区，令 ESP 指回 Saved EBX
  3c: 5b                    pop    ebx                      ; 恢复外层 EBX
  3d: 5e                    pop    esi                      ; 恢复外层 ESI
  3e: 5f                    pop    edi                      ; 恢复外层 EDI
  3f: 5d                    pop    ebp                      ; 恢复外层 EBP
  40: c3                    ret                             ; 弹出返回地址回溯上一层
```

为什么递归函数每层都使用完全相同的物理寄存器 `EBX`/`ESI`/`EDI`，却绝不会覆盖外层尚未算完的 `n`、`base` 和 `left`？画出 32 位 `func4` 的**嵌套栈帧快照图**就一目了然：

```text
高地址 (Higher Addresses)
+-----------------------------------------------------------------+
| 外层调用者 phase_4 压入的实参与返回地址                           |
|   [ebp_1 + 0x0c]  实参 base = 3                                  |
|   [ebp_1 + 0x08]  实参 n    = 7                                  |
|   [ebp_1 + 0x04]  返回地址 -> phase_4+0x55 (0x96)                |
+-----------------------------------------------------------------+
|   [ebp_1 + 0x00]  Saved EBP_0 (phase_4 帧指针)                   | <--- 第 1 层 EBP_1 (func4(7, 3))
|   [ebp_1 - 0x04]  Saved EDI (外层值)                             |
|   [ebp_1 - 0x08]  Saved ESI (外层值)                             |
|   [ebp_1 - 0x0c]  Saved EBX (外层值)                             |
|   [ebp_1 - 0x18]  12 字节栈对齐区 (6: sub esp, 0xc)              |
|   [ebp_1 - 0x20]  8 字节栈对齐区  (16: sub esp, 0x8)             |
|   [ebp_1 - 0x24]  第 1 次子调用实参 base = 3                     |
|   [ebp_1 - 0x28]  第 1 次子调用实参 n    = 6                     |
|   [ebp_1 - 0x2c]  返回地址 -> func4+0x23 (0x23)                  |
+-----------------------------------------------------------------+
|   [ebp_1 - 0x30]  Saved EBP_1 (第 1 层帧指针)                    | <--- 第 2 层 EBP_2 = EBP_1 - 0x30 (func4(6, 3)，帧差 0x30 满足 16B 对齐)
|   [ebp_2 - 0x04]  Saved EDI (=3)                                |
|   [ebp_2 - 0x08]  Saved ESI (第 1 层旧值)                        |
|   [ebp_2 - 0x0c]  Saved EBX (=7，保护着上一层的 n!)               |
|   ... 逐层向低地址继续延伸，直至 n=1 命中 Base Case ...           |
+-----------------------------------------------------------------+ <--- ESP (低地址增长方向)
```

把块 B、C、D 翻译成数学递推模型，整座“递归迷宫”瞬间坍缩成 2 行公式：
- **Base Case**：当 $n \le 1$ 时，$\text{func4}(n, \text{base}) = \text{base}$；
- **Recursive Step**：当 $n > 1$ 时，$\text{func4}(n, \text{base}) = \text{func4}(n - 1, \text{base}) + \text{func4}(n - 2, \text{base}) + 1$。

## 四、现代 64 位 x86-64 对照、Python 反推与 GDB 闭环通关

### 1. 现代 64 位 x86-64（PIE + Stack Canary + Shrink-Wrapping）实测对照

在同一台 Ubuntu 24.04 主机上反汇编 `phase4_64`，对照观察 64 位 System V AMD64 编译器的四大现代特征：

```asm
0000000000001267 <func4>:
    1267: f3 0f 1e fa             endbr64                    ; [现代特征 1] Intel CET 间接跳转着陆保护
    126b: 89 f0                   mov    eax,esi             ; 第 2 参数 base 直接来自 ESI，预置为返回值
    126d: 83 ff 01                cmp    edi,0x1             ; 第 1 参数 n 直接来自 EDI
    1270: 7e 38                   jle    12aa <func4+0x43>   ; [现代特征 2] 紧缩包裹：Base Case 零压栈直接 ret!
    1272: 55                      push   rbp                 ; 只有真正进入递推分支才建立栈帧并保护寄存器
    1273: 48 89 e5                mov    rbp,rsp
    1276: 41 55                   push   r13                 ; R13D 跨 call 保存 left
    1278: 41 54                   push   r12                 ; R12D 跨 call 保存 base
    127a: 53                      push   rbx                 ; EBX  跨 call 保存 n
    127b: 48 83 ec 08             sub    rsp,0x8             ; 维持 16 字节栈对齐（本层总栈帧开销 0x30 = 48 字节）
    127f: 89 fb                   mov    ebx,edi
    1281: 41 89 f4                mov    r12d,esi
    1284: 8d 7f ff                lea    edi,[rdi-0x1]       ; 第 1 参数 = n - 1（ESI 仍为 base，免重装！）
    1287: e8 db ff ff ff          call   1267 <func4>        ; 第 1 次自调用 func4(n - 1, base)
    128c: 41 89 c5                mov    r13d,eax            ; R13D = left
    128f: 8d 7b fe                lea    edi,[rbx-0x2]       ; 第 1 参数 = n - 2
    1292: 44 89 e6                mov    esi,r12d            ; 第 2 参数 = base
    1295: e8 cd ff ff ff          call   1267 <func4>        ; 第 2 次自调用 func4(n - 2, base)
    129a: 41 8d 44 05 01          lea    eax,[r13+rax*1+0x1] ; 返回值 = left + right + 1
    129f: 48 83 c4 08             add    rsp,0x8
    12a3: 5b                      pop    rbx
    12a4: 41 5c                   pop    r12
    12a6: 41 5d                   pop    r13
    12a8: 5d                      pop    rbp
    12a9: c3                      ret
    12aa: c3                      ret                        ; Base Case 极速裸返回出口

00000000000012ab <phase_4>:
    12ab: f3 0f 1e fa             endbr64
    12af: 55                      push   rbp
    12b0: 48 89 e5                mov    rbp,rsp
    12b3: 48 83 ec 10             sub    rsp,0x10
    12b7: 64 48 8b 04 25 28 00 00 00  mov rax,QWORD PTR fs:0x28 ; [现代特征 3] 读取 Stack Canary
    12c0: 48 89 45 f8             mov    QWORD PTR [rbp-0x8],rax
    12c4: 31 c0                   xor    eax,eax
    12c6: c7 45 f0 00 00 00 00    mov    DWORD PTR [rbp-0x10],0x0 ; n = 0
    12cd: c7 45 f4 00 00 00 00    mov    DWORD PTR [rbp-0xc],0x0  ; base = 0
    12d4: 48 8d 4d f4             lea    rcx,[rbp-0xc]       ; 第 4 参数 RCX = &base
    12d8: 48 8d 55 f0             lea    rdx,[rbp-0x10]      ; 第 3 参数 RDX = &n
    12dc: 48 8d 35 9d 0d 00 00    lea    rsi,[rip+0xd9d]     ; [现代特征 4] RIP 相对寻址加载 "%d %d"
    12e3: e8 28 fe ff ff          call   1110 <__isoc99_sscanf@plt>
    12e8: 83 f8 02                cmp    eax,0x2
    12eb: 75 31                   jne    131e <phase_4+0x73>
    12ed: 8b 7d f0                mov    edi,DWORD PTR [rbp-0x10] ; EDI = n
    12f0: 8d 47 ff                lea    eax,[rdi-0x1]       ; 无符号折叠检查 1 <= n <= 12
    12f3: 83 f8 0b                cmp    eax,0xb
    12f6: 77 2b                   ja     1323 <phase_4+0x78>
    12f8: 8b 75 f4                mov    esi,DWORD PTR [rbp-0xc]  ; ESI = base
    12fb: 8d 46 fe                lea    eax,[rsi-0x2]       ; 无符号折叠检查 2 <= base <= 5
    12fe: 83 f8 03                cmp    eax,0x3
    1301: 77 25                   ja     1328 <phase_4+0x7d>
    1303: e8 5f ff ff ff          call   1267 <func4>        ; 直接以 EDI=n, ESI=base 调用 func4
    1308: 83 f8 53                cmp    eax,0x53            ; 比对返回值是否等于 0x53 (83)
    130b: 75 20                   jne    132d <phase_4+0x82>
    130d: 48 8b 45 f8             mov    rax,QWORD PTR [rbp-0x8]
    1311: 64 48 2b 04 25 28 00 00 00  sub rax,QWORD PTR fs:0x28 ; 校验 Stack Canary
    131a: 75 16                   jne    1332 <phase_4+0x87>
    131c: c9                      leave
    131d: c3                      ret
    131e: e8 26 ff ff ff          call   1249 <explode_bomb>
    1323: e8 21 ff ff ff          call   1249 <explode_bomb>
    1328: e8 1c ff ff ff          call   1249 <explode_bomb>
    132d: e8 17 ff ff ff          call   1249 <explode_bomb>
    1332: e8 b9 fd ff ff          call   10f0 <__stack_chk_fail@plt>
```

| 对比维度 | OST 2013 原课（32 位 x86 `cdecl`） | 现代 Linux x86-64（System V） | 现代 Windows x64 / Ghidra 视角 |
| :--- | :--- | :--- | :--- |
| **参数传递** | `push` 压栈，函数内从 `[ebp+8]`、`[ebp+0xc]` 读取 `n` 与 `base` | 直接经 `EDI`、`ESI` 传入，免去压栈指令 | 经 `ECX`、`EDX` 传入，调用者须预留 32 字节 Shadow Space |
| **跨调用寄存器** | 保存 `EBX`/`ESI`/`EDI`（全靠栈上备份） | 保存 `RBX`/`R12`/`R13` + 紧缩包裹（Base Case 免压栈） | `RBX`/`RBP`/`RSI`/`RDI`/`R12`–`R15` 均受保护 |
| **栈平衡与对齐** | `call` 后由调用者执行 `add esp, 0x10` | `call` 前维持 16 字节对齐，无需每次平栈 | 序言一次性开辟固定参数槽 |
| **反编译还原** | IDA Pro 中需先将局部栈槽重命名为 `n`/`base` | Ghidra 直接还原 `if (n <= 1) return base;` 与无符号范围守卫 | 留意把编译器插入的 `fs:0x28` / `__security_cookie` 折叠忽略 |

### 2. 递推值表与 Python 反推求解脚本

拿到外层契约（$1 \le n \le 12, \; 2 \le \text{base} \le 5, \; \text{target} = \text{0x53} = 83$）和 `func4` 递推式后，写 25 行 Python 脚本 `solve_phase4.py`（加上 `@lru_cache` 记忆化避免重复子问题爆炸），直接生成完整递推值表并找出全部合法解：

```python
#!/usr/bin/env python3
"""Phase 4 递归逆推脚本：根据逆向还原的递推式枚举合法输入域并命中目标返回值 0x53"""
from functools import lru_cache

@lru_cache(maxsize=None)
def func4(n: int, base: int) -> int:
    if n <= 1:
        return base
    return func4(n - 1, base) + func4(n - 2, base) + 1

TARGET = 0x53  # 十进制 83

print(f"{'n':>2} | " + " | ".join(f"base={b:>1}" for b in range(2, 6)))
print("-" * 38)
hits = []
for n in range(1, 13):
    row = []
    for b in range(2, 6):
        val = func4(n, b)
        mark = "*" if val == TARGET else " "
        row.append(f"{val:>5}{mark}")
        if val == TARGET:
            hits.append((n, b))
    print(f"{n:>2} | " + " | ".join(row))

print(f"\n[*] 目标返回值 0x{TARGET:x} ({TARGET}) 的全部合法解 (1<=n<=12, 2<=base<=5): {hits}")
```

实测运行输出（星号 `*` 标出唯一命中解）：

```text
 n | base=2 | base=3 | base=4 | base=5
--------------------------------------
 1 |     2  |     3  |     4  |     5 
 2 |     5  |     7  |     9  |    11 
 3 |     8  |    11  |    14  |    17 
 4 |    14  |    19  |    24  |    29 
 5 |    23  |    31  |    39  |    47 
 6 |    38  |    51  |    64  |    77 
 7 |    62  |    83* |   104  |   125 
 8 |   101  |   135  |   169  |   203 
 9 |   164  |   219  |   274  |   329 
10 |   266  |   355  |   444  |   533 
11 |   431  |   575  |   719  |   863 
12 |   698  |   931  |  1164  |  1397 

[*] 目标返回值 0x53 (83) 的全部合法解 (1<=n<=12, 2<=base<=5): [(7, 3)]
```

唯一合法解水落石出：**`7 3`**！

### 3. `answers.txt` + GDB 条件断点、栈回溯与通关验证闭环

在真实 Bomb Lab 实战中，把解出的口令写入 `answers.txt`，并**始终先在 GDB 中下好 `b explode_bomb` 保底断点**，既能防止误爆，又能顺便用**条件断点（`b func4 if $edi == 1`）**和 `bt` / `info frame` 亲眼验证静态推导的每一层栈帧和最终返回值！

#### 场景 A：写入 `answers.txt` 并用 GDB 透视最深层递归栈帧与最终返回值

```bash
# 将反推得到的唯一解写入 answers.txt 并先命令行直测
printf "7 3\n" > answers.txt
./phase4_64 answers.txt
# 输出：Phase 4 defused! Halfway there.

# 使用 GDB 批处理验证：保底断点 + 条件断点命中 Base Case + 查看调用栈/帧布局 + 核验返回 0x53
gdb -q -batch \
  -ex "set disassembly-flavor intel" \
  -ex "b explode_bomb" \
  -ex "b phase_4" \
  -ex "b func4 if \$edi == 1" \
  -ex "run answers.txt" \
  -ex "continue" \
  -ex "bt" \
  -ex "info registers rdi rsi rbx r12 r13 rbp rsp" \
  -ex "info frame" \
  -ex "frame 2" \
  -ex "info registers rbx r12" \
  -ex "delete 3" \
  -ex "b *phase_4+0x5d" \
  -ex "continue" \
  -ex "printf \"func4 return eax = 0x%x (%d)\\n\", \$eax, \$eax" \
  -ex "continue" \
  ./phase4_64
```

实测调试输出如下：

```text
Breakpoint 1 at 0x1249: file phase4_walkthrough_lab.c, line 13.
Breakpoint 2 at 0x12ab: file phase4_walkthrough_lab.c, line 32.
Breakpoint 3 at 0x1267: file phase4_walkthrough_lab.c, line 21.

Breakpoint 2, phase_4 (input=input@entry=0x7fffffffc690 "7 3\n") at phase4_walkthrough_lab.c:32
32      void phase_4(const char *input) {

Breakpoint 3, func4 (n=n@entry=1, base=base@entry=3) at phase4_walkthrough_lab.c:21
21      int func4(int n, int base) {
#0  func4 (n=n@entry=1, base=base@entry=3) at phase4_walkthrough_lab.c:21
#1  0x000055555555528c in func4 (n=n@entry=2, base=base@entry=3) at phase4_walkthrough_lab.c:25
#2  0x000055555555528c in func4 (n=n@entry=3, base=base@entry=3) at phase4_walkthrough_lab.c:25
#3  0x000055555555528c in func4 (n=n@entry=4, base=base@entry=3) at phase4_walkthrough_lab.c:25
#4  0x000055555555528c in func4 (n=n@entry=5, base=base@entry=3) at phase4_walkthrough_lab.c:25
#5  0x000055555555528c in func4 (n=n@entry=6, base=base@entry=3) at phase4_walkthrough_lab.c:25
#6  0x000055555555528c in func4 (n=7, base=3) at phase4_walkthrough_lab.c:25
#7  0x0000555555555308 in phase_4 (input=input@entry=0x7fffffffc690 "7 3\n") at phase4_walkthrough_lab.c:45
#8  0x00005555555553ae in main (argc=<optimized out>, argv=<optimized out>) at phase4_walkthrough_lab.c:73
rdi            0x1                 1
rsi            0x3                 3
rbx            0x2                 2
r12            0x3                 3
r13            0x0                 0
rbp            0x7fffffffc570      0x7fffffffc570
rsp            0x7fffffffc548      0x7fffffffc548
Stack level 0, frame at 0x7fffffffc550:
 rip = 0x555555555267 in func4 (phase4_walkthrough_lab.c:21); saved rip = 0x55555555528c
 called by frame at 0x7fffffffc580
 source language c.
 Arglist at 0x7fffffffc540, args: n=n@entry=1, base=base@entry=3
 Locals at 0x7fffffffc540, Previous frame's sp is 0x7fffffffc550
 Saved registers:
  rip at 0x7fffffffc548
#2  0x000055555555528c in func4 (n=n@entry=3, base=base@entry=3) at phase4_walkthrough_lab.c:25
25      int left = func4(n - 1, base);
rbx            0x3                 3
r12            0x3                 3
Breakpoint 4 at 0x555555555308: file phase4_walkthrough_lab.c, line 45.

Breakpoint 4, 0x0000555555555308 in phase_4 (input=input@entry=0x7fffffffc690 "7 3\n") at phase4_walkthrough_lab.c:45
45      if (func4(n, base) != 0x53) { /* 目标返回值：0x53 (十进制 83) */
func4 return eax = 0x53 (83)
Phase 4 defused! Halfway there.
[Inferior 1 (process 99598) exited normally]
```

这份 GDB 输出把递归栈帧的一切细节扒得干干净净：
1. **7 层最深左支调用栈**：`phase_4` 调用 `func4(7, 3)` 后，沿左支一路向下压栈 `7 -> 6 -> 5 -> 4 -> 3 -> 2 -> 1`，所有中间层（`#1`–`#6`）的返回地址都是 `0x55555555528c`（对应 `func4` 第 1 次自调用后紧跟的 `mov r13d, eax`）。
2. **每层精确消耗 48 字节（`0x30`）栈空间**：`info frame` 显示 `#0` 帧位于 `0x7fffffffc550`，调用者 `#1` 帧位于 `0x7fffffffc580`，差值恰好是 `0x30`（8 字节返回地址 + `push rbp/r13/r12/rbx` 共 32 字节 + `sub rsp, 0x8` 对齐 8 字节 = 48 字节）。
3. **跨层寄存器副本隔离**：切到 `frame 2`（`func4(3, 3)`）查看 `rbx` 与 `r12`，GDB 自动从栈上已保存的副本中还原出该层独享的 `n = 3, base = 3`。
4. **最终返回值精确核验**：删掉高频条件断点、放行到 `*phase_4+0x5d`（`0x12ab + 0x5d = 0x1308`，即 `cmp eax, 0x53` 所在处），读出 `eax = 0x53 (83)`，完美避开 `explode_bomb` 通关！

#### 场景 B：错误输入在 `explode_bomb` 处安全截停

```bash
printf "6 3\n" > wrong.txt
gdb -q -batch \
  -ex "set disassembly-flavor intel" \
  -ex "b explode_bomb" \
  -ex "run wrong.txt" \
  -ex "bt 3" \
  -ex "printf \"eax at explode_bomb = 0x%x (%d)\\n\", \$eax, \$eax" \
  ./phase4_64
```

实测输出：

```text
Breakpoint 1, explode_bomb () at phase4_walkthrough_lab.c:13
13      void explode_bomb(void) {
#0  explode_bomb () at phase4_walkthrough_lab.c:13
#1  0x0000555555555332 in phase_4 (input=input@entry=0x7fffffffc690 "6 3\n") at phase4_walkthrough_lab.c:46
#2  0x00005555555553ae in main (argc=<optimized out>, argv=<optimized out>) at phase4_walkthrough_lab.c:73
eax at explode_bomb = 0x33 (51)
```

输入 `"6 3"` 时 `func4(6, 3)` 返回 `0x33`（`51`），因不等于 `0x53` 被导向 `explode_bomb`，但由于我们提前布下了保底断点，程序在引爆前即刻被安全拦停。

## 五、递归逆向方法论总结与蓝队防御视角

回看整个 Phase 4 Walkthrough，拆解任何带校验逻辑的递归模块都可以固化为四步标准流水线：
1. **先抓外层契约**：从 `sscanf` 格式串、参数个数比较和无符号范围折叠（`sub + cmp + ja`）确定合法输入域，记录调用 `func4` 后的比对目标值。
2. **再找 Base Case**：先找不经过自调用 `call` 的最短 `ret` 出口，立刻确定递推起点。
3. **三看跨调用寄存器**：追踪 `EBX/ESI/EDI`（64 位 `RBX/R12–R15`）如何在多次自调用间保存原参数与中间返回值，写出单层递推公式。
4. **脚本反推 + GDB 闭环验证**：用带 `@lru_cache` 的 Python 脚本枚举合法输入域，写入 `answers.txt` 后在 GDB 中以 `b explode_bomb` 保底、用条件断点与 `bt`/`info frame` 验证执行轨迹。

从软件安全工程与蓝队审计视角审视，递归实现重点对应两类安全防线：
1. **防资源耗尽（Stack Exhaustion / DoS）**：我们在 GDB 中实测到 `func4` 每层消耗 `0x30`（48 字节）栈空间；若真实业务中的递归解析器（如 JSON/XML/ASN.1 或压缩包嵌套解码）缺失像 `phase_4` 中 `n <= 12` 这样的显式深度上界守卫，外部恶意构造的超深嵌套报文就会耗尽线程栈触发进程崩溃。
2. **输入校验边界加固（Input Validation）**：在进入递归运算前必须同步验证解析项数与闭区间上下界；在性能敏感或高可靠基础设施中，工程上通常进一步设置显式 `max_depth` 参数或将递归改写为显式堆栈迭代以实现恒定栈空间开销。

> [!WARNING]
> **常见坑点与避坑指南**：
> 1. **区分循环与递归**：函数内的条件回跳（`jle`/`jne` 跳回本函数内部标签）复用同一个栈帧，**只有指向自身入口的 `call` 指令才会压入新返回地址并创建新递归栈帧**。
> 2. **警惕 32 位 `cdecl` 对齐区复用与合并平栈**：如本文 32 位 `func4` 偏移 `0x23` 和 `0x32` 所示，第 1 次自调用返回后 GCC 先用 `23: add esp, 0x8` 弹出第 1 次调用的 8 字节实参，并保留 `16: sub esp, 0x8` 开辟的 8 字节对齐区供第 2 次调用直接复用，直到第 2 次 `call` 返回后才用 `32: add esp, 0x10` 一次性回收第 2 次调用的 8 字节实参与这 8 字节对齐区；逆向分析栈偏移时务必以 `EBP` 为基准，而非盯死动态变化的 `ESP`。
> 3. **别在无条件断点下调试深层递归**：对 `func4(7, 3)` 这类双分支递归直接 `b func4` 会停下数十次；务必改用条件断点 `b func4 if $edi == 1`，并在看完栈帧后 `delete` 掉高频断点，再放行到返回值比对处！

## 课后动手小练习

### 练习 1：精读 32 位递归汇编，推导递推式并反推通关输入

假设你在某 32 位 x86 Bomb Lab 变体的 `phase_4` 中看到外层约束为 `n >= 0` 且要求 `func4_var(n) == 0x79`（十进制 `121`），其中 `func4_var` 的实测 32 位 `cdecl` 反汇编如下：

```asm
00000000 <func4_var>:
   0: 55                 push   ebp
   1: 89 e5              mov    ebp,esp
   3: 53                 push   ebx
   4: 83 ec 04           sub    esp,0x4
   7: 8b 5d 08           mov    ebx,DWORD PTR [ebp+0x8]
   a: b8 02 00 00 00     mov    eax,0x2
   f: 85 db              test   ebx,ebx
  11: 7e 12              jle    25 <func4_var+0x25>
  13: 83 ec 0c           sub    esp,0xc
  16: 8d 43 ff           lea    eax,[ebx-0x1]
  19: 50                 push   eax
  1a: e8 fc ff ff ff     call   1b <func4_var+0x1b>    ; 递归调用 func4_var
  1f: 83 c4 10           add    esp,0x10
  22: 8d 04 43           lea    eax,[ebx+eax*2]
  25: 8b 5d fc           mov    ebx,DWORD PTR [ebp-0x4]
  28: c9                 leave
  29: c3                 ret
```

请回答：
1. 尽管这里只有 **1 次**自调用 `call`，为什么编译器仍然在入口执行了 `push ebx`？
2. 写出该函数的 Base Case 与数学递推式。
3. 逐项计算 $f(0)$ 到 $f(5)$，给出满足 `func4_var(n) == 0x79` 的合法输入 `n`。

<details><summary>点击查看参考答案与解析</summary>

1. **为何仍要 `push ebx`**：观察 `0x22` 的合成指令 `lea eax, [ebx+eax*2]`——在子调用 `func4_var(n - 1)` 返回后，函数还需要用到**原始入参 `n`** 来参与加法！因此必须用被调用者保存寄存器 `EBX` 跨越 `call` 保护本层的 `n`，并在序言压栈备份外层 `EBX`、尾声从 `[ebp-0x4]` 恢复。
2. **Base Case 与递推式**：
   - `mov eax, 0x2; test ebx, ebx; jle 25`：当 $n \le 0$ 时直接返回 `2`，即 $f(0) = 2$。
   - 递推分支压入 `ebx - 1` 自调用后执行 `lea eax, [ebx + eax*2]`，即：
     $$f(n) = 2 \cdot f(n - 1) + n \quad (n > 0)$$
3. **递推计算与反推输入**：
   - $f(0) = 2$（`0x2`）
   - $f(1) = 2 \times 2 + 1 = 5$（`0x5`）
   - $f(2) = 2 \times 5 + 2 = 12$（`0xc`）
   - $f(3) = 2 \times 12 + 3 = 27$（`0x1b`）
   - $f(4) = 2 \times 27 + 4 = 58$（`0x3a`）
   - $f(5) = 2 \times 58 + 5 = 121$（`0x79`）
   - 因此满足 `0x79` 的唯一非负整数解为 **`n = 5`**。

</details>

### 练习 2：剖析无符号范围守卫与多参数递推反推

回顾本文第三节 32 位 `phase_4` 的以下范围校验片段：

```asm
  72: mov    eax,DWORD PTR [ebp-0xc]    ; eax = n
  75: sub    eax,0x1
  78: cmp    eax,0xb
  7b: ja     a7 <explode_bomb>
```

请回答：
1. 若恶意或误操作输入了 `n = 0` 或 `n = -3`，执行 `sub eax, 0x1` 后 `eax` 的 32 位十六进制值分别是多少？为何单凭一条无符号跳转 `ja` 就能同时拦截负数、零和大于 12 的数？
2. 假设外层把目标返回值比对从 `cmp eax, 0x53` 改成 `cmp eax, 0x68`（十进制 `104`），在不修改 `func4` 与输入范围守卫的前提下，合法输入 `n base` 应改为多少？

<details><summary>点击查看参考答案与解析</summary>

1. **无符号补码回绕机制**：
   - 当 `n = 0` 时，`0 - 1 = 0xffffffff`（无符号值为 `4,294,967,295`）；当 `n = -3`（`0xfffffffd`）时，`-3 - 1 = 0xfffffffc`（无符号值为 `4,294,967,292`）。
   - `ja`（Jump if Above）按**无符号整数**解释比较结果：任何 `n <= 0` 减 1 后都会下溢回绕成远大于 `0xb`（11）的巨大无符号数，而任何 `n >= 13` 减 1 后也 $\ge 12 > 11$，同样满足 `ja` 跳转引爆。只有 $1 \le n \le 12$ 会映射到无符号闭区间 `[0, 11]` 而放行。
2. **反推新目标 `0x68`（`104`）**：
   - 查阅本文第四节的 `func4(n, base)` 递推值表（或对 `base = 4` 逐项递推：`4, 9, 14, 24, 39, 64, 104`），可知当 **`n = 7, base = 4`** 时，`func4(7, 4) = 64 + 39 + 1 = 104`（`0x68`），且满足 $1 \le 7 \le 12$ 与 $2 \le 4 \le 5$。
   - 因此新的合法通关输入为 **`7 4`**。

</details>

### 练习 3：GDB `bt` 与 `info frame` 递归栈帧动手验证

请自行编译本文的 `phase4_walkthrough_lab.c` 为 `phase4_64`，准备好内容为 `7 3` 的 `answers.txt`，在 GDB 中运行条件断点 `b func4 if $edi == 1` 后执行 `bt`、`info frame` 以及 `frame 2` + `info registers rbx r12`，结合本文第四节的 64 位 `func4` 反汇编回答：
1. 为什么第一次命中 `$edi == 1` 时，`bt` 中会连续出现 `#0` 到 `#6` 共 **7 个** `func4` 栈帧？
2. 逐条核算 64 位 `func4` 序言压栈与对齐指令，说明为什么 `info frame` 中相邻两层栈帧地址之差恰好是 **`0x30`（48 字节）**？
3. 如果想在 GDB 中一次性观察到 `func4(7, 3)` 整个左支全部算完、正准备进入右支 `func4(5, 3)` 时的 `r13d`（即 `left = func4(6, 3)` 的值），应该在 `func4` 内的哪条偏移指令上设置条件断点？`r13d` 的预期值是多少？

<details><summary>点击查看参考答案与解析</summary>

1. **7 层调用栈来源**：`phase_4` 先调用 `func4(7, 3)`（`#6`），由于未命中 Base Case，它优先执行第 1 个递归分支 `func4(n - 1, base)`，形成深度优先的纯左支链：`7 (#6) -> 6 (#5) -> 5 (#4) -> 4 (#3) -> 3 (#2) -> 2 (#1) -> 1 (#0)`，共 7 层活动栈帧；此时右支 `func4(n - 2, base)` 尚未被任何一层调用。
2. **精确核算每层 `0x30`（48 字节）栈帧开销**：
   - `call func4` 自动压入 64 位返回地址：`8` 字节；
   - 序言 `push rbp; push r13; push r12; push rbx` 共 4 次压栈：`4 × 8 = 32` 字节；
   - `sub rsp, 0x8` 维持 System V AMD64 的 16 字节对齐：`8` 字节；
   - 合计 `8 + 32 + 8 = 48` 字节 = **`0x30` 字节**，与实测 `0x7fffffffc580 - 0x7fffffffc550 = 0x30` 严丝合缝！
3. **精准截停右支入口观测 `left`**：
   - 观察 64 位 `func4` 反汇编，第 1 次自调用返回后在偏移 `+0x25`（`0x128c: mov r13d, eax`）将 `left` 写入 `r13d`，紧接着在偏移 `+0x28`（`0x128f: lea edi, [rbx-0x2]`）准备第 2 次自调用的参数。
   - 因此可以在 GDB 中设置条件断点：`b *func4+0x28 if $ebx == 7`（要求最外层 `n == 7`），停住后打印 `p $r13d`，即可读出 `func4(6, 3) = 51`（`0x33`）。

</details>

<!-- NEXT_STEP_NAV_START -->
---

> ⬅️ 上一课：[Bomb Lab 第四关前导：递归函数、嵌套栈帧与逆向拆解策略](./12-2013-day1-p12-intro-to-reing-software-phase-4-introduction.md) ｜ 📖 [本课目录](./README.md) ｜ ➡️ 下一课：[动态调试核心原理与逆向协同实践](./14-2013-day1-p14-intro-to-reing-software-debugging.md)
