# 第 62 课：在 Visual Studio 中编写 x64 汇编（上）——配置 MASM (`ml64`) 工程与首个混合程序实战（Writing Assembly: In Visual Studio Part 1 - Architecture 1001: x86-64 Assembly）

> 📍 **当前位置**：[首页](../../README.md) › [🧭 通关向导](../../LEARNING-PATH.md) › [阶段 2](../README.md) › [2.1 x86-64 汇编主课（OST2 Arch1001）](./README.md) › 第 62 / 69 课

> | 项目 | 内容 |
> | :--- | :--- |
> | **所属阶段** | [阶段 2：汇编入门（x86-64 主线 & ARM 选修）](../README.md) |
> | **所属课程** | [2.1 x86-64 汇编主课 — OST2 Architecture 1001](./README.md)（第 62 / 69 课） |
> | **原视频 / 课程直达** | [YouTube 第 62 课原视频](https://www.youtube.com/watch?v=bLLYgPnds98&list=PLUFkSN0XLZ-m9B0DhHjkXd8foIMuZO1Gd&index=62) ｜ [OST2 官网免费课程页（无广告+测验）](https://ost2.fyi/Arch1001) |
> | **时长 / 章节范围** | `3:39`（Visual Studio 写汇编三部曲之第 1 部分：启用 MASM 构建自定义、配置 x64 `ml64.exe` 目标、剖析 `.asm` 文件基本骨架、从 C 调用首个 64 位汇编函数与调试步入） |
> | **前置知识** | 第 10 课（Visual Studio 调试基础）、第 27 课（Windows x64 调用约定）、第 61 课（写汇编导论与 ABI 契约） |
> | **资料溯源与严谨度标注** | 基于本集原视频元数据与对应核心逆向技术原理编写，原样本逐帧细节与偏移请对照原视频；本文 Visual Studio MSBuild/MASM (`ml64.exe`) 工程配置步骤与错误码对照微软官方文档与 OST2 Arch1001 课程实验体系编写；为了让无 Windows/Visual Studio 环境的读者也能逐条指令复现 Windows x64 ABI，本文额外提供利用 GCC `__attribute__((ms_abi))` 在 Linux x86-64（GCC 13.3 + GNU Binutils 2.42 + GDB 15）上实测采集的真实 Shadow Space (`sub rsp, 0x20`) 反汇编与单步快照。 |

## 本节学习目标

完成本课学习与实操复现后，你应当能够独立做到以下 5 点：

1. **彻底掌握 Visual Studio x64 工程启用 MASM (`ml64.exe`) 的完整配置流程**：熟练完成切换 **`x64` 平台**、开启 **`Build Customizations -> masm (.targets, .props)`**、添加 `.asm` 源文件并验证 **`Item Type = Microsoft Macro Assembler`**，彻底告别新建 `.asm` 却不参与编译的尴尬。
2. **精准理解 `cl.exe`、`ml64.exe` 与 `link.exe` 的协作机制**：分清 32 位 `ml.exe`（有 `_cdecl` 前导下划线、支持 `__asm`）与 64 位 `ml64.exe`（无前导下划线、仅支持独立 `.asm` 文件）在符号命名与工具链行为上的本质差异。
3. **能够徒手写出结构完整的 64 位 MASM `.asm` 文件骨架**：正确使用 `.code`、`.data`、`PROC` / `ENDP`、`PUBLIC`、`END` 等 MASM 伪指令，并牢记 MASM 十六进制常量（如 `0CAFEh` 必须补前导 `0`）的特殊词法规则。
4. **熟练编写并单步调试符合 Windows x64 ABI 的叶子汇编函数**：正确接收 `RCX/RDX/R8/R9` 四个寄存器参数、使用 `RAX` 返回 64 位/32 位结果、严守非易失寄存器保护红线，并读懂 Visual Studio Debug 模式下 `F11` 步入时撞见的 **ILT 增量链接跳板（`jmp` Thunk）**。
5. **能够用 Linux GCC `__attribute__((ms_abi))` 等价复现 Windows x64 调用现场**：即便手头只有 Linux 机器，也能亲眼在 `objdump` 和 `gdb` 里看到编译器为 Windows x64 函数生成的 32 字节 Shadow Space（`sub rsp, 0x20`）与 `RCX/RDX/R8/R9` 传参指令。

## 核心英文术语对照表

| 英文术语 | 中文含义 | 本课核心理解 |
| :--- | :--- | :--- |
| **MASM (`ml64.exe`)** | 微软 64 位宏汇编器 | Visual Studio 自带的 x64 汇编器（32 位版本叫 `ml.exe`），把 `.asm` 文件汇编为 Windows COFF 格式的 `.obj` 目标文件 |
| **Build Customizations** | 生成自定义 | Visual Studio 项目右键菜单项，用于向 MSBuild 注册额外编译规则；勾选 `masm (.targets, .props)` 后 IDE 才认识 `.asm` 文件 |
| **Item Type** | 文件项类型 | 单个源文件的构建属性；`.asm` 文件必须设为 `Microsoft Macro Assembler` 才会交给 `ml64.exe` 处理，否则会被跳过或误当 C++ 编译 |
| **COFF Object File (`.obj`)** | 通用对象文件格式 | Windows 平台编译器（`cl.exe`）与汇编器（`ml64.exe`）共同输出的目标文件格式，由 `link.exe` 合并为最终 PE64 `.exe` |
| **`.code` / `.data` Directive** | 代码段 / 数据段伪指令 | MASM 区段伪指令：`.code` 告知 `ml64` 把后续指令放入可执行节区 `.text`；`.data` 放入可读可写已初始化数据节区 |
| **`PROC` / `ENDP`** | 过程定义起止伪指令 | MASM 中划定函数边界的成对伪指令；在 `ml64` 中 `PROC` 默认将函数符号设为 `PUBLIC` 公开导出（除非显式写 `PROC PRIVATE`） |
| **`END` Directive** | 文件结束伪指令 | MASM 强制要求放在 `.asm` 文件最后一行的伪指令，通知汇编器停止解析；漏写必报 `error A2088` |
| **Radix Suffix (`h` / `b`)** | 进制后缀表示法 | MASM 传统数值写法：十六进制用后缀 `h`（如 `1337h`），**若首字符为 `A–F` 必须前置 `0`（如 `0CAFEh`）**，否则被误判为未定义变量名 |
| **ILT (Incremental Linking Table)** | 增量链接跳转表 | Visual Studio Debug 模式默认开启的机制：`call func` 先跳到一个 5 字节 `jmp func` 跳板，方便修改代码后免全量重链接 |
| **Shadow Space (`sub rsp, 20h`)** | 32 字节影子空间 | Windows x64 ABI 强制调用者在每次 `CALL` 前预留的 `0x20` 字节栈空间，位于返回地址正上方 `[RSP+0x08]..[RSP+0x27]` |
| **Symbol Decoration (No Leading `_`)** | x64 符号无前导下划线规则 | 与古老的 32 位 x86 `_cdecl`（在符号前自动加 `_`）不同，Windows x64 C 函数与 MASM 符号名**完全按原样一一对应** |
| **`__attribute__((ms_abi))`** | GCC 微软 ABI 扩展属性 | Linux GCC/Clang 支持的函数属性，强制编译器按 Windows x64 ABI（`RCX/RDX/R8/R9` + 32 字节 Shadow Space）生成调用代码 |

---

## 一、底层机制揭秘：Visual Studio 如何把 `.c` 和 `.asm` 拼成一个 `.exe`？

很多初学者第一次在 Visual Studio 里新建一个 `test.asm` 文件并点击 `Ctrl+Shift+B`（Build）时，会遇到一件极其离谱的事：**Visual Studio 压根没有编译这个 `.asm` 文件，或者直接报 `LNK2019: unresolved external symbol`！**

这不是你的汇编语法写错了，而是因为 **Visual Studio 的构建引擎 MSBuild 默认只挂载了 C/C++ 编译器（`cl.exe`）的规则，并没有默认启用汇编器（`ml64.exe`）的构建管线！**

一旦我们通过 `Build Customizations` 启用了 MASM 规则，Visual Studio 内部的混合构建管线就会自动按下图运转：

```mermaid
flowchart TD
    MainC["C 源文件 main.c (声明 extern 外部函数)"] --> CL["MSVC 编译器 cl.exe (仅编译不链接)"]
    AsmFile["MASM 源文件 win64_demo.asm (Item Type 设为 MASM)"] --> ML64["64 位宏汇编器 ml64.exe (仅汇编不链接)"]
    CL --> MainObj["COFF 目标文件 main.obj (含未解析符号 compute_win64)"]
    ML64 --> AsmObj["COFF 目标文件 win64_demo.obj (导出符号 compute_win64)"]
    MainObj --> Linker["MSVC 链接器 link.exe"]
    AsmObj --> Linker
    CRT["Windows CRT 库 (提供 printf / 启动代码)"] --> Linker
    Linker --> PE64["64 位可执行文件 app.exe (PE64 + PDB 调试符号)"]
    PE64 --> VSDebug["Visual Studio 调试器 (Disassembly + Registers + Memory)"]
```

### 特别注意：32 位 (`ml.exe`) 与 64 位 (`ml64.exe`) 的三大关键差异

在网上搜索 Visual Studio MASM 教程时，大量十几年前的老博客还在写 32 位教程（带有 `.386`、`.model flat, stdcall`、`_my_func` 等字样）。**如果你直接把 32 位模板抄进 64 位工程，会满屏报错！** 请务必分清两代工具链的界限：

| 对比项 | 32 位 MASM (`ml.exe`，x86 / Win32 平台) | 64 位 MASM (`ml64.exe`，x64 平台，**本课主角**) |
| :--- | :--- | :--- |
| **文件头伪指令** | 必须写 `.386`、`.model flat, c`、`.stack 4096` | **全部废弃！** 64 位平坦内存模型已固定，写 `.model` 反而直接报错 `error A2008` |
| **内联汇编 `__asm`** | MSVC 32 位支持 `__asm { ... }` | **彻底移除！** 在 x64 下写 `__asm` 立即触发 `error C4235` |
| **C 函数符号命名** | `_cdecl` 会自动在 C 函数名前加下划线（C 里叫 `foo`，汇编里必须写成 `_foo`） | **彻底取消前导下划线！** C 里声明 `compute_win64`，`.asm` 里就原样写 `compute_win64 PROC` |
| **寄存器与传参** | `EAX..EDI`，参数大多压栈 | `RAX..R15`，前 4 参数放 **`RCX, RDX, R8, R9`**，且调用者必须留 32 字节 Shadow Space |

---

## 二、五步零踩坑：手把手配置 Visual Studio x64 MASM 工程

在 OST2 Architecture 1001 的 **Writing Assembly: In Visual Studio Part 1** 中，最先要跨过的门槛就是把一个标准 Visual Studio C/C++ 项目改造成“支持 C 与 64 位 MASM 混合编译与源码级单步调试”的实验环境。请严格按以下 **5 个步骤** 操作（Visual Studio 2019 / 2022 社区版完全一致）：

### 步骤 1：新建空项目并**第一时间把平台切到 `x64`**

1. 打开 Visual Studio → `Create a new project` → 选择 **Empty Project (C++)**（空项目，或者直接在 OST2 课程配套的 `Arch1001_x86-64_asm_code_for_class` 解决方案中新建子项目）。
2. **最关键一步**：看顶部工具栏的平台下拉框，如果显示的是 `x86`（或 `Win32`），**立刻切换为 `x64`**！配置保持 `Debug`（这样才能完整保留未优化代码与 PDB 调试符号，方便单步观察每条指令）。

### 步骤 2：为当前项目启用 MASM 生成自定义（Build Customizations）

1. 在右侧 **Solution Explorer（解决方案资源管理器）** 中，**右键点击你的项目名称**（注意：是**项目名**，不是顶层的 Solution 解决方案名，也不是 Source Files 文件夹！）。
2. 依次点击：**`Build Dependencies`（生成依赖项） → `Build Customizations...`（生成自定义...）**。
3. 在弹出的窗口里，找到并勾选 **`masm(.targets, .props)`**，点击 `OK` 确认。

> 这一步的本质是在 `.vcxproj` 工程 XML 文件里注入了 Microsoft Macro Assembler 的 `.props` 和 `.targets` 导入节点，从此 MSBuild 知道遇到 MASM 项时该调用 `ml64.exe`。

### 步骤 3：添加 C 驱动文件与 `.asm` 汇编源文件（并核对 Item Type！）

1. 右键 `Source Files` → `Add` → `New Item...` → 选择 `C++ File (.cpp)`，但把底部文件名手动改为 **`main.c`**（使用 `.c` 后缀可直接按 C 语言编译，无需处理 C++ Name Mangling；若你坚持用 `main.cpp`，下文记得加 `extern "C"`）。
2. 再次右键 `Source Files` → `Add` → `New Item...` → 依然随便选 `C++ File (.cpp)`（Visual Studio 模板里没有内置 `.asm` 图标，这是正常现象），但把底部文件名手动改为 **`win64_demo.asm`** 后点击 `Add`。
3. **必做核验（防止 `.asm` 被无视的终极保险）**：
   - 在 Solution Explorer 中右键点击刚刚创建的 **`win64_demo.asm`** → **`Properties`（属性）**；
   - 确认对话框顶部 `Configuration` 为 `Debug`（或 `All Configurations`），`Platform` 为 **`x64`**；
   - 查看 `Configuration Properties → General` 下的两项设置：
     - **`Excluded From Build`**：必须为 **`No`**；
     - **`Item Type`**：必须为 **`Microsoft Macro Assembler`**（若显示为 `Does not participate in build` 或 `C/C++ compiler`，请手动下拉切换为 `Microsoft Macro Assembler` 并点 `Apply`！）。

### 步骤 4：检查汇编器输出调试信息（方便 `F11` 单步步入 `.asm` 源码）

在 `win64_demo.asm` 的属性页里，点击 `Item Type` 生效后，左侧会新出现 **`Microsoft Macro Assembler`** 专属配置菜单：
- 进入 `Microsoft Macro Assembler → General`：在 Debug 模式下，默认已开启 **`Generate Debug Information = Yes (/Zi)`**（确保它为 `Yes`，这样你在 Visual Studio 调试器里不仅能在反汇编窗口看机器码，还能直接把断点打在 `.asm` 的具体行上，黄色执行箭头会逐行跟着你的汇编代码走！）。

### 步骤 5：打开逆向工程师三件套调试窗口

按 `F9` 在 `main.c` 调用汇编函数那一行下断点，按 **`F5`** 启动调试停在断点处，随后通过顶部菜单依次打开：
- **`Debug → Windows → Disassembly`**（反汇编窗口，快捷键 `Ctrl+Alt+D`）
- **`Debug → Windows → Registers`**（寄存器窗口，快捷键 `Alt+5`，右键勾选 `Flags` 即可同时看到 `ZF/SF/CF/OF` 等标志位！）
- **`Debug → Windows → Memory → Memory 1`**（内存窗口，在地址栏输入 `rsp` 即可实时盯住栈顶与 32 字节 Shadow Space！）

---

## 三、解剖你的第一个 64 位 MASM (`ml64`) 汇编程序

现在我们在刚配好的 Visual Studio 工程里写两个非常实用、且直接呼应前 60 课核心知识点的 64 位 MASM 函数：
1. **`get_magic_val()`**：零参数叶子函数，亲手演示 **64 位立即数加载（`REX.W + B8+rd io`）** 与 **32 位寄存器写入自动零扩展清零高 32 位** 的经典硬件规则！
2. **`compute_win64(a, b, c, d)`**：4 参数 Windows x64 叶子函数，精确演示如何从 **`RCX`、`RDX`、`R8`、`R9`** 取满 4 个参数，只借用易失寄存器 `R10` 与 `RAX` 完成 `(a + b) - (c ^ d)`，既不破坏任何非易失寄存器、又能亲眼观察 `ADD` / `XOR` / `SUB` 对标志位 `ZF/SF/CF/OF/PF` 的影响！

### 1. C 主程序 (`main.c`，Visual Studio 原生写法)

```c
#include <stdio.h>
#include <stdint.h>

// 声明外部 MASM 汇编函数：
// 在 Windows x64 下，C 函数默认采用 Microsoft x64 调用约定，且符号无前导下划线。
// （注：若文件命名为 main.cpp，请将 extern 改为 extern "C"！）
extern uint64_t get_magic_val(void);
extern int64_t  compute_win64(int64_t a, int64_t b, int64_t c, int64_t d);

int main(void) {
    uint64_t magic = get_magic_val();
    int64_t  ans   = compute_win64(100, 50, 0x0F, 0x05);

    printf("get_magic_val()               = 0x%016llx\n", magic);
    printf("compute_win64(100,50,0xF,0x5) = %lld (0x%llx)\n", ans, ans);
    return 0;
}
```

### 2. 64 位 MASM 汇编源码 (`win64_demo.asm`，逐行中文解析)

```asm
; =============================================================================
; 文件名：win64_demo.asm  (Visual Studio x64 / MASM ml64.exe)
; 遵循标准 Intel 语法：指令 目标操作数(DEST), 源操作数(SRC)
; 遵循 Windows x64 ABI：参数依次为 RCX, RDX, R8, R9；返回值在 RAX
; =============================================================================

.code                           ; 伪指令：开启代码节 (.text)，不生成任何机器码

; -----------------------------------------------------------------------------
; 函数 1：uint64_t get_magic_val(void)
; 演示：64 位立即数加载 vs 32 位写入隐式清零高 32 位
; -----------------------------------------------------------------------------
get_magic_val PROC              ; 伪指令：声明函数入口（ml64 下默认公开导出 PUBLIC）
    ; MASM 十六进制采用 h 后缀；由于首位是数字 1，无需前导 0
    ; 若常量为 0xCAFE1234，在 MASM 中必须写成 0CAFE1234h（字母开头前加 0）！
    mov rax, 1122334455667788h  ; 10 字节指令 (48 b8 ...)：把完整的 64 位塞进 RAX
    mov eax, 1337h              ; 5 字节指令 (b8 37 13 00 00)：写 32 位 EAX，
                                ; 硬件自动将 RAX 高 32 位清零！RAX -> 0x0000000000001337
    ret                         ; 1 字节指令 (c3)：弹出 [RSP] 到 RIP，返回调用者
get_magic_val ENDP              ; 伪指令：结束 get_magic_val 过程定义

; -----------------------------------------------------------------------------
; 函数 2：int64_t compute_win64(int64_t a, int64_t b, int64_t c, int64_t d)
; 寄存器映射：RCX = a, RDX = b, R8 = c, R9 = d
; 临时寄存器：仅使用易失寄存器 R10 与 RAX（绝不触碰 RBX/RBP/RDI/RSI/R12-R15！）
; -----------------------------------------------------------------------------
compute_win64 PROC
    mov rax, rcx                ; rax = a (= 100 = 0x64)
    add rax, rdx                ; rax = a + b (= 150 = 0x96)，更新 ZF/SF/CF/OF/PF/AF
    mov r10, r8                 ; r10 = c (= 0x0F = 15)，借用易失寄存器 r10，无需 push/pop
    xor r10, r9                 ; r10 = c ^ d (= 0x0F ^ 0x05 = 0x0A = 10)；CF=0, OF=0
    sub rax, r10                ; rax = (a + b) - (c ^ d) (= 150 - 10 = 140 = 0x8C)
    ret                         ; 返回值 140 (0x8C) 已就位于 RAX，弹出返回地址返回
compute_win64 ENDP

END                             ; 伪指令：MASM 文件结束标记（绝对不能遗漏！）
```

### 3. 一图透视：`F11` 刚踏入 `compute_win64` 瞬间的栈帧与寄存器全景

当 Visual Studio 调试器执行完 `main` 里的 `call compute_win64`，黄色箭头刚停在 `mov rax, rcx` 这一行时，CPU 寄存器与当前栈内存的精确状态如下图所示：

```text
  ===================== [ compute_win64 入口瞬间状态 ] =====================

  1. 关键寄存器状态（Windows x64 ABI 传参现场）：
  +-------+----------------------+------------------------------------------+
  | 寄存器 | 入口值 (Hex / Dec)    | 角色与权限                                |
  +-------+----------------------+------------------------------------------+
  | RCX   | 0x00000000_00000064  | 第 1 参数 a = 100     (易失 Volatile)     |
  | RDX   | 0x00000000_00000032  | 第 2 参数 b = 50      (易失 Volatile)     |
  | R8    | 0x00000000_0000000F  | 第 3 参数 c = 15      (易失 Volatile)     |
  | R9    | 0x00000000_00000005  | 第 4 参数 d = 5       (易失 Volatile)     |
  | R10   | (调用者遗留任意值)     | 临时工作寄存器        (易失 Volatile)     |
  | RAX   | (调用者遗留任意值)     | 返回值寄存器 (即将写入 0x8C = 140)         |
  | RSP   | 0x000000.._....D278  | 末位为 8 (RSP % 16 == 8，符合 ABI 规范!)   |
  +-------+----------------------+------------------------------------------+

  2. 栈内存视图（高地址 -> 低地址向下生长）：
  高地址 (High)
  +------------------------------------------------------------------------+
  | [RSP+0x28]  main 的局部变量区 (magic, ans 等，归调用者所有)             |
  +========================================================================+
  | [RSP+0x20]  Shadow Space 槽 4 (供 callee 按需备份 R9  的 8 字节)        |
  | [RSP+0x18]  Shadow Space 槽 3 (供 callee 按需备份 R8  的 8 字节)        |  32 字节
  | [RSP+0x10]  Shadow Space 槽 2 (供 callee 按需备份 RDX 的 8 字节)        |  (0x20)
  | [RSP+0x08]  Shadow Space 槽 1 (供 callee 按需备份 RCX 的 8 字节)        |  影子空间
  +========================================================================+
  | [RSP+0x00]  返回地址 Return Address (指向 main 中 call 的下一条指令)     | <--- 当前 RSP
  +------------------------------------------------------------------------+
  低地址 (Low)

  3. 逐条指令执行后的寄存器演变：
     mov rax, rcx   -->  RAX = 0x00000000_00000064 (100)
     add rax, rdx   -->  RAX = 0x00000000_00000096 (150)  [CF=0 OF=0 SF=0 ZF=0 PF=1]
     mov r10, r8    -->  R10 = 0x00000000_0000000F (15)
     xor r10, r9    -->  R10 = 0x00000000_0000000A (10)   [CF=0 OF=0 SF=0 ZF=0 PF=1]
     sub rax, r10   -->  RAX = 0x00000000_0000008C (140)  [CF=0 OF=0 SF=0 ZF=0 PF=0]
     ret            -->  RIP = [RSP], RSP += 8 (恢复 16 字节对齐回到 main！)
```

请注意一个在 Part 1（本课）与 Part 2（第 63 课）之间衔接的关键伏笔：
- 本课的两个函数 `get_magic_val` 和 `compute_win64` 都是**叶子函数（Leaf Function）**——它们自己内部**没有**再去 `CALL` 别的函数，也没有使用任何非易失寄存器，所以既不需要建立 `RBP` 栈帧，也不需要额外 `sub rsp, 28h`！
- 到了下一课（第 63–64 课：Visual Studio Part 2 & Part 3），如果我们的手写汇编想要反过来去调用 C 语言的 `printf` 或其他函数，它就不再是叶子函数——那时我们就必须亲手负责 16 字节栈对齐与 32 字节 Shadow Space 预留！

---

## 四、逆向必知的 Visual Studio Debug 彩蛋（ILT 跳板）与 Linux 无缝实测复现

### 1. 为什么在 Visual Studio 里按 `F11` 步入汇编，会先落到一条神秘的 `jmp` 上？

当你在 Visual Studio 默认的 **Debug** 配置下，光标停在 `main.c` 的 `compute_win64(100, 50, 0x0F, 0x05);` 这一行，按下 **`F11`（Step Into，单步步入）** 并盯着反汇编窗口时，很多同学会大吃一惊——怎么没有直接跳到 `mov rax, rcx`，而是先停在了一条看似多余的跳转指令上？

```asm
; 在 main 中：
call  compute_win64 (07FF7xxxx10F5h)      ; 跳往 ILT 增量链接跳转表！

; 按一次 F11 后，实际先落在 @ILT 跳板表项（5 字节相对跳转 E9 rel32）：
00007FF7xxxx10F5  e9 76 08 00 00    jmp   compute_win64 (07FF7xxxx1970h)

; 再按一次 F11，才真正踏入你手写的 win64_demo.asm：
00007FF7xxxx1970  48 89 c8          mov   rax, rcx
```

这就是 MSVC 链接器在 Debug 模式下默认启用的 **ILT（Incremental Linking Table，增量链接跳转表，链接选项 `/INCREMENTAL`）**！
- **设计目的**：当你修改了某个函数代码重新编译时，链接器只需把新函数挪到空白处、然后改写 ILT 里那 5 字节 `E9 rel32` 的跳转目标，而不必把整个工程里上千处调用点全部重新打重定位补丁，大幅加快大项目的增量编译速度。
- **如果想去掉这层跳板**：右键项目 → `Properties` → `Linker → General` → 将 **`Enable Incremental Linking`** 改为 **`No (/INCREMENTAL:NO)`**，之后 `call compute_win64` 就会一步直达 `mov rax, rcx`！

> [!TIP]
> **逆向视角衔接（ILT 跳板是识别 MSVC Debug 编译样本的绝佳指纹！）**
> 当你在 IDA Pro / Ghidra / WinDbg 中分析一个来路不明的 Windows `.exe` 时，如果发现 `.text` 节的最前面排着成百上千条连续的 5 字节 `jmp sub_xxxxxx`（全都是 `E9 xx xx xx xx`），而且业务代码里所有 `call` 都先跳向这片区域——你立刻就能断定：**这是一个未经 Release 优化、开启了 `/INCREMENTAL` 的 MSVC Debug 构建样本！**（顺便一提：这通常意味着程序里很可能还留着大量运行期调试检查与未优化栈帧——例如 x64 Debug 常见的 `_RTC_CheckStackVars` 与 `__CheckForDebuggerJustMyCode`，而 32 位 x86 Debug 中还会见到 `_RTC_CheckEsp`——分析难度会大幅下降！）

### 2. 手头没有 Windows / Visual Studio？在 Linux 上用 GCC `__attribute__((ms_abi))` 原汁原味实测 Windows x64 ABI！

如果你正在用 Linux 虚拟机或 Ubuntu/macOS 终端自学本教材，是否只能干看 Windows x64 的 `RCX/RDX/R8/R9` 和 Shadow Space 而无法动手跑？**完全不是！**

GCC 和 Clang 内置了一个宝藏属性——**`__attribute__((ms_abi))`**。只要给外部函数声明加上它，Linux GCC 就会严格按照 **Windows x64 ABI** 生成调用代码（自动分配 `sub rsp, 0x20` 32 字节 Shadow Space，把 4 个参数分别装入 `RCX/RDX/R8/R9`，并在返回后 `add rsp, 0x20` 清理！），从而直接调用和 Visual Studio MASM 指令逐字节等价的手写汇编！

下面是我们在本地 Linux x86-64（GCC 13.3 + GNU Binutils 2.42 + GDB 15）上完整实测通过的源码与输出：

#### （1）Linux 复现源码：`main62.c` 与 `win64_demo.s`

```c
/* main62.c：利用 GCC __attribute__((ms_abi)) 在 Linux 上直接调用 Windows x64 ABI 汇编！ */
#include <stdio.h>
#include <stdint.h>

extern uint64_t __attribute__((ms_abi)) get_magic_val(void);
extern int64_t  __attribute__((ms_abi)) compute_win64(
    int64_t a, int64_t b, int64_t c, int64_t d
);

int main(void) {
    uint64_t magic = get_magic_val();
    int64_t  ans   = compute_win64(100, 50, 0x0F, 0x05);
    printf("get_magic_val()               = 0x%016lx\n", magic);
    printf("compute_win64(100,50,0xF,0x5) = %ld (0x%lx)\n", ans, ans);
    return 0;
}
```

```asm
# win64_demo.s：与 Visual Studio win64_demo.asm 的 CPU 指令逐条 100% 等价！
.intel_syntax noprefix
.text

.globl get_magic_val
.type get_magic_val, @function
get_magic_val:
    mov rax, 0x1122334455667788   # 10 字节指令 (REX.W + B8+rd io)，填满 64 位 RAX
    mov eax, 0x1337               # 5 字节指令，将低 32 位置为 0x1337 并自动清零高 32 位！
    ret

.globl compute_win64
.type compute_win64, @function
# Windows x64 ABI 参数寄存器：RCX=a, RDX=b, R8=c, R9=d，返回值 RAX
compute_win64:
    mov rax, rcx                  # rax = a
    add rax, rdx                  # rax = a + b
    mov r10, r8                   # r10 = c (使用易失寄存器 r10，不破坏任何非易失寄存器)
    xor r10, r9                   # r10 = c ^ d
    sub rax, r10                  # rax = (a + b) - (c ^ d)
    ret

.section .note.GNU-stack,"",@progbits
```

#### （2）编译运行与反汇编实测（重点盯住 `sub rsp, 0x20` 与双 ABI 同框！）

```bash
gcc -O0 -g -c main62.c -o main62.o
gcc -g -c win64_demo.s -o win64_demo.o
gcc -g main62.o win64_demo.o -o lab62
./lab62
objdump -d -M intel main62.o
objdump -d -M intel win64_demo.o
```

实测运行输出：
```text
get_magic_val()               = 0x0000000000001337
compute_win64(100,50,0xF,0x5) = 140 (0x8c)
```

请极其仔细地欣赏下面 **`main62.o` 的实测反汇编**——你在同一个 `main` 函数里，同时看到了 **Windows x64 ABI** 与 **Linux System V AMD64 ABI** 的教科书级现场对比！

```text
0000000000000000 <main>:
   0:   f3 0f 1e fa             endbr64
   4:   55                      push   rbp
   5:   48 89 e5                mov    rbp,rsp
   8:   48 83 ec 10             sub    rsp,0x10          # 为 main 局部变量 magic/ans 开 16 字节（保持 16 字节对齐）

   # ===== [Windows x64 ABI 调用点 1：get_magic_val()] =====
   c:   48 83 ec 20             sub    rsp,0x20          # 即使 0 个参数，Windows x64 也必须分配 32 字节 Shadow Space！
  10:   e8 00 00 00 00          call   15 <main+0x15>    # call get_magic_val (目标文件中偏移暂为 0，待链接器重定位)
  15:   48 83 c4 20             add    rsp,0x20          # 调用者回收 32 字节 Shadow Space
  19:   48 89 45 f0             mov    QWORD PTR [rbp-0x10],rax

   # ===== [Windows x64 ABI 调用点 2：compute_win64(100, 50, 0x0F, 0x05)] =====
  1d:   48 83 ec 20             sub    rsp,0x20          # 再次预留 32 字节 Shadow Space！
  21:   41 b9 05 00 00 00       mov    r9d,0x5           # 第 4 参数 d = 5   -> R9  (32 位写自动零扩展高 32 位)
  27:   41 b8 0f 00 00 00       mov    r8d,0xf           # 第 3 参数 c = 15  -> R8
  2d:   ba 32 00 00 00          mov    edx,0x32          # 第 2 参数 b = 50  -> RDX
  32:   b9 64 00 00 00          mov    ecx,0x64          # 第 1 参数 a = 100 -> RCX
  37:   e8 00 00 00 00          call   3c <main+0x3c>    # call compute_win64
  3c:   48 83 c4 20             add    rsp,0x20          # 回收 32 字节 Shadow Space
  40:   48 89 45 f8             mov    QWORD PTR [rbp-0x8],rax

   # ===== [切换回 Linux System V AMD64 ABI 调用 printf] =====
  44:   48 8b 45 f0             mov    rax,QWORD PTR [rbp-0x10]
  48:   48 89 c6                mov    rsi,rax           # Linux 第 2 参数 -> RSI（无需 Shadow Space！）
  4b:   48 8d 05 00 00 00 00    lea    rax,[rip+0x0]     # 格式化字符串地址
  52:   48 89 c7                mov    rdi,rax           # Linux 第 1 参数 -> RDI
  55:   b8 00 00 00 00          mov    eax,0x0           # 变参函数 printf 约定：AL = 传入的 XMM 寄存器个数 (0)
  5a:   e8 00 00 00 00          call   5f <main+0x5f>    # call printf
```

再看 **`win64_demo.o` 的实测机器码**（与 Visual Studio `ml64.exe` 生成的指令字节 100% 相同！）：
```text
0000000000000000 <get_magic_val>:
   0:   48 b8 88 77 66 55 44    movabs rax,0x1122334455667788  # 10 字节！小端序 88 77 66 55 44 33 22 11
   7:   33 22 11
   a:   b8 37 13 00 00          mov    eax,0x1337              # 仅 5 字节，自动清零 RAX 高 32 位
   f:   c3                      ret

0000000000000010 <compute_win64>:
  10:   48 89 c8                mov    rax,rcx                 # 48=REX.W
  13:   48 01 d0                add    rax,rdx
  16:   4d 89 c2                mov    r10,r8                  # 4d=REX.WRB (同时使用 R8 和 R10 两枚扩展寄存器!)
  19:   4d 31 ca                xor    r10,r9
  1c:   4c 29 d0                sub    rax,r10                 # 4c=REX.WR  (R10 在 ModR/M 的 Reg 字段)
  1f:   c3                      ret
```

#### （3）GDB 单步实测快照（逐条印证高 32 位清零与 `EFLAGS` 变化）

```text
Breakpoint 1, get_magic_val () at win64_demo.s:9
=> 0x5555555551be <get_magic_val>:    movabs rax,0x1122334455667788
   0x5555555551c8 <get_magic_val+10>: mov    eax,0x1337
   0x5555555551cd <get_magic_val+15>: ret
[get_magic_val after mov rax, imm64]  RAX=0x1122334455667788
[get_magic_val after mov eax, 0x1337] RAX=0x0000000000001337   # 亲眼见证高 32 位 0x11223344 被硬件清零！

Breakpoint 2, compute_win64 () at win64_demo.s:23
[compute_win64 entry] RSP=0x7fffffffd278 [RSP]=0x555555555175 RCX=100 RDX=50 R8=0xf R9=0x5
[after add rax, rdx]  RAX=150 (0x96)
eflags         0x206               [ PF IF ]      # 0x96 = 0b10010110 (4 个 1 -> PF=1)
[after xor r10, r9]   R10=10 (0xa)
eflags         0x206               [ PF IF ]      # 0x0a = 0b00001010 (2 个 1 -> PF=1; XOR 恒清零 CF/OF)
[after sub rax, r10]  RAX=140 (0x8c)
eflags         0x212               [ AF IF ]      # 0x8c = 0b10001100 (3 个 1 -> PF=0; 低 4 位 6-A 借位 -> AF=1)
```

*(提示：若你把上述 `win64_demo.s` 去掉 `__attribute__((ms_abi))`，改为纯 Linux System V AMD64，则仅需把 `compute_win64` 内的 4 个参数寄存器从 `RCX, RDX, R8, R9` 依次替换为 `RDI, RSI, RDX, RCX` 即可！)*

---

## 五、Visual Studio MASM 常见报错速查表与避坑指南

新手第一次在 Visual Studio 里折腾 `.asm` 文件，90% 的时间不是卡在汇编算法本身，而是卡在 IDE 配置和 MASM 词法报错上。遇到红字报错时，直接查下面这张排障诊断表即可秒杀：

| Visual Studio / `ml64` 典型报错 | 真实根因 | 一步到位的修复方案 |
| :--- | :--- | :--- |
| **`error C4235: nonstandard extension used: '__asm' keyword not supported on this architecture`** | 在 `x64` 目标平台的 `.c`/`.cpp` 文件里写了 32 位时代的 `__asm { ... }` 内联汇编 | 删除 `__asm`，改用独立 `.asm` 文件（`ml64.exe`）或 `#include <intrin.h>` 编译器内建函数 |
| **`error A2008: syntax error : rax`** 或 **`error A2008: syntax error : .model`** | 常见两个原因：① 顶部解决方案平台错选了 **`x86`**（调了 32 位 `ml.exe`，不认识 `RAX`）；② 误把 32 位教程里的 `.386` / `.model flat` 抄进了 64 位 `.asm` 文件 | ① 顶部工具栏切换为 **`x64`**；② 删除所有 `.386`/`.model` 旧式 32 位伪指令，只保留 `.code`、`PROC`/`ENDP` 与 `END` |
| **`error A2006: undefined symbol : CAFEh`** | MASM 词法分析器要求**数字字面量必须以十进制数字 `0–9` 开头**！以 `A–F` 开头的 `CAFEh` 会被当成变量名/标号 | 在所有以 `A–F` 开头的十六进制常量前补一个 **`0`**，写作 **`0CAFEh`**、**`0FFh`**、**`0DEADBEEFh`**！ |
| **`error A2088: END directive required at end of file`** | `.asm` 文件末尾漏写了 `END` 伪指令（或者不小心把 `END` 注释掉了） | 在 `.asm` 文件最后一行补上单独的 `END` |
| **`error LNK2019: unresolved external symbol compute_win64 referenced in function main`** | 常见三个原因：① 没启用 `Build Customizations -> masm`；② `.asm` 文件的 `Item Type` 没设为 `Microsoft Macro Assembler`；③ `.asm` 里函数名拼错或写了 `PROC PRIVATE` | 逐项核对第 2 节步骤 2 与步骤 3；若是 `.cpp` 文件报错带问号乱码（如 `?compute_win64@@...`），在声明前加 **`extern "C"`** |
| **F11 调试直接跨过汇编函数，无法进入 `.asm` 源码** | `.asm` 属性里关闭了调试信息，或处于 `Release` 模式函数被优化/无行号 | 确认项目处于 **`Debug \| x64`**，且 `.asm` 属性 `Microsoft Macro Assembler -> General -> Generate Debug Information` 为 **`Yes (/Zi)`** |

> [!WARNING]
> **切记两个最隐蔽的 Visual Studio MASM 语法与配置陷阱！**
> 1. **“改了文件名却没改 Item Type”陷阱**：如果你先创建了 `foo.asm`、**之后**才去勾选 `Build Customizations -> masm`，Visual Studio **不会**自动把之前已加入项目的 `foo.asm` 的 `Item Type` 改成 `Microsoft Macro Assembler`——它会一直停在 `Does not participate in build`（不参与生成）！你必须手动右键该 `.asm` 文件进属性改一次 `Item Type`，或者勾选 `masm` 后再添加 `.asm` 文件！
> 2. **“默认十六进制后缀与 C 写法混用”陷阱**：MASM 默认不支持 C 语言的 `0x1337` 写法，写 `mov eax, 0x1337` 会直接语法报错！必须写成 `1337h`（字母开头必写 `0ABCDh`）。顺带一提：千万不要随便在文件顶部加 `OPTION DOTNAME` 或把默认基数 `.RADIX 16` 乱改，否则连十进制 `10` 都会被当成 `0x10 (16)`，埋下灾难级 Bug！

---

> [!TIP]
> **逆向视角衔接（从 Visual Studio Part 1 到 Part 2/3 与 Binary Bomb 的知识桥梁）**
> 本课（Part 1）我们完成了 Visual Studio + `ml64` 基础设施搭建，并顺利写出和调试了第一个纯叶子 64 位汇编函数。在接下来的 **第 63 课（Visual Studio Part 2）** 与 **第 64 课（Visual Studio Part 3）** 中，课程将进一步升级：在手写汇编里操作局部变量、管理多参数与栈帧，甚至从手写汇编里反过来 `CALL` C 库函数（必须亲手分配 32 字节 Shadow Space 并严守 16 字节栈对齐！）。吃透这三节课后，你将拥有完全掌控底层机器码的自信，正式迎战第 65–69 课的终极 BOSS——**CMU Binary Bomb Lab（拆弹实验）**！

---

## 课后动手小练习

### 练习 1：Visual Studio 构建排障医生——秒杀 4 条真实报错日志

你在帮队友排查一个新建立的 Visual Studio x64 混合汇编项目，输出窗口先后冒出了以下 4 条独立报错。请逐一指出**根本原因**和**最直接的修复方法**：

1. `main.c(12): error C4235: nonstandard extension used: '__asm' keyword not supported on this architecture`
2. `helper.asm(7): error A2006: undefined symbol : DEADBEEFh`
3. `helper.asm(18): error A2088: END directive required at end of file`
4. `main.obj : error LNK2019: unresolved external symbol "unsigned __int64 __cdecl get_magic_val(void)" (?get_magic_val@@YA_KXZ) referenced in function main`

<details><summary>点击查看参考答案与解析</summary>

1. **`error C4235`（不支持 `__asm`）**：
   - **根因**：MSVC 编译器在 **64 位 x64 架构**下彻底移除了内联汇编 `__asm` 关键字（仅 32 位 x86 可用）。
   - **修复**：把汇编代码移出 `main.c`，放到独立的 `.asm` 文件中由 `ml64.exe` 汇编（或对单条特权/硬件指令改用 `<intrin.h>` 中的编译器内建函数）。
2. **`error A2006: undefined symbol : DEADBEEFh`**：
   - **根因**：MASM 词法规则规定数字常量必须以 `0–9` 开头；`DEADBEEFh` 以字母 `D` 开头，被 `ml64.exe` 当成了未定义的标号/变量名。
   - **修复**：在最前面补一个 `0`，改成 **`0DEADBEEFh`**！
3. **`error A2088: END directive required at end of file`**：
   - **根因**：MASM 汇编源文件末尾缺少必备的 `END` 伪指令。
   - **修复**：在 `helper.asm` 文件的最后一行添上 `END`。
4. **`error LNK2019` 且符号名带 `?get_magic_val@@YA_KXZ`**：
   - **根因**：调用文件是 C++ 文件（`.cpp`），触发了 C++ **Name Mangling（名称修饰）**；链接器去找修饰后的名字 `?get_magic_val@@YA_KXZ`，而 `.asm` 导出的却是未修饰的 `get_magic_val`。
   - **修复**：在 `.cpp` 文件里把函数声明改为 **`extern "C" uint64_t get_magic_val(void);`**（或者将调用文件改为 `.c` 按纯 C 编译）。

</details>

---

### 练习 2：独立编写 Windows x64 MASM 函数 `mix_four`

请为一个 C 函数声明编写完整可编译的 **Visual Studio 64 位 MASM (`ml64.exe`)** 源文件 `mix_four.asm`，并给出配套的 C 声明：

```c
// 目标功能：计算 (a ^ b) + (c << 2) - d 并返回 64 位无符号结果
uint64_t mix_four(uint64_t a, uint64_t b, uint64_t c, uint64_t d);
```

要求：
1. 严格遵守 Windows x64 ABI，**绝对不得破坏任何非易失寄存器**；
2. 写出逐行中文注释；
3. 若调用参数为 `mix_four(0x10, 0x05, 3, 2)`，请手算执行完最后一条算术指令后的 `RAX` 值以及 `ZF`、`SF`、`CF`、`OF` 四个标志位状态！

<details><summary>点击查看参考答案与解析</summary>

1. **C 侧声明**（若在 `.cpp` 中请加 `extern "C"`）：
   ```c
   #include <stdint.h>
   extern uint64_t mix_four(uint64_t a, uint64_t b, uint64_t c, uint64_t d);
   ```
2. **完整 Windows x64 MASM 源码 (`mix_four.asm`)**：
   ```asm
   .code

   ; uint64_t mix_four(uint64_t a, uint64_t b, uint64_t c, uint64_t d)
   ; Windows x64 ABI：RCX = a, RDX = b, R8 = c, R9 = d；返回值在 RAX
   ; 仅使用易失寄存器 RAX, R8（原地移位，因为 R8 也是易失寄存器！），零非易失寄存器开销
   mix_four PROC
       mov rax, rcx        ; rax = a
       xor rax, rdx        ; rax = a ^ b (CF=0, OF=0)
       shl r8,  2          ; r8  = c << 2 (c * 4；R8 是易失寄存器，可直接安全修改)
       add rax, r8         ; rax = (a ^ b) + (c << 2)
       sub rax, r9         ; rax = (a ^ b) + (c << 2) - d（决定最终标志位）
       ret                 ; 返回结果 RAX
   mix_four ENDP

   END
   ```
   *(优化彩蛋：`shl r8, 2` + `add rax, r8` 也可以合写成一条 `lea rax, [rax + r8*4]`，更短且完全不改 `R8`！)*
3. **带入实参 `mix_four(0x10, 0x05, 3, 2)` 手算推演**：
   - `a ^ b = 0x10 ^ 0x05 = 0x15`（十进制 `21`）
   - `c << 2 = 3 << 2 = 12`（`0x0C`）
   - `(a ^ b) + (c << 2) = 21 + 12 = 33`（`0x21`）
   - 最后执行 `sub rax, r9`（`33 - 2 = 31 = 0x1F`）：
     - **`RAX = 0x00000000_0000001F`**（十进制 `31`）
     - **`ZF = 0`**（结果 `31` 非零）
     - **`SF = 0`**（第 63 位符号位为 0，非负）
     - **`CF = 0`**（无符号 `33 >= 2`，减法未产生借位）
     - **`OF = 0`**（有符号 `33 - 2 = 31` 未溢出）

</details>

---

### 练习 3：调试器栈指针与 ILT 跳板深度思考题

假设你在 Visual Studio **Debug | x64**（默认开启增量链接 `/INCREMENTAL`）中单步调试，执行到 `main` 中的 `call compute_win64` **之前一瞬间**，寄存器窗口显示：
- `RSP = 0x000000A5_1234F800`（完美的 16 字节对齐）

随后 `call compute_win64` 先跳转到了 ILT 表项里的 `jmp compute_win64 (E9 rel32)`，接着由 `jmp` 跳到了 `compute_win64` 的第 1 条指令 `mov rax, rcx`。请问：
1. 停在 ILT 的 `jmp` 指令处时，`RSP` 是多少？
2. 再单步一步停在 `compute_win64` 第一条指令 `mov rax, rcx` 处时，`RSP` 是多少？**`jmp` 会像 `call` 一样再压一次返回地址吗？**
3. `[RSP]` 里面保存的返回地址指向哪里（ILT 还是 `main`）？

<details><summary>点击查看参考答案与解析</summary>

1. **停在 ILT 的 `jmp` 指令处时**：
   - `RSP = 0x000000A5_1234F7F8`（`0x...F800 - 8`）。
   - 因为 `main` 里的 `call` 指令做两件事：① 把 `main` 中 `call` 的下一条指令地址压入栈（`RSP -= 8`）；② 把 `RIP` 设为目标地址（ILT 跳板地址）。
2. **到达 `compute_win64` 第 1 条指令 `mov rax, rcx` 处时**：
   - **`RSP` 依然是 `0x000000A5_1234F7F8`（纹丝不动！）**。
   - **关键原理**：无条件跳转 **`JMP` 只修改 `RIP`，绝对不会操作栈，也不会压入任何返回地址！** 这正是跳板（Thunk / Trampoline）技术之所以对被调函数完全透明的根本原因——无论是 ILT 增量链接表、DLL 延迟加载桩，还是逆向里自己写的 Inline Hook 跳板，都是利用“最后用 `JMP` 交接控制权，不污染原栈帧与返回地址”这一精妙特性！
3. **`[RSP]` 保存的返回地址指向哪里**：
   - 指向 **`main` 函数中紧跟在 `call compute_win64` 之后的那一条指令**（例如清理 Shadow Space 的 `add rsp, 20h`）。因此当 `compute_win64` 最后执行 `ret` 时，CPU 直接把控制权一步弹回 `main`，根本不会再绕回 ILT！

</details>

<!-- NEXT_STEP_NAV_START -->
---

> ⬅️ 上一课：[从“读汇编”迈向“写汇编”——手写 x86-64 汇编导论与工具链全景](./61-writing-assembly-intro-architecture-1001-x86-64-assembly.md) ｜ 📖 [本课目录](./README.md) ｜ ➡️ 下一课：[在 Visual Studio 中手写 x86-64 汇编（中）](./63-writing-assembly-in-visual-studio-part-2-architecture-1001.md)
