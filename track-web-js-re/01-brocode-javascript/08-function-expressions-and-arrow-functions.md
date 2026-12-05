# 第 8 课：函数表达式与箭头函数（Function Expressions & Arrow Functions）

> 📍 **当前位置**：[首页](../../README.md) › [🧭 通关向导](../../LEARNING-PATH.md) › [补充支线](../README.md) › [W.1 JavaScript 核心基础（语法 / DOM / 异步）](./README.md) › 第 8 / 16 课

> | 项目 | 内容 |
> | :--- | :--- |
> | **所属阶段** | [补充支线：Web / JavaScript 逆向方向](../README.md) |
> | **所属课程** | [W.1 JavaScript 核心基础（语法 / DOM / 异步）— Bro Code JS](./README.md)（第 8 / 16 课） |
> | **原视频/课程直达链接** | [YouTube 原视频（从 04:45:07 开始）](https://www.youtube.com/watch?v=lfmg-EJ8gm4&t=17107s) |
> | **时长/章节范围** | `04:45:07–05:00:40`（约 15.5 分钟，共 2 个小节） |
> | **前置知识** | 第 5 课《函数定义与变量作用域》、第 6 课《数组与剩余参数》、第 7 课《回调函数与高阶数组方法》 |
> | **资料溯源与严谨度标注** | 基于 Bro Code 公开课程《JavaScript Full Course for free》本课精确章节元数据、ECMAScript (ES6+) 语言规范及 Node.js v18 本地实测编写；原视频逐帧演示细节请对照原视频。 |

**本课涵盖的原视频精确时间戳小节：**
- `04:45:07` Function expressions 🐣（函数表达式：将函数作为值赋值或内联传递）
- `04:52:39` Arrow functions 🎯（箭头函数：更精炼的现代函数写法与词法作用域）

## 本节学习目标

1. 准确区分**函数声明（Function Declaration）**与**函数表达式（Function Expression）**在语法、内存绑定以及**提升机制（Hoisting / TDZ 暂时性死区）**上的核心差异。
2. 熟练将匿名函数表达式直接作为一次性回调传递给 `setTimeout()`、`map()`、`filter()`、`reduce()`，避免为单次使用的逻辑起名而污染全局命名空间。
3. 掌握 ES6 **箭头函数（Arrow Functions）**的完整语法与简写规则（单参数省括号、单表达式隐式返回、返回对象字面量必须包裹圆括号 `({})`）。
4. 深刻理解箭头函数与传统 `function` 在 `this` 绑定、`arguments` 对象及 `new` 构造调用上的三大本质区别，能在浏览器逆向中轻松拆解嵌套箭头函数、IIFE 模块封装，并在编写 Hook 脚本时避开 `this` 丢失陷阱。

## 核心英文术语对照表

| 英文术语 | 中文含义 | 本课核心理解 |
| :--- | :--- | :--- |
| `Function Declaration` | 函数声明 | 使用 `function name() {}` 独立声明函数的语句，会在作用域创建阶段被整体提升 |
| `Function Expression` | 函数表达式 | 将函数作为“值”赋给变量或直接作为参数传入的表达式，例如 `const fn = function() {};` |
| `Anonymous Function` | 匿名函数 | 没有显式标识符名称的函数，常用于一次性回调或立即执行函数 |
| `Named Function Expression (NFE)` | 具名函数表达式 | 带内部名称的函数表达式（`const f = function inner() {}`），便于递归与调试栈识别 |
| `Hoisting` | 变量/函数提升 | JS 引擎在执行代码前先扫描并登记当前作用域内声明的机制 |
| `Temporal Dead Zone (TDZ)` | 暂时性死区 | 从作用域开始到 `let`/`const` 完成初始化前的区域，期间访问变量会抛出 `ReferenceError` |
| `Arrow Function` | 箭头函数 | ES6 引入的 `(params) => expr` 紧凑函数语法，具备词法 `this` 特性 |
| `Implicit Return` | 隐式返回 | 箭头函数省略花括号 `{}` 时，自动将单条表达式的求值结果作为返回值 |
| `Lexical this` | 词法 `this` 绑定 | 箭头函数不创建自己的 `this`，而是永久沿用定义时外层作用域的 `this` |
| `IIFE` | 立即执行函数表达式 | `Immediately Invoked Function Expression`，定义后立即调用以隔离私有作用域 |
| `Currying` | 柯里化 | 将接收多个参数的函数拆解为连续返回单参数箭头函数的嵌套链（如 `a => b => a + b`） |
| `Namespace Pollution` | 命名空间污染 | 在全局作用域定义过多一次性函数名，导致命名冲突与代码难以维护 |

---

## 一、函数声明 vs 函数表达式：不只是写法不同

在第 7 课中，我们每用一次 `map()`、`filter()` 或 `reduce()`，都要先在外面单独写一个具名的 `function isAdult(...)` 或 `function sum(...)`。但如果某个回调函数只在这里用一次，给它起一个全局名字不仅啰嗦，还会造成**命名空间污染（Namespace Pollution）**。

JavaScript 提供了另一种定义函数的方式——**函数表达式（Function Expression）**：它不把函数当成独立语句，而是**把函数当作一个普通“值”**，可以直接赋给变量，也可以直接塞进另一个函数的参数列表里！

### 1. 底层执行时机差异：Hoisting（提升）与 TDZ（暂时性死区）

很多初学者误以为 `function add(a, b) {}` 和 `const add = function(a, b) {};` 只是风格偏好不同。实际上，JS 引擎在执行代码前会经历**创建阶段（Creation Phase）**和**执行阶段（Execution Phase）**，二者表现截然不同：

```mermaid
flowchart TD
    Start["进入当前作用域"] --> Create["1. 创建阶段 (扫描声明)"]
    Create --> Decl["function add() 函数声明: 完整函数体提前绑定至内存"]
    Create --> Expr["const multiply = function() 函数表达式: 标识符登记但处于 TDZ 未初始化"]
    Decl --> Exec["2. 执行阶段 (逐行运行)"]
    Expr --> Exec
    Exec --> CallDecl["声明之前调用 add(): 正常执行并返回结果"]
    Exec --> CallExpr["初始化之前调用 multiply(): 抛出 ReferenceError (TDZ 保护)"]
    CallExpr --> InitExpr["执行到赋值语句后: multiply 绑定函数对象，此后可正常调用"]
```

- **函数声明**：整个函数体都会被“提升”，因此**可以在声明语句之前调用**；
- **用 `const`/`let` 赋值的函数表达式**：遵循暂时性死区（TDZ）规则，**必须先定义再调用**，强迫代码保持清晰的自上而下依赖顺序（如果使用旧式 `var`，变量名虽被提升但初始值为 `undefined`，提前调用会抛出 `TypeError: fn is not a function`）。

### 实操示例 1：提升对比、匿名回调内联与具名函数表达式（NFE）

```javascript
// 1. 函数声明会被整体提升，因此在定义之前就可以正常调用
console.log("声明前调用 add(3, 5):", add(3, 5));

function add(a, b) {
  return a + b;
}

// 2. const 函数表达式处于 TDZ 中，初始化前访问会抛出 ReferenceError
try {
  // 通过 eval 隔离演练，避免静态报错中断后续示例代码运行
  eval(`
    multiply(3, 5);
    const multiply = function(a, b) { return a * b; };
  `);
} catch (err) {
  console.log("const 函数表达式声明前调用报错:", err.name + ":", err.message);
}

// 3. 将匿名函数表达式直接作为参数传给高阶数组方法（告别多余命名）
const numbers = [1, 2, 3, 4, 5, 6];

const squares = numbers.map(function(element) {
  return Math.pow(element, 2);
});

const evenNums = numbers.filter(function(element) {
  return element % 2 === 0;
});

const sumAll = numbers.reduce(function(acc, element) {
  return acc + element;
}, 0);

console.log("平方 squares:", squares);
console.log("偶数 evenNums:", evenNums);
console.log("总和 sumAll:", sumAll);

// 4. 具名函数表达式（NFE）：内部名称 fact 仅在函数体内可见，便于递归和调试栈展示
const factorial = function fact(n) {
  if (n <= 1) return 1;
  return n * fact(n - 1);
};
console.log("NFE 计算 5! =", factorial(5));
```

**运行输出：**

```text
声明前调用 add(3, 5): 8
const 函数表达式声明前调用报错: ReferenceError: Cannot access 'multiply' before initialization
平方 squares: [ 1, 4, 9, 16, 25, 36 ]
偶数 evenNums: [ 2, 4, 6 ]
总和 sumAll: 21
NFE 计算 5! = 120
```

此外，在定时任务 `setTimeout()` 中直接传入匿名函数表达式也非常常见：

```javascript
// 300 毫秒后执行一次性的匿名函数，无需在外部单独命名
setTimeout(function() {
  console.log("定时回调已触发！");
}, 300);
```

> [!TIP]
> **逆向视角衔接：为什么 Chrome DevTools 的 Call Stack 里满屏都是 `(anonymous)`？**
> 在逆向现代前端打包代码（Webpack / Vite / Rollup）或混淆脚本时，经常在调试器右侧的 **Call Stack（调用栈）** 中看到一连串 `(anonymous)`。原因正是：
> 1. 业务回调大量使用了**匿名函数表达式**或**箭头函数**，它们没有静态函数名；
> 2. 打包器与保护脚本普遍使用 **IIFE（立即执行函数表达式）** `(function() { ... })()` 把私有密钥、签名算法和内部状态锁在局部作用域里，避免暴露到全局 `window` 对象上。
> 遇到 `(anonymous)` 切勿被吓到：直接点击调用栈条目右侧的 `文件名:行号:列号` 即可精准跳转源码，再结合 **Scope（作用域）** 面板查看闭包变量即可还原完整执行脉络。

---

## 二、箭头函数（Arrow Functions）：更精炼的现代函数写法

ES6（2015 年）引入了**箭头函数（Arrow Functions）**，使用“胖箭头” `=>` 替代冗长的 `function` 关键字，专门用来让短小的一次性函数和回调代码变得更加简洁清晰。

基本演进过程如下：

```javascript
// 传统匿名函数表达式
const square1 = function(x) { return x * x; };

// 箭头函数完整形态
const square2 = (x) => { return x * x; };

// 箭头函数最简形态（单参数省括号 + 单表达式隐式返回）
const square3 = x => x * x;
```

### 箭头函数四大书写规则速查

| 场景 | 语法规则 | 正确示例 |
| :--- | :--- | :--- |
| **无参数** | 必须保留空圆括号 `()` | `() => console.log("Ready")` |
| **单个普通参数** | 可省略圆括号（但有默认值或剩余参数时不可省） | `n => n * 2`；带默认值须写 `(n = 1) => n * 2` |
| **多个参数** | 必须用圆括号包裹 | `(acc, cur) => acc + cur` |
| **单条表达式语句** | 省略 `{}` 和 `return`，触发**隐式返回** | `(a, b) => a + b` |
| **多条语句代码块** | 必须加 `{}`，如需返回值必须**显式写 `return`** | `(a, b) => { const s = a + b; return s; }` |

### 实操示例 2：多语句箭头函数、定时回调与高阶数组方法一行流

```javascript
// 1. 多条语句的箭头函数：必须使用花括号 {} 包裹函数体
const greet = (name, role) => {
  console.log(`你好，${name}！`);
  console.log(`当前学习方向：${role}`);
};
greet("Alex", "Web / JS 逆向基础");

// 2. 用箭头函数将第 7 课的 map / filter / reduce 压缩为极简高可读写法
const nums = [1, 2, 3, 4, 5, 6];

const doubled = nums.map(n => n * 2);                  // 单参数 + 隐式返回
const odds = nums.filter(n => n % 2 !== 0);            // 谓词表达式直接返回布尔值
const total = nums.reduce((acc, n) => acc + n, 0);     // 双参数必须加括号

console.log("翻倍 doubled:", doubled);
console.log("奇数 odds:", odds);
console.log("求和 total:", total);

// 3. 演示隐式返回“对象字面量”时的经典陷阱与正确写法
const brokenMakeUser = name => { user: name };    // 错误：{} 被解析为代码块！
const fixedMakeUser = name => ({ user: name });   // 正确：外层加 () 强制作为表达式

console.log("漏写括号返回:", brokenMakeUser("Alice"));
console.log("正确加括号返回:", fixedMakeUser("Alice"));
```

**运行输出：**

```text
你好，Alex！
当前学习方向：Web / JS 逆向基础
翻倍 doubled: [ 2, 4, 6, 8, 10, 12 ]
奇数 odds: [ 1, 3, 5 ]
求和 total: 21
漏写括号返回: undefined
正确加括号返回: { user: 'Alice' }
```

> [!WARNING]
> **常见坑点与避坑指南：返回对象字面量漏写圆括号 `()`，以及箭头前意外换行**
> 1. **隐式返回对象必须包 `()`**：在 `name => { user: name }` 中，JS 解析器看到 `=>` 后紧跟 `{`，会优先把它当作**函数体代码块**，里面的 `user:` 被当成了冷门的 **Label（跳转标签）**，随后执行表达式 `name` 却没有任何 `return`，最终悄无声息地返回 `undefined` 且不报语法错误！务必写成 `name => ({ user: name })`。
> 2. **参数列表与 `=>` 之间绝不能换行**：`const f = (x)` 换行后接 `=> x * 2` 会直接触发 `SyntaxError`；如果一行太长需要换行，可以把换行放在 `=>` 之后。

---

## 三、深度原理：箭头函数不是普通函数的“纯语法糖”

很多入门教程只说“箭头函数就是 `function` 的简写”，但这种理解在实际开发和 JS 逆向中会埋下严重隐患。在 ECMAScript 规范层面，箭头函数与普通函数存在 **3 个决定性的运行时差异**：

1. **没有自己的 `this`（词法 `this` 绑定）**：
   - 普通函数的 `this` 是**动态绑定**的，取决于函数“怎么被调用”（例如作为对象方法调用、独立调用还是 `call`/`apply` 调用）；
   - 箭头函数根本没有内部 `this` 绑定，它在**定义的那一刻**就向外层作用域借用 `this`，并且后续无法通过 `.call()`、`.apply()` 或 `.bind()` 修改。这使它非常适合写在对象方法内部的回调（如 `forEach`、`setTimeout`）中，自动保持对外层对象的引用！
2. **没有自己的 `arguments` 类数组对象**：
   - 传统函数内部可以访问隐式对象 `arguments` 来读取所有实参；
   - 箭头函数没有自己的 `arguments`，如果需要接收不定长参数，应使用第 6 课学过的**剩余参数（Rest Parameters）** `(...args) => ...`。
3. **不能作为构造函数使用（没有 `prototype`）**：
   - 箭头函数缺少内部 `[[Construct]]` 方法，因此对它使用 `new` 关键字会立即抛出 `TypeError`。

### 实操示例 3：在 Node.js 中直观验证三大本质差异

```javascript
"use strict"; // 开启严格模式，使普通函数独立调用时 this 为 undefined（与 ES 模块一致）

// 差异 1：回调中的动态 this vs 词法 this
const logger = {
  prefix: "[API-Monitor]",

  // 错误示范：在普通回调中，this 不再指向 logger（严格模式下为 undefined，非严格浏览器下为 window）
  logWithRegular: function(items) {
    items.forEach(function(item) {
      console.log("普通回调中的 this:", this);
    });
  },

  // 正确示范：箭头函数自动继承外层 logWithArrow 调用时的 this（即 logger 对象）
  logWithArrow: function(items) {
    items.forEach(item => {
      console.log(`${this.prefix} 捕获路径: ${item}`);
    });
  }
};

logger.logWithRegular(["/login"]);
logger.logWithArrow(["/login", "/profile"]);

// 差异 2：箭头函数使用剩余参数 (...args) 替代 arguments
const sumArrow = (...args) => args.reduce((a, b) => a + b, 0);
console.log("箭头函数剩余参数求和:", sumArrow(10, 20, 30));

// 差异 3：箭头函数不能配合 new 作为构造函数调用
const Point = (x, y) => ({ x, y });
try {
  new Point(1, 2);
} catch (err) {
  console.log("对箭头函数使用 new 报错:", err.name + ":", err.message);
}
```

**运行输出：**

```text
普通回调中的 this: undefined
[API-Monitor] 捕获路径: /login
[API-Monitor] 捕获路径: /profile
箭头函数剩余参数求和: 60
对箭头函数使用 new 报错: TypeError: Point is not a constructor
```

> [!TIP]
> **逆向视角衔接：看懂压缩代码里的“连续箭头链”与编写 Hook 时的 `this` 致命陷阱**
> 1. **一秒拆解连续多箭头（柯里化函数）**：在 Webpack 压缩包、React 中间件或 JS 混淆题中，常看到形如 `const f = a => b => c => a ^ b ^ c;` 的代码。记住**右结合拆解口诀——从右往左加括号**：
>    ```text
>    a => b => c => a ^ b ^ c
>    等价于：
>    a => ( b => ( c => (a ^ b ^ c) ) )
>    即：先传 a 返回一个函数 -> 再传 b 返回一个函数 -> 最后传 c 才真正算出 a ^ b ^ c！
>    调用方式：f(1)(2)(3)
>    ```
> 2. **编写浏览器 Hook 脚本时严禁滥用箭头函数！** 在后续使用 DevTools 控制台拦截 `XMLHttpRequest.prototype.open` 或对象方法监控请求参数时，若错误地把 Hook 函数写成箭头函数 `XMLHttpRequest.prototype.open = (...args) => { return origOpen.apply(this, args); }`，因为箭头函数捕获了外层全局 `this`（`window`）而非当前被调用的 `xhr` 实例，请求会瞬间报错崩溃！**凡是需要动态获取调用者实例 `this` 的对象方法或原型 Hook，必须使用传统 `function`！**

---

## 四、综合演练：IIFE 封装、箭头函数管道与选型指南

在实际项目中，我们应该根据“是否需要提升、是否需要动态 `this`、逻辑复杂度”来理性选择三种函数形式：

| 选用场景 | 推荐写法 | 核心理由 |
| :--- | :--- | :--- |
| 模块顶层的核心复用函数、需要提前调用 | **函数声明** `function foo() {}` | 具名清晰，调用栈可读性强，支持提升 |
| 对象方法、原型方法、浏览器 Hook 包装器 | **普通函数表达式** `function() {}` | 需要根据调用者动态绑定 `this` |
| `map`/`filter`/`reduce`/`setTimeout` 等短回调 | **箭头函数** `x => ...` | 简洁无冗余，自动继承外层 `this` |
| 封装一次性私有初始化作用域 | **IIFE** `(function() { ... })()` | 隔离私有变量，防止泄露到全局作用域 |

### 实操示例 4：迷你前端请求参数规范化流水线（IIFE + 柯里化箭头 + 高阶数组方法）

下面这段无害本地教学脚本模拟了真实前端 SDK 常见写法：外层用 IIFE 保护私有标记 `SECRET_TAG`，内部用柯里化箭头函数生成日志工具，并用箭头函数配合 `filter` → `map` → `sort` → `join` 清洗并规范化请求参数。

```javascript
// 外层使用 IIFE（立即执行函数表达式）构造独立模块作用域
const requestHelper = (function() {
  // 私有常量隔离在 IIFE 局部作用域内，外部代码无法直接读取或篡改
  const SECRET_TAG = "v1-demo";

  // 柯里化箭头函数：第一层固定日志标签，第二层接收具体日志内容
  const makeLogger = tag => msg => `[${tag}] ${msg}`;
  const log = makeLogger("SIGN-PIPELINE");

  // 使用箭头函数串联 filter -> map -> sort -> join 清洗参数列表
  const normalize = entries =>
    entries
      .filter(entry => entry[1] !== "" && entry[1] !== null && entry[1] !== undefined)
      .map(entry => `${entry[0]}=${entry[1]}`)
      .sort()
      .join("&");

  // 仅对外暴露必要的公开接口对象
  return {
    buildCanonical: entries => {
      const canonical = normalize(entries);
      console.log(log(`规范化串 = ${canonical} | 标记 = ${SECRET_TAG}`));
      return `${canonical}&tag=${SECRET_TAG}`;
    }
  };
})();

// 模拟传入一组乱序且含空字段的请求参数
const signedInput = requestHelper.buildCanonical([
  ["page", "3"],
  ["token", ""],
  ["action", "list"],
  ["user", "bob"]
]);

console.log("最终输出:", signedInput);
```

**运行输出：**

```text
[SIGN-PIPELINE] 规范化串 = action=list&page=3&user=bob | 标记 = v1-demo
最终输出: action=list&page=3&user=bob&tag=v1-demo
```

观察上面的结构可以发现：外部即使打印 `requestHelper`，也只能看到 `buildCanonical` 方法，看不到 `SECRET_TAG` 和 `normalize`——这就是前端代码保护隐私逻辑与封装模块的经典套路（我们将在第 12 课《闭包》中彻底拆解其底层内存原理）。

---

## 课后动手小练习

### 练习 1：语法与提升排错

分析下面两段代码的运行结果，解释原因并写出正确修复代码：

```javascript
// 代码段 A
console.log(calc(10));
const calc = x => x + 1;

// 代码段 B
const names = ["alice", "bob"];
const users = names.map(name => { id: name });
console.log(users);
```

<details><summary>点击查看参考答案与解析</summary>

1. **代码段 A**：
   - **运行结果**：抛出 `ReferenceError: Cannot access 'calc' before initialization`。
   - **原因**：箭头函数本质上属于**函数表达式**，使用 `const` 声明后在初始化之前处于**暂时性死区（TDZ）**，不会像 `function calc(x) {}` 那样被整体提升。
   - **修复方案**：将调用语句移动到 `const calc = x => x + 1;` 之后，或改用函数声明 `function calc(x) { return x + 1; }`。

2. **代码段 B**：
   - **运行结果**：输出 `[ undefined, undefined ]`。
   - **原因**：`name => { id: name }` 中的花括号 `{}` 被解析为函数体代码块而非对象字面量，`id:` 被当成了标签语句，且函数体内没有 `return`。
   - **修复方案**：用圆括号包裹返回的对象字面量：
     ```javascript
     const users = names.map(name => ({ id: name }));
     console.log(users); // [ { id: 'alice' }, { id: 'bob' } ]
     ```

</details>

### 练习 2：将传统命名回调重构为简洁箭头函数链

将下面这段第 7 课风格的传统代码重构为简洁的箭头函数链式写法（保留完全等价的计算逻辑），并思考：什么情况下**不应该**把箭头函数强行压缩成一行？

```javascript
const rawScores = [42, 85, 91, 58, 76, 100];

function isPassed(score) {
  return score >= 60;
}
function addBonus(score) {
  return score + 5;
}
function sumScores(acc, score) {
  return acc + score;
}

const passedBonusSum = rawScores.filter(isPassed).map(addBonus).reduce(sumScores, 0);
console.log("及格加分后的总分:", passedBonusSum);
```

<details><summary>点击查看参考答案与解析</summary>

**重构后的箭头函数链式写法：**

```javascript
const rawScores = [42, 85, 91, 58, 76, 100];

const passedBonusSum = rawScores
  .filter(score => score >= 60)       // 筛选出 [85, 91, 76, 100]
  .map(score => score + 5)            // 每项加 5 得 [90, 96, 81, 105]
  .reduce((acc, score) => acc + score, 0); // 累加得 372

console.log("及格加分后的总分:", passedBonusSum);
```

**验证输出：**
```text
及格加分后的总分: 372
```

**何时不建议压缩成一行箭头函数：**
1. 回调内部包含多步复杂分支、边界判断或需要打印调试日志时，应使用 `{ ... }` 多行代码块或抽离为有语义的具名函数；
2. 同一段逻辑在多处复用时，抽成具名函数能避免代码重复，且在报错堆栈中更容易定位问题。

</details>

### 练习 3：逆向读码与 Hook `this` 避坑

完成以下两道贴近实战的小题：
1. 将下面这行压缩代码风格的柯里化箭头函数还原为等价的传统 `function` 嵌套写法，并口算 `enc(7)("AB")` 的结果（提示：`'A'` 的 ASCII 码为 `65`，`'B'` 为 `66`）：
   ```javascript
   const enc = k => s => [...s].map(c => c.charCodeAt(0) ^ k);
   ```
2. 下面模拟了一个本地客户端原型 `FakeClient.prototype.send`，有人想在控制台 Hook 该方法以打印访问的完整 URL，但写法存在致命缺陷，请指出错误并修复：
   ```javascript
   function FakeClient(baseUrl) {
     this.baseUrl = baseUrl;
   }
   FakeClient.prototype.send = function(path) {
     return `GET ${this.baseUrl}${path}`;
   };

   // 有缺陷的 Hook 写法：
   const origSend = FakeClient.prototype.send;
   FakeClient.prototype.send = path => {
     console.log(`[Hook拦截] 准备访问: ${this.baseUrl}${path}`);
     return origSend.call(this, path);
   };
   ```

<details><summary>点击查看参考答案与解析</summary>

1. **还原柯里化箭头函数与口算结果**：
   ```javascript
   const enc = function(k) {
     return function(s) {
       return [...s].map(function(c) {
         return c.charCodeAt(0) ^ k;
       });
     };
   };
   ```
   - `enc(7)` 固定密钥 `k = 7` 并返回内层函数；
   - 再传入 `"AB"`，展开为 `['A', 'B']`，分别取 ASCII 码并与 `7` 异或：
     - `'A'`：`65 ^ 7 = (64 + 1) ^ 7 = 64 + 6 = 70`
     - `'B'`：`66 ^ 7 = (64 + 2) ^ 7 = 64 + 5 = 69`
   - 最终返回 `[ 70, 69 ]`。

2. **Hook 原型方法的 `this` 缺陷分析与修复**：
   - **缺陷原因**：重写 `FakeClient.prototype.send` 时使用了箭头函数 `path => { ... }`。箭头函数没有自己的动态 `this`，导致调用 `client.send("/api/status")` 时，`this` 指向的是外层全局作用域（或严格模式下的 `undefined`），而不是 `client` 实例，`this.baseUrl` 会变成 `undefined` 甚至直接抛出 `TypeError`。
   - **正确修复写法（必须使用普通 `function`）**：
     ```javascript
     const origSend = FakeClient.prototype.send;
     FakeClient.prototype.send = function(path) {
       console.log(`[Hook拦截] 准备访问: ${this.baseUrl}${path}`);
       return origSend.call(this, path);
     };

     const client = new FakeClient("https://example.local");
     console.log(client.send("/api/status"));
     // 输出：
     // [Hook拦截] 准备访问: https://example.local/api/status
     // GET https://example.local/api/status
     ```

</details>

<!-- NEXT_STEP_NAV_START -->
---

> ⬅️ 上一课：[回调函数与高阶数组方法](./07-callbacks-and-higher-order-methods.md) ｜ 📖 [本课目录](./README.md) ｜ ➡️ 下一课：[JavaScript 对象、this 绑定与构造函数](./09-objects-this-and-constructors.md)
