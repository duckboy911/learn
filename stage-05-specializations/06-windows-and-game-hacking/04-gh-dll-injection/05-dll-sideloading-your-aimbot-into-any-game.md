# Windows DLL 侧载与搜索顺序劫持原理解析（DLL Sideloading Your Aimbot into ANY Game）

> 📍 **当前位置**：[首页](../../../README.md) › [🧭 通关向导](../../../LEARNING-PATH.md) › [阶段 5](../../README.md) › [方向目录](../README.md) › [5.6.4 Windows 模块加载、注入与检测机制](./README.md) › 第 5 / 10 课

> | 项目 | 内容 |
> | :--- | :--- |
> | **所属阶段** | [阶段 5：细分方向进阶（6 大方向全深度展开）](../../README.md) |
> | **所属课程** | [5.6.4 Guided Hacking — DLL Injection 进程注入与内存操作](./README.md)（第 5 / 10 课） |
> | **原视频/课程直达** | [DLL Sideloading Your Aimbot into ANY Game (YouTube)](https://www.youtube.com/watch?v=OcDc_gMALX0&list=PLImnJ48zGs7M&index=5) |
> | **时长 / 章节范围** | `5:05`（单集完整精讲，附 Windows Loader 原理与蓝队防御深度扩展） |
> | **前置知识** | Windows PE 文件导出表（EAT）与导入表（IAT）基础、`LoadLibrary` 与 `DllMain` 生命周期、前 4 课经典 DLL 注入流程 |
> | **资料溯源与严谨度标注** | 基于本集原视频元数据与对应核心逆向技术原理编写，原样本逐帧细节与偏移请对照原视频；本文采用大学计算机安全课程与蓝队防御/逆向分析视角，所有实操代码均为本地自编译无害教学靶标，不含针对真实软件或游戏的未授权利用载荷。 |

## 本节学习目标

1. 准确区分传统跨进程 DLL 注入（如 `CreateRemoteThread` + `LoadLibrary`）与 **DLL 侧载（DLL Sideloading / Search Order Hijacking）** 在操作系统执行链与行为日志上的本质差异。
2. 完整掌握 Windows Loader 在 `SafeDllSearchMode` 开启时的 **DLL 解析与搜索优先级序列**，理解 `KnownDLLs`、WinSxS 与应用程序目录的交互关系。
3. 深入理解 **代理 DLL（Proxy DLL）** 与 PE **导出转发（Export Forwarding）** 的底层结构，并能在本地自编译无害实验环境中独立搭建并验证一套导出转发模型。
4. 掌握从安全审计与蓝队防御视角检测与根治 DLL 侧载的方法（包括 Process Monitor 静态/动态排查、Sysmon Event ID 7 遥测规则、以及 `SetDefaultDllDirectories` 等开发侧安全加固方案）。

## 核心英文术语对照表

| 英文术语 | 中文含义 | 本课核心理解 |
| :--- | :--- | :--- |
| **DLL Sideloading** | DLL 侧载 | 将自定义同名动态链接库放置到目标程序的优先搜索目录中，使 Windows Loader 在启动或运行期间合法加载该库的技术机制。 |
| **DLL Search Order Hijacking** | DLL 搜索顺序劫持 | 利用应用程序未指定绝对路径加载 DLL 的特性，抢占系统目录之前的搜索优先级完成模块替换的原理。 |
| **Proxy DLL** | 代理 DLL | 伪装成原始目标 DLL 的中间模块，负责接收宿主调用并将全部原有导出函数透明转发给重命名后的正版 DLL，避免宿主崩溃。 |
| **Export Forwarding** | 导出转发 | PE 导出表（EAT）的一项原生特性：导出项不指向本模块代码，而是指向形如 `"orig.Func"` 的字符串，由 Windows Loader 自动递归解析。 |
| **KnownDLLs** | 已知核心系统库 | 注册表 `KnownDLLs` 键中登记的核心系统 DLL（如 `kernel32.dll`、`user32.dll`），Loader 会直接从 `\KnownDlls` 内核对象目录映射，跳过磁盘搜索。 |
| **SafeDllSearchMode** | 安全 DLL 搜索模式 | Windows 默认启用的搜索保护机制，将当前工作目录（CWD）的优先级降至系统目录之后，但应用程序所在目录仍排在第一位。 |
| **WinSxS (Side-by-Side)** | 并行程序集机制 | Windows 通过清单（Manifest）按版本号精确绑定系统共享库（如 CRT 运行时）的机制，优先级高于常规目录搜索。 |
| **Phantom DLL** | 幽灵 DLL | 应用程序在启动或调用链中尝试加载、但在标准 Windows 系统中并不存在的 DLL，常出现在旧版组件兼容路径中。 |
| **Process Monitor (ProcMon)** | 进程行为监视器 | Microsoft Sysinternals 出品的实时文件、注册表与进程活动审计工具，是定位缺失或可被侧载 DLL 的首选工具。 |
| **Loader Lock** | 加载器锁 | Windows Loader 在执行 `DllMain` 期间持有的全局关键段锁，在 `DllMain` 内调用复杂 API 或同步加载其他 DLL 极易导致死锁。 |
| **Authenticode Signature** | Authenticode 数字签名 | Windows 可执行文件与 DLL 的代码签名验证体系，蓝队常通过校验宿主与已加载模块签名的一致性来识别侧载异常。 |
| **Sysmon Event ID 7** | Sysmon 镜像加载事件 | Sysmon 记录进程加载每一份 DLL/EXE 镜像（`ImageLoaded`）及其路径、哈希与签名信息的防御审计日志。 |

---

## 一、为什么“不调用注入 API”也能让进程加载自定义 DLL？

在前四课中，无论是 C++ 还是 C# 编写的传统 DLL 注入器，几乎都离不开一条标志性的跨进程调用链：

```text
OpenProcess() -> VirtualAllocEx() -> WriteProcessMemory() -> CreateRemoteThread(LoadLibraryA)
```

从操作系统安全与蓝队检测视角来看，这条链路的噪声极高：外部进程必须先申请目标进程的高权限句柄（如 `PROCESS_VM_WRITE`、`PROCESS_CREATE_THREAD`），随后跨进程申请虚拟内存、写入路径字符串并强行在目标进程中拉起远程线程。现代 EDR（终端检测与响应系统）以及内核级反作弊驱动程序都会对 `ObRegisterCallbacks`（句柄权限剥离）和远程线程创建进行严密监控。

**DLL 侧载（DLL Sideloading）** 走的是截然不同的系统机制路径：它完全**不需要外部注入器进程**，也不调用任何跨进程写入或远程线程 API。相反，它利用了 Windows 操作系统自身的动态链接库按名解析规则——当一个合法的宿主可执行文件（Host Executable）启动并由 Windows Loader（`ntdll!LdrLoadDll`）自动加载其依赖的 DLL 时，如果攻击者或安全研究测试人员在**搜索优先级更高的目录**（通常是宿主程序自身所在的安装目录）中放置了一个同名模块，Windows Loader 就会按设计规范“顺理成章”地把这份本地模块加载进进程地址空间。

> [!TIP]
> **逆向与安全审计视角衔接**：在恶意软件分析（APT 常用“白加黑”手法，即合法签名白程序 + 侧载恶意黑 DLL）和软件安全评估中，DLL 侧载常被细分为三种密切相关的子模式：
> 1. **标准搜索顺序劫持（Search Order Hijacking）**：利用程序目录优先于 `C:\Windows\System32` 的特性，拦截未受 `KnownDLLs` 保护的系统 DLL（如历史上常见审计样本 `version.dll`、`winmm.dll`、`dbghelp.dll`）。
> 2. **应用私有模块侧载（Sideloading）**：针对安装目录权限配置过宽（如普通用户可写）的应用程序，备份其原有插件 DLL 并置入同名代理模块。
> 3. **幽灵 DLL 劫持（Phantom DLL Hijacking）**：程序试图加载一个系统中根本不存在的遗留 DLL，只要将其补齐到搜索路径就会被自动加载，甚至无需转发原函数。

---

## 二、Windows Loader 的标准 DLL 搜索顺序深度剖析

要理解为什么有的 DLL 会被本地目录抢先加载，而 `kernel32.dll` 却纹丝不动，必须精确掌握 Windows 桌面应用在默认开启 `SafeDllSearchMode`（现代 Windows 系统默认开启）时的标准搜索顺序。

下面这张 Mermaid 流程图完整还原了当应用程序调用 `LoadLibrary("target.dll")` 或静态导入表依赖 `target.dll`（且未指定绝对路径及特殊加载标志）时，Windows Loader 内部的决策流程：

```mermaid
flowchart TD
    A["宿主进程请求加载 target.dll（相对文件名）"] --> B{"进程内存中是否已加载同名模块?"}
    B -- "是" --> Z1["直接复用已加载模块并增加引用计数"]
    B -- "否" --> C{"是否存在 WinSxS / Manifest 重定向?"}
    C -- "是" --> Z2["按清单精确加载 WinSxS 指定版本模块"]
    C -- "否" --> D{"是否位于注册表 KnownDLLs 列表?"}
    D -- "是" --> Z3["直接从内核对象目录映射系统原版 DLL"]
    D -- "否" --> E["1. 搜索应用程序所在目录（Executable Dir）"]
    E --> F{"在程序目录中找到?"}
    F -- "是" --> Z4["加载程序目录下的 DLL（侧载高频发生点）"]
    F -- "否" --> G["2. 搜索系统目录（System32）"]
    G --> H["3. 搜索 16 位系统目录（Windows/System）"]
    H --> I["4. 搜索 Windows 根目录（C:/Windows）"]
    I --> J["5. 搜索当前工作目录（CWD）"]
    J --> K["6. 依次搜索 PATH 环境变量中的各目录"]
    K --> L{"最终是否找到有效 PE 文件?"}
    L -- "是" --> Z5["映射镜像、修复 IAT 并执行 DllMain"]
    L -- "否" --> Z6["加载失败（返回 NULL 或报错 0xC0000135）"]
```

### 为什么 `KnownDLLs` 无法被简单侧载？

查看注册表路径 `HKEY_LOCAL_MACHINE\SYSTEM\CurrentControlSet\Control\Session Manager\KnownDLLs`，你会看到 `kernel32.dll`、`user32.dll`、`gdi32.dll`、`advapi32.dll`、`shell32.dll` 等核心系统库（以及始终最先映射的 `ntdll.dll`）。Windows 在系统启动初始化会话管理器（`smss.exe`）时，就已经将这些系统 DLL 提前打开并创建了内核 Section 对象，存放在对象管理器的 `\KnownDlls` 命名空间中。后续任何进程请求加载它们时，Loader 直接映射该受保护的内核 Section，根本不会去查磁盘上的程序安装目录。

相比之下，大量非 `KnownDLLs` 的系统辅助库（如版本信息库、音频接口库、DirectX 包装库）以及软件自身的第三方插件 DLL，均会严格落入 **步骤 1（应用程序所在目录）** 的查找范围。只要程序目录中出现同名且位数（x86/x64）匹配的合法 PE 文件，Loader 就会直接加载它而不再去查看 `System32`。

```text
+-----------------------------------------------------------------------+
|  示例对比：为什么 kernel32.dll 不可侧载，而私有插件/非 KnownDLL 可侧载  |
+-----------------------------------------------------------------------+
|  请求 "kernel32.dll"                                                  |
|    --> 命中 KnownDLLs 内核对象 (\KnownDlls\kernel32.dll)              |
|    --> 直接映射 System32 原版镜像 [完全忽略程序目录中的同名文件]       |
|                                                                       |
|  请求 "calc_core.dll" (非 KnownDLL，无绝对路径，无特殊 LoadFlag)       |
|    --> 内存中无同名模块 -> 无 Manifest 重定向 -> 不在 KnownDLLs 中     |
|    --> 第一站即检查: D:\LabDemo\calc_core.dll  <-- 命中即加载！        |
+-----------------------------------------------------------------------+
```

> [!TIP]
> **逆向与漏洞审计实操技巧（Process Monitor 排查法）**：在审计一款本地桌面应用是否存在 DLL 搜索顺序隐患时，无需盲猜。启动 Sysinternals **Process Monitor（ProcMon）**，配置以下 4 条过滤器后运行目标程序：
> 1. `Process Name` `is` `demo_app.exe`（仅观察自己的测试目标）
> 2. `Operation` `is` `CreateFile`（文件打开尝试）
> 3. `Path` `ends with` `.dll`
> 4. `Result` `is` `NAME NOT FOUND`
>
> 凡是出现在程序安装目录中报 `NAME NOT FOUND`、紧接着又在 `C:\Windows\System32` 中返回 `SUCCESS` 的非 `KnownDLLs` 动态库，就直观暴露了该程序未显式限定系统目录搜索路径的工程缺陷。

---

## 三、代理 DLL（Proxy DLL）与导出转发（Export Forwarding）实现原理

假设我们的测试宿主程序 `demo_app.exe` 在启动时静态链接了 `calc_core.dll` 并调用其中的 `CalcAdd` 与 `CalcMul` 两个函数。如果你直接拿一个空的自定义 DLL 顶替 `calc_core.dll`，宿主在加载阶段会立刻弹出系统错误：`STATUS_ENTRYPOINT_NOT_FOUND (0xC0000139)`（无法定位程序输入点）并终止运行。

要让宿主程序在加载我们的诊断模块的同时，所有原有业务功能依然 100% 正常工作，就需要构建 **代理 DLL（Proxy DLL）**。在 Windows PE 格式中，实现代理 DLL 最优雅、性能零损耗的方式并非手写汇编跳板（Trampoline），而是利用 PE 导出表原生的 **导出转发（Export Forwarding）** 机制。

### PE 导出转发的底层数据结构

在 PE 文件的导出目录 `IMAGE_EXPORT_DIRECTORY` 中，`AddressOfFunctions` 指向一个由 RVA（相对虚拟地址）组成的数组（即 EAT，Export Address Table）。Windows Loader 在解析某个导出函数的 RVA 时，会做一个非常关键的边界判断：

```text
+---------------------------------------------------------------------------+
|               PE 导出表（EAT）普通导出 vs. 导出转发 内存结构对比             |
+---------------------------------------------------------------------------+
| 情况 A：普通函数导出 (RVA 落在 .edata 导出目录区间之外，通常在 .text 节)    |
|                                                                           |
|   EAT[0] = 0x00001120  ---------->  .text 节机器码: CalcAdd() 函数体       |
|                                                                           |
| 情况 B：导出转发 (RVA 落在 [ExportDirRVA, ExportDirRVA + ExportDirSize))   |
|                                                                           |
|   EAT[0] = 0x000030A8  ---------->  .edata 节内 ASCII 字符串:              |
|                                     "calc_core_orig.CalcAdd\0"            |
|                                                                           |
|   Loader 自动识别到该 RVA 位于导出目录内部 -> 不当作代码执行 ->             |
|   解析 "模块名.函数名" -> 自动加载 calc_core_orig.dll -> 绑定真实函数地址!  |
+---------------------------------------------------------------------------+
```

由于整个转发解析完全由 Windows Loader 在填充宿主 IAT 时一次性自动完成，运行时调用 `CalcAdd` 会直接跳入原版 `calc_core_orig.dll` 的真实代码地址，既不会改变堆栈布局，也不受函数参数个数或调用约定差异的影响（哪怕你完全不知道原函数的参数签名也能安全转发！）。

### 本地自编译无害教学实验（完整三件套）

下面我们在完全受控的本地实验目录中，使用标准 C++（MSVC 工具链）构建一套最小化、无害的演示模型，直观复现模块搜索与导出转发全过程：

#### 1. 原始业务库 `calc_core.cpp`（编译为 `calc_core.dll`）

```cpp
// 文件名: calc_core.cpp
// 编译命令 (x64 Native Tools Command Prompt for VS):
// cl /LD /EHsc calc_core.cpp /Fe:calc_core.dll

#include <windows.h>

// 使用 extern "C" 关闭 C++ 名称修饰，便于清晰观察导出符号
extern "C" {

// 导出示例函数 1：两数相加
__declspec(dllexport) int __stdcall CalcAdd(int a, int b) {
    return a + b;
}

// 导出示例函数 2：两数相乘
__declspec(dllexport) int __stdcall CalcMul(int a, int b) {
    return a * b;
}

} // extern "C"

BOOL WINAPI DllMain(HINSTANCE hinstDLL, DWORD fdwReason, LPVOID lpReserved) {
    (void)hinstDLL;
    (void)fdwReason;
    (void)lpReserved;
    return TRUE;
}
```

#### 2. 宿主测试程序 `demo_app.cpp`（编译为 `demo_app.exe`）

```cpp
// 文件名: demo_app.cpp
// 编译命令: cl /EHsc demo_app.cpp /Fe:demo_app.exe

#include <windows.h>
#include <cstdio>

typedef int (__stdcall *FnCalc)(int, int);

int main() {
    // 故意仅传入相对文件名，用于教学演示标准 DLL 搜索顺序的影响
    // （注意：生产环境应使用绝对路径或 LOAD_LIBRARY_SEARCH_* 安全标志）
    HMODULE hMod = LoadLibraryA("calc_core.dll");
    if (!hMod) {
        std::printf("[Host] Failed to load calc_core.dll, error=%lu\n", GetLastError());
        return 1;
    }

    // 打印实际被加载模块在磁盘上的完整路径，便于验证加载来源
    char loadedPath[MAX_PATH] = {0};
    GetModuleFileNameA(hMod, loadedPath, MAX_PATH);
    std::printf("[Host] Loaded module path: %s\n", loadedPath);

    // 解析并调用两个导出函数
    auto pAdd = reinterpret_cast<FnCalc>(GetProcAddress(hMod, "CalcAdd"));
    auto pMul = reinterpret_cast<FnCalc>(GetProcAddress(hMod, "CalcMul"));

    if (pAdd && pMul) {
        std::printf("[Host] CalcAdd(12, 30) = %d\n", pAdd(12, 30));
        std::printf("[Host] CalcMul(6, 7)   = %d\n", pMul(6, 7));
    } else {
        std::printf("[Host] Failed to resolve exports!\n");
    }

    // 暂停等待按键，方便在 DebugView 与 Process Explorer 中观察已加载模块与诊断日志
    std::printf("[Host] Press Enter to unload calc_core.dll and exit...\n");
    std::getchar();

    FreeLibrary(hMod);
    return 0;
}
```

#### 3. 使用 Python 零依赖脚本自动提取导出表并生成 `.def` 转发文件

在真实安全审计中，一个系统 DLL 往往包含几十甚至上百个导出函数，手工编写转发声明既耗时又容易漏掉序号（Ordinal）。下面这个仅使用 Python 标准库编写的离线解析脚本 `gen_proxy_def.py`，可以直接解析任意 PE32/PE64 DLL 的导出表并输出标准的 MSVC 模块定义文件（`.def`）：

```python
#!/usr/bin/env python3
"""
gen_proxy_def.py - 纯标准库解析 PE32/PE64 DLL 导出表并生成导出转发 .def 文件
用法: python3 gen_proxy_def.py calc_core.dll calc_core_orig > proxy.def
"""
import struct
import sys


def rva_to_offset(rva: int, sections: list) -> int:
    """将虚拟相对地址 (RVA) 转换为 PE 文件内的原始磁盘偏移 (File Offset)"""
    for va, vsize, raw_size, raw_ptr in sections:
        span = max(vsize, raw_size)
        if va <= rva < va + span:
            return raw_ptr + (rva - va)
    raise ValueError(f"RVA 0x{rva:X} 不在任何有效节区范围内")


def read_cstr(data: bytes, offset: int) -> str:
    """从字节流指定偏移处读取以 \\0 结尾的 ASCII 字符串"""
    end = data.index(b"\x00", offset)
    return data[offset:end].decode("ascii", errors="replace")


def generate_def(dll_path: str, orig_stem: str) -> str:
    with open(dll_path, "rb") as f:
        data = f.read()

    # 1. 校验 DOS 头与 NT 头签名
    if data[:2] != b"MZ":
        raise ValueError("无效的 PE 文件：缺少 MZ 签名")
    e_lfanew = struct.unpack_from("<I", data, 0x3C)[0]
    if data[e_lfanew : e_lfanew + 4] != b"PE\x00\x00":
        raise ValueError("无效的 PE 文件：缺少 PE\\0\\0 签名")

    # 2. 解析 FileHeader 与 OptionalHeader 偏移
    num_sec, _, _, _, opt_size, _ = struct.unpack_from("<HIIIHH", data, e_lfanew + 6)
    opt_off = e_lfanew + 24
    magic = struct.unpack_from("<H", data, opt_off)[0]

    # PE32+ (x64) 的 DataDirectory 起始于 OptionalHeader + 112；PE32 (x86) 起始于 + 96
    if magic == 0x20B:
        dd_off = opt_off + 112
    elif magic == 0x10B:
        dd_off = opt_off + 96
    else:
        raise ValueError(f"未知的 OptionalHeader Magic: 0x{magic:X}")

    # DataDirectory[0] 即为导出目录表 (IMAGE_DIRECTORY_ENTRY_EXPORT)
    exp_rva, exp_size = struct.unpack_from("<II", data, dd_off)
    if exp_rva == 0 or exp_size == 0:
        raise ValueError("该 DLL 不包含导出表")

    # 3. 收集全部节区头映射信息
    sec_off = opt_off + opt_size
    sections = []
    for i in range(num_sec):
        s = sec_off + i * 40
        vsize, va, raw_size, raw_ptr = struct.unpack_from("<IIII", data, s + 8)
        sections.append((va, vsize, raw_size, raw_ptr))

    # 4. 读取 IMAGE_EXPORT_DIRECTORY 关键字段
    exp_off = rva_to_offset(exp_rva, sections)
    ordinal_base, num_funcs, num_names, addr_funcs, addr_names, addr_ords = (
        struct.unpack_from("<IIIIII", data, exp_off + 16)
    )

    if num_funcs == 0 or addr_funcs == 0:
        return "EXPORTS"

    funcs_off = rva_to_offset(addr_funcs, sections)

    # 5. 建立“序号索引 -> 函数名”映射表；仅在存在按名导出时解析名称表，兼容纯序号导出（num_names == 0）的 DLL
    idx_to_name = {}
    if num_names > 0 and addr_names != 0 and addr_ords != 0:
        names_off = rva_to_offset(addr_names, sections)
        ords_off = rva_to_offset(addr_ords, sections)
        for i in range(num_names):
            name_rva = struct.unpack_from("<I", data, names_off + i * 4)[0]
            ord_idx = struct.unpack_from("<H", data, ords_off + i * 2)[0]
            idx_to_name[ord_idx] = read_cstr(data, rva_to_offset(name_rva, sections))

    # 6. 生成标准 EXPORTS 转发清单
    lines = ["EXPORTS"]
    for idx in range(num_funcs):
        func_rva = struct.unpack_from("<I", data, funcs_off + idx * 4)[0]
        if func_rva == 0:
            continue  # 跳过空槽位
        ordinal = ordinal_base + idx
        if idx in idx_to_name:
            name = idx_to_name[idx]
            lines.append(f"    {name}={orig_stem}.{name} @{ordinal}")
        else:
            # 仅按序号导出：转发至原模块对应序号
            lines.append(f"    Ord_{ordinal}={orig_stem}.#{ordinal} @{ordinal} NONAME")
    return "\n".join(lines)


if __name__ == "__main__":
    if len(sys.argv) != 3:
        print(f"用法: {sys.argv[0]} <目标DLL路径> <重命名后的原DLL模块名(无后缀)>")
        sys.exit(1)
    print(generate_def(sys.argv[1], sys.argv[2]))
```

对前一步编译出的 `calc_core.dll` 运行该脚本，可以得到干净准确的模块定义文件：

```text
$ python3 gen_proxy_def.py calc_core.dll calc_core_orig
EXPORTS
    CalcAdd=calc_core_orig.CalcAdd @1
    CalcMul=calc_core_orig.CalcMul @2
```

#### 4. 安全诊断代理库 `proxy_calc_core.cpp`

将原 `calc_core.dll` 重命名为 `calc_core_orig.dll`，然后用上面的 `proxy.def` 链接生成新的诊断代理版 `calc_core.dll`：

```cpp
// 文件名: proxy_calc_core.cpp
// 编译命令 (调用 DisableThreadLibraryCalls 必须配合动态 CRT /MD，/utf-8 确保编码兼容):
// cl /utf-8 /LD /MD /EHsc proxy_calc_core.cpp /link /DEF:proxy.def /OUT:calc_core.dll

#include <windows.h>

// 独立的无害诊断工作线程：持有本模块额外引用计数，防止宿主提前 FreeLibrary 引发访问违例
DWORD WINAPI DiagnosticWorker(LPVOID lpParam) {
    HMODULE hSelf = static_cast<HMODULE>(lpParam);
    // 仅输出一条调试诊断日志（可用 Sysinternals DebugView 实时查看）
    OutputDebugStringA("[AuditProxy] Proxy DLL loaded cleanly; exports forwarded to calc_core_orig.dll\n");
    // 原子地归还本模块引用计数并安全退出线程，避免返回地址落入已卸载内存
    FreeLibraryAndExitThread(hSelf, 0);
    return 0;
}

BOOL WINAPI DllMain(HINSTANCE hinstDLL, DWORD fdwReason, LPVOID lpReserved) {
    (void)lpReserved;
    if (fdwReason == DLL_PROCESS_ATTACH) {
        // 禁用线程附加/分离通知，减少不必要的锁竞争（微软官方文档要求必须使用动态 CRT /MD）
        DisableThreadLibraryCalls(hinstDLL);

        // 在创建工作线程前为自身增加引用计数，避免新线程等待 Loader Lock 期间模块被宿主提前卸载
        HMODULE hSelf = nullptr;
        if (GetModuleHandleExA(
                GET_MODULE_HANDLE_EX_FLAG_FROM_ADDRESS,
                reinterpret_cast<LPCSTR>(&DiagnosticWorker),
                &hSelf)) {
            // 将非必要诊断任务移出 DllMain，避免触发 Loader Lock 死锁
            HANDLE hThread = CreateThread(nullptr, 0, DiagnosticWorker, hSelf, 0, nullptr);
            if (hThread) {
                CloseHandle(hThread);
            } else {
                // 线程创建失败时归还额外引用计数（外层 LoadLibrary 仍持有初始计数，此处不会触发卸载）
                FreeLibrary(hSelf);
            }
        }
    }
    return TRUE;
}
```

#### 实验运行输出对比

将编译好的代理版 `calc_core.dll` 与重命名后的 `calc_core_orig.dll` 一并放在 `demo_app.exe` 同级目录运行：

```text
C:\LabDemo> demo_app.exe
[Host] Loaded module path: C:\LabDemo\calc_core.dll
[Host] CalcAdd(12, 30) = 42
[Host] CalcMul(6, 7)   = 42
[Host] Press Enter to unload calc_core.dll and exit...
```

趁程序暂停等待回车期间，在 DebugView 中可见 `[AuditProxy] Proxy DLL loaded cleanly; exports forwarded to calc_core_orig.dll`，在 Process Explorer 中查看 `demo_app.exe` 的模块列表，会发现 `calc_core.dll` 与 `calc_core_orig.dll` **同时**以正常 `MEM_IMAGE` 形式出现在合法模块链表中——宿主全程无报错、计算结果完全一致，且没有任何跨进程注入行为发生；随后按下回车即可安全卸载并退出。

> [!WARNING]
> **常见坑点与避坑指南**：
> 1. **Loader Lock 死锁雷区**：`DllMain` 在 Windows Loader 持有全局 Loader Lock 期间执行。如果在 `DllMain` 内部直接同步调用 `LoadLibrary`、等待刚创建的工作线程退出（`WaitForSingleObject`）、或执行网络/图形驱动初始化，极易与系统加载器发生永久死锁导致进程卡死无响应。
> 2. **位数架构严格一致**：64 位宿主进程只能加载 64 位（PE32+）代理 DLL，32 位（WoW64）进程只能加载 32 位（PE32）代理 DLL；位数不匹配时 Loader 会直接报错 `ERROR_BAD_EXE_FORMAT (0xC1)`。
> 3. **序号导出与名称修饰遗漏**：某些宿主按序号（Ordinal）而非按名称导入函数；生成 `.def` 时若丢弃了 `@ordinal` 编号或忽略了 `NONAME` 导出项，会导致宿主错调函数甚至崩溃。

---

## 四、蓝队 EDR、反作弊与软件工程侧的检测及防御加固

既然 DLL 侧载能够规避传统的跨进程注入监控，为什么现代企业安全体系（EDR/SIEM）和成熟的软件安全架构依然能有效拦截它？答案在于：**侧载虽无跨进程 API 痕迹，但必然在文件系统落盘、模块路径/签名匹配以及 PE 结构上留下清晰证据。**

### 1. 蓝队检测与狩猎维度（Detection Engineering）

- **Sysmon Event ID 7（Image Loaded）路径与签名交叉检测**：
  - 正常系统库（如 `version.dll`、`dbghelp.dll`）几乎只应从 `C:\Windows\System32\` 或 `C:\Windows\SysWOW64\` 加载，且拥有 `Microsoft Windows` 有效数字签名。
  - 若 Sysmon 记录到某受信任签名程序从安装目录或 `%APPDATA%` 加载了同名系统 DLL，且该 DLL **无数字签名**、**签名状态无效**或**签名颁发者与宿主厂商不一致**，即可触发高置信度告警。
- **PE 版本资源与文件元数据异常比对**：
  - 检查已加载模块的 `OriginalFilename` 版本资源是否与磁盘文件名一致，同时检查是否存在反常的大面积 `Export Forwarding` 指向同一目录下的 `*_orig.dll` 或系统目录原 DLL。
- **目录 ACL 权限与文件完整性监控（FIM）**：
  - 原视频简介中明确指出，现实攻击中 DLL 侧载往往依赖**弱目录权限**（允许非管理员用户向 `Program Files` 之外的安装目录写入文件）。通过收紧安装目录 NTFS 权限（仅允许 `Administrators` 与 `TrustedInstaller` 写入）并监控应用目录新增 `.dll` 文件，可直接切断未授权落盘链路。

### 2. 开发者根治加固方案（Secure Coding & Hardening）

对于 C/C++ 客户端开发者，防止自家软件成为 DLL 侧载宿主其实只需极低成本的几行加固配置：

```cpp
// 防御示范：安全加载系统 DLL 与全局收紧 DLL 搜索路径
#include <windows.h>

void HardenDllSearchPolicy() {
    // 1. 进程初始化最早期调用：将默认搜索目录严格限定为 System32，
    //    彻底移除“当前工作目录”和“PATH 环境变量”的不可信搜索范围
    SetDefaultDllDirectories(LOAD_LIBRARY_SEARCH_SYSTEM32);

    // 2. 显式加载系统库时，强制使用 LOAD_LIBRARY_SEARCH_SYSTEM32 标志
    HMODULE hVer = LoadLibraryExW(
        L"version.dll",
        nullptr,
        LOAD_LIBRARY_SEARCH_SYSTEM32
    );
    if (hVer) {
        // 安全使用系统原版 version.dll ...
        FreeLibrary(hVer);
    }
}
```

此外，在工程构建层面强烈建议同时启用三项编译/系统级防御：

| 加固层级 | 具体配置或 API | 防御效果 |
| :--- | :--- | :--- |
| **链接器标志** | MSVC 链接选项 `/DEPENDENTLOADFLAG:0x800` | 将 `LOAD_LIBRARY_SEARCH_SYSTEM32` 写入 PE 的 `LoadConfig` 目录，使静态导入表加载依赖时也绕开程序目录中的同名冒充库。 |
| **进程缓解策略** | `SetProcessMitigationPolicy(ProcessSignaturePolicy, ...)` | 启用 `MicrosoftSignedOnly` 或 `StoreSignedOnly`，从内核层直接拒绝任何未通过指定签名校验的 DLL 映射。 |
| **反作弊/完整性校验** | 启动期枚举 `PEB->Ldr` + `WinVerifyTrust` 白名单哈希核验 | 对进程内所有已加载模块逐一校验签名链与文件白名单哈希，阻断任意未授权私有代理模块。 |

> [!TIP]
> **逆向视角衔接**：当你在 IDA Pro 或 Ghidra 中分析一款经过良好安全加固的现代 Windows 桌面软件或游戏客户端时，可以优先在导入表中搜索 `SetDefaultDllDirectories`、`AddDllDirectory`、`SetProcessMitigationPolicy` 以及 `WinVerifyTrust`，并查看 PE 头中的 `IMAGE_LOAD_CONFIG_DIRECTORY.DependentLoadFlags` 字段。若 `DependentLoadFlags` 等于 `0x0800`，即可一眼判断该二进制在编译期已经免疫常规的静态系统 DLL 搜索顺序劫持。

---

## 课后动手小练习

### 练习 1：理解 `KnownDLLs` 与搜索优先级边界

某台开启默认 `SafeDllSearchMode` 的 Windows 11 主机上，位于 `D:\Tools\viewer.exe` 的程序以无绝对路径方式依次调用了 `LoadLibraryA("user32.dll")` 和 `LoadLibraryA("version.dll")`。如果目录 `D:\Tools\` 下同时存在 `user32.dll` 和 `version.dll` 两个文件（且该程序未设置 `/DEPENDENTLOADFLAG` 或 `SetDefaultDllDirectories`），请分析 Windows Loader 分别会从哪里加载这两个模块，并说明原因。

<details><summary>点击查看参考答案与解析</summary>

1. **`user32.dll` 会从系统 `System32`（严格来说是 `\KnownDlls\user32.dll` 内核 Section 对象）加载**：
   - 原因：`user32.dll` 属于注册表 `HKLM\SYSTEM\CurrentControlSet\Control\Session Manager\KnownDLLs` 中的受保护核心系统库。Windows Loader 在开始磁盘目录搜索**之前**就会先命中 `KnownDLLs`，因此完全忽略 `D:\Tools\user32.dll`。
2. **`version.dll` 会从 `D:\Tools\version.dll` 加载**：
   - 原因：`version.dll` 默认不在 `KnownDLLs` 列表中，也没有被 WinSxS Manifest 重定向。因此 Loader 进入磁盘标准搜索流程，第 1 顺位正是“应用程序所在目录（`D:\Tools\`）”，在搜索 `C:\Windows\System32` 之前就已经命中了 `D:\Tools\version.dll`。

</details>

### 练习 2：PE 导出转发 RVA 判别推理

在逆向分析一个疑似代理 DLL 时，你从其 PE 头中查到导出目录信息如下：
- `Export Directory RVA = 0x00004000`
- `Export Directory Size = 0x00000240`

查看 EAT（`AddressOfFunctions`）时发现两个导出项的 RVA 分别是：
- 函数 `Alpha`：`RVA = 0x00001080`
- 函数 `Beta`：`RVA = 0x00004128`

请判断哪一个是普通本地函数实现，哪一个是导出转发（Export Forwarder），并解释 Windows Loader 会如何处理 `Beta`。

<details><summary>点击查看参考答案与解析</summary>

导出目录在内存中的 RVA 区间为 `[0x00004000, 0x00004240)`：

- **函数 `Alpha`（`RVA = 0x00001080`）是普通本地函数实现**：该地址落在导出目录区间之外（通常处于 `.text` 代码节），Loader 会直接将其视作函数入口地址返回给调用方。
- **函数 `Beta`（`RVA = 0x00004128`）是导出转发项**：因为 `0x00004000 <= 0x00004128 < 0x00004240`，恰好位于导出目录内部。Windows Loader 不会把 `0x00004128` 当作可执行代码地址，而是从该地址读取一个以 `\0` 结尾的 ASCII 字符串（例如 `"target_orig.Beta"` 或 `"target_orig.#12"`），接着自动加载 `"target_orig.dll"` 并递归查找其中的目标导出函数地址，再将其回填给宿主进程。

</details>

### 练习 3：编写蓝队检测规则思路

结合本文第四节内容，如果你是一名 SOC 蓝队分析工程师，手中接入了终端全量 **Sysmon Event ID 7（ImageLoaded）** 日志，请写出 3 个核心筛选条件，用于精准捕获“常见系统 DLL 侧载”行为同时尽量减少误报。

<details><summary>点击查看参考答案与解析</summary>

一套高信噪比的 Sysmon Event ID 7 侧载狩猎逻辑可由以下条件组合构成：

1. **镜像文件名命中高频非 KnownDLL 系统库集合**：`ImageLoaded` 末尾文件名属于常见易被侧载的系统 DLL（如 `version.dll`、`winmm.dll`、`dbghelp.dll`、`dwmapi.dll`、`cryptsp.dll` 等）。
2. **加载路径偏离受信任系统目录**：`ImageLoaded` 路径**不**以 `C:\Windows\System32\`、`C:\Windows\SysWOW64\` 或 `C:\Windows\WinSxS\` 开头（特别是位于 `C:\Users\`、`C:\ProgramData\` 或普通应用目录中）。
3. **签名异常交叉验证（降噪核心）**：`Signed == "false"`，或 `SignatureStatus != "Valid"`，或宿主进程 `Image` 的数字签名厂商（如已合法签名的白名单应用）与被加载 DLL 的 `Signature` 厂商完全不匹配。

对于确实存在老旧第三方软件合法打包特定副本的场景，再按“宿主绝对路径 + DLL SHA256 哈希”做精确基线加白即可。

</details>

<!-- NEXT_STEP_NAV_START -->
---

> ⬅️ 上一课：[C# 托管代码与 Win32 P/Invoke 互操作机理](./04-c-dll-injector-tutorial-c-how-to-inject-a-dll.md) ｜ 📖 [本课目录](./README.md) ｜ ➡️ 下一课：[手动映射 DLL 核心机制：基址重定位、导入表解析与内存取证](./06-manual-mapping-dll-injection-tutorial-2of4.md)
