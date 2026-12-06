# 逆向 KeyGenMe 算法并编写 Python 算号器（Ziggy's KeyGenMe #0 Reverse Engineering Tutorial）

> 📍 **当前位置**：[首页](../../../README.md) › [🧭 通关向导](../../../LEARNING-PATH.md) › [阶段 5](../../README.md) › [方向目录](../README.md) › [5.6.3 引擎与网络封包逆向（GH RE）](./README.md) › 第 5 / 10 课

> | 项目 | 内容 |
> | :--- | :--- |
> | **所属阶段** | [阶段 5：细分方向进阶（6 大方向全深度展开）](../../README.md) |
> | **所属课程** | [5.6.2 Guided Hacking — Reverse Engineering 核心专题（已去重）](./README.md)（第 5 / 10 课） |
> | **原视频 / 课程直达** | [YouTube: Ziggy's KeyGenMe #0 Reverse Engineering Tutorial](https://www.youtube.com/watch?v=S6XSzosRk6A&list=PLGEEAO6lKluw&index=5) |
> | **时长 / 章节范围** | 18:46（完整覆盖文件侦察、静态定位 `ValidateKey`、动态调试分析、Python 3 算号器编写） |
> | **前置知识** | x86 / x86-64 基础汇编与寄存器（`EAX`–`EDI`、标志位、循环与位运算）、IDA Pro 与调试器基础、Python 3 基础语法 |
> | **资料溯源与严谨度标注** | 基于本集原视频元数据（Guided Hacking 出品）与对应核心逆向技术原理编写，原样本逐帧细节与偏移请对照原视频；文中的本地自研等价教学靶标 `mini_keygenme`、反汇编片段、GDB 寄存器跟踪与 Python 3 算号器均在本地 Linux x86-64（GCC 13.3 + Python 3.12 + GDB）下实测复现 |

## 本节学习目标

学完本课后，你将能够：

1. 明确 **KeyGenMe / CrackMe** 作为合法逆向工程训练靶标的定位，并掌握“**文件侦察 → 静态定位 → 动态验证 → 算法复现 → 安全加固**”五步标准逆向工作流。
2. 熟练运用文件查壳与依赖分析工具（如 PEiD / Detect It Easy、`depends.exe`、`file`、`readelf`）快速识别 **MASM 手写汇编程序** 与 C/C++ 编译程序在体积、入口点与导入表（IAT）上的显著指纹差异。
3. 能够结合 IDA Pro 静态分析（导入函数交叉引用、控制流图与编译器常量优化识别）与调试器动态分析（断点、寄存器快照与中间值校验），完整还原序列号校验函数 `ValidateKey` 的底层运算逻辑。
4. 规避 Python 无限精度整数带来的位宽陷阱，精准模拟 x86 32 位无符号算术回绕（Modulo $2^{32}$）与循环移位（`ROL`/`ROR`），写出简洁可验证的 Python 3 算号器（KeyGen）。
5. 从软件安全与蓝队架构视角，理解为什么客户端对称/确定性序列号校验在逆向面前必然失效，以及现代软件如何采用**非对称数字签名**与**服务端鉴权**构建可信授权体系。

## 核心英文术语对照表

| 英文术语 | 中文含义 | 本课核心理解 |
| :--- | :--- | :--- |
| **KeyGenMe / CrackMe** | 合法逆向训练靶标程序 | 专门为逆向工程学习、竞赛与安全招聘设计的授权测试程序；KeyGenMe 要求还原完整生成算法，而非简单修改跳转 |
| **File Reconnaissance** | 文件侦察（信息收集） | 打开反汇编器前的第一步体检：判断架构、是否加壳/加密、使用何种编译器、导入了哪些系统 API |
| **Packer / Cryptor** | 加壳器 / 加密壳 | 压缩或加密原始可执行代码并在运行时自解密的工具（如 UPX、VMProtect）；侦察阶段需先确认是否存在壳 |
| **MASM (Microsoft Macro Assembler)** | 微软宏汇编器 | 直接将 x86 汇编代码组装为 PE 文件的工具，生成的可执行文件无 C 运行时库（CRT）冗余，结构极其精炼 |
| **PEiD / Detect It Easy (DIE)** | PE 特征查壳识别工具 | 通过比对数百种编译器与加壳器签名，快速判断目标 PE 文件的编译工具链与加壳状态 |
| **Dependency Walker (`depends.exe`)** | PE 依赖与导入表查看器 | 解析可执行文件依赖的 DLL 及导入函数（IAT）的工具，现代 Windows 环境下常用开源替代品 `Dependencies` |
| **IAT (Import Address Table)** | 导入地址表 | PE 文件中记录外部 Win32 API 函数地址的表格，逆向时常以 `GetDlgItemTextA` 等输入 API 为切入锚点 |
| **Cross-References (Xrefs)** | 交叉引用 | 反汇编器统计某字符串、全局变量或 API 被哪些指令调用的索引关系，是静态定位核心逻辑的最短路径 |
| **Dialog Procedure (`DlgProc`)** | 对话框回调函数 | Win32 GUI 程序响应按钮点击（`WM_COMMAND`）、文本输入和窗口关闭事件的中心消息分发函数 |
| **Bitwise Rotation (`ROL` / `ROR`)** | 循环左移 / 循环右移 | 移出的最高位（或最低位）不会丢弃而是补回另一端的位操作，常见于轻量级哈希与序列号混淆算法 |
| **Modulo $2^{32}$ Wrap-Around** | 32 位整数回绕 | x86 32 位寄存器发生溢出时自动截断保留低 32 位的硬件特性，在 Python 中必须显式 `& 0xFFFFFFFF` 还原 |
| **Asymmetric Signature** | 非对称数字签名 | 使用私钥离线签发许可、客户端仅内置公钥验签（如 Ed25519 / RSA-PSS）的安全授权机制 |

---

## 一、从“暴力爆破”到“算法还原”：KeyGenMe 五步标准工作流

在逆向工程入门阶段，许多学习者对 CrackMe 的第一反应是找到关键比较后的条件跳转（例如 `jz` / `jne`），把机器码改成 `nop` 或反向跳转——这被称为 **Patching（打补丁/爆破）**。Patching 固然能快速改变程序分支，但它就像“拆掉门锁”，你并没有真正读懂锁芯内部的齿轮构造。

而本课聚焦的 **KeyGenMe** 提出了更高的工程要求：**不修改目标二进制的哪怕一个字节，通过彻底读懂其校验函数 `ValidateKey` 的数学变换规则，反推出一个独立的外部程序（KeyGen），能为任意合法用户名生成通过校验的序列号。** 值得一提的是，KeyGenMe 与 CrackMe 完全是安全社区公开、合法的训练素材——正如原视频简介提到的，连 Malwarebytes 等知名杀毒与安全厂商也会主动发布官方 CrackMe，用来训练安全研究员与考察候选人的逆向功底。

综合本课原视频的教学主线，分析一个 KeyGenMe 遵循清晰的**五步标准化流水线**：

```mermaid
flowchart LR
    S1["1. 文件侦察: PEiD 与导入表体检"] --> S2["2. 静态定位: IDA 交叉引用找 ValidateKey"]
    S2 --> S3["3. 动态分析: 调试器断步跟踪寄存器"]
    S3 --> S4["4. 算法复现: Python 3 模拟 32 位运算"]
    S4 --> S5["5. 交叉验证与授权安全复盘"]
```

这一流程不仅适用于 KeyGenMe，在真实逆向场景（如分析恶意软件的 DGA 域名生成算法、配置文件解密算法、或私有通信协议校验和）中也是完全一致的方法论。

---

## 二、文件侦察（File Reconnaissance）：识别 MASM 程序与导入表特征

拿到一个未知二进制文件时，最忌讳直接双击运行或一头扎进海量汇编函数里盲找。高效率的逆向工程师总会先做 2 分钟的**文件侦察**。

### 1. 查壳与编译器指纹（PEiD / Detect It Easy）

原视频首先使用经典的 **PEiD**（内置 600 余种 PE 签名；在现代 64 位 Windows 环境下推荐使用持续维护的开源工具 **Detect It Easy / DIE**，Linux 下则配合 `file`、`readelf` 与 `rabin2`）检测目标文件：

- **确认是否加壳（Packed / Protected）**：如果扫描结果显示 UPX、ASPack 或高熵加密区段，则需要先脱壳再静态分析；若未加壳，则可直接送入 IDA Pro / Ghidra。
- **确认编译器工具链**：原视频中 PEiD 识别出 Ziggy's KeyGenMe #0 由 **MASM（Microsoft Macro Assembler）** 在机器级直接汇编而成。

为什么“MASM 汇编编写”是一个极为重要的情报？我们可以对比 MASM 与常规 C/C++ 编译产物在静态分析时的巨大差异：

| 对比维度 | MASM 手写汇编 PE 文件 | MSVC / GCC 编译的 C/C++ 程序 |
| :--- | :--- | :--- |
| **入口点代码（Entry Point）** | 几乎直接进入作者手写的主逻辑（如调用 `GetModuleHandleA` + `DialogBoxParamA`） | 入口先执行数百行 CRT（C Runtime）初始化代码（堆初始化、安全 Cookie、命令行解析等），随后才进入 `main` |
| **函数总数与体积** | 极少（往往只有 3–10 个函数，文件仅数 KB），几乎没有冗余库函数噪音 | 静态链接时动辄数百上千个库函数，需要靠 FLIRT 签名过滤 |
| **调用约定与寄存器习惯** | 常见 Win32 `stdcall` 压栈传参，作者常把中间状态直接保存在 `EBX`/`ESI`/`EDI` 等寄存器中 | 编译器会按优化等级自动做栈帧分配、常量折叠、强度削减（Strength Reduction） |
| **字符串与资源区段** | 对话框布局常存放在 `.rsrc` 资源段，界面控件通过整数 ID（`Control ID`）引用 | 同样可使用资源段，但往往混杂大量标准库错误提示字符串 |

### 2. 导入表侦察（`depends.exe` / `Dependencies` / `objdump`）

接着，原视频使用 **Dependency Walker（`depends.exe`）** 检查目标程序的导入函数（IAT）。对于一个轻量级的 MASM GUI KeyGenMe，其导入表往往短小精悍，通常只依赖两三个核心系统 DLL：

- `kernel32.dll`：`GetModuleHandleA`、`ExitProcess`、`lstrlenA` 等基础进程与字符串操作；
- `user32.dll`：`DialogBoxParamA`（加载对话框窗口）、`GetDlgItemTextA`（读取用户输入的用户名与序列号）、`SetDlgItemTextA` / `MessageBoxA`（输出校验成功或失败提示）。

> [!TIP]
> **逆向视角衔接**：即便一个程序在导入表里“看起来没多少函数”，这恰恰是**极好的消息**——说明它没有引入庞大的第三方加密库（如 OpenSSL / Crypto++），其核心算法必然是作者在 `.text` 代码段里用几十到几百行原生汇编手写的自定义变换。此时把 `GetDlgItemTextA` 或 `MessageBoxA` 当作入口锚点，往往只需顺着交叉引用（Xrefs）点击 1–2 次就能直达 `ValidateKey` 函数。

---

## 三、静态与动态联动定位 `ValidateKey`：等价靶标完整拆解

在 IDA Pro 中分析 Windows MASM GUI KeyGenMe 时，标准的定位路径非常直观：

1. 在 **Imports（导入表）** 窗口找到 `GetDlgItemTextA`（或 `GetWindowTextA`），按快捷键 `X` 查看 **交叉引用（Xrefs）**。
2. 跳转到调用点，通常位于对话框消息处理函数 `DlgProc(hWnd, uMsg, wParam, lParam)` 的 `WM_COMMAND` 分支（`uMsg == 0x111`）内。
3. 程序一般会连续两次调用 `GetDlgItemTextA`：第一次读取 `Username` 缓冲区，第二次读取 `Serial` 缓冲区，紧接着就会把两个缓冲区地址压栈（或放入寄存器）并 `call ValidateKey`。

为了让你**无需依赖原视频里的闭源样本文件，就能在本地亲手复现从静态反汇编、动态寄存器跟踪到 Python 算号器通关的完整闭环**，下面我们构造一个与 MASM KeyGenMe 结构风格高度一致的本地教学靶标 `mini_keygenme.c`（聚焦纯净 32 位寄存器位运算与格式化比对，无任何外部密码库）。

### 1. 编写并编译本地教学靶标 `mini_keygenme.c`

```c
// mini_keygenme.c — 本地可复现 KeyGenMe 教学靶标
#include <stdio.h>
#include <stdint.h>
#include <string.h>

/* 32 位循环左移（对应 x86 硬件指令 rol eax, 5） */
static inline uint32_t rol32(uint32_t v, unsigned int s) {
    return (v << s) | (v >> (32U - s));
}

/* 核心校验函数：禁止内联，便于在反汇编与调试器中独立观察 */
__attribute__((noinline))
int validate_key(const char *name, const char *serial) {
    size_t len = strlen(name);
    if (len < 4 || len > 32) {            // 用户名长度限制：4~32 字节
        return 0;
    }

    uint32_t acc = 0x5A17C0DEu;           // 固定 32 位初始种子
    for (size_t i = 0; i < len; i++) {
        uint32_t ch = (uint8_t)name[i];   // 按无符号字节取出当前字符 ASCII
        acc ^= (ch + (uint32_t)(i * 0x13u)); // 字符加索引步长后异或累加器
        acc = rol32(acc, 5);              // 32 位循环左移 5 比特
        acc += 0x9E3779B9u;               // 加上黄金分割常数（32 位无符号回绕）
    }

    uint32_t expected_hi = (acc >> 16) ^ 0xBEEFu;     // 高 16 位掩码异或
    uint32_t expected_lo = (acc & 0xFFFFu) ^ 0xCAFEu; // 低 16 位掩码异或

    char expected[20];
    snprintf(expected, sizeof(expected), "ZG-%04X-%04X", expected_hi, expected_lo);
    return strcmp(serial, expected) == 0; // 与用户输入序列号逐字节比对
}

int main(int argc, char **argv) {
    if (argc != 3) {
        printf("Usage: %s <Username> <Serial>\n", argv[0]);
        return 1;
    }
    if (validate_key(argv[1], argv[2])) {
        puts("[+] Valid Key! Good job, reverse engineer.");
        return 0;
    } else {
        puts("[-] Invalid Key. Keep analyzing!");
        return 1;
    }
}
```

在终端中编译并执行侦察命令（使用 `-O1 -fno-pie -no-pie` 保持地址直观，贴近 IDA 静态分析视角）：

```bash
gcc -O1 -fno-omit-frame-pointer -fno-pie -no-pie mini_keygenme.c -o mini_keygenme
file mini_keygenme
strings -t x mini_keygenme | grep -E "ZG-|Valid Key|Invalid Key"
```

实际输出如下：

```text
mini_keygenme: ELF 64-bit LSB executable, x86-64, version 1 (SYSV), dynamically linked, not stripped
   2004 ZG-%04X-%04X
   2040 [+] Valid Key! Good job, reverse engineer.
   2070 [-] Invalid Key. Keep analyzing!
```

可以看到，字符串 `"ZG-%04X-%04X"` 位于只读数据段偏移 `0x2004`（加载到虚拟地址 `0x402004`），这就是我们在 IDA 中通过 Strings 窗口就能立刻锁定的第一条黄金线索。

### 2. 静态反汇编精读：逐行翻译 `validate_key`

使用 `objdump -d -M intel --disassemble=validate_key mini_keygenme` 获取完整机器码反汇编，下面我们以“**黑盒逆向视角**”（假设你没看过源码）逐段拆解其真实汇编输出：

```nasm
00000000004011d6 <validate_key>:
  4011d6: endbr64
  4011da: push   rbp
  4011db: mov    rbp,rsp
  4011de: push   r12
  4011e0: push   rbx
  4011e1: sub    rsp,0x20
  4011e5: mov    r12,rdi                  ; 保存参数 1: r12 = name
  4011e8: mov    rbx,rsi                  ; 保存参数 2: rbx = serial
  ...                                     ; (此处省略栈金丝雀 fs:0x28 写入)
  4011fa: call   4010b0 <strlen@plt>      ; rax = strlen(name)

  ; --- [片段 A：长度合法性检查（经典无符号区间折叠）] ---
  4011ff: lea    rcx,[rax-0x4]            ; rcx = len - 4
  401203: mov    edx,0x0                  ; 预设返回值 edx = 0 (失败)
  401208: cmp    rcx,0x1c                 ; 比较 (len - 4) 与 0x1c (28)
  40120c: ja     401296 <validate_key+0xc0> ; 无符号大于 28 (含 len<4 下溢回绕) 直接返回 0!

  ; --- [片段 B：核心字节循环（32 位寄存器运算）] ---
  401212: mov    rdx,r12                  ; rdx = 当前字符指针 ptr = name
  401215: lea    rdi,[r12+rax*1]          ; rdi = 结束哨兵指针 end = name + len
  401219: mov    ecx,0x0                  ; ecx = 索引步长累加器 (初始 0, 每轮 +0x13)
  40121e: mov    esi,0x5a17c0de           ; esi = acc = 0x5A17C0DE (初始种子)

  401223: movzx  eax,BYTE PTR [rdx]       ; eax = (uint8_t)(*ptr)，零扩展避免符号污染
  401226: add    eax,ecx                  ; eax = ch + ecx (等价于 ch + i * 0x13)
  401228: xor    eax,esi                  ; eax = acc ^ (ch + i * 0x13)
  40122a: rol    eax,0x5                  ; eax = rol32(eax, 5)
  40122d: lea    esi,[rax-0x61c88647]     ; ★亮点：esi = eax + 0x9E3779B9 (mod 2^32)!
  401233: add    rdx,0x1                  ; ptr++
  401237: add    ecx,0x13                 ; ecx += 0x13 (编译器将乘法优化为加法)
  40123a: cmp    rdi,rdx                  ; ptr 是否到达 name + len？
  40123d: jne    401223 <validate_key+0x4d> ; 未结束则跳回循环体

  ; --- [片段 C：拆解高低 16 位并格式化比对] ---
  40123f: mov    r9d,esi                  ; r9d = 最终 acc
  401242: shr    r9d,0x10                 ; r9d = acc >> 16 (取高 16 位)
  40124a: movzx  esi,si                   ; esi = acc & 0xFFFF (取低 16 位)
  40124d: xor    esi,0xcafe               ; 低 16 位异或 0xCAFE -> 压栈传给 snprintf
  401253: push   rsi
  401254: xor    r9d,0xbeef               ; 高 16 位异或 0xBEEF -> 第 6 参数 r9d
  40125b: mov    r8d,0x402004             ; r8  = "ZG-%04X-%04X" 格式字符串
  ...
  401279: call   401090 <__snprintf_chk@plt> ; 拼接 expected 存入 [rbp-0x30]
  40127e: lea    rsi,[rbp-0x30]           ; rsi = expected
  401282: mov    rdi,rbx                  ; rdi = 用户输入的 serial
  401285: call   4010d0 <strcmp@plt>      ; 比较 serial 与 expected
  40128e: test   eax,eax                  ; 返回值是否为 0？
  401290: sete   dl                       ; 若相等则 dl = 1，否则 dl = 0
  401293: movzx  edx,dl
```

请务必停下来仔细品味上面反汇编中出现的**三个教科书级逆向识别技巧**：

1. **无符号区间折叠（`4011ff`–`40120c`）**：
   `lea rcx, [rax-0x4]` 配合 `cmp rcx, 0x1c` 和无符号跳转 `ja`（Jump if Above），只用一次比较就同时检验了上下界！因为当 `len < 4` 时，`rax - 4` 发生无符号下溢变成极大正数（如 `0xFFFFFFFFFFFFFFFF`），必然满足无符号 `> 0x1c`；当 `len > 32` 时，`len - 4 > 28` 同样触发 `ja`。所以合法区间是 $[4, 4 + 28] = [4, 32]$。
2. **乘法强度削减（`401219` & `401237`）**：
   源码写的是 `i * 0x13`，但汇编里根本没有 `imul` 指令！编译器直接初始化 `ecx = 0`，每轮循环 `add ecx, 0x13`。逆向时遇到线性递增的辅助寄存器，要立刻联想到原代码里的 `i * stride`。
3. **补码常量伪装（`40122d`）**：
   源码写的是 `acc += 0x9E3779B9u`，但反汇编显示为 `lea esi, [rax - 0x61c88647]`！这是因为 `lea` 的位移量字段采用 32 位有符号立即数，而在模 $2^{32}$ 算术下：
   $$-0\text{x}61\text{C}88647 \equiv 2^{32} - 0\text{x}61\text{C}88647 = 0\text{x}9\text{E}3779\text{B}9 \pmod{2^{32}}$$
   你在 IDA 或 x64dbg 中看到 `lea reg, [reg - 0x61c88647]` 或 `sub eax, 0x61c88647` 时，**千万不要以为一定在做减法**——它们在 32 位无符号加法语义下与 `+ 0x9E3779B9` 完全等价！

用一张 ASCII 位级数据流图，可以把整个 `validate_key` 的数据变换牢牢刻在脑海里：

```text
初始状态: acc (ESI) = 0x5A17C0DE   [31 ........................ 0]
                         │
   ┌─────────────────────▼──────────────────────┐
   │  对每个字节 ch = name[i] (i = 0 .. len-1)   │
   │  1) tmp = (uint8_t)ch + (i * 0x13)         │
   │  2) acc = acc ^ tmp                        │
   │  3) acc = ROL32(acc, 5)  [高5位绕回低5位]   │
   │  4) acc = (acc + 0x9E3779B9) mod 2^32      │
   └─────────────────────┬──────────────────────┘
                         │ 循环结束，得到最终 32 位 acc
            ┌────────────┴────────────┐
            ▼                         ▼
   高 16 位: (acc >> 16)       低 16 位: (acc & 0xFFFF)
            │                         │
        XOR 0xBEEF                XOR 0xCAFE
            │                         │
            ▼                         ▼
     expected_hi (%04X)        expected_lo (%04X)
            └────────────┬────────────┘
                         ▼
             格式化为 "ZG-XXXX-XXXX"
                         │
            strcmp(user_serial, expected) == 0 ?
```

### 3. 动态调试验证：用 GDB（类比 x64dbg）校验中间寄存器状态

静态读懂汇编后，绝不要直接拍脑袋写算号器，而是应当像原视频演示的那样，在调试器（Windows 下用 **x64dbg**，Linux 下用 **GDB**）中对循环出口与最终字符串比较处下断点，实地核对寄存器里的实时值：

```bash
gdb -batch \
  -ex "set disassembly-flavor intel" \
  -ex "b *0x40123f" \
  -ex "b *0x401285" \
  -ex "run GuidedHacking TEST-0000" \
  -ex 'printf "[After loop] acc (esi) = 0x%08x\n", $esi' \
  -ex "continue" \
  -ex 'printf "[Before strcmp] user_serial (rdi) = %s\n", (char*)$rdi' \
  -ex 'printf "[Before strcmp] expected    (rsi) = %s\n", (char*)$rsi' \
  ./mini_keygenme
```

真实调试输出：

```text
Breakpoint 1, 0x000000000040123f in validate_key ()
[After loop] acc (esi) = 0x8aed331f

Breakpoint 2, 0x0000000000401285 in validate_key ()
[Before strcmp] user_serial (rdi) = TEST-0000
[Before strcmp] expected    (rsi) = ZG-3402-F9E1
```

我们可以口算验证断点 1 到断点 2 的转换：
- 循环结束后 `acc = 0x8AED331F`；
- 高 16 位：`0x8AED ^ 0xBEEF = 0x3402`；
- 低 16 位：`0x331F ^ 0xCAFE = 0xF9E1`；
- 拼接结果恰好就是断点 2 在 `RSI` 寄存器中看到的 `"ZG-3402-F9E1"`！

> [!TIP]
> **逆向视角衔接**：在动态调试中记录一个具体输入（如 `"GuidedHacking"`）对应的**中间累加值 `0x8AED331F`**，价值极大。等你用 Python 复现算法时，只要把你的 Python 循环打印出的 `acc` 和调试器里的 `0x8AED331F` 对齐，就能在 10 秒内定位到底是哪一行位运算、循环边界或大小端写偏了，完全无需靠瞎猜排错。

---

## 四、将汇编算法忠实翻译为 16 行 Python 3 算号器（KeyGen）

正如原视频最后将逆向出来的算法精炼为约 16 行 Python 3 脚本一样，下面我们把上面还原出的逻辑编写为干净、可直接运行的 `keygen.py`：

```python
#!/usr/bin/env python3
"""等价教学靶标 mini_keygenme 的 Python 3 算号器（KeyGen）"""
import sys

def rol32(val: int, bits: int) -> int:
    # Python 整数无位宽上限，必须用 & 0xFFFFFFFF 模拟 x86 32 位寄存器回绕
    val &= 0xFFFFFFFF
    return ((val << bits) | (val >> (32 - bits))) & 0xFFFFFFFF

def generate_key(name: str) -> str:
    if not (4 <= len(name) <= 32):
        raise ValueError("用户名长度必须在 4 到 32 个字符之间")
    acc = 0x5A17C0DE
    for i, ch in enumerate(name.encode("ascii")):
        acc = (acc ^ ((ch + i * 0x13) & 0xFFFFFFFF)) & 0xFFFFFFFF
        acc = rol32(acc, 5)
        acc = (acc + 0x9E3779B9) & 0xFFFFFFFF
    return f"ZG-{(acc >> 16) ^ 0xBEEF:04X}-{(acc & 0xFFFF) ^ 0xCAFE:04X}"

if __name__ == "__main__":
    user = sys.argv[1] if len(sys.argv) > 1 else "GuidedHacking"
    print(f"Username : {user}")
    print(f"Serial   : {generate_key(user)}")
```

执行算号器并将生成的序列号喂回二进制程序进行端到端验证：

```bash
python3 keygen.py GuidedHacking
./mini_keygenme GuidedHacking WRONG-0000
./mini_keygenme GuidedHacking ZG-3402-F9E1
```

终端实测输出：

```text
Username : GuidedHacking
Serial   : ZG-3402-F9E1
[-] Invalid Key. Keep analyzing!
[+] Valid Key! Good job, reverse engineer.
```

完全匹配！无需修改二进制的任何字节，我们的 Python 算号器就能为任意合法用户名生成 100% 通过校验的序列号。

> [!WARNING]
> **常见坑点与避坑指南（汇编转 Python 的三大“静默杀手”）**：
> 1. **忘记 32 位掩码截断**：C/汇编里的 `uint32_t` 或 `EAX` 寄存器会在超过 `0xFFFFFFFF` 时自动丢弃高位，而 Python 3 的 `int` 是**任意精度大整数**。如果你漏写了 `& 0xFFFFFFFF`，一次 `rol32` 就会把高位移到第 33~37 位，导致后续每一轮结果全部雪崩偏离！
> 2. **混淆有符号扩展（`movsx`）与无符号扩展（`movzx`）**：某些老旧 MASM 或 C 代码使用 `char`（有符号 8 位）读取字符，如果用户名包含非 ASCII 扩展字节（`0x80`–`0xFF`），`movsx eax, byte ptr [esi]` 会将其符号扩展为 `0xFFFFFF80`–`0xFFFFFFFF`，在 Python 中需用 `ctypes.c_int8(b).value & 0xFFFFFFFF` 精确对齐。
> 3. **移位位数超过位宽**：在 x86 架构中，`rol eax, cl` 指令在硬件层会对移位次数 `cl` 自动取模 32（即 `bits & 31`）；若逆向到动态移位位数（如由某字符决定的 `cl`），Python 中必须先执行 `bits %= 32`，否则 `val >> (32 - bits)` 会直接抛出 `ValueError: negative shift count`。

---

## 五、蓝队与软件安全视角：为什么客户端纯算法校验必然失守？

完成 KeyGenMe 训练后，站在**软件架构师与安全工程师**的立场，我们必须追问一个根本问题：为什么商业软件不能像 `mini_keygenme` 这样把“输入 → 算期望序列号 → `strcmp` 比较”写在客户端里？

根本原因在于 **对称/确定性校验的对称性缺陷**：只要客户端本身能够从 `Username` 计算出正确的 `Serial`，那么任何能够读取客户端机器码的人（掌握了本课的逆向流程），就天然拥有了与官方算号器**完全等价的计算能力**。即便加上再复杂的异或、魔数、甚至加壳混淆，也只是拖延逆向时间（Security by Obscurity），无法提供数学意义上的安全性。

现代正规商业软件在设计离线或在线授权系统时，通常遵循以下分层防御架构：

| 防御层次 | 核心技术手段 | 能防住什么？ | 残余风险与应对 |
| :--- | :--- | :--- | :--- |
| **第一层：非对称数字签名（离线授权底线）** | 使用 **Ed25519** 或 **RSA-PSS** 算法：厂商仅在离线安全服务器用**私钥**对 `{username, expiry, features}` 签名生成 License；客户端仅内置**公钥**做 `verify(pubkey, payload, sig)` | **彻底杜绝 KeyGen（算号器）**！哪怕攻击者 100% 反编译看清每一行验签代码，也无法在没有私钥的情况下伪造有效签名 | 攻击者仍可能在本地 Patch 掉 `verify` 的返回值分支，或替换客户端内置公钥 |
| **第二层：代码完整性与反篡改** | 二进制代码签名（Authenticode / codesign）、运行时哈希自校验、关键逻辑防调试/混淆 | 提高本地 Patch 二进制文件或替换内置公钥的成本 | 仅依赖客户端自检终究可被有耐心的逆向者剥离 |
| **第三层：服务端权威校验（核心防线）** | 将高价值计算、云端资源、多人联机状态或核心数据拉取放在服务端，每次请求校验服务端签发的短期 Token / 订阅状态 | **同时杜绝 KeyGen 与客户端 Patching**（改本地界面也没用，服务端拒绝返回核心数据） | 需防范账号凭证泄露、重放攻击与接口越权 |

理解了“攻（如何逆向还原客户端算法）”与“防（为什么必须引入非对称密码学与服务端权威边界）”，你才真正吃透了 KeyGenMe 这一经典课题的全部价值。

---

## 课后动手小练习

### 练习 1：验证补码常量等价性与位宽掩码的重要性
请打开本地 Python 3 解释器完成两项验证：
1. 计算 `(-0x61C88647) & 0xFFFFFFFF` 的十六进制结果，验证它与 `0x9E3779B9` 是否完全相等；
2. 先尝试**仅删除**本课 `keygen.py` 中 `rol32` 返回值末尾的 `& 0xFFFFFFFF` 后运行 `python3 keygen.py GuidedHacking`，再进一步把 `rol32` 与 `generate_key` 循环中**所有的 `& 0xFFFFFFFF` 掩码全部删除**（仅保留最后一行格式化输出）再次运行，对比两次输出的序列号有何不同，并解释背后的数学与位运算原因。

<details><summary>点击查看参考答案与解析</summary>

1. 在 Python 中验证补码等价性：

```python
>>> hex((-0x61C88647) & 0xFFFFFFFF)
'0x9e3779b9'
```

由于 32 位寄存器只在模 $2^{32}$ 剩余类环内运算，加上 `0x9E3779B9` 与减去 `0x61C88647` 在硬件层面完全等价。编译器优先采用 `lea esi, [rax - 0x61c88647]`，既避免了额外 `mov` 指令，又能在单条指令内完成 `esi = eax + const`。

2. 两次实验的实测对比与底层原因如下：
   - **仅删除 `rol32` 返回值末尾的 `& 0xFFFFFFFF`**：运行后输出依然是 **`ZG-3402-F9E1`**，毫无变化！原因在于虽然 `val << 5` 会把原本第 27–31 位的 5 个比特左移到第 32–36 位而产生超过 32 位的高位溢出，但 `generate_key` 紧接着就执行了 `acc = (acc + 0x9E3779B9) & 0xFFFFFFFF`；模 $2^{32}$ 加法的低 32 位结果不受第 32 位及以上高位比特的影响，这些溢出位立刻被下一行的 `& 0xFFFFFFFF` 截断清零，因此没有传播到后续轮次。
   - **同时删除 `rol32` 与 `generate_key` 循环中所有 `& 0xFFFFFFFF` 掩码**：运行后输出瞬间彻底崩坏，变为超长错误序列号 **`ZG-BE64A1CCFEF5AC0020C0-B352`**（循环结束时 `acc` 暴涨至 96 位整数 `0xbe64a1ccfef5ac009e2f79ac`）。原因在于第 1 轮（`i = 0`）结束后 `acc` 已溢出为 36 位整数 `0xbe12f8ce4`；由于外层也没有做 32 位截断，第 2 轮（`i = 1`）执行 `rol32(acc, 5)` 时，右移项 `val >> 27` 会把原本高出 32 位的残留比特直接右移混入低位，从此连低 32 位都彻底与 x86 硬件寄存器分叉并逐轮雪崩放大。
   - **工程习惯结论**：将汇编翻译为 Python 时，绝不能侥幸依赖下游代码偶然存在的截断，应对**每一个 32 位运算节点**坚持显式 `& 0xFFFFFFFF`。

</details>

### 练习 2：无明文字符串场景下的 MASM GUI 静态定位思路
假设你拿到了一个同样由 MASM 编写的 Windows 32 位 GUI KeyGenMe，但作者把 `"Valid Key"`、`"Invalid Key"` 和格式串全部做了简单的异或加密，导致你在 IDA 的 Strings 窗口中搜不到任何提示文本。此时你该如何快速定位 `ValidateKey` 函数？请给出具体步骤。

<details><summary>点击查看参考答案与解析</summary>

在明文字符串不可用时，**Win32 API 导入表（IAT）交叉引用**是最可靠的破局点：

1. **查看导入表（Imports）**：重点关注读取窗口输入与弹窗反馈的 `user32.dll` API，例如 `GetDlgItemTextA/W`、`GetWindowTextA/W`、`SendMessageA`（配合 `WM_GETTEXT` = `0x000D`）以及 `MessageBoxA/W`、`SetDlgItemTextA/W`。
2. **定位输入点（Xrefs）**：对 `GetDlgItemTextA` 按 `X` 追踪交叉引用。在一个典型的 KeyGenMe 中，点击“Check”按钮后会连续调用该函数读取用户名和序列号缓冲区，紧接着的 `call sub_XXXXXX` 极大概率就是 `ValidateKey`。
3. **动态补强（API 断点）**：如果程序连 API 也是动态 `GetProcAddress` 加载的，可直接在 x64dbg 中对 `user32.GetDlgItemTextA`（或底层 `GetWindowTextA`）下软件断点；点击校验按钮命中断点后，执行“运行到返回（Execute till return, `Ctrl+F9`）”回到主模块 `.text` 段，立刻就能看到紧随其后的校验逻辑。

</details>

### 练习 3：从客户端算法校验升级为非对称授权的架构思考
假设某离线工具软件目前采用类似本课的 `validate_key(username, serial)` 机制。产品经理要求“在不搭建联网验证服务器的前提下，彻底阻止外界写出算号器（KeyGen）”。请你设计一个基于 Ed25519 的离线 License 校验方案，并客观指出该方案**仍然无法彻底防住**的攻击方式。

<details><summary>点击查看参考答案与解析</summary>

1. **基于 Ed25519 的离线授权方案**：
   - **密钥管理**：厂商在离线安全环境中生成一对 Ed25519 密钥对 `(PrivateKey, PublicKey)`，严格保密 `PrivateKey`，仅将 32 字节的 `PublicKey` 硬编码编译进客户端二进制中。
   - **签发流程（厂商侧）**：构造明文许可载荷 `payload = "user=Alice;tier=Pro;exp=2027-12-31"`，用私钥计算 64 字节签名 `sig = Ed25519_Sign(PrivateKey, payload)`，将 `Base64(payload + sig)` 作为 License 发给用户。
   - **验签流程（客户端侧）**：客户端解析出 `payload` 与 `sig`，调用内置公钥执行 `Ed25519_Verify(PublicKey, payload, sig)`，验签通过且未过期才解锁功能。
   - **为何能阻止 KeyGen**：即使逆向者把客户端反汇编得一清二楚，手中也只有 `PublicKey`。在椭圆曲线离散对数难题（ECDLP）保障下，无法从公钥反推私钥，因此无法为新用户名伪造合法签名。

2. **仍然无法彻底防住的客户端风险**：
   - **二进制 Patching**：攻击者可直接修改客户端可执行文件，把 `Ed25519_Verify` 的判断跳转 `jz` 改为无条件跳转，或直接把内置的 32 字节官方 `PublicKey` 替换成攻击者自己生成的公钥，从而配合自制私钥签发“仅对被篡改客户端生效”的假许可。
   - **结论**：客户端离线方案只能防止“对原版未改程序的算号器”，若业务需要强防破解保护，必须将核心能力或权威状态迁移至服务端。

</details>

<!-- NEXT_STEP_NAV_START -->
---

> ⬅️ 上一课：[3D 引擎射线检测函数的静态逆向定位：IDA Pro 逆推 TraceLine 实战](./04-how-to-find-traceline-reverse-engineering-ida-pro-tutorial.md) ｜ 📖 [本课目录](./README.md) ｜ ➡️ 下一课：[深入理解内存偏移、实体地址与多级指针链](./06-how-to-find-offsets-entity-addresses-and-pointers.md)
