# 第 7 课：回调函数与高阶数组方法（Callbacks, forEach, map, filter & reduce）

> 📍 **当前位置**：[首页](../../README.md) › [🧭 通关向导](../../LEARNING-PATH.md) › [补充支线](../README.md) › [W.1 JavaScript 核心基础（语法 / DOM / 异步）](./README.md) › 第 7 / 16 课

> | 项目 | 内容 |
> | :--- | :--- |
> | **所属阶段** | [补充支线：Web / JavaScript 逆向方向](../README.md) |
> | **所属课程** | [W.1 JavaScript 核心基础（语法 / DOM / 异步）— Bro Code JS](./README.md)（第 7 / 16 课） |
> | **原视频/课程直达链接** | [YouTube 原视频（从 04:10:49 开始）](https://www.youtube.com/watch?v=lfmg-EJ8gm4&t=15049s) |
> | **时长/章节范围** | `04:10:49–04:45:07`（约 34 分钟，共 5 个小节） |
> | **前置知识** | 第 5 课《函数定义与变量作用域》、第 6 课《数组、展开运算符与剩余参数》 |
> | **资料溯源与严谨度标注** | 基于 Bro Code 公开课程《JavaScript Full Course for free》本课精确章节元数据、ECMAScript (ES6+) 官方数组方法规范及 Node.js v18 本地实测编写；原视频逐帧演示细节请对照原视频。 |

**本课涵盖的原视频精确时间戳小节：**
- `04:10:49` Callbacks 🤙（回调函数）
- `04:18:05` forEach() ➿（遍历数组并执行副作用）
- `04:26:07` map() 🗺（一对一映射为新数组）
- `04:33:08` filter() 🚰（按条件过滤数组元素）
- `04:39:37` reduce() ♻（将数组归约聚合为单一结果）

## 本节学习目标

1. 理解 JavaScript 中“函数是一等公民（First-class Function）”的核心特性，掌握**回调函数（Callback）**的传参与调度机制，能一眼分清 `fn`（传递函数引用）与 `fn()`（立即执行函数）的区别。
2. 熟练掌握四大内置高阶数组方法 `forEach()`、`map()`、`filter()`、`reduce()` 的参数签名（`element, index, array` 与 `accumulator, element`）及返回值语义。
3. 清晰区分**原地修改（In-place Mutation）**与**不可变返回新数组（Immutable Transformation）**，避免误用 `forEach()` 的返回值或在遍历中意外篡改原始数据。
4. 能够将 `filter` → `map` → `reduce` 串联成声明式数据处理管道（Method Chaining），并能从 Web 逆向视角快速识别混淆脚本或前端签名逻辑中的字节数组变换与校验和聚合模式。

## 核心英文术语对照表

| 英文术语 | 中文含义 | 本课核心理解 |
| :--- | :--- | :--- |
| `First-class Function` | 一等函数 / 头等公民函数 | 函数在 JS 中与数字、对象地位等同，可赋值给变量、作为参数传递或作为返回值 |
| `Callback Function` | 回调函数 | 作为参数传给另一个函数，并在特定时机（同步循环中或异步完成后）被调用的函数 |
| `Higher-order Function (HOF)` | 高阶函数 | 接收函数作为参数，或者返回函数的函数；`forEach`/`map`/`filter`/`reduce` 均属于高阶函数 |
| `Function Reference` | 函数引用 | 不带括号的函数名（如 `displayConsole`），代表函数对象本身的地址引用 |
| `Array.prototype.forEach()` | 数组遍历方法 | 对数组每个元素依次执行回调，固定返回 `undefined`，用于执行副作用 |
| `Array.prototype.map()` | 数组映射方法 | 对每个元素执行回调并收集返回值，生成与原数组等长的新数组，不修改原数组 |
| `Array.prototype.filter()` | 数组过滤方法 | 仅保留使回调返回真值（Truthy）的元素，生成新数组，长度小于或等于原数组 |
| `Array.prototype.reduce()` | 数组归约方法 | 通过累加器将数组从左到右折叠成单个值（数字、字符串、对象或新数组） |
| `Accumulator` | 累加器 | `reduce()` 回调的第一个参数，用于保存上一轮迭代的计算结果 |
| `Predicate` | 谓词函数 | 接收元素并返回布尔值（`true`/`false`）的条件判断函数，常用于 `filter()` |
| `Side Effect` | 副作用 | 函数除返回值之外对外部世界产生的影响（如打印日志、修改外部变量或原地改数组） |
| `Method Chaining` | 方法链 / 链式调用 | 利用前一个高阶方法返回的新数组，连续点号调用下一个数组方法形成流水线 |

---

## 一、回调函数（Callbacks）：把“下一步做什么”当作参数传进去

在传统入门编程里，函数通常只接收数字、字符串或数组作为参数。但在 JavaScript 中，**函数是一等公民（First-class Function）**——它本质上是一个可执行的对象，因此可以像普通变量一样被传给另一个函数。

所谓**回调函数（Callback）**，就是：**作为参数传递给另一个函数，并由接收方在合适时机“回头调用”的函数**。它解决了两类核心问题：

1. **保证执行顺序**：当某个任务需要耗时完成（例如读取文件、等待网络响应、解析数据包）时，把后续逻辑封装成回调传进去，确保“任务做完再执行下一步”。
2. **解耦逻辑与输出方式**：主函数只负责“算结果”，而结果是打印到控制台、渲染到网页 DOM，还是编码后发给服务器，完全由传入的不同回调函数决定。

下面用时序图展示一次典型的回调调度流程：

```mermaid
sequenceDiagram
    participant Caller as 调用方 (主流程)
    participant MainFn as 高阶函数 compute
    participant CB as 回调函数 displayFormatted

    Caller->>MainFn: 传入函数引用 displayFormatted 与参数 12, 8
    MainFn->>MainFn: 内部执行核心计算 result = 12 + 8
    MainFn->>CB: 在计算完成后调用 callback(20)
    CB-->>MainFn: 输出格式化报告并返回
    MainFn-->>Caller: 主流程继续执行
```

### 实操示例 1：基础回调与“传引用 vs 立即调用”

将以下代码保存为 `callback_demo.js` 并运行 `node callback_demo.js`：

```javascript
// 定义一个接收回调函数的高阶函数：只负责加法计算，不关心如何展示结果
function compute(callback, x, y) {
  const result = x + y; // 1. 先完成核心业务逻辑
  callback(result);     // 2. 将计算结果交给外部传入的回调函数处理
}

// 回调函数 A：直接输出到控制台
function displayConsole(value) {
  console.log("控制台输出计算结果:", value);
}

// 回调函数 B：按固定小数位格式化后输出
function displayFormatted(value) {
  console.log(`[格式化报告] 最终数值 = ${value.toFixed(2)}`);
}

// 正确写法：传入函数引用（注意函数名后面绝对不能加圆括号 ()）
compute(displayConsole, 12, 8);
compute(displayFormatted, 12, 8);
```

**运行输出：**

```text
控制台输出计算结果: 20
[格式化报告] 最终数值 = 20.00
```

> [!WARNING]
> **常见坑点：把 `compute(displayConsole, 12, 8)` 误写成 `compute(displayConsole(), 12, 8)`！**
> 在函数名后加上圆括号 `()`，会**立即执行** `displayConsole()`。由于没有传参，它先打印 `undefined`，并把返回值 `undefined` 传给 `compute` 的形参 `callback`；紧接着 `compute` 内部执行 `callback(result)` 实际上是在调用 `undefined(20)`，直接触发 `TypeError: callback is not a function`。**记住口诀：传函数不加括号，调函数才加括号。**

上面的 `compute` 展示的是**同步回调**（在主函数内部立刻执行）；在真实网页开发中，浏览器还会大量使用**异步回调**（例如点击按钮、定时器到期、网络请求收到响应后再回调），这也是后续学习 DOM 事件、定时器与异步编程的底层基石。

> [!TIP]
> **逆向视角衔接：为什么分析混淆网页 JS 时满眼都是回调？**
> 在浏览器环境与逆向分析中，回调函数是追踪数据流的核心枢纽：
> 1. **异步网络响应出口**：旧版 `XMLHttpRequest`、JSONP 接口以及事件监听器（`addEventListener`）都会把服务器返回的响应数据或用户点击输入通过回调函数交给业务层。在 Chrome DevTools 中定位“回调注册处”，就能顺藤摸瓜找到解密响应体或组装加密参数的入口。
> 2. **混淆代码的分发表（Dispatcher）**：部分 JS 混淆器会把普通逻辑拆碎并塞进一个回调函数字典，再由分发函数按索引调用 `table[idx](arg)`，本质上正是“函数是一等公民 + 回调传参”的极端用法。

---

## 二、`forEach()`：面向副作用的数组遍历

从本节开始，我们进入 JavaScript 数组原型（`Array.prototype`）最常用的四大内置高阶方法。它们的共同点是：**你不需要手动写 `for (let i = 0; i < arr.length; i++)` 维护下标，只需把“单个元素的处理回调”交给方法本身**。

`forEach()` 的标准签名如下：

```javascript
// 传入回调函数引用（不加括号）；回调定义形式：function callback(element, index, array) { ... }
array.forEach(callback);
```

每次迭代时，JS 引擎会自动向你的回调函数按固定顺序注入 **3 个实参**（不需要的尾部参数可以不声明）：
- `element`：当前正在遍历的数组元素值；
- `index`：当前元素的下标（从 `0` 开始）；
- `array`：正在被遍历的原数组本身的引用。

**最核心特征**：`forEach()` **永远返回 `undefined`**，它的存在目的就是产生**副作用（Side Effect）**——例如逐项打印日志、向界面插入节点，或者借助 `array[index] = ...` **原地修改**原数组。

### 实操示例 2：利用 `forEach()` 原地规范化字符串并遍历打印

```javascript
// 定义原始水果名称数组（全小写）
const fruits = ["apple", "orange", "banana", "coconut"];

// 回调函数 1：利用 (element, index, array) 三参数原地修改原数组
function capitalize(element, index, array) {
  // charAt(0) 取首字母转大写，slice(1) 截取剩余部分拼接
  array[index] = element.charAt(0).toUpperCase() + element.slice(1);
}

// 回调函数 2：只关心元素和索引，用于格式化输出
function displayItem(element, index) {
  console.log(`索引 ${index}: ${element}`);
}

// 执行原地修改，并刻意接收返回值观察
const ret = fruits.forEach(capitalize);
console.log("forEach 的返回值:", ret);

// 再次遍历，验证原数组已被原地改写
fruits.forEach(displayItem);
```

**运行输出：**

```text
forEach 的返回值: undefined
索引 0: Apple
索引 1: Orange
索引 2: Banana
索引 3: Coconut
```

> [!WARNING]
> **避坑指南：`forEach()` 的三大高频陷阱**
> 1. **无法使用 `break` / `continue`**：在回调内部写 `break` 会直接报语法错误 `SyntaxError`；写 `return` 仅仅是结束当前这一轮回调（类似 `continue`），**绝对不会终止整个遍历**，也不会让外层包裹函数提前返回。若需要中途跳出循环，应使用标准 `for...of` 循环，或使用 `Array.prototype.some()` / `find()`。
> 2. **修改 `element` 形参不会改变原数组**：对于数字、字符串等原始类型（Primitive），`element` 只是值拷贝；执行 `element = element.toUpperCase()` 仅改变了局部变量，必须通过 `array[index] = ...` 才能原地写回数组。
> 3. **不能用 `const result = arr.forEach(...)` 收集结果**：由于返回值恒为 `undefined`，想要得到转换后的新数组请改用下一节的 `map()`。

---

## 三、`map()`：一一对应的不可变数据变换

如果你希望把数组里的每个元素按同一套规则“加工成另一种形态”，同时**保留原数组不被破坏**，那么 `map()` 就是最精准的工具。

```javascript
// 传入回调函数引用（不加括号）；回调定义形式：function callback(element, index, array) { return newElement; }
const newArray = array.map(callback);
```

`map()` 与 `forEach()` 接收完全相同的三个参数 `(element, index, array)`，但二者在语义上截然不同：
- `map()` 会收集回调函数的**每一次 `return` 返回值**，按原顺序装配成一个**与原数组等长的新数组**；
- 如果回调中忘记写 `return`，新数组对应位置就会被填入 `undefined`；
- `map()` 遵循不可变思想（Immutability），不会直接改动原数组。

### 实操示例 3：日期格式转换与字节数组 XOR 还原

```javascript
// 场景 A：将 ISO 日期格式 (YYYY-MM-DD) 转换为 (DD/MM/YYYY)
const dates = ["2026-01-15", "2026-06-30", "2026-12-05"];

function formatDate(dateStr) {
  const parts = dateStr.split("-");          // 按 "-" 拆分为 ["2026", "01", "15"]
  return `${parts[2]}/${parts[1]}/${parts[0]}`; // 重组并返回新字符串
}

const formattedDates = dates.map(formatDate);
console.log("原数组 dates:", dates);
console.log("新数组 formattedDates:", formattedDates);

// 场景 B（逆向常见模式）：对编码后的字节数组逐元素异或解密并还原字符
const encodedBytes = [94, 69, 65, 79, 68];

function decodeByte(byteVal) {
  // 对每个字节执行按位异或 (^ 0x2a)，再将 ASCII 码转为对应字符
  return String.fromCharCode(byteVal ^ 0x2a);
}

const decodedChars = encodedBytes.map(decodeByte);
console.log("解码字符数组:", decodedChars);
console.log("拼接结果:", decodedChars.join(""));
```

**运行输出：**

```text
原数组 dates: [ '2026-01-15', '2026-06-30', '2026-12-05' ]
新数组 formattedDates: [ '15/01/2026', '30/06/2026', '05/12/2026' ]
解码字符数组: [ 't', 'o', 'k', 'e', 'n' ]
拼接结果: token
```

> [!TIP]
> **逆向视角衔接：`map()` 是前端隐藏关键字与轻量编码的高频载体**
> 很多前端代码为了防止安全研究员直接用 `Ctrl+F` 搜索 `"token"`、`"/api/sign"` 或 `"cookie"` 等敏感字面量，会把字符串预先编码成整数数组（如 `[94, 69, 65, 79, 68]`），运行时再通过 `.map(decodeByte).join("")` 动态拼回明文。遇到这种代码时，无需人肉逐字节手算——在 Chrome DevTools 断点停在该行后，直接把表达式复制到 Console 面板执行，或者观察 `map()` 的返回数组即可瞬间还原真实字符串。

---

## 四、`filter()`：基于谓词函数的数据筛选

`filter()` 用于从原数组中挑选出符合特定条件的子集，返回一个**新数组**（原数组保持不变）：

```javascript
// 传入谓词回调函数引用（不加括号）；回调定义形式：function callback(element, index, array) { return booleanCondition; }
const filteredArray = array.filter(callback);
```

传给 `filter()` 的回调函数在计算机科学中被称为**谓词函数（Predicate）**：
- 若回调对当前元素返回 `true`（或任何 Truthy 真值），该元素就会被**保留**到新数组中；
- 若回调返回 `false`（或 Falsy 假值），该元素会被**过滤丢弃**；
- 返回的新数组长度一定满足 `0 <= filteredArray.length <= array.length`。

### 实操示例 4：年龄筛选与 API 请求参数清洗

```javascript
// 场景 A：筛选成年人年龄
const ages = [16, 17, 18, 19, 20, 60];

function isAdult(age) {
  return age >= 18; // 直接返回布尔比较结果
}

const adults = ages.filter(isAdult);
console.log("原数组 ages:", ages);
console.log("筛选结果 adults:", adults);

// 场景 B：模拟前端接口参数清洗（剔除值为 null / undefined / 空字符串的字段）
const rawParams = [
  ["user", "alice"],
  ["token", ""],
  ["page", "2"],
  ["debug", null],
  ["lang", "zh-CN"]
];

function isValidParam(entry) {
  const value = entry[1]; // entry 形如 [key, value]
  return value !== null && value !== undefined && value !== "";
}

const validParams = rawParams.filter(isValidParam);
console.log("清洗后的有效参数:", validParams);
```

**运行输出：**

```text
原数组 ages: [ 16, 17, 18, 19, 20, 60 ]
筛选结果 adults: [ 18, 19, 20, 60 ]
清洗后的有效参数: [ [ 'user', 'alice' ], [ 'page', '2' ], [ 'lang', 'zh-CN' ] ]
```

请注意：`filter()` 回调的返回值**只决定“留或不留”**，它**不会**像 `map()` 那样用返回值替换原元素本身。如果既想筛选又想转换，正确做法是先 `filter()` 再接 `map()`。

---

## 五、`reduce()`：将整个数组“折叠”为单一结果

前三个方法处理完后要么没有返回值（`forEach`），要么还是一个数组（`map`、`filter`）。而 `reduce()` 是四大方法中最强大、最通用的一个——它可以把包含任意多个元素的数组，通过逐步累积状态，**折叠（Fold）为单个最终值**（总和、最大值、拼接字符串、统计字典甚至滚动哈希校验值）。

### 1. 参数签名与 `initialValue` 的决定性作用

```javascript
// 传入归约回调函数引用（不加括号）；回调定义形式：function callback(accumulator, element, index, array) { return nextAccumulator; }
const result = array.reduce(callback, initialValue);
```

注意与前三个方法最大的区别：`reduce()` 回调的**第 1 个参数是 `accumulator`（累加器）**，**第 2 个参数才是当前元素 `element`**！每轮回调必须 `return` 更新后的累加器值，交给下一轮继续使用。

传与不传第二个参数 `initialValue` 会导致截然不同的启动方式：

```text
假设数组 prices = [5, 30, 10]

情况 1：显式传入 initialValue = 0（推荐！安全且支持空数组）
-----------------------------------------------------------------
轮次  | accumulator (入参) | element | return (传给下一轮的 acc)
------+--------------------+---------+---------------------------
第1轮 | 0   (initialValue) | 5       | 0 + 5  = 5
第2轮 | 5                  | 30      | 5 + 30 = 35
第3轮 | 35                 | 10      | 35 + 10 = 45  <-- 最终结果

情况 2：省略 initialValue（以 prices[0] 为初始 acc，从下标 1 启动）
-----------------------------------------------------------------
轮次  | accumulator (入参) | element | return (传给下一轮的 acc)
------+--------------------+---------+---------------------------
第1轮 | 5   (prices[0])    | 30      | 5 + 30 = 35
第2轮 | 35                 | 10      | 35 + 10 = 45  <-- 最终结果
* 风险：若数组为空 [] 且未传 initialValue，直接抛出 TypeError！
```

### 2. 方法链（Method Chaining）：打造声明式数据流水线

因为 `filter()` 和 `map()` 都返回新数组，我们可以把它们与 `reduce()` 首尾相连，形成高度可读的“清洗 → 变换 → 聚合”流水线：

```mermaid
flowchart LR
    A["原始参数列表 rawParams (5 项)"] -->|"filter(isValidParam)"| B["有效参数 validParams (3 项)"]
    B -->|"map(formatPair)"| C["键值对字符串数组 queryParts (3 项)"]
    C -->|"reduce(calcChecksum, 0)"| D["最终 32 位校验和 (单个数字)"]
```

### 实操示例 5：`reduce()` 汇总计算与三段式链式管道

```javascript
// 场景 A：购物车总价累加与最大值查找
const prices = [5, 30, 10, 25, 15, 20];

function sum(accumulator, element) {
  return accumulator + element;
}

function getMax(accumulator, element) {
  return Math.max(accumulator, element);
}

// 求和推荐显式传入初始值 0，防止空数组崩溃
const total = prices.reduce(sum, 0);
// 求非空数组最大值时可省略初始值，直接用首元素起步
const maximum = prices.reduce(getMax);

console.log(`总价: $${total.toFixed(2)}`);
console.log(`最高单价: $${maximum.toFixed(2)}`);

// 场景 B：综合流水线（filter 清洗 -> map 格式化 -> reduce 计算滚动校验和）
const rawParams = [
  ["user", "alice"],
  ["token", ""],
  ["page", "2"],
  ["debug", null],
  ["lang", "zh-CN"]
];

function isValidParam(entry) {
  const value = entry[1];
  return value !== null && value !== undefined && value !== "";
}

function formatPair(entry) {
  return `${entry[0]}=${entry[1]}`;
}

// 模拟一个简化版 32 位滚动哈希（类似教学级签名摘要算法）
function calcChecksum(acc, str) {
  let hash = acc;
  for (let i = 0; i < str.length; i++) {
    // 乘以质数 31 并加上字符编码，>>> 0 强制截断为无符号 32 位整数
    hash = (hash * 31 + str.charCodeAt(i)) >>> 0;
  }
  return hash;
}

// 方法链：先过滤无效项，再拼装成 "k=v" 字符串数组
const queryParts = rawParams.filter(isValidParam).map(formatPair);
const queryString = queryParts.join("&");
// 最后将所有参数片段归约为单个 32 位校验和
const checksum = queryParts.reduce(calcChecksum, 0);

console.log("规范化参数片段:", queryParts);
console.log("拼接 Query:", queryString);
console.log("滚动校验和 (32位无符号整数):", checksum, "-> 十六进制:", checksum.toString(16));
```

**运行输出：**

```text
总价: $105.00
最高单价: $30.00
规范化参数片段: [ 'user=alice', 'page=2', 'lang=zh-CN' ]
拼接 Query: user=alice&page=2&lang=zh-CN
滚动校验和 (32位无符号整数): 2790278669 -> 十六进制: a650460d
```

> [!TIP]
> **逆向视角衔接：用 `reduce()` 识别前端校验和与参数还原逻辑**
> 在分析 Web 接口签名（如 `sign` / `x-checksum` 请求头）时，`reduce()` 极其频繁地出现在两类地方：
> 1. **自定义哈希/校验和计算**：像示例中的 `(hash * 31 + ch.charCodeAt(0)) >>> 0` 或 CRC/FNV/DJB2 变体，只要看清 `initialValue`（初始种子）和累加器更新公式，就能直接用 Python 精准复刻；
> 2. **把数组折叠成字典对象**：例如将 `document.cookie.split("; ")` 或 URL 查询参数通过 `reduce((obj, pair) => { ... return obj; }, {})` 聚合成键值对象。分析时先盯住初始值 `{}` 与每轮对 `obj` 的赋值键名即可迅速还原数据结构。

---

## 六、四大高阶数组方法横向速查对比

| 方法名 | 是否修改原数组 | 返回值类型 | 输出长度与原数组关系 | 回调返回值的作用 | 典型使用场景 |
| :--- | :---: | :--- | :--- | :--- | :--- |
| `forEach()` | 仅当主动写 `arr[i]=...` 时修改 | 固定 `undefined` | 无返回数组 | 被忽略 | 打印日志、DOM 操作、原地更新数组 |
| `map()` | 否（不可变） | 新数组 | **严格相等**（`===`） | 成为新数组对应位置的元素 | 数据格式转换、字段提取、字节解码 |
| `filter()` | 否（不可变） | 新数组 | **小于或等于**（`<=`） | 转布尔判断该元素留或弃 | 剔除空值/异常值、按权限或范围筛选 |
| `reduce()` | 否（不可变） | **任意类型**单值 | 归约为 1 个最终值 | 作为下一轮的 `accumulator` | 求和、最值、分组统计、哈希校验和 |

---

## 课后动手小练习

### 练习 1：火眼金睛找 Bug（回调与返回值陷阱）

下面两段代码各自隐藏了一个经典错误，请先不运行程序，分析它们实际会输出什么或抛出什么错误，并给出正确修复方案：

```javascript
// 代码段 A
function sendReceipt() {
  console.log("已发送电子回执");
}
function processOrder(callback) {
  console.log("1. 正在核验库存并扣款...");
  callback();
}
processOrder(sendReceipt());

// 代码段 B
const nums = [2, 4, 6];
function doubleNum(n) {
  return n * 2;
}
const doubled = nums.forEach(doubleNum);
console.log("翻倍结果:", doubled);
```

<details><summary>点击查看参考答案与解析</summary>

1. **代码段 A 的问题与修复**：
   - **实际表现**：先打印 `"已发送电子回执"`（顺序完全反了！），再打印 `"1. 正在核验库存并扣款..."`，最后抛出 `TypeError: callback is not a function`。
   - **原因**：`sendReceipt()` 加了圆括号，导致它在进入 `processOrder` 之前就被立即执行，且传给 `callback` 形参的是它的返回值 `undefined`。
   - **修复方案**：去掉调用括号，传递函数引用 `processOrder(sendReceipt);`。

2. **代码段 B 的问题与修复**：
   - **实际表现**：输出 `翻倍结果: undefined`。
   - **原因**：`forEach()` 无论回调函数内部是否 `return`，其自身的返回值永远是 `undefined`。
   - **修复方案**：改用 `map()` 收集返回值：
     ```javascript
     const doubled = nums.map(doubleNum);
     console.log("翻倍结果:", doubled); // [ 4, 8, 12 ]
     ```

</details>

### 练习 2：三段式管道统计接口耗时

已知某本地测试接口记录了一组请求耗时（单位：毫秒），其中 `<= 0` 的数值表示采集失败的脏数据：

```javascript
const latencies = [120, -1, 45, 0, 310, 88, 250];
```

请在不修改原数组 `latencies` 的前提下，配合具名回调函数依次使用 `filter()`、`map()`、`reduce()` 完成以下任务：
1. 过滤掉所有 `<= 0` 的无效耗时；
2. 将有效耗时由毫秒转换为秒（除以 `1000`）；
3. 计算有效请求的总耗时（秒）和平均耗时（秒，保留 3 位小数）。

<details><summary>点击查看参考答案与解析</summary>

```javascript
const latencies = [120, -1, 45, 0, 310, 88, 250];

// 1. 谓词函数：仅保留大于 0 的合法耗时
function isValidLatency(ms) {
  return ms > 0;
}

// 2. 映射函数：毫秒转秒
function toSeconds(ms) {
  return ms / 1000;
}

// 3. 归约函数：累加求和
function addUp(acc, val) {
  return acc + val;
}

// 链式组合 filter -> map 得到有效耗时（秒）数组
const validSeconds = latencies.filter(isValidLatency).map(toSeconds);
// 显式传入初始值 0 进行安全求和
const totalSeconds = validSeconds.reduce(addUp, 0);
const avgSeconds = totalSeconds / validSeconds.length;

console.log("有效耗时(秒):", validSeconds);
console.log(`总耗时: ${totalSeconds.toFixed(3)}s | 平均耗时: ${avgSeconds.toFixed(3)}s`);
```

**验证输出：**
```text
有效耗时(秒): [ 0.12, 0.045, 0.31, 0.088, 0.25 ]
总耗时: 0.813s | 平均耗时: 0.163s
```

</details>

### 练习 3：逆向读码小挑战（手推 `map` + `reduce` 解码逻辑）

请先不要运行下面这段教学演示脚本，试着结合 ASCII 表（提示：`'A'` 的 ASCII 码为 `65`，`'E'=69, 'H'=72, 'L'=76, 'O'=79`）手推最终打印出的 `word` 和 `check` 值，再用 Node.js 验证你的推理：

```javascript
const payload = [79, 66, 75, 75, 72];

function recoverChar(code) {
  return String.fromCharCode(code ^ 0x07);
}

function sumCode(acc, ch) {
  return acc + ch.charCodeAt(0);
}

const chars = payload.map(recoverChar);
const word = chars.join("");
const check = chars.reduce(sumCode, 0);

console.log("还原文本:", word, "| ASCII总和校验:", check);
```

<details><summary>点击查看参考答案与解析</summary>

**逐步手推过程：**
1. `map(recoverChar)` 将每个数字与 `0x07`（二进制 `0000 0111`，即低 3 位取反）按位异或：
   - `79 ^ 7`：`79 = 64 + 8 + 7`，低 3 位变 `0` 得 `72` → `'H'`
   - `66 ^ 7`：`66 = 64 + 2`，`2 ^ 7 = 5`，得 `69` → `'E'`
   - `75 ^ 7`：`75 = 64 + 8 + 3`，`3 ^ 7 = 4`，得 `76` → `'L'`
   - `75 ^ 7` → `76` → `'L'`
   - `72 ^ 7`：`72 = 64 + 8 + 0`，`0 ^ 7 = 7`，得 `79` → `'O'`
   - 因此 `chars` 为 `['H', 'E', 'L', 'L', 'O']`，`word` 为 `"HELLO"`。
2. `reduce(sumCode, 0)` 从初始累加器 `0` 开始依次累加 5 个字符的 ASCII 码：
   - `72 + 69 + 76 + 76 + 79 = 372`。

**Node.js 实测输出：**
```text
还原文本: HELLO | ASCII总和校验: 372
```

</details>

<!-- NEXT_STEP_NAV_START -->
---

> ⬅️ 上一课：[数组、展开运算符（Spread）与剩余参数（Rest）](./06-arrays-spread-and-rest.md) ｜ 📖 [本课目录](./README.md) ｜ ➡️ 下一课：[函数表达式与箭头函数](./08-function-expressions-and-arrow-functions.md)
