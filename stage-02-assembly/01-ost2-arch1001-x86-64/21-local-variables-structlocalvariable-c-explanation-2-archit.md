# 第 21 课：结构体局部变量的进阶拆解——栈重排禁忌、编译器优化差异与按值返回（Local Variables: StructLocalVariable.c Explanation 2）

> 📍 **当前位置**：[首页](../../README.md) › [🧭 通关向导](../../LEARNING-PATH.md) › [阶段 2](../README.md) › [2.1 x86-64 汇编主课（OST2 Arch1001）](./README.md) › 第 21 / 69 课

> | 项目 | 内容 |
> | :--- | :--- |
> | **所属阶段** | [阶段 2：汇编入门（x86-64 主线 & ARM 选修）](../README.md) |
> | **所属课程** | [2.1 x86-64 汇编主课 — OST2 Architecture 1001](./README.md)（第 21 / 69 课） |
> | **原视频 / 课程直达** | [YouTube 第 21 课原视频](https://www.youtube.com/watch?v=WNm82kO_P3E&list=PLUFkSN0XLZ-m9B0DhHjkXd8foIMuZO1Gd&index=21) ｜ [OST2 官网课程主页（免费无广告+测验）](https://ost2.fyi/Arch1001) |
> | **时长 / 章节范围** | `2:05`（Local Variables 局部变量模块收官篇 — `StructLocalVariable.c` 精讲篇 2） |
> | **前置知识** | 第 17–18 课（`ArrayLocalVariable.c` 与 SIB 寻址）、第 19–20 课（`StructLocalVariable.c` 内存对齐、基础汇编逐行拆解与 GDB 快照） |
> | **资料溯源与严谨度** | 基于本集原视频元数据与对应核心逆向技术原理编写，原样本逐帧细节与偏移请对照原视频；本文所有 Linux x86-64 反汇编、双 ABI（`sysv_abi` / `ms_abi`）实测代码与 GDB 内存快照均在 Ubuntu 24.04 `GCC 13.3.0` + `GDB 15.0` 下真实编译采集，并同步对照原课 Windows MSVC x64 (`/Od`) 典型指令形态。 |

---

## 本节学习目标

作为整个 **Local Variables（局部变量）** 模块的收官之作，完成本课学习后，你应当能够做到：

1. **彻底分清“独立局部变量群”与“结构体局部变量”的底层界线**：通过实测对比 `ArrayLocalVariable.c` 与 `StructLocalVariable.c` 在有无栈保护（`-fstack-protector-strong`）时的栈布局差异，掌握 C 标准禁止重排结构体成员的铁律，并看懂**对象内溢出（Intra-Object Overflow）绕过 Stack Canary** 的真实内存机理。
2. **打通三大主流编译形态的“火眼金睛”**：能同时看懂 Windows MSVC `/Od`（不省略乘法的显式 `imul` + `[rsp+...]`）、Linux GCC `-O0`（偏移折叠 + `[rbp-...]`）以及 Release `-O2`（常量折叠与死存储消除）下同一份结构体代码的截然不同反汇编，并能无障碍对照 AT&T 语法。
3. **识别真实二进制中结构体的四种高阶操作指纹**：熟练辨认栈结构体零初始化（`pxor`/`movaps`）、整体拷贝赋值（连续 `QWORD` 块拷贝）、`packed` 紧凑打包导致的奇数非对齐偏移，以及按值返回大结构体时的**隐藏返回指针（`sret`）**在 System V AMD64（`RDI`）与 Windows x64（`RCX` + Shadow Space `[rbp+0x10]`）下的双平台差异。
4. **掌握无源码逆向还原栈结构体的五步标准化工作流**：能够将第 11–21 课全部局部变量知识融会贯通，为下一课（第 22 课 `Pass1Parameter.c`）正式迈入函数参数传递与调用约定模块打牢基础。

---

## 核心英文术语对照表

| 英文术语 | 中文含义 | 本课核心理解 |
| :--- | :--- | :--- |
| **Member Order Invariance** | 成员顺序不变性 | ISO C 标准强制规定：结构体成员在内存中必须严格按源码声明顺序从低地址向高地址排列，编译器不得重排 |
| **Stack Variable Reordering** | 栈变量重排 | 对彼此独立的局部变量，编译器可自由调换它们在栈帧中的前后位置（如把数组挪到最靠近 Canary 的高地址） |
| **Stack Canary / Stack Protector** | 栈金丝雀 / 栈保护 | 编译期在局部变量与 Saved `RBP` 之间插入的随机校验值（Linux 下读取自 `fs:0x28`），用于检测栈溢出 |
| **Intra-Object Overflow** | 对象内溢出 | 结构体内部数组越界写入紧邻其高地址的同结构体其他成员，因未触及栈金丝雀而静默绕过栈溢出保护 |
| **Dead Store Elimination (DSE)** | 死存储消除 | `-O2` 优化识别出某些写入栈内存的值从未对外逃逸，从而直接删除所有局部结构体分配与赋值指令 |
| **Aggregate Copy** | 聚合体整体拷贝 | 执行 `bar = foo;` 拷贝整个结构体时，编译器忽略成员边界，直接用连续 8 字节 `QWORD` 或 16 字节 SSE 指令搬运 |
| **Hidden Return Pointer (`sret`)** | 隐藏结构体返回指针 | 当函数按值返回大于寄存器容纳上限的结构体（如 24 字节）时，调用者通过隐藏第 1 参数传入目标缓冲区地址 |
| **Packed Structure** | 紧凑打包结构体 | 使用 `__attribute__((packed))` 或 `#pragma pack(1)` 取消自然对齐填充，成员紧密拼接但产生非对齐偏移 |
| **Unaligned Memory Access** | 非对齐内存访问 | 4/8 字节整数落在奇数或非整数倍地址（如 `[rbp-0x1f]`），x86-64 硬件虽兼容但可能带来性能惩罚或特征识别信号 |
| **Shadow Space Homing** | 影子空间“回家”转存 | Windows x64 被调函数将寄存器参数（如 `RCX`）直接存入调用者栈上 `[rbp+0x10]`（Shadow Space）的经典特征 |
| **Type Reconstruction** | 类型重建 | 在无符号二进制中依据基址传递、偏移簇、访问宽度与批量拷贝特征，在 IDA/Ghidra 中恢复 `struct` 原型的过程 |
| **Escape Analysis** | 逃逸分析 | 编译器判断局部变量地址是否传递到函数外部；未逃逸的局部结构体在 `-O2` 下极易被标量替换或彻底折叠 |

---

## 一、终极对照：独立局部变量 vs 结构体局部变量的栈布局分水岭

在第 17–18 课的 `ArrayLocalVariable.c` 和第 19–20 课的 `StructLocalVariable.c` 中，两段 C 代码操作的是**完全相同的一组数据**——`int a`、`short b[6]`、`long long c`，执行的算术步骤与最终返回值 `0xe01a`（`-8166`）也一模一样！

很多初学者读完第 20 课后会冒出一个极佳的灵魂拷问：**既然 CPU 根本不懂什么是 `struct`，那把 `a`、`b[6]`、`c` 打包进 `mystruct_t` 和单独声明成三个局部变量，在最终机器码里到底有什么本质区别？**

答案只有亲手把两者放进同一个编译器、分别开关栈保护（`-fno-stack-protector` vs `-fstack-protector-strong`）对比反汇编，才会豁然开朗！

### 1. 同台竞技实验代码（`/tmp/l21_compare.c`）

```c
// l21_compare.c — 对比独立局部变量群 vs 结构体局部变量在栈帧中的排布差异
#include <stdio.h>

typedef struct mystruct {
    int a;          // offset +0x00 (4 字节)
    short b[6];     // offset +0x04 (12 字节)
    long long c;    // offset +0x10 (8 字节)
} mystruct_t;

// 组 1：三个彼此独立的局部变量（对应第 17-18 课 ArrayLocalVariable.c）
short array_locals(void) {
    int a;
    short b[6];
    long long c;
    a = 0x100d;
    c = 0xd00d;
    b[1] = a;
    b[4] = b[1] + c;
    return b[4];
}

// 组 2：打包为同一个结构体局部变量（对应第 19-21 课 StructLocalVariable.c）
short struct_local(void) {
    mystruct_t foo;
    foo.a = 0x100d;
    foo.c = 0xd00d;
    foo.b[1] = foo.a;
    foo.b[4] = foo.b[1] + foo.c;
    return foo.b[4];
}

int main(void) {
    short r1 = array_locals();
    short r2 = struct_local();
    printf("array_locals = %hd (0x%04hx), struct_local = %hd (0x%04hx)\n",
           r1, (unsigned short)r1, r2, (unsigned short)r2);
    return 0;
}
```

分别用关闭栈保护和开启栈保护两种参数编译：

```bash
gcc -O0 -fno-stack-protector    -mno-red-zone -g l21_compare.c -o cmp_nosp
gcc -O0 -fstack-protector-strong -mno-red-zone -g l21_compare.c -o cmp_sp
objdump -d -M intel --no-show-raw-insn cmp_nosp | sed -n '/<array_locals>:/,/^$/p'
objdump -d -M intel --no-show-raw-insn cmp_sp   | sed -n '/<array_locals>:/,/^$/p'
objdump -d -M intel --no-show-raw-insn cmp_sp   | sed -n '/<struct_local>:/,/^$/p'
```

### 2. 实测对比：关闭栈保护时，GCC 就已经悄悄重排了独立变量！

在 `-fno-stack-protector` 下，`array_locals` 与 `struct_local` 各自的核心指令对比如下：

```asm
; === array_locals (-O0 -fno-stack-protector)：GCC 自由重排了三个变量！ ===
    1151:   sub    rsp, 0x20
    1155:   mov    DWORD PTR [rbp-0x4], 0x100d    ; ★ a 被挪到了最高地址 [rbp-0x04]！
    115c:   mov    QWORD PTR [rbp-0x10], 0xd00d   ; ★ c 在中间 [rbp-0x10]
    1164:   mov    eax, DWORD PTR [rbp-0x4]
    1167:   mov    WORD PTR [rbp-0x1a], ax        ; ★ b[0..5] 被挪到了最低地址 [rbp-0x1c..rbp-0x11]
    ...
    1177:   mov    WORD PTR [rbp-0x14], ax        ; b[4] 在 [rbp-0x14]

; === struct_local (-O0 -fno-stack-protector)：绝对禁止重排！ ===
    1189:   sub    rsp, 0x20
    118d:   mov    DWORD PTR [rbp-0x20], 0x100d   ; ★ foo.a 牢牢钉在最低地址 [rbp-0x20] (+0x00)
    1194:   mov    QWORD PTR [rbp-0x10], 0xd00d   ; ★ foo.c 牢牢钉在最高地址 [rbp-0x10] (+0x10)
    119c:   mov    eax, DWORD PTR [rbp-0x20]
    119f:   mov    WORD PTR [rbp-0x1a], ax        ; ★ foo.b[1] 在中间 [rbp-0x1a] (+0x06)
```

这还只是开胃菜！真正震撼的差异出现在**开启现代 Linux 默认的 `-fstack-protector-strong`（栈金丝雀保护）**之后：

```asm
; === array_locals (-O0 -fstack-protector-strong)：GCC 把数组挪到最顶上紧贴 Canary！ ===
    1171:   sub    rsp, 0x30                      ; 栈帧扩大到 48 字节
    1175:   mov    rax, QWORD PTR fs:0x28         ; 从线程局部存储读取 8 字节随机 Stack Canary
    117e:   mov    QWORD PTR [rbp-0x8], rax       ; 将 Canary 安放在 [rbp-0x08]（紧邻 Saved RBP）
    1182:   xor    eax, eax                       ; 立即清零 RAX 避免 Canary 残留在寄存器中泄漏！
    1184:   mov    DWORD PTR [rbp-0x24], 0x100d   ; ★ 标量 a 被压到最底部的 [rbp-0x24]！
    118b:   mov    QWORD PTR [rbp-0x20], 0xd00d   ; ★ 标量 c 也被压到 [rbp-0x20]！
    1193:   mov    eax, DWORD PTR [rbp-0x24]
    1196:   mov    WORD PTR [rbp-0x12], ax        ; ★ 数组 b[6] 整体升至 [rbp-0x14..rbp-0x09]（紧贴 Canary！）
    ...
    11ae:   mov    rdx, QWORD PTR [rbp-0x8]       ; 取出保存的 Canary
    11b2:   sub    rdx, QWORD PTR fs:0x28         ; 校验 Canary 是否被篡改（相同则 ZF=1）
    11bb:   je     11c2 <array_locals+0x59>       ; ZF=1 正常返回，否则调用 __stack_chk_fail 终止进程！
    11bd:   call   1060 <__stack_chk_fail@plt>

; === struct_local (-O0 -fstack-protector-strong)：GCC 想挪也挪不动 foo.b！ ===
    11cc:   sub    rsp, 0x20                      ; Canary 刚好塞进原先 8 字节对齐余量 [rbp-0x08]！
    11d0:   mov    rax, QWORD PTR fs:0x28
    11d9:   mov    QWORD PTR [rbp-0x8], rax       ; Stack Canary 在 [rbp-0x08]
    11dd:   xor    eax, eax
    11df:   mov    DWORD PTR [rbp-0x20], 0x100d   ; ★ foo.a 纹丝不动：[rbp-0x20]
    11e6:   mov    QWORD PTR [rbp-0x10], 0xd00d   ; ★ foo.c 依然被夹在 foo.b 和 Canary 中间：[rbp-0x10]！
    11ee:   mov    eax, DWORD PTR [rbp-0x20]
    11f1:   mov    WORD PTR [rbp-0x1a], ax        ; ★ foo.b[6] 被迫留在 [rbp-0x1c..rbp-0x11]！
```

### 3. ASCII 栈帧并排对比图（开启栈保护下的生死差异）

请把下面左右两张栈帧图印进脑海，它道出了 C 语言结构体最核心的底层契约与安全后果：

```text
   【array_locals：独立变量（允许重排）】          【struct_local：结构体（严禁重排）】
   高地址 (High Address)                           高地址 (High Address)
   +--------------------------------------+        +--------------------------------------+
   | [rbp+0x08] 返回地址 (Saved RIP, 8B)  |        | [rbp+0x08] 返回地址 (Saved RIP, 8B)  |
   +--------------------------------------+        +--------------------------------------+
   | [rbp+0x00] 旧帧指针 (Saved RBP, 8B)  | <--RBP | [rbp+0x00] 旧帧指针 (Saved RBP, 8B)  | <--RBP
   +======================================+        +======================================+
   | [rbp-0x08] ★ Stack Canary (8B)       |        | [rbp-0x08] ★ Stack Canary (8B)       |
   +--------------------------------------+        +--------------------------------------+
   | [rbp-0x14] 数组 b[0..5] (12B)        |        | [rbp-0x10] foo.c (long long, 8B)     | <--- 溢出先打穿这里！
   |  .. -0x09  (紧贴 Canary，溢出立刻报警)|        |  .. -0x09  (被夹在数组和 Canary 之间)|
   +--------------------------------------+        +--------------------------------------+
   | [rbp-0x18] 对齐填充 (4B)             |        | [rbp-0x1c] foo.b[0..5] (12B)         |
   +--------------------------------------+        |  .. -0x11  (越界写 b[6], b[7] 向上)  |
   | [rbp-0x20] 标量 c (long long, 8B)    |        +--------------------------------------+
   +--------------------------------------+        | [rbp-0x20] foo.a (int, 4B)           | <--RSP (&foo)
   | [rbp-0x24] 标量 a (int, 4B)          |        +======================================+
   +--------------------------------------+        低地址 (Low Address)
   | [rbp-0x30] 对齐余量 (12B)            | <--RSP
   +======================================+
   低地址 (Low Address)
```

### 4. GDB 实测：静默绕过 Stack Canary 的“对象内溢出（Intra-Object Overflow）”

既然 `foo.b[6]` 紧挨着 `foo.c` 的低地址，如果我们故意越界写入 `foo.b[6] = 0x4141` 和 `foo.b[7] = 0x4242`（注意我们依然开着 `-fstack-protector-strong`！），会发生什么？

```c
// 在开启 -fstack-protector-strong 的二进制中验证对象内溢出
long long intra_overflow_demo(void) {
    mystruct_t foo = {0};
    foo.a = 0x100d;
    foo.c = 0x000000000000d00dLL;
    volatile short *p = foo.b;  // 指向 foo.b[0] (&foo + 0x04)
    p[6] = 0x4141;              // 越界 2 字节 -> 精准命中 &foo + 0x10 (foo.c 的低 16 位！)
    p[7] = 0x4242;              // 越界 4 字节 -> 精准命中 &foo + 0x12 (foo.c 的第 16..31 位！)
    return foo.c;
}
```

实测 GDB 在写入 `p[6]`、`p[7]` 前后连续打印 32 字节（包含 `foo` 全部 24 字节 + 紧邻其上的 8 字节 Stack Canary `[rbp-0x8]`）：

```text
# 越界写入前：x/4gx &foo  (&foo = 0x7fffffffcda0, &foo.c = 0x7fffffffcdb0, $rbp = 0x7fffffffcdc0)
0x7fffffffcda0:  0x000000000000100d  0x0000000000000000   # [foo.a + b[0..1]] | [b[2..5]]
0x7fffffffcdb0:  0x000000000000d00d  0x9be364f8db50e900   # [foo.c = 0xd00d]  | [Stack Canary]

# 执行 p[6] = 0x4141; p[7] = 0x4242; 之后：x/4gx &foo
0x7fffffffcda0:  0x000000000000100d  0x0000000000000000   # foo.a 与 foo.b 未变
0x7fffffffcdb0:  0x0000000042424141  0x9be364f8db50e900   # ★ foo.c 被精准篡改为 0x42424141，Canary 毫发无伤！

# 程序正常退出（Exit code = 0），__stack_chk_fail 完全未被触发！
intra_overflow_demo() = 0x0000000042424141
```

> [!TIP]
> **逆向与漏洞挖掘视角衔接：为什么审计代码时要死盯“结构体里的数组”？**
> 现实漏洞利用中，Stack Canary 固然能拦截直奔 Saved `RIP` 的粗暴栈溢出，但它**完全防不住结构体内部的对象内溢出（Intra-Object Overflow）**！如果某个 `struct session` 中定义了一个 `char buf[64]` 后面紧跟着 `int is_admin;` 或函数指针 `void (*handler)(void);`，哪怕程序开启了全套 `-fstack-protector-strong`，越界写 `buf[64..71]` 也能直接改写权限标志位或劫持控制流函数指针，而 Canary 根本浑然不知！

---

## 二、编译器形态全景：MSVC `/Od`、GCC `-O0` 与 `-O2` 的三重面孔

OST2 Architecture 1001 之所以把 `StructLocalVariable.c` 的解析拆成 Explanation 1（第 20 课）和 Explanation 2（本课，时长 2:05），一个极重要的教学意图就是**帮你克服“换了编译器或优化选项就认不出同一份结构体代码”的恐惧**。

下面我们把同一份 `StructLocalVariable.c` 放在三种最常见的编译配置下逐一解剖。

### 1. 原课 MSVC x64 `/Od`（Visual Studio Debug）典型特征：无 `RBP` + 显式 `imul` 下标计算

在第 20 课中，GCC `-O0` 把 `foo.b[1]` 直接常量折叠成了 `[rbp-0x1a]`。但如果你按照 OST2 原课视频在 Windows Visual Studio（MSVC x64 Debug `/Od`）里反汇编，会惊讶地看到**大量看似啰嗦的 `imul` 乘法和 `[rsp+...]` 正向寻址**！

下面给出与 `StructLocalVariable.c` 等价的 **MSVC x64 `/Od` 典型教学汇编模式**（注：具体栈帧总大小与局部基址偏移取决于 Visual Studio 版本与 `/RTC1` 栈检查开关，请结合原视频逐帧核对）：

```asm
; === Windows MSVC x64 (/Od) 典型教学形态（以 foo 基址位于 [rsp+0x20] 为例） ===
    sub    rsp, 0x38                          ; 无 RBP 帧指针，直接以 RSP 为基址开辟局部空间
    mov    DWORD PTR [rsp+0x20], 0x100d       ; foo.a = 0x100d  (&foo + 0x00)
    mov    QWORD PTR [rsp+0x30], 0xd00d       ; foo.c = 0xd00d  (&foo + 0x10)

    ; --- foo.b[1] = foo.a; （MSVC /Od 拒绝折叠数组下标，显式计算 元素大小 * 下标！）---
    mov    eax, 0x2                           ; sizeof(short) = 2（写 EAX 自动清零 RAX 高 32 位）
    imul   rax, rax, 0x1                      ; RAX = 2 * 1 = 0x2（第 1 号元素的数组内偏移）
    movzx  ecx, WORD PTR [rsp+0x20]           ; 读 foo.a 的低 16 位到 ECX（零扩展至 RCX）
    mov    WORD PTR [rsp+rax+0x24], cx        ; ★ 写入 &foo + 0x04(b偏移) + 0x02(rax) = [rsp+0x26]！

    ; --- foo.b[4] = foo.b[1] + foo.c; ---
    mov    eax, 0x2                           ; sizeof(short) = 2
    imul   rax, rax, 0x1                      ; RAX = 2 * 1 = 0x2 (b[1])
    movsx  rax, WORD PTR [rsp+rax+0x24]       ; ★ 有符号扩展 16 位 foo.b[1] 到 64 位 RAX！
    add    rax, QWORD PTR [rsp+0x30]          ; ★ 64 位加法：RAX = 0x100d + 0xd00d = 0x000000000000e01a
    mov    ecx, 0x2                           ; sizeof(short) = 2
    imul   rcx, rcx, 0x4                      ; RCX = 2 * 4 = 0x8 (b[4] 的数组内偏移)
    mov    WORD PTR [rsp+rcx+0x24], ax        ; ★ 截断取低 16 位 AX (0xe01a) 写入 [rsp+0x2c]！

    ; --- return foo.b[4]; ---
    mov    eax, 0x2
    imul   rax, rax, 0x4                      ; RAX = 8
    movzx  eax, WORD PTR [rsp+rax+0x24]       ; 读回 foo.b[4] (AX = 0xe01a)
    add    rsp, 0x38                          ; 回收栈空间（无 RBP，故不用 leave）
    ret
```

**对照 AT&T 语法**（如果你在 Linux/macOS 的 Objdump 或 GDB 默认设置里见到类似 `imul` 与 `[rsp+rax+0x24]` 指令，务必能瞬间心算翻译）：

```asm
; 上述核心 4 条指令的等价 AT&T 语法：
    imul   $0x1, %rax, %rax            ; Intel: imul rax, rax, 0x1（3 操作数立即数乘法：源在前、目的在后）
    movswq 0x24(%rsp,%rax,1), %rax     ; Intel: movsx rax, WORD PTR [rsp+rax+0x24]（swq = Signed Word->Quad）
    add    0x30(%rsp), %rax            ; Intel: add rax, QWORD PTR [rsp+0x30]
    mov    %ax, 0x24(%rsp,%rcx,1)      ; Intel: mov WORD PTR [rsp+rcx+0x24], ax
```

这里顺手核对一下 **`movsx rax, WORD PTR [...]` 与 `add rax, QWORD PTR [...]` 的硬件状态变化**：
- `movsx` 不修改任何 `RFLAGS` 标志位；它把 16 位源值最高位（Bit 15）复制到 Bit 16..63。因为 `0x100d` 的 Bit 15 为 `0`，所以 `RAX = 0x000000000000100d`；如果 `foo.b[1]` 是 `-1`（`0xffff`），`movsx` 就会把它变成 `0xffffffffffffffff`。
- `add rax, QWORD PTR [rsp+0x30]` 是真正的 **64 位加法**：`0x100d + 0xd00d = 0x000000000000e01a`，执行后 `CF=0`、`PF=0`（低字节 `0x1a` 含 3 个 `1`）、`AF=1`（低半字节 `0xd+0xd=0x1a` 进位）、`ZF=0`、`SF=0`（Bit 63 为 `0`）、`OF=0`。

### 2. 开启 `-O2` 优化后：结构体去哪儿了？（实测 GCC 13 `-O2`）

真实世界的商业软件与恶意软件几乎都不会以 `-O0` 或 `/Od` 发布，而是使用 `-O2` / `/O2` 编译。让我们把同一份 `struct_local()` 用 `gcc -O2` 编译后反汇编，见证“优化蒸发术”：

```bash
gcc -O2 -fno-stack-protector -mno-red-zone l21_compare.c -o cmp_o2
objdump -d -M intel --no-show-raw-insn cmp_o2 | sed -n '/<struct_local>:/,/^$/p'
```

实测输出只有区区 **3 条指令**：

```asm
0000000000001220 <struct_local>:
    1220:   endbr64
    1224:   mov    eax, 0xffffe01a    ; ★ 整个 24 字节结构体人间蒸发！直接返回编译期算好的 -8166！
    1229:   ret
```

仔细品味这两大硬核细节：
1. **为什么整个 `mystruct_t foo` 消失了？** 编译器通过**逃逸分析（Escape Analysis）**发现 `&foo` 从未传给任何外部函数，且所有初值（`0x100d`、`0xd00d`）均为常量。于是经过**标量替换（SROA）→ 常量折叠（Constant Folding）→ 死存储消除（DSE）**三连击，栈帧 `sub rsp, 0x20` 和全部结构体写入被彻底删除！
2. **为什么是 `mov eax, 0xffffe01a` 而不是 `0x0000e01a`？** 因为 `struct_local` 的返回值是 16 位**有符号** `short`（`0xe01a = -8166`），GCC 顺手把它符号扩展为 32 位 `-8166`（`0xffffe01a`）写入 `EAX`（高 32 位 `RAX[63:32]` 自动清零，所以 `RAX = 0x00000000ffffe01a`），低 16 位 `AX` 依然是精准的 `0xe01a`！

### 3. 三种编译形态一眼对比表

| 对比维度 | MSVC x64 Debug (`/Od`) | GCC Linux Debug (`-O0`) | GCC / MSVC Release (`-O2` / `/O2`) |
| :--- | :--- | :--- | :--- |
| **栈基址寄存器** | 常用 `RSP` 正向偏移 `[rsp+0x20]` | 默认 `RBP` 负向偏移 `[rbp-0x20]` | 无逃逸时栈帧彻底消除，仅剩 `mov eax, imm` |
| **常量数组成员下标** | 显式 `imul` 乘法 + `[rsp+rax+disp]` | 编译期折叠为常量 `[rbp-0x1a]` | 编译期直接折叠出最终算术结果 |
| **加法宽度选择** | 严格遵循 C 提升：`movsx rax` + `add rax` | 洞察截断优化为：`movzx eax` + `add eax` | 算术指令全部在编译期算完删除 |
| **反汇编可读性** | 啰嗦但**暴露数组元素步长 `2` 与基址 `+0x24`** | 紧凑但**容易把结构体误认成散落标量** | 若结构体不逃逸则完全看不见结构体痕迹 |

> [!WARNING]
> **逆向分析三大常见坑点与避坑指南**
> 1. **在 MSVC 反汇编中误把 `imul rax, rax, 1` 当成核心业务逻辑**：`mov eax, 2; imul rax, rax, 1` 并不是程序员在代码里写了 `2 * 1`，而是 MSVC `/Od` 计算 `b[1]` 地址的标准模板！公式固定为 `mov reg, sizeof(element); imul reg, reg, index`——反过来，这反而是逆向时的“大礼”，它直接告诉你数组元素大小是 `2` 字节、下标是 `1`！
> 2. **把 `-O2` 下的 `mov eax, 0xffffe01a` 误读成巨大正数 `4294959130`**：结合调用者对返回值的读取方式（若调用者只用 `ax` 或用 `movsx`），就能迅速判定函数实际返回的是 16 位有符号 `short`（`-8166`）。
> 3. **以为没有 `push rbp; mov rbp, rsp` 就没有栈结构体**：现代 Windows x64 和开启 `-fomit-frame-pointer` 的 Linux 二进制普遍省略 `RBP`，全部局部变量改为 `[rsp+0x??]` 访问。切记：**相对于 `RSP` 的偏移是正数，且结构体首地址是偏移最小的那个正数**（如 `[rsp+0x20]`），成员依然向高地址延伸（`+0x24`、`+0x30`）。

---

## 三、真实二进制中的四大高阶结构体指纹

在实际逆向软件时，结构体很少像 `StructLocalVariable.c` 一样“自生自灭”。下面四段全部经 GCC 13.3 实测验证的反汇编，代表了真实程序里最常撞见的**四种结构体高阶指纹**。

### 1. 零初始化（`= {0}`）与整体赋值拷贝（`bar = foo;`）

```c
short struct_copy_demo(void) {
    mystruct_t foo = {0};     // 整体清零 24 字节
    mystruct_t bar;           // 目标结构体（24 字节）
    foo.a = 0x100d;
    foo.b[1] = 0x100d;
    foo.b[4] = (short)0xe01a;
    foo.c = 0xd00d;
    bar = foo;                // 结构体整体赋值拷贝！
    return bar.b[4];
}
```

GCC `-O0 -fno-stack-protector -mno-red-zone` 实测反汇编：

```asm
00000000000011b9 <struct_copy_demo>:
    11b9:   endbr64
    11bd:   push   rbp
    11be:   mov    rbp, rsp
    11c1:   sub    rsp, 0x40                     ; 为 foo (rbp-0x20) 和 bar (rbp-0x40) 各留 32 字节

    ; === 指纹 A：SSE 16+8 字节清零初始化 mystruct_t foo = {0}; ===
    11c5:   pxor   xmm0, xmm0                    ; 将 128 位 SSE 寄存器 XMM0 全部清零
    11c9:   movaps XMMWORD PTR [rbp-0x20], xmm0  ; 一次清零 16 字节：[rbp-0x20 .. rbp-0x11] (a + b[0..5])
    11cd:   movq   QWORD PTR [rbp-0x10], xmm0    ; 再清零剩余 8 字节：[rbp-0x10 .. rbp-0x09] (c)

    ; === 逐字段写入 foo ===
    11d2:   mov    DWORD PTR [rbp-0x20], 0x100d
    11d9:   mov    WORD PTR [rbp-0x1a], 0x100d
    11df:   mov    WORD PTR [rbp-0x14], 0xe01a
    11e5:   mov    QWORD PTR [rbp-0x10], 0xd00d

    ; === 指纹 B：无视成员边界的 3 × QWORD 块拷贝 (bar = foo;) ===
    11ed:   mov    rax, QWORD PTR [rbp-0x20]     ; 搬运第 0 块 8 字节 (foo.a + foo.b[0..1])
    11f1:   mov    rdx, QWORD PTR [rbp-0x18]     ; ★ 搬运第 1 块 8 字节 (直接跨过数组元素，打包 b[2..5]！)
    11f5:   mov    QWORD PTR [rbp-0x40], rax     ; 写入 bar + 0x00
    11f9:   mov    QWORD PTR [rbp-0x38], rdx     ; 写入 bar + 0x08
    11fd:   mov    rax, QWORD PTR [rbp-0x10]     ; 搬运第 2 块 8 字节 (foo.c)
    1201:   mov    QWORD PTR [rbp-0x30], rax     ; 写入 bar + 0x10

    1205:   movzx  eax, WORD PTR [rbp-0x34]      ; 读取 bar.b[4] = [rbp-0x40 + 0x0c] = [rbp-0x34]
    1209:   leave
    120a:   ret
```

仔细看 `11c9`–`11cd` 和 `11ed`–`1201`：哪怕前面你不确定 `[rbp-0x20]` 到底是不是一个整体，一旦看到 **`movaps` + `movq` 连续清零 24 字节**，或者 **`[rbp-0x20]`/`[rbp-0x18]`/`[rbp-0x10]` 三连 `QWORD` 拷贝到 `[rbp-0x40]`/`[rbp-0x38]`/`[rbp-0x30]`**，你就可以 **100% 拍板**：这里存在一个大小为 **24 字节** 的聚合体（`struct` 或数组），并且正在发生整体初始化与拷贝！如果结构体更大（如 128 字节以上），编译器还会自动调用 `memcpy` 或 `rep movsq`（第 57–59 课重点）。

### 2. 紧凑打包结构体（`__attribute__((packed))` / `#pragma pack(1)`）

网络协议包头（TCP/IP/DNS）、二进制文件头（PE/ELF）为了与外部字节流严丝合缝，常常禁用对齐填充。对比第 19 课默认对齐为 32 字节的 `struct_padded_t`，加上 `__attribute__((packed))` 后总大小瞬间缩水到 **23 字节**，且反汇编会出现极有辨识度的**奇数非对齐偏移**：

```c
typedef struct __attribute__((packed)) mystruct_packed {
    char tag;       // +0x00 (1 B)
    int a;          // +0x01 (4 B，无填充！落在奇数偏移！)
    short b[5];     // +0x05 (10 B，b[1] 在 +0x07！)
    long long c;    // +0x0f (8 B，落在奇数偏移！)
} mystruct_packed_t; // sizeof = 1 + 4 + 10 + 8 = 23 字节
```

GCC `-O0 -fno-stack-protector -mno-red-zone` 实测写入反汇编：

```asm
0000000000000000 <write_packed>:
    0:   endbr64
    4:   push   rbp
    5:   mov    rbp, rsp
    8:   sub    rsp, 0x20                      ; 23 字节仍须 16 字节栈对齐 -> 分配 32 字节
    c:   mov    BYTE PTR [rbp-0x20], 0x41      ; p.tag  = 'A'         (+0x00)
   10:   mov    DWORD PTR [rbp-0x1f], 0x11223344 ; ★ p.a (+0x01，4 字节写奇数偏移！)
   17:   mov    WORD PTR [rbp-0x19], 0x100d    ; ★ p.b[1] (+0x07，2 字节写奇数偏移！)
   1d:   mov    QWORD PTR [rbp-0x11], 0xd00d   ; ★ p.c (+0x0f，8 字节写奇数偏移！)
   25:   mov    rax, QWORD PTR [rbp-0x11]
   29:   leave
   2a:   ret
```

在反汇编里一旦见到 `DWORD PTR [rbp-0x1f]`、`QWORD PTR [rbp-0x11]` 这种打破自然对齐规律的**奇偏移读写**，立刻就能断定：源码里一定使用了 `#pragma pack(1)` 或 `__attribute__((packed))`，极大概率正在构造网络数据包或文件格式头！

### 3. 承上启下大招：按值返回大结构体（`sret` 隐藏指针与双 ABI 对决）

当一个函数写着 `mystruct_t make_struct(void)`——要把 24 字节的 `foo` **按值返回**给调用者时，64 位返回值寄存器 `RAX` 只有 8 字节，根本塞不下！x86-64 ABI 怎么解决？

规则无比优雅：**调用者在自己的栈帧上先开辟一块 24 字节空位，然后把这块空位的指针作为“看不见的第 1 个隐藏参数（`sret`）”传给被调函数；被调函数填完这 24 字节后，再把同一个指针放入 `RAX` 返回！**

让我们利用 GCC 同时支持的 `sysv_abi`（Linux 约定）与 `ms_abi`（Windows x64 约定）属性，在同台机器上实测两者的真实机器码差异：

```asm
; === Linux System V AMD64：隐藏第 1 参 sret 经由 RDI 传入，存到自己栈帧 [rbp-0x28] ===
000000000000120b <make_struct_sysv>:
    120b:   endbr64
    120f:   push   rbp
    1210:   mov    rbp, rsp
    1213:   sub    rsp, 0x30                   ; 多开辟 16 字节用于存放隐藏参数 RDI
    1217:   mov    QWORD PTR [rbp-0x28], rdi   ; ★ 隐藏参数 1 来自 RDI，存入本地负偏移 [rbp-0x28]！
    121b:   mov    DWORD PTR [rbp-0x20], 0x100d
    1222:   mov    QWORD PTR [rbp-0x10], 0xd00d
    ...                                        ; 计算 foo.b[1] 与 foo.b[4]（同第 20 课）
    1241:   mov    rcx, QWORD PTR [rbp-0x28]   ; 取回隐藏目标地址 sret
    1245:   mov    rax, QWORD PTR [rbp-0x20]
    1249:   mov    rdx, QWORD PTR [rbp-0x18]
    124d:   mov    QWORD PTR [rcx], rax        ; 拷贝 24 字节到调用者指定的 [sret + 0x00]
    1250:   mov    QWORD PTR [rcx+0x8], rdx    ; 拷贝到 [sret + 0x08]
    1254:   mov    rax, QWORD PTR [rbp-0x10]
    1258:   mov    QWORD PTR [rcx+0x10], rax   ; 拷贝到 [sret + 0x10]
    125c:   mov    rax, QWORD PTR [rbp-0x28]   ; ★ 按 ABI 规定把 sret 原样放入 RAX 返回！
    1260:   leave
    1261:   ret

; === Windows x64 (ms_abi)：隐藏第 1 参 sret 经由 RCX 传入，存到调用者 Shadow Space [rbp+0x10]！ ===
0000000000001262 <make_struct_win64>:
    1262:   endbr64
    1266:   push   rbp
    1267:   mov    rbp, rsp
    126a:   sub    rsp, 0x20                   ; ★ 只需 0x20！不需要给自己栈帧留参数槽位！
    126e:   mov    QWORD PTR [rbp+0x10], rcx   ; ★ 惊艳一笔：RCX 直接存入正偏移 [rbp+0x10] (Shadow Space)！
    1272:   mov    DWORD PTR [rbp-0x20], 0x100d
    1279:   mov    QWORD PTR [rbp-0x10], 0xd00d
    ...                                        ; 计算 foo.b[1] 与 foo.b[4]
    1298:   mov    rcx, QWORD PTR [rbp+0x10]   ; 从调用者 Shadow Space 取回 sret
    129c:   mov    rax, QWORD PTR [rbp-0x20]
    12a0:   mov    rdx, QWORD PTR [rbp-0x18]
    12a4:   mov    QWORD PTR [rcx], rax        ; 写入 [sret + 0x00 .. +0x10]
    12a7:   mov    QWORD PTR [rcx+0x8], rdx
    12ab:   mov    rax, QWORD PTR [rbp-0x10]
    12af:   mov    QWORD PTR [rcx+0x10], rax
    12b3:   mov    rax, QWORD PTR [rbp+0x10]   ; 将 sret 放入 RAX 返回
    12b7:   leave
    12b8:   ret
```

> [!TIP]
> **逆向视角衔接：破解 `[rbp+0x10]` 与“凭空多出的第一个指针参数”**
> 1. 看到函数原型看似没有参数，反汇编第一句却在保存 `RDI`（Linux）或 `RCX`（Windows），结尾又把 24 字节连续写进该指针并原样返回给 `RAX`——不用懵，这 100% 是**按值返回大结构体（`sret`）**！在 System V AMD64 中超过 **16 字节**的结构体会启用 `sret`，在 Windows x64 中只要大小不是 `1/2/4/8` 字节（如 24 字节或甚至 12 字节）就会启用 `sret`！
> 2. 盯住 Windows x64 里那条神奇的 `mov QWORD PTR [rbp+0x10], rcx`——为什么是**正偏移 `+0x10`**？因为 `[rbp+0x00]` 是旧 `RBP`，`[rbp+0x08]` 是返回地址，**`[rbp+0x10 .. rbp+0x2f]` 正是调用者为它预留的 32 字节 Shadow Space**！下一课（第 22 课 `Pass1Parameter.c`）我们就将全面揭开这一跨函数传参机制的面纱！

---

## 四、局部变量模块收官：无符号二进制中还原栈结构体的五步工作流

从第 11 课的 `SingleLocalVariable.c` 到第 17–18 课的 `ArrayLocalVariable.c`，再到第 19–21 课的 `StructLocalVariable.c`，你已经走完了整个 **Local Variables（局部变量）** 模块。面对一份彻底剥离符号表（`strip`）的真实二进制文件，如何系统性地识别并还原栈上的结构体？请收藏下面这套五步实战工作流：

```mermaid
flowchart TD
    S1["步骤 1：锚定局部基址（寻找 lea 取址与块清零或块拷贝起点）"] --> S2["步骤 2：收集所有栈偏移访问（记录相对基址的偏移与字节宽度）"]
    S2 --> S3["步骤 3：区分聚合体与散落变量（检查是否传址调用、连续拷贝或 SIB 访问）"]
    S3 --> S4["步骤 4：对齐与空洞诊断（区分自然对齐填充、未用数组与 packed 奇偏移）"]
    S4 --> S5["步骤 5：在 IDA 或 Ghidra 中定义 struct 并应用到栈帧与指针寄存器"]
```

### 局部变量三大形态终极速查表（第 11–21 课全景复盘）

| 局部形态 | 代表课程 | 核心反汇编特征 | 编译器能否重排 | 安全与逆向关注点 |
| :--- | :--- | :--- | :---: | :--- |
| **单标量局部变量** | 第 11–16 课 (`SingleLocalVariable.c`) | 单一固定偏移 `[rbp-0x4]` / `[rsp+0x00]` | **可自由重排** | 易被 `-O2` 提升进寄存器彻底消失 |
| **局部数组** | 第 17–18 课 (`ArrayLocalVariable.c`) | 相同步长连续槽位；动态下标出现 SIB `[base+idx*scale+disp]` 或 `imul` | **整体可重排**（常紧贴 Canary） | 数组越界直击高地址 Canary / Saved `RIP` |
| **局部结构体** | 第 19–21 课 (`StructLocalVariable.c`) | 混合宽度（`BYTE/WORD/DWORD/QWORD`）紧邻访问；`lea` 传址；SSE 清零与多 `QWORD` 拷贝；可能出现 Padding 或 `packed` 奇偏移 | **严禁重排内部成员** | 内部数组越界可引发**对象内溢出**静默覆盖相邻成员，绕过 Canary |

> [!TIP]
> **IDA Pro / Ghidra 实操小贴士：一键让“天书偏移”变回 `foo.b[4]`**
> 在 IDA Pro 中看到满屏的 `[rbp-20h]`、`[rbp-1Ah]`、`[rbp-10h]` 时：
> 1. 按 `Shift+F1` 打开 **Local Types**（注意：旧版 IDA 的 `Shift+F9` 打开的是汇编风格 Structures 视图，不支持按 `Insert` 直接粘贴 C 代码，且 IDA 9.0 起已弃用并统一至 Local Types），按 `Insert` 直接粘贴 C 语言 `struct mystruct { int a; short b[6]; long long c; };`；
> 2. 在函数栈帧视图（双击任意局部变量进入 Stack View）选中起始槽位 `-20h`，按 `Alt+Q`（或右键 `Create struct var`）将其设为 `mystruct`；
> 3. 回到反汇编界面，原本冰冷的 `mov word ptr [rbp-14h], ax` 瞬间变成人类一眼秒懂的 **`mov [rbp+foo.b+8], ax`**！在 Ghidra 中同样可通过 Data Type Manager 新建 Structure 并对栈变量执行 Retype（快捷键 `Ctrl+L`）获得完全一致的可读性飞跃。

---

## 课后动手小练习

### 练习 1：对象内溢出 vs 栈金丝雀的精准判定

已知某 Linux x86-64 程序启用了 `-fstack-protector-strong`，函数内部声明如下局部结构体，其首地址 `&pkt` 位于 `[rbp-0x30]`，Stack Canary 位于 `[rbp-0x8]`：

```c
typedef struct packet {
    int magic;          // 4 字节
    char payload[20];   // 20 字节
    long long is_valid; // 8 字节
    void (*cb)(void);   // 8 字节（函数指针）
} packet_t;
```

请计算：
1. `magic`、`payload`、`is_valid`、`cb` 分别位于 `[rbp - ?]`，以及 `sizeof(packet_t)` 是多少？
2. 如果攻击者能向 `pkt.payload` 连续写入 **36 字节**可控数据（超出 20 字节容量 16 字节），它能否同时篡改 `is_valid` 和 `cb`？这次越界写入会触发 `__stack_chk_fail` 吗？为什么？

<details><summary>点击查看参考答案与解析</summary>

1. **逐字段计算偏移与栈地址（`&pkt = rbp - 0x30`）**：
   - `magic`（`int`，4B，对齐 4）：偏移 `+0x00` → **`[rbp-0x30]`**（占 `-0x30 .. -0x2d`）
   - `payload[20]`（`char[20]`，20B，对齐 1）：偏移 `+0x04` → **`[rbp-0x2c]`**（占 `-0x2c .. -0x19`）
   - 下一个累计偏移为 `+0x04 + 0x14 = +0x18`（24），恰好是 8 的整数倍，**无需内部填充**！
   - `is_valid`（`long long`，8B，对齐 8）：偏移 `+0x18` → **`[rbp-0x18]`**（占 `-0x18 .. -0x11`）
   - `cb`（64 位函数指针，8B，对齐 8）：偏移 `+0x20` → **`[rbp-0x10]`**（占 `-0x10 .. -0x09`）
   - 总大小 `sizeof(packet_t)` = `0x28` = **40 字节**（`40` 是最大对齐 `8` 的整数倍，无尾部填充）。

2. **越界 36 字节写入落点与 Canary 判定**：
   - 写入起点为 `&pkt.payload = rbp - 0x2c`，连续写入 36（`0x24`）字节，覆盖闭区间 **`[rbp-0x2c .. rbp-0x09]`**：
     - 前 20 字节填满 `payload[0..19]`（`-0x2c .. -0x19`）；
     - 第 21–28 字节精准覆写 **`is_valid`**（`-0x18 .. -0x11`）；
     - 第 29–36 字节精准覆写函数指针 **`cb`**（`-0x10 .. -0x09`）。
   - **不会触发 `__stack_chk_fail`！** 因为 Stack Canary 位于 `[rbp-0x08 .. rbp-0x01]`，这次 36 字节溢出恰好停在 `[rbp-0x09]`，丝毫未触碰 Canary！如果在函数返回前执行了 `pkt.cb()`，攻击者就能在 Canary 完好无损的情况下直接劫持程序控制流（典型的 **Intra-Object Overflow**）。

</details>

---

### 练习 2：看汇编反推编译特征（Windows x64 保留 `RBP` 帧指针 + `packed` + `sret` 综合识图）

你在分析一段无符号 **Windows x64** 反汇编（保留 `RBP` 帧指针，与 GCC `ms_abi -O0` 输出风格一致）时，发现某函数 `sub_140001200` 的关键片段如下：

```asm
sub_140001200:
    push   rbp
    mov    rbp, rsp
    sub    rsp, 0x20
    mov    QWORD PTR [rbp+0x10], rcx
    mov    BYTE PTR  [rbp-0x18], 0x50
    mov    DWORD PTR [rbp-0x17], 0x00001f90
    mov    WORD PTR  [rbp-0x13], 0x0001
    mov    rax, QWORD PTR [rbp+0x10]
    mov    edx, DWORD PTR [rbp-0x18]
    mov    DWORD PTR [rax], edx
    mov    edx, DWORD PTR [rbp-0x15]
    mov    DWORD PTR [rax+0x3], edx
    mov    rax, QWORD PTR [rbp+0x10]
    leave
    ret
```

请逐一回答：
1. `mov QWORD PTR [rbp+0x10], rcx` 正在往栈上的什么区域写入？`RCX` 里装的是什么角色的值？
2. 观察 `[rbp-0x18]`、`[rbp-0x17]`、`[rbp-0x13]` 的偏移规律与宽度，判断局部结构体有什么特殊编译属性？它总共包含哪 3 个字段、实际占用多少字节？
3. 为什么结尾用两段重叠的 4 字节拷贝（`[rax]` 与 `[rax+0x3]`）来拷贝该结构体，而不是直接用一条 8 字节 `QWORD` 写入？且拷贝完成后为何还要再次执行 `mov rax, QWORD PTR [rbp+0x10]`？

<details><summary>点击查看参考答案与解析</summary>

1. **`[rbp+0x10]` 与 `RCX` 的身份**：
   - 在 Windows x64 调用约定中，`[rbp+0x00]` 是 Saved `RBP`，`[rbp+0x08]` 是返回地址，**`[rbp+0x10 .. rbp+0x2f]` 是调用者预留的 32 字节 Shadow Space（Home Space）**。
   - `RCX` 是 Windows x64 的第 1 参数，结合末尾将结果写入调用者缓冲区（`[rax]`，即 `[rcx]`）又原样返回给 `RAX` 的行为，可确认为**按值返回结构体的隐藏返回指针（`sret`）**。

2. **结构体属性与字段布局还原（以 `&s = rbp - 0x18` 为基准）**：
   - `+0x00`（`[rbp-0x18]`）：`BYTE PTR`（1 字节 `uint8_t` / `char`）= `0x50`（`'P'`）
   - `+0x01`（`[rbp-0x17]`）：`DWORD PTR`（4 字节 `uint32_t` / `int`）= `0x1f90`（十进制 `8080`）
   - `+0x05`（`[rbp-0x13]`）：`WORD PTR`（2 字节 `uint16_t` / `short`）= `0x0001`
   - 4 字节整数和 2 字节整数全部落在**奇数偏移**（`+0x01`、`+0x05`），说明结构体定义了 **`#pragma pack(1)` / `__attribute__((packed))`**！总大小为 `1 + 4 + 2 = 7` 字节（占 `[rbp-0x18 .. rbp-0x12]`）。（正因 7 字节不是 Windows x64 允许寄存器返回的 `1/2/4/8` 字节大小，Windows x64 才会被迫走 `sret` 隐藏指针返回！）

3. **为何采用两段重叠 `DWORD` 拷贝 7 字节，并再次执行 `mov rax, QWORD PTR [rbp+0x10]`**：
   - 调用者提供的 `sret` 目标缓冲区大小严格只有 7 字节（`[rax+0x0 .. rax+0x6]`），若直接发射 8 字节 `QWORD` 写入就会向 `[rax+0x7]` 造成 **1 字节越界写**，可能踩坏相邻局部变量。因此真实编译器（如 GCC `ms_abi`）会生成两段重叠的 4 字节拷贝——先搬运 `[rbp-0x18 .. rbp-0x15]` 到 `[rax+0x0 .. rax+0x3]`，再搬运 `[rbp-0x15 .. rbp-0x12]` 到 `[rax+0x3 .. rax+0x6]`（偏移 `+0x3` 处重叠 1 字节，精准覆盖全部 7 字节且绝不越界；部分编译器也会发射 `4+2+1` 字节分段拷贝）。
   - Windows x64 ABI 明确规定：使用 `sret` 隐藏指针按值返回结构体时，被调函数必须在返回前把该隐藏指针原封不动地放入 **`RAX`** 交还调用者（虽然这里 `RAX` 原本已等于它，但未优化编译会在每条 C/IR 语句间重新加载）。

</details>

---

### 练习 3：亲手实验验证 `-O2` 逃逸分析与 `volatile` 阻止优化

在本地 `/tmp` 目录下编写一段包含 `mystruct_t` 的测试代码，对比以下两个函数在 `gcc -O2 -fno-stack-protector` 下的反汇编差异，并解释原因：
- 函数 A：`short f_const(void)`（即本课的 `struct_local`，不把 `&foo` 传出去，也不加 `volatile`）
- 函数 B：`short f_volatile(void)`（仅把声明改为 `volatile mystruct_t foo;`，其余代码完全不变）

<details><summary>点击查看参考答案与解析</summary>

可在终端执行以下一次性验证命令（结束后自动清理 `/tmp` 临时文件）：

```bash
cat << 'EOF' > /tmp/ex3_vol.c
typedef struct { int a; short b[6]; long long c; } mystruct_t;

short f_const(void) {
    mystruct_t foo;
    foo.a = 0x100d; foo.c = 0xd00d;
    foo.b[1] = foo.a; foo.b[4] = foo.b[1] + foo.c;
    return foo.b[4];
}

short f_volatile(void) {
    volatile mystruct_t foo;
    foo.a = 0x100d; foo.c = 0xd00d;
    foo.b[1] = foo.a; foo.b[4] = foo.b[1] + foo.c;
    return foo.b[4];
}
EOF
gcc -O2 -fno-stack-protector -mno-red-zone -c /tmp/ex3_vol.c -o /tmp/ex3_vol.o
objdump -d -M intel --no-show-raw-insn /tmp/ex3_vol.o
rm -f /tmp/ex3_vol.c /tmp/ex3_vol.o
```

**观察与原理分析**：
- **`f_const`**：在 `-O2` 下被彻底常量折叠 + 死存储消除，仅剩 `mov eax, 0xffffe01a; ret`，栈上完全不分配结构体。
- **`f_volatile`**：即使开到 `-O2`，因为 `volatile` 向编译器宣告“对该结构体内存的每一次读写都具有硬件可见的副作用，禁止缓存到寄存器或删除”，编译器**必须老老实实在栈上分配 24 字节结构体**并忠实发射每一条 `mov DWORD/QWORD/WORD PTR [rsp+...]` 指令！在做汇编教学实验或编写微基准测试（Microbenchmark）时，给局部结构体加 `volatile` 或将其地址传给外部 `noinline` 函数，正是防止编译器把实验代码“优化没了”的黄金技巧。

</details>

<!-- NEXT_STEP_NAV_START -->
---

> ⬅️ 上一课：[结构体局部变量的汇编逐行拆解与栈帧演变](./20-local-variables-structlocalvariable-c-explanation-architec.md) ｜ 📖 [本课目录](./README.md) ｜ ➡️ 下一课：[函数参数传递入门与双平台 ABI 预演](./22-function-parameters-pass1parameter-c-intro-architecture-10.md)
