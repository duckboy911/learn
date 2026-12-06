# HTTP 请求走私、帧边界一致性与协议降级防御（HTTP request smuggling）

> 📍 **当前位置**：[首页](../../README.md) › [🧭 通关向导](../../LEARNING-PATH.md) › [补充支线](../README.md) › [W.5 PortSwigger Web 安全实验室（32 专题）](./README.md) › 第 29 / 32 课

> | 项目 | 内容 |
> | :--- | :--- |
> | **所属阶段** | [补充支线：Web / JavaScript 逆向方向](../README.md) |
> | **所属课程** | [W.3 PortSwigger Web Security Academy（全 32 个官网专题）](./README.md)（第 28 / 32 课） |
> | **原课程直达** | [HTTP request smuggling — PortSwigger Web Security Academy](https://portswigger.net/web-security/request-smuggling) |
> | **时长 / 章节范围** | PortSwigger 官网专题（多跳代理连接复用、HTTP/1.1 `CL.TE` / `TE.CL` / `TE.TE` 帧边界分歧、HTTP/2 降级与客户端去同步、端到端 HTTP/2 纵深加固） |
> | **前置知识** | 完成 [27 Web cache deception](./27-web-cache-deception.md)，掌握 HTTP/1.1 报文结构（请求行、请求头、`\r\n\r\n` 与消息体）、TCP Keep-Alive 与反向代理原理 |
> | **资料溯源与严谨度标注** | 基于 PortSwigger Web Security Academy 官网 *HTTP request smuggling* 专题大纲与正文摘录，并对照 RFC 9112（HTTP/1.1）与 RFC 9113（HTTP/2）编写；本地 Python 内存级帧边界模拟与严格校验脚本已实测验证，全文采用 Web 架构师与蓝队防御视角，严禁对未授权目标执行测试 |

---

## 本节学习目标

学完本课，你将能够：

1. 从 TCP 连续字节流视角理解多跳反向代理下的**后端持久连接复用（Keep-Alive Connection Reuse）**机制，说明前后端边界判定分歧如何引发 **HTTP 去同步（HTTP Desync）**。
2. 熟练掌握 HTTP/1.1 的两种定界头——**`Content-Length`** 与 **`Transfer-Encoding: chunked`**，能逐字节核算长度与 `\r\n`（CRLF）偏移，透彻区分 **`CL.TE`、`TE.CL` 与 `TE.TE` 头混淆**三大分歧模型。
3. 理解原生 **HTTP/2 二进制帧**为何天生免疫文本定界歧义，以及 **HTTP/2 降级（Downgrading：`H2.CL`、`H2.TE` 与 CRLF 翻译注入）** 为何在现代云架构中重新引入高危风险。
4. 辨析单节点场景下的**浏览器客户端去同步（Client-Side Desync / `CL.0`）**，并掌握请求走私对边缘 ACL、内部可信头、跨用户响应队列与共享缓存的系统级危害。
5. 能在本地运行 RFC 9112 严格帧校验实验，并在 HAProxy / Nginx 与源站中落地“**端到端 HTTP/2 + 严格边缘规范化 + 畸形断连**”纵深防御架构。

---

## 核心英文术语对照表

| 英文术语 | 中文含义 | 本课核心理解 |
| :--- | :--- | :--- |
| **HTTP Request Smuggling** | HTTP 请求走私 | 利用多跳链路中前后端对请求结束边界的解析差异，使前段尾部字节被后端误判为下一条独立请求开头的协议缺陷 |
| **HTTP Desync** | HTTP 去同步 | 前后端在共享 TCP 字节流上的请求边界状态失去同步的总称，涵盖服务端去同步与客户端去同步 |
| **Keep-Alive Reuse** | 持久连接复用 | HTTP/1.1 在单条 TCP 连接上串行复用发送多条请求以降低握手开销；多用户共享后端连接是经典走私的前提 |
| **Message Framing** | 消息定界 / 帧边界划分 | 接收方从无边界的 TCP 字节流中精确切分每条 HTTP 报文起止位置的解析机制 |
| **`Content-Length` (CL)** | 内容长度头 | 以十进制字节数显式声明空行 `\r\n\r\n` 之后消息体精确长度的请求头 |
| **`Transfer-Encoding: chunked` (TE)** | 分块传输编码 | 以“十六进制块长度 + `\r\n` + 数据 + `\r\n`”流式传输消息体，并以 `0\r\n\r\n` 标志结束的定界机制 |
| **`CL.TE` / `TE.CL` / `TE.TE`** | 三类经典定界分歧 | 分别指“前端 CL / 后端 TE”“前端 TE / 后端 CL”及“两端支持 TE 但对混淆头容错策略不一致” |
| **Header Obfuscation** | 请求头混淆 | 通过异常空白、拼写变体、重复头或折行诱导某一方忽略 `Transfer-Encoding` 并回退至 `Content-Length` |
| **HTTP/2 Downgrading** | HTTP/2 协议降级 | 边缘入口对外使用 HTTP/2，回源时却将其翻译为 HTTP/1.1 文本报文的架构模式，易引入 `H2.CL` / `H2.TE` |
| **Request Tunnelling** | 请求隧道 | 即使后端不跨用户复用连接，在单条连接隧道内借协议降级注入触达内部路由或干扰边缘缓存的去同步形态 |
| **Client-Side Desync (CSD)** | 客户端去同步 | 单节点服务器对特定路径忽略请求体长度（`CL.0`）却保持 Keep-Alive，导致残留字节污染同一浏览器后续请求 |

---

## 一、多跳代理链、持久连接复用与帧边界去同步原理

### 1.1 后端持久连接复用与 TCP 字节流边界

现代 Web 架构普遍在浏览器与应用源站之间串联了 CDN、云负载均衡器（ALB）或 Nginx/HAProxy 反向代理。为避免高并发下频繁建立 TCP/TLS 连接，前置代理通常会与后端服务器维护**共享持久连接池（Upstream Keep-Alive Pool）**——来自不同用户（如用户 A 与用户 B）的请求被代理串行写入**同一条后端 TCP 连接**：

```mermaid
flowchart LR
    U1["用户 A 客户端"] -->|"公网连接 1"| FE["前置边缘代理 / CDN / 负载均衡器"]
    U2["用户 B 客户端"] -->|"公网连接 2"| FE
    FE -->|"共享的后端持久 TCP 连接 (Keep-Alive)"| BE["后端 Web 服务器 / 应用源站"]
    BE -->|"按自身解析边界切分并依次响应"| FE
```

TCP 传输层本身只传输**连续无边界字节流**。正常同步状态下，前后端对每条请求的结束字节位置达成一致；一旦某条请求存在定界歧义，**前置代理**认为请求 1 在字节 $P_1$ 结束并全量转发，而**后端服务器**提前在 $P_2$（$P_2 < P_1$）就截断了请求 1，那么 $P_2 \sim P_1$ 之间的残留字节就会滞留在后端 TCP 接收缓冲区，被自动拼接到下一名用户正常请求的头部之前：

```text
共享后端 TCP 字节流（去同步状态：前端按 P1 切分，后端提前在 P2 切分）
+-------------------------+-------------------+-------------------------+
|    后端认定的请求 1      |   缓冲区残留字节   |    用户 B 的正常请求     |
|    (0 .. P2 结束)       |    (P2 .. P1)     | GET /api/profile ...    |
+-------------------------+-------------------+-------------------------+
|<--------- 前端认为整段都是请求 1 (0 .. P1) -------->|
                          |<--- 后端将残留字节与用户 B 请求拼成新的“请求 2” --->|
```

这种利用前后端边界分裂、将尾部数据段夹带进下一条请求上下文的协议缺陷，即为 **HTTP 请求走私（HTTP Request Smuggling / HTTP Desync）**。

### 1.2 PortSwigger 研究演进脉络

1. **2005 年首次命名**：Linhart 与 Klein 等人首次披露 HTTP Request Smuggling 概念。
2. **2019 年重塑认知（*HTTP desync attacks: Request smuggling reborn*）**：PortSwigger 研究员 James Kettle 证明现代云代理链因解析器容错差异仍普遍存在 `CL.TE` / `TE.CL` / `TE.TE` 缺陷。
3. **2021 年协议降级危机（*HTTP/2: The sequel is always worse*）**：揭示“外网 HTTP/2 + 内网回源 HTTP/1.1”的降级架构反而衍生出 `H2.CL`、`H2.TE` 与 CRLF 翻译注入。
4. **2022 年单节点去同步（*Browser-powered desync attacks*）**：证明即便没有多用户共享反向代理，服务器忽略请求体长度（`CL.0`）也能让浏览器自身连接进入去同步状态。

> [!TIP]
> **逆向与协议抓包视角衔接**：调试本地多跳网关时，仅看应用框架的 `req.headers` 难以察觉 TCP 字节流切分差异。在 **Wireshark** 中对回环或内网网卡执行 `Follow -> TCP Stream`（切换到 `Raw` / `Hex Dump`）查看精确 `\r\n` 偏移，或在 Chrome DevTools `Network` 面板右键表头勾选 **`Connection ID`** 与 **`Protocol`**，可快速确认连接复用关系与实际协商协议（`http/1.1` 或 `h2`）。

---

## 二、HTTP/1.1 双重定界机制：CL.TE、TE.CL 与 TE.TE 深度剖析

### 2.1 `Content-Length` 与 `Transfer-Encoding: chunked` 字节结构

HTTP/1.1（**RFC 9112**）允许通过两种机制界定空行 `\r\n\r\n` 之后的消息体边界：

1. **`Content-Length`（定长模式）**：以十进制整数声明消息体总字节数。例如消息体 `msg=welcome` 占 11 字节，则头部写 `Content-Length: 11`。
2. **`Transfer-Encoding: chunked`（分块模式）**：当流式上传无法预知总长度时，每块由“十六进制长度 + `\r\n` + 数据块 + `\r\n`”构成，并以长度为 0 的终止块 **`0\r\n\r\n`**（共 5 字节）宣告结束：

```text
POST /api/note HTTP/1.1\r\n
Host: portal.example.test\r\n
Transfer-Encoding: chunked\r\n
\r\n
4\r\n            <-- 0x4 = 4 字节
msg=\r\n         <-- 第 1 块数据 "msg="（4B）+ 块尾 \r\n
7\r\n            <-- 0x7 = 7 字节
welcome\r\n      <-- 第 2 块数据 "welcome"（7B）+ 块尾 \r\n
0\r\n            <-- 终止块：长度为 0
\r\n             <-- 空 Trailer 结束行，整条请求结束
```

### 2.2 RFC 9112 §6.3 规范与三大分歧模型

**RFC 9112 §6.3** 规定：若请求同时携带 `Transfer-Encoding` 与 `Content-Length`，则 **`Transfer-Encoding` 优先级更高**；且鉴于此组合高度可疑，代理与服务端应直接返回 **`400 Bad Request` 并立即关闭连接**。但现实中的异构代理与老旧容器常因容错分歧演化出三类模型：

| 分歧类型 | 前置代理（Front-End）行为 | 后端服务器（Back-End）行为 | 产生根因 |
| :--- | :--- | :--- | :--- |
| **`CL.TE`** | 按 `Content-Length` 界定边界 | 按 `Transfer-Encoding: chunked` 界定边界 | 前端忽略或不支持 TE，后端按规范优先解析 TE |
| **`TE.CL`** | 按 `Transfer-Encoding: chunked` 界定边界 | 按 `Content-Length` 界定边界 | 前端优先解析 TE，后端不支持分块或仅读取 CL |
| **`TE.TE`** | 支持 TE，对混淆写法采取策略 A | 支持 TE，对混淆写法采取策略 B | 两端均支持 TE，但一端宽容识别混淆头、另一端忽略并回退至 CL |

### 2.3 `CL.TE` 与 `TE.CL` 逐字节错位过程

#### 1. `CL.TE` 无害教学示例

```http
POST /api/ping HTTP/1.1\r\n
Host: demo.internal\r\n
Content-Length: 53\r\n
Transfer-Encoding: chunked\r\n
\r\n
0\r\n
\r\n
GET /health-check HTTP/1.1\r\n
X-Merged-From-Next: 
```

逐字节核算空行后消息体：`0\r\n\r\n`（5B）+ `GET /health-check HTTP/1.1\r\n`（28B）+ `X-Merged-From-Next: `（20B）= **53 字节**。

```mermaid
flowchart TD
    S1["1. 歧义报文进入前置代理 (CL 优先)"] --> S2["2. 前端按 Content-Length=53 完整转发 53B 消息体"]
    S2 --> S3["3. 后端 (TE 优先) 读到 0 CRLF CRLF 即判定第 1 条请求结束"]
    S3 --> S4["4. 剩余 48B 前缀滞留在后端共享 TCP 接收缓冲区"]
    S4 --> S5["5. 下一用户的正常请求抵达并紧接在 48B 之后被错误合并"]
```

#### 2. `TE.CL` 无害教学示例

```http
POST /api/ping HTTP/1.1\r\n
Host: demo.internal\r\n
Content-Length: 4\r\n
Transfer-Encoding: chunked\r\n
\r\n
2a\r\n
GET /health-check HTTP/1.1\r\n
X-Note: demo\r\n
\r\n
0\r\n
\r\n
```

- **前置代理（TE 优先）**：先读十六进制块长 `2a`（十进制 **42 字节**，精确覆盖 `GET /health-check HTTP/1.1\r\n` 28B + `X-Note: demo\r\n` 14B = 42B），再跳过 RFC 9112 §7.1 强制要求且**不计入块长**的分块结束符 `\r\n`（2B），随后读到终止块 `0\r\n\r\n`，认定单条分块请求完全合规并整段转发。
- **后端服务器（CL 优先）**：忽略 TE，仅按 `Content-Length: 4` 读取开头的 `2a\r\n`（4 字节）便宣告请求 1 结束；随后的 `GET /health-check HTTP/1.1\r\nX-Note: demo\r\n` 连同紧跟的分块结束 `\r\n` 恰好构成一条完整请求头区块滞留在缓冲区中，被当作第 2 条独立请求解析（末尾剩余的 `0\r\n\r\n` 若未被前序夹带请求的 `Content-Length` 吸收，会滞留于连接并触发后续解析报错或断连）。

### 2.4 `TE.TE` 请求头混淆审计清单

即使前后端都支持 chunked，解析器对非规范写法的容错差异也会使 `TE.TE` 退化为 `CL.TE` 或 `TE.CL`。架构审计须严格禁止解析器对以下畸形写法“静默回退至 CL”：

```text
1. 非法编码变体：Transfer-Encoding: xchunked  /  Transfer-Encoding: chunked, identity
2. 冒号前空白（RFC 9112 §5.1 禁止）：Transfer-Encoding : chunked  /  Transfer-Encoding\t: chunked
3. 重复冲突声明：同时出现 Transfer-Encoding: chunked 与 Transfer-Encoding: cow
4. 废弃多行折行（obs-fold，RFC 9112 §5.2 禁止）：头值换行后以空格/制表符缩进续行
```

> [!WARNING]
> **两大高发踩坑与合规红线**：
> 1. **换行符字节陷阱**：HTTP/1.1 规范要求行尾必须为 2 字节 CRLF（`\r\n`）。脚本测试中误用单字节 `\n` 会导致 `Content-Length` 与 chunk 长度全部失准。
> 2. **严禁对生产环境执行自动化走私扫描**：请求走私会直接向多用户共享的后端 TCP 缓冲区注入残留字节，哪怕仅是“超时/差异探测包”也会污染真实在线用户请求并引发线上故障。所有协议一致性审计**必须严格限定在单人独占的本地或隔离预发环境**中进行！

---

## 三、进阶架构风险：HTTP/2 协议降级与浏览器客户端去同步

### 3.1 端到端 HTTP/2 vs. HTTP/2 降级（Downgrading）

**HTTP/2（RFC 9113）** 采用**二进制帧（Binary Framing）**设计：每个 `HEADERS` 与 `DATA` 帧头部都显式携带 24-bit 精确字节长度与 `END_STREAM` 标志。若从客户端到后端源站**全链路运行原生 HTTP/2**，帧边界在二进制层唯一确定，彻底消除文本定界歧义。

然而在生产云架构中，大量网关采用“**外网 HTTP/2，内网回源 HTTP/1.1**”的**协议降级（HTTP/2 Downgrading）**模式，反而重新打开了危险的翻译缝隙：

```mermaid
flowchart LR
    C["客户端 (HTTP/2 二进制帧)"] -->|"二进制 HEADERS + DATA 帧"| EDGE["边缘网关 (执行 H2 -> H1.1 降级翻译)"]
    EDGE -->|"翻译后的 HTTP/1.1 文本流 (共享 Keep-Alive)"| BE["后端源站 (HTTP/1.1 文本解析器)"]
    EDGE2["安全目标架构: 边缘网关"] -->|"端到端原生 HTTP/2 (禁用降级)"| BE2["支持 HTTP/2 的后端源站"]
```

HTTP/2 降级主要引发四类风险：
1. **`H2.CL` 长度失配**：降级网关未核验客户端在 HTTP/2 帧中声明的 `content-length` 是否等于实际 `DATA` 帧总字节数，原样透传给后端 HTTP/1.1 引发提前截断。
2. **`H2.TE` 违禁逐跳头透传**：RFC 9113 §8.2.2 明确禁止 HTTP/2 携带 `transfer-encoding`；若网关未拦截而将其翻译为 HTTP/1.1 文本头，后端即会按 chunked 误切。
3. **翻译层 CRLF 注入**：HTTP/2 二进制头值语法上可承载原始 `\r\n`；若降级序列化器未清洗控制字符就直接拼接文本行，会在后端 HTTP/1.1 报文中注入额外头甚至完整请求行。
4. **请求隧道（Request Tunnelling）**：即便禁用多用户连接复用，降级注入仍可能在单条隧道内触发非预期内部路由访问或错位污染边缘缓存。

### 3.2 浏览器客户端去同步（Client-Side Desync / `CL.0`）与危害面总览

即使脱离反向代理，当单台 Web 服务器对某些静态文件或重定向端点直接忽略 `POST` 请求的 `Content-Length`（按 `0` 字节处理，即 **`CL.0`**）且**未排空请求体、未关闭 Keep-Alive 连接**时，残留消息体就会留在同一浏览器连接的缓冲区中，污染该浏览器随后的正常请求（Client-Side Desync, CSD）；超时响应后不断连（Pause-based Desync）同理。

从 Web 架构防御视角看，请求走私属于**严重（Critical）级架构缺陷**，主要破坏四道安全边界：
- **绕过边缘 ACL 与 WAF**：边缘按前段路径放行，后端执行残留字节拼接出的受限路径；
- **边缘可信内部头暴露**：前置代理注入的 `X-Forwarded-For` 或内网身份头在错位合并后可能落入后端参数并被回显；
- **跨用户响应队列错配（Response Queue Poisoning）**：前后端请求/响应计数脱节，导致用户收到他人响应；
- **放大共享缓存污染**：结合上一课缓存机制，使错误路由响应写入公共缓存键。

> [!TIP]
> **架构排障与逆向核查视角**：不要仅凭浏览器 DevTools 看到 `h2` 就以为系统安全！务必同步验证两端：公网侧执行 `curl -I --http2 -v https://staging.example.test/` 确认 ALPN 协商为 `h2`；内网回源侧核查 Nginx `proxy_http_version`（默认仅 HTTP/1.0）、HAProxy `proto h2` 或云 ALB Target Group 的 `Protocol Version`（默认常为 HTTP/1.1），确认无隐式降级。

---

## 四、本地防御性实验：帧边界解析分歧模拟与 RFC 9112 严格校验器

下面这段纯 Python 标准库脚本 `http_framing_audit.py` 完全在内存中运行（零网络交互）：
- **实验一**：演示前置代理按 `CL` 转发、后端按 `TE` 截断时，残留 48 字节如何污染随后到达的 Alice 正常请求；
- **实验二**：实现遵循 RFC 9112 §5 & §6.3 的防御校验器 `validate_http1_framing`，对 7 组典型合规与畸形报文执行自动化审计。

### 4.1 完整可运行本地教学脚本（`http_framing_audit.py`）

```python
#!/usr/bin/env python3
"""本地教学实验：HTTP/1.1 帧边界解析分歧模拟与 RFC 9112 严格校验器（纯内存无网络）"""
import re
from typing import List, Tuple


def split_head(stream: bytes) -> Tuple[str, List[Tuple[str, str]], bytes, int]:
    """按 \\r\\n\\r\\n 拆分请求头与后续字节流。"""
    idx = stream.find(b"\r\n\r\n")
    if idx == -1:
        raise ValueError("缺少请求头结束符")
    lines = stream[:idx].decode("latin-1").split("\r\n")
    headers = [tuple(line.split(":", 1)) for line in lines[1:]]  # type: ignore
    return lines[0], headers, stream[idx + 4:], idx + 4


def parse_by_cl(stream: bytes) -> Tuple[str, List[Tuple[str, str]], int]:
    """模拟按 Content-Length 划分请求体边界的前置代理。"""
    req_line, headers, _, head_len = split_head(stream)
    cl = next((int(v.strip()) for k, v in headers if k.strip().lower() == "content-length"), 0)
    return req_line, headers, head_len + cl


def parse_by_te(stream: bytes) -> Tuple[str, int]:
    """模拟按 Transfer-Encoding: chunked 解析至终止块 0\\r\\n\\r\\n 的后端。"""
    req_line, _, rest, head_len = split_head(stream)
    pos = 0
    while True:
        end = rest.find(b"\r\n", pos)
        size = int(rest[pos:end].decode("ascii").split(";")[0].strip(), 16)
        pos = end + 2
        if size == 0:
            return req_line, head_len + pos + 2  # 跳过终止空行 \r\n
        pos += size + 2  # 跳过数据块与块尾 \r\n


def demo_cl_te_desync() -> None:
    """演示：前置代理按 CL 转发、后端按 TE 截断时，残留字节如何污染下一条正常请求。"""
    print("=== [实验一] 内存模拟：CL.TE 前后端帧边界解析分歧 ===")
    leftover = b"GET /health-check HTTP/1.1\r\nX-Merged-From-Next: "
    body = b"0\r\n\r\n" + leftover  # 5 + 48 = 53 字节
    req1 = (
        b"POST /api/ping HTTP/1.1\r\nHost: demo.internal\r\n"
        + f"Content-Length: {len(body)}\r\nTransfer-Encoding: chunked\r\n\r\n".encode()
        + body
    )
    req_alice = b"GET /api/profile HTTP/1.1\r\nHost: demo.internal\r\nX-User: alice\r\n\r\n"

    fe_line, _, fe_len = parse_by_cl(req1)
    print(f"[前端 FE-CL] 第 1 条: {fe_line} | 转发字节数: {fe_len} (含 {len(body)}B 消息体)")

    tcp_buf = req1[:fe_len] + req_alice  # 共享后端 Keep-Alive TCP 接收缓冲区
    be_line, be_len = parse_by_te(tcp_buf)
    print(f"[后端 BE-TE] 第 1 条: {be_line} | 仅消费: {be_len}B (遇 0\\r\\n\\r\\n 提前截断)")

    be_line2, be_hdrs2, _ = parse_by_cl(tcp_buf[be_len:])
    print(f"[后端 BE]    第 2 条错位拼接 -> 请求行: {be_line2!r}")
    for k, v in be_hdrs2:
        print(f"             请求头: {k}: {v.strip()}")


TOKEN_RE = re.compile(r"^[!#$%&'*+\-.^_`|~0-9A-Za-z]+$")
DIGITS_RE = re.compile(r"^[0-9]+$")


def validate_http1_framing(headers: List[Tuple[str, str]]) -> Tuple[bool, str]:
    """RFC 9112 严格帧边界校验器：消除 CL/TE 并存、重复 CL、空白混淆与 CRLF 注入。"""
    cl_vals, te_vals = [], []
    for name, val in headers:
        if name != name.strip() or not TOKEN_RE.match(name):
            return False, f"400 - 非法头名/冒号前空白: {name!r}"
        if any(c in val for c in ("\r", "\n", "\x00")):
            return False, f"400 - 头值含非法控制字符(CR/LF/NUL): {name}"
        low, clean = name.lower(), val.strip()
        if low == "content-length":
            if not DIGITS_RE.match(clean):
                return False, f"400 - 非法 Content-Length: {clean!r}"
            cl_vals.append(clean)
        elif low == "transfer-encoding":
            te_vals.append(clean.lower())
    if cl_vals and te_vals:
        return False, "400 - 严禁同时携带 Content-Length 与 Transfer-Encoding"
    if len(cl_vals) > 1:
        return False, f"400 - 禁止重复 Content-Length: {cl_vals}"
    if te_vals:
        tokens = [t.strip() for v in te_vals for t in v.split(",") if t.strip()]
        if tokens != ["chunked"]:
            return False, f"400 - 非标准/混淆 Transfer-Encoding: {tokens}"
    return True, "200 OK - 帧边界定义唯一且合规"


def demo_validator() -> None:
    print("\n=== [实验二] RFC 9112 严格帧边界校验器测试矩阵 ===")
    cases = [
        ("正常定长请求 (CL)", [("Host", " api.test"), ("Content-Length", " 16")]),
        ("正常分块请求 (TE)", [("Host", " api.test"), ("Transfer-Encoding", " chunked")]),
        ("CL + TE 并存歧义", [("Host", " api.test"), ("Content-Length", " 6"), ("Transfer-Encoding", " chunked")]),
        ("TE 冒号前空白混淆", [("Host", " api.test"), ("Transfer-Encoding ", " chunked")]),
        ("TE 伪造扩展值混淆", [("Host", " api.test"), ("Transfer-Encoding", " xchunked")]),
        ("重复冲突 CL 头", [("Host", " api.test"), ("Content-Length", " 10"), ("Content-Length", " 25")]),
        ("H2 降级头夹带 CRLF", [("Host", " api.test"), ("X-Trace", " ok\r\nTransfer-Encoding: chunked")]),
    ]
    for title, hdrs in cases:
        ok, msg = validate_http1_framing(hdrs)
        print(f"[{'PASS  ' if ok else 'REJECT'}] {title:<18} => {msg}")


if __name__ == "__main__":
    demo_cl_te_desync()
    demo_validator()
```

### 4.2 本地实测运行输出

执行 `python3 http_framing_audit.py` 输出如下：

```text
=== [实验一] 内存模拟：CL.TE 前后端帧边界解析分歧 ===
[前端 FE-CL] 第 1 条: POST /api/ping HTTP/1.1 | 转发字节数: 149 (含 53B 消息体)
[后端 BE-TE] 第 1 条: POST /api/ping HTTP/1.1 | 仅消费: 101B (遇 0\r\n\r\n 提前截断)
[后端 BE]    第 2 条错位拼接 -> 请求行: 'GET /health-check HTTP/1.1'
             请求头: X-Merged-From-Next: GET /api/profile HTTP/1.1
             请求头: Host: demo.internal
             请求头: X-User: alice

=== [实验二] RFC 9112 严格帧边界校验器测试矩阵 ===
[PASS  ] 正常定长请求 (CL)        => 200 OK - 帧边界定义唯一且合规
[PASS  ] 正常分块请求 (TE)        => 200 OK - 帧边界定义唯一且合规
[REJECT] CL + TE 并存歧义       => 400 - 严禁同时携带 Content-Length 与 Transfer-Encoding
[REJECT] TE 冒号前空白混淆         => 400 - 非法头名/冒号前空白: 'Transfer-Encoding '
[REJECT] TE 伪造扩展值混淆         => 400 - 非标准/混淆 Transfer-Encoding: ['xchunked']
[REJECT] 重复冲突 CL 头          => 400 - 禁止重复 Content-Length: ['10', '25']
[REJECT] H2 降级头夹带 CRLF      => 400 - 头值含非法控制字符(CR/LF/NUL): X-Trace
```

可以看到，用户 Alice 的合法请求行 `GET /api/profile HTTP/1.1` 被直接吞进残留头 `X-Merged-From-Next` 的取值中，后端实际执行的请求行变成了 `GET /health-check HTTP/1.1` 且继承了 `X-User: alice`——这正是字节流去同步的本质；而在实验二中，严格 RFC 9112 校验器在边缘就将全部 5 类歧义与注入形态一次性阻断。

---

## 五、Web 架构师纵深防御与生产环境加固清单

### 防线一：全链路端到端启用 HTTP/2（治本方案）

- 将边缘节点（CDN / ALB / 网关）与后端上游集群**全部升级至原生 HTTP/2**（例如 HAProxy `proto h2`、Envoy `http2_protocol_options`、AWS ALB Target Group 选择 `HTTP2`），彻底消除 H2->H1.1 降级翻译层。

### 防线二：边缘反向代理严格规范化配置示例

若遗留后端暂时必须运行 HTTP/1.1，边缘代理必须**严格解析、拦截歧义并重新序列化**，绝不可盲目透传原始字节：

```haproxy
# HAProxy 2.4+ 严格 HTX 解析与端到端 HTTP/2 配置示例
defaults
    mode http
    # 默认拒绝畸形 HTTP 请求（严禁开启 option accept-invalid-http-request）
    timeout http-request 10s
    timeout client 30s
    timeout server 30s

frontend https_in
    bind *:443 ssl crt /etc/haproxy/certs/site.pem alpn h2,http/1.1
    # 显式拦截 CL 与 TE 并存或重复 CL 的歧义请求
    acl has_cl req.hdr_cnt(Content-Length) gt 0
    acl has_te req.hdr_cnt(Transfer-Encoding) gt 0
    http-request deny deny_status 400 if has_cl has_te
    http-request deny deny_status 400 if { req.hdr_cnt(Content-Length) gt 1 }
    default_backend app_h2_pool

backend app_h2_pool
    # 推荐：回源同样启用原生 HTTP/2（proto h2），杜绝协议降级
    server app01 10.0.2.15:8443 ssl verify required ca-file /etc/haproxy/ca.pem proto h2 check
```

对于回源仅支持 HTTP/1.1 的高敏遗留服务，可在 Nginx 中显式关闭跨用户上游连接复用并固定可信头：

```nginx
http {
    ignore_invalid_headers on;   # 默认开启：静默忽略并丢弃含非法字符的请求头，防止畸形头名透传至后端
    underscores_in_headers off;  # 禁用下划线头名歧义

    server {
        listen 443 ssl;
        http2 on;
        server_name portal.example.test;

        location / {
            proxy_http_version 1.1;
            # 高敏遗留接口禁用上游长连接复用，切断跨用户共享缓冲区前提
            proxy_set_header Connection "close";
            proxy_set_header Host $server_name;
            proxy_pass http://10.0.2.20:8080;
        }
    }
}
```

### 防线三：HTTP/2 降级“四不原则”与单节点 `CL.0` 加固

1. **禁止透传违禁逐跳头**：HTTP/2 中出现 `transfer-encoding`、`connection`、`keep-alive`、`upgrade` 时，边缘直接返回 `400` / `PROTOCOL_ERROR`。
2. **重算并校验 `content-length`**：核对客户端声明值与实际 `DATA` 帧总字节数是否一致，不一致即拒绝；向下游序列化时使用网关实测字节数。
3. **清洗翻译期控制字符**：拒绝任何在 HTTP/2 头名、头值或伪头部中含 `\r`、`\n`、`\x00` 的请求。
4. **报错断连与杜绝 `CL.0`**：触发 `400` 定界错误时响应 `Connection: close` 并立即关闭 TCP 套接字；静态文件/重定向路由收到非零 `Content-Length` 时，**必须完整排空请求体或直接断开连接**，绝不携带未读完的字节复用 Keep-Alive！

> [!WARNING]
> **常见防御误区**：
> - **仅靠 WAF 正则拦截 `Transfer-Encoding`**：正则极难穷举大小写、空白、折行与 HTTP/2 二进制帧变体，且多引入一层不一致解析器反而扩大攻击面；必须依赖协议栈原生严格校验与端到端 HTTP/2。
> - **误以为禁用后端连接复用就万无一失**：关闭上游 Keep-Alive 虽能阻断跨用户污染，但无法消除单连接内的**请求隧道（Request Tunnelling）**与**浏览器客户端去同步（CSD）**，须与严格帧校验配合落地。

---

## 课后动手小练习

### 练习 1：手工字节定界审计——判断分歧类型与分块合法性

本地隔离靶场抓包中捕获如下请求（`\r\n` 为显式两字节换行符）：

```text
POST /api/check HTTP/1.1\r\n
Host: lab.example.test\r\n
Content-Length: 4\r\n
Transfer-Encoding: chunked\r\n
\r\n
1a\r\n
GET /internal/ping HTTP/1.1\r\n
\r\n
0\r\n
\r\n
```

1. 若前置代理转发了整段报文（至末尾 `0\r\n\r\n`），而后端只读取了空行后 4 字节 `1a\r\n` 即结束请求 1，该链路属于 `CL.TE` 还是 `TE.CL`？
2. 核算 `1a`（十六进制）对应的字节数，判断它与 `GET /internal/ping HTTP/1.1\r\n` 的真实长度是否一致？规范分块解析器会如何处理？

<details>
<summary>点击查看参考答案与解析</summary>

1. **属于 `TE.CL` 分歧模型**：前置代理按 `Transfer-Encoding: chunked` 解析到终止块 `0\r\n\r\n`，而后端忽略 TE、仅按 `Content-Length: 4` 读取了 `1a\r\n`（4 字节）。
2. **字节核算与解析结果**：
   - 十六进制 `0x1a` = 十进制 **`26` 字节**。
   - `GET /internal/ping HTTP/1.1` 共 **27 字节**（`GET`=3 + 空格=1 + `/internal/ping`=14 + 空格=1 + `HTTP/1.1`=8），加上行尾 `\r\n` 则为 **29 字节**（`0x1d`）。
   - 因此规范的分块解析器读满 26 字节后，期望立刻读到块尾 `\r\n`，实际读到的却是字符 `'1'`，会立刻判定分块语法错误并返回 `400 Bad Request`。

</details>

### 练习 2：云网关架构评审——识别三处隐蔽去同步缺陷

某支付网关评审方案包含以下三条设计：
- **设计 A**：公网入口 ALB 开启 HTTP/2，ALB 到后端 Tomcat 集群维持 HTTP/1.1 Keep-Alive 长连接池；
- **设计 B**：边缘代理遇到 `Transfer-Encoding : chunked`（冒号前带空格）时忽略该头并回退按 `Content-Length` 转发；
- **设计 C**：静态目录 `/static/` 中间件直接返回静态文件，不读取客户端 `POST` 请求体，且保持 HTTP/1.1 Keep-Alive 复用。

请分别指出三项设计潜藏的去同步风险及整改措施。

<details>
<summary>点击查看参考答案与解析</summary>

- **设计 A（HTTP/2 降级风险）**：前端 H2 与后端 H1.1 共享长连接之间存在协议翻译边界，易引发 `H2.CL`、`H2.TE` 或 CRLF 注入。**整改**：将 ALB Target Group 与 Tomcat 9/10+ 同步升级为**端到端原生 HTTP/2**。
- **设计 B（`TE.TE` 混淆退化为 `CL.TE` 风险）**：RFC 9112 §5.1 严禁冒号前空白；前端宽容回退 CL，若后端清理空白后识别为 TE，前后端立刻分裂。**整改**：对任何冒号前空白或 `CL+TE` 并存报文一律返回 `400 Bad Request` 并立即断连。
- **设计 C（客户端去同步 / `CL.0` 风险）**：忽略 `POST` 消息体又维持 Keep-Alive，未读完的字节会留在 TCP 缓冲区污染同一浏览器后续请求。**整改**：静态端点拒绝非 `GET`/`HEAD`（返回 `405`），且凡存在非零请求体时必须**完整排空请求体**或发送 **`Connection: close`** 关闭连接。

</details>

### 练习 3：扩展 RFC 9112 严格校验器

结合第四节代码回答：
1. 应在哪个解析阶段拦截已废弃的多行折行头（`obs-fold`）？请写出关键判断逻辑。
2. 在构建 HTTP/2 降级预检过滤器时，除 `transfer-encoding` 外还必须拦截哪些 RFC 9113 §8.2.2 违禁逐跳头？

<details>
<summary>点击查看参考答案与解析</summary>

**1. 在 `split_head()` 逐行拆解原始请求头阶段**立即拦截以空格或制表符开头的折行：

```python
for line in lines[1:]:
    if line.startswith((" ", "\t")):
        raise ValueError("400 Bad Request - 拒绝废弃的 obs-fold 多行折行头")
```

**2. RFC 9113 §8.2.2 违禁连接级逐跳头清单**：除 `transfer-encoding` 外，还必须拒绝 `connection`、`keep-alive`、`proxy-connection`、`upgrade`；对于 `te` 头，规范仅允许 `te: trailers`，若出现 `te: chunked` 等其他值也应一律以 `400` / `PROTOCOL_ERROR` 拒绝。

</details>

<!-- NEXT_STEP_NAV_START -->
---

> ⬅️ 上一课：[Web 缓存欺骗的协议机理、路径解析分歧与缓存安全防御](./27-web-cache-deception.md) ｜ 📖 [本课目录](./README.md) ｜ ➡️ 下一课：[Web 竞态条件、状态机子状态与并发事务防御](./29-race-conditions.md)
