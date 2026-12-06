# angr Hook 机制与 SimProcedure 深度解析：拦截、跳过与自定义函数建模（OST2 RE3201 — 04 SymMem 03 hooks）

> 📍 **当前位置**：[首页](../../../README.md) › [🧭 通关向导](../../../LEARNING-PATH.md) › [阶段 5](../../README.md) › [方向目录](../README.md) › [5.3.2 符号执行与自动化逆向（Z3 / angr）](./README.md) › 第 15 / 22 课

> | 项目 | 内容 |
> | :--- | :--- |
> | **所属阶段** | [阶段 5：细分方向进阶（6 大方向全深度展开）](../../README.md) |
> | **所属课程** | [5.3.2 OST2 — RE3201: 符号执行与自动化逆向（Z3 / angr）](./README.md)（第 15 / 22 课） |
> | **原视频 / 课程直达** | [YouTube: RE3201 04 SymMem 03 hooks](https://www.youtube.com/watch?v=NTusnaYx0iM&list=PLUFkSN0XLZ-mNJiNoZJfw2_-83lhwi5rK&index=15) ｜ [OST2 官方课程页](https://ost2.fyi/RE3201) |
> | **时长 / 章节范围** | 3:17（Module 04 SymMem 收官课：Hook 拦截、函数替换与 SimProcedure 自定义建模） |
> | **前置知识** | 第 13–14 课（符号内存 `claripy.BVS` 与 `state.memory.store`）、x86-64 System V 调用约定与基本反汇编阅读能力 |
> | **资料溯源与严谨度标注** | 基于本集原视频元数据与对应核心逆向技术原理编写，原样本逐帧细节与偏移请对照原视频（原课程由 OpenSecurityTraining2 出品、Thaís Moreira Hamasaki 主讲）；文中 `hook_lab.c` 的编译产物、`objdump` 反汇编地址与 PIE 偏移均在本地 Ubuntu GCC 13.3 环境实测验证，Python `angr` 求解脚本已通过语法校验并给出等价标准预期输出 |

## 本节学习目标

学完本课后，你将能够：

1. 深刻理解符号执行引擎在真实二进制中遭遇**环境依赖、路径爆炸与外部库阻塞**的根因，明确何时应当使用 Hook 进行干预。
2. 熟练区分并正确运用 `angr` 的三种核心 Hook 手段：**地址级装饰器 `@proj.hook(addr, length=N)`**、**符号级替换 `proj.hook_symbol()`** 以及**自定义 `angr.SimProcedure` 子类**。
3. 能够结合 `objdump` 反汇编精确计算被跳过指令的字节长度 `length`，并正确处理 **PIE 地址重定位基址偏移**，避免 Hook 失效或指令流脱轨。
4. 掌握利用 `SimProcedure` 在函数入口自动解析 ABI 参数、向目标缓冲区注入符号位向量（衔接符号内存）并返回约定结果值的工程化写法。
5. 识别“过度 Hook”引发的**假阳性解（False Positive）**风险，学会在求解速度与语义保真度之间做出合理权衡。

## 核心英文术语对照表

| 英文术语 | 中文含义 | 本课核心理解 |
| :--- | :--- | :--- |
| **Hook / Hooking** | 钩子拦截技术 | 在符号执行到达指定虚拟地址或符号入口时截断原生机器码执行，转而运行自定义 Python 逻辑 |
| **SimProcedure** | 模拟过程（函数摘要） | `angr` 用 Python 编写的等价函数模型，可按当前架构 ABI 自动提取参数、操作状态并返回结果 |
| **Function Summary** | 函数摘要 | 程序分析术语：用简洁的高层输入输出约束替代复杂子函数内部路径探索，以抑制路径爆炸 |
| **Inline Address Hook** | 内联地址钩子 | 通过 `@proj.hook(addr, length=N)` 挂接具体地址，执行回调后自动将指令指针向前推进 `N` 字节 |
| **Symbol Hook** | 符号钩子 | 通过 `proj.hook_symbol("name", proc)` 按导出/导入符号名挂接 `SimProcedure`，对地址重定位更稳健 |
| **VEX IR Lifting** | VEX 中间表示提升 | `angr` 执行原生指令前将机器码翻译为 VEX IR 的步骤；命中 Hook 时将直接跳过此步 |
| **External Address Space** | 外部符号虚拟地址区 | 关闭 `auto_load_libs` 时，CLE 为外部库函数分配的虚拟桩地址区，用于挂载内置 `SimProcedure` |
| **Path Explosion** | 路径爆炸 | 符号变量进入复杂循环、哈希或库函数后导致分支状态呈指数级增长的现象 |
| **PIE Base Address** | 位置无关可执行文件基址 | PIE 程序静态反汇编显示相对偏移，而 `angr` 默认加载在 `0x400000`，下 Hook 时必须加上基址 |
| **Over-Approximation** | 过近似（语义放宽） | 用过于简化的 Hook 替换真实校验函数，可能导致求解器返回原程序并不接受的假阳性解 |

---

## 一、为什么符号执行离不开 Hook？

在上一课（`04 SymMem 02 moon`）的符号内存实战中，你可能已经切身体会到一个现实矛盾：**理论上符号执行可以逐条模拟 CPU 指令，但真实程序里充斥着让求解器“寸步难行”的障碍。**

具体来说，符号执行遇到以下四类代码时极易卡死或失败：

1. **不可控的外部环境交互**：如调用 `time()`、`clock_gettime()`、`getrandom()`、读取网络套接字或硬件外设寄存器。这些调用要么在 `angr` 中缺乏真实运行环境，要么返回无约束符号值导致分支失控。
2. **昂贵或强单向的辅助逻辑**：如日志格式化打印（`printf`/`fprintf`）、延时等待（`sleep`/`usleep`）、大型查表或非目标校验函数。如果让 `angr` 钻进这些函数内部逐条符号执行，会消耗大量时间却对求解核心约束毫无帮助。
3. **引发路径爆炸的复杂子函数**：例如手写的大循环加密/压缩、复杂内存扫描或不支持的 SIMD 扩展指令。
4. **需要“半路注入符号数据”的接口**：有些二进制的输入并非来自标准 `stdin` 或 `argv`，而是通过自定义驱动函数、反序列化函数或内部缓冲区接口读入。此时最优雅的做法就是直接 Hook 该数据读取函数，在它被调用的瞬间往目标内存写入 `claripy.BVS` 符号位向量。

`angr` 的 **Hook 机制** 正是为此而生。它在符号执行引擎（`SimEngine`）把原生机器码提升为 VEX IR 之前，插入了一张高优先级的拦截路由表：

```mermaid
flowchart TD
    FETCH["SimEngine 准备执行当前 state.addr 基本块"] --> LOOKUP{"查询 Project 钩子表 _sim_procedures"}
    LOOKUP -->|"命中 Symbol Hook 或 SimProcedure"| SIMPROC["按平台 ABI 提取参数并运行 SimProcedure.run()"]
    LOOKUP -->|"命中 Inline Hook (addr, length=N)"| INLINE["执行 Python 回调函数修改寄存器或内存"]
    LOOKUP -->|"未命中任何 Hook"| VEX["调用 PyVEX 将机器码提升为 VEX IR 基本块"]

    SIMPROC --> RET["自动写入返回值寄存器 RAX 并执行函数返回语义"]
    INLINE --> ADVANCE["指令指针 RIP 自动前进 N 字节 (addr + length)"]
    VEX --> EXEC["符号化执行 IR 语句并生成后继状态"]

    RET --> NEXT["进入下一个基本块地址继续探索"]
    ADVANCE --> NEXT
    EXEC --> NEXT
```

从上图可以看出，**Hook 发生在 VEX IR 提升之前**。这意味着一旦某个地址被 Hook，原地址处的复杂汇编指令根本不会被翻译或执行——你相当于拥有了给二进制程序动态打“符号执行热补丁”的能力。

> [!TIP]
> **逆向视角衔接：内置 `SimProcedure` 其实一直在默默为你工作**
> 每当你写 `angr.Project("./bin", auto_load_libs=False)` 时，`angr` 并不是“放任 `strcmp`/`strlen`/`malloc` 等 libc 函数不管”，而是默认开启了 `use_sim_procedures=True`。加载器 CLE 会把外部导入符号映射到 `extern-address-space`，并自动挂接 `angr.SIM_PROCEDURES['libc']` 中预先写好的 Python 摘要模型。你在静态链接（statically linked）或剥离符号（stripped）的二进制中如果遇到路径爆炸，同样可以把识别出的内部库函数地址手动 Hook 到 `angr` 内置的 `SimProcedure` 上，瞬间提速数十倍！

---

## 二、三种核心 Hook 手段全景拆解与选型指南

在 `angr` 中，最常用的三种 Hook 形态各自对应不同的粒度和使用场景：

| Hook 方式 | 核心 API 写法 | 适用位置 | 是否自动处理 `ret` 返回 | 典型用途 |
| :--- | :--- | :--- | :---: | :--- |
| **内联地址钩子** | `@proj.hook(addr, length=N)` | 任意指令地址（如某条 `call`、条件跳转或基本块中间） | 否（仅将 `RIP += N`） | 跳过单条干扰调用、强制覆写寄存器、在循环关键点打印调试日志 |
| **地址级函数钩子（SimProcedure）** | `proj.hook(addr, hook=SimProc())` | 独立函数入口地址（即使二进制已 `strip` 无符号名） | 是（由 `SimProcedure` 自动 `ret`） | 用自定义模型替换无符号内部函数、挂接内置 libc `SimProcedure` |
| **符号级函数钩子** | `proj.hook_symbol("func", SimProc())` | 带符号表的导入/导出函数名 | 是（由 `SimProcedure` 自动 `ret`） | 拦截 `rand`、`time`、`ptrace` 或自定义输入读取接口，免去手算 PIE 偏移 |

### 1. 内联地址钩子：`@proj.hook(addr, length=N)` 的精确控制流

内联钩子最适合处理**调用点（Call Site）**级别的精准跳过。假设 `main` 中有一条 5 字节的 `call verify_telemetry_clock` 指令：

```text
原始指令流（无 Hook）：
  0x40126e: [ e8 03 ff ff ff ]  call 0x401176 <verify_telemetry_clock>  <-- 5 字节
  0x401273: [ 85 c0 ]           test eax, eax                           <-- 检查返回值
  0x401275: [ 75 16 ]           jne  0x40128d                           <-- 非零则放行

挂接 @proj.hook(0x40126e, length=5) 后：
  0x40126e ──(拦截)──> 执行 Python 回调: state.regs.rax = 1
                     └──(RIP += 5)──> 直接落到 0x401273: test eax, eax (此时 eax == 1，必走放行分支)
```

注意这里的 **`length=5`** 非常关键：
- 如果 `length=0`，`angr` 在执行完回调函数后指令指针仍然停留在 `0x40126e`；不过需要注意，`angr` 默认在 `length=0` 时会先执行回调再把该地址交给正常 VEX 引擎执行一次原生指令（非常适合做“只读观测探针 / 断点打印”而不跳过原指令！）。
- 如果 `length` 填错（比如填成 `4` 而不是 `5`），`RIP` 会落到 `0x401272`，也就是原 `call` 指令最后一个字节 `0xff` 上，CPU 解码器会把它和下一条指令拼成完全错乱的非法指令！

### 2. 自定义 `SimProcedure`：面向函数语义的优雅建模

当你要替换的是**整个被调函数**（例如该函数在程序多处被调用，或者需要读取多个参数并向指针参数写入符号内存），使用继承自 `angr.SimProcedure` 的类远比 `@proj.hook` 可靠：

- **自动 ABI 参数提取**：在 `def run(self, arg1, arg2):` 中声明几个形参，`angr` 就会自动根据目标架构的调用约定（x86-64 System V 从 `RDI, RSI, RDX, RCX, R8, R9` 取参；x86 32 位从栈上取参；ARM64 从 `X0~X7` 取参）把对应值传给你，完全无需手写平台相关的寄存器读取代码。
- **自动完成函数返回**：`run()` 的 `return value` 会被自动写入返回寄存器（如 `RAX`/`EAX`/`X0`），并自动弹出栈顶返回地址跳转回调用者下一条指令，彻底杜绝栈帧不平衡。
- **支持 `self.state` 完整操作**：在 `run()` 内部可以直接读写 `self.state.memory`、`self.state.solver.add(...)` 甚至调用 `self.exit(0)` 或 `self.call(...)`。

---

## 三、本地可复现实战：跳过时间自检 + 符号内存注入求解令牌

为了彻底讲清 Hook 如何与第 13–14 课的“符号内存”联动作战，我们在本地构造一个无害教学程序 `hook_lab.c`。它浓缩了真实逆向中两个最经典的场景：
1. `verify_telemetry_clock()` 依赖系统时间 `time(NULL)`，直接符号执行会遭遇不确定环境校验；
2. `read_device_token(buf, max_len)` 默认往缓冲区写入固定占位串 `"DEADBEEF"`，我们需要用 `SimProcedure` 拦截它，改为往 `buf` 注入 8 字节符号位向量，让 `angr` 自动反推能通过 `check_license_token()` 变密钥异或校验的合法令牌。

### 第一步：编写并编译目标程序

```c
// 文件名：hook_lab.c
#include <stdint.h>
#include <stdio.h>
#include <string.h>
#include <time.h>

/* 模拟在符号执行中引入外部不确定性的时间自检函数 */
__attribute__((noinline))
int verify_telemetry_clock(void) {
    time_t now = time(NULL);
    if ((now & 0xFF) == 0x5A) {
        return 1;
    }
    return 0;
}

/* 模拟外部设备令牌读取接口：适合用 SimProcedure 替换为符号内存写入 */
__attribute__((noinline))
int read_device_token(uint8_t *buf, size_t max_len) {
    if (max_len < 8) {
        return -1;
    }
    memcpy(buf, "DEADBEEF", 8);
    return 8;
}

/* 核心校验逻辑：检查 8 字节令牌是否满足逐字节变密钥异或约束 */
__attribute__((noinline))
int check_license_token(const uint8_t *buf) {
    const uint8_t target[8] = {
        0x09, 0x0d, 0x0c, 0x0f, 0x77, 0x76, 0x75, 0x7e
    };
    for (int i = 0; i < 8; i++) {
        if ((uint8_t)(buf[i] ^ (0x41 + i)) != target[i]) {
            return 0;
        }
    }
    return 1;
}

int main(void) {
    uint8_t token[16] = {0};

    if (!verify_telemetry_clock()) {
        puts("[DENIED] Telemetry clock check failed.");
        return 1;
    }

    int n = read_device_token(token, sizeof(token));
    if (n != 8) {
        puts("[DENIED] Failed to read token.");
        return 1;
    }

    if (check_license_token(token)) {
        puts("[GRANTED] Token verified successfully!");
        return 0;
    }

    puts("[DENIED] Invalid license token.");
    return 1;
}
```

使用 GCC 关闭 PIE 编译为无重定位 ELF，直接运行测试并反汇编 `main`（以下输出为本地 Ubuntu GCC 13.3 实测结果）：

```bash
gcc -O0 -no-pie -fno-stack-protector hook_lab.c -o hook_lab
./hook_lab
# 实测输出（绝大多数秒数下均因时间戳低字节不等于 0x5A 而拒绝）：
# [DENIED] Telemetry clock check failed.

objdump -d -M intel hook_lab | awk '/<main>:/,/^$/'
```

关键反汇编片段实测输出如下：

```asm
0000000000401252 <main>:
  401252: f3 0f 1e fa             endbr64
  401256: 55                      push   rbp
  401257: 48 89 e5                mov    rbp,rsp
  40125a: 48 83 ec 20             sub    rsp,0x20
  ...
  ; [Hook 点 1] 调用时间自检函数：指令机器码 e8 03 ff ff ff，精确长度 = 5 字节
  40126e: e8 03 ff ff ff          call   401176 <verify_telemetry_clock>
  401273: 85 c0                   test   eax,eax
  401275: 75 16                   jne    40128d <main+0x3b>
  ; [Avoid 点 1] 时间自检失败分支
  401277: 48 8d 05 9a 0d 00 00    lea    rax,[rip+0xd9a]        # "[DENIED] Telemetry clock..."
  ...
  ; [Hook 点 2] 调用 read_device_token(token, 0x10)：适合通过符号名挂接 SimProcedure
  40128d: 48 8d 45 e0             lea    rax,[rbp-0x20]
  401291: be 10 00 00 00          mov    esi,0x10
  401296: 48 89 c7                mov    rdi,rax
  401299: e8 0d ff ff ff          call   4011ab <read_device_token>
  40129e: 89 45 fc                mov    DWORD PTR [rbp-0x4],eax
  4012a1: 83 7d fc 08             cmp    DWORD PTR [rbp-0x4],0x8
  4012a5: 74 16                   je     4012bd <main+0x6b>
  ; [Avoid 点 2] 读取长度失败分支
  4012a7: 48 8d 05 92 0d 00 00    lea    rax,[rip+0xd92]        # "[DENIED] Failed to read..."
  ...
  4012bd: 48 8d 45 e0             lea    rax,[rbp-0x20]
  4012c1: 48 89 c7                mov    rdi,rax
  4012c4: e8 26 ff ff ff          call   4011ef <check_license_token>
  4012c9: 85 c0                   test   eax,eax
  4012cb: 74 16                   je     4012e3 <main+0x91>
  ; [Find 目标点] 校验通过分支
  4012cd: 48 8d 05 8c 0d 00 00    lea    rax,[rip+0xd8c]        # "[GRANTED] Token verified..."
  ...
  ; [Avoid 点 3] 令牌校验失败分支
  4012e3: 48 8d 05 9e 0d 00 00    lea    rax,[rip+0xd9e]        # "[DENIED] Invalid license..."
```

从反汇编中我们一键锁定了全部核心地址：
- 需跳过的 `call verify_telemetry_clock`：`0x40126e`，字节长度 `0x401273 - 0x40126e = 5`；
- 需替换为符号写入的函数符号：`read_device_token`（位于 `0x4011ab`）；
- 成功目标点 `FIND_ADDR`：`0x4012cd`；
- 失败剪枝点 `AVOID_ADDRS`：`[0x401277, 0x4012a7, 0x4012e3]`。

### 第二步：编写组合 Hook 求解脚本 `solve_with_hooks.py`

```python
#!/usr/bin/env python3
"""
演示 angr 的两种核心 Hook 机制：
1. @proj.hook(addr, length=N)：精确跳过干扰函数调用并修改返回值寄存器
2. proj.hook_symbol + angr.SimProcedure：按符号名拦截函数并向内存注入符号位向量
"""
import angr
import claripy

# 1. 加载本地编译的无 PIE 目标程序（关闭外部共享库加载，优先启用内置 SimProcedure）
proj = angr.Project("./hook_lab", auto_load_libs=False)

# 创建 8 字节（64 位）符号令牌对象，便于后续注入与最终求值
SYM_TOKEN = claripy.BVS("device_token", 8 * 8)

# ============================================================
# 方式一：使用 @proj.hook(addr, length=N) 跳过环境时间戳检查
# objdump 实测：0x40126e 处的 `call verify_telemetry_clock` 为 5 字节 (e8 03 ff ff ff)
# ============================================================
CALL_VERIFY_ADDR = 0x40126E

@proj.hook(CALL_VERIFY_ADDR, length=5)
def bypass_telemetry_clock(state):
    # 将返回寄存器 rax 置为 1，模拟 verify_telemetry_clock() 返回成功
    state.regs.rax = 1
    print(f"[Hook] Skipped verify_telemetry_clock at {hex(CALL_VERIFY_ADDR)}, set rax=1")


# ============================================================
# 方式二：继承 angr.SimProcedure 并用 hook_symbol 注入符号内存
# 自动拦截 read_device_token(uint8_t *buf, size_t max_len)
# ============================================================
class InjectSymbolicToken(angr.SimProcedure):
    def run(self, buf_ptr, max_len):
        # 1) 约束每个字节均为可打印 ASCII 字符（0x20 ~ 0x7E）
        for i in range(8):
            byte_i = SYM_TOKEN.get_byte(i)
            self.state.solver.add(byte_i >= 0x20, byte_i <= 0x7E)

        # 2) 将 64 位符号字节串写入调用者提供的目标缓冲区地址 buf_ptr
        #    说明：BVS 按字符序列大端排列，直接 store 即可保持 byte 0 落在 buf_ptr+0
        self.state.memory.store(buf_ptr, SYM_TOKEN)

        # 3) 按原函数接口返回读取到的字节数 8（自动写入 rax 并执行 ret）
        return 8


# 按符号名挂接自定义 SimProcedure
proj.hook_symbol("read_device_token", InjectSymbolicToken())

# ============================================================
# 3. 启动符号执行：寻找 [GRANTED] 分支，剪枝全部 [DENIED] 分支
# ============================================================
FIND_ADDR = 0x4012CD
AVOID_ADDRS = [0x401277, 0x4012A7, 0x4012E3]

init_state = proj.factory.entry_state(
    add_options={angr.options.ZERO_FILL_UNCONSTRAINED_MEMORY}
)
simgr = proj.factory.simulation_manager(init_state)
simgr.explore(find=FIND_ADDR, avoid=AVOID_ADDRS)

# 4. 从成功状态中利用 Z3 求解出合法 8 字节令牌
if simgr.found:
    found_state = simgr.found[0]
    solution = found_state.solver.eval(SYM_TOKEN, cast_to=bytes)
    print(f"[+] Recovered valid 8-byte token: {solution!r}")
else:
    print("[-] No valid path found.")
```

在安装 `angr` 的 Python 环境中运行 `python3 solve_with_hooks.py`，标准预期输出如下：

```text
[Hook] Skipped verify_telemetry_clock at 0x40126e, set rax=1
[+] Recovered valid 8-byte token: b'HOOK2026'
```

我们可以用一行本地 Python 反向校验该结果是否精确满足 `check_license_token` 中的全部约束：

```python
target = [0x09, 0x0d, 0x0c, 0x0f, 0x77, 0x76, 0x75, 0x7e]
assert bytes(t ^ (0x41 + i) for i, t in enumerate(target)) == b"HOOK2026"
```

验证完全吻合！整个求解流程甚至不需要修改一行二进制机器码，就同时完成了“跳过不可控时间检查”与“向内部缓冲区注入符号内存”两项高级动作。

> [!TIP]
> **逆向视角衔接：在恶意样本与固件分析中活用 Hook**
> 1. **Linux / Android ELF 逆向**：当样本启动时调用 `ptrace(PTRACE_TRACEME, ...)` 或读取 `/proc/self/status` 做反调试检测，可以直接用 `proj.hook_symbol("ptrace", angr.SIM_PROCEDURES['stubs']['ReturnUnconstrained']())` 或自定义返回 `0` 的 `SimProcedure` 一键放行。
> 2. **动态脱壳/配置解密辅助**：如果样本内部用极慢的循环做了无意义延迟，却在之后对配置结构体进行轻量异或/移位解码，只需用 `@proj.hook(delay_call, length=5)` 跳过延迟，让符号执行把全部算力集中在配置校验分支上。
> 3. **无符号静态二进制提速**：若 `strip` 过的静态程序里包含完整的 `glibc` 实现，`strlen` 等函数会被直接编译进 `.text`。先在 Ghidra/IDA 用 FLIRT 签名识别出函数地址，再执行 `proj.hook(0x405120, angr.SIM_PROCEDURES['libc']['strlen']())`，即可彻底消除手写汇编版 `strlen` 带来的 AVX/SIMD 解析开销。

---

## 四、进阶避坑指南：PIE 基址错位、函数入口误用与过近似陷阱

> [!WARNING]
> **初学者使用 `angr` Hook 时最常踩的四大深坑**
>
> 1. **PIE 二进制偏移未加基址导致 Hook 彻底静默**
>    现代 Linux 发行版（如 Ubuntu）的 GCC 默认开启 `-fPIE -pie`。如果我们不带 `-no-pie` 编译同一份 `hook_lab.c`，实测 `objdump` 显示 `call verify_telemetry_clock` 的相对偏移为 `0x1281`：
>    ```asm
>    1281: e8 03 ff ff ff   call 1189 <verify_telemetry_clock>
>    ```
>    但 `angr` 加载 PIE ELF 时默认将其映射到基址 **`0x400000`**，实际运行地址是 `0x401281`！若直接写 `@proj.hook(0x1281, length=5)`，该 Hook 永远不会被触发。正确做法是动态获取加载基址：
>    ```python
>    base = proj.loader.main_object.mapped_base
>    @proj.hook(base + 0x1281, length=5)
>    def bypass(state):
>        state.regs.rax = 1
>    ```
>    或者在加载时显式固定基址：`angr.Project("./hook_lab_pie", main_opts={"base_addr": 0x400000})`。
>
> 2. **把 `@proj.hook(func_entry, length=...)` 错用在函数入口而不是调用点**
>    如果你试图用内联钩子拦截函数入口 `0x401176`（而不是 `main` 中的 `call` 指令 `0x40126e`），却只写了 `state.regs.rax = 1`，由于 `length` 只会向前移动 `RIP` 而**不会执行 `ret` 弹出返回地址**，程序会继续掉进函数体内部或把栈帧破坏。记住口诀：**跳过单个调用点用 `@proj.hook(call_addr, length=call_len)`；替换整个函数体一律用 `SimProcedure`！**
>
> 3. **遗忘 `length` 字节数导致解码错位**
>    x86-64 是变长指令集，不能凭感觉一律写 `length=5`：近相对 `call rel32`（`e8 xx xx xx xx`）是 5 字节，但间接调用 `call rax`（`ff d0`）只有 2 字节，`call QWORD PTR [rip+...]`（`ff 15 xx xx xx xx`）是 6 字节。务必通过 `objdump` 计算 `next_insn_addr - curr_insn_addr` 得到精确长度。
>
> 4. **过度 Hook 引发假阳性解（False Positive）**
>    如果你把一个**真正参与约束输入的校验函数**（例如 `check_license_token` 或 CRC 校验）粗暴 Hook 成直接 `return 1`，`angr` 虽然能在毫秒内跑出 `found` 状态，但解出来的输入只是“任意满足前置条件的垃圾字节”，放到真实二进制上运行会立即失败！**只应该跳过与目标约束无关的干扰逻辑，或用数学上严格等价的 `SimProcedure` 替代复杂实现。**

---

## 课后动手小练习

### 练习 1：精确计算 `@proj.hook` 的 `length` 参数

你在反汇编一个 x86-64 目标程序时看到如下连续指令（无 PIE），希望用 `@proj.hook` 跳过整个间接函数调用 `call QWORD PTR [rip+0x2e10]` 并强制将返回值 `rax` 设为 `0`：

```asm
401410: 48 8b 7d f8          mov    rdi,QWORD PTR [rbp-0x8]
401414: ff 15 10 2e 00 00    call   QWORD PTR [rip+0x2e10]
40141a: 85 c0                test   eax,eax
40141c: 75 0e                jne    40142c
```

请写出正确的 `@proj.hook(...)` 装饰器地址与 `length` 参数；如果你希望改为在 `0x40141a` 处仅打印当前 `rax` 的符号表达式而不跳过 `test eax, eax`，`length` 又应该设为多少？

<details><summary>点击查看参考答案与解析</summary>

1. **跳过 `0x401414` 处的间接调用**：
   - 指令起始地址为 `0x401414`，下一条指令地址为 `0x40141a`，精确长度为 `0x40141a - 0x401414 = 6` 字节（对应机器码 `ff 15 10 2e 00 00`）。
   - 正确写法：
     ```python
     @proj.hook(0x401414, length=6)
     def skip_indirect_call(state):
         state.regs.rax = 0
     ```
2. **在 `0x40141a` 处仅作观测打印而不跳过原指令**：
   - 将 `length` 设为 **`0`**，这样 `angr` 执行完回调后会继续正常执行 `0x40141a` 处的 `test eax, eax`：
     ```python
     @proj.hook(0x40141a, length=0)
     def trace_rax(state):
         print(f"[Trace] At 0x40141a, rax = {state.regs.rax}")
     ```

</details>

### 练习 2：为剥离符号（Stripped）的 PIE 二进制编写 `SimProcedure`

假设你拿到一个**开启 PIE 且已执行 `strip` 剥离全部函数名**的 ELF 文件。通过 Ghidra 静态分析，你确认偏离文件基址 `0x1340` 处的函数原型为 `int fetch_secret(char *out_buf)`：它会在正常运行时从硬件接口读取 12 字节密钥写入 `out_buf` 并返回 `12`。

1. 此时还能用 `proj.hook_symbol("fetch_secret", ...)` 吗？为什么？
2. 请补全基于 `proj.hook()` 与 `SimProcedure` 的完整挂接代码，并把 12 字节符号变量保存到自定义属性中以便后续提取。

<details><summary>点击查看参考答案与解析</summary>

1. **不能使用 `proj.hook_symbol("fetch_secret", ...)`**。因为 `strip` 已清除 ELF 的 `.symtab` 局部符号表，CLE 加载器无法查找到名为 `"fetch_secret"` 的符号（除非它是动态导出符号留在 `.dynsym` 中）。
2. **正确实现方案**（使用 `proj.loader.main_object.mapped_base + 0x1340` 计算运行时地址，并通过 `proj.hook(addr, SimProcedureSubclass())` 挂接）：
   ```python
   import angr
   import claripy

   proj = angr.Project("./stripped_pie_bin", auto_load_libs=False)
   base = proj.loader.main_object.mapped_base
   FETCH_SECRET_ADDR = base + 0x1340

   class MockFetchSecret(angr.SimProcedure):
       def run(self, out_buf):
           # 创建 12 字节（96 位）符号位向量
           secret = claripy.BVS("hw_secret", 12 * 8)
           # 将符号对象挂载到当前 state 的 globals 字典，便于在 found 状态精准提取
           self.state.globals["hw_secret"] = secret
           # 写入目标缓冲区并返回长度 12
           self.state.memory.store(out_buf, secret)
           return 12

   # 直接用虚拟地址挂接 SimProcedure（自动具备完整函数返回语义）
   proj.hook(FETCH_SECRET_ADDR, MockFetchSecret())
   ```
   > 小技巧：把符号对象存进 `self.state.globals[...]` 比全局 Python 变量更适合“同一个函数在多条分叉路径中被多次调用”的场景，每个分支状态都会保留独立副本。

</details>

### 练习 3：思考题——为什么不能把所有难以求解的函数都直接 Hook 成 `return 1`？

假设某校验程序流程为：`用户输入 -> check_format(input) -> sha256_check(input) -> granted`。如果分析者直接把 `sha256_check` Hook 成恒返回 `1`，`angr` 跑出的解有什么本质问题？面对真正需要求解的密码学或复杂非线性逻辑，符号执行通常应采取什么策略？

<details><summary>点击查看参考答案与解析</summary>

1. **本质问题（过近似导致的假阳性解）**：把 `sha256_check` 强行替换成 `return 1` 等价于**删掉了原程序对输入最强的数学约束**。此时 `angr` 只会求解满足 `check_format(input)` 的任意字符串，该字符串在真实程序上几乎必然无法通过 SHA-256 摘要比对。
2. **工程应对策略**：
   - 若目标只是探索 `sha256_check` **之后**是否存在可达漏洞代码（如防御性审计与覆盖率分析），临时 Hook 放行是有意义的，但必须明确所得输入仅用于验证后续分支可达性，不能直接复用；
   - 若目标是寻找满足整条路径的真实输入，单向抗碰撞哈希（如 SHA-256）在数学上本来就不可由 SMT 求解器直接逆推，应结合静态逆向排查是否存在弱密钥空间、字典预计算、逻辑旁路或改用模糊测试（Fuzzing）与混合执行（Concolic Execution）。

</details>

<!-- NEXT_STEP_NAV_START -->
---

> ⬅️ 上一课：[符号内存实战拆解：复杂二进制校验与状态注入全流程](./14-re3201-04-symmem-02-moon.md) ｜ 📖 [本课目录](./README.md) ｜ ➡️ 下一课：[Binary Bomb 实战（一）：用 angr blank_state 自动化拆解…](./16-re3201-05-bomb-01-phase01.md)
