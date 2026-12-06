# 第 7 课：robots.txt 信息泄露与 Base64 离线解码实战（Secrets in robots.txt — PicoCTF 2022 #36 'roboto-sans'）

> 📍 **当前位置**：[首页](../../README.md) › [🧭 通关向导](../../LEARNING-PATH.md) › [补充支线](../README.md) › [W.4 Web 逆向与安全题解入门（PicoCTF Web）](./README.md) › 第 7 / 10 课

> | 项目 | 内容 |
> | :--- | :--- |
> | **所属阶段** | [补充支线：Web / JavaScript 逆向方向](../README.md) |
> | **所属课程** | [W.4 Web 安全与逆向题解入门 — John Hammond PicoCTF 2022 Web](./README.md)（第 7 / 10 课） |
> | **原视频 / 课程直达链接** | [Secrets in robots.txt (PicoCTF 2022 #36 'roboto-sans') — YouTube](https://www.youtube.com/watch?v=TohdZdwNsbQ&list=PL1H1sBF1VAKXlstTqPdp9L-CfyGoAu80J&index=7) |
> | **时长 / 章节范围** | 9:41（站点根目录元文件枚举、RFC 9309 robots.txt 协议、Base64 编码原理与离线解码、服务端访问控制加固） |
> | **前置知识** | HTTP 请求与响应状态码基础、Chrome DevTools 基础、Linux 命令行（`curl` / `base64`）或 Python 3 基础 |
> | **资料溯源与严谨度标注** | 基于本集原视频元数据与对应核心逆向技术原理编写，原样本逐帧细节与偏移请对照原视频；本文构建了等价可复现的本地离线教学靶场（Python 3.12 内置模块 + curl 8.5 + GNU base64），所有代码与终端输出均在本地 Linux 环境实测验证 |

## 本节学习目标

学完本课后，你将能够：

1. 讲清 **Robots 排除协议（RFC 9309）** 的设计目的与常见指令（`User-agent`、`Disallow`、`Allow`、`Sitemap`），并从 HTTP 协议栈视角解释为什么 `robots.txt` 绝不是访问控制机制。
2. 掌握在 Web 逆向与安全审计初始阶段对站点根目录元文件（`robots.txt`、`sitemap.xml`、`.well-known/security.txt`）进行被动检查的标准工作流。
3. 理解 **Base64 编码** 的 3 字节转 4 组 6-bit 底层映射机制、填充符 `=`/`==` 的数学成因以及 Base64URL 变体，能快速识别文本中的编码字符串并离线安全解码。
4. 独立搭建本地教学靶场，并编写基于 Python 标准库的只读静态审计脚本，自动提取并验证缺乏访问控制的暴露路径。
5. 掌握蓝队与全栈工程防御方案，准确区分“阻止搜索引擎索引（`X-Robots-Tag: noindex`）”与“强制服务端访问控制（`401`/`403` 与 Nginx/应用层鉴权）”。

## 核心英文术语对照表

| 英文术语 | 中文含义 | 本课核心理解 |
| :--- | :--- | :--- |
| **Robots Exclusion Protocol (RFC 9309)** | 机器人排除协议 | 指导合法搜索引擎爬虫哪些路径不应抓取的纯文本约定，无任何强制访问拦截效力 |
| **Web Crawler / Spider** | 网络爬虫 / 蜘蛛 | 按规则自动遍历网页并构建搜索引擎索引的客户端程序（如 Googlebot、Bingbot） |
| **User-agent Directive** | 用户代理指令 | `robots.txt` 中用于指定某组规则适用于哪类爬虫的匹配声明（`*` 表示所有爬虫） |
| **Disallow / Allow** | 禁止抓取 / 允许抓取 | 告知爬虫避开或允许访问的路径前缀；在缺乏鉴权时，`Disallow` 反而会暴露敏感目录名 |
| **Sitemap** | 站点地图 | 列出网站公开页面 URL 清单的 XML 索引文件，常在 `robots.txt` 末尾以 `Sitemap:` 指向 |
| **Security by Obscurity** | 隐蔽式安全（以隐蔽代安全） | 企图通过“隐藏路径名称”或“简单编码”来保密的错误安全观，一旦路径泄露即彻底失效 |
| **Information Disclosure** | 信息泄露 | 系统在未授权前提下向外部暴露内部目录结构、调试文件或配置线索的安全缺陷 |
| **Base64 Encoding** | Base64 编码 | 将任意二进制字节流按每 6 bit 映射为 64 个可见 ASCII 字符的**可逆编码**，不含密钥、不是加密 |
| **Padding Character (`=`)** | 填充字符 | 当原始字节数不能被 3 整除时，Base64 末尾补 1 个或 2 个 `=` 以使输出长度为 4 的整数倍 |
| **Base64URL (RFC 4648 §5)** | URL 安全 Base64 | 将标准 Base64 中的 `+`、`/` 替换为 `-`、`_` 且常省略 `=` 的变体，广泛见于 JWT 与 URL 参数 |
| **Access Control (AuthN / AuthZ)** | 访问控制（认证 / 授权） | 服务端验证“你是谁（Authentication）”以及“你是否有权访问该资源（Authorization）”的强制防线 |
| **X-Robots-Tag / meta noindex** | 响应头 / 元标签禁止索引 | 指示搜索引擎不要将某页面收录到搜索结果中的标准方式，但仍不能替代权限校验 |

---

## 一、从“礼貌协议”到“藏宝图”：robots.txt 的本质与 RFC 9309

在上一课（第 6 课）中，我们通过 HTTP Cookie 理解了“客户端可控状态不能直接作为服务端信任依据”；而本课对应的 PicoCTF 2022 第 36 题 `roboto-sans`（题目名称巧妙地将无衬线字体 *Roboto Sans* 与 `robots.txt` 谐音双关），则把视线拉向了 Web 信息收集（Reconnaissance）中最经典的起点之一——站点根目录下的 **`/robots.txt`**。

### 1.1 RFC 9309 规范的核心设计

早在 1994 年，互联网社区就提出了 Robots Exclusion Protocol，并在 2022 年 9 月由 IETF 正式标准化为 **RFC 9309**。它规定了网站管理员可以在**站点根目录**（且仅限根目录，例如 `https://example.com/robots.txt`，放在子目录下无效）放置一份 UTF-8 编码的纯文本文件，用来与搜索引擎爬虫沟通抓取边界：

| 常见指令 | 语法示例 | RFC 9309 语义说明 |
| :--- | :--- | :--- |
| `User-agent` | `User-agent: *` | 指定下方规则适用的爬虫名称，`*` 为通配符，匹配所有未单独列出的爬虫 |
| `Disallow` | `Disallow: /admin/` | 建议爬虫不要抓取以 `/admin/` 开头的路径；留空 `Disallow:` 表示允许全部抓取 |
| `Allow` | `Allow: /admin/public.html` | 在大范围 `Disallow` 下放行特定子路径；RFC 9309 规定按**最长路径匹配优先**生效 |
| `Sitemap` | `Sitemap: https://example.com/sitemap.xml` | 告知爬虫站点地图文件的完整 URL（通常位于文件末尾） |
| `# 注释` | `# internal note` | `#` 之后到行尾的内容被爬虫忽略，但**会原封不动下发给所有 HTTP 客户端** |

### 1.2 为什么 `robots.txt` 经常适得其反？

关键在于一条必须刻在脑海里的协议事实：**`robots.txt` 是一份完全依赖客户端自觉遵守的“君子协定”，HTTP 服务器本身并不会读取 `robots.txt` 来拒绝任何请求。**

下面用流程图直观对比“合规搜索引擎爬虫”与“普通浏览器/安全审计员”面对同一份 `robots.txt` 时的两条截然不同的执行路径：

```mermaid
flowchart TD
    A["站点根目录公开文件 /robots.txt"] --> B["合规搜索引擎爬虫 (如 Googlebot)"]
    A --> C["浏览器 / curl / 安全分析人员"]
    B --> D["解析 Disallow 列表并主动跳过对应路径"]
    D --> E["合规爬虫跳过抓取该路径正文（若有外链仍可能收录 URL）"]
    C --> F["直接读取明文或编码后的隐藏路径"]
    F --> G["向目标路径发起常规 HTTP GET 请求"]
    G --> H{"服务端是否配置强制认证鉴权?"}
    H -- "是 (401/403)" --> I["访问被服务端拒绝 (防御生效)"]
    H -- "否 (200 OK)" --> J["敏感文件直接返回 (信息泄露发生)"]
```

这就是安全领域反复批判的 **隐蔽式安全（Security by Obscurity）**：部分开发者误以为把管理后台、临时导出文件、未发布文档或测试接口写进 `robots.txt` 的 `Disallow` 列表，就能“藏起来不让别人看到”。结果恰恰相反——这份文件本身必须对全网 `200 OK` 开放，相当于主动在网站门口张贴了一张**“请勿进入以下机密房间”的详细平面图**。

> [!TIP]
> **逆向视角衔接：Web 逆向开局必查的“公开元文件清单”**
> 在真实的 Web 应用审计与前端逆向中，拿到一个授权目标域名后，除了 `robots.txt`，以下根目录或标准路径文件同样属于零入侵的**被动信息源**：
> - `/sitemap.xml`：列出站点的业务路由与文档结构；
> - `/.well-known/security.txt`（RFC 9116）：规范的安全响应联系方式与策略声明；
> - `/manifest.json` / `/asset-manifest.json`：前端 PWA 或构建工具（如 Create React App）生成的静态资源清单，常直接列出 JS Bundle 文件名；
> - `/swagger.json` 或 `/openapi.json`：若测试环境误暴露，会直接给出全量 API 端点与参数模型。

---

## 二、Base64 编码原理与“伪混淆”路径识别

在 `roboto-sans` 这类经典题目与真实前端代码分析中，出题人或开发者往往不会把路径明晃晃地写成 `Disallow: /secret/flag.txt`，而是把路径字符串用 **Base64** 编码后塞进文本行或配置项里，试图让肉眼一眼看不懂。

要成为合格的逆向分析者，你不能只停留在“把字符串扔进在线解码器”，而必须一眼就能从字符特征与比特结构上识别它。

### 2.1 Base64 的底层 3 字节转 4 字符机制

ASCII 文本每个字符占 **8 bit（1 字节）**，而 Base64 索引表共有 $2^6 = 64$ 个可见打印字符：
- `0–25`：`A`–`Z`
- `26–51`：`a`–`z`
- `52–61`：`0`–`9`
- `62`：`+`（Base64URL 中为 `-`）
- `63`：`/`（Base64URL 中为 `_`）

编码器将输入字节流按**每 3 字节（24 bit）**切分，再重新切成**4 组 6 bit**，每组 6 bit 查表得到 1 个 Base64 字符。如果末尾剩余字节不足 3 字节，则在二进制右侧补 `0` 凑齐 6 bit 边界，并在结果末尾补 `=`（剩 2 字节补 1 个 `=`；剩 1 字节补 2 个 `=`）。

以一段 13 字节的相对路径 `js/report.txt` 为例（$13 = 4 \times 3 + 1$，末尾余 1 字节，因此必有 `==` 填充），前 3 字节 `js/` 与最后 1 字节 `t` 的逐比特拆解如下：

```text
[1] 前 3 字节 "js/" 的完整转换（24 bit -> 4 x 6 bit）

字符:       'j'            's'            '/'
十六进制:   0x6A           0x73           0x2F
二进制:   01101010       01110011       00101111
          └────┬─┴──┬────┴──┬────┴─┬────┴──────┘
6-bit 分组: 011010  100111  001100  101111
十进制索引:   26      39      12      47
Base64 表:   'a'     'n'     'M'     'v'    ==>  "anMv"

[2] 最后余下的 1 字节 "t"（8 bit -> 右补 4 个 0 -> 2 x 6 bit + "=="）

字符:       't'
十六进制:   0x74
二进制:   01110100 + 0000 (右补零凑齐 12 bit)
          └────┬─┴──┬───┘
6-bit 分组: 011101  000000    [缺第 3 组]  [缺第 4 组]
十进制索引:   29       0
Base64 表:   'd'     'A'        '='          '='   ==>  "dA=="

最终结果: "js/report.txt"  ==Base64==>  "anMvcmVwb3J0LnR4dA=="
```

### 2.2 快速区分常见 Web 编码特征

在分析 `robots.txt`、Cookie 值、URL 参数或前端 JS 字符串常量时，你可以用下表快速判断编码类型：

| 编码类型 | 典型字符集 | 长度与尾部特征 | 典型示例（明文 `js/report.txt`） |
| :--- | :--- | :--- | :--- |
| **标准 Base64** | `A-Z`, `a-z`, `0-9`, `+`, `/` | 长度为 4 的倍数，常以 `=` 或 `==` 结尾 | `anMvcmVwb3J0LnR4dA==` |
| **Base64URL** | `A-Z`, `a-z`, `0-9`, `-`, `_` | 常省略末尾 `=`（如 JWT Header/Payload） | `anMvcmVwb3J0LnR4dA` |
| **Hex（十六进制）** | `0-9`, `a-f`（或 `A-F`） | 长度为偶数（原字节数的 2 倍），无 `=` | `6a732f7265706f72742e747874` |
| **URL 百分号编码** | 普通 ASCII + `%XX` | 频繁出现 `%2F`（`/`）、`%3D`（`=`）等三元组 | `js%2Freport.txt` |

> [!WARNING]
> **常见坑点与避坑指南：解码 Base64 时的 4 大高频踩坑**
> 1. **`echo` 末尾自动追加换行符问题**：在 Linux 终端里，`echo "abc" | base64` 会把末尾看不见的 `\n` 一并编码进去（得到 `YWJjCg==` 而非 `YWJj`）；解码时若使用 `printf '%s' "编码串" | base64 -d`，可彻底规避不同平台上 `echo -n` 行为不一致的问题。
> 2. **把“编码（Encoding）”当成“加密（Encryption）”**：Base64 没有任何密钥（Key），任何人拿到输出都能毫秒级还原原文；它只是数据表示格式转换，提供**零机密性保护**。
> 3. **严禁对解码后的未知文本执行 `eval`**：如果从外部不可信站点或可疑 JS 样本中解码出一段脚本，必须坚持**离线纯文本审查原则**（例如输出到终端或只读文件查看），绝不可在宿主机 Shell 或浏览器控制台里直接 `eval()` 执行，以防触发任意代码执行风险。
> 4. **忽略相对路径拼接规范**：Base64 解码出的路径可能不带前导斜杠（如 `js/report.txt`），请求时应相对于站点根目录拼成 `http://<host>/js/report.txt`，并留意是否包含多余空白或回车符（`\r\n`）。

---

## 三、零依赖本地教学靶场搭建与完整复现

为了在不触碰任何外部目标的前提下完整掌握原视频中的分析链路，我们用 Python 3 标准库在本地 `127.0.0.1:8081` 搭建一个等价的离线教学靶场，完整复现“主页无链接 -> 发现 `robots.txt` -> 识别多条疑似 Base64 文本 -> 离线解码筛选 -> 验证资源暴露 -> 编写自动化静态审计脚本”的全过程。

### 3.1 启动本地教学靶场（`lab_robots_server.py`）

将以下脚本保存为 `lab_robots_server.py`（无需安装任何第三方库）：

```python
#!/usr/bin/env python3
"""
本地离线教学靶场：模拟 robots.txt 暴露 Base64 编码路径（仅监听 127.0.0.1:8081）
注意：仅用于本地安全教学演示，未设置鉴权以演示错误配置后果。
"""
from http.server import BaseHTTPRequestHandler, HTTPServer

# 预定义的内存静态路由表（不向磁盘写入任何临时文件）
ROUTES = {
    "/": (
        200,
        "text/html; charset=utf-8",
        """<!DOCTYPE html>
<html lang="zh-CN">
<head>
  <meta charset="UTF-8">
  <title>Roboto Sans Typography Lab</title>
  <style>
    body { font-family: "Roboto", sans-serif; max-width: 720px; margin: 40px auto; line-height: 1.6; }
  </style>
</head>
<body>
  <h1>Roboto Sans 字体展示页</h1>
  <p>欢迎访问本地 Web 安全教学靶场。页面源码中没有直接指向内部审计文件的超链接。</p>
  <p>提示：搜索引擎爬虫访问站点根目录时，通常会先读取哪份规范文件？</p>
</body>
</html>
""",
    ),
    "/robots.txt": (
        200,
        "text/plain; charset=utf-8",
        """User-agent: *
Disallow: /cgi-bin/
Disallow: /tmp/
# 下面包含用于演示编码识别的伪隐藏条目（编码不等于加密）
ZmxhZ19ub3RfaGVyZQ==
anMvcmVwb3J0LnR4dA==
Disallow: /admin-backup/
""",
    ),
    "/js/report.txt": (
        200,
        "text/plain; charset=utf-8",
        "Audit Report (Unprotected Public File)\nLAB{robots_txt_is_not_access_control}\n",
    ),
    "/cgi-bin/": (
        403,
        "text/plain; charset=utf-8",
        "403 Forbidden: Directory listing disabled.\n",
    ),
}


class RobotsLabHandler(BaseHTTPRequestHandler):
    def do_GET(self):
        # 仅取路径部分，忽略查询参数，避免路径匹配异常
        path = self.path.split("?", 1)[0]
        if path in ROUTES:
            status, content_type, body = ROUTES[path]
        else:
            status = 404
            content_type = "text/plain; charset=utf-8"
            body = f"404 Not Found: {path}\n"

        payload = body.encode("utf-8")
        self.send_response(status)
        self.send_header("Content-Type", content_type)
        self.send_header("Content-Length", str(len(payload)))
        self.end_headers()
        self.wfile.write(payload)

    def log_message(self, format, *args):
        # 实时打印每一条收到的 HTTP 请求，方便理解客户端与服务端交互
        print(f"[LAB] {self.address_string()} -> {args[0]} (HTTP {args[1]})", flush=True)


if __name__ == "__main__":
    # 严格绑定 127.0.0.1 回环地址，仅允许本机访问
    server = HTTPServer(("127.0.0.1", 8081), RobotsLabHandler)
    print("本地 robots.txt 教学靶场已启动：http://127.0.0.1:8081 (按 Ctrl+C 停止)", flush=True)
    try:
        server.serve_forever()
    except KeyboardInterrupt:
        print("\n靶场已关闭。")
        server.server_close()
```

在终端 1 启动靶场：

```bash
python3 lab_robots_server.py
```

### 3.2 命令行手工分析全流程（`curl` + `base64`）

打开终端 2，按标准 Web 分析步骤依次检查：

**第一步：抓取站点根目录 `/robots.txt`（使用 `-i` 同时观察响应头与状态码）**

```bash
# -i 显示响应头，-sS 隐藏进度条但保留错误提示
curl -i -sS http://127.0.0.1:8081/robots.txt
```

实测输出：

```http
HTTP/1.0 200 OK
Server: BaseHTTP/0.6 Python/3.12.3
Date: Sat, 05 Dec 2026 20:34:42 GMT
Content-Type: text/plain; charset=utf-8
Content-Length: 201

User-agent: *
Disallow: /cgi-bin/
Disallow: /tmp/
# 下面包含用于演示编码识别的伪隐藏条目（编码不等于加密）
ZmxhZ19ub3RfaGVyZQ==
anMvcmVwb3J0LnR4dA==
Disallow: /admin-backup/
```

一眼就能捕捉到两个高度异常的信号：
- 除标准 `Disallow` 规则外，文本中夹杂了 `ZmxhZ19ub3RfaGVyZQ==` 和 `anMvcmVwb3J0LnR4dA==` 两行字符串；
- 二者长度均为 20（4 的整数倍），字符全部落在 `[A-Za-z0-9+/]` 内，且尾部带有标志性的 `==` 填充符——几乎可以 100% 确定是 **Base64**。

**第二步：离线解码每条可疑字符串**

```bash
# 使用 printf '%s' 避免引入多余换行符，通过管道交给 base64 -d 解码
printf '%s' 'ZmxhZ19ub3RfaGVyZQ==' | base64 -d; echo ""
printf '%s' 'anMvcmVwb3J0LnR4dA==' | base64 -d; echo ""
```

实测输出：

```text
flag_not_here
js/report.txt
```

可以看到，第一条 `flag_not_here` 是一个干扰项（Decoy），而第二条解码结果 `js/report.txt` 明显是一个指向站点子目录 `js/` 下文本文件的相对路径！

**第三步：请求解码后的目标路径，验证是否存在访问控制缺失**

```bash
# 将相对路径 js/report.txt 拼接到站点根目录后发起只读 GET 请求
curl -i -sS http://127.0.0.1:8081/js/report.txt
```

实测输出：

```http
HTTP/1.0 200 OK
Server: BaseHTTP/0.6 Python/3.12.3
Date: Sat, 05 Dec 2026 20:34:42 GMT
Content-Type: text/plain; charset=utf-8
Content-Length: 77

Audit Report (Unprotected Public File)
LAB{robots_txt_is_not_access_control}
```

服务端既没有校验 `Authorization` 头，也没有检查 Session Cookie，直接返回了 `200 OK` 和明文文件内容。

### 3.3 编写可复用的只读静态审计脚本（`audit_robots.py`）

在企业安全自查或 CTF 批量排查中，手动逐行解码容易遗漏。下面用纯 Python 标准库编写一个安全、只读、严格限定本地靶场范围的 `robots.txt` 审计工具，自动提取标准指令路径以及游离的 Base64 编码字符串并检查其访问控制状态：

```python
#!/usr/bin/env python3
"""
静态审计脚本：读取本地授权靶场的 robots.txt，离线识别并解码疑似 Base64 路径，
并验证这些路径是否缺乏访问控制。严禁对未授权外部站点使用。
"""
import base64
import binascii
import re
import urllib.error
import urllib.parse
import urllib.request

# 严格指向本地自建靶场地址
TARGET_ORIGIN = "http://127.0.0.1:8081"
# 匹配长度 >= 8 的疑似标准 Base64 字符串（含 0~2 个末尾填充符 '='）
B64_PATTERN = re.compile(r"^[A-Za-z0-9+/]{8,}={0,2}$")
# 白名单校验解码后的相对路径字符集，杜绝控制字符或异常注入
SAFE_PATH_PATTERN = re.compile(r"^[A-Za-z0-9._/\-]+$")


def fetch_text(url: str) -> tuple[int, str]:
    """发起只读 GET 请求并返回 (HTTP 状态码, 响应文本)"""
    try:
        with urllib.request.urlopen(url, timeout=3) as resp:
            return resp.status, resp.read().decode("utf-8", errors="replace")
    except urllib.error.HTTPError as exc:
        return exc.code, exc.read().decode("utf-8", errors="replace")


def try_decode_base64_offline(token: str) -> str | None:
    """离线静态尝试 Base64 解码：仅返回可打印 UTF-8 字符串，绝不执行任何内容"""
    # 自动补齐可能被省略的末尾 '=' 填充符
    padded = token + "=" * ((4 - len(token) % 4) % 4)
    try:
        raw = base64.b64decode(padded, validate=True)
        decoded = raw.decode("utf-8")
        if decoded.isprintable():
            return decoded
    except (binascii.Error, UnicodeDecodeError):
        return None
    return None


def main() -> None:
    robots_url = urllib.parse.urljoin(TARGET_ORIGIN, "/robots.txt")
    status, content = fetch_text(robots_url)
    print(f"[*] 读取 {robots_url} -> HTTP {status}\n")
    if status != 200:
        return

    candidates: list[str] = []

    for lineno, raw_line in enumerate(content.splitlines(), start=1):
        line = raw_line.strip()
        if not line or line.startswith("#"):
            continue

        # 情况 1：标准指令行（如 Disallow: /cgi-bin/ 或 Disallow: <base64>）
        if ":" in line:
            directive, value = [part.strip() for part in line.split(":", 1)]
            if directive.lower() in ("disallow", "allow") and value:
                candidates.append(value)
                token = value.lstrip("/")
                if B64_PATTERN.match(token):
                    decoded = try_decode_base64_offline(token)
                    if decoded:
                        print(f"[+] 第 {lineno} 行指令值疑似 Base64: {token} -> {decoded!r}")
                        candidates.append(decoded)
        # 情况 2：非标准指令的独立疑似 Base64 文本行
        elif B64_PATTERN.match(line):
            decoded = try_decode_base64_offline(line)
            if decoded:
                print(f"[+] 第 {lineno} 行独立文本疑似 Base64: {line} -> {decoded!r}")
                candidates.append(decoded)

    print("\n[*] 验证候选项在本地靶场中的实际访问控制状态：")
    seen: set[str] = set()
    for path in candidates:
        if not SAFE_PATH_PATTERN.match(path):
            continue
        normalized = "/" + path.lstrip("/")
        if normalized in seen:
            continue
        seen.add(normalized)

        full_url = urllib.parse.urljoin(TARGET_ORIGIN, normalized)
        code, body = fetch_text(full_url)
        preview = body.strip().splitlines()[0] if body.strip() else "<empty>"
        print(f"    GET {normalized:<20} -> HTTP {code} | 首行预览: {preview}")


if __name__ == "__main__":
    main()
```

运行 `python3 audit_robots.py` 的实测输出：

```text
[*] 读取 http://127.0.0.1:8081/robots.txt -> HTTP 200

[+] 第 5 行独立文本疑似 Base64: ZmxhZ19ub3RfaGVyZQ== -> 'flag_not_here'
[+] 第 6 行独立文本疑似 Base64: anMvcmVwb3J0LnR4dA== -> 'js/report.txt'

[*] 验证候选项在本地靶场中的实际访问控制状态：
    GET /cgi-bin/            -> HTTP 403 | 首行预览: 403 Forbidden: Directory listing disabled.
    GET /tmp/                -> HTTP 404 | 首行预览: 404 Not Found: /tmp/
    GET /flag_not_here       -> HTTP 404 | 首行预览: 404 Not Found: /flag_not_here
    GET /js/report.txt       -> HTTP 200 | 首行预览: Audit Report (Unprotected Public File)
    GET /admin-backup/       -> HTTP 404 | 首行预览: 404 Not Found: /admin-backup/
```

从审计输出中可以一眼看出：`/cgi-bin/` 正确返回了 `403 Forbidden`，而 `/js/report.txt` 返回了 `200 OK`——这就是安全审计报告中应当立即标红修复的未授权公开暴露风险。

> [!TIP]
> **逆向视角衔接：前端 JS 里的 `atob()` / `btoa()` 与静态字符串解码**
> 不仅 `robots.txt` 里会出现 Base64，在大量混淆 JavaScript 代码中，开发者也常将 API 路径、特征关键字或调试开关写成 Base64 字面量，运行时再调用浏览器内置函数 `atob("anMvcmVwb3J0LnR4dA==")` 还原。在做 JS 逆向时，在 Chrome DevTools 的 **Sources -> 全局搜索 (`Ctrl+Shift+F`)** 中直接搜索 `atob(` 或查找带 `=` 结尾的长字符串，往往能快速定位隐藏的接口地址；同样，处理不可信脚本时请用 Python 或隔离沙箱离线静态解码，不要直接运行整段未知脚本。

---

## 四、蓝队视角与工程加固：如何正确“隐藏”敏感接口与文件？

从蓝队防御与软件工程规范出发，必须明确区分**两个截然不同的需求**：

| 业务需求 | 错误做法 | 正确的工业界方案 |
| :--- | :--- | :--- |
| **需求 A**：页面本身公开，只是不想被 Google/Bing 收录进搜索结果（如活动感谢页、分页搜索页） | 仅靠 `robots.txt` `Disallow`（注意：一旦 `Disallow` 阻止了爬虫访问，如果其他外链指向该 URL，搜索引擎仍可能展示无摘要的 URL 条目，且看不到页内 `noindex`） | 允许爬虫抓取，但通过 HTTP 响应头 `X-Robots-Tag: noindex, nofollow` 或 HTML `<meta name="robots" content="noindex">` 明确告知搜索引擎禁止建索引 |
| **需求 B**：文件或管理接口包含敏感数据、内部报告、后台功能，绝不能被未授权用户访问 | 写入 `robots.txt` 隐藏路径、或者把文件名用 Base64/随机词“伪装” | **1. 移出 Web 静态根目录**；**2. 服务端强制认证鉴权（Session / JWT / RBAC，失败返回 `401`/`403`）**；**3. 网关或 Nginx 层实施 IP 白名单与显式拒绝规则**；**4. 绝不把机密路径写进公开的 `robots.txt`** |

下面给出一段可直接参考的 **Nginx 生产环境防御配置示例**，演示如何同时满足“防止敏感目录被访问”与“对指定文档禁止搜索引擎收录”：

```nginx
server {
    listen 443 ssl;
    server_name docs.example.com;

    # 1. 严禁泄露内部版本控制、备份文件与隐藏点文件（如 .git / .env）
    location ~ /\.(?!well-known) {
        deny all;
        return 404;  # 返回 404 而非 403，减少存在性侧信道暴露
    }

    # 2. 对内部审计报告目录施加强制访问控制（示例：仅允许内网网段 + 基础/统一认证）
    location ^~ /internal-reports/ {
        allow 10.0.0.0/8;
        deny all;
        # 同时附加 X-Robots-Tag，避免即使经授权导出也不被外部索引引擎缓存
        add_header X-Robots-Tag "noindex, nofollow, noarchive" always;
    }

    # 3. 公开但无需被搜索引擎索引的临时预览页：通过响应头而非 robots.txt 控制
    location ^~ /preview/ {
        add_header X-Robots-Tag "noindex, nofollow" always;
    }
}
```

> [!TIP]
> **逆向视角衔接：为什么 Nginx 里常把 `deny all` 配合 `return 404`？**
> 在下一课（第 8 课）讨论隐藏目录时我们会更深入地看到：如果受保护路径返回 `403 Forbidden`，而不存在的路径返回 `404 Not Found`，分析人员就能通过状态码差异反推出该敏感路径确实存在。在安全敏感度高的管理接口上，蓝队常通过统一返回 `404` 或将其隔离在独立内网域名（如 `admin.internal`）来彻底缩小外部攻击面。

---

## 课后动手小练习

### 练习 1：手工计算与验证 Base64 填充规律

不借助任何工具，先口算判断以下三个 ASCII 字符串进行标准 Base64 编码后，末尾分别会有几个 `=` 填充符，再在终端使用 `printf` + `base64` 验证你的结论：
1. `"flag"`（4 字节）
2. `"admin"`（5 字节）
3. `"robots"`（6 字节）

<details><summary>点击查看参考答案与解析</summary>

判断规律：用原始字节长度 $N$ 对 3 取余（$N \bmod 3$）：
- 余数为 `0`（刚好凑成若干组 3 字节）→ **0 个 `=`**；
- 余数为 `1`（最后剩 1 字节 = 8 bit，需拆为 2 组 6 bit，缺 2 个字符）→ **2 个 `=` (`==`)**；
- 余数为 `2`（最后剩 2 字节 = 16 bit，需拆为 3 组 6 bit，缺 1 个字符）→ **1 个 `=` (`=`)**。

因此：
1. `"flag"`（4 字节，$4 \bmod 3 = 1$）→ **2 个 `=`**（编码结果：`ZmxhZw==`）。
2. `"admin"`（5 字节，$5 \bmod 3 = 2$）→ **1 个 `=`**（编码结果：`YWRtaW4=`）。
3. `"robots"`（6 字节，$6 \bmod 3 = 0$）→ **0 个 `=`**（编码结果：`cm9ib3Rz`）。

终端验证命令：

```bash
for s in flag admin robots; do
  printf '%-8s -> %s\n' "$s" "$(printf '%s' "$s" | base64)"
done
```

</details>

### 练习 2：扩展 `audit_robots.py` 以兼容 Base64URL 编码

假设某本地靶场的 `robots.txt` 中隐藏的路径使用了 **Base64URL** 编码（例如用 `-` 和 `_` 替换了 `+` 和 `/`，并且去掉了末尾的 `=` 填充符，例如 `anMvcmVwb3J0LnR4dA`）。请说明需要对第 3.3 节中的 `B64_PATTERN` 和 `try_decode_base64_offline()` 做哪两处修改即可安全支持？

<details><summary>点击查看参考答案与解析</summary>

需要修改两处：
1. **放宽正则字符集**：将 `B64_PATTERN` 中的 `[A-Za-z0-9+/]` 扩展为 `[A-Za-z0-9+/\-_]`，以匹配 Base64URL 的 `-` 和 `_` 字符；
2. **解码前做字符归一或调用 `urlsafe_b64decode`**：在 `try_decode_base64_offline()` 中先补齐 `=` 填充，再将 `-` 替换为 `+`、`_` 替换为 `/` 后调用 `base64.b64decode(normalized, validate=True)`（注意：Python 标准库的 `urlsafe_b64decode` 默认不带 `validate=True` 参数，因此手动替换后再用 `b64decode(..., validate=True)` 既兼容两种变体又保留了严格字符校验）。

示例代码片段：

```python
B64_PATTERN = re.compile(r"^[A-Za-z0-9+/\-_]{8,}={0,2}$")

def try_decode_base64_offline(token: str) -> str | None:
    normalized = token.replace("-", "+").replace("_", "/")
    padded = normalized + "=" * ((4 - len(normalized) % 4) % 4)
    try:
        raw = base64.b64decode(padded, validate=True)
        decoded = raw.decode("utf-8")
        return decoded if decoded.isprintable() else None
    except (binascii.Error, UnicodeDecodeError):
        return None
```

</details>

### 练习 3：架构安全辨析（为什么 `Disallow` + `<meta noindex>` 会互相打架？）

某同学为了不让公司内部一份“公开但不想被百度/Google 搜到”的宣传页被搜索引擎索引，同时做了两件事：（1）在页面 HTML 中加入了 `<meta name="robots" content="noindex">`；（2）在 `/robots.txt` 中添加了 `Disallow: /promo-draft/`。请从爬虫抓取顺序分析，为什么这两项配置同时使用反而可能导致该 URL 依然出现在搜索引擎结果中？

<details><summary>点击查看参考答案与解析</summary>

搜索引擎爬虫在抓取 `/promo-draft/` 之前，会**先读取 `/robots.txt`**。
1. 当爬虫看到 `Disallow: /promo-draft/` 时，它会严格遵守协议，**根本不去下载该页面的 HTML**；
2. 因为没有下载 HTML，爬虫**永远看不到**页面里面写的 `<meta name="robots" content="noindex">`；
3. 如果互联网上其他网页（或社交媒体）引用并链接了 `https://example.com/promo-draft/`，搜索引擎依然可能根据外部锚文本把该 URL 收录进搜索结果（仅显示标题和“由于 robots.txt 限制无法显示摘要”）。

**正确做法**：如果页面允许公开访问但不想被搜索引擎收录，应当**从 `robots.txt` 的 `Disallow` 中移除该路径**，让爬虫能够抓取并读到 `X-Robots-Tag: noindex` 响应头或 `<meta name="robots" content="noindex">`；如果该页面根本不该被外部用户访问，则应直接施加**服务端登录鉴权（401/403）**。

</details>

<!-- NEXT_STEP_NAV_START -->
---

> ⬅️ 上一课：[HTTP Cookie 机制、客户端状态篡改原理与服务端会话防御](./06-http-cookies-picoctf-2022-35-power-cookie.md) ｜ 📖 [本课目录](./README.md) ｜ ➡️ 下一课：[隐藏目录链追踪与静态资源引用审计](./08-hidden-website-directories-picoctf-2022-38-secrets.md)
