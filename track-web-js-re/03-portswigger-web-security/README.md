# W.5 PortSwigger Web 安全实验室（32 专题）

> 📍 [返回首页](../../README.md) ｜ [🧭 通关向导](../../LEARNING-PATH.md) ｜ [所属阶段](../README.md) ｜ 标签：`Web 进阶` ｜ **共 32 课**

- **本课定位**：前 10 课侧重 JS/接口逆向，后 22 课为服务端渗透进阶
- **原视频/课程入口**：<https://portswigger.net/web-security/all-materials>

## A. 客户端与接口逆向必修（10 课）

> [!TIP]
> 如果你的核心目标是 **JS 逆向、网页接口分析与前端调试**，按顺序优先刷完这 10 课即可建立完整能力闭环。

| 推荐序 | 专题（点击直接阅读） | PortSwigger 官网 |
| :---: | :--- | :---: |
| 01 | [Web 安全测试核心必备技能](./01-essential-skills.md) | [官网专题](https://portswigger.net/web-security/essential-skills) |
| 02 | [RESTful API 契约审计与服务端接口安全设计（API testing）](./11-api-testing.md) | [官网专题](https://portswigger.net/web-security/api-testing) |
| 03 | [GraphQL 协议原理、Schema 治理与服务端安全防护](./12-graphql.md) | [官网专题](https://portswigger.net/web-security/graphql) |
| 04 | [身份认证漏洞与安全认证架构设计](./06-authentication.md) | [官网专题](https://portswigger.net/web-security/authentication) |
| 05 | [访问控制漏洞与权限提升](./07-access-control.md) | [官网专题](https://portswigger.net/web-security/access-control) |
| 06 | [跨站脚本漏洞原理、浏览器解析与防御](./13-cross-site-scripting.md) | [官网专题](https://portswigger.net/web-security/cross-site-scripting) |
| 07 | [基于 DOM 的客户端漏洞、污点流分析与防御](./14-dom-based.md) | [官网专题](https://portswigger.net/web-security/dom-based) |
| 08 | [跨源资源共享机制与安全配置指南（Cross-origin resource shar…](./16-cors.md) | [官网专题](https://portswigger.net/web-security/cors) |
| 09 | [JSON Web Token 机制、签名校验缺陷与安全加固（JWT attacks）](./24-jwt.md) | [官网专题](https://portswigger.net/web-security/jwt) |
| 10 | [JavaScript 原型链查找、对象合并边界与原型污染防御](./30-prototype-pollution.md) | [官网专题](https://portswigger.net/web-security/prototype-pollution) |

## B. 服务端 Web 渗透安全进阶（22 课）

> [!NOTE]
> 如果你的目标是 **全栈 Web 安全工程师 / 漏洞审计**，完成 A 部分后继续按顺序刷完以下 22 个服务端核心专题。

| 推荐序 | 专题（点击直接阅读） | PortSwigger 官网 |
| :---: | :--- | :---: |
| 01 | [SQL 注入深度解析与防御实战](./02-sql-injection.md) | [官网专题](https://portswigger.net/web-security/sql-injection) |
| 02 | [NoSQL 注入原理解析与安全防御](./03-nosql-injection.md) | [官网专题](https://portswigger.net/web-security/nosql-injection) |
| 03 | [操作系统命令注入原理解析与安全防御](./04-os-command-injection.md) | [官网专题](https://portswigger.net/web-security/os-command-injection) |
| 04 | [路径遍历漏洞与文件系统边界防护](./05-file-path-traversal.md) | [官网专题](https://portswigger.net/web-security/file-path-traversal) |
| 05 | [信息泄露漏洞与数据暴露面治理](./08-information-disclosure.md) | [官网专题](https://portswigger.net/web-security/information-disclosure) |
| 06 | [业务逻辑漏洞、状态机建模与服务端不变量防御](./09-logic-flaws.md) | [官网专题](https://portswigger.net/web-security/logic-flaws) |
| 07 | [文件上传安全机制、文件格式解析差异与纵深防御架构](./10-file-upload.md) | [官网专题](https://portswigger.net/web-security/file-upload) |
| 08 | [跨站请求伪造原理与纵深防御（Cross-site request forgery (…](./15-csrf.md) | [官网专题](https://portswigger.net/web-security/csrf) |
| 09 | [点击劫持与界面伪装原理](./17-clickjacking.md) | [官网专题](https://portswigger.net/web-security/clickjacking) |
| 10 | [WebSocket 协议逆向抓包与安全测试](./18-websockets.md) | [官网专题](https://portswigger.net/web-security/websockets) |
| 11 | [服务端请求伪造原理与防御架构](./19-ssrf.md) | [官网专题](https://portswigger.net/web-security/ssrf) |
| 12 | [XML 外部实体处理机制与解析器安全加固](./20-xxe.md) | [官网专题](https://portswigger.net/web-security/xxe) |
| 13 | [服务端模板注入深度解析与防御实战](./21-server-side-template-injection.md) | [官网专题](https://portswigger.net/web-security/server-side-template-injection) |
| 14 | [不安全反序列化深度解析与防御实战](./22-deserialization.md) | [官网专题](https://portswigger.net/web-security/deserialization) |
| 15 | [OAuth 2.0 认证机制、典型缺陷剖析与纵深防御](./23-oauth.md) | [官网专题](https://portswigger.net/web-security/oauth) |
| 16 | [HTTP Host 请求头机制、路由分歧与安全加固](./25-host-header.md) | [官网专题](https://portswigger.net/web-security/host-header) |
| 17 | [Web 共享缓存机制、缓存键分歧与缓存投毒防御](./26-web-cache-poisoning.md) | [官网专题](https://portswigger.net/web-security/web-cache-poisoning) |
| 18 | [Web 缓存欺骗的协议机理、路径解析分歧与缓存安全防御](./27-web-cache-deception.md) | [官网专题](https://portswigger.net/web-security/web-cache-deception) |
| 19 | [HTTP 请求走私、帧边界一致性与协议降级防御](./28-request-smuggling.md) | [官网专题](https://portswigger.net/web-security/request-smuggling) |
| 20 | [Web 竞态条件、状态机子状态与并发事务防御](./29-race-conditions.md) | [官网专题](https://portswigger.net/web-security/race-conditions) |
| 21 | [Web 大语言模型安全与集成防御架构](./31-llm-attacks.md) | [官网专题](https://portswigger.net/web-security/llm-attacks) |
| 22 | [模型上下文协议服务端安全与鉴权架构](./32-mcp.md) | [官网专题](https://portswigger.net/web-security/mcp) |
