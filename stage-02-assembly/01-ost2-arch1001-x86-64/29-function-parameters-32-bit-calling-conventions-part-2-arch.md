# 32 位调用约定深度解析（下）：`stdcall`、`fastcall`、`thiscall` 与逆向指纹识别（Function Parameters: 32-Bit Calling Conventions Part 2）

> 📍 **当前位置**：[首页](../../README.md) › [🧭 通关向导](../../LEARNING-PATH.md) › [阶段 2](../README.md) › [2.1 x86-64 汇编主课（OST2 Arch1001）](./README.md) › 第 29 / 69 课

> | 项目 | 内容 |
> | :--- | :--- |
> | **所属阶段** | [阶段 2：汇编入门（x86-64 主线 & ARM 选修）](../README.md) |
> | **所属课程** | [2.1 x86-64 汇编主课 — OST2 Architecture 1001](./README.md)（第 29 / 69 课） |
> | **原视频 / 课程直达** | [Function Parameters: 32-Bit Calling Conventions Part 2 - Architecture 1001: x86-64 Assembly](https://www.youtube.com/watch?v=ExyTGPNwtb8&list=PLUFkSN0XLZ-m9B0DhHjkXd8foIMuZO1Gd&index=29)（[OST2 官网课程页](https://ost2.fyi/Arch1001)） |
> | **时长 / 章节范围** | 11:17（Function Parameters 单元：32 位调用约定下篇） |
> | **前置知识** | x86/x86-64 通用寄存器及 32/16/8 位别名、`PUSH`/`POP`/`CALL`/`RET`/`ADD`/`SUB` 指令、64 位双 ABI 调用约定（第 27 课）、32 位 `cdecl` 基础（第 28 课） |
> | **资料溯源与严谨度标注** | 基于本集原视频元数据与对应核心逆向技术原理编写，原样本逐帧细节与偏移请对照原视频；文中本地实操实验均基于等价纯 C 源码在 x86-64 Linux 环境下使用 `gcc -m32`（GCC 13.3）与 `objdump` 实测编译验证，可直接复现。 |

## 本节学习目标

完成本节学习与实操后，你应当能够做到以下 5 点：

1. **彻底掌握四大 32 位 x86 调用约定的核心规则**：能准确说出 `cdecl`、`stdcall`、`fastcall` 与 `thiscall`（含 MSVC 与 GCC 差异）在**参数传递位置**、**入栈顺序**、**栈清理责任方**与**可变参数支持能力**四个维度上的精确区别。
2. **洞悉 `RET imm16` 与 `ADD ESP, imm` 的底层硬件差异**：清楚说明 `ret 0x10`（机器码 `C2 10 00`）如何以单条指令弹出返回地址并回收栈参数，且对标志位 `EFLAGS`（`ZF`/`SF`/`CF`/`OF`）零影响，并理解为什么 Win32 API 大规模采用 `stdcall` 却把 `wsprintfA` 保留为 `cdecl`。
3. **精准追踪寄存器与栈帧状态演变**：能手绘 `stdcall`、`fastcall` 与 `thiscall` 在调用前、进入被调用函数后及返回瞬间的对齐栈帧图，并明确 32 位下的易失寄存器（`EAX`/`ECX`/`EDX`）、非易失寄存器（`EBX`/`ESI`/`EDI`/`EBP`）以及 64 位返回值 `EDX:EAX` 约定。
4. **贯通 32 位到 64 位调用约定的演进脉络**：看懂 Microsoft x64（`RCX`/`RDX`/`R8`/`R9` + Shadow Space）与 Linux System V AMD64（`RDI`/`RSI`/`RDX`/`RCX`/`R8`/`R9` + Red Zone）是如何吸收 32 位 `fastcall` 与 `cdecl` 优点、终结“调用约定混战”的。
5. **具备实战逆向指纹识别能力**：面对 IDA Pro、Ghidra 或 x64dbg 中剥离符号（Stripped）的 32 位 PE/ELF 二进制函数，能在 10 秒内通过调用点与函数尾声的特征准确反推出调用约定与参数个数。

## 核心英文术语对照表

| 英文术语 | 中文含义 | 本课核心理解 |
| :--- | :--- | :--- |
| **`cdecl` (C Declaration)** | C 声明调用约定 | 32 位 C 语言默认约定：全部参数从右向左压栈，由**调用者**通过 `add esp, N` 清理栈空间，天然支持可变参数 |
| **`stdcall` (Standard Call)** | 标准调用约定 | Win32 API（`WINAPI`）核心约定：参数从右向左压栈，但由**被调用者**通过 `ret imm16` 自行清理栈参数，缩减调用点体积 |
| **`fastcall`** | 快速调用约定 | 寄存器与栈混合传参：前两个整型/指针参数依次放入 `ECX` 和 `EDX`，其余参数从右向左压栈，通常由被调用者用 `ret imm16` 清理栈参 |
| **`thiscall`** | C++ 成员函数调用约定 | 专为非静态 C++ 类成员函数设计：MSVC 将隐藏的 `this` 指针放入 `ECX`，其余参数压栈并由被调用者清理；GCC 则将 `this` 作为隐藏第 1 栈参按 `cdecl` 处理 |
| **Callee Cleanup** | 被调用者清理栈 | 由函数自身在返回时弹出调用者压入的栈参数（通过 `ret imm16` 实现）；要求参数字节数在编译期固定，不支持变参 |
| **Caller Cleanup** | 调用者清理栈 | 函数只执行普通 `ret` 返回，由调用者在 `call` 之后执行 `add esp, N` 恢复 `ESP`；支持 `printf` 等变参函数 |
| **`RET imm16`** | 带立即数偏移的近返回指令 | 机器码为 `C2 <imm16>`：先从 `[ESP]` 弹出 4 字节返回地址到 `EIP`（`ESP += 4`），再执行 `ESP += imm16`，不修改任何标志位 |
| **`this` Pointer** | `this` 指针 | C++ 成员函数隐式接收的首个指针参数，指向当前被操作的对象实例内存首地址（在 MSVC 32 位 `thiscall` 中驻留于 `ECX`） |
| **Name Decoration / Mangling** | 名称修饰 / 符号改编 | 编译器在目标文件符号名中嵌入调用约定与参数字节数信息的机制（如 MSVC 的 `_foo`、`_foo@16`、`@foo@16`） |
| **Volatile (Caller-Saved)** | 易失 / 调用者保存寄存器 | 32 位 x86 中为 `EAX`、`ECX`、`EDX`：被调用函数可自由覆写它们，若调用者后续仍需其旧值则必须在 `call` 前自行保存 |
| **Non-Volatile (Callee-Saved)** | 非易失 / 被调用者保存寄存器 | 32 位 x86 中为 `EBX`、`ESI`、`EDI`、`EBP`（及 `ESP`）：被调用函数若要使用它们，必须在序言中压栈保存并在尾声中完整恢复 |
| **Variadic Function** | 可变参数函数 | 参数数量在编译期不固定的函数（如 C 的 `printf`、Win32 的 `wsprintfA`），只能由知晓实参总数的调用者负责清理栈 |

---

## 一、为什么 32 位时代会出现“调用约定动物园”？—— 承接 Part 1 的演进脉络

在上一课（第 28 课 *32-Bit Calling Conventions Part 1*）中，我们解答了“既然这门课主讲 x86-64，为什么还要花时间学 32 位调用约定”的现实原因：**海量历史遗留软件、Windows WOW64 子系统中的 32 位商业客户端、绝大多数传统 Windows 恶意软件（Malware）以及经典二进制漏洞利用样本，至今仍是 32 位 x86（IA-32）架构**。同时，上一课也奠定了 32 位最基础的纯栈调用约定——**`cdecl`**（全部参数从右向左压栈、返回值放 `EAX`、由**调用者**在 `call` 后执行 `add esp, N` 清理栈）。

然而，随着操作系统和大型面向对象程序的普及，工程师们很快在纯粹的 `cdecl` 上撞到了两堵实打实的工程墙：

1. **代码体积膨胀墙（Code Size Bloat）**：
   想象一下 Windows 95/NT 时代内存只有几 MB、磁盘空间寸土寸金的场景。一个 Win32 程序可能在一份可执行文件里调用 `CreateFileA`、`ReadFile`、`MessageBoxA` 等 API 上千次。如果全部使用 `cdecl`，**每一个 `call` 指令后面都必须额外跟一条 3 字节的 `add esp, N` 指令**！调用 1000 次就平白多出 3000 字节的重复机器码。于是微软推崇 **`stdcall`**：把清理栈的工作搬进被调用函数结尾的一条 `ret N` 里，全程序无论调用该函数一万次还是十万次，清理代码只需存在**一份**！
2. **内存访存性能墙（Memory Bandwidth Bottleneck）**：
   每次执行 `push` 把参数写进栈内存、被调用函数再通过 `mov eax, [ebp+0x8]` 从栈内存读回来，都在反复读写主存（或 L1 缓存），而 CPU 内部的通用寄存器访问速度比内存快得多。如果能把最常用的前 1～2 个参数（或者 C++ 对象高频访问的 `this` 指针）直接塞进寄存器里传过去，就能省掉大量栈读写指令。于是诞生了 **`fastcall`** 和 **`thiscall`**！

到了 64 位（x86-64）时代，通用寄存器从 8 个翻倍到 16 个（新增 `R8`–`R15`），AMD 和微软/Unix 社区吸取了 32 位时代“调用约定五花八门、混用即崩溃”的惨痛教训，分别收敛出了各自唯一的标准 ABI。下面这张演进图清晰地勾勒出了从 32 位四大约定到 64 位双雄的血缘关系：

```mermaid
flowchart TD
    A["32位起点: cdecl (全栈传参 + 调用者清理 add esp)"] --> B["痛点1: 每个调用点重复 add esp 增大体积"]
    A --> C["痛点2: 每次传参都读写栈内存降低速度"]
    B --> D["stdcall (Win32 API: 全栈传参 + 被调用者 ret N 清理)"]
    C --> E["fastcall (前2参入 ECX/EDX + 其余压栈 + 被调用者清理)"]
    C --> F["thiscall (C++成员函数: this指针入 ECX + 其余压栈)"]
    D --> G["32位混战隐患: 协议不匹配导致 ESP 失衡崩溃"]
    E --> H["演进至 Windows x64 ABI: 扩展为 RCX/RDX/R8/R9 + 32B Shadow Space"]
    F --> H
    A --> I["演进至 Linux System V AMD64: 扩展为 RDI/RSI/RDX/RCX/R8/R9 + 调用者维护栈帧"]
    E --> I
```

看懂了这张演进脉络，你再也不会把 `cdecl`、`stdcall`、`fastcall`、`thiscall` 当成四套毫无关联的死记硬背规则——它们本质上是在**“栈清理归谁”**和**“前几个参数用不用寄存器”**这两个正交维度上的不同工程权衡！

---

## 二、`stdcall` 与 `RET imm16`：Win32 API 的基石与栈清理机制

### 2.1 `stdcall` 的核心规则与机器码细节

`stdcall`（Standard Call）是微软 Win32 API 的官方默认调用约定。如果你翻看 Windows SDK 的 `<minwindef.h>` 头文件，会发现遍布 Windows 编程教材的宏 `WINAPI`、`APIENTRY` 和 `CALLBACK`，在 32 位 x86 平台上全部被预处理展开为 `__stdcall`：

```c
// Windows SDK 32位 x86 环境下的经典宏定义示意
#define WINAPI      __stdcall
#define CALLBACK    __stdcall
#define WINAPIV     __cdecl     // 注意带 V (Variadic) 的宏专门留给可变参数 API！
```

`stdcall` 与 `cdecl` 只有**一处核心差别**，其余规则完全一致：
- **参数传递位置与顺序**：全部通过栈传递，严格按**从右向左（Right-to-Left）**压栈（最后一个参数位于最高栈地址，第一个参数位于离返回地址最近的 `[ebp+0x8]`）。
- **返回值**：32 位及以下整型/指针通过 `EAX` 返回；64 位整型（如 `int64_t` / `LARGE_INTEGER`）通过 **`EDX:EAX`** 寄存器对返回（高 32 位在 `EDX`，低 32 位在 `EAX`）。
- **栈清理责任方（核心差异！）**：**由被调用者（Callee）负责清理栈上的参数**，使用带 16 位立即数操作数的返回指令 **`ret imm16`**（例如清理 4 个 4 字节参数共 16 字节时，生成 `ret 0x10`）。

### 2.2 硬件级透视：`ret 0x10`（`C2 10 00`）究竟干了什么？

很多初学者容易把 `ret 0x10` 误解成“返回到 `0x10` 这个地址”或者“返回值是 `0x10`”——**大错特错！**

在 Intel SDM（Software Developer's Manual）中，近返回指令 `RET` 有两种常见编码形式：

| 汇编写法（Intel 语法） | 汇编写法（AT&T 语法） | 机器码（十六进制） | CPU 微操作语义 | 对 `EFLAGS` 标志位的影响 |
| :--- | :--- | :--- | :--- | :--- |
| `ret` | `ret` / `retl` | `C3`（1 字节） | 1. `EIP ← [ESP]`<br>2. `ESP ← ESP + 4` | **完全不影响**（`ZF`/`SF`/`CF`/`OF` 不变） |
| `ret 0x10` | `ret $0x10` | `C2 10 00`（3 字节，小端序） | 1. `EIP ← [ESP]`<br>2. `ESP ← ESP + 4`<br>3. `ESP ← ESP + 0x10`（共 `+0x14`） | **完全不影响**（`ZF`/`SF`/`CF`/`OF` 不变） |

请特别注意两个极易忽略的底层细节：
1. **先弹返回地址，再跳越参数**：CPU 并不是先 `ESP += 0x10` 再弹出 `EIP`！它严格先从当前栈顶 `[ESP]` 取出 4 字节返回地址装入 `EIP`（使 `ESP` 上移 4 字节），**然后**才把 `imm16`（此处为 `0x10`）加到 `ESP` 上，相当于一次性把调用者之前压入栈的参数全部“丢弃回收”。
2. **标志位差异**：在 `cdecl` 中，调用者返回后执行 `add esp, 0x10`，由于 `ADD` 是算术指令，它会**改写** `EFLAGS` 中的 `ZF`、`SF`、`CF`、`OF`、`PF`、`AF`！而 `stdcall` 中的 `ret 0x10` 是控制转移与栈调整组合微操作，**绝不会修改 `EFLAGS` 中的任何算术标志位**。

### 2.3 对齐栈帧对比图：`cdecl` vs `stdcall` 返回瞬间

假设调用者 `driver` 调用了拥有 4 个 `int` 参数的函数 `sum_cdecl(0x11, 0x22, 0x33, 0x44)` 与 `sum_stdcall(0x11, 0x22, 0x33, 0x44)`，并假设在压入第 4 个参数 `0x44` 前 `ESP = 0x0019FF40`。下面是两套约定在**函数执行完 `pop ebp`、即将执行返回指令的前一刻**以及**控制权回到调用者之后**的精确栈状态对照：

```text
高地址 (High Memory)
+==============+========================+==============================================+
|  栈内存地址   |       内存内容 (4B)     |   注释 (以 sum_xxx(0x11,0x22,0x33,0x44) 为例)  |
+==============+========================+==============================================+
|  0x0019FF40  |   [调用者原有栈帧...]    | <--- 压参前 ESP (也是最终清理完的目标 ESP!)    |
+--------------+------------------------+----------------------------------------------+
|  0x0019FF3C  |  0x00000044 (第4参 d)   | <--- [ebp+0x14] (最先 push 0x44)             |
|  0x0019FF38  |  0x00000033 (第3参 c)   | <--- [ebp+0x10] (其次 push 0x33)             |
|  0x0019FF34  |  0x00000022 (第2参 b)   | <--- [ebp+0x0c] (再次 push 0x22)             |
|  0x0019FF30  |  0x00000011 (第1参 a)   | <--- [ebp+0x08] (最后 push 0x11)             |
+--------------+------------------------+----------------------------------------------+
|  0x0019FF2C  |  0x00401090 (RetAddr)  | <--- 执行完 pop ebp 后, ESP 指向此处!         |
+--------------+------------------------+----------------------------------------------+
|  0x0019FF28  |  [旧 EBP: 已弹出失效]    |      (函数体运行期间 EBP 曾指向此地址)         |
+==============+========================+==============================================+
低地址 (Low Memory)

------------------ 返回阶段精确状态演化对比 ------------------

【方案 A：cdecl (调用者清理)】
  (1) 被调用者执行: ret (C3)
      -> EIP = 0x00401090, ESP: 0x0019FF2C + 4 = 0x0019FF30  (注意! 4个参数还留在栈上!)
      -> EFLAGS: 未改变
  (2) 调用者紧接着执行: add esp, 0x10 (83 C4 10)
      -> ESP: 0x0019FF30 + 0x10 = 0x0019FF40                 (栈恢复平衡!)
      -> EFLAGS: 被 ADD 指令更新 (正常栈地址下 ZF=0, SF=0, CF=0, OF=0)

【方案 B：stdcall (被调用者清理)】
  (1) 被调用者执行: ret 0x10 (C2 10 00)
      -> EIP = 0x00401090, ESP: 0x0019FF2C + 4 + 0x10 = 0x0019FF40 (一步到位恢复平衡!)
      -> EFLAGS: 完全未改变
  (2) 调用者紧接着: 无需任何栈调整指令，直接读取 EAX 返回值!
```

### 2.4 为什么 `stdcall` 绝对不支持可变参数（Variadic Functions）？

看到 `ret 0x10` 的机器码 `C2 10 00`，答案其实已经不言自明了：**`0x10` 这个偏移量在编译器生成目标文件时就被硬编码写死在机器指令里了！**

以 C 标准库的 `printf(const char *fmt, ...)` 为例：
- 调用点 1 写成 `printf("hi\n");` → 只压了 **1 个参数（4 字节）**；
- 调用点 2 写成 `printf("%d + %d = %d\n", 1, 2, 3);` → 压了 **4 个参数（16 字节）**。

站在 `printf` 函数自身的角度，它在编译时根本不知道未来的调用者会往栈里压几个参数，因此不可能在自己函数末尾写死一条 `ret 0x04` 还是 `ret 0x10`！**只有调用者自己最清楚在这次 `call` 之前压了多少字节的参数**，所以可变参数函数只能采用调用者清理的 `cdecl`。

> [!TIP]
> **逆向视角衔接：Win32 恶意软件分析中的 `WINAPI` 与 `WINAPIV` 规律**
> 在逆向 32 位 Windows PE 恶意软件或驱动时，99% 的系统 API（如 `VirtualAlloc`、`CreateRemoteThread`、`LoadLibraryA`、`MessageBoxA`）都是 `__stdcall`，因此你在调用点之后**绝不会看到 `add esp, N`**。唯一著名的例外群组就是格式化字符串类的可变参数 API（如 `user32!wsprintfA` / `ntdll!_snprintf`），微软头文件专门用 `WINAPIV`（即 `__cdecl`）标注它们——如果你在反汇编里看到调用完 `wsprintfA` 后多出一条 `add esp, 0x14`，千万不要怀疑分析工具出错，那正是 `cdecl` 变参清理的标准签名！

---

## 三、混合寄存器传参：`fastcall` 与 C++ `thiscall` 详解

如果说 `stdcall` 是为了解决“调用点代码冗余”，那么 **`fastcall`** 和 **`thiscall`** 就是 32 位时代为了压榨 CPU 寄存器速度而诞生的两套混合传参方案。

### 3.1 `fastcall`：用 `ECX` 与 `EDX` 抢跑前两个参数

在微软 MSVC 与 GCC/Clang 的 32 位 x86 约定中，`__fastcall`（GCC 写法为 `__attribute__((fastcall))`）遵循以下精确规则：

1. **寄存器传参（左起前两个）**：
   - 第 1 个不大于 32 位的整型或指针参数 → 放入 **`ECX`**；
   - 第 2 个不大于 32 位的整型或指针参数 → 放入 **`EDX`**。
   - （为什么选 `ECX` 和 `EDX` 而跳过 `EAX`？因为 `EAX` 是最繁忙的累加器和返回值寄存器，频繁参与乘除法、字符串操作和返回，保留 `EAX` 自由可用能减少函数体内的寄存器腾挪。）
2. **溢出参数压栈（第 3 个及以后）**：
   - 从第 3 个参数开始，全部按**从右向左**的顺序压入栈中。
   - 这带来一个逆向分析时必须高度警惕的偏移变化：**在 `fastcall` 函数内部，`[ebp+0x8]` 不再是第 1 个参数，而是第 3 个参数！`[ebp+0x0c]` 是第 4 个参数！**
3. **栈清理责任方**：
   - 由**被调用者**通过 `ret imm16` 清理**栈上那部分参数**！
   - 举例：若函数有 4 个 `int` 参数 `sum_fastcall(a, b, c, d)`，由于 `a` 走 `ECX`、`b` 走 `EDX`，真正压在栈上的只有 `c` 和 `d`（共 8 字节），因此函数结尾是 **`ret 0x8`**，而不是 `ret 0x10`！如果一个 `fastcall` 函数只有 1 个或 2 个 `int` 参数，栈上压入 0 字节，结尾就退化为普通 `ret`（`C3`）。
4. **未优化（`-O0` / Debug）模式下的“参数落地（Spilling）”现象**：
   - 当你在无优化编译下反汇编 `sum_fastcall` 时，会发现函数序言先 `sub esp, 0x8` 开辟 8 字节局部变量区，然后立刻执行：
     ```nasm
     mov dword ptr [ebp-0x4], ecx    ; 把第 1 参数从 ECX 备份到局部变量槽 [ebp-4]
     mov dword ptr [ebp-0x8], edx    ; 把第 2 参数从 EDX 备份到局部变量槽 [ebp-8]
     ```
   - 这么做既方便调试器按固定内存地址查看参数值，也能防止后续运算覆写易失寄存器 `ECX`/`EDX`。**开启 `-O2` 优化后，编译器会直接用 `ECX` 和 `EDX` 参与计算，连这两条存储指令都会消失！**

### 3.2 `thiscall`：面向 C++ 对象世界的隐形通道

在 C++ 中，当你写下 `player.AddScore(10, 20);` 时，CPU 硬件本身根本不懂什么是“类（Class）”或“对象（Object）”。编译器在底层实际上把它改写成了一个带隐藏首参的普通 C 风格函数调用：

```c
// C++ 源码写法:
//   int Player::AddScore(int a, int b) { return this->score + a + b; }
//   player.AddScore(10, 20);
//
// 编译器视角下的真实等价签名:
int Player_AddScore(Player * const this, int a, int b) {
    return this->score + a + b;
}
```

这个隐式传入的对象首地址指针 **`this`** 该怎么传递？不同编译阵营在 32 位 x86 上出现了著名的分道扬镳：

| 对比维度 | MSVC（Windows 32 位 C++ 默认） | GCC / Clang（Linux 32 位 C++ 默认） |
| :--- | :--- | :--- |
| **`this` 指针位置** | 固定放入 **`ECX`** 寄存器 | 当作隐藏的**第 1 个栈参数**压入栈顶（位于 `[ebp+0x8]`） |
| **其余显式参数位置** | 从右向左压栈（第 1 显式参数位于 `[ebp+0x8]`） | 从右向左压栈（第 1 显式参数位于 `[ebp+0x0c]`） |
| **栈清理责任方** | **被调用者清理**（`ret imm16`，清理所有显式栈参） | **调用者清理**（与 `cdecl` 完全一致，`add esp, N`） |
| **遇到可变参数成员函数时** | MSVC 自动退化为 **`cdecl`**（连 `this` 也改压栈，调用者清理） | 保持 **`cdecl`** 不变（调用者清理） |

在 Windows 逆向工程（游戏外挂分析、浏览器/Office 漏洞挖掘、大型 C++ 商业软件逆向）中，MSVC 的 `thiscall` 出镜率极高。看到一个调用点前突然出现 `lea ecx, [ebp-0x20]` 或 `mov ecx, esi`，接着 `push 0x14; push 0x0a; call sub_401200`，而且 `sub_401200` 内部一上来就解引用 `[ecx]` 或 `[ecx+0x4]` 并在结尾 `ret 0x8`——**不用怀疑，这就是教科书级的 MSVC 32 位 C++ `thiscall` 成员函数调用！**

### 3.3 对齐寄存器与栈帧图：`fastcall` 与 `thiscall` 实战透视

下面把 `sum_fastcall(0x11, 0x22, 0x33, 0x44)` 和 `calc_thiscall(obj, 0xaa, 0xbb)` 进入函数体并完成序言（Prologue）后的寄存器与栈帧状态并排对比，帮助你彻底建立空间坐标感：

```text
【左图：sum_fastcall(0x11, 0x22, 0x33, 0x44)】      【右图：calc_thiscall(obj, 0xaa, 0xbb)】
入口寄存器状态:                                     入口寄存器状态:
  ECX = 0x00000011  (第 1 参数 a)                     ECX = 0x00521000  (隐藏 this 指针 obj)
  EDX = 0x00000022  (第 2 参数 b)                     EDX = 未用于传参  (任意旧值)

高地址                                              高地址
+------------+------------------+----------------+  +------------+------------------+----------------+
| 相对 EBP   |     栈内存值      |   语义说明      |  | 相对 EBP   |     栈内存值      |   语义说明      |
+------------+------------------+----------------+  +------------+------------------+----------------+
| [ebp+0x0c] | 0x00000044       | 第 4 参数 d     |  | [ebp+0x0c] | 0x000000bb       | 显式第 2 参 b   |
| [ebp+0x08] | 0x00000033       | 第 3 参数 c     |  | [ebp+0x08] | 0x000000aa       | 显式第 1 参 a   |
+------------+------------------+----------------+  +------------+------------------+----------------+
| [ebp+0x04] | RetAddr (4B)     | 返回地址        |  | [ebp+0x04] | RetAddr (4B)     | 返回地址        |
+------------+------------------+----------------+  +------------+------------------+----------------+
| [ebp+0x00] | Saved EBP (4B)   | <-- EBP 指向此处|  | [ebp+0x00] | Saved EBP (4B)   | <-- EBP 指向此处|
+------------+------------------+----------------+  +------------+------------------+----------------+
| [ebp-0x04] | 0x00000011 (ECX) | 溢写保存的参数 a |  | [ebp-0x04] | 0x00521000 (ECX) | 溢写保存的 this |
| [ebp-0x08] | 0x00000022 (EDX) | 溢写保存的参数 b |  |            |  (无此槽)        | <-- ESP 指向-4  |
+------------+------------------+----------------+  +------------+------------------+----------------+
低地址  (ESP 指向 [ebp-0x08])                       低地址  (ESP 指向 [ebp-0x04])

函数尾声:                                           函数尾声:
  leave      ; mov esp, ebp; pop ebp                  leave      ; mov esp, ebp; pop ebp
  ret  0x8   ; 弹出RetAddr并清理 c、d (2*4=8字节)      ret  0x8   ; 弹出RetAddr并清理 a、b (2*4=8字节)
```

请注意上面两张图末尾共同出现的 **`leave`** 指令（机器码 `C9`）：它是 32 位和 64 位 x86 中最经典的“栈帧撤销组合拳”，硬件上完全等价于连续执行两条指令：
1. `mov esp, ebp`（一次性丢弃当前函数的全部局部变量空间）；
2. `pop ebp`（恢复调用者的旧帧指针 `EBP`，使 `ESP` 精准停在返回地址 `[ebp+0x4]` 上）。

紧跟在 `leave` 后面的 `ret 0x8` 会先弹出返回地址，再把 `ESP` 再抬高 8 字节跳过两个栈参数，最终让 `ESP` 完美回到调用者压参之前的位置！

---

## 四、32 位寄存器契约、64 位返回值与跨时代 ABI 全景对照

### 4.1 32 位寄存器易失性规则与子寄存器别名

无论使用 `cdecl`、`stdcall`、`fastcall` 还是 `thiscall`，32 位 x86 的四大主流调用约定共享同一套通用寄存器保存契约：

| 32 位寄存器 | 16 位 / 8 位别名 | 角色分类 | ABI 保存规则与典型用途 |
| :--- | :--- | :--- | :--- |
| **`EAX`** | `AX` / `AH` / `AL` | **易失（Caller-Saved）** | 函数返回值（低 32 位）；算术累加器；被调用者可随意修改 |
| **`ECX`** | `CX` / `CH` / `CL` | **易失（Caller-Saved）** | `fastcall` 第 1 参数；`thiscall` 的 `this` 指针；循环计数器 |
| **`EDX`** | `DX` / `DH` / `DL` | **易失（Caller-Saved）** | `fastcall` 第 2 参数；64 位返回值的高 32 位（`EDX:EAX`） |
| **`EBX`** | `BX` / `BH` / `BL` | **非易失（Callee-Saved）** | 通用基址寄存器；被调用者若修改它，必须先 `push ebx` 再在返回前 `pop ebx` |
| **`ESI`** | `SI`（32 位无 `SIL`） | **非易失（Callee-Saved）** | 源变址寄存器；常用于保存跨调用存活的局部变量或指针 |
| **`EDI`** | `DI`（32 位无 `DIL`） | **非易失（Callee-Saved）** | 目的变址寄存器；同上，被调用者必须保全 |
| **`EBP`** | `BP`（32 位无 `BPL`） | **非易失（Callee-Saved）** | 栈帧基准指针（Frame Pointer）；序言 `push ebp; mov ebp, esp`，尾声恢复 |
| **`ESP`** | `SP`（32 位无 `SPL`） | **特殊栈指针** | 必须严格保持调用前后栈平衡（由调用者或被调用者按约定协同维护） |

> [!TIP]
> **寄存器别名与位宽差异提醒（32 位 vs 64 位）**：
> 1. 在 32 位 x86 模式下，**不存在 `SIL`、`DIL`、`BPL`、`SPL`** 这四个低 8 位寄存器（它们是 x86-64 引入 REX 前缀后才新增的），也没有 `R8`–`R15`。
> 2. 无论 32 位还是 64 位，向 16 位（如 `AX`）或 8 位（如 `AL`/`AH`）写入数据时，**高 16 位或高 24 位保持原样不变（不会清零）**；而只有在 64 位模式下向 32 位寄存器（如 `EAX`）写入结果时，硬件才会自动对 64 位寄存器（`RAX`）的高 32 位执行**隐式零扩展（Zero-Extension）**。
> 3. 在 32 位模式下若函数要返回 64 位整数（例如 `unsigned long long` 返回 `0x1122334455667788ULL`），单个 32 位 `EAX` 装不下，ABI 统一规定拆成 **`EDX:EAX` 寄存器对**：低 32 位 `0x55667788` 放入 `EAX`，高 32 位 `0x11223344` 放入 `EDX`！

### 4.2 32 位四大约定 vs 64 位双雄：终极全景对比表

把第 27 课的 64 位双 ABI 与本课的 32 位四大约定放进同一张总表，整个 x86/x86-64 参数传递版图一目了然：

| 调用约定 | 架构 | 寄存器传参（左→右） | 栈参数顺序 | 栈清理方 | 特殊栈区 | 支持变参 | 典型符号修饰（MSVC） | 主流应用场景 |
| :--- | :---: | :--- | :---: | :---: | :--- | :---: | :--- | :--- |
| **`cdecl`** | 32 位 | 无 | 右→左 | **调用者**（`add esp, N`） | 无 | **是** | `_func` | C/C++ 默认、Linux x86、`printf`、`wsprintfA` |
| **`stdcall`** | 32 位 | 无 | 右→左 | **被调用者**（`ret N`） | 无 | 否 | `_func@N` | Win32 API（`WINAPI`）、回调函数（`CALLBACK`） |
| **`fastcall`** | 32 位 | `ECX`, `EDX` | 右→左 | **被调用者**（`ret N`） | 无 | 否 | `@func@N` | 性能敏感函数、Windows 32 位内核函数 |
| **`thiscall`** | 32 位 | `ECX`（MSVC）；无（GCC） | 右→左 | 被调用者（MSVC）/ 调用者（GCC） | 无 | 否（退化 `cdecl`） | C++ 改编名（含 `AE` 等） | 32 位 C++ 非静态类成员函数 |
| **Windows x64** | 64 位 | `RCX`, `RDX`, `R8`, `R9` | 右→左（放入预留槽） | **调用者**（`add rsp, N`） | **32B Shadow Space** | **是** | 无调用约定修饰 | 64 位 Windows 全部用户态与内核态代码 |
| **System V AMD64** | 64 位 | `RDI`, `RSI`, `RDX`, `RCX`, `R8`, `R9` | 右→左（放入预留槽） | **调用者**（`add rsp, N`） | **128B Red Zone**（叶函数） | **是** | 无调用约定修饰 | Linux / macOS / BSD 64 位全部代码 |

### 4.3 Intel 语法与 AT&T 语法快速对照

本教材主线严格采用 **Intel 语法**（`目标操作数, 源操作数`，与 IDA Pro、x64dbg、Visual Studio、OST2 幻灯片一致），但在 Linux 下用 `objdump -d` 默认输出或阅读 GCC 报错时经常会遇到 **AT&T 语法**（`源操作数, 目标操作数`）。以下是本课核心指令的双语法精确映射：

| 操作语义 | Intel 语法（OST2 / IDA / x64dbg） | AT&T 语法（`objdump` 默认 / GAS） | 关键辨识点 |
| :--- | :--- | :--- | :--- |
| 把 `ECX` 存入 `[ebp-4]` | `mov DWORD PTR [ebp-0x4], ecx` | `mov %ecx, -0x4(%ebp)` | 操作数方向完全相反；AT&T 寄存器带 `%` |
| 把立即数 `0x11` 送入 `ECX` | `mov ecx, 0x11` | `mov $0x11, %ecx` | AT&T 立即数前必须加 `$` |
| 压入立即数 `0x44` | `push 0x44` | `push $0x44` | 不加 `$` 在 AT&T 里会变成读取地址 `0x44` 的内存！ |
| 调用者清理 16 字节栈 | `add esp, 0x10` | `add $0x10, %esp` | 方向反转 + 立即数 `$` + 寄存器 `%` |
| 被调用者清理 8 字节并返回 | `ret 0x8` | `ret $0x8` | **`ret $0x8` 等价于 Intel 的 `ret 0x8`（机器码均为 `C2 08 00`）** |

---

## 五、本地实战验证：用 `gcc -m32` 一次性编译并反汇编四大 32 位调用约定

光看表格还不够过瘾——让我们亲手写一份极简 C 代码，把 `cdecl`、`stdcall`、`fastcall`、`thiscall` 以及 `EDX:EAX` 64 位返回值全部塞进同一个源文件里，直接用 Linux 下的 `gcc -m32` 编译成 32 位 ELF 目标文件并反汇编，逐字节验证我们上面推导出的每一条结论！

> **为什么这份源码特意不 `#include <stdint.h>`？**
> 在许多默认安装的 64 位 Ubuntu/Debian 系统上，未安装 `gcc-multilib` 32 位 C 库头文件时，`gcc -m32` 遇到 `#include <stdint.h>` 会报 `bits/libc-header-start.h: No such file or directory`。而使用纯内置类型（`int`、`unsigned long long`）并仅用 `-c` 编译为目标文件 `.o`，**无需安装任何额外 32 位库即可在标准 64 位 Linux 上直接成功编译并用 `objdump` 反汇编！**

### 5.1 完整可复现实验代码（`cc32_lab.c`）

在 `/tmp` 目录中新建 `/tmp/cc32_lab.c`（实验完成后记得删除临时文件）：

```c
// /tmp/cc32_lab.c — 四大 32 位调用约定 + 64 位返回值对照实验
// 纯 C 内置类型，无标准库头文件依赖，适合在 64 位 Linux 上直接用 gcc -m32 -c 编译分析

// 1. cdecl: 全栈传参（右到左），调用者清理栈
__attribute__((cdecl))
int sum_cdecl(int a, int b, int c, int d) {
    return a + b + c + d;
}

// 2. stdcall: 全栈传参（右到左），被调用者用 ret 0x10 清理栈
__attribute__((stdcall))
int sum_stdcall(int a, int b, int c, int d) {
    return a + b + c + d;
}

// 3. fastcall: a->ECX, b->EDX, c/d 压栈，被调用者用 ret 0x8 清理栈参
__attribute__((fastcall))
int sum_fastcall(int a, int b, int c, int d) {
    return a + b + c + d;
}

// 4. thiscall (MSVC 风格显式属性): self(this)->ECX, a/b 压栈，被调用者用 ret 0x8 清理栈参
__attribute__((thiscall))
int calc_thiscall(int *self, int a, int b) {
    return self[0] + a + b;
}

// 5. 32 位模式返回 64 位整数：低 32 位放 EAX，高 32 位放 EDX (EDX:EAX)
__attribute__((cdecl))
unsigned long long ret64_demo(void) {
    return 0x1122334455667788ULL;
}

// 调用者驱动函数：把四种调用方式的“调用点特征”放在一起直接对比
int driver(int *obj) {
    int r1 = sum_cdecl(0x11, 0x22, 0x33, 0x44);
    int r2 = sum_stdcall(0x11, 0x22, 0x33, 0x44);
    int r3 = sum_fastcall(0x11, 0x22, 0x33, 0x44);
    int r4 = calc_thiscall(obj, 0xaa, 0xbb);
    return r1 + r2 + r3 + r4;
}
```

### 5.2 编译与反汇编命令

```bash
# 编译为 32 位目标文件（禁用 PIC/栈保护/预留出参槽，还原最纯粹的经典 push 风格反汇编）
gcc -m32 -O0 -fno-pic -fno-pie -fno-asynchronous-unwind-tables \
    -fno-stack-protector -mno-accumulate-outgoing-args \
    -c /tmp/cc32_lab.c -o /tmp/cc32_lab.o

# 使用 Intel 语法反汇编并显示重定位符号名 (-r)
objdump -d -r -M intel /tmp/cc32_lab.o

# 可选：用默认 AT&T 语法查看 sum_fastcall 以便双语法对照
objdump -d --disassemble=sum_fastcall /tmp/cc32_lab.o
```

### 5.3 实测反汇编输出与逐行深度注释

以下是上述命令在 Ubuntu 24.04 + GCC 13.3 下的真实反汇编输出（附逐行中文注释）：

```nasm
/tmp/cc32_lab.o:     file format elf32-i386

; ==================== 1. sum_cdecl: 普通 ret (C3) ====================
00000000 <sum_cdecl>:
   0: 55                   push   ebp                     ; 保存调用者的帧指针 EBP
   1: 89 e5                mov    ebp,esp                 ; 建立当前栈帧基准 EBP = ESP
   3: 8b 55 08             mov    edx,DWORD PTR [ebp+0x8] ; 读第 1 参数 a (0x11)
   6: 8b 45 0c             mov    eax,DWORD PTR [ebp+0xc] ; 读第 2 参数 b (0x22)
   9: 01 c2                add    edx,eax                 ; edx = a + b
   b: 8b 45 10             mov    eax,DWORD PTR [ebp+0x10]; 读第 3 参数 c (0x33)
   e: 01 c2                add    edx,eax                 ; edx = a + b + c
  10: 8b 45 14             mov    eax,DWORD PTR [ebp+0x14]; 读第 4 参数 d (0x44)
  13: 01 d0                add    eax,edx                 ; eax = a + b + c + d (放入返回值寄存器 EAX)
  15: 5d                   pop    ebp                     ; 恢复调用者的 EBP
  16: c3                   ret                            ; 【特征】普通 ret，不清理调用者压入的 16 字节参数！

; ==================== 2. sum_stdcall: ret 0x10 (C2 10 00) ====================
00000017 <sum_stdcall>:
  17: 55                   push   ebp                     ; 保存旧 EBP
  18: 89 e5                mov    ebp,esp                 ; 建立栈帧
  1a: 8b 55 08             mov    edx,DWORD PTR [ebp+0x8] ; 读第 1 参数 a（函数体前部与 cdecl 完全一致！）
  1d: 8b 45 0c             mov    eax,DWORD PTR [ebp+0xc] ; 读第 2 参数 b
  20: 01 c2                add    edx,eax                 ; edx = a + b
  22: 8b 45 10             mov    eax,DWORD PTR [ebp+0x10]; 读第 3 参数 c
  25: 01 c2                add    edx,eax                 ; edx = a + b + c
  27: 8b 45 14             mov    eax,DWORD PTR [ebp+0x14]; 读第 4 参数 d
  2a: 01 d0                add    eax,edx                 ; 返回值存入 EAX
  2c: 5d                   pop    ebp                     ; 恢复旧 EBP
  2d: c2 10 00             ret    0x10                    ; 【特征】弹出返回地址后 ESP += 0x10 (清理 4*4=16B)！

; ==================== 3. sum_fastcall: ECX/EDX + ret 0x8 ====================
00000030 <sum_fastcall>:
  30: 55                   push   ebp                     ; 保存旧 EBP
  31: 89 e5                mov    ebp,esp                 ; 建立栈帧
  33: 83 ec 08             sub    esp,0x8                 ; 开辟 8 字节局部槽，用于存放寄存器传来的 a 和 b
  36: 89 4d fc             mov    DWORD PTR [ebp-0x4],ecx ; 【特征】把第 1 参数 (ECX) 溢写到本地 [ebp-0x4]
  39: 89 55 f8             mov    DWORD PTR [ebp-0x8],edx ; 【特征】把第 2 参数 (EDX) 溢写到本地 [ebp-0x8]
  3c: 8b 55 fc             mov    edx,DWORD PTR [ebp-0x4] ; 取出 a
  3f: 8b 45 f8             mov    eax,DWORD PTR [ebp-0x8] ; 取出 b
  42: 01 c2                add    edx,eax                 ; edx = a + b
  44: 8b 45 08             mov    eax,DWORD PTR [ebp+0x8] ; 【注意】[ebp+0x8] 现在是第 3 参数 c！
  47: 01 c2                add    edx,eax                 ; edx = a + b + c
  49: 8b 45 0c             mov    eax,DWORD PTR [ebp+0xc] ; 【注意】[ebp+0xc] 现在是第 4 参数 d！
  4c: 01 d0                add    eax,edx                 ; 返回值存入 EAX
  4e: c9                   leave                          ; 等价于 mov esp, ebp; pop ebp
  4f: c2 08 00             ret    0x8                     ; 【特征】只清理栈上的 c 和 d (2*4=8 字节)！

; ==================== 4. calc_thiscall: ECX(this) + ret 0x8 ====================
00000052 <calc_thiscall>:
  52: 55                   push   ebp                     ; 保存旧 EBP
  53: 89 e5                mov    ebp,esp                 ; 建立栈帧
  55: 83 ec 04             sub    esp,0x4                 ; 开辟 4 字节局部槽保存 this 指针
  58: 89 4d fc             mov    DWORD PTR [ebp-0x4],ecx ; 【特征】把隐藏 this 指针 (ECX) 保存到 [ebp-0x4]
  5b: 8b 45 fc             mov    eax,DWORD PTR [ebp-0x4] ; 取出 this 指针到 EAX
  5e: 8b 10                mov    edx,DWORD PTR [eax]     ; 解引用 self[0] (即 this->field_0)
  60: 8b 45 08             mov    eax,DWORD PTR [ebp+0x8] ; 读显式第 1 参数 a (0xaa)
  63: 01 c2                add    edx,eax                 ; edx = self[0] + a
  65: 8b 45 0c             mov    eax,DWORD PTR [ebp+0xc] ; 读显式第 2 参数 b (0xbb)
  68: 01 d0                add    eax,edx                 ; eax = self[0] + a + b
  6a: c9                   leave                          ; 释放局部槽并恢复 EBP
  6b: c2 08 00             ret    0x8                     ; 【特征】清理 2 个显式栈参数 a、b (8 字节)！

; ==================== 5. ret64_demo: 64 位返回值 EDX:EAX ====================
0000006e <ret64_demo>:
  6e: 55                   push   ebp                     ; 保存旧 EBP
  6f: 89 e5                mov    ebp,esp                 ; 建立栈帧
  71: b8 88 77 66 55       mov    eax,0x55667788          ; 低 32 位放入 EAX
  76: ba 44 33 22 11       mov    edx,0x11223344          ; 高 32 位放入 EDX（拼合为 EDX:EAX）
  7b: 5d                   pop    ebp                     ; 恢复旧 EBP
  7c: c3                   ret                            ; 返回

; ==================== 6. driver: 四个调用点同屏对比！ ====================
0000007d <driver>:
  7d: 55                   push   ebp
  7e: 89 e5                mov    ebp,esp
  80: 83 ec 10             sub    esp,0x10                ; 为 r1, r2, r3, r4 分配 16 字节局部空间

  ; --- 调用 1: sum_cdecl(0x11, 0x22, 0x33, 0x44) ---
  83: 6a 44                push   0x44                    ; 从右向左压栈: d, c, b, a
  85: 6a 33                push   0x33
  87: 6a 22                push   0x22
  89: 6a 11                push   0x11
  8b: e8 fc ff ff ff       call   8c <driver+0xf>         ; 重定位指向 sum_cdecl
  90: 83 c4 10             add    esp,0x10                ; 【cdecl 铁证】调用者手动清理 16 字节！
  93: 89 45 fc             mov    DWORD PTR [ebp-0x4],eax ; r1 = 返回值

  ; --- 调用 2: sum_stdcall(0x11, 0x22, 0x33, 0x44) ---
  96: 6a 44                push   0x44                    ; 同样从右向左压 4 个参数
  98: 6a 33                push   0x33
  9a: 6a 22                push   0x22
  9c: 6a 11                push   0x11
  9e: e8 fc ff ff ff       call   9f <driver+0x22>        ; 重定位指向 sum_stdcall
  ; 【stdcall 铁证】注意这里没有 add esp, 0x10！因为 sum_stdcall 已经用 ret 0x10 清完了！
  a3: 89 45 f8             mov    DWORD PTR [ebp-0x8],eax ; r2 = 返回值

  ; --- 调用 3: sum_fastcall(0x11, 0x22, 0x33, 0x44) ---
  a6: 6a 44                push   0x44                    ; 第 4 参数压栈
  a8: 6a 33                push   0x33                    ; 第 3 参数压栈
  aa: ba 22 00 00 00       mov    edx,0x22                ; 【fastcall 铁证】第 2 参数入 EDX
  af: b9 11 00 00 00       mov    ecx,0x11                ; 【fastcall 铁证】第 1 参数入 ECX
  b4: e8 fc ff ff ff       call   b5 <driver+0x38>        ; 重定位指向 sum_fastcall
  ; 【fastcall 铁证】调用后无 add esp！因为 sum_fastcall 用 ret 0x8 清了 0x33 和 0x44！
  b9: 89 45 f4             mov    DWORD PTR [ebp-0xc],eax ; r3 = 返回值

  ; --- 调用 4: calc_thiscall(obj, 0xaa, 0xbb) ---
  bc: 8b 45 08             mov    eax,DWORD PTR [ebp+0x8] ; 取出 driver 的参数 obj 指针
  bf: 68 bb 00 00 00       push   0xbb                    ; 显式第 2 参数压栈
  c4: 68 aa 00 00 00       push   0xaa                    ; 显式第 1 参数压栈
  c9: 89 c1                mov    ecx,eax                 ; 【thiscall 铁证】对象指针 obj 送入 ECX (不动 EDX)！
  cb: e8 fc ff ff ff       call   cc <driver+0x4f>        ; 重定位指向 calc_thiscall
  ; 【thiscall 铁证】调用后无 add esp！calc_thiscall 用 ret 0x8 清了 0xaa 和 0xbb！
  d0: 89 45 f0             mov    DWORD PTR [ebp-0x10],eax; r4 = 返回值

  ; --- 求和并返回 r1 + r2 + r3 + r4 ---
  d3: 8b 55 fc             mov    edx,DWORD PTR [ebp-0x4]
  d6: 8b 45 f8             mov    eax,DWORD PTR [ebp-0x8]
  d9: 01 c2                add    edx,eax
  db: 8b 45 f4             mov    eax,DWORD PTR [ebp-0xc]
  de: 01 c2                add    edx,eax
  e0: 8b 45 f0             mov    eax,DWORD PTR [ebp-0x10]
  e3: 01 d0                add    eax,edx
  e5: c9                   leave
  e6: c3                   ret
```

顺便对比一下 `sum_fastcall` 的默认 **AT&T 语法**反汇编输出（执行 `objdump -d --disassemble=sum_fastcall /tmp/cc32_lab.o`）：

```asm
00000030 <sum_fastcall>:
  30: 55                   push   %ebp
  31: 89 e5                mov    %esp,%ebp
  33: 83 ec 08             sub    $0x8,%esp
  36: 89 4d fc             mov    %ecx,-0x4(%ebp)
  39: 89 55 f8             mov    %edx,-0x8(%ebp)
  ...
  4e: c9                   leave
  4f: c2 08 00             ret    $0x8        # 注意 AT&T 语法下的 ret $0x8！
```

验证完毕后，务必清理 `/tmp` 下的临时文件：

```bash
rm -f /tmp/cc32_lab.c /tmp/cc32_lab.o
```

> [!TIP]
> **逆向实战速查：10 秒锁定未知 32 位函数调用约定的“四步指纹法”**
> 在 IDA Pro / Ghidra / x64dbg 中遇到一个无符号函数 `sub_401500` 时，按以下顺序观察即可秒判：
> 1. **看函数末尾的返回指令**：
>    - 若为 `ret N`（如 `ret 0x0c`）：立刻排除 `cdecl`，锁定在 `stdcall` / `fastcall` / MSVC `thiscall` 中，且**栈参数恰好占 `N` 字节**（通常为 `N / 4` 个 32 位参数）。
>    - 若为普通 `ret`（`C3`）：再跳去交叉引用（Xrefs）看调用点！
> 2. **看调用点（`call` 之后紧邻指令）**：
>    - 紧跟着 `add esp, N`（或连续 `pop ecx` 清理栈）→ **铁板钉钉的 `cdecl`**（或 GCC 32 位 `thiscall`）。
>    - 没有任何栈清理，且 `call` 前没有 `push` → 可能是 0 参 `stdcall`、或仅靠寄存器传参的 1～2 参 `fastcall` / `thiscall`。
> 3. **看函数开头是否“未定义先读取” `ECX` / `EDX`（以及 `call` 之前的寄存器赋值）**：
>    - 只读 `ECX`（且往往将其当作结构体/对象首地址解引用 `[ecx+offset]`，常见于虚表调用 `mov eax, [ecx]; call [eax+0x8]`）→ **MSVC `thiscall`**！
>    - 同时先读 `ECX` 和 `EDX` → **`fastcall`**！
>    - `ECX`/`EDX` 在被覆写前从未被读取 → **`cdecl`** 或 **`stdcall`**！
> 4. **如果有导出表/符号表，直接看微软名称修饰**：
>    - `_func` → `cdecl`；`_func@16` → `stdcall`（共 16 字节参数）；`@func@16` → `fastcall`（寄存器 + 栈共 16 字节参数）。

### 5.4 32 位调用约定逆向与开发的三大高频踩坑点

掌握了上述四步指纹法后，在实际逆向工程与底层 Hook 开发中，仍有三类极易让初学者判断失误甚至导致目标进程瞬间崩溃的陷阱需要重点防范：

> [!WARNING]
> **常见坑点与避坑指南（实战高频踩雷区）**
> 1. **GCC 现代版本的栈传参伪装（`-maccumulate-outgoing-args`）**：在 Linux 下如果不加 `-mno-accumulate-outgoing-args`，GCC 32 位编译 `cdecl` 函数时**常常不会生成 `push` 和 `add esp`**！相反，它会在函数开头一次性 `sub esp, 0x20` 预留出最大出参区并保持 16 字节对齐，然后用 `mov DWORD PTR [esp], 0x11`、`mov DWORD PTR [esp+4], 0x22` 直接写栈后 `call`。初学者看到没有 `add esp` 千万别误判成 `stdcall`——此时必须以**被调用函数末尾是 `ret` 还是 `ret N`**为准！
> 2. **Delphi / Borland 的非标准 `fastcall`（`register` 约定）**：如果你逆向的是 Delphi 或 C++ Builder 编译的 32 位 Windows 软件（在木马、外挂和老牌工具中极常见），它的默认调用约定叫 **`register`**——前三个参数依次放入 **`EAX`、`EDX`、`ECX`**（注意顺序和寄存器都与微软 `ECX`/`EDX` 完全不同！），剩余参数从左向右压栈并由被调用者清理。若按微软 `fastcall` 强行分析会彻底看错参数！
> 3. **函数指针调用约定不匹配的灾难性后果（Stack Corruption）**：在编写 Hook、DLL 注入或通过 `GetProcAddress` 动态调用 Win32 API 时，如果忘记给函数指针加上 `__stdcall`（默认按 `__cdecl` 调用），就会发生**双重清理栈（Double Stack Cleanup）**：被调用的 Win32 API 用 `ret 0x10` 抬高了 `ESP` 16 字节，返回后调用者又执行了一次 `add esp, 0x10`！瞬间导致 `ESP` 越过当前栈帧，函数一返回就直接跳转到垃圾地址崩溃！

---

## 课后动手小练习

### 练习 1：剥离符号的 32 位汇编“破案”实战

假设你在 x64dbg 中截取到下面三段彼此独立的 32 位调用与被调函数片段（Intel 语法）。请逐一判断每段的**调用约定**、**总参数个数**，并还原出最可能的 **C / C++ 函数原型**：

```nasm
; === 片段 A ===
; 调用点:
push    0x30
push    0x20
push    0x10
call    sub_401100
add     esp, 0xc

; sub_401100 尾声:
pop     ebp
ret

; === 片段 B ===
; 调用点:
push    0x5
mov     edx, 0x4
mov     ecx, 0x3
call    sub_401200
mov     [ebp-0x4], eax

; sub_401200 尾声:
leave
ret     0x4

; === 片段 C ===
; 调用点:
push    0x64
lea     ecx, [ebp-0x18]
call    sub_401300

; sub_401300 片段:
push    ebp
mov     ebp, esp
mov     eax, [ecx+0x8]
add     eax, [ebp+0x8]
mov     [ecx+0x8], eax
pop     ebp
ret     0x4
```

<details><summary>点击查看参考答案与解析</summary>

1. **片段 A：`cdecl`，共 3 个 32 位参数**
   - **依据**：调用点压入 3 个 4 字节参数（`0x30, 0x20, 0x10`，从右向左），且在 `call` 之后由调用者执行 `add esp, 0xc`（12 字节 = 3 × 4）；同时 `sub_401100` 以普通 `ret` 结尾。
   - **C 原型还原**：`int __cdecl sub_401100(int a, int b, int c);`（本次调用为 `sub_401100(0x10, 0x20, 0x30)`）。

2. **片段 B：`fastcall`，共 3 个 32 位参数**
   - **依据**：调用点先压入 1 个栈参数 `0x5`，随后把 `0x4` 放入 `EDX`、把 `0x3` 放入 `ECX`；调用后无 `add esp`，而被调用者以 `ret 0x4` 自行清理了栈上的那 1 个参数（4 字节）。
   - **C 原型还原**：`int __fastcall sub_401200(int a, int b, int c);`（本次调用为 `sub_401200(0x3, 0x4, 0x5)`）。

3. **片段 C：MSVC `thiscall`（C++ 非静态成员函数），共 1 个隐藏 `this` 指针 + 1 个显式整型参数**
   - **依据**：调用点将局部对象地址 `lea ecx, [ebp-0x18]` 传入 `ECX`，仅压入 1 个显式参数 `0x64`；函数体内直接把 `ECX` 当结构体指针访问 `[ecx+0x8]` 并加上 `[ebp+0x8]` 后写回，最后用 `ret 0x4` 清理显式参数。
   - **C++ 原型还原**：`int __thiscall MyClass::AddToField8(int delta);`（等价 C 视角 `int sub_401300(MyClass *this, int delta)`，执行 `this->field_8 += delta;` 并返回更新后的值）。

</details>

### 练习 2：当 `cdecl` 指针误调 `stdcall` 函数时，`ESP` 会偏移多少？

某 32 位 Windows 程序通过 `GetProcAddress` 获取了 `MessageBoxA` 的地址（真实签名为 `int __stdcall MessageBoxA(HWND hWnd, LPCSTR lpText, LPCSTR lpCaption, UINT uType)`，共 4 个 4 字节参数）。程序员粗心地把函数指针声明成了默认 `cdecl`：

```c
typedef int (*BAD_MSGBOX)(void*, const char*, const char*, unsigned int); // 漏写 __stdcall！
```

假设在 `BAD_MSGBOX` 压入第一个参数前，`ESP = 0x0019FE80`。请逐步计算：
1. 压入 4 个参数并执行 `call` 刚进入 `MessageBoxA` 第一条指令时，`ESP` 是多少？
2. `MessageBoxA` 执行完 `ret 0x10` 刚回到调用者时，`ESP` 是多少？
3. 调用者紧接着按 `cdecl` 规则执行 `add esp, 0x10` 后，`ESP` 变成了多少？与正确值偏差多少字节，会引发什么后果？

<details><summary>点击查看参考答案与解析</summary>

1. **刚进入 `MessageBoxA` 时**：
   - 压入 4 个 4 字节参数：`ESP = 0x0019FE80 - 0x10 = 0x0019FE70`；
   - `call` 压入 4 字节返回地址：`ESP = 0x0019FE70 - 0x04 = 0x0019FE6C`。

2. **`MessageBoxA` 执行 `ret 0x10` 刚返回调用者时**：
   - 弹出 4 字节返回地址：`ESP = 0x0019FE6C + 0x04 = 0x0019FE70`；
   - 立即数清理 16 字节参数：`ESP = 0x0019FE70 + 0x10 = 0x0019FE80`（此时栈其实**已经完全恢复平衡**！）。

3. **调用者画蛇添足执行 `add esp, 0x10` 后**：
   - `ESP = 0x0019FE80 + 0x10 = 0x0019FE90`！
   - **偏差**：`ESP` 比正确值凭空**高出了 `0x10`（16 字节）**，直接吞掉了调用者自己栈帧中上方的 16 字节数据！
   - **后果**：如果调用者未使用 `EBP` 帧指针（例如开启 `-fomit-frame-pointer` 或 Release 优化），后续所有 `[esp+offset]` 访问全部错位，且在调用者执行 `ret` 时会从错误地址取出垃圾数据装入 `EIP`，瞬间触发 **Access Violation (`0xC0000005`) 崩溃**；即使在 Visual Studio Debug 模式下开启了 `/RTCs`，运行时也会立刻弹出经典报错对话框：*“The value of ESP was not properly saved across a function call”*！

</details>

### 练习 3：从 32 位跨越到 64 位——C++ `this` 指针去哪儿了？

结合第 27 课（64 位双 ABI）与本课（32 位 `thiscall`），思考：当你把同一份 C++ 成员函数 `int Player::AddScore(int a, int b)` 分别编译为 **Windows x64** 与 **Linux x86-64** 可执行文件时，隐藏的 `this` 指针以及显式参数 `a`、`b` 分别放在哪些寄存器中？还会出现 `ret 0x8` 吗？

<details><summary>点击查看参考答案与解析</summary>

在 64 位时代，不再存在独立的 `thiscall` / `stdcall` / `fastcall`，C++ 非静态成员函数的 `this` 指针一律等价于**该平台唯一 ABI 的第 1 个整型/指针参数**，且**永远不会再出现 `ret imm16`**（全部由调用者维护栈帧平衡）：

- **Windows x64（Microsoft x64 ABI）**：
  - `this` 指针 → **`RCX`**（第 1 参数，恰好延续了 MSVC 32 位 `thiscall` 用 `ECX` 传 `this` 的传统！）
  - 显式参数 `a` → **`EDX`**（`RDX` 低 32 位，第 2 参数）
  - 显式参数 `b` → **`R8D`**（`R8` 低 32 位，第 3 参数）
  - 结尾为普通 `ret`（`C3`），且调用者须提前预留 32 字节 Shadow Space。
- **Linux / macOS x86-64（System V AMD64 ABI）**：
  - `this` 指针 → **`RDI`**（第 1 参数）
  - 显式参数 `a` → **`ESI`**（`RSI` 低 32 位，第 2 参数）
  - 显式参数 `b` → **`EDX`**（`RDX` 低 32 位，第 3 参数）
  - 结尾为普通 `ret`（`C3`），无 Shadow Space。

</details>

<!-- NEXT_STEP_NAV_START -->
---

> ⬅️ 上一课：[32 位 x86 调用约定（上）——栈传参机制、`cdecl` 与 `stdcall…](./28-function-parameters-32-bit-calling-conventions-part-1-arch.md) ｜ 📖 [本课目录](./README.md) ｜ ➡️ 下一课：[悬疑清单 #1 终极揭秘：为什么空 `main()` 也要 `sub rsp, 28…](./30-function-parameters-mystery-listery-1-solved-architecture.md)
