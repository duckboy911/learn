# 逆向分析 WannaCry（三）：混合加密架构与解密组件原理（Reversing WannaCry Part 3 - The encryption component）

> 📍 **当前位置**：[首页](../../../README.md) › [🧭 通关向导](../../../LEARNING-PATH.md) › [阶段 5](../../README.md) › [方向目录](../README.md) › [5.5.4 Ghidra 完整拆解 WannaCry（3 集）](./README.md) › 第 3 / 3 课

> | 项目 | 内容 |
> | :--- | :--- |
> | **所属阶段** | [阶段 5：细分方向进阶（6 大方向全深度展开）](../../README.md) |
> | **所属课程** | [5.5.4 stacksmashing — Reversing WannaCry](./README.md)（第 3 / 3 课） |
> | **原视频 / 课程直达** | [YouTube: Reversing WannaCry Part 3 - The encryption component](https://www.youtube.com/watch?v=ru5VzUigKqw&list=PLniOzp3l9V83Yf52IXJTvW9rjstdqkduP&index=3) |
> | **时长 / 章节范围** | 14:11（WannaCry 加密组件静态分析、混合密码架构与解密流程原理） |
> | **前置知识** | 第 1–2 课 Ghidra 静态分析与资源解包基础、对称加密（AES）与非对称加密（RSA）基础概念、Windows PE 导入表与结构体字节序基础 |
> | **资料溯源与严谨度标注** | 基于本集原视频元数据与对应核心逆向技术原理编写，原样本逐帧细节与偏移请对照原视频；文中实操代码均为无害的蓝队静态特征定位与容器取证解析教学模型，已在本地 Linux 环境下实测复现，严格遵循防御性安全分析视角 |

## 本节学习目标

学完本课后，你将能够：

1. 理解 WannaCry 采用的 **RSA-2048 + AES-128-CBC 混合加密架构**，理清主公钥、主机本地密钥对与单文件临时对称密钥三层关系。
2. 掌握在 **Ghidra** 中定位密码学组件的静态方法：识别 **Windows CryptoAPI** 导入调用链、**`PUBLICKEYBLOB` / `PRIVATEKEYBLOB`** 布局与嵌入式 **AES S-Box** 指纹。
3. 解析 **`.WNCRY` 密文容器头部结构**，从蓝队视角推演解密器工作流程及历史性易失性内存取证恢复的底层前提。
4. 建立针对加密型恶意软件的蓝队响应与系统加固思路（断网隔离、内存保全、不可变备份与最小权限）。

## 核心英文术语对照表

| 英文术语 | 中文含义 | 本课核心理解 |
| :--- | :--- | :--- |
| **Hybrid Encryption** | 混合加密体制 | 对称加密处理大文件主体，非对称加密仅封装短对称密钥 |
| **Windows CryptoAPI** | Windows 加密 API | `ADVAPI32.DLL` 原生接口，承担密钥生成、导入导出与 RSA 运算 |
| **CSP (Cryptographic Service Provider)** | 加密服务提供者 | Windows 底层密码算法实现模块（如 `PROV_RSA_AES`） |
| **BLOBHEADER** | 密钥块公共头 | 8 字节结构，标识密钥块类型、版本与算法 ID |
| **PUBLICKEYBLOB / PRIVATEKEYBLOB** | 公钥块 / 私钥块 | CryptoAPI 序列化 RSA 密钥的标准二进制格式，魔数为 `RSA1` / `RSA2` |
| **Per-File Ephemeral Key** | 单文件临时密钥 | 为每个文件独立生成的随机 128 位 AES 密钥 |
| **AES-128-CBC** | 128 位分组链接模式 | 固定 16 字节分组的对称算法，需对齐填充并记录明文原长 |
| **File Container Magic** | 文件容器魔数 | 密文文件头部固定签名（`WANACRY!`），用于格式识别 |
| **CSPRNG** | 安全伪随机数生成器 | 如 `CryptGenRandom`，提供不可预测的密钥随机源 |
| **Volatile Memory Forensics** | 易失性内存取证 | 断电重启前提取 RAM 镜像，排查释放后未清零的密钥残余 |

---

## 一、混合加密架构全景：RSA-2048 与 AES-128-CBC 的三层密钥链

前两课完成了 Kill-Switch 识别与嵌套载荷解包，本课聚焦 WannaCry 的加密与解密架构。分析此类样本时，核心在于先还原其**三层密钥信任链（Key Hierarchy）**。

非对称算法（RSA）开销大且单次输入受模长限制，不适合直接加密文件主体；纯对称算法若硬编码密钥，则会被静态反编译直接提取。因此该样本采用典型混合架构：

1. **内置主公钥**：二进制中硬编码攻击者的 **RSA-2048 主公钥**，配对主私钥始终离线留存。
2. **单机本地密钥对**：初始化时调用 Windows CryptoAPI 为每台主机动态生成独立的 **RSA-2048 密钥对**——本地公钥明文落盘为 `00000000.pky`，本地私钥经主公钥加密后保存为 `00000000.eky`，随后释放内存私钥句柄。
3. **单文件随机对称密钥**：每个目标文件通过 CSPRNG 获取独立的 **16 字节 AES-128 密钥**，用嵌入式 AES-128-CBC 加密正文，再用本地公钥将该 AES 密钥封装为 256 字节 RSA 密文写入文件头。

```mermaid
flowchart TD
    A["内置主 RSA-2048 公钥"] -->|"封装本地私钥"| B["落盘加密私钥 00000000.eky"]
    C["主机启动: CryptoAPI 生成本地 RSA 密钥对"] -->|"明文导出"| D["本地公钥 00000000.pky"]
    C -->|"主公钥封装后释放内存句柄"| B
    E["CSPRNG 生成单文件 16 字节 AES 密钥"] -->|"AES-128-CBC 加密主体"| F["密文容器 .WNCRY"]
    E -->|"由 00000000.pky 封装为 256 字节"| F
    B -.->|"仅离线主私钥可解开"| G["恢复本地私钥 00000000.dky"]
    G -->|"CryptDecrypt 解开 256 字节密钥块"| H["还原单文件 16 字节 AES 密钥"]
    H -->|"AES-128-CBC 解密并按原长截断"| I["还原原始明文文件"]
```

> [!TIP]
> **逆向视角衔接**：在 Ghidra 中审查加密模块时，优先核查**随机源质量**与**私钥生命周期**。由于 WannaCry 依赖系统级 `CryptGenRandom` 与标准 RSA-2048，其算法链本身无明显弱点，历史上真正形成突破口的是旧版系统内存释放未清零的实现细节。

---

## 二、Ghidra 静态定位密码学组件：CryptoAPI 与嵌入式常量指纹

面对一个剥离调试符号（stripped）的 PE 可执行文件，如何在上千个函数中几分钟内精准定位加密与密钥管理代码？逆向分析通常采用**“导入表追踪 + 二进制特征字节扫描”**双管齐下的策略。

### 1. 追踪 `ADVAPI32.DLL` 导入表中的 CryptoAPI 调用链

在 Ghidra 的 Symbol Tree 中展开 `Imports -> ADVAPI32.DLL`，若同时出现以下关键函数组合，即可高度确认样本调用了 Windows CryptoAPI 完成非对称密钥管理：

| Windows CryptoAPI 函数 | 核心职责 | 逆向关注参数 |
| :--- | :--- | :--- |
| `CryptAcquireContextA/W` | 获取加密服务提供者（CSP）句柄 | `dwProvType` 为 `0x18`（`PROV_RSA_AES`） |
| `CryptImportKey` | 将二进制密钥 Blob 导入 CSP | 第 2 个参数指向 `PUBLICKEYBLOB` 或 `PRIVATEKEYBLOB` 缓冲区 |
| `CryptGenKey` | 生成新的 RSA 密钥对 | `Algid` 为 `0x0000A400`（`CALG_RSA_KEYX`），`dwFlags` 高 16 位指定 `2048` 比特（常见如 `0x08000001`，含 `CRYPT_EXPORTABLE` 标志） |
| `CryptExportKey` | 导出公钥或私钥 Blob 供持久化 | `dwBlobType` 为 `0x06`（公钥）或 `0x07`（私钥） |
| `CryptGenRandom` | 生成高熵随机字节 | 缓冲长度 `0x10`（16 字节）通常对应 AES-128 密钥 |
| `CryptEncrypt` / `CryptDecrypt` | 使用导入的 RSA 密钥执行加解密 | 输入长度 `0x10`、输出缓冲 `0x100` 指向 RSA-2048 包裹 AES 密钥 |
| `CryptDestroyKey` | 释放内存密钥句柄 | 审计其前后是否执行 `SecureZeroMemory` 清零敏感缓冲 |

沿着 `CryptImportKey` 的交叉引用（XREF）回溯，你很快就能在 `.rdata` 或 `.data` 段看到一个结构规整的二进制密钥块——这就是 Microsoft CryptoAPI 定义的 **`PUBLICKEYBLOB`** 结构：

```text
Offset   Size   Field Name   Typical Value (Little-Endian)        Meaning
─────────────────────────────────────────────────────────────────────────────────────────
+0x00    1 B    bType        0x06 (PUBLIC) / 0x07 (PRIVATE)       BLOBHEADER: 密钥块类型
+0x01    1 B    bVersion     0x02 (CUR_BLOB_VERSION)              BLOBHEADER: 格式版本号
+0x02    2 B    reserved     0x0000                               BLOBHEADER: 保留字段
+0x04    4 B    aiKeyAlg     0x0000A400 (CALG_RSA_KEYX)           BLOBHEADER: RSA 密钥交换
─────────────────────────────────────────────────────────────────────────────────────────
+0x08    4 B    magic        0x31415352 ("RSA1") / "RSA2"         RSAPUBKEY: 公钥/私钥魔数
+0x0C    4 B    bitlen       0x00000800 (2048 bits)               RSAPUBKEY: 模数长度(位)
+0x10    4 B    pubexp       0x00010001 (65537)                   RSAPUBKEY: 公钥指数 e
─────────────────────────────────────────────────────────────────────────────────────────
+0x14  256 B    modulus[]    [Little-Endian 256-byte N]           RSA-2048 模数主体
```

与此同时，样本对文件主体的 AES-128-CBC 运算并未依赖 CryptoAPI，而是将标准 AES 查找表（S-Box 或优化后的 T-Tables）静态编译进可执行文件。在 Ghidra 中使用 `Search -> For Bytes` 检索 FIPS-197 正向 S-Box 起始特征 **`63 7c 77 7b f2 6b 6f c5`**，即可直接定位对称加密实现。

### 2. 无害教学实验 A：在无符号二进制中定位 CryptoAPI Blob 与 AES S-Box

下面我们用一段完全无害的本地 C 程序（仅嵌入公开的 AES S-Box 片段与无真实密钥的模拟 `PUBLICKEYBLOB` 头部，不包含任何加解密或文件操作逻辑），在 Linux 上剥离符号编译后，用 Python 脚本复现 Ghidra 的底层字节指纹定位流程。

第一步，创建 `crypto_blob_lab.c` 并编译为无符号可执行文件：

```c
#include <stdio.h>
#include <stdint.h>

/* 教学用无害结构：复现 Windows CryptoAPI PUBLICKEYBLOB 头部布局 */
#pragma pack(push, 1)
typedef struct {
    uint8_t  bType;      /* 0x06 = PUBLICKEYBLOB, 0x07 = PRIVATEKEYBLOB */
    uint8_t  bVersion;   /* 0x02 = CUR_BLOB_VERSION */
    uint16_t reserved;   /* 保留字段，恒为 0x0000 */
    uint32_t aiKeyAlg;   /* 0x0000A400 = CALG_RSA_KEYX */
} BLOBHEADER_MOCK;

typedef struct {
    uint32_t magic;      /* 0x31415352 ("RSA1" 公钥) / 0x32415352 ("RSA2" 私钥) */
    uint32_t bitlen;     /* RSA 模数位数，如 2048 */
    uint32_t pubexp;     /* 公钥指数，常见为 65537 (0x00010001) */
} RSAPUBKEY_MOCK;

typedef struct {
    BLOBHEADER_MOCK hdr;
    RSAPUBKEY_MOCK  rsa;
    uint8_t         dummy_modulus[16]; /* 仅用于结构演示的占位字节，非真实密钥 */
} DEMO_PUBKEY_BLOB;
#pragma pack(pop)

/* FIPS-197 公开标准 AES 正向 S-Box 前 32 字节（放入 .rodata 段） */
const uint8_t AES_SBOX_PREFIX[32] = {
    0x63, 0x7c, 0x77, 0x7b, 0xf2, 0x6b, 0x6f, 0xc5,
    0x30, 0x01, 0x67, 0x2b, 0xfe, 0xd7, 0xab, 0x76,
    0xca, 0x82, 0xc9, 0x7d, 0xfa, 0x59, 0x47, 0xf0,
    0xad, 0xd4, 0xa2, 0xaf, 0x9c, 0xa4, 0x72, 0xc0
};

/* 静态嵌入的模拟 CryptoAPI 公钥头部（无任何真实加解密功能） */
const DEMO_PUBKEY_BLOB EMBEDDED_BLOB = {
    .hdr = { 0x06, 0x02, 0x0000, 0x0000A400 },
    .rsa = { 0x31415352, 2048, 65537 },
    .dummy_modulus = {
        0x11, 0x22, 0x33, 0x44, 0x55, 0x66, 0x77, 0x88,
        0x99, 0xaa, 0xbb, 0xcc, 0xdd, 0xee, 0xff, 0x01
    }
};

int main(int argc, char **argv) {
    (void)argv;
    /* 使用 volatile 指针防止编译器常量折叠，保留只读数据段中的真实结构 */
    const volatile DEMO_PUBKEY_BLOB *p = &EMBEDDED_BLOB;
    printf("[*] BLOBHEADER=%zu B, RSAPUBKEY=%zu B\n",
           sizeof(BLOBHEADER_MOCK), sizeof(RSAPUBKEY_MOCK));
    printf("[*] bType=0x%02X, aiKeyAlg=0x%08X, bitlen=%u, pubexp=%u\n",
           p->hdr.bType, p->hdr.aiKeyAlg, p->rsa.bitlen, p->rsa.pubexp);
    printf("[*] S-Box[%d]=0x%02X\n", argc & 0x1F, AES_SBOX_PREFIX[argc & 0x1F]);
    return 0;
}
```

第二步，编写静态特征定位脚本 `scan_crypto_artifacts.py`，在剥离符号后的二进制中定位两类密码学结构：

```python
#!/usr/bin/env python3
"""静态密码学指纹定位演示：在无符号二进制中搜索 AES S-Box 与 CryptoAPI RSA1 Blob 头部"""
import struct
import sys

# 公开密码学与结构体特征字节（小端序）
AES_SBOX_SIG = bytes.fromhex("637c777bf26b6fc5")
# BLOBHEADER (PUBLICKEYBLOB=0x06, ver=0x02, res=0x0000, CALG_RSA_KEYX=0x0000A400) + "RSA1"
RSA1_BLOB_SIG = struct.pack("<BBHI4s", 0x06, 0x02, 0x0000, 0x0000A400, b"RSA1")

def scan_binary(path: str) -> None:
    with open(path, "rb") as f:
        data = f.read()

    # 1. 定位嵌入式 AES S-Box 常量表
    sbox_off = data.find(AES_SBOX_SIG)
    if sbox_off != -1:
        print(f"[+] 发现 AES S-Box 特征 @ 文件偏移 0x{sbox_off:04x}")
    else:
        print("[-] 未发现 AES S-Box 特征")

    # 2. 定位 Windows CryptoAPI PUBLICKEYBLOB 结构体
    blob_off = data.find(RSA1_BLOB_SIG)
    if blob_off != -1:
        # 解析紧随其后的 bitlen (uint32) 与 pubexp (uint32)
        bitlen, pubexp = struct.unpack_from("<II", data, blob_off + len(RSA1_BLOB_SIG))
        print(f"[+] 发现 CryptoAPI PUBLICKEYBLOB (RSA1) @ 文件偏移 0x{blob_off:04x}")
        print(f"    -> RSA 位长: {bitlen} bits, 公钥指数 e: {pubexp} (0x{pubexp:x})")
    else:
        print("[-] 未发现 CryptoAPI PUBLICKEYBLOB 特征")

if __name__ == "__main__":
    scan_binary(sys.argv[1])
```

编译运行并执行扫描（本地实测输出）：

```bash
$ gcc -O1 -s -Wall -Wextra crypto_blob_lab.c -o crypto_blob_lab
$ ./crypto_blob_lab
[*] BLOBHEADER=8 B, RSAPUBKEY=12 B
[*] bType=0x06, aiKeyAlg=0x0000A400, bitlen=2048, pubexp=65537
[*] S-Box[1]=0x7C
$ python3 scan_crypto_artifacts.py crypto_blob_lab
[+] 发现 AES S-Box 特征 @ 文件偏移 0x20c0
[+] 发现 CryptoAPI PUBLICKEYBLOB (RSA1) @ 文件偏移 0x2080
    -> RSA 位长: 2048 bits, 公钥指数 e: 65537 (0x10001)
```

> [!WARNING]
> **常见坑点与避坑指南**：
> 1. **字节序陷阱**：Windows CryptoAPI 导出/导入的 RSA 模数（`modulus`）与私要素数（`p`, `q`）全部采用 **小端序（Little-Endian）** 存储，而 OpenSSL / PEM / ASN.1 DER 格式采用 **大端序（Big-Endian）**。在跨平台脚本解析或验证密钥时，若忘记将字节序反转，得到的模数将彻底错误。
> 2. **实验环境隔离**：学习真实恶意样本的静态分析时，切勿在宿主机或联网办公机上直接运行未知二进制；务必在断网快照虚拟机（如 Flare-VM / REMnux）中仅进行只读静态分析。

---

## 三、`.WNCRY` 密文容器格式与解密组件（WannaDecryptor）原理

在加密组件的逆向收尾阶段，stacksmashing 进一步检查了 WannaDecryptor 的解密逻辑与文件容器格式。理解加密后的文件结构，能帮助我们反推解密器每一步所需的前置条件。

### 1. `.WNCRY` 密文文件的二进制容器布局

WannaCry 处理后的文件拥有高度规范的头部元数据，按小端序紧凑排列如下：

```text
Offset    Size        Field Name      Example / Value              Description
──────────────────────────────────────────────────────────────────────────────────────────
+0x000    8 bytes     magic           "WANACRY!" (57 41 4E 41...)  固定容器魔数，供解密器校验
+0x008    4 bytes     enc_key_len     0x00000100 (256 bytes)       RSA 密文密钥块长度
+0x00C  256 bytes     wrapped_key     [256-byte RSA-2048 block]    被本地公钥封装的 AES 密钥
+0x10C    4 bytes     crypto_flag     0x00000004                   加密模式/处理类型标志
+0x110    8 bytes     orig_size       uint64 (原始明文字节数)       用于解密后精确截断填充字节
+0x118    variable    ciphertext      AES-128-CBC (16 字节对齐)     加密后的文件正文载荷
```

### 2. 解密器（WannaDecryptor）的核心推演逻辑

结合 Ghidra 对解密器逻辑的静态分析，完整解密遵循以下链路：

1. **导入本地私钥**：检查同目录是否存在 **`00000000.dky`**（明文 `PRIVATEKEYBLOB`），调用 `CryptImportKey` 载入 CSP。
2. **解包单文件密钥**：验证容器前 8 字节为 `WANACRY!`，读取 256 字节 `wrapped_key`，调用 `CryptDecrypt` 还原 16 字节 AES-128 密钥。
3. **解密主体并截断**：用 AES-128-CBC（零 IV）解密 `+0x118` 之后的载荷，并按 `+0x110` 处的 `orig_size` 截去末尾填充字节。

至于解密器提供的“**免费试解密少量样本文件**”功能，其本质并非本地藏有主私钥，而是针对极少数预置演示样本或特定标志条目保留了局部临时密钥路径，无法用于恢复普通受影响文件。

> [!TIP]
> **逆向视角衔接**：容器头在 `+0x110` 专门保存 `orig_size` 是识别底层分组密码的典型信号——流密码密文与明文等长，而 AES-CBC 必须按 16 字节块对齐，因此需要显式记录原长以便精确截断。

### 3. 无害教学实验 B：只读 `.WNCRY` 容器头部取证解析器

下面用只读内存脚本 `wncry_header_audit.py` 构造无害模拟缓冲区（不触碰磁盘、不含加密逻辑），演示蓝队取证如何校验魔数、密钥封装长度、16 字节对齐与载荷香农熵：

```python
#!/usr/bin/env python3
"""蓝队取证教学脚本：解析模拟的 .WNCRY 容器头部元数据与载荷熵值（只读内存演示，不执行任何文件加密）"""
import math
import os
import struct
from collections import Counter

MAGIC = b"WANACRY!"

def shannon_entropy(data: bytes) -> float:
    """计算字节序列的香农熵（范围 0.0 ~ 8.0 bits/byte）"""
    if not data:
        return 0.0
    counts = Counter(data)
    total = len(data)
    return -sum((c / total) * math.log2(c / total) for c in counts.values())

def build_synthetic_container(orig_size: int = 1029) -> bytes:
    """在内存中构造一份无害的模拟 .WNCRY 格式测试缓冲区（不含真实加密逻辑）"""
    # 模拟 256 字节 RSA-2048 封装密钥块（纯随机占位字节）
    mock_wrapped_key = os.urandom(256)
    enc_key_len = len(mock_wrapped_key)   # 0x00000100 (256 字节)
    crypto_flag = 0x00000004              # 标准模式标志位
    # AES-128-CBC 密文体按 16 字节分组对齐（向上取整）
    padded_len = ((orig_size + 15) // 16) * 16
    mock_ciphertext = os.urandom(padded_len)

    # 严格按小端序拼接头部各字段
    header = (
        MAGIC
        + struct.pack("<I", enc_key_len)
        + mock_wrapped_key
        + struct.pack("<I", crypto_flag)
        + struct.pack("<Q", orig_size)
    )
    return header + mock_ciphertext

def parse_wncry_buffer(buf: bytes) -> None:
    """静态解析容器头部，检验结构完整性与载荷特征"""
    # 1. 校验 8 字节魔数
    if len(buf) < 12 or buf[:8] != MAGIC:
        raise ValueError("无效容器：未检测到 WANACRY! 魔数")

    # 2. 解析 RSA 封装密钥长度（偏移 0x08，uint32 小端）
    (enc_key_len,) = struct.unpack_from("<I", buf, 8)
    meta_offset = 12 + enc_key_len
    if len(buf) < meta_offset + 12:
        raise ValueError("容器截断：头部长度不足")

    # 3. 提取 RSA 密文密钥块、模式标志与原始明文大小
    wrapped_key = buf[12:meta_offset]
    crypto_flag, orig_size = struct.unpack_from("<IQ", buf, meta_offset)
    payload = buf[meta_offset + 12:]

    # 4. 校验 AES 16 字节分组对齐与载荷香农熵
    aligned = (len(payload) % 16 == 0)
    pad_bytes = len(payload) - orig_size
    entropy = shannon_entropy(payload)

    print("=== .WNCRY 容器取证解析报告 ===")
    print(f"[+] 头部魔数 (0x000)      : {buf[:8].decode('ascii')}")
    print(f"[+] 封装密钥长度 (0x008)  : {enc_key_len} 字节 (RSA-{enc_key_len * 8})")
    print(f"[+] 封装密钥前 8 字节     : {wrapped_key[:8].hex()}")
    print(f"[+] 加密模式标志 (0x{meta_offset:03x}) : 0x{crypto_flag:08x}")
    print(f"[+] 原始明文长度 (0x{meta_offset+4:03x}) : {orig_size} 字节")
    print(f"[+] 密文载荷长度 (0x{meta_offset+12:03x}) : {len(payload)} 字节 (16字节对齐={aligned}, 填充={pad_bytes} B)")
    print(f"[+] 密文载荷香农熵        : {entropy:.4f} bits/byte")

if __name__ == "__main__":
    sample_buf = build_synthetic_container(orig_size=1029)
    parse_wncry_buffer(sample_buf)
```

运行结果示例（本地实测验证）：

```text
=== .WNCRY 容器取证解析报告 ===
[+] 头部魔数 (0x000)      : WANACRY!
[+] 封装密钥长度 (0x008)  : 256 字节 (RSA-2048)
[+] 封装密钥前 8 字节     : f790dd126118cd7b
[+] 加密模式标志 (0x10c) : 0x00000004
[+] 原始明文长度 (0x110) : 1029 字节
[+] 密文载荷长度 (0x118) : 1040 字节 (16字节对齐=True, 填充=11 B)
[+] 密文载荷香农熵        : 7.8300 bits/byte
```

### 4. 易失性内存取证的恢复前提

虽然样本调用 `CryptDestroyKey` 销毁了本地 RSA 私钥句柄，但在旧版 Windows（XP / 7 / Server 2003）中，底层堆释放并未立即覆写存放 RSA 素数 $p, q$ 的内存页。只要主机**未重启且进程内存未被覆写**，取证人员可结合公开模数 $N$（`00000000.pky`）从内存镜像中筛出整除 $N$ 的素数因子并重构 `00000000.dky`。这表明：**释放句柄不等于清零敏感内存，应急处置顺序直接决定取证成败。**

---

## 四、蓝队应急响应与系统防御加固

从高层安全框架视角看，该加密组件的核心行为对应两类父级战术：**Impact（数据加密与业务中断）**与 **Defense Evasion（借助合法系统 CryptoAPI 降低静态异常特征）**。面对非对称混合加密威胁，防御核心在于前置加固与规范处置：

| 阶段 | 核心风险 | 蓝队处置与加固原则 |
| :--- | :--- | :--- |
| **应急隔离取证** | 立即断电或重启会永久抹除 RAM 中的密钥残余与运行时证据 | **先断网隔离，切勿立即重启**；优先转储易失性内存并留存 `.pky` / `.eky` 与进程镜像 |
| **数据韧性建设** | 主私钥离线保存，无备份且无内存残余时难以事后恢复 | 严格落实 **3-2-1 不可变离线备份**，并定期验证备份恢复流程 |
| **系统网络加固** | 老旧共享协议（如 SMBv1）易引发内网横向扩散 | 及时打补丁、禁用 SMBv1、实施网络微隔离与最小权限策略 |

---

## 课后动手小练习

### 练习 1：理解三层密钥链的职责边界
样本已内置攻击者的 RSA-2048 主公钥，为什么还要在受害主机上生成本地 RSA-2048 密钥对（`00000000.pky` / `00000000.eky`），而非直接用主公钥封装每个文件的 AES 密钥？

<details><summary>点击查看参考答案与解析</summary>

若全部主机共用主公钥加密文件密钥，一旦主私钥泄露或下发给单台主机，所有受影响主机都能通用解密。引入单机本地密钥对后，每次仅需解开并返还单台主机的 `00000000.dky`，从而实现按主机隔离的密钥控制边界。

</details>

### 练习 2：静态区分 CryptoAPI 公钥与私钥 Blob
若在只读数据段中发现前 16 字节为 `07 02 00 00 00 A4 00 00 52 53 41 32 00 08 00 00`，请判断该密钥块类型、算法与模数位长。

<details><summary>点击查看参考答案与解析</summary>

首字节 `bType = 0x07` 且偏移 `+0x08` 处为 ASCII `"RSA2"`，对应 **`PRIVATEKEYBLOB`（RSA 私钥块）**；偏移 `+0x04` 按小端序为 `0x0000A400`（`CALG_RSA_KEYX`），偏移 `+0x0C` 为 `0x00000800`，表示 **2048 位** RSA 私钥。

</details>

### 练习 3：从容器头部核验分组对齐完整性
在 `.WNCRY` 格式中，若某文件的 `orig_size` 为 `4097` 字节，其后 AES-128-CBC 密文载荷的最小合法字节数应是多少？若实测载荷短于该值说明什么？

<details><summary>点击查看参考答案与解析</summary>

AES 分组固定为 16 字节，$4097 = 16 \times 256 + 1$，向上对齐后密文载荷至少为 **`4112` 字节**。若实测载荷不是 16 的整数倍或小于 `4112` 字节，表明加密过程被异常中断（如进程被安全软件终止或强制断电），取证时应标记为截断文件。

</details>

<!-- NEXT_STEP_NAV_START -->
---

> ⬅️ 上一课：[逆向分析 WannaCry（中）：深入 Ghidra 剖析与 OOAnalyzer…](./02-reversing-wannacry-part-2-diving-into-the-malware-with-ghi.md) ｜ 📖 [本课目录](./README.md) ｜ ➡️ 下一站：[返回阶段 5 方向总览](../../README.md)

> [!TIP]
> **🧭 🎉 恭喜完成【阶段 5.5 硬件/固件与 Ghidra 专题】全部课程！**
>
> - **返回阶段 5 方向总览**：[查看其他细分方向](../../README.md)
