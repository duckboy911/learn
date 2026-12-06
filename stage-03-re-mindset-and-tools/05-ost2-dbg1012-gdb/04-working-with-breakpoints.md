# 模块 4：软件断点、条件断点、硬件监视点（watchpoint）与断点管理（OST2 Dbg1012 — Module 4: Working with Breakpoints & Watchpoints）

> 📍 **当前位置**：[首页](../../README.md) › [🧭 通关向导](../../LEARNING-PATH.md) › [阶段 3](../README.md) › [3.5 GDB 动态调试系统课（OST2 Dbg1012）](./README.md) › 第 4 / 9 课

> | 项目 | 内容 |
> | :--- | :--- |
> | **所属阶段** | [阶段 3：建立逆向思维 + 核心免费工具（Ghidra / GDB）](../README.md) |
> | **所属课程** | [3.5 OST2 系统课 — Debuggers 1012: Introductory GDB](./README.md)（第 4 / 9 课） |
> | **原视频 / 课程直达链接** | [OST2 Dbg1012 — Debuggers 1012: Introductory GDB](https://p.ost2.fyi/courses/course-v1:OpenSecurityTraining2+Dbg1012_IntroGDB+2024_v1/about) |
> | **时长 / 章节范围** | OST2 官网课程模块（Module 4: Working with Breakpoints & Watchpoints） |
> | **前置知识** | x86-64 函数序言（Prologue）与栈帧概念、虚拟内存基础、[模块 3 启动/暂停/重启调试会话](./03-starting-stopping-restarting.md) |
> | **资料溯源与严谨度标注** | 基于本集原视频元数据与对应核心逆向技术原理编写，原样本逐帧细节与偏移请对照原视频；本文全部 C 源码、汇编与 GDB 断点/监视点输出均在本地 Ubuntu x86-64 环境（GCC 13.3 + GNU GDB 15.0）实测验证，可直接复现 |

## 本节学习目标

学完本课后，你将能够：

1. 讲清 **软件断点（`0xCC` / `int3`）** 与 **硬件断点（`DR0`–`DR3`）** 的工作原理、数量上限及内存痕迹差异。
2. 熟练运用函数名、源码行号与绝对地址（`*`）下断点，区分 **`b func`**（跳过序言）与 **`b *func`**（首条指令）的差异。
3. 掌握高频循环场景的精准过滤手段：**条件断点（`if` / `condition`）**、**忽略计数（`ignore`）** 与 **自动命令（`commands`）**。
4. 熟练使用 **监视点（`watch` / `rwatch` / `awatch` / `watch -l`）** 捕获内存读写行为，实现“按数据反查代码”。
5. 读懂 `info breakpoints` 各列含义，熟练执行启用、禁用、删除、清除与跨会话保存/恢复（`save breakpoints` / `source`）。

## 核心英文术语对照表

| 英文术语 | 中文含义 | 本课核心理解 |
| :--- | :--- | :--- |
| **Software Breakpoint (`break` / `b`)** | 软件断点 | GDB 将目标地址首字节替换为 `0xCC`（`int3`），命中后触发 `SIGTRAP` 并由 GDB 透明还原原字节 |
| **`int3` (`0xCC`)** | x86 单字节陷阱指令 | 专用于软件断点的 1 字节机器码，长度仅为 1 字节，确保不会踩坏相邻指令 |
| **Hardware Breakpoint (`hbreak` / `hb`)** | 硬件断点 | 借助 CPU 专用调试寄存器（x86-64 的 `DR0`–`DR3`）实现，**不改写内存代码字节**，但最多同时启用 4 个 |
| **Debug Registers (`DR0`–`DR7`)** | CPU 调试寄存器 | x86/x86-64 处理器内置寄存器：`DR0`–`DR3` 存放最多 4 个监控地址，`DR7` 控制读写/执行触发条件 |
| **Temporary Breakpoint (`tbreak`)** | 临时断点 | 仅生效一次、命中即自动删除的断点（模块 3 的 `start` 底层就是 `tbreak main`） |
| **Function Prologue** | 函数序言 | 函数开头建立栈帧与保存参数的指令序列；带调试符号时 `b func` 会自动跳过序言，而 `b *func` 不会 |
| **Conditional Breakpoint** | 条件断点 | 仅当指定表达式求值为真（如 `i == 77` 或 `$eax == 0x2a`）时才暂停，极大提升循环分析效率 |
| **Ignore Count (`ignore`)** | 断点忽略计数 | 指定某断点跳过前 N 次命中，到第 N+1 次命中才真正中断 |
| **Watchpoint (`watch`)** | 写入监视点（数据断点） | 监视某变量或内存地址的值变化，一旦被写入新值立即停在触发写入的指令之后 |
| **Read / Access Watchpoint (`rwatch` / `awatch`)** | 读取 / 读写访问监视点 | `rwatch` 在内存被读取时断下；`awatch` 在读取或写入任一访问发生时均断下 |
| **Location Watchpoint (`watch -l`)** | 按地址监视点 | 计算表达式的固定虚拟内存地址并持续监控该地址，避免普通局部监视点离开作用域后自动失效 |
| **Pending Breakpoint** | 待定断点 | 针对尚未加载的动态共享库符号预先登记的断点，待 `.so` 被加载进进程后自动解析生效 |

---

## 一、底层原理解密：软件断点（`0xCC`）与硬件断点（`DR0`–`DR3`）

如果只把断点当成“点一下红点停下来”，一旦遇到去符号二进制、完整性自校验或只读固件代码，你就会立刻卡壳。先花两分钟把 GDB 断点的底层机制彻底看穿。

### 1.1 软件断点（`break`）如何用 1 个字节 `0xCC` 劫持执行流？

在 x86 / x86-64 架构上，每当你执行 `b *0x555555555149` 下一个软件断点，GDB 在后台与内核协作完成了下面一整套精密魔术：

```mermaid
flowchart TD
    A["1. 用户执行 b *0x555555555149"] --> B["2. GDB 记录原字节 0xF3\n并通过 ptrace 写入 0xCC (int3)"]
    B --> C["3. 目标进程全速运行\nCPU 执行到 0x555555555149"]
    C --> D["4. 执行 0xCC 触发软件陷阱\n内核向进程发出 SIGTRAP 并暂停"]
    D --> E["5. GDB 接管控制权\n写回原字节 0xF3 并将 RIP 回调 -1"]
    E --> F["6. 用户检查寄存器/内存\n(GDB 隐藏 0xCC，呈现原始指令)"]
    F -->|"用户输入 continue"| G["7. 单步执行完原指令后\n重新写回 0xCC 并恢复全速运行"]
```

从内存字节视角对比，可以直观看出 **目标进程自己看到的内存** 与 **GDB 呈现给你的视图** 的微妙差别：

```text
地址 0x555555555149 (<verify_step> 首指令: endbr64 = f3 0f 1e fa)

  磁盘 ELF 原始字节:          [ f3 ] [ 0f ] [ 1e ] [ fa ] [ 55 ] [ 48 ] ...
                                 |
                    设置软件断点 b *verify_step 后
                                 v
  目标进程 RAM 真实字节:      [ cc ] [ 0f ] [ 1e ] [ fa ] [ 55 ] [ 48 ] ...
                                 ^
                       软件运行期自读内存能看见 0xCC！
                       (GDB 的 x/4xb 会自动帮你“滤掉”0xCC 显示原字节 f3)
```

### 1.2 硬件断点（`hbreak`）为何不改内存，却只有 4 个名额？

与软件断点改写 `.text` 代码段不同，**硬件断点（`hbreak`）** 直接把目标地址写入 CPU 内部的调试地址寄存器 **`DR0`、`DR1`、`DR2`、`DR3`**，并配置控制寄存器 **`DR7`**。CPU 在硬件取指流水线中自动比对当前 `RIP` 是否等于 `DR0`–`DR3`：
- **核心优势**：**完全不修改内存中的任何代码字节**！因此不仅可用于只读存储器（ROM/Flash），而且在逆向分析包含代码完整性校验（检测内存中是否出现 `0xCC`）的程序时完全“隐身”。
- **硬性限制**：x86-64 处理器只提供 **4 个调试地址寄存器（`DR0`–`DR3`）**，且**硬件断点与硬件监视点共用这 4 个槽位**！一旦超额，GDB 会直接报错。

---

## 二、准备本地教学实验程序（含 `0xCC` 内存自观察）

我们在 `/tmp/ost2_dbg1012_lab/` 编写一个安全、精简的 C 实验程序 `bp_lab.c`，专门用来一站式验证本课所有机制：
1. 在 `main()` 开头直接读取 `verify_step` 入口的第一个字节并打印——用实验肉眼证明软件断点真的改写了 RAM 里的 `0xCC`，而硬件断点保持原字节 `0xF3`！
2. 100 次循环调用 `verify_step(i, acc)`——演练条件断点、`ignore` 与 `commands` 自动日志追踪；
3. 全局变量 `g_secret_state` 由 `update_state()` 写入、由 `read_state()` 读取——演练 `watch`、`rwatch`、`awatch` 与 `watch -l`。

```c
// bp_lab.c — OST2 Dbg1012 Module 4 本地教学实验程序
#include <stdio.h>
#include <stdint.h>

// 全局状态变量：用于演示硬件监视点（watch / rwatch / awatch）
volatile int g_secret_state = 10;

int verify_step(int idx, int acc) {
    int delta = (idx * 3 + 7) & 0xff;
    return acc ^ delta;
}

void update_state(int new_val) {
    g_secret_state = new_val;  // 写访问：触发 watch / awatch
}

int read_state(void) {
    return g_secret_state;     // 读访问：触发 rwatch / awatch
}

int main(void) {
    // 读取函数入口首字节，对比软件断点 (0xCC) 与硬件断点对内存的影响
    unsigned char first_byte = *(volatile unsigned char *)(uintptr_t)verify_step;
    printf("[info] verify_step first byte observed by process = 0x%02x\n", first_byte);

    int acc = 0x42;
    for (int i = 0; i < 100; i++) {
        acc = verify_step(i, acc);
        if (i == 35) {
            update_state(acc);
        }
        if (i == 77) {
            int cur = read_state();
            printf("[loop] i=%d, acc=0x%x, state=0x%x\n", i, acc, cur);
        }
    }

    update_state(acc + 1);
    printf("[done] final acc=0x%x, g_secret_state=0x%x\n", acc, read_state());
    return 0;
}
```

编译为带 DWARF 调试信息的可执行文件：

```bash
mkdir -p /tmp/ost2_dbg1012_lab
gcc -g -O0 /tmp/ost2_dbg1012_lab/bp_lab.c -o /tmp/ost2_dbg1012_lab/bp_lab
```

---

## 三、各种下断点姿势与 `b func` vs `b *func` 的关键差异

### 3.1 常见断点定位语法速查

| GDB 命令 | 定位方式 | 说明与典型场景 |
| :--- | :--- | :--- |
| `b verify_step` | 按函数名 | 有调试信息时**自动跳过函数序言**，停在函数体第一条语句 |
| `b *verify_step` | 按函数精确首地址 | 停在函数第一条机器指令（`endbr64` / `push rbp`），**不跳过序言** |
| `b bp_lab.c:28` | 按文件名与源码行号 | 仅适用于带 `-g` 调试符号的二进制 |
| `b *0x555555555157` | 按精确虚拟内存地址 | **逆向去符号二进制的核心写法**，必须带星号 `*` |
| `b *(verify_step+14)` | 按符号加字节偏移 | 精准断在函数内部的某条 `cmp` 或 `jne` 指令上 |
| `tbreak verify_step` | 临时软件断点 | 命中一次后自动销毁（`Disp` 列显示 `del`） |
| `hbreak *verify_step` | 硬件执行断点 | 使用 `DR0`–`DR3`，**需在 `start`/`starti` 启动进程后设置** |

### 3.2 实测验证：`b verify_step` vs `b *verify_step` 与 `0xCC` 现形记

让我们在 GDB 中先反汇编 `verify_step`，再同时下 `b verify_step` 和 `b *verify_step`，观察实测结果：

```text
$ gdb -q /tmp/ost2_dbg1012_lab/bp_lab
(gdb) set disassembly-flavor intel
(gdb) disassemble verify_step
Dump of assembler code for function verify_step:
   0x0000000000001149 <+0>:	endbr64
   0x000000000000114d <+4>:	push   rbp
   0x000000000000114e <+5>:	mov    rbp,rsp
   0x0000000000001151 <+8>:	mov    DWORD PTR [rbp-0x14],edi
   0x0000000000001154 <+11>:	mov    DWORD PTR [rbp-0x18],esi
   0x0000000000001157 <+14>:	mov    edx,DWORD PTR [rbp-0x14]
   ...

# 对比两条看似相似的断点命令！
(gdb) b verify_step
Breakpoint 1 at 0x1157: file /tmp/ost2_dbg1012_lab/bp_lab.c, line 9.
(gdb) b *verify_step
Breakpoint 2 at 0x1149: file /tmp/ost2_dbg1012_lab/bp_lab.c, line 8.

(gdb) run
[info] verify_step first byte observed by process = 0xcc

Breakpoint 2, verify_step (idx=0, acc=0) at /tmp/ost2_dbg1012_lab/bp_lab.c:8
8	int verify_step(int idx, int acc) {
(gdb) x/2i $rip
=> 0x555555555149 <verify_step>:	endbr64
   0x55555555514d <verify_step+4>:	push   rbp
(gdb) x/4xb verify_step
0x555555555149 <verify_step>:	0xf3	0x0f	0x1e	0xfa
```

这段真实输出里藏着 **三个含金量极高的知识点**：
1. **地址偏移差了 14 字节**：`b verify_step` 落在了 `0x1157`（第 9 行，已经越过函数序言）；而 `b *verify_step` 严格落在了函数首地址 `0x1149`（第 8 行 `endbr64`）。
2. **为什么停在 `b *verify_step` 时 GDB 显示 `acc=0`（明明传入了 `0x42`）？** 因为在 `0x1149` 处，函数序言里的 `mov [rbp-0x18], esi` 还没执行，DWARF 调试信息此时去读 `[rbp-0x18]` 栈槽读到的是旧脏值！真正传进来的 `0x42` 此刻还在 `$esi` 寄存器里。这就是为何源码级调试时 `b func` 默认跳过序言；而在无符号汇编逆向时，我们经常用 `b *addr` 精准看未修改前的原始寄存器参数。
3. **亲眼抓住 `0xCC`！** 程序自己打印出 `first byte observed by process = 0xcc`，证明内存中的首字节确实被 GDB 偷偷改成了 `int3`；而同一时刻你在 GDB 里敲 `x/4xb verify_step`，GDB 却给你显示原始字节 `0xf3 0x0f 0x1e 0xfa`——GDB 自动屏蔽了自己的断点痕迹。

### 3.3 换用硬件断点 `hbreak`：内存零痕迹与 4 槽上限实测

现在换用 `hbreak *verify_step` 跑一遍对照（注意必须先 `start` 创建目标进程后，GDB 才能调用内核启用 CPU 硬件调试寄存器）：

```text
(gdb) start
Temporary breakpoint 1, main () at /tmp/ost2_dbg1012_lab/bp_lab.c:23
(gdb) hbreak *verify_step
Hardware assisted breakpoint 2 at 0x555555555149: file /tmp/ost2_dbg1012_lab/bp_lab.c, line 8.
(gdb) c
[info] verify_step first byte observed by process = 0xf3

Breakpoint 2, verify_step (idx=0, acc=0) at /tmp/ost2_dbg1012_lab/bp_lab.c:8
```

看！程序自己读到的字节恢复成了原汁原味的 **`0xf3`**（`endbr64` 首字节），同时 GDB 依然精准地在 `verify_step` 入口断了下来！

那如果贪心连设 5 个硬件断点呢？实测如下：

```text
(gdb) hbreak *verify_step
(gdb) hbreak *update_state
(gdb) hbreak *read_state
(gdb) hbreak *main
(gdb) hbreak *(verify_step+4)
(gdb) c
Warning:
Cannot insert hardware breakpoint 5.
Could not insert hardware breakpoints:
You may have requested too many hardware breakpoints/watchpoints.
Command aborted.
```

> [!TIP]
> **逆向视角衔接**：在分析带有**反调试（Anti-Debugging）**或**代码完整性自校验（CRC32/Hash 检查自身 `.text` 段）**的保护样本时，样本常会扫描自身关键函数里是否存在 `0xCC` 字节。一旦你发现普通 `b` 断点会导致程序异常退出或走入假分支，马上改用 `hbreak`（硬件断点），并且牢记精打细算——你手里只有 4 张“隐身王牌”（`DR0`–`DR3`）。

---

## 四、精准打击大循环：条件断点、`ignore` 与 `commands` 自动追踪

在真实程序里，一个加密/校验函数可能在一个循环里被调用成百上千次。如果手动狂按 `c` 键 77 次，不仅低效还极易按过头。GDB 提供了三把手术刀级利器：

### 4.1 条件断点（`break <loc> if <cond>` 与 `condition`）

只在循环变量 `i == 77` 时断下，前 77 轮全部自动高速放行：

```text
(gdb) b 28 if i == 77
Breakpoint 1 at 0x11dd: file /tmp/ost2_dbg1012_lab/bp_lab.c, line 28.
(gdb) info breakpoints
Num     Type           Disp Enb Address            What
1       breakpoint     keep y   0x00000000000011dd in main at /tmp/ost2_dbg1012_lab/bp_lab.c:28
	stop only if i == 77
(gdb) run
[info] verify_step first byte observed by process = 0xf3

Breakpoint 1, main () at /tmp/ost2_dbg1012_lab/bp_lab.c:28
28	        acc = verify_step(i, acc);
(gdb) print i
$1 = 77
(gdb) print/x acc
$2 = 0x9
```

你也可以给**已经存在的断点**事后追加、修改或取消条件，甚至在无符号逆向里直接拿寄存器写条件：

```text
(gdb) condition 1 $edi == 77          # 无符号程序直接用寄存器（如第一个参数 $edi）做条件
(gdb) condition 1                     # 后面不写表达式：清除 1 号断点的条件，恢复为普通断点
```

### 4.2 忽略计数（`ignore <num> <count>`）

如果你不知道具体判断条件，但只想跳过某个函数前 98 次调用、直接看第 99 次（`idx == 98`）：

```text
(gdb) b verify_step
Breakpoint 1 at 0x1157: file /tmp/ost2_dbg1012_lab/bp_lab.c, line 9.
(gdb) ignore 1 98
Will ignore next 98 crossings of breakpoint 1.
(gdb) run
[info] verify_step first byte observed by process = 0xf3
[loop] i=77, acc=0xe7, state=0x12

Breakpoint 1, verify_step (idx=98, acc=15) at /tmp/ost2_dbg1012_lab/bp_lab.c:9
9	    int delta = (idx * 3 + 7) & 0xff;
```

### 4.3 断点命令列表（`commands <num> ... end`）：把 GDB 变成动态追踪器

有时候你并不想每次停下来手动敲 `print` 再敲 `c`，而是想把最后几轮参数变化自动记录成日志！给断点挂一段 `commands` 即可（首行加 `silent` 可屏蔽 GDB 冗长的停顿提示）：

```text
(gdb) b verify_step if idx >= 97
(gdb) commands 1
Type commands for breakpoint(s) 1, one per line.
End with a line saying just "end".
> silent
> printf "[trace] verify_step(idx=%d, acc=0x%x)\n", idx, acc
> continue
> end
(gdb) run
[info] verify_step first byte observed by process = 0xf3
[loop] i=77, acc=0xe7, state=0x12
[trace] verify_step(idx=97, acc=0x25)
[trace] verify_step(idx=98, acc=0xf)
[trace] verify_step(idx=99, acc=0x22)
[done] final acc=0x12, g_secret_state=0x13
[Inferior 1 (process 54625) exited normally]
```

无需重新编译、无需改一行目标源码，你就用 4 行 GDB 命令无侵入地抓出了目标函数关键轮次的输入输出轨迹！

---

## 五、以数据反查代码：硬件监视点（Watchpoints）全解

普通的断点回答的是 **“当执行到某行代码时停下来”**；而在大型闭源二进制逆向或复杂内存 Bug 排查中，你更常遇到的问题恰恰相反：

> **“我只知道内存 `0x555555558010` 里的状态值莫名其妙被改掉了，但整个程序有上千个函数，到底是谁改的？又是谁读了它？”**

这就是 **监视点（Watchpoint，又称数据断点）** 大显身手的时刻。

### 5.1 三种监视点命令对比

| 命令 | 监控事件 | 底层实现优先级 | 典型逆向/调试用途 |
| :--- | :--- | :--- | :--- |
| **`watch <expr>`** | 写入变化（Write） | 优先硬件 `DR0`–`DR3` | 定位谁篡改了关键标志位、状态变量、缓冲区或返回地址 |
| **`rwatch <expr>`** | 读取访问（Read） | 必须硬件支持 | 定位哪些解密或校验函数读取了密钥缓冲区/用户输入 |
| **`awatch <expr>`** | 读写任一访问（Read/Write） | 必须硬件支持 | 完整追踪某一块敏感数据的整个生命周期 |

### 5.2 实操：`watch -l` 抓写操作与 `awatch` 抓读写全轨迹

在 `bp_lab` 中，先 `start` 启动进程，再用 `watch -l g_secret_state`（按固定内存地址监视写入）和 `awatch g_secret_state`（监视所有读写）实测捕获：

```text
(gdb) start
Temporary breakpoint 1, main () at /tmp/ost2_dbg1012_lab/bp_lab.c:23

# 1. 使用 -l (--location) 按内存地址监控写入：无论离开哪个作用域都持续有效
(gdb) watch -l g_secret_state
Hardware watchpoint 2: -location g_secret_state
(gdb) c
[info] verify_step first byte observed by process = 0xf3

Hardware watchpoint 2: -location g_secret_state

Old value = 10
New value = 18
update_state (new_val=18) at /tmp/ost2_dbg1012_lab/bp_lab.c:15
15	}

# 2. 删除 2 号监视点，改挂 awatch 同时监控读与写
(gdb) delete 2
(gdb) awatch g_secret_state
Hardware access (read/write) watchpoint 3: g_secret_state

(gdb) c
Hardware access (read/write) watchpoint 3: g_secret_state

Value = 18
read_state () at /tmp/ost2_dbg1012_lab/bp_lab.c:19
19	}

(gdb) c
[loop] i=77, acc=0xe7, state=0x12

Hardware access (read/write) watchpoint 3: g_secret_state

Old value = 18
New value = 19
update_state (new_val=19) at /tmp/ost2_dbg1012_lab/bp_lab.c:15
15	}
```

留意一个极其重要的细节：当 `watch` 触发时，GDB 停在**刚刚完成写入的指令的下一条指令**（所以上方停在第 15 行 `}` 而非第 14 行赋值本身），并且贴心地替你打印出 `Old value = 10` 与 `New value = 18`，立刻暴露凶手就是 `update_state()`！

对于**没有符号表的去符号二进制**，你同样可以通过强制类型转换对任意原始虚拟内存地址下监视点：

```text
# 监控地址 0x555555558010 处 4 字节整型值的写入变化
(gdb) watch *(int *)0x555555558010

# 监控地址 0x7fffffffd100 处单个字节的任意读写（例如捕获读取输入字符串第 1 字节的指令）
(gdb) awatch *(unsigned char *)0x7fffffffd100
```

> [!WARNING]
> **监视点三大经典坑点与避坑指南**
> 1. **未启动进程就下 `hbreak` / `watch`**：在 `start` / `starti` 之前目标进程尚未创建，无法启用硬件调试寄存器（实测 `hbreak` 会报错 `No hardware breakpoint support in the target.`），务必先启动进程再设置。
> 2. **警惕跌落到“软件监视点”**：表达式过复杂、监控宽度超限（x86-64 通常最大 8 字节）或 4 个 `DR` 槽位已满时，GDB 可能退化为单步轮询的软件监视点，速度骤降成千上万倍；看到 `Hardware watchpoint` 才是全速硬件模式。
> 3. **局部变量作用域陷阱**：`watch local_var` 在函数返回后会自动删除；跨函数监控某块内存时，务必使用 **`watch -l expr`** 或 **`watch *(int *)0x<地址>`**。

---

## 六、断点全生命周期管理与跨会话持久化

当分析一个复杂程序同时挂了十几个断点与监视点时，保持清单整洁至关重要。

### 6.1 读懂 `info breakpoints`（缩写 `i b`）的每一列

```text
(gdb) info breakpoints
Num     Type            Disp Enb Address            What
1       breakpoint      keep y   0x0000555555555157 in verify_step at bp_lab.c:9
	breakpoint already hit 99 times
2       hw watchpoint   keep y                      -location g_secret_state
3       read watchpoint keep n                      g_secret_state
```

各列含义一目了然：
- **`Num`**：断点编号（所有 `disable` / `enable` / `delete` / `condition` / `ignore` 命令都靠它索引）；
- **`Type`**：断点类型（`breakpoint`、`hw breakpoint`、`hw watchpoint`、`read watchpoint`、`acc watchpoint`）；
- **`Disp`**：命中后处置策略——`keep`（保留）、`del`（一次性删除，如 `tbreak`）、`dis`（命中一次后自动禁用）；
- **`Enb`**：启用状态——`y`（生效中）或 `n`（已暂停禁用，不删除但暂不触发）；
- **`Address` / `What`**：绑定的虚拟地址、函数/行号、监视表达式，以及附加条件与累计命中次数。

### 6.2 常用管理命令与保存/恢复工作流

```text
# 临时禁用 / 重新启用断点（保留条件、命令与编号，无需重敲）
(gdb) disable 1             # 禁用 1 号断点（支持区间，如 disable 1-3）
(gdb) enable 1              # 重新启用 1 号断点
(gdb) enable once 1         # 启用 1 号断点，但下次命中后自动变为禁用 (dis)
(gdb) enable delete 1       # 启用 1 号断点，下次命中后自动删除 (del)

# 删除断点
(gdb) delete 2              # 按编号删除 2 号断点/监视点（缩写 d 2）
(gdb) delete                # 删除全部断点（会弹窗确认）
(gdb) clear verify_step     # 按位置（函数名/行号/*地址）清除断点，适合忘记编号时

# 跨调试会话持久化：下班前把断点导出成脚本，明天一键恢复！
(gdb) save breakpoints /tmp/ost2_dbg1012_lab/my_bps.gdb
```

导出的 `my_bps.gdb` 实际上就是纯文本 GDB 命令脚本（实测生成内容如下）：

```text
break main
break /tmp/ost2_dbg1012_lab/bp_lab.c:28
  condition $bpnum i == 77
```

下次重新打开 GDB 时，只需执行 `source /tmp/ost2_dbg1012_lab/my_bps.gdb`，所有断点及附加条件瞬间原地满血复活！

> [!TIP]
> **逆向视角衔接**：养成 `disable` 优先于 `delete`、定期 `save breakpoints` 的习惯。复杂分析常跨多天进行，挂有复杂 `condition` 或 `commands` 的断点误删后重建耗时；先 `disable` 静音、下班前 `save breakpoints`，再结合模块 5 的寄存器与内存检查（`info reg` / `x`），即可形成高效可复现的工作流。

---

## 课后动手小练习

### 练习 1：解释现象——为什么程序看到的字节与 GDB `x/4xb` 不一样？

你在调试 `bp_lab` 时，对 `verify_step` 下了软件断点 `b *verify_step`，运行后看到下面两行看似矛盾的输出：
- 程序自己打印：`[info] verify_step first byte observed by process = 0xcc`
- 你在 GDB 里输入 `x/4xb verify_step` 显示：`0xf3  0x0f  0x1e  0xfa`

请简要解释为什么二者不一致？如果希望程序自己读取到的首字节仍然是 `0xf3`，同时 GDB 依然能在 `verify_step` 首条指令断下，应该改用什么命令？该命令在 x86-64 上最多能同时设几个？

<details><summary>点击查看参考答案与解析</summary>

1. **不一致的原因**：`b *verify_step` 设置的是**软件断点**。GDB 在启动或恢复目标进程时，会在 RAM 中把 `verify_step` 的首字节 `0xf3` 替换为单字节陷阱指令 `0xCC`（`int3`），并私下记录原字节 `0xf3`。当目标程序自己在运行期间读取自身代码段内存时，读到的就是 RAM 里真实存在的 `0xCC`；而当用户通过 GDB 的 `x/4xb` 或 `disassemble` 查看内存时，GDB 会主动隐藏自己插入的 `0xCC` 并还原展示原始字节 `0xf3`，防止干扰人类阅读汇编。
2. **替代方案与数量限制**：应当先 `start`（或 `starti`）启动目标进程，再使用硬件断点 **`hbreak *verify_step`**。硬件断点利用 CPU 调试寄存器实现，完全不修改内存中的任何指令字节，因此程序读到的仍是 `0xf3`。在 x86-64 架构上，CPU 仅提供 `DR0`–`DR3` 共 **4 个**调试地址寄存器（且与硬件监视点共享），因此最多只能同时生效 4 个。

</details>

### 练习 2：读懂 `b func` 与 `b *func` 的参数陷阱

在无优化编译（`-O0`）的 x86-64 程序 `bp_lab` 中，当你在 `b *verify_step` 处断下时，输入 `print acc` 看到的却不是主函数传入的 `0x42`，而是 `0` 或随机垃圾值；但如果你输入 `b verify_step` 断下，再执行 `print acc` 就能准确看到 `0x42`。请问底层原因是什么？如果不改断点位置、依然停在 `b *verify_step` 处，想看主函数传给 `verify_step(int idx, int acc)` 的第 2 个实参 `acc`，应该查看哪个寄存器？

<details><summary>点击查看参考答案与解析</summary>

1. **底层原因**：`b *verify_step` 严格停在函数第一条指令（`endbr64`）之前，此时函数序言（`push rbp; mov rbp, rsp; mov [rbp-0x14], edi; mov [rbp-0x18], esi`）**尚未执行**。`-O0` 编译生成的 DWARF 调试符号默认从栈帧偏移 `[rbp-0x18]` 读取形参 `acc`，此时寄存器里的实参还没被压入该栈槽，因此 `print acc` 读到的是未初始化的旧栈内容；而 `b verify_step` 会自动跳过函数序言，停在实参已经落入栈槽后的第一条函数体语句处。
2. **直接查看实参的寄存器**：遵循 Linux x86-64 System V ABI 调用约定，前两个整型参数分别通过 **`$rdi`（32 位 `$edi`）** 和 **`$rsi`（32 位 `$esi`）** 传递。因此停在 `b *verify_step` 时，直接执行 `print/x $esi`（或 `info registers esi`）即可看到准确传入的 `0x42`。

</details>

### 练习 3：动手实操——用 `rwatch` 与 `commands` 构建免改码追踪器

请在 `/tmp/ost2_dbg1012_lab/` 编译本文的 `bp_lab.c`，仅在 GDB 中完成以下两项实验（完成后清理临时目录 `rm -rf /tmp/ost2_dbg1012_lab`）：
1. 不看源码，假设你只知道全局变量 `g_secret_state` 的名字（或通过 `print &g_secret_state` 得到的地址），请使用 `start` + `rwatch` 找出程序中**所有读取** `g_secret_state` 的调用点（提示：应捕获两次读取）。
2. 为 `verify_step` 设置一个条件断点 `b verify_step if idx % 25 == 0`，并配合 `commands` 脚本让程序一口气跑完的同时自动打印每次满足条件时的 `idx` 和 `acc` 十六进制值。

<details><summary>点击查看参考答案与解析</summary>

1. **任务 1（使用 `rwatch` 捕获全部读取点）**：
   ```text
   (gdb) start
   (gdb) rwatch g_secret_state
   Hardware read watchpoint 2: g_secret_state
   (gdb) c
   # 第 1 次读命中：位于 main() 内 i == 77 时调用的 read_state()，此时 Value = 18 (0x12)
   (gdb) bt 2
   (gdb) c
   # 第 2 次读命中：位于 main() 末尾 printf 前调用的 read_state()，此时 Value = 19 (0x13)
   (gdb) bt 2
   (gdb) c
   ```
2. **任务 2（条件断点 + `commands` 自动采样日志）**：
   ```text
   (gdb) delete
   (gdb) b verify_step if idx % 25 == 0
   # 注意：delete 不会重置 GDB 断点编号计数器（同一会话下此处新断点编号为 3 而非 1）；
   # 省略编号执行 commands（或写成 commands $bpnum）可自动作用于最新创建的断点，避免硬编码 1 报错
   (gdb) commands
   > silent
   > printf "[sample] idx=%d, acc=0x%x\n", idx, acc
   > continue
   > end
   (gdb) run
   ```
   运行后将自动无停顿输出 `idx=0`（`0x42`）、`idx=25`（`0x5d`）、`idx=50`（`0xef`）、`idx=75`（`0xa`）四次采样记录并正常结束。

</details>

<!-- NEXT_STEP_NAV_START -->
---

> ⬅️ 上一课：[启动（run/start）、暂停、继续与重启调试会话](./03-starting-stopping-restarting.md) ｜ 📖 [本课目录](./README.md) ｜ ➡️ 下一课：[检查与修改寄存器（info reg / set）及内存（x 命令全解）](./05-examining-modifying-registers-memory.md)
