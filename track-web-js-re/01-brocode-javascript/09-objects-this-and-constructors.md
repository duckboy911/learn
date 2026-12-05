# 第 9 课：JavaScript 对象、this 绑定与构造函数（Objects, this & Constructors）

> 📍 **当前位置**：[首页](../../README.md) › [🧭 通关向导](../../LEARNING-PATH.md) › [补充支线](../README.md) › [W.1 JavaScript 核心基础（语法 / DOM / 异步）](./README.md) › 第 9 / 16 课

> | 项目 | 内容 |
> | :--- | :--- |
> | **所属阶段** | [补充支线：Web / JavaScript 逆向方向](../README.md) |
> | **所属课程** | [W.1 JavaScript 核心基础（语法 / DOM / 异步）— Bro Code JS](./README.md)（第 9 / 16 课） |
> | **原视频 / 课程直达** | [Bro Code JavaScript Full Course（05:00:40 起）](https://www.youtube.com/watch?v=lfmg-EJ8gm4&t=18040s) |
> | **时长 / 章节范围** | `05:00:40–05:17:38`（共 16 分 58 秒，覆盖 3 个核心小节） |
> | **前置知识** | 第 5 课（函数与变量作用域）、第 6 课（数组与展开运算符）、第 8 课（函数表达式与箭头函数） |
> | **资料溯源与严谨度** | 基于本集原视频公开章节元数据与 ECMAScript（ES6+）标准编写，并补充浏览器 JavaScript 逆向与调试视角；所有代码与运行输出均在 Linux Node.js `v18.19.1` 环境下实测验证，原视频逐帧细节请对照原视频核对。 |

### 本课涵盖的原视频精确时间戳小节

- [`05:00:40`](https://www.youtube.com/watch?v=lfmg-EJ8gm4&t=18040s) `JavaScript Objects🧍` —— 对象字面量、属性（键值对）、方法定义与点号/方括号访问
- [`05:07:40`](https://www.youtube.com/watch?v=lfmg-EJ8gm4&t=18460s) `What is THIS 👈` —— `this` 的动态绑定本质、方法调用与箭头函数词法作用域陷阱
- [`05:12:07`](https://www.youtube.com/watch?v=lfmg-EJ8gm4&t=18727s) `Constructors 🛠` —— 构造函数、`new` 运算符底层四步流程与原型（`prototype`）共享机制

---

## 本节学习目标

完成本课学习并亲手运行所有代码示例后，你应当能够做到：

1. **熟练使用对象字面量组织数据与行为**：掌握属性（Property）与方法（Method）的定义、增删改查，以及点号访问（`obj.key`）和方括号动态访问（`obj[expr]`）的区别。
2. **彻底搞懂 `this` 的运行时指向规则**：能够准确判断普通函数方法、独立函数调用、箭头函数以及 `.call()` / `.apply()` / `.bind()` 显式绑定下 `this` 的真实指向，避开箭头函数丢失 `this` 的经典陷阱。
3. **掌握构造函数与 `new` 运算符的底层机制**：能编写规范的构造函数批量创建实例，讲清 `new` 在后台执行的 4 个步骤，并理解把方法挂在实例上与挂在 `Constructor.prototype` 上的内存差异。
4. **建立 Web / JS 逆向的基础对象视角**：读懂混淆代码中常见的“超大字典对象 + 方括号调用”模式，并掌握在编写调试 Hook 时使用 `origFn.apply(this, args)` 保留 `this` 上下文的核心写法。

---

## 核心英文术语对照表

| 英文术语 | 中文含义 | 本课核心理解 |
| :--- | :--- | :--- |
| **Object** | 对象 | 由零个或多个“键-值对”组成的无序动态集合，是 JS 表示现实实体与程序状态的核心结构 |
| **Object Literal** | 对象字面量 | 直接用一对花括号 `{ key: value }` 创建对象的最常见语法形式 |
| **Property** | 属性 | 对象中用来描述数据状态的键值对（例如 `age: 30`、`firstName: "Spongebob"`） |
| **Key-Value Pair** | 键值对 | 属性名（字符串或 Symbol）与属性值的映射关系 |
| **Method** | 方法 | 属性值为函数的特殊属性，用来描述对象能够执行的动作（例如 `sayHello()`） |
| **Dot / Bracket Notation** | 点号 / 方括号访问 | 读取或修改属性的两种方式；方括号支持变量、表达式与特殊字符键名 |
| **`this` Keyword** | `this` 关键字 | 普通函数执行时自动绑定的上下文引用，通常指向“当前正在调用该方法的对象” |
| **Lexical `this`** | 词法 `this` | 箭头函数特有的规则：不创建自己的 `this`，而是静态继承外层词法作用域的 `this` |
| **Explicit Binding** | 显式绑定 | 使用 `call()`、`apply()` 或 `bind()` 手动指定函数执行时 `this` 指向的技术 |
| **Constructor Function** | 构造函数 | 约定首字母大写的普通函数，配合 `new` 运算符批量初始化结构相同的对象实例 |
| **`new` Operator** | `new` 运算符 | 自动创建空对象、链接原型、绑定 `this` 并返回新实例的实例化操作符 |
| **Prototype (`[[Prototype]]`)** | 原型 / 隐式原型 | JS 实现对象属性共享与继承的底层链条；实例找不到属性时会沿着原型链向上查找 |

---

## 一、JavaScript 对象（Objects）：键值对驱动的动态容器

对应原视频 `05:00:40 JavaScript Objects🧍`。

在前面的课程中，我们用单个变量保存名字、年龄、布尔状态，用数组保存同类型元素列表。但当你要描述一个完整实体（例如一个用户、一辆车或一个 HTTP 请求配置）时，把属性拆成十几个散落变量极难维护。**JavaScript 对象（Object）** 把相关的数据（**属性 Property**）和操作这些数据的函数（**方法 Method**）打包到同一个花括号 `{ ... }` 中，形成一个可随时动态增删字段的键值对容器。

### 1.1 对象字面量、属性与方法的增删改查

在 JavaScript 中，访问对象属性有两种语法：

- **点号访问（Dot Notation）**：`person1.firstName`，写法最简洁，要求属性名是合法标识符（不能含空格、连字符或以数字开头）。
- **方括号访问（Bracket Notation）**：`person1["lastName"]` 或 `person1[keyVar]`，支持传入**动态变量、计算表达式**以及包含特殊字符的键名（例如 `headers["Content-Type"]`）。

下面的完整代码演示了创建两个人物对象、调用对象方法以及运行期动态增删改查属性：

```javascript
// 1. 使用对象字面量定义 person1（包含普通属性与两种方法写法）
const person1 = {
    firstName: "Spongebob",            // 字符串属性
    lastName: "Squarepants",           // 字符串属性
    age: 30,                           // 数值属性
    isEmployed: true,                  // 布尔属性
    sayHello: function () {            // 普通函数形式的方法
        console.log("Hi! I am Spongebob!");
    },
    eat: () => {                       // 箭头函数形式的方法（注意：不依赖 this 时可用）
        console.log("I am eating a Krabby Patty.");
    }
};

// 2. 定义结构类似的第二个对象 person2
const person2 = {
    firstName: "Patrick",
    lastName: "Star",
    age: 42,
    isEmployed: false,
    sayHello: function () {
        console.log("Hey, I'm Patrick...");
    },
    eat: () => {
        console.log("I am eating roast beef, chicken, and pizza.");
    }
};

// 3. 点号访问与方括号访问属性、调用方法
console.log(person1.firstName);        // 点号访问
console.log(person1["lastName"]);      // 方括号访问（键名必须是字符串）
person1.sayHello();                    // 调用 person1 的方法
person2.eat();                         // 调用 person2 的方法

// 4. 动态键名访问、运行期新增与删除属性
const key = "age";                     // 键名保存在变量中
console.log("动态读取 age:", person1[key]); // 只能用方括号，不能写成 person1.key
person1.job = "Fry Cook";              // 运行期直接追加新属性
delete person2.isEmployed;             // 使用 delete 运算符删除属性

// 5. 列出对象当前拥有的全部自身可枚举属性名
console.log("person1 所有键:", Object.keys(person1));
console.log("person2 删除后:", Object.keys(person2));
```

使用 `node` 运行上述脚本，实测输出如下：

```text
Spongebob
Squarepants
Hi! I am Spongebob!
I am eating roast beef, chicken, and pizza.
动态读取 age: 30
person1 所有键: [
  'firstName',
  'lastName',
  'age',
  'isEmployed',
  'sayHello',
  'eat',
  'job'
]
person2 删除后: [ 'firstName', 'lastName', 'age', 'sayHello', 'eat' ]
```

注意一个关键细节：虽然 `person1` 是用 `const` 声明的，但我们依然可以修改 `person1.age` 或新增 `person1.job`。这是因为 `const` 锁定的只是**变量 `person1` 指向该对象的内存引用地址不能被重新赋值**（`person1 = {}` 会报错），而对象内部的键值对本身仍是可变的。

> [!TIP]
> **逆向视角衔接：混淆代码中的“超大字典对象”与方括号分发**
> 在真实的网页前端逆向中，你几乎每天都会见到类似 `_0x2f1a["k9m1"]` 或 `_0x2f1a["x3p0"](a, b)` 的代码。这是因为主流 JS 混淆器会把常量字符串和简单运算全部塞进一个对象字面量里，再用方括号动态调用，以隐藏代码原本语义。分析时在 DevTools 断点停住后，直接在控制台打印 `Object.keys(_0x2f1a)` 或将鼠标悬停在键名上即可瞬间还原。

下面这个极简教学示例直观还原了混淆代码中的“操作映射表”本质：

```javascript
// 混淆后常见的“操作映射表”对象（本质就是一个普通 JS 对象字面量）
const _0x2f1a = {
    "k9m1": "X-Auth-Mode",             // 隐藏请求头名称
    "x3p0": function (a, b) {          // 包装一个简单的异或加法运算
        return (a ^ b) + 1;
    }
};

// 调用点看上去难以阅读，本质只是读取属性和调用方法
const headerName = _0x2f1a["k9m1"];
const checkVal = _0x2f1a["x3p0"](0x15, 0x03);
console.log(headerName, checkVal);     // 运行输出: X-Auth-Mode 23
```

---

## 二、`this` 关键字（What is THIS）：谁调用我，我就指向谁

对应原视频 `05:07:40 What is THIS 👈`。

在上一节的 `person1.sayHello` 中，我们把 `"Spongebob"` 硬编码写死在了字符串里。如果 `person1.firstName` 后来改名，或者有几十个对象需要复用同一套方法逻辑，硬编码就会立刻失效。JavaScript 提供了 **`this` 关键字**，它就像中文里的“我”——站在不同的人嘴里说出来，“我”指代的人就不同。

### 2.1 `this` 的运行时绑定决策流程

与 C++ / Java 等静态语言不同，JavaScript 普通函数的 `this` **不是在定义函数时决定的，而是在函数被调用的那一刻动态决定的**；而 ES6 箭头函数则完全相反，它没有自己的 `this`，永远沿用定义时外层词法作用域的 `this`。下面这张流程图总结了排查任意 `this` 指向时的完整优先级规则：

```mermaid
flowchart TD
    A["进入函数执行：判断 this 指向"] --> B{"是箭头函数吗？"}
    B -->|"是"| C["继承定义时外层词法作用域的 this（无法被 call/apply/bind 修改）"]
    B -->|"否（普通函数）"| D{"通过 new 关键字调用吗？"}
    D -->|"是"| E["this 指向 new 新创建的实例对象"]
    D -->|"否"| F{"使用了 call / apply / bind 显式绑定吗？"}
    F -->|"是"| G["this 指向显式传入的目标对象"]
    F -->|"否"| H{"通过 对象.方法() 形式调用吗？"}
    H -->|"是"| I["this 指向点号左侧的调用者对象"]
    H -->|"否（独立直接调用 fn()）"| J["严格模式下为 undefined；非严格模式下指向全局对象（浏览器中为 window）"]
```

### 2.2 代码实测：方法调用、箭头函数陷阱与显式绑定

下面这段代码一次性对比了 4 种最常见的 `this` 场景：正常方法调用、箭头函数方法陷阱、方法被单独提取后调用，以及用 `.call()` / `.bind()` 显式指定 `this`：

```javascript
// 定义 chef1：包含普通方法与一个错误使用箭头函数的方法
const chef1 = {
    name: "Spongebob",
    favFood: "hamburgers",
    sayHello: function () {
        // 以 chef1.sayHello() 调用时，this 指向 chef1
        console.log(`Hi! I am ${this.name}`);
    },
    eat: function () {
        // 普通函数方法：this 动态指向点号左侧的对象
        console.log(`${this.name} is eating ${this.favFood}`);
    },
    brokenEat: () => {
        // 箭头函数没有自己的 this，此处外层是模块/全局作用域，没有 favFood 属性
        console.log(`箭头函数中的 this.favFood = ${this.favFood}`);
    }
};

// 定义 chef2：结构与 chef1 相同，但属性值不同
const chef2 = {
    name: "Patrick",
    favFood: "pizza",
    sayHello: function () {
        console.log(`Hi! I am ${this.name}`);
    },
    eat: function () {
        console.log(`${this.name} is eating ${this.favFood}`);
    }
};

// 场景 1：通过 对象.方法() 调用，this 分别绑定为 chef1 和 chef2
chef1.sayHello();
chef1.eat();
chef2.eat();

// 场景 2：箭头函数作为对象方法，this 并不指向 chef1
chef1.brokenEat();

// 场景 3：把方法赋值给普通变量再独立调用，丢失调用者对象（非严格模式下 this 为全局对象）
const detachedEat = chef1.eat;
detachedEat();

// 场景 4：使用 call() 临时指定 this 为 chef2，使用 bind() 生成永久绑定 chef1 的新函数
detachedEat.call(chef2);
const boundEat = chef1.eat.bind(chef1);
boundEat();
```

Node.js 运行结果如下：

```text
Hi! I am Spongebob
Spongebob is eating hamburgers
Patrick is eating pizza
箭头函数中的 this.favFood = undefined
undefined is eating undefined
Patrick is eating pizza
Spongebob is eating hamburgers
```

在浏览器全局脚本（非模块、非严格模式）的最外层打印 `console.log(this)`，会看到它指向 `window` 对象；而在 Node.js 的 CommonJS 文件顶层，`this` 默认指向当前模块的 `module.exports`（初始为一个空对象 `{}`），因此 `brokenEat` 里读取 `this.favFood` 得到了 `undefined`。

> [!WARNING]
> **常见坑点：在对象字面量里把需要访问 `this` 的方法写成箭头函数，或将方法直接作为回调传出**
> 1. **对象字面量的大括号 `{}` 不是函数作用域，不会产生独立的 `this`**。只要方法体内部要用到 `this`，就必须使用普通函数语法 `eat: function() {}` 或 ES6 方法简写 `eat() {}`。
> 2. 当你把 `setTimeout(chef1.eat, 1000)` 或事件回调直接传入 `chef1.eat` 时，函数脱离了 `chef1.` 调用环境，执行时 `this` 会丢失。正确做法是传入 `chef1.eat.bind(chef1)` 或包裹一层箭头函数 `() => chef1.eat()`。

### 2.3 逆向实战：用 `.apply(this, args)` 编写保留上下文的无侵入 Hook

在浏览器 DevTools 调试授权应用或分析接口签名逻辑时，逆向工程师经常会临时替换（Hook）某个对象的成员方法（例如观测 `XMLHttpRequest.prototype.send` 或签名工具的 `sign()`），打印入参与返回值。如果新手在包装函数里直接调用 `origFn(...args)`，会丢失原始 `this`，导致 `this.secretPrefix` 变成 `undefined`，甚至触发浏览器原生方法的 `TypeError: Illegal invocation`。

正确的无侵入 Hook 范式是：**保存原函数 → 普通函数覆写（绝不用箭头函数！）→ `origFn.apply(this, args)` 透传上下文 → 原样返回结果**。下面用本地模拟对象验证这一模式：

```javascript
// 本地教学模拟：一个依赖 this.secretPrefix 的简单格式化对象
const signer = {
    secretPrefix: "LOCAL_DEMO_",
    sign: function (payload) {
        return this.secretPrefix + payload.toUpperCase();
    }
};

// 1. 保存原方法引用
const origSign = signer.sign;

// 2. 用普通函数覆写方法（这样调用 signer.sign 时，this 才会正确指向 signer）
signer.sign = function (...args) {
    console.log("[Hook] 拦截到 sign 调用，入参:", args);
    // 3. 关键一步：使用 apply 把当前的 this 和全部参数原封不动透传给原函数
    const result = origSign.apply(this, args);
    console.log("[Hook] 返回值:", result);
    return result;                     // 4. 原样返回结果，保证原有业务逻辑不受影响
};

console.log("最终输出:", signer.sign("order_1024"));
```

Node.js 运行输出：

```text
[Hook] 拦截到 sign 调用，入参: [ 'order_1024' ]
[Hook] 返回值: LOCAL_DEMO_ORDER_1024
最终输出: LOCAL_DEMO_ORDER_1024
```

> [!TIP]
> **逆向视角衔接：为什么 Hook 模板几乎永远使用 `.apply(this, args)`？**
> 相比 `.call(this, a, b)`，`.apply(this, args)` 可以直接把不定长度的参数数组（或传统的 `arguments` 类数组对象）原样透传给被 Hook 的目标函数，无论原方法接收 1 个还是 5 个参数都不会遗漏。这套四步模板在后续 W.2 Chrome DevTools 抓包调试中会高频复现。

---

## 三、构造函数（Constructors）与 `new` 运算符：批量生产的实例工厂

对应原视频 `05:12:07 Constructors 🛠`。

试想你的程序里需要创建 50 辆汽车对象，每辆车都有 `make`（品牌）、`model`（型号）、`year`（年份）、`color`（颜色）和 `drive()`（驾驶方法）。如果像第一节那样把对象字面量复制粘贴 50 遍，不仅代码臃肿，而且一旦要改一个属性名，就得改 50 处。

**构造函数（Constructor Function）** 就是解决批量创建同类对象的传统蓝图：它本质上是一个普通函数，但按照社区规范以**大驼峰（PascalCase）首字母大写**命名，并且必须配合 **`new` 运算符**调用。

### 3.1 `new` 运算符在底层究竟做了哪 4 件事？

当你写下 `const car1 = new Car("Ford", "Mustang", 2024, "red");` 时，JavaScript 引擎在后台默默完成了 4 步核心操作：

1. **创建空对象**：在堆内存中分配一个全新的空对象 `obj = {}`。
2. **链接原型链**：把新对象的内部隐式原型指针 `[[Prototype]]`（在调试器中常显示为 `__proto__`）指向构造函数的 `Car.prototype` 对象。
3. **绑定 `this` 并执行函数体**：把构造函数内的 `this` 绑定到这个新对象 `obj`，逐行执行 `this.make = make` 等赋值语句，为新对象挂载专属属性。
4. **自动返回新对象**：如果构造函数没有显式 `return` 另一个引用类型对象，引擎会自动把填充完毕的 `this` 返回给 `car1`。

### 3.2 实例独立方法 vs 原型（`prototype`）共享方法的内存模型

如果像初学者写法那样把 `this.drive = function () { ... }` 写在构造函数内部，每 `new` 一辆车就会在内存中重复创建一份一模一样的 `drive` 函数对象；而把方法挂载在 `Car.prototype` 上，所有实例都会通过 `[[Prototype]]` 共享同一份函数代码，大幅节省内存：

```text
  [写法 A：方法写在构造函数内 this.drive = fn]          [写法 B：方法挂在 EfficientCar.prototype]

  car1 (堆内存实例 1)                                  eCar1 (堆内存实例 1)
  +---------------------------+                       +---------------------------+
  | make: "Ford"              |                       | make: "Dodge"             |
  | model: "Mustang"          |                       | model: "Charger"          |
  | drive: fn_copy_1  (独立!) |                       | [[Prototype]] ----+       |
  +---------------------------+                       +-------------------+-------+
                                                                          |
  car2 (堆内存实例 2)                                                      v
  +---------------------------+                       EfficientCar.prototype (全实例共享!)
  | make: "Chevrolet"         |                       +---------------------------+
  | model: "Camaro"           |                       | constructor: EfficientCar |
  | drive: fn_copy_2  (独立!) |                       | drive: fn_shared  (仅 1 份)|
  +---------------------------+                       +-------------------+-------+
                                                                          ^
                                                      eCar2 (堆内存实例 2) |
                                                      +-------------------+-------+
                                                      | make: "Honda"             |
                                                      | model: "Civic"            |
                                                      | [[Prototype]] ----+       |
                                                      +---------------------------+
```

### 3.3 完整代码示例：从基础构造函数升级到原型共享与防呆保护

```javascript
// 方式 A：Bro Code 原课基础写法（直观易懂，方法定义在实例自身）
function Car(make, model, year, color) {
    this.make = make;                  // 为当前新实例挂载品牌属性
    this.model = model;                // 挂载型号属性
    this.year = year;                  // 挂载年份属性
    this.color = color;                // 挂载颜色属性
    this.drive = function () {         // 每个实例都会新建一个独立的 drive 函数副本
        console.log(`You drive the ${this.model}`);
    };
}

// 使用 new 关键字批量实例化对象
const car1 = new Car("Ford", "Mustang", 2024, "red");
const car2 = new Car("Chevrolet", "Camaro", 2025, "blue");

console.log(car1.make, car1.model, car1.year, car1.color);
car1.drive();
car2.drive();

// 验证内存副本与类型归属
console.log("每个实例独立的 drive 函数是否相同:", car1.drive === car2.drive);
console.log("car1 instanceof Car:", car1 instanceof Car);
console.log("car1.constructor.name:", car1.constructor.name);

// 方式 B：工程进阶写法（共享方法放到 prototype + new.target 防呆校验）
function EfficientCar(make, model, year) {
    // new.target 在使用 new 调用时指向构造函数本身，直接调用时为 undefined
    if (!new.target) {
        throw new TypeError("EfficientCar 必须使用 new 关键字调用");
    }
    this.make = make;
    this.model = model;
    this.year = year;
}

// 将所有实例共用、逻辑一致的方法挂在原型上，仅占一份函数内存
EfficientCar.prototype.drive = function () {
    console.log(`[原型共享] 驾驶 ${this.year} ${this.make} ${this.model}`);
};

const eCar1 = new EfficientCar("Dodge", "Charger", 2026);
const eCar2 = new EfficientCar("Honda", "Civic", 2024);

eCar1.drive();
eCar2.drive();
console.log("原型方法是否指向同一函数:", eCar1.drive === eCar2.drive);

// 演示忘记写 new 时触发的保护异常
try {
    EfficientCar("Toyota", "Corolla", 2023);
} catch (err) {
    console.log("捕获异常:", err.name + ":", err.message);
}
```

Node.js 运行结果如下：

```text
Ford Mustang 2024 red
You drive the Mustang
You drive the Camaro
每个实例独立的 drive 函数是否相同: false
car1 instanceof Car: true
car1.constructor.name: Car
[原型共享] 驾驶 2026 Dodge Charger
[原型共享] 驾驶 2024 Honda Civic
原型方法是否指向同一函数: true
捕获异常: TypeError: EfficientCar 必须使用 new 关键字调用
```

可以看到：`car1.drive === car2.drive` 为 `false`，而 `eCar1.drive === eCar2.drive` 为 `true`。下一课（第 10 课）的 ES6 `class` 语法，在底层正是自动帮你完成了 `EfficientCar` 这种“强制 `new` 调用 + 方法自动挂到 `.prototype`”的封装！

> [!WARNING]
> **常见坑点：调用普通构造函数时忘记写 `new`**
> 在非严格模式下漏写 `new`（直接写 `Car(...)`）时，函数返回值是 `undefined`，且内部 `this` 会指向全局对象（浏览器中的 `window`），导致 `this.make = "Ford"` 意外污染全局变量。在严格模式下会立刻抛出 `TypeError`，工程上可在构造函数内用 `if (!new.target)` 主动拦截。

在理解构造函数与 `[[Prototype]]` 后，我们就能直接将它与浏览器调试及 Web 安全防御串联起来：

> [!TIP]
> **逆向视角衔接：沿着原型链批量拦截所有实例，以及“原型链污染”的安全防线**
> 1. **调试定位**：在 DevTools 断点拿到陌生对象 `obj` 时，展开其 `[[Prototype]]` 或执行 `obj.constructor.name` 即可反查它的构造来源；若要监控某类创建的所有实例，直接 Hook `Constructor.prototype.methodName` 即可一次性覆盖全局。
> 2. **安全防御前瞻**：正因为所有普通对象默认共享原型链顶端 `Object.prototype`，如果程序在递归合并不可信 JSON 时未过滤 `__proto__`、`constructor`、`prototype` 等特殊键名，就可能触发 **原型链污染（Prototype Pollution）**（将在 W.3 PortSwigger 专题中深入剖析其机理与白名单/`Object.create(null)` 防御方案）。

---

## 课后动手小练习

请不看答案先在本地终端用 `node` 亲自写一遍，再展开解析核对你的思路。

### 练习 1：排查并修复“丢失的 `this`”

下面这段代码希望输出两次 `"Agent Alice is ready"`，但实际运行后两行都会出现 `undefined`。请先口头分析两处错误的根本原因，再给出修复后的代码：

```javascript
const agent = {
    name: "Alice",
    report: () => {
        console.log(`Agent ${this.name} is ready`);
    }
};

agent.report();
const fn = agent.report;
fn();
```

<details>
<summary>点击查看参考答案与解析</summary>

**错误原因分析**：
1. 第一处问题：`report` 被写成了箭头函数。箭头函数不绑定自己的 `this`，而是沿用外层全局/模块作用域的 `this`，该作用域里没有 `name` 属性，因此 `agent.report()` 输出 `Agent undefined is ready`。
2. 第二处问题：即便把 `report` 改成普通函数，执行 `const fn = agent.report; fn();` 时由于是“独立直接调用”（点号左侧没有对象），普通函数的 `this` 会丢失，同样导致 `this.name` 为 `undefined`。

**修复代码**：

```javascript
const agent = {
    name: "Alice",
    // 修复 1：改为普通函数方法（或 ES6 简写 report() { ... }）
    report: function () {
        console.log(`Agent ${this.name} is ready`);
    }
};

agent.report();                        // 输出: Agent Alice is ready

// 修复 2：分离调用前用 bind(agent) 锁定 this，或使用 fn.call(agent)
const fn = agent.report.bind(agent);
fn();                                  // 输出: Agent Alice is ready
```

</details>

---

### 练习 2：构造函数重构与原型共享验证

请编写一个构造函数 `Book(title, author, pages)`：
1. 如果调用者忘记写 `new`，主动抛出 `TypeError`；
2. 每个实例保存独立的 `title`、`author`、`pages` 属性；
3. 在 `Book.prototype` 上挂载共享方法 `summary()`，返回形如 `"《Clean Code》 by Robert C. Martin (464 pages)"` 的字符串；
4. 创建两个实例 `book1`、`book2`，并打印 `book1.summary === book2.summary` 验证方法共享。

<details>
<summary>点击查看参考答案与解析</summary>

```javascript
function Book(title, author, pages) {
    // 防止漏写 new 导致全局污染
    if (!new.target) {
        throw new TypeError("Book 构造函数必须通过 new 调用");
    }
    this.title = title;
    this.author = author;
    this.pages = pages;
}

// 挂载到原型，所有 Book 实例共用同一份函数内存
Book.prototype.summary = function () {
    return `《${this.title}》 by ${this.author} (${this.pages} pages)`;
};

const book1 = new Book("Clean Code", "Robert C. Martin", 464);
const book2 = new Book("You Don't Know JS", "Kyle Simpson", 278);

console.log(book1.summary());
console.log(book2.summary());
console.log("是否共享同一个 summary 函数:", book1.summary === book2.summary); // true
```

</details>

---

### 练习 3：逆向基本功——对构造函数原型方法编写安全无侵入的日志 Hook

假设本地有如下模拟的客户端构造函数：

```javascript
function SessionClient(appId) {
    this.appId = appId;
}

SessionClient.prototype.buildHeader = function (path) {
    return `${this.appId}:${path}`;
};

const client = new SessionClient("APP_9001");
```

请在不修改原有 `SessionClient` 源码的前提下，通过覆写 `SessionClient.prototype.buildHeader` 实现一个日志 Hook：
- 每次调用 `client.buildHeader("/api/profile")` 时，打印当前实例的 `this.appId`、入参列表以及最终返回值；
- 确保原返回值 `"APP_9001:/api/profile"` 原封不动返回给调用方。

<details>
<summary>点击查看参考答案与解析</summary>

**关键点**：
- 必须把 Hook 写在 `SessionClient.prototype.buildHeader` 上，且包装函数必须是**普通 `function`**（不能是箭头函数），才能拿到当前调用实例 `this`；
- 内部必须用 `origBuildHeader.apply(this, args)` 调用原方法并把返回值 `return` 出去。

```javascript
function SessionClient(appId) {
    this.appId = appId;
}

SessionClient.prototype.buildHeader = function (path) {
    return `${this.appId}:${path}`;
};

const client = new SessionClient("APP_9001");

// --- 安装原型级无侵入 Hook ---
const origBuildHeader = SessionClient.prototype.buildHeader;

SessionClient.prototype.buildHeader = function (...args) {
    console.log(`[Hook] appId=${this.appId}, args=${JSON.stringify(args)}`);
    const header = origBuildHeader.apply(this, args); // 透传 this 与全部参数
    console.log(`[Hook] result=${header}`);
    return header;                                    // 保持业务行为完全不变
};

// 验证调用
console.log("Header:", client.buildHeader("/api/profile"));
```

**实测输出**：

```text
[Hook] appId=APP_9001, args=["/api/profile"]
[Hook] result=APP_9001:/api/profile
Header: APP_9001:/api/profile
```

</details>

<!-- NEXT_STEP_NAV_START -->
---

> ⬅️ 上一课：[函数表达式与箭头函数](./08-function-expressions-and-arrow-functions.md) ｜ 📖 [本课目录](./README.md) ｜ ➡️ 下一课：[ES6 类、static、继承（super）与 Getter/Setter（Clas…](./10-classes-inheritance-and-getters.md)
