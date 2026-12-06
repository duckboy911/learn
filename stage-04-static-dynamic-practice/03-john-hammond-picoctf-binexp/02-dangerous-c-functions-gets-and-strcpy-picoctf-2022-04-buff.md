# 危险 C 函数 gets 与 strcpy 边界隐患剖析（DANGEROUS C Functions gets & strcpy - PicoCTF 2022 #04 buffer-overflow0）

> 📍 **当前位置**：[首页](../../README.md) › [🧭 通关向导](../../LEARNING-PATH.md) › [阶段 4](../README.md) › [4.3 二进制安全实战（PicoCTF BinExp）](./README.md) › 第 2 / 10 课

> | 项目 | 内容 |
> | :--- | :--- |
> | **所属阶段** | [阶段 4：系统化静态/动态分析 + Windows PE/x64dbg 过渡 + 刷题通关](../README.md) |
> | **所属课程** | [4.3 John Hammond — PicoCTF 2022 Binary Exploitation](./README.md)（第 2 / 10 课） |
> | **原视频直达** | [DANGEROUS C Functions gets & strcpy (PicoCTF 2022 #04 buffer-overflow0)](https://www.youtube.com/watch?v=x19LMDmvh6U&list=PL1H1sBF1VAKUBfdObXv_MeS4s3n8qwgeU&index=2) |
> | **时长 / 章节范围** | 13:21（C 语言无界字符串函数风险、`SIGSEGV` 信号处理机制与编译期防护） |
> | **前置知识** | 阶段 1 C 语言数组与字符串、阶段 2 栈帧结构基础、本课程第 1 课 |
> | **资料溯源与严谨度** | 基于本集原视频元数据与对应核心逆向技术原理编写，原样本逐帧细节与偏移请对照原视频；本文严格采用软件安全与防御视角，不提供具体崩溃载荷，仅以安全 API 与编译期防护实验演示底层机理 |

---

## 本节学习目标

1. 从函数接口设计层面理解为什么 `gets()` 与无界 `strcpy()` 必然埋下**栈缓冲区边界越界（Stack Buffer Overflow）**隐患。
2. 掌握函数栈帧中局部缓冲区与控制流元数据相邻排布的概念模型，以及非法内存访问触发 `SIGSEGV` 信号与信号处理器的基本路径。
3. 学会使用 `nm`、`objdump` 等静态分析工具快速审计 ELF 可执行文件中是否导入了遗留高危 C 库函数。
4. 掌握 `fgets()` 与 `snprintf()` 等有界替代接口的正确用法，以及 GCC 现代编译期与运行期安全缓解选项的验证方法。

---

## 核心英文术语对照表

| 英文术语 | 中文含义 | 本课核心理解 |
| :--- | :--- | :--- |
| **Stack Buffer Overflow** | 栈缓冲区溢出 | 写入栈上局部数组的数据超出分配容量，进而覆盖相邻栈帧数据的内存安全缺陷 |
| **`gets`** | 无界标准输入读取函数 | 不接收目标缓冲区大小参数，持续读入直至换行符，因无法安全使用已于 C11 标准移除 |
| **`strcpy`** | 无界字符串拷贝函数 | 按字节复制直至遇到空终止符 `'\0'`，若调用方未先校验源串长度则极易发生越界写 |
| **Null Terminator (`'\0'`)** | 空字符终止符 | C 字符串用来标识结束的单字节零值；缺失该字节会导致后续字符串操作发生越界读 |
| **Stack Frame** | 函数栈帧 | 每次函数调用在运行栈上划分的独立区域，通常包含返回地址、旧帧指针与局部变量 |
| **Return Address** | 返回地址 | 调用方压入栈中的指令指针，函数执行完毕后 CPU 依据该地址恢复原控制流 |
| **`SIGSEGV` (Segmentation Fault)** | 段错误信号 | 进程尝试访问未映射或无权限的内存地址时，由操作系统内核投递的异常信号 |
| **Signal Handler** | 信号处理器 | 程序通过 `signal()` 或 `sigaction()` 注册的回调函数，用于捕获并响应特定系统信号 |
| **Stack Canary** | 栈金丝雀（栈哨兵） | 编译器插在局部缓冲区与返回地址之间的随机校验值，用于在函数返回前拦截栈破坏 |
| **AddressSanitizer (ASan)** | 地址消毒器 | GCC/Clang 内置的动态内存检测工具，可在测试阶段精准捕获栈、堆与全局缓冲区越界 |

---

## 一、无界函数 `gets` 与 `strcpy` 的缺陷原理及 `buffer-overflow0` 机理

C 语言将内存管理的全部信任交给了程序员，而早期标准库中的 `gets(char *s)` 与 `strcpy(char *dst, const char *src)` 在 API 签名层面**根本没有要求传入目标缓冲区的最大容量**。当外部输入长度不受约束时，这类函数会不断向高地址方向顺序写入字节，直接越过局部数组边界，造成典型的**内存边界错误**。

在 `buffer-overflow0` 这类入门级栈安全教学题中，核心缺陷并不仅仅是单一函数的越界，而是经典的**两级缓冲区长度不匹配（Two-Stage Size Mismatch）**叠加**自定义 `SIGSEGV` 信号处理**机制：

1. **外层较大缓冲 → 内层更小缓冲的未校验传播**：主函数先用无界读取函数把外部输入读入一个容量相对较大的栈缓冲区（例如概念上的 `outer_buf[100]`），随后未检查字符串长度，直接把指针传给内层辅助函数；内层函数又用无界 `strcpy()` 将其复制到容量明显更小的局部缓冲区（例如 `inner_buf[16]`）。即使输入尚未撑爆外层缓冲区，只要长度超过内层缓冲容量，就会在内层栈帧中立刻发生越界写入，破坏相邻保存的旧帧指针或返回地址。
2. **自定义 `SIGSEGV` 信号处理器接管异常**：程序在初始化阶段预先向操作系统注册了针对 `SIGSEGV`（段错误）信号的回调函数。当内层函数返回并尝试跳转至被破坏的返回地址时，CPU 触发非法内存访问，内核向进程投递 `SIGSEGV`，程序随即转向预设的信号处理器执行收尾逻辑，而非走默认的段错误崩溃退出流程。

下面通过概念化两级传播示意、栈帧结构图与最小 `sigaction` 语法分别直观呈现这两部分机理：

```text
[两级缓冲长度不匹配的数据传播路径（概念示意）]

stdin 不可信输入 ──(无界读入)──▶ main() 外层缓冲 outer_buf[较大容量，如 100 字节]
                                       │
                                       │ 直接传递指针，未校验 strlen(outer_buf) < sizeof(inner_buf)
                                       ▼
                              vuln_copy() 内层缓冲 inner_buf[较小容量，如 16 字节]
                                       │
                                       └──(无界 strcpy 越界写入)──▶ 覆盖相邻 Saved FP / Return Addr
```

```text
高地址  +----------------------------------+
        |     函数返回地址 (Return Addr)     |  <-- 越界持续写入最终触及的控制流元数据
        +----------------------------------+
        |     保存的旧帧指针 (Saved FP)      |
        +----------------------------------+
        |  [可选] 栈哨兵 (Stack Canary)      |  <-- 开启防护后用于函数返回前完整性校验
        +----------------------------------+
        |     局部字符缓冲区 inner_buf[N]    |  --> 无界拷贝从低地址向高地址顺序填充
低地址  +----------------------------------+
```

在 POSIX / Linux 系统中，注册自定义 `SIGSEGV` 信号处理器的最小安全语法如下（原课传统 C 代码常使用老式 `signal(SIGSEGV, handler)`，在现代工程中更推荐使用语义明确且跨平台一致的 `sigaction()`，且回调函数内只调用 `write()`、`_exit()` 等异步信号安全函数）：

```c
// 文件名：sigaction_demo.c（无害本地教学示例：演示注册自定义 SIGSEGV 信号处理器的最小语法）
// 编译命令：gcc -Wall -Wextra -Werror -std=c11 -O2 sigaction_demo.c -o sigaction_demo
#define _POSIX_C_SOURCE 200809L
#include <signal.h>
#include <unistd.h>

static void segv_handler(int sig) {
    (void)sig;
    const char msg[] = "[INFO] Caught SIGSEGV in custom handler.\n";
    ssize_t unused = write(STDERR_FILENO, msg, sizeof(msg) - 1);
    (void)unused;
    _exit(128 + SIGSEGV);
}

int main(void) {
    struct sigaction sa;
    sa.sa_handler = segv_handler;
    sigemptyset(&sa.sa_mask);
    sa.sa_flags = 0;

    if (sigaction(SIGSEGV, &sa, NULL) != 0) {
        return 1;
    }
    const char ok[] = "[OK] Custom SIGSEGV handler registered safely.\n";
    ssize_t unused = write(STDOUT_FILENO, ok, sizeof(ok) - 1);
    (void)unused;
    return 0;
}
```

```mermaid
flowchart LR
    A["调用 gets 或无界 strcpy"] --> B["写入数据超出局部缓冲区容量"]
    B --> C["相邻栈帧元数据被破坏"]
    C --> D{"是否启用栈哨兵防护"}
    D -- "已启用 Stack Canary" --> E["校验失败并调用 __stack_chk_fail 安全终止"]
    D -- "未启用防护" --> F["返回阶段跳转到无效地址"]
    F --> G["内核投递 SIGSEGV 信号并进入信号处理逻辑"]
```

> [!TIP]
> **逆向视角衔接：用导入符号表秒筛高危内存函数**
> 在缺乏源码的二进制审计中，将 ELF 拖入 Ghidra 的 **Symbol Tree -> Imports**，或在终端执行 `nm -u` / `objdump -T`，第一时间排查是否存在 `gets`、`strcpy`、`strcat`、`sprintf` 等无界 API，是定位缓冲区边界风险最高效的静态分诊手段。

---

## 二、安全替代接口与编译期/运行期缓解实验

在现代 C 安全工程实践中，修复此类隐患必须做到“**API 有界替换 + 显式截断检查 + 编译器加固**”三管齐下。下面这份完全安全的本地 C 示例展示了如何用 `fgets()` 替代 `gets()`、用 `snprintf()` 替代无界 `strcpy()`，并在编译期开启栈哨兵与源强化检查。

```c
// 文件名：safe_copy_demo.c
// 编译命令：gcc -Wall -Wextra -Werror -std=c11 -O2 -fstack-protector-strong -D_FORTIFY_SOURCE=2 safe_copy_demo.c -o safe_copy_demo
#include <stdio.h>
#include <string.h>

// 使用目标缓冲区容量参数与 snprintf 执行有界拷贝，并显式区分完整拷贝与安全截断
static int copy_label_safely(char *dst, size_t dst_size, const char *src) {
    if (dst == NULL || src == NULL || dst_size == 0) {
        return -1;
    }

    int needed = snprintf(dst, dst_size, "%s", src);
    if (needed < 0) {
        return -1; // 格式化过程发生内部错误
    }
    if ((size_t)needed >= dst_size) {
        return 1; // 数据已按容量上限安全截断，且保证末尾写入 '\0'
    }
    return 0; // 完整拷贝且未发生截断
}

int main(void) {
    char input[64];
    char label[16];

    printf("Enter a label: ");
    // 使用 fgets 严格限制读取字节数，彻底替代已在 C11 移除的 gets
    if (fgets(input, sizeof(input), stdin) == NULL) {
        return 1;
    }
    // 安全剥离行尾可能附带的换行符
    input[strcspn(input, "\n")] = '\0';

    int status = copy_label_safely(label, sizeof(label), input);
    if (status == 0) {
        printf("[OK] Stored label: \"%s\"\n", label);
    } else if (status == 1) {
        printf("[TRUNCATED] Input exceeded %zu bytes; safely stored: \"%s\"\n",
               sizeof(label) - 1, label);
    } else {
        printf("[ERROR] Copy failed.\n");
    }
    return 0;
}
```

### 本地编译、功能测试与静态符号审计输出

在 Linux 终端开启现代安全编译选项，测试常规输入与超长标签的受控截断行为，并同时用 `nm -u` 与 `objdump -T` 检查动态导入符号（即使目标文件后续被 `strip` 剥离了本地符号表，动态符号表仍完整可见）：

```bash
gcc -Wall -Wextra -Werror -std=c11 -O2 -fstack-protector-strong -D_FORTIFY_SOURCE=2 \
    safe_copy_demo.c -o safe_copy_demo
printf "demo_tag\n" | ./safe_copy_demo
printf "example_long_module_name\n" | ./safe_copy_demo
nm -u safe_copy_demo | grep -E "fgets|snprintf|stack_chk"
objdump -T safe_copy_demo | grep -E "fgets|snprintf|stack_chk"
```

终端输出示例：

```text
Enter a label: [OK] Stored label: "demo_tag"
Enter a label: [TRUNCATED] Input exceeded 15 bytes; safely stored: "example_long_mo"
                 U fgets@GLIBC_2.2.5
                 U snprintf@GLIBC_2.2.5
                 U __stack_chk_fail@GLIBC_2.4
0000000000000000      DF *UND*	0000000000000000 (GLIBC_2.4)  __stack_chk_fail
0000000000000000      DF *UND*	0000000000000000 (GLIBC_2.2.5) snprintf
0000000000000000      DF *UND*	0000000000000000 (GLIBC_2.2.5) fgets
```

可以看到，超长文本被优雅截断并强制保留了末尾空字符，同时 `nm -u` 与 `objdump -T`（其中 `DF *UND*` 表示来自共享库的未定义动态函数）均清晰显示编译器已自动织入 `__stack_chk_fail` 栈哨兵检测符号，且程序中未导入 `gets` 或无界 `strcpy`。

### 测试期动态越界审计：使用 AddressSanitizer (`-fsanitize=address`) 实测

除了静态符号审计，研发与测试阶段最立竿见影的防线是在编译时启用 **AddressSanitizer（ASan）**。它会在局部数组两侧自动安插“红区（Redzone）”，一旦程序发生哪怕 1 字节的栈越界读/写，都能在测试阶段当场报错并给出源码行号。

先验证我们的安全版本 `safe_copy_demo.c` 在 ASan 下输入超长字符串时依然零报错：

```bash
gcc -Wall -Wextra -Werror -std=c11 -O1 -g -fsanitize=address -fno-omit-frame-pointer \
    safe_copy_demo.c -o safe_copy_asan
printf "example_long_module_name\n" | ./safe_copy_asan
```

输出为：

```text
Enter a label: [TRUNCATED] Input exceeded 15 bytes; safely stored: "example_long_mo"
```

作为对比，下面用一段极短的局部反例验证：**盲目使用 `strncpy()` 且忘记手动补写 `'\0'` 会如何在 ASan 下立刻暴露栈越界读缺陷**（无害本地调试实验，仅用于演示 ASan 诊断机制）：

```c
// 文件名：asan_strncpy_pitfall.c（反例教学：演示 strncpy 遗漏 '\0' 被 ASan 捕获）
#include <stdio.h>
#include <string.h>

int main(void) {
    char dst[8];
    const char *src = "0123456789";
    /* 缺陷：src 长度 >= sizeof(dst)，strncpy 填满 8 字节后不会补写 '\0' */
    strncpy(dst, src, sizeof(dst));
    /* 后续按 C 字符串扫描 dst 时将冲出 8 字节栈边界触发越界读 */
    printf("len=%zu\n", strlen(dst));
    return 0;
}
```

开启 ASan 编译并运行（`-Wno-stringop-truncation` 仅用于抑制 GCC 自身就已给出的编译期截断警告，便于观察运行期拦截）：

```bash
gcc -O1 -g -fsanitize=address -fno-omit-frame-pointer -Wno-stringop-truncation \
    asan_strncpy_pitfall.c -o asan_strncpy_pitfall
./asan_strncpy_pitfall
```

ASan 会立即中止进程并精准定位到 `dst` 栈变量边界与源码行号（节选实测诊断）：

```text
==103889==ERROR: AddressSanitizer: stack-buffer-overflow on address ...
READ of size 9 at ... thread T0
    #0 ... in strlen ...
    #1 ... in main asan_strncpy_pitfall.c:10
  This frame has 1 object(s):
    [32, 40) 'dst' (line 5) <== Memory access at offset 40 overflows this variable
SUMMARY: AddressSanitizer: stack-buffer-overflow ... in strlen
```

将上述 `strncpy` 替换为显式限制精度的 `snprintf(dst, sizeof(dst), "%.*s", (int)(sizeof(dst) - 1), src)`（或在普通非常量源串上检查 `snprintf(dst, sizeof(dst), "%s", src)` 返回值）后再次编译运行，ASan 告警立即清零，程序安全输出 `len=7`。

### 现代 Linux 编译期与运行期核心防御矩阵

| 缓解机制 | 典型开启参数 | 核心防御作用 |
| :--- | :--- | :--- |
| **Stack Canary** | `-fstack-protector-strong` | 在函数返回前验证栈哨兵完整性，阻断连续覆盖返回地址 |
| **NX / DEP** | 默认开启（栈不可执行） | 标记栈与堆内存页为不可执行，防止直接把栈数据当作指令运行 |
| **ASLR / PIE** | `-fPIE -pie`（配合系统随机化） | 随机化进程代码段、栈、堆与共享库基址，增加固定地址定位难度 |
| **Fortify & ASan** | `-O2 -D_FORTIFY_SOURCE=2` / `-fsanitize=address` | 在编译期/测试期自动注入缓冲区边界检查，提前暴露内存越界缺陷 |

> [!WARNING]
> **常见坑点与避坑指南：不要盲目用 `strncpy()` 直接替代 `strcpy()`**
> 许多初学者会把 `strcpy(dst, src)` 机械改写成 `strncpy(dst, src, sizeof(dst))`，但当源字符串长度大于或等于 `sizeof(dst)` 时，**`strncpy()` 不会在末尾补写 `'\0'`**，从而埋下后续越界读隐患。在跨平台标准 C 中，更稳妥的做法是使用 `snprintf(dst, sizeof(dst), "%s", src)` 并检查返回值，或采用显式长度校验的封装函数。

---

## 课后动手小练习

### 练习 1：为何 C11 标准选择彻底移除 `gets()`？
从函数参数设计与调用者契约的角度思考：为什么标准委员会不是仅仅“建议谨慎使用 `gets()`”，而是先在 C99 TC3（2007）中弃用、最终在 C11 将其彻底移除？

<details><summary>点击查看参考答案与解析</summary>

`gets(char *s)` 的函数原型只接收目标指针而没有任何容量上限参数，且其输入源是外部不可控的标准输入流。只要程序无法在运行前保证输入流总长度永远短于缓冲区，调用方在逻辑上就不可能编写出绝对安全的 `gets()` 调用代码，因此从接口层面无法修补，只能以显式传入容量的 `fgets()` 等安全接口替代。

</details>

### 练习 2：静态符号审计中的 `__stack_chk_fail` 含义
在逆向或蓝队代码审计中，当你对一个 ELF 文件执行 `nm -u` 发现存在 `__stack_chk_fail`，但未发现 `gets` 或 `strcpy` 时，这对评估该二进制文件的防御基线意味着什么？

<details><summary>点击查看参考答案与解析</summary>

`__stack_chk_fail` 的存在表明该二进制在编译阶段启用了栈哨兵（Stack Canary）保护，一旦关键栈帧中的局部缓冲区发生连续越界写入，函数返回前的校验指令会主动触发异常终止以阻断控制流劫持。同时未导入遗留无界函数降低了明显的高危面，但仍需结合源码或反编译核查 `memcpy`、循环索引等自定义边界逻辑是否严谨。

</details>

### 练习 3：动手实操——用 `objdump -T` 与 ASan 验证有界拷贝修复
请在 `/tmp` 临时目录中完成以下三步本地防御验证实验（完成后记得删除临时文件）：
1. 按第二节代码分别编译 `safe_copy_demo.c`（带 `-fstack-protector-strong`）与 `asan_strncpy_pitfall.c`（带 `-fsanitize=address -g`）；
2. 对 `safe_copy_demo` 执行 `strip --strip-all` 模拟无符号发布包后，分别对比 `nm -u` 与 `objdump -T` 的输出差异，验证哪个命令在剥离本地符号后仍能稳定列出外部动态函数；
3. 将 `asan_strncpy_pitfall.c` 中的 `strncpy` 修复为 `snprintf(dst, sizeof(dst), "%.*s", (int)(sizeof(dst) - 1), src)`（或手工在末位补 `'\0'`），重新用 `-fsanitize=address` 编译运行并确认 `stack-buffer-overflow` 诊断彻底消失。

<details><summary>点击查看参考答案与解析</summary>

参考命令如下：

```bash
# 1. 编译安全版本并剥离本地符号，对比 nm -u 与 objdump -T
gcc -Wall -Wextra -Werror -std=c11 -O2 -fstack-protector-strong safe_copy_demo.c -o /tmp/safe_demo
strip --strip-all /tmp/safe_demo
nm -u /tmp/safe_demo || true                    # 提示 no symbols（无法读取已剥离的 .symtab）
objdump -T /tmp/safe_demo | grep -E "fgets|snprintf|stack_chk"  # 读取 .dynsym，仍完整可见

# 2. 将 asan_strncpy_pitfall.c 中的 strncpy 改为 snprintf(dst, sizeof(dst), "%.*s", (int)(sizeof(dst) - 1), src) 后重新检测
gcc -Wall -Wextra -Werror -std=c11 -O1 -g -fsanitize=address -fno-omit-frame-pointer \
    asan_strncpy_pitfall.c -o /tmp/asan_fixed
/tmp/asan_fixed   # 预期安全输出 len=7，且 ASan 零报错

# 3. 清理临时文件
rm -f /tmp/safe_demo /tmp/asan_fixed
```

**关键收获**：
- 实际二进制审计面对的往往是 `stripped` 发行版程序，因此使用 `objdump -T`（或 `nm -D -u`、`readelf --dyn-syms`）读取 `.dynsym` 动态符号表比单纯 `nm -u` 更可靠；
- AddressSanitizer（`-fsanitize=address`）能在研发测试阶段把隐蔽的 `'\0'` 缺失、两级缓冲区尺寸不匹配与 off-by-one 越界拦截在发布之前。

</details>

<!-- NEXT_STEP_NAV_START -->
---

> ⬅️ 上一课：[PicoCTF 2022 启航与基础文件输入校验逻辑剖析](./01-picoctf-2022-01-welcome-and-basic-file-exploit.md) ｜ 📖 [本课目录](./README.md) ｜ ➡️ 下一课：[PrintNightmare 漏洞与 CVE 情报检索入门](./03-printnightmare-cve-picoctf-2022-06.md)
