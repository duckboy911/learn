# 第 12 课：`SingleLocalVariable.c` 逐行精讲与栈帧生命周期剖析（Local Variables: SingleLocalVariable.c Explanation - Architecture 1001: x86-64 Assembly）

> 📍 **当前位置**：[首页](../../README.md) › [🧭 通关向导](../../LEARNING-PATH.md) › [阶段 2](../README.md) › [2.1 x86-64 汇编主课（OST2 Arch1001）](./README.md) › 第 12 / 69 课

> | 项目 | 内容 |
> | :--- | :--- |
> | **所属阶段** | [阶段 2：汇编入门（x86-64 主线 & ARM 选修）](../README.md) |
> | **所属课程** | [2.1 x86-64 汇编主课 — OST2 Architecture 1001](./README.md)（第 12 / 69 课） |
> | **原视频 / 课程直达** | [Local Variables: SingleLocalVariable.c Explanation（YouTube）](https://www.youtube.com/watch?v=-3rqzNP1QjQ&list=PLUFkSN0XLZ-m9B0DhHjkXd8foIMuZO1Gd&index=12) ｜ [OST2 官方免费课程页](https://ost2.fyi/Arch1001) |
> | **时长 / 章节范围** | `5:21`（原课程「Local Variables 局部变量」核心讲解课：逐条拆解 `SingleLocalVariable.c` 反汇编与栈帧变化） |
> | **前置知识** | 第 11 课（`SingleLocalVariable.c` 导学、`r/m` 操作数、`[...]` 内存解引用与 `PTR` 宽度修饰符）、第 6–8 课（栈机制与基本算术/调用指令） |
> | **资料溯源与严谨度** | 基于本集原视频元数据与对应核心逆向技术原理编写，原样本逐帧细节与偏移请对照原视频；文内 Linux x86-64 反汇编、机器码字节、GDB 单步寄存状态与栈残留泄漏实验均在本地 Linux x86-64（GCC 13.3 / GNU objdump 2.42 / GDB 15.0）下实测复现，Windows x64 MSVC `/Od` 模式按官方 x64 ABI 规范对照拆解（不虚构原视频帧内地址）。 |

> **本课的核心定位**：
> 在第 11 课中，你已经亲手编译并单步运行了 `SingleLocalVariable.c`，也记下了关于栈空间、寄存器清零和内存残留的一连串问号。本课将把这短短 6 条核心汇编指令放到“显微镜”下：从**每一条指令对寄存器切片（`RAX/EAX/AX/AL`）、标志位（`ZF/SF/CF/OF`）和栈帧字节的精确改变**，到 **Windows x64 与 Linux System V AMD64 两种 ABI 为什么生成截然不同的栈代码**，再到**“释放栈帧却不清零内存”背后真实的二进制安全漏洞成因**，彻底把“局部变量在底层如何生存与消亡”讲透。

---

## 本节学习目标

学完本课后，你应当能够：

1. **逐行建立 C 源码 ↔ x86-64 汇编（Intel & AT&T 语法）的精确映射**：能够徒手画出 `SingleLocalVariable.c` 在函数调用、分配栈帧、小端序写入局部 `int`、读回 `EAX`、回收栈帧与 `ret` 返回这 6 个阶段的完整栈帧内存布局图。
2. **精确判断每条指令对寄存器与 `RFLAGS` 标志位的影响**：牢记 `sub`/`add` 会改写 `ZF/SF/CF/OF` 而 `mov`/`leave`/`ret` 保持标志位不变，并彻底理解 x86-64 中**写入 32 位寄存器 `EAX` 自动零扩展清空 `RAX` 高 32 位**（而写入 `AX`/`AL` 保留高位）的硬件规则。
3. **分清 `RSP` 相对寻址与 `RBP` 帧指针两种栈帧风格**：看懂 `sub rsp ... [rsp+off] ... add rsp` 与 `push rbp; mov rbp, rsp ... [rbp-off] ... leave` 的等价性，理解 `leave` 指令背后的两步微操作。
4. **准确区分 Windows x64 与 System V AMD64（Linux）调用约定的栈帧差异**：讲清前几个参数寄存器、32 字节 **Shadow Space**、128 字节 **Red Zone**、16 字节栈对齐以及叶函数（Leaf Function）与非叶函数（Non-Leaf Function）的分配区别。
5. **从逆向与安全视角洞察“栈残留数据”的危害**：通过可复现的本地 C 实验验证 `add rsp` / `leave` 不会抹除旧局部变量的物理事实，理解未初始化栈变量信息泄漏（CWE-457）的底层机制，并衔接第 13–16 课的 *Mystery Listery 3*。

---

## 核心英文术语对照表

| 英文术语 | 中文含义 | 本课核心理解 |
| :--- | :--- | :--- |
| **Function Prologue** | 函数序言 | 函数入口处用于建立新栈帧的固定指令序列（如 `push rbp; mov rbp, rsp; sub rsp, 0x10` 或仅 `sub rsp, 0x18`） |
| **Function Epilogue** | 函数尾声 | 函数返回前用于销毁栈帧并恢复调用者环境的指令序列（如 `add rsp, 0x18; ret` 或 `leave; ret`） |
| **Return Address** | 返回地址 | `call` 指令自动压入栈顶的 8 字节地址，指向调用者中紧跟 `call` 之后的下一条指令，供 `ret` 弹出回 `RIP` |
| **Zero-Extension (32→64)** | 32 位写入零扩展规则 | x86-64 核心特性：任何修改 32 位通用寄存器（如 `EAX`）的指令都会自动把对应 64 位寄存器（`RAX`）的高 32 位清零 |
| **RFLAGS Register** | 标志寄存器 | 保存算术/逻辑运算状态位的 64 位寄存器，逆向中最常观察 `ZF`（零）、`SF`（符号）、`CF`（进位）、`OF`（溢出） |
| **Frame Pointer (`RBP`)** | 帧指针（基址指针） | 指向当前函数栈帧固定基准点的寄存器，使局部变量即使在 `RSP` 变动时也能通过恒定负偏移 `[rbp-0x4]` 访问 |
| **`leave` Instruction** | 离栈指令 | 等价于 `mov rsp, rbp` 紧接 `pop rbp` 的单字节复合指令（机器码 `0xC9`），常用于带 `RBP` 帧指针的函数尾声 |
| **Calling Convention (ABI)** | 调用约定 / 应用二进制接口 | 规定函数如何传递参数、如何返回值、谁来平衡栈、哪些寄存器必须保存以及栈对齐要求的跨模块契约 |
| **16-Byte Stack Alignment** | 16 字节栈对齐 | Windows x64 与 System V AMD64 均要求：在执行 `call` 指令之前，`RSP` 必须是 16 字节对齐（末位为 `0x...0`） |
| **Stack Residue / Stale Data** | 栈残留数据 | 函数执行 `add rsp` 或 `leave` 回收栈帧后，仍物理残留在“空闲栈区”未被覆写的旧局部变量字节 |
| **Uninitialized Variable Leak** | 未初始化变量泄漏 | 新函数栈帧恰好复用旧函数残留内存，且未对局部变量赋初值就直接读取，导致敏感数据跨函数泄露（CWE-457） |
| **ModR/M & SIB Bytes** | 寻址模式与比例变址字节 | x86-64 变长机器码中的结构字节，用于编码指令使用的是寄存器还是内存偏移（如 `[rsp+0xc]` 需要 SIB 字节 `0x24`） |

---

## 一、全景对照：`SingleLocalVariable.c` 的 C 源码 ↔ 三种主流反汇编形态

先回顾我们正在解剖的 `SingleLocalVariable.c` 完整源码：

```c
// SingleLocalVariable.c
int func(void) {
    int i = 0xbeef;   // 4 字节局部整型变量 i，赋初值 0x0000beef
    return i;         // 从局部槽位读出 i 作为返回值
}

int main(void) {
    return func();    // 调用 func() 并将其返回值向上返回
}
```

同样的 7 行 C 代码，在**不开启优化**时，依据编译器与目标平台 ABI 的不同，你在实战逆向中最常遇到下面 **3 种经典反汇编形态**。把这三种放在一起对比，你以后无论打开 Windows `.exe` 还是 Linux ELF 都能秒懂！

### 形态 1：Windows x64 MSVC（`/Od` 关闭优化 — OST2 原课视觉主线）

> **严谨性说明**：下方采用教学模型展示 MSVC x64 `/Od`（关闭 `/RTC1` 与 `/GS`）生成的标准指令序列结构，不编造特定视频帧中的内存地址；精确视频画面与偏移请对照 OST2 原视频。

```asm
; ===== Windows x64 MSVC (/Od) 教学指令模型（Intel 语法） =====
func:
    sub   rsp, 18h                  ; 开辟 0x18 (24 字节) 栈空间（为什么不是 4 字节？见第六章与 Mystery Listery 3！）
    mov   dword ptr [rsp], 0BEEFh   ; 把 4 字节立即数 0x0000beef 写入栈顶 [rsp]（即局部变量 i）
    mov   eax, dword ptr [rsp]      ; 从 [rsp] 读回 4 字节放入返回值寄存器 eax（同时清零 rax 高 32 位）
    add   rsp, 18h                  ; 回收 0x18 字节栈空间，使 rsp 再次指向返回地址
    ret                             ; 弹出栈顶 8 字节返回地址送入 rip，跳回 main

main:
    sub   rsp, 28h                  ; 开辟 0x28 (40 字节) = 0x20 (Shadow Space) + 0x08 (16 字节对齐填充)
    call  func                      ; 压入返回地址（rsp -= 8），跳转到 func 入口
    add   rsp, 28h                  ; 回收 main 的 0x28 字节栈空间
    ret                             ; 返回至 C 运行时启动代码 (CRT)
```

### 形态 2：Linux x86-64 GCC（`-O0 -mno-red-zone -fomit-frame-pointer`，本地实测验证）

这是在 Linux 下最接近 MSVC `RSP` 相对寻址风格的实测输出（`gcc -O0 -mno-red-zone -fomit-frame-pointer -fno-pie -no-pie` + `objdump -d -M intel`）：

```asm
; ===== Linux x86-64 GCC 13.3 实测输出（RSP 相对寻址，Intel 语法） =====
0000000000401106 <func>:
  401106: f3 0f 1e fa             endbr64                           ; Intel CET 控制流保护着陆点
  40110a: 48 83 ec 10             sub    rsp,0x10                   ; 开辟 0x10 (16 字节) 栈空间
  40110e: c7 44 24 0c ef be 00 00 mov    DWORD PTR [rsp+0xc],0xbeef ; 将 0x0000beef 存入 [rsp+0xc]..[rsp+0xf]
  401116: 8b 44 24 0c             mov    eax,DWORD PTR [rsp+0xc]    ; 从 [rsp+0xc] 读回 4 字节至 eax
  40111a: 48 83 c4 10             add    rsp,0x10                   ; 回收 0x10 字节栈空间
  40111e: c3                      ret                               ; 弹出返回地址 0x401128 跳回 main

000000000040111f <main>:
  40111f: f3 0f 1e fa             endbr64
  401123: e8 de ff ff ff          call   401106 <func>              ; 压入 0x401128，跳转至 func
  401128: c3                      ret                               ; 直接将 func 留在 eax 的返回值返回
```

### 形态 3：Linux x86-64 GCC（`-O0 -mno-red-zone` 标准 `RBP` 帧指针形态，Intel 与 AT&T 双语对照）

在 Linux 二进制逆向和 CTF 题目中，**带 `RBP` 帧指针的栈帧**出现频率极高，务必把 Intel 与 AT&T 两种写法同时吃透：

```asm
; ===== Intel 语法（objdump -d -M intel） =====
0000000000401106 <func>:
  401106: f3 0f 1e fa             endbr64
  40110a: 55                      push   rbp                        ; 保存调用者的 RBP（rsp -= 8）
  40110b: 48 89 e5                mov    rbp,rsp                    ; 锚定当前帧基址：RBP = RSP
  40110e: 48 83 ec 10             sub    rsp,0x10                   ; 分配 16 字节局部变量区
  401112: c7 45 fc ef be 00 00    mov    DWORD PTR [rbp-0x4],0xbeef ; 用负偏移写入局部变量 i
  401119: 8b 45 fc                mov    eax,DWORD PTR [rbp-0x4]    ; 用负偏移读回局部变量 i 至 eax
  40111c: c9                      leave                             ; 等价于 mov rsp, rbp; pop rbp
  40111d: c3                      ret                               ; 弹出返回地址跳回 main

; ===== 等价的 AT&T 语法（objdump -d 默认输出） =====
  40110a: 55                      push   %rbp
  40110b: 48 89 e5                mov    %rsp,%rbp                  ; 注意源在前、目标在后！
  40110e: 48 83 ec 10             sub    $0x10,%rsp                 ; 立即数带 $，寄存器带 %
  401112: c7 45 fc ef be 00 00    movl   $0xbeef,-0x4(%rbp)         ; 宽度 l 缀在指令末尾
  401119: 8b 45 fc                mov    -0x4(%rbp),%eax
  40111c: c9                      leave
  40111d: c3                      ret
```

---

## 二、微观执行全追踪：6 步画透寄存器、`RFLAGS` 与栈帧字节演变

为了彻底告别“脑补栈怎么动”，下面我们以**形态 2（本地 GDB 15.0 实测的 `slv_rsp_style` 地址与数值）**为主轴，用**时序图 + 精确对齐的 ASCII 栈帧图 + 指令影响矩阵**三个视角，完整走完 `func()` 的一生！

### 1. 栈帧生命周期六阶段全景流程图

```mermaid
flowchart TD
    S1["1. main 执行 call func：RSP 减 8 压入返回地址 0x401128，RIP 跳转至 func"] --> S2["2. 函数序言 sub rsp, 0x10：向低地址开辟 16 字节局部栈空间"]
    S2 --> S3["3. 初始化局部变量 i：向栈槽按小端序写入 4 字节 ef be 00 00"]
    S3 --> S4["4. 准备返回值：读取 4 字节至 EAX，硬件自动清零 RAX 高 32 位"]
    S4 --> S5["5. 函数尾声 add rsp, 0x10：RSP 回归原位，但旧栈槽字节仍残留在内存中"]
    S5 --> S6["6. 执行 ret：弹出 0x401128 至 RIP 且 RSP 加 8，携 RAX=0xbeef 返回 main"]
```

### 2. 六阶段栈帧内存与寄存器精确演变图（基于本地 GDB 实测数据）

> **读图约定**：按照逆向工程与 OST2 课程的标准习惯，**高地址在上，低地址在下**；栈顶指针 `RSP` 随着数据压栈/分配**向下（向低地址）移动**。下面每个地址均为我们在本地 GDB 15.0 中单步 `slv_rsp_style` 抓到的真实地址。

```text
================================================================================
阶段 1：刚进入 func（call 401106 已执行完毕，停在 0x401106）
寄存器：RIP = 0x0000000000401106 | RSP = 0x7fffffffcce0 | RAX = 0x000000000040111f
================================================================================
   高地址
+------------------+------------------------------------------+----------------+
| 0x7fffffffcce8   |  [main 的旧栈帧 / CRT 返回地址 ...]       |                |
+------------------+------------------------------------------+----------------+
| 0x7fffffffcce0   |  28 11 40 00  00 00 00 00                | <-- RSP (返回地址 0x401128)
+------------------+------------------------------------------+----------------+
| 0x7fffffffccd0   |  (尚未分配的未定义旧内存)                  |                |
+------------------+------------------------------------------+----------------+
   低地址

================================================================================
阶段 2：执行完 sub rsp, 0x10（停在 0x40110e）
寄存器：RIP = 0x000000000040110e | RSP = 0x7fffffffccd0 | EFLAGS 已更新!
================================================================================
+------------------+------------------------------------------+----------------+
| 0x7fffffffcce0   |  28 11 40 00  00 00 00 00  (Ret Addr)    |  [rsp+0x10]    |
+------------------+------------------------------------------+----------------+
| 0x7fffffffccdc   |  ?? ?? ?? ??   <-- 为 int i 预留的 4 字节  |  [rsp+0x0c]    |
| 0x7fffffffccd8   |  ?? ?? ?? ??   (未使用的 4 字节填充)       |  [rsp+0x08]    |
| 0x7fffffffccd4   |  ?? ?? ?? ??   (未使用的 4 字节填充)       |  [rsp+0x04]    |
| 0x7fffffffccd0   |  ?? ?? ?? ??   (未使用的 4 字节填充)       | <-- RSP        |
+------------------+------------------------------------------+----------------+

================================================================================
阶段 3：执行完 mov DWORD PTR [rsp+0xc], 0xbeef（停在 0x401116）
寄存器：RIP = 0x0000000000401116 | RSP = 0x7fffffffccd0 | RAX 未变 | EFLAGS 未变
================================================================================
+------------------+------------------------------------------+----------------+
| 0x7fffffffcce0   |  28 11 40 00  00 00 00 00  (Ret Addr)    |  [rsp+0x10]    |
+------------------+------------------------------------------+----------------+
| 0x7fffffffccdc   |  ef be 00 00   <-- 小端序 0x0000beef !    |  [rsp+0x0c] = i|
| 0x7fffffffccd8   |  ?? ?? ?? ??                             |  [rsp+0x08]    |
| 0x7fffffffccd4   |  ?? ?? ?? ??                             |  [rsp+0x04]    |
| 0x7fffffffccd0   |  ?? ?? ?? ??                             | <-- RSP        |
+------------------+------------------------------------------+----------------+

================================================================================
阶段 4：执行完 mov eax, DWORD PTR [rsp+0xc]（停在 0x40111a）
寄存器：RIP = 0x000000000040111a | RSP = 0x7fffffffccd0
        RAX = 0x000000000000beef (EAX = 0x0000beef, 高 32 位被硬件清零!)
================================================================================
（栈内存字节与阶段 3 完全一致——读操作不会破坏内存里的 i）

================================================================================
阶段 5：执行完 add rsp, 0x10（停在 0x40111e）
寄存器：RIP = 0x000000000040111e | RSP = 0x7fffffffcce0 | EFLAGS 已更新!
================================================================================
+------------------+------------------------------------------+----------------+
| 0x7fffffffcce0   |  28 11 40 00  00 00 00 00  (Ret Addr)    | <-- RSP        |
+------------------+------------------------------------------+----------------+
| 0x7fffffffccdc   |  ef be 00 00   <-- 注意！数据并未清零！    |  [rsp-0x04]    |
| 0x7fffffffccd0   |  ?? ?? ?? ??   (逻辑上已回收，物理上仍在)  |  [rsp-0x10]    |
+------------------+------------------------------------------+----------------+

================================================================================
阶段 6：执行完 ret（回到 main 的 0x401128）
寄存器：RIP = 0x0000000000401128 | RSP = 0x7fffffffcce8 | RAX = 0x000000000000beef
================================================================================
  ret 自动完成了两件事：
    1) 从原 [RSP] (0x7fffffffcce0) 读取 8 字节 0x0000000000401128 写入 RIP
    2) 将 RSP 加上 8（0x7fffffffcce0 -> 0x7fffffffcce8），栈帧完美回到调用前状态！
```

### 3. 每条指令对寄存器、内存与 `RFLAGS`（`ZF/SF/CF/OF`）的精确影响表

逆向分析中，**搞清楚一条指令“动没动标志位”至关重要**（否则很容易误判下一条条件跳转 `je`/`jg` 到底在测试谁的结果）。下表完整列出了 `SingleLocalVariable.c`（含 `RBP` 帧指针版）涉及的全部指令的精确副作用：

| 指令（Intel 语法） | 对 `RSP` / `RBP` / `RIP` 的影响 | 对 `RAX` 系列寄存器的影响 | 对标志位 `ZF / SF / CF / OF` 的影响 | 对栈内存的读写 |
| :--- | :--- | :--- | :--- | :--- |
| **`call func`** | `RSP -= 8`；`RIP = &func` | 无 | **不修改** | 写 8 字节（把返回地址存入新 `[RSP]`） |
| **`push rbp`** | `RSP -= 8`；`RIP` 前进 | 无 | **不修改** | 写 8 字节（把旧 `RBP` 存入新 `[RSP]`） |
| **`mov rbp, rsp`** | `RBP = RSP`；`RIP` 前进 | 无 | **不修改** | 无内存访问 |
| **`sub rsp, 0x10`** | `RSP -= 0x10`；`RIP` 前进 | 无 | **全部更新！**（按减法结果置 `CF/PF/AF/ZF/SF/OF`） | 无内存访问（仅移动指针） |
| **`mov DWORD PTR [rsp+0xc], 0xbeef`** | 仅 `RIP` 前进 | 无 | **不修改** | 写 4 字节（小端序 `ef be 00 00`） |
| **`mov eax, DWORD PTR [rsp+0xc]`** | 仅 `RIP` 前进 | `EAX = 0xbeef`，且 **`RAX` 高 32 位清零** | **不修改** | 读 4 字节 |
| **`add rsp, 0x10`** | `RSP += 0x10`；`RIP` 前进 | 无 | **全部更新！**（按加法结果置 `CF/PF/AF/ZF/SF/OF`） | 无内存访问（**不会清零旧栈槽**） |
| **`leave`** | `RSP = RBP`，随后弹出旧 `RBP` 且 `RSP += 8` | 无 | **不修改** | 读 8 字节（恢复旧 `RBP`） |
| **`ret`** | 弹出返回地址写入 `RIP`，且 `RSP += 8` | 无（保持返回值） | **不修改** | 读 8 字节（返回地址） |

> [!WARNING]
> **逆向读代码时的标志位大坑：不要误以为 `mov` 会设置 `ZF`！**
> 很多初学者看到 `mov eax, DWORD PTR [rsp+0xc]` 之后（假如读出来的是 `0`），会下意识觉得“结果是 0 所以 `ZF=1`”。**大错特错！** 在 x86-64 中，数据传送指令 `mov`、`push`、`pop`、`leave`、`ret` **一律不改动 `RFLAGS`**；要想测试 `eax` 是否为 0，编译器必须显式发射 `test eax, eax` 或 `cmp eax, 0`。相反，`sub rsp, 0x10` 和 `add rsp, 0x10` 虽然只是调整栈指针，但因为用的是算术指令 `sub`/`add`，它们**确实会顺手改写 `ZF/SF/CF/OF`**（正常非零有效栈地址减 `0x10` 通常使 `ZF=0, SF=0, CF=0, OF=0`）。

---

## 三、三个极其关键的 x86-64 底层机制深度揭秘

### 1. 为什么写 32 位 `EAX` 会清零 `RAX` 高 32 位，而写 `AX`/`AL` 却不会？

假设在执行 `mov eax, DWORD PTR [rsp+0xc]` 之前，64 位寄存器 `RAX` 里残留着某个高 32 位非零的垃圾值（例如之前某次指针运算留下的 `0x1122334455667788`）。下面对比往 32 位、16 位、8 位寄存器别名写入不同数据时的真实硬件结果：

```text
初始状态: RAX = 0x11223344_55667788

操作 1: mov eax, 0x0000beef   (写入 32 位寄存器 -> 硬件强制零扩展高 32 位!)
结果  : RAX = 0x00000000_0000beef
              ^^^^^^^^^^ <- 全部被硬件自动清零！

操作 2: mov ax,  0xbeef       (写入 16 位寄存器 -> 高 48 位原封不动保留!)
结果  : RAX = 0x11223344_5566beef
              ^^^^^^^^^^^^^^ <- 原高位垃圾值原样残留！

操作 3: mov al,  0xef         (写入低 8 位寄存器 -> 高 56 位原封不动保留!)
结果  : RAX = 0x11223344_556677ef
              ^^^^^^^^^^^^^^^^ <- 原高位垃圾值原样残留！
```

**为什么要这样设计？**
这是 AMD 设计 x86-64 架构时极其聪明的决定：
1. **消除寄存器部分依赖（False Dependency）**：如果修改 `EAX` 还需要保留 `RAX` 的高 32 位，现代超标量乱序执行 CPU 就必须等待前面修改 `RAX` 的指令全部完成才能合并高低两半，拖慢流水线；直接清零高 32 位后，CPU 就能通过**寄存器重命名（Register Renaming）**彻底断开旧依赖，大幅提速。
2. **更短的指令编码**：因此你在逆向 64 位程序时，经常会看到编译器用 `xor eax, eax`（仅 2 字节机器码 `31 c0`）而不是 `xor rax, rax`（3 字节 `48 31 c0`）来把整个 64 位 `RAX` 清零，也会看到 `mov eax, 0xbeef` 直接作为 64 位返回值清零高位！

> [!TIP]
> **逆向视角衔接：在 Ghidra / IDA 中秒懂“奇怪的 `mov eax, ...`”**
> 以后当你看到一个返回 `uint64_t` 或 `size_t` 的 64 位函数，结尾居然写的是 `mov eax, 1; ret` 而不是 `mov rax, 1; ret`，千万别以为反汇编器识别错了类型——这正是编译器刻意利用“32 位写入自动零扩展”规则省下 1 字节 REX 前缀（`0x48`）的标准优化！

### 2. `RBP` 帧指针模式 vs `RSP` 相对寻址模式——以及 `leave` 指令的真相

对比第一章里的**形态 2（`RSP` 相对寻址）**和**形态 3（`RBP` 帧指针）**，它们干的是完全相同的事，只是**选定的参考坐标原点不同**：

```text
   形态 2 (省略帧指针，以 RSP 为原点)             形态 3 (保留帧指针，以 RBP 为原点)
   +---------------------------+                 +---------------------------+
   | Return Addr  [rsp+0x10]   |                 | Return Addr  [rbp+0x08]   |
   +---------------------------+                 +---------------------------+
   | int i        [rsp+0x0c]   |                 | Saved RBP    [rbp+0x00]   | <-- RBP 固定锚点
   | (padding)    [rsp+0x08]   |                 +---------------------------+
   | (padding)    [rsp+0x04]   |                 | int i        [rbp-0x04]   | <-- 永远是负偏移!
   | (padding)    [rsp+0x00]   | <-- RSP         | (padding)    [rbp-0x08]   |
   +---------------------------+                 | (padding)    [rbp-0x0c]   |
                                                 | (padding)    [rbp-0x10]   | <-- RSP 可自由升降
                                                 +---------------------------+
```

- **用 `RBP` 做锚点的好处**：无论函数体内中途怎么 `push`/`pop` 或动态调整 `RSP`，`RBP` 始终钉在原地不动——**局部变量的偏移永远是恒定的负值（如 `[rbp-0x4]`），返回地址永远在 `[rbp+0x8]`**，调试器回溯调用栈（Stack Backtrace）非常轻松。
- **单字节指令 `leave`（机器码 `0xC9`）做了什么？** 当有 `RBP` 帧指针且分配了栈空间（`sub rsp, 0x10`）时，GCC 在函数尾声往往不写 `add rsp, 0x10; pop rbp`，而是发射一条极简的 **`leave`**，它严格等价于两条指令的组合：
  ```asm
  mov rsp, rbp    ; 1. 一键把 RSP 拉回 RBP（直接丢弃 sub rsp 开辟的全部局部栈空间）
  pop rbp         ; 2. 从栈顶弹出进入函数时保存的旧 RBP，同时 RSP += 8 对准返回地址
  ```
- **省略 `RBP`（直接用 `[rsp+offset]`）的好处**：省下 `push rbp` / `mov rbp, rsp` / `pop rbp` 三条指令，并把 `RBP` 解放出来充当额外的通用寄存器！因此在 Windows x64 MSVC 以及 Linux `-O2` 编译出的现代二进制中，**`RSP` 相对寻址非常普遍**（改用 PE `.pdata` / ELF `.eh_frame` 静态元数据表来做栈展开和异常处理，不再依赖 `RBP` 链）。

### 3. 解剖一条 8 字节机器码：`c7 44 24 0c ef be 00 00`

在形态 2 的 `objdump` 输出中，C 语句 `int i = 0xbeef;` 变成了一串 8 字节的十六进制机器码。把它拆开来看，你会彻底破除对二进制的神秘感：

```text
指令: mov DWORD PTR [rsp+0xc], 0xbeef
字节:  c7      44      24      0c      ef be 00 00
       |       |       |       |       \_________/
       |       |       |       |            |
       |       |       |       |            +-- imm32: 4 字节立即数 0x0000beef（小端序！）
       |       |       |       +--------------- disp8: 1 字节有符号位移量 +0x0c (+12)
       |       |       +----------------------- SIB 字节 (0x24): 指定基址寄存器为 RSP，无变址缩放
       |       +------------------------------- ModR/M 字节 (0x44): 内存寻址 + disp8 + 后续有 SIB 字节
       +--------------------------------------- Opcode (0xC7 /0): MOV r/m32, imm32
```

对比形态 3 的 `mov DWORD PTR [rbp-0x4], 0xbeef`（仅 **7 字节**）：
```text
字节:  c7      45      fc      ef be 00 00
       |       |       |       \_________/
       |       |       |            +-- imm32: 0x0000beef（小端序）
       |       |       +--------------- disp8: 0xfc = 有符号 8 位补码 -4！
       |       +----------------------- ModR/M (0x45): [rbp + disp8]（无需 SIB 字节！）
       +------------------------------- Opcode (0xC7 /0)
```
注意看 `0xfc`：作为 8 位有符号二进制补码，`0xfc = -4`（`-0x4`）！这就是为什么反汇编器能把 `c7 45 fc ef be 00 00` 精准还原成 `mov DWORD PTR [rbp-0x4], 0xbeef`。

---

## 四、跨平台调用约定与栈帧规范：Windows x64 vs System V AMD64（Linux）

学习 OST2 Architecture 1001 时，一个最容易让跨平台自学者困惑的现象就是：**“为什么视频里 Visual Studio 里的 `main` 写了 `sub rsp, 28h`，`func` 写了 `sub rsp, 18h`；而我在自己 Ubuntu 上 `gcc -O0` 编译出来，`main` 和 `func` 居然连一行 `sub rsp` 都没有？！”**

答案全在两大操作系统的 **64 位调用约定（Calling Convention / ABI）** 差异里：

| 对比维度 | Windows x64 Calling Convention（MSVC / PE `.exe`） | System V AMD64 ABI（Linux / macOS / ELF） |
| :--- | :--- | :--- |
| **前几个整型/指针参数寄存器** | 4 个：**`RCX`, `RDX`, `R8`, `R9`** | 6 个：**`RDI`, `RSI`, `RDX`, `RCX`, `R8`, `R9`** |
| **整型返回值寄存器** | `RAX`（32 位 `int` 用 `EAX`） | `RAX`（32 位 `int` 用 `EAX`） |
| **影子空间（Shadow Space）** | **强制要求 `0x20`（32 字节）**：每个非叶函数调用子函数前必须在栈上预留 32 字节供被调用者溢出保存 4 个寄存器参数 | **无 Shadow Space**（需要溢出参数时由被调用者自己在栈帧里分配） |
| **红区（Red Zone）** | **无 Red Zone**（绝对禁止读写低于 `RSP` 的地址，否则硬件中断/异常处理可能直接踩踏） | **拥有 128 字节 Red Zone**（`RSP-128` 到 `RSP-1`）：信号处理程序保证不破坏该区域，**叶函数可直接把局部变量放进 `[rbp-4]` 或 `[rsp-4]` 而省掉 `sub rsp`！** |
| **16 字节栈对齐规则** | 执行 `call` 指令前 `RSP % 16 == 0`；进入被调用函数瞬间因压入 8 字节返回地址，`RSP % 16 == 8` | 同样要求执行 `call` 前 `RSP % 16 == 0`；进入被调用函数瞬间 `RSP % 16 == 8` |
| **在 `SingleLocalVariable.c` 中的直观体现** | `main`（非叶函数）需 `sub rsp, 28h`（`0x20` Shadow Space + `0x08` 恢复 16 字节对齐）；`func`（叶函数）无需 Shadow Space，但 MSVC 仍分配了 `sub rsp, 18h` | `main` 在 `push rbp` 后 `RSP` 恰好恢复 16 字节对齐，无需再 `sub rsp`；`func` 是叶函数，默认直接把 `i` 放在 Red Zone `[rbp-0x4]`，同样省去 `sub rsp`！ |

### 一眼看穿 Windows x64 `main` 里神秘的 `sub rsp, 28h`（40 字节）！

虽然 `sub rsp, 28h` 在 OST2 课程中会作为 *Mystery Listery 1* 在后续参数章节正式揭晓，但结合上面的对齐规则，你现在已经能瞬间算明白 `0x28` 是怎么拼出来的：

```text
进入 main 瞬间:  RSP 末尾是 ...8   （因为 CRT 调用 main 时 call 压入了 8 字节返回地址）
                  │
                  ▼  如果 main 还要 call func，Windows x64 ABI 要求：
                     (1) 必须预留 0x20 (32 字节) Shadow Space
                     (2) 执行 call func 前，RSP 末尾必须是 ...0 (16 字节对齐)
                  │
                  ▼  算术校验:
                     ...8  -  0x20  =  ...8  (只减 0x20 没对齐！)
                     ...8  -  0x28  =  ...0  (0x20 Shadow Space + 0x08 对齐填充 = 0x28！完美对齐！)
```

> [!TIP]
> **逆向视角衔接：仅凭函数入口就能识别目标平台与编译器习惯**
> 以后在逆向分析一段裸露的 shellcode 或无头二进制片段时，只需扫一眼函数序言与传参寄存器，就能秒断它的“出身”：
> - 看到 `sub rsp, 28h` 且参数装进 `rcx`/`rdx`/`r8`/`r9` → **Windows x64** 二进制；
> - 看到 `push rbp; mov rbp, rsp` 后直接往 `[rbp-0x4]` 写而不 `sub rsp`（或者参数装进 `rdi`/`rsi`）→ **Linux / macOS System V AMD64** 二进制！

---

## 五、逆向与安全实操延伸：为什么 `add rsp` 不清零内存会引发信息泄漏？

在第二章的阶段 5，我们通过 GDB 实测亲眼看到了惊人的一幕：当 `func()` 执行完 `add rsp, 0x10` 回收栈帧后，位于 `0x7fffffffccdc`（即 `RSP - 0x4`）的 **`0x0000beef` 根本没有消失！**

原因非常简单——**性能（Performance）**。如果 CPU 或编译器每次函数返回都把整个栈帧用 `0` 刷一遍，程序运行速度会暴跌；因此栈内存的“释放”本质上只是一笔**账面操作（仅仅把 `RSP` 往高地址挪回去）**，物理内存里的数据会一直保留，直到下一次有其他函数调用覆盖到同一块地址。

### 本地实测：亲手复现一次“跨函数未初始化栈变量泄漏”

如果后一个函数恰好复用前一个函数刚释放的栈槽，并且程序员粗心忘了初始化局部变量，会发生什么？把下面这段代码编译运行试试（**切勿在生产环境编写未初始化变量，本例仅作安全原理教学演示**）：

```c
// stack_residue.c —— 演示 add rsp / leave 不清零栈帧引发的旧数据残留
#include <stdio.h>

// noinline 防止编译器把两个函数内联折叠，确保它们依次在栈上独立建立并销毁栈帧
__attribute__((noinline))
void leave_secret(void) {
    int secret = 0xdeadbeef;   // 模拟前一个函数在栈上处理过的敏感密钥/凭证
    printf("[leave_secret] secret 地址 = %p, 值 = 0x%x\n", (void *)&secret, secret);
}

__attribute__((noinline))
void read_uninit(void) {
    int leak;                  // 危险！未初始化的局部变量（C 语言未定义行为）
    printf("[read_uninit ] leak   地址 = %p, 值 = 0x%x\n", (void *)&leak, leak);
}

int main(void) {
    leave_secret();            // 建立栈帧 -> 写入 0xdeadbeef -> 回收栈帧（但不擦除内存）
    read_uninit();             // 在完全相同的栈地址建立新栈帧 -> 直接读出残留的 0xdeadbeef！
    return 0;
}
```

编译与运行命令：

```bash
gcc -O0 -mno-red-zone -fno-pie -no-pie stack_residue.c -o stack_residue
./stack_residue
```

**本地 Linux x86-64 GCC 13.3 实测输出**：

```text
[leave_secret] secret 地址 = 0x7ffda2939094, 值 = 0xdeadbeef
[read_uninit ] leak   地址 = 0x7ffda2939094, 值 = 0xdeadbeef
```

看那两个地址：**分毫不差地都是 `0x7ffda2939094`**，而 `read_uninit()` 从未接触过 `secret`，却把 `0xdeadbeef` 原封不动地读了出来！

> [!TIP]
> **逆向视角衔接：从 10 行教学程序直通真实高危 CVE（CWE-457 / 内核栈泄漏）**
> 这种“前任栈帧遗留敏感数据 + 后任函数未初始化读取或拷贝结构体填充字节（Padding）”的机制，正是操作系统内核安全里最经典的一类漏洞——**Kernel Stack Information Leak**！如果内核函数返回给用户态的结构体里漏初始化了某几个字节，攻击者就能直接从用户态偷出内核栈上残留的内核指针，从而一举绕过 **KASLR（内核地址空间布局随机化）**。这也是为什么现代安全编码处理完密码/密钥后，必须使用不会被编译器优化掉的安全擦除函数（如 C11 `memset_s`、POSIX `explicit_bzero` 或 Windows `SecureZeroMemory`）主动清零栈缓冲区的根本原因。

---

## 六、悬念交接：为第 13–16 课 *Mystery Listery 3* 埋下伏笔

到此为止，我们在第 11 课列出的 5 个悬念已经彻底解开了 4 个：
- 为什么 `main` 在 Windows x64 下分配 `sub rsp, 28h`？（Shadow Space `0x20` + 对齐 `0x08`）
- 为什么 Linux 默认 `gcc -O0` 的 `func` 省掉了 `sub rsp`？（System V AMD64 128 字节 Red Zone）
- 为什么 `add rsp` 之后栈里还能读出 `0x0000beef`？（栈回收只移指针不擦内存，甚至会引发未初始化栈变量泄漏）
- 为什么 `mov eax, DWORD PTR [...]` 会清空 `RAX` 高 32 位？（x86-64 32 位写入强制零扩展硬件规则）

现在，唯独留下最后一个、也是 OST2 原课程特意挂在黑板上的 **"Mystery Listery 3"** 悬念，将由接下来的第 13–16 课（*Mystery Listery 3 Solved Part 1–4*）为你彻底拆解：

> **待解谜题（Mystery Listery 3）**：
> 在 `SingleLocalVariable.c` 的叶函数 `func()` 中，源码只有一个 **4 字节** 的 `int i`（既不需要调用子函数，也不需要预留 32 字节 Shadow Space）。那为什么：
> - Windows MSVC x64 `/Od` 偏偏发射了 **`sub rsp, 18h`（24 字节）**？
> - 同样是 4 字节变量，如果换成一个 `short`（2 字节）或两个 `int`（8 字节），MSVC 和 GCC 分配的栈字节数会按什么规律跳变？
> - 究竟哪些字节是 ABI 16 字节对齐强加的，哪些又是 MSVC 编译器自身的帧布局习惯？

带着这个精准的问题走进第 13 课，你会第一次像编译器开发者一样看透栈帧字节对齐的底层算术！

---

## 课后动手小练习

### 练习 1：手推寄存器与 `RFLAGS` 完整状态表

假设在某个 x86-64 函数中，当前状态如下：
- `RAX = 0xAABBCCDD11223344`
- `RSP = 0x7fffffffd000`
- `RFLAGS` 中当前 `ZF = 1`
- 栈内存地址 `0x7fffffffcff0` 处存放着 4 个原始字节：`78 56 34 12`

依次执行以下 4 条 Intel 语法指令（注意观察每步变化）：
```asm
sub   rsp, 0x10
mov   eax, DWORD PTR [rsp]
mov   ax,  0xbeef
add   rsp, 0x10
```
请回答：
1. 执行完第 2 条指令后，`RAX` 的完整 64 位十六进制值是多少？
2. 执行完第 3 条指令后，`RAX` 的完整 64 位十六进制值是多少？
3. 执行完第 1 条和第 2 条指令后，`ZF` 分别是什么值？为什么？

<details>
<summary>点击查看参考答案与解析</summary>

1. **执行完第 2 条指令后**：`RAX = 0x0000000012345678`。
   - **解析**：第 1 条 `sub rsp, 0x10` 将 `RSP` 从 `0x7fffffffd000` 变为 `0x7fffffffcff0`；第 2 条 `mov eax, DWORD PTR [rsp]` 从 `0x7fffffffcff0` 按小端序读取 4 字节 `78 56 34 12`，拼成 32 位整数 `0x12345678` 写入 `EAX`，且 x86-64 硬件自动将 `RAX` 高 32 位（原本的 `0xAABBCCDD`）清零！
2. **执行完第 3 条指令后**：`RAX = 0x000000001234beef`。
   - **解析**：`mov ax, 0xbeef` 只改写低 16 位寄存器 `AX`，**不会清零高 48 位**，因此 `0x1234` 保持不变，低 16 位被替换为 `0xbeef`。
3. **关于标志位 `ZF`**：
   - 执行完第 1 条 `sub rsp, 0x10` 后：**`ZF = 0`**。因为 `sub` 是算术指令，会根据结果 `0x7fffffffcff0 != 0` 更新 `RFLAGS`，把原先的 `ZF = 1` 清除为 `0`。
   - 执行完第 2 条 `mov eax, DWORD PTR [rsp]` 后：**`ZF` 保持 `0` 不变**（并且即使内存里读出来的是 `0x00000000`，`ZF` 也绝不会变，因为 `mov` 指令不修改任何标志位）。

</details>

---

### 练习 2：根据反汇编与十六进制机器码反推原始 C 函数

你在分析一个未知的 64 位 Linux ELF 程序时，看到了下面一段 Intel 语法反汇编：

```asm
0000000000401140 <mystery_fn>:
  401140: 55                      push   rbp
  401141: 48 89 e5                mov    rbp,rsp
  401144: 48 83 ec 10             sub    rsp,0x10
  401148: c7 45 fc 37 13 00 00    mov    DWORD PTR [rbp-0x4],0x1337
  40114f: c7 45 f8 01 00 00 00    mov    DWORD PTR [rbp-0x8],0x1
  401156: 8b 55 fc                mov    edx,DWORD PTR [rbp-0x4]
  401159: 8b 45 f8                mov    eax,DWORD PTR [rbp-0x8]
  40115c: 01 d0                   add    eax,edx
  40115e: c9                      leave
  40115f: c3                      ret
```

请回答：
1. 这个函数有几个局部变量？它们各自的大小、栈位置和初始值是什么？
2. 把这段汇编还原成最简洁等价的 C 语言函数源码。
3. 执行完地址 `0x40115e` 的 `leave` 指令后（即将执行 `ret` 时），`[rsp]` 指向的是什么？原本存放在 `[rbp-0x4]` 里的 `0x1337` 是否还留在内存里？

<details>
<summary>点击查看参考答案与解析</summary>

1. **局部变量识别**：
   - 共有 **2 个 4 字节局部整型变量**（都使用 `DWORD PTR`）：
     - 变量 1 位于 `[rbp-0x4]`，初始值为 `0x1337`（机器码末 4 字节 `37 13 00 00`）；
     - 变量 2 位于 `[rbp-0x8]`，初始值为 `0x1`（机器码末 4 字节 `01 00 00 00`）。
2. **还原出的等价 C 代码**：
   ```c
   int mystery_fn(void) {
       int a = 0x1337;
       int b = 1;
       return a + b;   // 返回 0x1338 (十进制 4920)
   }
   ```
   （`edx = a`，`eax = b`，`add eax, edx` 即 `eax = b + a` 作为函数返回值。）
3. **执行 `leave` 后的状态**：
   - `leave` 依次执行了 `mov rsp, rbp` 与 `pop rbp`，此时 `RSP` 恰好指回调用 `mystery_fn` 时压入的 **8 字节返回地址（Return Address）**。
   - 原本位于旧 `[rbp-0x4]` 处的 `0x00001337` **仍然物理残留在内存中**（位于当前 `RSP - 0x0c` 处），直到被后续栈操作覆盖为止。

</details>

---

### 练习 3：动手对比实验——在 GDB 里亲手验证 Red Zone 与非叶函数的区别

在 Linux 上创建以下 C 文件，包含一个**叶函数 `leaf()`** 和一个**非叶函数 `non_leaf()`**（内部调用了 `leaf()`）：

```c
int leaf(void) {
    int a = 0x1111;
    return a;
}

int non_leaf(void) {
    int b = 0x2222;
    return b + leaf();
}

int main(void) {
    return non_leaf();
}
```

使用默认参数 `gcc -O0 -fno-pie -no-pie test_leaf.c -o test_leaf` 编译后，用 `objdump -d -M intel test_leaf` 观察 `leaf` 与 `non_leaf` 的序言：
为什么同样是在默认的 System V AMD64（允许 Red Zone）下，`leaf()` 没有 `sub rsp`，而 `non_leaf()` 却必须生成 `sub rsp, 0x10`？

<details>
<summary>点击查看参考答案与解析</summary>

- **核心原因**：System V AMD64 的 128 字节 Red Zone（位于 `RSP` 下方）**只受操作系统信号/中断机制保护，绝不受被调用子函数的保护！**
- 在 **`leaf()`** 中，它不会再 `call` 任何函数，因此直接把 `a` 写在 `[rbp-0x4]`（即 `RSP` 下方的红区里）完全安全，省去了 `sub rsp` 和 `leave`。
- 但在 **`non_leaf()`** 中，它执行 `call leaf` 时会自动把 8 字节返回地址压到 `[rsp-8]`，紧接着 `leaf()` 又会 `push rbp` 并使用它自己的栈空间——如果 `non_leaf()` 偷懒不先执行 `sub rsp, 0x10` 把 `RSP` 挪到局部变量 `b`（`[rbp-0x4]`）的下方，那么 `call leaf` 压入返回地址的瞬间就会把 `b = 0x2222` 给直接踩烂！
- **逆向口诀**：**叶函数可借红区免 `sub rsp`，非叶函数必先 `sub rsp` 护住局部变量再 `call`。**

</details>

<!-- NEXT_STEP_NAV_START -->
---

> ⬅️ 上一课：[局部变量导学与 `SingleLocalVariable.c` 实操任务](./11-local-variables-singlelocalvariable-c-intro-architecture-1.md) ｜ 📖 [本课目录](./README.md) ｜ ➡️ 下一课：[局部变量悬疑清单 #3 揭秘（上）：为什么 4 字节 `int` 要分配 24 字节…](./13-local-variables-mystery-listery-3-solved-part-1-architectu.md)
