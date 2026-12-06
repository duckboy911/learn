# Windows 虚拟内存原理解析（Windows Virtual Memory Explained - Windows Internals）

> 📍 **当前位置**：[首页](../../../README.md) › [🧭 通关向导](../../../LEARNING-PATH.md) › [阶段 5](../../README.md) › [方向目录](../README.md) › [5.6.2 Windows 系统底层机制（Windows Internals）](./README.md) › 第 3 / 11 课

> | 项目 | 内容 |
> | :--- | :--- |
> | **所属阶段** | [阶段 5：细分方向进阶（6 大方向全深度展开）](../../README.md) |
> | **所属课程** | [5.6.3 Guided Hacking — Rexir's Windows Internals](./README.md)（第 3 / 11 课） |
> | **原视频 / 课程直达** | [YouTube: 🛠️ Windows Virtual Memory Explained 📚 Windows Internals 💻](https://www.youtube.com/watch?v=CdQ2EYKfB8g&list=PLt9cUwGw6CYF6Kj19mBZpfhQPsRIC5vGl&index=3) ｜ [Guided Hacking 配套文章](https://guidedhacking.com/threads/windows-virtual-memory-explained-windows-internals.20362/) |
> | **时长 / 章节范围** | 7:02（系统拆解 Windows 虚拟内存抽象、4 KB 分页机制、磁盘换页与集群预读、按需分页、虚拟地址空间布局与页面状态机） |
> | **前置知识** | 进程与线程核心概念（第 1–2 课）、C/C++ 指针与内存分配基础、十六进制地址计算 |
> | **资料溯源与严谨度标注** | 基于本集原视频元数据（Guided Hacking / Rexir 出品）与对应核心逆向技术原理编写，原样本逐帧细节与偏移请对照原视频；文中的 Windows API 行为与地址空间定义严格对照 Microsoft Learn 官方文档与《Windows Internals》，本地 C 语言按需分页实测程序与 Python 3 分页模拟器均在 Linux x86-64（GCC 13.3 + Python 3.12）下实际运行并验证输出 |

## 本节学习目标

学完本课后，你将能够：

1. 深刻理解操作系统引入 **虚拟内存（Virtual Memory）** 的两大根本目的：**突破物理内存容量限制** 与 **实现进程间地址空间隔离**。
2. 准确区分 **虚拟页（Page）** 与 **物理页帧（Page Frame）** 的概念，掌握 Windows 下标准 4 KB（`0x1000` 字节）分页粒度的核心运作机制。
3. 彻底讲清 Windows 内存管理器采用的两种核心分页策略：**磁盘换页与集群预读（Disk Paging with Clustering）** 和 **按需分页（Demand Paging）**，并能区分 **软缺页（Soft Page Fault）** 与 **硬缺页（Hard Page Fault）**。
4. 掌握 32 位与 64 位 Windows **虚拟地址空间（VAS）** 的用户态/内核态分区边界，以及 `VirtualAlloc` 页面状态（`MEM_FREE`、`MEM_RESERVE`、`MEM_COMMIT`）与保护属性（`PAGE_GUARD`、`PAGE_WRITECOPY`、RWX）的底层语义。
5. 建立逆向工程与蓝队防御双重视角：看懂调试器与内存查看器（x64dbg / Process Hacker / VMMap）中的 `Commit` 与 `Working Set` 差异，理解写时复制（Copy-on-Write）及 EDR/反作弊系统检测未关联 RWX 内存页的底层原理。

## 核心英文术语对照表

| 英文术语 | 中文含义 | 本课核心理解 |
| :--- | :--- | :--- |
| **Virtual Memory** | 虚拟内存 | 操作系统借助硬件 MMU 为每个进程构建的抽象内存视图，使程序感觉自己独占一块连续且远超物理 RAM 的地址空间 |
| **Virtual Address Space (VAS)** | 虚拟地址空间 | 单个进程可见的完整虚拟地址范围；x64 现代 Windows 上总计 256 TB（用户态 128 TB + 内核态 128 TB） |
| **Paging** | 分页机制 | 将虚拟内存与物理内存统一划分为固定大小的块进行离散映射的管理方式，Windows 标准页大小为 4 KB（`0x1000`） |
| **Page / Page Frame** | 虚拟页 / 物理页帧 | 虚拟地址空间中的 4 KB 切片称为 **Page**，物理内存条（RAM）上对应的 4 KB 槽位称为 **Page Frame** |
| **Page File (`pagefile.sys`)** | 页面文件 / 交换文件 | Windows 在磁盘上预留的专用文件，用于存放被临时换出物理内存的不活跃页面，使系统总提交内存可大于物理 RAM |
| **Paging Out / Paging In** | 换出 / 换入 | 物理内存吃紧时将冷页面写入磁盘页面文件称为换出（Paging Out）；进程再次访问时将其读回物理帧称为换入（Paging In） |
| **Disk Paging with Clustering** | 磁盘换页与集群预读 | 发生硬缺页从磁盘读回页面时，Windows 利用空间局部性在单次 I/O 中顺带预读相邻页面，大幅摊薄磁盘寻道延迟 |
| **Demand Paging** | 按需分页 / 惰性分配 | 调用内存分配接口提交内存时并不立刻分配物理 RAM，而是等到线程首次读写该虚拟页触发软缺页时才真正绑定物理页帧 |
| **Page Fault (Soft / Hard)** | 缺页异常（软 / 硬） | 访问尚未映射到物理帧的合法虚拟页时 CPU 抛出的异常；无需磁盘 I/O（如按需清零）为软缺页，需读磁盘为硬缺页 |
| **Working Set** | 工作集 | 当前进程**实际驻留在物理 RAM 中**的虚拟页集合（对应 Linux 的 RSS），通常远小于进程已提交的虚拟内存总量 |
| **VAD (Virtual Address Descriptor)** | 虚拟地址描述符 | Windows 内核维护的平衡二叉树结构（位于 `EPROCESS.VadRoot`），记录进程每一段保留/提交的虚拟地址区间及其保护属性 |
| **Copy-on-Write (COW)** | 写时复制 | 多个进程加载同一系统 DLL 时默认共享只读物理页帧；仅当某进程试图修改页面内容时，内核才为其复制一份私有物理帧 |

---

## 一、为什么现代系统离不开虚拟内存？从物理地址直连到虚拟抽象

如果操作系统没有虚拟内存，所有程序直接读写物理内存条（RAM）上的真实地址，将会立刻陷入三个灾难性困境：

1. **进程间毫无隔离，安全荡然无存**：如果进程 A 可以直接读写物理地址 `0x00104000`，它就能随手篡改进程 B 甚至操作系统内核的数据，一个程序的越界 Bug 就足以让整台机器蓝屏。
2. **地址冲突与重定位噩梦**：如果两个程序在编译时都希望加载到 `0x00400000`，没有虚拟地址抽象，它们就无法同时运行；每次多开程序都需要复杂的加载期全局重定位。
3. **内存碎片与容量瓶颈**：你的电脑物理内存只有 16 GB，但同时打开浏览器、IDE、虚拟机与大型游戏时，各进程声明的缓冲区总和轻松超过 24 GB；而且连续的大块空闲物理 RAM 很快会被切得支离破碎。

**虚拟内存（Virtual Memory）** 正是解决这三大痛点的核心基石。操作系统配合 CPU 内部的 **内存管理单元（MMU, Memory Management Unit）**，在“程序看到的地址”与“内存条上的真实地址”之间插入了一层透明的映射：

- **统一且私有的假象**：进程 A 和进程 B 都可以在各自的虚拟地址 `0x00007FF7'10001000` 上存放完全不同的数据——在硬件翻译后，它们分别指向物理 RAM 中互不干扰的页帧（例如物理帧 `#0x1A2` 与 `#0x8F4`）。
- **逻辑连续，物理离散**：进程申请的一块 1 MB 连续虚拟数组，底层在物理 RAM 中完全可以是零散分布的 256 个独立 4 KB 物理页帧，彻底消除了外部物理碎片问题。
- **以磁盘拓展内存**：借助页面文件（`pagefile.sys`），暂时不用的冷数据可以被安全腾挪到磁盘上，让程序拥有“内存似乎比物理 RAM 更大”的运行体验。

---

## 二、分页基石：Page 与 Page Frame，以及 Windows 两大分页策略

在 Windows 虚拟内存体系的底层，**分页（Paging）** 是最基本的管理粒度。Windows 将进程的整个虚拟地址空间与计算机的物理 RAM 都均匀切分为固定大小的 **4 KB（4096 字节，`0x1000`）** 内存块（在 x64 下也支持 2 MB Large Page 与 1 GB Huge Page 优化，下一课详解）：

- 虚拟内存侧的 4 KB 块称为 **虚拟页（Page）**；
- 物理内存侧的 4 KB 块称为 **物理页帧（Page Frame）**。

```
进程 A 虚拟地址空间 (4KB Pages)       物理内存 RAM (4KB Page Frames)        磁盘页面文件 (pagefile.sys)
+-----------------------------+      +-----------------------------+      +-----------------------------+
| Page 0  [VA 0x00100000]     | ---> | Frame #2  [PA 0x00002000]   |      |                             |
| Page 1  [VA 0x00101000]     | --+  | Frame #5  [PA 0x00005000]   | <--+ | Slot #0: Page 2 (Paged Out) |
| Page 2  [VA 0x00102000]     | ==|=====================================|=> [等待硬缺页触发换入]        |
| Page 3  [VA 0x00103000]     |   +->| Frame #9  [PA 0x00009000]   |    | | Slot #1: Page 4 (Paged Out) |
| (Demand-Zero: 尚未首次访问)  |      | Frame #12 [Zero Page List]  |    | +-----------------------------+
+-----------------------------+      +-----------------------------+    |
            ^                                                           |
            |  进程 B 的 Page 0 可映射到不同帧，或共享只读 DLL 物理帧 #5 --+
```

围绕如何高效调度有限的物理页帧，Windows 内存管理器（Memory Manager）核心运用了两种互补的分页机制：

### 1. 磁盘换页与集群预读（Disk Paging with Clustering）

当系统运行的程序越来越多、对物理内存的总需求超过实际 RAM 容量时，Windows 并不会粗暴地杀死进程，而是启动 **磁盘换页（Disk Paging）**：

1. **换出（Paging Out）**：内存管理器扫描各进程的工作集，将长时间未被访问的“冷页面”修剪（Trim）到 Standby/Modified 列表，由 Modified Page Writer 线程异步写入磁盘上的 **`pagefile.sys`**（现代 UWP 应用还涉及 `swapfile.sys`），随后回收其占用的物理页帧供活跃进程使用。
2. **地址持续有效**：页面被换出到磁盘后，进程中指向该数据的虚拟地址**依然完全有效**——程序代码完全不需要感知页面是否已经落盘，内核只是在页表项（PTE）中将有效位 `Present` 清零，并在剩余位里记录该页在 `pagefile.sys` 中的偏移位置。
3. **硬缺页与换入（Hard Page Fault & Paging In）**：一旦线程重新读写这个虚拟地址，CPU 硬件 MMU 发现 `Present=0`，立刻触发 **缺页异常（Page Fault, `#PF`）** 陷入 Windows 内核的 `MmAccessFault`。内核查明该页位于页面文件中，便为其分配一个空闲物理帧，发起磁盘读 I/O 将数据搬回 RAM，更新页表，然后让 CPU 重新执行刚才那条内存指令——整个过程对应用程序完全透明。
4. **集群预读优化（Clustering）**：机械硬盘与 SSD 的随机单次 I/O 延迟远高于内存访问（毫秒/微秒级 vs 纳秒级）。由于程序访问代码与数组通常具有极强的 **空间局部性（Spatial Locality）**——访问了第 $N$ 页，极大概率马上就要访问第 $N+1$、$N+2$ 页——Windows 在触发硬缺页换入目标页时，并不会傻傻地只读 4 KB，而是通过单次磁盘顺序读取，**顺带把紧邻且同样在页面文件中的若干个页面打包读入 RAM**（例如代码页常见集群大小可达 8 页 / 32 KB，数据页通常为 4 页 / 16 KB）。这正是 **Disk Paging with Clustering** 能够大幅降低后续缺页次数的秘密。

### 2. 按需分页（Demand Paging）

在日常编程中，程序经常会“先狮子大开口申请一大片内存，实际上却只用掉其中一小部分”。典型例子包括：
- 每个 Windows 线程创建时默认预留 **1 MB 栈空间**，但大多数线程实际调用深度只用到几 KB；
- 游戏引擎或数据库启动时经常一次性申请数百 MB 的大缓冲区或哈希表，但前几分钟内只填充了前 10%。

如果每次调用 `VirtualAlloc` 或 `malloc`，操作系统都老老实实地立刻分配对应数量的物理页帧并清零，物理内存很快就会被“只占茅坑不拉屎”的空闲缓冲区耗尽。因此 Windows 采用了 **按需分页（Demand Paging）**：

1. 当线程调用 `VirtualAlloc(..., MEM_COMMIT, PAGE_READWRITE)` 请求提交（Commit）64 MB 内存时，Windows 内存管理器**不会立刻分配任何一块物理页帧**！
2. 内核仅仅在进程的 **VAD（Virtual Address Descriptor）树** 中记录这块虚拟地址区间的合法性与保护属性，增加系统的 Commit Charge 计数，并将对应页表项标记为 **Demand-Zero（按需清零）**，随即就把虚拟基址指针返回给调用方。
3. 直到线程真正执行第一次读/写该虚拟页中的任意一个字节时，CPU 触发 **软缺页（Soft Page Fault / Demand-Zero Fault）**。因为无需访问磁盘，内核直接从内部的 **Zero Page List（预先在后台清零好的空闲物理帧链表）** 中摘下一个物理帧，填进页表项并置 `Present=1`，耗时仅微秒级！

下面用流程图完整串联一次虚拟地址访问背后，MMU 与 Windows 内存管理器是如何分流处理“命中 RAM / 软缺页 / 硬缺页 + 集群预读 / 非法访问”的：

```mermaid
flowchart TD
    A["CPU 执行内存访问指令 (VA)"] --> B{"MMU 查询页表 Present 位"}
    B -->|"Present = 1 且权限合法"| C["直接访问物理 RAM 页帧 (高速路径)"]
    B -->|"Present = 0 (触发 #PF 缺页异常)"| D["Windows 内核 MmAccessFault 接管"]
    D --> E{"查询进程 VAD 树与软件 PTE 状态"}
    E -->|"地址未保留/未提交 或 越权访问"| F["抛出 0xC0000005 Access Violation"]
    E -->|"Demand-Zero 按需清零页"| G["软缺页: 从 Zero Page List 分配物理帧"]
    G --> H["更新页表 Present = 1 并重执行指令"]
    E -->|"Paged-Out 已换出至 pagefile.sys"| I["硬缺页: 分配物理帧并触发磁盘 I/O"]
    I --> J["Clustering 集群预读相邻已换出页"]
    J --> H
```

> [!TIP]
> **逆向视角衔接：为什么刚申请的 100 MB 缓冲区在任务管理器/Process Hacker 里几乎不占内存？**
> 在使用 Process Hacker、VMMap 或调试器观察目标进程时，你会看到两个关键指标：**Private Bytes（私有提交字节数 / Commit Size）** 与 **Working Set（工作集）**。当你看到某恶意软件或加壳程序瞬间申请了 64 MB 私有内存（Private Bytes 暴涨），但 Working Set 只有几百 KB，这并不是工具统计出错，而是 **Demand Paging** 正在生效——它只提交了虚拟地址空间，尚未把有效载荷全部写入解包；一旦解包循环开始逐页写入，Working Set 与 Page Fault 计数就会同步飙升！

---

## 三、Windows 虚拟地址空间（VAS）布局与页面状态机

理解了分页策略后，我们把视野拉高到整个进程的 **虚拟地址空间（Virtual Address Space, VAS）**。

### 1. 32 位 vs 64 位 Windows 虚拟地址空间分区

在 Windows 中，每个进程都拥有自己独立的 **用户态地址空间（User Space）**，同时所有进程的高地址区共享映射到同一套 **内核态地址空间（Kernel Space）**（但用户态 Ring 3 代码受硬件页表 `U/S` 位保护，严禁直接读写内核态地址）：

```
  32-bit Windows (4 GB 总空间)                 64-bit Windows 8.1/10/11 (256 TB 规范空间)
+------------------------------+ 0xFFFFFFFF   +------------------------------------------+ 0xFFFFFFFF'FFFFFFFF
|                              |              |                                          |
|     内核态空间 (Kernel)       |              |        内核态空间 (Kernel Space)          |
|         默认 2 GB            |              |              128 TB                      |
|   (驱动、内核池、HAL、页表)   |              |   (ntoskrnl、驱动、Paged/NonPaged Pool)  |
+------------------------------+ 0x80000000   +------------------------------------------+ 0xFFFF8000'00000000
|                              |              |  //////////////////////////////////////  |
|                              |              |  //    非规范地址空洞 (Non-Canonical)  //  |
|     用户态空间 (User)         |              |  //  硬件禁用区间，访问立刻触发 #GP   //  |
|         默认 2 GB            |              |  //////////////////////////////////////  |
|   (EXE、DLL、堆、栈、PEB/TEB) |              +------------------------------------------+ 0x00007FFF'FFFFFFFF
|                              |              |                                          |
|   (开启 /3GB 时扩展至 3 GB)   |              |        用户态空间 (User Space)            |
|                              |              |              128 TB                      |
+------------------------------+ 0x00010000   |   (EXE、DLL、Heap、Stack、PEB/TEB 等)     |
| 空指针保护区 (64 KB NOACCESS) |              +------------------------------------------+ 0x00000000'00010000
+------------------------------+ 0x00000000   |   空指针保护区 (前 64 KB 永久不可访问)     |
                                              +------------------------------------------+ 0x00000000'00000000
```

注意三个极具实战意义的架构细节：
- **底部 64 KB 空指针保护区（`0x00000000` – `0x0000FFFF`）**：Windows 刻意永久禁止映射最低 64 KB 地址，这样一旦 C/C++ 程序不小心解引用了 `NULL` 指针或 `NULL + 小偏移`（例如 `((Entity *)0)->health`），立刻触发硬件异常暴露 Bug，同时防范内核空指针解引用提权。
- **64 KB 分配粒度（Allocation Granularity） vs 4 KB 页面粒度（Page Size）**：在 Windows 上，尽管分页与保护属性修改（`VirtualProtect`）的最小单位是 **4 KB**，但调用 `VirtualAlloc` 保留一段全新地址空间时，起始地址总是按 **64 KB（`0x10000`）** 对齐。
- **旧版 x64 Windows 的历史差异**：Windows 7 / Server 2008 R2 x64 曾将用户态与内核态各自限制为 **8 TB**；自 Windows 8.1 / Server 2012 R2 起，微软放开至完整的 48 位规范上限——**128 TB 用户态 + 128 TB 内核态**。

### 2. Windows 虚拟页面的三种状态（`MEM_FREE` / `MEM_RESERVE` / `MEM_COMMIT`）

与很多初学者直觉不同，Windows 对虚拟内存的生命周期划分了非常精细的三态模型（可通过 `VirtualQuery` / `VirtualQueryEx` 读取 `MEMORY_BASIC_INFORMATION.State` 查看）：

| 页面状态常量 | 含义 | 是否占虚拟地址区间 | 是否占系统 Commit Charge | 是否可直接读写 |
| :--- | :--- | :---: | :---: | :---: |
| **`MEM_FREE`** | 空闲地址区间，尚未被任何分配器声明使用 | 否 | 否 | 否（触发 `0xC0000005`） |
| **`MEM_RESERVE`** | **保留**：在进程 VAD 树中圈定一段连续虚拟地址，防止别人占用，但**尚未提交后备存储** | 是 | 否 | 否（触发 `0xC0000005`） |
| **`MEM_COMMIT`** | **提交**：内核承诺由物理 RAM 或 `pagefile.sys` 为该区间兜底（计入 Commit Limit），并标记为按需清零 | 是 | 是 | **是**（首次访问触发软缺页分配物理帧） |

**为什么 Windows 要拆出“保留（Reserve）”和“提交（Commit）”两步？**
最经典的例子就是 **线程栈（Thread Stack）的自动增长**：
- 线程启动时，系统一次性 `MEM_RESERVE` 1 MB 连续虚拟地址，保证未来栈空间绝对不会被半路杀出的 `malloc` 截断；
- 但初始只对栈顶的 1–2 个 4 KB 页执行 `MEM_COMMIT`，并在其紧下方放置一个带有 **`PAGE_GUARD`（保护页）** 属性的已提交页；
- 当函数递归加深触碰到 `PAGE_GUARD` 页时，CPU 触发一次性的 `STATUS_GUARD_PAGE_VIOLATION` 异常，Windows 内核自动接管：清除该页的 `PAGE_GUARD` 属性，把更下面一页提交并设为新的 `PAGE_GUARD`，然后无缝恢复线程运行！

### 3. 页面保护属性与写时复制（Copy-on-Write）

每个 4 KB 页面都带有独立的硬件/系统保护属性，常见包括：
- `PAGE_NOACCESS`（`0x01`）：禁止一切读写执行；
- `PAGE_READONLY`（`0x02`）：只读（如 PE 的 `.rdata` 常量节）；
- `PAGE_READWRITE`（`0x04`）：可读写不可执行（如堆、栈、`.data` 节，配合硬件 NX 实现 DEP 防护）；
- `PAGE_EXECUTE_READ`（`0x20`）：可读可执行不可写（如正常 PE 代码节 `.text`）；
- `PAGE_EXECUTE_READWRITE`（`0x40`）：可读可写可执行（RWX，安全审计重点高危属性）；
- `PAGE_WRITECOPY` / `PAGE_EXECUTE_WRITECOPY`：**写时复制（Copy-on-Write, COW）**。

**写时复制（COW）的精妙之处**：假设你的系统里同时运行着 80 个进程，每个进程都加载了 `ntdll.dll` 与 `kernel32.dll`。难道物理 RAM 里要存 80 份一模一样的 `ntdll.dll` 代码吗？当然不需要！Windows 将它们映射到**同一份只读物理页帧**，同时在页表里标注 Copy-on-Write。只有当某个进程出于调试（例如调试器下软件断点写入 `0xCC`）或补丁需要修改其中某 1 个字节时，内核才会触发一次写时复制异常，悄悄把**那单个 4 KB 页面**复制一份全新的私有物理帧挂到该进程名下——其余 79 个进程共享的物理帧丝毫不受污染！

> [!TIP]
> **逆向与蓝队防御视角衔接：EDR / 反作弊如何一眼揪出内存篡改？**
> 1. **未关联映像的 RWX 内存（Unbacked Executable Memory）**：正常编译加载的 EXE/DLL 代码页，在 `VirtualQuery` 中其 `Type` 必定为 `MEM_IMAGE`，且保护属性通常是 `PAGE_EXECUTE_READ`（RX）。如果内存中出现 `Type == MEM_PRIVATE` 且保护属性为 `PAGE_EXECUTE_READWRITE`（RWX）或 `PAGE_EXECUTE_READ`（RX）的匿名可执行页，极可能是反射加载、手工映射（Manual Mapping）或 JIT 动态生成代码，这是现代 EDR 内存扫描的首要高危信号。
> 2. **检测共享页写时复制漂移（COW Tampering Detection）**：反作弊与安全防护模块可通过 `QueryWorkingSetEx` 检查 `ntdll.dll`、`kernel32.dll` 或游戏主模块 `.text` 节的 `PSAPI_WORKING_SET_EX_BLOCK.Shared` 标志位。如果原本所有进程共享的只读代码页在当前进程中突然变成了 `Shared == 0`（私有页），说明极有可能发生了针对代码页的 Inline Patch 或软件断点修改！

---

> [!WARNING]
> **常见避坑指南：不要混淆 `MEM_RESERVE` 与 `MEM_COMMIT`，更不要忽略 `VirtualFree` 的释放陷阱！**
> 1. **仅 `MEM_RESERVE` 就读写必崩**：新手常误以为 `VirtualAlloc(NULL, size, MEM_RESERVE, PAGE_READWRITE)` 返回非空指针就可以直接 `memcpy`，结果第一行就抛出 `0xC0000005`（Access Violation）——必须同时传入 `MEM_RESERVE | MEM_COMMIT`，或分两步先 Reserve 再 Commit。
> 2. **`VirtualFree(..., MEM_RELEASE)` 的 `dwSize` 必须为 `0`**：释放整块保留区间时，如果传了非零大小会直接失败返回 `FALSE`（`ERROR_INVALID_PARAMETER`）；而若只想解除提交保留地址空间（`MEM_DECOMMIT`），才传入具体的释放字节数。
> 3. **警惕 `PAGE_GUARD` 是一次性触发器**：一旦代码访问触发了某页面的 `PAGE_GUARD` 异常，Windows 会**自动永久移除**该页面的 `PAGE_GUARD` 标志位。如果你在调试器或安全分析中使用 `PAGE_GUARD` 监控某页访问，必须在异常处理回调完成单步放行后重新补上 `PAGE_GUARD`，否则后续访问将不再触发！

---

## 四、动手实操：验证按需分页与磁盘集群换页机制

为了让你不仅“听懂概念”，更能用肉眼亲证操作系统的底层统计数字，我们提供三段循序渐进的完整代码：
1. **Windows 原生 C API 演示代码**（演示 `VirtualAlloc` 的 Reserve / Commit / Touch 三阶段与 Working Set 变化，可在 Windows 下用 MSVC / MinGW 直接编译运行）；
2. **Linux x86-64 等价 C 语言实测实验**（在本机真实编译运行，精确量化 64 MB 申请后 **0 次缺页**、触碰 16 MB 后精确触发 **4096 次软缺页** 的惊人一致性）；
3. **跨平台 Python 3 分页模拟器**（无需内核权限，直观模拟 Demand-Zero 软缺页、物理帧耗尽换出 `pagefile.sys`、以及硬缺页时的 Clustering 集群预读）。

### 实验 1：Windows `VirtualAlloc` 三态与 Working Set 观察（Windows C 参考代码）

在 Windows 环境（Visual Studio 开发者命令提示符或 MinGW-w64）中，可使用 `cl /W4 win_vm_lab.c psapi.lib` 编译运行下面这段标准的教学程序：

```c
/* win_vm_lab.c —— Windows VirtualAlloc Reserve / Commit / Touch 演示 (MSVC/MinGW) */
#include <windows.h>
#include <psapi.h>
#include <stdio.h>
#include <stdint.h>

/* 打印当前进程的 Working Set (常驻物理内存) 与 PrivateUsage (私有提交内存) */
static void print_win_mem(const char *stage) {
    PROCESS_MEMORY_COUNTERS_EX pmc;
    ZeroMemory(&pmc, sizeof(pmc));
    pmc.cb = sizeof(pmc);
    if (GetProcessMemoryInfo(GetCurrentProcess(), (PROCESS_MEMORY_COUNTERS *)&pmc, sizeof(pmc))) {
        printf("[%-26s] WorkingSet = %7zu KB | PrivateCommit = %7zu KB | PageFaults = %lu\n",
               stage,
               pmc.WorkingSetSize / 1024,
               pmc.PrivateUsage / 1024,
               pmc.PageFaultCount);
    }
}

int main(void) {
    const SIZE_T size_64mb = 64ULL * 1024 * 1024; /* 64 MB = 16384 个 4 KB 页 */
    const SIZE_T page_size = 4096;

    print_win_mem("1. Baseline");

    /* 步骤 1：仅保留 (MEM_RESERVE) 64 MB 虚拟地址空间 -> 不增加 Commit，也不分配物理帧 */
    uint8_t *base = (uint8_t *)VirtualAlloc(NULL, size_64mb, MEM_RESERVE, PAGE_NOACCESS);
    if (!base) return 1;
    print_win_mem("2. After MEM_RESERVE 64MB");

    /* 步骤 2：提交 (MEM_COMMIT) 全部 64 MB -> PrivateCommit 立刻涨 64 MB，但 WorkingSet 几乎不动！ */
    if (!VirtualAlloc(base, size_64mb, MEM_COMMIT, PAGE_READWRITE)) return 1;
    print_win_mem("3. After MEM_COMMIT 64MB");

    /* 步骤 3：仅写入前 16 MB (4096 页)，每页写 1 字节触发按需分页 (Demand-Zero 软缺页) */
    for (SIZE_T off = 0; off < 16ULL * 1024 * 1024; off += page_size) {
        base[off] = 0x41;
    }
    print_win_mem("4. Touched first 16MB");

    /* 查询首个页面的 MEMORY_BASIC_INFORMATION 状态 */
    MEMORY_BASIC_INFORMATION mbi;
    if (VirtualQuery(base, &mbi, sizeof(mbi))) {
        printf("VirtualQuery -> Base=%p, RegionSize=%zu MB, State=0x%lX (MEM_COMMIT=0x1000), Protect=0x%lX\n",
               mbi.BaseAddress, mbi.RegionSize / (1024 * 1024), mbi.State, mbi.Protect);
    }

    /* 释放整段保留区：使用 MEM_RELEASE 时 dwSize 必须传 0 */
    VirtualFree(base, 0, MEM_RELEASE);
    print_win_mem("5. After MEM_RELEASE");
    return 0;
}
```

### 实验 2：本地精确量化 Demand Paging 与软缺页计数（实测运行结果）

现代通用操作系统（Windows 与 Linux）共享完全一致的硬件分页与按需分配机制：Linux 中的匿名 `mmap`、`VmSize`、`VmRSS` 与 `Minor Page Fault` 分别一一对应 Windows 中的 `VirtualAlloc(MEM_COMMIT)`、虚拟地址提交量、`Working Set` 与 `Demand-Zero Soft Page Fault`。

下面这份完全独立的 C 实验程序（`demand_paging_lab.c`）在本地 GCC 实测运行，精准演示 64 MB 内存申请、触碰 16 MB、再触碰剩余 48 MB 时的物理内存与缺页计数演变：

```c
/* demand_paging_lab.c —— 精确验证 4 KB 按需分页 (Demand Paging) 与软缺页计数 */
#include <stdio.h>
#include <stdlib.h>
#include <stdint.h>
#include <string.h>
#include <unistd.h>
#include <sys/mman.h>
#include <sys/resource.h>

/* 读取当前进程 VmSize (虚拟内存总量)、VmRSS (常驻物理内存) 与软缺页次数 */
static void print_mem_stats(const char *stage) {
    FILE *fp = fopen("/proc/self/status", "r");
    char line[256];
    long vm_size = -1, vm_rss = -1;
    if (fp) {
        while (fgets(line, sizeof(line), fp)) {
            if (strncmp(line, "VmSize:", 7) == 0) sscanf(line + 7, "%ld", &vm_size);
            if (strncmp(line, "VmRSS:", 6) == 0)  sscanf(line + 6, "%ld", &vm_rss);
        }
        fclose(fp);
    }
    struct rusage ru;
    getrusage(RUSAGE_SELF, &ru); /* ru_minflt 即无需磁盘 I/O 的软缺页次数 */
    printf("[%-24s] VmSize = %7ld KB | VmRSS = %6ld KB | Minor Page Faults = %ld\n",
           stage, vm_size, vm_rss, ru.ru_minflt);
}

int main(void) {
    long page_size = sysconf(_SC_PAGESIZE);            /* 获取系统页大小 (4096 字节) */
    size_t alloc_bytes = 64 * 1024 * 1024;             /* 申请 64 MB = 16384 个 4 KB 页 */

    printf("System Page Size: %ld bytes (0x%lx)\n\n", page_size, (unsigned long)page_size);
    print_mem_stats("1. Baseline");

    /* 申请 64 MB 匿名读写虚拟内存区间 (等价于 Windows VirtualAlloc MEM_RESERVE|MEM_COMMIT) */
    uint8_t *buf = (uint8_t *)mmap(NULL, alloc_bytes, PROT_READ | PROT_WRITE,
                                   MAP_PRIVATE | MAP_ANONYMOUS, -1, 0);
    if (buf == MAP_FAILED) {
        perror("mmap failed");
        return 1;
    }
    print_mem_stats("2. After 64MB mmap");

    /* 仅写入前 16 MB (4096 页)：每页写入 1 个字节即强制内核为该页分配物理帧 */
    for (size_t off = 0; off < 16 * 1024 * 1024; off += (size_t)page_size) {
        buf[off] = 0x41;
    }
    print_mem_stats("3. Touched first 16MB");

    /* 继续写入剩余 48 MB (12288 页) */
    for (size_t off = 16 * 1024 * 1024; off < alloc_bytes; off += (size_t)page_size) {
        buf[off] = 0x42;
    }
    print_mem_stats("4. Touched all 64MB");

    /* 释放虚拟地址映射，归还物理页帧 */
    munmap(buf, alloc_bytes);
    print_mem_stats("5. After munmap");
    return 0;
}
```

编译并在本地运行后的**真实实测输出**：

```text
$ gcc -O2 -Wall -Wextra demand_paging_lab.c -o demand_paging_lab && ./demand_paging_lab
System Page Size: 4096 bytes (0x1000)

[1. Baseline             ] VmSize =    2684 KB | VmRSS =   1280 KB | Minor Page Faults = 267
[2. After 64MB mmap      ] VmSize =   68220 KB | VmRSS =   1408 KB | Minor Page Faults = 267
[3. Touched first 16MB   ] VmSize =   68220 KB | VmRSS =  17792 KB | Minor Page Faults = 4363
[4. Touched all 64MB     ] VmSize =   68220 KB | VmRSS =  66944 KB | Minor Page Faults = 16651
[5. After munmap         ] VmSize =    2684 KB | VmRSS =   1508 KB | Minor Page Faults = 16651
```

请仔细核对上面这组惊人的精准算术关系：
- **阶段 1 → 2（申请 64 MB = 65536 KB）**：`VmSize` 瞬间增加 **`68220 - 2684 = 65536 KB`**，而 `Minor Page Faults` **纹丝不动（`267 -> 267`）**，说明操作系统压根没有为这 64 MB 分配物理页帧！
- **阶段 2 → 3（触碰前 16 MB = 4096 页）**：`VmRSS` 精准增长 **`17792 - 1408 = 16384 KB`（16 MB）**，`Minor Page Faults` 精准增加 **`4363 - 267 = 4096` 次**——不多不少，正好每页一次按需分页软缺页！
- **阶段 3 → 4（触碰剩余 48 MB = 12288 页）**：`VmRSS` 精准增长 **`66944 - 17792 = 49152 KB`（48 MB）**，`Minor Page Faults` 精准增加 **`16651 - 4363 = 12288` 次**！

### 实验 3：Python 3 模拟磁盘换页与集群预读（Clustering）

在日常高配电脑上，物理内存动辄 16–32 GB，很难肉眼触发并观测到 `pagefile.sys` 的磁盘换出与集群预读。下面我们用一段极简、跨平台的 Python 3 模拟器（`paging_sim.py`），将物理内存刻意限制为仅 **4 个物理页帧（16 KB）**，完整复现 Windows 的 **Demand-Zero → Page Out → Hard Page Fault → Clustering** 全过程：

```python
"""Windows 虚拟内存分页机制模拟器：演示按需分页、磁盘换页与集群预读 (Clustering)"""
from collections import OrderedDict

PAGE_SIZE = 0x1000          # 每页 4096 字节 (4 KB)
MAX_PHYSICAL_FRAMES = 4     # 模拟物理内存仅有 4 个页帧 (16 KB)，便于观察换页
CLUSTER_PREFETCH = 2        # 模拟磁盘换入时额外预读紧邻的最多 2 个已换出页面


class VirtualMemorySim:
    def __init__(self):
        # 虚拟页表: vpn -> {"state": "DEMAND_ZERO"|"IN_RAM"|"PAGED_OUT", "frame": int|None}
        self.page_table = {}
        # 物理页帧队列 (使用 OrderedDict 近似模拟工作集 LRU 淘汰顺序): vpn -> frame_id
        self.ram_frames = OrderedDict()
        self.free_frames = list(range(MAX_PHYSICAL_FRAMES))
        self.pagefile = {}  # 模拟 pagefile.sys: vpn -> 已保存页面描述
        self.stats = {"soft_fault": 0, "hard_fault": 0, "page_out": 0, "cluster_hit": 0}

    def virtual_alloc_commit(self, base_vpn: int, num_pages: int):
        """模拟 VirtualAlloc(..., MEM_COMMIT)：仅登记按需清零页，不分配物理帧"""
        for vpn in range(base_vpn, base_vpn + num_pages):
            self.page_table[vpn] = {"state": "DEMAND_ZERO", "frame": None}
        print(f"[VirtualAlloc] 提交 {num_pages} 个虚拟页 (VPN {base_vpn:#x}..{base_vpn+num_pages-1:#x})，"
              f"当前已占用物理帧: {len(self.ram_frames)}/{MAX_PHYSICAL_FRAMES}")

    def _acquire_frame(self) -> int:
        """获取一个空闲物理页帧；若物理内存已满，则将最久未用页换出至 pagefile.sys"""
        if self.free_frames:
            return self.free_frames.pop(0)
        victim_vpn, freed_frame = self.ram_frames.popitem(last=False)
        self.page_table[victim_vpn] = {"state": "PAGED_OUT", "frame": None}
        self.pagefile[victim_vpn] = f"SavedData(VPN={victim_vpn:#x})"
        self.stats["page_out"] += 1
        print(f"    -> [Page Out] 物理帧已满，将 VPN {victim_vpn:#x} (帧 #{freed_frame}) 换出至 pagefile.sys")
        return freed_frame

    def access_va(self, va: int):
        """模拟 CPU 访问虚拟地址 va"""
        vpn = va >> 12         # 右移 12 位得到 4 KB 虚拟页号 (VPN)
        offset = va & 0xFFF    # 低 12 位为 4 KB 页内字节偏移
        entry = self.page_table.get(vpn)
        if entry is None:
            print(f"[ACCESS {va:#010x}] 0xC0000005 Access Violation (未保留/未提交地址)")
            return

        if entry["state"] == "IN_RAM":
            self.ram_frames.move_to_end(vpn)
            print(f"[ACCESS {va:#010x}] 命中物理内存 -> Frame #{entry['frame']} + Offset {offset:#05x}")
            return

        if entry["state"] == "DEMAND_ZERO":
            self.stats["soft_fault"] += 1
            frame = self._acquire_frame()
            self.page_table[vpn] = {"state": "IN_RAM", "frame": frame}
            self.ram_frames[vpn] = frame
            print(f"[ACCESS {va:#010x}] 软缺页 (Demand-Zero) -> 分配清零物理帧 #{frame}")
            return

        if entry["state"] == "PAGED_OUT":
            self.stats["hard_fault"] += 1
            # 在换出新页面前，先确定当前已位于 pagefile.sys 中的相邻预读候选页
            cluster_targets = [
                n for n in range(vpn + 1, vpn + 1 + CLUSTER_PREFETCH)
                if self.page_table.get(n, {}).get("state") == "PAGED_OUT"
            ]
            print(f"[ACCESS {va:#010x}] 硬缺页 (Hard Page Fault) -> 从 pagefile.sys 触发磁盘换入")
            # 1. 换入目标页
            frame = self._acquire_frame()
            self.pagefile.pop(vpn, None)
            self.page_table[vpn] = {"state": "IN_RAM", "frame": frame}
            self.ram_frames[vpn] = frame
            print(f"    -> [Page In]  目标页 VPN {vpn:#x} 载入物理帧 #{frame}")
            # 2. 集群预读 (Clustering)：利用单次磁盘顺序读取将相邻已换出页一并载入
            for neighbor in cluster_targets:
                n_frame = self._acquire_frame()
                self.pagefile.pop(neighbor, None)
                self.page_table[neighbor] = {"state": "IN_RAM", "frame": n_frame}
                self.ram_frames[neighbor] = n_frame
                self.stats["cluster_hit"] += 1
                print(f"    -> [Cluster]  集群预读相邻页 VPN {neighbor:#x} 载入物理帧 #{n_frame}")


if __name__ == "__main__":
    sim = VirtualMemorySim()
    sim.virtual_alloc_commit(base_vpn=0x100, num_pages=6)
    print("\n--- 阶段 1：依次首次访问 6 个页面，触发按需分页与换出 ---")
    for i in range(6):
        sim.access_va((0x100 + i) * PAGE_SIZE + 0x20)

    print("\n--- 阶段 2：回访已被换出的第 0 页，观察硬缺页与集群预读 ---")
    sim.access_va(0x100 * PAGE_SIZE + 0x40)
    print("\n--- 阶段 3：紧接着顺序访问第 1 页（得益于集群预读直接命中 RAM） ---")
    sim.access_va(0x101 * PAGE_SIZE + 0x80)

    print("\n统计汇总:", sim.stats)
```

运行该模拟器得到的**真实输出**：

```text
$ python3 paging_sim.py
[VirtualAlloc] 提交 6 个虚拟页 (VPN 0x100..0x105)，当前已占用物理帧: 0/4

--- 阶段 1：依次首次访问 6 个页面，触发按需分页与换出 ---
[ACCESS 0x00100020] 软缺页 (Demand-Zero) -> 分配清零物理帧 #0
[ACCESS 0x00101020] 软缺页 (Demand-Zero) -> 分配清零物理帧 #1
[ACCESS 0x00102020] 软缺页 (Demand-Zero) -> 分配清零物理帧 #2
[ACCESS 0x00103020] 软缺页 (Demand-Zero) -> 分配清零物理帧 #3
    -> [Page Out] 物理帧已满，将 VPN 0x100 (帧 #0) 换出至 pagefile.sys
[ACCESS 0x00104020] 软缺页 (Demand-Zero) -> 分配清零物理帧 #0
    -> [Page Out] 物理帧已满，将 VPN 0x101 (帧 #1) 换出至 pagefile.sys
[ACCESS 0x00105020] 软缺页 (Demand-Zero) -> 分配清零物理帧 #1

--- 阶段 2：回访已被换出的第 0 页，观察硬缺页与集群预读 ---
[ACCESS 0x00100040] 硬缺页 (Hard Page Fault) -> 从 pagefile.sys 触发磁盘换入
    -> [Page Out] 物理帧已满，将 VPN 0x102 (帧 #2) 换出至 pagefile.sys
    -> [Page In]  目标页 VPN 0x100 载入物理帧 #2
    -> [Page Out] 物理帧已满，将 VPN 0x103 (帧 #3) 换出至 pagefile.sys
    -> [Cluster]  集群预读相邻页 VPN 0x101 载入物理帧 #3

--- 阶段 3：紧接着顺序访问第 1 页（得益于集群预读直接命中 RAM） ---
[ACCESS 0x00101080] 命中物理内存 -> Frame #3 + Offset 0x080

统计汇总: {'soft_fault': 6, 'hard_fault': 1, 'page_out': 4, 'cluster_hit': 1}
```

观察阶段 2 与阶段 3：在访问 `0x00100040` 时，虽然只发生了一次硬缺页磁盘 I/O，但集群预读顺手把相邻的 `VPN 0x101` 一并带回了 RAM，因此阶段 3 访问 `0x00101080` 时直接零延迟命中物理内存！

---

## 五、衔接下一课：虚拟内存如何真正映射到物理地址？

至此，我们从操作系统的宏观视角掌握了 Windows 虚拟内存的核心设计：进程隔离、4 KB 分页、磁盘换页与集群预读、按需分页以及 VAD/工作集管理。

但这里还留下一个最激动人心的底层问题：**当 CPU 执行一条 `mov rax, [0x00007FF710203456]` 指令时，硬件 MMU 究竟是如何在一瞬间把这串 64 位虚拟地址精确翻译成物理内存条上的真实地址，并在翻译的同时顺手完成 DEP 不可执行校验与 Ring 0 / Ring 3 特权级隔离的？**

这正是下一课 **《x64 虚拟地址转换深度剖析：多级页表与硬件寻址机制》** 将带你彻底拆解的核心内容——我们将深入 `CR3` 寄存器与 `PML4 -> PDPT -> PD -> PT` 四级页表的每一个比特位！

---

## 课后动手小练习

### 练习 1：区分 `MEM_RESERVE`、`MEM_COMMIT` 与 `Working Set` 的变化
某 64 位 Windows 程序依次执行了以下三步操作：
1. 调用 `VirtualAlloc(NULL, 32 * 1024 * 1024, MEM_RESERVE, PAGE_NOACCESS)` 得到指针 `p`；
2. 调用 `VirtualAlloc(p, 16 * 1024 * 1024, MEM_COMMIT, PAGE_READWRITE)`；
3. 用循环向 `p[0]`、`p[4096]`、`p[8192]` 三个地址各写入 1 字节。

请回答：
- 在第 1、2、3 步完成后，该进程的 **虚拟地址占用（VAS）**、**私有提交量（Commit Charge）** 和 **常驻物理工作集（Working Set）** 各自大致增长了多少？
- 如果第 3 步尝试向 `p[20 * 1024 * 1024]`（位于第 20 MB 处）写入数据，会发生什么？

<details><summary>点击查看参考答案与解析</summary>

1. **三步内存指标变化**：
   - **第 1 步（`MEM_RESERVE` 32 MB）**：进程虚拟地址空间（VAD 树占位）增加 **32 MB**；Commit Charge 增加 **0**；Working Set 增加 **0**。
   - **第 2 步（对前 16 MB 执行 `MEM_COMMIT`）**：虚拟地址空间总占位不变（仍在已保留的 32 MB 区间内）；Commit Charge 增加 **16 MB**；由于 Windows 采用 **Demand Paging（按需分页）**，此时仍未分配任何物理页帧，Working Set 增加 **0**。
   - **第 3 步（写入偏移 `0`、`4096`、`8192`）**：这三个偏移分别落在第 0、1、2 个 4 KB 虚拟页中，因此触发 **3 次软缺页（Demand-Zero Page Fault）**，内核从 Zero Page List 分配 3 个物理页帧，Working Set 精准增长 **12 KB（3 × 4 KB）**。
2. **写入 `p[20 * 1024 * 1024]` 的结果**：
   - 第 20 MB 位置虽然处于 `MEM_RESERVE` 保留区间内，但**尚未执行 `MEM_COMMIT`**，不存在合法的后备存储。CPU 触发 `#PF` 异常后，Windows 内核查明该页仍为 `MEM_RESERVE` 状态，会立即向线程抛出 **`0xC0000005`（`STATUS_ACCESS_VIOLATION`）** 内存访问违例异常。

</details>

### 练习 2：为什么关闭 `pagefile.sys` 仍可能触发内存不足报错，即使物理内存还没用满？
很多用户看到自己电脑有 32 GB 物理内存、任务管理器显示 RAM 使用率只有 50%，便选择彻底禁用 Windows 的 `pagefile.sys`，结果启动某些大型软件或 IDE 后却频繁弹出“系统内存不足（Out of Memory）”报错。请结合本课的 **Demand Paging（按需分页）** 与 **Commit Limit（系统提交上限）** 原理解释这一现象。

<details><summary>点击查看参考答案与解析</summary>

1. **Commit Limit 的计算公式**：Windows 允许所有进程申请并提交的虚拟内存总上限为 `Commit Limit = 物理 RAM 大小 + pagefile.sys 大小`。
2. **Demand Paging 导致的“高 Commit、低 Working Set”落差**：由于按需分页机制，大量进程会出于安全冗余提前 `MEM_COMMIT` 远大于当前实际使用的虚拟内存（例如虚拟机、游戏引擎、浏览器多进程、Java/CLR 托管堆等）。尽管这些页面绝大多数尚未被写入、不占用真实物理 RAM（所以任务管理器显示的物理内存使用率只有 50%），但操作系统必须为**每一个已提交的页面提供“万一程序以后全写满时有地方存放”的兜底承诺**。
3. **关闭页面文件的后果**：一旦禁用了 `pagefile.sys`，`Commit Limit` 就硬生生缩水为仅等于物理 RAM 大小。哪怕物理 RAM 还有一半空着，只要所有进程的 **Total Committed Bytes** 触碰到 32 GB 红线，后续任何新的 `VirtualAlloc(MEM_COMMIT)` 请求都会被内核直接拒绝返回 `NULL`，从而引发“物理内存明明没满却报内存不足”的经典故障。

</details>

### 练习 3：从逆向与安全分析视角解释 Copy-on-Write 与软件断点的关系
当你在 x64dbg 中附加本地自编测试进程 `lab.exe`，并对 `kernel32.dll` 中的 `CreateFileW` 函数入口下了一个软件断点（调试器将首字节改写为 `0xCC` / `INT 3`）时：
1. 为什么系统中同时运行的其他几十个程序（如 `explorer.exe`、`notepad.exe`）调用 `CreateFileW` 时完全不会跟着断下来或崩溃？
2. 如果反作弊或蓝队检测引擎扫描进程工作集，可能会观察到什么异常标志？

<details><summary>点击查看参考答案与解析</summary>

1. **Copy-on-Write（写时复制）的隔离保护**：
   - `kernel32.dll` 的 `.text` 代码节被 Windows 映射为所有进程共享的物理页帧，属性带有 **Copy-on-Write** 语义。
   - 当调试器调用 `WriteProcessMemory` 仅向 `lab.exe` 的 `CreateFileW` 地址写入 `0xCC` 时，Windows 内存管理器不会直接改写大家共用的那块物理页帧，而是触发写时复制：专门分配一块**新的私有物理页帧**，把原 4 KB 页面拷贝过去，仅修改 `lab.exe` 的页表指向这块新帧，并在新帧中写入 `0xCC`。因此其他进程仍然读取原始干净的共享物理帧，完全不受影响。
2. **蓝队 / 反作弊可观测到的异常特征**：
   - 调用 `QueryWorkingSetEx` 查询该代码页时，原本应为 **`Shared = 1`**（多进程共享系统 DLL 代码页）的标志位，在 `lab.exe` 内部会变为 **`Shared = 0`**（已被私有化）；同时该页面内存哈希与磁盘上 `kernel32.dll` 对应节的静态字节不再一致，从而暴露代码页被动态修改的痕迹。

</details>

<!-- NEXT_STEP_NAV_START -->
---

> ⬅️ 上一课：[Windows 特殊进程类型深度解析：PP/PPL、Minimal、Pico 与 T…](./02-windows-internals-special-process-types-explained.md) ｜ 📖 [本课目录](./README.md) ｜ ➡️ 下一课：[x64 虚拟地址转换深度剖析：多级页表与硬件寻址机制](./04-x64-virtual-address-translation-for-god-tier-programmers.md)
