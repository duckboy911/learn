# 互异约束与多解枚举实战：Distinct 与阻塞子句深度解析（OST2 RE3201 — 02 SAT 05 Distinct）

> 📍 **当前位置**：[首页](../../../README.md) › [🧭 通关向导](../../../LEARNING-PATH.md) › [阶段 5](../../README.md) › [方向目录](../README.md) › [5.3.2 符号执行与自动化逆向（Z3 / angr）](./README.md) › 第 6 / 22 课

> | 项目 | 内容 |
> | :--- | :--- |
> | **所属阶段** | [阶段 5：细分方向进阶（6 大方向全深度展开）](../../README.md) |
> | **所属课程** | [5.3.2 OST2 — RE3201: 符号执行与自动化逆向（Z3 / angr）](./README.md)（第 6 / 22 课） |
> | **原视频 / 课程直达** | [YouTube: RE3201 02 SAT 05 Distinct](https://www.youtube.com/watch?v=n9CZJkvNamQ&list=PLUFkSN0XLZ-mNJiNoZJfw2_-83lhwi5rK&index=6) ｜ [OST2 官方课程页](https://ost2.fyi/RE3201) |
> | **时长 / 章节范围** | 2:10（Module 02 SAT 收官课：变量互异谓词 `Distinct`、多解枚举阻塞子句与向 `angr` 符号执行的衔接） |
> | **前置知识** | 第 5 课（Z3Py `BitVec` / `Solver` / `Model` 基础）、布尔逻辑（德摩根定律）、C 语言嵌套循环反汇编识别 |
> | **资料溯源与严谨度标注** | 基于本集原视频元数据（OpenSecurityTraining2 出品、Thaís Moreira Hamasaki 主讲）与对应核心逆向技术原理编写，原样本逐帧细节与偏移请对照原视频；文中的本地教学 C 程序经 Ubuntu 24.04 + GCC 13.3.0 实机编译、反汇编与运行验证，全部解空间与枚举结果均经严格数学与 Python 穷举核验，Z3Py 脚本遵循官方 `z3-solver` 4.x API 规范编写 |

## 本节学习目标

学完本课后，你将能够：

1. 准确区分逆向求解中两种截然不同的“互不相同”需求：**单个模型内的变量两两互异（`Distinct`）**，以及**跨模型的多个合法解枚举（All-SAT 阻塞子句）**。
2. 熟练使用 Z3Py 的 `Distinct()` 谓词建模排列校验、去重循环、数独与 S-Box 映射等约束，理解其与 SMT-LIB2 `(distinct ...)` 的映射关系及相比手写双层不等式循环的工程优势。
3. 在反汇编视图中一眼识别出“元素互异检查”的两类常见机器码指纹（双层比较循环与位图标记法），并将其压缩为一行 Z3Py `Distinct()` 约束。
4. 掌握基于**德摩根定律**的阻塞子句（Blocking Clause）写法，能够安全枚举所有合法输入、用反证法证明解的**全局唯一性**，并彻底避开将 `Or` 误写为 `And` 的经典漏解陷阱。

## 核心英文术语对照表

| 英文术语 | 中文含义 | 本课核心理解 |
| :--- | :--- | :--- |
| **`Distinct`** | 互异谓词 | Z3/SMT-LIB2 内置的高层谓词，断言传入的一组符号表达式取值两两互不相等 |
| **Pairwise Inequality** | 两两不等约束 | 对 $n$ 个变量逐对施加 $x_i \neq x_j$（共 $\binom{n}{2}$ 条），是 `Distinct` 的逻辑语义定义 |
| **Permutation Constraint** | 排列约束 | 将“区间上下界”与 `Distinct` 组合，迫使 $n$ 个变量构成 $\{1, \dots, n\}$ 的一个全排列 |
| **All-SAT (Model Enumeration)** | 全解枚举 / 多模型求解 | 反复求解并排除已发现的模型，从而找出满足约束系统的全部（或前 $K$ 个）合法解 |
| **Blocking Clause** | 阻塞子句 / 排他约束 | 追加到 `Solver` 中、用于禁止求解器再次返回已找到旧模型的逻辑析取子句 `Or(...)` |
| **De Morgan's Law** | 德摩根定律 | $\neg(A \land B) \equiv (\neg A) \lor (\neg B)$，是将“排除完整旧解”转化为 `Or` 阻塞子句的数学依据 |
| **Uniqueness Proof** | 唯一性证明 | 添加首个解的阻塞子句后再次调用 `check()`，若返回 `unsat` 则严格证明原解全局唯一 |
| **Refutation (Proof by Contradiction)** | 反证法 | 在形式化验证中通过假设“存在反例/第二个解”并证明其 `unsat`，反推安全性质成立 |
| **Sort Mismatch** | 类型/位宽不匹配 | 向 `Distinct()` 混传不同 Sort 的变量（如 `BitVec(8)` 与 `BitVec(32)`）引发的 Z3 异常 |
| **Symbolic Execution Bridge** | 符号执行衔接 | 从手工翻译汇编为 Z3Py 约束，迈向下一模块 `angr` 自动从二进制提取路径约束的过渡 |

---

## 一、逆向工程中的两种“不相等”：横向互异 vs 纵向多解

虽然本集原视频仅 2 分 10 秒，却是整个 **Module 02（SAT & SMT）** 承上启下的关键收官一课——尤其是在本课程第 5 模块实战破解经典的 **Binary Bomb（特别是 Phase 6 链表重排关卡）** 时，如果不懂得正确处理“互异”约束，求解器给出的答案会直接引爆炸弹！

在开始写代码之前，请务必先把初学者最容易混淆的两种“不相等”彻底分开：

1. **横向变量互异（单次求解内部 —— 使用 `Distinct`）**：
   你需要让**同一次求解得到的这一组变量**彼此各不相同。例如程序要求用户输入 6 个范围在 `1..6` 的整数且“任何两个数不能重复”（即构成一个全排列），或者要求序列号的 8 个字符各不相同。这时使用的工具就是 **`Distinct(x_0, x_1, ..., x_{n-1})`**。
2. **纵向多解枚举（多次求解之间 —— 使用阻塞子句 Blocking Clause）**：
   SMT 求解器 `s.check()` 默认只负责回答“有没有解”，只要找到**第一个**满足约束的模型就会立刻停手。如果你想问求解器：“除了刚刚找到的这组密码，**还有没有其他不同的合法密码**？”这不属于 `Distinct` 的职责，而是要通过向 `Solver` 追加**阻塞子句**来排除旧模型、循环发起新一轮求解。

下面这张流程图梳理了两种需求在逆向分析脚本中的协同工作流：

```mermaid
flowchart TD
    A["明确逆向约束建模需求"] --> B{"要求同一输入内多个变量互不相同?"}
    B -->|"是"| C["调用 Distinct(vars) 施加横向两两互异约束"]
    B -->|"否"| D["直接添加常规算术与位运算约束"]
    C --> E["调用 Solver.check 求解"]
    D --> E
    E -->|"返回 unsat"| F["当前约束空间已无更多解并结束"]
    E -->|"返回 sat"| G["提取模型并记录当前合法解"]
    G --> H{"是否需要查找其他解或验证唯一性?"}
    H -->|"否"| I["完成求解并送入目标二进制验证"]
    H -->|"是"| J["追加 Or 阻塞子句排除当前解"]
    J --> E
```

---

## 二、深入 `Distinct()` 谓词：语法、底层原理与汇编指纹

### 2.1 数学等价定义与 SMT-LIB2 对应

给定 $n$ 个具有相同类型（Sort）的符号表达式 $x_0, x_1, \dots, x_{n-1}$，`Distinct(x_0, x_1, ..., x_{n-1})` 在逻辑上等价于所有无序变量对的不等式合取：

$$\text{Distinct}(x_0, x_1, \dots, x_{n-1}) \iff \bigwedge_{0 \le i < j < n} (x_i \neq x_j)$$

总计包含 $\binom{n}{2} = \frac{n(n-1)}{2}$ 条两两不等关系。例如对 4 个变量 `a0, a1, a2, a3`，共有 $\binom{4}{2} = 6$ 对不等式；若是 16 个字符的互异校验，手写两两不等会产生 $\binom{16}{2} = 120$ 条独立断言！

为什么我们强烈推荐使用 `Distinct(vars)`，而不是自己写双层 `for` 循环去 `s.add(vars[i] != vars[j])`？

1. **代码极简且零越界风险**：一行 `s.add(Distinct(vars))` 即可替代嵌套循环，绝不会写错 `range(i + 1, n)` 导致漏掉某一对比较。
2. **直通 SMT-LIB2 原生语法**：`Distinct(a0, a1, a2, a3)` 导出到 SMT-LIB2 时直接对应标准断言 **`(distinct a0 a1 a2 a3)`**，语义清晰可读。
3. **触发求解器内部专门优化**：对于高层 `distinct` 谓词，Z3 内部可根据理论背景（如线性整数、位向量或未解释函数）自动启用更紧凑的全局约束编码、同余闭包（Congruence Closure）与鸽巢原理剪枝；当变量数量 $n$ 较大（如 64 字节或 256 字节置换表）时，通常比盲目展开 $O(n^2)$ 条零散 `!=` 断言更节省内存且推理更快。

### 2.2 Z3Py 中的常见调用写法与参数禁忌

在 Z3Py 中，`Distinct` 同时接受**变长位置参数**与**单个列表/序列**两种传参方式：

```python
from z3 import BitVec, Distinct, Int, Solver

# 写法 1：直接传入多个独立符号变量
a, b, c = BitVec("a", 32), BitVec("b", 32), BitVec("c", 32)
c1 = Distinct(a, b, c)

# 写法 2：直接传入 Python 列表（实战中最常用！）
nums = [BitVec(f"n_{i}", 32) for i in range(6)]
c2 = Distinct(nums)

# 写法 3：使用星号解包列表（与写法 2 完全等价）
c3 = Distinct(*nums)

# 写法 4：传入任意复合表达式（不仅限于裸变量，例如要求哈希输出互不碰撞！）
c4 = Distinct(nums[0] ^ 0x11, nums[1] ^ 0x22, nums[2] ^ 0x33)

# 错误示范（不要这样写！）：混用不同位宽或不同 Sort 会立刻抛出 Z3Exception: sort mismatch
# x8 = BitVec("x8", 8)
# x32 = BitVec("x32", 32)
# Distinct(x8, x32)  # 报错！必须先用 ZeroExt(24, x8) 统一位宽后再传入 Distinct
```

> [!TIP]
> **逆向视角衔接：在反汇编中一眼认出 `Distinct` 的两种高频机器码指纹**
> 当你在 IDA Pro / Ghidra 或 `objdump` 中分析未知二进制时，只要看到下面两种模式之一，就可以毫不犹豫地把整段逻辑抽象为一行 **`s.add(Distinct(arr))`**：
> 1. **经典双层比较循环（Nested Pairwise Loop）**：外层索引 `i` 从 `0` 到 `n-2`，内层索引 `j` 从 `i+1` 到 `n-1`，循环体核心就是一组 `mov r8d, [rdi + rdx*4]; cmp r8d, [rdi + rcx*4]; je fail`（因 x86-64 不支持双内存操作数 `cmp`，编译器会先将外层元素载入寄存器再与内层元素比较；OST2 RE3201 第 5 模块的 Binary Bomb Phase 6 正是这种经典结构！）。
> 2. **位图/哈希表判重（Seen Bitmask / Lookup Array）**：用寄存器 `mask = 0`（或栈上 `bool seen[N]` 数组），遍历输入元素 `x` 时先执行 `bt mask, x; jc fail`（测试对应比特位是否已置 1），未置位则 `bts mask, x`（或 `or mask, (1 << x)`）。在数学意义上，这与 `Distinct(arr)` 完全等价！

---

## 三、完整逆向实战：置换门控校验器（预演 Binary Bomb Phase 6 思路）

下面我们在本地编写一个完全无害、贴近 RE3201 后续模块风格的**置换门控校验程序** `perm_gate.c`：它接收 4 个范围在 `1..4` 的整数，先用双层循环强制检查 4 个数两两互异，再验证两条算术与异或方程。我们将真实演示**漏写 `Distinct` 时为什么会被程序无情拒绝**，以及加上 `Distinct` 后如何瞬间命中合法排列。

### 3.1 构建并编译本地教学靶场

新建 `perm_gate.c`：

```c
// 文件名：perm_gate.c
#include <stdint.h>
#include <stdio.h>
#include <stdlib.h>

// 模拟 Binary Bomb Phase 6 风格的置换门控校验
int verify_sequence(const uint32_t a[4]) {
    // 检查 1：每个编号必须落在 [1, 4] 闭区间
    for (int i = 0; i < 4; i++) {
        if (a[i] < 1 || a[i] > 4) {
            printf("[-] 校验失败：编号 %u 超出 [1, 4] 范围\n", a[i]);
            return 0;
        }
    }

    // 检查 2：经典双层循环去重 —— 要求 4 个编号两两互异 (Distinct)
    for (int i = 0; i < 4; i++) {
        for (int j = i + 1; j < 4; j++) {
            if (a[i] == a[j]) {
                printf("[-] 校验失败：存在重复编号 a[%d] == a[%d] == %u\n", i, j, a[i]);
                return 0;
            }
        }
    }

    // 检查 3：核心算术与位运算约束
    if (a[0] * 2 + a[3] != 5) {
        printf("[-] 校验失败：方程 1 未满足\n");
        return 0;
    }
    if (((a[0] ^ a[3]) + a[1] + a[2]) != 8) {
        printf("[-] 校验失败：方程 2 未满足\n");
        return 0;
    }

    return 1;
}

int main(int argc, char **argv) {
    if (argc != 5) {
        printf("Usage: %s <a0> <a1> <a2> <a3>\n", argv[0]);
        return 1;
    }
    uint32_t a[4];
    for (int i = 0; i < 4; i++) {
        a[i] = (uint32_t)strtoul(argv[i + 1], NULL, 10);
    }
    if (verify_sequence(a)) {
        printf("[+] Gate unlocked! Valid permutation: [%u, %u, %u, %u]\n",
               a[0], a[1], a[2], a[3]);
        return 0;
    }
    return 1;
}
```

使用 GCC 编译并用 `objdump -d -M intel` 查看 `verify_sequence` 的真实机器码：

```bash
gcc -O1 -fno-omit-frame-pointer -o perm_gate perm_gate.c
objdump -d -M intel perm_gate | sed -n '/<verify_sequence>:/,/^$/p'
```

实测提取的核心汇编指令如下（Ubuntu 24.04 + GCC 13.3.0 `-O1`）：

```nasm
00000000000011a9 <verify_sequence>:
    ; --- 检查 1：区间 [1, 4] 无符号优化判定 ---
    11b8: mov    edx, DWORD PTR [rax]       ; 读取 a[i]
    11ba: lea    ecx, [rdx-0x1]             ; ecx = a[i] - 1
    11bd: cmp    ecx, 0x3                   ; 无符号比较 (a[i] - 1) > 3
    11c0: ja     11f5                       ; 超出 [1, 4] 则报错返回

    ; --- 检查 2：Distinct 的经典双层嵌套循环指纹！ ---
    11cb: mov    edx, 0x0                   ; 外层索引 i = 0
    11d0: cmp    rdx, 0x3                   ; i == 3 时结束外层循环，跳去方程检查
    11d4: je     122f
    11d6: mov    r8d, DWORD PTR [rdi+rdx*4] ; r8d = a[i]
    11da: lea    rax, [rdx+0x1]             ; j 起始值 = i + 1
    11de: mov    rcx, rax                   ; 内层索引 j = i + 1
    11e1: cmp    r8d, DWORD PTR [rdi+rcx*4] ; 比较 a[i] 与 a[j]
    11e5: je     1212                       ; 一旦相等，立即跳去“存在重复编号”失败分支！
    11e7: add    rcx, 0x1                   ; j++
    11eb: cmp    ecx, 0x3                   ; j <= 3 继续内层循环
    11ee: jle    11e1
    11f0: mov    rdx, rax                   ; i = i + 1
    11f3: jmp    11d0

    ; --- 检查 3：核心方程 ---
    122f: mov    eax, DWORD PTR [rdi]       ; eax = a[0]
    1231: mov    ecx, DWORD PTR [rdi+0xc]   ; ecx = a[3]
    1234: lea    edx, [rcx+rax*2]           ; edx = a[0] * 2 + a[3]
    1237: cmp    edx, 0x5                   ; 检查 a[0] * 2 + a[3] == 5
    123a: jne    1263
    123c: mov    edx, DWORD PTR [rdi+0x8]   ; edx = a[2]
    123f: add    edx, DWORD PTR [rdi+0x4]   ; edx = a[1] + a[2]
    1242: xor    eax, ecx                   ; eax = a[0] ^ a[3]
    1244: add    edx, eax                   ; edx = (a[0] ^ a[3]) + a[1] + a[2]
    1246: mov    eax, 0x1                   ; 预置校验通过返回值 1
    124b: cmp    edx, 0x8                   ; 检查结果是否等于 8
    124e: je     122d                       ; 全部通过，返回 1
```

### 3.2 对比实验：漏写 `Distinct` 的惨痛后果

如果逆向分析时不小心漏掉了 `11cb ~ 11f3` 这段双层循环，只把范围检查和最后两条方程翻译给 Z3Py，整个 `[1, 4]^4` 解空间内竟然有多达 **7 组解**满足方程：
- **5 组含重复数字的非法捷径解**：`(1, 3, 3, 3)`、`(2, 1, 4, 1)`、`(2, 2, 3, 1)`、`(2, 3, 2, 1)`、`(2, 4, 1, 1)`；
- **仅 2 组合法全排列解**：**`(1, 2, 4, 3)`** 与 **`(1, 4, 2, 3)`**！

把求解器未加 `Distinct` 时极易吐出的重复解喂给本地编译好的 `./perm_gate`，结果直接碰壁：

```bash
./perm_gate 1 3 3 3
./perm_gate 2 1 4 1
```

本地实测输出：

```text
[-] 校验失败：存在重复编号 a[1] == a[2] == 3
[-] 校验失败：存在重复编号 a[1] == a[3] == 1
```

只要在脚本里补上 **`s.add(Distinct(a))`**，上述 5 个非法捷径解瞬间被全部剪除，求解器只会返回真正能通关的合法排列！

---

## 四、进阶必备：阻塞子句（Blocking Clauses）多解枚举与唯一性证明

加上 `Distinct(a)` 之后，求解器给了我们第一组解（比如 `[1, 2, 4, 3]`）。但在真实的二进制审计、CTF 逆向或密码学碰撞分析中，我们经常需要追问两个更深层的问题：
1. **还有没有第二组、第三组合法输入？**（例如检查某授权算法是否存在非预期的等价“万能序列号”或隐藏后门输入）
2. **如何从数学上严格证明某个解是全局唯一的？**

### 4.1 阻塞子句的数学本质：为什么必须是 `Or` 而绝不能是 `And`

假设第一轮 `s.check() == sat` 返回了模型 $M_1 = (v_0, v_1, v_2, v_3) = (1, 2, 4, 3)$。这个模型对应的合取命题是：

$$M_1 \equiv (a_0 = 1) \land (a_1 = 2) \land (a_2 = 4) \land (a_3 = 3)$$

为了让求解器在下一轮**仅仅排除 $M_1$ 这一个解**、而不误伤任何其他合法解，我们需要向 `Solver` 添加它的**逻辑否定** $\neg M_1$。根据**德摩根定律（De Morgan's Law）**：

```text
  需要排除旧解 M1:   NOT( (a0 == 1) AND (a1 == 2) AND (a2 == 4) AND (a3 == 3) )
                             │
                             ▼  应用德摩根定律：NOT(A AND B) <==> (NOT A) OR (NOT B)
  正确阻塞子句:      (a0 != 1)  OR  (a1 != 2)  OR  (a2 != 4)  OR  (a3 != 3)
                     ── 只要 4 个变量中“至少有 1 个”与旧解不同，就属于新解！ ──
```

对比一下如果误写成 **`And(a0 != 1, a1 != 2, a2 != 4, a3 != 3)`** 会发生什么灾难：
- `And` 强迫新解的**每一个位置**都不能与旧解重合！
- 在我们的 `perm_gate` 程序中，两个合法排列 **`[1, 2, 4, 3]`** 与 **`[1, 4, 2, 3]`** 在下标 0 与下标 3 上恰好共享了 `a[0] == 1` 和 `a[3] == 3`！
- 如果你用 `And` 排除 `[1, 2, 4, 3]`，约束 `a[0] != 1` 会直接把 `[1, 4, 2, 3]` 也一并封杀，让求解器提前返回 `unsat`，使你误以为程序只有一个合法解！

### 4.2 完整 Z3Py 实战脚本：对比 `Distinct`、正确全解枚举与 `And` 坑点

```python
# 文件名：solve_perm_gate.py
from z3 import And, BitVec, Distinct, Or, Solver, UGE, ULE, sat

def build_base_solver(use_distinct: bool = True):
    """构建 perm_gate 的基础约束求解器"""
    # 使用 32 位位向量精确对应 C 源码中的 uint32_t a[4]
    a = [BitVec(f"a_{i}", 32) for i in range(4)]
    s = Solver()

    # 检查 1：无符号范围 [1, 4]
    for x in a:
        s.add(UGE(x, 1), ULE(x, 4))

    # 检查 2：是否启用 Distinct 两两互异约束（对应反汇编 11cb~11f3 双层循环）
    if use_distinct:
        s.add(Distinct(a))

    # 检查 3：核心方程（对应反汇编 122f~124e）
    s.add(a[0] * 2 + a[3] == 5)
    s.add(((a[0] ^ a[3]) + a[1] + a[2]) == 8)
    return s, a


def enumerate_all_solutions(s, target_vars, use_buggy_and: bool = False, max_solutions: int = 100):
    """
    安全地枚举全部合法解（All-SAT）：
    - 使用 push/pop 保护原始 Solver 状态不被阻塞子句污染
    - 设置 max_solutions 上限防止超大解空间导致死循环
    """
    solutions = []
    s.push()
    try:
        while len(solutions) < max_solutions and s.check() == sat:
            m = s.model()
            # 安全提取当前模型的具体数值元组
            vals = [m.eval(v, model_completion=True).as_long() for v in target_vars]
            solutions.append(tuple(vals))

            # 构造阻塞子句排除当前解
            diffs = [v != val for v, val in zip(target_vars, vals)]
            if use_buggy_and:
                # 反面教材：误用 And 会漏掉与旧解共享任意坐标的合法解！
                s.add(And(diffs))
            else:
                # 正确做法：使用 Or（德摩根定律），只要至少一个变量不同即为新解
                s.add(Or(diffs))
    finally:
        s.pop()
    return solutions


if __name__ == "__main__":
    # 对比 1：漏写 Distinct 时的解空间（包含 5 个会被二进制拒绝的重复解）
    s_no_dist, a1 = build_base_solver(use_distinct=False)
    sols_no_dist = sorted(enumerate_all_solutions(s_no_dist, a1))
    print(f"[1] 不加 Distinct 共找到 {len(sols_no_dist)} 组解:")
    print("   ", sols_no_dist)

    # 对比 2：启用 Distinct + 正确 Or 阻塞子句（精准找出全部 2 组合法排列）
    s_dist, a2 = build_base_solver(use_distinct=True)
    sols_valid = sorted(enumerate_all_solutions(s_dist, a2, use_buggy_and=False))
    print(f"\n[2] 启用 Distinct + 正确 Or 阻塞子句，共找到 {len(sols_valid)} 组合法解:")
    for sol in sols_valid:
        print(f"    合法排列: {list(sol)}")

    # 对比 3：反面教材 —— 误用 And 阻塞子句，会漏掉共享 a0/a3 的第 2 组合法解！
    sols_buggy = enumerate_all_solutions(s_dist, a2, use_buggy_and=True)
    print(f"\n[3] 误用 And 阻塞子句仅找到 {len(sols_buggy)} 组解（严重漏解！）:")
    print("   ", sols_buggy)
```

脚本运行后的确定数学输出如下（第 3 项具体先命中哪一组取决于求解器分支顺序，但必然只停在 1 组解就过早返回 `unsat`）：

```text
[1] 不加 Distinct 共找到 7 组解:
    [(1, 2, 4, 3), (1, 3, 3, 3), (1, 4, 2, 3), (2, 1, 4, 1), (2, 2, 3, 1), (2, 3, 2, 1), (2, 4, 1, 1)]

[2] 启用 Distinct + 正确 Or 阻塞子句，共找到 2 组合法解:
    合法排列: [1, 2, 4, 3]
    合法排列: [1, 4, 2, 3]

[3] 误用 And 阻塞子句仅找到 1 组解（严重漏解！）:
    [(1, 2, 4, 3)]
```

将枚举出的全部 2 组合法排列送入本地编译的 `./perm_gate` 逐一实测：

```bash
./perm_gate 1 2 4 3
./perm_gate 1 4 2 3
```

本地实测输出：

```text
[+] Gate unlocked! Valid permutation: [1, 2, 4, 3]
[+] Gate unlocked! Valid permutation: [1, 4, 2, 3]
```

> [!WARNING]
> **All-SAT 多解枚举的两大工程红线**
> 1. **阻塞子句永远是 `Or([v != val ...])`，绝不能写成 `And(...)`**：只要多个合法解在哪怕一个字段上取值相同，`And` 就会把它错误剪掉，让你得出虚假的“唯一解”或“无碰撞”安全结论。
> 2. **永远为 All-SAT 循环设置上限 `max_solutions`（并只对关心的目标变量生成阻塞子句）**：如果你的脚本里存在一个未受约束的 32 位自由变量 `unused`，或者方程本身欠定（例如存在 $2^{24}$ 组合法输入），不设上限的 `while s.check() == sat:` 循环会持续消耗内存并卡死数小时！在安全验证中，若只关心“解是否唯一”，只需要跑**最多 2 次 `check()`**（找第 1 个解 → 加阻塞子句 → 若第 2 次 `unsat` 则证明唯一，若 `sat` 则已找到反例，立即停止）。

### 4.3 Module 02 收官小结：从手写 Z3Py 迈向 `angr` 自动化符号执行

至此，我们已经完整走完了 **Module 02（SAT & SMT 约束求解）** 的全部基础链条：从约束满足思想 → SMT 理论 → SMT-LIB2 文本语法 → Z3Py 脚本建模（`BitVec` / `LShR` / `Concat`）→ `Distinct` 互异谓词与阻塞子句多解枚举。

> [!TIP]
> **承上启下：为什么下一课我们要从手写 Z3Py 跨入 `angr` 符号执行？**
> 回顾第 5 课与第 6 课，你会发现 Z3Py 求解本身只花了毫秒级时间，真正耗时耗力的是**人工阅读 `objdump` 反汇编、把每条指令和循环手工翻译成 Python 约束**。如果目标二进制有 5000 行经过混淆的机器码，纯手工翻译 Z3Py 约束显然不现实。从下一课 **`07 RE3201 03 angr 01 AST`** 开始，我们将进入自动化二进制符号执行框架 **`angr`**：它能自动加载 ELF/PE、将机器码提升为 VEX IR、利用底层基于 Z3 的 **Claripy AST** 自动收集每条执行路径上的约束条件并交由 Z3 求解——而你在 Module 02 打下的 `BitVec`、`LShR`、`Distinct` 与阻塞子句基本功，正是日后驾驭 `angr`、手写 Hook 和解开 Binary Bomb 全部关卡的核心内功！

---

## 课后动手小练习

### 练习 1：4 位密码锁约束建模与 `Distinct` 过滤效果验算

某嵌入式设备采用如下 4 位十进制数字 PIN 校验规则（每位数字 `d[0]..d[3]` 均满足 `0 <= d[i] <= 9`）：
1. 4 位数字之和等于 `10`；
2. 最后一位 `d[3]` 等于第一位 `d[0]` 的 2 倍，且 `d[0] >= 1`；
3. 第二位严格大于第三位（`d[1] > d[2]`）；
4. 设备额外要求 **4 位数字必须两两互不相同**。

请写出对应的 Z3Py 脚本，并分别求出：**不加 `Distinct`** 时有多少组解，以及**加上 `Distinct(d)`** 后剩下哪几组合法 PIN？

<details><summary>点击查看参考答案与解析</summary>

1. **Z3Py 全解枚举脚本**：

```python
from z3 import Distinct, Int, Or, Solver, sat

def solve_pin(use_distinct: bool):
    d = [Int(f"d_{i}") for i in range(4)]
    s = Solver()
    for x in d:
        s.add(x >= 0, x <= 9)
    s.add(d[0] >= 1)
    s.add(d[0] + d[1] + d[2] + d[3] == 10)
    s.add(d[3] == 2 * d[0])
    s.add(d[1] > d[2])
    if use_distinct:
        s.add(Distinct(d))

    res = []
    while s.check() == sat:
        m = s.model()
        vals = tuple(m[x].as_long() for x in d)
        res.append(vals)
        s.add(Or([x != v for x, v in zip(d, vals)]))
    return sorted(res)

print("无 Distinct:", solve_pin(False))
print("有 Distinct:", solve_pin(True))
```

2. **精确解空间对比**：
   - **不加 `Distinct` 共 7 组解**：`(1, 4, 3, 2)`、`(1, 5, 2, 2)`、`(1, 6, 1, 2)`、`(1, 7, 0, 2)`、`(2, 3, 1, 4)`、`(2, 4, 0, 4)`、`(3, 1, 0, 6)`；
   - **加上 `Distinct(d)` 过滤掉 3 组含重复数字的非法解**（`(1, 5, 2, 2)` 重复 `2`、`(1, 6, 1, 2)` 重复 `1`、`(2, 4, 0, 4)` 重复 `4`），最终恰好剩下 **4 组合法 PIN**：
     - **`(1, 4, 3, 2)`**
     - **`(1, 7, 0, 2)`**
     - **`(2, 3, 1, 4)`**
     - **`(3, 1, 0, 6)`**

</details>

### 练习 2：剖析阻塞子句误用 `And` 的极简反例

考虑 3 个取值只能为 `0` 或 `1` 的整数变量 `x, y, z`，满足唯一约束 `x + y + z == 2`。
1. 肉眼即可看出该方程有几组解？分别是什么？
2. 假设 Z3 第一轮返回了 `(x=1, y=1, z=0)`。如果程序员手误添加了阻塞子句 `s.add(And(x != 1, y != 1, z != 0))`，下一轮 `s.check()` 会返回什么？为什么？

<details><summary>点击查看参考答案与解析</summary>

1. **真实解空间（共 3 组解）**：
   - `(1, 1, 0)`
   - `(1, 0, 1)`
   - `(0, 1, 1)`
2. **误用 `And` 的后果**：
   - 添加 `And(x != 1, y != 1, z != 0)` 后，结合 `x, y, z ∈ {0, 1}`，唯一允许的取值组合被硬生生锁死为 `(x=0, y=0, z=1)`；
   - 但 `0 + 0 + 1 = 1 != 2`，无法满足原方程，因此求解器在第二轮直接返回 **`unsat`**！
   - 原本的 3 组解一口气漏掉了 2 组（`(1, 0, 1)` 与 `(0, 1, 1)`），原因正是另外两组解各自与 `(1, 1, 0)` 共享了一个取值为 `1` 的坐标。改为正确的德摩根阻塞子句 **`Or(x != 1, y != 1, z != 0)`** 即可完整枚举出全部 3 组解。

</details>

### 练习 3：编写可复用的“全局唯一解验证器”函数

在蓝队审计加密密钥恢复或校验函数抗碰撞性时，常常需要判断某个解是否全局唯一，同时不能破坏外部传入的 `Solver` 对象状态。请编写一个 Python 函数 `check_uniqueness(solver, target_vars)`，利用 `push()` / `pop()` 和 `Or` 阻塞子句，返回以下三种状态之一：
- 无解：`("unsat", None)`
- 严格唯一解：`("unique", first_solution)`
- 存在多解：`("multiple", (first_solution, second_solution))`

<details><summary>点击查看参考答案与解析</summary>

```python
from z3 import Or, sat

def check_uniqueness(solver, target_vars):
    """
    利用反证法 + 阻塞子句 + push/pop 无损验证目标变量的解是否全局唯一
    """
    solver.push()
    try:
        # 1. 尝试寻找第 1 个解
        if solver.check() != sat:
            return ("unsat", None)

        m1 = solver.model()
        sol1 = tuple(m1.eval(v, model_completion=True).as_long() for v in target_vars)

        # 2. 追加阻塞子句：假设“存在与 sol1 不同的第 2 个解”
        solver.add(Or([v != val for v, val in zip(target_vars, sol1)]))

        # 3. 若追加后变成 unsat，则反证成功：sol1 全局唯一！
        if solver.check() != sat:
            return ("unique", sol1)

        # 4. 否则提取第 2 个解作为“非唯一”的构造性反例
        m2 = solver.model()
        sol2 = tuple(m2.eval(v, model_completion=True).as_long() for v in target_vars)
        return ("multiple", (sol1, sol2))
    finally:
        # 无论中途如何返回，均弹栈清理阻塞子句，不污染调用者的 Solver
        solver.pop()
```

该函数在验证唯一性时最多只调用两次 `solver.check()`，完全不会陷入大解空间的死循环，是逆向与形式化审计脚本中的高频标准组件。

</details>

<!-- NEXT_STEP_NAV_START -->
---

> ⬅️ 上一课：[使用 Z3Py 编写自动化约束求解脚本](./05-re3201-02-sat-04-z3py.md) ｜ 📖 [本课目录](./README.md) ｜ ➡️ 下一课：[从抽象语法树到符号表达式：理解 angr 与 Claripy 的 AST 机制](./07-re3201-03-angr-01-ast.md)
