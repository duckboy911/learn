# 远程线程创建与 Windows Native API 分层解析（C++ Shellcode Tutorial Part 2: NCreateThreadEx & CreateRemoteThread）

> 📍 **当前位置**：[首页](../../../README.md) › [🧭 通关向导](../../../LEARNING-PATH.md) › [阶段 5](../../README.md) › [方向目录](../README.md) › [5.6.4 Windows 模块加载、注入与检测机制](./README.md) › 第 8 / 10 课

> | 项目 | 内容 |
> | :--- | :--- |
> | **所属阶段** | [阶段 5：细分方向进阶（6 大方向全深度展开）](../../README.md) |
> | **所属课程** | [5.6.4 Guided Hacking — DLL Injection 进程注入与内存操作](./README.md)（第 8 / 10 课） |
> | **原视频 / 课程直达** | [YouTube: C++ Shellcode Tutorial Part 2: NCreateThreadEx & CreateRemoteThread](https://www.youtube.com/watch?v=8Pc-pPeHAoo&list=PLImnJ48zGs7M&index=8) |
> | **时长 / 章节范围** | 22:00（线程本质与执行入口 → `CreateRemoteThread` 到 `NtCreateThreadEx` 系统分层 → Native API 存根与参数差异 → 静态导入审计与内核回调防御） |
> | **前置知识** | Windows 进程/线程基础、PE 导入表（IAT）与 `GetProcAddress` 动态解析、用户态/内核态切换（Syscall）基础、基础 C++ 与 Python 阅读能力 |
> | **资料溯源与严谨度标注** | 基于本集原视频元数据与对应核心逆向技术原理编写，原样本逐帧细节与偏移请对照原视频（注：原视频标题 `NCreateThreadEx` 实指 `NtCreateThreadEx`）；本文采用 Windows 底层与蓝队防御审计视角编写，不提供武器化注入器或规避载荷；本地分层模拟与审计代码已在 Linux（GCC 13.3 + Python 3.12）实测通过 |

## 本节学习目标

学完本课后，你将能够：

1. 准确绘制线程创建从 **Win32 子系统（`kernel32.dll` / `KernelBase.dll`）** 到 **Native API（`ntdll.dll`）** 再经 **`syscall`** 进入内核（`ntoskrnl.exe`）的完整调用链。
2. 理解 `CreateRemoteThread` 与未公开原生原语 `NtCreateThreadEx` 在参数模型、跨会话隔离与创建标志上的差异。
3. 掌握在静态分析中识别 IAT 显式导入与运行时动态解析 `ntdll` 函数的特征，理解为何绕过用户态钩子无法绕过内核回调。
4. 能够通过本地 C++ 分层模拟与 Python 审计脚本复现跨进程关系与 `StartAddress` 归属核验逻辑。

## 核心英文术语对照表

| 英文术语 | 中文含义 | 本课核心理解 |
| :--- | :--- | :--- |
| **Win32 API** | Windows 应用编程接口 | 由 `kernel32.dll`、`KernelBase.dll` 等子系统 DLL 导出的公开稳定接口，负责参数验证、兼容层转换与错误码映射 |
| **Native API** | Windows 原生系统接口 | 由 `ntdll.dll` 导出的底层 `Nt*` / `Zw*` 原语集合，直接装载系统调用号并触发 CPU 从 Ring 3 切入 Ring 0 |
| **`CreateRemoteThread`** | 远程线程创建 Win32 API | `kernel32.dll` 导出的经典接口，用于在指定进程地址空间中启动执行流，最终转发至底层原生接口 |
| **`NtCreateThreadEx`** | 原生扩展线程创建接口 | `ntdll.dll` 中统一的底层线程创建入口，支持扩展属性列表与精细控制标志，是现代 Windows 内核线程创建的底层通道 |
| **Syscall (System Call)** | 系统调用 | x64 架构下 CPU 通过 `syscall` 指令携带系统服务号（SSN）进入内核分发例程 `KiSystemCall64` 的硬件门控机制 |
| **Session Isolation** | 会话隔离 | Windows Vista 起引入的安全隔离架构，将系统服务隔离在 Session 0，限制了旧版线程创建路径跨会话直接交互 |
| **User-Mode Hook** | 用户态钩子 | 调试器或防护软件在 `kernel32.dll` / `ntdll.dll` 入口植入的拦截跳转，用于在陷入内核前审视调用参数 |
| **Kernel Callback** | 内核通知回调 | 驱动通过 `PsSetCreateThreadNotifyRoutine` 在 Ring 0 注册的全局观测点，对所有由内核创建的线程具备统一可见性 |
| **`StartAddress`** | 线程起始地址 | 新线程进入用户态后执行的首条指令虚拟地址；安全分析据此核验入口是否归属于合法已签名模块 |
| **`NTSTATUS`** | 原生状态码 | Native API 返回的 32 位结构化状态值（如 `0x00000000` 表示成功），上层 Win32 封装会将其映射为 `GetLastError` |
| **Dynamic API Resolution** | 动态 API 解析 | 不在 PE 导入表中直接声明目标函数，而是在运行时借助模块句柄与函数名检索导出表地址的编程与逆向常见模式 |

---

## 一、为什么线程如此核心？从 Win32 到 Native API 的分层架构

在上一课（线程劫持）中，我们剖析了如何借用目标进程**已有线程**的上下文。而本课回到最经典也最核心的执行原语：**请求操作系统内核为目标进程创建一条新线程**。

在 Windows 设计里，进程本身并不“运行”代码，真正执行指令的是进程内部的线程。每条线程拥有独立的寄存器上下文、用户态/内核态调用栈以及一个初始入口点 **`StartAddress`**。开发者和逆向工程师日常最常看到的跨进程启动入口是 `kernel32.dll!CreateRemoteThread`，而许多底层系统工具与安全研究样本则会进一步下探到 `ntdll.dll!NtCreateThreadEx`。

理解二者的关键，在于看清它们并非两条平行的通道，而是**上下级封装关系**——无论从哪一层发起，最终都必须跨越 `syscall` 边界汇入内核核心例程 `ntoskrnl.exe!PspCreateThread`：

```mermaid
flowchart TD
    APP["用户态程序（Ring 3）"] -->|"路径 A：标准 Win32 导入"| K32["kernel32.dll!CreateRemoteThread"]
    K32 --> KBASE["KernelBase.dll!CreateRemoteThreadEx"]
    KBASE --> NTDLL["ntdll.dll!NtCreateThreadEx"]
    APP -->|"路径 B：动态解析跳过上层封装"| NTDLL
    NTDLL -->|"mov r10, rcx + syscall"| KRNL["ntoskrnl.exe!KiSystemCall64"]
    KRNL --> PSP["ntoskrnl.exe!NtCreateThreadEx → PspCreateThread"]
    PSP --> CB["Ring 0 内核线程创建通知回调（统一审计观测点）"]
```

从架构图可以立即得出两条极为重要的工程结论：

1. **为什么部分样本偏好直接调用 `NtCreateThreadEx`？**
   - **跳过上层 Win32 封装与初级监控**：如果某监控组件仅在 `kernel32.dll!CreateRemoteThread` 入口放置了用户态钩子，直接通过 `ntdll.dll` 调用可以绕开该用户态切面。
   - **更细粒度的内核参数能力**：`NtCreateThreadEx` 允许直接传递 `OBJECT_ATTRIBUTES`、扩展属性列表（`PS_ATTRIBUTE_LIST`）以及更细分的线程创建标志位，并且在跨会话边界（Session 0 与用户会话之间）历史上比早期基于 `RtlCreateUserThread` 的路径表现更统一。
2. **为什么这种“下沉调用”并不能逃脱现代蓝队检测？**
   - 因为创建内核线程对象的权力完全掌握在 **Ring 0 操作系统内核**手中。只要调用穿过 `syscall` 指令进入 `ntoskrnl.exe!PspCreateThread`，内核就会触发系统级通知回调（如 `PsSetCreateThreadNotifyRoutine`），完整暴露创建者 PID、目标进程 PID 以及新线程的 `StartAddress`——**无论用户在 Ring 3 跳过了多少层 DLL，内核层视野始终完整无损**。

> [!TIP]
> **逆向视角衔接**：在 **IDA Pro** 或 **Ghidra** 中审查一个 PE 文件时，若导入表（IAT）完全没有出现 `CreateRemoteThread`，不要急于下结论说它没有跨进程启动行为。务必同时检查导入表是否包含 `GetModuleHandleA/W` + `GetProcAddress` 组合，并搜索字符串窗口中的 `"ntdll"`、`"NtCreateThreadEx"`，或检查是否存在自定义哈希遍历 PEB `InMemoryOrderModuleList` 的导出表解析循环。

---

## 二、深入对比：`CreateRemoteThread` vs `NtCreateThreadEx` 与系统调用存根

### 2.1 三级线程创建接口的核心语义对照

下表以官方文档与 Windows Internals 规范为基准，横向对比三级接口的架构差异：

| 对比维度 | `CreateRemoteThread` | `CreateRemoteThreadEx` | `NtCreateThreadEx` |
| :--- | :--- | :--- | :--- |
| **所在 DLL** | `kernel32.dll` | `KernelBase.dll` / `kernel32.dll` | `ntdll.dll` |
| **官方文档状态** | 官方完整公开（稳定 ABI） | 官方完整公开（Windows 7 / Server 2008 R2+ 引入） | 未正式公开（内部原生原语，Windows Vista+ 引入） |
| **返回值类型** | `HANDLE`（失败返回 `NULL`，查 `GetLastError`） | `HANDLE`（失败返回 `NULL`） | `NTSTATUS`（如 `STATUS_SUCCESS = 0`），句柄由出参返回 |
| **扩展属性支持** | 无（仅基础安全属性与栈大小） | 支持 `LPPROC_THREAD_ATTRIBUTE_LIST` | 原生支持 `PS_ATTRIBUTE_LIST` 与底层内核创建标志 |
| **典型静态链接方式** | 直接写入 PE 导入地址表（IAT） | 直接写入 PE 导入地址表（IAT） | 常通过 `GetProcAddress(GetModuleHandle("ntdll.dll"), ...)` 动态获取 |
| **内核观测可见性** | 触发内核线程创建回调 | 触发内核线程创建回调 | **同样触发**内核线程创建回调（同源进入 `PspCreateThread`） |

### 2.2 逆向必认：x64 `ntdll.dll` 的 `syscall` 存根长什么样？

当你用 x64dbg 或 WinDbg 反汇编 `ntdll!NtCreateThreadEx` 时，看到的并不是复杂的业务逻辑，而是一段高度规整的 **系统调用存根（Syscall Stub）**：

```text
ntdll!NtCreateThreadEx (典型 Windows x64 系统调用存根结构示意):
+----------------------------------------------------------------------+
|  mov  r10, rcx          ; 1. 硬件 syscall 会用 RCX 保存返回 RIP，    |
|                         ;    因此必须先将第 1 个参数备份到 R10       |
|  mov  eax, <SSN>        ; 2. 将系统服务号 (System Service Number)    |
|                         ;    载入 EAX（不同 Windows 版本号可能变化） |
|  test byte ptr [7FFE0308h], 1  ; 3. 检测 KUSER_SHARED_DATA 硬件标志  |
|  jnz  short fallback_int2e     ;    决定走快速 syscall 还是兼容中断  |
|  syscall                ; 4. CPU 切换至 Ring 0，进入 KiSystemCall64  |
|  ret                    ; 5. 内核执行完毕 sysret 返回，EAX=NTSTATUS  |
+----------------------------------------------------------------------+
```

这段 20 余字节的汇编是逆向 Windows 底层程序最值得背熟的模板之一。同时要注意一个初学者高频误区：在 **Ring 3 (`ntdll.dll`)** 中，导出的 `NtCreateThreadEx` 与 `ZwCreateThreadEx` 指向**完全相同的机器码地址**；二者的差异仅体现在 **Ring 0 内核态（`ntoskrnl.exe`）** 中——内核调用 `Zw*` 会先把当前线程的 `PreviousMode` 设为 `KernelMode` 以跳过用户态地址合法性探测，而 `Nt*` 则保持原有 `PreviousMode`。

### 2.3 动手复现：本地 C++17 模拟 Win32 / Native 分层与内核统一回调

为了让你亲手验证“无论从 Win32 封装层进入，还是直接跳过上层进入 Native 层，最终都会在内核回调处被同一道防线捕获”的架构原理，下面编写一个完全无害、零跨进程操作的本地单进程 C++17 教学程序 `api_layer_dispatch_lab.cpp`：

```cpp
#include <cstdint>
#include <cstdio>
#include <string>
#include <thread>
#include <vector>

// 模拟内核侧登记的受信任模块区间（用于校验新线程 StartAddress 归属）
struct TrustedModule {
    std::string name;
    uint64_t base_va;
    uint64_t size;
};

// 模拟传递给内核线程通知回调的事件结构（类比 PsSetCreateThreadNotifyRoutine）
struct KernelThreadCreateEvent {
    uint32_t creator_pid;
    uint32_t target_pid;
    uint64_t start_address;
    std::string entry_layer; // 记录是从 Win32 还是直接从 Native 层发起
};

static const std::vector<TrustedModule> kTrustedModules = {
    {"demo_host.exe", 0x00007FF700010000ULL, 0x00040000ULL},
    {"kernel32.dll",  0x00007FFA80000000ULL, 0x000C0000ULL},
};

// 模拟 Ring 0 内核线程创建回调：无论用户态走哪一层 API，内核必然统一捕获
void kernel_thread_notify_callback(const KernelThreadCreateEvent& ev) {
    bool is_cross_process = (ev.creator_pid != ev.target_pid);
    std::string owner_module = "<Unbacked / MEM_PRIVATE>";

    for (const auto& mod : kTrustedModules) {
        if (ev.start_address >= mod.base_va &&
            ev.start_address < mod.base_va + mod.size) {
            owner_module = mod.name;
            break;
        }
    }

    bool suspicious = is_cross_process || (owner_module == "<Unbacked / MEM_PRIVATE>");
    std::printf("  [Ring0 回调] 来源=%s | CreatorPID=%u -> TargetPID=%u | "
                "StartAddr=0x%016llX (%s) | 判定=%s\n",
                ev.entry_layer.c_str(),
                ev.creator_pid,
                ev.target_pid,
                static_cast<unsigned long long>(ev.start_address),
                owner_module.c_str(),
                suspicious ? "AUDIT_ALERT" : "ALLOW");
}

// 模拟内核核心例程 ntoskrnl!PspCreateThread（所有线程创建路径的最终汇合点）
int32_t kernel_psp_create_thread(uint32_t creator_pid, uint32_t target_pid,
                                 uint64_t start_address, const std::string& entry_layer) {
    // 1. 触发内核层全局线程创建通知回调（不可被用户态绕过）
    kernel_thread_notify_callback({creator_pid, target_pid, start_address, entry_layer});

    // 2. 在本进程内安全启动一个真实的无害标准库工作线程用于演示生命周期
    if (creator_pid == target_pid) {
        std::thread worker([]() {
            std::printf("  [本地工作线程] 已在隔离教学进程内正常启动并安全退出。\n");
        });
        worker.join();
    }
    return 0; // 模拟 NTSTATUS STATUS_SUCCESS (0x00000000)
}

// 模拟 ntdll.dll!NtCreateThreadEx（Ring 3 Native API 存根，直接陷入内核）
int32_t sim_ntdll_NtCreateThreadEx(uint32_t creator_pid, uint32_t target_pid,
                                   uint64_t start_address, const std::string& caller_tag) {
    std::printf("  -> 进入 ntdll!NtCreateThreadEx -> 执行 syscall 陷入内核\n");
    return kernel_psp_create_thread(creator_pid, target_pid, start_address, caller_tag);
}

// 模拟 kernel32.dll!CreateRemoteThread（Win32 子系统封装层，逐级转发至 ntdll）
bool sim_kernel32_CreateRemoteThread(uint32_t creator_pid, uint32_t target_pid,
                                     uint64_t start_address) {
    std::printf("  -> 进入 kernel32!CreateRemoteThread -> 转发至 KernelBase!CreateRemoteThreadEx\n");
    int32_t status = sim_ntdll_NtCreateThreadEx(
        creator_pid, target_pid, start_address, "Win32 -> Native");
    return (status == 0);
}

int main() {
    std::printf("=== 场景 A：正常本地线程创建（经由 Win32 标准封装链路）===\n");
    sim_kernel32_CreateRemoteThread(2048, 2048, 0x00007FF700012A00ULL);

    std::printf("\n=== 场景 B：跨进程请求直接调用 Native 层（跳过 Win32 封装）===\n");
    sim_ntdll_NtCreateThreadEx(9102, 2048, 0x0000026000040000ULL, "Direct Native API");

    return 0;
}
```

在本地终端编译并运行：

```bash
g++ -std=c++17 -O2 -Wall -Wextra -pthread /tmp/api_layer_dispatch_lab.cpp -o /tmp/api_layer_dispatch_lab
/tmp/api_layer_dispatch_lab
```

实际运行输出：

```text
=== 场景 A：正常本地线程创建（经由 Win32 标准封装链路）===
  -> 进入 kernel32!CreateRemoteThread -> 转发至 KernelBase!CreateRemoteThreadEx
  -> 进入 ntdll!NtCreateThreadEx -> 执行 syscall 陷入内核
  [Ring0 回调] 来源=Win32 -> Native | CreatorPID=2048 -> TargetPID=2048 | StartAddr=0x00007FF700012A00 (demo_host.exe) | 判定=ALLOW
  [本地工作线程] 已在隔离教学进程内正常启动并安全退出。

=== 场景 B：跨进程请求直接调用 Native 层（跳过 Win32 封装）===
  -> 进入 ntdll!NtCreateThreadEx -> 执行 syscall 陷入内核
  [Ring0 回调] 来源=Direct Native API | CreatorPID=9102 -> TargetPID=2048 | StartAddr=0x0000026000040000 (<Unbacked / MEM_PRIVATE>) | 判定=AUDIT_ALERT
```

从输出可以清晰看到：即便场景 B 跳过了 `kernel32` 与 `KernelBase` 两层用户态封装，它依然无可避免地落入 `[Ring0 回调]`，并在 `CreatorPID != TargetPID` 与 `StartAddr` 归属校验中同时触发高风险告警。

---

## 三、逆向识别与蓝队防御检测实战

在蓝队威胁建模中，跨进程线程创建结合 Native API 直接调用主要归属于两类高层行为主题：**跨进程执行控制（Process Execution Control）**与**监控规避企图（Defense Evasion）**。成熟的终端安全与反作弊架构通过“静态 + 动态内核”三道防线实现立体防护：

1. **内核线程通知与起始地址校验（Kernel Notify + StartAddress Validation）**：在内核线程创建回调中，同时检查 `CreatorPID != TargetPID` 以及 `StartAddress` 的虚拟内存属性。若起始地址落入无磁盘文件映射的私有可执行内存，或直指敏感系统动态加载函数，即触发阻断或取证采集。
2. **受保护进程与句柄权限治理（PPL & Handle Access Control）**：借助 Windows 受保护进程轻量级模型（PPL）与内核对象回调，拒绝外部未授权进程获取 `PROCESS_CREATE_THREAD` 与远程内存写权限。
3. **导入特征与动态解析审计（Static & Runtime API Auditing）**：在静态分析阶段重点审查 `GetProcAddress` 对 `ntdll.dll` 原生原语的动态查找模式，配合运行时调用栈检查判断系统调用是否源自合法 `ntdll.dll` 地址空间。

> [!TIP]
> **逆向视角衔接**：使用 **x64dbg** 调试疑似采用动态解析 Native API 的合法研究样本时，直接在 `kernel32!CreateRemoteThread` 下断点可能会完全不命中；改为直接对 **`ntdll!NtCreateThreadEx`** 下断点，往往能第一时间在所有线程创建路径的必经咽喉处断下；在 x64 下可直接从第 4 参数 `R9` 读取目标进程句柄 `ProcessHandle`，并从栈参数 `[RSP+0x28]`（第 5 参数）读取线程入口 `StartRoutine`（`StartAddress`）。

### 3.1 动手复现：静态解析特征与内核线程事件联合审计脚本

下面编写一个零依赖的 Python 3 离线审计脚本 `remote_thread_auditor.py`，同时演示静态特征初筛（识别 Win32 导入与 `ntdll` 动态解析线索）以及模拟内核回调日志的 `StartAddress` 归属核验：

```python
#!/usr/bin/env python3
"""
本地教学演示：静态导入特征识别 + 内核线程创建遥测审计工具。
全程基于内置教学数据集离线分析，不执行任何跨进程操作。
"""

from dataclasses import dataclass
from typing import Dict, List, Tuple


@dataclass(frozen=True)
class BinaryStaticProfile:
    """模拟从 IDA / PE 解析器提取的二进制静态特征摘要。"""
    filename: str
    imported_apis: List[str]
    extracted_strings: List[str]


@dataclass(frozen=True)
class ThreadCreateTelemetry:
    """模拟内核线程创建回调记录（CreatorPID -> TargetPID 与起始地址）。"""
    event_id: int
    creator_pid: int
    target_pid: int
    start_address: int


def audit_static_resolution_patterns(profiles: List[BinaryStaticProfile]) -> None:
    """识别显式导入跨进程线程 API 或运行时动态解析 Native API 的静态特征。"""
    print("=" * 72)
    print("[1] 静态导入表与动态解析特征审计")
    print("=" * 72)

    for prof in profiles:
        imports = set(prof.imported_apis)
        strings = set(prof.extracted_strings)
        findings: List[str] = []

        # 检查是否直接通过 IAT 导入 Win32 远程线程 API
        if "CreateRemoteThread" in imports or "CreateRemoteThreadEx" in imports:
            findings.append("IAT 显式导入 Win32 远程线程创建接口")

        # 检查是否具备运行时按名称解析 ntdll Native API 的典型组合特征
        has_dynamic_loader = {"GetModuleHandleA", "GetModuleHandleW"}.intersection(imports) and (
            "GetProcAddress" in imports
        )
        if has_dynamic_loader and ("NtCreateThreadEx" in strings or "ntdll.dll" in strings):
            findings.append("存在 GetProcAddress + ntdll/NtCreateThreadEx 动态解析特征")

        level = "REVIEW" if findings else "CLEAN"
        print(f"- 样本: {prof.filename:<24} | 评级: {level}")
        if findings:
            for item in findings:
                print(f"    * {item}")
        else:
            print("    * 未发现跨进程线程创建或敏感 Native API 动态解析痕迹")


def audit_kernel_thread_events(
    events: List[ThreadCreateTelemetry],
    module_ranges: Dict[str, Tuple[int, int]],
) -> None:
    """基于内核线程回调字段，校验跨进程关系与 StartAddress 模块归属。"""
    print("\n" + "=" * 72)
    print("[2] 内核线程创建事件 StartAddress 归属校验")
    print("=" * 72)

    for ev in events:
        owner_mod = "<Unbacked / MEM_PRIVATE>"
        for mod_name, (start_va, end_va) in module_ranges.items():
            if start_va <= ev.start_address < end_va:
                owner_mod = mod_name
                break

        reasons: List[str] = []
        if ev.creator_pid != ev.target_pid:
            reasons.append(f"跨进程创建（CreatorPID={ev.creator_pid} -> TargetPID={ev.target_pid}）")
        if owner_mod == "<Unbacked / MEM_PRIVATE>":
            reasons.append("StartAddress 位于无磁盘镜像映射的匿名内存区域")

        verdict = "HIGH_RISK" if reasons else "NORMAL"
        print(
            f"- Event #{ev.event_id}: StartAddr=0x{ev.start_address:016X} "
            f"({owner_mod}) | 判定: {verdict}"
        )
        for reason in reasons:
            print(f"    * {reason}")


def main() -> None:
    static_profiles = [
        BinaryStaticProfile(
            filename="normal_calculator.exe",
            imported_apis=["CreateThread", "WaitForSingleObject", "CloseHandle"],
            extracted_strings=["CalcWindow", "Ready"],
        ),
        BinaryStaticProfile(
            filename="demo_win32_tool.exe",
            imported_apis=["OpenProcess", "CreateRemoteThread", "CloseHandle"],
            extracted_strings=["TargetProcess"],
        ),
        BinaryStaticProfile(
            filename="demo_native_loader.exe",
            imported_apis=["GetModuleHandleW", "GetProcAddress", "CloseHandle"],
            extracted_strings=["ntdll.dll", "NtCreateThreadEx"],
        ),
    ]

    trusted_modules = {
        "target_app.exe": (0x00007FF700010000, 0x00007FF700050000),
        "kernel32.dll":   (0x00007FFA80000000, 0x00007FFA800C0000),
        "ntdll.dll":      (0x00007FFAB0000000, 0x00007FFAB01F0000),
    }

    kernel_events = [
        ThreadCreateTelemetry(event_id=101, creator_pid=3020, target_pid=3020, start_address=0x00007FF700014400),
        ThreadCreateTelemetry(event_id=102, creator_pid=7740, target_pid=3020, start_address=0x0000024000080000),
    ]

    audit_static_resolution_patterns(static_profiles)
    audit_kernel_thread_events(kernel_events, trusted_modules)


if __name__ == "__main__":
    main()
```

实际运行输出：

```text
========================================================================
[1] 静态导入表与动态解析特征审计
========================================================================
- 样本: normal_calculator.exe    | 评级: CLEAN
    * 未发现跨进程线程创建或敏感 Native API 动态解析痕迹
- 样本: demo_win32_tool.exe      | 评级: REVIEW
    * IAT 显式导入 Win32 远程线程创建接口
- 样本: demo_native_loader.exe   | 评级: REVIEW
    * 存在 GetProcAddress + ntdll/NtCreateThreadEx 动态解析特征

========================================================================
[2] 内核线程创建事件 StartAddress 归属校验
========================================================================
- Event #101: StartAddr=0x00007FF700014400 (target_app.exe) | 判定: NORMAL
- Event #102: StartAddr=0x0000024000080000 (<Unbacked / MEM_PRIVATE>) | 判定: HIGH_RISK
    * 跨进程创建（CreatorPID=7740 -> TargetPID=3020）
    * StartAddress 位于无磁盘镜像映射的匿名内存区域
```

> [!WARNING]
> **Native API 工程坑点与安全合规边界**：
> 1. **未公开接口的跨版本脆弱性**：`NtCreateThreadEx` 及其系统服务号（SSN）不属于微软承诺永久稳定的公开 ABI，硬编码系统调用号或结构体偏移极易在 Windows 功能更新后触发蓝屏或调用失败。
> 2. **切勿混淆 Ring 3 与 Ring 0 的 `Nt*` / `Zw*` 语义**：在用户态 `ntdll.dll` 中两者指向同一段存根，不存在“调 `Zw*` 比 `Nt*` 权限更高”的说法；二者仅在内核驱动编程中因 `PreviousMode` 处理机制不同而有区别。
> 3. **严格遵守安全合规底线**：所有关于线程创建与内存布局的探索均须限定在隔离实验环境与自有测试程序中进行，严禁针对未经授权的线上服务、多人联机游戏或第三方受保护软件执行跨进程操作。

---

## 课后动手小练习

### 练习 1：`ntdll` 系统调用存根为何要先执行 `mov r10, rcx`？

在观察 Windows x64 `ntdll!NtCreateThreadEx` 反汇编时，第一条指令总是 `mov r10, rcx`。请结合 x86-64 硬件指令特性与 Windows x64 调用约定解释其原因。

<details><summary>点击查看参考答案与解析</summary>

按照 Windows x64 调用约定，函数的第 1 个整型/指针参数通过 `RCX` 寄存器传入。但 x86-64 的硬件 `syscall` 指令在从用户态切入内核态时，CPU 会自动把下一条指令的返回地址（`RIP`）覆写进 `RCX`（同时把 `RFLAGS` 存入 `R11`）。因此 `ntdll` 存根必须在执行 `syscall` 之前，先将第 1 个参数从 `RCX` 转移至 `R10` 保存，供内核分发例程读取。

</details>

### 练习 2：直接调用 `NtCreateThreadEx` 能否躲过内核级防御？

既然部分程序选择绕开 `kernel32!CreateRemoteThread` 而直接动态解析调用 `ntdll!NtCreateThreadEx`，这在面对现代 EDR 与反作弊内核驱动时为何仍然会暴露？

<details><summary>点击查看参考答案与解析</summary>

直接调用 `NtCreateThreadEx` 仅跳过位于用户态上层 DLL（`kernel32.dll` / `KernelBase.dll`）的包装与用户态钩子。无论用户态如何绕行，创建操作系统线程对象最终必须经由 `syscall` 进入 `ntoskrnl.exe!PspCreateThread`。内核安全驱动注册在 Ring 0 的线程创建通知回调会在对象初始化阶段统一捕获创建者 PID、目标 PID 以及 `StartAddress`，因此无法靠更换用户态 API 入口屏蔽内核视野。

</details>

### 练习 3：扩展 `remote_thread_auditor.py` 识别系统加载入口地址

在某些跨进程加载场景中，新线程的 `StartAddress` 并不指向 `MEM_PRIVATE`，而是恰好指向 `kernel32.dll` 内的模块加载导出函数（如 `LoadLibraryW`）。请扩展本课的 `remote_thread_auditor.py`：传入一个敏感导出地址字典 `sensitive_exports`，当跨进程线程的 `start_address` 命中其中任一地址时，追加一条“跨进程线程直指敏感系统加载导出函数”告警。

<details><summary>点击查看参考答案与解析</summary>

可以在 `audit_kernel_thread_events` 中新增参数 `sensitive_exports: Dict[int, str]`，并在跨进程判定分支后补充精准地址匹配逻辑：

```python
        # 若发生跨进程创建，进一步检查是否直接以系统加载器导出函数作为线程入口
        if ev.creator_pid != ev.target_pid and ev.start_address in sensitive_exports:
            export_name = sensitive_exports[ev.start_address]
            reasons.append(f"跨进程线程直指敏感系统导出入口（{export_name}）")
```

通过将“跨进程关系”与“敏感系统导出入口”叠加判定，即可在不依赖无镜像内存告警的前提下，精准识别基于合法系统 DLL 入口的跨进程模块加载行为。

</details>

<!-- NEXT_STEP_NAV_START -->
---

> ⬅️ 上一课：[线程上下文机制与线程劫持原理解析](./07-ccpp-shellcode-tutorial-part-3-thread-hijacking.md) ｜ 📖 [本课目录](./README.md) ｜ ➡️ 下一课：[Windows 消息钩子机制与回调注入原理剖析](./09-ccpp-shellcode-tutorial-part-4-setwindowshookex.md)
