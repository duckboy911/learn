# 逆向必备 x86 底层核心回炉复习（2013 Day1 P2: Intro to REing Software - Refresher）

> 📍 **当前位置**：[首页](../../README.md) › [🧭 通关向导](../../LEARNING-PATH.md) › [阶段 4](../README.md) › [4.4 经典软件逆向方法论（OST 2013）](./README.md) › 第 2 / 24 课

> | 项目 | 内容 |
> | :--- | :--- |
> | **所属阶段** | [阶段 4：系统化静态/动态分析 + Windows PE/x64dbg 过渡 + 刷题通关](../README.md) |
> | **所属课程** | [4.4 OST — Intro Reverse Engineering Software](./README.md)（第 2 / 24 课） |
> | **原视频 / 课程直达** | [YouTube 原视频（30:03）](https://www.youtube.com/watch?v=Q4RPqBh_lfg&list=PLUFkSN0XLZ-nXcDG89jS9iqKBnNHmz7Qw&index=2) ｜ [OST 官方课程页面](http://www.OpenSecurityTraining.info/IntroductionToReverseEngineering.html) |
> | **时长 / 范围** | 30:03（Day 1 Part 2：x86 架构、栈帧、调用约定与条件分支核心回炉） |
> | **前置知识** | [01 什么是软件逆向工程？](./01-2013-day1-p1-intro-to-reing-software-what-is-reverse-engin.md)、阶段 2 Intel x86/x86-64 汇编基础、C 语言指针与有符号整数补码 |
> | **资料溯源与严谨度标注** | 基于本集原视频元数据与对应核心逆向技术原理编写，原样本逐帧细节与偏移请对照原视频；文中 32 位调用约定、有符号/无符号分支对比及 GDB 标志位追踪示例均在 Ubuntu 24.04（GCC 13.3 + GDB 15.0）下本地实测验证 |

> [!NOTE]
> **架构与时代演进提示**：本节对应 OST 2013 课程长达 30 分钟的底层核心回炉（Refresher），**原课基于 32 位 x86（`EAX/ESP/EBP`、`cdecl`/`stdcall`）与经典工具演示，本教材在忠实还原方法论的同时补充现代 64 位 x86-64 / Ghidra 对照视角**。学完本课后，你在面对老旧 32 位 PE/ELF 样本与现代 64 位程序时，都能秒级建立起同一套底层直觉。

---

## 本节学习目标

学完本课后，你将能够：

1. 熟练辨识 32 位 x86 通用寄存器（`EAX`～`EDI`、`ESP`、`EBP`、`EIP`、`EFLAGS`）与其 64 位扩展（`RAX`～`R15`）的位宽切分关系、**调用者保存（Caller-saved）与被调用者保存（Callee-saved）**规则，以及**小端序（Little-Endian）**内存读写规律。
2. 在不查阅参考书的情况下，准确画出函数调用前后完整的**栈帧（Stack Frame）**内存布局，清晰解释 `PUSH`/`POP`/`CALL`/`LEAVE`/`RET`/`RET imm16` 对栈顶与指令指针的精确影响。
3. 一眼区分 Intel 复杂内存寻址 `[base + index*scale + disp]` 中 **`MOV`（取值）与 `LEA`（取址/快速算术）** 的本质差异。
4. 通过观察实参传递方式与平栈责任，在反汇编中准确识别 **`cdecl`、`stdcall`、`fastcall`** 以及现代 **System V AMD64 / Windows x64** 调用约定。
5. 掌握 `CMP`/`TEST` 对 **`EFLAGS`（`ZF`/`SF`/`CF`/`OF`）** 的影响，并利用有符号跳转（`JG`/`JLE`）与无符号跳转（`JA`/`JBE`）的分水岭，从汇编反向推断原始 C 变量类型及识别有符号性安全缺陷。

---

## 核心英文术语对照表

| 英文术语 | 中文含义 | 本课核心理解 |
| :--- | :--- | :--- |
| **General-Purpose Register (GPR)** | 通用寄存器 | CPU 内部极高速的临时存储单元；32 位 x86 有 8 个（`EAX`–`EDI`、`ESP`、`EBP`），x86-64 扩展至 16 个 |
| **Instruction Pointer (`EIP`/`RIP`)** | 指令指针寄存器 | 永远指向 CPU 下一条即将抓取并执行的指令地址；不能用 `mov` 直接改写，只能经由跳转、`call` 或 `ret` 改变 |
| **Little-Endian** | 小端序 | x86/x86-64 采用的字节存放规则：数据的最低有效字节（LSB）存放在较低的内存地址中 |
| **Stack Frame** | 栈帧 | 每次函数调用在运行栈上划出的专属工作区，存放返回地址、旧帧指针、局部变量与溢出参数 |
| **Function Prologue / Epilogue** | 函数序言 / 尾声 | 函数开头建立栈帧（`push ebp; mov ebp, esp; sub esp, N`）与结尾销毁栈帧（`leave; ret`）的标准指令模板 |
| **Calling Convention (ABI)** | 调用约定 | 规定参数如何传递（栈或寄存器）、返回值放在哪、以及由谁清理栈空间（调用者或被调用者）的二进制契约 |
| **Caller-saved vs. Callee-saved** | 调用者保存 / 被调者保存 | 前者（易失寄存器）在函数调用后可能被改写；后者（非易失寄存器）若被调函数要使用，必须在退出前压栈恢复原值 |
| **Stack Cleanup（平栈）** | 栈平衡清理 | 函数返回后释放本次调用压入的栈参数；`cdecl` 由调用者执行 `add esp, N`，`stdcall`/`fastcall` 由被调者执行 `ret N` |
| **Effective Address (`LEA`)** | 有效地址加载 | `lea` 借用地址生成单元计算 `[base + index*scale + disp]` 的结果并存入目标寄存器，**绝不真正访问内存** |
| **EFLAGS / RFLAGS** | 标志寄存器 | 记录上一条算术/逻辑/比较指令状态位的寄存器，逆向最常关注 `ZF`（零）、`SF`（符号）、`CF`（进/借位）、`OF`（溢出） |
| **Signed vs. Unsigned Jump** | 有符号 / 无符号条件跳转 | 同一条 `cmp` 指令之后，`jg/jl` 按有符号补码解读结果，而 `ja/jb` 按无符号数解读结果，是恢复变量类型的关键锚点 |
| **Red Zone（红区）** | 系统 V 栈顶保留区 | Linux 64 位 System V ABI 特有规则：叶子函数可直接使用 `[rsp-128]` 范围内的 128 字节而无需先执行 `sub rsp` |

---

## 一、逆向读函数的“五步快检清单”：为什么 30 分钟回炉如此关键

OST 将 *Introductory Intel x86* 列为本课程的强制前置要求，却依然在 Day 1 Part 2 花费整整 30 分钟做 **Refresher（核心回炉）**。原因非常现实：**正向学汇编时，你关注的是“怎么写出合法指令”；而做逆向分析时，你必须反向练出“看一眼汇编就立刻还原出 C 语义骨架”的条件反射**。

面对一个陌生函数（例如后续 Binary Bomb 的 `phase_1`～`phase_6` 或任何真实闭源样本），经验丰富的分析师都会在脑中快速过一遍下面这套“五步快检流水线”——而它的每一步，都恰好对应本课回炉的五大底座知识：

```mermaid
flowchart TD
    S1["第一步 看序言与尾声\n确认 32位/64位 栈帧大小与保存寄存器"] --> S2["第二步 辨认调用约定\n定位实参来源与平栈方式"]
    S2 --> S3["第三步 梳理数据流\n区分小端序常量 MOV取值 与 LEA寻址"]
    S3 --> S4["第四步 解读标志与分支\n识别 CMP/TEST 与有符号/无符号跳转"]
    S4 --> S5["第五步 核对返回值与副作用\n检查 EAX/RAX 返回值与指针写回"]
```

如果这五个环节中任何一个还停留在“模糊查表”阶段，打开 IDA Pro 或 Ghidra 看到几十行汇编就会迅速卡壳；反之，只要把本节的五个板块吃透，后续几乎所有 C 编译出来的常规代码都会变得像透明玻璃一样清晰。

---

## 二、寄存器体系、子寄存器切分与小端序（Little-Endian）

### 1. 寄存器位宽重叠关系（64 / 32 / 16 / 8 位）

x86 架构为了保持近半个世纪的向后兼容，把不同宽度的寄存器嵌套在同一块物理存储空间中。理解这种**子寄存器别名（Sub-register Aliasing）**极其重要——因为汇编里给 `al` 赋值会悄悄改变 `eax` 的低 8 位！

```text
 63                              32 31              16 15       8 7        0
+----------------------------------+------------------+----------+----------+
|             RAX 高 32 位         |   EAX 高 16 位   |    AH    |    AL    |
+----------------------------------+------------------+----------+----------+
|                                  |<-------- AX (16-bit) ------->|
|                                  |<------------ EAX (32-bit) ------------>|
|<------------------------------- RAX (64-bit) ---------------------------->|
```

在 32 位 x86 逆向中，你最常打交道的 8 个通用寄存器与 2 个专用寄存器，以及它们在 64 位中的对应职责如下表所示：

| 32 位寄存器 | 64 位扩展 | 传统语义与逆向高频用途 | 32 位 `cdecl`/`stdcall` 易失性 | 64 位 System V (Linux) 易失性 | 64 位 Windows x64 易失性 |
| :--- | :--- | :--- | :--- | :--- | :--- |
| **`EAX`** | `RAX` | 累加器；**整数/指针返回值**几乎永远放在这里 | Caller-saved（易失） | Caller-saved（易失） | Caller-saved（易失） |
| **`EBX`** | `RBX` | 基址寄存器；常用来跨函数调用持久保存变量 | **Callee-saved（须恢复）** | **Callee-saved（须恢复）** | **Callee-saved（须恢复）** |
| **`ECX`** | `RCX` | 计数器（循环/`rep`）；`fastcall`/`thiscall` 首参；Win64 第 1 参 | Caller-saved（易失） | Caller-saved（第 4 参） | Caller-saved（第 1 参） |
| **`EDX`** | `RDX` | 数据寄存器；配合 `EAX` 做 64 位乘除；`fastcall` 第 2 参 | Caller-saved（易失） | Caller-saved（第 3 参） | Caller-saved（第 2 参） |
| **`ESI`** | `RSI` | 源变址（字符串拷贝源地址）；System V 第 2 参 | **Callee-saved（须恢复）** | Caller-saved（第 2 参） | **Callee-saved（须恢复）** |
| **`EDI`** | `RDI` | 目的变址（字符串拷贝目标地址）；System V 第 1 参 | **Callee-saved（须恢复）** | Caller-saved（第 1 参） | **Callee-saved（须恢复）** |
| **`EBP`** | `RBP` | 栈帧基址指针（Frame Pointer）；锚定参数与局部变量 | **Callee-saved（须恢复）** | **Callee-saved（须恢复）** | **Callee-saved（须恢复）** |
| **`ESP`** | `RSP` | 栈顶指针（Stack Pointer）；永远指向栈顶有效数据 | 栈维护专用 | 栈维护专用 | 栈维护专用 |
| **`EIP`** | `RIP` | 指令指针；控制流当前执行位置 | CPU 专用 | CPU 专用（且支持 RIP 相对寻址） | CPU 专用（且支持 RIP 相对寻址） |
| **`EFLAGS`** | `RFLAGS` | 状态标志寄存器（`ZF`/`SF`/`CF`/`OF` 等） | 算术与比较指令更新 | 算术与比较指令更新 | 算术与比较指令更新 |

> [!TIP]
> **逆向视角衔接（x86-64 隐藏细节）**：在 64 位汇编中，你会经常看到编译器为了给 64 位寄存器清零而写 `xor eax, eax`（32 位指令）而不是 `xor rax, rax`！这是因为 x86-64 规定：**任何向 32 位寄存器（如 `eax`）写入结果的指令，都会由硬件自动把对应 64 位寄存器（`rax`）的高 32 位清零**，且机器码少占 1 字节的 REX 前缀。但要小心：写入 16 位（`ax`）或 8 位（`al`/`ah`）时，高字节会**原封不动保留**！

### 2. 小端序（Little-Endian）：十六进制转储必考直觉

Intel x86 / x86-64 是典型的**小端序（Little-Endian）**架构：**低位字节存放在低内存地址，高位字节存放在高内存地址**。假设 C 代码中有一个 32 位整数 `uint32_t magic = 0x12345678;` 存放在地址 `0x0040A000`：

```text
数值逻辑视角（人类阅读）:  0x12    34    56    78
                         (MSB)               (LSB)
                               \    |    |    /
                                v   v    v   v
真实内存字节视角（x86） : +------+------+------+------+
                         | 0x78 | 0x56 | 0x34 | 0x12 |
                         +------+------+------+------+
内存地址（从低到高增长） :  +0     +1     +2     +3
                        0x40A000 ...         0x40A003
```

而 ASCII 字符串（如 `"ABCD"`）是逐字节顺序排列的数组，因此 `A(0x41)` 在 `+0`、`B(0x42)` 在 `+1`、`C(0x43)` 在 `+2`、`D(0x44)` 在 `+3`——**不受小端序翻转影响**。但如果你在反汇编里看到一条直接把 4 字节 ASCII 常量装入栈的指令 `mov DWORD PTR [ebp-0x8], 0x44434241`，按小端序落盘到内存后依次是 `41 42 43 44`，读出来恰好就是字符串 `"ABCD"`！这在恶意软件隐藏字符串（Stack Strings）和 CTF 逆向题中极常见。

---

## 三、栈帧生命周期全景图与 Intel 寻址模式（`MOV` vs `LEA`）

### 1. 栈向低地址生长，以及 32 位 vs 64 位栈帧布局对照

在 x86/x86-64 中，栈（Stack）是后进先出（LIFO）的内存区域，且**栈顶（`ESP`/`RSP`）向低地址方向生长**：
- **`PUSH src`**：先把 `ESP` 减 4（64 位 `RSP` 减 8），再把 `src` 写入新的栈顶 `[ESP]`；
- **`POP dst`**：先从栈顶 `[ESP]` 读出数据送入 `dst`，再把 `ESP` 加 4（64 位 `RSP` 加 8）；
- **`CALL target`**：严格等价于两步原子动作——① `PUSH 下一条指令地址（返回地址）`；② `JMP target`；
- **`LEAVE`**：函数退出前的经典单字节清理指令，严格等价于 ① `MOV ESP, EBP`（一键释放全部局部变量）；② `POP EBP`（恢复调用者的旧帧基址）；
- **`RET`**：严格等价于 `POP EIP`（从栈顶弹出返回地址并跳回调用者）；
- **`RET imm16`**（例如 `ret 0x8`）：先执行 `POP EIP` 返回调用者，**紧接着自动执行 `ADD ESP, imm16`** 把调用者压入的栈参数一并清掉！

下面这张精确对齐的栈帧对比图，建议你在阅读所有 32 位与 64 位反汇编时常备手边：

```text
    === 32 位 x86 经典栈帧 (cdecl/stdcall) ===         === 64 位 Linux System V 栈帧 ===
    高地址 (High Memory)                              高地址 (High Memory)
   +-------------------------------+                 +-------------------------------+
   |  [ebp+0x0c]  第 2 个参数 arg2  | (4 字节)        |  [rbp+0x10]  第 7 个参数 arg7  | (8 字节)
   +-------------------------------+                 +-------------------------------+
   |  [ebp+0x08]  第 1 个参数 arg1  | (4 字节)        |  [rbp+0x08]  返回地址 Saved RIP| (8 字节)
   +-------------------------------+                 +-------------------------------+
   |  [ebp+0x04]  返回地址 Saved EIP| (4 字节)        |  [rbp+0x00]  旧帧基址 Saved RBP| <--- RBP
   +-------------------------------+                 +-------------------------------+
   |  [ebp+0x00]  旧帧基址 Saved EBP| <--- EBP        |  [rbp-0x04]  局部变量 / 溢出区 |
   +-------------------------------+                 |  [rbp-0x08]  (前6参常先暂存此) |
   |  [ebp-0x04]  局部变量 local_1  |                 |  ...                          |
   +-------------------------------+                 +-------------------------------+
   |  [ebp-0x08]  局部变量 local_2  |                 |  [rsp+0x00]  当前栈顶          | <--- RSP
   +-------------------------------+                 +-------------------------------+
   |  [esp+0x00]  当前栈顶          | <--- ESP        (注: 叶子函数可在 rsp-128 红区暂存)
   +-------------------------------+
    低地址 (Low Memory，栈生长方向 ↓)                   低地址 (Low Memory，栈生长方向 ↓)
```

抓住这个核心铁律，你的读码速度立刻翻倍：
- **正偏移 `[ebp + 正数]`**（如 `[ebp+0x8]`、`[ebp+0xc]`）：在 32 位栈帧中**永远是传进来的函数参数**（64 位中 `[rbp+0x10]` 及以上是超过寄存器上限的溢出参数）；
- **负偏移 `[ebp - 正数]`**（如 `[ebp-0x4]`、`[ebp-0x10]`）：**永远是当前函数的局部变量**（或在 64 位 `-O0` 中用于暂存 `edi`/`esi` 寄存器参数的本地栈槽）。

### 2. Intel 内存寻址与 `MOV` vs `LEA` 的本质分水岭

在 Intel 语法（OST 原课与 IDA Pro/Ghidra/x64dbg 默认风格）中，方括号 `[...]` 表示内存寻址，其最完整形态称为 **SIB（Scale-Index-Base）寻址**：

```text
[ Base寄存器 + Index寄存器 * Scale(1/2/4/8) + Displacement(常数偏移) ]
```

这种寻址天生就是为 C 语言数组和结构体量身定做的：例如遍历 `int arr[]`（每个元素 4 字节）时，`[eax + ecx*4]` 直接对应 `arr[ecx]`；访问结构体数组中第 `i` 个元素的第 `0x10` 字节字段时，`[ebx + esi*8 + 0x10]` 一条指令直达。

但初学者在逆向中最常栽跟头的地方，是把 **`MOV`** 与 **`LEA`** 混为一谈：

| 指令 | 操作语义（类比 C 语言） | 是否真的读写内存？ | 典型逆向含义 |
| :--- | :--- | :---: | :--- |
| `mov eax, DWORD PTR [ebx + ecx*4]` | `eax = *(uint32_t *)(ebx + ecx*4);` | **是（解引用）** | 从数组或指针指向的内存地址里取出 4 字节真实数值 |
| `lea eax, [ebx + ecx*4]` | `eax = (uintptr_t)(ebx + ecx*4);` | **否（只算地址）** | ① 计算 `&arr[ecx]` 传指针参数；② 编译器借壳做快速乘法/加法（如 `lea eax, [rdi+rdi*2]` = `rdi*3`） |

来看一段实测反汇编：假设 C 函数为 `int fetch_slot(const int *arr, int idx) { return arr[idx]; }`，用 `gcc -m32 -O0 -fno-pic -c` 编译后：

```nasm
0000002e <fetch_slot>:
  2e:   55                      push   ebp
  2f:   89 e5                   mov    ebp,esp
  31:   8b 45 0c                mov    eax,DWORD PTR [ebp+0xc] ; 取出第 2 参 idx
  34:   8d 14 85 00 00 00 00    lea    edx,[eax*4+0x0]         ; 纯算术：edx = idx * 4（并未访问 0x0 空指针！）
  3b:   8b 45 08                mov    eax,DWORD PTR [ebp+0x8] ; 取出第 1 参 arr 基址
  3e:   01 d0                   add    eax,edx                 ; eax = arr + idx * 4（元素地址）
  40:   8b 00                   mov    eax,DWORD PTR [eax]     ; 真正解引用：eax = *eax（读取 int 元素）
  42:   5d                      pop    ebp
  43:   c3                      ret
```

看到 `34` 行的 `lea edx, [eax*4+0x0]` 了吗？如果它是一条 `mov` 指令，访问近零地址 `0x0` 立刻就会触发段错误（Segmentation Fault）崩溃；正因为它是 `lea`，CPU 根本不碰内存，纯粹把地址计算器当作“免费乘法器”算出了字节偏移 `idx * 4`！

---

## 四、实战识别调用约定：`cdecl`、`stdcall`、`fastcall` 与现代 64 位 ABI

OST 课程大纲把 **“Identifying calling conventions（识别调用约定）”** 列为独立核心专题。为什么？因为在逆向没有源码的二进制时，如果你连某个函数吃几个参数、参数从哪传进来都判错，整条数据流分析都会南辕北辙。

### 1. 六大主流调用约定全景速查表

| 调用约定 | 常见平台与场景 | 参数传递方式 | 栈参数入栈顺序 | 平栈责任方（关键识别特征！） | 返回值 |
| :--- | :--- | :--- | :--- | :--- | :--- |
| **`cdecl`** | 32 位 C/C++ 默认（Linux GCC、MSVC、支持 `printf` 变参） | 全部通过栈传递 | 从右到左 | **调用者（Caller）**：`call` 之后紧跟 `add esp, N` | `EAX`（64 位用 `EDX:EAX`） |
| **`stdcall`** | **32 位 Windows API（Win32 API）绝大多数函数** | 全部通过栈传递 | 从右到左 | **被调者（Callee）**：函数末尾使用 `ret N` | `EAX` |
| **`fastcall`** | 32 位高性能内部函数 / 部分编译器优化 | 前 2 参用 **`ECX`、`EDX`**，其余走栈 | 剩余参数从右到左 | **被调者（Callee）**：函数末尾用 `ret N` 清理栈参数 | `EAX` |
| **`thiscall`** | 32 位 MSVC C++ 成员函数 | `this` 对象指针走 **`ECX`**，其余走栈 | 剩余参数从右到左 | **被调者（Callee）**：`ret N`（变参函数例外） | `EAX` |
| **System V AMD64** | **64 位 Linux / macOS / BSD 标准 ABI** | 前 6 整型参：`RDI, RSI, RDX, RCX, R8, R9`；第 7+ 走栈 | 第 7+ 参从右到左 | **调用者（Caller）**：`add rsp, N` | `RAX`（128 位用 `RDX:RAX`） |
| **Windows x64** | **64 位 Windows（含所有现代 64 位 WinAPI）** | 前 4 整型参：`RCX, RDX, R8, R9`；第 5+ 走栈 | 第 5+ 参从右到左 | **调用者（Caller）**，且必须预留 **32 字节 Shadow Space** | `RAX` |

### 2. 本地实测实验 1：一眼分辨 32 位三大约定与 64 位 System V

我们在 `/tmp` 编写两个无头文件依赖的 C 源文件，分别编译成 32 位与 64 位目标文件，亲眼核对不同调用约定在反汇编中的“铁证签名”：

```c
/* 文件：cc_demo.c —— 32 位 cdecl / stdcall / fastcall 同屏对比实验 */
int __attribute__((cdecl)) sum_cdecl(int a, int b) {
    return a + b;
}

int __attribute__((stdcall)) sum_stdcall(int a, int b) {
    return a + b;
}

int __attribute__((fastcall)) sum_fastcall(int a, int b, int c) {
    return a + b + c;
}

int dispatch_calls(void) {
    int r1 = sum_cdecl(10, 20);
    int r2 = sum_stdcall(30, 40);
    int r3 = sum_fastcall(50, 60, 70);
    return r1 + r2 + r3;
}
```

```c
/* 文件：cc_sysv64.c —— 64 位 Linux System V AMD64（7 参数溢出测试） */
int sum_seven(int a, int b, int c, int d, int e, int f, int g) {
    return a + b + c + d + e + f + g;
}

int call_seven(void) {
    return sum_seven(1, 2, 3, 4, 5, 6, 7);
}
```

执行编译与反汇编命令：

```bash
gcc -m32 -O0 -fno-pic -fno-stack-protector -c cc_demo.c -o cc_demo_32.o
objdump -d -M intel cc_demo_32.o

gcc -O0 -fno-stack-protector -c cc_sysv64.c -o cc_sysv64.o
objdump -d -M intel cc_sysv64.o
```

#### 实测反汇编对比 A：32 位三种被调函数的结尾与调用点

```nasm
; --- 被调函数结尾特征对比 ---
00000000 <sum_cdecl>:
   0:   55                      push   ebp
   1:   89 e5                   mov    ebp,esp
   3:   8b 55 08                mov    edx,DWORD PTR [ebp+0x8]  ; 参数 a
   6:   8b 45 0c                mov    eax,DWORD PTR [ebp+0xc]  ; 参数 b
   9:   01 d0                   add    eax,edx                  ; 返回值 = a + b
   b:   5d                      pop    ebp
   c:   c3                      ret                             ; 【cdecl 特征】普通 ret，不平栈！

0000000d <sum_stdcall>:
   ... (函数体与 sum_cdecl 完全一致) ...
  18:   5d                      pop    ebp
  19:   c2 08 00                ret    0x8                      ; 【stdcall 特征】被调者自清 8 字节栈参数！

0000001c <sum_fastcall>:
  1c:   55                      push   ebp
  1d:   89 e5                   mov    ebp,esp
  1f:   83 ec 08                sub    esp,0x8
  22:   89 4d fc                mov    DWORD PTR [ebp-0x4],ecx  ; 【fastcall 特征】第 1 参来自 ecx
  25:   89 55 f8                mov    DWORD PTR [ebp-0x8],edx  ; 【fastcall 特征】第 2 参来自 edx
  ...
  30:   8b 45 08                mov    eax,DWORD PTR [ebp+0x8]  ; 第 3 参 c 从栈上 [ebp+0x8] 读入
  33:   01 d0                   add    eax,edx
  35:   c9                      leave
  36:   c2 04 00                ret    0x4                      ; 【fastcall 特征】仅清理栈上的 1 个参数（4 字节）！

; --- 调用者 dispatch_calls 中的三处调用点对比 ---
00000039 <dispatch_calls>:
  ...
  ; (1) 调用 sum_cdecl(10, 20)：右到左压栈 + 调用后主动 add esp, 0x8
  3f:   6a 14                   push   0x14                     ; 压入右参 20
  41:   6a 0a                   push   0xa                      ; 压入左参 10
  43:   e8 fc ff ff ff          call   44 <dispatch_calls+0xb>  ; 调用 sum_cdecl（链接前重定位占位）
  48:   83 c4 08                add    esp,0x8                  ; 【铁证】调用者平栈 8 字节 -> 确认 cdecl！
  4b:   89 45 fc                mov    DWORD PTR [ebp-0x4],eax  ; r1 = 返回值

  ; (2) 调用 sum_stdcall(30, 40)：右到左压栈 + 调用后没有 add esp！
  4e:   6a 28                   push   0x28                     ; 压入右参 40
  50:   6a 1e                   push   0x1e                     ; 压入左参 30
  52:   e8 fc ff ff ff          call   53 <dispatch_calls+0x1a> ; 调用 sum_stdcall
  57:   89 45 f8                mov    DWORD PTR [ebp-0x8],eax  ; 【铁证】紧接无 add esp -> 确认 stdcall！

  ; (3) 调用 sum_fastcall(50, 60, 70)：第 3 参入栈，前 2 参走 ecx/edx，无 add esp
  5a:   6a 46                   push   0x46                     ; 压入第 3 参 70
  5c:   ba 3c 00 00 00          mov    edx,0x3c                 ; 第 2 参 60 装入 edx
  61:   b9 32 00 00 00          mov    ecx,0x32                 ; 第 1 参 50 装入 ecx
  66:   e8 fc ff ff ff          call   67 <dispatch_calls+0x2e> ; 调用 sum_fastcall
  6b:   89 45 f4                mov    DWORD PTR [ebp-0xc],eax  ; r3 = 返回值
```

#### 实测反汇编对比 B：64 位 Linux System V AMD64（7 个参数）

```nasm
000000000000003f <call_seven>:
  3f:   f3 0f 1e fa             endbr64
  43:   55                      push   rbp
  44:   48 89 e5                mov    rbp,rsp
  47:   6a 07                   push   0x7          ; 第 7 参走栈（将在被调函数中位于 [rbp+0x10]）
  49:   41 b9 06 00 00 00       mov    r9d,0x6      ; 第 6 参 -> r9d
  4f:   41 b8 05 00 00 00       mov    r8d,0x5      ; 第 5 参 -> r8d
  55:   b9 04 00 00 00          mov    ecx,0x4      ; 第 4 参 -> ecx
  5a:   ba 03 00 00 00          mov    edx,0x3      ; 第 3 参 -> edx
  5f:   be 02 00 00 00          mov    esi,0x2      ; 第 2 参 -> esi
  64:   bf 01 00 00 00          mov    edi,0x1      ; 第 1 参 -> edi
  69:   e8 00 00 00 00          call   6e <call_seven+0x2f> ; 调用 sum_seven
  6e:   48 83 c4 08             add    rsp,0x8      ; 调用者清理压栈的第 7 参（8 字节）
  72:   c9                      leave
  73:   c3                      ret
```

而且在 `sum_seven` 的实测反汇编中还有一个非常精彩的细节：函数开头只执行了 `push rbp; mov rbp, rsp`，**根本没有 `sub rsp, ...`**，却直接往 `[rbp-0x4]` 到 `[rbp-0x18]` 写入了 6 个寄存器参数，并从 `[rbp+0x10]` 读取了第 7 参 `g`！这就是 Linux 64 位 System V ABI 特有的 **128 字节红区（Red Zone）优化**——叶子函数（不再调用其他函数的函数）被允许直接借用 `rsp` 下方 128 字节空间而省去调整栈指针的指令。

> [!TIP]
> **逆向视角衔接**：为什么只有 `cdecl` 可以支持像 `printf(fmt, ...)` 这样的可变参数函数，而 `stdcall` 不行？思考一秒就懂：因为 `stdcall` 要求被调函数自己写死 `ret N` 来平栈，但 `printf` 编译时根本不知道调用者这次会传 2 个还是 8 个参数！只有调用者自己清楚压了几个参数，所以变参函数必须由调用者用 `add esp, N` 负责平栈。这也是在 Ghidra/IDA 里迅速判断未知函数是否可能为变参函数的捷径。

---

## 五、标志位（EFLAGS）与条件跳转：从汇编反推有符号与无符号类型

控制流（`if`/`else`/`while`/`for`）在汇编层面全部退化为两步组合拳：**① 设置标志位（通常是 `CMP` 或 `TEST`）→ ② 根据标志位执行条件跳转（`Jcc`）**。

### 1. `CMP` 与 `TEST` 的底层本质

- **`cmp A, B`**：在 CPU 内部秘密执行一次 **`A - B`**，**丢弃差值（不改动 `A` 和 `B`）**，仅根据减法结果更新 `EFLAGS`：
  - **`ZF`（Zero Flag，零标志）**：若 `A == B`（差为 0），则 `ZF = 1`；
  - **`SF`（Sign Flag，符号标志）**：差值的最高位（MSB）为 1（负数）时，`SF = 1`；
  - **`CF`（Carry Flag，无符号借位标志）**：把 `A` 和 `B` 当作**无符号数**相减发生借位（`A < B`）时，`CF = 1`；
  - **`OF`（Overflow Flag，有符号溢出标志）**：把 `A` 和 `B` 当作**有符号补码**相减发生溢出时，`OF = 1`。
- **`test A, B`**：秘密执行按位与 **`A & B`**，丢弃结果并更新 `ZF`/`SF`（同时把 `CF`/`OF` 清零）。逆向中最经典的惯用法是 **`test eax, eax` 后接 `jz` / `jnz`**——因为 `eax & eax == 0` 当且仅当 `eax == 0`，它比 `cmp eax, 0` 的机器码更短、执行更快，常用于判断指针是否为 `NULL` 或函数返回值是否为 `0`（失败/假）。

### 2. 有符号 vs 无符号条件跳转速查表（逆向类型恢复金矿）

| 逻辑含义（针对 `cmp A, B`） | **有符号整数（`int`）跳转助记符** | **无符号整数（`unsigned int`）跳转助记符** | 底层检测的 `EFLAGS` 条件 |
| :--- | :--- | :--- | :--- |
| 等于（`A == B`） | `je` / `jz`（Equal / Zero） | `je` / `jz`（两者通用） | `ZF == 1` |
| 不等于（`A != B`） | `jne` / `jnz` | `jne` / `jnz`（两者通用） | `ZF == 0` |
| 大于（`A > B`） | **`jg`**（Greater） | **`ja`**（Above） | 有符号：`ZF==0 && SF==OF`；无符号：`CF==0 && ZF==0` |
| 大于等于（`A >= B`） | **`jge`**（Greater or Equal） | **`jae`**（Above or Equal） | 有符号：`SF == OF`；无符号：`CF == 0` |
| 小于（`A < B`） | **`jl`**（Less） | **`jb`**（Below） | 有符号：`SF != OF`；无符号：`CF == 1` |
| 小于等于（`A <= B`） | **`jle`**（Less or Equal） | **`jbe`**（Below or Equal） | 有符号：`ZF==1 \|\| SF!=OF`；无符号：`CF==1 \|\| ZF==1` |

记一个永不混淆的英文口诀：**有符号用 Greater / Less（G/L），无符号用 Above / Below（A/B）**！

### 3. 本地实测实验 2：用 GDB 亲眼见证相同 `EFLAGS` 走出相反分支

下面这个极简实验程序同时验证**小端序存储**与**有符号/无符号分支的本质差异**：

```c
/* 文件：flags_endian.c —— 小端序与有符号/无符号条件跳转实测 */
#include <stdio.h>
#include <stdint.h>

/* 有符号比较：编译器将生成 jle（针对取反跳过真分支） */
int check_signed(int x) {
    if (x > 10) {
        return 1;
    }
    return 0;
}

/* 无符号比较：源码仅多了一个 unsigned，编译器即改用 jbe */
int check_unsigned(unsigned int x) {
    if (x > 10U) {
        return 1;
    }
    return 0;
}

int main(void) {
    uint32_t magic = 0x12345678;
    const uint8_t *p = (const uint8_t *)&magic;
    printf("Little-Endian bytes of 0x12345678: %02X %02X %02X %02X\n",
           p[0], p[1], p[2], p[3]);

    /* 相同的位模式 0xFFFFFFFF：有符号代表 -1，无符号代表 4294967295 */
    int neg = -1;
    printf("signed(-1 > 10)   = %d\n", check_signed(neg));
    printf("unsigned(-1 > 10) = %d\n", check_unsigned((unsigned int)neg));
    return 0;
}
```

编译并使用 GDB 批处理模式单步观察 `cmp` 指令执行后的 `eflags`：

```bash
gcc -O0 -g -fno-stack-protector flags_endian.c -o flags_endian

# 启动 GDB 在两个比较指令处单步查看 edi 与 eflags
gdb -batch -ex "set disassembly-flavor intel" \
    -ex "b check_signed" -ex "b check_unsigned" \
    -ex "run" \
    -ex "x/2i \$rip" -ex "info registers edi eflags" \
    -ex "si" -ex "x/2i \$rip" -ex "info registers eflags" \
    -ex "c" \
    -ex "x/2i \$rip" -ex "info registers edi eflags" \
    -ex "si" -ex "x/2i \$rip" -ex "info registers eflags" \
    -ex "c" ./flags_endian
```

**实测 GDB 输出（关键片段）**：

```text
Little-Endian bytes of 0x12345678: 78 56 34 12

Breakpoint 1, check_signed (x=-1) at flags_endian.c:6
=> 0x555555555154 <check_signed+11>:   cmp    DWORD PTR [rbp-0x4],0xa
   0x555555555158 <check_signed+15>:   jle    0x555555555161 <check_signed+24>
edi            0xffffffff          -1
; 执行完 cmp [rbp-0x4], 0xa 之后：
=> 0x555555555158 <check_signed+15>:   jle    0x555555555161 <check_signed+24>
eflags         0x286               [ PF SF IF ]     ; CF=0, ZF=0, SF=1, OF=0 -> SF!=OF 成立，jle 跳转返回 0！
signed(-1 > 10)   = 0

Breakpoint 2, check_unsigned (x=4294967295) at flags_endian.c:13
=> 0x555555555173 <check_unsigned+11>: cmp    DWORD PTR [rbp-0x4],0xa
   0x555555555177 <check_unsigned+15>: jbe    0x555555555180 <check_unsigned+24>
edi            0xffffffff          -1
; 执行完完全相同的 cmp [rbp-0x4], 0xa 之后：
=> 0x555555555177 <check_unsigned+15>: jbe    0x555555555180 <check_unsigned+24>
eflags         0x286               [ PF SF IF ]     ; 同样的标志位！但 CF=0 且 ZF=0 -> jbe 不跳转，返回 1！
unsigned(-1 > 10) = 1
```

请停下来欣赏这组极其震撼的实测证据：**CPU 执行的 `cmp` 指令完全一致，输入位模式完全是 `0xffffffff`，甚至连 `eflags` 寄存器算出的值也分毫不差（都是 `0x286 [ PF SF IF ]`）**！决定命运的唯一分水岭，仅仅是紧随其后的那 1 个字节跳转操作码——`7e`（`jle`）还是 `76`（`jbe`）。

> [!WARNING]
> **常见坑点与避坑指南（回炉期最高频的 4 个陷阱）**：
> 1. **Intel 语法 vs AT&T 语法的方向反杀**：OST 原课、IDA Pro、Ghidra 和 x64dbg 均采用 **Intel 语法**（目标在左、源在右，如 `mov dst, src`；`cmp A, B` 计算 `A - B`）。而 Linux 下默认 `objdump -d` 和未配置时的 GDB 使用 **AT&T 语法**（带 `%` 和 `$`，且方向相反：`cmp $0xa, %eax` 计算的是 `eax - 0xa`！）。**强烈建议立刻固定使用 `objdump -d -M intel` 并在 `~/.gdbinit` 写入 `set disassembly-flavor intel`**，避免因为看反方向而误判整个分支！
> 2. **编译器对 `if` 条件取反的习惯**：C 代码写 `if (x > 10) { return 1; }`，汇编往往不是 `jg 真分支`，而是**条件取反**为 `jle 假分支`（如果不大于 10，就跳过 `return 1`）。读汇编时一定要盯着跳转目标地址看清哪边是“跳过”，不要望文生义。
> 3. **安全审计中的“有符号长度检查缺陷”**：在真实软件安全审计中，如果程序用有符号 `int len` 做上限校验（汇编出现 `cmp eax, 0x100; jg error`），却忘了检查 `len < 0`，一旦传入负数 `-1`，`jg` 不会触发，随后该负数转成无符号 `size_t` 传给 `memcpy` 就会变成超大长度引发内存破坏！识别 `jg`/`jle` vs `ja`/`jbe` 正是发现这类经典漏洞的火眼金睛。
> 4. **不要把 `[ebp-0x4]` 和 `[ebp+0x4]` 看混**：一个减号之差，前者是你的局部变量，后者是函数赖以回家的返回地址 `Saved EIP`！

---

## 课后动手小练习

### 练习 1：从 32 位反汇编反推调用约定、实参数量与参数顺序

假设你在 IDA Pro / Ghidra 中分析一个 32 位 x86 二进制文件，看到某处调用点与目标函数结尾如下（Intel 语法）：

```nasm
; 调用点（位于 caller 函数内）
00401080:  push   0x10
00401082:  push   0x5
00401084:  mov    edx, 0x2
00401089:  mov    ecx, 0x1
0040108e:  call   0x00401200
00401093:  mov    DWORD PTR [ebp-0x4], eax

; 目标函数 0x00401200 结尾
00401227:  leave
00401228:  ret    0x8
```

请回答：
1. 目标函数 `0x00401200` 使用的是哪种调用约定？判断依据是什么？
2. 它一共接收了几个参数？按 C 语言从左到右顺序写出本次调用的实参列表，并说明在函数内部 `[ebp+0x8]` 与 `[ebp+0xc]` 分别取到哪个数值。

<details>
<summary>点击查看参考答案与解析</summary>

1. **调用约定**：**`fastcall`**。
   - **依据一**：调用前将前两个参数分别装入了 `ecx` 和 `edx`；
   - **依据二**：`call` 返回后调用者**没有**执行 `add esp, ...`，而目标函数末尾用 `ret 0x8` 自行清理了 8 字节栈参数。
2. **实参数量与顺序**：
   - 共 **4 个参数**（2 个寄存器参数 + `8 / 4 = 2` 个栈参数）。
   - 遵循 `fastcall` 规则：第 1 参在 `ecx`（`1`），第 2 参在 `edx`（`2`），剩余栈参数从右到左压栈（先压最右边的 `0x10`，再压 `0x5`）。
   - 因此等价 C 调用为：`func_401200(1, 2, 5, 16);`。
   - 在函数建立栈帧后，后压入的 `0x5` 位于较低地址 `[ebp+0x8]`，先压入的 `0x10`（16）位于较高地址 `[ebp+0xc]`。

</details>

### 练习 2：安全审计实战——识别汇编中的有符号性边界校验缺陷并修复

在审计一份老旧 32 位 C 服务程序时，你在负责读取网络数据包的解析函数中看到以下片段（缓冲区固定大小为 256 字节）：

```nasm
mov    eax, DWORD PTR [ebp+0x8]   ; 读取外部传入的长度字段 len
cmp    eax, 0x100                 ; 比较 len 与 256
jle    loc_copy_data              ; 若满足条件则进入拷贝流程
mov    eax, -1                    ; 否则拒绝并返回错误码 -1
jmp    loc_exit
```

请从蓝队防御与软件安全审计视角回答：
1. 这段汇编对应的原始 C 校验逻辑存在什么安全隐患？当外部传入 `len = -1`（`0xFFFFFFFF`）时会发生什么？
2. 在 C 源码层面应当如何安全修复？修复后编译出的条件跳转指令会发生什么变化？

<details>
<summary>点击查看参考答案与解析</summary>

1. **安全隐患（整数有符号性缺陷 / Signedness Bug）**：
   - 指令 `jle` 是**有符号小于等于跳转**，说明 `len` 被声明为了有符号类型 `int`，且代码**仅检查了上界（`len <= 256`），漏掉了下界检查（`len >= 0`）**。
   - 当恶意或畸形数据包携带 `len = -1` 时，按有符号比较 `-1 <= 256` 成立，`jle` 跳转到 `loc_copy_data` 放行！如果后续拷贝函数（如 `memcpy(dst, src, (size_t)len)`）将 `int` 隐式转换为无符号 `size_t`，`-1` 会变成巨大的 `0xFFFFFFFF`（4 GiB），从而导致严重越界读取/缓冲区溢出或进程崩溃（DoS）。
2. **防御性修复方案**：
   - **方案 A（推荐）**：直接将长度参数定义为无符号类型 `size_t` 或 `uint32_t`：
     ```c
     int parse_packet(const uint8_t *src, size_t len) {
         if (len > 256) {
             return -1;
         }
         /* 安全执行限定长度拷贝 */
     }
     ```
     修复后编译器会改用无符号跳转指令 **`jbe`**（或 `ja` 跳往错误处理），此时 `0xFFFFFFFF > 256` 会被立即拦截。
   - **方案 B**：若因接口兼容必须保留 `int len`，则必须同时校验下界与上界：`if (len < 0 || len > 256) return -1;`。

</details>

### 练习 3：`LEA` vs `MOV` 与小端序内存综合心算

已知 32 位小端序环境下，寄存器 `EBX = 0x0804A018`、`ECX = 2`，且内存中从地址 `0x0804A020` 开始连续 4 个字节的内容按地址递增依次为：

```text
地址:  0x0804A020  0x0804A021  0x0804A022  0x0804A023
字节:     EF          BE          AD          DE
```

请写出依次执行下面两条指令后，`EAX` 与 `EDX` 中的 32 位十六进制数值分别是多少：

```nasm
lea    eax, [ebx + ecx*4]
mov    edx, DWORD PTR [ebx + ecx*4]
```

<details>
<summary>点击查看参考答案与解析</summary>

1. **第一条指令 `lea eax, [ebx + ecx*4]`**：
   - `lea` 仅计算方括号内的有效地址，不读取内存内容：
   - `0x0804A018 + 2 * 4 = 0x0804A018 + 0x8 = 0x0804A020`。
   - 因此 **`EAX = 0x0804A020`**。
2. **第二条指令 `mov edx, DWORD PTR [ebx + ecx*4]`**：
   - `mov` 先算出同样地址 `0x0804A020`，然后从该地址读取 4 字节（`DWORD`）：`EF BE AD DE`。
   - 根据 x86 **小端序（Little-Endian）**规则，低地址 `0xEF` 是最低字节（LSB），高地址 `0xDE` 是最高字节（MSB），拼回 32 位整数得到 **`EDX = 0xDEADBEEF`**。

</details>

<!-- NEXT_STEP_NAV_START -->
---

> ⬅️ 上一课：[什么是软件逆向工程？它能告诉我们什么？](./01-2013-day1-p1-intro-to-reing-software-what-is-reverse-engin.md) ｜ 📖 [本课目录](./README.md) ｜ ➡️ 下一课：[工欲善其事：逆向核心工具链与 IDA / Ghidra 交互式导览](./03-2013-day1-p3-intro-to-reing-software-know-your-tools.md)
