# Ghidra 自动化脚本编写：成倍加速逆向分析（Ghidra Scripting to Speed Up Reverse Engineering）

> 📍 **当前位置**：[首页](../../README.md) › [🧭 通关向导](../../LEARNING-PATH.md) › [阶段 3](../README.md) › [3.3 逆向方法论与 Ghidra 脚本（LaurieWired）](./README.md) › 第 2 / 4 课

> | 项目 | 内容 |
> | :--- | :--- |
> | **所属阶段** | [阶段 3：建立逆向思维 + 核心免费工具（Ghidra / GDB）](../README.md) |
> | **所属课程** | [3.3 逆向方法论与 Ghidra 精选实战 — LaurieWired](./README.md)（第 2 / 4 课） |
> | **原视频直达** | [Ghidra Scripting to Speed Up Reverse Engineering](https://www.youtube.com/watch?v=z7SO6CF3guE)（作者：LaurieWired） |
> | **时长 / 章节范围** | 17:24（完整涵盖 `00:00 Intro` 至 `16:34 Recap` 全 11 个章节） |
> | **前置知识** | 已完成 [3.2 Ghidra 快速上手](../02-stacksmashing-ghidra-quickstart/01-ghidra-quickstart-solving-simple-crackme.md) 与 [第 1 课：逆向工程 101](./01-reverse-engineering-101.md)，具备基础 Python 语法与面向对象方法调用概念 |
> | **资料溯源与严谨度标注** | 基于本集原视频元数据与对应核心逆向技术原理编写，原样本逐帧细节与偏移请对照原视频；文内 Ghidra API 均核对官方 API 文档（`FlatProgramAPI` / `FunctionManager` / `CodeUnit` / `Reference`），并附本地可编译 C 实验程序与完整可复现 Python 脚本 |

---

## 本节学习目标

学完本课，你将能够：

1. 熟练操作 Ghidra 的 **Script Manager（脚本管理器）**，掌握新建、配置元信息头、运行、编辑与绑定快捷键的完整流程。
2. 理解 Ghidra 底层 Java 引擎与 **Jython（Python 2.7）** 的桥接原理，同时清楚 **Ghidra 11.3+ 的 PyGhidra（Python 3）** 演进差异与双版本兼容写法。
3. 吃透核心对象句柄链：`currentProgram` → `getFunctionManager()` → `getFunctions(True)`，能够编写脚本自动化遍历二进制中的所有函数并提取元信息。
4. 掌握 Ghidra 的 5 种注释类型与两种写入方式（`FlatProgramAPI` 快捷函数与 `Listing` / `CodeUnit` 底层接口），结合 `getReferencesTo()`（`Reference` API）实现自动交叉引用统计与批量批注。
5. 学会查阅 **Ghidra Reference Manual** 与学习内置 **Default Scripts**，将重复的手工逆向操作转化为可复用的自动化武器库。

---

## 核心英文术语对照表

| 英文术语 | 中文含义 | 本课核心理解 |
| :--- | :--- | :--- |
| **Script Manager** | 脚本管理器 | Ghidra 内置的脚本管理与执行面板（`Window → Script Manager`），用于浏览、编写、分类与运行脚本 |
| **Jython** | JVM 版 Python 解释器 | 用 Java 实现的 Python 2.7 解释器，使传统 Ghidra 无需编译 `.java` 即可用 Python 语法直接操作 Java API |
| **PyGhidra** | 新一代 Python 3 集成 | Ghidra 11.3 起原生集成的 CPython 3 桥接方案（基于 JPype），支持现代 Python 3 语法与第三方 `pip` 库 |
| **FlatProgramAPI** | 扁平化程序接口 | Ghidra 为脚本封装的简化辅助类，`GhidraScript` 自动继承它，提供 `setEOLComment`、`getReferencesTo` 等快捷方法 |
| **`currentProgram`** | 当前程序句柄 | 脚本运行环境中自动注入的全局变量，指向 CodeBrowser 当前打开的目标二进制数据库（`Program` 对象） |
| **Handle** | 句柄 / 对象引用 | 在本课语境中指指向某个管理器或程序实体的对象引用（如通过 `currentProgram.getFunctionManager()` 获取的函数管理器句柄） |
| **`FunctionManager`** | 函数管理器 | 负责管理目标程序中所有已识别函数的核心组件，提供按地址查询、前向/后向迭代等能力 |
| **`FunctionIterator`** | 函数迭代器 | 调用 `getFunctions(True)` 返回的流式迭代对象，可在 Python `for` 循环中逐个取出 `Function` 实例 |
| **`CodeUnit`** | 代码单元 | Ghidra `Listing` 视图中的最小寻址条目（一条反汇编指令 `Instruction` 或一项已定义数据 `Data`），是挂载注释的底层载体 |
| **Plate / Pre / EOL Comment** | 标题 / 前置 / 行尾注释 | Ghidra 提供的多种注释槽位：Plate 位于函数块顶部的边框标题区，Pre 位于指令上方，EOL 位于指令同行右侧 |
| **`Reference` (XREF)** | 交叉引用对象 | 描述“从哪里（`fromAddress`）以何种方式（调用/读取/写入）引用了哪里（`toAddress`）”的 API 对象 |
| **Headless Analyzer** | 无头批处理分析器 | Ghidra 提供的命令行工具 `analyzeHeadless`，无需启动图形界面即可批量导入数百个二进制并自动执行你的脚本 |

---

## 一、Script Manager 与 Python 运行引擎（00:00 – 04:00）

在上一课与 stacksmashing 的 Crackme 入门实战中，我们通过手工点选函数、阅读反编译、右键加注释解出了一个只有几个函数的小程序。但在真实世界里，哪怕是一个普通的固件、移动 Native `.so` 库或桌面客户端，往往包含**数千甚至数万个函数**。如果每个函数都靠肉眼排查、手动重命名、逐条写备注，分析效率会断崖式下跌。

这就是 LaurieWired 在本集开篇（`00:00 Intro`）强调的主题：**把 Ghidra 从“手动阅读器”升级为“可编程分析平台”**。

### 1.1 打开并认识 Script Manager（00:40 Script Manager）

在 Ghidra 的 **CodeBrowser** 界面中，打开脚本管理器的两种方式：

1. 顶部菜单点击 **`Window → Script Manager`**；
2. 或直接点击顶部工具栏中的 **绿色播放图标（Display Script Manager）**。

Script Manager 窗口的左侧按分类树（`Analysis`、`Functions`、`Python`、`Search`、`Strings` 等）组织脚本，右侧列出脚本文件名、简短描述与快捷键。顶部小工具栏包含几个最常用按钮：

- **绿色三角形（Run Script）**：运行当前选中的脚本。
- **新建文件图标（Create New Script）**：创建属于你的自定义脚本（弹出向导让你选择 `Python` 或 `Java`，默认保存在用户家目录 `~/ghidra_scripts/` 下）。
- **铅笔图标（Edit with Basic Editor）**：在 Ghidra 内置轻量编辑器中打开代码（实战中也可以直接用 VS Code 编辑 `~/ghidra_scripts/*.py`，保存后回 Ghidra 点击运行即可即时生效）。
- **目录列表图标（Script Directories）**：添加你自己的 Git 仓库脚本目录。

新建 Python 脚本后，文件顶部会自动生成以 `#@` 开头的**元信息注解头（Metadata Header）**，Ghidra 靠它们注册脚本的分类与快捷键：

```python
# -*- coding: utf-8 -*-
# 打印当前程序的所有函数并为入口点自动添加注释
# @author YourName
# @category _Custom.Tutorial
# @keybinding ctrl shift F1
# @menupath Tools.Custom.List Functions
# @toolbar
```

### 1.2 Jython 背后的原理与现代 Ghidra 的 PyGhidra 演进（02:02 Jython）

视频在 `02:02 Jython` 解释了一个非常重要却容易被新手忽略的底层事实：

- **Ghidra 本体是用 Java 开发的**，其全部内部数据结构（程序数据库、反汇编列表、符号表、反编译器）都是 Java 类。
- 如果直接用 Java 写脚本，需要继承 `GhidraScript` 并遵守严格的静态类型声明；为了降低脚本开发门槛，Ghidra 长期内置了 **Jython**——一种运行在 JVM 内部的 **Python 2.7** 解释器。
- 借助 Jython，你可以用简洁的 Python 语法直接调用 Ghidra 庞大的 Java 类库（例如 `from ghidra.program.model.listing import CodeUnit`），由 JVM 自动完成类型桥接。

> [!WARNING]
> **版本演进与常见语法坑点（Jython 2.7 vs Ghidra 11.3+ PyGhidra）**：
> 1. 在 Ghidra 10.x / 11.0–11.2 的默认 Jython 环境下，引擎运行的是 **Python 2.7**！因此 **不能使用 Python 3 专属语法**（如 f-string `f"{name}"`、变量类型注解 `x: int = 1`），也不能直接 `pip install` 依赖 C 扩展的第三方库（如 `numpy`、`capstone`）。
> 2. 从 **Ghidra 11.3+** 开始，官方已内置原生支持 CPython 3 的 **PyGhidra**（通过 JPype 桥接）。如果你在新版 Ghidra 里使用 PyGhidra 运行脚本，则是完整 Python 3 环境。
> 3. **最佳实践**：为了让你写的脚本在旧版 Jython 2.7 和新版 PyGhidra Python 3 中**零报错通用**，请牢记三条规则：① 只要脚本中包含中文注释或中文字符串，必须在第 1 行（或第 2 行）声明 PEP 263 编码头 `# -*- coding: utf-8 -*-`（否则 Jython 2.7 会直接触发 `SyntaxError: Non-ASCII character ... but no encoding declared`）；② 在文件顶部导入 `from __future__ import print_function, unicode_literals`（确保 Python 2.7 中的中文字符串以 Unicode 对象正确桥接给 Java `String` 接口，避免调用 `setEOLComment` / `setPlateComment` / `code_unit.setComment` 时产生乱码或编解码异常）；③ 使用 `"{}".format(x)` 替代 f-string。本课后续全部脚本均严格采用该双版本兼容写法。

---

## 二、核心对象链剖析：从 `currentProgram` 到遍历函数（04:00 – 10:20）

Ghidra 脚本最迷人的地方在于：当你点击运行时，Ghidra 会自动把当前打开的分析上下文注入为一组**预置全局变量**，并把 `FlatProgramAPI` 的数十个便捷方法直接暴露在全局命名空间中。

整个静态信息提取与自动批注的对象层级关系如下：

```mermaid
flowchart LR
    ENV["脚本运行环境（GhidraScript / FlatProgramAPI）"] --> CP["currentProgram（Program 句柄）"]
    ENV --> CA["currentAddress（当前光标地址）"]
    CP --> FM["getFunctionManager()（函数管理器）"]
    CP --> LS["getListing()（反汇编与数据列表）"]
    CP --> RM["getReferenceManager()（交叉引用管理器）"]
    FM --> FN["getFunctions(True) → Function 迭代器"]
    LS --> CU["getCodeUnitAt(addr) → CodeUnit 单元"]
    RM --> RF["getReferencesTo(addr) → Reference 引用"]
    FN --> OUT["读取函数名 / 入口地址 / 体积并自动写注释"]
    CU --> OUT
    RF --> OUT
```

### 2.1 `currentProgram` 与官方 API 手册查法（04:00 currentProgram）

在视频 `04:00` 处引入了第一个也是最核心的对象——`currentProgram`。它代表 CodeBrowser 当前处于激活状态的二进制程序数据库（接口类型为 `ghidra.program.model.listing.Program`）。

学会写 Ghidra 脚本不是靠背 API，而是学会查 **Ghidra Reference Manual**（原视频简介中给出的官方 API 文档入口：<https://ghidra.re/ghidra_docs/api/>，例如其中引用的 `Reference` 接口文档：<https://ghidra.re/ghidra_docs/api/ghidra/program/model/symbol/Reference.html>）。

由于底层是 Java API，绝大多数属性访问都遵循直观的 **Getter / Setter 命名约定**：

| 常用全局变量 / 快捷方法 | 对应类型或含义 | 典型逆向用途 |
| :--- | :--- | :--- |
| `currentProgram` | `Program` | 获取二进制名称（`getName()`）、内存布局、函数管理器、符号表 |
| `currentAddress` | `Address` | 获取光标所在指令地址，用于“对当前选中处执行一键操作” |
| `currentSelection` | `ProgramSelection` | 获取用户在 Listing 中鼠标拖选的地址范围（如选中一段加密字节批量解密） |
| `monitor` | `TaskMonitor` | 检查用户是否点击了“取消任务”（`monitor.isCancelled()`），防止死循环卡死界面 |
| `toAddr(0x401156)` | `Address` | 将整数或十六进制字符串快速转换为 Ghidra 内部的 `Address` 对象 |
| `getReferencesTo(addr)` | `Reference[]` | 获取所有指向 `addr` 的交叉引用（底层等价于查询 `ReferenceManager`） |

### 2.2 获取函数管理器句柄与迭代函数（05:18 – 10:20）

紧接着视频在 `05:18 getFunctionManager()`、`07:41 Getting a Handle`、`08:28 Iterating through Functions` 三节中，拆解了最经典的三步套路：

1. **获取句柄（Getting a Handle）**：从 `currentProgram` 拿到负责管理所有函数的组件 `FunctionManager`：
   ```python
   # 获取当前程序的函数管理器句柄（FunctionManager）
   func_manager = currentProgram.getFunctionManager()
   ```
2. **获取迭代器（Iterating through Functions）**：调用 `getFunctions(forward)` 方法获得 `FunctionIterator`。布尔参数 `True` 表示**按内存地址从低到高正向遍历**（`False` 则反向遍历）：
   ```python
   # True 表示按地址升序遍历所有已定义函数
   functions = func_manager.getFunctions(True)
   ```
3. **逐个拆解 `Function` 对象属性**：在 `for func in functions:` 循环里，每个 `func` 都是一个 `ghidra.program.model.listing.Function` 实例，常用方法包括：
   - `func.getName()`：获取函数名称（如 `main` 或去符号后的 `FUN_00401156`）。
   - `func.getEntryPoint()`：获取函数首条指令的 `Address` 对象。
   - `func.isExternal()`：是否为外部导入函数（例如位于外部库块中的符号，统计本程序自写逻辑时通常跳过）。
   - `func.isThunk()`：是否为跳板/桩函数（例如 Linux ELF 的 `.plt` 跳转存根）。
   - `func.getBody().getNumAddresses()`：函数体占据的字节数（快速筛选大体积核心算法函数的利器）。

---

## 三、完整实战：编译测试靶标与编写自动批注脚本（10:20 – 14:27）

为了让你不依赖视频里的私有样本、在自己电脑上 100% 复现 `10:20 Running Script` 与 `11:41 Inserting Comments` 的完整效果，我们先编译一个小型无害的 C 测试程序，再编写两个由浅入深的 Ghidra Python 脚本实战运行！

### 3.1 准备本地可复现目标二进制 `demo_target`

在终端新建 `demo_target.c`，它包含 5 个函数，其中通用日志函数 `log_event` 被 `check_header` 调用 3 次、被 `compute_checksum` 调用 1 次（总计 4 处调用交叉引用）：

```c
// 文件名: demo_target.c
// 本地教学实验程序：用于测试 Ghidra 函数遍历、交叉引用统计与自动批注脚本
#include <stdio.h>
#include <string.h>
#include <stdint.h>

// 通用日志辅助函数（将被多处调用，用于演示高扇入辅助函数自动标注）
void log_event(const char *tag, int code) {
    printf("[%s] status=%d\n", tag, code);
}

// 模拟协议数据包头魔数检查
int check_header(const uint8_t *buf, size_t len) {
    if (len < 4) {
        log_event("HEADER", -1);
        return 0;
    }
    if (buf[0] == 0x47 && buf[1] == 0x48) { // 检查前缀 "GH"
        log_event("HEADER", 1);
        return 1;
    }
    log_event("HEADER", 0);
    return 0;
}

// 模拟逐字节异或校验和计算
uint8_t compute_checksum(const uint8_t *buf, size_t len) {
    uint8_t acc = 0;
    for (size_t i = 0; i < len; i++) {
        acc ^= buf[i];
    }
    log_event("CHECKSUM", acc);
    return acc;
}

// 格式化打印结果摘要
void format_report(int header_ok, uint8_t checksum) {
    printf("Report -> header_ok=%d, checksum=0x%02X\n", header_ok, checksum);
}

int main(void) {
    uint8_t packet[] = {0x47, 0x48, 0x10, 0x25, 0x33};
    int ok = check_header(packet, sizeof(packet));
    uint8_t csum = compute_checksum(packet, sizeof(packet));
    format_report(ok, csum);
    return 0;
}
```

编译并确认符号表，随后按上一模块步骤将 `demo_target` 导入 Ghidra 并执行 Auto-Analyze：

```bash
# 编译无 PIE 的 64 位 ELF 测试程序（地址稳定，便于对照观察）
gcc -Wall -Wextra -O0 -fno-pie -no-pie demo_target.c -o demo_target

# 验证程序正常运行并查看自定义函数符号地址
./demo_target
nm -n demo_target | grep -E " T (log_event|check_header|compute_checksum|format_report|main)$"
```

本地实测输出：

```text
[HEADER] status=1
[CHECKSUM] status=9
Report -> header_ok=1, checksum=0x09
0000000000401156 T log_event
0000000000401185 T check_header
00000000004011fc T compute_checksum
0000000000401254 T format_report
0000000000401283 T main
```

### 3.2 理解 Ghidra 的 5 种注释槽位（11:41 Inserting Comments）

在写自动批注代码前，先看清 Ghidra 反汇编 Listing 窗口中 5 种注释各自出现的位置：

```text
+----------------------------------------------------------------------+
| **************************************************************       |
| *  PLATE_COMMENT (板块标题注释：带星号框，最适合函数级摘要)  *       |
| **************************************************************       |
| ; PRE_COMMENT (前置注释：紧贴在指令正上方，适合解释代码块意图)        |
| 00401156  55        PUSH RBP   ; EOL_COMMENT (行尾注释：同指令同行)   |
| ; POST_COMMENT (后置注释：紧贴在指令正下方)                           |
|                                                                      |
| (另: REPEATABLE_COMMENT 会自动回显在所有交叉引用该地址的调用点右侧)   |
+----------------------------------------------------------------------+
```

在 Python 脚本里写入注释有**两种完全等价的主流方式**：

1. **`FlatProgramAPI` 快捷函数（最简推荐）**：直接调用 `setPlateComment(addr, text)`、`setPreComment(addr, text)`、`setEOLComment(addr, text)`、`setPostComment(addr, text)`。
2. **底层 `CodeUnit` / `Listing` 接口（适合精细读写）**：通过 `listing.getCodeUnitAt(addr)` 拿到 `CodeUnit` 对象后，调用 `code_unit.setComment(CodeUnit.EOL_COMMENT, text)`（**版本提示**：`CodeUnit.PRE_COMMENT` / `EOL_COMMENT` 等整型常量自 Ghidra 11.4 起废弃并在 Ghidra 12.0 中移除，新版推荐使用 `from ghidra.program.model.listing import CommentType` 与 `CommentType.EOL` / `CommentType.PRE`，或直接使用跨版本稳定的 `FlatProgramAPI` 快捷方法如 `setPreComment(addr, text)`）。

### 3.3 实战脚本 1（基础主线）：枚举函数并自动写入行尾与标题注释

在 Script Manager 中新建脚本 `list_functions_and_comment.py`（写入 `~/ghidra_scripts/`）：

```python
# -*- coding: utf-8 -*-
# 遍历当前程序所有非外部函数，打印名称/地址/体积，并在入口点写入自动注释
# @author ReverseEngineeringTextbook
# @category _Custom.Tutorial
# @keybinding
# @menupath Tools.Custom.List Functions And Comment
# @toolbar

from __future__ import print_function, unicode_literals
from ghidra.program.model.listing import CodeUnit


def run():
    # 1. 获取程序句柄与常用管理器（FunctionManager 与 Listing）
    program_name = currentProgram.getName()
    func_manager = currentProgram.getFunctionManager()
    listing = currentProgram.getListing()

    print("============================================================")
    print("正在分析目标程序: {}".format(program_name))
    print("============================================================")

    # 2. 按地址升序获取所有已定义函数的迭代器
    functions = func_manager.getFunctions(True)
    total_count = 0

    for func in functions:
        # 检查用户是否在进度条中点击了“取消”，养成良好脚本习惯
        if monitor.isCancelled():
            print("[!] 脚本已被用户取消。")
            break

        # 过滤外部导入符号与 PLT 跳板桩函数，聚焦程序本体逻辑
        if func.isExternal() or func.isThunk():
            continue

        func_name = func.getName()
        entry_addr = func.getEntryPoint()
        byte_size = func.getBody().getNumAddresses()
        total_count += 1

        # 3. 向 Ghidra Console 窗口输出格式化统计行
        print("[{:03d}] {:<22} @ {}  (size: {} bytes)".format(
            total_count, func_name, entry_addr, byte_size
        ))

        # 4. 方式 A：使用 FlatProgramAPI 快捷函数设置行尾注释（EOL Comment）
        eol_text = "[Auto] Entry of {} ({} bytes)".format(func_name, byte_size)
        setEOLComment(entry_addr, eol_text)

        # 5. 方式 B：演示通过 Listing -> CodeUnit 底层接口写入前置注释（PRE_COMMENT）
        #    注：Ghidra 11.4+/12.x 推荐使用 CommentType.PRE（from ghidra.program.model.listing import CommentType），
        #    或直接使用跨版本稳定的 FlatProgramAPI 快捷方法 setPreComment(entry_addr, ...)
        code_unit = listing.getCodeUnitAt(entry_addr)
        if code_unit is not None:
            # 对大于 60 字节的函数额外补加一条前置注释提醒人工重点审查
            if byte_size >= 60:
                code_unit.setComment(
                    CodeUnit.PRE_COMMENT,
                    "[Auto-Review] 函数体积较大（{} 字节），建议优先审计逻辑".format(byte_size)
                )

    print("============================================================")
    print("处理完成！共枚举并批注 {} 个内部函数。".format(total_count))


if __name__ == "__main__":
    run()
```

### 3.4 实战脚本 2（结合 `Reference` API）：自动标注高调用频次核心辅助函数

结合原视频简介里给出的官方 `Reference` API 文档，下面再写一个真正能在大型逆向项目里省下数小时的实用脚本 `annotate_call_xrefs.py`——自动统计每个函数被多少处 `CALL` 指令调用，并把“高复用度辅助函数（例如日志、字符串解密、内存分配封装）”用 Plate Comment 高亮标出：

```python
# -*- coding: utf-8 -*-
# 自动统计所有内部函数的调用交叉引用（Call XREFs），并写入 Plate Comment 摘要
# @author ReverseEngineeringTextbook
# @category _Custom.Tutorial

from __future__ import print_function, unicode_literals


def run():
    func_manager = currentProgram.getFunctionManager()
    functions = func_manager.getFunctions(True)

    print("=== 开始扫描函数调用交叉引用 (Call XREFs) ===")
    flagged = 0

    for func in functions:
        if monitor.isCancelled():
            break
        if func.isExternal() or func.isThunk():
            continue

        entry_addr = func.getEntryPoint()
        func_name = func.getName()

        # 使用 FlatProgramAPI 的 getReferencesTo() 获取所有指向该函数入口的 Reference
        refs = getReferencesTo(entry_addr)

        # 仅筛选真正的函数调用引用（排除数据引用或指针取址）
        call_sites = []
        for ref in refs:
            if ref.getReferenceType().isCall():
                call_sites.append(str(ref.getFromAddress()))

        call_count = len(call_sites)

        # 如果被调用 >= 2 次，判定为高复用辅助函数并添加醒目的 Plate Comment
        if call_count >= 2:
            flagged += 1
            summary = (
                "[Auto-XREF 热点函数] {} 被调用 {} 次\n"
                "调用源地址: {}"
            ).format(func_name, call_count, ", ".join(call_sites))
            setPlateComment(entry_addr, summary)
            print("[热点] {} @ {} -> 被调用 {} 次: {}".format(
                func_name, entry_addr, call_count, ", ".join(call_sites)
            ))

    print("=== 扫描结束，共标记 {} 个高频辅助函数 ===".format(flagged))


if __name__ == "__main__":
    run()
```

在 CodeBrowser 中打开导入的 `demo_target`，于 Script Manager 依次双击运行上述两个脚本后，底部 **Console** 窗口与主 **Listing** 窗口将呈现如下效果（以本地编译的 `demo_target` 对应函数为例）：

```text
# --- Ghidra Console 输出示例（对应 demo_target） ---
list_functions_and_comment.py> Running...
============================================================
正在分析目标程序: demo_target
============================================================
[001] _init                  @ 00401000  (size: 27 bytes)
[002] _start                 @ 00401070  (size: 38 bytes)
...
[007] log_event              @ 00401156  (size: 47 bytes)
[008] check_header           @ 00401185  (size: 119 bytes)
[009] compute_checksum       @ 004011fc  (size: 88 bytes)
[010] format_report          @ 00401254  (size: 47 bytes)
[011] main                   @ 00401283  (size: 117 bytes)
============================================================
处理完成！共枚举并批注 12 个内部函数。
list_functions_and_comment.py> Finished!

annotate_call_xrefs.py> Running...
=== 开始扫描函数调用交叉引用 (Call XREFs) ===
[热点] log_event @ 00401156 -> 被调用 4 次: 004011a4, 004011cd, 004011e8, 00401247
=== 扫描结束，共标记 1 个高频辅助函数 ===
annotate_call_xrefs.py> Finished!
```

此时把光标跳转到 `log_event`（`00401156`），反汇编 Listing 窗口顶部已经自动挂好了整齐的星号框 Plate Comment 与行尾 EOL Comment，而且如果对效果不满意，只需在 CodeBrowser 按 **`Ctrl+Z`（Undo）**，Ghidra 的事务机制就能一键撤销整个脚本写入的所有注释！

> [!TIP]
> **逆向视角衔接（批量扫描与无头模式 Headless）**：当你学会写单个二进制脚本后，可以把它直接交给 Ghidra 安装目录下的 `support/analyzeHeadless` 命令行工具，对整个文件夹里的上百个固件镜像或 `.so` 文件执行无人值守批处理分析（例如：`analyzeHeadless /tmp/proj MyProj -import ./samples/ -postScript annotate_call_xrefs.py`），瞬间实现安全研究级的规模化自动化。

---

## 四、善用内置 Default Scripts 与全课复盘（14:27 – 16:34）

### 4.1 最好的 API 教材就在 Ghidra 自己肚子里（14:27 Default Scripts）

视频在 `14:27 Default Scripts` 给出了一条老手秘籍：**写新脚本前，永远先在 Script Manager 里搜一搜 Ghidra 官方已经写好的数百个内置脚本！**

这些脚本直接存放在你的 Ghidra 安装目录中：
- Python 示例脚本路径：`<GHIDRA_DIR>/Ghidra/Features/Python/ghidra_scripts/`
- 核心 Java 实用脚本路径：`<GHIDRA_DIR>/Ghidra/Features/Base/ghidra_scripts/`

以下是非常值得新手打开源码精读的几个真实内置脚本：

| 内置脚本文件名 | 语言 | 核心用途与值得借鉴的 API 写法 |
| :--- | :---: | :--- |
| `ghidra_basics.py` | Python | 官方入门示范，展示如何读取程序基本信息、内存块与基础对象遍历 |
| `jython_basics.py` | Python | 演示 Jython 语法特性以及如何在 Python 中导入和实例化 Java 类 |
| `AskScript.java` | Java | 演示如何使用 `askString()`、`askAddress()`、`askInt()` 弹出交互式输入框获取用户参数 |
| `FindUndefinedFunctionsScript.java` | Java | 扫描未定义区域的常见函数序言字节特征，自动识别漏掉的函数（剥离或固件分析神器） |
| `XorMemoryScript.java` | Java | 对用户在 Listing 中选中的内存区域执行指定密钥的批量 XOR 解密（反混淆脚本绝佳范本） |

即使某个内置脚本是用 Java 写的，你也几乎可以逐行“直译”成 Python：删掉变量类型声明和分号、把 `println()` 换成 `print()`、`for (Function f : funcs)` 换成 `for f in funcs:`，绝大多数 Ghidra 方法名与参数顺序完全一致！

### 4.2 全课复盘：5 步写出你的任何 Ghidra 自动化脚本（16:34 Recap）

回顾整节课程（`16:34 Recap`），无论以后你要写字符串批量解密器、加密常量定位器还是漏洞危险函数扫描器，套路永远是清晰的 5 步：

1. **明确重复痛点**：把“手工点 50 次”的枯燥动作抽象成一个可自动判断的规则。
2. **定位管理器句柄**：从 `currentProgram` 出发，找到对应的管理器（`getFunctionManager()`、`getListing()`、`getMemory()`、`getSymbolTable()`、`getReferenceManager()`）。
3. **迭代并过滤目标**：使用迭代器遍历并剔除噪声（如 `isExternal()`、`isThunk()`，同时加上 `monitor.isCancelled()`）。
4. **读取或修改数据库**：输出分析报告到 Console，或通过 `FlatProgramAPI` / `CodeUnit` 自动打标签、写注释、重命名函数。
5. **沉淀为个人脚本库**：用 `#@category` 和 `#@keybinding` 归类，在下一个分析项目中一键复用。

> [!TIP]
> **逆向视角衔接（通往移动端 Native 实战）**：掌握了 Ghidra 的基本交互与自动化脚本思维后，下一课 [03 使用 Ghidra 分析 Android Native（JNI / .so）代码](./03-ghidra-android-native.md) 将把 Ghidra 带入真实 Android ARM64 `.so` 动态库世界，演示如何识别 JNI 接口、导入 `jni.h` 头文件类型并还原跨语言调用逻辑！

---

## 课后动手小练习

### 练习 1：编写“高风险 C 库函数调用点”自动审计批注脚本

在软件安全审计与代码审查中，安全研究员经常需要快速定位二进制中所有调用 `strcpy`、`sprintf`、`gets` 等易引发缓冲区溢出的经典 C 库函数的位置。请写出一段兼容 Jython 2.7 与 Python 3 的 Ghidra 脚本：查找符号表中名为 `strcpy`、`sprintf` 或 `gets` 的函数，并在所有调用它们的指令地址处添加一条 `EOL_COMMENT` 警告批注：`[Audit] 请核查目标缓冲区边界长度`。

<details>
<summary>点击查看参考答案与解析</summary>

```python
# -*- coding: utf-8 -*-
# 自动扫描经典不安全字符串函数调用点并添加 EOL 审计提醒
# @author SecurityAuditLab
# @category _Custom.Audit

from __future__ import print_function, unicode_literals

DANGEROUS_FUNCS = set(["strcpy", "sprintf", "gets"])


def run():
    func_manager = currentProgram.getFunctionManager()
    hit_count = 0

    # 注意：getFunctions(True) 仅遍历程序内存空间内的非外部函数（包含 Linux ELF 的 .plt Thunk 函数，
    # 不含 EXTERNAL: 地址空间的纯外部函数）；此处切勿跳过 Thunk，否则会漏掉 .plt 跳板调用
    for func in func_manager.getFunctions(True):
        if monitor.isCancelled():
            break

        name = func.getName()
        if name not in DANGEROUS_FUNCS:
            continue

        # 获取指向该危险函数入口的所有交叉引用
        refs = getReferencesTo(func.getEntryPoint())
        for ref in refs:
            if ref.getReferenceType().isCall():
                call_addr = ref.getFromAddress()
                caller = getFunctionContaining(call_addr)
                caller_name = caller.getName() if caller else "<unknown>"
                warning = "[Audit] 调用 {} - 请核查目标缓冲区边界长度".format(name)
                setEOLComment(call_addr, warning)
                hit_count += 1
                print("[!] {} 中在 {} 调用了 {}".format(caller_name, call_addr, name))

    print("审计扫描完成，共标记 {} 处高风险调用点。".format(hit_count))


if __name__ == "__main__":
    run()
```

**关键知识点解析**：
1. **`getFunctions(True)` 的遍历范围**：按 Ghidra 官方 `FunctionManager` 规范，`getFunctions(True)` **仅包含程序内存空间内的非外部函数**（其中包括 Linux ELF 的 `.plt` Thunk 函数，因此此处千万**不要**写 `if func.isThunk(): continue`，因为业务代码 `call strcpy@PLT` 实际指向的正是 `.plt` 里的 Thunk 函数），但**不会**返回位于 `EXTERNAL:` 地址空间的纯外部函数。
2. **覆盖纯 External 导入函数（如 Windows PE 直接 IAT 引用）**：在直接通过 IAT 引用外部符号、没有内存内 Thunk 包装的 PE 等二进制中，如需同时覆盖 `EXTERNAL:` 空间的纯外部导入函数，应额外遍历 `func_manager.getExternalFunctions()`，或使用 `getGlobalFunctions(name)` / 符号表 `currentProgram.getSymbolTable().getSymbols(name)` 查询目标函数（并用集合对调用地址去重）。
3. `getFunctionContaining(call_addr)` 是 `FlatProgramAPI` 非常好用的辅助方法，可以直接根据调用指令地址反查它归属于哪个上层调用函数。

</details>

### 练习 2：统计二进制中体积最大的前 5 个内部函数

面对一个包含 2000 个函数的陌生去符号二进制，体积最大的几个函数往往是核心协议解析器、加解密引擎或主状态机。请编写脚本收集所有非外部、非 Thunk 的内部函数，按字节体积（`func.getBody().getNumAddresses()`）从大到小排序，并在 Console 打印前 5 名。

<details>
<summary>点击查看参考答案与解析</summary>

```python
# -*- coding: utf-8 -*-
# 输出当前程序中体积最大的前 5 个内部函数
# @author ReverseEngineeringTextbook
# @category _Custom.Tutorial

from __future__ import print_function, unicode_literals


def run():
    func_manager = currentProgram.getFunctionManager()
    records = []

    for func in func_manager.getFunctions(True):
        if monitor.isCancelled():
            break
        if func.isExternal() or func.isThunk():
            continue

        size = func.getBody().getNumAddresses()
        records.append((size, func.getName(), str(func.getEntryPoint())))

    # 按第 0 项（函数字节数）降序排列
    records.sort(key=lambda item: item[0], reverse=True)

    print("=== 体积 Top 5 内部函数 ===")
    for rank, (size, name, addr) in enumerate(records[:5], 1):
        print("#{}  {:>6} bytes | {:<24} @ {}".format(rank, size, name, addr))


if __name__ == "__main__":
    run()
```

**拓展思路**：在真实分析中，你还可以把 `func.getCalledFunctions(monitor).size()`（被它调用的子函数个数）一起纳入排序，快速区分“总控调度器函数”和“纯算法计算函数”。

</details>

### 练习 3：Jython 2.7 兼容性排错题

某位同学在 Ghidra 10.4（默认 Jython 环境）运行下面这段脚本时直接报错退出，请找出其中 **2 处**会导致运行失败或异常的隐患，并给出修复方案：

```python
fm = currentProgram.getFunctionManager()
for f in fm.getFunctions(True):
    addr = f.getEntryPoint()
    print(f"Function {f.getName()} at {addr}")
    setEOLComment(str(addr), "visited")
```

<details>
<summary>点击查看参考答案与解析</summary>

存在以下 **2 处错误**：

1. **f-string 语法错误（`SyntaxError`）**：Ghidra 10.4 默认使用基于 Python 2.7 的 Jython，而 f-string（`f"..."`）是 Python 3.6 才引入的语法。
   - **修复**：顶部添加 `from __future__ import print_function`（若脚本含中文，还应在第 1 行声明 `# -*- coding: utf-8 -*-` 并一并导入 `unicode_literals`），并改用 `print("Function {} at {}".format(f.getName(), addr))`。
2. **参数类型错误（`TypeError`）**：`setEOLComment(Address address, String comment)` 的第一个参数要求传入 Ghidra 的 **`Address` 对象**，而代码里写成了 `str(addr)`（字符串），导致 Java 方法重载匹配失败！
   - **修复**：直接传入 `Address` 对象本身，即 `setEOLComment(addr, "visited")`（如果手头只有字符串地址如 `"0x00401156"`，应先用 `toAddr("0x00401156")` 转换为 `Address` 对象）。

</details>

<!-- NEXT_STEP_NAV_START -->
---

> ⬅️ 上一课：[逆向工程 101：如何拆解并掌握任意平台程序](./01-reverse-engineering-101.md) ｜ 📖 [本课目录](./README.md) ｜ ➡️ 下一课：[使用 Ghidra 分析 Android Native（JNI / .so）代码](./03-ghidra-android-native.md)
