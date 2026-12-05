# 阶段 5：细分方向进阶（按兴趣 6 选 1）

> 📍 [返回首页](../README.md) ｜ [🧭 通关向导](../LEARNING-PATH.md) ｜ **建议周期**：第 9 个月以后 ｜ **共 6 大方向、278 篇**

> [!IMPORTANT]
> **选课原则**：打通阶段 0–4 后你的逆向基本功已经扎实。下面 6 个方向是**平行并列关系**，请按个人兴趣**挑 1 个方向深挖**，每个方向内部都已按由浅入深排好“看完再看”顺序，切忌 6 个方向同时开工！

## 六大方向总览（6 选 1）

| 专精方向 | 主讲/课程 | 规模 | 核心学习内容 | 直达第 1 课 |
| :--- | :---: | :---: | :--- | :---: |
| [5.1 恶意软件分析 & 脱壳](./01-malware-analysis/README.md) | OALabs + John Hammond | 7 门 / 155 篇 | Windows PE 脱壳、IDA/x64dbg、YARA 检测与真实样本拆解 | [🚀 第 1 课](./01-malware-analysis/01-oalabs-setup-and-ida/01-reverse-engineering-lab-setup.md) |
| [5.2 多平台现代恶意样本](./02-multiplatform-malware/README.md) | LaurieWired | 3 门 / 11 篇 | Linux ELF（BPFDoor）、Android APK/JADX 与 Frida 动态 Hook | [🚀 第 1 课](./02-multiplatform-malware/01-lauriewired-linux-malware/01-linux-backdoor-deep-dive-part-1.md) |
| [5.3 现代 C++ 逆向与符号执行](./03-cpp-and-symbolic/README.md) | OST2 RE3011 / RE3201 | 2 门 / 31 篇 | C++ 虚表/多继承/模板还原 + Z3/angr 自动化约束求解 | [🚀 第 1 课](./03-cpp-and-symbolic/01-ost2-re3011-cpp/01-re3011-00-01-about-the-class.md) |
| [5.4 二进制漏洞挖掘（Pwn）](./04-binary-exploitation-pwn/README.md) | pwn.college 2024 | 1 门 / 8 篇 | 内存破坏、ROP、动态分配器堆利用与安全缓解（搭配 LiveOverflow #21–#59） | [🚀 第 1 课](./04-binary-exploitation-pwn/01-pwncollege-program-security/01-video-program-security-memory-corruption-tips.md) |
| [5.5 硬件与嵌入式固件逆向](./05-hardware-and-firmware/README.md) | stacksmashing | 4 门 / 22 篇 | UART/SWD/Flash 固件提取、Game Boy/Game & Watch 架构与 WannaCry | [🚀 第 1 课](./05-hardware-and-firmware/01-stacksmashing-embedded-iot/01-iot-security-backdooring-a-smart-camera-by-creating-a-mali.md) |
| [5.6 Windows 底层与游戏逆向](./06-windows-and-game-hacking/README.md) | Guided Hacking | 5 门 / 51 篇 | 内存扫描入门 → Windows 内核机制 → 引擎逆向 → 模块加载与检测 | [🚀 第 1 课](./06-windows-and-game-hacking/01-gh-game-hacking-100/01-game-hacking-100-tutorial-series-introduction.md) |

---

## 各方向内部推荐先后一览

### [5.1 恶意软件分析 & 脱壳](./01-malware-analysis/README.md)（共 155 篇）

- **1. `5.1 必修` [5.1.1 安全分析实验室与 IDA Free 入门](./01-malware-analysis/01-oalabs-setup-and-ida/README.md)**（2 课）— 先搭隔离虚拟机并上手 IDA Free
- **2. `5.1 必修` [5.1.2 深度逆向、YARA 与脱壳体系（Patreon）](./01-malware-analysis/02-oalabs-patreon-unlocked/README.md)**（19 课）— 系统掌握 YARA、PEB、动态 API 与模拟执行
- **3. `5.1 必修` [5.1.3 高频脱壳与逆向技巧（Quick Tips）](./01-malware-analysis/04-oalabs-quick-tips/README.md)**（7 课）— 短平快的 x64dbg 与 IDA 实战诀窍
- **4. `5.1 必修` [5.1.4 脱壳精选单集（API 与进程注入断点）](./01-malware-analysis/06-oalabs-unpacking-highlights/README.md)**（2 课）— 单断点直击常见壳与内存注入
- **5. `5.1 必修` [5.1.5 REvil 勒索软件完整四步拆解](./01-malware-analysis/05-oalabs-revil-analysis/README.md)**（4 课）— 从脱壳到字符串解密的端到端实战
- **6. `5.1 实战库` [5.1.6 OALabs 真实样本分析库（76 集）](./01-malware-analysis/03-oalabs-open-analysis-live/README.md)**（76 课）— 按需检索与刷题的真实恶意家族大全
- **7. `5.1 实战库` [5.1.7 John Hammond 脚本与恶意样本库（45 集）](./01-malware-analysis/07-john-hammond-malware/README.md)**（45 课）— PowerShell / VBS / .NET / 钓鱼载体实战

### [5.2 多平台现代恶意样本](./02-multiplatform-malware/README.md)（共 11 篇）

- **1. `5.2 必修` [5.2.1 Linux 恶意样本拆解（BPFDoor 4 集）](./02-multiplatform-malware/01-lauriewired-linux-malware/README.md)**（4 课）— ELF 隐藏、BPF 过滤与 Ghidra 深度还原
- **2. `5.2 必修` [5.2.2 Android 恶意样本拆解（Banker 6 集）](./02-multiplatform-malware/02-lauriewired-android-malware/README.md)**（6 课）— APK/JADX/广播与无障碍服务分析
- **3. `5.2 必修` [5.2.3 Frida 动态 Hook 实战](./02-multiplatform-malware/03-lauriewired-frida-hooking/README.md)**（1 课）— 动态拦截 Java 方法与参数观测

### [5.3 现代 C++ 逆向与符号执行](./03-cpp-and-symbolic/README.md)（共 31 篇）

- **1. `5.3 必修` [5.3.1 现代 C++ 二进制逆向（OST2 RE3011）](./03-cpp-and-symbolic/01-ost2-re3011-cpp/README.md)**（9 课）— 对象布局、vtable 多继承与模板识别
- **2. `5.3 必修` [5.3.2 符号执行与自动化逆向（Z3 / angr）](./03-cpp-and-symbolic/02-ost2-re3201-symbolic/README.md)**（22 课）— 用 SAT/SMT 与符号执行自动解复杂约束

### [5.4 二进制漏洞挖掘（Pwn）](./04-binary-exploitation-pwn/README.md)（共 8 篇）

- **1. `5.4 必修` [5.4 二进制漏洞挖掘（pwn.college Program Security）](./04-binary-exploitation-pwn/01-pwncollege-program-security/README.md)**（8 课）— 内存安全、ROP、堆分配器与防御机制

### [5.5 硬件与嵌入式固件逆向](./05-hardware-and-firmware/README.md)（共 22 篇）

- **1. `5.5 必修` [5.5.1 嵌入式与 IoT 固件逆向（6 集）](./05-hardware-and-firmware/01-stacksmashing-embedded-iot/README.md)**（6 课）— 串口、Flash 提取与 Binwalk 固件解包
- **2. `5.5 必修` [5.5.2 Game Boy 底层 ROM 与硬件机制（8 集）](./05-hardware-and-firmware/02-stacksmashing-gameboy/README.md)**（8 课）— 经典架构内存映射与卡带保护分析
- **3. `5.5 必修` [5.5.3 Game & Watch 芯片固件提取（5 集）](./05-hardware-and-firmware/03-stacksmashing-gamewatch/README.md)**（5 课）— SWD 调试口、加密 Flash 与硬件实操
- **4. `5.5 拓展` [5.5.4 Ghidra 完整拆解 WannaCry（3 集）](./05-hardware-and-firmware/04-stacksmashing-wannacry/README.md)**（3 课）— 经典样本静态分析与 Kill-Switch 剖析

### [5.6 Windows 底层与游戏逆向](./06-windows-and-game-hacking/README.md)（共 51 篇）

- **1. `5.6 必修` [5.6.1 游戏内存分析入门（GH 100）](./06-windows-and-game-hacking/01-gh-game-hacking-100/README.md)**（9 课）— 内存扫描、数值类型与多级指针链
- **2. `5.6 必修` [5.6.2 Windows 系统底层机制（Windows Internals）](./06-windows-and-game-hacking/03-gh-windows-internals/README.md)**（11 课）— 进程/线程、虚存页表、PE 与调用约定
- **3. `5.6 必修` [5.6.3 引擎与网络封包逆向（GH RE）](./06-windows-and-game-hacking/02-gh-reverse-engineering/README.md)**（10 课）— IDA/ReClass/RTTI 与封包函数定位
- **4. `5.6 进阶` [5.6.4 Windows 模块加载、注入与检测机制](./06-windows-and-game-hacking/04-gh-dll-injection/README.md)**（10 课）— Loader/Manual Map/Hook 与 EDR/反作弊检测
- **5. `5.6 进阶` [5.6.5 Windows 二进制漏洞与缓解机制](./06-windows-and-game-hacking/05-gh-binary-exploit-dev/README.md)**（11 课）— SEH、DEP/ASLR/CFG 与内存安全防护
