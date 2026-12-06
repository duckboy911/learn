# 封包组包与发送函数的动态逆向分析：x64dbg 调用栈回溯与调用约定还原（Reverse Engineering Tibia Packet Function - x64dbg Tutorial 2/3）

> 📍 **当前位置**：[首页](../../../README.md) › [🧭 通关向导](../../../LEARNING-PATH.md) › [阶段 5](../../README.md) › [方向目录](../README.md) › [5.6.3 引擎与网络封包逆向（GH RE）](./README.md) › 第 3 / 10 课

> | 项目 | 内容 |
> | :--- | :--- |
> | **所属阶段** | [阶段 5：细分方向进阶（6 大方向全深度展开）](../../README.md) |
> | **所属课程** | [5.6.2 Guided Hacking — Reverse Engineering 核心专题（已去重）](./README.md)（第 3 / 10 课） |
> | **原视频 / 课程直达** | [YouTube 原视频：Reverse Engineering Tibia Packet Function - x64dbg Tutorial 2/3](https://www.youtube.com/watch?v=wVhuhYiA8-8&list=PLGEEAO6lKluw&index=3) |
> | **时长 / 章节范围** | 17:18（Tibia 封包逆向三部曲第 2 集：使用 x32dbg/x64dbg 定位客户端内部组包与发包函数、判别调用约定并还原 C++ 函数原型） |
> | **前置知识** | 上一课《Tibia Packet Reverse Engineering Tutorial 1/3》的封包字节流与加解密概念、x86/x86-64 基础汇编与栈帧原理、C/C++ 函数指针与结构体语法 |
> | **资料溯源与严谨度** | 基于本集原视频元数据（Guided Hacking 讲授）与对应核心逆向技术原理编写，原样本逐帧细节与偏移请对照原视频；本文严格遵循协议安全审计与系统底层防御教学视角，所有代码、32/64 位汇编与 GDB 调试输出均来自本地 `g++ 13.3.0`（Ubuntu）真实编译验证的无害等价教学程序 |

## 本节学习目标

1. **吃透经典 MMORPG 客户端的混合加密通信分层**：理解 RSA 非对称握手与每连接独立 XTEA 会话对称加密的协作流程，明确“业务组包层 → 加密封装层 → 传输发送层”三条边界在内存与执行流中的位置。
2. **掌握 x32dbg / x64dbg 调用栈回溯（Call Stack Backtracing）方法**：学会以系统底层发送 API（如 `ws2_32!send` / `WSASend`）为锚点，结合返回地址回溯、硬件内存断点与加密魔数识别，精准定位剥离符号程序中的明文序列化函数。
3. **能够仅凭汇编特征精准辨识 32 位 x86 四大调用约定**：通过参数入栈/寄存器传参规则（`ECX`/`EDX`）与平栈责任方（`ret N` 对比 `add esp, N`），区分 `__cdecl`、`__stdcall`、`__thiscall` 与 `__fastcall`，并在 C++ 中正确声明对应的函数原型（Function Prototype）。
4. **建立蓝队协议安全与服务端权威防御意识**：从攻击面本质出发，理解为什么仅靠客户端传输加密（RSA + XTEA）无法防止不可信客户端的异常指令调用，掌握服务端权威校验、协议状态机与控制流完整性（CFI）等防御加固原则。

## 核心英文术语对照表

| 英文术语 | 中文含义 | 本课核心理解 |
| :--- | :--- | :--- |
| **Hybrid Encryption (RSA + XTEA)** | 混合加密架构 | 登录握手阶段使用 RSA 保护密钥交换，进入游戏世界后改用轻量级 XTEA 对称密钥加密当前 Socket 生命周期内的全部业务封包 |
| **XTEA (eXtended TEA)** | 扩展微型加密算法 | 64 位分组、128 位密钥的 32 轮 Feistel 块加密算法，经典轮常量为 `0x9E3779B9`（或其补码 `-0x61C88647`） |
| **Packet Serialization** | 封包序列化 / 组包 | 将高层业务语义（操作码、坐标、方向、字符串）按协议字节序写入连续内存缓冲区的过程，通常位于加密之前 |
| **Call Stack Backtracing** | 调用栈回溯 | 在底层网络 API 断下后，沿着保存的返回地址逐帧向上追踪调用者的动态逆向核心手段 |
| **Calling Convention** | 调用约定 | 决定函数参数如何传递（栈或寄存器）、压栈顺序以及由谁清理栈空间的二进制接口规范（ABI） |
| **`__cdecl` / `__stdcall`** | C / 标准调用约定 | 32 位 x86 下参数均自右向左入栈；`__cdecl` 由调用者执行 `add esp, N` 平栈，`__stdcall` 由被调用者执行 `ret N` 平栈 |
| **`__thiscall` / `__fastcall`** | 成员 / 快速调用约定 | 32 位 Windows MSVC 中，`__thiscall` 用 `ECX` 传 `this` 指针；`__fastcall` 用 `ECX`、`EDX` 传递前两个整型参数，其余入栈且被调用者平栈 |
| **Function Prototype** | 函数原型 | 完整描述函数调用约定、返回类型与全部参数类型的 C/C++ 声明（如 `typedef` / `using` 函数指针签名） |
| **Stack Imbalance** | 堆栈失衡 | 调用约定判断错误（如把 `__stdcall` 误作 `__cdecl`）导致栈指针 `ESP` 多减或少加，进而破坏返回地址引发崩溃 |
| **Hardware Breakpoint (HWBP)** | 硬件断点 | 基于 CPU 调试寄存器（DR0–DR3）实现的内存读写监控断点，常用于追踪明文缓冲区何时被序列化写入或原地加密 |
| **Plaintext Boundary** | 明文边界 | 业务数据已完成序列化但尚未进入 XTEA 加密循环的内存与执行切面，也是协议逆向与安全审计的核心观测点 |
| **Server-Authoritative Validation** | 服务端权威校验 | 拒绝信任客户端任何计算结果或封包合法性，由服务端依据权威世界状态独立裁决指令有效性的反作弊基石 |

---

## 一、混合加密架构与“明文组包边界”：为什么传输层抓包只能看到密文？

原视频以拥有二十余年历史的经典 MMORPG **Tibia** 为案例背景，拆解了一个在商业网络软件和多人网游中极其普遍的通信模型：**混合加密（Hybrid Encryption）**。

在上一课（1/3）中，如果你直接用 Wireshark 在网卡层抓包，看到的往往是一堆高熵随机字节。原因在于客户端与服务端之间采用了两阶段密钥管理：

1. **握手阶段（RSA 非对称加密）**：客户端使用内置的 RSA 公钥加密登录凭据以及客户端随机生成的 128 位对称会话密钥，发往登录服务器。
2. **会话阶段（XTEA 对称加密）**：进入游戏世界后，当前 Socket 连接生命周期内的全部出站与入站封包，都使用本次会话协商出的 128 位 **XTEA（eXtended Tiny Encryption Algorithm）** 密钥进行加解密。一旦玩家登出重连，旧 Socket 销毁、新会话重新协商新的 XTEA 密钥，旧密钥立即作废。

在安全评估和协议逆向工程中，分析者面对加密协议通常有两条截然不同的研究路径：

- **外部网络代理路径（Network Proxy Approach）**：在进程外拦截 TCP 流量，必须完整逆向客户端的加密/解密算法、实时提取每次连接动态变化的 XTEA 密钥、维护包序号与校验和（如 Adler-32），工程复杂度较高。
- **内部函数分层观测路径（Internal Pipeline Analysis）**：任何客户端软件在调用 `ws2_32!send` 之前，都必须先把高层操作（如“向北移动”“发送聊天文本”）**序列化为明文封包结构体**，再交给内部加密模块用当前会话的 XTEA 密钥加密，最后送入系统套接字。

下面的流程图直观展示了客户端内部的三层封包管线，以及动态分析与服务端防御各自的关注边界：

```mermaid
flowchart LR
    A["高层业务事件 (移动 / 聊天 / 交互)"] --> B["1. 序列化组包层 (写入 Opcode 与载荷)"]
    B --> C["明文封包缓冲区 (Plaintext Boundary)"]
    C --> D["2. 封装与 XTEA 加密层 (填充对齐 + 会话密钥加密)"]
    D --> E["3. 系统传输层 (ws2_32!send / WSASend)"]
    E --> F["网络密文帧 (Wireshark 抓包视角)"]
    F --> G["服务端解密与权威状态机校验"]
```

> [!TIP]
> **逆向视角衔接：先找“漏斗口”，再逆流而上**
> 一个大型客户端可能有几十上百个不同业务的组包函数（移动、交易、技能、聊天），但它们最终几乎都会汇入同一个“加密并发送”漏斗函数，再汇总到操作系统唯一的网络发送 API（Windows 下的 `ws2_32!send` 或 `ws2_32!WSASend`）。因此，动态逆向协议函数最稳妥的策略永远不是大海捞针搜业务代码，而是**在最底层的 `send` 下断点，沿着调用栈逆流而上**。

---

## 二、x32dbg / x64dbg 调用栈回溯法：从底层 `send` 定位高层组包函数

由于经典 32 位 Windows 客户端运行在 x86（WOW64）环境下，原视频使用的是 **x32dbg**（x64dbg 套件中的 32 位调试器）。无论是在 Windows 下的 x32dbg/x64dbg，还是在 Linux 下的 GDB，从网络出口逆推内部组包函数的标准化操作流程完全一致，可分为四步。

### 步骤 1：在底层网络发送 API 设断点并过滤干扰心跳包

在 x32dbg 中打开目标进程后，切换到 **Symbols（符号）** 标签页，选中 `ws2_32.dll`，搜索并双击 `send`（或 `WSASend`），按 `F2` 下软件断点。

```text
x32dbg 命令栏快捷指令：
bp ws2_32.send
```

实际网络客户端往往每秒都在发送心跳包（Keep-Alive / Ping）。如果直接断下，很容易停在心跳线程里。在调试器中常用两种过滤方法：
1. **条件断点过滤长度**：32 位 `send(SOCKET s, const char *buf, int len, int flags)` 遵循 `__stdcall`，刚进入函数入口时，`[esp+0x04]` 是 `s`，`[esp+0x08]` 是 `buf`，`[esp+0x0C]` 是 `len`。可通过条件 `[esp+0x0C] > 8` 屏蔽极短的心跳包。
2. **触发特定操作瞬间启用断点**：在客户端界面做好操作准备，启用断点后立刻执行一次“移动”或“发送测试消息”，命中后立刻禁用断点，锁定单次业务调用快照。

### 步骤 2：检查调用栈（Call Stack）并定位三层关键帧

在 `send` 入口命中断点后，打开 x32dbg 的 **Call Stack（调用栈，快捷键 `Alt+K`）** 窗口。典型 32 位栈帧回溯自下而上（从底层到高层）会呈现出清晰的分层结构：

```text
高地址（更早的调用者 / 业务逻辑层）
+-------------------------------------------------------------------+
| Frame #3: MainLoop / HandleInput()        <-- 响应用户输入/事件分发  |
|   |-- return addr -> client.exe+0x...                             |
+-------------------------------------------------------------------+
| Frame #2: SendMovePacket(dir, ...)        <-- 【目标 A】高层组包函数  |
|   |-- 负责往 PacketBuffer 写入明文 Opcode 和业务参数                |
+-------------------------------------------------------------------+
| Frame #1: EncryptAndSend(NetSession*)     <-- 【目标 B】加密与封装层  |
|   |-- 负责补齐 8 字节块、写入包长度、调用 XTEA 加密、再调用 send      |
+-------------------------------------------------------------------+
| Frame #0: ws2_32.send(s, buf, len, flags) <-- 【锚点】当前断点停止处 |
|   |-- [esp+0x00] = Return Address (指向 Frame #1 的下一条指令)      |
|   |-- [esp+0x04] = SOCKET s                                       |
|   |-- [esp+0x08] = const char* buf  (此时内存已是密文!)             |
|   |-- [esp+0x0C] = int len                                        |
+-------------------------------------------------------------------+
低地址（当前栈顶 ESP）
```

### 步骤 3：利用“执行到返回”与硬件写入断点抓取明文时刻

在 Frame #0（`ws2_32!send`）观察 `[esp+0x08]` 指向的 `buf` 地址，右键 **Follow in Dump** 看到的字节流是**已经加密完成的密文**。如何抓住它加密前的明文状态？

1. 在 Call Stack 中双击 Frame #1 的返回地址，跳转回 `EncryptAndSend` 调用 `send` 的指令处。
2. 向上滚动反汇编，寻找循环结构或子函数调用（特别是包含 `shl ..., 4`、`shr ..., 5` 与魔数 `0x9E3779B9` 或 `0x61C88647` 的 XTEA 循环）。
3. **更通用的绝招——硬件写入断点（Hardware Breakpoint on Write）**：记录 `buf` 缓冲区的内存地址（若缓冲区是全局或会话对象内固定成员，多次发包会复用同一片地址），在该地址首字节下 **Hardware, Write, Byte** 断点，再次触发同一业务操作。CPU 会在**明文刚写入缓冲区**以及**加密函数原地覆盖缓冲区**两个瞬间精确断下！

### 步骤 4：记录函数边界与参数入栈现场

当回溯定位到组包函数（Frame #2）或通用发包封装函数（Frame #1）后，点击函数头部地址，右键 **Find references to -> Selected address**（查找所有交叉引用），观察多处调用点在 `call target_func` 之前是如何准备寄存器和压栈参数的——这正是下一步推导调用约定与函数原型的直接证据。

---

## 三、32 位 x86 调用约定深度辨识与 C++ 函数原型重建

找到函数地址只是完成了前半程。要在静态反编译器（IDA/Ghidra）中恢复精准的伪代码，或在本地单元测试/协议审计桩中类型安全地声明该函数原型，**必须 100% 确认它的调用约定（Calling Convention）、参数个数与返回类型**。

在 64 位系统（Windows x64 / Linux System V AMD64）中，调用约定已经高度统一；但在 32 位 Windows x86 程序（如经典 Tibia 客户端，也是 x32dbg 面向的主要目标）中，编译器会混用四大经典调用约定。

### 1. 四大 32 位 x86 调用约定速查矩阵

| 调用约定 | 参数传递顺序与载体 | 谁负责平栈（Stack Cleanup） | 汇编层最显著指纹 | 常见出现场景 |
| :--- | :--- | :--- | :--- | :--- |
| **`__cdecl`** | 全部从右向左 `push` 入栈 | **调用者（Caller）** | `call fn` 后紧跟 `add esp, 4*N`；函数末尾仅 `ret` | C 标准库函数、可变参数函数（如 `printf`）、GCC/MSVC 普通 C 函数 |
| **`__stdcall`** | 全部从右向左 `push` 入栈 | **被调用者（Callee）** | `call fn` 后无 `add esp`；函数末尾是 `ret 4*N` | 绝大多数 Win32 API（如 `ws2_32!send`、`MessageBoxA`） |
| **`__thiscall`** | `this` 指针走 `ECX`，其余从右向左入栈 | **被调用者（Callee）**（MSVC 非变参） | 调用前显式加载 `mov ecx, obj_ptr`；函数内大量 `[ecx+offset]`；末尾 `ret 4*N` | MSVC 编译的 C++ 类非静态成员函数（如 `Packet::AddByte`） |
| **`__fastcall`** | 第 1 整型走 `ECX`，第 2 整型走 `EDX`，其余入栈 | **被调用者（Callee）** | 调用前同时给 `ECX`、`EDX` 赋值；函数末尾 `ret 4*(总参-2)` | 性能敏感内核函数、经编译器 LTCG/PGO 优化的内部辅助函数 |

### 2. 本地 `g++ -m32` 真实汇编对比验证

光背表格容易混淆，我们用本地 `g++ 13.3.0 -m32 -O1 -fno-inline -fno-omit-frame-pointer -S -masm=intel` 编译一段无依赖的 C++ 对照代码，亲眼看看同一份逻辑在四种调用约定下生成的真实 32 位 x86 汇编差异：

```cpp
// 文件: calling_conv_demo.cpp (仅用于 -m32 -S 生成 32 位汇编对照)
extern "C" {

// 1. __cdecl: 全部栈传参，调用者平栈
__attribute__((cdecl)) int sum_cdecl(int op, int x, int y) {
    return (op << 8) + x + y;
}

// 2. __stdcall: 全部栈传参，被调用者平栈
__attribute__((stdcall)) int sum_stdcall(int op, int x, int y) {
    return (op << 8) + x + y;
}

// 3. __fastcall: ECX=op, EDX=x, 栈=y，被调用者平栈
__attribute__((fastcall)) int sum_fastcall(int op, int x, int y) {
    return (op << 8) + x + y;
}

// 4. __thiscall: ECX=self(this), 栈=opcode, len，被调用者平栈
struct MiniPacket {
    int length;
    int opcode;
};

__attribute__((thiscall)) int set_header_thiscall(MiniPacket* self, int opcode, int len) {
    self->opcode = opcode;
    self->length = len;
    return len + 2;
}

}
```

下面是上述代码实际编译产出的核心汇编片段（已加逐行中文注释）：

```assembly
; === 1. __cdecl 被调用方：3 个栈参数 [ebp+8], [ebp+12], [ebp+16]，末尾纯 ret ===
sum_cdecl:
    push    ebp
    mov     ebp, esp
    mov     eax, DWORD PTR [ebp+8]      ; 读取第 1 参数 op
    sal     eax, 8                      ; op << 8
    add     eax, DWORD PTR [ebp+12]     ; + x
    add     eax, DWORD PTR [ebp+16]     ; + y
    pop     ebp
    ret                                 ; 不平栈！由调用者执行 add esp, 12

; === 2. __stdcall 被调用方：3 个栈参数 (3*4=12 字节)，末尾 ret 12 ===
sum_stdcall:
    push    ebp
    mov     ebp, esp
    mov     eax, DWORD PTR [ebp+8]      ; 第 1 参数 op
    sal     eax, 8
    add     eax, DWORD PTR [ebp+12]     ; 第 2 参数 x
    add     eax, DWORD PTR [ebp+16]     ; 第 3 参数 y
    pop     ebp
    ret     12                          ; 被调用者弹出 12 字节栈参数！

; === 3. __fastcall 被调用方：ECX=op, EDX=x，仅剩 1 个栈参数 y，末尾 ret 4 ===
sum_fastcall:
    push    ebp
    mov     ebp, esp
    sal     ecx, 8                      ; ECX 直接作为第 1 参数 op
    lea     eax, [ecx+edx]              ; EDX 直接作为第 2 参数 x
    add     eax, DWORD PTR [ebp+8]      ; 第 3 参数 y 位于 [ebp+8]
    pop     ebp
    ret     4                           ; 只需清理栈上的 1 个参数 (4 字节)

; === 4. __thiscall 被调用方：ECX=this，2 个栈参数，末尾 ret 8 ===
set_header_thiscall:
    push    ebp
    mov     ebp, esp
    mov     eax, DWORD PTR [ebp+12]     ; 第 2 显式参数 len
    mov     edx, DWORD PTR [ebp+8]      ; 第 1 显式参数 opcode
    mov     DWORD PTR [ecx+4], edx      ; self->opcode = opcode (偏移 +4)
    mov     DWORD PTR [ecx], eax        ; self->length = len    (偏移 +0)
    add     eax, 2                      ; 返回值放入 EAX
    pop     ebp
    ret     8                           ; 清理 2 个栈参数 (8 字节)
```

再对比调用者 `caller_demo` 中生成的真实调用指令，差异一目了然：

```assembly
; 调用 __cdecl: 压入 3 个参数，返回后调用者立刻 add esp, 12
    push    3
    push    2
    push    1
    call    sum_cdecl
    add     esp, 12                     ; <-- __cdecl 铁证！

; 调用 __stdcall: 压入 3 个参数，返回后无需 add esp
    push    3
    push    2
    push    1
    call    sum_stdcall                 ; <-- 被调用者用 ret 12 自行平栈

; 调用 __fastcall: 第 3 参数入栈，前两参数走 ECX、EDX
    push    3
    mov     edx, 2
    mov     ecx, 1
    call    sum_fastcall                ; <-- ECX + EDX + ret 4 铁证！
```

### 3. 将汇编签名翻译为 C++ 函数原型

一旦从汇编中锁定了调用约定与参数列表，就可以将其写作标准的 C++ 函数指针类型（在 IDA 中按 `Y` 键也可直接应用相同原型以改善反编译可读性）：

```cpp
// Windows 32 位 MSVC 下的函数原型建模示例（用于反编译标注或同构测试桩）
// 注意：在 MSVC 中 __thiscall 允许写在成员函数指针上，
// 而在非成员函数指针上分析时，常可用 __fastcall(void* thisPtr, void* unusedEdx, ...) 兼容寄存器布局
typedef int (__cdecl    *FnSumCdecl)   (int op, int x, int y);
typedef int (__stdcall  *FnSumStdcall) (int op, int x, int y);
typedef int (__fastcall *FnSumFastcall)(int op, int x, int y);
typedef int (__thiscall *FnSetHeader)  (MiniPacket* self, int opcode, int len);
```

> [!WARNING]
> **常见坑点：调用约定判错引发的“延迟崩溃（Stack Imbalance）”**
> 逆向还原函数原型时最隐蔽的灾难，就是把 `__stdcall` 误判成 `__cdecl`（或者反之）：
> - 若真实函数是 `__stdcall`（末尾 `ret 12`），但调用方按 `__cdecl` 额外执行了 `add esp, 12`，`ESP` 会被**多抬高 12 字节**，外层函数自己的局部变量与返回地址被错位覆盖；
> - 若真实函数是 `__cdecl`（末尾纯 `ret`），但调用方按 `__stdcall` 没有平栈，`ESP` 会**滞留 12 字节垃圾数据**，外层函数 `pop ebp; ret` 时会直接跳转到错误地址触发 `Access Violation (0xC0000005)`。
> - **排错铁律**：永远同时核对**调用点后有没有 `add esp, N`** 与**被调用函数末尾是 `ret` 还是 `ret N`**，两者必须严丝合缝互补，绝不能只看一边！

---

## 四、本地可复现实验：自编译“组包—XTEA 加密—发送”管线的动态逆向实战

由于原视频分析的是闭源游戏客户端的特定历史版本，我们不编造任何虚假游戏地址偏移，而是自己在本地编写一个**完全无害、单进程自包含的“序列化组包 → XTEA 加密 → 模拟传输发送”教学程序**，用 `g++` 编译并在 `gdb` 中完整走一遍“底层下断 → 调用栈回溯 → 明密文对照 → 加密算法汇编指纹识别”的实战闭环。

### 1. 编写教学靶标程序 `packet_pipeline_demo.cpp`

```cpp
#include <cstdint>
#include <cstdio>
#include <cstring>

// 标准 XTEA 块加密轮常量 (黄金分割派生魔数: floor(2^32 / phi))
constexpr uint32_t XTEA_DELTA = 0x9E3779B9U;

// 模拟网络封包构建缓冲区（对应逆向分析中的 Packet / NetworkMessage 对象）
struct PacketBuffer {
    uint8_t  data[64];     // 封包字节缓冲（前 2 字节预留明文长度头）
    uint16_t write_pos;    // 当前写入游标
    uint16_t payload_len;  // 负载长度
};

// 模拟网络会话上下文（包含每个连接独立的 128-bit XTEA 会话密钥）
struct NetSession {
    uint32_t socket_id;    // 模拟套接字编号
    uint32_t xtea_key[4];  // 128-bit 会话对称密钥（生命周期绑定单次连接）
    uint32_t seq_num;      // 递增包序号（防重放辅助字段）
    PacketBuffer out_buf;  // 出站封包缓冲区
};

// 工具函数：以十六进制打印字节流（用于本地观察明文与密文差异）
static void dump_hex(const char* label, const uint8_t* buf, size_t len) {
    std::printf("%-18s (%2zu B): ", label, len);
    for (size_t i = 0; i < len; ++i) {
        std::printf("%02X ", buf[i]);
    }
    std::printf("\n");
}

// 1. 底层传输层模拟（类比 Windows 下的 ws2_32!send）
// 逆向入口点：通常先在底层发送函数设断点，再沿调用栈向上回溯
__attribute__((noinline))
int transport_send_raw(uint32_t socket_id, const uint8_t* wire_bytes, size_t len) {
    std::printf("[Transport] socket=%u 发送密文帧:\n", socket_id);
    dump_hex("  Wire Ciphertext", wire_bytes, len);
    return static_cast<int>(len);
}

// 2. XTEA 64-bit 块加密核心（32 轮 Feistel 网络）
__attribute__((noinline))
void xtea_encrypt_block(uint32_t v[2], const uint32_t key[4]) {
    uint32_t v0 = v[0], v1 = v[1], sum = 0;
    for (int round = 0; round < 32; ++round) {
        v0 += (((v1 << 4) ^ (v1 >> 5)) + v1) ^ (sum + key[sum & 3]);
        sum += XTEA_DELTA;
        v1 += (((v0 << 4) ^ (v0 >> 5)) + v0) ^ (sum + key[(sum >> 11) & 3]);
    }
    v[0] = v0;
    v[1] = v1;
}

// 3. 序列化辅助：向缓冲区写入单字节操作码与双字节小端序整数
__attribute__((noinline))
void pkt_begin(PacketBuffer* pkt, uint8_t opcode) {
    std::memset(pkt->data, 0, sizeof(pkt->data));
    pkt->write_pos = 2;              // 偏移 0..1 留给 2 字节明文负载长度
    pkt->data[pkt->write_pos++] = opcode;
    pkt->payload_len = 1;
}

__attribute__((noinline))
void pkt_write_u16(PacketBuffer* pkt, uint16_t val) {
    if (static_cast<size_t>(pkt->write_pos) + 2 <= sizeof(pkt->data)) {
        pkt->data[pkt->write_pos++] = static_cast<uint8_t>(val & 0xFF);
        pkt->data[pkt->write_pos++] = static_cast<uint8_t>((val >> 8) & 0xFF);
        pkt->payload_len += 2;
    }
}

// 4. 封装与加密发送层：补齐 8 字节边界 -> XTEA 加密 -> 调用底层传输函数
__attribute__((noinline))
int session_encrypt_and_send(NetSession* sess) {
    PacketBuffer* pkt = &sess->out_buf;

    // 写入 2 字节内部负载长度（小端序）
    pkt->data[0] = static_cast<uint8_t>(pkt->payload_len & 0xFF);
    pkt->data[1] = static_cast<uint8_t>((pkt->payload_len >> 8) & 0xFF);

    // XTEA 块大小为 8 字节，使用 0x33 填充对齐（教学演示）
    size_t total = pkt->write_pos;
    while (total % 8 != 0) {
        pkt->data[total++] = 0x33;
    }

    dump_hex("[Pre-Encrypt] Plain", pkt->data, total);

    // 逐 8 字节块进行原地 XTEA 加密
    for (size_t offset = 0; offset < total; offset += 8) {
        uint32_t block[2];
        std::memcpy(block, pkt->data + offset, 8);
        xtea_encrypt_block(block, sess->xtea_key);
        std::memcpy(pkt->data + offset, block, 8);
    }

    sess->seq_num++;
    return transport_send_raw(sess->socket_id, pkt->data, total);
}

// 5. 高层业务组包函数（类比客户端内部的“发送移动指令”函数）
__attribute__((noinline))
int build_and_send_move_cmd(NetSession* sess, uint8_t direction, uint16_t step_seq) {
    pkt_begin(&sess->out_buf, 0x65);          // 假设 0x65 为移动操作码
    pkt_write_u16(&sess->out_buf, direction); // 写入方向
    pkt_write_u16(&sess->out_buf, step_seq);  // 写入步进序号
    return session_encrypt_and_send(sess);
}

// 函数原型声明示例：在本地进程内通过强类型函数指针完成契约验证
using MoveCmdFn = int (*)(NetSession*, uint8_t, uint16_t);

int main() {
    NetSession session{};
    session.socket_id = 42;
    session.xtea_key[0] = 0x11223344U;
    session.xtea_key[1] = 0x55667788U;
    session.xtea_key[2] = 0x99AABBCCU;
    session.xtea_key[3] = 0xDDEEFF00U;
    session.seq_num = 0;

    // 通过函数原型指针发起一次合法业务封包测试
    MoveCmdFn send_move = &build_and_send_move_cmd;
    int sent = send_move(&session, 0x01, 1001);
    std::printf("[Done] 已发送字节数=%d, 当前会话序号=%u\n", sent, session.seq_num);
    return 0;
}
```

### 2. 编译与运行结果

在终端执行编译并运行（零警告通过）：

```bash
g++ -O1 -g -fno-inline -fno-omit-frame-pointer -Wall -Wextra \
    packet_pipeline_demo.cpp -o packet_pipeline_demo
./packet_pipeline_demo
```

真实终端输出如下：

```text
[Pre-Encrypt] Plain ( 8 B): 05 00 65 01 00 E9 03 33 
[Transport] socket=42 发送密文帧:
  Wire Ciphertext  ( 8 B): 26 C1 DF 39 E3 D8 58 23 
[Done] 已发送字节数=8, 当前会话序号=1
```

请留意加密前的 8 字节明文 `05 00 65 01 00 E9 03 33` 的逐字节含义：
- `05 00`：小端序 2 字节负载长度 `0x0005`（5 字节）；
- `65`：1 字节移动指令操作码 `0x65`；
- `01 00`：小端序 2 字节移动方向 `1`；
- `E9 03`：小端序 2 字节步进序号 `0x03E9`（即十进制 `1001`）；
- `33`：1 字节块对齐填充，凑齐 XTEA 的 8 字节分组大小。

经过 XTEA 加密后，在底层 `transport_send_raw` 看到的完全变成了无直观语义的密文 `26 C1 DF 39 E3 D8 58 23`。

### 3. GDB 实操回溯：从发送入口逆推加密层与组包层

现在我们模拟真实逆向分析场景：假设只知道底层发送函数 `transport_send_raw`，在 GDB 中下断点并回溯调用栈与反汇编：

```bash
gdb -batch \
  -ex "set disassembly-flavor intel" \
  -ex "b transport_send_raw" \
  -ex "run" \
  -ex "bt" \
  -ex "info registers rdi rsi rdx" \
  -ex "x/8bx \$rsi" \
  -ex "disassemble xtea_encrypt_block" \
  ./packet_pipeline_demo
```

截取关键真实调试输出（Linux x86-64 System V ABI 下前三个参数依次为 `RDI`、`RSI`、`RDX`）：

```text
Breakpoint 1, transport_send_raw (socket_id=42, wire_bytes=0x7fffffffbe88, len=8)
#0  transport_send_raw (socket_id=42, wire_bytes=0x7fffffffbe88, len=8)
#1  0x00005555555553b8 in session_encrypt_and_send (sess=0x7fffffffbe70)
#2  0x0000555555555422 in build_and_send_move_cmd (sess=0x7fffffffbe70, direction=1, step_seq=1001)
#3  0x0000555555555498 in main ()

rdi            0x2a                42
rsi            0x7fffffffbe88      140737488338568
rdx            0x8                 8
0x7fffffffbe88: 0x26  0xc1  0xdf  0x39  0xe3  0xd8  0x58  0x23
```

紧接着查看 `#1` 帧调用的加密子函数 `xtea_encrypt_block` 的真实反汇编（`g++ -O1` 生成）：

```assembly
; 循环前已初始化寄存器：esi = v0, ecx = v1, eax = sum (初值 0), r9 = key
0x0000555555555253 <+20>:  mov    edx, eax                   ; edx = sum
0x0000555555555255 <+22>:  and    edx, 0x3                   ; key 索引: sum & 3
0x0000555555555258 <+25>:  mov    edi, eax                   ; edi = sum
0x000055555555525a <+27>:  add    edi, DWORD PTR [r9+rdx*4]  ; edi = sum + key[sum & 3]
0x000055555555525e <+31>:  mov    edx, ecx                   ; edx = v1
0x0000555555555260 <+33>:  shl    edx, 0x4                   ; v1 << 4
0x0000555555555263 <+36>:  mov    r10d, ecx                  ; r10d = v1
0x0000555555555266 <+39>:  shr    r10d, 0x5                  ; v1 >> 5
0x000055555555526a <+43>:  xor    edx, r10d                  ; (v1 << 4) ^ (v1 >> 5)
...                                                          ; (省略 + v1、^ edi 及累加到 v0/esi)
0x0000555555555273 <+52>:  sub    eax, 0x61c88647            ; 亮点! 等价于 sum += 0x9E3779B9
0x0000555555555278 <+57>:  mov    edx, eax                   ; edx = 更新后的 sum
0x000055555555527a <+59>:  shr    edx, 0xb                   ; sum >> 11
0x000055555555527d <+62>:  and    edx, 0x3                   ; (sum >> 11) & 3
...                                                          ; (省略后半轮对 v1/ecx 的更新)
0x000055555555529b <+92>:  cmp    eax, 0xc6ef3720            ; 32 * 0x9E3779B9 (mod 2^32)
0x00005555555552a0 <+97>:  jne    0x555555555253             ; 循环执行 32 轮
```

> [!TIP]
> **逆向视角衔接：为什么搜 `0x9E3779B9` 经常搜不到 XTEA？**
> 看看上面 `g++ -O1` 真实编译出的两条指令：`sub eax, 0x61c88647` 与 `cmp eax, 0xc6ef3720`！
> 原因在于 32 位无符号补码运算中，加上 `0x9E3779B9` 与减去 `0x61C88647` 在模 $2^{32}$ 下完全等价（`0x9E3779B9 + 0x61C88647 = 0x100000000`），且编译器常把 32 轮计数器直接消除，改为比对最终累积和 `32 * 0x9E3779B9 mod 2^32 = 0xC6EF3720`。
> 在 IDA Pro 或 x64dbg 中使用常量扫描识别 TEA/XTEA 算法时，**务必同时检索 `0x9E3779B9`、`0x61C88647` 和 `0xC6EF3720` 这三个黄金魔数**，以及成对出现的 `shl reg, 4` 与 `shr reg, 5` 移位特征！

此外，从 Frame #1 的反汇编还能顺带还原出 `NetSession` 的真实内存布局：
- `[r13 + 0x00]`：4 字节 `socket_id`（`mov edi, DWORD PTR [r13+0x0]`）
- `[r13 + 0x04]`：16 字节 `xtea_key[4]`（`lea r14, [r13+0x4]` 传入 `xtea_encrypt_block`）
- `[r13 + 0x14]`：4 字节 `seq_num`（`add DWORD PTR [r13+0x14], 0x1`）
- `[r13 + 0x18]`：64 字节 `out_buf.data`（`lea r15, [r13+0x18]` 传入 `transport_send_raw`）
- `[r13 + 0x58]` 与 `[r13 + 0x5A]`：2 字节 `write_pos` 与 2 字节 `payload_len`

---

## 五、蓝队防御与服务端安全架构：为何仅靠 RSA+XTEA 无法防住协议滥用？

站在安全工程师与软件架构师的视角，理解本课的“内部组包函数定位”原理具有极其重要的防御价值。许多初创联机项目或传统 C/S 软件常陷入一个致命误区：**“我们给通信协议上了 RSA 握手 + XTEA/AES 会话加密，应该就绝对防篡改、防外挂/防自动化协议调用了吧？”**

本课揭示的底层现实恰恰击碎了这一幻想：

1. **传输加密只保护“链路”，不保护“端点”**：RSA + XTEA/TLS 只能抵御中间人窃听与外部流量伪造；一旦执行边界进入不受控的客户端本地进程，任何合法业务操作都必然经过“明文序列化 → 调用内部加密封装函数”的路径。
2. **协议安全的核心边界必须在服务端**：客户端进程本质上运行在不可信环境中，永远不能假设“能通过合法 XTEA 密钥解密的封包就是合法玩家操作”。

针对这类协议滥用风险，现代 MMORPG 与高安全 C/S 架构通常构建四层纵深防御：

| 防御层级 | 核心机制 | 工程落地要点 |
| :--- | :--- | :--- |
| **第一层：服务端权威状态机（核心）** | Server-Authoritative Architecture | 客户端只发送**意图（Input Intent）**而非结果；移动距离、地形碰撞、技能冷却（CD）、背包扣减、目标射程全部由服务端状态机独立复算并裁决 |
| **第二层：协议状态与频率约束** | Sequence & Rate Limiting | 为每个指令类型绑定严格的会话状态转换表（如未处于战斗状态拒绝施法包）、单调递增序号防重放，并对异常高频/机械周期（毫秒级固定间隔）请求触发限流与风控标记 |
| **第三层：客户端调用流完整性** | CFI / CFG & Return-Address Audit | 在 Windows 侧启用编译期控制流防护（Control Flow Guard, `/guard:cf`），并对关键敏感接口结合行为遥测与合法调用栈范围审计，提高非预期调用的识别率 |
| **第四层：服务端行为异常检测** | Server-Side Telemetry & ML | 汇总玩家长时间维度的路径轨迹、反应时分布、操作熵值，在服务端离线/准实时识别非人类自动化脚本模式，避免单点依赖客户端对抗 |

> [!TIP]
> **逆向视角衔接：把分析能力转化为安全审计能力**
> 当你在企业中承担协议安全审计或反作弊研发职责时，本课教给你的调用栈回溯、明文边界识别与函数签名还原技术，可直接用于**评估自家客户端是否存在敏感逻辑过度信任客户端的问题**——如果服务端对客户端发来的坐标、伤害值或跳过状态机前置条件的封包照单全收，就必须立刻推动服务端权威重构。

---

## 课后动手小练习

### 练习 1：汇编调用约定判别实战

假设你在 x32dbg 中分析一个 32 位客户端的内部封包发送辅助函数 `sub_401A20`，观测到两处关键汇编片段如下：

```assembly
; 调用点处（Caller）
mov     ecx, esi              ; esi 指向当前 PacketWriter 对象
push    0x000003E9            ; 参数 A
push    0x00000065            ; 参数 B
call    sub_401A20
test    al, al                ; 检查 1 字节布尔返回值
jz      loc_401B10

; 函数末尾（Callee: sub_401A20）
...
mov     al, 1
pop     ebp
ret     8
```

请判断：
1. `sub_401A20` 最可能采用哪一种 32 位调用约定？依据是什么？
2. 写出该函数的 C++ 函数原型（含调用约定、返回类型与参数列表）。

<details><summary>点击查看参考答案与解析</summary>

1. **调用约定为 `__thiscall`**。
   - **依据 1（寄存器传参）**：调用前仅将对象指针 `esi` 放入 `ECX`，没有给 `EDX` 传递业务参数（排除了典型双寄存器传参的 `__fastcall`）。
   - **依据 2（平栈方式）**：调用点压入 2 个 4 字节参数（共 8 字节），`call` 之后**没有** `add esp, 8`；且被调用函数末尾执行 `ret 8`，证明由被调用者自行清理 8 字节栈参数（排除了 `__cdecl`）。
2. **还原的 C++ 函数原型**：
   - 返回值通过 `al`（`EAX` 低 8 位）供 `test al, al` 检测，因此返回类型为 `bool`；
   - 参数从右向左入栈，后压入的 `0x65` 是栈上的第 1 个显式参数，先压入的 `0x3E9` 是第 2 个显式参数。

```cpp
typedef bool (__thiscall *FnSendPacket)(PacketWriter* self, uint32_t opcode, uint32_t param);
```

</details>

### 练习 2：编译器优化后的 XTEA 魔数追踪

在上面的本地实验 `packet_pipeline_demo.cpp` 中，源码明确写了 `sum += 0x9E3779B9U`，但在 `g++ -O1` 生成的反汇编中却只出现了 `sub eax, 0x61c88647` 与 `cmp eax, 0xc6ef3720`。请用 Python 验证这两个常数与 `0x9E3779B9` 在 32 位无符号算术下的等价关系，并思考如果遇到 **64 轮（而非 32 轮）** 的魔改 XTEA，循环终止比对常量会变成什么值？

<details><summary>点击查看参考答案与解析</summary>

使用 Python 在 32 位掩码 `0xFFFFFFFF` 下可直接验证：

```python
DELTA = 0x9E3779B9
MASK32 = 0xFFFFFFFF

# 1. 验证加 DELTA 等价于减 0x61C88647
neg_delta = (-DELTA) & MASK32
print(f"-DELTA (mod 2^32) = 0x{neg_delta:08X}")  # 0x61C88647

# 2. 验证 32 轮后的终止条件
sum_32 = (32 * DELTA) & MASK32
print(f"32 rounds sum     = 0x{sum_32:08X}")     # 0xC6EF3720

# 3. 推导 64 轮魔改 XTEA 的终止条件
sum_64 = (64 * DELTA) & MASK32
print(f"64 rounds sum     = 0x{sum_64:08X}")     # 0x8DDE6E40
```

因此，遇到 64 轮变体时，编译器优化后的循环终值比较常量为 **`0x8DDE6E40`**。此外在 XTEA 解密函数中，循环起始值通常就是 `sum_32`（`0xC6EF3720`），每轮减 `DELTA`（或加 `0x61C88647`）直至 `sum == 0`，这也是快速区分“加密函数”与“解密函数”的经典特征。

</details>

### 练习 3：动手扩展本地 GDB 硬件观测实验

请修改第 4 节的 `packet_pipeline_demo.cpp`，再新增一个业务组包函数 `build_and_send_chat_cmd(NetSession* sess, uint8_t channel, uint16_t msg_id)`，在 `main()` 中连续发送一条移动包和一条聊天包。编译后用 `gdb` 对 `session.out_buf.data[2]` 设置观察点（`watch` 命令，原理等同 x64dbg 的硬件写入断点），记录程序分别在哪些函数停下，并观察同一个内存地址是如何先被写入明文操作码、再被 XTEA 原地覆写为密文的。

<details><summary>点击查看参考答案与解析</summary>

在 GDB 中完成观察点追踪的核心命令如下：

```bash
gdb -q ./packet_pipeline_demo
(gdb) break pkt_begin
(gdb) run
# 停在 pkt_begin 入口后，务必带 -l (-location) 对当前计算出的固定地址 out_buf.data[2] 下硬件写观察点
# （若省略 -l，表达式含寄存器 $rdi 会退化为软件观察点，函数返回后 $rdi 变化会导致误报无关地址）
(gdb) watch -l *(uint8_t*)((char*)$rdi + 2)
(gdb) delete 1   # 删除入口软件断点，仅保留硬件写入观察点以便纯净观测
(gdb) continue
```

预期观测到的典型命中顺序：
1. **第一次命中**：位于 `pkt_begin` 内部，旧值 `0x00` 变为明文操作码 `0x65`（移动包序列化开始）；
2. **第二次命中**：位于 `session_encrypt_and_send` 的 `memcpy(pkt->data + offset, block, 8)` 处，明文 `0x65` 被原地覆写为密文字节 `0xDF`（确认了明文向密文跃迁的精确指令地址）；
3. **第三次与第四次命中**：发送第二条聊天包再次进入 `pkt_begin` 时，函数开头的 `std::memset(pkt->data, 0, sizeof(pkt->data))` 会先将该字节由密文 `0xDF` 清零为 `0x00`（第三次命中），紧接着写入聊天包的新明文操作码（第四次命中）。这说明多条不同业务的封包复用了同一块 `NetSession::out_buf` 缓冲区，也正是 x64dbg 硬件写入断点能在无符号二进制中一击定位所有组包函数的核心原因。

</details>

<!-- NEXT_STEP_NAV_START -->
---

> ⬅️ 上一课：[网络封包与内部函数原型逆向：字符串定位、调用约定与协议序列化分析](./02-tibia-packet-reverse-engineering-tutorial-1-3.md) ｜ 📖 [本课目录](./README.md) ｜ ➡️ 下一课：[3D 引擎射线检测函数的静态逆向定位：IDA Pro 逆推 TraceLine 实战](./04-how-to-find-traceline-reverse-engineering-ida-pro-tutorial.md)
