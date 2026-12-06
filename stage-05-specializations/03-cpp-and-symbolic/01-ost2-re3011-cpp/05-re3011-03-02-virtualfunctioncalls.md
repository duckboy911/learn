# 虚函数调用与动态派发逆向分析（RE3011 03 02: VirtualFunctionCalls）

> 📍 **当前位置**：[首页](../../../README.md) › [🧭 通关向导](../../../LEARNING-PATH.md) › [阶段 5](../../README.md) › [方向目录](../README.md) › [5.3.1 现代 C++ 二进制逆向（OST2 RE3011）](./README.md) › 第 5 / 9 课

> | 项目 | 内容 |
> | :--- | :--- |
> | **所属阶段** | [阶段 5：细分方向进阶（6 大方向全深度展开）](../../README.md) |
> | **所属课程** | [5.3.1 OST2 — RE3011: 现代 C++ 二进制逆向](./README.md)（第 5 / 9 课） |
> | **原视频 / 课程直达** | [RE3011 03 02 VirtualFunctionCalls（YouTube）](https://www.youtube.com/watch?v=dPdlOp1RgPg&list=PLUFkSN0XLZ-nHQqoXhGE2IJ0ldDSxOpz3&index=5) ｜ [OST2 官方课程主页](https://ost2.fyi/RE3011) |
> | **时长 / 章节范围** | 16:33（Section 03 — Single Inheritance & Virtual Function Calls，第 2 讲） |
> | **前置知识** | C++ 单继承对象布局（`03 01 Basic Inheritance`）、x86-64 汇编基础、函数指针与调用约定（Linux `RDI` vs Windows `RCX`/`ECX`）、IDA Pro / Ghidra 结构体定义基础 |
> | **资料溯源与严谨度标注** | 基于本集原视频元数据与对应核心逆向技术原理编写，原样本逐帧细节与偏移请对照原视频；文中本地教学实验程序 `vcall_demo.cpp` 的类布局转储、汇编片段与 GDB 调试输出均在 Ubuntu 24.04 x86-64（GCC `g++ 13.3.0` + `GDB 15.0`）环境下编译实测验证，同时补充 Windows MSVC x86/x64 ABI 对照以便跨平台逆向分析 |

## 本节学习目标

1. 彻底区分 C++ 中的**静态绑定（直接调用）**与**动态派发（间接虚调用）**在汇编层的指令形态差异，理解编译器何时可以执行**去虚化（Devirtualization）**。
2. 掌握单继承场景下 `vptr`（虚表指针）与 `vtable`（虚函数表）的二进制内存布局，能够准确识别 Linux Itanium C++ ABI（GCC/Clang）与 Windows MSVC ABI 在槽位排列、虚析构函数与纯虚函数占位符上的差异。
3. 掌握识别虚函数调用的**“两次解引用 + 间接调用”经典汇编指纹**，并解释构造/析构函数执行过程中 `vptr` 被反复覆写的底层机理。
4. 能够在 IDA Pro 与 Ghidra 中独立完成 **Vtable 结构体建模与对象类型绑定**，把晦涩的 `(*(*obj + 0x10))(obj, ...)` 伪代码还原为清晰可读的 `obj->vptr->parse(obj, ...)`，并从蓝队防御视角理解现代控制流完整性（CFI/CFG）如何防护虚表劫持。

## 核心英文术语对照表

| 英文术语 | 中文含义 | 本课核心理解 |
| :--- | :--- | :--- |
| **Virtual Function** | 虚函数 | 在基类中以 `virtual` 声明、允许派生类重写（Override）并在运行时按真实对象类型派发的成员函数 |
| **Dynamic Dispatch** | 动态派发 / 晚绑定 | 编译期无法确定最终目标函数地址，运行时通过读取对象的 `vptr` 并索引 `vtable` 槽位完成间接调用 |
| **Static Dispatch** | 静态派发 / 早绑定 | 编译期已确定目标函数地址，机器码中直接生成 `call <固定符号>`，非虚函数默认采用此方式 |
| **`vptr` / `vfptr`** | 虚函数表指针 | 编译器隐式插入在多态对象首地址（单继承偏移 `+0x00`）的指针成员，指向所属类的只读虚函数表 |
| **`vtable` / `vftable`** | 虚函数表 | 位于只读数据段（`.rodata` 或 `.rdata`）的函数指针数组，每个多态类对应一张静态表 |
| **Vtable Slot / Offset** | 虚表槽位与偏移 | `vtable` 中存放单个虚函数入口的固定位置；64 位环境下相邻槽位步长为 `8` 字节（`0x08`），32 位为 `4` 字节 |
| **Devirtualization** | 去虚化优化 | 当编译器在编译期能证明对象的动态类型唯一确定时（如栈上具体对象直接调用），将间接虚调用优化为直接 `call` |
| **Pure Virtual Function** | 纯虚函数 | 声明为 `= 0` 的抽象接口，抽象基类虚表中该槽位由 `__cxa_pure_virtual`（GCC/Clang）或 `_purecall`（MSVC）占位 |
| **Deleting Destructor (`D0`)** | 销毁并释放型析构函数 | Itanium ABI 为虚析构函数生成的第二个虚表槽位，先执行析构体再调用 `operator delete` 释放堆内存 |
| **Complete Destructor (`D1`)** | 完整对象析构函数 | Itanium ABI 为虚析构函数生成的第一个虚表槽位，仅执行对象析构逻辑而不释放堆内存 |
| **`this` Pointer** | `this` 隐式指针 | 指向当前对象的首地址，Linux x64 通过 `RDI` 传递，Windows x64 通过 `RCX`（x86 `__thiscall` 通过 `ECX`）传递 |
| **CFI / CFG** | 控制流完整性 / 控制流防护 | Clang CFI（`-fsanitize=cfi-vcall`）与 MSVC Control Flow Guard 等安全缓解机制，用于校验间接虚调用目标是否合法 |

## 一、从静态调用到动态派发：虚函数为什么改变汇编形态？

上一课（`03 01 Basic Inheritance`）我们看到，在没有虚函数或直接调用非虚成员函数时，C++ 类成员函数在二进制层面本质上就是**第一个参数隐式传入 `this` 指针的普通 C 函数**。例如 `handler->reset_counter()` 在编译后，编译器直接把 `PacketHandler::reset_counter` 的固定地址编码进 `call` 指令中——这就是**静态派发（Static Dispatch）**。

但是，面向对象的核心威力在于**多态（Polymorphism）**：同一个接口函数 `dispatch_packet(PacketHandler* handler, uint32_t len)` 在编译时，编译器只知道 `handler` 的静态类型是基类指针 `PacketHandler*`，完全不知道运行时传进来的究竟是 `HttpHandler`、`DnsHandler` 还是未来动态库加载的新协议处理器。

为了在运行时把 `handler->parse(len)` 精确路由到真实对象的实现，C++ 编译器引入了一套非常精巧的**两级间接寻址机制**：

```mermaid
flowchart LR
    A["调用方持有基类指针 handler (位于 RDI / RCX)"] --> B["第 1 次解引用: 读取 [handler + 0x00] 获得 vptr"]
    B --> C["定位只读段中的真实类 vtable (例如 HttpHandler::vtable)"]
    C --> D["第 2 次解引用: 读取 [vptr + slot_offset] 取出目标函数地址"]
    D --> E["执行间接调用 call reg / call qword ptr [reg + offset]"]
    E --> F["落入真实实现 HttpHandler::parse (RDI / RCX 仍保持为 this)"]
```

这个查找过程对逆向工程师而言是一把双刃剑：
- **坏消息**：在反编译器的原始视图里，`call` 指令后面不再是直观的函数名，而是一条冷冰冰的 `call rax` 或 `call qword ptr [rax + 0x10]`，静态交叉引用（Xrefs）在此处**天然断裂**。
- **好消息**：这种**“先读 `[this]`，再加常量偏移再解引用，最后 `call`”**的指令模式极具辨识度！只要在汇编里撞见它，你几乎可以立刻断定：“这里正在发生一次 C++ 虚函数调用，且被调用对象的类型体系存在多态继承！”

> [!TIP]
> **逆向视角衔接：静态调用与去虚化（Devirtualization）**
> 并不是所有对虚函数的调用都会生成查表指令！如果你通过**栈上的具体对象**调用（如 `HttpHandler local_http(200, 443); local_http.parse(len);`），或者在 `final` 类上调用虚函数，编译器在编译期就能 100% 确定该对象的动态类型就是 `HttpHandler`，此时它会直接优化成 `call HttpHandler::parse`（去虚化）。因此，在逆向分析中，看到某函数通过 `vtable` 被调用，说明它**一定是虚函数**；但看到直接 `call`，它仍有可能在其他地方通过基类指针被虚调用。

## 二、单继承下的 `vptr` 与 `vtable` 内存布局（Itanium ABI vs MSVC ABI）

在逆向真实世界的 C++ 二进制文件时，最常遇到两大阵营的编译器 ABI（应用二进制接口）：
1. **Itanium C++ ABI**：Linux / macOS / Android NDK 上的 **GCC** 与 **Clang** 均遵循此标准；
2. **MSVC C++ ABI**：Windows 平台使用 Visual Studio（`cl.exe`）编译的 PE 程序（OST2 RE3011 的 IDA 演示样本大量属于此类）。

虽然细节略有差异，但两者的核心设计高度一致。我们先看一个经典单继承场景：抽象基类 `PacketHandler` 与派生类 `HttpHandler` 的完整内存关系图（以 64 位 Itanium ABI 为例）：

```text
+-------------------------------------------------------------------+
| 堆上的 HttpHandler 对象实例 (sizeof = 24 bytes, align = 8)        |
+--------+----------------------------------------------------------+
| +0x00  | vptr  = &HttpHandler::_ZTV11HttpHandler + 0x10  (8 B) ---+---+
+--------+----------------------------------------------------------+   |
| +0x08  | handler_id   (uint32_t, 继承自 PacketHandler)   (4 B)    |   |
| +0x0C  | packet_count (uint32_t, 继承自 PacketHandler)   (4 B)    |   |
+--------+----------------------------------------------------------+   |
| +0x10  | default_port (uint16_t, HttpHandler 自有)       (2 B)    |   |
| +0x12  | keep_alive   (uint16_t, HttpHandler 自有)       (2 B)    |   |
| +0x14  | [padding 结构体尾对齐填充]                       (4 B)    |   |
+--------+----------------------------------------------------------+   |
                                                                        |
                                         vptr 指向此处 (+0x10 / 槽位 0)  |
                                                                        v
+-----------------------------------------------------------------------------+
| .data.rel.ro / .rodata 中的 HttpHandler 完整 vtable (_ZTV11HttpHandler)      |
+-----------+-----------------------------------------------------------------+
| vptr-0x10 | 0x0000000000000000  (offset-to-top = 0，单继承主表恒为 0)         |
| vptr-0x08 | &_ZTI11HttpHandler  (RTTI typeinfo 指针，用于 dynamic_cast/typeid)|
+-----------+-----------------------------------------------------------------+
| vptr+0x00 | &HttpHandler::~HttpHandler [D1: Complete Object Destructor]     |
| vptr+0x08 | &HttpHandler::~HttpHandler [D0: Deleting Destructor]            |
| vptr+0x10 | &HttpHandler::parse        [重写覆盖了基类的纯虚函数槽位!]        |
| vptr+0x18 | &PacketHandler::report_status [未重写，直接复用基类函数地址!]    |
| vptr+0x20 | &HttpHandler::get_port     [派生类新增虚函数，追加到表尾!]        |
+-----------+-----------------------------------------------------------------+
```

仔细对照上面的内存图，可以提炼出单继承虚表的**四条铁律**（Linux 与 Windows 通用）：
1. **槽位前缀完全对齐**：派生类虚表的前半段布局与基类虚表**逐槽对齐**。`parse` 在 `PacketHandler` 虚表中位于 `vptr + 0x10`，那么在任何派生类（`HttpHandler`、`DnsHandler` 等）的虚表中也**必须**位于 `vptr + 0x10`——这样调用方才能仅靠固定的常量偏移 `+0x10` 实现多态派发！
2. **重写即替换（Override）**：派生类重写了 `parse()`，于是 `vptr + 0x10` 被替换成 `&HttpHandler::parse`。
3. **未重写即沿用（Inherit）**：派生类没有重写 `report_status()`，于是 `vptr + 0x18` 直接填入 `&PacketHandler::report_status`。逆向时，如果你在派生类虚表中看到某个槽位跳进了另一个类的方法，这正是识别“继承自哪个基类”的黄金线索！
4. **新增即追加（Append）**：派生类自己新声明的虚函数 `get_port()` 追加在基类所有槽位之后的 `vptr + 0x20`。

为了让你在分析 Windows PE（MSVC）和 Linux ELF（GCC/Clang）时无缝切换，下表汇总了两大 ABI 的核心差异：

| 对比维度 | Linux / macOS（GCC / Clang，Itanium ABI） | Windows（MSVC，x64 / x86） |
| :--- | :--- | :--- |
| **`this` 指针寄存器** | `RDI`（System V AMD64 ABI） | x64 用 `RCX`；x86 `__thiscall` 用 `ECX` |
| **`vptr` 负偏移元数据** | `vptr - 0x08` 为 `typeinfo`；`vptr - 0x10` 为 `offset-to-top` | `vfptr - 0x08`（x64）或 `-0x04`（x86）为 `RTTI Complete Object Locator (COL)` |
| **虚析构函数槽位数** | 占用 **2 个相邻槽位**：`D1`（完整析构）与 `D0`（析构 + `operator delete`） | 仅占用 **1 个槽位**：指向编译器生成的 `scalar deleting destructor(uint flags)`，通过标志位 `flags & 1` 决定是否释放内存 |
| **纯虚函数占位符** | `__cxa_pure_virtual`（调用即中止进程） | `_purecall`（触发 CRT 纯虚调用异常） |
| **虚表所在段** | `.data.rel.ro`（开启 PIE 重定位保护后置为只读）或 `.rodata` | `.rdata`（只读数据段） |

## 三、完整可复现实验：编译、拆解汇编与 GDB 实测 `vptr` 切换

下面我们编写一个无害、贴近真实协议解析场景的本地 C++ 实验程序 `vcall_demo.cpp`，涵盖纯虚函数、重写的虚函数、未重写的虚函数、非虚函数、虚析构函数以及去虚化对比，全部在本地编译并实测验证。

### 3.1 实验源码（`vcall_demo.cpp`）

```cpp
// vcall_demo.cpp：演示单继承虚函数表布局、动态派发、去虚化与构造期间 vptr 切换
#include <cstdio>
#include <cstdint>

class PacketHandler {
protected:
    uint32_t handler_id;    // 偏移 +0x08（+0x00 被隐式 vptr 占据）
    uint32_t packet_count;  // 偏移 +0x0C

public:
    PacketHandler(uint32_t id) : handler_id(id), packet_count(0) {
        std::printf("[PacketHandler::ctor] this=%p id=%u\n", (void*)this, handler_id);
    }

    // 虚析构函数：确保通过基类指针 delete 时能正确调用派生类析构逻辑
    virtual ~PacketHandler() {
        std::printf("[PacketHandler::dtor] this=%p\n", (void*)this);
    }

    // 纯虚函数：基类虚表中该槽位由 __cxa_pure_virtual 占位
    virtual int parse(uint32_t payload_len) = 0;

    // 普通虚函数：提供默认实现，派生类 HttpHandler 故意不重写它
    virtual void report_status() const {
        std::printf("[PacketHandler::report_status] id=%u count=%u\n",
                    handler_id, packet_count);
    }

    // 非虚成员函数：编译期静态绑定，不进入 vtable
    void reset_counter() {
        packet_count = 0;
    }
};

class HttpHandler : public PacketHandler {
private:
    uint16_t default_port;  // 偏移 +0x10
    uint16_t keep_alive;    // 偏移 +0x12（末尾补 4 字节对齐至 24 字节）

public:
    HttpHandler(uint32_t id, uint16_t port)
        : PacketHandler(id), default_port(port), keep_alive(1) {
        std::printf("[HttpHandler::ctor] this=%p port=%u\n", (void*)this, default_port);
    }

    ~HttpHandler() override {
        std::printf("[HttpHandler::dtor] this=%p\n", (void*)this);
    }

    // 重写基类纯虚函数：覆盖 vtable 中 parse 对应的槽位
    int parse(uint32_t payload_len) override {
        packet_count++;
        std::printf("[HttpHandler::parse] port=%u len=%u\n", default_port, payload_len);
        return static_cast<int>(payload_len + default_port);
    }

    // 派生类新增虚函数：追加到 HttpHandler vtable 的末尾
    virtual uint16_t get_port() const {
        return default_port;
    }
};

// 场景 1：通过基类指针调用，编译器必须生成查 vtable 的动态派发代码
__attribute__((noinline))
int dispatch_packet(PacketHandler* handler, uint32_t len) {
    handler->reset_counter();      // 非虚函数 -> 静态直接 call
    int res = handler->parse(len); // 虚函数   -> 查 vtable[+0x10] 间接调用
    handler->report_status();      // 虚函数   -> 查 vtable[+0x18] 间接调用
    return res;
}

// 场景 2：通过栈上具体派生类对象调用，编译器已知真实类型，触发去虚化
__attribute__((noinline))
int direct_call_demo(uint32_t len) {
    HttpHandler local_http(200, 443);
    return local_http.parse(len);  // 直接 call HttpHandler::parse，不查 vtable
}

int main() {
    PacketHandler* h = new HttpHandler(101, 8080);
    int r1 = dispatch_packet(h, 512);
    std::printf("dispatch_packet returned: %d\n", r1);
    delete h; // 通过 vtable[+0x08] 间接调用 deleting destructor (D0)

    int r2 = direct_call_demo(128);
    std::printf("direct_call_demo returned: %d\n", r2);
    return 0;
}
```

### 3.2 编译并转储编译器权威类布局（`-fdump-lang-class`）

在 Linux 终端中使用 `g++` 编译，并传入 `-fdump-lang-class` 参数让编译器把内部生成的对象布局与虚表结构直接打印出来：

```bash
# 编译带调试符号的未优化版本，并输出类布局转储文件 vcall_demo.cpp.001l.class
g++ -O0 -g -fno-inline -fdump-lang-class -o vcall_demo vcall_demo.cpp
# 再编译一份 -O2 优化版本，观察真实发行二进制中最紧凑的虚函数调用汇编
g++ -O2 -fno-inline -o vcall_demo_o2 vcall_demo.cpp
./vcall_demo
```

程序实际运行输出：

```text
[PacketHandler::ctor] this=0x56e5d17ae2b0 id=101
[HttpHandler::ctor] this=0x56e5d17ae2b0 port=8080
[HttpHandler::parse] port=8080 len=512
[PacketHandler::report_status] id=101 count=1
dispatch_packet returned: 8592
[HttpHandler::dtor] this=0x56e5d17ae2b0
[PacketHandler::dtor] this=0x56e5d17ae2b0
[PacketHandler::ctor] this=0x7fff5b8090e0 id=200
[HttpHandler::ctor] this=0x7fff5b8090e0 port=443
[HttpHandler::parse] port=443 len=128
[HttpHandler::dtor] this=0x7fff5b8090e0
[PacketHandler::dtor] this=0x7fff5b8090e0
direct_call_demo returned: 571
```

查看 `vcall_demo.cpp.001l.class` 中关于两个类的真实转储片段：

```text
Vtable for PacketHandler
PacketHandler::_ZTV13PacketHandler: 6 entries
0     (int (*)(...))0
8     (int (*)(...))(& _ZTI13PacketHandler)
16    0
24    0
32    (int (*)(...))__cxa_pure_virtual
40    (int (*)(...))PacketHandler::report_status

Class PacketHandler
   size=16 align=8
   base size=16 base align=8
PacketHandler (0x0x70dfb8801720) 0
    vptr=((& PacketHandler::_ZTV13PacketHandler) + 16)

Vtable for HttpHandler
HttpHandler::_ZTV11HttpHandler: 7 entries
0     (int (*)(...))0
8     (int (*)(...))(& _ZTI11HttpHandler)
16    (int (*)(...))HttpHandler::~HttpHandler
24    (int (*)(...))HttpHandler::~HttpHandler
32    (int (*)(...))HttpHandler::parse
40    (int (*)(...))PacketHandler::report_status
48    (int (*)(...))HttpHandler::get_port

Class HttpHandler
   size=24 align=8
   base size=20 base align=8
HttpHandler (0x0x70dfb8a0e8f0) 0
    vptr=((& HttpHandler::_ZTV11HttpHandler) + 16)
PacketHandler (0x0x70dfb8801c60) 0
      primary-for HttpHandler (0x0x70dfb8a0e8f0)
```

请注意一个极其精妙的细节：`PacketHandler` 的虚表中，偏移 `16` 和 `24`（即 `vptr + 0x00` 和 `vptr + 0x08`）被填入了 `0`，而偏移 `32`（`vptr + 0x10`）被填入了 `__cxa_pure_virtual`！这是因为 `PacketHandler` 含纯虚函数，属于**抽象基类（Abstract Base Class）**，永远无法被直接实例化；如果你在无符号二进制的某张虚表里发现了 `__cxa_pure_virtual`（或 Windows 下的 `_purecall`），就等于拿到了“这是一个抽象基类”的铁证！

### 3.3 逐行剖析虚函数调用的真实汇编（`-O2` 与 `-O0` 对照）

运行 `objdump -d -M intel -C vcall_demo_o2` 查看 `dispatch_packet` 在优化编译后的机器码——这正是你在真实商业软件与 CTF/恶意样本中最常看到的形态：

```nasm
00000000000012a0 <dispatch_packet(PacketHandler*, unsigned int)>:
    12a0: endbr64
    12a4: push   rbp
    12a5: mov    ebp, esi                        ; 保存第 2 参数 len (payload_len) 到 ebp
    12a7: push   rbx
    12a8: mov    rbx, rdi                        ; 保存第 1 参数 handler (this 指针) 到 rbx
    12ab: sub    rsp, 0x8
    12af: call   14a0 <PacketHandler::reset_counter()> ; [静态绑定] 非虚函数，直接硬编码地址调用

    ; --- 第 1 次虚函数调用: handler->parse(len) ---
    12b4: mov    rax, QWORD PTR [rbx]            ; 步骤 1: 解引用 *this，取出 vptr 放入 rax
    12b7: mov    esi, ebp                        ; 准备参数 2: esi = len
    12b9: mov    rdi, rbx                        ; 准备参数 1: rdi = this
    12bc: call   QWORD PTR [rax+0x10]            ; 步骤 2+3: 解引用 vtable[+0x10] 并直接间接调用！

    ; --- 第 2 次虚函数调用: handler->report_status() ---
    12bf: mov    rdi, rbx                        ; 恢复参数 1: rdi = this
    12c2: mov    ebp, eax                        ; 暂存 parse() 的返回值
    12c4: mov    rax, QWORD PTR [rbx]            ; 重新读取 vptr（编译器保守假设 parse 可能修改对象内存）
    12c7: call   QWORD PTR [rax+0x18]            ; 解引用 vtable[+0x18] 间接调用 report_status()

    12ca: add    rsp, 0x8
    12ce: mov    eax, ebp                        ; 返回之前暂存的 parse() 结果
    12d0: pop    rbx
    12d1: pop    rbp
    12d2: ret
```

再对照一下 **Windows MSVC x64** 编译等价代码时生成的典型汇编（仅寄存器从 `RDI/ESI` 变为 `RCX/EDX`）：

```nasm
; Windows MSVC x64 等价虚调用模式（仅供跨平台 ABI 对照）
mov    rax, qword ptr [rcx]      ; 1. 从 this (RCX) 首地址读取 vfptr
mov    edx, ebx                  ; 2. 准备第 2 参数 len -> EDX（RCX 仍保持为 this）
call   qword ptr [rax + 0x08]    ; 3. MSVC 虚析构仅占 1 槽 (+0x00)，故 parse 位于 +0x08！
```

同时观察 `direct_call_demo` 中栈上对象直接调用 `local_http.parse(len)` 的汇编（来自 `vcall_demo`）：

```nasm
    125b: lea    rax, [rbp-0x30]                 ; 获取栈对象 local_http 的首地址 (&local_http)
    125f: mov    esi, edx                        ; 参数 2: len
    1261: mov    rdi, rax                        ; 参数 1: this
    1264: call   15d2 <HttpHandler::parse(unsigned int)> ; 去虚化！完全没有读取 [rax] 查 vtable
```

以及 `main()` 中 `delete h;` 触发虚析构函数的汇编：

```nasm
    132f: mov    rax, QWORD PTR [rbp-0x28]       ; 取出基类指针 h
    1333: test   rax, rax                        ; C++ 标准保证 delete nullptr 安全无副作用
    1336: je     1347                            ; 若为空指针则直接跳过
    1338: mov    rdx, QWORD PTR [rax]            ; 读取 vptr
    133b: add    rdx, 0x8                        ; 定位 vtable[+0x08] -> Deleting Destructor (D0)！
    133f: mov    rdx, QWORD PTR [rdx]            ; 取出 D0 函数入口地址
    1342: mov    rdi, rax                        ; 传入 this 指针
    1345: call   rdx                             ; 动态派发至 HttpHandler::~HttpHandler() [D0]
```

### 3.4 构造期间的 `vptr` 覆写与 GDB 动态验证

在 `HttpHandler::HttpHandler` 构造函数内部，观察以下关键指令：

```nasm
    14e1: mov    rdi, rax
    14e4: call   13a4 <PacketHandler::PacketHandler(unsigned int)> ; 先调用基类构造（写入 PacketHandler vtable）
    14e9: lea    rdx, [rip+0x2818]                                 ; 加载 <vtable for HttpHandler+0x10>
    14f0: mov    rax, QWORD PTR [rbp-0x18]                         ; 取回 this
    14f4: mov    QWORD PTR [rax], rdx                              ; 覆写 [this+0x00] 为 HttpHandler 的 vptr！
    14f7: mov    rax, QWORD PTR [rbp-0x18]                         ; 重新取回 this 指针
    14fb: movzx  edx, WORD PTR [rbp-0x20]                          ; 从栈帧加载构造参数 port 到 edx
    14ff: mov    WORD PTR [rax+0x10], dx                           ; 随后才初始化 default_port (+0x10)
```

我们用 GDB 在基类构造、派生类构造和 `dispatch_packet` 三个时刻打断点，亲眼见证 `vptr` 的动态演化：

```bash
gdb -q -batch \
  -ex "b vcall_demo.cpp:12" \
  -ex "b vcall_demo.cpp:43" \
  -ex "b dispatch_packet" \
  -ex "run" \
  -ex "x/3gx this" \
  -ex "c" \
  -ex "x/3gx this" \
  -ex "c" \
  -ex "info vtbl handler" \
  -ex "x/5a *(void**)handler" \
  ./vcall_demo
```

实测 GDB 输出节选（附注释说明）：

```text
Breakpoint 1, PacketHandler::PacketHandler (this=0x55555556b2b0, id=101)
0x55555556b2b0: 0x0000555555557d40  0x0000000000000065   <-- 此时 vptr = _ZTV13PacketHandler+16!
0x55555556b2c0: 0x0000000000000000                       <-- handler_id=0x65(101), 派生字段尚未初始化

Breakpoint 2, HttpHandler::HttpHandler (this=0x55555556b2b0, id=101, port=8080)
0x55555556b2b0: 0x0000555555557d08  0x0000000000000065   <-- vptr 已被覆写为 _ZTV11HttpHandler+16!
0x55555556b2c0: 0x0000000000011f90                       <-- default_port=0x1f90(8080), keep_alive=0x0001

Breakpoint 3, dispatch_packet (handler=0x55555556b2b0, len=512)
vtable for 'PacketHandler' @ 0x555555557d08 (subobject @ 0x55555556b2b0):
[0]: 0x55555555555a <HttpHandler::~HttpHandler()>
[1]: 0x5555555555a2 <HttpHandler::~HttpHandler()>
[2]: 0x5555555555d2 <HttpHandler::parse(unsigned int)>
[3]: 0x55555555546c <PacketHandler::report_status() const>

0x555555557d08 <_ZTV11HttpHandler+16>: 0x55555555555a <_ZN11HttpHandlerD2Ev>          0x5555555555a2 <_ZN11HttpHandlerD0Ev>
0x555555557d18 <_ZTV11HttpHandler+32>: 0x5555555555d2 <_ZN11HttpHandler5parseEj>      0x55555555546c <_ZNK13PacketHandler13report_statusEv>
0x555555557d28 <_ZTV11HttpHandler+48>: 0x55555555562c <_ZNK11HttpHandler8get_portEv>
```

> [!WARNING]
> **常见坑点：在构造函数或析构函数中调用虚函数，不会派发到派生类！**
> 从上面的 GDB 实测一目了然：当 `PacketHandler::PacketHandler` 正在执行时，`[this+0x00]` 存放的是 `PacketHandler` 自己的虚表指针（`0x...7d40`），此时 `HttpHandler` 的成员变量甚至还没初始化。如果在基类构造函数里调用虚函数 `parse()`，只会查到基类虚表并踩中 `__cxa_pure_virtual` 直接崩溃（若非纯虚函数则仅调用基类版本）。析构过程完全对称：执行完 `HttpHandler::~HttpHandler` 之后进入 `PacketHandler::~PacketHandler` 时，编译器会先把 `vptr` 改回 `PacketHandler` 虚表。逆向时绝不要被构造函数里“早期写入的 `vptr`”迷惑，**构造函数末尾最后一次写入 `[this+0x00]` 的地址才是该类真正的虚表**！

## 四、在 IDA Pro / Ghidra 中重建 Vtable 结构体，彻底还原伪代码

面对剥离了调试符号（Stripped）的 C++ 二进制文件，反编译器默认会把 `dispatch_packet` 反编译成令人头皮发麻的裸指针强制转换：

```c
// 重建类型前的 IDA Hex-Rays / Ghidra 原始伪代码（极难阅读）
int __fastcall dispatch_packet(__int64 a1, unsigned int a2) {
    sub_14A0(a1);
    int v3 = (*(__int64 (__fastcall **)(__int64, _QWORD))(*(_QWORD *)a1 + 0x10LL))(a1, a2);
    (*(void (__fastcall **)(__int64))(*(_QWORD *)a1 + 0x18LL))(a1);
    return v3;
}
```

按照 OST2 RE3011 传授的标准逆向工作流，只需四步就能让这段伪代码“脱胎换骨”：

### 第一步：定位构造函数与 Vtable 首地址
在构造函数中搜寻 `mov qword ptr [rdi], offset off_XXXX`（或 MSVC 下的 `mov qword ptr [rcx], offset off_XXXX`），跳转至该只读数据区，确认它是一组连续指向代码段函数的指针数组。

### 第二步：定义 Vtable 结构体（带完整函数指针签名）
在 IDA Pro 中按 `Shift+F1` 打开 **Local Types**，按 `Insert` 声明基类与虚表结构体（**关键：每个函数指针成员必须显式把 `this` 放在第一个参数位置！**）：

```c
// 在 IDA Local Types（或 Ghidra Data Type Manager -> Parse C Source）中定义
struct PacketHandler; // 前向声明，便于虚表函数指针引用自身类型

struct PacketHandler_vtbl {
    void (__fastcall *dtor_complete)(PacketHandler *this);                 // +0x00 (D1)
    void (__fastcall *dtor_deleting)(PacketHandler *this);                 // +0x08 (D0)
    int  (__fastcall *parse)(PacketHandler *this, unsigned int payload_len); // +0x10
    void (__fastcall *report_status)(const PacketHandler *this);           // +0x18
};

struct PacketHandler {
    PacketHandler_vtbl *vptr;     // +0x00: 指向虚函数表结构体！
    unsigned int handler_id;      // +0x08
    unsigned int packet_count;    // +0x0C
};

// 派生类结构体可以直接嵌套基类（或展开并替换更具体的 HttpHandler_vtbl*）
struct HttpHandler_vtbl {
    PacketHandler_vtbl base_vtbl; // +0x00 ~ +0x1F: 与基类槽位完全对齐
    unsigned short (__fastcall *get_port)(const struct HttpHandler *this); // +0x20
};

struct HttpHandler {
    HttpHandler_vtbl *vptr;       // +0x00
    unsigned int handler_id;      // +0x08
    unsigned int packet_count;    // +0x0C
    unsigned short default_port;  // +0x10
    unsigned short keep_alive;    // +0x12
};
```

> [!TIP]
> **逆向视角衔接：Ghidra 中的等价操作与自动化插件**
> 在 **Ghidra** 中，可在 `Data Type Manager` 中新建 `Structure` 或通过 `File -> Parse C Source` 导入上述声明；若面对包含成百上千个类的大型 C++ 固件或游戏客户端，可以借助社区成熟工具（如 IDA 的 **ClassInformer**、**HexRaysPyTools**、**Virtuailor**，或 Ghidra 的 **OOAnalyzer** 插件）结合 RTTI 信息半自动批量提取虚表与继承层次，再人工校验关键虚调用！

### 第三步：将函数参数类型应用到反编译视图
在反编译窗口中选中参数 `a1`，按快捷键 `Y`（Ghidra 中按 `Ctrl+L`）将类型改为 `PacketHandler *`，再按 `F5` 刷新：

```c
// 应用 PacketHandler * 与 PacketHandler_vtbl 结构体后的清爽伪代码！
int __fastcall dispatch_packet(PacketHandler *handler, unsigned int len) {
    PacketHandler::reset_counter(handler);
    int res = handler->vptr->parse(handler, len);
    handler->vptr->report_status(handler);
    return res;
}
```

### 第四步：解决“静态交叉引用断裂”——追踪所有派生实现
重命名并结构体化之后，光标停在 `parse` 上按 `X` 查看结构体成员交叉引用，虽然能找到所有调用 `->parse` 的位置，但如果你想知道运行时究竟有哪些类实现了 `parse`，标准方法是：
1. 回到只读段搜索所有引用基类 RTTI 或基类未重写虚函数（如 `PacketHandler::report_status`）的虚表；
2. 对每一张候选派生类虚表，直接查看其 `+0x10` 槽位指向的函数地址；
3. 在动态分析（GDB / x64dbg / Frida）时，直接在 `call qword ptr [rax+0x10]` 指令处下条件断点，直接读出运行时 `[rax+0x10]` 解析到的具体目标地址！

## 五、蓝队防御视角：为什么虚调用是 C++ 内存安全与 CFI 的核心焦点？

从计算机安全课程与防御分析视角来看，理解虚函数调用不仅是为了看懂业务逻辑，更是为了识别和防御经典的 C++ 内存破坏风险：

- **脆弱机理（Use-After-Free 与 `vptr` 篡改）**：由于 `vptr` 存放在可读写堆内存的对象头部（`+0x00`），而 `call qword ptr [rax + 0x10]` 无条件信任从对象读出的 `vptr` 并跳转到其中的函数指针。一旦程序存在**释放后重用（UAF）**或**相邻堆块越界写（Heap Overflow）**缺陷，非法数据覆盖了对象的 `vptr` 区域，下一次虚函数调用就可能劫持程序控制流跳转到非预期的内存地址。
- **现代编译器与操作系统的纵深缓解机制**：
  1. **只读虚表段（`.rodata` / `.data.rel.ro` + Full RELRO）**：保证攻击者无法直接篡改合法 `vtable` 本身的内容。
  2. **Clang Control Flow Integrity（`-fsanitize=cfi-vcall` + `-flto`）**：编译器在全程序链接期收集整个继承树中所有合法派生类的虚表地址范围，并在每次 `call qword ptr [rax+offset]` 之前插入边界与位图校验指令，确保 `vptr` 必须落在该基类合法的虚表集合内，否则立即中止进程。
  3. **Windows Control Flow Guard（CFG）与 XFG**：MSVC 在间接调用前插入 `__guard_dispatch_icall_fptr` 校验，确认目标地址位于合法的间接调用目标位图中；新一代 eXtended Flow Guard（XFG）还会额外比对函数签名哈希。
  4. **ARM64 指针认证（PAC）**：在硬件层对 `vptr` 与虚表内的函数指针附加加密签名，调用前自动验签，阻断伪造指针。

> [!TIP]
> **逆向视角衔接：识别开启了 CFI / CFG 的二进制特征**
> 当你在分析现代 Chrome、Firefox 或高安全等级 Windows 程序时，如果发现在每条虚函数调用 `call rax` 之前，都多出了一段检查 `vptr` 是否落入某个表区间并配合 `ud2`（非法指令触发崩溃）的分支，或者在 Windows 汇编中频繁看到 `call cs:__guard_dispatch_icall_fptr`，这说明目标程序启用了 Clang CFI 或 MSVC CFG——它们并非业务校验逻辑，分析时可直接识别为安全桩代码并跳过关注核心业务。

## 课后动手小练习

### 练习 1：从裸汇编逆推虚表槽位与 ABI 平台
你在分析一段无符号 x86-64 汇编代码时，看到以下函数片段（Intel 语法）：

```nasm
sub_401200:
    mov    rax, qword ptr [rcx]
    mov    r8d, 0x200
    mov    edx, 0x10
    jmp    qword ptr [rax + 0x18]
```

请回答：
1. 这段代码最可能由哪个平台的哪种 ABI 编译生成？判断依据是什么？
2. 这里调用的是虚表中第几个槽位（从 0 开始编号）的虚函数？共向该虚函数传递了几个显式参数（不含 `this`）？
3. 为什么最后一条指令是 `jmp` 而不是 `call`？

<details><summary>点击查看参考答案与解析</summary>

1. **平台与 ABI**：**Windows x64（MSVC ABI）**。判断依据是对象 `this` 指针放在 `RCX` 中，且后续参数依次使用 `EDX`（第 2 个整数参数）与 `R8D`（第 3 个整数参数），这是 Windows x64 调用约定（`RCX, RDX, R8, R9`）的典型特征（Linux System V x64 使用的是 `RDI, RSI, RDX, RCX`）。
2. **槽位编号与参数个数**：
   - 64 位指针占 `8` 字节（`0x08`），偏移 `0x18 / 0x08 = 3`，因此调用的是 **第 3 号槽位（即第 4 个虚函数槽）**。
   - 除 `RCX`（隐式 `this` 指针）外，显式设置了 `EDX = 0x10` 和 `R8D = 0x200`，因此共传递了 **2 个显式整型参数**，其原型类似 `ret_t func(ClassName *this, int arg1, int arg2)`。
3. **为何使用 `jmp` 而非 `call`**：这是编译器的**尾调用优化（Tail Call Optimization, TCO）**。因为该虚函数调用是 `sub_401200` 的最后一步操作且返回值直接作为自身返回值，编译器省去了 `call + ret` 的栈帧往返开销，直接用间接 `jmp` 把控制权交给目标虚函数，目标函数执行 `ret` 时直接返回给 `sub_401200` 的调用者。

</details>

### 练习 2：动手实测添加第二个派生类并对比两张虚表
在本文 3.1 节的 `vcall_demo.cpp` 基础上，新增一个继承自 `PacketHandler` 的类 `DnsHandler`：
- 添加自有字段 `uint32_t query_type`；
- 重写 `parse(uint32_t payload_len)` **并同时重写** `report_status()`；
- 在 `main()` 中创建一个 `DnsHandler` 并传入同一个 `dispatch_packet()` 函数。

使用 `g++ -O0 -g -fdump-lang-class` 编译，观察 `DnsHandler` 的虚表与 `HttpHandler` 的虚表在 `vptr + 0x10` 与 `vptr + 0x18` 两个槽位上的区别。

<details><summary>点击查看参考答案与解析</summary>

新增 `DnsHandler` 核心代码示例：

```cpp
class DnsHandler : public PacketHandler {
private:
    uint32_t query_type; // 偏移 +0x10

public:
    DnsHandler(uint32_t id, uint32_t qtype)
        : PacketHandler(id), query_type(qtype) {}

    int parse(uint32_t payload_len) override {
        packet_count++;
        return static_cast<int>(payload_len ^ query_type);
    }

    void report_status() const override {
        std::printf("[DnsHandler::report_status] id=%u qtype=%u count=%u\n",
                    handler_id, query_type, packet_count);
    }
};
```

查看 `-fdump-lang-class` 转储结果，会观察到如下对比：
- **相同点**：`HttpHandler` 与 `DnsHandler` 的 `parse` 槽位均精准位于 `vptr + 0x10`（即 `_ZTV` 表内偏移 `32`），`report_status` 均位于 `vptr + 0x18`（偏移 `40`），因此 `dispatch_packet()` 的机器码**无需任何修改**就能兼容新类。
- **不同点**：
  - `HttpHandler` 的 `vptr + 0x18` 指向基类实现 `PacketHandler::report_status`；
  - `DnsHandler` 的 `vptr + 0x18` 被替换成了自己的 `DnsHandler::report_status`；
  - `DnsHandler` 没有新增虚函数，因此其虚表只有 6 项（无 `vptr + 0x20` 槽位），而 `HttpHandler` 因为新增了 `get_port()` 拥有 7 项。

</details>

### 练习 3：思考题——为什么单继承中 `delete` 基类指针容易暴露“缺失虚析构函数”的隐患？
假设我们在 `vcall_demo.cpp` 中把 `PacketHandler` 析构函数前的 `virtual` 关键字删掉（同时保留其他虚函数），然后运行 `PacketHandler* h = new HttpHandler(101, 8080); delete h;`。请从汇编层面推演 `delete h;` 会生成怎样的指令，以及为何会导致资源泄漏或未定义行为？

<details><summary>点击查看参考答案与解析</summary>

1. **汇编层变化**：由于 `~PacketHandler()` 不再是虚函数，它**不会进入 `vtable`**。因此编译器编译 `delete h;` 时，只能根据静态类型 `PacketHandler*` 生成**静态直接调用**：
   - 先直接 `call PacketHandler::~PacketHandler()`（根本不会查询 `vtable`）；
   - 再直接 `call operator delete(h, 0x10)`（注意连传入给 `operator delete` 的尺寸都可能按 `sizeof(PacketHandler) = 16` 而非 `sizeof(HttpHandler) = 24` 传递！）。
2. **后果**：
   - `HttpHandler::~HttpHandler()` **完全不会被执行**，派生类申请的堆内存、文件句柄或锁资源全部泄漏；
   - 在 C++14+ 的 sized deallocation（`operator delete(void*, size_t)`）下，向分配器传入错误的对象尺寸还可能破坏堆管理器元数据，属于明确的未定义行为（Undefined Behavior）。
3. **逆向技巧**：在分析 C++ 二进制时，看到 `delete ptr` 编译为直接 `call Base::~Base` 而非查 `vtable[0]`/`vtable[1]`，就能迅速判断该基类未声明虚析构函数（或被声明为非多态析构）。

</details>

<!-- NEXT_STEP_NAV_START -->
---

> ⬅️ 上一课：[C++ 基本单继承的内存布局与构造析构逆向](./04-re3011-03-01-basic-inheritance.md) ｜ 📖 [本课目录](./README.md) ｜ ➡️ 下一课：[多重继承的对象内存布局与构造函数逆向](./06-re3011-04-01-multiple-inheritance.md)
