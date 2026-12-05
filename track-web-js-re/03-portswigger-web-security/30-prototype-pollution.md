# JavaScript 原型链查找、对象合并边界与原型污染防御（What is prototype pollution?）

> 📍 **当前位置**：[首页](../../README.md) › [🧭 通关向导](../../LEARNING-PATH.md) › [补充支线](../README.md) › [W.5 PortSwigger Web 安全实验室（32 专题）](./README.md) › 第 10 / 32 课

> | 项目 | 内容 |
> | :--- | :--- |
> | **所属阶段** | [补充支线：Web / JavaScript 逆向方向](../README.md) |
> | **所属课程** | [W.3 PortSwigger Web Security Academy（全 32 个官网专题）](./README.md)（第 30 / 32 课） |
> | **原课程直达** | [What is prototype pollution? — PortSwigger Web Security Academy](https://portswigger.net/web-security/prototype-pollution) |
> | **时长 / 章节范围** | PortSwigger 官网专题（ECMA-262 `[[Prototype]]` 原型链查找、递归合并越界、Source/Gadget/Sink 数据流模型、URL/JSON/`postMessage` 输入源、动静态调试审计与纵深防御加固） |
> | **前置知识** | 完成 [29 Race conditions](./29-race-conditions.md) 与 [14 DOM-based vulnerabilities](./14-dom-based.md)，熟悉 JavaScript 对象继承、JSON 解析、DOM API 与 Node.js 基础 |
> | **资料溯源与严谨度标注** | 基于 PortSwigger Web Security Academy 官网 *What is prototype pollution?* 专题正文与大纲，并对照 ECMA-262 规范及 Node.js / V8 引擎机制编写；文中本地 Node.js 教学实验均已实测验证，全文采用大学计算机安全与前后端防御工程视角 |

---

## 本节学习目标

学完本课，你将能够：

1. 从 **ECMA-262 规范**与 **V8 对象内存布局**视角，阐明 `[[Prototype]]` 内部槽、`__proto__` 访问器、`constructor.prototype` 与 `[[Get]]` 原型链回退查找原理。
2. 解释递归对象合并如何越过局部对象边界修改全局 `Object.prototype`，并辨析 `JSON.parse`、`{ ... }` 展开、`Object.assign` 与递归合并的底层差异。
3. 掌握原型污染三要素数据流模型（**Source → Gadget → Sink**），理解配置回退与 `Object.defineProperty` 描述符继承等隐蔽边界机理。
4. 运用静态 AST 审计、Chrome DevTools / Node.js 访问器断点与原型快照比对，系统定位客户端与服务端原型完整性缺陷。
5. 在本地运行机制与修复对比实验，并在工程中落地“**Schema 白名单 + 键名拦截 + `Object.create(null)`/`Map` + `Object.freeze` + `--disable-proto`**”多层纵深防御。

---

## 核心英文术语对照表

| 英文术语 | 中文含义 | 本课核心理解 |
| :--- | :--- | :--- |
| **Prototype Pollution** | 原型污染 | 外部可控键名通过对象写入路径修改共享原型（常为 `Object.prototype`），使新增属性被其他普通对象隐式继承的缺陷 |
| **`[[Prototype]]` Internal Slot** | 内部原型槽 | ECMA-262 定义在每个对象上的隐藏指针，指向其原型对象（普通对象默认指向 `Object.prototype`，链尾为 `null`） |
| **`Object.prototype`** | 全局对象原型 | 同一运行时内绝大多数普通对象共享的顶层原型单例，承载 `toString`、`constructor` 等内置成员 |
| **`__proto__` Accessor** | 原型访问器 | 定义在 `Object.prototype` 上的历史遗留 getter/setter，读写 `obj.__proto__` 会直接访问或修改其 `[[Prototype]]` |
| **`constructor.prototype`** | 构造器原型路径 | 经由继承属性 `obj.constructor` 取得 `Object` 构造函数，再经 `.prototype` 抵达 `Object.prototype` 的第二条路径 |
| **Prototype Chain Lookup** | 原型链查找 | 执行 `[[Get]]` 时，若自有属性表未命中则沿 `[[Prototype]]` 逐级上溯直至 `null` 的求值规则 |
| **Recursive Merge** | 递归对象合并 | 逐层合并嵌套源对象到目标对象的常见工具逻辑；未过滤原型敏感键时易引发跨对象越界写入 |
| **Prototype Pollution Source** | 原型污染源 | 将外部可控键名送入未受限合并或路径赋值逻辑的入口（URL 查询串/片段、JSON 输入、Web Messages） |
| **Prototype Pollution Gadget** | 属性传递小工具 | 读取某未在对象自身声明（且未做 `Object.hasOwn` 校验）的可选属性，并将继承值向后传递的代码片段 |
| **Prototype Pollution Sink** | 敏感汇聚点 | 消费 Gadget 传递值并影响渲染、配置或权限边界的敏感函数与接口 |
| **Property Descriptor** | 属性描述符 | 传给 `Object.defineProperty` 的配置对象；若省略 `value`，规范会沿原型链回退查找 |
| **Null-Prototype Object** | 无原型纯净对象 | 通过 `Object.create(null)` 创建的对象，`[[Prototype]]` 为 `null`，彻底切断对 `Object.prototype` 的继承 |

---

## 一、JavaScript 原型链查找机制与对象内存布局

### 1.1 基于委托的原型继承与 `[[Get]]` 查找过程

JavaScript 采用**基于原型的委托继承（Prototype-based Delegation）**。在 V8 堆内存中，每个普通对象除了存储自有属性表（Own Properties），还维护隐藏内部槽 **`[[Prototype]]`**。任意两个彼此独立的业务对象 `userPrefs` 与 `auditSession`，它们的 `[[Prototype]]` 默认指向**同一份全局单例 `Object.prototype`**（其 `[[Prototype]]` 为 `null`）：

```text
V8 堆内存中的对象原型委托拓扑

+-------------------------------+        +-------------------------------+
|  实例对象: userPrefs           |        |  实例对象: auditSession        |
+-------------------------------+        +-------------------------------+
|  自有属性: theme = "light"     |        |  自有属性: userId = 1001       |
|  内部槽 [[Prototype]] ---------+---+  +-+--- 内部槽 [[Prototype]]       |
+-------------------------------+   |  |  +-------------------------------+
                                    v  v
                     +------------------------------------------+
                     |    全局单例: Object.prototype             |
                     +------------------------------------------+
                     |  内置成员: constructor / toString / ...   |
                     |  访问器:   __proto__ (Getter / Setter)    |
                     |  [若发生意外写入]: debugBanner = "DRIFT"  |
                     |  内部槽 [[Prototype]] -> null             |
                     +------------------------------------------+
```

读取 `auditSession.debugBanner` 时，引擎执行 ECMA-262 **`[[Get]]`** 流程：先检索 `auditSession` 自有属性表（命中即返回，形成属性遮蔽）；未命中则沿 `[[Prototype]]` 上溯至 `Object.prototype`；直至链尾 `null` 仍未找到才返回 `undefined`。因为全局 `Object.prototype` 被同一执行上下文内几乎所有对象共享，一旦被任意无关模块写入新属性，所有未显式声明该自有属性的对象都会立刻继承该值。

```mermaid
flowchart LR
    A["读取 auditSession.debugBanner"] --> B["1. 检索 auditSession 自有属性表"]
    B -->|"未命中"| C["2. 沿内部槽上溯至 Object.prototype"]
    C -->|"正常状态未命中"| D["3. 抵达链尾 null 返回 undefined"]
    C -->|"原型已发生非预期写入"| E["命中全局属性并返回异常继承值"]
    F["无关模块误修改 Object.prototype"] -.->|"跨对象隐式传播"| C
```

### 1.2 通往 `Object.prototype` 的两条内置路径

在动态索引 `obj[key]` 场景下，存在两条等价的内置路径可直接抵达全局 `Object.prototype`：

1. **`obj["__proto__"]`**：`__proto__` 是定义在 `Object.prototype` 上的访问器属性（ECMA-262 Annex B）。**读取** `obj["__proto__"]` 触发 getter 返回 `Object.getPrototypeOf(obj)`（即 `Object.prototype` 引用本身）；**赋值** `obj["__proto__"] = p` 触发 setter 修改当前实例的 `[[Prototype]]`。
2. **`obj["constructor"]["prototype"]`**：普通对象继承的 `constructor` 指向内置函数 `Object`，而 `Object.prototype` 指向同一份全局原型单例（`({}).constructor.prototype === Object.prototype` 恒成立）。

> [!TIP]
> **逆向与 V8 调试器观察衔接**：在 Chrome DevTools 或 Node.js `--inspect` 展开对象时，灰色 `[[Prototype]]: Object` 节点即内部原型槽。审计复杂前端 SDK 时，可用 `Object.getOwnPropertyDescriptor(Object.prototype, '__proto__')` 查看访问器定义，并对比 `Object.hasOwn(obj, k)` 与 `k in obj`——前者为 `false` 而后者为 `true`，即可确认该属性来自原型链继承。

---

## 二、原型污染的语言机理与数据流三要素模型

### 2.1 缺陷递归合并为何会越过对象边界

原型污染的根源并非原型链本身，而是**未校验键名的动态嵌套属性写入**——最常见于手写或旧版依赖中的递归合并（`merge` / `extend`）、深拷贝（`cloneDeep`）及路径赋值器（`setByPath`）。当递归函数处理来自 `JSON.parse` 的源对象 `{"__proto__": {"debugBanner": "GLOBAL_DRIFT"}}` 时，核心越界仅需三步：

1. 遍历到 `key = "__proto__"`，`source["__proto__"]` 是 JSON 解析出的普通自有子对象。
2. 判定 `if (!target["__proto__"])` 时，读取 `target["__proto__"]` 触发 getter 返回**非空的全局 `Object.prototype`**，分支被跳过。
3. 递归执行 `merge(target["__proto__"], source["__proto__"])`（等价于 `merge(Object.prototype, { debugBanner: "GLOBAL_DRIFT" })`），下一层循环直接执行 `Object.prototype["debugBanner"] = "GLOBAL_DRIFT"`！

同理，输入 `{"constructor": {"prototype": {"endpoint": "..."}}}` 会依次解引用 `target["constructor"]`（`Object`）与 `Object["prototype"]`（`Object.prototype`），实现同等越界写入。

### 2.2 四种常见对象操作对 `"__proto__"` 键的语义对比

以 `const parsed = JSON.parse('{"__proto__": {"flag": "demo"}}')` 为输入，四种原语的规范行为迥异：

| 操作方式 | ECMA-262 底层语义 | `target.flag` | 污染全局原型？ | 审计结论 |
| :--- | :--- | :--- | :---: | :--- |
| **`JSON.parse(str)`** | `CreateDataProperty` 建为普通自有键 | `undefined` | 否 | 仅解析安全，但把危险自有键留给下游 |
| **展开 `{ ...parsed }`** | `CopyDataProperties` 直接建自有键，不触发 setter | `undefined` | 否 | 不改原型，但仍透传危险自有键 |
| **`Object.assign({}, parsed)`** | `[[Set]]` 执行 `target["__proto__"] = ...`，触发 setter | `"demo"`（仅改 `target` 自身原型） | 否 | 虽不污染全局，但会篡改单实例原型链 |
| **缺陷递归合并** | 先 `[[Get]]` 读出全局 `Object.prototype`，再递归写入子键 | `"demo"`（全局继承） | **是** | 高危缺陷，跨模块跨请求污染整个运行时 |

### 2.3 三要素程序分析模型：Source → Gadget → Sink

PortSwigger 指出，单纯向 `Object.prototype` 添加无人引用的属性通常不会直接产生影响；完整风险路径需在程序数据流中串联三要素：

- **Source（污染源）**：允许非受信输入控制键名并进入未校验的递归合并或路径赋值逻辑。
- **Gadget（传递链 / 小工具）**：业务或依赖代码中读取某**未在对象自身声明（且未校验 `Object.hasOwn`）**的可选属性，并将回退继承值传入下游。
- **Sink（汇聚点）**：消费该属性值并触发安全边界变化的敏感操作（客户端如动态资源 URL、DOM 渲染接口；服务端如权限缺省标志、模板引擎或运行时配置对象）。

```mermaid
flowchart TD
    I["外部输入: URL / JSON / Web Message"] --> S["Source: 未校验键名的递归合并或路径赋值"]
    S -->|"经 __proto__ 或 constructor.prototype 写入"| P["状态变更: Object.prototype 新增全局属性"]
    P -->|"通过 [[Get]] 原型链回退查找"| G["Gadget: 业务读取未声明的可选配置属性"]
    G -->|"缺乏 Object.hasOwn 校验与白名单约束"| K["Sink: 前端 DOM 渲染边界 或 服务端配置与鉴权边界"]
```

### 2.4 两类代表性 Gadget：缺省配置回退与 `Object.defineProperty` 描述符陷阱

1. **配置缺省回退模式**：例如 `const endpoint = cfg.endpoint || 'https://api.internal.test'`。调用方正常省略 `cfg.endpoint` 时，本应回退至默认常量；若 `Object.prototype.endpoint` 被写入，短路回退即刻失效。
2. **规范级描述符陷阱（`Object.defineProperty`）**：即便开发者试图用 `Object.defineProperty(locked, 'policy', { configurable: false, enumerable: true })` 锁定属性，只要描述符对象**省略了 `value`（或 `get`/`set`）**，ECMA-262 `ToPropertyDescriptor` 会沿原型链查找 `HasProperty(desc, "value")`，从而静默继承并锁定 `Object.prototype.value`！防御做法是在描述符中显式声明 `value` 或使用 `Object.create(null)` 构造描述符。

---

## 三、三类典型输入源机制与前后端环境差异

### 3.1 URL 查询串与 Hash 片段、JSON 输入与 `postMessage`

1. **URL 查询串与 Hash 片段**：部分旧版查询库或自定义解析器支持 `?filter[a]=1` / `#cfg.a=1` 嵌套展开。面对 `?__proto__[theme]=dark` 时，若按方括号/点号拆分后递归写入普通对象，就会直接解引用 `Object.prototype`。而浏览器与 Node 原生 **`URLSearchParams`** 将其视为扁平字面键 `'__proto__[theme]'`，不会触发嵌套原型解引用。
2. **JSON 输入的“反直觉特性”**：JS 源码字面量 `{ __proto__: { tag: 'lit' } }` 走 Annex B 语法，只修改新对象 `[[Prototype]]`，`Object.keys()` 中并无 `"__proto__"`；而 **`JSON.parse('{"__proto__": {"tag": "json"}}')`** 会将 `"__proto__"` 创建为**真实的可枚举自有属性**。当该 JSON 对象随后被交给递归合并逻辑时，原型污染便由此触发。
3. **跨窗口通信（Web Messages）**：`window.addEventListener('message', handler)` 若未严格校验 `event.origin` 白名单，且直接将 `JSON.parse(event.data)` 递归合并进全局状态对象，同样构成客户端污染源。

### 3.2 客户端（Browser）vs 服务端（Node.js）环境对比

| 对比维度 | 客户端原型污染（Browser JS） | 服务端原型污染（Node.js） |
| :--- | :--- | :--- |
| **作用域与周期** | 仅限当前浏览器标签页上下文，刷新即恢复 | **影响整个 Node.js 进程全部用户请求**，直至进程重启 |
| **高频输入源** | `location.search`、`location.hash`、`postMessage` | HTTP JSON 请求体（`req.body`）、嵌套 `req.query`、WebSocket 消息 |
| **典型风险面** | 前端状态配置漂移、动态脚本/资源引用与 DOM 渲染失控 | 鉴权缺省标志偏移、框架响应行为异常、进程异常（DoS）及运行时选项边界风险 |
| **观测与定位** | DevTools 控制台可直接检查 `Object.prototype` 并下断点 | 远端无控制台，需结合白盒审计、单测快照及受控环境无害配置响应观测 |

> [!WARNING]
> **三大高频防御坑点**：
> 1. **只拦截 `__proto__` 漏防 `constructor.prototype`**：必须同步禁止 `['__proto__', 'constructor', 'prototype']`。
> 2. **用单次字符串替换清洗键名**：如 `key.replace('__proto__', '')` 面对 `"__pro__proto__to__"` 时，剔除中间子串后左右残片恰好重新拼出 `"__proto__"`！命中危险键应**直接拒绝或丢弃**。
> 3. **遍历对象使用 `for...in` 却缺省 `Object.hasOwn`**：`for...in` 会枚举原型链上可枚举属性，导致已污染属性被二次复制到其他持久化对象。

---

## 四、静态分析、动态调试与程序审计方法论

### 4.1 静态程序分析（SAST & SCA 依赖审计）

在白盒源码审查或 Source Map 还原审计中，围绕以下四类特征建立静态排查清单：

1. **递归合并 / 深拷贝工具**：审计所有 `merge`、`deepMerge`、`extend`、`cloneDeep`、`defaultsDeep` 实现，核对是否拦截 `['__proto__', 'constructor', 'prototype']` 并使用 `Object.hasOwn(src, key)`。
2. **动态路径赋值器**：检查 `setByPath(obj, "a.b.c", val)` 类逻辑在每段路径索引前是否做键名合法性校验与类型收敛。
3. **非原生参数/消息反序列化**：排查是否将嵌套查询串或 `postMessage` JSON 直接送入配置合并函数。
4. **软件成分分析（SCA）**：旧版 `lodash`（`< 4.17.21`）、`qs`、`minimist`、`merge` 等生态库曾存在历史原型键处理缺陷；在 CI 中强制运行 `npm audit` 与 Dependabot 自动升级。

### 4.2 动态调试观测与运行时完整性校验

面对多层封装的 Node.js 服务或压缩混淆的前端 Bundle，可结合以下动态分析手段精准定位调用栈：

1. **Chrome DevTools / Node.js Inspector 访问器断点陷阱**：在本地调试会话启动时，对关注属性挂载带 `debugger` 的 `get/set` 拦截器，一键定位“写入源（Source）”与“读取链（Gadget）”：

```javascript
// 仅用于本地开发调试：捕获针对 Object.prototype.endpoint 的非法读写调用栈
Object.defineProperty(Object.prototype, 'endpoint', {
  configurable: true,
  enumerable: false,
  get() {
    debugger; // 任意代码沿原型链回退读取该属性时中断（定位 Gadget）
    return undefined;
  },
  set(val) {
    console.warn('[调试观测] 捕获向 Object.prototype.endpoint 写入:', val);
    debugger; // 任意合并逻辑向全局原型写入时中断（定位 Source）
  }
});
```

2. **单元测试原型基线快照断言**：在测试框架 `beforeEach` / `afterEach` 钩子中比对 `Reflect.ownKeys(Object.prototype)` 前后差集，确保 CI 第一时间发现任何意外原型篡改。
3. **授权评估工具链原理**：PortSwigger 在 Burp Suite 内置浏览器提供的 **DOM Invader** 可在客户端自动注入无害标记属性并追踪其经原型链流向 DOM 接口的调用路径；在服务端受控审计中，则可通过观测框架默认配置项的无害行为变化（如 Express 响应 JSON 缩进 `json spaces`、默认字符集或状态码回退）识别未受保护的合并路径，避免对测试进程造成破坏性影响。

> [!TIP]
> **前端 JS 逆向与打包代码审计技巧**：面对数十万行 Webpack 打包产物，先在 DevTools `Sources` 面板格式化代码，全局检索 `JSON.parse`、`addEventListener("message"`、`constructor` 或无 `hasOwnProperty` 保护的递归循环；随后配合控制台的 `Object.defineProperty` 读写断点并触发交互，即可直接停在目标混淆函数帧上还原完整数据流。

---

## 五、本地可复现 Node.js 实验：机理验证与安全修复对比

以下零依赖脚本 `prototype_defense_lab.js` 在本地 Node.js 18+ 环境可直接运行，完整对照展示**机理复现**与**多层防御拦截**效果：

```javascript
'use strict';

// =========================================================================
// 第一部分：机理验证（JSON 解析差异、双路径污染、描述符继承）
// =========================================================================
console.log('=== [1] 字面量 vs JSON.parse 对 "__proto__" 键的处理 ===');
const fromLit = { __proto__: { tag: 'lit' } };
const fromJson = JSON.parse('{"__proto__": {"tag": "json"}}');
console.log('字面量 hasOwn("__proto__") / .tag :', Object.hasOwn(fromLit, '__proto__'), '/', fromLit.tag);
console.log('JSON   hasOwn("__proto__") / .tag :', Object.hasOwn(fromJson, '__proto__'), '/', fromJson.tag);

// 反面教材：未校验键名与自有属性的递归合并
function unsafeMerge(target, source) {
  for (const key in source) {
    if (source[key] !== null && typeof source[key] === 'object') {
      if (!target[key]) target[key] = {};
      unsafeMerge(target[key], source[key]);
    } else {
      target[key] = source[key];
    }
  }
  return target;
}

console.log('\n=== [2] 缺陷递归合并触发全局原型写入与 Gadget 回退 ===');
const prefs = { theme: 'light' };
const auditSession = { userId: 1001 };
// 分别通过 __proto__ 与 constructor.prototype 两条内置路径触达 Object.prototype
unsafeMerge(prefs, JSON.parse('{"__proto__":{"debugBanner":"GLOBAL_DRIFT"}}'));
unsafeMerge(prefs, JSON.parse('{"constructor":{"prototype":{"endpoint":"https://untrusted.test"}}}'));

console.log('auditSession.debugBanner (原型继承):', auditSession.debugBanner);
const svcCfg = { timeoutMs: 3000 };
console.log('Gadget 回退读取 endpoint          :', svcCfg.endpoint || 'https://api.internal.test');

// 验证 Object.defineProperty 描述符遗漏 value 时的原型回退
Object.prototype.value = 'INHERITED_DESC_VAL';
const locked = {};
Object.defineProperty(locked, 'policy', { configurable: false, enumerable: true });
console.log('defineProperty 描述符继承 value   :', locked.policy);

// 清理实验一产生的全局测试属性
delete Object.prototype.debugBanner;
delete Object.prototype.endpoint;
delete Object.prototype.value;

// =========================================================================
// 第二部分：纵深防御对比（安全合并、无原型容器、基线审计与原型冻结）
// =========================================================================
const FORBIDDEN_KEYS = new Set(['__proto__', 'constructor', 'prototype']);

function isPlainObject(v) {
  if (v === null || typeof v !== 'object') return false;
  const proto = Object.getPrototypeOf(v);
  return proto === Object.prototype || proto === null;
}

function safeMerge(target, source, allowedKeys = null) {
  if (!isPlainObject(source)) throw new TypeError('源参数必须是普通对象');
  // 使用 Object.keys 仅枚举 source 自有属性，避免 for...in 扩散
  for (const key of Object.keys(source)) {
    if (FORBIDDEN_KEYS.has(key)) {
      console.log(`[审计拦截] 禁止危险键: "${key}"`);
      continue;
    }
    if (allowedKeys && !allowedKeys.has(key)) {
      console.log(`[审计拦截] 拒绝未知字段: "${key}"`);
      continue;
    }
    const val = source[key];
    if (isPlainObject(val)) {
      // 仅检查 target 自有属性，嵌套字典改用无原型对象
      if (!Object.hasOwn(target, key) || !isPlainObject(target[key])) {
        target[key] = Object.create(null);
      }
      safeMerge(target[key], val);
    } else {
      target[key] = val;
    }
  }
  return target;
}

console.log('\n=== [3] 安全合并 + 原型基线快照校验 ===');
const baseline = new Set(Reflect.ownKeys(Object.prototype));
const safePrefs = Object.create(null);
safeMerge(
  safePrefs,
  JSON.parse('{"theme":"dark","__proto__":{"x":1},"constructor":{"prototype":{"y":2}},"extra":3}'),
  new Set(['theme', 'lang'])
);
const addedKeys = Reflect.ownKeys(Object.prototype).filter((k) => !baseline.has(k));
console.log('安全合并结果                      :', safePrefs);
console.log('Object.prototype 新增异常键       :', addedKeys);

console.log('\n=== [4] 无原型容器与 Object.freeze 防御验证 ===');
const nullDict = Object.create(null);
const safeMap = new Map();
console.log('Object.create(null) 原型指向      :', Object.getPrototypeOf(nullDict));
console.log('Map.get("__proto__")              :', safeMap.get('__proto__'));

Object.freeze(Object.prototype);
try {
  // 严格模式下尝试向冻结后的全局原型添加属性会立即抛出 TypeError
  Object.prototype.extraFlag = true;
} catch (err) {
  console.log('冻结后拦截全局原型写入            :', `${err.name}: ${err.message}`);
}
```

配合 Node.js 内置安全启动参数 `--disable-proto=throw` 一并测试：

```bash
node prototype_defense_lab.js
node --disable-proto=throw -e 'const o = {}; try { console.log(o.__proto__); } catch (e) { console.log(e.name + ": " + e.message); }'
```

**实测运行输出（Node.js v18.19.1）**：

```text
=== [1] 字面量 vs JSON.parse 对 "__proto__" 键的处理 ===
字面量 hasOwn("__proto__") / .tag : false / lit
JSON   hasOwn("__proto__") / .tag : true / undefined

=== [2] 缺陷递归合并触发全局原型写入与 Gadget 回退 ===
auditSession.debugBanner (原型继承): GLOBAL_DRIFT
Gadget 回退读取 endpoint          : https://untrusted.test
defineProperty 描述符继承 value   : INHERITED_DESC_VAL

=== [3] 安全合并 + 原型基线快照校验 ===
[审计拦截] 禁止危险键: "__proto__"
[审计拦截] 禁止危险键: "constructor"
[审计拦截] 拒绝未知字段: "extra"
安全合并结果                      : [Object: null prototype] { theme: 'dark' }
Object.prototype 新增异常键       : []

=== [4] 无原型容器与 Object.freeze 防御验证 ===
Object.create(null) 原型指向      : null
Map.get("__proto__")              : undefined
冻结后拦截全局原型写入            : TypeError: Cannot add property extraFlag, object is not extensible
Error: Accessing Object.prototype.__proto__ has been disallowed with --disable-proto=throw
```

---

## 六、前后端纵深防御架构与安全编码最佳实践

1. **防线一：入口强 Schema 白名单与安全 JSON 反序列化**：API 入口采用 **Ajv（JSON Schema `additionalProperties: false`）** 或 **Zod（`.strict()`）** 校验输入字段；直接调用 `JSON.parse` 时可附加 `reviver` 拦截危险键：

```javascript
const BLOCKED_KEYS = new Set(['__proto__', 'constructor', 'prototype']);
function safeJsonParse(raw) {
  return JSON.parse(raw, (key, value) => {
    if (BLOCKED_KEYS.has(key)) throw new SyntaxError(`禁止的对象键名: ${key}`);
    return value;
  });
}
```

2. **防线二：无原型容器与安全属性访问原语**：动态外部键值映射优先使用 ES6 **`Map`** 或 **`Object.create(null)`**；自有属性校验统一用 ES2022 静态方法 **`Object.hasOwn(obj, key)`** 与 **`Object.keys(obj)`**；尽量避免手写通用深合并，确需使用时必须同时拦截三类危险键并限定嵌套深度。
3. **防线三：URL 扁平解析、描述符完整声明与 `postMessage` 来源白名单**：前端与服务端优先使用标准 **`URLSearchParams`**（Express 无需嵌套查询时配置 `app.set('query parser', 'simple')`）；调用 `Object.defineProperty` 时显式声明 `value`/`writable` 等完整字段；监听 `message` 事件首行严格校验 `event.origin` 白名单并按字段提取标量。
4. **防线四：运行期冻结与 Node.js 启动参数加固**：开发/预发环境启动 **`node --disable-proto=throw`** 暴露违规访问，生产环境评估启用 **`--disable-proto=delete`** 及应用初始化早期 **`Object.freeze(Object.prototype)`**。
5. **防线五：SCA 依赖治理与 CI 原型快照测试**：持续运行 `npm audit` 升级高危老旧依赖，并在单元测试 `afterEach` 钩子中校验 `Reflect.ownKeys(Object.prototype)` 基线无漂移。

> [!WARNING]
> **生产启用 `Object.freeze(Object.prototype)` 与 `--disable-proto` 的工程注意事项**：
> - 部分老旧 Polyfill 或 ORM 可能在初始化阶段读写 `__proto__` 或扩展 `Object.prototype`，须先在预发环境使用 `--disable-proto=throw` 全量回归验证兼容性，再分批灰度至生产。
> - `--disable-proto` 仅移除 `__proto__` 访问器，**无法阻止 `constructor.prototype` 路径**，必须与 Schema 白名单、危险键拦截及 `Object.freeze` 协同部署。

---

## 课后动手小练习

### 练习 1：代码审计与修复——找出自定义路径赋值函数的三处缺陷

审计以下点分路径赋值工具函数，指出至少 3 处原型安全缺陷并给出安全重构版：

```javascript
function setPath(target, pathStr, value) {
  const sanitized = pathStr.replace('__proto__', '');
  const parts = sanitized.split('.');
  let cur = target;
  for (let i = 0; i < parts.length - 1; i++) {
    if (!cur[parts[i]]) cur[parts[i]] = {};
    cur = cur[parts[i]];
  }
  cur[parts[parts.length - 1]] = value;
}
```

<details>
<summary>点击查看参考答案与解析</summary>

**三处核心缺陷**：
1. **单次替换失效**：`replace('__proto__', '')` 面对 `"__pro__proto__to__.flag"` 时，移除中间子串后残片会重新拼接为 `"__proto__.flag"`。
2. **漏防 `constructor.prototype`**：输入 `"constructor.prototype.flag"` 可绕开对 `__proto__` 的检查并直达全局 `Object.prototype`。
3. **未校验自有属性与节点类型**：`if (!cur[parts[i]])` 会沿原型链查找继承属性，且未拒绝空段。

**加固版本**：

```javascript
const BLOCKED = new Set(['__proto__', 'constructor', 'prototype']);
function safeSetPath(target, pathStr, value) {
  const parts = String(pathStr).split('.');
  let cur = target;
  for (let i = 0; i < parts.length; i++) {
    const k = parts[i];
    if (!k || BLOCKED.has(k)) throw new Error(`拒绝非法路径段: "${k}"`);
    if (i === parts.length - 1) { cur[k] = value; return; }
    if (!Object.hasOwn(cur, k) || typeof cur[k] !== 'object' || cur[k] === null) {
      cur[k] = Object.create(null);
    }
    cur = cur[k];
  }
}
```

</details>

### 练习 2：ECMA-262 规范辨析——预测三段代码输出并说明底层原因

不借助终端，先预测以下三段独立代码的输出并说明规范机理：

```javascript
// A
const a = JSON.parse('{"__proto__": {"flag": "A"}}');
console.log('A:', a.flag, ({}).flag);

// B
const b = Object.assign({}, JSON.parse('{"__proto__": {"flag": "B"}}'));
console.log('B:', b.flag, ({}).flag);

// C
const c = { ...JSON.parse('{"__proto__": {"flag": "C"}}') };
console.log('C:', c.flag, ({}).flag);
```

<details>
<summary>点击查看参考答案与解析</summary>

- **A 输出 `undefined undefined`**：`JSON.parse` 使用 `CreateDataProperty` 把 `"__proto__"` 建为普通自有属性，未改变任何对象的 `[[Prototype]]`。
- **B 输出 `B undefined`**：`Object.assign` 通过 `[[Set]]` 执行 `b["__proto__"] = source["__proto__"]`，触发 setter 修改了 **`b` 自身的 `[[Prototype]]`**（因此 `b.flag === "B"`），但并未修改全局 `Object.prototype`（故 `({}).flag === undefined`）。
- **C 输出 `undefined undefined`**：对象展开 `{ ...src }` 使用 `CopyDataProperties` / `CreateDataProperty` 定义自有属性，不触发 setter，不改变原型链。
- **结论**：只有先读出 `target["__proto__"]`（触发 getter 拿到全局 `Object.prototype`）再递归写入子键的**深度合并**才会造成全局原型污染；但 `Object.assign` 仍会篡改单实例原型，故外部 JSON 必须经过键拦截或白名单校验。

</details>

### 练习 3：Node.js 服务端架构设计——为用户偏好更新接口设计四层纵深防护

某 Express 接口 `PATCH /api/v1/preferences` 仅允许用户更新 `theme`、`language` 与 `notifications.email`。请从入口校验、数据结构、运行时参数与 CI 测试四个层面设计防原型污染方案。

<details>
<summary>点击查看参考答案与解析</summary>

1. **入口 Schema 白名单**：使用 Zod（`.strict()`）或 Ajv（`additionalProperties: false`）严格限定仅允许 `theme`、`language` 与 `notifications.email`，命中任何未知键或 `__proto__`/`constructor`/`prototype` 直接返回 `400`。
2. **消除任意深合并与无原型容器**：业务层显式按白名单字段提取赋值而非调用通用 `deepMerge`；动态键值字典统一采用 `Map` 或 `Object.create(null)`，配置读取配合 `Object.hasOwn`。
3. **Express 与 Node.js 运行时基线**：保持 `app.set('query parser', 'simple')`、定期 `npm audit` 升级依赖；预发启用 `node --disable-proto=throw` 排查违规依赖，生产评估启用 `--disable-proto=delete` 与早期 `Object.freeze(Object.prototype)`。
4. **CI 原型完整性回归**：为该接口编写含 `__proto__` 与 `constructor.prototype` 的负向集成测试，并在全局 `afterEach` 钩子断言 `Reflect.ownKeys(Object.prototype)` 基线无新增键。

</details>

<!-- NEXT_STEP_NAV_START -->
---

> ⬅️ 上一课：[JSON Web Token 机制、签名校验缺陷与安全加固（JWT attacks）](./24-jwt.md) ｜ 📖 [本课目录](./README.md) ｜ ➡️ 下一课：[SQL 注入深度解析与防御实战](./02-sql-injection.md)

> [!TIP]
> **🧭 🎉 恭喜完成 PortSwigger【客户端与接口逆向必修 10 专题】！**
>
> - **走 Web 安全工程师全栈进阶**：[继续深入服务端渗透专题（SQLi / SSRF / XXE / 请求走私 / 反序列化 / LLM & MCP 等 22 课）](02-sql-injection.md)
> - **回主线学底层二进制逆向**：[若你只专注 JS/接口逆向，到此已可实战；也可以切回主线 **阶段 1：C 语言** 开启底层逆向](../../stage-01-c-language/01-brocode-c/01-env-setup-and-compilation.md)
