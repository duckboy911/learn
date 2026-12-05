# 第 46 课：ShiftExample1.c 逐行反汇编拆解与位移编译器惯用法（Bit Shifting: ShiftExample1.c Explanation）

> 📍 **当前位置**：[首页](../../README.md) › [🧭 通关向导](../../LEARNING-PATH.md) › [阶段 2](../README.md) › [2.1 x86-64 汇编主课（OST2 Arch1001）](./README.md) › 第 46 / 69 课

> | 项目 | 内容 |
> | :--- | :--- |
> | **所属阶段** | [阶段 2：汇编入门（x86-64 主线 & ARM 选修）](../README.md) |
> | **所属课程** | [2.1 x86-64 汇编主课 — OST2 Architecture 1001](./README.md)（第 46 / 69 课） |
> | **原视频 / 课程直达** | [YouTube 第 46 课原视频](https://www.youtube.com/watch?v=14w-KbZ10vk&list=PLUFkSN0XLZ-m9B0DhHjkXd8foIMuZO1Gd&index=46) ｜ [OST2 官网课程主页](https://ost2.fyi/Arch1001) |
> | **时长 / 章节范围** | `0:24`（Bit Shifting 位移模块 — `ShiftExample1.c` 精讲、机器码剖析与逆向延伸篇） |
> | **前置知识** | 第 45 课（`SHL`/`SHR` 位移原理、`CL` 计数规则、硬件计数掩码、`RFLAGS` 精确规范及 `ShiftExample1.c` 手算预测）、第 27 课（Linux System V AMD64 与 Windows x64 调用约定） |
> | **资料溯源与严谨度** | 基于本集原视频元数据与对应核心逆向技术原理编写，原样本逐帧细节与偏移请对照原视频；本文所有 Intel/AT&T 反汇编、机器码字节（`D1`/`C1`/`D3` 家族）、GDB 栈内存与 `eflags` 快照、`-O2` 优化及双平台 ABI 对照均基于第 45 课等价教学代码 `ShiftExample1.c` 及扩展实验在本地 Linux x86-64 GCC 13（`-O0` / `-O2` / `ms_abi`）+ `objdump` + GDB 环境下实测采集，并同步说明 Windows MSVC `/Od` 风格差异。 |

---

## 本节学习目标

完成本课的逐行反汇编核对、GDB 动态验证与编译器位移惯用法剖析后，你应当能够做到：

1. **逐条读懂 `ShiftExample1.c` 的完整 Intel / AT&T 反汇编与三大移位机器码家族**：建立 C 语言无符号 `<<`/`>>` 与 `shl`/`shr` 的一一对应直觉，并能一眼分辨操作码 **`D1`（隐含移位 1 位）**、**`C1`（8 位立即数）**、**`D3`（动态 `CL` 寄存器）** 以及 ModR/M 扩展字段 **`/4`（`SHL`）** 与 **`/5`（`SHR`）**。
2. **用 GDB 实时追踪位移中的栈帧与 `RFLAGS` 演变**：亲自核对每一步位移后的小端序栈内存值、验证最后滑出边界的比特准确落入 **`CF`**，并直击 **`OF`** 在 `count == 1` 时严格遵循规范、而在 `count > 1` 时呈现未定义行为的现场证据。
3. **打通 `-O2` 常量折叠与跨平台 ABI 经典的 `ECX`/`CL` 寄存器撞车问题**：彻底看懂为什么同一个动态位移函数 `shift_var(val, cnt)` 在 Linux System V AMD64（`EDI/ESI`）下只需直接加载 `CL`，而在 Windows x64（`ECX/EDX` + 32 字节 Shadow Space）下必须先把第 1 参从 `ECX` 腾挪到 `EAX` 后再装入 `CL`。
4. **提前练就识破“隐式位移”的逆向慧眼（衔接第 47 课 `ShiftExample2Unsigned.c`）**：识别编译器在 C 源码根本没写 `<<`/`>>` 时自动生成的无符号 `* 2^n` / `/ 2^n`（`shl`/`shr` 与 `lea` 替代）、位域拆包（`shr` + `movzx`）、C 循环移位融合（`rol`）以及 DJB2 哈希（`shl 5 + add`）等高频模式。

---

## 核心英文术语对照表

| 英文术语 | 中文含义 | 本课核心理解 |
| :--- | :--- | :--- |
| **Implicit-One Encoding (`D1`)** | 隐含移位 1 位编码 | 专用于 `shl/shr r/m32, 1` 的短操作码 `D1`，无需额外跟随 1 字节立即数，节省代码体积 |
| **Immediate Shift Encoding (`C1`)** | 立即数位移编码 | 专用于 `shl/shr r/m32, imm8` 的操作码 `C1`，末尾附带 1 字节无符号移位次数（如 `c1 65 fc 04`） |
| **Variable `CL` Encoding (`D3`)** | 动态 `CL` 位移编码 | 专用于 `shl/shr r/m32, cl` 的操作码 `D3`，移位次数在运行时由 `RCX` 最低字节 `CL` 提供 |
| **ModR/M Opcode Extension (`/4`, `/5`)** | ModR/M 操作码扩展 | 同一组主操作码（`D1/C1/D3`）靠 ModR/M 的 `reg` 3 比特区分具体指令：`/4` (`100`) 为 `SHL`，`/5` (`101`) 为 `SHR` |
| **Read-Modify-Write Shift** | 内存原地读-改-写位移 | x86-64 允许 `shl/shr` 直接修改栈变量内存（如 `shl DWORD PTR [rbp-0x4], 1`），无需先加载到通用寄存器 |
| **Constant Folding** | 常量折叠 | 开启 `-O2` 后，编译器在编译期直接把全部硬编码位移折叠成单条 `mov eax, 0x2` 返回 |
| **Register Conflict / Shuffling** | 寄存器冲突与腾挪 | Windows x64 第 1 参占用 `ECX` 与 `shl/shr ..., cl` 冲突，编译器须先 `mov eax, ecx` 再 `mov ecx, edx` |
| **Shadow Space (Home Space)** | 影子空间 | Windows x64 调用约定要求调用者在 `call` 前于栈顶预留的 32 字节（`0x20`）空间，Linux 无此要求 |
| **Strength Reduction** | 强度削减 | 编译器将昂贵的无符号 `x * 16U` / `x / 8U` 替换为 1 周期的 `shl eax, 4` / `shr edi, 3`（第 47 课核心主题） |
| **Bitfield Extraction** | 位域提取 | 结合 `shr` 右移对齐与 `and`（或 `movzx` 零扩展）从整数内部剥离指定比特区间的经典模式 |
| **Zero-Extending Move (`MOVZX`)** | 零扩展传送指令 | 如 `movzx eax, dil` 将 8 位寄存器的值零扩展写入 32 位 `EAX`，常被编译器用来替代 `and reg, 0xff` |
| **Rotate Left (`ROL`)** | 循环左移指令 | 最高位移出后同时回填到最低位（无比特丢失）；编译器会自动将 `(x << k) \| (x >> (32-k))` 融合为 `rol` |

---

## 一、`ShiftExample1.c` 完整反汇编逐行拆解（Intel、AT&T 与机器码对照）

回顾我们在第 45 课编写并完成纸面手算预测的等价教学代码 `ShiftExample1.c`：

```c
// ShiftExample1.c — 等价可复现教学示例
#include <stdint.h>

int main(void) {
    uint32_t a = 0x50000005;    // [rbp-0x04]
    uint32_t n = 5;             // [rbp-0x08]

    a = a << 1;                 // 预期：0xa000000a (CF=0, SF=1, OF=1, PF=1)
    a = a >> 1;                 // 预期：0x50000005 (CF=0, SF=0, OF=1, PF=1)
    a = a << 4;                 // 预期：0x00000050 (CF=1, SF=0, PF=1, 高位 0x5 丢失)
    a = a >> n;                 // 预期：0x00000002 (使用 CL=5, CF=1, SF=0, PF=0)

    return (int)a;
}
```

在本地 Linux x86-64 环境关闭优化编译并反汇编：

```bash
gcc -Wall -Wextra -O0 -fno-stack-protector -mno-red-zone -g ShiftExample1.c -o shift1_o0
objdump -d -M intel shift1_o0 | sed -n '/<main>:/,/^$/p'
```

### 1. Intel 语法完整反汇编（含原始机器码字节与逐行中文注释）

```asm
0000000000001129 <main>:
    ; === 函数序言：保存旧帧指针并开辟 16 字节局部栈空间（保证 16 字节栈对齐） ===
    1129:   f3 0f 1e fa             endbr64                                 ; Intel CET 间接分支目标校验
    112d:   55                      push   rbp                              ; 保存调用者 RBP（RSP -= 8）
    112e:   48 89 e5                mov    rbp, rsp                         ; 设置当前栈帧基址 RBP = RSP
    1131:   48 83 ec 10             sub    rsp, 0x10                        ; 开辟 16 字节局部空间（2个 uint32_t 占 8B + 8B 对齐槽）

    ; === 初始化两个 32 位无符号局部变量（留意机器码中的小端序！） ===
    1135:   c7 45 fc 05 00 00 50    mov    DWORD PTR [rbp-0x4], 0x50000005  ; a = 0x50000005（小端序字节: 05 00 00 50）
    113c:   c7 45 f8 05 00 00 00    mov    DWORD PTR [rbp-0x8], 0x5         ; n = 0x00000005（小端序字节: 05 00 00 00）

    ; === C 语句 1：a = a << 1; ===
    ; 命中隐含移位 1 位专用操作码 D1 /4，直接对栈变量 [rbp-0x4] 原地读-改-写！
    1143:   d1 65 fc                shl    DWORD PTR [rbp-0x4], 1           ; ★ a: 0x50000005 -> 0xa000000a (CF=0, SF=1, OF=1)

    ; === C 语句 2：a = a >> 1; ===
    ; 命中隐含移位 1 位专用操作码 D1 /5（仅 ModR/M 字节从 0x65 变为 0x6d！）
    1146:   d1 6d fc                shr    DWORD PTR [rbp-0x4], 1           ; ★ a: 0xa000000a -> 0x50000005 (CF=0, SF=0, OF=1)

    ; === C 语句 3：a = a << 4; ===
    ; 次数为非 1 常量，切换为立即数操作码 C1 /4 ib，末尾多出 1 字节立即数 0x04！
    1149:   c1 65 fc 04             shl    DWORD PTR [rbp-0x4], 0x4         ; ★ a: 0x50000005 -> 0x00000050 (CF=1, 高半字节丢失!)

    ; === C 语句 4：a = a >> n; ===
    ; 移位次数来自局部变量 n，CPU 严禁直接 shr [rbp-0x4], [rbp-0x8]，必须先经 EAX -> ECX 装入 CL！
    114d:   8b 45 f8                mov    eax, DWORD PTR [rbp-0x8]         ; EAX = n = 5（高 32 位自动清零）
    1150:   89 c1                   mov    ecx, eax                         ; ECX = 5（于是最低 8 位 CL = 5）
    1152:   d3 6d fc                shr    DWORD PTR [rbp-0x4], cl          ; ★ 命中操作码 D3 /5！a: 0x00000050 -> 0x00000002 (CF=1)

    ; === C 语句 5：return (int)a; 与函数尾声 ===
    1155:   8b 45 fc                mov    eax, DWORD PTR [rbp-0x4]         ; 将返回值 0x2 载入 EAX（RAX = 0x00000000_00000002）
    1158:   c9                      leave                                   ; 等价于 mov rsp, rbp; pop rbp
    1159:   c3                      ret                                     ; 返回调用者
```

整段函数的数据状态流转与标志位演化可以通过下方 Mermaid 流程图一目了然地串起来：

```mermaid
flowchart TD
    P["序言与初始化: a = 0x50000005, n = 5"] --> S1["d1 65 fc: shl [rbp-0x4], 1 -> a = 0xa000000a, CF=0, SF=1, OF=1"]
    S1 --> S2["d1 6d fc: shr [rbp-0x4], 1 -> a = 0x50000005, CF=0, SF=0, OF=1"]
    S2 --> S3["c1 65 fc 04: shl [rbp-0x4], 0x4 -> a = 0x00000050, CF=1, 高位截断"]
    S3 --> S4["mov ecx, n 后 d3 6d fc: shr [rbp-0x4], cl -> a = 0x00000002, CF=1, PF=0"]
    S4 --> E["mov eax, [rbp-0x4] 返回 0x2 并 leave/ret"]
```

### 2. 顺手对照：AT&T 语法版本（默认 `objdump` / GDB 视图防晕车）

如果你在终端忘了加 `-M intel`，看到的 AT&T 语法对照如下（请特别留意移位次数在**左侧**、内存目标在**右侧**，且带有 32 位 `l` 宽度后缀）：

```asm
    ; Intel 语法                            | AT&T 语法（源/次数在前，目标在后！）
    shl    DWORD PTR [rbp-0x4], 1           ; shll   $1, -0x4(%rbp)
    shr    DWORD PTR [rbp-0x4], 1           ; shrl   $1, -0x4(%rbp)
    shl    DWORD PTR [rbp-0x4], 0x4         ; shll   $0x4, -0x4(%rbp)
    mov    eax, DWORD PTR [rbp-0x8]         ; mov    -0x8(%rbp), %eax
    mov    ecx, eax                         ; mov    %eax, %ecx
    shr    DWORD PTR [rbp-0x4], cl          ; shrl   %cl, -0x4(%rbp)
```

### 3. 逆向加分项：一眼看穿三大移位机器码家族（`D1` / `C1` / `D3`）与 ModR/M 比特差

把上面 4 条核心位移指令的原始机器码并排放在一起，你会发现 Intel 指令编码惊人的对称美学：

| 指令（Intel） | 机器码字节 | 字节数 | 主操作码含义 | ModR/M 字节二进制拆解 (`mod \| reg \| rm`) |
| :--- | :--- | :---: | :--- | :--- |
| `shl DWORD PTR [rbp-0x4], 1` | `d1 65 fc` | **3 B** | `D1`：32 位移位 **隐含次数 1** | `0x65 = 01 \| 100 (/4=SHL) \| 101 (rbp+disp8)` |
| `shr DWORD PTR [rbp-0x4], 1` | `d1 6d fc` | **3 B** | `D1`：32 位移位 **隐含次数 1** | `0x6d = 01 \| 101 (/5=SHR) \| 101 (rbp+disp8)` |
| `shl DWORD PTR [rbp-0x4], 0x4` | `c1 65 fc 04` | **4 B** | `C1`：32 位移位 **显式 `imm8`** | `0x65 = 01 \| 100 (/4=SHL) \| 101` + `04` |
| `shr DWORD PTR [rbp-0x4], cl` | `d3 6d fc` | **3 B** | `D3`：32 位移位 **动态 `CL`** | `0x6d = 01 \| 101 (/5=SHR) \| 101` |

仔细看第 1 行与第 2 行：`d1 65 fc` 和 `d1 6d fc` 仅仅相差 **1 个比特**（ModR/M 的 Bit 3：`100` 表示 `/4 = SHL`，`101` 表示 `/5 = SHR`；而第 48 课将学到的算术右移 `SAR` 正好占着旁边的 `/7 = 111`，即 `0x7d`）！末尾的 `fc` 则是带符号 8 位偏移 `-4`（`0xfc = -4`）。

> [!TIP]
> **逆向视角衔接：用 `mov ecx, ...; shl/shr ..., cl` 瞬间锁定动态位流/压缩/加密代码！**
> 在日常二进制分析中，普通的数组缩放和结构体位域拆包几乎永远是**编译期常量移位**（`shl/shr ..., imm8`）。一旦你在函数循环体中频频撞见 `mov ecx, ...` 紧跟 `shl/shr reg, cl`（机器码特征 `d3 ...`），说明移位位数是在**运行时动态变化**的——这几乎是**位流解码器（Bit-Stream Reader，如 PNG/ZIP/Huffman/LZ77）**、**可变轮次密码算法**或 **CTF 自定义混淆虚拟机**的典型指纹！

---

## 二、栈帧内存布局与 GDB 逐指令实测：`CF`/`OF`/`SF`/`PF` 动态铁证

### 1. `main` 函数局部栈帧布局图（高地址在上，低地址在下）

执行完序言与两条变量初始化后，栈帧内 16 字节局部区域的精确布局如下（每格 4 字节 / 1 个 `DWORD`）：

```text
高地址
+--------------------------------------------+
|  返回地址 Return Address     (8 字节)      |  [rbp + 0x08]
+--------------------------------------------+
|  调用者保存的旧 RBP          (8 字节)      |  [rbp + 0x00]  <-- RBP 指向此处
+--------------------------------------------+
|  局部变量 a (动态演变，4 字节)             |  [rbp - 0x04]  0x50000005 -> 0xa000000a
|                                            |                -> 0x50000005 -> 0x00000050
|                                            |                -> 0x00000002
+--------------------------------------------+
|  局部变量 n = 0x00000005     (4 字节)      |  [rbp - 0x08]  字节: 05 00 00 00
+--------------------------------------------+
|  未用栈槽（16B 对齐填充）    (4 字节)      |  [rbp - 0x0c]  保留旧栈残留值
+--------------------------------------------+
|  未用栈槽（16B 对齐填充）    (4 字节)      |  [rbp - 0x10]  <-- RSP 指向此处（16 字节对齐）
+--------------------------------------------+
低地址
```

### 2. 本地 GDB 逐指令实测命令与真实输出

使用 GDB 批处理模式单步穿过全部 4 条位移指令，每一步同步转储 `[rbp-0x10]` 起的 4 个 32 位栈字（按低地址到高地址依次是 `[rbp-0x10]`、`[rbp-0x0c]`、`n=[rbp-0x08]`、`a=[rbp-0x04]`）以及 `eflags`：

```bash
gdb -batch -ex "set disassembly-flavor intel" \
  -ex "b *main+4" -ex "run" \
  -ex "ni" -ex "ni" -ex "ni" -ex "ni" -ex "ni" \
  -ex "x/i \$rip" -ex "x/4wx \$rbp-0x10" -ex "info registers rax rcx eflags" \
  -ex "ni" -ex "x/i \$rip" -ex "x/4wx \$rbp-0x10" -ex "info registers eflags" \
  -ex "ni" -ex "x/i \$rip" -ex "x/4wx \$rbp-0x10" -ex "info registers eflags" \
  -ex "ni" -ex "x/i \$rip" -ex "x/4wx \$rbp-0x10" -ex "info registers eflags" \
  -ex "ni" -ex "ni" -ex "x/i \$rip" -ex "info registers rax rcx eflags" \
  -ex "ni" -ex "x/i \$rip" -ex "x/4wx \$rbp-0x10" -ex "info registers eflags" \
  -ex "ni" -ex "info registers rax eflags" \
  ./shift1_o0
```

以下为本地真实采集的完整快照（地址因 GDB 默认关闭 ASLR 从 `0x55555555512d` 起）：

```text
=== 初始化完成，即将执行第 1 步 shl ..., 1 ===
=> 0x555555555143 <main+26>:  shl    DWORD PTR [rbp-0x4], 1
0x7fffffffd1a0:  0xffffd290  0x00007fff  0x00000005  0x50000005
                 [rbp-0x10]  [rbp-0x0c]     (n)         (a)
eflags           0x206       [ PF IF ]

=== 第 1 步后：0x50000005 << 1 = 0xa000000a ===
=> 0x555555555146 <main+29>:  shr    DWORD PTR [rbp-0x4], 1
0x7fffffffd1a0:  0xffffd290  0x00007fff  0x00000005  0xa000000a
eflags           0xa96       [ PF AF SF IF OF ]   <-- ★ CF=0, SF=1, OF=1(规范定义!), PF=1

=== 第 2 步后：0xa000000a >> 1 = 0x50000005 ===
=> 0x555555555149 <main+32>:  shl    DWORD PTR [rbp-0x4], 0x4
0x7fffffffd1a0:  0xffffd290  0x00007fff  0x00000005  0x50000005
eflags           0xa16       [ PF AF IF OF ]      <-- ★ CF=0, SF=0, OF=1(等于原 MSB=1!), PF=1

=== 第 3 步后：0x50000005 << 4 = 0x00000050 ===
=> 0x55555555514d <main+36>:  mov    eax, DWORD PTR [rbp-0x8]
0x7fffffffd1a0:  0xffffd290  0x00007fff  0x00000005  0x00000050
eflags           0xa17       [ CF PF AF IF OF ]   <-- ★ CF=1(最后移出 b28=1!), PF=1; OF 为未定义遗留!

=== 加载 n -> EAX -> ECX 后，即将执行第 4 步 shr ..., cl ===
=> 0x555555555152 <main+41>:  shr    DWORD PTR [rbp-0x4], cl
rax              0x5         5
rcx              0x5         5                    <-- ★ CL = 0x05!
eflags           0xa17       [ CF PF AF IF OF ]   <-- mov 指令不改标志位

=== 第 4 步后：0x00000050 >> 5 = 0x00000002 ===
=> 0x555555555155 <main+44>:  mov    eax, DWORD PTR [rbp-0x4]
0x7fffffffd1a0:  0xffffd290  0x00007fff  0x00000005  0x00000002
eflags           0x213       [ CF AF IF ]         <-- ★ CF=1(最后移出 b4=1!), PF=0(0x02仅1个1!), OF=0(未定义!)

=== 加载返回值 mov eax, [rbp-0x4] 后 ===
rax              0x2         2
eflags           0x213       [ CF AF IF ]
```

### 3. 四步状态演变全景核对表

| 步骤 | 执行指令（Intel） | 变量 `a` 变化（32 位十六进制） | `CL` | `CF` | `OF` | `SF` | `ZF` | `PF` | 实测 `eflags` |
| :---: | :--- | :--- | :---: | :---: | :---: | :---: | :---: | :---: | :--- |
| 初态 | 初始化完成 | `0x50000005` | — | `0` | `0` | `0` | `0` | `1` | `0x206 [ PF IF ]` |
| **1** | `shl [rbp-0x4], 1` | `0xa000000a` | — | `0` | **`1`**（有定义） | **`1`** | `0` | `1` | `0xa96 [ PF AF SF IF OF ]` |
| **2** | `shr [rbp-0x4], 1` | `0x50000005` | — | `0` | **`1`**（有定义） | **`0`** | `0` | `1` | `0xa16 [ PF AF IF OF ]` |
| **3** | `shl [rbp-0x4], 0x4` | `0x00000050` | — | **`1`** | `1`（*未定义*） | `0` | `0` | `1` | `0xa17 [ CF PF AF IF OF ]` |
| **4** | `shr [rbp-0x4], cl` | `0x00000002` | `0x05` | **`1`** | `0`（*未定义*） | `0` | `0` | **`0`** | `0x213 [ CF AF IF ]` |

对照第 45 课的逐比特手算预测——**四个十六进制值以及全部有定义的标志位（`CF`/`OF`/`SF`/`ZF`/`PF`）100% 精准吻合！** 更精彩的是，GDB 实测还现场印证了两个教科书级微架构细节：
1. **为什么第 1、2 步的 `OF = 1` 是“铁律”，而第 3 步 `OF = 1`、第 4 步 `OF = 0` 只是“偶然”？**
   - 第 1 步 `shl 1` 与第 2 步 `shr 1` 都是 `count == 1`，Intel SDM 明确定义 `OF`（符号位从 `0→1` 与原 `MSB=1` 均严格置 `OF=1`）；
   - 第 3 步 `shl 4` 与第 4 步 `shr cl`（`CL=5`）都是 `count > 1`，Intel SDM 明确将 `OF` 标记为 **Undefined**（同样，第 1–4 步中出现的 `AF=1` 也是 Undefined 标志位在本机 CPU 硬件实现上的顺带结果，切勿在程序逻辑中依赖它！）。
2. **第 3 步实证“最后移出比特进 `CF`”与“高位永久截断”**：
   - `0x50000005` 高 4 位是 `0101`，左移 4 位时依次滑出 `b31=0 → b30=1 → b29=0 → b28=1`，最终留在 `CF` 的正是第 4 次滑出的 `b28 = 1`（`eflags` 末位从 `6` 跃升为 `7`），同时高半字节 `0x5` 彻底消失，内存变为 `0x00000050`。

---

## 三、优化对比（`-O0` vs `-O2`）与跨平台 ABI 经典碰撞：Linux System V vs Windows x64

### 1. 开启 `-O2` 优化后 `ShiftExample1.c` 发生了什么？

同样把 `ShiftExample1.c` 交给 `gcc -O2` 编译并反汇编：

```bash
gcc -Wall -Wextra -O2 -fno-stack-protector ShiftExample1.c -o shift1_o2
objdump -d -M intel shift1_o2 | sed -n '/<main>:/,/^$/p'
```

实测结果再次上演经典的**常量折叠（Constant Folding）**：

```asm
0000000000001040 <main>:
    1040:   f3 0f 1e fa         endbr64
    1044:   b8 02 00 00 00      mov    eax, 0x2    ; ★ 全部 4 步位移在编译期直接算完，运行期只剩 1 条 mov！
    1049:   c3                  ret
```

### 2. 当改为运行时参数：两大 64 位 ABI 遇上 `CL` 的“寄存器撞车”实测！

一旦输入改为外部函数参数（编译器无法在编译期预知），动态位移 `val << cnt` 就会暴露出 **Linux System V AMD64** 与 **Windows x64（`ms_abi`）** 之间一段极其经典的寄存器碰撞。我们在本地编写 `ShiftParams.c` 并同时以两种 ABI 在 `-O2` 下编译实测：

```c
// ShiftParams.c 节选 — 对比动态位移在 Linux System V AMD64 与 Windows x64 下的寄存器调度差异
#include <stdint.h>

__attribute__((noinline))
uint32_t shift_var_sysv(uint32_t val, uint32_t cnt) {
    return val << cnt;          // Linux System V: val=EDI, cnt=ESI
}

__attribute__((noinline, ms_abi))
uint32_t shift_var_win64(uint32_t val, uint32_t cnt) {
    return val << cnt;          // Windows x64:    val=ECX (与 CL 撞车!), cnt=EDX
}
```

使用 `gcc -Wall -Wextra -O2 -fno-stack-protector ShiftParams.c -o shift_params_o2` 得到的实测反汇编对照如下：

#### A. Linux System V AMD64 实测反汇编（`EDI=val`, `ESI=cnt`）

```asm
00000000000011b0 <shift_var_sysv>:
    11b0:   f3 0f 1e fa     endbr64
    11b4:   89 f8           mov    eax, edi         ; EAX = val (来自第 1 参 EDI)
    11b6:   89 f1           mov    ecx, esi         ; ECX = cnt (来自第 2 参 ESI -> 设定 CL!)
    11b8:   d3 e0           shl    eax, cl          ; ★ D3 E0: 执行 val << CL，结果直接留在返回值寄存器 EAX!
    11ba:   c3              ret
```

#### B. Windows x64（`ms_abi` / MSVC x64）实测反汇编（`ECX=val`, `EDX=cnt`）

```asm
00000000000011c0 <shift_var_win64>:
    11c0:   f3 0f 1e fa     endbr64
    11c4:   89 c8           mov    eax, ecx         ; ★ 关键保命顺序！必须先把占着 ECX 的 val 挪进 EAX！
    11c6:   89 d1           mov    ecx, edx         ; ★ 腾出 ECX 后，再把第 2 参 cnt 从 EDX 搬进 ECX（设定 CL）
    11c8:   d3 e0           shl    eax, cl          ; ★ D3 E0: 执行 val << CL，结果留在 EAX 返回！
    11ca:   c3              ret
```

同时对比 `main` 调用 `shift_var_win64(0x12345678U, 4U)` 时在调用现场生成的真实栈操作：

```asm
    1052:   ba 04 00 00 00          mov    edx, 0x4            ; 第 2 参 cnt = 4 -> EDX
    ...
    105c:   48 83 ec 20             sub    rsp, 0x20           ; ★ 严格为 Windows x64 预留 32 字节 Shadow Space！
    1060:   b9 78 56 34 12          mov    ecx, 0x12345678     ; 第 1 参 val -> ECX
    ...
    106d:   e8 4e 01 00 00          call   11c0 <shift_var_win64>
    ...
    1075:   48 83 c4 20             add    rsp, 0x20           ; 回收 32 字节 Shadow Space
```

用一张 ASCII 寄存器流向图直观定格这场“撞车化解”：

```text
[Linux System V AMD64]                  [Windows x64 (ms_abi)]
  val: EDI -----> EAX                     val: ECX -----> EAX   (第1步：先撤离 ECX！)
                    \                                       \
  cnt: ESI -> ECX(CL) +-> shl eax, cl     cnt: EDX -> ECX(CL) +-> shl eax, cl (第2步：再覆盖 ECX！)
```

### 3. MSVC `/Od`（OST2 原课环境）与 GCC `-O0` 风格差异速查

如果你对照原视频在 Windows Visual Studio（`Debug / x64 /Od`）中复现 `ShiftExample1.c`，会看到以下两点常见外观差异，底层行为完全一致：
1. **栈基址不同**：MSVC `/Od` 常采用无帧指针模式（仅 `sub rsp, 0x18` 或 `0x28`），通过 **`[rsp+0x00]`** 正偏移读写局部变量 `a` 和 `n`；GCC `-O0` 则通过 **`[rbp-0x04]`** 负偏移寻址。
2. **展开风格不同**：MSVC `/Od` 对 `a = a << 4;` 往往更倾向于展开成三段式（`mov eax, [rsp+...]` → `shl eax, 4` → `mov [rsp+...], eax`），而 GCC `-O0` 直接发射单条内存读-改-写指令 `shl DWORD PTR [rbp-0x4], 0x4`。

---

## 四、逆向核心洞察：C 源码没写 `<<` / `>>`，汇编为何却满屏 `shl` / `shr`？

原视频《`ShiftExample1.c Explanation`》全长只有极其干脆的 `0:24`——正如第 40 课《`BooleanBecause.c Explanation`》的节奏一样，Xeno Kovah 确认了“显式 C 位移 `<<` / `>>` 在未优化汇编中干净利落地一对一映射为 `shl` / `shr`”之后，立刻为你推开了通往真实逆向工程的大门（并无缝衔接第 47 课 `ShiftExample2Unsigned.c`）：

> **逆向读汇编的真正难点，从来不是看懂显式的 `<<` / `>>`，而是识别那些 C 源码一行位移都没写、却被编译器偷偷翻译成 `shl` / `shr` / `lea` / `rol` 的代码！**

下面我们把来自本地 `ShiftParams.c` 与 `idioms.c`（均为 `gcc -O2` 实测反汇编）的 **5 大高频位移编译器惯用法**一次性打包交给你：

### 惯用法 1：无符号 `* 2^n` 与 `/ 2^n` 的强度削减（第 47 课 `ShiftExample2Unsigned.c` 抢先看！）

看下面两个 C 函数——一个写了显式位移，另一个写的是普通乘除法：

```c
uint32_t shift_const_demo(uint32_t x)       { return (x << 4)  ^ (x >> 3);  }
uint32_t implicit_pow2_unsigned(uint32_t x) { return (x * 16U) + (x / 8U);  }
```

实测 `gcc -O2` 反汇编（几乎像双胞胎一样完全镜像！）：

```asm
00000000000011d0 <shift_const_demo>:
    11d4:   89 f8       mov    eax, edi
    11d6:   c1 ef 03    shr    edi, 0x3       ; 显式 x >> 3
    11d9:   c1 e0 04    shl    eax, 0x4       ; 显式 x << 4
    11dc:   31 f8       xor    eax, edi
    11de:   c3          ret

00000000000011e0 <implicit_pow2_unsigned>:
    11e4:   89 f8       mov    eax, edi
    11e6:   c1 ef 03    shr    edi, 0x3       ; ★ 源码写的 x / 8U  -> 编译器替换为 shr edi, 3！
    11e9:   c1 e0 04    shl    eax, 0x4       ; ★ 源码写的 x * 16U -> 编译器替换为 shl eax, 4！
    11ec:   01 f8       add    eax, edi
    11ee:   c3          ret
```

### 惯用法 2：`x * 8U`（或 `x << 3`）有时甚至不生成 `shl`，而是生成 `lea`！

实测 `uint32_t mul8_unsigned(uint32_t x) { return x * 8U; }` 在 `gcc -O2` 下的汇编：

```asm
0000000000000000 <mul8_unsigned>:
    0:   f3 0f 1e fa             endbr64
    4:   8d 04 fd 00 00 00 00    lea    eax, [rdi*8+0x0]  ; ★ 用 1 条 lea 同时搞定“从 RDI 复制到 EAX + 左移 3 位”！
    b:   c3                      ret
```

为什么编译器对 `<< 1`（`*2`）、`<< 2`（`*4`）、`<< 3`（`*8`）偏爱 `lea`？因为 x86 内存寻址缩放因子原生支持 `1/2/4/8`，一条 `lea eax, [rdi*8]` 不仅能同时完成复制与移位（省掉一条 `mov eax, edi`），而且**绝不修改 `RFLAGS`**！而到了 `<< 4`（`*16`）超出缩放因子上限，编译器就会老老实实换回 `shl eax, 4`。

### 惯用法 3：位域/字节提取 `(ipv4 >> 16) & 0xffU` 化简为 `shr` + `movzx`

实测 `uint32_t extract_byte2(uint32_t ipv4) { return (ipv4 >> 16) & 0xffU; }`：

```asm
00000000000011f0 <extract_byte2>:
    11f4:   c1 ef 10        shr    edi, 0x10      ; 把 Bits 23..16 移到最低字节 DIL
    11f7:   40 0f b6 c7     movzx  eax, dil       ; ★ 用 8 位零扩展 movzx 替代 and edi, 0xff 并直接写入 EAX！
    11fb:   c3              ret
```

### 惯用法 4：C 语言循环移位惯用法直接融合为单条 `ROL` / `ROR`

C 语言标准本身没有内置“循环左移/循环右移”运算符，于是密码学与校验和代码全都手写 `(x << k) | (x >> (32U - k))`。看看现代 GCC `-O2` 的神级识别：

```asm
; C 源码：uint32_t rotate_left_32(uint32_t x, uint32_t k) { return (x << k) | (x >> (32U - k)); }
0000000000001200 <rotate_left_32>:
    1204:   89 f8       mov    eax, edi
    1206:   89 f1       mov    ecx, esi
    1208:   d3 c0       rol    eax, cl        ; ★ 整套“左移+右移+按位或”被直接识别为 1 条循环左移 rol！
    120a:   c3          ret
```

### 惯用法 5：经典字符串哈希（DJB2 `h * 33 + c`）与“双移位清高位”化简

我们在 `idioms.c` 中一并实测了经典的 DJB2 哈希步进 `((h << 5) + h) + c` 和清高字节技巧 `(x << 8) >> 8`：

```asm
0000000000000010 <djb2_step>:
    14:   89 f8             mov    eax, edi
    16:   c1 e0 05          shl    eax, 0x5       ; ★ h * 32
    19:   01 f8             add    eax, edi       ; ★ h * 32 + h = h * 33（DJB2 哈希经典特征！）
    1b:   01 f0             add    eax, esi       ; ★ + c
    1d:   c3                ret

0000000000000020 <clear_top_byte>:
    24:   89 f8             mov    eax, edi
    26:   25 ff ff ff 00    and    eax, 0xffffff  ; ★ 编译器一眼识破 (x << 8) >> 8 等价于清除高 8 位！
    2b:   c3                ret
```

> [!WARNING]
> **常见坑点与避坑指南：反汇编分析位移代码时的三大误判雷区**
> 1. **误判一：把循环移位 `rol`/`ror` 看成逻辑移位 `shl`/`shr`**：两者机器码同属 `D1/C1/D3` 家族且语法几乎一模一样（`d3 c0` 是 `rol eax, cl`，`d3 e0` 是 `shl eax, cl`），但语义天差地别——`shl`/`shr` 会把移出比特永久丢弃并补 `0`，而 `rol`/`ror` 会把移出比特绕回另一端（无比特损失）。在分析加密算法或恶意软件 API 哈希（如经典的 Metasploit `ror13` 哈希！）时看漏一个字母 `o`/`h`，还原出的 Python 解密脚本结果将完全对不上！
> 2. **误判二：以为先左移 `k` 位再右移 `k` 位会抵消还原**：如 `idioms.c` 所证，`(x << 8) >> 8` 绝不是空操作！左移会把高 8 位挤出销毁，右移会用 `0` 填满高 8 位，最终效果等价于 **`x & 0x00ffffff`**（截断/屏蔽高 `k` 位）。在未经 `-O2` 折叠的混淆代码或手动汇编里，这种“一左一右”是极其常见的掩码伪装手法。
> 3. **误判三：在 Windows x64 手写汇编或打补丁时弄反 `ECX`/`EDX` 顺序**：编写动态位移辅助函数时，如果先写了 `mov ecx, edx` 再写 `mov eax, ecx`，原本放在 `ECX` 里的第 1 个参数 `val` 会瞬间被 `cnt` 覆盖销毁，最后算出的其实是 `cnt << cnt`！务必牢记“**先救出 `ECX`，再覆盖 `ECX`**”。

### 承前启后：从“显式位移”迈向第 47 课的无符号乘除优化

回顾第 45–46 课，我们已经完整打通了 `ShiftExample1.c` 的正向与逆向双重视角：不仅能逐条读懂 `D1/C1/D3` 三种编码形式的 `shl`/`shr` 指令、实时追踪栈帧和 `CF`/`OF` 标志位，还能在优化二进制中识别 `lea`、`movzx`、`rol` 与 `shl/shr` 强度削减。

> [!TIP]
> **逆向视角衔接：用 `SHR` vs `SAR` 在无符号二进制里反推变量是否有符号！（第 47–49 课核心枢纽）**
> 当你打开一个被 `strip` 掉全部符号和调试信息的 ELF/PE 二进制文件时，寄存器里放的只是冰冷的 0 和 1，变量原本在 C 源码里是 `unsigned int` 还是 `int` 的类型信息早已消失。**右移指令正是恢复变量符号类型最锋利的手术刀之一**：只要在反汇编中看到 **`shr`**（操作码 `d1/c1/d3` 配 `/5`），几乎可以立刻断定该变量在源码中是**无符号类型**（或在做无符号位提取）；而一旦看到 **`sar`**（操作码配 `/7`），则几乎必然对应**有符号整数**！下一课（第 47 课 `ShiftExample2Unsigned.c`）与第 48 课（`ShiftExample3Signed.c`）将沿着这条主线带你彻底吃透无符号与有符号的编译差异。

---

## 课后动手小练习

### 练习 1：从无符号反汇编逆向还原 C 代码并迁移至 Windows x64 ABI

你在逆向分析一个 Linux x86-64（System V AMD64）二进制文件时，提取到如下函数（Intel 语法）：

```asm
mystery_shift:
    mov    eax, edi
    mov    ecx, esi
    shl    eax, cl
    shr    eax, 0x8
    and    eax, 0x0000ffff
    ret
```

请完成以下三项任务：
1. 还原该函数的等价 C 语言原型与函数体。
2. 如果调用者传入 `mystery_shift(0x12345678U, 4U)`，请逐步手算出返回值 `EAX` 的 32 位十六进制结果。
3. 若将此函数移植到 **Windows x64** 调用约定下（且同样优化编译），请写出正确的汇编实现，并说明为何前两行 `mov` 的顺序绝对不能互换。

<details><summary>点击查看参考答案与解析</summary>

1. **还原等价 C 代码**：
   - 在 Linux System V AMD64 下，`EDI` 是第 1 参（`uint32_t a`），`ESI` 是第 2 参（`uint32_t k`），且右移采用逻辑右移 `shr`，说明操作数为无符号类型：
   ```c
   #include <stdint.h>

   uint32_t mystery_shift(uint32_t a, uint32_t k) {
       return ((a << k) >> 8) & 0x0000ffffU;
   }
   ```

2. **逐步手算 `mystery_shift(0x12345678U, 4U)`**：
   - 第 1 步（`shl eax, cl`，`CL = 4`）：`0x12345678 << 4 = 0x23456780`（最高半字节 `0x1` 移出截断，低位补 `0`）。
   - 第 2 步（`shr eax, 0x8`）：`0x23456780 >> 8 = 0x00234567`（低 2 个半字节 `0x80` 移出，高 8 位补 `0`）。
   - 第 3 步（`and eax, 0x0000ffff`）：`0x00234567 & 0x0000ffff = 0x00004567`。
   - 最终返回值：**`EAX = 0x00004567`**。

3. **Windows x64 汇编实现与防覆盖要点**：
   - Windows x64 下第 1 参 `a` 在 **`ECX`**，第 2 参 `k` 在 **`EDX`**。由于 `shl eax, cl` 强制占用 `CL`（`ECX` 低 8 位），**必须先将 `ECX` 中的 `a` 转移到 `EAX`，然后才能把 `EDX` 中的 `k` 装入 `ECX`**：
   ```asm
   mystery_shift_win64:
       mov    eax, ecx          ; ★ 必须先救出第 1 参 a！
       mov    ecx, edx          ; ★ 再把第 2 参 k 装入 ECX (供 CL 使用)
       shl    eax, cl
       shr    eax, 0x8
       and    eax, 0x0000ffff
       ret
   ```
   - 如果把前两行顺序写反成 `mov ecx, edx; mov eax, ecx`，原第 1 参 `a` 会立即丢失，结果将彻底错误！

</details>

---

### 练习 2：机器码家族速辨与标志位诊断

在分析一段原始 Shellcode 字节流时，你解码出下面 4 条指令的机器码和反汇编：

- A：`d1 e0` → `shl eax, 1`
- B：`c1 e8 04` → `shr eax, 0x4`
- C：`d3 e0` → `shl eax, cl`
- D：`d3 c0` → `rol eax, cl`

请回答：
1. 为什么指令 A 只有 2 字节，而功能类似的指令 B 需要 3 字节？
2. 同样是动态以 `CL` 计数，指令 C 与指令 D 在比特边界上的本质差异是什么？如果 `EAX = 0x80000001` 且 `CL = 1`，分别执行 C 和 D 后 `EAX` 各自等于多少？
3. 在执行完指令 B（`shr eax, 0x4`）之后，若紧跟着一条 `jo overflow_handler`，这段汇编存在什么严重架构隐患？

<details><summary>点击查看参考答案与解析</summary>

1. **字节数差异原因**：
   - 指令 A 使用了专为“移位 1 位”设计的隐含操作码 **`D1`**，移位次数 `1` 已经硬编码在操作码本身，无需再附带 1 字节立即数，因此仅需 2 字节（`d1 e0`）。
   - 指令 B 移位 4 位，必须使用通用立即数操作码 **`C1`**，并在末尾追加 1 字节 `imm8`（`0x04`），因此占 3 字节（`c1 e8 04`）。

2. **`shl eax, cl`（C）vs `rol eax, cl`（D）对比（当 `EAX = 0x80000001, CL = 1` 时）**：
   - **指令 C（逻辑左移 `shl`）**：最高位 `b31 = 1` 滑出进入 `CF` 并被丢弃，最低位补 `0` → **`EAX = 0x00000002`**（`CF = 1`）。
   - **指令 D（循环左移 `rol`）**：最高位 `b31 = 1` 滑入 `CF` 的**同时回填到最低位 `b0`**（无比特丢失！）→ **`EAX = 0x00000003`**（`CF = 1`）。

3. **`shr eax, 0x4` 后紧跟 `jo` 的严重隐患**：
   - 根据 Intel SDM 规范，`SHR` 的溢出标志位 **`OF` 仅在移位次数为 `1` 时有明确定义**；当 `count = 4 > 1` 时，`OF` 处于**未定义（Undefined）**状态！紧跟 `jo` 跳转会导致代码在不同型号/微架构的 CPU 上表现出不可预测的分支行为，是典型的架构级 Bug。

</details>

---

### 练习 3：看穿编译器生成的“隐式位移”伪装

在开启 `-O2` 的无符号二进制文件中，你遇到以下 3 个极短的 Linux System V AMD64 片段（`EDI` 为第 1 参，`ESI` 为第 2 参），请分别还原它们最可能对应的**原始 C 语言算术/业务意图**：

- 片段 A：
  ```asm
  mov    eax, edi
  shl    eax, 0x5
  add    eax, edi
  add    eax, esi
  ret
  ```
- 片段 B：
  ```asm
  mov    eax, edi
  shr    eax, 0x4
  ret
  ```
- 片段 C：
  ```asm
  lea    eax, [rdi*8+0x0]
  ret
  ```

<details><summary>点击查看参考答案与解析</summary>

1. **片段 A**：
   - 数学拆解：`EAX = (EDI << 5) + EDI + ESI = 32 * h + h + c = 33 * h + c`。
   - 逆向识别：这是大名鼎鼎的 **DJB2 字符串哈希算法**核心迭代公式 `hash = hash * 33 + c`（在恶意软件 API 哈希解析、哈希表与 CTF 逆向题中出镜率极高！）。

2. **片段 B**：
   - 数学拆解：使用高位补 `0` 的逻辑右移 `shr eax, 4`，等价于无符号整除 `2^4 = 16` → 原始 C 语句大概率是 **`return x / 16U;`**（或 `return x >> 4;`）。
   - 同时由 `shr`（而非 `sar`）可顺藤摸瓜推断：参数 `x` 在源码中大概率声明为 **`unsigned int` / `uint32_t`**（这正是第 47 课 `ShiftExample2Unsigned.c` 将要系统展开的核心技巧！）。

3. **片段 C**：
   - 数学拆解：`lea eax, [rdi*8+0x0]` 把地址计算单元借来算 `EDI * 8` → 原始 C 语句为 **`return x * 8;`**（或 `return x << 3;`）。
   - 编译器选用 `lea` 而非 `mov eax, edi; shl eax, 3`，一条指令同时完成寄存器搬运和左移 3 位，且不破坏 `RFLAGS`。

</details>

<!-- NEXT_STEP_NAV_START -->
---

> ⬅️ 上一课：[位移模块导入与 SHL/SHR 逻辑位移核心指令](./45-bit-shifting-shiftexample1-c-intro-architecture-1001-x86-6.md) ｜ 📖 [本课目录](./README.md) ｜ ➡️ 下一课：[无符号位移与 2 的幂次乘除优化](./47-bit-shifting-shiftexample2unsigned-c-intro-architecture-10.md)
