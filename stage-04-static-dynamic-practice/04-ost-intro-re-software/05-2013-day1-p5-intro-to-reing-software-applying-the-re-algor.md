# 将基本逆向算法应用于 Bomb Lab 实战（2013 Day1 P5: Applying the RE Algorithm to the Bomb Lab）

> 📍 **当前位置**：[首页](../../README.md) › [🧭 通关向导](../../LEARNING-PATH.md) › [阶段 4](../README.md) › [4.4 经典软件逆向方法论（OST 2013）](./README.md) › 第 5 / 24 课

> | 项目 | 内容 |
> | :--- | :--- |
> | **所属阶段** | [阶段 4：系统化静态/动态分析 + Windows PE/x64dbg 过渡 + 刷题通关](../README.md) |
> | **所属课程** | [4.4 OST — Intro Reverse Engineering Software](./README.md)（第 5 / 24 课） |
> | **原视频 / 课程直达链接** | [2013 Day1 P5: Applying the RE Algorithm to the Bomb Lab（YouTube 原视频）](https://www.youtube.com/watch?v=kgQrVBcRhts&list=PLUFkSN0XLZ-nXcDG89jS9iqKBnNHmz7Qw&index=5) |
> | **时长 / 章节范围** | 7:14（Day 1 第 5 部分：把第 4 课“基本逆向算法”首次落地到经典 Binary Bomb Lab 实战靶场） |
> | **前置知识** | 第 1–4 课（逆向工程概念、Intel x86 汇编复习、IDA Pro 等基础工具操作、基本逆向算法框架）、C 语言函数调用与栈帧基础 |
> | **资料溯源与严谨度标注** | 基于本集原视频元数据与对应核心逆向技术原理编写，原样本逐帧细节与偏移请对照原视频；文中本地等价教学靶场 C 源码、32 位 x86（`gcc -m32`）与 64 位 x86-64（GCC 13.3 / GNU Binutils 2.42 / GDB）双架构反汇编与调试输出均经本地实测验证，可直接复现 |

> [!NOTE]
> **时代与架构对照提示**：原课录制于 2013 年，基于 **32 位 x86**（`EAX/ESP/EBP`、`cdecl`/`stdcall` 栈传参）与经典工具（IDA Pro / OllyDbg / WinDbg）演示。本教材在忠实还原 Frank Poz 逆向方法论的同时，补充现代 **64 位 x86-64（System V AMD64 寄存器传参）与 Ghidra / GDB** 对照视角，帮助你同时读懂经典教材与当代二进制样本。

---

## 本节学习目标

学完本课后，你将能够：

1. **打通方法论与实战的“最后一公里”**：把上一课抽象的“基本逆向算法（Basic RE Algorithm）”逐一映射到真实多阶段二进制靶场 **Bomb Lab** 的拆解动作中，告别“打开反汇编就逐行硬啃”的低效习惯。
2. **掌握“失败汇聚点倒推法（Failure-Sink Backtracking）”**：学会不从入口函数逐行死读，而是先定位炸弹爆炸函数 `explode_bomb` 与关键提示字符串，再利用交叉引用（XREF）一步直达核心校验逻辑。
3. **同时看懂 32 位 x86 与 64 位 x86-64 的字符串校验模式**：熟练辨认 `phase_1` 中经典的函数调用传参（32 位 `push` 栈传参 vs. 64 位 `RDI/RSI` 寄存器传参）以及 `test eax, eax` 搭配条件跳转的判定门控。
4. **建立“静态建模 + 动态安全防爆验证”的闭环工作流**：在调试器中先为 `explode_bomb` 设好安全断点，再动态验证静态推导出的通关口令，养成规范的重命名与注释习惯。

---

## 核心英文术语对照表

| 英文术语 | 中文含义 | 本课核心理解 |
| :--- | :--- | :--- |
| **Basic RE Algorithm** | 基本逆向算法 | 第 4 课总结的可重复逆向分析步骤：全局初筛 → 锚点定位 → 控制流分块 → 推导约束 → 动态验证 |
| **Binary Bomb Lab** | 二进制炸弹实验 | 源自卡内基梅隆大学（CMU CS:APP）的经典逆向靶场，由多个连续关卡（Phase）组成，输错即触发“爆炸”函数 |
| **Phase** | 关卡 / 阶段函数 | Bomb Lab 中的独立挑战单元（如 `phase_1` 到 `phase_6`），每关对应一类典型的 C 语言编译模式 |
| **Failure Sink (`explode_bomb`)** | 失败汇聚点 | 程序校验失败后统一跳转调用的终止/报错函数；它是逆向定位所有校验分支的天然“磁铁” |
| **Cross-Reference (XREF)** | 交叉引用 | 反汇编器统计的“哪些指令引用了某个字符串或调用了某个函数”的索引列表（IDA 快捷键 `X`，Ghidra `Ctrl+Shift+F`） |
| **Control Flow Graph (CFG)** | 控制流图 | 把函数按跳转指令切分为基本块（Basic Block）并连线展示的流程图，能一眼区分“通过分支”与“爆炸分支” |
| **Happy Path** | 正常通关路径 | 在控制流图中绕开 `explode_bomb`、成功执行到函数 `ret` 返回的合法执行路径 |
| **Calling Convention** | 调用约定 | 规定函数参数通过栈还是寄存器传递、由谁清理栈空间以及返回值存放在哪个寄存器的底层协议（如 32 位 `cdecl` 与 64 位 System V AMD64） |
| **String Literal** | 字符串字面量 | 硬编码在程序只读数据节（ELF `.rodata` / PE `.rdata`）中的常量文本，常作为逆向侦察的第一批线索 |
| **Annotate & Rename** | 注释与重命名 | 在分析过程中不断把晦涩地址或默认名（如 `sub_401260`、`var_8`）改成语义清晰的名称并写下注释，降低认知负荷 |
| **Safety Breakpoint** | 安全防爆断点 | 动态调试前预先下在 `explode_bomb` 入口的断点，用于截停误触发的爆炸调用并回溯调用栈 |

---

## 一、从抽象方法论到真实靶场：为什么选择 Bomb Lab？

上一课（Day 1 P4）我们确立了一套**基本逆向算法（Basic RE Algorithm）**——它的核心精神非常务实：**人类大脑无法像 CPU 一样逐条模拟成千上万行汇编指令，因此必须通过“锚点收敛 → 分块抽象 → 假设验证”的工程流程，把陌生二进制压缩成几个关键决策点。**

但方法论停留在 PPT 上永远只是纸上谈兵。本课（Day 1 P5）虽然只有短短 7 分多钟，却是整门 OST 课程最关键的转折点：讲师 Frank Poz 正式引入贯穿全课的旗舰实验——**Binary Bomb Lab**，并演示如何将基本逆向算法原封不动地套用到第一个关卡的分析中。

为什么全球高校（从 CMU CS:APP 到 OpenSecurityTraining）都把 Bomb Lab 作为逆向工程的第一座练兵场？

1. **正负反馈极其明确**：每一关只有两条出路——输入满足隐藏逻辑则顺利通过（`phase_defused`），不满足则调用 `explode_bomb()` 打印 `BOOM!!!` 并退出。这种清晰的“二元判定（Oracle）”非常接近真实世界中的软件授权校验、固件签名验证或恶意软件沙箱检测。
2. **剥离干扰，聚焦编译器本质**：Bomb Lab 没有故意套上多层商业加壳或反调试陷阱，你能把 100% 的精力花在“看懂编译器把 C 语言翻译成了什么汇编”这一核心基本功上。
3. **难度阶梯科学递进**：从第 1 关最纯粹的字符串比对，一路过渡到循环数组、跳转表、递归函数、查表掩码与结构体链表，完美覆盖了 C 语言程序的大部分骨架。

下面这张流程图把上一课的**基本逆向算法**精确映射到了 Bomb Lab 的标准实战操作路径中：

```mermaid
flowchart TD
    A["步骤 1: 宏观侦察 Triage"] --> B["扫描字符串与导出导入符号"]
    B --> C["步骤 2: 定位核心锚点"]
    C --> D["找到 main 骨架与 explode_bomb 失败汇聚点"]
    D --> E["步骤 3: 利用 XREF 倒推目标关卡"]
    E --> F["跳转至 phase_N 的 CFG 控制流图"]
    F --> G["步骤 4: 分块阅读与参数识别"]
    G --> H["区分 Happy Path 与爆炸分支并确认调用约定"]
    H --> I["步骤 5: 重命名与静态约束推导"]
    I --> J["在反汇编中标注变量含义并推算合法输入"]
    J --> K["步骤 6: 动态调试安全验证"]
    K --> L["对 explode_bomb 设安全断点后运行验证"]
    L --> M{"是否绕过爆炸并触发 phase_defused?"}
    M -- "是" --> N["记录通关答案并进入下一关"]
    M -- "否" --> O["查看断点处寄存器与栈状态修正假设"]
    O --> G
```

> [!TIP]
> **逆向视角衔接**：请牢记图中“步骤 2 → 步骤 3”的**逆向思维反转**。初学编程时我们习惯从 `main()` 第一行顺着往下读；但做逆向工程时，我们经常是**从结果往回找**——在 Bomb Lab 中是先找 `explode_bomb` 的调用者；在真实软件或 CTF 题中是先找 `"Invalid license"` / `"Wrong password"` 的交叉引用；在恶意软件分析中则是先找加密 API 或网络外联 API 的交叉引用。

---

## 二、构建本地可复现教学等价靶场：微型 Bomb（Phase 1 实战载体）

由于 OST 2013 原课程使用的是基于当年 Windows 32 位环境打包的经典实验文件，为了让你在当前 Linux x86-64 环境中**无需配置旧版虚拟机也能完整动手复现每一个命令与调试细节**，下面我们用标准 C 语言构造一个高度等价的教学版微型 Bomb（`mini_bomb_p1.c`），完整还原 `main` 输入分发、`read_line`、`strings_not_equal`、`phase_1`、`explode_bomb` 与 `phase_defused` 的真实结构。

### 2.1 等价教学源码 `mini_bomb_p1.c`

将以下代码保存为 `mini_bomb_p1.c`（建议在独立练习目录中操作）：

```c
#include <stdio.h>
#include <stdlib.h>
#include <string.h>

/* 全局输入流指针：支持交互式 stdin，也支持命令行传入答案文件 */
static FILE *infile = NULL;

/* 失败汇聚点（Failure Sink）：任何校验不通过都会跳转至此 */
__attribute__((noinline))
void explode_bomb(void) {
    puts("\nBOOM!!!");
    puts("The bomb has blown up.");
    exit(8);
}

/* 等价实现 Bomb Lab 经典的字符串不等比对辅助函数：相等返回 0，不等返回 1 */
__attribute__((noinline))
int strings_not_equal(const char *a, const char *b) {
    size_t len_a = strlen(a);
    size_t len_b = strlen(b);
    if (len_a != len_b) {
        return 1;
    }
    for (size_t i = 0; i < len_a; i++) {
        if (a[i] != b[i]) {
            return 1;
        }
    }
    return 0;
}

/* 第 1 关：将用户输入与只读数据节中的目标字符串进行比对 */
__attribute__((noinline))
void phase_1(const char *input) {
    const char *secret = "Reverse engineering is systematic science.";
    if (strings_not_equal(input, secret) != 0) {
        explode_bomb();
    }
}

/* 读取一行输入并去除末尾的换行符（\n 或 \r） */
__attribute__((noinline))
char *read_line(char *buf, size_t size) {
    if (!fgets(buf, (int)size, infile)) {
        if (infile != stdin) {
            puts("EOF reached in input file, switching to stdin...");
            infile = stdin;
            if (!fgets(buf, (int)size, infile)) {
                explode_bomb();
            }
        } else {
            explode_bomb();
        }
    }
    size_t len = strlen(buf);
    while (len > 0 && (buf[len - 1] == '\n' || buf[len - 1] == '\r')) {
        buf[--len] = '\0';
    }
    return buf;
}

/* 通关提示函数 */
__attribute__((noinline))
void phase_defused(int phase_num) {
    printf("Phase %d defused. How about the next one?\n", phase_num);
}

int main(int argc, char *argv[]) {
    char line[128];

    /* 经典 Bomb Lab 双模式输入逻辑：无参数读 stdin，1 个参数读文件 */
    if (argc == 1) {
        infile = stdin;
    } else if (argc == 2) {
        infile = fopen(argv[1], "r");
        if (!infile) {
            printf("%s: Error: Couldn't open %s\n", argv[0], argv[1]);
            return 8;
        }
    } else {
        printf("Usage: %s [<input_file>]\n", argv[0]);
        return 8;
    }

    puts("Welcome to my local teaching bomb. You have 1 demo phase to defuse.");
    printf("Phase 1 input> ");
    fflush(stdout);

    read_line(line, sizeof(line));
    phase_1(line);
    phase_defused(1);

    if (infile != stdin) {
        fclose(infile);
    }
    return 0;
}
```

### 2.2 编译教学样本（保留固定地址与帧指针，便于静态对照）

```bash
# 编译 64 位 x86-64 可执行文件（关闭 PIE 方便地址阅读，保留帧指针便于观察栈帧）
gcc -no-pie -O1 -fno-omit-frame-pointer -Wall -Wextra mini_bomb_p1.c -o mini_bomb_p1

# 确认二进制基本信息（第一梯队侦察）
file mini_bomb_p1
```

实测输出：

```text
mini_bomb_p1: ELF 64-bit LSB executable, x86-64, version 1 (SYSV), dynamically linked, interpreter /lib64/ld-linux-x86-64.so.2, BuildID[sha1]=25521320ce3f278de9ebe311413b72153bd6f383, for GNU/Linux 3.2.0, not stripped
```

---

## 三、逐步套用“基本逆向算法”拆解 Phase 1（32/64 位双视角实战）

现在假设你**完全没看过上面的 C 源码**，手里只有编译好的未知二进制文件 `mini_bomb_p1`。下面我们严格按照基本逆向算法的 5 个核心环节一步步将其拆解透彻。

### 步骤 1：宏观侦察与字符串锚点（Triage & Strings）

绝不要在没摸清底细前直接运行陌生样本，也不要一上来就盯着成百上千行汇编发呆。首先执行 `strings -t x` 提取可读文本及其文件偏移：

```bash
strings -t x mini_bomb_p1 | grep -E "BOOM|Welcome|Phase|Reverse|Usage"
```

实测输出：

```text
   2005 BOOM!!!
   2043 Usage: %s [<input_file>]
   205d Phase 1 input> 
   2070 Reverse engineering is systematic science.
   20d8 Phase %d defused. How about the next one?
   2108 Welcome to my local teaching bomb. You have 1 demo phase to defuse.
```

短短一秒钟，我们已经拿到了极其丰富的情报：
- 程序支持可选命令行参数 `[<input_file>]`（为第 6、7 课的答案文件自动化埋下伏笔）；
- 存在明显的失败标志 `BOOM!!!` 与成功标志 `Phase %d defused.`；
- 偏移 `0x2070` 处有一条格格不入的英文句子 `"Reverse engineering is systematic science."`——它高度可疑，但**作为严谨的逆向工程师，绝不能仅凭猜测就断定它是密码，必须通过交叉引用（XREF）和反汇编代码证实它的确参与了校验！**

### 步骤 2：失败汇聚点倒推法（定位 `explode_bomb` 交叉引用）

在 IDA Pro 中，你可以在左侧 Functions 窗口双击 `explode_bomb`，然后把光标放在函数名上按快捷键 **`X`**（在 Ghidra 中则是右键 `References -> Show References to explode_bomb` 或按 `Ctrl+Shift+F`）。在命令行中，我们可以用 `objdump` 模拟同样的交叉引用检索：

```bash
# 搜索整个代码段中所有调用 explode_bomb 的指令位置
objdump -d -M intel mini_bomb_p1 | grep -n -B 2 -A 1 "explode_bomb"
```

实测输出（节选关键调用点）：

```text
187:0000000000401236 <explode_bomb>:
188-  401236:	f3 0f 1e fa          	endbr64
--
245-  4012e9:	5d                   	pop    rbp
246-  4012ea:	c3                   	ret
247:  4012eb:	e8 46 ff ff ff       	call   401236 <explode_bomb>
--
277-  401359:	48 85 c0             	test   rax,rax
278-  40135c:	75 b4                	jne    401312 <read_line+0x22>
279:  40135e:	e8 d3 fe ff ff       	call   401236 <explode_bomb>
280:  401363:	e8 ce fe ff ff       	call   401236 <explode_bomb>
```

一眼就能锁定两类引用：位于 `read_line` 的两处属于输入读取异常（EOF 兜底），而 `0x4012eb` 正是关卡校验函数 `phase_1` 内部的爆炸触发点！

### 步骤 3：阅读 `phase_1` 控制流并对比 32 位 x86 vs. 64 位 x86-64 调用约定

接下来，我们直接把焦点收敛到 `phase_1` 这一个函数。为了让你无缝对接 OST 2013 原课视频（32 位 x86）与现代 Linux（64 位 x86-64），下面并排展示**完全相同 C 逻辑**经 GCC 编译生成的两种真实反汇编结果：

#### 视角 A：OST 2013 原课经典的 32 位 x86（`cdecl` 栈传参）

通过 `gcc -m32 -fno-pie -fno-pic -O1 -fno-omit-frame-pointer -c` 对等价独立模块编译后，使用 `objdump -d -r -M intel` 查看真实机器码与重定位项：

```nasm
00000000 <phase_1>:
   0:   55                      push   ebp                     ; 保存调用者帧指针 EBP
   1:   89 e5                   mov    ebp,esp                 ; 建立当前函数栈帧基准
   3:   83 ec 10                sub    esp,0x10                ; 预留栈空间并保持 16 字节对齐
   6:   68 00 00 00 00          push   0x0                     ; [参数2] 压入 .rodata 中 secret 字符串地址（链接时回填）
                                                               ;   R_386_32 .rodata.str1.4
   b:   ff 75 08                push   DWORD PTR [ebp+0x8]     ; [参数1] 从栈上取出 phase_1 的第 1 参数 input 并压栈
   e:   e8 fc ff ff ff          call   strings_not_equal       ; 调用字符串比对函数，返回值存放在 EAX
  13:   83 c4 10                add    esp,0x10                ; cdecl 约定：由调用者（caller）平衡栈指针
  16:   85 c0                   test   eax,eax                 ; 按位与自测，检查 EAX 是否为 0（设置 ZF 标志位）
  18:   75 02                   jne    1c <phase_1+0x1c>       ; 若 EAX != 0（两字符串不相等），跳向爆炸分支！
  1a:   c9                      leave                          ; Happy Path：恢复 ESP 与 EBP
  1b:   c3                      ret                            ; 正常返回 main，Phase 1 拆除成功
  1c:   e8 fc ff ff ff          call   explode_bomb            ; Boom Path：触发炸弹爆炸
  21:   eb f7                   jmp    1a <phase_1+0x1a>
```

#### 视角 B：现代 64 位 x86-64（System V AMD64 寄存器传参）

使用 `objdump -d -M intel mini_bomb_p1` 观察同一逻辑在 64 位 ELF 中的汇编：

```nasm
00000000004012d1 <phase_1>:
  4012d1:  f3 0f 1e fa             endbr64                         ; Intel CET 控制流保护着陆指令
  4012d5:  55                      push   rbp                      ; 保存旧 RBP
  4012d6:  48 89 e5                mov    rbp,rsp                  ; 建立当前栈帧
  4012d9:  48 8d 35 90 0d 00 00    lea    rsi,[rip+0xd90]          ; [参数2] RIP 相对寻址加载 0x402070 给 RSI
  4012e0:  e8 7b ff ff ff          call   401260 <strings_not_equal> ; [参数1] RDI 沿用自 main 传入的 input 指针
  4012e5:  85 c0                   test   eax,eax                  ; 检查 32 位整型返回值 EAX 是否为 0
  4012e7:  75 02                   jne    4012eb <phase_1+0x1a>    ; 若 EAX != 0，跳转到 0x4012eb 爆炸
  4012e9:  5d                      pop    rbp                      ; Happy Path：恢复 RBP
  4012ea:  c3                      ret                             ; 正常返回 main
  4012eb:  e8 46 ff ff ff          call   401236 <explode_bomb>    ; Boom Path：引爆炸弹
```

把两个架构的参数传递与栈帧布局画成直观的 ASCII 对照图，立刻就能看清“变与不变”：

```text
+------------------------------------------+    +-------------------------------------------+
|      32 位 x86 (OST 原课 cdecl 模式)      |    |     64 位 x86-64 (现代 Linux System V)     |
+------------------------------------------+    +-------------------------------------------+
| 高地址                                    |    | 寄存器直接传参（前 6 个整型/指针参数）：     |
|  [ebp + 0x08] : arg1 = input 指针         |    |   RDI = arg1 = input 指针（继承自 main）   |
|  [ebp + 0x04] : 返回地址 (main 内)        |    |   RSI = arg2 = 0x402070 (secret 字符串)    |
|  [ebp + 0x00] : 保存的旧 EBP              |    |   RDX / RCX / R8 / R9 = arg3..arg6        |
|  ...                                     |    |                                           |
|  [esp + 0x04] : push secret  (arg2)      |    | 栈仅用于保存 RBP、返回地址及溢出局部变量：   |
|  [esp + 0x00] : push input   (arg1)      |    |   [rbp + 0x08] : 返回地址 (8 字节)          |
| 低地址 (传参顺序: 从右到左压栈)            |    |   [rbp + 0x00] : 保存的旧 RBP (8 字节)      |
+------------------------------------------+    +-------------------------------------------+
| 共同核心模式（跨架构完全一致）：                                                             |
|   1. 调用 strings_not_equal(input, secret)                                                |
|   2. 返回值统一落在 EAX 中（0 表示相等，非 0 表示不相等）                                     |
|   3. test eax, eax + jne explode_bomb 构成“通关 vs 爆炸”的二岔路口                          |
+-------------------------------------------------------------------------------------------+
```

再顺手核对一下 `0x402070` 处的数据节内容（`objdump -s -j .rodata mini_bomb_p1`）：

```text
 402070 52657665 72736520 656e6769 6e656572  Reverse engineer
 402080 696e6720 69732073 79737465 6d617469  ing is systemati
 402090 63207363 69656e63 652e0000 00000000  c science.......
```

至此，在**一行目标程序都还没执行**的情况下，我们通过静态证据链 100% 证实：`phase_1` 要求用户输入严格等于 `"Reverse engineering is systematic science."`！

> [!TIP]
> **逆向视角衔接**：你在 `phase_1` 中学到的“识别比对辅助函数 → 读清返回值语义（`0` 代表相等还是不相等）→ 盯紧 `test eax, eax` + 条件跳转”是一招通吃全领域的肌肉记忆。日后分析 Windows 软件注册校验（如 `lstrcmpW`）、恶意软件主机名检测或固件后门验证时，控制流形态几乎一模一样。

### 步骤 4：重命名、注释与工具快捷键对照（IDA Pro ↔ Ghidra）

Frank Poz 在课程中反复强调一个新手最容易忽视的习惯：**每看懂一块逻辑，立刻在反汇编工具里重命名符号并留下简短注释**。哪怕遇到符号表被完全剥离（Stripped）的样本，持续的“重命名 + 注释”也能像滚雪球一样把整份二进制还原成可读文档：

| 逆向分析动作 | IDA Pro（OST 2013 原课） | Ghidra（现代开源替代） | 标注示范 |
| :--- | :--- | :--- | :--- |
| 切换图形视图 / 文本视图 | `Space` | Window → Function Graph | 在 CFG 中一眼识别绿色/红色条件跳转边 |
| 查看交叉引用（XREF） | `X` | `Ctrl + Shift + F` | 从 `explode_bomb` 反查全部调用者 |
| 重命名函数 / 变量 / 全局地址 | `N` | `L` | `sub_401260` → `strings_not_equal`；`arg_0` → `user_input` |
| 添加行尾注释 | `;`（可重复注释）或 `:` | `;`（EOL Comment） | 在 `test eax, eax` 旁注明 `0 == strings match` |
| 跳转到指定地址 | `G` | `G` | 跳到 `0x402070` 确认 `.rodata` 目标字符串 |
| 查看类 C 反编译伪代码 | `F5`（需 Hex-Rays 插件） | 右侧 Decompile 窗口（内置） | 辅助快速验证控制流结构，再回汇编核对细节 |

### 步骤 5：动态调试验证与“安全防爆网”

基本逆向算法的最后一步是**假设验证（Verification）**。在真实 Bomb Lab 场景（尤其是大学计分版或带副作用的程序）里，直接裸奔运行一旦输错就会引爆炸弹。标准专业做法是：**先挂上调试器，并在 `explode_bomb` 入口设下安全断点，再放行测试！**

```bash
# 先故意输入错误口令，演示“安全防爆断点”如何救场并实时印证寄存器参数
echo "wrong guess" | gdb -q -batch \
  -ex "set disassembly-flavor intel" \
  -ex "b phase_1" \
  -ex "b explode_bomb" \
  -ex "run" \
  -ex "x/s \$rdi" \
  -ex "ni" \
  -ex "x/s \$rsi" \
  -ex "continue" \
  ./mini_bomb_p1
```

实测调试输出（附解析）：

```text
Breakpoint 1 at 0x4012d9          # 断点 1 落在 phase_1 函数体首条有效指令（lea rsi, [rip+0xd90]）
Breakpoint 2 at 0x40123e          # 断点 2 落在 explode_bomb 入口——我们的“防爆安全网”
Welcome to my local teaching bomb. You have 1 demo phase to defuse.
Phase 1 input> 
Breakpoint 1, 0x00000000004012d9 in phase_1 ()
0x7fffffffd180:	"wrong guess"     # 查看 RDI：确认第 1 参数确为我们的输入字符串
0x00000000004012e0 in phase_1 ()  # 执行 ni 单步走过 lea 指令后，停在 call strings_not_equal 之前
0x402070:	"Reverse engineering is systematic science."   # 查看 RSI：直接读出第 2 参数目标明文！

Breakpoint 2, 0x000000000040123e in explode_bomb ()        # 安全截停！未真正打印 BOOM 也没扣分
```

最后，把静态与动态双重印证得到的口令喂给程序，检验通关结果：

```bash
echo "Reverse engineering is systematic science." | ./mini_bomb_p1
echo "Exit Code: $?"
```

实测输出：

```text
Welcome to my local teaching bomb. You have 1 demo phase to defuse.
Phase 1 input> Phase 1 defused. How about the next one?
Exit Code: 0
```

---

## 四、算法复盘：为什么“倒推法 + 局部建模”能击败汇编恐惧症？

回过头来看我们刚刚完成的整套动作：面对一个编译后包含几十个运行时函数（`_start`、`__libc_start_main`、`frame_dummy`、`read_line` 等）的二进制文件，我们**根本没有去阅读超过 90% 的无关汇编代码**，而是用不到 15 条指令的局部阅读就精准攻破了 `phase_1`。

| 分析习惯对比 | 新手直觉式硬啃（Anti-Pattern） | OST 基本逆向算法（Systematic Approach） |
| :--- | :--- | :--- |
| **切入起点** | 从入口点 `_start` 顺着第一行汇编往下逐条翻译 | 用 `strings` 和关键函数（`explode_bomb`）的 XREF 直接空降决策点 |
| **阅读粒度** | 试图记住每一条 `push`/`sub esp` 的精确数值 | 先看 `call`、`cmp`/`test` 与条件跳转构建的高层 CFG 骨架，再按需细读 |
| **信息管理** | 全凭脑子硬记 `var_14` 和 `0x402070` 代表什么 | 随时重命名符号、添加注释并记录外部分析笔记 |
| **动态调试** | 不看静态直接疯狂单步 `si`，深陷 libc 底层迷宫 | 先在静态形成清晰假设，再精准下断点（`phase_1`、`explode_bomb`）一次证伪或证实 |

> [!WARNING]
> **常见坑点与避坑指南**：
> 1. **切忌把 `strings` 里的第一眼句子盲目当答案**：真实二进制或复杂 CTF 题中，`.rodata` 常塞满诱饵字符串（Decoy Strings）或拼凑片段。只有顺着代码里的 `lea`/`push` 地址引用核对过，才能确认该字符串确实传给了校验函数。
> 2. **警惕布尔返回值的“正反语义反转”**：C 标准库 `strcmp` 与 Bomb Lab 的 `strings_not_equal` 都是**“相等返回 0，不等返回非 0”**，所以 `test eax, eax` 后面的 **`jne`（不等于 0 时跳转）才是失败路径**。新手极易把 `0` 误解成“false/失败”，导致把分支理解完全颠倒！
> 3. **动态分析必须先下 `explode_bomb` 断点**：在交互式调试 Bomb Lab 时，如果忘记给爆炸函数设断点就直接 `continue`，程序会瞬间执行 `exit` 退出，你连触发爆炸前的寄存器和栈现场都来不及看。

---

## 课后动手小练习

### 练习 1：把“单步思维”升级为“XREF 倒推实战”

使用本课提供的 `mini_bomb_p1.c`，将编译命令加上 `-s`（或编译后执行 `strip mini_bomb_p1`）生成一个**完全去除符号表（Stripped）**的二进制文件 `mini_bomb_p1_stripped`。在不查看源码且函数名全部消失的情况下，请你写出仅靠命令行工具（`strings` + `objdump` + `grep`）重新定位 `explode_bomb` 与 `phase_1` 的完整步骤。

<details><summary>点击查看参考答案与解析</summary>

1. **编译并剥离符号表**：
   ```bash
   gcc -no-pie -O1 -fno-omit-frame-pointer mini_bomb_p1.c -o mini_bomb_p1_stripped
   strip mini_bomb_p1_stripped
   ```
2. **用 `strings -t x` 寻找失败字符串偏移**：
   ```bash
   strings -t x mini_bomb_p1_stripped | grep "BOOM"
   ```
   假设得到文件偏移为 `0x2005`（在非 PIE ELF 中对应虚拟地址 `0x402005`，注意开头换行符 `\n` 位于 `0x402004`，因此代码实际引用地址为 `0x402004`）。
3. **在反汇编中搜索引用该地址的指令，定位 `explode_bomb`**：
   ```bash
   objdump -d -M intel mini_bomb_p1_stripped | grep -B 3 -A 5 "402004"
   ```
   找到加载 `0x402004` 并调用 `puts@plt` 与 `exit@plt` 的函数起始地址（本例中为 `0x401236`），即无符号版的 `explode_bomb`。
4. **反查所有调用 `0x401236` 的指令（手动构造 XREF），锁定 `phase_1`**：
   ```bash
   objdump -d -M intel mini_bomb_p1_stripped | grep -B 6 -A 2 "call   401236"
   ```
   观察到其中一处调用前紧跟着 `test eax, eax` 与 `jne`，再往上就是 `lea rsi, [rip+...]`（指向 `0x402070`）和 `call` 字符串比对函数——即使没有任何符号名，依然能用同一套基本逆向算法 100% 精准定位！

</details>

### 练习 2：读懂 32 位 x86 与 64 位 x86-64 的参数对应关系

假设你在分析一份 2013 年遗留的 32 位 x86 `cdecl` 二进制文件时，在 `phase_1` 看到如下汇编片段：

```nasm
push   ebp
mov    ebp, esp
sub    esp, 0x18
mov    DWORD PTR [esp+0x4], 0x804a120
mov    eax, DWORD PTR [ebp+0x8]
mov    DWORD PTR [esp], eax
call   0x8048b40
test   eax, eax
je     0x8048a25
call   0x8048f10
```

请回答：
1. 为什么这里不是用 `push` 传参，而是直接向 `[esp]` 和 `[esp+0x4]` 写入？它们分别对应第几个参数？
2. `0x8048f10` 和 `0x8048b40` 大概率分别是什么角色的函数？
3. 如果这段逻辑被重新编译为现代 Linux 64 位 x86-64，这两个参数会放进哪两个寄存器？

<details><summary>点击查看参考答案与解析</summary>

1. **为什么直接写 `[esp]` 和 `[esp+0x4]`**：这是 GCC 在 32 位 x86 上非常经典的栈帧优化策略——函数开场一次性用 `sub esp, 0x18` 预留足够栈空间，随后直接通过 `mov [esp], ...`（栈顶，对应**第 1 参数**，即 `[ebp+0x8]` 传入的用户输入 `input`）和 `mov [esp+0x4], ...`（紧邻栈顶上方 4 字节，对应**第 2 参数**，即位于 `0x804a120` 的目标常量字符串）摆放参数，本质上与先 `push arg2` 再 `push arg1` 的内存布局完全等价！
2. **函数角色推理**：
   - `0x8048b40` 接收两个字符串指针并在 `EAX` 返回判定结果，随后通过 `test eax, eax; je 0x8048a25` 决定是否跳过后方调用——因此它大概率是类似 `strings_not_equal` 或 `strcmp` 的**字符串比对函数**。
   - `0x8048f10` 仅在 `EAX != 0`（比对失败）时被执行，因此它就是失败汇聚点 **`explode_bomb`**。
3. **64 位 x86-64（System V AMD64）对照**：第 1 参数（`input`）存放在 **`RDI`**，第 2 参数（目标常量字符串地址）存放在 **`RSI`**；返回值依然落在 **`EAX`**。

</details>

### 练习 3：修改并验证你自己的微型关卡

复制 `mini_bomb_p1.c` 为 `my_bomb_p1.c`，将 `phase_1` 改为校验你自定义的口令，并且故意在代码中加入一条**从未被 `phase_1` 引用**的诱饵字符串 `"Password is 123456"`（例如放在另一个未调用函数或静态数组里，确保编译期不被优化掉，可用 `volatile` 或打印到帮助信息）。然后重新编译并用 GDB 设置 `b phase_1` 与 `b explode_bomb`，动手演示如何排除诱饵字符串并抓取真正的目标字符串。

<details><summary>点击查看参考答案与解析</summary>

1. **构造诱饵思路**：在 `main` 或独立打印逻辑中保留一段类似 `puts("Hint: definitely not Password123!");` 的文本，同时在 `phase_1` 中把真正的 `secret` 改为 `"SystemV_vs_cdecl_2026"`。
2. **验证为什么单靠 `strings` 会踩坑**：运行 `strings` 会同时看到两条文本，仅凭肉眼无法 100% 区分真假。
3. **通过 XREF + GDB 精准锁定真答案**：
   - 静态查看 `objdump -d -M intel` 中 `phase_1` 的 `lea rsi, [rip+...]` 目标地址，直接锁定真正传给 `strings_not_equal` 的地址；
   - 动态在 GDB 中执行 `b phase_1` → `b explode_bomb` → `run` → `ni` → `x/s $rsi`，即可在调用比对函数前的瞬间直接读取到确凿无误的 `"SystemV_vs_cdecl_2026"`，完美避开任何诱饵干扰。

</details>

<!-- NEXT_STEP_NAV_START -->
---

> ⬅️ 上一课：[从盲人摸象到按图索骥：基础逆向工程算法](./04-2013-day1-p4-intro-to-reing-software-a-basic-re-algorithm.md) ｜ 📖 [本课目录](./README.md) ｜ ➡️ 下一课：[Bomb Lab 实验大纲、程序架构与多阶段解题路线图](./06-2013-day1-p6-intro-to-reing-software-lab-outline.md)
