# 第 10 课：函数调用、调用约定与寄存器现场保护（ARM Assembly: Lesson 10 - Function Calls）

> 📍 **当前位置**：[首页](../../README.md) › [🧭 通关向导](../../LEARNING-PATH.md) › [阶段 2](../README.md) › [2.2 ARM 汇编入门（移动端/嵌入式选修）](./README.md) › 第 10 / 11 课

> | 项目 | 内容 |
> | :--- | :--- |
> | **所属阶段** | [阶段 2：汇编入门（x86-64 主线 & ARM 选修）](../README.md) |
> | **所属课程** | [2.2 ARM 汇编选修 — LaurieWired Practical ARM Assembly](./README.md)（第 10 / 11 课） |
> | **原视频 / 课程直达链接** | [ARM Assembly: Lesson 10 (Function Calls) — LaurieWired](https://www.youtube.com/watch?v=pnnOL7kfkz0&list=PLn_It163He32Ujm-l_czgEBhbJjOUgFhg&index=10) |
> | **时长 / 章节范围** | `14:39`（涵盖 Example C code、ARM Calling Conventions、Return Values、Method Invocation、Branching out of Function、Saving Register State、The Stack、Stepping through the Disassembly、Recap 共 10 个小节） |
> | **前置知识** | 第 1–9 课（ARM 寄存器组 `R0–R15`、`MOV`/`ADD`、标签与无条件跳转 `B`、`while` 循环）；阶段 1 C 语言函数调用基础 |
> | **资料溯源与严谨度标注** | 基于本集原视频元数据（标题、简介、精确章节时间戳与 CPULator 链接）及 ARMv7-A 体系结构参考手册、AAPCS（ARM Architecture Procedure Call Standard）编写，采用等价可直接在 [CPULator ARMv7 模拟器](https://cpulator.01xz.net/?sys=arm) 运行与单步验证的教学示例展开原理剖析；原样本逐帧细节与偏移请对照原视频。 |

**本课涵盖的原视频精确时间戳导航：**

- [`00:00`](https://www.youtube.com/watch?v=pnnOL7kfkz0&t=0s) — `Intro`（课程导入：如何在汇编中调用与返回函数）
- [`00:57`](https://www.youtube.com/watch?v=pnnOL7kfkz0&t=57s) — `Example C code`（C 语言函数调用示例剖析）
- [`01:47`](https://www.youtube.com/watch?v=pnnOL7kfkz0&t=107s) — `ARM Calling Conventions`（ARM 调用约定与参数寄存器分工）
- [`03:12`](https://www.youtube.com/watch?v=pnnOL7kfkz0&t=192s) — `Return Values`（函数返回值的传递规范）
- [`03:47`](https://www.youtube.com/watch?v=pnnOL7kfkz0&t=227s) — `Method Invocation`（使用 `BL` 发起带链接的函数跳转）
- [`05:15`](https://www.youtube.com/watch?v=pnnOL7kfkz0&t=315s) — `Branching out of Function`（使用 `BX LR` 返回调用点）
- [`06:12`](https://www.youtube.com/watch?v=pnnOL7kfkz0&t=372s) — `Saving Register State`（保护调用者寄存器现场的必要性）
- [`07:10`](https://www.youtube.com/watch?v=pnnOL7kfkz0&t=430s) — `The Stack`（利用满递减栈 `SP` 与 `PUSH`/`POP` 保存现场）
- [`09:57`](https://www.youtube.com/watch?v=pnnOL7kfkz0&t=597s) — `Stepping through the Disassembly`（反汇编逐指令单步追踪）
- [`13:43`](https://www.youtube.com/watch?v=pnnOL7kfkz0&t=823s) — `Recap`（全课核心复盘）

---

## 本节学习目标

完成本课学习与 CPULator 单步实战后，你应当能够做到：

1. **熟练掌握 32 位 ARM 调用约定（AAPCS）**：准确说出参数寄存器（`R0–R3`）、返回值寄存器（`R0` / `R1`）、调用者保存寄存器（`R0–R3, R12`）与被调用者保存寄存器（`R4–R11`）的职责分工，并能与 AArch64、x86-64（System V Linux 与 Windows x64）进行对比。
2. **深刻理解 `BL` 与 `BX LR` 的硬件行为**：解释 `BL` 如何自动把返回地址存入链接寄存器 `LR (R14)`，以及为何返回时推荐 `BX LR`（支持 ARM / Thumb-2 指令集状态切换）。
3. **理解函数现场保护与栈（The Stack）的刚性需求**：清晰辨别**叶子函数（Leaf Function）**与**非叶子函数（Non-Leaf Function）**，阐明嵌套调用时为何必须用 `PUSH {R4, LR}` 保存 `LR` 与非易失寄存器。
4. **看懂 ARMv7 满递减栈（Full Descending Stack）的内存布局**：能够手工推演 `PUSH` / `POP`（及其底层等价指令 `STMDB` / `LDMIA`）执行前后 `SP (R13)` 与栈内存地址的精确变化。
5. **在反汇编工具中秒识 ARM 函数结构**：能在 Ghidra、IDA Pro 或 CPULator 中一眼识别函数序言（Prologue）、函数尾声（Epilogue）、参数传递与函数调用点，为 Android `.so` 与嵌入式 ARM 固件逆向打下核心基石。

---

## 核心英文术语对照表

| 英文术语 | 中文含义 | 本课核心理解 |
| :--- | :--- | :--- |
| **Calling Convention (AAPCS)** | 调用约定（ARM 过程调用标准） | 调用者与被调用者之间关于传参、返回值和寄存器保存职责的二进制契约（ABI） |
| **Caller / Callee** | 调用者 / 被调用者 | 发起 `BL` 的函数是 Caller，被跳转进去执行的子函数是 Callee |
| **Argument Registers (`R0–R3`)** | 参数寄存器 | ARMv7 约定前 4 个整数/指针参数依次放入 `R0, R1, R2, R3`，第 5 个起压入栈 |
| **Return Value Register (`R0`)** | 返回值寄存器 | 函数返回前将 32 位计算结果存入 `R0`（64 位结果存入 `R0` 与 `R1`） |
| **Branch with Link (`BL`)** | 带链接跳转指令 | 一条指令完成两件事：将下条指令地址写入 `LR`，再把目标函数地址写入 `PC` |
| **Link Register (`LR` / `R14`)** | 链接寄存器 | 专门用来暂存函数调用返回地址（Return Address）的特殊寄存器 |
| **Branch and Exchange (`BX`)** | 分支并切换状态指令 | 跳转到目标寄存器地址（常为 `BX LR`），并根据最低位 Bit 0 决定进入 ARM 或 Thumb 状态 |
| **Stack Pointer (`SP` / `R13`)** | 栈指针寄存器 | 始终指向当前栈顶有效数据；ARMv7 采用向低地址增长的满递减栈 |
| **Full Descending Stack** | 满递减栈 | 压栈时 `SP` 先减小再写入数据，弹栈时先读出数据再增大 `SP` |
| **Caller-Saved (Scratch) Registers** | 调用者保存（易失）寄存器 | `R0–R3, R12`：被调用函数可自由修改它们，不承诺恢复原值 |
| **Callee-Saved (Preserved) Registers** | 被调用者保存（非易失）寄存器 | `R4–R11`：被调用函数若要借用，必须先压栈保存并在返回前原样恢复 |
| **Leaf / Non-Leaf Function** | 叶子函数 / 非叶子函数 | 不再调用其他子函数的叫叶子函数（通常不必压栈 `LR`）；内部再次执行 `BL` 的叫非叶子函数（必须保存 `LR`） |
| **Prologue / Epilogue** | 函数序言 / 函数尾声 | 函数入口保存现场（如 `PUSH {R4, LR}`）与出口恢复现场并返回（如 `POP {R4, PC}`）的固定模板 |

---

## 一、从 C 函数到汇编思维：调用一个函数究竟需要解决什么问题？（`Example C code`，00:57）

在上一课（第 9 课）里，我们已经学会用无条件跳转 `B label` 在同一段代码里跳来跳去。但如果你试着用普通 `B` 指令去实现“函数”，马上就会撞上一堵死墙：

假设程序里有三处不同位置（`0x10`、`0x40`、`0x80`）都需要调用同一个 `add_two` 函数。如果用 `B add_two` 跳进去，`add_two` 执行完后怎么知道自己该跳回 `0x14`、`0x44` 还是 `0x84`？普通的 `B` 指令只改 `PC`，**根本不记录“来时的路”**！

除此之外，让我们看一段等价的 C 语言教学代码，它不仅演示了一次函数调用，还包含一次**嵌套调用**与**调用后复用原参数**的真实工程场景：

```c
// 叶子函数：只做加法并返回，内部不调用其他函数
int add_two(int x, int y) {
    return x + y;
}

// 非叶子函数：内部再次调用 add_two，并且调用后还要继续使用原来的参数 a！
int calc_expr(int a, int b) {
    int sum = add_two(a, b);   // 发起嵌套调用，返回值会覆盖寄存器 R0
    return sum + a;            // 需要把原始的 a 加回来！(5 + 7) + 5 = 17
}

int main(void) {
    int guard = 99;            // 调用者持有的重要局部变量，函数调用后绝不能被破坏
    int ans = calc_expr(5, 7); // 传入参数 (5, 7)，接收返回值 17
    return ans;                // 此时 ans == 17，guard 依然保持 99
}
```

请顺着这段 C 代码，思考 CPU 在硬件层面必须解决的 **4 个核心工程问题**：

1. **参数怎么传？** `main` 把 `5` 和 `7` 放在哪儿，`calc_expr` 和 `add_two` 才能默契地拿到？
2. **怎么跳进去又能精准回来？** 跳进函数前，必须把“返回地址”记下来；嵌套调用时，新的返回地址不能把旧的返回地址冲掉！
3. **返回值怎么交回去？** `add_two` 算出的 `12` 和 `calc_expr` 算出的 `17` 放在哪儿交还给上一层？
4. **寄存器撞车了怎么办？** CPU 只有有限的 `R0–R12` 通用寄存器——`main` 的 `guard = 99` 占着寄存器，`calc_expr` 也想借寄存器备份原始参数 `a = 5`，大家共用一套物理寄存器，怎么防止互相踩踏数据？

为了解决这 4 个问题，ARM 官方制定了一套所有编译器、操作系统和汇编程序员共同遵守的“交通法规”——**ARM 调用约定（AAPCS）**。

---

## 二、ARM 调用约定与返回值规范（`ARM Calling Conventions` & `Return Values`，01:47–03:12）

在 32 位 ARMv7 体系结构（Linux `armeabi-v7a`、Android NDK 32 位库、绝大多数 32 位嵌入式裸机固件）中，标准调用约定称为 **AAPCS（ARM Architecture Procedure Call Standard）**。它把 16 个核心寄存器（`R0–R15`）的权责划分得清清楚楚：

### 1. ARMv7 寄存器分工全表（AAPCS）

| 寄存器 | 别名 | 角色定位 | 保存责任归属 | 核心使用说明 |
| :---: | :---: | :--- | :---: | :--- |
| **`R0`** | `a1` | 第 1 参数 / **返回值** | Caller-saved（易失） | 传第 1 个参数；函数返回前把 32 位结果写入 `R0` |
| **`R1`** | `a2` | 第 2 参数 / 64 位返回值高 32 位 | Caller-saved（易失） | 传第 2 个参数；返回 `long long`/`double` 时存高 32 位 |
| **`R2`** | `a3` | 第 3 参数 | Caller-saved（易失） | 传第 3 个参数，也可在函数内自由当临时变量 |
| **`R3`** | `a4` | 第 4 参数 | Caller-saved（易失） | 传第 4 个参数；**第 5 个及以后参数通过栈传递** |
| **`R4–R11`** | `v1–v8` | 局部变量寄存器（注：`R11` 常作 `FP` 帧指针，`R7` 在 Linux 下作系统调用号） | **Callee-saved（非易失）** | 被调用者若修改它们，**必须在入口压栈保存，出口原样恢复** |
| **`R12`** | `IP` | 过程内临时寄存器（Intra-Procedure Scratch） | Caller-saved（易失） | 链接器跳板（PLT/Veneer）临时使用，调用后不可信 |
| **`R13`** | **`SP`** | **栈指针（Stack Pointer）** | **Callee-saved（必须配平）** | 指向当前满递减栈栈顶；函数返回时 `SP` 必须回到进入时的值 |
| **`R14`** | **`LR`** | **链接寄存器（Link Register）** | 非叶子函数需自行压栈 | `BL` 执行时自动保存返回地址；子函数若再执行 `BL` 必须先保存它 |
| **`R15`** | **`PC`** | **程序计数器（Program Counter）** | 硬件控制 | 指向当前执行流；向 `PC` 写入目标地址即可实现跳转或返回 |

### 2. 跨架构调用约定黄金速查表（逆向必备总图）

本阶段你同时在学 **x86-64（Windows x64 & Linux System V）** 和 **ARM**。把四大主流 ABI 放在一张表里横向对比，以后无论在 Ghidra 里打开 Windows `.exe`、Linux ELF 还是 Android `.so`，你都能在 1 秒内看穿函数参数藏在哪几个寄存器里：

| 架构 / ABI 标准 | 整数/指针传参寄存器顺序 | 超出寄存器数量的参数 | 返回值寄存器 | 返回地址保存位置 | 典型逆向目标 |
| :--- | :--- | :--- | :---: | :--- | :--- |
| **ARMv7 (32 位 AAPCS)** | `R0, R1, R2, R3`（前 4 个） | 栈（Stack） | `R0`（64 位用 `R0:R1`） | **`LR` (`R14`) 寄存器** | Android `armeabi-v7a` `.so`、32 位路由器/摄像头固件 |
| **AArch64 (64 位 AAPCS64)** | `X0–X7`（前 8 个） | 栈（Stack） | `X0`（128 位用 `X0:X1`） | **`X30` (`LR`) 寄存器** | 现代 Android `arm64-v8a` `.so`、iOS、Apple Silicon |
| **x86-64 System V (Linux/macOS)** | `RDI, RSI, RDX, RCX, R8, R9`（前 6 个） | 栈（Stack） | `RAX`（128 位用 `RAX:RDX`） | 硬件 `CALL` 自动压入栈顶 | Linux x86-64 ELF、CTF Pwn 题 |
| **Windows x64 (Microsoft ABI)** | `RCX, RDX, R8, R9`（前 4 个） | 栈（且调用者需预留 **32 字节 Shadow Space**） | `RAX` | 硬件 `CALL` 自动压入栈顶 | Windows `.exe` / `.dll`、恶意软件与游戏外挂分析 |

> [!TIP]
> **逆向视角衔接：用 AAPCS 一秒看懂 Android JNI 原生库函数参数**
> 在逆向 Android App 的 C/C++ 原生安全校验库（`lib/armeabi-v7a/libauth.so`）时，Java 层声明的 `native boolean verifyPin(String pin, int level);` 映射到 C 层 JNI 函数时，签名实际上多了两个隐藏头参数：
> `jboolean Java_com_demo_Auth_verifyPin(JNIEnv *env, jobject thiz, jstring pin, jint level);`
> 根据本课学的 ARMv7 AAPCS 约定，刚进入这个函数反汇编时：
> - **`R0`** = `JNIEnv *env`（你会紧接着看到大量类似 `LDR R3, [R0]` 去查 JNI 函数表的操作！）
> - **`R1`** = `jobject thiz`
> - **`R2`** = `jstring pin`（这才是用户真正输入的 PIN 码！）
> - **`R3`** = `jint level`
> - 返回前 **`MOV R0, #1`**（`true`）或 **`MOV R0, #0`**（`false`）决定校验通过还是失败！
> 搞懂 AAPCS 后，连 JNI 反汇编都会瞬间变得清晰透明。

---

## 三、函数跳转与返回机制：`BL`、`LR` 与 `BX LR`（03:47–05:15）

### 1. 发起函数调用：`BL`（Branch with Link，03:47）

为了让 CPU 在跳进子函数之前“顺手记下回家的地址”，ARM 提供了专门的函数调用指令 **`BL label`（Branch with Link，带链接跳转）**。

当 CPU 在地址 `0x10` 执行 `BL calc_expr` 时，硬件在**单条指令周期内**同时完成两个原子动作：

```text
BL calc_expr（位于地址 0x10，指令长 4 字节）：
  动作 1:  LR (R14)  <--  0x10 + 4 = 0x14    （自动记下下一条指令的地址作为返回点！）
  动作 2:  PC (R15)  <--  calc_expr (0x20)   （跳转到目标函数首条指令开始执行）
```

**深刻对比 RISC（ARM）与 CISC（x86）的设计哲学**：
- 在 **x86-64** 中，`CALL func` 指令会**隐式访问内存栈**（`RSP -= 8; [RSP] = 返回地址; RIP = func`），哪怕目标函数非常简单，也必须花一次内存写操作的代价！
- 在 **ARM（RISC）** 中，`BL func` **完全不碰内存**，而是把返回地址极速塞进片上寄存器 **`LR (R14)`**！对于大量短小的**叶子函数**（不调用别的函数），从进来到出去全程零内存栈访问，速度极快、功耗极低——这正是 ARM 称霸手机和嵌入式芯片的核心设计之一！

### 2. 从函数返回：`BX LR`（Branch and Exchange，05:15）

当叶子函数执行完任务（并把返回值放到 `R0`）后，怎么回家？执行一条 **`BX LR`** 即可！

```text
BX LR：
  动作 1:  检查 LR 的最低位 Bit 0（LSB）：
             - 若 LR[0] == 0 -> 切换/保持为 ARM 状态（32 位定长指令）
             - 若 LR[0] == 1 -> 切换/保持为 Thumb / Thumb-2 状态（16/32 位混合指令）
  动作 2:  PC (R15)  <--  LR & 0xFFFFFFFE   （将最低位清零对齐后跳回调用点！）
```

**为什么现代 ARMv7 强烈推荐用 `BX LR`，而不是老教材里的 `MOV PC, LR`？**
因为真实的 ARMv7 芯片（尤其是 Android `armeabi-v7a` 的 `.so` 与 Cortex-A/Cortex-M 固件）经常混用 **32 位 ARM 指令集**和体积更紧凑的 **16/32 位 Thumb-2 指令集**！
- 跨指令集调用函数时（例如 ARM 代码调用 Thumb 函数，或者反过来），`BLX` 会根据调用者当前状态自动把 `LR` 的 Bit 0 置 `0` 或 `1`。
- 使用 **`BX LR`** 能够智能读取 Bit 0 并安全切回调用者原本的指令集状态（术语叫 **ARM/Thumb Interworking**），在任何 ARMv4T/ARMv5/ARMv7 平台上都通用且安全；而在逆向符号表或 IDA/Ghidra 中，当你看到某个函数地址是奇数（比如 `0x00001045`），不要惊讶——真正的指令其实从 `0x00001044` 开始，那个多出来的 `+1` 正是告诉 `BX`/`BLX`：“请切到 Thumb 模式执行我！”

### 3. 函数调用与返回的完整控制流（Mermaid 图解）

下面用 Mermaid 流程图完整展现一次嵌套函数调用中 `PC`、`LR` 与栈的接力过程：

```mermaid
flowchart TD
    CallerPrep["主程序 _start: 传参 R0=5, R1=7 并设 R4=99"] --> Call1["0x10: BL calc_expr (LR 存入 0x14)"]
    Call1 --> FnPrologue["0x20: calc_expr 序言 PUSH {R4, LR} (保存 R4=99 与 LR=0x14 到栈)"]
    FnPrologue --> SaveArg["0x24: MOV R4, R0 (将原始参数 a=5 暂存到 R4)"]
    SaveArg --> Call2["0x28: BL add_two (LR 被新地址 0x2C 覆写!)"]
    Call2 --> LeafBody["0x34: add_two 叶子函数 ADD R0, R0, R1 (R0=12)"]
    LeafBody --> LeafRet["0x38: BX LR (跳回 LR=0x2C)"]
    LeafRet --> FnMerge["0x2C: ADD R0, R0, R4 (R0 = 12 + 5 = 17)"]
    FnMerge --> FnEpilogue["0x30: calc_expr 尾声 POP {R4, PC} (恢复 R4=99 且弹出 0x14 到 PC)"]
    FnEpilogue --> CallerResume["0x14: _start 恢复执行 MOV R5, R0 (收到返回值 17, R4 仍为 99)"]
```

---

## 四、保护现场与栈操作入门：为什么调用函数要用到栈？（`Saving Register State` & `The Stack`，06:12–07:10）

看到上面流程图里 **`0x28: BL add_two`** 这一步了吗？这里隐藏着 ARM 函数调用最关键的生死线！

### 1. 两个如果不保存现场就会瞬间引爆的灾难

**灾难一：嵌套调用导致 `LR` 被覆写，永远回不了家！**
- `_start` 在 `0x10` 执行 `BL calc_expr` 时，硬件把返回地址 **`0x14`** 放进了 `LR`。
- 如果 `calc_expr` 没有把 `LR` 存到内存里，而是直接执行 `0x28: BL add_two`，硬件会毫不留情地把 **`0x2C`** 写入 `LR`，彻底**覆盖**掉原本的 `0x14`！
- 之后 `add_two` 顺利通过 `BX LR` 回到了 `0x2C`，但等 `calc_expr` 自己想回家执行 `BX LR` 时，`LR` 里装的竟然还是 **`0x2C`**！于是 `calc_expr` 跳回自己内部，陷入永不退出的死循环！

**灾难二：调用者寄存器数据互相踩踏！**
- `_start` 把重要数据 `99` 放在 Callee-saved 寄存器 `R4` 里，按 AAPCS 契约它相信调用结束后 `R4` 还是 `99`。
- `calc_expr` 为了在 `BL add_two` 之后还能拿到原始的 `a = 5`（因为 `add_two` 会用返回值覆盖 `R0`），恰好也需要借用 `R4` 暂存 `5`。
- 如果 `calc_expr` 借完 `R4` 忘了归还旧值，`main` 里的 `guard` 就会悄无声息地被篡改成 `5`！

### 2. 解决方案：ARMv7 满递减栈（Full Descending Stack）与 `PUSH` / `POP`

解决这两大灾难的终极仓库，就是由 **`SP (R13)`** 管理的**栈（Stack）**——一块按**后进先出（LIFO）**原则运作的内存区域。

ARMv7 默认采用 **满递减栈（Full Descending Stack）**：
- **递减（Descending）**：栈从**高地址向低地址**方向生长！压入数据时 `SP` **变小（减 4 字节/寄存器）**；弹出数据时 `SP` **变大（加 4 字节/寄存器）**。
- **满（Full）**：`SP` 始终指向**最后一个已存入的有效数据**（而不是下一个空槽）。

在 ARMv7 汇编中，`PUSH` 和 `POP` 其实是块传输指令的友好别名（在下一课第 11 课中我们会进一步深入学习）：
- **`PUSH {R4, LR}`** 完全等价于 **`STMDB SP!, {R4, LR}`**（Store Multiple Decrement Before，先将 `SP` 减去 `2 * 4 = 8` 字节，再把 `R4` 和 `LR` 按寄存器编号升序写入内存，叹号 `!` 表示写回更新 `SP`）。
- **`POP {R4, PC}`** 完全等价于 **`LDMIA SP!, {R4, PC}`**（Load Multiple Increment After，从当前 `SP` 依次读出数据恢复到 `R4` 和 `PC`，随后将 `SP` 加上 8 字节复原！）。

**精妙的一键返回技巧 `POP {R4, PC}`**：
既然进入函数时我们把 `LR` 压进了栈，退出函数时本来需要两步：`POP {R4, LR}` 再 `BX LR`。在 ARMv7 架构下，我们可以直接写 **`POP {R4, PC}`**，把当初压栈的返回地址直接弹进 `PC` 寄存器，一条指令同时完成“恢复 `R4` + 恢复栈指针 `SP` + 跳回调用者（且 ARMv7 下 `POP {..., PC}` 同样支持 Bit 0 的 ARM/Thumb 切换）”三件事！

### 3. ASCII 栈内存布局精准图解（执行 `PUSH {R4, LR}` 与 `POP {R4, PC}` 前后对比）

假设进入 `calc_expr` 前，`SP = 0x00010000`，`R4 = 99 (0x00000063)`，`LR = 0x00000014`：

```text
  (1) 进入 calc_expr 前                   (2) 执行 PUSH {R4, LR} 后                 (3) 执行 POP {R4, PC} 返回后
      SP = 0x00010000                         SP = 0x0000FFF8 (-8 Bytes)                SP = 0x00010000 (复原)

  High Address (高地址)                   High Address (高地址)                     High Address (高地址)
  +----------------------+                 +----------------------+                  +----------------------+
  |  Caller Stack Data   | 0x00010000 <-SP |  Caller Stack Data   | 0x00010000       |  Caller Stack Data   | 0x00010000 <-SP
  +----------------------+                 +----------------------+                  +----------------------+
  |       (unused)       | 0x0000FFFC      | 0x00000014 (old LR)  | 0x0000FFFC       | 0x00000014 (stale)   | 0x0000FFFC
  +----------------------+                 +----------------------+                  +----------------------+
  |       (unused)       | 0x0000FFF8      | 0x00000063 (old R4)  | 0x0000FFF8 <-SP  | 0x00000063 (stale)   | 0x0000FFF8
  +----------------------+                 +----------------------+                  +----------------------+
  Low Address (低地址)                    Low Address (栈向低地址生长)               Low Address (R4=99, PC=0x14)
```

请注意一个极重要的细节：**在 `PUSH {R4, LR}` 中，编号更小的寄存器 `R4` 永远被存放在更低的内存地址（`0x0000FFF8`），编号更大的 `LR (R14)` 永远存放在更高的内存地址（`0x0000FFFC`）**，这与你在花括号里写 `{R4, LR}` 还是 `{LR, R4}` 无关！

> [!WARNING]
> **常见坑点与避坑指南（ARM 函数调用与栈操作的 3 大致命雷区）**
>
> 1. **非叶子函数漏存 `LR` → 陷入原地死循环**
>    只要函数体内部出现哪怕一次 `BL` 指令，入口处就必须把 `LR` 压栈保存（如 `PUSH {R4, LR}`）；只有完全不调用其他函数的叶子函数，才允许直接 `BX LR` 返回。
> 2. **`PUSH` 与 `POP` 数量/寄存器不配平 → 栈失衡甚至程序跑飞**
>    如果函数有多个提前返回分支（Early Return），**每一条返回路径都必须执行与入口对称的 `POP`**！若压入 2 个寄存器（`SP -= 8`）却只弹出 1 个（`SP += 4`），不仅会弹错返回地址直接导致崩溃（Crash），在栈溢出安全攻防中，恶意覆盖栈上保存的 `LR` 槽位更是劫持 `PC`（控制流劫持 / ROP）的核心原理！
> 3. **AAPCS 的 8 字节栈对齐规范（`SP % 8 == 0`）**
>    ARMv7 AAPCS 明确规定：在任何公共函数调用接口边界，**`SP` 必须保持 8 字节对齐**！如果你的非叶子函数只需保存 `LR` 一个寄存器（占 4 字节），不要单独写 `PUSH {LR}`（这会让 `SP` 变成 4 字节对齐而非 8 字节对齐，调用 `printf` 或 `LDRD/STRD` 64 位指令时可能触发异常）；工程标准做法是顺带配一个哑寄存器凑成偶数个，如 **`PUSH {R3, LR}`** / **`POP {R3, PC}`**（你在逆向 GCC 编译的 `.so` 时会频繁见到这个经典写法！）。

---

## 五、CPULator 实战演练：完整代码与反汇编逐行单步追踪（`Stepping through`，09:57）

### 1. 完整可复现的 ARMv7 汇编代码

将以下完整程序复制到 **[CPULator ARMv7 模拟器](https://cpulator.01xz.net/?sys=arm)** 中，点击 `Compile and Load (F5)` 即可直接单步调试验证！

```armasm
@ 文件示例：function_calls_demo.s（适用于 CPULator ARMv7 模拟器，裸机/教学演示）
@ 等价 C 逻辑：
@   int add_two(int x, int y) { return x + y; }
@   int calc_expr(int a, int b) { int s = add_two(a, b); return s + a; }
@   main: guard = 99; ans = calc_expr(5, 7); // 期望 ans = 17 (0x11), guard 保持 99 (0x63)

.global _start
.text

@ ======================== 主程序 _start ========================
_start:
    MOV SP, #0x10000        @ 仅用于 CPULator 裸机/教学演示：显式初始化满递减栈顶为 0x00010000 便于观察内存
                            @ 注意：若交叉编译至真实 ARMv7 Linux 或 qemu-arm 运行，需删去此行以直接使用操作系统预分配的用户栈
    MOV R0, #5              @ AAPCS 第 1 参数：a = 5
    MOV R1, #7              @ AAPCS 第 2 参数：b = 7
    MOV R4, #99             @ 调用者在 Callee-saved 寄存器 R4 存放重要值 99 (0x63)

    BL  calc_expr           @ 发起函数调用：LR <- 0x14（下条指令地址），PC <- calc_expr (0x20)

    MOV R5, R0              @ 返回后从 R0 接走结果 17 (0x11) 存入 R5；检查 R4 应仍为 99！
    MOV R7, #1              @ Linux ARM exit 系统调用号
    SWI 0                   @ 停机（裸机模式下也可替换为 halt: B halt）

@ ================ 非叶子函数 calc_expr(a, b) ================
@ 输入：R0 = a, R1 = b
@ 输出：R0 = add_two(a, b) + a
calc_expr:
    PUSH {R4, LR}           @ 【函数序言】保存调用者的 R4 和返回地址 LR，同时保持 SP 8 字节对齐！
    MOV  R4, R0             @ 把原始参数 a (=5) 备份到 R4（防止内层调用覆写 R0 后丢失 a）
    BL   add_two            @ 嵌套调用叶子函数：LR <- 0x2C（覆盖旧 LR！幸好旧 LR 已在栈上），PC <- 0x34
    ADD  R0, R0, R4         @ R0 = add_two 的返回值 (12) + 备份的原始 a (5) = 17 (0x11)
    POP  {R4, PC}           @ 【函数尾声】恢复调用者的 R4 (=99)，并直接将旧 LR (0x14) 弹出到 PC 返回！

@ ================== 叶子函数 add_two(x, y) ==================
@ 输入：R0 = x, R1 = y
@ 输出：R0 = x + y
add_two:
    ADD R0, R0, R1          @ 计算 R0 = x + y = 5 + 7 = 12 (0x0C)，直接放进返回值寄存器 R0
    BX  LR                  @ 叶子函数未修改 R4-R11 也未覆盖 LR，直接通过 BX LR 极速返回 0x2C！
```

### 2. 指令地址映射一览（每条固定 4 字节）

```text
0x00000000:  MOV  SP, #0x10000    <-- _start
0x00000004:  MOV  R0, #5
0x00000008:  MOV  R1, #7
0x0000000C:  MOV  R4, #99
0x00000010:  BL   calc_expr       (跳往 0x20, LR <- 0x14)
0x00000014:  MOV  R5, R0          <-- calc_expr 返回点
0x00000018:  MOV  R7, #1
0x0000001C:  SWI  0
0x00000020:  PUSH {R4, LR}        <-- calc_expr 入口 (非叶子函数序言)
0x00000024:  MOV  R4, R0
0x00000028:  BL   add_two         (跳往 0x34, LR <- 0x2C)
0x0000002C:  ADD  R0, R0, R4      <-- add_two 返回点
0x00000030:  POP  {R4, PC}        (非叶子函数尾声, 返回 0x14)
0x00000034:  ADD  R0, R0, R1      <-- add_two 入口 (叶子函数)
0x00000038:  BX   LR              (叶子函数返回 0x2C)
```

### 3. 完整 14 步反汇编单步追踪表

在 CPULator 中持续按 **`Step Into (F2)`**，同时打开左侧 `Registers` 和右侧 `Memory`（跳转观察地址 `0x0000FFF0`–`0x00010000`），你将逐拍看到如下完全一致的寄存器与栈变化：

| Step | 当前 `PC` | 执行指令 | `R0` | `R1` | `R4` | `R5` | `LR` (`R14`) | `SP` (`R13`) | 关键变化与栈状态说明 |
| :---: | :---: | :--- | :---: | :---: | :---: | :---: | :---: | :---: | :--- |
| 1 | `0x00` | `MOV SP, #0x10000` | `0` | `0` | `0` | `0` | `0x00` | **`0x00010000`** | 初始化满递减栈顶 |
| 2 | `0x04` | `MOV R0, #5` | **`5`** | `0` | `0` | `0` | `0x00` | `0x00010000` | 准备第 1 参数 `a = 5` |
| 3 | `0x08` | `MOV R1, #7` | `5` | **`7`** | `0` | `0` | `0x00` | `0x00010000` | 准备第 2 参数 `b = 7` |
| 4 | `0x0C` | `MOV R4, #99` | `5` | `7` | **`99`** | `0` | `0x00` | `0x00010000` | 调用者将受保护数据 `99` 放进 `R4` |
| 5 | `0x10` | `BL calc_expr` | `5` | `7` | `99` | `0` | **`0x14`** | `0x00010000` | **`LR` 记下返回地址 `0x14`，`PC` 跳至 `0x20`** |
| 6 | `0x20` | `PUSH {R4, LR}` | `5` | `7` | `99` | `0` | `0x14` | **`0x0000FFF8`** | **`SP -= 8`；栈存入 `[0xFFF8]=99`, `[0xFFFC]=0x14`** |
| 7 | `0x24` | `MOV R4, R0` | `5` | `7` | **`5`** | `0` | `0x14` | `0x0000FFF8` | 放心地借用 `R4` 暂存原始参数 `a = 5` |
| 8 | `0x28` | `BL add_two` | `5` | `7` | `5` | `0` | **`0x2C`** | `0x0000FFF8` | **`LR` 被新地址 `0x2C` 覆写！`PC` 跳至 `0x34`** |
| 9 | `0x34` | `ADD R0, R0, R1` | **`12`** | `7` | `5` | `0` | `0x2C` | `0x0000FFF8` | `add_two` 算出 `5 + 7 = 12 (0x0C)` 放入 `R0` |
| 10 | `0x38` | `BX LR` | `12` | `7` | `5` | `0` | `0x2C` | `0x0000FFF8` | **跳回 `LR` (`0x2C`)** |
| 11 | `0x2C` | `ADD R0, R0, R4` | **`17`** | `7` | `5` | `0` | `0x2C` | `0x0000FFF8` | 取出 `R4` 里的原始 `a = 5`，算出 `12 + 5 = 17` |
| 12 | `0x30` | `POP {R4, PC}` | `17` | `7` | **`99`** | `0` | `0x2C` | **`0x00010000`** | **弹出 `99` 还原 `R4`，弹出 `0x14` 进 `PC`，`SP += 8`** |
| 13 | `0x14` | `MOV R5, R0` | `17` | `7` | `99` | **`17`** | `0x2C` | `0x00010000` | `_start` 精准收到返回值 `17`，且 `R4` 仍是 `99`！ |
| 14 | `0x18` | `MOV R7, #1` | `17` | `7` | `99` | `17` | `0x2C` | `0x00010000` | 栈已完美配平，准备结束程序 |

请仔细欣赏 **Step 8 → Step 12** 这一段：在 Step 8 时，`LR` 确实被 `0x2C` 覆盖掉了；但因为我们在 Step 6 早已用 `PUSH {R4, LR}` 把旧 `LR (0x14)` 锁进了栈内存 `[0x0000FFFC]`，所以在 Step 12 执行 `POP {R4, PC}` 时，CPU 从容地从内存取回 `0x14` 装进 `PC`、取回 `99` 还原 `R4`，甚至不用管此时 `LR` 里还是 `0x2C`！整个调用链条如精密瑞士手表般严丝合缝。

> [!TIP]
> **逆向视角衔接：在 Ghidra / IDA 中 3 秒扫描 ARM 函数“指纹”**
> 拿到一个去除了符号表（Stripped）的 ARMv7 固件或 Android `.so` 时，你不需要逐行死磕，先看每个函数的开头和结尾就能瞬间建立全局视野：
> 1. **看到开头 `PUSH {R4-R7, LR}`（在老工具反汇编中常显示为 `STMFD SP!, {R4-R7, LR}`）** → 这是一个**非叶子函数**，内部一定会调用其他函数，且用到了 4 个非易失局部变量寄存器；结尾大概率对称写着 **`POP {R4-R7, PC}`**（`LDMFD SP!, {R4-R7, PC}`）。
> 2. **开头没有 `PUSH {..., LR}`，结尾直接是 `BX LR`** → 这是一个**叶子函数**，逻辑通常很独立（如简单加密变换、数学计算、Getter/Setter），最适合优先分析拿来做突破口！
> 3. **紧贴在某条 `BL sub_XXXX` 上方的 `MOV R0, ...` / `MOV R1, ...` / `LDR R2, ...`** → 正在准备传给 `sub_XXXX` 的实参；紧贴在 `BL sub_XXXX` 下方立刻读取 `R0`（如 `CMP R0, #0` + `BEQ fail`）→ 正在判断 `sub_XXXX` 的返回值！在破解 CrackMe 或分析鉴权逻辑时，盯住 `BL` 下方的 `CMP R0, #0` 往往一击命中关键校验点！

---

## 六、本课核心复盘（`Recap`，13:43）

把 ARMv7 函数调用的完整生命周期记牢为以下 **5 步标准协议**：

1. **传参**：调用者把前 4 个参数放入 `R0–R3`（超过 4 个则压栈）。
2. **跳转并记路**：调用者执行 **`BL target`**，硬件自动把返回地址存入 **`LR (R14)`** 并跳转到目标函数。
3. **保护现场（序言）**：若子函数要调用别的函数或借用 `R4–R11`，入口必须用 **`PUSH {R4-..., LR}`** 压入满递减栈（并注意保持 8 字节对齐）。
4. **计算与设返回值**：子函数完成运算，将结果放入 **`R0`**（64 位结果用 `R0:R1`）。
5. **恢复现场并返回（尾声）**：叶子函数直接 **`BX LR`**；压过栈的非叶子函数执行 **`POP {R4-..., PC}`**，一键恢复寄存器、配平 `SP` 并跳回调用点。

下一课（第 11 课 `Stack Operations`）将把本课刚打开大门的“栈”彻底拆解透彻，带你掌握多寄存器批量压弹栈、局部变量栈帧分配以及 `SP` 的精细操纵。

---

## 课后动手小练习

### 练习 1：手写一个符合 AAPCS 的叶子函数 `max_two(int a, int b)`

请编写完整的 CPULator ARMv7 汇编程序：
1. 定义叶子函数 `max_two`，接收两个有符号整数参数 `a`（`R0`）和 `b`（`R1`），返回两者中较大的那个数（存入 `R0`）。
2. 在 `_start` 中依次调用两次 `max_two`：第一次算 `max_two(12, 25)` 并把结果存入 `R4`，第二次算 `max_two(-3, -10)` 并把结果存入 `R5`。（提示：试试用第 9 课学过的条件执行指令 `MOVLT R0, R1`，把整个 `max_two` 压缩到只有 3 条指令！）

<details><summary>点击查看参考答案与解析</summary>

```armasm
.global _start
.text

_start:
    @ 第一次调用：max_two(12, 25) -> 期望 R4 = 25 (0x19)
    MOV R0, #12             @ 参数 1: a = 12
    MOV R1, #25             @ 参数 2: b = 25
    BL  max_two             @ 调用叶子函数
    MOV R4, R0              @ 保存第一次返回值到 R4 (25)

    @ 第二次调用：max_two(-3, -10) -> 期望 R5 = -3 (0xFFFFFFFD)
    MOV R0, #-3             @ 参数 1: a = -3（汇编器会自动编码为 MVN R0, #2）
    MOV R1, #-10            @ 参数 2: b = -10（汇编器会自动编码为 MVN R1, #9）
    BL  max_two             @ 再次复用同一个函数，证明 BL 能记住不同的返回点！
    MOV R5, R0              @ 保存第二次返回值到 R5 (-3)

    MOV R7, #1
    SWI 0

@ 叶子函数 max_two(a, b) —— 极简 3 指令条件执行实现！
max_two:
    CMP   R0, R1            @ 有符号比较 a 与 b
    MOVLT R0, R1            @ 若 a < b (LT)，把 b 复制进 R0；否则 R0 本身就是较大值！
    BX    LR                @ 叶子函数未改动 R4-R11 也未调用其他函数，直接返回
```

**解析要点**：
1. `max_two` 内部没有任何 `BL`，也没修改 `R4–R11`，是教科书级的**叶子函数**，全程无需操作栈，零内存开销。
2. 利用 ARMv7 的 `MOVLT` 条件执行，连内部的条件分支都省掉了，这是 ARM 编译器 `-O2` 面对 `return (a < b) ? b : a;` 时最钟爱的经典输出！

</details>

---

### 练习 2：Bug 诊断 —— 找出导致程序卡死与数据损坏的两处错误

某位同学写了一段计算 `triple_plus_one(x) = double_val(x) + x + 1` 的 ARMv7 代码，但在 CPULator 里单步运行时程序先是永远卡在 `triple_plus_one` 里出不来，而且他发现调用后主程序里的 `R4` 也被改乱了。请找出以下代码中存在的 **2 个核心错误**并给出修复后的正确版本：

```armasm
_start:
    MOV SP, #0x10000        @ 仅用于 CPULator 裸机演示；若在真实 ARMv7 Linux / qemu-arm 中运行需删去此行
    MOV R4, #77             @ 主程序想保留的校验值
    MOV R0, #10             @ 参数 x = 10
    BL  triple_plus_one
    MOV R5, R0              @ 期望 R5 = 31, R4 = 77
    MOV R7, #1
    SWI 0

triple_plus_one:
    MOV R4, R0              @ 备份原始 x 到 R4
    BL  double_val          @ 算出 2*x 放在 R0
    ADD R0, R0, R4          @ 2*x + x = 3*x
    ADD R0, R0, #1          @ 3*x + 1
    BX  LR                  @ 企图返回 _start

double_val:
    ADD R0, R0, R0          @ R0 = 2 * x
    BX  LR
```

<details><summary>点击查看参考答案与解析</summary>

**诊断出的 2 个核心错误**：

1. **错误 1（导致无限死循环）**：`triple_plus_one` 内部调用了 `BL double_val`，属于**非叶子函数**，却没有在入口处将 `LR` 压栈保存！执行 `BL double_val` 时，`LR` 被覆盖为 `ADD R0, R0, R4` 的地址；随后执行 `BX LR` 时，CPU 会跳回 `ADD R0, R0, R4` 反复累加并再次执行 `BX LR`，陷入无限死循环！
2. **错误 2（违反 AAPCS 破坏调用者数据）**：`triple_plus_one` 修改了被调用者保存（Callee-saved）寄存器 `R4`，却没有先压栈保存旧值并在返回前恢复，导致 `_start` 中原本的 `R4 = 77` 被永久破坏成 `10`！

**修复后的正确 `triple_plus_one` 实现**：

```armasm
triple_plus_one:
    PUSH {R4, LR}           @ 修复：同时保存调用者的 R4 (77) 与返回地址 LR，并保持 8 字节对齐
    MOV  R4, R0             @ 安全借用 R4 备份原始参数 x (=10)
    BL   double_val         @ R0 = 20；此时 LR 被覆写，但旧 LR 稳妥躺在栈上
    ADD  R0, R0, R4         @ R0 = 20 + 10 = 30
    ADD  R0, R0, #1         @ R0 = 30 + 1 = 31 (0x1F)
    POP  {R4, PC}           @ 修复：恢复 R4 (=77)，并直接弹出旧 LR 到 PC 返回 _start！
```

</details>

---

### 练习 3：逆向实战读图 —— 还原函数逻辑并推演栈指针变化

你在分析一个 32 位 ARM 嵌入式固件时，在地址 `0x00002000` 发现了下面这段反汇编函数 `sub_2000`（已知进入 `sub_2000` 前 `R0 = 4`，`R1 = 6`，`SP = 0x20000100`，且外部辅助函数 `sub_2040(a, b)` 的功能是返回 `a * b`）：

```armasm
sub_2000:
0x00002000:  PUSH {R4, R5, R6, LR}
0x00002004:  MOV  R4, R0
0x00002008:  MOV  R5, R1
0x0000200C:  BL   sub_2040
0x00002010:  MOV  R6, R0
0x00002014:  ADD  R0, R4, R5
0x00002018:  ADD  R0, R6, R0
0x0000201C:  POP  {R4, R5, R6, PC}
```

请回答：
1. 执行 `0x00002000: PUSH {R4, R5, R6, LR}` 后，`SP` 的精确十六进制值是多少？这四个寄存器在栈中从低地址到高地址的存放顺序是什么？
2. `sub_2000` 等价的 C 语言数学表达式是什么？当传入 `(4, 6)` 时，返回给调用者的 `R0` 是多少？
3. 为什么编译器选择了 `PUSH {R4, R5, R6, LR}`（4 个寄存器），这符合 AAPCS 的栈对齐要求吗？

<details><summary>点击查看参考答案与解析</summary>

1. **`SP` 变化与栈内存排布**：
   - 压入 4 个 32 位寄存器，共占用 `4 * 4 = 16` 字节（`0x10` 字节）。
   - 因为是满递减栈，所以执行后 **`SP = 0x20000100 - 0x10 = 0x200000F0`**。
   - 按寄存器编号从低到高依次存入低地址到高地址：
     - `[0x200000F0]` = 原 `R4`（`SP` 指向此处）
     - `[0x200000F4]` = 原 `R5`
     - `[0x200000F8]` = 原 `R6`
     - `[0x200000FC]` = 原 `LR`

2. **等价 C 语言逻辑与返回值**：
   - `R4 = a (=4)`，`R5 = b (=6)`；
   - `BL sub_2040` 计算 `a * b`（`4 * 6 = 24`）并暂存到 `R6`；
   - `ADD R0, R4, R5` 计算 `a + b`（`4 + 6 = 10`）；
   - `ADD R0, R6, R0` 计算 `(a * b) + (a + b)`（`24 + 10 = 34`）。
   - 等价 C 代码：

     ```c
     int sub_2000(int a, int b) {
         int prod = sub_2040(a, b);
         return prod + (a + b);
     }
     ```
   - 传入 `(4, 6)` 时，返回 **`R0 = 34`（十六进制 `0x22`）**。

3. **栈对齐核查**：
   - 压入 4 个寄存器使 `SP` 减少 16 字节（`0x10`），16 是 8 的整数倍，`0x200000F0 % 8 == 0`，**完全符合 AAPCS 公共接口 8 字节栈对齐规范**，因此在 `0x0000200C` 调用 `sub_2040` 时栈是对齐且完全安全的！

</details>

<!-- NEXT_STEP_NAV_START -->
---

> ⬅️ 上一课：[While 循环的汇编实现](./09-arm-assembly-lesson-9-while-loops.md) ｜ 📖 [本课目录](./README.md) ｜ ➡️ 下一课：[栈内存精细操控与多参数传递](./11-arm-assembly-lesson-11-stack-operations.md)
