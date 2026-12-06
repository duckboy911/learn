# 逆向分析 C++ 二进制程序入门（2013 Day2 P8: Intro to REing Software - Analyzing C++）

> 📍 **当前位置**：[首页](../../README.md) › [🧭 通关向导](../../LEARNING-PATH.md) › [阶段 4](../README.md) › [4.4 经典软件逆向方法论（OST 2013）](./README.md) › 第 23 / 24 课

> | 项目 | 内容 |
> | :--- | :--- |
> | **所属阶段** | [阶段 4：系统化静态/动态分析 + Windows PE/x64dbg 过渡 + 刷题通关](../README.md) |
> | **所属课程** | [4.4 OST — Intro Reverse Engineering Software](./README.md)（第 23 / 24 课） |
> | **原视频 / 课程直达链接** | [2013 Day2 P8: Intro to REing Software - Analyzing C++](https://www.youtube.com/watch?v=cVFq7U6lBls&list=PLUFkSN0XLZ-nXcDG89jS9iqKBnNHmz7Qw&index=23)（YouTube · OpenSecurityTraining2，12:15） |
> | **时长 / 章节范围** | 12:15（Day 2 第 8 讲：从纯 C 逆向过渡到 C++ 面向对象二进制分析） |
> | **前置知识** | C 语言结构体与函数指针、x86 / x86-64 调用约定、栈与堆内存模型、第 1–22 课静态反汇编与动态调试基础 |
> | **资料溯源与严谨度标注** | 基于本集原视频元数据与对应核心逆向技术原理编写，原样本逐帧细节与偏移请对照原视频；本文采用本地自编译教学程序 `cpp_re_demo.cpp`（Ubuntu 24.04，GCC/G++ 13.3 + GDB 15.0 实测）完整复现 `this` 指针、符号修饰、构造继承覆写与虚函数表分发流程，并对照还原 32 位 MSVC `__thiscall` 经典视角 |

> [!NOTE]
> **架构与工具演进提示**：OpenSecurityTraining 2013 原课基于 **32 位 x86**（`EAX/ECX/ESP/EBP`、`cdecl`/`stdcall`/`__thiscall`）与经典 Windows 32 位工具（IDA Pro、WinDbg）演示 C++ 二进制特征。本教材在忠实还原原课核心方法论的同时，补充现代 **64 位 x86-64**（Linux System V ABI 与 Windows x64 ABI）及 **Ghidra / GDB** 实操对照视角，方便你无缝衔接后续 [阶段 5 · OST2 RE3011 现代 C++ 二进制逆向](../../stage-05-specializations/03-cpp-and-symbolic/01-ost2-re3011-cpp/README.md)。

## 本节学习目标

1. 理解 **C++ 面向对象特性**（类、对象、`this` 指针、封装、继承、多态）在编译为机器码后的真实内存与指令形态，破除“C++ 汇编不可读”的畏惧感。
2. 掌握跨平台成员函数调用约定的核心规律，能够一眼识别 **32 位 MSVC `__thiscall`（`ECX` 传 `this`）**、**Windows x64（`RCX` 传 `this`）**与 **Linux System V x86-64（`RDI` 传 `this`）**。
3. 学会使用 `c++filt` 及反编译器解读 **Name Mangling（符号修饰）**，并掌握在去符号（stripped）二进制中利用 **RTTI（运行时类型信息）** 还原类名的实用技巧。
4. 能够通过追踪 **构造函数（Constructor）** 中的 `vptr` 写入与覆写序列，静态定位 **虚函数表（`vtable`）** 并结合动态调试解析多态间接调用（`call rdx` / `call [eax+offset]`）。

## 核心英文术语对照表

| 英文术语 | 中文含义 | 本课核心理解 |
| :--- | :--- | :--- |
| **Class / Object** | 类 / 对象 | 源码层的封装蓝图；编译后退化为一段连续的成员变量内存（类似 C `struct`）加可选的 `vptr` |
| **`this` Pointer** | `this` 指针 | 编译器隐式传给非静态成员函数的第 0 个隐藏参数，指向当前被操作的对象首地址 |
| **`__thiscall`** | MSVC 32 位成员调用约定 | Windows 32 位 C++ 经典约定：通过 `ECX` 传递 `this`，其余参数压栈并由被调方清理栈 |
| **Name Mangling** | 符号修饰（名字改编） | 编译器为支持重载、命名空间与类作用域而将类型签名编码进底层符号名的机制 |
| **Demangling** | 符号反修饰（还原） | 使用 `c++filt`、`undname` 或 IDA/Ghidra 自动将修饰名还原为可读 C++ 函数原型 |
| **Constructor (`ctor`)** | 构造函数 | 对象创建时自动调用的初始化函数，逆向中最核心特征是向对象首部写入 `vptr` |
| **Destructor (`dtor`)** | 析构函数 | 对象销毁时调用的清理函数；带虚析构的类在 Itanium ABI 中常见 `D1`（完整析构）与 `D0`（析构并释放内存） |
| **Virtual Function** | 虚函数 | 支持运行时多态的成员函数，编译后不直接硬编码调用地址，而是经由虚表间接跳转 |
| **`vptr` (Virtual Table Pointer)** | 虚表指针 | 存放在多态对象内存头部（通常偏移 `+0x00`）的隐藏指针，指向所属类的 `vtable` |
| **`vtable` (Virtual Method Table)** | 虚函数表 | 存放在只读数据段（`.rodata` / `.data.rel.ro` / `.rdata`）的函数指针数组，记录该类所有虚函数入口 |
| **Dynamic Dispatch** | 动态分发 | 运行时经由 `对象 -> vptr -> vtable[index] -> 目标函数` 的两级解引用完成多态调用 |
| **RTTI (Run-Time Type Information)** | 运行时类型信息 | 编译器为支持 `dynamic_cast` / `typeid` 生成的元数据，常附带原始类名字符串，是逆向分析的线索富矿 |

## 一、为什么 C++ 二进制比纯 C 更难读？

在前面 22 课的 Binary Bomb 实战中，我们分析的都是纯 C 程序：函数名直白、结构体透明、绝大多数 `call` 指令都是静态固定的直接调用。然而，一旦进入真实商业软件、游戏客户端或现代恶意样本，你会频繁遭遇 **C++ 编译产物**。

从逆向工程师的视角看，CPU 本身并不懂什么“类”“继承”或“多态”——**所有 C++ 高级语法最终都会被编译器翻译成普通寄存器操作、结构体偏移寻址与间接函数调用**。之所以 C++ 看起来比 C 晦涩许多，主要源于四大编译落差：

1. **隐式参数与隐式调用激增**：源码里写 `obj->compute(x)` 看似只传了一个参数，汇编里却多出隐藏的 `this` 指针；源码里只是退出一个作用域，汇编里却凭空冒出一连串析构函数调用与异常处理清理块（Exception Unwind）。
2. **符号名变得冗长难辨**：为支持函数重载与模板，编译器把类名、命名空间、参数类型甚至 `const` 修饰都编码进了符号名（Name Mangling），例如 `_ZNK12RotateEngine7computeEj`。
3. **静态控制流图在多态处“断链”**：虚函数调用会编译成 `call rdx` 或 `call DWORD PTR [eax+0x8]` 这样的**间接调用（Indirect Call）**。静态反汇编器只看这条指令时无法得知寄存器里究竟装着哪个子类的函数地址，导致交叉引用（XREF）中断。
4. **模板与标准库（STL）引发的代码膨胀与内联**：一个简单的 `std::string` 或 `std::vector` 往往展开成几十上百条高度优化的内联指令，掩盖了真正的核心业务逻辑。

> [!TIP]
> **逆向视角衔接**：逆向 C++ 并不需要你把每一行 STL 内部实现都读完。成熟分析者的核心策略是**“先建类结构，再拆虚表，跳过已知库”**——只要识别出对象大小（看 `operator new` 的参数）、锁定构造函数里的 `vptr` 赋值并还原出 `vtable`，原本支离破碎的间接调用网就会瞬间串连成清晰的面向对象蓝图。

## 二、`this` 指针、对象内存布局与跨平台调用约定

### 1. 对象在内存里到底长什么样？

如果没有虚函数，一个 C++ 类的对象在内存布局上与普通 C 语言 `struct` **几乎完全等价**——成员函数并不存放在每个对象实例里，而是像普通 C 函数一样只存放在代码段（`.text`）中一份；区分“当前在操作哪一个对象”的唯一凭证，就是编译器偷偷传进去的 **`this` 指针**。

一旦类定义了至少一个虚函数（或继承自包含虚函数的基类），编译器就会在对象内存的最前端（通常为偏移 `+0x00`）插入一个隐藏字段——**虚表指针 `vptr`**。以一个 64 位单继承多态对象为例，其与纯 C 结构体的内存布局对比如下：

```text
【无虚函数的纯 C struct / 非多态类】            【带虚函数的 64 位单继承派生类 RotateEngine】
对象首地址 (this)                               对象首地址 (this = 0x4172b0)
+-------+-----------------------------+        +-------+---------------------------------------+
| +0x00 | uint32_t seed_   (4 bytes)  |        | +0x00 | void* vptr = 0x402058 (8 bytes)       | --> 指向 RotateEngine 的 vtable
| +0x04 | uint32_t shift_  (4 bytes)  |        | +0x08 | uint32_t seed_  = 0x13572468 (4 bytes)| <-- 基类 CheckEngine 成员
+-------+-----------------------------+        | +0x0c | uint32_t shift_ = 0x00000005 (4 bytes)| <-- 派生类 RotateEngine 成员
总大小: 8 字节 (无隐藏指针)                      +-------+---------------------------------------+
                                               总大小: 16 字节 (0x10，对应 operator new(0x10))
```

### 2. 三大平台 `this` 指针调用约定速查

OST 2013 原课重点强调了 Windows 32 位 MSVC 的 `__thiscall` 约定：**只要在 32 位 Windows 汇编中频繁看到某个函数未初始化 `ECX` 就直接读写 `[ECX+offset]`，或者调用前先 `lea ecx, [ebp-0x10]` 再 `call sub_xxxx`，几乎可以断定这是一个 C++ 成员函数调用**。进入现代 64 位时代后，各平台约定有所变化，但规律依然清晰：

| 编译平台与 ABI | `this` 指针存放位置 | 显式参数传递方式 | 栈清理方 | 典型反汇编特征 |
| :--- | :--- | :--- | :--- | :--- |
| **Windows 32 位 MSVC (`__thiscall`)**（OST 原课） | **`ECX`** | 全部从右向左压栈（`push`） | 被调函数（`ret N`） | `mov ecx, esi` 后紧跟 `call sub_401200` |
| **Linux 32 位 GCC (`cdecl`)** | 栈上第一个参数 `[esp+4]` | 紧随 `this` 之后依次压栈 | 调用方（`add esp, N`） | `push arg1; push obj; call func` |
| **Windows 64 位 MSVC (x64 ABI)** | **`RCX`**（第 1 整数寄存器） | 显式参数顺延至 `RDX, R8, R9` + 栈 | 调用方（含 32 字节 Shadow Space） | `mov rcx, rbx; mov edx, 5; call func` |
| **Linux / macOS 64 位 GCC/Clang (System V)** | **`RDI`**（第 1 整数寄存器） | 显式参数顺延至 `RSI, RDX, RCX, R8, R9` | 调用方 | `mov rdi, rbx; mov esi, 0x13572468; call func` |

## 三、虚函数表（`vtable`）与多态动态分发全景

当程序通过基类指针 `CheckEngine* eng` 调用虚函数 `eng->compute(value)` 时，编译器并不知道 `eng` 实际指向基类 `CheckEngine` 还是派生类 `RotateEngine`，因此会生成一段标准的**两级解引用（Double Dereference）**代码：

1. **第一级解引用**：从对象首地址 `[this]` 读出 `vptr`（虚函数表入口地址）；
2. **第二级解引用**：按虚函数在类中的声明顺序加上固定槽位偏移（64 位每项占 8 字节，32 位每项占 4 字节），读出真正的目标函数地址；
3. **间接跳转**：将 `this` 放回 `RDI`（或 `ECX`/`RCX`），执行 `call <寄存器>` 完成多态分发。

下面的流程图完整刻画了从堆上对象到最终执行派生类重写函数的运行时寻址链路：

```mermaid
flowchart LR
    OBJ["堆上对象实例 (this = 0x4172b0)"] --> VPTR["偏移 +0x00: vptr = 0x402058"]
    VPTR --> VT["只读段 RotateEngine vtable (0x402058)"]
    VT --> S0["槽位 +0x00: ~RotateEngine() D1"]
    VT --> S1["槽位 +0x08: ~RotateEngine() D0 (deleting)"]
    VT --> S2["槽位 +0x10: RotateEngine::compute()"]
    VT --> S3["槽位 +0x18: RotateEngine::engine_name()"]
    VT --> RTTI["负偏移 -0x08: RTTI typeinfo 指针 (0x4020a8)"]
    RTTI --> NAME["typeinfo name 字符串: 12RotateEngine"]
```

注意，上图右下方分支还画出了一个极易被初学者忽略的细节：**在 Itanium C++ ABI（GCC / Clang）中，`vptr` 指向的并非整个 `_ZTV` 符号的起始字节，而是 `_ZTV + 16`（跳过前 2 个 8 字节元信息槽位）！** 位于 `vptr - 0x08` 处的指针正好指向该类的 **RTTI `typeinfo` 对象**，而 `vptr - 0x10` 则是多重继承用的 `offset-to-top`。在 Windows MSVC 中同理，`vtable[-1]` 指向 `RTTICompleteObjectLocator` 结构。

## 四、可复现动手实验：从源码到汇编与 GDB 虚表解剖

为了让你把上述抽象概念彻底落到真实字节与寄存器上，下面我们在 Linux 下编写并编译一个最小化、无害的面向对象校验引擎示例 `cpp_re_demo.cpp`，亲眼观察符号修饰、继承构造、`vptr` 覆写、虚函数间接调用以及去符号后的 RTTI 残留。

### 1. 实验源码（`cpp_re_demo.cpp`）

```cpp
#include <cstdio>
#include <cstdint>

// 基类：定义统一接口与公共成员 seed_
class CheckEngine {
protected:
    uint32_t seed_;                           // 位于对象偏移 +0x08（紧随 8 字节 vptr 之后）

public:
    explicit CheckEngine(uint32_t seed) : seed_(seed) {}
    virtual ~CheckEngine() = default;         // 虚析构函数：确保 delete 基类指针时正确释放派生类

    // 虚函数 1：默认按位异或计算（vtable 槽位 +0x10）
    virtual uint32_t compute(uint32_t input) const {
        return input ^ seed_;
    }

    // 虚函数 2：返回引擎名称（vtable 槽位 +0x18）
    virtual const char* engine_name() const {
        return "BaseXorEngine";
    }

    // 非虚成员函数：编译为直接调用，不进入 vtable
    uint32_t get_seed() const {
        return seed_;
    }
};

// 派生类：继承 CheckEngine 并新增成员 shift_，重写两个虚函数
class RotateEngine : public CheckEngine {
private:
    uint32_t shift_;                          // 位于对象偏移 +0x0c（紧随基类 seed_ 之后）

public:
    RotateEngine(uint32_t seed, uint32_t shift)
        : CheckEngine(seed), shift_(shift) {} // 先调基类构造，再覆写 vptr 并初始化 shift_

    uint32_t compute(uint32_t input) const override {
        uint32_t mixed = input ^ seed_;
        return (mixed << shift_) | (mixed >> (32 - shift_)); // 32 位循环左移
    }

    const char* engine_name() const override {
        return "RotateEngine";
    }
};

// 多态调用入口：形参是基类指针，编译期无法静态确定实际派生类
uint32_t evaluate(const CheckEngine* eng, uint32_t value) {
    std::printf("Engine=%s, seed=0x%x\n", eng->engine_name(), eng->get_seed());
    return eng->compute(value);
}

int main() {
    CheckEngine* obj = new RotateEngine(0x13572468u, 5u); // 堆上分配 0x10 字节对象
    uint32_t res = evaluate(obj, 0xCAFEBABEu);
    std::printf("Result=0x%08x\n", res);
    delete obj;                                           // 通过虚析构槽位 +0x08 间接释放
    return 0;
}
```

### 2. 编译、运行与符号反修饰（Name Demangling）

使用 `-O0 -fno-pie -no-pie -g` 关闭优化与 PIE 随机化，便于清晰对照固定地址（实际分析开启 PIE 的样本时原理完全相同，仅多一层基址偏移）：

```bash
# 编译教学样本并运行
g++ -O0 -fno-pie -no-pie -g cpp_re_demo.cpp -o cpp_re_demo
./cpp_re_demo

# 查看修饰后的原始 C++ 符号并借助 c++filt 还原
nm cpp_re_demo | grep -E "RotateEngine|evaluate"
c++filt _Z8evaluatePK11CheckEnginej _ZN12RotateEngineC1Ejj _ZNK12RotateEngine7computeEj _ZTV12RotateEngine _ZTI12RotateEngine
```

真实运行与符号还原输出（Ubuntu 24.04，GCC 13.3 实测）：

```text
Engine=RotateEngine, seed=0x13572468
Result=0x3533dadb

# c++filt 还原结果对照：
_Z8evaluatePK11CheckEnginej   -->  evaluate(CheckEngine const*, unsigned int)
_ZN12RotateEngineC1Ejj        -->  RotateEngine::RotateEngine(unsigned int, unsigned int)
_ZNK12RotateEngine7computeEj  -->  RotateEngine::compute(unsigned int) const
_ZTV12RotateEngine            -->  vtable for RotateEngine
_ZTI12RotateEngine            -->  typeinfo for RotateEngine
```

稍微拆解一下 Itanium ABI 的修饰规则，你甚至不用工具也能读个大概：
- `_Z` 是所有 C++ 修饰符号的固定前缀；
- `N ... E` 表示嵌套作用域（命名空间或类）；`12RotateEngine` 中数字 `12` 是类名的字符长度；
- `C1` / `C2` 表示构造函数，`D0` / `D1` / `D2` 表示析构函数，`K` 表示 `const` 成员函数；
- 末尾类型码：`j` = `unsigned int`，`i` = `int`，`v` = `void`，`PK` = `const` 指针（Pointer to Const）；
- `_ZTV` = 虚函数表（Vtable），`_ZTI` = 类型信息（Typeinfo），`_ZTS` = 类型名字符串（Typeinfo String）。

### 3. 反汇编解剖：`new` 分配、构造函数 `vptr` 覆写与虚表调用

使用 `objdump -d -M intel cpp_re_demo` 提取最关键的三段汇编，逐行加上逆向注释：

#### （1）`main` 中的对象创建（`new RotateEngine(...)`）

```nasm
00000000004011e5 <main>:
  4011f2:  mov    edi, 0x10                   ; 参数 1：向 operator new 申请 16 (0x10) 字节堆内存！
  4011f7:  call   401070 <_Znwm@plt>          ; _Znwm 即 operator new(unsigned long)，返回堆指针于 rax
  4011fc:  mov    rbx, rax                    ; 保存新分配的对象首地址 (this) 到 rbx
  4011ff:  mov    edx, 0x5                    ; 参数 3 (shift_) = 5
  401204:  mov    esi, 0x13572468             ; 参数 2 (seed_)  = 0x13572468
  401209:  mov    rdi, rbx                    ; 参数 1 (隐藏 this 指针) = 对象首地址 rbx
  40120c:  call   40131a <_ZN12RotateEngineC1Ejj> ; 调用 RotateEngine 构造函数
```

#### （2）继承构造中的经典指纹——`vptr` 先写基类、再覆写派生类

```nasm
000000000040131a <_ZN12RotateEngineC1Ejj>:
  401326:  mov    QWORD PTR [rbp-0x8], rdi    ; 保存 this 指针
  40132a:  mov    DWORD PTR [rbp-0xc], esi    ; 保存 seed_
  40132d:  mov    DWORD PTR [rbp-0x10], edx   ; 保存 shift_
  401330:  mov    rax, QWORD PTR [rbp-0x8]    ; 取出 this
  401334:  mov    edx, DWORD PTR [rbp-0xc]    ; 取出 seed_
  401337:  mov    esi, edx                    ; 参数 2 = seed_
  401339:  mov    rdi, rax                    ; 参数 1 = 同一个 this 指针
  40133c:  call   401260 <_ZN11CheckEngineC1Ej> ; [步骤 1] 先调基类构造！内部把 [this] 设为 0x402088 (CheckEngine vtable) 并写 [this+0x8]
  401341:  mov    edx, 0x402058               ; 关键特征：装载 RotateEngine 的 vtable 地址 (0x402058)
  401346:  mov    rax, QWORD PTR [rbp-0x8]    ; 取出 this
  40134a:  mov    QWORD PTR [rax], rdx        ; [步骤 2] 将派生类 vtable 覆写到 [this+0x00]，覆盖掉刚才的基类 vptr！
  40134d:  mov    rax, QWORD PTR [rbp-0x8]
  401351:  mov    edx, DWORD PTR [rbp-0x10]   ; 取出 shift_
  401354:  mov    DWORD PTR [rax+0xc], edx    ; [步骤 3] 写入派生类新增成员 [this+0x0c] = shift_
  401358:  leave
  401359:  ret
```

#### （3）`evaluate` 中的非虚直接调用 vs 虚函数动态分发对比

```nasm
0000000000401176 <_Z8evaluatePK11CheckEnginej>:
  ; --- [对照 A] 非虚成员函数 eng->get_seed()：直接静态 call ---
  40118a:  mov    rax, QWORD PTR [rbp-0x18]   ; rax = eng (this)
  40118e:  mov    rdi, rax                    ; 参数 1 (this) = eng
  401191:  call   4012b8 <_ZNK11CheckEngine8get_seedEv> ; 静态直接调用，不经由 vtable
  401196:  mov    ebx, eax                    ; 暂存 seed 返回值

  ; --- [对照 B] 虚函数 eng->engine_name()：两级解引用间接 call ---
  401198:  mov    rax, QWORD PTR [rbp-0x18]   ; rax = eng (this)
  40119c:  mov    rax, QWORD PTR [rax]        ; 第 1 级解引用：rax = *(eng) = vptr (0x402058)
  40119f:  add    rax, 0x18                   ; 定位 vtable 第 4 个槽位 (索引 3 * 8 = 0x18)
  4011a3:  mov    rdx, QWORD PTR [rax]        ; 第 2 级解引用：rdx = vtable[3] = 0x401388
  4011a6:  mov    rax, QWORD PTR [rbp-0x18]
  4011aa:  mov    rdi, rax                    ; 传入隐藏 this 指针
  4011ad:  call   rdx                         ; 间接调用！静态看只是 call rdx，动态才指向 RotateEngine::engine_name

  ; --- [对照 C] 虚函数 eng->compute(value)：带显式参数的动态分发 ---
  4011c3:  mov    rax, QWORD PTR [rbp-0x18]   ; rax = eng (this)
  4011c7:  mov    rax, QWORD PTR [rax]        ; 第 1 级解引用：rax = vptr (0x402058)
  4011ca:  add    rax, 0x10                   ; 定位 vtable 第 3 个槽位 (索引 2 * 8 = 0x10)
  4011ce:  mov    rcx, QWORD PTR [rax]        ; 第 2 级解引用：rcx = vtable[2] = 0x40135a
  4011d1:  mov    edx, DWORD PTR [rbp-0x1c]   ; 取出 value (0xcafebabe)
  4011d4:  mov    rax, QWORD PTR [rbp-0x18]
  4011d8:  mov    esi, edx                    ; 参数 2 (input) = value
  4011da:  mov    rdi, rax                    ; 参数 1 (this)  = eng
  4011dd:  call   rcx                         ; 间接调用 RotateEngine::compute(this, value)
```

### 4. GDB 动态验证虚表与去符号后的 RTTI 线索

在 GDB 中于 `evaluate` 入口下断，可以直接检视堆对象的原始十六进制字节与虚表内容：

```bash
gdb -batch -ex "b evaluate" -ex "run" -ex "info vtbl eng" \
    -ex "x/2gx eng" -ex "x/4gx *(void**)eng" ./cpp_re_demo
```

实测输出：

```text
Breakpoint 1, evaluate (eng=0x4172b0, value=3405691582) at cpp_re_demo.cpp:44
vtable for 'CheckEngine' @ 0x402058 (subobject @ 0x4172b0):
[0]: 0x40139c <RotateEngine::~RotateEngine()>
[1]: 0x4013c8 <RotateEngine::~RotateEngine()>
[2]: 0x40135a <RotateEngine::compute(unsigned int) const>
[3]: 0x401388 <RotateEngine::engine_name() const>

# 堆上对象 16 字节原始内容 (小端序)：
0x4172b0:  0x0000000000402058   0x0000000513572468
           ^~~~ vptr (+0x00)    ^~~~ shift_(+0x0c) | seed_(+0x08)

# vtable 自身 4 个虚函数槽位：
0x402058 <_ZTV12RotateEngine+16>:  0x000000000040139c  0x00000000004013c8
0x402068 <_ZTV12RotateEngine+32>:  0x000000000040135a  0x0000000000401388
```

那么，如果发布版本执行了 `strip` 删光所有符号表，这些类名是不是就彻底消失了呢？动手测试一下：

```bash
cp cpp_re_demo cpp_re_demo_stripped
strip cpp_re_demo_stripped
strings cpp_re_demo_stripped | grep -E "11CheckEngine|12RotateEngine"
```

实测输出：

```text
12RotateEngine
11CheckEngine
```

**即使被完全 `strip`，只要编译器未显式关闭 RTTI（如 `-fno-rtti` 或 MSVC `/GR-`），原始类名依然明晃晃地躺在只读数据段里！** 顺着字符串 `12RotateEngine` 的交叉引用往回追两步，就能精准定位到 `typeinfo` 和整张 `RotateEngine` 虚函数表。

> [!TIP]
> **Ghidra / IDA 实战还原技巧**：在 Ghidra 中分析去符号 C++ 程序时，可按以下四步恢复可读伪代码：
> 1. 先在 `Defined Strings` 中搜寻类似 `12ClassName`（GCC/Clang）或 `.?AVClassName@@`（MSVC）的 RTTI 字符串，顺藤摸瓜找到对应 `vtable`；
> 2. 在 Ghidra 的 `Data Type Manager` 中为每个类建立两个结构体：`RotateEngine`（第 0 字段为 `RotateEngine_vtable* vptr`，后接各成员字段）和 `RotateEngine_vtable`（每个字段定义为对应签名的函数指针）；
> 3. 将 `evaluate` 的第 1 个参数类型重定义为 `RotateEngine*`（或 `CheckEngine*`）；
> 4. 重新刷新反编译窗口，原本丑陋的 `(**(code **)(*param_1 + 0x10))(param_1, param_2)` 会立刻变成清晰可读的 `eng->vptr->compute(eng, value)`！

## 五、C++ 逆向实战避坑与安全防御视角

> [!WARNING]
> **常见坑点与安全机理警示**：
> 1. **切勿混淆“基类构造”与“派生类覆写”**：你在派生类构造函数中看到同一个 `[this]` 地址被连续写入两次不同的常量地址时，并不是程序 Bug，而是 C++ 标准的“先构造基类（写基类 `vptr`），再升级为派生类（覆写派生类 `vptr`）”流程；析构时则严格按相反顺序还原 `vptr`。
> 2. **警惕编译器内联与 `devirtualization`**：在 `-O2`/`-O3` 优化下，若编译器能在编译期确定对象的具体派生类型且调用点处于可内联作用域（例如使用局部栈对象，或通过 `static` / 内联函数操作刚构造的对象），往往会直接把虚函数调用优化成静态直接调用、内联算术指令甚至编译期常量折叠，导致 `vtable` 看似“没人调用”。
> 3. **多重继承与虚继承的 `this` 偏移调整**：当一个类继承自多个带虚函数的基类时，对象体内会出现多个 `vptr`，且虚表中可能出现 **Thunk 跳板函数**（先执行 `sub rdi, 0x10` 调整 `this` 指针再 `jmp` 到真实实现）。
> 4. **防御视角——为什么虚表指针成为内存安全重点防护对象？** 在软件安全课程与漏洞分析中，如果 C++ 程序存在**释放后重用（Use-After-Free, UAF）**或**类型混淆（Type Confusion）**漏洞，受损的堆内存可能篡改对象头部的 `vptr`，从而在后续虚函数间接调用时劫持控制流。现代编译器与操作系统为此引入了 **CFI（Control Flow Integrity，控制流完整性）**、MSVC **CFG（Control Flow Guard）**、Clang **`-fsanitize=cfi-vcall`** 以及 **ASLR / DEP (NX)** 等纵深缓解机制，在每次间接调用前校验目标地址是否属于合法的虚表白名单；安全开发者也应优先使用智能指针（`std::unique_ptr` / `std::shared_ptr`）取代裸 `new` / `delete`，从根源消除悬垂指针风险。

## 课后动手小练习

### 练习 1：手算符号反修饰与调用约定识别

你在反汇编一个未知 Linux x86-64 C++ 程序时看到以下三条信息：
1. 修饰符号名：`_ZN6Crypto9XorCipher7decryptEPhm`
2. 某函数开头的指令序列：
   ```nasm
   mov eax, DWORD PTR [rdi+0x8]
   xor eax, esi
   ret
   ```
3. Windows 32 位另一份样本中的调用序列：
   ```nasm
   lea  ecx, [ebp-0x20]
   push 0x10
   call sub_401500
   ```

请回答：
- (a) 试不用工具先手工推断 `_ZN6Crypto9XorCipher7decryptEPhm` 的大致 C++ 函数签名，再用 `c++filt` 验证。
- (b) 指令片段 2 中的 `rdi` 与 `esi` 分别扮演什么角色？偏移 `+0x8` 暗示该类最可能具有什么特征？
- (c) 指令片段 3 采用了哪种调用约定？对象分配在栈上还是堆上？

<details>
<summary>点击查看参考答案与解析</summary>

- **(a) 符号反修饰解析**：
  - `_ZN ... E`：嵌套作用域，依次为长度为 6 的 `Crypto`、长度为 9 的 `XorCipher`、长度为 7 的 `decrypt`。
  - 参数列表 `Phm`：`P` 表示指针、`h` 表示 `unsigned char`（即 `unsigned char*`），`m` 表示 `unsigned long`。
  - 还原结果：`Crypto::XorCipher::decrypt(unsigned char*, unsigned long)`。可在终端运行 `c++filt _ZN6Crypto9XorCipher7decryptEPhm` 验证一致。
- **(b) Linux x86-64 成员函数解析**：
  - 按 System V x86-64 ABI，`rdi` 是隐式传入的 `this` 指针，`esi` 是第 1 个显式 32 位整型参数。
  - 第一个业务成员从 `[rdi+0x8]` 而非 `[rdi+0x0]` 开始读取，强烈暗示偏移 `+0x00` 处占用了 8 字节的 `vptr`（即该类包含虚函数，是一个多态类；也可能是前 8 字节另有其他指针/64 位成员，需结合构造函数确认）。
- **(c) Windows 32 位片段解析**：
  - 通过 `ECX` 传递对象地址、通过 `push` 传递其余参数，这是典型的 32 位 MSVC **`__thiscall`** 调用约定。
  - 对象地址通过 `lea ecx, [ebp-0x20]` 取自当前函数的栈帧局部变量区，因此该对象是**分配在栈上（局部对象）**的，而不是通过 `operator new` 在堆上分配的。

</details>

### 练习 2：实战动手验证 `-fno-rtti` 与 `-O2` 优化对 C++ 二进制的影响

请将本课的 `cpp_re_demo.cpp` 复制到临时实验目录（如 `/tmp`），分别执行以下编译并对比反汇编差异（基于 Ubuntu 24.04 + GCC/G++ 13.3 工具链）：
1. `g++ -O0 -fno-rtti cpp_re_demo.cpp -o demo_nortti && strip demo_nortti`
2. `g++ -O2 -fno-pie -no-pie cpp_re_demo.cpp -o demo_o2`
3. **进阶对照**：先将源码中的 `evaluate` 改为 `static uint32_t evaluate(...)` 再以 `-O2 -fno-pie -no-pie` 编译为 `demo_o2_static`；随后再把 `main` 中的堆对象改为栈上局部对象 `RotateEngine obj(0x13572468u, 5u);`（传入 `&obj` 并移除 `delete obj;`）编译为 `demo_o2_stack`。

分别观察：
- `strings demo_nortti | grep -E "11CheckEngine|12RotateEngine"` 还能看到 RTTI 类名吗？
- 用 `objdump -d -M intel` 分别查看 `demo_o2` 中的 `main` 与 `evaluate`（`_Z8evaluatePK11CheckEnginej`）：`main` 中的 `call _Znwm@plt`、独立构造函数调用与虚析构间接调用发生了什么变化？`evaluate` 中原本的 `get_seed()`、`engine_name()` 与 `compute()` 间接调用（`-O0` 下为 `call rcx`）各自变成了什么指令？
- 对比 `demo_o2_static` 与 `demo_o2_stack` 的 `main` 反汇编，真正彻底的去虚化（Devirtualization）与常量折叠分别在什么条件下触发？

<details>
<summary>点击查看参考答案与解析</summary>

1. **开启 `-fno-rtti` 并 `strip` 后**：
   - `11CheckEngine` 与 `12RotateEngine` 这两条 RTTI 类型名字符串会从 `.rodata` 中**彻底消失**（注意：源码中硬编码的业务返回值字符串 `"BaseXorEngine"` 与 `"RotateEngine"` 仍会保留，因为它们属于程序逻辑常量而非 RTTI 元数据）。
   - 这说明当商业软件或样本显式禁用 RTTI 时，不能仅依赖 RTTI 字符串找类名，必须转而扫描只读数据段中“连续排列的合法代码段函数指针数组”来手动定位 `vtable`。
2. **默认非 `static` 的 `evaluate` 开启 `-O2`（`demo_o2`，GCC 13.3 实测）**：
   - **`main` 函数的真实变化**：
     - 独立构造函数调用 `_ZN12RotateEngineC1Ejj` **被彻底内联消除**，编译器直接在 `main` 中写回 `vptr`（`mov QWORD PTR [rax], 0x402090`），并把相邻的 4 字节 `seed_` 与 4 字节 `shift_` 合并成单条 8 字节写入（`mov QWORD PTR [rbx+0x8], rax`）。
     - 但 **`call _Znwm@plt`**（申请 `0x10` 字节堆内存）、对外部链接函数 **`call <_Z8evaluatePK11CheckEnginej>`** 的直接调用，以及 `delete obj` 对应的**虚析构间接调用 `call QWORD PTR [rax+0x8]`** 均**依然保留**！
   - **`evaluate` 函数的真实变化**：
     - 非虚成员 `get_seed()` 被直接内联为 `mov r12d, DWORD PTR [rdi+0x8]`；
     - `engine_name()` 仍保留间接虚调用 `call QWORD PTR [rax+0x18]`；
     - `return eng->compute(value)` 不再是 `-O0` 下的 `call rcx` + `ret`，而是被优化为**间接尾调用（Tail Call）**：取出 `vtable[2]`（`mov rax, QWORD PTR [rax+0x10]`）并恢复被调用者保存寄存器后直接 **`jmp rax`**！
3. **进阶对照：何时才触发真正的去虚化与常量折叠？**
   - **`demo_o2_static`（仅将 `evaluate` 改为 `static`）**：因为 `evaluate` 变为本翻译单元内部链接，GCC 将其完整内联进 `main` 并看穿 `obj` 的实际类型为 `RotateEngine`，此时 `engine_name()` 与 `compute()` 发生**去虚化并内联**——`compute()` 直接化作 `xor edx, 0xcafebabe` 与 `rol edx, cl` 两条指令！（不过堆分配 `_Znwm@plt` 与虚析构 `call QWORD PTR [rax+0x8]` 仍保留。）
   - **`demo_o2_stack`（`static evaluate` + 栈上局部对象 `RotateEngine obj(...)`）**：由于不再涉及堆分配与虚析构动态分发，GCC 将整个对象、构造函数、`vptr` 和位运算全部**常量折叠（Constant Folding）**，最终 `main` 中彻底消失一切类与虚表痕迹，只剩直接打印常量 `0x3533dadb`（`mov edx, 0x3533dadb`）的两次 `__printf_chk@plt` 调用！

</details>

### 练习 3：从虚表偏移反推虚函数调用目标

假设在分析一个 64 位 Linux C++ 程序时，你在静态分析中确认某对象的 `vtable`（`vptr` 指向的首地址）内容如下：
- `vtable + 0x00`: `0x401400`（`~Base()` D1）
- `vtable + 0x08`: `0x401440`（`~Base()` D0）
- `vtable + 0x10`: `0x401510`（`Derived::init()`）
- `vtable + 0x18`: `0x401580`（`Derived::verify(int)`）
- `vtable + 0x20`: `0x401620`（`Derived::report()`）

此时你在另一处函数里看到如下汇编片段：
```nasm
mov rax, QWORD PTR [rbx]
mov edi, 0x2a
mov rsi, rdi
mov rdi, rbx
call QWORD PTR [rax+0x18]
```
请问：这条间接调用实际执行的是哪一个函数？传入的显式参数值是多少？如果将它改写为等价的 32 位 Windows MSVC `__thiscall` 汇编，虚表偏移 `+0x18` 应变为多少（假设析构函数在 MSVC 虚表中仅占 1 个槽位）？

<details>
<summary>点击查看参考答案与解析</summary>

1. **实际调用函数与参数**：
   - `rbx` 存放对象指针 `this`，`mov rax, QWORD PTR [rbx]` 取出 `vptr`。
   - `call QWORD PTR [rax+0x18]` 访问的是 `vtable + 0x18` 槽位，对应地址 `0x401580`，即 **`Derived::verify(int)`**。
   - 传入的 `this` 指针为 `rbx`（存于 `rdi`），第 1 个显式参数存于 `rsi`，值为 `0x2a`（十进制 `42`）。
2. **迁移至 32 位 Windows MSVC 虚表偏移**：
   - 32 位平台下每个函数指针仅占 **4 字节**（而非 8 字节）；
   - 同时，MSVC ABI 通常只为虚析构函数生成 **1 个** `scalar/vector deleting destructor` 槽位（而非 Itanium ABI 的 `D1` + `D0` 两个槽位）。
   - 因此在 32 位 MSVC 下槽位依次为：`+0x00`（析构）、`+0x04`（`init`）、`+0x08`（`verify`）、`+0x0c`（`report`）。调用 `verify(0x2a)` 对应的虚表偏移会变为 **`+0x08`**，指令形态类似：
     ```nasm
     mov  eax, DWORD PTR [ebx]       ; eax = vptr
     push 0x2a                       ; 显式参数压栈
     mov  ecx, ebx                   ; ECX = this (__thiscall)
     call DWORD PTR [eax+0x8]        ; 调用 Derived::verify(42)
     ```

</details>

<!-- NEXT_STEP_NAV_START -->
---

> ⬅️ 上一课：[Bomb Lab 第六关下半场深度复盘：指针数组、单向链表原地重排与动静协同验证](./22-2013-day2-p7-intro-to-reing-software-phase-6-walkthrough-2.md) ｜ 📖 [本课目录](./README.md) ｜ ➡️ 下一课：[全课复盘、多语言逆向全景与进阶路线](./24-2013-day2-p9-intro-to-reing-software-next-class-other-lang.md)
