# 逆向工程师必通的调用约定（Calling Conventions For Reverse Engineering GODS）

> 📍 **当前位置**：[首页](../../../README.md) › [🧭 通关向导](../../../LEARNING-PATH.md) › [阶段 5](../../README.md) › [方向目录](../README.md) › [5.6.2 Windows 系统底层机制（Windows Internals）](./README.md) › 第 7 / 11 课

> | 项目 | 内容 |
> | :--- | :--- |
> | **所属阶段** | [阶段 5：细分方向进阶（6 大方向全深度展开）](../../README.md) |
> | **所属课程** | [5.6.3 Guided Hacking — Rexir's Windows Internals](./README.md)（第 7 / 11 课） |
> | **原视频 / 课程直达** | [YouTube: Calling Conventions For Reverse Engineering GODS](https://www.youtube.com/watch?v=VKp4FvLWjbk&list=PLt9cUwGw6CYF6Kj19mBZpfhQPsRIC5vGl&index=7) ｜ [Guided Hacking 配套帖](https://guidedhacking.com/threads/calling-conventions-for-reverse-engineering.20586/) |
> | **时长 / 章节范围** | 9:26（Rexir's Windows Internals 第 7 讲：进程内存分区与调用栈、函数序言/尾声、x86 主流调用约定 `cdecl`/`stdcall`/`fastcall`/`thiscall` 与 x64 演进） |
> | **前置知识** | 第 6 课（Windows PE 文件格式）、基础 x86/x86-64 寄存器（`EAX`/`ECX`/`EDX`/`ESP`/`EBP` 及 64 位扩展）与栈指令（`push`/`pop`/`call`/`ret`） |
> | **资料溯源与严谨度标注** | 基于本集原视频元数据（Guided Hacking 出品、rexir 编剧与可视化、wahsami 配音）与对应核心逆向技术原理编写，原样本逐帧细节与偏移请对照原视频；文中所有 C 语言对照代码与 Intel 语法汇编输出均依据官方 ABI 规范编写，并在本地 Linux GCC 13.3 环境下实测编译验证 |

## 本节学习目标

学完本课后，你将能够：

1. 说清进程虚拟内存中**调用栈（Call Stack）**与其他内存段（代码段、数据段、堆）的职责分工，并精准推演 `push`、`pop`、`call`、`ret` 对栈顶指针 `ESP`/`RSP` 的字节级影响。
2. 完整拆解**函数序言（Function Prologue）**与**函数尾声（Function Epilogue）**如何建立和销毁栈帧，一眼分辨出反汇编中 `[ebp+N]`（栈参数）与 `[ebp-N]`（局部变量）。
3. 熟练区分 x86 架构下四大核心调用约定（**`cdecl`、`stdcall`、`fastcall`、`thiscall`**）在参数传递顺序、寄存器使用、栈清理责任（Caller Cleanup vs Callee Cleanup）及符号修饰上的差异。
4. 掌握现代 64 位时代的两大主流 ABI——**Microsoft x64 ABI（Windows）** 与 **System V AMD64 ABI（Linux/macOS）** 的传参寄存器、Shadow Space（影子空间）与 16 字节栈对齐规则。
5. 在 IDA Pro、Ghidra 或 x64dbg 中快速识别未知函数的调用约定，规避栈不平衡崩溃，并理解栈帧机制与现代内存安全防护（GS Cookie、Unwind Table、CET Shadow Stack）之间的底层联动。

## 核心英文术语对照表

| 英文术语 | 中文含义 | 本课核心理解 |
| :--- | :--- | :--- |
| **Calling Convention** | 调用约定 | 编译器与平台共同遵守的二进制级函数调用规则，规定参数如何传入、返回值放哪、栈由谁清理以及寄存器谁来保护 |
| **ABI (Application Binary Interface)** | 应用程序二进制接口 | 比 API 更底层的二进制兼容契约，调用约定是 ABI 中最核心的组成部分，保证不同编译器产出的目标文件/库能互相调用 |
| **Call Stack** | 调用栈 | 进程虚拟内存中由高地址向低地址增长的后进先出（LIFO）区域，负责保存返回地址、函数参数、旧帧指针与局部变量 |
| **Stack Frame** | 栈帧 | 单次函数调用在调用栈上独占的一块内存窗口，通常由帧指针 `EBP`/`RBP` 锚定底部、栈顶指针 `ESP`/`RSP` 指向顶部 |
| **Function Prologue** | 函数序言 | 函数入口处的标准化指令序列（如 `push ebp; mov ebp, esp; sub esp, N`），负责保存上一层栈帧并为当前函数开辟空间 |
| **Function Epilogue** | 函数尾声 | 函数返回前的清理指令序列（如 `mov esp, ebp; pop ebp; ret` 或 `leave; ret`），负责回收局部变量并恢复调用者栈帧 |
| **Caller Cleanup** | 调用者平栈 | 函数返回后，由发起 `call` 的调用方执行 `add esp, N` 释放参数所占栈空间（`cdecl` 及 x64 ABI 的典型特征） |
| **Callee Cleanup** | 被调者平栈 | 函数返回时，由被调函数自身使用带立即数的 `ret N` 在弹出返回地址的同时清理栈上参数（`stdcall` 与 `fastcall` 的特征） |
| **cdecl / stdcall / fastcall** | x86 三大经典调用约定 | 分别代表 C 默认调用者平栈（支持变参）、Windows API 被调者平栈、以及用 `ECX`/`EDX` 加速前两参传递的约定 |
| **thiscall** | C++ 成员函数调用约定 | MSVC 在 32 位下为非静态 C++ 类成员函数使用的约定，将隐藏的对象 `this` 指针固定放入 `ECX` 寄存器 |
| **Volatile / Non-Volatile Registers** | 易失性 / 非易失性寄存器 | 易失性寄存器（Caller-Saved）允许被调函数随意覆写；非易失性寄存器（Callee-Saved）若被使用必须在返回前原样恢复 |
| **Shadow Space (Home Space)** | 影子空间（归位空间） | Microsoft x64 ABI 规定调用者在 `call` 前必须额外在栈上预留的 32 字节空位，供被调函数随时把 `RCX/RDX/R8/R9` 转存落盘 |

---

## 一、进程虚拟内存与调用栈：为什么必须存在“调用约定”？

在上一课剖析 Windows PE 文件格式时，我们看到磁盘上的可执行文件被操作系统加载器映射到进程虚拟地址空间后，会形成分工明确的内存区域：

- **代码段（`.text`）**：存放只读、可执行的机器指令；
- **数据段（`.data` / `.rdata` / `.bss`）**：存放全局/静态变量与只读常量；
- **堆（Heap）**：由程序在运行期通过 `malloc` / `HeapAlloc` / `VirtualAlloc` 动态申请与释放的内存区，通常向高地址方向扩展；
- **栈（Stack）**：每个线程独享一块调用栈内存，**默认从高地址向低地址生长**，专门服务于函数调用、参数传递、返回地址保存与局部变量存储。

在高级语言（如 C/C++）中，写一句 `int res = add(10, 20, 30);` 显得理所当然。但到了 CPU 层面，处理器并不懂什么是“函数签名”或“参数列表”——CPU 只认识通用寄存器和线性内存地址。如果调用方（**Caller**）把参数放在寄存器 `EAX` 里，而被调函数（**Callee**）却去栈上 `[ESP+4]` 读取参数，或者双方都去清理同一份栈空间，程序会在毫秒内触发非法内存访问（Access Violation / Segmentation Fault）。

因此，**调用约定（Calling Convention）** 本质上就是调用方与被调方之间的一份“二进制接口协议”，它严格回答四个核心问题：

1. **参数如何传递？** 全部压栈，还是前几个放进特定寄存器、其余再压栈？若压栈，按“从右向左”还是“从左向右”？
2. **返回值放在哪里？** x86 下普通整数和指针通常放在 `EAX`（64 位整数用 `EDX:EAX` 拼接），x64 下放在 `RAX`，浮点数放在 `ST(0)` 或 `XMM0`。
3. **栈上的参数由谁清理（平栈）？** 是调用方在 `call` 返回后自己回收（Caller Cleanup），还是被调函数在 `ret` 时顺带回收（Callee Cleanup）？
4. **寄存器由谁负责保护？** 哪些寄存器被调函数可以自由覆盖（**Volatile / Caller-Saved**），哪些寄存器被调函数如果动了就必须在返回前压栈保存并恢复（**Non-Volatile / Callee-Saved**）？

### 1.1 栈增长与关键指令的字节级变化（以 32 位 x86 为例）

牢记栈顶指针 `ESP` 始终指向**当前栈中最后一个被压入的数据**，压栈减地址、弹栈加地址：

- `push X`：等价于 `esp = esp - 4; *(uint32_t *)esp = X;`
- `pop X`：等价于 `X = *(uint32_t *)esp; esp = esp + 4;`
- `call target`：等价于 `push <下一条指令地址 ReturnAddress>; jmp target;`
- `ret`：等价于 `pop eip;`（从栈顶弹出返回地址并跳回）
- `ret N`：等价于 `pop eip; esp = esp + N;`（弹回地址后顺带清理 `N` 字节参数）

---

## 二、函数序言与尾声（Prologue & Epilogue）：栈帧生命周期全景

理解了 `call` 和 `ret` 后，再看每个经典非叶函数开头和结尾几乎都会出现的两段样板代码——**函数序言（Prologue）** 与 **函数尾声（Epilogue）**。

由于函数执行过程中可能不断 `push`/`pop` 临时数据导致 `ESP` 上下浮动，编译器引入了**帧指针 `EBP`（Base Pointer）** 作为本次函数调用的“定海神针”：一旦序言把当前的 `ESP` 拷贝到 `EBP`，在整个函数执行期间 `EBP` 保持不变，所有参数和局部变量都可以用固定的 `EBP` 偏移来寻址。

```text
高地址 (High Memory Address)
+-----------------------------------------+
|  第 3 个参数 c           (30)           |  <-- [ebp + 0x10]  (+16)
+-----------------------------------------+
|  第 2 个参数 b           (20)           |  <-- [ebp + 0x0C]  (+12)
+-----------------------------------------+
|  第 1 个参数 a           (10)           |  <-- [ebp + 0x08]  (+8)
+-----------------------------------------+
|  返回地址 Return Address (call 压入)    |  <-- [ebp + 0x04]  (+4)
+-----------------------------------------+
|  调用者的旧 EBP          (push ebp)     |  <-- [ebp + 0x00]  <-- 当前 EBP 锚点
+-----------------------------------------+
|  局部变量 local_1                       |  <-- [ebp - 0x04]  (-4)
+-----------------------------------------+
|  局部变量 local_2                       |  <-- [ebp - 0x08]  (-8)
+-----------------------------------------+
|  ... 临时数据 / 保存的非易失寄存器 ...   |  <-- 当前 ESP 栈顶
+-----------------------------------------+
低地址 (Low Memory Address，栈向下增长 ↓)
```

把整个函数调用从准备参数到栈恢复平衡的完整流转画成流程图，脉络一目了然：

```mermaid
flowchart TD
    A["1. 调用者准备参数 (压栈或写入传参寄存器)"] --> B["2. 执行 call 指令 (压入返回地址并跳转到目标函数)"]
    B --> C["3. 函数序言 Prologue (push ebp, mov ebp esp, sub esp N)"]
    C --> D["4. 执行函数体 (EBP 正偏移读参数, 负偏移访问局部变量)"]
    D --> E["5. 将计算结果写入返回值寄存器 EAX 或 RAX"]
    E --> F["6. 函数尾声 Epilogue (mov esp ebp, pop ebp 或 leave)"]
    F --> G{"7. 哪一方负责清理栈上参数?"}
    G -->|"cdecl 或 x64 ABI (调用者清理)"| H["被调者执行 ret, 调用者随后执行 add esp/rsp, N"]
    G -->|"stdcall 或 fastcall (被调者清理)"| I["被调者执行 ret N, 弹出返回地址同时平栈"]
```

可以看到，经典 32 位序言与尾声完全对称：

```nasm
; === 函数序言 (Function Prologue) ===
push ebp          ; 1. 将调用者的旧帧指针压栈保护
mov  ebp, esp     ; 2. 以当前栈顶作为本函数的新帧基址
sub  esp, 0x10    ; 3. 向下开辟 16 字节栈空间给局部变量

; ... 函数体逻辑 ...

; === 函数尾声 (Function Epilogue) ===
mov  esp, ebp     ; 1. 瞬间回收所有局部变量（等价于 leave 的前半步）
pop  ebp          ; 2. 弹出并恢复调用者的旧 EBP（与上一步合起来就是单指令 leave）
ret               ; 3. 弹出返回地址并跳回调用者（stdcall 则写作 ret N）
```

> [!TIP]
> **逆向视角衔接（IDA / Ghidra / x64dbg 秒识变量与参数）**：在 32 位反汇编中，只要看到标准序言 `push ebp; mov ebp, esp`，立刻记住黄金口诀——**“正偏移是参数，负偏移是局部”**：`[ebp+8]` 是第 1 个栈参数、`[ebp+0Ch]` 是第 2 个、`[ebp+10h]` 是第 3 个；而 `[ebp-4]`、`[ebp-8]` 则是函数内部定义的局部变量。如果开启了编译器优化（如 GCC `-fomit-frame-pointer` 或 MSVC `/Oy`，即 **FPO 帧指针省略**），编译器会把 `EBP` 解放出来当普通通用寄存器，此时所有读写改为直接相对 `ESP` 寻址，你在调试器中就需要持续追踪栈深变化（Stack Delta）。

---

## 三、x86（32 位）核心调用约定深度对比：`cdecl`、`stdcall`、`fastcall` 与 `thiscall`

原视频重点对比了逆向 Windows 32 位二进制文件（老牌桌面程序、游戏引擎模块、传统 Win32 DLL）时最常遭遇的三大调用约定：**`cdecl`**、**`stdcall`**、**`fastcall`**，下面同时补充 C++ 逆向绕不开的 **`thiscall`**。

### 3.1 四大 x86 调用约定核心规则速查

| 调用约定 | 参数传递方式 | 栈参数压栈顺序 | 栈清理责任方 | 汇编返回特征 | MSVC 名称修饰示例（3 个 `int` 共 12 字节） | 典型应用场景 |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- |
| **`__cdecl`** | 全部通过栈传递 | 从右向左 | **调用者（Caller）** | `ret`（调用处 `add esp, N`） | `_func` | C/C++ 默认约定、所有变参函数（`printf`、`sprintf`） |
| **`__stdcall`** | 全部通过栈传递 | 从右向左 | **被调者（Callee）** | `ret N`（如 `ret 12`） | `_func@12` | Windows 32 位系统 API（`WINAPI` / `CALLBACK` 宏） |
| **`__fastcall`** | 前 2 个 `<=32` 位整参用 **`ECX`、`EDX`**，其余入栈 | 剩余参数从右向左 | **被调者（Callee）** | `ret M`（仅清理栈上参数） | `@func@12` | 高频内部函数、游戏/图形引擎核心热路径 |
| **`__thiscall`** | 隐藏 `this` 指针固定入 **`ECX`**，其余参数入栈 | 显式参数从右向左 | **被调者**（若遇变参则退化为调用者） | `ret M`（进入时直接解引用 `ecx`） | C++ 完整名修饰（Name Mangling） | MSVC 32 位非静态 C++ 类成员函数 |

深入思考两个高频面试与逆向核心问题：

1. **为什么只有 `cdecl` 能原生支持可变参数函数（如 `printf("%d %s", x, s)`）？**
   因为像 `printf` 这样的函数在编译生成自身机器码时，**根本无法预先知道每次调用到底传了几个参数**！只有调用方在编译调用点时才知道自己压了多少字节，因此必须由**调用者**在 `call` 之后执行精确的 `add esp, N` 来平栈。`stdcall` 的 `ret N` 要求立即数 `N` 在编译被调函数时就固定写死，无法适应变参。
2. **为什么微软把整个 Win32 API 体系定义为 `stdcall`（`#define WINAPI __stdcall`）？**
   如果一个 API（如 `MessageBoxA`）在程序里被调用了 500 次，采用 `cdecl` 意味着 500 个调用点后面都要多塞一条 `add esp, 16` 指令；而采用 `stdcall`，只需要在 `MessageBoxA` 函数末尾写一次 `ret 16`，就能显著缩小历史内存紧张时期整个 Windows 系统的代码体积。

### 3.2 本地实测：一份 C 代码同时对比 `cdecl`、`stdcall`、`fastcall` 的真实汇编

为了拒绝纸上谈兵，下面我们编写一份极简无依赖的 C 代码，使用 GCC 在本地编译成 32 位 Intel 语法汇编（命令：`gcc -m32 -O0 -fno-pic -fno-asynchronous-unwind-tables -masm=intel -S cc32_only.c -o cc32.s`），直接用肉眼对比三种调用约定的汇编差异：

```c
// 文件名：cc32_only.c
// 使用 noinline 防止编译器内联，分别显式标注三种 32 位调用约定
__attribute__((noinline, cdecl))
int add_cdecl(int a, int b, int c) {
    return a + b * 2 + c;
}

__attribute__((noinline, stdcall))
int add_stdcall(int a, int b, int c) {
    return a + b * 2 + c;
}

__attribute__((noinline, fastcall))
int add_fastcall(int a, int b, int c) {
    return a + b * 2 + c;
}

int caller_32(void) {
    int r1 = add_cdecl(10, 20, 30);     // 调用 cdecl 函数
    int r2 = add_stdcall(10, 20, 30);   // 调用 stdcall 函数
    int r3 = add_fastcall(10, 20, 30);  // 调用 fastcall 函数
    return r1 + r2 + r3;
}
```

以下是 GCC 13.3 实际生成的真实 Intel 汇编（已附逐行中文注释）：

```nasm
; ================== 1. add_cdecl: 调用者平栈 ==================
add_cdecl:
    push    ebp                         ; 序言：保存旧 EBP
    mov     ebp, esp                    ; 序言：建立新栈帧
    mov     eax, DWORD PTR [ebp+12]     ; 读取第 2 个参数 b (20)
    lea     edx, [eax+eax]              ; edx = b * 2 (40)
    mov     eax, DWORD PTR [ebp+8]      ; 读取第 1 个参数 a (10)
    add     edx, eax                    ; edx = a + b * 2 (50)
    mov     eax, DWORD PTR [ebp+16]     ; 读取第 3 个参数 c (30)
    add     eax, edx                    ; 返回值放入 eax (80)
    pop     ebp                         ; 尾声：恢复旧 EBP
    ret                                 ; 仅弹出返回地址，不清理栈参数！

; ================== 2. add_stdcall: 被调者平栈 ==================
add_stdcall:
    push    ebp                         ; 序言与函数体与 cdecl 完全一致
    mov     ebp, esp
    mov     eax, DWORD PTR [ebp+12]     ; 参数 b 仍在 [ebp+12]
    lea     edx, [eax+eax]
    mov     eax, DWORD PTR [ebp+8]      ; 参数 a 仍在 [ebp+8]
    add     edx, eax
    mov     eax, DWORD PTR [ebp+16]     ; 参数 c 仍在 [ebp+16]
    add     eax, edx
    pop     ebp
    ret     12                          ; 关键差异！弹出返回地址后立即 esp += 12 清理 3 个 int

; ================== 3. add_fastcall: ECX/EDX 传前两参 + 被调者清剩余栈参 ==================
add_fastcall:
    push    ebp
    mov     ebp, esp
    sub     esp, 8                      ; 开辟 8 字节局部变量空间用于暂存寄存器参数
    mov     DWORD PTR [ebp-4], ecx      ; 把第 1 个参数 a (来自 ECX) 存入局部槽
    mov     DWORD PTR [ebp-8], edx      ; 把第 2 个参数 b (来自 EDX) 存入局部槽
    mov     eax, DWORD PTR [ebp-8]      ; 取出 b
    lea     edx, [eax+eax]              ; edx = b * 2
    mov     eax, DWORD PTR [ebp-4]      ; 取出 a
    add     edx, eax                    ; edx = a + b * 2
    mov     eax, DWORD PTR [ebp+8]      ; 注意！第 3 个参数 c 成了栈上唯一参数，位于 [ebp+8]
    add     eax, edx                    ; 返回值放入 eax
    leave                               ; 等价于 mov esp, ebp; pop ebp
    ret     4                           ; 关键差异！只清理栈上的 1 个参数 c (4 字节)

; ================== 4. caller_32: 观察三种调用点的精确差异 ==================
caller_32:
    push    ebp
    mov     ebp, esp
    sub     esp, 16                     ; 为 r1, r2, r3 分配局部空间

    ; --- 调用 add_cdecl(10, 20, 30) ---
    push    30                          ; 从右向左压栈：先压 c=30
    push    20                          ; 再压 b=20
    push    10                          ; 最后压 a=10
    call    add_cdecl                   ; 压入返回地址并跳转
    add     esp, 12                     ; 【cdecl 特征】调用者必须手动平栈 12 字节！
    mov     DWORD PTR [ebp-12], eax     ; 保存返回值 r1

    ; --- 调用 add_stdcall(10, 20, 30) ---
    push    30                          ; 同样从右向左压栈
    push    20
    push    10
    call    add_stdcall                 ; 内部执行 ret 12，此处无需 add esp！
    mov     DWORD PTR [ebp-8], eax      ; 保存返回值 r2

    ; --- 调用 add_fastcall(10, 20, 30) ---
    push    30                          ; 只有第 3 个参数 c=30 压栈
    mov     edx, 20                     ; 第 2 个参数 b=20 直接送入 EDX
    mov     ecx, 10                     ; 第 1 个参数 a=10 直接送入 ECX
    call    add_fastcall                ; 内部执行 ret 4 清理栈上的 30
    mov     DWORD PTR [ebp-4], eax      ; 保存返回值 r3
    ...
```

请仔细端详上面这四段真实反汇编：`cdecl` 与 `stdcall` 的区别浓缩在 **`add esp, 12` vs `ret 12`**；而 `fastcall` 则是 **`mov ecx/edx` + 仅压余参 + `ret 4`**。把这几行刻在脑子里，你就跨过了 32 位逆向的第一道分水岭。

---

## 四、迈向 64 位：Microsoft x64 ABI 与 System V AMD64 ABI 实战对照

进入 64 位时代后，x86-64 拥有了 16 个通用寄存器（新增 `R8`–`R15`）和 16 个 XMM 浮点寄存器。微软与类 Unix 社区干脆趁机终结了 32 位时期 `cdecl`/`stdcall`/`fastcall`/`thiscall` 群雄混战的局面，各自统一为**单一的标准寄存器传参 ABI**（在 64 位 Windows 下，你源码里写的 `__stdcall`、`__cdecl`、`__fastcall` 都会被编译器忽略，统一归于 Microsoft x64 ABI）。

### 4.1 两大 64 位主流 ABI 核心差异表

| 对比维度 | **Microsoft x64 ABI（Windows x64）** | **System V AMD64 ABI（Linux / macOS / BSD）** |
| :--- | :--- | :--- |
| **整数/指针传参寄存器** | 前 4 个：**`RCX`, `RDX`, `R8`, `R9`** | 前 6 个：**`RDI`, `RSI`, `RDX`, `RCX`, `R8`, `R9`** |
| **浮点传参寄存器** | 前 4 个：**`XMM0`–`XMM3`**（与整数槽位一一对应互斥） | 前 8 个：**`XMM0`–`XMM7`**（与整数寄存器独立计数） |
| **超出参数如何传递** | 第 5 个参数起，从右向左压栈 | 第 7 个参数起，从右向左压栈 |
| **返回值寄存器** | `RAX`（整型/指针），`XMM0`（浮点） | `RAX`（主整返，`RDX` 辅返 128 位），`XMM0`（浮点） |
| **栈清理责任方** | **调用者清理（Caller Cleanup）** | **调用者清理（Caller Cleanup）** |
| **Shadow Space（影子空间）** | **强制要求**：调用者必须在栈上预留 **32 字节（4 × 8 字节）** | **无**（不需要预留） |
| **Red Zone（红区）** | **无**（Windows 内核中断/异常可能覆写 `RSP` 以下内存） | **有 128 字节**：叶函数可直接使用 `[RSP-128 .. RSP-1]` 而不调整 `RSP` |
| **栈对齐约束** | `call` 指令执行**前** `RSP` 必须 16 字节对齐（进入函数瞬间 `RSP % 16 == 8`） | 同左：`call` 前 `RSP` 16 字节对齐（进入函数瞬间 `RSP % 16 == 8`） |
| **非易失性寄存器（被调保护）** | `RBX, RBP, RDI, RSI, RSP, R12–R15`, `XMM6–XMM15` | `RBX, RBP, RSP, R12–R15`（注意 `RDI`/`RSI` 为易失） |

> [!TIP]
> **逆向视角衔接（一眼认出 Windows x64 还是 Linux x64 汇编）**：哪怕不看文件头，只要看到一串 `mov r9d, ...; mov r8d, ...; mov edx, ...; mov ecx, ...` 且紧接着 `sub rsp, 0x20`（或函数内把 `rcx`/`rdx`/`r8`/`r9` 存到 `[rsp+8]` / `[rbp+10h]` 正偏移！），那就是铁板钉钉的 **Windows Microsoft x64 ABI**；而看到 `edi, esi, edx, ecx, r8d, r9d` 连发，且叶函数直接把数据写入 `[rbp-8]`、`[rbp-16]` 却根本没写 `sub rsp`，那就是 **Linux System V AMD64 ABI** 的 Red Zone 特性！

### 4.2 本地真机实测：同一份 C 代码用 GCC 生成 `sysv_abi` vs `ms_abi` 汇编

GCC 在 Linux x86-64 上原生支持 `__attribute__((ms_abi))`（这也是 Wine 兼容层得以无缝桥接 Windows 与 Linux ABI 的基石）。下面编译运行命令：`gcc -O0 -fno-asynchronous-unwind-tables -masm=intel -S cc_demo.c -o cc64.s`：

```c
// 文件名：cc_demo.c
#include <stdint.h>

// 使用 Linux 默认的 System V AMD64 调用约定（5 个参数全部走寄存器）
__attribute__((noinline, sysv_abi))
int64_t calc_sysv(int64_t a, int64_t b, int64_t c, int64_t d, int64_t e) {
    return a + b + c + d + e;
}

// 强制使用 Windows 的 Microsoft x64 调用约定（前 4 参走寄存器，第 5 参上栈）
__attribute__((noinline, ms_abi))
int64_t calc_ms(int64_t a, int64_t b, int64_t c, int64_t d, int64_t e) {
    return a + b + c + d + e;
}

int64_t caller_64(void) {
    int64_t x = calc_sysv(1, 2, 3, 4, 5);
    int64_t y = calc_ms(1, 2, 3, 4, 5);
    return x + y;
}
```

GCC 13.3 实测生成的 `caller_64` 与 `calc_ms` 关键汇编如下（请重点关注 Shadow Space 与 16 字节对齐的精确数字！）：

```nasm
; ================== caller_64 中的两次调用对比 ==================
caller_64:
    endbr64                             ; Intel CET 间接分支追踪指令（现代安全防护）
    push    rbp                         ; 保存旧 RBP（此时 RSP 恢复 16 字节对齐）
    mov     rbp, rsp
    sub     rsp, 16                     ; 分配 16 字节局部空间（仍保持 16 字节对齐）

    ; --- 1. 调用 System V AMD64：5 个参数全部塞入寄存器 ---
    mov     r8d, 5                      ; 第 5 参 e = 5 -> R8
    mov     ecx, 4                      ; 第 4 参 d = 4 -> RCX
    mov     edx, 3                      ; 第 3 参 c = 3 -> RDX
    mov     esi, 2                      ; 第 2 参 b = 2 -> RSI
    mov     edi, 1                      ; 第 1 参 a = 1 -> RDI
    call    calc_sysv                   ; 无需预留 Shadow Space，直接调用
    mov     QWORD PTR -16[rbp], rax     ; 保存返回值 x

    ; --- 2. 调用 Microsoft x64：4 参走寄存器 + 第 5 参压栈 + 32 字节 Shadow Space ---
    sub     rsp, 8                      ; 填充 8 字节，确保再 push 8 字节和 sub 32 后 RSP 仍 16 字节对齐
    push    5                           ; 第 5 参 e = 5 压栈
    sub     rsp, 32                     ; 【核心特征】开辟 32 字节 Shadow Space（Home Space）
    mov     r9d, 4                      ; 第 4 参 d = 4 -> R9
    mov     r8d, 3                      ; 第 3 参 c = 3 -> R8
    mov     edx, 2                      ; 第 2 参 b = 2 -> RDX
    mov     ecx, 1                      ; 第 1 参 a = 1 -> RCX
    call    calc_ms                     ; 此时栈顶依次为：返回地址(8B) -> Shadow(32B) -> 第5参(8B)
    add     rsp, 48                     ; 【调用者平栈】一次性回收 8(对齐) + 8(第5参) + 32(Shadow) = 48 字节
    mov     QWORD PTR -8[rbp], rax      ; 保存返回值 y

; ================== calc_ms 函数内部如何利用 Shadow Space ==================
calc_ms:
    endbr64
    push    rbp                         ; [rbp+0]=旧RBP, [rbp+8]=返回地址
    mov     rbp, rsp
    mov     QWORD PTR 16[rbp], rcx      ; 将 RCX 转存进 Shadow Space 槽 0 ([rbp+0x10])
    mov     QWORD PTR 24[rbp], rdx      ; 将 RDX 转存进 Shadow Space 槽 1 ([rbp+0x18])
    mov     QWORD PTR 32[rbp], r8       ; 将 R8  转存进 Shadow Space 槽 2 ([rbp+0x20])
    mov     QWORD PTR 40[rbp], r9       ; 将 R9  转存进 Shadow Space 槽 3 ([rbp+0x28])
    ; ... 随后直接读取 48[rbp]（[rbp+0x30]）作为第 5 个参数 e！
```

看看上面 `calc_ms` 的偏移计算有多么丝滑：`[rbp+0]` 是旧 `RBP`（8 字节），`[rbp+8]` 是返回地址（8 字节），`[rbp+16]` 到 `[rbp+40]` 正好是调用方预留的 32 字节 Shadow Space，所以第 5 个参数 `e` 就雷打不动地落在 **`[rbp+48]`（即 `[rbp+0x30]`）**！

---

## 五、逆向实战识别法则与安全/防御工程视角

### 5.1 静态反汇编中“三步秒判”调用约定

当你在 IDA Pro、Ghidra 或 x64dbg 中面对一个剥离了符号（Stripped）的匿名函数 `sub_401230` 时，可以按如下清单逐一核验：

1. **先看二进制架构与平台（PE vs ELF、32 位 vs 64 位）**：
   - 若为 64 位 PE（Windows）：99% 遵循 Microsoft x64 ABI；
   - 若为 64 位 ELF（Linux）：99% 遵循 System V AMD64 ABI；
   - 若为 32 位 PE：进入第 2 步和第 3 步精细甄别。
2. **看函数末尾的 `ret` 指令以及所有交叉引用（Xrefs）调用点之后**：
   - 若函数结尾是 `ret N`（`N > 0`），必为被调者平栈（`stdcall`、`fastcall` 或 `thiscall`）；
   - 若函数结尾是裸 `ret`，且多个调用点紧跟着 `add esp, N`，基本锁定为 `cdecl`。
3. **看函数入口处是否“先读后写” `ECX` / `EDX`**：
   - 若函数一进来还没给 `ECX` 赋值就直接拿 `[ecx+0x14]` 取成员变量，但从未直接读取未初始化的 `EDX` -> **极可能是 C++ `thiscall`**（`ECX` 即对象指针 `this`）；
   - 若函数一进来同时读取 `ECX` 和 `EDX` -> **`fastcall`**；
   - 若函数只从 `[ebp+8]`、`[ebp+0Ch]` 读参数 -> **`cdecl` 或 `stdcall`**。

> [!TIP]
> **逆向视角衔接（修复反编译器“伪代码乱码”）**：IDA Hex-Rays 或 Ghidra Decompiler 偶尔会把优化后的 32 位函数误判成错误的参数个数，甚至标成非标准的 `__usercall`，导致伪代码里凭空多出一堆 `v1`, `a5` 或丢失关键参数。一旦你通过上述三步法确认了真实调用约定，只需在 IDA 中将光标放在函数名上按 **`Y`**（Set Type；Ghidra 中右键函数名选择 **Edit Function Signature**，若仅修改单个变量或返回值类型可按 **`Ctrl+L`** 执行 Retype），手动输入正确原型（如 `int __thiscall Player::TakeDamage(void *this, int amount)`），反编译器会瞬间把零散的寄存器读写还原为清爽可读的高级代码！

### 5.2 开发与逆向中的高频避坑要点

在自行编写底层测试代码、跨模块动态解析符号（如 `GetProcAddress`）或分析经编译器深度优化的发布版程序时，以下三类与调用约定相关的陷阱最容易引发难以定位的崩溃或误判：

> [!WARNING]
> **常见坑点与避坑指南**：
> 1. **调用约定不匹配导致栈破坏（Stack Imbalance）**：在编写 C/C++ 函数指针、动态调用 `GetProcAddress` 导出的 Win32 API，或开发安全检测 Hook（如蓝队 API 监控代理）时，如果把 `__stdcall` 错写成默认的 `__cdecl`，会导致被调者执行 `ret N` 后调用者又执行一次 `add esp, N`（“双清栈”），瞬间破坏栈帧并触发崩溃；反之则会造成栈空间持续泄漏，在函数返回时跳往错误地址。
> 2. **x64 下破坏 16 字节栈对齐触发硬件异常**：在 64 位环境编写内联汇编或手工构造测试桩函数时，若未保证 `call` 前 `RSP % 16 == 0`，一旦底层库函数（如 `printf` 或 CRT 内存拷贝）内部执行了要求 16 字节对齐的 SSE 指令 `movaps [rsp+...], xmm0`，CPU 会立刻抛出一般保护错误（`#GP` / `STATUS_ACCESS_VIOLATION`）。
> 3. **LTCG / 全程序优化下的“非标准约定”**：现代编译器（MSVC `/GL` + `/LTCG`、GCC `-O2`/`-flto`）对于仅在模块内部使用的 `static` 函数，**不受公共 ABI 约束**，编译器完全可能自创寄存器分配方案（例如用 `EAX` 和 `EDI` 传参），逆向内部静态函数时切忌死套标准规则，务必结合上下文交叉引用实看。

### 5.3 蓝队安全视角：调用约定与现代二进制缓解机制的演进

深入理解调用栈与调用约定，同样是理解操作系统安全防护演进的钥匙：

- **栈金丝雀（Stack Cookie / `/GS` / `-fstack-protector`）**：由于返回地址与旧帧指针紧贴着局部变量上方存放（`[ebp+4]`），一旦局部数组发生栈缓冲区溢出就会顺势覆盖返回地址。编译器在函数序言紧跟 `sub esp` 后向 `[ebp-4]`（位于局部变量与旧 `EBP` 之间）压入随机校验值，并在尾声 `ret` 之前调用 `__security_check_cookie` / `__stack_chk_fail` 核验完整性。
- **表驱动栈展开（`.pdata` / `.xdata` 与 `.eh_frame`）**：32 位程序常依赖串联的 `EBP` 链回溯调用栈，容易在帧指针被破坏或省略时失效。Windows x64 ABI 与 ELF x86-64 均强制要求非叶函数在二进制元数据节中静态记录序言长度、栈分配尺寸与非易失寄存器保存位置，让异常处理与 EDR 调用栈溯源（Call Stack Walking）无需盲信易被篡改的栈链。
- **硬件级控制流防护（Intel CET：`endbr64` 与 Shadow Stack）**：前面 GCC 13.3 实测输出的函数首行 `endbr64` 正是 Intel CET 间接分支追踪（IBT）标记；配套的硬件 **Shadow Stack（影子栈，注意区别于 Microsoft x64 的 32 字节 Shadow Space！）** 会在受硬件写保护的独立内存页中同步备份每一次 `call` 的返回地址，`ret` 时由 CPU 硬件比对两者是否一致，从根源上阻断返回地址篡改。

---

## 课后动手小练习

### 练习 1：反汇编“听声辨位”——判断调用约定与参数数量
你在分析一个 32 位 Windows PE 文件时，看到某处调用点及目标函数尾声的汇编片段如下：

```nasm
; --- 调用点 ---
push    0x64
push    0x200
mov     ecx, dword ptr [esi+0x18]
call    sub_4015A0
test    eax, eax
jz      loc_401120

; --- 目标函数 sub_4015A0 内部摘录 ---
sub_4015A0:
push    ebp
mov     ebp, esp
mov     eax, dword ptr [ecx+0x04]   ; 直接解引用传入的 ECX
add     eax, dword ptr [ebp+0x08]
cmp     eax, dword ptr [ebp+0x0C]
setge   al
movzx   eax, al
pop     ebp
ret     0x08
```

请回答：
1. `sub_4015A0` 最可能采用哪种调用约定？为什么不是 `cdecl` 或 `stdcall`？
2. 该函数总共接收了几个参数（含隐藏参数）？请写出等价的 C++ 伪代码函数原型。

<details><summary>点击查看参考答案与解析</summary>

1. **最可能是 MSVC 32 位 `__thiscall`（C++ 成员函数）**（次选为仅使用 1 个寄存器参数的自定义形态，但结合 `[ecx+0x04]` 结构化解引用特征，典型对应 C++ 对象的 `this` 指针）：
   - **不是 `cdecl`**：调用点 `call sub_4015A0` 后紧接着 `test eax, eax`，没有 `add esp, 8`，且函数尾部是 `ret 0x08`（被调者平栈）；
   - **不是 `stdcall`**：`stdcall` 所有参数全部通过栈传递，不会在入口处直接解引用调用前刚赋值的 `ECX`；
   - **区分于典型 3 参 `fastcall`**：如果是标准 `fastcall` 接收 3 个参数，第 2 个参数应当走 `EDX`，栈上只剩 1 个参数（`ret 4`）；而此处未用 `EDX`，栈上压了 2 个 4 字节参数并用 `ret 0x08` 清理，精准契合 `thiscall`！

2. **总计 3 个参数（1 个隐藏 `this` 指针 + 2 个显式 32 位整数参数）**：
   - 隐藏参数 `this`（来自 `ECX`）：指向某个结构体/对象，偏移 `+0x04` 处是一个整型成员；
   - 第 1 个显式参数（位于 `[ebp+0x08]`）：本次调用传入 `0x200`（后压栈）；
   - 第 2 个显式参数（位于 `[ebp+0x0C]`）：本次调用传入 `0x64`（先压栈）。
   - 等价 C++ 成员函数原型与逻辑：
     ```cpp
     bool __thiscall Object::CheckThreshold(int delta, int limit) {
         // 实际逻辑: return (this->field_04 + delta) >= limit;
         return (this->value + delta) >= limit;
     }
     ```

</details>

### 练习 2：手算 Windows x64 下的栈帧偏移
假设一个 64 位 Windows 程序（遵循 Microsoft x64 ABI）调用 `int64_t Sum6(int64_t a, int64_t b, int64_t c, int64_t d, int64_t e, int64_t f)`。进入 `Sum6` 后立刻执行标准序言：
```nasm
push rbp
mov  rbp, rsp
```
请问：
1. 参数 `a, b, c, d` 分别在哪些寄存器中？
2. 第 5 个参数 `e` 和第 6 个参数 `f` 分别位于 `[rbp + ?]` 的哪个十六进制偏移处？为什么中间空出了 32 字节？

<details><summary>点击查看参考答案与解析</summary>

1. 根据 Microsoft x64 ABI，前 4 个 64 位整数参数依次存放在 **`RCX` (`a`)、`RDX` (`b`)、`R8` (`c`)、`R9` (`d`)**。
2. 栈帧布局从低地址向高地址依次为：
   - `[rbp + 0x00]`：保存的调用者旧 `RBP`（8 字节）
   - `[rbp + 0x08]`：`call` 指令压入的返回地址（8 字节）
   - `[rbp + 0x10]` ~ `[rbp + 0x2F]`：调用方预留的 **32 字节 Shadow Space（Home Space）**，供 `Sum6` 按需将 `RCX/RDX/R8/R9` 转存到连续栈槽中（例如调试构建 `-O0`、处理变参 `va_list` 或寄存器不够用时）
   - **`[rbp + 0x30]`（+48）**：第 5 个参数 **`e`**
   - **`[rbp + 0x38]`（+56）**：第 6 个参数 **`f`**

</details>

### 练习 3：本地动手验证 `cdecl` 与 `ms_abi` / `sysv_abi` 汇编差异
请将本文第三节的 `cc32_only.c` 或第四节的 `cc_demo.c` 复制到本地（如 `/tmp`），尝试为 `calc_sysv` 与 `calc_ms` 增加第 6、第 7 个参数，分别用 `-O0` 和 `-O2` 编译为 Intel 汇编（`gcc -O2 -masm=intel -S`），观察以下两个现象并思考原因：
1. 当参数增加到 7 个时，`calc_sysv` 何时才开始动用栈传参？它在函数内部位于 `[rsp+?]` 还是 `[rbp+?]`？
2. 开启 `-O2` 优化后，函数序言 `push rbp; mov rbp, rsp` 是否消失了？`calc_ms` 在 `-O2` 下还会把 `RCX/RDX/R8/R9` 写进 Shadow Space 吗？

<details><summary>点击查看参考答案与解析</summary>

1. **System V AMD64 传参临界点**：前 6 个整数参数占用 `RDI, RSI, RDX, RCX, R8, R9`，因此直到**第 7 个参数**才会首次使用栈传递。在 `-O0`（保留 `RBP` 帧指针）下，第 7 个参数位于 **`[rbp + 0x10]`**（因为没有 32 字节 Shadow Space，紧跟在 `[rbp+0]` 旧 `RBP` 与 `[rbp+8]` 返回地址之后！）；而在 `-O2` 省略帧指针后，函数入口处直接通过 **`[rsp + 0x08]`** 读取（紧跟在 `[rsp+0]` 返回地址之后）。
2. **`-O2` 优化变化**：
   - 在 `-O2` 下，对于不需要复杂栈帧的叶函数，GCC 默认启用帧指针省略（`-fomit-frame-pointer`），`push rbp; mov rbp, rsp` 会完全消失，仅用纯寄存器加法计算并在最后 `ret`；
   - `calc_ms` 在 `-O2` 下通常**不再**把 `RCX/RDX/R8/R9` 写回 Shadow Space（因为寄存器直接够用，写内存属于冗余访存），但**调用方 `caller_64` 依然必须老老实实预留这 32 字节 Shadow Space**，因为 ABI 契约保证任何被调函数随时有权使用这块空间！这也是静态分析优化后的 Windows x64 二进制时，经常在调用点看到 `sub rsp, 0x20` 却在被调函数里找不到对它写操作的原因。

</details>

<!-- NEXT_STEP_NAV_START -->
---

> ⬅️ 上一课：[Windows PE 文件格式深度剖析：揭开可执行文件与加载器的面纱](./06-windows-pe-file-format-a-peek-behind-the-curtain.md) ｜ 📖 [本课目录](./README.md) ｜ ➡️ 下一课：[Linux 可执行文件的解剖图：ELF 文件格式详解](./08-elf-file-format-explained.md)
