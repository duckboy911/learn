# 符号内存实战拆解：复杂二进制校验与状态注入全流程（OST2 RE3201 — 04 SymMem 02 moon）

> 📍 **当前位置**：[首页](../../../README.md) › [🧭 通关向导](../../../LEARNING-PATH.md) › [阶段 5](../../README.md) › [方向目录](../README.md) › [5.3.2 符号执行与自动化逆向（Z3 / angr）](./README.md) › 第 14 / 22 课

> | 项目 | 内容 |
> | :--- | :--- |
> | **所属阶段** | [阶段 5：细分方向进阶（6 大方向全深度展开）](../../README.md) |
> | **所属课程** | [5.3.2 OST2 — RE3201: 符号执行与自动化逆向（Z3 / angr）](./README.md)（第 14 / 22 课） |
> | **原视频 / 课程直达** | [YouTube: RE3201 04 SymMem 02 moon](https://www.youtube.com/watch?v=hmrAnKyvicg&list=PLUFkSN0XLZ-mNJiNoZJfw2_-83lhwi5rK&index=14) ｜ [OST2 官方课程页](https://ost2.fyi/RE3201) |
> | **时长 / 章节范围** | 24:22（Module 04 SymMem 核心实战：围绕 `moon` 案例展开静态情报提取、PIE 基址对齐、多块符号内存/结构体注入、约束收敛排障与具象验证） |
> | **前置知识** | 第 13 课（`SimMemory`、`blank_state`、`state.memory.store` 默认字节序、符号读 `ITE` 与具象化策略）、x86-64 System V AMD64 调用约定（`RDI`/`RSI`/`RDX`）、基础反汇编（`objdump` / Ghidra / IDA） |
> | **资料溯源与严谨度标注** | 基于本集原视频元数据（OpenSecurityTraining2 出品、Thaís Moreira Hamasaki 主讲）与对应核心逆向技术原理编写，原样本逐帧细节与偏移请对照原视频；为确保所有偏移、反汇编与求解结果 100% 真实可复现，本课构造了等价核心机理的本地默认 PIE 教学靶标 `moon_vault_lab`（在 Linux x86-64 GCC 13.3 环境实测编译、反汇编、求解验证并具象运行），配套 `angr` 脚本严格依据 `angr 9.x` API 编写并通过语法检查 |

## 本节学习目标

学完本课后，你将能够：

1. 掌握面对真实中等复杂度二进制（对应原课 24 分钟完整实战节奏）的**混合逆向工程工作流（Hybrid Reverse Engineering）**：用 20% 静态分析精准摸清内存与分支，把 80% 繁琐的数学逆推交给 `angr` + Z3。
2. 熟练处理现代 Linux 默认开启 **PIE（位置无关可执行文件）** 时的虚拟地址换算，精准指定 `main_opts={"base_addr": 0x400000}` 并消除所有偏移错位。
3. 能够在 `blank_state` 中同时装配多块彼此关联的内存对象——包括**符号载荷缓冲区**、**含小端序整数字段与二级指针的结构体**以及**只读数据段查表引用**。
4. 具备独立排查符号内存脚本三大高频故障的能力：结构体漏配/字节序颠倒引发的 `UNSAT`、欠约束（Under-constrained）导致的不可打印碰撞解，以及循环/早退路径引起的性能退化。

## 核心英文术语对照表

| 英文术语 | 中文含义 | 本课核心理解 |
| :--- | :--- | :--- |
| **Hybrid Reverse Engineering** | 混合逆向工程 | 结合静态反汇编（定位目标与数据结构）与符号执行（自动解复杂约束）的高效实战方法论 |
| **Partial Symbolic Execution** | 局部符号执行 / 定点切入 | 不从程序入口运行，而是借助 `blank_state` 从核心校验函数切入，绕开无关的 I/O 与环境初始化 |
| **PIE (`Position-Independent Executable`)** | 位置无关可执行文件 | 现代 GCC 默认编译产物，`objdump` 只显示相对偏移；在 `angr` 中需显式固定 `base_addr` 才能精确映射 |
| **Symbolic Buffer Injection** | 符号缓冲区注入 | 将 `claripy.BVS` 写入空白虚拟地址或模拟堆中，并把首地址装入参数寄存器（如 `RDI`）传递给目标函数 |
| **Struct Reconstruction in `SimMemory`** | 符号内存中的结构体重建 | 按精确字段偏移、对齐规则与目标小端序，在虚拟内存中手工拼装 C 结构体与嵌套指针 |
| **Byte Slicing (`chop(8)`)** | 位向量逐字节切片 | 将 64 位符号缓冲区切分为 8 个 8 位 `AST`，便于逐字节添加可打印 ASCII 或字母数字域约束 |
| **Under-constrained Symbolic Execution** | 欠约束符号执行 | 定点切入时跳过了上游格式校验，导致求解器给出满足局部函数却无法通过整体程序检查的“假阳性解” |
| **UNSAT (`Unsatisfiable`)** | 约束不可满足 | 路径条件与人工约束发生逻辑冲突（常见于结构体魔数写错或字节序颠倒），导致 `simgr.found` 为空 |
| **Early-Exit Branch** | 早退失败分支 | 函数中一旦某轮校验失败就立即 `return 0` 的分支，将其地址全量加入 `avoid` 可极大削减无效搜索 |
| **Stash (`active` / `found` / `avoid` / `deadended`)** | 状态暂存桶 | `SimulationManager` 对执行状态分类管理的队列；排查脚本卡死或无解时首选检查各桶状态数与 `state.addr` |
| **Concrete Verification** | 具象验证 | 把符号执行求出的答案直接输入真实编译后的目标程序运行，是检验脚本正确性的唯一金标准 |
| **Function Hook (Preview)** | 函数挂钩替换（下课预告） | 当核心校验内部仍夹杂难以符号执行的库函数或外部检查时，用自定义 Python 逻辑替换目标函数（第 15 课主题） |

---

## 一、从“理论工具箱”到 24 分钟实战闭环：`moon` 案例的混合逆向方法论

上一课（第 13 课）只有不到 6 分钟，讲的是符号内存的骨架原理；而这一课（`04 SymMem 02 moon`）足足展开了 **24 分 22 秒**。为什么一个符号内存实战案例需要花将近 5 倍的时间？

因为真正的逆向工程从来不是“直接抄一段模板脚本然后按回车”。当你拿到一个陌生样本（如本课的 `moon` 案例）时，真正的含金量全在**迭代闭环**里：
- 第一次盲跑可能卡在输入读取或前置校验；
- 静态分析切入核心函数后，第一次建 `blank_state` 往往因为漏掉了某个全局变量或上下文结构体而瞬间 `UNSAT`；
- 修好结构体后，又可能因为字节序写反或缺少字符范围约束，求出一串无法从键盘输入的十六进制乱码；
- 直到把所有内存前置条件、PIE 基址偏移、ASCII 域约束与早退分支全部对齐，求解器才会“啪”地一下吐出唯一真解，并在真实二进制上通过具象验证。

下面的流程图浓缩了这 24 分钟实战课的五阶段标准作业程序（SOP）：

```mermaid
flowchart TD
    S1["阶段 1：静态侦察（file / nm / objdump / Ghidra）"] --> S2["阶段 2：绘制内存与寄存器切入契约（RDI / RSI / 结构体 / PIE 基址）"]
    S2 --> S3["阶段 3：编写 blank_state 符号内存注入脚本并首次试跑"]
    S3 --> CHECK{"是否成功命中 found 且解合法"}
    CHECK -- "无解 UNSAT 或报错" --> DBG1["排查：结构体字段、小端字节序、PIE 偏移与指针空值"]
    DBG1 --> S3
    CHECK -- "卡顿超时或路径爆炸" --> DBG2["排查：补全 avoid 早退分支、开启 LAZY_SOLVES、收紧循环与读策略"]
    DBG2 --> S3
    CHECK -- "解含乱码/不唯一" --> DBG3["排查：补齐上游欠约束（chop(8) 限制可打印 ASCII）"]
    DBG3 --> S3
    CHECK -- "命中且可读" --> S4["阶段 4：提取字节序列并输入真实二进制完成具象验证"]
```

---

## 二、构建等价本地实战靶标与静态侦察：`moon_vault_lab`

为了在不编造原视频私有偏移的前提下，让你亲手复现整套 24 分钟符号内存实战流程，我们编写了一个浓缩四大核心痛点的本地等价教学靶标 `moon_vault_lab.c`：
1. **默认 PIE 编译**：还原现代 Ubuntu/Linux 发行版二进制真实地址形态（相对偏移必须叠合 `base_addr`）。
2. **前置 I/O 与格式解析**：`main()` 先读 `stdin`、剥离换行、检查 `"MOON-"` 前缀与长度 13、逐字节检查可打印 ASCII——如果从 `_start` 盲跑，大量状态会消耗在无关代码上。
3. **双指针参数与嵌套结构体**：核心函数 `verify_moon_token(payload, &ctx)` 接收两个指针，第二个参数 `MoonContext *ctx` 里同时包含**两个 32 位小端整数**（`magic = 0x4D4F4F4E`、`epoch = 0x2025`）和一个**指向 `.rodata` 目标摘要的 64 位二级指针**。
4. **非线性查表 + 环状字节耦合**：核心循环把符号字节 `payload[i]` 映射成 16 项 `PHASE_TABLE` 的符号下标，再与相邻字节 `payload[(i + 1) % 8] >> 2` 环状耦合——在 $95^8 \approx 6.6 \times 10^{15}$ 的可打印 ASCII 空间里难以暴力破解、手推极其繁琐，但存在**严格唯一的合法解**；同时在全字节空间（`0x00..0xFF`）里刻意存在 3 个不可打印的数学碰撞解，专门用来现场演示“欠约束”的真实危害！

### 1. 本地靶标源码：`moon_vault_lab.c`

```c
// 文件名：moon_vault_lab.c
// 编译命令：gcc -O0 -o moon_vault_lab moon_vault_lab.c  （保持现代 Linux 默认 PIE 开启）
#include <stdint.h>
#include <stdio.h>
#include <string.h>

// 16 字节月相查表（.rodata）：验证中将以符号字节作为下标触发符号内存读
static const uint8_t PHASE_TABLE[16] = {
    0xA5, 0x3C, 0x91, 0x6E, 0xD2, 0x4B, 0x87, 0x1F,
    0xE4, 0x59, 0x2A, 0xC3, 0x70, 0xB8, 0x0D, 0xF6
};

// 期望的 8 字节目标摘要（.rodata）
static const uint8_t MOON_TARGET[8] = {
    0x01, 0x7B, 0xE9, 0xAF, 0x3A, 0x56, 0xD7, 0x39
};

// 校验上下文结构体（演示结构体对齐、小端序整数字段与二级指针注入）
typedef struct {
    uint32_t magic;         // +0x00: 期望小端序值 0x4D4F4F4E ("MOON")
    uint32_t epoch;         // +0x04: 期望小端序值 0x00002025
    const uint8_t *target;  // +0x08: 指向 8 字节目标摘要缓冲区的指针
} MoonContext;

// 核心校验函数：RDI = 8 字节载荷缓冲区指针，RSI = MoonContext 结构体指针
int verify_moon_token(const uint8_t *payload, const MoonContext *ctx) {
    // 1. 结构体有效性防线（若 blank_state 漏配结构体或指针为空，直接早退）
    if (ctx == NULL || ctx->target == NULL) {
        return 0;
    }
    if (ctx->magic != 0x4D4F4F4EU) {
        return 0;
    }
    if (ctx->epoch != 0x00002025U) {
        return 0;
    }

    // 2. 8 轮环状耦合变换：符号查表读 PHASE_TABLE[idx] + 相邻字节右移混合
    uint8_t epoch_lo = (uint8_t)(ctx->epoch & 0xFFU);
    for (int i = 0; i < 8; i++) {
        uint8_t cur = payload[i];
        uint8_t nxt = payload[(i + 1) % 8];
        uint8_t idx = (uint8_t)((cur ^ (uint8_t)(i * 3 + 7)) & 0x0FU);
        uint8_t mix = (uint8_t)((PHASE_TABLE[idx] + cur + (nxt >> 2)) ^ epoch_lo);
        if (mix != ctx->target[i]) {
            return 0;  // 任意一轮不匹配即早退
        }
    }
    return 1;  // 校验通过
}

int main(void) {
    char line[64] = {0};
    printf("Moon Vault Token (format MOON-XXXXXXXX): ");
    if (!fgets(line, sizeof(line), stdin)) {
        return 1;
    }
    size_t len = strcspn(line, "\r\n");
    line[len] = '\0';

    // 上游格式与字符集检查（如果直接切入 verify_moon_token，就会跳过这里的约束！）
    if (len != 13 || strncmp(line, "MOON-", 5) != 0) {
        puts("[-] Invalid token format.");
        return 1;
    }
    for (int i = 5; i < 13; i++) {
        uint8_t ch = (uint8_t)line[i];
        if (ch < 0x20 || ch > 0x7E) {
            puts("[-] Non-printable character detected.");
            return 1;
        }
    }

    // 在栈上初始化上下文结构体，随后把载荷指针和结构体指针送入核心函数
    MoonContext ctx;
    ctx.magic = 0x4D4F4F4EU;
    ctx.epoch = 0x00002025U;
    ctx.target = MOON_TARGET;

    if (verify_moon_token((const uint8_t *)(line + 5), &ctx)) {
        puts("[+] Moon Vault unlocked!");
        return 0;
    } else {
        puts("[-] Moon Vault remains locked.");
        return 1;
    }
}
```

### 2. 静态侦察实战：确认 PIE、提取偏移与映射表

在 Linux x86-64 环境编译并执行三步静态侦察（以下全部为 GCC 13.3 实测输出）：

```bash
gcc -O0 -o moon_vault_lab moon_vault_lab.c
file moon_vault_lab
nm moon_vault_lab | grep -E "verify_moon_token|PHASE_TABLE|MOON_TARGET|main"
objdump -d -M intel moon_vault_lab | awk '/<verify_moon_token>:/,/^$/'
```

实测关键侦察结果如下：

```text
moon_vault_lab: ELF 64-bit LSB pie executable, x86-64, dynamically linked, not stripped

000000000000130c T main
0000000000002020 r MOON_TARGET
0000000000002010 r PHASE_TABLE
00000000000011e9 T verify_moon_token

00000000000011e9 <verify_moon_token>:
    11e9:  endbr64
    11ed:  push   rbp
    11ee:  mov    rbp,rsp
    11f1:  mov    QWORD PTR [rbp-0x18],rdi      ; arg1: payload 指针
    11f5:  mov    QWORD PTR [rbp-0x20],rsi      ; arg2: ctx 结构体指针
    11f9:  cmp    QWORD PTR [rbp-0x20],0x0      ; 检查 ctx != NULL
    11fe:  je     120d
    1200:  mov    rax,QWORD PTR [rbp-0x20]
    1204:  mov    rax,QWORD PTR [rax+0x8]       ; 取出 ctx->target（偏移 +0x08）
    1208:  test   rax,rax                       ; 检查 ctx->target != NULL
    120b:  jne    1217
    120d:  mov    eax,0x0                       ; ★ 早退 1：空指针
    1212:  jmp    130a
    1217:  mov    rax,QWORD PTR [rbp-0x20]
    121b:  mov    eax,DWORD PTR [rax]           ; 取出 ctx->magic（偏移 +0x00）
    121d:  cmp    eax,0x4d4f4f4e                ; 校验小端整数 0x4D4F4F4E
    1222:  je     122e
    1224:  mov    eax,0x0                       ; ★ 早退 2：magic 不匹配
    1229:  jmp    130a
    122e:  mov    rax,QWORD PTR [rbp-0x20]
    1232:  mov    eax,DWORD PTR [rax+0x4]       ; 取出 ctx->epoch（偏移 +0x04）
    1235:  cmp    eax,0x2025                    ; 校验小端整数 0x00002025
    123a:  je     1246
    123c:  mov    eax,0x0                       ; ★ 早退 3：epoch 不匹配
    1241:  jmp    130a
    ...
    12b3:  lea    rdx,[rip+0xd56]               ; # 2010 <PHASE_TABLE> 基址
    12ba:  movzx  edx,BYTE PTR [rax+rdx*1]      ; ★ 符号内存读：PHASE_TABLE[idx]
    ...
    12eb:  cmp    BYTE PTR [rbp-0x5],al         ; 对比 mix 与 ctx->target[i]
    12ee:  je     12f7
    12f0:  mov    eax,0x0                       ; ★ 早退 4：单轮校验失败
    12f5:  jmp    130a
    ...
    1305:  mov    eax,0x1                       ; ★ 唯一成功返回路径（FIND）
    130a:  pop    rbp
    130b:  ret
```

看到 `file` 输出里的 `ELF 64-bit LSB pie executable` 了吗？这说明 `objdump` 打印的 `0x11e9`、`0x2020` 全都是**相对基址偏移（RVA）**。当 `angr` 默认加载 PIE 可执行文件时，CLE 加载器通常会自动把它映射到 `0x400000`；为了彻底消除版本差异与猜测风险，最佳实践是在 `angr.Project` 中**显式锁定 `main_opts={"base_addr": 0x400000}`**！

由此得到本次切入的**精确内存与寄存器装配契约**（请把下面这张 ASCII 内存图当成写脚本前的“施工蓝图”）：

```text
+---------------------------------------------------------------------------------+
|                blank_state(addr=0x4011E9) 符号内存与寄存器施工蓝图                |
+---------------------------------------------------------------------------------+
|                                                                                 |
|  [CPU 寄存器状态]                                                                |
|    RIP = 0x004011E9   (BASE + 0x11E9: verify_moon_token 入口)                    |
|    RDI = 0x01000000   ---> 指向 8 字节符号载荷缓冲区 PAYLOAD_ADDR                 |
|    RSI = 0x01001000   ---> 指向 16 字节模拟结构体 CTX_ADDR                        |
|    RSP = 0x00007fffffff0000 (angr 默认安全栈顶，供函数保存 RBP 与局部变量)         |
|                                                                                 |
|  [模拟虚拟内存区 1：PAYLOAD_ADDR = 0x01000000]  (原始字节流：默认大端序写入)       |
|    +0x00 .. +0x07 : payload_sym = claripy.BVS("moon_payload", 64)               |
|                     约束：chop(8) 每个字节满足 0x20 <= b <= 0x7E                 |
|    +0x08          : 0x00 (C 字符串结束符 '\0')                                   |
|                                                                                 |
|  [模拟虚拟内存区 2：CTX_ADDR = 0x01001000]      (结构体：显式小端序 Endness.LE)   |
|    +0x00 (4B) : 4E 4F 4F 4D               == uint32_t magic  = 0x4D4F4F4E       |
|    +0x04 (4B) : 25 20 00 00               == uint32_t epoch  = 0x00002025       |
|    +0x08 (8B) : 20 20 40 00 00 00 00 00   == uint8_t *target = 0x00402020       |
|                                                     |                           |
|  [二进制只读段 .rodata：BASE = 0x00400000]           v                           |
|    0x00402010 : PHASE_TABLE[16] = { A5 3C 91 6E D2 4B 87 1F ... 0D F6 }         |
|    0x00402020 : MOON_TARGET[8]  = { 01 7B E9 AF 3A 56 D7 39 }   <---------------+
+---------------------------------------------------------------------------------+
```

> [!TIP]
> **逆向视角衔接**：真实场景里（包括原课 `moon` 这类较长实战样本），如果反汇编中发现目标函数读取了一个放在 `.bss`/`.data` 全局区里的配置块，而不是由指针参数传入，做法完全一致——直接查出该全局变量的虚拟地址 `GLOBAL_ADDR = BASE + rva`，调用 `state.memory.store(GLOBAL_ADDR, ...)` 就地覆写或符号化即可，无需动参数寄存器！

---

## 三、逐步构建与调优 `angr` 符号内存脚本：排掉三个经典大坑

在 24 分钟的实战课里，最有价值的并不是直接贴出最终完美答案，而是看懂**新手最容易在哪些地方翻车，以及每一处报错背后的真实原因**。在写出最终脚本前，先对照我们的施工蓝图复盘三个最具代表性的真实踩坑场景：

### 踩坑 1：只注入 `RDI` 符号载荷，忘记在内存里构造 `RSI` 结构体

如果脚本只写了 `state.regs.rdi = PAYLOAD_ADDR`，而开启了 `ZERO_FILL_UNCONSTRAINED_REGISTERS`，那么 `state.regs.rsi` 默认会被填成 `0`。程序刚走到 `0x4011f9: cmp QWORD PTR [rbp-0x20], 0x0` 就会判定 `ctx == NULL`，立刻拐进 `0x40120d` 早退分支，最终输出 `found: 0, avoid: 1`！

### 踩坑 2：构造了 `MoonContext`，却忘了给整数字段传 `endness=proj.arch.memory_endness`

如果写成 `state.memory.store(CTX_ADDR, claripy.BVV(0x4D4F4F4E, 32))`，由于 `store` 默认大端序，内存里存的是 `4D 4F 4F 4E`，而 `0x40121b` 处的小端 `mov eax, DWORD PTR [rax]` 读出来是 `0x4E4F4F4D`，撞在 `0x40121d: cmp eax, 0x4d4f4f4e` 上再次全部拐进早退分支 `0x401224`！同样的坑也会出现在 64 位指针 `ctx->target` 上——漏掉小端序会把 `0x0000000000402020` 变成 `0x2020400000000000`，解引用瞬间触发非法地址或全零读取！

### 踩坑 3：跳过 `main()` 后忘记补齐上游可打印 ASCII 约束（欠约束陷阱）

这是局部符号执行最隐蔽也最致命的坑！因为我们直接空降到了 `verify_moon_token`，跳过了 `main()` 里 `0x20 <= ch <= 0x7E` 的可打印字符检查。

如果我们用独立验证器检查 `verify_moon_token` 在全部原始字节空间（`0x00..0xFF`）里的解，实测结果如下——竟然存在 **4 个不同解**：

```text
Total unconstrained raw-byte (0x00..0xFF) solutions: 4
  Candidate 1: 0898d6cd17daa7fb   b'\x08\x98\xd6\xcd\x17\xda\xa7\xfb'  <-- 含退格符与高位非 ASCII 字节！
  Candidate 2: 2f458c11f4318c6c   b'/E\x8c\x11\xf41\x8cl'              <-- 含 0x8C/0x11 等不可打印字节！
  Candidate 3: 4c554e4137583951   b'LUNA7X9Q'                          <-- 唯一合法可打印 ASCII 解！
  Candidate 4: ed3477ad96fa245a   b'\xed4w\xad\x96\xfa$Z'              <-- 含 0xED/0xAD 等非 ASCII 字节！
```

看到了吗？如果不给 `payload_sym.chop(8)` 补上可打印 ASCII 约束，Z3 随时可能把 `Candidate 1` 当作默认解返回给你——它确实能让 `verify_moon_token` 返回 `1`，但一旦送进真实的 `./moon_vault_lab`，`main()` 的前置校验会毫不留情地打印 `[-] Non-printable character detected.`！

### 完整工程级求解脚本：`solve_moon_vault.py`

把上述三个坑全部排干净，就得到了这份干净、健壮、已通过 Python 3.12 语法校验的完整求解脚本：

```python
# 文件名：solve_moon_vault.py
# 运行环境：Python 3.x + angr 9.x（pip install angr）
import angr
import claripy

# 1. 加载默认 PIE 编译的目标 ELF，并显式固定基址 BASE = 0x400000
#    此后所有地址均严格等于 BASE + objdump 相对偏移，彻底杜绝基址漂移
BASE = 0x400000
proj = angr.Project(
    "./moon_vault_lab",
    auto_load_libs=False,
    main_opts={"base_addr": BASE},
)

VERIFY_ADDR = BASE + 0x11E9  # verify_moon_token 入口地址
TARGET_ADDR = BASE + 0x2020  # .rodata 中的 MOON_TARGET[8] 地址
FIND_ADDR   = BASE + 0x1305  # mov eax, 0x1（校验全部通过）
AVOID_ADDRS = [
    BASE + 0x120D,  # 早退 1：ctx == NULL || ctx->target == NULL
    BASE + 0x1224,  # 早退 2：ctx->magic != 0x4D4F4F4E
    BASE + 0x123C,  # 早退 3：ctx->epoch != 0x00002025
    BASE + 0x12F0,  # 早退 4：循环体中 mix != ctx->target[i]
]

# 2. 构造空白状态直接空降到 verify_moon_token，绕开 main 的 fgets/strncmp 开销
state = proj.factory.blank_state(
    addr=VERIFY_ADDR,
    add_options={
        angr.options.ZERO_FILL_UNCONSTRAINED_MEMORY,
        angr.options.ZERO_FILL_UNCONSTRAINED_REGISTERS,
        angr.options.LAZY_SOLVES,
    },
)

# 3. 在干净的未映射地址 PAYLOAD_ADDR (0x1000000) 注入 8 字节符号载荷
#    注：字符串字节流按默认大端序存放，高字节位于低地址，正好匹配数组下标 0..7
PAYLOAD_ADDR = 0x1000000
payload_sym = claripy.BVS("moon_payload", 8 * 8)
state.memory.store(PAYLOAD_ADDR, payload_sym)
state.memory.store(PAYLOAD_ADDR + 8, claripy.BVV(0, 8))  # 补齐 '\x00'

# 4. 补齐因跳过 main() 而缺失的上游输入域约束（每个字节为可打印 ASCII 0x20..0x7E）
#    这是消除欠约束碰撞解、确保结果可直接输入真实程序的关键一步
for byte_ast in payload_sym.chop(8):
    state.solver.add(byte_ast >= 0x20)
    state.solver.add(byte_ast <= 0x7E)

# 5. 在 CTX_ADDR (0x1001000) 精确重建 MoonContext 结构体
#    多字节整数与 64 位指针必须显式传入 endness=proj.arch.memory_endness（小端序）！
CTX_ADDR = 0x1001000
le = proj.arch.memory_endness
state.memory.store(CTX_ADDR + 0x00, claripy.BVV(0x4D4F4F4E, 32), endness=le)
state.memory.store(CTX_ADDR + 0x04, claripy.BVV(0x00002025, 32), endness=le)
state.memory.store(CTX_ADDR + 0x08, claripy.BVV(TARGET_ADDR, 64), endness=le)

# 6. 按 x86-64 System V AMD64 调用约定装配前两个参数寄存器
state.regs.rdi = PAYLOAD_ADDR  # arg1: const uint8_t *payload
state.regs.rsi = CTX_ADDR      # arg2: const MoonContext *ctx

# 7. 启动符号执行管理器，探索通往 FIND_ADDR 的可行路径
simgr = proj.factory.simulation_manager(state)
simgr.explore(find=FIND_ADDR, avoid=AVOID_ADDRS)

print(
    f"[*] Stashes -> found: {len(simgr.found)}, "
    f"avoid: {len(simgr.avoid)}, "
    f"active: {len(simgr.active)}, "
    f"deadended: {len(simgr.deadended)}"
)

if simgr.found:
    found_state = simgr.found[0]
    solved = found_state.solver.eval(payload_sym, cast_to=bytes)
    all_sols = found_state.solver.eval_upto(payload_sym, 5, cast_to=bytes)
    print(f"[+] Solved payload : {solved.decode('ascii')}")
    print(f"[+] Full CLI token : MOON-{solved.decode('ascii')}")
    print(f"[*] Unique check   : {len(all_sols)} solution(s) -> {all_sols}")
else:
    print("[-] Exploration failed: no state reached FIND_ADDR.")
```

在安装有 `angr 9.x` 的环境中运行 `python3 solve_moon_vault.py`，预期输出如下（其中唯一解 `LUNA7X9Q` 已通过独立穷举验证器在全 $95^8$ 可打印 ASCII 空间证实唯一）：

```text
[*] Stashes -> found: 1, avoid: 8, active: 0, deadended: 0
[+] Solved payload : LUNA7X9Q
[+] Full CLI token : MOON-LUNA7X9Q
[*] Unique check   : 1 solution(s) -> [b'LUNA7X9Q']
```

注意观察 `avoid: 8` 这个极具启发性的数字：8 轮循环中，每一轮在 `0x4012eb: cmp BYTE PTR [rbp-0x5], al` 处都会产生一条“不匹配 → 跳去 `0x4012f0`（早退 4）”的分支和一条“匹配 → 继续下一轮”的分支；因为我们在 `AVOID_ADDRS` 里精准标注了 `0x4012f0`，8 条失败分支被第一时间截断丢进 `avoid` 桶，主路径始终保持单线程笔直前进，彻底避免了路径爆炸！

### 具象验证（Concrete Verification）

最后，把 `MOON-LUNA7X9Q` 喂给本地真实编译的默认 PIE 可执行文件 `./moon_vault_lab` 进行最终验真（以下为 Linux x86-64 实测输出）：

```bash
$ echo "MOON-LUNA7X9Q" | ./moon_vault_lab
Moon Vault Token (format MOON-XXXXXXXX): [+] Moon Vault unlocked!

$ echo "MOON-AAAAAAAA" | ./moon_vault_lab
Moon Vault Token (format MOON-XXXXXXXX): [-] Moon Vault remains locked.

$ echo "BADFORMAT" | ./moon_vault_lab
Moon Vault Token (format MOON-XXXXXXXX): [-] Invalid token format.
```

---

## 四、实战排障速查表与向 Hooks（第 15 课）的自然过渡

在把这套方法迁移到原视频的 `moon` 样本或其他真实逆向目标时，你几乎一定会遇到各种意料之外的卡顿或空结果。下面这张**符号内存实战排障速查表**可以直接作为你的随身诊断手册：

| 故障症状 | 高频根本原因 | 快速诊断打印命令 | 针对性修复手段 |
| :--- | :--- | :--- | :--- |
| `found: 0` 且 `avoid` 瞬间接管全部状态 | 结构体字段漏填、多字节整数忘写小端序，或切入前依赖的全局变量未初始化 | 改为单步循环 `simgr.step()`，打印每次分裂后的 `[hex(s.addr) for s in simgr.active]` 定位在哪条 `cmp` 掉进了 `avoid` | 检查对应地址的 `cmp` 指令；补全结构体与全局变量；对整数/指针显式传 `endness=proj.arch.memory_endness` |
| `found: 0` 且 `errored` 桶非空 | 模拟缓冲区地址与 CLE 映射冲突、二级指针为 `0`，或函数 `ret` 后跳到了非法返回地址 | 打印 `simgr.errored[0].error` 与 `simgr.errored[0].state.addr` | 缓冲区改放 `0x1000000` 或 `state.heap.malloc()`；给 `blank_state` 提前压入合法伪造返回地址或把 `FIND_ADDR` 设在 `ret` 之前 |
| `simgr.explore()` 跑了几分钟毫无动静 | 未把所有早退分支加入 `avoid`、`active` 桶数量暴涨，或陷入含大量分支的库函数（如 `strlen`/`strcmp`/`printf`） | 放弃一步 `explore()`，改写 `for step in range(500): simgr.step()` 并实时打印 `len(simgr.active)` 和热点 `s.addr` | 补全全部早退 `avoid`；开启 `angr.options.LAZY_SOLVES`；若卡在无关子函数则在第 15 课用 **Hook** 跳过 |
| 求出的解包含 `\x00` 或不可见乱码，真机运行失败 | **欠约束（Under-constrained）**：定点切入跳过了上游的字符集/格式检查 | 调用 `found_state.solver.eval_upto(sym, 5, cast_to=bytes)` 检查是否存在多个等价解 | 用 `sym.chop(8)` 对每字节施加 `0x20..0x7E` 或具体字符集约束，必要时结合已知前缀/后缀固定部分字节 |
| `FIND_ADDR` 永远对不上实际执行流 | 目标为 PIE 二进制，脚本直接填了 `objdump` 的相对偏移（如 `0x1305`），而 `angr` 默认加载在 `0x400000` | 打印 `hex(proj.loader.main_object.mapped_base)` 与 `hex(state.addr)` 核对基址 | 始终在 `angr.Project(..., main_opts={"base_addr": 0x400000})` 中显式固定基址，所有地址统一用 `BASE + rva` 表示 |

当 `simgr.explore()` 出现无响应或瞬间结束时，最有效的现场诊断手法是先通过 `simgr.use_technique(...)` 显式挂载 `Explorer`（否则在 `angr 9.x` 中直接访问尚未创建的 `simgr.found` / `simgr.avoid` 桶会抛出 `AttributeError`，且纯 `simgr.step()` 不会自动分拣目标与规避地址），再将一步 `explore()` 临时替换为可视化单步探针循环：

```python
# 可视化单步诊断探针：先挂载 Explorer 自动创建并维护 found/avoid 桶，再单步观察活跃 PC
simgr.use_technique(
    angr.exploration_techniques.Explorer(find=FIND_ADDR, avoid=AVOID_ADDRS)
)
step_idx = 0
while simgr.active and len(simgr.found) == 0:
    pcs = [hex(s.addr) for s in simgr.active[:5]]
    print(f"[step {step_idx}] active={len(simgr.active)} avoid={len(simgr.avoid)} PCs={pcs}")
    simgr.step()
    step_idx += 1

avoid_pcs = [hex(s.addr) for s in simgr.avoid[:5]]
print(f"[done] found={len(simgr.found)} avoid={len(simgr.avoid)} avoid_PCs={avoid_pcs}")
```

> [!TIP]
> **逆向调试视角衔接**：把盲跑改成上面的单步探针后，只需扫一眼打印出来的十六进制 `PCs` 序列，你 10 秒钟就能把黑盒变成白盒——如果执行流刚到 `0x401224` 就全进 `avoid`，说明 `MoonContext.magic` 没对齐；如果 `active` 数量在某个固定循环地址翻倍激增，说明漏加了早退 `avoid` 分支或遇到了需要 Hook 替换的复杂库函数。

即使单步探针最终帮你顺利拿到了 `simgr.found[0]` 并打印出看似合理的字符串，整个分析任务依然还差最关键的临门一脚——验证这个符号世界里的解在真实操作系统进程中是否真正成立。

> [!WARNING]
> **安全分析与严谨性铁律（永远做具象验证）**：
> 在使用 `blank_state` 进行局部符号执行时，由于我们人工构造了内存上下文，很容易无意间引入**与真实程序运行时不符的假设**（例如写错了结构体常量，或者漏掉了上游过滤条件），从而得到一个“只存在于符号幻觉里的假阳性解”。无论是逆向分析、安全研究还是漏洞验证，**任何符号执行求解出的输入都必须回填到真实目标二进制中执行具象验证**，确认观测到目标行为后才算真正闭环。

### 留给下一课的悬念：为什么仅有符号内存还不够？

试想一下：如果 `verify_moon_token` 在进入 8 轮循环之前，先调用了一个复杂的 `sleep(5)`、一个反调试检测函数 `check_ptrace()`，或者调用了一个 `angr` 无法快速符号化的外部密码学/压缩辅助函数——哪怕我们把符号内存装配得天衣无缝，符号执行器一脚踩进那个函数照样会卡死或报错。

如何用三行 Python 把碍事的函数“原地替换”成直接返回 `0`（或者等价的快速符号模型）？这就是下一课 **第 15 课（`RE3201 04 SymMem 03 hooks`）** 的核心武器——**Hooks（函数挂钩与 `SimProcedure`）**！

---

## 课后动手小练习

### 练习 1：PIE 地址映射实战计算

假设你用 `objdump -d` 分析一个新编译的 PIE 可执行文件，观察到目标校验函数 `check_license` 位于偏移 `0x1420`，校验成功分支 `mov eax, 1` 位于偏移 `0x159A`，而待读取的只读常量表位于偏移 `0x3040`。如果在 `angr.Project` 中设置了 `main_opts={"base_addr": 0x500000}`，请写出 `CHECK_ADDR`、`FIND_ADDR`、`TABLE_ADDR` 三个地址以及为什么不建议把符号缓冲区放在 `0x501000`。

<details><summary>点击查看参考答案与解析</summary>

1. **三个虚拟地址的精确值**：
   - `CHECK_ADDR = 0x500000 + 0x1420 = 0x501420`
   - `FIND_ADDR  = 0x500000 + 0x159A = 0x50159A`
   - `TABLE_ADDR = 0x500000 + 0x3040 = 0x503040`
2. **为什么绝对不能把符号缓冲区放在 `0x501000`**：
   - `0x501000` 正好落在主二进制的 `.text` 可执行代码段（紧挨着 `0x501420` 所在代码页）！如果用 `state.memory.store(0x501000, sym_buf)` 往这里写符号数据，等于直接**覆盖破坏了目标程序的机器码页**，导致后续指令解码错误或触发不可预测的异常。
   - 正确做法是将符号缓冲区放到远离所有已映射 ELF 段与 CLE 外部对象的空白高地址（如 `0x1000000`），或使用 `state.heap.malloc(size)` 让 `angr` 从堆中安全分配。

</details>

### 练习 2：利用 `state.mem` 类型化视图重写 `MoonContext` 注入

请将本文 `solve_moon_vault.py` 中使用 `state.memory.store(..., endness=le)` 构造 `MoonContext` 结构体的 3 行代码，改写为使用 `state.mem[addr]` 类型化视图的等价写法，并说明它相比 `state.memory.store` 的优势。

<details><summary>点击查看参考答案与解析</summary>

**等价改写代码**：

```python
CTX_ADDR = 0x1001000
state.mem[CTX_ADDR + 0x00].uint32_t = 0x4D4F4F4E   # magic
state.mem[CTX_ADDR + 0x04].uint32_t = 0x00002025   # epoch
state.mem[CTX_ADDR + 0x08].uint64_t = TARGET_ADDR  # const uint8_t *target
```

**优势解析**：
1. `state.mem[addr].uint32_t` / `.uint64_t` 会自动遵循目标架构的 `state.arch.memory_endness`（在 x86-64 上自动按小端序写入），彻底消除了忘记传 `endness` 参数导致字节序颠倒的人为失误。
2. 无需手动把 Python 整数再包装一层 `claripy.BVV(val, bits)`，位宽由 `.uint32_t` / `.uint64_t` 明确表达，代码与 C 结构体定义一一对应，审阅与维护成本显著降低。

</details>

### 练习 3：动手诊断欠约束现象并扩展域约束

回顾本文 `moon_vault_lab.c`，假设现在将需求改为“只允许 8 位载荷由**大写英文字母 `A-Z` 和数字 `0-9`** 组成（不允许空格与标点符号）”。请写出对应的 Claripy `Or` / `And` 逐字节约束代码片段，并思考：如果某次逆向分析中加完约束后突然变成 `found: 0`，应该按什么顺序排查？

<details><summary>点击查看参考答案与解析</summary>

**大写字母或数字的 Claripy 约束写法**：

```python
for byte_ast in payload_sym.chop(8):
    is_upper = claripy.And(byte_ast >= ord("A"), byte_ast <= ord("Z"))
    is_digit = claripy.And(byte_ast >= ord("0"), byte_ast <= ord("9"))
    state.solver.add(claripy.Or(is_upper, is_digit))
```

**加入域约束后出现 `found: 0` 的排查顺序**：
1. **先怀疑“过度约束（Over-constraining）”**：放宽约束（例如先恢复到 `0x20..0x7E` 甚至完全去掉字符约束）重跑一次。如果放宽后立刻出解，观察解出的字节里是否包含小写字母、连字符 `-`、下划线 `_` 或二进制原始数据（说明你对输入字符集的先验假设过严）。
2. **再检查 `avoid` 集合与 `FIND_ADDR`**：用单步打印 `[hex(s.addr) for s in simgr.active]` 确认执行流是否真的进入了预期循环，以及是否不小心把合法路径上的基本块地址误放进了 `AVOID_ADDRS`。
3. **最后核对前置内存状态**：打印目标函数校验前从 `ctx` 或全局区读出的具体值（如 `state.mem[CTX_ADDR].uint32_t.concrete`），确认没有因为字节序、结构体对齐填充（Padding）或 PIE 偏移算错导致提前早退。

</details>

<!-- NEXT_STEP_NAV_START -->
---

> ⬅️ 上一课：[符号内存核心原理导论：从寄存器建模到 SimMemory 与具象化策略](./13-re3201-04-symmem-01-intro.md) ｜ 📖 [本课目录](./README.md) ｜ ➡️ 下一课：[angr Hook 机制与 SimProcedure 深度解析：拦截、跳过与自定义函…](./15-re3201-04-symmem-03-hooks.md)
