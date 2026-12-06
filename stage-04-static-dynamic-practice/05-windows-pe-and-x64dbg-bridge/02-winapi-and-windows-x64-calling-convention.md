# 第 2 课：Windows API 核心机制、句柄、PEB/TEB 与 Windows x64 调用约定（RCX/RDX/R8/R9）（WinAPI Essentials, Handles, TEB/PEB & Windows x64 Calling Convention）

> 📍 **当前位置**：[首页](../../README.md) › [🧭 通关向导](../../LEARNING-PATH.md) › [阶段 4](../README.md) › [4.5 Windows PE / WinAPI / x64dbg 过渡](./README.md) › 第 2 / 4 课

> | 项目 | 内容 |
> | :--- | :--- |
> | **所属阶段** | [阶段 4：系统化静态/动态分析 + Windows PE/x64dbg 过渡 + 刷题通关](../README.md) |
> | **所属课程** | [4.5 Windows PE 格式、WinAPI 与 x64dbg 动态调试过渡（衔接阶段 5）](./README.md)（第 2 / 4 课） |
> | **原视频 / 课程直达** | [Microsoft Learn：x64 Calling Convention 官方规范](https://learn.microsoft.com/en-us/cpp/build/x64-calling-convention) ｜ [x64dbg 官方项目主页](https://x64dbg.com) |
> | **时长 / 范围** | 衔接专题（4.5 第 2 讲：WinAPI、句柄、PEB/TEB 与 x64 ABI） |
> | **前置知识** | 第 1 课 Windows PE 文件格式（IAT/EAT/ImageBase）、阶段 2 x86-64 汇编与 Linux System V AMD64 调用约定、用户态/内核态基本概念 |
> | **资料溯源与严谨度标注** | 本课为阶段 4 至阶段 5 的核心衔接教材，依据 Microsoft Learn 官方《x64 Software Conventions》《Windows API》及公开 Windows 内部机制文档编写；文中 C/MSVC x64 汇编对照严格符合 Windows x64 ABI 规范，Python 调用栈校验与 API 断点解码脚本已在本地实测验证，示例均为无害本地教学模型。 |

---

## 本节学习目标

学完本课后，你将能够：

1. 清晰描绘 Windows 从用户态到内核态的标准调用链（**Win32 Subsystem DLL → `ntdll.dll` → `syscall` → `ntoskrnl.exe`**），掌握核心系统 DLL 分工以及 **`A` / `W` 字符集后缀**和 **`Ex` 扩展版本**的逆向规律。
2. 理解 **句柄（Handle）** 的内核对象隔离模型，熟练区分 `INVALID_HANDLE_VALUE`、`NULL` 与 `GetLastError()`，并建立高频 WinAPI 的蓝队行为分类速查直觉。
3. 精准掌握 **Windows x64 调用约定（Microsoft x64 ABI）**——前 4 个参数寄存器（**`RCX / RDX / R8 / R9`**）、**32 字节 Shadow Space（Home Space）**、16 字节栈对齐法则以及易失/非易失寄存器列表，彻底消除从 Linux（`RDI / RSI`）切换过来时的看错参数陷阱。
4. 看懂 **TEB（Thread Environment Block）** 与 **PEB（Process Environment Block）** 的段寄存器定位方式（x64 `GS:[0x60]` / x86 `FS:[0x30]`），理解 `BeingDebugged` 标志与 `PEB_LDR_DATA` 已加载模块链表在调试检测与动态 API 解析分析中的意义。
5. 能够对照反汇编代码或调试器栈窗口，准确还原多参数 WinAPI 调用（如 7 参数的 `CreateFileW`）的每一个参数与 UTF-16LE 宽字符串内容。

---

## 核心英文术语对照表

| 英文术语 | 中文含义 | 本课核心理解 |
| :--- | :--- | :--- |
| **Win32 API (WinAPI)** | Windows 应用程序编程接口 | 微软官方公开的用户态函数集合，封装在 `kernel32.dll`、`user32.dll`、`advapi32.dll` 等系统动态库中 |
| **Native API (`ntdll.dll`)** | 原生系统接口 | 位于用户态最底层的系统库，所有 Win32 API 最终都会汇聚到 `ntdll.dll` 的 `Nt*`/`Zw*` 函数，再通过 `syscall` 陷入内核 |
| **ANSI (`*A`) vs. Wide (`*W`)** | 窄字符版与宽字符版 API | Windows 内核原生使用 UTF-16LE（双字节 `wchar_t`）；`*A` 版本内部通常会把字符串转码为宽字符后再转调 `*W` 版本 |
| **Handle (`HANDLE`)** | 内核对象句柄 | 进程私有句柄表的安全索引值，用来间接引用文件、进程、线程、注册表键等内核对象，避免用户态直接操作内核指针 |
| **Microsoft x64 Calling Convention** | Windows x64 调用约定 | Windows 64 位统一使用的 ABI：前 4 个整数/指针参数经 `RCX/RDX/R8/R9` 传递，第 5 个及以后参数经栈传递，且调用方必须预留 Shadow Space |
| **Shadow Space (Home Space)** | 影子空间（32 字节归位区） | 调用方在每次 `call` 前必须在栈顶额外预留的 32 字节（`0x20`）空间，供被调函数溢写保存前 4 个寄存器参数 |
| **Volatile vs. Non-Volatile** | 易失与非易失寄存器 | 易失寄存器可被被调函数自由改写；非易失寄存器（Windows x64 含 `RBX/RBP/RDI/RSI/R12-R15`）必须由被调函数保存并原样恢复 |
| **16-Byte Stack Alignment** | 16 字节栈对齐 | 执行 `call` 指令前 `RSP` 必须是 16 的倍数；`call` 压入 8 字节返回地址后，进入函数瞬间 `RSP % 16 == 8` |
| **TEB (Thread Environment Block)** | 线程环境块 | 每个线程独享的用户态数据结构，存放线程 ID、栈边界、`LastErrorValue` 以及指向 PEB 的指针；x64 由 `GS` 段指向 |
| **PEB (Process Environment Block)** | 进程环境块 | 每个进程独享的用户态核心档案袋，记录 `BeingDebugged`、模块基址、命令行参数及已加载 DLL 链表（`Ldr`） |
| **`PEB_LDR_DATA`** | 加载器模块链表结构 | 由 `PEB.Ldr` 指向，包含 `InMemoryOrderModuleList` 等双向循环链表，可遍历进程内所有已加载 DLL 的基址与路径 |
| **WoW64** | 64 位系统上的 32 位兼容层 | Windows 32-bit on Windows 64-bit 子系统；在 64 位 Windows 上运行 32 位 PE32 程序时，仍使用 32 位调用约定与 `FS:[0x30]` |

---

## 一、Windows API 分层架构：一次 `CreateFileW` 调用如何跨越用户态与内核态？

在 Linux 下，glibc 的 `open()`、`read()` 往往只需寥寥几行封装就直接触发 `syscall` 进入内核；而在 Windows 下，微软出于向后兼容与稳定抽象的考虑，明确禁止普通应用程序直接硬编码系统调用号（因为 Windows 系统调用号甚至会在不同小版本更新之间变化！）。因此，Windows 构建了一套清晰的**多层 DLL 代理架构**。

让我们通过下面这张时序图，追踪一次最普通的只读打开文件调用 `CreateFileW` 所走过的完整路径：

```mermaid
sequenceDiagram
    participant App as "用户程序 (.exe)"
    participant K32 as "kernel32.dll"
    participant KBase as "kernelbase.dll"
    participant Ntdll as "ntdll.dll (Native API)"
    participant Kernel as "ntoskrnl.exe (Ring 0 内核)"

    App->>K32: 1. 通过 IAT 调用 CreateFileW(路径, GENERIC_READ, ...)
    K32->>KBase: 2. 轻量转发至 kernelbase!CreateFileW
    KBase->>Ntdll: 3. 校验参数并构造路径对象，调用 NtCreateFile
    Ntdll->>Kernel: 4. 装入系统调用号至 EAX，执行 syscall 进入内核态
    Kernel-->>Ntdll: 5. I/O 管理器创建文件内核对象并在句柄表登记，返回 NTSTATUS
    Ntdll-->>KBase: 6. sysret 返回用户态
    KBase-->>App: 7. 若成功返回 HANDLE；若失败写入 TEB.LastErrorValue 并返回 -1
```

### 1.1 逆向必识的 Windows 核心系统 DLL 版图

第 1 课我们学会了查看 PE 文件的导入表（IAT）。看到不同的系统 DLL 名称，你在看反汇编之前就应该能迅速定位程序的功能版图：

| 系统 DLL 名称 | 核心职责 | 高频代表 API |
| :--- | :--- | :--- |
| **`kernel32.dll` / `kernelbase.dll`** | 文件 I/O、内存管理、进程/线程生命周期、动态加载库 | `CreateFileW`, `ReadFile`, `VirtualAlloc`, `VirtualProtect`, `LoadLibraryW`, `GetProcAddress`, `CreateProcessW` |
| **`user32.dll`** | 图形窗口、消息循环、弹窗、剪贴板、键盘/鼠标输入 | `MessageBoxW`, `CreateWindowExW`, `FindWindowW`, `GetAsyncKeyState`, `SetWindowsHookExW` |
| **`advapi32.dll`** | 注册表操作、Windows 服务管理、账户权限、经典加密接口 | `RegOpenKeyExW`, `RegSetValueExW`, `OpenSCManagerW`, `OpenProcessToken`, `CryptDecrypt` |
| **`ws2_32.dll`** | Winsock 底层 TCP/UDP 套接字通信（类似 Linux socket） | `WSAStartup`, `socket`, `connect`, `send`, `recv` |
| **`wininet.dll` / `winhttp.dll`** | 高层 HTTP/HTTPS/FTP 客户端请求 | `InternetOpenW`, `InternetOpenUrlW`, `WinHttpOpen`, `WinHttpSendRequest` |
| **`bcrypt.dll` / `crypt32.dll`** | 现代加密（CNG）、证书校验、DPAPI 数据加解密 | `BCryptDecrypt`, `CryptUnprotectData`, `CertVerifyCertificateChainPolicy` |
| **`ntdll.dll`** | 用户态最底层原生接口、堆管理、异常处理、`syscall` 桩 | `NtCreateFile`, `NtAllocateVirtualMemory`, `NtQueryInformationProcess`, `RtlDecompressBuffer` |

### 1.2 读懂 WinAPI 的“命名密码”与类型别名

Windows C/C++ 文档里充满了全大写的类型宏和看似神秘的函数后缀，其实只要记住三条规律就能轻松解码：

1. **`A` 后缀 vs `W` 后缀**：
   - `CreateFileA`（ANSI）：接收单字节字符串 `const char*`（`LPCSTR`）。
   - `CreateFileW`（Wide / Unicode）：接收 **UTF-16LE 双字节宽字符串** `const wchar_t*`（`LPCWSTR`），在内存中每个英文字符后面都紧跟着一个 `0x00` 字节（例如 `"C:"` 存储为 `43 00 3A 00`）。
   - 微软内核内部全面使用 UTF-16LE，因此几乎所有 `*A` 函数内部做的第一件事，都是把 ANSI 字符串转码成 UTF-16LE，再调用对应的 `*W` 函数！
2. **`Ex` 后缀**：代表 Extended（扩展版），通常是微软在不破坏老软件兼容性的前提下，为旧 API 增加更多标志参数后的升级版（例如 `RegOpenKeyW` → `RegOpenKeyExW`、`VirtualAlloc` → `VirtualAllocEx`）。
3. **常见 Win32 数据类型速查**（特别注意 64 位下 `DWORD` 依然是 32 位！）：
   - `BYTE` = 1 字节无符号整数（`uint8_t`）；`WORD` = 2 字节（`uint16_t`）；**`DWORD` = 4 字节（`uint32_t`）**；`QWORD` / `ULONGLONG` = 8 字节（`uint64_t`）。
   - `SIZE_T` / `ULONG_PTR` / `PVOID` / `LPVOID` / `HANDLE` = 指针宽度（32 位下为 4 字节，**64 位下为 8 字节**）。
   - `LPSTR` (`char*`)、`LPCSTR` (`const char*`)、`LPWSTR` (`wchar_t*`)、`LPCWSTR` (`const wchar_t*`)。
   - `BOOL` = 4 字节 `int`（非 0 为真，0 为假）；`NTSTATUS` = 4 字节内核状态码（`0x00000000` 为 `STATUS_SUCCESS`，最高位为 1 如 `0xC0000005` 表示错误）。

> [!TIP]
> **逆向视角衔接：下 API 断点时应该断 `*A`、`*W` 还是 `ntdll!Nt*`？**
> 在下一课使用 x64dbg 调试时，如果你不知道程序到底调用了 `CreateFileA` 还是 `CreateFileW`，优先对 **`kernelbase!CreateFileW`** 下断点——因为无论目标代码调 `CreateFileA` 还是 `CreateFileW`，最终都会汇流到 `kernelbase!CreateFileW`！而如果在蓝队高级分析中怀疑程序为了规避常规检测直接调用了原生 API，把断点继续下沉到 **`ntdll!NtCreateFile`** 就能将所有经由 `ntdll` 的文件打开请求一网打尽。

---

## 二、句柄（Handle）与 Windows 高频 API 行为图谱

### 2.1 句柄到底是什么？

在 Linux 里，打开文件返回一个小整数文件描述符（`fd = 3`）；在 Windows 里，类似的概念被推广到了几乎所有系统资源——文件、目录、注册表键、进程、线程、互斥体（Mutex）、事件、窗口、文件映射——统称为 **内核对象（Kernel Object）**，而用户态程序拿到的凭证就是 **句柄（`HANDLE`）**。

从安全架构上看，**句柄不是内存地址指针**，而是当前进程私有**句柄表（Handle Table）**中的一个索引偏移（在 Windows 上通常是 4 的倍数，如 `0x00000000000000B4`）。当程序把句柄传给 `ReadFile(hFile, ...)` 时，内核会在内核态查表，验证该进程是否拥有该句柄的 `FILE_READ_DATA` 权限，再由内核代为操作底层对象。这种设计彻底隔离了用户态对内核对象结构的直接读写。

逆向读反编译代码时，务必留意两个极易混淆的失败返回值约定：
- 多数返回 `HANDLE` 的 API（如 `OpenProcess`、`CreateMutexW`）失败时返回 **`NULL`（`0`）**；
- 但 `CreateFileW` 等少数历史 API 失败时返回的是 **`INVALID_HANDLE_VALUE`（即 `(HANDLE)-1`，64 位为 `0xFFFFFFFFFFFFFFFF`）**！所以在反汇编中看到 `cmp rax, -1` 紧接 `je error_branch`，往往正是 `CreateFileW` 的错误分支。
- 无论哪类 Win32 API 失败，程序随后常调用 `GetLastError()` 获取详细错误码（例如 `5` = `ERROR_ACCESS_DENIED`、`2` = `ERROR_FILE_NOT_FOUND`）；而 `GetLastError()` 极其轻量，它根本不需要陷入内核，只是直接读取当前线程 **TEB 偏移 `0x68`** 处的 `LastErrorValue`！

### 2.2 蓝队静态分诊：高频 WinAPI 行为分类速查

在阶段 5 的软件审计与蓝队样本分析中，组合观察 IAT 中的 API 序列，往往几秒钟就能推断出程序的核心行为模式：

| 行为类别 | 典型 API 组合 | 防御/逆向审计重点 |
| :--- | :--- | :--- |
| **文件读写与释放** | `CreateFileW` → `WriteFile` / `ReadFile` → `CloseHandle` | 关注目标路径（如 `%TEMP%`、`%APPDATA%`）及访问权限掩码 |
| **注册表配置与持久化审计** | `RegOpenKeyExW` / `RegCreateKeyExW` → `RegSetValueExW` / `RegQueryValueExW` | 审计是否读写启动项键（如 `...\CurrentVersion\Run`）或系统策略键 |
| **虚拟内存权限变更** | `VirtualAlloc` → `VirtualProtect` | 重点审计是否分配或修改内存页为 **`PAGE_EXECUTE_READWRITE`（`0x40`, RWX）**——合法 JIT 引擎或加壳解压器常见该模式 |
| **动态库与函数解析** | `LoadLibraryW` → `GetProcAddress` | 识别运行期按名称动态解析隐藏的外部 API |
| **网络外联** | `WinHttpOpen` → `WinHttpConnect` → `WinHttpSendRequest` | 提取硬编码域名、IP、URI 路径、User-Agent 与请求头 |
| **环境与调试状态检测** | `IsDebuggerPresent`、`CheckRemoteDebuggerPresent`、`GetTickCount64` | 识别软件保护或样本分析中的反调试/反沙箱检查逻辑 |

---

## 三、核心重头戏：Windows x64 调用约定（RCX/RDX/R8/R9 与 32 字节 Shadow Space）

如果你刚刚学完阶段 2 和 4.1–4.3 的 Linux x86-64（System V AMD64）逆向，接下来这一节**价值千金**——因为 90% 从 Linux 转向 Windows 64 位逆向的学习者，第一个月踩过最痛的坑几乎全是**把两套调用约定混为一谈**！

### 3.1 System V AMD64（Linux）vs Microsoft x64（Windows）终极对照表

| 比较维度 | Linux / macOS（System V AMD64 ABI） | Windows 64 位（Microsoft x64 ABI） | 极易踩坑点 |
| :--- | :--- | :--- | :--- |
| **整数/指针前 N 个参数** | 前 **6** 个：`RDI, RSI, RDX, RCX, R8, R9` | 前 **4** 个：**`RCX, RDX, R8, R9`** | **切记：Windows 前 4 个参数没有 RDI/RSI！** |
| **浮点前 N 个参数** | 前 8 个：`XMM0` ~ `XMM7`（独立计数） | 前 4 个：`XMM0` ~ `XMM3`（**与整数按槽位对应**！） | Windows 若第 1 参为整数、第 2 参为 `double`，则放 `RCX` 和 `XMM1`（跳过 `XMM0`） |
| **更多参数存放位置** | 第 7 个起依次压栈 | 第 5 个起依次放在 Shadow Space 之上（`[RSP+0x20]` 起） | Windows 第 5 个参数不是 `[RSP+0x00]`！ |
| **返回值寄存器** | `RAX`（128 位扩展 `RDX:RAX`）；浮点 `XMM0` | `RAX`；浮点 `XMM0` | 一致 |
| **Shadow Space（影子空间）** | **无**（但存在栈下方 128 字节 Red Zone） | **强制要求 32 字节（`0x20`）**（无 Red Zone） | 即使调用 0 参数函数，Caller 也必须预留 32 字节！ |
| **易失寄存器（Caller-Saved）** | `RAX, RCX, RDX, RSI, RDI, R8-R11` | `RAX, RCX, RDX, R8-R11`（以及 `XMM0-XMM5`） | 函数调用后这些寄存器值不可信任 |
| **非易失寄存器（Callee-Saved）** | `RBX, RBP, RSP, R12-R15` | `RBX, RBP, RSP, ` **`RDI, RSI`**, `R12-R15`（以及 `XMM6-XMM15`） | **惊天反转：`RDI` 和 `RSI` 在 Windows x64 下必须被保存恢复！** |
| **栈对齐要求** | `call` 前 `RSP % 16 == 0` | `call` 前 `RSP % 16 == 0` | 一致；进入函数第一条指令时 `RSP % 16 == 8` |

### 3.2 彻底搞懂“32 字节 Shadow Space”与神秘的 `sub rsp, 0x28`

初看 Windows x64 反汇编时，你一定会疑惑：为什么几乎每个普通函数一进来就是 `sub rsp, 0x28` 或 `sub rsp, 0x48`？那个多出来的 `8` 是哪来的？这正是 **Shadow Space（`0x20`）+ 16 字节栈对齐（`0x08`）** 共同作用的数学结果：

1. **为什么非要预留 32 字节 Shadow Space？**
   Microsoft x64 规定：凡是执行 `call` 调用子函数的**调用者（Caller）**，必须在栈顶为被调函数留出 32 字节（4 个 8 字节槽位）的“归位区（Home Space）”。被调函数拥有这 32 字节的绝对支配权——比如在 Debug 编译模式下，编译器会在函数开头顺手执行：
   ```nasm
   mov qword ptr [rsp+8],  rcx   ; 把第1参数 RCX 存进 Shadow Space #1（供调试器读取）
   mov qword ptr [rsp+10h], rdx  ; 把第2参数 RDX 存进 Shadow Space #2
   mov qword ptr [rsp+18h], r8   ; 把第3参数 R8  存进 Shadow Space #3
   mov qword ptr [rsp+20h], r9   ; 把第4参数 R9  存进 Shadow Space #4
   ```
   而在可变参数函数（如 `printf`）中，把 4 个寄存器参数溢写进这 32 字节后，它们正好与紧挨在 `[rsp+28h]` 之后的第 5、6、7 个栈参数**无缝拼接成一块连续内存数组**，让 `va_list` 指针只需简单递增即可遍历全部参数！
2. **为什么是 `sub rsp, 0x28` 而不是 `0x20`？**
   - 当外部调用本函数时，外部保证 `call` 前 `RSP % 16 == 0`；
   - `call` 指令压入 8 字节返回地址，所以进入本函数第一条指令时 `RSP % 16 == 8`（**不对齐了**）；
   - 如果本函数没有 `push rbp`（非叶函数且不开帧指针），它只需要再向下分配 **`0x20`（Shadow Space）+ `0x08`（补齐 16 字节对齐）= `0x28`**！此时 `RSP % 16` 重新归零，本函数就能安全地继续 `call` 其他 WinAPI 了。
   - 若本函数需要调用一个 7 参数函数（额外需要 3 个栈参数 = `3 × 8 = 0x18` 字节），且入口处没有 `push` 保存非易失寄存器，那么 **`0x20`（Shadow Space）+ `0x18`（第 5~7 参）= `0x38`** 本身加上 8 字节返回地址就已达到 `0x40`（`0x40 % 16 == 0`），直接 **`sub rsp, 0x38`** 即可满足 16 字节对齐（按 8 字节槽位累加时，为了对齐最多只需要补 `0x08` 字节，绝不会为了对齐补 `0x10`）。如果反汇编中看到 **`sub rsp, 0x48`**，多出的 `0x10` 字节是函数额外分配的局部变量或编译器预留槽位（`0x48 + 0x08 = 0x50`，仍为 16 的倍数）；而若函数开头先执行了 1 次 `push`（此时 `8 + 8 = 0x10` 已对齐），再分配 `0x38` 参数区时则需补 `0x08` 对齐，即 **`sub rsp, 0x40`**。

### 3.3 精准栈帧图解：7 参数 `CreateFileW` 在 `call` 前后的内存坐标

请把下面这张 ASCII 栈帧图刻进脑海——它直接决定了你下一课在 x64dbg 里能否准确读出 API 的第 5、6、7 个参数：

```text
高地址 (Higher Memory Addresses)
+---------------------------------------------------------------+
|  ... 调用者 (Caller) 的局部变量与保存的非易失寄存器 ...         |
+---------------------------------------------------------------+
|  Arg7: hTemplateFile          = NULL (0x0000000000000000)     |  <-- call 前 [RSP+0x30] | call 后 [RSP+0x38]
+---------------------------------------------------------------+
|  Arg6: dwFlagsAndAttributes   = FILE_ATTRIBUTE_NORMAL (0x80)  |  <-- call 前 [RSP+0x28] | call 后 [RSP+0x30]
+---------------------------------------------------------------+
|  Arg5: dwCreationDisposition  = OPEN_EXISTING (0x03)          |  <-- call 前 [RSP+0x20] | call 后 [RSP+0x28]
+===============================================================+
|  Shadow Space #4 (8 字节, 预留给 R9  / Arg4)                   |  <-- call 前 [RSP+0x18] | call 后 [RSP+0x20]
+---------------------------------------------------------------+
|  Shadow Space #3 (8 字节, 预留给 R8  / Arg3)                   |  <-- call 前 [RSP+0x10] | call 后 [RSP+0x18]
+---------------------------------------------------------------+
|  Shadow Space #2 (8 字节, 预留给 RDX / Arg2)                   |  <-- call 前 [RSP+0x08] | call 后 [RSP+0x10]
+---------------------------------------------------------------+
|  Shadow Space #1 (8 字节, 预留给 RCX / Arg1)                   |  <-- call 前 [RSP+0x00] | call 后 [RSP+0x08]
+===============================================================+  <-- call 前 RSP (16字节对齐)
|  Return Address (由 call 指令自动压入的 8 字节返回地址)         |  <-- call 后 [RSP+0x00]
+---------------------------------------------------------------+  <-- 刚进入 CreateFileW 瞬间的 RSP (mod 16 == 8)
低地址 (Lower Memory Addresses)

同时寄存器中存放前 4 个参数：
  RCX = Arg1 (lpFileName:           L"C:\Lab\demo.txt" 的指针)
  RDX = Arg2 (dwDesiredAccess:      0x80000000 = GENERIC_READ)
  R8  = Arg3 (dwShareMode:          0x00000001 = FILE_SHARE_READ)
  R9  = Arg4 (lpSecurityAttributes: 0x00000000 = NULL)
```

### 3.4 教学示例对照：从 C 源码到 MSVC x64 反汇编

下面是一段极简、无害的本地教学 C 代码，仅用于演示只读打开一个本地文本文件并立刻关闭句柄：

```c
// 文件名：demo_open.c（Windows MSVC x64 教学示例，无害只读模型）
#include <windows.h>

int main(void) {
    // 调用 7 参数 WinAPI：前 4 参走 RCX/RDX/R8/R9，后 3 参走 Shadow Space 上方的栈槽
    HANDLE hFile = CreateFileW(
        L"C:\\Lab\\demo.txt",    // Arg1: UTF-16LE 宽字符串路径
        GENERIC_READ,            // Arg2: 0x80000000 只读权限
        FILE_SHARE_READ,         // Arg3: 0x00000001 允许其他进程共享读
        NULL,                    // Arg4: 默认安全属性
        OPEN_EXISTING,           // Arg5: 0x00000003 仅当文件存在时打开
        FILE_ATTRIBUTE_NORMAL,   // Arg6: 0x00000080 普通文件属性
        NULL                     // Arg7: 无模板文件句柄
    );

    if (hFile != INVALID_HANDLE_VALUE) {
        CloseHandle(hFile);      // 归还内核句柄，防止句柄泄漏
        return 0;
    }
    return 1;
}
```

经过 MSVC x64 优化编译（`cl /O2 demo_open.c`）后，对应的典型 x86-64 反汇编（Intel 语法）如下，注意观察每一个参数如何装填以及栈空间如何对齐：

```nasm
main proc
    sub     rsp, 48h                           ; 分配 0x48 字节栈帧：0x20(Shadow) + 0x18(第5~7参) + 0x10(局部变量/编译器预留槽位)
                                               ; 加上入口压栈的 8 字节返回地址，0x48 + 0x08 = 0x50 (16 的倍数；若无额外槽位则 38h 本身已对齐)
    xor     r9d, r9d                           ; Arg4 (R9)  = NULL (对 32 位寄存器清零会自动零扩展高 32 位)
    mov     qword ptr [rsp+30h], 0             ; Arg7       = NULL，写入 call 前 [rsp+0x30]
    mov     dword ptr [rsp+28h], 80h           ; Arg6       = FILE_ATTRIBUTE_NORMAL (0x80)，写入 [rsp+0x28]
    mov     dword ptr [rsp+20h], 3             ; Arg5       = OPEN_EXISTING (3)，写入 [rsp+0x20]（紧贴 Shadow Space 之上！）
    lea     rcx, [rip + 0x10B4]                ; Arg1 (RCX) = 指向 .rdata 中 L"C:\Lab\demo.txt" 的有效地址
    lea     r8d, [r9+1]                        ; Arg3 (R8)  = 1 (FILE_SHARE_READ，编译器巧用 lea 省字节)
    mov     edx, 80000000h                     ; Arg2 (RDX) = 0x80000000 (GENERIC_READ)
    call    qword ptr [rip + __imp_CreateFileW]; 通过第 1 课学过的 IAT 槽位间接调用 CreateFileW

    cmp     rax, -1                            ; 检查返回值 RAX 是否等于 INVALID_HANDLE_VALUE (-1)
    je      short open_failed                  ; 若打开失败则跳转到返回 1 分支

    mov     rcx, rax                           ; Arg1 (RCX) = 成功返回的 hFile 句柄
    call    qword ptr [rip + __imp_CloseHandle]; 调用 CloseHandle(hFile)（仍复用已分配好的 Shadow Space）
    xor     eax, eax                           ; 返回值 EAX = 0 (表示成功)
    add     rsp, 48h                           ; 平衡栈帧
    ret

open_failed:
    mov     eax, 1                             ; 返回值 EAX = 1 (表示失败)
    add     rsp, 48h                           ; 平衡栈帧
    ret
main endp
```

### 3.5 补充速览：遇到 32 位 Windows 程序（WoW64 / PE32）怎么办？

虽然现代 Windows 应用主流已是 64 位，但在阶段 4.4（OST 2013）和阶段 5 的部分传统样本中，你仍会频繁遇到 32 位 PE32 程序。记住四大经典 32 位调用约定即可轻松应对：

- **`__stdcall`（32 位 WinAPI 默认标准！）**：参数**全部从右向左压栈**，由**被调函数**用 `ret N`（如 `ret 1Ch`）清理栈参数！
- **`__cdecl`（C 运行库默认）**：参数从右向左压栈，由**调用者**在 `call` 后执行 `add esp, N` 清理栈（因此支持 `printf` 等变参函数）。
- **`__fastcall`**：前 2 个参数走 `ECX`、`EDX`，其余从右向左压栈，被调函数清栈。
- **`__thiscall`（MSVC C++ 成员函数默认）**：对象 `this` 指针固定通过 **`ECX`** 传入，其余参数压栈，被调函数清栈。

> [!WARNING]
> **常见坑点与避坑指南**
> 1. **绝对不要混淆 `call` 之前与 `call` 之后的栈偏移！** 在调用者内部看到准备第 5 个参数写向 `[rsp+0x20]`；一旦你按 F7 步入被调函数或直接对 API 入口下断点命中，因为 `call` 刚刚把 8 字节返回地址压到了 `[rsp+0x00]`，此时第 5 个参数的位置已经变成了 **`[rsp+0x28]`**！
> 2. **不要把 `RDI`/`RSI` 当成 Windows x64 参数！** 当你在 Windows x64 函数开头看到 `push rdi; push rsi` 时，不要以为它要传参——那是因为 Windows 把它俩划为**非易失寄存器**，函数自己想拿它们当局部变量用之前，必须先压栈保存，退出前再 `pop` 恢复。
> 3. **警惕 `movaps` 崩溃（16 字节对齐铁律）**：Windows 的许多系统 DLL（包括 `ntdll` 和图形/C 运行库函数）在内部大量使用要求 16 字节对齐的 SSE 指令（如 `movaps xmmword ptr [rsp+30h], xmm6`）。只要某处手写汇编少算了 8 字节对齐，程序就会在看似无辜的系统 API 内部直接触发访问违规异常。

---

## 四、Windows 运行时内省中枢：TEB 与 PEB 结构精讲

学完了 API 与调用约定，最后一块衔接第 1 课与阶段 5 的关键拼图，就是 Windows 进程/线程在用户态自带的“身份证档案袋”——**TEB（Thread Environment Block）** 与 **PEB（Process Environment Block）**。

### 4.1 段寄存器直通车：`GS:[0x60]` 与 `FS:[0x30]`

在 64 位 Windows 上，操作系统始终将当前线程的 **TEB 基址** 绑定在 `GS` 段寄存器上；而在 32 位（含 WoW64）Windows 上，则绑定在 `FS` 段寄存器上。逆向工程师务必熟记下面这几个经典偏移：

| 数据项 | 64 位 Windows（`GS` 段） | 32 位 Windows（`FS` 段） | 逆向含义 |
| :--- | :--- | :--- | :--- |
| **当前线程 TEB 自指针** | `gs:[0x30]` | `fs:[0x18]` | 指向当前线程自身的 `TEB` 结构基址 |
| **当前进程 PEB 指针** | **`gs:[0x60]`** | **`fs:[0x30]`** | **全场最高频线索！直接拿到进程 `PEB` 地址** |
| **`LastErrorValue`** | `gs:[0x68]` | `fs:[0x34]` | `GetLastError()` 直接读取的就是这个 32 位值 |
| **线程栈底 / 栈限（低地址边界）** | `gs:[0x08]` / `gs:[0x10]` | `fs:[0x04]` / `fs:[0x08]` | `StackBase` 与 `StackLimit`，用于栈边界检查 |

### 4.2 解剖 PEB：它如何串起反调试识别与第 1 课的导出表（EAT）？

沿着 `gs:[0x60]` 拿到 `PEB` 指针后，我们来看看 64 位 `PEB` 中最常出现在逆向分析里的核心字段与模块链表关系：

```text
GS:[0x60]
   |
   v
+-------------------------------------------------------------------+
|  PEB (64-bit Process Environment Block)                           |
+-------------------------------------------------------------------+
|  +0x000  InheritedAddressSpace / ReadImageFileExecOptions         |
|  +0x002  BeingDebugged (1 字节)  <--- 调试器附加时由内核置为 1 !   |
|  +0x010  ImageBaseAddress        <--- 当前 EXE 的真实 ASLR 基址    |
|  +0x018  Ldr (PEB_LDR_DATA*)     ------------------------+        |
|  +0x020  ProcessParameters       (命令行、当前目录、环境变量)      |
|  +0x0BC  NtGlobalFlag (4 字节)   <--- 调试创建进程时常为 0x70      |
+----------------------------------------------------------|--------+
                                                           v
                                   +--------------------------------+
                                   |  PEB_LDR_DATA                  |
                                   +--------------------------------+
                                   |  +0x10 InLoadOrderModuleList   |
                                   |  +0x20 InMemoryOrderModuleList |-----+
                                   |  +0x30 InInitializationOrder...|     |
                                   +--------------------------------+     |
                                                                          v
         双向循环链表 (LIST_ENTRY: Flink / Blink) 串联所有已加载模块：
   +-----------------------------+      +-----------------------------+      +-----------------------------+
   | LDR_DATA_TABLE_ENTRY #1     | ---> | LDR_DATA_TABLE_ENTRY #2     | ---> | LDR_DATA_TABLE_ENTRY #3     |
   |  FullDllName: demo.exe      | <--- |  FullDllName: ntdll.dll     | <--- |  FullDllName: kernel32.dll  |
   |  DllBase: 0x7FF6A1000000    |      |  DllBase: 0x7FF8B2000000    |      |  DllBase: 0x7FF8B0A00000    |
   +-----------------------------+      +-----------------------------+      +-----------------------------+
                                                                                            |
                                                                     拿到 kernel32 的 DllBase 后，结合第 1 课的
                                                                     PE 头 -> DataDirectory[0] 导出表 (EAT)，
                                                                     即可不依赖 IAT 查出任意导出的 WinAPI 地址！
```

理解了上面这张结构关系图，两类在阶段 5 逆向分析中频繁遇见的经典代码模式就会瞬间变得通透：

1. **蓝队识别“基础反调试检查”**：
   Windows 官方函数 `IsDebuggerPresent()` 的底层实现其实就只有短短三条指令：
   ```nasm
   mov     rax, qword ptr gs:[60h]    ; 获取当前进程的 PEB 指针
   movzx   eax, byte ptr [rax+2]      ; 读取 PEB->BeingDebugged (1=正被调试, 0=未被调试)
   ret                                ; 直接返回结果
   ```
   有些加壳程序或保护方案不会直接导入 `IsDebuggerPresent`（怕留在 IAT 里太显眼），而是直接把上面前两条指令**内联**写进自己的代码逻辑里，或者检查 `PEB + 0xBC` 处的 `NtGlobalFlag`（在调试器启动新进程时，Windows 堆管理器默认会设置 `FLG_HEAP_ENABLE_TAIL_CHECK | FLG_HEAP_ENABLE_FREE_CHECK | FLG_HEAP_VALIDATE_PARAMETERS`，按位或结果恰好为 `0x70`）。以后只要在 Ghidra 或 x64dbg 中看到读取 `gs:[0x60]` 偏移 `+0x02` 或 `+0xBC`，你就立刻能准确标注：“此处存在调试环境状态检测！”

2. **蓝队识别“无 IAT 动态 API 解析（PEB Walk）”**：
   回忆第 1 课留下的伏笔：如果一个位置无关代码片段或加壳解压器没有导入表（IAT），它怎么找到 `LoadLibraryA` 和 `GetProcAddress` 呢？路径完全闭环了：
   - 第一步：通过 `gs:[0x60]` 找到 `PEB`，取 `+0x18` 的 `Ldr`；
   - 第二步：遍历 `InMemoryOrderModuleList` 链表，通过比对模块名（或模块名哈希）定位 `kernel32.dll` 对应的 `DllBase`；
   - 第三步：从 `DllBase` 开始，按第 1 课讲的 PE 结构解析 `e_lfanew` → `DataDirectory[0]` 导出表（`AddressOfNames` / `AddressOfNameOrdinals` / `AddressOfFunctions`），最终拿到目标 WinAPI 的真实内存地址。
   在蓝队审计中，发现这种 `gs:[0x60]` → `+0x18` → `+0x20` 的连续指针解引用链路，就是**动态 API 解析**的黄金指纹！

> [!TIP]
> **逆向视角衔接：在 Ghidra 里把 `gs:[0x60]` 一键“变清晰”**
> Ghidra 反编译器看到 `gs:[0x60]` 时，有时会显示成晦涩的 `*(longlong *)(in_GS_OFFSET + 0x60)`，紧接着出现 `*(char *)(lVar1 + 2)` 或 `*(longlong *)(lVar1 + 0x18)`。当你一眼认出 `in_GS_OFFSET + 0x60` 就是 `PEB*` 时，右键 `lVar1` 选择 **Retype Variable** 并应用 `PEB *`（Windows 类型库自带），所有冰冷的 `+2`、`+0x18`、`+0x20` 偏移就会瞬间恢复为 `peb->BeingDebugged` 和 `peb->Ldr`——整个函数的意图豁然开朗！

---

## 五、动手实操：用 Python 模拟验证 Windows x64 栈帧与 API 断点解码器

在进入第 3 课真正打开 Windows 虚拟机里的 x64dbg 之前，我们先用一段零依赖的 Python 3 脚本，在本地**完整复现“在 `kernelbase!CreateFileW` 入口处命中调试器断点”瞬间看到的寄存器与栈帧内存**，并亲手校验 16 字节对齐与参数解码逻辑。

将下面代码保存为 `win64_call_decoder.py` 并运行：

```python
#!/usr/bin/env python3
"""
Windows x64 调用约定（Microsoft x64 ABI）栈帧校验与 API 断点解码教学脚本
功能：
1. 校验 call 前后 RSP 的 16 字节对齐规则与 32 字节 Shadow Space 布局；
2. 模拟在 kernelbase!CreateFileW 入口断下时的寄存器与栈内存快照，
   按 Windows x64 ABI 自动提取 7 个参数并解码 UTF-16LE 宽字符串与标志位。
"""

import struct

# CreateFileW 常用标志位字典（源自微软 winnt.h / fileapi.h）
ACCESS_FLAGS = {
    0x80000000: "GENERIC_READ",
    0x40000000: "GENERIC_WRITE",
    0x20000000: "GENERIC_EXECUTE",
    0x10000000: "GENERIC_ALL",
}

SHARE_FLAGS = {
    0x00000001: "FILE_SHARE_READ",
    0x00000002: "FILE_SHARE_WRITE",
    0x00000004: "FILE_SHARE_DELETE",
}

DISPOSITION_MAP = {
    1: "CREATE_NEW",
    2: "CREATE_ALWAYS",
    3: "OPEN_EXISTING",
    4: "OPEN_ALWAYS",
    5: "TRUNCATE_EXISTING",
}

ATTR_FLAGS = {
    0x00000001: "FILE_ATTRIBUTE_READONLY",
    0x00000002: "FILE_ATTRIBUTE_HIDDEN",
    0x00000020: "FILE_ATTRIBUTE_ARCHIVE",
    0x00000080: "FILE_ATTRIBUTE_NORMAL",
}


def decode_bitmask(val: int, table: dict) -> str:
    """将按位或组合的 Win32 标志位还原为可读宏名"""
    if val == 0:
        return "0"
    matched = [name for bit, name in table.items() if val & bit]
    return " | ".join(matched) if matched else f"0x{val:X}"


def read_utf16le(mem: dict, addr: int) -> str:
    """从模拟内存字典中读取以 UTF-16LE 双空字节 (00 00) 结尾的宽字符串"""
    raw = mem.get(addr)
    if raw is None:
        return f"<unmapped @ 0x{addr:X}>"
    # 找到双字节对齐的 \x00\x00 终止符
    end = len(raw)
    for i in range(0, len(raw) - 1, 2):
        if raw[i] == 0 and raw[i + 1] == 0:
            end = i
            break
    return raw[:end].decode("utf-16-le", errors="replace")


def simulate_createfilew_breakpoint():
    """
    模拟场景：
    调用者准备调用 7 参数 API：
      CreateFileW(L"C:\\Lab\\demo.txt", GENERIC_READ, FILE_SHARE_READ,
                  NULL, OPEN_EXISTING, FILE_ATTRIBUTE_NORMAL, NULL)
    并在刚进入 CreateFileW 第一条指令时被调试器断下。
    """
    # 假设调用前 RSP 已严格 16 字节对齐（RSP % 16 == 0）
    rsp_before_call = 0x0000007A4F2FF9A0
    ret_addr = 0x00007FF6A100105B
    str_addr = 0x00007FF6A1002100

    # 执行 call 指令后，CPU 自动将 8 字节返回地址压栈，RSP 减 8
    rsp_at_entry = rsp_before_call - 8

    # 模拟内存中的 UTF-16LE 路径字符串（Windows *W API 标准编码）
    virtual_mem = {
        str_addr: "C:\\Lab\\demo.txt\x00".encode("utf-16-le"),
    }

    # 模拟进入 CreateFileW 入口瞬间的寄存器快照（前 4 个整数/指针参数）
    regs = {
        "RCX": str_addr,    # Arg1: lpFileName (LPCWSTR)
        "RDX": 0x80000000,  # Arg2: dwDesiredAccess (GENERIC_READ)
        "R8":  0x00000001,  # Arg3: dwShareMode (FILE_SHARE_READ)
        "R9":  0x00000000,  # Arg4: lpSecurityAttributes (NULL)
        "RSP": rsp_at_entry,
    }

    # 构造从 rsp_at_entry 开始的 64 字节连续栈内存（每槽 8 字节，小端序）
    # [RSP+0x00] = Return Address (由 call 压入)
    # [RSP+0x08] ~ [RSP+0x20] = 32 字节 Shadow Space (供被调函数溢写 RCX/RDX/R8/R9)
    # [RSP+0x28] = Arg5: dwCreationDisposition (OPEN_EXISTING = 3)
    # [RSP+0x30] = Arg6: dwFlagsAndAttributes (FILE_ATTRIBUTE_NORMAL = 0x80)
    # [RSP+0x38] = Arg7: hTemplateFile (NULL = 0)
    stack_qwords = [
        ret_addr,            # +0x00: Return Address
        0xCCCCCCCCCCCCCCCC,  # +0x08: Shadow Slot 1 (uninitialized scratch)
        0xCCCCCCCCCCCCCCCC,  # +0x10: Shadow Slot 2
        0xCCCCCCCCCCCCCCCC,  # +0x18: Shadow Slot 3
        0xCCCCCCCCCCCCCCCC,  # +0x20: Shadow Slot 4
        0x0000000000000003,  # +0x28: Arg5 (dwCreationDisposition)
        0x0000000000000080,  # +0x30: Arg6 (dwFlagsAndAttributes)
        0x0000000000000000,  # +0x38: Arg7 (hTemplateFile)
    ]
    stack_bytes = b"".join(struct.pack("<Q", q) for q in stack_qwords)

    print("=" * 72)
    print("[1] Windows x64 栈对齐与 Shadow Space 校验")
    print(f"    call 执行前 RSP = 0x{rsp_before_call:016X} (mod 16 = {rsp_before_call % 16}) -> 合法 16 字节对齐")
    print(f"    call 入口处 RSP = 0x{rsp_at_entry:016X} (mod 16 = {rsp_at_entry % 16}) -> 合法 (已压入 8 字节返回地址)")

    print("\n[2] 入口处栈帧逐槽位视图 (模拟 x64dbg 栈窗口)")
    labels = [
        "Return Address (caller next RIP)",
        "Shadow Space #1 (for RCX)",
        "Shadow Space #2 (for RDX)",
        "Shadow Space #3 (for R8)",
        "Shadow Space #4 (for R9)",
        "Arg5: dwCreationDisposition",
        "Arg6: dwFlagsAndAttributes",
        "Arg7: hTemplateFile",
    ]
    for i, label in enumerate(labels):
        off = i * 8
        val = struct.unpack_from("<Q", stack_bytes, off)[0]
        print(f"    [RSP+0x{off:02X}] (0x{rsp_at_entry + off:016X}) = 0x{val:016X}  | {label}")

    # 按 Windows x64 ABI 自动提取全部 7 个参数
    arg1 = regs["RCX"]
    arg2 = regs["RDX"]
    arg3 = regs["R8"]
    arg4 = regs["R9"]
    arg5 = struct.unpack_from("<Q", stack_bytes, 0x28)[0] & 0xFFFFFFFF
    arg6 = struct.unpack_from("<Q", stack_bytes, 0x30)[0] & 0xFFFFFFFF
    arg7 = struct.unpack_from("<Q", stack_bytes, 0x38)[0]

    file_path = read_utf16le(virtual_mem, arg1)
    print("\n[3] 自动还原的 WinAPI 调用语义")
    print("    HANDLE hFile = CreateFileW(")
    print(f'        /* Arg1 @ RCX        */ L"{file_path}",')
    print(f"        /* Arg2 @ RDX        */ {decode_bitmask(arg2, ACCESS_FLAGS)} (0x{arg2:08X}),")
    print(f"        /* Arg3 @ R8         */ {decode_bitmask(arg3, SHARE_FLAGS)} (0x{arg3:08X}),")
    print(f"        /* Arg4 @ R9         */ {'NULL' if arg4 == 0 else hex(arg4)},")
    print(f"        /* Arg5 @ [RSP+0x28] */ {DISPOSITION_MAP.get(arg5, hex(arg5))} ({arg5}),")
    print(f"        /* Arg6 @ [RSP+0x30] */ {decode_bitmask(arg6, ATTR_FLAGS)} (0x{arg6:08X}),")
    print(f"        /* Arg7 @ [RSP+0x38] */ {'NULL' if arg7 == 0 else hex(arg7)}")
    print("    );")
    print("=" * 72)


if __name__ == "__main__":
    simulate_createfilew_breakpoint()
```

执行 `python3 win64_call_decoder.py`，真实输出结果如下：

```text
========================================================================
[1] Windows x64 栈对齐与 Shadow Space 校验
    call 执行前 RSP = 0x0000007A4F2FF9A0 (mod 16 = 0) -> 合法 16 字节对齐
    call 入口处 RSP = 0x0000007A4F2FF998 (mod 16 = 8) -> 合法 (已压入 8 字节返回地址)

[2] 入口处栈帧逐槽位视图 (模拟 x64dbg 栈窗口)
    [RSP+0x00] (0x0000007A4F2FF998) = 0x00007FF6A100105B  | Return Address (caller next RIP)
    [RSP+0x08] (0x0000007A4F2FF9A0) = 0xCCCCCCCCCCCCCCCC  | Shadow Space #1 (for RCX)
    [RSP+0x10] (0x0000007A4F2FF9A8) = 0xCCCCCCCCCCCCCCCC  | Shadow Space #2 (for RDX)
    [RSP+0x18] (0x0000007A4F2FF9B0) = 0xCCCCCCCCCCCCCCCC  | Shadow Space #3 (for R8)
    [RSP+0x20] (0x0000007A4F2FF9B8) = 0xCCCCCCCCCCCCCCCC  | Shadow Space #4 (for R9)
    [RSP+0x28] (0x0000007A4F2FF9C0) = 0x0000000000000003  | Arg5: dwCreationDisposition
    [RSP+0x30] (0x0000007A4F2FF9C8) = 0x0000000000000080  | Arg6: dwFlagsAndAttributes
    [RSP+0x38] (0x0000007A4F2FF9D0) = 0x0000000000000000  | Arg7: hTemplateFile

[3] 自动还原的 WinAPI 调用语义
    HANDLE hFile = CreateFileW(
        /* Arg1 @ RCX        */ L"C:\Lab\demo.txt",
        /* Arg2 @ RDX        */ GENERIC_READ (0x80000000),
        /* Arg3 @ R8         */ FILE_SHARE_READ (0x00000001),
        /* Arg4 @ R9         */ NULL,
        /* Arg5 @ [RSP+0x28] */ OPEN_EXISTING (3),
        /* Arg6 @ [RSP+0x30] */ FILE_ATTRIBUTE_NORMAL (0x00000080),
        /* Arg7 @ [RSP+0x38] */ NULL
    );
========================================================================
```

> [!TIP]
> **逆向视角衔接：无缝过渡到第 3 课 x64dbg 实战**
> 下一课当你打开 x64dbg 并在 `CreateFileW` 入口断下时，右下角的**栈窗口（Stack View）**就会呈现出和上面 `[2]` 一模一样的画面！只要顺着看：
> - 右上角寄存器面板看前 4 个参数：`RCX / RDX / R8 / R9`；
> - 右下角栈窗口跳过最上面 1 行返回地址和接下来 4 行（32 字节）Shadow Space，从 `[RSP+0x28]` 开始依次就是第 5、6、7 个参数！
> - 同时别忘了 `[RSP+0x00]` 上的返回地址——右键“Follow QWORD in Disassembler”，一秒钟就能直接跳回调用这个 API 的用户业务逻辑代码！

---

## 课后动手小练习

### 练习 1：手工还原 Windows x64 多参数 WinAPI 调用
在审计某 64 位 Windows 程序时，你看到下面这段汇编代码：

```nasm
sub     rsp, 38h
mov     qword ptr [rsp+20h], 0
mov     r9d, 40h                  ; PAGE_EXECUTE_READWRITE
mov     r8d, 3000h                ; MEM_COMMIT | MEM_RESERVE
mov     edx, 1000h
xor     ecx, ecx
call    qword ptr [rip + __imp_VirtualAlloc]
add     rsp, 38h
ret
```

请回答：
1. `VirtualAlloc` 原型为 `LPVOID VirtualAlloc(LPVOID lpAddress, SIZE_T dwSize, DWORD flAllocationType, DWORD flProtect)`（共 4 个参数）。请还原这 4 个参数的实际取值与含义，并从蓝队安全审计角度说明为何 `0x40` 值得高度关注？
2. 既然 `VirtualAlloc` 只有 4 个参数，为什么开头分配了 `0x38` 字节而不是 `0x28` 字节？（提示：注意第 2 行指令以及栈对齐）

<details><summary>点击查看参考答案与解析</summary>

1. **4 个参数还原与安全意义**：
   - `Arg1 (RCX) = 0`（`NULL`）：让系统自动决定分配的起始虚拟地址。
   - `Arg2 (RDX) = 0x1000`（4096 字节）：申请 1 个标准内存页的大小。
   - `Arg3 (R8) = 0x3000`（`MEM_COMMIT | MEM_RESERVE`）：同时保留并提交物理内存页。
   - `Arg4 (R9) = 0x40`（`PAGE_EXECUTE_READWRITE`，即 **`RWX`**）：赋予该内存页同时可读、可写、可执行的权限。
   - **蓝队关注点**：遵循 W^X 原则的常规代码极少申请 `RWX` 内存；看到 `VirtualAlloc(..., 0x40)` 通常意味着程序准备向该区域写入动态生成的机器码（如 JIT 编译、加壳解压或自解密载荷），分析时应紧盯其返回值 `RAX` 后续被写入了什么内容以及何时被跳转执行。

2. **为何分配 `0x38` 字节？**
   - 进入该函数前 `RSP` 为 16 字节对齐，进入瞬间 `call` 压入 8 字节返回地址，此时 `RSP % 16 == 8`。
   - 为满足 16 字节对齐，分配的字节数必须满足 `(N + 8) % 16 == 0`，即 `N` 末尾为 `8`（`0x28`, `0x38`, `0x48`...）。
   - 这里虽然 `VirtualAlloc` 本身只需 `0x20` 字节 Shadow Space（最少 `sub rsp, 28h` 即可），但第 2 行把 `[rsp+20h]` 清零，说明函数额外使用了局部临时变量，或因函数其余分支存在多参数调用而统一复用了更大的栈帧：`0x38 = 0x20`（Shadow Space）+ `0x10`（含 `[rsp+20h]` 在内的两个局部/预留槽位）+ `0x08`（对齐补齐），或 `0x20`（Shadow Space）+ `0x18`（局部变量/多参复用预留槽位）。注意不可将多出的 `0x10` 误解为对齐填充（因为 `0x28 + 0x08 = 0x30` 已满足 16 字节对齐，按 8 字节槽位累加时最多只需补 `0x08` 对齐）；`0x38 + 0x08 = 0x40`，依然严格满足 16 字节栈对齐。

</details>

---

### 练习 2：静态识别 `GS:[0x60]` 汇编片段的真实意图
你在 Ghidra 反汇编一个 64 位 Windows 教学程序时，发现一个匿名函数 `FUN_140001200` 没有任何外部 API 调用，只包含下面 7 条指令：

```nasm
FUN_140001200:
    mov     rax, qword ptr gs:[60h]
    movzx   ecx, byte ptr [rax+2]
    mov     edx, dword ptr [rax+0BCh]
    and     edx, 70h
    or      ecx, edx
    mov     eax, ecx
    ret
```

请逐行解释这段代码在检查什么？若在正常双击运行与在调试器启动运行两种情况下分别调用该函数，返回值有何区别？

<details><summary>点击查看参考答案与解析</summary>

1. **逐行解析**：
   - `mov rax, qword ptr gs:[60h]`：通过 `GS` 段偏移 `0x60` 获取当前进程的 64 位 **`PEB`** 基址。
   - `movzx ecx, byte ptr [rax+2]`：读取 `PEB->BeingDebugged`（1 字节）并零扩展到 `ECX`。
   - `mov edx, dword ptr [rax+0BCh]`：读取 64 位 `PEB->NtGlobalFlag`（位于偏移 `0xBC`）。
   - `and edx, 70h`：提取与调试器创建进程相关的三个堆调试标志位（`0x10 | 0x20 | 0x40 = 0x70`）。
   - `or ecx, edx; mov eax, ecx; ret`：将两项检测结果按位或合并作为返回值返回。

2. **两种运行环境下的返回值差异**：
   - **正常双击直接运行**：`BeingDebugged = 0`，`NtGlobalFlag & 0x70 = 0`，函数返回 **`0`**（表示未检测到常规调试器标志）。
   - **直接在调试器中新建并启动该进程**：Windows 内核会将 `BeingDebugged` 置为 `1`，并将 `NtGlobalFlag` 置为 `0x70`，因此函数返回 **`0x71`（非零）**。
   - **教学结论**：这是一段经典的无 IAT 内联调试检测函数，蓝队分析时可将其重命名为 `check_peb_debugger_flags()`。

</details>

---

### 练习 3：跨平台 ABI 排错（Linux → Windows 迁移陷阱）
一位刚从 Linux ELF 逆向转到 Windows 64 位逆向的同学，在分析一个 64 位 Windows 函数 `calc_checksum(buf, len, seed)` 时，得出了下面两条结论：
- 结论 A：“我看到函数开头有 `mov r12, rdi; mov r13, rsi`，所以第 1 个参数 `buf` 在 `RDI`、第 2 个参数 `len` 在 `RSI`。”
- 结论 B：“在进入 `MessageBoxW` 入口断点后，我在栈窗口 `[RSP+0x00]` 看到了第 1 个参数 `hWnd`。”

请指出这两条结论各自错在哪里，并给出正确的 Windows x64 判断方式。

<details><summary>点击查看参考答案与解析</summary>

- **结论 A 的错误**：
  - 这是典型的把 **Linux System V AMD64（`RDI/RSI` 传参）** 误套到 **Windows x64** 的错误。
  - 在 Windows x64 下，前 3 个参数 `buf, len, seed` 应当分别在 **`RCX`、`RDX`、`R8`** 中；而 `RDI` 与 `RSI` 是**非易失寄存器**（Callee-Saved），函数保存它们只是为了在内部借用后于返回前恢复，与函数参数无关。
- **结论 B 的错误**：
  - 第一，在 64 位 Windows 下，调用 `MessageBoxW(hWnd, lpText, lpCaption, uType)` 时，前 4 个参数全部通过 **`RCX / RDX / R8 / R9`** 传递，并不会直接放在 `[RSP+0x00]`。
  - 第二，刚命中 API 入口断点时，栈顶 **`[RSP+0x00]` 永远是 `call` 指令压入的 8 字节返回地址**；紧接着 `[RSP+0x08]` ~ `[RSP+0x20]` 是 32 字节 Shadow Space（在 API 执行开头指令主动溢写之前，里面的数据通常是未初始化垃圾值），即便参数超过 4 个，第 5 个参数也位于 `[RSP+0x28]`。

</details>

<!-- NEXT_STEP_NAV_START -->
---

> ⬅️ 上一课：[Windows PE 文件格式精讲](./01-pe-file-format-headers-sections-iat.md) ｜ 📖 [本课目录](./README.md) ｜ ➡️ 下一课：[x64dbg 实战入门——界面布局、API 断点、内存补丁与 Scylla 脱壳转储](./03-x64dbg-quickstart-breakpoints-and-dumping.md)
