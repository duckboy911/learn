# 第 16 课：回调地狱、Promise、async/await、JSON 与 Fetch API 请求（Callback Hell, Promises, Async/Await, JSON & Fetch API）

> 📍 **当前位置**：[首页](../../README.md) › [🧭 通关向导](../../LEARNING-PATH.md) › [补充支线](../README.md) › [W.1 JavaScript 核心基础（语法 / DOM / 异步）](./README.md) › 第 16 / 16 课

> | 项目 | 内容 |
> | :--- | :--- |
> | **所属阶段** | [补充支线：Web / JavaScript 逆向方向](../README.md) |
> | **所属课程** | [W.1 JavaScript 核心基础（语法 / DOM / 异步）— Bro Code JS](./README.md)（第 16 / 16 课） |
> | **原视频 / 课程直达链接** | [YouTube 原视频直达（从 10:34:03 开始）](https://www.youtube.com/watch?v=lfmg-EJ8gm4&t=38043s) |
> | **时长 / 章节范围** | `10:34:03–12:00:00`（约 1 小时 26 分钟，Bro Code JavaScript 全课收官篇：回调地狱、Promise、async/await、JSON、Fetch API 与天气应用实战） |
> | **前置知识** | 第 1–15 课全部内容（重点：第 7 课回调函数、第 8 课箭头函数、第 12 课闭包与 `setTimeout`、第 13 课异步初探与 `try / catch`、第 14–15 课 DOM 操作与事件监听） |
> | **资料溯源与严谨度标注** | 基于本集原视频元数据、精确章节时间戳与 ECMAScript（Promise / async-await）、WHATWG Fetch、RFC 8259 JSON 公开技术规范编写，原视频逐帧演示画面与细节请对照原视频；文中 Node.js 异步脚本、JSON 序列化及本地 Mock API `fetch()` 实测输出均在本地 Node.js v18.19.1 运行验证；天气应用提供零外网可运行的离线演示模式与 OpenWeatherMap 对接模板，所有观测包装代码仅用于本地授权页面的调试与安全学习。 |

**本课涵盖的 Bro Code JavaScript 原视频精确时间戳小节列表**：
- `10:34:03` — `Callback Hell? 🔥`（回调地狱的成因与“金字塔厄运”问题）
- `10:39:50` — `Promises 🤞`（Promise 对象、三态状态机、`resolve` / `reject` 与 `.then().catch()` 链式调用）
- `10:52:24` — `Async/Await ⏳`（用同步风格编写异步流程、`try / catch` 异常处理与并发控制）
- `10:57:00` — `JSON files 📄`（JSON 语法铁律、`JSON.stringify()`、`JSON.parse()` 与读取本地 JSON 文件）
- `11:07:07` — `Fetch data from an API ↩️`（使用 `fetch()` 发起 HTTP 请求、检查 `response.ok` 与解析 JSON 响应）
- `11:21:22` — `⭐ Weather App project ☀️`（收官综合项目：天气查询应用与前端接口安全防线）

---

## 本节学习目标

完成本课（也是 W.1 Bro Code JavaScript 系列的最后一课）后，你应当能够独立做到以下 5 点：

1. **吃透现代 JS 异步编程演进链条**：理解为什么多层嵌套回调会演变成“回调地狱”，掌握 `Promise` 三大状态（`pending` / `fulfilled` / `rejected`）流转规律与 `.then()` / `.catch()` / `.finally()` 链式调用。
2. **熟练运用 `async / await` 编写健壮异步代码**：掌握 `async` 函数返回值语义、`await` 暂停恢复机制、`try / catch` 异常捕获，以及用 `Promise.all` / `Promise.allSettled` 进行并发请求与 `AbortController` 超时控制。
3. **精通 JSON 序列化与 `Fetch API` 全链路**：熟记 JSON 格式规则，熟练使用 `JSON.stringify()` 与 `JSON.parse()`；能够正确处理 `fetch()` 的“两阶段异步解析”并规避“HTTP 404 不触发 reject”的经典陷阱。
4. **独立构建端到端前后端交互应用**：完成收官项目 Weather App，做到表单防刷新、URL 参数安全编码、JSON 结构化解构、安全 DOM 渲染（防 DOM XSS）与完善错误兜底。
5. **打通 Web / JS 逆向的网络与数据咽喉视角**：理解 `JSON.stringify` / `JSON.parse` 与 `window.fetch` 在前端加解密和接口签名链路中的枢纽位置，为下一模块 **W.2 Chrome DevTools F12 抓包与断点调试**做好充分准备。

---

## 核心英文术语对照表

| 英文术语 | 中文含义 | 本课核心理解 |
| :--- | :--- | :--- |
| **Callback Hell** | 回调地狱 | 多层异步回调函数层层右缩进嵌套（又称“金字塔厄运”），导致代码难以阅读与统一处理异常 |
| **`Promise`** | 承诺对象 | 代表一个尚未完成但未来必有结果的异步操作容器，是现代 JS 异步编排的底层基石 |
| **`Pending / Fulfilled / Rejected`** | 待定 / 已兑现 / 已拒绝 | Promise 的三种互斥状态；一旦从 `pending` 转为 `fulfilled` 或 `rejected`，状态便永久锁定（Settled） |
| **Microtask Queue** | 微任务队列 | 存放 `.then()` / `await` 后续回调的高优先级异步队列，在当前同步栈清空后立即优先于 `setTimeout` 宏任务执行 |
| **`async / await`** | 异步函数 / 等待表达式 | 基于 Promise 的语法糖；`async` 函数恒返回 Promise，`await` 暂停当前函数直到右侧 Promise 落定 |
| **JSON** | JavaScript 对象表示法 | 轻量级跨语言文本数据交换格式（RFC 8259），是当今 Web API 请求与响应的绝对主流格式 |
| **Serialization / Deserialization** | 序列化 / 反序列化 | 将内存对象转为传输字符串（`JSON.stringify`），以及将文本字符串还原为内存对象（`JSON.parse`） |
| **Fetch API** | 现代网络请求接口 | 浏览器与 Node.js（v18+）原生内置的基于 Promise 的 HTTP 客户端，逐步取代古老的 `XMLHttpRequest` |
| **`Response` Object** | HTTP 响应对象 | `fetch()` 首次兑现返回的对象，包含状态码 `status`、布尔值 `ok`、响应头 `headers` 以及一次性响应流 `body` |
| **HTTP Status Code** | HTTP 状态码 | 服务端返回的三位数字状态标识（`2xx` 成功、`3xx` 重定向、`4xx` 客户端错误、`5xx` 服务端错误） |
| **CORS** | 跨源资源共享 | 浏览器安全策略；网页脚本跨域调用接口时，需要目标服务器返回 `Access-Control-Allow-Origin` 响应头放行 |
| **Request Signing** | 请求签名 | 前端用时间戳、随机数与业务参数经哈希/加密算法生成校验值（如 `X-Signature`），防止参数被篡改 |
| **Monkey Patching** | 猴子补丁（方法 Hook） | 在运行时保存原生函数引用并替换为自定义包装函数，以透明记录参数、返回值或触发断点 |

---

## 一、从回调地狱到 Promise：异步流程的演进（10:34:03 / 10:39:50）

JavaScript 在浏览器主线程中是**单线程执行**的。如果一个耗时 2 秒的网络请求把主线程卡死，整个网页的点击、滚动和动画都会瞬间冻结。为了不阻塞界面，JS 大量采用**异步编程（Asynchronous Programming）**。

### 1.1 什么是回调地狱（Callback Hell）？（10:34:03）

在 ES6（2015 年）引入 `Promise` 之前，开发者想让 4 个异步任务**严格按顺序执行**（先连接服务器 → 再校验令牌 → 再拉取用户资料 → 最后渲染页面），只能把下一个任务作为**回调函数（Callback）**塞进上一个任务的末尾：

```javascript
// callback_hell.js —— 演示典型的“回调地狱 / 金字塔厄运（Pyramid of Doom）”
function task1(callback) {
  setTimeout(() => {
    console.log("任务 1 完成：连接服务器");
    callback();
  }, 100);
}

function task2(callback) {
  setTimeout(() => {
    console.log("任务 2 完成：验证身份令牌");
    callback();
  }, 80);
}

function task3(callback) {
  setTimeout(() => {
    console.log("任务 3 完成：拉取用户资料");
    callback();
  }, 60);
}

function task4(callback) {
  setTimeout(() => {
    console.log("任务 4 完成：渲染页面视图");
    callback();
  }, 40);
}

// 一层套一层不断向右缩进：如果每层再加错误判断与重试逻辑，代码将彻底失控
task1(() => {
  task2(() => {
    task3(() => {
      task4(() => {
        console.log("全部任务按顺序执行完毕！");
      });
    });
  });
});
```

在本地 Node.js 运行输出：

```text
任务 1 完成：连接服务器
任务 2 完成：验证身份令牌
任务 3 完成：拉取用户资料
任务 4 完成：渲染页面视图
全部任务按顺序执行完毕！
```

虽然结果按顺序执行了，但这种嵌套写法有两大硬伤：
1. **横向缩进爆炸**：串联 8–10 个异步接口时，代码会一路缩进到屏幕最右侧，极难维护；
2. **错误处理支离破碎**：外层的 `try / catch` 根本抓不住 `setTimeout` 异步回调里抛出的异常，必须在每一层里手工传递 `(err, data)`。

### 1.2 `Promise` 的三态状态机与链式编排（10:39:50）

为了彻底终结回调地狱，ES6 推出了 **`Promise`**。你可以把它理解成一张“**异步取餐小票**”：下单瞬间你先拿到一张处于 **`pending`（等待中）** 状态的票据；等后厨做完或原料售罄后，小票的状态会永久切换为以下两者之一：
- **`fulfilled`（已兑现）**：执行函数调用 `resolve(value)`，后续的 `.then(value => ...)` 被放入微任务队列执行；
- **`rejected`（已拒绝）**：执行函数调用 `reject(reason)`（或内部抛出异常），跳过中间所有 `.then()`，直接短路跳转到下游最近的 `.catch(error => ...)`。

```mermaid
flowchart TD
    New["new Promise((resolve, reject) => ...) 创建时"] --> Pending["状态: pending 等待中"]
    Pending -- "异步成功: 调用 resolve(value)" --> Fulfilled["状态: fulfilled 已兑现 (永久锁定)"]
    Pending -- "异步失败: 调用 reject(reason) 或 throw" --> Rejected["状态: rejected 已拒绝 (永久锁定)"]
    Fulfilled --> Then["进入微任务队列 -> 执行 .then(value)"]
    Then -- "返回新 Promise" --> NextChain["串联下一节 .then() 链"]
    Rejected --> Catch["短路跳过剩余 .then() -> 执行 .catch(error)"]
    NextChain --> Finally["无论成败最终执行 .finally()"]
    Catch --> Finally
```

### 1.3 还原 Bro Code 经典家务链：`walkDog` → `cleanKitchen` → `takeOutTrash`

下面在本地 Node.js 中完整复现原课的“做家务” Promise 链，并分别测试**全链成功**与**中途 `reject` 短路**两种情况：

```javascript
// promise_chores.mjs —— 使用 Node.js (v18+) 运行：node promise_chores.mjs
function walkDog(dogWalked = true) {
  return new Promise((resolve, reject) => {
    setTimeout(() => {
      if (dogWalked) {
        resolve("你遛完狗了 🐕");
      } else {
        reject("你忘了遛狗！");
      }
    }, 50);
  });
}

function cleanKitchen(kitchenCleaned = true) {
  return new Promise((resolve, reject) => {
    setTimeout(() => {
      if (kitchenCleaned) {
        resolve("你打扫完厨房了 🧹");
      } else {
        reject("厨房还没打扫！");
      }
    }, 50);
  });
}

function takeOutTrash(trashTakenOut = true) {
  return new Promise((resolve, reject) => {
    setTimeout(() => {
      if (trashTakenOut) {
        resolve("你倒完垃圾了 ♻️");
      } else {
        reject("垃圾还没倒！");
      }
    }, 50);
  });
}

// 场景 1：全部成功，扁平化链式执行，彻底告别向右缩进
console.log("=== [测试 1] Promise 链式调用（全部成功） ===");
await walkDog(true)
  .then((value) => {
    console.log(value);
    return cleanKitchen(true); // 必须 return 下一个 Promise，下一节 .then() 才会等待它！
  })
  .then((value) => {
    console.log(value);
    return takeOutTrash(true);
  })
  .then((value) => {
    console.log(value);
    console.log("全部家务完成！");
  })
  .catch((error) => {
    console.error("捕获异常:", error);
  })
  .finally(() => {
    console.log("Promise 流程结束（finally 总会执行）");
  });

// 场景 2：第二步 cleanKitchen(false) 失败 -> 跳过 takeOutTrash，直接短路进入 .catch()
console.log("\n=== [测试 2] Promise 链式调用（中途 reject 短路） ===");
await walkDog(true)
  .then((value) => {
    console.log(value);
    return cleanKitchen(false);
  })
  .then((value) => {
    console.log(value);
    return takeOutTrash(true); // 不会被执行
  })
  .then((value) => {
    console.log(value);
    console.log("全部家务完成！"); // 不会被执行
  })
  .catch((error) => {
    console.error("捕获异常:", error);
  })
  .finally(() => {
    console.log("Promise 流程结束（finally 总会执行）");
  });
```

本地 Node.js v18.19.1 实测输出：

```text
=== [测试 1] Promise 链式调用（全部成功） ===
你遛完狗了 🐕
你打扫完厨房了 🧹
你倒完垃圾了 ♻️
全部家务完成！
Promise 流程结束（finally 总会执行）

=== [测试 2] Promise 链式调用（中途 reject 短路） ===
你遛完狗了 🐕
捕获异常: 厨房还没打扫！
Promise 流程结束（finally 总会执行）
```

观察测试 2 的输出可以发现 Promise 链最强大的特性：**集中式错误短路**——只要链条上任意一环调用了 `reject`，后续所有 `.then()` 都会自动跳过，错误一路直达底部的 `.catch()` 统一处理。

---

## 二、`async / await`：用同步的写法驾驭异步代码（10:52:24）

虽然 `.then()` 链已经拉平了回调地狱，但写长了依然满屏回调箭头。ES2017 引入的 **`async / await`** 让异步代码读起来就像普通同步代码一样自然：
- **`async`**：加在函数声明前面，使该函数**永远返回一个 Promise**（哪怕你 `return 42`，外部收到的也是 `Promise.resolve(42)`）；
- **`await`**：只能在 `async` 函数内部（或 ES 模块顶层）使用，它会**暂停当前 `async` 函数的继续执行**（注意：绝不会阻塞整个浏览器主线程，主线程照常响应点击和动画），直到右侧的 Promise 兑现并直接解包出结果值；如果右侧 Promise 被拒绝，则会像普通异常一样直接抛出，完美被 `try / catch` 接住！

### 2.1 用 `async / await` 重写家务流程

```javascript
// async_chores.mjs —— 复用上面的 walkDog / cleanKitchen / takeOutTrash
async function doChores() {
  try {
    // 依次等待前一个 Promise 兑现后再进入下一行
    const walkResult = await walkDog(true);
    console.log(walkResult);

    const cleanResult = await cleanKitchen(true);
    console.log(cleanResult);

    const trashResult = await takeOutTrash(true);
    console.log(trashResult);

    console.log("你已通过 async/await 完成所有家务！");
  } catch (error) {
    // 任意一个 await 发生 reject，都会立刻跳入这里统一捕获
    console.error("执行中断:", error);
  }
}

doChores();
```

本地 Node.js 实测输出：

```text
你遛完狗了 🐕
你打扫完厨房了 🧹
你倒完垃圾了 ♻️
你已通过 async/await 完成所有家务！
```

### 2.2 进阶区分：串行 `await` 与并发 `Promise.all`

如果 3 个异步任务**互相独立**（例如同时请求用户信息、未读消息数、系统公告，彼此不依赖对方的结果），逐行写 3 个 `await` 会让总耗时变成 `t1 + t2 + t3`。此时应使用 **`Promise.all([p1, p2, p3])`** 同时发出全部请求，总耗时仅为最慢的那一个 `max(t1, t2, t3)`：

```javascript
// 三个彼此独立的任务并发启动，全部完成后一次性解构结果
const [walkResult, cleanResult, trashResult] = await Promise.all([
  walkDog(true),
  cleanKitchen(true),
  takeOutTrash(true),
]);
```

> [!WARNING]
> **常见坑点 1：异步编程最容易踩的 3 个致命陷阱**
> 1. **`forEach` 里写 `async/await` 不会按顺序等待！**
>    `array.forEach(async (item) => { await fetch(...); })` 只会瞬间把所有异步回调并发甩出去，根本不会等上一项完成再跑下一项。需要顺序等待时，请改用 `for (const item of array) { await ... }`；需要并发并等全部结束时，请用 `await Promise.all(array.map(item => ...))`。
> 2. **`fetch()` 遇到 HTTP `404` / `500` 不会触发 `reject`！**
>    只有在断网、DNS 失败、CORS 拦截或请求被中止时 `fetch()` 才会 `reject`。只要服务器正常返回了 HTTP 响应（哪怕是 `404 Not Found` 或 `500 Internal Server Error`），`fetch()` 依然会 **resolve**，只是 `response.ok` 为 `false`！因此每次 `fetch()` 后都**必须手动检查 `if (!response.ok) throw new Error(...)`**。
> 3. **忘记写 `.catch()` 或 `try / catch`**：未处理的 `reject` 会在 Node.js 中直接导致进程崩溃（`UnhandledPromiseRejection`），在浏览器中也会产生难以追踪的静默异常。

---

## 三、JSON 数据格式与序列化 / 反序列化（10:57:00）

前后端之间无法直接通过网线传输内存里的 JavaScript 对象，必须把对象编码成跨语言通用的纯文本格式——**JSON（JavaScript Object Notation）**。

### 3.1 JSON 语法的 4 条铁律（区别于普通 JS 对象字面量）

1. **所有键名（Key）必须用双引号 `""` 包裹**（单引号或不加引号都不合法）；
2. **字符串值也必须使用双引号 `""`**；
3. **禁止尾随逗号（Trailing Comma）**（最后一个属性或数组元素后面不能多写一个 `,`）；
4. **不支持注释、函数、`undefined` 与 `Symbol`**（仅支持对象 `{}`、数组 `[]`、字符串、数字、布尔值 `true/false`、`null` 这 6 种值）。

### 3.2 `JSON.stringify()` 与 `JSON.parse()` 实测

```javascript
// json_demo.mjs —— Node.js 实测 JSON 序列化与反序列化细节
const person = {
  name: "Spongebob",
  age: 30,
  isEmployed: true,
  hobbies: ["Jellyfishing", "Karate", "Cooking"],
  secretFn: () => "会被忽略", // 函数在 JSON 中不存在，stringify 时自动丢弃
  emptyField: undefined,      // undefined 属性也会在 stringify 时自动丢弃
};

// 1. 序列化：JS 对象 -> JSON 字符串（第 2 参数 replacer 传 null，第 3 参数 2 表示缩进 2 空格美化）
const jsonString = JSON.stringify(person, null, 2);
console.log("序列化后的 JSON 字符串：\n" + jsonString);

// 2. 反序列化：JSON 字符串 -> 全新的 JS 内存对象
const parsedObj = JSON.parse(jsonString);
console.log("反序列化结果 name:", parsedObj.name, "| hobbies[1]:", parsedObj.hobbies[1]);
console.log("secretFn 是否保留:", "secretFn" in parsedObj);
```

本地 Node.js v18.19.1 实测输出：

```text
序列化后的 JSON 字符串：
{
  "name": "Spongebob",
  "age": 30,
  "isEmployed": true,
  "hobbies": [
    "Jellyfishing",
    "Karate",
    "Cooking"
  ]
}
反序列化结果 name: Spongebob | hobbies[1]: Karate
secretFn 是否保留: false
```

在浏览器中，如果同源目录下存在一个静态文件 `people.json`，你可以直接通过 `fetch("people.json").then(res => res.json()).then(data => ...)` 读取并自动完成 `JSON.parse()`（注意：直接双击 `file://` 打开本地 HTML 时，浏览器因同源安全策略会拦截对本地 `.json` 的 `fetch`，请使用 `python3 -m http.server 8000` 或 VS Code Live Server 通过 `http://127.0.0.1:8000` 访问）。

> [!TIP]
> **逆向视角衔接 1：`JSON.stringify` 与 `JSON.parse` 是 Web 逆向的“明文咽喉”**
> 很多现代前端页面会对接口请求体进行 AES / RSA 加密，或者对响应数据做自定义密文解码，源码又经过了压缩混淆，直接看 `Network` 面板全是一堆乱码密文。
> 但是无论加密算法藏得多深，**绝大多数业务代码在加密之前，都得先把 JS 业务对象通过 `JSON.stringify(payload)` 转成 JSON 字符串；收到密文解密完成后，又得调用 `JSON.parse(plaintext)` 把明文还原回 JS 对象渲染页面**！
> 因此，在授权调试与安全审计中，只需在控制台对 `JSON.stringify` 或 `JSON.parse` 做轻量观测包装（仅在包含目标关键词如 `"password"` / `"token"` 时打印或触发 `debugger`），就能一眼穿透混淆迷雾，直接顺着调用栈锁定加解密函数的精确位置！

---

## 四、Fetch API：现代浏览器的网络请求引擎（11:07:07）

从 `11:07:07` 开始，Bro Code 用经典的 PokeAPI 演示了如何通过 **`fetch()`** 从远端 HTTP API 拉取数据。`fetch()` 最关键的设计在于它是**两阶段异步流**：
1. **第一次 `await fetch(url, options)`**：一旦服务器把 **HTTP 响应头与状态码**发回，Promise 立刻兑现为 `Response` 对象（此时庞大的响应体可能还没传完）；
2. **第二次 `await response.json()`**（或 `.text()` / `.blob()`）：等响应体数据流彻底接收完毕，再把它解析为 JS 对象。

下面用一张时序图梳理完整的数据流动（同时标出你在授权调试时常观察的拦截层位置）：

```mermaid
sequenceDiagram
    participant Page as "页面业务 JS"
    participant Hook as "可选: 调试日志包装层"
    participant Browser as "浏览器 Fetch 引擎"
    participant Server as "后端 HTTP API"

    Page->>Hook: "fetch(url, { method, headers, body })"
    Hook->>Browser: "透传调用原始 fetch()"
    Browser->>Server: "发送 HTTP 请求报文 (含 Headers 与 JSON Body)"
    Server-->>Browser: "返回 HTTP 响应头 (200 OK / 404) 与响应体流"
    Browser-->>Hook: "第 1 次 await 兑现: Response 对象"
    Hook->>Hook: "response.clone() 读取副本日志 (不破坏原流)"
    Hook-->>Page: "返回原始 Response"
    Page->>Page: "校验 if (!response.ok) throw Error"
    Page->>Browser: "第 2 次 await: response.json()"
    Browser-->>Page: "返回解析后的 JS 对象，安全写入 DOM"
```

### 4.1 常见 `GET` 与 `POST` 写法速查

```javascript
// 1. 标准 GET 请求
const getRes = await fetch("https://pokeapi.co/api/v2/pokemon/pikachu");
if (!getRes.ok) throw new Error(`HTTP 错误: ${getRes.status}`);
const pokemon = await getRes.json();

// 2. 标准 POST 请求（发送 JSON 请求体与自定义请求头）
const postRes = await fetch("https://api.example.com/v1/items", {
  method: "POST",
  headers: {
    "Content-Type": "application/json",
    "X-Client-Version": "1.0.0",
  },
  body: JSON.stringify({ name: "shield", level: 5 }),
});
```

### 4.2 零外网依赖完整实验：本地 Mock API + `fetch()` + 响应审计包装

为了让你在断网环境下也能 100% 复现原课的宝可梦接口查询（并亲手验证 `200 OK` 与 `404 Not Found` 的差异），下面给出一段在本地 Node.js v18+ 直接运行的完整脚本：先在 `127.0.0.1` 临时起一个极简 HTTP 接口，再用 `fetch()` 调用它。

```javascript
// fetch_local_lab.mjs —— 运行命令：node fetch_local_lab.mjs
import http from "node:http";

// 1. 模拟远端 PokeAPI 数据库
const mockDb = {
  pikachu: { id: 25, name: "pikachu", height: 4, weight: 60, types: ["electric"] },
  charmander: { id: 4, name: "charmander", height: 6, weight: 85, types: ["fire"] },
};

// 2. 启动仅监听本机回环地址的本地 Mock API 服务
const server = http.createServer((req, res) => {
  res.setHeader("Content-Type", "application/json; charset=utf-8");
  const url = new URL(req.url, "http://127.0.0.1");

  if (url.pathname.startsWith("/api/pokemon/")) {
    const key = url.pathname.replace("/api/pokemon/", "").toLowerCase();
    if (mockDb[key]) {
      res.writeHead(200);
      res.end(JSON.stringify(mockDb[key]));
    } else {
      res.writeHead(404);
      res.end(JSON.stringify({ error: "Pokemon not found", query: key }));
    }
    return;
  }
  res.writeHead(404);
  res.end(JSON.stringify({ error: "Not Found" }));
});

await new Promise((resolve) => server.listen(0, "127.0.0.1", resolve));
const { port } = server.address();
const baseUrl = `http://127.0.0.1:${port}`;

// 3. 标准业务查询函数：演示两次 await 与 response.ok 防护
async function fetchPokemon(name) {
  try {
    // 使用 encodeURIComponent 防止用户输入特殊字符（如 ? & / #）破坏 URL 路径结构
    const response = await fetch(`${baseUrl}/api/pokemon/${encodeURIComponent(name)}`);

    // 关键校验：404 不会让 fetch 抛异常，必须靠 response.ok 识别
    if (!response.ok) {
      throw new Error(`HTTP 请求失败，状态码：${response.status}`);
    }

    const data = await response.json();
    console.log(`业务读取成功 -> #${data.id} ${data.name} (属性: ${data.types.join(", ")})`);
  } catch (err) {
    console.error(`业务捕获错误 -> ${err.message}`);
  }
}

await fetchPokemon("pikachu");
await fetchPokemon("missingno");

server.close();
```

本地 Node.js v18.19.1 实测输出：

```text
业务读取成功 -> #25 pikachu (属性: electric)
业务捕获错误 -> HTTP 请求失败，状态码：404
```

> [!TIP]
> **逆向视角衔接 2：拦截 `window.fetch` / `XMLHttpRequest` 追踪请求签名与异步调用栈**
> 在浏览器端调试自有应用或分析授权靶场接口时，如果你在 `Network` 面板发现某个 `/api/order` 请求多了一个奇怪的请求头 `X-Signature: 9f8a...`，想搞清楚这个签名到底是谁算出来的，有两条黄金路径：
> 1. **DevTools 原生 XHR/Fetch 断点**：在 Chrome DevTools **Sources → XHR/fetch Breakpoints** 输入 URL 关键词（如 `/api/order`），浏览器会在调用 `fetch()` 发包的瞬间自动暂停；
> 2. **控制台无侵入包装 `window.fetch`**（原理见课后练习 3）：保存 `const origFetch = window.fetch`，包装后打印出 `url`、`init.headers`、`init.body`，命中目标接口时执行 `debugger` 断住；
> 3. **关键技巧：勾选 DevTools 的 Async 调用栈**：因为接口调用经常跨越多个 `await` / `Promise.then`，在 **Call Stack** 面板里沿着标记为 `(async)` 的灰色栈帧继续往上翻，就能一路追回最初拼接参数与生成 `X-Signature` 的函数！下一模块 **W.2 Chrome DevTools F12 抓包与断点调试**将手把手带你实操这些断点技巧。

---

## 五、收官综合实战：Weather App 天气查询应用与前端安全防线（11:21:22）

原视频最后 38 分钟（`11:21:22–12:00:00`）用一整套 **Weather App** 把全课 16 讲的知识点串成闭环：
- 监听表单 `submit` 事件并调用 `event.preventDefault()` 阻止整页刷新；
- 使用 `async / await` + `fetch()` 请求天气接口（原课采用 OpenWeatherMap Current Weather API）；
- 利用**对象解构赋值**从复杂的嵌套 JSON 中精准提取 `name`、`main.temp`、`main.humidity`、`weather[0].description` 与 `weather[0].id`；
- 动态创建 DOM 节点、使用 `classList.add(...)` 赋予样式，通过 `textContent` 安全渲染温度（开尔文转摄氏度 `(temp - 273.15).toFixed(1)`）与天气 Emoji；
- 当城市为空或接口返回 404 时，渲染清晰的红色错误提示卡片。

### 5.1 完整可复现单文件代码（`weather-app.html`）

为了确保你**无需注册 API Key、即使离线也能立即在浏览器体验完整异步交互与错误处理**，下面这份 `weather-app.html` 在 100% 忠实还原原课数据解构与 DOM 渲染逻辑的基础上，默认开启**内置异步模拟模式（支持 `Beijing`、`Tokyo`、`London`、`New York` 及任意错误城市测试 404）**，同时保留了原课真实的 OpenWeatherMap `fetch` 分支，填入你自己的免费 API Key 并把 `USE_DEMO_MODE` 改为 `false` 即可无缝切换联网查询！

```html
<!DOCTYPE html>
<html lang="zh-CN">
<head>
  <meta charset="UTF-8" />
  <title>第 16 课收官实战 - Weather App 天气查询</title>
  <style>
    body {
      font-family: Arial, sans-serif;
      background-color: #f1f5f9;
      margin: 0;
      padding: 28px;
      display: flex;
      flex-direction: column;
      align-items: center;
    }
    .weatherForm { margin-bottom: 24px; display: flex; gap: 10px; }
    .cityInput {
      padding: 10px 14px;
      font-size: 1.2rem;
      font-weight: bold;
      border: 2px solid #cbd5e1;
      border-radius: 10px;
      width: 260px;
    }
    button[type="submit"] {
      padding: 10px 20px;
      font-size: 1.2rem;
      font-weight: bold;
      background-color: hsl(142, 65%, 42%);
      color: white;
      border: none;
      border-radius: 10px;
      cursor: pointer;
    }
    button[type="submit"]:hover { background-color: hsl(142, 65%, 35%); }
    .hint { color: #475569; margin-bottom: 18px; font-size: 0.95rem; }
    .card {
      background: linear-gradient(180deg, hsl(210, 100%, 72%), hsl(38, 100%, 72%));
      padding: 36px 48px;
      border-radius: 14px;
      box-shadow: 0 8px 20px rgba(15, 23, 42, 0.2);
      min-width: 280px;
      display: none; /* 默认隐藏，查询后切换为 flex */
      flex-direction: column;
      align-items: center;
    }
    .card.visible { display: flex; }
    .cityDisplay, .tempDisplay { font-size: 2.6rem; font-weight: bold; color: #0f172a; margin: 6px 0; }
    .humidityDisplay { font-weight: bold; font-size: 1.2rem; margin: 8px 0; }
    .descDisplay { font-style: italic; font-weight: bold; font-size: 1.4rem; margin: 6px 0; }
    .weatherEmoji { margin: 8px 0; font-size: 5rem; }
    .errorDisplay { font-size: 1.4rem; font-weight: bold; color: #b91c1c; }
  </style>
</head>
<body>
  <form class="weatherForm">
    <input type="text" class="cityInput" placeholder="输入城市，如 Beijing / Tokyo" />
    <button type="submit">查询天气</button>
  </form>
  <div class="hint">提示：当前为离线演示模式，支持查询 Beijing / Tokyo / London / New York，输入其他词可测试 404 错误提示</div>

  <div class="card"></div>

  <script>
    // =========================================================================
    // 配置开关：true 使用内置离线异步模拟数据；false 切换为 OpenWeatherMap 真实接口
    // 安全提醒：生产环境切勿把真实 API Key 写在前端 JS 里，必须通过自有后端代理转发！
    // =========================================================================
    const USE_DEMO_MODE = true;
    const OPENWEATHER_API_KEY = "YOUR_API_KEY_HERE";

    // 内置离线模拟数据（与 OpenWeatherMap 返回的 JSON 嵌套结构 100% 对齐）
    const DEMO_WEATHER_DB = {
      beijing: { name: "Beijing", main: { temp: 295.45, humidity: 42 }, weather: [{ id: 800, description: "clear sky" }] },
      tokyo: { name: "Tokyo", main: { temp: 291.85, humidity: 78 }, weather: [{ id: 501, description: "moderate rain" }] },
      london: { name: "London", main: { temp: 286.15, humidity: 81 }, weather: [{ id: 803, description: "broken clouds" }] },
      "new york": { name: "New York", main: { temp: 274.25, humidity: 65 }, weather: [{ id: 601, description: "light snow" }] },
    };

    const weatherForm = document.querySelector(".weatherForm");
    const cityInput = document.querySelector(".cityInput");
    const card = document.querySelector(".card");

    // 1. 监听表单 submit（支持点击按钮与回车提交），注意回调本身标记为 async
    weatherForm.addEventListener("submit", async (event) => {
      event.preventDefault(); // 必须阻止表单默认的整页跳转刷新

      const city = cityInput.value.trim();
      if (!city) {
        displayError("请输入城市名称！");
        return;
      }

      try {
        const weatherData = await getWeatherData(city);
        displayWeatherInfo(weatherData);
      } catch (error) {
        console.error("[WeatherApp Error]", error);
        displayError(error.message);
      }
    });

    // 2. 异步拉取天气 JSON 数据
    async function getWeatherData(city) {
      if (USE_DEMO_MODE) {
        // 模拟 250ms 网络延迟，完整体验异步 Promise 流程
        await new Promise((resolve) => setTimeout(resolve, 250));
        const record = DEMO_WEATHER_DB[city.toLowerCase()];
        if (!record) {
          throw new Error(`未找到城市 "${city}"（模拟 HTTP 404）`);
        }
        return record;
      }

      // 真实联网模式：使用 encodeURIComponent 防止特殊字符破坏查询串
      const apiUrl = `https://api.openweathermap.org/data/2.5/weather?q=${encodeURIComponent(city)}&appid=${OPENWEATHER_API_KEY}`;
      const response = await fetch(apiUrl);
      if (!response.ok) {
        throw new Error(`无法获取天气数据（HTTP ${response.status}）`);
      }
      return await response.json();
    }

    // 3. 结构化解构 JSON 并使用 textContent 安全渲染 DOM
    function displayWeatherInfo(data) {
      // 嵌套解构：一次性提取城市名、开尔文温度、湿度、天气描述与天气编码
      const {
        name: city,
        main: { temp, humidity },
        weather: [{ description, id }],
      } = data;

      // 清空上一次查询生成的子节点并显示卡片
      card.textContent = "";
      card.classList.add("visible");

      const cityDisplay = document.createElement("h1");
      const tempDisplay = document.createElement("p");
      const humidityDisplay = document.createElement("p");
      const descDisplay = document.createElement("p");
      const weatherEmoji = document.createElement("p");

      // 使用 textContent 而非 innerHTML，从根源阻断 DOM 型 XSS 注入
      cityDisplay.textContent = city;
      tempDisplay.textContent = `${(temp - 273.15).toFixed(1)}°C`;
      humidityDisplay.textContent = `湿度：${humidity}%`;
      descDisplay.textContent = description;
      weatherEmoji.textContent = getWeatherEmoji(id);

      cityDisplay.classList.add("cityDisplay");
      tempDisplay.classList.add("tempDisplay");
      humidityDisplay.classList.add("humidityDisplay");
      descDisplay.classList.add("descDisplay");
      weatherEmoji.classList.add("weatherEmoji");

      card.append(cityDisplay, tempDisplay, humidityDisplay, descDisplay, weatherEmoji);
    }

    // 4. 根据 OpenWeatherMap 官方天气状态码区间返回对应 Emoji
    function getWeatherEmoji(weatherId) {
      switch (true) {
        case weatherId >= 200 && weatherId < 300: return "⛈️";
        case weatherId >= 300 && weatherId < 400: return "🌦️";
        case weatherId >= 500 && weatherId < 600: return "🌧️";
        case weatherId >= 600 && weatherId < 700: return "❄️";
        case weatherId >= 700 && weatherId < 800: return "🌫️";
        case weatherId === 800: return "☀️";
        case weatherId >= 801 && weatherId < 810: return "☁️";
        default: return "❓";
      }
    }

    // 5. 错误卡片兜底展示
    function displayError(message) {
      const errorDisplay = document.createElement("p");
      errorDisplay.textContent = message;
      errorDisplay.classList.add("errorDisplay");

      card.textContent = "";
      card.classList.add("visible");
      card.appendChild(errorDisplay);
    }
  </script>
</body>
</html>
```

> [!WARNING]
> **常见坑点 2：前端安全与合规的两条红线（结合 Weather App 实战）**
> 1. **绝对不要把生产环境的私密 API Key 硬编码在前端 JS 中**：原课为了 30 分钟内纯前端跑通演示，直接把 `apiKey` 写在了客户端代码里。但在真实公网应用中，任何发给浏览器的 JS 文件都是完全公开的——在 DevTools 的 `Sources` 或 `Network` 面板中只需 1 秒就能看到明文密钥，极易导致额度被盗刷。正确架构是：前端请求自己的后端接口 `/api/weather?city=Beijing`，由后端安全保管密钥、做频率限制并代发请求。
> 2. **永远不要用 `innerHTML` 拼接外部 API 数据或用户输入**：本例中所有展示字段都刻意使用了 `textContent`。假设你贪图省事写成了 ``card.innerHTML = `<h1>${city}</h1>` ``，一旦恶意用户输入 `<img src=x onerror=alert(1)>` 或上游接口返回未转义的 HTML，就会立刻触发 **DOM 型 XSS（跨站脚本漏洞）**。

恭喜你！到这里你已经完整学完了 **W.1 Bro Code JavaScript（全部 16 课）** 的核心体系。在翻开下一模块之前，让我们把整套 JS 课程与 Web / JS 逆向方向做一次全景衔接：

> [!TIP]
> **逆向视角衔接 3：W.1 全课收官地图——从 JavaScript 基础迈向浏览器逆向实战**
> 回顾你走过的 16 课，每一个 JS 核心特性在 Web 逆向与安全分析中都有直接对应的战场：
> - **第 10 课（Getter / Setter 与类原型）** → 属性拦截 Hook（`Object.defineProperty` / `Proxy`）与原型链污染审计；
> - **第 12 课（闭包与模块化）** → 识别前端代码如何用闭包隐藏加密密钥、防调试 `setInterval` 与内部状态机；
> - **第 14–15 课（DOM、事件、`NodeList`、`classList`）** → 用事件监听器断点与 DOM 属性修改断点快速切入混淆逻辑；
> - **第 16 课（Promise、`async/await`、JSON、`Fetch API`）** → 串联异步调用栈、拦截 `JSON.stringify` 明文咽喉与 `fetch` 签名请求。
>
> 接下来进入 **W.2 Chrome DevTools F12 抓包与断点调试**，我们将把这些语言能力全面升级为浏览器实战调试武器！

---

## 课后动手小练习

### 练习 1：给 `fetch()` 加上超时中断（`AbortController`）与容错并发（`Promise.allSettled`）

**题目要求**：
原生的 `fetch()` 默认没有超时时间——如果目标接口卡死，请求可能会一直挂起。
请编写一个工具函数 `fetchWithTimeout(url, options, timeoutMs)`：
1. 使用浏览器与 Node.js 内置的 `AbortController` 与 `setTimeout` 在超过 `timeoutMs` 毫秒后自动中止请求，并抛出易读的中文超时错误；
2. 无论成功还是失败，必须在 `finally` 中调用 `clearTimeout` 清理定时器，防止内存与句柄泄漏；
3. 使用 `Promise.allSettled()` 同时并发调用一个“快接口（30ms 返回）”和一个“慢接口（400ms 返回，超时阈值设为 150ms）”，分别打印成功与超时结果（不能像 `Promise.all` 那样因其中一个失败就丢弃另一个已成功的结果）。

<details>
<summary>点击查看参考答案与解析</summary>

下面代码可在 Node.js v18+ 直接运行验证（自带本地 Mock 慢接口）：

```javascript
// ex1_timeout_and_allsettled.mjs
import http from "node:http";

async function fetchWithTimeout(url, options = {}, timeoutMs = 200) {
  const controller = new AbortController();
  const timerId = setTimeout(() => controller.abort(), timeoutMs);

  try {
    // 将 controller.signal 绑定到 fetch 选项中
    const response = await fetch(url, { ...options, signal: controller.signal });
    if (!response.ok) {
      throw new Error(`HTTP ${response.status}`);
    }
    return await response.json();
  } catch (err) {
    if (err.name === "AbortError") {
      throw new Error(`请求超时（超过 ${timeoutMs}ms）：${url}`);
    }
    throw err;
  } finally {
    // 无论请求成功、HTTP 失败还是超时，都要清除定时器
    clearTimeout(timerId);
  }
}

// 启动本地模拟快/慢接口的临时测试服务器
const server = http.createServer((req, res) => {
  const delay = req.url === "/slow" ? 400 : 30;
  setTimeout(() => {
    res.writeHead(200, { "Content-Type": "application/json" });
    res.end(JSON.stringify({ path: req.url, ok: true }));
  }, delay);
});

await new Promise((r) => server.listen(0, "127.0.0.1", r));
const { port } = server.address();
const base = `http://127.0.0.1:${port}`;

// 使用 Promise.allSettled 容错并发：单个超时不影响收集其他接口的结果
const results = await Promise.allSettled([
  fetchWithTimeout(`${base}/fast`, {}, 150),
  fetchWithTimeout(`${base}/slow`, {}, 150),
]);

for (const item of results) {
  if (item.status === "fulfilled") {
    console.log("成功:", item.value);
  } else {
    console.log("失败:", item.reason.message);
  }
}

server.close();
```

本地 Node.js v18.19.1 实测输出：

```text
成功: { path: '/fast', ok: true }
失败: 请求超时（超过 150ms）：http://127.0.0.1:38913/slow
```

**核心解析**：
- `Promise.all()` 属于“全有或全无（Fail-fast）”模式，只要数组中有一个 Promise 拒绝，整个 `Promise.all` 会立刻抛错；
- `Promise.allSettled()` 则会耐心等待全部任务落定，每一项返回 `{ status: "fulfilled", value }` 或 `{ status: "rejected", reason }`，非常适合批量探测与多源数据聚合场景。

</details>

---

### 练习 2：剖析 `fetch()` 的异常分类——网络错误 vs HTTP 业务错误

**题目要求**：
下面这段代码看似写了 `try / catch`，但实际运行中如果接口返回 `HTTP 404`（且响应体是一段 HTML 错误页而非 JSON），它会报出一个极其令人困惑的错误：`SyntaxError: Unexpected token '<', "<html>..." is not valid JSON`，完全掩盖了真正的 `404` 原因。请指出原因并重构该函数。

```javascript
async function badFetch(url) {
  try {
    const res = await fetch(url);
    return await res.json();
  } catch (err) {
    console.error("请求出错:", err.message);
  }
}
```

<details>
<summary>点击查看参考答案与解析</summary>

**问题根因**：
1. `fetch()` 在收到 `HTTP 404` 时并不会 `reject`，代码直接往下执行了 `await res.json()`；
2. 服务器返回的 `404` 页面是 `<html>...</html>` 而不是合法 JSON，导致 `res.json()` 解析崩溃，抛出了 `SyntaxError`，开发者误以为是 JSON 格式错了，实际上是 URL 根本不存在！
3. 另外，`catch` 块里只打印日志而没有重新抛出或返回明确状态，调用方拿到的将是静默的 `undefined`。

**规范重构写法**：

```javascript
class HttpError extends Error {
  constructor(status, statusText, bodyPreview) {
    super(`HTTP ${status} ${statusText}: ${bodyPreview}`);
    this.name = "HttpError";
    this.status = status;
  }
}

async function safeFetchJson(url, options = {}) {
  const response = await fetch(url, options);

  // 先检查 HTTP 状态码，再检查 Content-Type，最后才解析 JSON
  if (!response.ok) {
    const text = await response.text();
    throw new HttpError(response.status, response.statusText, text.slice(0, 120));
  }

  const contentType = response.headers.get("content-type") || "";
  if (!contentType.includes("application/json")) {
    throw new TypeError(`期望返回 JSON，实际 Content-Type 为: ${contentType}`);
  }

  return await response.json();
}
```

</details>

---

### 练习 3：授权本地实验——编写不破坏原响应流的 `fetch` 审计日志包装器

**题目要求**：
在本地调试自己的前端页面时，很多人尝试写一个 `fetch` 包装函数打印每个接口返回的 JSON，却常常遇到 `TypeError: Body is unusable / body stream already read` 报错，导致页面本身白屏崩溃。
请解释**为什么会出现该错误**，并编写一个安全的 `createAuditedFetch(origFetch)` 装饰器：记录每个请求的 HTTP 方法、URL、状态码、耗时（ms）与前 80 字符的 JSON 响应预览，同时保证业务代码后续调用 `response.json()` 100% 正常。

<details>
<summary>点击查看参考答案与解析</summary>

**为什么会报 `body stream already read`？**
因为 `Response.body` 是一个**一次性可读流（ReadableStream）**。一旦你的日志包装函数调用了 `await response.json()` 或 `await response.text()`，响应体流就已经被读空并标记为 `bodyUsed = true`。当原始 `response` 返回给页面业务代码、业务代码再次调用 `response.json()` 时，就会立刻抛出 `TypeError`。

**正确解法：在读取响应体前，先调用 `response.clone()` 复制一份独立的响应副本！**

```javascript
// 安全的 fetch 审计装饰器（仅用于本地调试或授权测试环境）
function createAuditedFetch(origFetch) {
  return async function auditedFetch(input, init = {}) {
    const method = init.method || "GET";
    const start = Date.now();

    // 1. 透传调用原始 fetch
    const response = await origFetch(input, init);
    const elapsed = Date.now() - start;

    // 2. 关键：克隆一份副本供日志消费，绝对不要直接读取原始 response 的 body！
    const cloned = response.clone();
    let preview = "";
    try {
      const data = await cloned.json();
      preview = JSON.stringify(data).slice(0, 80);
    } catch {
      preview = "<non-JSON body>";
    }

    console.log(
      `[Audit] ${method} ${input} -> HTTP ${response.status} (${elapsed}ms) | preview: ${preview}`
    );

    // 3. 把完好无损（bodyUsed === false）的原始 response 交还给业务代码
    return response;
  };
}
```

本地 Node.js v18.19.1 配合第四节 Mock API 实测输出：

```text
[Audit] GET http://127.0.0.1:46221/api/pokemon/pikachu -> HTTP 200 (73ms) | preview: {"id":25,"name":"pikachu","height":4,"weight":60,"types":["electric"]}
业务读取成功 -> #25 pikachu (属性: electric)
[Audit] GET http://127.0.0.1:46221/api/pokemon/missingno -> HTTP 404 (3ms) | preview: {"error":"Pokemon not found","query":"missingno"}
业务捕获错误 -> HTTP 请求失败，状态码：404
```

**逆向调试延申**：在 Chrome DevTools Console 中调试本地页面时，只需把 `window.fetch = createAuditedFetch(window.fetch.bind(window));` 执行一次（注意用 `.bind(window)` 绑定正确上下文），即可在不修改源码、不破坏页面响应流的前提下，实时观测每一个异步接口的完整耗时与 JSON 摘要。

</details>

<!-- NEXT_STEP_NAV_START -->
---

> ⬅️ 上一课：[鼠标/键盘事件、NodeList、classList 与交互实战](./15-dom-events-nodelists-and-classlist.md) ｜ 📖 [本课目录](./README.md) ｜ ➡️ 下一站：[Web 支线下一站](../02-chrome-devtools-debugging/01-network-panel-traffic-analysis.md)

> [!TIP]
> **🧭 JavaScript 语法、DOM 与异步基础已打通！**
>
> - **Web 支线下一站**：[进入 **W.2 Chrome DevTools (F12) 抓包与断点调试（2 课）**](../02-chrome-devtools-debugging/01-network-panel-traffic-analysis.md)
