# 第 10 课：ES6 类、static、继承（super）与 Getter/Setter（Classes, static, Inheritance, super & Getters/Setters）

> 📍 **当前位置**：[首页](../../README.md) › [🧭 通关向导](../../LEARNING-PATH.md) › [补充支线](../README.md) › [W.1 JavaScript 核心基础（语法 / DOM / 异步）](./README.md) › 第 10 / 16 课

> | 项目 | 内容 |
> | :--- | :--- |
> | **所属阶段** | [补充支线：Web / JavaScript 逆向方向](../README.md) |
> | **所属课程** | [W.1 JavaScript 核心基础（语法 / DOM / 异步）— Bro Code JS](./README.md)（第 10 / 16 课） |
> | **原视频 / 课程直达** | [Bro Code JavaScript Full Course（05:17:38 起）](https://www.youtube.com/watch?v=lfmg-EJ8gm4&t=19058s) |
> | **时长 / 章节范围** | `05:17:38–06:01:28`（共 43 分 50 秒，覆盖 5 个核心小节） |
> | **前置知识** | 第 5 课（函数与作用域）、第 9 课（对象字面量、`this` 绑定、构造函数与 `prototype` 原型） |
> | **资料溯源与严谨度** | 基于本集原视频公开章节元数据与 ECMAScript（ES6+）标准编写，并补充浏览器 JavaScript 逆向与属性级 Hook 调试视角；所有代码与运行输出均在 Linux Node.js `v18.19.1` 环境下实测验证，原视频逐帧细节请对照原视频核对。 |

### 本课涵盖的原视频精确时间戳小节

- [`05:17:38`](https://www.youtube.com/watch?v=lfmg-EJ8gm4&t=19058s) `Classes 🏭` —— ES6 `class` 语法、`constructor()` 与实例方法定义
- [`05:23:47`](https://www.youtube.com/watch?v=lfmg-EJ8gm4&t=19427s) `STATIC keyword ⚡` —— `static` 静态属性/静态方法与类级别状态统计
- [`05:31:50`](https://www.youtube.com/watch?v=lfmg-EJ8gm4&t=19910s) `Inheritance 🐇` —— 使用 `extends` 实现类继承与原型链复用
- [`05:38:53`](https://www.youtube.com/watch?v=lfmg-EJ8gm4&t=20333s) `SUPER keyword 🦸‍♂️` —— 使用 `super()` 初始化父类属性与 `super.method()` 复用父类方法
- [`05:48:14`](https://www.youtube.com/watch?v=lfmg-EJ8gm4&t=20894s) `Getters & Setters 📐` —— 使用 `get` / `set` 访问器实现属性校验、计算属性与封装

---

## 本节学习目标

完成本课学习并亲手运行所有代码示例后，你应当能够做到：

1. **穿透 ES6 `class` 的语法糖本质**：能够使用 `class` 与 `constructor()` 规范地组织对象蓝图，并清楚它在底层依然基于第 9 课学过的“构造函数 + `prototype` 原型共享”机制。
2. **准确区分实例成员与 `static` 静态成员**：懂得何时将工具方法或全局计数器声明为 `static`，明确“实例访问不到静态成员、类直接调用静态成员”的边界。
3. **熟练构建 `extends` 继承体系并正确使用 `super`**：掌握子类构造器中必须先调用 `super()` 的规则，能画出从实例到父类原型的完整原型链查找路径。
4. **用 Getter / Setter 实现数据校验与动态计算属性**：避开读写同名属性引发无限递归爆栈的常见错误，理解属性描述符（Property Descriptor）中访问器属性的底层结构。
5. **掌握浏览器 JS 逆向中的属性级 Hook 原理**：理解 `get` / `set` 与 `Object.defineProperty()` 的内在等价关系，能对本地模拟对象的敏感属性（如签名 Token）安装无侵入读写监控 Hook。

---

## 核心英文术语对照表

| 英文术语 | 中文含义 | 本课核心理解 |
| :--- | :--- | :--- |
| **ES6 Class** | ES6 类 | ECMAScript 2015 引入的面向对象蓝图语法，让构造函数与原型方法写法更清晰统一 |
| **Syntactic Sugar** | 语法糖 | 底层机制不变（仍是函数与原型链），但表面提供更易读、更安全语法封装的语言特性 |
| **`constructor()`** | 构造方法 | 类内部用于初始化新实例属性的特殊方法，在 `new ClassName(...)` 时自动触发 |
| **Static Property / Method** | 静态属性 / 静态方法 | 带有 `static` 关键字的成员，直接挂在类本身上，归属类而非单个实例对象 |
| **Inheritance (`extends`)** | 继承 | 子类通过 `extends` 复用父类的属性与方法，同时添加或扩展自身专属能力 |
| **Parent / Superclass** | 父类 / 超类 | 被继承的基础类（例如 `Animal`），负责存放多个子类的公共逻辑 |
| **Child / Subclass** | 子类 / 派生类 | 通过 `extends` 继承父类的具体类（例如 `Rabbit`、`Fish`、`Hawk`） |
| **`super` Keyword** | `super` 关键字 | 在子类构造器中调用父类构造器 `super(...)`，或在子类方法中调用父类同名方法 `super.fn()` |
| **Prototype Chain** | 原型链 | 实例查找属性或方法时，沿 `[[Prototype]]` 逐级向上回溯直到 `Object.prototype` 与 `null` 的链条 |
| **Method Overriding** | 方法重写 | 子类定义与父类同名的方法以定制新行为，需要时可配合 `super.method()` 叠加父类逻辑 |
| **Getter (`get`)** | 读取器 / 访问器 | 让属性在被读取（`obj.prop`）时自动执行校验、格式化或实时计算逻辑的特殊方法 |
| **Setter (`set`)** | 设置器 / 修改器 | 让属性在被赋值（`obj.prop = val`）时自动执行类型校验或拦截逻辑的特殊方法 |
| **Property Descriptor** | 属性描述符 | JS 引擎内部描述属性特征的元数据对象（含 `value`/`writable` 或 `get`/`set`、`configurable` 等） |

---

## 一、ES6 类（Classes）：构造函数的现代化语法糖

对应原视频 `05:17:38 Classes 🏭`。

在上一课中，我们看到传统构造函数需要把属性写在 `function EfficientCar` 里，再把共享方法一个个手动挂到 `EfficientCar.prototype.drive = ...` 上，还要自己写 `if (!new.target)` 防止漏写 `new`。ES6 引入的 **`class` 关键字**把这套模式整合进了一个清爽的代码块里，并且自带三项安全升级：

1. **自动挂原型**：写在 `class` 内部的普通方法（如 `displayProduct()`）会自动放到 `Product.prototype` 上供所有实例共享，不会重复占用内存；
2. **强制 `new` 调用**：如果忘记写 `new` 直接调用 `Product(...)`，引擎会自动抛出 `TypeError`，绝不会意外污染全局对象；
3. **默认严格模式 & 不可提升**：类体内的所有代码自动运行在 `"use strict"` 严格模式下，且与 `let`/`const` 一样存在暂时性死区（必须先声明后实例化）。

### 1.1 `Product` 完整示例与“去糖”验证

```javascript
// 定义 ES6 类 Product（商品蓝图）
class Product {
    // constructor 在执行 new Product(...) 时自动运行
    constructor(name, price) {
        this.name = name;              // 实例专属属性：商品名
        this.price = price;            // 实例专属属性：单价
    }

    // 类方法无需写 function 关键字，自动挂载到 Product.prototype
    displayProduct() {
        console.log(`Product: ${this.name}`);
        console.log(`Price: $${this.price.toFixed(2)}`);
    }

    // 带参数的实例方法：计算含税总价
    calculateTotal(salesTax) {
        return this.price + (this.price * salesTax);
    }
}

const salesTax = 0.05;                 // 5% 消费税
const product1 = new Product("Shirt", 19.99);
const product2 = new Product("Pants", 22.50);

product1.displayProduct();
const total1 = product1.calculateTotal(salesTax);
console.log(`Total price (with tax): $${total1.toFixed(2)}`);

// --- 揭开 class 的底层语法糖真相 ---
console.log("typeof Product:", typeof Product); // 本质仍是 function！
console.log("prototype 共享方法:", product1.displayProduct === product2.displayProduct);
console.log("Product.prototype 成员:", Object.getOwnPropertyNames(Product.prototype));

// 验证不写 new 直接调用类会触发 TypeError
try {
    Product("Hat", 15);
} catch (err) {
    console.log("忘记 new 报错:", err.name + ":", err.message);
}
```

Node.js 运行输出如下：

```text
Product: Shirt
Price: $19.99
Total price (with tax): $20.99
typeof Product: function
prototype 共享方法: true
Product.prototype 成员: [ 'constructor', 'displayProduct', 'calculateTotal' ]
忘记 new 报错: TypeError: Class constructor Product cannot be invoked without 'new'
```

> [!TIP]
> **逆向视角衔接：识别 Webpack / Babel 编译打包后的“去糖”类结构**
> 在浏览器中分析压缩后的前端代码时，源码里的 `class Signer { ... }` 常常被 Babel 或 TypeScript 降级为 `_classCallCheck(this, Signer)`（对应禁止无 `new` 调用检查）加 `_createClass(Signer, protoMethods, staticMethods)` 的组合。一旦认出这种“构造函数 + 原型方法表 + 静态方法表”的结构，就可以直接在控制台通过 `Signer.prototype.sign` 定位或 Hook 目标方法。

下面是一段 Babel 降级 ES6 `class` 后的典型产物形态对照（辅助阅读，无需单独运行）：

```javascript
// Babel 降级 ES6 class 的典型形态：本质仍是构造函数 + prototype + 静态属性
var Signer = function () {
    function Signer(key) {
        _classCallCheck(this, Signer); // 对应“禁止无 new 调用”的检查
        this.key = key;
    }
    _createClass(Signer, [
        { key: "sign", value: function sign(msg) { /* 实例方法 -> 挂到 Signer.prototype */ } }
    ], [
        { key: "version", value: function version() { /* static 方法 -> 挂到 Signer 本身 */ } }
    ]);
    return Signer;
}();
```

---

## 二、`static` 静态成员：属于类本身的工具与计数器

对应原视频 `05:23:47 STATIC keyword ⚡`。

默认情况下，写在 `class` 里的属性和方法都属于通过 `new` 创建出来的**具体实例**。但有些数据或工具函数并不依赖某个单独实例的状态——例如数学常数 `PI`、圆面积计算公式，或者“当前系统一共创建了多少个 `User` 实例”的全局计数器。这时就应该加上 **`static` 关键字**。

`static` 的核心规则只有一句话：**静态属性和静态方法直接挂载在类（构造函数）本身上，必须通过 `类名.成员` 访问，不能通过实例对象访问。**

```javascript
// 示例 1：纯工具类 MathUtil —— 无需 new 实例化，直接通过类名调用
class MathUtil {
    static PI = 3.14159;               // 静态属性：属于 MathUtil 本身

    static getDiameter(radius) {       // 静态方法：求直径
        return radius * 2;
    }

    static getCircumference(radius) {  // 静态方法内的 this 指向 MathUtil 类本身
        return 2 * this.PI * radius;
    }

    static getArea(radius) {
        return this.PI * radius * radius;
    }
}

console.log("PI:", MathUtil.PI);
console.log("Diameter(10):", MathUtil.getDiameter(10));
console.log("Circumference(10):", MathUtil.getCircumference(10).toFixed(2));
console.log("Area(10):", MathUtil.getArea(10).toFixed(2));

// 示例 2：混合类 User —— 实例属性保存各自用户名，静态属性统计全类实例总数
class User {
    static userCount = 0;              // 全类共享的在线人数计数器

    constructor(username) {
        this.username = username;      // 每个用户实例自己的名字
        User.userCount++;              // 每 new 一个用户，类上的计数器 +1
    }

    sayHello() {                       // 实例方法：依赖 this.username
        console.log(`Hello, my username is ${this.username}`);
    }

    static getUserCount() {            // 静态方法：统一读取类级别计数
        console.log(`There are ${User.userCount} users online`);
    }
}

const user1 = new User("Spongebob");
const user2 = new User("Patrick");
const user3 = new User("Sandy");

user1.sayHello();
console.log("实例访问 static 属性:", user1.userCount); // undefined（实例上没有该属性）
User.getUserCount();                   // 正确方式：通过类名调用
```

Node.js 运行结果如下：

```text
PI: 3.14159
Diameter(10): 20
Circumference(10): 62.83
Area(10): 314.16
Hello, my username is Spongebob
实例访问 static 属性: undefined
There are 3 users online
```

顺便一提，JavaScript 内置的 `Math.random()`、`Object.keys()`、`Array.isArray()`、`JSON.parse()` 全都是“挂载在类/命名空间对象上的静态工具方法”设计思路。

---

## 三、继承（Inheritance）与 `super` 关键字：沿着原型链复用与扩展

对应原视频 `05:31:50 Inheritance 🐇` 与 `05:38:53 SUPER keyword 🦸‍♂️`。

假设你在做一个动物园模拟程序，需要定义 `Rabbit`（兔子）、`Fish`（鱼）和 `Hawk`（老鹰）三个类。它们都有共同的属性（`name`、`age`、`alive`）和共同的行为（`eat()`、`sleep()`、`move(speed)`），同时又各有专属能力（`run()`、`swim()`、`fly()`）。如果把公共代码在三个类里复制三遍，后期修改一处逻辑就要同步改三份——违反了软件工程的 **DRY（Don't Repeat Yourself）** 原则。

使用 **`extends` 关键字**可以让子类继承父类，而 **`super` 关键字**则充当子类通往父类的桥梁，有两种核心用法：

1. **在子类 `constructor` 中作为函数调用 `super(name, age)`**：把公共参数交给父类构造函数完成基础初始化，并创建当前子类的 `this` 实例；
2. **在子类普通方法中作为对象使用 `super.move(speed)`**：主动调用父类上定义的方法，实现“先执行子类专属逻辑，再复用父类通用逻辑”。

### 3.1 `extends` 背后的双层原型链图解

当你写下 `class Rabbit extends Animal` 并执行 `const rabbit = new Rabbit("rabbit", 1, 25)` 时，JavaScript 引擎自动帮你串好了**两条原型链**（实例方法查找链 + 静态成员继承链）：

```mermaid
flowchart BT
    RInst["rabbit 实例：name, age, alive, runSpeed"] -->|"[[Prototype]]"| RProto["Rabbit.prototype：constructor, run()"]
    RProto -->|"[[Prototype]]"| AProto["Animal.prototype：constructor, eat(), sleep(), move()"]
    AProto -->|"[[Prototype]]"| OProto["Object.prototype：toString(), hasOwnProperty()"]
    OProto -->|"[[Prototype]]"| NullNode["null（原型链终点）"]

    RClass["Rabbit 类（构造函数）"] -->|"静态继承 [[Prototype]]"| AClass["Animal 类（构造函数）"]
    AClass -->|"[[Prototype]]"| FProto["Function.prototype：call(), apply(), bind()"]
```

当你调用 `rabbit.eat()` 时，引擎先查 `rabbit` 自身 → 没找到 → 查 `Rabbit.prototype` → 没找到 → 查 `Animal.prototype` → **命中 `eat()` 并执行**！如果一路查到 `null` 还没找到，属性读取返回 `undefined`，方法调用抛出 `TypeError`。

### 3.2 `Animal` 与 `Rabbit` / `Fish` / `Hawk` 完整代码实测

```javascript
// 父类 Animal：封装所有动物共有的属性与通用动作
class Animal {
    constructor(name, age) {
        this.name = name;              // 公共属性：名称
        this.age = age;                // 公共属性：年龄
        this.alive = true;             // 默认存活状态
    }

    eat() {
        console.log(`This ${this.name} is eating`);
    }

    sleep() {
        console.log(`This ${this.name} is sleeping`);
    }

    // 通用移动方法，供各子类通过 super.move() 复用
    move(speed) {
        console.log(`The ${this.name} moves at a speed of ${speed}mph`);
    }
}

// 子类 1：Rabbit 继承 Animal，扩展奔跑速度与 run()
class Rabbit extends Animal {
    constructor(name, age, runSpeed) {
        super(name, age);              // 必须先调用 super() 初始化父类属性
        this.runSpeed = runSpeed;      // 再挂载子类特有属性
    }

    run() {
        console.log(`This ${this.name} can run`);
        super.move(this.runSpeed);     // 复用父类的 move() 方法
    }
}

// 子类 2：Fish 继承 Animal，扩展游泳速度与 swim()
class Fish extends Animal {
    constructor(name, age, swimSpeed) {
        super(name, age);
        this.swimSpeed = swimSpeed;
    }

    swim() {
        console.log(`This ${this.name} can swim`);
        super.move(this.swimSpeed);
    }
}

// 子类 3：Hawk 继承 Animal，扩展飞行速度与 fly()
class Hawk extends Animal {
    constructor(name, age, flySpeed) {
        super(name, age);
        this.flySpeed = flySpeed;
    }

    fly() {
        console.log(`This ${this.name} can fly`);
        super.move(this.flySpeed);
    }
}

// 实例化各子类并测试继承方法与原型链关系
const rabbit = new Rabbit("rabbit", 1, 25);
const fish = new Fish("fish", 2, 12);
const hawk = new Hawk("hawk", 3, 50);

rabbit.eat();                          // 沿着原型链在 Animal.prototype 上找到
rabbit.run();                          // 先执行子类逻辑，再触发 super.move()
fish.swim();
hawk.fly();

console.log("rabbit instanceof Rabbit:", rabbit instanceof Rabbit);
console.log("rabbit instanceof Animal:", rabbit instanceof Animal);
console.log("原型链校验:", Object.getPrototypeOf(Object.getPrototypeOf(rabbit)) === Animal.prototype);
```

Node.js 运行结果如下：

```text
This rabbit is eating
This rabbit can run
The rabbit moves at a speed of 25mph
This fish can swim
The fish moves at a speed of 12mph
This hawk can fly
The hawk moves at a speed of 50mph
rabbit instanceof Rabbit: true
rabbit instanceof Animal: true
原型链校验: true
```

> [!WARNING]
> **常见坑点：在子类 `constructor` 中早于 `super()` 访问 `this`**
> 在 ES6 继承模型中，子类实例的 `this` 对象是由**父类构造器**先分配出来的。只要子类显式写了 `constructor`，就必须在访问 `this` 之前先调用 `super(...)`，否则会立即抛出 `ReferenceError: Must call super constructor in derived class before accessing 'this' or returning from derived constructor`。如果子类不需要新增构造参数，直接省略 `constructor` 即可，JS 会自动生成默认的 `constructor(...args) { super(...args); }`。

下面的错误对照代码直观展示了这一异常（在本地测试时需用 `try...catch` 包裹）：

```javascript
class BrokenChild extends Animal {
    constructor(name, age) {
        this.extra = true;             // 错误！此时 this 尚未由 super() 初始化
        super(name, age);
    }
}
// 执行 new BrokenChild("bug", 1) 会立即抛出 ReferenceError
```

---

## 四、Getter 与 Setter：属性读写背后的隐形拦截器

对应原视频 `05:48:14 Getters & Setters 📐`。

如果外部代码直接执行 `rect.width = -100` 或者 `person.firstName = 420`，普通属性赋值不会有任何阻拦，导致对象内部存入毫无意义的非法脏数据。如何既保留外部“像读写普通属性一样直观”（`rect.width = 6`、`console.log(rect.area)`）的体验，又能在赋值和读取的瞬间自动做类型校验与格式化计算？

这就是 **Getter（`get`）** 与 **Setter（`set`）** 的价值所在：
- **`set propName(newValue)`**：拦截属性**写入**，负责校验合法性，合法时存入内部私有约定字段（如 `this._width`）；
- **`get propName()`**：拦截属性**读取**，负责返回格式化后的结果，或者把多个底层字段动态组合成新的**计算属性**（如 `area`、`fullName`）。

```text
  外部写操作: rect.width = 6                外部读操作: rect.area
        |                                         |
        v                                         v
  +-----------------------------+         +-------------------------------+
  | 触发 set width(6) 拦截函数   |         | 触发 get area() 拦截函数       |
  | 校验: typeof === "number"   |         | 实时读取 this._width * _height |
  |       && newWidth > 0 ?     |         | 格式化拼接单位 "cm^2"          |
  +-------------+---------------+         +---------------+---------------+
                | 通过                                    |
                v                                         v
      写入内部字段 this._width = 6               返回字符串 "24.0cm^2"
```

### 4.1 `Rectangle` 与 `Person` 双示例及属性描述符透视

```javascript
// 示例 1：Rectangle —— 数值合法性校验 + 动态计算属性 area
class Rectangle {
    constructor(width, height) {
        // 注意：这里赋值的是 this.width 和 this.height，会立刻走一遍下方 Setter 的校验！
        this.width = width;
        this.height = height;
    }

    // Setter：写入 rect.width 时自动执行校验
    set width(newWidth) {
        if (typeof newWidth === "number" && newWidth > 0) {
            this._width = newWidth;    // 下划线 _width 约定表示内部存储字段
        } else {
            console.error("Width must be a positive number");
        }
    }

    set height(newHeight) {
        if (typeof newHeight === "number" && newHeight > 0) {
            this._height = newHeight;
        } else {
            console.error("Height must be a positive number");
        }
    }

    // Getter：读取 rect.width 时自动格式化输出
    get width() {
        return `${this._width.toFixed(1)}cm`;
    }

    get height() {
        return `${this._height.toFixed(1)}cm`;
    }

    // 只读计算属性：无需预先存储 area，每次读取实时基于 _width 与 _height 计算
    get area() {
        return `${(this._width * this._height).toFixed(1)}cm^2`;
    }
}

const rect = new Rectangle(3, 4);
console.log("width:", rect.width, "| height:", rect.height, "| area:", rect.area);

rect.width = -5;                       // 非法负数被 Setter 拦截，_width 保持为 3
rect.width = 6;                        // 合法正数更新 _width 为 6
console.log("更新后 area:", rect.area);

// 透视原型上的属性描述符：确认 width 背后挂着两个函数（get 与 set）
const desc = Object.getOwnPropertyDescriptor(Rectangle.prototype, "width");
console.log("width 描述符类型:", typeof desc.get, typeof desc.set);

// 示例 2：Person —— 字符串非空校验 + 计算属性 fullName
class Person {
    constructor(firstName, lastName, age) {
        this.firstName = firstName;
        this.lastName = lastName;
        this.age = age;
    }

    set firstName(newFirstName) {
        if (typeof newFirstName === "string" && newFirstName.length > 0) {
            this._firstName = newFirstName;
        } else {
            console.error("First name must be a non-empty string");
        }
    }

    set lastName(newLastName) {
        if (typeof newLastName === "string" && newLastName.length > 0) {
            this._lastName = newLastName;
        } else {
            console.error("Last name must be a non-empty string");
        }
    }

    set age(newAge) {
        if (typeof newAge === "number" && newAge >= 0) {
            this._age = newAge;
        } else {
            console.error("Age must be a non-negative number");
        }
    }

    get firstName() { return this._firstName; }
    get lastName() { return this._lastName; }
    get age() { return this._age; }
    get fullName() { return `${this._firstName} ${this._lastName}`; }
}

const p = new Person("Spongebob", "Squarepants", 30);
console.log(p.firstName, "|", p.lastName, "|", p.fullName, "|", p.age);
p.age = -5;                            // 非法年龄被拦截
```

Node.js 运行结果如下：

```text
width: 3.0cm | height: 4.0cm | area: 12.0cm^2
Width must be a positive number
更新后 area: 24.0cm^2
width 描述符类型: function function
Spongebob | Squarepants | Spongebob Squarepants | 30
Age must be a non-negative number
```

> 补充说明：代码中 `_width` 的单下划线只是一种历史命名约定（外部其实仍能硬改 `rect._width`）。在现代 ES2022+ 项目中，若需要语言级强制私有封装，可以使用带 `#` 前缀的真正私有字段（如 `#width;`），外部直接读取会直接触发语法错误。

> [!WARNING]
> **常见坑点：在 Getter / Setter 内部读写同名属性导致无限递归爆栈**
> 新手写 Setter 时如果把 `this._width = newWidth` 错写成 `this.width = newWidth`，给 `this.width` 赋值会再次触发 `set width()` 自身，瞬间形成死循环并抛出 **`RangeError: Maximum call stack size exceeded`**（调用栈溢出）。务必使用不同名称的底层字段（如 `this._width` 或 ES2022 私有字段 `this.#width`）存放实际数值！

### 4.2 逆向实战：用 `Object.defineProperty` 安装属性级读写监控 Hook

在浏览器 JavaScript 逆向与前端安全分析中，常会遇到这样一个场景：页面发出的请求里突然多了一个字段（如某个 `authToken` 或 `document.cookie` 中的签名项），但压缩后的全站 JS 有好几万行，很难一眼看出是哪一行代码在什么时候写入的。

此时，**`Object.defineProperty()` 动态安装 Getter / Setter** 就是最直接的定位手段——因为它在底层跟 ES6 类的 `get` / `set` 完全等价。下面这段安全无害的本地教学代码，演示如何对 `appConfig.authToken` 安装无侵入读写监控 Hook：

```javascript
// 本地教学模拟：假设某应用把运行期凭证保存在配置对象中
const appConfig = {
    authToken: "INIT_TOKEN"
};

// 在控制台或调试脚本中安装属性级 Hook（不破坏原有读写语义）
(function installTokenHook(targetObj, propName) {
    let internalValue = targetObj[propName]; // 用局部变量暂存真实值，避免递归爆栈

    Object.defineProperty(targetObj, propName, {
        configurable: true,                  // 允许后续调试卸载或重新定义
        enumerable: true,                    // 保持属性可枚举，不影响 Object.keys()
        get() {
            console.log(`[Property Hook] 检测到读取 ${propName} -> "${internalValue}"`);
            return internalValue;
        },
        set(newVal) {
            console.log(`[Property Hook] 检测到写入 ${propName}: "${internalValue}" => "${newVal}"`);
            // 在真实浏览器 DevTools 调试时，可在此处按条件加上 debugger; 自动断下
            internalValue = newVal;
        }
    });
})(appConfig, "authToken");

// 模拟后续业务代码对该属性进行写入与读取
appConfig.authToken = "SIGNED_DEMO_9981";
const currentToken = appConfig.authToken;
console.log("业务代码读到的 Token:", currentToken);
```

Node.js 运行输出如下：

```text
[Property Hook] 检测到写入 authToken: "INIT_TOKEN" => "SIGNED_DEMO_9981"
[Property Hook] 检测到读取 authToken -> "SIGNED_DEMO_9981"
业务代码读到的 Token: SIGNED_DEMO_9981
```

> [!TIP]
> **逆向视角衔接：属性级 Hook 与反调试“陷阱 Getter”的双面性**
> 1. **调试追参**：在 Chrome DevTools Console 中给 `document.cookie` 或某配置对象装上 `Object.defineProperty` 拦截器并在 `set()` 内加入条件 `debugger;`，即可在目标值被写入的精确瞬间断下，直接从 Call Stack（调用栈）定位生成逻辑。
> 2. **识别陷阱属性**：反之，部分网站的反调试脚本也会用 `Object.defineProperty` 给对象挂载“陷阱 Getter”（控制台展开对象触发 `get()` 时感知调试器已开启）。养成先用 `Object.getOwnPropertyDescriptor(obj, "prop")` 检查属性究竟是普通数据属性（`value`）还是访问器属性（`get`/`set`）以及是否 `configurable: false` 的习惯，能帮你避开大量分析暗坑。

---

## 课后动手小练习

请先独立在本地用 `node` 完成编码并验证运行结果，再展开参考答案进行对照。

### 练习 1：综合运用 `static`、继承与 `super` 实现分级日志器

请编写两个类：
1. 父类 `BaseLogger`：
   - 包含静态计数器 `static totalLogs = 0`；
   - 构造器接收 `prefix`（如 `"INFO"`）；
   - 实例方法 `format(message)`：每次调用让 `BaseLogger.totalLogs` 自增 1，并返回 `"[前缀] 消息"`。
2. 子类 `JsonLogger extends BaseLogger`：
   - 构造器接收 `prefix` 和 `service`（如 `"auth-api"`），正确使用 `super(prefix)`；
   - 重写 `format(message)`：先调用 `super.format(message)` 获取基础文本（同时自动完成计数），再返回包含 `service` 和 `text` 字段的 `JSON.stringify(...)` 字符串。

<details>
<summary>点击查看参考答案与解析</summary>

```javascript
class BaseLogger {
    static totalLogs = 0;

    constructor(prefix) {
        this.prefix = prefix;
    }

    format(message) {
        BaseLogger.totalLogs++;        // 统计全类及所有子类产生的日志总数
        return `[${this.prefix}] ${message}`;
    }
}

class JsonLogger extends BaseLogger {
    constructor(prefix, service) {
        super(prefix);                 // 必须先调用 super() 初始化父类
        this.service = service;
    }

    format(message) {
        // 复用父类 format()，避免重复写拼接与计数逻辑
        const baseText = super.format(message);
        return JSON.stringify({ service: this.service, text: baseText });
    }
}

const jlog = new JsonLogger("INFO", "auth-api");
console.log(jlog.format("login ok"));
console.log("totalLogs:", BaseLogger.totalLogs);
```

**实测输出**：

```text
{"service":"auth-api","text":"[INFO] login ok"}
totalLogs: 1
```

</details>

---

### 练习 2：使用 Getter 与 Setter 保护账户余额

请实现一个 `BankAccount` 类：
1. 构造器接收 `initialBalance`，并通过 Setter 完成初始校验；
2. `set balance(val)`：仅允许传入非负数字（`typeof val === "number" && !Number.isNaN(val) && val >= 0`），否则抛出 `RangeError("余额必须为非负数字")`；
3. `get balance()`：返回原始数字余额；
4. 只读计算属性 `get formattedBalance()`：返回保留两位小数的美元格式字符串（例如 `"$250.50"`）。

<details>
<summary>点击查看参考答案与解析</summary>

```javascript
class BankAccount {
    constructor(initialBalance) {
        this._balance = 0;             // 先初始化默认内部字段
        this.balance = initialBalance; // 复用 Setter 完成初始余额合法性校验
    }

    get balance() {
        return this._balance;
    }

    set balance(val) {
        // 同时拦截非数字、NaN 与负数
        if (typeof val !== "number" || Number.isNaN(val) || val < 0) {
            throw new RangeError("余额必须为非负数字");
        }
        this._balance = val;
    }

    get formattedBalance() {
        return `$${this._balance.toFixed(2)}`;
    }
}

const acc = new BankAccount(100);
acc.balance = 250.5;
console.log("formattedBalance:", acc.formattedBalance); // $250.50

try {
    acc.balance = -10;
} catch (err) {
    console.log("非法余额拦截:", err.message);            // 余额必须为非负数字
}
```

</details>

---

### 练习 3：逆向基本功——为 `runtimeEnv.signKey` 安装 `Object.defineProperty` 读写监控

假设本地存在如下环境配置对象：

```javascript
const runtimeEnv = {
    signKey: "DEFAULT_KEY"
};
```

请编写一个辅助函数 `watchProperty(obj, prop)`，使用 `Object.defineProperty` 为 `runtimeEnv.signKey` 安装监控：
- 读取时打印 `[READ] signKey => <当前值>`；
- 写入时打印 `[WRITE] signKey: <旧值> -> <新值>`；
- 当写入的新值中包含字符串 `"SECRET"` 时，额外打印一条 `[ALERT] 检测到敏感密钥写入！` 提示（模拟浏览器中的条件断点触发逻辑）。

<details>
<summary>点击查看参考答案与解析</summary>

```javascript
const runtimeEnv = {
    signKey: "DEFAULT_KEY"
};

function watchProperty(obj, prop) {
    // 使用函数作用域内的闭包变量保存当前真实值，避免触发无限递归
    let currentValue = obj[prop];

    Object.defineProperty(obj, prop, {
        configurable: true,
        enumerable: true,
        get() {
            console.log(`[READ] ${prop} => ${currentValue}`);
            return currentValue;
        },
        set(newValue) {
            console.log(`[WRITE] ${prop}: ${currentValue} -> ${newValue}`);
            if (typeof newValue === "string" && newValue.includes("SECRET")) {
                console.log("[ALERT] 检测到敏感密钥写入！");
            }
            currentValue = newValue;
        }
    });
}

// 安装监控并测试
watchProperty(runtimeEnv, "signKey");
runtimeEnv.signKey = "PUBLIC_TEMP_1";
runtimeEnv.signKey = "APP_SECRET_2026";
console.log("最终值:", runtimeEnv.signKey);
```

**实测输出**：

```text
[WRITE] signKey: DEFAULT_KEY -> PUBLIC_TEMP_1
[WRITE] signKey: PUBLIC_TEMP_1 -> APP_SECRET_2026
[ALERT] 检测到敏感密钥写入！
[READ] signKey => APP_SECRET_2026
最终值: APP_SECRET_2026
```

> 思考延伸：这里用来悄悄保存 `currentValue`、让 `get()` 和 `set()` 长期访问的局部变量机制，正是我们在第 12 课即将深入学习的 **闭包（Closures）**！

</details>

<!-- NEXT_STEP_NAV_START -->
---

> ⬅️ 上一课：[JavaScript 对象、this 绑定与构造函数](./09-objects-this-and-constructors.md) ｜ 📖 [本课目录](./README.md) ｜ ➡️ 下一课：[解构赋值、嵌套对象、对象数组排序与 Date](./11-destructuring-nested-objects-and-sorting.md)
