# 🧭 从零到精通：一步步通关学习向导（看完这个再看这个）

> 📍 [返回仓库首页](./README.md) ｜ [📋 全量 602 篇速查总表](./SYLLABUS.md) ｜ 🌐 [在线电子书站点（带折叠目录与搜索）](https://duckboy911.github.io/learn/)

> [!TIP]
> **为什么需要这份向导？**
> 全库共 44 门课、602 篇教材，如果直接从文件树里翻很容易迷路。请**完全按照下面 Step 1 → Step 16 的顺序**推进——每学完一门课，文章最底部都已帮你铺好 **“🧭 下一步看什么”直达按钮**，顺着点就能一路学完，绝不踩“难度骤升”或“选错顺序”的坑。

---

## 一、快速分流：先明确你的目标，走对应路线

```mermaid
flowchart TD
    START["🚀 起点：阶段 0（CS50P + CS50x + Linux，35 课）"]
    FORK1完成阶段 0 后，选择主攻方向
    MAIN["主线：阶段 1 C 语言 → 阶段 2 x86-64 汇编 → 阶段 3 工具闭环 → 阶段 4 实战与 PE 过渡"]
    WEB["支线：JS 基础 → F12 抓包断点 → 混淆 JS → PicoCTF Web → PortSwigger"]
    S5阶段 5：按兴趣 6 选 1 深挖
    S51["5.1 恶意软件分析 & 脱壳"]
    S52["5.2 Linux / Android / Frida"]
    S53["5.3 现代 C++ & Z3/angr"]
    S54["5.4 二进制漏洞挖掘 Pwn"]
    S55["5.5 硬件与嵌入式固件"]
    S56["5.6 Windows 底层与游戏逆向"]

    START --> FORK1
    FORK1 -->|"底层二进制 / 安全研究 / 恶意软件 / 游戏"| MAIN
    FORK1 -->|"网页接口 / JS 逆向 / Web 安全"| WEB
    MAIN --> S5
    S5 --> S51
    S5 --> S52
    S5 --> S53
    S5 --> S54
    S5 --> S55
    S5 --> S56
```

---

## 二、主线通关顺序表（Step 1 → Step 16，照着顺序一关关打）

| 步序 | 阶段与课程 | 标签 | 篇数 | 学这一步的目的 | 看完后去哪一步？ |
| :---: | :--- | :---: | :---: | :--- | :--- |
| **Step 1** | [0.1 Python 基础（Harvard CS50P）](./stage-00-foundations/01-cs50p/README.md) | `必修` | 11 | 写出基础解码脚本与自动化工具 | → **Step 2**（CS50x） |
| **Step 2** | [0.2 计算机底层通识（CS50x 核心 4 讲）](./stage-00-foundations/02-cs50x-core/README.md) | `必修` | 4 | 理解二进制、编译流程、数组与内存指针 | → **Step 3**（Linux） |
| **Step 3** | [0.3 Linux 命令行实操（Linux Luminarium）](./stage-00-foundations/03-linux-luminarium/README.md) | `必修` | 20 | 熟练操作终端、管道、进程、权限与 SUID | → 主线 **Step 4** / Web 切 **W1** |
| **Step 4** | [1.1 C 语言指针、堆内存与过关实战](./stage-01-c-language/01-brocode-c/README.md) | `必修` | 15 | 看懂未来反编译伪 C 的根基（含 XOR 实战） | → **Step 5**（x86-64） |
| **Step 5** | [2.1 x86-64 汇编主课（OST2 Arch1001）](./stage-02-assembly/01-ost2-arch1001-x86-64/README.md) | `必修` | 69 | 读懂寄存器、栈帧、条件跳转与双平台 ABI | → 主线 **Step 6**（移动端可先补 ARM） |
| *选修* | [2.2 ARM 汇编入门（LaurieWired）](./stage-02-assembly/02-lauriewired-arm-assembly/README.md) | `选修` | 11 | 准备做 Android `.so` 或嵌入式固件再看 | → **Step 6** |
| **Step 6** | [3.1 LiveOverflow 启蒙篇（仅看第 01–20 课！）](./stage-03-re-mindset-and-tools/01-liveoverflow-binary-exploitation/01-liveoverflow-channel-introduction-and-backstory-bin-0x00.md) | `必修` | 20 | 建立二进制思维；**看到第 20 课先停，别硬啃 21–59** | → **Step 7**（Ghidra 第一战） |
| **Step 7** | [3.2 Ghidra 第一战：破解首个 Crackme](./stage-03-re-mindset-and-tools/02-stacksmashing-ghidra-quickstart/01-ghidra-quickstart-solving-simple-crackme.md) | `必修` | 1 | 第一次亲手用 Ghidra 反编译并解开 Crackme | → **Step 8**（LaurieWired） |
| **Step 8** | [3.3 逆向方法论与 Ghidra 脚本](./stage-03-re-mindset-and-tools/03-lauriewired-re-and-ghidra/README.md) | `必修` | 4 | 建立跨平台逆向方法论与自动化脚本能力 | → **Step 9**（OST2 Ghidra） |
| **Step 9** | [3.4 Ghidra 调试器系统课（OST2 Dbg1102）](./stage-03-re-mindset-and-tools/04-ost2-dbg1102-ghidra/README.md) | `必修` | 5 | 吃透 Ghidra 静态界面与调试器联调 | → **Step 10**（OST2 GDB） |
| **Step 10** | [3.5 GDB 动态调试系统课（OST2 Dbg1012）](./stage-03-re-mindset-and-tools/05-ost2-dbg1012-gdb/README.md) | `必修` | 9 | 熟练打断点、改寄存器/内存与使用 pwndbg | → **Step 11**（阶段 4） |
| **Step 11** | [4.1 系统化逆向分析（pwn.college RE）](./stage-04-static-dynamic-practice/01-pwncollege-reverse-engineering/README.md) | `必修` | 6 | 独立分析陌生二进制的标准工作流 | → **Step 12**（PicoCTF RE） |
| **Step 12** | [4.2 PicoCTF 2022 逆向实战](./stage-04-static-dynamic-practice/02-john-hammond-picoctf-re/README.md) | `必修` | 10 | 用 10 道真题建立独立解题直觉 | → **Step 13**（PicoCTF BinExp） |
| **Step 13** | [4.3 PicoCTF 2022 二进制安全实战](./stage-04-static-dynamic-practice/03-john-hammond-picoctf-binexp/README.md) | `必修` | 10 | 实战内存安全机制与静态/动态协同 | → **Step 14**（PE/x64dbg 过渡） |
| *补充* | [4.4 经典软件逆向方法论（OST 2013）](./stage-04-static-dynamic-practice/04-ost-intro-re-software/README.md) | `补充` | 24 | 32 位 x86 经典逆向方法论拓展，可按需挑看 | → **Step 14** |
| **Step 14** | [4.5 Windows PE / WinAPI / x64dbg 过渡](./stage-04-static-dynamic-practice/05-windows-pe-and-x64dbg-bridge/README.md) | `必修` | 4 | **关键桥梁**：从 Linux ELF 平滑过渡到 Windows PE | → **Step 15**（刷题指南） |
| **Step 15** | [4.6 合法公开靶场刷题手册](./stage-04-static-dynamic-practice/06-practice-platforms-guide/01-practice-platforms-playbook.md) | `指南` | 1 | 规划 picoCTF / pwn.college / crackmes.one 长期刷题 | → **Step 16**（阶段 5 六选一） |
| **Step 16** | [阶段 5：六大细分方向中心（按兴趣 6 选 1）](./stage-05-specializations/README.md) | `专精` | 278 | 挑 1 条最感兴趣的方向深挖（详见下方第三节） | — |

> [!NOTE]
> **LiveOverflow 第 21–59 课什么时候看？**
> 它们包含 GOT/PLT、格式化字符串、堆利用（`malloc`/`free`）、浏览器与 iOS 内核漏洞。建议你在完成 **Step 15** 后，尤其是选了 **5.4 二进制漏洞挖掘（Pwn）** 方向时，再回到 [LiveOverflow 第 21 课](./stage-03-re-mindset-and-tools/01-liveoverflow-binary-exploitation/21-a-simple-format-string-exploit-example-bin-0x11.md) 一路刷完！

---

## 三、阶段 5 六大细分方向：各自内部的推荐顺序（切忌 6 个一起开）

1. **🦠 5.1 恶意软件分析 & 脱壳**（[进入专题页](./stage-05-specializations/01-malware-analysis/README.md)）
   - 推荐顺序：`5.1.1 搭分析室 & IDA Free (2)` → `5.1.2 Patreon 体系课 (19)` → `5.1.3 Quick Tips 高频技巧 (7)` → `5.1.4 脱壳精选 (2)` → `5.1.5 REvil 完整拆解 (4)` → **按需检索刷库**：`OALabs 直播样本库 (76)` & `John Hammond 样本库 (45)`
2. **📱 5.2 多平台现代恶意样本**（[进入专题页](./stage-05-specializations/02-multiplatform-malware/README.md)）
   - 推荐顺序：`5.2.1 Linux BPFDoor (4)` → `5.2.2 Android Banker (6)` → `5.2.3 Frida 动态 Hook (1)`
3. **🧠 5.3 现代 C++ 逆向与符号执行**（[进入专题页](./stage-05-specializations/03-cpp-and-symbolic/README.md)）
   - 推荐顺序：`5.3.1 OST2 RE3011 C++ 逆向 (9)` → `5.3.2 OST2 RE3201 Z3/angr 符号执行 (22)`
4. **💥 5.4 二进制漏洞挖掘（Pwn）**（[进入专题页](./stage-05-specializations/04-binary-exploitation-pwn/README.md)）
   - 推荐顺序：`pwn.college Program Security (8)` + 搭配回刷 `LiveOverflow 第 21–59 课`
5. **🔌 5.5 硬件与嵌入式固件逆向**（[进入专题页](./stage-05-specializations/05-hardware-and-firmware/README.md)）
   - 推荐顺序：`5.5.1 Embedded & IoT (6)` → `5.5.2 Game Boy (8)` → `5.5.3 Game & Watch (5)` → *拓展*：`5.5.4 WannaCry (3)`
6. **🎮 5.6 Windows 底层与游戏逆向**（[进入专题页](./stage-05-specializations/06-windows-and-game-hacking/README.md)）
   - 推荐顺序：`5.6.1 Game Hacking 100 入门 (9)` → `5.6.2 Windows Internals 底层机制 (11)` → `5.6.3 引擎与封包逆向 (10)` → `5.6.4 模块加载与注入检测 (10)` → `5.6.5 Windows 漏洞与缓解机制 (11)`

---

## 四、Web / JavaScript 逆向支线顺序（学完阶段 0 即可随时切入）

> 进入总页：[补充支线：Web / JavaScript 逆向](./track-web-js-re/README.md)

| 步序 | 课程 | 标签 | 篇数 | 看完后去哪？ |
| :---: | :--- | :---: | :---: | :--- |
| **W1** | [JavaScript 核心基础（Bro Code JS）](./track-web-js-re/01-brocode-javascript/README.md) | `必修` | 16 | → **W2**（F12 抓包与断点） |
| **W2** | [Chrome DevTools (F12) 抓包与断点调试](./track-web-js-re/02-chrome-devtools-debugging/README.md) | `必修` | 2 | → **W3**（混淆 JS 实战） |
| **W3** | [混淆 JavaScript 样本拆解（LaurieWired）](./track-web-js-re/04-lauriewired-obfuscated-js/01-deciphering-obfuscated-javascript-malware.md) | `必修` | 1 | → **W4**（PicoCTF Web 练手） |
| **W4** | [Web 逆向与安全题解入门（PicoCTF Web）](./track-web-js-re/05-john-hammond-picoctf-web/README.md) | `必修` | 10 | → **W5**（PortSwigger） |
| **W5-A** | [PortSwigger：客户端与接口逆向 10 大专题](./track-web-js-re/03-portswigger-web-security/README.md#a-客户端与接口逆向必修10-课) | `必修` | 10 | 纯 JS/接口逆向到此即可实战；走 Web 安全继续 **W5-B** |
| **W5-B** | [PortSwigger：服务端 Web 渗透进阶 22 专题](./track-web-js-re/03-portswigger-web-security/README.md#b-服务端-web-渗透安全进阶22-课) | `进阶` | 22 | Web 安全工程师全栈进阶 |
