# 手工映射加载原理与 Windows PE 加载器机制（Manual Mapping DLL Injection Tutorial - How to Manual Map 1of4）

> 📍 **当前位置**：[首页](../../../README.md) › [🧭 通关向导](../../../LEARNING-PATH.md) › [阶段 5](../../README.md) › [方向目录](../README.md) › [5.6.4 Windows 模块加载、注入与检测机制](./README.md) › 第 3 / 10 课

> | 项目 | 内容 |
> | :--- | :--- |
> | **所属阶段** | [阶段 5：细分方向进阶（6 大方向全深度展开）](../../README.md) |
> | **所属课程** | [5.6.4 Guided Hacking — DLL Injection 进程注入与内存操作](./README.md)（第 3 / 10 课） |
> | **原视频 / 课程直达** | [YouTube: Manual Mapping DLL Injection Tutorial - How to Manual Map 1of4](https://www.youtube.com/watch?v=qzZTXcBu3cE&list=PLImnJ48zGs7M&index=3) ｜ [Guided Hacking 配套文章](https://guidedhacking.com/threads/manual-mapping-dll-injection-tutorial-how-to-manual-map.10009/) |
> | **时长 / 章节范围** | 17:44（标准 `LoadLibrary` 与手工映射路径对比 → PE 节映射与基址重定位原理 → 导入表绑定概念 → 基础 Win32 API 角色梳理 → 蓝队内存一致性检测视角） |
> | **前置知识** | Windows PE 文件结构基础（DOS 头、NT 头、节表、RVA）、C/C++ 结构体与指针运算、Windows 虚拟内存与进程概念 |
> | **资料溯源与严谨度标注** | 基于本集原视频元数据与对应核心逆向技术原理编写，原样本逐帧细节与偏移请对照原视频；本课严格采用 Windows 底层原理与蓝队防御分析视角，不提供可执行的远程注入载荷，所有实操代码均为本地无害 PE 重定位教学模拟器（GCC 13.3 实测）与蓝队内存审计脚本（Python 3.12 实测） |

## 本节学习目标

学完本课后，你将能够：

1. 清晰对比 Windows 标准加载器（`LoadLibrary` / `LdrLoadDll`）与**手工映射（Manual Mapping）**在模块登记、内存属性与 PE 头部留存上的核心差异。
2. 将所谓“手工映射”彻底去黑盒化，拆解为**头部校验 → 节映射 → 基址重定位 → 导入表解析 → 入口初始化**五大标准 PE 加载阶段，并能手算 64 位基址重定位差值（Delta）。
3. 准确理解本集引入的四个基础 Win32 API（`CreateToolhelp32Snapshot`、`OpenProcess`、`LoadLibraryA`、`GetProcAddress`）在系统编程与逆向识别中的功能及权限语义。
4. 站在蓝队 EDR 与现代反作弊（Anti-Cheat）架构视角，理解为何绕过 PEB 模块链表并不等于“绝对隐身”，并能编写脚本检测未关联 PEB 的私有可执行内存异常。

## 核心英文术语对照表

| 英文术语 | 中文含义 | 本课核心理解 |
| :--- | :--- | :--- |
| **Manual Mapping** | 手工映射 | 不经由操作系统 `LoadLibrary` 通道，自行模拟 Windows PE 加载器步骤将 DLL 映像解析并布置到虚拟内存中的机制 |
| **Windows PE Loader** | Windows PE 加载器 | 位于 `ntdll.dll`（核心函数 `LdrLoadDll`）中的系统组件，负责校验 PE、映射节、修补重定位、绑定导入表并登记模块 |
| **PEB (Process Environment Block)** | 进程环境块 | 每个用户态进程独有的核心内核同步数据结构，保存了命令行、调试标志以及已加载模块双向链表 |
| **InLoadOrderModuleList** | 按加载顺序排列的模块链表 | 位于 `PEB->Ldr` 中的双向链表，工具调用枚举模块 API 时读取的正是该结构；手工映射不会向其写入记录 |
| **RVA (Relative Virtual Address)** | 相对虚拟地址 | 目标数据或指令相对于模块加载基址（ImageBase）的偏移量，加载到内存后满足 `VA = ImageBase + RVA` |
| **Raw Offset (`PointerToRawData`)** | 磁盘文件偏移 | PE 节数据在磁盘文件中的起始字节位置，通常按 `FileAlignment`（常见 `0x200`）对齐，与内存 `VirtualAddress` 不同 |
| **Base Relocation (`.reloc`)** | 基址重定位 | 当映像无法加载到编译期期望基址（常见于 ASLR 开启环境）时，按差值批量修正内部绝对地址指针的机制 |
| **Relocation Delta** | 重定位偏移差值 | 实际加载基址与 PE 可选头中 `ImageBase` 之差，即 `Delta = ActualBase - PreferredImageBase` |
| **IAT (Import Address Table)** | 导入地址表 | PE 映像内用于存放外部 DLL 函数真实运行地址的指针数组，加载器解析导入目录后逐项回填 |
| **Loader Stub / Shellcode** | 加载引导桩代码 | 在手工映射概念模型中，负责在目标地址空间内部完成重定位修正、IAT 回填与调用 `DllMain` 的自包含小段机器码 |
| **CreateToolhelp32Snapshot** | 进程/模块快照 API | Win32 诊断接口，用于捕获系统当前进程、线程或已登记模块的只读快照列表 |
| **Unbacked Executable Memory** | 无文件支撑的可执行内存 | 具备执行权限（如 `RX` / `RWX`）但内存类型为 `MEM_PRIVATE`、未映射自磁盘 PE 文件且不在 PEB 中的高危内存区域 |

---

## 一、为什么存在手工映射：标准加载路径与 Manual Mapping 对比

在上一课（标准 C++ DLL 加载）中，模块加载的核心动作是借助操作系统自带的 **`LoadLibrary`**。调用该函数时，控制权进入 `ntdll.dll` 中的 **`LdrLoadDll`**，由操作系统全权接管：从磁盘打开文件、创建映像区段（Section Object）、完成内存对齐映射、执行重定位与导入解析，最后把该模块正式登记进目标进程的 **PEB 模块链表**（`PEB->Ldr->InLoadOrderModuleList`）并调用 `DllMain`。

这种标准机制规范、安全，但也留下了高度确定的系统观测面：
- `LoadLibrary` / `LdrLoadDll` 本身容易被安全产品通过用户态 Hook 或内核映像加载回调（Image Load Callback）捕获；
- 模块一旦加载成功，便会在 PEB 模块链表中留名，任何进程枚举工具都能直接看到完整文件路径与基址；
- 模块内存起始处保留着完整的磁盘映像属性（`MEM_IMAGE`）与标准 PE 头（`MZ` / `PE\0\0`）。

**手工映射（Manual Mapping）**在概念上正是“**在用户态自己重新实现一遍操作系统 PE 加载器**”。它不依赖磁盘路径交给 `LoadLibrary` 登记，而是把 PE 文件的解析、内存布局、地址重定位与导入解析拆解成一系列显式的数据结构操作。原视频在开篇着重强调了一个极具价值的工程认知：**不要把 Manual Mapping 看作神秘的“一键黑盒”，它本质上就是把 Windows PE 规范按步骤落地的加载流水线**。

下面用一张流程图对比标准加载与手工映射概念路径的差异：

```mermaid
flowchart TD
    A["PE 格式 DLL 字节流"] --> B{"选择加载路径"}
    B -->|"标准路径: LoadLibrary"| C["系统内核创建磁盘映射区段 MEM_IMAGE"]
    C --> D["ntdll LdrLoadDll 自动重定位与填充 IAT"]
    D --> E["登记至 PEB 模块链表并触发系统回调"]
    E --> F["调用入口函数 DllMain"]

    B -->|"手工映射概念路径"| G["校验 DOS 头与 NT 头及架构位数"]
    G --> H["按节表 RVA 映射至独立虚拟内存区"]
    H --> I["依据加载差值 Delta 修补基址重定位"]
    I --> J["手动解析导入目录并回填 IAT 指针"]
    J --> K["不登记 PEB 直接转入模块初始化"]
```

> [!TIP]
> **逆向视角衔接**：在分析加壳程序、自解压载荷或内存马时，你几乎必然会遇到“手工映射”同源技术（例如 Reflective Loading 或壳自身的内存展开器）。当你用 **x64dbg** 附加进程发现 EIP/RIP 落在不属于任何已加载 DLL 的匿名地址区间，或在内存转储工具中看到完整的代码节却查不到对应模块名时，第一反应就应是检查该区域是否经过了手工 PE 映射。

---

## 二、把“黑盒”拆解为五大 PE 加载任务

要真正听懂 Guided Hacking 本系列 4 集内容，第 1 集最核心的任务是把 PE 文件从**磁盘静态视图**转换为**内存运行视图**的数学关系彻底吃透。

### 2.1 磁盘布局与虚拟内存布局的映射关系

磁盘上的 PE 文件为了节省空间，通常按 `FileAlignment`（多为 `0x200` 字节）紧密排布；而映射到虚拟内存后，操作系统需要为不同节设置独立页保护权限（例如 `.text` 可读可执行、`.data` 可读可写），因此必须按 `SectionAlignment`（通常为 `0x1000` 即 4KB 内存页）重新对齐。

```text
  [磁盘静态文件视图 Raw File]                  [虚拟内存展开视图 Mapped Image]
  +------------------------------+ 0x0000     +------------------------------+ Base + 0x0000
  | DOS Header + NT Headers      |            | PE Headers (可选保留或清零)   |
  | Section Headers (.text/.data)|            +------------------------------+ Base + 0x1000
  +------------------------------+ 0x0400 --> | .text 节 (VirtualAddress)    | (指令区 RX)
  | .text 原始字节 (RawData)      |            |   RVA 0x1010: 目标函数入口    |
  +------------------------------+ 0x0600 --> +------------------------------+ Base + 0x2000
  | .data 原始字节 (RawData)      |            | .data 节 (VirtualAddress)    | (数据区 RW)
  |   含硬编码绝对指针:           |            |   修正前: Preferred + 0x1010 |
  |   PreferredBase + 0x1010     |            |   修正后: ActualBase + 0x1010|
  +------------------------------+            +------------------------------+
```

### 2.2 五大核心加载任务逐项拆解

1. **PE 头部校验（Header Validation）**：
   检查起始两字节是否为 `0x5A4D`（ASCII `"MZ"`），沿 `e_lfanew` 找到 `IMAGE_NT_HEADERS`，验证签名为 `0x00004550`（`"PE\0\0"`），并确认 `FileHeader.Machine`（如 x64 为 `0x8664`、x86 为 `0x014C`）与宿主进程位数严格一致。
2. **节映射（Section Mapping）**：
   依据 `OptionalHeader.SizeOfImage` 申请连续虚拟内存区间，遍历 `NumberOfSections` 个 `IMAGE_SECTION_HEADER`，将磁盘偏移 `PointerToRawData` 处的 `SizeOfRawData` 字节复制到 `ImageBase + VirtualAddress`。
3. **基址重定位（Base Relocation）**：
   现代 Windows 默认启用 **ASLR（地址空间布局随机化）**，DLL 几乎不可能恰好落在编译期 `OptionalHeader.ImageBase` 指定的位置。加载器必须计算重定位差值 `Delta = ActualBase - PreferredImageBase`，随后遍历数据目录 `IMAGE_DIRECTORY_ENTRY_BASERELOC` 指向的若干 `IMAGE_BASE_RELOCATION` 块。每个块后紧跟一组 16 位条目（`uint16_t`）：
   - **高 4 位（`entry >> 12`）**：重定位类型。x64 下核心类型为 `IMAGE_REL_BASED_DIR64`（值 `10`），x86 下常见为 `IMAGE_REL_BASED_HIGHLOW`（值 `3`），`IMAGE_REL_BASED_ABSOLUTE`（值 `0`）仅用于 32 位对齐填充，直接跳过。
   - **低 12 位（`entry & 0x0FFF`）**：页内偏移量。待修补地址为 `ActualBase + Block.VirtualAddress + Offset`，将该处原值加上 `Delta` 即完成重定位。
4. **导入表解析（Import Resolution）**：
   遍历 `IMAGE_DIRECTORY_ENTRY_IMPORT` 中的每个 `IMAGE_IMPORT_DESCRIPTOR`，读出依赖 DLL 名（如 `KERNEL32.dll`），获取其模块句柄后，再按函数名或序号（Ordinal）查出函数地址并回填到 **FirstThunk（IAT）** 中。在手工映射概念中，这一步通常需要借助宿主可用的 `LoadLibraryA` 与 `GetProcAddress` 函数指针协同完成。
5. **TLS 回调与入口点初始化（TLS & Entry Point）**：
   完整的加载器在调用 `DllMain(hModule, DLL_PROCESS_ATTACH, NULL)` 前，还需处理可选的 TLS（线程局部存储）回调表，以及在现代编译产物中可能涉及的异常处理表（x64 `.pdata`）注册。

### 2.3 动手实操：本地 C 语言 PE 节映射与 64 位基址重定位模拟器

为了在不触及任何远程进程注入的前提下彻底掌握最关键的“节映射 + `.reloc` 位运算修补”，下面编写一段完全自包含、无害的 C11 教学程序。它在本地栈数组中构造磁盘映像与内存映像，精确复现 `IMAGE_BASE_RELOCATION` 解析过程：

```c
#include <stdio.h>
#include <stdint.h>
#include <stdlib.h>
#include <string.h>

/* 教学用精简 PE 节头结构（对应 Windows IMAGE_SECTION_HEADER 核心字段） */
typedef struct {
    char     Name[8];          /* 节名称，如 ".text"、".data" */
    uint32_t VirtualSize;      /* 节在内存中的实际大小 */
    uint32_t VirtualAddress;   /* 节加载到内存后的相对虚拟地址（RVA） */
    uint32_t SizeOfRawData;    /* 节在磁盘文件中的对齐大小 */
    uint32_t PointerToRawData; /* 节在磁盘文件中的起始偏移 */
} MiniSectionHeader;

/* 教学用精简基址重定位块头（对应 IMAGE_BASE_RELOCATION） */
typedef struct {
    uint32_t VirtualAddress;   /* 当前重定位页的起始 RVA（4KB 页对齐） */
    uint32_t SizeOfBlock;      /* 整个重定位块的字节大小（含块头与条目） */
} MiniBaseRelocBlock;

/* 64 位绝对地址重定位类型常量（对应 IMAGE_REL_BASED_DIR64 = 10） */
#define MINI_REL_BASED_ABSOLUTE 0
#define MINI_REL_BASED_DIR64    10

int main(void) {
    /* 1. 构造模拟磁盘映像（大小 0x1000 字节）与目标虚拟内存映像（大小 0x3000 字节） */
    uint8_t raw_file[0x1000];
    uint8_t mapped_image[0x3000];
    memset(raw_file, 0, sizeof(raw_file));
    memset(mapped_image, 0, sizeof(mapped_image));

    /* 假设 DLL 期望基址（OptionalHeader.ImageBase）与实际分配基址 */
    const uint64_t preferred_base = 0x0000000180000000ULL;
    const uint64_t actual_base    = 0x00007FF620000000ULL;
    const int64_t  reloc_delta    = (int64_t)(actual_base - preferred_base);

    /* 2. 定义两个教学节：.text（代码节）与 .data（数据节） */
    MiniSectionHeader sections[2] = {
        { ".text", 0x0040, 0x1000, 0x0200, 0x0400 },
        { ".data", 0x0020, 0x2000, 0x0200, 0x0600 }
    };

    /* 在磁盘 .data 节起始处写入一个硬编码的 64 位绝对指针（指向 .text+0x10） */
    uint64_t hardcoded_ptr = preferred_base + 0x1010ULL;
    memcpy(raw_file + sections[1].PointerToRawData, &hardcoded_ptr, sizeof(hardcoded_ptr));

    /* 3. 模拟 PE Loader 的节映射（Section Mapping）：按 RVA 将磁盘字节拷贝至内存布局 */
    printf("[1] 开始节映射（Section Mapping）:\n");
    for (size_t i = 0; i < 2; ++i) {
        memcpy(mapped_image + sections[i].VirtualAddress,
               raw_file + sections[i].PointerToRawData,
               sections[i].SizeOfRawData);
        printf("    节 %-6s | 磁盘偏移 0x%04X -> 内存 RVA 0x%04X (拷贝 %u 字节)\n",
               sections[i].Name,
               sections[i].PointerToRawData,
               sections[i].VirtualAddress,
               sections[i].SizeOfRawData);
    }

    /* 4. 读取重定位前的绝对指针值 */
    uint64_t ptr_before = 0;
    memcpy(&ptr_before, mapped_image + 0x2000, sizeof(ptr_before));
    printf("\n[2] 计算基址偏移差值（Base Relocation Delta）:\n");
    printf("    期望基址 PreferredBase : 0x%016llX\n", (unsigned long long)preferred_base);
    printf("    实际基址 ActualBase    : 0x%016llX\n", (unsigned long long)actual_base);
    printf("    偏移差值 Delta         : +0x%016llX\n", (unsigned long long)reloc_delta);
    printf("    修正前 .data+0x0 指针  : 0x%016llX\n", (unsigned long long)ptr_before);

    /* 5. 模拟解析 .reloc 块：高 4 位为 Type，低 12 位为页内 Offset */
    MiniBaseRelocBlock block = {
        .VirtualAddress = 0x2000,
        .SizeOfBlock    = sizeof(MiniBaseRelocBlock) + 2 * sizeof(uint16_t)
    };
    /* 条目 0：DIR64 (10 << 12) | 偏移 0x000；条目 1：ABSOLUTE 对齐填充 (0) */
    uint16_t entries[2] = {
        (uint16_t)((MINI_REL_BASED_DIR64 << 12) | 0x000),
        (uint16_t)((MINI_REL_BASED_ABSOLUTE << 12) | 0x000)
    };

    printf("\n[3] 应用基址重定位条目（Applying Relocations）:\n");
    size_t entry_count = (block.SizeOfBlock - sizeof(MiniBaseRelocBlock)) / sizeof(uint16_t);
    for (size_t i = 0; i < entry_count; ++i) {
        uint16_t type   = entries[i] >> 12;      /* 提取高 4 位重定位类型 */
        uint16_t offset = entries[i] & 0x0FFF;   /* 提取低 12 位页内偏移 */

        if (type == MINI_REL_BASED_DIR64) {
            uint32_t patch_rva = block.VirtualAddress + offset;
            uint64_t value = 0;
            memcpy(&value, mapped_image + patch_rva, sizeof(value));
            value = (uint64_t)((int64_t)value + reloc_delta);
            memcpy(mapped_image + patch_rva, &value, sizeof(value));
            printf("    条目[%zu] Type=DIR64(10), RVA=0x%04X -> 修正后指针: 0x%016llX\n",
                   i, patch_rva, (unsigned long long)value);
        } else if (type == MINI_REL_BASED_ABSOLUTE) {
            printf("    条目[%zu] Type=ABSOLUTE(0) -> 对齐填充项，安全跳过\n", i);
        }
    }

    return 0;
}
```

在本地 Linux（GCC 13.3）下使用 `gcc -Wall -Wextra -std=c11 /tmp/pe_reloc_simulator.c -o /tmp/pe_reloc_simulator && /tmp/pe_reloc_simulator` 编译运行，实测输出如下：

```text
[1] 开始节映射（Section Mapping）:
    节 .text  | 磁盘偏移 0x0400 -> 内存 RVA 0x1000 (拷贝 512 字节)
    节 .data  | 磁盘偏移 0x0600 -> 内存 RVA 0x2000 (拷贝 512 字节)

[2] 计算基址偏移差值（Base Relocation Delta）:
    期望基址 PreferredBase : 0x0000000180000000
    实际基址 ActualBase    : 0x00007FF620000000
    偏移差值 Delta         : +0x00007FF4A0000000
    修正前 .data+0x0 指针  : 0x0000000180001010

[3] 应用基址重定位条目（Applying Relocations）:
    条目[0] Type=DIR64(10), RVA=0x2000 -> 修正后指针: 0x00007FF620001010
    条目[1] Type=ABSOLUTE(0) -> 对齐填充项，安全跳过
```

可以看到，原本指向期望基址 `0x0000000180001010` 的绝对指针，经由重定位块解析后精准修正为了 `0x00007FF620001010`。没有这一步，任何访问全局静态指针、虚函数表（vtable）或跳转表的代码在 ASLR 环境下都会立刻触发访问违例（Access Violation）。

---

## 三、本集核心 Win32 API 机制与逆向识别要点

原视频简介明确提到，第 1 集为后续章节铺垫了四个基础 Windows API：`CreateToolhelp32Snapshot()`、`OpenProcess()`、`LoadLibraryA()` 与 `GetProcAddress()`。理解它们的正常系统语义与安全边界，是阅读任何 Windows 加载器与逆向样本的必备功底：

| Win32 API | 所属系统 DLL | 核心系统机制与参数要点 | 逆向分析与安全审计关注点 |
| :--- | :--- | :--- | :--- |
| **`CreateToolhelp32Snapshot`** | `kernel32.dll` | 捕获当前系统进程（`TH32CS_SNAPPROCESS`）或模块（`TH32CS_SNAPMODULE`）的只读快照，配合 `Process32First/Next` 遍历定位目标 PID | 正常监控工具也会调用；若紧随其后出现高权限句柄请求，往往构成目标进程检索前奏 |
| **`OpenProcess`** | `kernel32.dll` | 按 `dwDesiredAccess` 权限掩码向内核对象管理器请求打开目标进程对象，返回句柄 `HANDLE` | 审计核心在于权限掩码：只读查询仅需 `PROCESS_QUERY_LIMITED_INFORMATION`，而申请 `PROCESS_VM_WRITE`、`PROCESS_VM_OPERATION` 或 `PROCESS_ALL_ACCESS` 属于高风险越界信号 |
| **`LoadLibraryA`** | `kernel32.dll` | 接收 ANSI 模块名并交由系统加载器解析、映射及引用计数管理，返回模块基址 `HMODULE` | 在手工映射概念中，并非用来加载目标 DLL 本身，而是被加载引导桩用来解析目标 DLL 依赖的合法系统库（如 `user32.dll`） |
| **`GetProcAddress`** | `kernel32.dll` | 根据已加载模块句柄与 **ANSI 导出函数名（或序号）** 查找导出表（EAT），返回函数入口地址 | 与 `LoadLibraryA` 成对出现是最典型的**动态 API 解析**特征，用于构造手工 IAT 或隐藏静态导入表 |

> [!TIP]
> **逆向视角衔接**：在 IDA Pro 或 Ghidra 中打开一个未知二进制文件时，如果发现它的静态导入表（Imports 窗口）极其干净，几乎只有 `LoadLibraryA` 和 `GetProcAddress` 两个函数，请务必顺着交叉引用（Xrefs）检查其调用点——这往往意味着程序在运行时自行解析导入表，或是包含手工映射/自加载逻辑。

---

> [!WARNING]
> **常见底层坑点与安全合规警示**：
> 1. **架构位数不匹配**：32 位（x86）与 64 位（x64）PE 的 `IMAGE_OPTIONAL_HEADER` 结构体布局（32 位比 64 位多 `BaseOfData` 字段且指针宽度为 4 字节 vs 8 字节）及重定位类型（`HIGHLOW` vs `DIR64`）完全不同，混用将导致结构偏移错位与进程崩溃。
> 2. **忽略系统边界与合法授权**：原视频虽以教程形式探讨加载机制，但任何未经授权对第三方软件或在线游戏进程执行外部代码加载均违反服务条款及法律法规。所有 Windows 底层加载机制学习均应严格限定在本地自编译无害实验程序与防御研究范围内。

---

## 四、蓝队 EDR 与反作弊防御视角：为何“隐蔽映射”并非不可见

视频简介中给出了一句非常客观的提醒：手工映射虽然能避开对 `LoadLibrary` 的简单 Hook、绕过 PEB 模块链表枚举，甚至在映射后擦除 PE 头部（Header Erasing）以规避特征扫描，但**它远非解决检测问题的终点**。在现代终端安全（EDR）与内核级反作弊眼中，手工映射反而会制造出极具辨识度的异常指纹。

从高层安全分类来看，这类行为归属于 **Process Injection（进程注入）** 与 **Defense Evasion（防御规避）** 两大战术范畴，蓝队通常围绕以下 **3 条高置信度防御主线**展开检测：

1. **无磁盘映像支撑的可执行内存检测（Unbacked Executable Memory Auditing）**：
   正常由操作系统加载的 DLL 代码页，其内存属性为 **`MEM_IMAGE`**（关联磁盘区段对象）且基址必然落在 PEB 注册模块的合法区间内；而手工映射分配的内存页类型往往是 **`MEM_PRIVATE`** 且带有可执行权限（`RX` 或 `RWX`）。即便抹除开头的 `MZ` / `PE` 头部，也无法消除“`MEM_PRIVATE` + 可执行 + 无 PEB 归属”这一根本矛盾。
2. **调用栈回溯与返回地址完整性校验（Call-Stack Origin Verification）**：
   当敏感系统调用触发时，内核回调或反作弊引擎会沿线程栈帧（Stack Walk）向上回溯每一层返回地址。只要某一帧的返回地址落在了未登记 PEB 模块的私有可执行内存区域，便会直接暴露无文件代码的存在。
3. **跨进程访问与执行边界监控（Handle & Thread Boundary Control）**：
   现代系统与反作弊通过内核对象回调（如限制外部高权限句柄请求）以及受保护进程机制，在加载动作真正发生前就直接阻断非授权进程获取内存写入与执行权限。

### 4.1 蓝队实操：虚拟内存与 PEB 模块一致性审计脚本（模拟模型）

下面这段 Python 3 脚本模拟蓝队内存扫描器的核心研判逻辑：将目标进程的 PEB 已登记模块区间与虚拟内存区域快照进行交叉比对，自动标出疑似手工映射或无文件执行的高危区域。

```python
"""教学模型：模拟蓝队/反作弊内存扫描器比对 PEB 模块列表与虚拟内存区属性。"""

from dataclasses import dataclass
from typing import List


@dataclass
class PebModule:
    name: str       # 已在 PEB InLoadOrderModuleList 中登记的模块名
    base: int       # 模块起始虚拟地址
    size: int       # 模块映像大小（SizeOfImage）


@dataclass
class MemoryRegion:
    base: int       # 内存区基址
    size: int       # 区域大小
    mem_type: str   # MEM_IMAGE（磁盘映像映射）或 MEM_PRIVATE（私有匿名分配）
    protect: str    # 页面保护属性，如 RX、RW、RWX
    has_mz: bool    # 区域起始处是否可见 PE "MZ" 魔数头


def is_covered_by_peb(region: MemoryRegion, modules: List[PebModule]) -> str:
    """检查内存区域是否落在已知 PEB 注册模块的地址区间内。"""
    for mod in modules:
        if mod.base <= region.base < (mod.base + mod.size):
            return mod.name
    return ""


def audit_memory_snapshot(modules: List[PebModule], regions: List[MemoryRegion]) -> None:
    """遍历虚拟内存快照，识别无磁盘映像支撑的可执行区域（Unbacked Executable Memory）。"""
    print("=== 虚拟内存与 PEB 模块一致性审计报告（模拟样本）===")
    for idx, reg in enumerate(regions, start=1):
        owner = is_covered_by_peb(reg, modules)
        is_exec = "X" in reg.protect

        # 核心检测逻辑：具备执行权限但未在 PEB 登记，或属于 MEM_PRIVATE 匿名可执行页
        if is_exec and (not owner or reg.mem_type == "MEM_PRIVATE"):
            reason = "未关联 PEB 模块的私有可执行内存（疑似手工映射或无文件执行区）"
            header_note = "可见 MZ 头" if reg.has_mz else "头部已被抹除或非标准头"
            print(
                f"[ALERT] 区域#{idx} 0x{reg.base:012X} (大小 0x{reg.size:X}) | "
                f"{reg.mem_type} | {reg.protect} | {header_note} -> {reason}"
            )
        else:
            label = owner if owner else "非执行私有数据区"
            print(
                f"[ OK  ] 区域#{idx} 0x{reg.base:012X} (大小 0x{reg.size:X}) | "
                f"{reg.mem_type} | {reg.protect} | 归属: {label}"
            )


if __name__ == "__main__":
    # 模拟目标进程 PEB 中已合法加载的模块表
    peb_modules = [
        PebModule("demo_app.exe", 0x00007FF600000000, 0x40000),
        PebModule("ntdll.dll",    0x00007FFB10000000, 0x200000),
        PebModule("kernel32.dll", 0x00007FFB12000000, 0xC0000),
    ]

    # 模拟 VirtualQueryEx 遍历得到的虚拟内存区快照
    mem_regions = [
        MemoryRegion(0x00007FF600001000, 0x10000, "MEM_IMAGE",   "RX",  False),
        MemoryRegion(0x000001E200100000, 0x20000, "MEM_PRIVATE", "RW",  False),
        MemoryRegion(0x00007FFB12001000, 0x40000, "MEM_IMAGE",   "RX",  False),
        MemoryRegion(0x000001E240000000, 0x18000, "MEM_PRIVATE", "RWX", False),
    ]

    audit_memory_snapshot(peb_modules, mem_regions)
```

在本地 Python 3.12 环境运行后，实测输出如下：

```text
=== 虚拟内存与 PEB 模块一致性审计报告（模拟样本）===
[ OK  ] 区域#1 0x7FF600001000 (大小 0x10000) | MEM_IMAGE | RX | 归属: demo_app.exe
[ OK  ] 区域#2 0x01E200100000 (大小 0x20000) | MEM_PRIVATE | RW | 归属: 非执行私有数据区
[ OK  ] 区域#3 0x7FFB12001000 (大小 0x40000) | MEM_IMAGE | RX | 归属: kernel32.dll
[ALERT] 区域#4 0x01E240000000 (大小 0x18000) | MEM_PRIVATE | RWX | 头部已被抹除或非标准头 -> 未关联 PEB 模块的私有可执行内存（疑似手工映射或无文件执行区）
```

哪怕区域 #4 刻意抹除了 PE 魔数头（`has_mz=False`）并且未在 PEB 登记，基于内存类型与执行权限的蓝队交叉审计依然能够第一时间精准预警。

---

## 课后动手小练习

### 练习 1：手算 64 位基址重定位（Base Relocation）
假设一个 64 位 DLL 的 `OptionalHeader.ImageBase` 为 `0x0000000180000000`，实际被映射到了 `0x00007FFE40000000`。在 `.reloc` 数据目录中读到一个重定位块：`VirtualAddress = 0x3000`，其中包含一个 16 位条目 `0xA048`。
请回答：
1. 该条目的重定位类型与页内偏移分别是多少？
2. 待修补指针在映像内的 RVA 是多少？
3. 若该位置修补前存放的 64 位指针是 `0x0000000180001234`，修补后的值应为多少？

<details>
<summary>点击查看参考答案与解析</summary>

1. **拆分 16 位条目 `0xA048`**：
   - 高 4 位：`0xA048 >> 12 = 0xA`（十进制 `10`），即 **`IMAGE_REL_BASED_DIR64`**（64 位绝对地址修补）。
   - 低 12 位：`0xA048 & 0x0FFF = 0x048`，即页内偏移 `0x48` 字节。
2. **计算待修补 RVA**：
   - `PatchRVA = Block.VirtualAddress + Offset = 0x3000 + 0x048 = 0x3048`。
3. **计算修补后的 64 位指针**：
   - 偏移差值 `Delta = 0x00007FFE40000000 - 0x0000000180000000 = +0x00007FFCC0000000`。
   - 修补后指针：`0x0000000180001234 + 0x00007FFCC0000000 = 0x00007FFE40001234`（正好等于新基址 `+ 0x1234`）。

</details>

### 练习 2：为什么只靠 `memcpy` 复制磁盘文件无法让 DLL 正常运行？
请结合 PE 结构差异，列出至少 **3 个**导致直接线性拷贝磁盘 DLL 字节到内存后无法执行的根本原因。

<details>
<summary>点击查看参考答案与解析</summary>

1. **节对齐方式不同**：磁盘文件按 `FileAlignment`（常见 `0x200`）排布，而内存运行时指令引用与数据访问基于 `SectionAlignment`（常见 `0x1000`）对应的 `VirtualAddress`（RVA）。不按节表重排，所有相对寻址都会偏移错乱。
2. **绝对地址未重定位**：现代系统默认启用 ASLR，若实际加载基址不等于 `OptionalHeader.ImageBase` 且未处理 `.reloc` 表，所有硬编码全局指针与虚函数表都会指向无效内存。
3. **IAT 未回填**：磁盘上的导入地址表（IAT）仅存放待解析的函数名称或序号引用，尚未填入外部系统 DLL 函数的真实运行时虚拟地址；不解析导入表，任何调用 Win32 API 的指令都会立即崩溃。

</details>

### 练习 3：蓝队误报思考题（JIT 引擎与无文件内存）
在 4.1 节的审计脚本中，所有“未关联 PEB 的 `MEM_PRIVATE` 可执行内存”都会触发告警。但在真实的 `.NET`、Java、浏览器或游戏脚本引擎进程中，这类内存也可能合法出现——请问它们通常来源于什么机制？蓝队如何区分？

<details>
<summary>点击查看参考答案与解析</summary>

- **合法来源**：主要来自 **JIT（Just-In-Time，即时编译器）** 运行时动态生成的本地机器码（如 .NET CLR、V8 引擎、LuaJIT），以及部分合法的动态代码生成缓冲区。
- **区分思路**：
  1. 结合**进程画像**：判断目标进程本身是否加载了 CLR、V8 等已知 JIT 运行时模块，若纯原生 C/C++ 程序突然出现大片 `MEM_PRIVATE` 可执行页，可疑度极高；
  2. 结合**页保护与分配特征**：检查是否长期保持高危的 `RWX` 属性、是否存在异常代码熵值、或线程启动入口/调用栈是否直接源自外部跨进程写入；
  3. 结合**行为关联**：将匿名可执行区域与进程访问历史、异常网络行为或敏感 API 调用链综合研判，而非仅靠单一属性一刀切。

</details>

<!-- NEXT_STEP_NAV_START -->
---

> ⬅️ 上一课：[LoadLibrary 进程加载架构与 Win32 API 底层剖析](./02-simple-ccpp-dll-injector-source-code-tutorial.md) ｜ 📖 [本课目录](./README.md) ｜ ➡️ 下一课：[C# 托管代码与 Win32 P/Invoke 互操作机理](./04-c-dll-injector-tutorial-c-how-to-inject-a-dll.md)
