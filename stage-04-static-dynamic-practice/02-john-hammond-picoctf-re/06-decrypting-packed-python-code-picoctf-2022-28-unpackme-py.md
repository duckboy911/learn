# 解密加壳 Python 脚本与动态执行机制分析（Decrypting Packed Python Code — PicoCTF 2022 #28 'unpackme.py'）

> 📍 **当前位置**：[首页](../../README.md) › [🧭 通关向导](../../LEARNING-PATH.md) › [阶段 4](../README.md) › [4.2 CTF 逆向实战入门（PicoCTF RE）](./README.md) › 第 6 / 10 课

> | 项目 | 内容 |
> | :--- | :--- |
> | **所属阶段** | [阶段 4：系统化静态/动态分析 + Windows PE/x64dbg 过渡 + 刷题通关](../README.md) |
> | **所属课程** | [4.2 John Hammond — PicoCTF 2022 Reverse Engineering](./README.md)（第 6 / 10 课） |
> | **原视频 / 课程直达链接** | [Decrypting Packed Python Code (PicoCTF 2022 #28 'unpackme.py')](https://www.youtube.com/watch?v=dMAVHIt6ITw&list=PL1H1sBF1VAKUp9mElvX079qK3UNI2b3ek&index=6) |
> | **时长 / 章节范围** | 6:08（PicoCTF 2022 Reverse Engineering 系列第 6 集） |
> | **前置知识** | Python 基础语法、Base64 编码概念（第 5 课）、对称加密与哈希摘要基础、Linux `venv` 基础 |
> | **资料溯源与严谨度标注** | 基于本集原视频元数据与对应核心逆向技术原理编写，原样本逐帧细节与偏移请对照原视频；文内 Fernet Token 结构解析、本地等价加壳靶场 `build_packed_lab.py`、`inspect_fernet_token.py` 与解包审计输出均在本地 Linux + Python 3 + `cryptography` 环境下实测采集，可直接 100% 复现，不捏造原题密文、密钥或 Flag |

## 本节学习目标

1. **识别脚本级“加壳”的核心结构**：理解“内嵌密文负载 + 外层解密桩 + `exec()` 执行汇聚点”的包装模式。
2. **掌握 `Fernet` 认证对称加密、密钥派生与二进制指纹**：明确 32 字节原始密钥经 URL-safe Base64 编码后（44 字节）的 Fernet 密钥规范（前 16 字节 HMAC-SHA256 签名密钥 + 后 16 字节 AES-128-CBC 加密密钥），并能识别 Fernet Token 内部二进制布局及 `gAAAAA` 静态指纹。
3. **建立“截断执行、被动检视、再审内层”的完整分析闭环**：明确为何不能直接运行未知加壳脚本，掌握在隔离 `venv` 中截断 `exec()`、将内层源码安全落盘并静态审计第二阶段校验逻辑的实操流程。
4. **理解跨语言脱壳共性与蓝队治理视角**：打通脚本解包与原生 UPX 脱壳（第 10 课）的共通逻辑，明确动态代码执行的防御要点。

## 核心英文术语对照表

| 英文术语 | 中文含义 | 本课核心理解 |
| :--- | :--- | :--- |
| **Packed Code / Wrapper** | 加壳代码 / 包装器 | 将真实逻辑加密封装于外层引导脚本中、运行时再还原执行的组织形式 |
| **Loader Stub** | 加载解密桩 | 外层负责派生密钥并解密负载的引导代码，是静态分析的入口 |
| **Encrypted Payload** | 加密负载 | 内嵌于包装脚本中的密文字节串，还原后对应内层源码逻辑 |
| **Fernet** | Fernet 认证加密 | `cryptography` 库提供的高层对称加密规范（AES + HMAC 完整性校验） |
| **Key Derivation** | 密钥派生 | 将任意种子经哈希与编码转为固定长度合法加密密钥的过程 |
| **Dynamic Code Execution (`exec`)** | 动态代码执行 | Python 运行时执行多行源码字符串的内置函数，属高危汇聚点 |
| **Execution Sink** | 执行汇聚点 | 将数据转化为控制流执行的关键调用（如 `exec`/`eval`），也是解包截获边界 |
| **Sandbox Isolation** | 沙箱隔离 | 使用独立虚拟机或断网虚拟环境审计未知样本，避免主机副作用 |
| **Security Through Obscurity** | 以隐蔽代替安全 | 依赖内置自解密掩盖逻辑而非真实访问控制，静态审计下极易失效 |

## 一、脚本级“加壳”架构与安全分析工作流

与原生二进制的 UPX 压缩壳相通，Python 脚本级“加壳（Packing）”同样采用两阶段设计：外层解密桩（Stub）先还原内嵌密文负载（Payload），再经 `exec()` 移交控制流。

```text
[Outer Script: 加壳 Python 脚本]
  |-- 1. Encrypted Payload (bytes 密文负载)
  |-- 2. Loader Stub       (哈希派生密钥 + Fernet 解密)
  |-- 3. Execution Sink    (exec() 动态执行)
            |
            +--> 正常执行：直接运行未审计内层代码（高风险）
            +--> 安全审计：隔离环境阻断 exec，仅被动审阅还原源码
```

安全逆向分析流程如下：

```mermaid
flowchart TD
    A["获取未知加壳 Python 脚本"] --> B["纯静态通读外层解密桩"]
    B --> C["识别密钥派生与加密库调用"]
    C --> D["定位动态执行汇聚点 exec 或 eval"]
    D --> E{"选择处理策略"}
    E -->|"高危：直接运行原脚本"| F["触发未知内层逻辑与副作用"]
    E -->|"推荐：隔离环境被动检视"| G["截断 exec 并只读审视还原文本"]
    G --> H["静态审计内层源码真实逻辑"]
```

> [!TIP]
> **逆向视角衔接**：无论面对 Python（`decrypt -> exec`）、混淆 JavaScript（`atob -> eval`），还是第 10 课原生 UPX 脱壳（解压后跳转至 OEP），核心法则一致：**不与加密算法硬碰硬，而是在负载还原完毕、尚未执行的边界直接捕获明文。**

## 二、`Fernet` 认证对称加密、密钥派生与 `gAAAAA` 静态指纹

Python 加壳包装器常选用 `cryptography.fernet.Fernet` 实现认证对称加密。其底层组合为 **AES-128-CBC（PKCS7 填充）+ HMAC-SHA256**：

- **密钥规范（32 字节原始密钥 → 44 字节 URL-safe Base64 字符串）**：`Fernet` 要求传入 **32 字节原始随机密钥经 URL-safe Base64 编码后的 44 字节密钥**（`ceil(32 / 3) * 4 = 44`，末尾带 `=` 填充）。这 32 字节原始密钥在内部按顺序拆分为两半：
  - **前 16 字节（Signing Key）**：用于计算与校验 HMAC-SHA256 消息认证码；
  - **后 16 字节（Encryption Key）**：用于 AES-128-CBC 对称加解密。
  - 只要密钥、密文或签名有任意 1 bit 偏差，`decrypt()` 都会直接抛出 `cryptography.fernet.InvalidToken`。
- **常见密钥构造与派生套路**：实际加壳脚本把原始素材标准化为 44 字节合法 Fernet 密钥，常见做法有三类：
  1. `hashlib.sha256(seed.encode()).digest()` 直接得到 **32 字节二进制摘要**，再做 `base64.urlsafe_b64encode()` 得到 44 字节密钥（下文教学靶场采用此写法）；
  2. `hashlib.md5(seed.encode()).hexdigest().encode()` 利用 MD5 十六进制字符串恰好是 **32 个 ASCII 字符（32 字节）**的特性，再经 `base64.urlsafe_b64encode()` 产出 44 字节密钥；
  3. 直接将 **32 字节硬编码 ASCII 密钥串**送入 `base64.b64encode()`（或 `urlsafe_b64encode()`）生成 44 字节密钥——**官方 PicoCTF 2022 `unpackme.py` 采用的正是直接对 32 字节硬编码密钥串做 Base64 编码，而非调用 MD5 哈希**。

### 2.1 Fernet Token 二进制布局与 `gAAAAA` 逆向静态指纹

在真实逆向与应急响应排查中，哪怕外层脚本对变量名做了混淆，你也能一眼认出 Fernet 密文——因为 **Fernet Token 经 URL-safe Base64 编码后，开头几乎恒为 `gAAAAA`（2004–2038 年间生成的现代样本更常精确表现为 `gAAAAAB`）**。

其底层二进制布局由 5 个定长/对齐字段顺序拼接而成：

```text
+---------------+-------------------+-----------+-------------------------------+-------------------+
| Version (1B)  | Timestamp (8B)    | IV (16B)  | AES-128-CBC Ciphertext (16*n) | HMAC-SHA256 (32B) |
| 固定值 0x80   | 大端 uint64 秒级  | 随机向量  | PKCS7 填充后的 16B 对齐密文   | 覆盖前四段的签名  |
+---------------+-------------------+-----------+-------------------------------+-------------------+
└──────────────────────────── 整体经 URL-safe Base64 编码为 Token ───────────────────────────────┘
```

各字段规格与逆向价值如下：

| 字段 | 字节偏移 | 长度 | 编码/含义 | 逆向分析价值 |
| :--- | :--- | :--- | :--- | :--- |
| **Version** | `0` | `1 B` | 固定为 `0x80`（二进制 `10000000`） | 标志 Fernet v1 协议格式 |
| **Timestamp** | `1 .. 8` | `8 B` | 大端无符号 64 位 Unix 时间戳（秒） | **可直接泄露出样本打包加密时的精确 UTC 时间**，无需密钥！ |
| **IV** | `9 .. 24` | `16 B` | AES-128-CBC 随机初始向量 | 保证同一份源码每次加壳生成的密文均不相同 |
| **Ciphertext** | `25 .. -33` | `16 × n B` | AES-128-CBC + PKCS7 填充密文 | 长度必为 16 的整数倍，可据此粗估内层源码体积 |
| **HMAC-SHA256** | `-32 .. 末` | `32 B` | 对 `Version \|\| Timestamp \|\| IV \|\| Ciphertext` 的签名 | 防篡改校验，任意修改均触发 `InvalidToken` |

**为什么 Base64 编码后几乎恒以 `gAAAAA` 开头？** 我们可以按 6-bit 逐位手算验证：

- 第 0 字节固定为 `0x80 = 10000000`，而当前纪元的 Unix 时间戳约 `1.7 × 10^9`（仅占低 32 位），因此大端 8 字节时间戳的前 4 个字节（字节 1、2、3、4）全为 `0x00`：
  - 头部前 5 字节（40 bits）形如：`80 00 00 00 00` = `100000 000000 000000 000000 000000 000000 0000`；
  - 按每 6 bit 切分映射到 Base64 码表（`0` → `A`，`32` → `g`）：
    - 第 1 组 `100000`（32）→ **`g`**；
    - 第 2~6 组全为 `000000`（0）→ **`AAAAA`**；
  - 只要 Unix 时间戳小于 `2^36`（即公元 **4147 年 8 月**之前），前 36 bit 恒为 `100000` 后接 30 个 `0`，Token 必然以 **`gAAAAA`** 开头！而在 2004–2038 年间，第 5 字节（8 字节大端时间戳低 32 位的最高有效字节，即当前纪元首个非零字节，如 `0x65`~`0x6B`）的高 2 位为 `01`，因此第 7 个字符恒为 **`B`**，形成极高辨识度的 **`gAAAAAB...`** 指纹。

> [!TIP]
> **逆向速查技巧**：今后审计任何未知 Python、Shell 或配置文件时，一旦看到以 `gAAAAA` / `gAAAAAB` 开头、只含 `A-Za-z0-9-_=` 的长字符串，即使没有看到 `from cryptography.fernet import Fernet`，也可第一时间怀疑其为 Fernet 密文，并立即做 Base64 解码核验首字节是否为 `0x80` 以及内嵌打包时间戳。

---

## 三、本地等价加壳靶场：从构建、静态指纹解析到解包与第二阶段审计闭环

为了让你在零网络依赖的本地环境完整走通与 `unpackme.py` 等价的“生成加壳样本 → 纯静态审阅与 Fernet 结构解析 → 隔离 `venv` 截断 `exec()` 安全落盘 → 审计并验证第二阶段源码”全流程，我们构建一套完全无害、100% 可复现的教学靶场。

### 3.1 隔离环境准备（独立 `venv`）

审查依赖 `cryptography` 等第三方库的样本时，务必先在隔离虚拟机或独立 `venv` 中创建干净环境，审计完成后再销毁：

```bash
# 1. 创建独立实验目录与虚拟环境
mkdir -p /tmp/unpackme_lab && cd /tmp/unpackme_lab
python3 -m venv /tmp/re_venv && source /tmp/re_venv/bin/activate
pip install cryptography

# 2. 全部实验结束后退出并彻底清理
# deactivate && rm -rf /tmp/re_venv /tmp/unpackme_lab
```

### 3.2 第一步：生成真实 Fernet 加壳教学样本 `packed_lab.py`

将下方脚本保存为 `build_packed_lab.py` 并运行。它会把一段无害的第二阶段校验源码用真实 `Fernet` 加密，并封装成结构完整的加壳脚本 `packed_lab.py`：

```python
#!/usr/bin/env python3
"""
文件名：build_packed_lab.py
运行命令：python3 build_packed_lab.py
用途：生成本地等价加壳教学样本 packed_lab.py（使用标准 Fernet 加密内层第二阶段源码）。
"""
import base64
import hashlib
from pathlib import Path
from cryptography.fernet import Fernet

# 本地教学用第二阶段源码（无害演示，不涉及任何真实题目 Flag）
STAGE2_SOURCE = '''# unpacked_stage2.py (内层第二阶段教学校验脚本)
ENCODED_TOKEN = [
    118, 123, 120, 101, 126, 127, 119, 117, 65, 92, 95, 72, 84, 95, 78,
    101, 73, 78, 91, 93, 95, 8, 101, 79, 84, 74, 91, 89, 81, 95, 94,
    101, 85, 81, 71,
]
XOR_KEY = 0x3A

def decode_demo_token() -> str:
    return bytes(b ^ XOR_KEY for b in ENCODED_TOKEN).decode("utf-8")

def main() -> None:
    raw = input("Enter stage-2 verification number: ").strip()
    if raw.isdigit() and int(raw) == 202604:
        print("Access granted:", decode_demo_token())
    else:
        print("Access denied. Keep analyzing!")

if __name__ == "__main__":
    main()
'''

SEED_TEXT = "lab_unpackme_seed_2026"


def derive_fernet_key(seed_text: str) -> bytes:
    """将种子派生为 32 字节原始密钥，经 URL-safe Base64 编码后（44 字节）返回 Fernet 密钥。"""
    digest = hashlib.sha256(seed_text.encode("utf-8")).digest()
    assert len(digest) == 32
    key = base64.urlsafe_b64encode(digest)
    assert len(key) == 44
    return key


def main() -> None:
    key = derive_fernet_key(SEED_TEXT)
    token = Fernet(key).encrypt(STAGE2_SOURCE.encode("utf-8"))

    packed_script = f'''#!/usr/bin/env python3
"""本地等价加壳教学样本（模拟 unpackme.py 的自解密包装器结构）。"""
import base64
import hashlib
from cryptography.fernet import Fernet

ENCRYPTED_PAYLOAD = (
    {token!r}
)


def derive_fernet_key(seed_text: str) -> bytes:
    """将种子派生为 32 字节原始密钥，经 URL-safe Base64 编码后（44 字节）返回 Fernet 密钥。"""
    digest = hashlib.sha256(seed_text.encode("utf-8")).digest()
    return base64.urlsafe_b64encode(digest)


def run_packed_loader() -> None:
    """外层加载桩：还原内层第二阶段源码并交由执行汇聚点运行。"""
    key_seed = {SEED_TEXT!r}
    key = derive_fernet_key(key_seed)
    decrypted_source = Fernet(key).decrypt(ENCRYPTED_PAYLOAD).decode("utf-8")

    # 高危执行汇聚点：安全审计时应先截断此处，改为被动打印或落盘审阅
    exec(decrypted_source)


if __name__ == "__main__":
    run_packed_loader()
'''
    Path("packed_lab.py").write_text(packed_script, encoding="utf-8")
    print("[+] Generated packed_lab.py")
    print(f"[+] Derived Fernet key ({len(key)} bytes): {key.decode()}")
    print(f"[+] Token prefix: {token[:12].decode()}... (total {len(token)} bytes)")


if __name__ == "__main__":
    main()
```

本地实测运行输出（因 Fernet 每次加密都会写入当前时间戳与随机 16 字节 IV，你本地复现时 Token 内容会不同，但前缀 `gAAAAAB`、总长度 `932 bytes` 与解密出的源码完全一致）：

```text
[+] Generated packed_lab.py
[+] Derived Fernet key (44 bytes): xscgzz217QNkeyE-opfoHncwZdcbwSh_lrV_eexsgl8=
[+] Token prefix: gAAAAABrFNVH... (total 932 bytes)
```

### 3.3 第二步：纯静态解析外层桩与 Fernet Token 结构（零执行）

拿到 `packed_lab.py` 后，**绝不直接运行**。我们先用编辑器通读外层代码，确认除了标准库 `base64`/`hashlib` 与 `Fernet.decrypt()` 外没有任何隐蔽文件写操作或网络请求，并确认执行汇聚点位于 `run_packed_loader()` 末尾的 `exec(decrypted_source)`。

接着可以用下方纯静态脚本 `inspect_fernet_token.py`（通过 `ast.parse` 提取字面量，**完全不导入也不执行 `packed_lab.py`**）透视 Fernet Token 的二进制元数据：

```python
#!/usr/bin/env python3
"""
文件名：inspect_fernet_token.py
运行命令：python3 inspect_fernet_token.py
用途：纯静态解析 packed_lab.py 中的 Fernet Token 二进制布局，不执行任何目标代码。
"""
import ast
import base64
import datetime
import struct
from pathlib import Path

tree = ast.parse(Path("packed_lab.py").read_text(encoding="utf-8"))
token = None
for node in tree.body:
    if isinstance(node, ast.Assign):
        for target in node.targets:
            if isinstance(target, ast.Name) and target.id == "ENCRYPTED_PAYLOAD":
                token = ast.literal_eval(node.value)

assert isinstance(token, bytes), "ENCRYPTED_PAYLOAD not found"
raw = base64.urlsafe_b64decode(token)

version = raw[0]
timestamp = struct.unpack(">Q", raw[1:9])[0]
iv = raw[9:25]
ciphertext = raw[25:-32]
hmac_sig = raw[-32:]
utc_time = datetime.datetime.fromtimestamp(timestamp, datetime.timezone.utc)

print(f"Base64 prefix : {token[:12].decode()}... (len={len(token)} B)")
print(f"Decoded total : {len(raw)} B")
print(f"Version (1B)  : 0x{version:02x}")
print(f"Timestamp (8B): {timestamp} ({utc_time.isoformat()})")
print(f"IV (16B)      : {iv.hex()}")
print(f"Ciphertext    : {len(ciphertext)} B (16B aligned: {len(ciphertext) % 16 == 0})")
print(f"HMAC-SHA256   : {hmac_sig.hex()} ({len(hmac_sig)} B)")
```

本地实测输出（可见 `1 + 8 + 16 + 640 + 32 = 697 B`，Base64 编码长度为 `ceil(697 / 3) × 4 = 932 B`）：

```text
Base64 prefix : gAAAAABrFNVH... (len=932 B)
Decoded total : 697 B
Version (1B)  : 0x80
Timestamp (8B): 1796527431 (2026-12-06T03:23:51+00:00)
IV (16B)      : 144575ee5bb25c66b1528cbfdcaad84f
Ciphertext    : 640 B (16B aligned: True)
HMAC-SHA256   : dfc51e6434cebe1eeabb27e994ea3d62b33931df00ce746083b15c8adfea8745 (32 B)
```

### 3.4 第三步：截断 `exec()` 安全解包并落盘为 `unpacked_stage2.py`

理解 `eval` 与 `exec` 的边界差异是精准拦截汇聚点的前提：

| 内置函数 | 执行范围 | 返回值 | 逆向与审计特征 |
| :--- | :--- | :--- | :--- |
| **`eval(expr)`** | 仅单个 Python 表达式 | 表达式求值结果 | 常用于动态还原字符串或轻量算术公式 |
| **`exec(code)`** | 完整多行代码块（含导入与定义） | 恒返回 `None` | 加壳脚本与多阶段加载器最常见的执行汇聚点 |

**核心机理结论**：只要脚本被设计为可在客户端独立自解密运行，密文负载、解密算法与密钥派生路径就必须同时存在于本地。确认外层加载桩本身无恶意副作用后，我们**不改原样本**，而是复制出一份 `packed_lab_audit.py`，将末尾的 `exec(decrypted_source)` 替换为被动落盘与打印输出：

```bash
# 复制样本并将 exec(decrypted_source) 替换为被动写文件与打印（不执行内层源码）
python3 - <<'EOF'
from pathlib import Path
src = Path("packed_lab.py").read_text(encoding="utf-8")
patched = "from pathlib import Path\n" + src.replace(
    "exec(decrypted_source)",
    'Path("unpacked_stage2.py").write_text(decrypted_source, encoding="utf-8")\n'
    '    print("[Audit Notice] Execution sink bypassed; dumped to unpacked_stage2.py")\n'
    '    print("-" * 60)\n'
    '    print(decrypted_source)'
)
Path("packed_lab_audit.py").write_text(patched, encoding="utf-8")
EOF

# 在独立 venv 中运行修改后的审计副本
python3 packed_lab_audit.py
```

真实终端输出（完整还原出第二阶段明文源码，未触发任何 `exec` 执行）：

```text
[Audit Notice] Execution sink bypassed; dumped to unpacked_stage2.py
------------------------------------------------------------
# unpacked_stage2.py (内层第二阶段教学校验脚本)
ENCODED_TOKEN = [
    118, 123, 120, 101, 126, 127, 119, 117, 65, 92, 95, 72, 84, 95, 78,
    101, 73, 78, 91, 93, 95, 8, 101, 79, 84, 74, 91, 89, 81, 95, 94,
    101, 85, 81, 71,
]
XOR_KEY = 0x3A

def decode_demo_token() -> str:
    return bytes(b ^ XOR_KEY for b in ENCODED_TOKEN).decode("utf-8")

def main() -> None:
    raw = input("Enter stage-2 verification number: ").strip()
    if raw.isdigit() and int(raw) == 202604:
        print("Access granted:", decode_demo_token())
    else:
        print("Access denied. Keep analyzing!")

if __name__ == "__main__":
    main()
```

### 3.5 第四步：静态审计还原出的第二阶段逻辑并闭环验证

在原视频 `unpackme.py` 的后半段中，**把内层源码 dump 出来只是完成了一半，真正完成闭环的是继续静态审计第二阶段逻辑**：

1. **锁定校验入口与放行条件**：通读 `unpacked_stage2.py`，发现 `main()` 读取标准输入 `raw`，当且仅当 `raw.isdigit() and int(raw) == 202604` 时进入成功分支并调用 `decode_demo_token()`。
2. **判断是否存在隐藏加密或二次混淆**：查看 `decode_demo_token()`，它只是对硬编码字节列表 `ENCODED_TOKEN` 逐字节与 `0x3A` 异或（既无需暴力猜口令，也无需联网）。
3. **验证结论（纯静态解码 & 隔离运行双向验证）**：确认 `unpacked_stage2.py` 仅包含标准输入输出与内存异或、无任何危险操作后，既可用一行 Python 离线解码，也可向脚本喂入正确/错误数字进行正反双向验证：

```bash
# 方式 A：直接向已审计确认无害的第二阶段脚本输入 202604（与错误输入对照）
echo "202604" | python3 unpacked_stage2.py
echo "999999" | python3 unpacked_stage2.py
```

本地实测输出：

```text
Enter stage-2 verification number: Access granted: LAB_DEMO{fernet_stage2_unpacked_ok}
Enter stage-2 verification number: Access denied. Keep analyzing!
```

至此，我们就完整复现了从“外层 Fernet 密文黑盒”→“识别 `gAAAAA` 指纹与头部结构”→“截断 `exec()` 落盘明文”→“静态提取校验条件与解码令牌”的完整逆向闭环。在官方 PicoCTF 2022 `unpackme.py` 题目中，逻辑脉络如出一辙：外层直接将 32 字节硬编码 ASCII 密钥串经 `base64.b64encode()` 编码为 Fernet 密钥，再解密内嵌源码交给 `exec()`；将其改为 `print()` 导出内层代码后，即可直接从第二阶段源码的 `if` 条件分支中定位预期的口令字符串并完成验证。

> [!TIP]
> **逆向视角衔接**：第 7 课（`bloat.py`）聚焦纯冗余混淆的 Python 脚本；真实样本常将“外层加密加壳 + 内层代码混淆”叠加，先完成本课的外层解包再开展第 7 课的 AST/正则去混淆，是标准分层分析策略。

## 四、蓝队防御视角与动态执行治理

从安全工程视角，本课对应两类高层安全风险：

1. **不可信动态代码执行风险**：在生产代码中对外部或复杂数据调用 `exec()`/`eval()`，会直接引入任意代码执行隐患并削弱静态安全审计能力。
2. **客户端自解密的伪机密性**：将对称密钥派生逻辑与密文一并下发给用户端，本质上属于以隐蔽代替安全，无法保护商业算法或敏感凭据。

**防御实践要点**：在工程代码中禁止使用 `exec()`/`eval()` 解析外部数据，改用显式分发映射或结构化配置（JSON）；将真正的密钥与核心校验迁移至受控服务端；分析来源不明的加壳脚本时始终坚持先静态审阅、再断网沙箱隔离的最小权限原则。

> [!WARNING]
> **常见坑点与避坑指南**：不要误以为把末尾的 `exec()` 替换为 `print()` 就绝对安全——恶意样本可能在顶层 `import` 钩子、自定义 `__getattr__` 或解密前的辅助函数中隐藏文件修改、持久化或外联行为。任何运行前都必须先完整通读外层源码，并在无特权隔离沙箱中操作。

## 课后动手小练习

### 练习 1：实战拆包——篡改校验与手动提取内层源码

在 `/tmp/unpackme_lab` 中运行 `build_packed_lab.py` 生成 `packed_lab.py`，然后完成以下三步实操并记录观察结果：
1. 运行 `inspect_fernet_token.py`，核验 `Version`、`Timestamp` 与 `Ciphertext` 长度是否满足 `16` 字节对齐；
2. 尝试将 `packed_lab_audit.py` 中 `ENCRYPTED_PAYLOAD` 的最后一个非 `=` 字符改掉 1 个字母再运行，观察抛出什么异常以及原因；
3. 不运行 `unpacked_stage2.py`，仅用一行 Python 静态读取并解码其中的 `ENCODED_TOKEN`。

<details><summary>点击查看参考答案与解析</summary>

1. `inspect_fernet_token.py` 应输出 `Version = 0x80`、打包时的精确 UTC 时间戳、16 字节 IV、`640 B`（`640 % 16 == 0`）密文以及 32 字节 HMAC-SHA256 签名。
2. 修改 Token 末尾字符会破坏 HMAC-SHA256 认证标签（或密文字节），`Fernet.decrypt()` 在验证签名阶段即失败并抛出 `cryptography.fernet.InvalidToken`，印证 Fernet 属于认证加密（Encrypt-then-MAC）。
3. 纯静态离线解码命令（只需知道 `ENCODED_TOKEN` 与 `XOR_KEY = 0x3A`）：
```bash
python3 -c 'import ast, pathlib; t=ast.parse(pathlib.Path("unpacked_stage2.py").read_text()); env={n.targets[0].id: ast.literal_eval(n.value) for n in t.body if isinstance(n, ast.Assign)}; print(bytes(b^env["XOR_KEY"] for b in env["ENCODED_TOKEN"]).decode())'
```
输出 `LAB_DEMO{fernet_stage2_unpacked_ok}`，全程无需执行目标脚本的任何代码。

</details>

### 练习 2：靶场迁移——复现 PicoCTF 2022 官方 `unpackme.py`

前往官方 PicoCTF 2022 平台下载 `unpackme.py` 题目文件，按本课规范化工作流完成独立解包与审计：
1. 纯静态审阅下载的 `unpackme.py`，核验其 32 字节原始密钥的编码方式（对比本课教学靶场的 `sha256` 派生与官方样本对 32 字节硬编码密钥串直接做 Base64 编码的方式）以及密文前缀是否符合 `gAAAAA` 指纹；
2. 在独立 `venv` 中复制副本，将 `exec(...)` 替换为 `print(...)` 或写入 `stage2.py` 导出第二阶段源码；
3. 静态阅读导出的第二阶段源码，找到程序期望的校验口令并在原脚本中验证结果。

<details><summary>点击查看参考答案与解析</summary>

标准迁移步骤清单（遵循诚实溯源原则，具体口令与 Flag 请以你从官方平台下载的实时样本为准）：
1. **静态初筛**：用 `cat` 或只读编辑器打开官方 `unpackme.py`，确认密文以 `gAAAAA` 开头，并核验其密钥构造逻辑——官方样本并未调用 `hashlib` 做哈希派生，而是直接将 32 字节硬编码 ASCII 密钥串经 `base64.b64encode()` 编码为 44 字节 Fernet 密钥。
2. **隔离解包**：激活 `venv` 后复制出 `unpackme_audit.py`，把末尾 `exec(plain.decode())` 改为 `print(plain.decode())` 运行，即可零风险查看内层源码。
3. **二阶段审计**：在解包后的第二阶段源码 `if` 条件分支中直接定位预期的口令字符串，再重新运行未修改的 `unpackme.py` 输入该口令即可验证通过。

</details>

### 练习 3：客户端自解密包装与原生加壳的共性思考

将核心 Python 脚本以 `Fernet` 加密并把密钥派生逻辑一同写入启动器，能否有效保护源码不被逆向？这种脚本级自解密包装（`decrypt -> exec`）与第 10 课的原生 UPX 二进制加壳在逆向方法论上有何共通之处？

<details><summary>点击查看参考答案与解析</summary>

不能保护源码。对称加密的机密性完全依赖密钥保密；只要脚本必须在客户端本地离线自解密执行，密文、算法与密钥派生路径就必然同时暴露给分析者。Python 加壳与原生 UPX 二进制加壳虽然分别工作在解释器源码字符串层与进程内存机器码层，但在脱壳方法论上高度相通：**都不硬破解底层加密/压缩算法，而是依托程序自带的还原逻辑，在负载刚还原完毕、尚未移交控制流（`exec()` / 跳转到 OEP）的边界直接捕获明文代码。**

</details>

<!-- NEXT_STEP_NAV_START -->
---

> ⬅️ 上一课：[Java 源码静态阅读与 Base64 编码原理](./05-java-code-and-base64-encoding-picoctf-2022-21-safe-opener.md) ｜ 📖 [本课目录](./README.md) ｜ ➡️ 下一课：[Python 代码反混淆与自动化还原实战：拆解字符表拼接、死代码膨胀与字节码观测](./07-deobfuscating-python-code-picoctf-2022-30-bloat-py.md)
