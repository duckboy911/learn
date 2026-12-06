# 第 4 课：从 Linux（ELF / GDB）到 Windows（PE / x64dbg）逆向分析心智迁移实战（Bridging Linux ELF/GDB to Windows PE/x64dbg Analysis Workflow）

> 📍 **当前位置**：[首页](../../README.md) › [🧭 通关向导](../../LEARNING-PATH.md) › [阶段 4](../README.md) › [4.5 Windows PE / WinAPI / x64dbg 过渡](./README.md) › 第 4 / 4 课

> | 项目 | 内容 |
> | :--- | :--- |
> | **所属阶段** | [阶段 4：系统化静态/动态分析 + Windows PE/x64dbg 过渡 + 刷题通关](../README.md) |
> | **所属课程** | [4.5 Windows PE 格式、WinAPI 与 x64dbg 动态调试过渡（衔接阶段 5）](./README.md)（第 4 / 4 课） |
> | **原视频 / 课程直达** | [x64dbg 官方网站](https://x64dbg.com) ｜ [Microsoft Learn：PE 文件格式规范](https://learn.microsoft.com/en-us/windows/win32/debug/pe-format) |
> | **时长 / 章节范围** | 衔接专题（4.5 收官课：Linux 与 Windows 双平台逆向方法论、ABI 对比与工具链无缝迁移） |
> | **前置知识** | Linux ELF/GDB/`strace`/`ltrace`/Ghidra 实战基础（4.1–4.4）、PE 结构、WinAPI、Windows x64 调用约定与 x64dbg 调试基础（4.5 第 1–3 课） |
> | **资料溯源与严谨度标注** | 本课为 4.5 过渡专题收官实战，依据 System V AMD64 ABI、Microsoft x64 Calling Convention、ELF/PE 官方规范及 GDB/x64dbg 命令手册体系化整理编写；文中跨平台对照实验的 Linux 端代码（`vault_linux.c`）、反汇编片段及 Python 逆推求解脚本（`solve_vault.py`）均已在本地 Linux（GCC + `objdump` + Python 3）环境实编译实测验证，Windows 端等价代码（`vault_win.c`）与 Windows x64 汇编形态严格遵循标准 MSVC/MinGW-w64 ABI 规范撰写（虚拟地址为 ASLR 教学示意值），全程遵循防御性教学与合法安全研究规范 |

## 本节学习目标

1. 建立清晰的**跨平台逆向统一心智模型**：熟练将 Linux 平台的 ELF、GOT/PLT、Syscall、`strace`/`ltrace` 与 GDB 操作，一对一精准映射到 Windows 平台的 PE、IAT、WinAPI、Procmon/API Monitor 与 x64dbg 工具链。
2. 能够在不查看文件头的情况下，仅凭一段 x86-64 汇编代码中的参数寄存器、栈空间分配（Shadow Space vs. Red Zone）、非易失寄存器保存习惯与外部调用形式，秒辨其属于 Linux System V 还是 Windows x64 编译产物。
3. 掌握跨平台安全缓解机制（`PIE`/`ASLR`、`NX`/`DEP`、`Stack Canary`/`/GS Cookie`、`RELRO`/`CFG`）的对应关系，能够站在蓝队防御视角评估双平台二进制的安全编译基线。
4. 规避 Linux 选手转向 Windows 逆向时最易踩中的三大“隐形陷阱”：**UTF-16LE 宽字符编码盲区**、**WinAPI 多层转发而非直调 `syscall`** 以及 **早于 `AddressOfEntryPoint` 执行的 PE TLS 回调函数**。

## 核心英文术语对照表

| 英文术语 | 中文含义 | 本课核心理解 |
| :--- | :--- | :--- |
| **System V AMD64 ABI** | Linux/macOS 64 位应用二进制接口 | 规定前 6 个整数参数依次使用 `RDI/RSI/RDX/RCX/R8/R9`，允许 128 字节栈顶下方 Red Zone |
| **Microsoft x64 ABI** | Windows 64 位应用二进制接口 | 规定前 4 个整数参数使用 `RCX/RDX/R8/R9`，调用者必须在栈上预留 32 字节 Shadow Space |
| **GOT / PLT vs. IAT** | 动态函数解析表对比 | Linux 通过 PLT 跳板 + GOT 延迟绑定 `.so` 函数；Windows 通过 PE 的导入地址表 IAT 间接调用 `.dll` 函数 |
| **Syscall vs. WinAPI** | 系统调用与用户态封装层 | Linux 程序可直接触发固定编号的 `syscall`；Windows 几乎始终经 `kernel32` → `kernelbase` → `ntdll` 逐层调用 |
| **Red Zone vs. Shadow Space** | 红区与影子空间 | Linux 叶子函数可临时借用 `[RSP-128..RSP-1]`；Windows 严禁使用栈下空间，要求调用方在 `[RSP..RSP+31]` 预留 32 字节 |
| **Stack Canary vs. `/GS` Cookie** | 栈溢出金丝雀保护 | Linux 从 `fs:0x28` 取随机 Canary；Windows MSVC 从全局变量 `__security_cookie` 与 `RSP` 异或后压栈保护 |
| **NX vs. DEP** | 数据执行保护 | Linux ELF 称 NX（`GNU_STACK` 不可执行）；Windows PE 称 DEP（`/NXCOMPAT`），底层均依赖 CPU 页表 NX 位 |
| **PIE vs. DynamicBase (ASLR)** | 地址空间随机化 | Linux 编译 `-fPIE -pie` 实现主程序随机加载；Windows 链接 `/DYNAMICBASE` 并配合 `.reloc` 表实现基址随机化 |
| **CFG (Control Flow Guard)** | 控制流防护（Windows） | 微软在编译器与内核层协同实现的间接调用目标白名单校验机制，有效遏制劫持控制流攻击 |
| **UTF-16LE (Wide String)** | Windows 宽字符编码 | WinAPI 中 `W` 后缀函数（如 `CreateFileW`）采用的小端 16 位编码，英文字符在内存中呈隔字节插 `0x00` 形态 |
| **TLS Callbacks** | 线程局部存储回调函数 | 登记在 PE 数据目录第 9 项（TLS Directory）中的初始化函数，**执行时机早于程序入口点 EP/OEP** |
| **FLOSS / Procmon** | Windows 逆向侦察利器 | FLOSS 专精提取 ASCII/UTF-16LE 与混淆栈字符串；Procmon 充当 Windows 世界的实时文件/注册表/进程 `strace` |

## 一、打破平台壁垒：Linux 与 Windows 二进制逆向全景对照地图

许多同学在阶段 4 前半段已经把 Linux 下的 ELF、GDB、`objdump`、`strace`/`ltrace` 玩得非常顺手，可一拿到 Windows 的 `.exe` 样本就瞬间心里发怵。其实你完全不需要从零重学逆向——**两个平台跑在同一颗 x86-64 CPU 上，指令集、算术运算、条件跳转与加解密算法逻辑 100% 相同！**

真正发生变化的，只是围绕在 CPU 外面的三层“操作系统包装”：**可执行文件容器格式（ELF → PE）**、**函数传参契约（System V → Microsoft x64）** 和 **操作系统系统调用与观察工具链**。

```mermaid
flowchart LR
    Core["核心逆向方法论: 侦察 -> 静态定位 -> 动态验证 -> 算法还原"] --> L1["Linux ELF 分析路线"]
    Core --> W1["Windows PE 分析路线"]

    L1 --> L2["静态侦察: file / readelf / strings / objdump / Ghidra"]
    L2 --> L3["行为追踪: strace 与 ltrace"]
    L3 --> L4["动态调试: GDB + pwndbg"]

    W1 --> W2["静态侦察: DIE / PE-bear / FLOSS / Ghidra"]
    W2 --> W3["行为追踪: Procmon 与 API Monitor"]
    W3 --> W4["动态调试: x64dbg + Scylla"]

    L4 --> Out["统一交付: 协议规范 / 逆向求解脚本 / 安全审计报告"]
    W4 --> Out
```

为了让你彻底打通脑海中的“翻译词典”，请务必收藏并熟记以下五大核心维度对照表：

### 1.1 二进制容器与动态链接对比

| 对比维度 | Linux（ELF64） | Windows（PE32+） | 逆向分析关注点 |
| :--- | :--- | :--- | :--- |
| **文件魔数** | `7F 45 4C 46`（`\x7fELF`） | `4D 5A`（`MZ`）+ `e_lfanew` → `50 45 00 00`（`PE\0\0`） | 提取内存嵌入载荷时凭魔数快速雕刻（Carving） |
| **加载视图结构** | Program Headers（`PT_LOAD` 段）与 Section Headers（节）分离 | 仅靠 Section Headers 统一描述磁盘偏移（`PointerToRawData`）与内存偏移（`VirtualAddress`） | 理解 RVA ↔ FOA 换算与内存对齐（`0x1000` vs `0x200`） |
| **共享库扩展名** | `.so`（Shared Object，如 `libc.so.6`） | `.dll`（Dynamic Link Library，如 `kernel32.dll`） | Windows DLL 拥有独立入口函数 `DllMain` |
| **外部函数导入** | `PLT` 跳板 + `GOT` 地址表（支持延迟绑定 Lazy Binding） | `Import Directory` + `IAT`（加载时直接填入绝对地址） | 反汇编里 Linux 见 `call func@plt`，Windows 见 `call qword ptr [rip + __imp_func]` |
| **入口点机制** | `_start` → `__libc_start_main` → `main` | `TLS Callbacks`（若有）→ `mainCRTStartup` → `main` / `WinMain` | Windows 分析前务必检查 PE 中是否存在 TLS 回调！ |

### 1.2 ABI 寄存器与栈约定差异（汇编秒辨关键！）

| 规则项 | Linux（System V AMD64） | Windows（Microsoft x64） |
| :--- | :--- | :--- |
| **整数/指针参数寄存器** | 6 个：`RDI`, `RSI`, `RDX`, `RCX`, `R8`, `R9` | 4 个：`RCX`, `RDX`, `R8`, `R9` |
| **浮点参数寄存器** | `XMM0` – `XMM7`（共 8 个） | `XMM0` – `XMM3`（与整数位一一对应占位） |
| **返回值寄存器** | `RAX`（128 位扩展用 `RDX`） | `RAX`（浮点用 `XMM0`） |
| **易失寄存器（Caller-saved）** | `RAX`, `RCX`, `RDX`, **`RSI`**, **`RDI`**, `R8–R11` | `RAX`, `RCX`, `RDX`, `R8–R11` |
| **非易失寄存器（Callee-saved）** | `RBX`, `RBP`, `R12–R15` | `RBX`, `RBP`, **`RSI`**, **`RDI`**, `R12–R15` |
| **特殊栈约定** | 栈顶下方 128 字节 **Red Zone**（叶子函数可免减 `RSP`） | 调用方必须为被调方在栈顶预留 **32 字节 Shadow Space** |
| **第 5 个参数所在位置（进入被调函数瞬间）** | 寄存器 **`R8`** | 栈内存 **`[RSP + 0x28]`**（8 字节返回地址 + 32 字节影子空间之后） |

### 1.3 静态/动态工具链与安全缓解机制全景映射

| 分析阶段 / 防护维度 | Linux 常用工具与机制 | Windows 等价工具与机制 |
| :--- | :--- | :--- |
| **文件类型 / 查壳 / 熵值** | `file`, `readelf -hS`, `rabin2` | **Detect It Easy (DIE)**, **PE-bear**, CFF Explorer |
| **字符串提取** | `strings -a`, `strings -el` | **Mandiant FLOSS**（自动提取 ASCII、UTF-16LE 与栈动态构造字符串） |
| **静态反汇编 / 反编译** | `objdump`, **Ghidra**, IDA, Binary Ninja | **Ghidra**, IDA, Binary Ninja（跨平台完全通用！）, `dumpbin` |
| **系统行为 / API 追踪** | `strace`（系统调用）, `ltrace`（库调用） | **Process Monitor (Procmon)**, **API Monitor**, Frida |
| **地址随机化缓解** | PIE (`-fPIE -pie`) + 内核 ASLR | `/DYNAMICBASE` + `/HIGHENTROPYVA` + `.reloc` |
| **不可执行栈/堆缓解** | NX (`GNU_STACK RW`) | DEP (`/NXCOMPAT`) |
| **栈缓冲区溢出检测** | Stack Canary（`fs:0x28` + `__stack_chk_fail`） | MSVC `/GS` Security Cookie（`__security_cookie` XOR `RSP`） |
| **间接调用/GOT 保护** | Full RELRO + Intel CET (`endbr64`) | **CFG (`/guard:cf`)** + CET Shadow Stack |

### 1.4 GDB 与 x64dbg 高频调试命令一对一速查表

| 调试动作 | Linux `GDB`（含 `pwndbg`） | Windows `x64dbg`（快捷键 / 命令栏） |
| :--- | :--- | :--- |
| **地址/函数下软件断点** | `b *0x4011d6` / `b strcmp` | `F2` / `bp 0x7FF7...` / `bp MessageBoxA` |
| **单步步入 / 单步步过** | `si` / `ni` | `F7` / `F8` |
| **继续运行 / 跳出当前函数** | `c` / `finish` | `F9` / `Ctrl+F9`（跳出系统库直接用 `Alt+F9`） |
| **硬件写/访问监控断点** | `watch *(int*)0x601040` / `rwatch` | `bphws 0x7FF7..., w, 4`（或 Dump 右键硬件断点） |
| **查看内存与字符串** | `x/16gx $rsp` / `x/s $rdi` | 右键寄存器 `Follow in Dump` / `log "{s:rcx}"` |
| **查看进程内存段权限** | `info proc mappings` / `vmmap` | 切换顶部 **Memory Map** 标签页 |
| **查看函数调用栈** | `bt`（backtrace） | 切换顶部 **Call Stack** 标签页 |
| **修改寄存器或内存补丁** | `set $eax = 1` / `set {char}0x... = 0x90` | 双击寄存器改值 / 选中指令按 `Space` + `Ctrl+P` 落盘 |

## 二、同一段算法的双平台“照妖镜”：跨平台等价实战拆解

光看表格还不够过瘾——让我们用同一套核心校验逻辑，分别构建 Linux 版本（`vault_linux.c`）和 Windows 等价版本（`vault_win.c`），把它们放到汇编显微镜下并排对比，你瞬间就能看穿两个平台的底层共性与表层差异！

### 2.1 Linux 端实测程序与真实反汇编（`vault_linux.c`）

下面是一个极简、无害的 4 字节令牌校验教学程序 `vault_linux.c`：

```c
/* vault_linux.c：Linux ELF 跨平台对照基准程序（已在本地 GCC 实编译验证） */
#include <stdint.h>
#include <stdio.h>
#include <string.h>

/* 核心令牌校验函数：禁止内联，便于清晰对比 System V 与 Windows x64 ABI */
__attribute__((noinline))
int verify_token(const char *input, uint32_t salt) {
    static const uint32_t expected[4] = {
        0x13572528u, 0x13572228u, 0x13573628u, 0x13573088u
    };
    if (strlen(input) != 4) {
        return 0;
    }
    for (size_t i = 0; i < 4; i++) {
        uint32_t v = ((uint32_t)(uint8_t)input[i] ^ salt) + (uint32_t)(i * 0x13u);
        uint32_t mixed = ((v << 5) | (v >> 27)) ^ 0x13572468u;
        if (mixed != expected[i]) {
            return 0;
        }
    }
    return 1;
}

int main(void) {
    char buf[32] = {0};
    printf("[Linux Vault] Enter 4-char token: ");
    if (!fgets(buf, sizeof(buf), stdin)) {
        return 1;
    }
    buf[strcspn(buf, "\r\n")] = '\0';

    if (verify_token(buf, 0x5Au)) {
        puts("[+] Access Verified (Linux ELF)");
        return 0;
    }
    puts("[-] Invalid Token");
    return 1;
}
```

在本地 Ubuntu Linux 中使用 `gcc -O1 -no-pie vault_linux.c -o vault_linux` 实测编译并运行验证：

```bash
gcc -O1 -no-pie vault_linux.c -o vault_linux
printf "PE64\n" | ./vault_linux
printf "TEST\n" | ./vault_linux
objdump -d -M intel --disassemble=verify_token vault_linux
```

实测运行输出：

```text
[Linux Vault] Enter 4-char token: [+] Access Verified (Linux ELF)
[Linux Vault] Enter 4-char token: [-] Invalid Token
```

实测抓到的真实 Linux x86-64 `verify_token` 反汇编（附逐行解析注释）：

```asm
00000000004011d6 <verify_token>:
  4011d6: endbr64                             ; Intel CET 间接跳转目标合法标记
  4011da: push   rbp                          ; 保存非易失寄存器 rbp、rbx（注意：未保存 rsi/rdi！）
  4011db: push   rbx
  4011dc: sub    rsp, 0x8                     ; 仅减 8 字节使栈按 16 字节对齐，无 32 字节 Shadow Space
  4011e0: mov    rbx, rdi                     ; 参数 1 (input) 来自 System V 约定的 rdi
  4011e3: mov    ebp, esi                     ; 参数 2 (salt)  来自 System V 约定的 esi
  4011e5: call   4010a0 <strlen@plt>          ; 通过 PLT 跳板调用 libc 的 strlen（参数 1 仍在 rdi）
  4011ea: mov    rdx, rax                     ; rdx = strlen(input)
  4011ed: mov    eax, 0x0                     ; 预设返回值 0
  4011f2: cmp    rdx, 0x4                     ; 校验长度是否等于 4
  4011f6: jne    401230 <verify_token+0x5a>   ; 不等于 4 直接返回 0
  4011f8: mov    ecx, 0x0                     ; ecx = 归纳变量 i * 0x13（GCC 自动强度削减）
  4011fd: mov    edx, 0x0                     ; rdx = 循环下标 i = 0
  401202: lea    rsi, [rip+0xe67]             ; rsi 指向 .rodata 中的 expected 数组（0x402070）
  401209: movzx  eax, BYTE PTR [rbx+rdx*1]    ; 零扩展取出 input[i]
  40120d: xor    eax, ebp                     ; eax = input[i] ^ salt
  40120f: add    eax, ecx                     ; eax = (input[i] ^ salt) + i * 0x13
  401211: rol    eax, 0x5                     ; 编译器将 (v<<5)|(v>>27) 优化成单条 32 位循环左移指令
  401214: xor    eax, 0x13572468              ; 与魔数异或
  401219: cmp    DWORD PTR [rsi+rdx*4], eax   ; 对比 expected[i]
  40121c: jne    401237 <verify_token+0x61>   ; 任一字节不匹配即返回 0
  40121e: add    rdx, 0x1                     ; i++
  401222: add    ecx, 0x13                    ; 步进累加 0x13
  401225: cmp    rdx, 0x4                     ; i < 4 ?
  401229: jne    401209 <verify_token+0x33>
  40122b: mov    eax, 0x1                     ; 全部匹配，返回 1
  401230: add    rsp, 0x8                     ; 恢复栈帧并返回
  401234: pop    rbx
  401235: pop    rbp
  401236: ret
```

顺便观察实测 `main` 函数开头与结尾的栈保护机制（Linux Stack Canary）：

```asm
  401247: mov    rax, QWORD PTR fs:0x28       ; 从线程控制块 fs:0x28 读取随机 Canary
  401250: mov    QWORD PTR [rsp+0x28], rax    ; 存放于局部变量 buf 之上紧邻保存寄存器处
  ...
  4012dc: mov    rdx, QWORD PTR [rsp+0x28]    ; 返回前取出栈中 Canary
  4012e1: sub    rdx, QWORD PTR fs:0x28       ; 比对是否被缓冲区溢出篡改
  4012ea: jne    40130c <main+0xce>           ; 若不相等则跳去调用 __stack_chk_fail@plt 强杀进程
```

### 2.2 Windows 端等价程序（`vault_win.c`）与 ABI 汇编差异透视

现在把完全相同的 `verify_token` 算法搬到 Windows 平台，仅将外层输入输出替换为标准 WinAPI（含宽字符弹窗 `MessageBoxW` 以直观展示 Windows 特性）：

```c
/* vault_win.c：与 Linux 版核心算法 100% 一致的 Windows 64 位对照程序 */
#include <windows.h>
#include <stdint.h>
#include <stdio.h>
#include <string.h>

__declspec(noinline)
int verify_token(const char *input, uint32_t salt) {
    static const uint32_t expected[4] = {
        0x13572528u, 0x13572228u, 0x13573628u, 0x13573088u
    };
    if (strlen(input) != 4) {
        return 0;
    }
    for (size_t i = 0; i < 4; i++) {
        uint32_t v = ((uint32_t)(uint8_t)input[i] ^ salt) + (uint32_t)(i * 0x13u);
        uint32_t mixed = ((v << 5) | (v >> 27)) ^ 0x13572468u;
        if (mixed != expected[i]) {
            return 0;
        }
    }
    return 1;
}

int main(void) {
    char buf[32] = {0};
    printf("[Win64 Vault] Enter 4-char token: ");
    if (!fgets(buf, sizeof(buf), stdin)) {
        return 1;
    }
    buf[strcspn(buf, "\r\n")] = '\0';

    if (verify_token(buf, 0x5Au)) {
        /* 故意采用 W 宽字符版本（UTF-16LE）展示与 Linux UTF-8 的关键区别 */
        MessageBoxW(NULL, L"[+] Access Verified (Win64 PE)", L"Win64 Vault", MB_OK);
        return 0;
    }
    MessageBoxW(NULL, L"[-] Invalid Token", L"Win64 Vault", MB_ICONWARNING);
    return 1;
}
```

当使用 MSVC (`cl /O1 /GS vault_win.c user32.lib`) 编译后，在 Ghidra 或 x64dbg 中看到等价 `verify_token` 与 `main` 调用点时，会清晰浮现 **5 处教科书级跨平台指纹差异**（以下展示按标准 Microsoft x64 ABI 生成的典型等价汇编形态，地址为 ASLR 示意值）：

```asm
; ===== Windows x64 等价 verify_token 典型形态（对比上方 Linux 版！）=====
00007FF710001100 <verify_token>:
  mov    qword ptr [rsp+0x08], rbx        ; [差异 1] 直接利用调用方预留的 Shadow Space 保存非易失寄存器！
  mov    qword ptr [rsp+0x10], rsi        ; [差异 2] Windows ABI 中 rsi/rdi 为非易失寄存器，使用前必须保存！
  push   rdi
  sub    rsp, 0x20                        ; [差异 3] 为下方调用 strlen 预留 32 字节 Shadow Space
  mov    rdi, rcx                         ; [差异 4] 参数 1 (input) 来自 rcx（非 rdi！）
  mov    ebx, edx                         ;          参数 2 (salt)  来自 edx（非 esi！）
  call   qword ptr [rip + __imp_strlen]   ; [差异 5] 经由 PE IAT 间接调用，而非 ELF PLT！
  cmp    rax, 0x4
  jne    return_zero
  ...
  ; 核心算术循环体几乎 100% 相同！
  movzx  eax, byte ptr [rdi + rdx]        ; 取 input[i]
  xor    eax, ebx                         ; ^ salt
  add    eax, ecx                         ; + i * 0x13
  rol    eax, 0x5                         ; 完全相同的单条 32 位循环左移！
  xor    eax, 0x13572468                  ; 完全相同的魔数异或！
  cmp    dword ptr [rsi + rdx*4], eax
  ...
```

而在 `main` 中，MSVC `/GS` 安全保护也呈现出与 Linux `fs:0x28` 截然不同的汇编指纹：

```asm
  ; MSVC /GS Security Cookie 指纹（替代 Linux 的 fs:0x28 Stack Canary）
  mov    rax, qword ptr [rip + __security_cookie]
  xor    rax, rsp                         ; 与当前栈指针异或增加熵与栈绑定
  mov    qword ptr [rsp+0x48], rax        ; 存入栈帧保护槽
  ...
  ; 调用宽字符 WinAPI MessageBoxW(NULL, L"[+] Access Verified...", L"Win64 Vault", MB_OK)
  xor    ecx, ecx                         ; 参数 1: hWnd = NULL
  lea    rdx, [rip + wstr_verified]       ; 参数 2: UTF-16LE 宽字符串（内存中隔字节含 0x00）
  lea    r8,  [rip + wstr_title]          ; 参数 3: UTF-16LE 标题
  xor    r9d, r9d                         ; 参数 4: uType = MB_OK (0)
  call   qword ptr [rip + __imp_MessageBoxW]
  ...
  mov    rcx, qword ptr [rsp+0x48]
  xor    rcx, rsp
  call   __security_check_cookie          ; 若 Cookie 被篡改则触发快速失败异常终止进程
```

### 2.3 一张图看懂双平台栈帧布局差异（进入被调函数瞬间）

当你分别在 GDB 与 x64dbg 中刚踏入一个接受 5 个参数的函数第一条指令时，眼前的栈顶（`RSP`）布局差异一目了然：

```text
  Linux (System V AMD64 ABI)                         Windows (Microsoft x64 ABI)
  参数 1..6 全在寄存器:                              参数 1..4 在寄存器:
  RDI, RSI, RDX, RCX, R8, R9                         RCX, RDX, R8, R9
  (第 5、6 参数尚未上栈)                             (第 5 参数起必须压栈，且前面夹 32B 影子空间)

       高地址                                             高地址
  +-------------------------+                        +-----------------------------+
  |   调用者栈帧局部变量    |                        |      调用者栈帧局部变量     |
  +-------------------------+                        +-----------------------------+
  |   第 7 参数 (若有)      | [RSP + 0x08]           |      第 6 参数 (若有)       | [RSP + 0x30]
  +-------------------------+                        +-----------------------------+
  |   8 字节返回地址 (RIP)  | <-- RSP                |      第 5 参数              | [RSP + 0x28]
  +-------------------------+                        +-----------------------------+
  |                         |                        | Shadow Space (Home for R9)  | [RSP + 0x20]
  |   128 字节 Red Zone     | [RSP - 0x80..RSP - 1]  | Shadow Space (Home for R8)  | [RSP + 0x18]
  |  (叶子函数可直接借用)   |                        | Shadow Space (Home for RDX) | [RSP + 0x10]
  +-------------------------+                        | Shadow Space (Home for RCX) | [RSP + 0x08]
       低地址                                        +-----------------------------+
                                                     |      8 字节返回地址 (RIP)   | <-- RSP
                                                     +-----------------------------+
                                                          低地址 (严禁使用栈下 Red Zone!)
```

### 2.4 平台无关的逻辑本质：同一份 Python 逆推脚本通吃双平台

不管目标来自 Linux ELF 还是 Windows PE，只要你通过静态/动态分析提炼出了数学约束（`rol32((ch ^ 0x5A) + i * 0x13, 5) ^ 0x13572468 == expected[i]`），最终的自动化求解脚本是**完全跨平台、一字不改**的：

```python
#!/usr/bin/env python3
"""solve_vault.py：从 Linux ELF 与 Windows PE 共享核心算法中自动逆推出合法令牌"""


def ror32(val: int, shift: int) -> int:
    """32 位循环右移：用于精确逆转汇编中的 rol eax, 5"""
    val &= 0xFFFFFFFF
    return ((val >> shift) | (val << (32 - shift))) & 0xFFFFFFFF


def solve() -> str:
    # 从反汇编 .rodata（Linux）或 .rdata（Windows）提取的 4 个 32 位目标常量
    expected = [0x13572528, 0x13572228, 0x13573628, 0x13573088]
    salt = 0x5A
    chars = []

    for i, target in enumerate(expected):
        # 1. 逆转末尾的魔数异或（^ 0x13572468）
        before_xor = target ^ 0x13572468
        # 2. 逆转 32 位循环左移 5 位（rol 5 -> ror 5）
        v = ror32(before_xor, 5)
        # 3. 逆转步进加法（- i * 0x13）与盐值异或（^ 0x5A）
        ch = ((v - i * 0x13) & 0xFF) ^ salt
        chars.append(chr(ch))

    return "".join(chars)


if __name__ == "__main__":
    token = solve()
    print(f"[+] Recovered cross-platform token: {token}")
```

运行 `python3 solve_vault.py` 实测输出：

```text
[+] Recovered cross-platform token: PE64
```

> [!TIP]
> **逆向视角衔接**：养成“先看架构外衣，再剥离平台噪音，最后直抓核心算法”的习惯！当你把 `sub rsp, 0x28`（32 字节 Shadow Space + 8 字节对齐）和 `call qword ptr [rip + __imp_...]` 看顺眼之后，阅读 Windows x64 汇编的流畅度会迅速追平甚至超过 Linux——因为 Windows 的 WinAPI 命名极其自解释（如 `CryptDecrypt`、`InternetOpenUrlW`、`RegOpenKeyExW`），往往单看导入表就能猜出程序 70% 的意图！

## 三、Linux 选手转向 Windows 逆向最易踩中的三大思维误区

很多在 Linux CTF 里如鱼得水的同学，初次面对真实 Windows 样本或蓝队应急响应任务时，容易把三个 Linux 默认假设错误照搬到 Windows 上，导致分析南辕北辙：

### 误区 1：默认 `strings` 扫不出关键字就误判样本“加密或加壳了”

- **根因**：Linux 世界几乎统一采用单字节兼容的 UTF-8；而 Windows 内核与现代 WinAPI 内部统一采用 **UTF-16LE（Wide Character）**——每个 ASCII 字符占 2 字节（例如 `"PE64"` 在内存中是 `50 00 45 00 36 00 34 00 00 00`）。Linux 默认的 `strings` 命令只扫描连续可打印单字节序列，面对隔一个字节就插一个 `\x00` 的 UTF-16LE 会**全部漏扫**！
- **破局**：
  - 在 Linux 宿主机上分析 Windows PE 时，务必追加 `-el`（16 位小端）参数执行 **`strings -el target.exe`**；
  - 在 Windows 分析虚拟机里，直接用开源神器 **Mandiant FLOSS**（`floss target.exe`），它不仅同时提取 ASCII 和 UTF-16LE 静态字符串，还能通过内置模拟引擎自动还原恶意软件常用的“逐字节拼装栈字符串（Stack Strings）”。

### 误区 2：苦苦寻找 `syscall` 指令或抱怨 Windows 没有 `strace`

- **根因**：在 Linux 中，系统调用号（如 `x86-64` 下 `read=0`, `write=1`, `openat=257`）对用户态 ABI 永久稳定，静态程序甚至常手写 `syscall`；而在 Windows 中，**内核系统调用号（SSN）在每次 Windows 10/11 大版本更新中都可能变动**！微软强制要求常规程序必须通过稳定的高层 DLL 入口逐层向下转发：
  `用户 EXE` → `kernel32.dll`（文档化公开 API）→ `kernelbase.dll`（核心实现层）→ `ntdll.dll`（`NtCreateFile` 等 Native API 封装，真正执行 `syscall` 进入内核）。
- **破局**：
  - 不要在主 EXE 的 `.text` 里苦找 `syscall`（顺便提一句：如果某个陌生 EXE 自己手写了直接 `syscall` 指令，这反而是极高危的**绕过 EDR/杀软 Hook** 恶意行为特征，蓝队应立刻拉响警报！）；
  - 用 **Sysinternals Process Monitor（Procmon）** 替代 `strace`（按进程名过滤，毫秒级捕获所有文件、注册表、线程与网络事件），用 **Rohitab API Monitor** 或 **x64dbg 条件日志断点** 替代 `ltrace`。

### 误区 3：以为一切代码都从 Entry Point 开始，忽略 **TLS 回调函数（TLS Callbacks）**

- **根因**：Linux 开发者习惯关注 `.init_array`（构造函数）和 `main`；而在 Windows PE 格式中，存在一个隐蔽且极其经典的机制——**TLS Callbacks（线程局部存储回调）**，它登记在 PE 可选头 `DataDirectory[9]`（`IMAGE_DIRECTORY_ENTRY_TLS`）的 `AddressOfCallBacks` 数组中。
- **致命时机差**：Windows 加载器在进程初始化阶段、**甚至还没跳进 `AddressOfEntryPoint`（EP/OEP）之前**，就会把 `AddressOfCallBacks` 里的每一个回调函数先执行一遍！
- 许多教学反调试题目和真实恶意软件会把 `IsDebuggerPresent()`、`CheckRemoteDebuggerPresent()` 检测甚至核心解密逻辑直接藏在 TLS 回调中：当你满怀期待按 `F9` 停在 Entry Point 时，人家早在你到达入口前就已经跑完检测并悄悄改变逻辑甚至退出了！

> [!WARNING]
> **Windows PE 分析必备防御性设置与避坑清单**：
> 1. **第一时间开启 x64dbg 的 TLS 断点选项**：在 x64dbg 菜单进入 **Options → Preferences → Events**，务必勾选 **`TLS Callbacks`**（必要时也可勾选 `DLL Entry`）！这样只要 PE 中藏有任何 TLS 回调，调试器就会在它执行的第一条指令处稳稳拦停，彻底杜绝“未到入口就中招”的尴尬。
> 2. **警惕 DLL 搜索顺序劫持（DLL Search Order Hijacking）**：Linux 的动态库搜索严格遵循 `RPATH`/`LD_LIBRARY_PATH`/`/etc/ld.so.cache`；而 Windows 默认优先在**可执行文件所在当前目录**查找非系统已知 DLL。无论是蓝队审计商业软件供应链安全，还是在虚拟机里分析伴随多个 `.dll` 的样本，都要第一时间核查当前目录下有没有冒充系统库名的恶意侧载 DLL（DLL Sideloading）。
> 3. **防御基线速查**：拿到任何 Windows 二进制开展安全审计时，先用 PE-bear 或 `dumpbin /headers` 核查 `DllCharacteristics` 是否完整启用了 **`DYNAMIC_BASE` (ASLR)**、**`NX_COMPAT` (DEP)**、**`HIGH_ENTROPY_VA`** 与 **`GUARD_CF` (CFG)**，并检查是否链接了 `/GS` 安全 Cookie——这些正是蓝队评估 Windows 二进制加固水平的核心指标。

## 四、陌生 Windows PE 前 10 分钟标准化分诊清单（4.5 专题收官）

至此，你已经完整学完了 **4.5 Windows PE 格式、WinAPI 与 x64dbg 动态调试过渡** 的全部 4 课内容。当你下次在隔离虚拟机中拿到一个全新的陌生 Windows `.exe`（无论是合法靶场 Crackme、安全审计组件还是蓝队待分析样本），请直接套用这套“前 10 分钟标准化分诊工作流”：

1. **第 1 分钟（安全隔离与哈希留证）**：确认处于断网/Host-Only 虚拟机并已拍摄干净快照；计算样本 SHA-256 哈希建立分析笔记。
2. **第 2–3 分钟（静态体检与查壳）**：用 **DIE / PE-bear** 确认架构（32/64 位）、编译器类型、各节香农熵（是否 `> 7.0` 疑似加壳）、`DllCharacteristics` 安全缓解位，以及 **`DataDirectory[9]`（TLS Directory）** 是否非零。
3. **第 4–5 分钟（字符串与导入表侦察）**：运行 **FLOSS** 同时提取 ASCII + UTF-16LE + 栈字符串；浏览 PE 导入表（IAT），按文件/注册表/网络/进程注入/加密五大类别快速画像程序意图。
4. **第 6–8 分钟（静态反编译锚定核心）**：若未加壳，直接拖入 **Ghidra**，通过关键字符串或核心 WinAPI 交叉引用（Xref）锁定业务核心函数，结合 Windows x64 ABI 快速重命名变量与结构体。
5. **第 9–10 分钟（动态印证或脱壳转储）**：打开对应位数的 **x64dbg / x32dbg**（确保勾选 `TLS Callbacks`）；未加壳样本直接下 WinAPI 断点验证内存明文数据，加壳样本走“定位 OEP → Scylla Dump & Fix Dump”后再回流 Ghidra！

完成接下来最后一节 **4.6 合法靶场刷题通关指南** 的系统刷题训练后，你就彻底具备了 Linux + Windows 双平台扎实逆向内功，可以昂首迈入 **阶段 5（恶意软件逆向分析与高阶攻防实战）**！

## 课后动手小练习

### 练习 1：汇编“侦探眼”——秒辨操作系统与 ABI
你在分析一个未知来源的 64 位 x86-64 目标文件片段时，没有看到文件头信息，仅看到如下一段反汇编代码：

```asm
0000000140001420:
  mov    qword ptr [rsp+0x08], rbx
  mov    qword ptr [rsp+0x10], rsi
  push   rdi
  sub    rsp, 0x20
  mov    rdi, rcx
  mov    ebx, edx
  lea    rcx, [rip+0x2b10]
  call   qword ptr [rip+0x4080]
  mov    rax, qword ptr [rsp+0x50]
  add    rsp, 0x20
  pop    rdi
  mov    rbx, qword ptr [rsp+0x08]
  mov    rsi, qword ptr [rsp+0x10]
  ret
```

请判断这段汇编编译自 **Linux（System V AMD64）** 还是 **Windows（Microsoft x64）**，并列出至少 **4 条**确凿的汇编级证据；同时推算指令 `mov rax, qword ptr [rsp+0x50]` 读取的是调用方传入的第几个参数？

<details><summary>点击查看参考答案与解析</summary>

结论：这段汇编 100% 编译自 **Windows（Microsoft x64 ABI）** 64 位 PE 程序！

**5 条确凿汇编级证据**：
1. **默认镜像基址特征**：地址 `0x0000000140001420` 是 64 位 Windows EXE（MSVC 链接器）最经典的默认基址 `0x140000000` 附近偏移（Linux 非 PIE 默认基址通常是 `0x400000`）。
2. **直接向 `[rsp+0x08]` 与 `[rsp+0x10]` 写入非易失寄存器**：这只有在调用方已经按 Microsoft x64 规范预留了 32 字节 **Shadow Space（Home Space）** 的前提下才合法！Linux System V 下 `[rsp+0x08]` 已经是调用者的栈帧或多余参数区，绝不允许如此覆盖。
3. **保存 `rsi` 与 `rdi`**：在 Windows x64 ABI 中 `rsi` 和 `rdi` 属于非易失寄存器（Callee-saved），被调函数修改前必须保存并在返回前恢复；而在 Linux System V ABI 中 `rsi`/`rdi` 是易失参数寄存器，不会刻意保存。
4. **函数入口接收参数与再调用传参均使用 `rcx`/`edx`**：`mov rdi, rcx`、`mov ebx, edx` 和调用前 `lea rcx, ...` 完全符合 Windows x64 前两个参数固定走 `RCX`/`RDX` 的规则（Linux 为 `RDI`/`RSI`）。
5. **预留 `sub rsp, 0x20` 配合间接调用 `call qword ptr [rip+...]`**：`0x20` 正好是为内部 `call` 预留的 32 字节 Shadow Space，且间接取指针调用是 PE IAT（`__imp_...`）的典型形态。

**进阶计算：`[rsp+0x50]` 是第几个参数？**
- 函数内部执行了 `push rdi`（`-8` 字节）和 `sub rsp, 0x20`（`-0x20` 字节），因此当前 `rsp` 相对于刚进入函数时的原始 `rsp_entry` 低了 `0x28` 字节；
- 换算回进入函数瞬间的偏移：`[rsp + 0x50] == [rsp_entry + 0x28]`；
- 根据 Microsoft x64 栈布局：`[rsp_entry + 0x00]` 为返回地址，`[rsp_entry + 0x08 .. 0x27]` 为 32 字节 Shadow Space，**`[rsp_entry + 0x28]` 正好就是调用方传入的第 5 个参数！**

</details>

### 练习 2：宽字符字符串侦察盲区排查
你在 Linux 分析机上拿到一个未加壳的 Windows PE 样本 `audit_tool.exe`，运行 `strings audit_tool.exe | grep -i "Access"` 却一无所获；但放到 Windows 虚拟机里运行时，它明明弹出了包含 `"Access Verified"` 字样的窗口。
1. 请解释为什么默认 `strings` 找不到该字符串，并写出在 Linux 终端里能够立即扫出它的正确命令；
2. 请写出字符串 `"OK"`（包含末尾宽字符空终止符 `L'\0'`）在 Windows UTF-16LE 内存中的准确十六进制字节序列。

<details><summary>点击查看参考答案与解析</summary>

1. **原因与正确命令**：
   - 该程序调用的是 Windows 宽字符 API（如 `MessageBoxW`），字符串在 PE 的 `.rdata` 节中以 **UTF-16LE（2 字节小端编码）** 存储。每个英文字母高字节均为 `0x00`，而默认 `strings` 只匹配单字节连续可打印 ASCII 字符（默认最短 4 字节），遇到每隔 1 字节就出现的 `0x00` 直接中断扫描，因而彻底漏检。
   - Linux 下正确命令为添加 **`-el`**（encoding = 16-bit little-endian）：
     ```bash
     strings -el audit_tool.exe | grep -i "Access"
     ```
   - 若同时排查 ASCII 与 UTF-16LE（甚至混淆栈字符串），推荐直接使用跨平台工具 **`floss audit_tool.exe`**。
2. **`L"OK"` 的 UTF-16LE 十六进制字节序列**：
   - `'O'` = `0x004F` → 小端存储为 `4F 00`；
   - `'K'` = `0x004B` → 小端存储为 `4B 00`；
   - 宽字符终止符 `L'\0'` = `0x0000` → 存储为 `00 00`；
   - 完整 6 字节序列为：**`4F 00 4B 00 00 00`**。

</details>

### 练习 3：从 `ltrace` + `GDB watch` 迁移到 Windows 动态分析工作流
在 Linux 逆向时，你最擅长用 `ltrace` 找到程序调用 `fread()` 读配置文件的位置，再用 GDB 对保存配置解析结果的全局变量下硬件写观察点（`watch *0x404060`），快速定位修改该全局变量的校验函数。现在面对一个 64 位 Windows PE（调用 `ReadFile` 读配置文件并修改某个全局标志位 `g_status`），请完整写出等价的 Windows 静态/动态定位方案（含工具选择与 x64dbg 关键操作步骤）。

<details><summary>点击查看参考答案与解析</summary>

一套高效、标准的 Windows 等价迁移方案如下：

1. **第一步：替代 `strace`/`ltrace` 确认目标文件与调用时机**
   - 先用 **Process Monitor（Procmon）** 按目标进程名过滤 `CreateFile` / `ReadFile` 事件，迅速确认程序读取的配置文件精确路径、读取偏移与字节数；
   - 若要快速验证有无隐藏前置逻辑，用 `x64dbg` 载入前先在 `Options → Preferences → Events` 中勾选 **`TLS Callbacks`**。
2. **第二步：在 x64dbg 中用 WinAPI 断点替代 `ltrace` 拦截读取缓冲区**
   - 停在系统断点后，在命令栏输入 `bp ReadFile` 并按 `F9` 运行；
   - 命中 `kernel32.ReadFile(hFile, lpBuffer, nNumberOfBytesToRead, lpNumberOfBytesRead, lpOverlapped)` 时，依据 Windows x64 ABI 记下第 2 参数 **`RDX`（`lpBuffer` 接收缓冲区地址）**；
   - 按 **`Alt + F9`**（Run to User Code）执行完 `ReadFile` 回到用户模块，在 Dump 窗口中 `Ctrl + G` 查看 `lpBuffer` 已被填满的配置内容。
3. **第三步：用硬件访问/写断点替代 `GDB watch` 锁定修改全局变量的逻辑**
   - **方法 A（追踪配置数据流）**：在 Dump 窗口选中刚读入的配置数据首字节，右键 **Breakpoint → Hardware, Access → DWORD**，按 `F9` 直接断在解析配置的核心函数里；
   - **方法 B（直接监控全局标志位 `g_status`）**：若已在 Ghidra 中定位了 `g_status` 的 RVA（换算当前 ASLR 基址得到实时 VA），在 x64dbg 命令栏输入 `bphws <g_status_VA>, w, 4`（设置 4 字节硬件写断点），按 `F9` 即可在 `g_status` 被改写的下一条指令精准停下，查看当前函数即定位目标校验逻辑！

</details>

<!-- NEXT_STEP_NAV_START -->
---

> ⬅️ 上一课：[x64dbg 实战入门——界面布局、API 断点、内存补丁与 Scylla 脱壳转储](./03-x64dbg-quickstart-breakpoints-and-dumping.md) ｜ 📖 [本课目录](./README.md) ｜ ➡️ 下一站：[主线推荐下一站](../06-practice-platforms-guide/01-practice-platforms-playbook.md)

> [!TIP]
> **🧭 本模块已完成！**
>
> - **主线推荐下一站**：[查看 **4.6 合法公开靶场刷题手册**，规划实战刷题节奏](../06-practice-platforms-guide/01-practice-platforms-playbook.md)
