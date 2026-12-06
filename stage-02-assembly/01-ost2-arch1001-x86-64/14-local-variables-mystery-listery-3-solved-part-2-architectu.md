# 局部变量悬疑清单 #3 揭秘（二）：混合类型自然对齐、栈空洞与多变量栈帧布局（Local Variables: Mystery Listery 3 Solved Part 2）

> 📍 **当前位置**：[首页](../../README.md) › [🧭 通关向导](../../LEARNING-PATH.md) › [阶段 2](../README.md) › [2.1 x86-64 汇编主课（OST2 Arch1001）](./README.md) › 第 14 / 69 课

> | 项目 | 内容 |
> | :--- | :--- |
> | **所属阶段** | [阶段 2：汇编入门（x86-64 主线 & ARM 选修）](../README.md) |
> | **所属课程** | [2.1 x86-64 汇编主课 — OST2 Architecture 1001](./README.md)（第 14 / 69 课） |
> | **原视频 / 课程直达** | [Local Variables: Mystery Listery 3 Solved Part 2 - Architecture 1001: x86-64 Assembly](https://www.youtube.com/watch?v=DFZESrn-Ftw&list=PLUFkSN0XLZ-m9B0DhHjkXd8foIMuZO1Gd&index=14)（[OST2 官网课程页](https://ost2.fyi/Arch1001)） |
> | **时长 / 章节范围** | 4:55（Local Variables 单元：Mystery Listery #3 揭秘 第 2 部分） |
> | **前置知识** | 第 13 课（16 字节栈对齐律、阶梯式分配、Intel/AT&T 语法、Red Zone 与寄存器零扩展） |
> | **资料溯源与严谨度标注** | 基于本集原视频元数据与对应核心逆向技术原理编写，原样本逐帧细节与偏移请对照原视频；文中本地实操实验均基于等价 C 源码在 x86-64 Linux（GCC 13.3 + objdump + GDB）环境下实测验证，可直接复现。 |

## 本节学习目标

完成本节学习与实操后，你应当能够做到以下 5 点：

1. **吃透自然对齐与栈内空洞机制**：解释为什么有效数据仅 15 字节的混合类型局部变量（`char` + `long long` + `short` + `int`）在栈上可能占满 32 字节（`sub rsp, 0x20`），而编译器触发**变量重排（Variable Reordering）**后又只需 16 字节（`sub rsp, 0x10`）。
2. **仅凭反汇编还原 C 局部变量的精确类型与符号性**：熟练识别 `BYTE/WORD/DWORD/QWORD PTR` 修饰符以及 `MOVZX`、`MOVSX`、`MOVSXD`、`MOVABS` 对 64/32/16/8 位寄存器和标志位（`ZF`/`SF`/`CF`/`OF`）的影响。
3. **画出非叶函数的双平台完整栈帧全景图**：清晰区分当函数内部既包含局部变量又调用子函数时，**Windows x64 ABI**（`RCX/RDX/R8/R9` + 底部 32 字节 Shadow Space）与 **Linux System V AMD64 ABI**（`RDI/RSI/RDX/RCX/R8/R9` + 无 Shadow Space）下局部变量偏移位置的根本差异。
4. **初步识别栈帧中的“隐形房客”**：了解栈保护金丝雀（Linux `fs:0x28` Stack Canary / Windows `__security_cookie`）及 Debug 模式填充区会在栈上额外占位，避免把安全机制误读为业务局部变量（完整攻防实操留待第 16 课展开）。
5. **动手通过 GDB 字节级内存转储验证栈布局**：能够在调试器中逐字节核对小端序数值、自然对齐空洞与栈偏移映射关系。

> [!NOTE]
> **Mystery Listery #3 四集分工与本课聚焦**
> - **Part 1（第 13 课）**：以单类型 `int` 切入，确立 16 字节栈对齐律、阶梯式增长与 Linux Red Zone 基础；
> - **Part 2（本课，第 14 课）**：聚焦**混合类型声明顺序引发的自然对齐空洞**、编译器对齐重排与 `PTR`/`MOVSX`/`MOVZX`/`MOVSXD` **逆向类型重构**，并建立非叶函数栈帧的宏观概念（对 Stack Canary 仅作简要引出）；
> - **Part 3（第 15 课）**：使用 `-fomit-frame-pointer` 与 `-mabi=ms` 实测 **FPO（`[rsp+offset]` 寻址）**、32/16/8 位宽位寄存器写入铁律及 **Windows Shadow Space 跨帧写参（`[rsp+0x40]`/`[rsp+0x48]`）**；
> - **Part 4（第 16 课）**：收官沉淀万能栈帧拆解公式，全面展开 **Stack Canary（`fs:0x28` / `__security_cookie`）**、局部数组安全重排、栈残留复用泄露与 `-O2` 优化消帧。

## 核心英文术语对照表

| 英文术语 | 中文含义 | 本课核心理解 |
| :--- | :--- | :--- |
| **Natural Alignment** | 自然对齐 | CPU 访存性能规则：宽度为 $k$ 字节（1/2/4/8）的变量，其起始内存地址最好是 $k$ 的整数倍 |
| **Slack Space / Padding** | 间隙空间 / 对齐填充 | 为满足自然对齐或 16 字节栈帧对齐而在相邻局部变量之间、栈底末尾留出的未用字节 |
| **Variable Reordering** | 变量重排 | 编译器按对齐粒度从大到小（8B → 4B → 2B → 1B）重新安放栈变量以减少对齐空洞的优化行为 |
| **`BYTE/WORD/DWORD/QWORD PTR`** | 内存操作数宽度修饰符 | Intel 语法中分别标识 1 字节、2 字节、4 字节、8 字节内存访问宽度的关键字 |
| **Sign Extension (`MOVSX` / `MOVSXD`)** | 符号扩展传送 | 将较窄的有符号整数（8/16/32 位）复制最高符号位填充到更宽寄存器（如 64 位 `RAX`/`RDX`）的指令 |
| **Zero Extension (`MOVZX`)** | 零扩展传送 | 将无符号窄整数（8/16 位）高位全部补 `0` 载入 32/64 位寄存器，避免残留脏高位的指令 |
| **`MOVABS`** | 64 位绝对立即数传送 | 将完整的 64 位立即数（如 `0x1122334455667788`）直接加载到 64 位通用寄存器的指令形态 |
| **Stack Slot** | 栈槽位 | 编译器在当前栈帧内为某个局部变量、溢出寄存器或安全 Cookie 划定的固定偏移区间 |
| **Stack Canary / Security Cookie** | 栈金丝雀 / 安全 Cookie | 紧贴保存的 `RBP`/返回地址之前插入的 8 字节随机校验值（Linux 读自 `fs:0x28`，Windows 为 `/GS`），用于检测栈溢出 |
| **Caller-Allocated Home Space** | 调用者预留归位区 | Windows x64 下调用者在栈顶最低 32 字节（`[rsp+0x00..0x1F]`）为被调用者保留的 Shadow Space，会把调用者自身的局部变量推向 `[rsp+0x20]` 及以上 |
| **Register Spilling** | 寄存器溢出（暂存） | 寄存器不够用或关闭优化（`-O0`）时，编译器将中间计算结果临时写回栈槽位的操作 |
| **Type Reconstruction** | 类型重构 | 逆向工程中通过内存访问宽度、扩展指令和算术指令反推原始 C 变量数据类型的核心技巧 |

---

## 一、从“单个 `int`”到“混合多变量”：编译器分配栈空间的完整决策流水线

在上一课（Part 1）中，我们通过 1 / 2 / 4 / 5 个 `int` 的控制变量实验，解开了“悬疑清单 #3”的第一层谜底：**x86-64 的 16 字节栈对齐律决定了栈帧只能按 16 字节阶梯跃升**。

但在真实逆向样本里，函数里极少只有整齐划一的 `int`！更常见的是 `char`、`short`、`int`、`long long` 和指针混杂在一起，而且函数内部往往还会调用其他子函数。此时如果你把源码里所有局部变量的 `sizeof(...)` 简单相加，往往还是对不上反汇编里的 `sub rsp, XXh`！

为什么？因为编译器在敲定 `sub rsp` 最终数字前，必须依次走完下面这条 **5 阶段栈帧分配决策流水线**：

```mermaid
flowchart LR
    S1["1. 收集局部需求: 变量/溢出槽/Canary"] --> S2["2. 确定摆放顺序: 按源码顺序 或 按对齐降序重排"]
    S2 --> S3["3. 插入自然对齐空洞: 保证2B/4B/8B地址整除"]
    S3 --> S4["4. 叠加调用区: Windows加32B Shadow Space"]
    S4 --> S5["5. 16字节整体取整: 计算最终 sub rsp 数值"]
```

我们用一张**阶梯速查表**把“无帧指针（如 Windows MSVC 默认）”与“有帧指针（如 Linux GCC `-O0` 默认）”在不同字节总需求下的 `sub rsp` 最终数值彻底固化下来：

| 局部变量 + 内部对齐空洞总需求（字节） | 有 `push rbp`（如 Linux GCC `-O0`，无 Shadow Space） | 无 `push rbp`（如 Windows MSVC 叶函数，无 Shadow Space） | 无 `push rbp` + 含子函数调用（Windows x64 非叶函数，含 `0x20` Shadow Space） |
| :---: | :---: | :---: | :---: |
| `1 ~ 8` 字节 | `sub rsp, 0x10`（16B） | `sub rsp, 0x08` 或 `0x18`（24B） | `sub rsp, 0x28`（40B）或 `0x38`（56B） |
| `9 ~ 16` 字节 | `sub rsp, 0x10`（16B） | `sub rsp, 0x18`（24B） | `sub rsp, 0x38`（56B） |
| `17 ~ 24` 字节 | `sub rsp, 0x20`（32B） | `sub rsp, 0x18`（24B） | `sub rsp, 0x38`（56B） |
| `25 ~ 32` 字节 | `sub rsp, 0x20`（32B） | `sub rsp, 0x28`（40B） | `sub rsp, 0x48`（72B） |
| `33 ~ 40` 字节 | `sub rsp, 0x30`（48B） | `sub rsp, 0x28`（40B） | `sub rsp, 0x48`（72B） |

> 规律一眼看穿：只要进入函数时栈上压入的是**奇数个 8 字节**（仅 8 字节返回地址，无 `push rbp`），`sub rsp` 必然以 **`8` 结尾**（`0x08 / 0x18 / 0x28 / 0x38 / 0x48`）；只要压入的是**偶数个 8 字节**（返回地址 + `push rbp` 共 16 字节），`sub rsp` 必然以 **`0` 结尾**（`0x10 / 0x20 / 0x30 / 0x40`）！每跨越一次 16 字节边界，分配量就一次性阶跃 **`+0x10`（16 字节）**。

---

## 二、核心真相二：自然对齐（Natural Alignment）、尺寸修饰符与符号扩展指令

### 2.1 为什么 1 + 8 + 2 + 4 = 15 字节，却撑出了 32 字节栈帧？

来看一个极易令逆向新手困惑的现象。假设 C 函数声明了以下 4 个混合类型局部变量：

```c
char c        = 0x41;                 // 1 字节
long long big = 0x1122334455667788LL; // 8 字节
short s       = 0x1234;               // 2 字节
int i         = 0xdeadbeef;           // 4 字节
```

把它们的大小加起来：$1 + 8 + 2 + 4 = \mathbf{15}$ **字节**，按理说完全塞得进 1 个 `sub rsp, 0x10`（16 字节）块！
但如果在关闭栈重排的 `-O0` 编译模式下，编译器严格按照源码顺序从 `RBP` 向下（低地址方向）依次摆放它们，就会触发 CPU 的 **自然对齐（Natural Alignment）** 规则：
- 1 字节 `char`：任意地址均可（偏移 `% 1 == 0`）→ 放 `[rbp-0x1]`；
- 8 字节 `long long`：起始地址必须被 **8 整除**（偏移 `% 8 == 0`）→ 因 `[rbp-0x1]` 已被 `char c` 占用，无法放入 `[rbp-0x8 .. rbp-0x1]`；紧贴其下方安放 8 字节的候选起始偏移为 `-0x1 - 8 = -0x9`（无法被 8 整除），因此必须向下对齐到 **`[rbp-0x10]`**（占用 `[rbp-0x10 .. rbp-0x9]`），在 `[rbp-0x8 .. rbp-0x2]` 留出 **7 字节空洞**！
- 2 字节 `short`：起始地址必须被 **2 整除** → 紧挨着放 **`[rbp-0x12]`**（占用 `[rbp-0x12 .. rbp-0x11]`）；
- 4 字节 `int`：起始地址必须被 **4 整除** → `-0x12 - 4 = -0x16` 不能被 4 整除，被迫再**空出 2 个字节空洞**（`[rbp-0x14 .. rbp-0x13]`），把 `i` 放到 **`[rbp-0x18]`**（占用 `[rbp-0x18 .. rbp-0x15]`）！

结果：最底端已经用到了 `[rbp-0x18]`（24 字节），再加上 16 字节栈帧整体对齐，编译器只能申请 **`sub rsp, 0x20`（32 字节）**——**整整浪费了 17 字节空洞**！

下面是两种排布方式在内存中的 **字节级 ASCII 对比图**（假设 `RBP = 0x7fffffffd0f0`）：

```text
【布局 A：按源码声明顺序摆放（-fno-stack-protector），需 sub rsp, 0x20（32 字节）】
高地址 (0x7fffffffd0f0 = RBP)
  偏移区间        内容（低地址 -> 高地址 逐字节展示）                         占用说明
  +-------------+----------------------------------------------------------+----------------------+
  | rbp - 0x08  | [00][00][00][00][00][00][00] | [41]                      | 7B空洞 + char c (1B) |
  | ..  - 0x01  |  <-------- 7B 填充空洞 ------->  c='A'                   |                      |
  +-------------+----------------------------------------------------------+----------------------+
  | rbp - 0x10  | [88][77][66][55][44][33][22][11]                         | long long big (8B)   |
  | ..  - 0x09  |  <----------- 小端序 0x1122334455667788 ------------->   | 8 字节自然对齐!       |
  +-------------+----------------------------------------------------------+----------------------+
  | rbp - 0x18  | [EF][BE][AD][DE] | [00][00] | [34][12]                   | int i (4B) + 2B空洞   |
  | ..  - 0x11  |  int i(小端序)    <2B空洞>   short s=0x1234              | + short s (2B)       |
  +-------------+----------------------------------------------------------+----------------------+
  | rbp - 0x20  | [00][00][00][00][00][00][00][00]                         | 8B 尾部 16B 对齐填充  |
  | ..  - 0x19  |  <----------- 未使用的栈尾对齐空间 ------------------>   | <-- 当前 RSP         |
  +-------------+----------------------------------------------------------+----------------------+
低地址 (0x7fffffffd0d0 = RSP)


【布局 B：编译器按对齐粒度降序重排（-fstack-protector-strong 触发），仅需 sub rsp, 0x10（16 字节！）】
高地址 (0x7fffffffd0f0 = RBP)
  偏移区间        内容（低地址 -> 高地址 逐字节展示）                         占用说明
  +-------------+----------------------------------------------------------+----------------------+
  | rbp - 0x08  | [88][77][66][55][44][33][22][11]                         | long long big (8B)   |
  | ..  - 0x01  |  <----------- 小端序 0x1122334455667788 ------------->   | 紧贴 RBP, 8B 对齐!   |
  +-------------+----------------------------------------------------------+----------------------+
  | rbp - 0x10  | [??] | [41] | [34][12] | [EF][BE][AD][DE]                | 1B空洞 + c(1B)       |
  | ..  - 0x09  | 空洞   c      short s     int i = 0xdeadbeef             | + s(2B) + i(4B)      |
  +-------------+----------------------------------------------------------+----------------------+
低地址 (0x7fffffffd0e0 = RSP)  <-- 仅用 16 字节！直接省去一半栈空间！
```

### 2.2 逆向类型重构对照表：从修饰符与扩展指令精准反推 C 变量类型

拿到一段没有调试符号（Stripped）的反汇编代码，你只要看清读写指令上的 **宽度修饰符** 和 **扩展指令**，就能瞬间复原 C 源码里每个局部变量的类型与符号性：

| Intel 语法内存修饰符 | AT&T 指令后缀 | 字节宽度 | 常用目标寄存器别名 | 有符号读取指令 | 无符号读取指令 | 对应常见 C 类型 | 对标志位的影响 |
| :--- | :---: | :---: | :---: | :--- | :--- | :--- | :--- |
| **`BYTE PTR`** | `b` (`movb`) | 1 字节 | `AL / DL / CL` | `movsx eax/rax, byte ptr [...]` | `movzx eax, byte ptr [...]` | `char` / `int8_t` / `uint8_t` | **不修改** `ZF/SF/CF/OF` |
| **`WORD PTR`** | `w` (`movw`) | 2 字节 | `AX / DX / CX` | `movsx eax/rax, word ptr [...]` | `movzx eax, word ptr [...]` | `short` / `int16_t` / `uint16_t` | **不修改** `ZF/SF/CF/OF` |
| **`DWORD PTR`** | `l` (`movl`) | 4 字节 | `EAX / EDX / ECX` | `movsxd rax, dword ptr [...]` | `mov eax, dword ptr [...]`（自动零扩展到 `RAX`！） | `int` / `int32_t` / `uint32_t` | **不修改** `ZF/SF/CF/OF` |
| **`QWORD PTR`** | `q` (`movq`) | 8 字节 | `RAX / RDX / RCX` | `mov rax, qword ptr [...]` | `mov rax, qword ptr [...]` | `long long` / `int64_t` / `void*` 指针 | **不修改** `ZF/SF/CF/OF` |

> [!TIP]
> **逆向视角衔接（一眼识别有符号 vs 无符号与算术溢出）**：为什么 `mixed_vars` 中把 `int i = 0xdeadbeef`（最高位为 1，按有符号 32 位 `int` 解释是负数 `-559038737`）加到 64 位 `long long` 上时，编译器专门用了一条 **`movsxd rdx, eax`**？
> - `mov eax, DWORD PTR [rbp-0x18]` 先把 32 位 `0xdeadbeef` 读入 `EAX`（硬件顺手零扩展，此时 `RAX = 0x00000000_deadbeef`）；
> - 紧接着 `movsxd rdx, eax` 把 `EAX` 的第 31 位（符号位 `1`）复制填满高 32 位，得到 **`RDX = 0xffffffff_deadbeef`**！
> - 如果 C 源码写的是 `unsigned int i = 0xdeadbeef;`，编译器就绝不会生成 `movsxd`，而是直接用零扩展后的 `RAX` 相加！这是逆向工程师辨别 `int` 与 `unsigned int` 的黄金特征。

---

## 三、当函数变成“非叶函数”：局部变量区与 Windows/Linux 调用约定共存全景

在 Part 1 中我们看到的主要是“叶函数”（内部不调其他函数）。一旦函数内部**既有局部变量，又要调用子函数 `helper(p1, p2, p3, p4)`**，Windows x64 与 Linux System V AMD64 的栈帧长相就会发生戏剧性的分叉！

### 3.1 两大平台调用约定核心差异速览

| 对比维度 | Windows x64 ABI（MSVC / Visual Studio） | Linux System V AMD64 ABI（GCC / Clang） |
| :--- | :--- | :--- |
| **前 4 个整数/指针参数寄存器** | **`RCX`, `RDX`, `R8`, `R9`** | **`RDI`, `RSI`, `RDX`, `RCX`**（第 5、6 个为 **`R8`, `R9`**） |
| **Shadow Space（影子空间）** | **强制要求**：调用者在栈顶最低 32 字节（`[rsp+0x00 .. rsp+0x1F]`）必须预留归位区 | **无 Shadow Space**（栈顶可直接放局部变量或溢出参数） |
| **Red Zone（红区）** | **无红区**（禁止访问 `[rsp]` 以下内存） | 叶函数有 128B 红区；**非叶函数禁用红区**（因为 `CALL` 会立刻把返回地址写进 `[rsp-8]` 覆盖它！） |
| **调用者局部变量常见偏移** | 被推到 Shadow Space 上方：**`[rsp+0x20]`、`[rsp+0x24]`、`[rsp+0x28]`...** | 开启 `RBP` 时为 **`[rbp-0x4]`、`[rbp-0x8]`...**；省略 `RBP` 时为 `[rsp+0x0]` 起算 |

### 3.2 非叶函数完整栈帧双平台 ASCII 对比图

假设非叶函数 `non_leaf_demo()` 内有两个 `int` 局部变量（`local_a`, `local_b`）和一个 `long long res`，并调用 `helper(local_a, local_b, 3, 4)`：

```text
==================== [ 左侧: Windows x64 (MSVC 无 RBP) ] ====================
高地址
  +----------------------------------------------------+
  | 返回地址 Return Address (8 字节)                    |  rsp + 0x38  (进入时 RSP 末位为 8)
  +----------------------------------------------------+
  | 局部变量区 / 对齐填充 (共 24 字节 = 0x18)           |
  |   [rsp+0x30 .. rsp+0x37]  long long res (8B)       |  rsp + 0x30
  |   [rsp+0x28 .. rsp+0x2F]  对齐/临时填充 (8B)        |  rsp + 0x28
  |   [rsp+0x24 .. rsp+0x27]  int local_b (4B)         |  rsp + 0x24
  |   [rsp+0x20 .. rsp+0x23]  int local_a (4B)         |  rsp + 0x20  <-- 局部变量起点!
  +====================================================+
  | Shadow Space / Home Space (32 字节 = 0x20)         |
  |   [rsp+0x18 .. rsp+0x1F]  预留给 helper 保存 R9     |  rsp + 0x18
  |   [rsp+0x10 .. rsp+0x17]  预留给 helper 保存 R8     |  rsp + 0x10
  |   [rsp+0x08 .. rsp+0x0F]  预留给 helper 保存 RDX    |  rsp + 0x08
  |   [rsp+0x00 .. rsp+0x07]  预留给 helper 保存 RCX    |  rsp + 0x00  <-- 当前 RSP (16B 对齐!)
  +----------------------------------------------------+
低地址   (总计: sub rsp, 38h = 0x20 Shadow + 0x18 Locals; 0x38 + 8 = 0x40 严格 16B 对齐!)
         (调用前装载参数: ecx=local_a, edx=local_b, r8d=3, r9d=4 -> call helper)


==================== [ 右侧: Linux System V AMD64 (GCC 带 RBP) ] ====================
高地址
  +----------------------------------------------------+
  | 返回地址 Return Address (8 字节)                    |  rbp + 0x08
  +----------------------------------------------------+
  | 保存的旧 RBP (Saved RBP, 8 字节)                    |  rbp + 0x00  <-- 当前 RBP (16B 对齐!)
  +----------------------------------------------------+
  | 局部变量区 (共 16 字节 = 0x10, 无需 Shadow Space!)  |
  |   [rbp-0x04 .. rbp-0x01]  int local_a (4B)         |  rbp - 0x04
  |   [rbp-0x08 .. rbp-0x05]  int local_b (4B)         |  rbp - 0x08
  |   [rbp-0x10 .. rbp-0x09]  long long res (8B)       |  rbp - 0x10  <-- 当前 RSP (16B 对齐!)
  +----------------------------------------------------+
低地址   (总计: push rbp + sub rsp, 0x10; 16 + 16 = 32 严格 16B 对齐!)
         (调用前装载参数: edi=local_a, esi=local_b, edx=3, ecx=4 -> call helper)
```

看懂上面这张对比图，你就打通了整个 OST2 Arch1001 局部变量与函数调用单元的“任督二脉”！以后在 Windows 逆向中看到大量 `[rsp+0x20]`、`[rsp+0x28]` 的局部变量访问，你立刻就能反应过来：**并非编译器漏掉了 `0x00~0x1F`，而是低处的 32 字节被 Windows x64 ABI 划为给子函数使用的 Shadow Space 了**（这也为第 30 课彻底解开 Mystery Listery #1 埋下了最关键的伏笔）。本节先建立双平台非叶函数栈帧的宏观概念模型；在紧接的**下一课（第 15 课 Part 3）**中，我们还会直接在本地使用 `gcc -fomit-frame-pointer` 与 `gcc -mabi=ms` 实测生成真实的 FPO 与 Windows x64 机器码，亲眼验证被调函数跨帧把参数写入调用者 Shadow Space（`[rsp+0x40]`/`[rsp+0x48]`）的底层细节。

---

## 四、本地实操实验：声明顺序对齐空洞、编译器重排与 GDB 字节验尸

下面我们用一个完整、可在任何 x86-64 Linux 机器上一键编译复现的 C 实验 `exp_part2.c`，亲手在 `objdump` 和 `GDB` 里验证本课核心内容：
1. 混合类型按源码声明顺序摆放产生的对齐空洞（`sub rsp, 0x20`）与 `MOVSX`/`MOVSXD` 类型重构特征；
2. 开启 `-fstack-protector-strong` 触发编译器对齐重排后的极致压缩（`sub rsp, 0x10`）；
3. 非叶函数 `non_leaf_demo()` 在 Linux System V ABI 下的寄存器传参与栈帧共存形态（以及对栈保护“隐形房客”的简要识别）。

### 4.1 完整可复现的 C 实验源码

将以下源码保存为 `exp_part2.c`：

```c
// exp_part2.c —— 混合类型局部变量、自然对齐空洞、变量重排与非叶函数综合实验
#include <stdio.h>
#include <stdint.h>

// 禁止内联，保证编译器真实生成 CALL 指令（构造非叶函数场景）
__attribute__((noinline))
long long helper(int p1, int p2, int p3, int p4) {
    return (long long)p1 + p2 + p3 + p4;
}

// 实验 1：故意交错声明 1B / 8B / 2B / 4B 四种类型，观察自然对齐空洞与重排
long long mixed_vars(void) {
    char c = 0x41;                         // 1 字节 ('A')
    long long big = 0x1122334455667788LL;  // 8 字节（须 8 字节自然对齐）
    short s = 0x1234;                      // 2 字节（须 2 字节自然对齐）
    int i = 0xdeadbeef;                    // 4 字节（须 4 字节自然对齐，有符号负数！）
    return big + i + s + c;                // 观察 movsxd / movsx 有符号扩展指令
}

// 实验 2：非叶函数 —— 同时包含局部变量与 4 参数子函数调用
long long non_leaf_demo(void) {
    int local_a = 0x10;                    // 4 字节局部变量
    int local_b = 0x20;                    // 4 字节局部变量
    long long res = helper(local_a, local_b, 3, 4); // 触发 System V: EDI/ESI/EDX/ECX 传参
    return res + local_a;
}

int main(void) {
    long long m = mixed_vars();
    long long n = non_leaf_demo();
    printf("mixed=0x%llx non_leaf=%lld\n", (unsigned long long)m, n);
    return 0;
}
```

### 4.2 编译命令与三组真实 Intel 语法反汇编对比

```bash
# 编译版本 1：无栈保护（按源码顺序摆放，展示对齐空洞）
gcc -O0 -g -mno-red-zone -fno-stack-protector exp_part2.c -o exp_part2_rbp

# 编译版本 2：开启 -fstack-protector-strong（触发变量重排，栈帧减半！）
gcc -O0 -g -mno-red-zone -fstack-protector-strong exp_part2.c -o exp_part2_reorder

# 运行程序核验输出
./exp_part2_rbp

# 分别查看反汇编（Intel 语法）
objdump -d -M intel exp_part2_rbp     | awk '/<mixed_vars>:/,/^$/'
objdump -d -M intel exp_part2_reorder | awk '/<mixed_vars>:/,/^$/'
objdump -d -M intel exp_part2_rbp     | awk '/<non_leaf_demo>:/,/^$/'
```

**运行输出**：

```text
mixed=0x11223344341448ec non_leaf=71
```
（小验证：`0x1122334455667788 + (-0x21524111) + 0x1234 + 0x41 = 0x11223344341448ec` —— 注意 `int i = 0xdeadbeef` 是有符号负数 `-559038737`，所以求和后低 32 位比 `0x55667788` 更小；而 `non_leaf`: `0x10(16) + 0x20(32) + 3 + 4 = 55`，再加 `0x10(16) = 71`！）

#### 对比 1：`mixed_vars`（无栈保护 —— 源码顺序摆放，`sub rsp, 0x20`）

```nasm
0000000000001181 <mixed_vars>:
    1181:   endbr64
    1185:   push   rbp
    1186:   mov    rbp,rsp
    1189:   sub    rsp,0x20                             ; 分配 32 字节（含 17 字节对齐/尾部空洞！）
    118d:   mov    BYTE PTR [rbp-0x1],0x41              ; char c = 0x41（1B）
    1191:   movabs rax,0x1122334455667788               ; 载入 64 位完整立即数到 RAX
    119b:   mov    QWORD PTR [rbp-0x10],rax             ; long long big（跳过 7B 空洞，8B 对齐！）
    119f:   mov    WORD PTR [rbp-0x12],0x1234           ; short s = 0x1234（2B，2B 对齐）
    11a5:   mov    DWORD PTR [rbp-0x18],0xdeadbeef      ; int i（跳过 2B 空洞，4B 对齐！）
    11ac:   mov    eax,DWORD PTR [rbp-0x18]             ; 读出 32 位 i（RAX 高 32 位先被硬件清零）
    11af:   movsxd rdx,eax                              ; 关键！32->64 位有符号扩展：RDX = 0xffffffffdeadbeef
    11b2:   mov    rax,QWORD PTR [rbp-0x10]             ; RAX = big (64 位)
    11b6:   add    rdx,rax                              ; RDX = big + (int64_t)i（更新 ZF/SF/CF/OF）
    11b9:   movsx  rax,WORD PTR [rbp-0x12]              ; 16->64 位有符号扩展读取 short s
    11be:   add    rdx,rax                              ; RDX += s
    11c1:   movsx  rax,BYTE PTR [rbp-0x1]               ; 8->64 位有符号扩展读取 char c
    11c6:   add    rax,rdx                              ; RAX = 最终 64 位和（返回值放入 RAX）
    11c9:   leave                                       ; mov rsp, rbp; pop rbp
    11ca:   ret
```

#### 对比 2：`mixed_vars`（`-fstack-protector-strong` —— 编译器重排紧凑打包，`sub rsp, 0x10`！）

```nasm
0000000000001181 <mixed_vars>:
    1181:   endbr64
    1185:   push   rbp
    1186:   mov    rbp,rsp
    1189:   sub    rsp,0x10                             ; 神奇！同样 4 个变量，重排后只需 16 字节！
    118d:   mov    BYTE PTR [rbp-0xf],0x41              ; char c 被挪到最下方 [rbp-0xf]
    1191:   movabs rax,0x1122334455667788
    119b:   mov    QWORD PTR [rbp-0x8],rax              ; long long big 紧贴 RBP：[rbp-0x8 .. -0x1]
    119f:   mov    WORD PTR [rbp-0xe],0x1234            ; short s 紧挨着放 [rbp-0xe .. -0xd]
    11a5:   mov    DWORD PTR [rbp-0xc],0xdeadbeef       ; int i 紧挨 big 放 [rbp-0xc .. -0x9]
    ; ...（求和逻辑完全一致，仅内存偏移变更为 -0xc / -0x8 / -0xe / -0xf）...
    11c9:   leave
    11ca:   ret
```

#### 对比 3：非叶函数 `non_leaf_demo`（Linux System V 寄存器传参与局部变量共存）

```nasm
00000000000011cb <non_leaf_demo>:
    11cb:   endbr64
    11cf:   push   rbp
    11d0:   mov    rbp,rsp
    11d3:   sub    rsp,0x10                             ; 4+4+8 = 16 字节刚好填满，无 Shadow Space！
    11d7:   mov    DWORD PTR [rbp-0x4],0x10             ; local_a = 0x10
    11de:   mov    DWORD PTR [rbp-0x8],0x20             ; local_b = 0x20
    11e5:   mov    esi,DWORD PTR [rbp-0x8]              ; 第 2 参数 -> ESI = local_b
    11e8:   mov    eax,DWORD PTR [rbp-0x4]              ; 临时读 local_a
    11eb:   mov    ecx,0x4                              ; 第 4 参数 -> ECX = 4
    11f0:   mov    edx,0x3                              ; 第 3 参数 -> EDX = 3
    11f5:   mov    edi,eax                              ; 第 1 参数 -> EDI = local_a
    11f7:   call   1149 <helper>                        ; 调用 helper（返回值 55 落在 RAX）
    11fc:   mov    QWORD PTR [rbp-0x10],rax             ; 将 64 位返回值存入局部 res（[rbp-0x10]）
    1200:   mov    eax,DWORD PTR [rbp-0x4]              ; 重新读取 local_a
    1203:   movsxd rdx,eax                              ; 符号扩展为 64 位
    1206:   mov    rax,QWORD PTR [rbp-0x10]             ; 读取 res
    120a:   add    rax,rdx                              ; RAX = res + local_a = 71
    120d:   leave
    120e:   ret
```

（若用 AT&T 语法查看 `movsxd` 与 `movsx`，则分别写作 `cltq` / `movslq %eax, %rdx` 与 `movswq -0x12(%rbp), %rax`、`movsbq -0x1(%rbp), %rax`——可见 Intel 语法的 `WORD PTR` / `BYTE PTR` 对初学者辨识内存宽度要直观得多！）

#### 延伸识别：警惕栈帧中的“隐形房客” Stack Canary（预告第 16 课）

在实际生产环境的二进制中，你有时会发现即便变量已经紧凑排布，所有局部变量的偏移仍然被整体往下推了 **8 字节**（例如 `big` 从 `[rbp-0x8]` 移到 `[rbp-0x10]`），且函数开头多出一条 `mov rax, QWORD PTR fs:0x28; mov QWORD PTR [rbp-0x8], rax`、结尾多出与 `fs:0x28` 的比对及 `call __stack_chk_fail@plt`（Windows x64 对应 `__security_cookie`）。这是编译器自动插入的 **Stack Canary（栈金丝雀）**安全槽位，并非业务局部变量。关于 Canary 的完整汇编实测、与局部数组保护重排的联动机制，我们将在 **Part 4 收官篇（第 16 课）** 专题展开，此处只需先记住这一经典指纹、避免算错栈偏移即可。

> [!TIP]
> **逆向与漏洞利用视角衔接（栈溢出精确算偏移）**：在二进制漏洞挖掘（Pwn / 栈溢出利用）中，绝不能想当然地认为 `char buf[8];` 后面紧挨着第 9 个字节就是 Saved `RBP`！正如你在上面对比 1–2 以及栈保护机制中看到的，在 `buf` 与 Saved `RBP` 之间，可能横亘着：
> 1. 编译器为对齐或重排塞进去的其他局部变量与 **Padding 空洞**；
> 2. 8 字节的 **Stack Canary（`[rbp-0x8]`）**；
> 因此，计算栈溢出覆盖返回地址所需的精准填充长度，永远以反汇编中该缓冲区的真实偏移（例如 `[rbp-0x20]` 距返回地址 `[rbp+0x8]` 共 `0x20 + 0x8 = 40` 字节）为准，绝不能只凭 C 源码目测！

### 4.3 GDB 字节级内存验尸：眼见为实拍下 32 字节栈帧全貌

用 GDB 在 `mixed_vars` 完成全部 4 个局部变量赋值后，直接转储 `[rsp]` 到 `[rbp]` 的全部 32 字节：

```bash
gdb -batch -ex "set disassembly-flavor intel" \
  -ex "b mixed_vars" \
  -ex "run" \
  -ex "ni" -ex "ni" -ex "ni" -ex "ni" -ex "ni" -ex "ni" -ex "ni" -ex "ni" \
  -ex "info registers rsp rbp" \
  -ex "x/32bx \$rsp" \
  ./exp_part2_rbp
```

**实测 GDB 输出（请与前文 2.1 节的 ASCII 图逐字节对照！）**：

```text
rsp            0x7fffffffd0d0      0x7fffffffd0d0   <-- 栈底（低地址，16 字节对齐）
rbp            0x7fffffffd0f0      0x7fffffffd0f0   <-- 栈顶基准（rbp - rsp = 0x20 = 32 字节）

0x7fffffffd0d0:  0x00  0x00  0x00  0x00  0x00  0x00  0x00  0x00   # [rbp-0x20..-0x19] 8B 尾部对齐填充
0x7fffffffd0d8:  0xef  0xbe  0xad  0xde  0x00  0x00  0x34  0x12   # [rbp-0x18] i(4B) | 2B空洞 | [rbp-0x12] s(2B)
0x7fffffffd0e0:  0x88  0x77  0x66  0x55  0x44  0x33  0x22  0x11   # [rbp-0x10..-0x09] long long big (8B)
0x7fffffffd0e8:  0x00  0x00  0x00  0x00  0x00  0x00  0x00  0x41   # 7B 自然对齐空洞 | [rbp-0x01] char c='A'
```

每一字节的地址偏移、小端序排布、7 字节空洞、2 字节空洞与 8 字节尾部对齐填充，全部 100% 精确吻合！

> [!WARNING]
> **常见坑点与避坑指南**：
> 1. **栈地址顺序 ≠ C 源码声明顺序**：一旦开启 `-O1`/`-O2`、`-fstack-protector-strong` 或 MSVC Release 编译，编译器极有可能把所有局部变量按对齐粒度重新排序（甚至把短命变量直接放进寄存器、根本不分配栈槽）。逆向还原源码时切忌僵硬地把 `[rbp-0x8]` 当作源码第 1 行声明的变量。
> 2. **警惕栈空洞与未初始化槽位中的历史垃圾数据**：GDB 里我们看到的空洞刚好是 `0x00` 只是因为程序刚启动栈页较干净；在长期运行的真实进程中，那些 7 字节、2 字节的对齐空洞里残留着之前函数调用留下的敏感指针或密码明文。若程序直接把含对齐空洞的栈结构体通过 `write()`/`send()` 发给网络，就会构成经典的 **内核/用户态信息泄露漏洞（Uninitialized Stack Memory Disclosure）**！
> 3. **别把 `fs:0x28` 或 `gs:0x28` 误当成业务全局变量**：在 Linux x86-64 下看到函数开头把 `QWORD PTR fs:0x28` 写入 `[rbp-0x8]`、结尾 `sub`/`xor` 校验并 `je` 跳过 `__stack_chk_fail`，那是标准的 GCC/Clang Stack Canary 模板（Windows x64 对应 `mov rax, QWORD PTR [__security_cookie]; xor rax, rsp` 并在结尾调用 `__security_check_cookie`），逆向分析业务逻辑时可直接标注跳过。

---

## 课后动手小练习

### 练习 1：看汇编反推全部局部变量类型与栈布局
在某个无符号（Stripped）的 Linux x86-64 二进制中，你反汇编得到如下函数片段（Intel 语法）：

```nasm
mystery_func:
    push   rbp
    mov    rbp, rsp
    sub    rsp, 0x20
    mov    QWORD PTR [rbp-0x8], 0x1000
    mov    DWORD PTR [rbp-0xc], 0xffffffff
    mov    WORD PTR  [rbp-0xe], 0x00ff
    mov    BYTE PTR  [rbp-0xf], 0x80
    movzx  eax, BYTE PTR [rbp-0xf]
    movsx  edx, WORD PTR [rbp-0xe]
    add    eax, edx
    movsxd rdx, DWORD PTR [rbp-0xc]
    add    rax, rdx
    add    rax, QWORD PTR [rbp-0x8]
    leave
    ret
```

请回答：
1. 该函数一共使用了几个局部变量？根据指令推算，每个变量最贴切的 C 数据类型（含是否有符号）分别是什么？
2. 这段代码执行完毕后，返回给调用者的 `RAX`（十六进制或十进制）精确等于多少？
3. 既然全部局部变量只占用了 `[rbp-0x1]` 到 `[rbp-0xf]` 共 15 字节，为什么开头 `sub rsp` 却写的是 `0x20`（可能是因为什么原因）？

<details><summary>点击查看参考答案与解析</summary>

**答案与解析**：

1. **4 个局部变量及其精确 C 类型**：
   - `[rbp-0x8]`（8 字节，`QWORD PTR`）：`long long`（或 `int64_t` / `uint64_t`），值为 `0x1000`（4096）。
   - `[rbp-0xc]`（4 字节，`DWORD PTR` + `movsxd` 有符号扩展）：**有符号 `int`（`int32_t`）**，值为 `0xffffffff` = `-1`。
   - `[rbp-0xe]`（2 字节，`WORD PTR` + `movsx` 有符号扩展）：**有符号 `short`（`int16_t`）**，值为 `0x00ff` = `+255`。
   - `[rbp-0xf]`（1 字节，`BYTE PTR` + `movzx` 无符号零扩展）：**无符号 `unsigned char`（`uint8_t`）**，值为 `0x80` = `+128`（注意若是 `signed char`，`0x80` 会被 `movsx` 扩展为 `-128`！）。

2. **返回值 `RAX` 精确计算**：
   - `movzx eax, BYTE PTR [rbp-0xf]` → `EAX = 0x00000080`（`+128`），且 `RAX` 高 32 位清零；
   - `movsx edx, WORD PTR [rbp-0xe]` → `EDX = 0x000000ff`（`+255`）；
   - `add eax, edx` → `EAX = 128 + 255 = 383`（`0x17f`），且写入 `EAX` 再次保证 `RAX = 0x00000000_0000017f`；
   - `movsxd rdx, DWORD PTR [rbp-0xc]` → `RDX = 0xffffffff_ffffffff`（`-1`）；
   - `add rax, rdx` → `RAX = 383 + (-1) = 382`（`0x17e`）；
   - `add rax, QWORD PTR [rbp-0x8]` → `RAX = 382 + 4096 = 4478`（十六进制 **`0x117e`**）。

3. **为什么有效变量仅 15 字节却分配了 `0x20`（32 字节）？**
   在真实二进制中，可能的原因包括：
   - 原本函数里还有未展示的局部变量、数组或编译器生成的临时溢出槽（Spill Slot），或在 Debug 编译下预留了额外对齐缓冲；
   - 或者某个分支/调试配置导致编译器多分配了一个 16 字节对齐块。这也再次提醒我们：**只能根据实际被引用的偏移区间来统计有效局部槽位，而不能盲信 `sub rsp` 的总字节数**。

</details>

### 练习 2：Windows x64 非叶函数栈帧计算
假设你在 Windows x64 平台上用 MSVC（无 `push rbp`）编译一个非叶函数 `demo()`：
- `demo()` 内部声明了 3 个 `int` 局部变量（12 字节）和 1 个 `long long` 局部变量（8 字节），编译器将它们紧凑打包无空洞（共占 20 字节）；
- `demo()` 内部会调用另一个接收 4 个参数的函数 `target(a, b, c, d)`。

请计算：
1. `demo()` 至少需要 `sub rsp, X` 分配多少字节（十六进制 `X`）才能同时容纳 **32 字节 Shadow Space + 20 字节局部变量**，并满足调用 `target` 前的 **16 字节栈对齐律**？
2. `target` 的 4 个参数应该依次放进哪 4 个寄存器？

<details><summary>点击查看参考答案与解析</summary>

**答案**：
1. 至少需要 **`sub rsp, 0x38`**（十进制 **56 字节**）。
2. 依次放进 **`RCX`（第 1 参）、`RDX`（第 2 参）、`R8`（第 3 参）、`R9`（第 4 参）**（若是 32 位 `int` 则对应低 32 位 `ECX`、`EDX`、`R8D`、`R9D`）。

**推算过程**：
- 所需最小空间 = 32 字节（Shadow Space，`0x20`）+ 20 字节（局部变量）= **52 字节（`0x34`）**。
- 进入 `demo()` 时，因为 `CALL` 已经压入 8 字节返回地址，且没有 `push rbp`，所以 `X` 必须满足 `(X + 8) % 16 == 0`，即合法候选序列为：`0x08 (8), 0x18 (24), 0x28 (40), 0x38 (56), 0x48 (72)...`
- 大于等于 52 的最小合法值是 **56（`0x38`）**：此时 `0x38 + 8 = 0x40`（64 字节，恰好是 16 的 4 倍），多出的 `56 - 52 = 4` 字节为对齐填充！

</details>

### 练习 3：动手实测——交换 C 源码声明顺序消除空洞
请修改本课的 `exp_part2.c` 中 `mixed_vars()` 的 4 行声明顺序，改为从大到小声明（`long long` → `int` → `short` → `char`），然后继续使用**关闭重排的命令** `gcc -O0 -mno-red-zone -fno-stack-protector` 编译并反汇编：
1. 观察 `sub rsp` 是否立刻从 `0x20` 缩小到了 `0x10`？
2. 思考：这在编写结构体（`struct`）或嵌入式低内存 C 代码时，能给你带来什么工程启发？

<details><summary>点击查看参考答案与解析</summary>

**答案与解析**：
1. **是的！** 按 `long long big;` → `int i;` → `short s;` → `char c;` 顺序声明后，即使不启用任何优化或栈保护重排，`-O0` 下的 `mixed_vars()` 也会直接生成 **`sub rsp, 0x10`**（`big` 在 `[rbp-0x8]`、`i` 在 `[rbp-0xc]`、`s` 在 `[rbp-0xe]`、`c` 在 `[rbp-0xf]`，仅留 1 字节尾部填充）。
2. **工程与逆向双重启发**：
   - **开发视角**：在 C/C++ 中定义 `struct` 时，编译器**不允许**随意重排结构体成员的相对顺序（因为 ABI 要求成员偏移严格按声明顺序递增），因此养成“成员按对齐粒度从大到小声明（8B → 4B → 2B → 1B）”的习惯，能直接省下大量结构体内存填充开销。
   - **逆向视角**：理解了自然对齐规则，就能为下一单元第 17–21 课的 **局部数组（`ArrayLocalVariable.c`）** 与 **局部结构体（`StructLocalVariable.c`）** 栈内存还原打下坚实基础！

复现参考命令：
```bash
# 编辑 /tmp/test_order.c 调整声明顺序后编译
gcc -O0 -mno-red-zone -fno-stack-protector /tmp/test_order.c -o /tmp/test_order
objdump -d -M intel /tmp/test_order | awk '/<mixed_vars>:/,/^$/'
rm -f /tmp/test_order /tmp/test_order.c
```

</details>

> [!NOTE]
> **下集衔接预告（Part 3 & Part 4 路线图）**
> - **下一课（第 15 课 · Part 3）**：我们将使用 `gcc -fomit-frame-pointer` 与 `gcc -mabi=ms` 亲手实测**省略帧指针（FPO：`[rsp+offset]` 寻址）**、32/16/8 位宽位寄存器写入规则，以及 **Windows x64 Shadow Space 跨帧写参**（亲眼见证 `[rsp+0x40]`/`[rsp+0x48]` 合法写入调用者预留区）；
> - **收官篇（第 16 课 · Part 4）**：全面展开本课简要引出的 **Stack Canary（`fs:0x28` / `__security_cookie`）**与局部数组保护重排，并实测函数退出不清空栈引发的**栈残留信息泄露**与 `-O2` 寄存器提升。

<!-- NEXT_STEP_NAV_START -->
---

> ⬅️ 上一课：[局部变量悬疑清单 #3 揭秘（上）：为什么 4 字节 `int` 要分配 24 字节…](./13-local-variables-mystery-listery-3-solved-part-1-architectu.md) ｜ 📖 [本课目录](./README.md) ｜ ➡️ 下一课：[局部变量谜团破解（三）：多类型栈槽对齐、宽位寄存器与双 ABI 栈帧实测](./15-local-variables-mystery-listery-3-solved-part-3-architectu.md)
