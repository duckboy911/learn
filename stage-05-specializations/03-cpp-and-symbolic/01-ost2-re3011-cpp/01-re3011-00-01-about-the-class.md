# 课程导论：为什么现代 C++ 逆向与纯 C 截然不同（OST2 RE3011 — 00 01 About The Class）

> 📍 **当前位置**：[首页](../../../README.md) › [🧭 通关向导](../../../LEARNING-PATH.md) › [阶段 5](../../README.md) › [方向目录](../README.md) › [5.3.1 现代 C++ 二进制逆向（OST2 RE3011）](./README.md) › 第 1 / 9 课

> | 项目 | 内容 |
> | :--- | :--- |
> | **所属阶段** | [阶段 5：细分方向进阶（6 大方向全深度展开）](../../README.md) |
> | **所属课程** | [5.3.1 OST2 — RE3011: 现代 C++ 二进制逆向](./README.md)（第 1 / 9 课） |
> | **原视频 / 课程直达** | [YouTube: RE3011 00 01 About The Class](https://www.youtube.com/watch?v=I96uyb_cmCo&list=PLUFkSN0XLZ-nHQqoXhGE2IJ0ldDSxOpz3&index=1) ｜ [OST2 官方课程页](https://ost2.fyi/RE3011) |
> | **时长 / 章节范围** | 8:35（Module 00：课程导论、前置要求与学习路线） |
> | **前置知识** | C 语言结构体与指针、x86/x86-64 汇编阅读、常见函数调用约定、IDA Pro 或 Ghidra 基础静态反编译能力 |
> | **资料溯源与严谨度标注** | 基于本集原视频元数据（OpenSecurityTraining2 出品、Gal Zaban 主讲）与对应核心逆向技术原理编写，原样本逐帧细节与偏移请对照原视频；文中用于演示原理的 C / C++ 对照代码、符号修饰与反汇编输出均在本地 Linux x86-64（GCC 13.3 + GNU Binutils 2.42）下实测复现 |

## 本节学习目标

学完本课后，你将能够：

1. 清晰掌握 **OST2 RE3011（Reversing C++ Binaries）** 全套 9 节课的知识脉络，理解从“单个对象创建”到“多继承虚表与模板实例化”的递进式学习路线。
2. 从底层编译器实现出发，准确说出 C++ 二进制文件比纯 C 二进制文件更难逆向的 **五大核心原因**（隐式 `this` 指针、间接虚函数调用、名称修饰与符号膨胀、编译器隐式生成代码、模板与激进内联）。
3. 能够一眼区分 **Windows MSVC ABI（x86 `__thiscall` / x64）** 与 **Linux GCC/Clang Itanium C++ ABI（System V AMD64）** 在 `this` 指针传参、名称修饰规则、堆分配符号与 RTTI 结构上的核心差异。
4. 通过亲手编译并反汇编等价的纯 C 与 C++ 程序，用真实机器码验证 C++ 逆向的第一性原理：**非静态成员函数在汇编层面就是一个以 `this` 指针作为隐藏第一参数的普通 C 函数**。

## 核心英文术语对照表

| 英文术语 | 中文含义 | 本课核心理解 |
| :--- | :--- | :--- |
| **ABI (Application Binary Interface)** | 应用程序二进制接口 | 编译器在二进制层面约定的底层规范，决定调用约定、对象布局、虚表结构与符号修饰格式 |
| **Name Mangling / Demangling** | 名称修饰 / 名称还原 | 编译器将类名、命名空间与参数类型编码进符号名以支持重载；逆向工具通过还原（如 `c++filt`）恢复可读签名 |
| **`this` Pointer** | `this` 隐式对象指针 | 指向当前正在操作的 C++ 对象首地址的隐藏指针，由编译器自动作为非静态成员函数的第 1 个参数传入 |
| **`__thiscall` Calling Convention** | MSVC x86 成员函数调用约定 | Windows 32 位 MSVC 专用于非静态成员函数的调用约定，默认通过 `ECX` 寄存器传递 `this` 指针 |
| **Itanium C++ ABI** | Itanium C++ 二进制标准 | Linux / macOS 下 GCC 与 Clang 共同遵循的 C++ 底层 ABI 标准，x86-64 下通过 `RDI` 传递 `this` 指针 |
| **Constructor (`ctor`) / Destructor (`dtor`)** | 构造函数 / 析构函数 | 对象诞生时自动执行初始化、生命周期结束时自动执行清理的特殊成员函数，是识别类边界的关键锚点 |
| **Vtable (Virtual Function Table)** | 虚函数表 | 存储类所有虚函数地址的只读函数指针数组，支撑运行时多态，也会让静态调用图出现间接跳转 |
| **`vptr` (Virtual Table Pointer)** | 虚表指针 | 含有虚函数的对象内存首部（通常为偏移 `+0x00`）隐含的指针字段，在构造函数中被写入指向对应 `vtable` |
| **RTTI (Run-Time Type Information)** | 运行时类型信息 | 编译器生成的描述类名与继承关系的只读元数据，在未关闭 RTTI 的二进制中能直接暴露原始类名 |
| **Template Instantiation** | 模板实例化 | 编译器在编译期为每组具体模板类型参数（如 `std::vector<int>` 与 `std::vector<char>`）分别生成独立机器码的过程 |
| **Function Inlining** | 函数内联优化 | 编译器将短小成员函数（如 `getter`/`setter` 或简单构造）直接展开到调用点，导致原始函数边界在汇编中消失 |
| **Type Reconstruction** | 类型与结构体重建 | 逆向工程师在 IDA / Ghidra 中根据偏移访问规律手工或辅助还原类结构体与虚表的核心工作流 |

---

## 一、RE3011 课程全景地图与学习方法论

OpenSecurityTraining2（OST2）的 **RE3011: Reversing C++ Binaries** 由知名逆向工程师与漏洞研究员 **Gal Zaban**（也是知名 C++ 虚表辅助分析插件 *Virtuailor* 的作者）设计并主讲。当你完成前面的纯 C 逆向与反编译基础训练后，真正打开现实世界中的浏览器引擎（Chromium/V8）、游戏客户端、杀毒软件引擎、数据库或桌面大型应用时，迎面撞上的往往不是干净的 C 函数，而是动辄数万个类、层层继承与满屏间接调用的 **现代 C++ 二进制程序**。

RE3011 的教学思路非常克制且高效：**不急着丢给你一个百万行的大型商业软件，而是把 C++ 面向对象机制拆成 5 个递进积木块，从最简单的对象创建一路拆解到多继承虚函数派发与模板代码**。整套 9 节课的逻辑递进关系如下所示：

```mermaid
flowchart LR
    M0["第 1 课：课程导论与 C++ 逆向思维"] --> M1["第 2 课：对象创建（栈/堆/全局）"]
    M1 --> M2["第 3 课：在 IDA 中定义类结构体"]
    M2 --> M3["第 4-5 课：单继承与虚函数动态派发"]
    M3 --> M4["第 6-8 课：多继承布局与多虚表调整"]
    M4 --> M5["第 9 课：基础模板实例化识别"]
```

学习这门课最有效的方法论被称为 **“白盒编译对照法（Compile-and-Compare）”**：

1. **先写可控的最小 C++ 源码**：每次只引入一个语言特性（例如本课的成员函数重载、下一课的堆上 `new` 构造）。
2. **观察编译器产出的汇编指纹**：对比 `-O0`（保留完整结构）与 `-O2`（贴近真实发布程序），甚至对比 `strip` 前后发生了什么变化。
3. **建立逆向映射并在工具中重建抽象**：把汇编里冰冷的 `[rdi+0x10]`、`call qword ptr [rax+0x18]` 重新还原成人类能一眼读懂的 `pkt->timestamp` 和 `obj->process()`。

> [!TIP]
> **逆向视角衔接**：在真实安全审计与恶意样本分析中，C++ 逆向的终极目标并不是“逐条背诵每行汇编”，而是**尽快恢复类的数据结构边界（成员偏移 + 虚表布局）**。一旦你在 IDA Pro 或 Ghidra 中把核心类的结构体定义好，反编译伪代码会自动从满屏 `*(int *)(a1 + 16)` 瞬间变成清晰的 `session->state`，分析效率往往能提升 5 倍以上。

---

## 二、为什么 C++ 二进制比纯 C 更难逆向？（五大核心挑战）

很多初学者会问：“C++ 最终编译出来的也是 x86-64 或 ARM 机器码，为什么我会逆向 C 程序，一碰 C++ 就晕头转向？” 根本原因在于 **C++ 编译器在幕后做了大量“语法糖翻译”和“隐式代码注入”**。具体表现为以下五大挑战：

### 1. 隐式状态传递：`this` 指针改变参数槽位
在纯 C 源码中，函数需要操作什么结构体，参数列表写得清清楚楚（例如 `sensor_read(&s, 8)`）。但在 C++ 源码里，你写的是 `s.read(8)`，看起来只有 1 个参数 `8`。编译器会在底层悄悄把对象地址 `&s` 作为**隐藏的第 1 个参数（`this` 指针）**插进寄存器，导致原本的第 1 个显式参数顺延到第 2 个参数槽位。如果在反编译器里忘了把第一个参数标成类指针，整段伪代码都会显得莫名其妙。

### 2. 间接跳转迷雾：虚函数调用切断静态交叉引用
在纯 C 中，函数调用大多数是直接跳转（`call 0x401200`），反汇编器可以轻松画出完整的调用图（Call Graph）。而在 C++ 多态场景中，调用虚函数会被编译成类似 `mov rax, [rdi]; call qword ptr [rax+0x10]` 的**间接调用（Indirect Call）**。静态分析器如果不追踪对象在构造函数中写入的 `vtable` 地址，就无法知道这条 `call` 究竟跳向了哪个子类的实现，导致“交叉引用（Xrefs）”在这里突然中断。

### 3. 名称修饰（Name Mangling）与符号噪音
纯 C 不允许同名函数并存，因此链接器符号通常就是函数原名（如 `sensor_read`）。但 C++ 允许**函数重载（Overloading）**、**类作用域（Class Scope）**、**命名空间（Namespace）**和**模板参数**。为了让底层链接器区分 `Sensor::read()` 和 `Sensor::read(int)`，编译器必须把完整类型签名编码进符号名里，形成像 `_ZNK6Sensor4readEi`（GCC/Clang）或 `?read@Sensor@@QEBADH@Z`（MSVC）这样的“天书”。而在发布版二进制执行 `strip` 剥离符号后，这些名字还会彻底消失。

### 4. 编译器自动生成的“幽灵代码”
即便你在 C++ 源码中只写了短短 10 行代码，编译出的二进制里也可能多出大量你从未亲手编写的函数与数据表：
- 默认构造函数、拷贝/移动构造函数与析构函数；
- 全局对象的启动前初始化例程（Linux 下的 `.init_array` / `_GLOBAL__sub_I_*`，Windows 下的 `.CRT$XCU` / `_initterm`）；
- 局部 `static` 对象的线程安全锁（`__cxa_guard_acquire`）；
- C++ 异常处理展开表（Linux `.eh_frame` / `_Unwind_Resume`，Windows SEH / `__CxxFrameHandler`）。

### 5. 模板实例化与激进内联（Code Bloat & Inlining）
STL 容器（`std::string`、`std::vector`、`std::map`）与自定义模板会在编译期针对不同类型参数展开成多份高度相似但偏移略有不同的机器码；反过来，大量简短的构造函数、访问器（`get_id()`）和智能指针解引用在开启 `-O2` 优化后会被彻底内联进调用者内部，使得原本清晰的面向对象边界在二进制里“融化成一大块连续汇编”。

---

## 三、跨平台 ABI 速查：Windows MSVC 与 Linux GCC/Clang 的核心差异

在学习 OST2 RE3011 以及日后分析真实样本时，你一定会同时遇到 **Windows（MSVC 编译的 PE 文件）** 和 **Linux/macOS（GCC/Clang 编译的 ELF/Mach-O 文件）**。C++ 语言标准只规定了“语义应该怎么表现”，并没有统一规定“底层二进制必须长什么样”。因此，微软与类 Unix 阵营演化出了两套截然不同的 C++ ABI：

| 对比维度 | Windows MSVC（x86 32 位） | Windows MSVC（x64 64 位） | Linux GCC / Clang（x86-64 Itanium ABI） |
| :--- | :--- | :--- | :--- |
| **`this` 指针传参** | `ECX`（`__thiscall` 专用） | `RCX`（微软 x64 统一首参） | `RDI`（System V AMD64 统一首参） |
| **第 1 个显式参数** | 栈上 `[esp+4]` | `RDX` | `RSI` |
| **第 2 个显式参数** | 栈上 `[esp+8]` | `R8` | `RDX` |
| **堆分配符号 (`new`)** | `??2@YAPAXI@Z` | `??2@YAPEAX_K@Z` | `_Znwm`（`operator new(unsigned long)`） |
| **堆释放符号 (`delete`)** | `??3@YAXPAX@Z` | `??3@YAXPEAX@Z` 或带大小版本 | `_ZdlPv` / `_ZdlPvm`（C++14 带大小释放） |
| **名称修饰前缀** | 以 `?` 开头（如 `?foo@Bar@@...`） | 以 `?` 开头（编码含 64 位指针标记） | 以 `_Z` 开头（如 `_ZN3Bar3fooEv`） |
| **RTTI 关键线索** | `.rdata` 中的 `RTTI Complete Object Locator` 与 `.?AVClassName@@` | 同左（使用基于镜像基址的 32 位 RVA 偏移） | `.rodata`/`.data.rel.ro` 中的 `_ZTI*`（typeinfo）与 `_ZTS*`（类型名字符串） |
| **全局对象初始化表** | `.CRT$XCU` 节（由 `_initterm` 遍历） | `.CRT$XCU` 节（由 `_initterm` 遍历） | `.init_array` 节（由 `__libc_start_main` 前置例程遍历） |
| **构造/析构变体** | 单一构造函数体；虚析构常见标量/向量删除析构器 | 同左（`scalar deleting destructor`） | 区分 `C1`（完整对象构造）/ `C2`（基类子对象构造）与 `D1`/`D2`/`D0`（删除析构） |

> [!TIP]
> **逆向视角衔接（开局 30 秒定性法）**：当你把一个未知二进制拖入 IDA Pro 或 Ghidra 时，第一步只需检查导入表（Imports）与字符串窗口：
> - 看到 `MSVCP140.dll` / `VCRUNTIME140.dll` 或 `.?AV...@@` 字符串 → 立刻锁定 **Windows MSVC C++**，优先盯紧 `ECX`（32 位）或 `RCX`（64 位）里的 `this` 指针；
> - 看到 `libstdc++.so.6` / `libc++.so`、`_Znwm` 或 `__cxa_atexit` → 立刻锁定 **GCC / Clang Itanium C++ ABI**，优先盯紧 `RDI` 里的 `this` 指针。

---

## 四、动手实验：同一段逻辑在纯 C 与 C++ 下的二进制指纹对比

空谈理论不如亲眼看一眼编译器吐出的真实机器码。下面我们在 Linux x86-64 环境下（GCC 13.3）编写两份功能完全等价的小程序——纯 C 版的 `sensor_c.c` 和 C++ 版的 `sensor_cpp.cpp`，把它们编译出来，直接对比它们的符号表和反汇编指令。

### 步骤 1：准备等价的纯 C 与 C++ 测试源码

首先创建独立实验目录并编写纯 C 版本 `sensor_c.c`：

```c
// 文件名：sensor_c.c
#include <stdio.h>

// 定义一个包含两个 32 位整型的结构体，总大小 8 字节
struct Sensor {
    int id;     // 偏移 +0x00
    int value;  // 偏移 +0x04
};

// 显式传入结构体指针 s 作为第 1 个参数，完成初始化
void sensor_init(struct Sensor *s, int id, int val) {
    s->id = id;
    s->value = val;
}

// 显式传入结构体指针 s 与校准偏移量 offset
int sensor_read(const struct Sensor *s, int offset) {
    return s->value + offset;
}

int main(void) {
    struct Sensor s;
    sensor_init(&s, 101, 42);
    int res = sensor_read(&s, 8);
    printf("C Sensor[%d] = %d\n", s.id, res);
    return 0;
}
```

接着编写等价的 C++ 版本 `sensor_cpp.cpp`（刻意加入一对重载函数 `read()` 与 `read(int)` 以便观察名称修饰）：

```cpp
// 文件名：sensor_cpp.cpp
#include <cstdio>

class Sensor {
private:
    int id;     // 偏移 +0x00（与 C 结构体布局完全一致）
    int value;  // 偏移 +0x04

public:
    // 构造函数：替代 C 版本的 sensor_init
    Sensor(int id, int val) : id(id), value(val) {}

    // 重载版本 1：无显式参数，仅隐式接收 this 指针
    int read() const {
        return this->value;
    }

    // 重载版本 2：接收 1 个显式 int 参数，与 C 的 sensor_read 等价
    int read(int offset) const {
        return this->value + offset;
    }

    // 访问器方法
    int get_id() const {
        return this->id;
    }
};

int main() {
    Sensor s(101, 42);
    int raw = s.read();
    int calibrated = s.read(8);
    std::printf("C++ Sensor[%d] raw=%d calibrated=%d\n", s.get_id(), raw, calibrated);
    return 0;
}
```

### 步骤 2：编译、运行并提取符号表（观察 Name Mangling）

使用 `-O0` 关闭内联优化以便清晰观察每个函数的原始形态：

```bash
# 分别使用 gcc 与 g++ 编译为 x86-64 ELF 可执行文件
gcc -O0 sensor_c.c -o sensor_c
g++ -O0 sensor_cpp.cpp -o sensor_cpp

# 运行验证逻辑等价
./sensor_c
./sensor_cpp

# 对比纯 C 符号与 C++ 修饰符号
nm sensor_c | grep -E "sensor_|main"
nm sensor_cpp | grep -E "Sensor|main"

# 使用 c++filt 将 Itanium ABI 修饰符号还原为人类可读签名
c++filt _ZN6SensorC1Eii _ZNK6Sensor4readEv _ZNK6Sensor4readEi _ZNK6Sensor6get_idEv
```

本地实测输出如下：

```text
C Sensor[101] = 50
C++ Sensor[101] raw=42 calibrated=50

# nm sensor_c 输出：干净的原始 C 函数名
00000000000011ae T main
0000000000001169 T sensor_init
0000000000001191 T sensor_read

# nm sensor_cpp 输出：经过 Itanium C++ ABI 修饰的符号名
0000000000001169 T main
0000000000001204 W _ZN6SensorC1Eii
0000000000001204 W _ZN6SensorC2Eii
0000000000001242 W _ZNK6Sensor4readEi
000000000000122c W _ZNK6Sensor4readEv
0000000000001260 W _ZNK6Sensor6get_idEv

# c++filt 还原结果
Sensor::Sensor(int, int)
Sensor::read() const
Sensor::read(int) const
Sensor::get_id() const
```

请仔细拆解 `_ZNK6Sensor4readEi` 的编码规律，以后哪怕脱离工具也能肉眼看懂大部分 Linux C++ 符号：

```text
_Z  N  K  6Sensor  4read  E  i
│   │  │     │       │    │  └─ 参数列表：i = int（若为 v 则表示 void 无显式参数）
│   │  │     │       │    └──── 嵌套名称结束标记 (End of Nested Name)
│   │  │     │       └───────── 长度 4 的函数名 "read"
│   │  │     └───────────────── 长度 6 的类名 "Sensor"
│   │  └─────────────────────── const 成员函数限定符 (K = const)
│   └────────────────────────── 嵌套作用域开始标记 (Nested Name，表示类或命名空间内成员)
└────────────────────────────── Itanium C++ ABI 修饰前缀
```

细心的你还会发现一个有趣现象：`_ZN6SensorC1Eii` 和 `_ZN6SensorC2Eii` 竟然指向了**完全相同的地址 `0x1204`**！在 Itanium C++ ABI 中，`C1` 代表**完整对象构造函数（Complete Object Constructor）**，`C2` 代表**基类子对象构造函数（Base Object Constructor）**。因为 `Sensor` 目前还没有涉及虚继承，编译器直接让两个符号别名共享同一段机器码。

### 步骤 3：反汇编逐指令对比——揭穿 C++ 成员函数的底层真相

现在使用 `objdump -d -M intel` 同时反汇编纯 C 的 `sensor_read` 和 C++ 的 `Sensor::read(int) const`：

```bash
objdump -d -M intel sensor_c | awk '/<sensor_read>:/,/^$/'
objdump -d -M intel sensor_cpp | awk '/<_ZNK6Sensor4readEi>:/,/^$/'
```

本地实测反汇编结果如下（请逐字节对比左右两侧的机器码与指令）：

```nasm
; ================= 纯 C 版本：sensor_read(const struct Sensor *s, int offset) =================
0000000000001191 <sensor_read>:
    1191: f3 0f 1e fa             endbr64                    ; Intel CET 间接跳转着陆点指令
    1195: 55                      push   rbp                 ; 保存调用者栈帧基址
    1196: 48 89 e5                mov    rbp, rsp            ; 建立当前栈帧
    1199: 48 89 7d f8             mov    QWORD PTR [rbp-0x8], rdi  ; 第 1 参 rdi -> 指针 s
    119d: 89 75 f4                mov    DWORD PTR [rbp-0xc], esi  ; 第 2 参 esi -> 参数 offset
    11a0: 48 8b 45 f8             mov    rax, QWORD PTR [rbp-0x8]  ; 取出 s
    11a4: 8b 50 04                mov    edx, DWORD PTR [rax+0x4]  ; 读取 s->value（偏移 +0x04）
    11a7: 8b 45 f4                mov    eax, DWORD PTR [rbp-0xc]  ; 取出 offset
    11aa: 01 d0                   add    eax, edx                  ; 返回值 eax = offset + s->value
    11ac: 5d                      pop    rbp
    11ad: c3                      ret

; ================= C++ 版本：Sensor::read(int offset) const =================
0000000000001242 <_ZNK6Sensor4readEi>:
    1242: f3 0f 1e fa             endbr64                    ; 完全相同的机器码字节序列！
    1246: 55                      push   rbp
    1247: 48 89 e5                mov    rbp, rsp
    124a: 48 89 7d f8             mov    QWORD PTR [rbp-0x8], rdi  ; 隐藏第 1 参 rdi -> this 指针！
    124e: 89 75 f4                mov    DWORD PTR [rbp-0xc], esi  ; 显式第 1 参 esi -> 参数 offset！
    1251: 48 8b 45 f8             mov    rax, QWORD PTR [rbp-0x8]  ; 取出 this 指针
    1255: 8b 50 04                mov    edx, DWORD PTR [rax+0x4]  ; 读取 this->value（偏移 +0x04）
    1258: 8b 45 f4                mov    eax, DWORD PTR [rbp-0xc]  ; 取出 offset
    125b: 01 d0                   add    eax, edx                  ; 返回值 eax = offset + this->value
    125d: 5d                      pop    rbp
    125e: c3                      ret
```

这两段函数的机器码**一字不差、逐字节完全一致**！再看一眼 `sensor_cpp` 中 `main()` 调用 `s.read(8)` 时的汇编片段：

```nasm
    11a9: 48 8d 45 f0             lea    rax, [rbp-0x10]     ; 取得栈上对象 s 的首地址 (&s)
    11ad: be 08 00 00 00          mov    esi, 0x8            ; 第 2 参数 esi = 8 (offset)
    11b2: 48 89 c7                mov    rdi, rax            ; 第 1 参数 rdi = &s (隐藏的 this 指针)
    11b5: e8 88 00 00 00          call   1242 <_ZNK6Sensor4readEi>
```

用一张 ASCII 映射图把今天最核心的“去魅”认知刻进脑子里：

```text
  C++ 源码视角（面向对象语法糖）          编译器降维后的底层等价 C 调用（x86-64 System V）
  ─────────────────────────────          ──────────────────────────────────────────────
  Sensor s(101, 42);             ====>   Sensor_ctor( /* rdi = */ &s, /* esi = */ 101, /* edx = */ 42 );
  int raw = s.read();            ====>   Sensor_read_v( /* rdi = */ &s );
  int cal = s.read(8);           ====>   Sensor_read_i( /* rdi = */ &s, /* esi = */ 8 );

  对象 s 在内存中的真实布局（8 字节，与纯 C 结构体完全一致，不包含任何成员函数代码）：
  +0x00 ┌─────────────────┐
        │   id   (4B int) │  <-- &s (this 指针指向此处)
  +0x04 ├─────────────────┤
        │ value  (4B int) │  <-- [this + 0x04]
  +0x08 └─────────────────┘
```

**结论非常震撼也很安心**：C++ 的 `class`、`private`/`public` 访问修饰符、成员函数绑定语法，在编译通过后绝大多数都会“蒸发”——`private` 只是编译期的语法检查，运行时内存中没有任何硬件锁阻止代码读取 `[this+0x04]`；成员函数代码也**绝不存放在对象内存里**，而是安静地待在 `.text` 代码段中，靠 `this` 指针动态绑定到不同对象实例上。

> [!WARNING]
> **常见坑点与避坑指南**：
> 1. **不要把“有符号”当成常态**：上面实验之所以能看到 `_ZNK6Sensor4readEi`，是因为我们还没有运行 `strip`。一旦恶意样本或闭源商业软件执行了 `strip`（Linux）或不附带 `.pdb`（Windows），所有类成员函数名都会退化为 `sub_1242`。此时必须依靠 **内存分配大小、偏移访问模式、`this` 指针在函数间的传递链条** 来逆向推理类的边界。
> 2. **切勿混淆 32 位与 64 位 Windows 调用约定**：很多老教材一提 C++ 逆向就只说“`this` 指针在 `ECX` 里”。请牢记：这仅适用于 **Windows 32 位 MSVC (`__thiscall`)**！在 Windows 64 位下它是 `RCX`，而在 Linux/macOS x86-64 下它是 `RDI`，在 ARM64（AArch64）下则是 `X0`。
> 3. **成员函数声明为 `static` 时没有 `this` 指针**：如果类内某个函数是 `static int helper(int x)`，编译器不会为它传入隐式 `this` 指针，它的调用约定与普通全局 C 函数完全相同，参数 `x` 直接放在第 1 个参数槽位中。

---

## 五、搭建你的 RE3011 本地逆向实验环境（工具清单）

为了顺畅跟完后续 8 节课的实操与复现，建议你提前准备好以下免费工具组合：

| 工具类别 | 推荐免费工具 | 在 RE3011 中的核心用途 |
| :--- | :--- | :--- |
| **静态反汇编 / 反编译** | **IDA Free** 或 **Ghidra** | 查看反汇编控制流、使用结构体窗口（`Local Types` / `Structures`）手工重建 C++ 类与虚表（第 3 课起核心使用） |
| **本地编译器（Linux）** | `g++` / `clang++`（Ubuntu/WSL2） | 亲手编译可控 C++ 示例，对比 `-O0` 与 `-O2`、单继承与多继承的真实汇编产物 |
| **二进制侦察工具** | `objdump`、`nm`、`c++filt`、`readelf`、`gdb` | 命令行快速查看修饰符号、`.init_array`、`.rodata` 虚表及运行时内存转储 |
| **跨编译器在线对照** | **Compiler Explorer**（`godbolt.org`） | 无需安装 Windows 虚拟机即可实时并排对比 MSVC x86/x64 与 GCC/Clang 的汇编输出差异 |

> [!TIP]
> **逆向视角衔接（高效双屏对照技巧）**：由于 OST2 RE3011 原视频大量使用 IDA 演示分析技巧，而你在日常分析中既可能遇到 Windows PE 也可能遇到 Linux ELF，强烈建议在学习每一课新特性时，把同一段 20 行 C++ 代码同时贴到 `godbolt.org` 中切换 `x86-64 gcc` 与 `x64 msvc` 两个编译窗口观察。只需对比三次，你就能形成跨平台的 C++ 汇编直觉。

---

## 课后动手小练习

### 练习 1：手动解码 Itanium C++ ABI 修饰符号
在不运行 `c++filt` 的情况下，先根据本课学到的规则手动还原以下 3 个 GCC 修饰符号的原始 C++ 函数签名，再在终端使用 `c++filt` 验证你的答案：
1. `_ZN7Network6Socket4sendEPKcm`
2. `_ZNK7Network6Socket7is_openEv`
3. `_ZN7Network6SocketD1Ev`

<details><summary>点击查看参考答案与解析</summary>

1. `_ZN7Network6Socket4sendEPKcm` → **`Network::Socket::send(char const*, unsigned long)`**
   - `_ZN`：嵌套名称开始；`7Network` + `6Socket` + `4send`：`Network::Socket::send`；`E`：名称结束；`PKc`：`P`（指针）+ `K`（const）+ `c`（char），即 `const char*`；`m`：`unsigned long`（64 位 Linux 下的 `size_t`）。
2. `_ZNK7Network6Socket7is_openEv` → **`Network::Socket::is_open() const`**
   - `_ZNK` 中的 `K` 表示这是一个 `const` 成员函数；结尾的 `v` 表示无显式参数（`void`）。
3. `_ZN7Network6SocketD1Ev` → **`Network::Socket::~Socket()`**
   - `D1` 是 Itanium C++ ABI 中**完整对象析构函数（Complete Object Destructor）**的专用编码（对应构造函数的 `C1`）。

可在 Linux 终端执行以下命令一键验证：

```bash
c++filt _ZN7Network6Socket4sendEPKcm _ZNK7Network6Socket7is_openEv _ZN7Network6SocketD1Ev
```

</details>

### 练习 2：验证 `static` 成员函数与非静态成员函数的汇编差异
修改本课的 `sensor_cpp.cpp`，在 `class Sensor` 中新增一个静态成员函数：

```cpp
static int add_bias(int raw, int bias) {
    return raw + bias;
}
```

并在 `main()` 中调用 `Sensor::add_bias(raw, 5)`。用 `g++ -O0` 编译后，使用 `objdump -d -M intel` 查看 `add_bias` 的汇编代码，观察参数 `raw` 和 `bias` 分别位于哪两个寄存器中，并解释为什么与 `Sensor::read(int)` 不同。

<details><summary>点击查看参考答案与解析</summary>

1. **寄存器分布对比**：
   - 在非静态成员函数 `Sensor::read(int offset)` 中，`rdi` 被隐藏的 `this` 指针占用，因此第 1 个显式参数 `offset` 落在 `esi`。
   - 在静态成员函数 `Sensor::add_bias(int raw, int bias)` 中，由于静态成员函数**不绑定到任何具体对象实例**，编译器**不会**传递隐式 `this` 指针。因此在 Linux x86-64 System V ABI 下，`raw` 直接位于第 1 参数寄存器 **`edi`**，`bias` 位于第 2 参数寄存器 **`esi`**。
2. **逆向实战意义**：当你在一个剥离符号的二进制中看到某个被多次调用的辅助函数，如果调用前没有把对象基址装入 `rdi`（Linux）或 `rcx`/`ecx`（Windows），或者函数体内完全没有对首参进行解引用偏移访问，它很可能是一个 `static` 成员函数或独立自由函数（Free Function）。

</details>

### 练习 3：跨平台调用约定推理题
假设你在逆向一个 **Windows 32 位 MSVC 编译** 的无符号 DLL 时，在 IDA 中看到如下汇编片段：

```nasm
push    10h
push    4
lea     ecx, [ebp-24h]
call    sub_100024A0
```

请推断：
1. `sub_100024A0` 大概率是什么类型的函数？
2. 哪个地址代表当前正在操作的 C++ 对象首地址（`this` 指针）？
3. 该函数接收了几个显式参数？分别对应什么数值？

<details><summary>点击查看参考答案与解析</summary>

1. **函数类型**：这是非常典型的 Windows 32 位 MSVC **`__thiscall` 非静态成员函数调用**（甚至很可能是某个栈对象的构造函数或成员方法）。
2. **`this` 指针**：`lea ecx, [ebp-24h]` 把当前函数栈帧中 `[ebp-24h]` 的地址装入了 `ECX`，因此栈地址 `ebp-0x24` 就是这个 C++ 局部对象的起始地址。
3. **显式参数数量与顺序**：在 `__thiscall` 中，除 `this` 通过 `ECX` 传递外，其余显式参数按**从右向左（Right-to-Left）**压栈。因为 `push 10h` 先压栈、`push 4` 后压栈，所以该函数共有 **2 个显式参数**：第 1 个显式参数为 `4`，第 2 个显式参数为 `0x10`（十进制 `16`），还原为 C++ 源码形态大致为 `obj.func(4, 0x10)` 或构造函数 `MyClass obj(4, 0x10)`。

</details>

<!-- NEXT_STEP_NAV_START -->
---

> ⬅️ 上一课：本课起点（[查看通关向导](../../../LEARNING-PATH.md)） ｜ 📖 [本课目录](./README.md) ｜ ➡️ 下一课：[对象创建深度拆解：栈、堆与全局对象的内存布局与构造机理](./02-re3011-01-01-objects-creation.md)
