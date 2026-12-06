# 第 3 课：x64dbg 实战入门——界面布局、API 断点、内存补丁与 Scylla 脱壳转储（x64dbg Hands-On: Interface, API Breakpoints, Patching & Scylla Memory Dumping）

> 📍 **当前位置**：[首页](../../README.md) › [🧭 通关向导](../../LEARNING-PATH.md) › [阶段 4](../README.md) › [4.5 Windows PE / WinAPI / x64dbg 过渡](./README.md) › 第 3 / 4 课

> | 项目 | 内容 |
> | :--- | :--- |
> | **所属阶段** | [阶段 4：系统化静态/动态分析 + Windows PE/x64dbg 过渡 + 刷题通关](../README.md) |
> | **所属课程** | [4.5 Windows PE 格式、WinAPI 与 x64dbg 动态调试过渡（衔接阶段 5）](./README.md)（第 3 / 4 课） |
> | **原视频 / 课程直达** | [x64dbg 官方网站](https://x64dbg.com) ｜ [x64dbg 官方文档（help.x64dbg.com）](https://help.x64dbg.com) |
> | **时长 / 章节范围** | 衔接专题（4.5 第 3 课：Windows 动态调试核心工具链与手动脱壳重建闭环） |
> | **前置知识** | PE 文件格式（DOS/NT 头、节表、RVA 与 IAT）、WinAPI 句柄、PEB/TEB 结构与 Windows x64 调用约定（`RCX`/`RDX`/`R8`/`R9` + 32 字节 Shadow Space） |
> | **资料溯源与严谨度标注** | 本课基于 x64dbg 官方使用文档、Scylla 开源导入表重建工具架构及 Windows 用户态调试原理编写；文中所有实操案例均采用本地可自编译的无害教学程序（`diag_checker_lab.c` 及其 UPX 压缩壳实验）与纯 Python 标准库 PE 熵值校验脚本演示；因 Windows 默认开启 ASLR，示例中展示的 64 位虚拟地址（如 `0x00007FF7...`）均为教学示意基址，实际复现请以本机隔离虚拟机中的实时地址为准，全程采用蓝队安全分析与防御教学视角 |

## 本节学习目标

1. 熟练辨识 `x64dbg` 与 `x32dbg` 的架构分工，掌握 CPU 主视图五大核心区域、系统断点与程序入口点（EP）的执行顺序，以及高频单步与回溯快捷键（尤其是 `Alt+F9` 返回用户代码）。
2. 深刻理解软件断点（`INT3`）、硬件断点（`DR0–DR3`）、内存断点（页面保护）与条件日志断点的底层原理差异，能够熟练设置 WinAPI 断点并结合 Windows x64 调用约定提取明文参数与调用栈。
3. 掌握内存中临时修补指令（In-Memory Patching）与持久化导出文件补丁（`Ctrl+P`）的规范操作，理解指令对齐、NOP 填充与重定位表对补丁稳定性的影响。
4. 独立完成标准加壳样本（以开源 UPX 教学壳为例）的**动态定位 OEP → Scylla 内存转储 → IAT 自动检索与修复 → 静态熵值与反编译验证**全闭环流程，为阶段 5 恶意软件脱壳分析筑牢基本功。

## 核心英文术语对照表

| 英文术语 | 中文含义 | 本课核心理解 |
| :--- | :--- | :--- |
| **x64dbg / x32dbg** | Windows 开源图形化用户态调试器 | 现代 Windows 逆向主力调试器，按目标 PE 架构严格区分 64 位（`x64dbg.exe`）与 32 位（`x32dbg.exe`） |
| **System Breakpoint** | 系统初始化断点 | Windows 加载器（`ntdll.dll`）在加载完依赖 DLL 后、进入用户程序入口前自动触发的第一处暂停点 |
| **Entry Point (EP)** | PE 头登记的程序入口点 | `OptionalHeader.AddressOfEntryPoint` 指向的地址；普通程序通常是 CRT 启动代码，加壳程序则指向解压存根 |
| **User Module vs. System Module** | 用户模块与系统模块 | 调试目标自身 EXE/业务 DLL 属于 User Module；`ntdll.dll`/`kernel32.dll`/`user32.dll` 等系统库属于 System Module |
| **Software Breakpoint (`INT3`)** | 软件断点（`0xCC`） | 调试器将目标指令首字节临时替换为 `0xCC`（`int3`），执行到此触发异常并交还控制权，数量无上限 |
| **Hardware Breakpoint (`DR0–DR3`)** | 硬件断点 | 借助 x86-64 CPU 内部调试寄存器监控执行/写入/读写，最多同时启用 4 个，且不修改内存代码字节 |
| **Memory Breakpoint** | 内存断点 | 通过修改内存页属性（如附加 `PAGE_GUARD` 或移除可执行位）触发页访问异常，适合监控整段数据或代码节执行 |
| **API Breakpoint** | 系统 API 断点 | 直接在关键 WinAPI（如 `CreateFileA`、`MessageBoxA`、`VirtualProtect`）入口下断，实现黑盒行为精准拦截 |
| **Binary Patching** | 二进制代码补丁 | 在内存中临时修改或持久化落盘修改机器指令（如反转条件跳转、填 `NOP`），用于分支测试或隔离环境分析 |
| **OEP (Original Entry Point)** | 原始程序入口点 | 被加壳或加密的 PE 在内存中自解压完成后，真正跳回原始未加壳代码开始执行的第一条指令地址 |
| **ESP / RSP Trick** | 栈平衡定律脱壳法 | 利用壳代码“先保存寄存器入栈、解压后恢复出栈”的对称特性，在栈地址下硬件访问断点快速逼近 OEP 的方法 |
| **Scylla** | 内存转储与 IAT 重建工具 | 内置在 x64dbg（快捷键 `Ctrl+I`）中的开源脱壳神器，负责将内存镜像落盘并重建被壳破坏的导入表 |

## 一、x64dbg 架构定位与五大核心视图

在 Linux 世界里，我们习惯在终端里用 `GDB + pwndbg` 敲命令查看寄存器和汇编；踏入 Windows 逆向世界后，开源免费的 **x64dbg**（由 Duncan Ogilvie 主导开发）已经成为替代经典 32 位 OllyDbg 的行业事实标准。

开始实战前，务必牢记第一条铁律：**先看 PE 架构，再选启动程序！**
- 目标是 64 位 PE32+（`OptionalHeader.Magic == 0x20B`）→ 必须用 **`x64dbg.exe`**；
- 目标是 32 位 PE32（`OptionalHeader.Magic == 0x10B`）→ 必须用 **`x32dbg.exe`**（或者直接启动 `x96dbg.exe` 启动器让它自动分发）。

### 1.1 CPU 主界面五大核心区域全景图

打开一个 64 位可执行文件后，默认停留在 **CPU** 标签页。它的布局经过高度工程化设计，将指令流、寄存器上下文、栈帧与任意内存区域同屏联动展示：

```text
+---------------------------------------------------------------------------------------------------------+
| 顶部工具栏 & 核心标签页: [CPU] [Log] [Notes] [Breakpoints] [Memory Map] [Call Stack] [Symbols]          |
+-----------------------------------------------------------------+---------------------------------------+
| (1) 反汇编区 (Disassembly)                                      | (2) 寄存器与标志位区 (Registers)      |
| 00007FF712341520 | 48 83 EC 28       | sub rsp, 28              | RAX 0000000000000000                  |
| 00007FF712341524 | 48 8D 15 D51A0000 | lea rdx, [7FF712343000]  | RBX 0000000000000000                  |
| 00007FF71234152B | 33 C9             | xor ecx, ecx             | RCX 0000000000000000  <-- 参数 1      |
| 00007FF71234152D | FF 15 CD2A0000    | call qword ptr [<&Msg>]  | RDX 00007FF712343000  <-- 参数 2      |
|                                                                 | R8  00007FF712343020  <-- 参数 3      |
| (5) 信息提示栏 (Info Bar)                                       | R9  0000000000000040  <-- 参数 4      |
| -> 实时解析当前选中指令涉及的指针、字符串与跳转条件是否成立     | RSP 000000A1B2CFF8C0 (16字节对齐)     |
|                                                                 | RIP 00007FF71234152D (call 执行前)    |
|                                                                 | Flags: ZF=1 CF=0 SF=0 OF=0 (双击反转) |
+-----------------------------------------------------------------+---------------------------------------+
| (3) 内存转储区 (Dump 1 ~ Dump 5，右键可切换 Hex/ASCII/UNICODE)  | (4) 栈区 (Stack，紧盯 RSP 顶部)       |
| 00007FF712343000  5B 2B 5D 20 44 69 61 67 ... [+] Diag...       | 000000A1B2CFF8C0 <Shadow Space 1>     |
| 00007FF712343010  4F 4B 00 00 00 00 00 00 ... OK......          | 000000A1B2CFF8C8 <Shadow Space 2>     |
|                                                                 | 000000A1B2CFF8D0 <Shadow Space 3>     |
+-----------------------------------------------------------------+---------------------------------------+
| 底部命令输入栏 (Command): [ bp MessageBoxA                                                   ] [运行]   |
+---------------------------------------------------------------------------------------------------------+
```

各核心标签页的协作分工如下：
- **Symbols（符号表）**：列出当前进程加载的全部模块（主 EXE 与所有 DLL），点击任意模块即可检索其导出函数（例如在 `user32.dll` 里搜 `MessageBoxA`），双击直接跳转并在入口下断。
- **Memory Map（内存布局）**：相当于 Linux 里的 `/proc/<pid>/maps`，清晰列出每个模块的 `.text`、`.rdata`、`.data`、堆（Heap）、栈（Stack）及权限标记（`ERW`、`ER`、`RW`），是分析动态分配内存与手动脱壳的主战场。
- **Call Stack（调用栈）**：当你断在深层 WinAPI 里时，一眼看到究竟是用户代码里的哪一行调用了该 API。
- **Log（日志）**：承接条件日志断点、模块加载事件与插件输出，极其适合无中断行为审计。

### 1.2 调试启动后的“两道门”与高频快捷键

用 x64dbg 载入一个 EXE 后，调试器默认不会直接停在你的 `main()` 函数，而是经历两个必经暂停点：
1. **第一道门：System Breakpoint（系统断点）**——停在 `ntdll.dll` 内部（如 `LdrpDoDebuggerBreak`）。此时进程骨架已搭好，核心系统 DLL 已映射完毕，但目标程序自身尚未执行任何业务指令。**此时最适合给尚未触发的初始化 WinAPI 下断点**。
2. **第二道门：Entry Point（程序入口点）**——按一次 `F9`（Run），停在 PE 头 `AddressOfEntryPoint` 所指地址。对于 MSVC / MinGW 编译的标准 C/C++ 程序，这里通常是运行时库初始化函数 `mainCRTStartup`，它会先初始化堆、命令行参数与安全 Cookie，最后才 `call main`。

下面这张快捷键表覆盖了日常 90% 的 Windows 动态调试操作：

| 快捷键 | 功能名称 | 核心用途与实战技巧 |
| :--- | :--- | :--- |
| **`F2`** | Toggle Breakpoint | 在当前选中指令设置/取消软件断点（红色高亮） |
| **`F7`** | Step Into（单步步入） | 遇到 `call` 时跟进函数内部，等同于 GDB 的 `si` |
| **`F8`** | Step Over（单步步过） | 遇到 `call` 时整函数一步执行完，等同于 GDB 的 `ni` |
| **`F9`** | Run（继续运行） | 全速执行直到命中下一个断点或异常，等同于 GDB 的 `c` |
| **`F4`** | Run to Selection | 运行至当前光标高亮行并暂停（一次性临时断点） |
| **`Ctrl + F9`** | Execute till Return | 一路执行到当前函数的 `ret` 指令处停下，等同于 GDB 的 `finish` |
| **`Alt + F9`** | **Run to User Code** | **Windows 调试神技！**当你身陷 `ntdll`/`kernelbase` 系统代码迷宫时，按一次直接飞回用户模块调用后的第一条指令 |
| **`Ctrl + G`** | Go to Expression | 按地址、寄存器、模块导出名（如 `kernel32.CreateFileA`）快速跳转 |
| **`Space`** | Assemble（汇编补丁） | 原地修改当前选中指令的汇编代码 |
| **`;`** | Add Comment | 给关键指令添加人类可读中文/英文注释，分析结果自动持久化到 `.dd64` 数据库 |
| **`Ctrl + P`** | Patches（补丁管理器） | 汇总查看所有内存修改项，并导出成独立的修补后 EXE 文件 |
| **`Ctrl + I`** | Scylla 插件 | 启动内置 Scylla 工具进行内存镜像转储与 IAT 重建 |

> [!TIP]
> **逆向视角衔接**：在 Registers 面板中，**双击任意标志位（如 `ZF`）可以直接在 `0` 与 `1` 之间翻转！** 当你停在一条关键条件跳转指令（如 `je` / `jne`）上，仅仅想临时测试另一条分支会不会输出有用信息、又不想动代码字节时，直接双击翻转 `ZF` 是最快、零副作用的“无痕探路”技巧。

## 二、精准拦截的艺术：四大断点机制与 WinAPI 断点实战

逆向工程最忌讳“从入口一路按 `F8` 按到手抽筋”。高效动态分析的精髓，在于选对断点类型并直接拦截关键系统交互边界。

### 2.1 四大断点底层机理与选型对比

| 断点类型 | 底层实现机理 | 数量限制 | 是否修改内存代码 | 最佳实战场景 |
| :--- | :--- | :---: | :---: | :--- |
| **软件断点（Software BP）** | 将目标地址首字节改写为 `0xCC`（`INT3`），触发后恢复原字节单步再写回 | 无限制 | **是**（会改动 1 字节） | 常规代码逻辑、WinAPI 入口拦截、普通 CTF/Crackme |
| **硬件断点（Hardware BP）** | 写入 CPU 调试寄存器 `DR0–DR3`（状态由 `DR7` 控制），支持执行/写/访问 | **最多 4 个** | **否**（内存完全干净） | 监控全局变量/堆缓冲区被谁改写、绕过代码段 CRC 自校验、**ESP/RSP 脱壳法** |
| **内存断点（Memory BP）** | 调整目标内存页属性（`PAGE_GUARD` 或剥离 `R`/`W`/`X` 位）触发页异常 | 按内存页粒度（4KB） | **否** | 监控整片缓冲区读写、加壳程序解压完毕后监控 `.text` 节执行 |
| **条件/日志断点（Conditional BP）** | 命中后自动求值表达式；可设置仅打印日志而不暂停（`Break Condition = 0`） | 依附于上述断点 | 依附基础断点 | 高频循环过滤特定索引、无中断批量打印 API 参数与返回字符串 |

### 2.2 可复现本地教学实验程序：`diag_checker_lab.c`

为了避免空谈界面按钮，我们编写一个完全无害、结构清晰的 Windows 控制台安全诊断校验工具 `diag_checker_lab.c`。它使用标准 WinAPI 读取环境变量 `DIAG_TOKEN` 并通过校验逻辑后弹窗提示诊断结果，非常贴近真实 Windows 工具与蓝队行为分析样本的典型模式。

请在隔离的 Windows 虚拟机中保存并编译该文件：

```c
/* diag_checker_lab.c：用于 x64dbg API 断点、内存补丁与 UPX 脱壳演练的无害教学程序 */
#include <windows.h>
#include <stdint.h>
#include <stdio.h>
#include <string.h>

/* 核心令牌校验逻辑：对输入逐字节异或 0x37 并校验前 6 字节目标特征 */
__declspec(noinline)
static int check_diag_token(const char *token) {
    /* 对应明文令牌 "X64DBG" 逐字节异或 0x37 后的结果 */
    static const uint8_t target[6] = { 0x6F, 0x01, 0x03, 0x73, 0x75, 0x70 };

    if (strlen(token) != 6) {
        return 0;
    }
    for (size_t i = 0; i < 6; i++) {
        uint8_t transformed = (uint8_t)token[i] ^ 0x37u;
        if (transformed != target[i]) {
            return 0;
        }
    }
    return 1;
}

int main(void) {
    char token_buf[64] = {0};

    /* 1. 调用 WinAPI 读取环境变量 DIAG_TOKEN（用于练习 API 断点拦截） */
    DWORD copied = GetEnvironmentVariableA("DIAG_TOKEN", token_buf, sizeof(token_buf));
    if (copied == 0) {
        lstrcpynA(token_buf, "GUEST0", sizeof(token_buf));
    }

    printf("[DiagLab] Loaded token length = %lu\n", (unsigned long)strlen(token_buf));

    /* 2. 执行核心校验逻辑（用于练习分支观察与补丁实验） */
    if (check_diag_token(token_buf)) {
        MessageBoxA(
            NULL,
            "Diagnostics Passed: Token verified successfully.",
            "DiagLab Status",
            MB_OK | MB_ICONINFORMATION
        );
        return 0;
    } else {
        MessageBoxA(
            NULL,
            "Diagnostics Denied: Invalid DIAG_TOKEN value.",
            "DiagLab Status",
            MB_OK | MB_ICONWARNING
        );
        return 1;
    }
}
```

使用 **MinGW-w64**（或 **Visual Studio x64 Native Tools Command Prompt**）编译生成 64 位 PE 文件：

```powershell
# 方式 A：使用 MinGW-w64 GCC（推荐，参数简洁）
x86_64-w64-mingw32-gcc -O1 diag_checker_lab.c -o diag_checker_lab.exe -luser32

# 方式 B：使用 MSVC 编译器（cl.exe）
cl /O1 /Fe:diag_checker_lab.exe diag_checker_lab.c user32.lib
```

### 2.3 WinAPI 断点与调用栈回溯实操流程

假设你拿到的是一个去掉调试符号的 `diag_checker_lab.exe`，想在 30 秒内找到它的校验判断分支，根本不需要从入口点慢慢找 `main`！请按如下步骤操作：

1. 用 `x64dbg.exe` 打开 `diag_checker_lab.exe`，停在 **System Breakpoint**。
2. 在底部命令输入栏中依次敲入以下 x64dbg 命令，在两个关键 WinAPI 上下断点并开启日志追踪：

```text
# 1. 在环境变量读取 API 上下普通软件断点
bp GetEnvironmentVariableA

# 2. 在弹窗 API 上下断点，用于捕获结果分支
bp MessageBoxA

# 3. 进阶技巧：也可以把 GetEnvironmentVariableA 改造成“非中断日志断点”
#    使用 Windows x64 调用约定：RCX = 第 1 参数 lpName（ANSI 字符串）
bpcnd GetEnvironmentVariableA, "0"
bplog GetEnvironmentVariableA, "[API-LOG] GetEnvironmentVariableA(name={s:rcx}, size={r8})"
```

3. 按 `F9` 运行，观察 **Log** 标签页立即捕获明文行为日志，随后程序稳稳断在 `user32.dll!MessageBoxA` 入口处：

```text
[Log 输出示意]
[API-LOG] GetEnvironmentVariableA(name="DIAG_TOKEN", size=0000000000000040)
Breakpoint reached at user32.MessageBoxA (00007FF9A1B23400)!
```

4. **结合 Windows x64 调用约定“就地取证”**：
   此时 `RIP` 停在 `MessageBoxA(hWnd, lpText, lpCaption, uType)` 的第一条指令，立即核对第 2 课学过的四个传参寄存器与栈顶返回地址：
   - `RCX` = `0x0000000000000000`（`hWnd = NULL`）；
   - `RDX` = `0x00007FF712344060` → 右键 `RDX` 选择 **Follow in Dump**，内存转储区立刻显示明文 `"Diagnostics Denied: Invalid DIAG_TOKEN value."`；
   - `R8` = `0x00007FF712344098` → 指向标题字符串 `"DiagLab Status"`；
   - `R9` = `0x0000000000000030`（`MB_OK | MB_ICONWARNING`）；
   - `[RSP]` 栈顶第 1 个 8 字节值 = `0x00007FF7123415AA` → **正是用户模块 `main` 中 `call MessageBoxA` 的下一条返回地址！**
5. 在 Stack 窗口右键 `[RSP]` → **Follow QWORD in Disassembler**（或者打开 **Call Stack** 标签页双击来自 `diag_checker_lab.exe` 的栈帧），瞬间就精准定位到了 `call check_diag_token` 及其后面的 `test eax, eax; je ...` 判断语句！

> [!TIP]
> **逆向视角衔接**：真实恶意软件与闭源桌面程序动辄包含数千个运行时库与 UI 框架函数。把 **WinAPI 断点**（文件类 `CreateFileW`/`WriteFile`、注册表类 `RegSetValueExW`、网络类 `WinHttpSendRequest`/`connect`、内存执行类 `VirtualAlloc`/`VirtualProtect`）当作“雷达传感器”，再顺着 `[RSP]` 或 `Call Stack` 逆流而上定位用户模块调用点，是 Windows 动态逆向中命中率最高的方法。

## 三、内存补丁与文件持久化（Patching）：从临时验证到无损修补

在蓝队分析恶意样本的反沙箱检测、或分析授权靶场程序的隐藏分支时，我们常常希望跳过某个前置条件检查，直接观察目标后续会释放什么载荷、连接什么域名或打印什么诊断信息。这时就需要用到 **Binary Patching（二进制补丁）**。

### 3.1 常见安全分析补丁手法对照

假设我们在上一步回溯到用户代码中的如下典型分支（以示意地址 `0x00007FF712341570` 附近为例）：

```asm
00007FF712341570 | 48 8D 4C 24 20        | lea rcx, qword ptr ss:[rsp+20]  ; 参数 1: token_buf
00007FF712341575 | E8 46 FF FF FF        | call diag_checker_lab.check_diag_token
00007FF71234157A | 85 C0                 | test eax, eax                   ; 检查返回值是否为 0
00007FF71234157C | 74 20                 | je 00007FF71234159E             ; 若校验失败 (ZF=1)，跳转到 Denied 分支
00007FF71234157E | 41 B9 40 00 00 00     | mov r9d, 40                     ; Passed 分支开始
```

在 x64dbg 中选中 `00007FF71234157C` 按 **`Space`** 键，可以采用三种经典思路测试 `Passed` 分支：

| 修补方式 | 原始指令（机器码） | 修补后指令（机器码） | 适用分析场景 |
| :--- | :--- | :--- | :--- |
| **1. NOP 抹除跳转** | `je 0x...` (`74 20`) | `nop; nop` (`90 90`) | 让执行流无条件顺序向下跌落（Fall-through），最直观且最不易算错跳转偏移 |
| **2. 反转条件跳转** | `je 0x...` (`74 20`) | `jne 0x...` (`75 20`) | 精准对调两条分支行为，常用于对比两种分支的差异输出 |
| **3. 改写函数返回值** | `check_diag_token` 入口 | `mov eax, 1; ret` (`B8 01 00 00 00 C3`) | 当同一个检测函数在程序中被调用几十次时，在函数内部一处修补即可全局生效 |

### 3.2 规范导出补丁文件（`Ctrl + P`）

按下 `Space` 修改指令时，**务必确认弹框底部勾选了 `Keep Size` 与 `Fill with NOPs`**——如果新指令比原指令短，x64dbg 会自动用 `0x90`（`NOP`）填满剩余字节，防止下一条指令的起始地址错位而被反汇编成乱码！

确认内存中验证无误后，将补丁落盘的步骤如下：
1. 按下 **`Ctrl + P`** 打开 **Patches** 窗口，核对每一条改动（原字节 → 新字节与所属模块）；
2. 点击右下角 **`Patch File`**；
3. **另存为独立新文件名**（例如 `diag_checker_patched.exe`），**绝对不要覆盖原始样本**，以保留原始证据哈希供对比验证。

> [!WARNING]
> **二进制补丁的三大常见坑点与合规红线**：
> 1. **禁止覆盖包含重定位项的绝对地址**：如果被修改的指令恰好位于 `.reloc` 重定位表记录的偏移内，下次启动 ASLR 生效时 Windows 加载器仍会往那个偏移加减基址差值，直接把你刚打好的 `NOP` 或新指令破坏掉导致程序瞬间崩溃。优先选择修补短跳转（`74`/`75`/`EB`）或相对偏移指令。
> 2. **无法在尚未解压的加壳代码上持久化补丁**：加壳程序运行在内存中的明文指令在磁盘上根本不存在（磁盘上是压缩密文），此时点击 `Patch File` 会报错或损坏原文件！对加壳样本必须先执行下一节的**脱壳转储**，再对脱壳后的干净 PE 做静态分析或修改。
> 3. **签名失效与合规边界**：任何文件补丁都会导致 Windows Authenticode 数字签名失效；请严格仅将二进制补丁技术用于**自有开发程序测试、授权安全靶场（CTF/Crackme）与隔离沙箱内的蓝队恶意样本行为分析**，严禁用于破解商业软件授权或任何未授权篡改。

## 四、手动脱壳与 Scylla 内存转储全流程

进入阶段 5 的恶意软件分析后，你会遇到大量经过**加壳器（Packer）**或**加密加载器（Crypter）**处理的 Windows PE 文件。当你把一个加壳样本直接拖进 Ghidra 时，往往会遭遇三个典型症状：
1. 节名异常（如 `UPX0`/`UPX1`、`.vmp0` 或无意义乱码），且某一节的磁盘大小 `RawSize == 0` 而内存大小 `VirtualSize` 极大（预留的解压目标区）；
2. 代码/数据节的**香农熵（Shannon Entropy）超过 7.0**（正常 x86-64 编译代码熵值通常在 `5.5 ~ 6.6` 之间，高熵意味着经过压缩或加密）；
3. 导入地址表（IAT）极度稀疏，只剩 `LoadLibraryA`、`GetProcAddress`、`VirtualProtect` 等寥寥几个加载类函数，真正的业务逻辑字符串全部失踪。

### 4.1 手动脱壳与 Scylla 重建全景闭环

加壳的本质是“外壳（Stub）在内存中先把原始代码解压还原、再手动修好原始程序的 IAT、最后跳进真正的原始入口点 **OEP（Original Entry Point）**”。只要我们让程序在隔离调试器里**自己跑完解压过程，恰好停在 OEP 的那一瞬间**，内存中就已经躺着一份 100% 完整的明文程序！

```mermaid
flowchart TD
    A["步骤 1: 静态查壳与熵值侦察"] --> B["步骤 2: x64dbg 载入隔离样本并停在壳入口 EP"]
    B --> C{"选择定位 OEP 策略"}
    C -->|"栈平衡法: UPX 等典型压缩壳"| D["保存寄存器后对 RSP 设硬件访问断点"]
    C -->|"内存断点法: 通用解压/加密壳"| E["在 Memory Map 对目标代码节设内存执行断点"]
    D --> F["F9 运行至恢复现场并单步跨过尾跳转 Tail Jump"]
    E --> F
    F --> G["精准停在原始入口点 OEP"]
    G --> H["Ctrl+I 打开 Scylla: 自动检索 IAT 并获取导入函数"]
    H --> I["Dump 内存镜像 + Fix Dump 重建合法导入目录表"]
    I --> J["用 PE 分析脚本与 Ghidra 验证脱壳文件可静态反编译"]
```

### 4.2 动手实验：给自己的教学程序加 UPX 壳并手动脱壳

为了 100% 安全合规地演练脱壳，我们在隔离虚拟机中用开源压缩壳 **UPX** 给第 2 节编译好的 `diag_checker_lab.exe` 加壳：

```powershell
# 对自编译教学程序加壳，生成练习目标（保留原文件用于事后对比 OEP）
upx -9 diag_checker_lab.exe -o diag_checker_upx.exe
```

接下来，用 `x64dbg.exe` 打开 `diag_checker_upx.exe`，按 `F9` 到达壳的入口点（位于 `UPX1` 节内），演练最经典的 **ESP/RSP 栈平衡定律脱壳法**：

1. **观察壳入口现场保存动作**：
   在 32 位 UPX 壳中，入口第一条指令几乎总是 `pushad`（一次性把 8 个通用寄存器压入栈中）；在 64 位 UPX 壳中，由于 x86-64 取消了 `pushad`，壳入口通常表现为**一连串连续的寄存器入栈指令**（如 `push rbx; push rbp; push rsi; push rdi; ...` 或先 `sub rsp, ...` 保存上下文）。
2. **下硬件访问断点守株待兔**：
   - 按 **`F8`** 单步走过入口处的寄存器入栈保存指令（此时 `RSP` 已经指向刚压入栈顶的保存值）；
   - 在 Registers 窗口右键 **`RSP`** → **Follow in Dump**；
   - 在左下角 Dump 窗口选中开头的 4 字节（32 位）或 8 字节（64 位）→ 右键 → **Breakpoint → Hardware, Access → QWORD（64 位选 QWORD，32 位选 DWORD）**。
   - **原理解析**：壳代码解压期间不会动这几个保存下来的旧寄存器值；只有当它全部解压并修好 IAT、准备交权给原始程序时，才会执行对应的 `popad` / 连续 `pop` 恢复现场，瞬间读取该栈地址从而精准触发硬件断点！
3. **跨过“尾跳转（Tail Jump）”直达 OEP**：
   - 按 **`F9`** 全速运行，调试器稳稳停在解压尾声恢复寄存器的指令之后；
   - 慢慢按 **`F8`** 单步向下观察，很快会看到一条**大跨度跨节跳转指令**（例如从 `UPX1` 节高地址直接 `jmp` 跳向 `UPX0` 节低地址，且周围常伴随大段 `00 00 00` 空白字节）；
   - 按 **`F8`** 步过这条尾跳转，眼前立刻出现熟悉的标准编译器入口特征代码（例如 MSVC 的 `sub rsp, 28; call __security_init_cookie; jmp __scrt_common_main_seh` 或 MinGW 的 `__tmainCRTStartup`）——恭喜，当前 **`RIP` 就是梦寐以求的 OEP！**

> [!TIP]
> **逆向视角衔接**：如果遇到自定义加密壳没有明显的寄存器对称入栈动作，改用**内存执行断点法**或 **API 断点法**：先在 `VirtualAlloc` / `VirtualProtect` 下断，等壳把解密后的代码写入新内存并赋予可执行权限（`PAGE_EXECUTE_READWRITE` 或 `PAGE_EXECUTE_READ`）后，在 `Memory Map` 中对目标内存区右键选择 **Set Memory Breakpoint on Execution**，按 `F9` 即可一箭命中解密后的载荷入口！

### 4.3 使用内置 Scylla 完成内存转储与 IAT 重建

现在程序正好停在 OEP，千万不要关闭或继续运行进程！直接按下 **`Ctrl + I`** 唤出内置的 **Scylla** 面板，按严格顺序执行四步操作：

1. **确认 OEP 虚拟地址（VA）**：x64dbg 内置 Scylla 会将当前调试器停驻的 `RIP` 直接作为进程内存中的**绝对虚拟地址（VA）**自动填入右下角 **`OEP`** 输入框（切勿手动减去 `ImageBase` 改为 RVA，否则会导致 `IAT Autosearch` 直接失败；只有在后续落盘修复 PE 头时，Scylla 内部才会自动减去 `ImageBase` 换算并写入 `AddressOfEntryPoint` RVA）。请核对 `OEP` 框中的 VA 确实指向你刚刚落脚的 OEP。
2. **自动扫描 IAT（`IAT Autosearch`）**：点击 **`IAT Autosearch`** 按钮。Scylla 会从 OEP 附近代码引用的间接调用（`call qword ptr [rip + ...]`）顺藤摸瓜，自动定位内存中被壳填充好的导入地址表**起始虚拟地址（`VA`）**与长度（`Size`）。
3. **解析并清洗导入表（`Get Imports`）**：点击 **`Get Imports`**。上方树形列表会展开恢复出来的 `KERNEL32.dll`、`USER32.dll`、`msvcrt.dll` 等全部导入函数：
   - 绿色对勾（✅）：成功解析的合法 WinAPI；
   - 红色叉号（❌）：误扫进来的非指针垃圾数据或无效 Thunk。若出现少量尾部无效项，点击 **`Show Invalid`** 右键选择 **`Cut Thunk`** 剔除（只要保留合法函数即可，切勿误删真实 API）。
4. **先 Dump，再 Fix Dump（最关键一步！）**：
   - 点击 **`Dump`**，将当前内存镜像保存为 `diag_checker_dump.exe`（此时文件里的导入目录表仍是残缺的，尚不能直接正常解析 API 名）；
   - 紧接着点击 **`Fix Dump`**，选中刚才生成的 `diag_checker_dump.exe`！Scylla 会在文件末尾自动追加一个新节（通常名为 `.scy`），写入完整合法的 `IMAGE_IMPORT_DESCRIPTOR` 与函数名表，修正 PE 头的 `AddressOfEntryPoint`（内部自动将 `OEP` VA 减去 `ImageBase` 转为 RVA）与各节的文件偏移，最终输出 **`diag_checker_dump_SCY.exe`**！

### 4.4 编写 Python 3 自动化脚本验证脱壳成效

脱壳是否真正成功？除了把它拖入 Ghidra 看能否清晰反编译出 `check_diag_token` 与 `MessageBoxA` 交叉引用外，我们还可以用纯 Python 标准库写一个轻量级 PE 结构与香农熵检验脚本 `verify_unpacked_pe.py`，定量观察脱壳前后**节表熵值**与**入口点归属节**的显著变化：

```python
#!/usr/bin/env python3
"""verify_unpacked_pe.py：纯标准库解析 PE 节表、入口点所属节及香农熵（验证脱壳前后特征）"""
import math
import struct
import sys
from collections import Counter


def shannon_entropy(data: bytes) -> float:
    """计算字节序列的香农熵（0.0~8.0；压缩/加密壳节通常 > 7.0，正常代码节一般 5.5~6.6）"""
    if not data:
        return 0.0
    length = len(data)
    counts = Counter(data)
    return -sum((c / length) * math.log2(c / length) for c in counts.values())


def inspect_pe(path: str) -> None:
    with open(path, "rb") as f:
        blob = f.read()

    # 1. 校验 DOS 头魔数 "MZ" 并读取位于偏移 0x3C 处的 e_lfanew（PE 头起始偏移）
    if len(blob) < 0x40 or blob[:2] != b"MZ":
        raise ValueError("Not a valid PE file (missing MZ header)")
    e_lfanew = struct.unpack_from("<I", blob, 0x3C)[0]

    # 2. 校验 NT 头签名 "PE\x00\x00" 并解析 20 字节 COFF FileHeader
    if blob[e_lfanew : e_lfanew + 4] != b"PE\x00\x00":
        raise ValueError("Missing PE\\x00\\x00 signature")
    machine, num_sections, _, _, _, opt_size, _ = struct.unpack_from(
        "<HHIIIHH", blob, e_lfanew + 4
    )

    # 3. 解析 OptionalHeader 魔数（0x10B=PE32, 0x20B=PE32+）与 AddressOfEntryPoint
    opt_off = e_lfanew + 24
    opt_magic = struct.unpack_from("<H", blob, opt_off)[0]
    arch_str = "PE32+ (x64)" if opt_magic == 0x20B else "PE32 (x86)"
    ep_rva = struct.unpack_from("<I", blob, opt_off + 16)[0]

    print(f"[*] File: {path} ({arch_str}, Machine=0x{machine:04X})")
    print(f"[*] AddressOfEntryPoint (RVA): 0x{ep_rva:08X} | Sections: {num_sections}")
    print(f"{'Name':<10} {'VirtAddr':<12} {'VirtSize':<10} {'RawSize':<10} {'Entropy':<8} {'Flags'}")
    print("-" * 68)

    # 4. 遍历节表（每个 IMAGE_SECTION_HEADER 严格占 40 字节）
    sec_table = opt_off + opt_size
    ep_section = "<unknown>"
    for i in range(num_sections):
        off = sec_table + i * 40
        raw_name, v_size, v_addr, r_size, r_ptr, _, _, _, _, chars = struct.unpack_from(
            "<8sIIIIIIHHI", blob, off
        )
        name = raw_name.split(b"\x00", 1)[0].decode("ascii", errors="replace")
        sec_bytes = blob[r_ptr : r_ptr + r_size]
        ent = shannon_entropy(sec_bytes)

        # 解析节内存权限位（Read=0x40000000, Write=0x80000000, Exec=0x20000000）
        flags = (
            ("R" if chars & 0x40000000 else "-")
            + ("W" if chars & 0x80000000 else "-")
            + ("X" if chars & 0x20000000 else "-")
        )
        span = max(v_size, r_size)
        if v_addr <= ep_rva < v_addr + span:
            ep_section = name

        note = "  <-- 高熵(疑似压缩/加密)" if ent > 7.0 else ""
        print(f"{name:<10} 0x{v_addr:08X}   0x{v_size:06X}   0x{r_size:06X}   {ent:6.2f}   {flags}{note}")

    print("-" * 68)
    print(f"[+] Entry Point falls in section: {ep_section}")


if __name__ == "__main__":
    if len(sys.argv) != 2:
        print(f"Usage: python3 {sys.argv[0]} <target.exe>")
        sys.exit(1)
    inspect_pe(sys.argv[1])
```

在构造的最小 PE32+ 测试样本（包含正常低熵 `.text` 节与模拟高熵 `UPX1` 节）上实测运行 `python3 verify_unpacked_pe.py demo_pe.bin`，输出清晰直观：

```text
[*] File: demo_pe.bin (PE32+ (x64), Machine=0x8664)
[*] AddressOfEntryPoint (RVA): 0x00001000 | Sections: 2
Name       VirtAddr     VirtSize   RawSize    Entropy  Flags
--------------------------------------------------------------------
.text      0x00001000   0x000200   0x000200     3.66   R-X
UPX1       0x00002000   0x000200   0x000200     7.52   RWX  <-- 高熵(疑似压缩/加密)
--------------------------------------------------------------------
[+] Entry Point falls in section: .text
```

在真实 UPX 脱壳前后分别运行该脚本，你会亲眼看到三大“脱壳成功铁证”：
1. 原本 `RawSize == 0` 的 `UPX0` 节在转储后拥有了完整磁盘数据，熵值回落到正常的 `5.5 ~ 6.5` 代码区间；
2. `AddressOfEntryPoint` 从 `UPX1` 节迁回到了代码节（`UPX0` 内的真实 OEP）；
3. 节表末尾多出一个 Scylla 生成的 `.scy` 节，拖入 Ghidra 后所有 `GetEnvironmentVariableA`、`MessageBoxA` 导入符号与字符串交叉引用全部恢复！

> [!WARNING]
> **脱壳转储避坑清单与安全隔离原则**：
> 1. **切勿在宿主机上对来源不明的加壳样本执行动态脱壳！** 因为定位 OEP 的过程意味着让壳代码真实执行（部分恶意壳甚至在解压阶段就释放驱动或发起网络外连），务必在**断网（或 Host-Only）且已打好快照的 Windows 虚拟机**内使用 x64dbg 分析。
> 2. **ASLR 导致脱壳后二次运行崩溃**：转储出的 PE 往往保留了开启 `IMAGE_DLLCHARACTERISTICS_DYNAMIC_BASE`（ASLR）的标志，但原始重定位表已被壳消耗或未修复，导致双击运行脱壳文件时基址变化而崩溃。解决办法：用 PE-bear 或 CFF Explorer 取消 `DllCharacteristics` 中的 `DLL can move (ASLR)` 标志位，或在静态分析器（Ghidra）中直接将其当作静态分析镜像使用即可（蓝队分析往往只需静态反编译成功，不必强求脱壳件能双击运行）。
> 3. **别忘了 `Fix Dump`**：只点 `Dump` 而不点 `Fix Dump` 生成的文件，其 `Import Directory` 依然指向残缺壳表，拖进 Ghidra 后所有外部调用都会显示为无法识别的绝对指针！

## 课后动手小练习

### 练习 1：命中 `CreateFileW` 断点时的 x64 寄存器取证
你在 `x64dbg` 中分析一个 64 位 Windows 诊断工具，给 `kernel32.CreateFileW` 下了断点并成功命中。已知 `CreateFileW` 的函数原型如下：

```c
HANDLE CreateFileW(
    LPCWSTR lpFileName,            // 第 1 参数：UTF-16LE 宽字符文件路径
    DWORD   dwDesiredAccess,       // 第 2 参数：访问权限（如 GENERIC_READ=0x80000000）
    DWORD   dwShareMode,           // 第 3 参数：共享模式
    LPSECURITY_ATTRIBUTES lpSec,   // 第 4 参数：安全属性指针
    DWORD   dwCreationDisposition, // 第 5 参数：打开/创建策略（如 OPEN_EXISTING=3）
    DWORD   dwFlagsAndAttributes,  // 第 6 参数
    HANDLE  hTemplateFile          // 第 7 参数
);
```

请回答：
1. 在刚断在 `CreateFileW` 第一条指令时，应当从哪些寄存器或栈偏移读取 `lpFileName`、`dwDesiredAccess` 与第 5 参数 `dwCreationDisposition`？
2. 在 Dump 窗口中查看 `lpFileName` 指向的内存时，若默认 ASCII 视图看起来每个字母中间都夹着一个点（如 `C.:.\.c.o.n.f.i.g.`），应如何切换视图才能清晰读取？
3. 如何立刻跳回用户模块中调用 `CreateFileW` 后的下一条指令？

<details><summary>点击查看参考答案与解析</summary>

1. **Windows x64 调用约定定位参数**：
   - `lpFileName`（第 1 参数）位于 **`RCX`**；
   - `dwDesiredAccess`（第 2 参数）位于 **`EDX` / `RDX`**；
   - `dwCreationDisposition`（第 5 参数）位于栈上的 **`[RSP + 0x28]`**！
   - **关键易错点解析**：调用者 `call CreateFileW` 后，栈顶 `[RSP + 0x00]` 存放 8 字节**返回地址**，`[RSP + 0x08]` 至 `[RSP + 0x27]` 是 32 字节（`0x20`）的 **Shadow Space（Home Space）**，因此第 5 个参数紧随其后位于 `[RSP + 0x28]`！
2. **UTF-16LE 宽字符切换**：
   - `CreateFileW` 末尾的 **`W`** 代表 Wide（UTF-16LE 双字节编码），每个英文字母占 2 字节（高字节为 `0x00`），所以在 ASCII 视图下会显示成间隔的点号。
   - 在 Dump 窗口中右键选择 **Text → UNICODE**（或 **Hex → UNICODE** / 通过 **Codepage** 选择 `UTF-16LE`，亦可在命令栏运行 `log "{utf16@rcx}"`）即可清晰读取完整宽字符路径。
3. **快速返回用户代码**：
   - 方式 A：直接按 **`Alt + F9`**（Run to User Code），执行完 `CreateFileW` 并自动停在用户模块调用点之后（同时 `RAX` 中正好放着刚返回的 `HANDLE` 文件句柄！）。
   - 方式 B：如果只想静态查看调用位置而不让文件真的被打开，右键栈顶 `[RSP]` 选择 **Follow QWORD in Disassembler** 或双击 **Call Stack** 里的用户模块栈帧即可。

</details>

### 练习 2：为什么软件断点会触发自校验异常，而硬件断点不会？
在审计一个带完整性保护（代码段 CRC32 自校验）的 64 位授权靶场程序时，你发现在关键校验函数里按 `F2` 打软件断点后，程序直接报“Tamper Detected”并退出；而取消软件断点、改用硬件执行断点（`bphws <addr>, x`）后，程序顺利断下且未触发任何异常。请从底层原理阐述原因，并说明硬件断点的局限性。

<details><summary>点击查看参考答案与解析</summary>

1. **软件断点暴露的原因**：
   - 软件断点本质上由调试器调用 `WriteProcessMemory` 将目标代码地址的首字节修改为 `0xCC`（`INT3` 指令）。
   - 当程序的完整性检测逻辑遍历自身 `.text` 节计算哈希或 CRC32 校验和时，它读到的不再是原始机器码字节，而是被篡改过的 `0xCC`，计算出的校验值与预期不符，从而立刻察觉代码被调试或篡改。
2. **硬件断点隐蔽的原因**：
   - 硬件断点完全不修改目标进程内存中的任何字节！它由调试器通过 `SetThreadContext` 将目标地址写入 CPU 内部的调试地址寄存器 **`DR0–DR3`** 并配置 **`DR7`** 控制位。当 CPU 指令指针 `RIP` 命中该地址时，由硬件自动抛出单步/调试异常。因此内存中的 `.text` 字节纹丝不动，CRC32 校验顺利通过。
3. **硬件断点的核心局限**：
   - x86-64 架构只提供 **`DR0`、`DR1`、`DR2`、`DR3`** 共 **4 个**硬件调试寄存器，因此同一时刻最多只能激活 4 个硬件断点；
   - 此外，部分高级反调试技术仍可能通过 `GetThreadContext` 检查线程上下文中 `DR0–DR3` 是否非零，或触发主动异常在 SEH 回调里探测并清零调试寄存器。

</details>

### 练习 3：Scylla 脱壳排错实战
你用 `x64dbg` + `Scylla` 对练习用的 UPX 64 位加壳程序完成了内存转储，但随后遇到了两个异常现象：
- 现象 A：把 `diag_checker_dump.exe` 拖进 Ghidra 后，反编译界面依然看不到 `MessageBoxA` 等 API 名称，全都是无法解析的间接函数指针；
- 现象 B：修复后的 `diag_checker_dump_SCY.exe` 在 Ghidra 里代码清晰可读，但直接双击运行时却发生崩溃（Access Violation）。

请分别解释这两种现象的根因，并给出标准处理方法。

<details><summary>点击查看参考答案与解析</summary>

1. **现象 A 根因与解决**：
   - **根因**：直接把仅点击 `Dump` 产出的原始转储文件拖进了 Ghidra，或者在 `Scylla` 中忘记点击 `IAT Autosearch` → `Get Imports` → `Fix Dump`（或 `OEP` 填错导致 `IAT Autosearch` 没扫到完整 IAT）。原始内存转储文件的 PE 头里 `Import Directory` 依然指向加壳前的壳表，Ghidra 找不到合法的导入函数名表。
   - **解决**：确认调试器精准停在 OEP，在 Scylla 中核对 `OEP` 数值，执行 `IAT Autosearch` → `Get Imports`（用 `Show Invalid` + `Cut Thunk` 清理尾部的无效红色指针）→ `Dump` → **`Fix Dump`**，随后只分析带有 `_SCY` 后缀的修复后文件。
2. **现象 B 根因与解决**：
   - **根因**：最常见的原因是 **ASLR（`DYNAMIC_BASE`）重定位不匹配**——转储时内存镜像是按某次动态基址（如 `0x7FF712340000`）拍下来的，而原始重定位表已经被加壳器修改或失效；下次双击运行时 Windows 把它加载到了新基址，代码里若有依赖原基址的偏移就会崩溃。此外，未清理的无效 IAT Thunk 或未恢复的 TLS 数据也可能导致二次运行崩溃。
   - **解决**：
     - 如果目的是静态逆向审计（蓝队 90% 的场景），只要 Ghidra 已能清晰还原全部函数与 API 交叉引用，脱壳任务其实**已经成功**，无需强求双击运行；
     - 若确实需要二次运行动态调试，可使用 PE-bear / CFF Explorer 打开 `_SCY.exe`，清除 `OptionalHeader.DllCharacteristics` 中的 `0x0040`（`IMAGE_DLLCHARACTERISTICS_DYNAMIC_BASE`）关闭 ASLR，并将 `ImageBase` 修正为转储时的基址。

</details>

<!-- NEXT_STEP_NAV_START -->
---

> ⬅️ 上一课：[Windows API 核心机制、句柄、PEB/TEB 与 Windows x64…](./02-winapi-and-windows-x64-calling-convention.md) ｜ 📖 [本课目录](./README.md) ｜ ➡️ 下一课：[从 Linux（ELF / GDB）到 Windows（PE / x64dbg）逆向…](./04-from-linux-elf-to-windows-pe-mindset.md)
