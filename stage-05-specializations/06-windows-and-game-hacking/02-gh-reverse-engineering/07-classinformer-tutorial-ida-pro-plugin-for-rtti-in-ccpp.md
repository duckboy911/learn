# ClassInformer 插件实战：用 IDA Pro 解析 C++ RTTI 还原类继承与虚表（ClassInformer Tutorial - IDA Pro Plugin for RTTI in C++）

> 📍 **当前位置**：[首页](../../../README.md) › [🧭 通关向导](../../../LEARNING-PATH.md) › [阶段 5](../../README.md) › [方向目录](../README.md) › [5.6.3 引擎与网络封包逆向（GH RE）](./README.md) › 第 7 / 10 课

> | 项目 | 内容 |
> | :--- | :--- |
> | **所属阶段** | [阶段 5：细分方向进阶（6 大方向全深度展开）](../../README.md) |
> | **所属课程** | [5.6.2 Guided Hacking — Reverse Engineering 核心专题（已去重）](./README.md)（第 7 / 10 课） |
> | **原视频 / 课程直达** | [YouTube: ClassInformer Tutorial - IDA Pro Plugin for RTTI in C++](https://www.youtube.com/watch?v=-eEmJqtDCag&list=PLGEEAO6lKluw&index=7) ｜ [Guided Hacking 配套教程](https://guidedhacking.com/threads/classinformer-tutorial-run-time-type-information-tutorial-rtti.14819/) |
> | **时长 / 章节范围** | 4:33（C++ RTTI 底层原理、IDA Pro ClassInformer 插件部署与虚表/类继承还原全流程） |
> | **前置知识** | C++ 类继承与虚函数基础、虚表（vtable）与虚表指针（vptr）概念、IDA Pro 静态反汇编与交叉引用（Xrefs） |
> | **资料溯源与严谨度标注** | 基于本集原视频元数据与对应核心逆向技术原理编写，原样本逐帧细节与偏移请对照原视频；文中本地白盒对照实验基于 Linux x86-64（GCC 13.3 + GNU Binutils）实测验证，MSVC RTTI 结构体布局严格依据公开 Windows C++ ABI 规范还原 |

## 本节学习目标

学完本课后，你将能够：

1. 准确理解 C++ **RTTI（Run-Time Type Information，运行时类型信息）** 的语言级用途，以及为什么它与字符串并列为 C++ 静态逆向中最具信息密度的“破局锚点”。
2. 清晰绘制 **Windows MSVC ABI** 下虚表与 RTTI 的四层链式元数据关系（`vtable[-1]` → `RTTICompleteObjectLocator` → `TypeDescriptor` 与 `RTTIClassHierarchyDescriptor`），并区分 32 位 VA 与 64 位 RVA 寻址差异。
3. 掌握在 **IDA Pro** 中部署、运行并解读 **ClassInformer** 插件输出的标准工作流，能沿着“类名 → 虚表 → 交叉引用 → 构造函数”闭环快速定位目标类与成员变量偏移。
4. 能够通过本地白盒编译实验验证开启/关闭 RTTI（`/GR-` 或 `-fno-rtti`）对二进制产物的实际影响，并从软件工程与安全防护视角理解无 RTTI 场景的权衡与替代分析思路。

## 核心英文术语对照表

| 英文术语 | 中文含义 | 本课核心理解 |
| :--- | :--- | :--- |
| **RTTI (Run-Time Type Information)** | 运行时类型信息 | C++ 在编译期生成的只读类型元数据，用于在运行期支持 `dynamic_cast` 与 `typeid`，常保留原始类名与继承链 |
| **ClassInformer** | IDA Pro RTTI 扫描插件 | 自动化遍历 PE 二进制 `.rdata` 节区、解析 MSVC RTTI 结构体并在 IDA 中批量重命名虚表与类继承关系的经典插件 |
| **Vtable / `vftable`** | 虚函数表 | 存放多态类所有虚函数入口地址的只读函数指针数组，是 C++ 动态多态派发的核心数据结构 |
| **`vptr` (Virtual Table Pointer)** | 虚表指针 | 位于多态对象内存首部（通常为偏移 `+0x00`）的隐式指针，指向该类对应的 `vtable[0]` |
| **`RTTICompleteObjectLocator` (COL)** | 完整对象定位器 | 紧贴在 MSVC 虚表首元素前方（`vtable[-1]`）指向的核心枢纽结构，同时链接类型名与继承层次表 |
| **`TypeDescriptor`** | 类型描述符 | MSVC 中存放类装饰名字符串（如 `.?AVSensorNode@@`）的底层结构，等价于标准库 `std::type_info` 内部实现 |
| **`RTTIClassHierarchyDescriptor` (CHD)** | 类继承层次描述符 | 记录某个类的继承属性（单继承/多继承/虚继承）、基类总数以及指向基类数组的指针 |
| **`RTTIBaseClassDescriptor` (BCD)** | 基类描述符 | 逐条描述每个父类的 `TypeDescriptor` 及其在派生类对象中的成员位移（`PMD`）信息 |
| **Decorated / Mangled Name** | 修饰名 / 装饰名 | 编译器为编码命名空间与类/结构体类别生成的内部名称，MSVC RTTI 中常见前缀 `.?AV`（class）与 `.?AU`（struct） |
| **Cross-Reference (Xref)** | 交叉引用 | IDA 中追踪“哪些代码指令引用了当前虚表地址”的核心功能（快捷键 `X`），是反推构造与析构函数的捷径 |
| **`/GR-` / `-fno-rtti`** | 禁用 RTTI 编译选项 | MSVC（`/GR-`）与 GCC/Clang（`-fno-rtti`）用于剥离 RTTI 元数据的开关，常用于嵌入式裁剪或减少元数据暴露 |

---

## 一、为什么 RTTI 是 C++ 逆向中“仅次于字符串的黄金线索”

在上一课学习对象偏移与指针链追踪后，当你打开一个动辄数万个函数、彻底剥离了 PDB 调试符号（Stripped Binary）的大型 C++ 程序（例如商业游戏引擎、桌面客户端、音视频编解码库或大型安全软件）时，IDA 反汇编视图中映入眼帘的往往是数不清的 `sub_14002A810` 和难以分辨归属的虚函数间接调用 `call qword ptr [rax+18h]`。

Guided Hacking 在本课开篇就点明了一条经验法则：**在逆向 C++ 程序时，除了字符串窗口（Strings）之外，第二重要的信息源就是 RTTI，而 ClassInformer 正是将这份信息一键可视化的利器。**

为什么剥离了符号表的 Release 程序里依然残留着开发者的原始类名？答案在于 C++ 语言标准本身的两个运行时特性：

1. **`dynamic_cast<Derived*>(base_ptr)`**：程序在运行期必须检查 `base_ptr` 实际指向的对象是否真的属于 `Derived` 或其子类，并在多继承场景下计算正确的指针调整偏移。
2. **`typeid(obj).name()`**：程序可以在运行期查询任意多态对象的真实动态类型名称。

为了支撑这两个特性，只要编译时没有显式关闭 RTTI（MSVC 默认开启 `/GR`，GCC/Clang 默认开启），编译器就会把每个**多态类（包含至少一个虚函数的类）**的类名字符串、继承关系和基类偏移编织成只读元数据，悄悄写进可执行文件的只读数据段（Windows PE 的 `.rdata` 节，或 Linux ELF 的 `.rodata`/`.data.rel.ro` 节）。

> [!TIP]
> **逆向视角衔接**：RTTI 之所以极具威力，是因为它直接挂接在**虚表（vtable）**之上。一旦 ClassInformer 从 `.rdata` 中解析出类名 `RenderCamera` 并定位到其虚表，你不仅知道了这个类的名字和全部父类，还同步拿到了它的整张虚函数表，随后只需对虚表按 `X` 查看交叉引用，就能直捣构造函数（`ctor`），进而顺藤摸瓜还原出整个类的内存布局！

---

## 二、深挖底层：MSVC 与 Itanium ABI 中的 RTTI 内存链

要真正用好 ClassInformer，而不仅仅是“点一下按钮看列表”，我们必须理解插件在幕后究竟解析了哪些二进制结构。在 Windows 平台下，绝大多数商业 C++ 软件使用 **MSVC ABI** 编译，其虚表与 RTTI 构成一条严密的四层指针链：

```mermaid
flowchart LR
    OBJ["C++ 对象实例 (首部存放 vptr)"] --> VT0["vtable[0]: 第 1 个虚函数地址"]
    VTNEG["vtable[-1]: 紧邻虚表前方的指针槽"] --> COL["RTTICompleteObjectLocator (COL)"]
    VTNEG -.->|"内存相邻 (+4 或 +8 字节)"| VT0
    COL --> TD["TypeDescriptor (含 .?AV类名@@ 字符串)"]
    COL --> CHD["RTTIClassHierarchyDescriptor (CHD)"]
    CHD --> BCA["BaseClassArray (基类描述符数组)"]
    BCA --> BCD["RTTIBaseClassDescriptor (父类类型与偏移)"]
```

理解这张图的关键在于抓住两个核心位置：

1. **对象内存中的 `vptr` 指向 `vtable[0]`**（即第一项虚函数指针，而不是整个元数据的起始处）。
2. **往低地址回退一个指针宽度（`vtable[-1]`，32 位回退 4 字节，64 位回退 8 字节）**，存放的正是 `RTTICompleteObjectLocator` 的地址！

### 1. MSVC 32 位（x86）与 64 位（x64）内存布局对比

在 32 位与 64 位 Windows 程序中，MSVC 对 COL 内部的引用编码方式有显著区别——这也是手写扫描脚本或排查 64 位插件报错时最容易踩坑的地方：

```text
【MSVC x86 (32-bit) 内存布局】                 【MSVC x64 (64-bit) 内存布局】
低地址                                         低地址
+---------------------------+                  +----------------------------------+
| vtable[-1]: 4B 绝对 VA    | ---> COL         | vtable[-1]: 8B 绝对 VA           | ---> COL
+---------------------------+                  +----------------------------------+
| vtable[0]: 虚函数 #0 地址 | <--- obj->vptr   | vtable[0]: 虚函数 #0 地址 (8B)   | <--- obj->vptr
+---------------------------+                  +----------------------------------+
| vtable[1]: 虚函数 #1 地址 |                  | vtable[1]: 虚函数 #1 地址 (8B)   |
+---------------------------+                  +----------------------------------+
高地址                                         高地址

COL 内部字段差异：
- x86 (signature == 0): pTypeDescriptor / pClassDescriptor 均为 4 字节绝对虚拟地址 (VA)
- x64 (signature == 1): 改为 4 字节相对虚拟地址 (RVA = 字段值 + ImageBase)，
                        并额外新增 pSelf 字段用于反推模块基址 (ImageBase = &COL - pSelf)
```

### 2. MSVC RTTI 核心 C 结构体定义

ClassInformer 在扫描 PE 文件时，正是按以下公开 ABI 结构逐字段校验并解析出类名与继承层次的：

```c
#include <stdint.h>

// 1. 类型描述符：保存类的装饰名字符串（位于 .data 或 .rdata）
typedef struct _TypeDescriptor {
    uintptr_t pVFTable;     // 指向 type_info 自身的虚表（在 32/64 位下分别占 4/8 字节）
    uintptr_t spare;        // 运行期缓存指针，静态文件中通常为 0
    char      name[1];      // 可变长以 '\0' 结尾的装饰名，例如 ".?AVSensorNode@@"
} TypeDescriptor;

// 2. 成员指针位移信息（用于多继承/虚继承调整 this 指针）
typedef struct _PMD {
    int32_t mdisp;          // 成员偏移（基类子对象相对于派生类的位移）
    int32_t pdisp;          // 虚基类表偏移（非虚继承时为 -1）
    int32_t vdisp;          // 虚基类表内部的位移索引
} PMD;

// 3. 基类描述符（64 位下指针字段均为 32 位 RVA）
typedef struct _RTTIBaseClassDescriptor {
    uint32_t pTypeDescriptor;   // 指向该父类的 TypeDescriptor（x86 为 VA，x64 为 RVA）
    uint32_t numContainedBases; // 该父类下包含的子基类数量
    PMD      where;             // 该父类在当前派生类中的内存位移
    uint32_t attributes;        // 继承属性标志位（如是否私有继承、是否虚继承）
    uint32_t pClassDescriptor;  // 指向该父类自己的 ClassHierarchyDescriptor
} RTTIBaseClassDescriptor;

// 4. 类继承层次描述符
typedef struct _RTTIClassHierarchyDescriptor {
    uint32_t signature;         // 签名，通常为 0
    uint32_t attributes;        // 位 0 = 多继承 (MI)，位 1 = 虚继承 (VI)
    uint32_t numBaseClasses;    // 基类数组元素总数（包含类自身）
    uint32_t pBaseClassArray;   // 指向 RTTIBaseClassDescriptor 指针数组（x86 为 VA，x64 为 RVA）
} RTTIClassHierarchyDescriptor;

// 5. 完整对象定位器（由 vtable[-1] 直接指向）
typedef struct _RTTICompleteObjectLocator {
    uint32_t signature;         // x86 固定为 0；x64 固定为 1（标识采用 RVA 编码）
    uint32_t offset;            // 当前虚表在完整对象中的偏移（单继承主虚表恒为 0）
    uint32_t cdOffset;          // 构造函数位移（Constructor Displacement Offset）
    uint32_t pTypeDescriptor;   // 指向本类 TypeDescriptor（x86 VA / x64 RVA）
    uint32_t pClassDescriptor;  // 指向本类 RTTIClassHierarchyDescriptor（x86 VA / x64 RVA）
    uint32_t pSelf;             // 仅 x64 存在：COL 自身相对模块基址的 RVA
} RTTICompleteObjectLocator;
```

### 3. 速读 MSVC RTTI 装饰名规则

在 IDA 的 Strings 窗口中，即使不装任何插件，只要搜索 `.?A` 就能一眼筛出绝大多数 MSVC RTTI 类名：

| 原始装饰名字符串 | 关键前缀解码 | 还原后的 C++ 类型 |
| :--- | :--- | :--- |
| `.?AVEntity@@` | `.?AV` 表示 `class` | `class Entity` |
| `.?AUSensorConfig@@` | `.?AU` 表示 `struct` | `struct SensorConfig` |
| `.?AVCameraNode@Scene@Engine@@` | 命名空间按从内到外倒序拼接，`@` 分隔 | `class Engine::Scene::CameraNode` |
| `.?AV?$Buffer@H@@` | `?$...` 表示类模板实例化（`H` = `int`） | `class Buffer<int>` |

---

## 三、本地白盒实验：编译验证 RTTI 的存在与消失

即便你当前手边只有 Linux 环境，同样可以立即动手验证 C++ RTTI 挂接在虚表前方的底层本质。Linux 下 GCC/Clang 遵循 **Itanium C++ ABI**，其核心思想与 MSVC 一脉相承：虚表 `vtable[0]` 前方紧邻的两个槽位分别是 `offset-to-top`（`vtable[-2]`）与 `typeinfo` 指针（`vtable[-1]`）。

### 1. 编写最小多态类教学程序

将以下完全无害的单机节点更新模型保存为 `rtti_demo.cpp`：

```cpp
// rtti_demo.cpp - 演示 C++ 单继承多态与 RTTI 元数据生成
#include <cstdio>

// 抽象场景实体基类（包含虚函数，触发编译器生成 vtable 与 RTTI）
class Entity {
public:
    int id;
    explicit Entity(int entity_id) : id(entity_id) {}
    virtual ~Entity() = default;
    virtual void update(float dt) {
        std::printf("[Entity %d] base update dt=%.2f\n", id, dt);
    }
};

// 派生类 1：温度传感器节点
class SensorNode : public Entity {
public:
    float temperature;
    SensorNode(int entity_id, float temp) : Entity(entity_id), temperature(temp) {}
    void update(float dt) override {
        temperature += 0.1f * dt;
        std::printf("[SensorNode %d] temp=%.2f\n", id, temperature);
    }
};

// 派生类 2：相机视角节点
class CameraNode : public Entity {
public:
    float fov;
    CameraNode(int entity_id, float field_of_view) : Entity(entity_id), fov(field_of_view) {}
    void update(float dt) override {
        std::printf("[CameraNode %d] fov=%.1f dt=%.2f\n", id, fov, dt);
    }
};

// 通过基类指针触发运行时多态虚函数调用
static void tick(Entity* e) {
    e->update(0.5f);
}

int main() {
    SensorNode sensor(101, 24.5f);
    CameraNode camera(202, 90.0f);
    tick(&sensor);
    tick(&camera);
    return 0;
}
```

### 2. 对照编译与剥离符号表实测

我们在本地 Linux x86-64（GCC 13.3）下分别以**默认开启 RTTI** 与 **`-fno-rtti` 禁用 RTTI** 编译，并执行 `strip --strip-all` 彻底删除符号表：

```bash
# 1. 默认开启 RTTI 编译，并生成剥离符号的版本
g++ -O1 -no-pie rtti_demo.cpp -o rtti_on
cp rtti_on rtti_on_stripped && strip --strip-all rtti_on_stripped

# 2. 禁用 RTTI 编译，同样剥离所有符号
g++ -O1 -no-pie -fno-rtti rtti_demo.cpp -o rtti_off
cp rtti_off rtti_off_stripped && strip --strip-all rtti_off_stripped

# 3. 对比两个已剥离符号的二进制中是否残留类名元数据
strings rtti_on_stripped  | grep -E "Entity|SensorNode|CameraNode"
strings rtti_off_stripped | grep -E "Entity|SensorNode|CameraNode"

# 4. 查看 rtti_on 与 rtti_off 的 .data.rel.ro 虚表内容
objdump -s -j .data.rel.ro rtti_on
objdump -s -j .data.rel.ro rtti_off
```

实测运行与提取输出如下（已去除无关空行，地址为本机实测 `-no-pie` 结果）：

```text
$ ./rtti_on
[SensorNode 101] temp=24.55
[CameraNode 202] fov=90.0 dt=0.50

$ strings rtti_on_stripped | grep -E "Entity|SensorNode|CameraNode"
[SensorNode %d] temp=%.2f
[CameraNode %d] fov=%.1f dt=%.2f
6Entity
10SensorNode
10CameraNode

$ strings rtti_off_stripped | grep -E "Entity|SensorNode|CameraNode"
[SensorNode %d] temp=%.2f
[CameraNode %d] fov=%.1f dt=%.2f

# rtti_on 的 SensorNode 虚表 (.data.rel.ro)：
# 0x403d68 (+0x00): 0000000000000000  -> offset-to-top (vtable[-2])
# 0x403d70 (+0x08): 0000000000403dc8  -> 指向 typeinfo for SensorNode (vtable[-1])
# 0x403d78 (+0x10): 000000000040120a  -> vtable[0]: ~SensorNode() 完整析构函数
#
# 而 0x403dc8 (typeinfo for SensorNode) 内部：
# +0x08 (0x403dd0): 0000000000402058  -> 指向字符串 "10SensorNode"
# +0x10 (0x403dd8): 0000000000403db8  -> 指向基类 typeinfo for Entity！

# 对比 rtti_off 的 SensorNode 虚表 (.data.rel.ro)：
# 0x403da8 (+0x00): 0000000000000000  -> offset-to-top
# 0x403db0 (+0x08): 0000000000000000  -> vtable[-1] 被清零（NULL），所有类型名消失！
```

这个白盒实验用铁证说明了核心原理：**哪怕执行了 `strip --strip-all`，只要 RTTI 未关闭，`6Entity`、`10SensorNode`、`10CameraNode` 以及基类继承指针链依然原封不动地留在二进制中。** ClassInformer 在 Windows MSVC 程序上做的正是完全相同的逆向还原工作。

### 3. 理解 ClassInformer 幕后扫描逻辑（简化版 IDAPython 原理脚本）

下面这段极简 IDAPython 脚本（适用于 IDA Pro 7.4+/8.x/9.x，附带对 IDA 7.0–7.3 的兼容回退）演示了扫描 MSVC RTTI `TypeDescriptor` 装饰名字符串的基本思路，帮助你把插件“黑盒”彻底变成透明玻璃箱：

```python
# rtti_quick_scan.py - 演示如何在 IDA Pro 7.4+/8.x/9.x 中定位 MSVC RTTI 类型名字符串与 TypeDescriptor 首址
import ida_ida
import ida_segment
import idautils

def scan_msvc_rtti_names():
    """扫描只读/数据段中以 '.?AV' (class) 或 '.?AU' (struct) 开头的装饰名"""
    # 判断当前二进制是否为 64 位，计算 TypeDescriptor 头部 (pVFTable + spare) 字节偏移
    # 注：ida_ida.inf_is_64bit() 自 IDA 7.4 引入；IDA 7.0–7.3 需回退使用 ida_ida.cvar.inf.is_64bit()
    is_64bit = (
        ida_ida.inf_is_64bit()
        if hasattr(ida_ida, "inf_is_64bit")
        else ida_ida.cvar.inf.is_64bit()
    )
    ptr_size = 8 if is_64bit else 4
    td_header_size = ptr_size * 2
    hits = []

    # 遍历当前二进制文件的全部节区（Segment）
    for seg_ea in idautils.Segments():
        seg = ida_segment.getseg(seg_ea)
        seg_name = ida_segment.get_segm_name(seg)
        # MSVC TypeDescriptor 通常位于 .data 或 .rdata 节区
        if seg_name not in (".rdata", ".data"):
            continue

        # 借助 IDA 已识别的字符串列表进行高效过滤
        for s in idautils.Strings():
            if seg.start_ea <= s.ea < seg.end_ea:
                text = str(s)
                if text.startswith(".?AV") or text.startswith(".?AU"):
                    # TypeDescriptor 结构体起点位于 name 字符串前方 2 个指针宽度
                    td_ea = s.ea - td_header_size
                    hits.append((td_ea, seg_name, text))

    print(f"[*] 共发现 {len(hits)} 条疑似 MSVC RTTI TypeDescriptor：")
    for td_ea, sec, name in hits[:20]:
        print(f"    TD={td_ea:#x}  [{sec:6s}]  {name}")

if __name__ == "__main__":
    scan_msvc_rtti_names()
```

真正的 ClassInformer 插件在此基础上进一步完成了**交叉引用回溯（TypeDescriptor → COL → `vtable[-1]`）、虚函数边界探测、单/多/虚继承树解析、虚表自动重命名以及类结构注释生成**。

---

## 四、ClassInformer 在 IDA Pro 中的完整实战工作流

回到 Guided Hacking 本课视频的核心演示流程，在真实分析一个 Windows MSVC C++ 可执行文件或 DLL 时，请按以下 4 个阶段推进：

### 阶段 1：部署插件与确认架构匹配

1. 获取与你所用 **IDA Pro 主版本号匹配** 的 ClassInformer 编译版本（老版本 IDA 7.x 常用 `.dll`/`.p64`，新版 IDA 8.x/9.x 社区维护版统一使用对应的 64 位二进制插件文件）。
2. 将插件文件复制到 IDA 安装目录下的 `plugins/` 文件夹（例如 `C:\Program Files\IDA Pro\plugins\`）。
3. 将目标 PE 文件拖入 IDA Pro，**务必等待左下角状态栏自动分析进度条完全结束并显示 `idle`**。

### 阶段 2：运行 ClassInformer 并配置选项

在 IDA 顶部菜单选择 `Edit -> Plugins -> ClassInformer`（不同版本亦可配置自定义快捷键）。弹出经典 Sirmabus ClassInformer 对话框后，4 个核心复选框选项含义如下：

- **`Place structures`**：在 `.rdata` 中为识别到的 COL/CHD/BCD/TypeDescriptor 等 RTTI 元数据应用标准 IDA 结构体定义；同时扫描过程会自动把识别到的虚表 `off_XXXX` 重命名为类似 `const PlayerController::'vftable'` 的清晰符号。
- **`Process static initializers & terminators`**：同步扫描并标注 PE 中的静态构造与析构函数指针表（如 `.CRT$XCA`–`.CRT$XCZ`、`.CRT$XPA`–`.CRT$XPZ`），帮助分析全局静态对象的初始化流程。
- **`Overwrite comments`**：覆盖虚表与 RTTI 地址处已有注释，统一在虚表顶部自动插入标明该类完整继承层级及单/多/虚继承属性的注释。
- **`Audio on completion`**：扫描完成后播放提示音（无论是否勾选，插件均会在 IDA Output 窗口打印本次扫描统计，包括发现的 TypeDescriptor、COL 与完整虚表数量）。

### 阶段 3：解读结果窗口并执行“四步逆向闭环”

扫描完成后，IDA 会打开一个名为 **`[Class Informer]`** 的独立标签页。经典 Sirmabus 版本通常呈现如下 5 列结构（以下为教学示意格式，实际地址随具体样本而定；部分针对 IDA 8.x/9.x 的社区维护分支在列命名或合并方式上可能略有差异）：

```text
Vftable             Methods  Flags  Type    Hierarchy
0x000000014018A420  14       SI     class   RenderEngine::CameraNode: RenderEngine::Entity
0x000000014018A510  18       SI     class   RenderEngine::SensorNode: RenderEngine::Entity
0x000000014018B200  22       MI     class   Audio::MixerChannel: Audio::IAudioSource, Core::RefCounted
0x000000014018C100  6        SI     struct  Config::RenderOptions: Config::BaseOptions
```

各列的核心判读技巧如下：
- **`Vftable`**：该类虚表首项（`vtable[0]`）的虚拟地址，双击即可直达反汇编视图中的函数指针表。
- **`Methods`**：ClassInformer 探测出的虚函数槽位总数。通常数值越大，代表该类承担的核心业务逻辑越复杂。
- **`Flags`**：继承属性标志，常见以 `SI`（单继承，Single Inheritance）、`MI`（多继承，Multiple Inheritance）、`VI`（虚继承，Virtual Inheritance）或其组合标识呈现；看到 `MI`/`VI` 时需格外留意次级虚表与 `this` 指针偏移调整。
- **`Type`**：该符号在 MSVC RTTI 中对应的 C++ 类型类别，通常为 `class`（对应装饰名前缀 `.?AV`）或 `struct`（对应装饰名前缀 `.?AU`）。
- **`Hierarchy`**：已自动还原（Demangled）的完整类名及继承链，冒号右侧依次列出其父类（部分社区维护版会将 `Type`、`Flags` 中的 `SI`/`MI`/`VI` 标识直接并入 `Hierarchy` 列或仅展示 4 列，核心语义完全一致）。

拿到这份“类地图”后，严格按照以下 **四步闭环** 即可将静态逆向效率提升一个量级：

1. **按业务语义筛选目标类**：在 ClassInformer 窗口按 `Ctrl+F` 搜索关键词（如 `Entity`、`Network`、`Session`、`Renderer`、`Manager` 等）。
2. **检查虚函数表并快速归类方法**：双击跳转到 `vtable[0]`，逐个查看槽位函数；结合函数内的字符串、浮点常量或外部 API 调用，就能迅速给无名虚函数 `sub_XXXX` 命名（例如 `vtable+0x00` 常见为虚析构函数 `~ClassName()`）。
3. **对虚表首地址按 `X` 追踪构造函数**：在 `vtable[0]` 地址上按 `X`（Jump to xref），所有把该虚表地址写入 `[rcx]`（x64）或 `[ecx]`（x86）的函数，大概率就是该类的**构造函数（`ctor`）**、**析构函数（`dtor`）**或**对象工厂函数**。
4. **结合构造函数重建类成员偏移**：在构造函数反编译结果（`F5`）中，编译器会逐一给 `this+0x08`、`this+0x10`、`this+0x14` 赋初始值。把这些偏移记录到 IDA 的 `Local Types`（`Shift+F1`）结构体中，后续所有成员函数的反编译代码都会自动变成可读的 `this->temperature`、`this->fov`！

> [!TIP]
> **逆向视角衔接**：如何一眼区分对同一个虚表产生引用的**构造函数**与**析构函数**？观察虚表指针覆写顺序即可：C++ 对象构造遵循“先基类后派生类”，因此函数体中会先调用基类构造（写入基类虚表），再将当前派生类虚表写入 `[this]`；而析构顺序严格相反，函数会先写入派生类虚表执行清理，最后恢复基类虚表并可能伴随 `operator delete` 释放堆内存。

---

> [!WARNING]
> **常见坑点与避坑指南**
> 1. **扫描结果为空 ≠ 程序不是 C++**：如果 ClassInformer 什么都没扫出来，请先排查三种高频原因：① 开发者编译时启用了 `/GR-` 禁用了 RTTI；② 目标程序经过了加壳（如 UPX/商业壳）或代码混淆，`.rdata` 节在磁盘上仍处于加密/压缩状态，必须先完成脱壳转储（Dump）再运行插件；③ 目标二进制是由 MinGW/GCC 或 Clang 编译的（遵循 Itanium ABI 而非 MSVC ABI），应改用适配 Itanium RTTI 的脚本或新版 IDA 原生类型解析功能。
> 2. **警惕多继承中的“次级虚表”偏移陷阱**：当一个类同时继承多个含虚函数的父类时（如 `Flags` 标出多继承），同一个类会在 ClassInformer 列表中出现多条虚表记录。请务必点开对应的 COL 检查 `offset` 字段：只有 `offset == 0` 的才是主虚表（指向对象真实首地址）；若 `offset == 0x18`，则该次级虚表对应的 `this` 指针实际指向 `obj + 0x18`，直接按 0 偏移建模会导致所有字段错位。
> 3. **切勿在 IDA 自动分析完成前运行插件**：过早运行会导致部分尚未被识别为代码段的函数地址被跳过，从而使 `Methods` 虚函数计数偏少甚至漏检虚表。

---

## 五、软件工程与安全防护视角：禁用 RTTI 的权衡与应对

从**软件开发与蓝队防御/代码保护视角**来看，本课也揭示了一个重要的安全工程事实：**默认编译设置下，C++ RTTI 会向二进制文件免费赠送一份详尽的“架构设计文档”。** 许多商业软件、终端安全客户端以及反作弊保护模块在发布 Release 构建时，都会显式权衡是否开启 MSVC `/GR-` 或 GCC/Clang `-fno-rtti`：

- **开启 `/GR-` 的收益**：完全移除 `RTTICompleteObjectLocator` 与原始类名字符串，略微缩减二进制体积，并显著抬高静态逆向理解类层级的时间成本。
- **开启 `/GR-` 的代价与替代方案**：一旦禁用 RTTI，`dynamic_cast` 和 `typeid` 将不可用（某些依赖它们的第三方框架或序列化库会编译失败）。成熟的大型引擎（如 Unreal Engine、LLVM 自身）通常选择**关闭编译器原生 RTTI，转而在基类中维护紧凑的整型枚举 `TypeID` 字段或手写轻量级反射宏**，既兼顾性能，又避免把内部类名毫无保留地暴露在只读数据段。

相应地，作为逆向分析人员，即使遇到启用了 `/GR-` 的无 RTTI 样本也并非束手无策：你依然可以通过检索构造函数内向 `[rcx+0]` 写入 `.rdata` 地址的指令模式定位所有候选虚表，再结合工厂函数的 `operator new(size)` 分配字节数、错误日志/断言字符串以及虚函数参数特征，手工拼出完整的类关系图谱。

---

## 课后动手小练习

### 练习 1：手动解码 MSVC RTTI 装饰名

假设你在分析一个剥离符号的 Windows C++ DLL 时，在 `.rdata` 节中搜索 `.?A` 发现了以下 3 条字符串，请分别判断它们属于 `class` 还是 `struct`，并还原其原始 C++ 全限定名称：

1. `.?AVPacketParser@Net@@`
2. `.?AUVector3@Math@Engine@@`
3. `.?AVDerivedController@@`

<details><summary>点击查看参考答案与解析</summary>

1. `.?AVPacketParser@Net@@` → **`class Net::PacketParser`**（`.?AV` 对应 `class`，`@` 分隔的标识符从右向左依次为外层命名空间 `Net` 与类名 `PacketParser`）。
2. `.?AUVector3@Math@Engine@@` → **`struct Engine::Math::Vector3`**（`.?AU` 对应 `struct`，命名空间由外到内依次为 `Engine::Math`）。
3. `.?AVDerivedController@@` → **`class DerivedController`**（无额外 `@` 分隔符，说明位于全局命名空间下）。

</details>

### 练习 2：本地白盒验证虚函数与 RTTI 生成条件

基于本课第三节的 `rtti_demo.cpp`，新建一个**不包含任何虚函数**的普通类 `class PlainConfig { public: int mode; };` 并在 `main()` 中实例化与打印其成员。使用默认开启 RTTI 的 `g++ -O1` 编译并执行 `strip --strip-all`，再用 `strings` 搜索 `PlainConfig`。观察是否能搜到类名字符串，并解释原因。

<details><summary>点击查看参考答案与解析</summary>

在未对 `PlainConfig` 显式调用 `typeid(PlainConfig)` 的情况下，`strings` 不会找到 `11PlainConfig` 这样的 RTTI 字符串。原因是 C++ 编译器仅为**多态类（包含至少一个虚函数、因此需要构建虚表）**自动挂接 `typeinfo` 元数据；无虚函数的非多态类没有 `vtable` 和 `vptr`，若代码中从未触发静态 `typeid` 查询，编译器不会为其生成冗余的 RTTI 结构。

</details>

### 练习 3：多继承次级虚表偏移推理

假设 ClassInformer 在分析一个 64 位 Windows 程序时，为同一个类 `AudioPlayer` 报告了两条虚表记录，检查对应的 `RTTICompleteObjectLocator` 后发现：
- 虚表 A 的 `COL.offset = 0x00`
- 虚表 B 的 `COL.offset = 0x10`

如果某段汇编通过虚表 B 调用了一个虚函数，传入 `RCX` 的指针值为 `0x0000021000004010`，那么完整 `AudioPlayer` 对象在堆上的真实起始地址是多少？为什么在 IDA 中给该函数标注重建类型时不能直接将 `RCX` 设为 `AudioPlayer*`？

<details><summary>点击查看参考答案与解析</summary>

完整 `AudioPlayer` 对象的真实起始地址为 `0x0000021000004010 - 0x10 = 0x0000021000004000`。因为 `COL.offset = 0x10` 表明虚表 B 是第二个基类子对象在派生类内部偏移 `+0x10` 处的次级虚表，调用时 `RCX` 指向的是子对象起点而非完整对象首地址；若直接将其标记为 `AudioPlayer*`，后续所有成员变量偏移都会产生 `0x10` 字节的系统性错位（编译器通常会借助 thunk 调整指令 `sub rcx, 10h` 修正 `this` 指针后再跳转到实际实现）。

</details>

<!-- NEXT_STEP_NAV_START -->
---

> ⬅️ 上一课：[深入理解内存偏移、实体地址与多级指针链](./06-how-to-find-offsets-entity-addresses-and-pointers.md) ｜ 📖 [本课目录](./README.md) ｜ ➡️ 下一课：[动静结合逆向实战：用 IDA Pro 与 x64dbg 逐步拆解进程枚举样本](./08-practical-reverse-engineering-walkthrough-with-x64dbg.md)
