# 第 56 课：ThereWillBe0xb100d.c 拆解（二）—— 栈帧布局、跨 ABI 寄存器保护、编译器优化与安全防护全透视（Cool Instructions: REP STOS: ThereWillBe0xb100d.c Explanation 2）

> 📍 **当前位置**：[首页](../../README.md) › [🧭 通关向导](../../LEARNING-PATH.md) › [阶段 2](../README.md) › [2.1 x86-64 汇编主课（OST2 Arch1001）](./README.md) › 第 56 / 69 课

> | 项目 | 内容 |
> | :--- | :--- |
> | **所属阶段** | [阶段 2：汇编入门（x86-64 主线 & ARM 选修）](../README.md) |
> | **所属课程** | [2.1 x86-64 汇编主课 — OST2 Architecture 1001](./README.md)（第 56 / 69 课） |
> | **原视频 / 课程直达** | [YouTube 第 56 课原视频](https://www.youtube.com/watch?v=KtErjFkCtp4&list=PLUFkSN0XLZ-m9B0DhHjkXd8foIMuZO1Gd&index=56) ｜ [OST2 官网课程主页](https://ost2.fyi/Arch1001) |
> | **时长 / 章节范围** | `1:12`（Cool Instructions: `REP STOS` 模块 — `ThereWillBe0xb100d.c` 深度解析下篇与本模块收官） |
> | **前置知识** | 第 55 课（`REP STOS` 四要素与 `0xCC` 栈涂色）、第 27 课（Windows x64 与 System V AMD64 调用约定）、第 17–18 课（局部数组与栈帧布局） |
> | **资料溯源与严谨度** | 基于本集原视频元数据与对应核心逆向技术原理编写，原样本逐帧细节与偏移请对照原视频；本文所有 System V AMD64 与 Windows x64（`ms_abi`）反汇编对比、优化形态（`-Os`/`-O2`）、栈金丝雀（`-fstack-protector-strong`）触发实录及 GDB 内存快照，均基于等价教学源码在本地 Linux x86-64 GCC 13.3.0 与 GDB 下实测采集。 |

---

## 本节学习目标

完成本课的跨 ABI 对比、编译器优化拆解与越界写安全实验后，你应当能够做到：

1. **一眼分辨 Windows x64 与 Linux x86-64 下的 `REP STOS` 函数形态**：彻底理解为何在 Windows x64 调用约定中使用 `rep stos` **必须**在函数序言 `push rdi`、尾声 `pop rdi`（并预留 32 字节 Shadow Space），而 Linux System V AMD64 却无需保存 `RDI`。
2. **读懂编译器围绕 `ThereWillBe0xb100d.c` 施展的三种高级变形**：识破 **死存储消除（DSE）**、**尾字节裁剪混合粒度（`rep stosd + stosw + stosb`）** 以及 **SSE 向量化重叠非对齐尾写（`movaps + mov [rsp+0x1f]`）**，不再被 Release 版反汇编中的“神秘消失或变形”迷惑。
3. **建立栈缓冲区边界与安全防线的空间直觉**：精确计算 `buf[39]` 与越界 1 字节 `buf[40]` 在栈帧中的落点，理解 Linux **`-fstack-protector-strong`（`fs:0x28` Stack Canary）** 与 Windows MSVC **`/GS`（`__security_cookie`）**、**`/RTCs`（`_RTC_CheckStackVars`）** 如何在 `rep stos` 初始化的栈帧边缘拦截缓冲区溢出。
4. **完成 `REP STOS` 模块知识闭环并无缝衔接下一课 `REP MOVS`**：建立“单值广播写（`REP STOS` = 硬件 `memset`）”与“源到目的批量搬运（`REP MOVS` = 硬件 `memcpy`）”的统一认知框架。

---

## 核心英文术语对照表

| 英文术语 | 中文含义 | 本课核心理解 |
| :--- | :--- | :--- |
| **Non-Volatile / Callee-Saved** | 非易失 / 被调用者保存寄存器 | 被调用函数若要修改此类寄存器，必须先压栈保存并在返回前还原；Windows x64 把 `RDI`/`RSI` 划归此类 |
| **Volatile / Caller-Saved** | 易失 / 调用者保存寄存器 | 被调用函数可自由覆盖的寄存器；Linux System V AMD64 把 `RDI`/`RSI`/`RCX` 全部划为易失寄存器 |
| **Shadow Space / Home Space** | 影子空间（32 字节） | Windows x64 强制要求调用者在 `call` 前于栈顶预留的 `0x20` 字节区域，供被调函数按需转存 `RCX/RDX/R8/R9` |
| **Byte Broadcast (`0x01010101`)** | 字节广播乘法技巧 | 编译器用 `imul eax, eax, 0x1010101` 把动态单字节参数 `0xXX` 一条指令复制铺满 32 位成 `0xXXXXXXXX` |
| **Dead Store Elimination (DSE)** | 死存储消除 | 编译器发现某次内存写入后从未被读取便离开作用域，直接删掉整段写入（如 `-O2` 删光 `ThereWillBe0xb100d.c` 的 `buf`） |
| **Tail-Byte Trimming** | 尾字节裁剪优化 | 编译器识别到 `memset(buf, 0xcc, 40)` 后紧跟 `buf[39] = 42`，自动将填充长度缩减为 `39` 字节，避免无用覆写 |
| **Overlapping Unaligned Store** | 重叠非对齐尾写 | `-O2` 下用一条宽写入（如 8 字节 `mov [rsp+0x1f], rax`）与前面写入重叠数字节，以省去零碎的 2B/1B 尾部写指令 |
| **Stack Canary / GS Cookie** | 栈金丝雀 / 安全 Cookie | 放置在局部缓冲区与保存寄存器/返回地址之间的随机哨兵值；越界写 `buf[40]` 会先破坏它从而在 `ret` 前触发中止 |
| **Null-Byte Termination (LSB `0x00`)** | 金丝雀最低字节零化 | Linux Stack Canary 故意将最低 1 字节设为 `0x00`，防止 `printf`/`strcpy` 等 C 字符串函数顺带把 Canary 泄露出去 |
| **Runtime Checks (`/RTCs`)** | MSVC 调试期运行时栈检查 | MSVC Debug 在局部数组两侧放置 `0xCC` 保护带，并在函数返回前调用 `_RTC_CheckStackVars` 核验越界破坏 |
| **Off-by-One Overflow** | 差一越界溢出 | 仅越界 1 字节的写入（如对 `char buf[40]` 访问 `buf[40]`），在开启 Stack Canary 时已足以立刻触发 `SIGABRT` |
| **REP MOVS (`memcpy`)** | 重复串移动指令 | 第 57 课主角：把 `[RSI]` 复制到 `[RDI]` 重复 `RCX` 次，是与 `REP STOS` 对称的“硬件 `memcpy`” |

---

## 一、跨平台 ABI 对决：为什么 Windows x64 必须 `push rdi` / `pop rdi`，而 Linux 不需要？

上一课（第 55 课）我们聚焦在 `rep stos DWORD PTR es:[rdi], eax` 本身的微操作机制。但如果你对比 OST2 课程里的 **Windows Visual Studio 反汇编** 与你在 **Linux GCC** 下编译出的反汇编，立刻会发现一个耐人寻味的结构差异：

- 在 **Windows x64** 二进制中，只要某个函数用到了 `rep stos`，函数开头几乎必有一条 **`push rdi`**，结尾必有一条 **`pop rdi`**；
- 而在 **Linux x86-64** 二进制中，同样执行 `rep stos`，函数序言里却**根本看不到 `push rdi` 和 `pop rdi`**！

根源在于两大操作系统遵循的 **x86-64 ABI（Application Binary Interface，应用二进制接口）对 `RDI` 寄存器归属权的规定截然相反**：

| 对比维度 | Windows x64 ABI（MSVC / `ms_abi`） | Linux System V AMD64 ABI（GCC / Clang） |
| :--- | :--- | :--- |
| **前 4/6 个整数参数寄存器** | `RCX`, `RDX`, `R8`, `R9` | `RDI`, `RSI`, `RDX`, `RCX`, `R8`, `R9` |
| **`RDI`（`rep stos` 目的指针）属性** | **Callee-Saved（非易失，必须保存！）** | **Caller-Saved（易失，随意改写！）** |
| **`RSI`（`rep movs` 源指针）属性** | **Callee-Saved（非易失，必须保存！）** | **Caller-Saved（易失，随意改写！）** |
| **`RCX`（`rep` 计数器）属性** | Caller-Saved（但同时是**第 1 参数寄存器**！） | Caller-Saved（同时是第 4 参数寄存器） |
| **调用前栈上 Shadow Space** | **强制预留 `0x20`（32 字节）** | **无 Shadow Space**（但叶函数可用 128B Red Zone） |

### 1. 同源双 ABI 实测实验（GCC 原生 `ms_abi` 对照）

GCC 贴心地提供了 `__attribute__((ms_abi))` 属性，允许我们在同一台 Linux 机器上用同一版编译器分别生成 **纯正的 System V AMD64 代码** 与 **纯正的 Windows x64 ABI 代码**。我们来编译并对比下面两个逻辑完全一致的函数：

```c
// l56_abi.c — 同源对比 Linux System V AMD64 与 Windows x64 ABI 下的 rep stosd
#include <stddef.h>
#include <stdint.h>
#include <string.h>

extern void observe_buf(const char *p, size_t n);

__attribute__((ms_abi))
extern void observe_buf_win64(const char *p, size_t n);

// 版本 1：Linux System V AMD64 ABI（第 1 参 fill_byte 经 DIL 传入）
int fill_and_patch_sysv(uint8_t fill_byte) {
    char buf[40];
    memset(buf, fill_byte, sizeof(buf));
    observe_buf(buf, sizeof(buf));
    buf[39] = 42;
    observe_buf(buf, sizeof(buf));
    return 0xb100d;
}

// 版本 2：Windows x64 ABI（第 1 参 fill_byte 经 CL 传入）
__attribute__((ms_abi))
int fill_and_patch_win64(uint8_t fill_byte) {
    char buf[40];
    memset(buf, fill_byte, sizeof(buf));
    observe_buf_win64(buf, sizeof(buf));
    buf[39] = 42;
    observe_buf_win64(buf, sizeof(buf));
    return 0xb100d;
}
```

使用 `-Os -fno-stack-protector -mno-red-zone -minline-all-stringops -mstringop-strategy=rep_4byte` 编译并反汇编两个函数：

#### 版本 1：`fill_and_patch_sysv`（Linux System V AMD64 实测反汇编）

```asm
0000000000001179 <fill_and_patch_sysv>:
    1179:   f3 0f 1e fa             endbr64
    117d:   53                      push   rbx                              ; 仅保存 RBX（无需 push rdi！）
    117e:   40 0f b6 c7             movzx  eax, dil                         ; ★ System V 第 1 参在 DIL（RDI 低 8 位）
    1182:   b9 0a 00 00 00          mov    ecx, 0xa                         ; 重复次数 = 10（10 × 4B = 40B）
    1187:   be 28 00 00 00          mov    esi, 0x28                        ; 第 2 参 ESI = 40 (sizeof(buf))
    118c:   69 c0 01 01 01 01       imul   eax, eax, 0x1010101              ; ★ 绝妙广播！0x000000cc * 0x01010101 = 0xcccccccc
    1192:   48 83 ec 30             sub    rsp, 0x30                        ; 分配 48B：8B 对齐槽 + 40B buf（无 Shadow Space）
    1196:   48 8d 5c 24 08          lea    rbx, [rsp+0x8]                   ; RBX = &buf[0]
    119b:   48 89 df                mov    rdi, rbx                         ; RDI = &buf[0]
    119e:   f3 ab                   rep stos DWORD PTR es:[rdi], eax        ; ★ 40 字节批量填充
    11a0:   48 89 df                mov    rdi, rbx                         ; 恢复第 1 参 RDI = &buf[0]
    11a3:   e8 af 00 00 00          call   1257 <observe_buf>               ; 调用 observe_buf(RDI=&buf[0], ESI=40)
    11a8:   48 89 df                mov    rdi, rbx                         ; 重新装入第 1 参 RDI
    11ab:   be 28 00 00 00          mov    esi, 0x28                        ; 重新装入第 2 参 ESI
    11b0:   c6 44 24 2f 2a          mov    BYTE PTR [rsp+0x2f], 0x2a        ; buf[39] = 42（[rsp+0x8 + 0x27] = [rsp+0x2f]）
    11b5:   e8 9d 00 00 00          call   1257 <observe_buf>
    11ba:   48 83 c4 30             add    rsp, 0x30                        ; 回收 48 字节栈帧
    11be:   b8 0d 10 0b 00          mov    eax, 0xb100d                     ; 返回 0xb100d
    11c3:   5b                      pop    rbx                              ; 恢复 RBX（无 pop rdi！）
    11c4:   c3                      ret
```

#### 版本 2：`fill_and_patch_win64`（Windows x64 `ms_abi` 实测反汇编）

```asm
00000000000011c5 <fill_and_patch_win64>:
    11c5:   f3 0f 1e fa             endbr64
    11c9:   57                      push   rdi                              ; ★★ Windows x64 核心铁律：RDI 非易失，必须先压栈保存！
    11ca:   0f b6 c1                movzx  eax, cl                          ; ★ Windows x64 第 1 参在 CL（必须赶在 mov ecx, 0xa 覆盖前读走！）
    11cd:   b9 0a 00 00 00          mov    ecx, 0xa                         ; 现在可以安全覆写 ECX 作为 rep 计数（10 轮）
    11d2:   ba 28 00 00 00          mov    edx, 0x28                        ; ★ Windows x64 第 2 参走 EDX = 40（而非 ESI！）
    11d7:   53                      push   rbx                              ; 保存非易失寄存器 RBX
    11d8:   69 c0 01 01 01 01       imul   eax, eax, 0x1010101              ; 单字节广播成 4 字节重复字 0xcccccccc
    11de:   48 83 ec 58             sub    rsp, 0x58                        ; ★★ 分配 88B：0x20 Shadow Space + 0x08 下方对齐 + 0x28 buf + 0x08 上方填充槽
    11e2:   48 8d 5c 24 28          lea    rbx, [rsp+0x28]                  ; buf 被迫抬高到 [rsp+0x28]，避让底部的 32B Shadow Space！
    11e7:   48 89 df                mov    rdi, rbx                         ; RDI = &buf[0]
    11ea:   f3 ab                   rep stos DWORD PTR es:[rdi], eax        ; ★ 40 字节批量填充（会推进 RDI 并归零 RCX）
    11ec:   48 89 d9                mov    rcx, rbx                         ; ★ Windows x64 第 1 参走 RCX = &buf[0]
    11ef:   e8 68 00 00 00          call   125c <observe_buf_win64>         ; 调用 observe_buf_win64(RCX=&buf[0], EDX=40)
    11f4:   48 89 d9                mov    rcx, rbx                         ; 重新装入第 1 参 RCX
    11f7:   ba 28 00 00 00          mov    edx, 0x28                        ; 重新装入第 2 参 EDX
    11fc:   c6 44 24 4f 2a          mov    BYTE PTR [rsp+0x4f], 0x2a        ; buf[39] = 42（[rsp+0x28 + 0x27] = [rsp+0x4f]！）
    1201:   e8 56 00 00 00          call   125c <observe_buf_win64>
    1206:   48 83 c4 58             add    rsp, 0x58                        ; 回收 88 字节栈帧
    120a:   b8 0d 10 0b 00          mov    eax, 0xb100d                     ; 返回 0xb100d
    120f:   5b                      pop    rbx                              ; 恢复 RBX
    1210:   5f                      pop    rdi                              ; ★★ 还原调用者的 RDI！与 11c9 的 push rdi 严格配对！
    1211:   c3                      ret
```

### 2. 双平台栈帧布局并排透视图（ASCII 精确对齐）

把上面两个函数调用 `observe_buf` 瞬间（`RSP` 已满足 16 字节对齐）的栈帧结构并排画在一起，所有神秘偏移立刻一目了然：

```text
    Linux System V AMD64 (sub rsp, 0x30)             Windows x64 ms_abi (sub rsp, 0x58)
    高地址                                            高地址
    +------------------------------------+           +------------------------------------+
    | [rsp+0x38] Saved Return Address 8B |           | [rsp+0x68] Saved Return Address 8B |
    +------------------------------------+           +------------------------------------+
    | [rsp+0x30] Saved RBX            8B |           | [rsp+0x60] Saved RDI (非易失!)  8B |
    +------------------------------------+           +------------------------------------+
    | [rsp+0x2f] buf[39] = 0x2a (42)  1B |           | [rsp+0x58] Saved RBX            8B |
    | [rsp+0x08] buf[0..38] = 0xcc   39B |           +------------------------------------+
    +------------------------------------+           | [rsp+0x50] 对齐/填充槽          8B |
    | [rsp+0x00] 对齐填充槽           8B |           +------------------------------------+
    +------------------------------------+ <-- RSP   | [rsp+0x4f] buf[39] = 0x2a (42)  1B |
                                                     | [rsp+0x28] buf[0..38] = 0xcc   39B |
    总帧跨度 = 8(ret)+8(rbx)+48 = 64B (4x16)         +------------------------------------+
    buf[0]  = [rsp+0x08]                             | [rsp+0x20] 对齐填充槽           8B |
    buf[39] = [rsp+0x2f]                             +------------------------------------+
                                                     | [rsp+0x18] Shadow Space (R9)    8B |
                                                     | [rsp+0x10] Shadow Space (R8)    8B |
                                                     | [rsp+0x08] Shadow Space (RDX)   8B |
                                                     | [rsp+0x00] Shadow Space (RCX)   8B |
                                                     +------------------------------------+ <-- RSP
                                                     总帧跨度 = 8(ret)+16(rdi,rbx)+88 = 112B (7x16)
                                                     buf[0]  = [rsp+0x28]
                                                     buf[39] = [rsp+0x4f]
```

### 3. GDB 动态实证：亲眼见证 `fill_and_patch_win64` 保护并还原 `RDI`

在 GDB 中对 `fill_and_patch_win64` 设置三个断点（入口、`rep stos` 刚结束、`pop rdi` 后 `ret` 前），采集到的实测寄存器轨迹如下：

```text
--- 入口 (push rdi 前) ---
rdi            0x7fffffffd168      140737488343400   <-- 调用者原本的 RDI 值
rcx            0xcc                204               <-- 第 1 参 fill_byte = 0xcc
rbx            0x7fffffffd2d8      140737488343768
rsp            0x7fffffffd178      0x7fffffffd178

--- rep stos 完成后 (RDI 已前移至 &buf[40], RCX=0) ---
=> 0x5555555551ec <fill_and_patch_win64+39>:	mov    rcx,rbx
rdi            0x7fffffffd160      140737488343392   <-- RDI 已被 rep stos 推进到 &buf[40]
rcx            0x0                 0                 <-- 计数器已归零
rax            0xcccccccc          3435973836        <-- 经 imul 广播后的 4 字节填充值
rbx            0x7fffffffd138      140737488343352   <-- &buf[0] = rsp + 0x28
rsp            0x7fffffffd110      0x7fffffffd110    <-- 0x7fffffffd178 - 0x10(push) - 0x58(sub)
$1 = 0x28                                            <-- $rdi - $rbx == 40 字节

--- pop rdi 后、ret 前 (RDI 完整还原，EAX=0xb100d) ---
=> 0x555555555211 <fill_and_patch_win64+76>:	ret
rdi            0x7fffffffd168      140737488343400   <-- 一比特不差地还原为入口值！
rax            0xb100d             725005            <-- 返回值 0xb100d
rsp            0x7fffffffd178      0x7fffffffd178    <-- 栈指针完全平衡
```

> [!TIP]
> **逆向视角衔接：三个“一秒鉴平台”与“一秒识广播”的实战眼力**
> 1. **平台指纹**：在没有文件头信息（例如从内存 Dump 出来的裸 Shellcode 或恶意载荷）时，看到 **`push rdi` + `sub rsp, 0x58` + `rep stos` + `mov rcx, ...` + `pop rdi`**，立刻可以断定这是 **Windows x64 ABI** 编译产物；看到无 `push rdi` 且传参走 `RDI`/`ESI`，则是 **Linux/macOS System V AMD64**！
> 2. **字节广播指纹**：反汇编中遇到极其怪异的 **`imul eax, eax, 0x1010101`**（或 64 位版本 `movabs rcx, 0x0101010101010101; imul rax, rcx`），千万别以为它在做什么加密哈希——这正是编译器把 `memset(buf, ch, n)` 里 1 字节的 `ch` 迅速铺满 4 字节 `EAX`（或 8 字节 `RAX`）的经典乘法广播！

---

## 二、同一段 `ThereWillBe0xb100d.c`，编译器优化如何让 `REP STOS` 变形甚至蒸发？

在 OST2 Arch1001 课程中，老师反复强调一条逆向黄金法则：**同一份 C 源码，在不同的编译选项（Debug vs `-Os` vs `-O2`）下，生成的汇编可能面目全非**。我们用本地 GCC 13.3.0 对 `ThereWillBe0xb100d.c` 的三种真实编译结果做一次“解剖秀”，把每一种形态彻底看透。

### 1. 形态一：死存储消除（DSE）—— 整个 `buf[40]` 连根拔起！

对最纯粹的原版函数（没有任何外部函数读取 `buf`）：

```c
int pure_there_will_be_0xb100d(void) {
    char buf[40];
    buf[39] = 42;
    return 0xb100d;
}
```

只要开启 `-O1`、`-Os` 或 `-O2`，GCC 反汇编只剩下区区 **6 字节核心代码**：

```asm
000000000000124d <pure_there_will_be_0xb100d>:
    124d:   f3 0f 1e fa             endbr64
    1251:   b8 0d 10 0b 00          mov    eax, 0xb100d    ; 直接把常量装进 EAX
    1256:   c3                      ret                     ; 既没开栈帧，也没写 42，更没有 rep stos！
```

**为什么？** 在 C 语言的“As-If（仿佛如此）规则”下，`buf[40]` 是一个纯局部非 `volatile` 变量，写入 `buf[39] = 42` 后程序既没读它也没把地址交给外部，它的生命周期随着 `return` 立刻终结。优化器判定这属于 **死存储（Dead Store）**，干脆整块蒸发！这也是 Release 版与 Debug 版逆向手感天差地别的首要原因。

### 2. 形态二：尾字节裁剪 + 混合粒度 `STOS`（`40` 字节怎么变成了 `39` 字节？！）

现在保留一次外部调用 `observe_buf(buf, sizeof(buf))` 在 `buf[39] = 42` **之后**：

```c
int trimmed_39_sysv(void) {
    char buf[40];
    memset(buf, 0xcc, sizeof(buf));  // 源码明明要求填充 40 字节！
    buf[39] = 42;                    // 紧接着立刻覆写第 40 个字节 buf[39]
    observe_buf(buf, sizeof(buf));
    return 0xb100d;
}
```

用 `-Os -fno-stack-protector -mno-red-zone -minline-all-stringops -mstringop-strategy=rep_4byte` 编译，看看 GCC 生成了怎样令人拍案叫绝的汇编：

```asm
0000000000001212 <trimmed_39_sysv>:
    1212:   f3 0f 1e fa             endbr64
    1216:   48 83 ec 38             sub    rsp, 0x38
    121a:   b8 cc cc cc cc          mov    eax, 0xcccccccc
    121f:   b9 09 00 00 00          mov    ecx, 0x9                         ; ★ 竟然不是 10 (0xa)，而是 9！
    1224:   be 28 00 00 00          mov    esi, 0x28
    1229:   48 8d 54 24 08          lea    rdx, [rsp+0x8]
    122e:   48 89 d7                mov    rdi, rdx
    1231:   f3 ab                   rep stos DWORD PTR es:[rdi], eax        ; ★ 写 9 × 4 = 36 字节 (buf[0..35])
    1233:   66 ab                   stos   WORD PTR es:[rdi], ax            ; ★ 补 2 字节 (buf[36..37])，RDI += 2
    1235:   aa                      stos   BYTE PTR es:[rdi], al            ; ★ 补 1 字节 (buf[38])，RDI += 1 -> 合计 39 字节！
    1236:   48 89 d7                mov    rdi, rdx                         ; 恢复 RDI = &buf[0]
    1239:   c6 44 24 2f 2a          mov    BYTE PTR [rsp+0x2f], 0x2a        ; ★ 精准补上第 40 字节 buf[39] = 42！
    123e:   e8 14 00 00 00          call   1257 <observe_buf>
    1243:   b8 0d 10 0b 00          mov    eax, 0xb100d
    1248:   48 83 c4 38             add    rsp, 0x38
    124c:   c3                      ret
```

请算一笔账：`36 (rep stosd) + 2 (stosw) + 1 (stosb) = 39` 字节！
编译器静态数据流分析发现：`memset(buf, 0xcc, 40)` 写入的第 40 字节 `buf[39]` 还没来得及被任何人读取，下一行就被 `buf[39] = 42` 覆盖掉了！于是它自动实施**尾字节裁剪（Tail-Byte Trimming）**，把 `memset` 长度从 40 裁成 39；而 `39` 不是 4 的倍数，于是拆成了 `9 × 4B + 1 × 2B + 1 × 1B` 三条连续的 `STOS` 指令（利用 `STOS` 自动递增 `RDI` 的天然衔接优势）！

### 3. 形态三：默认 `-O2` 的 SSE 向量化与“重叠非对齐尾写”

如果去掉 `-mstringop-strategy`，改用最常见的默认 **`gcc -O2`** 编译同一个 `trimmed_39_sysv`，`rep stos` 甚至彻底退居幕后，被 **128 位 SSE 寄存器 `XMM0`** 接管：

```asm
00000000000000c0 <trimmed_39_sysv>:
  c0:   f3 0f 1e fa             endbr64
  c4:   48 83 ec 38             sub    rsp, 0x38
  c8:   66 0f 6f 05 00 00 00 00 movdqa xmm0, XMMWORD PTR [rip+0x0]      ; 从只读数据段加载 16 字节常量 0xcc...cc 到 XMM0
  d0:   be 28 00 00 00          mov    esi, 0x28                        ; 第 2 参 ESI = 40
  d5:   48 b8 cc cc cc cc cc cc movabs rax, 0xcccccccccccccccc          ; 8 字节常量 0xcc...cc 到 RAX
        cc cc
  df:   48 89 e7                mov    rdi, rsp                         ; 第 1 参 RDI = &buf[0] (位于 [rsp+0x00])
  e2:   c6 44 24 27 2a          mov    BYTE PTR [rsp+0x27], 0x2a        ; 先把 buf[39] = 0x2a 写好！
  e7:   0f 29 44 24 10          movaps XMMWORD PTR [rsp+0x10], xmm0     ; 写 16 字节：buf[16..31]
  ec:   0f 29 04 24             movaps XMMWORD PTR [rsp], xmm0          ; 写 16 字节：buf[0..15]
  f0:   48 89 44 24 1f          mov    QWORD PTR [rsp+0x1f], rax        ; ★ 鬼才一击！写 8 字节到 buf[31..38]（与字节 31 重叠！）
  f5:   e8 00 00 00 00          call   observe_buf
  fa:   b8 0d 10 0b 00          mov    eax, 0xb100d
  ff:   48 83 c4 38             add    rsp, 0x38
 103:   c3                      ret
```

看懂 `f0: mov QWORD PTR [rsp+0x1f], rax` 这一行，你的反汇编阅读水平就正式迈入进阶行列了：
- 两条 `movaps` 已经写好了 `0..31`（共 32 字节），还剩 `32..38` 共 **7 字节**要填 `0xcc`；
- 如果老老实实拆成 `4B + 2B + 1B`，需要 3 条存储指令；
- GCC 干脆把起点往回挪 1 字节到 **`0x1f`（十进制 31）**，用**单条 8 字节 `mov`** 覆盖 `31..38`！虽然 `buf[31]` 被重复写了两次相同的值 `0xcc`，但完全不影响结果，而且丝毫没有碰触紧挨着的 `buf[39]`（`[rsp+0x27]` = `0x2a`）！

### 4. 现代编译器块初始化策略决策树（Mermaid 流程图）

```mermaid
flowchart LR
    A["C 源码中出现局部数组初始化或 memset"] --> B{"是否开启优化且缓冲区写入从未被外部观测 ?"}
    B -- "是 (-O1/-Os/-O2)" --> C["死存储消除 (DSE): 直接删除栈槽与填充指令"]
    B -- "否 (Debug 构建或结果可见)" --> D{"编译模式与目标大小策略"}
    D -- "MSVC Debug (/RTCsu)" --> E["插入 0xCCCCCCCC + rep stosd 涂满局部栈帧"]
    D -- "追求代码体积 (-Os)" --> F["内联 rep stosd/stosq + 尾字节 stosw/stosb 裁剪"]
    D -- "追求小缓冲速度 (-O2, <= 64B)" --> G["展开为定长 SSE/AVX movaps + 重叠非对齐尾写"]
    D -- "大缓冲或动态长度 (> 256B)" --> H["调用 libc memset 或使用 ERMS 硬件加速 rep stosb"]
```

---

## 三、如果把 `buf[39] = 42` 改成 `buf[40] = 42` 会发生什么？—— 栈金丝雀与越界写防线

理解 `ThereWillBe0xb100d.c` 的第二层深意，在于看清 **`buf[39]` 这根“悬崖边缘红线”**：
- 数组 `char buf[40]` 的合法下标是 **`0 .. 39`**（对应内存偏移 `+0x00 .. +0x27`）；
- 一旦程序员手抖写成 **`buf[40] = 42`**（经典的 **Off-by-One 差一越界**），写入地址就会跨出 `rep stosd` 初始化的 40 字节边界，一脚踩进紧邻其上的栈控制区！

如果编译时**关闭**栈保护，踩中的可能是对齐填充槽、被保存的 `RBX`/`RDI`/`RBP`，再往高地址多写几字节就会直接篡改 **Saved Return Address（函数返回地址）**，导致经典栈溢出控制流劫持（Stack Buffer Overflow）；而如果编译时**开启**现代栈保护机制，情况会截然不同！

### 1. 实测验证：GCC `-fstack-protector-strong` 如何精准抓获 1 字节越界

编写可传入下标 `idx` 的测试程序 `l56_canary.c`，开启 `-fstack-protector-strong` 并保持 `rep stosd` 填充：

```c
// l56_canary.c — 对比合法末字节 buf[39] 与差一越界 buf[40]
#include <stddef.h>
#include <stdio.h>
#include <stdlib.h>
#include <string.h>

extern void observe_buf(const char *p, size_t n);

__attribute__((noinline))
int write_buf_index(size_t idx) {
    char buf[40];
    memset(buf, 0xcc, sizeof(buf));
    buf[idx] = 42;
    observe_buf(buf, sizeof(buf));
    return 0xb100d;
}

int main(int argc, char **argv) {
    size_t idx = (argc > 1) ? (size_t)strtoul(argv[1], NULL, 10) : 39;
    int ret = write_buf_index(idx);
    printf("idx=%zu -> returned 0x%x\n", idx, ret);
    return 0;
}
```

编译并反汇编 `write_buf_index`：

```bash
gcc -Os -fstack-protector-strong -mno-red-zone \
    -minline-all-stringops -mstringop-strategy=rep_4byte -g \
    l56_canary.c observe.c -o l56_canary

objdump -d -M intel l56_canary | sed -n '/<write_buf_index>:/,/^$/p'
```

真实反汇编输出（注意 `rep stosd` 范围与 Canary 位置的严丝合缝！）：

```asm
00000000000011d9 <write_buf_index>:
    11d9:   f3 0f 1e fa             endbr64
    11dd:   48 83 ec 38             sub    rsp, 0x38
    11e1:   48 89 fe                mov    rsi, rdi                         ; 备份参数 idx 到 RSI（RDI 即将留给 rep stos）
    11e4:   b9 0a 00 00 00          mov    ecx, 0xa                         ; 计数器 = 10（40 字节）
    ; === 防线部署：把 8 字节随机 Stack Canary 紧贴放在 buf[39] 正上方！ ===
    11e9:   64 48 8b 04 25 28 00    mov    rax, QWORD PTR fs:0x28           ; ★ 从线程局部存储 TLS 读取随机 64 位 Canary
            00 00
    11f2:   48 89 44 24 28          mov    QWORD PTR [rsp+0x28], rax        ; ★ 存放于 [rsp+0x28..0x2f]（紧挨 buf[39]=[rsp+0x27]！）
    11f7:   31 c0                   xor    eax, eax                         ; 立刻清除寄存器里的 Canary 副本防泄露

    ; === rep stosd 填满 [rsp+0x00 .. rsp+0x27]，刚好停在 Canary 前 1 字节 ===
    11f9:   48 89 e2                mov    rdx, rsp
    11fc:   b8 cc cc cc cc          mov    eax, 0xcccccccc
    1201:   48 89 d7                mov    rdi, rdx
    1204:   f3 ab                   rep stos DWORD PTR es:[rdi], eax        ; 精准填满 40 字节，不触碰 Canary！

    ; === 写入 buf[idx] = 42 (0x2a) ===
    1206:   c6 04 34 2a             mov    BYTE PTR [rsp+rsi*1], 0x2a       ; ★ 当 idx=40 (0x28) 时，精准砸中 [rsp+0x28]！
    120a:   48 89 d7                mov    rdi, rdx
    120d:   be 28 00 00 00          mov    esi, 0x28
    1212:   e8 1f 00 00 00          call   1236 <observe_buf>

    ; === 防线校验：函数返回前核验 Canary 是否原封不动 ===
    1217:   48 8b 44 24 28          mov    rax, QWORD PTR [rsp+0x28]        ; 读回栈上保存的 Canary
    121c:   64 48 2b 04 25 28 00    sub    rax, QWORD PTR fs:0x28           ; 与 TLS 真值做差（也可以用 xor）
            00 00
    1225:   74 05                   je     122c <write_buf_index+0x53>      ; 差值为 0 (ZF=1) 才放行！
    1227:   e8 44 fe ff ff          call   1070 <__stack_chk_fail@plt>      ; ★ Canary 遭破坏！立即引爆中止进程！
    122c:   b8 0d 10 0b 00          mov    eax, 0xb100d                     ; 返回 0xb100d
    1231:   48 83 c4 38             add    rsp, 0x38
    1235:   c3                      ret
```

### 2. 运行输出与 GDB 抓拍“1 字节砸坏 Canary 瞬间”

实测运行对比：

```bash
$ ./l56_canary 39
idx=39 -> returned 0xb100d

$ ./l56_canary 40
*** stack smashing detected ***: terminated
Aborted (core dumped)
# 退出码为 134（128 + SIGABRT(6)）
```

在 GDB 中断在 `1206: mov BYTE PTR [rsp+rsi*1], 0x2a` 执行前后，打印 `[rsp+0x20]`（`buf[32..39]`）和 `[rsp+0x28]`（Stack Canary）两个 64 位字：

```text
--- 越界写入 buf[40]=0x2a 前：查看 buf 末尾与 [rsp+0x28] Canary ---
=> 0x555555555206 <write_buf_index+45>:	mov    BYTE PTR [rsp+rsi*1],0x2a
rsi            0x28                40
rsp            0x7fffffffd160      0x7fffffffd160
0x7fffffffd180:	0xcccccccccccccccc	0x3a0ab438f282d800
                                                       ^^ 注意！Canary 最低字节固定是 0x00！

--- 单步 si 执行 buf[40]=0x2a 后：Canary 最低字节 0x00 被篡改为 0x2a！ ---
0x7fffffffd180:	0xcccccccccccccccc	0x3a0ab438f282d82a
                                                       ^^ 已被砸坏，返回前必然触发 __stack_chk_fail！
```

### 3. Windows MSVC vs Linux GCC 栈保护机制全景对照

回到 OST2 Arch1001 的 Windows MSVC 环境，当你在 Visual Studio 中看到 `ThereWillBe0xb100d.c` 附带的防护汇编时，可以按下面这张对照表与 Linux 一一映射：

| 保护机制 | Windows MSVC（x64） | Linux GCC / Clang（x86-64） | 逆向反汇编辨识特征 |
| :--- | :--- | :--- | :--- |
| **生产级栈溢出防护** | **`/GS`（Security Cookie）**：取全局变量 `[__security_cookie]` 与 `RSP`/`RBP` 异或后存入栈顶附近，返回前调 `__security_check_cookie` | **`-fstack-protector-strong`**：取线程本地 `fs:0x28` 随机值（最低字节恒 `0x00`）存入 `[rsp+...]`，返回前比对失败调 `__stack_chk_fail` | 序言出现 `__security_cookie` 或 `fs:0x28` 读取，尾声紧跟校验分支 |
| **调试期局部越界检查** | **`/RTCs`（Debug 默认）**：先用 `rep stosd` 刷满 `0xCC` 并在局部数组两侧放置 `0xCCCCCCCC` 护栏，返回前调 `_RTC_CheckStackVars` | **AddressSanitizer（`-fsanitize=address`）**：将局部数组挪入影子内存红区（Redzone）并实时校验写访问 | MSVC Debug 尾声可见 `lea rdx, [描述符表]; call _RTC_CheckStackVars` |
| **未初始化信息泄露防护** | Debug 模式 `rep stosd` 涂 `0xCC`（Release 默认不涂，新版本支持 `/InitAll`） | `-ftrivial-auto-var-init=pattern`（GCC 涂 `0xFE`，Clang 涂 `0xAA`）或 `=zero` | 序言无条件向局部变量写入 `0xCC`/`0xFE`/`0xAA`/`0x00` |

> [!WARNING]
> **常见坑点与避坑指南：为什么没开 Canary 时 `buf[40] = 42` 居然“没报错”？**
> 很多初学者在默认关闭栈保护（`-fno-stack-protector`）或者某些栈布局下把 `buf[39]` 改成 `buf[40]` 运行后，发现程序既没崩溃又正常返回了 `0xb100d`，便误以为“多写 1 字节也没事”。**这是极度危险的错觉！**
> 回看第 55 课的栈帧布局：`buf[39]` 紧挨着的 `[rbp-0x10]` 恰好是编译器为了 16 字节栈对齐塞进来的 **8 字节空槽**。越界 1 字节只是悄悄踩进了对齐空槽，暂时没碰到关键数据；一旦越界到 9 字节（踩坏保存的 `RBX`）、17 字节（踩坏保存的 `RBP`）或 25 字节（踩坏返回地址 `RIP`），程序就会在函数 `ret` 时瞬间崩溃或被攻击者劫持！在 C 语言中，哪怕 1 字节的栈越界也是标准定义的**未定义行为（Undefined Behavior）**。

---

## 四、`REP STOS` 模块总复盘与下一站预告：从 `REP STOS` 到 `REP MOVS`（`Journey2memcpy.c`）

至此，OST2 Arch1001 的整个 **`REP STOS` 小节（第 52–56 课：`ArrayLocalVariable2.c` + `ThereWillBe0xb100d.c`）** 已全部贯通。在下一课（第 57 课）中，我们将立刻进入它的“孪生兄弟”——**`REP MOVS`（`Journey2memcpy.c`）**。

用一张对照表把两个“Cool Instructions”串成体系，下一课你将几乎零门槛上手：

| 对比项 | `REP STOS`（第 52–56 课，已掌握） | `REP MOVS`（第 57–59 课，下一站） |
| :--- | :--- | :--- |
| **英文全称** | **REP**eat **STO**re **S**tring | **REP**eat **MOV**e **S**tring |
| **等价 C 标准库语义** | **`memset(dst, val, n)`**（单值反复填充） | **`memcpy(dst, src, n)`**（两块内存批量拷贝） |
| **数据来源** | 累加器寄存器 **`AL` / `AX` / `EAX` / `RAX`** | 源指针指向的内存 **`[RSI]`**（`DS:[RSI]`） |
| **数据目的** | 目的指针指向的内存 **`[RDI]`**（`ES:[RDI]`） | 目的指针指向的内存 **`[RDI]`**（`ES:[RDI]`） |
| **计数与方向控制** | 计数 **`RCX`**，方向 **`RFLAGS.DF`**（每轮只动 `RDI`） | 计数 **`RCX`**，方向 **`RFLAGS.DF`**（每轮**同时**推进 `RSI` 与 `RDI`！） |
| **代表机器码（1B/4B/8B）** | `f3 aa` / `f3 ab` / `f3 48 ab` | `f3 a4` / `f3 a5` / `f3 48 a5` |
| **Windows x64 保存要求** | 必须保存/恢复 **`RDI`**（`push rdi` / `pop rdi`） | 必须**同时**保存/恢复 **`RSI` 和 `RDI`**（`push rsi; push rdi` ... `pop rdi; pop rsi`）！ |

> [!TIP]
> **逆向视角衔接：去符号（Stripped）二进制里 3 秒区分 `memset` 与 `memcpy`！**
> 在逆向没有调试符号的恶意软件或固件时，遇到带 `0xF3`（`REP`）前缀的串指令，只要扫一眼它前面准备了哪些寄存器就能瞬间还原高层语义：
> - 看到设置 **`RDI` + `RCX` + `RAX/EAX/AL`** 后紧跟 `rep stos*`（`f3 aa`/`f3 ab`/`f3 48 ab`）→ 100% 是 **内存填充 / `memset` / 局部数组初始化 / Debug 栈涂色**；
> - 看到设置 **`RDI` + `RSI` + `RCX`** 后紧跟 `rep movs*`（`f3 a4`/`f3 a5`/`f3 48 a5`）→ 100% 是 **结构体赋值 / 内存拷贝 / `memcpy`**！

---

## 课后动手小练习

### 练习 1：从反汇编碎片判断操作系统 ABI 与缓冲区真实大小

你在分析一个去符号的 x86-64 函数碎片时，看到如下完整汇编（Intel 语法）：

```asm
sub_140001080:
    push   rdi
    sub    rsp, 0x60
    mov    eax, 0xcccccccc
    mov    ecx, 0x0d
    lea    rdi, [rsp+0x20]
    rep stos DWORD PTR es:[rdi], eax
    mov    BYTE PTR [rsp+0x53], 0x2a
    lea    rcx, [rsp+0x20]
    mov    edx, 0x34
    call   sub_140001200
    mov    eax, 0xb100d
    add    rsp, 0x60
    pop    rdi
    ret
```

请结合本课知识分析并回答：
1. 该函数遵循的是 **Windows x64 ABI** 还是 **Linux System V AMD64 ABI**？请列出至少 **3 条铁证**。
2. 局部缓冲区 `buf` 在栈上的起始偏移、总大小（十进制字节数）分别是多少？`mov BYTE PTR [rsp+0x53], 0x2a` 修改的是 `buf` 的第几个下标元素？是否越界？

<details><summary>点击查看参考答案与解析</summary>

1. **遵循 Windows x64 ABI**，四条铁证如下：
   - **铁证 1（`push rdi` / `pop rdi`）**：该函数因为执行 `rep stos` 修改了 `RDI`，特意在序言压栈保存 `RDI`、尾声弹出恢复，证明 `RDI` 是 callee-saved（非易失），这是 Windows x64 独有特征；
   - **铁证 2（32 字节 Shadow Space）**：`buf` 没有从 `[rsp+0x00]` 开始，而是从 `[rsp+0x20]` 开始，底部恰好留出 `0x20`（32 字节）Shadow Space；
   - **铁证 3（参数寄存器 `RCX` / `EDX`）**：调用 `sub_140001200` 前通过 `RCX` 传第 1 参、通过 `EDX` 传第 2 参（而非 Linux 的 `RDI` / `ESI`）；
   - **铁证 4（默认镜像基址特征）**：地址 `0x140001080` 是 Windows 64 位 PE 可执行文件的经典默认加载基址区间。

2. **缓冲区大小与下标推算**：
   - **起始偏移**：`[rsp+0x20]`。
   - **总大小**：`rep stosd` 重复次数 `ECX = 0x0d = 13`，每轮 4 字节，共写入 `13 × 4 = 52` 字节（`0x34` 字节，也与传给第 2 参的 `mov edx, 0x34` 完全吻合！）。
   - **覆盖范围**：`[rsp+0x20 .. rsp+0x53]`（因为 `0x20 + 0x34 - 1 = 0x53`）。
   - **下标计算**：`0x53 - 0x20 = 0x33 = 51`，因此 `mov BYTE PTR [rsp+0x53], 0x2a` 改写的是 **`buf[51]`**（52 字节数组的最后一个合法元素），**没有越界**！

</details>

---

### 练习 2：读懂编译器尾字节裁剪与混合 `STOS` 指令序列

某段采用 `-Os` 编译的 Linux x86-64 汇编片段如下（进入前 `DF = 0`）：

```asm
    sub    rsp, 0x48
    movabs rax, 0x4141414141414141
    mov    ecx, 0x5
    lea    rdx, [rsp+0x8]
    mov    rdi, rdx
    rep stos QWORD PTR es:[rdi], rax
    stos   DWORD PTR es:[rdi], eax
    stos   WORD PTR es:[rdi], ax
    stos   BYTE PTR es:[rdi], al
    mov    BYTE PTR [rsp+0x37], 0x00
```

请准确计算并回答：
1. 上述 4 条 `stos` 相关指令依次各写了多少字节？合起来总共把多少字节填成了 ASCII 字符 `'A'`（`0x41`）？
2. 最后一条 `mov BYTE PTR [rsp+0x37], 0x00` 写入的是距离 `rdx`（`&buf[0]`）偏移多少的字节？综合整段代码，原始 C 语言最可能写了哪两行语句？

<details><summary>点击查看参考答案与解析</summary>

1. **逐条字节统计**：
   - `rep stos QWORD PTR es:[rdi], rax`（`ECX = 5`）：`5 × 8 = 40` 字节（`buf[0..39]`）；
   - `stos DWORD PTR es:[rdi], eax`：`+4` 字节（`buf[40..43]`）；
   - `stos WORD PTR es:[rdi], ax`：`+2` 字节（`buf[44..45]`）；
   - `stos BYTE PTR es:[rdi], al`：`+1` 字节（`buf[46]`）；
   - **合计填充 `'A'` 的总字节数**：`40 + 4 + 2 + 1 = 47` 字节（`0x2f` 字节），覆盖 `[rsp+0x8 .. rsp+0x36]`！

2. **末字节偏移与原始 C 源码还原**：
   - `0x37 - 0x08 = 0x2f = 47`，即 **`buf[47]`**（紧接在前 47 个 `'A'` 之后的第 48 个字节），赋值为 `0x00`（字符串终止符 `'\0'`）！
   - 原始 C 源码最可能是：
     ```c
     char buf[48];
     memset(buf, 'A', sizeof(buf));   // 或 memset(buf, 'A', 47);
     buf[47] = '\0';                  // 末尾补字符串结束符
     ```
     （即使源码写的是 `memset(buf, 'A', 48)`，GCC 的尾字节裁剪优化也会自动将它缩短成 47 字节再补 `buf[47] = '\0'`！）

</details>

---

### 练习 3：为什么 Linux Stack Canary 的最低字节必须是 `0x00`？

回顾本课第三节 GDB 实录中捕获到的 64 位 Stack Canary 值：`0x3a0ab438f282d800`。
思考以下两个安全逆向核心问题：
1. 在小端序（Little-Endian）x86-64 内存布局中，`0x3a0ab438f282d800` 存入 `[rsp+0x28 .. rsp+0x2f]` 时，**最低地址 `[rsp+0x28]`** 存放的是哪个字节？
2. 假设程序存在一个“忘记给 `buf[40]` 末尾写 `\0` 就直接调用 `printf("%s", buf)`”的漏洞（类似于本课 `buf` 紧邻 Canary），最低字节为 `0x00` 是如何阻止攻击者直接打印泄露整个 64 位 Canary 的？那如果攻击者能够精确触发**差一越界**（如本课 `buf[40] = 0x2a`）把最低字节 `0x00` 覆盖成非零字节后，又会发生什么？

<details><summary>点击查看参考答案与解析</summary>

1. **最低地址字节**：
   - 小端序遵循“低字节存低地址”，因此 `0x3a0ab438f282d800` 的最低字节 **`0x00`** 恰好存放在最低地址 **`[rsp+0x28]`**（紧挨着 `buf[39]` 的 `[rsp+0x27]`！），高 7 个随机字节 `d8 82 f2 38 b4 0a 3a` 依次排在 `[rsp+0x29 .. rsp+0x2f]`。

2. **安全机制与攻防博弈**：
   - **防御信息泄露**：如果 `buf` 填满 40 个非零字符而未加 `\0`，`printf("%s", buf)` 会从 `buf[0]` 一直往高地址扫描直到遇到第一个 `\0` 字节才停。因为 `[rsp+0x28]` 正好是 `0x00`，`printf` 读完 `buf[39]` 撞到 `[rsp+0x28]` 立刻终止，**一字节都不会把高 7 字节随机 Canary 打印出来**！
   - **差一越界覆盖 `0x00` 的攻防后果**：
     - 如果攻击者先用 `buf[40] = 0x2a` 把 `[rsp+0x28]` 的 `0x00` 覆写成非零字节，随后程序**在同一函数返回之前**调用了 `printf("%s", buf)`，那么 `printf` 就会顺着 `0x2a` 一路把高 7 字节真 Canary 全部打印泄露出去（经典 **Canary Info-Leak** 手法）！
     - 当然，在本课 `l56_canary` 中，程序并没有在返回前把修改后的值恢复成 `0x00`，因此函数执行到尾声校验 `sub rax, fs:0x28` 时立刻发现 Canary 已被篡改，直接调用 `__stack_chk_fail` 强制中止进程！

</details>

<!-- NEXT_STEP_NAV_START -->
---

> ⬅️ 上一课：[ThereWillBe0xb100d.c 拆解（一）—— REP STOS 栈初始化…](./55-cool-instructions-rep-stos-therewillbe0xb100d-c-explanatio.md) ｜ 📖 [本课目录](./README.md) ｜ ➡️ 下一课：[REP MOVS 串传送指令详解与 Journey2memcpy.c 导学](./57-cool-instructions-rep-movs-journey2memcpy-c-intro-architec.md)
