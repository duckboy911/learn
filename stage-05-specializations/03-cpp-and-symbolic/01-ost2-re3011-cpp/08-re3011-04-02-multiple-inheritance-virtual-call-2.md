# 多继承虚函数调用（下）：this 指针调整 Thunk、虚析构与 IDA/Ghidra 结构体和虚表重构（RE3011 04 02 Multiple Inheritance Virtual Call 2）

> 📍 **当前位置**：[首页](../../../README.md) › [🧭 通关向导](../../../LEARNING-PATH.md) › [阶段 5](../../README.md) › [方向目录](../README.md) › [5.3.1 现代 C++ 二进制逆向（OST2 RE3011）](./README.md) › 第 8 / 9 课

> | 项目 | 内容 |
> | :--- | :--- |
> | **所属阶段** | [阶段 5：细分方向进阶（6 大方向全深度展开）](../../README.md) |
> | **所属课程** | [5.3.1 OST2 — RE3011: 现代 C++ 二进制逆向](./README.md)（第 8 / 9 课） |
> | **原视频 / 课程直达链接** | [YouTube 原视频：RE3011 04 02 Multiple Inheritance Virtual Call 2](https://www.youtube.com/watch?v=qMPVb-3ZhJ8&list=PLUFkSN0XLZ-nHQqoXhGE2IJ0ldDSxOpz3&index=8) ｜ [OST2 RE3011 官方课程页](https://ost2.fyi/RE3011) |
> | **时长 / 章节范围** | 6:59（Section 4: Multiple Inheritance — 第 2 节后半部分：`this` 指针调整 Thunk 原理、多继承虚析构安全释放与反编译工具中的类/虚表重构） |
> | **前置知识** | 已完成 [07 RE3011 04 02 Multiple Inheritance Virtual Call 1](./07-re3011-04-02-multiple-inheritance-virtual-call-1.md)，熟悉多继承多 `vptr` 布局、次级基类偏移 `Δ` 与基础 IDA Pro / Ghidra 结构体操作 |
> | **资料溯源与严谨度标注** | 基于本集原视频元数据与对应核心逆向技术原理编写，原样本逐帧细节与偏移请对照原视频；本课聚焦 OpenSecurityTraining2《RE3011: Reversing C++ Binaries》（主讲：Gal Zaban）第 4 章多继承虚调用的 Thunk 调整与静态重构方法论，文中实验程序、x86-64 反汇编与 GDB 单步跟踪输出均在 Ubuntu 24.04 x86-64（GCC 13.3.0，Itanium C++ ABI）本地实测验证，并同步提供 Windows MSVC ABI 与 IDA/Ghidra 结构体导入模板。 |

---

## 本节学习目标

完成本节理论拆解、GDB 单步实测与静态重构练习后，你将能够：

1. **彻底吃透 `this` 指针调整跳板（Non-virtual Thunk）的存在必然性与底层汇编形态**：理解为什么当通过次级基类指针调用派生类覆写的虚函数时，只能由编译器在次级虚表中插入 `sub rdi/rcx, Δ; jmp target` 的尾跳转跳板来修正 `this`。
2. **解析跨平台 Thunk 命名规则与 GDB 动态追踪全过程**：能够一眼解码 Linux Itanium ABI 的 `_ZThn16_...` 与 Windows MSVC 的 `[thunk]: ... adjustor{16}`，并能通过单步调试亲眼验证 `this` 指针如何从次级子对象地址回退至完整对象首地址。
3. **理解多继承虚析构（Deleting Destructor）的指针回退与堆安全机制**：看懂 `delete base2_ptr` 为何必须经由 `D0` Thunk 修正对象首地址再调用 `operator delete`，并学会利用 C++14 Sized Deallocation 参数秒读派生类总字节数 `sizeof(Derived)`。
4. **掌握无符号二进制中多继承类与多虚表的 IDA Pro / Ghidra 四步重构法**：能够从一段 2–3 条指令的短跳板出发，反向串联次级虚表、主虚表与构造函数，写出完整可导入的 C 结构体与虚表定义，将晦涩的偏移伪代码还原为清晰面向对象逻辑。

---

## 核心英文术语对照表

| 英文术语 | 中文含义 | 本课核心理解 |
| :--- | :--- | :--- |
| **Non-virtual Thunk** | 非虚调整跳板 | Itanium C++ ABI 术语；普通多继承中挂在次级虚表槽位上的微型辅助函数，负责将 `this` 减去固定偏移后直接跳往目标实现 |
| **Adjustor Thunk** | 指针调整跳板（MSVC 称呼） | Windows MSVC 生态对同类机制的常用称呼，符号中通常带有 `adjustor{offset}` 标记（如 `adjustor{16}`） |
| **Tail Jump (`jmp`)** | 尾调用跳转 | Thunk 修正 `this` 后不使用 `call` 而直接使用 `jmp` 跳转至真实函数体，避免破坏栈帧布局并省去额外返回指令 |
| **Itanium `_ZThn` Prefix** | Itanium 负偏移 Thunk 修饰前缀 | GCC/Clang 符号修饰规范：`_ZT`（特殊表/跳板）+ `h`（non-virtual thunk）+ `n<十进制数>`（负偏移量，如 `n16` 代表 `this -= 16`） |
| **Complete Object Destructor (`D1`)** | 完整对象析构函数 | Itanium ABI 析构变体，负责按继承逆序执行派生类与全部基类的析构逻辑，但**不**调用 `operator delete` 释放堆内存 |
| **Deleting Destructor (`D0`)** | 释放型虚析构函数 | Itanium ABI 析构变体，先调用 `D1` 完成析构，再将完整对象首地址传给 `operator delete` 归还堆块；`delete ptr` 通过虚表调用它 |
| **Sized Deallocation (`_ZdlPvm`)** | 带尺寸堆释放 | C++14 引入的 `operator delete(void*, std::size_t)`；逆向时观察传入该函数的第二参数即可直接获得派生类的精确 `sizeof` |
| **Primary Forwarding Slot** | 主虚表直达槽位 | 派生类覆写次级基类虚函数后，编译器同时在主虚表末尾追加直接入口，使 `Derived*` 调用时无需经过 Thunk |
| **Cross-Reference (XREF)** | 交叉引用 | 在 IDA Pro（`X` 键）或 Ghidra 中查找某地址被哪些代码或数据引用；查找 Thunk 的数据 XREF 可直接定位次级虚表 |
| **Local Types / Data Type Manager** | 本地类型库 / 数据类型管理器 | IDA Pro 与 Ghidra 中用于定义 C 结构体与函数指针虚表的核心窗口，可将偏移运算还原为 `obj->vptr->connect(obj)` |
| **Offset-Adjusted Pointer** | 偏移调整指针 | 指向完整对象内部某子对象的指针（如 `SmartSpeaker + 0x10`）；若未经调整直接传给 `free`/`delete` 会导致严重堆错误 |
| **Virtual Thunk (`_ZTv`)** | 虚继承调整跳板 | 用于**虚继承（Virtual Inheritance，菱形继承）**的更复杂跳板，需要运行时查虚表负偏移区取得动态调整量，与普通 `_ZTh` 区分 |

---

## 一、核心矛盾：为什么必须由 Thunk 在运行时修正 `this` 指针？

接续上一课 [07 RE3011 04 02 Multiple Inheritance Virtual Call 1](./07-re3011-04-02-multiple-inheritance-virtual-call-1.md) 留下的核心悬念：假设我们有一个通用分发函数 `dispatch_connect(NetworkDevice* dev)`，它接收一个 `NetworkDevice*` 数组，数组里**同时混装了**两种截然不同的对象：

1. **纯基类对象** `plain_net = new NetworkDevice()`：指针直接指向 `NetworkDevice` 完整对象开头（偏移为 `0`）。
2. **多继承派生类对象向上转型后的指针** `speaker_as_net = static_cast<NetworkDevice*>(speaker)`：指针指向 `SmartSpeaker` 对象内部的 `+0x10` 处（即 `NetworkDevice` 子对象起点）。

现在，`dispatch_connect(dev)` 执行一句简单的 `dev->connect()`。请你站在编译器的角度推演一下面临的死结：

- **调用方（`dispatch_connect`）不能私自做 `sub rdi, 0x10`**：因为在编译 `dispatch_connect` 时，编译器只看到参数类型 `NetworkDevice*`。如果传进来的是 `plain_net`，减 `0x10` 就会直接跑飞到堆块前面的元数据里；如果传进来的是另一个 `class CarRadio : public Display, public Audio, public NetworkDevice`，偏移量甚至可能是 `0x28` 而不是 `0x10`！
- **被调函数本体（`SmartSpeaker::connect()`）也不能私自做 `sub rdi, 0x10`**：因为 `SmartSpeaker::connect()` 既可能通过 `NetworkDevice*` 调用（传入 `speaker + 0x10`），也可能通过 `SmartSpeaker*` 直接调用（传入 `speaker + 0x00`）！本体函数必须保持统一约定：**入口处的 `this` 永远指向 `SmartSpeaker` 完整对象首地址**，这样函数体内部才能用固定偏移读取 `volume`（`+0x08`）、`ip_addr`（`+0x18`）和 `firmware_ver`（`+0x20`）。

**破局之道只有一个——引入中间层，在次级虚表与真实函数本体之间插一块只干一件事的微缩跳板（Thunk）！**

下面的 Mermaid 时序图完整对比了这两种多态调用在运行时的真实控制流：

```mermaid
sequenceDiagram
    participant Caller as 调用方 dispatch_connect
    participant BaseVT as NetworkDevice 虚表
    participant SecVT as SmartSpeaker 次级虚表
    participant Thunk as Non-virtual Thunk
    participant Target as SmartSpeaker connect 本体

    Note over Caller,BaseVT: 情形 1 传入纯基类 plain_net (rdi = 0x4172b0)
    Caller->>BaseVT: 查槽位 +0x00
    BaseVT-->>Caller: 直接返回 NetworkDevice connect 入口

    Note over Caller,Target: 情形 2 传入转型指针 speaker_as_net (rdi = 0x4172e0)
    Caller->>SecVT: 经次级 vptr 查槽位 +0x00
    SecVT-->>Thunk: call 间接跳转进入 Thunk (此时 rdi = 0x4172e0)
    Note right of Thunk: 执行 sub rdi, 0x10 将 this 修正为 0x4172d0
    Thunk->>Target: 尾跳转 jmp 直接进入本体 (栈帧零开销)
    Target-->>Caller: 按正确基址读写 vol/ip/fw 后直接 ret 返回
```

注意图里最优雅的工程设计：**Thunk 最后用的是 `jmp`（尾跳转）而非 `call`**！这意味着堆栈上的返回地址依然是 `dispatch_connect` 的下一条指令；当 `SmartSpeaker::connect()` 执行 `ret` 时，直接一步返回给 `dispatch_connect`，整个跳板既不压栈也不改返回地址，只消耗了两条极轻量的 CPU 指令。

---

## 二、本地复现实验：多态分派与虚析构的完整追踪

为了亲眼观测 `Non-virtual Thunk` 在覆写虚函数与虚析构（`delete dev`）中的真实行为，我们升级上一课的实验代码，编写 `mi_vcall_part2.cpp`：专门加入多态指针容器 `std::vector<NetworkDevice*>`（彻底杜绝静态类型推演）以及通过次级基类指针执行 `delete dev` 的释放函数。

### 1. 编写可复现源码

```cpp
// 文件名：mi_vcall_part2.cpp
// 编译命令：g++ -O1 -fno-inline -fno-devirtualize -fno-pie -no-pie -g mi_vcall_part2.cpp -o mi_vcall_part2
#include <cstdint>
#include <iostream>
#include <vector>

class AudioDevice {
public:
    uint64_t volume = 0x1111111111111111ULL;

    virtual void play_sound() {
        std::cout << "[AudioDevice::play_sound] volume=0x"
                  << std::hex << volume << std::dec << "\n";
    }
    virtual void mute() {
        volume = 0;
        std::cout << "[AudioDevice::mute] muted\n";
    }
    virtual ~AudioDevice() {
        std::cout << "[~AudioDevice] this=" << static_cast<void*>(this) << "\n";
    }
};

class NetworkDevice {
public:
    uint64_t ip_addr = 0x2222222222222222ULL;

    virtual void connect() {
        std::cout << "[NetworkDevice::connect] this=" << static_cast<void*>(this)
                  << " ip=0x" << std::hex << ip_addr << std::dec << "\n";
    }
    virtual void send_packet() {
        std::cout << "[NetworkDevice::send_packet] this=" << static_cast<void*>(this)
                  << " ip=0x" << std::hex << ip_addr << std::dec << "\n";
    }
    virtual ~NetworkDevice() {
        std::cout << "[~NetworkDevice] this=" << static_cast<void*>(this) << "\n";
    }
};

class SmartSpeaker : public AudioDevice, public NetworkDevice {
public:
    uint64_t firmware_ver = 0x3333333333333333ULL;

    void play_sound() override {
        std::cout << "[SmartSpeaker::play_sound] this=" << static_cast<void*>(this)
                  << " vol=0x" << std::hex << volume
                  << " fw=0x" << firmware_ver << std::dec << "\n";
    }

    // 关键观察点：覆写次级基类虚函数，同时访问主基类、次级基类与派生类成员！
    void connect() override {
        std::cout << "[SmartSpeaker::connect] this=" << static_cast<void*>(this)
                  << " vol=0x" << std::hex << volume
                  << " ip=0x" << ip_addr
                  << " fw=0x" << firmware_ver << std::dec << "\n";
    }

    ~SmartSpeaker() override {
        std::cout << "[~SmartSpeaker] this=" << static_cast<void*>(this)
                  << " fw=0x" << std::hex << firmware_ver << std::dec << "\n";
    }
};

// 场景 1：经次级基类指针多态调用 connect() —— 触发 Non-virtual Thunk
__attribute__((noinline))
void dispatch_connect(NetworkDevice* dev) {
    dev->connect();
}

// 场景 2：经派生类指针直接调用 connect() —— 对照观察是否走主虚表直达入口
__attribute__((noinline))
void call_connect_from_derived(SmartSpeaker* spk) {
    spk->connect();
}

// 场景 3：经次级基类指针执行虚析构 delete —— 触发 Deleting Destructor Thunk
__attribute__((noinline))
void destroy_via_network(NetworkDevice* dev) {
    delete dev;
}

int main() {
    NetworkDevice* plain_net = new NetworkDevice();
    SmartSpeaker* speaker = new SmartSpeaker();
    NetworkDevice* speaker_as_net = speaker; // 指针偏移 +0x10

    std::cout << "=== 1. Polymorphic connect() via NetworkDevice* ===\n";
    std::cout << "plain_net      = " << static_cast<void*>(plain_net) << "\n";
    std::cout << "speaker        = " << static_cast<void*>(speaker) << "\n";
    std::cout << "speaker_as_net = " << static_cast<void*>(speaker_as_net) << "\n\n";

    std::vector<NetworkDevice*> devices = { plain_net, speaker_as_net };
    for (NetworkDevice* d : devices) {
        dispatch_connect(d);
    }

    std::cout << "\n=== 2. Direct connect() via SmartSpeaker* ===\n";
    call_connect_from_derived(speaker);

    std::cout << "\n=== 3. Virtual delete via NetworkDevice* ===\n";
    destroy_via_network(plain_net);
    destroy_via_network(speaker_as_net);

    return 0;
}
```

### 2. 编译与运行结果观察

```text
$ g++ -O1 -fno-inline -fno-devirtualize -fno-pie -no-pie -g mi_vcall_part2.cpp -o mi_vcall_part2
$ ./mi_vcall_part2
=== 1. Polymorphic connect() via NetworkDevice* ===
plain_net      = 0x27dbb2b0
speaker        = 0x27dbb2d0
speaker_as_net = 0x27dbb2e0

[NetworkDevice::connect] this=0x27dbb2b0 ip=0x2222222222222222
[SmartSpeaker::connect] this=0x27dbb2d0 vol=0x1111111111111111 ip=0x2222222222222222 fw=0x3333333333333333

=== 2. Direct connect() via SmartSpeaker* ===
[SmartSpeaker::connect] this=0x27dbb2d0 vol=0x1111111111111111 ip=0x2222222222222222 fw=0x3333333333333333

=== 3. Virtual delete via NetworkDevice* ===
[~NetworkDevice] this=0x27dbb2b0
[~SmartSpeaker] this=0x27dbb2d0 fw=0x3333333333333333
[~NetworkDevice] this=0x27dbb2e0
[~AudioDevice] this=0x27dbb2d0
```

请留意输出中的两处核心现象：
- 第 1 部分传给 `dispatch_connect` 的是 `speaker_as_net = 0x27dbb2e0`，但在 `[SmartSpeaker::connect]` 内打印出的 `this` 自动回退成了 **`0x27dbb2d0`**，三个字段均读取无误；
- 第 3 部分将偏移指针 `0x27dbb2e0` 传给 `delete dev` 并未崩溃，三条析构日志依次展示了完整对象与子对象的精准指针切换（`~SmartSpeaker` → `~NetworkDevice` → `~AudioDevice`）。

---

## 三、逐指令拆解：Non-virtual Thunk、GDB 步进与虚析构安全释放

### 1. 拆解 Non-virtual Thunk 与修饰符号规则

使用 `objdump -d -M intel` 查看 `mi_vcall_part2` 的核心汇编：

```asm
; 场景 1 调用点：完全普通的虚函数调用，不知道底层是否是多继承对象
00000000004012b6 <_Z16dispatch_connectP13NetworkDevice>:
  4012b6: endbr64
  4012ba: sub    rsp, 0x8
  4012be: mov    rax, QWORD PTR [rdi]      ; 读取 vptr（对于 speaker_as_net 是次级 vptr）
  4012c1: call   QWORD PTR [rax]           ; 调用虚表槽位 +0x00 -> 命中下方 Thunk！
  4012c3: add    rsp, 0x8
  4012c7: ret

; ★ 编译器自动生成的 Non-virtual Thunk（仅 3 条实质指令！）
00000000004017c6 <_ZThn16_N12SmartSpeaker7connectEv>:
  4017c6: endbr64                          ; Intel CET 间接跳转目标标记
  4017ca: sub    rdi, 0x10                 ; 核心动作：把 this 从次级子对象回退 0x10 至完整对象头！
  4017ce: jmp    401730 <_ZN12SmartSpeaker7connectEv> ; 尾跳转到真实函数体，不压栈
  4017d3: nop

; 场景 2 调用点：经由 SmartSpeaker* 直接调用覆写的 connect()
00000000004012c8 <_Z25call_connect_from_derivedP12SmartSpeaker>:
  4012c8: endbr64
  4012cc: sub    rsp, 0x8
  4012d0: mov    rax, QWORD PTR [rdi]      ; 读取主 vptr (位于偏移 +0x00)
  4012d3: call   QWORD PTR [rax+0x20]      ; 直接调用主虚表槽位 +0x20，绕过 Thunk，零开销！
  4012d6: add    rsp, 0x8
  4012da: ret
```

学会一眼解码符号修饰（Name Mangling），在有部分导出符号的共享库（`.so` / `.dll`）里能省下大量分析时间：

- **Linux GCC / Clang（Itanium ABI）**：`_ZThn16_N12SmartSpeaker7connectEv`
  - `_ZT`：特殊运行时实体前缀；
  - `h`：代表 **non-virtual call offset**（普通多继承 Thunk）；
  - `n16`：`n` 表示负号（negative），`16` 是十进制字节偏移，合起来即 **`this -= 16`（`0x10`）**；
  - `_N12SmartSpeaker7connectEv`：目标函数 `SmartSpeaker::connect()` 的原始修饰名。
- **Windows MSVC（x64 / x86）**：
  - 经 `undname` 或 IDA 解码后显示为 **`[thunk]:public: virtual void __cdecl SmartSpeaker::connect'adjustor{16}' (void)`**；
  - 对应的 64 位汇编为 `sub rcx, 10h; jmp SmartSpeaker::connect`（32 位 x86 `thiscall` 为 `sub ecx, 10h; jmp ...`）。

### 2. GDB 单步直击：亲眼见证 `$rdi` 穿越 Thunk

我们在 `dispatch_connect` 内的 `call QWORD PTR [rax]`（`0x4012c1`）处下断点，实测单步（`si`）穿过 Thunk：

```text
(gdb) set print asm-demangle on
(gdb) b *0x4012c1
(gdb) run
=== 1. Polymorphic connect() via NetworkDevice* ===
plain_net      = 0x4172b0
speaker        = 0x4172d0
speaker_as_net = 0x4172e0

Breakpoint 1, 0x00000000004012c1 in dispatch_connect (dev=0x4172b0)
(gdb) p/x $rdi
$1 = 0x4172b0                         # 第 1 次命中：纯基类 plain_net
(gdb) x/gx $rax
0x402308 <vtable for NetworkDevice+16>: 0x0000000000401602  # 直达 NetworkDevice::connect
(gdb) c

Breakpoint 1, 0x00000000004012c1 in dispatch_connect (dev=0x4172e0)
(gdb) p/x $rdi
$2 = 0x4172e0                         # 第 2 次命中：次级子对象地址 speaker + 0x10！
(gdb) x/gx $rax
0x402370 <vtable for SmartSpeaker+72>:  0x00000000004017c6  # 次级虚表槽位指向 Thunk！
(gdb) si                              # 单步步入 call QWORD PTR [rax]
=> 0x4017c6 <non-virtual thunk to SmartSpeaker::connect()>:     endbr64
   0x4017ca <non-virtual thunk to SmartSpeaker::connect()+4>:   sub    $0x10,%rdi
   0x4017ce <non-virtual thunk to SmartSpeaker::connect()+8>:   jmp    0x401730 <SmartSpeaker::connect()>
(gdb) si                              # 执行 endbr64
(gdb) si                              # 执行 sub $0x10, %rdi
(gdb) p/x $rdi
$3 = 0x4172d0                         # ★ 见证奇迹：$rdi 已精准回退为完整对象首地址 0x4172d0！
(gdb) si                              # 执行尾跳转 jmp 0x401730
=> 0x401730 <SmartSpeaker::connect()>: endbr64
   0x401734 <SmartSpeaker::connect()+4>: push %rbx
```

紧接着看 `SmartSpeaker::connect()` 本体内部对成员变量的读取指令（摘自 `disassemble _ZN12SmartSpeaker7connectEv`）：

```asm
  401735: mov    rbx, rdi             ; rbx = 调整后的完整对象首地址 0x4172d0
  ...
  40176f: mov    rsi, QWORD PTR [rbx+0x8]   ; 读取 AudioDevice::volume   (0x4172d8)
  ...
  401788: mov    rsi, QWORD PTR [rbx+0x18]  ; 读取 NetworkDevice::ip_addr (0x4172e8)
  ...
  4017a1: mov    rsi, QWORD PTR [rbx+0x20]  ; 读取 SmartSpeaker::fw_ver   (0x4172f0)
```

三处成员访问全部基于完整对象基址 `rbx` 寻址——一旦缺了那一行 `sub rdi, 0x10`，三条内存读取将整体向后滑移 16 字节，最后一条 `[rbx+0x20]` 甚至会直接越界读取相邻堆块的数据！

### 3. 容易被忽视的关键战场：多继承虚析构（`D0` Thunk）与堆安全

再来拆解场景 3：`destroy_via_network(NetworkDevice* dev)` 执行 `delete dev` 时背后发生的真实汇编：

```asm
00000000004012db <_Z19destroy_via_networkP13NetworkDevice>:
  4012db: endbr64
  4012df: test   rdi, rdi             ; delete nullptr 在 C++ 中安全无操作，必须先判空
  4012e2: je     4012f3               ; 为空则直接返回
  4012e4: sub    rsp, 0x8
  4012e8: mov    rax, QWORD PTR [rdi] ; 读取次级 vptr
  4012eb: call   QWORD PTR [rax+0x18] ; ★ 槽位 +0x18 为 Deleting Destructor (D0)！
  4012ee: add    rsp, 0x8
  4012f2: ret
  4012f3: ret

; 次级虚表槽位 +0x18 指向的 D0 Thunk
00000000004018a6 <_ZThn16_N12SmartSpeakerD0Ev>:
  4018a6: endbr64
  4018aa: sub    rdi, 0x10            ; 将待释放指针从 speaker+0x10 修正回堆分配器真正的 chunk 首地址！
  4018ae: jmp    40188a <_ZN12SmartSpeakerD0Ev>

; 真正的 Deleting Destructor 本体
000000000040188a <_ZN12SmartSpeakerD0Ev>:
  40188a: endbr64
  40188e: push   rbx
  40188f: mov    rbx, rdi             ; 保存完整堆块首地址 (0x4172d0)
  401892: call   40169e <_ZN12SmartSpeakerD1Ev> ; 执行完整析构链 (~SmartSpeaker -> ~NetworkDevice -> ~AudioDevice)
  401897: mov    esi, 0x28            ; ★ C++14 Sized Deallocation：精确传入对象总大小 0x28 (40 字节)！
  40189c: mov    rdi, rbx             ; 传入修正后的真实堆块首地址
  40189f: call   401180 <_ZdlPvm@plt> ; 调用 operator delete(void*, unsigned long)
  4018a4: pop    rbx
  4018a5: ret
```

> [!TIP]
> **逆向视角衔接（从 `D0` 虚析构函数秒杀对象大小 `sizeof`）**：很多同学习惯去翻 `operator new(size)` 调用点来找对象大小，但在复杂工程里构造点可能分散在工厂函数或自定义内存池中。借助现代 C++14+ 的 **Sized Deallocation**，只要你找到类的 `D0` Deleting Destructor（Itanium ABI 虚表第 2 个析构槽位，或 Windows MSVC `scalar deleting destructor`），直接看传给 `operator delete` 的第二个参数（本例 `mov esi, 0x28`），就能**零误差直接读出 `sizeof(Derived) = 40` 字节**！

---

## 四、实战方法论：在 IDA Pro / Ghidra 中识别 Thunk 并重构多继承类与多虚表

在真实的无符号（Stripped）二进制分析中（这正是 OST2 RE3011 的终极实战目标），你看不到 `_ZThn16_N12SmartSpeaker7connectEv` 这样贴心的符号名，看到的往往是一堆 `sub_4017C6`、`off_402370` 以及满屏令人生畏的指针强转伪代码。

### 1. 无符号多继承逆向四步法

```mermaid
flowchart LR
    S1["步骤 1: 扫描短函数特征 sub rdi/rcx, Δ 后紧接 jmp"] --> S2["步骤 2: 查找该 Thunk 的数据 XREF 锁定次级虚表"]
    S2 --> S3["步骤 3: 追溯次级虚表写入点 锁定构造函数与主虚表"]
    S3 --> S4["步骤 4: 在 IDA/Ghidra 定义嵌套结构体与双虚表类型"]
```

每一步的具体操作要点如下：

1. **步骤 1 — 捕捉 Thunk 指纹并提取精确偏移 `Δ`**：
   - 任何函数体只有 2–3 条指令，形如 `sub rdi, 0x10; jmp sub_401730`（Windows x64 为 `sub rcx, 0x10; jmp sub_xxx`），几乎 100% 是 **Adjustor Thunk**。
   - **立即收获两项硬核情报**：目标 `sub_401730` 是派生类覆写的虚函数本体；次级基类在派生类内的偏移量就是 **`Δ = 0x10`**。
2. **步骤 2 — 按 `X` 查数据交叉引用（XREF），直接命中次级虚表**：
   - 在 IDA Pro 中将光标停在 Thunk 首地址按 `X`（Ghidra 中使用 `References -> Show References to Address`）。
   - 因为 Thunk 几乎只会被放进虚表槽位里，它的 XREF 会直接把你送到 `.rodata` / `.rdata` 中的**次级虚表（Secondary Vtable）**！
   - 顺手检查该虚表上方 `-0x10`（Linux）的 `offset-to-top` 是否正好为 `-Δ`（如 `0xfffffffffffffff0`），以及旁边 RTTI 指针指向的 `typeinfo`（若未裁剪 RTTI，甚至可直接读出明文类名！）。
3. **步骤 3 — 追查次级虚表地址的代码 XREF，秒定位派生类构造函数**：
   - 对次级虚表首地址按 `X`，找到将它写入 `[reg+0x10]` 的函数——这就是**派生类构造函数（或析构函数）**！
   - 紧挨着这条指令的上方，通常就是将**主虚表**写入 `[reg+0x00]` 的指令。至此，同一派生类的主虚表、次级虚表、偏移量 `Δ`、所有基类构造函数调用顺序已经全部锁死。
4. **步骤 4 — 在 IDA Local Types / Ghidra Data Type Manager 建立嵌套结构体与双虚表**：
   - 核心原则：**分别为主基类、次级基类定义各自的 `vtable` 函数指针结构体与类结构体，再让派生类结构体按准确偏移嵌套两个基类结构体**！

### 2. 可直接导入 IDA Pro / Ghidra 的 C 结构体与虚表重构模板

下面这段标准 C 类型声明可以直接通过 **IDA Pro `Shift+F1`（Local Types）→ `Insert`** 或 **Ghidra `File -> Parse C Source...`** 导入（实际工程中按需调整函数签名与目标位宽）：

```c
// 可导入 IDA Pro (Local Types) / Ghidra (Data Type Manager) 的多继承类型定义
#include <stdint.h>

// 前向声明，便于虚表函数指针引用正确的 this 指针类型
struct AudioDevice;
struct NetworkDevice;
struct SmartSpeaker;

// 1. 主虚表结构（包含 AudioDevice 原有槽位 + SmartSpeaker 覆写/新增槽位）
struct SmartSpeaker_PrimaryVtable {
    void (*play_sound)(struct SmartSpeaker *this_ptr);   // +0x00: 覆写 AudioDevice::play_sound
    void (*mute)(struct AudioDevice *this_ptr);          // +0x08: 继承自 AudioDevice::mute
    void (*dtor_complete)(struct SmartSpeaker *this_ptr);// +0x10: D1 完整析构
    void (*dtor_deleting)(struct SmartSpeaker *this_ptr);// +0x18: D0 释放析构
    void (*connect_direct)(struct SmartSpeaker *this_ptr);// +0x20: 主虚表直达 connect 入口
};

// 2. 次级虚表结构（供 NetworkDevice 子对象视角使用，偏移 +0x10 处）
struct SmartSpeaker_SecondaryVtable {
    void (*connect_thunk)(struct NetworkDevice *this_ptr);      // +0x00: Thunk -> sub rdi,0x10 -> connect
    void (*send_packet)(struct NetworkDevice *this_ptr);        // +0x08: 未覆写，直接调基类
    void (*dtor_complete_thunk)(struct NetworkDevice *this_ptr);// +0x10: Thunk -> D1
    void (*dtor_deleting_thunk)(struct NetworkDevice *this_ptr);// +0x18: Thunk -> D0
};

// 3. 主基类结构体（大小 0x10 = 16 字节）
struct AudioDevice {
    struct SmartSpeaker_PrimaryVtable *vptr_audio; // +0x00
    uint64_t volume;                               // +0x08
};

// 4. 次级基类结构体（大小 0x10 = 16 字节）
struct NetworkDevice {
    struct SmartSpeaker_SecondaryVtable *vptr_net; // +0x00 (在 SmartSpeaker 内为 +0x10)
    uint64_t ip_addr;                              // +0x08 (在 SmartSpeaker 内为 +0x18)
};

// 5. 完整多继承派生类结构体（总大小 0x28 = 40 字节）
struct SmartSpeaker {
    struct AudioDevice base_audio;     // +0x00 .. +0x0F (16 字节)
    struct NetworkDevice base_network; // +0x10 .. +0x1F (16 字节)
    uint64_t firmware_ver;             // +0x20 .. +0x27 (8 字节)
};
```

将上述类型应用到反编译变量后，我们来对比一下**重构前 vs 重构后**的反编译伪代码观感差异：

```c
// === 重构前（原始未标类型伪代码，几乎无法直视） ===
void __fastcall sub_401730(__int64 a1) {
    log_fields(a1, *(_QWORD *)(a1 + 8), *(_QWORD *)(a1 + 24), *(_QWORD *)(a1 + 32));
}
void __fastcall sub_40120B(__int64 a1) {
    (*(void (__fastcall **)(__int64))(*(_QWORD *)(a1 + 16) + 8LL))(a1 + 16);
}

// === 重构后（应用 SmartSpeaker 与双虚表结构体，语义瞬间拉满！） ===
void __fastcall SmartSpeaker::connect(struct SmartSpeaker *this) {
    log_fields(this, this->base_audio.volume, this->base_network.ip_addr, this->firmware_ver);
}
void __fastcall call_network_from_derived(struct SmartSpeaker *spk) {
    spk->base_network.vptr_net->send_packet(&spk->base_network);
}
```

> [!TIP]
> **逆向视角衔接（大型 C++ 软件的批量自动化扫描技巧）**：面对浏览器（Chromium Blink）、游戏引擎或大型桌面客户端这种包含数万个类的巨型二进制，手工一个个找 Thunk 太耗时。你可以在 IDAPython 或 Ghidra Script 中扫描所有长度在 8–20 字节以内、仅由 `sub/add rdi|rcx, imm` + `jmp target` 构成的微型函数，自动提取 `(thunk_ea, delta, target_ea)` 三元组并回查数据 XREF——短短几秒就能绘制出整座二进制的**多继承关系骨架图**（这也正是 OST2 RE3011 讲师 Gal Zaban 研发的开源插件 *Virtuailor* 等现代 C++ 逆向辅助工具的核心思想之一）。

---

> [!WARNING]
> **常见坑点与避坑指南**：
> 1. **切勿给 Thunk 与目标本体设错参数类型**：Thunk 入口处的 `rdi`/`rcx` 是 **`NetworkDevice*`**，经 `sub rdi, 0x10` 跳入本体后才变成 **`SmartSpeaker*`**。若在 IDA/Ghidra 误把本体首参设成 `NetworkDevice*`，反编译器会吐出混乱的负偏移访问（如 `*(a1 - 16)`）。
> 2. **无虚析构函数的次级基类 `delete` 属于严重堆安全隐患**：若忘记给 `~NetworkDevice()` 加 `virtual`，执行 `delete speaker_as_net` 时不会经由 `D0` Thunk 回退偏移，而是直接把错位地址 `speaker + 0x10` 传给 `operator delete`，导致 glibc `ptmalloc2` / Windows Heap 报错中止或破坏堆元数据。代码审计中多态基类析构函数**必须声明为 `virtual`**。
> 3. **区分 Non-virtual Thunk（`_ZTh`）与 Virtual Thunk（`_ZTv`）**：普通多继承偏移静态固定（`sub rdi, 0x10`）；而菱形**虚继承**的基类偏移在编译期不固定，编译器会生成 `_ZTv` 跳板，需运行时查虚表负偏移区取得动态调整量（如 `mov rax, [rdi]; add rdi, [rax-0x18]; jmp target`）。

---

## 课后动手小练习

### 练习 1：手动解码 Itanium C++ ABI 与 MSVC Thunk 符号

你在分析两个跨平台版本的同一款网络客户端时，分别在 Linux `.so` 与 Windows `.dll` 的次级虚表中看到了如下符号：
- Linux 符号：`_ZThn32_N11TlsEndpoint9handshakeEv`
- Windows 符号：`[thunk]:public: virtual void __cdecl TlsEndpoint::handshake'adjustor{32}' (void)`

请回答：
1. 这两个 Thunk 在 x86-64 下分别对应哪两条核心汇编指令（注意寄存器差异与十六进制偏移）？
2. 根据符号中的数字 `32`，你能推断出目标函数所属的次级基类子对象位于 `TlsEndpoint` 完整对象的哪个十六进制偏移处？

<details><summary>点击查看参考答案与解析</summary>

1. **跨平台核心汇编指令**（十进制 `32` = 十六进制 **`0x20`**）：
   - **Linux x86-64（System V ABI，`this` 在 `rdi`）**：
     ```asm
     sub rdi, 0x20
     jmp TlsEndpoint::handshake()
     ```
   - **Windows x64（MSVC ABI，`this` 在 `rcx`）**：
     ```asm
     sub rcx, 0x20
     jmp TlsEndpoint::handshake()
     ```
2. **次级基类偏移推断**：
   - Thunk 将 `this` 减去 `0x20` 才回到完整 `TlsEndpoint` 对象首地址，说明该次级基类子对象精确位于 `TlsEndpoint` 对象内部的 **`+0x20`（32 字节）** 偏移处。

</details>

### 练习 2：综合无符号逆向推理（从 Thunk + `D0` 析构函数还原整个类）

某无符号 Linux x86-64 二进制中有以下三段关键反汇编：

```asm
; 片段 1：出现在次级虚表 0x404240 槽位 +0x18
sub_401990:
    sub    rdi, 0x18
    jmp    sub_401960

; 片段 2：sub_401960
sub_401960:
    push   rbx
    mov    rbx, rdi
    call   sub_401800
    mov    esi, 0x30
    mov    rdi, rbx
    call   _ZdlPvm@plt
    pop    rbx
    ret

; 片段 3：sub_401700（将 0x404240 写入对象内存的代码）
sub_401700:
    push   rbx
    mov    rbx, rdi
    call   sub_401600
    lea    rdi, [rbx+0x18]
    call   sub_401640
    mov    QWORD PTR [rbx], 0x404200
    mov    QWORD PTR [rbx+0x18], 0x404240
    mov    QWORD PTR [rbx+0x28], 0
    pop    rbx
    ret
```

请完整推断：
1. 该派生类对象的总字节大小 `sizeof(Derived)` 是多少？判断依据是什么？
2. 派生类有几个多态基类？主基类子对象占多少字节？次级基类子对象从哪个偏移开始，最大可能占多少字节？
3. `sub_401960`、`sub_401800` 和 `sub_401700` 分别是什么角色的函数？

<details><summary>点击查看参考答案与解析</summary>

1. **对象总大小 `sizeof(Derived) = 0x30`（48 字节）**：
   - 判断依据来自片段 2 中的 `mov esi, 0x30; call _ZdlPvm@plt`——这是 C++14 Sized Deallocation 调用 `operator delete(void*, size_t)` 时编译器硬编码传入的精确对象大小；同时也能与片段 3 中写入最高字段 `[rbx+0x28]`（8 字节，覆盖 `+0x28 .. +0x2F`，共 48 字节）交叉印证！
2. **类内存布局推断**：
   - **2 个多态基类**：片段 3 连续写入了两个虚表指针（主虚表 `0x404200` 写入 `[rbx+0x00]`，次级虚表 `0x404240` 写入 `[rbx+0x18]`）。
   - **主基类子对象**：占 `0x18`（24 字节，`+0x00 .. +0x17`）。
   - **次级基类子对象**：从 `+0x18` 开始（与片段 1 Thunk 的 `sub rdi, 0x18` 严丝合缝！），由于派生类自有成员从 `+0x28` 开始，次级基类子对象最大占 `0x28 - 0x18 = 0x10`（16 字节，`+0x18 .. +0x27`）。
3. **函数角色映射**：
   - `sub_401990`：次级虚表上的 **`D0` Deleting Destructor Thunk**；
   - `sub_401960`：派生类 **`D0` Deleting Destructor**（调用析构链并释放 48 字节堆块）；
   - `sub_401800`：派生类 **`D1` Complete Object Destructor**（按逆序执行派生类与各基类析构）；
   - `sub_401700`：派生类**构造函数**（`sub_401600` 为主基类构造，`sub_401640` 为次级基类构造）。

</details>

### 练习 3：动手对比“移除 `virtual` 析构”后的危险变化（仅限观察汇编，请勿依赖未定义行为）

将本文 `mi_vcall_part2.cpp` 复制一份到 `/tmp/test_nonvirtual_dtor.cpp`，把 `NetworkDevice::~NetworkDevice()` 前的 `virtual` 去掉，仅编译并反汇编 `destroy_via_network(NetworkDevice*)`（**先看汇编再决定是否思考后果**）。对比加上 `virtual` 前后的指令差异，说明为什么去掉 `virtual` 后通过 `NetworkDevice*` 删除 `SmartSpeaker` 会引发堆指针错位。

<details><summary>点击查看参考答案与解析</summary>

1. **反汇编变化**：
   - 当 `~NetworkDevice()` 为虚函数时，`destroy_via_network` 执行 `mov rax, [rdi]; call QWORD PTR [rax+0x18]`，运行时借次级虚表进入 `_ZThn16_N12SmartSpeakerD0Ev` 把 `rdi` 减 `0x10` 再释放完整堆块。
   - 去掉 `virtual` 后，编译器静态绑定了非虚析构函数：`destroy_via_network` 会**跳过虚表查找**，直接顺序生成 `call NetworkDevice::~NetworkDevice()` 紧接 `mov esi, 0x10; call _ZdlPvm@plt`！
2. **安全与稳定性后果**：
   - 第一，派生类 `~SmartSpeaker()` 和主基类 `~AudioDevice()` 的析构代码根本不会被执行，造成资源泄漏；
   - 第二，也是最致命的——`operator delete` 收到的地址仍然是偏移后的次级子对象地址 **`speaker + 0x10`**（且尺寸误传为 `0x10` 而非 `0x28`），而非堆分配器当初返回的合法 chunk 起始地址 `speaker + 0x00`！glibc `ptmalloc2` 校验 chunk 头部元数据时将立刻检测到非法指针并触发 `SIGABRT` 中止进程。这从底层彻底印证了 Effective C++ 铁律：**为多态基类声明 `virtual` 析构函数**。

</details>

<!-- NEXT_STEP_NAV_START -->
---

> ⬅️ 上一课：[多继承虚函数调用（上）：多 vptr 布局、次级基类指针转型与虚表派发路径](./07-re3011-04-02-multiple-inheritance-virtual-call-1.md) ｜ 📖 [本课目录](./README.md) ｜ ➡️ 下一课：[C++ 基础模板逆向：单态化实例化、内存布局、名称修饰与 IDA/Ghidra 重构](./09-re3011-05-01-basictemplates.md)
