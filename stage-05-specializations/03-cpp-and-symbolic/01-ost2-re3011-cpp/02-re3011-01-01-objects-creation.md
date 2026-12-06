# 对象创建深度拆解：栈、堆与全局对象的内存布局与构造机理（OST2 RE3011 — 01 01 Objects Creation）

> 📍 **当前位置**：[首页](../../../README.md) › [🧭 通关向导](../../../LEARNING-PATH.md) › [阶段 5](../../README.md) › [方向目录](../README.md) › [5.3.1 现代 C++ 二进制逆向（OST2 RE3011）](./README.md) › 第 2 / 9 课

> | 项目 | 内容 |
> | :--- | :--- |
> | **所属阶段** | [阶段 5：细分方向进阶（6 大方向全深度展开）](../../README.md) |
> | **所属课程** | [5.3.1 OST2 — RE3011: 现代 C++ 二进制逆向](./README.md)（第 2 / 9 课） |
> | **原视频 / 课程直达** | [YouTube: RE3011 01 01 Objects Creation](https://www.youtube.com/watch?v=4AC_sG0YBR0&list=PLUFkSN0XLZ-nHQqoXhGE2IJ0ldDSxOpz3&index=2) ｜ [OST2 官方课程页](https://ost2.fyi/RE3011) |
> | **时长 / 章节范围** | 13:13（Module 01：对象实例化路径、内存布局对齐与构造/析构汇编特征） |
> | **前置知识** | 第 1 课（C++ ABI 与 `this` 指针传参约定）、x86-64 栈帧管理、动态内存分配（`malloc`/`free`）与 C 结构体内存对齐 |
> | **资料溯源与严谨度标注** | 基于本集原视频元数据（OpenSecurityTraining2 出品、Gal Zaban 主讲）与对应核心逆向技术原理编写，原样本逐帧细节与偏移请对照原视频；文中的教学源码、GCC 13.3 `-O0`/`-O2` 反汇编、`.init_array` 转储与 GDB 内存快照均在本地 Linux x86-64 环境实测复现 |

## 本节学习目标

学完本课后，你将能够：

1. 牢牢掌握 C++ 对象创建在机器码层面的统一二步法则：**分配原始内存 → 将首地址作为 `this` 指针传入构造函数完成初始化**。
2. 准确计算任意不含虚函数的 C++ 类在 64 位系统下的内存大小（`sizeof`）、成员偏移（`offsetof`）与对齐填充字节（Padding），并用 GDB 验证未初始化填充字节的真实内存形态。
3. 在反汇编视图中一眼识别 **四种存储期对象** 的创建与销毁指纹：**栈对象（Stack）**、**堆对象（Heap / `new`）**、**全局对象（Global / `.init_array`）**以及**局部静态对象（Local `static` / Guard Variable）**。
4. 辨析 `new` 与 `malloc`、单个对象 `new T` 与数组 `new T[N]`（Array Cookie）在汇编层面的关键差异，并能流畅对照 Linux GCC 与 Windows MSVC 的对应写法。
5. 当编译器开启 `-O2` 优化且执行 `strip` 剥离符号导致**构造函数被内联**时，依然能够依据动态分配尺寸与连续偏移写操作快速锁定对象创建点。

## 核心英文术语对照表

| 英文术语 | 中文含义 | 本课核心理解 |
| :--- | :--- | :--- |
| **Object Instantiation** | 对象实例化 | 为类分配具体内存空间并执行构造函数将其转化为合法可用对象的完整过程 |
| **Storage Duration** | 存储期 | 决定对象存放在栈、堆还是静态数据段以及生命周期何时起止的语言属性 |
| **Memory Alignment & Padding** | 内存对齐与填充字节 | 编译器为满足 CPU 访问对齐要求在成员之间或尾部插入的空隙字节，不含有效成员数据 |
| **Operator New (`_Znwm` / `??2@...`)** | 堆内存分配运算符 | C++ `new` 表达式底层调用的堆分配函数，其唯一参数直接暴露了对象的精确字节大小 |
| **Sized Deallocation (`_ZdlPvm`)** | 带尺寸堆释放 | C++14 引入的 `operator delete(void*, size_t)` 变体，释放时再次以立即数传入对象大小 |
| **Array Cookie** | 对象数组计数标记 | 对含非平凡析构函数的类执行 `new T[N]` 时，编译器在数组首部额外多分配 8 字节用于记录元素数量 `N` |
| **`.init_array` / `.CRT$XCU`** | 全局初始化函数指针表 | 分别位于 ELF 与 PE 二进制中的特殊节，存放程序进入 `main()` 前必须执行的全局对象构造包装函数地址 |
| **`__cxa_atexit` / `atexit`** | 退出析构注册函数 | 全局与局部静态对象构造完成后向运行时注册析构回调的机制，确保程序退出时按构造逆序析构 |
| **Guard Variable (`_ZGVZ...`)** | 局部静态初始化守卫变量 | C++11 线程安全局部静态对象（Magic Statics）使用的状态标志字节，配合 `__cxa_guard_acquire` 防止并发重复构造 |
| **Constructor Inlining** | 构造函数内联 | `-O2` 优化常见现象：不再出现独立 `call ctor`，而是直接在分配指令后对 `[reg+offset]` 连续写入字段初值 |
| **Store Merging** | 存储合并优化 | 编译器将对相邻小字段（如 `uint8_t` + `uint32_t`）的多次写入合并为一条 64 位 `mov` 指令的优化行为 |
| **Landing Pad (`_Unwind_Resume`)** | 异常展开着陆块 | 位于函数末尾的异常清理代码段；若堆上 `new` 分配成功但构造函数抛异常，则由此处释放原始堆块防内存泄漏 |

---

## 一、对象创建的底层统一公式：分配内存 + 传递 `this` + 执行构造

在逆向工程里分析一个未知 C++ 程序时，你遇到的第一个核心问题往往是：**“这个程序在哪里创建了对象？对象有多大？它的生命周期由谁管理？”**

不管 C++ 源码中的写法看起来有多少花样（局部声明、`new` 关键字、全局定义、单例函数里的 `static`），一旦落到 CPU 执行的机器码层面，**所有对象的诞生都严格遵循同一个两步公式**：

1. **第一步（Allocation）：划分一块连续的未初始化原始内存**（可能来自当前栈帧、堆分配器或 `.bss`/`.data` 静态区）。
2. **第二步（Initialization）：将这块内存的首地址装入 `this` 指针寄存器，调用构造函数（或执行内联后的构造代码）逐个写入成员初值**。

下面这张流程图概括了四种存储期对象从诞生到销毁的完整二进制路径：

```mermaid
flowchart TD
    START["C++ 对象创建请求"] --> STACK["栈上对象：sub rsp 划分栈帧"]
    START --> HEAP["堆上对象：调用 operator new 传入 sizeof"]
    START --> GLOBAL["全局对象：预留在 .bss 节固定地址"]
    START --> LSTATIC["局部静态对象：检查 Guard 守卫字节并加锁"]

    STACK --> THIS["将内存首地址装入 this 寄存器（Linux RDI / Win RCX）"]
    HEAP --> THIS
    GLOBAL --> INITARR["程序入口前由 .init_array 触发包装函数"]
    INITARR --> THIS
    LSTATIC --> THIS

    THIS --> CTOR["执行构造函数（独立 call 或 O2 内联偏移写入）"]
    CTOR --> USE["程序通过 this + offset 读写成员变量与调用方法"]
    USE --> DTOR["生命周期结束：调用析构函数并释放堆内存"]
```

理解这张图之后，你会发现“找对象”瞬间变得有章可循：**只要盯紧 `operator new` 的返回值、栈上反复被当作首参传入多个函数的 `[rbp-0x??]` 地址，以及 `.init_array` 里引用的全局地址，就能把程序里的核心类一网打尽**。

---

## 二、C++ 对象内存布局、对齐填充与 GDB 实测验证

在没有虚函数和继承的前提下，一个 C++ 类的对象在内存中的排布规则与纯 C 的 `struct` **完全一致**：
- 成员变量严格按照声明顺序排列；
- 每个成员的起始偏移必须是其自身对齐值（通常等于自身大小，上限受 `#pragma pack` 或平台 ABI 限制）的整数倍，不足处由编译器插入**对齐填充字节（Padding）**；
- 整个对象的总大小 `sizeof(Class)` 必须是其最大成员对齐值的整数倍；
- **空类（没有任何非静态成员变量的类）的大小不是 0，而是 1 字节**，以保证连续声明的两个空类对象拥有互不相同的内存地址；
- **所有普通成员函数与 `static` 成员变量均不占用对象实例的内存空间**。

### 动手实验：编写统一的四合一对象创建测试程序

为了把栈、堆、全局与局部静态四种对象装进同一份可控实验里进行横向对比，我们在本地编写 `object_creation_lab.cpp`（刻意安排了 `1B / 4B / 2B / 8B / 8B` 交错的字段顺序，以真实触发内存对齐填充）：

```cpp
// 文件名：object_creation_lab.cpp
#include <cstddef>
#include <cstdint>
#include <cstdio>
#include <cstring>

// 空类测试：验证 sizeof(EmptyMarker) == 1
class EmptyMarker {};

// 教学核心类：刻意交错不同宽度字段，演示内存对齐与填充字节
class DevicePacket {
public:
    uint8_t  version;    // +0x00 (1B)，其后自动填充 3 字节 (+0x01 ~ +0x03)
    uint32_t device_id;  // +0x04 (4B)，4 字节对齐
    uint16_t flags;      // +0x08 (2B)，其后自动填充 6 字节 (+0x0A ~ +0x0F)
    uint64_t timestamp;  // +0x10 (8B)，8 字节对齐
    char     tag[8];     // +0x18 (8B)，总计 0x20 (32) 字节

    // 构造函数：写入全部有效成员字段（注意：不会自动清零填充空隙！）
    DevicePacket(uint8_t ver, uint32_t id, uint16_t flg, uint64_t ts, const char *t)
        : version(ver), device_id(id), flags(flg), timestamp(ts) {
        std::memset(tag, 0, sizeof(tag));
        std::strncpy(tag, t, sizeof(tag) - 1);
        std::printf("[ctor] this=%p id=0x%x tag=%s\n",
                    static_cast<const void *>(this), device_id, tag);
    }

    // 析构函数：打印析构日志，帮助观察准确销毁顺序
    ~DevicePacket() {
        std::printf("[dtor] this=%p id=0x%x tag=%s\n",
                    static_cast<const void *>(this), device_id, tag);
    }

    // 普通成员函数：通过隐式 this 指针读取 3 个不同偏移的字段
    uint32_t checksum() const {
        return static_cast<uint32_t>(version) + device_id + flags;
    }
};

// 【类型 1】全局对象：存放在 .bss，进入 main() 之前自动构造
DevicePacket g_packet(1, 0x1001, 0x000F, 1700000001ULL, "GLOBAL");

// 【类型 4】函数内局部静态对象：首次调用该函数时才线程安全地初始化
DevicePacket &get_cached_packet() {
    static DevicePacket cached(2, 0x2002, 0x00FF, 1700000002ULL, "STATIC");
    return cached;
}

// 禁止内联此函数，方便在 -O2 下独立观察其内部的对象创建汇编
__attribute__((noinline))
uint32_t create_and_use_objects() {
    // 【类型 2】栈上对象：在当前函数栈帧内直接预留 0x20 字节
    DevicePacket stack_pkt(3, 0x3003, 0x0101, 1700000003ULL, "STACK");

    // 【类型 3】堆上对象：先调用 operator new(0x20)，再调用构造函数
    DevicePacket *heap_pkt = new DevicePacket(4, 0x4004, 0x0202, 1700000004ULL, "HEAP");

    uint32_t sum = g_packet.checksum()
                 + get_cached_packet().checksum()
                 + stack_pkt.checksum()
                 + heap_pkt->checksum();

    // 显式销毁堆对象：先调析构函数，再调 operator delete
    delete heap_pkt;
    return sum;
    // 返回前编译器自动插入 stack_pkt 的析构调用
}

int main() {
    std::printf("sizeof(EmptyMarker)  = %zu\n", sizeof(EmptyMarker));
    std::printf("sizeof(DevicePacket) = %zu (0x%zx)\n",
                sizeof(DevicePacket), sizeof(DevicePacket));
    std::printf("offsets: version=+0x%zx, device_id=+0x%zx, flags=+0x%zx, timestamp=+0x%zx, tag=+0x%zx\n",
                offsetof(DevicePacket, version),
                offsetof(DevicePacket, device_id),
                offsetof(DevicePacket, flags),
                offsetof(DevicePacket, timestamp),
                offsetof(DevicePacket, tag));

    uint32_t total = create_and_use_objects();
    std::printf("total checksum = 0x%x\n", total);
    return 0;
}
```

### 编译运行与生命周期实测输出

同时编译出调试版（`obj_O0`）、优化版（`obj_O2`）与剥离符号版（`obj_O2_stripped`）：

```bash
g++ -O0 -g object_creation_lab.cpp -o obj_O0
g++ -O2 object_creation_lab.cpp -o obj_O2
cp obj_O2 obj_O2_stripped && strip --strip-all obj_O2_stripped

./obj_O0
```

本地实测输出（注：受 ASLR 影响，每次运行时指针基址会变化，但相对段位置与生命周期顺序完全固定）：

```text
[ctor] this=0x6346d18e7040 id=0x1001 tag=GLOBAL
sizeof(EmptyMarker)  = 1
sizeof(DevicePacket) = 32 (0x20)
offsets: version=+0x0, device_id=+0x4, flags=+0x8, timestamp=+0x10, tag=+0x18
[ctor] this=0x7ffdbe454110 id=0x3003 tag=STACK
[ctor] this=0x6346e2f326c0 id=0x4004 tag=HEAP
[ctor] this=0x6346d18e7060 id=0x2002 tag=STATIC
[dtor] this=0x6346e2f326c0 id=0x4004 tag=HEAP
[dtor] this=0x7ffdbe454110 id=0x3003 tag=STACK
total checksum = 0xa425
[dtor] this=0x6346d18e7060 id=0x2002 tag=STATIC
[dtor] this=0x6346d18e7040 id=0x1001 tag=GLOBAL
```

仔细看这 12 行输出里隐藏的三条逆向规律：
1. **`GLOBAL` 抢在 `main()` 第一句 `printf` 之前就完成了构造**，地址位于程序镜像的 `.bss` 数据段（`...7040`）；而局部静态对象 `STATIC` 紧挨在它后面 32 字节处（`...7060`），但直到 `get_cached_packet()` 首次被调用时才执行构造！
2. **`STACK` 位于典型的高位栈地址 `0x7ffd...`**，而 `HEAP` 位于堆区地址。
3. **程序退出时的析构严格遵循“后构造先析构（LIFO）”原则**：先销毁较晚构造的 `STATIC`，最后销毁最早构造的 `GLOBAL`。

### 字节级 ASCII 内存布局图与 GDB 真机验证

`DevicePacket` 的 32 字节（`0x20`）内存排布如下所示（每行 8 字节，低地址在左、高地址在右）：

```text
偏移     +0x00   +0x01   +0x02   +0x03   +0x04   +0x05   +0x06   +0x07
       ┌───────┬───────┬───────┬───────┬───────────────────────────────┐
+0x00  │ ver   │  pad  │  pad  │  pad  │       device_id (4B)          │
       │ (1B)  │  (3 字节未初始化填充) │       小端序 03 30 00 00      │
       ├───────┴───────┼───────────────┴───────────────────────────────┤
+0x08  │  flags (2B)   │              padding (6 字节未初始化填充)     │
       │  01 01        │              残留旧栈帧脏数据！               │
       ├───────────────┴───────────────────────────────────────────────┤
+0x10  │                     timestamp (8B uint64_t)                   │
       │                小端序 03 f1 53 65 00 00 00 00                 │
       ├───────────────────────────────────────────────────────────────┤
+0x18  │  'S'  │  'T'  │  'A'  │  'C'  │  'K'  │ '\0'  │ '\0'  │ '\0'  │
       └───────┴───────┴───────┴───────┴───────┴───────┴───────┴───────┘
总大小：0x20 (32 字节)，按最大成员 uint64_t 的 8 字节边界对齐
```

下面用 GDB 在 `stack_pkt` 构造完成后立刻把这 32 字节原封不动地 dump 出来：

```bash
gdb -batch -ex "b object_creation_lab.cpp:54" -ex "run" \
    -ex "p/x &stack_pkt" -ex "x/32bx &stack_pkt" ./obj_O0
```

本地 GDB 实测快照如下：

```text
$1 = 0x7fffffffd470
0x7fffffffd470: 0x03  0xd6  0xff  0xff  0x03  0x30  0x00  0x00
0x7fffffffd478: 0x01  0x01  0x55  0x55  0x55  0x55  0x00  0x00
0x7fffffffd480: 0x03  0xf1  0x53  0x65  0x00  0x00  0x00  0x00
0x7fffffffd488: 0x53  0x54  0x41  0x43  0x4b  0x00  0x00  0x00
```

请重点观察 `+0x01..+0x03` 里的 `0xd6 0xff 0xff` 以及 `+0x0A..+0x0F` 里的 `0x55 0x55 0x55 0x55 0x00 0x00`——这 6 字节赫然是先前栈帧残留下来的一个程序地址片段！这不仅直观印证了对齐填充的存在，也解释了一个真实世界中高发的安全漏洞机理：**如果开发者直接对栈上对象执行 `write(sock, &stack_pkt, sizeof(stack_pkt))` 跨网络或内核边界发送，填充空隙里的残留地址就会造成未初始化内存信息泄露（Info Leak），进而削弱 ASLR 防护**。在安全编码中，跨边界序列化对象前必须逐字段显式打包或先用 `memset` 整块清零。

> [!TIP]
> **逆向视角衔接（黄金尺寸线索）**：面对一个全无调试符号的二进制时，你如何最快知道一个未知类的 `sizeof`？盯紧堆分配与堆释放的立即数参数！在 64 位 Linux ELF 中，`mov edi, 0x20; call _Znwm@plt`（`operator new(32)`）以及 C++14 默认开启的带尺寸释放 `mov esi, 0x20; call _ZdlPvm@plt`（`operator delete(ptr, 32)`）都会**把类的精确字节大小直接写在指令立即数里**，哪怕程序被 `strip` 得干干净净也不会消失。

---

## 三、四种对象创建方式的真实汇编指纹全景对比（GCC vs MSVC）

现在我们对 `obj_O0` 执行 `objdump -d -M intel` 与 `readelf -x .init_array`，把四种对象创建模式的真实汇编指纹逐一拆透，并同步给出 Windows MSVC 的对应形态。

### 3.1 栈上对象（Stack Object）

在 `create_and_use_objects()` 中，栈对象 `stack_pkt` 的创建与销毁汇编如下（实测提取自 `obj_O0`）：

```nasm
; --- 构造栈对象 stack_pkt（位于当前栈帧 [rbp-0x50] ~ [rbp-0x31]，占 0x20 字节）---
    1373: lea    rax, [rbp-0x50]              ; 取栈帧内预留区域首地址作为 this 指针
    1377: lea    r9, [rip+0xcd0]              ; 第 6 参 r9  = "STACK" 字符串指针
    137e: mov    r8d, 0x6553f103              ; 第 5 参 r8  = 1700000003 (timestamp)
    1384: mov    ecx, 0x101                   ; 第 4 参 ecx = 0x0101 (flags)
    1389: mov    edx, 0x3003                  ; 第 3 参 edx = 0x3003 (device_id)
    138e: mov    esi, 0x3                     ; 第 2 参 esi = 3 (version)
    1393: mov    rdi, rax                     ; 第 1 参 rdi = this (&stack_pkt)
    1396: call   15b8 <_ZN12DevicePacketC1EhjtmPKc>  ; 调用构造函数

; --- 函数返回前自动逆序析构 stack_pkt ---
    1436: lea    rax, [rbp-0x50]              ; 再次取出同一个栈地址 &stack_pkt
    143a: mov    rdi, rax                     ; 传入 this 指针
    143d: call   166e <_ZN12DevicePacketD1Ev> ; 调用析构函数 ~DevicePacket()
```

- **核心识别指纹**：没有堆分配函数调用；函数开头直接用 `lea reg, [rbp-0x??]`（或 `[rsp+0x??]`）取栈地址传给构造函数的首参寄存器，且在同一函数的退出路径（以及异常清理路径）能看到对**同一个栈偏移地址**调用析构函数。
- **Windows MSVC 等价形态**：x86 下为 `lea ecx, [ebp-0x50]; call ctor`；x64 下为 `lea rcx, [rbp-0x50]; call ctor`。

### 3.2 堆上对象（Heap Object：`new` 与 `delete`）

紧接着栈对象，`new DevicePacket(...)` 与 `delete heap_pkt` 在 `obj_O0` 中生成了最经典的 C++ 堆对象 **“分配 → 构造”二连跳** 以及配套的 **异常安全清理着陆块**：

```nasm
; --- 阶段 1：调用 operator new(0x20) 分配 32 字节原始堆内存 ---
    139b: mov    edi, 0x20                    ; 参数 1：sizeof(DevicePacket) = 0x20
    13a0: call   1150 <_Znwm@plt>             ; 调用 operator new(unsigned long)
    13a5: mov    rbx, rax                     ; 用 callee-saved 寄存器 rbx 暂存新堆指针
    13a8: mov    r13d, 0x1                    ; 异常标志：记录堆块已分配但构造尚未完成

; --- 阶段 2：将新分配的堆地址 rbx 作为 this 传入构造函数 ---
    13ae: lea    r9, [rip+0xc9f]              ; 第 6 参 r9 = "HEAP"
    13b5: mov    r8d, 0x6553f104              ; 第 5 参 r8 = 1700000004
    13bb: mov    ecx, 0x202                   ; 第 4 参 ecx = 0x0202
    13c0: mov    edx, 0x4004                  ; 第 3 参 edx = 0x4004
    13c5: mov    esi, 0x4                     ; 第 2 参 esi = 4
    13ca: mov    rdi, rbx                     ; 第 1 参 rdi = rbx (堆对象首地址即 this)
    13cd: call   15b8 <_ZN12DevicePacketC1EhjtmPKc>  ; 调用构造函数
    13d2: mov    QWORD PTR [rbp-0x58], rbx    ; 将构造好的对象指针保存到局部变量 heap_pkt

; --- 阶段 3：delete heap_pkt 的标准三步曲（判空 -> 析构 -> 释放）---
    1415: mov    rbx, QWORD PTR [rbp-0x58]    ; 取出 heap_pkt
    1419: test   rbx, rbx                     ; C++ 规定 delete nullptr 必须安全空操作
    141c: je     1433                         ; 若指针为 NULL 则跳过析构与释放
    141e: mov    rdi, rbx                     ; 传入 this 指针
    1421: call   166e <_ZN12DevicePacketD1Ev> ; 先执行析构函数 ~DevicePacket()
    1426: mov    esi, 0x20                    ; 第 2 参：带尺寸释放的对象大小 0x20
    142b: mov    rdi, rbx                     ; 第 1 参：待归还的堆块指针
    142e: call   1160 <_ZdlPvm@plt>           ; 调用 operator delete(void*, unsigned long)

; --- 阶段 4：函数末尾的异常展开着陆块（Landing Pad）---
    1455: endbr64                             ; 若 13cd 构造函数抛出异常，运行时跳至此处
    1459: mov    r12, rax                     ; 暂存异常对象指针
    145c: test   r13b, r13b                   ; 检查刚刚分配的堆块是否需要回收
    145f: je     146e
    1461: mov    esi, 0x20
    1466: mov    rdi, rbx
    1469: call   1160 <_ZdlPvm@plt>           ; 自动归还尚未构造完成的堆内存防泄漏
    ...
    14a0: call   1180 <_Unwind_Resume@plt>    ; 继续向上层调用栈传播异常
```

请务必区分 **`new`** 与纯 C 的 **`malloc`**：
- `malloc(0x20)` 仅仅分配一块原始内存，之后不会触发构造函数调用，也不会生成异常回滚块；
- `new T(...)` 必然表现为 **“分配函数（`_Znwm` / `??2@...`）→ 紧跟构造调用（或内联字段初始化）→ 函数尾部附带异常回收块”** 的完整结构；
- 在 Windows MSVC 中，等价模式为：x86 下 `push 0x20; call ??2@YAPAXI@Z; test eax, eax; jz ...; mov ecx, eax; call ctor`；x64 下 `mov ecx, 0x20; call ??2@YAPEAX_K@Z; mov rcx, rax; call ctor`。

### 3.3 全局对象（Global Object）与 `.init_array` 启动链

如果某个对象是全局变量（如 `g_packet`），你在 `main()` 里根本找不到它的构造调用！那它是在哪里被构造的？用 `readelf` 检查 ELF 的 `.init_array` 节，真相立刻大白：

```bash
readelf -x .init_array obj_O0
nm obj_O0 | grep -E "g_packet|GLOBAL|static_init"
```

实测输出如下：

```text
Hex dump of section '.init_array':
  0x00003d40 80120000 00000000 a8150000 00000000 ................

0000000000004040 B g_packet
00000000000015a8 t _GLOBAL__sub_I_g_packet
000000000000154f t _Z41__static_initialization_and_destruction_0v
```

把 `.init_array` 的第二个 8 字节小端指针 `a8 15 00 00 00 00 00 00` 读出来，正是 **`0x15a8`（`_GLOBAL__sub_I_g_packet`）**！它调用了位于 `0x154f` 的静态初始化例程：

```nasm
000000000000154f <_Z41__static_initialization_and_destruction_0v>:
    154f: endbr64
    1553: push   rbp
    1554: mov    rbp, rsp
    ...
    1573: lea    rax, [rip+0x2ac6]            ; 取得 .bss 中全局变量 g_packet 地址 (0x4040)
    157a: mov    rdi, rax                     ; 第 1 参 rdi = &g_packet (this)
    157d: call   15b8 <_ZN12DevicePacketC1EhjtmPKc>  ; 在 main() 之前完成构造！
    1582: lea    rax, [rip+0x2a7f]            ; 第 3 参 rdx = &__dso_handle
    1589: mov    rdx, rax
    158c: lea    rax, [rip+0x2aad]            ; 第 2 参 rsi = &g_packet (退出时传给析构的 this)
    1593: mov    rsi, rax
    1596: lea    rax, [rip+0xd1]              ; 第 1 参 rdi = &DevicePacket::~DevicePacket
    159d: mov    rdi, rax
    15a0: call   1140 <__cxa_atexit@plt>      ; 向 glibc 注册程序退出时自动调用析构函数
    15a6: pop    rbp
    15a7: ret
```

- **Windows MSVC 等价机制**：MSVC 将所有全局对象的初始化包装函数指针放进 PE 文件的 **`.CRT$XCU`** 节中，程序启动进入 CRT 例程 `__scrt_common_main_seh` 时，通过 `_initterm(__xc_a, __xc_z)` 依次执行它们，并调用 `atexit` 注册析构。
- **逆向防御提醒**：分析 C++ 编写的软件或恶意样本时，**绝不能只从 `main()` / `WinMain()` 开始看**！大量初始化配置、反调试检测或加密密钥解密逻辑经常被作者有意无意地藏在全局对象的构造函数里，随着 `.init_array` / `.CRT$XCU` 在 `main()` 之前悄然执行。

### 3.4 函数内局部静态对象（Local `static` Object 与 Guard Variable）

C++11 标准要求函数内部的局部 `static` 对象（常用于懒汉式单例模式 `Singleton::instance()`）必须保证**仅在首次执行到声明处初始化一次，且天生线程安全**。看看 `get_cached_packet()` 的实测汇编指纹：

```nasm
0000000000001289 <_Z17get_cached_packetv>:
    1294: movzx  eax, BYTE PTR [rip+0x2de5]   ; 读取 1 字节守卫标志 (0x4080 _ZGVZ...cached)
    129b: test   al, al                       ; 快速路径检查：非 0（最低位为 1）说明早已构造过
    129d: sete   al                           ; 逻辑取反：尚未初始化 (al==0) 时置 al=1，已初始化则置 al=0
    12a0: test   al, al                       ; 测试取反后的结果（al==0 表示已完成初始化）
    12a2: je     131f                         ; 若已初始化，直接跳到 131f 返回对象引用
    12a4: lea    rax, [rip+0x2dd5]            ; 尚未初始化：取守卫变量地址 (0x4080)
    12ab: mov    rdi, rax
    12ae: call   1190 <__cxa_guard_acquire@plt> ; 加互斥锁并二次检查，防止多线程竞态构造
    12b3: test   eax, eax
    ...
    12ba: je     131f                         ; 若等待期间已被其他线程构造好，直接返回
    ...
    12de: lea    rax, [rip+0x2d7b]            ; 取静态对象本体地址 (0x4060 _ZZ...cached)
    12e5: mov    rdi, rax
    12e8: call   15b8 <_ZN12DevicePacketC1EhjtmPKc> ; 真正执行构造函数
    ...
    130b: call   1140 <__cxa_atexit@plt>      ; 注册退出时析构函数
    1310: lea    rax, [rip+0x2d69]            ; 传入守卫变量地址
    1317: mov    rdi, rax
    131a: call   1130 <__cxa_guard_release@plt> ; 置位守卫标志为已初始化并释放锁
    131f: lea    rax, [rip+0x2d3a]            ; 返回静态对象地址 0x4060 (&cached)
    1352: ret
```

看到 **`__cxa_guard_acquire` → `call ctor` → `__cxa_atexit` → `__cxa_guard_release`**（在 Windows MSVC 中对应 `_Init_thread_header` / `_Init_thread_footer`），你就可以 100% 断定自己遇到了一个 **C++ 懒加载局部静态对象（大概率是全局单例）**！

---

## 四、实战进阶：当开启 `-O2` 优化且 `strip` 符号后，如何认出对象创建？

在真实逆向任务里，几乎不会有发布版程序使用 `-O0` 编译。下面我们直接打开刚刚编译的 `obj_O2`（等价于 `obj_O2_stripped` 的机器码），看看 `-O2` 优化把 `create_and_use_objects()` 改造成了什么模样：

```nasm
; === 片段 A：栈上对象 stack_pkt（构造函数完全内联 + 存储合并优化！）===
    14e4: movabs rax, 0x300300000003          ; 将 +0x00(version=3) 与 +0x04(device_id=0x3003) 合并进一个 64 位寄存器！
    14ee: lea    r13, [rsp+0x10]              ; r13 = &stack_pkt（对象起始地址）
    1507: mov    DWORD PTR [rsp+0x28], 0x43415453 ; +0x18 处写入 "STAC" (小端 ASCII)
    150f: mov    QWORD PTR [rsp+0x18], 0x101  ; +0x08 处写入 flags=0x0101（顺带把 6 字节填充清零了）
    1518: mov    QWORD PTR [rsp+0x20], 0x6553f103 ; +0x10 处写入 timestamp
    1521: mov    DWORD PTR [rsp+0x2b], 0x4b43 ; +0x1B 处写入 "CK\0\0"
    1529: mov    QWORD PTR [rsp+0x10], rax    ; 一条指令同时完成 version 与 device_id 写入！

; === 片段 B：堆上对象 heap_pkt（构造函数完全内联，但 _Znwm 依然清晰可见！）===
    1535: mov    edi, 0x20                    ; 【核心锚点 1】明确暴露对象大小 = 0x20 (32 字节)
    153a: call   1110 <_Znwm@plt>             ; 【核心锚点 2】即便 strip 后动态导入符号依然保留！
    153f: mov    rbp, rax                     ; rbp 保存堆对象首地址 (this)
    1542: mov    BYTE PTR [rax], 0x4          ; 字段 +0x00 (1B) = 4
    154d: mov    DWORD PTR [rax+0x4], 0x4004  ; 字段 +0x04 (4B) = 0x4004（推断 +0x01~+0x03 为填充）
    1554: mov    eax, 0x202
    1560: mov    WORD PTR [rbp+0x8], ax       ; 字段 +0x08 (2B) = 0x0202
    156e: mov    DWORD PTR [rbp+0x18], 0x50414548 ; 字段 +0x18 (4B) = "HEAP"
    1575: mov    QWORD PTR [rbp+0x10], 0x6553f104 ; 字段 +0x10 (8B) = timestamp（推断 +0x0A~+0x0F 为填充）
    157d: mov    BYTE PTR [rbp+0x1f], 0x0     ; 字符串结束符
    ...
; === 片段 C：堆对象销毁（析构函数同样被内联，随后调用带尺寸 delete）===
    1606: mov    esi, 0x20                    ; 【核心锚点 3】再次印证对象大小为 0x20！
    160b: mov    rdi, rbp
    160e: call   1120 <_ZdlPvm@plt>           ; operator delete(heap_pkt, 32)
```

看懂上面这段 `-O2` 汇编，你就跨过了 C++ 逆向从“书本理论”到“真实战场”的第一道分水岭！即便 `DevicePacket::DevicePacket` 与 `~DevicePacket` 两个函数彻底被内联蒸发、符号表也被 `strip` 清空，你依然可以通过下面这套 **无符号对象识别四步清单** 把类结构精准捞出来：

1. **找尺寸**：交叉引用所有对 `_Znwm` / `_ZdlPvm`（Windows 为 `??2@...`）的调用，记录传入的常量字节数（这里是 `0x20`）。
2. **盯基址**：跟踪返回值寄存器（如 `mov rbp, rax`），顺着后续指令把所有针对 `[rbp+offset]` 的读/写操作按偏移升序抄写到草稿纸上。
3. **定宽填洞**：根据指令操作数宽度（`BYTE PTR`=1B、`WORD PTR`=2B、`DWORD PTR`=4B、`QWORD PTR`=8B）标记每个字段类型，未触及的空隙初步标为对齐填充（Padding）或待确认字段。
4. **交工具建模**：将整理出的偏移清单带入下一课（**02 01 Defining Objects in IDA**），在 IDA Pro / Ghidra 中创建正式结构体并应用到变量上。

> [!TIP]
> **逆向视角衔接（动态与静态互补）**：当遇到大型类（例如 `sizeof` 高达 `0x280` 字节）且静态代码里字段初始化分散在多个内联分支中时，可以先在静态分析中锁定 `operator new` 返回地址，再用 GDB/x64dbg 在构造函数结束处断下，执行 `x/80gx $rax` 检查整块内存哪些区域被写入了非零值、哪些偏移存放了指向 `.rodata` 的虚表指针或 ASCII 字符串，再回到 IDA 中完善结构体定义。

---

> [!WARNING]
> **常见坑点与避坑指南**：
> 1. **警惕 `new T[N]` 的 8 字节数组计数 Cookie（Array Cookie）陷阱**：在 64 位 Linux GCC 下，如果类 `Item`（大小 `0x20` 字节）拥有非平凡析构函数，执行 `new Item[3]` 时编译器**不会**向 `operator new[]` (`_Znam`) 申请 `3 * 0x20 = 0x60` 字节，而是申请 **`0x68` 字节（多了 8 字节）**！实测反汇编会显示：
>    ```nasm
>    mov    edi, 0x68              ; 3 * 0x20 + 8 字节 Array Cookie
>    call   <_Znam@plt>            ; operator new[](unsigned long)
>    mov    QWORD PTR [rbx], 0x3   ; 在首部 8 字节写入元素个数 N = 3
>    lea    rax, [rbx+0x8]         ; 返回给调用者的指针偏移了 +8！
>    ```
>    因此如果你看到 `_Znam(0x68)` 后立刻写了一个小整数 `3` 到 `[rbx]` 并把 `rbx+8` 当成首元素地址，千万不要误以为对象大小是 `0x68` 或第一个字段是 `3`！真实单元素大小要看循环步长（如 `add r13, 0x20`）。
> 2. **切勿把 `-O2` 存储合并（Store Merging）误判为一个 8 字节成员**：如上面 `obj_O2` 片段 A 的 `movabs rax, 0x300300000003; mov [rsp+0x10], rax`，表面像写了一个 64 位整数，但后续 `checksum()` 里却分别用 `movzx BYTE PTR [rsp+0x10]` 和 `DWORD PTR [rsp+0x14]` 拆开读取！判断字段真实宽度时，**必须综合初始化与后续读取指令一起看**。
> 3. **栈对象的“标量替换（SROA）”消失术**：如果一个很小的栈对象从未被取地址（`&obj`）传给外部函数，`-O2` 编译器甚至可能彻底取消栈内存分配，把它的几个成员变量直接拆散存进 CPU 寄存器中，使其在内存中“人间蒸发”。

---

## 课后动手小练习

### 练习 1：手算对象内存布局与填充字节
在 64 位 Linux（x86-64 System V ABI，默认自然对齐，无 `#pragma pack`）下，给定下面这个 C++ 类定义：

```cpp
#include <cstdint>

class SessionNode {
public:
    bool     active;     // 1 字节
    uint64_t session_id; // 8 字节
    uint16_t port;       // 2 字节
    uint32_t ip_v4;      // 4 字节
    uint8_t  retries;    // 1 字节
};
```

请手算出：
1. 每个成员的精确十六进制偏移（`offsetof`）；
2. `sizeof(SessionNode)` 的总字节数以及其中浪费了多少字节的填充（Padding）；
3. 如果只调整成员声明顺序而不删减任何成员，最小可以把 `sizeof(SessionNode)` 压缩到多少字节？并编写一段小程序用 `g++` 编译验证。

<details><summary>点击查看参考答案与解析</summary>

1. **原始布局（按声明顺序）**：
   - `active`（1B）：偏移 **`+0x00`** → 后面填充 **7 字节**（`+0x01 ~ +0x07`）以满足 `uint64_t` 的 8 字节对齐；
   - `session_id`（8B）：偏移 **`+0x08`**（占 `+0x08 ~ +0x0F`）；
   - `port`（2B）：偏移 **`+0x10`** → 后面填充 **2 字节**（`+0x12 ~ +0x13`）以满足 `uint32_t` 的 4 字节对齐；
   - `ip_v4`（4B）：偏移 **`+0x14`**（占 `+0x14 ~ +0x17`）；
   - `retries`（1B）：偏移 **`+0x18`** → 尾部填充 **7 字节**（`+0x19 ~ +0x1F`）以满足整个结构体按最大对齐值 8 字节对齐。
2. **总大小与浪费空间**：`sizeof(SessionNode) = 32 (0x20)` 字节，有效数据仅 `1 + 8 + 2 + 4 + 1 = 16` 字节，**浪费了整整 16 字节（50%）的填充空间**！
3. **重排优化**：按成员对齐值从大到小排序（`session_id` -> `ip_v4` -> `port` -> `active` -> `retries`）：
   - `session_id` (`+0x00`, 8B) + `ip_v4` (`+0x08`, 4B) + `port` (`+0x0C`, 2B) + `active` (`+0x0E`, 1B) + `retries` (`+0x0F`, 1B) = **16 字节（`0x10`），零填充浪费**！

</details>

### 练习 2：从剥离符号的 `-O2` 汇编反推 C++ 类结构
假设你在逆向一个无符号的 Linux x86-64 ELF 程序时，在某个函数内部看到如下汇编片段：

```nasm
mov    r12, rsi
mov    edi, 0x18
call   <_Znwm@plt>
mov    rbx, rax
mov    DWORD PTR [rax], 0x1f90
mov    BYTE PTR [rax+0x4], 0x1
mov    QWORD PTR [rax+0x8], 0x0
mov    QWORD PTR [rax+0x10], r12
```

请推断并写出与之对应的等价 C++ 类成员布局（标注每个字段的偏移、宽度与推测用途），并指出哪里存在对齐填充。

<details><summary>点击查看参考答案与解析</summary>

1. **对象总大小**：由 `mov edi, 0x18; call _Znwm@plt` 可直接确定 `sizeof(UnknownClass) == 0x18`（24 字节）。
2. **逐偏移字段还原**：
   - `+0x00`（`DWORD PTR`，4 字节）：初值 `0x1f90`（十进制 `8080`，常见网络端口号或整型配置）；
   - `+0x04`（`BYTE PTR`，1 字节）：初值 `0x1`（大概率为 `bool` 标志位或 `uint8_t` 状态码）；
   - `+0x05 ~ +0x07`（3 字节未写入）：典型 8 字节对齐填充（Padding）；
   - `+0x08`（`QWORD PTR`，8 字节）：初值 `0x0`（常见空指针 `void*` 或 64 位计数器/时间戳）；
   - `+0x10`（`QWORD PTR`，8 字节）：接收经由被调用者保存寄存器 `r12` 暂存的调用者第 2 参数 `rsi`（64 位指针或 `uint64_t` 数值；在 `call <_Znwm@plt>` 前暂存是为了避免 caller-saved 寄存器 `rsi` 在函数调用中被破坏）。
3. **还原后的初步 C++ 结构体草稿**：

```cpp
struct UnknownClass {
    uint32_t field_00;   // +0x00 (初值 8080)
    uint8_t  field_04;   // +0x04 (初值 1)
    uint8_t  _pad[3];    // +0x05 ~ +0x07 (对齐填充)
    uint64_t field_08;   // +0x08 (初值 0)
    uint64_t field_10;   // +0x10 (外部传入参数)
}; // 总大小 0x18 (24 字节)
```

这正是你在下一课进入 IDA Pro 中创建结构体之前需要完成的标准静态分析笔记！

</details>

### 练习 3：动手抓出隐藏在 `main()` 之前的全局构造函数
把本课的 `object_creation_lab.cpp` 用 `g++ -O2` 编译并执行 `strip --strip-all` 后，尝试在**完全不借助符号表**的前提下，仅使用 `readelf -x .init_array` 与 `objdump -d -M intel` 定位出初始化全局对象 `g_packet` 的机器码地址，并指出在 `.bss` 中的哪个虚拟地址存放了 `g_packet`。

<details><summary>点击查看参考答案与解析</summary>

1. **查看 `.init_array` 提取初始化函数地址列表**：

```bash
readelf -x .init_array obj_O2_stripped
```

你会看到两个 8 字节小端指针：第 1 个通常指向默认的 `frame_dummy`，第 2 个（非零）就是编译单元的全局初始化函数地址（例如 `0x11d0` 或 `0x15a8`，视具体编译结果而定）。

2. **反汇编对应地址**：

```bash
objdump -d -M intel --start-address=0x<填你读出的地址> obj_O2_stripped | head -n 40
```

在反汇编结果中，你可以看到程序使用 `RIP` 相对寻址（`lea rdi, [rip+0x...]`）加载 `.bss` 节中的一个固定地址，并紧接着写入 `0x1`、`0x1001`、`0xf`、`0x6553f101` 以及 `"GLOBAL"` 等常量，最后调用 `__cxa_atexit@plt` 注册析构函数。那个被 `lea` 加载的 `.bss` 目标地址就是全局对象 `g_packet` 的真实位置。

</details>

<!-- NEXT_STEP_NAV_START -->
---

> ⬅️ 上一课：[课程导论：为什么现代 C++ 逆向与纯 C 截然不同](./01-re3011-00-01-about-the-class.md) ｜ 📖 [本课目录](./README.md) ｜ ➡️ 下一课：[在 IDA 中定义与重建 C++ 对象结构体](./03-re3011-02-01-defining-objects-in-ida.md)
