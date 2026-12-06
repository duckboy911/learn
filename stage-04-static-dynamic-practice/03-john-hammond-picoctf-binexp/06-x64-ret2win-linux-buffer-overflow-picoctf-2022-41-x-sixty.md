# 64 位 x86-64 栈帧布局、栈对齐与控制流防护（x64 ret2win - LINUX Buffer Overflow - PicoCTF 2022 #41 'x-sixty-what'）

> 📍 **当前位置**：[首页](../../README.md) › [🧭 通关向导](../../LEARNING-PATH.md) › [阶段 4](../README.md) › [4.3 二进制安全实战（PicoCTF BinExp）](./README.md) › 第 6 / 10 课

> | 项目 | 内容 |
> | :--- | :--- |
> | **所属阶段** | [阶段 4：系统化静态/动态分析 + Windows PE/x64dbg 过渡 + 刷题通关](../README.md) |
> | **所属课程** | [4.3 John Hammond — PicoCTF 2022 Binary Exploitation](./README.md)（第 6 / 10 课） |
> | **原视频直达** | [x64 ret2win - LINUX Buffer Overflow (PicoCTF 2022 #41 'x-sixty-what')](https://www.youtube.com/watch?v=eg0gULifHFI&list=PL1H1sBF1VAKUBfdObXv_MeS4s3n8qwgeU&index=6) |
> | **时长 / 章节范围** | 48:28 |
> | **前置知识** | 第 4 课 32 位 x86 栈帧基础、x86-64 通用寄存器与 System V AMD64 调用约定、Linux ELF 防护属性与 GDB 基础调试 |
> | **资料溯源与严谨度** | 基于本集原视频元数据与对应核心逆向技术原理编写，原样本逐帧细节与偏移请对照原视频；本文采用软件安全与防御性教学视角，全部实验采用无害的本地自编译代码演示 64 位栈帧结构、16 字节栈对齐与编译期/运行期防护，不含任何利用载荷、崩溃输入或题目 Flag |

---

## 本节学习目标

学完本课后，你将能够：

1. 系统对比 **32 位 x86（`elf32-i386`）** 与 **64 位 x86-64（`elf64-x86-64`）** 在寄存器位宽、栈槽宽度、调用约定及防护插桩方面的核心差异。
2. 准确绘制 64 位 Linux 函数栈帧布局，理解 `RIP`、`RSP`、`RBP`、8 字节返回地址与 `fs:0x28` 栈金丝雀（Stack Canary）的内存位置关系。
3. 掌握 **System V AMD64 ABI 16 字节栈对齐（Stack Alignment）** 规则，理解为何 glibc 中 `movaps` 等 SSE 向量指令对栈地址对齐敏感。
4. 运用 `gcc`、`objdump`、`readelf`、`nm` 与只读 `gdb` 验证现代 64 位 ELF 的全套防护属性（Stack Canary、PIE、NX、RELRO 与 Intel CET `endbr64`）。

---

## 核心英文术语对照表

| 英文术语 | 中文含义 | 本课核心理解 |
| :--- | :--- | :--- |
| **x86-64 (AMD64)** | 64 位 x86 架构 | 现代桌面与服务器 Linux 主流架构，通用寄存器与指针统一扩展为 64 位（8 字节） |
| **`RIP` / `RSP` / `RBP`** | 64 位指令/栈顶/栈基址指针 | 分别对应 32 位的 `EIP`/`ESP`/`EBP`，控制当前指令位置、栈顶边界与栈帧基准 |
| **System V AMD64 ABI** | Linux 64 位二进制接口约定 | 规定前 6 个整型/指针参数依次通过 `RDI/RSI/RDX/RCX/R8/R9` 传递，且 `call` 前栈需 16 字节对齐 |
| **Stack Alignment (16-Byte)** | 16 字节栈对齐 | x86-64 ABI 要求调用函数前 `RSP % 16 == 0`，以保证被调函数内的 SSE 向量访存指令合法执行 |
| **SSE / `movaps`** | 流式 SIMD 扩展 / 对齐移动指令 | glibc 常用 128 位对齐访存指令，要求操作数内存地址必须为 16 的整数倍，否则触发异常 |
| **Canonical Address** | 规范地址（48 位有效虚拟地址） | 当前 x86-64 用户态地址通常高 16 位为全 `0`，完整指针占 8 字节并按小端序存放 |
| **`ret2win`（概念模型）** | 返回至目标函数模型 | 教学靶场中演示“无防护栈越界覆盖保存返回地址进而改变控制流”的基础内存安全教学模型 |
| **Stack Canary (`fs:0x28`)** | 64 位栈金丝雀 | 编译器从线程局部存储 `fs:0x28` 读取的 8 字节随机校验值（最低字节常为 `0x00`），返回前比对完整性 |
| **PIE + ASLR** | 位置无关可执行与地址随机化 | 联合将代码段、共享库与栈基址映射至大范围随机虚拟地址，消除固定地址依赖 |
| **Intel CET (`endbr64`)** | 控制流强制技术着陆点指令 | 硬件级控制流完整性（CFI）机制，配合 Shadow Stack 与合法跳转目标标记限制非法控制流转移 |

---

## 一、从 32 位到 64 位：架构差异与 `x-sixty-what` 安全机理

在第 4 课学习 32 位 x86 栈帧结构之后，本课（PicoCTF 2022 `#41 'x-sixty-what'`）将视野正式过渡到现代 Linux 主流的 **64 位 x86-64（`ELF64`）** 环境。在高层安全分类中，这类缺陷归属于**内存安全（Memory Safety）**与**控制流完整性（Control-Flow Integrity）**两大核心领域。

从底层安全机理概括：在 64 位 Linux 中，函数返回地址（`Saved RIP`）与保存的旧帧指针（`Saved RBP`）均扩展为 **8 字节**，且前 6 个参数改由寄存器传递而非压栈；若程序在关闭防护的教学环境中执行无边界栈写入，超长数据依然会沿低地址向高地址覆盖相邻的 `Saved RBP` 与 `Saved RIP`，在 `ret` 执行时破坏预期控制流。此外，由于 System V AMD64 ABI 强制要求函数调用前栈顶按 **16 字节对齐**，任何导致 `RSP` 对齐被破坏的异常控制流跳转，在进入 glibc（如调用 `printf`、`puts`）执行 `movaps` 等对齐向量指令时，都会直接引发硬件对齐异常并触发 `SIGSEGV`。

下表汇总了 32 位 x86 与 64 位 x86-64 在逆向分析与安全审计中最关键的差异：

| 对比维度 | 32 位 x86（`elf32-i386`，第 4 课） | 64 位 x86-64（`elf64-x86-64`，本课） |
| :--- | :--- | :--- |
| **寄存器与栈槽宽度** | 4 字节（`EAX/ESP/EBP/EIP`） | 8 字节（`RAX/RSP/RBP/RIP`） |
| **函数传参方式** | `cdecl`：参数自右向左压入栈中 | System V AMD64：前 6 参依次为 `RDI/RSI/RDX/RCX/R8/R9` |
| **栈金丝雀存储来源** | `gs:0x14`（4 字节） | `fs:0x28`（8 字节） |
| **非 PIE 代码段典型基址** | `0x08048000` 附近 | `0x0000000000400000` 附近 |
| **PIE 代码段典型运行基址** | 32 位地址空间（熵较低） | GDB 默认关闭 ASLR 时典型为 `0x0000555555554000`；启用 ASLR 后随机落在 `0x55...`/`0x56...` 高熵区间 |
| **栈对齐敏感度** | 4 字节（部分 SSE 场景 16 字节） | **严格 16 字节对齐**（`call` 前 `RSP % 16 == 0`） |

观察标准 64 位 x86-64 函数栈帧布局（开启 Stack Canary 时）：

```text
高地址 (High Memory Address)
+--------------------------------------------------+
| 保存的返回地址 (Saved RIP, 8 字节)                |  [RBP + 0x08]  <-- ret 指令弹出至 RIP
+--------------------------------------------------+
| 保存的旧栈基址 (Saved RBP, 8 字节)                |  [RBP + 0x00]  <-- 当前 RBP 指向此处 (16 字节对齐)
+--------------------------------------------------+
| 64 位栈金丝雀 (Stack Canary from fs:0x28, 8 字节) |  [RBP - 0x08] .. [RBP - 0x01]  <-- 保护元数据与局部数组之间的哨兵
+--------------------------------------------------+
| 8 字节栈对齐填充 (维持 RSP % 16 == 0)             |  [RBP - 0x10] .. [RBP - 0x09]
+--------------------------------------------------+
| 局部缓冲区 (例如 char profile[64], 64 字节)       |  [RBP - 0x50] .. [RBP - 0x11]
|   数据写入方向：从低地址向高地址增长  ↑           |
+--------------------------------------------------+  <-- 当前 RSP (保持 RSP % 16 == 0)
低地址 (Low Memory Address，栈整体向下分配 ↓)
```

下面通过流程图梳理一次完整的 64 位函数调用、栈保护校验与安全返回生命周期：

```mermaid
flowchart LR
    A["调用方确保 RSP 16字节对齐并执行 call"] --> B["CPU 压入 8 字节返回地址使 RSP mod 16 等于 8"]
    B --> C["函数序言执行 push rbp 使 RSP 恢复 16字节对齐"]
    C --> D["从 fs:0x28 读取 8 字节金丝雀存入栈帧"]
    D --> E["使用 fgets 等有界接口安全处理数据"]
    E --> F{"函数返回前比对栈金丝雀"}
    F -- "校验一致" --> G["执行 leave 与 ret 安全恢复 RIP"]
    F -- "校验失败" --> H["调用 __stack_chk_fail 立即中止进程"]
```

---

## 二、本地静态反汇编实验：64 位无防护基线 vs 现代加固版本

下面在本地编写一份完全安全、使用 `fgets` 显式限制输入长度的 C 示例 `x64_frame_lab.c`，分别编译为“无防护教学基线版”和“现代全套防护加固版”，通过 `objdump` 直观对比 64 位指令细节。

新建 `x64_frame_lab.c`：

```c
#include <stdio.h>
#include <string.h>

/* 演示 System V AMD64 ABI：前两个参数通过 RDI、RSI 寄存器传递 */
static void print_summary(const char *tag, size_t len) {
    printf("[%s] accepted %zu bytes\n", tag, len);
}

/* 安全读取函数：64 字节栈缓冲区 + fgets 显式上限，绝不越界写入 */
static void read_profile(void) {
    char profile[64];
    printf("Profile name: ");
    if (fgets(profile, sizeof(profile), stdin) != NULL) {
        profile[strcspn(profile, "\n")] = '\0';
        print_summary(profile, strlen(profile));
    }
}

int main(void) {
    read_profile();
    return 0;
}
```

### 1. 编译两个版本并核验文件类型与正常输出

```bash
# 基线版：关闭 PIE 与 Stack Canary（仅用于静态对照栈帧偏移）
gcc -O0 -fno-pie -no-pie -fno-stack-protector x64_frame_lab.c -o x64_baseline

# 加固版：开启现代 Linux 标准防护（Canary + PIE + Full RELRO）
gcc -O0 -g -Wall -Wextra \
    -fstack-protector-strong -fPIE -pie -Wl,-z,relro,-z,now \
    x64_frame_lab.c -o x64_hardened

file x64_baseline x64_hardened
echo "alice_x64" | ./x64_hardened
```

实测输出：

```text
x64_baseline: ELF 64-bit LSB executable, x86-64, version 1 (SYSV), dynamically linked, interpreter /lib64/ld-linux-x86-64.so.2, not stripped
x64_hardened: ELF 64-bit LSB pie executable, x86-64, version 1 (SYSV), dynamically linked, interpreter /lib64/ld-linux-x86-64.so.2, with debug_info, not stripped
Profile name: [alice_x64] accepted 9 bytes
```

### 2. 反汇编对照：基线版（非 PIE、无金丝雀）

```bash
objdump -d -M intel -w x64_baseline | awk '/<read_profile>:/,/^$/'
```

实测反汇编输出（节选关键指令并附逐行中文注释）：

```nasm
00000000004011c7 <read_profile>:
  4011c7:  f3 0f 1e fa          endbr64                      ; CET 合法间接跳转着陆标记
  4011cb:  55                   push   rbp                   ; 压入 8 字节旧 RBP，使 RSP 恢复 16 字节对齐
  4011cc:  48 89 e5             mov    rbp,rsp               ; 建立当前栈帧基址
  4011cf:  48 83 ec 40          sub    rsp,0x40              ; 分配 64 字节 (0x40) 栈空间，保持 16 字节对齐
  4011d3:  bf 1d 20 40 00       mov    edi,0x40201d          ; 非 PIE 绝对地址加载 "Profile name: "
  4011d8:  b8 00 00 00 00       mov    eax,0x0               ; 可变参数函数约定：向量寄存器实参数为 0
  4011dd:  e8 9e fe ff ff       call   401080 <printf@plt>   ; 调用 printf 打印提示语
  4011e2:  48 8b 15 47 2e 00 00 mov    rdx,QWORD PTR [rip+0x2e47] ; 参数 3 (RDX) = stdin
  4011e9:  48 8d 45 c0          lea    rax,[rbp-0x40]        ; 计算 profile[64] 首地址 [rbp-0x40]
  4011ed:  be 40 00 00 00       mov    esi,0x40              ; 参数 2 (ESI) = 缓冲区容量 64
  4011f2:  48 89 c7             mov    rdi,rax               ; 参数 1 (RDI) = profile 首地址
  4011f5:  e8 a6 fe ff ff       call   4010a0 <fgets@plt>    ; 调用有界输入函数 fgets
  ...
  401228:  48 89 d6             mov    rsi,rdx               ; 参数 2 (RSI) = strlen(profile)
  40122b:  48 89 c7             mov    rdi,rax               ; 参数 1 (RDI) = profile
  40122e:  e8 63 ff ff ff       call   401196 <print_summary>; 寄存器传参调用 print_summary
  401233:  90                   nop
  401234:  c9                   leave                        ; 等价于 mov rsp, rbp; pop rbp
  401235:  c3                   ret                          ; 弹出 8 字节返回地址写入 RIP
```

注意两点：第一，非 PIE 程序的虚拟地址固定落在 `0x401xxx`；第二，`profile` 位于 `[rbp-0x40]`，距离 `Saved RBP`（`[rbp]`）恰好 64 字节，距离 `Saved RIP`（`[rbp+0x8]`）恰好 72 字节（64 + 8）。

### 3. 反汇编对照：现代加固版（PIE + 64 位金丝雀）

```bash
objdump -d -M intel -w x64_hardened | awk '/<read_profile>:/,/^$/'
```

实测反汇编输出（重点观察头尾变化）：

```nasm
00000000000011ff <read_profile>:
    11ff:  f3 0f 1e fa                endbr64
    1203:  55                         push   rbp
    1204:  48 89 e5                   mov    rbp,rsp
    1207:  48 83 ec 50                sub    rsp,0x50                  ; 扩充至 0x50 字节：容纳金丝雀并保持 16 字节对齐
    120b:  64 48 8b 04 25 28 00 00 00 mov    rax,QWORD PTR fs:0x28     ; 从 TLS 读取 8 字节随机 64 位金丝雀
    1214:  48 89 45 f8                mov    QWORD PTR [rbp-0x8],rax   ; 将金丝雀安放在 [rbp-0x8]
    1218:  31 c0                      xor    eax,eax                   ; 清零 EAX，防止寄存器残留金丝雀值
    121a:  48 8d 05 fc 0d 00 00       lea    rax,[rip+0xdfc]           ; PIE 下 RIP 相对寻址加载 "Profile name: "
    1221:  48 89 c7                   mov    rdi,rax
    1224:  b8 00 00 00 00             mov    eax,0x0
    1229:  e8 82 fe ff ff             call   10b0 <printf@plt>
    122e:  48 8b 15 db 2d 00 00       mov    rdx,QWORD PTR [rip+0x2ddb] ; 参数 3 (RDX) = stdin
    1235:  48 8d 45 b0                lea    rax,[rbp-0x50]            ; profile 下移至 [rbp-0x50]
    1239:  be 40 00 00 00             mov    esi,0x40
    123e:  48 89 c7                   mov    rdi,rax
    1241:  e8 8a fe ff ff             call   10d0 <fgets@plt>
    ...
    1285:  48 8b 45 f8                mov    rax,QWORD PTR [rbp-0x8]   ; 返回前取出栈上金丝雀
    1289:  64 48 2b 04 25 28 00 00 00 sub    rax,QWORD PTR fs:0x28     ; 与 TLS 原始随机值比对
    1292:  74 05                      je     1299 <read_profile+0x9a>  ; 一致则允许正常返回
    1294:  e8 07 fe ff ff             call   10a0 <__stack_chk_fail@plt> ; 被篡改则安全中止
    1299:  c9                         leave
    129a:  c3                         ret
```

> [!TIP]
> **逆向视角衔接：一眼识别 32 位与 64 位栈金丝雀**
> 在静态反汇编或 Ghidra 列表中，看到 `gs:0x14`（4 字节 `DWORD`）即可立刻判定为 32 位 Linux 栈金丝雀；看到 `fs:0x28`（8 字节 `QWORD`）则是 64 位 Linux 栈金丝雀。此外，注意 `sub rsp, 0x50` 而非 `0x48`——编译器特意多分配 8 字节填充，正是为了维持 `RSP % 16 == 0` 的 ABI 对齐约定！

---

## 三、16 字节栈对齐机理与 GDB 只读动态核查

### 1. ELF 防护属性静态核验

执行 `readelf` 与 `nm` 对比两个编译产物：

```bash
readelf -h x64_baseline | grep -E "Class:|Machine:|Type:"
readelf -h x64_hardened | grep -E "Class:|Machine:|Type:"
readelf -lW x64_hardened | grep -E "GNU_STACK|GNU_RELRO"
readelf -d x64_hardened | grep -E "BIND_NOW|FLAGS"
nm -u x64_hardened | grep stack_chk
```

实测输出：

```text
  Class:                             ELF64
  Type:                              EXEC (Executable file)
  Machine:                           Advanced Micro Devices X86-64
  Class:                             ELF64
  Type:                              DYN (Position-Independent Executable file)
  Machine:                           Advanced Micro Devices X86-64
  GNU_STACK      0x000000 0x0000000000000000 0x0000000000000000 0x000000 0x000000 RW  0x10
  GNU_RELRO      0x002d98 0x0000000000003d98 0x0000000000003d98 0x000268 0x000268 R   0x1
 0x000000000000001e (FLAGS)              BIND_NOW
 0x000000006ffffffb (FLAGS_1)            Flags: NOW PIE
                 U __stack_chk_fail@GLIBC_2.4
```

输出解读：`x64_baseline` 为非 PIE 的 `EXEC` 可执行文件，而 `x64_hardened` 为开启 **PIE** 的 `DYN` 文件；`readelf -lW` 单行宽输出明确展示 `GNU_STACK` 权限列为 `RW`（不含可执行位 `E`，即已开启 **NX**；注意不可省略 `-W`，否则 ELF64 折行输出会被 `grep` 丢弃权限列）；同时存在 `GNU_RELRO` 与动态段 `BIND_NOW` / `FLAGS_1: NOW`（仅查 `GNU_RELRO` 只能确认 Partial RELRO），证实已开启 **Full RELRO**；导入 `__stack_chk_fail` 则表明 **Stack Canary** 已启用。

### 2. 在 GDB 中实测 `RSP % 16` 栈对齐与 8 字节栈帧元数据

使用合法输入 `"alice_x64"` 在 GDB 中分别于函数入口（`push rbp` 之前）和被调函数体内（序言之后）检查栈指针余数、寄存器参数与保存的 `rbp`/`rip` 位置：

```bash
printf "alice_x64\n" > x64_in.txt
gdb -q -batch \
    -ex "break *read_profile" \
    -ex "break print_summary" \
    -ex "run < x64_in.txt" \
    -ex 'printf "[Entry before push rbp] rsp=%p, rsp%%16=%ld\n", $rsp, (long)$rsp % 16' \
    -ex "info frame" \
    -ex "continue" \
    -ex 'printf "[Inside print_summary after prologue] rsp=%p, rsp%%16=%ld\n", $rsp, (long)$rsp % 16' \
    -ex "info registers rip rsp rbp rdi rsi" \
    -ex "info frame" \
    -ex "continue" \
    ./x64_hardened
```

实测 GDB 输出：

```text
Breakpoint 1, read_profile () at x64_frame_lab.c:10
[Entry before push rbp] rsp=0x7fffffffd4d8, rsp%16=8
Stack level 0, frame at 0x7fffffffd4e0:
 rip = 0x5555555551ff in read_profile (x64_frame_lab.c:10); saved rip = 0x5555555552a8
 Saved registers:
  rip at 0x7fffffffd4d8

Breakpoint 2, print_summary (tag=0x7fffffffd480 "alice_x64", len=9) at x64_frame_lab.c:6
[Inside print_summary after prologue] rsp=0x7fffffffd460, rsp%16=0
rip            0x5555555551dd      0x5555555551dd <print_summary+20>
rsp            0x7fffffffd460      0x7fffffffd460
rbp            0x7fffffffd470      0x7fffffffd470
rdi            0x7fffffffd480      140737488344192
rsi            0x9                 9
Stack level 0, frame at 0x7fffffffd480:
 rip = 0x5555555551dd in print_summary (x64_frame_lab.c:6); saved rip = 0x555555555284
 Saved registers:
  rbp at 0x7fffffffd470, rip at 0x7fffffffd478
Profile name: [alice_x64] accepted 9 bytes
[Inferior 1 (process 57210) exited normally]
```

这份实测输出精准印证了 64 位 ABI 的三条核心规律：
1. **入口对齐规律**：进入 `read_profile` 第一条指令前，由于 `call` 压入了 8 字节返回地址，`rsp = 0x7fffffffd4d8`，因此 `rsp % 16 == 8`；
2. **序言后恢复对齐**：执行 `push rbp`（减 8）和 `sub rsp, 16 的倍数` 后，`print_summary` 函数体内 `rsp = 0x7fffffffd460`，`rsp % 16 == 0`，满足后续调用 `printf` 中 `movaps` 向量指令的对齐要求；
3. **8 字节相邻布局与寄存器传参**：`saved rbp` 在 `0x7fffffffd470`，`saved rip` 在 `0x7fffffffd478`（严格相差 8 字节）；同时参数 `"alice_x64"` 与 `9` 直接分别存放在 `rdi` 和 `rsi` 中。

> [!TIP]
> **逆向视角衔接：在 GDB 中排查莫名其妙的 `movaps` 段错误**
> 无论是编写内联汇编、调试手写汇编程序，还是分析二进制运行期崩溃，如果在 glibc 的 `printf`/`puts`/`scanf` 内部停在 `movaps xmmword ptr [rsp+offset], xmm0` 处报错，第一步应在 GDB 中核对**崩溃指令实际访问的有效内存地址**（例如执行 `p/x $rsp + offset`）末尾十六进制数字是否为 `0`（即 16 字节对齐）。需要区分的是：System V AMD64 ABI 规定的是 `call` 执行前满足 `$rsp % 16 == 0`（进入函数第一条指令时因 `call` 压入 8 字节返回地址，`$rsp` 末尾本应为 `8`）；而 `movaps` 硬件校验的是操作数有效地址 `$rsp + offset` 是否为 16 的倍数（例如 `$rsp` 末尾为 `8` 但指令访问 `[rsp+0x08]` 时同样对齐），因此排查时务必将指令偏移一并计入。

---

> [!WARNING]
> **64 位逆向与安全开发常见坑点**
> 1. **切勿沿用 32 位 4 字节偏移思维**：64 位指针、`Saved RBP` 与 `Saved RIP` 均为 8 字节，且函数前 6 个参数不在栈上而在 `RDI/RSI/RDX/RCX/R8/R9` 寄存器中。
> 2. **不要把 64 位高字节含零误当成安全屏障**：虽然用户态 64 位规范地址高位包含零字节，但这只是硬件寻址格式特性，绝不能替代边界检查与编译器防护。
> 3. **严守授权与合规边界**：任何栈帧与内存安全实验都必须在本地自编译代码或官方授权靶场中开展。

---

## 四、现代 64 位 Linux 二进制纵深防御体系

相比早期 32 位程序，现代 64 位 Linux 默认构建的二进制文件拥有多层次的纵深防护能力：

| 防护层 | 关键编译/系统机制 | 核心安全价值 |
| :--- | :--- | :--- |
| **源码与测试层** | `fgets`/`snprintf` 有界 API + `-fsanitize=address` | 从代码根源杜绝栈缓冲区越界，并在 CI 测试期提前暴露内存缺陷 |
| **栈完整性保护** | 64 位 Stack Canary（`-fstack-protector-strong`，`fs:0x28`） | 函数返回前核验 8 字节随机哨兵，拦截任何覆盖 `Saved RIP` 的线性越界写 |
| **地址空间随机化** | PIE（`-fPIE -pie`）+ 64 位高熵 ASLR | 每次启动随机映射代码段、库与栈基址，64 位超大虚拟空间使地址猜测几乎不可行 |
| **内存权限隔离** | NX/DEP + Full RELRO（`-Wl,-z,relro,-z,now`） | 数据页不可执行，动态链接函数表（GOT）启动后即只读 |
| **硬件级控制流保护** | Intel CET（`-fcf-protection=full`、`endbr64` + Shadow Stack） | 通过硬件影子栈独立备份返回地址，从体系结构层面阻断返回地址篡改 |

---

## 课后动手小练习

### 练习 1：解释 `sub rsp, 0x50` 为何比 `64 + 8` 多出 8 字节

在第二节现代加固版 `x64_hardened` 的反汇编中，`read_profile` 仅声明了一个 64 字节数组 `char profile[64]` 和一个 8 字节栈金丝雀（合计 `72 = 0x48` 字节），但编译器生成的指令却是 `sub rsp, 0x50`（80 字节）。请结合 System V AMD64 ABI 解释原因。

<details>
<summary>点击查看参考答案与解析</summary>

`call` 指令压入 8 字节返回地址后，`RSP % 16 == 8`；函数序言执行 `push rbp`（再压入 8 字节）后，`RSP % 16 == 0`。为了在接下来调用 `printf`、`fgets` 等外部函数前继续维持 `RSP % 16 == 0` 的 16 字节栈对齐要求，`sub rsp, N` 中的 `N` 必须是 16 的整数倍。72 字节（`0x48`）不是 16 的倍数，因此编译器向上圆整到最近的 16 字节倍数 **80 字节（`0x50`）**。

</details>

---

### 练习 2：对比 `x64_baseline` 与 `x64_hardened` 中的字符串寻址差异

观察第二节两个版本的 `objdump` 结果：在 `x64_baseline` 中加载 `"Profile name: "` 使用的是 `mov edi, 0x40201d`，而在 `x64_hardened` 中却变成了 `lea rax, [rip+0xdfc]`。请说明这种变化与哪个 ELF 安全选项直接相关？

<details>
<summary>点击查看参考答案与解析</summary>

这与 **PIE（Position-Independent Executable，位置无关可执行文件）** 直接相关。关闭 PIE（`-no-pie`）时，代码段与只读数据段在链接阶段即固定在绝对地址（如 `0x40201d`）；开启 PIE（`-fPIE -pie`）后，可执行文件加载基址在每次运行时由 ASLR 随机决定，因此编译器必须使用 **RIP 相对寻址（`[rip+offset]`）** 访问常量与全局变量，确保程序在任意基址下都能正确运行。

</details>

---

### 练习 3：从 `info frame` 结果验证 64 位返回地址位置

回顾第三节 GDB 停在 `print_summary` 时的输出：

```text
rbp            0x7fffffffd470
Saved registers:
  rbp at 0x7fffffffd470, rip at 0x7fffffffd478
```

请说明为什么 `saved rip` 的栈地址恰好等于 `rbp + 8`，而在第 4 课的 32 位 x86 环境中它位于 `ebp + 4`？

<details>
<summary>点击查看参考答案与解析</summary>

函数序言执行 `push rbp; mov rbp, rsp` 后，`rbp` 正好指向刚刚压栈的旧帧指针（`saved rbp`）。在它紧邻的高地址上方存放的是 `call` 指令压入的返回地址（`saved rip`）。由于 64 位架构下栈槽与指针宽度为 **8 字节**，因此 `saved rip` 位于 `[rbp + 0x08]`；而在 32 位 x86 架构下指针宽度为 **4 字节**，故对应位置为 `[ebp + 0x04]`。

</details>

<!-- NEXT_STEP_NAV_START -->
---

> ⬅️ 上一课：[C 语言 strstr 子串匹配逻辑缺陷与安全校验](./05-exploiting-c-strstr-function-picoctf-2022-37-rps.md) ｜ 📖 [本课目录](./README.md) ｜ ➡️ 下一课：[函数参数栈传递机制、GDB 动态调试与 Python 测试脚本架构](./07-pwntools-and-gdb-for-buffer-overflow-w-arguments-picoctf-2.md)
