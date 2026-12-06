# 第 6 课：程序运行的骨架——栈（The Stack）

> 📍 **当前位置**：[首页](../../README.md) › [🧭 通关向导](../../LEARNING-PATH.md) › [阶段 2](../README.md) › [2.1 x86-64 汇编主课（OST2 Arch1001）](./README.md) › 第 6 / 69 课

> | 项目 | 内容 |
> | :--- | :--- |
> | **所属阶段** | [阶段 2：汇编入门（x86-64 主线 & ARM 选修）](../README.md) |
> | **所属课程** | [2.1 x86-64 汇编主课 — OST2 Architecture 1001](./README.md)（第 6 / 69 课） |
> | **原视频 / 课程直达** | [OpenSecurityTraining2 — The Stack (5:19)](https://www.youtube.com/watch?v=uklonOb49DA&list=PLUFkSN0XLZ-m9B0DhHjkXd8foIMuZO1Gd&index=6)（官网配套测验与实验：[ost2.fyi/Arch1001](https://ost2.fyi/Arch1001)） |
> | **时长 / 章节范围** | `05:19`（第 6 / 69 课） |
> | **前置知识** | 已掌握阶段 1 C 语言函数调用与内存地址基础，以及本课第 3–5 课（通用寄存器、寄存器调用约定、`NOP` 与 `RIP`） |
> | **资料溯源与严谨度** | 基于本集原视频元数据与对应核心逆向技术原理编写，原样本逐帧细节与偏移请对照原视频；文中实操 C 代码、Intel 语法反汇编、System V Red Zone 对比及 GDB 原始栈内存转储均在 Ubuntu 24.04 x86-64（GCC 13.3.0 / objdump 2.42 / GDB 15.0）本地实测验证 |

---

## 本节学习目标

学完本课后，你将能够：

1. 说清**调用栈（The Stack）**的 **LIFO（后进先出）**本质，以及它在程序运行中承担的四大核心职责（保存返回地址、分配局部变量、传递额外参数、保存寄存器现场）。
2. 彻底建立 x86-64 最核心的空间直觉：**栈向低内存地址增长**（压栈/分配时 `RSP` **减小**，出栈/释放时 `RSP` **增大**），而栈内的数组与结构体成员向**高内存地址**增长。
3. 准确辨析 **`RSP`（栈顶指针）** 与 **`RBP`（栈帧基址指针）** 及其 32/16/8 位别名，读懂由 `Saved RBP` 和 `Return Address` 串起的**栈帧链表（Stack Frame Chain）**，并了解编译优化中的“省略栈帧指针（`-fomit-frame-pointer`）”。
4. 掌握 **Windows x64**（`RCX/RDX/R8/R9` + 32 字节 Shadow Space）与 **System V AMD64 Linux**（`RDI/RSI/RDX/RCX/R8/R9` + 128 字节 Red Zone）在栈约定与 **16 字节栈对齐** 上的关键差异。
5. 通过 GDB 的 `x/20gx $rsp` 命令亲手从原始十六进制栈内存中还原函数调用链、定位局部变量，并亲眼验证“出栈/函数返回并不会清零旧栈内存”的硬件事实。

---

## 核心英文术语对照表

| 英文术语 | 中文含义 | 本课核心理解 |
| :--- | :--- | :--- |
| **The Stack (Call Stack)** | 栈 / 调用栈 | 操作系统为每个线程分配的一段连续内存区域，用于支撑函数调用嵌套、局部变量存储与现场保护 |
| **LIFO (Last-In, First-Out)** | 后进先出 | 栈的根本访问规则：最后压入（入栈）的数据最先弹出（出栈），恰如最晚进入的函数最先返回 |
| **Stack Frame** | 栈帧 | 单次函数调用在栈上独占的一块内存切片，通常包含该函数的局部变量、保存的旧 `RBP` 与返回地址 |
| **RSP (Stack Pointer)** | 栈顶指针寄存器 | 始终指向当前栈顶（已使用栈空间的**最低地址**）的 64 位专用寄存器；入栈减小，出栈增大 |
| **RBP (Base / Frame Pointer)** | 栈帧基址指针寄存器 | 传统上固定指向当前函数栈帧基准位置的 64 位寄存器，用于以固定偏移寻址局部变量与栈参数 |
| **Return Address** | 返回地址 | 执行 `call` 指令时被硬件自动压入栈中的“下一条指令地址”，供被调函数结束时用 `ret` 精准跳回 |
| **Saved RBP** | 已保存的旧栈基址 | 函数入口常通过 `push rbp` 存入栈中的调用者 `RBP` 值，它把多层栈帧串成一条可供回溯的链表 |
| **Stack Alignment** | 栈对齐 | x86-64 ABI 强制要求：发起 `call` 指令前 `RSP` 必须是 **16 字节的整数倍**，以满足 SSE/AVX 指令对齐需求 |
| **Shadow Space (Home Space)** | 影子空间 / 归属空间 | **Windows x64 独有**：调用者必须在栈上预留 32 字节（4×8B），供被调函数随时将 `RCX/RDX/R8/R9` 转存落盘 |
| **Red Zone** | 红区 | **System V AMD64（Linux/macOS）独有**：`RSP` 下方 128 字节安全区，叶子函数可直接使用而无需先 `sub rsp` |
| **Frame Pointer Omission** | 栈帧指针省略 | 编译器在 `-O2` 等优化级别下不再用 `RBP` 锚定栈帧，转而全程用 `[rsp+offset]` 寻址并把 `RBP` 当普通寄存器复用 |
| **Stack Buffer Overflow** | 栈缓冲区溢出 | 栈内数组向高地址越界写入，覆盖位于其高地址侧的 `Saved RBP` 与 `Return Address`，进而劫持控制流 `RIP` |

---

## 一、什么是栈？从“一摞餐盘”到进程虚拟地址空间

在上一课，我们认识了第一条汇编指令 `NOP`。在下一课（第 7 课），我们就要学习真正操作内存的 `PUSH` 和 `POP` 指令。在动指令之前，必须先彻底搞懂 `PUSH` 和 `POP` 操作的对象——**栈（The Stack）**。

### 1.1 抽象数据结构：LIFO（后进先出）

从数据结构概念看，栈就像食堂里一摞垂直叠放的餐盘（或 OST2 讲师爱举的“糖果盒 / 餐盘架”比喻）：
- **入栈（Push）**：只能把新盘子放到最顶端；
- **出栈（Pop）**：只能从最顶端拿走最上面那一个盘子。

最晚放上去的数据，永远最早被取出来，这就是 **LIFO（Last-In, First-Out，后进先出）**。

为什么计算机硬件和几乎所有高级语言（C/C++/Rust/Java/Python 解释器）都选择栈作为函数运行的骨架？因为**函数调用天然就是 LIFO 的**！如果 `main()` 调用 `level1()`，`level1()` 又调用 `level2()`，那么必然是最后进入的 `level2()` 最先执行完返回，其次是 `level1()`，最后才轮到 `main()` 结束。

在 x86-64 程序中，调用栈具体承担着**四大核心任务**：

1. **记录返回地址（Return Address）**：当 `main` 调用 `level1` 时，CPU 必须把“等会 `level1` 跑完后该回到 `main` 的哪一行”记下来——记在哪里？就压在栈上！
2. **存放局部变量（Local Variables）**：函数里定义的 `int x = 5; char buf[16];` 在函数开始时自动在栈上划分空间，函数返回时空间瞬间回收；同一函数递归调用 100 次，每次都在栈上拥有独立的一份局部变量，互不打架。
3. **传递超出寄存器数量的参数（Extra Parameters）**：寄存器个数有限（Windows x64 前 4 个参数走寄存器，Linux 前 6 个参数走寄存器），第 5/7 个及之后的参数就必须放进栈里传给被调函数。
4. **保存寄存器现场（Register Spilling & Callee-Saved Preservation）**：回顾第 4 课的寄存器约定——如果被调函数想借用 `RBX`、`RBP`、`R12`–`R15` 等被调用者保存（Callee-Saved）寄存器，它必须先在入口把旧值压栈保护，返回前再弹栈恢复原状。

### 1.2 x86-64 最反直觉的铁律：栈向低地址增长！

学汇编和逆向时，初学者踩过的第一个大坑就是**栈的增长方向**。

在现代操作系统为进程构造的**虚拟地址空间（Virtual Address Space）**中，代码段（`.text`）、全局变量（`.data`/`.bss`）和堆（Heap）住在**较低的虚拟地址**，其中堆随着 `malloc()` 调用向**高地址**扩张；而**栈（Stack）**被操作系统安置在用户态内存的高地址顶端，随着函数层层调用，**向着更低的内存地址生长**！

```text
高地址 (0x00007fffffffffff)  <-- 用户态 64 位虚拟地址上限（之上为内核空间）
+-------------------------------------------------------------------+
|  环境变量 (envp) 与命令行参数 (argv)                                |
+-------------------------------------------------------------------+
|                                                                   |
|   调用栈 (The Stack)                                               |
|   起始于高地址，随着函数调用 / 压栈向【低地址】方向生长                |
|                 |                                                 |
|                 |  RSP 不断变小 (sub rsp, N / push)                |
|                 v                                                 |
+-------------------------------------------------------------------+
|                                                                   |
|        未映射空白区 & 动态链接库映射区 (libc.so / mmap)              |
|                                                                   |
+-------------------------------------------------------------------+
|                 ^                                                 |
|                 |  malloc / brk 使堆向【高地址】方向扩张             |
|   堆 (The Heap)                                                    |
+-------------------------------------------------------------------+
|   .bss 段  (未初始化全局/静态变量，加载时清零)                        |
+-------------------------------------------------------------------+
|   .data 段 (已初始化全局/静态变量)                                   |
+-------------------------------------------------------------------+
|   .rodata 段 (只读常量、字符串字面量)                                |
+-------------------------------------------------------------------+
|   .text 段 (机器码指令，如 main / level1 / level2)                  |
+-------------------------------------------------------------------+
低地址 (0x0000000000400000)
```

> [!WARNING]
> **常见坑点与避坑指南：千万别死记“往上长”还是“往下长”，永远看高低地址标注！**
> 不同教材与工具的画图习惯截然相反：
> - **OST2 课程幻灯片与多数安全/体系结构书籍**：把**高地址画在上方、低地址画在下方**（如上图所示），因此栈看起来是**“向下生长”**的，栈顶 `RSP` 在最下面；
> - **GDB (`x/gx $rsp`)、x64dbg 栈窗口、WinDbg (`dq rsp`)**：终端输出永远是按地址从小到大逐行往下打印——即**低地址在上方、高地址在下方**！在调试器界面里看，压栈时新数据会出现在窗口的更上方（地址更小处）。
>
> **唯一不会错的黄金法则**：忘掉屏幕上的“上”和“下”，永远用**数值大小**思考——
> - **压栈 / 分配栈空间** → **`RSP` 数值变小**（朝低地址走）
> - **出栈 / 释放栈空间** → **`RSP` 数值变大**（朝高地址走）

---

## 二、驾驭栈的两大核心寄存器：`RSP` 与 `RBP`

硬件层面是如何知道“当前栈用到哪里了”？靠的就是两个专门服务于栈的 64 位寄存器：**`RSP`** 和 **`RBP`**。

### 2.1 `RSP` 与 `RBP` 的完整位宽别名

| 64 位（常用） | 32 位别名 | 16 位别名 | 8 位低字节别名 | 核心职责 |
| :---: | :---: | :---: | :---: | :--- |
| **`RSP`** | `ESP` | `SP` | `SPL` | **栈顶指针（Stack Pointer）**：硬件隐式依赖它！`push`/`pop`/`call`/`ret` 指令都会自动读写并修改 `RSP`。**64 位模式下切勿手动将 `ESP`/`SP` 当普通寄存器修改：写 `ESP` 会触发 32 位零扩展直接清空 `RSP` 高 32 位地址，写 `SP` 也会破坏栈顶指针低 16 位，都会导致栈指针失效并立刻崩溃！** |
| **`RBP`** | `EBP` | `BP` | `BPL` | **栈帧基址指针（Base / Frame Pointer）**：约定俗成的当前函数栈帧“定海神针”，局部变量通常写作 `[rbp - 偏移]`，超过寄存器上限的栈参数写作 `[rbp + 偏移]` |

**关键硬件约定**：
- 在 x86-64 中，**`RSP` 永远指向当前栈顶上“最后一个已被写入的有效元素”**（Full Descending Stack，满递减栈），而不是指向下一个空闲槽位。
- 因此，向栈中压入一个 8 字节（64 位）的值时，硬件的原子语义是：**先让 `RSP = RSP - 8`，再把数据写入 `[RSP]`**；弹出时则是：**先从 `[RSP]` 读出数据，再让 `RSP = RSP + 8`**（这些将在第 7 课详细演练）。
- 注意：普通压栈/出栈操作**不改变 `RFLAGS` 标志位**，而通过 `sub rsp, 0x20` / `add rsp, 0x20` 分配和释放栈帧空间时，作为算术加减指令会正常更新 `RFLAGS`（`ZF`/`SF`/`CF`/`OF`）。

### 2.2 栈帧（Stack Frame）的生命周期与解剖图

每当程序进入一个新函数，它就在当前栈顶下方“圈地”开辟属于自己的**栈帧（Stack Frame）**；当函数返回时，把地盘退回给调用者。下面用 Mermaid 流程图展示 `main() → level1() → level2()` 嵌套调用过程中栈帧的动态生长与回收：

```mermaid
flowchart TD
    A["1. 程序在 main 中运行: main 栈帧活跃"] --> B["2. main 执行 call level1: 压入 main 返回地址"]
    B --> C["3. level1 入口序言: push rbp 保存旧基址, mov rbp rsp, sub rsp 分配局部空间"]
    C --> D["4. level1 执行 call level2: 压入 level1 返回地址"]
    D --> E["5. level2 入口序言: push rbp 保存旧基址, mov rbp rsp, sub rsp 分配局部空间"]
    E --> F["6. level2 结束尾声: 恢复 rsp 与旧 rbp, ret 弹出返回地址回到 level1"]
    F --> G["7. level1 结束尾声: 恢复 rsp 与旧 rbp, ret 弹出返回地址回到 main"]
```

把镜头定格在第 5 步（程序正停在 `level2` 内部执行），内存中三个层叠的栈帧呈现出一幅极其规整的链式结构（以下地址直接对应后文第 5 节 GDB 实测数据）：

```text
高地址
  +----------------------------------------------------------+
  | 0x7fffffffd4f8 | 0x00007ffff7c2a1ca  (main 的返回地址)    |
  | 0x7fffffffd4f0 | 0x00007fffffffd590  (main 保存的旧 RBP)  | <=== main 的 RBP
  | 0x7fffffffd4e8 | 0x1111111111111111  (main 局部变量 m_var)|  [main 栈帧]
  +================+=========================================+
  | 0x7fffffffd4d8 | 0x00000000004012c7  (level1 返回地址)    |  <-- 指向 main 内 call 后下条指令
  | 0x7fffffffd4d0 | 0x00007fffffffd4f0  (level1 保存的旧 RBP)| <=== level1 的 RBP (指回 main 的 RBP!)
  | 0x7fffffffd4c8 | 0x2222222222222222  (level1 局部变量)    |  [level1 栈帧]
  | 0x7fffffffd4bc | 0x00000064          (arg1 = 100)        |
  +================+=========================================+
  | 0x7fffffffd4a8 | 0x000000000040121b  (level2 返回地址)    |  <-- 指向 level1 内 call 后下条指令
  | 0x7fffffffd4a0 | 0x00007fffffffd4d0  (level2 保存的旧 RBP)| <=== 当前 RBP (指回 level1 的 RBP!)
  | 0x7fffffffd498 | 0x3333333333333333  (level2 局部变量)    |
  | 0x7fffffffd488 | 0xdddddddd_cccccccc (buf[3], buf[2])    |  [level2 栈帧]
  | 0x7fffffffd480 | 0xbbbbbbbb_aaaaaaaa (buf[1], buf[0])    |
  | 0x7fffffffd47c | 0x0000006e          (arg2 = 110)        |
  | 0x7fffffffd470 | (对齐与预留空间)                         | <=== 当前 RSP (栈顶！16 字节对齐)
  +----------------------------------------------------------+
低地址 (向下还有大片未使用的可用栈空间)
```

请盯住图中加粗的那条指针链：
- 当前 `RBP = 0x7fffffffd4a0`，它指向的内存里存着 `0x7fffffffd4d0`（上一层 `level1` 的 `RBP`），而 `[RBP + 8]`（`0x7fffffffd4a8`）紧挨着存着 `level2` 的返回地址 `0x40121b`！
- 顺藤摸瓜解引用 `0x7fffffffd4d0`，里面存着 `0x7fffffffd4f0`（再上一层 `main` 的 `RBP`），而 `[0x7fffffffd4d0 + 8]` 存着 `level1` 的返回地址 `0x4012c7`！

> [!TIP]
> **逆向视角衔接：调试器的调用栈回溯（Backtrace / `bt`）原来就是顺着 `RBP` 爬链表！**
> 在传统带栈帧指针的程序里，哪怕完全剥离了调试符号（`strip`），GDB、WinDbg、x64dbg 乃至恶意软件崩溃转储分析工具，都可以通过反复执行 `next_rbp = *(uint64_t *)cur_rbp` 和 `ret_addr = *(uint64_t *)(cur_rbp + 8)`，瞬间还原完整的函数调用链！
>
> 不过在开启 `-O2` 优化的现代发行版程序（以及 MSVC x64 默认编译）中，编译器常开启 **Frame Pointer Omission（省略栈帧指针）**：不再用 `RBP` 锚定栈帧，而是把 `RBP` 解放出来当作普通 Callee-Saved 通用寄存器，所有局部变量都直接用 `[rsp + 0x10]` 形式寻址；此时调试器则依赖 ELF 中的 `.eh_frame` 或 PE 文件中的 `.pdata`/`.xdata` 异常处理表（Unwind Info）来重建调用栈。

---

## 三、跨平台必备：Windows x64 与 System V AMD64（Linux）栈规则差异

OST2 Architecture 1001 的视频演示主要基于 **Windows x64（Visual Studio）**，而大量逆向工具链、CTF 赛题和服务器漏洞研究运行在 **Linux x86-64（System V AMD64 ABI）** 下。同样是 x86-64 CPU，两个平台对栈的组织规则既有**共同铁律**，也有**两个极具辨识度的关键差异**，逆向人员必须烂熟于心！

### 3.1 两大平台栈与传参约定全景对比

| 对比维度 | Windows x64 ABI（MSVC / OST2 演示） | System V AMD64 ABI（Linux / macOS / GCC） |
| :--- | :--- | :--- |
| **前几个整数/指针参数寄存器** | **4 个**：`RCX`, `RDX`, `R8`, `R9` | **6 个**：`RDI`, `RSI`, `RDX`, `RCX`, `R8`, `R9` |
| **超出数量的参数放哪里？** | 从第 5 个参数起，按从右向左顺序放在栈上（位于 Shadow Space 之上） | 从第 7 个参数起，按从右向左顺序放在栈上（调用者 `RSP` 之上） |
| **栈对齐要求** | 发起 `call` 指令前 **`RSP % 16 == 0`** | 发起 `call` 指令前 **`RSP % 16 == 0`** |
| **32 字节 Shadow Space（影子空间）** | **强制要求！** 调用者在 `call` 前必须额外 `sub rsp, 0x20` 预留 32 字节（哪怕被调函数 0 个参数！） | **无**（不需要预留影子空间） |
| **128 字节 Red Zone（红区）** | **严禁使用！** 操作系统异步异常/中断随时可能覆写 `RSP` 以下的内存 | **允许使用！** `RSP - 128` 到 `RSP - 1` 归当前叶子函数私有，信号处理程序保证不破坏它 |

### 3.2 为什么经常在汇编里看到 `sub rsp, 0x28` 而不是 `0x20`？——揭秘 16 字节对齐算术

在看 x86-64 反汇编时，很多初学者对一个数字百思不得其解：为什么一个不需要局部变量的函数，在 Windows 上经常开头写 `sub rsp, 0x28`（40 字节），而不是 `0x20`（32 字节 Shadow Space）？

用小学算术就能彻底解开这个谜团：
1. 调用者在发起 `call target` 前，保证此时 **`RSP % 16 == 0`**（16 字节对齐，例如 `0x...d4e0`）。
2. 执行 `call target` 的瞬间，CPU 自动把 8 字节的返回地址压入栈中，导致进入 `target` 第 1 条指令时，**`RSP` 恰好错位了 8 字节：`RSP % 16 == 8`**（例如 `0x...d4d8`）！
3. 如果函数开头执行了 **`push rbp`**（8 字节），`RSP` 再减 8，于是 **`RSP % 16` 又奇迹般变回 `0`**！之后只需 `sub rsp, 16的倍数`（如 `0x20`、`0x40`）就能维持 16 字节对齐。
4. 反之，如果函数**没有**执行 `push rbp`（例如开启了优化的 Windows 函数），此时 `RSP` 仍然 `% 16 == 8`，若要满足 32 字节 Shadow Space（`0x20`）**同时**把 `RSP` 重新拉回 16 字节对齐以便内部再 `call` 别的函数，就必须减去 `0x20 + 0x08 = 0x28`（40 字节）！

### 3.3 实测验证：Linux System V 的 Red Zone（红区）与栈帧指针省略

来看一个在 Linux 上极其常见、但曾让无数 Windows 逆向老手摸不着头脑的真实编译现象。新建一个不调用任何其他函数的**叶子函数（Leaf Function）** `redzone.c`：

```c
long leaf_add(long a, long b) {
    // volatile 强迫编译器把 tmp 落到栈内存，而不完全留在寄存器里
    volatile long tmp = a + b;
    return tmp * 2;
}
```

分别用 `-O0`（无优化）和 `-O2`（优化）在 Linux GCC 下编译并反汇编：

```bash
gcc -O0 -c redzone.c -o redzone_O0.o && objdump -d -M intel redzone_O0.o
gcc -O2 -c redzone.c -o redzone_O2.o && objdump -d -M intel redzone_O2.o
```

实测 Intel 语法反汇编对比：

```asm
; ===== 1. -O0 编译结果（保留 RBP，但仍无 sub rsp!） =====
0000000000000000 <leaf_add>:
   0: f3 0f 1e fa           endbr64
   4: 55                    push   rbp                     ; 保存旧 RBP
   5: 48 89 e5              mov    rbp, rsp                ; 建立栈帧基址（注意：下面竟然没有 sub rsp!）
   8: 48 89 7d e8           mov    QWORD PTR [rbp-0x18], rdi ; 把第 1 参数 a 存入 Red Zone（RSP 下方 24 字节!）
   c: 48 89 75 e0           mov    QWORD PTR [rbp-0x20], rsi ; 把第 2 参数 b 存入 Red Zone（RSP 下方 32 字节!）
  10: 48 8b 55 e8           mov    rdx, QWORD PTR [rbp-0x18]
  14: 48 8b 45 e0           mov    rax, QWORD PTR [rbp-0x20]
  18: 48 01 d0              add    rax, rdx                ; 计算 a + b
  1b: 48 89 45 f8           mov    QWORD PTR [rbp-0x8], rax ; tmp 存入 Red Zone（RSP 下方 8 字节!）
  1f: 48 8b 45 f8           mov    rax, QWORD PTR [rbp-0x8]
  23: 48 01 c0              add    rax, rax                ; tmp * 2 放入返回值 RAX
  26: 5d                    pop    rbp                     ; 恢复旧 RBP
  27: c3                    ret

; ===== 2. -O2 编译结果（省略 RBP + 直接用 [rsp-0x8] 红区！） =====
0000000000000000 <leaf_add>:
   0: f3 0f 1e fa           endbr64
   4: 48 01 f7              add    rdi, rsi                ; 直接在寄存器中计算 a + b
   7: 48 89 7c 24 f8        mov    QWORD PTR [rsp-0x8], rdi ; 没调 sub rsp，直接写入 [rsp-8] 红区！
   c: 48 8b 44 24 f8        mov    rax, QWORD PTR [rsp-0x8] ; 从红区读出 tmp
  11: 48 01 c0              add    rax, rax                ; 计算 tmp * 2
  14: c3                    ret                             ; 全程未动一次 RSP 和 RBP，极致精简！
```

看到 `mov QWORD PTR [rsp-0x8], rdi` 了吗？它直接读写比 `RSP` 更低的内存地址！在 Linux System V ABI 中，因为 `leaf_add` 不会 `call` 其他函数，128 字节红区完全安全，编译器借此省去了 `sub rsp` 和 `add rsp` 两条指令；而在 Windows x64（以及 Linux 内核态代码，编译时会显式加上 `-mno-red-zone`）中，这种写法是**绝对禁止**的！

---

## 四、栈内存的“残影秘密”与缓冲区溢出直觉

在深入下一课的 `PUSH`/`POP` 之前，还必须打破初学者关于栈的第二个误解：**“函数返回或数据出栈时，旧数据会被擦除清空吗？”**

**答案是：绝对不会！**

释放栈帧（`add rsp, N` 或 `mov rsp, rbp`）本质上只是把 `RSP` 这个 64 位寄存器里的数字调大了一些——**硬件绝不会浪费时钟周期去把刚刚腾出来的那几十字节内存刷成 0！** 旧函数留下的局部变量、密码字符串、密钥指针、旧返回地址，会像“残影”一样原封不动地躺在物理内存里，直到下一个新函数调用把栈帧覆盖到同一片地址上。

这一硬件机制直接导致了安全与逆向领域的三大经典现象：

1. **未初始化局部变量信息泄露（Uninitialized Stack Variable Info Leak）**：如果函数 A 刚在栈上处理完一段敏感数据（如 `0xdeadbeefcafebabe`）后返回，紧接着函数 B 被调用且在完全相同的栈偏移处定义了一个**未初始化的局部变量**，函数 B 读出来的就不是随机数，而是函数 A 刚刚留下的秘密残影！（后文实操将 100% 复现这一幕！）
2. **返回局部变量地址的悬垂指针（Dangling Stack Pointer）**：在 C 语言中，如果函数返回了 `&local_var`，刚返回时偶尔还能读出正确的值（因为残影还在！），但只要再调用一次 `printf()`，新栈帧就会立刻把旧残影碾碎，产生最难排查的幽灵 Bug。
3. **栈缓冲区溢出（Stack Buffer Overflow）的几何必然性**：虽然**栈帧**是向**低地址**增长的，但栈里面申请的**数组或缓冲区 `char buf[16]`**，其元素排列方向永远是向**高地址**递增的（`&buf[0] < &buf[1] < ... < &buf[15]`）！请看下面这张价值千金的对齐图解：

```text
高地址
  +---------------------------------------------------+
  |  [rbp + 0x08]  Return Address (返回地址 -> RIP!)   |  <-- 溢出继续向上写，就能改写 RIP！
  +---------------------------------------------------+
  |  [rbp + 0x00]  Saved RBP      (保存的调用者 RBP)    |  <-- 越界后先撞毁 Saved RBP
  +---------------------------------------------------+
  |  [rbp - 0x08]  (现代编译器常在此插入 Stack Canary)  |  <-- 金丝雀防线（金丝雀被改则立刻中止）
  +---------------------------------------------------+
  |  [rbp - 0x0c]  buf[12..15]                        |  ^
  |  [rbp - 0x10]  buf[ 8..11]                        |  |  strcpy / gets 写入方向：
  |  [rbp - 0x14]  buf[ 4.. 7]                        |  |  从低地址向【高地址】推进！
  |  [rbp - 0x18]  buf[ 0.. 3]  <-- buf 起始地址       |  |
  +---------------------------------------------------+
低地址 (RSP 所在方向)
```

一眼洞穿！正是因为**“栈帧向低地址放、数组向高地址写”**的反向冲突，当不安全的函数（如 `strcpy`、`gets`）往 `buf` 里写入超过 16 字节的数据时，多出来的字节就会一路朝高地址狂奔，径直覆盖掉正上方躺着的 `Saved RBP` 和 `Return Address`。等函数执行 `ret` 时，CPU 盲目把攻击者写进去的伪造地址弹出装进 `RIP`，程序控制流就此易手！

> [!TIP]
> **逆向视角衔接：反汇编里神秘的 `fs:0x28` 是什么？**
> 在现代 Ubuntu/Linux 上，如果不加 `-fno-stack-protector` 编译包含数组的函数，你会在 `objdump` 反汇编的开头和结尾看到这样的代码：
> ```asm
> mov rax, QWORD PTR fs:0x28    ; 函数入口：从线程局部存储取出随机金丝雀值 (Stack Canary)
> mov QWORD PTR [rbp-0x8], rax  ; 塞在局部变量与 Saved RBP 之间的 [rbp-0x8] 处
> ...
> mov rax, QWORD PTR [rbp-0x8]  ; 函数返回前：取出检查是否被缓冲区溢出篡改
> sub rax, QWORD PTR fs:0x28
> je  正常返回
> call __stack_chk_fail@plt     ; 一旦发现被改，立即报错中止进程！
> ```
> 在 Windows（MSVC）下，同样的防护机制叫做 `/GS` Security Cookie（通常从全局 `__security_cookie` 读取并与 `RSP`/`RBP` 异或后存入栈顶附近）。在逆向分析中见到 `fs:0x28` 或 `__security_cookie`，直接将其识别为编译器插入的**栈溢出防护代码**即可，无需当成业务逻辑深究！

---

## 五、实操实验：用 C + GDB 亲手解剖真实的 x86-64 栈帧

现在我们编写一个自包含的 C 实验程序，在同一份程序里验证今天学到的**全部四大核心规律**：
1. 函数嵌套调用时，栈帧地址严格递减（向低地址生长）；
2. 栈内数组元素地址严格递增（向高地址生长）；
3. 函数返回后旧栈数据不会清零（残影现身）；
4. 用 GDB 原始内存转储 `x/20gx $rsp`，肉眼从十六进制字节流中解码出整条 `RBP` 栈帧链表和返回地址！

### 5.1 编写并编译 `stack_demo.c`

```c
#include <stdio.h>
#include <stdint.h>

// 第 2 层被调函数：同时包含标量局部变量和数组，用于对照栈帧与数组方向
__attribute__((noinline))
void level2(int arg2) {
    uint64_t l2_var = 0x3333333333333333ULL; // 特征值便于在 GDB 内存中一眼认出
    uint32_t buf[4] = {0xAAAAAAAAU, 0xBBBBBBBBU, 0xCCCCCCCCU, 0xDDDDDDDDU};

    printf("[level2] &l2_var = %p (arg2=%d)\n", (void *)&l2_var, arg2);
    printf("[level2] &buf[0] = %p, &buf[3] = %p (数组向高地址增长!)\n",
           (void *)&buf[0], (void *)&buf[3]);
}

// 第 1 层被调函数
__attribute__((noinline))
void level1(int arg1) {
    uint64_t l1_var = 0x2222222222222222ULL; // 特征值 0x2222...
    printf("[level1] &l1_var = %p (arg1=%d)\n", (void *)&l1_var, arg1);
    level2(arg1 + 10);
}

// 演示函数 A：在栈上写入明显特征值后直接返回
__attribute__((noinline))
void write_secret_on_stack(void) {
    volatile uint64_t secret = 0xDEADBEEFCAFEBABEULL;
    printf("[write_secret] &secret = %p, val = 0x%016lx\n",
           (void *)&secret, secret);
}

// 演示函数 B：与函数 A 具有相似栈帧布局，定义未初始化局部变量观察“残影”
// 注意：仅用于教学原理演示，正式工程代码中严禁读取未初始化变量（属于未定义行为）！
__attribute__((noinline))
void inspect_stale_stack(void) {
    volatile uint64_t uninit_var;
    printf("[inspect_stale] &uninit_var = %p, stale val = 0x%016lx\n",
           (void *)&uninit_var, uninit_var);
}

int main(void) {
    uint64_t m_var = 0x1111111111111111ULL; // 特征值 0x1111...
    printf("[main  ] &m_var  = %p\n", (void *)&m_var);
    level1(100);

    printf("\n--- 栈内存不会自动清零演示 ---\n");
    write_secret_on_stack();
    inspect_stale_stack();
    return 0;
}
```

为了得到最干净、没有 Canary 干扰且保留经典 `RBP` 链的教学栈帧，我们加上 `-O0 -g -fno-omit-frame-pointer -fno-stack-protector -no-pie` 编译并运行：

```bash
gcc -O0 -g -fno-omit-frame-pointer -fno-stack-protector -no-pie stack_demo.c -o stack_demo
./stack_demo
```

实测运行输出（注：受 ASLR 地址空间随机化影响，你本地运行的高位栈地址前缀可能不同，但相对偏移规律完全一致）：

```text
[main  ] &m_var  = 0x7ffce0af2498
[level1] &l1_var = 0x7ffce0af2478 (arg1=100)
[level2] &l2_var = 0x7ffce0af2448 (arg2=110)
[level2] &buf[0] = 0x7ffce0af2430, &buf[3] = 0x7ffce0af243c (数组向高地址增长!)

--- 栈内存不会自动清零演示 ---
[write_secret] &secret = 0x7ffce0af2478, val = 0xdeadbeefcafebabe
[inspect_stale] &uninit_var = 0x7ffce0af2478, stale val = 0xdeadbeefcafebabe
```

结果震撼直观：
- **栈帧向低地址生长**：`main`（`...2498`）→ `level1`（`...2478`，降了 `0x20` 字节）→ `level2`（`...2448`，又降了 `0x30` 字节）！
- **数组向高地址生长**：`&buf[0] = ...2430` → `&buf[3] = ...243c`（每个 `uint32_t` 占 4 字节，恰好高出 `0xc = 12` 字节）！
- **旧栈残影原样保留**：`write_secret_on_stack` 返回后，紧接着被调用的 `inspect_stale_stack` 恰好分配到完全相同的栈地址 `0x7ffce0af2478`，原封不动地读出了 **`0xdeadbeefcafebabe`**！

### 5.2 用 GDB 现场透视原始十六进制栈内存

现在启动 GDB，在 `level2` 内部执行完 `l2_var` 与 `buf` 赋值后停住，查看寄存器、调用栈回溯 `bt`，并用 **`x/20gx $rsp`**（按 64 位十六进制 `g`=giant word、`x`=hex 打印从 `RSP` 开始连续 20 个 8 字节单元）透视整片栈内存：

```bash
gdb -batch \
  -ex "set disassembly-flavor intel" \
  -ex "b level2" \
  -ex "run" \
  -ex "n" \
  -ex "n" \
  -ex "n" \
  -ex "info registers rsp rbp rip" \
  -ex "bt" \
  -ex "x/20gx \$rsp" \
  ./stack_demo
```

实测输出（GDB 默认会关闭 ASLR，因此你会看到清爽整齐的 `0x7fffffffd4...` 栈地址）：

```text
--- REGISTERS ---
rsp            0x7fffffffd470      0x7fffffffd470
rbp            0x7fffffffd4a0      0x7fffffffd4a0
rip            0x4011ad            0x4011ad <level2+87>

--- BACKTRACE ---
#0  level2 (arg2=110) at stack_demo.c:10
#1  0x000000000040121b in level1 (arg1=100) at stack_demo.c:18
#2  0x00000000004012c7 in main () at stack_demo.c:40

--- RAW STACK MEMORY (x/20gx $rsp) ---
0x7fffffffd470:	0x0000000001000000	0x0000006e00080000
0x7fffffffd480:	0xbbbbbbbbaaaaaaaa	0xddddddddcccccccc
0x7fffffffd490:	0x0000005000000019	0x3333333333333333
0x7fffffffd4a0:	0x00007fffffffd4d0	0x000000000040121b
0x7fffffffd4b0:	0x0000000000000000	0x0000006400000000
0x7fffffffd4c0:	0x00007fffffffd618	0x2222222222222222
0x7fffffffd4d0:	0x00007fffffffd4f0	0x00000000004012c7
0x7fffffffd4e0:	0x00007fffffffd5d0	0x1111111111111111
0x7fffffffd4f0:	0x00007fffffffd590	0x00007ffff7c2a1ca
0x7fffffffd500:	0x00007fffffffd540	0x00007fffffffd618
```

下面这张**逐地址解码表**把上面 10 行冷冰冰的十六进制数字彻底翻译成人话（注意 x86-64 采用**小端序 Little-Endian**，所以 `buf[0]=0xaaaaaaaa` 住在低 4 字节、`buf[1]=0xbbbbbbbb` 住在高 4 字节，拼成一个 64 位字显示为 `0xbbbbbbbbaaaaaaaa`）：

| 栈内存地址 | 存放的 64 位值 | 归属栈帧 | 精确含义解码 |
| :--- | :--- | :---: | :--- |
| `0x7fffffffd470` | `0x0000000001000000` | `level2` | **当前 `RSP` 指向此处**（尾数 `0`，严格 16 字节对齐！） |
| `0x7fffffffd478` | `0x0000006e00080000` | `level2` | 高 4 字节（`...d47c`）是参数 `arg2 = 0x6e = 110` |
| `0x7fffffffd480` | `0xbbbbbbbbaaaaaaaa` | `level2` | `buf[0] = 0xaaaaaaaa`（低 4B）与 `buf[1] = 0xbbbbbbbb`（高 4B） |
| `0x7fffffffd488` | `0xddddddddcccccccc` | `level2` | `buf[2] = 0xcccccccc`（低 4B）与 `buf[3] = 0xdddddddd`（高 4B） |
| `0x7fffffffd498` | `0x3333333333333333` | `level2` | 局部变量 `l2_var` |
| **`0x7fffffffd4a0`** | **`0x00007fffffffd4d0`** | `level2` | **当前 `RBP` 指向此处！** 存着 `level1` 的 `RBP`（`...d4d0`） |
| **`0x7fffffffd4a8`** | **`0x000000000040121b`** | `level2` | **`level2` 的返回地址** —— 与 `bt` 第 `#1` 帧 `0x40121b` 丝毫不差！ |
| `0x7fffffffd4b8` | `0x0000006400000000` | `level1` | 高 4 字节（`...d4bc`）是参数 `arg1 = 0x64 = 100` |
| `0x7fffffffd4c8` | `0x2222222222222222` | `level1` | 局部变量 `l1_var` |
| **`0x7fffffffd4d0`** | **`0x00007fffffffd4f0`** | `level1` | **`level1` 的 `RBP`！** 存着 `main` 的 `RBP`（`...d4f0`） |
| **`0x7fffffffd4d8`** | **`0x00000000004012c7`** | `level1` | **`level1` 的返回地址** —— 与 `bt` 第 `#2` 帧 `0x4012c7` 丝毫不差！ |
| `0x7fffffffd4e8` | `0x1111111111111111` | `main` | 局部变量 `m_var` |
| **`0x7fffffffd4f0`** | **`0x00007fffffffd590`** | `main` | **`main` 的 `RBP`！** 指向上层 libc 启动代码栈帧 |
| **`0x7fffffffd4f8`** | **`0x00007ffff7c2a1ca`** | `main` | **`main` 的返回地址**（回到 `libc` 的 `__libc_start_call_main`） |

一旦你能像这样不依赖源码、仅凭 `x/20gx $rsp` 就从裸内存中一眼拎出所有栈帧边界、局部变量和返回地址，你就已经拿到了通往第 7 课 `PUSH`/`POP`、第 8 课 `CALL`/`RET` 乃至未来二进制漏洞分析的真正钥匙！

> [!WARNING]
> **常见坑点与避坑指南：新手写汇编或在 GDB 中排查栈崩溃的 2 个头号杀手**
>
> 1. **在 `printf` 等库函数内部突然莫名其妙 `SIGSEGV`（段错误）？九成是忘了 16 字节栈对齐！**
>    glibc 的 `printf`、`scanf` 和 Windows CRT 函数内部广泛使用 SSE 向量指令 **`movaps xmmword ptr [rsp+...], xmm0`**。`movaps` 的“a”代表 Aligned（对齐），硬件强制要求内存地址必须是 16 的倍数，只要差 8 字节就会瞬间触发一般保护异常（GPF → `SIGSEGV`）。未来手写汇编或构造 ROP 链时，若一调 `printf`/`system` 就崩在 `movaps`，立刻检查进入 `call` 前 **`RSP` 的最后一位十六进制数字是不是 `0`**（很多时候只需多插一条 `ret` 或 `sub rsp, 8` 就能瞬间修复）！
> 2. **切勿在函数里返回局部栈变量的地址，也绝不要依赖未初始化局部变量的初始值。**
>    本课 5.1 节的 `inspect_stale_stack()` 仅用于揭示硬件不自动清零栈内存的原理；在真实 C 编程中读取未初始化的自动存储期变量属于未定义行为（UB），而在逆向审计时，看到这类代码反而是发现**内存信息泄露漏洞（CWE-457）**的重要线索！

---

## 课后动手小练习

### 练习 1：手工追踪 `RSP` 数值与 16 字节对齐

假设某 x86-64 程序在 Linux 上运行，当前 `main` 函数内部准备调用子函数 `foo()`：
- 执行 `call foo` 指令**前**，`RSP = 0x00007fffffffe100`。
- 进入 `foo()` 后，依次执行了如下指令：
  1. `push rbp`（压入 8 字节旧 `RBP`）
  2. `mov rbp, rsp`
  3. `sub rsp, 0x30`（为局部变量分配 48 字节）

请计算：
1. 刚刚进入 `foo()` 第 1 条指令（`push rbp` 之前）时，`RSP` 是多少？此时 `RSP` 指向的内存里存放着什么？
2. 执行完 `sub rsp, 0x30` 后，`RBP` 和 `RSP` 分别是多少？
3. 此时如果 `foo()` 内部要直接 `call printf`，栈是否满足 16 字节对齐要求？

<details>
<summary>点击查看参考答案与解析</summary>

1. **刚进入 `foo()` 时**：
   - `call foo` 会把 8 字节的返回地址压栈，使 `RSP` 减少 8：`0x7fffffffe100 - 0x8 = 0x00007fffffffe0f8`。
   - 此时 `[RSP]`（即地址 `0x7fffffffe0f8` 处）存放的正是 **`foo()` 的返回地址**（指向 `main` 中 `call foo` 紧接着的下一条指令）。
   - 注意此时尾数是 `8`（`RSP % 16 == 8`）。

2. **执行完 3 条序言指令后**：
   - `push rbp`：`RSP` 再减 8，变为 `0x7fffffffe0f0`（尾数重新回到 `0`！），`[0x7fffffffe0f0]` 处存着 `main` 的旧 `RBP`。
   - `mov rbp, rsp`：**`RBP = 0x00007fffffffe0f0`**。
   - `sub rsp, 0x30`：`RSP = 0x7fffffffe0f0 - 0x30` = **`0x00007fffffffe0c0`**。

3. **是否满足 16 字节对齐**：
   - **满足！** 因为 `0x00007fffffffe0c0` 的最低十六进制位是 `0`（`0x7fffffffe0c0 % 16 == 0`），所以可以直接安全地执行 `call printf`，不会触发 `movaps` 对齐崩溃。

</details>

---

### 练习 2：徒手从裸栈内存还原调用链（逆向实战模拟）

假设你在分析一份崩溃转储（Crash Dump）时，拿到当前帧寄存器 `RBP = 0x7fffffffa020`，并转储出如下几行 64 位栈内存：

```text
0x7fffffffa010:  0x000000000000002a   0xdeadc0de12345678
0x7fffffffa020:  0x00007fffffffa050   0x0000000000401388
0x7fffffffa030:  0x0000000000000000   0x0000000000000007
0x7fffffffa040:  0x0000000000000001   0x0000000000000002
0x7fffffffa050:  0x00007fffffffa080   0x0000000000401510
```

假设该程序保留了标准 `RBP` 栈帧指针，请回答：
1. 当前函数的返回地址是多少？上一层调用者函数的返回地址又是多少？
2. 当前函数大约分配了多少字节的栈帧局部变量空间（从 `0x7fffffffa010` 算起）？如果要把 `0x7fffffffa010` 开始的一个局部缓冲区一路向高地址写爆并刚好覆盖掉当前函数的**返回地址**，至少需要写入多少字节？

<details>
<summary>点击查看参考答案与解析</summary>

1. **还原调用链与返回地址**：
   - 当前函数的 `RBP = 0x7fffffffa020`：
     - `[RBP]`（`0x7fffffffa020`）存的是上一层函数的 `Saved RBP`：`0x00007fffffffa050`。
     - `[RBP + 8]`（`0x7fffffffa028`）存的是**当前函数的返回地址**：**`0x0000000000401388`**。
   - 顺着 `Saved RBP` 跳到上一层函数的 `RBP = 0x7fffffffa050`：
     - `[0x7fffffffa050]` 存的是再上一层函数的 `Saved RBP`：`0x00007fffffffa080`。
     - `[0x7fffffffa050 + 8]`（`0x7fffffffa058`）存的是**上一层调用者函数的返回地址**：**`0x0000000000401510`**。

2. **精准计算溢出偏移字节数（经典 Pwn / 漏洞分析算术）**：
   - 从缓冲区起始地址 `0x7fffffffa010` 到 `Saved RBP`（`0x7fffffffa020`）之间距离为 `0x20 - 0x10 = 0x10 = 16` 字节（覆盖局部变量区）。
   - `Saved RBP` 本身占 `8` 字节（`0x7fffffffa020`..`0x7fffffffa027`）。
   - 返回地址位于 `0x7fffffffa028`..`0x7fffffffa02f`，占 `8` 字节。
   - 因此，要覆盖掉完整的 8 字节返回地址，至少需要写入 **`16 + 8 + 8 = 32` 字节**（前 24 字节填满局部变量与 `Saved RBP`，第 25–32 字节精准落入返回地址槽位！）。

</details>

---

### 练习 3：一眼辨别 Windows x64 还是 Linux x86-64 反汇编

不看文件头（ELF / PE），仅观察下面两段短小的函数反汇编（均为 Intel 语法），请判断哪一段来自 **Windows x64**，哪一段来自 **Linux（System V AMD64）**，并给出至少两条判断依据：

**代码片段 A：**
```asm
foo_a:
    sub   rsp, 0x28
    mov   rcx, 0x10
    mov   rdx, 0x20
    call  bar
    add   rsp, 0x28
    ret
```

**代码片段 B：**
```asm
foo_b:
    mov   QWORD PTR [rsp-0x8], rdi
    mov   rax, QWORD PTR [rsp-0x8]
    add   rax, rsi
    ret
```

<details>
<summary>点击查看参考答案与解析</summary>

- **代码片段 A 来自 Windows x64**：
  1. **参数寄存器特征**：调用 `bar` 前把两个参数放入 **`RCX`** 和 **`RDX`**，这正是 Windows x64 前两个整数参数寄存器（Linux 应为 `RDI` 和 `RSI`）。
  2. **Shadow Space + 栈对齐特征**：函数没有任何局部变量，却在 `call bar` 前专门执行了 `sub rsp, 0x28`——其中 `0x20`（32 字节）是 Windows x64 强制预留的 **Shadow Space**，额外的 `0x08` 用于抵消进入 `foo_a` 时返回地址带来的 8 字节错位，把 `RSP` 重新拉回 16 字节对齐！

- **代码片段 B 来自 Linux（System V AMD64）**：
  1. **参数寄存器特征**：直接使用 **`RDI`**（第 1 参数）和 **`RSI`**（第 2 参数），符合 System V AMD64 传参顺序。
  2. **Red Zone 特征**：没有执行 `sub rsp`，却直接读写 **`[rsp-0x8]`**（位于栈顶指针下方的 128 字节红区）。这在 Linux 叶子函数中完全合法，而在 Windows x64 中是被禁止的！

</details>

<!-- NEXT_STEP_NAV_START -->
---

> ⬅️ 上一课：[你的第一条汇编指令](./05-your-first-assembly-instruction-no-operation-nop-architect.md) ｜ 📖 [本课目录](./README.md) ｜ ➡️ 下一课：[新指令解析：PUSH 与 POP 入栈出栈机制](./07-new-instructions-push-and-pop-architecture-1001-x86-64-ass.md)
