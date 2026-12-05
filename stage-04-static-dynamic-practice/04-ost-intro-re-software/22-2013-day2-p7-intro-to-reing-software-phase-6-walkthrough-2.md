# Bomb Lab 第六关下半场深度复盘：指针数组、单向链表原地重排与动静协同验证（2013 Day2 P7: Intro to REing Software - Phase 6 Walkthrough 2）

> 📍 **当前位置**：[首页](../../README.md) › [🧭 通关向导](../../LEARNING-PATH.md) › [阶段 4](../README.md) › [4.4 经典软件逆向方法论（OST 2013）](./README.md) › 第 22 / 24 课

> | 项目 | 内容 |
> | :--- | :--- |
> | **所属阶段** | [阶段 4：系统化静态/动态分析 + Windows PE/x64dbg 过渡 + 刷题通关](../README.md) |
> | **所属课程** | [4.4 OST — Intro Reverse Engineering Software](./README.md)（第 22 / 24 课） |
> | **原视频 / 课程直达链接** | [2013 Day2 P7: Intro to REing Software - Phase 6 Walkthrough 2](https://www.youtube.com/watch?v=Nu8nX3bDlE8&list=PLUFkSN0XLZ-nXcDG89jS9iqKBnNHmz7Qw&index=22)（YouTube · OpenSecurityTraining2，38:30） |
> | **时长 / 章节范围** | 38:30（Day 2 第 7 讲：Bomb Lab Phase 6 下半场深度复盘——链表查表、指针数组构造、原地重连、有序性验证与动态调试协同） |
> | **前置知识** | 第 21 课 Phase 6 上半场（嵌套循环校验、结构体偏移与 `.data` 静态链表布局）、GDB/调试器断点与内存查看基础 |
> | **资料溯源与严谨度标注** | 基于本集原视频元数据与对应核心逆向技术原理编写，原样本逐帧细节与偏移请对照原视频；本文采用独立编写的本地无害教学程序 `phase6_part2_model.c`（Ubuntu 24.04，GCC 13.3 + `objdump` 2.42 + `gdb` 15.0 实测）还原链表指针重排汇编模式与动态调试验证流程，不捏造原样本内存偏移、节点常量或通关序列 |

> [!NOTE]
> **架构与工具演进提示**：OpenSecurityTraining 2013 原课基于 **32 位 x86**（`EAX/ESP/EBP`、4 字节指针、`cdecl`/`stdcall`）与经典 **IDA Pro** 演示 Bomb Lab 收官流程。本教材在忠实还原方法论的同时，补充现代 **64 位 x86-64**（8 字节指针、System V AMD64 / Windows x64 调用约定）、**Ghidra** 反编译视角及 **GDB / x64dbg** 调试对照，助力平稳过渡至后续 Windows PE 与现代逆向实战。

## 本节学习目标

1. 能够在反汇编代码中准确辨识 Phase 6 后半程的三大核心指针操作模式：**沿链表步进填充指针数组**、**原地改写 `next` 指针重连链表**以及**相邻节点权值单调性校验**。
2. 深刻理解“节点物理内存地址保持不变、仅通过覆盖偏移 `+0x8` 处 `next` 指针改变逻辑顺序”的链表原地重排机理，并能区分 Intel 与 AT&T 语法下的比较方向。
3. 掌握**静动协同（Static-Dynamic Synergy）**的分析工作流：在关键阶段交界点设置断点，借助调试器查看栈上指针数组与数据段结构体内容，快速核验静态推演假设。
4. 能够从蓝队防御与软件安全工程视角识别链式指针操作中的空指针解引用、尾节点未封口环形死循环与全局可变状态污染风险，并完成 Bomb Lab 六关方法论体系的收官汇总。

## 核心英文术语对照表

| 英文术语 | 中文含义 | 本课核心理解 |
| :--- | :--- | :--- |
| **Pointer Array** | 指针数组 | 存放多个节点内存地址的连续数组（如 `struct ListNode *ptrs[N]`），32 位步长为 4 字节、64 位为 8 字节 |
| **Pointer Dereference** | 指针解引用 | 通过地址读取或写入目标内存单元的操作，汇编表现为 `[reg]` 或 `[reg + offset]` |
| **In-Place Relinking** | 原地重连 | 不搬移链表节点本身的内存地址，仅覆写各节点 `next` 指针字段即可重构整条链表的拓扑顺序 |
| **Head Pointer** | 头指针 | 指向重排后新链表第一个节点的指针，是后续遍历验证阶段的起点 |
| **Tail `NULL` Termination** | 尾节点空指针封口 | 将新链表最后一个节点的 `next` 字段显式写为 `0`（`NULL`），避免残留旧指针形成环形死循环 |
| **Double Dereference** | 嵌套/二级解引用 | 如访问 `cur->next->value`，汇编表现为先取 `[cur+0x8]` 得到后继地址，再从新地址偏移 `+0x0` 取值 |
| **Monotonic Order Check** | 单调有序性检查 | 遍历新链表逐对比较相邻节点权值，确保全链严格满足单调非递增或单调非递减约束 |
| **Static-Dynamic Synergy** | 静动协同分析 | 静态反汇编建立高层阶段地图，动态调试在阶段边界核查内存与寄存器实值，双向印证大幅降错 |
| **Memory Inspection** | 内存转储查看 | 在调试器中使用 `x/Nwx`（32 位）或 `x/Ngx`（64 位）直接观测栈数组与结构体原始十六进制布局 |
| **Null Pointer Dereference** | 空指针解引用 | 对值为 `0x0` 的指针执行读写操作引发的程序崩溃（`SIGSEGV` / Access Violation），常见于边界校验缺失 |
| **Circular Linked List** | 环形链表 | 尾节点 `next` 误指回链中已有节点形成的闭合回路，若遍历代码无防环机制将导致无限循环（DoS） |

## 一、Phase 6 后半程全景：从指针查表到链式有序性验证

在上一课（第 21 课）中，我们已经完成了 Phase 6 前半程的拆解：确认了输入序列通过了范围与去重嵌套循环校验、理解了可能的输入预处理映射，并从 `.data` 数据段还原出了单向链表节点结构 `struct ListNode { int value; int id; struct ListNode *next; }`。

本课（38:30 的深度复盘）将直击整关最精彩也最容易绕晕的后半程——**阶段三、阶段四与阶段五**。如果用一句话概括后半程的本质，那就是：**把用户提供的序号数组转化为指向链表节点的指针数组，再据此原地重建一条新顺序的单向链表，最后检验新链表中各节点的 `value` 是否按目标单调顺序排列。**

```mermaid
flowchart TD
    A["输入: 已校验的合法序号数组 order"] --> B["阶段三: 沿全局链表 node1 步进查表"]
    B --> C["将查到的节点地址依次写入栈上指针数组 ptrs"]
    C --> D["阶段四: 遍历 ptrs 原地改写每个节点的 next 指针"]
    D --> E["将尾节点的 next 指针显式置为 NULL 封口"]
    E --> F["阶段五: 从新头节点 ptrs 0 出发遍历相邻节点"]
    F --> G{"每对相邻节点都满足单调序约束?"}
    G -->|"否: 存在逆序对"| H["跳转至失败处理分支"]
    G -->|"是: 全链有序"| I["Phase 6 校验全部通过"]
```

### 内存视角图解：节点“原地不动”，指针“乾坤大挪移”

初学者在看这一段汇编时最容易产生一个误解，以为程序把链表节点的数据从内存里拷贝出来重新排序了。其实不然！程序采用的是极其典型的 C 语言指针技巧——**原地重连（In-Place Relinking）**：

```text
[重连前: 阶段三刚构建完栈上 ptrs[]，.data 仍是原始链 1 -> 2 -> 3 -> 4 -> NULL]

  栈上指针数组 ptrs[] (高地址栈帧)             .data 静态链表节点 (物理地址不变)
  +---------------------------+               +-------------------------------------+
  | ptrs[0] = &node3 (0x8040) | ------------> | node3 (0x8040): val=70, id=3, next -> node4 |
  | ptrs[1] = &node1 (0x8020) | --------+     | node1 (0x8020): val=50, id=1, next -> node2 |
  | ptrs[2] = &node4 (0x8010) | ------+ |     | node4 (0x8010): val=25, id=4, next -> NULL  |
  | ptrs[3] = &node2 (0x8030) | ----+ | |     | node2 (0x8030): val=15, id=2, next -> node3 |
  +---------------------------+     | | |     +-------------------------------------+
                                    | | +---> 仅读取地址存入 ptrs，尚未改写 .data!

[重连后: 阶段四逐一覆写每个节点偏移 +0x8 处的 next，物理地址纹丝不动]

  new_head = ptrs[0] = &node3
  node3 (val=70, id=3).next  = &node1  (覆盖旧的 &node4)
  node1 (val=50, id=1).next  = &node4  (覆盖旧的 &node2)
  node4 (val=25, id=4).next  = &node2  (覆盖旧的 NULL)
  node2 (val=15, id=2).next  = NULL    (显式封口，覆盖旧的 &node3!)

  最终逻辑链路: [70] -> [50] -> [25] -> [15] -> NULL  (严格满足降序校验!)
```

看懂上面这张图，你就已经打通了 Phase 6 后半程的任督二脉！接下来的汇编代码无非就是把这张图里的三个步骤翻译成 CPU 指令。

## 二、三大核心汇编模式逐段实测拆解

我们延续第 21 课的 4 节点本地教学场景，编写完整可复现的 `phase6_part2_model.c`，将阶段三、阶段四、阶段五分别封装为带 `__attribute__((noinline))` 的独立函数，以便精准观察每个阶段最纯净的汇编指纹：

```c
/* phase6_part2_model.c：演示单向链表查表、指针数组构建、原地重连与有序性验证的本地教学模型 */
#include <stdio.h>

struct ListNode {
    int value;              /* 偏移 +0x00：节点权值 */
    int id;                 /* 偏移 +0x04：节点序号 */
    struct ListNode *next;  /* 偏移 +0x08：指向下一节点的指针 */
};

/* 模拟数据段 (.data) 中的 4 节点初始单向链表 */
struct ListNode node4 = { 25, 4, NULL };
struct ListNode node3 = { 70, 3, &node4 };
struct ListNode node2 = { 15, 2, &node3 };
struct ListNode node1 = { 50, 1, &node2 };

/* 阶段三：按输入序号步进原链表，将对应节点地址依次填入指针数组 */
__attribute__((noinline))
void build_pointer_table(const int order[], struct ListNode *ptrs[], int len) {
    for (int i = 0; i < len; i++) {
        struct ListNode *cur = &node1;
        /* 从 head 出发前进 (order[i] - 1) 步，定位目标节点 */
        for (int step = 1; step < order[i] && cur != NULL; step++) {
            cur = cur->next;
        }
        ptrs[i] = cur;
    }
}

/* 阶段四：依据指针数组原地改写各节点的 next 指针，重建单向链表 */
__attribute__((noinline))
struct ListNode *relink_nodes(struct ListNode *ptrs[], int len) {
    if (len <= 0 || ptrs[0] == NULL) {
        return NULL;
    }
    struct ListNode *head = ptrs[0];
    struct ListNode *cur = head;
    for (int i = 1; i < len; i++) {
        cur->next = ptrs[i]; /* 核心指令：覆写当前节点 +0x08 处的 next 指针 */
        cur = ptrs[i];
    }
    cur->next = NULL; /* 尾节点封口，防止残留旧指针形成环形链表 */
    return head;
}

/* 阶段五：沿重排后的链表逐对检验节点权值是否满足单调非递增 */
__attribute__((noinline))
int verify_descending(const struct ListNode *head, int len) {
    const struct ListNode *cur = head;
    for (int i = 0; i < len - 1; i++) {
        if (cur == NULL || cur->next == NULL) {
            return 0; /* 防御性空指针检查 */
        }
        if (cur->value < cur->next->value) {
            return 0; /* 违反降序约束，校验失败 */
        }
        cur = cur->next;
    }
    return 1;
}

int main(void) {
    /* 按权值降序 70(id=3) >= 50(id=1) >= 25(id=4) >= 15(id=2) 构造演示序列 */
    int order[4] = { 3, 1, 4, 2 };
    struct ListNode *ptrs[4] = { NULL };

    build_pointer_table(order, ptrs, 4);
    struct ListNode *new_head = relink_nodes(ptrs, 4);

    printf("[*] Reordered list: ");
    for (struct ListNode *p = new_head; p != NULL; p = p->next) {
        printf("[id=%d, val=%d] -> ", p->id, p->value);
    }
    puts("NULL");

    if (verify_descending(new_head, 4)) {
        puts("[+] Verification passed: linked list is sorted in descending order.");
        return 0;
    }
    puts("[!] Verification failed: ordering constraint violated.");
    return 1;
}
```

编译运行并提取三个核心函数的反汇编：

```bash
# 带调试信息 -g 与优化级别 -O1 编译，兼顾精炼汇编与后续 GDB 验证
gcc -O1 -g -fno-omit-frame-pointer -o phase6_part2_model phase6_part2_model.c
./phase6_part2_model

# 分别反汇编后半程三个阶段函数
objdump -d -M intel --disassemble=build_pointer_table phase6_part2_model
objdump -d -M intel --disassemble=relink_nodes phase6_part2_model
objdump -d -M intel --disassemble=verify_descending phase6_part2_model
```

实测运行输出：

```text
[*] Reordered list: [id=3, val=70] -> [id=1, val=50] -> [id=4, val=25] -> [id=2, val=15] -> NULL
[+] Verification passed: linked list is sorted in descending order.
```

### 模式 1（阶段三）：沿链表查表并构建指针数组 (`build_pointer_table`)

`rdi = order`，`rsi = ptrs`，`edx = len`：

```asm
0000000000001189 <build_pointer_table>:
    1189: f3 0f 1e fa           endbr64
    118d: 85 d2                 test   edx,edx
    118f: 7e 3f                 jle    11d0 <build_pointer_table+0x47>
    1191: 4c 63 ca              movsxd r9,edx                      ; r9 = len（循环上限）
    1194: 41 b8 00 00 00 00     mov    r8d,0x0                     ; 外层索引 i = 0
    119a: eb 0d                 jmp    11a9 <build_pointer_table+0x20>

    ; --- 写入指针数组并推进外层索引 ---
    119c: 4a 89 04 c6           mov    QWORD PTR [rsi+r8*8],rax    ; 关键 3：ptrs[i] = cur（8B 指针步长）
    11a0: 49 83 c0 01           add    r8,0x1                      ; i++
    11a4: 4d 39 c8              cmp    r8,r9                       ; 检查 i == len
    11a7: 74 27                 je     11d0 <build_pointer_table+0x47>

    ; --- 读取目标序号并重置链表头 ---
    11a9: 42 8b 0c 87           mov    ecx,DWORD PTR [rdi+r8*4]    ; 关键 1：读取 order[i]（4B 整型步长）
    11ad: ba 01 00 00 00        mov    edx,0x1                     ; 内层步数计数 step = 1
    11b2: 48 8d 05 67 2e 00 00  lea    rax,[rip+0x2e67]            ; 每次外层迭代重置 cur = &node1 (0x4020)
    11b9: 83 f9 01              cmp    ecx,0x1                     ; 若 order[i] <= 1 则无需步进，直接写入
    11bc: 7e de                 jle    119c <build_pointer_table+0x13>

    ; --- 内层链表步进循环 ---
    11be: 48 8b 40 08           mov    rax,QWORD PTR [rax+0x8]     ; 关键 2：cur = cur->next 链式迭代
    11c2: 83 c2 01              add    edx,0x1                     ; step++
    11c5: 48 85 c0              test   rax,rax                     ; 防御性空指针检查
    11c8: 74 d2                 je     119c <build_pointer_table+0x13>
    11ca: 39 ca                 cmp    edx,ecx                     ; 比较 step < order[i]
    11cc: 7c f0                 jl     11be <build_pointer_table+0x35>
    11ce: eb cc                 jmp    119c <build_pointer_table+0x13>
    11d0: c3                    ret
```

### 模式 2（阶段四）：依据指针数组原地重连链表 (`relink_nodes`)

`rdi = ptrs`，`esi = len`：

```asm
00000000000011d1 <relink_nodes>:
    11d1: f3 0f 1e fa           endbr64
    11d5: 85 f6                 test   esi,esi
    11d7: 7e 40                 jle    1219 <relink_nodes+0x48>
    11d9: 4c 8b 07              mov    r8,QWORD PTR [rdi]          ; r8 = head = ptrs[0]（保留返回值）
    11dc: 4d 85 c0              test   r8,r8
    11df: 74 2f                 je     1210 <relink_nodes+0x3f>
    11e1: 83 fe 01              cmp    esi,0x1
    11e4: 7e 2e                 jle    1214 <relink_nodes+0x43>
    11e6: 48 8d 47 08           lea    rax,[rdi+0x8]               ; rax 指向 &ptrs[1]
    11ea: 8d 56 fe              lea    edx,[rsi-0x2]
    11ed: 48 8d 74 d7 10        lea    rsi,[rdi+rdx*8+0x10]        ; rsi 为结束哨兵地址 &ptrs[len]
    11f2: 4c 89 c2              mov    rdx,r8                      ; rdx = cur = head

    ; --- 原地覆写 next 指针循环 ---
    11f5: 48 89 d1              mov    rcx,rdx                     ; rcx 保存当前节点 cur
    11f8: 48 8b 10              mov    rdx,QWORD PTR [rax]         ; 读取下一个目标节点 rdx = ptrs[i]
    11fb: 48 89 51 08           mov    QWORD PTR [rcx+0x8],rdx     ; 关键 1：原地覆写 cur->next = ptrs[i]
    11ff: 48 83 c0 08           add    rax,0x8                     ; 指针数组游标前进 8 字节（下一项）
    1203: 48 39 f0              cmp    rax,rsi                     ; 是否到达数组末尾
    1206: 75 ed                 jne    11f5 <relink_nodes+0x24>

    ; --- 尾节点 NULL 封口 ---
    1208: 48 c7 42 08 00 00 00 00  mov QWORD PTR [rdx+0x8],0x0     ; 关键 2：tail->next = NULL 封口
    1210: 4c 89 c0              mov    rax,r8                      ; 返回新表头 head
    1213: c3                    ret
```

### 模式 3（阶段五）：遍历新链表检验权值单调性 (`verify_descending`)

`rdi = head`，`esi = len`：

```asm
0000000000001221 <verify_descending>:
    1221: f3 0f 1e fa           endbr64
    1225: 83 fe 01              cmp    esi,0x1
    1228: 7e 2c                 jle    1256 <verify_descending+0x35>
    122a: 48 85 ff              test   rdi,rdi                     ; 检查头指针非空
    122d: 74 2d                 je     125c <verify_descending+0x3b>
    122f: 83 ee 01              sub    esi,0x1                     ; 需要比较 (len - 1) 对相邻节点
    1232: b8 00 00 00 00        mov    eax,0x0                     ; 循环计数器 i = 0

    ; --- 相邻节点权值比对循环 ---
    1237: 48 89 fa              mov    rdx,rdi                     ; rdx = cur（当前节点）
    123a: 48 8b 7f 08           mov    rdi,QWORD PTR [rdi+0x8]     ; rdi = cur->next（后继节点）
    123e: 48 85 ff              test   rdi,rdi                     ; 空指针防卫检查
    1241: 74 1f                 je     1262 <verify_descending+0x41>
    1243: 8b 0f                 mov    ecx,DWORD PTR [rdi]         ; ecx = cur->next->value（二级解引用）
    1245: 39 0a                 cmp    DWORD PTR [rdx],ecx         ; 核心比对：比较 cur->value 与 cur->next->value
    1247: 7c 1f                 jl     1268 <verify_descending+0x47> ; 若 cur->value < cur->next->value 则返回 0
    1249: 83 c0 01              add    eax,0x1                     ; i++
    124c: 39 c6                 cmp    esi,eax                     ; 是否比完所有相邻对
    124e: 75 e7                 jne    1237 <verify_descending+0x16>
    1250: b8 01 00 00 00        mov    eax,0x1                     ; 全部满足降序，返回 1
    1255: c3                    ret
```

> [!TIP]
> **逆向视角衔接**：如何在一秒内从汇编里区分“遍历读取链表”和“原地改写链表”？只需盯住偏移 `+0x8` 位于 `mov` 指令的**源操作数**还是**目的操作数**（Intel 语法）：
> - `mov rax, [rax+0x8]`（`+0x8` 在右边作为源）：读取后继地址，这是**遍历步进**；
> - `mov [rcx+0x8], rdx`（`+0x8` 在左边作为目的）：覆写后继地址，这是**链表重连/插入/删除**；
> - `mov [rdx+0x8], 0x0`：向指针偏移写入常数 `0`，这是**链表封尾**的铁证！

## 三、静动协同实战：用调试器定点核验链表重排

面对包含五个阶段的复杂函数，即便静态分析非常熟练，也有可能因为某个索引差 1（0-based vs 1-based）或降序/升序方向看反导致全盘推导偏差。OST 课程在 Walkthrough 2 中充分展示了**静态定结构 + 动态验状态**的高效协同策略：与其从头单步按上百次 `stepi`，不如精准在**两个黄金状态交界点**下断点：

1. **断点 1（`relink_nodes` 入口）**：阶段三刚结束、阶段四尚未改写 `.data`。此时检查栈上指针数组 `ptrs[]` 的各个地址是否恰好指向预期节点，且 `.data` 中的节点仍维持原始链接。
2. **断点 2（`verify_descending` 入口）**：阶段四刚完成原地重连、阶段五即将检验。此时从新表头指针出发沿 `->next` 逐跳打印，亲眼确认新链表的权值顺序与尾节点 `NULL` 封口是否完全符合预期。

下面是在 Linux 环境下对刚才编译的 `phase6_part2_model` 执行的真实 GDB 批处理验证脚本与输出：

```bash
# 使用 GDB 在两个阶段交界点设断，动态观察重连前后的指针数组与链表拓扑变化
gdb -q -batch \
  -ex "b relink_nodes" \
  -ex "b verify_descending" \
  -ex "run" \
  -ex "printf \"=== [Breakpoint 1] relink_nodes entry (before relinking) ===\n\"" \
  -ex "x/4gx \$rdi" \
  -ex "p node3" \
  -ex "p node1" \
  -ex "c" \
  -ex "printf \"=== [Breakpoint 2] verify_descending entry (after relinking) ===\n\"" \
  -ex "p *(struct ListNode *)\$rdi" \
  -ex "p *(((struct ListNode *)\$rdi)->next)" \
  -ex "p *(((struct ListNode *)\$rdi)->next->next)" \
  -ex "p *(((struct ListNode *)\$rdi)->next->next->next)" \
  -ex "c" \
  ./phase6_part2_model
```

实测调试输出如下：

```text
Breakpoint 1, relink_nodes (ptrs=ptrs@entry=0x7fffffffca60, len=len@entry=4) at phase6_part2_model.c:26
=== [Breakpoint 1] relink_nodes entry (before relinking) ===
0x7fffffffca60: 0x0000555555558040  0x0000555555558020
0x7fffffffca70: 0x0000555555558010  0x0000555555558030
$1 = {value = 70, id = 3, next = 0x555555558010 <node4>}
$2 = {value = 50, id = 1, next = 0x555555558030 <node2>}
[*] Reordered list: [id=3, val=70] -> [id=1, val=50] -> [id=4, val=25] -> [id=2, val=15] -> NULL

Breakpoint 2, verify_descending (head=head@entry=0x555555558040 <node3>, len=len@entry=4) at phase6_part2_model.c:41
=== [Breakpoint 2] verify_descending entry (after relinking) ===
$3 = {value = 70, id = 3, next = 0x555555558020 <node1>}
$4 = {value = 50, id = 1, next = 0x555555558010 <node4>}
$5 = {value = 25, id = 4, next = 0x555555558030 <node2>}
$6 = {value = 15, id = 2, next = 0x0}
[+] Verification passed: linked list is sorted in descending order.
```

观察前后两组输出，一切细节纤毫毕现：
- 在断点 1，`x/4gx $rdi` 显示栈地址 `0x7fffffffca60` 上按顺序存好了 `node3 (0x...8040)`、`node1 (0x...8020)`、`node4 (0x...8010)`、`node2 (0x...8030)` 四个 64 位指针，而此时 `node3.next` 仍指向旧的 `node4`、`node1.next` 仍指向旧的 `node2`。
- 在断点 2，所有节点自身的地址丝毫未变，但 `next` 指针已经被彻底重写成 `node3 -> node1 -> node4 -> node2 -> 0x0 (NULL)`，对应权值序列 `70 -> 50 -> 25 -> 15` 完美满足降序校验。

### 跨平台调试与架构对照：从 OST 32 位到现代 Linux / Windows

为即将到来的 Windows PE / x64dbg 过渡专题（4.5 节）热身，下表汇总了查看指针数组与结构体内存的跨平台等价操作：

| 调试分析任务 | OST 2013 原课（32 位 x86 / IDA Debugger） | 现代 Linux x86-64（GDB） | 现代 Windows x64（x64dbg） |
| :--- | :--- | :--- | :--- |
| **指针宽度与数组步长** | 4 字节（`[base + idx*4]`） | 8 字节（`[base + idx*8]`） | 8 字节（`[base + idx*8]`） |
| **首参 / 指针基址位置** | 栈上 `[ebp+8]`（`cdecl`） | `RDI` 寄存器 | `RCX` 寄存器 |
| **查看 4 项指针数组** | Hex View 按 4 字节 DWORD 查看 | `x/4gx $rdi` | Dump 窗口右键 -> `Address`（按 8B 指针视图） |
| **结构体指针解引用验证** | 在栈/数据窗口应用 `Alt+Q` 结构体 | `p *(struct ListNode *)$rdi` | Watch 窗口添加表达式 `[rcx]`、`[rcx+8]` |

> [!WARNING]
> **常见坑点与避坑指南**：
> 1. **忽略 Intel 与 AT&T 语法下 `cmp` 的比较方向**：在 Intel 语法（IDA Pro / x64dbg / `objdump -M intel`）中，`cmp A, B` 紧跟 `jl fail` 表示**当 `A < B` 时失败**（因此合法条件是 `A >= B`，即降序）。但在默认 AT&T 语法（原始 GDB / `objdump` 未加 `-M intel`）中，`cmp B, A` 的两个操作数位置恰好相反！动静结合切换工具时，务必先确认当前反汇编语法，最好统一在 `.gdbinit` 中配置 `set disassembly-flavor intel`。
> 2. **调试器中“强行改 EIP/RIP 重跑函数”的隐蔽坑**：由于阶段四原地修改了 `.data` 全局链表节点，如果你在验证失败后试图仅通过修改指令指针（`set $rip = ...`）跳回函数开头用新输入重跑，此时 `.data` 里的原始链表已经被上一次运行彻底改写，会导致第二次查表结果完全错乱！涉及全局状态修改的函数，**务必重新启动进程（`run`）或在修改前使用调试器快照恢复内存**。

## 四、软件工程防御视角与 Bomb Lab 收官复盘

### 1. 链表指针重排背后的典型安全缺陷与防御加固

从大学软件安全课程与蓝队审计视角审视，本课涉及的 C 语言指针数组与链表原地重连代码若缺少严密边界守卫，极易触发以下三类高风险缺陷：

1. **空指针解引用（Null Pointer Dereference）与越界步进**：
   - 在 `build_pointer_table` 中，如果上游遗漏了输入范围检查（比如 `order[i]` 超过了链表真实长度），内层循环在提前遇到 `NULL` 后仍继续执行 `cur = cur->next`，或在阶段四执行 `cur->next = ptrs[i]` 时解引用 `0x0 + 0x8`，进程会立即触发段错误崩溃（DoS）。工程上必须在每次解引用前检查 `cur != NULL`，并对输入索引实施严格白名单校验。
2. **尾节点未封口引发的环形链表死循环（Infinite Loop）**：
   - 观察本课示例中的原尾节点与新尾节点：`node2` 原本的 `next` 指向 `node3`，而重排后 `node2` 成为新尾节点、`node3` 成为新表头！如果阶段四漏写了 `cur->next = NULL` 封口指令，新链表就会瞬间变成 `node3 -> node1 -> node4 -> node2 -> node3 -> ...` 的闭环！任何遍历代码都会陷入死循环并耗尽 CPU 资源。
3. **全局可变状态污染（Mutable Global State）**：
   - 原地篡改 `.data` 段静态链表在单次演示程序中可行，但在真实并发服务或可重入库函数中属于危险反模式——两个线程并发重连同一静态链表会导致链断裂、节点丢失甚至内存破坏。防御性设计应避免共享可变全局拓扑，转而通过只读视图数组排序或线程私有副本进行操作。

### 2. Bomb Lab 全六关逆向技能树收官汇总

至此，OpenSecurityTraining 2013 课程中贯穿 Day 1 至 Day 2 的整个 Binary Bomb 实战演练全部收官。回望一路走来的六道关卡，它们构成了一套环环相扣的 C 语言汇编逆向知识图谱：

| 关卡 | 核心数据结构与控制流 | 关键汇编特征指纹 | 真实工程映射 |
| :--- | :--- | :--- | :--- |
| **Phase 1** | 字符串常量比对 | 调用字符串比对辅助函数、`.rodata` 交叉引用 | 密钥/口令校验、协议头魔数识别 |
| **Phase 2** | 栈数组与单层循环 | 比例变址 `[base + idx*4]`、循环回边递推 | 缓冲区遍历、线性解码/校验和循环 |
| **Phase 3** | `switch-case` 分支 | 边界守卫 + 间接跳转表 `jmp [table + reg*4/8]` | 状态机、字节码解释器、命令分发器 |
| **Phase 4** | 递归辅助函数 | 函数体内 `call` 自身、基线分支与被调用者保存寄存器 | 表达式解析器、目录/语法树递归遍历 |
| **Phase 5** | 字符映射与查表替换 | 按位掩码 `and reg, 0xf` + 字节查找表 `[table + reg]` | S-Box 替换、Base64/自定义编码表 |
| **Phase 6** | 嵌套循环 + 结构体 + 链表重排 | 双层回边、固定偏移 `+0x0/+0x4/+0x8`、指针数组与原地重连 | 内核链表 (`LIST_ENTRY`)、调度队列、恶意配置结构 |

> [!TIP]
> **逆向视角衔接（通向下一课 C++ 分析）**：掌握了 Phase 6 的 C 结构体偏移（`[reg+0x0]`、`[reg+0x8]`）与指针解引用后，你其实已经拿到了下一课《Analyzing C++》的金钥匙！在汇编层面，C++ 对象本质上就是“带隐藏首参 `this` 指针的结构体”，而多态虚函数调用 `call [rax+0x8]` 不过是多了“先从对象偏移 `+0x0` 取出虚表指针 `vptr`，再按偏移取出函数指针并调用”的二级解引用罢了。

## 课后动手小练习

### 练习 1：从汇编判断“升序校验”还是“降序校验”

假设你在某 64 位二进制的 Intel 语法反汇编中看到如下链表检验片段（已知 `rdi` 初始为新表头 `head`，结构体偏移 `+0x0` 为 `int value`，`+0x8` 为 `next` 指针）：

```asm
loop_check:
    mov rdx, QWORD PTR [rdi+0x8]   ; rdx = cur->next
    test rdx, rdx
    je  pass_label
    mov eax, DWORD PTR [rdi]       ; eax = cur->value
    cmp eax, DWORD PTR [rdx]       ; 比较 cur->value 与 cur->next->value
    jg  fail_label                 ; 若条件成立则跳向失败分支
    mov rdi, rdx                   ; cur = cur->next
    jmp loop_check
```

请问该循环要求重排后的单向链表权值满足**单调递增（非递减）**还是**单调递减（非递增）**？如果某两个相邻节点权值相等，会触发 `fail_label` 吗？

<details><summary>点击查看参考答案与解析</summary>

该循环要求重排后的链表满足**单调非递减（升序，允许相邻相等）**，即 `cur->value <= cur->next->value`。

**原理解析**：
1. 在 Intel 语法中，`cmp eax, DWORD PTR [rdx]` 等价于计算 `cur->value - cur->next->value` 并设置标志位。
2. 紧随其后的有符号跳转 `jg fail_label` 表示当 `cur->value > cur->next->value` 时跳向失败分支。
3. 因此只有满足其反面条件 `cur->value <= cur->next->value` 时循环才会继续。当两个相邻节点权值相等时，`jg`（严格大于）不会触发，所以相邻相等是允许通过的。

</details>

### 练习 2：推演漏写“尾节点 `NULL` 封口”的具体后果

对照本文的 `phase6_part2_model.c`（原始链表为 `node1(50) -> node2(15) -> node3(70) -> node4(25) -> NULL`，重排目标序列为 `order = {3, 1, 4, 2}`），假设程序员在 `relink_nodes` 中漏写了最后一行 `cur->next = NULL;`。请写出重连后从 `new_head` (`node3`) 出发打印链表的具体走势，并分析为什么 `verify_descending` 反而可能“侥幸”没死循环。

<details><summary>点击查看参考答案与解析</summary>

若漏写 `cur->next = NULL;`，重排后最后节点 `node2` 的 `next` 字段将保留重连前的旧值——`&node3`！

1. **打印循环走势**：`main` 中的 `for (struct ListNode *p = new_head; p != NULL; p = p->next)` 依赖遇到 `NULL` 才停止，因此会无限打印 `[id=3, val=70] -> [id=1, val=50] -> [id=4, val=25] -> [id=2, val=15] -> [id=3, val=70] -> ...`，陷入死循环。
2. **为何 `verify_descending` 未陷入死循环**：因为 `verify_descending` 采用固定次数计数循环 `for (int i = 0; i < len - 1; i++)`（此处只比对 3 对相邻节点：`node3-node1`、`node1-node4`、`node4-node2`），尚未沿着 `node2->next` 跳回 `node3` 就已经结束并返回 `1`。这也提醒我们在代码审计时：**计次循环会掩盖隐藏的环形链表缺陷，直到后续某个以 `NULL` 为终止条件的遍历函数执行时才集中爆发 DoS 故障。**

</details>

### 练习 3：将 64 位 GDB 验证迁移到无调试符号二进制

本课示例编译时使用了 `-g` 符号信息，因此在 GDB 中可以直接输入 `p node3` 或 `p *(struct ListNode *)$rdi`。假如面对一个被 `strip` 剥离了调试符号的真实 64 位可执行文件，且你在 `verify_descending` 入口断下时看到 `$rdi = 0x555555558040`，请写出不依赖任何结构体符号名称的 GDB 命令来查看当前节点的 `value`、`id` 与 `next` 指针地址。

<details><summary>点击查看参考答案与解析</summary>

在没有调试符号时，可直接结合已知的字段偏移（`+0x0` 为 4B `int`，`+0x4` 为 4B `int`，`+0x8` 为 8B 指针）使用内存转储命令 `x` 或显式地址指针解引用：

```gdb
# 方法一：查看节点完整 16 字节原始数据（前两个 4B 十进制整数 + 后一个 8B 指针）
x/2dw $rdi
x/1gx ($rdi + 8)

# 方法二：用 C 风格强制指针类型转换一次性读取并沿 next 步进
p *(int *)$rdi                   # 读取偏移 +0x0 的 value
p *(int *)($rdi + 4)             # 读取偏移 +0x4 的 id
p/x *(unsigned long *)($rdi + 8) # 读取偏移 +0x8 的 next 节点地址
```

熟练使用裸地址强制类型转换与 `x/` 格式化转储，是在无符号二进制与恶意样本动态分析中不可或缺的核心技能。

</details>

<!-- NEXT_STEP_NAV_START -->
---

> ⬅️ 上一课：[Bomb Lab 第六关上半场复盘：复杂函数分块拆解、嵌套循环校验与结构体布局识别](./21-2013-day2-p6-intro-to-reing-software-phase-6-walkthrough.md) ｜ 📖 [本课目录](./README.md) ｜ ➡️ 下一课：[逆向分析 C++ 二进制程序入门](./23-2013-day2-p8-intro-to-reing-software-analyzing-ccpp.md)
