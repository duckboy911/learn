# 约束编程与布尔可满足性基础：从条件分支到 SAT 建模（OST2 RE3201 — 02 SAT 01 Constraint）

> 📍 **当前位置**：[首页](../../../README.md) › [🧭 通关向导](../../../LEARNING-PATH.md) › [阶段 5](../../README.md) › [方向目录](../README.md) › [5.3.2 符号执行与自动化逆向（Z3 / angr）](./README.md) › 第 2 / 22 课

> | 项目 | 内容 |
> | :--- | :--- |
> | **所属阶段** | [阶段 5：细分方向进阶（6 大方向全深度展开）](../../README.md) |
> | **所属课程** | [5.3.2 OST2 — RE3201: 符号执行与自动化逆向（Z3 / angr）](./README.md)（第 2 / 22 课） |
> | **原视频 / 课程直达** | [YouTube: RE3201 02 SAT 01 Constraint](https://www.youtube.com/watch?v=oG8UsTAVq7g&list=PLUFkSN0XLZ-mNJiNoZJfw2_-83lhwi5rK&index=2) ｜ [OST2 官方课程页](https://ost2.fyi/RE3201) |
> | **时长 / 章节范围** | 9:58（Module 02：SAT 与约束编程 第 1 讲） |
> | **前置知识** | 第 1 课符号执行导论、基础布尔逻辑运算（与/或/非/异或/蕴含）、Python 3 基础语法、C 语言分支与位运算 |
> | **资料溯源与严谨度标注** | 基于本集原视频元数据（OpenSecurityTraining2 出品、Thaís Moreira Hamasaki 主讲）与对应核心逆向技术原理编写，原样本逐帧细节与偏移请对照原视频；文中用于演示原理的 C 逻辑门程序、反汇编与零依赖 Python DPLL 求解器均在本地 Linux x86-64（GCC 13.3 + Python 3.12）实测复现 |

## 本节学习目标

学完本课后，你将能够：

1. 建立从 **命令式编程（Imperative Programming）** 到 **声明式约束编程（Declarative Constraint Programming）** 的逆向思维转换，并能用标准三元组 `⟨X, D, C⟩` 对逆向目标进行形式化建模。
2. 深刻理解 **布尔可满足性问题（SAT）** 的数学定义、判定输出（`SAT` 模型 vs `UNSAT` 不可达证明），以及为什么所有主流 SAT 求解器都要求先把逻辑公式统一转换成 **合取范式（CNF）** 与 **DIMACS** 格式。
3. 掌握现代 SAT 求解器的核心推理骨架——**DPLL 算法**（单子句传播 Unit Propagation、冲突剪枝与回溯）以及工业级 **CDCL** 的演进原理，明白为何它能打破朴素 `2^n` 暴力枚举的诅咒。
4. 亲手将一个编译好的 C 语言逻辑校验函数翻译为等价 CNF 子句集，使用零依赖 Python 手写 DPLL 求解器自动求出唯一合法输入，并用 **排他子句（Blocking Clause）** 数学证明解的唯一性。

## 核心英文术语对照表

| 英文术语 | 中文含义 | 本课核心理解 |
| :--- | :--- | :--- |
| **Constraint Satisfaction Problem (CSP)** | 约束满足问题 | 由变量集合 `X`、值域集合 `D` 和约束集合 `C` 构成的形式化问题，目标是找出满足全部约束的变量赋值 |
| **Constraint Programming** | 约束编程 | 一种声明式编程范式：开发者只描述“合法解必须满足哪些性质”，由底层求解器自动搜索答案 |
| **Boolean Satisfiability (SAT)** | 布尔可满足性问题 | CSP 的最基础特例：所有变量取值仅为 `{True, False}`，判定给定命题逻辑公式是否存在令其为真的赋值 |
| **Propositional Logic** | 命题逻辑 | 由布尔变量与逻辑连接词（`¬`、`∧`、`∨`、`⊕`、`→`、`↔`）构成的逻辑体系，是 SAT 建模的数学语言 |
| **Literal** | 文字 | 布尔变量本身（正文字 `x`）或其逻辑非（负文字 `¬x`），是构成 CNF 子句的最小原子单位 |
| **Clause** | 子句 | 若干个文字用逻辑或（`∨`）连接而成的表达式，例如 `(x1 ∨ ¬x2 ∨ x3)`；只要其中任意一个文字为真，整个子句即满足 |
| **Conjunctive Normal Form (CNF)** | 合取范式 | 若干个子句用逻辑与（`∧`）连接而成的标准化逻辑公式；整个公式为真当且仅当每一个子句都同时为真 |
| **DIMACS CNF Format** | DIMACS 标准 CNF 格式 | SAT 求解器通用的纯文本输入格式：用正整数代表正文字、负整数代表负文字、数字 `0` 标志子句结束 |
| **Model / Satisfying Assignment** | 模型 / 可满足赋值 | 当求解器判定公式为 `SAT` 时返回的一组具体变量取值（如 `{s0=1, s1=0, s2=1, s3=1}`） |
| **Unit Propagation (BCP)** | 单子句传播 / 布尔约束传播 | 当某子句仅剩 1 个未赋值文字时，该文字必须取真才能避免公式失败，进而连锁化简其他所有子句的强力剪枝规则 |
| **DPLL / CDCL** | DPLL 与冲突驱动子句学习算法 | DPLL 是经典回溯搜索 + 单子句传播框架；现代求解器（如 MiniSat、CaDiCaL、Z3 内核）在其上增加冲突子句学习形成 CDCL |
| **Blocking Clause** | 排他子句 | 将已找到的一组解取反后构造的新子句并追加回原公式，用于强迫求解器寻找第二组解或证明解的唯一性 |

---

## 一、思维范式切换：从命令式编程到声明式约束满足（CSP）

在正式写任何一行 Z3 或 angr 脚本之前，OST2 RE3201 在 Module 02 第 1 讲先要求我们完成一次极其关键的**思维重构**：把大脑从日常写代码的“正向执行模式”，切换到求解器擅长的“反向约束模式”。

| 对比维度 | 命令式编程（正向开发视角） | 声明式约束编程（逆向求解视角） |
| :--- | :--- | :--- |
| **核心问题** | 给定输入 `x`，**如何一步步计算**得到输出 `y = f(x)`？ | 已知期望到达的目标结果（如 `verify(x) == 1`），**满足哪些条件的 `x`** 才能做到？ |
| **程序员的工作** | 编写具体算法、循环与控制流指令（How） | 准确刻画未知量与规则约束（What），搜索交给求解器 |
| **典型逆向场景** | 写一个模拟脚本复现某加密算法的加密过程 | 根据反汇编分支条件反推合法序列号、触发边界缺陷的前置输入、验证死代码不可达 |

这种“只提要求、自动找解”的数学抽象，在计算机科学中被称为 **约束满足问题（Constraint Satisfaction Problem, CSP）**。任何一个 CSP 都可以严格表示为三元组 **$\langle X, D, C \rangle$**：

1. **变量集合 $X = \{x_1, x_2, \dots, x_n\}$**：代表程序中的未知输入（例如 4 个授权开关位、一个 16 字节序列号的每个字节、或网络协议包的头字段）。
2. **值域集合 $D = \{D_1, D_2, \dots, D_n\}$**：每个变量允许取值的合法范围（例如布尔域 $\{0, 1\}$、ASCII 可打印字符域 $[0\text{x}20, 0\text{x}7\text{e}]$、或 32 位无符号整数域 $[0, 2^{32}-1]$）。
3. **约束集合 $C = \{c_1, c_2, \dots, c_m\}$**：施加在变量之间的逻辑或算术关系（例如 `x1 ^ x2 == 1`、`x1 + x2 == 100`）。

求解 CSP 的目标极其纯粹：从值域 $D$ 中为每个变量 $x_i$ 挑选一个值，使得约束集合 $C$ 中的**每一条约束同时成立**。如果存在这样的赋值，问题就是 **可满足的（SAT）**；如果无论怎么取值都必然至少违背一条约束，问题就是 **不可满足的（UNSAT）**。

> [!TIP]
> **逆向视角衔接**：逆向工程和安全审计中的绝大多数“硬骨头”，本质上都是 CSP 实例：
> - **逆向校验算法**：$X$ 是用户输入字节，$C$ 是沿成功路径经过的每一条 `cmp` / `test` 条件跳转；
> - **死代码与不可达路径验证**：把进入某段可疑分支的路径约束交给求解器，若返回 `UNSAT`，即可严格证明该分支在逻辑上永远不会被执行（例如恶意样本中专门用来迷惑分析者的虚假逻辑）；
> - **漏洞触发条件分析（蓝队审计视角）**：$X$ 是外部可控数据包字段，$C$ 是“正常走到危险复制点”且“长度字段大于目标缓冲区上限”的合取；若返回 `SAT`，就能立刻定位出需要修复的边界检查缺失点。

---

## 二、布尔可满足性问题（SAT）与合取范式（CNF）

### 1. 什么是 SAT？为什么它如此重要？

如果我们把 CSP 中所有变量的值域统一收窄到最原始的二元集合 **$D_i = \{\text{False}, \text{True}\}$**（也就是计算机底层的单个比特 `0` 和 `1`），那么 CSP 就特化为计算机科学中最著名、也最基础的基石问题——**布尔可满足性问题（Boolean Satisfiability Problem, SAT）**。

1971 年，著名的 **Cook–Levin 定理** 证明了 SAT 是历史上第一个 **NP-完全（NP-Complete）** 问题。这句话在理论上听起来似乎有点吓人（最坏情况下没有任何已知多项式时间算法，暴力穷举 $n$ 个布尔变量需要尝试 $2^n$ 种组合，当 $n = 64$ 时就有约 $1.84 \times 10^{19}$ 种可能），但在工程实践中却催生了现代计算机科学最了不起的奇迹之一：
- 正因为大量离散组合问题都能归约到 SAT，过去 30 年全球学者把 SAT 求解器优化到了极致；
- 现代工业级 SAT 求解器（如 MiniSat、Kissat、CaDiCaL 以及 Z3 内部的 SAT 引擎）依靠精妙的剪枝与冲突学习机制，常常能在**几毫秒内**求解包含数百万个变量和子句的现实世界约束公式！

### 2. 逆向常见逻辑门到合取范式（CNF）的等价转换

人脑写逻辑条件时喜欢用 `if ((a ^ b) == 1)`、`if (a && !b)` 等各种嵌套写法，但底层 SAT 求解器如果直接解析千奇百怪的嵌套表达式会非常低效。因此，业界约定把所有布尔逻辑公式统一化简成一种标准积木形态——**合取范式（Conjunctive Normal Form, CNF）**。

CNF 的结构只有两层，非常整齐：
- **最内层（文字 Literal）**：单个布尔变量 $x$（正文字）或其否定 $\neg x$（负文字）；
- **中间层（子句 Clause）**：若干文字通过 **逻辑或（$\lor$）** 拼接，如 $(x_1 \lor \neg x_2 \lor x_3)$；
- **最外层（公式 Formula）**：若干子句通过 **逻辑与（$\land$）** 拼接，如 $(x_1 \lor x_2) \land (\neg x_1 \lor \neg x_2) \land (x_2 \lor x_3)$。

为什么求解器最爱 CNF？因为外层全是 `AND`（所有子句都必须满足），内层全是 `OR`（每个子句只要有 1 个文字为真就立刻满足；一旦某子句里所有文字都变成了假，整条公式当场宣告冲突失败！）。

下面这张速查表列出了你在逆向 C/汇编逻辑条件时最常碰到的 6 种布尔约束及其等价 CNF 转换模板（利用德摩根律 $\neg(p \land q) \equiv \neg p \lor \neg q$ 与分配律推导）：

| C / 逆向常见逻辑语义 | 命题逻辑符号 | 含义解释 | 等价 CNF 子句形式 | DIMACS 表示（设 `p=1, q=2`） |
| :--- | :---: | :--- | :--- | :--- |
| `p == 1` | $p$ | 强制 `p` 为真 | $(p)$ | `1 0` |
| `p == 0` | $\neg p$ | 强制 `p` 为假 | $(\neg p)$ | `-1 0` |
| `(p \|\| q) == 1` | $p \lor q$ | `p` 与 `q` 至少一个为真 | $(p \lor q)$ | `1 2 0` |
| `if (p && !q) return 0;` | $p \to q$ | 若 `p` 为真则 `q` 必为真 | $(\neg p \lor q)$ | `-1 2 0` |
| `(p ^ q) == 1` | $p \oplus q$ | `p` 与 `q` 必须互斥（异或为 1） | $(p \lor q) \land (\neg p \lor \neg q)$ | `1 2 0` 与 `-1 -2 0` |
| `(p == q)` / `(p ^ q) == 0` | $p \leftrightarrow q$ | `p` 与 `q` 状态必须相同 | $(\neg p \lor q) \land (p \lor \neg q)$ | `-1 2 0` 与 `1 -2 0` |

让我们顺手核验最容易写错的 **异或（XOR）** 转换：什么时候 $p \oplus q = 1$？只有“两者不能全为 0（即 $p \lor q$）”**并且**“两者不能全为 1（即 $\neg p \lor \neg q$）”！两个 2-文字子句精准框定了真值表里 `(0,1)` 和 `(1,0)` 两行。

### 3. 认识工业标准：DIMACS CNF 文件格式

当你使用独立的 SAT 求解器（例如 `minisat`、`cadical` 或 `z3 -dimacs`）时，它们都认识同一种极简纯文本协议——**DIMACS CNF 格式**：

```text
c 这是一行注释（以小写字母 c 开头）
c 变量编号：1=s0, 2=s1, 3=s2, 4=s3
p cnf 4 8
1 2 0
-1 -2 0
2 3 0
-1 4 0
-3 4 0
3 -4 0
-3 1 0
-2 4 0
```

格式规则只需记三条：
1. `c ...` 表示注释行；
2. `p cnf <变量总数> <子句总数>` 是问题头（上例表示 4 个布尔变量、8 条 CNF 子句）；
3. 随后每一行代表一条子句：正数 `k` 代表正文字 $x_k$，负数 `-k` 代表负文字 $\neg x_k$，行尾的 **`0`** 表示当前子句结束。

---

## 三、SAT 求解器内部如何工作：DPLL 算法与现代 CDCL 演进

既然暴力尝试 $2^n$ 种真值表行不通，SAT 求解器究竟凭什么能快几个数量级？核心秘密在于 **尽早发现被迫确定的变量，并在矛盾露头的瞬间立刻剪掉整棵无效子树**。这套经典算法就是 1962 年提出的 **DPLL（Davis–Putnam–Logemann–Loveland）** 框架：

```mermaid
flowchart TD
    S["输入 CNF 子句集与当前部分赋值"] --> U{"存在仅剩 1 个文字的单子句吗？"}
    U -- "是（单子句传播 BCP）" --> P["强制令该文字为真，并化简全部子句"]
    P --> C1{"出现空子句 [] 冲突吗？"}
    C1 -- "是" --> BT["触发冲突（CONFLICT），剪枝并回溯到上一个决策点"]
    C1 -- "否" --> U
    U -- "否" --> E{"所有子句都已满足（CNF 为空）吗？"}
    E -- "是" --> SAT["返回 SAT 与当前变量赋值模型"]
    E -- "否" --> D["选择一个未赋值变量 v，尝试分支 v = False 或 v = True"]
    D --> R["化简 CNF 并递归进入下一层 DPLL"]
    R --> RES{"子分支返回 SAT 吗？"}
    RES -- "是" --> SAT
    RES -- "否" --> ALT{"另一分支（相反取值）试过了吗？"}
    ALT -- "否" --> D
    ALT -- "是" --> UNSAT["当前子树全部穷尽无解，返回 UNSAT"]
```

请重点体会 DPLL 里威力最大的一招——**单子句传播（Unit Propagation，又称布尔约束传播 BCP）**：
- 假设当前 CNF 里有子句 `(s0 ∨ s1)`，而你刚猜测 `s0 = 0`（False）；
- 化简时把假文字 `s0` 从子句里删掉，它就缩水成了只剩一个文字的 **单子句（Unit Clause）** `(s1)`；
- 为了让这个子句不失败，`s1` **没有任何选择余地，必须立刻被强制赋值为 `1`**！
- 更妙的是，给 `s1 = 1` 赋值后往往又会引发多米诺骨牌效应，接连把其他子句也挤压成单子句，一路自动推导出成片变量的取值，或者在几步之内撞出 **空子句 `[]`（表示该子句里所有文字全被判了死刑）**，从而毫不犹豫地砍掉整个错误分支！

现代工业级 SAT 求解器（例如 Z3 底层的 SAT 引擎）在 DPLL 的骨架上进一步演化出了 **CDCL（Conflict-Driven Clause Learning，冲突驱动子句学习）**：
1. 每次撞出空子句冲突时，求解器不会傻傻地只退回上一层，而是沿着“是谁推导出这个矛盾”的**蕴含图（Implication Graph）**反向分析出冲突根因；
2. 把这个“以后千万别再同时选这几个错误组合”的教训提炼成一条新的 **学习子句（Learned Clause）** 永久写进 CNF 数据库，然后直接执行 **非按时序回跳（Non-chronological Backjumping）** 跨过多层无效猜测；
3. 配合重启（Restarts）与 VSIDS 变量启发式排序，CDCL 能让搜索空间发生雪崩式坍缩。

---

## 四、动手实验：把编译好的 C 逻辑校验程序翻译为 CNF 并用 DPLL 自动求解

纸上得来终觉浅。下面我们在 Linux x86-64 下编译一个包含 6 层布尔逻辑门校验的本地 C 程序 `gate_check.c`，像真实逆向工程师一样从汇编里拆出每条约束，翻译成 DIMACS CNF，再亲手用不到 90 行零依赖 Python 实现一个带过程追踪的 DPLL 求解器把它解开！

### 步骤 1：编写、编译并反汇编 `gate_check.c`

新建实验目录（例如 `/tmp/re3201_sat`）并保存 `gate_check.c`：

```c
#include <stdio.h>
#include <stdint.h>

// 模拟硬件/授权逻辑门校验函数：4 个布尔开关 s0..s3 ∈ {0, 1}
int check_gates(uint8_t s0, uint8_t s1, uint8_t s2, uint8_t s3) {
    // 约束 C1: s0 与 s1 必须互斥 (s0 XOR s1 == 1)
    if ((s0 ^ s1) != 1) return 0;
    // 约束 C2: s1 与 s2 至少有一个开启 (s1 OR s2 == 1)
    if ((s1 | s2) != 1) return 0;
    // 约束 C3: 若 s0 开启则 s3 必须开启 (s0 -> s3, 即 !s0 || s3)
    if (s0 && !s3) return 0;
    // 约束 C4: s2 与 s3 状态必须一致 (s2 == s3)
    if ((s2 ^ s3) != 0) return 0;
    // 约束 C5: 若 s2 开启则 s0 必须开启 (s2 -> s0, 即 !s2 || s0)
    if (s2 && !s0) return 0;
    // 约束 C6: 若 s1 开启则 s3 必须开启 (s1 -> s3, 即 !s1 || s3)
    if (s1 && !s3) return 0;
    return 1;
}

int main(void) {
    unsigned int a, b, c, d;
    printf("Enter 4 switch bits (s0 s1 s2 s3, each 0 or 1): ");
    if (scanf("%u %u %u %u", &a, &b, &c, &d) != 4) return 1;
    if ((a > 1) || (b > 1) || (c > 1) || (d > 1)) {
        puts("[-] Invalid bit value (must be 0 or 1).");
        return 1;
    }
    if (check_gates((uint8_t)a, (uint8_t)b, (uint8_t)c, (uint8_t)d)) {
        puts("[+] Gate Sequence Verified! Access Granted.");
    } else {
        puts("[-] Gate Sequence Rejected.");
    }
    return 0;
}
```

编译并提取 `check_gates` 的核心汇编片段：

```bash
gcc -O0 -fno-pie -no-pie gate_check.c -o gate_check
objdump -d -M intel gate_check | awk '/<check_gates>:/,/^$/'
```

实测汇编节选（注意 Linux System V AMD64 调用约定下，前 4 个参数 `s0, s1, s2, s3` 依次经 `edi, esi, edx, ecx` 传入并存入栈槽 `[rbp-0x4]`、`[rbp-0x8]`、`[rbp-0xc]`、`[rbp-0x10]`）：

```nasm
  ; --- 对应约束 C1: (s0 ^ s1) == 1 ---
  4011b0:	0f b6 45 fc          	movzx  eax,BYTE PTR [rbp-0x4]   ; eax = s0
  4011b4:	32 45 f8             	xor    al,BYTE PTR [rbp-0x8]    ; al  = s0 ^ s1
  4011b7:	3c 01                	cmp    al,0x1
  4011b9:	74 07                	je     4011c2 <check_gates+0x2c>; 满足则进入 C2，否则返回 0
  ...
  ; --- 对应约束 C2: (s1 | s2) == 1 ---
  4011c2:	0f b6 45 f8          	movzx  eax,BYTE PTR [rbp-0x8]   ; eax = s1
  4011c6:	0a 45 f4             	or     al,BYTE PTR [rbp-0xc]    ; al  = s1 | s2
  4011c9:	3c 01                	cmp    al,0x1
  4011cb:	74 07                	je     4011d4 <check_gates+0x3e>; 满足则进入 C3
  ...
  ; --- 对应约束 C3: 禁止 (s0 != 0 && s3 == 0)，即 s0 -> s3 ---
  4011d4:	80 7d fc 00          	cmp    BYTE PTR [rbp-0x4],0x0   ; 若 s0 == 0 直接跳过
  4011d8:	74 0d                	je     4011e7 <check_gates+0x51>
  4011da:	80 7d f0 00          	cmp    BYTE PTR [rbp-0x10],0x0  ; 若 s3 != 0 也通过
  4011de:	75 07                	jne    4011e7 <check_gates+0x51>
  4011e0:	b8 00 00 00 00       	mov    eax,0x0                  ; 仅当 s0==1 且 s3==0 时失败！
```

### 步骤 2：将汇编/源码分支 1 对 1 翻译为 8 条 CNF 子句

约定变量编号映射：`1 = s0`、`2 = s1`、`3 = s2`、`4 = s3`，负号表示取反（`¬`）：

| 原程序校验条件 | 想要通过分支必须满足的命题逻辑 | 展开后的 CNF 子句 | DIMACS 整数子句 |
| :--- | :--- | :--- | :--- |
| **C1**: `if ((s0 ^ s1) != 1) return 0;` | $s_0 \oplus s_1$ | $(s_0 \lor s_1) \land (\neg s_0 \lor \neg s_1)$ | `[1, 2]`、`[-1, -2]` |
| **C2**: `if ((s1 \| s2) != 1) return 0;` | $s_1 \lor s_2$ | $(s_1 \lor s_2)$ | `[2, 3]` |
| **C3**: `if (s0 && !s3) return 0;` | $\neg(s_0 \land \neg s_3) \equiv s_0 \to s_3$ | $(\neg s_0 \lor s_3)$ | `[-1, 4]` |
| **C4**: `if ((s2 ^ s3) != 0) return 0;` | $s_2 \leftrightarrow s_3$ | $(\neg s_2 \lor s_3) \land (s_2 \lor \neg s_3)$ | `[-3, 4]`、`[3, -4]` |
| **C5**: `if (s2 && !s0) return 0;` | $s_2 \to s_0$ | $(\neg s_2 \lor s_0)$ | `[-3, 1]` |
| **C6**: `if (s1 && !s3) return 0;` | $s_1 \to s_3$ | $(\neg s_1 \lor s_3)$ | `[-2, 4]` |

### 步骤 3：手写零依赖 Python DPLL 求解器并观察完整推理轨迹

保存以下 `dpll_solver.py` 并运行，你可以亲眼看到每一步“假设 → 单子句连锁传播 → 冲突剪枝 → 回溯 → 求出唯一解 → 排他子句证明唯一性”的完整工作过程：

```python
"""
dpll_solver.py — 零依赖手写 DPLL 布尔可满足性（SAT）求解器
完整演示：CNF 子句化简、单子句传播（Unit Propagation）、冲突回溯（Backtracking）
以及如何通过排他子句（Blocking Clause）严格证明解的唯一性
"""
from typing import Dict, List, Optional, Tuple

Clause = List[int]
CNF = List[Clause]
Assignment = Dict[int, bool]

VAR_NAMES = {1: "s0", 2: "s1", 3: "s2", 4: "s3"}


def simplify(cnf: CNF, var: int, val: bool) -> Optional[CNF]:
    """
    将变量 var 赋值为 val 后化简 CNF 公式：
    - 若某子句包含已为真的文字，该子句已满足，直接剔除
    - 若某子句包含已为假的文字，从该子句中移除假文字
    - 若删完后变成空子句 []，表明出现逻辑矛盾（CONFLICT），返回 None
    """
    true_lit = var if val else -var
    false_lit = -true_lit
    new_cnf: CNF = []

    for clause in cnf:
        if true_lit in clause:
            continue  # 整条子句已经为真，无需再检查
        reduced = [lit for lit in clause if lit != false_lit]
        if not reduced:
            return None  # 空子句 -> 立即冲突！
        new_cnf.append(reduced)
    return new_cnf


def unit_propagate(cnf: CNF, assign: Assignment, trace: List[str]) -> Tuple[Optional[CNF], Assignment]:
    """反复执行单子句传播（BCP）：只要有长度为 1 的子句，就强制满足它"""
    assign = dict(assign)
    while True:
        unit_lits = [cl[0] for cl in cnf if len(cl) == 1]
        if not unit_lits:
            return cnf, assign

        lit = unit_lits[0]
        var, val = abs(lit), (lit > 0)
        trace.append(f"  [单子句传播] 强制 {VAR_NAMES.get(var, f'x{var}')} = {int(val)}")
        assign[var] = val
        cnf = simplify(cnf, var, val)
        if cnf is None:
            trace.append("  [!] 触发空子句冲突（CONFLICT），立即剪枝回溯")
            return None, assign


def dpll(cnf: CNF, assign: Assignment, trace: List[str]) -> Optional[Assignment]:
    """DPLL 核心递归过程"""
    # 第 1 步：持续执行单子句传播
    cnf, assign = unit_propagate(cnf, assign, trace)
    if cnf is None:
        return None  # 发生冲突，当前分支不可满足
    if not cnf:
        return assign  # 子句全部清空，找到满足所有约束的 SAT 模型！

    # 第 2 步：挑选编号最小的未赋值变量做决策分支（先试 False 以便完整观察回溯）
    unassigned = sorted({abs(lit) for cl in cnf for lit in cl})
    var = unassigned[0]

    for val in (False, True):
        trace.append(f"[决策分支] 假设 {VAR_NAMES.get(var, f'x{var}')} = {int(val)}")
        next_cnf = simplify(cnf, var, val)
        if next_cnf is None:
            trace.append("  [!] 直接冲突，切换另一分支")
            continue
        next_assign = dict(assign)
        next_assign[var] = val
        result = dpll(next_cnf, next_assign, trace)
        if result is not None:
            return result

    return None


if __name__ == "__main__":
    # 从 gate_check.c 的 6 条 C 条件等价翻译得到的 8 条 CNF 子句
    gate_cnf: CNF = [
        [1, 2],    # C1a: s0 ∨ s1
        [-1, -2],  # C1b: ¬s0 ∨ ¬s1
        [2, 3],    # C2 : s1 ∨ s2
        [-1, 4],   # C3 : ¬s0 ∨ s3
        [-3, 4],   # C4a: ¬s2 ∨ s3
        [3, -4],   # C4b: s2 ∨ ¬s3
        [-3, 1],   # C5 : ¬s2 ∨ s0
        [-2, 4],   # C6 : ¬s1 ∨ s3
    ]

    trace_log: List[str] = []
    model = dpll(gate_cnf, {}, trace_log)
    print("=== DPLL 求解过程追踪 ===")
    for line in trace_log:
        print(line)

    if model is not None:
        bits = [int(model[i]) for i in (1, 2, 3, 4)]
        print(f"\n[+] 求解结果: SAT! 唯一模型为 s0={bits[0]}, s1={bits[1]}, s2={bits[2]}, s3={bits[3]}")

        # 排他子句（Blocking Clause）：否定当前整组解，检验是否存在第二组解
        blocking_clause = [-i if model[i] else i for i in (1, 2, 3, 4)]
        second_model = dpll(gate_cnf + [blocking_clause], {}, [])
        print(f"[*] 加入排他子句 {blocking_clause} 再次求解: {'SAT' if second_model else 'UNSAT（已严格证明解唯一！）'}")
    else:
        print("\n[-] 求解结果: UNSAT（无解）")
```

### 步骤 4：实测运行输出与二进制真机验证

运行 `python3 dpll_solver.py` 并将解出的比特串输入 `./gate_check`，在本地 Linux x86-64 环境下的真实输出如下：

```text
$ python3 dpll_solver.py
=== DPLL 求解过程追踪 ===
[决策分支] 假设 s0 = 0
  [单子句传播] 强制 s1 = 1
  [单子句传播] 强制 s2 = 0
  [单子句传播] 强制 s3 = 0
  [!] 触发空子句冲突（CONFLICT），立即剪枝回溯
[决策分支] 假设 s0 = 1
  [单子句传播] 强制 s1 = 0
  [单子句传播] 强制 s2 = 1
  [单子句传播] 强制 s3 = 1

[+] 求解结果: SAT! 唯一模型为 s0=1, s1=0, s2=1, s3=1
[*] 加入排他子句 [-1, 2, -3, -4] 再次求解: UNSAT（已严格证明解唯一！）

$ echo "0 1 0 0" | ./gate_check
Enter 4 switch bits (s0 s1 s2 s3, each 0 or 1): [-] Gate Sequence Rejected.
$ echo "1 0 1 1" | ./gate_check
Enter 4 switch bits (s0 s1 s2 s3, each 0 or 1): [+] Gate Sequence Verified! Access Granted.
```

我们可以把刚才 DPLL 的完整推演画成一棵直观的搜索树，感受**仅做 2 次决策猜测就秒杀整个 16 状态空间**的惊人效率：

```text
                       [根节点：未赋值任何变量]
                      /                        \
            决策 s0 = 0                        决策 s0 = 1
                 |                                  |
       (由 C1a 强制 s1 = 1)               (由 C1b 强制 s1 = 0)
                 |                                  |
       (由 C5  强制 s2 = 0)               (由 C2  强制 s2 = 1)
                 |                                  |
       (由 C4b 强制 s3 = 0)               (由 C3  强制 s3 = 1)
                 |                                  |
      [撞击 C6: ¬s1 ∨ s3 = 0]            [全部 8 条子句满足！]
         空子句 [] -> CONFLICT!          SAT 模型: (1, 0, 1, 1)
           立即剪枝回溯！
```

作为通往第 5 课（Z3Py）的桥梁，如果你已经配置好了第 1 课的 `venv-re3201` 环境，同样的问题在 Z3Py 中甚至无需手工转 CNF——Z3 会自动帮你完成逻辑转换与 CDCL 求解：

```python
# gate_z3.py — 与上述 CNF 完全等价的 Z3Py 声明式建模（第 5 课将系统讲解）
from z3 import Bool, Solver, Xor, Or, Implies, sat

s0, s1, s2, s3 = Bool("s0"), Bool("s1"), Bool("s2"), Bool("s3")
solver = Solver()
solver.add(Xor(s0, s1))         # C1: s0 XOR s1 == True
solver.add(Or(s1, s2))          # C2: s1 OR s2 == True
solver.add(Implies(s0, s3))     # C3: s0 -> s3
solver.add(s2 == s3)            # C4: s2 <-> s3
solver.add(Implies(s2, s0))     # C5: s2 -> s0
solver.add(Implies(s1, s3))     # C6: s1 -> s3

if solver.check() == sat:
    print("[+] Z3 SAT 模型:", solver.model())
```

---

## 五、纯布尔 SAT 的工程瓶颈：为什么逆向还需要 SMT（下节预告）

到这里你可能会发现一个非常现实的问题：刚才我们建模的是 4 个单比特布尔开关（`s0..s3`），手转 8 条 CNF 子句既清爽又优雅；可真实的二进制程序里，满屏都是 **32 位 / 64 位整数加减乘除、内存数组索引、有符号大小比较和浮点数运算**！

假如我们硬要用纯布尔 SAT 来表达一条再普通不过的 32 位 C 语句 `uint32_t c = a * b;`：
- 首先要把 `a` 拆成 32 个独立的布尔变量 $a_0 \dots a_{31}$，把 `b` 拆成 $b_0 \dots b_{31}$；
- 然后手工把一个完整的 **32 位硬件乘法器逻辑门电路**（数千个全加器、半加器与进位链）全部展开成成千上万条布尔 CNF 子句——这个过程被称为 **位爆破（Bit-Blasting）**；
- 一旦展开成密密麻麻的纯布尔子句，原本一目了然的高层数学结构（例如线性方程组的消元性质、数组读写公理 `select(store(A, i, v), i) == v`）就彻底丢失了，求解速度会急剧恶化。

正是为了解决这个痛点，学术界与工业界在 SAT 求解器之上引入了**背景理论（Background Theories）**，诞生了下一课（`03 RE3201 02 SAT 02 Theory`）的核心主角——**SMT（Satisfiability Modulo Theories，可满足性模理论）**！你可以先记住一句黄金公式：

> **SMT 求解器（如 Z3） = 高性能 CDCL 布尔 SAT 内核 + 多个专用数学理论求解器（位向量理论、线性整数算术理论、数组理论等）**

> [!WARNING]
> **常见坑点与避坑指南**：
> 1. **翻译 `if (cond) return 0;` 时千万别搞反极性！**：这是新手手工建约束时最高频的失误。在 C 源码里写 `if (s0 && !s3) return 0;` 意味着“满足 `s0 && !s3` 会**失败退出**”；因此我们要走通成功路径，加入求解器的约束必须是它的**逻辑否定** $\neg(s_0 \land \neg s_3) \equiv (\neg s_0 \lor s_3)$，千万不要直接把 `s0 && !s3` 当成正向约束塞进求解器！
> 2. **警惕 C 语言按位运算与逻辑运算在非 0/1 值上的差异**：本课中 `gate_check.c` 显式限制了 `s0..s3 ∈ {0, 1}`，因此 `(s0 ^ s1) == 1` 与布尔异或严格等价。但在真实二进制中，C 语言的布尔真值可以是任意非零字节（如 `0x02` 与 `0x04` 都是真，但按位与 `0x02 & 0x04 == 0` 却是假！）。建模前务必核对反汇编使用的是 `cmp/test`（逻辑真假）还是原始位指令（`and/or/xor`）。
> 3. **求解器返回 `SAT` 只保证“存在至少一组解”，不保证“解唯一”**：如果安全审计或 CTF 校验存在多组可行解，务必像本课步骤 3 那样，通过追加 **排他子句（Blocking Clause）** 迭代检验是否存在其他意料之外的合法输入。

---

> [!TIP]
> **逆向视角衔接**：在真实代码审计与恶意样本逆向中，你常常会遇到成百上千行的混淆控制流（例如由多个状态标志位共同决定的不透明谓词 Opaque Predicates）。只要把这些布尔标志位之间的条件跳转化成 SAT/SMT 约束并做一次 `check()`：
> - 若某条分支约束返回 **`UNSAT`**，说明它是一个永远不会触发的“虚假混淆分支”，可以直接在反编译分析中安心打补丁剔除；
> - 若正反分支同时可满足，则能立刻拿到分别触发两条分支的精确测试用例！

---

## 课后动手小练习

### 练习 1：手工将逆向逻辑条件转换为等价 CNF 与 DIMACS
假设你在反汇编一个权限检查函数时，看到某两个布尔标志位 `p`（编号 `1`）与 `q`（编号 `2`）需要通过以下 3 个独立检查才能进入受保护分支：
1. 若 `p` 为真，则 `q` 必须为假（`if (p && q) return 0;`）；
2. `p` 与 `q` 的取值必须互不相同（`if ((p ^ q) == 0) return 0;`）；
3. `p` 与 `q` 不能同时为假（`if (!p && !q) return 0;`）。

请写出：
- 每条检查对应的**命题逻辑公式**与**等价 CNF 子句**；
- 合并去重后，这 3 条检查合在一起对应的最简 DIMACS CNF 文本，以及所有满足条件的 `(p, q)` 取值。

<details><summary>点击查看参考答案与解析</summary>

1. **逐条转换为命题逻辑与 CNF 子句**：
   - 检查 1（禁止 `p && q`）：$\neg(p \land q) \equiv (\neg p \lor \neg q)$ → DIMACS：`[-1, -2]`
   - 检查 2（要求 `p ^ q == 1`）：$p \oplus q \equiv (p \lor q) \land (\neg p \lor \neg q)$ → DIMACS：`[1, 2]` 与 `[-1, -2]`
   - 检查 3（禁止 `!p && !q`）：$\neg(\neg p \land \neg q) \equiv (p \lor q)$ → DIMACS：`[1, 2]`
2. **合并去重后的最简 DIMACS CNF**：
   你会发现检查 1 和检查 3 的子句已经完全被检查 2（异或）包含！去重后仅需 **2 个变量、2 条子句**：

```text
c 1=p, 2=q
p cnf 2 2
1 2 0
-1 -2 0
```

3. **所有满足条件的模型**：共 2 组解，分别是 **`(p=0, q=1)`** 和 **`(p=1, q=0)`**。

</details>

### 练习 2：手工推演单子句传播（Unit Propagation）与 UNSAT 证明
给定下面这个由 3 个布尔变量（`1 = x1`、`2 = x2`、`3 = x3`）构成的 4 条 CNF 子句集：

```text
C1: [ 1,  2]   (x1 ∨ x2)
C2: [-1,  3]   (¬x1 ∨ x3)
C3: [-2,  3]   (¬x2 ∨ x3)
C4: [-3]       (¬x3)
```

请**不要做任何分支猜测**，仅依靠手工执行 **单子句传播（Unit Propagation）**，一步步推演该公式最终是 `SAT` 还是 `UNSAT`，并指出在哪一步产生了空子句 `[]`。

<details><summary>点击查看参考答案与解析</summary>

该公式为 **`UNSAT`（不可满足）**，且全程无需任何决策分支，单靠单子句传播 3 步就能直接证伪：

1. **初始发现单子句 `C4 = [-3]`**：强制 **`x3 = False (0)`**。
   - 用 `x3 = 0` 化简其余子句：删去假文字 `3`，子句集变为 `C1: [1, 2]`、`C2: [-1]`、`C3: [-2]`。
2. **传播新产生的单子句 `C2 = [-1]`**：强制 **`x1 = False (0)`**。
   - 用 `x1 = 0` 化简剩余子句：从 `C1` 中删去假文字 `1`，子句集变为 `C1: [2]`、`C3: [-2]`。
3. **传播单子句 `C1 = [2]`**：强制 **`x2 = True (1)`**。
   - 用 `x2 = 1` 化简 `C3: [-2]`：删去假文字 `-2` 后，`C3` 变成 **空子句 `[]`**！
4. **结论**：由于未做任何猜测（决策层深为 0）就已经推出矛盾，因此无需回溯，直接严格证明整个公式 **`UNSAT`**！
   - 从逻辑直觉也能印证：`C1` 说“至少一个为真”，`C2` 和 `C3` 说“只要任意一个为真就必推出 `x3` 为真”，而 `C4` 又强行规定 `x3` 必须为假——三者构成死矛盾。

</details>

### 练习 3：使用排他子句（Blocking Clause）枚举多解
回到本课的 `dpll_solver.py`。假如我们把 `gate_check.c` 中最后一条约束 **C6（`[-2, 4]`）** 删掉，剩下的 7 条子句其实存在 **不止一组** 合法开关组合。请修改 `dpll_solver.py`，用 `while` 循环不断追加排他子句来**枚举全部可行解**，写出修改后的核心代码片段并列出全部解。

<details><summary>点击查看参考答案与解析</summary>

将 `dpll_solver.py` 主程序末尾改为以下循环结构（每次求得一组模型 `model` 后，立即把它的逻辑否定写成一条新子句追加到 `current_cnf` 中，直到求解器返回 `None` / `UNSAT`）：

```python
# 移除 C6 ([-2, 4]) 后的 7 条子句
relaxed_cnf = [
    [1, 2], [-1, -2],
    [2, 3],
    [-1, 4],
    [-3, 4], [3, -4],
    [-3, 1],
]

all_models = []
current_cnf = list(relaxed_cnf)

while True:
    m = dpll(current_cnf, {}, [])
    if m is None:
        break  # 已经穷尽所有合法解（UNSAT）
    bits = tuple(int(m[i]) for i in (1, 2, 3, 4))
    all_models.append(bits)
    # 构造排他子句：至少有一个变量必须与当前解取值不同
    blocking = [-i if m[i] else i for i in (1, 2, 3, 4)]
    current_cnf.append(blocking)

print("放宽约束 C6 后的全部可行解:", all_models)
```

实测运行会输出 **2 组完整可行解**：
1. **`(s0=0, s1=1, s2=0, s3=0)`**（对应排他子句 `[1, -2, 3, 4]`）
2. **`(s0=1, s1=0, s2=1, s3=1)`**（对应排他子句 `[-1, 2, -3, -4]`）

第 3 次迭代时返回 `UNSAT`，循环终止。这一技巧正是第 6 课 `Distinct` 与真实逆向中“**检查序列号是否存在隐藏万能钥匙**”的核心方法！

</details>

<!-- NEXT_STEP_NAV_START -->
---

> ⬅️ 上一课：[课程导论：符号执行与自动化逆向全景入门](./01-re3201-01-intro.md) ｜ 📖 [本课目录](./README.md) ｜ ➡️ 下一课：[从 SAT 到 SMT：可满足性模理论与逆向分析中的背景理论](./03-re3201-02-sat-02-theory.md)
