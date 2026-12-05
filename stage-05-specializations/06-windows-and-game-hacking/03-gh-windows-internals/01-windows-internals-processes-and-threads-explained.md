# Windows 底层进程与线程机制精讲（Windows Internals - Processes and Threads Explained）

> 📍 **当前位置**：[首页](../../../README.md) › [🧭 通关向导](../../../LEARNING-PATH.md) › [阶段 5](../../README.md) › [方向目录](../README.md) › [5.6.2 Windows 系统底层机制（Windows Internals）](./README.md) › 第 1 / 11 课

> | 项目 | 内容 |
> | :--- | :--- |
> | **所属阶段** | [阶段 5：细分方向进阶（6 大方向全深度展开）](../../README.md) |
> | **所属课程** | [5.6.3 Guided Hacking — Rexir's Windows Internals](./README.md)（第 1 / 11 课） |
> | **原视频 / 课程直达** | [YouTube: Windows Internals - Processes and Threads Explained](https://www.youtube.com/watch?v=1t9PrSOlNPk&list=PLt9cUwGw6CYF6Kj19mBZpfhQPsRIC5vGl&index=1)（配套图文：[Guided Hacking Thread #20333](https://guidedhacking.com/threads/windows-internals-processes-and-threads.20333/)） |
> | **时长 / 章节范围** | 8:45（进程与线程核心解耦、用户态 PEB/TEB 与内核态 EPROCESS/ETHREAD、句柄表与系统调用边界、线程同步原语、纤程与作业对象） |
> | **前置知识** | C/C++ 基础（结构体、指针与位运算）、操作系统用户态与内核态基本概念、基础 x86-64 寄存器认知 |
> | **资料溯源与严谨度标注** | 基于本集原视频元数据与对应核心逆向技术原理编写，原样本逐帧细节与偏移请对照原视频；本文结合《Windows Internals》官方体系与 Microsoft Learn 公开 Win32 SDK 文档展开机制说明，所有 Win32 C 代码均为无害本地教学实验 |

## 本节学习目标

学完本课后，你将能够：

1. 准确区分 Windows 中**进程（资源与隔离容器）**与**线程（CPU 调度与执行实体）**的本质差异，彻底摒弃“进程在 CPU 上运行”的模糊直觉。
2. 完整描绘用户态结构（`PEB` / `TEB`）与内核态结构（`EPROCESS` / `ETHREAD`）之间的对应关系，理解 Win32 API 如何经由 `ntdll.dll` 与 `syscall` 穿越到内核态。
3. 掌握 Windows **句柄（Handle）**、**句柄表（Handle Table）**与访问掩码（`ACCESS_MASK`）的权限控制逻辑，并能编写遵循最小权限原则的进程/线程信息查询代码。
4. 理解多线程并发中的竞态条件（Race Condition），掌握 Windows 常用同步原语（`Interlocked`、`CRITICAL_SECTION`、`Mutex`、`Semaphore`、`Event`）的开销差异与逆向识别特征。
5. 理解建立在进程与线程之上的两大高阶机制——**纤程（Fiber）**与**作业对象（Job Object）**的底层运行原理，以及它们在沙箱隔离与安全检测中的实际意义。

## 核心英文术语对照表

| 英文术语 | 中文含义 | 本课核心理解 |
| :--- | :--- | :--- |
| **Process** | 进程 | 操作系统分配资源的静态容器，持有私有虚拟地址空间、句柄表、访问令牌与可执行映像，本身并不直接上 CPU 运行 |
| **Thread** | 线程 | Windows 内核调度器分配 CPU 时间片的基本执行单元，拥有独立寄存器上下文、用户栈、内核栈与线程局部存储 |
| **EPROCESS** | 内核执行体进程块 | 位于内核非分页池中的核心进程对象（嵌入 `KPROCESS`），保存 PID、句柄表指针、令牌、虚拟地址描述符树等核心元数据 |
| **ETHREAD** | 内核执行体线程块 | 位于内核中的线程核心对象（嵌入 `KTHREAD`），记录线程所属进程、调度状态、优先级、起始地址与内核栈位置 |
| **PEB (Process Environment Block)** | 进程环境块 | 映射到进程用户态地址空间的结构体，保存模块加载链表（`Ldr`）、映像基址、命令行参数与调试标志（`BeingDebugged`） |
| **TEB (Thread Environment Block)** | 线程环境块 | 每个线程独享的用户态结构体，x64 下可通过段寄存器 `GS:[0x00]` 直接寻址，保存线程 ID、最后错误码与指向 `PEB` 的指针 |
| **Handle & Handle Table** | 句柄与句柄表 | 句柄是用户态进程访问内核对象的不透明索引（4 的倍数），内核通过进程私有的句柄表将其解析为目标内核对象指针与已授予权限 |
| **Access Token** | 访问令牌 | 描述进程或线程安全上下文（用户 SID、所属组、特权集、完整性级别）的内核对象，决定其可访问哪些系统资源 |
| **Context Switch** | 上下文切换 | 内核调度器暂停当前线程、保存其寄存器状态并加载下一线程状态的过程；跨进程切换时还会更新 `CR3` 页目录基址 |
| **Synchronization Primitives** | 同步原语 | 用于协调多线程共享数据访问与事件通知的机制，按是否陷入内核分为用户态原子操作/临界区与内核分发器对象（互斥体、事件、信号量） |
| **Fiber** | 纤程 | 运行在单个操作系统线程内部的协作式轻量级执行单元，切换时仅在用户态交换栈与寄存器，无需陷入内核 |
| **Job Object** | 作业对象 | 内核对象（`EJOB`），可将多个进程编组为一个管理单元，统一施加 CPU/内存配额、UI 隔离及关闭时联级终止策略 |

---

## 一、打破直觉误区：进程是“容器”，线程才是“执行体”

许多初学者刚接触操作系统或逆向工程时，习惯把一个双击运行的 `.exe` 称为“正在 CPU 上执行的进程”。但在 Windows 架构中，这种理解会导致后续学习内存注入、调试器附加、死锁排查与内核回调时处处受阻。

在 Windows Internals（《深入解析 Windows 操作系统》）的体系里，**进程（Process）从来不会“运行”**——进程只是一个**静态的资源与安全隔离容器**；真正被 Windows 内核调度器放上 CPU 核心执行机器指令的，是容器内部的**线程（Thread）**。打个贴近底层的比方：

- **进程像一间上锁的实验室**：它划定了私有的虚拟内存空间（地址隔离）、配备了一本门禁钥匙簿（句柄表）、挂着一张身份门禁卡（访问令牌 `Access Token`），并把可执行文件（`.exe`）和所需动态链接库（`.dll`）搬进了房间。
- **线程像在实验室里干活的工程师**：每个线程共享房间里的所有内存与句柄，但各自拥有独立的工作台（用户态栈与内核态栈）、手里正在处理的草稿与工具状态（CPU 寄存器上下文 `CONTEXT`），以及私人物品抽屉（线程局部存储 TLS）。

一个标准 Win32 进程刚被创建时，操作系统会自动为其创建一个**主线程（Primary Thread）**；如果一个进程内部的所有线程都已退出，该进程便再无任何代码可以执行，随之进入终止与资源回收阶段。

下表从 7 个核心工程维度对比 Windows 进程与线程的本质差异：

| 对比维度 | 进程（Process） | 线程（Thread） |
| :--- | :--- | :--- |
| **核心职责** | 资源占有单位与虚拟内存隔离边界 | CPU 调度与机器指令执行的基本单位 |
| **虚拟地址空间** | 拥有独立私有的虚拟地址空间（独立页表 `CR3`） | 共享所属进程的整个虚拟地址空间 |
| **核心数据结构** | 内核态 `EPROCESS` + 用户态 `PEB` | 内核态 `ETHREAD` + 用户态 `TEB` |
| **栈与寄存器** | 不直接拥有执行栈或 CPU 寄存器快照 | 独立拥有用户态栈、内核态栈与 `CONTEXT` 寄存器集 |
| **创建与切换成本** | 高（需建立页表、映射映像、初始化句柄表与安全令牌） | 低（仅分配栈与 `ETHREAD`/`TEB`，同进程切换不刷新 TLB） |
| **通信方式** | 跨进程通信（IPC：管道、共享内存、ALPC、Socket） | 直接读写进程内共享全局变量或堆内存（需配合同步原语） |
| **崩溃影响范围** | 单个进程崩溃通常由内核清理，不直接影响其他独立进程 | 任一线程发生未处理异常（如空指针解引用），默认导致**整个所属进程**崩溃终止 |

下面通过架构图直观展现 Windows 中用户态与内核态、进程与线程对象的协作全景：

```mermaid
flowchart LR
    subgraph UM["用户态 User Mode (Ring 3)"]
        PEB["PEB 进程环境块"]
        TEB1["主线程 TEB1 与用户栈"]
        TEB2["工作线程 TEB2 与用户栈"]
        WIN32["Win32 API (kernel32 / kernelbase)"]
        NTDLL["Native API 存根 (ntdll.dll)"]
        TEB1 --> PEB
        TEB2 --> PEB
        TEB1 --> WIN32
        WIN32 --> NTDLL
    end

    subgraph KM["内核态 Kernel Mode (Ring 0)"]
        SYS["KiSystemCall64 系统调用分发"]
        EPROC["EPROCESS 内核进程对象"]
        ETH1["ETHREAD 线程对象 1"]
        ETH2["ETHREAD 线程对象 2"]
        HTAB["Handle Table 句柄表"]
        TOK["Access Token 访问令牌"]
        VAD["VAD Tree 虚拟地址描述符"]
        SYS --> EPROC
        EPROC --> ETH1
        EPROC --> ETH2
        EPROC --> HTAB
        EPROC --> TOK
        EPROC --> VAD
    end

    NTDLL -->|"syscall 指令陷入内核"| SYS
    EPROC -.->|"映射到用户空间"| PEB
    ETH1 -.->|"映射到用户空间"| TEB1
    ETH2 -.->|"映射到用户空间"| TEB2
```

> [!TIP]
> **逆向视角衔接：为什么逆向分析总能看到 `gs:[0x60]` 或 `fs:[0x30]`？**
> 在 x86-64 Windows 进程中，操作系统始终把 `GS` 段基址指向当前正在执行线程的 **TEB**（32 位 x86 下则是 `FS` 段）。在反汇编器（IDA Pro、Ghidra、x64dbg）中，当你看到 `mov rax, qword ptr gs:[0x60]` 时，程序正在直接读取当前线程 `TEB` 中偏移 `+0x60` 处的 `ProcessEnvironmentBlock` 指针，从而拿到 `PEB` 地址——这是动态解析 API（遍历 `PEB->Ldr` 模块链表）以及反调试检测（检查 `PEB->BeingDebugged`）最经典的用户态入口。

---

## 二、跨越用户态与内核态：PEB/TEB、EPROCESS/ETHREAD 与句柄表

Windows 是典型的**双模式（Dual-Mode）**保护架构：普通应用程序运行在低特权级的 **用户态（User Mode / Ring 3）**，而操作系统执行体、调度器与硬件驱动运行在高特权级的 **内核态（Kernel Mode / Ring 0）**。

这种划分决定了同一个进程在系统中拥有“**表里两面**”的数据结构：

- **内核态“真身”（`EPROCESS` 与 `ETHREAD`）**：驻留在内核空间，用户态代码完全不可直接寻址或修改。内核在 `EPROCESS` 头部嵌入了微内核层结构 `KPROCESS`（保存页目录基址 `DirectoryTableBase`、线程调度列表等），其余部分维护着唯一进程号 `UniqueProcessId`、句柄表指针 `ObjectTable`、安全令牌 `Token`、虚拟内存区间树 `VadRoot` 以及指向用户态 `PEB` 的指针。同样，`ETHREAD` 内部嵌入 `KTHREAD`，保存线程的内核栈、陷阱帧、调度优先级和用户态起始地址。
- **用户态“投影”（`PEB` 与 `TEB`）**：由内核映射到该进程的用户态虚拟地址空间，供 `ntdll.dll` 与程序自身快速读写，避免每次获取错误码或模块列表都要付出昂贵的系统调用代价。

下图展示了 x64 Windows 中 `TEB`、`PEB` 与内核对象之间的经典内存布局与指针关联（用户态 `TEB`/`PEB` 关键偏移在 Windows 7/10/11 x64 上保持高度稳定；内核态 `EPROCESS`/`ETHREAD` 成员偏移随 Windows 构建版本变动，须在 WinDbg 中结合符号文件查询）：

```text
=========================== 用户态 (Ring 3 私有虚拟地址空间) ===========================

  GS:[0x00] ---> +--------------------------------------------------+
                 |  TEB (Thread Environment Block, x64 典型布局)     |
                 +--------------------------------------------------+
                 | +0x00  NtTib.ExceptionList / StackBase(+0x08)    |
                 | +0x10  NtTib.StackLimit                          |
                 | +0x20  NtTib.FiberData (当前纤程上下文指针)        |
                 | +0x30  NtTib.Self (指向本 TEB 自身线性地址)        |
                 | +0x40  ClientId.UniqueProcess (PID)              |
                 | +0x48  ClientId.UniqueThread  (TID)              |
                 | +0x58  ThreadLocalStoragePointer (TLS 数组)       |
                 | +0x60  ProcessEnvironmentBlock (PPEB) --------+  |
                 | +0x68  LastErrorValue (GetLastError 读取此处)  |  |
                 +-----------------------------------------------+--+
                                                                 |
                 +-----------------------------------------------+--+
                 v
                 +--------------------------------------------------+
                 |  PEB (Process Environment Block, x64 典型布局)    |
                 +--------------------------------------------------+
                 | +0x00  InheritedAddressSpace (1B)                |
                 | +0x02  BeingDebugged (1B, IsDebuggerPresent 读取) |
                 | +0x10  ImageBaseAddress (主模块 .exe 加载基址)     |
                 | +0x18  Ldr (PPEB_LDR_DATA -> 三条已加载 DLL 链表)  |
                 | +0x20  ProcessParameters (命令行、环境变量、路径)   |
                 +--------------------------------------------------+

=========================== 硬件特权边界 (syscall / sysret) ===========================

=========================== 内核态 (Ring 0 系统地址空间) ==============================

  EPROCESS (内核非分页池)                      ETHREAD (属于该进程的线程链表节点)
  +-----------------------------------+       +-----------------------------------+
  | +0x000  Pcb (KPROCESS 结构体)      |       | +0x000  Tcb (KTHREAD 结构体)       |
  | ...     UniqueProcessId (PID)     |       | ...     Cid (UniqueProcess/Thread)|
  | ...     ActiveProcessLinks (双链表)|       | ...     Teb (指向用户态 TEB)       |
  | ...     ObjectTable (句柄表指针)   |       | ...     StartAddress (内核入口)    |
  | ...     Token (EX_FAST_REF 令牌)  |       | ...     Win32StartAddress (线程函数)|
  | ...     Peb (指向用户态 PEB)       |       | ...     ThreadListEntry (链入进程) |
  | ...     VadRoot (虚拟内存区间树)   |       +-----------------------------------+
  +-----------------------------------+
```

### 1. 系统调用链路与句柄表机制

由于用户态代码无法直接触碰 `EPROCESS` 等内核对象，Windows **对象管理器（Object Manager）** 引入了**句柄（`HANDLE`）**作为间接凭证。当你调用 `OpenProcess` 请求访问另一个进程时，底层严格经历以下流程：

1. **Win32 API 层**：程序调用 `kernel32.dll` / `kernelbase.dll` 导出的 `OpenProcess(dwDesiredAccess, bInheritHandle, dwProcessId)`。
2. **Native API 存根层**：内部转发到 `ntdll.dll` 的 `NtOpenProcess`，将系统服务号（SSN）装入 `EAX`，执行 `syscall` 指令切入 Ring 0。
3. **内核安全检查层**：`ntoskrnl.exe` 中的 `KiSystemCall64` 将调用分派至内核态 `NtOpenProcess`。内核首先根据 PID 找到目标 `EPROCESS`，再结合调用方令牌与目标安全描述符调用 **安全引用监视器（SRM, `SeAccessCheck`）** 校验权限（同时触发内核回调与下一课将讲解的受保护进程检查）。
4. **句柄表登记与返回**：若校验通过，内核在**调用方进程**的 `ObjectTable`（句柄表）中分配一个表项，记录“目标 `EPROCESS` 指针 + 实际授予的访问掩码 `GrantedAccess`”，并把该表项对应的不透明整数索引（用户态句柄始终是 4 的倍数，如 `0x44`、`0x108`）返回给用户程序。

另外，Windows 提供了两个特殊的**伪句柄（Pseudo-Handle）**：`GetCurrentProcess()` 恒定返回 `(HANDLE)-1`，`GetCurrentThread()` 恒定返回 `(HANDLE)-2`。它们**不占用句柄表槽位**，内核识别到这两个魔数时会直接映射到当前进程/线程对象，因此绝不需要也不能对其调用 `CloseHandle`。

### 2. 实战代码：只读探测进程/线程信息、句柄与 PEB 关键字段

下面这段完全无害的 Win32 C 教学程序演示了如何遵循**最小权限原则**（仅申请 `PROCESS_QUERY_LIMITED_INFORMATION`）打开自身进程的真实内核句柄，读取完整映像路径，并直接通过 x64 `GS` 寄存器读取用户态 `PEB` 的 `BeingDebugged` 标志与主模块基址。

```c
// 文件名：proc_thread_inspect.c
// 编译命令（Windows MSVC x64 开发者命令行）：
//   cl /W4 /Zi proc_thread_inspect.c /link kernel32.lib
#include <windows.h>
#include <winternl.h>
#include <intrin.h>
#include <stdio.h>

int main(void) {
    // 1. 获取当前进程的唯一 ID (PID) 与当前主线程的唯一 ID (TID)
    DWORD pid = GetCurrentProcessId();
    DWORD tid = GetCurrentThreadId();

    // 2. 获取伪句柄（固定常量，不进入内核句柄表，无需 CloseHandle）
    HANDLE hPseudoProc   = GetCurrentProcess(); // 通常为 (HANDLE)-1
    HANDLE hPseudoThread = GetCurrentThread();  // 通常为 (HANDLE)-2

    printf("[*] Current PID           : %lu\n", pid);
    printf("[*] Current TID           : %lu\n", tid);
    printf("[*] Pseudo Process Handle : 0x%p\n", hPseudoProc);
    printf("[*] Pseudo Thread  Handle : 0x%p\n", hPseudoThread);

    // 3. 按最小权限原则向内核申请一个真实的进程句柄
    //    仅申请 PROCESS_QUERY_LIMITED_INFORMATION，避免触发过度授权风险
    HANDLE hRealProc = OpenProcess(PROCESS_QUERY_LIMITED_INFORMATION, FALSE, pid);
    if (hRealProc == NULL) {
        printf("[!] OpenProcess failed, LastError = %lu\n", GetLastError());
        return 1;
    }
    printf("[*] Real Kernel Handle    : 0x%p (句柄表索引，4 的倍数)\n", hRealProc);

    // 4. 通过真实句柄查询可执行文件完整路径
    WCHAR imagePath[MAX_PATH] = { 0 };
    DWORD pathLen = MAX_PATH;
    if (QueryFullProcessImageNameW(hRealProc, 0, imagePath, &pathLen)) {
        wprintf(L"[*] Image Full Path       : %ls\n", imagePath);
    }

#if defined(_M_X64) || defined(__x86_64__)
    // 5. x64 架构下从 GS:[0x60] 读取当前进程 PEB 指针（只读演示）
    PPEB pPeb = (PPEB)__readgsqword(0x60);
    // 读取 PEB 偏移 +0x02 的 BeingDebugged 与偏移 +0x10 的 ImageBaseAddress
    BYTE  beingDebugged = pPeb->BeingDebugged;
    PVOID imageBase     = *(PVOID*)((BYTE*)pPeb + 0x10);

    printf("[*] PEB Address (gs:0x60) : 0x%p\n", (PVOID)pPeb);
    printf("[*] PEB->BeingDebugged    : %u (0=未附加调试器, 1=正在被调试)\n", beingDebugged);
    printf("[*] PEB->ImageBaseAddress : 0x%p\n", imageBase);
#endif

    // 6. 释放真实内核句柄，将内核对象引用计数减 1，严防句柄泄漏
    CloseHandle(hRealProc);
    printf("[+] Real handle closed cleanly.\n");
    return 0;
}
```

在 64 位 Windows 环境中编译运行上述代码，预期控制台输出示例（具体 PID、句柄索引与 ASLR 随机化后的基址在每次运行时不同）：

```text
[*] Current PID           : 14820
[*] Current TID           : 9632
[*] Pseudo Process Handle : 0xFFFFFFFFFFFFFFFF
[*] Pseudo Thread  Handle : 0xFFFFFFFFFFFFFFFE
[*] Real Kernel Handle    : 0x00000000000000A4 (句柄表索引，4 的倍数)
[*] Image Full Path       : C:\lab\proc_thread_inspect.exe
[*] PEB Address (gs:0x60) : 0x000000A7F2E14000
[*] PEB->BeingDebugged    : 0 (0=未附加调试器, 1=正在被调试)
[*] PEB->ImageBaseAddress : 0x00007FF6B4120000
[+] Real handle closed cleanly.
```

> [!WARNING]
> **避坑指南：句柄泄漏导致“僵尸进程”与滥用 `PROCESS_ALL_ACCESS`**
> 1. **切勿忘记 `CloseHandle`**：即使子进程已经完全退出，只要父进程或监视工具还握着它的 `HANDLE` 不关闭，其内核对象 `EPROCESS` 的引用计数就不会归零，内核无法释放这块结构体的内存（仅释放用户态地址空间，退化为“僵尸进程对象”），长期运行会耗尽系统内核池。
> 2. **切勿动辄传入 `PROCESS_ALL_ACCESS`**：许多粗糙的网帖习惯直接写 `OpenProcess(PROCESS_ALL_ACCESS, ...)`。在实际 Windows 系统中，这一方面会立刻触发 Sysmon Event ID 10 或 EDR 高危跨进程访问告警；另一方面面对下一课要讲的受保护进程（PPL）时会直接返回 `ERROR_ACCESS_DENIED (5)`。日常监控与诊断应坚持按需申请最小权限。

---

## 三、线程调度状态、上下文切换与同步通信原语

### 1. 线程状态机与上下文切换

Windows 采用**基于优先级、抢占式（Preemptive）**的线程调度策略。内核为每个线程维护从 `0` 到 `31` 的动态优先级（`0–15` 为普通可变优先级，`16–31` 为实时优先级）。一个线程在其生命周期内，会在以下核心状态之间流转：

- **Ready（就绪）**：线程已准备就绪，正排队等待对应优先级的空闲 CPU 核心。
- **Standby（待命）**：已被调度器选中，即将切换上某个指定 CPU 核心运行。
- **Running（运行中）**：当前正占用 CPU 核心执行指令，直到时间片（Quantum）耗尽、被更高优先级线程抢占，或主动调用等待函数（如 `Sleep` / `WaitForSingleObject`）。
- **Waiting（等待中）**：线程主动让出 CPU，挂起等待某个同步对象（如事件、互斥体、I/O 完成）变为有信号状态。
- **Terminated（已终止）**：线程函数返回或被终止，等待最终清理。

当调度器决定从线程 A 切换到线程 B 时，就会触发**上下文切换（Context Switch）**：内核把线程 A 当前所有通用寄存器（`RIP`、`RSP`、`RBP`、`RBX`、`R12–R15` 等）与浮点/向量寄存器状态保存到内核栈的陷阱帧与线程上下文中，再从线程 B 恢复对应寄存器。如果线程 A 与线程 B **属于不同进程**，内核还必须改写 CPU 控制寄存器 `CR3`（加载进程 B 的页表基址），这会导致地址转换后备缓冲器（TLB）刷新，显著增加切换延迟。

### 2. 线程同步原语与线程间通信对比

因为同一进程内的所有线程共享全局内存和堆内存，线程间通信（ITC）最直接的方式就是读写共享数据结构。然而，连一行看似原子的 C 语句 `g_counter++` 在汇编层也会被拆成 `mov -> add -> mov` 三条指令。如果两个线程同时执行，就会出现**竞态条件（Race Condition）**导致计数丢失。

Windows 提供了一整套分层设计的同步原语，按性能开销和适用范围对比如下：

| 同步原语 | 所在层级 | 适用范围 | 核心机制与性能特征 | 逆向分析中的典型信号 |
| :--- | :--- | :--- | :--- | :--- |
| **`Interlocked*` 函数族** | 纯用户态（CPU 硬件） | 进程内 / 共享内存 | 直接编译为带 `LOCK` 前缀的原子指令（如 `lock xadd`），无内核切换，速度最快 | 极短指令序列，常用于引用计数与无锁标志位 |
| **`CRITICAL_SECTION` / `SRWLOCK`** | 用户态优先 + 内核回退 | **仅限同一进程内** | 无锁争用时完全在用户态原子加锁；发生冲突后才陷入内核等待，兼顾吞吐与低延迟 | IDA 中常见 `RtlEnterCriticalSection` / `RtlLeaveCriticalSection` |
| **`Mutex`（互斥体）** | 内核分发器对象 | **支持跨进程命名** | 每次等待/释放均陷入内核；支持所有权归属与“遗弃检测（`WAIT_ABANDONED`）” | 常见于单实例锁：软件或恶意样本常用固定名称调用 `CreateMutexW` 防止重复运行 |
| **`Semaphore`（信号量）** | 内核分发器对象 | 支持跨进程命名 | 维护一个计数器，允许最多 `N` 个线程同时进入资源池（如线程池与连接池限流） | 常见于生产者-消费者队列的 `ReleaseSemaphore` |
| **`Event`（事件对象）** | 内核分发器对象 | 支持跨进程命名 | 纯粹的状态通知信号（分手动重置 `Manual-Reset` 与自动重置 `Auto-Reset` 两类） | 常用于工作线程唤醒或等待后台初始化完成 |

### 3. 实战代码：复现多线程竞态条件并用 `CRITICAL_SECTION` 修复

下面的本地教学实验同时启动 4 个工作线程，对同一个共享变量分别执行“无保护自增”和“临界区保护自增”，直观展示并发失控与同步修复的效果：

```c
// 文件名：thread_sync_lab.c
// 编译命令（Windows MSVC）：
//   cl /W4 /O2 thread_sync_lab.c /link kernel32.lib
#include <windows.h>
#include <stdio.h>

#define THREAD_COUNT 4
#define ITERATIONS   250000

// 共享全局计数器：一个无锁保护，一个由 CRITICAL_SECTION 保护
static volatile LONG g_unsafeCounter = 0;
static LONG          g_safeCounter   = 0;
static CRITICAL_SECTION g_cs;

// 工作线程入口函数（遵循 Win32 WINAPI / __stdcall 约定）
DWORD WINAPI WorkerThread(LPVOID lpParam) {
    DWORD workerId = *(DWORD*)lpParam;

    for (int i = 0; i < ITERATIONS; ++i) {
        // 1. 故意不加锁：读-改-写三步非原子，多线程并发时必然发生写覆盖
        LONG tmp = g_unsafeCounter;
        g_unsafeCounter = tmp + 1;

        // 2. 使用临界区保护共享变量：同一时刻仅允许一个线程进入
        EnterCriticalSection(&g_cs);
        g_safeCounter++;
        LeaveCriticalSection(&g_cs);
    }

    printf("[Worker %lu] Finished on TID = %lu\n", workerId, GetCurrentThreadId());
    return 0;
}

int main(void) {
    HANDLE hThreads[THREAD_COUNT] = { 0 };
    DWORD  workerIds[THREAD_COUNT] = { 1, 2, 3, 4 };

    // 初始化临界区（带 4000 次用户态自旋，降低轻度争用时的内核陷入频率）
    if (!InitializeCriticalSectionAndSpinCount(&g_cs, 4000)) {
        printf("[!] Failed to initialize CriticalSection.\n");
        return 1;
    }

    // 创建 4 个并发工作线程
    for (int i = 0; i < THREAD_COUNT; ++i) {
        hThreads[i] = CreateThread(
            NULL,            // 默认安全属性
            0,               // 默认线程栈大小（通常提交按需增长，保留 1MB）
            WorkerThread,    // 线程入口函数地址
            &workerIds[i],   // 传给线程的参数指针
            0,               // 创建后立即调度运行
            NULL             // 不单独保存输出 TID
        );
        if (hThreads[i] == NULL) {
            printf("[!] CreateThread[%d] failed, err = %lu\n", i, GetLastError());
            return 1;
        }
    }

    // 主线程挂起等待（Waiting 状态），直到全部 4 个线程句柄变为有信号状态
    WaitForMultipleObjects(THREAD_COUNT, hThreads, TRUE, INFINITE);

    // 回收所有线程句柄与临界区资源
    for (int i = 0; i < THREAD_COUNT; ++i) {
        CloseHandle(hThreads[i]);
    }
    DeleteCriticalSection(&g_cs);

    LONG expected = THREAD_COUNT * ITERATIONS;
    printf("\n[+] Expected total : %ld\n", expected);
    printf("[-] Unsafe counter : %ld (发生竞态丢数)\n", g_unsafeCounter);
    printf("[+] Safe counter   : %ld (临界区同步精确一致)\n", g_safeCounter);
    return 0;
}
```

Windows 环境运行后的典型输出示例：

```text
[Worker 2] Finished on TID = 11204
[Worker 1] Finished on TID = 8416
[Worker 4] Finished on TID = 15928
[Worker 3] Finished on TID = 6740

[+] Expected total : 1000000
[-] Unsafe counter : 418932 (发生竞态丢数)
[+] Safe counter   : 1000000 (临界区同步精确一致)
```

> [!TIP]
> **逆向视角衔接：用同步原语快速定位程序的关键共享状态与架构边界**
> 当你面对一个动辄几万个函数的二进制程序（如网络服务端、游戏客户端或未知样本）时，直接从 `main` 往里硬读非常低效。一个老练的逆向工程师会先在导入表交叉引用（Xrefs）中搜索 `EnterCriticalSection`、`CreateMutexW` 和 `WaitForSingleObject`：
> - 被 `EnterCriticalSection` 和 `LeaveCriticalSection` 夹在中间的内存读写，几乎 100% 指向程序最核心的**全局状态表、对象链表或网络收发队列**；
> - 传递给 `CreateMutexW` 的固定字符串（如 `Global\MyApp_SingleInstance_Mutex`），往往能直接揭示软件标识或恶意样本的互斥感染标记。

---

## 四、高阶抽象机制：纤程（Fiber）与作业对象（Job Object）

正如本集原视频简介特别指出的：Windows 不仅提供基础的进程与线程 API，还在它们之上构建了两大极易被初学者忽略的高阶原语——**纤程（Fiber）**与**作业对象（Job Object）**。

### 1. 纤程（Fiber）：用户态协作式“微线程”

标准线程由 Windows 内核采用**抢占式（Preemptive）**算法调度，开发者无法精确控制它在哪一条指令被打断，而且上下文切换必须经过内核态。**纤程（Fiber）** 则把调度权完全交还给应用程序：

- **协作式调度（Cooperative Scheduling）**：多个纤程寄宿在同一个操作系统线程内，内核根本不知道纤程的存在；当前纤程会一直独占线程执行，直到它主动调用 `SwitchToFiber(targetFiber)` 交出控制权。
- **零系统调用切换**：`SwitchToFiber` 是纯用户态函数，它只把当前非易失性寄存器（`RBX`、`RBP`、`RDI`、`RSI`、`R12–R15`、`RSP` 等）保存到当前纤程上下文结构体，更新 `TEB->NtTib.FiberData`（`gs:[0x20]`），然后恢复目标纤程的寄存器与栈指针。
- **典型应用场景**：数据库引擎（如 SQL Server 的纤程模式）、高并发异步协程框架，以及将早期基于 POSIX 协作式协程的程序移植到 Windows。

下面演示最精简的 Win32 纤程切换流程（主纤程与工作纤程在同一个 TID 内来回协作切换）：

```c
// 文件名：fiber_demo.c
// 编译命令（Windows MSVC）：
//   cl /W4 fiber_demo.c /link kernel32.lib
#include <windows.h>
#include <stdio.h>

static LPVOID g_mainFiber   = NULL;
static LPVOID g_workerFiber = NULL;

// 工作纤程入口函数
VOID CALLBACK WorkerFiberProc(LPVOID lpParam) {
    const char* msg = (const char*)lpParam;
    printf("[WorkerFiber] Step 1 on TID=%lu, msg=\"%s\"\n", GetCurrentThreadId(), msg);

    // 主动让出执行权，切回主纤程（纯用户态栈切换，无 syscall）
    SwitchToFiber(g_mainFiber);

    printf("[WorkerFiber] Step 2 resumed on TID=%lu, finishing.\n", GetCurrentThreadId());
    // 纤程结束前必须切回主纤程，否则若直接 return 会导致整个宿主线程退出！
    SwitchToFiber(g_mainFiber);
}

int main(void) {
    // 1. 必须先将当前普通线程转换为“主纤程”
    g_mainFiber = ConvertThreadToFiber(NULL);
    if (g_mainFiber == NULL) {
        return 1;
    }

    // 2. 创建新的工作纤程（为其分配独立用户态栈，但此时尚未执行）
    g_workerFiber = CreateFiber(0, WorkerFiberProc, (LPVOID)"Hello from Fiber");
    if (g_workerFiber == NULL) {
        ConvertFiberToThread();
        return 1;
    }

    printf("[MainFiber]   Before first switch, TID=%lu\n", GetCurrentThreadId());
    SwitchToFiber(g_workerFiber); // 切入工作纤程执行 Step 1

    printf("[MainFiber]   Back in main, switching again...\n");
    SwitchToFiber(g_workerFiber); // 切回工作纤程继续执行 Step 2

    // 3. 清理纤程资源并恢复为普通线程
    DeleteFiber(g_workerFiber);
    ConvertFiberToThread();
    printf("[MainFiber]   Cleaned up successfully.\n");
    return 0;
}
```

预期运行输出（注意所有阶段打印出的 `TID` 完全一致）：

```text
[MainFiber]   Before first switch, TID=12488
[WorkerFiber] Step 1 on TID=12488, msg="Hello from Fiber"
[MainFiber]   Back in main, switching again...
[WorkerFiber] Step 2 resumed on TID=12488, finishing.
[MainFiber]   Cleaned up successfully.
```

### 2. 作业对象（Job Object）：进程组的统一牢笼与生命周期管家

单个进程一旦派生出多级子进程（如 IDE 调用编译器、浏览器派生渲染进程、沙箱启动待测程序），如果主进程意外崩溃，子进程往往会变成无人管控的“孤儿进程”继续驻留内存。

Windows 通过内核对象 **作业对象（Job Object，`EJOB`）** 解决了进程组治理问题。从 Windows 8 开始还支持**嵌套作业（Nested Jobs）**，其核心能力包括：

- **生命周期联动**：设置 `JOB_OBJECT_LIMIT_KILL_ON_JOB_CLOSE` 标志后，一旦最后一个作业句柄被关闭（包括父进程崩溃由内核自动关闭句柄），内核会自动强制终止作业内的**所有子进程及其后代进程**。
- **资源硬配额**：限制整组进程的 CPU 时间片上限、最大同时活跃进程数（`ActiveProcessLimit`）与最大提交内存上限。
- **安全与 UI 沙箱限制**：禁止作业内进程访问剪贴板、切换桌面、关闭系统或向作业外窗口发送消息（`JOB_OBJECT_UILIMIT_*`），这正是 Chrome/Edge 浏览器沙箱与 Windows 容器（Silo）的基石组件之一。

工程实践中，为防止子进程在被加入作业前抢先创建孙进程，标准做法是先以 **`CREATE_SUSPENDED`（挂起状态）** 创建子进程，将其绑入作业后再调用 `ResumeThread`：

```c
// 关键工程范式：挂起创建 -> 绑定作业 -> 恢复运行（避免竞态逃逸）
HANDLE hJob = CreateJobObjectW(NULL, NULL);

JOBOBJECT_EXTENDED_LIMIT_INFORMATION jeli = { 0 };
// 父进程关闭作业句柄或意外退出时，自动清理全部子进程树
jeli.BasicLimitInformation.LimitFlags = JOB_OBJECT_LIMIT_KILL_ON_JOB_CLOSE;
SetInformationJobObject(hJob, JobObjectExtendedLimitInformation, &jeli, sizeof(jeli));

STARTUPINFOW si = { sizeof(si) };
PROCESS_INFORMATION pi = { 0 };
WCHAR cmdLine[] = L"notepad.exe";

// 先以 CREATE_SUSPENDED 挂起创建，防止子进程在加入 Job 前抢跑
if (CreateProcessW(NULL, cmdLine, NULL, NULL, FALSE,
                   CREATE_SUSPENDED, NULL, NULL, &si, &pi)) {
    AssignProcessToJobObject(hJob, pi.hProcess); // 将子进程纳入作业管控
    ResumeThread(pi.hThread);                    // 放行主线程开始执行

    // 后续只需关闭 hJob，即可确保该进程树被内核统一回收
    CloseHandle(pi.hThread);
    CloseHandle(pi.hProcess);
}
```

> [!TIP]
> **逆向与蓝队防御视角：纤程与作业对象的攻防两面性**
> - **纤程检测意识**：因为纤程切换不调用 `CreateThread`，不会触发内核的线程创建回调（`PsSetCreateThreadNotifyRoutine`），部分规避型加载器会尝试用 `ConvertThreadToFiber` + `CreateFiber` + `SwitchToFiber` 来运行内存代码。现代蓝队与 EDR 不仅监控线程创建，还会结合内存页属性审计（检测执行流是否落入无磁盘文件映射的私有可执行内存）与调用栈回溯来识别异常纤程执行。
> - **作业对象与沙箱分析**：当你逆向浏览器渲染进程或企业沙箱时，若发现目标进程无法启动子进程、无法读写全局剪贴板，很大概率是因为它处于 `ActiveProcessLimit = 1` 且开启了 `JOB_OBJECT_UILIMIT_*` 的严格作业对象约束之下。

---

## 五、从系统底层通往安全监控：内核回调与下节预告

理解了 `EPROCESS`、`ETHREAD` 与句柄表的关系后，我们就能一眼看穿现代 Windows 安全监控工具（如 Sysmon、EDR、反作弊内核驱动）的工作原理——它们并不在用户态逐个轮询进程，而是在内核态向操作系统注册了三类核心**内核通知回调（Kernel Callbacks）**：

| 内核注册接口 | 触发时机 | 对应 Sysmon 遥测事件 | 核心防御用途 |
| :--- | :--- | :--- | :--- |
| **`PsSetCreateProcessNotifyRoutineEx`** | 任意进程创建或退出时 | Event ID 1（进程创建） | 记录完整父子进程树、命令行与镜像路径，甚至在创建阶段拦截违规进程 |
| **`PsSetCreateThreadNotifyRoutine`** | 任意本地或远程线程创建时 | Event ID 8（远程线程创建） | 捕获跨进程注入产生的异常远程线程起始地址 |
| **`ObRegisterCallbacks`** | 任意进程尝试打开进程/线程句柄时 | Event ID 10（跨进程句柄访问） | 实时检查并剥离高危访问掩码（如移除 `PROCESS_VM_WRITE`、`PROCESS_VM_READ`） |

然而，这里浮现出一个极其深刻的安全问题：如果攻击者已经拿到了管理员（`Administrator`）甚至 `SYSTEM` 权限，是否就能肆无忌惮地打开安全软件、`lsass.exe` 或系统核心服务的句柄？如果某些内核子系统（例如内存压缩或 Linux 兼容层）压根不需要笨重的 `PEB` 和 `ntdll.dll`，Windows 又该如何表示它们？

这正是下一课 **《Windows 特殊进程类型深度解析》** 要揭晓的核心答案：受保护进程（PP/PPL）、最小进程（Minimal Process）、微进程（Pico Process）以及基于硬件虚拟化的信任小程序（Trustlet）。

---

## 课后动手小练习

### 练习 1：僵尸进程对象与句柄引用计数辨析
假设进程 A 调用 `OpenProcess(PROCESS_QUERY_LIMITED_INFORMATION, FALSE, pidB)` 获取了进程 B 的句柄 `hB`。随后：
1. 场景一：进程 A 立刻调用 `CloseHandle(hB)`，进程 B 会被终止吗？为什么？
2. 场景二：进程 A **没有**关闭 `hB`，但进程 B 自己执行完毕退出了。此时在内核视角中，进程 B 的用户态内存与 `EPROCESS` 结构体分别处于什么状态？

<details><summary>点击查看参考答案与解析</summary>

1. **场景一：进程 B 不会被终止。**
   - `CloseHandle(hB)` 只是删除了进程 A 句柄表中的一条表项，并将内核对象 `EPROCESS(B)` 的**句柄计数与引用计数减 1**。只要进程 B 内部仍有活跃线程在执行，操作系统本身仍持有对 `EPROCESS(B)` 的引用，进程 B 会照常运行。要想强制结束目标进程，必须拥有 `PROCESS_TERMINATE` 权限并显式调用 `TerminateProcess`。
2. **场景二：进程 B 退化为“僵尸内核对象”。**
   - 当进程 B 的所有线程退出后，内核会立刻回收进程 B 的**用户态虚拟地址空间**、关闭进程 B 自己持有的全部句柄，并将其进程对象置为“有信号（Signaled）”状态（以唤醒正在 `WaitForSingleObject(hB)` 的等待者）。
   - 但是，由于进程 A 仍未关闭 `hB`，`EPROCESS(B)` 的内核引用计数尚未归零，因此 `EPROCESS` 结构体本身（含退出码 `ExitCode` 等少量元数据）会继续滞留在内核池内存中，直到进程 A 调用 `CloseHandle(hB)` 或进程 A 自身退出后才会被彻底释放。

</details>

### 练习 2：反汇编实战场景中的同步原语辨认
你在静态逆向一个未知 Windows 客户端样本时，在入口初始化函数附近看到如下两个 API 调用：
- 调用 A：`CreateMutexW(NULL, TRUE, L"Global\\SyncClient_v2_8F3A")`，紧接着调用 `GetLastError()` 并与 `0xB7`（`ERROR_ALREADY_EXISTS`）做比较，如果相等则直接调用 `ExitProcess(0)`。
- 调用 B：在工作线程高频循环内反复成对调用 `EnterCriticalSection(&g_lock)` 和 `LeaveCriticalSection(&g_lock)`。

请分别解释这两处同步原语的工程目的，以及为什么调用 A 不能替换为 `CRITICAL_SECTION`。

<details><summary>点击查看参考答案与解析</summary>

1. **调用 A 的工程目的：实现跨进程的“单实例防重复启动”机制。**
   - `CreateMutexW` 创建了一个位于内核对象命名空间（`\BaseNamedObjects\SyncClient_v2_8F3A`）的**具名互斥体**。当程序第一次启动时创建成功，`GetLastError()` 返回 `0`；如果用户或调度脚本再次启动同一程序，内核发现同名互斥体已存在，仍返回有效句柄，但会把线程 `TEB->LastErrorValue` 设为 `ERROR_ALREADY_EXISTS (183 / 0xB7)`，程序据此主动退出，避免双开冲突。
   - **为何不能替换为 `CRITICAL_SECTION`**：临界区（`CRITICAL_SECTION`）完全依赖当前进程私有地址空间内的结构体，**不支持命名且无法跨进程共享**，因此只能用于同一进程内多线程同步，无法跨进程协调单实例。
2. **调用 B 的工程目的：保护进程内高频读写的共享数据结构。**
   - 高频循环中如果使用内核级 `Mutex`，每次加锁/解锁都要陷入 Ring 0 触发系统调用，吞吐量会急剧下降；而 `CRITICAL_SECTION` 在无线程争用时纯在用户态通过原子操作完成加锁，性能高出数倍至数十倍。

</details>

### 练习 3：纤程与作业对象的关键坑点分析
请思考并回答以下两个在编写底层工具时极易踩坑的问题：
1. 在 `fiber_demo.c` 的工作纤程函数 `WorkerFiberProc` 末尾，为什么不能直接写 `return;` 结束，而必须显式调用 `SwitchToFiber(g_mainFiber)`？
2. 使用作业对象管控子进程时，如果先按默认参数（不加 `CREATE_SUSPENDED`）调用 `CreateProcessW`，紧接着下一行再调用 `AssignProcessToJobObject`，可能引发什么安全或稳定性隐患？

<details><summary>点击查看参考答案与解析</summary>

1. **工作纤程直接 `return` 会导致整个宿主线程提前终止。**
   - Windows 创建纤程时，其栈底的返回封装逻辑会调用 `ExitThread`。因为所有纤程共享同一个 OS 线程，工作纤程一旦直接返回，内核会直接终止整个宿主线程，主纤程后续的清理逻辑（甚至整个单线程进程）都会被迫中断。因此工作纤程结束前必须先 `SwitchToFiber` 切回调度者（主纤程），再由主纤程调用 `DeleteFiber` 安全销毁工作纤程的栈与上下文。
2. **存在竞态逃逸风险（Race Condition Escape）。**
   - 若子进程启动时未挂起，在父进程调用 `CreateProcessW` 返回与执行下一行 `AssignProcessToJobObject` 之间的几毫秒窗口内，子进程可能已经抢先运行并派生出了孙进程。待父进程将子进程纳入作业时，早先派生的孙进程**并不会被追溯加入该作业**，从而逃脱 `JOB_OBJECT_LIMIT_KILL_ON_JOB_CLOSE` 与资源配额约束。使用 `CREATE_SUSPENDED` 冻结子进程主线程，完成绑定后再 `ResumeThread`，是消除这一时间窗口的标准做法。

</details>

<!-- NEXT_STEP_NAV_START -->
---

> ⬅️ 上一课：本课起点（[查看通关向导](../../../LEARNING-PATH.md)） ｜ 📖 [本课目录](./README.md) ｜ ➡️ 下一课：[Windows 特殊进程类型深度解析：PP/PPL、Minimal、Pico 与 T…](./02-windows-internals-special-process-types-explained.md)
