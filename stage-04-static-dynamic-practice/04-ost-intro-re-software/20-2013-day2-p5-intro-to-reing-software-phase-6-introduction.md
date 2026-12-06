# Bomb Lab 第六关前导（下）：链表指针追逐、节点重排与多阶段分析路线（2013 Day2 P5: Intro to REing Software - Phase 6 Introduction 2）

> 📍 **当前位置**：[首页](../../README.md) › [🧭 通关向导](../../LEARNING-PATH.md) › [阶段 4](../README.md) › [4.4 经典软件逆向方法论（OST 2013）](./README.md) › 第 20 / 24 课

> | 项目 | 内容 |
> | :--- | :--- |
> | **所属阶段** | [阶段 4：系统化静态/动态分析 + Windows PE/x64dbg 过渡 + 刷题通关](../README.md) |
> | **所属课程** | [4.4 OST — Intro Reverse Engineering Software](./README.md)（第 20 / 24 课） |
> | **原视频 / 课程直达链接** | [2013 Day2 P5: Intro to REing Software - Phase 6 Introduction 2](https://www.youtube.com/watch?v=iRbUmgGE44Y&list=PLUFkSN0XLZ-nXcDG89jS9iqKBnNHmz7Qw&index=20)（YouTube · OpenSecurityTraining2，27:47） |
> | **时长 / 章节范围** | 27:47（Day 2 第 5 讲：Bomb Lab Phase 6 前导续——链表遍历、指针重连与多阶段拆解策略） |
> | **前置知识** | 第 19 课《Phase 6 Introduction》结构体内存布局、指针数组、GDB/调试器基础内存检视命令 |
> | **资料溯源与严谨度标注** | 基于本集原视频元数据与对应核心逆向技术原理编写，原样本逐帧细节与偏移请对照原视频；文中实操代码为本地自编译等价教学示例 `list_relink_demo.c`（Ubuntu 24.04，GCC 13.3 + GDB 15.0 实测），不捏造原样本节点地址、数值或通关口令 |

> [!NOTE]
> **架构与工具演进提示**：OpenSecurityTraining 2013 原课基于 **32 位 x86**（`EAX/ESP/EBP`、`cdecl`/`stdcall`、4 字节指针）与经典 **IDA Pro** 讲解链表结构与 Phase 6 的整体控制流组织。本教材在保留原课方法论的基础上，同步给出 **64 位 x86-64**（8 字节指针）实测反汇编与 **Ghidra / GDB / x64dbg** 协同分析视角。

## 本节学习目标

学完本课后，你将能够：

1. 掌握**单向链表（Singly Linked List）**与**双向链表（Doubly Linked List）**在底层内存中的非连续排布特征，能从反汇编中迅速识别“指针追逐（Pointer Chasing）”循环指纹。
2. 读懂**指针数组（Array of Pointers）**与**原地链表重连（In-Place Relinking）**的典型汇编指令序列，明确尾节点 `NULL` 终止符写入的关键定位作用。
3. 掌握拆解 **Phase 6** 这类多阶段长函数的模块化分段策略：先按循环边界切分功能阶段，再用结构体与动静协同验证每段语义。
4. 能够结合 **GDB / x64dbg** 检查运行时的链表指针链与小端字节序布局，并从软件安全防御视角识别链表操作中的指针完整性风险。

## 核心英文术语对照表

| 英文术语 | 中文含义 | 本课核心理解 |
| :--- | :--- | :--- |
| **Singly Linked List** | 单向链表 | 每个节点仅含一个指向后继节点的 `next` 指针，尾节点以 `NULL`（`0x0`）收尾 |
| **Doubly Linked List** | 双向链表 | 每个节点同时持有 `prev` 与 `next` 指针，广泛应用于系统内核（如 Windows `LIST_ENTRY`） |
| **Head / Tail Pointer** | 头指针 / 尾指针 | 标识链表访问入口的起始指针，以及 `next == NULL` 的链表终点节点 |
| **Pointer Chasing** | 指针追逐 | 循环中反复通过 `cur = cur->next` 沿离散内存地址跳向下一节点的遍历模式 |
| **Pointer Array** | 指针数组 | 栈上或全局区连续存放多个节点地址的数组（如 `ListNode *ptrs[N]`），常用于辅助重排 |
| **In-Place Relinking** | 原地重连 | 不复制节点载荷数据，仅改写各节点 `next` 指针字段来重构逻辑次序的操作 |
| **NULL Terminator** | 空指针终止符 | 写入尾节点 `next` 成员的 `0x0`，防止链表遍历越界触发空指针异常或死循环 |
| **Nested Loop** | 嵌套循环 | 外层与内层双循环组合，在 Phase 6 中常用于输入唯一性校验或按索引步进寻址 |
| **Little-Endian Layout** | 小端字节序布局 | x86/x86-64 内存按低字节在低地址存放，调试器十六进制转储时需按字段宽度拆读 |
| **Dangling Pointer** | 悬垂指针 | 指向已释放或失效节点的旧指针，是链表删除与重排中最常见的内存安全隐患之一 |

## 一、自引用结构体与链表家族：单向链表 vs 双向链表

上一课我们剖析了 C 结构体的“基址 + 偏移”访问规律。当结构体中某个偏移位置存放的不再是普通整数，而是**指向另一个同构节点的内存地址**时，它就从孤立结构体演化成了**链表（Linked List）**。

与数组要求元素在内存中紧密相邻不同，链表节点可以分散在 `.data` 段、堆（Heap）甚至栈上任意合法地址，仅靠指针字段串联出逻辑顺序：

```text
单向链表内存示意图（64 位 x86-64：payload +0x0, id +0x4, next +0x8）

head
 │
 ▼
+-------------------------+      +-------------------------+      +-------------------------+
| [node2] 地址: 0x...8030 |      | [node1] 地址: 0x...8020 |      | [node4] 地址: 0x...8010 |
| +0x0 payload = 910      |      | +0x0 payload = 650      |      | +0x0 payload = 420      |
| +0x4 id      = 2        |      | +0x4 id      = 1        |      | +0x4 id      = 4        |
| +0x8 next    = 0x...8020|─────▶| +0x8 next    = 0x...8010|─────▶| +0x8 next    = 0x0(NULL)|
+-------------------------+      +-------------------------+      +-------------------------+
```

在静态反汇编视图里，数组、单向链表与双向链表呈现出截然不同的指令指纹：

| 数据结构 | 内存连续性 | 典型推进指令（32 位 / 64 位） | 终止判断指纹 | 常见实战场景 |
| :--- | :--- | :--- | :--- | :--- |
| **定长数组** | 严格连续 | `add esi, 4` 或 `[base + idx*4]` | 计数器 `cmp ecx, N` | 查表、固定缓冲区、Phase 2/5 |
| **单向链表** | 可离散分布 | `mov esi, [esi+8]` / `mov rdi, [rdi+8]` | `test reg, reg; jz` | Bomb Lab Phase 6、任务队列 |
| **双向链表** | 可离散分布 | 可沿 `[reg+next]` 或 `[reg+prev]` 双向推进 | 判空或判回哨兵头节点 | Windows 内核 `LIST_ENTRY`、堆空闲链表 |

> [!TIP]
> **逆向视角衔接**：只要在循环体末尾看到**“用当前寄存器解引用某个固定偏移后，直接覆盖回自己”**的指令（例如 32 位 `mov eax, DWORD PTR [eax+0x8]` 或 64 位 `mov rdi, QWORD PTR [rdi+0x8]`），几乎可以百分百锁定这就是单向链表的 `cur = cur->next` 推进语句！

## 二、本地等价实操：链表指针追逐、原地重连与 GDB 内存取证

为了在不涉及原题口令的前提下彻底掌握 Phase 6 的核心底层操作，我们编写独立无害的本地教学程序 `list_relink_demo.c`，同时演练**指针数组原地重连**（`relink_chain`）与**链表指针追逐及有序性校验**（`verify_descending`）：

```c
/* list_relink_demo.c：演示单向链表指针数组重连与指针追逐校验的本地教学程序 */
#include <stdio.h>

typedef struct ListNode {
    int payload;             /* 偏移 +0x0：4 字节数据载荷 */
    int id;                  /* 偏移 +0x4：4 字节节点编号 */
    struct ListNode *next;   /* 偏移 +0x8：指向下一节点的自引用指针（64位占 8B） */
} ListNode;

/* 静态初始化 4 个链表节点（位于 .data 段，初始逻辑次序并非按 payload 降序） */
static ListNode node4 = { 420, 4, NULL };
static ListNode node3 = { 180, 3, &node4 };
static ListNode node2 = { 910, 2, &node3 };
static ListNode node1 = { 650, 1, &node2 };

/* 按指针数组次序原地改写各节点 next 指针，并将尾节点 next 置为 NULL */
__attribute__((noinline))
ListNode *relink_chain(ListNode *order[], int count) {
    if (count <= 0) {
        return NULL;
    }
    for (int i = 0; i < count - 1; ++i) {
        order[i]->next = order[i + 1]; /* 将第 i 个节点指向第 i+1 个节点 */
    }
    order[count - 1]->next = NULL;     /* 关键收尾：断开旧链接防止成环 */
    return order[0];
}

/* 经典链表遍历循环：沿 next 指针逐跳检查相邻节点 payload 是否满足非严格降序 */
__attribute__((noinline))
int verify_descending(const ListNode *head) {
    const ListNode *cur = head;
    while (cur != NULL && cur->next != NULL) {
        if (cur->payload < cur->next->payload) {
            return 0; /* 发现逆序对，提前失败返回 */
        }
        cur = cur->next; /* 指针追逐核心步骤 */
    }
    return 1;
}

int main(void) {
    /* 构造按 payload 从大到小排列的节点指针数组 */
    ListNode *sorted_ptrs[4] = { &node2, &node1, &node4, &node3 };
    ListNode *new_head = relink_chain(sorted_ptrs, 4);

    printf("[*] Order check after relink: %s\n",
           verify_descending(new_head) ? "PASS (descending)" : "FAIL");

    for (const ListNode *p = new_head; p != NULL; p = p->next) {
        printf("    Node#%d -> payload=%d\n", p->id, p->payload);
    }
    return 0;
}
```

### 编译运行与核心函数反汇编实测

```bash
# 编译带符号本地教学程序并运行、反汇编核心函数
gcc -O1 -g -fno-omit-frame-pointer -o list_relink_demo list_relink_demo.c
./list_relink_demo
objdump -d -M intel --disassemble=relink_chain list_relink_demo
objdump -d -M intel --disassemble=verify_descending list_relink_demo
```

实测运行输出：

```text
[*] Order check after relink: PASS (descending)
    Node#2 -> payload=910
    Node#1 -> payload=650
    Node#4 -> payload=420
    Node#3 -> payload=180
```

先观察 **`relink_chain`** 的核心循环与尾节点置空指令（64 位实测反汇编节选）：

```asm
0000000000001169 <relink_chain>:
    ...
    1181: 48 8b 10              mov    rdx,QWORD PTR [rax]         ; 取出 order[i]（节点指针）
    1184: 48 8b 48 08           mov    rcx,QWORD PTR [rax+0x8]     ; 取出 order[i+1]（下一节点指针）
    1188: 48 89 4a 08           mov    QWORD PTR [rdx+0x8],rcx     ; 核心重连：order[i]->next = order[i+1]
    118c: 48 83 c0 08           add    rax,0x8                     ; 指针数组步长 +8（32位为 +4）
    1190: 4c 39 c0              cmp    rax,r8                      ; 判断是否到达倒数第二个槽位
    1193: 75 ec                 jne    1181                        ; 继续重连下一对节点
    1195: 48 63 f6              movsxd rsi,esi
    1198: 48 8b 44 f7 f8        mov    rax,QWORD PTR [rdi+rsi*8-0x8]; 取出尾节点 order[count-1]
    119d: 48 c7 40 08 00 00 00 00 mov  QWORD PTR [rax+0x8],0x0     ; 核心收尾：尾节点 next = NULL！
    11a5: 48 8b 07              mov    rax,QWORD PTR [rdi]         ; 返回新链表头指针 order[0]
    11a8: c3                    ret
```

再观察 **`verify_descending`** 的指针追逐循环（64 位实测反汇编）：

```asm
00000000000011af <verify_descending>:
    11af: f3 0f 1e fa           endbr64
    11b3: 48 85 ff              test   rdi,rdi                     ; 检查 cur == NULL
    11b6: 74 20                 je     11d8                        ; 为空则结束遍历返回 1
    11b8: 48 8b 47 08           mov    rax,QWORD PTR [rdi+0x8]     ; rax = cur->next（偏移 +0x8）
    11bc: 48 85 c0              test   rax,rax                     ; 检查 cur->next == NULL
    11bf: 74 0b                 je     11cc                        ; 抵达尾节点，校验全部通过
    11c1: 8b 10                 mov    edx,DWORD PTR [rax]         ; edx = cur->next->payload（偏移 +0x0）
    11c3: 39 17                 cmp    DWORD PTR [rdi],edx         ; 比较 cur->payload 与 next->payload
    11c5: 7c 0b                 jl     11d2                        ; 若 cur->payload < next->payload 则返回 0
    11c7: 48 89 c7              mov    rdi,rax                     ; 指针追逐：cur = cur->next
    11ca: eb e7                 jmp    11b3                        ; 回到循环首继续校验下一跳
    11cc: b8 01 00 00 00        mov    eax,0x1                     ; 全部满足降序，返回 1
    11d1: c3                    ret
    11d2: b8 00 00 00 00        mov    eax,0x0                     ; 发现逆序，返回 0
    11d7: c3                    ret
    11d8: b8 01 00 00 00        mov    eax,0x1                     ; 空链表直接返回 1
    11dd: c3                    ret
```

### 使用 GDB 现场检验内存指针链与小端字节

通过 GDB 批处理在 `verify_descending` 入口中断，可以直观核对结构体成员与底层原始十六进制内存的一一对应关系：

```bash
gdb -q -batch \
  -ex "b verify_descending" \
  -ex "run" \
  -ex "p *head" \
  -ex "p *head->next" \
  -ex "x/2gx head" \
  -ex "continue" \
  list_relink_demo
```

实测 GDB 输出：

```text
Breakpoint 1, verify_descending (head=head@entry=0x555555558030 <node2>) at list_relink_demo.c:31
$1 = {payload = 910, id = 2, next = 0x555555558020 <node1>}
$2 = {payload = 650, id = 1, next = 0x555555558010 <node4>}
0x555555558030 <node2>: 0x000000020000038e      0x0000555555558020
```

拆解 `x/2gx head` 输出的两组 8 字节十六进制数（x86-64 小端序）：
- 第一组 `0x000000020000038e`：低 32 位 `0x0000038e` 即十进制 **910**（`payload`，偏移 `+0x0`）；高 32 位 `0x00000002` 即 **2**（`id`，偏移 `+0x4`）。
- 第二组 `0x0000555555558020`：正是 `node1` 的运行期虚拟地址（`next`，偏移 `+0x8`）。在 Windows 的 **x64dbg** 中，于转储窗口右键选择“地址/指针视图”同样可直接跟随链条跳转到下一节点。

## 三、Phase 6 多阶段控制流抽象框架与动静协同分析策略

许多学习者第一次打开 Bomb Lab Phase 6 的控制流图（CFG）时会被它庞大的基本块数量吓退。OST 原课 Part 5 传授的核心解法其实非常朴素：**把长函数按“循环边界”切割成 4 个职责单一的逻辑流水线**，逐段命名并打注释，绝不试图一口气通读几百条指令：

```mermaid
flowchart TD
    S1["阶段 A: 输入解析与范围/唯一性守卫"] --> S2["阶段 B: 索引映射与链表指针追逐寻址"]
    S2 --> S3["阶段 C: 依据栈上指针数组原地重连节点"]
    S3 --> S4["阶段 D: 沿新链表逐跳校验载荷次序条件"]
```

从概念机理上看，此类多阶段链表校验逻辑可以拆解为四个清晰的静态地标（在具体拆解 Phase 6 时，按此框架对照原视频核实各阶段细节即可）：

1. **阶段 A（输入合法性与唯一性守卫）**：通常由一组**双层嵌套循环**构成——外层检查每个输入值是否落在合法区间，内层将当前项与其余项两两比对以排除重复值，保证输入构成一个无重复的索引排列。
2. **阶段 B（指针追逐查找目标节点）**：函数加载位于 `.data` 段的初始静态链表头指针，根据输入序号（有时会伴随对称映射变换）循环执行 `ptr = ptr->next` 定位对应节点，并把找到的节点地址依次存入栈上的**指针数组**。
3. **阶段 C（原地重连新链）**：遍历栈上指针数组，将前一个指针槽的 `node->next` 改写为下一个指针槽的地址，并显式将最后一个节点的 `next` 设为 `NULL`。
4. **阶段 D（顺序约束验证）**：从新链表头节点出发再次执行指针追逐，比较相邻两个节点的载荷字段是否满足单调顺序约束，全部通过即放行。

> [!TIP]
> **逆向视角衔接**：识别栈上究竟是“整数数组”还是“节点指针数组”，最直接的线索就是**索引缩放步长与写入值类型**：在 32 位 x86 下两者步长虽同为 4 字节（`[ebp+idx*4]`），但写入的是指向 `.data` 段的地址；而在 64 位 x86-64 下，32 位 `int` 数组步长为 `*4`，节点指针数组步长立即放大为 `*8`（如上文 `relink_chain` 中的 `add rax, 0x8` 与 `[rdi+rsi*8-0x8]`），一眼即可区分。

## 四、链表逆向避坑指南与内存安全防御视角

> [!WARNING]
> **常见坑点与避坑指南**：
> 1. **混淆“结构体数组”与“结构体指针数组”**：前者栈上存的是完整节点副本，访问字段只需一次解引用；后者栈上仅存地址，必须先取出指针 `rdx = [rax]`，再做二次解引用 `[rdx+0x8]`。
> 2. **动态调试时遗忘链表已被原地改写**：在 GDB 或 x64dbg 中一旦步过重连阶段，静态 `.data` 节点里的 `next` 指针已被永久修改为新链顺序；若要核对原始节点初始载荷与初始链接，务必在重连循环**之前**下断点或重新启动调试会话。
> 3. **漏看尾节点置空指令**：如果自己手写链表重连代码却忘记设置 `tail->next = NULL`，旧指针残留极易让链表形成闭环，触发死循环遍历。

从软件安全工程与防御视角来看，底层手写链表操作主要伴随两类高层次安全风险：

1. **指针完整性与生命周期管理缺陷**：节点删除、重连或并发修改若未同步更新前驱/后继指针，容易产生**空指针解引用**或**悬垂指针（Use-After-Free）**，进而导致进程崩溃或内存破坏。工程防御应坚持所有权明确、指针释放后立即置空，并在访问前建立显式空指针守卫。
2. **链表拓扑破坏引发的可用性风险**：当不受信任的输入间接影响节点索引或重连逻辑时，若缺乏唯一性与边界校验，可能构造出**环状链表（Cyclic List）**，使后续遍历陷入无限循环导致拒绝服务。现代安全工程通常引入步数上限保护、输入排列合法性前置校验或改用经过验证的标准库容器封装。

## 课后动手小练习

### 练习 1：一眼识别 32 位与 64 位链表遍历指纹

假设你在无符号二进制的某循环中看到以下两行相邻指令：`mov ebx, DWORD PTR [ebx+0x8]` 与 `test ebx, ebx; jnz loop_start`。请判断它最可能操作的是哪种数据结构、运行在哪种位数架构下，以及 `+0x8` 代表什么含义？

<details><summary>点击查看参考答案与解析</summary>

1. 寄存器 `ebx` 被自身偏移处的内存值覆盖，随后立即判零决定是否继续循环，这是典型的**单向链表遍历（`cur = cur->next; while (cur != NULL)`）**指纹。
2. 使用 32 位寄存器 `ebx` 与 `DWORD PTR` 读取指针，说明目标属于 **32 位 x86** 架构（4 字节指针）。
3. 偏移 `+0x8` 表示该链表节点结构体中 `next` 指针字段位于距节点首址 8 字节处（其前方通常存放了共 8 字节的载荷字段或含填充成员）。

</details>

### 练习 2：理解原地重连后为何必须执行尾节点 `next = NULL`

在本地实验 `relink_chain` 中，假设我们删除 `order[count - 1]->next = NULL;` 这一行，对初始链表 `node1 -> node2 -> node3 -> node4 -> NULL` 按 `[node2, node1, node4, node3]` 重连后，运行 `verify_descending` 或打印遍历会发生什么现象？

<details><summary>点击查看参考答案与解析</summary>

重连完成后，`node2->next` 指向 `node1`，`node1->next` 指向 `node4`，`node4->next` 指向 `node3`；但因为没有把尾节点 `node3->next` 置空，`node3->next` 仍保留着初始化时的旧地址 `&node4`，导致 `node4 <-> node3` 形成闭环。两段代码的运行现象有所区别：

1. **`verify_descending` 不会死循环，而是提前返回 `0`（输出 `FAIL`）**：遍历依次经过 `node2(910) -> node1(650) -> node4(420) -> node3(180)`，当 `cur` 到达 `node3` 时，`cur->next` 为 `node4(420)`，满足逆序条件 `cur->payload < cur->next->payload`（`180 < 420`），函数直接 `return 0`，因此 `main` 会先打印 `[*] Order check after relink: FAIL`。
2. **`main` 中的打印遍历会陷入死循环**：紧随其后的 `for (const ListNode *p = new_head; p != NULL; p = p->next)` 仅以 `p != NULL` 作为终止条件，没有数值早退或步数上限，因此会在 `Node#4 -> Node#3 -> Node#4 -> ...` 之间无限循环输出，永远无法退出。

</details>

### 练习 3：将长函数拆分为可读模块的静态实战策略

即将进入下一课《Phase 6 Walkthrough》面对包含多个循环的完整函数时，如果直接从第一条汇编逐行精读很容易迷失上下文。你会优先采用哪三步快速建立全局视角？

<details><summary>点击查看参考答案与解析</summary>

1. **先画粗粒度分段地图**：在 IDA Pro / Ghidra 的控制流图（CFG）中根据回跳边标出各个独立循环的起止位置，区分前置校验段、节点查找段、重连段与结果校验段。
2. **先定义并应用节点结构体**：定位 `.data` 段静态节点与 `next` 偏移后立即建立自定义结构体类型，消除枯燥的裸数字偏移。
3. **静动结合核验关键状态**：在指针数组填充完毕或重连结束处设断点，用 GDB / x64dbg 直接查看节点顺序与字段数值，快速交叉印证静态推导是否正确。

</details>

<!-- NEXT_STEP_NAV_START -->
---

> ⬅️ 上一课：[Bomb Lab 第六关前导（上）：结构体内存布局、对齐填充与字段逆向重构](./19-2013-day2-p4-intro-to-reing-software-phase-6-introduction.md) ｜ 📖 [本课目录](./README.md) ｜ ➡️ 下一课：[Bomb Lab 第六关上半场复盘：复杂函数分块拆解、嵌套循环校验与结构体布局识别](./21-2013-day2-p6-intro-to-reing-software-phase-6-walkthrough.md)
