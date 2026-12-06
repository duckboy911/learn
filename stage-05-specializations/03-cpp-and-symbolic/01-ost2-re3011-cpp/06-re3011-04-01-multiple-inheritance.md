# 多重继承的对象内存布局与构造函数逆向（RE3011 04 01: Multiple Inheritance）

> 📍 **当前位置**：[首页](../../../README.md) › [🧭 通关向导](../../../LEARNING-PATH.md) › [阶段 5](../../README.md) › [方向目录](../README.md) › [5.3.1 现代 C++ 二进制逆向（OST2 RE3011）](./README.md) › 第 6 / 9 课

> | 项目 | 内容 |
> | :--- | :--- |
> | **所属阶段** | [阶段 5：细分方向进阶（6 大方向全深度展开）](../../README.md) |
> | **所属课程** | [5.3.1 OST2 — RE3011: 现代 C++ 二进制逆向](./README.md)（第 6 / 9 课） |
> | **原视频 / 课程直达** | [RE3011 04 01 Multiple Inheritance（YouTube）](https://www.youtube.com/watch?v=9gApF1fmDzY&list=PLUFkSN0XLZ-nHQqoXhGE2IJ0ldDSxOpz3&index=6) ｜ [OST2 官方课程主页](https://ost2.fyi/RE3011) |
> | **时长 / 章节范围** | 10:56（Section 04 — Multiple Inheritance，第 1 讲） |
> | **前置知识** | 单继承内存布局、虚函数表（`vptr`/`vtable`）与动态派发机制（`03 02 VirtualFunctionCalls`）、x86-64 指针算术与内存对齐、IDA Pro / Ghidra 嵌套结构体基础 |
> | **资料溯源与严谨度标注** | 基于本集原视频元数据与对应核心逆向技术原理编写，原样本逐帧细节与偏移请对照原视频；文中本地教学实验程序 `mi_demo.cpp` 与对比样本 `comp_check.cpp` 的类布局转储、汇编片段与 GDB 调试输出均在 Ubuntu 24.04 x86-64（GCC `g++ 13.3.0` + `GDB 15.0`）环境下编译实测验证，并同步对照 Windows MSVC x86/x64 表现差异 |

## 本节学习目标

1. 彻底理解 C++ **多重继承（Multiple Inheritance）** 在二进制层的对象内存排布规律：多个基类子对象如何按声明顺序依次平铺，以及为何单个对象内部会同时存在**主虚表指针（Primary `vptr`）**与**次虚表指针（Secondary `vptr`）**。
2. 掌握在构造函数与析构函数汇编中识别多重继承的核心指纹：`lea reg, [this + offset]` 偏移传参、多个基类构造/析构的顺序与逆序调用，以及紧随其后的**多处 `vptr` 同步覆写**。
3. 理解向非首基类（第二基类）**向上转型（Upcasting）**与静态向下转型时，编译器为何自动生成带**空指针保护（`nullptr` Guard）**的指针加减运算指令。
4. 能够在 IDA Pro 与 Ghidra 中精准区分**“多重继承”与“类成员组合（Composition）”**，并熟练运用**嵌套基类结构体**与 **Shifted Pointer（偏移指针）**还原多重继承反编译视图，为下一课学习多重继承虚调用（Thunk）奠定基础。

## 核心英文术语对照表

| 英文术语 | 中文含义 | 本课核心理解 |
| :--- | :--- | :--- |
| **Multiple Inheritance (MI)** | 多重继承 | 一个派生类同时继承两个或多个基类（如 `class MediaStream : public AudioSource, public VideoSource`） |
| **Base Class Subobject** | 基类子对象 | 完整派生类对象内部包含的各个基类数据与 `vptr` 切片，除首基类外其余均位于非零偏移处 |
| **Primary `vptr` / `vtable`** | 主虚表指针与主虚表 | 位于派生类偏移 `+0x00` 处的虚表指针，与第一个多态基类共享槽位并追加派生类新增虚函数 |
| **Secondary `vptr` / `vtable`** | 次虚表指针与次虚表 | 位于第二及后续多态基类子对象首地址（如 `+0x10`）处的虚表指针，为次基类视图提供专属槽位 |
| **`offset-to-top`** | 距对象顶部的偏移量 | Itanium ABI 虚表头部 `vptr - 0x10` 处的有符号整数；主虚表为 `0`，次虚表为负值（如 `-16`）以回溯完整对象首地址 |
| **Upcasting Adjustment** | 向上转型指针调整 | 将派生类指针隐式转换为第二基类指针时，编译器自动加上该子对象偏移量（同时保留 `nullptr` 不变） |
| **Downcasting Adjustment** | 向下转型指针回调 | 通过 `static_cast` 将第二基类指针转回派生类指针时，编译器自动减去子对象偏移量（同样带判空保护） |
| **Null-Pointer Guard (`cmove`)** | 空指针无分支保护 | GCC/Clang 在 `-O2` 下常用 `test rdi, rdi; cmove rax, rdx` 确保空指针加减偏移后仍返回 `0` |
| **Non-Virtual Thunk** | 非虚继承跳板函数 | 次虚表中指向的微型代理代码（`_ZThn16_...`），用于在进入派生类重写方法前将 `this` 指针减回 `+0x00`（下课精讲） |
| **Composition** | 类组合（成员对象） | 将其他类作为数据成员嵌入本类；内存布局与多重继承极像，但在构造函数中**不会覆写**成员对象的 `vptr` |
| **Shifted Pointer (`__shifted`)** | 偏移指针类型 | IDA Pro 专有类型标注语法（如 `BaseB *__shifted(Derived, 0x10)`），用于告知反编译器某指针指向大结构体内部偏移 |
| **RTTI `COL` Offset** | MSVC 完整对象定位器偏移 | Windows MSVC 环境下各独立 `vftable` 关联的 `Complete Object Locator` 内记录的正偏移（如 `0x10`），功能等价于 `offset-to-top` |

## 一、从单继承到多重继承：为什么对象不再只有一个起点？

在前两课学习的**单继承（Single Inheritance）**中，有一条非常舒适的“隐性默契”：
- 基类子对象永远排在偏移 `+0x00`；
- `Derived*` 和 `Base*` 指向**完全相同的内存地址**；
- 整个对象从头到尾只需要**一个 `vptr`**。

然而，一旦代码出现**多重继承（Multiple Inheritance）**——例如多媒体框架中的 `MediaStream` 同时继承自 `AudioSource` 和 `VideoSource`，或者 Windows COM 组件同时实现多个接口（`IUnknown`、`IPersist`、`IDispatch`）——这条默契就被彻底打破了！

原因非常朴素：**两个基类子对象不可能同时占据偏移 `+0x00`！**
如果 `AudioSource` 和 `VideoSource` 各自拥有自己的成员变量与虚函数表，而外部调用者又可能把一个 `MediaStream*` 当作 `AudioSource*` 或 `VideoSource*` 传给只认识单一基类的通用函数，编译器唯一的解法就是把两个基类子对象**按继承列表的声明顺序依次拼排**在 `MediaStream` 的内存中：

```mermaid
flowchart TD
    A["派生类对象 MediaStream 首地址 = this (+0x00)"] --> B["基类 1 子对象: AudioSource 位于 this + 0x00"]
    A --> C["基类 2 子对象: VideoSource 位于 this + 0x10"]
    A --> D["派生类自有成员: stream_id 位于 this + 0x20"]
    B --> E["主 vptr (+0x00) 指向 MediaStream 主虚表"]
    C --> F["次 vptr (+0x10) 指向 MediaStream 次虚表"]
    G["向上转型 AudioSource* a = ms"] --> B
    H["向上转型 VideoSource* v = ms (地址自动 +0x10)"] --> C
```

这张图揭示了逆向多重继承时的**三大核心现象**：
1. **多 `vptr` 共存**：只要有 $k$ 个基类包含虚函数，派生类对象体内就会嵌入 $k$ 个独立的 `vptr`（分布在不同偏移处）。
2. **指针地址随视角漂移**：同一个 `MediaStream` 对象，按 `AudioSource*` 观察地址是 `this + 0x00`，按 `VideoSource*` 观察地址却变成了 `this + 0x10`！
3. **构造与析构多段偏移传参**：`MediaStream` 构造函数调用 `AudioSource` 构造时传 `this`，调用 `VideoSource` 构造时则必须把 `this + 0x10` 当作 `VideoSource` 的 `this` 指针传入！

## 二、多重继承的内存布局与双 `vptr` 深度解剖

我们先来看一个清晰对齐的 64 位内存布局图（以 `MediaStream : public AudioSource, public VideoSource` 为例，总大小 `40` 字节）：

```text
+-------------------------------------------------------------------------+
| 堆上的 MediaStream 完整对象 (sizeof = 40 bytes / 0x28, align = 8)        |
+--------+----------------------------------------------------------------+
| +0x00  | primary_vptr = &_ZTV11MediaStream + 0x10  (8 B)  <-- MediaStream* / AudioSource*
| +0x08  | sample_rate  (uint32_t, AudioSource 成员) (4 B)                |
| +0x0C  | channels     (uint32_t, AudioSource 成员) (4 B)                |
+--------+==================== AudioSource 子对象结束 (16 B) =============+
| +0x10  | secondary_vptr = &_ZTV11MediaStream + 0x48 (8 B) <-- VideoSource* 指向这里！
| +0x18  | width        (uint32_t, VideoSource 成员) (4 B)                |
| +0x1C  | height       (uint32_t, VideoSource 成员) (4 B)                |
+--------+==================== VideoSource 子对象结束 (16 B) =============+
| +0x20  | stream_id    (uint64_t, MediaStream 自有) (8 B)                |
+--------+----------------------------------------------------------------+
```

再把目光投向只读段中的虚函数表！在 **Itanium C++ ABI（GCC / Clang）** 中，编译器并不会为 `MediaStream` 生成两张零散的符号，而是把**主虚表**和**次虚表**背靠背打包在同一个符号 `_ZTV11MediaStream`（称为 **Vtable Group**）里：

```text
+-----------------------------------------------------------------------------+
| _ZTV11MediaStream (共 12 个 8 字节表项 = 96 字节)                            |
+------------+----------------------------------------------------------------+
| +0x00 (0)  | 0x0000000000000000    (主表 offset-to-top = 0)                  |
| +0x08 (8)  | &_ZTI11MediaStream    (主表 RTTI typeinfo 指针)                 |
+------------+------------------------- primary_vptr 指向此处 (+0x10) ---------+
| +0x10 (16) | MediaStream::~MediaStream [D1: Complete Destructor]            |
| +0x18 (24) | MediaStream::~MediaStream [D0: Deleting Destructor]            |
| +0x20 (32) | MediaStream::play_audio   (重写自 AudioSource)                  |
| +0x28 (40) | MediaStream::render_frame (派生类也重写了 VideoSource 的方法)    |
| +0x30 (48) | MediaStream::sync_av      (派生类新增虚函数，追加在主表末尾)     |
+------------+================================================================+
| +0x38 (56) | 0xfffffffffffffff0    (次表 offset-to-top = -16 = -0x10！)      |
| +0x40 (64) | &_ZTI11MediaStream    (次表 RTTI typeinfo，与主表完全相同！)    |
+------------+------------------------- secondary_vptr 指向此处 (+0x48) -------+
| +0x48 (72) | _ZThn16_N11MediaStreamD1Ev          (non-virtual thunk -> D1)  |
| +0x50 (80) | _ZThn16_N11MediaStreamD0Ev          (non-virtual thunk -> D0)  |
| +0x58 (88) | _ZThn16_N11MediaStream12render_frameEv (thunk -> render_frame) |
+------------+----------------------------------------------------------------+
```

这个结构里藏着两个极其重要的跨平台 ABI 对照知识点：

| 对比维度 | Linux / macOS（GCC / Clang，Itanium ABI） | Windows（MSVC，x64 / x86） |
| :--- | :--- | :--- |
| **主/次虚表组织方式** | 合并存储在同一个 `_ZTV` 符号中，主表在 `+0x10`，次表在后续偏移（如 `+0x48`） | 拆分为多个独立只读符号：`MediaStream::'vftable'{for 'AudioSource'}` 与 `MediaStream::'vftable'{for 'VideoSource'}` |
| **次基类回溯偏移标识** | 次表头部 `vptr - 0x10` 存放**负整数** `offset-to-top`（如 `-16`，补码 `0xfffffffffffffff0`） | 次表关联的 `RTTI Complete Object Locator` 中 `offset` 字段存放**正整数**（如 `+0x10`） |
| **派生类新增虚函数放哪** | 追加在**主虚表**末尾（`sync_av` 位于主表 `+0x30`），次虚表仅保留次基类的槽位 | 同样追加在**第一个基类的主虚表**末尾，次基类 `vftable` 仅包含次基类声明的虚函数 |
| **非虚基类排在最前时** | 若 `Base1` 无虚函数而 `Base2` 有虚函数，Itanium ABI 会**优先把第一个有虚函数的基类提升为主基类**放到 `+0x00`（即首基类无虚表、后续直接非虚基类拥有虚表时的 Itanium ABI primary base 选取规则） | MSVC 同样可能调整含 `vfptr` 基类的位置或插入独立 `vfptr`，具体以构造函数写入偏移为准 |

> [!TIP]
> **逆向视角衔接：用 `offset-to-top` 和共享 RTTI 一秒锁定多重继承！**
> 在 Linux ELF 无符号二进制里浏览 `.data.rel.ro` 时，如果你看到一块连续数据区里出现了**同一个 `typeinfo` 地址重复出现两次**，第一次前面的 8 字节是 `0x0`，第二次前面的 8 字节是 `0xfffffffffffffff0`（`-16`）或 `0xffffffffffffffe0`（`-32`）之类的较小负整数，恭喜你——你**无需看任何一行代码**就已经 100% 确认这是一个多重继承类，且直接读出了次基类子对象的精确偏移（`|offset-to-top|`）！

## 三、完整可复现实验：构造/析构链、双 `vptr` 覆写与指针偏移实测

下面我们编写并编译 `mi_demo.cpp`，在本地彻底验证多重继承的每一个底层细节。

### 3.1 实验源码（`mi_demo.cpp`）

```cpp
// mi_demo.cpp：演示多重继承内存布局、构造/析构顺序、双 vptr 写入与指针偏移调整
#include <cstdio>
#include <cstdint>

class AudioSource {
protected:
    uint32_t sample_rate;   // 相对 AudioSource +0x08
    uint32_t channels;      // 相对 AudioSource +0x0C

public:
    AudioSource(uint32_t rate, uint32_t ch) : sample_rate(rate), channels(ch) {
        std::printf("[AudioSource::ctor] this=%p rate=%u ch=%u\n",
                    (void*)this, sample_rate, channels);
    }

    virtual ~AudioSource() {
        std::printf("[AudioSource::dtor] this=%p\n", (void*)this);
    }

    virtual void play_audio() {
        std::printf("[AudioSource::play_audio] rate=%u\n", sample_rate);
    }
};

class VideoSource {
protected:
    uint32_t width;         // 相对 VideoSource +0x08
    uint32_t height;        // 相对 VideoSource +0x0C

public:
    VideoSource(uint32_t w, uint32_t h) : width(w), height(h) {
        std::printf("[VideoSource::ctor] this=%p %ux%u\n",
                    (void*)this, width, height);
    }

    virtual ~VideoSource() {
        std::printf("[VideoSource::dtor] this=%p\n", (void*)this);
    }

    virtual void render_frame() {
        std::printf("[VideoSource::render_frame] %ux%u\n", width, height);
    }
};

// 多重继承：按声明顺序依次排列 AudioSource (+0x00)、VideoSource (+0x10)、stream_id (+0x20)
class MediaStream : public AudioSource, public VideoSource {
private:
    uint64_t stream_id;     // 偏移 +0x20

public:
    MediaStream(uint32_t rate, uint32_t ch, uint32_t w, uint32_t h, uint64_t id)
        : AudioSource(rate, ch), VideoSource(w, h), stream_id(id) {
        std::printf("[MediaStream::ctor] this=%p stream_id=0x%llx\n",
                    (void*)this, (unsigned long long)stream_id);
    }

    ~MediaStream() override {
        std::printf("[MediaStream::dtor] this=%p\n", (void*)this);
    }

    void play_audio() override {
        std::printf("[MediaStream::play_audio] id=0x%llx rate=%u\n",
                    (unsigned long long)stream_id, sample_rate);
    }

    void render_frame() override {
        std::printf("[MediaStream::render_frame] id=0x%llx %ux%u\n",
                    (unsigned long long)stream_id, width, height);
    }

    // 派生类新增虚函数：将追加在主虚表末尾
    virtual void sync_av() {
        std::printf("[MediaStream::sync_av] id=0x%llx\n",
                    (unsigned long long)stream_id);
    }
};

// 向上转型到第二基类：编译器自动生成带空指针检查的 +0x10 偏移
__attribute__((noinline))
VideoSource* upcast_to_video(MediaStream* ms) {
    return ms;
}

// 从第二基类静态向下转型回派生类：编译器自动生成带空指针检查的 -0x10 回调
__attribute__((noinline))
MediaStream* downcast_from_video(VideoSource* vs) {
    return static_cast<MediaStream*>(vs);
}

int main() {
    MediaStream* ms = new MediaStream(48000, 2, 1920, 1080, 0xCAFEBABE1234ULL);

    AudioSource* a_ptr = ms;                   // 偏移 +0
    VideoSource* v_ptr = upcast_to_video(ms);  // 偏移 +16 (+0x10)
    VideoSource* null_v = upcast_to_video(nullptr); // 必须保持 nullptr，绝不能变成 0x10！
    MediaStream* back_ms = downcast_from_video(v_ptr);

    std::printf("sizeof(AudioSource) = %zu\n", sizeof(AudioSource));
    std::printf("sizeof(VideoSource) = %zu\n", sizeof(VideoSource));
    std::printf("sizeof(MediaStream) = %zu\n", sizeof(MediaStream));
    std::printf("MediaStream* = %p\n", (void*)ms);
    std::printf("AudioSource* = %p (delta = %+td)\n",
                (void*)a_ptr, (char*)a_ptr - (char*)ms);
    std::printf("VideoSource* = %p (delta = %+td)\n",
                (void*)v_ptr, (char*)v_ptr - (char*)ms);
    std::printf("null upcast  = %p\n", (void*)null_v);
    std::printf("downcast     = %p (matches ms: %d)\n",
                (void*)back_ms, back_ms == ms);

    a_ptr->play_audio();
    v_ptr->render_frame();

    delete ms;
    return 0;
}
```

### 3.2 编译运行与编译器类布局转储验证

```bash
g++ -O0 -g -fno-inline -fdump-lang-class -o mi_demo mi_demo.cpp
g++ -O2 -fno-inline -o mi_demo_o2 mi_demo.cpp
./mi_demo
```

实测终端输出（注意观察 `VideoSource` 构造与析构打印的 `this` 地址与 `AudioSource` 相差正好 `0x10`！）：

```text
[AudioSource::ctor] this=0x5bfbd79d12b0 rate=48000 ch=2
[VideoSource::ctor] this=0x5bfbd79d12c0 1920x1080
[MediaStream::ctor] this=0x5bfbd79d12b0 stream_id=0xcafebabe1234
sizeof(AudioSource) = 16
sizeof(VideoSource) = 16
sizeof(MediaStream) = 40
MediaStream* = 0x5bfbd79d12b0
AudioSource* = 0x5bfbd79d12b0 (delta = +0)
VideoSource* = 0x5bfbd79d12c0 (delta = +16)
null upcast  = (nil)
downcast     = 0x5bfbd79d12b0 (matches ms: 1)
[MediaStream::play_audio] id=0xcafebabe1234 rate=48000
[MediaStream::render_frame] id=0xcafebabe1234 1920x1080
[MediaStream::dtor] this=0x5bfbd79d12b0
[VideoSource::dtor] this=0x5bfbd79d12c0
[AudioSource::dtor] this=0x5bfbd79d12b0
```

查看 `mi_demo.cpp.001l.class` 中 `MediaStream` 的转储记录：

```text
Class MediaStream
   size=40 align=8
   base size=40 base align=8
MediaStream (0x0x70d5a6881000) 0
    vptr=((& MediaStream::_ZTV11MediaStream) + 16)
AudioSource (0x0x70d5a6880060) 0
      primary-for MediaStream (0x0x70d5a6881000)
VideoSource (0x0x70d5a68800c0) 16
      vptr=((& MediaStream::_ZTV11MediaStream) + 72)
```

### 3.3 构造函数与析构函数汇编指纹剖析

运行 `objdump -d -M intel -C mi_demo`，聚焦 `MediaStream::MediaStream` 的核心指令序列——这是多重继承最具代表性的静态逆向签名：

```nasm
00000000000015f0 <MediaStream::MediaStream(unsigned int, unsigned int, unsigned int, unsigned int, unsigned long)>:
    ; ...（栈帧建立与参数保存，[rbp-0x18] 保存 MediaStream 的 this 指针）...

    ; [阶段 1] 构造第 1 基类 AudioSource：直接传入 this (+0x00)
    1612: mov    rax, QWORD PTR [rbp-0x18]       ; rax = this
    1616: mov    edx, DWORD PTR [rbp-0x20]       ; 参数 3: channels
    1619: mov    ecx, DWORD PTR [rbp-0x1c]       ; 参数 2: sample_rate
    161c: mov    esi, ecx
    161e: mov    rdi, rax                        ; rdi = this + 0x00
    1621: call   13e8 <AudioSource::AudioSource(unsigned int, unsigned int)>

    ; [阶段 2] 构造第 2 基类 VideoSource：关键指纹！计算并传入 this + 0x10
    1626: mov    rax, QWORD PTR [rbp-0x18]       ; rax = this
    162a: lea    rcx, [rax+0x10]                 ; 计算 VideoSource 子对象起始地址: this + 0x10
    162e: mov    edx, DWORD PTR [rbp-0x28]       ; 参数 3: height
    1631: mov    eax, DWORD PTR [rbp-0x24]       ; 参数 2: width
    1634: mov    esi, eax
    1636: mov    rdi, rcx                        ; rdi = this + 0x10
    1639: call   14e8 <VideoSource::VideoSource(unsigned int, unsigned int)>

    ; [阶段 3] 同时覆写主 vptr (+0x00) 与次 vptr (+0x10) —— 多重继承的铁证！
    163e: lea    rdx, [rip+0x2653]               ; 加载 <vtable for MediaStream+0x10> (主虚表)
    1645: mov    rax, QWORD PTR [rbp-0x18]
    1649: mov    QWORD PTR [rax], rdx            ; 写入主 vptr 到 [this + 0x00]
    164c: lea    rdx, [rip+0x267d]               ; 加载 <vtable for MediaStream+0x48> (次虚表)
    1653: mov    rax, QWORD PTR [rbp-0x18]
    1657: mov    QWORD PTR [rax+0x10], rdx       ; 写入次 vptr 到 [this + 0x10]！

    ; [阶段 4] 初始化派生类自有成员 stream_id (+0x20)
    165b: mov    rax, QWORD PTR [rbp-0x18]
    165f: mov    rdx, QWORD PTR [rbp-0x30]
    1663: mov    QWORD PTR [rax+0x20], rdx       ; [this + 0x20] = stream_id
```

再对照 `MediaStream::~MediaStream`（完整析构函数 D2），可以清晰看到**完全镜像的逆序拆解**：

```nasm
00000000000016ca <MediaStream::~MediaStream()>:
    16d6: mov    QWORD PTR [rbp-0x8], rdi
    16da: lea    rdx, [rip+0x25b7]               ; 重新写回主 vptr -> [this + 0x00]
    16e5: mov    QWORD PTR [rax], rdx
    16e8: lea    rdx, [rip+0x25e1]               ; 重新写回次 vptr -> [this + 0x10]
    16f3: mov    QWORD PTR [rax+0x10], rdx
    ; ...（执行 MediaStream 析构函数体 printf）...
    1712: mov    rax, QWORD PTR [rbp-0x8]
    1716: add    rax, 0x10                       ; 先析构第 2 基类：传入 this + 0x10！
    171a: mov    rdi, rax
    171d: call   154c <VideoSource::~VideoSource()>
    1722: mov    rax, QWORD PTR [rbp-0x8]
    1726: mov    rdi, rax                        ; 再析构第 1 基类：传入 this + 0x00！
    1729: call   144c <AudioSource::~AudioSource()>
```

### 3.4 向上/向下转型汇编实测：无分支空指针保护（`cmove`）

查看 `mi_demo_o2` 中 `upcast_to_video` 与 `downcast_from_video` 的优化汇编，你会感叹编译器对边界安全的严谨处理：

```nasm
0000000000001330 <upcast_to_video(MediaStream*)>:
    1330: endbr64
    1334: xor    edx, edx                        ; edx = 0（准备 nullptr 兜底值）
    1336: lea    rax, [rdi+0x10]                 ; 先投机计算 ms + 0x10
    133a: test   rdi, rdi                        ; 判断输入指针 ms 是否为 nullptr
    133d: cmove  rax, rdx                        ; 若 ms == nullptr，则将 rax 覆盖回 0！
    1341: ret

0000000000001350 <downcast_from_video(VideoSource*)>:
    1350: endbr64
    1354: xor    edx, edx                        ; edx = 0
    1356: lea    rax, [rdi-0x10]                 ; 先投机计算 vs - 0x10（回调回 MediaStream 首地址）
    135a: test   rdi, rdi                        ; 判断输入指针 vs 是否为 nullptr
    135d: cmove  rax, rdx                        ; 若 vs == nullptr，返回 nullptr！
    1361: ret
```

### 3.5 GDB 内存转储：亲眼验证 40 字节对象与两张虚表

我们在 `main` 中对象构造完毕后用 GDB 检查 `ms` 指向的 5 个 64 位字（共 40 字节）与两个 `vptr` 指向的虚表：

```bash
gdb -q -batch \
  -ex "b mi_demo.cpp:100" \
  -ex "run" \
  -ex "x/5gx ms" \
  -ex "x/7a *(void**)ms - 16" \
  -ex "x/5a *(void**)((char*)ms + 0x10) - 16" \
  -ex "info vtbl ms" \
  ./mi_demo
```

实测 GDB 输出（每字节精准对应结构体成员）：

```text
=== MediaStream raw memory (5 qwords = 40 bytes) ===
0x55555556b2b0: 0x0000555555557c98   0x000000020000bb80   <-- +0x00 primary_vptr | +0x08 rate=48000(0xbb80), ch=2
0x55555556b2c0: 0x0000555555557cd0   0x0000043800000780   <-- +0x10 secondary_vptr | +0x18 w=1920(0x780), h=1080(0x438)
0x55555556b2d0: 0x0000cafebabe1234                        <-- +0x20 stream_id

=== Primary vptr @ ms+0x00 (向前退 16 字节以查看元数据头) ===
0x555555557c88 <_ZTV11MediaStream>:    0x0                0x555555557d38 <_ZTI11MediaStream>
0x555555557c98 <_ZTV11MediaStream+16>: 0x5555555556ca <_ZN11MediaStreamD2Ev>   0x55555555573c <_ZN11MediaStreamD0Ev>
0x555555557ca8 <_ZTV11MediaStream+32>: 0x555555555776 <_ZN11MediaStream10play_audioEv>   0x5555555557b0 <_ZN11MediaStream12render_frameEv>
0x555555557cb8 <_ZTV11MediaStream+48>: 0x5555555557fa <_ZN11MediaStream7sync_avEv>

=== Secondary vptr @ ms+0x10 (向前退 16 字节以查看元数据头) ===
0x555555557cc0 <_ZTV11MediaStream+56>: 0xfffffffffffffff0 0x555555557d38 <_ZTI11MediaStream>
0x555555557cd0 <_ZTV11MediaStream+72>: 0x555555555731 <_ZThn16_N11MediaStreamD1Ev>   0x55555555576b <_ZThn16_N11MediaStreamD0Ev>
0x555555557ce0 <_ZTV11MediaStream+88>: 0x5555555557f0 <_ZThn16_N11MediaStream12render_frameEv>

=== GDB info vtbl ===
vtable for 'MediaStream' @ 0x555555557c98 (subobject @ 0x55555556b2b0):
[0]: 0x5555555556ca <MediaStream::~MediaStream()>
[1]: 0x55555555573c <MediaStream::~MediaStream()>
[2]: 0x555555555776 <MediaStream::play_audio()>
[3]: 0x5555555557b0 <MediaStream::render_frame()>
[4]: 0x5555555557fa <MediaStream::sync_av()>

vtable for 'VideoSource' @ 0x555555557cd0 (subobject @ 0x55555556b2c0):
[0]: 0x555555555731 <non-virtual thunk to MediaStream::~MediaStream()>
[1]: 0x55555555576b <non-virtual thunk to MediaStream::~MediaStream()>
[2]: 0x5555555557f0 <non-virtual thunk to MediaStream::render_frame()>
```

> [!TIP]
> **承上启下预告：次虚表里的 `non-virtual thunk` 究竟在做什么？**
> 注意观察上面次虚表槽位 `[2]` 的符号名：`_ZThn16_N11MediaStream12render_frameEv`（`non-virtual thunk to MediaStream::render_frame()`）！想一想：当 `main()` 执行 `v_ptr->render_frame()` 时，传入的 `RDI` 是 `v_ptr`（即 `ms + 0x10`），可是 `MediaStream::render_frame()` 函数体内部访问 `stream_id` 时用的是 `[rdi + 0x20]`，它期待的 `RDI` 必须是 `ms + 0x00`！这中间相差的 16 字节（`0x10`）正是靠这个微型跳板函数（Thunk）在真正进入函数体前把 `rdi` 减去 `0x10` 来修正的——下一课（`04 02 Multiple Inheritance Virtual Call 1`）将专门深入拆解 Thunk 的汇编实现与逆向还原！

## 四、逆向实战：区分“多重继承”与“类组合”，并在 IDA / Ghidra 中精确建模

### 4.1 关键鉴别：多重继承（Multiple Inheritance）vs 类成员组合（Composition）

初学者在逆向 C++ 二进制时最容易掉进的一个大坑，是看到某个构造函数先后调用了 `A::A(this)` 和 `B::B(this + 0x10)`，就草率断定它是多重继承——但实际上，**组合（`class Composed { A member_a; B member_b; uint64_t c; };`）也会产生几乎一模一样的基类/成员构造偏移调用！**

我们在本地编译一份极简组合代码 `comp_check.cpp` 来做直接对比：

```cpp
// comp_check.cpp：类成员组合对比样本
struct A { virtual ~A() {} virtual void fa() {} uint64_t a = 1; };
struct B { virtual ~B() {} virtual void fb() {} uint64_t b = 2; };
struct Composed {
    A member_a;   // 偏移 +0x00
    B member_b;   // 偏移 +0x10
    uint64_t c = 3; // 偏移 +0x20
    Composed() {}
};
```

实测 `objdump -d -M intel -C comp_check` 输出的 `Composed::Composed()` 汇编：

```nasm
00000000000012d0 <Composed::Composed()>:
    12e0: mov    rax, QWORD PTR [rbp-0x8]
    12e4: mov    rdi, rax                        ; 构造 member_a @ this + 0x00
    12e7: call   127c <A::A()>
    12ec: mov    rax, QWORD PTR [rbp-0x8]
    12f0: add    rax, 0x10                       ; 构造 member_b @ this + 0x10
    12f4: mov    rdi, rax
    12f7: call   12a6 <B::B()>
    12fc: mov    rax, QWORD PTR [rbp-0x8]
    1300: mov    QWORD PTR [rax+0x20], 0x3       ; 直接初始化自有字段 c，没有任何 vptr 覆写！
    1309: leave
    130a: ret
```

对比立判高下！记住下面这张**铁律鉴别表**：

| 判别特征 | 多重继承（`class D : public A, public B`） | 类成员组合（`class C { A a; B b; }`） |
| :--- | :--- | :--- |
| **调用 `A::ctor(this)` 与 `B::ctor(this+0x10)`** | 有 | 有（完全相同，**不能单独作为依据**） |
| **外层构造函数是否覆写 `[this+0x00]` 与 `[this+0x10]` 的 `vptr`** | **必定覆写**为 `D` 的主虚表和次虚表！ | **绝不覆写**，`member_a` 永远保持 `A` 的 `vptr`，`member_b` 永远保持 `B` 的 `vptr` |
| **是否存在共享 RTTI 与负 `offset-to-top` 的次虚表** | 有（且次虚表包含指向 `D` 方法的 thunk） | 无，`A` 与 `B` 的虚表各自独立且 `offset-to-top` 均为 `0` |
| **向上转型（指针 `+0x10` / `-0x10` 与 `cmove`）** | 频繁出现在接口传递与 `static_cast` 中 | 仅在显式取成员地址 `&obj->member_b` 时出现，极少出现 `static_cast` 反向减偏移 |

> [!WARNING]
> **避坑指南：绝对不要用 C 风格的 `reinterpret_cast` 或暴力强转绕过多重继承指针偏移！**
> 在逆向和阅读漏洞代码时，如果发现某程序把 `MediaStream*` 先转成 `void*`，再直接把该 `void*` 强制解释为 `VideoSource*`（即跳过了编译器的 `+0x10` 偏移调整），程序就会把 `AudioSource` 的 `vptr` 与字段误当成 `VideoSource` 来读取和虚调用，引发严重的**类型混淆（Type Confusion）**安全缺陷！在安全审计中，多重继承与 `void*` 回调参数混用是高频高危审计点。

### 4.2 在 IDA Pro / Ghidra 中优雅建模多重继承类

在 IDA Pro（Local Types）或 Ghidra（Data Type Manager）中还原多重继承结构体时，**最佳实践是按“子对象嵌套（Nested Struct）”分层建模**，而不是把所有成员扁平地摊在一个大结构体里：

```c
// 步骤 1：先分别定义两个基类的虚表与基类结构体
struct AudioSource;
struct AudioSource_vtbl {
    void (__fastcall *dtor_d1)(AudioSource *this);
    void (__fastcall *dtor_d0)(AudioSource *this);
    void (__fastcall *play_audio)(AudioSource *this);
};
struct AudioSource {
    AudioSource_vtbl *vptr; // +0x00
    unsigned int sample_rate; // +0x08
    unsigned int channels;    // +0x0C
};

struct VideoSource;
struct VideoSource_vtbl {
    void (__fastcall *dtor_d1)(VideoSource *this);
    void (__fastcall *dtor_d0)(VideoSource *this);
    void (__fastcall *render_frame)(VideoSource *this);
};
struct VideoSource {
    VideoSource_vtbl *vptr; // +0x00 (相对 VideoSource 自身)
    unsigned int width;     // +0x08
    unsigned int height;    // +0x0C
};

// 步骤 2：定义派生类结构体，直接嵌套两个基类子对象！
struct MediaStream {
    AudioSource base_audio; // +0x00 ~ +0x0F (总计 16 字节)
    VideoSource base_video; // +0x10 ~ +0x1F (总计 16 字节)
    unsigned long long stream_id; // +0x20 ~ +0x27 (8 字节，整体 sizeof = 40)
};
```

建模完成后，在 IDA 反编译视图里把 `MediaStream::MediaStream` 的首参设为 `MediaStream *this`，伪代码就会自动呈现极高的语义清晰度：

```c
// 在 IDA 中完成嵌套结构体建模后的构造函数伪代码效果
void __fastcall MediaStream::MediaStream(
    MediaStream *this, unsigned int rate, unsigned int ch,
    unsigned int w, unsigned int h, unsigned long long id)
{
    AudioSource::AudioSource(&this->base_audio, rate, ch);
    VideoSource::VideoSource(&this->base_video, w, h);
    this->base_audio.vptr = (AudioSource_vtbl *)&MediaStream_primary_vtbl;
    this->base_video.vptr = (VideoSource_vtbl *)&MediaStream_secondary_vtbl;
    this->stream_id = id;
}
```

> [!TIP]
> **逆向视角衔接：IDA Pro 进阶神器——Shifted Pointer（偏移指针）**
> 当你在分析某个接收 `VideoSource *`（实际指向 `MediaStream + 0x10`）的函数，并且发现函数内部做了 `*(ptr - 0x10)` 或 `*(ptr + 0x10)` 越界访问 `MediaStream` 的兄弟成员（如 `stream_id`）时，可以在 IDA 中按 `Y` 将变量类型设为 **`VideoSource *__shifted(MediaStream, 0x10)`**！设置后，Hex-Rays 会自动把丑陋的 `*((_QWORD *)v1 + 2)` 优雅地还原为 `ADJ(v1)->stream_id`，极大提升多重继承代码的阅读效率。

## 课后动手小练习

### 练习 1：从未知构造函数汇编推算类继承关系与内存布局
你在分析一个无符号 64 位 Linux ELF 程序时，在 `sub_402100` 构造函数中发现如下关键汇编：

```nasm
sub_402100:
    push   rbx
    mov    rbx, rdi                 ; 保存 this
    call   sub_401800               ; 调用构造函数 A(this)
    lea    rdi, [rbx + 0x18]        ; 传入 this + 0x18
    call   sub_401920               ; 调用构造函数 B(this + 0x18)
    lea    rax, [rip + 0x2a00]      ; 地址 0x404b10
    mov    qword ptr [rbx], rax
    lea    rax, [rip + 0x2a28]      ; 地址 0x404b40
    mov    qword ptr [rbx + 0x18], rax
    mov    dword ptr [rbx + 0x28], 0x1
    pop    rbx
    ret
```

请推断：
1. `sub_402100` 属于多重继承还是类成员组合？依据是什么？
2. 第 1 基类 `A` 和第 2 基类 `B` 的对象大小（含对齐）大约分别是多少字节？
3. 在只读数据区地址 `0x404b40 - 0x10`（即 `0x404b30`）处存放的 64 位数值最可能是多少？

<details><summary>点击查看参考答案与解析</summary>

1. **属于多重继承**。核心依据是调用完 `sub_401800(this)` 和 `sub_401920(this + 0x18)` 之后，外层构造函数紧接着向 `[rbx + 0x00]` 和 `[rbx + 0x18]` **两处同时覆写了新的虚表指针**（`0x404b10` 和 `0x404b40`，且二者相距仅 `0x30` 字节，符合 Itanium ABI 同一个 `_ZTV` Vtable Group 中主表紧邻次表的特征）。如果是组合，外层构造函数绝不会覆写成员对象的 `vptr`。
2. **基类大小推算**：
   - 基类 `B` 起始于 `this + 0x18`，说明第 1 基类 `A` 占用了 `+0x00 ~ +0x17`，因此 `sizeof(A) == 0x18`（**24 字节**，若无空基类/尾部复用优化）。
   - 派生类自身成员写入 `[rbx + 0x28]`，说明第 2 基类 `B` 占用了 `+0x18 ~ +0x27`，因此 `sizeof(B) == 0x28 - 0x18 = 0x10`（**16 字节**）。
3. **`0x404b30` 处的数值**：由于 `0x404b40` 是偏移 `+0x18`（24 字节）处次基类的次虚表指针，根据 Itanium C++ ABI，`secondary_vptr - 0x10` 存放 `offset-to-top = -0x18`（十进制 `-24`），其 64 位十六进制补码表示为 **`0xffffffffffffffe8`**。

</details>

### 练习 2：手写实测“无虚函数第一基类 + 有虚函数第二基类”的布局反转现象
修改本文 3.1 节的 `mi_demo.cpp`，删除 `AudioSource` 中的所有 `virtual` 关键字（使其成为纯数据非多态基类，并同步移除 `MediaStream::play_audio()` 后的 `override` 关键字），同时保留 `VideoSource` 的虚函数。使用 `g++ -O0 -g -fdump-lang-class` 重新编译并运行，观察：
1. `AudioSource*` 与 `VideoSource*` 相对 `MediaStream*` 的偏移量（`delta`）发生了什么意想不到的变化？
2. 为什么 GCC 会做出这样的布局决策？

<details><summary>点击查看参考答案与解析</summary>

1. **实测现象**：你会惊奇地发现 `VideoSource*` 的偏移变成了 **`+0`**（占领了对象首地址），而原本写在继承列表第一位的非多态基类 `AudioSource*` 反而被挪到了后面（如 **`+16` / `+0x10`**）！且整个 `MediaStream` 对象现在只剩 **1 个 `vptr`**，总大小也从 `40` 字节缩减为 `32` 字节。
2. **底层原因（Itanium C++ ABI 主基类选取规则）**：Itanium C++ ABI 规定，在多重继承中若多个非虚基类里存在带虚表的基类，编译器会优先选取**第一个拥有虚表的非虚基类**作为**主基类（Primary Base Class）**放置在偏移 `+0x00`，让派生类直接复用它的 `vptr`，从而省去额外分配一个主 `vptr` 的 8 字节开销并避免不必要的次虚表 thunk。逆向分析时切记：**C++ 源码里的继承声明顺序并不总是等同于最终二进制里的内存顺序，务必以构造函数的 `this` 偏移实测为准！**

</details>

### 练习 3：思考题——如果 `MediaStream` 继承了 3 个多态基类，析构顺序与指针调整如何变化？
假设声明 `class Triple : public Base1, public Base2, public Base3`，三个基类大小均为 `16` 字节且各有虚函数。请写出：
1. `Triple` 构造函数与析构函数中分别调用三个基类构造/析构函数的先后顺序及传入的 `this` 偏移；
2. `Triple` 对应的 Itanium ABI `_ZTV` 中共有几个 `offset-to-top` 字段，它们的值分别是多少？

<details><summary>点击查看参考答案与解析</summary>

1. **构造与析构顺序及偏移**：
   - **构造顺序**（严格按基类声明从左到右）：
     1. `Base1::Base1(this + 0x00)`
     2. `Base2::Base2(this + 0x10)`
     3. `Base3::Base3(this + 0x20)`
     4. 随后依次覆写 `[this + 0x00]`、`[this + 0x10]`、`[this + 0x20]` 三个 `vptr`，再初始化 `Triple` 自有成员。
   - **析构顺序**（严格逆序，后构造的先析构）：
     1. 恢复三个 `vptr` 并执行 `Triple` 析构体；
     2. `Base3::~Base3(this + 0x20)`
     3. `Base2::~Base2(this + 0x10)`
     4. `Base1::~Base1(this + 0x00)`
2. **`offset-to-top` 字段**：`_ZTV6Triple` 内将包含 **3 段虚表**（1 个主虚表 + 2 个次虚表），对应的 3 个 `offset-to-top` 值依次为：**`0`**、`0xfffffffffffffff0`（**`-16`**）以及 `0xffffffffffffffe0`（**`-32`**）。

</details>

<!-- NEXT_STEP_NAV_START -->
---

> ⬅️ 上一课：[虚函数调用与动态派发逆向分析](./05-re3011-03-02-virtualfunctioncalls.md) ｜ 📖 [本课目录](./README.md) ｜ ➡️ 下一课：[多继承虚函数调用（上）：多 vptr 布局、次级基类指针转型与虚表派发路径](./07-re3011-04-02-multiple-inheritance-virtual-call-1.md)
