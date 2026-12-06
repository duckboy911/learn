# 多继承虚函数调用（上）：多 vptr 布局、次级基类指针转型与虚表派发路径（RE3011 04 02 Multiple Inheritance Virtual Call 1）

> 📍 **当前位置**：[首页](../../../README.md) › [🧭 通关向导](../../../LEARNING-PATH.md) › [阶段 5](../../README.md) › [方向目录](../README.md) › [5.3.1 现代 C++ 二进制逆向（OST2 RE3011）](./README.md) › 第 7 / 9 课

> | 项目 | 内容 |
> | :--- | :--- |
> | **所属阶段** | [阶段 5：细分方向进阶（6 大方向全深度展开）](../../README.md) |
> | **所属课程** | [5.3.1 OST2 — RE3011: 现代 C++ 二进制逆向](./README.md)（第 7 / 9 课） |
> | **原视频 / 课程直达链接** | [YouTube 原视频：RE3011 04 02 Multiple Inheritance Virtual Call 1](https://www.youtube.com/watch?v=2rXPez_1E9w&list=PLUFkSN0XLZ-nHQqoXhGE2IJ0ldDSxOpz3&index=7) ｜ [OST2 RE3011 官方课程页](https://ost2.fyi/RE3011) |
> | **时长 / 章节范围** | 6:01（Section 4: Multiple Inheritance — 第 2 节前半部分：多继承对象多虚表结构、指针向上转型偏移与不同视角的虚调用汇编分析） |
> | **前置知识** | 已完成 [05 RE3011 03 02 VirtualFunctionCalls](./05-re3011-03-02-virtualfunctioncalls.md) 与 [06 RE3011 04 01 Multiple Inheritance](./06-re3011-04-01-multiple-inheritance.md)，熟悉 x86-64 汇编、System V AMD64 / MSVC x64 调用约定与基础 GDB 用法 |
> | **资料溯源与严谨度标注** | 基于本集原视频元数据与对应核心逆向技术原理编写，原样本逐帧细节与偏移请对照原视频；本课聚焦 OpenSecurityTraining2《RE3011: Reversing C++ Binaries》（主讲：Gal Zaban）第 4 章多继承虚调用核心机制，文中教学级 C++ 实验代码、x86-64 反汇编与 GDB 内存转储均在 Ubuntu 24.04 x86-64（GCC 13.3.0，Itanium C++ ABI）本地实测验证，同时补充 Windows MSVC ABI 对照以覆盖跨平台逆向场景。 |

---

## 本节学习目标

完成本节理论剖析与本地复现实验后，你将能够：

1. **看穿多继承对象中的多 `vptr` 内存排布**：能够准确画出 `Derived : public Base1, public Base2` 的完整堆内存布局，区分主虚表指针（Primary `vptr`）与次级虚表指针（Secondary `vptr`）在对象内的偏移位置。
2. **识别次级基类向上转型（Upcast）的典型汇编指纹**：看懂编译器为何在 `static_cast<Base2*>(derived)` 时插入“指针加偏移 + 空指针判断 + 条件传送（`cmove`）”指令，并借此在无符号二进制中迅速锁定次级基类偏移量 `Δ`。
3. **拆解多继承下的三类核心虚函数调用路径**：能够对比区分“经由主基类指针调用”“经由派生类指针调用未覆写的次级基类虚函数”与“经由次级基类指针调用”在汇编层读取 `vptr`、传递 `this` 指针和索引虚表槽位上的差异。
4. **读懂 Itanium C++ ABI 合并虚表并与 Windows MSVC 独立虚表互译**：能看懂 GDB 内存中 `offset-to-top`（特别是负值 `-0x10`）、RTTI 指针以及主/次虚表槽位分布，为下一课攻克 `this` 指针调整跳板（Thunk）打下完整地基。

---

## 核心英文术语对照表

| 英文术语 | 中文含义 | 本课核心理解 |
| :--- | :--- | :--- |
| **Multiple Inheritance (MI)** | 多继承 | 一个派生类同时继承两个及以上非虚基类（如 `Derived : public Base1, public Base2`），对象内部按声明顺序依次内嵌各基类子对象 |
| **Base Class Subobject** | 基类子对象 | 完整派生类对象内存中的某一段连续区域，其内部字段排布与独立实例化该基类时保持一致，便于复用基类成员函数 |
| **Primary `vptr`** | 主虚表指针 | 位于派生类对象偏移 `+0x00` 处的虚表指针，由第一个多态基类与派生类共享，指向主虚表段 |
| **Secondary `vptr`** | 次级虚表指针 | 位于非首个多态基类子对象起始偏移（如 `+0x10`）处的额外虚表指针，专供该次级基类视角下的动态派发使用 |
| **Upcast (Pointer Adjustment)** | 向上转型（指针调整） | 将派生类指针隐式或显式转换为基类指针；转向主基类时地址不变，转向次级基类时编译器必须将指针数值加上固定偏移 `Δ` |
| **Null-Pointer Check on Cast** | 转型空指针保护 | C++ 标准要求空指针转型后仍为空指针，因此次级基类转型汇编中常见 `lea` 配合 `test` 与 `cmove`/`je` 指令 |
| **Virtual Call Dispatch** | 虚函数动态派发 | 运行时经由对象内的 `vptr` 找到 `vtable`，再按固定槽位偏移取出函数地址并发起间接调用（`call [rax+offset]`） |
| **Offset-to-Top** | 到完整对象顶部偏移 | Itanium C++ ABI 虚表元数据字段，位于 `vptr` 目标地址之前 `-0x10` 处；主虚表为 `0`，次级虚表为负值（如 `-0x10`） |
| **Itanium C++ ABI** | Itanium C++ 二进制接口 | Linux（GCC / Clang）与 macOS 普遍采用的 C++ ABI 规范；多继承派生类的主/次虚表合并存放在同一个 `_ZTV` 符号数组内 |
| **MSVC `vftable`** | MSVC 虚函数表 | Windows Visual C++ 编译器使用的虚表实现；多继承派生类会为每个多态基类生成独立命名的 `vftable` 符号 |
| **`this` Pointer Register** | `this` 指针传参寄存器 | 成员函数隐含首参所在寄存器：Linux x86-64 使用 `rdi`，Windows x64 使用 `rcx`，Windows x86 `thiscall` 使用 `ecx` |
| **Devirtualization** | 去虚化优化 | 编译器在静态确定对象真实类型时，跳过 `vptr` 间接查表而直接发出普通 `call` 的优化；教学分析常需用 `-fno-devirtualize` 观察原始派发 |

---

## 一、从单继承到多继承：为什么虚函数调用突然变复杂？

在上一课 [06 RE3011 04 01 Multiple Inheritance](./06-re3011-04-01-multiple-inheritance.md) 中，我们已经了解了多继承对象的内存布局与构造函数行为。回顾单继承世界里一个极省心的隐含前提：无论是 `Derived*` 还是 `Base*`，两者的**内存地址数值完全相同**，对象的 `+0x00` 永远是唯一的 `vptr`。

进入多继承（如 `class SmartSpeaker : public AudioDevice, public NetworkDevice`）后，这一前提**对第二个及以后的基类彻底失效**：

1. 主基类 `AudioDevice` 子对象占据 `+0x00 .. +0x0F`（16 字节），因此 `AudioDevice*` 与 `SmartSpeaker*` 地址相同；
2. 次级基类 `NetworkDevice` 子对象紧随其后，落在 `+0x10 .. +0x1F`（16 字节），拥有独立的次级 `vptr`；
3. 派生类自有成员 `firmware_ver` 位于 `+0x20 .. +0x27`（8 字节）。

因此，**同一个 `SmartSpeaker` 对象同时存在两个合法地址视图、两根 `vptr` 与两套不同槽位编号的虚表入口**。下面这张流程图汇总了不同指针类型发起虚调用时的完整派发路径：

```mermaid
flowchart TD
    OBJ["SmartSpeaker 完整对象首地址 base"] --> P1["AudioDevice 视图: 地址 base + 0x00"]
    OBJ --> P2["SmartSpeaker 视图: 地址 base + 0x00"]
    OBJ --> P3["NetworkDevice 视图: 向上转型为 base + 0x10"]

    P1 --> V1["读取主 vptr: 位于 base + 0x00"]
    P2 --> V1
    P2 --> V2A["调用未覆写的次级虚函数: 读取次级 vptr 并把 this 调整为 base + 0x10"]
    P3 --> V2B["读取次级 vptr: 位于 NetworkDevice 指针 + 0x00"]

    V1 --> T1["主虚表段 Primary Vtable: 含 AudioDevice 槽位与派生类覆写入口"]
    V2A --> T2["次级虚表段 Secondary Vtable: 含 NetworkDevice 槽位"]
    V2B --> T2

    T2 --> D1["未覆写函数如 send_packet: 直接进入 NetworkDevice 原函数"]
    T2 --> D2["已覆写函数如 connect: 进入调整跳板 Thunk 再修正 this"]
```

本课（Virtual Call 1）聚焦多 `vptr` 虚表结构、指针转型及 `D1` 路径的真实汇编；最关键的 `D2` 路径（通过 Thunk 修正 `this` 指针）将在下一课 [08 RE3011 04 02 Multiple Inheritance Virtual Call 2](./08-re3011-04-02-multiple-inheritance-virtual-call-2.md) 深入拆解。

---

## 二、本地动手实验：搭建可复现的多继承虚调用靶标

为了避免凭空臆测汇编指令，我们在 Linux x86-64 环境下编写一个极简、无害、字段取值具有明显十六进制特征（`0x1111...`、`0x2222...`、`0x3333...`）的 C++ 教学程序 `mi_vcall_part1.cpp`。这些标志性的填充值能让你在 GDB 内存转储里一眼分清哪一段字节属于哪个基类。

### 1. 编写源码并编译

```cpp
// 文件名：mi_vcall_part1.cpp
// 编译命令：g++ -O1 -fno-inline -fno-devirtualize -fno-pie -no-pie -g mi_vcall_part1.cpp -o mi_vcall_part1
#include <cstdint>
#include <iostream>

// 主基类（第一基类）：大小 16 字节（8 字节 vptr + 8 字节 volume）
class AudioDevice {
public:
    uint64_t volume = 0x1111111111111111ULL; // 特征值，方便在内存中定位主基类数据

    virtual void play_sound() {
        std::cout << "[AudioDevice::play_sound] volume=0x"
                  << std::hex << volume << std::dec << "\n";
    }
    virtual void mute() {
        volume = 0;
        std::cout << "[AudioDevice::mute] muted\n";
    }
    virtual ~AudioDevice() = default; // 虚析构保证多态安全释放
};

// 次级基类（第二基类）：大小 16 字节（8 字节 vptr + 8 字节 ip_addr）
class NetworkDevice {
public:
    uint64_t ip_addr = 0x2222222222222222ULL; // 特征值，方便定位次级基类数据

    virtual void connect() {
        std::cout << "[NetworkDevice::connect] ip=0x"
                  << std::hex << ip_addr << std::dec << "\n";
    }
    virtual void send_packet() {
        std::cout << "[NetworkDevice::send_packet] sent via base\n";
    }
    virtual ~NetworkDevice() = default;
};

// 派生类：同时继承 AudioDevice 与 NetworkDevice，总大小 40 字节 (0x28)
class SmartSpeaker : public AudioDevice, public NetworkDevice {
public:
    uint64_t firmware_ver = 0x3333333333333333ULL; // 派生类自有成员，位于偏移 +0x20

    // 覆写主基类虚函数
    void play_sound() override {
        std::cout << "[SmartSpeaker::play_sound] vol=0x" << std::hex << volume
                  << " fw=0x" << firmware_ver << std::dec << "\n";
    }

    // 覆写次级基类虚函数 connect()，但故意不覆写 send_packet()
    void connect() override {
        std::cout << "[SmartSpeaker::connect] ip=0x" << std::hex << ip_addr
                  << " fw=0x" << firmware_ver << std::dec << "\n";
    }

    // 派生类新增的虚函数，将追加在主虚表末尾
    virtual void voice_assist() {
        std::cout << "[SmartSpeaker::voice_assist] fw=0x"
                  << std::hex << firmware_ver << std::dec << "\n";
    }
};

// 场景 A：通过主基类指针调用虚函数
__attribute__((noinline))
void call_via_audio(AudioDevice* audio) {
    audio->play_sound();
}

// 场景 B：通过次级基类指针调用“未被派生类覆写”的虚函数
__attribute__((noinline))
void call_via_network_unoverridden(NetworkDevice* net) {
    net->send_packet();
}

// 专门隔离向上转型（Upcast），便于直接观察编译器生成的指针偏移调整汇编
__attribute__((noinline))
NetworkDevice* upcast_to_network(SmartSpeaker* spk) {
    return static_cast<NetworkDevice*>(spk);
}

// 场景 C：通过派生类指针调用“未被派生类覆写”的次级基类虚函数
__attribute__((noinline))
void call_network_from_derived(SmartSpeaker* spk) {
    spk->send_packet();
}

int main() {
    SmartSpeaker* spk = new SmartSpeaker();         // 在堆上分配 40 字节对象
    AudioDevice* audio = spk;                       // 主基类转型：偏移为 0
    NetworkDevice* net = upcast_to_network(spk);    // 次级基类转型：偏移为 +0x10

    std::cout << "sizeof(AudioDevice)   = " << sizeof(AudioDevice) << "\n";
    std::cout << "sizeof(NetworkDevice) = " << sizeof(NetworkDevice) << "\n";
    std::cout << "sizeof(SmartSpeaker)  = " << sizeof(SmartSpeaker) << "\n";
    std::cout << "SmartSpeaker*  = " << static_cast<void*>(spk) << "\n";
    std::cout << "AudioDevice*   = " << static_cast<void*>(audio) << "\n";
    std::cout << "NetworkDevice* = " << static_cast<void*>(net) << "\n";
    std::cout << "Delta (net - spk) = 0x" << std::hex
              << (reinterpret_cast<uintptr_t>(net) - reinterpret_cast<uintptr_t>(spk))
              << std::dec << "\n\n";

    call_via_audio(audio);
    call_via_network_unoverridden(net);
    call_network_from_derived(spk);

    delete spk;
    return 0;
}
```

### 2. 编译选项说明与运行输出

这里使用 `-O1`（精简栈帧搬运）、`-fno-inline -fno-devirtualize`（防止内联与去虚化，完整保留虚表派发）和 `-fno-pie -no-pie`（固定 `0x40xxxx` 地址便于静态 `objdump` 与动态 `gdb` 对照）。实测输出如下：

```text
$ g++ -O1 -fno-inline -fno-devirtualize -fno-pie -no-pie -g mi_vcall_part1.cpp -o mi_vcall_part1
$ ./mi_vcall_part1
sizeof(AudioDevice)   = 16
sizeof(NetworkDevice) = 16
sizeof(SmartSpeaker)  = 40
SmartSpeaker*  = 0x15d282b0
AudioDevice*   = 0x15d282b0
NetworkDevice* = 0x15d282c0
Delta (net - spk) = 0x10

[SmartSpeaker::play_sound] vol=0x1111111111111111 fw=0x3333333333333333
[NetworkDevice::send_packet] sent via base
[NetworkDevice::send_packet] sent via base
```

紧盯地址差这一行：`SmartSpeaker*` 与 `AudioDevice*` 都是 `0x15d282b0`，而 `NetworkDevice*` 变成了 `0x15d282c0`，**恰好向高地址平移了 `0x10`（16）字节**。

---

## 三、深入内存：构造函数如何植入两根 `vptr` 与完整虚表布局

在理解虚调用汇编之前，先通过 `objdump` 和 `gdb` 亲眼确认对象构造完毕后的原始字节与 `.rodata` 中的虚表结构。

### 1. 构造函数 `SmartSpeaker::SmartSpeaker()` 反汇编

```asm
0000000000401744 <SmartSpeaker::SmartSpeaker()>:
  401744: endbr64                                   ; Intel CET 间接跳转落点指令
  401748: push   rbx                                ; 保存被调用者保存寄存器 rbx
  401749: mov    rbx, rdi                           ; rbx = this (SmartSpeaker 完整对象首地址)
  40174c: call   401710 <AudioDevice::AudioDevice()> ; 1) 构造主基类子对象，this 保持不变 (rbx+0x00)
  401751: lea    rdi, [rbx+0x10]                    ; 2) 计算次级基类子对象地址 (rbx+0x10)
  401755: call   40172a <NetworkDevice::NetworkDevice()> ; 构造次级基类子对象
  40175a: mov    QWORD PTR [rbx], 0x4022a8          ; 3) 覆写主 vptr -> SmartSpeaker 主虚表段
  401761: mov    QWORD PTR [rbx+0x10], 0x4022e8     ; 4) 覆写次级 vptr -> SmartSpeaker 次级虚表段
  401769: movabs rax, 0x3333333333333333            ; 5) 初始化派生类自有字段 firmware_ver
  401773: mov    QWORD PTR [rbx+0x20], rax          ; 写入 [rbx+0x20]
  401777: pop    rbx
  401778: ret
```

> [!TIP]
> **逆向视角衔接（识别多继承构造函数的黄金指纹）**：在 IDA Pro 或 Ghidra 中分析无符号二进制时，如果你在一个函数里连续看到**向同一个对象指针的两个不同偏移（如 `[rbx]` 和 `[rbx+0x10]`）分别写入两个 `.rodata`/`.rdata` 常量表地址**，并且之前还对 `[rbx]` 和 `[rbx+0x10]` 分别调用过初始化子函数，那你几乎可以瞬间断定：这是一个**多继承派生类的构造函数**，且第二个多态基类子对象的精确偏移就是 `0x10`。

### 2. GDB 实时转储 40 字节堆对象与 112 字节合并虚表

我们在 `call_via_audio` 处下断点并检查内存（由于开启了 `-no-pie`，GDB 禁用 ASLR 后堆地址位于 `0x4172b0`）：

```text
(gdb) set print asm-demangle on
(gdb) b call_via_audio
(gdb) run
(gdb) x/5gx $rdi
0x4172b0:	0x00000000004022a8	0x1111111111111111
0x4172c0:	0x00000000004022e8	0x2222222222222222
0x4172d0:	0x3333333333333333

(gdb) x/14ga (*(void**)$rdi) - 16
0x402298 <vtable for SmartSpeaker>:     0x0                 0x402200 <typeinfo for SmartSpeaker>
0x4022a8 <vtable for SmartSpeaker+16>:  0x401588 <SmartSpeaker::play_sound()>  0x401410 <AudioDevice::mute()>
0x4022b8 <vtable for SmartSpeaker+32>:  0x4013e4 <SmartSpeaker::~SmartSpeaker()>  0x4015ee <SmartSpeaker::~SmartSpeaker()>
0x4022c8 <vtable for SmartSpeaker+48>:  0x4014cc <SmartSpeaker::connect()>     0x40153c <SmartSpeaker::voice_assist()>
0x4022d8 <vtable for SmartSpeaker+64>:  0xfffffffffffffff0  0x402200 <typeinfo for SmartSpeaker>
0x4022e8 <vtable for SmartSpeaker+80>:  0x401531 <non-virtual thunk to SmartSpeaker::connect()>  0x4013f4 <NetworkDevice::send_packet()>
0x4022f8 <vtable for SmartSpeaker+96>:  0x4013e9 <non-virtual thunk to SmartSpeaker::~SmartSpeaker()>  0x401605 <non-virtual thunk to SmartSpeaker::~SmartSpeaker()>
```

把这两段十六进制转储翻译成一张精确对齐的 ASCII 内存与虚表映射图，一切豁然开朗：

```text
SmartSpeaker 堆对象 (40 字节, 起始地址 0x4172b0)           .rodata 中的合并虚表 (_ZTV12SmartSpeaker)
+--------+--------------------+----------------------+     +----------+--------------------------------------------------+
| Offset | 内容 (64-bit)      | 所属子对象与字段     |     | 地址     | 虚表槽位内容与含义                               |
+--------+--------------------+----------------------+     +----------+--------------------------------------------------+
| +0x00  | 0x00000000004022a8 | AudioDevice::vptr  --+---->| 0x402298 | offset-to-top = 0x0                              |
| +0x08  | 0x1111111111111111 | AudioDevice::volume  |     | 0x4022a0 | RTTI -> typeinfo for SmartSpeaker (0x402200)     |
+--------+--------------------+----------------------+     | 0x4022a8 | [主槽0 +0x00] SmartSpeaker::play_sound()   <--v1 |
| +0x10  | 0x00000000004022e8 | NetworkDevice::vptr -+--+  | 0x4022b0 | [主槽1 +0x08] AudioDevice::mute()                |
| +0x18  | 0x2222222222222222 | NetworkDevice::ip    |  |  | 0x4022b8 | [主槽2 +0x10] SmartSpeaker::~SmartSpeaker() [D1] |
+--------+--------------------+----------------------+  |  | 0x4022c0 | [主槽3 +0x18] SmartSpeaker::~SmartSpeaker() [D0] |
| +0x20  | 0x3333333333333333 | SmartSpeaker::fw_ver |  |  | 0x4022c8 | [主槽4 +0x20] SmartSpeaker::connect() (直达入口) |
+--------+--------------------+----------------------+  |  | 0x4022d0 | [主槽5 +0x28] SmartSpeaker::voice_assist()       |
                                                        |  +----------+--------------------------------------------------+
  注：AudioDevice*   指向 0x4172b0 (+0x00)              |  | 0x4022d8 | offset-to-top = -0x10 (0xfffffffffffffff0)       |
      SmartSpeaker*  指向 0x4172b0 (+0x00)              |  | 0x4022e0 | RTTI -> typeinfo for SmartSpeaker (0x402200)     |
      NetworkDevice* 指向 0x4172c0 (+0x10)              +->| 0x4022e8 | [次槽0 +0x00] non-virtual thunk -> connect()<-v2 |
                                                           | 0x4022f0 | [次槽1 +0x08] NetworkDevice::send_packet()       |
                                                           | 0x4022f8 | [次槽2 +0x10] non-virtual thunk -> ~Smart.. [D1] |
                                                           | 0x402300 | [次槽3 +0x18] non-virtual thunk -> ~Smart.. [D0] |
                                                           +----------+--------------------------------------------------+
```

细看右侧虚表，有两个逆向中极有用的特征：
1. **次级虚表的 `offset-to-top` 为 `0xfffffffffffffff0`（`-0x10`）**：在 Itanium C++ ABI 中，主、次虚表共用同一个 `typeinfo` 指针，而 `-0x10` 标明了次级 `vptr` 回到对象首地址的偏移。在无符号 Linux 二进制里，看到 `.rodata` 某表上方 `-0x10` 处出现负整数且 RTTI 与前表一致，就能直接锁定次级虚表。
2. **主虚表槽位 4（`0x4022c8`）额外挂了 `SmartSpeaker::connect()`**：因 `SmartSpeaker` 覆写了次级基类的 `connect()`，经 `SmartSpeaker*` 调用时可直接走主虚表 `+0x20` 省去偏移调整；而经 `NetworkDevice*` 调用时必须走次级虚表槽位 0（`0x4022e8`）指向的 `non-virtual thunk`。

---

## 四、逐行拆解：向上转型与三类多继承虚调用的真实汇编

现在，把目光转向 `mi_vcall_part1` 中四个关键函数的 `objdump -d -C -M intel` 实测反汇编。

### 1. 次级基类向上转型：`upcast_to_network(SmartSpeaker*)`

```asm
00000000004011fb <upcast_to_network(SmartSpeaker*)>:
  4011fb: endbr64
  4011ff: lea    rax, [rdi+0x10]      ; 预先算好偏移后的次级基类指针：rax = spk + 0x10
  401203: test   rdi, rdi             ; 检查原指针 spk 是否为 nullptr (0)
  401206: cmove  rax, rdi             ; 若 spk == 0 (ZF=1)，则把 rax 覆写回 0，绝不返回 0x10！
  40120a: ret                         ; 返回安全的 NetworkDevice*
```

为什么不能只写一条 `lea rax, [rdi+0x10]`？因为 C++ 语言规范硬性规定：**空指针经由任意类层次的 `static_cast` 后都必须仍是空指针**。如果跳过判空检查，`static_cast<NetworkDevice*>(nullptr)` 就会产出非法非空指针 `0x10`，后续的 `if (net != nullptr)` 判断将全部失效并直接引发空指针附近解引用崩溃（Null-Pointer Dereference）。

> [!TIP]
> **逆向视角衔接（用 `cmove` 一眼抓出多继承转型）**：在现代编译器生成的优化汇编里，`lea reg, [base+offset]` 紧跟 `test base, base` + `cmove reg, base`（或在未优化代码里是 `test base, base; je null_branch; add base, offset`）几乎是多继承次级基类向上转型的专属签名。遇到它时，立刻顺手记下偏移量 `offset`（本例为 `0x10`），这就是你重建类继承树的第一块拼图。

### 2. 路径一：经由主基类指针虚调用（`call_via_audio`）

```asm
00000000004011d6 <call_via_audio(AudioDevice*)>:
  4011d6: endbr64
  4011da: sub    rsp, 0x8             ; 保持栈 16 字节对齐（System V ABI 要求）
  4011de: mov    rax, QWORD PTR [rdi] ; 从 rdi+0x00 读取主 vptr (0x4022a8)
  4011e1: call   QWORD PTR [rax]      ; 调用主虚表槽位 +0x00 -> SmartSpeaker::play_sound()
  4011e3: add    rsp, 0x8
  4011e7: ret
```

这条路径与单继承**完全一致**：`audio` 的值就是 `SmartSpeaker` 首地址，`rdi` 无需任何加减偏移，直接经主 `vptr` 槽位 `+0x00` 进入 `SmartSpeaker::play_sound()`。

### 3. 路径二：经由次级基类指针调用“未覆写”虚函数（`call_via_network_unoverridden`）

```asm
00000000004011e8 <call_via_network_unoverridden(NetworkDevice*)>:
  4011e8: endbr64
  4011ec: sub    rsp, 0x8
  4011f0: mov    rax, QWORD PTR [rdi] ; 注意：此时 rdi 已经是 spk+0x10，[rdi] 读到的是次级 vptr (0x4022e8)！
  4011f3: call   QWORD PTR [rax+0x8]  ; 调用次级虚表槽位 +0x08 -> NetworkDevice::send_packet()
  4011f6: add    rsp, 0x8
  4011fa: ret
```

请留意这里的微妙之处：在函数 `call_via_network_unoverridden` 内部，汇编指令看起来和普通单继承虚调用一模一样——它根本不知道也不关心传进来的 `rdi` 是一个独立的 `NetworkDevice`，还是嵌在 `SmartSpeaker` 内部 `+0x10` 处的子对象！
因为 `SmartSpeaker` 没有覆写 `send_packet()`，次级虚表槽位 `+0x08` 直接存放着 `NetworkDevice::send_packet()`（本例为精简输出仅打印了固定字符串，若该函数或其他未覆写的 `NetworkDevice` 成员函数内部访问 `this->ip_addr`，编译器使用的偏移便是 `[rdi+0x08]`）。而此时 `rdi` 正好等于 `spk+0x10`，于是 `(spk+0x10) + 0x08 = spk+0x18`，**丝毫不差地命中了 `NetworkDevice::ip_addr`**！

### 4. 路径三：经由派生类指针调用“未覆写”的次级基类虚函数（`call_network_from_derived`）

接下来看最容易让初学者看晕的场景——手里拿的是完整对象指针 `SmartSpeaker* spk`，要调用继承自次级基类、且未被覆写的 `spk->send_packet()`：

```asm
000000000040120b <call_network_from_derived(SmartSpeaker*)>:
  40120b: endbr64
  40120f: sub    rsp, 0x8
  401213: lea    rdx, [rdi+0x10]        ; 1) 提前算出 NetworkDevice 子对象指针 (spk+0x10)
  401217: mov    rax, QWORD PTR [rdi+0x10] ; 2) 直接从对象偏移 +0x10 读取次级 vptr (0x4022e8)！
  40121b: mov    rdi, rdx               ; 3) 覆盖 this 寄存器 rdi = spk+0x10，准备传给被调函数
  40121e: call   QWORD PTR [rax+0x8]    ; 4) 调用次级虚表槽位 +0x08 -> NetworkDevice::send_packet()
  401221: add    rsp, 0x8
  401225: ret
```

对比一下前面两段汇编，你会立刻发现这段代码的逆向特征太显眼了：
- 普通单继承虚调用读取的是 `[rdi]`（偏移 0）；
- 这里却在**发起调用之前同时对 `[rdi+0x10]` 取 `vptr` 并把 `rdi` 自身替换成 `rdi+0x10`**！

如果反编译器（Hex-Rays 或 Ghidra Decompiler）此时还没有建立 `SmartSpeaker` 的多继承结构体，这段代码就会被直译成类似下面的怪异伪代码：

```c
// 反编译器在未恢复结构体时的典型伪代码形态
(*(void (__fastcall **)(__int64))(*(_QWORD *)(a1 + 16) + 8LL))(a1 + 16);
```

现在你再看到这种 `(*(*(_QWORD *)(a1 + 16) + 8))(a1 + 16)` 表达式，就不会再一头雾水了——它就是在明明白白告诉你：**`a1` 是一个多继承对象，偏移 `+16`（`0x10`）处内嵌了一个带虚表的次级基类子对象，这里正在通过该子对象发起第 2 个虚函数（槽位 `+8`）的动态调用！**

---

## 五、跨平台对照：Linux GCC（Itanium ABI）vs Windows MSVC ABI

OST2 RE3011 的核心教学示例常在 IDA Pro 中分析 Windows MSVC（或跨平台 x86-64）编译出的二进制。尽管底层的面向对象模型完全一致，但两大主流 ABI 在多继承虚表与指令细节上存在几项关键差异，逆向时必须做到无缝切换：

| 对比维度 | Linux GCC / Clang（Itanium C++ ABI） | Windows MSVC（x64 / x86） |
| :--- | :--- | :--- |
| **`this` 指针传参寄存器** | `rdi`（System V AMD64 ABI） | x64 使用 `rcx`；x86 `thiscall` 使用 `ecx` |
| **多继承虚表存放方式** | 合并为**一张连续的 `_ZTV` 数组**，内含主虚表段与若干次级虚表段 | 拆分为**多张独立命名的 `vftable`**，如 `SmartSpeaker::'vftable'{for 'AudioDevice'}` 与 `{for 'NetworkDevice'}` |
| **次级基类偏移元数据位置** | 存放在每段虚表之前的 **`offset-to-top`**（负整数，如 `-0x10`） | 存放在 `vftable[-1]` 指向的 **`RTTI Complete Object Locator`** 的 `offset` 字段中（正整数 `0x10`） |
| **虚析构函数槽位数量** | 占 **2 个槽位**：`D1`（完整析构）与 `D0`（析构并释放堆内存） | 占 **1 个槽位**：`scalar deleting destructor(uint flags)`，通过标志位决定是否调用 `operator delete` |
| **次级虚调用示例（x64）** | `mov rax, [rdi+0x10]; add rdi, 0x10; call [rax+0x8]` | `mov rax, [rcx+0x10]; add rcx, 0x10; call [rax+0x8]` |

> [!WARNING]
> **常见坑点与避坑指南：勿把次级 `vptr` 误判成指针成员！**
> 看到 `(*(*(_QWORD *)(a1 + 16) + 8))(a1 + 16)` 时，初学者常误以为 `a1 + 16` 是指向外部堆对象的指针成员（`a1->net_ptr->send_packet()`）。两者的汇编界限非常清晰：
> - **指针成员（组合）**：需要先解引用一次取出指针（`mov rdi, [rdi+0x10]`），再读其虚表（`mov rax, [rdi]`），属于两层 `mov` 解引用；
> - **多继承次级子对象**：传给 `this` 的是用 **`lea rdi, [rdi+0x10]`** 算出的偏移地址（无额外解引用），且派生类构造函数会直接往 `[rbx+0x10]` 写入次级虚表地址。

---

> [!TIP]
> **安全与防御视角衔接**：在二进制安全审计中，准确区分主/次 `vptr` 与基类偏移至关重要。若程序在缺乏校验时将基类指针错误强转为不兼容的多继承派生类，会诱发**类型混淆（Type Confusion）**并导致虚调用错位。现代编译与硬件防御通过 **CFI（控制流完整性）**、MSVC **CFG** 与 Intel CET（前述汇编中的 `endbr64`）严格限制间接调用的合法目标集合。

---

## 六、承上启下：经 `NetworkDevice*` 调用被覆写的 `connect()` 会怎样？

本课我们通过 `NetworkDevice*` 调用的是**未覆写**的 `send_packet()`。现在思考一个关键问题：如果将 `net = upcast_to_network(spk)`（`0x4172c0`，即 `spk + 0x10`）传入通用函数并执行 **`net->connect()`**（已被 `SmartSpeaker` 覆写，且内部需读取 `[this+0x18]` 的 `ip_addr` 与 `[this+0x20]` 的 `firmware_ver`）：

1. 调用方只知道静态类型是 `NetworkDevice*`，无从判断它究竟指向纯 `NetworkDevice` 还是 `SmartSpeaker`，因此不能自己减 `0x10`；
2. 但 `SmartSpeaker::connect()` 本体假定入口 `this` 为完整对象首地址 `0x4172b0`，不修正 `rdi` 就会全盘读错成员甚至越界崩溃。

秘密就藏在第三节 GDB 转储的次级虚表槽位 `0x4022e8` 中——`0x401531 <non-virtual thunk to SmartSpeaker::connect()>`。下一课 [08 RE3011 04 02 Multiple Inheritance Virtual Call 2](./08-re3011-04-02-multiple-inheritance-virtual-call-2.md) 将全程单步拆解这一调整跳板，并实战演练 IDA Pro / Ghidra 的多继承结构体与双虚表重构。

---

## 课后动手小练习

### 练习 1：根据构造函数与转型汇编反推对象布局

你在分析一个 Linux x86-64（System V ABI）无符号 C++ 二进制时，发现某函数 `sub_401800` 和转型辅助函数 `sub_401220` 的反汇编如下：

```asm
sub_401800:
    push   rbx
    mov    rbx, rdi
    call   sub_401500            ; BaseA::BaseA()
    lea    rdi, [rbx+0x18]
    call   sub_401540            ; BaseB::BaseB()
    mov    QWORD PTR [rbx], 0x403110
    mov    QWORD PTR [rbx+0x18], 0x403148
    mov    DWORD PTR [rbx+0x28], 100
    pop    rbx
    ret

sub_401220:
    lea    rax, [rdi+0x18]
    test   rdi, rdi
    cmove  rax, rdi
    ret
```

请回答：
1. `BaseA` 子对象在派生类中所占的字节大小是多少？
2. `sub_401220` 对应什么 C++ 操作？为什么要包含 `test` 与 `cmove`？
3. 在 `.rodata` 的 `0x403148` 往前推 16 字节（即 `0x403138`）处，你预期会读到什么 64 位整数值？

<details><summary>点击查看参考答案与解析</summary>

1. **`BaseA` 子对象大小为 `0x18`（24 字节）**：因为紧随其后的次级基类 `BaseB` 起始偏移位于 `rbx + 0x18`（假设无额外跨基类对齐填充，或包含尾填充后的总占位为 24 字节）。这通常意味着 `BaseA` 包含 8 字节主 `vptr` 以及 16 字节成员数据。
2. **`sub_401220` 对应向次级基类的向上转型 `static_cast<BaseB*>(derived)`**：`test rdi, rdi` 配合 `cmove rax, rdi` 用于实现 C++ 标准规定的空指针保护——当输入指针为 `nullptr`（`0`）时，确保返回值仍为 `0` 而非错误地址 `0x18`。
3. **预期读到 `0xffffffffffffffe8`（即有符号 64 位整数 `-24` / `-0x18`）**：在 Itanium C++ ABI 中，`vptr` 指向的虚表首槽位往前 `-0x08` 是 RTTI 指针，往前 `-0x10`（即 `0x403148 - 0x10 = 0x403138`）正是 **`offset-to-top`** 字段；因为 `BaseB` 子对象位于完整对象 `+0x18` 处，所以回到对象顶部的偏移量就是 `-0x18`。

</details>

### 练习 2：辨析伪代码中的“组合指针”与“多继承次级子对象”

反编译器在两个不同的函数中输出了如下两条极其相似的 64 位伪代码（假设 `a1` 为对象首地址）：
- **片段 A**：`(*(void (__fastcall **)(__int64))(*(_QWORD *)(a1 + 24) + 16LL))(a1 + 24);`
- **片段 B**：`(*(void (__fastcall **)(__int64))(**(_QWORD **)(a1 + 24) + 16LL))(*(_QWORD *)(a1 + 24));`

请指出哪一个对应“通过多继承（或内嵌子对象）的次级 `vptr` 发起虚调用”，哪一个对应“通过类中的指针成员变量（如 `obj->member_ptr->vfunc()`）发起虚调用”，并写出两者核心汇编的差异。

<details><summary>点击查看参考答案与解析</summary>

- **片段 A 对应多继承次级子对象（或值内嵌多态成员）**：
  - 传入的 `this` 参数直接是地址运算 `a1 + 24`（汇编使用 `lea rdi, [rdi+0x18]`），读取 `vptr` 只解引用了一层 `*(_QWORD *)(a1 + 24)`（汇编 `mov rax, [rdi+0x18]`），然后调用槽位 `+16`（第 3 个虚函数）。
- **片段 B 对应指针成员变量（组合关系，`obj->member_ptr->vfunc()`）**：
  - 注意 `**(_QWORD **)(a1 + 24)` 有**两层解引用**：第一层先从偏移 `+24` 取出成员指针的值（汇编 `mov rdi, [rdi+0x18]`），第二层再把该指针当作另一个独立对象的首地址去读它的 `vptr`（汇编 `mov rax, [rdi]`），最后调用 `[rax+0x10]`。
- **逆向排查口诀**：先 `lea` 再读 `[base+off]` 多为多继承/内嵌对象；先 `mov rdi, [base+off]` 再读 `[rdi]` 则是指针成员。

</details>

### 练习 3：本地动手拓展验证（三个基类与多重偏移）

在本文 `mi_vcall_part1.cpp` 的基础上，新增第三个多态基类 `class BatteryDevice { public: uint64_t level = 0x4444444444444444ULL; virtual void charge() {} virtual ~BatteryDevice() = default; };`，让 `SmartSpeaker` 改为 `public AudioDevice, public NetworkDevice, public BatteryDevice`。编译后使用 `gdb` 查看对象大小、三个基类指针的地址差，以及 `_ZTV12SmartSpeaker` 中第三个虚表段的 `offset-to-top` 值。

<details><summary>点击查看参考答案与解析</summary>

验证步骤与预期结论如下：
1. **对象总大小变为 `56` 字节（`0x38`）**：
   - `+0x00 .. +0x0F`：`AudioDevice` 子对象（16 字节，主 `vptr`）；
   - `+0x10 .. +0x1F`：`NetworkDevice` 子对象（16 字节，次级 `vptr` #1）；
   - `+0x20 .. +0x2F`：`BatteryDevice` 子对象（16 字节，次级 `vptr` #2）；
   - `+0x30 .. +0x37`：`SmartSpeaker::firmware_ver`（8 字节）。
2. **指针转型偏移**：
   - `static_cast<NetworkDevice*>(spk)` 偏移为 `+0x10`；
   - `static_cast<BatteryDevice*>(spk)` 偏移为 `+0x20`（汇编中会出现 `lea rax, [rdi+0x20]; test rdi, rdi; cmove rax, rdi`）。
3. **合并虚表中的 `offset-to-top`**：
   - 主虚表段：`0x0`；
   - `NetworkDevice` 次级虚表段：`0xfffffffffffffff0`（`-0x10`）；
   - `BatteryDevice` 次级虚表段：`0xffffffffffffffe0`（`-0x20`），且三段虚表的 RTTI 指针均指向同一个 `typeinfo for SmartSpeaker`。

</details>

<!-- NEXT_STEP_NAV_START -->
---

> ⬅️ 上一课：[多重继承的对象内存布局与构造函数逆向](./06-re3011-04-01-multiple-inheritance.md) ｜ 📖 [本课目录](./README.md) ｜ ➡️ 下一课：[多继承虚函数调用（下）：this 指针调整 Thunk、虚析构与 IDA/Ghidr…](./08-re3011-04-02-multiple-inheritance-virtual-call-2.md)
