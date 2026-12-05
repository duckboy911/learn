# Bomb Lab Phase 2 全流程静态逆向实战：循环与栈数组还原（2013 Day1 P9: Intro to REing Software - Phase 2 Walkthrough）

> 📍 **当前位置**：[首页](../../README.md) › [🧭 通关向导](../../LEARNING-PATH.md) › [阶段 4](../README.md) › [4.4 经典软件逆向方法论（OST 2013）](./README.md) › 第 9 / 24 课

> | 项目 | 内容 |
> | :--- | :--- |
> | **所属阶段** | [阶段 4：系统化静态/动态分析 + Windows PE/x64dbg 过渡 + 刷题通关](../README.md) |
> | **所属课程** | [4.4 OST — Intro Reverse Engineering Software](./README.md)（第 9 / 24 课） |
> | **原视频 / 课程直达链接** | [2013 Day1 P9: Intro to REing Software - Phase 2 Walkthrough（YouTube 原视频）](https://www.youtube.com/watch?v=FMQyPKP-_AI&list=PLUFkSN0XLZ-nXcDG89jS9iqKBnNHmz7Qw&index=9) ｜ [OpenSecurityTraining 课程主页](http://www.OpenSecurityTraining.info/IntroductionToReverseEngineering.html) |
> | **时长 / 章节范围** | 28:23（Day 1 第 9 讲：Bomb Lab Phase 2 完整静态拆解实操——辅助函数、栈数组、循环体与递推式还原） |
> | **前置知识** | 第 4–8 课（Basic RE Algorithm 基本逆向算法、`answers.txt` 拆弹文件、Phase 2 导学）、32 位 x86 寄存器与栈帧基础、C 语言数组与 `for` 循环 |
> | **资料溯源与严谨度标注** | 基于本集原视频元数据与对应核心逆向技术原理编写，原样本逐帧细节与偏移请对照原视频；文中全部等价教学靶场 C 源码、32 位 x86 / 64 位 x86-64 反汇编与运行结果均在本地 Linux（GCC 13.3 / GNU Binutils 2.42）实测验证，可直接复现 |

---

> [!NOTE]
> **架构与工具时代对照说明**：原课（OpenSecurityTraining 2013，讲师 Frank Poz）基于 **32 位 x86（`EAX/EBX/ESP/EBP`、`cdecl`/`stdcall` 调用约定）** 与经典 **IDA Pro** 静态视图演示；并且请注意课程节奏——正式的动态调试器教学安排在 Day 1 第 14 课（*Debugging*），因此本集重点锤炼**纯静态反汇编阅读 + 符号注释重构 + 手工状态表推演**的硬核功底。本教材在忠实还原 32 位经典方法论的同时，同步补充现代 **64 位 x86-64（System V AMD64）** 与 **Ghidra** 反编译对照视角，帮助你无缝衔接当下工程实践。

---

## 本节学习目标

学完本课后，你将能够：

1. **完整演练“基本逆向算法（Basic RE Algorithm）”**：在不动用动态调试器的前提下，遵循“定位入口 → 拆解辅助函数 → 映射栈数组 → 剖析循环三要素 → 推演递推式 → 写入答案文件验证”的六步闭环，独立打通 Bomb Lab Phase 2 类循环关卡。
2. **彻底看懂 32 位 `cdecl` 多参数栈传参机制**：能从连续的 `lea` + `push` 指令与 `add esp, 0x20` 精准反推出 `sscanf(input, "%d %d %d %d %d %d", ...)` 的参数顺序、栈数组基址与解析个数校验逻辑。
3. **快速识别汇编控制流图（CFG）中的循环结构**：准确辨认循环回边（Back Edge）、循环变量初始化、基址-变址比例寻址 `[ebp + eax*4 - 0x24]` 以及编译器常见的“负偏移错位寻址”技巧，并借助手工状态表零失误推出完整整数序列。
4. **自如完成 32 位 x86 到 64 位 x86-64 / Ghidra 的迁移**：理解 64 位下 `sscanf` 8 个参数“前 6 进寄存器 + 后 2 压栈”的溢出传参规律，以及编译器将索引循环优化为指针步进循环（Pointer-Stride Loop）的识别方法。

---

## 核心英文术语对照表

| 英文术语 | 中文含义 | 本课核心理解 |
| :--- | :--- | :--- |
| **Basic RE Algorithm** | 基本逆向算法 | OST 课程核心方法论：先看调用关系与字符串定位边界，再自顶向下拆解函数、重命名变量、标注注释、推导约束并验证假设 |
| **Control Flow Graph (CFG)** | 控制流图 | IDA Pro / Ghidra 图形视图将函数切分为基本块并用箭头连接；向上的箭头几乎总是循环特征 |
| **Back Edge** | 回边 | CFG 中从基本块末尾指向上方更早地址基本块的跳转边，是静态分析定位 `for`/`while` 循环的第一视觉锚点 |
| **Helper Function** | 辅助函数 | 被主逻辑调用的子函数（如 `read_six_numbers`）；逆向时应先弄清它的“输入/输出契约”，再回到调用方继续推理 |
| **Stack Array** | 栈上局部数组 | 在函数栈帧内连续开辟的一段定长内存（如 `int nums[6]` 占 24 字节），元素地址按固定步长（4 字节）紧密排列 |
| **`cdecl` Calling Convention** | 32 位 C 调用约定 | 参数按**从右向左**顺序依次 `push` 入栈，返回值放 `EAX`，调用结束后由**调用方**用 `add esp, N` 平衡栈空间 |
| **Scaled Index Addressing** | 比例变址寻址 | 形如 `[ebp + eax*4 - 0x20]` 的寻址表达式，其中 `*4` 暴露了元素宽度为 4 字节（32 位 `int`） |
| **Loop Invariant / Recurrence** | 循环不变量 / 递推关系 | 循环每次迭代必须满足的数学约束（例如 $a_i = a_{i-1} \times (i + 1)$ 或 $a_i = 2 \cdot a_{i-1}$），是还原密码序列的核心公式 |
| **Callee-Saved Register** | 被调用方保存寄存器 | 如 32 位 x86 的 `EBX`/`ESI`/`EDI`；编译器偏爱把跨函数调用或循环计数器放进这些寄存器中，并在函数开头 `push`、结尾 `pop` |
| **Manual State Tracing** | 手工状态表推演 | 在纸面或笔记中列出每次循环迭代的寄存器与数组元素快照表，防止人脑心算时出现差一错误（Off-by-One） |
| **Pointer-Stride Loop** | 指针步进循环 | 编译器开启优化后，用指针每次加 4（`add rdx, 0x4`）替代下标每次加 1 再乘 4 的常见循环形态 |
| **Answers File (`answers.txt`)** | 拆弹答案文件 | 逐行保存已破解各关卡答案的文本文件，作为命令行参数传入 Bomb 程序，避免反复手工输入已通过的 Phase 1 |

---

## 一、从 Phase 1 到 Phase 2：逆向思维的跃迁

在前面的第 5–7 课中，你已经用“基本逆向算法”轻松拆掉了 Phase 1：那本质上是一条平铺直叙的单分支逻辑（读取一行字符串 → 调用 `strings_not_equal` 与 `.rodata` 中的明文比对 → 相等即通过）。

而进入 **Phase 2（28 分钟完整实战拆解）** 后，程序复杂度陡然提升了一个台阶：

1. **逻辑不再集中在单一函数里**：`phase_2` 一上来先调用了一个辅助函数 `read_six_numbers`，把输入解析与合法性初筛封装起来。
2. **数据从“只读字符串”变成了“栈上整数数组”**：输入不再是直接拿去比对的字符串，而是被解析成 6 个连续存放的 32 位整数 `nums[0..5]`。
3. **控制流从“单次判断”升级为“条件循环 + 数学递推”**：程序不再硬编码目标数字，而是用循环逐项验证相邻元素之间是否满足某种递推公式。

为了避免面对几十行汇编时一头雾水，Frank Poz 在本集中反复示范了如何把 **Basic RE Algorithm** 落地为一条可复制的六步静态分析流水线：

```mermaid
flowchart TD
    S1["1. 定位 phase_2 入口与失败锚点 explode_bomb"] --> S2["2. 跟进辅助函数 read_six_numbers 解析输入契约"]
    S2 --> S3["3. 还原 phase_2 栈帧与 6 元素整数数组基址"]
    S3 --> S4["4. 在 CFG 中锁定回边并提取循环三要素"]
    S4 --> S5["5. 建立手工状态推演表算出完整 6 个整数"]
    S5 --> S6["6. 写入 answers.txt 运行靶场完成闭环验证"]
```

> [!TIP]
> **逆向视角衔接**：真实软件分析（如解析二进制协议、审计授权校验算法、逆向恶意软件配置解密循环）中，90% 的核心代码都不是平铺直叙的，而是“**输入解析函数 + 局部缓冲区 + 循环变换**”的三段式结构。把 Phase 2 练到条件反射，以后看任何加密/校验循环都不会发怵。

---

## 二、等价教学靶场构建：本地可复现 Phase 2 实验

因为不同版本的 CMU/OST Bomb Lab 二进制在编译时间、编译器版本和递推公式上各有变体（有的版本验证倍增序列 $a_i = 2 \cdot a_{i-1}$，即 `1 2 4 8 16 32`；有的经典版本验证阶乘序列 $a_i = a_{i-1} \cdot (i + 1)$，即 `1 2 6 24 120 720`；还有版本验证等差或前两项之和），**死记硬背网上的“答案数字”毫无意义**——真正的目标是掌握从汇编直接读出公式的能力。

下面我们编写一个完全等价的本地教学靶场 `phase2_lab.c`（采用经典的阶乘递推模型，并在命令行支持传入 `answers.txt` 文件），分别编译为 **32 位 x86 目标文件**（忠实还原 2013 OST 课程环境）和 **64 位 x86-64 可执行文件**（用于现代对照与真机运行验证）。

### 2.1 等价教学靶场源码（`phase2_lab.c`）

```c
#include <stdio.h>
#include <stdlib.h>
#include <string.h>

// 模拟炸弹爆炸：打印提示并以非零状态退出
static void explode_bomb(void) {
    puts("BOOM!!! The bomb has blown up.");
    exit(1);
}

// 辅助函数：从输入行解析 6 个十进制整数，存入调用方提供的数组
__attribute__((noinline))
void read_six_numbers(const char *input, int *nums) {
    int count = sscanf(input, "%d %d %d %d %d %d",
                       &nums[0], &nums[1], &nums[2],
                       &nums[3], &nums[4], &nums[5]);
    if (count < 6) {
        explode_bomb();
    }
}

// Phase 2 主逻辑：校验首项及后续 5 项的递推关系
__attribute__((noinline))
void phase_2(const char *input) {
    int nums[6];
    read_six_numbers(input, nums);

    // 基准条件校验：第 0 个数必须为 1
    if (nums[0] != 1) {
        explode_bomb();
    }

    // 循环校验：每一项必须等于前一项乘以 (i + 1)
    for (int i = 1; i < 6; i++) {
        if (nums[i] != nums[i - 1] * (i + 1)) {
            explode_bomb();
        }
    }
}

int main(int argc, char **argv) {
    FILE *fp = stdin;
    char line[128];

    // 支持像原课第 7 课那样传入 answers.txt 文件
    if (argc >= 2) {
        fp = fopen(argv[1], "r");
        if (!fp) {
            perror("fopen");
            return 1;
        }
    }

    if (!fgets(line, sizeof(line), fp)) {
        explode_bomb();
    }
    phase_2(line);
    puts("That's number 2. Keep going!");

    if (fp != stdin) {
        fclose(fp);
    }
    return 0;
}
```

> 在学习时，请先**假装自己没看过上面的 C 源码**——下面我们将站在纯逆向工程师的视角，仅凭 `objdump` 生成的反汇编文本，一步步把它从机器码还原回等价 C 逻辑！

### 2.2 本地编译命令（32 位对照 + 64 位可运行实验）

你可以在 Linux 终端的 `/tmp` 目录下执行以下命令进行复现（若未安装 32 位运行库 `gcc-multilib`，`-m32 -c` 依然可以直接编译出 32 位目标文件供反汇编学习）：

```bash
# 1. 编译 64 位可运行教学靶场（关闭 PIE 与栈保护，便于清晰观察基本结构）
gcc -O1 -fno-omit-frame-pointer -no-pie -fno-stack-protector /tmp/phase2_lab.c -o /tmp/phase2_lab

# 2. 若想生成 32 位 x86 经典反汇编对照，可将 read_six_numbers 与 phase_2 单独放进 phase2_32.c
#    （用 extern 声明 sscanf 和 explode_bomb，无需 32 位 libc 头文件）后编译为 .o：
gcc -m32 -O1 -fno-omit-frame-pointer -fno-pic -fno-stack-protector -c /tmp/phase2_32.c -o /tmp/phase2_32.o

# 3. 以 Intel 语法反汇编并显示符号重定位信息
objdump -dr -M intel /tmp/phase2_32.o
objdump -d  -M intel /tmp/phase2_lab
```

---

## 三、第一步静态实操：解剖辅助函数 `read_six_numbers`

在 IDA Pro 中打开二进制并双击进入 `phase_2` 后，我们做的第一件事绝不是一头扎进后面的循环，而是先看它开头调用了什么子函数。看到 `call read_six_numbers`（在去符号的样本中可能是 `sub_8049210`），先双击进去摸清它的“输入输出契约”。

以下是本地 `gcc -m32 -O1` 实测生成的 32 位 x86 反汇编（带完整逐行中文注释）：

```nasm
00000000 <read_six_numbers>:
   0:  55                    push   ebp                      ; 保存调用方栈帧基址
   1:  89 e5                 mov    ebp, esp                 ; 建立当前函数栈帧基址 EBP
   3:  83 ec 08              sub    esp, 0x8                 ; 为 16 字节栈对齐预留 8 字节空间
   6:  8b 45 0c              mov    eax, DWORD PTR [ebp+0xc] ; 取第 2 个参数 nums（数组首地址）到 EAX
   9:  8d 50 14              lea    edx, [eax+0x14]          ; 计算 &nums[5]（0x14 = 20 = 5 * 4）
   c:  52                    push   edx                      ; 第 8 参入栈：&nums[5]
   d:  8d 50 10              lea    edx, [eax+0x10]          ; 计算 &nums[4]（0x10 = 16 = 4 * 4）
  10:  52                    push   edx                      ; 第 7 参入栈：&nums[4]
  11:  8d 50 0c              lea    edx, [eax+0xc]           ; 计算 &nums[3]（0xc  = 12 = 3 * 4）
  14:  52                    push   edx                      ; 第 6 参入栈：&nums[3]
  15:  8d 50 08              lea    edx, [eax+0x8]           ; 计算 &nums[2]（0x8  =  8 = 2 * 4）
  18:  52                    push   edx                      ; 第 5 参入栈：&nums[2]
  19:  8d 50 04              lea    edx, [eax+0x4]           ; 计算 &nums[1]（0x4  =  4 = 1 * 4）
  1c:  52                    push   edx                      ; 第 4 参入栈：&nums[1]
  1d:  50                    push   eax                      ; 第 3 参入栈：&nums[0]（即 nums 本身）
  1e:  68 00 00 00 00        push   0x0                      ; 第 2 参入栈：格式化字符串地址（重定位至 .rodata.str1.1 -> "%d %d %d %d %d %d"）
  23:  ff 75 08              push   DWORD PTR [ebp+0x8]      ; 第 1 参入栈：input（用户输入字符串指针）
  26:  e8 fc ff ff ff        call   sscanf                   ; 调用 sscanf(input, "%d %d %d %d %d %d", &nums[0], ..., &nums[5])
  2b:  83 c4 20              add    esp, 0x20                ; 调用方清理栈上 8 个参数（8 * 4 = 32 = 0x20 字节，典型 cdecl）
  2e:  83 f8 05              cmp    eax, 0x5                 ; 比较 sscanf 返回值（成功解析的字段数）与 5
  31:  7e 02                 jle    35 <read_six_numbers+0x35> ; 若 EAX <= 5（即解析不足 6 个整数），跳去引爆炸弹
  33:  c9                    leave                           ; 恢复 ESP 与 EBP
  34:  c3                    ret                             ; 安全返回调用方 phase_2
  35:  e8 fc ff ff ff        call   explode_bomb             ; 引爆炸弹分支
  3a:  eb f7                 jmp    33 <read_six_numbers+0x33> ; 防御性跳转（explode_bomb 实际会 exit 退出）
```

这段 20 多行汇编里藏着 4 个逆向工程师必须一眼看穿的“黄金线索”：

1. **如何判断 `read_six_numbers` 有几个参数？**
   观察访问 `[ebp + 正偏移]` 的指令：
   - `[ebp + 0x8]`：第 1 个参数（`input` 字符串指针，因为 `ebp + 0x0` 是旧 `ebp`，`ebp + 0x4` 是返回地址）。
   - `[ebp + 0xc]`：第 2 个参数（`nums` 数组首地址）。
2. **如何识别 `cdecl` 从右向左压栈？**
   在 `call sscanf` 之前，一共有 **8 条 `push` 指令**，紧接着 `call` 返回后立刻执行 `add esp, 0x20`（$0x20 = 32 = 8 \times 4$ 字节）。栈顶（最后压入）的是第 1 参数 `input`，紧挨着是第 2 参数格式化字符串 `"%d %d %d %d %d %d"`，再往下依次是 `&nums[0]` 到 `&nums[5]`。
3. **为什么用 `lea edx, [eax+0x14]` 而不是 `mov edx, [eax+0x14]`？**
   `sscanf` 需要的是**接收变量的地址（指针）**，而不是数组里原来的垃圾值！`lea`（Load Effective Address）只做加法 `eax + 0x14`，完全不访问内存，正是 C 语言取地址运算符 `&nums[5]` 的精确机器码翻译。
4. **为什么 C 源码写 `count < 6`，汇编却变成 `cmp eax, 0x5` + `jle`？**
   对于整数而言，`count < 6` 与 `count <= 5` 完全等价，GCC 在 `-O1` 下经常做这种边界重写。逆向时看到 `cmp eax, 5; jle explode_bomb`，要立刻在脑中换算为：“**必须成功解析至少 6 个整数，否则爆炸！**”

下面用一张对齐的 ASCII 栈帧图，把 `call sscanf` 触发瞬间 32 位内存里 `phase_2` 数组与 `read_six_numbers` 压栈参数的对应关系画清楚：

```text
高地址
+--------------------------------------------+  <-- phase_2 栈帧 (EBP_p2)
|  [EBP_p2 + 0x08]  input (用户输入字符串指针) |
|  [EBP_p2 + 0x04]  返回地址 (回到 main)       |
|  [EBP_p2 + 0x00]  保存的旧 EBP               |
|  [EBP_p2 - 0x04]  保存的旧 EBX               |
|  [EBP_p2 - 0x0c]  nums[5]  <-- eax + 0x14  |  ^
|  [EBP_p2 - 0x10]  nums[4]  <-- eax + 0x10  |  |
|  [EBP_p2 - 0x14]  nums[3]  <-- eax + 0x0c  |  | 6 个连续 int (24 字节)
|  [EBP_p2 - 0x18]  nums[2]  <-- eax + 0x08  |  | nums[0] 在最低地址
|  [EBP_p2 - 0x1c]  nums[1]  <-- eax + 0x04  |  |
|  [EBP_p2 - 0x20]  nums[0]  <-- eax (基址)   |  v
|       ... (对齐填充与传入 read_six_numbers 的 2 个参数) ...
+--------------------------------------------+  <-- read_six_numbers 栈帧 (EBP_r6)
|  [EBP_r6 + 0x0c]  nums (指向 EBP_p2 - 0x20) |
|  [EBP_r6 + 0x08]  input                    |
|  [EBP_r6 + 0x04]  返回地址 (回到 phase_2)    |
|  [EBP_r6 + 0x00]  保存的旧 EBP_p2            |
|  [EBP_r6 - 0x08]  对齐填充 (sub esp, 0x8)   |
|  [ESP + 0x1c]     第 8 参: &nums[5]         |  ^
|  [ESP + 0x18]     第 7 参: &nums[4]         |  |
|  [ESP + 0x14]     第 6 参: &nums[3]         |  | cdecl 压入的 8 个参数
|  [ESP + 0x10]     第 5 参: &nums[2]         |  | 共 0x20 (32) 字节
|  [ESP + 0x0c]     第 4 参: &nums[1]         |  | 调用后 add esp, 0x20 释放
|  [ESP + 0x08]     第 3 参: &nums[0]         |  |
|  [ESP + 0x04]     第 2 参: "%d %d %d %d %d %d"
|  [ESP + 0x00]     第 1 参: input            |  v  <-- 调用 sscanf 时的 ESP
+--------------------------------------------+
低地址
```

> [!TIP]
> **IDA Pro / Ghidra 提效实战技巧**：在原视频中，Frank Poz 一边读汇编一边高频使用 IDA 快捷键做“认知卸载”——按 **`N`** 将 `var_20` 重命名为 `nums`、把未命名子函数改为 `read_six_numbers`；按 **`*`**（Array 快捷键）把栈上 24 字节合并声明为 `int nums[6]`；按 **`;`** 在关键比较指令右侧写下可读注释（如 `; must parse 6 ints`）。在 **Ghidra** 中对应操作完全一致：选中栈变量按 **`L`** 重命名，按 **`Ctrl+L`** 将类型改为 `int[6]`，反编译窗口立刻会自动把满屏指针偏移重写成清爽的 `nums[i]`！

---

## 四、第二步静态实操：剖析 `phase_2` 的循环三要素与递推公式

弄清 `read_six_numbers` 只是把 6 个空格分隔的整数依次写入 `[ebp-0x20]` 到 `[ebp-0x0c]` 之后，我们切回 `phase_2` 函数本体。

以下是同一份 32 位目标文件（`phase2_32.o`）中 `phase_2` 的完整反汇编：

```nasm
0000003c <phase_2>:
  3c:  55                    push   ebp                      ; 保存旧栈帧基址
  3d:  89 e5                 mov    ebp, esp                 ; 建立当前栈帧
  3f:  53                    push   ebx                      ; 保存 callee-saved 寄存器 EBX（稍后作循环计数器）
  40:  83 ec 2c              sub    esp, 0x2c                ; 开辟局部变量与对齐空间（含 nums[6]）
  43:  8d 45 e0              lea    eax, [ebp-0x20]          ; 取局部数组 nums[0] 首地址 -> EAX
  46:  50                    push   eax                      ; 第 2 参入栈：nums
  47:  ff 75 08              push   DWORD PTR [ebp+0x8]      ; 第 1 参入栈：input
  4a:  e8 fc ff ff ff        call   read_six_numbers         ; 解析 6 个整数写入 [ebp-0x20 .. ebp-0x0c]
  4f:  83 c4 10              add    esp, 0x10                ; 清理传参与对齐空间
  52:  83 7d e0 01           cmp    DWORD PTR [ebp-0x20],0x1 ; 校验 nums[0] == 1 ?
  56:  75 07                 jne    5f <phase_2+0x23>        ; 若 nums[0] != 1，跳去 0x5f 引爆炸弹
  58:  bb 01 00 00 00        mov    ebx, 0x1                 ; [循环初始化] EBX = 1（循环变量 i = 1）
  5d:  eb 0c                 jmp    6b <phase_2+0x2f>        ; 首次进入循环体 0x6b
  5f:  e8 fc ff ff ff        call   explode_bomb             ; nums[0] 校验失败的爆炸块
  64:  eb f2                 jmp    58 <phase_2+0x1c>        ; （不可达，因 explode_bomb 会 exit）

; --- 循环边界检查块（Loop Header / Condition Check）---
  66:  83 fb 06              cmp    ebx, 0x6                 ; [循环终止判断] EBX == 6 ?
  69:  74 19                 je     84 <phase_2+0x48>        ; 若 EBX == 6，说明全部 6 项校验通过，跳至退出块 0x84

; --- 循环体（Loop Body）---
  6b:  89 d8                 mov    eax, ebx                 ; EAX = i（当前轮次索引：1, 2, 3, 4, 5）
  6d:  83 c3 01              add    ebx, 0x1                 ; [步进] EBX = i + 1（下轮索引，也恰好是本轮乘数！）
  70:  89 da                 mov    edx, ebx                 ; EDX = i + 1（准备做乘法的左操作数）
  72:  0f af 54 85 dc        imul   edx, DWORD PTR [ebp+eax*4-0x24] ; 核心！EDX = (i + 1) * nums[i - 1]
  77:  39 54 85 e0           cmp    DWORD PTR [ebp+eax*4-0x20], edx ; 比较 nums[i] 与 EDX
  7b:  74 e9                 je     66 <phase_2+0x2a>        ; [回边！] 若相等，向上跳回 0x66 检查是否循环结束
  7d:  e8 fc ff ff ff        call   explode_bomb             ; 若不等，引爆炸弹
  82:  eb e2                 jmp    66 <phase_2+0x2a>        ; （不可达）

; --- 拆弹成功返回块（Epilogue）---
  84:  8b 5d fc              mov    ebx, DWORD PTR [ebp-0x4] ; 恢复被调用方保存的 EBX
  87:  c9                    leave                           ; 撤销栈帧（mov esp, ebp; pop ebp）
  88:  c3                    ret                             ; 成功返回，Phase 2 拆弹完成！
```

### 4.1 攻克最让新手懵圈的“错位寻址”：`[ebp+eax*4-0x24]`

如果你是第一次在汇编里看到第 `0x72` 行和第 `0x77` 行，很可能会瞬间皱眉：

```nasm
72: imul edx, DWORD PTR [ebp+eax*4-0x24]
77: cmp  DWORD PTR [ebp+eax*4-0x20], edx
```

“等等！前面 `lea eax, [ebp-0x20]` 明明告诉我们数组 `nums` 是从 `ebp - 0x20` 开始的，怎么第 `0x72` 行突然冒出来一个 **`ebp - 0x24`**？数组越界了吗？”

**绝对没有越界！这正是编译器经典的代数化简技巧。** 把基址公式展开一秒破案：

- 数组基址：$\text{base} = \text{ebp} - \text{0x20}$
- 当前元素 `nums[i]`（此处 `eax = i`）：
  $$\text{addr}(\text{nums}[i]) = (\text{ebp} - \text{0x20}) + i \times 4 = \text{ebp} + \text{eax} \times 4 - \text{0x20}$$
- 前一个元素 `nums[i - 1]`：
  $$\text{addr}(\text{nums}[i - 1]) = (\text{ebp} - \text{0x20}) + (i - 1) \times 4 = (\text{ebp} - \text{0x20}) + i \times 4 - 4 = \text{ebp} + \text{eax} \times 4 - \text{0x24}$$

编译器把原本需要在运行期执行的“先减 1、再乘 4”两步运算，在编译期直接合并进了常量偏移 `-0x20 - 4 = -0x24`，省掉了一条减法指令！因为循环入口保证 `eax = i >= 1`，当 `eax = 1` 时，`ebp + 1*4 - 0x24` 恰好就是 `ebp - 0x20`（也就是 `nums[0]`）！

### 4.2 拆解循环三要素并建立手工状态推演表

在 IDA Pro 的控制流图（CFG）里，地址 `0x7b` 处的 `je 66` 是一条醒目的**向上回指箭头（回边）**。顺着这条回边，立刻可以提炼出整个循环的三要素：

1. **初始化（Initialization）**：
   - `0x52` 强约束 `nums[0] == 1`。
   - `0x58` 设置初始索引 `ebx = 1`，随后无条件跳入循环体 `0x6b`。
2. **循环体与递推式（Body & Recurrence）**：
   - 备份当前索引：`eax = ebx`（记作 $i$）。
   - 自增并复用为乘数：`ebx = i + 1`，`edx = ebx = i + 1`。
   - 乘法计算：`edx = (i + 1) * nums[i - 1]`。
   - 校验条件：`nums[i] == edx`，即：
     $$\text{nums}[i] = \text{nums}[i - 1] \times (i + 1)$$
3. **终止条件（Exit Condition）**：
   - 跳回 `0x66` 判断 `ebx == 6`（注意此时 `ebx` 已经提前 `+1` 过了！）。当 `i = 5` 的校验完成后，`ebx` 变为 `6`，命中 `je 84` 安全退出。

下面我们用 Frank Poz 极力推荐的**手工状态推演表（Manual Trace Table）**逐轮演算，确保绝不犯差一错误：

| 迭代轮次 | 入口 `EBX` | `EAX` (`i`) | 自增后 `EBX` / 乘数 `EDX` | 读取前项 `[ebp+eax*4-0x24]` | 期望值 `EDX` | 校验目标 `[ebp+eax*4-0x20]` | 跳回 `0x66` 后判断 `EBX==6` |
| :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: |
| 基准 | — | — | — | — | `1` | `nums[0] = 1` | — |
| 第 1 轮 | `1` | `1` | `2` | `nums[0] = 1` | $1 \times 2 = 2$ | `nums[1] = 2` | `2 == 6` (否，继续) |
| 第 2 轮 | `2` | `2` | `3` | `nums[1] = 2` | $2 \times 3 = 6$ | `nums[2] = 6` | `3 == 6` (否，继续) |
| 第 3 轮 | `3` | `3` | `4` | `nums[2] = 6` | $6 \times 4 = 24$ | `nums[3] = 24` | `4 == 6` (否，继续) |
| 第 4 轮 | `4` | `4` | `5` | `nums[3] = 24` | $24 \times 5 = 120$ | `nums[4] = 120` | `5 == 6` (否，继续) |
| 第 5 轮 | `5` | `5` | `6` | `nums[4] = 120` | $120 \times 6 = 720$ | `nums[5] = 720` | `6 == 6` (**是，跳 `0x84` 拆弹成功！**) |

于是，仅靠纯静态分析，我们就以 100% 的数学确定性推出了本靶场的 Phase 2 拆弹密码：

```text
1 2 6 24 120 720
```

> [!WARNING]
> **新手分析 Phase 2 最常踩的 4 个大坑**：
> 1. **把“递增时机”看反导致乘数差一**：注意本例中 `add ebx, 0x1` 出现在 `imul` **之前**，因此当 `eax = 1` 时乘数是 `2` 而非 `1`！如果凭直觉以为乘数是 `i`，就会误算出 `1 1 2 6 24 120` 导致当场引爆。**务必按指令先后顺序填状态表**。
> 2. **把 IDA 图形视图的红绿箭头看反**：在 IDA Pro Graph View 中，**绿色箭头代表条件跳转成立（Jump Taken）**，**红色箭头代表条件不成立顺序落入（Fall-through）**，**蓝色箭头代表无条件跳转（`jmp`）**。看到 `jne explode_bomb` 时，安全路径反而是**红色箭头**！
> 3. **混淆 `lea` 与 `mov`**：看到 `lea edx, [eax+0x14]` 时，千万不要以为它从内存里读出了 `nums[5]` 的数值；它算出来的永远是地址指针。
> 4. **`answers.txt` 换行符陷阱**：在 Windows 记事本或跨平台编辑 `answers.txt` 时，多余的空行或特殊不可见字符会导致 `read_line()` 读到错位行（比如把 Phase 2 的答案喂给了 Phase 1）。建议始终使用 LF (`\n`) 纯文本格式，且每关严格占一行。

---

## 五、现代 64 位 x86-64 与 Ghidra 对照视角

掌握了 2013 年 32 位 x86 的经典分析法之后，我们立刻来看看**同一份 C 源码**在现代 64 位 Linux（System V AMD64 ABI，GCC 13.3 `-O1`）下编译出来的汇编长什么样。这种跨代对照会让你瞬间打通新老教材的任督二脉。

### 5.1 64 位 `read_six_numbers`：8 个参数如何“6 寄存器 + 2 压栈”？

```nasm
0000000000401210 <read_six_numbers>:
  401210:  f3 0f 1e fa           endbr64                    ; Intel CET 间接跳转着陆点标记
  401214:  55                    push   rbp
  401215:  48 89 e5              mov    rbp, rsp
  401218:  48 89 f2              mov    rdx, rsi            ; 第 3 参 RDX = &nums[0]（原 RSI 是第 2 参 nums）
  40121b:  48 8d 4e 04           lea    rcx, [rsi+0x4]      ; 第 4 参 RCX = &nums[1]
  40121f:  48 8d 46 14           lea    rax, [rsi+0x14]     ; 计算 &nums[5]
  401223:  50                    push   rax                 ; 第 8 参入栈（超出 6 个寄存器，溢出到栈上！）
  401224:  48 8d 46 10           lea    rax, [rsi+0x10]     ; 计算 &nums[4]
  401228:  50                    push   rax                 ; 第 7 参入栈（位于栈顶 [rsp]）
  401229:  4c 8d 4e 0c           lea    r9,  [rsi+0xc]      ; 第 6 参 R9  = &nums[3]
  40122d:  4c 8d 46 08           lea    r8,  [rsi+0x8]      ; 第 5 参 R8  = &nums[2]
  401231:  48 8d 35 ef 0d 00 00  lea    rsi, [rip+0xdef]    ; 第 2 参 RSI = "%d %d %d %d %d %d"（.rodata 0x402027）
  401238:  b8 00 00 00 00        mov    eax, 0x0            ; 变参函数约定：AL=0 表示未使用 XMM 浮点寄存器
  40123d:  e8 8e fe ff ff        call   4010d0 <__isoc99_sscanf@plt> ; 第 1 参 RDI 保持未动（原样透传 input）
  401242:  48 83 c4 10           add    rsp, 0x10           ; 清理压栈的第 7、8 两个 64 位指针（2 * 8 = 0x10 字节）
  401246:  83 f8 05              cmp    eax, 0x5            ; 校验返回值 > 5
  401249:  7e 02                 jle    40124d <read_six_numbers+0x3d>
  40124b:  c9                    leave
  40124c:  c3                    ret
  40124d:  e8 a4 ff ff ff        call   4011f6 <explode_bomb>
```

### 5.2 64 位 `phase_2`：GCC 把“下标循环”自动改写成了“指针步进循环”

```nasm
0000000000401252 <phase_2>:
  401252:  f3 0f 1e fa           endbr64
  401256:  55                    push   rbp
  401257:  48 89 e5              mov    rbp, rsp
  40125a:  48 83 ec 20           sub    rsp, 0x20           ; 为 nums[6] 开辟栈帧（0x20 字节对齐）
  40125e:  48 8d 75 e0           lea    rsi, [rbp-0x20]     ; 第 2 参 RSI = &nums[0]（第 1 参 RDI 保持 input）
  401262:  e8 a9 ff ff ff        call   401210 <read_six_numbers>
  401267:  8b 45 e0              mov    eax, DWORD PTR [rbp-0x20] ; 读取 nums[0] -> EAX
  40126a:  83 f8 01              cmp    eax, 0x1            ; 校验 nums[0] == 1 ?
  40126d:  75 1f                 jne    40128e <phase_2+0x3c>
  40126f:  48 8d 55 e0           lea    rdx, [rbp-0x20]     ; RDX = 滑动指针 ptr，初始指向 &nums[0]
; --- 循环开始（此时 EAX 恰好等于 1，被编译器复用为乘数计数器！）---
  401273:  48 89 d1              mov    rcx, rdx            ; RCX = 当前元素指针 &nums[i-1]
  401276:  83 c0 01              add    eax, 0x1            ; 乘数 EAX 递增：2, 3, 4, 5, 6
  401279:  48 83 c2 04           add    rdx, 0x4            ; 滑动指针 RDX 向后移动 1 个 int（+4 字节）
  40127d:  89 c6                 mov    esi, eax            ; ESI = 当前乘数 (i + 1)
  40127f:  0f af 31              imul   esi, DWORD PTR [rcx]; ESI = (i + 1) * (*rcx)，即 (i + 1) * nums[i-1]
  401282:  39 71 04              cmp    DWORD PTR [rcx+0x4], esi ; 比较 *(rcx + 1) 即 nums[i] 与 ESI
  401285:  75 0c                 jne    401293 <phase_2+0x41>    ; 不相等 -> 爆炸
  401287:  83 f8 06              cmp    eax, 0x6            ; 乘数达到 6 了没？
  40128a:  75 e7                 jne    401273 <phase_2+0x21>    ; [回边！] 没到 6 就继续下一轮
  40128c:  c9                    leave
  40128d:  c3                    ret
  40128e:  e8 63 ff ff ff        call   4011f6 <explode_bomb>
  401293:  e8 5e ff ff ff        call   4011f6 <explode_bomb>
```

把 32 位与 64 位摆在一起，差异一目了然：

| 对比维度 | 2013 经典 32 位 x86（`cdecl`） | 现代 64 位 x86-64（System V AMD64） |
| :--- | :--- | :--- |
| **`sscanf` 8 参数传递** | 全部 8 个参数从右向左压栈，`add esp, 0x20` 清理 | 前 6 参走 `rdi, rsi, rdx, rcx, r8, r9`，仅第 7/8 参压栈，`add rsp, 0x10` 清理；且变参需设 `eax = 0` |
| **字符串寻址** | 直接 `push 0x...` 绝对地址 | `lea rsi, [rip + 0xdef]` 相对寻址 |
| **循环形态优化** | 保留下标变量 `ebx`，使用比例变址 `[ebp+eax*4-0x24]` | 强度削减为指针步进 `add rdx, 0x4`，通过 `[rcx]` 与 `[rcx+0x4]` 访问相邻元素 |
| **寄存器复用技巧** | 显式 `mov ebx, 1` 初始化循环变量 | 发现校验通过时 `eax` 必然等于 `1`，直接把 `eax` 复用为乘数计数器，省去一条 `mov`！ |
| **Ghidra 反编译还原** | 自动识别栈数组，但可能呈现指针偏移运算 | 同理；右键局部缓冲 `Retype Variable (Ctrl+L)` 为 `int[6]` 即可恢复干净的 `nums[i]` 语法 |

---

## 六、闭环验证：使用 `answers.txt` 与 Python 脚本验算

在真正把结果写入 `answers.txt` 并喂给程序之前，老练的逆向工程师通常会随手写一段几行 Python 代码快速验算递推公式，防止手工乘法算错：

```python
# 根据静态反汇编提取出的递推关系进行自动化验算
nums = [1]                      # 基准条件：nums[0] == 1
for i in range(1, 6):           # 迭代索引 i = 1, 2, 3, 4, 5
    next_val = nums[i - 1] * (i + 1)  # 对应 imul edx, [ebp+eax*4-0x24]
    nums.append(next_val)

# 输出可直接粘贴到 answers.txt 的单行格式
print(" ".join(map(str, nums)))
```

随后我们在终端分别用**错误答案**（故意拿倍增序列 `1 2 4 8 16 32` 试探）和**推导出的正确答案**（`1 2 6 24 120 720`）测试本地编译的 `/tmp/phase2_lab`：

```bash
# 1. 错误答案测试（模拟不同版本盲猜答案的结果）
printf "1 2 4 8 16 32\n" > /tmp/ans_wrong.txt
/tmp/phase2_lab /tmp/ans_wrong.txt
echo "退出码: $?"

# 2. 正确答案测试（写入 answers.txt 闭环验证）
printf "1 2 6 24 120 720\n" > /tmp/ans_ok.txt
/tmp/phase2_lab /tmp/ans_ok.txt
echo "退出码: $?"
```

本地实测输出如下：

```text
BOOM!!! The bomb has blown up.
退出码: 1
That's number 2. Keep going!
退出码: 0
```

> [!TIP]
> **从 Bomb Lab 到真实逆向场景的迁移**：你在本课中亲手走完的“**辅助函数契约分析 → 栈数组重构 → 回边与循环三要素提取 → Python 逆向验算**”闭环，同样适用于分析真实世界中的串口校验算法、协议 CRC/Checksum 校验函数，以及恶意软件对内嵌配置字符串的逐字节解码循环（如 `buf[i] ^= buf[i-1] + key`）。区别只在于运算指令从 `imul` 换成了 `xor`/`rol`/`add`。

---

## 课后动手小练习

### 练习 1：手推变体 Phase 2 的 32 位循环汇编

假设你在另一个版本的 Bomb Lab 中，看到 `phase_2` 调用完 `read_six_numbers(input, nums)`（`nums` 位于 `[ebp-0x18]`）后，紧接着执行下面这段 32 位 x86 汇编。请**不借助运行程序**，纯静态推导出使函数安全返回 `ret` 的 6 个整数：

```nasm
  cmp  DWORD PTR [ebp-0x18], 0x1
  jne  explode_bomb
  mov  ebx, 0x1
loop_body:
  mov  eax, DWORD PTR [ebp+ebx*4-0x1c]
  add  eax, eax
  add  eax, 0x1
  cmp  DWORD PTR [ebp+ebx*4-0x18], eax
  jne  explode_bomb
  add  ebx, 0x1
  cmp  ebx, 0x6
  jne  loop_body
  ret
```

<details>
<summary>点击查看参考答案与解析</summary>

**正确答案**：`1 3 7 15 31 63`

**逐步解析**：
1. **基准值**：`cmp DWORD PTR [ebp-0x18], 0x1` 规定 `nums[0] = 1`。
2. **定位相邻元素**：因为 `nums` 基址为 `ebp - 0x18`，所以：
   - `[ebp + ebx*4 - 0x1c]` = `[ebp - 0x18 + (ebx - 1)*4]` = `nums[ebx - 1]`；
   - `[ebp + ebx*4 - 0x18]` = `nums[ebx]`。
3. **还原递推公式**：
   - `mov eax, nums[ebx - 1]`
   - `add eax, eax`（等价于 `eax = eax * 2`）
   - `add eax, 0x1`（等价于 `eax = eax + 1`）
   - 因此递推关系为：$\text{nums}[i] = 2 \times \text{nums}[i - 1] + 1$，循环范围 `ebx = 1..5`。
4. **手工推演表**：
   - `nums[0] = 1`
   - `nums[1] = 2 * 1 + 1 = 3`
   - `nums[2] = 2 * 3 + 1 = 7`
   - `nums[3] = 2 * 7 + 1 = 15`
   - `nums[4] = 2 * 15 + 1 = 31`
   - `nums[5] = 2 * 31 + 1 = 63`

</details>

### 练习 2：64 位 `sscanf` 溢出栈参数定位

回顾第五节中的 64 位 `read_six_numbers` 反汇编片段：

```nasm
  40121f:  lea  rax, [rsi+0x14]
  401223:  push rax
  401224:  lea  rax, [rsi+0x10]
  401228:  push rax
  ...
  40123d:  call __isoc99_sscanf@plt
```

请问：当 CPU 执行到 `call __isoc99_sscanf@plt` **刚进入 `sscanf` 第一条指令时**，栈上 `[rsp+0x0]`、`[rsp+0x8]`、`[rsp+0x10]` 分别存放着什么内容？为什么 `call` 之前要写一条 `mov eax, 0x0`？

<details>
<summary>点击查看参考答案与解析</summary>

1. **进入 `sscanf` 入口瞬间的栈顶布局**：
   - `[rsp + 0x00]`：`call` 指令自动压入的**返回地址**（`0x401242`）；
   - `[rsp + 0x08]`：第 7 个参数 `&nums[4]`（由 `0x401228: push rax` 压入，即 `rsi + 0x10`）；
   - `[rsp + 0x10]`：第 8 个参数 `&nums[5]`（由 `0x401223: push rax` 压入，即 `rsi + 0x14`）。
2. **`mov eax, 0x0` 的含义**：
   - 根据 System V AMD64 ABI 规范，调用**可变参数函数**（如 `printf`、`sscanf`）时，调用方必须在 `AL`（`EAX` 的低 8 位）中填入本次调用通过向量寄存器 `XMM0–XMM7` 传递的浮点数参数个数。此处 8 个参数全是指针/整数，没有浮点参数，因此必须清零 `eax = 0`。

</details>

### 练习 3：动手对比编译器优化级别（`-O0` vs `-O2`）对循环的影响

请将本课的 `phase2_lab.c` 复制到 `/tmp/phase2_lab.c`，分别用 `-O0`、`-O1`、`-O2` 编译并在终端用 `objdump -d -M intel` 观察 `phase_2` 函数的变化：
1. `-O0` 下循环变量 `i` 放在寄存器还是栈内存里？
2. `-O2` 下 GCC 是否把 5 次循环彻底**循环展开（Loop Unrolling）**，甚至不再出现回边？

<details>
<summary>点击查看参考答案与解析</summary>

可在 `/tmp` 运行以下命令对比并清理临时文件：

```bash
gcc -O0 -fno-omit-frame-pointer -no-pie /tmp/phase2_lab.c -o /tmp/p2_o0
gcc -O2 -fno-omit-frame-pointer -no-pie /tmp/phase2_lab.c -o /tmp/p2_o2
objdump -d -M intel /tmp/p2_o0 | awk '/<phase_2>:/,/^$/'
objdump -d -M intel /tmp/p2_o2 | awk '/<phase_2>:/,/^$/'
rm -f /tmp/p2_o0 /tmp/p2_o2
```

**典型观察结论**：
1. **`-O0`（无优化）**：局部变量 `int i` 不会常驻寄存器，而是被存放在栈上（如 `[rbp-0x4]`），每轮循环都反复 `mov` 读出、加 1、`mov` 写回栈，代码冗长但与 C 源码逐行高度对应。
2. **`-O2`（高优化）**：GCC 不仅可能采用指针步进循环，甚至在部分版本中会因为循环次数固定为 5 次（已知常数上限）而做**部分或完全循环展开**，或者把 `nums[i]` 的校验直接化简为相邻元素比对。理解不同优化级别下的代码形变，是后续分析真实发布版（Release Build）二进制的关键。

</details>

<!-- NEXT_STEP_NAV_START -->
---

> ⬅️ 上一课：[Phase 2 逆向导论：栈数组、循环控制流图与递推逻辑识别](./08-2013-day1-p8-intro-to-reing-software-phase-2-introduction.md) ｜ 📖 [本课目录](./README.md) ｜ ➡️ 下一课：[Bomb Lab Phase 3 导学：Switch 分支与跳转表逆向识别](./10-2013-day1-p10-intro-to-reing-software-phase-3-introduction.md)
