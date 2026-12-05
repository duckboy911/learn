# 手动映射 DLL 核心机制：基址重定位、导入表解析与内存取证（Manual Mapping DLL Injection Tutorial 2of4）

> 📍 **当前位置**：[首页](../../../README.md) › [🧭 通关向导](../../../LEARNING-PATH.md) › [阶段 5](../../README.md) › [方向目录](../README.md) › [5.6.4 Windows 模块加载、注入与检测机制](./README.md) › 第 6 / 10 课

> | 项目 | 内容 |
> | :--- | :--- |
> | **所属阶段** | [阶段 5：细分方向进阶（6 大方向全深度展开）](../../README.md) |
> | **所属课程** | [5.6.4 Guided Hacking — DLL Injection 进程注入与内存操作](./README.md)（第 6 / 10 课） |
> | **原视频/课程直达** | [Manual Mapping DLL Injection Tutorial 2of4 (YouTube)](https://www.youtube.com/watch?v=EXRm7tCOwGg&list=PLImnJ48zGs7M&index=6) |
> | **时长 / 章节范围** | `21:54`（Broihon 主讲 Manual Mapping 系列第 2 / 4 讲） |
> | **前置知识** | Windows PE 文件格式（DOS/NT/Optional/Section Headers）、RVA 与 VA 换算、虚拟内存管理、第 3 课《Manual Mapping 1of4》（PE 读取、架构校验与按节区映射概念） |
> | **资料溯源与严谨度标注** | 基于本集原视频元数据与对应核心逆向技术原理编写，原样本逐帧细节与偏移请对照原视频；本文采用大学计算机安全课程与蓝队防御/逆向分析视角，深入拆解 Windows PE Loader 内部机制与内存取证检测原理，所有实操代码均为只读 PE 离线解析器与防御性内存扫描教学模型，不提供未授权注入载荷。 |

## 本节学习目标

1. 理解 Manual Mapping 第 2 阶段为何需要模拟 `ntdll!LdrLoadDll` 的内部行为，厘清节区展开之后 PE 镜像无法直接执行的根本原因。
2. 掌握 **基址重定位（Base Relocation）** 的精确数据结构与位运算规则，能够手工及编程验算 `IMAGE_BASE_RELOCATION` 块中 `IMAGE_REL_BASED_HIGHLOW`（x86）与 `IMAGE_REL_BASED_DIR64`（x64）的地址修正结果。
3. 掌握 **导入目录表（Import Directory Table）** 的双轨设计（INT 与 IAT）、按名称/按序号解析流程，以及 **TLS 回调（Thread Local Storage Callbacks）** 在 `DllMain` 之前的触发时机。
4. 掌握从逆向取证与蓝队防御视角识别“未在 `PEB->Ldr` 登记”内存模块的关键方法（`MEM_PRIVATE` 非镜像支撑可执行页扫描、VAD 树核验、PE 头擦除启发式识别与调用栈回溯检查）。

## 核心英文术语对照表

| 英文术语 | 中文含义 | 本课核心理解 |
| :--- | :--- | :--- |
| **Manual Mapping** | 手动映射 | 绕过系统 `LoadLibrary` / `LdrLoadDll`，直接按 PE 规范在内存中自行展开节区、修正重定位并解析导入表的加载模型。 |
| **In-Memory Loader Stub** | 内存加载器引导例程 | 在镜像节区部署完成后，负责模拟系统加载器完成重定位、IAT 填充、TLS 回调与入口点初始化的自包含核心逻辑。 |
| **Base Relocation** | 基址重定位 | 当 PE 实际映射基址与 `OptionalHeader.ImageBase` 不一致时，按增量修正镜像内所有硬编码绝对地址的过程。 |
| **Location Delta** | 基址偏移增量 | 实际加载基址减去 PE 头首选基址的差值（`ActualBase - ImageBase`），所有有效重定位条目均需加上该差值。 |
| **IMAGE_BASE_RELOCATION** | 基址重定位块结构 | `.reloc` 节中按 4KB 虚拟页组织的重定位单元，包含 8 字节头部（`VirtualAddress`、`SizeOfBlock`）及若干 16 位条目。 |
| **Import Address Table (IAT)** | 导入地址表 | `FirstThunk` 指向的指针数组，磁盘上初始保存查找线索，加载完成后被改写为目标外部函数的真实虚拟地址。 |
| **Import Name Table (INT)** | 导入名称表 | `OriginalFirstThunk` 指向的只读查找表，保存外部函数名或序号索引，供加载器解析 IAT 并在内存取证时辅助符号还原。 |
| **IMAGE_SNAP_BY_ORDINAL** | 按序号导入判断宏 | 通过检查 Thunk 最高位（x86 第 31 位、x64 第 63 位）判断该导入项是按数字序号而非函数名绑定的标准 WinNT 宏。 |
| **TLS Callback** | 线程局部存储回调 | PE `IMAGE_TLS_DIRECTORY` 中登记的回调函数数组，由操作系统加载器在正式进入 `DllMain` 之前自动依次调用。 |
| **PEB_LDR_DATA** | 进程环境块加载器数据 | 位于进程 PEB 中的核心元数据，维护三条已加载模块双向链表；常规 `LoadLibrary` 会写入该链表，而手动映射不会。 |
| **Unbacked Executable Memory** | 无文件支撑的可执行内存 | 内存类型为 `MEM_PRIVATE`（无磁盘镜像文件映射关联）却拥有可执行权限页，是手动映射和反射加载的核心取证特征。 |
| **VAD (Virtual Address Descriptor)** | 虚拟地址描述符 | Windows 内核 `EPROCESS` 中记录进程所有虚拟内存区段属性与关联文件对象的平衡树结构，无法仅靠篡改用户态 PEB 隐藏。 |

---

## 一、衔接 Part 1：为什么节区展开后还不能直接运行？

在上一阶段（第 3 课《Manual Mapping 1of4》）中，我们已经了解了手动加载前半段的核心动作：将磁盘上的 PE 文件读入缓冲区、校验 `MZ` / `PE\0\0` 魔数与 CPU 位数架构（x86/x64）、按 `OptionalHeader.SizeOfImage` 申请连续虚拟地址空间，并将 PE 中的 `.text`、`.rdata`、`.data` 等各个节区按照各自的 `VirtualAddress` 拷贝到位。

然而，刚把节区原样搬进内存的 PE 镜像只是一堆“半成品字节”，此时如果直接跳转到 `AddressOfEntryPoint`（即 `DllMain`），程序会在前几条指令内立刻触发访问违例（`0xC0000005`）崩溃。原因在于 Windows 加载器（`ntdll!LdrLoadDll`）在执行入口点之前，还默默完成了四项决定生死的内存修复与初始化工作：

1. **修正硬编码绝对地址（Base Relocation）**：编译器默认假定模块会加载到 `OptionalHeader.ImageBase`（例如 x64 DLL 默认的 `0x0000000180000000`），但现代系统开启了 ASLR 且内存空间常已被占用，实际分配基址几乎必然不同。
2. **绑定所有外部依赖函数（Import Resolution）**：镜像内调用 `kernel32.dll`、`user32.dll` 或 C 运行时库的函数指令，都是通过间接寻址查询 IAT（`call qword ptr [rip + iat_slot]`）；若不把真实的导出函数地址填入 IAT，间接调用会跳入无效的 RVA 偏移并立刻崩溃。
3. **触发静态 TLS 回调（TLS Callbacks）**：部分 C/C++ 编译器运行库与安全检查组件会在 `IMAGE_DIRECTORY_ENTRY_TLS` 中注册初始化回调，规范要求它们必须在 `DllMain` 之前运行。
4. **调用模块入口点并初始化 CRT（`DllMain`）**：通过 `DLL_PROCESS_ATTACH` 通知触发 C/C++ 全局对象构造与安全 Cookie（`/GS` `__security_cookie`）初始化。

下面这张 Mermaid 流程图完整呈现了本课（Part 2）核心加载器阶段所复刻的 Windows Loader 内部初始化管线：

```mermaid
flowchart TD
    A["节区已按 VirtualAddress 展开至实际基址 pBase"] --> B["解析 DOS Header / NT Headers / OptionalHeader"]
    B --> C["计算基址偏移增量 Delta = pBase - PreferredImageBase"]
    C --> D{"Delta != 0 且存在 .reloc 目录?"}
    D -- "是" --> E["遍历 IMAGE_BASE_RELOCATION 块并逐项修正绝对地址"]
    D -- "否" --> F["跳过重定位步骤"]
    E --> F
    F --> G{"是否存在导入表 IMAGE_DIRECTORY_ENTRY_IMPORT?"}
    G -- "是" --> H["逐个加载依赖 DLL 并解析 INT 填充 IAT 槽位"]
    G -- "否" --> I["跳过导入表解析"]
    H --> I
    I --> J{"是否存在 TLS 目录 IMAGE_DIRECTORY_ENTRY_TLS?"}
    J -- "是" --> K["遍历 AddressOfCallBacks 并以 DLL_PROCESS_ATTACH 触发回调"]
    J -- "否" --> L["跳过 TLS 回调"]
    K --> L
    L --> M["调用 AddressOfEntryPoint 执行 DllMain 初始化"]
    M --> N["返回初始化状态并按需细化节区内存权限"]
```

### 为什么手动映射不会出现在常规模块列表中？

正常调用 `LoadLibrary` 时，内核与 `ntdll!LdrLoadDll` 会把模块信息写入当前进程环境块（PEB）中 `PEB->Ldr` 维护的三条双向链表（`InLoadOrderModuleList`、`InMemoryOrderModuleList`、`InInitializationOrderModuleList`）。因此，像 `EnumProcessModules`、`CreateToolhelp32Snapshot(TH32CS_SNAPMODULE)` 或任务管理器/Process Explorer 的模块视图都能直接看到它。而手动映射全程未经过 `LdrLoadDll`，因此不仅能绕过基于 `LoadLibrary` / `LdrLoadDll` 的用户态 API Hook，也不会在 `PEB->Ldr` 中留下记录；甚至部分样本还会在初始化完成后把镜像头部的 4KB PE 头清零，以躲避简单的 `MZ`/`PE` 特征扫描。不过正如本文第五节将详细剖析的，这种“刻意隐身”在现代操作系统内核与蓝队内存取证视角下反而会暴露出极为鲜明的异常痕迹。

---

## 二、核心机制 1：基址重定位（Base Relocation）逐位拆解

即便在 64 位 Windows 中，大量代码已经改用 `RIP-Relative`（相对指令指针）寻址，PE 镜像内部依然存在大量无法用短距离相对偏移表示的**绝对虚拟地址**——例如虚函数表（vtable）指针数组、全局函数指针初始化表、大型 `switch-case` 跳转表以及静态字符串指针数组。

为了在加载地址发生变化时精准修补每一处绝对地址，链接器会在 PE 文件中生成 `.reloc` 节，并将其位置记录在 `OptionalHeader.DataDirectory[IMAGE_DIRECTORY_ENTRY_BASERELOC]`（索引 `5`）中。

### `IMAGE_BASE_RELOCATION` 块的精确字节布局

整个重定位表是由若干个变长块紧密排列而成的数组，每个块负责一个 **4KB（`0x1000` 字节）** 的虚拟内存页，直到遇到 `SizeOfBlock == 0` 或超出目录总大小为止：

```text
+-----------------------------------------------------------------------------+
|                单个 IMAGE_BASE_RELOCATION 块的内存字节结构                    |
+-----------------------------------------------------------------------------+
| 偏移 +0x00 (4 字节) | VirtualAddress (PageRVA)  : 本块对应的 4KB 页起始 RVA   |
| 偏移 +0x04 (4 字节) | SizeOfBlock               : 整个块的总字节长度(含8B头)  |
+-----------------------------------------------------------------------------+
| 偏移 +0x08 (2 字节) | TypeOffset[0] (WORD)      : 第 0 个重定位项            |
| 偏移 +0x0A (2 字节) | TypeOffset[1] (WORD)      : 第 1 个重定位项            |
|        ...          | ...                       : 共 (SizeOfBlock - 8)/2 项  |
+-----------------------------------------------------------------------------+

每个 16 位 TypeOffset (WORD) 的位段切分：
  Bit 15          12 11                                                    0
  +-----------------+-------------------------------------------------------+
  |   Type (4 bit)  |                Page Offset (12 bit)                   |
  |  (entry >> 12)  |                  (entry & 0x0FFF)                     |
  +-----------------+-------------------------------------------------------+

最终待修补数据的内存地址 = ActualBase + PageRVA + (entry & 0x0FFF)
```

### 关键重定位类型（`Type` 字段）解析

由于每页大小正好是 `4096 = 2^12` 字节，12 位无符号整数（`0x000`～`0xFFF`）恰好可以精确索引该 4KB 页内的任意字节；剩下的高 4 位则用来指明应当如何修补目标地址：

| `Type` 数值 | WinNT 常量名 | 适用架构与处理逻辑 |
| :---: | :--- | :--- |
| `0` | `IMAGE_REL_BASED_ABSOLUTE` | **空操作（对齐填充）**：用于把 `SizeOfBlock` 补齐到 4 字节边界，解析时直接跳过。 |
| `3` | `IMAGE_REL_BASED_HIGHLOW` | **32 位绝对地址修正（x86）**：将目标地址处的 32 位 `DWORD` 值加上 32 位 `LocationDelta`。 |
| `10` | `IMAGE_REL_BASED_DIR64` | **64 位绝对地址修正（x64）**：将目标地址处的 64 位 `ULONGLONG` 值加上 64 位 `LocationDelta`。 |

举个具体数值算例：假设某 x64 DLL 的首选 `ImageBase = 0x0000000180000000`，实际加载到 `0x00007FF812340000`，则：

```text
LocationDelta = 0x00007FF812340000 - 0x0000000180000000 = +0x00007FF692340000
```

若 `.reloc` 中某块 `PageRVA = 0x1000`，其中一条 `TypeOffset = 0xA100`：
- 高 4 位 `0xA = 10`（`IMAGE_REL_BASED_DIR64`）；
- 低 12 位 `0x100`，故待修补位置位于 `RVA = 0x1000 + 0x100 = 0x1100`；
- 该位置原本存着 `0x0000000180001080`，加上 `LocationDelta` 后精确更新为 `0x00007FF812341080`，准确指向新基址下 `RVA 0x1080` 处的数据！

> [!TIP]
> **逆向与脱壳视角衔接**：在动态分析加壳或反射式加载的样本时，你经常会在 x64dbg 中将内存镜像 Dump 回磁盘再用 IDA Pro 或 Ghidra 静态分析。此时镜像内部的绝对地址已经被重定位为运行时随机基址，如果 Dump 时没有把 PE 头里的 `OptionalHeader.ImageBase` 同步改为 Dump 时的实际基址，IDA/Ghidra 会按旧基址解释交叉引用，导致所有全局字符串和虚表指针全部错位无法识别。

---

## 三、核心机制 2：导入表（IAT）解析与 TLS 回调处理

完成重定位后，PE 镜像内部的自身指针全部恢复正常，但调用外部系统 API（如 `kernel32.dll` 中的函数）的通道尚未打通。

### INT 与 IAT 的双轨协同结构

PE 导入目录（`DataDirectory[IMAGE_DIRECTORY_ENTRY_IMPORT]`，索引 `1`）指向一个以全零结构体结尾的 `IMAGE_IMPORT_DESCRIPTOR` 数组，**每一个描述符对应一个被依赖的外部 DLL**：

```text
IMAGE_IMPORT_DESCRIPTOR (每个 20 字节，全零项表示数组结束)
+-------------------------------------------------------------------+
| OriginalFirstThunk (RVA)  --> 指向 INT (导入名称表，只读查找线索)    |
| TimeDateStamp / ForwarderChain                                    |
| Name (RVA)                --> 指向 ASCII 模块名，如 "KERNEL32.dll" |
| FirstThunk (RVA)          --> 指向 IAT (导入地址表，运行时回填地址)  |
+-------------------------------------------------------------------+

             INT (OriginalFirstThunk)              IAT (FirstThunk)
        +-------------------------------+    +-------------------------------+
Slot 0  | RVA -> IMAGE_IMPORT_BY_NAME   | -> | 写入真实函数地址 (解析后替换)    |
        |   [Hint: 0x03E2]              |    |   0x00007FF9A1B2C3D0          |
        |   [Name: "OutputDebugStringA"]|    |                               |
        +-------------------------------+    +-------------------------------+
Slot 1  | 0x800000000000002A (高位为 1)  | -> | 按 Ordinal #42 查找并回填地址  |
        +-------------------------------+    +-------------------------------+
Slot 2  | 0x0000000000000000 (结束哨兵)  |    | 0x0000000000000000 (结束哨兵) |
        +-------------------------------+    +-------------------------------+
```

加载器按顺序处理导入表时，有四个极易踩坑的关键工程细节：

1. **引导依赖的“鸡生蛋”问题**：内存加载器引导例程本身没有系统帮它修复好的 IAT，因此无法直接用普通静态链接方式调用 API；在经典设计（包括本集视频框架）中，外部控制结构会提前把 `LoadLibraryA` 和 `GetProcAddress` 这两个位于 `kernel32.dll` 中的核心函数指针打包传给引导例程——之所以能够跨进程复用这两个指针，是因为同一 Windows 启动会话内，`kernel32.dll` 作为系统核心 DLL 在所有同位数进程中都映射到完全相同的虚拟基址。
2. **`OriginalFirstThunk == 0` 兼容分支**：部分旧链接器或经过特殊打包处理的 PE 文件可能将 `OriginalFirstThunk` 置为 `0`，仅保留 `FirstThunk`。规范的解析逻辑必须判断：如果 `OriginalFirstThunk` 为 `0`，就退回从 `FirstThunk` 读取初始查找线索，再把解析结果原地覆写回 `FirstThunk`。
3. **按序号导入（Ordinal）与按名称导入（Name）的分流**：读取 `IMAGE_THUNK_DATA` 的 `u1.Ordinal` 字段，用 `IMAGE_SNAP_BY_ORDINAL` 检查最高位（x64 为 `1ULL << 63`，x86 为 `1U << 31`）。最高位为 `1` 时，低 16 位（`val & 0xFFFF`）就是导出序号；最高位为 `0` 时，该值是指向 `IMAGE_IMPORT_BY_NAME` 的 RVA（前 2 字节是优化查找用的 `Hint`，紧随其后是以 `\0` 结尾的函数名字符串）。
4. **TLS 回调与 `DllMain` 执行顺序**：如果 `DataDirectory[IMAGE_DIRECTORY_ENTRY_TLS]`（索引 `9`）非空，加载器需读取 `IMAGE_TLS_DIRECTORY` 中的 `AddressOfCallBacks`（注意该字段在重定位完成后已经是有效虚拟地址），它指向一个以 `NULL` 结尾的 `PIMAGE_TLS_CALLBACK` 函数指针数组；加载器需逐个调用 `callback(hModuleBase, DLL_PROCESS_ATTACH, nullptr)`，**全部执行完毕后**才调用 `AddressOfEntryPoint` 指向的 `DllMain`。

---

## 四、可复现双视角实验：离线 PE 加载表验算器与蓝队内存取证扫描器

为了在严格遵守安全合规的前提下，将上述所有 PE 结构字段和内存取证特征落地为可亲手验证的工程代码，下面提供两套完整实验工具：**一套纯 Python 零依赖离线只读解析器**（精确模拟重定位数学计算与导入表遍历），以及**一套 C++ 蓝队防御视角虚拟内存取证扫描器**（直观检测非镜像支撑可执行页）。

### 实验 A：零依赖 Python PE 重定位模拟与导入表解析器

该脚本完全以**只读方式**打开本地任意 PE32/PE64 文件，解析 `.reloc` 与 `.idata` 节，模拟目标加载基址并打印每一条重定位修正前后的确切数值与 IAT 绑定明细（可在 Linux 或 Windows 下直接用 Python 3 运行）：

```python
#!/usr/bin/env python3
"""
pe_loader_inspector.py - 只读离线解析 PE32/PE64 重定位表与导入表教学验算器
用法: python3 pe_loader_inspector.py <pe_file_path> [simulated_base_hex]
示例: python3 pe_loader_inspector.py demo.dll 0x00007FF812340000
"""
import struct
import sys


def rva_to_offset(rva: int, sections: list) -> int:
    """将 RVA 换算为磁盘文件内的物理字节偏移"""
    for va, vsize, raw_size, raw_ptr in sections:
        if va <= rva < va + max(vsize, raw_size):
            return raw_ptr + (rva - va)
    raise ValueError(f"RVA 0x{rva:X} 超出所有已知节区范围")


def read_cstr(data: bytes, offset: int) -> str:
    """读取以空字节结尾的 ASCII 字符串"""
    end = data.index(b"\x00", offset)
    return data[offset:end].decode("ascii", errors="replace")


def inspect_pe_loader_tables(pe_path: str, simulated_base: int) -> None:
    with open(pe_path, "rb") as f:
        data = f.read()

    # 1. 验证 DOS 与 PE 魔数
    if data[:2] != b"MZ":
        raise ValueError("缺少有效的 MZ 头标识")
    e_lfanew = struct.unpack_from("<I", data, 0x3C)[0]
    if data[e_lfanew : e_lfanew + 4] != b"PE\x00\x00":
        raise ValueError("缺少有效的 PE\\0\\0 签名")

    # 2. 提取 FileHeader 与 OptionalHeader 核心信息
    num_sec, _, _, _, opt_size, _ = struct.unpack_from("<HIIIHH", data, e_lfanew + 6)
    opt_off = e_lfanew + 24
    magic = struct.unpack_from("<H", data, opt_off)[0]
    if magic not in (0x10B, 0x20B):
        raise ValueError(f"不支持的 PE OptionalHeader Magic: 0x{magic:X}")
    is_pe64 = magic == 0x20B

    # 读取首选加载基址与 DataDirectory 起始偏移
    preferred_base = (
        struct.unpack_from("<Q", data, opt_off + 24)[0]
        if is_pe64
        else struct.unpack_from("<I", data, opt_off + 28)[0]
    )
    dd_off = opt_off + (112 if is_pe64 else 96)

    # DataDirectory[1]: Import Table, DataDirectory[5]: Base Relocation Table
    imp_rva, imp_size = struct.unpack_from("<II", data, dd_off + 1 * 8)
    reloc_rva, reloc_size = struct.unpack_from("<II", data, dd_off + 5 * 8)

    # 3. 收集所有节区映射表用于 RVA -> FileOffset 换算
    sec_off = opt_off + opt_size
    sections = []
    for i in range(num_sec):
        s = sec_off + i * 40
        vsize, va, raw_size, raw_ptr = struct.unpack_from("<IIII", data, s + 8)
        sections.append((va, vsize, raw_size, raw_ptr))

    # 4. 计算基址偏移增量 LocationDelta
    delta = simulated_base - preferred_base
    sign = "+" if delta >= 0 else "-"
    print(f"Architecture  : {'PE32+ (x64)' if is_pe64 else 'PE32 (x86)'}")
    print(f"Preferred Base: 0x{preferred_base:016X}")
    print(f"Simulated Base: 0x{simulated_base:016X}")
    print(f"Location Delta: {sign}0x{abs(delta):016X}")

    # 5. 逐块模拟基址重定位计算（只读验算，不修改磁盘文件）
    print("\n--- [1] Base Relocation Table (.reloc) Simulation ---")
    if reloc_rva and reloc_size:
        cursor = rva_to_offset(reloc_rva, sections)
        end = cursor + reloc_size
        block_idx = 0
        while cursor < end:
            page_rva, block_size = struct.unpack_from("<II", data, cursor)
            if block_size == 0:
                break
            entry_count = (block_size - 8) // 2
            print(
                f"[Block #{block_idx}] PageRVA=0x{page_rva:08X}, "
                f"SizeOfBlock={block_size}, Entries={entry_count}"
            )
            for j in range(entry_count):
                entry = struct.unpack_from("<H", data, cursor + 8 + j * 2)[0]
                rel_type = entry >> 12
                offset = entry & 0x0FFF
                target_rva = page_rva + offset
                if rel_type == 0:
                    print(f"  - Entry {j}: ABSOLUTE (0, alignment padding)")
                elif rel_type == 10:  # IMAGE_REL_BASED_DIR64
                    pos = rva_to_offset(target_rva, sections)
                    old_val = struct.unpack_from("<Q", data, pos)[0]
                    new_val = (old_val + delta) & 0xFFFFFFFFFFFFFFFF
                    print(
                        f"  - Entry {j}: DIR64 (10)  | RVA=0x{target_rva:08X} | "
                        f"0x{old_val:016X} -> 0x{new_val:016X}"
                    )
                elif rel_type == 3:   # IMAGE_REL_BASED_HIGHLOW
                    pos = rva_to_offset(target_rva, sections)
                    old_val = struct.unpack_from("<I", data, pos)[0]
                    new_val = (old_val + delta) & 0xFFFFFFFF
                    print(
                        f"  - Entry {j}: HIGHLOW (3) | RVA=0x{target_rva:08X} | "
                        f"0x{old_val:08X} -> 0x{new_val:08X}"
                    )
                else:
                    print(f"  - Entry {j}: Type={rel_type} | RVA=0x{target_rva:08X}")
            cursor += block_size
            block_idx += 1
    else:
        print("  (该模块不包含 .reloc 基址重定位表)")

    # 6. 遍历导入目录表，展示 INT 查找线索与目标 IAT 槽位
    print("\n--- [2] Import Directory Table (.idata) Inspection ---")
    if imp_rva and imp_size:
        desc_off = rva_to_offset(imp_rva, sections)
        thunk_fmt = "<Q" if is_pe64 else "<I"
        thunk_size = 8 if is_pe64 else 4
        ord_flag = (1 << 63) if is_pe64 else (1 << 31)

        while True:
            orig_first, _, _, name_rva, first_thunk = struct.unpack_from(
                "<IIIII", data, desc_off
            )
            if orig_first == 0 and name_rva == 0 and first_thunk == 0:
                break
            dll_name = read_cstr(data, rva_to_offset(name_rva, sections))
            print(
                f"[Module] {dll_name} "
                f"(INT RVA=0x{orig_first:08X}, IAT RVA=0x{first_thunk:08X})"
            )
            # 若 OriginalFirstThunk 为 0，规范要求回退读取 FirstThunk
            lookup_rva = orig_first if orig_first != 0 else first_thunk
            thunk_off = rva_to_offset(lookup_rva, sections)
            slot = 0
            while True:
                val = struct.unpack_from(thunk_fmt, data, thunk_off + slot * thunk_size)[0]
                if val == 0:
                    break
                iat_rva = first_thunk + slot * thunk_size
                if val & ord_flag:
                    print(f"  - IAT[RVA 0x{iat_rva:08X}] <- Ordinal #{val & 0xFFFF}")
                else:
                    ibn_off = rva_to_offset(val, sections)
                    hint = struct.unpack_from("<H", data, ibn_off)[0]
                    func_name = read_cstr(data, ibn_off + 2)
                    print(
                        f"  - IAT[RVA 0x{iat_rva:08X}] <- Name '{func_name}' "
                        f"(Hint=0x{hint:04X})"
                    )
                slot += 1
            desc_off += 20
    else:
        print("  (该模块不包含静态导入表)")


if __name__ == "__main__":
    if len(sys.argv) < 2:
        print(f"用法: {sys.argv[0]} <pe_file> [simulated_base_hex]")
        sys.exit(1)
    target = int(sys.argv[2], 16) if len(sys.argv) >= 3 else 0x00007FF812340000
    inspect_pe_loader_tables(sys.argv[1], target)
```

在一个包含两条 `DIR64` 重定位项与两条导入项（1 个按名导入、1 个按序号导入）的标准 PE64 测试样本上运行该脚本，实测输出如下：

```text
Architecture  : PE32+ (x64)
Preferred Base: 0x0000000180000000
Simulated Base: 0x00007FF812340000
Location Delta: +0x00007FF692340000

--- [1] Base Relocation Table (.reloc) Simulation ---
[Block #0] PageRVA=0x00001000, SizeOfBlock=16, Entries=4
  - Entry 0: DIR64 (10)  | RVA=0x00001100 | 0x0000000180001080 -> 0x00007FF812341080
  - Entry 1: DIR64 (10)  | RVA=0x00001108 | 0x00000001800010A2 -> 0x00007FF8123410A2
  - Entry 2: ABSOLUTE (0, alignment padding)
  - Entry 3: ABSOLUTE (0, alignment padding)

--- [2] Import Directory Table (.idata) Inspection ---
[Module] KERNEL32.dll (INT RVA=0x00001040, IAT RVA=0x00001060)
  - IAT[RVA 0x00001060] <- Name 'OutputDebugStringA' (Hint=0x03E2)
  - IAT[RVA 0x00001068] <- Ordinal #42
```

### 实验 B：蓝队防御视角——扫描“无文件支撑可执行内存”的 C++ 取证模型

在理解手动映射为何会绕过 `PEB->Ldr` 后，我们不妨站到 EDR 与内核反作弊的防御视角：编写一个仅扫描**自身进程地址空间**的只读内存审计程序 `unbacked_exec_scanner.cpp`，利用 `VirtualQuery` 遍历全部已提交（`MEM_COMMIT`）虚拟页，精准捕获 `MEM_PRIVATE` 且具备可执行标志（`PAGE_EXECUTE*`）的异常区域：

```cpp
// 文件名: unbacked_exec_scanner.cpp
// 编译命令 (x64 MSVC): cl /EHsc unbacked_exec_scanner.cpp /Fe:unbacked_exec_scanner.exe

#include <windows.h>
#include <cstdio>
#include <cstdint>

// 判断内存保护属性是否包含“可执行”权限
static bool IsExecutableProtect(DWORD protect) {
    // 剔除 PAGE_GUARD / PAGE_NOCACHE 等修饰位，仅检查基础保护码
    DWORD base = protect & 0xFF;
    return base == PAGE_EXECUTE ||
           base == PAGE_EXECUTE_READ ||
           base == PAGE_EXECUTE_READWRITE ||
           base == PAGE_EXECUTE_WRITECOPY;
}

// 将内存类型转换为可读文本
static const char* MemTypeToStr(DWORD type) {
    switch (type) {
        case MEM_IMAGE:   return "MEM_IMAGE  "; // 关联磁盘 PE 镜像（正常 DLL/EXE）
        case MEM_MAPPED:  return "MEM_MAPPED "; // 关联内存映射文件或 Section
        case MEM_PRIVATE: return "MEM_PRIVATE"; // 私有提交内存（无磁盘镜像支撑）
        default:          return "UNKNOWN    ";
    }
}

// 启发式检查：页首是否带有明显 PE 魔数，或呈现“整块清零头部”特征
static const char* InspectHeaderHeuristic(const uint8_t* pageBase, SIZE_T regionSize) {
    if (regionSize < 0x100) return "TooSmall";
    // 检查未擦除的 DOS 头魔数 'MZ'
    if (pageBase[0] == 'M' && pageBase[1] == 'Z') {
        return "Suspicious: Raw MZ Header in Private Memory!";
    }
    // 检查前 64 字节是否被刻意清零（PE 头擦除的常见反向特征之一）
    bool allZero = true;
    for (size_t i = 0; i < 64; ++i) {
        if (pageBase[i] != 0) {
            allZero = false;
            break;
        }
    }
    if (allZero) return "Notice: Leading 64B Zeroed (Possible Erased Header)";
    return "Code/JIT/RawBuffer";
}

int main() {
    std::printf("[Audit] Scanning current process for unbacked executable regions...\n");

    // 为了演示检测器工作效果，在本进程中创建一个无害的私有可执行测试页（仅含单条 RET 指令 0xC3）
    void* demoPage = VirtualAlloc(nullptr, 4096, MEM_COMMIT | MEM_RESERVE, PAGE_EXECUTE_READWRITE);
    if (demoPage) {
        static_cast<uint8_t*>(demoPage)[0] = 0xC3; // x86/x64 RET 指令（仅作只读检测靶标，不执行）
    }

    SYSTEM_INFO sysInfo{};
    GetSystemInfo(&sysInfo);

    uintptr_t addr = reinterpret_cast<uintptr_t>(sysInfo.lpMinimumApplicationAddress);
    uintptr_t maxAddr = reinterpret_cast<uintptr_t>(sysInfo.lpMaximumApplicationAddress);

    MEMORY_BASIC_INFORMATION mbi{};
    size_t suspiciousCount = 0;

    while (addr < maxAddr && VirtualQuery(reinterpret_cast<LPCVOID>(addr), &mbi, sizeof(mbi))) {
        // 核心蓝队检测条件：已提交 + 可执行 + 非 MEM_IMAGE 镜像支撑
        if (mbi.State == MEM_COMMIT &&
            IsExecutableProtect(mbi.Protect) &&
            !(mbi.Protect & PAGE_GUARD) &&
            mbi.Type != MEM_IMAGE) {

            const char* hint = InspectHeaderHeuristic(
                static_cast<const uint8_t*>(mbi.BaseAddress),
                mbi.RegionSize
            );

            std::printf(
                "  [ALERT] Base=0x%016llX | Size=0x%08llX | Type=%s | Prot=0x%02lX | %s\n",
                static_cast<unsigned long long>(reinterpret_cast<uintptr_t>(mbi.BaseAddress)),
                static_cast<unsigned long long>(mbi.RegionSize),
                MemTypeToStr(mbi.Type),
                mbi.Protect,
                hint
            );
            ++suspiciousCount;
        }

        // 步进至下一块虚拟内存区域
        uintptr_t nextAddr = reinterpret_cast<uintptr_t>(mbi.BaseAddress) + mbi.RegionSize;
        if (nextAddr <= addr) break; // 防止地址溢出死循环
        addr = nextAddr;
    }

    std::printf("[Audit] Scan finished. Unbacked executable regions found: %zu\n", suspiciousCount);

    if (demoPage) {
        VirtualFree(demoPage, 0, MEM_RELEASE);
    }
    return 0;
}
```

在本地运行 `unbacked_exec_scanner.exe` 后的典型输出示例（正常静态链接的 Windows C++ 程序默认几乎不存在 `MEM_PRIVATE` 可执行页，因此我们的无害 `demoPage` 会被立刻标红捕获）：

```text
C:\LabDemo> unbacked_exec_scanner.exe
[Audit] Scanning current process for unbacked executable regions...
  [ALERT] Base=0x000001E24F1A0000 | Size=0x00001000 | Type=MEM_PRIVATE | Prot=0x40 | Code/JIT/RawBuffer
[Audit] Scan finished. Unbacked executable regions found: 1
```

> [!WARNING]
> **逆向分析与工程实验常见坑点与避坑指南**：
> 1. **编译器安全插入物导致的非位置无关代码**：在分析或复现“内存自包含加载例程”原理时，如果使用 MSVC Debug 模式编译，编译器默认开启 `/RTC1`（运行期堆栈检查）与 `/INCREMENTAL`（增量链接跳板表 ILT）。这会在函数内部插入对 `_RTC_CheckEsp` 或相对跳转表的隐式调用，导致脱离原始链接环境的函数代码立刻崩溃。逆向人员在反汇编定位到纯手工加载壳时，也会发现它们几乎总是以关闭运行期检查的 Release 模式生成。
> 2. **忽略节区权限细化导致 RWX 特征刺眼**：整块镜像保持 `PAGE_EXECUTE_READWRITE`（`0x40`）虽然省去了分节计算，但在安全分析中，非 JIT 进程内出现大块连续 `RWX` 区域（尤其跨越数十 KB 甚至数 MB）属于最高级别的异常指标。规范的 Windows Loader 会严格按节区 `Characteristics` 分别赋予 `.text`（`RX`）、`.rdata`（`R`）、`.data`（`RW`）。
> 3. **64 位异常处理表（`.pdata`）与 C++ 异常崩溃**：x64 Windows 不再使用基于栈链表的传统 32 位 SEH，而是强制依赖 PE `IMAGE_DIRECTORY_ENTRY_EXCEPTION`（`.pdata` 节）并由加载器调用 `RtlAddFunctionTable` 向系统登记展开信息。若手动加载未注册 `.pdata`，模块内一旦触发任何 C++ `try/catch` 异常，系统展开器无法匹配归属模块，会直接引发进程硬崩（这也是后续深入研究加载器完整性的核心课题）。

---

## 五、逆向取证与蓝队/反作弊检测视角：如何识别“隐身”的手动映射模块？

原视频简介中特别提醒了一句非常客观的工程结论：**“Manually mapping is very helpful for bypassing anticheat detection, but it is only one part of the solution.”** 从蓝队防御与现代内核安全架构的视角反观，原因非常清晰——手动映射虽然绕开了 `LoadLibrary` Hook 与 `PEB->Ldr` 链表，但它无法违背操作系统的底层内存管理与 CPU 执行规律，因此在现代防御体系面前至少暴露出四大高置信度检测面：

| 检测层级 | 蓝队 / 反作弊核心技术手段 | 为什么手动映射极难隐藏？ |
| :--- | :--- | :--- |
| **1. 内核 VAD 树与页属性扫描** | 遍历 `EPROCESS->VadRoot` 或调用 `VirtualQueryEx`，筛选 `MEM_PRIVATE` 且包含可执行位（`X`）的区段 | 常规 DLL 必然是内核 `Section` 映射的 `MEM_IMAGE` 且关联有效磁盘 `FILE_OBJECT`；手动映射落在私有内存中，即使篡改用户态 PEB 也无法伪造内核 VAD 的文件支撑。 |
| **2. 线程栈回溯（Stack Walking）** | 周期性或通过 ETW/NMI 采样挂起线程，沿 `RSP`/`RBP` 链核验当前 `RIP` 及每一帧返回地址（Return Address） | 只要模块内的代码正在运行，或者通过 Hook 将控制流导向该模块，调用栈中必然会出现指向“无归属模块私有地址”的 `RIP` 或返回地址。 |
| **3. PE 头擦除反向启发式识别** | 开源取证工具（**PE-sieve** / **HollowsHunter** / **Moneta**）扫描私有可执行页的熵值、函数序言（如 `48 89 5C 24`）与前导全零页 | 刻意擦除 `MZ`/`PE` 头反而会留下“起始 4KB 全 `0x00` 紧接高密度 x64 机器码与合法 IAT 指针数组”的极罕见异常模式。 |
| **4. ETW-Ti 与内核遥测审计** | 订阅 Windows `Microsoft-Windows-Threat-Intelligence` ETW 提供程序 | 任何跨进程分配可执行内存、跨进程写入及跨进程修改页保护（`NtAllocateVirtualMemory` / `NtProtectVirtualMemory`）均会在内核层产生不可伪造的遥测事件。 |

> [!TIP]
> **逆向与内存取证工具链实战衔接**：当你面对一个疑似包含反射式加载（Reflective DLL）或手动映射模块的恶意样本时，可以结合 **x64dbg + PE-sieve** 快速破局：
> 1. 在 x64dbg 中切换到 `Memory Map` 面板，按 `Type` 排序查找所有 `PRV`（Private）且 `Protection` 带有 `E`（Execute，如 `ERW` 或 `ER-`）的区段；
> 2. 右键查看该区段头部：若看到 `MZ` 字样或恰好偏移 `+0x1000` 处出现整齐的 x64 函数序言与指向系统 DLL 的连续指针数组（即修复后的 IAT），基本可断定此处即为手动映射模块；
> 3. 直接使用 Hasherezade 开源的 **PE-sieve** 对目标 PID 扫描，它能够自动识别并 Dump 出被擦除 PE 头的隐身镜像，甚至尝试自动重建受损的 PE 头与导入表以便拖入 IDA/Ghidra 深度分析。

---

## 课后动手小练习

### 练习 1：手工精准计算 x64 基址重定位结果

已知某 64 位 PE 模块的头部参数与一条 `.reloc` 记录如下：
- `OptionalHeader.ImageBase = 0x0000000140000000`
- 实际映射基址 `ActualBase = 0x00007FF700200000`
- 当前 `IMAGE_BASE_RELOCATION` 块的 `VirtualAddress (PageRVA) = 0x00003000`
- 块内某 16 位重定位项 `TypeOffset = 0xA248`
- 修补前，目标内存位置中存放的 64 位原始值为 `0x0000000140005120`

请分步计算：（1）该条目的重定位类型是什么？（2）待修补位置在内存中的完整虚拟地址（VA）是多少？（3）完成重定位后，该位置存放的新 64 位数值是多少？

<details><summary>点击查看参考答案与解析</summary>

1. **解析 16 位 `TypeOffset = 0xA248`**：
   - 高 4 位 `Type = 0xA248 >> 12 = 0xA = 10`，对应 `IMAGE_REL_BASED_DIR64`（64 位完整绝对地址修正）。
   - 低 12 位 `PageOffset = 0xA248 & 0x0FFF = 0x248`。
2. **计算待修补位置的完整虚拟地址（VA）**：
   - `TargetRVA = PageRVA + PageOffset = 0x00003000 + 0x248 = 0x00003248`。
   - `TargetVA = ActualBase + TargetRVA = 0x00007FF700200000 + 0x3248 = 0x00007FF700203248`。
3. **计算 `LocationDelta` 与修正后的 64 位新值**：
   - `LocationDelta = ActualBase - ImageBase = 0x00007FF700200000 - 0x0000000140000000 = +0x00007FF5C0200000`。
   - `NewValue = OldValue + LocationDelta = 0x0000000140005120 + 0x00007FF5C0200000 = 0x00007FF700205120`。
   - 交叉验算：`0x00007FF700205120 - 0x00007FF700200000 = 0x5120`，与原始值相对旧基址的偏移（`0x0000000140005120 - 0x0000000140000000 = 0x5120`）完全一致！

</details>

### 练习 2：理解导入表 `OriginalFirstThunk` 与 `FirstThunk` 的协作机制

在解析 PE 导入表时，为什么 PE 格式需要同时设计 `OriginalFirstThunk`（INT）和 `FirstThunk`（IAT）两张几乎完全相同的表？如果遇到一个被混淆器剥离了 `OriginalFirstThunk`（值为 `0`）的 PE 文件，解析器应当如何处理？内存取证分析时又会失去什么信息？

<details><summary>点击查看参考答案与解析</summary>

1. **双表设计的原因**：
   - 磁盘状态下，INT 与 IAT 的初始内容完全一致，都存放指向函数名（`IMAGE_IMPORT_BY_NAME`）或序号的查找信息。
   - 加载器解析外部函数时，必须用解析出来的真实函数指针**覆盖** IAT（`FirstThunk`），以便运行时 CPU 直接通过 IAT 跳转调用。
   - 保留一份不被覆盖的只读 INT（`OriginalFirstThunk`），可以确保在镜像已经加载到内存之后，调试器、绑定工具以及内存取证工具依然能够对照 INT 知道每个 IAT 槽位原本对应哪个外部函数名。
2. **`OriginalFirstThunk == 0` 时的兼容策略**：
   - 合法的加载器与解析器在检测到 `OriginalFirstThunk == 0` 时，必须回退使用 `FirstThunk` 读取初始的 `IMAGE_IMPORT_BY_NAME` RVA 或序号，完成 `GetProcAddress` 解析后再将真实地址原地写回 `FirstThunk`。
3. **内存取证影响**：
   - 一旦 `OriginalFirstThunk` 被剥离且 `FirstThunk` 在运行时被真实函数地址覆写，内存中将不再保留原始的导入名称查找表；取证或脱壳重建工具（如 Scylla）只能反过来根据 IAT 里残留的真实虚拟地址，去遍历各已加载系统 DLL 的导出表（EAT）进行反向查表恢复函数符号名。

</details>

### 练习 3：从防御视角区分“合法 JIT 内存”与“可疑无支撑模块”

在实验 B 中，我们用 `VirtualQuery` 扫描 `MEM_PRIVATE` 且具备可执行权限的内存页。如果将该扫描器应用到浏览器（Chrome/Edge）、.NET 应用或 Java JVM 进程上，会发现大量正常的 `MEM_PRIVATE` 可执行页（来自 JIT 即时编译器）。请思考：蓝队 EDR 或内存取证工具通常如何结合额外特征来降低误报，将真正的手动映射模块从合法 JIT 缓存中区分出来？

<details><summary>点击查看参考答案与解析</summary>

在实际蓝队取证与 EDR 引擎中，会通过多维特征融合来区分合法 JIT 区域与手动映射的完整 PE 模块：

1. **进程白名单与运行时归属校验**：核对进程是否加载了已知合法的脚本/托管运行时模块（如 `clr.dll`、`coreclr.dll`、`v8.dll`、`jvm.dll`），并结合调用栈验证分配该可执行页的调用方是否属于已签名的 JIT 引擎内部函数。
2. **PE 内部结构与跨页节区规律识别**：合法 JIT 缓存通常是碎片化的动态编译代码桩；而手动映射模块往往拥有典型的 PE 多页结构特征——例如总大小对齐且跨越多页、头部呈现 `MZ`/`PE` 特征或反常的 4KB 全零页、紧随其后是高密度标准编译器生成的 `.text` 机器码、只读 `.rdata` 字符串常量区，以及成排指向多个系统 DLL 导出函数的连续指针表（已修复的 IAT）。
3. **线程起点与跨进程分配上下文关联**：结合 ETW-Ti 日志检查该 `MEM_PRIVATE` 可执行内存究竟是由进程自身的合法 JIT 线程分配的，还是由某个外部进程跨进程写入并在随后创建/劫持线程跳转执行的。

</details>

<!-- NEXT_STEP_NAV_START -->
---

> ⬅️ 上一课：[Windows DLL 侧载与搜索顺序劫持原理解析](./05-dll-sideloading-your-aimbot-into-any-game.md) ｜ 📖 [本课目录](./README.md) ｜ ➡️ 下一课：[线程上下文机制与线程劫持原理解析](./07-ccpp-shellcode-tutorial-part-3-thread-hijacking.md)
