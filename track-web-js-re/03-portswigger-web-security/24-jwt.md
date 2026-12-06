# JSON Web Token 机制、签名校验缺陷与安全加固（JWT attacks）

> 📍 **当前位置**：[首页](../../README.md) › [🧭 通关向导](../../LEARNING-PATH.md) › [补充支线](../README.md) › [W.5 PortSwigger Web 安全实验室（32 专题）](./README.md) › 第 9 / 32 课

> | 项目 | 内容 |
> | :--- | :--- |
> | **所属阶段** | [补充支线：Web / JavaScript 逆向方向](../README.md) |
> | **所属课程** | [W.3 PortSwigger Web Security Academy（全 32 个官网专题）](./README.md)（第 24 / 32 课） |
> | **原课程直达** | [JWT attacks — PortSwigger Web Security Academy](https://portswigger.net/web-security/jwt) |
> | **时长 / 章节范围** | PortSwigger 官网专题（涵盖 JWT 三段格式与签名原理、JWT/JWS/JWE 辨析、Burp Suite 与浏览器端 JWT 观测分析、签名校验缺陷、Header 参数 `jwk`/`jku`/`kid` 注入、算法混淆机理及工程级防御规范） |
> | **前置知识** | 完成 [23 OAuth 2.0 authentication vulnerabilities](./23-oauth.md)，熟悉 Base64/Base64URL 编解码、JSON 数据结构、对称加密哈希消息认证码（HMAC）与非对称数字签名（RSA/ECDSA）基本概念 |
> | **资料溯源与严谨度标注** | 基于 PortSwigger Web Security Academy 官网 JWT attacks 专题正文与大纲编写；文内浏览器端 Base64URL 解码函数、官网示例令牌拆解及安全/脆弱验签对照代码均在本地 Node.js 与 Python 环境中实测复现，严格采用协议原理剖析与蓝队防御视角，严禁对未授权目标执行任何测试 |

---

## 本节学习目标

学完本课，你将能够：

1. 彻底理解 **JSON Web Token (JWT)** 的三段式结构（`Header.Payload.Signature`）与 **Base64URL** 编码规则，准确辨析 **JWT、JWS 与 JWE** 三者之间的包含与分工关系，牢记“默认 JWT 是明文签名而非加密”。
2. 熟练使用 **Chrome DevTools**（`Network`、`Application` 与控制台解码函数）和 **Burp Suite（含 JWT Editor 扩展）** 识别与审视前后端交互中的 JWT 令牌及声明字段（Claims）。
3. 深入掌握 JWT **签名校验失效**的三类核心成因：完全跳过验签（误用 `decode()` 代替 `verify()`）、错误放行 `alg: "none"` 空签名，以及对称算法（如 `HS256`）使用弱密钥带来的离线字典核验风险。
4. 透彻理解 JWT **Header 参数注入**（`jwk` 自签公钥嵌入、`jku` 外部公钥集 URL、`kid` 密钥标识路径遍历/注入）以及 **算法混淆（Algorithm Confusion：`RS256` 降级为 `HS256`）**的底层触发机理。
5. 亲手在本地编写并运行一套**生产级安全 JWT 校验器**，掌握算法白名单硬编码、服务端可信密钥映射、恒定时间验签与标准声明（`exp`/`iss`/`aud`）全量校验的工程落地规范。

---

## 核心英文术语对照表

| 英文术语 | 中文含义 | 本课核心理解 |
| :--- | :--- | :--- |
| **JSON Web Token (JWT)** | JSON 网络令牌 | 在分布式系统间以紧凑、自包含方式传递经密码学保护的 JSON 声明（Claims）的开放标准（RFC 7519） |
| **JWS (JSON Web Signature)** | JSON 网络签名 | JWT 最常见的具体实现形态：Header 与 Payload 明文 Base64URL 编码，仅通过数字签名或 MAC 保证防篡改 |
| **JWE (JSON Web Encryption)** | JSON 网络加密 | 对载荷内容本身执行加密以提供机密性（Confidentiality）的 JWT 形态，防止客户端或中间人读取载荷明文 |
| **Base64URL** | URL 安全 Base64 编码 | 标准 Base64 的变体：将 `+` 替换为 `-`、`/` 替换为 `_`，并省略末尾填充符 `=`，以便安全放入 HTTP 头或 URL |
| **Claim** | 声明（载荷字段） | Payload JSON 对象中的键值对，用于描述用户身份与令牌元数据（如标准声明 `iss`、`sub`、`aud`、`exp`、`iat`） |
| **JOSE Header** | 令牌头部元数据 | JWT 第一段 JSON，声明签名算法（`alg`）、令牌类型（`typ`）及密钥定位线索（如 `kid`、`jwk`、`jku`） |
| **HMAC (`HS256`)** | 密钥哈希消息认证码 | 对称签名算法：签发端与验签端共享同一把保密密钥（Secret Key），适合单体或可信内网服务 |
| **RSA Signature (`RS256`)** | RSA 非对称数字签名 | 非对称签名算法：授权中心用私钥签发令牌，下游各业务服务只需持有公开的公钥即可独立验签 |
| **`alg: none`** | 无签名算法标识 | JWT 规范早期为特殊内部场景定义的“不签名”标识；若生产环境未显式禁用，攻击者可构造空签名伪造任意身份 |
| **JWK / JWKS** | JSON 公钥 / 公钥集合格式 | 以标准化 JSON 对象表示公钥参数（JWK）及其数组集合（JWKS，常发布在 `/.well-known/jwks.json`） |
| **`kid` (Key ID)** | 密钥标识符 | Header 中用于指示“应选用哪一把密钥来验签”的字符串索引，常用于密钥平滑轮换；若直接拼入文件路径或 SQL 会引发注入 |
| **Algorithm Confusion** | 算法混淆漏洞 | 服务端本应使用非对称 `RS256` 公钥验签，却盲信 Header 改为 `HS256`，导致将公开的 RSA 公钥误当作 HMAC 对称密钥使用 |

---

## 一、什么是 JWT？结构拆解与 JWT / JWS / JWE 概念辨析

在传统的有状态（Stateful）Web 会话中，浏览器 Cookie 只保存一串无意义的随机 `SessionID`，用户资料与角色权限存放在服务端内存或 Redis 里。而在现代前后端分离与微服务架构下，跨集群共享 Session 会带来集中式存储瓶颈。

**JSON Web Token (JWT)** 正是为了解决分布式无状态认证而生：服务端把用户身份信息（称为**声明 / Claims**）打包成一个 JSON 对象，附上密码学签名后直接交给客户端保存；后续请求携带该令牌时，任意后端节点只需验证签名合法，即可无需查库直接信任其中的身份声明。

### 1.1 JWT 的三段式格式与 ASCII 拆解

一枚标准带签名的 JWT 由英文点号 `.` 分隔为三部分：`Header.Payload.Signature`。以 PortSwigger 官网展示的真实示例令牌为例：

```text
+-----------------------------------------------------------------------------+
| [第 1 段: Header (Base64URL 编码的 JSON)]                                    |
| eyJraWQiOiI5MTM2ZGRiMy1jYjBhLTRhMTktYTA3ZS1lYWRmNWE0NGM4YjUiLCJhbGciOiJSUzI1NiJ9
|   解码后 -> {"kid": "9136ddb3-cb0a-4a19-a07e-eadf5a44c8b5", "alg": "RS256"} |
+-----------------------------------------------------------------------------+
                                      .
+-----------------------------------------------------------------------------+
| [第 2 段: Payload (Base64URL 编码的 JSON 声明)]                              |
| eyJpc3MiOiJwb3J0c3dpZ2dlciIsImV4cCI6MTY0ODAzNzE2NCwibmFtZSI6IkNhcmxvcyBNb25 |
| 0b3lhIiwic3ViIjoiY2FybG9zIiwicm9sZSI6ImJsb2dfYXV0aG9yIiwiZW1haWwiOiJjYXJsb3 |
| NAY2FybG9zLW1vbnRveWEubmV0IiwiaWF0IjoxNTE2MjM5MDIyfQ                        |
|   解码后 -> {                                                               |
|               "iss": "portswigger",           // 签发者 (Issuer)            |
|               "exp": 1648037164,              // 过期时间戳 (Expiration)    |
|               "name": "Carlos Montoya",       // 自定义声明                 |
|               "sub": "carlos",                // 主体用户标识 (Subject)     |
|               "role": "blog_author",          // 角色声明                   |
|               "email": "carlos@carlos-montoya.net",                         |
|               "iat": 1516239022               // 签发时间戳 (Issued At)     |
|             }                                                               |
+-----------------------------------------------------------------------------+
                                      .
+-----------------------------------------------------------------------------+
| [第 3 段: Signature (对 "Header_b64.Payload_b64" 计算的密码学签名)]         |
| SYZBPIBg2CRjXAJ8vCER0LA_ENjII1JakvNQoP-Hw6GG1zfl4JyngsZReIfqRvIAEi5L4HV...  |
|   作用 -> 任何改动 Header 或 Payload 中的哪怕 1 个比特，都会导致验签失败！  |
+-----------------------------------------------------------------------------+
```

### 1.2 密码学签名是如何保护完整性的？

无论底层算法是 HMAC 还是 RSA，签名的输入都是**已经 Base64URL 编码并用点号拼接的原始字符串 `Base64URL(Header) + "." + Base64URL(Payload)`**：

- **对称签名（如 `HS256`）**：`Signature = Base64URL(HMAC_SHA256(signing_input, secret_key))`。签发与验证使用同一把保密密钥；
- **非对称签名（如 `RS256` / `ES256`）**：签发方用**私钥**计算数字签名，所有验证方只需用对应的**公钥**校验签名真伪。

由于 Header 和 Payload 仅仅经过了可逆的 Base64URL 编码，**任何拿到令牌的人都可以轻松读取甚至修改里面的 JSON 字段**。因此，整个 JWT 认证体系的安全性几乎 100% 押注在**服务端是否严格、正确地验证了第三段签名**。

### 1.3 一张表厘清 JWT vs JWS vs JWE

初学者经常把这三个缩写混为一谈，PortSwigger 官网专门开辟小节厘清了它们的规范层级：

| 规范名称 | 定位与职责 | 段数特征 | 是否加密隐藏载荷内容？ |
| :--- | :--- | :---: | :---: |
| **JWT (RFC 7519)** | 抽象数据规范，定义“用 JSON 承载标准化 Claims”的顶层概念 | 无独立格式，落地为 JWS 或 JWE | 取决于具体实现 |
| **JWS (RFC 7515)** | **签名型 JWT**（日常所说 JWT 99% 指 JWS），保证防篡改与来源可信 | **3 段**（`Header.Payload.Signature`） | **否**（明文编码，任何人可解码阅读） |
| **JWE (RFC 7516)** | **加密型 JWT**，在防篡改基础上额外对载荷加密以保护机密性 | **5 段**（`Header.EncKey.IV.Ciphertext.Tag`） | **是**（无解密密钥无法读取载荷） |

---

## 二、浏览器端与 Burp Suite 抓包分析 JWT（JS 逆向与授权审计视角）

在前端 JavaScript 逆向分析、API 接口排查与授权渗透审计中，JWT 是最容易一眼识别的认证凭据——因为几乎所有 JSON 对象的开头字符 `{"` 经过 Base64URL 编码后，都会呈现醒目的 **`eyJ`** 前缀！

### 2.1 在 Chrome DevTools 中定位与解码 JWT

1. **`Network` 面板排查**：筛选 XHR/Fetch 接口，查看请求头中的 `Authorization: Bearer eyJ...` 或 `Cookie: session=eyJ...`，以及登录响应体中的 `access_token`、`id_token` 字段。
2. **`Application` 面板排查**：依次检查 `Storage -> Local Storage`、`Session Storage` 与 `Cookies`，定位前端将 JWT 持久化在何处（注意：存入 `localStorage` 的 JWT 一旦遭遇 [13 Cross-site scripting](./13-cross-site-scripting.md) 极易被脚本直接读走，相比 `HttpOnly` Cookie 暴露面更大）。
3. **浏览器 Console 一键安全解码（兼容 UTF-8 与 Base64URL）**：许多初学者在控制台直接写 `JSON.parse(atob(token.split('.')[1]))`，一旦遇到 Base64URL 专属字符 `-`、`_` 或中文用户名就会报错乱码。推荐使用下面这段在 Node.js 与 Chrome Console 实测通过的纯原生辅助函数：

```javascript
// 在 Chrome DevTools Console 中运行：无依赖、兼容 UTF-8 与 Base64URL 的 JWT 观察函数
function inspectJwtInBrowser(token) {
  const parts = token.split(".");
  if (parts.length !== 3) {
    throw new Error("非标准三段式 JWT (JWS) 格式");
  }
  const decodeBase64Url = (seg) => {
    // 1. 将 Base64URL 的 '-' 和 '_' 还原为标准 Base64 的 '+' 和 '/'，并补齐 4 字节 '=' 填充
    const b64 = seg.replace(/-/g, "+").replace(/_/g, "/");
    const padded = b64.padEnd(b64.length + ((4 - (b64.length % 4)) % 4), "=");
    // 2. 用 atob 得到原始字节序列，再交给 TextDecoder 正确解码 UTF-8 中文字符
    const binary = atob(padded);
    const bytes = Uint8Array.from(binary, (ch) => ch.charCodeAt(0));
    return JSON.parse(new TextDecoder("utf-8").decode(bytes));
  };
  return {
    header: decodeBase64Url(parts[0]),
    payload: decodeBase64Url(parts[1]),
    signaturePresent: parts[2].length > 0,
  };
}

// 实测解码 PortSwigger 官网示例令牌
const demoToken =
  "eyJraWQiOiI5MTM2ZGRiMy1jYjBhLTRhMTktYTA3ZS1lYWRmNWE0NGM4YjUiLCJhbGciOiJSUzI1NiJ9" +
  ".eyJpc3MiOiJwb3J0c3dpZ2dlciIsImV4cCI6MTY0ODAzNzE2NCwibmFtZSI6IkNhcmxvcyBNb250b3lhIiwic3ViIjoiY2FybG9zIiwicm9sZSI6ImJsb2dfYXV0aG9yIiwiZW1haWwiOiJjYXJsb3NAY2FybG9zLW1vbnRveWEubmV0IiwiaWF0IjoxNTE2MjM5MDIyfQ" +
  ".SYZBPIBg2CRj";

console.log(inspectJwtInBrowser(demoToken));
```

实测控制台输出结果：

```text
{
  header: { kid: '9136ddb3-cb0a-4a19-a07e-eadf5a44c8b5', alg: 'RS256' },
  payload: {
    iss: 'portswigger',
    exp: 1648037164,
    name: 'Carlos Montoya',
    sub: 'carlos',
    role: 'blog_author',
    email: 'carlos@carlos-montoya.net',
    iat: 1516239022
  },
  signaturePresent: true
}
```

### 2.2 在 Burp Suite 中高效审计 JWT

PortSwigger 官网特别介绍了 Burp Suite 处理 JWT 的标准工作流：
- **内置 `Inspector` 面板**：在 `Proxy -> HTTP history` 或 `Repeater` 中选中含 JWT 的报文，右侧 Inspector 会自动识别并展示解码后的 Header 与 Payload JSON；
- **BApp Store 官方推荐扩展 `JWT Editor`**：安装后会在 Repeater 中新增独立的 **JSON Web Token** 标签页，直观呈现结构化字段，并内置管理对称密钥 / RSA 密钥对与授权靶场测试辅助能力；
- **自动化扫描覆盖**：正如官网 Tip 所述，自 Burp Suite Professional 2022.5.1 起，Burp Scanner 已支持对多类常见 JWT 配置与签名缺陷进行自动化识别。

> [!TIP]
> **逆向视角衔接：透视前端 JS 对 JWT 的“纯展示级”依赖**
> 在前端逆向单页应用（Vue / React / Angular）时，你会频繁看到前端路由守卫解码 `localStorage` 中的 JWT，读取 `payload.role === "admin"` 来决定是否渲染管理菜单。请牢记：**前端解码 JWT 仅用于 UI 展示，绝不代表服务端安全**。在授权审计中，不仅要通过逆向前端代码梳理出所有隐藏的管理接口路径（如 `/api/v1/admin/users`），更要重点核验后端接口是否真正执行了服务端密码学验签与细粒度权限控制。

---

## 三、签名校验缺陷深度剖析（Exploiting flawed JWT signature verification）

为什么一套数学上非常严谨的签名标准，在实际生产系统里却频频曝出高危身份绕过漏洞？PortSwigger 官网一针见血地指出：**问题几乎从未出在 SHA-256 或 RSA 算法本身，而是出在服务端对 JWT 验签库的配置失误与错误假设上**。

下面这张流程图概括了服务端校验 JWT 时，最容易在哪些决策节点上失守：

```mermaid
flowchart TD
    A["收到客户端携带的 JWT 字符串"] --> B{"是否真正执行验签而非仅 decode?"}
    B -- "否（缺陷 1: 仅调用 decode()）" --> V1["高危: 接受任意篡改签名与载荷"]
    B -- "是" --> C{"是否强制校验 alg 白名单并禁用 none?"}
    C -- "否（缺陷 2: 允许 alg=none）" --> V2["高危: 空签名令牌绕过验证"]
    C -- "是" --> D{"密钥来源是否硬编码自服务端可信库?"}
    D -- "否（缺陷 3: 轻信 jwk/jku/kid 或误用公钥当 HMAC 密钥）" --> V3["高危: Header 参数注入或算法混淆"]
    D -- "是" --> E{"对称密钥熵足够高且完成 exp/iss/aud 校验?"}
    E -- "否（缺陷 4: 弱密钥或未验过期声明）" --> V4["风险: 离线密钥核验恢复或过期令牌复用"]
    E -- "是" --> OK["验证通过: 安全建立本次请求身份上下文"]
```

### 3.1 缺陷一：接受任意签名（Accepting arbitrary signatures）

这是最简单也最令人震惊的研发失误。绝大多数语言的 JWT 库都同时提供了两个容易混淆的方法：
- **`decode(token)`**：**只做 Base64URL 解码与 JSON 反序列化，完全不校验签名！**（常用于调试或读取 Header 中的 `kid`）；
- **`verify(token, key, options)`**：先验证签名和有效期，再返回可信载荷。

如果开发者误将 `decode()` 当成验签函数写入鉴权中间件，服务端就会对第三段签名视而不见——即便把 Payload 中的 `"sub": "carlos"` 改为 `"sub": "administrator"` 而原封不动保留旧签名（或随便填几个字符），后端也会直接放行。

### 3.2 缺陷二：接受无签名令牌（Accepting tokens with no signature）

为了照顾极少数在可信内网由外层通道保证完整性的场景，RFC 7519 早期允许 Header 中出现 `"alg": "none"`，表示这是一枚“未签名 JWT”（Unsecured JWT）。其合法格式特征是：**依然必须保留第二个点号，但第三段签名为空字符串**：

```text
Header : {"alg": "none", "typ": "JWT"}  -> eyJhbGciOiJub25lIiwidHlwIjoiSldUIn0
Payload: {"sub": "administrator", ...}  -> eyJzdWIiOiJhZG1pbmlzdHJhdG9yIi...
最终令牌: eyJhbGciOiJub25lIiwidHlwIjoiSldUIn0.eyJzdWIiOiJhZG1pbmlzdHJhdG9yIi... .
                                                                              ^ 末尾点号不可省略
```

如果后端代码没有显式锁定允许的签名算法，某些老旧或配置宽松的解析库遇到 `"alg": "none"`（或其大小写变体 `"None"`、`"NONE"`、`"nOnE"`，用来绕过脆弱的字符串黑名单过滤）时，会直接跳过签名校验并返回成功！

### 3.3 缺陷三：对称算法弱密钥的离线分析风险（Brute-forcing secret keys）

使用 `HS256`、`HS384`、`HS512` 等对称 HMAC 算法时，签发方与验证方共享同一个秘密字符串（Secret Key）。一旦开发团队图省事，在配置文件里留下了弱密钥（如框架示例默认的 `secret`、`secret1`、公司名或短口令），就会面临一个与传统登录爆破截然不同的致命特性：

- **可完全离线验证，不受任何接口限流保护**：因为令牌本身已经完整包含了明文 `Header.Payload` 以及对应的 `Signature` 输出结果，持有任意一枚普通用户合法令牌的人，无需再向目标服务器发送任何网络请求，在本地通过计算 `HMAC_SHA256(Header.Payload, candidate_key)` 比对签名是否一致，就能以极高速率核验弱密钥（在授权安全评估中，审计人员常借助专业离线审计框架如 `hashcat` 的 JWT 模式来检验企业系统是否误用了常见弱密钥）。
- **后果极度严重**：一旦对称密钥被恢复，持有者就获得了与认证服务器完全等价的“印钞机权限”，可以任意签发包含任何用户身份与超长有效期的完全合法 JWT。
- **根本防御**：对称密钥必须使用密码学安全随机数生成器（CSPRNG）产生，长度至少等于哈希输出长度（`HS256` 至少 **256 bit / 32 字节** 高熵随机密钥），绝不可使用人类可读口令，更不可硬编码提交进 Git 仓库。

---

## 四、JWT Header 参数注入与算法混淆机理

除了上述签名验证基础缺陷，JWT 的第一段 **JOSE Header** 还定义了一系列用于协助服务端查找公钥的可选参数。如果服务端盲目把客户端可控的 Header 当作“信任指令”去执行，就会引发四类高危进阶漏洞。

### 4.1 通过 `jwk` 参数注入自签公钥（Injecting self-signed JWTs via the `jwk` parameter）

**JWK（JSON Web Key）** 规范允许用标准 JSON 格式表示一把公钥。例如一把 RSA 公钥对应的 JWK 如下：

```json
{
  "kty": "RSA",
  "e": "AQAB",
  "n": "0vx7agoebGcQSuuPiLJXZptN9nndrQmbXEps2aiAFbWhM78LhWx4cbbfAAtVT86zwu1RK7aPFFxuhDR1L6tSoc_BJECPebWKRXjBZCiFV4n3oknjhMstn64tZ_2W-5JsGY4Hc5n9yBXArwl93lqt7_RN5w6Cf0h4QyQ5v-65YGjQR0_FDW2QvzqY368QQMicAtaSqzs8KJZgnYb9c7d0zgdAZHzu6qMQvRL5hajrn1n91CbOpbISD08qNLyrdkt-bFTWhAI4vMQFh6WeZu0fM4lFd2NcRwr3XPksINHaQ-G_xBniIqbw0Ls1jF44-csFCur-kEgU8awapJzKnqDKgw",
  "kid": "demo-rsa-key-1"
}
```

按照 JWS 规范，Header 中理论上可以携带一个 `jwk` 字段内嵌公钥。**但如果服务端在验签时，不做任何白名单比对，直接拿 JWT Header 里自带的 `jwk` 公钥去验证这枚 JWT 自己的签名**，逻辑上就荒谬地变成了：

> “保安不查门禁系统的员工档案，而是让来访者**自己掏出一枚自刻公章，再由保安拿着这枚自刻公章去核对来访者自己伪造的通行证**！”

自然，任何用自己生成的 RSA 私钥签发、并把对应公钥放进 `header.jwk` 的令牌，都会 100% 通过校验。

### 4.2 通过 `jku` 参数引入不受信任的外部公钥集

与 `jwk` 直接内嵌公钥类似，**`jku`（JWK Set URL）** 参数允许在 Header 中提供一个 URL，指示服务端去该地址拉取包含多把公钥的 JSON 集合（JWKS）。

如果服务端没有把 `jku` 严格锁定在**预配置的单一可信认证中心域名（精确白名单）**内，就会同时触发两类风险：
1. **任意令牌伪造**：服务端听从 Header 指向外部不可信 URL 拉取伪造的 JWKS 公钥集并完成验签；
2. **服务端请求伪造（SSRF）**：即便域名校验不严（例如仅允许带 `@`、子域通配或利用站内开放重定向跳转），服务端主动向 `jku` 发起 HTTP 请求本身就会构成 SSRF 入口。

### 4.3 通过 `kid` 参数引发的密钥定位注入

在大型系统中，服务端通常会同时维护多把密钥以支持定期轮换，Header 中的 **`kid`（Key ID）** 字段用来告诉服务端“该去密钥库里取哪一把密钥”。由于规范对 `kid` 的字符串格式没有强制限制，糟糕的服务端实现极易在此处埋雷：

- **文件系统路径遍历**：若后端直接写 `open(f"/app/keys/{header['kid']}")` 读取对称密钥文件，传入 `../../../../dev/null` 会让服务端读取到**空字节串 `""`** 作为 HMAC 密钥——一个所有人都提前知道的零熵固定值！
- **SQL 注入**：若后端把 `kid` 直接拼接进数据库查询 `SELECT key_value FROM jwt_keys WHERE kid = '<kid>'`，则可能通过 SQL 注入控制查询返回的密钥值为攻击者预期的固定字符串。

### 4.4 算法混淆漏洞（Algorithm Confusion：`RS256` -> `HS256`）

这是 JWT 领域最精妙也最具教育意义的密码学接口误用案例。设想某服务端原本使用非对称 **`RS256`** 机制：授权服务器持有私钥签发，业务服务器持有**公开可见的 RSA 公钥**（如从 `/.well-known/jwks.json` 暴露）用于验签。

然而，部分早期或不规范的 JWT 验签函数签名设计得过于“通用”：

```python
# 致命反面设计：同一个参数 key 既可能是 HMAC 密钥，也可能是 RSA 公钥，全凭 Header 里的 alg 决定！
def bad_verify(token, verification_key):
    alg = parse_header(token)["alg"]
    if alg == "RS256":
        return rsa_verify(token, public_key=verification_key)
    elif alg == "HS256":
        return hmac_verify(token, secret_key=verification_key)  # 致命！把 RSA 公钥字节当成了 HMAC 密钥！
```

当业务逻辑把 `verification_key = SERVER_RSA_PUBLIC_KEY_PEM` 传入该通用验签函数，且未硬编码强制限定 `algorithms=["RS256"]` 时：
- 如果客户端将 Header 中的 `"alg"` 从 `"RS256"` 篡改为 `"HS256"`；
- 服务端竟会乖乖进入 `HS256` 分支，**把本来公开透明的 RSA 公钥字节流当作 HMAC-SHA256 的保密对称密钥来核验签名**！
- 因为公钥本身就是公开信息，任何拿到该公钥（甚至从两枚历史 RS256 令牌通过数学推导还原公钥）的外部人员都能算出完全匹配的 HMAC 签名，彻底击穿非对称签名防线。

> [!WARNING]
> **避坑指南：关于 JWT 的三个高频架构误区**
> 1. **误区一：“JWT 经过 Base64 乱码编码，放敏感字段应该没事”** —— 绝对错误！JWS 的 Header 与 Payload 是纯粹的明文编码，任何人粘贴进浏览器控制台一秒即可还原，**严禁在 JWT 中放入密码、密钥、银行卡号或内部敏感 PII 信息**。
> 2. **误区二：“用户点击退出登录后，删除前端 `localStorage` 里的 JWT 就安全了”** —— 危险盲区！由于无状态 JWT 在过期前天生有效，若令牌此前已被泄露，单靠前端删除并不能让它在服务端失效。高安全业务必须缩短 Access Token 有效期（如 5–15 分钟）并配合服务端可控的 Refresh Token 撤销列表（Revocation List / Token Blacklist）。
> 3. **误区三：“先解析出 `kid` 再查密钥，顺便信了 Header 里的 `alg`”** —— 千万不要让客户端可控的 Header 决定服务端走哪种密码学算法！算法白名单必须由服务端代码按业务上下文**硬编码写死**。

---

## 五、动手实验：本地构建 JWT 验签缺陷对照与生产级安全验签器

下面我们用纯 Python 标准库编写一个零外部依赖的本地无害教学实验脚本，同时完成两项核心验证：
1. **实验 A**：亲手按 Base64URL 规范解码 PortSwigger 官网摘录中的真实示例 JWT，直观验证其明文属性；
2. **实验 B**：对比反面脆弱验签器（受 `alg: none` 影响）与**生产级安全验签器 `secure_verify_jwt()`**（硬编码算法白名单 + 禁止危险内联公钥头 + 严格本地 `kid` 白名单映射 + `hmac.compare_digest` 恒定时间比对 + `exp`/`iss`/`aud` 全量声明核验）在 5 组典型边界用例下的真实表现。

```python
# 文件名：jwt_security_demo.py（本地无害教学演示脚本，纯 Python 标准库）
import base64
import hashlib
import hmac
import json
import secrets
import time


def b64url_encode(data: bytes) -> str:
    """RFC 7515 规范的 Base64URL 编码（去除尾部 '=' 填充）"""
    return base64.urlsafe_b64encode(data).rstrip(b"=").decode("ascii")


def b64url_decode(segment: str) -> bytes:
    """补齐 4 字节对齐填充后执行 Base64URL 解码"""
    padding = "=" * (-len(segment) % 4)
    return base64.urlsafe_b64decode(segment + padding)


# =====================================================================
# 实验 A：解码 PortSwigger 官网示例 JWT 的 Header 与 Payload
# =====================================================================
sample_header_b64 = (
    "eyJraWQiOiI5MTM2ZGRiMy1jYjBhLTRhMTktYTA3ZS1lYWRmNWE0NGM4YjUiLCJhbGciOiJSUzI1NiJ9"
)
sample_payload_b64 = (
    "eyJpc3MiOiJwb3J0c3dpZ2dlciIsImV4cCI6MTY0ODAzNzE2NCwibmFtZSI6IkNhcmxvcyBNb250b3lh"
    "Iiwic3ViIjoiY2FybG9zIiwicm9sZSI6ImJsb2dfYXV0aG9yIiwiZW1haWwiOiJjYXJsb3NAY2FybG9z"
    "LW1vbnRveWEubmV0IiwiaWF0IjoxNTE2MjM5MDIyfQ"
)

print("=== [实验 A] 解码官网示例 JWT（注意：Base64URL 是编码而非加密）===")
print("Header :", json.loads(b64url_decode(sample_header_b64)))
print("Payload:", json.loads(b64url_decode(sample_payload_b64)))

# =====================================================================
# 实验 B：签发与验签对比（脆弱实现 vs 生产级安全实现）
# =====================================================================
# 服务端高熵随机密钥表（生产环境由 KMS/环境变量注入，HS256 至少 256-bit / 32 字节）
SERVER_KEYRING = {
    "key-2026-v1": secrets.token_bytes(32),
}
EXPECTED_ISS = "auth.example.com"
EXPECTED_AUD = "web-portal"


def sign_hs256_jwt(payload: dict, kid: str = "key-2026-v1") -> str:
    """使用服务端指定的高熵密钥签发标准 HS256 JWT"""
    header = {"alg": "HS256", "typ": "JWT", "kid": kid}
    h_b64 = b64url_encode(json.dumps(header, separators=(",", ":")).encode("utf-8"))
    p_b64 = b64url_encode(json.dumps(payload, separators=(",", ":")).encode("utf-8"))
    signing_input = f"{h_b64}.{p_b64}".encode("ascii")
    sig = hmac.new(SERVER_KEYRING[kid], signing_input, hashlib.sha256).digest()
    return f"{h_b64}.{p_b64}.{b64url_encode(sig)}"


def vulnerable_verify_jwt(token: str) -> tuple[bool, str]:
    """反面教学示例：盲目信任 Header 中的 alg，错误放行 alg=none 跳过验签"""
    parts = token.split(".")
    if len(parts) != 3:
        return False, "格式错误"
    header = json.loads(b64url_decode(parts[0]))
    payload = json.loads(b64url_decode(parts[1]))
    # 致命缺陷：未硬编码算法白名单，遇到 alg=none 直接放行！
    if str(header.get("alg", "")).lower() == "none":
        return (
            True,
            f"脆弱校验误放行(alg=none)! sub={payload.get('sub')}, role={payload.get('role')}",
        )
    return False, "仅演示 alg=none 缺陷路径"


def secure_verify_jwt(token: str) -> tuple[bool, str]:
    """生产级安全参考实现：算法硬编码白名单 + 拒绝危险内联头 + 精确 kid 映射 + 恒定时间验签"""
    parts = token.split(".")
    if len(parts) != 3:
        return False, "REJECTED: JWT 必须严格由 3 段组成"

    h_b64, p_b64, s_b64 = parts
    try:
        header = json.loads(b64url_decode(h_b64))
        payload = json.loads(b64url_decode(p_b64))
        provided_sig = b64url_decode(s_b64)
    except Exception:
        return False, "REJECTED: Base64URL 或 JSON 格式非法"

    if not isinstance(header, dict) or not isinstance(payload, dict):
        return False, "REJECTED: Header 或 Payload 必须为 JSON 对象"

    # 防线 1：服务端硬编码强制指定允许的算法，彻底拒绝 'none'、大小写变体及算法混淆
    if header.get("alg") != "HS256":
        return False, f"REJECTED: 不允许的签名算法 alg={header.get('alg')!r}"

    # 防线 2：拒绝一切试图由客户端注入公钥或外部地址的危险 Header 参数
    for forbidden in ("jwk", "jku", "x5u", "x5c"):
        if forbidden in header:
            return False, f"REJECTED: 检测到禁止信任的内联公钥头参数 {forbidden!r}"

    # 防线 3：仅从服务端内存白名单字典精确查找 kid（绝不拼文件路径或 SQL）
    kid = header.get("kid")
    if not isinstance(kid, str) or kid not in SERVER_KEYRING:
        return False, f"REJECTED: 未知或非法的 kid={kid!r}"

    # 防线 4：重新计算期望签名，并使用恒定时间比较防止时序侧信道泄露
    signing_input = f"{h_b64}.{p_b64}".encode("ascii")
    expected_sig = hmac.new(SERVER_KEYRING[kid], signing_input, hashlib.sha256).digest()
    if not hmac.compare_digest(provided_sig, expected_sig):
        return False, "REJECTED: 签名校验失败（令牌可能已被篡改）"

    # 防线 5：严格验证过期时间（exp）、签发者（iss）与受众（aud）声明
    now = int(time.time())
    if not isinstance(payload.get("exp"), (int, float)) or payload["exp"] <= now:
        return False, "REJECTED: 令牌已过期或缺少 exp 声明"
    if payload.get("iss") != EXPECTED_ISS or payload.get("aud") != EXPECTED_AUD:
        return False, "REJECTED: 签发者(iss)或受众(aud)不匹配"

    return (
        True,
        f"ACCEPTED: 身份验证通过 sub={payload.get('sub')}, role={payload.get('role')}",
    )


# 构造 5 组教学对照样本
now = int(time.time())
valid_token = sign_hs256_jwt(
    {"iss": EXPECTED_ISS, "aud": EXPECTED_AUD, "sub": "alice", "role": "viewer", "exp": now + 300}
)

# 样本 2：篡改 Payload 中的 role 为 administrator，但保留旧签名
h, _, s = valid_token.split(".")
tampered_p = b64url_encode(
    json.dumps(
        {"iss": EXPECTED_ISS, "aud": EXPECTED_AUD, "sub": "alice", "role": "administrator", "exp": now + 300},
        separators=(",", ":"),
    ).encode("utf-8")
)
tampered_token = f"{h}.{tampered_p}.{s}"

# 样本 3：alg: none 空签名令牌（注意末尾保留英文点号）
none_h = b64url_encode(json.dumps({"alg": "none", "typ": "JWT"}, separators=(",", ":")).encode("utf-8"))
none_token = f"{none_h}.{tampered_p}."

# 样本 4：携带路径遍历形态的非法 kid
evil_kid_h = b64url_encode(
    json.dumps({"alg": "HS256", "kid": "../../dev/null"}, separators=(",", ":")).encode("utf-8")
)
evil_kid_token = f"{evil_kid_h}.{tampered_p}.{s}"

# 样本 5：已过期的合法签名令牌
expired_token = sign_hs256_jwt(
    {"iss": EXPECTED_ISS, "aud": EXPECTED_AUD, "sub": "alice", "role": "viewer", "exp": now - 60}
)

print("\n=== [实验 B] 5 组令牌校验实测对照 ===")
print("1. 合法令牌   [安全校验]:", secure_verify_jwt(valid_token)[1])
print("2. 篡改载荷   [安全校验]:", secure_verify_jwt(tampered_token)[1])
print("3. alg=none   [脆弱校验]:", vulnerable_verify_jwt(none_token)[1])
print("   alg=none   [安全校验]:", secure_verify_jwt(none_token)[1])
print("4. 越界 kid   [安全校验]:", secure_verify_jwt(evil_kid_token)[1])
print("5. 过期令牌   [安全校验]:", secure_verify_jwt(expired_token)[1])
```

在本地运行 `python3 jwt_security_demo.py`，实测输出结果如下：

```text
=== [实验 A] 解码官网示例 JWT（注意：Base64URL 是编码而非加密）===
Header : {'kid': '9136ddb3-cb0a-4a19-a07e-eadf5a44c8b5', 'alg': 'RS256'}
Payload: {'iss': 'portswigger', 'exp': 1648037164, 'name': 'Carlos Montoya', 'sub': 'carlos', 'role': 'blog_author', 'email': 'carlos@carlos-montoya.net', 'iat': 1516239022}

=== [实验 B] 5 组令牌校验实测对照 ===
1. 合法令牌   [安全校验]: ACCEPTED: 身份验证通过 sub=alice, role=viewer
2. 篡改载荷   [安全校验]: REJECTED: 签名校验失败（令牌可能已被篡改）
3. alg=none   [脆弱校验]: 脆弱校验误放行(alg=none)! sub=alice, role=administrator
   alg=none   [安全校验]: REJECTED: 不允许的签名算法 alg='none'
4. 越界 kid   [安全校验]: REJECTED: 未知或非法的 kid='../../dev/null'
5. 过期令牌   [安全校验]: REJECTED: 令牌已过期或缺少 exp 声明
```

---

## 六、企业级 JWT 安全开发与防御加固最佳实践

总结 PortSwigger 官网防御建议与 RFC 8725（JWT Best Current Practices），在生产项目中落地面向 JWT 的安全体系必须严格守住以下六条红线：

1. **选用维护活跃的成熟 JWT 库，坚决区分 `decode()` 与 `verify()`**：切勿自行手写生产级加密/验签逻辑，定期升级依赖以修复底层算法混淆或解析器漏洞（如旧版 `PyJWT`、`jsonwebtoken`、`nimbus-jose-jwt` 的历史安全问题）。
2. **服务端强制硬编码算法白名单**：每次调用验签方法时显式传入 `algorithms=["RS256"]` 或 `algorithms=["HS256"]`（绝不同时把对称与非对称算法混放进同一白名单），彻底封死 `alg: none` 与 `RS256 -> HS256` 算法混淆。
3. **建立不可动摇的服务端密钥信任锚**：
   - 严禁盲信客户端 Header 传入的 `jwk`、`jku`、`x5u`、`x5c`；
   - 若使用远程 JWKS，URL 必须写死在服务端安全配置中（且启用 HTTPS 证书校验），绝不取自令牌 Header；
   - 对 `kid` 仅执行**服务端内存密钥字典精确查表**，严禁将其拼接到文件路径、操作系统命令或 SQL 语句中。
4. **密钥管理与轮换达标**：对称 HMAC 密钥使用至少 256-bit（32 字节）以上高熵随机字节并托管于 KMS / Secret Manager；非对称私钥严格隔离在授权中心，定期按 `kid` 平滑轮换密钥。
5. **全量校验标准声明并严控生命周期**：服务端强制校验 `exp`（过期时间）、`nbf`（生效时间）、`iss`（签发者）与 `aud`（受众，防止 A 业务签发的令牌被拿到 B 业务跨服务重放）；Access Token 保持短生命周期（如 5–15 分钟），结合 `HttpOnly` + `Secure` + `SameSite` Cookie 传输以降低 XSS 窃取风险。
6. **理性选型——并非所有网站都需要 JWT**：对于单体应用或有共享 Redis 集群的传统 Web 站点，**服务端随机 SessionID Cookie** 往往比 JWT 更简单、零算法陷阱且支持毫秒级即时踢人下线；只有在确需跨组织联合认证（如 OIDC `id_token`）或无状态跨网关鉴权时，再引入 JWT。

> [!TIP]
> **逆向视角衔接：把 OAuth 2.0（第 23 课）与 JWT（第 24 课）串成完整认证链路**
> 回顾上一课的 OpenID Connect（OIDC）：当你点击“第三方登录”并完成回调后，授权服务器签发回来的 `id_token` 本质上就是一枚标准 JWS 格式的 JWT，而 `/.well-known/openid-configuration` 里列出的 `jwks_uri` 正是服务端发布验证公钥的标准化地址！将这两课融会贯通后，你在分析任何现代云原生应用、SaaS 平台或移动端 API 的认证协议时，都能一眼看透全链路的数据流与信任边界。

---

## 课后动手小练习

### 练习 1：代码审计——揪出 Node.js 验签中间件里的三处高危隐患

某微服务网关使用 Node.js 编写了一段 JWT 身份校验中间件（伪代码风格）：

```javascript
const jwt = require("jsonwebtoken");
const PUBLIC_KEY = fs.readFileSync("./rsa_public.pem", "utf8");

function authMiddleware(req, res, next) {
  const token = req.headers.authorization?.replace("Bearer ", "");
  const header = JSON.parse(Buffer.from(token.split(".")[0], "base64").toString());
  // 隐患区：将 Header 中的 alg 直接传入验签配置
  const decoded = jwt.verify(token, PUBLIC_KEY, { algorithms: [header.alg] });
  req.user = decoded;
  next();
}
```

1. 请指出这段代码最致命的漏洞类型（结合 `RS256` 与 `HS256` 说明）；
2. 除了该致命漏洞外，代码中还有哪两处明显的健壮性或安全缺失？请给出修复后的安全写法。

<details>
<summary>点击查看参考答案与解析</summary>

**1. 最致命漏洞：算法混淆漏洞（Algorithm Confusion，`RS256` -> `HS256`）**
- 开发者把完全由客户端可控的 `header.alg` 直接塞进了 `{ algorithms: [header.alg] }`！
- 如果攻击者将 Header 中的 `"alg"` 改为 `"HS256"`（或者在老旧库中改为 `"none"`），且拿到公开的 `rsa_public.pem` 内容，就可以把公开的 RSA 公钥文本当作 HMAC-SHA256 的对称密钥来计算签名，从而在无需掌握 RSA 私钥的情况下伪造任意用户（如 `admin`）的合法令牌。

**2. 另外两处明显缺陷**：
- **缺少异常与空令牌处理以及 Base64URL 规范解析**：当请求未带 `Authorization` 头或格式非法时会直接抛出未捕获异常导致服务崩溃或信息泄露；且直接使用 `"base64"` 而非 `"base64url"` 解析 Header；
- **未校验关键业务声明（`iss` / `aud`）**：未限制签发者与当前微服务的目标受众，存在跨服务令牌混用风险。

**修复后的安全写法**：
```javascript
function authMiddleware(req, res, next) {
  const authHeader = req.headers.authorization || "";
  if (!authHeader.startsWith("Bearer ")) {
    return res.status(401).json({ error: "Missing Bearer token" });
  }
  const token = authHeader.slice(7);
  try {
    // 关键修复：绝对不信任 header.alg，强制硬编码算法白名单与 iss/aud 声明校验
    const decoded = jwt.verify(token, PUBLIC_KEY, {
      algorithms: ["RS256"],
      issuer: "https://auth.example.com",
      audience: "order-service",
    });
    req.user = decoded;
    return next();
  } catch (err) {
    return res.status(401).json({ error: "Invalid or expired token" });
  }
}
```

</details>

### 练习 2：协议解剖——无需密钥快速读懂抓包中的 JWT

在一次授权审计中，你在 Burp Suite HTTP History 中捕获到如下请求头：

```http
Authorization: Bearer eyJhbGciOiJub25lIiwidHlwIjoiSldUIn0.eyJzdWIiOiJ3aWVuZXIiLCJyb2xlIjoidXNlciJ9.
```

1. 请手工或用本课的 Python/JS 脚本解码第一段与第二段，指出该令牌暴露了哪些异常特征？
2. 为什么这枚令牌的末尾依然保留着一个英文点号 `.`？如果省略这个点号通常会发生什么？

<details>
<summary>点击查看参考答案与解析</summary>

**1. 解码结果与异常特征**：
- 第一段（Header）解码：`{"alg":"none","typ":"JWT"}`
- 第二段（Payload）解码：`{"sub":"wiener","role":"user"}`
- 第三段（Signature）：为空字符串。
- **核心风险信号**：该令牌使用了危险的 **`alg: none` 无签名模式**。在授权审计中，一旦发现业务接受无签名 JWT，必须立刻评估修改 `sub`/`role` 后服务端是否放行，并要求研发立即强制启用签名算法白名单（如 `RS256` / `HS256`）彻底禁止 `none`。

**2. 末尾点号的必要性**：
- 根据 RFC 7515/7519 的 JWS Compact Serialization 格式定义，标准 JWT 必须严格由两个点号分隔出三部分：`Header.Payload.Signature`。
- 在无签名令牌中，第三段签名是**空字符串**，但作为三段式结构分隔符的第二个点号 `.` 必须保留；如果省略末尾点号，几乎所有合规 JWT 解析器都会在第一关 `token.split(".")` 长度不等于 3 时直接判定格式非法并拒绝解析。

</details>

### 练习 3：安全架构辩论——为什么服务端绝不能盲信 `header.jwk`？

某初级工程师提出：“OAuth/OIDC 规范允许 JWT 的 Header 里带 `jwk` 字段，这样做多方便啊！以后授权服务器轮换新密钥时，业务后端连 JWKS 接口都不用调，直接用令牌 Header 里的 `jwk` 公钥验签就能自动支持新密钥了！”请你从密码学“信任链（Chain of Trust）”的角度反驳这个方案，并给出支持密钥平滑轮换的正确做法。

<details>
<summary>点击查看参考答案与解析</summary>

**反驳理由（信任链彻底断裂）**：
- 数字签名之所以能证明“令牌确实由可信授权服务器签发”，前提是**验证方所用的公钥来自独立、预先建立信任的权威渠道**，而不是来自待验证消息本身。
- JWT 的 Header 处于客户端完全可控的不可信边界内。如果业务后端直接信任 `header.jwk` 提供的公钥，任何人只需在本地生成一对全新 RSA 密钥，用自己的私钥签署任意伪造载荷（如 `role: admin`），再把自己的公钥塞进 `header.jwk` 发送给服务端，签名在数学上必然成立，整个认证机制形同虚设。

**支持密钥平滑轮换的正确工程做法**：
1. 授权服务器通过**服务端预配置、受 HTTPS 证书保护的固定白名单地址**（如 `https://idp.example.com/.well-known/jwks.json`）发布包含“当前密钥 + 即将启用密钥”的多把可信公钥，每把公钥带有唯一 `kid`；
2. 业务后端定期拉取并缓存该固定 `jwks_uri` 中的可信公钥表，**完全忽略并拒绝令牌 Header 中的 `jwk` 与 `jku` 字段**；
3. 验签时，仅用令牌 Header 的 `kid` 作为纯字符串键去本地缓存的可信公钥表中精确查找对应公钥，若找不到则拒绝请求（必要时带限流地刷新一次固定白名单 `jwks_uri`）。这样既实现了零停机平滑轮换，又牢牢守住了密码学信任链。

</details>

<!-- NEXT_STEP_NAV_START -->
---

> ⬅️ 上一课：[跨源资源共享机制与安全配置指南（Cross-origin resource shar…](./16-cors.md) ｜ 📖 [本课目录](./README.md) ｜ ➡️ 下一课：[JavaScript 原型链查找、对象合并边界与原型污染防御](./30-prototype-pollution.md)
