# Bomb Lab 第五关完整复盘：查表加密逆推、栈缓冲区剖析与动静联合验证（2013 Day2 P3: Intro to REing Software - Phase 5 Walkthrough）

> 📍 **当前位置**：[首页](../../README.md) › [🧭 通关向导](../../LEARNING-PATH.md) › [阶段 4](../README.md) › [4.4 经典软件逆向方法论（OST 2013）](./README.md) › 第 18 / 24 课

> | 项目 | 内容 |
> | :--- | :--- |
> | **所属阶段** | [阶段 4：系统化静态/动态分析 + Windows PE/x64dbg 过渡 + 刷题通关](../README.md) |
> | **所属课程** | [4.4 OST — Intro Reverse Engineering Software](./README.md)（第 18 / 24 课） |
> | **原视频 / 课程直达链接** | [2013 Day2 P3: Intro to REing Software - Phase 5 Walkthrough（YouTube 原视频，22:14）](https://www.youtube.com/watch?v=rCEDMvWI8Wk&list=PLUFkSN0XLZ-nXcDG89jS9iqKBnNHmz7Qw&index=18) ｜ [OST 课程播放列表](http://bit.ly/1bkY6T4) |
> | **时长 / 章节范围** | 22:14（Day 2 第 3 部分：Bomb Lab Phase 5 全流程静态拆解、栈帧剖析、脚本逆推与动态验证） |
> | **前置知识** | 第 14 课《Debugging》、第 17 课《Phase 5 Introduction》、x86/x86-64 函数调用约定、SIB 变址寻址与 GDB 基础 |
> | **资料溯源与严谨度标注** | 基于本集原视频元数据与对应核心逆向技术原理编写，原样本逐帧细节与偏移请对照原视频；本文采用完全原创、无害且可本地复现的等价教学程序 `phase5_walkthrough_lab.c` 完整演示 OST Phase 5 的静态拆解与动态验证流程，文中所有 32 位 x86 / 64 位 x86-64 反汇编、`.rodata` 转储、Python 求解脚本与 GDB 调试输出均在 Ubuntu 24.04（GCC 13.3 + GDB）环境下实测验证 |

> [!NOTE]
> **经典 32 位与现代 64 位对照提示**：OpenSecurityTraining 2013 原课基于 **32 位 x86**（`EAX/ESP/EBP`、`cdecl` 栈传参、无栈金丝雀）与经典 IDA Pro 界面逐行演示 `phase_5` 拆弹全过程。本教材不仅完整复现 32 位经典反汇编分析现场，同时给出开启 **64 位 PIE（RIP 相对寻址）** 与 **Stack Canary（栈金丝雀）** 的现代 Linux x86-64 实测对比，以及 **Python 自动化逆推 + GDB 动静联合验证** 的完整工程实践。

## 本节学习目标

学完本课后，你将能够：

1. 将一个完整的 `phase_5` 反汇编函数按逻辑职责切分为 **5 个清晰基本块**（长度守卫、循环初始化、掩码查表循环、终结符写入与目标比对、分支收尾），逐指令还原出等价 C 源码。
2. 精确绘制 `phase_5` 的**函数栈帧与 `.rodata` 只读数据联动图**，明确本地输出缓冲区 `mapped_buf`、手动补写的 `'\0'` 以及 64 位下 **Stack Canary** 各自占据的栈帧偏移。
3. 编写具备通用性与容错能力的 **Python 逆向映射脚本**（兼容查找表存在重复字符的情形），枚举多组截然不同却同样合法的通关口令（小写、大写、数字/符号）。
4. 运用 **GDB 动静联合验证**与**“选择明文探针（Chosen-Plaintext Probe）”**技巧，在防止误触 `explode_bomb` 的前提下动态导出查找表、观测缓冲区明文生成，并理解此类代码在恶意软件分析与软件安全防御中的现实映射。

## 核心英文术语对照表

| 英文术语 | 中文含义 | 本课核心理解 |
| :--- | :--- | :--- |
| **Basic Block Partitioning** | 基本块切分 | 按跳转指令与跳转目标将线性汇编划分为高内聚逻辑块，是 Walkthrough 的第一步 |
| **Data Cross-Reference (`Xref`)** | 数据交叉引用 | 指示哪条代码指令引用了 `.rodata`/`.rdata` 中的常量表或目标字符串，静态定位核心数据的捷径 |
| **Static-Dynamic Synergy** | 动静联合分析 | 先用静态反汇编摸清骨架与常量地址，再用调试器断点即时验证假设与观测运行时缓冲区 |
| **Inverse Mapping** | 逆向映射 | 已知输出目标串与单向查找表，反向查出合法输入低 4 位索引集合的求解过程 |
| **Non-Unique Solution Space** | 非唯一解空间 | 因低 4 位掩码丢弃了高 4 位信息，同一目标串可被数万组不同的合法 ASCII 输入共同命中 |
| **Buffer Null-Termination** | 缓冲区空字符终结 | 在逐字节填充完 6 字符后显式执行 `mov BYTE PTR [ebp-0xa], 0x0`，确保其构成合法 C 字符串 |
| **Stack Canary (`__stack_chk_fail`)** | 栈金丝雀保护 | 现代编译器放在局部变量与保存寄存器之间的随机哨兵值，函数返回前校验其是否被溢出篡改 |
| **RIP-Relative Addressing** | 指令指针相对寻址 | x86-64 PIE 程序定位全局常量（如 `lea rcx, [rip+0xd92]`）的标准方式，免去运行时代码重定位 |
| **Register Liveness** | 寄存器活跃期 | 分析某寄存器（如 `EBX`/`RBX` 保存的 `input` 指针）在函数内哪些区间必须保持有效不被覆盖 |
| **Chosen-Plaintext Probe** | 选择明文探针 | 在动态调试中故意输入有序测试串（如 `"abcdef"`），直接从比对入口读出运行时变换表的逆向技巧 |
| **Out-of-Bounds Read (OOB Read)** | 越界读取 | 数组下标超出合法边界导致的非法内存读取漏洞，也是缺失掩码或终结符时最常见的安全缺陷 |

## 一、Phase 5 完整复盘路线图：五块基本块解剖策略

面对长达二三十行汇编的 `phase_5`，最忌讳从第一条指令逐字发呆到最后一条。遵循 OST 课程反复强调的 **“基本逆向算法（Basic RE Algorithm）”**，我们先把整个 `phase_5` 函数切割为 **5 个独立基本块（Basic Blocks）**，每一块只回答一个明确问题：

```mermaid
flowchart TD
    B1["块 1: 序言与入口长度守卫"] -->|"长度不等于 6"| B5A["失败汇聚块: call explode_bomb"]
    B1 -->|"长度等于 6"| B2["块 2: 循环计数器清零与表址准备"]
    B2 --> B3["块 3: 循环体 movzx + and 0xf 查表并写入栈缓冲"]
    B3 -->|"i 小于 6 回边循环"| B3
    B3 -->|"i 等于 6 跳出循环"| B4["块 4: 补写终结符 0x00 并调用 strings_not_equal"]
    B4 -->|"返回值非 0"| B5A
    B4 -->|"返回值等于 0"| B5B["块 5: 栈保护校验、恢复寄存器并安全 ret"]
```

- **块 1 问什么？**——输入需要多长？（看 `string_length` 返回值与谁 `cmp`）
- **块 2 问什么？**——循环计数器从几开始？查表基址落在 `.rodata` 的哪里？
- **块 3 问什么？**——每轮循环对字节做了什么运算、查哪张表、写到栈上什么偏移？循环几轮？
- **块 4 问什么？**——输出缓冲在哪个偏移封口（`'\0'`）？拿它去和哪个目标字符串比对？
- **块 5 问什么？**——什么返回值才不跳向 `explode_bomb`？（`test eax, eax; jne explode_bomb` 意味着 `strings_not_equal` 必须返回 `0`！）

## 二、搭建本地等价教学靶标：双架构编译与节区侦察

为了让你能够亲手从零到一完整复现 OST 第 18 课的每一个细节，我们编写一份结构与 Bomb Lab 高度同构、但查找表与目标串完全独立的教学靶标 `phase5_walkthrough_lab.c`。

这里采用了一个非常实用的单文件双编技巧：使用 `#ifndef ONLY_CORE` 隔离标准库头文件与 `main()` 入口。这样在同一台 64 位 Ubuntu 机器上，既能编译出可直接运行和 GDB 调试的 **64 位完整 ELF 程序**，也能无需安装 32 位 libc 开发包就直接编出 **32 位 x86 `.o` 目标文件**来对照 OST 2013 原课汇编！

### 1. 本地等价教学源码（`phase5_walkthrough_lab.c`）

```c
/* phase5_walkthrough_lab.c: 本地等价教学版 Bomb Lab Phase 5（查表映射通关模型） */
#ifndef ONLY_CORE
#include <stdio.h>
#include <stdlib.h>
#include <string.h>
#endif

/* 16 字节静态只读查表数组（对应 .rodata 中的查找表） */
const char lut_table[16] = "qwbhcpnriatfmeok";

/* 期望比对的 6 字符目标串 */
const char target_word[] = "cipher";

#ifdef ONLY_CORE
extern void explode_bomb(void);
#else
__attribute__((noinline))
void explode_bomb(void) {
    puts("\nBOOM!!! The bomb has blown up (simulation).");
    exit(1);
}
#endif

/* 模拟 Bomb Lab 经典的自定义字符串长度辅助函数 */
__attribute__((noinline))
int string_length(const char *s) {
    int len = 0;
    while (s[len] != '\0') {
        len++;
    }
    return len;
}

/* 模拟 Bomb Lab 经典的自定义字符串不等判定辅助函数（不等返回 1，相等返回 0） */
__attribute__((noinline))
int strings_not_equal(const char *a, const char *b) {
    if (string_length(a) != string_length(b)) {
        return 1;
    }
    while (*a != '\0') {
        if (*a != *b) {
            return 1;
        }
        a++;
        b++;
    }
    return 0;
}

/* 核心待逆向关卡：长度检查 -> 低 4 位掩码查表 -> 栈缓冲构建 -> 目标比对 */
__attribute__((noinline))
void phase_5(const char *input) {
    char mapped_buf[8];  /* 本地栈缓冲区（存 6 字符 + 1 字节 '\0'） */
    int i;

    if (string_length(input) != 6) {
        explode_bomb();
    }

    for (i = 0; i < 6; i++) {
        unsigned char idx = (unsigned char)input[i] & 0x0f;
        mapped_buf[i] = lut_table[idx];
    }
    mapped_buf[6] = '\0';

    if (strings_not_equal(mapped_buf, target_word) != 0) {
        explode_bomb();
    }
}

#ifndef ONLY_CORE
int main(int argc, char *argv[]) {
    char line[64];
    if (argc == 2) {
        strncpy(line, argv[1], sizeof(line) - 1);
        line[sizeof(line) - 1] = '\0';
    } else {
        printf("Enter Phase 5 answer: ");
        if (!fgets(line, sizeof(line), stdin)) {
            return 1;
        }
        line[strcspn(line, "\r\n")] = '\0';
    }
    phase_5(line);
    puts("Good work! On to the next...");
    return 0;
}
#endif
```

### 2. 双架构编译命令

```bash
# 1. 编译经典 32 位 x86 目标文件（无 PIC、无 Canary、保留 EBP 栈帧，还原 OST 2013 视图）
gcc -m32 -DONLY_CORE -O1 -fno-pic -fno-stack-protector -fno-omit-frame-pointer \
    -c phase5_walkthrough_lab.c -o phase5_32.o

# 2. 编译现代 64 位 x86-64 可执行文件（开启 PIE、Stack Canary 与调试信息）
gcc -O1 -fno-omit-frame-pointer -fstack-protector-strong -g \
    phase5_walkthrough_lab.c -o phase5_64

# 3. 提取 32 位与 64 位 phase_5 汇编以及 .rodata 节内容
objdump -dr -M intel --disassemble=phase_5 phase5_32.o
objdump -s -j .rodata phase5_32.o
objdump -d -M intel --disassemble=phase_5 phase5_64
```

## 三、逐基本块精读 32 位 x86 汇编：完整复现 OST 静态分析过程

现在请暂时“忘掉”上面的 C 源码，假装你只拿到了二进制文件 `phase5_32.o`。下面是从 Ubuntu 24.04（GCC 13.3）实测提取的 `phase_5` 32 位完整反汇编，我们严格按照五个基本块逐行破译：

```asm
00000082 <phase_5>:
; ==================== [块 1] 序言、保存参数与长度校验 ====================
  82: 55                    push   ebp                        ; 建立 32 位栈帧
  83: 89 e5                 mov    ebp,esp
  85: 53                    push   ebx                        ; 保存 callee-saved 寄存器 EBX 于 [ebp-0x4]
  86: 83 ec 20              sub    esp,0x20                   ; 开辟 32 字节局部栈空间（含缓冲与对齐）
  89: 8b 5d 08              mov    ebx,DWORD PTR [ebp+0x8]    ; 将 cdecl 第 1 参数 input 存入 EBX（跨 call 存活）
  8c: 53                    push   ebx                        ; 压入 string_length 参数: input
  8d: e8 fc ff ff ff        call   8e <phase_5+0xc>           ; 调用 string_length(input)
                            8e: R_386_PC32 string_length
  92: 83 c4 10              add    esp,0x10                   ; cdecl 调用者清理栈帧对齐与参数空间
  95: 83 f8 06              cmp    eax,0x6                    ; 关键守卫: string_length(input) == 6 ?
  98: 75 40                 jne    da <phase_5+0x58>          ; 不等于 6 -> 跳向偏移 0xda 触发 explode_bomb

; ==================== [块 2] 循环变量初始化 ====================
  9a: b8 00 00 00 00        mov    eax,0x0                    ; 循环索引 i = 0（使用 EAX 计数）

; ==================== [块 3] 掩码查表与栈缓冲区填充循环 ====================
  9f: 0f b6 14 03           movzx  edx,BYTE PTR [ebx+eax*1]   ; 读入 1 字节 input[i]，零扩展到 EDX
  a3: 83 e2 0f              and    edx,0xf                    ; 截取低 4 位: idx = input[i] & 0x0f (范围 0..15)
  a6: 0f b6 92 00 00 00 00  movzx  edx,BYTE PTR [edx+0x0]     ; 查表: edx = lut_table[idx]（关键只读表引用！）
                            a9: R_386_32 lut_table
  ad: 88 54 05 f0           mov    BYTE PTR [ebp+eax*1-0x10],dl ; 写入栈缓冲: mapped_buf[i] = dl（基址 ebp-0x10）
  b1: 83 c0 01              add    eax,0x1                    ; i++
  b4: 83 f8 06              cmp    eax,0x6                    ; i == 6 ?
  b7: 75 e6                 jne    9f <phase_5+0x1d>          ; 若 i != 6，向后跳回 0x9f 继续循环（回边！）

; ==================== [块 4] 补写终结符与目标串比对 ====================
  b9: c6 45 f6 00           mov    BYTE PTR [ebp-0xa],0x0     ; -0x10 + 6 = -0x0a -> mapped_buf[6] = '\0'！
  bd: 83 ec 08              sub    esp,0x8                    ; 16 字节栈对齐填充
  c0: 68 00 00 00 00        push   0x0                        ; cdecl 从右向左压栈：第 2 参数 target_word
                            c1: R_386_32 target_word
  c5: 8d 45 f0              lea    eax,[ebp-0x10]             ; 计算栈缓冲首地址 &mapped_buf[0]
  c8: 50                    push   eax                        ; 压入第 1 参数 mapped_buf
  c9: e8 fc ff ff ff        call   ca <phase_5+0x48>          ; 调用 strings_not_equal(mapped_buf, target_word)
                            ca: R_386_PC32 strings_not_equal
  ce: 83 c4 10              add    esp,0x10                   ; 调用者平栈
  d1: 85 c0                 test   eax,eax                    ; 检查返回值是否为 0（0 代表两字符串完全一致）
  d3: 75 0c                 jne    e1 <phase_5+0x5f>          ; 非 0 -> 跳向偏移 0xe1 触发 explode_bomb

; ==================== [块 5] 正常返回与失败汇聚块 ====================
  d5: 8b 5d fc              mov    ebx,DWORD PTR [ebp-0x4]    ; 恢复调用者的 EBX
  d8: c9                    leave                             ; 等价 mov esp, ebp; pop ebp
  d9: c3                    ret                               ; 拆弹成功，返回 main！

  da: e8 fc ff ff ff        call   db <phase_5+0x59>          ; 长度校验失败汇聚点
                            db: R_386_PC32 explode_bomb
  df: eb b9                 jmp    9a <phase_5+0x18>          ; 编译器未知 explode_bomb 不返回，生成回跳（死代码）
  e1: e8 fc ff ff ff        call   e2 <phase_5+0x60>          ; 字符串比对失败汇聚点
                            e2: R_386_PC32 explode_bomb
  e6: eb ed                 jmp    d5 <phase_5+0x53>
```

### 静态跟踪 `.rodata` 数据交叉引用

沿着指令 `0xa6`（`lut_table`）与 `0xc0`（`target_word`）的交叉引用进入 `.rodata` 只读数据节，看到实测原始字节如下：

```text
Contents of section .rodata:
 0000 63697068 65720000 71776268 63706e72  cipher..qwbhcpnr
 0010 69617466 6d656f6b                    iatfmeok
```

立刻提取出全部两件核心情报：
1. `target_word`（偏移 `0x00`）：`"cipher"`（末尾带 `0x00` 终结符，外加 1 字节对齐填充）。
2. `lut_table`（偏移 `0x08`）：16 字节纯字符表 `"qwbhcpnriatfmeok"`。

### 32 位 `phase_5` 栈帧布局与 `.rodata` 联动图

许多初学者在看到 `mov BYTE PTR [ebp+eax*1-0x10], dl` 和 `mov BYTE PTR [ebp-0xa], 0x0` 时，常常算不清 `-0x10` 与 `-0xa` 究竟是什么关系。记住十六进制减法：**`-0x10 + 0x6 = -0x0a`**！画成如下栈帧图立刻一目了然：

```text
高地址 (Higher Addresses)
+--------------------------------------------------+
| [ebp + 0x08]  实参 char *input（已转存至 EBX）      |
| [ebp + 0x04]  返回地址 (Return EIP -> main)        |
+--------------------------------------------------+ <--- EBP
| [ebp - 0x04]  Saved EBX（被调用者保存寄存器）        |
| [ebp - 0x08]  编译器栈对齐填充 (Padding)            |
+--------------------------------------------------+
| [ebp - 0x09]  mapped_buf[7] (未使用)              |
| [ebp - 0x0a]  mapped_buf[6] = 0x00 ('\0' 终结符!) | <--- mov BYTE PTR [ebp-0xa], 0x0
| [ebp - 0x0b]  mapped_buf[5] = lut[input[5] & 0xf]|
| [ebp - 0x0c]  mapped_buf[4] = lut[input[4] & 0xf]|
| [ebp - 0x0d]  mapped_buf[3] = lut[input[3] & 0xf]|
| [ebp - 0x0e]  mapped_buf[2] = lut[input[2] & 0xf]|
| [ebp - 0x0f]  mapped_buf[1] = lut[input[1] & 0xf]|
| [ebp - 0x10]  mapped_buf[0] = lut[input[0] & 0xf]| <--- lea eax, [ebp-0x10] 传给 strings_not_equal
+--------------------------------------------------+
| [ebp - 0x24]  局部临时栈空间与调用对齐区            | <--- ESP (低地址)
+--------------------------------------------------+
```

> [!TIP]
> **逆向视角衔接（IDA Pro / Ghidra 实操习惯）**：在 IDA Pro 中读完上面这段汇编，只需做三个快捷键动作就能把反汇编整理得像源码一样清爽：① 在 `[ebp-0x10]` 变量上按 `N` 重命名为 `mapped_buf`；② 双击 `lut_table` 进入 `.rodata` 按 `*` 设为 `char[16]` 数组并重命名；③ 在 `cmp eax, 6` 与 `and edx, 0xf` 旁边按 `;` 写上单行语义注释。哪怕几天后再回看工程，也能 3 秒恢复全部上下文。

## 四、现代 64 位 x86-64 对照、Python 自动化逆推与 GDB 动静联合验证

### 1. 现代 64 位 x86-64（PIE + Stack Canary）实测汇编对照

接着看同一份 C 代码在现代 Linux x86-64 下默认开启安全加固编译出的 `phase_5` 汇编，重点注意**四处现代特征变化**：

```asm
00000000000012b9 <phase_5>:
    12b9: f3 0f 1e fa             endbr64                              ; [现代特征1] Intel CET 间接跳转保护
    12bd: 55                      push   rbp
    12be: 48 89 e5                mov    rbp,rsp
    12c1: 53                      push   rbx                           ; 保存 RBX 于 [rbp-0x8]
    12c2: 48 83 ec 18             sub    rsp,0x18
    12c6: 48 89 fb                mov    rbx,rdi                       ; System V AMD64: 第 1 参数 input 在 RDI
    12c9: 64 48 8b 04 25 28 00 00 00  mov rax,QWORD PTR fs:0x28        ; [现代特征2] 读取线程级随机 Stack Canary
    12d2: 48 89 45 e8             mov    QWORD PTR [rbp-0x18],rax      ; 将 Canary 埋设在 mapped_buf 与 saved RBX 之间！
    12d6: 31 c0                   xor    eax,eax                       ; 擦除寄存器中的 Canary 副本防止泄露
    12d8: e8 4a ff ff ff          call   1227 <string_length>          ; RDI 仍为 input，直接调用 string_length
    12dd: 83 f8 06                cmp    eax,0x6
    12e0: 75 52                   jne    1334 <phase_5+0x7b>           ; 长度不为 6 -> explode_bomb
    12e2: b8 00 00 00 00          mov    eax,0x0                       ; i = 0
    12e7: 48 8d 0d 92 0d 00 00    lea    rcx,[rip+0xd92]               ; [现代特征3] RIP 相对寻址拿到 lut_table (0x2080)
    12ee: 0f b6 14 03             movzx  edx,BYTE PTR [rbx+rax*1]      ; 读 input[i]
    12f2: 83 e2 0f                and    edx,0xf                       ; idx = input[i] & 0x0f
    12f5: 0f b6 14 11             movzx  edx,BYTE PTR [rcx+rdx*1]      ; 查表 lut_table[idx]
    12f9: 88 54 05 e0             mov    BYTE PTR [rbp+rax*1-0x20],dl  ; 写入 mapped_buf[i] (基址 rbp-0x20)
    12fd: 48 83 c0 01             add    rax,0x1
    1301: 48 83 f8 06             cmp    rax,0x6
    1305: 75 e7                   jne    12ee <phase_5+0x35>
    1307: c6 45 e6 00             mov    BYTE PTR [rbp-0x1a],0x0       ; -0x20 + 6 = -0x1a -> mapped_buf[6] = '\0'
    130b: 48 8d 7d e0             lea    rdi,[rbp-0x20]                ; RDI = mapped_buf (第 1 参数)
    130f: 48 8d 35 5a 0d 00 00    lea    rsi,[rip+0xd5a]               ; RSI = target_word (0x2070, 第 2 参数)
    1316: e8 2f ff ff ff          call   124a <strings_not_equal>
    131b: 85 c0                   test   eax,eax
    131d: 75 1a                   jne    1339 <phase_5+0x80>           ; 不相等 -> explode_bomb
    131f: 48 8b 45 e8             mov    rax,QWORD PTR [rbp-0x18]      ; [现代特征4] 取出栈上埋设的 Canary
    1323: 64 48 2b 04 25 28 00 00 00  sub rax,QWORD PTR fs:0x28        ; 与线程基准值相减比对（常见也用 xor）
    132c: 75 10                   jne    133e <phase_5+0x85>           ; 被篡改则跳转 __stack_chk_fail 立即终止进程
    132e: 48 8b 5d f8             mov    rbx,QWORD PTR [rbp-0x8]       ; 恢复 RBX
    1332: c9                      leave
    1333: c3                      ret
    1334: e8 d0 fe ff ff          call   1209 <explode_bomb>
    1339: e8 cb fe ff ff          call   1209 <explode_bomb>
    133e: e8 8d fd ff ff          call   10d0 <__stack_chk_fail@plt>
```

> [!TIP]
> **逆向视角衔接（一眼过滤编译器噪声）**：现代 Linux x86-64 二进制中，只要函数包含局部字符数组（如 `char mapped_buf[8]`），GCC 就会自动插入 `fs:0x28` 的 **Stack Canary** 读写代码（Windows MSVC 对应 `__security_cookie` 与 `@__security_check_cookie@4`）。逆向分析业务逻辑时，请直接把这几条指令折叠为“编译器自动生成的栈溢出保护哨兵”，切勿误以为它是密码算法里的神秘密钥！同时留意它的位置：`mapped_buf` 位于 `[rbp-0x20 .. rbp-0x19]`，Canary 紧贴着它埋在 `[rbp-0x18 .. rbp-0x11]`，刚好卡在缓冲区与 `[rbp-0x8]`（保存的 `rbx`）/ `[rbp+0x8]`（返回地址）之间，这正是栈溢出防御最经典的内存布局。

### 2. Python 自动化逆推脚本（完整枚举多解并反向校验）

与其对着 ASCII 表逐个手算，不如写一段 35 行的通用 Python 脚本 `solve_phase5.py`，一举算出所有合法的纯小写解、大写解以及全部可见 ASCII 解空间：

```python
#!/usr/bin/env python3
"""Phase 5 查表逆推脚本：从静态提取的 16 字节表与目标串反推所有可打印合法口令"""

LUT = "qwbhcpnriatfmeok"   # 从 .rodata 静态/动态提取的 16 字节查表数组
TARGET = "cipher"          # strings_not_equal 比对的 6 字符目标串

# 1. 对目标串每个字符，收集它在 LUT 中出现的所有合法索引（兼容可能含重复字符的表）
target_nibbles = []
for ch in TARGET:
    indices = [i for i, c in enumerate(LUT) if c == ch]
    if not indices:
        raise ValueError(f"目标字符 {ch!r} 不在查找表中！")
    target_nibbles.append(indices)

print("[*] 目标字符 -> 所需低 4 位索引:")
for ch, idxs in zip(TARGET, target_nibbles):
    print(f"    '{ch}' -> {[hex(i) for i in idxs]}")

# 2. 对每个位置枚举可打印 ASCII (0x21..0x7e，排除空格) 中满足低 4 位条件的候选字符
per_pos_printable = []
per_pos_lower = []
for idxs in target_nibbles:
    allowed = set(idxs)
    cands_all = [chr(b) for b in range(0x21, 0x7f) if (b & 0x0f) in allowed]
    cands_low = [chr(b) for b in range(ord("a"), ord("z") + 1) if (b & 0x0f) in allowed]
    per_pos_printable.append(cands_all)
    per_pos_lower.append(cands_low)

print("\n[*] 各位置候选字符集合:")
total_printable = 1
total_lower = 1
for pos, (c_all, c_low) in enumerate(zip(per_pos_printable, per_pos_lower)):
    total_printable *= len(c_all)
    total_lower *= len(c_low)
    print(f"    位置 {pos} (目标 '{TARGET[pos]}'): 小写={''.join(c_low)} | 全部可见ASCII={''.join(c_all)}")

print(f"\n[*] 仅小写字母合法解总数: {total_lower}")
print(f"[*] 全部可见 ASCII 合法解总数: {total_printable}")

# 3. 输出代表性多解，并做正向回算校验
sample_answers = [
    "".join(c[0] for c in per_pos_lower),                 # 字典序最小纯小写解
    "".join(c[-1] for c in per_pos_lower),                # 字典序最大纯小写解
    "".join(c[0].upper() for c in per_pos_lower),         # 对应大写解（同低 4 位）
    "".join(c[1] for c in per_pos_printable),             # 数字/符号区解（0x30-0x3f）
]
print("\n[*] 代表性合法口令与正向映射验证:")
for ans in sample_answers:
    mapped = "".join(LUT[ord(ch) & 0x0f] for ch in ans)
    print(f"    输入 '{ans}' -> 低4位 {[hex(ord(c)&0xf) for c in ans]} -> 查表 '{mapped}' (匹配: {mapped == TARGET})")
```

实测运行 `python3 solve_phase5.py` 输出如下：

```text
[*] 目标字符 -> 所需低 4 位索引:
    'c' -> ['0x4']
    'i' -> ['0x8']
    'p' -> ['0x5']
    'h' -> ['0x3']
    'e' -> ['0xd']
    'r' -> ['0x7']

[*] 各位置候选字符集合:
    位置 0 (目标 'c'): 小写=dt | 全部可见ASCII=$4DTdt
    位置 1 (目标 'i'): 小写=hx | 全部可见ASCII=(8HXhx
    位置 2 (目标 'p'): 小写=eu | 全部可见ASCII=%5EUeu
    位置 3 (目标 'h'): 小写=cs | 全部可见ASCII=#3CScs
    位置 4 (目标 'e'): 小写=m | 全部可见ASCII=-=M]m}
    位置 5 (目标 'r'): 小写=gw | 全部可见ASCII='7GWgw

[*] 仅小写字母合法解总数: 32
[*] 全部可见 ASCII 合法解总数: 46656

[*] 代表性合法口令与正向映射验证:
    输入 'dhecmg' -> 低4位 ['0x4', '0x8', '0x5', '0x3', '0xd', '0x7'] -> 查表 'cipher' (匹配: True)
    输入 'txusmw' -> 低4位 ['0x4', '0x8', '0x5', '0x3', '0xd', '0x7'] -> 查表 'cipher' (匹配: True)
    输入 'DHECMG' -> 低4位 ['0x4', '0x8', '0x5', '0x3', '0xd', '0x7'] -> 查表 'cipher' (匹配: True)
    输入 '4853=7' -> 低4位 ['0x4', '0x8', '0x5', '0x3', '0xd', '0x7'] -> 查表 'cipher' (匹配: True)
```

把这四组风格迥异的口令依次喂给编译好的 `./phase5_64` 验证，全部绿灯通关：

```bash
$ ./phase5_64 dhecmg
Good work! On to the next...
$ ./phase5_64 txusmw
Good work! On to the next...
$ ./phase5_64 DHECMG
Good work! On to the next...
$ ./phase5_64 '4853=7'
Good work! On to the next...
```

### 3. GDB 动静联合验证与“选择明文探针”实战

在真实逆向或拆弹过程中，养成**先在调试器中设好 `explode_bomb` 保护断点、再观察核心比对点内存状态**的习惯至关重要。

#### 场景 A：动态验证合法解 `"dhecmg"` 的全过程

```bash
gdb -q -batch \
  -ex "set disassembly-flavor intel" \
  -ex "b explode_bomb" \
  -ex "b phase_5" \
  -ex "b strings_not_equal" \
  -ex "run dhecmg" \
  -ex "x/s \$rdi" \
  -ex "x/16cb &lut_table" \
  -ex "x/s &target_word" \
  -ex "continue" \
  -ex "x/s \$rdi" \
  -ex "x/s \$rsi" \
  -ex "x/8xb \$rdi" \
  -ex "continue" \
  ./phase5_64
```

实测调试输出（清晰展示从输入 `"dhecmg"` 到栈缓冲生成 `"cipher\0"` 的精确内存快照）：

```text
Breakpoint 1 at 0x1209: file phase5_walkthrough_lab.c, line 18.
Breakpoint 2 at 0x12b9: file phase5_walkthrough_lab.c, line 52.
Breakpoint 3 at 0x124a: file phase5_walkthrough_lab.c, line 36.

Breakpoint 2, phase_5 (input=input@entry=0x7fffffffca40 "dhecmg") at phase5_walkthrough_lab.c:52
0x7fffffffca40: "dhecmg"
0x555555556080 <lut_table>:     113 'q' 119 'w' 98 'b'  104 'h' 99 'c'  112 'p' 110 'n' 114 'r'
0x555555556088 <lut_table+8>:   105 'i' 97 'a'  116 't' 102 'f' 109 'm' 101 'e' 111 'o' 107 'k'
0x555555556070 <target_word>:   "cipher"

Breakpoint 3, strings_not_equal (a=a@entry=0x7fffffffca10 "cipher", b=b@entry=0x555555556070 <target_word> "cipher")
0x7fffffffca10: "cipher"
0x555555556070 <target_word>:   "cipher"
0x7fffffffca10: 0x63 0x69 0x70 0x68 0x65 0x72 0x00 0x00
Good work! On to the next...
[Inferior 1 exited normally]
```

#### 场景 B：错误输入保护截停 + “选择明文探针（Chosen-Plaintext Probe）”

假设你在分析一个更复杂的混淆样本时，查表数组是在运行时动态解密生成的，静态下根本看不出明文表内容。此时可以故意传入有序测试输入 `"abcdef"`（其低 4 位恰好是连续的 `1, 2, 3, 4, 5, 6`！），同时挂上 `b strings_not_equal` 与 `b explode_bomb`：

```bash
gdb -q -batch \
  -ex "set disassembly-flavor intel" \
  -ex "b explode_bomb" \
  -ex "b strings_not_equal" \
  -ex "run abcdef" \
  -ex "x/s \$rdi" \
  -ex "x/s \$rsi" \
  -ex "continue" \
  -ex "bt 3" \
  ./phase5_64
```

实测输出如下：

```text
Breakpoint 2, strings_not_equal (a=a@entry=0x7fffffffd600 "wbhcpn", b=b@entry=0x555555556070 <target_word> "cipher")
0x7fffffffd600: "wbhcpn"
0x555555556070 <target_word>: "cipher"

Breakpoint 1, explode_bomb () at phase5_walkthrough_lab.c:18
#0  explode_bomb () at phase5_walkthrough_lab.c:18
#1  0x000055555555533e in phase_5 (input=input@entry=0x7fffffffd630 "abcdef") at phase5_walkthrough_lab.c:67
#2  0x00005555555553b1 in main (argc=<optimized out>, argv=<optimized out>) at phase5_walkthrough_lab.c:84
```

看到了吗？只用一次运行，在命中 `strings_not_equal` 的瞬间：
- `$rdi` 直接吐出了 `lut_table[1..6] == "wbhcpn"`（再试 `"ghijkl"` 获取 `lut_table[7..12]`，以及满足 6 字符定长要求的 `"mnopaa"`——其低 4 位为 `0xd, 0xe, 0xf, 0x0, 0x1, 0x1`——一次补齐剩余的 `lut_table[13..15]` 与 `lut_table[0]`，即可无痛导出整张运行时动态表！）；
- `$rsi` 直接暴露了目标串 `"cipher"`；
- 随后即使放行，也在 `explode_bomb` 入口被安全截停，并经 `bt 3` 清晰看到调用栈源自 `phase_5` 内的比对失败分支！

## 五、从 Bomb Lab 查表机制到真实软件逆向与安全防御视角

打通 Phase 5 之后，请跳出教学靶场，从**资深逆向分析师**和**蓝队软件安全工程师**的双重视角重新审视这短短几十行代码：

1. **恶意软件分析中的魔改编码与字符串去混淆**
   - 现实中的恶意代码（尤其是木马配置解码器与 C2 通信模块）极少把域名或命令明文留在 `.rdata` 里，而是高频采用**自定义字母表 Base64/Base32、单字节查表替换（Substitution Box）或低位掩码混淆**。
   - 你的静态定位套路与 Phase 5 完全一致：在 IDA/Ghidra 中搜索包含 `and reg, 0xf`/`0x3f` 或 `shr` 配合 `.rdata` 数组引用的紧凑循环，把表 dump 出来写 20 行 Python 就能批量自动化解码整个样本家族的全部配置字符串。
2. **软件安全防御：三个缺一不可的边界守卫**
   - 回看 `phase_5`，它之所以内存安全，全靠三道边界防线环环相扣：
     - **防线 1（输入定长守卫）**：进入循环前强制 `string_length(input) == 6`，避免循环写入超过 `char mapped_buf[8]` 的栈缓冲区；
     - **防线 2（下标位掩码守卫）**：`input[i] & 0x0f` 从比特层面将下标死锁在 `0..15`，彻底消除有符号 `char` 负数下标引发的 `.rodata` 越界读（OOB Read）；
     - **防线 3（显式 NUL 终结 + 栈金丝雀）**：`mapped_buf[6] = '\0'` 防止 `strings_not_equal` 继续向高地址越界扫描栈内存（进而避免泄露紧邻的 Stack Canary 或旧帧指针！），而编译器生成的 **Stack Canary** 则在底层兜底防御任何潜在栈溢出篡改返回地址。
   - 在代码审计中，只要这三道防线缺失任意一道，往往就是高危内存安全缺陷的起点。

> [!WARNING]
> **实战 Walkthrough 高频排错坑点**：
> 1. **64 位 PIE 偏移切忌直接当绝对地址下断**：从 `objdump -d` 看到的 `0x12b9` 只是 PIE 相对偏移，运行起来后操作系统会叠加加载基址（如 GDB 禁用 ASLR 时常见为 `0x555555554000`，故实测 `lut_table` 在 `0x555555556080`）。在 GDB 中请直接用符号名 `b phase_5` 或在程序 `starti` 后用 `info proc mappings` 确认运行基址。
> 2. **警惕查找表存在重复字符导致脚本漏解**：在编写自动化逆推脚本时，切勿简单写 `LUT.index(ch)`（它只返回第一个下标）。务必像本文 `solve_phase5.py` 一样使用列表推导式 `[i for i, c in enumerate(LUT) if c == ch]` 收集**所有**匹配槽位，避免在遇到非双射表时漏掉唯一可打印解或漏算解空间。
> 3. **GDB 查看栈缓冲注意停靠时机**：如果在循环内部或 `mov BYTE PTR [rbp-0x1a], 0x0` 之前就执行 `x/s $rbp-0x20`，由于末尾尚未补写 `'\0'`，GDB 会一直向高地址打印栈上的残留垃圾字节。此时应改用定长命令 `x/6cb $rbp-0x20`，或等运行到 `strings_not_equal` 入口后再用 `x/s $rdi`。

## 课后动手小练习

### 练习 1：根据 64 位反汇编手算栈偏移关系

回看本文第四节 64 位 `phase_5` 实测反汇编中的以下四条关键指令：

```asm
mov    QWORD PTR [rbp-0x18],rax       ; 存放 Stack Canary (8 字节)
mov    BYTE PTR [rbp+rax*1-0x20],dl   ; 写入 mapped_buf[i]
mov    BYTE PTR [rbp-0x1a],0x0        ; 写入终结符 '\0'
mov    rbx,QWORD PTR [rbp-0x8]        ; 恢复 Saved RBX (8 字节)
```

请回答：
1. `mapped_buf` 在栈上共占用了多少字节空间（含末尾未使用的对齐字节）？
2. 如果因为程序员粗心，把循环条件错写成了 `for (i = 0; i < 10; i++)`，程序在函数返回前最先会触发哪个安全机制？为什么不会直接劫持 `ret`？

<details><summary>点击查看参考答案与解析</summary>

1. **占用空间计算**：`mapped_buf[0]` 位于 `rbp - 0x20`，而紧邻其高地址的 Stack Canary 始于 `rbp - 0x18`。两者之差为 `0x20 - 0x18 = 0x8`，即恰好为声明的 **`8` 字节**（其中 `rbp-0x20` 到 `rbp-0x1b` 存放 6 个映射字符，`rbp-0x1a` 存放 `'\0'`，`rbp-0x19` 为第 8 个未使用字节）。
2. **越界写入触发的保护**：当 `i = 8` 和 `i = 9` 时，写入地址落在 `rbp - 0x18` 和 `rbp - 0x17`，**直接覆写了 Stack Canary 的最低 2 个字节**！在函数执行 `ret` 之前，`131f`–`132c` 处的校验指令 `sub rax, QWORD PTR fs:0x28; jne __stack_chk_fail` 会立即察觉 Canary 值不匹配，强制调用 `__stack_chk_fail@plt` 终止进程（报 `*** stack smashing detected ***`），从而阻止任何后续对保存的 `RBX`、`RBP` 或返回地址的利用。

</details>

### 练习 2：利用“选择明文探针”倒推未知查表

假设你在动态调试一个加壳/动态解密的 Phase 5 变体时，还没来得及 dump 内存，就用 GDB 在 `strings_not_equal` 入口做了两次测试：
- 输入 `"abcdef"` 时，测得 `$rdi` 为 `"mnbvcx"`，`$rsi`（目标串）为 `"vbxmnc"`；
- 你已知该关卡只用到低 4 位掩码 `and reg, 0xf` 且输入要求长度为 6。

无需继续查找剩余 10 个表项，请直接给出一个**必定能通过比对**的 6 字符小写口令！

<details><summary>点击查看参考答案与解析</summary>

- **解题思路**：直接利用已知映射关系做置换！
  输入 `"abcdef"` 的每个字符都唯一映射到了 `"mnbvcx"` 中的对应字母，而目标串 `"vbxmnc"` 的 6 个字母恰好**全部出自** `"mnbvcx"`！
  - `'a'` $\rightarrow$ `'m'`
  - `'b'` $\rightarrow$ `'n'`
  - `'c'` $\rightarrow$ `'b'`
  - `'d'` $\rightarrow$ `'v'`
  - `'e'` $\rightarrow$ `'c'`
  - `'f'` $\rightarrow$ `'x'`
- **按目标串 `"vbxmnc"` 逐位反向查回**：
  - `'v'` $\leftarrow$ `'d'`
  - `'b'` $\leftarrow$ `'c'`
  - `'x'` $\leftarrow$ `'f'`
  - `'m'` $\leftarrow$ `'a'`
  - `'n'` $\leftarrow$ `'b'`
  - `'c'` $\leftarrow$ `'e'`
- **答案**：输入 **`"dcfabe"`**（以及任何与其低 4 位完全相同的 6 字符串，如 `"DCFABE"` 或 `"tcfqre"` 等）必定精确映射出 `"vbxmnc"` 并通关！这正是“选择明文探针”在逆向分析中的惊人威力。

</details>

### 练习 3：改造脚本处理“含重复字符的查找表”

修改本文的 `solve_phase5.py`，将查找表改为含重复字符的新表 `LUT = "qwbhcpnriatfceok"`（注意下标 `4` 和下标 `12` 都是 `'c'`），目标串仍为 `"cipher"`。请计算：仅考虑小写英文字母 `a`–`z` 时，合法通关口令总数会从 `32` 变为多少？

<details><summary>点击查看参考答案与解析</summary>

- **原表情况**：位置 0 需要目标字符 `'c'`，原表仅下标 `0x4` 是 `'c'`，对应小写字母为 `'d'`（`0x64`）与 `'t'`（`0x74`），共 **2 个**候选，总解数 $= 2 \times 2 \times 2 \times 2 \times 1 \times 2 = 32$。
- **新表情况**：下标 `12`（`0xc`）也变成了 `'c'`！在小写字母 `a`–`z`（`0x61`–`0x7a`）中，低 4 位为 `0xc` 的字符为 `'l'`（`0x6c`，`0x7c` 是 `'|'` 不属于小写字母），因此位置 0 的小写字母候选集合扩充为 `{'d', 't', 'l'}`，共 **3 个**候选！
- **新解数**：位置 1–5 候选数不变（`2, 2, 2, 1, 2`），因此总纯小写合法口令数变为：
  $$3 \times 2 \times 2 \times 2 \times 1 \times 2 = 48$$
- 运行修改后的 `solve_phase5.py` 即可验证新解如 `"lhecmg"`（`'l' = 0x6c -> 0xc -> 'c'`）同样能准确生成 `"cipher"`。这也再次印证了为何逆推脚本必须收集全部匹配下标，而不能只用 `.index()`。

</details>

<!-- NEXT_STEP_NAV_START -->
---

> ⬅️ 上一课：[Bomb Lab 第五关前导：字符数组、位掩码查表与内存寻址模式](./17-2013-day2-p2-intro-to-reing-software-phase-5-introduction.md) ｜ 📖 [本课目录](./README.md) ｜ ➡️ 下一课：[Bomb Lab 第六关前导（上）：结构体内存布局、对齐填充与字段逆向重构](./19-2013-day2-p4-intro-to-reing-software-phase-6-introduction.md)
