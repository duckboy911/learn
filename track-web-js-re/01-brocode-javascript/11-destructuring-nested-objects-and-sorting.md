# 第 11 课：解构赋值、嵌套对象、对象数组排序与 Date（Destructuring, Nested Objects, Sorting & Dates）

> 📍 **当前位置**：[首页](../../README.md) › [🧭 通关向导](../../LEARNING-PATH.md) › [补充支线](../README.md) › [W.1 JavaScript 核心基础（语法 / DOM / 异步）](./README.md) › 第 11 / 16 课

> | 项目 | 内容 |
> | :--- | :--- |
> | **所属阶段** | [补充支线：Web / JavaScript 逆向方向](../README.md) |
> | **所属课程** | [W.1 JavaScript 核心基础（语法 / DOM / 异步）— Bro Code JS](./README.md)（第 11 / 16 课） |
> | **原视频 / 课程直达链接** | [YouTube 原视频直达（从 06:01:28 开始）](https://www.youtube.com/watch?v=lfmg-EJ8gm4&t=21688s) |
> | **时长 / 章节范围** | `06:01:28–06:48:09`（约 47 分钟，涵盖解构赋值、嵌套对象、对象数组、排序算法、洗牌与 `Date` 日期时间共 6 个小节） |
> | **前置知识** | 第 6 课（数组、展开运算符 Spread 与剩余参数 Rest）、第 7 课（`forEach`/`map`/`filter`/`reduce`）、第 9–10 课（对象、构造函数与 ES6 类） |
> | **资料溯源与严谨度标注** | 基于 Bro Code《JavaScript Full Course for free》原视频元数据、公开章节时间戳与对应核心 JS / Web 逆向技术原理编写；所有 JavaScript 示例代码均在 Linux 环境下使用 Node.js v18.19.1 实测运行并附真实输出；逆向视角章节（请求参数规范化排序、伪随机数与时间戳校验）均使用等价的本地无害教学示例，原视频逐帧演示与细节请对照上方直达链接。 |

**本课涵盖的 Bro Code JS 原视频精确时间戳小节列表**：
- `06:01:28` — `Destructuring 💥`（数组与对象解构赋值、变量互换、默认值与函数形参解构）
- `06:10:08` — `Nested objects 📫`（嵌套对象、属性遍历与类组合实例化）
- `06:19:21` — `Arrays of objects 🍎`（对象数组的增删与高阶函数聚合查询）
- `06:29:21` — `Sorting 🗃`（`Array.prototype.sort()` 字典序陷阱、数字比较器与对象多字段排序）
- `06:36:03` — `Shuffle an array 🔀`（Fisher-Yates 均匀洗牌算法及其与 `sort` 乱序的差异）
- `06:40:08` — `Dates 📅`（`Date` 对象构造、毫秒时间戳、日期分量读写与比较）

---

## 本节学习目标

完成本课学习并独立运行全部示例代码后，你应当能够做到以下 4 点：

1. **熟练使用数组与对象解构赋值**：掌握交换变量、交换数组元素、剩余元素收集（`...rest`）、对象属性重命名、默认值兜底以及函数参数解构 5 种高频模式，能顺畅阅读现代打包代码中的拆包语法。
2. **理解嵌套对象与对象数组的内存引用结构**：会用类组合（Composition）构造嵌套对象，能结合 `map` / `filter` / `reduce` 清洗对象数组，并避开“浅拷贝导致嵌套对象被联动篡改”的常见 Bug。
3. **彻底掌握 `Array.prototype.sort()` 比较器与 Fisher-Yates 洗牌**：能解释默认 `sort()` 按 UTF-16 字典序排序导致数字错位的原因，能写出稳定正确的数字/字符串/对象比较函数，并理解 Web 接口签名中的参数排序规范化流程。
4. **准确处理 `Date` 对象与毫秒时间戳**：牢记 JS 月份从 `0` 开始的索引规则，分清 13 位毫秒级与 10 位秒级 Unix 时间戳、本地时区与 UTC 时间的差异，识别时间戳在前端防重放校验与耗时检测中的常见用法。

---

## 核心英文术语对照表

| 英文术语 | 中文含义 | 本课核心理解 |
| :--- | :--- | :--- |
| **Destructuring** | 解构赋值 | 用 `[]`（数组）或 `{}`（对象）模式一次性把复合数据结构中的值拆包绑定到独立变量 |
| **Rest Pattern (`...rest`)** | 剩余模式 | 在解构赋值左侧收集未被显式匹配的剩余数组元素或对象属性 |
| **Nested Object** | 嵌套对象 | 某个对象的属性值本身也是另一个对象，用于描述树状配置、JSON 响应或复杂实体 |
| **Composition** | 类组合 | 一个类内部持有另一个类的实例作为属性（“has-a” 关系，如 `Person` 拥有 `Address`） |
| **Shallow Copy** | 浅拷贝 | 只复制对象的第一层属性值；嵌套子对象仍共享同一份堆内存引用 |
| **Array of Objects** | 对象数组 | 元素全部为对象的数组，是前端处理 API 列表、表格记录与日志流的最常见结构 |
| **Lexicographical Order** | 字典序 | 按字符编码（UTF-16 码元顺序）逐位比较字符串顺序，因此 `"10"` 会排在 `"2"` 之前 |
| **Compare Function** | 比较器函数 | 传给 `sort((a, b) => ...)` 的回调函数，通过返回值小于 `0`、等于 `0` 或大于 `0` 决定两元素先后 |
| **In-place Mutation** | 原地修改 | `sort()`、`reverse()`、`splice()` 等方法会直接改写原数组内存，而非仅返回副本 |
| **Fisher-Yates Shuffle** | 费雪-耶茨洗牌 | 从数组末尾向前遍历并与 `[0, i]` 随机下标交换的标准洗牌算法，时间复杂度 $O(n)$ 且分布均匀 |
| **Unix Timestamp (Epoch)** | Unix 时间戳（纪元时间） | 自 `1970-01-01T00:00:00Z` 起经过的时间，JS 的 `Date.now()` 与 `getTime()` 返回毫秒数（13 位） |
| **Canonicalization** | 规范化 | 接口签名计算前将参数过滤、按键名排序并按固定格式拼接的过程，确保客户端与服务端算出一致摘要 |

---

## 一、解构赋值（Destructuring）：高效拆包数组与对象（06:01:28）

**解构赋值（Destructuring Assignment）** 是 ES6 引入的语法糖，用于把数组元素或对象属性按模式“拆包”到独立变量中。需要记住一个最基本的视觉规则：
- **`[]` 用于数组解构（按位置/下标匹配）**；
- **`{}` 用于对象解构（按属性名匹配）**。

Bro Code 在原课中系统演示了 5 个最实用的解构场景，我们将其整合为一份可直接运行的脚本，并补充了 Web 逆向中极为常见的“属性重命名”写法：

```javascript
// 文件名：destructuring_demo.js
// 运行方式：node destructuring_demo.js

// ===== 场景 1：不使用临时变量，直接交换两个变量的值 =====
let a = 1;
let b = 2;
// 右侧构造临时数组 [2, 1]，左侧按位置解构写回 a 和 b
[a, b] = [b, a];
console.log("变量交换:", a, b);

// ===== 场景 2：交换数组中的两个指定元素 =====
const colors = ["red", "green", "blue", "black", "white"];
// 直接互换首元素与尾元素（在后文的 Fisher-Yates 洗牌算法中也会用到）
[colors[0], colors[4]] = [colors[4], colors[0]];
console.log("数组元素交换:", colors);

// ===== 场景 3：将数组元素拆包为变量 + 剩余语法（Rest）收集尾部 =====
const [firstColor, secondColor, thirdColor, ...extraColors] = colors;
console.log("提取前三个:", firstColor, secondColor, thirdColor);
console.log("剩余颜色:", extraColors);

// ===== 场景 4：从对象中提取属性（支持默认值与属性重命名） =====
const person1 = {
    firstName: "Spongebob",
    lastName: "SquarePants",
    age: 30,
    job: "Fry Cook",
};
const person2 = {
    firstName: "Patrick",
    lastName: "Star",
    age: 34,
    // 注意：person2 没有 job 属性
};

// 当属性值为 undefined（或缺失）时，默认值 "Unemployed" 生效
const { firstName, lastName, age, job = "Unemployed" } = person2;
console.log(`对象解构(含默认值): ${firstName} ${lastName}, ${age}岁, 职业: ${job}`);

// 属性重命名语法：`原属性名: 新变量名 = 默认值`
const { firstName: fName, job: role = "Unknown" } = person1;
console.log(`属性重命名: fName=${fName}, role=${role}`);

// ===== 场景 5：在函数参数列表中直接解构传入的对象 =====
function displayPerson({ firstName, lastName, age, job = "Unemployed" }) {
    console.log(`姓名: ${firstName} ${lastName} | 年龄: ${age} | 职业: ${job}`);
}

displayPerson(person1);
displayPerson(person2);
```

在终端执行 `node destructuring_demo.js`，实测输出如下：

```text
变量交换: 2 1
数组元素交换: [ 'white', 'green', 'blue', 'black', 'red' ]
提取前三个: white green blue
剩余颜色: [ 'black', 'red' ]
对象解构(含默认值): Patrick Star, 34岁, 职业: Unemployed
属性重命名: fName=Spongebob, role=Fry Cook
姓名: Spongebob SquarePants | 年龄: 30 | 职业: Fry Cook
姓名: Patrick Star | 年龄: 34 | 职业: Unemployed
```

> [!TIP]
> **逆向视角衔接：读懂混淆/压缩代码里的解构重命名**
> 在阅读经过 Webpack、Terser 或 Babel 处理的真实前端代码时，你经常会看到形如 `const { headers: e, data: t, url: n } = r;` 的语句。初学者容易把 `:` 当成对象字面量赋值，其实在解构赋值左侧，`headers: e` 表示**把对象 `r` 的 `headers` 属性取出来，放进短变量 `e` 里**！快速辨认出这种“原始语义字段名 → 压缩单字母变量”的映射，是在 Chrome DevTools 中还原请求拦截器参数和加解密入口的关键基本功。

---

## 二、嵌套对象（Nested Objects）与类组合（06:10:08）

现实世界中的 JSON 报文和前端配置几乎都不是扁平的“一层键值对”，而是对象内部包含数组或其他对象，即**嵌套对象（Nested Objects）**。例如一份用户信息不仅有 `fullName` 和 `age`，还包含一个子对象 `address` 来描述街道、城市与国家。

除了用对象字面量手写嵌套结构外，结合上一课学过的 ES6 `class` 与第 6 课的剩余/展开运算符（`...`），我们还可以采用**类组合（Composition）**来优雅地批量实例化嵌套对象：

```javascript
// 文件名：nested_objects_demo.js
// 运行方式：node nested_objects_demo.js

// ===== 方式 1：对象字面量形式的嵌套对象 =====
const student = {
    fullName: "Spongebob SquarePants",
    age: 30,
    isStudent: true,
    hobbies: ["karate", "jellyfishing", "cooking"],
    address: {
        street: "124 Conch St.",
        city: "Bikini Bottom",
        country: "Int. Water",
    },
};

// 链式点号访问深层属性，数组属性继续使用下标
console.log("姓名:", student.fullName);
console.log("第二个爱好:", student.hobbies[1]);
console.log("所在城市:", student.address.city);

// 使用 for...in 遍历子对象自身可枚举属性
console.log("遍历嵌套 address 对象:");
for (const property in student.address) {
    console.log(`  ${property}: ${student.address[property]}`);
}

// ===== 方式 2：使用类组合（Class Composition）构造嵌套对象 =====
class Address {
    constructor(street, city, country) {
        this.street = street;
        this.city = city;
        this.country = country;
    }
}

class Person {
    // 使用剩余参数 (...addressArgs) 接收地址相关的多个参数
    constructor(name, age, ...addressArgs) {
        this.name = name;
        this.age = age;
        // 再使用展开运算符把参数透传给 Address 构造函数，完成嵌套实例化
        this.address = new Address(...addressArgs);
    }
}

const p1 = new Person("Spongebob", 30, "124 Conch St.", "Bikini Bottom", "Int. Waters");
const p2 = new Person("Patrick", 37, "128 Conch St.", "Bikini Bottom", "Int. Waters");

console.log(`${p1.name} 住址: ${p1.address.street}, ${p1.address.city}`);
console.log(`${p2.name} 住址: ${p2.address.street}, ${p2.address.city}`);
```

实测输出：

```text
姓名: Spongebob SquarePants
第二个爱好: jellyfishing
所在城市: Bikini Bottom
遍历嵌套 address 对象:
  street: 124 Conch St.
  city: Bikini Bottom
  country: Int. Water
Spongebob 住址: 124 Conch St., Bikini Bottom
Patrick 住址: 128 Conch St., Bikini Bottom
```

为了彻底理解嵌套对象在堆内存中的布局，以及为什么浅拷贝会出问题，请看下面的内存引用示意图：

```text
栈/作用域变量              堆内存 (Heap)
─────────────         ─────────────────────────────────────────
student ───────────▶  Object #1 {
                        fullName: "Spongebob SquarePants",
                        age: 30,
                        address: ──┐  (存的不是值副本，而是引用地址！)
                      }            │
                                   ▼
                      Object #2 {
                        street: "124 Conch St.",
                        city: "Bikini Bottom"
                      }
                                   ▲
shallowCopy ───────▶  Object #3 {  │
                        fullName: "Spongebob SquarePants",
                        age: 30,   │
                        address: ──┘  <-- 与 student.address 指向同一块对象！
                      }
```

> [!WARNING]
> **常见坑点与避坑指南：浅拷贝污染与深层空指针报错**
> 1. **浅拷贝陷阱**：当你执行 `const copy = { ...student };` 或对象解构取出嵌套子对象时，只复制了第一层引用！如果随后执行 `copy.address.city = "Rock Bottom"`，原始 `student.address.city` 也会被同步篡改。需要彻底隔离时，现代 Node.js（17+）与浏览器应优先使用内置的 `structuredClone(student)` 实现深拷贝。
> 2. **深层访问崩溃**：如果 API 返回的 JSON 缺失了中间层（例如 `student.address` 为 `undefined`），直接访问 `student.address.city` 会立即抛出 `TypeError: Cannot read properties of undefined`。实战中应使用**可选链运算符（Optional Chaining）**配合空值合并：`student.address?.city ?? "未知城市"`。

---

## 三、对象数组（Arrays of Objects）与高阶方法组合（06:19:21）

前端拿到后端 API 列表响应（如商品列表、订单记录、接口日志）时，几乎清一色都是**对象数组（Array of Objects）**——外层是数组，内部每个元素都是结构相似的对象。

掌握对象数组的关键，是把第 6 课的增删方法（`push`、`pop`、`splice`）与第 7 课的高阶数组方法（`forEach`、`map`、`filter`、`reduce`）串联起来完成“提取 → 过滤 → 聚合”流水线：

```javascript
// 文件名：arrays_of_objects.js
// 运行方式：node arrays_of_objects.js

const fruits = [
    { name: "apple", color: "red", calories: 95 },
    { name: "orange", color: "orange", calories: 45 },
    { name: "banana", color: "yellow", calories: 105 },
    { name: "coconut", color: "white", calories: 159 },
    { name: "pineapple", color: "yellow", calories: 37 },
];

// 1. 尾部追加与弹出元素（直接修改原数组）
fruits.push({ name: "grapes", color: "purple", calories: 62 });
const removed = fruits.pop(); // 移除刚加入的 grapes
console.log("pop 移除:", removed.name);

// 2. map()：按字段投影，把对象数组映射成纯字符串数组
const fruitNames = fruits.map(fruit => fruit.name);
console.log("map 名称列表:", fruitNames);

// 3. filter()：按条件筛选子集，返回新数组
const yellowFruits = fruits.filter(fruit => fruit.color === "yellow");
console.log("filter 黄色水果:", yellowFruits.map(f => f.name));

// 4. reduce()：横向归约，直接找出现有对象数组中热量最高与最低的完整对象
const maxFruit = fruits.reduce((max, fruit) =>
    fruit.calories > max.calories ? fruit : max
);
const minFruit = fruits.reduce((min, fruit) =>
    fruit.calories < min.calories ? fruit : min
);

console.log(`热量最高: ${maxFruit.name} (${maxFruit.calories} kcal)`);
console.log(`热量最低: ${minFruit.name} (${minFruit.calories} kcal)`);
```

实测输出：

```text
pop 移除: grapes
map 名称列表: [ 'apple', 'orange', 'banana', 'coconut', 'pineapple' ]
filter 黄色水果: [ 'banana', 'pineapple' ]
热量最高: coconut (159 kcal)
热量最低: pineapple (37 kcal)
```

注意 `reduce()` 在不传初始值（第二个参数）时，默认把数组第 `0` 号对象作为初始累加器 `max` / `min`，从下标 `1` 开始逐个比较。如果数组可能为空，务必传入初始值或提前判断 `fruits.length === 0`，否则不传初始值对空数组调用 `reduce()` 会直接抛出 `TypeError`。

---

## 四、数组排序（Sorting）的底层陷阱与比较器函数（06:29:21）

`Array.prototype.sort()` 是 JavaScript 中最容易让初学者踩坑的内置方法之一。如果你直接对一个数字数组调用 `.sort()`，它会把每个元素**临时转换成字符串，然后按照 UTF-16 字典序（Lexicographical Order）排序**！于是 `"10"` 因为首字符 `'1'` 的编码（`0x31`）小于 `'2'`（`0x32`），会荒谬地排在 `2` 前面。

### 4.1 比较器函数（Compare Function）的契约规则

要按数值大小或对象属性正确排序，必须传入一个比较器回调函数 `(a, b) => number`：
- **返回负数（`< 0`）**：`a` 排在 `b` 前面；
- **返回正数（`> 0`）**：`b` 排在 `a` 前面；
- **返回 `0`**：保持 `a` 与 `b` 原有的相对顺序（ES2019 起规范强制要求 `sort()` 为稳定排序 Stable Sort）。

对于数字字段：
- **升序**：`(a, b) => a - b`
- **降序**：`(a, b) => b - a`

对于对象中的字符串字段（例如人名），推荐使用 `a.name.localeCompare(b.name)`，它能正确处理字母表顺序及本地化字符，比直接用减号（字符串相减会得到 `NaN`！）可靠得多：

```javascript
// 文件名：sorting_demo.js
// 运行方式：node sorting_demo.js

const numbers = [1, 10, 2, 9, 3, 8, 4, 7, 5, 6];

// 注意：使用 [...numbers] 复制一份再排序，防止 sort() 原地修改原数组
console.log("错误示范(默认字典序):", [...numbers].sort());
console.log("数字升序 (a - b):", [...numbers].sort((a, b) => a - b));
console.log("数字降序 (b - a):", [...numbers].sort((a, b) => b - a));

const people = [
    { name: "Spongebob", age: 30, gpa: 3.0 },
    { name: "Patrick", age: 37, gpa: 1.5 },
    { name: "Squidward", age: 51, gpa: 2.5 },
    { name: "Sandy", age: 27, gpa: 4.0 },
];

// 对象数组按数字属性（age）升序排序
const byAgeAsc = [...people].sort((a, b) => a.age - b.age);
console.log("按年龄升序:", byAgeAsc.map(p => `${p.name}(${p.age})`));

// 对象数组按字符串属性（name）字典序升序排序
const byNameAsc = [...people].sort((a, b) => a.name.localeCompare(b.name));
console.log("按姓名字典序:", byNameAsc.map(p => p.name));
```

实测输出：

```text
错误示范(默认字典序): [
  1, 10, 2, 3, 4,
  5,  6, 7, 8, 9
]
数字升序 (a - b): [
  1, 2, 3, 4,  5,
  6, 7, 8, 9, 10
]
数字降序 (b - a): [
  10, 9, 8, 7, 6,
   5, 4, 3, 2, 1
]
按年龄升序: [ 'Sandy(27)', 'Spongebob(30)', 'Patrick(37)', 'Squidward(51)' ]
按姓名字典序: [ 'Patrick', 'Sandy', 'Spongebob', 'Squidward' ]
```

### 4.2 逆向视角：Web 接口签名中的“参数按键名排序（Canonicalization）”

在实际的 Web API 通信与前端 JS 逆向分析中，你几乎每天都会遇到一种高度标准化的代码模式：**把请求参数对象的键名提取出来，过滤掉空值，按 ASCII 字典序调用 `.sort()`，再拼成 `k1=v1&k2=v2` 的规范化字符串（Canonical String），最后加上时间戳与密钥做哈希摘要（如 SHA-256 / HMAC）**。

整个流水线如下所示：

```mermaid
flowchart LR
    A["原始请求参数对象 params"] --> B["合并时间戳字段 ts"]
    B --> C["Object.keys 提取全部键名数组"]
    C --> D["filter 剔除 undefined / null / 空串"]
    D --> E["sort 按 ASCII 字典序稳定排列"]
    E --> F["map 映射为 key=value 并 join(&)"]
    F --> G["得到唯一确定的规范化待签名原串"]
```

下面是一段纯本地的教学示例，演示如何把前面学到的展开运算符、`filter`、`sort` 与 `map` 组合成标准的规范化待签名原串生成器：

```javascript
// 文件名：canonical_query_demo.js
// 运行方式：node canonical_query_demo.js

function buildCanonicalString(params, timestampMs) {
    // 1. 浅拷贝合并时间戳，避免污染调用方原始请求对象
    const merged = { ...params, ts: timestampMs };

    // 2. 提取所有键名 -> 过滤掉无效空值 -> 默认 UTF-16/ASCII 字典序排序
    const sortedKeys = Object.keys(merged)
        .filter(k => merged[k] !== undefined && merged[k] !== null && merged[k] !== "")
        .sort();

    // 3. 按统一格式拼接为待签名原串
    return sortedKeys.map(k => `${k}=${merged[k]}`).join("&");
}

const reqParams = {
    page: 2,
    keyword: "js_re",
    emptyField: "",
    sort: "desc",
    appId: "demo_web",
};

console.log("规范化待签名原串:", buildCanonicalString(reqParams, 1767342600000));
```

实测输出：

```text
规范化待签名原串: appId=demo_web&keyword=js_re&page=2&sort=desc&ts=1767342600000
```

> [!TIP]
> **逆向视角衔接：为什么 `Object.keys(obj).sort()` 是抓包找签名函数的黄金锚点？**
> 在 Chrome DevTools 中全局搜索（`Ctrl + Shift + F`）关键字 `.sort()`、`.join("&")` 或 `Object.keys(`，往往能以极低成本直接命中前端 API 签名封装函数！同时请务必留意两点差异：
> 1. 默认 `.sort()` 按 **UTF-16 码元顺序（大写字母 `'A'-'Z'` 排在小写 `'a'-'z'` 前面）**，而 `localeCompare()` 会受语言环境影响（大小写穿插），两者在大小写混排参数上的结果不同，逆向复现签名时千万不可混用！
> 2. 某些混淆脚本会故意利用 `sort()` 的原地修改特性，或者在比较器中插入反调试逻辑，审阅代码时要留意原数组是否被同步改动。

---

## 五、数组洗牌（Shuffle an Array）：为什么必须用 Fisher-Yates 算法？（06:36:03）

很多老旧博客会教你用一行偷懒代码打乱数组：`cards.sort(() => Math.random() - 0.5)`。Bro Code 在原课中专门指出**不要这样写**，原因有两点：
1. **数学分布严重不均匀**：`sort()` 底层算法（V8 中使用 TimSort）假设比较函数满足传递性与一致性；随机返回正负值会破坏算法前提，导致某些元素停留在原位或首尾的概率远高于其他位置。
2. **性能更差**：基于排序的洗牌需要 $O(n \log n)$ 次比较，而标准的 **Fisher-Yates（Knuth）洗牌算法** 只需要 $O(n)$ 一次线性扫描。

Fisher-Yates 的思想极其优雅：从最后一个下标 `i = array.length - 1` 倒着遍历到 `1`，每一轮在闭合区间 `[0, i]` 中均匀随机挑一个下标 `random`，用前面学过的数组解构互换 `[array[i], array[random]] = [array[random], array[i]]` 把选中的元素锁定到当前末尾位置：

```javascript
// 文件名：fisher_yates_shuffle.js
// 运行方式：node fisher_yates_shuffle.js

function shuffle(array) {
    // 从最后一个元素向前遍历到索引 1
    for (let i = array.length - 1; i > 0; i--) {
        // 生成 [0, i] 范围内的均匀随机整数
        const random = Math.floor(Math.random() * (i + 1));
        // 利用数组解构完成原地两元素交换
        [array[i], array[random]] = [array[random], array[i]];
    }
    return array;
}

const cards = ["A", 2, 3, 4, 5, 6, 7, 8, 9, 10, "J", "Q", "K"];
shuffle(cards);
console.log("洗牌结果(单次随机):", cards.join(" "));

// 蒙特卡洛实验：对 4 元素数组做 60000 次洗牌，检验 "A" 落在 4 个位置的频次是否接近理论均值 15000
const counts = [0, 0, 0, 0];
for (let t = 0; t < 60000; t++) {
    const deck = ["A", "B", "C", "D"];
    shuffle(deck);
    counts[deck.indexOf("A")]++;
}
console.log("60000次 Fisher-Yates 后 A 落点计数(理论值≈15000):", counts);
```

实测输出（由于随机性，你的单次洗牌序列和频次尾数会略有不同，但各位置计数应紧密围绕 `15000`）：

```text
洗牌结果(单次随机): 4 10 A 9 6 Q 5 8 K 2 7 J 3
60000次 Fisher-Yates 后 A 落点计数(理论值≈15000): [ 14822, 15002, 15039, 15137 ]
```

### 5.1 安全与逆向视角：常量池乱序与 `Math.random()` 弱随机

在 JS 安全审计与逆向分析中，与“打乱数组”相关的模式常出现在两处：
1. **混淆器常量池旋转/洗牌**：像 `javascript-obfuscator` 这类工具会把源码里所有字符串集中到一个数组，然后在运行时用固定次数的 `push(shift())` 旋转或自定义乱序映射表还原字符串。看懂数组原地重排逻辑，有助于你在离线静态反混淆时准确还原常量索引。
2. **伪随机数安全审计**：`Math.random()` 在 V8 引擎中基于 **XorShift128+** 算法实现，它**不是密码学安全伪随机数生成器（CSPRNG）**。在安全开发与蓝队代码审计中，如果发现前端使用 `Math.random()` 来生成会话令牌（Session Token）、一次性验证码（Nonce）或加密 IV，应判定为高危弱随机缺陷，并建议替换为 Web Crypto API 的 `crypto.getRandomValues()`（Node.js 中对应 `crypto.randomBytes()`）。

---

## 六、Date 日期时间对象与时间戳机制（06:40:08）

JavaScript 内置的 `Date` 对象用于表示某个精确到毫秒的时间点。它底层其实非常简单：**内部只保存一个数字——自 Unix 纪元 `1970-01-01T00:00:00.000Z`（UTC）起经过的毫秒数**。

构造 `Date` 对象主要有 4 种方式：
1. `new Date()`：获取当前系统时间；
2. `new Date(year, monthIndex, day, hours, minutes, seconds, ms)`：按本地时区指定分量（**注意：`monthIndex` 从 `0` 开始！**），若需按 UTC 构造则配合 `Date.UTC(...)`；
3. `new Date("2026-01-02T08:30:00Z")`：解析 ISO 8601 日期字符串（末尾 `Z` 明确声明为 UTC）；
4. `new Date(timestampMs)`：根据毫秒级 Unix 时间戳还原日期对象（如 `new Date(0)` 即 1970 年纪元起点）。

为了保证你在任何时区的电脑上运行都能得到完全一致的输出，下方示例使用 UTC 方法（`Date.UTC`、`getUTCFullYear`、`setUTCFullYear`、`toISOString`）进行演示（实际本地时间只需去掉方法名里的 `UTC`，例如 `getFullYear()`、`setFullYear()`、`setMonth()`、`setDate()`）：

```javascript
// 文件名：dates_demo.js
// 运行方式：node dates_demo.js

// 1. 从 0 毫秒构造 Unix 纪元起点
const epoch = new Date(0);
console.log("Unix 纪元 (UTC):", epoch.toISOString());

// 2. 按年月日时分秒构造 UTC 日期（⚠️ 注意：第 2 个参数 0 表示 1 月！）
const releaseDate = new Date(Date.UTC(2026, 0, 2, 8, 30, 0));
console.log("构造指定 UTC 日期:", releaseDate.toISOString());

// 3. 读取各个时间分量
console.log("年份:", releaseDate.getUTCFullYear());
console.log(
    "月份索引(0-11):",
    releaseDate.getUTCMonth(),
    "-> 人类月份:",
    releaseDate.getUTCMonth() + 1
);
console.log("日期:", releaseDate.getUTCDate());
console.log("星期(0=周日, 5=周五):", releaseDate.getUTCDay());
console.log("毫秒时间戳:", releaseDate.getTime());

// 4. 修改日期分量（原地更新 Date 对象；本地时区对应 setFullYear/setMonth/setDate/setHours）
releaseDate.setUTCFullYear(2027);
releaseDate.setUTCMonth(5);         // 月份索引 5 对应 6 月
releaseDate.setUTCDate(15);
releaseDate.setUTCHours(14, 45, 0); // 也可一次设置时、分、秒
console.log("修改分量后的 UTC 日期:", releaseDate.toISOString());

// 5. 日期直接比较与计算时间差（底层自动调用 valueOf() 转为毫秒时间戳相减）
const d1 = new Date("2025-12-31T23:59:59Z");
const d2 = new Date("2026-01-01T00:00:00Z");
console.log("d2 > d1:", d2 > d1, "| 间隔毫秒:", d2 - d1);
```

实测输出：

```text
Unix 纪元 (UTC): 1970-01-01T00:00:00.000Z
构造指定 UTC 日期: 2026-01-02T08:30:00.000Z
年份: 2026
月份索引(0-11): 0 -> 人类月份: 1
日期: 2
星期(0=周日, 5=周五): 5
毫秒时间戳: 1767342600000
修改分量后的 UTC 日期: 2027-06-15T14:45:00.000Z
d2 > d1: true | 间隔毫秒: 1000
```

其中，所有 `set*` 写方法（本地时区对应 `setFullYear()`、`setMonth()`、`setDate()`、`setHours()` 等）都会**原地修改**当前 `Date` 对象并返回更新后的毫秒时间戳，且支持**自动进位（Rollover）**特性——例如对 6 月（仅 30 天）调用 `setUTCDate(31)` 会自动进位为 `7 月 1 日`，因此常配合 `d.setUTCDate(d.getUTCDate() + 7)` 实现跨月/跨年的日期推移。

> [!WARNING]
> **常见坑点与避坑指南：`Date` 对象的三大高频陷阱**
> 1. **月份从 `0` 开始，星期从周日 `0` 开始**：`0` 是一月、`11` 是十二月；而日期 `getDate()` 却是从 `1` 开始（`1–31`），千万别把 `getDay()`（星期几）当成几号！
> 2. **13 位毫秒 vs 10 位秒级时间戳**：JavaScript 的 `Date.now()` 和 `new Date().getTime()` 返回 **13 位毫秒**（例如 `1767342600000`），而后端 Python (`int(time.time())`)、PHP 或 Go 常见 **10 位秒**（`1767342600`）。前后端联调或分析 API 签名时如果少乘/少除 `1000`，会算出 1970 年或公元 5 万多年的离谱时间。
> 3. **无时区后缀字符串的解析差异**：`new Date("2026-01-02")` 按规范解析为 **UTC 零点**，而 `new Date("2026-01-02T00:00:00")`（缺少末尾 `Z`）会被解析为**本地时区零点**！跨时区系统强烈建议一律显式带 `Z` 或使用纯数字时间戳传输。

### 6.1 逆向视角：时间戳在防重放签名与反调试检测中的角色

除了业务逻辑里的日期显示，毫秒级时间戳更是浏览器安全通信与前端自保护逻辑里的常客。

> [!TIP]
> **逆向视角衔接：抓包与源码审计中识别 `Date.now()` 的双重用途**
> 在浏览器抓包与源码分析时，看到 `Date.now()`、`+new Date()` 或 `new Date().getTime()`，通常意味着以下两种安全机制之一：
> 1. **接口防重放校验（Anti-Replay）**：客户端把当前时间戳 `ts` 拼入签名原串并随请求发出，服务端校验 `Math.abs(serverNow - ts) <= 60_000`（如 60 秒窗口），防止截获的旧请求被无限重放。
> 2. **反调试耗时检测（Timing Check）**：部分前端防护脚本会在一段关键逻辑前后各记录一次 `const t0 = Date.now(); ... const t1 = Date.now();`，若发现 `t1 - t0 > 500`（正常执行不到 1 毫秒，只有人工打断点单步停顿才会超过数百毫秒），便判定当前处于调试器暂停状态。理解这一点，能帮你在后续课程学习 Chrome DevTools 条件断点与 Logpoint 时避开不必要的干扰。

---

## 课后动手小练习

### 练习 1：嵌套对象解构提取模拟 API 响应数据

**题目要求**：
假设某接口返回了如下嵌套 JSON 对象 `apiResponse`：

```javascript
const apiResponse = {
    code: 200,
    data: {
        user: {
            uid: 10086,
            profile: {
                nickname: "CipherLearner",
            },
        },
        tokens: ["access_abc123", "refresh_xyz789", "csrf_001"],
    },
};
```

请**仅使用一条嵌套解构赋值语句**，从 `apiResponse` 中一次性提取出以下 6 个变量：
1. `code`（状态码）
2. `userId`（将嵌套的 `uid` 重命名为 `userId`）
3. `nickname`（用户昵称）
4. `role`（从 `profile` 提取，不存在时默认兜底为 `"guest"`）
5. `accessToken`（`tokens` 数组的第 0 个元素）
6. `otherTokens`（`tokens` 数组剩余元素的子数组）

<details>
<summary>点击查看参考答案与解析</summary>

```javascript
const apiResponse = {
    code: 200,
    data: {
        user: {
            uid: 10086,
            profile: {
                nickname: "CipherLearner",
            },
        },
        tokens: ["access_abc123", "refresh_xyz789", "csrf_001"],
    },
};

const {
    code,
    data: {
        user: {
            uid: userId,
            profile: { nickname, role = "guest" },
        },
        tokens: [accessToken, ...otherTokens],
    },
} = apiResponse;

console.log({ code, userId, nickname, role, accessToken, otherTokens });
```

运行输出：

```text
{
  code: 200,
  userId: 10086,
  nickname: 'CipherLearner',
  role: 'guest',
  accessToken: 'access_abc123',
  otherTokens: [ 'refresh_xyz789', 'csrf_001' ]
}
```

**解析**：
- 嵌套解构的核心在于**“结构镜像”**：左侧大括号/中括号的嵌套层级必须与右侧对象完全对应。
- 注意 `data:`、`user:`、`profile:`、`tokens:` 这些键名后紧跟新的解构模式，因此它们本身**不会**成为独立变量；真正被声明出来的变量只有最内层的 `code`、`userId`、`nickname`、`role`、`accessToken`、`otherTokens`。

</details>

---

### 练习 2：编写接口请求规范化原串函数（注意边界值 `0`！）

**题目要求**：
请编写一个函数 `canonicalizeRequest(payload, timestampMs)`，满足如下需求：
1. 将 `timestampMs` 作为字段 `ts` 合并进请求参数（**不得修改原 `payload` 对象**）；
2. 过滤掉值为 `undefined`、`null` 或空字符串 `""` 的字段，但**必须保留数值 `0` 和布尔值 `false`**（切忌简单写 `if (val)` 把 `0` 误杀！）；
3. 将保留的键名按 ASCII 字典序升序排列，返回 `k1=v1&k2=v2` 格式的字符串。

用测试数据 `({ zKey: "last", aKey: "first", empty: "", missing: undefined, zeroVal: 0 }, 1767342600000)` 验证输出。

<details>
<summary>点击查看参考答案与解析</summary>

```javascript
function canonicalizeRequest(payload, timestampMs) {
    // 浅拷贝合并 ts，避免原地篡改调用方的 payload
    const combined = { ...payload, ts: timestampMs };

    return Object.keys(combined)
        .filter((key) => {
            const val = combined[key];
            // 精确排除 undefined / null / ""，保证 0 和 false 不会被 Falsy 判定误过滤
            return val !== undefined && val !== null && val !== "";
        })
        .sort() // 默认按 UTF-16 / ASCII 码点升序
        .map((key) => `${key}=${combined[key]}`)
        .join("&");
}

console.log(
    canonicalizeRequest(
        { zKey: "last", aKey: "first", empty: "", missing: undefined, zeroVal: 0 },
        1767342600000
    )
);
```

运行输出：

```text
aKey=first&ts=1767342600000&zKey=last&zeroVal=0
```

**解析**：
- 在真实 API 逆向排查签名不一致（`Invalid Signature`）时，**`0` / `false` 被 `if (params[k])` 误滤掉**是排名第一的隐蔽 Bug。
- 注意 `zKey` 与 `zeroVal` 的排序顺序：在 ASCII 中，大写 `'K'`（`75`）小于小写 `'e'`（`101`），因此 `zKey` 排在 `zeroVal` 之前。

</details>

---

### 练习 3：代码排错——修复潜伏的 3 个高频 Bug

**题目要求**：
下面这段代码看似简单，实则同时隐藏了 **3 个本课重点讲过的典型 Bug**。请指出每一处 Bug 的成因并给出修复后的正确代码：

```javascript
const rawScores = [100, 25, 5, 40];
const sortedScores = rawScores.sort(); // Bug 1

// 需求：表示 2026 年 5 月 15 日（UTC）
const deadline = new Date(Date.UTC(2026, 5, 15)); // Bug 2

// 需求：从模板克隆一份独立配置并把最大重试次数改为 10，不影响原模板
const templateCfg = { env: "prod", retry: { max: 3 } };
const customCfg = { ...templateCfg }; // Bug 3
customCfg.retry.max = 10;
```

<details>
<summary>点击查看参考答案与解析</summary>

**3 处 Bug 定位与成因**：
1. **Bug 1（字典序排序 + 原地污染）**：`rawScores.sort()` 未传入数字比较器，会把数字按字符串排成 `[100, 25, 40, 5]`；而且 `sort()` 会原地修改 `rawScores` 本身。应先浅拷贝再传数值比较器：`[...rawScores].sort((a, b) => a - b)`。
2. **Bug 2（月份索引偏移 1 位）**：`Date.UTC(2026, 5, 15)` 中的 `5` 代表的是 **6 月**（`0` 是一月、`4` 才是五月）！应改为 `Date.UTC(2026, 4, 15)`。
3. **Bug 3（嵌套对象浅拷贝引用共享）**：`{ ...templateCfg }` 只做浅拷贝，`customCfg.retry` 与 `templateCfg.retry` 仍指向堆中同一个对象，导致修改 `customCfg.retry.max = 10` 后把原模板 `templateCfg.retry.max` 也改成了 `10`。应使用 `structuredClone(templateCfg)`（或手动展开深层对象）实现深拷贝。

**修复后可运行的完整代码**：

```javascript
const rawScores = [100, 25, 5, 40];
const sortedScores = [...rawScores].sort((a, b) => a - b);

const deadline = new Date(Date.UTC(2026, 4, 15)); // 5 月对应索引 4

const templateCfg = { env: "prod", retry: { max: 3 } };
const customCfg = structuredClone(templateCfg);
customCfg.retry.max = 10;

console.log("原数组未被污染:", rawScores);
console.log("升序结果:", sortedScores);
console.log("2026年5月15日(UTC):", deadline.toISOString());
console.log("templateCfg.retry.max:", templateCfg.retry.max, "| customCfg.retry.max:", customCfg.retry.max);
```

运行输出：

```text
原数组未被污染: [ 100, 25, 5, 40 ]
升序结果: [ 5, 25, 40, 100 ]
2026年5月15日(UTC): 2026-05-15T00:00:00.000Z
templateCfg.retry.max: 3 | customCfg.retry.max: 10
```

</details>

<!-- NEXT_STEP_NAV_START -->
---

> ⬅️ 上一课：[ES6 类、static、继承（super）与 Getter/Setter（Clas…](./10-classes-inheritance-and-getters.md) ｜ 📖 [本课目录](./README.md) ｜ ➡️ 下一课：[闭包（Closures）、setTimeout 与 ES6 模块化](./12-closures-timers-and-modules.md)
