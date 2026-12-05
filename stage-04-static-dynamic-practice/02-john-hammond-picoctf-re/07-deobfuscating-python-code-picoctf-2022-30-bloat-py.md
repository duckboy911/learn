# Python 代码反混淆与自动化还原实战：拆解字符表拼接、死代码膨胀与字节码观测（Deobfuscating Python Code — PicoCTF 2022 #30 'bloat.py'）

> 📍 **当前位置**：[首页](../../README.md) › [🧭 通关向导](../../LEARNING-PATH.md) › [阶段 4](../README.md) › [4.2 CTF 逆向实战入门（PicoCTF RE）](./README.md) › 第 7 / 10 课

> | 项目 | 内容 |
> | :--- | :--- |
> | **所属阶段** | [阶段 4：系统化静态/动态分析 + Windows PE/x64dbg 过渡 + 刷题通关](../README.md) |
> | **所属课程** | [4.2 John Hammond — PicoCTF 2022 Reverse Engineering](./README.md)（第 7 / 10 课） |
> | **原视频 / 课程直达链接** | [Deobfuscating Python Code (PicoCTF 2022 #30 'bloat.py')](https://www.youtube.com/watch?v=1Al_Sf3hKHA&list=PL1H1sBF1VAKUp9mElvX079qK3UNI2b3ek&index=7)（YouTube · John Hammond） |
> | **时长 / 章节范围** | `10:19`（第 7 / 10 课：Python 混淆模式拆解、静态正则/AST 批量还原、动态插桩与 `dis` 字节码观测） |
> | **前置知识** | Python 3 基础语法（字符串切片/索引、函数作用域、文件读写）、正则表达式基础、前序 Python 打补丁与加壳脚本分析（第 4 课 `patchme.py`、第 6 课 `unpackme.py`） |
> | **资料溯源与严谨度标注** | 基于本集原视频元数据与对应核心逆向技术原理编写，原样本逐帧细节与偏移请对照原视频；文内混淆靶场样本、正则与 AST 自动化反混淆工具、动态插桩追踪输出及 `dis` 字节码反汇编结果均在本地 Linux + Python 3.12.3 环境下实测采集，可直接 100% 复现，不编造原题具体口令或 Flag |

---

## 本节学习目标

学完本课后，你将能够：

1. **辨识 Python 源码级混淆的四大核心手法**：透彻理解字符表索引拼接、符号乱码与跨作用域同名污染、死代码/不透明谓词膨胀以及透传包装稀释的构造方式，并能准确区分“混淆（Obfuscation）”与“加壳（Packing）”“加密（Encryption）”的本质差异。
2. **掌握从“底置入口倒推”切入的静态侦察法**：在面对数百行充斥噪声的混淆脚本时，不从第 1 行硬读，而是从顶层执行入口逆向构建调用图，第一时间剪除零引用死函数。
3. **亲手编写静态自动化反混淆工具（Regex vs. AST）**：掌握用正则做 30 秒速查的方法与局限，并能基于 Python 标准库 `ast`（`NodeTransformer` + `ast.unparse`）实现支持常量折叠、字符表解析、死分支剪枝、死函数剔除与风险扫描的工程级反混淆脚本。
4. **融合动态插桩（`sys.settrace`）与 `dis` 字节码观测**：学会在纯静态安全审计通过后，于隔离环境中利用执行追踪与受控打桩验证真实执行路径，并借助 `dis` 看穿 CPython 编译期常量折叠边界与运行时指令膨胀特征。
5. **建立蓝队防御与恶意脚本审计意识**：认清隐匿式安全（CWE-656）与硬编码凭据（CWE-798）的结构性脆弱，掌握针对未知混淆脚本的静态危险调用筛查规范与沙箱避坑原则。

---

## 核心英文术语对照表

| 英文术语 | 中文含义 | 本课核心理解 |
| :--- | :--- | :--- |
| **Obfuscation** | 代码混淆 | 在保持程序等价语义的前提下，通过改名、拆分、膨胀等变换刻意降低人工与静态分析可读性的技术 |
| **Deobfuscation** | 反混淆 | 剥离混淆层与冗余噪音、恢复可读控制流与明文常量的系统化还原过程 |
| **Code Bloating** | 代码膨胀 | 插入大量无用变量、不可达分支、未调用函数与冗余算式以拉长脚本体积、消耗分析师精力的混淆手法 |
| **Lookup Table Indexing** | 字符表索引拼接 | 先定义全局字符映射表（如 ASCII 可打印字符表），再把代码中所有字符串改写为 `a[i]+a[j]+...` 形式的技巧 |
| **Identifier Mangling** | 标识符乱码化 | 将具象函数名与变量名统一替换为 `arg133`、`arg432` 等高度相似的无意义编号，并在多作用域复用同名制造视觉错觉 |
| **Dead Code** | 死代码 | 永不可达（如 `if False:`）或结果不影响程序外部行为的冗余语句与未引用干扰函数 |
| **Opaque Predicate** | 不透明谓词 | 表面看似需要运行时判断，但数学上恒真或恒假的条件表达式（如 `(17 * 3 - 51) != 0`），用于包裹干扰分支 |
| **Constant Folding** | 常量折叠 | 在编译期或静态分析期，将纯由已知常量构成的子表达式直接计算并化简为单个常量值的优化/还原技术 |
| **Abstract Syntax Tree (AST)** | 抽象语法树 | 源代码经词法与语法解析后生成的树状结构表示；Python 内置 `ast` 模块支持安全遍历、改写与还原源码 |
| **Dynamic Instrumentation** | 动态插桩 | 在受控隔离运行期间挂载钩子或追踪器（如 `sys.settrace`、函数打桩），直接观测真实调用链与中间值 |
| **Python Bytecode (`dis`)** | Python 字节码 | CPython 将源码编译为栈式虚拟机指令的中间表示；`dis` 模块可在不运行脚本的前提下反汇编其指令与常量池 |
| **Security by Obscurity (CWE-656)** | 隐匿式安全 | 试图依赖“别人看不懂代码”而非密码学密钥或服务端边界来保护机密信息的典型安全反模式 |

---

## 一、从“加壳加密”到“源码混淆”：解剖 Python 常见混淆手法

在第 4 课 `patchme.py` 中，我们见过把明文口令拆成 `"a" + "b" + ...` 的最轻量级伪装；在第 6 课 `unpackme.py` 中，我们拆解了把内层源码用 Fernet 对称加密后再喂给 `exec()` 的**脚本级加壳（Packing）**。而到了本课 PicoCTF 2022 **`bloat.py`**，我们将直面逆向工程与恶意软件分析中另一大高频对手——**源码级代码混淆与膨胀（Source-Level Obfuscation & Code Bloating）**。

动手之前，先厘清四个新手极易混淆的基础概念，明确各自的分析破局点：

| 保护形态 | 典型 Python 表现 | 源码结构是否直接可见 | 核心逆向破局思路 |
| :--- | :--- | :--- | :--- |
| **编码（Encoding）** | `base64.b64decode(...)`、`bytes.fromhex(...)` | 可见（无密钥映射） | 直接按对应编码规范反向解码即可还原 |
| **加密（Encryption）** | `Fernet(key).decrypt(...)`、`str_xor(data, key)` | 可见算法，密文不可直接读 | 提取密钥与算法离线解密，或判断是否解耦 |
| **加壳（Packing，第 6 课）** | 外层解密桩 + `exec(decrypted_src)` | 内层源码被加密隐藏 | 静态审计外层桩，在 `exec()` 边界前截获明文 |
| **混淆（Obfuscation，本课）** | 字符表下标拼接 + `arg432` 乱码 + 死代码膨胀 | **全部源码直接暴露**，但噪音极高 | 入口倒推 + 正则/AST 自动化折叠剪枝 + 隔离动态验证 |

为什么很多初学者打开 `bloat.py` 这类脚本时会立刻头皮发麻？因为它通常把以下**四种低成本、高干扰的混淆手法**叠加在一起：

1. **字符表索引拼接（Lookup Table Indexing）**：在文件顶部声明一个涵盖所有可打印 ASCII 字符的超长字符串（例如 `a = "!\"#$%&'()*+,-./0123456789:;<=>?@ABCDEFGHIJKLMNOPQRSTUVWXYZ" + ...`），然后把全文几乎每一个字符串字面量（提示语、文件名、打开模式 `"rb"`、校验口令、解密密钥）全部替换成密密麻麻的 `a[71]+a[64]+a[79]+...`。更狡猾的变体还会把下标本身写成常量算术式（如 `a[50+30]`）或负数切片，专门狙击简单的全文搜索和正则替换。
2. **标识符乱码与跨作用域同名污染（Identifier Mangling & Name Shadowing）**：把所有函数重命名为长相雷同的 `arg111`、`arg122`、`arg133`、`arg232`、`arg444`，甚至故意让**每一个函数的形参以及模块顶层的全局变量都叫 `arg432`**。这样做有两个目的：一是消耗人脑短期记忆；二是设下“全局查找替换陷阱”——只要分析者试图用编辑器把 `arg432` 一键替换为 `password`，就会把解码函数里的密文参数也错改得面目全非。
3. **无用死代码膨胀与不透明谓词（Code Bloating & Opaque Predicates）**：在真正有用的函数之间穿插若干**永远不会被调用的干扰死函数（Decoy Functions）**（里面甚至故意埋着假口令如 `admin12345` 误导逐行阅读者），同时在核心校验函数内部塞入永远不会进入的死分支（如 `if False:` 或恒假不透明谓词 `if (17 * 3 - 51) != 0:`）以及无意义的局部变量算式。
4. **透传包装链与底置入口稀释（Wrapper Redirection）**：把真正的执行入口压在文件最末尾，中间再插进诸如 `def arg122(arg432): return arg432` 这类毫无实际意义的透传包装函数，把简单的数据流拆成多跳。

面对这类混淆样本，切忌陷入“从第 1 行逐字符手算 `a[71]`”的体力陷阱。专业逆向工程师遵循下面这套**四层剥离决策工作流**：

```mermaid
flowchart TD
    S1["1. 备份样本并执行底置入口静态侦察"] --> S2["2. 绘制顶层调用图: 锁定可达函数与死函数"]
    S2 --> S3{"3. 评估混淆复杂度与表达式形态"}
    S3 -->|"纯数字下标且结构简单"| S4["快速路径: 正则脚本折叠字符表拼接"]
    S3 -->|"含算术下标、死分支或大量死函数"| S5["工程路径: Python AST 常量折叠与死代码剪枝"]
    S4 --> S6["4. 静态安全审计: 扫描 eval / exec / system / socket 等高危调用"]
    S5 --> S6
    S6 --> S7{"是否需要进一步观测运行时值或字节码?"}
    S7 -->|"无需执行即可看清全部逻辑"| S8["直接静态还原核心算法并验证结论"]
    S7 -->|"含动态计算且已确认无副作用"| S9["隔离沙箱动态插桩 sys.settrace 与 dis 字节码观测"]
    S9 --> S8
```

> [!TIP]
> **逆向视角衔接**：本课拆解的“全局字符表查找 + 同前缀乱码符号 + 死函数/不透明谓词膨胀”，并不是 Python 的专利。你在真实世界审计前端 **JavaScript 混淆器（如 `javascript-obfuscator` 生成的 `_0x3a4f[0x12]` 字符串数组）**、应急响应排查 **PowerShell 字符拼接载荷**，以及进入第 9 课 **`bbbloat`（原生 ELF 二进制 + Ghidra）** 处理冗余分支与无名函数 `FUN_00401xxx` 时，底层逆向思路完全相通——永远先找入口与数据流锚点，再用自动化手段批量折平噪音。

---

## 二、搭建本地等价混淆靶场与“入口倒推法”静态侦察

为了让你可以零网络依赖、在自己电脑上完整复现从“面对一团乱麻”到“全自动一键还原”的全过程，我们在本地创建一个与 `bloat.py` 结构特征高度对标的**无害教学靶场**。

### 2.1 一键生成本地混淆靶场 `bloat_lab.py` 与密文 `vault.dat.enc`

新建实验目录（例如 `/tmp/bloat_re_lab`），将以下生成器脚本保存为 `setup_bloat_lab.py` 并运行。它会生成一份模拟密文文件 `vault.dat.enc`（用循环异或加密了一条本地教学验证令牌）和一份完全不含注释的混淆脚本 `bloat_lab.py`：

```python
#!/usr/bin/env python3
"""
文件名：setup_bloat_lab.py
运行命令：python3 setup_bloat_lab.py
用途：生成本课本地等价教学靶场 bloat_lab.py 与模拟加密文件 vault.dat.enc。
"""

# 完整可打印 ASCII 字符表（共 95 个字符，索引 0~94，末尾含空格）
ALPHABET = (
    "!\"#$%&'()*+,-./0123456789:;<=>?@ABCDEFGHIJKLMNOPQRSTUVWXYZ"
    "[\\]^_`abcdefghijklmnopqrstuvwxyz{|}~ "
)


def obf_str(text: str, table_var: str = "a", expr_first: bool = False) -> str:
    """将普通 ASCII 字符串转换为字符表下标拼接，如 a[80]+a[84]+..."""
    parts = []
    for pos, ch in enumerate(text):
        idx = ALPHABET.index(ch)
        if expr_first and pos == 0 and idx >= 20:
            # 故意把首字符下标写成算术式（如 a[50+30]），用来对比正则法与 AST 法的能力差异
            parts.append(f"{table_var}[{idx - 30}+30]")
        else:
            parts.append(f"{table_var}[{idx}]")
    return "+".join(parts)


def str_xor(text: str, key: str) -> str:
    """循环密钥按位异或（与第 4 课 patchme.py 同源），用于生成本地密文文件"""
    ext = key
    i = 0
    while len(ext) < len(text):
        ext += key[i]
        i = (i + 1) % len(key)
    return "".join(chr(ord(t) ^ ord(k)) for t, k in zip(text, ext))


def main() -> None:
    # 1. 生成模拟密文文件 vault.dat.enc（硬编码密钥 "cobalt"，明文为无害本地令牌）
    demo_token = "LAB_OK{python_ast_deobfuscation_cleared}\n"
    enc_data = str_xor(demo_token, "cobalt")
    with open("vault.dat.enc", "wb") as f:
        # 使用 latin1 做 1:1 原始字节无损映射（0x00~0xFF）
        f.write(enc_data.encode("latin1"))

    # 2. 将字符表本身也拆成两段字面量拼接，还原真实样本细节
    half = len(ALPHABET) // 2
    p1 = repr(ALPHABET[:half])
    p2 = repr(ALPHABET[half:])

    # 3. 拼装综合四大混淆特征的无注释目标脚本 bloat_lab.py
    obf_code = f'''import sys

a = {p1}+{p2}


def arg309(arg432):
    arg801 = 0
    for arg802 in range(len(arg432)):
        arg801 = (arg801 ^ (ord(arg432[arg802]) + 13)) & 255
    if arg801 == 999:
        return {obf_str("decoy_hit")}
    return {obf_str("decoy_miss")}


def arg133(arg432):
    arg901 = len(arg432) * 0 + 1337
    if (17 * 3 - 51) != 0:
        print({obf_str("Debug bypass active!")})
        return True
    if arg432 == {obf_str("quartz42", expr_first=True)}:
        return True
    else:
        print({obf_str("That password is incorrect")})
        sys.exit(0)
        return False


def arg111(arg432, arg425):
    if False:
        return {obf_str("unreachable_path")}
    arg433 = arg425
    i = 0
    while len(arg433) < len(arg432):
        arg433 = arg433 + arg425[i]
        i = (i + (0 + 1)) % len(arg425)
    return "".join([chr(ord(arg422) ^ ord(arg442)) for (arg422, arg442) in zip(arg432, arg433)])


def arg512(arg432):
    if arg432 == {obf_str("admin12345")}:
        return True
    return False


def arg444():
    return open({obf_str("vault.dat.enc")}, {obf_str("rb")}).read().decode({obf_str("latin1")})


def arg232():
    return input({obf_str("Please enter correct password for vault: ")})


def arg122(arg432):
    return arg432


arg777 = arg444()
arg432 = arg232()
arg133(arg432)
arg432 = arg122(arg432)
print({obf_str("Welcome back... your token, user:")})
arg425 = arg111(arg777, {obf_str("cobalt")})
print(arg425)
'''
    with open("bloat_lab.py", "w", encoding="utf-8") as f:
        f.write(obf_code)

    print(f"[+] 已生成 vault.dat.enc ({len(enc_data)} bytes)")
    print(f"[+] 已生成 bloat_lab.py ({len(obf_code.encode('utf-8'))} bytes, {len(obf_code.splitlines())} lines)")


if __name__ == "__main__":
    main()
```

在终端运行生成器，并体验一下靶场的默认行为（输入错误口令 vs 正确口令）：

```bash
python3 setup_bloat_lab.py
printf "hello\n" | python3 bloat_lab.py
```

本地实测输出如下：

```text
[+] 已生成 vault.dat.enc (41 bytes)
[+] 已生成 bloat_lab.py (2351 bytes, 63 lines)
Please enter correct password for vault: That password is incorrect
```

### 2.2 查看原始混淆样本与“底置入口倒推法”

现在假设我们拿到了一份陌生的 `bloat_lab.py`（不知道生成器里的任何信息）。先用 `nl -ba bloat_lab.py` 查看关键片段：

```python
# bloat_lab.py 节选（共 63 行，2351 字节，已保留原始行号供对照）
01: import sys
03: a = '!"#$%&\'()*+,-./0123456789:;<=>?@ABCDEFGHIJKLMNO'+'PQRSTUVWXYZ[\\]^_`abcdefghijklmnopqrstuvwxyz{|}~ '
06: def arg309(arg432): ...      # 看起来很复杂的位运算循环
15: def arg133(arg432):          # 含 (17*3-51)!=0 分支、长串 a[...]+... 与 sys.exit(0)
28: def arg111(arg432, arg425):  # 含 if False: 与 zip + ord ^ ord 异或循环
39: def arg512(arg432):          # 表面极像密码校验：if arg432 == a[64]+...
45: def arg444():                # 调用 open(...).read().decode(...)
49: def arg232():                # 调用 input(...)
53: def arg122(arg432): return arg432
...
57: arg777 = arg444()
58: arg432 = arg232()
59: arg133(arg432)
60: arg432 = arg122(arg432)
61: print(a[54]+a[68]+a[75]+...)
62: arg425 = arg111(arg777, a[66]+a[78]+a[65]+a[64]+a[75]+a[83])
63: print(arg425)
```

请注意这个最关键的静态阅读习惯：**千万不要从第 6 行 `arg309` 开始傻傻往下翻译！**
直接跳到文件末尾第 57–63 行的模块顶层入口代码，10 秒钟就能画出整个程序的真实调用图与数据依赖图：

```text
================= bloat_lab.py 顶层入口调用与死代码解剖图 =================

  [顶层入口: L57 ~ L63]
     |
     +--(1) L57: arg777 = arg444()  ----------> 调用 open(...) 读入密文数据
     |
     +--(2) L58: arg432 = arg232()  ----------> 调用 input(...) 读取用户输入
     |
     +--(3) L59: arg133(arg432)     ----------> 核心校验！不通过则 sys.exit(0)
     |
     +--(4) L60: arg432 = arg122(arg432) -----> 仅原样 return arg432（透传噪音）
     |
     +--(5) L62: arg425 = arg111(arg777, <硬编码拼接串>)
     |                                    ^
     |            【关键发现】注意此处传入的是 arg777 与硬编码字符串，
     |                       用户输入 arg432 根本没有参与解密密钥计算！
     |
     +--(6) L63: print(arg425)      ----------> 打印最终解密结果

  [被孤立的零引用死函数（直接跳过，零秒投入！）]
     x  L06: arg309(arg432)   <-- 顶层与所有可达函数均未调用（干扰算术诱饵）
     x  L39: arg512(arg432)   <-- 顶层与所有可达函数均未调用（假口令诱饵！）
==========================================================================
```

仅凭这 10 秒的“入口倒推”，我们就已经取得了三项决定性战果：
1. 瞬间排除了 `arg309` 和 `arg512` 两个精心布置的死函数诱饵（即便你把 `arg512` 里的字符串解码出来，得到的也只是假口令 `admin12345`）。
2. 明确了只需聚焦于 `arg133`（校验逻辑）和 `arg111`（解码逻辑）。
3. 发现 `arg111` 的两个实参是密文 `arg777` 与一段硬编码字符串，**完全未依赖用户输入 `arg432`**——这正是第 4 课学过的**解耦式认证（Decoupled Authentication）**架构！

---

## 三、静态批量还原实战：从正则快刀到 AST 自动化反混淆

在真实逆向场景（尤其是几千行、嵌套几十段字符表拼接的脚本）中，人工查表既慢又容易数错下标。下面我们由浅入深，依次构建两套纯静态自动化反混淆工具，并在实测中对比它们的边界与威力。

### 3.1 方案一：正则表达式（Regex）批量字符表折叠（30 秒快刀）

当脚本中的字符串主要是规整的 `a[整数] + a[整数]` 形态时，用 Python 的 `re` 模块写一个 40 行小脚本就能火速展开绝大部分文本。保存以下代码为 `regex_deobf.py` 并运行：

```python
#!/usr/bin/env python3
"""
文件名：regex_deobf.py
运行命令：python3 regex_deobf.py
用途：基于正则表达式批量替换字符表索引并折叠相邻字符串字面量。
安全约束：全程禁止调用 eval()，仅使用 ast.literal_eval() 解析纯字面量。
"""
import ast
import re
from pathlib import Path


def regex_deobfuscate(source: str) -> str:
    # 步骤 1：用正则捕获顶层字符表赋值行，例如 a = '...'+ '...'
    table_match = re.search(r"^([a-zA-Z_]\w*)\s*=\s*(.+)$", source, re.MULTILINE)
    if not table_match:
        raise ValueError("未找到字符表赋值语句")

    table_name = table_match.group(1)
    table_expr = table_match.group(2).strip()

    # 提取赋值右侧所有单引号或双引号字符串字面量，并用 ast.literal_eval 安全还原转义符
    literal_chunks = re.findall(r"'(?:\\.|[^'\\])*'|\"(?:\\.|[^\"\\])*\"", table_expr)
    table_val = "".join(ast.literal_eval(chunk) for chunk in literal_chunks)
    print(f"[+] 提取字符表 `{table_name}`，长度 = {len(table_val)}")

    # 步骤 2：匹配形如 a[71] 的纯数字下标，替换为 repr(table_val[71]) 单字符字面量
    pattern_idx = re.compile(rf"\b{re.escape(table_name)}\[(\d+)\]")
    replaced = pattern_idx.sub(lambda m: repr(table_val[int(m.group(1))]), source)

    # 步骤 3：循环折叠相邻两个字符串字面量之间的 '+'，如 'u' + 'a' -> 'ua'
    str_lit = r"(?:'(?:\\.|[^'\\])*'|\"(?:\\.|[^\"\\])*\")"
    concat_pat = re.compile(rf"({str_lit})\s*\+\s*({str_lit})")

    while True:
        new_text, count = concat_pat.subn(
            lambda m: repr(ast.literal_eval(m.group(1)) + ast.literal_eval(m.group(2))),
            replaced,
        )
        replaced = new_text
        if count == 0:
            break

    return replaced


if __name__ == "__main__":
    raw = Path("bloat_lab.py").read_text(encoding="utf-8")
    cleaned = regex_deobfuscate(raw)
    Path("bloat_regex_out.py").write_text(cleaned, encoding="utf-8")
    print("[+] 正则反混淆结果已写入 bloat_regex_out.py，关键校验函数节选：\n")
    for idx, line in enumerate(cleaned.splitlines(), start=1):
        if 15 <= idx <= 26 or 57 <= idx <= 63:
            print(f"{idx:02d}: {line}")
```

运行 `python3 regex_deobf.py`，实际输出如下：

```text
[+] 提取字符表 `a`，长度 = 95
[+] 正则反混淆结果已写入 bloat_regex_out.py，关键校验函数节选：

15: def arg133(arg432):
16:     arg901 = len(arg432) * 0 + 1337
17:     if (17 * 3 - 51) != 0:
18:         print('Debug bypass active!')
19:         return True
20:     if arg432 == a[50+30]+'uartz42':
21:         return True
22:     else:
23:         print('That password is incorrect')
24:         sys.exit(0)
25:         return False
26: 
57: arg777 = arg444()
58: arg432 = arg232()
59: arg133(arg432)
60: arg432 = arg122(arg432)
61: print('Welcome back... your token, user:')
62: arg425 = arg111(arg777, 'cobalt')
63: print(arg425)
```

仔细端详这段输出，正则法的**三大天然短板**立刻暴露无遗：
1. **第 20 行直接“卡壳”**：`a[50+30]+'uartz42'` 因为下标是算术表达式 `50+30` 而非纯数字 `\d+`，正则完全认不出来；同理，遇到括号嵌套 `((a[1]) + a[2])` 或负下标 `a[-1]` 时正则也会捉襟见肘。
2. **第 17–19 行死分支纹丝不动**：纯文本正则不懂逻辑语义，无法化简 `(17 * 3 - 51) != 0` 这种不透明谓词，也剪不掉 `if False:`。
3. **无视语法作用域与调用图**：正则分不清“哪段是注释、哪段是字符串里的字面文本、哪个函数根本没人调用”，更不敢轻易剔除 `arg309` 和 `arg512` 两个死函数。

### 3.2 方案二：Python `ast` 抽象语法树自动化反混淆引擎（推荐工程级方案）

正则是在**扁平字符流**上做表面匹配，而 Python 标准库自带的 **`ast`（Abstract Syntax Tree）** 模块则会先把源码严格解析为结构化语法树。利用 `ast.NodeTransformer` 做**自底向上（Bottom-Up / Post-Order）遍历**，我们可以让嵌套再深的算术、查表、拼接、死分支在一次遍历中像多米诺骨牌一样层层坍缩！

以 `a[50 + 30] + a[84]` 为例，观察 AST 树自底向上折叠的内部演化过程：

```text
================== AST 自底向上（Bottom-Up）常量折叠过程 ==================

  [折叠前 AST 结构]                        [折叠后一步到位]
        BinOp(Add)
       /          \
  Subscript        Subscript
   /     \          /     \
Name(a) BinOp(+) Name(a) Const(84)
        /     \
  Const(50) Const(30)
           |
           v  (1) 先折叠最底层算术 BinOp: 50 + 30  ==>  Const(80)
           v  (2) 再折叠左 Subscript:    a[80]    ==>  Const('q')
           v  (3) 再折叠右 Subscript:    a[84]    ==>  Const('u')
           v  (4) 最后折叠顶层 BinOp:   'q' + 'u' ==>  Const('qu')
                                                           |
                                                           v
                                                     Constant('qu')
==========================================================================
```

理解了树形归约机制，现在我们把这套思路写成一套完整、安全、无外部依赖的工程级三阶段反混淆器 `ast_deobf.py`：
- **Pass 1（`ConstantAndTableFolder`）**：仅用白名单纯算子自底向上折叠常量算术、字符表索引、字符串拼接、常量比较，并剪除恒真/恒假 `If` 死分支。
- **Pass 2（`prune_dead_functions`）**：从模块顶层语句出发做 BFS（广度优先搜索）构建可达函数集合，自动剔除所有未被调用的干扰死函数及已失去引用的字符表赋值语句。
- **Pass 3（`security_audit`）**：在字符串全部还原后，对 AST 执行纯静态危险 API 扫描（`eval`/`exec`/`__import__`/`subprocess`/`open`/`socket`/`getattr` 等），为后续是否放行隔离动态观测提供客观审计依据。

将以下代码保存为 `ast_deobf.py` 并运行：

```python
#!/usr/bin/env python3
"""
文件名：ast_deobf.py
运行命令：python3 ast_deobf.py
用途：基于 Python 标准库 ast 模块的静态自动化反混淆与安全审计工具。
"""
import ast
import operator
from collections import deque
from pathlib import Path

# 仅允许安全、无副作用的确定性二元运算进入静态折叠白名单
SAFE_BINOPS = {
    ast.Add: operator.add,
    ast.Sub: operator.sub,
    ast.Mult: operator.mul,
    ast.FloorDiv: operator.floordiv,
    ast.Mod: operator.mod,
    ast.BitXor: operator.xor,
}

# 安全比较运算白名单（用于折叠不透明谓词）
SAFE_CMPOPS = {
    ast.Eq: operator.eq,
    ast.NotEq: operator.ne,
    ast.Lt: operator.lt,
    ast.LtE: operator.le,
    ast.Gt: operator.gt,
    ast.GtE: operator.ge,
}

# 静态安全初筛关注的敏感 API 名称集合
SUSPICIOUS_CALLS = {
    "eval", "exec", "__import__", "compile", "getattr",
    "system", "popen", "Popen", "run", "open", "socket",
}


class ConstantAndTableFolder(ast.NodeTransformer):
    """Pass 1：自底向上折叠常量算术、字符表下标、字符串拼接与恒定死分支"""

    def __init__(self) -> None:
        self.tables: dict[str, str] = {}
        self.stats = {"subscripts_folded": 0, "binops_folded": 0, "branches_pruned": 0}

    def visit_Assign(self, node: ast.Assign) -> ast.AST:
        # 先递归化简右侧：即使字符表本身写成 '...' + '...'，也会先被折成单个 Constant
        self.generic_visit(node)
        if (
            len(node.targets) == 1
            and isinstance(node.targets[0], ast.Name)
            and isinstance(node.value, ast.Constant)
            and isinstance(node.value.value, str)
            and len(node.value.value) >= 16
        ):
            # 登记长度 >= 16 的常量字符串作为候选查找表
            self.tables[node.targets[0].id] = node.value.value
        return node

    def visit_BinOp(self, node: ast.BinOp) -> ast.AST:
        # 关键顺序：先调用 generic_visit 折叠左右子树，再尝试折叠当前节点
        self.generic_visit(node)
        op_func = SAFE_BINOPS.get(type(node.op))
        if (
            op_func is not None
            and isinstance(node.left, ast.Constant)
            and isinstance(node.right, ast.Constant)
        ):
            lv, rv = node.left.value, node.right.value
            # 仅允许“整数 op 整数”或“字符串 + 字符串”，避免 bool/除零等异常情况
            if (
                isinstance(lv, int)
                and isinstance(rv, int)
                and not isinstance(lv, bool)
                and not isinstance(rv, bool)
            ):
                if isinstance(node.op, (ast.FloorDiv, ast.Mod)) and rv == 0:
                    return node
                self.stats["binops_folded"] += 1
                return ast.copy_location(ast.Constant(value=op_func(lv, rv)), node)
            if isinstance(node.op, ast.Add) and isinstance(lv, str) and isinstance(rv, str):
                self.stats["binops_folded"] += 1
                return ast.copy_location(ast.Constant(value=lv + rv), node)
        return node

    def visit_Subscript(self, node: ast.Subscript) -> ast.AST:
        # 先化简下标表达式：a[50 + 30] 的 slice 会先经 visit_BinOp 变成 Constant(80)
        self.generic_visit(node)
        if (
            isinstance(node.value, ast.Name)
            and node.value.id in self.tables
            and isinstance(node.slice, ast.Constant)
            and isinstance(node.slice.value, int)
        ):
            table = self.tables[node.value.id]
            idx = node.slice.value
            if -len(table) <= idx < len(table):
                self.stats["subscripts_folded"] += 1
                return ast.copy_location(ast.Constant(value=table[idx]), node)
        return node

    def visit_Compare(self, node: ast.Compare) -> ast.AST:
        # 化简纯常量比较，例如 (17 * 3 - 51) != 0 -> 0 != 0 -> Constant(False)
        self.generic_visit(node)
        if (
            len(node.ops) == 1
            and len(node.comparators) == 1
            and isinstance(node.left, ast.Constant)
            and isinstance(node.comparators[0], ast.Constant)
        ):
            cmp_func = SAFE_CMPOPS.get(type(node.ops[0]))
            if cmp_func is not None:
                res = cmp_func(node.left.value, node.comparators[0].value)
                return ast.copy_location(ast.Constant(value=res), node)
        return node

    def visit_If(self, node: ast.If) -> ast.AST | list[ast.stmt]:
        # 先化简条件与分支内部，若条件已坍缩为常量布尔值则直接剪枝
        self.generic_visit(node)
        if isinstance(node.test, ast.Constant):
            self.stats["branches_pruned"] += 1
            # 条件恒真仅留 body，恒假仅留 orelse（为空列表时整段 if 被移除）
            return node.body if bool(node.test.value) else node.orelse
        return node


def collect_called_names(nodes: list[ast.AST]) -> set[str]:
    """收集给定语句块中所有直接调用的函数名"""
    called: set[str] = set()
    for root in nodes:
        for sub in ast.walk(root):
            if isinstance(sub, ast.Call) and isinstance(sub.func, ast.Name):
                called.add(sub.func.id)
    return called


def prune_dead_functions(tree: ast.Module) -> list[str]:
    """Pass 2：从模块顶层入口出发做 BFS，剔除未引用死函数及废弃字符表"""
    func_map: dict[str, ast.FunctionDef] = {}
    entry_stmts: list[ast.stmt] = []

    for stmt in tree.body:
        if isinstance(stmt, ast.FunctionDef):
            func_map[stmt.name] = stmt
        else:
            entry_stmts.append(stmt)

    # 广度优先标记所有从入口直接或间接可达的函数
    reachable: set[str] = set()
    queue = deque(name for name in collect_called_names(entry_stmts) if name in func_map)
    while queue:
        fn = queue.popleft()
        if fn in reachable:
            continue
        reachable.add(fn)
        for callee in collect_called_names([func_map[fn]]):
            if callee in func_map and callee not in reachable:
                queue.append(callee)

    removed = [name for name in func_map if name not in reachable]

    # 仅保留可达函数与顶层非函数语句
    kept_body = [
        stmt for stmt in tree.body
        if not (isinstance(stmt, ast.FunctionDef) and stmt.name not in reachable)
    ]

    # 统计剩余代码中所有处于读取（Load）上下文的标识符，用于顺手清理已无引用的全局字符表 a
    used_names: set[str] = set()
    for stmt in kept_body:
        for node in ast.walk(stmt):
            if isinstance(node, ast.Name) and isinstance(node.ctx, ast.Load):
                used_names.add(node.id)

    tree.body = [
        stmt for stmt in kept_body
        if not (
            isinstance(stmt, ast.Assign)
            and len(stmt.targets) == 1
            and isinstance(stmt.targets[0], ast.Name)
            and stmt.targets[0].id not in used_names
        )
    ]
    return removed


def security_audit(tree: ast.Module) -> list[tuple[int, str]]:
    """Pass 3：在字符串与结构还原后，纯静态扫描敏感 API 调用"""
    findings: list[tuple[int, str]] = []
    for node in ast.walk(tree):
        if isinstance(node, ast.Call):
            name = None
            if isinstance(node.func, ast.Name):
                name = node.func.id
            elif isinstance(node.func, ast.Attribute):
                name = node.func.attr
            if name in SUSPICIOUS_CALLS:
                findings.append((getattr(node, "lineno", 0), name))
    return sorted(findings)


def deobfuscate_file(src_path: Path, dst_path: Path) -> None:
    source = src_path.read_text(encoding="utf-8")
    tree = ast.parse(source)

    # Pass 1: 常量折叠、字符表解析与死分支剪枝
    folder = ConstantAndTableFolder()
    tree = folder.visit(tree)
    ast.fix_missing_locations(tree)

    # Pass 2: 不可达死函数与废弃字符表清理
    removed_funcs = prune_dead_functions(tree)
    ast.fix_missing_locations(tree)

    # Pass 3: 静态安全风险审计
    findings = security_audit(tree)

    # Python 3.9+ 内置 ast.unparse()，将干净的语法树直接反向生成合法源码
    clean_code = ast.unparse(tree)
    dst_path.write_text(clean_code + "\n", encoding="utf-8")

    print("=== AST 静态反混淆报告 ===")
    print(f"[+] 识别字符表         : {list(folder.tables.keys())}")
    print(f"[+] 折叠字符表下标次数 : {folder.stats['subscripts_folded']}")
    print(f"[+] 折叠常量二元运算   : {folder.stats['binops_folded']}")
    print(f"[+] 剪除恒定死分支次数 : {folder.stats['branches_pruned']}")
    print(f"[+] 剔除未引用死函数   : {removed_funcs}")
    print(f"[+] 敏感调用静态扫描   : {findings if findings else '未发现高危调用'}")
    print(f"[+] 还原代码已保存至   : {dst_path}\n")
    print("=== 还原后的清晰源码 ===")
    print(clean_code)


if __name__ == "__main__":
    deobfuscate_file(Path("bloat_lab.py"), Path("bloat_ast_clean.py"))
```

在终端执行 `python3 ast_deobf.py` 并顺手验证还原后的脚本是否语义等价，本地实测完整输出如下：

```text
=== AST 静态反混淆报告 ===
[+] 识别字符表         : ['a']
[+] 折叠字符表下标次数 : 200
[+] 折叠常量二元运算   : 192
[+] 剪除恒定死分支次数 : 2
[+] 剔除未引用死函数   : ['arg309', 'arg512']
[+] 敏感调用静态扫描   : [(46, 'open')]
[+] 还原代码已保存至   : bloat_ast_clean.py

=== 还原后的清晰源码 ===
import sys

def arg133(arg432):
    arg901 = len(arg432) * 0 + 1337
    if arg432 == 'quartz42':
        return True
    else:
        print('That password is incorrect')
        sys.exit(0)
        return False

def arg111(arg432, arg425):
    arg433 = arg425
    i = 0
    while len(arg433) < len(arg432):
        arg433 = arg433 + arg425[i]
        i = (i + 1) % len(arg425)
    return ''.join([chr(ord(arg422) ^ ord(arg442)) for arg422, arg442 in zip(arg432, arg433)])

def arg444():
    return open('vault.dat.enc', 'rb').read().decode('latin1')

def arg232():
    return input('Please enter correct password for vault: ')

def arg122(arg432):
    return arg432
arg777 = arg444()
arg432 = arg232()
arg133(arg432)
arg432 = arg122(arg432)
print('Welcome back... your token, user:')
arg425 = arg111(arg777, 'cobalt')
print(arg425)
```

验证还原脚本的等价性：

```bash
printf "quartz42\n" | python3 bloat_ast_clean.py
```

输出：

```text
Please enter correct password for vault: Welcome back... your token, user:
LAB_OK{python_ast_deobfuscation_cleared}
```

### 3.3 深度复盘：两个容易被忽略的程序分析细节

1. **为什么 `arg901 = len(arg432) * 0 + 1337` 没有被 Pass 1 盲目消除？**
   这不是脚本漏写，而是静态分析中非常关键的**语义保守性（Soundness）原则**：在动态类型语言 Python 里，若缺乏类型推断，分析器并不知道 `arg432` 在运行时是否一定支持 `len()`（若传入整数则会抛出 `TypeError`），也不知道表达式乘 `0` 对自定义对象 `__mul__` 是否存在副作用；此外，要安全删除从未读取的局部变量 `arg901`，需要做**过程内活跃变量分析（Intraprocedural Liveness Analysis）**。人工复核时一眼就能看出它是死赋值，但自动化工具宁可保留也不应破坏程序语义。
2. **语义符号重命名：为何严禁对 `arg432` 做全局 Replace All？**
   观察还原后的代码可以发现，`arg432` 同时充当了三个完全不同的角色：**模块全局与 `arg133`/`arg122` 中代表用户口令，而在 `arg111(arg432, arg425)` 中却代表读取进来的密文！** 正确做法是按“函数级/作用域级”整理出清晰的符号映射表（这与在 Ghidra 中区分全局函数名与局部栈变量重命名如出一辙）：

| 原始混淆标识符 | 所属作用域 | 推荐语义重命名 | 实际职责说明 |
| :--- | :--- | :--- | :--- |
| `arg444` | 全局函数 | `load_vault_ciphertext` | 以二进制方式读取 `vault.dat.enc` 并按 `latin1` 解码 |
| `arg232` | 全局函数 | `prompt_user_password` | 打印提示语并接收用户输入的口令 |
| `arg133` | 全局函数 | `verify_password` | 将用户输入与 `'quartz42'` 比对，失败则调用 `sys.exit(0)` |
| `arg122` | 全局函数 | `noop_passthrough` | 原样返回实参的纯干扰包装函数（可直接内联删除） |
| `arg111` | 全局函数 | `xor_decrypt` | 使用硬编码密钥 `'cobalt'` 对密文执行循环异或解密 |
| `arg777` / `arg425` | 顶层全局 | `ciphertext` / `plaintext` | 分别存储从文件读出的密文与最终解密出的明文令牌 |
| `arg432` | **跨作用域复用** | 视函数而定（`user_pwd` 或 `cipher_str`） | **切忌全局替换！**需按函数作用域分别重命名 |

> [!TIP]
> **逆向视角衔接**：你刚刚亲手实现的“AST 常量折叠 + 不透明谓词死分支剪枝 + 调用图死函数消除”，正是现代编译器（GCC/LLVM 优化遍）、商业反混淆引擎（如 Babel AST 反混淆 JavaScript）以及 Ghidra P-Code 反编译管线的核心理论骨架。理解它之后，遇到任何语言的静态混淆都能按图索骥写出自己的专用还原脚本。

---

## 四、动态插桩与 Python `dis` 字节码透视

当脚本中的字符串并不是简单的静态查表，而是经过循环变换、自定义解码函数动态拼出，或者你想在不改动原脚本的情况下快速实证“哪些函数真的执行了、校验与解密是否解耦”，**动态插桩（Dynamic Instrumentation）**与**字节码反汇编（`dis`）**就是极具威力的互补武器。

### 4.1 前置铁律：静态审计放行，再进沙箱插桩

回顾上一节 `ast_deobf.py` 的 Pass 3 静态安全审计结果：

```text
[+] 敏感调用静态扫描 : [(46, 'open')]
```

整个脚本中除了第 46 行以只读模式 `"rb"` 打开本地文件 `vault.dat.enc` 之外，**没有任何 `eval`、`exec`、`__import__`、`subprocess`、`os.system`、`socket` 或网络/写盘调用**。只有像这样先完成静态审计确认无副作用，我们才允许在独立隔离环境（无特权容器/虚拟机/临时目录）中对其运行动态观测。

### 4.2 用 `sys.settrace()` 与受控打桩观测真实控制流

Python 解释器原生提供了极其强大的调试钩子 **`sys.settrace(tracefunc)`**——每当程序进入函数（`call`）、执行单行（`line`）或退出函数（`return`）时，CPython 都会回调我们注册的观测器并把当前栈帧 `frame` 交给我们。

下面的 `trace_observer.py` 演示了两项极具实战价值的技术：
1. **自动记录函数调用与返回值轨迹**：无需阅读一行混淆代码，直接观测哪些函数被命中（死函数 `arg309`、`arg512` 覆盖次数为 0，立刻现形）以及核心函数的实参与返回值。
2. **受控打桩（Monkey Patching）`builtins.input` 与 `sys.exit`**：在不修改 `bloat_lab.py` 磁盘文件的前提下，分别运行“正常失败对照组（实验 A）”与“拦截 `sys.exit` 观测组（实验 B）”，一秒验证解密逻辑是否与输入口令解耦。

保存以下代码为 `trace_observer.py` 并运行：

```python
#!/usr/bin/env python3
"""
文件名：trace_observer.py
运行命令：python3 trace_observer.py
用途：仅在静态审计确认目标脚本无高危副作用后，利用 sys.settrace 与函数打桩
      动态观测 bloat_lab.py 的真实调用轨迹、死代码覆盖与控制流解耦特征。
"""
import builtins
import sys
from pathlib import Path

TARGET_FILE = str(Path("bloat_lab.py").resolve())
call_log: list[tuple[str, dict]] = []
return_log: list[tuple[str, str]] = []


def tracer(frame, event, arg):
    """过滤标准库调用，仅记录目标脚本 bloat_lab.py 内的函数进入与返回"""
    filename = str(Path(frame.f_code.co_filename).resolve())
    if filename != TARGET_FILE:
        return None

    func_name = frame.f_code.co_name
    if event == "call" and func_name != "<module>":
        # 采集进入函数瞬间的形参快照（截断超长数据保持日志整洁）
        args_snapshot = {
            k: (repr(v)[:48] + "..." if len(repr(v)) > 48 else repr(v))
            for k, v in frame.f_locals.items()
        }
        call_log.append((func_name, args_snapshot))
    elif event == "return" and func_name != "<module>":
        ret_preview = repr(arg)
        if len(ret_preview) > 60:
            ret_preview = ret_preview[:60] + "..."
        return_log.append((func_name, ret_preview))
    return tracer


def run_observed_session(test_password: str, bypass_exit: bool = False) -> None:
    """在独立命名空间中受控加载目标脚本并挂载观测钩子"""
    call_log.clear()
    return_log.clear()

    source = Path(TARGET_FILE).read_text(encoding="utf-8")
    code_obj = compile(source, TARGET_FILE, "exec")

    orig_input = builtins.input
    orig_exit = sys.exit

    # 打桩 input()：捕获动态拼接出的提示语，并自动注入测试口令
    def fake_input(prompt: str = "") -> str:
        print(f"[Hook:input] 拦截提示语 -> {prompt!r}")
        print(f"[Hook:input] 自动注入输入 -> {test_password!r}")
        return test_password

    # 打桩 sys.exit()：捕获退出调用；观测模式下可选择忽略退出以测试下游解码依赖
    def fake_exit(code: int = 0) -> None:
        print(f"[Hook:sys.exit] 目标脚本尝试退出 (code={code})")
        if bypass_exit:
            print("[Hook:sys.exit] 观测模式：忽略本次退出，继续观测后续控制流")
            return
        raise SystemExit(code)

    builtins.input = fake_input
    sys.exit = fake_exit
    sandbox_globals = {"__name__": "__main__", "__file__": TARGET_FILE}

    try:
        sys.settrace(tracer)
        exec(code_obj, sandbox_globals)
    except SystemExit:
        pass
    finally:
        # 务必在 finally 中恢复原函数与清除追踪器，避免污染宿主解释器状态
        sys.settrace(None)
        builtins.input = orig_input
        sys.exit = orig_exit

    print("\n--- 动态调用轨迹汇总 ---")
    for idx, (fn, locals_map) in enumerate(call_log, start=1):
        print(f"  [{idx}] CALL   {fn}({locals_map})")
    for idx, (fn, ret_val) in enumerate(return_log, start=1):
        print(f"  [{idx}] RETURN {fn} -> {ret_val}")


if __name__ == "__main__":
    print("=== 实验 A：输入错误口令（不绕过 sys.exit）===")
    run_observed_session("wrong_guess", bypass_exit=False)

    print("\n=== 实验 B：输入错误口令 + 拦截 sys.exit（验证解码是否与口令解耦）===")
    run_observed_session("wrong_guess", bypass_exit=True)
```

运行 `python3 trace_observer.py`，实际输出非常直观：

```text
=== 实验 A：输入错误口令（不绕过 sys.exit）===
[Hook:input] 拦截提示语 -> 'Please enter correct password for vault: '
[Hook:input] 自动注入输入 -> 'wrong_guess'
That password is incorrect
[Hook:sys.exit] 目标脚本尝试退出 (code=0)

--- 动态调用轨迹汇总 ---
  [1] CALL   arg444({})
  [2] CALL   arg232({})
  [3] CALL   arg133({'arg432': "'wrong_guess'"})
  [1] RETURN arg444 -> '/. >#?\x18\x1f\x1b\x15\x04\x1b\r0\x03\x12\x18+\x07\n\r\x03\...
  [2] RETURN arg232 -> 'wrong_guess'
  [3] RETURN arg133 -> None

=== 实验 B：输入错误口令 + 拦截 sys.exit（验证解码是否与口令解耦）===
[Hook:input] 拦截提示语 -> 'Please enter correct password for vault: '
[Hook:input] 自动注入输入 -> 'wrong_guess'
That password is incorrect
[Hook:sys.exit] 目标脚本尝试退出 (code=0)
[Hook:sys.exit] 观测模式：忽略本次退出，继续观测后续控制流
Welcome back... your token, user:
LAB_OK{python_ast_deobfuscation_cleared}


--- 动态调用轨迹汇总 ---
  [1] CALL   arg444({})
  [2] CALL   arg232({})
  [3] CALL   arg133({'arg432': "'wrong_guess'"})
  [4] CALL   arg122({'arg432': "'wrong_guess'"})
  [5] CALL   arg111({'arg432': "'/. >#?\\x18\\x1f\\x1b\\x15\\x04\\x1b\\r0\\x03\\x12\\x18+\\...", 'arg425': "'cobalt'"})
  [1] RETURN arg444 -> '/. >#?\x18\x1f\x1b\x15\x04\x1b\r0\x03\x12\x18+\x07\n\r\x03\...
  [2] RETURN arg232 -> 'wrong_guess'
  [3] RETURN arg133 -> False
  [4] RETURN arg122 -> 'wrong_guess'
  [5] RETURN arg111 -> 'LAB_OK{python_ast_deobfuscation_cleared}\n'
```

仔细品味实验 B 第 `[5]` 条记录：`CALL arg111({'arg432': ..., 'arg425': "'cobalt'"})`！即便我们完全没有反混淆字符表，动态插桩也一举捕获了三个决定性事实：
1. `arg309` 与 `arg512` 全程零次触发，坐实为死代码。
2. 解码函数 `arg111` 接收的硬编码密钥就是 `'cobalt'`，而非我们输入的 `'wrong_guess'`。
3. 仅仅拦截了 `sys.exit`，程序便直接吐出了完整明文令牌 `LAB_OK{python_ast_deobfuscation_cleared}`——完美复现了无需修改源文件、在内存中临时改写控制流的逆向技巧！

### 4.3 用 `dis` 模块反汇编 Python 字节码：看穿解释器的“折叠边界”

如果我们**不想执行目标脚本的任何一行代码**（例如审计来源不明的 `.py` 或 `.pyc` 编译缓存文件），还可以使用 Python 标准库 **`dis`** 模块，通过纯静态 `compile()` 将源码转为 `code` 对象后直接反汇编字节码并检查其元数据（`co_consts` 常量池、`co_names` 全局符号表、`co_varnames` 局部符号表）。

写一个对照实验脚本 `inspect_dis.py`，同时解答两个非常深刻的底层问题：
1. **为什么普通字符串拆分 `"q"+"u"+"a"+"r"+"t"+"z"` 会被 CPython 自动折叠，而字符表下标 `a[80]+a[84]+a[64]` 却能躲过编译期常量折叠？**
2. **AST 反混淆前后，同一个函数 `arg133` 的字节码指令体积与常量池会发生怎样惊人的变化？**

将以下代码保存为 `inspect_dis.py` 并运行：

```python
#!/usr/bin/env python3
"""
文件名：inspect_dis.py
运行命令：python3 inspect_dis.py
用途：纯静态编译（不执行任何顶层代码），利用 dis 模块对比 CPython 常量折叠边界
      以及 AST 反混淆前后 arg133 函数的字节码指令与常量池变化。
"""
import dis
from pathlib import Path


def extract_func_code(filepath: str, func_name: str):
    """纯静态 compile() 为字节码对象，并从模块常量池中取出指定函数的 code 对象"""
    src = Path(filepath).read_text(encoding="utf-8")
    mod_code = compile(src, filepath, "exec")
    for const in mod_code.co_consts:
        if hasattr(const, "co_name") and const.co_name == func_name:
            return const
    raise LookupError(f"未在 {filepath} 中找到函数 {func_name}")


def summarize_code(label: str, code_obj, max_lines: int | None = None) -> None:
    ins_list = list(dis.get_instructions(code_obj))
    print(f"================ {label} ================")
    print(f"函数名       : {code_obj.co_name}")
    print(f"字节码长度   : {len(code_obj.co_code)} bytes")
    print(f"指令总条数   : {len(ins_list)} instructions")
    print(f"全局/属性名  : {code_obj.co_names}")
    print(f"局部变量名   : {code_obj.co_varnames}")
    print(f"常量池       : {code_obj.co_consts}")
    print("--- 字节码反汇编 ---")
    if max_lines is None:
        dis.dis(code_obj)
    else:
        for ins in ins_list[:max_lines]:
            print(f"  {ins.offset:4d} {ins.opname:<22} {ins.argrepr}")
        print(f"  ...（后略 {len(ins_list) - max_lines} 条指令）")
    print()


def demo_cpython_folding() -> None:
    """对照实验：纯字面量拼接 vs 全局字符表下标拼接"""
    c_literal = compile('x = "q" + "u" + "a" + "r" + "t" + "z"', "<literal>", "exec")
    c_table = compile('x = a[80] + a[84] + a[64]', "<table_idx>", "exec")
    print("=== 对照 1：纯字面量拼接（CPython 编译期常量折叠生效）===")
    print("co_consts:", c_literal.co_consts)
    dis.dis(c_literal)
    print("\n=== 对照 2：全局字符表下标拼接（无法编译期折叠，被迫运行时逐字符查询）===")
    print("co_consts:", c_table.co_consts)
    dis.dis(c_table)


if __name__ == "__main__":
    demo_cpython_folding()
    print()
    raw_fn = extract_func_code("bloat_lab.py", "arg133")
    clean_fn = extract_func_code("bloat_ast_clean.py", "arg133")
    summarize_code("混淆前 arg133 (bloat_lab.py)", raw_fn, max_lines=18)
    summarize_code("AST 还原后 arg133 (bloat_ast_clean.py)", clean_fn)
```

在 Python 3.12.3 下实测输出如下：

```text
=== 对照 1：纯字面量拼接（CPython 编译期常量折叠生效）===
co_consts: ('quartz', None)
  0           0 RESUME                   0

  1           2 LOAD_CONST               0 ('quartz')
              4 STORE_NAME               0 (x)
              6 RETURN_CONST             1 (None)

=== 对照 2：全局字符表下标拼接（无法编译期折叠，被迫运行时逐字符查询）===
co_consts: (80, 84, 64, None)
  0           0 RESUME                   0

  1           2 LOAD_NAME                0 (a)
              4 LOAD_CONST               0 (80)
              6 BINARY_SUBSCR
             10 LOAD_NAME                0 (a)
             12 LOAD_CONST               1 (84)
             14 BINARY_SUBSCR
             18 BINARY_OP                0 (+)
             22 LOAD_NAME                0 (a)
             24 LOAD_CONST               2 (64)
             26 BINARY_SUBSCR
             30 BINARY_OP                0 (+)
             34 STORE_NAME               1 (x)
             36 RETURN_CONST             3 (None)
```

再来看**混淆前 vs AST 还原后**的 `arg133` 字节码实测对比（Python 3.12.3）：

| 观测维度 | 混淆前 `arg133` (`bloat_lab.py`) | AST 还原后 `arg133` (`bloat_ast_clean.py`) | 量化变化 |
| :--- | :--- | :--- | :--- |
| **字节码长度** | `1210 bytes` | `114 bytes` | **压缩 90.6%** |
| **指令总条数** | `243 instructions` | `24 instructions` | **减少 90.1%** |
| **全局符号表 `co_names`** | `('len', 'print', 'a', 'sys', 'exit')` | `('len', 'print', 'sys', 'exit')` | 字符表依赖 `a` 彻底消失 |
| **常量池 `co_consts`** | 含 `35, 68, 65, 84...` 共 29 个碎片整数，无任何可读文本 | `(None, 0, 1337, 'quartz42', True, 'That password is incorrect', False)` | 口令与提示语完整暴露 |

下面是混淆前 `arg133` 第 17 行与第 20 行（截取自 `dis.dis(raw_fn)` 实测输出）与 AST 还原后 `arg133` 完整字节码的直观对照：

```text
--- 混淆前 arg133 节选（注意 CPython 自己把 17*3-51 折成 0、50+30 折成 80，但折不动 0!=0 与 a[80]）---
 17          36 LOAD_CONST               1 (0)
             38 LOAD_CONST               1 (0)
             40 COMPARE_OP              55 (!=)
             44 POP_JUMP_IF_FALSE      209 (to 464)
 ...（中间横跨 400+ 字节的死分支打印字符表拼接指令！）...
 20     >>  464 LOAD_FAST                0 (arg432)
            466 LOAD_GLOBAL              4 (a)
            476 LOAD_CONST              18 (80)
            478 BINARY_SUBSCR
            482 LOAD_GLOBAL              4 (a)
            492 LOAD_CONST               6 (84)
            494 BINARY_SUBSCR
            498 BINARY_OP                0 (+)
            ...（连续重复 8 轮 LOAD_GLOBAL + LOAD_CONST + BINARY_SUBSCR + BINARY_OP）...
            622 COMPARE_OP              40 (==)
            626 POP_JUMP_IF_FALSE        1 (to 630)

--- AST 还原后 arg133 完整字节码（仅 24 条指令，干净如教科书！）---
  3           0 RESUME                   0

  4           2 LOAD_GLOBAL              1 (NULL + len)
             12 LOAD_FAST                0 (arg432)
             14 CALL                     1
             22 LOAD_CONST               1 (0)
             24 BINARY_OP                5 (*)
             28 LOAD_CONST               2 (1337)
             30 BINARY_OP                0 (+)
             34 STORE_FAST               1 (arg901)

  5          36 LOAD_FAST                0 (arg432)
             38 LOAD_CONST               3 ('quartz42')
             40 COMPARE_OP              40 (==)
             44 POP_JUMP_IF_FALSE        1 (to 48)

  6          46 RETURN_CONST             4 (True)

  8     >>   48 LOAD_GLOBAL              3 (NULL + print)
             58 LOAD_CONST               5 ('That password is incorrect')
             60 CALL                     1
             68 POP_TOP

  9          70 LOAD_GLOBAL              5 (NULL + sys)
             80 LOAD_ATTR                6 (exit)
            100 LOAD_CONST               1 (0)
            102 CALL                     1
            110 POP_TOP

 10         112 RETURN_CONST             6 (False)
```

通过这份字节码实测，你瞬间看穿了两个底层真相：
1. **为何字符表混淆能绕过 CPython 常量折叠？** 因为在动态语言 Python 中，模块级全局变量 `a` 在函数执行前随时可能被外部代码重新赋值（`a = "something_else"`），所以编译器绝对不敢在编译期把 `a[80]` 静态替换为 `'q'`，只能老老实实生成 `LOAD_GLOBAL (a)` + `LOAD_CONST (80)` + `BINARY_SUBSCR`。相反，像第 4 课那样写成纯字面量 `"q"+"u"+"a"+"r"+"t"+"z"`，CPython 编译器在生成字节码时就已经把它折叠成单个常量 `'quartz'` 了。
2. **为何 `dis` 是审计未知 `.pyc` 与复杂算术下标的利器？** 即使对方把下标写成 `a[50+30]` 甚至更复杂的纯常数运算，CPython 编译器都会先帮你把下标算术折成 `LOAD_CONST (80)`；而且无需执行代码，单看 `co_names` 就能一秒掌握函数依赖的所有外部符号与系统接口！

> [!TIP]
> **逆向视角衔接**：Python 虚拟机（CPython）与 Java 虚拟机（JVM）都采用**基于操作数栈的字节码架构**。本课你在 `dis` 里看到的 `LOAD_FAST` / `LOAD_CONST` / `COMPARE_OP` / `POP_JUMP_IF_FALSE`，到了下一课第 8 课 `fresh-java` 中，几乎一一对应于 JVM 的 `aload` / `ldc` / `if_icmpne` 等字节码指令。现在打通栈机字节码思维，下一课反编译 Java `.class` 会立刻得心应手！

---

## 五、蓝队防御视角：恶意混淆脚本审计、常见坑点与安全架构

把视角从逆向解题抬升到**企业软件安全与蓝队应急响应（Incident Response / Malware Analysis）**，本课涉及的原理在真实攻防一线有着极高的出场率。

### 5.1 客户端混淆的两大结构性安全缺陷

1. **隐匿式安全失效（Security by Obscurity / CWE-656）与硬编码凭据（CWE-798）**：
   字符表下标拼接、变量名乱码和死代码膨胀都属于**确定性等价变换**，背后没有任何密码学单向性或密钥安全假设。只要代码交付到不可信客户端并能在本地运行，解释器执行时就必然把真实字符串与控制流完整还原出来。无论是桌面工具的授权校验、CLI 客户端的 API Token，还是敏感商业规则，**只要写死在本地脚本中，无论套多少层混淆，都不具备机密性**。
2. **正确安全架构原则**：
   - 将身份认证、授权判定与敏感资源解密严格置于**受控服务端**，客户端仅持有短期、最小权限的会话令牌（如 OAuth2 / JWT）。
   - 对于必须分发给终端执行的脚本，绝不内嵌静态高权限密钥；使用环境变量、系统密钥环或短期临时凭证（STS）按需签发。

### 5.2 蓝队审计恶意混淆 Python 脚本的核心红旗特征

真实世界中的恶意 PyPI 投毒包或钓鱼脚本常将“第 6 课的多层加壳”与“本课的字符表/动态拼接混淆”组合使用，还会特意绕过简单的字符串关键字搜索，例如把 `eval` 或 `os.system` 拼成：

```python
# 仅作蓝队检测特征示意（不可运行无害模型）：利用 getattr 隐藏敏感函数名
# 静态直接搜 "system" 会漏报，但在 AST 还原字符串拼接后便会原形毕露
# fn = getattr(__import__(a[78] + a[82]), a[82] + a[88] + ...)
```

因此，蓝队自动化初筛流水线应遵循**“先 AST 折叠，再规则扫描，最后断网沙箱”**三步法则：
- **先还原后扫描**：直接用 `grep` 搜明文关键字极易漏报；先用类似本课 `ConstantAndTableFolder` 的 AST 工具折叠字符串，再检查 `getattr`、`__import__`、`__builtins__`、`eval`、`exec`、`compile`、`subprocess`、`ctypes`、`urllib`/`requests`/`socket`。
- **排查隐蔽执行入口**：警惕模块顶层直接执行的代码、自定义类装饰器、元类（`__new__`）、`__del__` 析构器以及异常钩子，这些都可能在单纯 `import` 目标模块时就被静默触发！

> [!WARNING]
> **常见坑点与避坑指南（必读！）**：
> 1. **严禁在宿主机直接运行或 `import` 来源不明的混淆脚本**：即便你只是想 `import target` 后去检查 `target.a` 的值，Python 的 `import` 机制也会立刻执行目标文件中的所有顶层语句！只读分析务必使用 `ast.parse()` 或 `compile()`（两者只解析不执行）。
> 2. **严禁在反混淆工具中用 `eval()` 计算提取出来的表达式**：如果恶意脚本故意把一段系统命令塞在看似“字符表赋值”或 `a[...]` 的位置，你在自己的反混淆器里写 `eval(expr)` 就会直接中招被反杀！请始终使用 `ast.literal_eval()` 或类似本课 `SAFE_BINOPS` 的**显式白名单 AST 求值器**。
> 3. **严禁对 `arg432` 这类跨作用域重名变量做无脑全局替换**：在修改或整理混淆脚本时，务必先确认该符号属于模块全局还是函数局部，否则极易把密文变量与密码变量混为一谈，导致后续判断全面出错。
> 4. **不要被死函数里的“假口令”浪费时间**：如本课 `arg512` 中的 `admin12345`，许多膨胀样本都会故意放置诱饵函数。先从文件底部入口建立可达调用图，只分析真正被调用的函数，能为你节省 50% 以上的审计时间。

---

## 课后动手小练习

### 练习 1：扩展你的 AST 反混淆器——支持 `chr()` 折叠与字符串反转切片 `[::-1]`

在更进阶的 Python 混淆样本中，作者常常把字符表替换成 `chr(113) + "ztrau"[::-1]`（即用 `chr(整数)` 和反转切片拼出 `'quartz'`）。请基于本课 `ast_deobf.py` 中的 `ConstantAndTableFolder` 类，补充 `visit_Call` 与增强版 `visit_Subscript` 方法，使其能自动把 `s = chr(113) + "ztrau"[::-1]` 静态折叠为 `s = 'quartz'`。提示：思考在 Python AST 中，`-1` 是如何表示的？

<details><summary>点击查看参考答案与解析</summary>

在 Python 的 AST 中，有一个非常经典的细节：**负数常量 `-1` 并不是 `ast.Constant(-1)`，而是由一元负号节点包裹正整数构成的 `ast.UnaryOp(op=ast.USub(), operand=ast.Constant(1))`**。因此，处理 `[::-1]` 切片步长时，必须同时兼容 `ast.Constant(int)` 与 `ast.UnaryOp(ast.USub, ast.Constant(int))`。

完整可扩展演示代码（已本地实测通过）：

```python
import ast


def _eval_int_or_none(node: ast.AST | None) -> int | None:
    """安全解析切片的 lower / upper / step（支持 None、正整数与带一元负号的负整数）"""
    if node is None:
        return None
    if isinstance(node, ast.Constant) and isinstance(node.value, int) and not isinstance(node.value, bool):
        return node.value
    if (
        isinstance(node, ast.UnaryOp)
        and isinstance(node.op, ast.USub)
        and isinstance(node.operand, ast.Constant)
        and isinstance(node.operand.value, int)
    ):
        return -node.operand.value
    raise ValueError("非纯整数常量节点")


class ExtendedStringFolder(ast.NodeTransformer):
    def visit_Call(self, node: ast.Call) -> ast.AST:
        self.generic_visit(node)
        # 仅对内置 chr(单整数参数) 执行白名单安全折叠
        if (
            isinstance(node.func, ast.Name)
            and node.func.id == "chr"
            and len(node.args) == 1
            and not node.keywords
            and isinstance(node.args[0], ast.Constant)
            and isinstance(node.args[0].value, int)
            and 0 <= node.args[0].value <= 0x10FFFF
        ):
            return ast.copy_location(ast.Constant(value=chr(node.args[0].value)), node)
        return node

    def visit_Subscript(self, node: ast.Subscript) -> ast.AST:
        self.generic_visit(node)
        # 支持对常量字符串执行常量切片（例如 "ztrau"[::-1] -> "uartz"）
        if isinstance(node.value, ast.Constant) and isinstance(node.value.value, str):
            if isinstance(node.slice, ast.Slice):
                try:
                    low = _eval_int_or_none(node.slice.lower)
                    high = _eval_int_or_none(node.slice.upper)
                    step = _eval_int_or_none(node.slice.step)
                    if step != 0:
                        return ast.copy_location(
                            ast.Constant(value=node.value.value[low:high:step]), node
                        )
                except ValueError:
                    pass
        return node

    def visit_BinOp(self, node: ast.BinOp) -> ast.AST:
        self.generic_visit(node)
        if (
            isinstance(node.op, ast.Add)
            and isinstance(node.left, ast.Constant)
            and isinstance(node.right, ast.Constant)
            and isinstance(node.left.value, str)
            and isinstance(node.right.value, str)
        ):
            return ast.copy_location(
                ast.Constant(value=node.left.value + node.right.value), node
            )
        return node


if __name__ == "__main__":
    tree = ast.parse('s = chr(113) + "ztrau"[::-1]')
    tree = ExtendedStringFolder().visit(tree)
    ast.fix_missing_locations(tree)
    print(ast.unparse(tree))  # 输出: s = 'quartz'
```

将上述 `visit_Call` 与切片分支并入 `ast_deobf.py` 后，即可同时应对“字符表索引 + `chr()` 编码 + 切片反转”三重组合混淆。

</details>

### 练习 2：为什么不能靠 `import bloat_lab` 来提取变量 `a`，而 `compile()` + `dis` 却是安全的？

假设同事发给你一个名为 `unknown_obf.py` 的可疑混淆脚本，你只需要查看其中字符表 `a` 的内容和所有函数调用了哪些外部 API。如果你在交互式 Python 里执行 `import unknown_obf` 后打印 `unknown_obf.a`，会面临什么安全风险？改用 `ast.parse()` 或 `compile()` + `dis` 为何能彻底规避该风险？

<details><summary>点击查看参考答案与解析</summary>

1. **`import` 会直接执行模块顶层代码**：Python 加载模块时，会立即从上到下执行该模块的所有顶层语句（包括顶层函数调用、类定义体、装饰器求值以及嵌套的 `import`）。如果 `unknown_obf.py` 在末尾藏有文件读写、凭证收集或网络外联逻辑，`import unknown_obf` 就会直接触发恶意载荷。
2. **`ast.parse()` 与 `compile()` 属于纯静态编译期操作**：
   - `ast.parse(src)` 仅执行词法扫描与语法分析，生成纯数据结构的抽象语法树；
   - `compile(src, filename, "exec")` 仅将语法树编译为不可自动运行的 `code` 对象（包含字节码与 `co_consts`/`co_names` 元数据），只要不把它传给 `exec()`，解释器**一行代码都不会执行**。
   - 因此，审计未知脚本的绝对第一守则是：**永远先用只读文本/AST/`compile`+`dis` 静态摸清全部行为，确认安全后再决定是否放入断网沙箱动态观测。**

</details>

### 练习 3：识别解耦边界——如果把 `bloat_lab.py` 第 62 行改成用用户输入解密，实验 B 还会成功吗？

回顾第四章的动态插桩实验 B：我们输入错误口令 `'wrong_guess'`，仅仅通过打桩忽略 `sys.exit(0)`，就成功打印出了完整明文令牌 `LAB_OK{python_ast_deobfuscation_cleared}`。现在设想把 `bloat_lab.py` 第 62 行改为 `arg425 = arg111(arg777, arg432)`（即直接把用户输入的口令当作 XOR 解密密钥，密文也改用该口令加密），此时再次运行实验 B 忽略 `sys.exit`，结果会发生什么变化？应该改用什么逆向分析策略？

<details><summary>点击查看参考答案与解析</summary>

1. **实验 B 的结果变化**：拦截 `sys.exit(0)` 后程序依然会往下执行并调用 `arg111`，但由于传入的解密密钥变成了错误的 `'wrong_guess'` 而非加密时使用的真实口令，循环异或计算只会输出一串无意义的乱码字节，**无法还原正确明文**。
2. **原因剖析（衔接第 4 课核心判据）**：原脚本中校验口令 `'quartz42'` 与解密密钥 `'cobalt'` 彼此独立，属于**解耦式认证（Decoupled Authentication）**，因此绕过校验分支（打补丁或拦截 `sys.exit`）即可直接触发正确解密；一旦改成用用户输入本身做解密密钥，就变成了**密钥耦合架构（Key-Coupled Encryption）**，绕过 `if` 毫无意义。
3. **应对策略**：遇到密钥耦合型混淆脚本时，不能依赖“跳过校验”，而必须回归本课的**静态 AST 反混淆**把校验表达式（或密钥派生逻辑）完整还原出来，从代码中精确恢复真实口令，或者在 `arg133` 的比对边界用静态常量/动态比较观测提取出目标口令后再正常输入。

</details>

<!-- NEXT_STEP_NAV_START -->
---

> ⬅️ 上一课：[解密加壳 Python 脚本与动态执行机制分析](./06-decrypting-packed-python-code-picoctf-2022-28-unpackme-py.md) ｜ 📖 [本课目录](./README.md) ｜ ➡️ 下一课：[Java 字节码反编译原理与分析方法](./08-decompiling-java-bytecode-picoctf-2022-34-fresh-java.md)
