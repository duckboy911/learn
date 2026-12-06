# C++ 基本单继承的内存布局与构造析构逆向（RE3011 03 01 Basic Inheritance）

> 📍 **当前位置**：[首页](../../../README.md) › [🧭 通关向导](../../../LEARNING-PATH.md) › [阶段 5](../../README.md) › [方向目录](../README.md) › [5.3.1 现代 C++ 二进制逆向（OST2 RE3011）](./README.md) › 第 4 / 9 课

> | 项目 | 内容 |
> | :--- | :--- |
> | **所属阶段** | [阶段 5：细分方向进阶（6 大方向全深度展开）](../../README.md) |
> | **所属课程** | [5.3.1 OST2 — RE3011: 现代 C++ 二进制逆向](./README.md)（第 4 / 9 课） |
> | **原视频 / 课程直达** | [YouTube 原视频：RE3011 03 01 Basic Inheritance](https://www.youtube.com/watch?v=85vGoUkYIeY&list=PLUFkSN0XLZ-nHQqoXhGE2IJ0ldDSxOpz3&index=4)（[OST2 免费课程主页](https://ost2.fyi/RE3011)） |
> | **时长 / 章节范围** | 12:10（模块 03 第 1 节：C++ 单继承的对象内存拼接、构造/析构链、`vptr` 覆写指纹与 IDA 层次建模） |
> | **前置知识** | C++ 类继承语法、上一课《Defining Objects in IDA》中的结构体定义与 `T`/`Y` 快捷键、x86-64 函数调用与栈帧基础 |
> | **资料溯源与严谨度** | 基于本集原视频元数据（OpenSecurityTraining2 / Gal Zaban 讲授）与对应核心逆向技术原理编写，原样本逐帧细节与偏移请对照原视频；文中实验源码、类大小、反汇编指令与 `vtable`/RTTI 内存转储均来自本地 `g++ 13.3.0`（Ubuntu x86-64）真实编译与 GDB 验证的等价教学实验 |

## 本节学习目标

1. **彻底理解 C++ 单继承在内存中的底层本质**：掌握“基类子对象置顶（offset `0x00`）+ 派生类新增成员顺序追加”的连续布局模型，理解单继承向上转型（Upcasting）零开销的原理，以及 Itanium C++ ABI 下独有的尾部填充复用（Tail Padding Reuse）边界现象。
2. **掌握从汇编中识别单继承关系的四大黄金指纹**：能够通过构造函数链（相同 `this` 指针先行传给基类构造）、析构函数逆序链、`vptr` 两段式覆写以及 `vtable` 槽位共享/RTTI 指针，在无符号二进制中准确恢复父子继承关系。
3. **看懂含虚函数单继承下的 `vtable` 与 `D1`/`D0` 析构结构**：能够静态读懂 Itanium C++ ABI（GCC/Clang）的虚函数表内存布局（`offset-to-top`、`typeinfo*`、虚函数槽位），并与 Windows MSVC 布局建立清晰对照，为下一课《VirtualFunctionCalls》打牢地基。
4. **学会在 IDA Pro 中为继承体系构建可维护的结构体层次**：掌握嵌入基类结构体（Embedded Base Struct）技巧，同时能识别 `-O2` 优化引发的基类构造内联与 `vptr` 死存储消除（DSE），避免仅靠单一模式漏判继承关系。

## 核心英文术语对照表

| 英文术语 | 中文含义 | 本课核心理解 |
| :--- | :--- | :--- |
| **Single Inheritance** | 单继承 | 派生类仅继承自一个直接基类的关系；在内存上表现为基类子对象位于派生类起始偏移 `0x00` |
| **Base Subobject** | 基类子对象 | 完整嵌入在派生类对象内部的基类实例部分，承载所有继承自基类的成员变量（以及基类的 `vptr`） |
| **Upcasting** | 向上转型 | 将 `Derived *` 转换为 `Base *` 的操作；单继承下两者地址完全相同，编译后无需任何加减偏移指令 |
| **Constructor Chaining** | 构造函数链 | 派生类构造开始时先将 `this` 传入基类构造函数完成基类初始化，返回后再初始化派生类自身成员的调用序列 |
| **Destructor Chaining** | 析构函数链 | 与构造严格逆序：派生类析构函数先销毁自身资源，随后调用基类析构函数完成基类清理 |
| **`vptr` (Virtual Table Pointer)** | 虚函数表指针 | 含虚函数的类在对象头部（单继承通常为 offset `0x00`）隐式插入的 8 字节（64 位）指针，指向当前动态类型对应的虚表 |
| **`vtable` (Virtual Function Table)** | 虚函数表 | 位于只读/重定位只读节（`.data.rel.ro` 或 `.rdata`）的函数指针数组，支撑运行时多态派发 |
| **`vptr` Overwrite** | `vptr` 覆写 | 构造派生类时，基类构造先写入 `Base::vtable`，返回后派生类构造立即用 `Derived::vtable` 覆盖同一地址的标志性现象 |
| **RTTI (`__si_class_type_info`)** | 运行时类型信息（单继承节点） | Itanium C++ ABI 用于描述单继承关系的元数据结构体，其内部保存了直接指向基类 `typeinfo` 的指针 |
| **`D1` / `D0` Destructors** | 完整析构 / 删除析构函数 | GCC/Clang 为虚析构类生成的双版本析构：`D1` 仅执行析构体，`D0` 在调用 `D1` 后紧接调用 `operator delete` 释放堆内存 |
| **Tail Padding Reuse** | 尾部填充复用 | Itanium C++ ABI 的空间优化：当基类为非 POD 类且末尾有对齐空洞时，派生类首个小字段可直接塞入基类尾部填充区 |
| **DSE (Dead Store Elimination)** | 死存储消除 | 编译器高优化级别（`-O2`/`-O3`）下，若基类构造被内联且其写入的 `Base::vptr` 未被读取就被覆盖，编译器会直接删除前一次写入 |

---

## 一、单继承的底层本质：内存连续拼接与零开销向上转型

从汇编与内存视角看，**CPU 根本不知道什么是“面向对象继承”**。编译器实现 C++ 单继承（`class Derived : public Base`）的方法既朴素又高效：**把基类（`Base`）的所有成员原封不动地放在偏移 `0x00` 处作为“基类子对象（Base Subobject）”，再把派生类（`Derived`）自己新增的成员变量紧跟其后顺序拼接起来**。

这种连续拼接设计直接带来了一个极为优雅的工程结果：**在单继承下，把 `Derived *` 向上转型（Upcasting）为 `Base *` 是完全“零开销”的**——因为 `Derived` 对象的起始地址与它内部 `Base` 子对象的起始地址完全重合（偏移差为 `0`），任何接收 `Base *` 的成员函数（例如 `RawSensor::get_id(RawSensor *this)`）都可以直接拿着 `Derived *` 原地址去读写 `[this+0x00]`、`[this+0x04]`，完全不需要感知它其实是一个更大的派生类对象！

观察下面两组真实内存布局对照（左侧为无虚函数单继承，右侧为引入虚函数后的单继承）：

```text
【情况 A：无虚函数单继承】                     【情况 B：含虚函数单继承（64 位）】
RawSensor (8 B)     RawTempSensor (16 B)      Device (16 B)          TempDevice (24 B)
+---------------+   +---------------+         +------------------+   +------------------+
|0x00 sensor_id |   |0x00 sensor_id | <-Base  |0x00 vptr (8 B)   |   |0x00 vptr (8 B)   | <-Base
|0x04 sample_rt |   |0x04 sample_rt |   子对象|  -> Device vtbl  |   |  -> TempDev vtbl |   子对象
+---------------+   +---------------+         +------------------+   +------------------+
                    |0x08 celsius10 | <-派生类|0x08 dev_id (4 B) |   |0x08 dev_id (4 B) |
                    |0x0C alarm_lim |   新增  |0x0C flags  (4 B) |   |0x0C flags  (4 B) |
                    +---------------+         +------------------+   +------------------+
                                                                     |0x10 temp_c (4 B) | <-派生类
                                                                     |0x14 thresh (4 B) |   新增
                                                                     +------------------+
```

注意观察情况 B：一旦基类声明了任意 `virtual` 函数，偏移 `0x00` 就被隐式插入了一个 8 字节的 `vptr`，原本属于 `Device` 的第一个显式成员 `dev_id` 被整体顺延到了偏移 `0x08`。而 `TempDevice` 继承 `Device` 时，**不会再新增第二个 `vptr`**，而是与基类**共享偏移 `0x00` 这同一个 `vptr` 槽位**（只是在构造完成后，让这个 `vptr` 指向 `TempDevice` 自己的虚表）！

### 进阶细节：Linux (Itanium ABI) 独有的“尾部填充复用（Tail Padding Reuse）”

千万不要以为 `sizeof(Derived)` 永远大于等于 `sizeof(Base) + sizeof(新增成员)`！在 Linux/macOS 的 GCC/Clang（遵循 Itanium C++ ABI）中，存在一个逆向实战中极易踩坑的优化规则——**尾部填充复用（Tail Padding Reuse）**：

- 如果 `Base` 是一个 **非 POD（Non-POD）类**（例如定义了用户构造函数、访问控制修饰符不同，或含有虚函数），且其末尾为了满足 8 字节对齐留出了尾部填充字节（例如 `uint64_t a` + `uint8_t b` + 7 字节尾部填充，`sizeof(Base) == 16`）；
- 当 `Derived` 继承自 `Base` 并新增一个 `uint8_t c` 时，GCC/Clang 会把 `c` **直接塞进 `Base` 末尾尚未使用的偏移 `0x09` 处**！结果是：`sizeof(NonPodBase) == 16`，而 **`sizeof(TailReuseDerived)` 依然是 `16`**！
- 反观如果是纯粹兼容 C 语言的 **POD 结构体**（如 `struct PodBase { uint64_t a; uint8_t b; };`），因为 C 代码可能对基类子对象执行 `memcpy(&base, ..., sizeof(PodBase))`，复用尾部填充会踩坏子类字段 `c`，所以 GCC 会禁用复用，此时 `sizeof(PodDerived) == 24`（`c` 落在 `0x10`）。
- 相比之下，**Windows MSVC 通常不会对非空基类执行尾部填充复用**，派生类成员一律从 `sizeof(Base)` 之后开始排布。

---

## 二、从构造链与析构链识别继承关系：无虚函数 vs 有虚函数

理论之外，在真正面对一个剥离了符号的二进制文件时，你如何一眼认出“函数 A 和函数 B 存在继承关系”？答案就藏在**构造函数链（Constructor Chaining）**和**析构函数链（Destructor Chaining）**里。

### 1. 本地可复现完整 C++ 实验源码

将以下包含“无虚函数单继承 + 有虚函数单继承 + 尾部填充复用对照”的完整教学程序保存为 `/tmp/lesson04_inherit.cpp` 并编译运行：

```cpp
// 文件名：lesson04_inherit.cpp
// 编译命令：g++ -O1 -g -fno-inline -Wall -Wextra lesson04_inherit.cpp -o lesson04_inherit

#include <cstdint>
#include <cstdio>

// ==================== 实验 1：无虚函数的单继承 ====================
class RawSensor {
protected:
    uint32_t sensor_id;     // 偏移 0x00 (4 字节)
    uint32_t sample_rate;   // 偏移 0x04 (4 字节)
public:
    __attribute__((noinline))
    RawSensor(uint32_t id, uint32_t rate) : sensor_id(id), sample_rate(rate) {}

    __attribute__((noinline))
    ~RawSensor() {
        std::printf("[~RawSensor] id=%u\n", sensor_id);
    }

    __attribute__((noinline))
    uint32_t get_id() const { return sensor_id; }
};

class RawTempSensor : public RawSensor {
private:
    int32_t  celsius_x10;   // 偏移 0x08 (4 字节，紧接在基类 8 字节之后)
    uint32_t alarm_limit;   // 偏移 0x0C (4 字节)
public:
    __attribute__((noinline))
    RawTempSensor(uint32_t id, uint32_t rate, int32_t temp, uint32_t limit)
        : RawSensor(id, rate), celsius_x10(temp), alarm_limit(limit) {}

    __attribute__((noinline))
    ~RawTempSensor() {
        std::printf("[~RawTempSensor] temp=%d\n", celsius_x10);
    }

    __attribute__((noinline))
    bool is_overheated() const {
        return celsius_x10 > static_cast<int32_t>(alarm_limit);
    }
};

// ==================== 实验 2：含虚函数的单继承（vptr 覆写演示） ====================
class Device {
protected:
    uint32_t dev_id;        // 偏移 0x08（偏移 0x00..0x07 为隐式 8 字节 vptr）
    uint32_t status_flags;  // 偏移 0x0C
public:
    __attribute__((noinline))
    Device(uint32_t id) : dev_id(id), status_flags(1) {}

    __attribute__((noinline))
    virtual ~Device() {
        std::printf("[~Device] id=%u\n", dev_id);
    }

    __attribute__((noinline))
    virtual void report() const {
        std::printf("[Device] id=%u flags=0x%X\n", dev_id, status_flags);
    }

    __attribute__((noinline))
    virtual int health_check() const {
        return status_flags != 0 ? 1 : 0;
    }
};

class TempDevice : public Device {
private:
    int32_t  temp_c;        // 偏移 0x10
    uint32_t threshold_c;   // 偏移 0x14
public:
    __attribute__((noinline))
    TempDevice(uint32_t id, int32_t temp, uint32_t thresh)
        : Device(id), temp_c(temp), threshold_c(thresh) {}

    __attribute__((noinline))
    ~TempDevice() override {
        std::printf("[~TempDevice] temp=%d\n", temp_c);
    }

    __attribute__((noinline))
    void report() const override {
        std::printf("[TempDevice] id=%u temp=%dC thresh=%uC\n",
                    dev_id, temp_c, threshold_c);
    }
    // 注意：故意不重写 health_check()，稍后在 vtable 转储中观察基类槽位复用！
};

// ==================== 实验 3：Itanium ABI 尾部填充复用对照 ====================
class NonPodBase {
protected:
    uint64_t a;             // 偏移 0x00 (8 字节)
    uint8_t  b;             // 偏移 0x08 (1 字节) + 7 字节尾部填充 -> sizeof = 16
public:
    NonPodBase() : a(1), b(2) {}
};

class TailReuseDerived : public NonPodBase {
    uint8_t c;              // GCC (Itanium ABI) 下被塞进偏移 0x09！sizeof 仍为 16
public:
    TailReuseDerived() : NonPodBase(), c(3) {}
};

struct PodBase {
    uint64_t a;
    uint8_t  b;
};

struct PodDerived : public PodBase {
    uint8_t c;              // POD 基类禁止复用尾填充 -> c 在偏移 0x10，sizeof = 24
};

int main() {
    std::printf("=== Sizes ===\n");
    std::printf("sizeof(RawSensor)=%zu, sizeof(RawTempSensor)=%zu\n",
                sizeof(RawSensor), sizeof(RawTempSensor));
    std::printf("sizeof(Device)=%zu, sizeof(TempDevice)=%zu\n",
                sizeof(Device), sizeof(TempDevice));
    std::printf("sizeof(NonPodBase)=%zu, sizeof(TailReuseDerived)=%zu\n",
                sizeof(NonPodBase), sizeof(TailReuseDerived));
    std::printf("sizeof(PodBase)=%zu, sizeof(PodDerived)=%zu\n",
                sizeof(PodBase), sizeof(PodDerived));

    RawTempSensor* rs = new RawTempSensor(101, 50, 420, 400);
    std::printf("RawTempSensor id=%u overheated=%d\n", rs->get_id(), rs->is_overheated());
    delete rs;

    Device* dev = new TempDevice(202, 78, 70);
    dev->report();
    std::printf("health=%d\n", dev->health_check());
    delete dev;

    TailReuseDerived tr;
    (void)tr;
    return 0;
}
```

编译运行实测输出如下（请特别留意 `TailReuseDerived` 与 `PodDerived` 的尺寸对比以及析构打印的严格逆序！）：

```text
=== Sizes ===
sizeof(RawSensor)=8, sizeof(RawTempSensor)=16
sizeof(Device)=16, sizeof(TempDevice)=24
sizeof(NonPodBase)=16, sizeof(TailReuseDerived)=16
sizeof(PodBase)=16, sizeof(PodDerived)=24
RawTempSensor id=101 overheated=1
[~RawTempSensor] temp=420
[~RawSensor] id=101
[TempDevice] id=202 temp=78C thresh=70C
health=1
[~TempDevice] temp=78
[~Device] id=202
```

### 2. 解剖无虚函数单继承的汇编指纹

先看 `RawTempSensor` 的构造与析构反汇编（实测 `objdump -d -M intel` 输出）：

```asm
; ==================== 派生类构造函数：先调基类构造，再写高偏移成员 ====================
000000000000144e <_ZN13RawTempSensorC1Ejjij>:
    144e: endbr64
    1452: push   r12
    1454: push   rbp
    1455: push   rbx
    1456: mov    rbx,rdi                       ; 保存 this 指针到 rbx
    1459: mov    r12d,ecx                      ; 保存派生类参数 temp
    145c: mov    ebp,r8d                       ; 保存派生类参数 limit
    145f: call   1416 <_ZN9RawSensorC1Ejj>     ; [铁证] rdi(this), esi(id), edx(rate) 原样传给基类构造！
    1464: mov    DWORD PTR [rbx+0x8],r12d      ; 基类占 0x00..0x07，派生类从 0x08 起写入 celsius_x10
    1468: mov    DWORD PTR [rbx+0xc],ebp       ; 偏移 0x0C 写入 alarm_limit
    146b: pop    rbx
    146c: pop    rbp
    146d: pop    r12
    146f: ret

; ==================== 派生类析构函数：先清理自身，最后调基类析构 ====================
0000000000001470 <_ZN13RawTempSensorD1Ev>:
    1470: endbr64
    1474: push   rbx
    1475: mov    rbx,rdi                       ; 保存 this 指针
    1478: mov    edx,DWORD PTR [rdi+0x8]       ; 读取派生类成员 celsius_x10 并打印清理日志
    147b: lea    rsi,[rip+0xbd9]               ; "[~RawTempSensor] temp=%d\n"
    1482: mov    edi,0x2
    1487: mov    eax,0x0
    148c: call   1080 <__printf_chk@plt>
    1491: mov    rdi,rbx                       ; 恢复同一个 this 指针
    1494: call   1420 <_ZN9RawSensorD1Ev>      ; [铁证] 严格逆序！在函数末尾调用基类析构
    1499: pop    rbx
    149a: ret
```

> [!TIP]
> **逆向视角衔接：“无虚函数单继承”与“对象组合（Composition）”在机器码上如何区分？**
> 假设类 `A` 把 `RawSensor first_member;` 作为自己的**第一个成员变量**（对象组合），而非 `class A : public RawSensor`（单继承）。此时 `first_member` 同样位于偏移 `0x00`，`A` 的构造函数同样会先把 `this` 原样传给 `RawSensor::RawSensor(this)`，析构函数同样最后调 `RawSensor::~RawSensor(this)`！
> 换言之，**在无符号且无虚函数的二进制中，单继承与“首成员组合”生成的内存布局与构造/析构代码几乎完全等价**。你在逆向中可通过调用方的使用习惯辅助区分：如果程序大量把 `Derived *` 直接当作 `Base *` 传给其他期望基类的接口函数，通常优先建模为继承关系；但即便按组合建模，所有字段偏移也是完全正确的！

### 3. 解剖有虚函数单继承的黄金指纹：`vptr` 两段式覆写与回退

当类层次引入虚函数后，继承关系的辨识度立刻飙升到接近 100%！请逐行对照 `Device` 与 `TempDevice` 的真实构造函数与析构函数汇编：

```asm
; ==================== 基类 Device 构造函数 ====================
00000000000014aa <_ZN6DeviceC1Ej>:
    14aa: endbr64
    14ae: lea    rax,[rip+0x2873]              ; 取出 Device 的虚表地址 0x3d28 (_ZTV6Device+0x10)
    14b5: mov    QWORD PTR [rdi],rax           ; [第 1 次写 vptr] 将 [this+0x00] 设为 Device::vtable
    14b8: mov    DWORD PTR [rdi+0x8],esi       ; 初始化基类成员 dev_id (0x08)
    14bb: mov    DWORD PTR [rdi+0xc],0x1       ; 初始化基类成员 status_flags (0x0C)
    14c2: ret

; ==================== 派生类 TempDevice 构造函数 ====================
00000000000014c4 <_ZN10TempDeviceC1Ejij>:
    14c4: endbr64
    14c8: push   r12
    14ca: push   rbp
    14cb: push   rbx
    14cc: mov    rbx,rdi                       ; 保存 this 指针
    14cf: mov    r12d,edx                      ; 保存 temp_c
    14d2: mov    ebp,ecx                       ; 保存 threshold_c
    14d4: call   14aa <_ZN6DeviceC1Ej>         ; 先调基类构造 -> 内部把 [this+0x00] 写成了 0x3d28！
    14d9: lea    rax,[rip+0x2878]              ; 取出 TempDevice 的虚表地址 0x3d58 (_ZTV10TempDevice+0x10)
    14e0: mov    QWORD PTR [rbx],rax           ; [第 2 次写 vptr / 关键覆写！] 覆盖 [this+0x00] 为 0x3d58
    14e3: mov    DWORD PTR [rbx+0x10],r12d     ; 初始化派生类成员 temp_c (0x10)
    14e7: mov    DWORD PTR [rbx+0x14],ebp      ; 初始化派生类成员 threshold_c (0x14)
    14ea: pop    rbx
    14eb: pop    rbp
    14ec: pop    r12
    14ee: ret

; ==================== 派生类完整析构 (D1) 与删除析构 (D0) ====================
0000000000001396 <_ZN10TempDeviceD1Ev>:        ; D1: Complete Object Destructor（不释放堆内存）
    1396: endbr64
    139a: push   rbx
    139b: mov    rbx,rdi
    139e: lea    rax,[rip+0x29b3]              ; 0x3d58 (_ZTV10TempDevice+0x10)
    13a5: mov    QWORD PTR [rdi],rax           ; 析构前先确保 [this+0x00] 处于 TempDevice 身份
    13a8: mov    edx,DWORD PTR [rdi+0x10]      ; 读取 temp_c 执行派生类清理
    ...
    13c1: mov    rdi,rbx
    13c4: call   1320 <_ZN6DeviceD1Ev>         ; 调用基类 D1 析构（内部将 [this+0x00] 降级写回 0x3d28！）
    13c9: pop    rbx
    13ca: ret

00000000000013cc <_ZN10TempDeviceD0Ev>:        ; D0: Deleting Destructor（供 delete Base* 虚调使用）
    13cc: endbr64
    13d0: push   rbx
    13d1: mov    rbx,rdi
    13d4: call   1396 <_ZN10TempDeviceD1Ev>    ; 先调用完整析构链 D1
    13d9: mov    esi,0x18                      ; [附赠线索！] 精确暴露 sizeof(TempDevice) == 0x18 (24B)
    13de: mov    rdi,rbx
    13e1: call   10a0 <_ZdlPvm@plt>            ; 释放堆内存
    13e6: pop    rbx
    13e7: ret
```

下面用流程图完整呈现一个 `TempDevice` 对象从诞生到销毁，其偏移 `0x00` 处的 `vptr` 如何像电梯一样“逐层升级、逐层回退”：

```mermaid
flowchart TD
    S1["1. operator new(0x18) 分配 24 字节未初始化内存"] --> S2["2. 进入 TempDevice 构造函数，原样传入 this 调用 Device::Device"]
    S2 --> S3["3. 基类构造：写入 vptr (this+0x00) = Device::vtable (0x3d28)，初始化 dev_id/flags"]
    S3 --> S4["4. 派生类接管：覆写 vptr (this+0x00) = TempDevice::vtable (0x3d58)，初始化 temp_c/threshold_c"]
    S4 --> S5["5. 正常运行期：经 vptr 多态派发 TempDevice::report 与 Device::health_check"]
    S5 --> S6["6. 执行 delete dev：经虚表 +0x08 进入 TempDevice::D0 -> 调用 D1 确认 vptr=0x3d58 并清理派生类"]
    S6 --> S7["7. 逆序调用 Device::D1：将 vptr (this+0x00) 回退覆写为 Device::vtable (0x3d28) 并清理基类"]
    S7 --> S8["8. 返回 TempDevice::D0：调用 operator delete(this, 0x18) 释放堆内存"]
```

---

## 三、静态读懂单继承的 `vtable` 与 RTTI 继承链

在上面的汇编中，你已经看到了两个位于数据段的关键地址：`0x3d28`（`_ZTV6Device+0x10`）和 `0x3d58`（`_ZTV10TempDevice+0x10`）。为什么 `vptr` 指向的是符号地址 **`+0x10`（加 16 字节）** 而不是符号开头呢？让我们用 GDB 直接把这两张真实虚表与 RTTI 内存翻出来看个透彻！

执行 `gdb -batch -ex "x/6gx &_ZTV6Device" -ex "x/6gx &_ZTV10TempDevice" -ex "x/3gx &_ZTI10TempDevice" ./lesson04_inherit`，得到真实内存转储：

```text
# 1. 基类 Device 的完整 vtable 区域（从 0x3d18 开始）
0x3d18 <_ZTV6Device>:        0x0000000000000000   0x0000000000003d78
0x3d28 <_ZTV6Device+16>:     0x0000000000001320   0x0000000000001350
0x3d38 <_ZTV6Device+32>:     0x000000000000136c   0x0000000000001310

# 2. 派生类 TempDevice 的完整 vtable 区域（从 0x3d48 开始）
0x3d48 <_ZTV10TempDevice>:   0x0000000000000000   0x0000000000003d88
0x3d58 <_ZTV10TempDevice+16>:0x0000000000001396   0x00000000000013cc
0x3d68 <_ZTV10TempDevice+32>:0x00000000000013e8   0x0000000000001310

# 3. 派生类 TempDevice 的 RTTI 结构体 (__si_class_type_info，位于 0x3d88)
0x3d88 <_ZTI10TempDevice>:   0x0000000000000000   0x00000000000021b8
0x3d98 <_ZTI10TempDevice+16>:0x0000000000003d78
```

把这三段冰冷的十六进制地址翻译成结构化对照表，一切瞬间豁然开朗：

| 相对 `vptr` 偏移 | `Device` 虚表（`vptr = 0x3d28`） | `TempDevice` 虚表（`vptr = 0x3d58`） | 逆向含义与对比结论 |
| :--- | :--- | :--- | :--- |
| **`-0x10`** | `0x0` | `0x0` | `offset-to-top`：单继承主虚表恒为 `0`（多继承副虚表时为负值，第 6 课详解） |
| **`-0x08`** | `0x3d78` (`&_ZTI6Device`) | `0x3d88` (`&_ZTI10TempDevice`) | 指向该类的 RTTI `typeinfo` 元数据指针 |
| **`+0x00`** | `0x1320` (`Device::~Device` D1) | `0x1396` (`TempDevice::~TempDevice` D1) | 完整析构函数（被派生类重写） |
| **`+0x08`** | `0x1350` (`Device::~Device` D0) | `0x13cc` (`TempDevice::~TempDevice` D0) | 删除析构函数（被 `delete dev` 通过 `call [rax+0x8]` 调度） |
| **`+0x10`** | `0x136c` (`Device::report`) | `0x13e8` (`TempDevice::report`) | **已重写（Overridden）**：派生类填入了自己的新实现地址 |
| **`+0x18`** | **`0x1310`** (`Device::health_check`) | **`0x1310`** (`Device::health_check`) | **未重写（Inherited）**：两张虚表共享完全相同的函数地址 `0x1310`！ |

再看 `_ZTI10TempDevice`（`0x3d88`）这三个 8 字节字段（Itanium ABI 的 `__si_class_type_info` 结构）：
- `+0x00`：运行时由动态链接器重定位为 `__cxxabiv1::__si_class_type_info` 的虚表指针（标识这是一个“单继承”类！）；
- `+0x08`：`0x21b8` → 指向 `.rodata` 中的类名字符串 `"10TempDevice"`；
- `+0x10`：`0x3d78` → **直接指向基类的 `typeinfo` 地址 `&_ZTI6Device`！**

> [!TIP]
> **逆向视角衔接：跨编译器 `vtable` 差异速记（GCC/Clang vs MSVC）**
> 1. **共享虚表槽位是无 RTTI 二进制里的继承线索**：即便目标程序编译时加了 `-fno-rtti` 且剥离了全部符号，当你发现两张虚表（如 `off_3D28` 与 `off_3D58`）在相同偏移 `+0x18` 处指向同一个函数 `sub_1310`，且前面槽位有对应替换关系时，就可以高度怀疑它们属于同一继承家族！
> 2. **Windows MSVC 的两大差异**：在 64 位 MSVC 编译的 PE 文件中，(a) `[vptr - 0x08]` 指向的是 `RTTI Complete Object Locator`（而非直接 `typeinfo`），顺着其内部的 `Class Hierarchy Descriptor` 同样能完整列出所有基类；(b) MSVC 的虚析构通常只占**一个槽位**（称为 `scalar deleting destructor`，通过额外隐藏的标志参数 `flag` 决定是否调用 `operator delete`），而不是像 GCC 那样拆成 `D1` 和 `D0` 两个相邻槽位。

---

## 四、在 IDA Pro 中为单继承类层次建立可维护的结构体模型

回到 IDA 实战操作：我们已经在第 3 课学会了用 `Local Types`（`Shift+F1`）定义独立类。到了单继承阶段，**千万不要把基类的每个字段复制粘贴到每一个派生类结构体里！** 否则只要你日后把基类里一个未知字段 `field_C` 改名为 `status_flags`，你就得去 20 个派生类里手动改 20 遍。

### 1. 推荐建模法：嵌入基类结构体（Embedded Base Struct）

在 IDA `Local Types` 中，为单继承（含虚表）建模的最佳实践分为两步：先分别为基类和派生类建好虚表结构体（`*_vtable`），再把基类作为偏移 `0x00` 的第一个成员嵌入派生类中。

```c
// 直接导入 IDA Local Types (Shift+F1 -> Insert) 的单继承完整类型声明
// 前向声明，便于虚表函数指针引用对象指针类型
struct Device;
struct TempDevice;

// 1. 定义基类 Device 的虚函数表结构（对应 vptr 指向的 _ZTV6Device + 0x10 起）
struct Device_vtable {
    void (*dtor_D1)(Device *this);          // +0x00: 完整析构
    void (*dtor_D0)(Device *this);          // +0x08: 删除析构
    void (*report)(const Device *this);     // +0x10: 虚函数 report()
    int  (*health_check)(const Device *this); // +0x18: 虚函数 health_check()
};

// 2. 定义基类 Device 对象结构 (sizeof == 0x10 / 16 bytes)
struct Device {
    Device_vtable *vptr;                    // +0x00 (8B): 指向 Device_vtable
    uint32_t       dev_id;                  // +0x08 (4B): 设备编号
    uint32_t       status_flags;            // +0x0C (4B): 状态标志
};

// 3. 定义派生类 TempDevice 的虚函数表结构（若新增了派生类虚函数可顺延追加）
struct TempDevice_vtable {
    void (*dtor_D1)(TempDevice *this);      // +0x00
    void (*dtor_D0)(TempDevice *this);      // +0x08
    void (*report)(const TempDevice *this); // +0x10 (已重写)
    int  (*health_check)(const Device *this); // +0x18 (继承自 Device)
};

// 4. 定义派生类 TempDevice 对象结构 (sizeof == 0x18 / 24 bytes)
// 关键技巧：直接将基类 Device 嵌入在偏移 0x00，基类字段改名后所有派生类自动同步！
struct TempDevice {
    Device   base;                          // +0x00..0x0F (16B): 完整基类子对象
    int32_t  temp_c;                        // +0x10 (4B): 当前温度
    uint32_t threshold_c;                   // +0x14 (4B): 报警阈值
};
```

*(进阶提示：在 IDA 9.x / Hex-Rays 中，你还可以用 `Base` 字段组合，或者在仅针对派生类函数分析需要看到 `TempDevice_vtable` 新增槽位时，将基类的数据成员抽成 `Device_fields` 宏/子结构，使 `TempDevice` 的 `+0x00` 直接持有 `TempDevice_vtable *vptr;` 类型。在下一课分析复杂虚函数调用 `call [rax+0x10]` 时，这种虚表结构体建模将让反编译器直接还原出 `dev->vptr->report(dev)`！)*

### 2. 处理 Itanium ABI 尾部填充复用的 IDA 建模技巧

假如你在分析 Linux ELF 时遇到了前文的 `TailReuseDerived`（`sizeof(NonPodBase) == 16`，而 `sizeof(TailReuseDerived)` 也是 `16`，子类字段 `c` 落在偏移 `0x09`）：
- 如果你在 IDA 里直接写 `struct TailReuseDerived { NonPodBase base; uint8_t c; };`，IDA 会把 `base` 当作完整的 16 字节，结果把 `c` 错排到偏移 `0x10`，导致整个派生类变成 `24` 字节！
- **正确解法**：在 IDA Local Types 中将非 POD 基类的无尾填充有效载荷单独声明为打包子结构（`#pragma pack(push, 1) struct NonPodBase_data { uint64_t a; uint8_t b; }; #pragma pack(pop)`，占 9 字节），然后 `NonPodBase` 和 `TailReuseDerived` 都嵌入 `NonPodBase_data`：

```c
#pragma pack(push, 1)
struct NonPodBase_data {
    uint64_t a;            // +0x00 (8B)
    uint8_t  b;            // +0x08 (1B) -> 有效载荷止于 0x09
};
#pragma pack(pop)

struct TailReuseDerived {
    NonPodBase_data base;  // +0x00..0x08 (9B)
    uint8_t         c;     // +0x09 (1B) -> 精确命中 GCC 尾部填充复用位置！
    uint8_t         pad[6];// +0x0A..0x0F (6B) -> 补齐至整体 8 字节对齐 (sizeof == 16)
};
```

### 3. 实战进阶：`-O2` 优化下的基类内联与 `vptr` 死存储消除（DSE）

在真实发布的 Release 二进制中（通常开启 `-O2` 或 `-O3`），若基类构造函数比较简短，编译器会直接将其**内联（Inline）**进派生类构造函数；紧接着，优化器会发现基类刚刚写入 `[rax]` 的 `Base::vtable` 地址在被覆盖前从未被读取过，于是触发**死存储消除（Dead Store Elimination, DSE）**将其彻底删除！

下面是我们在本机用 `g++ -O2` 编译简短基类/派生类后的真实实测汇编（`_Z6make_djj`）：

```asm
00000000000011b0 <_Z6make_djj>:
    11b7: mov    edi,0x10                  ; sizeof(Derived) == 16
    11c3: call   1060 <_Znwm@plt>          ; 分配对象
    11c8: lea    rdx,[rip+0x2ba1]          ; 仅保留派生类 vtable (_ZTV7Derived+0x10)！
    11cf: mov    DWORD PTR [rax+0x8],ebp   ; 原基类字段初始化已被内联合并
    11d2: mov    QWORD PTR [rax],rdx       ; 基类的 vptr 写入已被 DSE 彻底删掉！
    11d5: mov    DWORD PTR [rax+0xc],ebx   ; 派生类字段初始化
    11de: ret
```

这一实测结果对逆向工程师至关重要：在 `-O2` 发布版二进制中，你往往看不到教科书式的“两次 `vptr` 覆写”，此时必须结合 **RTTI (`__si_class_type_info`)**、**跨虚表共享的函数槽位**、**析构函数链**以及**向上转型传参**四管齐下来恢复继承树！

> [!WARNING]
> **常见坑点与避坑指南**
> 1. **为何在构造函数和析构函数里看不到虚函数多态？**
>    从本课的生命周期流程图可以看到：当 `Device::Device()` 正在执行时，`[this+0x00]` 里装的是 `Device::vtable`，此时 `TempDevice` 的字段（`temp_c`）甚至还没初始化！因此 C++ 标准明确规定，**构造与析构期间调用虚函数只会静态绑定到当前正在构造/析构的那个类版本**。在逆向中看到构造函数内部直接 `call Device::report` 而非 `call [rax+0x10]`，这完全正常，不是反编译器出错。
> 2. **不要把“两次 `vptr` 赋值”当作寻找继承关系的唯一信号**：如上方 `-O2` 实测所示，基类构造内联 + DSE 会直接抹掉前一次 `vptr` 写入，务必联合检查 RTTI、虚表共享槽位和析构链。
> 3. **永远校验 `sizeof(Derived)`**：在 IDA 里嵌入 `Base` 结构体后，务必核对派生类总大小是否与 `operator new` / `_ZdlPvm`（或 `D0` 删除析构里的释放尺寸）完全一致，一旦发现多出 8 字节，立刻检查是否撞上了 Itanium ABI 的 Tail Padding Reuse！

---

## 课后动手小练习

### 练习 1：从剥离符号的构造与虚表片段中还原完整单继承树

假设你在一个剥离符号的 Linux x86-64 ELF 二进制中分析到了两个构造函数与两张位于 `.data.rel.ro` 的表：

```asm
sub_401500:
    lea     rax, [rip + 0x2000]        ; 指向地址 0x403510
    mov     QWORD PTR [rdi], rax
    mov     DWORD PTR [rdi+0x8], esi
    ret

sub_401540:
    push    r12
    push    rbx
    sub     rsp, 0x8                   ; 保持 call 前 16 字节栈对齐
    mov     rbx, rdi
    mov     r12d, edx
    call    sub_401500
    lea     rax, [rip + 0x2020]        ; 指向地址 0x403568
    mov     QWORD PTR [rbx], rax
    mov     DWORD PTR [rbx+0xc], r12d
    add     rsp, 0x8
    pop     rbx
    pop     r12
    ret
```

在查看地址 `0x403510` 与 `0x403568` 的 64 位指针内容时，你看到：
- `0x403510`: `[0x401100, 0x401130, 0x401200, 0x401250]`
- `0x403568`: `[0x401160, 0x401190, 0x4012A0, 0x401250]`

请回答：
1. 谁是基类构造函数？谁是派生类构造函数？理由是什么？
2. 派生类是否重写了第 3 个虚槽位（`+0x10`）和第 4 个虚槽位（`+0x18`）？请分别说明依据。
3. 推测基类和派生类对象的最小 `sizeof`（按 8 字节对齐计算），以及它们各自的字段偏移分布。

<details><summary>点击查看参考答案与解析</summary>

1. **基类与派生类判定**：
   - **`sub_401500` 是基类（`Base`）构造函数**，`0x403510` 是 `Base::vtable`；
   - **`sub_401540` 是派生类（`Derived`）构造函数**，`0x403568` 是 `Derived::vtable`。
   - **依据**：`sub_401540` 开头先将同一 `this` 指针（`rdi`）传给 `sub_401500`，返回后立刻用 `0x403568` 覆写了 `[rbx+0x00]`（即同一个 `vptr`），这是典型的单继承构造链 + `vptr` 覆写指纹！

2. **虚函数槽位重写判定**：
   - `+0x00` 与 `+0x08`（通常是 `D1`/`D0` 虚析构）：均被派生类替换（`0x401160`、`0x401190`）。
   - **第 3 个虚槽位（`+0x10`）：已重写（Overridden）**。因为基表指向 `0x401200`，而派生表换成了新地址 `0x4012A0`。
   - **第 4 个虚槽位（`+0x18`）：未重写（Inherited）**。因为两张虚表都指向同一个函数地址 `0x401250`，说明派生类直接继承了基类的实现。

3. **对象布局与最小 `sizeof` 推导**（注意 Itanium ABI 尾部填充复用！）：
   - **基类 `Base`**：`+0x00` 为 8 字节 `vptr`，`+0x08` 为 4 字节整型字段（占 `0x08..0x0B`），因整体需 8 字节对齐，末尾补 4 字节尾部填充，故 **`sizeof(Base) == 16`（`0x10` 字节）**。
   - **派生类 `Derived`**：由于 `Base` 含虚函数属于非 POD 类，在 Linux Itanium ABI 下，派生类新增的 4 字节字段直接复用 `Base` 的尾部填充，落在了 **`+0x0C`（`0x0C..0x0F`）**！因此 **`sizeof(Derived)` 同样是 `16`（`0x10` 字节）**！这恰恰对应了上面汇编中清晰出现的 `mov DWORD PTR [rbx+0xc], r12d`！

</details>

---

### 练习 2：理解析构函数里“为何还要重新写入 `vptr`”

回到本课 `TempDevice::~TempDevice()`（`D1`，地址 `0x1396`）和 `Device::~Device()`（`D1`，地址 `0x1320`）的真实反汇编：你会发现进入 `TempDevice::~TempDevice` 时明明 `[rdi]` 已经是 `TempDevice::vtable` 了，为什么编译器还是多此一举地写了 `mov QWORD PTR [rdi], _ZTV10TempDevice+0x10`？紧接着进入 `Device::~Device` 时又执行了一次 `mov QWORD PTR [rdi], _ZTV6Device+0x10`？

<details><summary>点击查看参考答案与解析</summary>

这背后有两个严密的 C++ 语义原因：

1. **防止更深层派生类析构后残留失效的 `vptr`**：
   - 假设未来还有第三层子类 `SmartTempDevice : public TempDevice`。当 `SmartTempDevice` 销毁完毕、链式调用 `TempDevice::~TempDevice()` 时，`[this+0x00]` 里此时存的是 `SmartTempDevice::vtable`！
   - `TempDevice::~TempDevice()` 必须立刻把 `[this+0x00]` 降级重置为 `TempDevice::vtable`，否则如果 `TempDevice` 的析构函数内部调用了某个辅助函数，而辅助函数又触发了虚函数调用（如 `this->report()`），就会错误地派发到已经被销毁的 `SmartTempDevice::report()`，造成典型的 **Use-After-Destruction（析构后使用未定义状态）** 内存安全隐患！
2. **保证每一层析构函数独立、可安全复用**：
   - 同理，当 `TempDevice::~TempDevice()` 清理完毕调用 `Device::~Device()` 时，`Device::~Device()` 必须把 `vptr` 再降级写回 `Device::vtable`，确保基类清理期间整个对象严格处于 `Device` 的有效生命周期状态。
3. **逆向收益**：恰恰因为编译器在析构函数里必须坚守这一规则，即便 `-O2` 优化把构造函数里的基类 `vptr` 写入消除掉了，你在分析复杂析构函数链时依然常常能看到清晰的 `vptr` 逐层降级赋值，从而反向定位全部基类的虚表地址！

</details>

---

### 练习 3：动手实操——验证 Tail Padding Reuse 与 `-O2` 对继承指纹的影响

请在本机 `/tmp` 目录编译本课的 `lesson04_inherit.cpp`，完成以下两项验证并在完成后清理 `/tmp` 临时文件：
1. 使用 `gdb -batch -ex "ptype /o class TailReuseDerived" ./lesson04_inherit` 确认字段 `c` 的精确偏移确实是 `9`（`0x09`），再将 `NonPodBase` 的构造函数删除、把 `protected` 改为 `public`，重新编译观察 `sizeof(TailReuseDerived)` 是否从 `16` 变为 `24`；
2. 去掉 `Device::Device` 与 `TempDevice::TempDevice` 上的 `__attribute__((noinline))`，分别用 `-O0` 和 `-O2` 编译并对比 `objdump -d -M intel` 的输出，亲眼验证 `-O2` 下基类 `vptr` 写入被内联和死存储消除（DSE）的现象。

<details><summary>点击查看参考答案与解析</summary>

1. **Tail Padding Reuse 触发条件验证**：
   - 保持 `NonPodBase` 为非 POD 类（带自定义构造函数或含 `protected` 成员）时，`gdb ptype /o class TailReuseDerived` 输出：
     ```text
     /* offset | size */ type = class TailReuseDerived : public NonPodBase {
     /*      9 |    1 */   uint8_t c;
     /* XXX 6-byte padding */
                          /* total size (bytes): 16 */
                        }
     ```
   - 一旦去掉自定义构造函数并将成员改为统一 `public`（使其成为标准布局/POD 结构体），GCC 依据 Itanium ABI 的 POD 保护规则停止复用基类尾部填充，字段 `c` 退回至偏移 `16`（`0x10`），`sizeof(TailReuseDerived)` 立即变为 **`24`**！

2. **`-O0` vs `-O2` 对比结论**：
   - `-O0` 下，`TempDevice::TempDevice` 会完整保留 `call Device::Device` 与随后的 `mov QWORD PTR [rax], _ZTV10TempDevice+0x10`，两段式 `vptr` 覆写一目了然；
   - `-O2` 下，简短的基类构造完全内联，原本写入 `_ZTV6Device+0x10` 的指令因为紧接着就被覆盖且中间没有任何读操作，被编译器通过 DSE 彻底删去，只留下一次对 `_ZTV10TempDevice+0x10` 的写入。
   - **实战方法论沉淀**：遇到 `-O2` 剥离符号二进制时，务必将 `vtable` 槽位比对、RTTI 检查（`__si_class_type_info`）与构造/析构链联合使用，切不可单押某一种静态特征！

</details>

<!-- NEXT_STEP_NAV_START -->
---

> ⬅️ 上一课：[在 IDA 中定义与重建 C++ 对象结构体](./03-re3011-02-01-defining-objects-in-ida.md) ｜ 📖 [本课目录](./README.md) ｜ ➡️ 下一课：[虚函数调用与动态派发逆向分析](./05-re3011-03-02-virtualfunctioncalls.md)
