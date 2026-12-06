# Bomb Lab 第六关前导（上）：结构体内存布局、对齐填充与字段逆向重构（2013 Day2 P4: Intro to REing Software - Phase 6 Introduction）

> 📍 **当前位置**：[首页](../../README.md) › [🧭 通关向导](../../LEARNING-PATH.md) › [阶段 4](../README.md) › [4.4 经典软件逆向方法论（OST 2013）](./README.md) › 第 19 / 24 课

> | 项目 | 内容 |
> | :--- | :--- |
> | **所属阶段** | [阶段 4：系统化静态/动态分析 + Windows PE/x64dbg 过渡 + 刷题通关](../README.md) |
> | **所属课程** | [4.4 OST — Intro Reverse Engineering Software](./README.md)（第 19 / 24 课） |
> | **原视频 / 课程直达链接** | [2013 Day2 P4: Intro to REing Software - Phase 6 Introduction](https://www.youtube.com/watch?v=4D9Key2Txuc&list=PLUFkSN0XLZ-nXcDG89jS9iqKBnNHmz7Qw&index=19)（YouTube · OpenSecurityTraining2，20:50） |
> | **时长 / 章节范围** | 20:50（Day 2 第 4 讲：Bomb Lab Phase 6 前导——C 结构体内存布局与静态重构） |
> | **前置知识** | Intel x86 寄存器与内存寻址模式（基址+偏移）、指针与数组基础、第 18 课《Phase 5 Walkthrough》 |
> | **资料溯源与严谨度标注** | 基于本集原视频元数据与对应核心逆向技术原理编写，原样本逐帧细节与偏移请对照原视频；文中实操代码为本地自编译等价教学示例 `struct_layout_demo.c`（Ubuntu 24.04，GCC 13.3 实测 32 位与 64 位反汇编对照），不捏造原样本偏移或通关口令 |

> [!NOTE]
> **架构与工具演进提示**：OpenSecurityTraining 2013 原课基于 **32 位 x86**（`EAX/ESP/EBP`、`cdecl`/`stdcall`、4 字节指针）与经典 **IDA Pro** 演示结构体的静态还原流程。本教材在忠实保留原课逆向方法论的同时，补充现代 **64 位 x86-64**（`RAX/RDI/RSP`、8 字节指针与对齐差异）及 **Ghidra** 类型重构视角，助你平滑过渡到当代逆向环境。

## 本节学习目标

学完本课后，你将能够：

1. 理解为什么 Bomb Lab **Phase 6** 会引入复合数据结构，并能在反汇编中一眼区分**扁平数组访问**与**结构体成员访问**的寻址特征。
2. 掌握 C 语言结构体的**内存顺序排布**与**自然对齐（Alignment）及填充字节（Padding）**规则，准确解释 32 位与 64 位平台上相同结构体的大小差异。
3. 能够仅凭汇编中的基址加常量偏移（如 `[edx+0x4]`、`[rdi+0x8]`）及操作数宽度（`BYTE`/`WORD`/`DWORD`/`QWORD`），反向推导出缺失源码的结构体成员表。
4. 熟练掌握在 **IDA Pro** 与 **Ghidra** 中创建自定义结构体、将其绑定到寄存器/变量并还原高可读性 `ptr->field` 语义的标准操作流程。

## 核心英文术语对照表

| 英文术语 | 中文含义 | 本课核心理解 |
| :--- | :--- | :--- |
| **Structure (`struct`)** | 结构体 | 将不同类型字段打包在连续内存块中的复合数据类型，编译后退化为“基址 + 常量偏移” |
| **Field / Member Offset** | 字段偏移 | 结构体某成员首地址相对结构体起始地址的字节距离，如 `+0x0`、`+0x4`、`+0x8` |
| **Memory Alignment** | 内存对齐 | CPU 与 ABI 要求特定宽度数据落在其对齐边界（如 4 或 8 字节整数倍）上的布局规则 |
| **Structure Padding** | 结构体填充字节 | 编译器为满足成员对齐与总长度对齐而在成员之间或末尾插入的未命名空洞字节 |
| **Base-Plus-Displacement** | 基址加偏移寻址 | 典型形式 `[reg + imm]`，是结构体指针解引用成员在 x86/x86-64 汇编中的最常见指纹 |
| **Operand Width** | 操作数宽度 | `BYTE`（1B）、`WORD`（2B）、`DWORD`（4B）、`QWORD`（8B），用于反推结构体成员的数据类型 |
| **Self-Referential Struct** | 自引用结构体 | 包含指向同类型结构体指针成员（如 `next`）的结构体，是链表与树节点的底层基础 |
| **Type Reconstruction** | 类型重构 | 逆向工程中根据指令访问模式在 IDA Pro / Ghidra 里恢复结构体定义与字段命名的过程 |
| **Pointer Stride** | 指针步长 | 结构体指针自增或数组下标换算时跨越的字节数，等于包含尾部填充在内的 `sizeof(Struct)` |
| **Static Data Segment (`.data`)** | 静态已初始化数据段 | 编译期预设初始值的全局结构体或节点实例常驻的内存段，是 Phase 6 静态侦察的重要入口 |

## 一、为什么 Phase 6 必须先攻克“结构体”：从平面数组到复合对象

在 OST 课程的前五个 Bomb Lab 阶段中，程序处理的数据大多属于“扁平形态”：单字符串（Phase 1）、定长整数数组（Phase 2）、分支标量（Phase 3）、递归标量参数（Phase 4）与字符查表映射（Phase 5）。而迈入收官关卡 **Phase 6** 后，程序的复杂度核心来自**复合数据结构（`struct`）与指针组织关系**——原课因此专门安排了两节前导课（Part 4 与 Part 5）系统拆解结构体与链表机理，再进入完整复盘。

在高级语言里，结构体拥有清晰的字段名与类型声明；但一旦经过编译器翻译为机器码，**字段名与类型信息就会在无符号二进制中彻底蒸发**，只剩下一块连续的原始字节与一组围绕同一基址寄存器的常量偏移读写指令。逆向分析师的核心任务，就是沿着以下闭环把“裸偏移”重新升维为“结构体语义”：

```mermaid
flowchart TD
    A["1. 发现同一基址寄存器出现多个常量偏移访问"] --> B["2. 依据指令操作数宽度推导各成员字节大小"]
    B --> C["3. 核对成员间隙与指针步长识别对齐填充"]
    C --> D["4. 在 IDA Pro 或 Ghidra 中定义自定义结构体"]
    D --> E["5. 将结构体类型应用回基址寄存器与栈变量"]
    E --> F["6. 反汇编与反编译视图自动还原结构体成员语义"]
```

### 一眼分辨“扁平数组”与“结构体成员”

在阅读陌生汇编时，可依据寻址模式中的**变址项与常量项**快速定性：

- **扁平数组访问**：偏移量随循环索引寄存器线性变化，呈现 `[base + idx*scale]` 形态（如 `mov eax, [esi + ecx*4]`），所有元素宽度一致。
- **单结构体成员访问**：以固定基址寄存器配合**多个不同常量偏移**访问，呈现 `[base + 0x0]`、`[base + 0x4]`、`[base + 0x6]`、`[base + 0x8]` 形态，且不同偏移处的操作数宽度可能各不相同（如同时出现 `BYTE PTR`、`WORD PTR`、`DWORD PTR` 或 `QWORD PTR`）。
- **结构体数组访问**：结合了两者特征，表现为“先按 `index * sizeof(Struct)` 计算对象首址，再按 `+ field_offset` 读取具体字段”。

> [!TIP]
> **逆向视角衔接**：在真实软件（如 PE 文件头解析器、网络协议数据包句柄、游戏实体对象）与恶意样本配置块中，几乎所有核心业务状态都封装在结构体里。只要你养成“看到 `[reg+imm]` 簇集访问就立刻建结构体”的习惯，后续读复杂控制流和反编译伪代码的效率会成倍提升。

## 二、结构体内存布局、自然对齐与 32/64 位实测对照

为什么明明只声明了 4 字节 `int`、2 字节 `short` 和 1 字节 `char`，下一个指针成员却不是从偏移 `+0x7` 开始，而是跳到了 `+0x8`？答案在于编译器默认遵循的**自然对齐（Natural Alignment）原则**：

1. **成员对齐**：每个成员的起始偏移量通常必须是其自身大小（或编译器最大对齐值）的整数倍。
2. **整体对齐**：结构体总大小 `sizeof(Struct)` 必须是其内部**最大对齐要求成员**对齐值的整数倍，必要时在末尾补齐填充字节（Tail Padding）。

下面用 ASCII 内存图直观对比同一个自引用结构体 `RecordNode` 在 **32 位 x86（OST 原课环境）** 与 **64 位 x86-64（现代 Linux/Windows 环境）** 中的真实字节布局：

```text
typedef struct RecordNode {
    int value;                // 4 字节 (对齐要求: 4)
    short tag;                // 2 字节 (对齐要求: 2)
    char active;              // 1 字节 (对齐要求: 1)
    struct RecordNode *next;  // 32位: 4字节(对齐4) | 64位: 8字节(对齐8)
} RecordNode;

[32 位 x86 内存布局: sizeof(RecordNode) = 12 字节]
偏移:   +0x0   +0x1   +0x2   +0x3 | +0x4   +0x5 | +0x6 | +0x7 | +0x8   +0x9   +0xA   +0xB
内容:  [         value (4B)       |   tag (2B)  |act(1)| PAD  |        next 指针 (4B)      ]

[64 位 x86-64 内存布局: sizeof(RecordNode) = 16 字节]
偏移:   +0x0   +0x1   +0x2   +0x3 | +0x4   +0x5 | +0x6 | +0x7 | +0x8         ...         +0xF
内容:  [         value (4B)       |   tag (2B)  |act(1)| PAD  |          next 指针 (8B)       ]
```

### 本地等价教学实验与双架构反汇编实测

下面编写最小无害的本地教学程序 `struct_layout_demo.c`，显式打印结构体总大小与各字段偏移，并让函数 `summarize_record` 访问结构体内的全部字段：

```c
/* struct_layout_demo.c：演示结构体字段偏移、对齐填充与跨架构汇编特征 */
#include <stddef.h>
#include <stdio.h>

typedef struct RecordNode {
    int value;                  /* 偏移 +0x0：4 字节有符号整型载荷 */
    short tag;                  /* 偏移 +0x4：2 字节有符号短整型标签 */
    char active;                /* 偏移 +0x6：1 字节状态标志位（+0x7 为对齐填充） */
    struct RecordNode *next;    /* 偏移 +0x8：自引用指针（32位占 4B，64位占 8B） */
} RecordNode;

/* 禁止内联以便 objdump 独立展示结构体成员访问指令 */
__attribute__((noinline))
int summarize_record(const RecordNode *rec) {
    if (rec == NULL || rec->active == 0) {
        return -1;
    }
    int score = rec->value + (int)rec->tag;
    if (rec->next != NULL) {
        score += rec->next->value;
    }
    return score;
}

int main(void) {
    RecordNode n2 = { 200, 12, 1, NULL };
    RecordNode n1 = { 100, 5,  1, &n2 };

    printf("sizeof(RecordNode) = %zu\n", sizeof(RecordNode));
    printf("offsetof(value)  = %zu\n", offsetof(RecordNode, value));
    printf("offsetof(tag)    = %zu\n", offsetof(RecordNode, tag));
    printf("offsetof(active) = %zu\n", offsetof(RecordNode, active));
    printf("offsetof(next)   = %zu\n", offsetof(RecordNode, next));
    printf("summarize_record(&n1) = %d\n", summarize_record(&n1));
    return 0;
}
```

在 Linux x86-64 环境编译、运行并提取 `summarize_record` 的 Intel 语法反汇编：

```bash
# 编译 64 位可执行文件并查看运行结果与关键函数反汇编
gcc -O1 -fno-omit-frame-pointer -o struct_64 struct_layout_demo.c
./struct_64
objdump -d -M intel --disassemble=summarize_record struct_64
```

实测终端运行输出：

```text
sizeof(RecordNode) = 16
offsetof(value)  = 0
offsetof(tag)    = 4
offsetof(active) = 6
offsetof(next)   = 8
summarize_record(&n1) = 305
```

实测 **64 位 x86-64** 反汇编（System V ABI，首参 `rec` 经 `rdi` 传入）：

```asm
0000000000001169 <summarize_record>:
    1169: f3 0f 1e fa           endbr64                       ; CET 控制流着陆指令
    116d: 48 85 ff              test   rdi,rdi                ; 空指针守卫：检查 rec == NULL
    1170: 74 18                 je     118a                   ; 若为空则跳转返回 -1
    1172: 80 7f 06 00           cmp    BYTE PTR [rdi+0x6],0x0 ; 偏移 +0x6，宽度 1B -> char active
    1176: 74 18                 je     1190                   ; active == 0 时提前返回 -1
    1178: 0f bf 47 04           movsx  eax,WORD PTR [rdi+0x4] ; 偏移 +0x4，有符号扩展 2B -> short tag
    117c: 03 07                 add    eax,DWORD PTR [rdi]    ; 偏移 +0x0，宽度 4B -> int value
    117e: 48 8b 57 08           mov    rdx,QWORD PTR [rdi+0x8]; 偏移 +0x8，宽度 8B -> 64位指针 next
    1182: 48 85 d2              test   rdx,rdx                ; 检查 rec->next == NULL
    1185: 74 0e                 je     1195                   ; 指针为空则直接返回当前 score
    1187: 03 02                 add    eax,DWORD PTR [rdx]    ; 解引用 next->value（同结构偏移 +0x0）
    1189: c3                    ret                           ; 返回累加结果 EAX
    118a: b8 ff ff ff ff        mov    eax,0xffffffff         ; rec == NULL 时返回 -1
    118f: c3                    ret
    1190: b8 ff ff ff ff        mov    eax,0xffffffff         ; active == 0 时返回 -1
    1195: c3                    ret                           ; 复用此 ret 作为 rec->next == NULL 返回出口
```

再对照将同一 `summarize_record` 函数用 `gcc -m32 -O1 -fno-pic -fno-omit-frame-pointer -c` 编译后得到的 **32 位 x86** 实测反汇编（完美还原 OST 2013 原课风格，此时 `sizeof(RecordNode) == 12`；注：在 64 位 Linux 上若直接对包含 `<stdio.h>` 的完整 `struct_layout_demo.c` 执行 `-m32` 编译，需先安装 `gcc-multilib`，否则可去掉 `<stdio.h>` 与 `main()`，仅保留 `<stddef.h>`、`RecordNode` 与 `summarize_record` 即可无依赖生成 `.o` 目标文件）：

```asm
00000000 <summarize_record>:
   0: 55                    push   ebp                        ; 建立 32 位栈帧
   1: 89 e5                 mov    ebp,esp
   3: 8b 55 08              mov    edx,DWORD PTR [ebp+0x8]    ; cdecl：从栈上取出首参 rec 指针
   6: 85 d2                 test   edx,edx                    ; 检查 rec == NULL
   8: 74 17                 je     21                         ; 为空返回 -1
   a: 80 7a 06 00           cmp    BYTE PTR [edx+0x6],0x0     ; 偏移 +0x6，1 字节字段 active
   e: 74 18                 je     28
  10: 0f bf 42 04           movsx  eax,WORD PTR [edx+0x4]     ; 偏移 +0x4，有符号 2 字节字段 tag
  14: 03 02                 add    eax,DWORD PTR [edx]        ; 偏移 +0x0，4 字节字段 value
  16: 8b 52 08              mov    edx,DWORD PTR [edx+0x8]    ; 关键差异！32位指针仅读 4B (DWORD PTR)
  19: 85 d2                 test   edx,edx                    ; 检查 rec->next == NULL
  1b: 74 02                 je     1f
  1d: 03 02                 add    eax,DWORD PTR [edx]        ; 读 next->value（同一结构体的 +0x0）
  1f: 5d                    pop    ebp                        ; 恢复帧指针并返回
  20: c3                    ret
  21: b8 ff ff ff ff        mov    eax,0xffffffff             ; rec == NULL 分支：返回 -1
  26: eb f7                 jmp    1f                         ; 跳回 1f 恢复帧指针并返回
  28: b8 ff ff ff ff        mov    eax,0xffffffff             ; active == 0 分支：返回 -1
  2d: eb f0                 jmp    1f                         ; 跳回 1f 恢复帧指针并返回
```

仔细对比上面两段实测指令，你可以提炼出三条极高价值的逆向线索：
1. **符号性线索**：`movsx eax, WORD PTR [rdi+0x4]` 使用了有符号扩展指令 `movsx`（而非无符号 `movzx`），直接暴露了 `+0x4` 处字段是**有符号 `short`** 而非 `unsigned short`。
2. **对齐空洞线索**：指令访问了 `+0x6` 的 1 字节，紧接着跳到 `+0x8` 读取指针，`+0x7` 从未被读写——这正是典型的 1 字节对齐填充。
3. **自引用铁证**：从 `[rdi+0x8]` 取出新地址装入 `rdx` 后，紧接着又去读 `DWORD PTR [rdx]` 并与原结构体的 `[rdi]` 做同类加法运算，说明 `rdx` 极有可能指向一个**同构结构体节点**。

### 32 位 OST 原课与现代 64 位 / Ghidra 视角对照

| 对比维度 | OST 2013 原课（32 位 x86 `cdecl`） | 现代 Linux x86-64（System V） | 现代 Windows x64 / Ghidra 视角 |
| :--- | :--- | :--- | :--- |
| **结构体指针传参** | 通过 `[ebp+0x8]` 从栈读取 4B 指针 | 首参直接位于 `RDI`（8B 指针） | 首参直接位于 `RCX`（8B 指针） |
| **指针成员宽度** | `DWORD PTR`（4 字节，按 4B 对齐） | `QWORD PTR`（8 字节，按 8B 对齐） | `QWORD PTR`（8 字节，按 8B 对齐） |
| **类型重构入口** | IDA Pro `Structures` 视图（`Shift+F9`） | Ghidra `Data Type Manager` | Ghidra 反编译窗口右键 `Auto Create Structure` |
| **应用后可读性** | `[edx+RecordNode.next]` 显式偏移标注 | 反编译直接输出 `rec->next->value` | 反编译与汇编视图双向同步字段名 |

## 三、在 IDA Pro 与 Ghidra 中定义并应用自定义结构体

在 OST 2013 原课中，Frank Poz 反复强调：分析复杂关卡时**千万不要只靠脑子记住“+0x4 是标签、+0x8 是 next 指针”**，而应当立刻把发现固化到工具的类型系统里。以下是两款主流静态工具的标准操作对照：

1. **IDA Pro 经典步骤（对应原课演示）**：
   - 按 `Shift + F9` 打开 **Structures** 子窗口，按 `Ins` 新建结构体（例如命名为 `RecordNode`）。
   - 在结构体末尾行按 `D` 循环切换字段宽度（`db` 1B、`dw` 2B、`dd` 4B、`dq` 8B），为填充位留出占位字节并按 `N` 依次重命名 `value`、`tag`、`active`、`pad_7`、`next`。
   - 返回反汇编窗口（IDA View），把光标放到偏移量操作数（如 `[edx+8]`）上按 **`T`**，选择 `RecordNode.next`，整条指令随即变为可读的 `[edx+RecordNode.next]`。
2. **Ghidra 现代步骤（推荐日常使用）**：
   - 在左下角 **Data Type Manager** 中右键当前二进制节点，选择 `New -> Structure`，填入成员类型与偏移（支持直接勾选 `Align` 让 Ghidra 按目标 ABI 自动计算对齐填充）。
   - 在反编译（Decompile）窗口选中指针变量 `param_1`，按 **`Ctrl + L`**（Retype Variable）将其改为 `RecordNode *`，整段函数内的所有解引用会自动改写为 `param_1->value`、`param_1->next`。
   - 进阶技巧：若暂时还不确定完整结构体尺寸，可在 Ghidra 反编译窗口对指针变量右键点击 **`Auto Create Structure`**，让工具自动汇总当前函数内出现过的所有偏移量生成雏形，再手动精修字段名。

> [!TIP]
> **逆向视角衔接**：在分析 Bomb Lab Phase 6 或真实软件的静态配置节点时，不仅可以对函数局部变量应用结构体，还可以直接前往 `.data` 段，对静态初始化的全局节点首地址执行 `Apply Data Type`（IDA 中按 `Alt + Q`），让一整块原本晦涩的十六进制数据瞬间展开为清晰的字段键值对。

## 四、结构体逆向常见坑点与软件安全工程视角

从蓝队审计与软件安全工程角度看，结构体内存布局与偏移计算密切关联两类高层安全风险：

1. **内存布局假设错位导致的越界读写风险**：在跨平台或手动序列化/反序列化场景中，若开发者错误假设结构体内部无填充字节，或混淆 32 位与 64 位指针宽度直接按硬编码偏移拷贝内存，极易引发缓冲区越界读写与数据损坏；工程上应使用 `sizeof`、`offsetof` 或显式字段逐项编解码，而非盲目整块 `memcpy`。
2. **填充字节未初始化引发的信息泄漏风险**：编译器插入的 Padding 字节（如上例 `+0x7`）在逐字段赋值时可能保留栈上或堆上的历史残留数据；若将整块结构体直接跨信任边界发送（如内核向用户态返回数据或网络发包），可能意外泄露敏感内存地址。安全编码规范通常要求在构造此类结构体前先执行整块清零（如 `memset(&obj, 0, sizeof(obj))`）。

> [!WARNING]
> **常见坑点与避坑指南**：
> 1. **切勿把 `lea eax, [edx+0x8]` 当成内存读取**：`lea` 仅计算字段地址（相当于取 `&rec->next`），并不真正访问内存；只有 `mov`、`add`、`cmp` 等带方括号的指令才执行解引用。
> 2. **警惕编译器优化合并读写**：在 `-O2` 下，编译器可能用一条 8 字节指令同时初始化两个相邻的 4 字节字段，或重排成员读取顺序；此时应结合多处交叉引用（Xrefs）综合判断，而非只看单一基本块。

## 课后动手小练习

### 练习 1：根据汇编宽度反推结构体布局

假设在某 64 位 Linux 二进制中，观察到函数针对首参 `rdi` 执行了以下三条指令：`movzx eax, BYTE PTR [rdi]`、`mov edx, DWORD PTR [rdi+0x4]`、`mov rcx, QWORD PTR [rdi+0x8]`。请推断该结构体至少包含哪三个字段，并说明 `+0x1` 到 `+0x3` 之间最可能是什么。

<details><summary>点击查看参考答案与解析</summary>

1. 偏移 `+0x0` 处以无符号零扩展 `movzx` 读取 1 字节，对应 `unsigned char`（或 `uint8_t`）。
2. 偏移 `+0x4` 处读取 4 字节，对应 32 位整型（如 `int` 或 `uint32_t`）；因为 4 字节整型需要 4 字节对齐，所以 `+0x1` 至 `+0x3` 的 3 个字节大概率是编译器插入的**对齐填充字节（Padding）**（除非其他函数单独读写过这些偏移）。
3. 偏移 `+0x8` 处读取 8 字节，在 64 位平台对应 `uint64_t` / `long` 或 64 位指针，整个结构体大小至少为 16 字节。

</details>

### 练习 2：理解 32 位与 64 位结构体步长变化

如果将本课的 `RecordNode` 改成包含 4 个元素的结构体数组 `RecordNode arr[4]`，在 32 位 x86 与 64 位 x86-64 下，访问 `arr[i].value` 时地址步长分别是多少字节？若仅靠汇编观察元素地址差值，为何不能把“步长”直接等同于有效成员字节之和？

<details><summary>点击查看参考答案与解析</summary>

- 在 32 位 x86 下 `sizeof(RecordNode)` 为 12 字节，数组步长为 12；在 64 位 x86-64 下 `sizeof(RecordNode)` 为 16 字节，数组步长为 16。
- 因为结构体既可能包含成员间填充，也可能包含满足整体对齐要求的**尾部填充（Tail Padding）**，所以指针步长（即 `sizeof`）往往大于或等于所有显式成员有效字节之和。逆向时应以 `sizeof` 步长确定结构体总边界，再逐一填补内部已知字段与未知 Padding。

</details>

### 练习 3：识别结构体字段间的“自引用信号”

在静态浏览一段陌生汇编时，你看到指令 `mov rdx, QWORD PTR [rdi+0x8]` 后，紧接着程序对 `rdx` 也使用了完全相同的偏移集合（如 `[rdx+0x0]`、`[rdx+0x4]`、`[rdx+0x8]`）。这一现象说明了什么数据结构关系？

<details><summary>点击查看参考答案与解析</summary>

这表明偏移 `+0x8` 处存放的是指向**同类型结构体**的自引用指针（例如链表节点的 `next` 指针或树节点的子节点指针）。当进一步在循环中看到 `mov rdi, QWORD PTR [rdi+0x8]` 反复覆盖自身基址寄存器时，即可确认为典型的链表遍历结构——这也正是下一课《Phase 6 Introduction 2》的核心主角。

</details>

<!-- NEXT_STEP_NAV_START -->
---

> ⬅️ 上一课：[Bomb Lab 第五关完整复盘：查表加密逆推、栈缓冲区剖析与动静联合验证](./18-2013-day2-p3-intro-to-reing-software-phase-5-walkthrough.md) ｜ 📖 [本课目录](./README.md) ｜ ➡️ 下一课：[Bomb Lab 第六关前导（下）：链表指针追逐、节点重排与多阶段分析路线](./20-2013-day2-p5-intro-to-reing-software-phase-6-introduction.md)
