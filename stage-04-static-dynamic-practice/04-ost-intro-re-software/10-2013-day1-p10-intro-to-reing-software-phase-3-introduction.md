# Bomb Lab Phase 3 导学：Switch 分支与跳转表逆向识别（2013 Day1 P10: Intro to REing Software - Phase 3 Introduction）

> 📍 **当前位置**：[首页](../../README.md) › [🧭 通关向导](../../LEARNING-PATH.md) › [阶段 4](../README.md) › [4.4 经典软件逆向方法论（OST 2013）](./README.md) › 第 10 / 24 课

> | 项目 | 内容 |
> | :--- | :--- |
> | **所属阶段** | [阶段 4：系统化静态/动态分析 + Windows PE/x64dbg 过渡 + 刷题通关](../README.md) |
> | **所属课程** | [4.4 OST — Intro Reverse Engineering Software](./README.md)（第 10 / 24 课） |
> | **原视频 / 课程直达链接** | [2013 Day1 P10: Intro to REing Software - Phase 3 Introduction（YouTube 原视频）](https://www.youtube.com/watch?v=P17fR0oVvRI&list=PLUFkSN0XLZ-nXcDG89jS9iqKBnNHmz7Qw&index=10) ｜ [OpenSecurityTraining 课程主页](http://www.OpenSecurityTraining.info/IntroductionToReverseEngineering.html) |
> | **时长 / 章节范围** | 6:54（Day 1 第 10 讲：Bomb Lab Phase 3 课前导学——`switch/case` 底层编译形态、跳转表寻址、无符号边界检查与自主拆弹准备） |
> | **前置知识** | 第 4–9 课（Basic RE Algorithm、Phase 2 循环与 `sscanf` 解析）、x86 有符号与无符号条件跳转（`jg`/`ja`）、`.rodata` 只读数据节基础 |
> | **资料溯源与严谨度标注** | 基于本集原视频元数据与对应核心逆向技术原理编写，原样本逐帧细节与偏移请对照原视频；文中全部等价教学 `switch`/跳转表 C 源码、32 位 x86 与 64 位 PIE 反汇编、`.rodata` 十六进制转储及运行结果均在本地 Linux（GCC 13.3 / GNU Binutils 2.42）实测验证，可直接复现 |

---

> [!NOTE]
> **架构与工具时代对照说明**：原课（OpenSecurityTraining 2013，讲师 Frank Poz）基于 **32 位 x86（`EAX/ESP/EBP`、`cdecl`/`stdcall`）** 与经典 **IDA Pro** 演示“跳转表绝对指针寻址（`jmp DWORD PTR [eax*4 + table]`）”。本教材在忠实还原 32 位经典识别方法论的同时，同步补充现代 **64 位 x86-64 PIE（基于相对偏移的跳转表 + Intel CET `notrack jmp`）** 与 **Ghidra** 对照视角，确保你既看得懂老样本，也拆得动现代编译器产物。

---

## 本节学习目标

学完本课后，你将能够：

1. **分清 C 语言 `switch` 语句的三种底层编译形态**：明白编译器何时会生成“线性 `if-else` 链”、何时会生成“二分查找决策树”，以及何时会生成 $O(1)$ 的**跳转表（Jump Table）**。
2. **一眼识破跳转表的四大经典汇编指纹**：精准识别 `sscanf` 多类型格式解析、归一化减法、`cmp` + 无符号 `ja`“一箭双雕”范围拦截，以及基于 `.rodata` 的间接跳转（`Indirect Jump`）。
3. **亲手完成跳转表内存偏移换算**：无论是 32 位非 PIC 的 **4 字节绝对地址表**，还是现代 64 位 PIE 的 **4 字节有符号相对偏移表**（`movsxd` + `add` + `jmp`），都能直接从 `.rodata` 原始字节算出每个 `case` 对应的代码入口。
4. **识别 `case` 穿透（Fall-through）并做好 Phase 3 自主闯关准备**：理解为什么 Phase 3 通常存在**多组等价合法答案**，掌握尝试独立拆解 Phase 3（再对照第 11 课 Walkthrough）的五步前置清单。

---

## 核心英文术语对照表

| 英文术语 | 中文含义 | 本课核心理解 |
| :--- | :--- | :--- |
| **`switch` Statement** | 多路分支语句 | C 语言中根据单一整型表达式分发至多个 `case` 分支的控制结构，是 Bomb Lab Phase 3 的核心考点 |
| **Jump Table** | 跳转表 | 存放在 `.rodata` 只读数据节中的地址数组或偏移数组，用于让 `switch` 在 $O(1)$ 时间内完成多路分发 |
| **Indirect Jump** | 间接跳转 | 跳转目标不在指令立即数里，而是运行期从寄存器或内存查表读出的跳转（如 `jmp DWORD PTR [eax*4+table]` 或 `jmp rax`） |
| **Unsigned Range Check (`ja`)** | 无符号边界检查 | 用一条无符号大于跳转 `ja`（Jump if Above）同时拦截负数（补码极大）与超出上限的正数，直达 `default` 块 |
| **Case Normalization** | 分支编号归一化 | 若最小 `case` 值不为 0（例如从 `10` 开始），编译器先执行 `sub eax, 10` 将其平移到从 `0` 开始，以便用作表下标 |
| **Fall-through** | 分支穿透 | 某个 `case` 末尾省略了 `break`，导致执行流不跳转、直接顺序落入下一个 `case` 基本块的特殊结构 |
| **Switch Idiom** | Switch 识别模式 | IDA Pro / Ghidra 用于自动识别跳转表基址、表项数量和各分支交叉引用（Xrefs）的静态启发式规则 |
| **Binary Decision Tree** | 二分查找决策树 | 当 `case` 数量较少或取值极度稀疏时，编译器用一系列 `cmp` + `jg`/`jl` 构建的树状分支，替代浪费空间的跳转表 |
| **ASCII Literal** | ASCII 字符字面量 | 汇编里单个字符常以十六进制立即数现身（如 `0x71` = `'q'`、`0x62` = `'b'`），配合 `%c` 格式化输入使用 |
| **PC/Table-Relative Jump Table** | 相对偏移跳转表 | 现代 64 位 PIE 二进制的主流跳转表形式：表项存 32 位有符号差值而非 64 位绝对指针，兼容 ASLR 随机加载 |
| **Intel CET (`notrack jmp`)** | 间接分支追踪豁免前缀 | 现代 GCC 在编译器已做边界校验的安全跳转表指令前加 `notrack`（`0x3e`），配合硬件 CFI 防御 JOP 劫持 |
| **Multi-Solution Phase** | 多解关卡 | 区别于 Phase 1/2 只有唯一答案，Phase 3 的每个合法 `case` 往往对应一组有效输入，任选其一即可安全通关 |

---

## 一、为什么 Phase 3 是控制流逆向的新台阶？

回顾你在前几课走过的通关轨迹，会发现 OST 课程的 Bomb Lab 安排堪称教科书级的梯度设计：

- **Phase 1（第 5 课）**：顺序结构 + 单次 `if`（比对一个固定只读字符串），答案**唯一**。
- **Phase 2（第 8–9 课）**：辅助函数 + 栈数组 + `for` 循环（控制流出现向上的回边），答案**唯一**。
- **Phase 3（第 10–11 课）**：多类型 `sscanf` 解析 + **`switch/case` 多路分支与跳转表**（控制流呈“扇形放射状”炸开），并且因为有多个有效 `case`，通常**存在多组都能成功拆弹的合法答案**！

本课（P10，时长 6:54）是 Frank Poz 在正式给出第 11 课 *Phase 3 Walkthrough*（22:21）之前的**概念铺路课**。其目的非常明确：在让你动手挑战 Phase 3 之前，先把 C 编译器翻译 `switch` 语句的底层套路彻底讲透，免得你在 IDA Pro 图形视图里看到 `jmp DWORD PTR [eax*4 + 0x...]` 或七八条向下发散的箭头时手足无措。

### 编译器翻译 `switch` 的三种形态

很多初学者误以为“C 代码写 `switch`，汇编一定生成跳转表”。实际上，现代编译器（GCC/Clang/MSVC）会根据 **`case` 数量**与**数值稠密程度**智能选择最优方案：

| 编译形态 | 触发条件 | 典型汇编特征 | 空间 / 时间特征 |
| :--- | :--- | :--- | :--- |
| **1. 线性 `if-else` 链** | 分支极少（通常 $\le 3$ 个） | 连续的 `cmp reg, imm` + `je target` | 代码短，时间 $O(N)$ |
| **2. 二分查找决策树** | 分支数中等，或 `case` 值极稀疏（如 `1, 500, 99999`） | `cmp` 后同时出现 `je`、`jg`、`jl` 分裂左右子树 | 避免 `.rodata` 浪费大量空表项，时间 $O(\log N)$ |
| **3. 跳转表（Jump Table）** | 分支较多（通常 $\ge 5$ 个）且取值稠密连续（如 `0..7`） | `cmp` + `ja default`，随后查 `.rodata` 表做间接跳转 `jmp` | 需要 `.rodata` 表空间，分发时间恒定 $O(1)$ |

当编译器决定启用**跳转表**时，整段控制流呈现出极其工整的“漏斗 → 扇面 → 汇合”拓扑结构：

```mermaid
flowchart TD
    IN["1. sscanf 解析多字段输入 如 %d %c %d"] --> CHK1{"解析字段数是否达标?"}
    CHK1 -- "否 (jle)" --> BOOM1["调用 explode_bomb"]
    CHK1 -- "是" --> NORM["2. 归一化与无符号范围检查: cmp idx, 7 + ja"]
    NORM -- "idx > 7 或 idx < 0 (ja 成立)" --> BOOM2["default 分支: explode_bomb"]
    NORM -- "0 <= idx <= 7" --> JTABLE["3. 查 .rodata 跳转表并执行间接跳转 jmp"]
    JTABLE --> C0["case 0: 校验 val 与设定字符"]
    JTABLE --> C1["case 1: 校验 val 与设定字符"]
    JTABLE --> CN["case 2..7: 各分支独立约束"]
    C0 --> MERGE["4. 汇合校验: 比较字符 ch == expected_ch"]
    C1 --> MERGE
    CN --> MERGE
    MERGE -- "相等" --> PASS["Phase 3 安全返回 ret"]
    MERGE -- "不等" --> BOOM3["调用 explode_bomb"]
```

---

## 二、解剖跳转表四大汇编指纹（32 位 x86 实测拆解）

为了让你在不依赖原视频逐帧画面的情况下也能 100% 亲手看到真实跳转表，我们构建一个经典的 Bomb Lab Phase 3 等价教学程序 `phase3_lab.c`：它读取“整数 + 字符 + 整数”（`"%d %c %d"`），根据第一个整数走 8 路 `switch (idx)`，校验第二个整数并给出期望字符，最后在汇合块校验输入字符。

### 2.1 等价教学靶场核心源码（`phase3_lab.c`）

```c
#include <stdio.h>
#include <stdlib.h>

static void explode_bomb(void) {
    puts("BOOM!!! The bomb has blown up.");
    exit(1);
}

__attribute__((noinline))
void phase_3(const char *input) {
    int idx = 0;           // 分支选择器（决定跳入哪个 case）
    char ch = 0;           // 用户输入的单字符
    int val = 0;           // 用户输入的第二个校验整数
    char expected_ch = 0;  // 当前 case 期望匹配的字符

    // 解析 3 个混合类型字段：整数、字符、整数
    if (sscanf(input, "%d %c %d", &idx, &ch, &val) < 3) {
        explode_bomb();
    }

    // 8 个连续稠密的 case (0..7)，触发编译器生成跳转表
    switch (idx) {
        case 0: expected_ch = 'q'; if (val != 777) explode_bomb(); break;
        case 1: expected_ch = 'b'; if (val != 214) explode_bomb(); break;
        case 2: expected_ch = 'b'; if (val != 755) explode_bomb(); break;
        case 3: expected_ch = 'k'; if (val != 251) explode_bomb(); break;
        case 4: expected_ch = 'o'; if (val != 160) explode_bomb(); break;
        case 5: expected_ch = 't'; if (val != 458) explode_bomb(); break;
        case 6: expected_ch = 'v'; if (val != 780) explode_bomb(); break;
        case 7: expected_ch = 'b'; if (val != 524) explode_bomb(); break;
        default: explode_bomb(); break;
    }

    // 所有分支汇合后，统一比对字符是否一致
    if (ch != expected_ch) {
        explode_bomb();
    }
}

int main(void) {
    char line[128];
    if (fgets(line, sizeof(line), stdin) == NULL) {
        return 1;
    }
    phase_3(line);
    puts("Halfway there!");
    return 0;
}
```

### 2.2 32 位 x86 反汇编与 `.rodata` 跳转表实测（忠实还原 2013 OST 视角）

使用 `gcc -m32 -O1 -fno-omit-frame-pointer -fno-pic -fno-stack-protector -c` 编译后，运行 `objdump -dr -M intel` 得到的关键汇编片段如下（附逐行逆向注释）：

```nasm
00000000 <phase_3>:
   0:  55                    push   ebp
   1:  89 e5                 mov    ebp, esp
   3:  83 ec 24              sub    esp, 0x24
   6:  c7 45 f4 00 00 00 00  mov    DWORD PTR [ebp-0xc], 0x0   ; idx = 0 (4 字节 int)
   d:  c6 45 f3 00           mov    BYTE PTR [ebp-0xd], 0x0    ; ch  = 0 (1 字节 char，注意 BYTE PTR!)
  11:  c7 45 ec 00 00 00 00  mov    DWORD PTR [ebp-0x14], 0x0  ; val = 0 (4 字节 int)
  18:  8d 45 ec              lea    eax, [ebp-0x14]            ; &val
  1b:  50                    push   eax                        ; 第 5 参入栈：&val
  1c:  8d 45 f3              lea    eax, [ebp-0xd]             ; &ch
  1f:  50                    push   eax                        ; 第 4 参入栈：&ch
  20:  8d 45 f4              lea    eax, [ebp-0xc]             ; &idx
  23:  50                    push   eax                        ; 第 3 参入栈：&idx
  24:  68 00 00 00 00        push   0x0                        ; 第 2 参：".rodata.str1.1" -> "%d %c %d"
  29:  ff 75 08              push   DWORD PTR [ebp+0x8]        ; 第 1 参：input 字符串指针
  2c:  e8 fc ff ff ff        call   sscanf                     ; 调用 sscanf(input, "%d %c %d", &idx, &ch, &val)
  31:  83 c4 20              add    esp, 0x20                  ; cdecl 清理栈空间
  34:  83 f8 02              cmp    eax, 0x2                   ; [指纹 1] 校验返回值 > 2（即至少解析 3 项）
  37:  7e 14                 jle    4d <phase_3+0x4d>          ; <= 2 则跳 0x4d 引爆炸弹

; --- 跳转表分发核心（仅需 4 条指令！）---
  39:  83 7d f4 07           cmp    DWORD PTR [ebp-0xc], 0x7   ; [指纹 2] 比较 idx 与最大分支号 7
  3d:  0f 87 f6 00 00 00     ja     139 <phase_3+0x139>        ; 无符号大于 7（含所有负数！）直奔 default 爆炸块 0x139
  43:  8b 45 f4              mov    eax, DWORD PTR [ebp-0xc]   ; 取出已验证合法的 idx (0..7) -> EAX
  46:  ff 24 85 00 00 00 00  jmp    DWORD PTR [eax*4+0x0]      ; [指纹 3] 间接跳转！重定位至 .rodata 跳转表基址

; --- case 0 (偏移 0x54) ---
  54:  b8 71 00 00 00        mov    eax, 0x71                  ; expected_ch = 0x71 (ASCII 'q')
  59:  81 7d ec 09 03 00 00  cmp    DWORD PTR [ebp-0x14],0x309 ; 比较 val 与 0x309 (十进制 777)
  60:  0f 84 dd 00 00 00     je     143 <phase_3+0x143>        ; 相等则跳至汇合块 0x143 校验字符
  66:  e8 fc ff ff ff        call   explode_bomb               ; 否则引爆

; --- case 1 (偏移 0x75) ---
  75:  b8 62 00 00 00        mov    eax, 0x62                  ; expected_ch = 0x62 (ASCII 'b')
  7a:  81 7d ec d6 00 00 00  cmp    DWORD PTR [ebp-0x14],0xd6  ; 比较 val 与 0xd6 (十进制 214)
  81:  0f 84 bc 00 00 00     je     143 <phase_3+0x143>        ; 相等则跳至汇合块 0x143
  ... (case 2..case 7 结构相同，省略重复部分) ...

; --- default 爆炸块 (偏移 0x139) ---
 139:  e8 fc ff ff ff        call   explode_bomb
 13e:  b8 00 00 00 00        mov    eax, 0x0

; --- 汇合校验块 (偏移 0x143) ---
 143:  38 45 f3              cmp    BYTE PTR [ebp-0xd], al     ; [指纹 4] 单字节比较 ch == AL (expected_ch)
 146:  75 02                 jne    14a <phase_3+0x14a>        ; 字符不匹配则引爆
 148:  c9                    leave
 149:  c3                    ret                               ; 拆弹成功！
 14a:  e8 fc ff ff ff        call   explode_bomb
```

现在我们紧接着执行 `objdump -s -j .rodata /tmp/phase3_32.o`，亲眼看看跳转表在磁盘二进制里究竟长什么样：

```text
Contents of section .rodata:
 0000 54000000 75000000 96000000 b7000000  T...u...........
 0010 d1000000 eb000000 05010000 1f010000  ................
```

记住 x86 是**小端序（Little-Endian）**，每 4 字节反过来拼成一个 32 位地址，结果简直严丝合缝：

```text
.text 代码段 (间接跳转)               .rodata 跳转表 (8 项 * 4 字节)         .text 目标分支块
+---------------------------+        +-----------------------------+        +---------------------------+
| 0x46: jmp [eax*4 + table] |  ===>  | [0] +0x00: 54 00 00 00      | -----> | 0x0054: case 0 ('q', 777) |
+---------------------------+        | [1] +0x04: 75 00 00 00      | -----> | 0x0075: case 1 ('b', 214) |
                                     | [2] +0x08: 96 00 00 00      | -----> | 0x0096: case 2 ('b', 755) |
                                     | [3] +0x0c: b7 00 00 00      | -----> | 0x00b7: case 3 ('k', 251) |
                                     | [4] +0x10: d1 00 00 00      | -----> | 0x00d1: case 4 ('o', 160) |
                                     | [5] +0x14: eb 00 00 00      | -----> | 0x00eb: case 5 ('t', 458) |
                                     | [6] +0x18: 05 01 00 00      | -----> | 0x0105: case 6 ('v', 780) |
                                     | [7] +0x1c: 1f 01 00 00      | -----> | 0x011f: case 7 ('b', 524) |
                                     +-----------------------------+        +---------------------------+
```

### 2.3 精解“无符号 `ja` 一箭双雕”边界检查原理

请把目光聚焦在 `0x39` 和 `0x3d` 这两行不起眼的指令上：

```nasm
  39: cmp DWORD PTR [ebp-0xc], 0x7
  3d: ja  139 <explode_bomb>
```

很多同学第一次看这里都会疑惑：“源码里 `idx` 明明是有符号 `int`，如果用户输入了 **`-1`**，难道不会绕过 `cmp idx, 7` 导致程序去读 `table[-1]` 发生越界崩溃吗？”

答案藏在 **`ja`（Jump if Above）** 这个助记符里：
- `jg`（Jump if Greater）是**有符号**比较：`-1 < 7`，不会跳转。
- `ja`（Jump if Above）是**无符号**比较：在 32 位二进制补码表示下，`-1` 的位模式是 `0xFFFFFFFF`（无符号十进制为 `4,294,967,295`），远远大于 `0x00000007`！
- 因此，**一条 `ja` 指令就同时拦截了 `idx < 0`（全部负数）和 `idx > 7`（全部超上限正数）**，只放行 `[0, 7]` 这 8 个绝对安全的表索引！如果 C 代码里的 `case` 从非零值开始（比如 `case 10` 到 `case 17`），编译器只需在 `cmp` 前多加一条 `sub eax, 10`，紧接着依然是 `cmp eax, 7` + `ja default`——所有 `< 10` 的数减 10 后都会下溢变成极大无符号数，同样被一条 `ja` 精准拦下！

> [!TIP]
> **IDA Pro / Ghidra 跳转表视图技巧**：在 IDA Pro 中，只要识别出标准的 `cmp` + `ja` + `jmp [reg*4+table]` 模式，IDA 会在图形视图里自动把 8 条分支画成整齐的树冠，并在每条跳转边上标出 `case 0`、`case 1`、`default`；在字符常量（如 `mov eax, 0x71`）上选中 `0x71` 按 **`R`** 键（Ghidra 中右键 `Convert -> Char`），它会立刻变成清晰可读的 `'q'`！如果遇到高度优化或混淆导致 IDA 未能自动识别跳转表，你可以按 `G` 跳转到 `.rodata` 地址，选中表项按 **`D`**（转换为 4 字节 `dd` 双字）和 **`O`**（转换为代码偏移），手动还原全部 `case` 入口。

---

## 三、切莫忽视的分支陷阱：`case` 穿透（Fall-through）与二分决策树

除了标准的“每个 `case` 都带 `break` 的跳转表”，实际 Bomb Lab 变体（以及真实 C 状态机、字节码解释器）还经常出现两种进阶形态，提前在导学课里看一眼，正式做题时绝不会翻车。

下面这段极简 C 函数同时触发了“**二分查找决策树**”（仅 4 个分支，GCC 放弃生成跳转表）和“**省略 `break` 导致的 `case` 穿透**”：

```c
int calc_switch(int k, int x) {
    int acc = x;
    switch (k) {
        case 0: acc += 10;       // 没有 break！直接穿透到 case 1
        case 1: acc += 20;       // 没有 break！继续穿透到 case 2
        case 2: acc -= 5; break; // 直到这里才 break 返回
        case 3: acc *= 2; break;
        default: acc = -1; break;
    }
    return acc;
}
```

用 `gcc -m32 -O1 -fno-omit-frame-pointer -fno-pic -c` 实测反汇编如下：

```nasm
00000000 <calc_switch>:
   0:  55                    push   ebp
   1:  89 e5                 mov    ebp, esp
   3:  8b 55 08              mov    edx, DWORD PTR [ebp+0x8] ; k -> EDX
   6:  8b 45 0c              mov    eax, DWORD PTR [ebp+0xc] ; x -> EAX (acc)
   9:  83 fa 02              cmp    edx, 0x2                 ; [二分决策树根节点] 先和中间值 2 比
   c:  74 27                 je     35 <calc_switch+0x35>    ; k == 2 -> 直接跳 0x35
   e:  7f 10                 jg     20 <calc_switch+0x20>    ; k >  2 -> 走右子树 (0x20)
  10:  85 d2                 test   edx, edx                 ; 左子树：检查 k == 0 ?
  12:  74 1b                 je     2f <calc_switch+0x2f>    ; k == 0 -> 跳 0x2f
  14:  83 fa 01              cmp    edx, 0x1                 ; 检查 k == 1 ?
  17:  74 19                 je     32 <calc_switch+0x32>    ; k == 1 -> 跳 0x32
  19:  b8 ff ff ff ff        mov    eax, 0xffffffff          ; default: acc = -1
  1e:  eb 18                 jmp    38 <calc_switch+0x38>
  20:  01 c0                 add    eax, eax                 ; 右子树：先算 x * 2
  22:  83 fa 03              cmp    edx, 0x3                 ; k == 3 ?
  25:  ba ff ff ff ff        mov    edx, 0xffffffff          ; 备选 default 值 -1
  2a:  0f 45 c2              cmovne eax, edx                 ; 若 k != 3 则无分支替换为 -1
  2d:  eb 09                 jmp    38 <calc_switch+0x38>
; --- 经典 Fall-through 滑梯：三条指令之间没有任何 jmp！---
  2f:  83 c0 0a              add    eax, 0xa                 ; case 0 入口：acc += 10，随后直接落入 0x32！
  32:  83 c0 14              add    eax, 0x14                ; case 1 入口：acc += 20，随后直接落入 0x35！
  35:  83 e8 05              sub    eax, 0x5                 ; case 2 入口：acc -= 5
  38:  5d                    pop    ebp
  39:  c3                    ret
```

仔细看 `0x2f`、`0x32`、`0x35` 这三行连续地址：当 `k = 0` 时，CPU 跳到 `0x2f` 加上 `10`，由于后面没有 `jmp`，它会像坐滑梯一样继续执行 `0x32`（`+20`）和 `0x35`（`-5`），最终净变化是 $+10 + 20 - 5 = +25$！在部分 Bomb Lab Phase 3 变体中，出题人会故意把 `case 0` 到 `case 7` 串成一条穿透加减链——你在 IDA 图形视图里会看到一串垂直相连、首尾相接的“瀑布块”。只要盯着每个基本块末尾有没有 `jmp` 跳出，就不会掉进穿透陷阱。

---

## 四、现代 64 位 PIE 跳转表机制深度对比

把前面的 `phase3_lab.c` 放到现代 64 位 Linux（默认开启 **PIE + ASLR**）下编译后，跳转表发生了一个极其重要且精妙的变化：**`.rodata` 里不再存放 64 位绝对地址，而是存放 32 位有符号相对偏移！**

以下是使用 `gcc -O1 -fno-omit-frame-pointer -fPIE -pie -fno-stack-protector /tmp/phase3_lab.c -o /tmp/phase3_pie` 实测生成的 `phase_3` 分发代码（若需对照非 PIE 可执行文件，可将 `-fPIE -pie` 替换为 `-fno-pie -no-pie` 编译为 `/tmp/phase3_nopie`）：

```nasm
0000000000001223 <phase_3>:
  1223:  f3 0f 1e fa           endbr64
  ... (sscanf 解析 "%d %c %d" 并验证 eax > 2) ...
  1263:  83 7d fc 07           cmp    DWORD PTR [rbp-0x4], 0x7     ; 检查 idx 与 7
  1267:  0f 87 d0 00 00 00     ja     133d <phase_3+0x11a>         ; 无符号 > 7 跳 default (0x133d)
  126d:  8b 45 fc              mov    eax, DWORD PTR [rbp-0x4]     ; EAX = idx (零扩展至 RAX)
  1270:  48 8d 15 d1 0d 00 00  lea    rdx, [rip+0xdd1]             ; RDX = 跳转表基址 0x2048 (.rodata)
  1277:  48 63 04 82           movsxd rax, DWORD PTR [rdx+rax*4]   ; 从表取 32 位有符号偏移，符号扩展为 64 位 RAX!
  127b:  48 01 d0              add    rax, rdx                     ; 目标地址 = 跳转表基址 (0x2048) + 符号偏移
  127e:  3e ff e0              notrack jmp rax                     ; 间接跳转至算出的目标 case 块！
```

让我们拿 `objdump -s -j .rodata` 导出的真实字节亲自验证一下这套算式：

```text
Contents of section .rodata:
 2040 74686572 65210000 3ef2ffff 5cf2ffff  there!..>...\...
 2050 71f2ffff 86f2ffff 9bf2ffff b0f2ffff  q...............
 2060 c5f2ffff ddf2ffff                    ........
```

挑两个分支手工验算：
- **`case 0`**（位于 `0x2048`）：字节 `3e f2 ff ff` → 小端序 32 位有符号整数 `0xfffff23e` = `-0xdc2`。
  $$\text{target}_0 = \text{0x2048} + (-\text{0xdc2}) = \text{0x1286}$$
  查反汇编，`0x1286` 正是 `cmp DWORD PTR [rbp-0xc], 0x309`（`case 0` 验证 `777` 与 `'q'`）！
- **`case 5`**（位于 `0x2048 + 5*4 = 0x205c`）：字节 `b0 f2 ff ff` → 小端序 `0xfffff2b0` = `-0xd50`。
  $$\text{target}_5 = \text{0x2048} + (-\text{0xd50}) = \text{0x12f8}$$
  查反汇编，`0x12f8` 正是 `cmp DWORD PTR [rbp-0xc], 0x1ca`（`case 5` 验证 `458` 与 `'t'`）！

| 对比维度 | 2013 经典 32 位非 PIC 跳转表 | 现代 64 位 PIE 跳转表 |
| :--- | :--- | :--- |
| **表项内容** | 4 字节绝对代码地址（如 `0x08048c54`） | 4 字节**有符号相对偏移**（相对于跳转表自身基址） |
| **表项占用空间** | 每项 4 字节 | 仍为每项 4 字节（比存 8 字节绝对地址省一半空间，且无需重定位！） |
| **关键寻址指令** | `jmp DWORD PTR [eax*4 + 0x...]` | `lea rdx, [rip+...]; movsxd rax, [rdx+rax*4]; add rax, rdx; notrack jmp rax` |
| **安全防御视角** | 若无 PIE，跳转表地址固定；须保持 `.rodata` 只读防止篡改 | 原生兼容 ASLR/PIE；`notrack` 配合硬件 Intel CET (IBT) 确保只有合法边界检查后的查表跳转才免于目标着陆点校验 |

> [!WARNING]
> **逆向 Phase 3 跳转表的 4 个高频避坑点**：
> 1. **忽略 `movsxd` 的符号扩展含义**：因为 `.rodata` 在虚拟内存中的地址通常**高于** `.text`，所以 `target - table_base` 是个**负数**（高字节全是 `ff`，如 `3e f2 ff ff`）。千万别按无符号整数去加，必须按 32 位有符号补码换算！
> 2. **忘记把十六进制立即数转成十进制与 ASCII**：`sscanf("%d %c %d")` 接收的是**十进制整数**和**单字符**，而反汇编默认显示十六进制（如 `0x309` = `777`、`0x71` = `'q'`）。如果把 `0x309` 直接当成 `309` 输入就会瞬间引爆。
> 3. **把 `%c` 对应的变量宽度看漏**：字符变量只占 1 字节，汇编里常表现为 `BYTE PTR [ebp-0xd]` 和 `cmp BYTE PTR [ebp-0xd], al`（单字节寄存器 `AL`）；看到 `BYTE PTR` 就应立刻联想到 `char` 或 `bool`。
> 4. **只看单个 `case` 块，漏看汇合后的二次校验**：很多 `phase_3` 会在每个 `case` 里先校验一个值、往寄存器（如 `EAX`）里放一个字符或数字，最后跳到函数末尾的**公共汇合块**再做一次最终比较（如本例 `0x143` 处的 `cmp BYTE PTR [ebp-0xd], al`）。一定要把分支跟踪到 `ret` 为止！

---

## 五、Phase 3 自主闯关五步清单与多解验证

学完本节导学后，**不要立刻跳过练习直接看第 11 课的 Walkthrough**——按照 Frank Poz 的教学设计，现在正是你独立打开 IDA Pro / Ghidra 尝试拿下 Phase 3 的最佳时机！下面给出可直接照做的 **五步前置行动清单**：

1. **查 `sscanf` 契约**：定位 `phase_3` 中调用的 `sscanf`（或自定义解析函数），点进 `.rodata` 看清格式化字符串（常见如 `"%d %c %d"` 或 `"%d %d"`），记录参数个数与每个局部变量的栈偏移。
2. **找 `cmp` + `ja` 边界**：锁定跳转表前的无符号边界检查，写下合法的分支索引范围（例如 `0..7`）。
3. **选一条最简单的分支下手**：既然 Phase 3 存在多解，你完全**不需要**把 8 个 `case` 全都算一遍！随便挑选 `case 0` 或 `case 1`，顺着跳转表跳进对应基本块。
4. **顺藤摸瓜走到 `ret`**：记录该分支里全部算术运算（留心是否有穿透 fall-through）与比较常量，把十六进制整数转成十进制、字符立即数转成 ASCII，一直追踪到安全返回 `ret`。
5. **用 Python 辅助转换 + 追加 `answers.txt` 验证**：把推导结果作为第 3 行写入 `answers.txt`，运行程序验证是否顺利打印通关提示。

下面演示一段简洁的 Python 辅助脚本（用于快速解码 64 位 PIE 跳转表偏移及十六进制/ASCII 常量），并用我们的等价靶场 `/tmp/phase3_nopie` 验证 Phase 3 的**多解特性**与**负数拦截特性**：

```python
import struct

# 1. 快速换算汇编里看到的常量（例如 case 1 和 case 5）
for case_id, hex_char, hex_val in [(1, 0x62, 0xd6), (5, 0x74, 0x1ca)]:
    print(f"case {case_id} 候选答案 -> {case_id} {chr(hex_char)} {hex_val}")

# 2. 快速解码 64 位 PIE .rodata 跳转表前 2 项（验证小端有符号偏移）
table_base = 0x2048
raw_entries = bytes.fromhex("3ef2ffff 5cf2ffff")
for idx, (offset,) in enumerate(struct.iter_unpack("<i", raw_entries)):
    target = table_base + offset
    print(f"entry[{idx}]: offset={offset:#x} -> target={target:#x}")
```

先将 2.1 节源码编译为非 PIE 等价教学靶场 `/tmp/phase3_nopie`：

```bash
gcc -O1 -fno-omit-frame-pointer -fno-pie -no-pie -fno-stack-protector /tmp/phase3_lab.c -o /tmp/phase3_nopie
```

在本地终端运行等价教学靶场 `/tmp/phase3_nopie` 的实测验证输出如下：

```text
$ printf "1 b 214\n" | /tmp/phase3_nopie
Halfway there!     # case 1 合法解，退出码 0

$ printf "5 t 458\n" | /tmp/phase3_nopie
Halfway there!     # case 5 同样是合法解，退出码 0！

$ printf "9 q 777\n" | /tmp/phase3_nopie
BOOM!!! The bomb has blown up.   # idx = 9 > 7 被 ja 拦截，退出码 1

$ printf -- "-1 q 777\n" | /tmp/phase3_nopie
BOOM!!! The bomb has blown up.   # idx = -1 (0xFFFFFFFF > 7) 同样被 ja 拦截，退出码 1
```

> [!TIP]
> **从 Phase 3 到真实逆向场景的迁移**：跳转表在真实二进制中无处不在——网络协议解析器的 `opcode` 分发器、虚拟机（VM）混淆壳的字节码指令分派循环（Dispatcher）、恶意软件 C2 远控木马的指令编号执行器（`switch (cmd_id)`），底层全都是今天学到的跳转表模型。学会一眼定位跳转表，就能瞬间画出整个软件的“功能命令清单”！

---

## 课后动手小练习

### 练习 1：无符号 `ja` 归一化边界分析

假设某函数的 32 位汇编开头包含以下边界检查指令（其中 `eax` 存放用户输入的有符号 32 位整数 `n`）：

```nasm
  sub  eax, 0x3
  cmp  eax, 0x5
  ja   loc_default_explode
  jmp  DWORD PTR [eax*4 + 0x0804a200]
```

请回答：
1. 输入哪些有符号整数 `n` 可以安全进入跳转表而不触发 `loc_default_explode`？
2. 如果用户输入 `n = 2`，`sub eax, 0x3` 之后 `eax` 的十六进制值是多少？为什么 `ja` 会发生跳转？

<details>
<summary>点击查看参考答案与解析</summary>

1. **合法输入范围**：`n` 必须满足 `0 <= (n - 3) <= 5`（无符号），即 **`n` 为 `3, 4, 5, 6, 7, 8`** 这 6 个整数（分别对应跳转表索引 `0..5`）。
2. **当 `n = 2` 时的底层行为**：
   - 执行 `sub eax, 0x3` 后，`2 - 3 = -1`，在 32 位补码下 `eax = 0xFFFFFFFF`。
   - 执行 `cmp eax, 0x5` 并接无符号跳转 `ja` 时，CPU 把 `0xFFFFFFFF` 当作无符号数 `4,294,967,295` 与 `5` 比较。
   - 因为 `4,294,967,295 > 5` 成立，所以 **`ja` 立即跳转至 `loc_default_explode`**。这就展示了编译器仅靠 `sub` + `cmp` + `ja` 三条指令完成双边区间 `[3, 8]` 检查的精妙手法。

</details>

### 练习 2：手工计算 64 位 PIE 跳转表的目标代码地址

某 64 位 PIE 二进制的跳转表分发指令如下：

```nasm
  1410: lea    rdx, [rip+0xc39]              ; RDX = 0x2050 (.rodata 跳转表首地址)
  1417: movsxd rax, DWORD PTR [rdx+rax*4]
  141b: add    rax, rdx
  141e: notrack jmp rax
```

用 `objdump -s -j .rodata` 看到从 `0x2050` 开始的 16 字节如下：

```text
 2050 d0f3ffff f0f3ffff 10f4ffff 38f4ffff
```

请算出当 `rax = 3`（即 `case 3`）时，最终跳转到的代码虚拟地址是多少？

<details>
<summary>点击查看参考答案与解析</summary>

**正确答案**：`0x1488`

**分步计算**：
1. 定位第 `3` 项（下标从 `0` 开始）在表中的地址：`0x2050 + 3 * 4 = 0x205c`。
2. 读取 `0x205c` 处的 4 字节小端数据：`38 f4 ff ff`，拼装为 32 位整数 `0xfffff438`。
3. 符号扩展为 64 位有符号负数：`0xfffff438 - 0x100000000 = -0xbc8`（十进制 `-3016`）。
4. 加上跳转表基址 `rdx = 0x2050`：
   $$\text{target}_3 = \text{0x2050} + (-\text{0xbc8}) = \text{0x2050} - \text{0xbc8} = \text{0x1488}$$
   （用十六进制快速截断低 32 位也可以心算：`0x2050 + 0xfffff438 = 0x100001488`，丢弃进位后同样得到 `0x1488`！）

</details>

### 练习 3：识破 `case` 穿透（Fall-through）计算陷阱

回顾第三节中的 `calc_switch(int k, int x)` 反汇编：
- 若调用 `calc_switch(0, 100)`，返回值是多少？
- 若调用 `calc_switch(1, 100)`，返回值是多少？
- 若调用 `calc_switch(5, 100)`，返回值是多少？`0x2a` 行的 `cmovne eax, edx` 指令起到了什么作用？

<details>
<summary>点击查看参考答案与解析</summary>

1. **`calc_switch(0, 100)` 返回 `125`**：
   - `k = 0` 跳至 `0x2f`，依次滑落执行 `add eax, 0xa` (`110`) → `add eax, 0x14` (`130`) → `sub eax, 0x5` (`125`) → `ret`。
2. **`calc_switch(1, 100)` 返回 `115`**：
   - `k = 1` 跳至 `0x32`，跳过 `+10`，滑落执行 `add eax, 0x14` (`120`) → `sub eax, 0x5` (`115`) → `ret`。
3. **`calc_switch(5, 100)` 返回 `-1`（`0xffffffff`）**：
   - `k = 5 > 2` 命中 `0x0e: jg 20` 进入右子树；
   - 先算 `eax = x * 2 = 200`，再比 `cmp edx, 3`（不相等，`ZF = 0`）；
   - **`cmovne eax, edx`**（Conditional Move if Not Equal）在 `ZF == 0` 时把 `edx = -1` 直接搬入 `eax`，用一条无分支条件传送指令取代了昂贵的条件跳转，避免 CPU 分支预测失败。

</details>

<!-- NEXT_STEP_NAV_START -->
---

> ⬅️ 上一课：[Bomb Lab Phase 2 全流程静态逆向实战：循环与栈数组还原](./09-2013-day1-p9-intro-to-reing-software-phase-2-walkthrough.md) ｜ 📖 [本课目录](./README.md) ｜ ➡️ 下一课：[Bomb Lab 第三关全流程实战拆解：Switch 语句与跳转表](./11-2013-day1-p11-intro-to-reing-software-phase-3-walkthrough.md)
