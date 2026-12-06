# 用 Ghidra 逆向分析并给 Game Boy ROM 打补丁（How to Reverse Engineer & Patch a Game Boy ROM）

> 📍 **当前位置**：[首页](../../../README.md) › [🧭 通关向导](../../../LEARNING-PATH.md) › [阶段 5](../../README.md) › [方向目录](../README.md) › [5.5.2 Game Boy 底层 ROM 与硬件机制（8 集）](./README.md) › 第 3 / 8 课

> | 项目 | 内容 |
> | :--- | :--- |
> | **所属阶段** | [阶段 5：细分方向进阶（6 大方向全深度展开）](../../README.md) |
> | **所属课程** | [5.5.2 stacksmashing — Game Boy Hacking](./README.md)（第 3 / 8 课） |
> | **原视频直达** | [How to reverse engineer & patch a Game Boy ROM](https://www.youtube.com/watch?v=dQLp5i8oS3Y&list=PLniOzp3l9V82onKsktyyKlIenAAUj45Mk&index=3)（作者：stacksmashing） |
> | **时长 / 章节范围** | 12:35（涵盖 GhidraBoy 插件加载与内存 Bank 覆盖段、Sharp SM83 静态分析、原位指令/数据补丁以及 `ghidraninja/ghidra_scripts` 导出与校验和修复） |
> | **前置知识** | 第 1–2 课 Game Boy 内存映射、卡带头部校验和与自定义字符编码；熟悉 Ghidra 基础操作与 Python 字节处理 |
> | **资料溯源与严谨度标注** | 基于本集原视频元数据与对应核心逆向技术原理编写，原样本逐帧细节与偏移请对照原视频；GhidraBoy 覆盖段机制、Sharp SM83 指令编码及 ROM 头规范参照 Gekkio 公开资料与 Pan Docs（GBDev Wiki），文内教学 ROM 构建、补丁与 IPS 复现脚本均已在本地实测验证 |

---

## 本节学习目标

学完本课，你将能够：

1. 清晰解释 Game Boy 主芯片 **Sharp LR35902（SM83 内核）** 与标准 Z80 的关键差异，以及 **GhidraBoy** 扩展插件如何通过 **Memory Overlay（内存覆盖段）** 解决多 Bank ROM 静态反汇编难题。
2. 掌握在缺乏源码或标准 ASCII 字符串的复古固件中，结合 **自定义字符集搜索、指针表交叉引用（XREF）** 与开源符号项目（如 **`pret/pokered`**）快速定位目标函数与文本的方法。
3. 熟练运用 **NOP 填平法、条件跳转反转、等长原地覆写与 Code Cave 重定位** 等经典二进制打补丁手法，严守机器码**等长对齐原则**。
4. 理解为何 Ghidra 默认的 Binary Exporter 在多 Bank 覆盖段工程中容易导出残缺镜像，掌握借助自定义 Ghidra 导出脚本（对应原视频的 `export_gameboy_rom.py`）重打包并修复 **`0x014D` 头部校验和** 与 **`0x014E–0x014F` 全局校验和** 的完整流水线。
5. 亲手编写并运行本地 Python 教学实验，完成 32 KiB 教学 ROM 的反汇编验证、补丁修改与 **标准 IPS 差异补丁（Delta Patch）** 生成回放，并从蓝队固件安全视角审视“仅靠校验和无法防范二进制篡改”的本质缺陷。

---

## 核心英文术语对照表

| 英文术语 | 中文含义 | 本课核心理解 |
| :--- | :--- | :--- |
| **GhidraBoy** | Ghidra Game Boy 扩展插件 | 由硬件研究者 Gekkio 开发的 Ghidra 扩展，提供 Game Boy ROM 加载器、SM83 处理器定义、硬件寄存器标注与 ROM Bank 覆盖段映射 |
| **Sharp SM83 (LR35902)** | Game Boy CPU 指令集内核 | 融合 Intel 8080 与 Zilog Z80 特征的 8 位定制架构，删去了 Z80 的 `IX/IY` 索引与影子寄存器，新增了 `ldh`、`ld a, [hl+]` 等专用指令 |
| **Memory Overlay** | 内存覆盖段 | Ghidra 中允许多个逻辑内存块共享同一段虚拟地址区间（如多个 ROM Bank 共享 `0x4000–0x7FFF`）的核心建模机制 |
| **ROM Bank** | ROM 内存页（存储体） | 单个大小为 `16 KiB`（`0x4000` 字节）的只读分页单元；Bank 0 固定在 `0x0000–0x3FFF`，Bank 1..N 动态切换映射至 `0x4000–0x7FFF` |
| **XREF (Cross-Reference)** | 交叉引用 | 反汇编器追踪“哪条指令调用了该函数或引用了该数据地址”的关联索引，是从字符串/数据反推控制流的核心桥梁 |
| **Symbol File (`.sym`)** | 符号映射文件 | 记录 `Bank:Address -> SymbolName` 对应关系的纯文本表（如社区逆向项目 `pret/pokered` 生成），导入 Ghidra 后可极大提升可读性 |
| **Binary Patching** | 二进制打补丁 | 在不拥有源码重新编译的情况下，直接修改目标二进制文件中的机器码字节或常量数据以改变程序行为 |
| **NOP Sled / NOP Patching** | 空操作填平补丁 | 将条件跳转指令的机器码原地替换为等长的 `0x00`（`nop`）字节，使控制流顺滑直通（Fall-through）到下一条指令 |
| **Code Cave / Repointing** | 代码空洞与指针重定位 | 当新补丁代码或文本超过原槽位长度时，将其写入 ROM 末尾空白 `0xFF` 区域，再修改原位置的跳转目标或数据指针指向新区域 |
| **Global Checksum** | ROM 全局校验和 | 位于卡带头部 `0x014E–0x014F` 的 **16 位大端序**累加和（覆盖除自身 2 字节外的全 ROM），DMG Boot ROM 不检查但部分模拟器与烧录工具会核验 |
| **IPS (International Patching System)** | 国际通用二进制差异补丁格式 | 仅封装“偏移 + 长度 + 修改后字节”的轻量补丁格式（以 `PATCH` 开头、`EOF` 结尾），是 ROM 汉化与改版社区合法合规分发补丁的标准 |
| **Code Signing** | 代码签名 | 现代固件防篡改的核心防御机制，使用非对称密码学私钥对固件哈希签名，使任何未经授权的二进制补丁均无法通过启动验签 |

---

## 一、为什么普通反编译工具读不懂 Game Boy ROM？：SM83 架构与 GhidraBoy 原理

前两课我们分别站在**卡带启动总线（第 1 课）**和**外部 SRAM 存档文件（第 2 课）**两个视角观察了 Game Boy。到了本课，stacksmashing 正式把镜头对准最硬核的对象——**卡带内部存放可执行机器码的 `.gb` ROM 文件**，带我们走完 **“导入 Ghidra → 静态定位逻辑 → 原位打补丁 → 导出可运行 ROM”** 的全链路。

如果一个初学者直接把一张 1 MiB 的《宝可梦红》`.gb` 文件拖进裸装的 Ghidra，立刻会撞上三堵高墙：

1. **指令集不匹配（SM83 ≠ 标准 Z80）**：
   虽然 Game Boy 处理器（Sharp LR35902）常被口头称为“魔改 Z80”，但硬件研究者 **Gekkio**（原视频特别推荐了他在 **Disobey 2018** 会议上的专题演讲；视频简介勘误区也专门纠正会议名是 *DISOBEY* 而非 *Obey*）通过芯片逆向证实其内部 CPU 核心准确型号为 **Sharp SM83**。它与标准 Z80 存在诸多关键机器码分歧：
   - 删去了 Z80 的 `IX` / `IY` 变址寄存器、备用影子寄存器组以及独立的 `IN`/`OUT` 端口 I/O 指令（Game Boy 外设全部采用内存映射 I/O）；
   - 重用了多个空出的操作码字节来提供高频指令，例如 `0xE0 n8`（`ldh [$FF00+n8], a`，高速访问硬件寄存器）、`0xEA lo hi`（`ld [a16], a`）、`0x2A`（`ld a, [hl+]`，读后自动递增 `HL` 指针）。若强行用标准 Z80 反汇编器解析，会产生成片错乱的无效指令。
2. **缺少硬件内存映射与中断向量标注**：
   `.gb` 文件不像 Linux ELF 或 Windows PE 那样带有节头表（Section Header）和导入表，它是一份彻底裸露的原始二进制镜像（Raw Firmware Blob）。如果没有专门加载器，Ghidra 根本不知道 `0x0040` 是 VBlank 中断入口、`0x0100` 是程序起点、`0xFF40` 是 LCD 控制寄存器（`LCDC`），也不知道 `0xC000–0xDFFF` 对应主机内部 WRAM。
3. **最棘手的难题：64 个 ROM Bank 重叠在同一段地址窗口！**
   一张 1 MiB 的 Game Boy 卡带包含 **64 个 `16 KiB`（`0x4000` 字节）的 ROM Bank**。正如第 2 课学过的内存地图所示，CPU 地址空间中只有 `0x0000–0x3FFF` 固定映射 Bank 0，而剩下的 **Bank 1 到 Bank 63 全都共用同一个 `0x4000–0x7FFF` 窗口**（由卡带上的 MBC 芯片根据运行时写 `0x2000–0x3FFF` 的值动态切换）：

```text
物理 .gb 文件线性布局 (例：1 MiB = 64 × 16 KiB)           GhidraBoy 中的虚拟内存与覆盖段视图
=================================================         ================================================
文件偏移 0x000000 .. 0x003FFF  [ROM Bank 00]  ----------> 0x0000 - 0x3FFF : rom0   (固定基础段)
文件偏移 0x004000 .. 0x007FFF  [ROM Bank 01]  ---+        0x4000 - 0x7FFF : rom1   (Overlay 覆盖段 1)
文件偏移 0x008000 .. 0x00BFFF  [ROM Bank 02]  ---+------> 0x4000 - 0x7FFF : rom2   (Overlay 覆盖段 2)
  ...                                            |          ...
文件偏移 0x0FC000 .. 0x0FFFFF  [ROM Bank 63]  ---+        0x4000 - 0x7FFF : rom63  (Overlay 覆盖段 63)
                                                          ------------------------------------------------
注：Bank N (N >= 1) 与物理文件偏移的换算公式：              0x8000 - 0x9FFF : VRAM   (未初始化显存段)
  FileOffset = N * 0x4000 + (CPUAddr - 0x4000)            0xA000 - 0xBFFF : ExtRAM (外部卡带 SRAM 窗口)
  Bank       = FileOffset // 0x4000                       0xC000 - 0xDFFF : WRAM   (主机工作内存段)
                                                          0xFF00 - 0xFF7F : IO     (硬件寄存器符号区)
```

为了彻底解决上述三座大山，本课视频使用的核心武器正是 Gekkio 开源的 **GhidraBoy**（`https://github.com/Gekkio/GhidraBoy/`）。安装该插件后，导入 `.gb` 文件时选择 **Game Boy Loader**，它会自动完成：
- 加载精确的 **SM83** 反汇编与反编译（P-Code / SLEIGH）规范；
- 解析 `0x0100–0x014F` 卡带头，自动切分出 `rom0` 及所有 `rom1..romN` 的 **Ghidra Memory Overlay（内存覆盖段）**；
- 创建 VRAM/WRAM/HRAM 与硬件寄存器符号，并标记 `0x0040`（VBlank）、`0x0048`（LCD STAT）、`0x0050`（Timer）、`0x0058`（Serial）、`0x0060`（Joypad）五大硬件中断入口及 `0x0100` 启动入口。

整个 Game Boy ROM 逆向与打补丁的工程流水线可以用下图全景概括：

```mermaid
flowchart LR
    ROM["原始 Game Boy ROM (.gb)"] --> LOAD["Ghidra + GhidraBoy 加载器"]
    LOAD --> MAP["自动建立 rom0 与 rom1..N 覆盖段及 I/O 标注"]
    MAP --> LOC["静态定位目标：自定义编码搜索 / XREF / pokered 符号参考"]
    LOC --> PATCH["原位二进制补丁：NOP 填平 / 条件反转 / 等长文本改写"]
    PATCH --> EXP["运行 export_gameboy_rom.py 按 Bank 顺序导出"]
    EXP --> CHK["重算 0x014D 头部校验和与 0x014E-0x014F 全局校验和"]
    CHK --> DIST["生成标准 IPS 差异补丁并在模拟器验证"]
```

---

## 二、静态定位目标：自定义编码搜索、交叉引用与符号库（`pret/pokered`）

把 ROM 成功导入 Ghidra 之后，面对动辄上百万字节、毫无函数名的裸机器码，逆向工程师怎么精准找到自己想修改的那一行逻辑或对话文本？实战中通常组合使用三把“定位钥匙”。

### 2.1 避开 ASCII 盲区：用自定义编码字节序列搜索

假设你想找到《宝可梦红》里某句经典 NPC 台词或系统提示。如果你在 Ghidra 中打开 `Search -> For Strings...` 勾选标准 ASCII，你会惊讶地发现几乎搜不到任何游戏内对话！

原因正是我们在第 2 课亲手验证过的：**第一世代宝可梦采用自定义字库编码**（`'A' = 0x80`、`空格 = 0x7F`、字符串结束符 `= 0x50`）。因此，在 Ghidra 中应当使用 **`Search -> Memory...`（Hex 十六进制字节模式搜索）**：
- 例如要查找自定义编码的字符串 `"LOCKED"`，需先将其转换为十六进制字节序列 `8B 8E 82 8A 84 83 50`，再在 Ghidra 内存搜索框中勾选 **Hex** 进行全 Bank 扫描；
- 找到字符串首地址后，再查看该地址右侧的 **XREF（交叉引用）**，即可顺藤摸瓜定位到加载并打印该文本的指令，或者存放该文本指针的指针表。

### 2.2 善用社区开源反汇编符号（`pret/pokered`）

原视频简介特意列出了著名的社区逆向工程项目 **`pret/pokered`**（`https://github.com/pret/pokered`）。逆向高手从不拒绝站在巨人的肩膀上：对于《宝可梦红》这类已被社区完成近乎 100% 字节级精确反汇编（Matching Disassembly）的经典 ROM，开发者编译源码时会顺带生成 **`.sym` 符号表文件**（每行格式如 `01:4567 MyFunctionName`）。

将其通过简单的 Ghidra Python 脚本批量导入（`createLabel`）后，原本冷冰冰的 `FUN_rom1_4567` 瞬间变成语义清晰的真实函数名与 WRAM 变量名，把数周的摸黑探索压缩到几分钟之内。

> [!TIP]
> **逆向视角衔接：覆盖段（Overlay）中的跨 Bank 交叉引用盲区**
> 即使装上了 GhidraBoy，静态分析多 Bank 固件时仍有一个必须由人脑介入的盲点：当 Bank 0 里的代码调用 `call 0x4567` 时，静态分析器很难自动知道此时卡带 MBC 切换寄存器到底选中了 `rom1` 还是 `rom31`（十进制 Bank 编号，对应 `0x1F`）！
> 实战中识别跨 Bank 调用的标准套路是：**紧盯目标调用前几条向 `0x2000–0x3FFF` 写入 Bank 编号的指令**（例如 `ld a, 0x05; ld [$2000], a; call $4567`），或者寻找游戏封装好的全局蹦床函数（Bankswitch Trampoline / `FarCall`），由此确定目标位于 `rom5::0x4567`，再在 Ghidra 中手动修正引用目标（`References -> Add/Edit`）。同样的技巧在分析 8051 键盘固件、老式车载 ECU 与分页 ARM Bootloader 时完全通用！

---

## 三、Sharp SM83 指令编码与三大经典二进制补丁手法

确定要修改的指令地址后，下一步就是 **Binary Patching（二进制打补丁）**。在 Ghidra 中，既可以在反汇编列表按 `Ctrl+Shift+G`（`Patch Instruction`）直接输入新汇编，也可以在底部打开 `Window -> Bytes`（点击右上角铅笔图标开启编辑模式）直接改写机器码十六进制字节。

为了做到胸有成竹、绝不盲改，我们先牢记这组最常出现在条件判断与打补丁场景中的 **Sharp SM83 核心指令机器码表**（均采用小端序存放 16 位地址）：

| 汇编指令 | 机器码（HEX） | 字节长度 | 功能说明与补丁用途 |
| :--- | :--- | :---: | :--- |
| `nop` | `00` | 1 B | 空操作，什么都不做，是填平多余字节的万能砖块 |
| `xor a` | `AF` | 1 B | 快速将累加器 `A` 清零（等效 `ld a, 0` 但更短更快） |
| `ld a, n8` | `3E n8` | 2 B | 将 8 位立即数加载到 `A`（常用于强行固定返回值/状态码） |
| `cp n8` | `FE n8` | 2 B | 比较 `A` 与 `n8`：若 `A == n8` 置位 `Z=1`；若 `A < n8` 置位 `C=1` |
| `jr e8` | `18 e8` | 2 B | 无条件相对跳转（`e8` 为有符号 8 位偏移，从**下条指令地址**起算） |
| `jr nz, e8` / `jr z, e8` | `20 e8` / `28 e8` | 2 B | 零标志 `Z=0` / `Z=1` 时相对跳转；二者互换即可**反转分支条件** |
| `jr nc, e8` / `jr c, e8` | `30 e8` / `38 e8` | 2 B | 进位标志 `C=0` / `C=1` 时相对跳转；常对应无符号 `>=` 与 `<` 判定 |
| `jp a16` | `C3 lo hi` | 3 B | 无条件绝对跳转至 16 位地址（常用于跳入 Bank 末尾的 Code Cave） |
| `ld a, [a16]` / `ld [a16], a` | `FA lo hi` / `EA lo hi` | 3 B | 直接读写指定 16 位内存地址（如 WRAM 全局状态变量） |
| `halt` | `76` | 1 B | 暂停 CPU 直至下一个中断到来 |

### 3.1 不可违背的铁律：等长对齐原则（Strict Length Preservation）

对已编译的 ROM / 固件打原位补丁时，**绝对不能像编辑文本那样“插入”或“删除”字节！**
因为机器码里的所有绝对跳转 `jp 0x015E`、函数调用 `call`、指针表以及相对偏移 `jr +7`，全都是基于原始字节布局硬编码好的。哪怕你只多塞进 1 个字节，后面所有代码与数据都会整体后移 1 字节，程序一运行就会跳进指令中间直接跑飞崩溃。

围绕这条铁律，逆向工程沉淀出三大最经典的打补丁手法：

1. **NOP 填平法（NOP Patching）**：
   假设地址 `0x0155` 处有一条 2 字节的条件跳转指令 `38 07`（`jr c, +7`），原本用于“金币不足时跳去失败分支”。只要把这两个字节原地改写成 `00 00`（两条 `nop`），总长度依然精确维持 2 字节，CPU 执行到此处什么也不跳，直接顺滑落入紧随其后的成功分支！
2. **条件反转 / 立即数修改（Branch Inversion & Constant Patch）**：
   - 仅改 1 个操作码字节：把 `38 07`（`jr c`）改成 `30 07`（`jr nc`），或把 `20 XX`（`jr nz`）改成 `28 XX`（`jr z`），甚至直接改成 `18 XX`（无条件跳转 `jr`）；
   - 修改阈值常量：把 `FE 64`（`cp 100`，要求满 100 枚金币）改成 `FE 00`（`cp 0`），因为任何无符号 8 位数都不可能小于 `0`，进位标志 `C` 永远为 `0`。
3. **等长数据覆盖 vs. Code Cave（空洞重定位）**：
   - 修改文本或数值表时，只要新内容字节数 $\le$ 原内容（如 6 字母 `"LOCKED"` 改为 `"OPENED"`，尾部保留 `0x50` 终止符；若新词更短，多余字节补 `0x50` 或空格 `0x7F`），就可以直接原地覆写；
   - 如果想塞入一段更长的自定义汇编或长文本怎么办？在同一个 ROM Bank 末尾往往存在大量未使用的 `0xFF` 或 `0x00` 空白填充区（称为 **Code Cave / 自由空间**）。标准做法是在原位置写入一条 3 字节的 `jp <cave_addr>`（或 `call <cave_addr>`），把原本被覆盖的指令连同新增逻辑一起放到空白区执行完毕后，再 `jp` 或 `ret` 返回原处！

> [!WARNING]
> **常见坑点与避坑指南（打补丁必读！）**
> 1. **漏填半条指令引发灾难**：把 2 字节的 `38 07`（`jr c, +7`）误只把首字节 `38` 改成 `00`（`nop`），而忘了把第二个字节 `07` 也改成 `00`！残留的 `07` 在 SM83 里会被 CPU 解码成 `rlca`（累加器循环左移一位），悄无声息地破坏寄存器状态甚至吞掉后续指令字节。**每改完一处补丁，务必核对前后指令的起始地址是否丝毫未变！**
> 2. **Ghidra 默认 Binary 导出会毁掉多 Bank ROM**：千万不要在用 GhidraBoy 分析完大型多 Bank ROM 后，直接点击菜单 `File -> Export Program -> Format: Binary`！Ghidra 的通用 Binary 导出器并不理解 Game Boy 的多 Bank 覆盖段（Overlay）打包规则，极易丢失切换 Bank、把未初始化的 VRAM/WRAM 段也强行填零导出，或者导致文件偏移彻底错乱，生成的 `.gb` 文件根本无法启动。这也是 stacksmashing 专门编写导出脚本的直接原因！

---

## 四、绕开 Ghidra 导出陷阱：`export_gameboy_rom.py` 原理与本地可复现实验

### 4.1 拆解 `ghidraninja/ghidra_scripts` 中导出脚本的核心思路

原视频简介中给出了作者开源的脚本仓库 [`ghidraninja/ghidra_scripts`](https://github.com/ghidraninja/ghidra_scripts)，其中专门配合 GhidraBoy 使用的脚本叫 **`export_gameboy_rom.py`**。它的工作逻辑其实非常优雅、直击要害：

与其依赖 Ghidra 通用导出器瞎猜内存布局，不如通过 Ghidra 内置的 Python（Jython）Scripting API，**只挑出真正属于卡带 ROM 的已初始化内存块（`rom0`, `rom1`, ..., `romN`），按 Bank 序号依次读取修改后的原始字节，拼成一份连续完整的 `.gb` 文件**，并在写盘前顺手把头部校验和与全局校验和重新算好！

下面是一段结构清晰、可直接放进 Ghidra Script Manager 参考学习的**教学版 GhidraBoy ROM 导出脚本框架**（注意：该脚本依赖 Ghidra 运行时注入的 `currentProgram` 对象，需在 Ghidra 内部执行）：

```python
# -*- coding: utf-8 -*-
# Ghidra Script Manager 脚本示例（Jython 2.7 / GhidraBoy 导出参考实现）
# @category GameBoy
# @description 按 Bank 顺序导出 GhidraBoy 修改后的 ROM 块并自动修正 0x014D / 0x014E-0x014F 校验和

import jarray
import re
import struct

def export_patched_gb_rom():
    memory = currentProgram.getMemory()
    rom_blocks = []

    # 1. 遍历所有内存块，筛选出 GhidraBoy 创建的十进制命名 ROM 块（rom0 / rom1 / ... / rom63）
    #    注：若所用的加载器版本采用十六进制命名（如 rom00..rom3f），可将正则改为 r"^rom([0-9a-f]+)$" 并用 int(..., 16) 解析
    for block in memory.getBlocks():
        name = block.getName()
        match = re.match(r"^rom(\d+)$", name, re.IGNORECASE)
        if match and block.isInitialized():
            bank_index = int(match.group(1))
            rom_blocks.append((bank_index, block))

    # 2. 按 Bank 序号严格升序排列（Bank 0 -> Bank 1 -> ... -> Bank N）
    rom_blocks.sort(key=lambda item: item[0])
    if not rom_blocks:
        printerr(u"未找到 rom0..romN 内存块，请确认已使用 GhidraBoy 加载器导入 ROM！")
        return

    # 3. 逐块提取已修改字节并拼接为连续 ROM 缓冲
    full_rom = bytearray()
    for bank_index, block in rom_blocks:
        size = int(block.getSize())
        # Ghidra 的 Jython 环境中，MemoryBlock.getBytes(Address, byte[]) 需要传入 Java 原生 byte[]
        buf = jarray.zeros(size, "b")
        # getBytes 会把当前 Ghidra 数据库中最新（含补丁修改）的字节写回 buf
        block.getBytes(block.getStart(), buf)
        # Java byte[] 为有符号字节（-128..127），必须逐字节按位与 0xFF 转为无符号值再写入 Python bytearray
        full_rom.extend(b & 0xFF for b in buf)
        println(u"已收集 Bank {:02d} ({} 字节)".format(bank_index, size))

    # 4. 重算并回填 0x014D 头部校验和（覆盖 0x0134..0x014C）
    hdr_chk = 0
    for b in full_rom[0x0134:0x014D]:
        hdr_chk = (hdr_chk - b - 1) & 0xFF
    full_rom[0x014D] = hdr_chk

    # 5. 重算并回填 0x014E..0x014F 全局校验和（16 位大端序，不含自身 2 字节）
    global_chk = (sum(full_rom[:0x014E]) + sum(full_rom[0x0150:])) & 0xFFFF
    full_rom[0x014E:0x0150] = struct.pack(">H", global_chk)

    # 6. 弹窗询问输出路径并写入磁盘（Jython 2.7 下用 bytes(full_rom) 转为字节串，避免直接写 bytearray 触发 TypeError）
    out_file = askFile(u"保存修补后的 Game Boy ROM (.gb)", u"保存")
    with open(out_file.getAbsolutePath(), "wb") as f:
        f.write(bytes(full_rom))
    println(u"导出成功！Header Checksum=0x{:02X}, Global Checksum=0x{:04X}".format(hdr_chk, global_chk))

export_patched_gb_rom()
```

### 4.2 零依赖本地实战：构造教学 `.gb` ROM、打补丁、校验和修复与 IPS 回放

为了让你即使手头没有安装 Ghidra 或任何版权游戏 ROM，也能把本课全部底层细节亲手跑通，我们编写了下面这份完全自包含的本地 Python 实验 `gb_rom_patch_lab.py`。它将会：
1. 严格按照 Pan Docs 规范合成一份合法的 **32 KiB（`0x8000` 字节）教学 Game Boy ROM**，在 `0x0150` 放入真实的 **Sharp SM83 机器码**（判定 WRAM `0xC000` 金币数是否 $\ge 100$），在 `0x0200` 放入 Gen 1 编码文本 `"LOCKED"`；
2. 用内置的极简 SM83 解释器运行补丁前后的机器码，直观对比控制流变化；
3. 对 `0x0155` 的 `jr c, +7`（`38 07`）实施 **NOP 填平补丁**（`00 00`），同时将 `0x0200` 等长改写为 `"OPENED"`，并自动重算两项校验和；
4. 自动生成标准 **IPS 差异补丁（仅 31 字节！）** 并回放验证 SHA-256 完全一致。

将以下代码保存为 `gb_rom_patch_lab.py` 并直接用 `python3 gb_rom_patch_lab.py` 运行：

```python
import hashlib
import struct

# Gen 1 风格自定义字符编码表（衔接第 2 课）
GEN1_ENCODE = {chr(ord("A") + i): 0x80 + i for i in range(26)}
GEN1_ENCODE[" "] = 0x7F
GEN1_DECODE = {v: k for k, v in GEN1_ENCODE.items()}


def encode_gen1(text: str) -> bytes:
    """将大写英文字符串编码为 Gen 1 自定义字节流，以 0x50 结尾。"""
    return bytes([GEN1_ENCODE[ch] for ch in text] + [0x50])


def decode_gen1(buf: bytes) -> str:
    """解码以 0x50 结束的 Gen 1 自定义字节流。"""
    out = []
    for b in buf:
        if b == 0x50:
            break
        out.append(GEN1_DECODE.get(b, "?"))
    return "".join(out)


def calc_header_checksum(rom: bytes) -> int:
    """Pan Docs 标准 0x014D 头部校验和：覆盖 0x0134..0x014C 共 25 字节。"""
    x = 0
    for b in rom[0x0134:0x014D]:
        x = (x - b - 1) & 0xFF
    return x


def calc_global_checksum(rom: bytes) -> int:
    """Pan Docs 标准 0x014E..0x014F 全局校验和：除自身 2 字节外全 ROM 无符号 16 位累加。"""
    total = sum(rom[:0x014E]) + sum(rom[0x0150:])
    return total & 0xFFFF


def fix_rom_checksums(rom: bytearray) -> None:
    """原地重算并回填 Game Boy 卡带头部校验和与全局校验和。"""
    rom[0x014D] = calc_header_checksum(rom)
    gsum = calc_global_checksum(rom)
    rom[0x014E:0x0150] = struct.pack(">H", gsum)  # 注意：全局校验和为大端序！


def build_teaching_rom() -> bytearray:
    """构造一个结构合法的 32 KiB (0x8000 B) 教学用 Game Boy ROM。"""
    rom = bytearray([0xFF] * 0x8000)  # 未用 ROM 区域按硬件惯例填充 0xFF

    # 1. 卡带入口点 0x0100: nop; jp 0x0150
    rom[0x0100:0x0104] = bytes([0x00, 0xC3, 0x50, 0x01])

    # 2. 0x0104..0x0133 保留为教学占位（真机启动由 Boot ROM 校验公式核对）
    rom[0x0104:0x0134] = bytes(48)

    # 3. 头部元数据 0x0134..0x014C
    rom[0x0134:0x014D] = bytes(25)
    title = b"PATCHLAB"
    rom[0x0134 : 0x0134 + len(title)] = title
    rom[0x0147] = 0x00  # Cartridge Type: ROM ONLY (无 MBC)
    rom[0x0148] = 0x00  # ROM Size: 32 KiB (2 Banks)
    rom[0x0149] = 0x00  # RAM Size: None

    # 4. 主逻辑机器码（Sharp SM83 汇编，起始地址 0x0150）：
    #    功能：检查 WRAM[0xC000] 的金币数是否 >= 100 (0x64)
    #          达标则向 WRAM[0xC001] 写入 1，否则写入 0
    code = bytes([
        0xFA, 0x00, 0xC0,  # 0x0150: ld a, [$C000]  ; 读取金币数
        0xFE, 0x64,        # 0x0153: cp $64         ; 与 100 比较（A < 100 则 Carry=1）
        0x38, 0x07,        # 0x0155: jr c, +7       ; 若 Carry=1 跳至 0x015E（失败分支）
        0x3E, 0x01,        # 0x0157: ld a, $01      ; 状态 = 1 (已解锁)
        0xEA, 0x01, 0xC0,  # 0x0159: ld [$C001], a  ; 写入结果标志
        0x18, 0x05,        # 0x015C: jr +5          ; 跳至 0x0163 (halt)
        0xAF,              # 0x015E: xor a          ; 状态 = 0 (未解锁)
        0xEA, 0x01, 0xC0,  # 0x015F: ld [$C001], a  ; 写入结果标志
        0x00,              # 0x0162: nop            ; 对齐占位
        0x76,              # 0x0163: halt           ; 停机结束
    ])
    rom[0x0150 : 0x0150 + len(code)] = code

    # 5. 数据区 0x0200：存放 Gen 1 编码的界面提示文本
    msg = encode_gen1("LOCKED")
    rom[0x0200 : 0x0200 + len(msg)] = msg

    fix_rom_checksums(rom)
    return rom


def run_mini_sm83(rom: bytes, initial_coins: int) -> dict:
    """极简 Sharp SM83 解释器，仅执行本教学 ROM 用到的核心指令集。"""
    wram = bytearray(0x2000)  # 0xC000..0xDFFF
    wram[0x0000] = initial_coins & 0xFF
    pc = 0x0100
    a = 0
    flag_c = False
    flag_z = False
    trace = []

    for _ in range(32):
        op = rom[pc]
        if op == 0x00:  # nop
            trace.append(f"0x{pc:04X}: nop")
            pc += 1
        elif op == 0xC3:  # jp a16
            target = struct.unpack_from("<H", rom, pc + 1)[0]
            trace.append(f"0x{pc:04X}: jp 0x{target:04X}")
            pc = target
        elif op == 0xFA:  # ld a, [a16]
            addr = struct.unpack_from("<H", rom, pc + 1)[0]
            a = wram[addr - 0xC000]
            trace.append(f"0x{pc:04X}: ld a, [0x{addr:04X}]  -> A=0x{a:02X} ({a})")
            pc += 3
        elif op == 0xFE:  # cp n8
            imm = rom[pc + 1]
            flag_z = (a == imm)
            flag_c = (a < imm)
            trace.append(f"0x{pc:04X}: cp 0x{imm:02X}         -> Z={int(flag_z)}, C={int(flag_c)}")
            pc += 2
        elif op == 0x38:  # jr c, e8
            rel = struct.unpack_from("<b", rom, pc + 1)[0]
            next_pc = pc + 2
            taken = flag_c
            dest = next_pc + rel if taken else next_pc
            trace.append(f"0x{pc:04X}: jr c, {rel:+d}        -> {'跳转' if taken else '直通'} 0x{dest:04X}")
            pc = dest
        elif op == 0x18:  # jr e8
            rel = struct.unpack_from("<b", rom, pc + 1)[0]
            dest = pc + 2 + rel
            trace.append(f"0x{pc:04X}: jr {rel:+d}           -> 跳转 0x{dest:04X}")
            pc = dest
        elif op == 0x3E:  # ld a, n8
            a = rom[pc + 1]
            trace.append(f"0x{pc:04X}: ld a, 0x{a:02X}")
            pc += 2
        elif op == 0xAF:  # xor a
            a = 0
            flag_z, flag_c = True, False
            trace.append(f"0x{pc:04X}: xor a           -> A=0x00")
            pc += 1
        elif op == 0xEA:  # ld [a16], a
            addr = struct.unpack_from("<H", rom, pc + 1)[0]
            wram[addr - 0xC000] = a
            trace.append(f"0x{pc:04X}: ld [0x{addr:04X}], a  -> 写入 0x{a:02X}")
            pc += 3
        elif op == 0x76:  # halt
            trace.append(f"0x{pc:04X}: halt")
            break
        else:
            raise ValueError(f"未实现操作码 0x{op:02X} @ 0x{pc:04X}")

    return {"status": wram[0x0001], "trace": trace}


def create_ips_patch(orig: bytes, patched: bytes) -> bytes:
    """生成标准 IPS 差异补丁（仅记录发生变化的字节块，不包含完整原 ROM）。"""
    assert len(orig) == len(patched)
    out = bytearray(b"PATCH")
    i = 0
    n = len(orig)
    while i < n:
        if orig[i] != patched[i]:
            start = i
            while i < n and orig[i] != patched[i] and (i - start) < 0xFFFF:
                i += 1
            chunk = patched[start:i]
            # IPS 记录格式：3 字节大端偏移 + 2 字节大端长度 + 补丁字节
            out += start.to_bytes(3, "big") + len(chunk).to_bytes(2, "big") + chunk
        else:
            i += 1
    out += b"EOF"
    return bytes(out)


def apply_ips_patch(orig: bytes, ips: bytes) -> bytes:
    """将标准 IPS 补丁应用到原始 ROM 镜像。"""
    assert ips[:5] == b"PATCH"
    buf = bytearray(orig)
    pos = 5
    while ips[pos : pos + 3] != b"EOF":
        offset = int.from_bytes(ips[pos : pos + 3], "big")
        size = int.from_bytes(ips[pos + 3 : pos + 5], "big")
        pos += 5
        buf[offset : offset + size] = ips[pos : pos + size]
        pos += size
    return bytes(buf)


if __name__ == "__main__":
    orig_rom = build_teaching_rom()
    print(f"[原 ROM] 头部校验和 0x014D = 0x{orig_rom[0x014D]:02X}, 全局校验和 = 0x{orig_rom[0x014E]:02X}{orig_rom[0x014F]:02X}")
    print(f"[原 ROM] 0x0200 文本搜索命中：{decode_gen1(orig_rom[0x0200:0x0210])!r}")

    res_before = run_mini_sm83(orig_rom, initial_coins=20)
    print(f"\n=== 补丁前运行 (Coins=20) -> status={res_before['status']} ===")
    for line in res_before["trace"]:
        print("  ", line)

    # 施加两处经典补丁：
    # 1) NOP 填平法：将 0x0155 的 `jr c, +7` (38 07) 原地替换为 `nop; nop` (00 00)
    # 2) 等长数据补丁：将 0x0200 的 "LOCKED" 原地改写为 "OPENED"（保持长度一致，不越界！）
    patched_rom = bytearray(orig_rom)
    patched_rom[0x0155:0x0157] = bytes([0x00, 0x00])
    patched_rom[0x0200:0x0207] = encode_gen1("OPENED")
    fix_rom_checksums(patched_rom)

    print(f"\n[新 ROM] 头部校验和 0x014D = 0x{patched_rom[0x014D]:02X}, 全局校验和 = 0x{patched_rom[0x014E]:02X}{patched_rom[0x014F]:02X}")
    print(f"[新 ROM] 0x0200 文本已修改为：{decode_gen1(patched_rom[0x0200:0x0210])!r}")

    res_after = run_mini_sm83(patched_rom, initial_coins=20)
    print(f"\n=== 补丁后运行 (Coins=20) -> status={res_after['status']} ===")
    for line in res_after["trace"]:
        print("  ", line)

    # 生成并回放 IPS 差异补丁
    ips_bytes = create_ips_patch(bytes(orig_rom), bytes(patched_rom))
    rebuilt = apply_ips_patch(bytes(orig_rom), ips_bytes)
    assert rebuilt == bytes(patched_rom)
    print(f"\n[IPS 补丁] 体积仅 {len(ips_bytes)} 字节（原 ROM 为 {len(orig_rom)} 字节）")
    print(f"[IPS 补丁] 原始字节 HEX：{ips_bytes.hex(' ').upper()}")
    print(f"[校验一致] 回放 SHA-256 = {hashlib.sha256(rebuilt).hexdigest()[:16]}...")
```

实测运行输出如下：

```text
[原 ROM] 头部校验和 0x014D = 0xA8, 全局校验和 = 0x2514
[原 ROM] 0x0200 文本搜索命中：'LOCKED'

=== 补丁前运行 (Coins=20) -> status=0 ===
   0x0100: nop
   0x0101: jp 0x0150
   0x0150: ld a, [0xC000]  -> A=0x14 (20)
   0x0153: cp 0x64         -> Z=0, C=1
   0x0155: jr c, +7        -> 跳转 0x015E
   0x015E: xor a           -> A=0x00
   0x015F: ld [0xC001], a  -> 写入 0x00
   0x0162: nop
   0x0163: halt

[新 ROM] 头部校验和 0x014D = 0xA8, 全局校验和 = 0x24DE
[新 ROM] 0x0200 文本已修改为：'OPENED'

=== 补丁后运行 (Coins=20) -> status=1 ===
   0x0100: nop
   0x0101: jp 0x0150
   0x0150: ld a, [0xC000]  -> A=0x14 (20)
   0x0153: cp 0x64         -> Z=0, C=1
   0x0155: nop
   0x0156: nop
   0x0157: ld a, 0x01
   0x0159: ld [0xC001], a  -> 写入 0x01
   0x015C: jr +5           -> 跳转 0x0163
   0x0163: halt

[IPS 补丁] 体积仅 31 字节（原 ROM 为 32768 字节）
[IPS 补丁] 原始字节 HEX：50 41 54 43 48 00 01 4E 00 02 24 DE 00 01 55 00 02 00 00 00 02 00 00 04 8E 8F 84 8D 45 4F 46
[校验一致] 回放 SHA-256 = f3444ebd139e57ae...
```

仔细欣赏这段输出的三个精妙细节：
1. 为什么补丁后 `0x014D` 头部校验和依然是 `0xA8`，而全局校验和从 `0x2514` 变成了 `0x24DE`？因为我们的补丁改在 `0x0155` 与 `0x0200`，不在 `0x0134–0x014C` 头部区间内；而一旦你修改了 `0x0134` 处的游戏标题，就必须重算 `0x014D`，否则真机 Boot ROM 会直接拒启死机！
2. `"LOCKED"` 改成 `"OPENED"` 时，后三个字节（`"ED\0"` = `84 83 50`）完全相同，因此 IPS 差分编码器在 `0x0200` 只记录了发生变化的 **4 个字节**（`00 02 00 | 00 04 | 8E 8F 84 8D`），整个补丁文件只有区区 **31 字节**！
3. 补丁文件结构完全透明：开头 `50 41 54 43 48`（`"PATCH"`）→ 第 1 块改 `0x014E` 长度 2 字节（新全局校验和 `24 DE`）→ 第 2 块改 `0x0155` 长度 2 字节（`00 00`）→ 第 3 块改 `0x0200` 长度 4 字节（`8E 8F 84 8D`）→ 结尾 `45 4F 46`（`"EOF"`）。

---

## 五、合规分发与蓝队固件完整性防御视角

从工程规范与信息安全双重视角回看本课，有两个极其重要的启示值得沉淀：

1. **合法合规的 ROM 改版与汉化分发规范**：
   直接传播完整修改版商业游戏 ROM 会侵犯著作权；而社区广泛采用的 **IPS / BPS 差异补丁** 仅包含开发者原创的修改偏移与极少量补丁字节，需要用户在本地针对自己合法持有的正版卡带转储镜像自行合并，是兼顾技术研究与知识产权合规的标准做法。
2. **现代嵌入式固件的防篡改纵深防御**：
   为什么我们能如此轻松地给 Game Boy ROM 打补丁并一键修复校验和？因为 1989 年的掌机卡带依赖“掩膜 ROM 物理不可改写”的假设，并未引入密码学签名。而在现代物联网设备、汽车电子与智能终端固件设计中，蓝队与安全架构师必须构建三道防线：
   - **非对称数字签名验签（RSA / ECDSA / Ed25519）**：Bootloader 的片上掩膜或 OTP 熔丝中固化公钥哈希，任何修改单比特机器码的固件镜像，在缺少厂商签名私钥的情况下绝无法伪造合法签名；
   - **回滚保护（Anti-Rollback Counter）**：在硬件单调计数器（eFuse / RPMB）中记录最低安全版本号，防止攻击者降级刷入存在已知漏洞的旧版合法签名固件；
   - **只读分区与运行时完整性校验（dm-verity / Flash Lock）**：限制运行时对代码页的写权限，阻断持久化篡改。

> [!TIP]
> **逆向视角衔接：固件逆向的通用四步闭环**
> 本课你掌握的 **`选对加载器建内存映射 → 辨识非标准编码找切入点 → 遵守等长原则打原位/Code Cave 补丁 → 正确重打包并修复尾部/头部校验和`**，不仅适用于 Game Boy，更完整复用于路由器 SPI Flash 固件审计、工业控制器 MCU 调试以及嵌入式安全竞赛（CTF Embedded / Firmware 题型）。下一课，我们将从“静态修改 ROM”切入极具魅力的“动态内存追踪”，看 LiveOverflow 如何魔改 SameBoy 模拟器，抽丝剥茧还原史上最著名游戏漏洞 **MissingNo.** 的内存真相！

---

## 课后动手小练习

### 练习 1：多 Bank ROM 物理文件偏移换算

某张 512 KiB 的 Game Boy 卡带在 GhidraBoy 中分析完毕后，你定位到目标函数位于 **`rom5::0x4A20`**（即 ROM Bank 5 的 CPU 地址 `0x4A20`）。如果不通过导出脚本，而是直接在十六进制编辑器里修改原始 `.gb` 文件，请问对应的**物理文件偏移（File Offset）**是多少？

<details>
<summary>点击查看参考答案与解析</summary>

套用本课 ROM Bank 偏移换算公式（每个 ROM Bank 大小为 `16 KiB = 0x4000` 字节，切换窗口基址为 `0x4000`）：

$$\text{FileOffset} = \text{Bank} \times \text{0x4000} + (\text{CPUAddr} - \text{0x4000})$$

代入 `Bank = 5`、`CPUAddr = 0x4A20`：
- `5 * 0x4000 = 0x14000`
- `0x4A20 - 0x4000 = 0x0A20`
- `FileOffset = 0x14000 + 0x0A20 = 0x14A20`

因此直接跳转至 `.gb` 文件的 **`0x14A20`** 处即可精确命中该函数首字节。

</details>

### 练习 2：为什么把 `0x0155` 的 `jr c, +7` 改成“只改 threshold”有时比 NOP 补丁更优雅？

回到本课 `gb_rom_patch_lab.py` 的汇编逻辑：
- `0x0153: FE 64`（`cp 0x64`，要求金币 $\ge 100$）
- `0x0155: 38 07`（`jr c, +7`，不足则跳失败）

如果需求不是“完全取消金币限制”，而是改成“金币达到 **10 枚** 即可解锁”，你应该修改哪个地址的哪几个字节？请写出新机器码并验证 `Coins=20` 与 `Coins=5` 两种输入的结果。

<details>
<summary>点击查看参考答案与解析</summary>

只需修改 **1 个字节**——将立即数操作数 **`0x0154`** 从 `0x64`（十进制 100）改为 **`0x0A`**（十进制 10），原 `0x0155` 的条件跳转 `38 07` 完整保留！

- 修改前：`0x0153: FE 64`（`cp 0x64`）
- 修改后：`0x0153: FE 0A`（`cp 0x0A`）

验证执行流：
1. 当 `Coins = 20 (0x14)` 时：`cp 0x0A` 计算 `20 >= 10` → 进位标志 `C = 0` → `jr c, +7` 不跳转 → 进入成功分支，`status = 1`。
2. 当 `Coins = 5 (0x05)` 时：`cp 0x0A` 计算 `5 < 10` → 进位标志 `C = 1` → `jr c, +7` 跳转至 `0x015E` → 进入失败分支，`status = 0`。

相比 NOP 补丁直接“暴力拆除判断逻辑”，修改立即数阈值只改动 1 字节，既完整保留了游戏原有的合法分支结构，又大幅降低了破坏相邻逻辑的风险。

</details>

### 练习 3：修改卡带标题对两项校验和的影响实验

在 `gb_rom_patch_lab.py` 中，尝试额外将 `0x0134` 处的卡带标题从 `b"PATCHLAB"` 改为 `b"MY_MOD01"`：
1. 对比修改前后 **`0x014D` 头部校验和** 与 **`0x014E–0x014F` 全局校验和** 的变化；
2. 思考：如果只重算 `0x014E–0x014F` 而忘了重算 `0x014D`，在真机 Game Boy（DMG-01）上开机启动会发生什么？为什么？

<details>
<summary>点击查看参考答案与解析</summary>

1. **校验和变化验证**：

   ```python
   patched_rom[0x0134:0x013C] = b"MY_MOD01"
   fix_rom_checksums(patched_rom)
   # 0x0134..0x014C 区间发生变化，因此 0x014D 头部校验和与 0x014E..0x014F 全局校验和都会改变！
   ```

   手动核算差值：`sum(b"PATCHLAB") = 575`，`sum(b"MY_MOD01") = 582`，标题字节和增加 `7`，根据 `x = (x - b - 1) & 0xFF`，`0x014D` 校验和会相应减少 `7`（从 `0xA8` 变为 **`0xA1`**）。

2. **遗漏重算 `0x014D` 的后果**：
   - 如第 1 课拆解的 DMG 片上 256 字节 Boot ROM 所示，开机时硬件会强制累加 `0x0134..0x014D` 并加上 `0x19`，核验模 256 结果是否为 `0`；
   - 一旦修改了 `0x0134` 标题却未更新 `0x014D`，真机（以及启用了 Boot ROM 校验的高精度模拟器如 SameBoy）会在 Nintendo 商标滚落结束后直接**卡死停机**，永不跳转至 `0x0100`！反过来，如果只改了代码区而忘了改 `0x014E–0x014F`，DMG Boot ROM 不会拦截，但部分校验严格的模拟器或工具会弹出校验警告。

</details>

<!-- NEXT_STEP_NAV_START -->
---

> ⬅️ 上一课：[拆解《宝可梦红》Game Boy 存档：银行切换、自定义编码与校验和逆向](./02-dissecting-pokemon-red-savegame.md) ｜ 📖 [本课目录](./README.md) ｜ ➡️ 下一课：[逆向追踪《宝可梦》MissingNo. 故障：魔改 SameBoy 内存轨迹交集差分法](./04-researching-missingno-glitch-in-pokemon.md)
