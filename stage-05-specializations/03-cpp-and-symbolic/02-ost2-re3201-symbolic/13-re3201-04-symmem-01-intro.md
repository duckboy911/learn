# 符号内存核心原理导论：从寄存器建模到 SimMemory 与具象化策略（OST2 RE3201 — 04 SymMem 01 intro）

> 📍 **当前位置**：[首页](../../../README.md) › [🧭 通关向导](../../../LEARNING-PATH.md) › [阶段 5](../../README.md) › [方向目录](../README.md) › [5.3.2 符号执行与自动化逆向（Z3 / angr）](./README.md) › 第 13 / 22 课

> | 项目 | 内容 |
> | :--- | :--- |
> | **所属阶段** | [阶段 5：细分方向进阶（6 大方向全深度展开）](../../README.md) |
> | **所属课程** | [5.3.2 OST2 — RE3201: 符号执行与自动化逆向（Z3 / angr）](./README.md)（第 13 / 22 课） |
> | **原视频 / 课程直达** | [YouTube: RE3201 04 SymMem 01 intro](https://www.youtube.com/watch?v=5QANDbEAeCk&list=PLUFkSN0XLZ-mNJiNoZJfw2_-83lhwi5rK&index=13) ｜ [OST2 官方课程页](https://ost2.fyi/RE3201) |
> | **时长 / 章节范围** | 5:52（Module 04 SymMem 导论：为何超越“无逆向盲跑”、SimMemory 内存抽象、符号值与符号地址读写及具象化策略） |
> | **前置知识** | 第 7–12 课（Claripy AST、angr Project/SimState/SimulationManager、CFG 与 `06 No Rev` 入口盲跑局限）、x86-64 栈/堆/数据段模型、小端序（Little-Endian） |
> | **资料溯源与严谨度标注** | 基于本集原视频元数据（OpenSecurityTraining2 出品、Thaís Moreira Hamasaki 主讲）与对应核心逆向技术原理编写，原样本逐帧细节与偏移请对照原视频；文中的本地教学程序 `symmem_intro_lab.c`、GCC 13.3 `-O0 -no-pie` 实测反汇编与可执行输出均在 Linux x86-64 环境验证，配套 `angr` 脚本严格依据 `angr 9.x` 官方 API 编写并完成 Python 语法校验 |

## 本节学习目标

学完本课后，你将能够：

1. 说清第 12 课“无逆向从入口盲跑（No Rev）”在面对复杂 I/O、全局变量缓冲与查表算法时失效的根本原因，掌握“少量静态分析 + 精准符号内存注入”的进阶范式。
2. 准确区分符号内存中的两个层次——**确定地址上的符号值（Symbolic Data）**与**符号化内存地址/索引（Symbolic Address）**，理解符号读的 `ITE` 表达式合并机制与符号写引发状态爆炸/坍塌的数学根源。
3. 熟练运用 `angr` 的 `blank_state()`、`state.memory.store/load`、`state.mem[addr]` 与未约束内存选项（`ZERO_FILL_UNCONSTRAINED_MEMORY` 等），彻底避开字节序（`Iend_BE` vs `Iend_LE`）经典大坑。
4. 读懂并按需定制 `state.memory.read_strategies` 与 `state.memory.write_strategies` 具象化策略链（如 `SimConcretizationStrategyRange` 与 `SimConcretizationStrategyMax`），平衡求解完备性与执行性能。

## 核心英文术语对照表

| 英文术语 | 中文含义 | 本课核心理解 |
| :--- | :--- | :--- |
| **Symbolic Memory (`SimMemory`)** | 符号内存子系统 | `angr` 中负责模拟程序虚拟地址空间的插件，既可存放具体字节，也可存放 Claripy 符号位向量 AST |
| **Concrete Address** | 确定地址（具体地址） | 读写内存时目标地址是一个确切常数（如 `0x1000000`），仅内容可以是符号变量，对 SMT 求解器最友好 |
| **Symbolic Address / Pointer** | 符号地址 / 符号指针 | 内存读写地址本身包含未知符号变量（如 `sbox[input[i]]`），必须借助范围合并或地址具象化才能处理 |
| **Concretization** | 地址具象化 | 当符号地址的可能取值集合过大或遇到符号写操作时，调用 SMT 求解器将符号地址坍缩为一个或有限个具体整数地址的过程 |
| **Concretization Strategy** | 具象化策略 | 挂在 `read_strategies` / `write_strategies` 列表上的责任链规则，决定符号地址按何种上限和方式落地 |
| **`SimConcretizationStrategyRange`** | 范围具象化策略 | 若符号地址的可能解数量不超过阈值 `limit`（默认读策略常为 1024），则保留全部合法地址范围，避免丢失解 |
| **`SimConcretizationStrategyMax`** | 最大值兜底策略 | 策略链末端的保守兜底策略，强行将高度欠约束的符号地址坍缩为单一最大可行值，防止内存空间被写穿 |
| **ITE (`If-Then-Else`) AST** | 条件选择抽象语法树 | 执行小范围符号读时，`angr` 将多个候选地址的值拼接成嵌套的 `If(addr==a0, v0, If(addr==a1, v1, ...))` 表达式 |
| **`blank_state()`** | 空白切入状态 | 不从 ELF 入口 `_start` 启动，而是直接把指令指针 `RIP` 放到目标校验函数首地址，由分析者手动装配寄存器与内存 |
| **`ZERO_FILL_UNCONSTRAINED_MEMORY`** | 未约束内存补零选项 | `angr` 状态选项之一；读取从未初始化过的内存区域时直接返回具体 `0`，而非新建无约束符号变量造成噪声 |
| **Endianness (`Iend_BE` / `Iend_LE`)** | 字节序（大端 / 小端） | `state.memory.store` 对原始位向量默认按大端写入字节流，写入 x86-64 多字节整数或指针时必须显式指定小端 |
| **`SYMBOLIC_WRITE_ADDRESSES`** | 符号写地址开关 | 状态选项，允许符号写在一定范围内作用于多个候选地址；开启前必须先给索引施加严格边界约束 |

---

## 一、为什么“无逆向盲跑（No Rev）”会撞墙？从 `stdin` 走向符号内存

回顾上一课（第 12 课 `06 No Rev`），我们见识了 `angr` 最具吸引力的“魔法时刻”：几乎不看反汇编，直接调用 `proj.factory.entry_state()`，把标准输入（`stdin`）或者命令行参数（`argv`）设为符号位向量，丢给 `SimulationManager.explore()`，让引擎自己摸黑走到 `puts("Correct!")`。

然而，一旦离开简单的入门 CrackMe，踏入真实软件、固件协议解析器或中高难度逆向样本，**“无逆向从入口盲跑”往往在几秒内就会撞上四堵高墙**：

1. **前置 I/O 与格式解析消耗殆尽**：真实程序在进入核心校验前，常常要经过 `fgets`、`sscanf`、十六进制解码、Base64 解析、JSON/TLV 拆包或配置文件读取。每多一个库函数分支，路径数量就呈指数膨胀。
2. **输入不在 `stdin`，而在内存数据结构里**：很多目标函数根本不自己读输入，而是由主循环、网络回调函数或上层框架先把载荷填进某块堆缓冲区、全局数组或结构体指针，再调用 `verify(buf, ctx)`。
3. **无意义的外部环境依赖**：程序入口可能先检查环境变量、时间戳、文件是否存在或执行大段图形/日志初始化；从 `_start` 硬跑会白白把算力浪费在无关代码上。
4. **间接寻址与查表（S-Box / 跳转表 / 哈希桶）**：算法一旦出现 `table[input[i]]` 或 `slots[idx] = val`，就正式进入了**符号内存（Symbolic Memory）**的深水区——如果不知道 `angr` 在底层如何处理符号地址，你甚至看不懂脚本为什么突然卡死或报无解（`unsat`）。

为了突破这四堵墙，OST2 RE3201 从第 4 模块（`04 SymMem`）开始，正式引导学习者完成一次思维升级：**告别“全自动盲跑”，转向“轻量静态定位 + 定点 `blank_state` 切入 + 精准符号内存建模”**。下面的流程图对比了两种工作流的分水岭：

```mermaid
flowchart TD
    BIN["目标 ELF 二进制"] --> CHOICE{"是否具备简单 stdin 路径"}
    CHOICE -- "是（入门 CrackMe）" --> ENTRY["entry_state 从入口盲跑"]
    ENTRY --> EXPLODE["遇到复杂解析/多分支易路径爆炸"]

    CHOICE -- "否（真实程序/复杂样本）" --> STATIC["轻量静态分析：定位核心校验函数与参数布局"]
    STATIC --> BLANK["blank_state 定点切入核心函数入口"]
    BLANK --> INJECT["SimMemory 注入符号缓冲区、结构体与参数寄存器"]
    INJECT --> CONSTR["添加字符集/长度/边界约束"]
    CONSTR --> SYMEXEC["SimulationManager 探索目标与避开早退"]
    SYMEXEC --> SOLVE["Z3 求解符号内存字节并回填二进制具象验证"]
```

> [!TIP]
> **逆向视角衔接**：在真实逆向分析（如恶意样本配置解密、私有协议签名校验、CTF 中高阶题）中，90% 的高质量 `angr` 脚本都不是从 `main` 或 `_start` 开跑的。先在 Ghidra / IDA / `objdump` 中花 3 分钟找到真正做核心判定的函数地址（例如 `verify_license`），直接用 `blank_state(addr=...)` 空降过去并把待求缓冲区写进 `SimMemory`，往往能把求解时间从“永远跑不完”缩短到 1 秒以内。

---

## 二、符号内存的两重境界：符号值（Symbolic Data）vs. 符号地址（Symbolic Address）

很多初学者刚接触“Symbolic Memory”时容易把两个截然不同的概念混为一谈。在符号执行理论（尤其是 `angr` 所借鉴的经典 **Mayhem** 内存模型）中，内存访问 `mem[addr] = val` 必须拆成**地址（Address）**与**数据（Data）**两个维度来看：

### 1. 第一重境界：确定地址上的符号值（Concrete Address, Symbolic Data）

假设我们在 `0x1000000` 这块确切地址上写入了一个 32 位的符号位向量 `sym_key`：
- 当程序执行 `movzx eax, BYTE PTR [rdi + 0x2]` 且 `rdi == 0x1000000` 时，目标地址 `0x1000002` 是**完全确定的常数**。
- `SimMemory` 只需查内部页表，把该字节对应的 Claripy AST 切片 `sym_key[15:8]` 取出装入 `eax` 即可。
- **性能特征**：几乎没有额外开销，不会触发状态分裂，也不会调用具象化策略。只要把输入字节写进内存，算术运算、异或、移位、比较全都自然地转化为纯净的位向量约束交给 Z3。

### 2. 第二重境界：符号地址读写（Symbolic Address Read / Write）

真正让“符号内存”成为独立难题的，是**地址本身变成了符号表达式**。常见于两类真实代码模式：
- **符号读（Symbolic Read）**：例如加密/编码中的 S-Box 查表 `uint8_t y = SBOX[input[i] & 0x0F]`。此时读地址是 `SBOX_BASE + idx`，其中 `idx` 是一个取值在 `[0, 15]` 的符号变量。
- **符号写（Symbolic Write）**：例如数组赋值 `state_buf[idx] = val` 或栈/堆缓冲区偏移写。此时写地址是 `BUF_BASE + idx`，其中 `idx` 是符号变量。

二者在 `angr` 内部的命运截然不同，下面的 ASCII 图解清晰展示了 `SimMemory` 面对这两类访问时的内部处理机制：

```text
+----------------------------------------------------------------------------------+
|                       angr SimMemory 虚拟内存与符号访问机理                        |
+----------------------------------------------------------------------------------+
|                                                                                  |
|  [场景 A：确定地址读/写]   addr = 0x1000002 (Concrete)                            |
|  ------------------------------------------------------------------------------  |
|  虚拟内存页 0x1000000:  | key[31:24] | key[23:16] | key[15:8]  | key[7:0]   |    |
|                          +0x00        +0x01        +0x02        +0x03            |
|  读取 mem[0x1000002]  ==> 直接返回纯净 AST 节点: key[15:8] (无分支、无具象化)      |
|                                                                                  |
|  [场景 B：小范围符号读]    addr = 0x402010 + (idx & 0x0F)   (idx 为符号值 0..15)  |
|  ------------------------------------------------------------------------------  |
|  .rodata SBOX 0x402010: | 0x63 | 0x7C | 0x77 | 0x7B | ... | 0xAB | 0x76 |        |
|                           [0]    [1]    [2]    [3]          [14]   [15]          |
|  read_strategies 判定范围 = 16 <= 1024 (Range 策略命中)                           |
|  ==> 合并构造单一嵌套 ITE AST (不分裂路径!):                                      |
|      If(idx == 0, 0x63,                                                          |
|        If(idx == 1, 0x7C,                                                        |
|          If(idx == 2, 0x77, ... , 0x76)))                                        |
|                                                                                  |
|  [场景 C：未约束符号写]    addr = BUF_BASE + sym_idx   (sym_idx 取值范围极大)      |
|  ------------------------------------------------------------------------------  |
|  若允许写入所有可能地址 ==> 内存每一字节都变成巨大 ITE，后续读取瞬间指数爆炸！      |
|  ==> angr 默认 write_strategies 采用保守具象化 (如 SimConcretizationStrategyMax):  |
|      强制添加约束 sym_idx == max_val，仅写入这一个具体地址！                       |
|      [代价]：可能丢掉其他合法索引的解，若不提前约束边界甚至可能写坏相邻内存！       |
+----------------------------------------------------------------------------------+
```

从这张图你可以一眼抓住符号内存的本质矛盾：**精度（Completeness）与可扩展性（Scalability）的权衡**：
- **符号读为什么相对宽容？** 读取不会修改内存状态。只要符号地址的可能范围不大（例如 16 项或 256 项 S-Box），`angr` 可以把所有可能读出的值编码进一棵 **ITE（If-Then-Else）** 表达式树里，把选择难题一次性留给 Z3 求解器去精确推导，既不丢解，也不分裂路径。
- **符号写为什么默认极为保守？** 写入会污染内存。假设一条未约束的符号指针 `p` 可能指向栈上的任意位置，一旦执行 `*p = 0`，那么此后读取栈上**任何**局部变量、保存的 `RBP` 乃至返回地址时，内存系统都必须反问自己：“刚才那次符号写有没有覆盖这里？”——这会让整个内存镜像在几条指令内陷入灾难性的符号膨胀。因此 `angr` 默认在符号写时将其**具象化（Concretize）**为单个地址，除非你显式告知引擎某个小范围需要多目标写入。

---

## 三、`angr` `SimMemory` 实操工具箱：状态构造、内存读写与字节序避坑

掌握了底层模型后，我们通过一个本地可编译、可反汇编、可具象验证的最小教学实验，把 `angr` 操作符号内存的核心 API 彻底落到实处。

### 1. 动手构建本地教学实验：`symmem_intro_lab.c`

下面这段 C 程序（保存为 `/tmp/symmem_intro_lab.c`）故意同时包含了**确定地址上的符号值校验**（判断 4 个字节落在字母/数字区间）和**符号地址查表读**（以输入字节异或掩码后的低 4 位访问 16 字节 `SBOX`）：

```c
// 文件名：symmem_intro_lab.c
// 编译命令：gcc -O0 -no-pie -o symmem_intro_lab symmem_intro_lab.c
#include <stdint.h>
#include <stdio.h>
#include <string.h>

// 16 字节静态查表（位于 .rodata 段），用于演示符号索引内存读
static const uint8_t SBOX[16] = {
    0x63, 0x7C, 0x77, 0x7B, 0xF2, 0x6B, 0x6F, 0xC5,
    0x30, 0x01, 0x67, 0x2B, 0xFE, 0xD7, 0xAB, 0x76
};

// 目标摘要（对应唯一合法 4 字节密钥的变换结果）
static const uint8_t EXPECTED[4] = { 0x4D, 0xC4, 0xEE, 0xEF };

// 核心校验函数：通过内存指针 buf（RDI 寄存器）读取 4 字节输入
int verify_key(const uint8_t *buf) {
    // 第一阶段：确定偏移上的符号值范围约束（格式：大写字母-数字-大写字母-数字）
    if (buf[0] < 'A' || buf[0] > 'Z') return 0;
    if (buf[1] < '0' || buf[1] > '9') return 0;
    if (buf[2] < 'A' || buf[2] > 'Z') return 0;
    if (buf[3] < '0' || buf[3] > '9') return 0;

    // 第二阶段：符号索引读 SBOX[idx] + 字节算术混合校验
    for (int i = 0; i < 4; i++) {
        uint8_t idx = (uint8_t)((buf[i] ^ (0x15 + i)) & 0x0F);
        uint8_t mapped = (uint8_t)((SBOX[idx] + buf[i]) ^ 0x5A);
        if (mapped != EXPECTED[i]) {
            return 0;  // 任意一字节不匹配即早退
        }
    }
    return 1;  // 全部通过
}

int main(void) {
    char input[32] = {0};
    printf("Enter 4-char key: ");
    if (!fgets(input, sizeof(input), stdin)) {
        return 1;
    }
    size_t len = strcspn(input, "\r\n");
    input[len] = '\0';
    if (len != 4) {
        puts("[-] Invalid length.");
        return 1;
    }
    if (verify_key((const uint8_t *)input)) {
        puts("[+] Access granted!");
        return 0;
    } else {
        puts("[-] Access denied.");
        return 1;
    }
}
```

### 2. 编译与轻量静态侦察（提取切入点、符号读指令与分支地址）

在 Linux x86-64 环境使用 GCC 13.3 编译并用 `nm` 与 `objdump` 做轻量静态侦察（实测输出节选如下）：

```bash
gcc -O0 -no-pie -o symmem_intro_lab symmem_intro_lab.c
nm symmem_intro_lab | grep -E "verify_key|SBOX|EXPECTED|main"
objdump -d -M intel symmem_intro_lab | awk '/<verify_key>:/,/^$/'
```

关键符号表与核心反汇编片段实测输出：

```text
0000000000402020 r EXPECTED
00000000004012d6 T main
0000000000402010 r SBOX
00000000004011b6 T verify_key

00000000004011b6 <verify_key>:
  4011b6:  endbr64
  4011ba:  push   rbp
  4011bb:  mov    rbp,rsp
  4011be:  mov    QWORD PTR [rbp-0x18],rdi        ; 保存参数 buf 指针（来自 RDI）
  ...
  4011d8:  mov    eax,0x0                         ; 早退分支 1（buf[0] 越界）
  ...
  401200:  mov    eax,0x0                         ; 早退分支 2（buf[1] 越界）
  ...
  401228:  mov    eax,0x0                         ; 早退分支 3（buf[2] 越界）
  ...
  401250:  mov    eax,0x0                         ; 早退分支 4（buf[3] 越界）
  ...
  40127a:  and    eax,0xf                         ; idx 掩码收敛至 0..15
  40127d:  mov    BYTE PTR [rbp-0x6],al
  401280:  movzx  eax,BYTE PTR [rbp-0x6]
  401284:  cdqe
  401286:  lea    rdx,[rip+0xd83]                 ; # 402010 <SBOX> 基址装入 RDX
  40128d:  movzx  ecx,BYTE PTR [rax+rdx*1]        ; ★ 符号内存读：地址 = SBOX + sym_idx
  ...
  4012b9:  cmp    BYTE PTR [rbp-0x5],al           ; 对比 mapped 与 EXPECTED[i]
  4012bc:  je     4012c5 <verify_key+0x10f>
  4012be:  mov    eax,0x0                         ; 早退分支 5（摘要不匹配）
  4012c3:  jmp    4012d4 <verify_key+0x11e>
  ...
  4012cf:  mov    eax,0x1                         ; ★ 成功路径（FIND_ADDR）
  4012d4:  pop    rbp
  4012d5:  ret
```

请特别留意 `0x40128d` 那条指令 `movzx ecx, BYTE PTR [rax+rdx*1]`：
- `rdx` 是具体地址 `0x402010`（`.rodata` 中的 `SBOX` 首地址）；
- `rax` 是来自 `buf[i]` 经异或和 `& 0x0F` 得到的符号值（取值严格限定在 `0..15`）；
- 当 `angr` 的 VEX IR 引擎执行到这条指令时，它会向 `state.memory` 发起一次**符号地址读请求**，读策略链检测到可能地址最多只有 16 个，于是将其精准转为 16 路 `ITE` 表达式交给 Z3。

### 3. 三种 `SimState` 工厂与两套内存接口对比

在写求解脚本之前，先明确 `angr` 最常用的状态构造接口与内存读写 API：

| 接口名称 | 核心用途 | 使用要点 |
| :--- | :--- | :--- |
| `proj.factory.entry_state()` | 从 ELF 入口点启动，模拟完整进程启动环境 | 适合简单 `stdin`/`argv` 题；复杂程序易陷入 libc 初始化与 I/O 分支 |
| `proj.factory.blank_state(addr=...)` | 空降到任意指令地址，仅初始化基本栈与架构上下文 | **符号内存实战主力**：手动配置寄存器与内存缓冲区，跳过一切无关前置代码 |
| `proj.factory.call_state(addr, *args)` | 自动按目标 ABI 把参数填入寄存器/栈并设置返回陷阱 | 适合直接符号调用单个独立函数；但对嵌套指针结构体仍需配合 `state.memory.store` |
| `state.memory.store(addr, data, endness=...)` | 底层字节流写接口（可写任意 `BVS`/`BVV`/`bytes`） | **默认大端序（`Iend_BE`）**！适合写字节数组/字符串；写整数/指针务必传 `endness=proj.arch.memory_endness` |
| `state.mem[addr].uint32_t = ...` | 类型化内存视图（类似 C 指针解引用） | **默认跟随目标架构字节序**（x86-64 自动按小端写入），代码可读性极高 |

> [!WARNING]
> **避坑指南（字节序与地址冲突两大高频陷阱）**：
> 1. **`state.memory.store` 的默认大端序陷阱**：如果你在 x86-64 目标上执行 `state.memory.store(addr, claripy.BVV(0x12345678, 32))` 而忘了传 `endness=proj.arch.memory_endness`，`angr` 会按大端字节序把 `12 34 56 78` 写入内存！随后 x86-64 CPU 用小端指令 `mov eax, [addr]` 读出来的值会变成 `0x78563412`，直接导致逻辑全错或 `UNSAT`。记住口诀：**写字节串/字符串不翻转（默认大端正好按字符顺序排放）；写多字节整数和指针必传 `endness=proj.arch.memory_endness`**。
> 2. **模拟缓冲区地址冲突陷阱**：切勿把自定义符号缓冲区随便塞到 `0x400000`–`0x700000` 之间，因为 CLE 加载器往往会把主程序段或 `extern` 虚拟对象映射在该区间！推荐使用 `0x1000000` 这类干净的未映射高地址页，或直接调用 `state.heap.malloc(size)` 动态申请安全堆地址。

### 4. 完整 `angr` 符号内存求解脚本与具象验证

下面编写 `solve_symmem_intro.py`（已通过 Python 3.12 语法校验），演示如何用 `blank_state` + `SimMemory` 跳过 `main` 的全部标准输入解析，直取 `verify_key` 的唯一密钥：

```python
# 文件名：solve_symmem_intro.py
# 运行环境：Python 3.x + angr 9.x（pip install angr）
import angr
import claripy

# 1. 加载本地编译的非 PIE 教学程序（关闭共享库加载可显著提速）
proj = angr.Project("./symmem_intro_lab", auto_load_libs=False)

# 2. 确定静态分析提取的切入地址、成功目标地址与全部早退失败地址
VERIFY_KEY_ADDR = 0x4011B6
FIND_ADDR = 0x4012CF  # mov eax, 0x1（校验通过）
AVOID_ADDRS = [
    0x4011D8,  # buf[0] 不在 'A'..'Z'
    0x401200,  # buf[1] 不在 '0'..'9'
    0x401228,  # buf[2] 不在 'A'..'Z'
    0x401250,  # buf[3] 不在 '0'..'9'
    0x4012BE,  # SBOX 查表摘要不匹配
]

# 3. 构造空白状态，直接空降到 verify_key 入口，并开启未约束内存/寄存器自动补零
state = proj.factory.blank_state(
    addr=VERIFY_KEY_ADDR,
    add_options={
        angr.options.ZERO_FILL_UNCONSTRAINED_MEMORY,
        angr.options.ZERO_FILL_UNCONSTRAINED_REGISTERS,
        angr.options.LAZY_SOLVES,
    },
)

# 4. 创建 4 字节（32 bit）符号位向量，表示待求解的密钥缓冲区内容
sym_key = claripy.BVS("key", 4 * 8)

# 5. 在安全未占用虚拟地址写入符号数据，并补齐 C 字符串结尾 '\x00'
#    注：字符串字节流按默认大端序写入，sym_key 最高 8 位正好落在 BUF_ADDR + 0
BUF_ADDR = 0x1000000
state.memory.store(BUF_ADDR, sym_key)
state.memory.store(BUF_ADDR + 4, claripy.BVV(0, 8))

# 6. 按 System V AMD64 调用约定，把缓冲区指针写入第一参数寄存器 RDI
state.regs.rdi = BUF_ADDR

# 7. 打印当前状态的符号读具象化策略链，观察默认的 Range 策略配置
print("[*] Read strategies:", state.memory.read_strategies)

# 8. 启动符号执行探索
simgr = proj.factory.simulation_manager(state)
simgr.explore(find=FIND_ADDR, avoid=AVOID_ADDRS)

if simgr.found:
    found_state = simgr.found[0]
    # 求解符号位向量并转换为字节串
    solved_bytes = found_state.solver.eval(sym_key, cast_to=bytes)
    print(f"[+] Found key: {solved_bytes.decode('ascii')}")
    # 验证解的唯一性（最多向 Z3 请求 2 个不同解）
    candidates = found_state.solver.eval_upto(sym_key, 2, cast_to=bytes)
    print(f"[*] Solutions (up to 2): {len(candidates)} -> {candidates}")
else:
    print("[-] No valid path found.")
```

在安装有 `angr 9.x` 的环境中运行上述脚本，预期控制台输出如下（其中的唯一解 `R3M9` 已通过本地穷举脚本与真实编译二进制双重验证）：

```text
[*] Read strategies: [<SimConcretizationStrategyRange>, <SimConcretizationStrategyAny>]
[+] Found key: R3M9
[*] Solutions (up to 2): 1 -> [b'R3M9']
```

> 注：在 `angr 9.x` 中，`blank_state` 默认的 `state.memory.read_strategies` 仅包含 `SimConcretizationStrategyRange(1024)` 与 `SimConcretizationStrategyAny()` 两项（默认不包含 `SimConcretizationStrategySolutions`）；上方第 1 行为便于阅读采用简化类名展示，实际直接打印对象列表时会包含完整模块路径与对象内存地址。

接下来，我们直接把求得的 `R3M9` 回填给本地真实编译的 `./symmem_intro_lab` 做**具象验证（Concrete Verification）**（以下为 Linux x86-64 实测输出）：

```bash
$ echo "R3M9" | ./symmem_intro_lab
Enter 4-char key: [+] Access granted!

$ echo "A1B2" | ./symmem_intro_lab
Enter 4-char key: [-] Access denied.
```

---

## 四、深入地址具象化策略链（Concretization Strategies）

在实际逆向任务中，并非所有符号内存访问都像上面 16 项 `SBOX` 那样温顺。如果目标程序里出现了一张 4096 项的查表，或者出现了一段依赖符号下标写入内存的加密状态机（例如 RC4 的 S-Box 置换 `swap(S[i], S[j])`，其中 `j` 由符号密钥累加得出），`angr` 默认的具象化策略就会直接决定你的脚本能否成功出解。

### 1. 责任链执行机制

`SimState` 的内存插件维护了两条独立的有序策略列表：
- `state.memory.read_strategies`：所有符号读地址都从下标 `0` 开始依次询问，**第一个返回有效具体地址列表的策略即刻生效**，后续策略不再执行。
- `state.memory.write_strategies`：所有符号写地址同样按顺序走责任链，但默认规则严格得多，旨在防止单条符号写指令毁掉整块内存镜像。

下表总结了日常逆向中最常打交道的 5 种内置策略（位于 `angr.concretization_strategies`）：

| 策略类名 | 核心行为 | 典型应用场景与注意事项 |
| :--- | :--- | :--- |
| **`SimConcretizationStrategySolutions(limit)`** | 若符号地址的不同可行解数量 $\le \text{limit}$，返回全部精确解；否则放弃交由下一策略 | 适合离散的少量候选地址（例如某指针只可能指向 2 个不同结构体之一） |
| **`SimConcretizationStrategyRange(limit)`** | 计算地址的 `[min, max]` 跨度，若 $\max - \min \le \text{limit}$ 则允许覆盖整段区间 | **查表（S-Box / Jump Table）利器**：256 项甚至 4096 项连续表都可通过调大 `limit` 保留完整精度 |
| **`SimConcretizationStrategySingle`** | 仅允许恰好存在 1 个唯一解时返回，否则放弃 | 常用于检测指针是否已被路径约束唯一锁定 |
| **`SimConcretizationStrategyMax`** | 直接求解并返回当前约束下允许的**最大地址值**（单值） | 默认写策略链的兜底策略；若未约束符号写下标，常把指针坍塌到一个远离目标缓冲区的极端地址 |
| **`SimConcretizationStrategyAny`** | 随意取当前约束下的任意一个可行解（单值） | 默认读策略链末端的兜底策略；若触发了它，说明前序范围策略已溢出，此时极有可能丢解 |

### 2. 安全定制策略链与防御性边界意识

假设你在分析一段包含 256 字节受控数组写入的算法（例如已知 `idx` 必定落在 `0..63` 之间），如果不修改默认写策略，`angr` 会把 `buf[idx] = val` 坍缩到单一地址 `buf[63]`，导致后续读取 `buf[0..62]` 时完全看不到写入效果！此时可以按下面两步安全放宽符号写范围：

```python
import angr
from angr.concretization_strategies import SimConcretizationStrategyRange

# 假设已在核心函数处创建 blank_state，且 idx_sym 是受控偏移变量
# 步骤 1（极其重要）：务必先显式锁定符号索引的合法上界与下界！
state.solver.add(idx_sym >= 0)
state.solver.add(idx_sym < 64)

# 步骤 2：在写策略链最前端插入最大跨度 64 的范围策略，
#         或者在创建 state 时加入 angr.options.SYMBOLIC_WRITE_ADDRESSES
state.memory.write_strategies.insert(0, SimConcretizationStrategyRange(64))
```

> [!TIP]
> **蓝队与漏洞分析视角衔接**：从软件安全审计的角度看，当你故意**不**人为收紧外部输入索引，并观察 `angr` 是否在写操作时触发 `SimConcretizationStrategyMax` 或探测出超出缓冲区大小的 `max(addr)`，这恰恰是利用符号执行自动发现**越界写（Out-of-Bounds Write）**与**任意地址写（Arbitrary Write）**漏洞的核心原理之一！在安全评估与加固中，只要编译器/源码对下标执行了严格的边界校验（如 `if (idx >= BUF_SIZE) return -1;`），符号执行器就能形式化证明该写操作无法逃逸出安全内存区域。

本课为你打通了符号内存的底层架构与核心概念。下一课（第 14 课 `04 SymMem 02 moon`）将进入时长 24 分钟的综合实战演练：面对开启 PIE、包含前置输入解析、结构体指针参数与环状查表约束的复杂二进制，手把手走完从静态侦察、符号内存搭建、排障调优到具象验证的完整闭环。

---

## 课后动手小练习

### 练习 1：辨析字节序大坑

假设你在 x86-64 小端序二进制的 `blank_state` 中，需要往结构体地址 `0x1001000` 写入一个 `uint32_t magic = 0x4D4F4F4E`（即 ASCII `"MOON"` 对应的 32 位整数值）。下面两行写法有什么本质区别？哪一行在目标程序执行 `cmp DWORD PTR [rsi], 0x4d4f4f4e` 时会通过？

```python
# 写法 A
state.memory.store(0x1001000, claripy.BVV(0x4D4F4F4E, 32))

# 写法 B
state.memory.store(0x1001000, claripy.BVV(0x4D4F4F4E, 32), endness=proj.arch.memory_endness)
```

<details><summary>点击查看参考答案与解析</summary>

**正确答案：写法 B 会通过，写法 A 会导致比较失败！**

**原理解析**：
1. `state.memory.store()` 在不显式指定 `endness` 时，默认以**大端序（`Iend_BE`）**把位向量按从高字节到低字节的顺序写入内存。因此写法 A 会在 `0x1001000..0x1001003` 依次写入 `4D 4F 4F 4E`。
2. 当 x86-64 小端序 CPU 执行 `mov eax, DWORD PTR [rsi]` 读取这 4 个字节时，低地址字节被当成最低有效字节（LSB），因此 `eax` 得到的是 `0x4E4F4F4D`，与 `0x4D4F4F4E` 不相等！
3. 写法 B 显式传入 `endness=proj.arch.memory_endness`（在 x86-64 上等于 `archinfo.Endness.LE` / `'Iend_LE'`），`angr` 自动翻转字节序，在内存中正确写入 `4E 4F 4F 4D`，CPU 读回 `eax == 0x4D4F4F4E`，比较精准命中。
4. 另一种等价且更不易出错的写法是使用类型化视图：`state.mem[0x1001000].uint32_t = 0x4D4F4F4E`。

</details>

### 练习 2：为什么符号读默认用 `Range(1024)`，而符号写却不敢直接放开？

请结合内存状态表示，简述如果将 `SimConcretizationStrategyRange(1024)` 无条件加入未约束符号写的策略链，会对符号执行造成什么后果。

<details><summary>点击查看参考答案与解析</summary>

**参考解析**：
1. **符号读是只读的（无副作用）**：读取一个范围为 $K$ 的符号地址，只会产生一棵包含 $K$ 个分支的 `ITE` 表达式赋给目标寄存器，**不会修改 `SimMemory` 里的任何字节**，对后续内存读写没有级联污染。
2. **符号写会修改并污染内存**：如果一条符号写向多达 1024 个候选地址写入符号值，那么这 1024 个字节在内存里全都会变成条件 `ITE(write_addr == a_i, new_val, old_val)`。如果随后循环里又发生 10 次类似的符号写，每次都要叠加在之前的 `ITE` 树之上，内存表达式的体积和 Z3 求解复杂度会以指数级暴涨，迅速耗尽内存或导致求解器超时卡死。
3. **工程准则**：只有在确认索引已经被约束在一个很小且安全的区间（例如 16~256 字节的受控小数组）时，才应为写操作局部启用 `SimConcretizationStrategyRange` 或 `SYMBOLIC_WRITE_ADDRESSES`。

</details>

### 练习 3：动手改造 `symmem_intro_lab.c` 体验符号范围约束

尝试将本文 `symmem_intro_lab.c` 中的 `verify_key` 删去前 4 行 `'A'..'Z'` / `'0'..'9'` 范围判断，重新编译后思考：如果 `angr` 脚本也不手动给 `sym_key` 加任何字符约束，直接运行 `eval_upto(sym_key, 5, cast_to=bytes)`，可能会观察到什么现象？为什么？

<details><summary>点击查看参考答案与解析</summary>

**现象与原因分析**：
1. 删去 `buf[i]` 的字符范围判断后，每个字节的合法定义域从 26 个字母或 10 个数字扩大到了全部 256 个字节值（`0x00`–`0xFF`）。
2. 由于 `(SBOX[(b ^ k) & 0x0F] + b) & 0xFF` 在 256 个字节上的映射不再保证双射，某些位置上可能存在除 `'R'`/`'3'`/`'M'`/`'9'` 之外的**非可打印字节碰撞解**（例如高位字节 `0x80..0xFF` 或控制字符 `0x00..0x1F`）。
3. 此时 `eval_upto` 会返回多个候选解，甚至第一个默认解就是无法从键盘输入的乱码字节——这正是逆向符号执行中极常见的**欠约束（Under-constraining）**现象。解决办法是在 `angr` 脚本中用 `for b in sym_key.chop(8): state.solver.add(b >= 0x20, b <= 0x7E)` 显式补齐输入域约束，我们将在下一课实战中完整演练这一技巧。

</details>

<!-- NEXT_STEP_NAV_START -->
---

> ⬅️ 上一课：[“零手动逆向”的符号求解范式：无硬编码地址探索、标准输出谓词与黑盒边界](./12-re3201-03-angr-06-no-rev.md) ｜ 📖 [本课目录](./README.md) ｜ ➡️ 下一课：[符号内存实战拆解：复杂二进制校验与状态注入全流程](./14-re3201-04-symmem-02-moon.md)
