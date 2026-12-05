# WebSocket 协议逆向抓包与安全测试（Testing for WebSockets security vulnerabilities）

> 📍 **当前位置**：[首页](../../README.md) › [🧭 通关向导](../../LEARNING-PATH.md) › [补充支线](../README.md) › [W.5 PortSwigger Web 安全实验室（32 专题）](./README.md) › 第 20 / 32 课

> | 项目 | 内容 |
> | :--- | :--- |
> | **所属阶段** | [补充支线：Web / JavaScript 逆向方向](../README.md) |
> | **所属课程** | [W.3 PortSwigger Web Security Academy（全 32 个官网专题）](./README.md)（第 18 / 32 课） |
> | **原课程直达** | [Testing for WebSockets security vulnerabilities — PortSwigger Web Security Academy](https://portswigger.net/web-security/websockets) |
> | **时长 / 章节范围** | PortSwigger 官网专题（完整覆盖 `WebSockets`、`Manipulating WebSocket traffic`、`Intercepting and modifying WebSocket messages`、`Replaying and generating new WebSocket messages`、`Manipulating WebSocket connections`、`WebSockets security vulnerabilities`、`Cross-site WebSocket hijacking (CSWSH)`、`How to secure a WebSocket connection` 与 `Find WebSocket vulnerabilities using Burp Suite`） |
> | **前置知识** | 熟悉 HTTP/1.1 请求响应与 Cookie 机制、浏览器同源策略（SOP）与 CORS 原理、Chrome DevTools (F12) 基础抓包与 Burp Suite Proxy / Repeater 使用 |
> | **资料溯源与严谨度标注** | 基于 PortSwigger Web Security Academy 官网专题正文与 RFC 6455 规范编写；文内零依赖 Python WebSocket 握手/帧清洗教学实验与 JavaScript Hook 脚本均已在本地 `Python 3.12` / `Node.js` 环境实测通过，授权靶场演练请通过官方 Web Security Academy 平台合法进行 |

---

## 本节学习目标

学完本课，你将能够：

1. 深入理解 **WebSocket（RFC 6455）** 的底层协议机制：清晰还原从 HTTP `101 Switching Protocols` 升级握手到长连接双向全双工数据帧传输的完整生命周期。
2. 掌握**浏览器端 JS 逆向与接口观察技巧**：能熟练使用 **Chrome DevTools (`Network → WS`)** 排查双向消息帧与 `Initiator` 调用链，并编写无侵入的 `window.WebSocket` Proxy Hook 脚本实时追踪前端消息序列化、加解密与发包调用栈。
3. 熟练运用 **Burp Suite** 对 WebSocket 流量执行全链路测试：掌握 Proxy 双向拦截、Repeater 任意方向消息重放/伪造，以及修改初始 HTTP 握手请求重建隧道的完整工作流。
4. 系统辨析 WebSocket 三大核心安全风险：**消息内容操纵漏洞（前端过滤绕过 / XSS / 注入 / 越权）**、**握手阶段操纵漏洞**与**跨站 WebSocket 劫持（CSWSH）**，理解为何 CORS 无法保护 WebSocket。
5. 能在本地运行 RFC 6455 教学服务器复现安全校验逻辑，并落地生产级 WebSocket 加固方案（`wss://`、`Origin` 严格白名单、一次性握手令牌、双向输入清洗与细粒度鉴权）。

---

## 核心英文术语对照表

| 英文术语 | 中文含义 | 本课核心理解 |
| :--- | :--- | :--- |
| **WebSocket (RFC 6455)** | WebSocket 全双工通信协议 | 基于单个 TCP 长连接实现浏览器与服务端双向异步实时通信的应用层协议，广泛应用于聊天、行情推送与实时协作 |
| **HTTP Upgrade Handshake** | HTTP 协议升级握手 | WebSocket 连接建立的初始步骤：客户端发送带 `Upgrade: websocket` 头的 HTTP/1.1 请求，服务端返回 `101` 完成协议切换 |
| **`101 Switching Protocols`** | 切换协议状态码 | 服务端同意将当前 HTTP 连接升级为 WebSocket 长连接时返回的标准响应状态码 |
| **`ws://` / `wss://`** | 明文 / TLS 加密 WebSocket 协议 | `ws://` 对应明文 HTTP，存在中间人窃听与篡改风险；生产环境必须强制使用基于 TLS 加密的 `wss://` |
| **Full-Duplex Communication** | 全双工双向通信 | 连接建立后，客户端与服务端可在任意时刻独立主动推送消息帧，不再受传统 HTTP“一问一答”模式束缚 |
| **WebSocket Frame & Masking** | WebSocket 数据帧与掩码 | 协议升级后的数据传输单元；RFC 6455 规定客户端发往服务端的帧必须使用 4 字节随机密钥异或掩码（Mask），服务端下发帧则不掩码 |
| **`Sec-WebSocket-Key` / `Accept`** | 握手挑战键与确认值 | 用于防误连普通 HTTP 服务器的协议校验字段：服务端将 Key 拼接固定 GUID 后计算 SHA-1 再做 Base64 返回 |
| **`Origin` Header** | 来源请求头 | 浏览器在发起 WebSocket 握手时自动附加且前端 JS 无法篡改的页面源头标识，是服务端防范跨站劫持的核心依据 |
| **CSWSH (Cross-Site WebSocket Hijacking)** | 跨站 WebSocket 劫持 | 类似 CSRF 但危害更高的跨站漏洞：当握手仅靠 Cookie 认证且不校验 `Origin` 时，第三方页面可建立双向隧道并读取服务端推送的敏感数据 |
| **Burp WebSockets History** | Burp WebSocket 历史记录面板 | Burp Proxy 中专门按时间顺序展示所有经由代理的双向 WebSocket 消息帧（含方向、长度、原始载荷）的视图 |
| **WebSocket Interception Rules** | WebSocket 拦截规则 | Burp Proxy 设置项，允许测试人员分别开启或关闭“客户端到服务端”与“服务端到客户端”两个方向的实时断点拦截 |
| **Client-Side Filtering Bypass** | 客户端过滤绕过 | 当安全编码或敏感词检查仅写在浏览器前端 JS 中时，攻击者通过代理拦截或直接重放帧即可绕过前端约束直达服务端 |

---

## 一、WebSocket 协议底层原理与 HTTP 升级握手（What are WebSockets?）

### 1.1 为什么现代 Web 应用广泛采用 WebSocket？

传统的 HTTP/1.1 是典型的**半双工请求—响应模型**：只能由浏览器主动发请求，服务端才能回响应。为了实现在线聊天室、实时股票行情、协作白板、网页游戏同步或流式 AI 输出，早期应用不得不采用高频短轮询（Polling），带来巨大的 HTTP 头部冗余与延迟。

**WebSocket（RFC 6455）** 解决了这一瓶颈：它借道标准 HTTP 端口（`80` / `443`）发起一次轻量级的**HTTP 升级握手（Upgrade Handshake）**；握手成功后，底层的同一条 TCP 连接立即切换为二进制帧协议，双方可以随时、低开销、异步地双向推送文本（JSON / 普通字符串）或二进制数据（Protobuf / MessagePack / ArrayBuffer）。

### 1.2 从 HTTP 升级到全双工帧的完整时序

```mermaid
sequenceDiagram
    participant B as 浏览器前端 JS
    participant S as WebSocket 服务端
    B->>S: 1. HTTP GET /chat (Upgrade: websocket, Origin, Cookie, Sec-WebSocket-Key)
    Note right of S: 校验 Origin 白名单、会话凭证与一次性 WS Ticket
    S-->>B: 2. HTTP/1.1 101 Switching Protocols (Upgrade: websocket, Sec-WebSocket-Accept)
    Note over B,S: TCP 连接持久化，改用 RFC 6455 双向数据帧通信
    B->>S: 3. 客户端上行帧（Masked 文本或二进制消息）
    S-->>B: 4. 服务端下行推送帧（Unmasked 实时广播或业务回包）
    B->>S: 5. Close Frame (Opcode 0x8) 优雅关闭连接
```

让我们近距离观察一次真实的 HTTP 升级握手报文（在 Chrome DevTools 或 Burp HTTP History 中看到的正是这段报文）：

**客户端发起升级请求**：

```http
GET /chat HTTP/1.1
Host: vulnerable-demo.example
Upgrade: websocket
Connection: Upgrade
Origin: https://vulnerable-demo.example
Cookie: session=eyJhbGciOi...
Sec-WebSocket-Key: dGhlIHNhbXBsZSBub25jZQ==
Sec-WebSocket-Version: 13
```

**服务端确认升级响应**：

```http
HTTP/1.1 101 Switching Protocols
Upgrade: websocket
Connection: Upgrade
Sec-WebSocket-Accept: s3pPLMBiTxaQ9kYGzzhZRbK+xOo=
```

其中 `Sec-WebSocket-Accept` 的计算遵循 RFC 6455 确定性公式（**注意：它不是加密认证机制，仅用于确认对端确实理解 WebSocket 协议**）：

```text
Sec-WebSocket-Accept = Base64( SHA-1( Sec-WebSocket-Key + "258EAFA5-E914-47DA-95CA-C5AB0DC85B11" ) )
```

### 1.3 RFC 6455 数据帧二进制结构速览

升级完成后，每一条消息都封装在紧凑的二进制帧中（在做底层抓包、编写协议解析器或逆向自定义二进制 WS 接口时必须熟悉此结构）：

```text
 0                   1                   2                   3
 0 1 2 3 4 5 6 7 8 9 0 1 2 3 4 5 6 7 8 9 0 1 2 3 4 5 6 7 8 9 0 1
+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+
|F|R|R|R| opcode|M| Payload len |    Extended payload length    |
|I|S|S|S|  (4)  |A|     (7)     |       (16 或 64 位，按需)      |
|N|V|V|V|       |S|             |                               |
| |1|2|3|       |K|             |                               |
+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+
|     Masking-key (仅当 MASK=1 时存在，固定 4 字节，客户端上行必带)  |
+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+
|                     Payload Data (实际消息载荷)                |
+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+

常用 Opcode 说明：
  0x1 = UTF-8 文本帧（JSON、聊天内容最常见）
  0x2 = 二进制帧（Protobuf、zlib 压缩流、自定义加密包）
  0x8 = 关闭帧 (Close)  |  0x9 = Ping  |  0xA = Pong
```

**PortSwigger 强调的核心安全认知**：
> WebSocket 并不是某种自带免疫力的“神秘新通道”。由于它承载着与普通 HTTP 完全相同的用户交互与敏感数据传输，**几乎所有出现在传统 HTTP 中的安全漏洞（XSS、SQL 注入、越权 IDOR、反序列化、XXE、业务逻辑缺陷），都会原封不动地出现在 WebSocket 消息处理链路中**；不仅如此，它独特的 HTTP 握手与长连接特性，还会衍生出跨站劫持（CSWSH）等专属风险。

---

## 二、浏览器端 JS 逆向观察与接口抓包（Chrome DevTools & JS Hook）

在 Web / JavaScript 逆向分析与安全评估中，面对实时通信站点，动手的第一步往往不是盲猜接口，而是先在**浏览器端看清 WebSocket 的建立时机、消息格式与前端加密/编码调用链**。

### 2.1 Chrome DevTools `Network → WS` 面板深度用法

1. 按 `F12` 打开 Chrome DevTools，切换到 **`Network`** 面板，勾选 **`Preserve log`**（防止页面跳转清空连接记录），在过滤栏点击 **`WS`**。
2. 刷新页面或触发实时业务（例如打开在线客服聊天窗口），请求列表中会出现一条状态码为 **`101`** 的记录（如 `chat`）。
3. 点击该条目，重点查看四个子标签页：
   - **`Headers`**：检查握手阶段的 `Request URL`（确认是 `ws://` 还是 `wss://`，留意 URL 查询参数中是否携带 `token` / `ticket` / `sign`）、`Origin`、`Cookie` 以及服务端是否返回了 `Sec-WebSocket-Protocol` 子协议头。
   - **`Messages`**：实时查看连接建立后的每一条双向帧：
     - 绿色向上箭头 `↑` 表示**客户端发往服务端**的消息；
     - 红色/白色向下箭头 `↓` 表示**服务端推给客户端**的消息；
     - 点击任意一行，下方预览窗口支持自动格式化 JSON；如果是二进制帧（`Binary Message`），可切换查看十六进制与 UTF-8 / Base64 表示。
   - **`Initiator`**：精准展示创建该 `new WebSocket(...)` 实例的完整 JavaScript 调用栈，点击最顶层业务文件行号即可直接跳到 **`Sources`** 面板源码位置。

### 2.2 控制台无侵入 Hook `window.WebSocket`（逆向追参利器）

很多现代站点不会在 WebSocket 里直接发裸 JSON，而是在调用 `ws.send()` 之前对消息进行**签名、AES 加密、zlib 压缩或 Protobuf 编码**。如果你只在 DevTools `Messages` 面板里看密文或二进制字节流，很难知道它们是由哪段代码生成的。

此时，可以在页面加载前（配合 **Local Overrides** 或 DevTools **Snippets** 在首行断点处注入）运行下面这段标准的无侵入 `WebSocket` Hook 脚本，实时截获双向消息并打印**完整发包调用栈（Call Stack）**：

```javascript
(() => {
  // 1. 备份原生 WebSocket 构造函数与原型上的 send 方法，避免重复挂载导致递归栈溢出
  const NativeWebSocket = window.WebSocket;
  const nativeSend = NativeWebSocket.prototype.send;

  // 2. Hook 出站发包方法（浏览器 -> 服务端），捕获载荷与完整调用栈
  NativeWebSocket.prototype.send = function (data) {
    console.groupCollapsed(`[WS-Hook >>> 发送] ${this.url}`);
    if (typeof data === "string") {
      console.log("文本帧内容:", data);
    } else if (data instanceof ArrayBuffer || ArrayBuffer.isView(data)) {
      const bytes =
        data instanceof ArrayBuffer
          ? new Uint8Array(data)
          : new Uint8Array(data.buffer, data.byteOffset, data.byteLength);
      // 输出前 32 字节的十六进制预览，便于识别魔数（如 78 9c 代表 zlib 压缩）
      const hexPreview = Array.from(bytes.slice(0, 32))
        .map((b) => b.toString(16).padStart(2, "0"))
        .join(" ");
      console.log(`二进制帧 (${bytes.length} bytes) 前32字节:`, hexPreview);
    } else {
      console.log("其他类型载荷:", data);
    }
    // 关键逆向步骤：打印完整调用栈，顺藤摸瓜定位加密/签名/Protobuf 编码函数
    console.trace("发包调用栈 (Call Stack)");
    console.groupEnd();

    // 透传执行原生 send，保持页面业务完全正常
    return nativeSend.apply(this, arguments);
  };

  // 3. 用 ES6 Proxy 包装构造函数，自动监听新建连接的入站推送与关闭事件
  window.WebSocket = new Proxy(NativeWebSocket, {
    construct(target, args) {
      // 使用 new target(...args) 避免部分浏览器 WebIDL 构造校验异常，同时保留 instanceof 语义
      const wsInstance = new target(...args);
      console.log(
        `[WS-Hook +++ 建立连接] URL: ${args[0]}`,
        args[1] ? `子协议: ${args[1]}` : ""
      );

      wsInstance.addEventListener("message", (event) => {
        console.log(`[WS-Hook <<< 接收] ${wsInstance.url}:`, event.data);
      });

      wsInstance.addEventListener("close", (event) => {
        console.log(
          `[WS-Hook --- 连接关闭] ${wsInstance.url} code=${event.code} reason=${event.reason}`
        );
      });
      return wsInstance;
    },
  });

  console.log("[WS-Hook] 已激活：将在控制台实时输出双向 WebSocket 帧与发包调用栈");
})();
```

> [!TIP]
> **逆向视角衔接**：当你通过 `console.trace()` 定位到调用 `ws.send(encodedBytes)` 的外层业务函数后，可以在 Hook 函数里加一行**条件断点**（例如 `if (typeof data === "string" && data.includes("chat")) debugger;`）。代码命中断点停下后，直接在 DevTools 右侧 **`Call Stack`** 向上回溯 1–2 层栈帧，检查 **`Scope`** 中的局部变量，通常就能直接看到加密、签名或序列化之前的**原始明文 JSON 对象**，大幅节省硬啃混淆代码的时间。

---

## 三、使用 Burp Suite 操控 WebSocket 流量与连接（Manipulating WebSocket traffic）

相比 Chrome DevTools 侧重“只读观察”，**Burp Suite** 允许安全测试人员在合法授权评估中对 WebSocket 通信执行**实时篡改、任意方向重放与底层握手重连**。PortSwigger 官方将核心操作拆分为三大工作流：

### 3.1 实时拦截与修改双向消息（Intercepting and modifying WebSocket messages）

1. 打开 Burp 内置浏览器，正常操作目标应用的实时功能（例如发送一条演示消息），在 **`Proxy → WebSockets history`** 标签页中确认出现了对应连接与消息记录。
2. 切换到 **`Proxy → Intercept`** 标签页，确保 **`Intercept is on`** 处于开启状态。
3. 当浏览器发送或服务端推送下一条 WebSocket 消息时，Burp 会暂停该帧并将其展示在拦截窗口中；你可以直接修改 JSON 字段、HTML 特殊字符或业务参数，随后点击 **`Forward`** 放行。
4. **精细控制拦截方向**：在 Burp 的 **`Settings → Tools → Proxy → WebSocket interception rules`** 中，可以独立勾选：
   - `Intercept client-to-server messages`（拦截浏览器发出的上行帧，适合测试服务端输入校验与前端过滤绕过）；
   - `Intercept server-to-client messages`（拦截服务端发回的下行帧，适合测试浏览器前端 JS 在渲染服务端推送消息时是否存在 DOM XSS 缺陷）。

### 3.2 重放与伪造单条消息（Replaying and generating new WebSocket messages）

单次实时拦截不利于反复微调测试载荷，因此深度测试应切换到 **Burp Repeater**：
1. 在 `Proxy → WebSockets history` 或 `Intercept` 面板中右键任意一条消息，选择 **`Send to Repeater`**。
2. 在 Repeater 窗口中，你可以任意编辑消息文本，并随时点击 **`Send`** 重复发送。
3. **双向投递能力**：Repeater 允许你选择发送方向——不仅能 `To server`（发给服务端测试接口逻辑），也能 `To client`（主动向当前浏览器页面注入模拟的服务端推送帧，检验前端渲染代码是否安全）。
4. **独立会话历史**：Repeater 界面内置 **`History`** 列表，会同时记录你手动构造发送的帧以及浏览器/服务端在同一条 WebSocket 连接上正常交互的帧；选中历史中任意一条右键 **`Edit and resend`** 即可快速复用。

### 3.3 操控底层 WebSocket 握手与重连（Manipulating WebSocket connections）

很多时候，服务端在检测到非法消息后会主动断开（Close）当前 WebSocket 连接，或者我们需要测试**握手阶段（HTTP Upgrade）**的安全校验（如修改 `Origin`、`Cookie`、`X-Forwarded-For` 或路径参数）。此时在 Burp Repeater 中操作非常直观：
1. 点击当前 WebSocket 标签页顶部连接栏右侧的**铅笔图标（或 Reconnect / Clone 按钮）**，选择 **`Clone`** 或 **`Edit`**。
2. Burp 会弹出初始 HTTP 升级握手报文的完整编辑器，你可以自由修改任意 HTTP Header（例如去掉 `Origin`、修改 `Cookie` 为另一测试账号凭证、添加或更改代理头），然后点击 **`Connect`** 建立全新的 WebSocket 隧道并继续收发帧。

---

## 四、WebSocket 三大核心安全风险与本地可复现教学实验

### 4.1 风险一：操控 WebSocket 消息内容引发的漏洞（Manipulating WebSocket messages）

最经典的一类缺陷源于**“客户端做了转义，服务端却完全信任客户端发来的帧”**：
- **前端 HTML 编码绕过与 XSS**：假设聊天页面在调用 `ws.send()` 前，前端 JS 贴心地把用户输入里的 `<` 和 `>` 转义成了 `&lt;`、`&gt;`；但服务端直接原样广播并持久化收到的消息，其他用户浏览器又通过不安全的 `innerHTML` 将消息写入 DOM。此时只要在 Burp Proxy 中拦截上行帧（或在 Repeater 重放），直接把 `&lt;` 改回原始字符，前端防线就形同虚设。
- **服务端脆弱黑名单与混淆绕过**：如果服务端仅依赖简单的关键词黑名单（例如拦截包含 `<script>` 或特定事件名的消息），往往存在大小写变体、替代标签/事件或协议编码差异等解析缝隙（这也与本课程第 1 课 `Essential skills` 的编码解析差异一脉相承）。
- **注入与越权（SQLi / IDOR / Broken Access Control）**：如果客户端发出的 JSON 帧形如 `{"action": "fetch_history", "room_id": 1002, "user_id": 42}`，而服务端直接信任帧内的 `user_id` 或将字段拼接进 SQL 查询，就极易触发对象级越权访问或数据库注入。

### 4.2 风险二：操控 WebSocket 握手请求引发的漏洞（Manipulating the WebSocket handshake）

WebSocket 的起点是一次标准的 HTTP 请求，因此握手阶段同样继承了全部 HTTP 层的安全隐患：
- **依赖不可信 HTTP 头部做限流或封禁**：在 PortSwigger 经典教学场景中，某些服务端检测到异常消息后会封禁客户端 IP 并断开连接；但如果服务端错误地信任客户端可控的 **`X-Forwarded-For`** 请求头来识别来源 IP，则在 Burp Repeater 重新建立握手连接时修改该头部值，即可绕过基于 IP 的临时封禁策略。
- **会话状态与握手脱节**：许多应用只在 HTTP Upgrade 握手那一刻校验一次用户登录态与角色权限，随后将 `user_id` 缓存在内存里的长连接对象中。一旦该用户在另一端点击“退出登录”、修改密码或被管理员撤销权限，如果服务端没有主动通知并关闭其名下所有活跃 WebSocket 连接，旧连接将长期保留已失效的高权限会话。

### 4.3 风险三：跨站 WebSocket 劫持（Cross-Site WebSocket Hijacking, CSWSH）

**CSWSH** 是 WebSocket 领域最具代表性、也最容易被开发者忽视的高危漏洞。理解它的关键在于牢记一条浏览器底层铁律：

> **浏览器的同源策略（SOP）与 CORS 机制并不阻止跨源发起 WebSocket 连接，也不阻止跨源页面读取 WebSocket 服务端推送回来的数据！**

为什么会这样？因为普通 `fetch()` / `XMLHttpRequest` 受 CORS 响应头 `Access-Control-Allow-Origin` 严格约束——即使请求发了出去，如果服务端没明确放行，浏览器也会拒绝把响应正文交给第三方 JS 读取。然而，**WebSocket 协议在设计上并不检查任何 CORS 响应头**：
1. 任意第三方网页只要执行 `const ws = new WebSocket("wss://target.example/chat")`，浏览器就会向 `target.example` 发起 HTTP Upgrade 握手。
2. 如果目标站点依赖 Cookie 认证且该 Cookie 满足跨站携带条件（如设置了 `SameSite=None; Secure`，或处于同站子域上下文/旧版浏览器环境），浏览器会**自动附带受害者的会话 Cookie**。
3. 如果目标服务端**既没有严格校验 `Origin` 请求头，也没有在握手时要求不可预测的一次性抗 CSRF 令牌**，服务端就会返回 `101 Switching Protocols`。
4. 至此，第三方页面成功拥有了一条**携带受害者真实身份的双向加密隧道**：不仅能以受害者名义发送操作指令，还能通过 `ws.onmessage` **完整窃取服务端推送的一切敏感历史消息与实时事件**！

```mermaid
flowchart LR
    E["第三方恶意页面（跨源 Origin）"] --> W["浏览器执行 new WebSocket 发起握手"]
    W --> C["自动附带目标站点 Cookie（未受 CORS 阻拦）"]
    C --> S["目标服务端未校验 Origin 且无一次性 Ticket"]
    S --> U["返回 101 Switching Protocols 建立长连接"]
    U --> L["第三方页面可双向发包并经 onmessage 读取敏感推送"]
```

下面用一张对比表厘清 **CSWSH 与传统 CSRF 的差异**：

| 对比维度 | 传统跨站请求伪造（CSRF） | 跨站 WebSocket 劫持（CSWSH） |
| :--- | :--- | :--- |
| **通信方向** | 绝大多数情况下为**单向盲打**（只能触发操作，受 SOP/CORS 限制无法读取响应） | **双向全双工通信**（既能以受害者身份发送指令，又能实时读取全部服务端推送数据） |
| **CORS 是否提供读保护** | **提供**：未配置宽泛 CORS 时，第三方脚本无法读取 HTTP 响应体 | **完全不提供**：浏览器不会对 WebSocket 响应校验 `Access-Control-Allow-Origin` |
| **触发核心前置条件** | 仅靠 Cookie 认证 + 缺少 CSRF Token / `SameSite` 保护 | 握手仅靠 Cookie（或其他隐式凭证）认证 + **未校验 `Origin` 白名单** + 缺少一次性握手令牌 |
| **典型危害** | 篡改用户设置、发起非授权单次操作 | 窃取全量私密聊天记录、泄露实时业务令牌、持续冒充受害者执行任意长连接操作 |

### 4.4 本地零依赖实测实验：RFC 6455 安全握手校验与服务端帧清洗

为了让你彻底看清 `Sec-WebSocket-Accept` 握手运算、`Origin` 严格白名单拦截 CSWSH、一次性握手令牌校验以及服务端 HTML 安全清洗的真实运行过程，下面提供一个**纯 Python 3 标准库实现的本地教学实验脚本**（严格绑定 `127.0.0.1` 随机端口，运行完毕自动清理退出）：

```python
import base64
import hashlib
import html
import json
import os
import socket
import struct
import threading

# RFC 6455 规范固定魔数 GUID，用于计算 Sec-WebSocket-Accept
WS_GUID = "258EAFA5-E914-47DA-95CA-C5AB0DC85B11"
# 允许建立 WebSocket 连接的精确源白名单（禁止使用前缀/后缀模糊匹配）
ALLOWED_ORIGINS = {"https://app.example.test", "http://127.0.0.1:8080"}
# 演示用一次性握手令牌集合（生产环境应绑定用户 SessionID、设短 TTL 并在校验成功后立即销毁）
VALID_TICKETS = {"ws_tk_8f3e9b1c2d4a"}


def compute_ws_accept(sec_key: str) -> str:
    """按 RFC 6455 规范计算 Sec-WebSocket-Accept 响应头值"""
    digest = hashlib.sha1((sec_key.strip() + WS_GUID).encode("ascii")).digest()
    return base64.b64encode(digest).decode("ascii")


def encode_ws_frame(payload: bytes, masked: bool = False) -> bytes:
    """将 UTF-8 字节串封装为 RFC 6455 文本帧（FIN=1, Opcode=0x1）"""
    header = bytearray()
    header.append(0x81)
    length = len(payload)
    mask_bit = 0x80 if masked else 0x00

    if length < 126:
        header.append(mask_bit | length)
    elif length < 65536:
        header.append(mask_bit | 126)
        header.extend(struct.pack("!H", length))
    else:
        header.append(mask_bit | 127)
        header.extend(struct.pack("!Q", length))

    if masked:
        # RFC 6455 要求客户端发往服务端的帧必须携带 4 字节随机掩码并逐字节异或
        mask_key = os.urandom(4)
        header.extend(mask_key)
        masked_data = bytes(b ^ mask_key[i % 4] for i, b in enumerate(payload))
        return bytes(header) + masked_data
    return bytes(header) + payload


def decode_ws_frame(conn: socket.socket) -> str:
    """解析单条 RFC 6455 文本帧（演示用精简实现）"""
    first_two = conn.recv(2)
    if len(first_two) < 2:
        return ""
    masked = bool(first_two[1] & 0x80)
    length = first_two[1] & 0x7F
    if length == 126:
        length = struct.unpack("!H", conn.recv(2))[0]
    elif length == 127:
        length = struct.unpack("!Q", conn.recv(8))[0]

    mask_key = conn.recv(4) if masked else b""
    data = b""
    while len(data) < length:
        chunk = conn.recv(length - len(data))
        if not chunk:
            break
        data += chunk

    if masked:
        data = bytes(b ^ mask_key[i % 4] for i, b in enumerate(data))
    return data.decode("utf-8", errors="replace")


def parse_http_headers(raw_request: str) -> tuple[str, dict[str, str]]:
    """提取 HTTP 握手请求路径与小写键名的请求头字典"""
    lines = raw_request.split("\r\n")
    parts = lines[0].split(" ")
    path = parts[1] if len(parts) >= 2 else "/"
    headers = {}
    for line in lines[1:]:
        if ":" in line:
            k, v = line.split(":", 1)
            headers[k.strip().lower()] = v.strip()
    return path, headers


def handle_client(conn: socket.socket) -> None:
    """加固后的本地 WebSocket 教学服务端处理逻辑"""
    try:
        raw_req = conn.recv(4096).decode("utf-8", errors="replace")
        path, headers = parse_http_headers(raw_req)

        # 防线 1：严格白名单校验 Origin，阻断跨站 WebSocket 劫持 (CSWSH)
        origin = headers.get("origin", "")
        if origin not in ALLOWED_ORIGINS:
            conn.sendall(
                b"HTTP/1.1 403 Forbidden\r\n"
                b"Content-Type: text/plain\r\n"
                b"Connection: close\r\n\r\n"
                b"Blocked: Untrusted Origin header\n"
            )
            return

        # 防线 2：校验一次性握手令牌（防止仅靠隐式 Cookie 建立跨站连接）
        ticket = ""
        if "ticket=" in path:
            ticket = path.split("ticket=", 1)[1].split("&", 1)[0]
        if ticket not in VALID_TICKETS:
            conn.sendall(
                b"HTTP/1.1 401 Unauthorized\r\n"
                b"Content-Type: text/plain\r\n"
                b"Connection: close\r\n\r\n"
                b"Blocked: Missing or invalid one-time WS ticket\n"
            )
            return
        # 生产环境应立即消耗该一次性令牌，防止重放：VALID_TICKETS.discard(ticket)

        # 防线 3：计算 RFC 6455 Sec-WebSocket-Accept 完成 101 协议升级
        accept_val = compute_ws_accept(headers.get("sec-websocket-key", ""))
        resp = (
            "HTTP/1.1 101 Switching Protocols\r\n"
            "Upgrade: websocket\r\n"
            "Connection: Upgrade\r\n"
            f"Sec-WebSocket-Accept: {accept_val}\r\n\r\n"
        )
        conn.sendall(resp.encode("ascii"))

        # 防线 4：将上行消息视为完全不可信输入，在服务端执行安全转义与结构校验
        incoming = decode_ws_frame(conn)
        msg_obj = json.loads(incoming)
        raw_text = str(msg_obj.get("message", ""))
        safe_text = html.escape(raw_text, quote=True)

        reply = json.dumps(
            {"status": "ok", "sanitized_message": safe_text}, ensure_ascii=False
        )
        conn.sendall(encode_ws_frame(reply.encode("utf-8"), masked=False))
    finally:
        conn.close()


def run_ws_client_test(port: int, origin: str, path: str, msg_text: str | None = None):
    """本地测试客户端：模拟不同 Origin 与凭证组合的 RFC 6455 握手与帧通信"""
    sock = socket.create_connection(("127.0.0.1", port), timeout=3)
    try:
        ws_key = base64.b64encode(os.urandom(16)).decode("ascii")
        handshake = (
            f"GET {path} HTTP/1.1\r\n"
            f"Host: 127.0.0.1:{port}\r\n"
            "Upgrade: websocket\r\n"
            "Connection: Upgrade\r\n"
            f"Origin: {origin}\r\n"
            "Cookie: session=demo_user_cookie\r\n"
            f"Sec-WebSocket-Key: {ws_key}\r\n"
            "Sec-WebSocket-Version: 13\r\n\r\n"
        )
        sock.sendall(handshake.encode("ascii"))
        resp_raw = sock.recv(4096).decode("utf-8", errors="replace")
        status_line = resp_raw.split("\r\n", 1)[0]
        print(f"[测试] Origin={origin} | Path={path}")
        print(f"  -> 握手响应: {status_line}")

        if "101 Switching Protocols" in status_line and msg_text is not None:
            # 校验服务端返回的 Sec-WebSocket-Accept 是否严格符合协议
            expected_accept = compute_ws_accept(ws_key)
            _, resp_headers = parse_http_headers(resp_raw)
            assert resp_headers.get("sec-websocket-accept") == expected_accept

            payload = json.dumps({"message": msg_text}).encode("utf-8")
            sock.sendall(encode_ws_frame(payload, masked=True))
            reply = decode_ws_frame(sock)
            print(f"  -> 发送载荷: {payload.decode('utf-8')}")
            print(f"  -> 服务端安全清洗后回显: {reply}")
    finally:
        sock.close()


if __name__ == "__main__":
    srv = socket.socket(socket.AF_INET, socket.SOCK_STREAM)
    srv.setsockopt(socket.SOL_SOCKET, socket.SO_REUSEADDR, 1)
    srv.bind(("127.0.0.1", 0))
    srv.listen(5)
    port = srv.getsockname()[1]

    stop_event = threading.Event()

    def serve():
        srv.settimeout(0.5)
        while not stop_event.is_set():
            try:
                client_conn, _ = srv.accept()
                handle_client(client_conn)
            except TimeoutError:
                continue

    t = threading.Thread(target=serve, daemon=True)
    t.start()

    try:
        # 场景 1：第三方恶意站点发起跨站握手（CSWSH 场景） -> 被 Origin 白名单阻断
        run_ws_client_test(
            port, "https://untrusted-site.example", "/chat?ticket=ws_tk_8f3e9b1c2d4a"
        )
        # 场景 2：Origin 合法但缺少一次性握手令牌 -> 被 401 阻断
        run_ws_client_test(port, "https://app.example.test", "/chat")
        # 场景 3：合法 Origin + 合法令牌，测试含 HTML 特殊字符载荷的服务端转义
        run_ws_client_test(
            port,
            "https://app.example.test",
            "/chat?ticket=ws_tk_8f3e9b1c2d4a",
            msg_text='Hello <img src=x onerror="demo()">',
        )
    finally:
        stop_event.set()
        t.join(timeout=2)
        srv.close()
```

**实测终端输出示例**：

```text
[测试] Origin=https://untrusted-site.example | Path=/chat?ticket=ws_tk_8f3e9b1c2d4a
  -> 握手响应: HTTP/1.1 403 Forbidden
[测试] Origin=https://app.example.test | Path=/chat
  -> 握手响应: HTTP/1.1 401 Unauthorized
[测试] Origin=https://app.example.test | Path=/chat?ticket=ws_tk_8f3e9b1c2d4a
  -> 握手响应: HTTP/1.1 101 Switching Protocols
  -> 发送载荷: {"message": "Hello <img src=x onerror=\"demo()\">"}
  -> 服务端安全清洗后回显: {"status": "ok", "sanitized_message": "Hello &lt;img src=x onerror=&quot;demo()&quot;&gt;"}
```

> [!WARNING]
> **常见坑点与避坑指南**：
> 1. **切勿以为“服务端没配置 CORS 头就能防跨站 WebSocket”**：CORS 响应头对 WebSocket 完全无效！即使你的站点对所有普通 API 都实施了最严格的同源策略，只要 WebSocket 握手端点漏掉了 `Origin` 校验，依然可能被 CSWSH 劫持并读取全部推送数据。
> 2. **警惕脆弱的 `Origin` 字符串子串匹配**：部分开发者会写 `if "example.com" in origin:` 或 `origin.startswith("https://example.com")`，这会被 `https://example.com.attacker.test` 或 `https://evil-example.com` 轻易绕过！必须解析为规范化的 `(scheme, host, port)` 三元组后执行**精确白名单集合比对**。
> 3. **切勿在长连接里遗忘会话撤销与权限复检**：用户修改密码、点击登出或权限降级后，服务端必须按 `session_id` 索引并主动 `close()` 其名下所有活跃 WebSocket 连接；同时对每条涉及具体资源（房间号、订单号、私有文档 ID）的消息帧执行**逐条对象级权限校验**。

---

## 五、WebSocket 安全加固纵深清单与自动化审计（How to secure a WebSocket connection）

结合 PortSwigger 官方安全建议与现代后端工程实践，保护 WebSocket 通信应落实以下六层纵深防线：

1. **全链路强制加密（`wss://`）**：
   始终在 HTTPS 页面中通过 `wss://` 建立连接，防止局域网/公网中间人窃听或注入伪造帧；同时禁用明文 `ws://` 监听或强制在网关层升级跳转。
2. **握手阶段严格校验 `Origin` 精确白名单**：
   在应用层或反向代理层校验握手请求中的 `Origin` 头（例如 Nginx 配置精确映射或在后端框架的 `verifyClient` / `check_origin` 回调中比对白名单集合），拒绝空 `Origin` 或非预期源发起的浏览器握手。
3. **引入短期一次性握手令牌（Short-lived WS Ticket / Anti-CSRF Token）**：
   不要仅依赖 Cookie 认证 WebSocket 握手：
   - 前端先通过受同源策略与 CSRF 保护的常规 HTTPS 接口（如 `POST /api/ws-ticket`）申请一个高熵随机、有效期仅 15–30 秒且绑定当前用户会话的一次性 `ticket`；
   - 浏览器建立连接后（通过握手查询参数或连接后首条认证帧提交 `ticket`），服务端验证通过并**立即销毁该令牌**，同时保持会话 Cookie 具备 `HttpOnly; Secure; SameSite=Lax`（或 `Strict`）。
   - *注意日志脱敏*：若将短效 `ticket` 放在 URL Query 中，应配置网关访问日志对 `ticket` 参数进行掩码脱敏，并确保令牌一次即毁、过期极短。
4. **将双向所有消息一律视为不可信外部输入**：
   - **服务端侧**：对客户端发来的每一条帧执行严格的 JSON Schema 类型/长度校验、数据库参数化查询与上下文输出转义；绝不依赖前端 JS 做唯一的安全过滤。
   - **客户端侧**：前端在 `ws.onmessage` 回调中渲染服务端推送数据时，优先使用 **`element.textContent`** 而非 `innerHTML` / `outerHTML` / `eval`，从根源上阻断经由 WebSocket 通道投递的 DOM XSS。
5. **连接级与帧级资源限额（防范 DoS）**：
   设置单帧最大载荷上限（如 `max_message_size = 64 KB`）、单用户最大并发连接数、消息频率限制（Rate Limiting）以及空闲心跳超时（Ping/Pong Timeout），防止超大帧耗尽服务端内存。
6. **结合 Burp Suite 开展持续安全回归测试（Find WebSocket vulnerabilities using Burp Suite）**：
   在迭代上线前的授权评估中，使用 Burp Proxy 完整遍历所有实时功能，核查 `WebSockets history` 中每条消息的参数归属与编码形态；使用 Burp Repeater 测试修改 `Origin` 重连握手是否被明确返回 `403`，以及重放越权/畸形帧时服务端是否能稳定拦截并返回安全错误码。

> [!TIP]
> **接口审计视角衔接**：在大型单页应用（SPA）或微前端架构中，WebSocket 往往只是整个实时通信体系的“传输管道”，上层可能还封装了 **Socket.IO**、**STOMP**、**GraphQL Subscriptions** 或 **SignalR** 等子协议。在 Burp `WebSockets history` 中你会看到类似 `42["chat_msg", {...}]`（Socket.IO 事件帧）或 `{"type":"subscribe","payload":{"query":"..."}}`（GraphQL 订阅帧）的报文结构。分析这类子协议时，方法论完全不变：同样先查握手阶段是否防 CSWSH，再逐类审计每一个事件名（Event Type）与订阅载荷对应的后端鉴权与输入处理逻辑。

---

## 课后动手小练习

### 练习 1：排查“看似严密”的 `Origin` 校验缺陷

某实时协作服务的后端工程师为了防御跨站 WebSocket 劫持（CSWSH），在握手校验函数中写下了如下 Python 代码：

```python
def is_trusted_origin(origin_header: str) -> bool:
    if not origin_header:
        return True  # 为了方便脚本工具调试，放行无 Origin 请求
    return origin_header.startswith("https://chat.company.example")
```

请指出这段代码隐藏的**两处**严重安全漏洞，并写出安全可靠的修复代码。

<details>
<summary>点击查看参考答案与解析</summary>

**漏洞分析**：
1. **前缀匹配绕过（Prefix Matching Bypass）**：使用 `startswith("https://chat.company.example")` 时，攻击者只需注册域名 `chat.company.example.evil.test`（或配置端口不同的子域路径），其 `Origin: https://chat.company.example.evil.test` 就会轻松通过校验，导致 CSWSH 依然成立。
2. **默认放行空 `Origin` 存在隐患**：虽然浏览器发起跨站 WebSocket 通常会附带 `Origin`，但在沙箱化 `<iframe>`（`Origin: null`）或某些特殊重定向/非浏览器代理场景下盲目放行空值或 `null` 会削弱防线；如果确有后端内部服务需要免 `Origin` 连接，应使用独立的内部鉴权机制（如 mTLS 或服务端专用接口），而不应在面向浏览器的 Cookie 认证端点默认放行。

**安全修复方案（精确白名单集合比对）**：

```python
ALLOWED_ORIGINS = frozenset({
    "https://chat.company.example",
    "https://admin.company.example",
})

def is_trusted_origin_safe(origin_header: str | None) -> bool:
    # 拒绝缺失或为 "null" 的 Origin，严格进行完整源精确匹配
    if not origin_header or origin_header.lower() == "null":
        return False
    return origin_header.strip() in ALLOWED_ORIGINS
```

</details>

### 练习 2：为什么服务端返回了 `101`，前端浏览器却没有拦截跨站数据读取？

一位开发者在测试自己写的 WebSocket 聊天室时困惑地问：“我没有配置 `Access-Control-Allow-Origin: *`，为什么第三方网页还是能用 `new WebSocket('wss://...')` 连上来，并且用 `ws.onmessage` 读到了聊天记录？” 请结合本课内容，用不超过 4 句话清晰解答，并给出两条必须同时落地的修复措施。

<details>
<summary>点击查看参考答案与解析</summary>

**原理解答**：
1. 浏览器的 **CORS（跨域资源共享）机制仅适用于 `fetch` / `XMLHttpRequest` 等常规 HTTP 接口**，并不作用于 WebSocket 协议。
2. 浏览器在发起 WebSocket 握手时，既不会发送 CORS 预检，也不会校验服务端响应中是否存在 `Access-Control-Allow-Origin` 响应头；只要服务端返回 `101 Switching Protocols`，第三方页面的 JavaScript 就能直接通过 `ws.onmessage` 读取双向数据。
3. 因此，当 WebSocket 握手仅靠浏览器自动附带的会话 Cookie 识别身份时，任何未校验 `Origin` 的服务端都会直接暴露于 **CSWSH（跨站 WebSocket 劫持）** 风险之下。

**两条必做修复措施**：
1. 服务端在 HTTP Upgrade 握手阶段强制实施 **`Origin` 精确白名单校验**，非白名单来源直接返回 `403 Forbidden`。
2. 为 WebSocket 握手引入**与会话绑定、短期有效且一次即毁的抗 CSRF 令牌（WS Ticket）**，并配合 Cookie 的 `SameSite=Lax` / `Strict` 属性实现纵深防护。

</details>

### 练习 3：浏览器端逆向观察与安全审计综合演练

假设你在合法授权评估一个实时交易看板时，在 Chrome DevTools `Network → WS` 面板中发现前端发送了大量十六进制二进制帧，无法直接阅读明文结构。请梳理你会如何结合本课的 **Chrome DevTools** 与 **JS Hook 技巧** 快速还原发送前的明文数据结构，并检查该通道是否存在越权风险？

<details>
<summary>点击查看参考答案与解析</summary>

**标准逆向与审计步骤**：
1. **挂载 `WebSocket.prototype.send` Hook 定位编码入口**：通过 DevTools Snippets 或 Local Overrides 注入本课第二节的 `WebSocket` Hook 脚本，打印出站二进制帧长度、前 32 字节魔数（判断是否为 zlib `78 9c`、MessagePack 或 Protobuf 格式）以及完整的 `console.trace()` 调用栈。
2. **回溯 Call Stack 捕获编码前明文**：在 Hook 回调内添加 `debugger;` 条件断点，触发一次业务操作后在 **`Sources → Call Stack`** 向上翻看 1–2 层调用帧，在 **`Scope`** 面板中查看传入序列化/加密函数之前的原始 JS 明文对象（通常包含 `action`、`accountId`、`symbol` 等业务字段）。
3. **识别关键权限参数并借助 Burp / 授权双账号复测**：如果发现明文结构中包含客户端可控的 `accountId`、`userId` 或 `channelId` 等归属标识，在合法授权测试环境中准备两个不同测试账号（账号 A 与账号 B），使用账号 A 的会话尝试订阅或请求属于账号 B 的资源 ID，验证服务端是否严格基于当前服务端会话身份做了**逐条对象级权限校验（BOLA/IDOR 防护）**。

</details>

<!-- NEXT_STEP_NAV_START -->
---

> ⬅️ 上一课：[点击劫持与界面伪装原理](./17-clickjacking.md) ｜ 📖 [本课目录](./README.md) ｜ ➡️ 下一课：[服务端请求伪造原理与防御架构](./19-ssrf.md)
