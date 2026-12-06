# 第 28 课：32 位 x86 调用约定（上）——栈传参机制、`cdecl` 与 `stdcall` 深度拆解（Function Parameters: 32-Bit Calling Conventions Part 1 - Architecture 1001: x86-64 Assembly）

> 📍 **当前位置**：[首页](../../README.md) › [🧭 通关向导](../../LEARNING-PATH.md) › [阶段 2](../README.md) › [2.1 x86-64 汇编主课（OST2 Arch1001）](./README.md) › 第 28 / 69 课

> | 项目 | 内容 |
> | :--- | :--- |
> | **所属阶段** | [阶段 2：汇编入门（x86-64 主线 & ARM 选修）](../README.md) |
> | **所属课程** | [2.1 x86-64 汇编主课 — OST2 Architecture 1001](./README.md)（第 28 / 69 课） |
> | **原视频 / 课程直达** | [YouTube 第 28 课原视频](https://www.youtube.com/watch?v=6Ej_iYigaXk&list=PLUFkSN0XLZ-m9B0DhHjkXd8foIMuZO1Gd&index=28) ｜ [OST2 官网免费课程页（无广告+测验）](https://ost2.fyi/Arch1001) |
> | **时长 / 章节范围** | `2:59`（Function Parameters 函数参数模块：32 位 x86 调用约定第 1 部分——栈传参与 `cdecl`/`stdcall` 核心原理） |
> | **前置知识** | 第 03–08 课（寄存器与栈指令）、第 27 课（[x86-64 调用约定全景剖析](./27-function-parameters-callingconventions-architecture-1001-x.md)） |
> | **资料溯源与严谨度标注** | 基于本集原视频元数据与对应核心逆向技术原理编写，原样本逐帧细节与偏移请对照原视频；本文 32 位实测实验源码与完整 Intel/AT&T 反汇编、机器码字节及重定位信息均在 Linux x86-64 环境下使用 `gcc -m32 -O0 -fno-pic -fno-stack-protector -mpreferred-stack-boundary=2 -c` 与 GNU `objdump 2.42` 实测采集。 |

## 本节学习目标

完成本课学习与动手实验后，你应当能够独立做到以下 5 点：

1. **理解 32 位 x86（IA-32）被迫转向“栈传参”的硬件根因**：清楚 32 位仅有 8 个通用寄存器（无 `R8`–`R15`）以及 4 字节栈槽宽度如何塑造了与 64 位截然不同的函数调用形态。
2. **彻底掌握 `cdecl` 与 `stdcall` 两大经典 32 位调用约定**：精准对比二者在参数入栈顺序、返回值存放（`EAX` / `EDX:EAX`）、易失/非易失寄存器列表、栈清理方式与 Windows 符号修饰名上的异同。
3. **识破 `ret`（`C3`）与 `ret imm16`（`C2 iw`）的机器码与指令语义差异**：能够逐条说明 `add esp, 0xc` 与 `ret 0xc` 对栈指针 `ESP`、指令指针 `EIP` 以及标志位 `EFLAGS`（`ZF/SF/CF/OF`）的不同影响，并熟练对照 Intel 与 AT&T 语法。
4. **从底层反汇编证明可变参数函数（如 `printf`）的铁律**：能够结合 32 位栈帧布局严谨论证为什么“从右向左压栈 + 调用者清理（`cdecl`）”是支持 `va_list` 变参函数的唯一自然解法。
5. **在实战逆向中 1 秒辨识 32 位约定并排错**：能在 IDA Pro、Ghidra、x32dbg 中通过调用点是否紧跟 `add esp, N` 及函数尾部的 `ret N` 迅速判定约定类型，并理解错误函数指针强转导致的栈失衡（Stack Imbalance）灾难。

## 核心英文术语对照表

| 英文术语 | 中文含义 | 本课核心理解 |
| :--- | :--- | :--- |
| **IA-32 / x86-32** | 32 位 x86 架构 | 通用寄存器位宽为 32 位（`EAX`–`ESP` 共 8 个）、指针与默认栈槽为 4 字节的经典 Intel 架构 |
| **`cdecl` (C Declaration)** | C 声明调用约定 | 32 位 C/C++ 默认约定：参数全压栈（从右向左），**调用者（Caller）**在 `call` 后执行 `add esp, N` 清理栈 |
| **`stdcall` (Standard Call)** | 标准调用约定 | Windows 32 位 WinAPI（`WINAPI`）通用约定：参数全压栈（从右向左），**被调用者（Callee）**用 `ret N` 清理栈 |
| **Right-to-Left Push Order** | 从右向左压栈顺序 | 调用 `f(a, b, c)` 时先 `push c`、再 `push b`、最后 `push a`，保证第 1 参数 `a` 始终位于最低固定偏移 `[ebp+0x8]` |
| **Caller-Cleaned Stack** | 调用者清理栈 | `call` 返回后由主调函数负责调整 `ESP` 回收参数空间，是支持可变参数函数的必要条件 |
| **Callee-Cleaned Stack** | 被调用者清理栈 | 由被调函数在返回指令 `ret imm16` 中顺带弹出参数空间，可减小调用点重复指令体积 |
| **`RET imm16` (`C2 iw`)** | 带立即数的近返回指令 | 3 字节 x86 指令：先弹出 4 字节返回地址到 `EIP`（`ESP += 4`），再额外执行 `ESP += imm16`，且**不修改 `EFLAGS`** |
| **32-Bit Stack Slot (DWORD)** | 32 位栈槽（4 字节） | 32 位模式下 `push`/`pop`/`call`/`ret` 默认每次增减 `ESP` **4 字节**（64 位下为 8 字节） |
| **Variadic Function (`...`)** | 可变参数函数 | 参数数量在调用时才确定的函数（如 `printf`、`scanf`），在 32 位 x86 下依赖 `cdecl` 的右向左入栈与调用者清理 |
| **Name Decoration / Mangling** | 符号名修饰 | Windows 32 位 C 编译器在导出名中编码调用约定：`cdecl` 为 `_func`，`stdcall` 为 `_func@字节数`（如 `_MessageBoxA@16`） |
| **WoW64** | Windows 32-bit on Windows 64-bit | 64 位 Windows 运行 32 位 PE 程序的兼容子系统，致使大量现代恶意软件与老软件至今仍以 32 位形式存在 |
| **Stack Imbalance** | 栈失衡 / 栈不平衡 | 主调方与被调方对“谁清理栈”约定不一致，导致返回后 `ESP` 错位（少清或重复清理），引发连锁崩溃 |

---

## 一、学 x86-64 为什么要回头学 32 位调用约定？硬件限制决定的分水岭

很多学习者看到第 28 课的标题会产生疑惑：“现在都 2026 年了，这门课叫 *Architecture 1001: x86-64 Assembly*，为什么还要专门花两节课（第 28 课 Part 1 与第 29 课 Part 2）讲 32 位调用约定？”

在真实逆向工程与安全分析一线，**32 位 x86 二进制代码非但没有绝迹，反而随处可见**：
1. **Windows 恶意软件主力仍是 32 位 PE**：得益于 64 位 Windows 内置的 **WoW64** 兼容层，一份 32 位恶意样本可以在 32 位与 64 位 Windows 上通吃运行，且外壳壳代码（Packer/Crypter）与老牌木马框架大量沿用 32 位代码库。
2. **存量工业软件、游戏引擎、工控设备与老旧驱动**：大量商业客户端、逆向破解练习题（CrackMe）与 CTF Pwn/RE 赛题至今广泛使用 32 位 ELF 或 PE。
3. **深刻理解 64 位设计演进的参照物**：只有亲眼见过 32 位时代 `cdecl`/`stdcall`/`fastcall`/`thiscall` 群雄割据的混乱，你才会明白为什么 64 位时代（第 27 课）Windows 和 Linux 会下决心各自收编成统一的寄存器传参 ABI！

### 为什么 32 位不把前 6 个参数放进寄存器？

答案非常简单粗暴——**32 位 CPU 寄存器实在太少了！**

| 对比维度 | 64 位 x86-64（第 27 课） | 32 位 IA-32 / x86-32（本课） |
| :--- | :--- | :--- |
| **通用寄存器总数** | **16 个**（`RAX`–`RSP`, `R8`–`R15`） | 仅 **8 个**（`EAX, EBX, ECX, EDX, ESI, EDI, EBP, ESP`） |
| **扣除栈/帧指针后剩余** | 14 个（极其充裕，划出 4–6 个传参绰绰有余） | 仅 **6 个**（若划走 4 个传参，编译器做运算连寄存器都不够用！） |
| **指针与默认栈槽宽度** | **8 字节（QWORD）** | **4 字节（DWORD）** |
| **常规整数/指针参数位置** | 优先寄存器（Win64 4 个 / SysV 6 个），溢出走栈 | **`cdecl` / `stdcall` 全部通过栈传递**（下课再看寄存器加速的 `fastcall`/`thiscall`） |
| **返回值存放寄存器** | `RAX`（128 位用 `RDX:RAX`） | **`EAX`**（64 位 `long long` 用 **`EDX:EAX`**，高 32 位在 `EDX`、低 32 位在 `EAX`） |
| **易失寄存器（Caller-Saved）** | Win64 7 个 / SysV 9 个 | 统一仅 **3 个**：**`EAX`, `ECX`, `EDX`** |
| **非易失寄存器（Callee-Saved）** | Win64 9 个 / SysV 7 个 | 统一 **5 个**：**`EBX`, `ESI`, `EDI`, `EBP`, `ESP`** |
| **栈上第 1 参数相对 `EBP`/`RBP` 偏移** | 溢出栈参从 `[rbp+0x10]`（SysV）或 `[rbp+0x30]`（Win64）起 | 第 1 参固定在 **`[ebp+0x08]`**（Saved EBP 占 `+0x0`，RetAddr 占 `+0x4`！） |
| **主流调用约定数量** | 仅 2 套（Microsoft x64 vs System V AMD64） | 百花齐放：**`cdecl`、`stdcall`、`fastcall`、`thiscall`** 等（本课精讲前两大纯栈约定，第 29 课进阶后两大寄存器混合约定） |

> 留意 32 位模式下的寄存器位宽别名规则：在 32 位 x86 中，不再有 `RAX` 或 `R8`–`R15`，每个通用寄存器以 32 位全宽（如 `EAX`）为顶层，向下切片为 16 位 `AX` 与高/低 8 位 `AH`/`AL`（`ESP`/`EBP`/`ESI`/`EDI` 仅支持 32 位与 16 位 `SP/BP/SI/DI`，在 32 位模式下**没有** `SPL/BPL/SIL/DIL` 8 位别名，那些是 x86-64 才新增的！）。

---

## 二、`cdecl` 与 `stdcall` 全生命周期对比：核心分歧就在“谁来打扫栈”

32 位世界最基础、历史最悠久的两套纯栈调用约定——**`cdecl`** 与 **`stdcall`**，在**前半程（入参、调用、读取参数、返回结果）几乎 100% 相同**，它们唯一却极其致命的分水岭出现在**函数返回后“由谁把栈上压入的参数清掉”**：

```mermaid
flowchart TD
    START["调用方准备调用 add3(0x11, 0x22, 0x33)"]
    PUSH["从右向左依次压栈: push 0x33, push 0x22, push 0x11"]
    CALL["执行 call 指令: 压入 4 字节返回地址并跳转"]
    BODY["被调方建帧并从 [ebp+0x8/+0xc/+0x10] 读参求和放入 EAX"]
    EPILOGUE["被调方执行 pop ebp 恢复旧帧指针"]
    SPLIT{"哪种 32 位调用约定?"}

    START --> PUSH --> CALL --> BODY --> EPILOGUE --> SPLIT

    SPLIT -- "cdecl 约定: Caller 清理" --> C1["被调方执行普通 ret (机器码 C3): 仅弹出 4B 返回地址"]
    C1 --> C2["回到主调方紧接着执行 add esp, 0xc: 清理 12B 参数"]
    C2 --> C3["优点: 天然支持 printf 等可变参数函数"]

    SPLIT -- "stdcall 约定: Callee 清理" --> S1["被调方执行 ret 0xc (机器码 C2 0C 00): 弹 4B 返回地址且 ESP 加 12"]
    S1 --> S2["回到主调方无需任何 add esp 指令: 直接使用 EAX 返回值"]
    S2 --> S3["优点: Win32 API 代码体积更小，缺点: 无法支持可变参数"]
```

### `cdecl` vs `stdcall` 逐项速查表

| 特性 | `cdecl`（C Declaration） | `stdcall`（Standard Call / WinAPI） |
| :--- | :--- | :--- |
| **典型使用场景** | 32 位 Linux ELF（几乎全部 C 库）、32 位 Windows MSVC 默认 C 函数、所有可变参数函数（`printf`, `sprintf`） | 32 位 Windows API（`kernel32.dll`, `user32.dll`, `ntdll.dll` 中带 `WINAPI` 宏的绝大多数 API，如 `MessageBoxA`, `CreateFileW`） |
| **参数传递顺序** | 全部压栈，**从右向左（Right-to-Left）** | 全部压栈，**从右向左（Right-to-Left）** |
| **返回值存放** | `EAX`（64 位用 `EDX:EAX`） | `EAX`（64 位用 `EDX:EAX`） |
| **栈参数清理方** | **Caller（主调方）**：`call` 之后执行 `add esp, N` | **Callee（被调方）**：函数结尾执行 `ret N`（`C2 iw`） |
| **支持可变参数（`...`）？** | **支持**（唯一能直接支持 `printf` 的纯栈约定） | **不支持**（`ret imm16` 的 `imm16` 在编译期写死，无法随调用实参个数变化） |
| **代码体积对比** | 略大（若一个函数被调用 1000 次，1000 处调用点都要各自多写一条 `add esp, N`） | **更小**（无论被调用多少次，只在函数末尾一条 `ret N` 统一清理——这正是当年内存紧张时代微软选用 `stdcall` 做 WinAPI 的核心原因！） |
| **Windows 32 位 C 符号修饰** | 函数名前加下划线：`_add3_cdecl` | 前加下划线、后加 `@参数总字节数`：`_add3_stdcall@12` |

> **预告（衔接下一课第 29 课 Part 2）**：既然 `cdecl` 和 `stdcall` 每次都要把所有参数读写内存栈，速度较慢，那么能不能在 32 位仅剩的 6 个寄存器里“抠出 1–2 个”来加速传参呢？答案正是下一课（第 29 课 *32-Bit Calling Conventions Part 2*）将深入拆解的 **`fastcall`**（前两参走 `ECX`/`EDX`）与 C++ 成员函数专用的 **`thiscall`**（`this` 指针走 `ECX`）！先把本课最核心的纯栈模型和 `Caller vs Callee` 栈清理练到肌肉记忆，下节课就能无缝通关。

---

## 三、本地 32 位实测实验：一份 C 代码亲眼对比 `cdecl`、`stdcall` 与可变参数

即使你的电脑是 64 位 Linux 且没有安装 32 位 C 运行时库（`gcc-multilib`），你依然可以用 `gcc -m32 -c` 直接编译生成真实的 32 位 ELF 目标文件（`elf32-i386`），并用 `objdump` 零失真地观察每一条 32 位汇编指令与原始机器码字节！

### 1. 完整可复现实验源码（`cc32_demo.c`）

```c
// cc32_demo.c —— 同台实测 32 位 cdecl、stdcall 与可变参数函数的底层机器码差异
#include <stdarg.h>

// 1. 显式指定 cdecl 约定（调用者清理栈）
__attribute__((cdecl, noinline))
int add3_cdecl(int a, int b, int c) {
    return a + b + c;
}

// 2. 显式指定 stdcall 约定（被调用者通过 ret 0xc 清理栈）
__attribute__((stdcall, noinline))
int add3_stdcall(int a, int b, int c) {
    return a + b + c;
}

// 3. 可变参数函数：直观展示为什么必须从右向左压栈 + 调用者清理
__attribute__((cdecl, noinline))
int sum_var(int count, ...) {
    va_list ap;
    va_start(ap, count);
    int total = 0;
    for (int i = 0; i < count; i++) {
        total += va_arg(ap, int);
    }
    va_end(ap);
    return total;
}

// 4. 主调函数：依次调用以上三个函数，对比调用现场
int caller_demo(void) {
    int r1 = add3_cdecl(0x11, 0x22, 0x33);
    int r2 = add3_stdcall(0x44, 0x55, 0x66);
    int r3 = sum_var(3, 10, 20, 30);
    return r1 + r2 + r3;
}
```

### 2. 编译与反汇编命令（附原始机器码字节与重定位目标名）

```bash
# -m32 生成 32 位 IA-32 指令；-fno-pic 去掉地址无关 thunk 干扰；
# -mpreferred-stack-boundary=2 恢复经典 4 字节栈对齐以呈现最纯粹的 push + call + add esp 形态
gcc -m32 -O0 -fno-pic -fno-stack-protector -mpreferred-stack-boundary=2 -c /tmp/cc32_demo.c -o /tmp/cc32_demo.o

# 使用 Intel 语法输出含原始机器码字节与重定位符号的反汇编
objdump -dr -M intel /tmp/cc32_demo.o
```

### 3. 实测 Intel 语法反汇编逐行精讲（附机器码字节）

#### （1）`add3_cdecl` vs `add3_stdcall`：全文 100% 相同，只有最后一条指令分道扬镳！

```asm
; ==================== cdecl 版本（调用者清理） ====================
00000000 <add3_cdecl>:
   0:   55                      push   ebp                      ; 保存调用者的 EBP（ESP -= 4）
   1:   89 e5                   mov    ebp, esp                 ; 建立当前 32 位栈帧基准 EBP = ESP
   3:   8b 55 08                mov    edx, DWORD PTR [ebp+0x8] ; 读第 1 参数 a（跳过 4B Saved EBP 和 4B RetAddr）
   6:   8b 45 0c                mov    eax, DWORD PTR [ebp+0xc] ; 读第 2 参数 b（+0x0c = +12）
   9:   01 c2                   add    edx, eax                 ; EDX = a + b（更新 EFLAGS 的 ZF/SF/CF/OF）
   b:   8b 45 10                mov    eax, DWORD PTR [ebp+0x10]; 读第 3 参数 c（+0x10 = +16）
   e:   01 d0                   add    eax, edx                 ; EAX = a + b + c（放入 32 位返回值寄存器 EAX）
  10:   5d                      pop    ebp                      ; 恢复调用者的 EBP（ESP += 4）
  11:   c3                      ret                             ; 【1 字节机器码 C3】仅弹出 4 字节返回地址到 EIP！

; ==================== stdcall 版本（被调用者清理） ====================
00000012 <add3_stdcall>:
  12:   55                      push   ebp                      ; 与 cdecl 完全一致
  13:   89 e5                   mov    ebp, esp                 ; 与 cdecl 完全一致
  15:   8b 55 08                mov    edx, DWORD PTR [ebp+0x8] ; 读第 1 参数 a
  18:   8b 45 0c                mov    eax, DWORD PTR [ebp+0xc] ; 读第 2 参数 b
  1b:   01 c2                   add    edx, eax                 ; EDX = a + b
  1d:   8b 45 10                mov    eax, DWORD PTR [ebp+0x10]; 读第 3 参数 c
  20:   01 d0                   add    eax, edx                 ; EAX = a + b + c
  22:   5d                      pop    ebp                      ; 恢复调用者的 EBP
  23:   c2 0c 00                ret    0xc                      ; 【3 字节机器码 C2 0C 00】弹出 4B EIP 后再让 ESP += 0x0c！
```

看清楚 `11: c3` 和 `23: c2 0c 00` 这两条机器码！
- **`C3`** 是无操作数的近返回 `RET`：硬件执行 `EIP = [ESP]; ESP += 4`。
- **`C2 0C 00`** 是带 16 位小端立即数的近返回 `RET imm16`（`0C 00` 按小端序解读即 `0x000C = 12`）：硬件**原子地**先执行 `EIP = [ESP]; ESP += 4`，再立刻执行 `ESP += 0x000C`！

#### （2）主调函数 `caller_demo`：调用点肉眼可见的决定性差异

```asm
00000061 <caller_demo>:
  61:   55                      push   ebp
  62:   89 e5                   mov    ebp, esp
  64:   83 ec 0c                sub    esp, 0xc                 ; 为局部变量 r1, r2, r3 分配 12 字节空间

  ; --- 调用 1：add3_cdecl(0x11, 0x22, 0x33) ---
  67:   6a 33                   push   0x33                     ; 从右向左！先压第 3 参数 c (0x33)
  69:   6a 22                   push   0x22                     ; 再压第 2 参数 b (0x22)
  6b:   6a 11                   push   0x11                     ; 最后压第 1 参数 a (0x11)
  6d:   e8 fc ff ff ff          call   <add3_cdecl>             ; 压入 4B 返回地址 0x72 并跳转
  72:   83 c4 0c                add    esp, 0xc                 ; 【cdecl 标志】主调方亲自清理 3*4 = 12 字节栈参数！
  75:   89 45 fc                mov    DWORD PTR [ebp-0x4], eax ; 保存返回值 r1 = 0x66

  ; --- 调用 2：add3_stdcall(0x44, 0x55, 0x66) ---
  78:   6a 66                   push   0x66                     ; 同样从右向左！先压第 3 参数 c (0x66)
  7a:   6a 55                   push   0x55                     ; 再压第 2 参数 b (0x55)
  7c:   6a 44                   push   0x44                     ; 最后压第 1 参数 a (0x44)
  7e:   e8 fc ff ff ff          call   <add3_stdcall>           ; 压入 4B 返回地址 0x83 并跳转
  83:   89 45 f8                mov    DWORD PTR [ebp-0x8], eax ; 【stdcall 标志】紧接 call 后完全没有 add esp！直接存 r2！

  ; --- 调用 3：sum_var(3, 10, 20, 30) ---
  86:   6a 1e                   push   0x1e                     ; 压入第 4 参 30 (0x1e)
  88:   6a 14                   push   0x14                     ; 压入第 3 参 20 (0x14)
  8a:   6a 0a                   push   0x0a                     ; 压入第 2 参 10 (0x0a)
  8c:   6a 03                   push   0x03                     ; 最后压入固定第 1 参 count = 3
  8e:   e8 fc ff ff ff          call   <sum_var>                ; 跳转进入可变参数函数
  93:   83 c4 10                add    esp, 0x10                ; 【变参必须 Caller 清理】本次压了 4 个 int，清理 16 (0x10) 字节！
  96:   89 45 f4                mov    DWORD PTR [ebp-0xc], eax ; 保存返回值 r3 = 60 (0x3c)

  ; --- 汇总返回 r1 + r2 + r3 ---
  99:   8b 55 fc                mov    edx, DWORD PTR [ebp-0x4]
  9c:   8b 45 f8                mov    eax, DWORD PTR [ebp-0x8]
  9f:   01 c2                   add    edx, eax
  a1:   8b 45 f4                mov    eax, DWORD PTR [ebp-0xc]
  a4:   01 d0                   add    eax, edx                 ; EAX = 0x66 + 0xff + 0x3c = 0x1a1 (417)
  a6:   c9                      leave                           ; 等价于 mov esp, ebp; pop ebp
  a7:   c3                      ret
```

#### （3）Intel 语法与 AT&T 语法快速对照 & `EFLAGS` 隐蔽差异

```asm
; Intel 语法（dst, src）                <==>   AT&T 语法（src, dst）
mov    edx, DWORD PTR [ebp+0x8]         <==>   mov    0x8(%ebp), %edx
add    esp, 0xc                         <==>   add    $0xc, %esp
ret    0xc                              <==>   ret    $0xc
```

**极其精细的硬件差异（`EFLAGS` 标志位）**：
- `cdecl` 的主调方清理指令 `add esp, 0xc` 是一条算术指令，执行后会**改写 `EFLAGS` 里的 `ZF/SF/CF/OF/PF/AF`**（常规高地址栈指针相加后 `ZF=0, SF=0` 或若栈位于 `0xbfff...` 高位为 1 时 `SF=1`、`CF=0, OF=0`）；
- `stdcall` 的被调方清理指令 `ret 0xc` 是控制转移指令，尽管它也让 `ESP` 增加了 `0x10`（4 + 12），但它**完全不会触碰 `EFLAGS` 中的任何一位**！在手写汇编或分析利用标志位返回状态码的底层内核/Shellcode 时，这个细节非常关键。

---

## 四、精确定位 ASCII 栈帧演变图解：逐指令追踪 `ESP` 与 `EBP`

为了让你对 32 位栈帧的每一个字节偏移（为什么第 1 参数是 `[ebp+0x8]` 而不是 64 位的 `[rbp+0x10]`）达到永不出错的境界，我们用对齐的 ASCII 内存图跟踪 `add3_cdecl(0x11, 0x22, 0x33)` 与 `add3_stdcall(0x44, 0x55, 0x66)` 的前后状态演变（假设 `caller_demo` 压参前 `ESP = 0x0019ff40`）：

### 阶段 A：进入被调函数并执行完 `push ebp; mov ebp, esp`（二者布局完全一致）

```text
                    [高地址 High]
  0x0019ff40  +------------------------+  <-- 压参前的原始 ESP，caller_demo 局部变量区下方（低地址底端）
  0x0019ff3c  |      0x00000033        |  <-- [ebp + 0x10] : 第 3 参数 c (最早 push 0x33)
              +------------------------+
  0x0019ff38  |      0x00000022        |  <-- [ebp + 0x0c] : 第 2 参数 b (接着 push 0x22)
              +------------------------+
  0x0019ff34  |      0x00000011        |  <-- [ebp + 0x08] : 第 1 参数 a (最后 push 0x11)
              +========================+
  0x0019ff30  |    Return Address      |  <-- [ebp + 0x04] : call 压入的 4 字节返回地址
              +------------------------+
  0x0019ff2c  |      Saved EBP         |  <-- [ebp + 0x00] : push ebp 保存的旧帧指针  <-- 当前 EBP & ESP
              +------------------------+
                    [低地址 Low]
```

一眼就能记住 32 位栈帧偏移公式（与 64 位对比）：
- **32 位（4 字节槽位）**：`Saved EBP` 在 `[ebp+0x00]`，`RetAddr` 在 `[ebp+0x04]`，第 $k$ 个参数（$k \ge 1$）在 **`[ebp + 4 + 4*k]`**（即 `+0x08`, `+0x0c`, `+0x10`, ...）。
- **64 位（8 字节槽位）**：`Saved RBP` 在 `[rbp+0x00]`，`RetAddr` 在 `[rbp+0x08]`，溢出栈参起始于 **`[rbp+0x10]`**（SysV）或跳过 32 字节 Shadow Space 起始于 **`[rbp+0x30]`**（Win64）。

### 阶段 B：执行 `pop ebp` 后，返回瞬间两种约定的栈指针分化

```text
   === 情形 1：cdecl ===                       === 情形 2：stdcall ===

   (1) add3_cdecl 执行 ret (C3):               (1) add3_stdcall 执行 ret 0xc (C2 0C 00):
       仅弹出 4B RetAddr -> EIP                    弹出 4B RetAddr -> EIP，同时 ESP += 0x0c!

   0x0019ff40 +------------------+             0x0019ff40 +------------------+ <-- ESP 一步回到 0x0019ff40!
   0x0019ff3c |    0x00000033    | (残留!)     0x0019ff3c |  (0x00000066)    |  (已在栈顶下方，自动失效)
   0x0019ff38 |    0x00000022    | (残留!)     0x0019ff38 |  (0x00000055)    |  (已在栈顶下方，自动失效)
   0x0019ff34 |    0x00000011    | <-- ESP!    0x0019ff34 |  (0x00000044)    |  (已在栈顶下方，自动失效)
              +------------------+                        +------------------+

   (2) caller_demo 紧接着执行 add esp, 0xc:    (2) caller_demo 无需任何清理指令，直接用 EAX!
       ESP 从 0x0019ff34 回调至 0x0019ff40!
```

---

## 五、灵魂拷问：为什么“从右向左压栈 + Caller 清理”是 `printf` 等变参函数的唯一解？

很多人死记硬背“cdecl 支持可变参数、stdcall 不支持”，却从未想明白背后的数学必然性。现在我们直接查看前面实测反汇编中 `sum_var(int count, ...)` 的真实指令，让机器码自己告诉你真相：

```asm
00000026 <sum_var>:
  26:   push   ebp
  27:   mov    ebp, esp
  29:   sub    esp, 0xc                 ; 为局部指针 ap、total、i 开辟 12 字节
  2c:   lea    eax, [ebp+0xc]           ; 【核心！】va_start(ap, count) 的本质就是直接取 [ebp+0x0c] 的地址！
  2f:   mov    DWORD PTR [ebp-0xc], eax ; ap = &count + 1（指向第 1 个可变参数 10）
  32:   mov    DWORD PTR [ebp-0x4], 0x0 ; total = 0
  39:   mov    DWORD PTR [ebp-0x8], 0x0 ; i = 0
  40:   jmp    54 <sum_var+0x2e>        ; 跳到循环条件判断
  ; --- 循环体：total += va_arg(ap, int); i++; ---
  42:   mov    eax, DWORD PTR [ebp-0xc] ; 取出当前 ap 指针
  45:   lea    edx, [eax+0x4]           ; 计算下一个变参地址 ap + 4（向高地址步进 4 字节！）
  48:   mov    DWORD PTR [ebp-0xc], edx ; 更新 ap += 4
  4b:   mov    eax, DWORD PTR [eax]     ; 解引用 *old_ap，读出当前变参值（10 -> 20 -> 30）
  4d:   add    DWORD PTR [ebp-0x4], eax ; total += 读出的参数
  50:   add    DWORD PTR [ebp-0x8], 0x1 ; i++
  ; --- 循环条件：i < count ---
  54:   mov    eax, DWORD PTR [ebp-0x8] ; 读 i
  57:   cmp    eax, DWORD PTR [ebp+0x8] ; 【固定偏移】永远从 [ebp+0x8] 读取 count！
  5a:   jl     42 <sum_var+0x1c>        ; 若 i < count（SF != OF），继续循环
  5c:   mov    eax, DWORD PTR [ebp-0x4] ; 返回 total (60)
  5f:   leave
  60:   ret                             ; 只能用普通 ret (C3)，绝不能写死 ret 0x10！
```

两道严丝合缝的逻辑锁就摆在眼前：
1. **为什么必须从右向左压栈（Right-to-Left）？**
   观察 `57: cmp eax, DWORD PTR [ebp+0x8]` 与 `2c: lea eax, [ebp+0xc]`！
   因为调用方把最后一个参数先入栈、把**第 1 个固定参数（`count` 或 `printf` 的格式化字符串 `fmt`）最后入栈**，所以无论调用者传了 2 个参数还是 20 个参数，`count`/`fmt` 永远稳如磐石地躺在离返回地址最近的 **`[ebp+0x8]`**，而后续所有可变参数则顺理成章地紧挨着排在 `[ebp+0xc]`、`[ebp+0x10]`、`[ebp+0x14]`……
   试想如果改成从左向右压栈：调用 `sum_var(3, 10, 20, 30)` 时 `count` 在 `[ebp+0x14]`，调用 `sum_var(1, 10)` 时 `count` 又跑到了 `[ebp+0x0c]`——被调函数在读到 `count` 之前，根本不知道自己被传了几个参数，于是它永远也找不到 `count` 在哪，彻底陷入“先有鸡还是先有蛋”的死锁！
2. **为什么必须由调用者清理栈（Caller-Cleaned）？**
   `sum_var` 被编译成机器码后只有一份副本。A 处调用了 `sum_var(3, 10, 20, 30)`（压入 16 字节），B 处调用了 `sum_var(1, 99)`（压入 8 字节）。如果采用 `stdcall`，`ret imm16` 的立即数在编译期必须写死为一个常量——写 `ret 0x10` 会在 B 处多弹 8 字节导致栈毁灭，写 `ret 0x8` 会在 A 处泄漏 8 字节！唯独主调方在编译每一处 `call` 时清清楚楚地知道自己压了多少字节，因此在 A 处生成 `add esp, 0x10`、在 B 处生成 `add esp, 0x8`，完美解决！

> [!TIP]
> **逆向视角衔接（在 IDA Pro / Ghidra / x32dbg 中 1 秒识别约定与修复 `sp-analysis failed`）**
> 1. **1 秒肉眼鉴别法**：
>    - 看被调函数结尾：遇到 **`ret 0x10`**（`ret` 后跟数字）→ 立刻断定是 **Callee 清理**（极大概率是 `stdcall` 或下课学的 `fastcall`/`thiscall`），而且用 `0x10 / 4 = 4` 秒算出它至少有 **4 个栈参数**！
>    - 看主调函数调用点：`call sub_401200` 紧跟着 **`add esp, 0x0c`** → 100% 是 **`cdecl`**，且本次传入了 `0x0c / 4 = 3` 个 4 字节参数（若是 `printf` 等变参函数，数一数前面压栈的参数个数即可和格式串 `%d`/`%s` 一一对应！）。
> 2. **读懂 Windows 32 位 DLL 导出符号的“暗码”**：
>    在 PE 导入表/导出表或调试符号里见到 `_CreateFileA@28` 时，`@28` 直接剧透了两大情报：它是 `stdcall`，且总参数字节数为 `28 / 4 = 7` 个 DWORD 参数！
> 3. **排解 IDA Pro 经典报错 `sp-analysis failed`**：
>    在 IDA 中逆向 32 位程序（尤其是间接调用 `call eax` / 函数指针表 / 壳代码）时，如果你看到红色警告 **`sp-analysis failed`** 且反编译 F5 拒绝工作，头号元凶就是 IDA 把某个 `stdcall` 函数误判成了 `cdecl`（或反过来），导致静态栈指针追踪（SP Delta）失衡！此时只需选中该调用函数按 `Y` 修正原型中的 `__stdcall` / `__cdecl`（或按 `Alt+K` 手动校准 Change SP Value），F5 伪代码便会瞬间复活！

除了静态分析阶段的识别之外，在动态编写 32 位 DLL 调用代码、Hook 桩函数或逆向重写 C 函数原型时，还有一个极易导致栈崩溃的经典陷阱需要牢记：

> [!WARNING]
> **常见坑点与避坑指南（函数指针强转错配调用约定的毁灭性后果）**
> 在 C/C++ 编写 Windows 32 位 Hook、动态加载 DLL（`GetProcAddress`）或逆向重写函数签名时，最隐蔽也最致命的 Bug 就是**把 `stdcall` 函数指针强转成默认的 `cdecl` 来调用（或反之）**：
> - **错把 `stdcall` 当 `cdecl` 调**：被调方在 `ret 0x0c` 里已经给 `ESP` 加了 12，返回后主调方又傻傻执行了一次 `add esp, 0x0c`——**双重清理**！栈指针瞬间向上越界 12 字节，直接踩烂主调方自己的局部变量甚至返回地址，导致程序在退出当前函数时跳向野地址崩溃！
> - **错把 `cdecl` 当 `stdcall` 调**：双方互相推诿谁都不清栈——**每次调用泄漏 12 字节栈空间**！单次调用如果函数末尾有 `leave`（`mov esp, ebp; pop ebp`）可能侥幸掩盖，但一旦放在循环里调用几万次，就会直接触发 **Stack Overflow（栈溢出崩溃）**！
> - **避坑铁律**：在 32 位 Windows 下使用 `GetProcAddress` 获取 WinAPI 地址时，函数指针类型定义**必须显式加上 `WINAPI` 或 `__stdcall`**（例如 `typedef int (WINAPI *MsgBoxFn)(HWND, LPCSTR, LPCSTR, UINT);`），切不可省略！

---

## 课后动手小练习

### 练习 1：反汇编“破案”——区分 `cdecl` 与 `stdcall` 并还原参数个数

下面是一段 32 位 Windows 可执行文件的反汇编片段（Intel 语法）。请回答：
1. `sub_401000` 和 `sub_401050` 分别使用什么调用约定？各自接收几个 4 字节整数参数？
2. 执行完 `0x401118`（`add esp, 0x08`）之后、`0x40111b` 之前，整个调用过程中 `ESP` 相对 `0x401100` 入口前的净变化量是多少？

```asm
; === 主调函数片段 ===
0x401100:  push   0x40
0x401102:  push   0x30
0x401104:  push   0x20
0x401106:  push   0x10
0x401108:  call   sub_401000
0x40110d:  push   eax
0x40110e:  push   0x99
0x401113:  call   sub_401050
0x401118:  add    esp, 0x08
0x40111b:  mov    ebx, eax
...

; === 两个被调函数的结尾指令 ===
sub_401000 结尾:
0x40103a:  pop    ebp
0x40103b:  ret    0x10

sub_401050 结尾:
0x40107e:  pop    ebp
0x40107f:  ret
```

<details><summary>点击查看参考答案与解析</summary>

1. **调用约定与参数个数判定**：
   - **`sub_401000` 是 `stdcall` 约定，接收 4 个 4 字节参数**（`0x10, 0x20, 0x30, 0x40`）：
     - 证据 1：其结尾是 `ret 0x10`（由被调方清理 `0x10 = 16` 字节 = `4` 个 4 字节参数）；
     - 证据 2：调用点 `0x401108: call sub_401000` 之后没有任何 `add esp`，直接把返回值 `eax` 压栈给下一个函数用。
   - **`sub_401050` 是 `cdecl` 约定，接收 2 个 4 字节参数**（第 1 参是 `0x99`，第 2 参是 `sub_401000` 的返回值 `eax`）：
     - 证据 1：其结尾是无操作数的普通 `ret`（机器码 `C3`）；
     - 证据 2：调用点 `0x401113: call sub_401050` 紧接着执行 `0x401118: add esp, 0x08`（主调方亲自清理 `8` 字节 = `2` 个 4 字节参数）。
   - 对应的 C 语言嵌套调用语句为：`ebx = sub_401050(0x99, sub_401000(0x10, 0x20, 0x30, 0x40));`（注意从右向左入栈：先 `push eax` 是第 2 参，后 `push 0x99` 是第 1 参！）。
2. **`ESP` 净变化量 = `0`（完全平衡）**：
   - 压入 4 个参数：`ESP -= 16`
   - `call sub_401000` 压入返回地址（`-4`），函数内部 `ret 0x10` 弹出返回地址（`+4`）并清理参数（`+16`）→ 返回到 `0x40110d` 时 `ESP` 净变化为 **`0`**；
   - 压入 2 个参数：`ESP -= 8`；`call sub_401050` 与内部 `ret` 抵消（`-4 + 4 = 0`）；随后 `add esp, 0x08`（`+8`）→ `ESP` 净变化再次回归 **`0`**。

</details>

---

### 练习 2：为什么 32 位栈帧中 `va_start(ap, count)` 只需要一条 `lea eax, [ebp+0xc]`，而 64 位 Linux 下却复杂得多？

结合第 27 课（System V AMD64）与本课（32 位 `cdecl`）的知识，分析两者的核心区别。

<details><summary>点击查看参考答案与解析</summary>

1. **在 32 位 `cdecl` 下**：
   - 所有参数（无论固定参数还是可变参数、无论整数还是浮点）全部按从右向左顺序连续压在栈上；
   - 固定参数 `count` 必在 `[ebp+0x8]`，紧挨着它的下一个地址 `[ebp+0xc]` 必然是第一个可变参数，之后的变参按 `+4`（若为 `double` 则 `+8`）严格顺序排在更高地址；
   - 因此 `va_list` 本质上就是一个简单的 **`char *` 指针**，初始化只需一条 `lea eax, [ebp+0xc]`，取下一个参数只需解引用并指针自增！
2. **在 64 位 Linux（System V AMD64）下**：
   - 前 6 个整数参数放在 `RDI/RSI/RDX/RCX/R8/R9`，前 8 个浮点参数放在 `XMM0–XMM7`，只有超出的部分才落在栈上！
   - 当进入可变参数函数时，前几个变参分散在两套完全不同的物理寄存器组里，并没有连续躺在栈上！
   - 因此编译器不得不在变参函数入口（根据 `AL` 的值）先开辟一块“寄存器保存区（Register Save Area）”把未用的整数和 XMM 寄存器统统保存到栈上，并用一个包含 4 个字段（`gp_offset`, `fp_offset`, `overflow_arg_area`, `reg_save_area`）的 24 字节结构体来充当 `va_list`——每次 `va_arg` 都要先判断参数还在寄存器保存区还是已经溢出到了调用者栈上，逻辑远比 32 位复杂！
   - （反观 64 位 Windows Microsoft x64，正是靠 **32 字节 Shadow Space** 把 `RCX/RDX/R8/R9` 归位成与第 5 参连续的内存块，才重新保住了“单个 `char *` 指针做 `va_list`”的简洁性！）

</details>

---

### 练习 3：本地动手验证——观察变参函数强标 `stdcall` 时 GCC 的自动回退与 `ret` 机器码

在本地 Linux 终端中，尝试给本课 `cc32_demo.c` 中的可变参数函数 `sum_var` 强行把 `__attribute__((cdecl))` 改成 `__attribute__((stdcall))`，然后用 `gcc -m32 -Wall -O0 -fno-pic -mpreferred-stack-boundary=2 -c` 编译它：
1. 观察 GCC 是否报错/警告，以及实际生成的汇编发生了什么变化？
2. 用 `objdump -d -M intel` 检查编译生成的 `sum_var` 末尾究竟是 `ret`（`c3`）还是 `ret imm16`（`c2 xx xx`）？实验结束后删除 `/tmp` 下的临时文件。

<details><summary>点击查看参考答案与解析</summary>

在终端运行以下可复现实验命令（末尾自动清理 `/tmp`）：

```bash
cat << 'EOF' > /tmp/stdcall_var_test.c
#include <stdarg.h>

__attribute__((stdcall, noinline))
int bad_stdcall_var(int count, ...) {
    va_list ap;
    va_start(ap, count);
    int total = 0;
    for (int i = 0; i < count; i++) total += va_arg(ap, int);
    va_end(ap);
    return total;
}

int test_call(void) {
    return bad_stdcall_var(2, 100, 200);
}
EOF
gcc -m32 -Wall -O0 -fno-pic -fno-stack-protector -mpreferred-stack-boundary=2 -c /tmp/stdcall_var_test.c -o /tmp/stdcall_var_test.o
objdump -d -M intel /tmp/stdcall_var_test.o
rm -f /tmp/stdcall_var_test.c /tmp/stdcall_var_test.o
```

**实验结论与原理解析**：
1. 哪怕程序员强行给可变参数函数标上 `__attribute__((stdcall))`（在 MSVC 上给变参标 `__stdcall` 也一样），编译器因为深知 `stdcall` 从物理指令层面就不可能支撑可变长度的 `ret imm16`，会**静默退化回 `cdecl`**（某些编译器或开启更严格检查时会直接提示 `stdcall` 对变参函数无效并自动回退为 `cdecl`）。
2. 查看 `objdump` 输出可以铁证如山地看到：`bad_stdcall_var` 结尾依然是单字节 **`c3 (ret)`**，且 `test_call` 在 `call` 之后依然生成了 **`83 c4 0c (add esp, 0xc)`** 由调用者清理栈！这从编译器源码层面再次印证了“可变参数函数在 32 位 x86 下只能由 Caller 清理”的铁律。

</details>

<!-- NEXT_STEP_NAV_START -->
---

> ⬅️ 上一课：[函数调用约定全景剖析](./27-function-parameters-callingconventions-architecture-1001-x.md) ｜ 📖 [本课目录](./README.md) ｜ ➡️ 下一课：[32 位调用约定深度解析（下）：`stdcall`、`fastcall`、`this…](./29-function-parameters-32-bit-calling-conventions-part-2-arch.md)
