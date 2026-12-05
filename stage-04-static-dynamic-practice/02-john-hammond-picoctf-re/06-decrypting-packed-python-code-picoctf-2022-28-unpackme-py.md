# 解密加壳 Python 脚本与动态执行机制分析（Decrypting Packed Python Code — PicoCTF 2022 #28 'unpackme.py'）

> 📍 **当前位置**：[首页](../../README.md) › [🧭 通关向导](../../LEARNING-PATH.md) › [阶段 4](../README.md) › [4.2 CTF 逆向实战入门（PicoCTF RE）](./README.md) › 第 6 / 10 课

> | 项目 | 内容 |
> | :--- | :--- |
> | **所属阶段** | [阶段 4：系统化静态/动态分析 + Windows PE/x64dbg 过渡 + 刷题通关](../README.md) |
> | **所属课程** | [4.2 John Hammond — PicoCTF 2022 Reverse Engineering](./README.md)（第 6 / 10 课） |
> | **原视频 / 课程直达链接** | [Decrypting Packed Python Code (PicoCTF 2022 #28 'unpackme.py')](https://www.youtube.com/watch?v=dMAVHIt6ITw&list=PL1H1sBF1VAKUp9mElvX079qK3UNI2b3ek&index=6) |
> | **时长 / 章节范围** | 6:08（PicoCTF 2022 Reverse Engineering 系列第 6 集） |
> | **前置知识** | Python 基础语法、Base64 编码概念（第 5 课）、对称加密与哈希摘要基础、Linux `venv` 基础 |
> | **资料溯源与严谨度标注** | 基于本集原视频元数据与对应核心逆向技术原理编写，原样本逐帧细节与偏移请对照原视频；本文以抽象模型剖析 Python 脚本自解密包装机制与安全审计原则，不捏造原题密文或密钥 |

## 本节学习目标

1. **识别脚本级“加壳”的核心结构**：理解“内嵌密文负载 + 外层解密桩 + `exec()` 执行汇聚点”的包装模式。
2. **掌握 `Fernet` 认证对称加密与密钥派生概念**：了解 Fernet 对 32 字节 URL-safe Base64 密钥的格式约束及哈希派生方式。
3. **建立“截断执行、被动检视”的安全分析原则**：明确为何不能直接运行未知加壳脚本，掌握在隔离环境审查解密产物的思维。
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

## 二、`Fernet` 对称加密与包装器结构剖析

Python 包装器常选用 `cryptography.fernet.Fernet`：它底层结合 AES 对称加密与 HMAC 认证，密钥不匹配时会抛出 `InvalidToken`，且严格要求传入 **32 字节原始密钥经 URL-safe Base64 编码的 44 字节密钥**。脚本通常借助 `hashlib` 与 `base64.urlsafe_b64encode` 将简短种子标准化为合法密钥。

以下抽象模型演示典型自解密加载桩结构（敏感密文与种子统一采用占位符）：

```python
# packed_loader_pattern.py：Python 自解密包装器结构教学模型
import base64
import hashlib
from cryptography.fernet import Fernet

# 1. 内嵌加密负载（实际样本中为密文字节串）
ENCRYPTED_PAYLOAD = b"<encrypted_payload_placeholder>"

def derive_fernet_key(seed_text: str) -> bytes:
    """将种子派生为符合 Fernet 规范的 32 字节 URL-safe Base64 密钥。"""
    digest = hashlib.sha256(seed_text.encode("utf-8")).digest()
    return base64.urlsafe_b64encode(digest)

def run_packed_loader() -> None:
    """演示外层加载桩的典型控制流（重点关注末尾执行汇聚点）。"""
    key_seed = "<conceptual_placeholder>"
    key = derive_fernet_key(key_seed)

    # 利用内置解密器将密文还原为内层源码文本
    decrypted_source = Fernet(key).decrypt(ENCRYPTED_PAYLOAD).decode("utf-8")

    # 高危执行汇聚点：安全审计时应在隔离环境中截断此处并改为被动文本检视
    exec(decrypted_source)
```

**核心机理结论**：只要脚本被设计为可在客户端独立自解密运行，密文负载、解密算法与密钥派生路径就必须同时存在于本地。分析者在静态确认外层桩无副作用后，只需在隔离环境中截断 `exec()` 执行汇聚点并只读检视 `decrypted_source`，即可在不执行内层代码的情况下完整审阅其真实逻辑。

## 三、隔离环境管理与 `eval` / `exec` 对比

审查依赖 `cryptography` 等第三方库的样本时，应在隔离虚拟机与独立 `venv` 中操作，并在完成后及时清理：

```bash
# 创建独立虚拟环境并安装必需依赖
python3 -m venv /tmp/re_venv && source /tmp/re_venv/bin/activate
pip install cryptography

# 审计结束后退出并清理临时环境
deactivate && rm -rf /tmp/re_venv
```

| 内置函数 | 执行范围 | 返回值 | 逆向与审计特征 |
| :--- | :--- | :--- | :--- |
| **`eval(expr)`** | 仅单个 Python 表达式 | 表达式求值结果 | 常用于动态还原字符串或轻量算术公式 |
| **`exec(code)`** | 完整多行代码块（含导入与定义） | 恒返回 `None` | 加壳脚本与多阶段加载器最常见的执行汇聚点 |

被动检视截断后的抽象输出示意：

```text
[Audit Notice] Execution sink bypassed; displaying decrypted source preview:
<restored_python_source_code_structure>
```

> [!TIP]
> **逆向视角衔接**：第 7 课（`bloat.py`）聚焦纯冗余混淆的 Python 脚本；真实样本常将“外层加密加壳 + 内层代码混淆”叠加，先完成外层解包再开展去混淆是标准分层分析策略。

## 四、蓝队防御视角与动态执行治理

从安全工程视角，本课对应两类高层安全风险：

1. **不可信动态代码执行风险**：在生产代码中对外部或复杂数据调用 `exec()`/`eval()`，会直接引入任意代码执行隐患并削弱静态安全审计能力。
2. **客户端自解密的伪机密性**：将对称密钥派生逻辑与密文一并下发给用户端，本质上属于以隐蔽代替安全，无法保护商业算法或敏感凭据。

**防御实践要点**：在工程代码中禁止使用 `exec()`/`eval()` 解析外部数据，改用显式分发映射或结构化配置（JSON）；将真正的密钥与核心校验迁移至受控服务端；分析来源不明的加壳脚本时始终坚持先静态审阅、再断网沙箱隔离的最小权限原则。

> [!WARNING]
> **常见坑点与避坑指南**：不要误以为把末尾的 `exec()` 替换为 `print()` 就绝对安全——恶意样本可能在顶层 `import` 钩子或解密前的辅助函数中隐藏文件修改或外联行为。任何运行前都必须先完整通读外层源码，并在无特权隔离沙箱中操作。

## 课后动手小练习

### 练习 1：客户端自解密包装为何无法保密

将核心 Python 脚本以 `Fernet` 加密并把密钥派生逻辑一同写入启动器，能否有效保护源码不被逆向？请说明核心原因。

<details><summary>点击查看参考答案与解析</summary>

不能。对称加密的机密性依赖密钥保密，当密钥派生逻辑与密文同时交付客户端后，分析者无需破解密码算法，只需沿外层解密桩在执行汇聚点前截获解密输出即可还原明文源码。

</details>

### 练习 2：审阅加壳脚本为何要截断 `exec()`

审计未知加壳 Python 脚本时，为何应先静态通读外层代码并阻断 `exec()` 改为被动检视，而非直接运行脚本？

<details><summary>点击查看参考答案与解析</summary>

`exec()` 会在当前进程权限下直接执行任意多行代码，盲目运行可能引发数据破坏或凭据泄露等副作用。先静态确认外层无害再在隔离环境截断执行汇聚点，可在不触发内层行为的前提下安全审阅源码逻辑。

</details>

### 练习 3：脚本加壳与原生二进制加壳的共性

Python 自解密包装（`decrypt -> exec`）与原生 UPX 二进制加壳在逆向脱壳的核心方法论上有何共通之处？

<details><summary>点击查看参考答案与解析</summary>

两者分别在解释器字符串层与进程内存机器码层还原真实代码，但在脱壳方法论上完全相通：均依托程序自带的还原逻辑，在负载刚解密/解压完成且尚未移交控制流的边界捕获原始代码。

</details>

<!-- NEXT_STEP_NAV_START -->
---

> ⬅️ 上一课：[Java 源码静态阅读与 Base64 编码原理](./05-java-code-and-base64-encoding-picoctf-2022-21-safe-opener.md) ｜ 📖 [本课目录](./README.md) ｜ ➡️ 下一课：[Python 代码反混淆与自动化还原实战：拆解字符表拼接、死代码膨胀与字节码观测](./07-deobfuscating-python-code-picoctf-2022-30-bloat-py.md)
