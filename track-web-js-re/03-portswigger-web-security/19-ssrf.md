# 服务端请求伪造原理与防御架构（Server-side request forgery, SSRF）

> 📍 **当前位置**：[首页](../../README.md) › [🧭 通关向导](../../LEARNING-PATH.md) › [补充支线](../README.md) › [W.5 PortSwigger Web 安全实验室（32 专题）](./README.md) › 第 21 / 32 课

> | 项目 | 内容 |
> | :--- | :--- |
> | **所属阶段** | [补充支线：Web / JavaScript 逆向方向](../README.md) |
> | **所属课程** | [W.3 PortSwigger Web Security Academy（全 32 个官网专题）](./README.md)（第 19 / 32 课） |
> | **原课程直达** | [Server-side request forgery (SSRF) — PortSwigger Web Security Academy](https://portswigger.net/web-security/ssrf) |
> | **时长 / 章节范围** | PortSwigger 官网专题（覆盖 SSRF 概念与信任边界、本机与内部后端访问成因、过滤机制局限、盲型 SSRF、隐藏输入面与纵深防御） |
> | **前置知识** | 理解 HTTP 请求与响应模型、TCP/IP 环回接口与私有网段划分、DNS 解析流程及基础接口抓包 |
> | **资料溯源与严谨度标注** | 基于 PortSwigger Web Security Academy 官网专题正文与小节大纲编写；文内 Python 安全出站请求校验模块为本地自建的防御性教学示例，用于阐明 URL 规范化、DNS 核验与网络隔离原理，合法靶场练习请前往 PortSwigger 官方平台 |

---

## 本节学习目标

学完本课，你将能够：

1. 准确阐释 **服务端请求伪造（SSRF）** 的架构本质，理解客户端输入如何引发服务端跨边界出站请求。
2. 识别服务端与本机环回接口、内部后端系统之间的 **隐式信任关系（Trust Relationship）** 及核心安全影响。
3. 理解黑名单、朴素白名单及自动重定向的工程局限，并识别 **盲型 SSRF** 与部分 URL、结构化数据、`Referer` 头等隐藏入口。
4. 在服务端基于 **业务标识映射、URL 规范解析、解析后 IP 网段核验与禁用自动重定向** 落实多层出站防御。

---

## 核心英文术语对照表

| 英文术语 | 中文含义 | 本课核心理解 |
| :--- | :--- | :--- |
| **SSRF (Server-Side Request Forgery)** | 服务端请求伪造 | 服务端依据未严格校验的外部输入发起非预期出站网络连接的安全缺陷 |
| **Trust Relationship** | 信任关系 | 本机组件或内网服务默认“内部来源可信”而弱化独立认证的隐式假设 |
| **Loopback Interface** | 环回网络接口 | 操作系统保留的本机虚拟通信接口（如 `127.0.0.1` / `localhost`），仅供本机进程通信 |
| **Private Network** | 私有网络 / 内网 | 仅在组织内部路由、不直接暴露于公网的保留地址空间 |
| **Allowlist (Whitelist)** | 白名单策略 | 仅放行预先登记的协议、主机与端口集合，其余一律默认拒绝的安全策略 |
| **Denylist (Blacklist)** | 黑名单策略 | 试图枚举拦截已知受限地址的策略，易因解析差异与等价表示失效 |
| **Open Redirection** | 开放重定向 | 未约束 3xx 跳转目标，可能将自动跟随重定向的客户端引导至非受控地址 |
| **Blind SSRF** | 盲型 SSRF | 服务端发起了出站请求，但目标响应不直接回显给前端调用者的场景 |
| **Out-of-Band (OOB) Interaction** | 带外交互 | 不依赖主 HTTP 响应，通过独立日志或回调通道观测服务端出站行为的分析方式 |
| **DNS Rebinding** | DNS 重绑定 | 校验与建连两个时刻域名解析出不同 IP，破坏“先检查后连接”假设的风险 |
| **Egress Filtering** | 出站流量过滤 | 在防火墙或代理层收敛应用服务器主动外联目标地址与端口的网络控制措施 |

---

## 一、什么是 SSRF？信任边界与网络隔离的失效机制

Web 应用在查询库存、抓取远程预览或调用合作方接口时，需要由服务器自身充当 HTTP 客户端主动发起出站请求。**服务端请求伪造（SSRF）** 是指应用将客户端提交的数据直接或间接地用于构造出站请求地址，且缺乏有效校验，导致服务器向**非预期的内部或外部网络位置**发起连接。

以 PortSwigger 官网专题中的电商库存查询为例，正常交互报文如下：

```http
POST /product/stock HTTP/1.1
Host: shop.example.com
Content-Type: application/x-www-form-urlencoded
Content-Length: 92

stockApi=https%3A%2F%2Fstock.weliketoshop.net%3A8443%2Fproduct%2Fstock%2Fcheck%3FproductId%3D6
```

问题根源在于：**服务端将“决定访问哪台后端主机”的控制权让渡给了客户端**。应用服务器既面向公网，又具备访问本机环回接口与企业内网的网络权限；若不加约束地按客户端地址发起请求，应用服务器就成了跨越边界隔离的代理。

```mermaid
flowchart LR
    B["公网客户端浏览器"] -->|"提交业务 ID 或目标参数"| W["公网 Web 应用服务器"]
    W --> G{"出站请求安全策略网关"}
    G -->|"通过：白名单主机且为公网 IP"| E["受信任外部合作方 API"]
    G -.->|"拒绝：环回地址或本机受限端口"| L["本机环回管理服务"]
    G -.->|"拒绝：私有网段或未授权内网节点"| I["内部后端微服务集群"]
```

SSRF 风险之所以高危，核心在于内部系统普遍存在 **隐式信任关系**：

- **本机信任**：仅监听在环回接口（`127.0.0.1` / `localhost`）的管理服务常默认外部不可直达，从而简化了身份认证。
- **内网信任**：位于防火墙后的内部 API 与管理面板多依赖网络位置隔离，一旦公网应用代为发起请求，边界防护即被绕过。
- **第三方外联**：驱使服务端连接外部第三方系统可能导致服务端自带凭据泄露，或使非预期流量表现为源自本组织服务器。

> [!TIP]
> **逆向视角衔接**：在 Chrome DevTools 的 `Network` 面板排查接口时，重点检索载荷中的 `url`、`api`、`endpoint`、`callback`、`webhook`、`host` 字段，并结合 `Initiator` 回溯调用栈。凡由前端组装完整目标 URL 交给后端代发请求的接口，均属于优先审计对象。

---

## 二、常见交互模式、过滤机制局限与隐藏入口

### 2.1 本机访问与内部后端系统的架构成因

- **面向本机接口**：应用与内部管理面板共享宿主机或容器网络命名空间时，发往环回接口的出站请求会由内核直接送达本机服务，绕过前置反向代理的访问控制。
- **面向内部后端系统**：应用服务器通常部署在私有子网内，若接口回传后端响应体、状态码或耗时差异，内部服务拓扑与未认证接口便面临暴露风险。

### 2.2 黑名单与白名单输入过滤的工程局限

- **黑名单过滤（Blacklist）**：试图拦截特定主机名或地址字面量。但底层网络栈支持多种等价 IP 编码与 IPv6 映射格式，且可控域名可随时解析指向私网地址，纯字符串黑名单极易出现漏判。
- **朴素白名单过滤（Whitelist）**：若仅用简单正则或子串判断 URL，校验逻辑与实际 HTTP 客户端对用户信息段（`@`）、片段（`#`）与编码的处理差异会导致“校验的主机”与“实际连接的主机”不一致。
- **开放重定向（Open Redirection）叠加风险**：即使初始主机完全命中白名单，若该域名存在开放重定向且后端 HTTP 客户端默认开启自动跟随 3xx 跳转，二次请求就会被直接导向未校验的内部或外部地址。

### 2.3 盲型 SSRF（Blind SSRF）与隐藏输入面

当服务端发起了出站请求但未将响应内容回传给调用者时，称为 **盲型 SSRF**。此类行为虽不直接回显数据，仍可能触发内部状态变更，在授权评估中常借助服务端出站日志或带外交互（OOB）遥测予以确认。除显式完整 URL 参数外，还需重点排查三类隐藏入口：

| 隐藏入口 / 缺陷类别 | 核心架构成因 | 正确防御策略 |
| :--- | :--- | :--- |
| **部分 URL（Partial URLs）** | 客户端提交主机片段或路径，后端直接拼入内部 URL 模板 | 禁止拼接不可信主机/路径，改用受控业务枚举映射 |
| **结构化数据中的 URL** | XML、JSON Webhook 或文档/图片转换器自动抓取内嵌外链 | 解析器禁用外部资源加载，所有出站外链统一过校验网关 |
| **HTTP `Referer` 等请求头** | 分析或审计中间件后台异步抓取客户端提交的 `Referer` 页面 | 禁止服务端访问 `Referer` 地址，仅做纯字符串来源校验 |
| **黑名单 / 开放重定向链** | 依赖字面量过滤或客户端默认自动跟随 3xx 重定向 | 落实白名单 + 解析后公网 IP 核验 + 默认关闭自动重定向 |

> [!WARNING]
> **常见避坑指南**：切勿用正则替代标准 URL 解析库，切勿保留 HTTP 客户端的自动 3xx 跳转，也切忌“先查 DNS 校验 IP、再把域名交给发包库二次解析”——该时间窗口（TOCTOU）易受 **DNS 重绑定** 影响，正确做法是在校验阶段锁定已核验的公网 IP 建立连接。

---

## 三、本地可复现实验：服务端安全出站请求校验模块（Python）

下面通过不依赖第三方库的 Python 3 示例（`safe_outbound_guard.py`），演示四层纵深出站校验：**业务 ID 映射查表 -> 协议与结构校验 -> 主机/端口精确白名单 -> 解析后公网 IP 核验**。

```python
import ipaddress
from dataclasses import dataclass
from typing import Dict, List, Set, Tuple
from urllib.parse import urlsplit

# 1. 受信任的目标域名白名单与协议/端口策略（遵循默认拒绝原则）
ALLOWED_SCHEMES: Set[str] = {"https"}
ALLOWED_HOSTS: Set[str] = {
    "stock.weliketoshop.net",
    "cdn-partner.weliketoshop.net",
}
ALLOWED_PORTS: Set[int] = {443, 8443}

# 2. 服务端业务标识到固定后端端点的映射表（首选模式：客户端仅传 ID，不传原始 URL）
STORE_ENDPOINTS: Dict[str, str] = {
    "store_shanghai": "https://stock.weliketoshop.net:8443/api/v1/stock",
    "store_beijing": "https://cdn-partner.weliketoshop.net/api/v1/stock",
}

# 3. 模拟本地 DNS 解析结果（离线教学示例；生产环境应由系统解析并在建立连接时锁定已校验 IP）
MOCK_DNS_TABLE: Dict[str, List[str]] = {
    "stock.weliketoshop.net": ["93.184.216.34"],          # 公网全局单播地址（安全）
    "cdn-partner.weliketoshop.net": ["10.0.12.8"],        # 模拟域名被误配或指向私有内网地址（需拦截）
    "loopback-service.local": ["127.0.0.1"],              # 本机环回地址（需拦截）
}


@dataclass(frozen=True)
class ValidationResult:
    allowed: bool
    reason: str
    resolved_ip: str = ""


def is_public_routable_ip(ip_str: str) -> bool:
    """严格判定目标 IP 是否为公网可路由地址，拒绝环回、私有、链路本地与保留网段"""
    ip_obj = ipaddress.ip_address(ip_str)
    if (
        ip_obj.is_private
        or ip_obj.is_loopback
        or ip_obj.is_link_local
        or ip_obj.is_multicast
        or ip_obj.is_reserved
        or ip_obj.is_unspecified
    ):
        return False
    return ip_obj.is_global


def validate_outbound_url(raw_url: str) -> ValidationResult:
    """对服务端即将发起的出站请求 URL 执行多层纵深安全校验"""
    parsed = urlsplit(raw_url.strip())

    # 第一层：协议白名单校验（阻断非预期的协议处理器）
    if parsed.scheme.lower() not in ALLOWED_SCHEMES:
        return ValidationResult(
            False,
            f"拒绝：协议 '{parsed.scheme}' 不在允许列表 {sorted(ALLOWED_SCHEMES)} 中",
        )

    # 第二层：禁止 URL 权威段包含用户信息（消除跨组件解析歧义）
    if parsed.username is not None or parsed.password is not None:
        return ValidationResult(False, "拒绝：出站 URL 不允许携带内嵌用户信息段")

    # 第三层：主机名与端口精确白名单校验
    hostname = (parsed.hostname or "").lower()
    if hostname not in ALLOWED_HOSTS:
        return ValidationResult(False, f"拒绝：目标主机 '{hostname}' 不在受信任白名单内")

    port = parsed.port if parsed.port is not None else 443
    if port not in ALLOWED_PORTS:
        return ValidationResult(
            False,
            f"拒绝：目标端口 {port} 不在允许列表 {sorted(ALLOWED_PORTS)} 中",
        )

    # 第四层：解析目标 IP 并逐一核验网络边界（防范白名单域名解析至私网或环回地址）
    resolved_ips = MOCK_DNS_TABLE.get(hostname, [])
    if not resolved_ips:
        return ValidationResult(False, f"拒绝：无法解析目标主机 '{hostname}' 的地址记录")

    for ip_str in resolved_ips:
        if not is_public_routable_ip(ip_str):
            return ValidationResult(
                False,
                f"拒绝：主机 '{hostname}' 解析至受限非公网地址 {ip_str}",
            )

    return ValidationResult(
        True,
        f"放行：已校验目标 {hostname}:{port}（连接时锁定 IP 并禁用自动 3xx 重定向）",
        resolved_ips[0],
    )


def query_stock_by_store_id(store_id: str, product_id: int) -> Tuple[bool, str]:
    """推荐架构：前端仅提交受控业务标识，由服务端查表映射目标 URL 并执行二次边界核验"""
    base_url = STORE_ENDPOINTS.get(store_id)
    if base_url is None:
        return False, f"400 Bad Request: 未知的门店标识 '{store_id}'"

    target_url = f"{base_url}?productId={int(product_id)}"
    check = validate_outbound_url(target_url)
    if not check.allowed:
        return False, f"403 Forbidden: {check.reason}"
    return True, f"200 OK: 准备向已校验节点 {check.resolved_ip} 发起受控请求 -> {target_url}"


if __name__ == "__main__":
    print("[案例1-推荐模式] 按业务 ID 查询受信任公网仓库端点:")
    print(" ", query_stock_by_store_id("store_shanghai", 6)[1])

    print("[案例2-协议白名单拦截] 非 HTTPS 协议请求:")
    print(" ", validate_outbound_url("http://stock.weliketoshop.net:8443/api/v1/stock").reason)

    print("[案例3-非白名单主机拦截] 未登记的目标主机:")
    print(" ", validate_outbound_url("https://loopback-service.local/status").reason)

    print("[案例4-解析歧义拦截] URL 权威段包含用户信息:")
    print(" ", validate_outbound_url("https://user@stock.weliketoshop.net:8443/api/v1/stock").reason)

    print("[案例5-解析后 IP 边界拦截] 即使主机名在白名单中，若解析到私有内网 IP 仍会被阻断:")
    print(" ", query_stock_by_store_id("store_beijing", 6)[1])
```

在本地终端执行 `python3 safe_outbound_guard.py`，输出如下：

```text
[案例1-推荐模式] 按业务 ID 查询受信任公网仓库端点:
  200 OK: 准备向已校验节点 93.184.216.34 发起受控请求 -> https://stock.weliketoshop.net:8443/api/v1/stock?productId=6
[案例2-协议白名单拦截] 非 HTTPS 协议请求:
  拒绝：协议 'http' 不在允许列表 ['https'] 中
[案例3-非白名单主机拦截] 未登记的目标主机:
  拒绝：目标主机 'loopback-service.local' 不在受信任白名单内
[案例4-解析歧义拦截] URL 权威段包含用户信息:
  拒绝：出站 URL 不允许携带内嵌用户信息段
[案例5-解析后 IP 边界拦截] 即使主机名在白名单中，若解析到私有内网 IP 仍会被阻断:
  403 Forbidden: 拒绝：主机 'cdn-partner.weliketoshop.net' 解析至受限非公网地址 10.0.12.8
```

可以看到，案例 5 中即便域名已登记在白名单内，但当其解析结果落入私网地址 `10.0.12.8` 时，第四层 IP 边界校验仍能及时阻断跨边界访问。

---

## 四、纵深防御架构与安全审计思路

构建稳健的出站请求防护需在设计、应用、网络与审计四个层面协同落地：

1. **消除客户端 URL 传递（根本解法）**：尽量重构接口，令前端只传受控业务 ID 或枚举码，由服务端查表映射固定后端地址。
2. **统一安全出站客户端**：全站收敛网络发包入口，强制执行标准 URL 解析、白名单校验、解析后公网 IP 锁定与禁用 3xx 自动重定向；云环境中为实例元数据服务强制启用令牌校验机制。
3. **网络出站过滤与零信任认证**：通过防火墙或出站代理限制服务器主动外联范围，并在内部管理面板与微服务间强制启用独立令牌或双向 TLS（mTLS）认证，打破“内网即免鉴权”假设。
4. **授权安全评估**：结合 **Burp Suite** 与 **Chrome DevTools** 盘点全部接收 URL、主机片段、Webhook 或消费 `Referer` 的端点，配合服务端出站审计日志核查异常外联。

> [!TIP]
> **逆向视角衔接**：审查前端打包代码中的 `fetch`/`axios` 封装层与后端路由定义时，注意区分“业务数据参数”与“目标路由参数”。凡发现客户端直接指定服务端下一步连接目标的设计，都应优先评估能否重构为服务端静态查表映射。

---

## 课后动手小练习

### 练习 1：架构重构——根治库存查询接口的 SSRF 风险

某接口定义为 `POST /product/stock`，请求体为 `stockApi=https://stock.weliketoshop.net:8443/check?productId=6&storeId=1`。请给出最彻底的架构改造方案并简述理由。

<details>
<summary>点击查看参考答案与解析</summary>

最彻底的方案是移除客户端传递 `stockApi` 完整 URL 的设计，改为仅提交受控业务标识（如 `productId=6&storeId=1`）。后端核验参数为合法白名单值后，由服务端从受信任配置映射出目标仓库 URL 发起内部查询，从源头消除客户端操控出站目标的可能。

</details>

### 练习 2：防御分析——为何“主机名白名单 + 自动跟随重定向”仍不安全？

某 Webhook 预览功能对初始 URL 实施了严格主机白名单，但后端 HTTP 客户端开启了 `follow_redirects=True`。请说明该配置的隐患及修复要点。

<details>
<summary>点击查看参考答案与解析</summary>

若白名单主机上存在开放重定向接口，其返回的 3xx 响应 `Location` 头可将请求导向非白名单地址（如内部服务或环回接口）。开启自动重定向会让底层 HTTP 库直接发起二次请求，绕过入口白名单与 IP 边界检查。修复要点是默认关闭自动重定向；确需跳转时，由应用手动拦截每一跳 `Location` 并重新送入完整白名单与公网 IP 校验流程。

</details>

### 练习 3：代码审计——指出以下出站检查函数的核心缺陷

```python
def fetch_preview(url: str):
    if "127.0.0.1" in url or "localhost" in url:
        raise ValueError("Forbidden host")
    return http_client.get(url)
```

<details>
<summary>点击查看参考答案与解析</summary>

主要存在三类缺陷：一是依赖脆弱的黑名单子串过滤，无法覆盖私网段、IPv6 环回地址及指向内网 IP 的域名解析；二是未限制协议、端口及 URL 用户信息段；三是未在 DNS 解析后校验目标 IP，也未禁用自动 3xx 重定向。应重构为白名单策略、解析后公网 IP 锁定校验、关闭自动跳转并配合网络层出站隔离。

</details>

<!-- NEXT_STEP_NAV_START -->
---

> ⬅️ 上一课：[WebSocket 协议逆向抓包与安全测试](./18-websockets.md) ｜ 📖 [本课目录](./README.md) ｜ ➡️ 下一课：[XML 外部实体处理机制与解析器安全加固](./20-xxe.md)
