# Windows 消息钩子机制与回调注入原理剖析（C++ Shellcode Tutorial Part 4: SetWindowsHookEx）

> 📍 **当前位置**：[首页](../../../README.md) › [🧭 通关向导](../../../LEARNING-PATH.md) › [阶段 5](../../README.md) › [方向目录](../README.md) › [5.6.4 Windows 模块加载、注入与检测机制](./README.md) › 第 9 / 10 课

> | 项目 | 内容 |
> | :--- | :--- |
> | **所属阶段** | [阶段 5：细分方向进阶（6 大方向全深度展开）](../../README.md) |
> | **所属课程** | [5.6.4 Guided Hacking — DLL Injection 进程注入与内存操作](./README.md)（第 9 / 10 课） |
> | **原视频 / 课程直达** | [YouTube: C++ Shellcode Tutorial Part 4: SetWindowsHookEx](https://www.youtube.com/watch?v=onT3ziiz-30&list=PLImnJ48zGs7M&index=9) |
> | **时长 / 章节范围** | 27:09（GUI 消息循环与钩子链机制 → `SetWindowsHookEx` 跨进程触发与 `win32k` 回调派发 → UIPI 权限边界与本地模拟 → 逆向分析与蓝队检测审计） |
> | **前置知识** | Windows 进程/线程基础、DLL 导出表与 `LoadLibrary`/`GetProcAddress` 机制、Windows 用户态/内核态切换基础、基础 C++ 与 Python 阅读能力 |
> | **资料溯源与严谨度标注** | 基于本集原视频元数据与对应核心逆向技术原理编写，原样本逐帧细节与偏移请对照原视频；本文采用 Windows 图形子系统原理与蓝队防御审计视角编写，不提供键盘记录器或武器化跨进程注入载荷；本地钩子链模拟与离线审计代码已在 Linux（GCC 13.3 + Python 3.12）实测通过 |

## 本节学习目标

学完本课后，你将能够：

1. 理解 Windows GUI 线程的消息队列模型与 `SetWindowsHookEx` 经 `win32k.sys` 登记钩子链的流程。
2. 阐明**局部钩子**与**跨进程/全局钩子**在 DLL 映射条件、消息触发依赖与 `CallNextHookEx` 链式传递上的差异。
3. 掌握 **UIPI（用户界面特权隔离）**与进程位数（x86/x64）对窗口消息挂钩构成的底层安全边界。
4. 通过本地 C++17 钩子链模拟与 Python 离线审计脚本，识别静态导入特征、跨进程非签名 DLL 挂钩风险与未卸载泄露。

## 核心英文术语对照表

| 英文术语 | 中文含义 | 本课核心理解 |
| :--- | :--- | :--- |
| **Windows Message Loop** | Windows 消息循环 | GUI 线程调用 `GetMessage`/`PeekMessage` 与 `DispatchMessage` 消费事件的主循环 |
| **`SetWindowsHookEx`** | 安装消息钩子 API | `user32.dll` 导出接口，向指定线程或全局桌面的钩子链登记回调函数 |
| **Hook Chain** | 钩子链 | `win32k.sys` 维护的回调链表，按后进先出（LIFO）顺序分发窗口消息 |
| **`HOOKPROC`** | 钩子回调签名 | `LRESULT CALLBACK HookProc(int nCode, WPARAM wParam, LPARAM lParam)` 入口约定 |
| **`CallNextHookEx`** | 传递至下一钩子 | 回调处理完毕后将钩子通知交由链中下一 `HOOKPROC` 的接口；漏调会截断下游钩子链 |
| **`UnhookWindowsHookEx`** | 卸载消息钩子 | 从钩子链注销指定钩子句柄的清理接口，避免钩子长期残留 |
| **`win32k.sys`** | 内核图形子系统 | 管理窗口对象、消息分发与钩子链的内核组件，`user32.dll` 系统调用落点 |
| **`KiUserCallbackDispatcher`** | 用户态内核回调分发器 | `ntdll.dll` 内部入口，内核向目标 GUI 线程投递回调时借此切回用户态 |
| **UIPI** | 用户界面特权隔离 | 禁止低完整性进程向高完整性窗口发送敏感消息或挂载钩子的安全边界 |
| **`GetWindowThreadProcessId`** | 获取窗口所属线程/进程 | 根据窗口句柄 `HWND` 反查创建该窗口的 TID 与 PID 的基础接口 |
| **Low-Level Hook (`*_LL`)** | 低层输入钩子 | 如 `WH_KEYBOARD_LL`，回调在安装者自身消息循环中执行，无需向目标加载 DLL |

---

## 一、Windows 窗口消息子系统与 `SetWindowsHookEx` 架构解析

与前两课的远程线程创建和线程上下文劫持不同，`SetWindowsHookEx` 原本是 Windows 为图形界面生态设计的**合法事件扩展机制**，广泛用于输入法（IME）、屏幕阅读器、全局快捷键与 UI 测试框架。要理解它为何频繁出现在跨进程加载与输入监控研究（含本课提及的钩子挂载与 `ReadProcessMemory` 状态观测）中，必须看清其在用户态与内核图形子系统间的调用链路：

```mermaid
flowchart TD
    INST["安装进程（Ring 3）"] -->|"调用 SetWindowsHookEx"| U32["user32.dll 封装层"]
    U32 -->|"Win32k 系统调用"| W32K["win32k.sys 图形内核（检查 UIPI 并登记钩子链）"]
    GUI["目标 GUI 线程（Ring 3）"] -->|"调用 GetMessage 或 PeekMessage"| W32K
    W32K -->|"命中挂钩事件，触发用户态回调"| CB["ntdll.dll!KiUserCallbackDispatcher"]
    CB -->|"按需将指定 DLL 映射入目标进程"| PROC["执行 DLL 导出的 HOOKPROC 回调"]
    PROC -->|"调用 CallNextHookEx"| NEXT["传递至钩子链中的下一 HOOKPROC"]
    NEXT -->|"返回至 GetMessage 或 win32k"| LOOP["应用消息循环经 DispatchMessage 派发至 WndProc"]
```

从调用链可提炼出四个关键底层机制：

1. **跨进程标准钩子必须位于独立 DLL 中**：进程虚拟地址空间相互隔离。针对外部 GUI 线程挂载标准钩子（如 `WH_GETMESSAGE`）时，回调必须在目标线程上下文中运行，因此 Windows 要求回调函数导出自独立 DLL，由系统在触发消息时按需将其映射入目标进程。
2. **被动触发依赖消息队列**：登记完成后回调不会立即执行，仅当目标线程具备 GUI 消息队列并调用 `GetMessage`/`PeekMessage` 或内核派发匹配事件时，`win32k.sys` 才经 `KiUserCallbackDispatcher` 唤起回调；无消息循环的后台线程不会触发。
3. **UIPI 与进程位数安全边界**：**UIPI** 校验双方令牌的完整性级别，低完整性进程无法向中/高完整性窗口挂钩；此外 32 位与 64 位进程无法跨架构直接向对方映射同位数钩子 DLL。
4. **标准钩子与低层（`*_LL`）钩子的差异**：`WH_KEYBOARD` 会将 DLL 映射进目标进程，而 `WH_KEYBOARD_LL` 的回调始终在**安装者自身线程的消息循环**中执行，无需加载外部 DLL，但若阻塞过久会被系统超时绕过。

> [!TIP]
> **逆向视角衔接**：在 **IDA Pro** 或 **Ghidra** 中审查 PE 文件时，若导入表同时出现 `FindWindowW`、`GetWindowThreadProcessId`、`LoadLibraryW`、`GetProcAddress` 与 `SetWindowsHookExW`，即可迅速锁定跨进程消息挂钩逻辑；随后转入配套 DLL 的导出表，定位符合 `HOOKPROC` 签名且调用 `CallNextHookEx` 的函数即可直达核心回调。

---

## 二、钩子类型对照、链式结构与本地安全模拟实验

### 2.1 常见消息钩子类型横向对比

不同类型的钩子在触发时机、是否需要向目标进程加载 DLL 以及安全审计关注点上差异显著：

| 钩子类型 | 触发时机 | 跨进程时是否向目标加载 DLL | 合法工程用途 | 安全分析关注点 |
| :--- | :--- | :--- | :--- | :--- |
| **`WH_GETMESSAGE`** | 线程调用 `GetMessage`/`PeekMessage` 取出消息时 | 是（需独立 DLL） | 界面辅助、快捷键扩展 | 常被用于将非预期 DLL 引入指定 GUI 进程 |
| **`WH_CALLWNDPROC`** | 系统向目标窗口过程 `WndProc` 发送消息前 | 是（需独立 DLL） | 窗口布局调试、UI 框架监听 | 观察窗口状态变化与在 `WndProc` 执行前监控特定控制消息（注：`WH_CALLWNDPROC` 仅可观测，不能修改或阻断消息） |
| **`WH_CBT`** | 窗口创建、激活、移动、销毁等生命周期事件前 | 是（需独立 DLL） | 窗口管理器、自动化测试工具 | 全局挂载时会波及同会话大量图形进程 |
| **`WH_KEYBOARD_LL`** | 底层键盘输入事件进入线程输入队列之前 | 否（在安装者自身消息循环执行） | 全局热键、无障碍辅助输入 | 高风险输入监听切面，常涉及键盘记录风险审计 |

### 2.2 `win32k` 钩子链内存逻辑与 LIFO 传递模型

在内核图形子系统内部，同一类钩子以链表形式串联，**新安装的钩子插入链首（LIFO，后进先出）**。每次目标 GUI 线程拉取消息时，系统按如下顺序逐级派发：

```text
目标 GUI 线程调用 GetMessage() -> 陷入 win32k.sys 的 WH_GETMESSAGE 钩子链头部:

  +-------------------------+       CallNextHookEx()       +-------------------------+
  | Hook Node #2 (最新安装) | ---------------------------> | Hook Node #1 (较早安装) |
  | 模块: plugin_b.dll      |                              | 模块: local_ime.dll     |
  +-------------------------+                              +-------------------------+
                                                                        |
                                                                返回至 win32k.sys
                                                                / GetMessage()
                                                                        v
                                                           +-------------------------+
                                                           | 应用消息循环            |
                                                           | 调用 DispatchMessage()  |
                                                           +-------------------------+
                                                                        |
                                                                        v
                                                           +-------------------------+
                                                           | 目标窗口过程 WndProc    |
                                                           | (正常处理 WM_* 消息)    |
                                                           +-------------------------+

  关键机制辨析（按 Microsoft Win32 官方文档）：
  1. CallNextHookEx() 仅负责将钩子通知传递给链中的下一个 HOOKPROC，并不负责把消息派发给 WndProc；
     若某节点漏调 CallNextHookEx()，被截断的是下游钩子链（后续 HookNode 收不到通知）。
  2. 目标窗口 WndProc 是否仍会收到消息，取决于具体钩子类型：
     - WH_GETMESSAGE / WH_CALLWNDPROC：漏调 CallNextHookEx() 不会阻断消息抵达 WndProc；
       其中 WH_GETMESSAGE 若要丢弃消息，需将 MSG.message 改写为 WM_NULL（而 WH_CALLWNDPROC 仅可观测）。
     - WH_KEYBOARD / WH_KEYBOARD_LL / WH_MOUSE / WH_CBT：阻断事件送达目标窗口依赖回调返回非零 LRESULT，
       而非单纯省略 CallNextHookEx()。
```

### 2.3 动手复现：本地 C++17 模拟 `win32k` 钩子链、UIPI 边界与消息派发

为了在不涉及任何跨进程修改的前提下彻底掌握 UIPI 校验、LIFO 钩子链顺序以及 `UnhookWindowsHookEx` 卸载语义，下面编写一个完全无害的本地单进程 C++17 教学程序 `win_hook_chain_lab.cpp`：

```cpp
#include <cstdint>
#include <cstdio>
#include <functional>
#include <string>
#include <vector>

// 模拟 Windows 完整性级别（UIPI 权限隔离的核心维度）
enum class IntegrityLevel : int {
    Low = 1,
    Medium = 2,
    High = 3
};

const char* integrity_name(IntegrityLevel lvl) {
    switch (lvl) {
        case IntegrityLevel::Low:    return "Low";
        case IntegrityLevel::Medium: return "Medium";
        case IntegrityLevel::High:   return "High";
    }
    return "Unknown";
}

// 模拟 Win32 窗口消息结构（简化版 MSG）
constexpr uint32_t kWmNull = 0x0000;

struct WindowMessage {
    uint32_t msg_id;
    std::string description;
};

// 模拟挂载在 win32k WH_GETMESSAGE 钩子链上的单个钩子节点（对应 HOOK 对象）
struct HookNode {
    uint32_t hook_id;
    uint32_t installer_pid;
    uint32_t target_pid;
    std::string module_name;
    bool is_signed_module;
    std::function<bool(WindowMessage&)> callback; // 返回 true 表示继续调用 CallNextHookEx
};

// 模拟 Win32k 图形子系统的 WH_GETMESSAGE 消息钩子管理器
class Win32kHookSubsystem {
public:
    Win32kHookSubsystem(uint32_t target_pid, IntegrityLevel target_il)
        : target_pid_(target_pid), target_il_(target_il) {}

    // 模拟 user32!SetWindowsHookEx 陷入 win32k 时的安全校验与入链
    uint32_t register_hook(uint32_t installer_pid,
                           IntegrityLevel installer_il,
                           const std::string& module_name,
                           bool is_signed_module,
                           std::function<bool(WindowMessage&)> cb) {
        // 1. UIPI 边界校验：低完整性进程禁止向高完整性目标窗口挂载钩子
        if (static_cast<int>(installer_il) < static_cast<int>(target_il_)) {
            std::printf("  [win32k 拦截] UIPI 拒绝挂钩: InstallerPID=%u (%s) -> TargetPID=%u (%s)\n",
                        installer_pid, integrity_name(installer_il),
                        target_pid_, integrity_name(target_il_));
            return 0;
        }

        // 2. 安全审计记录：跨进程且模块未签名时输出高风险告警
        bool cross_proc = (installer_pid != target_pid_);
        if (cross_proc && !is_signed_module) {
            std::printf("  [安全审计告警] 跨进程非签名 DLL 挂钩企图: PID %u -> PID %u | 模块=%s\n",
                        installer_pid, target_pid_, module_name.c_str());
        } else {
            std::printf("  [win32k 登记] 钩子入链成功: HookID=%u | 模块=%s | 跨进程=%s\n",
                        next_id_, module_name.c_str(), cross_proc ? "是" : "否");
        }

        HookNode node{next_id_, installer_pid, target_pid_, module_name, is_signed_module, std::move(cb)};
        // Windows 钩子链采用头插法（LIFO）：最新安装的钩子最先收到消息
        hook_chain_.insert(hook_chain_.begin(), std::move(node));
        return next_id_++;
    }

    // 模拟目标 GUI 线程调用 GetMessage/PeekMessage 时由 KiUserCallbackDispatcher 触发 WH_GETMESSAGE 链式派发
    void dispatch_message(WindowMessage& msg) {
        std::printf("\n[消息派发] 目标线程(PID=%u) 调用 GetMessage 拉取消息 0x%04X (%s)\n",
                    target_pid_, msg.msg_id, msg.description.c_str());

        for (const auto& node : hook_chain_) {
            std::printf("  -> 经由 KiUserCallbackDispatcher 调用 HookID=%u [%s]\n",
                        node.hook_id, node.module_name.c_str());
            bool call_next = node.callback(msg);
            if (!call_next) {
                // WH_GETMESSAGE 规范：漏调 CallNextHookEx 仅截断下游钩子链，不阻断 GetMessage 返回消息给消息循环
                std::printf("  [钩子链中断警告] HookID=%u 未调用 CallNextHookEx，下游钩子节点将无法收到通知！\n",
                            node.hook_id);
                break;
            }
        }

        // 钩子链执行完毕后返回 GetMessage，再由应用消息循环调用 DispatchMessage 交给 WndProc
        if (msg.msg_id == kWmNull) {
            std::printf("  -> 消息已被改写为 WM_NULL (0x0000)，目标窗口过程 WndProc 忽略此消息。\n");
        } else {
            std::printf("  -> GetMessage 返回消息 0x%04X 至应用消息循环，经 DispatchMessage 抵达目标窗口过程 WndProc。\n",
                        msg.msg_id);
        }
    }

    // 模拟 UnhookWindowsHookEx 卸载钩子
    void unhook(uint32_t hook_id) {
        for (auto it = hook_chain_.begin(); it != hook_chain_.end(); ++it) {
            if (it->hook_id == hook_id) {
                std::printf("\n[win32k 卸载] 已移除 HookID=%u [%s]\n",
                            it->hook_id, it->module_name.c_str());
                hook_chain_.erase(it);
                return;
            }
        }
    }

private:
    uint32_t target_pid_;
    IntegrityLevel target_il_;
    uint32_t next_id_ = 1001;
    std::vector<HookNode> hook_chain_;
};

int main() {
    // 假设目标是一个以 Medium 完整性运行的本地 GUI 教学窗口（PID=4200）
    Win32kHookSubsystem gui_target(4200, IntegrityLevel::Medium);

    std::printf("=== 步骤 1：不同来源尝试注册窗口消息钩子 ===\n");
    // 场景 A：本进程合法 UI 辅助组件注册局部钩子
    uint32_t h1 = gui_target.register_hook(
        4200, IntegrityLevel::Medium, "local_ime_helper.dll", true,
        [](WindowMessage& msg) {
            std::printf("     [local_ime_helper.dll] 观测到消息 0x%04X，调用 CallNextHookEx 放行\n", msg.msg_id);
            return true;
        });

    // 场景 B：低完整性沙箱进程试图向 Medium 进程挂钩（被 UIPI 直接阻断）
    gui_target.register_hook(
        8100, IntegrityLevel::Low, "sandbox_probe.dll", false,
        [](WindowMessage&) { return true; });

    // 场景 C：同级跨进程未签名模块挂钩（触发安全审计告警，并按 LIFO 排到链首）
    uint32_t h3 = gui_target.register_hook(
        9050, IntegrityLevel::Medium, "unsigned_demo_hook.dll", false,
        [](WindowMessage& msg) {
            std::printf("     [unsigned_demo_hook.dll] 优先收到消息 0x%04X，调用 CallNextHookEx 继续传递\n", msg.msg_id);
            return true;
        });

    std::printf("\n=== 步骤 2：目标线程拉取消息，观察 LIFO 链式触发顺序 ===");
    WindowMessage wm_char{0x0102, "WM_CHAR (演示按键消息)"};
    gui_target.dispatch_message(wm_char);

    std::printf("\n=== 步骤 3：卸载异常钩子后再次派发消息 ===");
    gui_target.unhook(h3);
    WindowMessage wm_paint{0x000F, "WM_PAINT (演示重绘消息)"};
    gui_target.dispatch_message(wm_paint);

    gui_target.unhook(h1);
    return 0;
}
```

在本地终端编译并运行：

```bash
g++ -std=c++17 -O2 -Wall -Wextra /tmp/win_hook_chain_lab.cpp -o /tmp/win_hook_chain_lab
/tmp/win_hook_chain_lab
```

实际运行输出：

```text
=== 步骤 1：不同来源尝试注册窗口消息钩子 ===
  [win32k 登记] 钩子入链成功: HookID=1001 | 模块=local_ime_helper.dll | 跨进程=否
  [win32k 拦截] UIPI 拒绝挂钩: InstallerPID=8100 (Low) -> TargetPID=4200 (Medium)
  [安全审计告警] 跨进程非签名 DLL 挂钩企图: PID 9050 -> PID 4200 | 模块=unsigned_demo_hook.dll

=== 步骤 2：目标线程拉取消息，观察 LIFO 链式触发顺序 ===
[消息派发] 目标线程(PID=4200) 调用 GetMessage 拉取消息 0x0102 (WM_CHAR (演示按键消息))
  -> 经由 KiUserCallbackDispatcher 调用 HookID=1002 [unsigned_demo_hook.dll]
     [unsigned_demo_hook.dll] 优先收到消息 0x0102，调用 CallNextHookEx 继续传递
  -> 经由 KiUserCallbackDispatcher 调用 HookID=1001 [local_ime_helper.dll]
     [local_ime_helper.dll] 观测到消息 0x0102，调用 CallNextHookEx 放行
  -> GetMessage 返回消息 0x0102 至应用消息循环，经 DispatchMessage 抵达目标窗口过程 WndProc。

=== 步骤 3：卸载异常钩子后再次派发消息 ===
[win32k 卸载] 已移除 HookID=1002 [unsigned_demo_hook.dll]

[消息派发] 目标线程(PID=4200) 调用 GetMessage 拉取消息 0x000F (WM_PAINT (演示重绘消息))
  -> 经由 KiUserCallbackDispatcher 调用 HookID=1001 [local_ime_helper.dll]
     [local_ime_helper.dll] 观测到消息 0x000F，调用 CallNextHookEx 放行
  -> GetMessage 返回消息 0x000F 至应用消息循环，经 DispatchMessage 抵达目标窗口过程 WndProc。

[win32k 卸载] 已移除 HookID=1001 [local_ime_helper.dll]
```

从输出可以直观验证：低完整性沙箱进程在入链阶段即被 UIPI 拒绝；而新挂入的同级跨进程节点会排在链首优先截获消息，直到执行 `UnhookWindowsHookEx` 才从回调链中彻底退出。

---

## 三、逆向识别与蓝队防御检测实战

在蓝队安全建模中，滥用 `SetWindowsHookEx` 的风险归纳为两大高层主题：**跨进程执行控制**与**敏感输入捕获与消息监控**。现代终端防御与反作弊内核依托三道防线实现治理：

1. **完整性隔离与代码签名策略**：借助 UIPI 与进程缓解策略（限制加载非受信任签名 DLL），从源头阻断未授权外部模块借消息回调潜入受保护 GUI 进程。
2. **非预期 DLL 加载栈审计**：当目标 GUI 进程未主动调用 `LoadLibrary`，却经由 `KiUserCallbackDispatcher` 映射临时目录或未签名 DLL 时，安全引擎立即结合签名状态与调用栈拦截告警。
3. **钩子注册与生命周期监控**：在内核图形子系统监控跨进程与全局钩子注册，重点审查覆盖键盘及消息队列类型的长期驻留钩子。

> [!TIP]
> **逆向视角衔接**：在 **x64dbg** 或 **WinDbg** 中调试依赖消息钩子的本地测试程序时，可在安装侧对 `user32!SetWindowsHookExW` 下断点查看 `idHook` 与目标 `dwThreadId`；在目标进程开启“DLL 加载断下”并观察调用栈中的 **`ntdll!KiUserCallbackDispatcher`** 与 **`user32!__ClientLoadLibrary`**，即可确认该 DLL 由消息钩子触发映射。

### 3.1 动手复现：静态导入与运行时钩子生命周期离线审计脚本

下面编写一个零依赖的 Python 3 离线审计脚本 `hook_telemetry_auditor.py`，模拟蓝队对 PE 静态导入组合特征与运行时钩子注册日志的双重审查：

```python
#!/usr/bin/env python3
"""
本地教学演示：SetWindowsHookEx 静态导入与运行时钩子注册审计工具。
全程基于内置教学数据集离线分析，不执行任何跨进程挂钩或系统修改。
"""

from dataclasses import dataclass
from typing import List


@dataclass(frozen=True)
class BinaryHookProfile:
    """模拟静态分析（IDA/Ghidra）提取的可执行文件导入与字符串特征。"""
    filename: str
    imported_apis: List[str]
    target_dll_hint: str


@dataclass(frozen=True)
class HookRegistrationEvent:
    """模拟内核图形子系统记录的钩子安装遥测事件。"""
    event_id: int
    installer_pid: int
    target_pid: int
    hook_type: str
    module_path: str
    is_signed: bool
    has_unhook: bool


def audit_static_hook_imports(profiles: List[BinaryHookProfile]) -> None:
    """识别具备跨进程窗口定位与消息钩子安装能力的静态 API 组合。"""
    print("=" * 72)
    print("[1] 静态 PE 导入表：窗口钩子 API 组合审计")
    print("=" * 72)

    for prof in profiles:
        imports = set(prof.imported_apis)
        findings: List[str] = []

        has_set_hook = bool({"SetWindowsHookExA", "SetWindowsHookExW"}.intersection(imports))
        has_window_lookup = bool(
            {"FindWindowA", "FindWindowW", "GetWindowThreadProcessId"}.intersection(imports)
        )
        has_dll_resolve = bool({"LoadLibraryA", "LoadLibraryW"}.intersection(imports)) and (
            "GetProcAddress" in imports
        )

        if has_set_hook and has_window_lookup:
            findings.append("同时导入 SetWindowsHookEx 与窗口线程定位接口（具备跨进程挂钩能力）")
        elif has_set_hook:
            findings.append("导入 SetWindowsHookEx（需结合上下文确认是局部钩子还是全局钩子）")

        if has_set_hook and has_dll_resolve:
            findings.append(f"配合 LoadLibrary + GetProcAddress 动态解析外部回调导出（目标提示: {prof.target_dll_hint}）")

        verdict = "REVIEW" if findings else "CLEAN"
        print(f"- 样本: {prof.filename:<26} | 评级: {verdict}")
        if findings:
            for item in findings:
                print(f"    * {item}")
        else:
            print("    * 未发现窗口钩子安装相关 API 特征")


def audit_runtime_hook_events(events: List[HookRegistrationEvent]) -> None:
    """审计运行时钩子登记日志：识别跨进程未签名模块、全局输入监听及未卸载泄露。"""
    print("\n" + "=" * 72)
    print("[2] 运行时钩子注册与生命周期审计")
    print("=" * 72)

    trusted_prefixes = ("C:\\Windows\\System32\\", "C:\\Program Files\\")
    input_hooks = {"WH_KEYBOARD", "WH_KEYBOARD_LL", "WH_GETMESSAGE"}

    for ev in events:
        reasons: List[str] = []
        is_cross_proc = (ev.target_pid == 0) or (ev.installer_pid != ev.target_pid)
        in_trusted_dir = ev.module_path.startswith(trusted_prefixes)

        if ev.target_pid == 0:
            reasons.append(f"注册系统级全局钩子（{ev.hook_type}），影响所有同会话 GUI 进程")
        elif is_cross_proc:
            reasons.append(f"跨进程线程挂钩（PID {ev.installer_pid} -> PID {ev.target_pid}，类型 {ev.hook_type}）")

        if is_cross_proc and not ev.is_signed:
            reasons.append(f"跨进程回调模块缺少有效数字签名（{ev.module_path}）")
        if is_cross_proc and not in_trusted_dir:
            reasons.append("回调 DLL 位于非受信任系统/程序目录")
        if is_cross_proc and ev.hook_type in input_hooks:
            reasons.append("钩子类型覆盖键盘或消息队列输入事件，存在敏感输入暴露风险")
        if not ev.has_unhook:
            reasons.append("生命周期审计未观测到成对 UnhookWindowsHookEx，存在钩子残留风险")

        level = "HIGH_RISK" if len(reasons) >= 2 else ("NOTICE" if reasons else "NORMAL")
        print(f"- Event #{ev.event_id} ({ev.hook_type}): 模块={ev.module_path} | 判定={level}")
        for r in reasons:
            print(f"    * {r}")


def main() -> None:
    profiles = [
        BinaryHookProfile(
            filename="plain_text_editor.exe",
            imported_apis=["CreateWindowExW", "GetMessageW", "DispatchMessageW"],
            target_dll_hint="无",
        ),
        BinaryHookProfile(
            filename="demo_hook_loader.exe",
            imported_apis=[
                "FindWindowW",
                "GetWindowThreadProcessId",
                "LoadLibraryW",
                "GetProcAddress",
                "SetWindowsHookExW",
            ],
            target_dll_hint="custom_callback.dll",
        ),
    ]

    events = [
        HookRegistrationEvent(
            event_id=201,
            installer_pid=4200,
            target_pid=4200,
            hook_type="WH_CALLWNDPROC",
            module_path="C:\\Program Files\\DemoIME\\ime_ui.dll",
            is_signed=True,
            has_unhook=True,
        ),
        HookRegistrationEvent(
            event_id=202,
            installer_pid=9050,
            target_pid=4200,
            hook_type="WH_GETMESSAGE",
            module_path="C:\\Users\\Lab\\AppData\\Local\\Temp\\unsigned_hook.dll",
            is_signed=False,
            has_unhook=False,
        ),
    ]

    audit_static_hook_imports(profiles)
    audit_runtime_hook_events(events)


if __name__ == "__main__":
    main()
```

实际运行输出：

```text
========================================================================
[1] 静态 PE 导入表：窗口钩子 API 组合审计
========================================================================
- 样本: plain_text_editor.exe      | 评级: CLEAN
    * 未发现窗口钩子安装相关 API 特征
- 样本: demo_hook_loader.exe       | 评级: REVIEW
    * 同时导入 SetWindowsHookEx 与窗口线程定位接口（具备跨进程挂钩能力）
    * 配合 LoadLibrary + GetProcAddress 动态解析外部回调导出（目标提示: custom_callback.dll）

========================================================================
[2] 运行时钩子注册与生命周期审计
========================================================================
- Event #201 (WH_CALLWNDPROC): 模块=C:\Program Files\DemoIME\ime_ui.dll | 判定=NORMAL
- Event #202 (WH_GETMESSAGE): 模块=C:\Users\Lab\AppData\Local\Temp\unsigned_hook.dll | 判定=HIGH_RISK
    * 跨进程线程挂钩（PID 9050 -> PID 4200，类型 WH_GETMESSAGE）
    * 跨进程回调模块缺少有效数字签名（C:\Users\Lab\AppData\Local\Temp\unsigned_hook.dll）
    * 回调 DLL 位于非受信任系统/程序目录
    * 钩子类型覆盖键盘或消息队列输入事件，存在敏感输入暴露风险
    * 生命周期审计未观测到成对 UnhookWindowsHookEx，存在钩子残留风险
```

> [!WARNING]
> **工程坑点与安全合规边界**：
> 1. **切勿在钩子回调中执行耗时操作或漏调 `CallNextHookEx`**：全局或窗口消息钩子位于图形界面的高频事件路径上，耗时 I/O 会导致整个桌面明显卡顿；若漏调 `CallNextHookEx`，则会直接截断下游钩子链，令输入法或其他合法钩子组件无法收到正常通知。
> 2. **卸载后 DLL 并非瞬时从宿主进程消失**：调用 `UnhookWindowsHookEx` 只会立刻解除钩子链登记，但已映射进其他 GUI 进程的 DLL 通常需要等目标线程下一次收到窗口消息时才会被操作系统递减引用计数并释放，开发合法插件时必须妥善处理清理时机。
> 3. **严守安全合规红线**：消息钩子机制仅限用于自有测试程序、无障碍辅助功能与授权安全审计研究，严禁用于编写键盘记录器、凭据窃取组件或对第三方软件与联机游戏进行未授权挂钩。

---

## 课后动手小练习

### 练习 1：为什么跨进程 `WH_GETMESSAGE` 钩子必须放在 DLL 中，而 `WH_KEYBOARD_LL` 不必？

请结合 Windows 进程虚拟地址空间隔离与两类钩子的执行上下文差异，说明为何两者对 DLL 封装的要求截然不同。

<details><summary>点击查看参考答案与解析</summary>

`WH_GETMESSAGE` 属于标准消息钩子，其回调函数必须在**目标 GUI 线程的上下文与地址空间**内运行；由于进程间虚拟地址空间相互隔离，操作系统只能借助独立 DLL 将回调代码映射到目标进程中。而 `WH_KEYBOARD_LL` 属于低层输入钩子，系统并不会把回调加载到其他进程，而是通过内核通知将事件回调到**安装者自身进程的消息循环线程**中执行，因此其回调可以直接位于安装者主程序内。

</details>

### 练习 2：UIPI 如何阻断低权限进程利用消息钩子越权影响高权限窗口？

假设一个以 `Low` 完整性级别运行的沙箱进程，尝试调用 `SetWindowsHookEx` 挂钩一个以 `High` 完整性（管理员权限）运行的本地桌面程序窗口，操作系统会在哪一层做出拦截？为什么？

<details><summary>点击查看参考答案与解析</summary>

拦截发生在内核图形子系统 **`win32k.sys`** 处理钩子登记请求时。Windows 的 UIPI（用户界面特权隔离）机制会比较调用进程令牌与目标窗口所属线程令牌的完整性级别（Integrity Level）；当安装者完整性低于目标窗口时，内核直接拒绝注册并返回失败，防止低权限进程借消息钩子将代码引入高权限进程上下文从而导致特权提升。

</details>

### 练习 3：扩展 `win_hook_chain_lab.cpp` 验证钩子链截断与消息派发边界

尝试在本地复制本课的 `win_hook_chain_lab.cpp`，将场景 C（`unsigned_demo_hook.dll`）的 Lambda 回调返回值改为 `false`（模拟在 `WH_GETMESSAGE` 回调中未调用 `CallNextHookEx`），重新编译运行并观察 `local_ime_helper.dll` 与 `WndProc` 的输出变化；若希望在 `WH_GETMESSAGE` 中真正令目标窗口忽略 `WM_CHAR`，还应如何处理？

<details><summary>点击查看参考答案与解析</summary>

将场景 C 回调末尾的 `return true;` 改为 `return false;` 并重新编译运行后，在步骤 2 派发 `WM_CHAR` 时，`Win32kHookSubsystem::dispatch_message` 会在执行完 `HookID=1002` 后打印警告并提前 `break` 跳出钩子链循环，但随后 `GetMessage` 仍会将消息正常返回给应用消息循环：

```text
  [钩子链中断警告] HookID=1002 未调用 CallNextHookEx，下游钩子节点将无法收到通知！
  -> GetMessage 返回消息 0x0102 至应用消息循环，经 DispatchMessage 抵达目标窗口过程 WndProc。
```

可以看到：排在下游的 `HookID=1001`（`local_ime_helper.dll`）确实收不到 `WM_CHAR` 通知，但**目标窗口过程 `WndProc` 依然能正常收到该消息**。这是因为按 Win32 官方规范，`CallNextHookEx` 仅负责向钩子链中的下一 `HOOKPROC` 传递通知；在 `WH_GETMESSAGE` 中，若要阻止目标窗口按原消息处理 `WM_CHAR`，必须在回调内显式将 `MSG.message` 改写为 `WM_NULL`（本实验中的 `msg.msg_id = kWmNull`）。而在 `WH_KEYBOARD`、`WH_KEYBOARD_LL`、`WH_MOUSE` 或 `WH_CBT` 等可拦截型钩子中，阻断事件送达目标窗口则依赖回调函数返回非零 `LRESULT`。

</details>

<!-- NEXT_STEP_NAV_START -->
---

> ⬅️ 上一课：[远程线程创建与 Windows Native API 分层解析](./08-ccpp-shellcode-tutorial-part-2-ncreatethreadex-and-creater.md) ｜ 📖 [本课目录](./README.md) ｜ ➡️ 下一课：[Windows 异步过程调用（APC）机制与队列执行原理剖析](./10-ccpp-shellcode-tutorial-part-5-queueuserapc.md)
