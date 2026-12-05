# 第 1 课：Windows PE 文件格式精讲——DOS/NT 头、节表、RVA 换算与导入地址表（IAT）（Windows PE File Format: DOS/NT Headers, Sections, Imports (IAT) & Exports）

> 📍 **当前位置**：[首页](../../README.md) › [🧭 通关向导](../../LEARNING-PATH.md) › [阶段 4](../README.md) › [4.5 Windows PE / WinAPI / x64dbg 过渡](./README.md) › 第 1 / 4 课

> | 项目 | 内容 |
> | :--- | :--- |
> | **所属阶段** | [阶段 4：系统化静态/动态分析 + Windows PE/x64dbg 过渡 + 刷题通关](../README.md) |
> | **所属课程** | [4.5 Windows PE 格式、WinAPI 与 x64dbg 动态调试过渡（衔接阶段 5）](./README.md)（第 1 / 4 课） |
> | **原视频 / 课程直达** | [Microsoft Learn：PE Format 官方规范](https://learn.microsoft.com/en-us/windows/win32/debug/pe-format) ｜ [x64dbg 官方项目主页](https://x64dbg.com) |
> | **时长 / 范围** | 衔接专题（4.5 第 1 讲：Windows PE 格式全解） |
> | **前置知识** | 阶段 4.1 ELF 文件结构基础（节与段、入口点、GOT/PLT）、十六进制与小端序（Little-Endian）、C 语言结构体与指针 |
> | **资料溯源与严谨度标注** | 本课为阶段 4 至阶段 5 的核心衔接教材，严格依据 Microsoft Learn 官方《PE Format》规范及 `winnt.h` 结构体定义编写；文中纯 Python 标准库 PE 解析器及 RVA/FOA 换算示例已在本地构造的合规 PE32+ 教学镜像上实测通过，所有偏移与标志位均与官方规范一致。 |

---

## 本节学习目标

学完本课后，你将能够：

1. 建立从 Linux **ELF** 到 Windows **PE（Portable Executable）** 的完整认知映射，清晰解释为何 Windows 可执行文件（`.exe`、`.dll`、`.sys`）在磁盘与内存中的布局存在“对齐拉伸”差异。
2. 熟练定位并解读 PE 核心头部链路：**`IMAGE_DOS_HEADER`（`MZ` / `e_lfanew`）→ `IMAGE_NT_HEADERS`（`PE\0\0` / `FileHeader` / `OptionalHeader`）→ 节表 `IMAGE_SECTION_HEADER[]`**。
3. 彻底掌握 **VA、ImageBase、RVA、FOA（File Offset）** 四者的换算关系，能够依据 `SectionAlignment` 与 `FileAlignment` 手工及编程完成精准的 **RVA ↔ FOA** 映射，并识别未初始化尾区等边界陷阱。
4. 深入理解数据目录中最核心的两张表——**导入表（Import Directory / INT / IAT）**与**导出表（Export Directory / EAT）**的双桥加载机制，为后续分析脱壳、IAT 修复与动态 API 查找打下坚实根基。
5. 能够独立编写纯 Python 零依赖 PE 解析工具，结合蓝队安全审计视角识别编译安全缓解标志（**ASLR / DEP / CFG**）、可疑节权限（`RWX`）以及高熵加壳特征。

---

## 核心英文术语对照表

| 英文术语 | 中文含义 | 本课核心理解 |
| :--- | :--- | :--- |
| **PE / PE32+** | 可移植可执行格式（32/64 位） | Windows 平台下 `.exe`、`.dll`、`.sys` 统一采用的二进制格式；PE32 为 32 位（Magic `0x10B`），PE32+ 为 64 位（Magic `0x20B`） |
| **IMAGE_DOS_HEADER** | DOS 头部（64 字节） | PE 文件最开头的历史兼容结构，逆向最关注前 2 字节魔数 `MZ`（`0x5A4D`）与偏移 `0x3C` 处的 `e_lfanew` |
| **`e_lfanew`** | NT 头偏移字段 | 位于 DOS 头偏移 `0x3C` 的 4 字节整数，直接指明真正 `IMAGE_NT_HEADERS`（`PE\0\0`）在文件中的起始位置 |
| **IMAGE_NT_HEADERS** | NT 头部 | PE 的真正中枢，依次由 4 字节签名 `PE\0\0`、20 字节 `IMAGE_FILE_HEADER` 与 `IMAGE_OPTIONAL_HEADER` 组成 |
| **ImageBase** | 默认加载基址 | 链接器建议操作系统加载该模块的首选虚拟内存基地址（64 位 EXE 常见为 `0x140000000`）；启用 ASLR 后运行期会随机化 |
| **RVA (Relative Virtual Address)** | 相对虚拟地址 | 某目标在内存中的地址相对于模块加载基址 `ImageBase` 的偏移量，与模块最终被加载到哪里无关 |
| **VA (Virtual Address)** | 虚拟地址 | 进程虚拟内存中的绝对地址，满足公式 `VA = ImageBase + RVA` |
| **FOA (File Offset Address)** | 磁盘文件偏移（Raw Offset） | 数据在磁盘静态文件中的字节偏移位置，用十六进制编辑器直接查看文件时使用的就是 FOA |
| **SectionAlignment / FileAlignment** | 内存对齐 / 文件对齐 | 节在内存中通常按 `0x1000`（4 KB 内存页）对齐，在磁盘中通常按 `0x200`（512 字节扇区）对齐，这是 RVA 与 FOA 不同的根源 |
| **Data Directory** | 数据目录表（16 项） | 位于可选头末尾的 `(RVA, Size)` 索引数组，直接指向导出表、导入表、资源表、重定位表、TLS 回调等关键结构 |
| **INT & IAT** | 导入名称表与导入地址表 | 导入表的“双桥”数组：INT（`OriginalFirstThunk`）保留导入函数名/序号，IAT（`FirstThunk`）加载后被系统覆写为真实函数地址 |
| **EAT (Export Address Table)** | 导出地址表 | DLL 用来向外公布函数接口的结构，通过名称表、序号表与函数 RVA 表三组数组实现按名或按序号查址 |
| **DllCharacteristics** | 模块安全缓解标志位 | 可选头中的 2 字节位掩码，标明二进制是否启用 **ASLR**（`DYNAMIC_BASE`）、**DEP**（`NX_COMPAT`）、**CFG**（`GUARD_CF`）等防御机制 |

---

## 一、从 Linux ELF 到 Windows PE：为什么要先啃透 PE 格式？

在阶段 4 的前面几个模块中，我们已经熟悉了 Linux 下的 **ELF** 文件：拿到陌生二进制先看 ELF 头、节区表、程序头和动态链接的 `GOT/PLT`。当你踏入阶段 5 的 Windows 恶意样本分析、软件安全审计或游戏机制研究时，你会发现操作系统换成了 Windows，磁盘上的文件后缀也变成了 `.exe`、`.dll` 或内核驱动 `.sys`——但它们底层遵循的其实是同一种容器规范：**PE（Portable Executable）**。

从设计哲学上看，PE 与 ELF 解决的是完全相同的一组问题：**代码与数据怎么分段存放？内存页读/写/执行权限怎么控制？入口点在哪里？调用外部动态库的函数怎么在运行期找到真实地址？** 先通过下面这张对比表建立迁移锚点：

| 分析维度 | Linux ELF（64 位） | Windows PE32+（64 位） | 逆向关注点 |
| :--- | :--- | :--- | :--- |
| **文件魔数** | `7F 45 4C 46`（`\x7fELF`） | `4D 5A`（`MZ`）+ `e_lfanew` → `50 45 00 00`（`PE\0\0`） | 验证文件合法性、寻找嵌套释放的 PE 样本 |
| **架构与位数判断** | `e_ident[EI_CLASS]` 与 `e_machine` | `FileHeader.Machine` 与 `OptionalHeader.Magic` | 区分 x86（PE32）与 x64（PE32+）决定调试器版本 |
| **程序入口点** | `e_entry`（虚拟地址或偏移） | `OptionalHeader.AddressOfEntryPoint`（**RVA**） | 定位 CRT 初始化或脱壳后的原始入口点（OEP） |
| **内存与磁盘视图** | 节表（Section）与程序头（Segment）分离 | **统一由节表（Section Header）描述**，配合两套对齐粒度 | 磁盘偏移（FOA）与内存偏移（RVA）必须换算 |
| **动态库文件** | 共享对象 `.so` | 动态链接库 `.dll` | 查看导出表（EAT）获知库对外提供的接口 |
| **外部函数解析** | `.plt` + `.got.plt`（支持延迟绑定） | 导入表 `INT` + `IAT`（加载器默认启动时直接填表） | 快速画像程序行为，识别加壳隐藏导入表 |
| **常见防御缓解** | PIE / NX / Canary / RELRO | ASLR / DEP / `/GS` Cookie / CFG | 评估二进制自身安全加固强度 |

为了直观把握 Windows 加载器（Loader）和逆向分析工具是如何自顶向下解析一个 PE 文件的，请先看下面的整体定位流程图：

```mermaid
flowchart TD
    A["磁盘 PE 文件起始 0x00"] --> B["IMAGE_DOS_HEADER (64字节): 校验 MZ 与读取 0x3C 处 e_lfanew"]
    B --> C["跳转到 e_lfanew 定位 IMAGE_NT_HEADERS"]
    C --> D["校验 4 字节签名 PE00 (50 45 00 00)"]
    D --> E["IMAGE_FILE_HEADER (20字节): 架构、节数量、可选头大小"]
    E --> F["IMAGE_OPTIONAL_HEADER: Magic、OEP、ImageBase、对齐粒度、安全缓解标志"]
    F --> G["DataDirectory[0..15]: 导出表(0) / 导入表(1) / 资源(2) / 重定位(5) / TLS(9)"]
    F --> H["紧随可选头之后: 节表 IMAGE_SECTION_HEADER[NumberOfSections]"]
    H --> I["按 SectionAlignment 将各节映射到虚拟内存并赋予 R/W/X 页权限"]
    G --> J["加载器解析导入表加载依赖 DLL 并把真实 API 地址写入 IAT"]
    I --> K["控制权移交至 ImageBase + AddressOfEntryPoint 执行"]
    J --> K
```

---

## 二、自顶向下解剖 PE 文件头：从 `MZ` 走到节表

很多初学者第一次打开十六进制编辑器看 `.exe` 文件时，会被满屏的字节吓住。其实，PE 的头部布局非常规整，而且**在逆向分析中，你并不需要死背全部上百个字段，只需牢牢抓住决定加载与行为的 20 个核心字段**。

### 2.1 磁盘视图 vs 内存视图：为什么 PE 会“拉伸”？

在展开字段之前，先看清楚 PE 文件在**磁盘上**和**被 Windows 加载进虚拟内存后**的形态差异：

```text
   磁盘文件静态视图 (FOA, FileAlignment = 0x200)            进程虚拟内存视图 (RVA, SectionAlignment = 0x1000)
+-----------------------------------------------+        +---------------------------------------------------+
| 0x0000  IMAGE_DOS_HEADER (MZ, e_lfanew=0x80)  |        | +0x0000  PE Headers (原样映射, 只读 R--)           |
| 0x0040  DOS Stub ("This program cannot...")   |  映射  |          (DOS 头 + NT 头 + 全部节表)               |
| 0x0080  IMAGE_NT_HEADERS (PE\0\0 + File + Opt)| =====> | +0x0200  [零填充至下一个内存页边界]                |
| 0x0188  Section Headers (.text/.rdata/.data)  |        +---------------------------------------------------+
+-----------------------------------------------+        | +0x1000  .text 节 (R-X, 代码执行区)                |
| 0x0200  .text 原始数据 (RawSize = 0x200)      | =====> |          (0x1000 ~ 0x111F 有效代码, 余下补零)       |
+-----------------------------------------------+        +---------------------------------------------------+
| 0x0400  .rdata 原始数据 (RawSize = 0x200)     | =====> | +0x2000  .rdata 节 (R--, 常量字符串与导入表)        |
+-----------------------------------------------+        +---------------------------------------------------+
| 0x0600  .data 原始数据 (RawSize = 0x200)      | =====> | +0x3000  .data 节 (RW-, 已初始化全局数据)           |
+-----------------------------------------------+        | +0x3200  [.data 尾部 0x200 字节未初始化区, 内存清零] |
  文件总大小 = 0x800 (2048 字节)                          +---------------------------------------------------+
                                                           SizeOfImage = 0x4000 (16384 字节)
```

为什么要有两套对齐粒度？原因很朴素：
- **磁盘空间要紧凑**：传统硬盘扇区大小为 `0x200`（512 字节），所以 `FileAlignment` 默认取 `0x200`，避免每个小节都浪费几 KB 磁盘空间。
- **内存权限按页隔离**：x86/x64 CPU 的虚拟内存页保护粒度最小为 `0x1000`（4096 字节），不可能把同一个内存页的前半页设为可执行（`R-X`）、后半页设为可写（`RW-`）。因此 `SectionAlignment` 默认取 `0x1000`，让不同权限的节各自独占独立的物理/虚拟页，保障 **W^X（写与执行互斥）** 安全原则。

### 2.2 第一关：DOS 头（`IMAGE_DOS_HEADER`）与 Rich Header

PE 文件前 `0x40`（64）字节是历史遗留的 MS-DOS 头。如果有人真的在古老的纯 DOS 环境下运行这个 `.exe`，系统会执行紧跟在 DOS 头后面的 16 位实模式 **DOS Stub** 程序，在屏幕上打印著名的 `"This program cannot be run in DOS mode."` 然后退出。

在现代逆向分析中，DOS 头只需要记住两个位置：
- **偏移 `0x00`（2 字节）`e_magic`**：固定为 `0x5A4D`（小端序存储为字节 `4D 5A`，即 ASCII `"MZ"`，纪念微软早期架构师 Mark Zbikowski）。
- **偏移 `0x3C`（4 字节）`e_lfanew`**：指向真正的 `IMAGE_NT_HEADERS` 在磁盘中的偏移（例如 `0x00000080` 或 `0x000000F0`）。

> [!TIP]
> **逆向视角衔接：不要忽视 DOS Stub 与 `PE\0\0` 之间的 Rich Header！**
> 只要是用微软 MSVC 链接器编译的 PE 文件，在 DOS Stub 与 `e_lfanew` 之间通常会嵌入一段经 XOR 掩码编码的未公开元数据，末尾带有 ASCII 标志 `"Rich"`。蓝队威胁情报分析师经常解析 **Rich Header** 中的工具链产品 ID 与编译构建号，用来判断不同样本是否由同一套开发环境（如特定版本的 Visual Studio）编译生成。

### 2.3 第二关：NT 头（`IMAGE_NT_HEADERS`）

跳转到 `e_lfanew` 后，正式进入 PE 的核心控制室，它由三部分紧密相连组成：

1. **Signature（4 字节）**：固定为 `50 45 00 00`（ASCII `"PE\0\0"`）。
2. **标准文件头 `IMAGE_FILE_HEADER`（固定 20 字节）**：
   - `Machine`（2 字节）：目标 CPU 架构。`0x014C` 表示 x86（32 位），`0x8664` 表示 AMD64（x86-64 64 位），`0xAA64` 表示 ARM64。
   - `NumberOfSections`（2 字节）：节表里的节数量，遍历节表全靠它作为循环次数上限。
   - `TimeDateStamp`（4 字节）：链接生成的 UNIX 时间戳（注意：现代确定性构建 `/BREPRO` 或恶意样本经常伪造该字段，切勿盲信）。
   - `SizeOfOptionalHeader`（2 字节）：紧跟其后的可选头字节长度。标准 PE32 为 `0xE0`（224 字节），标准 PE32+ 为 `0xF0`（240 字节）。**定位节表时务必用 `OptionalHeader起始 + SizeOfOptionalHeader`，绝不要硬编码偏移！**
   - `Characteristics`（2 字节）：文件属性位，例如 `0x0002`（可执行镜像）、`0x2000`（`IMAGE_FILE_DLL`，标识这是 DLL 而非 EXE）。
3. **可选头 `IMAGE_OPTIONAL_HEADER`（名字叫 Optional，但对所有 EXE/DLL 都是必需的！）**：
   - `Magic`（2 字节）：**区分 32 位与 64 位 PE 结构的权威依据**——`0x010B` 为 PE32，`0x020B` 为 PE32+。两者在 `ImageBase` 及后续若干字段的宽度（4 字节 vs 8 字节）不同。
   - `AddressOfEntryPoint`（4 字节）：程序入口点的 **RVA**。加载执行后，第一条指令的地址就是 `实际ImageBase + AddressOfEntryPoint`。对于 DLL，它指向 `DllMain`。
   - `ImageBase`（PE32 为 4 字节 / PE32+ 为 8 字节）：首选加载基址。64 位 EXE 默认为 `0x0000000140000000`，DLL 默认为 `0x0000000180000000`（32 位默认为 `0x00400000` / `0x10000000`）。
   - `SectionAlignment` 与 `FileAlignment`（各 4 字节）：内存与磁盘对齐粒度。
   - `SizeOfImage` 与 `SizeOfHeaders`（各 4 字节）：整个镜像加载到内存后的总字节数，以及所有头部（DOS+NT+节表）按 `FileAlignment` 对齐后的大小。
   - `Subsystem`（2 字节）：子系统类型。`2` 代表图形界面（GUI，不弹黑框），`3` 代表控制台（CUI），`1` 代表内核原生驱动（Native）。
   - `DllCharacteristics`（2 字节）：**软件安全与防御审计必查字段**！核心缓解标志包括：
     - `0x0040`（`DYNAMIC_BASE`）：启用 **ASLR**，每次加载随机化 `ImageBase`，显著增加硬编码地址类内存攻击的难度。
     - `0x0020`（`HIGH_ENTROPY_VA`）：64 位高熵 ASLR，扩大基址随机化空间。
     - `0x0100`（`NX_COMPAT`）：启用 **DEP（数据执行保护）**，标记栈与堆内存不可执行。
     - `0x4000`（`GUARD_CF`）：启用 **CFG（Control Flow Guard）**，在间接函数调用前校验目标地址合法性。
   - `DataDirectory[16]`（每项 8 字节：`VirtualAddress` RVA + `Size`）：共有 16 个目录槽位，最常打交道的是：
     - 索引 `0`：**导出表（Export Directory）**
     - 索引 `1`：**导入表（Import Directory）**
     - 索引 `2`：**资源表（Resource Directory）**（图标、对话框、版本信息，甚至藏匿配置数据）
     - 索引 `5`：**基址重定位表（Base Relocation Table）**（ASLR 改变基址时用于修正绝对地址引用）
     - 索引 `9`：**TLS 目录（Thread Local Storage）**（TLS 回调函数会在 `AddressOfEntryPoint` **之前**运行，是分析隐藏初始化逻辑和反调试的重点检查项！）
     - 索引 `12`：**IAT 范围（Import Address Table）**

### 2.4 第三关：节表（`IMAGE_SECTION_HEADER`）

紧接可选头之后，是一个连续的 `IMAGE_SECTION_HEADER` 结构体数组，每项固定 **40 字节**，核心字段只有 6 个：

- `Name`（8 字节）：节名（不保证以 `\0` 结尾），常见正常节名包括：
  - `.text`：编译后的可执行机器码（权限 `R-X`）。
  - `.rdata`：只读数据，含常量字符串、导入/导出表、虚函数表（权限 `R--`）。
  - `.data`：已初始化的全局/静态变量（权限 `RW-`）。
  - `.pdata`：64 位 Windows 特有的异常处理函数表（`RUNTIME_FUNCTION`），记录每个非叶函数的起止 RVA，**逆向中即使完全剥离了符号，`.pdata` 也能帮 Ghidra 极其精准地切分出所有函数边界！**
  - `.rsrc`：图标、菜单、版本等资源数据。
  - `.reloc`：基址重定位数据（支持 ASLR）。
- `VirtualSize`（4 字节）：该节在内存中未对齐前的真实大小。
- `VirtualAddress`（4 字节）：该节加载到内存中的起始 **RVA**。
- `SizeOfRawData`（4 字节）：该节在磁盘上对齐后的实际存储字节数。
- `PointerToRawData`（4 字节）：该节在磁盘中的起始偏移 **FOA**。
- `Characteristics`（4 字节）：节属性标志，高 3 位决定内存页权限：
  - `0x20000000`：`IMAGE_SCN_MEM_EXECUTE`（可执行 `X`）
  - `0x40000000`：`IMAGE_SCN_MEM_READ`（可读 `R`）
  - `0x80000000`：`IMAGE_SCN_MEM_WRITE`（可写 `W`）

> [!TIP]
> **逆向视角衔接：3 秒通过节表识别疑似加壳（Packed）样本**
> 正常 MSVC/MinGW 编译的 PE 文件，代码节 `.text` 权限是严格的 `R-X`，数据节是 `RW-` 或 `R--`，且磁盘大小与内存大小大体相当。但当你打开一个未知样本看到以下任意信号时，极可能遇到了压缩壳或保护壳：
> 1. 出现非标准节名（如 `UPX0` / `UPX1`、`.vmp0`、`.aspack` 或空白节名）；
> 2. 某个节同时拥有 **`RWX`（可读+可写+可执行）** 权限——因为解壳代码需要先把加密载荷解密写进内存，再直接跳进去执行；
> 3. 某节的 `SizeOfRawData == 0` 而 `VirtualSize` 极大（例如 `0x20000`），说明磁盘上它是空的，专门留给运行期解压代码；
> 4. 节的香农熵（Shannon Entropy）接近极限值 `8.0`（一般高于 `7.0`~`7.2` 即高度疑似压缩或加密数据）。

---

## 三、逆向工程师的必修数学题：VA、RVA 与 FOA 精准换算

当你在静态分析工具（如 Ghidra）中看到一条指令引用了字符串地址 `0x140002120`，而你想直接用十六进制编辑器或 Python 脚本从磁盘 `.exe` 文件里把这条字符串抠出来、或者修改一个字节打补丁时，你就必须完成 **VA → RVA → FOA** 的坐标换算。

### 3.1 核心换算公式

1. **虚拟地址与相对虚拟地址互转**：
   $$\text{RVA} = \text{VA} - \text{ImageBase} \quad \Longleftrightarrow \quad \text{VA} = \text{ImageBase} + \text{RVA}$$
2. **相对虚拟地址转磁盘偏移（RVA → FOA）**：
   - **特例（头部区）**：若 $\text{RVA} < \text{SizeOfHeaders}$，头部在磁盘与内存按 1:1 映射，因此 $\text{FOA} = \text{RVA}$。
   - **常规（节区内）**：遍历节表，寻找满足 $\text{VirtualAddress} \le \text{RVA} < \text{VirtualAddress} + \max(\text{VirtualSize}, \text{SizeOfRawData})$ 的目标节，计算节内偏移 $\Delta = \text{RVA} - \text{VirtualAddress}$：
     - 若 $\Delta < \text{SizeOfRawData}$，则：
       $$\text{FOA} = \text{PointerToRawData} + (\text{RVA} - \text{VirtualAddress})$$
     - 若 $\Delta \ge \text{SizeOfRawData}$，说明该 RVA 位于内存中由操作系统补零扩展的未初始化区域（类似 ELF 的 `.bss`），**磁盘文件上根本不存在对应的字节**！

### 3.2 手工演练：一步步算出精确偏移

假设有一个 64 位 PE 文件，`ImageBase = 0x140000000`，节表如下：

| 节名 | `VirtualAddress` | `VirtualSize` | `PointerToRawData` | `SizeOfRawData` |
| :--- | :--- | :--- | :--- | :--- |
| `.text` | `0x1000` | `0x0120` | `0x0200` | `0x0200` |
| `.rdata` | `0x2000` | `0x01A0` | `0x0400` | `0x0200` |
| `.data` | `0x3000` | `0x0400` | `0x0600` | `0x0200` |

**目标 1**：反汇编里看到常量字符串虚拟地址 `VA = 0x140002120`，求它在磁盘文件中的偏移 `FOA`。
- 第 1 步求 RVA：`RVA = 0x140002120 - 0x140000000 = 0x2120`。
- 第 2 步定所属节：检查 `.rdata`，范围 `[0x2000, 0x2000 + 0x200)` 即 `[0x2000, 0x2200)`，命中！
- 第 3 步算节内偏移：`Δ = 0x2120 - 0x2000 = 0x120`，且 `0x120 < SizeOfRawData (0x200)`，磁盘中存在实体。
- 第 4 步求 FOA：`FOA = PointerToRawData + Δ = 0x0400 + 0x120 = 0x0520`。

**目标 2**：反汇编访问全局变量 `VA = 0x140003280`（`RVA = 0x3280`）。
- 命中 `.data`（内存范围 `[0x3000, 0x3400)`），节内偏移 `Δ = 0x280`。
- 但 `.data` 的 `SizeOfRawData` 只有 `0x200`，`0x280 >= 0x200`！这说明该全局变量初始值为 0，链接器为了节省磁盘体积没有存进文件，加载器会在内存映射时自动清零。

> [!WARNING]
> **常见坑点与避坑指南**
> 1. **切勿把 `AddressOfEntryPoint` 当作磁盘偏移**：如果 `AddressOfEntryPoint = 0x1000`，直接拿十六进制编辑器跳到文件偏移 `0x1000` 是完全错误的，必须先经过 `RVA → FOA` 换算（在上例中对应文件偏移 `0x0200`）。
> 2. **动态调试时不要死记静态 `ImageBase`**：现代 Windows 默认启用 ASLR，程序在 Ghidra 中默认显示 `0x140000000`，而在 x64dbg 实际运行时基址可能变成 `0x7FF6A1000000`。跨工具同步位置时，永远以 **RVA（当前地址减去当前模块基址）** 作为通用桥梁！
> 3. **防范节区重叠与边界校验缺失**：编写自动化 PE 解析脚本时，必须检查 `offset_in_sec < SizeOfRawData` 以及最终 `FOA < 文件总长度`，否则遇到未初始化区或畸形样本就会读错字节甚至越界崩溃。

---

## 四、Windows 动态链接的灵魂：导入表（INT/IAT）与导出表（EAT）

如果说节表是 PE 文件的“骨骼”，那么 **导入表（Import Table）** 和 **导出表（Export Table）** 就是它与 Windows 操作系统沟通的“神经网络”。

### 4.1 导入表双桥结构：INT 与 IAT 的分工协作

绝大多数 Windows 程序不会从零编写读写文件、弹窗或连网的底层代码，而是调用系统 DLL（如 `KERNEL32.dll`、`USER32.dll`、`WS2_32.dll`）提供的 API。数据目录第 2 项 `DataDirectory[1]` 指向一个以**全零结构体结尾**的 `IMAGE_IMPORT_DESCRIPTOR` 数组——**每一个被依赖的 DLL 对应数组中的一项（20 字节）**：

```c
typedef struct _IMAGE_IMPORT_DESCRIPTOR {
    DWORD OriginalFirstThunk; // 指向 INT (导入名称表 / Import Lookup Table) 的 RVA
    DWORD TimeDateStamp;      // 绑定时间戳（常规情况下为 0）
    DWORD ForwarderChain;     // 转发链索引（常规为 0 或 -1）
    DWORD Name;               // 指向依赖 DLL 名称字符串（如 "KERNEL32.dll"）的 RVA
    DWORD FirstThunk;         // 指向 IAT (导入地址表) 的 RVA
} IMAGE_IMPORT_DESCRIPTOR;
```

最精妙的设计在于 **`OriginalFirstThunk`（INT）与 `FirstThunk`（IAT）组成的双桥架构**。请对照下面的 ASCII 图理解它在“磁盘静止态”与“内存加载态”发生的戏剧性变化：

```text
                       IMAGE_IMPORT_DESCRIPTOR ("KERNEL32.dll")
                         /                                  \
           OriginalFirstThunk (RVA)                   FirstThunk (RVA)
                     |                                        |
                     v                                        v
  【磁盘上 & 加载后均保持不变】                    【加载前同 INT；加载后被 Windows 加载器覆写！】
  +-----------------------------+              +-------------------------------------------+
  | INT[0]: RVA -> IMAGE_IMPORT |   磁盘阶段    | IAT[0]: (磁盘) RVA -> "CreateFileW"       |
  |         _BY_NAME            | ===========> |         (内存) 0x00007FF812345670 (真实VA) |
  |   { Hint: 0x010A,           |              +-------------------------------------------+
  |     Name: "CreateFileW\0" } |              | IAT[1]: (磁盘) RVA -> "ExitProcess"       |
  +-----------------------------+              |         (内存) 0x00007FF812349AB0 (真实VA) |
  | INT[1]: RVA -> "ExitProcess"|              +-------------------------------------------+
  +-----------------------------+              | IAT[2]: 0x0000000000000000 (结束哨兵)      |
  | INT[2]: 0x0000000000000000  |              +-------------------------------------------+
  +-----------------------------+                                   ^
                                                                    |
                           .text 中的机器码通过 RIP 相对寻址间接调用：
                           call qword ptr [rip + offset_to_IAT_0] --+
```

理解这张图，就打通了 Windows 二进制静态与动态分析的任督二脉：
1. **代码如何调用外部 API？** 编译 `.text` 代码时，编译器根本不知道将来 `KERNEL32.dll` 会被 ASLR 随机加载到哪里，所以代码里生成的全部是针对本模块内部固定 IAT 槽位的间接调用（x64 下形如 `call qword ptr [rip + 0x105A]`）。
2. **加载器在启动瞬间做了什么？** Windows 加载器读取每个导入描述符，把对应的 DLL 映射进进程地址空间；然后遍历 `INT`（如果 `OriginalFirstThunk` 为 0，则直接读磁盘版 `IAT`），根据函数名（`IMAGE_IMPORT_BY_NAME`）或序号（最高位为 1 时低 16 位为 **Ordinal 序号**）查到函数在内存中的真实虚拟地址，**依次填入 `IAT` 的对应槽位**。
3. **为什么需要保留一份看似冗余的 `INT`？** 一旦程序加载运行，`IAT` 里的函数名 RVA 就被真实函数地址覆盖掉了；保留只读的 `INT`，使得调试器、转储工具以及绑定失败回退机制依然能知道每个槽位原本对应哪个 API 名称！

> [!TIP]
> **逆向视角衔接：IAT 与蓝队分析/脱壳修复的三大实战关联**
> 1. **静态行为画像**：面对一个陌生 PE 样本，蓝队分析师往往**先看导入表，再看汇编**。如果 IAT 出现 `WinHttpOpen` + `CryptEncrypt` + `RegSetValueExW`，程序大概率涉及网络通信、加密与注册表配置；如果整个程序长达几百 KB 却只导入了 `LoadLibraryA` 和 `GetProcAddress` 两个函数，几乎可以断定它**加壳或采用了动态 API 解析**。
> 2. **脱壳与 Scylla IAT 重建（衔接第 3 课）**：加壳程序把真实导入表藏起来了，在内存中自行解壳后把 API 地址填回原始 IAT。当你在 x64dbg 中到达 OEP 并把内存镜像转储（Dump）回磁盘时，必须借助 **Scylla** 扫描内存中被填好的 IAT 指针，反查它们所属的 DLL 与函数名，重新生成一张完整的导入表写回磁盘文件，脱壳后的文件才能在下次重新运行！
> 3. **IAT Hook 检测（防御视角）**：某些监控工具或异常模块会在内存运行时篡改某目标进程的 IAT 槽位，把原本指向 `KERNEL32!CreateFileW` 的指针改成自定义拦截函数地址。安全检测程序只需逐项检查进程内存中 IAT 的每个指针是否落在该 DLL 合法代码节的内存地址区间内，就能快速揪出 IAT Hook。

### 4.2 导出表（EAT）：DLL 如何对外“挂牌营业”？

与 EXE 侧重导入表不同，DLL（例如 `kernel32.dll`、`ntdll.dll`）的核心亮点是位于 `DataDirectory[0]` 的**导出表（`IMAGE_EXPORT_DIRECTORY`）**。当你调用 `GetProcAddress(hModule, "CreateFileW")` 时，操作系统底层正是通过导出表里的**三个并行数组**完成查找：

1. **`AddressOfNames`（名称 RVA 数组）**：按字典序排列所有以名称导出的函数名字符串 RVA（方便二分查找）。假设在第 `i` 项匹配到了 `"CreateFileW"`。
2. **`AddressOfNameOrdinals`（序号索引数组，16 位 `WORD`）**：取出 `ordinalIndex = AddressOfNameOrdinals[i]`。**注意：不能直接用 `i` 去查函数地址数组！**因为有些函数可能仅按序号导出而没有名字。
3. **`AddressOfFunctions`（函数地址 RVA 数组）**：最终取出 `funcRVA = AddressOfFunctions[ordinalIndex]`，加上该 DLL 的加载基址 `DllBase`，即得到函数真实内存地址（若该 RVA 竟然落在导出表自身范围内，说明它是一个 **Export Forwarder 转发函数**，指向诸如 `"NTDLL.RtlAllocateHeap"` 的转发字符串）。

记住这三步查表逻辑！在第 2 课学习 **PEB 模块链表** 时，你将会看到它与 EAT 是如何无缝配合的。

---

## 五、动手实操：用纯 Python 零依赖编写教学级 PE 解析器

光看结构体定义容易遗忘，亲手把解析逻辑写成代码才算真正掌握。下面这段 `pe_inspector.py` **完全零第三方依赖**（仅用 Python 3 标准库 `struct`、`math`、`sys`），同时内置了一个完全符合微软 PE32+ 规范的最小教学镜像构造器：
- 在 Linux、macOS 或 Windows 上直接运行 `python3 pe_inspector.py --demo`，即可立刻观察完整解析、熵值计算、安全缓解标志、双桥导入表及 RVA→FOA 边界演练；
- 传入任意真实 Windows `.exe` 或 `.dll` 路径（如 `python3 pe_inspector.py notepad.exe`），还能直接分析真实 PE32 / PE32+ 文件！

```python
#!/usr/bin/env python3
"""
教学级纯 Python PE (PE32 / PE32+) 解析器
功能：解析 DOS/NT 头、安全缓解标志、节表、RVA<->FOA 换算与导入表 (INT/IAT)
依赖：仅使用 Python 3 标准库，支持直接分析真实 .exe/.dll 或运行 --demo 教学镜像
"""

import math
import struct
import sys

# 常见 Machine 架构标识（源自微软 winnt.h）
MACHINE_TYPES = {
    0x014C: "IMAGE_FILE_MACHINE_I386 (x86 32-bit)",
    0x8664: "IMAGE_FILE_MACHINE_AMD64 (x86-64 64-bit)",
    0xAA64: "IMAGE_FILE_MACHINE_ARM64 (ARM64)",
}

# 关键编译安全缓解标志位（OptionalHeader.DllCharacteristics）
DLL_MITIGATION_FLAGS = [
    (0x0020, "HIGH_ENTROPY_VA (64位高熵ASLR)"),
    (0x0040, "DYNAMIC_BASE (ASLR 地址随机化)"),
    (0x0080, "FORCE_INTEGRITY (强制代码签名校验)"),
    (0x0100, "NX_COMPAT (DEP 数据执行保护)"),
    (0x0400, "NO_SEH (禁用结构化异常处理)"),
    (0x4000, "GUARD_CF (CFG 控制流防护)"),
]


def calc_entropy(data: bytes) -> float:
    """计算字节块的香农熵（0.0 ~ 8.0），加壳或加密节通常 > 7.0"""
    if not data:
        return 0.0
    freq = [0] * 256
    for b in data:
        freq[b] += 1
    length = len(data)
    entropy = 0.0
    for count in freq:
        if count > 0:
            p = count / length
            entropy -= p * math.log2(p)
    return entropy


def rva_to_foa(rva: int, sections: list, size_of_headers: int):
    """
    将相对虚拟地址 (RVA) 转换为磁盘文件偏移 (FOA)
    返回 (foa, 所属节名) 或 (None, 错误原因)
    """
    # 情况 1：RVA 落在 PE 头部区域内，磁盘与内存按 1:1 映射
    if rva < size_of_headers:
        return rva, "<PE Headers>"

    # 情况 2：遍历节表，定位包含该 RVA 的目标节
    for sec in sections:
        v_start = sec["VirtualAddress"]
        # 内存中实际占用区间取 VirtualSize 与 SizeOfRawData 的较大值
        v_span = max(sec["VirtualSize"], sec["SizeOfRawData"])
        if v_start <= rva < v_start + v_span:
            offset_in_sec = rva - v_start
            # 若偏移超出磁盘实际存储大小，说明属于未初始化的零填充区（如 .bss）
            if offset_in_sec >= sec["SizeOfRawData"]:
                return None, f"位于节 {sec['Name']} 的未初始化尾部（磁盘无对应字节）"
            foa = sec["PointerToRawData"] + offset_in_sec
            return foa, sec["Name"]

    return None, "RVA 未落入任何有效节区"


def read_cstring(blob: bytes, offset: int) -> str:
    """从字节流指定偏移处读取以 \\x00 结尾的 ASCII 字符串"""
    if offset is None or offset < 0 or offset >= len(blob):
        return "<invalid-offset>"
    end = blob.find(b"\x00", offset)
    if end == -1:
        end = len(blob)
    return blob[offset:end].decode("ascii", errors="replace")


def format_section_perms(chars: int) -> str:
    """将节 Characteristics 标志位格式化为易读的 R/W/X 权限字符串"""
    r = "R" if (chars & 0x40000000) else "-"
    w = "W" if (chars & 0x80000000) else "-"
    x = "X" if (chars & 0x20000000) else "-"
    return f"{r}{w}{x}"


def parse_pe(blob: bytes, query_rvas=None):
    """完整解析 PE32 / PE32+ 二进制字节流"""
    # 1. 解析 IMAGE_DOS_HEADER（检查 MZ 魔数与偏移 0x3C 的 e_lfanew）
    if len(blob) < 0x40 or blob[:2] != b"MZ":
        raise ValueError("不是合法的 PE 文件：缺少 MZ 魔数")
    e_lfanew = struct.unpack_from("<I", blob, 0x3C)[0]

    # 2. 解析 IMAGE_NT_HEADERS 签名（PE\x00\x00）
    if blob[e_lfanew:e_lfanew + 4] != b"PE\x00\x00":
        raise ValueError(f"偏移 0x{e_lfanew:X} 处未找到 PE\\0\\0 签名")

    # 3. 解析 IMAGE_FILE_HEADER（紧接签名后的 20 字节）
    fh_off = e_lfanew + 4
    machine, num_sections, timestamp, _, _, opt_size, file_chars = struct.unpack_from(
        "<HHIIIHH", blob, fh_off
    )

    # 4. 解析 IMAGE_OPTIONAL_HEADER（区分 PE32=0x10B 与 PE32+=0x20B）
    opt_off = fh_off + 20
    magic = struct.unpack_from("<H", blob, opt_off)[0]
    if magic == 0x20B:
        is_pe64 = True
        pe_type = "PE32+ (64-bit)"
        entry_rva = struct.unpack_from("<I", blob, opt_off + 16)[0]
        image_base = struct.unpack_from("<Q", blob, opt_off + 24)[0]
        sec_align, file_align = struct.unpack_from("<II", blob, opt_off + 32)
        size_of_image, size_of_headers = struct.unpack_from("<II", blob, opt_off + 56)
        subsystem, dll_chars = struct.unpack_from("<HH", blob, opt_off + 68)
        dd_count = struct.unpack_from("<I", blob, opt_off + 108)[0]
        dd_off = opt_off + 112
    elif magic == 0x10B:
        is_pe64 = False
        pe_type = "PE32 (32-bit)"
        entry_rva = struct.unpack_from("<I", blob, opt_off + 16)[0]
        image_base = struct.unpack_from("<I", blob, opt_off + 28)[0]
        sec_align, file_align = struct.unpack_from("<II", blob, opt_off + 32)
        size_of_image, size_of_headers = struct.unpack_from("<II", blob, opt_off + 56)
        subsystem, dll_chars = struct.unpack_from("<HH", blob, opt_off + 68)
        dd_count = struct.unpack_from("<I", blob, opt_off + 92)[0]
        dd_off = opt_off + 96
    else:
        raise ValueError(f"未知的 OptionalHeader Magic: 0x{magic:X}")

    print("=" * 72)
    print(f"[+] 基本头信息 ({pe_type})")
    print(f"    e_lfanew (NT 头偏移) : 0x{e_lfanew:08X}")
    print(f"    Machine 架构         : 0x{machine:04X} -> {MACHINE_TYPES.get(machine, 'Unknown')}")
    print(f"    ImageBase 默认基址   : 0x{image_base:016X}")
    print(f"    EntryPoint (RVA/VA)  : RVA=0x{entry_rva:08X} | 默认VA=0x{image_base + entry_rva:016X}")
    print(f"    对齐粒度             : SectionAlignment=0x{sec_align:X} | FileAlignment=0x{file_align:X}")
    print(f"    镜像/头大小          : SizeOfImage=0x{size_of_image:X} | SizeOfHeaders=0x{size_of_headers:X}")
    print(f"    Subsystem            : {subsystem} (2=GUI, 3=CUI控制台)")

    # 输出防御缓解特性摘要
    enabled_mitigations = [name for bit, name in DLL_MITIGATION_FLAGS if dll_chars & bit]
    print(f"    安全缓解标志 (0x{dll_chars:04X}):")
    for m in enabled_mitigations:
        print(f"      - [已启用] {m}")

    # 5. 解析节表（IMAGE_SECTION_HEADER，每项 40 字节）
    sec_table_off = opt_off + opt_size
    sections = []
    print("\n[+] 节表信息 (Section Headers)")
    print(f"    {'Name':<10} {'VirtAddr':<10} {'VirtSize':<10} {'RawAddr':<10} {'RawSize':<10} {'Perm':<6} {'Ent':<6} {'Note'}")
    print("    " + "-" * 78)
    for i in range(num_sections):
        off = sec_table_off + i * 40
        raw_name, v_size, v_addr, r_size, r_addr, _, _, _, _, s_chars = struct.unpack_from(
            "<8sIIIIIIHHI", blob, off
        )
        name = raw_name.split(b"\x00", 1)[0].decode("ascii", errors="replace")
        sec_bytes = blob[r_addr:r_addr + r_size]
        ent = calc_entropy(sec_bytes)
        perms = format_section_perms(s_chars)

        notes = []
        if perms == "RWX":
            notes.append("高危:可读可写可执行(疑似加壳/自修改)")
        if ent >= 7.0:
            notes.append("高熵(疑似压缩/加密)")
        if v_size > r_size and r_size > 0:
            notes.append("内存大于磁盘(含未初始化尾区)")
        note_str = "; ".join(notes) if notes else "正常"

        sections.append({
            "Name": name,
            "VirtualAddress": v_addr,
            "VirtualSize": v_size,
            "PointerToRawData": r_addr,
            "SizeOfRawData": r_size,
            "Characteristics": s_chars,
        })
        print(
            f"    {name:<10} 0x{v_addr:08X} 0x{v_size:08X} "
            f"0x{r_addr:08X} 0x{r_size:08X} {perms:<6} {ent:<6.2f} {note_str}"
        )

    # 6. 解析数据目录[1]：导入表 (Import Directory)
    if dd_count > 1:
        imp_rva, imp_size = struct.unpack_from("<II", blob, dd_off + 1 * 8)
        print(f"\n[+] 导入表 (Import Directory: RVA=0x{imp_rva:08X}, Size=0x{imp_size:X})")
        if imp_rva != 0:
            imp_foa, _ = rva_to_foa(imp_rva, sections, size_of_headers)
            thunk_fmt = "<Q" if is_pe64 else "<I"
            thunk_size = 8 if is_pe64 else 4
            ordinal_flag = (1 << 63) if is_pe64 else (1 << 31)

            cur = imp_foa
            while cur is not None and cur + 20 <= len(blob):
                orig_first_thunk, _, _, name_rva, first_thunk = struct.unpack_from("<IIIII", blob, cur)
                # 全零结构体标志着导入描述符数组结束
                if orig_first_thunk == 0 and name_rva == 0 and first_thunk == 0:
                    break
                dll_name_foa, _ = rva_to_foa(name_rva, sections, size_of_headers)
                dll_name = read_cstring(blob, dll_name_foa)
                print(
                    f"    DLL: {dll_name} "
                    f"(INT RVA=0x{orig_first_thunk:08X}, IAT RVA=0x{first_thunk:08X})"
                )

                # 优先遍历 INT (OriginalFirstThunk)，若为 0 则回退到 IAT (FirstThunk)
                lookup_rva = orig_first_thunk if orig_first_thunk != 0 else first_thunk
                lookup_foa, _ = rva_to_foa(lookup_rva, sections, size_of_headers)
                idx = 0
                while lookup_foa is not None and lookup_foa + thunk_size <= len(blob):
                    thunk_val = struct.unpack_from(thunk_fmt, blob, lookup_foa)[0]
                    if thunk_val == 0:
                        break
                    iat_slot_rva = first_thunk + idx * thunk_size
                    if thunk_val & ordinal_flag:
                        ordinal = thunk_val & 0xFFFF
                        print(f"      -> [IAT RVA 0x{iat_slot_rva:08X}] Ordinal #{ordinal}")
                    else:
                        ibn_foa, _ = rva_to_foa(thunk_val, sections, size_of_headers)
                        hint = struct.unpack_from("<H", blob, ibn_foa)[0]
                        func_name = read_cstring(blob, ibn_foa + 2)
                        print(f"      -> [IAT RVA 0x{iat_slot_rva:08X}] Hint=0x{hint:04X}  {func_name}")
                    lookup_foa += thunk_size
                    idx += 1
                cur += 20

    # 7. 可选：测试 RVA -> FOA 换算
    if query_rvas:
        print("\n[+] RVA -> FOA 换算演练")
        for rva in query_rvas:
            foa, info = rva_to_foa(rva, sections, size_of_headers)
            if foa is not None:
                preview = read_cstring(blob, foa) if info == ".rdata" else blob[foa:foa + 4].hex()
                print(f"    RVA 0x{rva:08X} -> FOA 0x{foa:08X} (所属: {info}, 预览: {preview})")
            else:
                print(f"    RVA 0x{rva:08X} -> 无法映射 ({info})")
    print("=" * 72)


def build_demo_pe64() -> bytes:
    """
    在内存中构造一个完全合规的最小 PE32+ 教学样本（共 0x800 字节）：
    - 0x000~0x200: DOS Header + NT Headers64 + 3 个节表 (.text/.rdata/.data)
    - 0x200~0x400: .text 节（VA=0x1000，含极简无害教学指令 xor eax, eax; ret）
    - 0x400~0x600: .rdata 节（VA=0x2000，含完整双桥导入表与教学字符串）
    - 0x600~0x800: .data 节（VA=0x3000，VirtSize=0x400 > RawSize=0x200）
    """
    buf = bytearray(0x800)

    # 1. DOS Header: MZ + e_lfanew=0x80
    buf[0:2] = b"MZ"
    struct.pack_into("<I", buf, 0x3C, 0x80)
    stub_msg = b"This program cannot be run in DOS mode.\r\n$"
    buf[0x4E:0x4E + len(stub_msg)] = stub_msg

    # 2. NT Signature + File Header (位于 0x80)
    buf[0x80:0x84] = b"PE\x00\x00"
    struct.pack_into(
        "<HHIIIHH", buf, 0x84,
        0x8664,      # Machine: AMD64
        3,           # NumberOfSections: 3
        0x67501234,  # TimeDateStamp
        0, 0,        # PointerToSymbolTable, NumberOfSymbols
        0x00F0,      # SizeOfOptionalHeader: 240 字节 (标准 PE32+)
        0x0022,      # Characteristics: EXECUTABLE_IMAGE | LARGE_ADDRESS_AWARE
    )

    # 3. Optional Header64 (位于 0x98, 共 240 字节)
    opt = 0x98
    struct.pack_into("<H", buf, opt + 0, 0x020B)            # Magic: PE32+
    struct.pack_into("<I", buf, opt + 16, 0x00001000)       # AddressOfEntryPoint
    struct.pack_into("<Q", buf, opt + 24, 0x140000000)      # ImageBase
    struct.pack_into("<II", buf, opt + 32, 0x1000, 0x0200)  # SectionAlignment, FileAlignment
    struct.pack_into("<II", buf, opt + 56, 0x4000, 0x0200)  # SizeOfImage, SizeOfHeaders
    struct.pack_into("<HH", buf, opt + 68, 3, 0x4160)       # CUI + HIGH_ENTROPY/ASLR/DEP/CFG
    struct.pack_into("<I", buf, opt + 108, 16)              # NumberOfRvaAndSizes
    # DataDirectory[1] Import Directory: RVA=0x2000, Size=60 (2个DLL描述符 + 1个全零终结项)
    struct.pack_into("<II", buf, opt + 112 + 8, 0x2000, 60)

    # 4. 节表 (位于 0x188, 共 3 * 40 = 120 字节，恰好结束于 0x200)
    sec_defs = [
        (b".text\x00\x00\x00",  0x0120, 0x1000, 0x0200, 0x0200, 0x60000020),
        (b".rdata\x00\x00",     0x01A0, 0x2000, 0x0200, 0x0400, 0x40000040),
        (b".data\x00\x00\x00",  0x0400, 0x3000, 0x0200, 0x0600, 0xC0000040),
    ]
    for idx, (name, vsz, va, rsz, ra, ch) in enumerate(sec_defs):
        struct.pack_into("<8sIIIIIIHHI", buf, 0x188 + idx * 40, name, vsz, va, rsz, ra, 0, 0, 0, 0, ch)

    # 5. 填充 .text (FOA 0x200 -> RVA 0x1000): 无害教学指令 (xor eax, eax; ret)
    buf[0x200:0x203] = b"\x31\xC0\xC3"

    # 6. 填充 .rdata (FOA 0x400 -> RVA 0x2000): 构造标准双桥导入表 (INT + IAT)
    def put_rdata(off: int, data: bytes):
        buf[0x400 + off:0x400 + off + len(data)] = data

    put_rdata(0x0B0, b"KERNEL32.dll\x00")
    put_rdata(0x0C0, b"USER32.dll\x00")
    put_rdata(0x0D0, struct.pack("<H", 0x010A) + b"CreateFileW\x00")
    put_rdata(0x0E0, struct.pack("<H", 0x0165) + b"ExitProcess\x00")
    put_rdata(0x0F0, struct.pack("<H", 0x0242) + b"MessageBoxW\x00")
    # 放一条用于 RVA->FOA 演示的常量字符串在 RVA=0x2120 (FOA=0x520)
    put_rdata(0x120, b"Hello PE32+ Reverse Engineering!\x00")

    # KERNEL32 INT (RVA 0x2040) 与 IAT (RVA 0x2060)
    struct.pack_into("<QQQ", buf, 0x400 + 0x40, 0x20D0, 0x20E0, 0)
    struct.pack_into("<QQQ", buf, 0x400 + 0x60, 0x20D0, 0x20E0, 0)

    # USER32 INT (RVA 0x2080) 与 IAT (RVA 0x2098)
    struct.pack_into("<QQ", buf, 0x400 + 0x80, 0x20F0, 0)
    struct.pack_into("<QQ", buf, 0x400 + 0x98, 0x20F0, 0)

    # Import Descriptor 0 (KERNEL32.dll) & Descriptor 1 (USER32.dll) & 全零结束项
    struct.pack_into("<IIIII", buf, 0x400 + 0x00, 0x2040, 0, 0, 0x20B0, 0x2060)
    struct.pack_into("<IIIII", buf, 0x400 + 0x14, 0x2080, 0, 0, 0x20C0, 0x2098)

    return bytes(buf)


if __name__ == "__main__":
    if len(sys.argv) == 2 and sys.argv[1] != "--demo":
        with open(sys.argv[1], "rb") as f:
            pe_bytes = f.read()
        parse_pe(pe_bytes)
    else:
        print("[*] 运行内置标准 PE32+ 教学样本演示（传入真实 .exe/.dll 路径可分析本地文件）")
        demo_pe = build_demo_pe64()
        parse_pe(demo_pe, query_rvas=[0x00001000, 0x00002120, 0x00003280])
```

在终端执行 `python3 pe_inspector.py --demo`，真实运行输出如下：

```text
[*] 运行内置标准 PE32+ 教学样本演示（传入真实 .exe/.dll 路径可分析本地文件）
========================================================================
[+] 基本头信息 (PE32+ (64-bit))
    e_lfanew (NT 头偏移) : 0x00000080
    Machine 架构         : 0x8664 -> IMAGE_FILE_MACHINE_AMD64 (x86-64 64-bit)
    ImageBase 默认基址   : 0x0000000140000000
    EntryPoint (RVA/VA)  : RVA=0x00001000 | 默认VA=0x0000000140001000
    对齐粒度             : SectionAlignment=0x1000 | FileAlignment=0x200
    镜像/头大小          : SizeOfImage=0x4000 | SizeOfHeaders=0x200
    Subsystem            : 3 (2=GUI, 3=CUI控制台)
    安全缓解标志 (0x4160):
      - [已启用] HIGH_ENTROPY_VA (64位高熵ASLR)
      - [已启用] DYNAMIC_BASE (ASLR 地址随机化)
      - [已启用] NX_COMPAT (DEP 数据执行保护)
      - [已启用] GUARD_CF (CFG 控制流防护)

[+] 节表信息 (Section Headers)
    Name       VirtAddr   VirtSize   RawAddr    RawSize    Perm   Ent    Note
    ------------------------------------------------------------------------------
    .text      0x00001000 0x00000120 0x00000200 0x00000200 R-X    0.06   正常
    .rdata     0x00002000 0x000001A0 0x00000400 0x00000200 R--    1.91   正常
    .data      0x00003000 0x00000400 0x00000600 0x00000200 RW-    0.00   内存大于磁盘(含未初始化尾区)

[+] 导入表 (Import Directory: RVA=0x00002000, Size=0x3C)
    DLL: KERNEL32.dll (INT RVA=0x00002040, IAT RVA=0x00002060)
      -> [IAT RVA 0x00002060] Hint=0x010A  CreateFileW
      -> [IAT RVA 0x00002068] Hint=0x0165  ExitProcess
    DLL: USER32.dll (INT RVA=0x00002080, IAT RVA=0x00002098)
      -> [IAT RVA 0x00002098] Hint=0x0242  MessageBoxW

[+] RVA -> FOA 换算演练
    RVA 0x00001000 -> FOA 0x00000200 (所属: .text, 预览: 31c0c300)
    RVA 0x00002120 -> FOA 0x00000520 (所属: .rdata, 预览: Hello PE32+ Reverse Engineering!)
    RVA 0x00003280 -> 无法映射 (位于节 .data 的未初始化尾部（磁盘无对应字节）)
========================================================================
```

> [!TIP]
> **逆向视角衔接：把脚本思维迁移到图形化工具链**
> 实战中你不必每次都手写脚本：在 Windows 虚拟机里，**PE-bear**（蓝队最喜爱的免费可视化 PE 解析器）、**Detect It Easy (DIE)**（快速查壳与熵值图）和 **CFF Explorer** 展示的每一个标签页，底层读取的就是上面脚本里的这些字节字段！理解了底层结构体后，面对工具给出的任何报错或异常告警，你都能一眼看穿本质。

---

## 课后动手小练习

### 练习 1：手算 RVA ↔ FOA 与边界判断
已知某 64 位 PE 文件 `ImageBase = 0x140000000`，`SizeOfHeaders = 0x400`，部分节表如下：
- `.text`：`VirtualAddress = 0x1000`，`VirtualSize = 0x1540`，`PointerToRawData = 0x0400`，`SizeOfRawData = 0x1600`
- `.rdata`：`VirtualAddress = 0x3000`，`VirtualSize = 0x0820`，`PointerToRawData = 0x1A00`，`SizeOfRawData = 0x0A00`
- `.bss`：`VirtualAddress = 0x4000`，`VirtualSize = 0x1000`，`PointerToRawData = 0x0000`，`SizeOfRawData = 0x0000`

请计算：
1. 若静态反汇编中某指令位于 `VA = 0x140002110`，它对应的磁盘文件偏移 `FOA` 是多少？
2. 若程序运行期因 ASLR 加载到实际基址 `0x7FF712000000`，调试器在 `0x7FF712003250` 看到一条关键字符串，它在磁盘文件中的 `FOA` 是多少？
3. `RVA = 0x4100` 能否在磁盘文件中找到对应字节？为什么？

<details><summary>点击查看参考答案与解析</summary>

1. **计算 `VA = 0x140002110` 的 `FOA`**：
   - 先求 RVA：`RVA = 0x140002110 - 0x140000000 = 0x2110`。
   - 定位节区：`.text` 覆盖内存范围为 `[0x1000, 0x1000 + max(0x1540, 0x1600)) = [0x1000, 0x2600)`，命中 `.text`。
   - 节内偏移：`Δ = 0x2110 - 0x1000 = 0x1110`，且 `0x1110 < SizeOfRawData (0x1600)`。
   - 最终结果：**`FOA = 0x0400 + 0x1110 = 0x1510`**。

2. **ASLR 场景下求 `0x7FF712003250` 的 `FOA`**：
   - 先用运行期真实基址求 RVA：`RVA = 0x7FF712003250 - 0x7FF712000000 = 0x3250`。
   - 命中 `.rdata`（范围 `[0x3000, 0x3A00)`），节内偏移 `Δ = 0x3250 - 0x3000 = 0x250 < 0x0A00`。
   - 最终结果：**`FOA = 0x1A00 + 0x250 = 0x1C50`**。

3. **分析 `RVA = 0x4100`**：
   - 落在 `.bss` 节内（`[0x4000, 0x5000)`），但 `.bss` 的 `SizeOfRawData = 0`，因此**无法在磁盘文件中找到对应字节**。它在程序加载时由 Windows 内存管理器分配零初始化虚拟内存页。

</details>

---

### 练习 2：为什么静态看导入表能发现“疑似加壳”，且内存 Dump 后常无法直接运行？
某未知样本在磁盘上体积为 480 KB，但用 `pe_inspector.py` 扫描发现：
- 仅有 3 个节：`UPX0`（`RawSize = 0x0`, `VirtSize = 0x45000`, 权限 `RWX`）、`UPX1`（`RawSize = 0x76000`, 熵值 `7.91`, 权限 `RWX`）、`.rsrc`；
- 导入表只列出了 `KERNEL32.dll` 的 `LoadLibraryA`、`GetProcAddress`、`VirtualProtect` 三个函数。

请结合本课知识回答：这三个特征分别说明了什么？如果直接把运行解壳后的内存镜像原封不动保存为新 `.exe` 文件，为什么通常会启动报错？

<details><summary>点击查看参考答案与解析</summary>

1. **三大静态特征解读**：
   - **`UPX0` 空磁盘占大内存 + `RWX`**：专门预留给解压器把原始程序解压后写入并直接执行的内存空间。
   - **`UPX1` 高熵值（`7.91`）**：接近 8.0 极限熵值，表明其中存放着高度压缩（或加密）的原始镜像载荷及解壳桩代码。
   - **极简导入表（仅 `LoadLibraryA` / `GetProcAddress` / `VirtualProtect`）**：壳程序隐藏了原始程序的真实导入表，计划在解压完成后自己动态加载依赖 DLL、解析真实 API 地址并调整内存页权限。

2. **直接 Dump 内存后无法运行的三大核心原因**：
   - **对齐错位**：内存中各节按 `SectionAlignment (0x1000)` 展开，如果不修正节表中每个节的 `PointerToRawData` 与 `SizeOfRawData`（使其等于内存中的 `VirtualAddress` / `VirtualSize`），加载器会按旧的磁盘偏移读错代码。
   - **入口点仍指向壳代码**：`AddressOfEntryPoint` 还指向解壳桩，必须改为解压完成后的原始入口点（**OEP**）。
   - **IAT 已失效**：内存里的 IAT 填的是上一次运行时因 ASLR 决定的具体函数虚拟地址，且原导入目录可能已被壳清空或破坏；下次重启后系统 DLL 基址改变，旧地址立刻失效，必须使用 **Scylla** 等工具重建新的标准导入表结构。

</details>

---

### 练习 3：扩展你的 `pe_inspector.py`（编程挑战）
请在上面 `pe_inspector.py` 的基础上，新增一个函数 `inspect_tls_and_exports(blob, dd_off, dd_count, sections, size_of_headers)`：
1. 读取 `DataDirectory[0]`（Export Directory）的 `RVA` 和 `Size`，如果非零则打印导出 DLL 名称及导出函数数量 `NumberOfNames`（提示：`IMAGE_EXPORT_DIRECTORY` 偏移 `0x0C` 为 `Name` RVA，偏移 `0x18` 为 `NumberOfNames`）；
2. 读取 `DataDirectory[9]`（TLS Directory）的 `RVA` 和 `Size`，若 `RVA != 0` 则输出显眼提示：`[!] 检测到 TLS 目录：存在早于 EntryPoint 执行回调函数的可能，请重点审计！`。

<details><summary>点击查看参考答案与解析</summary>

你可以直接把下面的辅助函数添加到 `pe_inspector.py` 中，并在 `parse_pe()` 末尾调用它：

```python
def inspect_tls_and_exports(blob, dd_off, dd_count, sections, size_of_headers):
    """检查导出表 (DataDirectory[0]) 与 TLS 目录 (DataDirectory[9])"""
    # 1. 检查导出表 (索引 0)
    if dd_count > 0:
        exp_rva, exp_size = struct.unpack_from("<II", blob, dd_off + 0 * 8)
        if exp_rva != 0:
            exp_foa, _ = rva_to_foa(exp_rva, sections, size_of_headers)
            if exp_foa is not None and exp_foa + 40 <= len(blob):
                name_rva = struct.unpack_from("<I", blob, exp_foa + 0x0C)[0]
                num_funcs, num_names = struct.unpack_from("<II", blob, exp_foa + 0x14)
                dll_name_foa, _ = rva_to_foa(name_rva, sections, size_of_headers)
                dll_name = read_cstring(blob, dll_name_foa)
                print(
                    f"\n[+] 导出表 (EAT): 模块名={dll_name}, "
                    f"总导出函数={num_funcs}, 按名导出={num_names}"
                )

    # 2. 检查 TLS 目录 (索引 9)
    if dd_count > 9:
        tls_rva, tls_size = struct.unpack_from("<II", blob, dd_off + 9 * 8)
        if tls_rva != 0:
            print(
                f"\n[!] 检测到 TLS 目录 (RVA=0x{tls_rva:08X}, Size=0x{tls_size:X})："
                "存在早于 EntryPoint 执行回调函数的可能，请在 Ghidra/x64dbg 中重点审计！"
            )
```

把该函数接入后，若分析 Windows 系统自带的 `kernel32.dll` 或带 TLS 回调的样本，你的脚本就能自动提示导出函数概况与潜在的入口前回调代码，具备了真实的蓝队初筛脚本雏形。

</details>

<!-- NEXT_STEP_NAV_START -->
---

> ⬅️ 上一课：本课起点（[查看通关向导](../../LEARNING-PATH.md)） ｜ 📖 [本课目录](./README.md) ｜ ➡️ 下一课：[Windows API 核心机制、句柄、PEB/TEB 与 Windows x64…](./02-winapi-and-windows-x64-calling-convention.md)
