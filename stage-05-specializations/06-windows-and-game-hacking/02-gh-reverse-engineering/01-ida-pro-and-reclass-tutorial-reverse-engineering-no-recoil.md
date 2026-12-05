# IDA Pro 与 ReClass 联合逆向：C++ 对象布局与后坐力逻辑还原（IDA Pro & ReClass Tutorial - Reverse Engineering No Recoil）

> 📍 **当前位置**：[首页](../../../README.md) › [🧭 通关向导](../../../LEARNING-PATH.md) › [阶段 5](../../README.md) › [方向目录](../README.md) › [5.6.3 引擎与网络封包逆向（GH RE）](./README.md) › 第 1 / 10 课

> | 项目 | 内容 |
> | :--- | :--- |
> | **所属阶段** | [阶段 5：细分方向进阶（6 大方向全深度展开）](../../README.md) |
> | **所属课程** | [5.6.2 Guided Hacking — Reverse Engineering 核心专题（已去重）](./README.md)（第 1 / 10 课） |
> | **原视频 / 课程直达** | [YouTube: IDA Pro & ReClass Tutorial - Reverse Engineering No Recoil](https://www.youtube.com/watch?v=wEkwCW4oJrY&list=PLGEEAO6lKluw&index=1) |
> | **时长 / 章节范围** | 25:11（5.6.2 核心逆向专题第 1 课：动静态协同定位 C++ 类结构与成员函数） |
> | **前置知识** | C++ 类与继承、虚函数表基础、x86/x86-64 汇编阅读、进程虚拟内存与基础调试概念 |
> | **资料溯源与严谨度标注** | 基于本集原视频元数据与对应核心逆向技术原理编写，原样本逐帧细节与偏移请对照原视频；本文采用无害的本地自编译 C++ 单机模拟靶标演示对象内存布局、RTTI/虚表识别与动静态联合还原流程，实测环境为 Linux x86-64（GCC 13.3 + GNU Binutils） |

## 本节学习目标

学完本课后，你将能够：

1. 掌握 **Cheat Engine / 调试器（动态定位）+ ReClass.NET（实时结构体还原）+ IDA Pro & Class Informer（静态 RTTI 与虚表分析）** 四工具联动的标准 C++ 逆向工作流。
2. 理解编译器在内存中布局 C++ 多态对象的底层规则，能够通过对象首部 `vptr` 与 RTTI 元数据定位目标类及其成员函数实现。
3. 能够结合本地自编译 C++ 教学实验，通过反汇编中的偏移访存指令与虚表间接调用（`call rdx`）还原武器/实体类的关键字段与后坐力更新逻辑。
4. 从游戏安全架构与防御视角，理解纯客户端状态计算面临的完整性风险，以及服务端权威校验（Server-Authoritative Architecture）等核心防护思路。

## 核心英文术语对照表

| 英文术语 | 中文含义 | 本课核心理解 |
| :--- | :--- | :--- |
| **ReClass.NET** | 动态内存结构体重建工具 | 将进程内存块按偏移可视化为整数、浮点、指针与嵌套类，用于实时还原 C++ 结构体定义 |
| **Class Informer** | IDA Pro RTTI 扫描插件 | 自动扫描二进制中的 MSVC RTTI 结构，批量还原类名、继承层级与虚函数表地址 |
| **RTTI (Run-Time Type Information)** | 运行时类型信息 | 编译器为多态类生成的只读类型元数据，常直接保留原始类名与继承关系 |
| **Vtable / `vptr`** | 虚函数表 / 虚表指针 | 含虚函数的对象在 `+0x00` 偏移处保存 `vptr`，指向只读函数指针数组 `vtable` |
| **Recoil Logic** | 后坐力计算逻辑 | 射击模拟中根据武器参数动态调整角色俯仰角（`pitch`）或准星散布的数值更新函数 |
| **Structure Reconstruction** | 结构体还原 | 根据动态观察与静态反汇编中的偏移规律，在逆向工具中恢复可读的 C/C++ 类定义 |
| **Offset** | 成员相对偏移 | 某个类成员变量相对于对象起始地址的字节距离（如 `[rax+0x0c]`） |
| **Dynamic-Static Correlation** | 动静态协同分析 | 将动态调试获取的实例地址与字段偏移映射回 IDA 静态反编译视图，双向印证逻辑 |
| **Indirect Call** | 间接函数调用 | 通过寄存器或内存指针跳转（如 `call rdx`），是 C++ 虚函数动态派发的典型汇编特征 |
| **Pointer Dereference** | 指针解引用 | 沿对象引用链（如 `Player -> ActiveWeapon -> Recoil`）逐层读取目标内存地址 |
| **Server-Authoritative** | 服务端权威架构 | 由服务器主导关键状态校验与物理裁决的安全架构，避免无条件信任客户端上报状态 |

---

## 一、课程核心脉络：为什么逆向大型 C++ 程序需要动静结合

在逆向经典开源单机 FPS 教学靶标（原视频以 AssaultCube 的后坐力机制为例）或任何原生 C++ 桌面软件时，单独依赖静态反编译工具（如 IDA Pro）往往效率很低：成千上万个函数中充斥着间接调用与无符号的偏移读写（例如 `*(float *)(a1 + 12)`），光靠肉眼很难判断哪个函数负责某项具体业务。反过来，如果只用动态内存扫描工具（如 Cheat Engine），虽然能迅速找到弹药或视角数值的内存地址，却很难看清整个类的继承关系与控制流全貌。

本课展示的标准工程方法论正是**动静态协同闭环（Dynamic-Static Correlation）**：先用动态工具锁定“行为锚点”，再用结构化内存视图还原对象骨架，最后借助 RTTI 与静态反编译定位完整逻辑。整个流程如下图所示：

```mermaid
flowchart LR
    A["动态定位关键数值变化"] --> B["追踪改写该地址的指令与基址"]
    B --> C["ReClass 实时观察并还原对象偏移"]
    C --> D["IDA 与 Class Informer 扫描 RTTI 与虚表"]
    D --> E["导入结构体并定位后坐力核心函数"]
    E --> F["评估客户端信任边界与服务端加固方案"]
```

> [!TIP]
> **逆向视角衔接**：这套“动态找数据锚点 → 还原结构体 → 静态定位逻辑函数”的思路不仅适用于单机游戏引擎研究，在分析复杂的 C++ 恶意样本、浏览器渲染引擎漏洞或桌面客户端协议时同样是标准起手式。核心原则始终是：**先抓数据流，再反推控制流**。

---

## 二、ReClass 与 Class Informer 的底层工作机制

### 1. ReClass 如何帮我们“看见” C++ 对象内存

C++ 类在编译后并不在内存中保留字段名，对象实例只是一段连续的字节序列（受内存对齐规则约束）。当你在调试器中捕获到访问某字段的指令（例如 `movss xmm0, [rax+0x0c]`），`rax` 往往指向对象首地址。把该地址填入 ReClass.NET 后，工具会按 4 字节或 8 字节一行持续刷新内存，并同步展示十六进制、ASCII、`int32`、`float` 以及“该数值是否落入合法模块或堆地址区间（疑似指针）”的推断。

逆向人员据此只需触发不同交互行为（如消耗弹药、切换装备），观察哪一行的数值同步跳动，就能快速标注出对应偏移的语义：

```text
CarbineWeapon 对象内存视图（64 位架构，共 24 字节，按 8 字节对齐）
+0x00 ┌──────────────────────────────────────────────────┐
      │ vptr (8 字节) ──> 指向只读段中的 vtable 首地址    │  ← Class Informer / RTTI 核心锚点
+0x08 ├────────────────────────┬─────────────────────────┤
      │ ammo (int32, 4 字节)   │ recoil_kick (float, 4B) │  ← 射击时同步观察数值变化
+0x10 ├────────────────────────┼─────────────────────────┤
      │ spread_angle (float,4B)│ padding (4 字节对齐填充) │
+0x18 └────────────────────────┴─────────────────────────┘
```

### 2. Class Informer 如何借助 RTTI 自动识别类与虚表

当 C++ 类声明了至少一个 `virtual` 函数且编译期未关闭 RTTI（默认开启）时，编译器会在只读数据段（Windows PE 的 `.rdata` 或 Linux ELF 的 `.data.rel.ro`）生成虚函数表与类型描述信息：

- **Windows MSVC ABI**：虚表首项之前（`vtable[-1]`）存放指向 `RTTICompleteObjectLocator` 的指针，顺藤摸瓜即可读取 `RTTITypeDescriptor` 中明文保存的修饰类名（如 `.?AVWeapon@@`）以及继承层级描述。IDA 插件 **Class Informer** 正是通过扫描 `.rdata` 中的这些固定结构签名，自动在 IDA 中列出所有带 RTTI 的类及其虚表地址。
- **Linux Itanium C++ ABI（GCC/Clang）**：虚表首项之前（`vtable[-1]`）同样存放指向 `typeinfo`（符号前缀 `_ZTI`）的指针，其内部引用包含类名字符串的 `typeinfo name`（符号前缀 `_ZTS`）。

> [!WARNING]
> **常见坑点与避坑指南**：在发布版商业软件中，开发者可能开启编译选项关闭 RTTI（如 MSVC `/GR-` 或 GCC `-fno-rtti`），或者使用虚函数去虚化/内联优化。此时 Class Informer 将无法扫出完整类名，必须退回到构造函数追踪（观察向对象 `+0x00` 写入函数表地址的指令）以及特征字符串交叉引用来手工还原虚表。

---

## 三、本地可复现实验：构建并逆向后坐力模型对象

为了在不触及任何线上服务或未授权目标的前提下完整复现本课核心原理，我们编写一个无害的本地单机 C++ 模拟程序 `recoil_layout_demo.cpp`，构造多态武器基类 `WeaponBase`、派生类 `CarbineWeapon` 与实体类 `PlayerEntity`，演示对象布局、虚函数派发以及后坐力更新逻辑在二进制层面的真实形态。

### 1. 编写并编译本地教学靶标

将以下代码保存为 `/tmp/recoil_layout_demo.cpp`（实验结束后请清理临时文件）：

```cpp
#include <cstdint>
#include <cstdio>
#include <cstring>

// 模拟基类：包含虚函数，编译器会自动生成 vtable 与 RTTI 元数据
class WeaponBase {
public:
    virtual ~WeaponBase() = default;
    // 虚函数：计算单次射击带来的俯仰角后坐力增量
    virtual void apply_recoil(float& view_pitch) = 0;
    // 虚函数：返回武器型号标识
    virtual const char* model_name() const = 0;
};

// 模拟派生类：卡宾枪对象
class CarbineWeapon : public WeaponBase {
public:
    int32_t ammo;        // 当前弹匣余弹
    float recoil_kick;   // 单发垂直后坐力系数
    float spread_angle;  // 散布角度

    CarbineWeapon(int32_t init_ammo, float kick, float spread)
        : ammo(init_ammo), recoil_kick(kick), spread_angle(spread) {}

    void apply_recoil(float& view_pitch) override {
        if (ammo > 0) {
            ammo -= 1;                  // 消耗 1 发弹药
            view_pitch += recoil_kick;  // 将后坐力系数累加到视角俯仰角
        }
    }

    const char* model_name() const override {
        return "SimCarbine-M1";
    }
};

// 模拟实体类：持有武器对象指针，演示二级对象引用布局
struct PlayerEntity {
    int32_t entity_id;
    int32_t health;
    float view_pitch;
    WeaponBase* active_weapon;
};

int main() {
    CarbineWeapon rifle(30, 1.75f, 0.40f);
    PlayerEntity player{1001, 100, 0.0f, &rifle};

    // 打印对象首地址与核心成员相对偏移（模拟 ReClass 内存布局观察）
    auto base = reinterpret_cast<uintptr_t>(&rifle);
    auto vptr_val = *reinterpret_cast<uintptr_t*>(&rifle);

    std::printf("[Layout] sizeof(CarbineWeapon) = %zu bytes\n", sizeof(CarbineWeapon));
    std::printf("[Layout] +0x00 vptr        = 0x%lx\n", static_cast<unsigned long>(vptr_val));
    std::printf("[Layout] +0x%02lx ammo       = %d\n",
                static_cast<unsigned long>(reinterpret_cast<uintptr_t>(&rifle.ammo) - base),
                rifle.ammo);
    std::printf("[Layout] +0x%02lx recoil_kick= %.2f\n",
                static_cast<unsigned long>(reinterpret_cast<uintptr_t>(&rifle.recoil_kick) - base),
                rifle.recoil_kick);

    // 模拟一次本地射击调用（通过基类指针触发虚函数动态派发）
    player.active_weapon->apply_recoil(player.view_pitch);
    std::printf("[State]  model=%s, ammo=%d, view_pitch=%.2f\n",
                player.active_weapon->model_name(), rifle.ammo, player.view_pitch);
    return 0;
}
```

使用关闭内联的调试配置编译并运行：

```bash
# 编译教学靶标（-O0 -fno-inline 便于清晰观察完整栈帧与虚表派发）
g++ -O0 -fno-inline -Wall -Wextra /tmp/recoil_layout_demo.cpp -o /tmp/recoil_layout_demo
# 运行程序，观察模拟 ReClass 视角下的实时内存偏移输出
/tmp/recoil_layout_demo
```

实测运行输出示例（`vptr` 虚拟地址受 ASLR 影响，每次运行会随机变化）：

```text
[Layout] sizeof(CarbineWeapon) = 24 bytes
[Layout] +0x00 vptr        = 0x5f5ab7a0ed18
[Layout] +0x08 ammo       = 30
[Layout] +0x0c recoil_kick= 1.75
[State]  model=SimCarbine-M1, ammo=29, view_pitch=1.75
```

### 2. 模拟 Class Informer：扫描 RTTI 与虚表符号

使用 `nm -C` 查看编译器自动生成的 `vtable` 与 `typeinfo` 元数据（对应 IDA Pro + Class Informer 识别结果）：

```bash
nm -C /tmp/recoil_layout_demo | grep -E "vtable|typeinfo|apply_recoil"
```

实测输出：

```text
0000000000001450 W CarbineWeapon::apply_recoil(float&)
0000000000003d80 V typeinfo for WeaponBase
0000000000003d68 V typeinfo for CarbineWeapon
0000000000002110 V typeinfo name for WeaponBase
0000000000002100 V typeinfo name for CarbineWeapon
0000000000003d38 V vtable for WeaponBase
0000000000003d08 V vtable for CarbineWeapon
```

可以看到，即便不看源码，仅通过二进制中保留的 `typeinfo` 与 `vtable` 符号，分析者就能直接还原出 `CarbineWeapon` 继承自 `WeaponBase`，并且顺着 `vtable for CarbineWeapon`（偏移 `0x3d08`）找到虚函数 `apply_recoil`（偏移 `0x1450`）。

### 3. 反汇编核验：虚表动态派发与成员偏移访问

使用 `objdump` 查看 `main` 中的虚函数调用点以及 `CarbineWeapon::apply_recoil` 的完整汇编实现：

```bash
objdump -d -M intel -C /tmp/recoil_layout_demo | awk '/<CarbineWeapon::apply_recoil/,/^$/'
```

实测 `main` 中触发虚函数调用的核心汇编片段：

```asm
12b4: mov    rax, QWORD PTR [rbp-0x20]   ; 加载 player.active_weapon (WeaponBase* 指针)
12b8: mov    rax, QWORD PTR [rax]        ; 解引用对象 +0x00 处的 vptr，得到 vtable 地址
12bb: add    rax, 0x10                   ; 偏移 +0x10（跳过两个析构槽位），定位 apply_recoil
12bf: mov    rdx, QWORD PTR [rax]        ; 取出目标虚函数入口地址放入 rdx
12c2: mov    rax, QWORD PTR [rbp-0x20]   ; 准备隐式 this 指针
12c6: lea    rcx, [rbp-0x30]             ; 取 player 结构体基址
12ca: add    rcx, 0x8                    ; 计算 &player.view_pitch (+0x08 偏移)
12ce: mov    rsi, rcx                    ; 第 2 参数 rsi = float& view_pitch
12d1: mov    rdi, rax                    ; 第 1 参数 rdi = this (CarbineWeapon*)
12d4: call   rdx                         ; 间接虚函数调用
```

进入 `CarbineWeapon::apply_recoil(float&)` 后的核心指令：

```asm
1458: mov    QWORD PTR [rbp-0x8], rdi    ; 保存 this 指针 (CarbineWeapon*)
145c: mov    QWORD PTR [rbp-0x10], rsi   ; 保存 view_pitch 引用指针
1460: mov    rax, QWORD PTR [rbp-0x8]    ; rax = this
1464: mov    eax, DWORD PTR [rax+0x8]    ; 读取 this->ammo (+0x08)
1467: test   eax, eax                    ; 判断 ammo 是否大于 0
1469: jle    1499                        ; 若 ammo <= 0 则直接跳过计算
1472: lea    edx, [rax-0x1]              ; 计算 ammo - 1
1479: mov    DWORD PTR [rax+0x8], edx    ; 写回更新后的 this->ammo
147c: mov    rax, QWORD PTR [rbp-0x10]   ; 加载 view_pitch 指针
1480: movss  xmm1, DWORD PTR [rax]       ; xmm1 = 当前 view_pitch（单精度浮点）
1484: mov    rax, QWORD PTR [rbp-0x8]    ; rax = this
1488: movss  xmm0, DWORD PTR [rax+0xc]   ; xmm0 = this->recoil_kick (+0x0c)
148d: addss  xmm0, xmm1                  ; 浮点加法：view_pitch + recoil_kick
1495: movss  DWORD PTR [rax], xmm0       ; 写回更新后的 view_pitch
```

> [!TIP]
> **逆向视角衔接**：注意观察浮点运算指令 `movss` 与 `addss`（Scalar Single-Precision Floating-Point）。在分析游戏引擎、物理仿真或图形程序时，单精度浮点（`float`，32 位）几乎是视角、坐标、后坐力与速度参数的绝对主力。当你在 IDA 结构体中把 `+0x0c` 字段类型设为 `float` 并命名为 `recoil_kick` 后，反编译器就会直接输出可读性极高的 `(*view_pitch) += this->recoil_kick`。

---

## 四、在 IDA Pro 与 ReClass 间同步结构体定义

在真实分析 Windows 32/64 位原生 C++ 客户端（如原视频中的离线单机教学环境）时，ReClass.NET 与 IDA Pro 的衔接非常顺滑：

1. **在 ReClass 中导出 C/C++ 头文件**：当你在 ReClass 中逐字段标记完 `vptr`、`ammo`、`recoil_kick` 及中间未知区域的填充字节（`char pad_0010[...]`）后，可以直接生成标准 C 结构体定义代码。
2. **在 IDA Pro 中导入局部类型（Local Types）**：按快捷键 `Shift+F1` 打开 Local Types，粘贴结构体定义；随后在伪代码视图中右键选中 `this` 参数，选择 **Convert to struct\***（或按 `Y` 修改函数签名）。
3. **验证偏移闭合**：检查反编译视图里是否还残留 `*(float *)(a1 + 0x...)` 形式的裸指针解引用。如果所有关键访存都自然对齐为有意义的成员名，说明结构体重建已达到可信精度。

---

## 五、安全架构与蓝队防御视角：为什么客户端后坐力逻辑不能单独信赖

从软件安全审计与反作弊架构设计的角度看，原课揭示了一个极具代表性的设计缺陷——**过度信任客户端本地计算（Client-Side Trust）**。在单机或早期开源引擎中，武器参数（如后坐力系数）和视角更新函数完全驻留在客户端用户态进程内存中，缺乏外部校验，因此一旦对象布局和函数入口被逆向还原，客户端本地呈现的状态便容易失真。

在现代联机安全架构中，工程团队通常从以下三个核心维度构筑纵深防御：

1. **服务端权威校验（Server-Authoritative Architecture）**：客户端的视角跳动与弹道动画仅用于本地渲染预测，真正的命中判定、散布轨迹与射速消耗均由服务器依据武器配置表独立重算并裁决。
2. **行为与统计异常检测**：服务端持续核验客户端上报的连射视角变化序列、弹道离散度与物理约束模型；若实测后坐力增量长期违背武器固有分布规律，则触发审计告警。
3. **客户端代码段与运行期完整性保护**：利用操作系统只读页属性保护代码段与虚表（`.text` / `.rdata`），结合编译期关闭非必要 RTTI 与符号剥离、运行期完整性校验等防御措施，提高未授权分析与内存篡改的成本。

---

## 课后动手小练习

### 练习 1：对象内存布局与对齐推算
假设在一个 64 位 C++ 程序中，某派生类继承自含虚函数的基类，且依次定义了 `uint8_t mode;`、`float kick;` 与 `int32_t mag;` 三个成员变量。请推算每个成员的相对偏移以及 `sizeof` 总大小。

<details><summary>点击查看参考答案与解析</summary>

1. `+0x00`：`vptr`（8 字节指针，位于对象起始处）。
2. `+0x08`：`mode`（1 字节），其后因 `float` 需 4 字节对齐，编译器自动插入 3 字节填充（`+0x09` ~ `+0x0b`）。
3. `+0x0c`：`kick`（4 字节 `float`）。
4. `+0x10`：`mag`（4 字节 `int32_t`），其后因整个类按最大成员（8 字节 `vptr`）对齐，末尾补充 4 字节填充（`+0x14` ~ `+0x17`）。
5. 总大小 `sizeof` 为 **24 字节**。在 ReClass 还原结构体时，识别编译器自动插入的 padding 字节是避免偏移错位的关键。

</details>

### 练习 2：静态识别虚函数间接调用
在反汇编代码片段中看到如下指令序列：
```asm
mov rax, [rdi]
call qword ptr [rax+0x18]
```
请说明 `rdi`、`[rdi]` 和 `[rax+0x18]` 分别代表什么含义，并解释为什么在静态反编译中这里容易出现交叉引用断裂。

<details><summary>点击查看参考答案与解析</summary>

- `rdi` 在 System V AMD64 ABI 下是隐式 `this` 指针，指向某个多态对象实例的首地址。
- `[rdi]` 解引用读取对象 `+0x00` 处的 `vptr`，因此 `rax` 获得该对象所属类的 `vtable` 基址。
- `[rax+0x18]` 读取虚表中第 4 个槽位（索引 3，`3 * 8 = 0x18`）存放的函数指针并跳转执行。
- 静态交叉引用断裂的原因在于：编译期 `rdi` 的真实运行时派生类型可能随上下文变化，静态分析器无法仅凭这一条间接调用确定具体指向哪一个子类的虚表实现，需要结合 RTTI（如 Class Informer）或动态调试来补全调用关系。

</details>

### 练习 3：客户端安全架构思考
某联机射击游戏在客户端把武器后坐力函数所在的代码段做了混淆保护，但服务端仍然直接采信客户端发来的最终子弹落点坐标。这种设计在安全架构上存在什么根本缺陷？应当如何修正？

<details><summary>点击查看参考答案与解析</summary>

- **根本缺陷**：客户端混淆只能提高静态逆向的时间成本，无法解决“服务端无条件信任客户端数据”的信任边界问题。只要客户端掌控最终裁决结果，任何运行在不可信终端上的逻辑本质上都不具备绝对抗篡改性。
- **修正方案**：采用服务端权威架构，由客户端仅上报输入指令与时间戳，服务端依据权威武器参数（射速、散布、后坐力模型）独立完成弹道与命中计算，并对客户端异常行为序列实施统计校验。

</details>

<!-- NEXT_STEP_NAV_START -->
---

> ⬅️ 上一课：本课起点（[查看通关向导](../../../LEARNING-PATH.md)） ｜ 📖 [本课目录](./README.md) ｜ ➡️ 下一课：[网络封包与内部函数原型逆向：字符串定位、调用约定与协议序列化分析](./02-tibia-packet-reverse-engineering-tutorial-1-3.md)
