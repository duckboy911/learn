# C++ 基础模板逆向：单态化实例化、内存布局、名称修饰与 IDA/Ghidra 重构（RE3011 05 01 BasicTemplates）

> 📍 **当前位置**：[首页](../../../README.md) › [🧭 通关向导](../../../LEARNING-PATH.md) › [阶段 5](../../README.md) › [方向目录](../README.md) › [5.3.1 现代 C++ 二进制逆向（OST2 RE3011）](./README.md) › 第 9 / 9 课

> | 项目 | 内容 |
> | :--- | :--- |
> | **所属阶段** | [阶段 5：细分方向进阶（6 大方向全深度展开）](../../README.md) |
> | **所属课程** | [5.3.1 OST2 — RE3011: 现代 C++ 二进制逆向](./README.md)（第 9 / 9 课） |
> | **原视频 / 课程直达链接** | [YouTube 原视频：RE3011 05 01 BasicTemplates](https://www.youtube.com/watch?v=mPMYutijVTU&list=PLUFkSN0XLZ-nHQqoXhGE2IJ0ldDSxOpz3&index=9) ｜ [OST2 RE3011 官方课程页](https://ost2.fyi/RE3011) |
> | **时长 / 章节范围** | 15:51（Section 5: Templates — 第 1 节：函数模板、类模板、非类型模板参数与特化的编译期单态化、内存对齐变化、跨平台名称修饰与无符号逆向重构；RE3011 全课程收官课） |
> | **前置知识** | 已完成 [08 RE3011 04 02 Multiple Inheritance Virtual Call 2](./08-re3011-04-02-multiple-inheritance-virtual-call-2.md) 及前 8 课，掌握 C++ 对象内存布局、`this` 指针传参、虚函数表（vtable）、RTTI 与 IDA Pro / Ghidra 结构体定义基础 |
> | **资料溯源与严谨度标注** | 基于本集原视频元数据与对应核心逆向技术原理编写，原样本逐帧细节与偏移请对照原视频；本课围绕 OpenSecurityTraining2《RE3011: Reversing C++ Binaries》（主讲：Gal Zaban）第 5 章基础模板（Basic Templates）核心逆向方法论展开，文中全部 C++ 实验源码、符号表（`nm`/`c++filt`/`readelf`）、x86-64 反汇编、GDB 实时内存转储与 GCC `-O2` 相同代码折叠（IPA-ICF）验证均在 Ubuntu 24.04 x86-64（GCC 13.3.0，Itanium C++ ABI）本地实测通过，并同步对照 Windows MSVC ABI 修饰与反编译还原规则。 |

---

## 本节学习目标

完成本节底层机理拆解、本地编译与 GDB 内存验证、以及无符号重构训练后，你将能够：

1. **看穿 C++ 模板在二进制层面的本质——编译期单态化（Monomorphization）**：理解为什么最终的 ELF/PE 可执行文件中根本不存在“通用泛型代码”，只有针对每个实参组合独立生成的具体机器码，并能清晰区分编译期静态多态与第 5–8 课学习的运行时虚表动态多态。
2. **精确分析模板参数对对象内存布局与指令形态的双重影响**：能够通过反汇编识别类型参数（`typename T`）引发的寄存器宽度、浮点指令（SSE/AVX）、数组步长与对齐填充（Padding）差异，以及非类型模板参数（NTTP，如 `size_t Capacity`）如何在结构体中“蒸发”并直接内化为机器码立即数。
3. **熟练解码跨平台模板名称修饰与链接去重机制**：能够手动拆解 Linux Itanium C++ ABI（`I...E`、`Lm4E`、替换引用 `S0_`）与 Windows MSVC ABI（`??$`、`?$`、`$03`）中的模板符号，理解弱符号（`W`/`V`）、COMDAT 段去重以及相同代码折叠（ICF）给逆向分析带来的真实影响。
4. **掌握无符号（Stripped）二进制中的模板识别与 IDA/Ghidra 重构工作流**：能从同构控制流（Isomorphic CFG）、残余 RTTI 字符串与常见 STL 容器（`std::vector`、`std::string`、智能指针）内存指纹反推模板实例，并在反编译工具中建立规范的结构体与虚表定义，完成整个 RE3011 课程的现代 C++ 逆向能力闭环。

---

## 核心英文术语对照表

| 英文术语 | 中文含义 | 本课核心理解 |
| :--- | :--- | :--- |
| **Template Instantiation** | 模板实例化 | 编译器将模板形参（如 `T`、`Capacity`）替换为具体类型或编译期常量，进而生成一份具体函数或类定义的过程 |
| **Monomorphization** | 单态化 | 泛型代码在编译期按具体类型展开为多份特化机器码的机制（C++ 模板与 Rust 泛型均采用此路线，区别于 Java 类型擦除） |
| **Function Template** | 函数模板 | 参数化的函数蓝图（如 `template <typename T> T safe_accumulate(...)`），每种调用类型组都会产生独立函数实体 |
| **Class Template** | 类模板 | 参数化的类蓝图（如 `FixedRingBuffer<T, N>`），不同模板实参生成的类在编译器眼中是**彼此毫无继承关系的独立类型** |
| **Non-Type Template Parameter (NTTP)** | 非类型模板参数 | 传入模板的编译期常量值（如整数 `size_t Capacity`）；它**不占对象内存空间**，而是被编译器直接烘焙为机器指令立即数 |
| **Explicit Specialization** | 显式全特化 | 使用 `template <>` 为某个特定类型单独编写的定制实现；它在符号表中表现为普通强符号（`T`），控制流常与主模板截然不同 |
| **Code Bloat** | 代码膨胀 | 同一模板被数十种不同类型实例化时，在 `.text` 与 `.rodata` 中产生大量同构副本、导致二进制体积显著增大的现象 |
| **Weak Symbol / COMDAT Group** | 弱符号 / COMDAT 折叠组 | 头文件中的模板可能在多个 `.cpp` 目标文件里重复实例化，编译器将其标记为弱符号（`W`/`V`）并放入 COMDAT 组，由链接器只保留一份 |
| **Identical Code Folding (ICF)** | 相同代码折叠 | 编译器（GCC `-fipa-icf`）或链接器（MSVC `/OPT:ICF`、`lld --icf=all`）将字节码完全相同的多个模板实例合并到同一地址的优化 |
| **Static Polymorphism** | 静态多态（编译期分派） | 通过模板在编译阶段决定具体调用目标，无需 `vptr` 内存开销与间接跳转，且对内联优化（Inlining）极度友好 |
| **Itanium Template Encoding (`I...E`)** | Itanium 模板修饰编码 | GCC/Clang 使用 `I` 与 `E` 包裹模板实参列表，用 `L<类型><字面值>E` 表示非类型常量（如 `Lm4E` 表示 `4ul`） |
| **Small String Optimization (SSO)** | 短字符串优化 | 现代 C++ `std::string` 类模板的核心内存技巧：字符串较短时直接存入对象内部栈缓冲区，避免额外的堆内存分配 |

---

## 一、本质揭秘：编译器眼中的 C++ 模板究竟是什么？

在前 8 课中，我们解剖了 C++ 面向对象最核心的运行时机制：构造函数、成员偏移、单继承、多继承、虚函数表（vtable）以及 `this` 指针调整跳板（Thunk）。进入第 9 课——也是 RE3011 的收官章节——我们面对的是现代 C++ 代码库（尤其是 STL、Boost、Eigen、Chromium 与各类网络/加密库）中无处不在的另一根支柱：**模板（Templates）**。

逆向工程师理解 C++ 模板的第一条铁律非常朴素，却能瞬间驱散所有神秘感：

> **x86-64 / ARM 处理器根本不认识“泛型”。在最终链接生成的 ELF 或 PE 二进制文件里，没有任何东西叫“未实例化的模板”。**

C++ 模板本质上是一套**图灵完备的编译期代码生成蓝图（Compile-Time Code Generator）**。只要程序源码中从未用具体类型调用过某个函数模板或声明过某个类模板变量，编译器甚至不会为它生成哪怕 1 个字节的机器码；反之，一旦代码里分别用 `int32_t`、`uint64_t` 和 `double` 调用了同一个函数模板，编译器就会执行**单态化（Monomorphization）**——像把同一张蓝图送进三条不同规格的模具生产线一样，直接生成三份完全独立的普通函数，各自拥有独立的符号名、寄存器宽度、寻址步长乃至不同的 SIMD/浮点指令！

下面的 Mermaid 流程图完整呈现了 C++ 模板从一份源码“分裂”为多份独立机器码、再经由链接器去重进入最终二进制的全生命周期：

```mermaid
flowchart TD
    A["C++ 头文件中的模板蓝图: safe_accumulate 与 FixedRingBuffer"] --> B["编译前端解析 AST 并检查所有调用点与对象声明"]
    B --> C1["实例化分支 1: T=int32_t / Capacity=4"]
    B --> C2["实例化分支 2: T=uint64_t / Capacity=8"]
    B --> C3["实例化分支 3: T=double 或 显式特化 T=uint8_t"]

    C1 --> D1["生成 32 位整数指令与步长 4 字节机器码 - 标记 Weak/COMDAT"]
    C2 --> D2["生成 64 位整数指令与步长 8 字节机器码 - 标记 Weak/COMDAT"]
    C3 --> D3["生成 SSE2 浮点指令或饱和截断分支机器码"]

    D1 --> E["链接器跨翻译单元按 COMDAT 组去重 - 合并重复实例"]
    D2 --> E
    D3 --> E

    E --> F["可选优化: 内联展开 或 ICF 相同代码折叠"]
    F --> G["最终 ELF/PE 二进制: 多份同构 CFG 函数与独立虚表"]
```

为了帮你把本课与前 4 课的知识彻底贯通，下表从逆向工程师最关心的 6 个底层维度，对比了**模板（编译期静态多态）**与**虚函数（运行时动态多态）**的本质差异：

| 逆向分析维度 | 虚函数继承（动态多态，第 5–8 课） | C++ 模板（静态多态，本课） |
| :--- | :--- | :--- |
| **分派时机** | 运行时通过对象首部 `vptr` 间接查表（`call QWORD PTR [rax+0x08]`） | 编译期直接绑定具体实例地址（`call 0x4017b8`），或直接内联消失 |
| **对象额外内存开销** | 每个含虚函数的对象至少多占 8 字节 `vptr`（多继承则占多个 `vptr`） | **零额外内存开销**（除非类模板本身又继承或声明了 `virtual` 函数） |
| **二进制体积趋势** | 同一份调用方代码可复用处理任意派生类，代码紧凑 | 每新增一种类型实参就复制一份机器码，容易产生**代码膨胀（Code Bloat）** |
| **编译器内联友好度** | 较难内联（除非编译器能做去虚拟化 Devirtualization） | **极度容易内联**，在 `-O2/-O3` 下短小模板函数常完全融入调用者 |
| **无符号二进制特征** | `.rodata` 中存在函数指针数组（vtable），代码里出现双重解引用间接调用 | `.text` 中出现多个**控制流图（CFG）同构**的函数，仅寄存器宽度/步长/立即数不同 |
| **类间内存关系** | 派生类内存包含基类子对象，指针之间存在向上/向下转型 | `Box<int>` 与 `Box<double>` 是**两个毫不相干的独立类**，彼此不能隐式转换 |

> [!TIP]
> **逆向视角衔接：用“双胞胎函数”思维瞬间识别模板！**
> 当你在 IDA Pro 或 Ghidra 的函数列表里按地址顺序浏览 `.text` 段时，如果发现紧挨着的 3–5 个函数拥有几乎一模一样的指令条数、完全相同的跳转分支拓扑（CFG 同构），唯一区别只是 `DWORD PTR [rdi+rdx*4]` 变成了 `QWORD PTR [rdi+rdx*8]`，或者 `add eax` 变成了 `addsd xmm0`，**请立刻反应过来：这不是程序员复制粘贴的“屎山代码”，而是同一个 C++ 模板的不同类型实例化！** 一旦逆向出其中最清晰的一个实例，其余“兄弟函数”几乎可以秒懂。

---

## 二、本地动手实测：函数模板、NTTP 类模板、显式特化与多态模板

理论讲得再透彻，也不如亲手编译一份涵盖所有基础模板形态的实验程序，把编译器生成的机器码与符号表摊开在显微镜下逐行检验。

我们编写一个完全独立、可本地一键复现的实验程序 `basic_templates_lab.cpp`，刻意同时覆盖 C++ 基础模板在真实工程中最常见的 **4 大核心场景**：

1. **函数模板多类型实例化**：`safe_accumulate<T>` 分别实例化为 `int32_t`、`uint64_t`、`double`。
2. **函数模板显式全特化（Explicit Specialization）**：`safe_accumulate<uint8_t>` 采用防溢出饱和加法（上限 `0xFF`），展示“同家族但不同控制流”的典型形态。
3. **带非类型模板参数（NTTP）的类模板**：`FixedRingBuffer<T, Capacity>` 分别实例化为 `<uint32_t, 4>` 与 `<uint64_t, 8>`，亲眼观察 `Capacity` 如何在结构体里蒸发、却在汇编中化为强优化立即数。
4. **带虚函数的多态类模板**：`BoxedValue<T>` 继承抽象接口 `IPrintable`，分别实例化为 `<int32_t>` 与 `<double>`，观测**相同模板定义下因对齐填充导致的成员偏移漂移**以及**各自独立的虚表（vtable）**。

### 1. 编写并编译实验程序

```cpp
// 文件名：basic_templates_lab.cpp
// 编译命令：g++ -std=c++17 -O1 -fno-inline -fno-pie -no-pie -g basic_templates_lab.cpp -o basic_templates_lab
// 说明：-O1 生成贴近真实发行版的精简汇编，-fno-inline 防止短模板被直接内联以便清晰观察函数体
#include <cstddef>
#include <cstdint>
#include <cstdio>
#include <iostream>

// =========================================================================
// 场景 1：基础函数模板 —— 编译器按 T 分别生成不同宽度/指令集的独立函数
// =========================================================================
template <typename T>
T safe_accumulate(const T* data, size_t count, T init) {
    T acc = init;
    for (size_t i = 0; i < count; ++i) {
        acc += data[i];
    }
    return acc;
}

// 场景 2：函数模板显式全特化 —— uint8_t 采用饱和加法（上限 255）
// 注意：特化版本的控制流与主模板完全不同，且符号类型变为强符号 T
template <>
uint8_t safe_accumulate<uint8_t>(const uint8_t* data, size_t count, uint8_t init) {
    uint32_t acc = init;
    for (size_t i = 0; i < count; ++i) {
        acc += data[i];
        if (acc > 0xFFU) {
            acc = 0xFFU;
        }
    }
    return static_cast<uint8_t>(acc);
}

// =========================================================================
// 场景 3：类模板 + 非类型模板参数 (NTTP)
// Capacity 属于编译期常量，不占用类对象任何内存字节
// =========================================================================
template <typename T, size_t Capacity>
class FixedRingBuffer {
public:
    size_t head = 0;        // 偏移 +0x00（8 字节）
    size_t count = 0;       // 偏移 +0x08（8 字节）
    T items[Capacity] = {}; // 偏移 +0x10（总长 sizeof(T) * Capacity）

    bool push(T val) {
        if (count >= Capacity) {
            return false;
        }
        size_t idx = (head + count) % Capacity;
        items[idx] = val;
        ++count;
        return true;
    }

    T get_at(size_t offset) const {
        if (offset >= count) {
            return T{};
        }
        return items[(head + offset) % Capacity];
    }
};

// =========================================================================
// 场景 4：多态类模板 —— 观察不同 T 引起的对齐填充与独立 vtable
// =========================================================================
class IPrintable {
public:
    virtual void print_summary() const = 0;
    virtual size_t payload_size() const = 0;
    virtual ~IPrintable() = default;
};

template <typename T>
class BoxedValue : public IPrintable {
public:
    uint32_t tag; // 位于 vptr(+0x00) 之后的 +0x08 处（4 字节）
    T value;      // 偏移随 alignof(T) 改变：int32_t 在 +0x0C，double 在 +0x10！

    BoxedValue(uint32_t t, T v) : tag(t), value(v) {}

    void print_summary() const override {
        std::cout << "[BoxedValue] tag=0x" << std::hex << tag
                  << std::dec << " value=" << value
                  << " sizeof(T)=" << sizeof(T) << "\n";
    }

    size_t payload_size() const override {
        return sizeof(T);
    }
};

static void inspect_printable(const IPrintable* obj) {
    obj->print_summary();
    std::printf("  -> payload_size() = %zu bytes\n", obj->payload_size());
}

int main() {
    // 触发 4 个函数模板实例（3 个主模板单态化 + 1 个显式全特化）
    const int32_t  arr_i32[3] = {10, 20, 30};
    const uint64_t arr_u64[3] = {0x100000000ULL, 0x200000000ULL, 0x300000000ULL};
    const double   arr_f64[3] = {1.5, 2.25, 3.75};
    const uint8_t  arr_u8[3]  = {100, 120, 80};

    int32_t  sum_i32 = safe_accumulate<int32_t>(arr_i32, 3, 5);
    uint64_t sum_u64 = safe_accumulate<uint64_t>(arr_u64, 3, 0ULL);
    double   sum_f64 = safe_accumulate<double>(arr_f64, 3, 0.5);
    uint8_t  sum_u8  = safe_accumulate<uint8_t>(arr_u8, 3, 0);

    std::printf("sum_i32=%d, sum_u64=0x%llx, sum_f64=%.2f, sum_u8=%u\n",
                sum_i32, static_cast<unsigned long long>(sum_u64),
                sum_f64, static_cast<unsigned>(sum_u8));

    // 触发 2 个带 NTTP 的类模板实例
    FixedRingBuffer<uint32_t, 4> buf_u32;
    buf_u32.push(0x11111111U);
    buf_u32.push(0x22222222U);

    FixedRingBuffer<uint64_t, 8> buf_u64;
    buf_u64.push(0xAAAAAAAABBBBBBBBULL);
    buf_u64.push(0xCCCCCCCCDDDDDDDDULL);

    std::printf("sizeof(FixedRingBuffer<uint32_t, 4>) = %zu, item[1]=0x%x\n",
                sizeof(buf_u32), buf_u32.get_at(1));
    std::printf("sizeof(FixedRingBuffer<uint64_t, 8>) = %zu, item[1]=0x%llx\n",
                sizeof(buf_u64), static_cast<unsigned long long>(buf_u64.get_at(1)));

    // 触发 2 个多态类模板实例
    BoxedValue<int32_t> box_i32(0xAA01, 42);
    BoxedValue<double>  box_f64(0xBB02, 3.14159);

    std::printf("sizeof(BoxedValue<int32_t>) = %zu, addr=%p\n",
                sizeof(box_i32), static_cast<void*>(&box_i32));
    std::printf("sizeof(BoxedValue<double>)  = %zu, addr=%p\n",
                sizeof(box_f64), static_cast<void*>(&box_f64));

    inspect_printable(&box_i32);
    inspect_printable(&box_f64);

    return 0;
}
```

在终端中编译并运行（实测于 Ubuntu 24.04 x86-64，GCC 13.3.0）：

```bash
g++ -std=c++17 -O1 -fno-inline -fno-pie -no-pie -g basic_templates_lab.cpp -o basic_templates_lab
./basic_templates_lab
```

运行输出如下（请重点留意两个 `BoxedValue` 实例的 `sizeof` 差了整整 **8 字节**，而不是 `sizeof(double) - sizeof(int32_t) = 4` 字节！）：

```text
sum_i32=65, sum_u64=0x600000000, sum_f64=8.00, sum_u8=255
sizeof(FixedRingBuffer<uint32_t, 4>) = 32, item[1]=0x22222222
sizeof(FixedRingBuffer<uint64_t, 8>) = 80, item[1]=0xccccccccdddddddd
sizeof(BoxedValue<int32_t>) = 16, addr=0x7ffe255f2a20
sizeof(BoxedValue<double>)  = 24, addr=0x7ffe255f2a30
[BoxedValue] tag=0xaa01 value=42 sizeof(T)=4
  -> payload_size() = 4 bytes
[BoxedValue] tag=0xbb02 value=3.14159 sizeof(T)=8
  -> payload_size() = 8 bytes
```

### 2. 函数模板与显式特化的反汇编逐行对比

使用 `objdump -d -M intel basic_templates_lab` 提取 `safe_accumulate` 的 4 份真实机器码。把它们并排摆在一起，单态化的底层视觉冲击力立刻扑面而来：

```asm
; =========================================================================
; 实例 1：int safe_accumulate<int>(int const* rdi, size_t rsi, int edx)
; =========================================================================
000000000040175b <_Z15safe_accumulateIiET_PKS0_mS0_>:
  40175b: endbr64
  40175f: mov    eax, edx                    ; acc = init（32 位整数寄存器 eax）
  401761: test   rsi, rsi                    ; 检查 count == 0
  401764: je     401778                      ; 空数组直接返回
  401766: mov    rcx, rdi                    ; rcx = 当前元素指针 data
  401769: lea    rdx, [rdi+rsi*4]            ; 结束哨兵 = data + count * 4（步长 4！）
  40176d: add    eax, DWORD PTR [rcx]        ; 32 位整数加法：acc += *(int32_t*)rcx
  40176f: add    rcx, 0x4                    ; 指针步进 4 字节
  401773: cmp    rcx, rdx
  401776: jne    40176d
  401778: ret

; =========================================================================
; 实例 2：unsigned long safe_accumulate<unsigned long>(const uint64_t* rdi, size_t rsi, uint64_t rdx)
; =========================================================================
0000000000401779 <_Z15safe_accumulateImET_PKS0_mS0_>:
  401779: endbr64
  40177d: mov    rax, rdx                    ; acc = init（升级为 64 位寄存器 rax）
  401780: test   rsi, rsi
  401783: je     401798
  401785: mov    rcx, rdi
  401788: lea    rdx, [rdi+rsi*8]            ; 结束哨兵 = data + count * 8（步长 8！）
  40178c: add    rax, QWORD PTR [rcx]        ; 64 位整数加法：acc += *(uint64_t*)rcx
  40178f: add    rcx, 0x8                    ; 指针步进 8 字节
  401793: cmp    rcx, rdx
  401796: jne    40178c
  401798: ret

; =========================================================================
; 实例 3：double safe_accumulate<double>(const double* rdi, size_t rsi, double xmm0)
; =========================================================================
0000000000401799 <_Z15safe_accumulateIdET_PKS0_mS0_>:
  401799: endbr64
  40179d: test   rsi, rsi                    ; 注意：浮点实参 init 已在 xmm0 中，同时也是返回值寄存器！
  4017a0: je     4017b6
  4017a2: mov    rax, rdi
  4017a5: lea    rdx, [rdi+rsi*8]            ; double 同为 8 字节，步长 *8
  4017a9: addsd  xmm0, QWORD PTR [rax]       ; 关键差异：SSE2 双精度标量浮点加法 addsd！
  4017ad: add    rax, 0x8                    ; 指针步进 8 字节
  4017b1: cmp    rax, rdx
  4017b4: jne    4017a9
  4017b6: ret

; =========================================================================
; 显式全特化：uint8_t safe_accumulate<uint8_t>(const uint8_t* rdi, size_t rsi, uint8_t dl)
; =========================================================================
0000000000401261 <_Z15safe_accumulateIhET_PKS0_mS0_>:
  401261: endbr64
  401265: movzx  eax, dl                     ; 零扩展 8 位初始值 dl -> eax
  401268: test   rsi, rsi
  40126b: je     40128b
  40126d: mov    rdx, rdi
  401270: add    rdi, rsi                    ; 步长为 1 字节，直接相加即可
  401273: movzx  ecx, BYTE PTR [rdx]         ; 读取单字节并零扩展
  401276: add    eax, ecx
  401278: mov    ecx, 0xff                   ; 特化独有逻辑：准备饱和上限 255
  40127d: cmp    eax, ecx
  40127f: cmova  eax, ecx                    ; 无符号大于 255 时条件传送截断为 0xFF
  401282: add    rdx, 0x1                    ; 指针步进 1 字节
  401286: cmp    rdx, rdi
  401289: jne    401273
  40128b: ret
```

观察上述 4 份汇编，你会发现 3 个极其宝贵的逆向规律：
1. **前 3 个普通实例在 `.text` 中紧挨着连续排布**（`0x40175b`、`0x401779`、`0x401799`），循环骨架完全一致，但类型实参 `T` 不仅决定了指令宽度（`DWORD` vs `QWORD`）和步长（`*4` vs `*8`），还**直接改变了函数调用约定（Calling Convention）**——在 System V AMD64 ABI 下，第 3 个参数 `init` 对整数走 `edx`/`rdx`，对 `double` 却改走 **`xmm0`**（Windows x64 下则是 `r8d`/`r8` vs `xmm2`）！
2. **显式全特化位于不同的代码区段位置**（`0x401261`，紧邻普通函数 `inspect_printable` 而非弱符号模板集群），且循环体内多出了 `cmp eax, 0xff; cmova eax, ecx` 这组饱和截断指令。
3. 实际大型 C++ 工程（例如加密库或序列化框架）非常喜欢对 `uint8_t`、`char*`、`std::string` 做显式特化，逆向时切忌以为“看懂主模板就等于看懂所有特化”，**必须单独检查关键类型特化的控制流是否藏有特殊逻辑（如安全边界检查或额外钩子）**。

### 3. 非类型模板参数（NTTP）在类模板汇编中的“魔术变身”

再来看 `FixedRingBuffer<uint32_t, 4>::push`（`0x4017b8`）与 `FixedRingBuffer<uint64_t, 8>::push`（`0x4017e8`）的反汇编对比：

```asm
; =========================================================================
; FixedRingBuffer<unsigned int, 4ul>::push(unsigned int)
; rdi = this, esi = val (32 位)
; =========================================================================
00000000004017b8 <_ZN15FixedRingBufferIjLm4EE4pushEj>:
  4017b8: endbr64
  4017bc: mov    rax, QWORD PTR [rdi+0x8]           ; 读取 this->count（偏移 +0x08）
  4017c0: mov    edx, 0x0                           ; 默认返回值 false
  4017c5: cmp    rax, 0x3                           ; 编译器把 count >= 4 化简为 count > 3！
  4017c9: ja     4017e5                             ; 若已满则直接返回 false
  4017cb: mov    rdx, rax                           ; rdx = count
  4017ce: add    rdx, QWORD PTR [rdi]               ; rdx = count + this->head（偏移 +0x00）
  4017d1: and    edx, 0x3                           ; 核心亮点：% 4 被强度削弱为按位与 & 3！
  4017d4: mov    DWORD PTR [rdi+rdx*4+0x10], esi    ; items[idx] = val（基址 +0x10，步长 4）
  4017d8: add    rax, 0x1                           ; ++count
  4017dc: mov    QWORD PTR [rdi+0x8], rax           ; 写回 this->count
  4017e0: mov    edx, 0x1                           ; 返回 true
  4017e5: mov    eax, edx
  4017e7: ret

; =========================================================================
; FixedRingBuffer<unsigned long, 8ul>::push(unsigned long)
; rdi = this, rsi = val (64 位)
; =========================================================================
00000000004017e8 <_ZN15FixedRingBufferImLm8EE4pushEm>:
  4017e8: endbr64
  4017ec: mov    rax, QWORD PTR [rdi+0x8]           ; 读取 this->count（偏移 +0x08）
  4017f0: mov    edx, 0x0
  4017f5: cmp    rax, 0x7                           ; 编译器把 count >= 8 化简为 count > 7！
  4017f9: ja     401816
  4017fb: mov    rdx, rax
  4017fe: add    rdx, QWORD PTR [rdi]               ; rdx = count + this->head
  401801: and    edx, 0x7                           ; 核心亮点：% 8 被强度削弱为按位与 & 7！
  401804: mov    QWORD PTR [rdi+rdx*8+0x10], rsi    ; items[idx] = val（基址 +0x10，步长 8）
  401809: add    rax, 0x1
  40180d: mov    QWORD PTR [rdi+0x8], rax
  401811: mov    edx, 0x1
  401816: mov    eax, edx
  401818: ret
```

请反复品味上面两段汇编带来的震撼细节：
- 源码里写的是取模运算 `% Capacity`，但由于 `Capacity` 是**编译期已知的 2 的幂常量（`4` 和 `8`）**，编译器根本没有生成昂贵的 `div` 指令，而是直接做**强度削弱（Strength Reduction）**，变成了单周期指令 `and edx, 0x3` 和 `and edx, 0x7`！
- 整个函数中**没有任何一条指令从对象内存里读取 `Capacity`**——因为 `Capacity` 根本不是类的成员变量！如果某天你在逆向一个环形缓冲区时发现“结构体里只有 `head`、`count` 和定长数组，却找不到 `capacity` 字段，而代码里到处硬编码着 `cmp rax, 0x3` 与 `and edx, 0x3`”，那就稳稳锁定了一个**带非类型模板参数（NTTP）的类模板**。

---

## 三、跨平台符号解谜：Itanium ABI vs MSVC 修饰与 Weak/COMDAT/ICF 机制

拿到带有符号表（或部分导出符号/RTTI）的二进制时，读懂模板名称修饰（Name Mangling）就像直接拿到了源码的 X 光片。

### 1. 实测符号表：`T`（强符号）、`W`（弱函数符号）与 `V`（弱数据符号）

运行 `nm -n basic_templates_lab` 和 `nm -n -C basic_templates_lab`（筛选本实验相关符号），可以看到编译器对不同模板实体的精确分类：

```text
地址               类型  修饰后符号名（Itanium C++ ABI）         还原后完整 C++ 签名
0000000000401261   T    _Z15safe_accumulateIhET_PKS0_mS0_       unsigned char safe_accumulate<unsigned char>(...)
000000000040175b   W    _Z15safe_accumulateIiET_PKS0_mS0_       int safe_accumulate<int>(int const*, unsigned long, int)
0000000000401779   W    _Z15safe_accumulateImET_PKS0_mS0_       unsigned long safe_accumulate<unsigned long>(...)
0000000000401799   W    _Z15safe_accumulateIdET_PKS0_mS0_       double safe_accumulate<double>(...)
00000000004017b8   W    _ZN15FixedRingBufferIjLm4EE4pushEj      FixedRingBuffer<unsigned int, 4ul>::push(unsigned int)
00000000004017e8   W    _ZN15FixedRingBufferImLm8EE4pushEm      FixedRingBuffer<unsigned long, 8ul>::push(unsigned long)
0000000000401850   W    _ZN10BoxedValueIiEC1Eji                 BoxedValue<int>::BoxedValue(unsigned int, int)
0000000000401862   W    _ZN10BoxedValueIdEC1Ejd                 BoxedValue<double>::BoxedValue(unsigned int, double)
00000000004021e8   V    _ZTV10BoxedValueIiE                     vtable for BoxedValue<int>
0000000000402218   V    _ZTV10BoxedValueIdE                     vtable for BoxedValue<double>
```

留意第一列符号类型的关键差异：
- **显式全特化是 `T`（全局强符号）**：因为 `template <> uint8_t safe_accumulate<uint8_t>(...)` 在 C++ 链接语义下等同于一个普通非模板函数，必须遵守单一定义规则（ODR）。
- **隐式模板实例化全部是 `W`（弱代码符号）或 `V`（弱对象符号，如虚表与 `typeinfo`）**：因为模板定义通常写在 `.h` 头文件里，如果 `a.cpp` 和 `b.cpp` 都用到了 `FixedRingBuffer<uint32_t, 4>::push`，两个 `.o` 目标文件都会各自生成一份实现。编译器通过 **COMDAT 折叠组（COMDAT Group）**把它们打包，链接器最终只保留一份而不会报 `multiple definition` 错误。

我们可以编译出 `.o` 目标文件并用 `readelf -g basic_templates_lab.o` 亲眼验证 COMDAT 组的存在：

```text
COMDAT group section [    3] `.group' [_ZNK10BoxedValueIdE12payload_sizeEv] contains 1 sections:
   [Index]    Name
   [   38]   .text._ZNK10BoxedValueIdE12payload_sizeEv

COMDAT group section [    4] `.group' [_ZNK10BoxedValueIiE12payload_sizeEv] contains 1 sections:
   [Index]    Name
   [   39]   .text._ZNK10BoxedValueIiE12payload_sizeEv
```

### 2. 逐字符拆解 Itanium ABI 与 Windows MSVC 模板修饰语法

#### (1) Linux / macOS / Android NDK（Itanium C++ ABI）

我们先拆解最经典、也最容易让人看晕的两个真实符号：

1. **函数模板 `_Z15safe_accumulateIiET_PKS0_mS0_`**
   - `_Z`：Itanium C++ 修饰前缀。
   - `15safe_accumulate`：长度为 15 的函数名 `safe_accumulate`（同时注册为替换表的第 0 项 **`S_`**）。
   - `IiE`：模板实参列表，以 **`I`** 开始、以 **`E`** 结束；中间的 `i` 表示内置类型 `int`（常见基础类型码：`h`=`unsigned char`、`i`=`int`、`j`=`unsigned int`、`l`=`long`、`m`=`unsigned long`、`f`=`float`、`d`=`double`、`b`=`bool`、`v`=`void`）。
   - **`T_`**（重点！）：与普通函数不同，**函数模板修饰名显式编码了返回类型**！`T_` 代表“第 1 个模板形参 `T`”（此处即 `int`），并且被登记为替换表第 1 项 **`S0_`**。
   - `PKS0_`：`P`（指针 `*`）+ `K`（`const`）+ `S0_`（复用替换表第 1 项 `T`），还原为 `int const*`。
   - `m`：第 2 个函数形参 `unsigned long`（`size_t`）。
   - `S0_`：第 3 个函数形参，再次复用替换表第 1 项 `int`。

2. **带 NTTP 的类模板成员函数 `_ZN15FixedRingBufferIjLm4EE4pushEj`**
   - `_Z` + `N ... E`：嵌套作用域（`Class::Method`）。
   - `15FixedRingBuffer`：类模板名称。
   - `I j Lm4E E`：模板实参列表：
     - `j` = `unsigned int`；
     - **`Lm4E`** = 非类型模板字面量参数（`L` 开始、`E` 结束），类型码 `m`（`unsigned long`），字面值 `4`（即 `4ul`）！
   - `4push`：成员函数名 `push`。
   - 尾部 `j`：形参列表 `(unsigned int)`。

#### (2) Windows（MSVC ABI）对照速查

在 Windows PE/DLL 逆向中，MSVC 使用一套截然不同但规律极强的语法（可使用 `undname.exe` 或 IDA/Ghidra 自动还原）：

| C++ 实体 | Linux Itanium ABI 修饰名 | Windows MSVC x64 ABI 对应形态 | 关键辨识标记 |
| :--- | :--- | :--- | :--- |
| 函数模板 `safe_accumulate<int>` | `_Z15safe_accumulateIiET_PKS0_mS0_` | `??$safe_accumulate@H@@YAHPEBH_KH@Z` | MSVC 用 **`??$`** 开头标识函数模板；`H`=`int` |
| 类模板成员 `FixedRingBuffer<unsigned int, 4>::push` | `_ZN15FixedRingBufferIjLm4EE4pushEj` | `?push@?$FixedRingBuffer@I$03@@QEAA_NI@Z` | MSVC 用 **`?$`** 标识类模板；`I`=`unsigned int`；**`$03`** 表示整数常量 `4`（见下述编码规则） |
| 多态模板虚表 `BoxedValue<int>` vtable | `_ZTV10BoxedValueIiE` | `??_7?$BoxedValue@H@@6B@` | `??_7` 表示 `vftable`，`?$BoxedValue@H@@` 为实例化类名 |

> **MSVC 非类型整数参数小贴士**：在 MSVC 修饰规则（参考 LLVM `MicrosoftDemangle.cpp` 的 `demangleNumber` 实现）中，`$0` 引入整数型非类型模板参数；当紧随其后的是单个数字字符 `'0'`–`'9'` 时，它实际代表 **`数字 + 1`**（即 `1` 到 `10`）！因此 **`$03` 代表常量 `4`**，`$07` 代表常量 `8`；而数值 `0` 或大于 `10` 的数则采用 `A`–`P` 的十六进制字母编码并以 `@` 结尾（如 `$0A@` 代表 `0`，`$0BA@` 代表 `16`）。逆向 Windows 二进制遇到 `$03` 时千万别直接当成 `3`！

### 3. 实测高阶陷阱：相同代码折叠（ICF）让不同类型“共用同一个函数”

刚才我们讲到，通常情况下模板会导致“一份源码变成多份机器码”。但在开启现代优化（例如 GCC 的 `-O2` 默认开启 **`-fipa-icf`**，或者 Windows 发行版常用的 MSVC **`/OPT:ICF`**、LLVM **`lld --icf=all`**）时，**反方向的怪现象也会发生**！

如果两个完全不同的结构体 `Alpha` 和 `Beta` 拥有相同的内存布局，通过同一个模板实例化出的机器码字节完全一模一样，编译器/链接器就会把它们**合并折叠到同一个内存地址**！

来看我们在 Ubuntu 24.04 / GCC 13.3.0 上使用 `-O2` 的实测验证：

```cpp
// 文件名：icf_demo.cpp
// 编译命令：g++ -O2 -fno-pie -no-pie icf_demo.cpp -o icf_demo
#include <cstdint>
#include <cstdio>

struct Alpha { uint64_t a; uint64_t b; };
struct Beta  { uint64_t x; uint64_t y; };

template <typename T>
static __attribute__((noinline))
uint64_t mix_struct(const T* p, uint64_t seed) {
    const uint64_t* raw = reinterpret_cast<const uint64_t*>(p);
    uint64_t h = seed ^ raw[0];
    h = (h * 0x9E3779B97F4A7C15ULL) ^ raw[1];
    return h ^ (h >> 30);
}

int main() {
    Alpha a{0x1111, 0x2222};
    Beta  b{0x3333, 0x4444};
    std::printf("%#lx %#lx\n", mix_struct(&a, 1), mix_struct(&b, 2));
    return 0;
}
```

用 `nm -C icf_demo | grep mix_struct` 和 `objdump` 查看结果：

```text
00000000004011e0 t unsigned long mix_struct<Beta>(Beta const*, unsigned long)
00000000004011e0 t unsigned long mix_struct<Alpha>(Alpha const*, unsigned long)
```

而在 `main` 的反汇编中，你会看到极其迷惑的画面——**传递 `Alpha*` 的调用竟然也跳进了标着 `mix_struct<Beta>` 的地址 `0x4011e0`**！

```asm
  401095: lea    rdi, [rsp+0x10]                     ; rdi = &b (Beta*)
  ...
  4010ab: call   4011e0 <_Z10mix_structI4BetaEmPKT_m> ; 传入 Beta*，调用 0x4011e0
  4010b0: mov    esi, 0x1
  4010b5: mov    rdi, rsp                            ; rdi = &a (Alpha*)
  4010b8: mov    rcx, rax
  4010bb: call   4011e0 <_Z10mix_structI4BetaEmPKT_m> ; 传入 Alpha*，同样调用 0x4011e0！
```

> [!WARNING]
> **常见坑点与避坑指南：现代 C++ 模板逆向三大高发误区**
> 1. **ICF（相同代码折叠）误导陷阱**：在分析 Windows Release 程序（默认开启 `/OPT:ICF`）或 GCC `-O2` 二进制时，经常看到 `std::vector<User*>::size()`、`std::vector<Packet*>::size()` 等多种不同类型指针容器的成员函数全部折叠到同一个地址。如果符号只保留了其中任意一个名字（例如 `vector<Packet*>::push_back`），**千万不要误以为调用方传入的对象一定是 `Packet*`**！一定要回到调用点追踪该对象的构造来源与字段读写语义。
> 2. **非类型模板参数（NTTP）“凭空消失”陷阱**：初学者在逆向 `std::array<T, N>` 或定长环形缓冲区时，常会在结构体里到处找“数组长度字段”而不得。记住：NTTP 是纯编译期常数，只存在于机器码的边界比较（`cmp rax, 0x3`）、掩码（`and edx, 0x3`）或对象总尺寸里，结构体内存中绝不会保存它。
> 3. **高优化级别下的“彻底内联蒸发”陷阱**：在 `-O2/-O3` 下，像 `std::unique_ptr::get()`、`std::vector::operator[]`、`std::min<T>` 这类简短模板函数几乎 100% 被内联进调用者，`.text` 中连一个函数符号或 `call` 指令都看不到。此时应放弃“找函数名”的思路，转向**识别对象内存访问模式**（例如连续 3 个指针的 `std::vector` 布局与扩容倍增特征）。

---

## 四、内存布局深潜与 GDB 动态验证：对齐偏移漂移与独立虚表

接下来我们把显微镜聚焦到实验程序中的两类类模板对象——`FixedRingBuffer<T, Capacity>` 与 `BoxedValue<T>`——先看构造函数与虚析构函数汇编，再用 GDB 逐字节验证内存布局。

### 1. 多态类模板构造函数与虚析构函数反汇编

对比 `BoxedValue<int>`（`0x401850`）与 `BoxedValue<double>`（`0x401862`）的构造函数及 `D0` 释放型虚析构函数：

```asm
; =========================================================================
; BoxedValue<int>::BoxedValue(unsigned int tag, int value)
; rdi = this, esi = tag, edx = value
; =========================================================================
0000000000401850 <_ZN10BoxedValueIiEC1Eji>:
  401850: endbr64
  401854: mov    QWORD PTR [rdi], 0x4021f8       ; 写入 BoxedValue<int> 专属 vptr！
  40185b: mov    DWORD PTR [rdi+0x8], esi        ; +0x08: tag (4 字节)
  40185e: mov    DWORD PTR [rdi+0xc], edx        ; +0x0C: value (4 字节，紧贴 tag，无填充！)
  401861: ret

; =========================================================================
; BoxedValue<double>::BoxedValue(unsigned int tag, double value)
; rdi = this, esi = tag, xmm0 = value
; =========================================================================
0000000000401862 <_ZN10BoxedValueIdEC1Ejd>:
  401862: endbr64
  401866: mov    QWORD PTR [rdi], 0x402228       ; 写入 BoxedValue<double> 专属 vptr！
  40186d: mov    DWORD PTR [rdi+0x8], esi        ; +0x08: tag (4 字节)
  401870: movsd  QWORD PTR [rdi+0x10], xmm0      ; +0x10: value (8 字节！+0x0C..+0x0F 为 4 字节对齐填充)
  401875: ret

; =========================================================================
; 各自独立的 D0 Deleting Destructor（借 C++14 Sized Deallocation 秒读 sizeof！）
; =========================================================================
00000000004015de <_ZN10BoxedValueIiED0Ev>:
  4015de: endbr64
  4015e2: sub    rsp, 0x8
  4015e6: mov    esi, 0x10                       ; sizeof(BoxedValue<int>) = 0x10 (16 字节)
  4015eb: call   401100 <_ZdlPvm@plt>            ; operator delete(this, 16)
  4015f0: add    rsp, 0x8
  4015f4: ret

00000000004015f6 <_ZN10BoxedValueIdED0Ev>:
  4015f6: endbr64
  4015fa: sub    rsp, 0x8
  4015fe: mov    esi, 0x18                       ; sizeof(BoxedValue<double>) = 0x18 (24 字节)
  401603: call   401100 <_ZdlPvm@plt>            ; operator delete(this, 24)
  401608: add    rsp, 0x8
  40160c: ret
```

**看清这个极易踩坑的细节**：虽然 `BoxedValue<T>` 的源码只有短短两行成员声明（`uint32_t tag; T value;`），但 `value` 的实际偏移量并不是固定的！
- 当 `T = int32_t`（`alignof(int32_t) == 4`）时，`value` 直接接在 `tag` 后面，位于 **`+0x0C`**，总大小 `16` 字节；
- 当 `T = double`（`alignof(double) == 8`）时，编译器必须在 `+0x0C..+0x0F` 插入 **4 字节对齐填充（Padding）**，把 `value` 推到 **`+0x10`**，总大小暴涨至 `24` 字节！

### 2. ASCII 内存布局与独立虚表全景图

```text
【对比 A：非类型模板参数类模板内存布局（Capacity 不占内存）】

FixedRingBuffer<uint32_t, 4> (sizeof = 32B = 0x20)      FixedRingBuffer<uint64_t, 8> (sizeof = 80B = 0x50)
+------+------------------------------------------+     +------+------------------------------------------+
| +0x00| head  (size_t, 8B) = 0x0000000000000000  |     | +0x00| head  (size_t, 8B) = 0x0000000000000000  |
+------+------------------------------------------+     +------+------------------------------------------+
| +0x08| count (size_t, 8B) = 0x0000000000000002  |     | +0x08| count (size_t, 8B) = 0x0000000000000002  |
+------+--------------------+---------------------+     +------+------------------------------------------+
| +0x10| items[0] (4B)      | items[1] (4B)       |     | +0x10| items[0] (8B) = 0xaaaaaaaabbbbbbbb       |
|      | 0x11111111         | 0x22222222          |     +------+------------------------------------------+
+------+--------------------+---------------------+     | +0x18| items[1] (8B) = 0xccccccccdddddddd       |
| +0x18| items[2] = 0       | items[3] = 0        |     +------+------------------------------------------+
+------+--------------------+---------------------+     | +0x20| items[2] .. items[7] (6 * 8B = 48B 零值)  |
  注：Capacity=4 仅存在于机器码 cmp 0x3 / and 0x3       +------+------------------------------------------+
                                                          注：Capacity=8 仅存在于机器码 cmp 0x7 / and 0x7

===========================================================================================================

【对比 B：多态类模板对齐偏移漂移 + 各自独立虚表（.rodata）】

BoxedValue<int32_t> (sizeof = 16B = 0x10)               .rodata: _ZTV10BoxedValueIiE (0x4021e8)
+------+------------------------------------------+     +------+----------------------------------------------+
| +0x00| vptr = 0x4021f8 -------------------------+---->| -0x10| offset_to_top = 0                            |
+------+--------------------+---------------------+     | -0x08| rtti_ptr      = 0x4021a0 (BoxedValue<int>) |
| +0x08| tag = 0x0000aa01   | value = 42 (0x2a)   |     | +0x00| [0] print_summary -> 0x40160e                |
|      | (4B, +0x08..+0x0B) | (4B, +0x0C..+0x0F)  |     | +0x08| [1] payload_size  -> 0x401554 (ret 4)        |
+------+--------------------+---------------------+     | +0x10| [2] ~BoxedValue D1/D2 -> 0x40153e            |
                                                        | +0x18| [3] ~BoxedValue D0    -> 0x4015de (del 16)   |
                                                        +------+----------------------------------------------+

BoxedValue<double> (sizeof = 24B = 0x18)                .rodata: _ZTV10BoxedValueIdE (0x402218)
+------+------------------------------------------+     +------+----------------------------------------------+
| +0x00| vptr = 0x402228 -------------------------+---->| -0x10| offset_to_top = 0                            |
+------+--------------------+---------------------+     | -0x08| rtti_ptr      = 0x4021d0 (BoxedValue<dbl>) |
| +0x08| tag = 0x0000bb02   | [4B Padding 填充区] |     | +0x00| [0] print_summary -> 0x40155e                |
+------+--------------------+---------------------+     | +0x08| [1] payload_size  -> 0x40154a (ret 8)        |
| +0x10| value = 3.14159 (IEEE 754: 0x400921f9...) |     | +0x10| [2] ~BoxedValue D1/D2 -> 0x401544            |
+------+------------------------------------------+     | +0x18| [3] ~BoxedValue D0    -> 0x4015f6 (del 24)   |
                                                        +------+----------------------------------------------+
```

### 3. GDB 实测内存转储与虚表交叉印证

我们在 `inspect_printable(&box_i32)` 处（此时所有对象均已构造并写入测试数据）下断点，使用 GDB 批处理命令检查真实内存：

```bash
gdb -batch \
  -ex "b basic_templates_lab.cpp:137" \
  -ex "run" \
  -ex "printf \"=== buf_u32 (sizeof=%zu) ===\n\", sizeof(buf_u32)" \
  -ex "x/4gx &buf_u32" \
  -ex "printf \"=== buf_u64 (sizeof=%zu) ===\n\", sizeof(buf_u64)" \
  -ex "x/6gx &buf_u64" \
  -ex "printf \"=== box_i32 (sizeof=%zu) ===\n\", sizeof(box_i32)" \
  -ex "x/2gx &box_i32" \
  -ex "x/6ga 0x4021e8" \
  -ex "printf \"=== box_f64 (sizeof=%zu) ===\n\", sizeof(box_f64)" \
  -ex "x/3gx &box_f64" \
  -ex "x/6ga 0x402218" \
  ./basic_templates_lab
```

真实 GDB 输出（逐字节与上面的 ASCII 布局图完全严丝合缝）：

```text
Breakpoint 1, main () at basic_templates_lab.cpp:137
137	    inspect_printable(&box_i32);
=== buf_u32 (sizeof=32) ===
0x7fffffffd420:	0x0000000000000000	0x0000000000000002
0x7fffffffd430:	0x2222222211111111	0x0000000000000000
=== buf_u64 (sizeof=80) ===
0x7fffffffd440:	0x0000000000000000	0x0000000000000002
0x7fffffffd450:	0xaaaaaaaabbbbbbbb	0xccccccccdddddddd
0x7fffffffd460:	0x0000000000000000	0x0000000000000000
=== box_i32 (sizeof=16) ===
0x7fffffffd3a0:	0x00000000004021f8	0x0000002a0000aa01
0x4021e8 <_ZTV10BoxedValueIiE>:	0x0	0x4021a0 <_ZTI10BoxedValueIiE>
0x4021f8 <_ZTV10BoxedValueIiE+16>:	0x40160e <_ZNK10BoxedValueIiE13print_summaryEv>	0x401554 <_ZNK10BoxedValueIiE12payload_sizeEv>
0x402208 <_ZTV10BoxedValueIiE+32>:	0x40153e <_ZN10BoxedValueIiED2Ev>	0x4015de <_ZN10BoxedValueIiED0Ev>
=== box_f64 (sizeof=24) ===
0x7fffffffd3b0:	0x0000000000402228	0x000000000000bb02
0x7fffffffd3c0:	0x400921f9f01b866e
0x402218 <_ZTV10BoxedValueIdE>:	0x0	0x4021d0 <_ZTI10BoxedValueIdE>
0x402228 <_ZTV10BoxedValueIdE+16>:	0x40155e <_ZNK10BoxedValueIdE13print_summaryEv>	0x40154a <_ZNK10BoxedValueIdE12payload_sizeEv>
0x402238 <_ZTV10BoxedValueIdE+32>:	0x401544 <_ZN10BoxedValueIdED2Ev>	0x4015f6 <_ZN10BoxedValueIdED0Ev>
```

请留意小端序（Little-Endian）下的两处绝佳细节：
- `box_i32 + 0x08` 读出的 8 字节是 `0x0000002a0000aa01`：低 32 位是 `tag = 0x0000aa01`，高 32 位紧接着就是 `value = 0x0000002a`（十进制 `42`）。
- `box_f64 + 0x08` 读出的 8 字节是 `0x000000000000bb02`：低 32 位是 `tag = 0x0000bb02`，高 32 位是被编译器跳过的 4 字节对齐填充；真正的 `double` 值 `3.14159`（IEEE 754 双精度编码 `0x400921f9f01b866e`）整齐地落在 8 字节对齐的 `+0x10` 处！

---

## 五、实战方法论：无符号模板识别、常见 STL 容器指纹与 IDA/Ghidra 重构

真实的商业软件、固件或安全分析样本绝大多数都经过了 `strip`（彻底剥离符号表）。下面我们把 `basic_templates_lab` 剥离全部符号，演示资深逆向工程师在“盲视状态”下依然精准还原 C++ 模板的四步实战法。

### 1. 无符号二进制实测：哪些模板线索永远删不掉？

执行 `strip --strip-all` 剥离所有调试与符号表信息后，我们仍能通过两个维度的硬证据把模板实例扒得一干二净：

```bash
cp basic_templates_lab basic_templates_stripped
strip --strip-all basic_templates_stripped

# 1. 检查 .rodata 中残存的 RTTI 类型名字符串（只要编译时未加 -fno-rtti，strip 不会删除它们！）
strings -t x basic_templates_stripped | grep -E "BoxedValue|IPrintable"
```

实测输出令人振奋——**即便被 `strip --strip-all` 剥了个精光，多态模板的 RTTI 字符串依然完好无损地躺在 `.rodata` 里**：

```text
   2170 10IPrintable
   2190 10BoxedValueIiE
   21c0 10BoxedValueIdE
```

只需顺手把字符串喂给 `c++filt -t`（`-t` 参数专门用于解码类型名），立刻完整复原类名与模板实参：

```bash
c++filt -t 10BoxedValueIiE 10BoxedValueIdE
# 输出：
# BoxedValue<int>
# BoxedValue<double>
```

而对于**不含虚函数、也没有 RTTI 的普通类模板**（如 `FixedRingBuffer`），在剥离后的反汇编中我们依然能一眼认出“双胞胎实例”：

```asm
; 无符号地址 0x4017b8 与 0x4017e8 —— 仅 3 处宽度/立即数差异，其余 10 条指令完全一致！
00000000004017b8 <.text+0x668>:
  ...
  4017c5: cmp    rax, 0x3                         ; <-- NTTP 容量边界：4 - 1
  ...
  4017d1: and    edx, 0x3                         ; <-- 模 4 掩码
  4017d4: mov    DWORD PTR [rdi+rdx*4+0x10], esi  ; <-- 4 字节元素，步长 4，基址 +0x10
  ...
00000000004017e8:
  ...
  4017f5: cmp    rax, 0x7                         ; <-- NTTP 容量边界：8 - 1
  ...
  401801: and    edx, 0x7                         ; <-- 模 8 掩码
  401804: mov    QWORD PTR [rdi+rdx*8+0x10], rsi  ; <-- 8 字节元素，步长 8，基址 +0x10
```

> [!TIP]
> **逆向视角衔接：无符号二进制中 4 大经典 STL 模板容器的“秒认指纹”**
> 实际项目中 80% 的模板逆向工作都是在跟标准库（STL）打交道。记熟下表 4 个最高频 STL 类模板在 64 位平台下的内存布局，能让你在 Hex-Rays / Ghidra 伪代码里瞬间跳出底层指针迷宫（GCC libstdc++ 尺寸已在 Ubuntu 24.04 / GCC 13.3.0 本地 `sizeof` 实测验证）：
>
> | STL 类模板 | 64 位 `sizeof`（GCC libstdc++ / MSVC） | 内存布局核心指纹 | 反汇编一眼识别特征 |
> | :--- | :---: | :--- | :--- |
> | **`std::vector<T>`** | **24B** / **24B** | `[+0x00] begin`, `[+0x08] end`, `[+0x10] cap_end`（经典三指针） | 元素个数计算为 `(end - begin) / sizeof(T)`（常伴随算术右移 `sar rax, 2/3`）；扩容触发 `operator new` 且新容量呈 2 倍（GCC）或 1.5 倍（MSVC）增长 |
> | **`std::string`** | **32B** / **32B**（Clang libc++ 为 24B） | **GCC libstdc++**：`[+0x00] data_ptr`, `[+0x08] len`, `[+0x10] union { char sso_buf[16]; size_t cap; }`；**MSVC**：`[+0x00] union { char buf[16]; char* ptr; }`, `[+0x10] len`, `[+0x18] cap` | **SSO 短字符串优化特征**：GCC 中构造函数会把 `[this]` 指向 `this + 0x10`（释放时比较 `data_ptr != this + 0x10` 才 `delete`）；MSVC 中则比较 `cap >= 16`（`0x10`）决定解引用指针还是读本地数组 |
> | **`std::unique_ptr<T>`** | **8B** / **8B** | `[+0x00] T* raw_ptr`（零额外开销，与裸指针布局一致） | 析构或异常展开路径（`.eh_frame`）里对单指针判空后直接调 `operator delete` |
> | **`std::shared_ptr<T>`** | **16B** / **16B** | `[+0x00] T* obj_ptr`, `[+0x08] ControlBlock* ctrl` | 拷贝构造与析构时对控制块内的引用计数执行原子加减（x86-64 下典型指令 **`lock add DWORD PTR [rax+0x8], 1`** 或 **`lock xadd`**） |

### 2. 在 IDA Pro / Ghidra 中为模板实例建立规范 C 结构体

无论是 IDA Pro 的 **Local Types（`Shift+F1` → `Ins`）** 还是 Ghidra 的 **Data Type Manager（`File → Parse C Source`）**，底层的类型解析器都基于 C 语法——**标识符里不能直接包含 `<`、`>`、`,` 等 C++ 模板字符**。

因此，在逆向工程实践中，为不同模板实例建模的标准做法是：**采用 `<类名>_<类型缩写>[_<NTTP常量>]` 的规范命名法，分别为每一个观察到的模板实例化定义独立的 C 结构体与虚表结构体**。下面是一份可直接导入 IDA Pro 或 Ghidra 的完整 C 头文件模板，精确对应本课的 4 个类模板实例：

```c
// 文件名：re3011_templates_types.h
// 用法：IDA Pro (Shift+F1 -> Insert) 或 Ghidra (File -> Parse C Source) 直接导入
#include <stdint.h>
#include <stddef.h>

// 1. FixedRingBuffer<uint32_t, 4> —— 总大小 0x20 (32 字节)
struct FixedRingBuffer_u32_4 {
    uint64_t head;       // +0x00
    uint64_t count;      // +0x08
    uint32_t items[4];   // +0x10 .. +0x1F (Capacity=4 不占额外字段)
};

// 2. FixedRingBuffer<uint64_t, 8> —— 总大小 0x50 (80 字节)
struct FixedRingBuffer_u64_8 {
    uint64_t head;       // +0x00
    uint64_t count;      // +0x08
    uint64_t items[8];   // +0x10 .. +0x4F
};

// 3. BoxedValue<int32_t> 及其独立虚表 —— 总大小 0x10 (16 字节，无填充)
struct BoxedValue_i32;

struct BoxedValue_i32_vtable {
    void     (*print_summary)(const struct BoxedValue_i32* self); // +0x00
    uint64_t (*payload_size)(const struct BoxedValue_i32* self);  // +0x08
    void     (*dtor_D1)(struct BoxedValue_i32* self);             // +0x10
    void     (*dtor_D0)(struct BoxedValue_i32* self);             // +0x18
};

struct BoxedValue_i32 {
    const struct BoxedValue_i32_vtable* vptr; // +0x00
    uint32_t tag;                             // +0x08
    int32_t  value;                           // +0x0C（紧邻 tag，无 padding）
};

// 4. BoxedValue<double> 及其独立虚表 —— 总大小 0x18 (24 字节，含 4B 对齐填充)
struct BoxedValue_f64;

struct BoxedValue_f64_vtable {
    void     (*print_summary)(const struct BoxedValue_f64* self); // +0x00
    uint64_t (*payload_size)(const struct BoxedValue_f64* self);  // +0x08
    void     (*dtor_D1)(struct BoxedValue_f64* self);             // +0x10
    void     (*dtor_D0)(struct BoxedValue_f64* self);             // +0x18
};

struct BoxedValue_f64 {
    const struct BoxedValue_f64_vtable* vptr; // +0x00
    uint32_t tag;                             // +0x08
    uint32_t _pad_0c;                         // +0x0C（显式标出 4 字节对齐填充！）
    double   value;                           // +0x10
};
```

在反编译器中选中函数首参数 `a1`（即 `this`），按 **`Y`（IDA Pro）** 或 **`Ctrl+L`（Ghidra）** 将其类型改为 `FixedRingBuffer_u32_4 *` 后，伪代码瞬间完成脱胎换骨般的蜕变：

```c
// 【重构前：原始反编译伪代码】
__int64 __fastcall sub_4017B8(__int64 a1, unsigned int a2) {
    unsigned __int64 v2 = *(_QWORD *)(a1 + 8);
    if (v2 > 3)
        return 0LL;
    *(_DWORD *)(a1 + 4LL * ((v2 + *(_QWORD *)a1) & 3) + 16) = a2;
    *(_QWORD *)(a1 + 8) = v2 + 1;
    return 1LL;
}

// 【重构后：套用 FixedRingBuffer_u32_4* 结构体后的伪代码】
bool __fastcall FixedRingBuffer_u32_4_push(FixedRingBuffer_u32_4 *this, uint32_t val) {
    uint64_t cur_count = this->count;
    if (cur_count > 3)
        return false;
    this->items[(cur_count + this->head) & 3] = val;
    this->count = cur_count + 1;
    return true;
}
```

> [!TIP]
> **逆向视角衔接：RE3011 全课程知识地图收官**
> 至此，你已经系统通关了 OpenSecurityTraining2《RE3011: 现代 C++ 二进制逆向》的全部 9 节课程！回头俯瞰整张现代 C++ 逆向拼图：
> - **第 1–3 课**：对象栈/堆创建、`this` 指针跨平台传参（`RCX`/`RDI`）、在 IDA 中定义基础类结构体；
> - **第 4–5 课**：单继承子对象内存排布、虚表（vtable）与动态派发机制；
> - **第 6–8 课**：多继承多 `vptr` 布局、次级基类偏移 `Δ`、`Non-virtual Thunk` 指针调整跳板与虚析构堆安全；
> - **第 9 课（本课）**：模板编译期单态化、NTTP 立即数化、对齐偏移漂移、跨平台符号修饰、ICF 折叠与 STL 容器指纹识别。
>
> 掌握这套完整的 C++ 二进制静态/动态还原能力后，面对动辄包含成百上千个模板类与复杂继承树的现代 C++ 目标程序，你将不再被伪代码里的偏移算术与虚表指针淹没；接下来你也可以顺畅迈入 [5.3.2 OST2 — RE3201: 符号执行与自动求解](../02-ost2-re3201-symbolic/README.md)，进一步借助 SMT 求解器（Z3）与 `angr` 自动化攻克复杂路径约束！

---

## 课后动手小练习

### 练习 1：手动解码跨平台模板名称修饰（Itanium ABI + Windows MSVC ABI）

你在分析一个跨平台数学计算引擎的 Linux `.so` 和 Windows `.dll` 时，分别发现了以下两个模板修饰符号：

1. **Linux Itanium ABI**：`_ZN6MatrixIdLm4ELm4EE3setEmmd`
2. **Windows MSVC x64 ABI**：`?push@?$FixedRingBuffer@I$03@@QEAA_NI@Z`

请在不借助命令行工具的情况下，逐段手动拆解这两个符号，写出它们对应的完整 C++ 类名、模板实参（区分类型参数与非类型整数常量）、成员函数名与参数列表，然后再用 `c++filt` 验证第 1 题的结果。

<details><summary>点击查看参考答案与解析</summary>

1. **Linux 符号 `_ZN6MatrixIdLm4ELm4EE3setEmmd` 逐段拆解**：
   - `_Z` + `N ... E`：嵌套名称空间/类作用域；
   - `6Matrix`：类模板名 `Matrix`（长度 6）；
   - `I d Lm4E Lm4E E`：模板实参列表：
     - `d` = `double`；
     - `Lm4E` = `unsigned long` 字面量 `4`（`4ul`）；
     - `Lm4E` = `unsigned long` 字面量 `4`（`4ul`）；
   - `3set`：成员函数名 `set`；
   - `mmd`：3 个函数参数依次为 `unsigned long`、`unsigned long`、`double`。
   - **完整还原**：`Matrix<double, 4ul, 4ul>::set(unsigned long, unsigned long, double)`（一个 4×4 双精度矩阵的元素设置方法，执行 `c++filt _ZN6MatrixIdLm4ELm4EE3setEmmd` 可完全印证）。

2. **Windows MSVC x64 符号 `?push@?$FixedRingBuffer@I$03@@QEAA_NI@Z` 逐段拆解**：
   - `?`：MSVC 修饰前缀；
   - `push@`：成员函数名 `push`；
   - `?$FixedRingBuffer@I$03@@`：类模板 `FixedRingBuffer`：
     - `I` = `unsigned int`；
     - **`$03`** = 非类型整型常量 **`4`**（记住 MSVC 单数字编码为 `数字 + 1`，`'3' - '0' + 1 = 4`，千万别误读成 `3`！）；
   - `QEAA`：`public`（`Q`）、64 位指针（`E`）、非 `const` 成员（`A`，若为 `const` 成员则为 `B` 即 `QEBA`）、`__cdecl`（`A`）；
   - `_N`：返回类型 `bool`；
   - `I`：第 1 个参数 `unsigned int`；
   - `@Z`：参数表结束。
   - **完整还原**：`public: bool __cdecl FixedRingBuffer<unsigned int, 4>::push(unsigned int)`。

</details>

### 练习 2：无符号汇编推理——从“双胞胎函数”反推类模板与对象大小

在某无符号 Linux x86-64（System V ABI）二进制中，你发现 `.text` 段紧邻的两个函数 `sub_401A00` 与 `sub_401A20` 拥有几乎完全一致的逻辑，且调用方在栈上初始化它们对应的对象时，都恰好对对象清零了 **`0x48`（72 字节）** 且未写入任何虚表指针：

```asm
; 函数 1：sub_401A00(rdi = this, rsi = index, edx = value)
sub_401A00:
    cmp    rsi, 0x10
    jae    .L_fail_1
    mov    DWORD PTR [rdi + rsi*4 + 0x8], edx
    mov    eax, 0x1
    ret
.L_fail_1:
    xor    eax, eax
    ret

; 函数 2：sub_401A20(rdi = this, rsi = index, xmm0 = value)
sub_401A20:
    cmp    rsi, 0x8
    jae    .L_fail_2
    movsd  QWORD PTR [rdi + rsi*8 + 0x8], xmm0
    mov    eax, 0x1
    ret
.L_fail_2:
    xor    eax, eax
    ret
```

请完整推理并回答：
1. 这两个函数最可能出自怎样的 C++ 类模板（写出类模板签名与核心成员数组推断）？
2. 两个实例分别对应的模板实参 `<T, N>` 是什么？
3. 为什么两个实例的元素类型与容量都不同，但对象总大小 `sizeof` 却恰好都是 `0x48`（72 字节）？偏移 `+0x00..+0x07` 最可能存放什么？

<details><summary>点击查看参考答案与解析</summary>

1. **原 C++ 类模板推断**：
   - 两个函数都以 `rdi` 为 `this`、以 `rsi` 为数组下标做越界检查（返回 `bool`：`1` 成功 / `0` 越界失败），再将值写入 `this + 0x8` 起始的定长内置数组，因此原模板结构极可能类似：
     ```cpp
     template <typename T, size_t N>
     class FixedSlotArray {
     public:
         uint64_t header; // +0x00（8 字节非虚头部成员，如 id/flags/count）
         T data[N];       // +0x08（容量 N 由非类型模板参数决定）

         bool set(size_t index, T value) {
             if (index >= N) return false;
             data[index] = value;
             return true;
         }
     };
     ```

2. **两个实例的具体模板实参 `<T, N>`**：
   - **`sub_401A00`**：越界阈值 `0x10`（十进制 `16`），写入指令 `mov DWORD PTR [rdi + rsi*4 + 0x8], edx`（步长 4 字节，通用寄存器传参） → 实参为 **`<int32_t, 16>`**（或 `<uint32_t, 16>`，仅靠赋值指令无法区分有/无符号，需结合比较或算术移位指令进一步确认）。
   - **`sub_401A20`**：越界阈值 `0x8`（十进制 `8`），写入指令 `movsd QWORD PTR [rdi + rsi*8 + 0x8], xmm0`（步长 8 字节，SSE2 双精度标量浮点传送，且浮点参数走 `xmm0`） → 实参为 **`<double, 8>`**。

3. **为什么 `sizeof` 均为 `0x48`（72 字节）及 `+0x00..+0x07` 含义**：
   - **算术校验**：
     - 实例 1：`8 (头部) + 16 × 4 = 8 + 64 = 72` 字节（`0x48`）；
     - 实例 2：`8 (头部) + 8 × 8 = 8 + 64 = 72` 字节（`0x48`）。
   - 因为调用方只是把整块 `0x48` 字节清零而没有向 `[rdi+0x00]` 写入 `.rodata` 虚表地址，可以排除多态 `vptr` 的可能，因此 `+0x00..+0x07` 存放的是一个 8 字节普通标量成员（或前 4 字节成员 + 4 字节对齐填充，具体需看读取 `[rdi+0x00]` 时的指令宽度）。

</details>

### 练习 3：动手对比 `-O1 -fno-inline` 与 `-O2` 下的模板内联与 ICF 折叠

请将本文的 `basic_templates_lab.cpp` 和 `icf_demo.cpp` 分别复制到 `/tmp` 目录：
1. 使用 `g++ -std=c++17 -O2 -fno-pie -no-pie /tmp/basic_templates_lab.cpp -o /tmp/lab_o2` 重新编译（**去掉 `-fno-inline`**），运行 `nm -C /tmp/lab_o2 | grep -E "safe_accumulate|FixedRingBuffer"`，观察还有多少模板函数符号残留在二进制中；
2. 编译 `icf_demo.cpp` 时分别对比 `-O2` 与 `-O2 -fno-ipa-icf` 两个版本，用 `nm -C` 验证 `mix_struct<Alpha>` 和 `mix_struct<Beta>` 的地址是否从“合并为同一地址”重新分离为两个独立地址（实验结束后请删除 `/tmp` 下的临时文件）。

<details><summary>点击查看参考答案与解析</summary>

1. **`-O2`（允许内联）下的变化**：
   - 在 `-O2` 下，由于 `arr_i32`、`arr_u64`、`arr_f64`、`arr_u8` 与 `buf_u32`/`buf_u64` 的输入数据全都是编译期常量，GCC 不仅会把 `safe_accumulate`、`FixedRingBuffer::push` 和 `FixedRingBuffer::get_at` **全部内联进 `main`**，甚至会进一步执行**常量折叠（Constant Folding）**，直接在 `main` 里把算好的结果 `65`、`0x600000000`、`255`、`0x22222222` 作为立即数传给 `printf`！
   - 此时运行 `nm -C /tmp/lab_o2 | grep -E "safe_accumulate|FixedRingBuffer"` 会发现 `FixedRingBuffer` 与普通 `safe_accumulate` 弱符号几乎全部消失，而带 `T` 强符号的显式特化 `safe_accumulate<uint8_t>` 因为具有外部链接可见性（可能被其他目标文件引用）依然会被编译器保留在 `.text` 中，尽管 `main` 已经不再调用它。
   - **逆向启示**：真实 Release 二进制中，短小模板函数往往直接融化在调用者里，只有体量较大、被多处跨函数调用、或作为虚函数挂载在 vtable 里的模板方法才会以独立函数形态留存。

2. **`-O2` vs `-O2 -fno-ipa-icf` 的对比验证**：
   - 默认 `-O2`：GCC 启用跨过程相同代码折叠（IPA-ICF），`nm -C` 显示 `mix_struct<Alpha>` 与 `mix_struct<Beta>` 指向**完全相同的地址**，反汇编中对 `Alpha` 的调用甚至会显示为 `Beta` 的符号名；
   - 加上 `-fno-ipa-icf`：折叠被禁用，两个模板实例重新获得**各自独立的函数地址**，各自保留一份字节完全一致的机器码。
   - 清理命令：`rm -f /tmp/basic_templates_lab.cpp /tmp/lab_o2 /tmp/icf_demo.cpp /tmp/icf_demo_o2 /tmp/icf_demo_noicf`。

</details>

<!-- NEXT_STEP_NAV_START -->
---

> ⬅️ 上一课：[多继承虚函数调用（下）：this 指针调整 Thunk、虚析构与 IDA/Ghidr…](./08-re3011-04-02-multiple-inheritance-virtual-call-2.md) ｜ 📖 [本课目录](./README.md) ｜ ➡️ 下一站：[推荐下一站](../02-ost2-re3201-symbolic/01-re3201-01-intro.md)

> [!TIP]
> **🧭 现代 C++ 二进制逆向完成！**
>
> - **推荐下一站**：[进入 **5.3.2 符号执行与自动化逆向（Z3 / angr 22 课）**](../02-ost2-re3201-symbolic/01-re3201-01-intro.md)
