# 第 64 课：在 Visual Studio 中手写 x86-64 汇编（下）——原始机器码字节注入（DB）、花指令错位解码与控制流编码验证（Writing Assembly: In Visual Studio Part 3 - Architecture 1001: x86-64 Assembly）

> 📍 **当前位置**：[首页](../../README.md) › [🧭 通关向导](../../LEARNING-PATH.md) › [阶段 2](../README.md) › [2.1 x86-64 汇编主课（OST2 Arch1001）](./README.md) › 第 64 / 69 课

> | 项目 | 内容 |
> | :--- | :--- |
> | **所属阶段** | [阶段 2：汇编入门（x86-64 主线 & ARM 选修）](../README.md) |
> | **所属课程** | [2.1 x86-64 汇编主课 — OST2 Architecture 1001](./README.md)（第 64 / 69 课） |
> | **原视频 / 课程直达** | [YouTube 第 64 课原视频](https://www.youtube.com/watch?v=byhL_z0zp74&list=PLUFkSN0XLZ-m9B0DhHjkXd8foIMuZO1Gd&index=64) ｜ [OST2 官网免费课程页（无广告+测验）](https://ost2.fyi/Arch1001) |
> | **时长 / 章节范围** | `1:41`（在 Visual Studio / MASM 中使用 `DB`/`DW`/`DD`/`DQ` 直接注入原始机器码字节、验证 Intel SDM 指令编码与花指令反反汇编错位、手工控制流 `rel8`/`rel32` 偏移计算与 `INT 3` 软件断点原理） |
> | **前置知识** | 第 33–38 课（控制流与条件跳转）、第 60 课（Intel SDM 与机器码编码规则）、第 62–63 课（Visual Studio MASM 配置与 x86-64 ABI 互调） |
> | **资料溯源与严谨度标注** | 基于本集原视频元数据与对应核心逆向技术原理编写，原样本逐帧细节与偏移请对照原视频；本文 Windows Visual Studio / MASM（`ml64.exe`）工程与原始字节注入代码严格对照 Microsoft MASM 与 Intel SDM 官方规范编写，Linux 等价对照实验源码、机器码反汇编、花指令错位实测以及 GDB 15 单步与 `INT 3` 陷阱快照均在 Linux x86-64（GCC 13.3 + GNU Binutils 2.42 + GDB 15）环境下本地实测采集。 |

## 本节学习目标

完成本课学习与实操复现后，你应当能够独立做到以下 5 点：

1. **打通“助记符汇编 ↔ 原始机器码字节”的最后一道墙**：熟练运用 MASM 的 `DB` / `DW` / `DD` / `DQ`（及 Linux GAS 的 `.byte` / `.2byte` / `.4byte` / `.8byte`）在代码段直接注入任意原始机器码字节，亲手验证第 60 课从 Intel SDM 查表手算出的指令编码。
2. **彻底看穿反反汇编花指令（Disassembly Desynchronization）的底层骗局**：亲手用 `db 0EBh, 01h, 0E8h` 构造一段能骗过线性扫描反汇编器（如 `objdump -d`）但 CPU 却能精准越过垃圾字节执行的演示函数，并用调试器单步拆穿其伪装。
3. **手算并验证控制流跳转偏移（`rel8`）与 RIP 相对寻址偏移（`rel32`）**：掌握跳转目标公式 `Target = Next_RIP + SignedOffset`，能手工验证循环中的正向 `jge` 偏移与负向补码 `jmp` 回跳字节，以及只读数据段的 RIP 相对寻址机器码。
4. **理解 `INT 3`（`0xCC`）软件断点的硬件陷阱（Trap）机制**：清楚手写 `db 0CCh` 在调试器中触发 `STATUS_BREAKPOINT` / `SIGTRAP` 时 `RIP` 为何已经指向下一条指令，并与调试器“临时覆写首字节为 `0xCC` → 命中后回退 `RIP-1` 并恢复原字节”的工作原理建立直接关联。
5. **搭建面向 CMU Binary Bomb Lab 的“30 秒微型汇编验证沙箱”**：在进入第 65 课实战拆弹之前，学会遇到任何疑惑的陌生指令或诡异字节流时，立刻写进 `.asm` / `.s` 沙箱跑进调试器，用实测数据一锤定音。

## 核心英文术语对照表

| 英文术语 | 中文含义 | 本课核心理解 |
| :--- | :--- | :--- |
| **`DB` / `DW` / `DD` / `DQ`** | 定义字节 / 字 / 双字 / 四字（MASM） | MASM 数据发射伪指令，分别写入 1 / 2 / 4 / 8 字节原始数据；放在 `.CODE` 段中即可直接充当手写机器码 |
| **`.byte` / `.quad` (GAS)** | 原始字节 / 八字节伪指令（Linux GAS） | GNU 汇编器中与 MASM `DB` / `DQ` 严格对应的伪指令，常配合 `0x` 十六进制字面量使用 |
| **Raw Machine Code** | 原始机器码字节流 | 不经过汇编器助记符翻译、直接按字节排布供 CPU 取指解码执行的十六进制序列（Shellcode 与二进制 Patch 的本质） |
| **Disassembly Desynchronization** | 反汇编错位（反反汇编花指令） | 在不可达位置插入不完整操作码字节（如孤立的 `0xE8`），诱使线性扫描反汇编器吞掉后续真实指令字节的经典混淆手法 |
| **Linear Sweep Disassembler** | 线性扫描反汇编器 | 如 `objdump -d`，从段首到段尾机械按序解码每一条指令，不追踪跳转目标，极易被花指令欺骗 |
| **Recursive Traversal Disassembler** | 递归下降反汇编器 | 如 IDA Pro / Ghidra 的主力分析引擎，沿 `JMP`/`CALL`/`Jcc` 真实控制流路径解码，能识破大多数简单花指令 |
| **`INT 3` (`0xCC`)** | 3 号调试陷阱指令（软件断点） | 单字节机器码 `0xCC`，执行后触发 Trap 异常暂停程序把控制权交给调试器，且 CPU 保存的 `RIP` 指向其后一条指令 |
| **`rel8` / `rel32`** | 8 位 / 32 位有符号相对偏移 | 短跳（`-128..+127` 字节）与近跳/RIP 相对寻址编码的核心字段，永远以**下一条指令地址（`Next_RIP`）**为基准相加 |
| **Two's Complement** | 二进制补码 | 负向跳转偏移（如循环回跳 `-14` 编码为 `0xF2`）的计算机表示法，速算公式为 `0x100 - \|offset\|`（8 位） |
| **RIP-Relative Addressing** | RIP 相对寻址 | x86-64 核心特性（`[rip + rel32]`），指令通过距当前 `RIP` 的相对距离访问全局/只读数据，使程序天然支持 ASLR/PIE 随机化加载 |
| **`.CONST` / `.rodata`** | 只读数据节 | 存放字符串常量、跳转表等只读数据的内存段（页权限为 `R--`，不可写、不可执行） |
| **DEP / NX (No-Execute)** | 数据执行保护 / 不可执行位 | 现代操作系统安全机制，若把 `DB` 机器码误写在 `.DATA` 段而非 `.CODE` 段并尝试跳过去执行，CPU 会立即触发访问违例崩溃 |

---

## 一、为什么要直接往代码段写原始字节（`DB`）？

在前面两课（第 62–63 课）里，我们已经能在 Visual Studio 中用 MASM（`ml64.exe`）编写规整的函数、管理 16 字节栈对齐并与 C 代码双向互调。那么到了系列收官篇（Part 3），为什么 OST2 课程还要专门教我们用 `DB` 伪指令往 `.CODE` 段里直接塞“赤裸裸的十六进制字节”呢？

答案直指逆向工程最底层的心法：**在 CPU 眼里，内存中根本没有“助记符”，只有连续的字节流；汇编器（`ml64.exe` / `as`）仅仅是一个把助记符翻译成字节流的翻译官！**

在真实逆向与安全研究中，至少有 **4 个场景** 逼着你必须会直接操纵原始机器码字节：
1. **验证自己读 Intel SDM 手算的机器码是否正确**：第 60 课刚学完 `REX + Opcode + ModR/M + SIB + Disp/Imm`，把你手算出的 `48 01 C8` 写成 `db 48h, 01h, 0C8h` 塞进 Visual Studio，按 `Alt+8` 打开反汇编视图——如果 VS 真把它解码成了 `add rax, rcx`，恭喜你，你对底层编码的理解已经达到硬件级精确！
2. **测试反汇编器与调试器如何处理奇特字节/花指令**：恶意软件作者常在关键逻辑里埋垃圾字节欺骗反汇编器，只有亲手构造一次 `db 0EBh, 01h, 0E8h`，你才能彻底看透线性扫描与真实 CPU 执行流的差异。
3. **二进制修补（Binary Patching）与 Shellcode 调试**：修补条件跳转（例如把 `75` `JNZ` 改成 `74` `JZ`，或者把 5 字节 `E8 xx xx xx xx` 覆盖为 5 个 `90` `NOP`）时，你改动的正是字节；想在 Visual Studio 调试器里安全单步分析一段提取出来的 Shellcode 字节数组时，最快的做法就是把它写成 `db ...` 放进 `.CODE` 段直接 `F11` 单步！
4. **精准埋设手工软件断点 `db 0CCh`（`INT 3`）**：当某些代码被动态生成或你想让程序跑到特定位置无条件断进调试器时，插入单字节 `0xCC` 是最硬核的底层开关。

下面这张实验闭环流程图，展示了如何把第 60 课的 **Intel SDM 手册**、第 62–64 课的 **手写汇编沙箱** 与 **反汇编/调试器验证** 融合成一套终极逆向利器：

```mermaid
flowchart LR
    Doubt["逆向遇到陌生指令或诡异字节流"] --> SDM["1. 查 Intel SDM Volume 2 核对 Opcode 与语义"]
    SDM --> Sandbox["2. 写入 VS .asm (DB 或助记符) / Linux .s 沙箱"]
    Sandbox --> Build["3. 汇编与链接生成可执行测试程序"]
    Build --> Disasm["4. 反汇编视图验收 (VS Alt+8 或 objdump -d -M intel)"]
    Disasm --> Debug["5. 调试器单步 (F11 / gdb si) 实测寄存器与标志位"]
    Debug --> Confirm["6. 100% 确认真实硬件行为并回到主样本继续逆向"]
```

### MASM vs GNU `as` 原始字节伪指令与小端序陷阱对照

不同汇编器写原始字节的语法略有差别，但它们最终写入 `.obj`/`.o` 的二进制字节分毫不差：

| 写入宽度 | MASM (`ml64.exe`) 语法 | GNU `as` (Linux `.s`) 语法 | 写入字节数 | 小端序（Little-Endian）注意事项 |
| :--- | :--- | :--- | :---: | :--- |
| **1 字节** | `db 48h, 0B8h, 0CCh` | `.byte 0x48, 0xb8, 0xcc` | 1 B / 项 | **按书写从左到右逐字节原样落盘**，不受字节序颠倒影响！ |
| **2 字节** | `dw 1234h` | `.2byte 0x1234`（或 `.word`） | 2 B / 项 | 内存实际落盘为 **`34 12`**（低字节在前！） |
| **4 字节** | `dd 12345678h` | `.4byte 0x12345678`（或 `.long`） | 4 B / 项 | 内存实际落盘为 **`78 56 34 12`** |
| **8 字节** | `dq 1122334455667788h` | `.8byte 0x1122334455667788`（或 `.quad`） | 8 B / 项 | 内存实际落盘为 **`88 77 66 55 44 33 22 11`** |
| **零结尾字符串** | `db "Hello", 0` | `.asciz "Hello"` | 长度 + 1 B | ASCII 字符按顺序逐字节排放，末尾补 `0x00` |

看一眼下面这张 **ASCII 字节落盘对照图**，瞬间理解为什么注入一条 10 字节的 `mov rax, 0x1122334455667788` 时，既可以全部用 `db` 按小端顺序拆开写，也可以用 `db` 写操作码 + `dq` 写 64 位立即数：

```text
  指令语义: mov rax, 0x1122334455667788
  Intel SDM 编码: REX.W (48) + Opcode (B8+0 = B8) + 64位小端立即数 (io)

  写法 A (全用 DB 逐字节显式写出):
    db 48h, 0B8h, 88h, 77h, 66h, 55h, 44h, 33h, 22h, 11h

  写法 B (操作码用 DB + 立即数用 DQ 让汇编器自动按小端序翻转):
    db 48h, 0B8h
    dq 1122334455667788h

  两者在内存中生成的 10 个字节完全一模一样:
  偏移:   +0    +1    +2    +3    +4    +5    +6    +7    +8    +9
        +----+----+----+----+----+----+----+----+----+----+
  字节: | 48 | B8 | 88 | 77 | 66 | 55 | 44 | 33 | 22 | 11 |
        +----+----+----+----+----+----+----+----+----+----+
         REX   OP  <-------- 小端序 64 位立即数 io -------->
```

---

## 二、核心实操（一）：在 Visual Studio MASM 中注入原始字节、花指令与手写控制流

下面这套完整的 Windows Visual Studio x64 工程（`main.c` + `raw_bytes.asm`）把 Part 3 的五大精华技巧全部浓缩进了 5 个短小精悍的外部汇编函数里，你可以直接放进上一课建好的 Visual Studio MASM 项目中编译并按 `Alt+8`（Disassembly View）单步体验！

### 1. C 驱动测试程序（`main.c`）

```c
#include <stdio.h>
#include <stdint.h>

/* 声明全部 5 个位于 raw_bytes.asm 中的手写汇编/原始字节函数 */
extern uint64_t    raw_calc(uint64_t x);
extern int64_t     desync_demo(int64_t x);
extern int64_t     sum_array_loop(const int64_t *arr, int64_t n);
extern const char *get_secret_banner(void);
extern int64_t     manual_trap_demo(int64_t x);

int main(void) {
    /* [1] 纯 DB 字节拼接实现的 mov rax, imm64 + add rax, rcx + ret */
    uint64_t r1 = raw_calc(0x100);
    printf("[1] raw_calc(0x100)        = 0x%016llx\n", (unsigned long long)r1);

    /* [2] 包含 0xE8 垃圾字节的反反汇编错位演示：实际执行 x*3 + 5 */
    int64_t r2 = desync_demo(10);
    printf("[2] desync_demo(10)        = %lld (0x%llx)\n",
           (long long)r2, (unsigned long long)r2);

    /* [3] 手写控制流循环求和：用于核对 rel8 正/负相对跳转偏移 */
    int64_t nums[5] = {10, 20, 30, 40, 50};
    int64_t r3 = sum_array_loop(nums, 5);
    printf("[3] sum_array_loop(nums,5) = %lld (0x%llx)\n",
           (long long)r3, (unsigned long long)r3);

    /* [4] RIP 相对寻址返回 .CONST 段只读字符串 */
    printf("[4] get_secret_banner()    = \"%s\"\n", get_secret_banner());

    /*
     * [5] 手工 INT 3 (0xCC) 断点测试：
     *     仅在连接调试器（Visual Studio F5 / GDB）时取消下面注释运行！
     *     脱离调试器直接运行会触发 STATUS_BREAKPOINT / SIGTRAP 导致进程中止。
     */
    /* printf("[5] manual_trap_demo(100)  = %lld\n", (long long)manual_trap_demo(100)); */
    return 0;
}
```

### 2. Windows x64 MASM 源码（`raw_bytes.asm`，Intel 语法）

仔细阅读每一处机器码推导注释——特别是 `raw_calc` 与 `desync_demo` 里 Windows x64（第 1 参数在 `RCX`）与 Linux System V（第 1 参数在 `RDI`）在 `ModR/M` / `SIB` 字节上的那 1 字节差异！

```asm
; =============================================================================
; 文件: raw_bytes.asm  (适用于 Visual Studio x64 + MASM ml64.exe)
; 语法: Intel 语法 (DEST, SRC)
; =============================================================================

.CONST                                  ; 只读数据段 (.rdata)，安全存放常量字符串
secret_msg db "OST2-Arch1001-RIP-Relative-OK", 0

.CODE                                   ; 可执行代码段 (.text)

; -----------------------------------------------------------------------------
; [1] uint64_t raw_calc(uint64_t x)   (Windows x64: x 在 RCX)
;     不写任何助记符，纯用 DB 注入手算机器码！
;     - mov rax, 1122334455667788h -> 48 B8 88 77 66 55 44 33 22 11
;     - add rax, rcx               -> 48 01 C8
;         编码核对: 48(REX.W) + 01(ADD r/m64, r64) + C8(Mod=11, Reg=001 RCX, R/M=000 RAX)
;     - ret                        -> C3
; -----------------------------------------------------------------------------
PUBLIC raw_calc
raw_calc PROC
    db 48h, 0B8h, 88h, 77h, 66h, 55h, 44h, 33h, 22h, 11h
    db 48h, 01h, 0C8h                   ; 注意: 十六进制 C8 字母开头必写前导 0 -> 0C8h!
    db 0C3h
raw_calc ENDP

; -----------------------------------------------------------------------------
; [2] int64_t desync_demo(int64_t x)  (Windows x64: x 在 RCX)
;     经典反反汇编花指令测试：用短跳 EB 01 精准跨过 1 字节孤立的 E8 (CALL 操作码)
;     真实执行流: lea rax, [rcx + rcx*2] (48 8D 04 49) -> add rax, 5 -> ret
; -----------------------------------------------------------------------------
PUBLIC desync_demo
desync_demo PROC
    db 0EBh, 01h                        ; jmp short +1 (直接跳到下面 lea 的首字节!)
    db 0E8h                             ; 假 CALL 操作码垃圾字节! CPU 永远不会执行它!
    lea  rax, [rcx + rcx*2]             ; rax = x * 3  (机器码: 48 8D 04 49)
    add  rax, 5                         ; rax = x * 3 + 5 (机器码: 48 83 C0 05)
    ret                                 ; 返回 35 (0x23)
desync_demo ENDP

; -----------------------------------------------------------------------------
; [3] int64_t sum_array_loop(const int64_t *arr, int64_t n)
;     Windows x64: RCX = arr, RDX = n
;     全部使用易失寄存器 (RAX, RCX, RDX, R8)，无需保存非易失寄存器！
; -----------------------------------------------------------------------------
PUBLIC sum_array_loop
sum_array_loop PROC
    xor  rax, rax                       ; sum = 0 (3 字节: 48 31 C0)
    xor  r8,  r8                        ; i   = 0 (3 字节: 4D 31 C0)
loop_head:                              ; MASM 过程内普通标签默认是函数局部标签
    cmp  r8,  rdx                       ; 计算 i - n 并更新标志位 (SF/OF/ZF)
    jge  loop_done                      ; 若 i >= n (有符号: SF == OF) 则跳出循环
    add  rax, qword ptr [rcx + r8*8]    ; sum += arr[i] (SIB 比例寻址: Scale=8)
    inc  r8                             ; i++
    jmp  loop_head                      ; 无条件短回跳 (负补码 rel8)
loop_done:
    ret
sum_array_loop ENDP

; -----------------------------------------------------------------------------
; [4] const char *get_secret_banner(void)
;     在 64 位 MASM 中，对标签执行 LEA 会自动生成 RIP 相对寻址 (48 8D 05 rel32)
; -----------------------------------------------------------------------------
PUBLIC get_secret_banner
get_secret_banner PROC
    lea  rax, secret_msg                ; 汇编器自动编码为 lea rax, [rip + disp32]
    ret
get_secret_banner ENDP

; -----------------------------------------------------------------------------
; [5] int64_t manual_trap_demo(int64_t x)  (Windows x64: x 在 RCX)
;     演示在代码中手工埋入单字节 INT 3 软件断点 (0xCC)
; -----------------------------------------------------------------------------
PUBLIC manual_trap_demo
manual_trap_demo PROC
    mov  rax, rcx                       ; rax = x
    db   0CCh                           ; 手工软件断点 INT 3! 在 VS 调试器中直接暂停!
    add  rax, 42                        ; 按 F5 继续后无缝执行: rax += 42
    ret
manual_trap_demo ENDP

END
```

### 3. 一图拆穿花指令：`desync_demo` 的线性反汇编错位 vs CPU 真实执行流

为什么在 `desync_demo` 中仅仅插入了一个字节 `0xE8`，就能把线性扫描反汇编器（如 `objdump -d`）甚至部分老旧调试器“骗得团团转”？看下面这张 **字节级对齐对比图**，一秒豁然开朗：

```text
  内存真实字节流 (共 12 字节，以 Linux System V 版为例，Windows 版仅把 7F 换为 49):
  偏移:  +0    +1    +2    +3    +4    +5    +6    +7    +8    +9   +10   +11
       +----+----+----+----+----+----+----+----+----+----+----+----+
  字节: | EB | 01 | E8 | 48 | 8D | 04 | 7F | 48 | 83 | C0 | 05 | C3 |
       +----+----+----+----+----+----+----+----+----+----+----+----+

  ==============================================================================
  [视角 A] 线性扫描反汇编器 (objdump -d) 的错误解码 —— 机械从左到右按序切块:
  ==============================================================================
  +0..+1 : EB 01           --> jmp  +3        (只解码，不顺着跳转路径走!)
  +2..+6 : E8 48 8D 04 7F  --> call +0x7F048D48 (致命错位! 把 0xE8 当成 5 字节 CALL，
                                                 强行吞掉了真实 lea 的全部 4 个字节!!)
  +7..+10: 48 83 C0 05     --> add  rax, 5    (恰好在 +7 处重新对齐恢复正常!)
  +11    : C3              --> ret

  ==============================================================================
  [视角 B] 真实 CPU 硬件取指执行流 (RIP 精准跃迁) —— 毫无波澜、100% 精准执行:
  ==============================================================================
  Step 1 : RIP = +0, 读取 EB 01 (Next_RIP = +2), 计算目标 = (+2) + (+1) = +3!
           >>> 直接跳过 +2 处的垃圾字节 0xE8! <<<
  Step 2 : RIP = +3, 读取 48 8D 04 7F --> lea rax, [rdi + rdi*2]  (rax = 10 * 3 = 30)
  Step 3 : RIP = +7, 读取 48 83 C0 05 --> add rax, 5               (rax = 30 + 5 = 35)
  Step 4 : RIP = +11, 读取 C3         --> ret                      (返回 35!)
```

你看明白这其中的魔术了吗？x86-64 是 **变长指令集（1 到 15 字节不定长）**——这正是花指令得以存在的物理温床！只要一个 1 字节的 `0xE8`（`CALL rel32`，需要后跟 4 字节偏移）把后面的真实指令边界吃掉，线性反汇编器就会把你真正的业务逻辑（`lea rax, [rdi + rdi*2]`）彻底“隐身”在一堆荒谬的假 `call 0x7f449f97` 里！

---

## 三、核心实操（二）：Linux x86-64 全量本地实测——机器码解码、花指令错位与 `rel8`/`INT 3` 验收

现在，我们把上面完全等价的 5 个函数移植到 Linux x86-64（System V AMD64 ABI + GNU `as` `.intel_syntax noprefix`），在本地用 GCC 13.3 编译，然后把生成的可执行文件喂给 **`objdump -d -M intel`** 和 **`GDB 15`**，亲眼见证每一个字节、每一次错位和每一次陷阱触发！

### 1. Linux GAS 等价源码（`raw_bytes64.s`，Intel 语法）

C 驱动文件 `main64.c` 与上一节 `main.c` 完全一致；汇编文件仅需把第 1/2 参数寄存器从 `RCX`/`RDX` 适配为 `RDI`/`RSI`（注意 `raw_calc` 中的 `add rax, rdi` 机器码对应变为 `48 01 F8`！）：

```asm
    .intel_syntax noprefix

    .section .rodata
secret_msg:
    .asciz "OST2-Arch1001-RIP-Relative-OK"

    .text
    .globl raw_calc
    .globl desync_demo
    .globl sum_array_loop
    .globl get_secret_banner
    .globl manual_trap_demo

# [1] 纯手工机器码字节注入 (等价于 MASM 的 DB)
#     movabs rax, 0x1122334455667788 ; 48 b8 88 77 66 55 44 33 22 11
#     add    rax, rdi                ; 48 01 f8 (Mod=11, Reg=111 RDI, R/M=000 RAX)
#     ret                            ; c3
raw_calc:
    .byte 0x48, 0xb8, 0x88, 0x77, 0x66, 0x55, 0x44, 0x33, 0x22, 0x11
    .byte 0x48, 0x01, 0xf8
    .byte 0xc3

# [2] 花指令反反汇编错位测试
desync_demo:
    .byte 0xeb, 0x01                # jmp short +1，越过下一字节 0xE8
    .byte 0xe8                      # 孤立垃圾字节，诱骗线性扫描反汇编器吞掉后 4 字节
    lea  rax, [rdi + rdi*2]         # 真实机器码: 48 8d 04 7f
    add  rax, 5                     # 真实机器码: 48 83 c0 05
    ret                             # 真实机器码: c3

# [3] 手写控制流循环 (rdi = arr, rsi = n)
sum_array_loop:
    xor  rax, rax                   # sum = 0
    xor  rcx, rcx                   # i   = 0
.Lloop_head:
    cmp  rcx, rsi                   # 比较 i - n
    jge  .Lloop_done                # i >= n 则跳出循环 (前向正 rel8)
    add  rax, [rdi + rcx*8]         # sum += arr[i]
    inc  rcx                        # i++
    jmp  .Lloop_head                # 无条件回跳 (后向负补码 rel8)
.Lloop_done:
    ret

# [4] RIP 相对寻址 (GAS 中需显式写 [rip + symbol]，而 MASM 写 symbol 自动相对寻址)
get_secret_banner:
    lea  rax, [rip + secret_msg]
    ret

# [5] 手工埋设软件断点 INT 3 (0xCC)
manual_trap_demo:
    mov  rax, rdi
    .byte 0xcc                      # INT 3 软件断点
    add  rax, 42
    ret

    .section .note.GNU-stack,"",@progbits
```

### 2. 编译、运行与 `objdump -d -M intel` 震撼实测

```bash
gcc -g -O0 -no-pie main64.c raw_bytes64.s -o demo64
./demo64
objdump -d -M intel demo64
```

**程序真实运行输出（四个函数全部一次跑出精确预期值！）：**

```text
[1] raw_calc(0x100)        = 0x1122334455667888
[2] desync_demo(10)        = 35 (0x23)
[3] sum_array_loop(nums,5) = 150 (0x96)
[4] get_secret_banner()    = "OST2-Arch1001-RIP-Relative-OK"
```

**`objdump -d -M intel demo64` 真实反汇编截取（请盯紧 `desync_demo`、`sum_array_loop` 与 `get_secret_banner`！）：**

```asm
000000000040123a <raw_calc>:
  40123a: 48 b8 88 77 66 55 44    movabs rax,0x1122334455667788   ; 纯 .byte 完美还原为 movabs！
  401241: 33 22 11
  401244: 48 01 f8                add    rax,rdi                  ; 纯 .byte 完美还原为 add rax, rdi！
  401247: c3                      ret

0000000000401248 <desync_demo>:
  401248: eb 01                   jmp    40124b <desync_demo+0x3> ; 跳进下面 call 指令的正中间！
  40124a: e8 48 8d 04 7f          call   7f449f97 <_end+0x7f045f6f> ; <--- objdump 彻底上当受骗！
  40124f: 48 83 c0 05             add    rax,0x5
  401253: c3                      ret

0000000000401254 <sum_array_loop>:
  401254: 48 31 c0                xor    rax,rax
  401257: 48 31 c9                xor    rcx,rcx
  40125a: 48 39 f1                cmp    rcx,rsi
  40125d: 7d 09                   jge    401268 <sum_array_loop+0x14> ; <--- 验算 rel8 = +0x09！
  40125f: 48 03 04 cf             add    rax,QWORD PTR [rdi+rcx*8]
  401263: 48 ff c1                inc    rcx
  401266: eb f2                   jmp    40125a <sum_array_loop+0x6>  ; <--- 验算 rel8 = 0xF2 (-14)！
  401268: c3                      ret

0000000000401269 <get_secret_banner>:
  401269: 48 8d 05 43 0e 00 00    lea    rax,[rip+0xe43]          # 4020b3 <secret_msg>
  401270: c3                      ret

0000000000401271 <manual_trap_demo>:
  401271: 48 89 f8                mov    rax,rdi
  401274: cc                      int3
  401275: 48 83 c0 2a             add    rax,0x2a
  401279: c3                      ret
```

### 3. 逐字节手工验算：`rel8` 正/负偏移与 `rel32` RIP 相对寻址（100% 严丝合缝！）

把上面真实 `objdump` 吐出的地址和字节直接拿来手工验算，公式只有一条：**`Target_Addr = Next_RIP + Signed(rel)`**！

1. **前向条件跳转 `40125d: 7d 09`（`jge 401268`）**：
   - 指令起始 `0x40125d`，长度 2 字节 → 下一条指令 **`Next_RIP = 0x40125f`**；
   - 偏移字节 `0x09`（最高位为 0，正数 `+9`）；
   - 目标地址 = `0x40125f + 0x09` = **`0x401268`**（正好是 `ret`！）✅
2. **后向循环回跳 `401266: eb f2`（`jmp 40125a`）**：
   - 指令起始 `0x401266`，长度 2 字节 → 下一条指令 **`Next_RIP = 0x401268`**；
   - 偏移字节 `0xF2`（最高位为 1，8 位有符号补码负数：`0xF2 - 0x100 = -14 = -0x0E`）；
   - 目标地址 = `0x401268 - 0x0E` = **`0x40125a`**（正好回到 `cmp rcx, rsi`！）✅
3. **RIP 相对寻址 `401269: 48 8d 05 43 0e 00 00`（`lea rax, [rip+0xe43]`）**：
   - 指令起始 `0x401269`，长度 7 字节 → 下一条指令 **`Next_RIP = 0x401270`**；
   - 末尾 4 字节小端序 `43 0e 00 00` 读作 32 位有符号整数 **`+0x00000e43`**；
   - 目标地址 = `0x401270 + 0x0e43` = **`0x4020b3`**（与 `objdump` 右侧注释 `# 4020b3 <secret_msg>` 一比特不差！）✅

### 4. GDB 15 真实单步实测：拆穿花指令假象 + 捕捉手工 `INT 3`（`0xCC`）

看看在 GDB 15 里先停在 `desync_demo` 入口、再执行单步 `si`，以及直接调用 `manual_trap_demo(100)` 触发 `0xCC` 的真实快照：

```text
--- [1] 停在 desync_demo 入口 (此时连 GDB 顺着 0x40124a 反汇编都被假 call 骗了!) ---
=> 0x401248 <desync_demo>:    jmp    0x40124b <desync_demo+3>
   0x40124a <desync_demo+2>:  call   0x7f449f97               <-- 幻象！
   0x40124f <desync_demo+7>:  add    rax,0x5
   0x401253 <desync_demo+11>: ret

--- [2] 执行 1 次 si，RIP 精准跃过 0x40124a 的 0xE8，落到 0x40124b ---
(gdb) si
=> 0x40124b <desync_demo+3>:  lea    rax,[rdi+rdi*2]          <-- 隐藏的真指令瞬间现出原形!!
   0x40124f <desync_demo+7>:  add    rax,0x5
   0x401253 <desync_demo+11>: ret
rdi = 0xa (10)

--- [3] 再执行 2 次 si，依次完成 x*3 与 +5 ---
(gdb) si  ; 执行 lea rax,[rdi+rdi*2] -> rax = 0x1e (30)
(gdb) si  ; 执行 add rax, 5          -> rax = 0x23 (35)
=> 0x401253 <desync_demo+11>: ret
rax = 0x23 (35)

--- [4] 调用 manual_trap_demo(100) 撞上我们手写的 .byte 0xcc (INT 3) ---
Program received signal SIGTRAP, Trace/breakpoint trap.
   0x401274 <manual_trap_demo+3>: int3
=> 0x401275 <manual_trap_demo+4>: add    rax,0x2a             <-- 关键细节! RIP 已指向 int3 下一条指令!
   0x401279 <manual_trap_demo+8>: ret
rip = 0x401275 <manual_trap_demo+4>
rax = 0x64 (100)
```

> [!TIP]
> **逆向视角衔接（1）：从 `0x401275` 彻底看透所有调试器“软件断点”的底层黑科技！**
> 盯住上面快照第 `[4]` 步里的 **`rip = 0x401275`**！`int3` 自身位于 `0x401274`，但 CPU 捕获异常暂停程序时，`RIP` 已经推进到了 **`0x401275`**——因为 Intel SDM 将 `INT 3` 定义为 **Trap（陷阱）异常**而非 Fault（故障）异常！
> 这正好解释了 **Visual Studio、x64dbg、WinDbg 和 GDB 实现普通软件断点（`F9` / `b`）的全部内部步骤**：
> 1. 你在地址 `A` 下断点时，调试器悄悄备份 `A` 处的原始 1 字节，然后把内存里地址 `A` 改写成 **`0xCC`**（`INT 3`）；
> 2. CPU 执行到 `A` 时撞上 `0xCC`，抛出陷阱异常并将 `RIP` 停在 **`A + 1`**；
> 3. 调试器接管后，先核对 `A` 是不是自己埋的断点——如果是，它就把 **`RIP` 悄悄减 1 回调到 `A`**，再把备份的原始字节写回 `A`，因此你在界面上看到的永远是“稳稳停在原指令处，仿佛 `0xCC` 从没存在过”！
> 4. 反之，如果程序自己原本就硬编码了 `db 0CCh`（例如反调试检测或微软 Debug 填充区），调试器发现断点表里没有记录，就不会回退 `RIP`，直接暴露出真正的 `int3` 陷阱！

---

## 四、承上启下：用“手写汇编沙箱”为第 65 课 CMU Binary Bomb Lab 热身

写完第 62–64 课的 *Writing Assembly in Visual Studio* 三部曲后，下一课（第 65 课）我们将正式开启 OST2 Architecture 1001 乃至全世界计算机底层教学史上的终极毕业实战——**CMU Binary Bomb Lab（卡内基梅隆大学二进制拆弹实验）**！

你可能好奇：Binary Bomb 是让我们“读汇编拆炸弹”，学这三节“写汇编”到底有什么立竿见影的用处？

**用处巨大！** 当你在拆 Bomb Phase 2–6 时，一定会频繁遇到令人拿不准细节的编译器骚操作，比如：
- 一串连环 `lea eax, [rdx + rdx*4]` 配 `sar eax, 31` 配 `shr`（编译器用乘法/移位替代有符号除法）；
- `test eax, eax` 后接 `js` / `jle` / `cmovg` 对边界负数（如 `0x80000000`）的符号判断；
- 复杂结构体链表或递归函数里的栈帧回溯。

有了第 62–64 课掌握的技能，你可以随时在 **30 秒内打开你的 Visual Studio `.asm`（或 Linux `.s`）沙箱**：把 Bomb 里那 5 行让你犹豫不决的汇编指令（甚至直接把十六进制字节用 `DB`）原样抄进来，喂进一组测试输入，按 `F11` / `si` 亲眼盯着 `RAX` 和 `RFLAGS` 跑一遍——**不需要盲猜，让真实的 CPU 当你的权威裁判！**

> [!TIP]
> **逆向视角衔接（2）：顺手掌握逆向实战中最常用的“单字节 Patch 速查表”**
> 理解了 `DB` 原始字节和 `rel8` 后，你在二进制分析（合法授权的 CTF、拆弹实验、漏洞 PoC 调试）中如果需要在内存或副本文件里临时修改控制流，下面这几个最经典的单字节机器码值得烂熟于心：
> - **`90`（`NOP`）**：空操作，用来抹平不需要的指令（如把 5 字节 `call explode_bomb` 覆盖成 `90 90 90 90 90`——当然，正规拆弹靠解出正确密码，绝不作弊，但理解 Patch 原理对日后动态调试绕过反调试检测至关重要！）；
> - **`74` (`JE`/`JZ`) ↔ `75` (`JNE`/`JNZ`)**：翻转条件判断，仅差最低 1 个比特（`0x74 ^ 0x01 = 0x75`）；
> - **`EB <rel8>`**：无条件短跳（2 字节），强行跳过一段障碍代码；
> - **`C3`（`RET`）**：在函数首字节直接写入 `0xC3`（或 `31 C0 C3` 即 `xor eax, eax; ret`），让某个反调试检查函数直接返回 `0`！

---

## 五、常见坑点与避坑指南

> [!WARNING]
> **手写原始字节（`DB`）与控制流的 4 个高危翻车点**
> 1. **MASM 十六进制以字母 `A–F` 开头漏写前导 `0`**：
>    在 MASM 中写 `db CCh`、`db B8h`、`db EBh` 会立刻报错 `error A2006: undefined symbol`，因为 MASM 解析器看到字母开头会以为这是一个变量/标签名！**铁律：凡是以 `A–F` 开头的 MASM 十六进制数必须前置 `0`，写作 `0CCh`、`0B8h`、`0EBh`！**（而 Linux GAS 用 `0x` 前缀 `0xcc`、`0xb8` 则天然免疫此坑。）
> 2. **把 `DB` 机器码误写进 `.DATA` / `.CONST` 段导致 DEP/NX 崩溃**：
>    现代 64 位 Windows 与 Linux 默认开启硬件级 **DEP / NX（不可执行数据页）**。如果你把 `db 48h, 0B8h, ...` 误写在 `.DATA` 段里然后尝试 `call` 它，CPU 取指瞬间就会触发页保护异常（Windows `0xC0000005` / Linux `SIGSEGV`）！原始机器码必须放在 **`.CODE`（`.text`）** 段，或显式通过 `VirtualAlloc(..., PAGE_EXECUTE_READWRITE)` / `mprotect(..., PROT_READ | PROT_EXEC)` 申请可执行内存。
> 3. **把手工 `db 0CCh`（`INT 3`）遗留在正常执行路径里**：
>    在调试器下运行遇到 `0xCC` 会优雅暂停；但只要你把编译好的 `.exe` 脱离 Visual Studio 双击运行（或 Linux 终端直接 `./demo`），系统找不到附加的调试器接盘，会当场抛出未处理异常（Windows `0x80000003 STATUS_BREAKPOINT` / Linux `Trace/breakpoint trap (core dumped)`）导致程序直接崩溃退出！
> 4. **误信线性扫描反汇编器的静态输出，忽略控制流目标地址**：
>    如我们在 `desync_demo` 中亲眼验证的，看到 `jmp 0x40124b` 的目标地址**落在下一条指令 `0x40124a` 的中间**时，请立刻拉响警报！这几乎 100% 是反反汇编花指令特征！在 IDA Pro 中只需把光标移到 `0x40124a` 按 **`U`**（Undefine 取消定义），再移到真实目标 `0x40124b` 按 **`C`**（Code 强制按代码解码），即可秒破花指令！

---

## 课后动手小练习

### 练习 1：纯手工计算 `rel8` 跳转字节（正向与负向补码实战）

假设一段 x86-64 汇编代码被加载到以下虚拟地址，请根据指令地址与长度，**纯手工算出**两处空白 `??` 应填入的 1 字节十六进制 `rel8` 偏移量：

```text
0x401500:  48 31 c0          xor  rax, rax      ; 长度 3 字节
0x401503:  48 85 c9          test rcx, rcx      ; 长度 3 字节  <-- 循环入口 loop_start
0x401506:  74 ??             jz   loop_end      ; 长度 2 字节  [空位 1]
0x401508:  48 01 c8          add  rax, rcx      ; 长度 3 字节
0x40150b:  48 ff c9          dec  rcx           ; 长度 3 字节
0x40150e:  eb ??             jmp  loop_start    ; 长度 2 字节  [空位 2]
0x401510:  c3                ret                ; 长度 1 字节  <-- 出口 loop_end
```

<details><summary>点击查看参考答案与解析</summary>

牢记相对跳转唯一铁律：**`rel8 = Target_Addr - Next_RIP`**（基准永远是**下一条指令的首地址**，不是当前指令地址！）。

1. **[空位 1] `0x401506: 74 ??`（`jz loop_end`）**：
   - 本条指令起始 `0x401506`，长度 2 字节 → **`Next_RIP = 0x401508`**；
   - 目标 `loop_end = 0x401510`；
   - `rel8 = 0x401510 - 0x401508 = +0x08`；
   - 因此 `[空位 1]` 应填 **`08`**（完整机器码 `74 08`）。
2. **[空位 2] `0x40150e: eb ??`（`jmp loop_start`）**：
   - 本条指令起始 `0x40150e`，长度 2 字节 → **`Next_RIP = 0x401510`**；
   - 目标 `loop_start = 0x401503`；
   - `rel8 = 0x401503 - 0x401510 = -0x0D`（十进制 `-13`）；
   - 求 8 位二进制补码：`0x100 - 0x0D = 0xF3`（或把 `0x0D = 0000_1101` 按位取反得 `1111_0010` 再加 1 得 `1111_0011 = 0xF3`）；
   - 因此 `[空位 2]` 应填 **`f3`**（完整机器码 `eb f3`）。

</details>

---

### 练习 2：手工花指令拆解——从原始字节流中找出真正执行的指令！

你在分析一个可疑样本时，线性扫描反汇编器输出了下面这串令人费解的代码：

```text
0x402000:  eb 02             jmp    0x402004
0x402002:  66 0f b8          (bad)
0x402005:  2a 00             sub    al, BYTE PTR [rax]
0x402007:  00 00             add    BYTE PTR [rax], al
0x402009:  c3                ret
```

你切换到 Hex View（十六进制内存视图），看到从 `0x402000` 开始的连续 10 个真实字节是：
`EB 02 66 0F B8 2A 00 00 00 C3`

请**完全不借助反汇编器**，手动模拟 CPU 的 `RIP` 执行流：
1. 哪些字节是永远不会被执行的“垃圾花指令”？
2. CPU 真正执行的指令是什么？这个函数最终会在 `RAX` 中返回什么十进制数？

<details><summary>点击查看参考答案与解析</summary>

1. **跟踪 `RIP` 跳过花指令**：
   - `0x402000`: 读取 `EB 02`（2 字节短跳，`Next_RIP = 0x402002`）；
   - 目标地址 = `0x402002 + 0x02 = 0x402004`；
   - 因此位于 `0x402002` 和 `0x402003` 的 2 个字节 **`66 0F`** 是永远不会被执行的**垃圾花指令**！（`66` 是 16 位操作数覆盖前缀，`0F` 是两字节扩展操作码前缀，线性反汇编器看见 `66 0F` 就往后狂吃字节，把真正指令的首字节 `B8` 给吃掉了！）
2. **从真实目标 `0x402004` 重新解码剩余字节 `B8 2A 00 00 00 C3`**：
   - `B8 2A 00 00 00`：对照第 60 课 Intel SDM 编码表，`B8+ rd id`（`rd = 0` 即 `EAX`）是 **`mov eax, 0x0000002A`**（注意小端序 `2A 00 00 00` = `0x2A` = 十进制 **`42`**，且写入 32 位 `EAX` 自动零扩展清零 `RAX` 高 32 位！）；
   - `C3`：**`ret`**。
3. **结论**：这个函数真正执行的就是最简单的 `mov eax, 42; ret`，最终在 `RAX` 中返回十进制 **`42`**！

</details>

---

### 练习 3：MASM `DB` 编码与双平台 ABI 移植实验

请将下面这个 C 函数分别用 **纯 `DB`（MASM）** 与 **纯 `.byte`（Linux GAS）** 编码出来（不写任何助记符），并本地编译运行验证（输入 `5` 应返回 `6`）：

```c
uint32_t add_one(uint32_t x) {
    return x + 1;
}
```

- 已知 Intel SDM 提示：
  - `89 /r`：`MOV r/m32, r32`（Op/En = `MR`，`Reg` 为源，`R/M` 为目的；3 位寄存器编号：`EAX=000`, `ECX=001`, `EDI=111`）
  - `83 /0 ib`：`ADD r/m32, imm8`（Op/En = `MI`，`/0` 表示 `ModR/M.Reg = 000`）
  - `C3`：`RET`

<details><summary>点击查看参考答案与解析</summary>

1. **公共部分：将 `EAX` 加 1 并返回**：
   - `add eax, 1` → Opcode `83`，`ModR/M`: `Mod=11`（寄存器），`Reg=000`（`/0` 表示 `ADD`），`R/M=000`（`EAX`）→ `11_000_000 = 0xC0`，`imm8 = 0x01` → 机器码 **`83 C0 01`**；
   - `ret` → 机器码 **`C3`**。
2. **平台差异部分：把第 1 参数搬入 `EAX`**：
   - **Windows x64（MASM `ml64.exe`）**：第 1 参数在 **`ECX`（`001`）** → `mov eax, ecx`：
     - Opcode `89`，`ModR/M`: `Mod=11`, `Reg=001 (ECX)`, `R/M=000 (EAX)` → `11_001_000 = 0xC8` → 机器码 **`89 C8`**！
     - 完整 MASM 写法：
       ```asm
       .CODE
       PUBLIC add_one
       add_one PROC
           db 89h, 0C8h       ; mov eax, ecx
           db 83h, 0C0h, 01h  ; add eax, 1
           db 0C3h            ; ret
       add_one ENDP
       END
       ```
   - **Linux System V AMD64（GAS）**：第 1 参数在 **`EDI`（`111`）** → `mov eax, edi`：
     - Opcode `89`，`ModR/M`: `Mod=11`, `Reg=111 (EDI)`, `R/M=000 (EAX)` → `11_111_000 = 0xF8` → 机器码 **`89 F8`**！
     - 完整 GAS 写法：
       ```asm
           .text
           .globl add_one
       add_one:
           .byte 0x89, 0xf8       # mov eax, edi
           .byte 0x83, 0xc0, 0x01 # add eax, 1
           .byte 0xc3             # ret
           .section .note.GNU-stack,"",@progbits
       ```
   - *进阶优化彩蛋*：如果用 `lea eax, [rcx + 1]`（`8D 41 01`）或 `lea eax, [rdi + 1]`（`8D 47 01`），仅需 **4 字节**（含 `C3`）就能一行搞定搬运 + 加 1，且不修改任何标志位！

</details>

<!-- NEXT_STEP_NAV_START -->
---

> ⬅️ 上一课：[在 Visual Studio 中手写 x86-64 汇编（中）](./63-writing-assembly-in-visual-studio-part-2-architecture-1001.md) ｜ 📖 [本课目录](./README.md) ｜ ➡️ 下一课：[逆向终极试炼场——CMU Binary Bomb Lab 拆弹实验室全览与实战导引](./65-cmu-binary-bomb-lab-intro-architecture-1001-x86-64-assembl.md)
