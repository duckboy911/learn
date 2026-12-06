# LoadLibrary 进程加载架构与 Win32 API 底层剖析（Simple C++ DLL Injector Source Code Tutorial）

> 📍 **当前位置**：[首页](../../../README.md) › [🧭 通关向导](../../../LEARNING-PATH.md) › [阶段 5](../../README.md) › [方向目录](../README.md) › [5.6.4 Windows 模块加载、注入与检测机制](./README.md) › 第 2 / 10 课

> | 项目 | 内容 |
> | :--- | :--- |
> | **所属阶段** | [阶段 5：细分方向进阶（6 大方向全深度展开）](../../README.md) |
> | **所属课程** | [5.6.4 Guided Hacking — DLL Injection 进程注入与内存操作](./README.md)（第 2 / 10 课） |
> | **原视频 / 课程直达** | [YouTube 原视频：Simple C++ DLL Injector Source Code Tutorial](https://www.youtube.com/watch?v=PZLhlWUmMs0&list=PLImnJ48zGs7M&index=2) |
> | **时长 / 章节范围** | 12:29（本专题第 2 课：经典 `LoadLibrary` 加载链路底层机理） |
> | **前置知识** | 本专题第 1 课《DLL Injection Methods Explained》、C++ 指针与 RAII 资源管理、Win32 句柄（`HANDLE`）与错误处理（`GetLastError`）基础 |
> | **资料溯源与严谨度标注** | 基于本集原视频元数据与对应核心逆向技术原理编写，原样本逐帧细节与偏移请对照原视频；本文从 Windows 系统编程、静态/动态逆向识别与蓝队防御视角剖析经典 `LoadLibrary` 链路，不提供针对外部进程的注入工具代码，实操采用本地无害单进程 ABI 实验与缓解策略审计程序。 |

## 本节学习目标

1. 理解经典 `LoadLibrary` 跨进程加载模型所依赖的四个核心 Win32 API（`OpenProcess`、`VirtualAllocEx`、`WriteProcessMemory`、`CreateRemoteThread`）在内核安全边界上的职责分工。
2. 掌握同架构进程共享 `kernel32.dll` 虚拟基址（`KnownDLLs`）的原理，以及 `LoadLibraryW` 与 `LPTHREAD_START_ROUTINE` 的 ABI 兼容机制与 x64 返回值截断现象。
3. 识别并规避 C++ DLL 编程中的典型陷阱：**Loader Lock 死锁**、相对路径歧义、UTF-16 字节长度计算错误、WoW64 位数不匹配与句柄泄漏。
4. 掌握经典 `LoadLibrary` 加载特征的静态逆向识别方法，并学会用 `GetProcessMitigationPolicy` 审计宿主进程的抗未签名 DLL 能力。

## 核心英文术语对照表

| 英文术语 | 中文含义 | 本课核心理解 |
| :--- | :--- | :--- |
| **HANDLE** | 系统对象句柄 | 进程句柄表中的索引值，代表内核对象（进程、线程、文件等）的受控访问凭证 |
| **Process Access Rights** | 进程访问权限掩码 | 申请进程句柄时声明的最小权限位集合，由内核安全参考监视器（SRM）强制校验 |
| **VirtualAllocEx** | 跨进程虚拟内存分配 API | 向内核请求在指定进程地址空间中保留（Reserve）并提交（Commit）虚拟内存页 |
| **WriteProcessMemory** | 跨进程内存写入 API | 通过内核临时切换目标地址空间上下文，将缓冲区字节安全拷贝到目标虚拟地址 |
| **CreateRemoteThread** | 远程线程创建 API | 请求操作系统在指定进程中初始化线程内核对象并按给定入口与参数启动调度 |
| **LPTHREAD_START_ROUTINE** | 线程入口函数指针类型 | 标准 Win32 线程回调签名：`DWORD WINAPI ThreadProc(LPVOID lpParam)` |
| **LoadLibraryA / LoadLibraryW** | 动态库加载 API（ANSI / UTF-16） | 调用 `ntdll!LdrLoadDll` 将磁盘 DLL 映射到当前进程并触发 `DllMain` 初始化 |
| **KnownDLLs** | 系统已知 DLL 机制 | Windows 启动时预创建的系统节对象集合，使同架构进程共享 `kernel32.dll` 等基址 |
| **Loader Lock** | 加载器全局互斥锁 | `ntdll` 保护 PEB 模块链表与初始化一致性的关键临界区，在 `DllMain` 执行期间持有 |
| **WoW64** | 64 位系统上的 32 位兼容子系统 | 为 32 位程序提供独立虚拟视图与 `SysWOW64` 模块映射，与 64 位原生进程隔离 |
| **RAII** | 资源获取即初始化 | C++ 核心范式，通过对象析构函数自动释放 `HANDLE` 或内存页，杜绝异常路径泄漏 |

---

## 一、经典 `LoadLibrary` 跨进程加载链路的系统架构剖析

原视频剖析了 Windows 上最经典的五阶段 `LoadLibrary` 加载链路。为从系统安全与逆向视角厘清原理，我们不编写外部进程注入工具，而是通过架构流程图拆解其在**调用方 → 内核安全边界 → 目标进程**间的完整流转：

```mermaid
flowchart TD
    S0["前置环节：只读进程快照检索 PID (CreateToolhelp32Snapshot + Process32FirstW/NextW)"] --> S1["阶段 1：目标进程句柄申请 (OpenProcess)"]
    S1 --> Gate1{"内核安全校验 (Access Token / MIC / PPL)"}
    Gate1 -- "权限不足或受 PPL 保护" --> Deny["内核拒绝并返回 ACCESS_DENIED"]
    Gate1 -- "校验通过并签发句柄" --> S2["阶段 2：分配数据缓冲页 (VirtualAllocEx / PAGE_READWRITE)"]
    S2 --> S3["阶段 3：写入完整 DLL 路径字符串 (WriteProcessMemory)"]
    S3 --> S4["阶段 4：以 LoadLibraryW 为入口创建线程 (CreateRemoteThread)"]
    S4 --> S5["阶段 5：目标进程执行 Windows Loader (ntdll!LdrLoadDll)"]
    S5 --> S6["PE 映射、重定位、IAT 修复与 DllMain 回调"]
    S6 --> S7["线程退出与资源回收 (释放缓冲页并 CloseHandle)"]
```

### 前置只读环节：按进程名枚举目标 PID（Toolhelp32 快照）

原视频在进入 `OpenProcess` 之前，第一步先演示了如何通过纯只读的 **Toolhelp32 快照 API** 由进程文件名检索目标 PID（同样也是编写合法任务管理器与诊断工具的通用方法）：

1. 调用 `CreateToolhelp32Snapshot(TH32CS_SNAPPROCESS, 0)` 获取当前系统所有活动进程的只读快照（该标志下第 2 参数会被忽略，传 `0` 即可）；需注意该函数失败返回 **`INVALID_HANDLE_VALUE`** 而非 `NULL`。
2. 声明 `PROCESSENTRY32W pe{};` 并**务必在遍历前初始化 `pe.dwSize = sizeof(PROCESSENTRY32W)`**，否则 `Process32FirstW` 会直接失败。
3. 通过 `Process32FirstW` / `Process32NextW` 逐项迭代，用不区分大小写的 `_wcsicmp(pe.szExeFile, targetName)` 比对可执行文件名（`szExeFile` 仅含文件名如 `notepad.exe`，不含完整路径），命中后读取 `pe.th32ProcessID`。
4. 遍历结束后立即对快照句柄调用 `CloseHandle`（或交由 RAII 包装类托管），杜绝内核句柄泄漏。

### 四个核心 Win32 API 的内核契约解析

1. **权限边界门卫（`OpenProcess`）**：向对象管理器申请目标进程 `HANDLE`。内核安全参考监视器（SRM）会校验访问令牌、DACL、完整性级别（MIC）及受保护进程标记（PPL）。最小权限原则下，滥用 `PROCESS_ALL_ACCESS` 是审计中的高危异常信号。
2. **数据缓冲分配（`VirtualAllocEx`）**：因跨进程指针互不通用，必须在目标地址空间为路径字符串分配缓冲页。该页仅存放纯文本，保护属性只需 `PAGE_READWRITE`，绝不需执行权限。
3. **跨页表拷贝（`WriteProcessMemory`）**：底层调用 `NtWriteVirtualMemory`，由内存管理器借助 `KeStackAttachProcess` 临时挂接目标页表完成字节拷贝。UTF-16 宽字符路径长度需包含结尾 `\0`（即 `(wcslen + 1) * sizeof(wchar_t)` 字节）。
4. **线程调度触发（`CreateRemoteThread`）**：内核创建新线程对象与栈帧，将 `LoadLibraryW` 设为入口、缓冲页地址设为唯一参数，调度后即在目标空间触发原生加载流程。

> [!TIP]
> **逆向视角衔接**：在 IDA Pro / Ghidra 静态审计时，若连续出现 `OpenProcess`、`VirtualAllocEx`、`WriteProcessMemory`、`CreateRemoteThread` 四联调用，可直接定位第 4 参数（`lpStartAddress`）：指向 `LoadLibraryA/W` 为标准 DLL 加载型，指向新分配可执行页则为独立 Shellcode 执行型。

---

## 二、深入底层：为什么 `LoadLibraryW` 可以充当线程入口？

### 1. 同架构共享基址（`KnownDLLs` 与启动期 ASLR）

Windows 每次开机为 `ntdll.dll`、`kernel32.dll` 等系统 DLL 随机化一次基址，但在**单次开机周期内，所有同架构进程共享相同映射基址**以通过写时复制复用物理页。因此同架构下查到的 `LoadLibraryW` 虚拟地址跨进程一致；但跨越 32 位（WoW64）与 64 位进程边界时该假设立即失效。

### 2. 签名与调用约定兼容（ABI 对照）

```text
线程入口标准签名 (LPTHREAD_START_ROUTINE):
  DWORD   WINAPI ThreadProc   ( LPVOID  lpThreadParameter );
  ^^^^^   ^^^^^^                ^^^^^^
  32位返回 调用约定              1个指针参数

动态库加载签名 (LoadLibraryW):
  HMODULE WINAPI LoadLibraryW ( LPCWSTR lpLibFileName );
  ^^^^^^^ ^^^^^^                ^^^^^^^
  指针返回 调用约定              1个指针参数

==================== 底层 ABI 寄存器 / 栈布局对照 ====================
[x86 32位 (__stdcall)]
  参数传递 : 唯一 4 字节指针压栈 [ESP+4]，由被调用方 ret 4 平衡栈
  返回值   : EAX (32位 DWORD 与 32位 HMODULE 宽度完全一致)

[x64 64位 (Microsoft x64 Fastcall)]
  参数传递 : 唯一 8 字节指针放入 RCX 寄存器，调用方预留 32 字节 Shadow Space
  返回值   : RAX (完整 64位 HMODULE)
  *** 关键陷阱 ***: 线程退出时内核仅将 RAX 低 32 位 (EAX) 存为线程退出码 DWORD!
                    因此 64 位下调用 GetExitCodeThread 会截断 HMODULE 高 32 位!
```

两者在调用约定、单指针参数传递与栈平衡上完全一致，因此系统可平稳启动线程；但在 64 位下，**`GetExitCodeThread` 仅保留 `RAX` 低 32 位，会截断 64 位 `HMODULE`**。

> [!WARNING]
> **常见坑点与避坑指南**：
> 1. **Loader Lock 死锁**：`DllMain` 执行期间持有全局 Loader Lock，内部调用 `LoadLibrary`、`WaitForSingleObject` 或 `MessageBox` 极易死锁；重逻辑必须移至导出函数或无等待异步线程。
> 2. **相对路径与字符宽度陷阱**：务必先用 `GetFullPathNameW` 转为绝对路径防范 `ERROR_MOD_NOT_FOUND` 与搜索顺序劫持，UTF-16 字节数别漏乘 `sizeof(wchar_t)` 和结尾 `\0`。
> 3. **句柄泄漏**：用 C++ RAII 类托管 `HANDLE`，防止异常分支漏调 `CloseHandle`。

---

## 三、本地安全实操：规范编写测试 DLL 与 ABI / 缓解策略验证实验

本实验完全在**本地单进程内部**运行，安全验证四项核心机理：编写无死锁 `DllMain`、`GetFullPathNameW` 绝对路径规范化、本进程 `CreateThread(LoadLibraryW)` 复现 x64 退出码截断现象，以及 `GetProcessMitigationPolicy` 安全策略审计。

### 代码 1：符合安全规范的本地教学 DLL（`safe_demo_dll.cpp`）

```cpp
// safe_demo_dll.cpp - 遵循微软 Loader Lock 规范的极简教学 DLL
#define _WIN32_WINNT 0x0A00
#include <windows.h>
#include <atomic>

// 使用原子变量记录模块初始化状态，避免在 DllMain 中使用重型互斥锁
static std::atomic<int> g_attachCount{ 0 };

// 导出无害状态查询函数，供宿主程序在加载完成后安全调用
extern "C" __declspec(dllexport) int __stdcall QueryDemoModuleState() {
    return g_attachCount.load();
}

// 规范的 DllMain：绝不在此调用 LoadLibrary、等待子线程或执行复杂 I/O
BOOL APIENTRY DllMain(HMODULE hModule, DWORD reason, LPVOID reserved) {
    (void)reserved;

    switch (reason) {
    case DLL_PROCESS_ATTACH:
        // 禁用 DLL_THREAD_ATTACH / DLL_THREAD_DETACH 回调，降低锁竞争与性能开销
        // 注意：微软官方文档禁止在链接静态 CRT（/MT）的 DLL 中调用此 API，编译时必须使用动态 CRT（/MD）
        DisableThreadLibraryCalls(hModule);
        // 仅执行极轻量的原子计数更新
        g_attachCount.fetch_add(1);
        break;

    case DLL_PROCESS_DETACH:
        // 清理轻量级状态标记
        g_attachCount.store(0);
        break;
    }
    return TRUE;
}
```

### 代码 2：本地 ABI 兼容性验证与进程缓解策略审计程序（`abi_and_mitigation_lab.cpp`）

```cpp
// abi_and_mitigation_lab.cpp - 本地单进程 ABI 签名验证、RAII 句柄管理与缓解策略审计
#define _WIN32_WINNT 0x0A00
#include <windows.h>
#include <io.h>
#include <fcntl.h>
#include <cstdio>
#include <iostream>
#include <iomanip>
#include <string>

// RAII 句柄包装类：确保任意退出路径均自动调用 CloseHandle，防止句柄泄漏
class ScopedHandle {
public:
    explicit ScopedHandle(HANDLE h = nullptr) noexcept : handle_(h) {}
    ~ScopedHandle() { reset(); }

    // 禁止拷贝，避免同一内核句柄被重复关闭（Double Close）
    ScopedHandle(const ScopedHandle&) = delete;
    ScopedHandle& operator=(const ScopedHandle&) = delete;

    HANDLE get() const noexcept { return handle_; }
    bool valid() const noexcept {
        return handle_ != nullptr && handle_ != INVALID_HANDLE_VALUE;
    }

    void reset(HANDLE newHandle = nullptr) noexcept {
        if (valid()) {
            CloseHandle(handle_);
        }
        handle_ = newHandle;
    }

private:
    HANDLE handle_;
};

// 审计当前进程的现代 Windows 进程缓解策略（蓝队/安全开发检查项）
static void AuditCurrentProcessMitigations() {
    std::wcout << L"\n=== 4. 当前进程安全缓解策略审计 (GetProcessMitigationPolicy) ===\n";

    PROCESS_MITIGATION_BINARY_SIGNATURE_POLICY sigPolicy{};
    if (GetProcessMitigationPolicy(
            GetCurrentProcess(),
            ProcessSignaturePolicy,
            &sigPolicy,
            sizeof(sigPolicy))) {
        std::wcout << L"[CIG 二进制签名策略] MicrosoftSignedOnly: "
                   << (sigPolicy.MicrosoftSignedOnly ? L"已启用 (阻断未签名第三方 DLL)" : L"未启用")
                   << L" | StoreSignedOnly: "
                   << (sigPolicy.StoreSignedOnly ? L"已启用" : L"未启用") << L"\n";
    }

    PROCESS_MITIGATION_DYNAMIC_CODE_POLICY dynPolicy{};
    if (GetProcessMitigationPolicy(
            GetCurrentProcess(),
            ProcessDynamicCodePolicy,
            &dynPolicy,
            sizeof(dynPolicy))) {
        std::wcout << L"[ACG 动态代码策略]   ProhibitDynamicCode: "
                   << (dynPolicy.ProhibitDynamicCode ? L"已启用 (禁止匿名可执行内存)" : L"未启用")
                   << L"\n";
    }
}

int wmain() {
    // 将标准输出/错误流切换为 UTF-16 模式，避免 MSVC 默认 "C" locale 下 std::wcout 输出中文触发 failbit 截断
    _setmode(_fileno(stdout), _O_U16TEXT);
    _setmode(_fileno(stderr), _O_U16TEXT);

    // 1. 将相对文件名规范化为绝对路径，避免 DLL 搜索路径歧义
    wchar_t fullPath[MAX_PATH]{};
    DWORD pathLen = GetFullPathNameW(L"safe_demo_dll.dll", MAX_PATH, fullPath, nullptr);
    if (pathLen == 0 || pathLen >= MAX_PATH) {
        std::wcerr << L"GetFullPathNameW 失败，错误码: " << GetLastError() << L"\n";
        return 1;
    }

    // 计算包含结尾 L'\0' 的准确 UTF-16 字节长度
    const size_t byteSize = (static_cast<size_t>(pathLen) + 1) * sizeof(wchar_t);
    std::wcout << L"=== 1. 路径规范化与缓冲区长度核验 ===\n";
    std::wcout << L"绝对路径: " << fullPath << L"\n";
    std::wcout << L"字符数(不含\\0): " << pathLen << L" | 所需 UTF-16 字节数: " << byteSize << L"\n\n";

    // 2. 获取当前进程中 kernel32.dll 导出的 LoadLibraryW 地址
    // 注意：GetProcAddress 的函数名参数固定为 ASCII 窄字符串，不可加 L 前缀
    HMODULE hKernel32 = GetModuleHandleW(L"kernel32.dll");
    FARPROC pLoadLibraryW = hKernel32 ? GetProcAddress(hKernel32, "LoadLibraryW") : nullptr;
    if (!pLoadLibraryW) {
        std::wcerr << L"解析 kernel32!LoadLibraryW 失败，错误码: " << GetLastError() << L"\n";
        return 1;
    }

    std::wcout << L"=== 2. 查验 KnownDLLs 导出入口地址 ===\n";
    std::wcout << L"kernel32.dll 基址 : 0x" << std::hex << reinterpret_cast<uintptr_t>(hKernel32) << L"\n";
    std::wcout << L"LoadLibraryW 地址 : 0x" << reinterpret_cast<uintptr_t>(pLoadLibraryW) << std::dec << L"\n\n";

    // 3. 本地单进程 ABI 实验：将 LoadLibraryW 作为 LPTHREAD_START_ROUTINE 交给本进程新线程执行
    std::wcout << L"=== 3. 单进程验证 LoadLibraryW 与 LPTHREAD_START_ROUTINE 的 ABI 兼容性 ===\n";
    auto threadEntry = reinterpret_cast<LPTHREAD_START_ROUTINE>(pLoadLibraryW);
    DWORD threadId = 0;

    // 使用 RAII 托管线程句柄（注意 CreateThread 失败返回 nullptr）
    ScopedHandle hThread(CreateThread(
        nullptr,     // 默认安全属性
        0,           // 默认栈大小
        threadEntry, // 线程入口：LoadLibraryW
        fullPath,    // 唯一指针参数：指向本进程内的 DLL 绝对路径
        0,           // 立即运行
        &threadId
    ));

    if (!hThread.valid()) {
        std::wcerr << L"CreateThread 失败，错误码: " << GetLastError() << L"\n";
        return 1;
    }

    // 等待线程完成 LoadLibraryW 调用并退出
    WaitForSingleObject(hThread.get(), INFINITE);

    // 对比“32位线程退出码”与“真实的 64位 HMODULE 基址”
    DWORD truncatedExitCode = 0;
    GetExitCodeThread(hThread.get(), &truncatedExitCode);

    HMODULE hActualModule = GetModuleHandleW(L"safe_demo_dll.dll");
    std::wcout << L"工作线程 TID             : " << threadId << L"\n";
    std::wcout << L"GetExitCodeThread(32位)  : 0x" << std::hex << truncatedExitCode << L"\n";
    std::wcout << L"真实 GetModuleHandleW    : 0x" << reinterpret_cast<uintptr_t>(hActualModule) << std::dec << L"\n";

    if (hActualModule) {
        using QueryStateFn = int(__stdcall*)();
        auto pQuery = reinterpret_cast<QueryStateFn>(
            GetProcAddress(hActualModule, "QueryDemoModuleState")
        );
        if (pQuery) {
            std::wcout << L"导出函数 QueryDemoModuleState() 返回: " << pQuery() << L"\n";
        }
        // 清理卸载测试模块
        FreeLibrary(hActualModule);
    }

    // 4. 审计本进程安全缓解策略
    AuditCurrentProcessMitigations();
    return 0;
}
```

### 编译与本地运行输出示例

在 Windows 的 **x64 Native Tools Command Prompt for VS** 中编译并运行（`/utf-8` 避免中文 Windows 代码页下的源码编码错误，DLL 必须添加 `/MD` 使用动态 CRT，因静态 CRT `/MT` 依赖线程通知管理每线程状态而禁止调用 `DisableThreadLibraryCalls`）：

```bat
cl /utf-8 /EHsc /MD /LD safe_demo_dll.cpp /Fe:safe_demo_dll.dll
cl /utf-8 /EHsc abi_and_mitigation_lab.cpp /Fe:abi_and_mitigation_lab.exe
abi_and_mitigation_lab.exe
```

本地教学实验参考输出（注：内存地址受系统启动期 ASLR 影响，以下为 64 位 Windows 教学示例输出，重点观察截断前后低 32 位完全一致的现象）：

```text
=== 1. 路径规范化与缓冲区长度核验 ===
绝对路径: C:\labs\safe_demo_dll.dll
字符数(不含\0): 25 | 所需 UTF-16 字节数: 52

=== 2. 查验 KnownDLLs 导出入口地址 ===
kernel32.dll 基址 : 0x7ffa8c120000
LoadLibraryW 地址 : 0x7ffa8c141a80

=== 3. 单进程验证 LoadLibraryW 与 LPTHREAD_START_ROUTINE 的 ABI 兼容性 ===
工作线程 TID             : 18420
GetExitCodeThread(32位)  : 0x5c300000
真实 GetModuleHandleW    : 0x7ffa5c300000
导出函数 QueryDemoModuleState() 返回: 1

=== 4. 当前进程安全缓解策略审计 (GetProcessMitigationPolicy) ===
[CIG 二进制签名策略] MicrosoftSignedOnly: 未启用 | StoreSignedOnly: 未启用
[ACG 动态代码策略]   ProhibitDynamicCode: 未启用
```

观察输出：`GetExitCodeThread` 返回 `0x5c300000`，而真实 64 位基址是 `0x7ffa5c300000`，高 32 位被直接截断，与第二节的 ABI 推导完全吻合。

> [!TIP]
> **逆向视角衔接**：规范 DLL 的 `DllMain` 通常仅调用 `DisableThreadLibraryCalls` 并快速返回。分析陌生 DLL 时，应同步检查**导出表（Export Table）**、**TLS 回调（`.tls`）**及异步派发的工作线程入口，避免遗漏核心逻辑。

---

## 四、从理解原理到防御加固：开发与蓝队视角

1. **宿主程序加固（开发侧）**：对高敏感客户端启用二进制签名策略（CIG）拒绝未签名 DLL；启动早期调用 `SetDefaultDllDirectories(LOAD_LIBRARY_SEARCH_SYSTEM32)` 并强制绝对路径加载；核心业务状态坚持**服务端权威校验**。
2. **蓝队分析视角**：经典 `LoadLibrary` 链路具备高辨识度——跨进程写内存/创建线程句柄申请、远程线程起始地址落在 `LoadLibrary*` 以及非预期模块载入均易于观测。下一课（Manual Mapping）将进一步剖析绕过系统加载器的技术原理及其暴露的新型内存取证特征。

---

## 课后动手小练习

### 练习 1：64 位 ABI 截断与模块基址获取
在 64 位 Windows 上，为什么 `GetExitCodeThread` 拿到的值不能直接传给 `FreeLibrary`？如何安全获取真实 64 位 `HMODULE`？

<details><summary>点击查看参考答案与解析</summary>

x64 下 `LoadLibraryW` 将 64 位基址存入 `RAX`，但 `DWORD` 线程退出码仅截留低 32 位（`EAX`），传入 `FreeLibrary` 会因无效地址失败。本进程内应调用 `GetModuleHandleW` 获取完整 64 位句柄；外部审计场景应通过 `CreateToolhelp32Snapshot(TH32CS_SNAPMODULE, pid)` 读取完整 `modBaseAddr`。

</details>

### 练习 2：Loader Lock 死锁排错
某同学在 `DllMain(DLL_PROCESS_ATTACH)` 中创建子线程后立即 `WaitForSingleObject` 等待其完成初始化，导致 `LoadLibraryW` 永久卡死。请简述死锁环路与修复方法。

<details><summary>点击查看参考答案与解析</summary>

- **死锁环路**：主线程在 `LoadLibraryW` 内持有全局 **Loader Lock** 进入 `DllMain` 并阻塞等待子线程；新子线程启动前必须先获取同一个 **Loader Lock** 以派发 `DLL_THREAD_ATTACH`，双方互等形成永久死锁。
- **修复方法**：严禁在 `DllMain` 中等待线程同步对象，应将耗时初始化移至独立导出函数，在 `LoadLibraryW` 返回后再由宿主调用。

</details>

### 练习 3：缓解策略（CIG）效果推演
若测试进程启用了 `PROCESS_MITIGATION_BINARY_SIGNATURE_POLICY`（`MicrosoftSignedOnly = 1`），加载未签名的本地 `safe_demo_dll.dll` 会发生什么？

<details><summary>点击查看参考答案与解析</summary>

内核代码完整性检查会直接拒绝映射未签名 DLL，`LoadLibraryW` 返回 `NULL`（常见错误码 `ERROR_INVALID_IMAGE_HASH`），模块无法进入地址空间。对安全敏感主进程开启 CIG、将第三方扩展隔离至低权限子进程，是成熟的纵深防御实践。

</details>

<!-- NEXT_STEP_NAV_START -->
---

> ⬅️ 上一课：[Windows 动态链接库注入原理解析与方法全景](./01-dll-injection-methods-explained.md) ｜ 📖 [本课目录](./README.md) ｜ ➡️ 下一课：[手工映射加载原理与 Windows PE 加载器机制](./03-manual-mapping-dll-injection-tutorial-how-to-manual-map-1o.md)
