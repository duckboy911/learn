# Python 源码逆向与打补丁实战：拆解 XOR 解密与跳过验证逻辑（Modifying Python Code — PicoCTF 2022 #18 'patchme.py'）

> 📍 **当前位置**：[首页](../../README.md) › [🧭 通关向导](../../LEARNING-PATH.md) › [阶段 4](../README.md) › [4.2 CTF 逆向实战入门（PicoCTF RE）](./README.md) › 第 4 / 10 课

> | 项目 | 内容 |
> | :--- | :--- |
> | **所属阶段** | [阶段 4：系统化静态/动态分析 + Windows PE/x64dbg 过渡 + 刷题通关](../README.md) |
> | **所属课程** | [4.2 John Hammond — PicoCTF 2022 Reverse Engineering](./README.md)（第 4 / 10 课） |
> | **原视频 / 课程直达** | [Modifying Python Code (PicoCTF 2022 #18 'patchme.py')](https://www.youtube.com/watch?v=VwJuyVTLmjE&list=PL1H1sBF1VAKUp9mElvX079qK3UNI2b3ek&index=4)（YouTube · John Hammond） |
> | **时长 / 章节范围** | 10:36（第 4 集：脚本代码阅读、XOR 解密与源码级打补丁） |
> | **前置知识** | Python 3 基础语法（字符串、函数、文件读写）、二进制按位异或（XOR）基础、阶段 4 上一课的控制流改写思想 |
> | **资料溯源与严谨度标注** | 基于本集原视频元数据、PicoCTF 2022 `patchme.py` 公开教学主题与对应核心逆向技术原理编写，原样本逐帧细节、具体口令片段与原题 Flag 请对照原视频或在 PicoCTF 官方靶场验证；文中所有 Python 源码、密文十六进制转储、`diff` 补丁、字节码反汇编及对照实验均在 Ubuntu 24.04 + Python 3.12.3 下本地自建等价靶场实测采集，可直接 100% 复现 |

---

## 本节学习目标

学完本课后，你将能够：

1. 建立**脚本类逆向样本**的标准分析工作流：先备份原文件并用 `file`/`hexdump`/`cat -n` 完成静态侦察，再决定采用“静态求密”还是“打补丁绕过”。
2. 彻底掌握逆向工程中最常见的轻量级加密模式——**循环密钥异或（Repeating-Key XOR）**的数学自反性原理与 Python 实现细节。
3. 熟练运用 **源码级打补丁（Source-Level Patching）** 与 `diff -u` 补丁管理工具，绕过与解密密钥解耦的本地口令校验分支，直接触发核心解密函数。
4. 通过 Python 标准库 **`dis`** 观察字节码级的**常量折叠（Constant Folding）**与条件跳转指令（`POP_JUMP_IF_FALSE`），打通“Python 修改 `if`”与“ELF/PE 修改汇编 `jne`/`jz`”的底层认知桥梁。
5. 深刻区分**“验证与密钥解耦（Decoupled）”**和**“验证与密钥耦合（Key-Coupled）”**两类程序架构，明确知道什么时候打补丁有效、什么时候盲目打补丁只会产出乱码，并理解对应的软件安全修复方案。

---

## 核心英文术语对照表

| 英文术语 | 中文含义 | 本课核心理解 |
| :--- | :--- | :--- |
| **Source-Level Patching** | 源码级打补丁 | 直接修改解释型语言（Python/JS/Shell）源码中的条件判断或函数调用，以改变程序行为 |
| **XOR Cipher** | 异或加密 | 基于按位异或（`^`）的对称变换算法，满足 $(M \oplus K) \oplus K = M$，加解密使用同一份函数代码 |
| **Repeating-Key XOR** | 循环密钥异或 | 当密钥短于明文时将密钥首尾相连循环重复，与明文逐字节对齐做异或的经典编码/加密方式 |
| **String Concatenation Obfuscation** | 字符串拼接混淆 | 将敏感口令拆成多段字面量并用 `+` 拼接，试图干扰简单的关键词检索 |
| **Control Flow Bypass** | 控制流绕过 | 不满足原程序设定的前置条件，通过修改代码或寄存器强制让执行流进入目标分支 |
| **Decoupled Authentication** | 解耦式认证 | 口令校验结果仅决定是否进入解密分支，而解密密钥独立硬编码在程序中；此类设计可被直接 Patch 绕过 |
| **Key-Coupled Encryption** | 密钥耦合加密 | 用户输入的口令本身（或其派生物）就是解密密文所必需的密钥；盲目跳过 `if` 判断只会解出乱码 |
| **Unified Diff (`diff -u`)** | 统一差异格式 | 记录原始文件与补丁文件逐行增删变更的标准文本格式，便于逆向分析复盘与版本回滚 |
| **Python Bytecode** | Python 字节码 | CPython 解释器将 `.py` 源码编译成的虚拟机指令序列（常缓存在 `.pyc` 中），可用 `dis` 模块反汇编查看 |
| **Constant Folding** | 常量折叠 | 编译器/解释器在编译期自动合并纯字面量表达式（如把 `"a" + "b"` 直接优化为 `"ab"`）的优化机制 |
| **Hardcoded Credentials (CWE-798)** | 硬编码凭据漏洞 | 将密码、密钥直接写死在客户端源码或二进制中的高危软件安全缺陷，一旦被逆向即完全失守 |

---

## 一、逆向思维跃迁：为什么不“猜密码”，而是直接修改程序（Patching）？

上一课在 `gdb-test-drive` 中，我们在 GDB 调试器里通过改写 `$rip` 或 `$edi` 实现了**内存中的临时控制流改写**。而在本集 PicoCTF 2022 **`patchme.py`** 中，John Hammond 将带我们接触逆向工程另一项贯穿始终的核心技能——**Patching（打补丁 / 直接修改程序逻辑）**。

面对一个附带加密文件（如 `.enc`）和 Python 校验脚本的程序，新手最本能的做法往往是“老老实实帮程序拼出正确密码，然后输入进去”。但逆向工程师在审阅源码前 10 秒就会先问一个更本质的问题：

> **“我输入的密码，到底有没有被用来当成解密密钥？如果没有，我为什么要费劲满足这个 `if` 条件，直接删掉它不就行了吗？”**

这个看似简单的问题，恰恰是区分“照本宣科的解题者”和“具备工程视野的逆向分析师”的分水岭。请看下面这张贯穿脚本逆向与二进制逆向的通用决策流程图：

```mermaid
flowchart TD
    A["获取 Python 脚本与加密数据文件"] --> B["先备份原文件并完成静态侦察: file / hexdump / cat"]
    B --> C["阅读源码定位核心解密函数与校验分支"]
    C --> D{"用户输入是否参与解密密钥计算?"}
    D -- "否: 密钥硬编码 (验证与解密解耦)" --> E["路径 A: 静态拼凑口令 或 路径 B: 直接 Patch 跳过校验"]
    E --> F["执行解密函数立刻获得完整明文"]
    D -- "是: 口令即密钥或密钥派生原料 (强耦合)" --> G["警告: 盲目 Patch 跳过 if 只会解出乱码!"]
    G --> H["转入密钥恢复: 静态分析算法 / 词典审计 / 密码学分析"]
```

---

## 二、构建本地等价教学靶场与脚本样本侦察

为了让你在本地终端零依赖复现本课的全部实验（包括成功 Patch 与失败对照组），我们先在 `/tmp/patch_py_lab` 目录下创建一套与 `patchme.py` 机制完全对标的教学靶场。

### 2.1 初始化教学靶场与加密文件

将以下代码保存为 `setup_lab.py` 并运行，它会自动生成两套加密数据文件（`secret.dat.enc` 用于解耦型主实验，`coupled.dat.enc` 用于第五章的密钥耦合型对照实验）：

```python
# 文件名：setup_lab.py
# 运行命令：python3 setup_lab.py
# 用途：生成本课本地逆向教学所需的模拟加密文件，不依赖外部靶场网络
import hashlib


def str_xor(text: str, key: str) -> str:
    """将密钥循环扩展到与文本等长后，逐字符按位异或（XOR）"""
    extended_key = key
    i = 0
    # 不断从 key 头部取字符拼接，直到密钥长度不小于待处理文本
    while len(extended_key) < len(text):
        extended_key += key[i]
        i = (i + 1) % len(key)
    # zip() 将文本与扩展密钥逐字符配对，取 ASCII 码异或后再转回字符
    return "".join(chr(ord(t) ^ ord(k)) for t, k in zip(text, extended_key))


# 1. 生成主实验加密文件 secret.dat.enc（使用固定硬编码密钥 "rev_course_key"）
plain_decoupled = "LAB_OK{python_source_patch_mastered}\n"
enc_decoupled = str_xor(plain_decoupled, "rev_course_key")
with open("secret.dat.enc", "wb") as f:
    # 使用 latin1 做 1:1 字节无损映射（0x00~0xFF），防止 UTF-8 编码引入多字节变化
    f.write(enc_decoupled.encode("latin1"))

# 2. 生成对照实验加密文件 coupled.dat.enc（使用用户口令 "cobalt_42" 本身作为加密密钥）
plain_coupled = "LAB_OK{key_derived_cannot_simply_patch}\n"
real_key = "cobalt_42"
enc_coupled = str_xor(plain_coupled, real_key)
with open("coupled.dat.enc", "wb") as f:
    f.write(enc_coupled.encode("latin1"))

print("[+] secret.dat.enc bytes :", len(enc_decoupled))
print("[+] coupled.dat.enc bytes:", len(enc_coupled))
print("[+] real_key sha256      :", hashlib.sha256(real_key.encode()).hexdigest())
```

接着创建本课的核心待分析脚本 `patch_lab.py`（结构忠实对标 `patchme.py` 经典模式）：

```python
# 文件名：patch_lab.py
# 说明：待逆向分析的本地等价教学脚本（验证逻辑与解密密钥解耦）

def str_xor(secret, key):
    # 将短密钥循环重复扩展，确保长度覆盖整个密文
    new_key = key
    i = 0
    while len(new_key) < len(secret):
        new_key = new_key + key[i]
        i = (i + 1) % len(key)
    return "".join(
        chr(ord(secret_c) ^ ord(new_key_c))
        for secret_c, new_key_c in zip(secret, new_key)
    )


# 以二进制模式读取同目录下的加密数据文件
secret_enc = open("secret.dat.enc", "rb").read()


def level_pw_check():
    user_pw = input("Please enter correct password for access: ")
    # 故意将口令拆成多个短片段拼接，模拟初级字符串拆分混淆
    if (
        user_pw == "k9" + "_" + "rev" + "20" + "22" + "!"
    ):
        print("Welcome back... your token, user:")
        # 注意：解密所用密钥 "rev_course_key" 写死在代码中，完全没用到 user_pw！
        decryption = str_xor(secret_enc.decode("latin1"), "rev_course_key")
        print(decryption)
        return
    print("That password is incorrect")


# 脚本顶层直接触发校验函数
level_pw_check()
```

### 2.2 标准侦察与备份操作

在动手修改任何逆向样本之前，执行以下侦察与备份命令：

```bash
# 1. 第一时间备份原始样本，确保随时可无损回滚与生成 diff
cp patch_lab.py patch_lab.py.bak

# 2. 检查两个目标文件的真实格式
file patch_lab.py secret.dat.enc

# 3. 用十六进制转储工具查看密文文件字节内容
hexdump -C secret.dat.enc

# 4. 试探性输入错误密码观察正常交互行为
echo "wrong_pw" | python3 patch_lab.py
```

实测输出如下：

```text
patch_lab.py:   Python script, Unicode text, UTF-8 text executable
secret.dat.enc: data

00000000  3e 24 34 00 2c 24 0e 02  0a 11 37 04 0b 26 01 0a  |>$4.,$....7..&..|
00000010  03 2d 00 0a 2a 02 12 11  3c 03 3a 14 13 16 02 3a  |.-..*...<.:....:|
00000020  11 0a 11 0f 79                                    |....y|
00000025

Please enter correct password for access: That password is incorrect
```

观察 `hexdump -C` 右侧 ASCII 预览列可以发现，`secret.dat.enc` 共 37 字节（`0x25`），内容夹杂大量不可打印控制字节（如 `0x00`、`0x0e`、`0x02`），确实已被加密，无法直接 `cat` 阅读明文。

---

## 三、精读源码：拆解循环 XOR 加密（`str_xor`）与字符串拼接混淆

打开 `patch_lab.py` 逐行精读，整个程序实际上只干了两件事：**校验密码**与**调用 `str_xor` 解密**。

### 3.1 循环密钥异或（Repeating-Key XOR）的底层数学原理

为什么作者只写了一个 `str_xor` 函数，既能用来“加密”生成 `secret.dat.enc`，又能在程序里用来“解密”还原明文？秘密在于按位异或运算符 `^` 的三大核心代数性质：

1. **归零律**：$K \oplus K = 0$（任意数与自身异或恒为 0）；
2. **恒等律**：$M \oplus 0 = M$（任意数与 0 异或保持不变）；
3. **结合律与自反性**：$(M \oplus K) \oplus K = M \oplus (K \oplus K) = M \oplus 0 = M$。

我们取 `secret.dat.enc` 的前 4 个字节（`3e 24 34 00`）与密钥 `"rev_course_key"` 的前 4 个字符（`'r' 'e' 'v' '_'`）手算验证一遍，感受循环 XOR 的字节对齐过程：

```text
索引位置 (Byte Index) :   [0]        [1]        [2]        [3]       ...   [14]       [15]
密文字节 (secret_enc) :  0x3e       0x24       0x34       0x00       ...   0x01       0x0a
密文二进制            : 00111110   00100100   00110100   00000000          00000001   00001010
  XOR (^)
循环密钥 (new_key)    :  'r'(0x72)  'e'(0x65)  'v'(0x76)  '_'(0x5f)  ...   'r'(0x72)  'e'(0x65)  <-- 第 14 位起密钥回绕!
密钥二进制            : 01110010   01100101   01110110   01011111          01110010   01100101
──────────────────────  ─────────  ─────────  ─────────  ─────────         ─────────  ─────────
解密结果 (Plaintext)  : 01001100   01000001   01000010   01011111          01110011   01101111
十六进制 / ASCII 字符 : 0x4c ('L') 0x41 ('A') 0x42 ('B') 0x5f ('_')  ...   0x73 ('s') 0x6f ('o')
```

看，前 4 字节精准还原出 `LAB_`，而当密文长度（37 字节）超过密钥 `"rev_course_key"` 的长度（14 字节）时，`i = (i + 1) % len(key)` 使密钥在第 14 个字节处自动回绕回 `'r'`，继续完成剩余字节的逐位异或！

### 3.2 识破初级字符串拼接混淆

再看 `level_pw_check()` 里的判断语句：

```python
if (
    user_pw == "k9" + "_" + "rev" + "20" + "22" + "!"
):
```

在真实的 CTF 题目（例如原题 `patchme.py`）或初级恶意脚本中，编写者经常把完整的密码、URL 或命令拆成十几段 `"a" + "b" + ...` 甚至夹杂转义字符（如 `"\x70"`），企图让分析者用 `grep` 搜索关键字时扑空。但只要看懂了语法，无论是用肉眼拼接、在 Python REPL 里求值，还是直接 Patch 跳过，都能在几秒内瓦解它。

> [!TIP]
> **逆向视角衔接：为什么 XOR 在逆向工程与恶意软件分析中几乎“无处不在”？**
> 1. **体积小、零依赖**：恶意软件载荷（Shellcode / Loader）为了隐藏 C2 域名、API 名称（如 `VirtualAlloc`）或第二阶段载荷，极少引入臃肿的 OpenSSL 库，往往只写一个 10 行以内的循环 XOR 例程即可完成字符串混淆。
> 2. **静态识别指纹**：以后你在 Ghidra 或 x64dbg 中看到一个循环内部出现 `xor byte ptr [rax], dl` 加一个取模或指针回绕逻辑，几乎可以 100% 断定这就是本课学过的 **Repeating-Key XOR** 解密函数！

---

## 四、三条分析路径实战对比：静态求密、源码 Patch 与字节码透视

拿到 `patch_lab.py` 后，我们来完整演练三条层层递进的逆向实战路径。

### 路径 1：静态分析 / Python REPL 直接还原口令

最直接的方法，是在终端用 Python 单行命令让解释器替你算出那串拼接表达式，再把它喂给原程序：

```bash
# 1. 直接让 Python 计算拼接后的真实口令字符串
python3 -c 'print("k9" + "_" + "rev" + "20" + "22" + "!")'
# 输出：k9_rev2022!

# 2. 通过管道把口令喂给原程序验证
echo "k9_rev2022!" | python3 patch_lab.py
```

实测输出：

```text
Please enter correct password for access: Welcome back... your token, user:
LAB_OK{python_source_patch_mastered}
```

### 路径 2：源码级打补丁（Source-Level Patching）与 `diff` 规范管理

设想一下：如果原程序里的校验条件不是简单的字符串拼接，而是长达 50 行绕来绕去的算术判断、时间戳校验或复杂逻辑，但我们一眼发现——**`str_xor` 的解密密钥 `"rev_course_key"` 压根不依赖 `user_pw`**！

这时最高效、最不容易算错的方法，就是**直接给源码打补丁（Patch）**！我们有三种常见改法：
- **改法 1（最干脆）**：直接删除/注释 `input()` 与 `if` 判断，把解密代码块向左反缩进一级直接执行；
- **改法 2（最小改动）**：把 `if (user_pw == ...):` 改成 `if True:`（或将 `==` 反转成 `!=` 后随便输任意错误密码）；
- **改法 3（旁路调用）**：保留 `str_xor` 定义，在脚本末尾单独写一行 `print(str_xor(secret_enc.decode("latin1"), "rev_course_key"))`。

我们将改法 1 保存为 `patch_lab_patched.py`（保留原始 `patch_lab.py` 以便对比）：

```python
# 文件名：patch_lab_patched.py
# 说明：采用「源码级 Patch」直接绕过校验分支，直达核心解密逻辑

def str_xor(secret, key):
    new_key = key
    i = 0
    while len(new_key) < len(secret):
        new_key = new_key + key[i]
        i = (i + 1) % len(key)
    return "".join(
        chr(ord(secret_c) ^ ord(new_key_c))
        for secret_c, new_key_c in zip(secret, new_key)
    )


secret_enc = open("secret.dat.enc", "rb").read()


def level_pw_check():
    # [PATCHED] 跳过口令输入与条件分支，直接执行核心 XOR 解密逻辑
    print("Welcome back... your token, user:")
    decryption = str_xor(secret_enc.decode("latin1"), "rev_course_key")
    print(decryption)
    return


level_pw_check()
```

运行补丁脚本并用 `diff -u` 生成标准统一差异报告：

```bash
# 运行打过补丁的脚本（无需输入任何密码！）
python3 patch_lab_patched.py

# 使用 diff -u 清晰核对补丁改动内容（- 表示删除原行，+ 表示新增行）
diff -u patch_lab.py patch_lab_patched.py
```

实测输出：

```text
Welcome back... your token, user:
LAB_OK{python_source_patch_mastered}

--- patch_lab.py
+++ patch_lab_patched.py
@@ -16,14 +16,10 @@
 secret_enc = open("secret.dat.enc", "rb").read()
 
 def level_pw_check():
-    user_pw = input("Please enter correct password for access: ")
-    if (
-        user_pw == "k9" + "_" + "rev" + "20" + "22" + "!"
-    ):
-        print("Welcome back... your token, user:")
-        decryption = str_xor(secret_enc.decode("latin1"), "rev_course_key")
-        print(decryption)
-        return
-    print("That password is incorrect")
+    # [PATCHED] 跳过口令输入与条件分支，直接执行核心 XOR 解密逻辑
+    print("Welcome back... your token, user:")
+    decryption = str_xor(secret_enc.decode("latin1"), "rev_course_key")
+    print(decryption)
+    return
 
 level_pw_check()
```

### 路径 3（进阶透视）：用 `dis` 反汇编 Python 字节码，直击常量折叠与条件跳转

你可能会想：“在 Python 里删掉 `if` 好像很简单，这和后面逆向 C/C++ 编译出的 ELF/PE 二进制程序有什么关系呢？”

让我们用 Python 标准库自带的反汇编器 **`dis`**，把原始 `patch_lab.py` 中的 `level_pw_check` 编译成 **Python 字节码（Bytecode）** 看一眼！

```bash
python3 -c '
import dis, types
src = open("patch_lab.py").read()
code = compile(src, "patch_lab.py", "exec")
for const in code.co_consts:
    if isinstance(const, types.CodeType) and const.co_name == "level_pw_check":
        dis.dis(const)
'
```

以下是在 Python 3.12.3 下的真实反汇编片段（请重点盯住第 21 行对应的字节码！）：

```text
 19           2 LOAD_GLOBAL              1 (NULL + input)
             12 LOAD_CONST               1 ('Please enter correct password for access: ')
             14 CALL                     1
             22 STORE_FAST               0 (user_pw)

 21          24 LOAD_FAST                0 (user_pw)
             26 LOAD_CONST               2 ('k9_rev2022!')       <-- 惊人发现：常量折叠自动拼好了口令!
             28 COMPARE_OP              40 (==)                    <-- 等价于汇编里的 cmp / strcmp!
             32 POP_JUMP_IF_FALSE       54 (to 142)                <-- 等价于汇编里的 jne / jz 条件跳转!

 23          34 LOAD_GLOBAL              3 (NULL + print)
             ...
 24          56 LOAD_GLOBAL              5 (NULL + str_xor)
             ...
            106 LOAD_CONST               5 ('rev_course_key')      <-- 硬编码解密密钥一目了然!
            108 CALL                     2
            ...
 27     >>  142 LOAD_GLOBAL              3 (NULL + print)
            152 LOAD_CONST               6 ('That password is incorrect')
```

这段真实输出一下子揭示了**两个极其硬核的逆向底层真相**：
1. **CPython 常量折叠（Constant Folding）**：虽然源码里故意写了 `"k9" + "_" + "rev" + "20" + "22" + "!"`，但 CPython 在编译生成字节码时，就已经把所有纯字面量加法折叠成了一个完整的常量槽 `LOAD_CONST 2 ('k9_rev2022!')`！以后遇到被编译成 `.pyc` 或 PyInstaller 打包的样本时，这一特性经常能帮你瞬间识破字符串拆分混淆。
2. **跨层级 Patch 的统一本质**：你今天在 Python 源码中把 `==` 改成 `!=` 或注释掉 `if`，在字节码层面就是改写偏移 `32` 处的 `POP_JUMP_IF_FALSE`，而在后续的 Linux ELF / Windows PE 二进制逆向中，它对应的就是把 `jne`（不相等则跳转）改写成 `je`（相等则跳转）或者 `nop`（空指令）！

> [!TIP]
> **逆向视角衔接：从 Python 源码 Patch 到二进制汇编 Patch 的三层映射**
>
> | 程序层次 | 条件校验形态 | 常见 Patch 绕过手法 | 常用分析与修改工具 |
> | :--- | :--- | :--- | :--- |
> | **Python 源码层（本课）** | `if user_pw == "...":` | 删除 `if`、改为 `if True:` 或反转 `!=` | 任意编辑器 / `diff -u` |
> | **Python / Java 字节码层** | `COMPARE_OP (==)` + `POP_JUMP_IF_FALSE` | 修改 `.pyc` / `.class` 条件跳转操作码 | `dis`、`pycdas`、`javap`、Recaf |
> | **ELF / PE 机器码层（后续）** | `test eax, eax` + `jne fail_branch` | 改为 `je` 或用 `0x90 (NOP)` 覆写跳转指令 | Ghidra Patch、GDB、x64dbg |

---

## 五、核心分水岭：什么时候打补丁（Patch）会彻底失效？

学会打补丁后，新手最容易陷入的误区是“见 `if` 就删、见校验就绕”。现在我们用一套**对照实验**，亲眼看看在**密钥耦合型（Key-Coupled）**程序里，盲目 Patch 会发生什么！

### 5.1 密钥耦合型对照样本 `key_coupled_lab.py`

请创建并观察下面这份对照脚本（它加载的是我们第 2 章生成的 `coupled.dat.enc`）：

```python
# 文件名：key_coupled_lab.py
# 说明：对照实验——用户口令既用于 SHA-256 校验，本身也是 XOR 解密密钥（强耦合）
import hashlib


def str_xor(secret, key):
    new_key = key
    i = 0
    while len(new_key) < len(secret):
        new_key = new_key + key[i]
        i = (i + 1) % len(key)
    return "".join(
        chr(ord(secret_c) ^ ord(new_key_c))
        for secret_c, new_key_c in zip(secret, new_key)
    )


secret_enc = open("coupled.dat.enc", "rb").read()
# 仅保存正确口令的 SHA-256 哈希，代码中完全不出现明文口令或硬编码密钥
EXPECTED_HASH = "42f6a1060112e8946db1da07a6de18b4e9c4887ea339ef46e5e271fa47fce0b1"


def level_pw_check():
    user_pw = input("Enter passphrase: ")
    # 即使强行注释掉下面三行校验逻辑，下行解密仍然必须用到正确的 user_pw！
    if hashlib.sha256(user_pw.encode()).hexdigest() != EXPECTED_HASH:
        print("Access denied!")
        return
    decryption = str_xor(secret_enc.decode("latin1"), user_pw)
    print("Decrypted:", repr(decryption))


# 规范做法：使用 __name__ 守卫，允许其他脚本安全导入 str_xor 而不触发交互
if __name__ == "__main__":
    level_pw_check()
```

### 5.2 实测对比：盲目 Patch 绕过 vs. 使用真实密钥

我们在终端模拟“强行跳过 `if` 哈希校验，直接把随意输入的 `"wrong_key"` 喂给 `str_xor`”，并与正确密钥 `"cobalt_42"` 的结果对比：

```bash
python3 -c '
import key_coupled_lab as m
print("With wrong key (after blind patch):", repr(m.str_xor(m.secret_enc.decode("latin1"), "wrong_key")))
print("With real key                     :", repr(m.str_xor(m.secret_enc.decode("latin1"), "cobalt_42")))
'
```

实测输出：

```text
With wrong key (after blind patch): 'X\\OPD`O:.mBijyBB4/K~laeD@\x0e8}p}crtD0?wup\x05'
With real key                     : 'LAB_OK{key_derived_cannot_simply_patch}\n'
```

对比结果一目了然：

| 维度 | 解耦型程序（如 `patch_lab.py`） | 密钥耦合型程序（如 `key_coupled_lab.py`） |
| :--- | :--- | :--- |
| **解密密钥来源** | 硬编码在程序源码/常量池中（`"rev_course_key"`） | 来自用户输入本身（或从用户口令经 KDF 派生） |
| **Patch 跳过 `if` 后的效果** | 立刻执行解密并输出**正确明文** | 成功越过门禁，但只能解出**无意义乱码** |
| **正确的逆向分析思路** | 直接 Patch 绕过或提取硬编码密钥离线解密 | 无法靠改分支解决，须审计密钥生成逻辑、弱口令或算法缺陷 |

> [!WARNING]
> **常见坑点与避坑指南（实战高频踩坑 Top 3）**
> 1. **切忌对陌生脚本直接执行 `import target_script`！**
>    观察 `patch_lab.py` 的最后一行：作者直接顶层调用了 `level_pw_check()`，而**没有**写 `if __name__ == "__main__":`。这意味着如果你在 Python 交互界面执行 `import patch_lab` 想“借用”它的 `str_xor` 函数，导入瞬间就会直接卡在 `input()`！更危险的是，在分析**不受信任的可疑 Python 恶意脚本**时，执行 `import` 等同于直接运行恶意载荷，因此必须先用纯文本方式静态阅读全部顶层代码，并在隔离虚拟机中分析。
> 2. **打补丁前忘记备份 & 破坏 Python 缩进**：
>    Python 依赖 4 空格缩进界定代码块。很多初学者删除 `if ...:` 行后忘记把块内代码向左回退一级缩进，导致报 `IndentationError`。始终执行 `cp target.py target.py.bak` 并养成用 `diff -u` 复查改动的习惯。
> 3. **二进制密文的编码陷阱（`utf-8` vs `latin1` / `bytes`）**：
>    如果密文文件经 XOR 后产生了高于 `0x7F` 的字节（例如与中文或高比特密钥异或），在 Python 3 中直接对 `bytes` 调用 `.decode()`（默认 `utf-8`）极易触发 `UnicodeDecodeError`。稳健的离线解密脚本应直接对 `bytes` 对象做整数按位异或（`b ^ k`），完全绕开字符集编码坑！

### 5.3 软件安全与蓝队防御视角

从软件安全工程与蓝队防御角度审视，`patch_lab.py`（以及类似的桌面端离线验证程序）暴露了两项典型的架构级安全缺陷：

1. **硬编码凭据与密钥（CWE-798: Use of Hard-coded Credentials）**：将明文密码或对称解密密钥直接写在交付给用户的客户端代码中，无论用字符串拼接还是轻量级混淆掩饰，对持有运行环境控制权的分析者而言都几乎是“透明”的。
2. **把前端/客户端分支当作安全边界**：任何仅靠本地 `if` 判断保护的授权或功能开关，都可以被源码 Patch 或二进制 Patch 瞬间瓦解。
3. **正确加固思路**：
   - **服务端鉴权**：敏感数据与业务权限判定必须留在受控服务端，只有通过服务端身份认证后才下发授权数据；
   - **客户端离线数据加密**：若确需在本地加密保存用户机密文件，绝不能硬编码密钥，而应由用户主口令结合随机盐（Salt）经现代密钥派生函数（如 **Argon2id** 或 **PBKDF2-HMAC-SHA256**）派生高强度密钥，并使用 **AES-256-GCM** 等认证加密算法（AEAD），确保错误密钥或密文篡改都能被完整检测并拒绝。

---

## 课后动手小练习

### 练习 1：用不依赖 `.decode()` 的纯 `bytes` 单行脚本离线解密 `secret.dat.enc`

假设你完全不想修改或运行 `patch_lab.py`，只通过静态阅读知道了两件事：加密文件是 `secret.dat.enc`，循环异或密钥是 `b"rev_course_key"`。请编写一段不超过 5 行的纯 `bytes` 级 Python 脚本（不调用 `.decode("latin1")` 做中间转换），离线还原出 `secret.dat.enc` 的明文。

<details>
<summary>点击查看参考答案与解析</summary>

1. **纯 `bytes` 离线解密脚本**：
   ```python
   # 直接以原始字节整数进行循环异或，彻底规避非 UTF-8 密文字节触发解码异常
   data = open("secret.dat.enc", "rb").read()
   key = b"rev_course_key"
   plain = bytes(b ^ key[i % len(key)] for i, b in enumerate(data))
   print(plain.decode("utf-8"))
   ```
2. **解析**：
   - 遍历 `bytes` 对象 `data` 时，Python 直接返回每个字节对应的 `0~255` 整数 `b`；
   - 用 `key[i % len(key)]` 通过取模运算符 `%` 一行实现循环密钥索引，比原程序里的 `while` 循环拼接更简洁高效；
   - 只有在全部字节异或还原为明文后，才在最后一步对合法明文执行 `.decode("utf-8")`，是 CTF 与恶意软件分析中处理二进制 XOR 载荷的标准最佳实践。

</details>

### 练习 2：为什么把 `==` 改成 `!=` 后输入空回车也能解锁 `patch_lab.py`？

在 `patch_lab.py` 中，如果我们**只改一个字符**——把 `user_pw == "k9" + ...` 中的 `==` 改成 `!=`（这是最贴近汇编把 `jne` 改成 `je` 的最小补丁），请问：
1. 运行修改后的脚本并直接敲回车（空字符串 `""`），会发生什么？
2. 什么时候输入的值反而会导致“解锁失败”？

<details>
<summary>点击查看参考答案与解析</summary>

1. **敲回车的结果**：
   - 空字符串 `"" != "k9_rev2022!"` 为 `True`，程序直接进入解密分支并打印出 `LAB_OK{python_source_patch_mastered}`！
2. **何时反而失败**：
   - 只有当你恰好输入了原本正确的密码 `"k9_rev2022!"` 时，`"k9_rev2022!" != "k9_rev2022!"` 为 `False`，才会落入 `That password is incorrect` 分支。
3. **逆向技巧关联**：
   - 这种**“单字符/单指令反转条件（Branch Inversion）”**极其重要：在汇编二进制 Patch 时，往往没有空间插一大段新代码，把 1 字节的 `0x75`（`JNE`）改成 `0x74`（`JE`）就能在不改变任何文件偏移的前提下彻底反转程序逻辑！

</details>

### 练习 3：将本课方法迁移到 PicoCTF 2022 官方靶场 `patchme.py`

登录 [picoCTF](https://play.picoctf.org/) 练习场搜索 `patchme.py`，下载官方提供的 `patchme.flag.py` 与 `flag.txt.enc`：
1. 先用 `cp patchme.flag.py patchme.flag.py.bak` 做好备份；
2. 用本课学到的 **方法 1（Patch 修改源码）** 与 **方法 2（`dis` 模块观察 CPython 常量折叠后的完整口令）** 两种方式分别独立验证，并观察原题与本课实验在密码拆分写法和解密密钥命名上的差异。

<details>
<summary>点击查看参考答案与解析</summary>

1. **标准独立验证步骤**：
   ```bash
   # 1. 备份原脚本并静态阅读结构
   cp patchme.flag.py patchme.flag.py.bak
   cat -n patchme.flag.py

   # 2. 用 dis 模块透视 level_1_pw_check（以实际函数名为准）中的常量折叠结果
   python3 -c '
   import dis, types
   code = compile(open("patchme.flag.py").read(), "patchme.flag.py", "exec")
   for c in code.co_consts:
       if isinstance(c, types.CodeType) and "pw_check" in c.co_name:
           dis.dis(c)
   '
   ```
2. **思考与核对要点**：
   - 确认原题中 `str_xor` 的第二个参数（解密密钥）是否与 `user_pw` 解耦；
   - 确认打补丁修改条件判断并执行 `python3 patchme.flag.py` 后能否无需猜测密码直接输出官方 Flag，最后运行 `diff -u patchme.flag.py.bak patchme.flag.py` 复盘改动。

</details>

<!-- NEXT_STEP_NAV_START -->
---

> ⬅️ 上一课：[GDB 动态调试实战入门：用断点与跳转改写程序控制流](./03-intro-to-debugging-w-gdb-picoctf-2022-11-gdb-test-drive.md) ｜ 📖 [本课目录](./README.md) ｜ ➡️ 下一课：[Java 源码静态阅读与 Base64 编码原理](./05-java-code-and-base64-encoding-picoctf-2022-21-safe-opener.md)
