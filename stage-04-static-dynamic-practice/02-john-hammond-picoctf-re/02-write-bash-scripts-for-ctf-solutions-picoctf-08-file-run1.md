# 为逆向与 CTF 分析编写工程化 Bash 脚本（WRITE BASH SCRIPTS for CTF Solutions — PicoCTF 08 'file-run1'）

> 📍 **当前位置**：[首页](../../README.md) › [🧭 通关向导](../../LEARNING-PATH.md) › [阶段 4](../README.md) › [4.2 CTF 逆向实战入门（PicoCTF RE）](./README.md) › 第 2 / 10 课

> | 项目 | 内容 |
> | :--- | :--- |
> | **所属阶段** | [阶段 4：系统化静态/动态分析 + Windows PE/x64dbg 过渡 + 刷题通关](../README.md) |
> | **所属课程** | [4.2 John Hammond — PicoCTF 2022 Reverse Engineering](./README.md)（第 2 / 10 课） |
> | **原视频直达** | [YouTube — WRITE BASH SCRIPTS for CTF Solutions (PicoCTF 08 'file-run1')](https://www.youtube.com/watch?v=brzMO-Vz5rU&list=PL1H1sBF1VAKUp9mElvX079qK3UNI2b3ek&index=2) |
> | **时长 / 范围** | 17:51（John Hammond 频道，以 PicoCTF 2022 `file-run1` 为引子讲解 Bash 自动化分析脚本实践） |
> | **前置知识** | 第 1 课 Shell 引用机制与权限基础、Linux 常用命令（`file`、`strings`、`grep`、管道 `\|` 与重定向） |
> | **资料溯源与严谨度标注** | 基于本集原视频元数据与对应核心逆向技术原理编写，原样本逐帧细节与偏移请对照原视频；文中的本地教学 ELF 样本、静态初筛 Bash 脚本与终端输出均在 Ubuntu 24.04 x86-64（GCC 13.3 + GNU Bash 5.2）下实测验证，不编造原题样本地址或真实 Flag |

---

## 本节学习目标

学完本课后，你将能够：

1. 理解为什么在逆向工程学习与合法靶场（CTF）复盘中，将零散终端命令沉淀为可复现的 **Bash 脚本**比“只靠手动敲命令”更具工程价值。
2. 掌握针对陌生 Linux ELF 样本的标准**只读静态初筛（Static Triage）**步骤：`ls -lh`、`sha256sum`、`file`、`readelf -h` 与 `strings`，避免盲目执行未知二进制文件。
3. 熟练运用工程级 Bash 脚本的核心防错特性：`#!/usr/bin/env bash`、`set -euo pipefail`、变量双引号保护、标准输出与标准错误分离（`stdout` vs `stderr`）以及 `timeout` 超时保护。
4. 能够独立编写一份结构清晰、默认只读静态分析、支持按需在隔离环境下动态验证并用管道正则提取结果的自动化分析脚本。

---

## 核心英文术语对照表

| 英文术语 | 中文含义 | 本课核心理解 |
| :--- | :--- | :--- |
| **Bash Script** | Bash 自动化脚本 | 将多步终端侦察、校验与文本处理命令按顺序固化的可执行文本文件，便于复盘与批量复用 |
| **Shebang (`#!`)** | 解释器声明行 | 位于脚本第 1 行的特殊标记（如 `#!/usr/bin/env bash`），告知内核用哪个解释器加载脚本 |
| **Strict Mode (`set -euo pipefail`)** | Bash 严格模式 | 组合遇错即停、禁止未定义变量与管道错误传递三项开关，避免脚本静默带病运行 |
| **Static Triage** | 静态初筛 | 在不运行目标二进制的前提下，利用哈希、文件头与字符串工具快速研判其类型与风险 |
| **Magic Bytes** | 文件魔数 | 文件开头的特定字节签名（如 ELF 的 `7F 45 4C 46`），`file` 命令据此识别真实类型而非靠后缀名 |
| **Standard Streams (`stdin`/`stdout`/`stderr`)** | 标准输入/输出/错误流 | 文件描述符 `0`/`1`/`2`；规范脚本将诊断日志送往 `stderr`，仅将结构化结果送往 `stdout` |
| **Pipeline (`\|`)** | 命令管道 | 将前一条命令的 `stdout` 直接连接到下一条命令的 `stdin`，实现无临时文件的数据流加工 |
| **Exit Status (`$?`)** | 退出状态码 | 程序结束后返回给父进程的 0–255 整数；按 POSIX 惯例，`0` 表示成功，非零表示异常 |
| **Extended Regex (`grep -oE`)** | 扩展正则表达式提取 | `-E` 启用扩展正则语法，`-o` 仅输出精确匹配的子串，常用于从杂乱输出中抽取目标令牌 |
| **Least Privilege (`chmod u+x`)** | 最小权限原则 | 仅向文件所有者授予执行权而非 `chmod 777`，减少脚本或样本权限过度放开带来的安全隐患 |

---

## 一、为什么逆向学习者要从入门题就开始写 Bash 脚本？

在 John Hammond 的 PicoCTF 2022 逆向系列中，第 2 集借由一道基础的 ELF 执行热身题 `file-run1` 花了近 18 分钟专门强调一件事：**不要满足于在终端里临时敲几条命令拿到结果就关掉窗口，而要养成编写自动化分析脚本的习惯**。

把这一思维迁移到系统化逆向工程与蓝队安全分析中，有三大立竿见影的收益：

1. **过程即文档（Reproducibility）**：一个月后回头复盘笔记，或把实验发给同伴复现时，一份注释清晰的 Bash 脚本直接记录了完整分析链路、参数与预期输出，远比零散的命令行截图可靠。
2. **先静态、后动态的强制安全护栏**：手工操作时人容易图省事直接 `chmod +x && ./sample`；而将流程固化进脚本后，可以把**只读静态初筛设为默认行为**，只有显式传入确认开关时才允许在隔离沙箱中动态运行。
3. **平滑过渡到批量初筛（Batch Triage）**：当你面对几十个编译产物或靶场样本时，只需要把单文件脚本放进 `for` 循环，就能在几秒内完成统一哈希登记、架构归类与字符串过滤。

下图展示了一条规范的逆向初筛脚本执行流，核心在于**将“只读侦察”与“受控执行”明确隔离**，并将诊断日志与结构化提取结果分流：

```mermaid
flowchart TD
    IN["输入目标路径与选项"] --> CHK["参数与文件可读性校验"]
    CHK --> TRI["只读静态初筛\nls / sha256sum / file / readelf / strings"]
    TRI --> DEC{"是否显式启用 --run\n且处于隔离教学环境?"}
    DEC -- "否 (默认安全模式)" --> END1["输出静态报告至 stderr\n安全结束 (退出码 0)"]
    DEC -- "是" --> PERM["检查执行位\n按需授予 chmod u+x"]
    PERM --> RUN["timeout 限时运行样本\n捕获输出并正则提取"]
    RUN --> OUT["诊断日志写入 stderr\n结构化结果输出至 stdout"]
```

---

## 二、工程级 Bash 脚本的四个关键写作习惯

很多初学者的脚本只写两三行命令就草草了事，一旦遇到文件名带空格、前置命令失败或路径缺少 `./` 就会立刻崩溃甚至产生误操作。写出“工程级”分析脚本只需守住以下四条底线：

### 1. 顶部声明 Shebang 与严格模式

```bash
#!/usr/bin/env bash
# -e: 任意命令返回非零状态码时立即终止脚本
# -u: 引用未定义变量时直接报错，防止拼写错误展开为空字符串
# -o pipefail: 管道中任一环节失败则整条管道视为失败（而非只看最后一条命令）
set -euo pipefail
```

相比写死 `#!/bin/bash`，`#!/usr/bin/env bash` 会沿 `PATH` 查找当前系统中的 Bash 解释器，在 Linux、macOS 和容器环境中更具可移植性。

### 2. 所有变量展开加双引号，并用 `--` 隔离路径参数

在 Bash 中，未加引号的变量 `$TARGET` 会经历词法拆分与通配符展开。若待分析文件名包含空格（如 `my sample`）或以 `-` 开头（如 `-run`），不加引号和 `--` 会导致命令把文件名误当成选项。规范写法始终是：

```bash
# 既用双引号防止空格拆分，又用 -- 防止以连字符开头的文件名被解析为选项
file -b -- "$TARGET"
sha256sum -- "$TARGET"
```

### 3. 分离 `stderr`（人类诊断信息）与 `stdout`（机器可消费结果）

这是命令行工具设计中最优雅的 Unix 约定之一：
- 把进度提示、哈希值、ELF 文件头摘要等**给人看的信息**统一用 `>&2` 输出到标准错误流（`stderr`）；
- 把最终抽取出的目标结果仅输出到标准输出流（`stdout`）。

这样一来，无论是直接在终端查看完整报告，还是用 `RESULT=$(./analyze_elf.sh sample --run)` 把结果捕获进变量，都不会被 `[INFO]` 日志污染！

### 4. 为动态运行加上最小权限与超时保护

在隔离实验环境中确实需要运行本地 ELF 样本时：
- 用 `chmod u+x` 而非 `chmod 777`（只给当前用户执行权）；
- 若传入路径不含 `/`（如裸文件名 `run_demo`），脚本应自动补齐 `./` 前缀避免在 `PATH` 中误启动同名系统程序；
- 用 `timeout 5` 限制最长运行时间，防止样本陷入死循环或阻塞等待标准输入导致自动化流程卡死。

> [!TIP]
> **逆向视角衔接**：`file` 工具识别二进制格式靠的是文件头部的**魔数（Magic Bytes）**而非文件名后缀。哪怕把一个 ELF 程序重命名为 `notes.txt` 或 `image.png`，`file` 依然会准确读出开头 `7F 45 4C 46` 并报告 `ELF 64-bit LSB ...`。养成“先 `file` 再决定用什么分析器”的肌肉记忆，是应对伪装样本的第一步。

---

## 三、本地完整实战：构建等价 ELF 样本与自动化分析脚本

下面我们在 Linux 本地自编译一个无害的教学 ELF 程序 `run_demo`（模拟 `file-run1` 的基础执行行为），再编写一份可直接复用的工程化分析脚本 `analyze_elf.sh` 进行完整验证。

### 1. 准备本地教学样本

```c
// run_demo.c —— 本地教学等价样本：打印基础提示与结构化演示令牌
#include <stdio.h>

int main(void) {
    // 模拟一般 CLI 程序输出多行说明文本与关键结果行
    puts("Welcome to the local ELF execution lab!");
    puts("Result marker: DEMO_TOKEN{bash_pipeline_verified}");
    return 0;
}
```

编译并移除执行权限，还原刚下载到本地的状态：

```bash
# 编译无害本地教学 ELF，并清除执行位以测试脚本的权限检测逻辑
gcc -O0 -Wall -Wextra run_demo.c -o run_demo
chmod -x run_demo
```

### 2. 编写工程化静态初筛与验证脚本 `analyze_elf.sh`

```bash
#!/usr/bin/env bash
# 严格模式：遇错即停(-e)、禁止未定义变量(-u)、捕获管道错误(-o pipefail)
set -euo pipefail

# 日志辅助函数：将诊断信息输出到标准错误(stderr)，避免污染标准输出(stdout)
log_info() {
    printf '[INFO] %s\n' "$1" >&2
}

usage() {
    printf '用法: %s <目标ELF文件> [--run]\n' "$0" >&2
    printf '说明: 默认仅执行只读静态初筛；加 --run 后才在超时保护下运行本地教学样本。\n' >&2
    exit 1
}

# 1. 参数数量检查（仅接受 1 或 2 个参数）
if [[ $# -lt 1 || $# -gt 2 ]]; then
    usage
fi

readonly TARGET="$1"
RUN_MODE="false"

if [[ $# -eq 2 ]]; then
    if [[ "$2" == "--run" ]]; then
        RUN_MODE="true"
    else
        usage
    fi
fi

# 2. 文件存在性与可读性校验
if [[ ! -f "$TARGET" || ! -r "$TARGET" ]]; then
    printf '[ERROR] 文件不存在或不可读: %s\n' "$TARGET" >&2
    exit 2
fi

# 3. 只读静态侦察（不执行目标程序）
log_info "目标文件权限与大小:"
ls -lh -- "$TARGET" >&2

log_info "SHA-256 指纹:"
sha256sum -- "$TARGET" >&2

log_info "文件类型识别 (file):"
FILE_INFO="$(file -b -- "$TARGET")"
printf '  %s\n' "$FILE_INFO" >&2

# 确认确为 ELF 文件后再调用 readelf 提取架构与入口点信息
if [[ "$FILE_INFO" == ELF* ]]; then
    log_info "ELF 文件头关键字段 (readelf -h):"
    readelf -h -- "$TARGET" | grep -E 'Class:|Type:|Machine:|Entry point' >&2
fi

# 抽样检索长度 >= 8 的 ASCII 字符串，避免无匹配时因 set -e 意外退出
log_info "静态可打印字符串抽样 (strings -n 8):"
strings -n 8 -- "$TARGET" | grep -E 'Welcome|DEMO_TOKEN' >&2 || log_info "未命中预设关键词"

# 4. 可选动态执行（仅限已确认安全的隔离教学环境）
if [[ "$RUN_MODE" == "true" ]]; then
    if [[ ! -x "$TARGET" ]]; then
        log_info "检测到缺少执行权限，仅对当前用户授予执行位 (chmod u+x)"
        chmod u+x -- "$TARGET"
    fi

    # 规范化相对路径，防止当前目录文件缺少 ./ 前缀导致无法执行
    EXEC_PATH="$TARGET"
    if [[ "$EXEC_PATH" != */* ]]; then
        EXEC_PATH="./$EXEC_PATH"
    fi

    log_info "在 5 秒超时限制下运行本地样本..."
    RAW_OUTPUT="$(timeout 5 "$EXEC_PATH")"
    printf '%s\n' "$RAW_OUTPUT" >&2

    # 仅将提取出的结构化结果输出到 stdout，方便后续脚本或管道复用
    printf '%s\n' "$RAW_OUTPUT" | grep -oE 'DEMO_TOKEN\{[^}]+\}'
else
    log_info "静态初筛完成（未执行目标文件；如需运行请附加 --run 参数）"
fi
```

### 3. 实测静态模式与动态捕获模式

授予脚本本身可执行权限，并分别运行只读静态初筛与动态管道捕获：

```bash
# 为分析脚本授予当前用户执行权
chmod u+x analyze_elf.sh

# 模式 A：默认安全只读静态初筛（不会执行 run_demo）
./analyze_elf.sh ./run_demo

# 模式 B：在隔离教学环境中显式启用 --run，并用命令替换仅捕获 stdout 结果
TOKEN="$(./analyze_elf.sh ./run_demo --run)"
printf 'STDOUT 捕获结果: %s\n' "$TOKEN"
```

两条命令在 Ubuntu 24.04 x86-64 环境下的输出边界对比如下：

- **模式 A（默认只读静态初筛）**：依次输出权限、SHA-256、`file`、`readelf -h` 与 `strings` 抽样（与下方模式 B 的前 14 行完全一致）后即安全退出，既不会修改权限也不会运行 `./run_demo`，其输出末尾为：

```text
[INFO] 静态初筛完成（未执行目标文件；如需运行请附加 --run 参数）
```

- **模式 B（显式启用 `--run` 并捕获 `stdout`）**：完整实测输出如下（所有 `[INFO]` 诊断信息均输出到 `stderr`，最终令牌通过 `stdout` 干净地捕获进 `TOKEN` 变量）：

```text
[INFO] 目标文件权限与大小:
-rw-rw-r-- 1 just just 16K Dec  5 08:42 ./run_demo
[INFO] SHA-256 指纹:
99c8808a1bfea831873f095476f5079516df752a67b650662d7389f3e2ca5d8b  ./run_demo
[INFO] 文件类型识别 (file):
  ELF 64-bit LSB pie executable, x86-64, version 1 (SYSV), dynamically linked, interpreter /lib64/ld-linux-x86-64.so.2, BuildID[sha1]=faebe961231859f1e5b1681bc03df979fc609b19, for GNU/Linux 3.2.0, not stripped
[INFO] ELF 文件头关键字段 (readelf -h):
  Class:                             ELF64
  Type:                              DYN (Position-Independent Executable file)
  Machine:                           Advanced Micro Devices X86-64
  Entry point address:               0x1060
[INFO] 静态可打印字符串抽样 (strings -n 8):
Welcome to the local ELF execution lab!
Result marker: DEMO_TOKEN{bash_pipeline_verified}
[INFO] 检测到缺少执行权限，仅对当前用户授予执行位 (chmod u+x)
[INFO] 在 5 秒超时限制下运行本地样本...
Welcome to the local ELF execution lab!
Result marker: DEMO_TOKEN{bash_pipeline_verified}
STDOUT 捕获结果: DEMO_TOKEN{bash_pipeline_verified}
```

> [!TIP]
> **逆向视角衔接**：留意上方只读静态初筛中的 `strings -n 8` 输出——在真正执行 `run_demo` 之前，未加密的明文提示就已经暴露在 ELF 的 `.rodata` 只读数据节中了。这也是为什么在面对任何陌生二进制文件时，先做 `file` + `readelf` + `strings` 静态分析既安全又高效。

---

## 四、安全红线与脚本排错避坑

编写自动化逆向分析脚本时，有两个极易被忽视却后果严重的安全与可靠性陷阱：

> [!WARNING]
> **常见坑点与安全红线**：
> 1. **绝对不要把 CTF 的“直接执行习惯”带到真实未知样本分析中**：公开合法靶场（如 picoCTF、pwn.college）的样本是受控教学程序，但真实安全响应中遇到的未知 ELF 可能是恶意程序。对任何不可信二进制，严禁在宿主机直接 `chmod +x && ./sample`，必须置于断网隔离虚拟机（配合快照回滚）或受限容器中，并始终先完成只读静态侦察。
> 2. **小心 `set -e` 与 `grep` 的联动退出**：`grep` 在**未匹配到任何行**时会返回退出码 `1`。如果在开启 `set -euo pipefail` 的脚本中直接写 `strings ... | grep '关键词'` 而没有追加 `|| true` 或兜底提示，脚本会在“没找到关键词”这一正常情况下直接中止。
> 3. **禁止对未知文件名或输出使用 `eval`**：将外部样本输出或文件名传给 `eval` 会引入命令执行风险，应始终用参数数组、双引号变量与 `printf '%s\n'` 安全处理数据。

---

## 课后动手小练习

### 练习 1：理解 `set -euo pipefail` 的三项保护

如果在脚本中仅写了 `set -e` 而没有加 `-o pipefail`，当执行 `false | true` 或 `strings missing_file | wc -l` 时，管道的整体退出状态码会是多少？为什么分析脚本必须同时启用 `-o pipefail`？

<details><summary>点击查看参考答案与解析</summary>

- **未启用 `-o pipefail` 时，整条管道的退出状态码为 `0`**：Bash 默认只以管道中最后一条命令的退出状态作为整体结果。在 `false | true` 与 `strings missing_file | wc -l` 中，尽管前序命令（`false` 或读取不存在文件的 `strings`）均返回了非零错误码 `1`，但末尾的 `true` 以及在空输入下运行的 `wc -l` 都正常执行并返回 `0`，从而掩盖了前序错误，连 `set -e` 也不会触发中止。
- **启用 `-o pipefail` 后，整条管道会返回非零错误码（上述两例均为 `1`）**：只要管道内任意环节返回非零状态，Bash 就会返回最右侧失败命令的退出码，配合 `set -e` 立即中止脚本，防止分析脚本基于残缺数据继续执行。

</details>

### 练习 2：为什么静态侦察优先于动态执行？

在我们的 `analyze_elf.sh` 脚本中，即便没有传入 `--run` 参数，静态阶段也已经获取了文件架构、入口点与明文字符串。请总结在真实逆向分析中坚持“默认静态初筛、按需隔离运行”的两条核心理由。

<details><summary>点击查看参考答案与解析</summary>

一是安全性：未知二进制文件在直接运行时可能修改系统状态或产生不可预期副作用，静态工具仅把文件当作普通字节流读取，可在零执行风险下评估目标属性。二是效率与兼容性：通过 `file` 与 `readelf` 可先确认目标架构（如 ARM 与 x86-64）与依赖库，避免盲目运行不兼容架构的二进制文件。

</details>

### 练习 3：扩展 `analyze_elf.sh` 支持动态库依赖检查

如果想在脚本的只读静态侦察阶段补充查看 ELF 依赖哪些动态共享库（例如 `libc.so.6`），在安全性上更推荐使用 `readelf -d "$TARGET" | grep NEEDED` 还是直接执行 `ldd "$TARGET"`？请简述原理。

<details><summary>点击查看参考答案与解析</summary>

更推荐使用 `readelf -d` 解析 ELF 动态节中的 `NEEDED` 条目，因为 `readelf` 完全属于只读静态解析器。而部分老旧或特定环境下的 `ldd` 实现可能会借助动态链接器间接加载目标可执行文件，对不可信样本存在额外安全风险，因此安全初筛应优先选择纯静态读取工具。

</details>

<!-- NEXT_STEP_NAV_START -->
---

> ⬅️ 上一课：[命令行标点符号与参数传递机制](./01-punctuation-on-the-command-line-picoctf-2022-09-file-run2.md) ｜ 📖 [本课目录](./README.md) ｜ ➡️ 下一课：[GDB 动态调试实战入门：用断点与跳转改写程序控制流](./03-intro-to-debugging-w-gdb-picoctf-2022-11-gdb-test-drive.md)
