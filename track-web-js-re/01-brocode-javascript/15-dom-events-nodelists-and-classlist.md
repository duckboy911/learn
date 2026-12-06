# 第 15 课：鼠标/键盘事件、NodeList、classList 与交互实战（Mouse/Key Events, NodeLists, classList & Interactive Projects）

> 📍 **当前位置**：[首页](../../README.md) › [🧭 通关向导](../../LEARNING-PATH.md) › [补充支线](../README.md) › [W.1 JavaScript 核心基础（语法 / DOM / 异步）](./README.md) › 第 15 / 16 课

> | 项目 | 内容 |
> | :--- | :--- |
> | **所属阶段** | [补充支线：Web / JavaScript 逆向方向](../README.md) |
> | **所属课程** | [W.1 JavaScript 核心基础（语法 / DOM / 异步）— Bro Code JS](./README.md)（第 15 / 16 课） |
> | **原视频 / 课程直达链接** | [YouTube 原视频直达（从 09:03:03 开始）](https://www.youtube.com/watch?v=lfmg-EJ8gm4&t=32583s) |
> | **时长 / 章节范围** | `09:03:03–10:34:03`（约 1 小时 31 分钟，涵盖鼠标事件、键盘事件、隐藏/显示元素、NodeList、classList、剪刀石头布与图片轮播器实战） |
> | **前置知识** | 第 1–14 课基础内容（重点：第 7 课回调函数与 `forEach`、第 8 课箭头函数、第 12 课闭包与定时器、第 14 课 DOM 树与元素选择器） |
> | **资料溯源与严谨度标注** | 基于本集原视频元数据、精确章节时间戳与 W3C DOM / UI Events 公开技术规范编写，原样本逐帧细节与演示画面请对照原视频；文中 HTML/CSS/JS 示例均采用零外网依赖的本地等价可复现实验编写并验证语法逻辑，浏览器控制台观测示例仅用于本地授权页面的调试与原理学习。 |

**本课涵盖的 Bro Code JavaScript 原视频精确时间戳小节列表**：
- `09:03:03` — `Mouse events 🖱`（鼠标事件：`click`、`mouseover`、`mouseout` 与 `event.target`）
- `09:13:33` — `Key events ⌨`（键盘事件：`keydown`、`keyup`、`event.key` 与方向键位移控制）
- `09:24:49` — `Hide/show HTML 🖼`（隐藏与显示元素：`style.display` 与 `style.visibility` 对比）
- `09:30:00` — `NodeLists 📃`（静态节点集合 `querySelectorAll`、遍历、增删元素后的快照特性）
- `09:43:21` — `classList 🧾`（`add` / `remove` / `toggle` / `replace` / `contains` 与批量样式控制）
- `09:59:20` — `⭐ Rock Paper Scissors 👊`（剪刀石头布综合交互实战）
- `10:18:14` — `⭐ Image Slider 🖼️`（自动播放与手动切换图片轮播器实战）

---

## 本节学习目标

学完本课并亲手在浏览器中复现全部示例后，你应当能够独立做到以下 4 点：

1. **掌握浏览器事件驱动机制**：熟练使用 `addEventListener()` 绑定鼠标事件（`click`、`mouseover`、`mouseout`）与键盘事件（`keydown`、`keyup`），理解事件对象 `event`、事件传播三阶段（捕获 / 目标 / 冒泡）以及 `event.preventDefault()` 的作用。
2. **区分 DOM 显隐与集合语义**：清晰分辨 `style.display = "none"` 与 `style.visibility = "hidden"` 在页面布局回流上的差异；彻底理解静态 `NodeList` 与动态 `HTMLCollection` 的本质区别，避免动态新增元素后事件漏绑的经典 Bug。
3. **用 `classList` 管理界面状态机**：熟练使用 `classList` 的 5 大核心方法将样式表现与 JS 业务逻辑解耦，并独立完成“剪刀石头布”和“图片轮播器”两个完整交互项目。
4. **建立前端逆向的事件与 DOM 追踪直觉**：理解点击/按键事件监听器、DOM 类名切换及 `setInterval` 定时器在现代 Web 应用中的核心地位，学会从事件入口和属性变更反向定位前端核心业务逻辑。

---

## 核心英文术语对照表

| 英文术语 | 中文含义 | 本课核心理解 |
| :--- | :--- | :--- |
| **Event Listener** | 事件监听器 | 通过 `element.addEventListener(type, callback)` 注册的回调函数，等待特定交互或浏览器状态触发 |
| **Event Object (`event`)** | 事件对象 | 浏览器触发事件时自动传入回调的参数，携带触发源 `target`、按键 `key`、坐标 `clientX/Y` 等上下文 |
| **Event Propagation** | 事件传播 | 事件在 DOM 树中按“捕获阶段 → 目标阶段 → 冒泡阶段”传递的完整路径 |
| **Event Bubbling** | 事件冒泡 | 事件从最内层目标元素逐级向上传播到 `document` / `window` 的默认行为，也是事件委托的基础 |
| **MouseEvent** | 鼠标事件 | 响应点击、悬停、移出、按下、松开等指针交互的事件家族（如 `click`、`mouseover`、`mouseout`） |
| **KeyboardEvent** | 键盘事件 | 响应物理或虚拟按键动作的事件家族（`keydown`、`keyup`），通过 `event.key` 读取键值 |
| **`event.isTrusted`** | 可信事件标志 | 只读布尔值；真实用户硬件操作触发为 `true`，JS 代码调用 `dispatchEvent()` 合成触发为 `false` |
| **Reflow / Layout** | 回流 / 重排 | 浏览器因元素尺寸、位置或 `display: none` 变更而重新计算页面几何布局的开销过程 |
| **`NodeList`** | 节点列表（静态集合） | `document.querySelectorAll()` 返回的类数组快照；DOM 后续增删节点时不会自动同步更新 |
| **`HTMLCollection`** | HTML 元素集合（实时集合） | `getElementsByClassName()` 等返回的实时集合；DOM 节点增删后会立刻动态反映变化 |
| **`DOMTokenList` (`classList`)** | 元素类名集合 | `element.classList` 返回的对象，提供 `add`、`remove`、`toggle`、`replace`、`contains` 等原子操作 |
| **`DOMContentLoaded`** | DOM 解析完成事件 | HTML 文档解析并构建完 DOM 树后立即触发的事件（无需等待图片与外部样式表全部下载完毕） |

---

## 一、鼠标事件与键盘事件：驱动网页交互的事件模型（09:03:03 / 09:13:33）

在第 14 课中，我们学会了如何通过 DOM API 读取和修改静态页面。但真正的 Web 应用（以及你在浏览器逆向中面对的登录框、滑块验证、加密提交按钮、在线游戏）并不是“加载完就静止不动”的文档，而是由**事件驱动（Event-Driven）**的实时程序。

### 1.1 `addEventListener()` 与事件传播生命周期

给 DOM 元素绑定响应逻辑的标准方式是 `addEventListener`：

```javascript
targetElement.addEventListener(eventType, callbackFunction, options);
```

- **`eventType`**：事件名称字符串（注意**不带 `on` 前缀**，写 `"click"` 而不是 `"onclick"`）。
- **`callbackFunction`**：事件发生时由浏览器调用的回调函数，浏览器会自动把包含本次交互细节的 **`event` 对象**作为第一个参数传给它。
- **`options`**（可选）：默认 `false` 表示在**冒泡阶段**触发；传入 `true` 或 `{ capture: true }` 表示在**捕获阶段**拦截；传入 `{ once: true }` 表示仅触发一次后自动卸载。

当用户点击页面深处的一个按钮时，浏览器并不是凭空把事件“空投”给按钮，而是按照 W3C 标准走完完整的三阶段传播流：

```mermaid
flowchart TD
    User["用户物理操作: 点击按钮或按下键盘"] --> Create["浏览器构造 Event 对象: 设置 target 与 isTrusted=true"]
    Create --> Capture["阶段 1 捕获阶段 Capturing: 沿 window -> document -> body -> 父容器 向下传播，逐级按注册顺序执行匹配的 capture: true 回调"]
    Capture --> Target["阶段 2 目标阶段 Target: 抵达实际触发元素 event.target，按注册顺序执行目标元素上的匹配回调"]
    Target --> Bubble["阶段 3 冒泡阶段 Bubbling: 沿 父容器 -> body -> document -> window 向上传播，逐级按注册顺序执行匹配的默认冒泡回调 (capture: false)"]
    Capture -.->|"各阶段实时生效"| Effect["任一阶段回调均可产生副作用: 修改 DOM / 切换 classList / 发起网络请求 / 调用 stopPropagation 阻断后续传播"]
    Target -.->|"各阶段实时生效"| Effect
    Bubble -.->|"各阶段实时生效"| Effect
```

### 1.2 鼠标事件实战：`click`、`mouseover` 与 `mouseout`（09:03:03）

Bro Code 原课用一个小方块（`#myBox`）配合一个按钮（`#myButton`）演示了 3 个最高频的鼠标事件：
- **`click`**：鼠标左键在元素上完成一次完整的“按下 + 松开”；
- **`mouseover`**：鼠标指针移入目标元素（或其子元素）边界；
- **`mouseout`**：鼠标指针移出目标元素边界。

同时展示了把事件绑定在**另一个控制按钮**上，点击按钮去改变 `#myBox` 状态（解耦触发源 `event.target` 与受控元素）。

将下面完整的单文件代码保存为 `mouse_events.html`，用任意现代浏览器双击打开并按 `F12` 打开控制台（Console）观察输出：

```html
<!DOCTYPE html>
<html lang="zh-CN">
<head>
  <meta charset="UTF-8" />
  <title>第 15 课 - 鼠标事件演示</title>
  <style>
    body { font-family: sans-serif; padding: 24px; }
    #myBox {
      background-color: lightgreen;
      width: 260px;
      height: 180px;
      font-size: 2rem;
      font-weight: bold;
      display: flex;
      align-items: center;
      justify-content: center;
      text-align: center;
      border-radius: 12px;
      cursor: pointer;
      user-select: none; /* 防止连续快速点击时误选中文字 */
      transition: background-color 0.2s ease;
    }
    #myButton {
      margin-top: 16px;
      padding: 10px 20px;
      font-size: 1.2rem;
      cursor: pointer;
    }
  </style>
</head>
<body>
  <div id="myBox">点我试试 😊</div>
  <button id="myButton">或者点这个按钮</button>

  <script>
    // 1. 获取页面中的目标 DOM 元素
    const myBox = document.getElementById("myBox");
    const myButton = document.getElementById("myButton");

    // 2. 为 myBox 绑定 click（点击）事件，使用 event.target 指向当前被点元素
    myBox.addEventListener("click", (event) => {
      event.target.style.backgroundColor = "tomato";
      event.target.textContent = "哎呀！被点了 🤕";
      // 在控制台输出事件关键元数据，便于学习 Event 对象结构
      console.log("[click]", {
        targetId: event.target.id,
        coords: `(${event.clientX}, ${event.clientY})`,
        isTrusted: event.isTrusted,
      });
    });

    // 3. 鼠标悬停进入（mouseover）时切换提示与颜色
    myBox.addEventListener("mouseover", (event) => {
      event.target.style.backgroundColor = "gold";
      event.target.textContent = "别点我 😮";
    });

    // 4. 鼠标移出（mouseout）时恢复初始外观
    myBox.addEventListener("mouseout", (event) => {
      event.target.style.backgroundColor = "lightgreen";
      event.target.textContent = "点我试试 😊";
    });

    // 5. 按钮事件去控制另一个元素（myBox），展示“事件源”与“修改目标”分离
    myButton.addEventListener("click", (event) => {
      myBox.style.backgroundColor = "skyblue";
      myBox.textContent = "由按钮远程触发 🎯";
      console.log("[button click] 触发源:", event.target.id, "是否真实点击:", event.isTrusted);
    });
  </script>
</body>
</html>
```

在浏览器中依次点击绿框、再点击按钮，在 DevTools Console 中将看到类似如下输出：

```text
[click] {targetId: 'myBox', coords: '(142, 118)', isTrusted: true}
[button click] 触发源: myButton 是否真实点击: true
```

### 1.3 键盘事件实战：`keydown`、`keyup` 与方向键移动盒子（09:13:33）

原课第二部分（`09:13:33`）演示了如何监听全局键盘输入：
- **`keydown`**：按下任意键时立即触发（按住不放会持续重复触发）；
- **`keyup`**：松开按键时触发一次；
- **`event.key`**：返回规范化的键值字符串，例如 `"ArrowUp"`、`"ArrowDown"`、`"ArrowLeft"`、`"ArrowRight"`、`"Enter"`、`"Escape"` 或 `"a"`。

下面是原课方向键移动方块实验的完整复现版本（增加边界防越界与 `event.preventDefault()` 阻止方向键滚动整个网页）：

```html
<!DOCTYPE html>
<html lang="zh-CN">
<head>
  <meta charset="UTF-8" />
  <title>第 15 课 - 键盘事件移动方块</title>
  <style>
    body { margin: 0; font-family: sans-serif; }
    #hint { padding: 12px 16px; color: #333; }
    #playerBox {
      background-color: lightblue;
      width: 120px;
      height: 120px;
      font-size: 4rem;
      display: flex;
      justify-content: center;
      align-items: center;
      border-radius: 14px;
      /* 必须设置为 relative / absolute 定位，top 与 left 坐标才会生效 */
      position: relative;
      top: 0px;
      left: 0px;
      user-select: none;
    }
  </style>
</head>
<body>
  <div id="hint">请按键盘方向键（↑ ↓ ← →）移动下方表情方块：</div>
  <div id="playerBox">😀</div>

  <script>
    const playerBox = document.getElementById("playerBox");
    const moveAmount = 15; // 每次按键移动的像素步长
    let x = 0;             // 当前水平偏移（left）
    let y = 0;             // 当前垂直偏移（top）

    // 1. 按下任意键时改变外观，并检测是否为方向键
    document.addEventListener("keydown", (event) => {
      playerBox.textContent = "😮";
      playerBox.style.backgroundColor = "tomato";

      // 仅对方向键执行位移计算
      if (event.key.startsWith("Arrow")) {
        // 阻止浏览器默认行为（防止按下方向键时页面滚动条跟着滚动）
        event.preventDefault();

        switch (event.key) {
          case "ArrowUp":
            y = Math.max(0, y - moveAmount); // 限制不能移出顶部边界
            break;
          case "ArrowDown":
            y += moveAmount;
            break;
          case "ArrowLeft":
            x = Math.max(0, x - moveAmount); // 限制不能移出左侧边界
            break;
          case "ArrowRight":
            x += moveAmount;
            break;
        }

        // 将计算好的坐标以像素字符串写回元素行内样式
        playerBox.style.top = `${y}px`;
        playerBox.style.left = `${x}px`;
        console.log(`[keydown] key=${event.key} -> 坐标 (${x}px, ${y}px)`);
      }
    });

    // 2. 松开按键后恢复平静表情与初始背景色
    document.addEventListener("keyup", () => {
      playerBox.textContent = "😀";
      playerBox.style.backgroundColor = "lightblue";
    });
  </script>
</body>
</html>
```

按下 2 次 `→` 和 1 次 `↓` 后，Console 输出：

```text
[keydown] key=ArrowRight -> 坐标 (15px, 0px)
[keydown] key=ArrowRight -> 坐标 (30px, 0px)
[keydown] key=ArrowDown -> 坐标 (30px, 15px)
```

> [!TIP]
> **逆向视角衔接 1：从事件监听直击加密/提交入口，与 `event.isTrusted` 行为风控原理**
> 在分析陌生前端页面（例如“点击登录按钮时密码是在哪里被加密的？”）时，**事件监听器就是最快的切入点**：
> 1. 在 Chrome DevTools 的 **Elements** 面板选中按钮后，右侧 **Event Listeners** 标签页会直接列出绑定在该按钮（及其祖先冒泡链）上的所有 `click` / `submit` 回调源码位置；或者在 Console 中执行 Chrome 内置辅助命令 `getEventListeners($0)` 直接查看当前选中节点的所有监听器。
> 2. 在 **Sources** 面板右侧勾选 **Event Listener Breakpoints → Mouse → `click`**（或 `Keyboard → keydown`），点击按钮的瞬间调试器会自动暂停在第一行 JS 事件处理函数里，彻底省去在数万行打包代码里盲找入口的时间。
> 3. 你刚才在控制台看到的 `event.isTrusted` 属性，正是现代 Web 反自动化与安全风控体系的常见检测点之一：当脚本在控制台调用 `myButton.click()` 或 `myButton.dispatchEvent(new MouseEvent("click"))` 模拟点击时，浏览器内核会强制把 `event.isTrusted` 设为 `false`（且该属性不可伪造改写），服务端/前端风控脚本常通过采集鼠标轨迹与 `isTrusted` 来识别异常自动化流量。

在亲手编写鼠标与键盘交互代码时，初学者最容易在回调传递、焦点目标与重复绑定这 3 个细节上踩坑，请务必对照下方清单提前排查：

> [!WARNING]
> **常见坑点：事件监听的 3 大高频错误**
> 1. **把回调写成了立即调用**：写成 `btn.addEventListener("click", handleClick())` 会在页面刚加载时立刻执行一次 `handleClick`，并把它的返回值（通常是 `undefined`）注册为监听器，导致真正点击按钮时毫无反应！正确写法是只传函数引用 `handleClick` 或用箭头函数包裹 `() => handleClick(arg)`。
> 2. **把键盘事件错绑在不可聚焦的 `<div>` 上**：默认情况下普通 `<div>` 无法获得键盘焦点（除非设置 `tabindex="0"`），把 `keydown` 绑在 `<div>` 上按键会完全不触发。全局快捷键和游戏控制应绑定在 `document` 或 `window` 上。
> 3. **在循环或每次点击内重复调用 `addEventListener`**：如果把 `addEventListener` 错写在另一个事件回调里，点一次就会多叠加一个匿名监听器，很快变成点一次触发 5 次、10 次的灾难。

---

## 二、元素的隐藏与显示：`display` 与 `visibility` 的本质区别（09:24:49）

原课 `09:24:49`（Hide/show HTML）看似只讲了一个简单的“点按钮隐藏/显示图片”功能，但专门对比了两个极易混淆的 CSS 属性：**`style.display`** 与 **`style.visibility`**。在实际开发和前端逆向分析中，分清二者的底层差异非常关键：

| 对比维度 | `element.style.display = "none"` | `element.style.visibility = "hidden"` | `element.style.opacity = "0"`（补充） |
| :--- | :--- | :--- | :--- |
| **视觉上是否可见** | 不可见 | 不可见 | 不可见（完全透明） |
| **是否仍占据页面空间** | **不占据**（从渲染树移除，下方元素会顶上来） | **仍占据原尺寸空间**（原地留下一片空白占位） | **仍占据原尺寸空间** |
| **切换时是否触发回流（Reflow）** | **是**（整个周边布局重新计算，按钮可能上下跳动） | **否**（仅触发重绘 Repaint，布局纹丝不动） | **否**（仅合成层透明度变化） |
| **是否响应鼠标点击事件** | 不响应 | 不响应 | **仍可响应点击**（除非加 `pointer-events: none`） |
| **在 DOM 树中是否还存在** | **依然存在**（可通过 `querySelector` 查到） | **依然存在** | **依然存在** |

下面是一份对比演示的完整可运行代码（使用内置 CSS 渐变卡片替代外部图片，确保零外网依赖直接运行）：

```html
<!DOCTYPE html>
<html lang="zh-CN">
<head>
  <meta charset="UTF-8" />
  <title>第 15 课 - Hide / Show 对比</title>
  <style>
    body { font-family: sans-serif; padding: 24px; }
    #previewCard {
      width: 280px;
      height: 150px;
      background: linear-gradient(135deg, #2563eb, #38bdf8);
      color: #fff;
      font-size: 1.5rem;
      font-weight: bold;
      display: flex;
      align-items: center;
      justify-content: center;
      border-radius: 12px;
      margin-bottom: 14px;
    }
    button { padding: 8px 16px; font-size: 1rem; margin-right: 10px; cursor: pointer; }
  </style>
</head>
<body>
  <div id="previewCard">🚗 演示卡片（观察下方按钮是否跳动）</div>
  <button id="toggleVisibilityBtn">用 visibility 隐藏（占位不跳动）</button>
  <button id="toggleDisplayBtn">用 display 隐藏（收回空间会跳动）</button>

  <script>
    const card = document.getElementById("previewCard");
    const visBtn = document.getElementById("toggleVisibilityBtn");
    const dispBtn = document.getElementById("toggleDisplayBtn");

    // 统一根据当前显隐状态同步刷新两个按钮文案，避免交替点击时文案与真实状态不同步
    function syncButtons() {
      visBtn.textContent =
        card.style.visibility === "hidden"
          ? "用 visibility 显示"
          : "用 visibility 隐藏（占位不跳动）";
      dispBtn.textContent =
        card.style.display === "none"
          ? "用 display 显示"
          : "用 display 隐藏（收回空间会跳动）";
    }

    // 方式 1：Bro Code 原课推荐用于防按钮跳动的 visibility 切换
    visBtn.addEventListener("click", () => {
      card.style.display = "flex"; // 先确保 display 处于显示状态
      card.style.visibility =
        card.style.visibility === "hidden" ? "visible" : "hidden";
      syncButtons();
    });

    // 方式 2：display: none 切换（下方按钮会立刻上移填补空缺）
    dispBtn.addEventListener("click", () => {
      card.style.visibility = "visible"; // 先确保 visibility 处于可见状态
      card.style.display =
        card.style.display === "none" ? "flex" : "none";
      syncButtons();
    });
  </script>
</body>
</html>
```

> 请注意：**无论是 `display: none` 还是 `visibility: hidden`，隐藏元素的内容依然完完整整留在浏览器的 DOM 树中**。在安全审计中，如果某个后台管理按钮或敏感提示信息仅靠前端设置 `display: none` 隐藏而不做后端权限校验，任何人打开 DevTools 都能直接看到并还原它。

---

## 三、静态集合 `NodeList` 与样式管家 `classList`（09:30:00 / 09:43:21）

当页面上有 4 个甚至 100 个同类按钮时，一个一个 `getElementById` 显然不可持续。原课在 `09:30:00` 与 `09:43:21` 连续引入了前端工程中最黄金的一对组合：**`NodeList`** 与 **`classList`**。

### 3.1 `NodeList`（静态快照）vs `HTMLCollection`（实时视图）

调用 `document.querySelectorAll(".myButtons")` 会返回一个 **`NodeList`**。它看起来很像数组，支持下标访问（`buttons[0]`）、`.length` 和 `.forEach()`，但**它不是真正的 `Array`**（没有 `.map()`、`.filter()`、`.reduce()`，如需使用必须先 `Array.from(buttons)` 或 `[...buttons]` 转换）。

更重要的是，`querySelectorAll()` 返回的 `NodeList` 是**静态集合（Static Collection）**——它只是查询那一瞬间的**快照**！一旦你后来用 JS 动态 `appendChild()` 往页面里加了一个新按钮，或者 `.remove()` 删掉了一个旧按钮，原先保存的 `buttons` 变量**并不会自动更新**！

下面用一张内存引用图直观对比二者的区别：

```text
假设初始 DOM 中有 3 个 .myButtons：[Btn1, Btn2, Btn3]

const staticList = document.querySelectorAll(".myButtons");     // 静态 NodeList
const liveList   = document.getElementsByClassName("myButtons");// 实时 HTMLCollection

此时执行：document.body.appendChild(Btn4);  // DOM 树新增第 4 个按钮

┌───────────────────────────────────────────────────────────┐
│ 真实 DOM 树（Live DOM）:  [Btn1] -> [Btn2] -> [Btn3] -> [Btn4] │
└───────────────────────────────────────────────────────────┘
              │                                    ▲
              ▼（查询瞬间拍下的静态快照）             │（实时引用 DOM 树）
  staticList (NodeList)                 liveList (HTMLCollection)
  length = 3                            length = 4（自动包含 Btn4！）
  [Btn1, Btn2, Btn3]                    [Btn1, Btn2, Btn3, Btn4]
  ❌ 不包含 Btn4，必须重新 querySelectorAll 才会刷新！
```

下面通过一段完整示例复现原课 `NodeList` 的全部核心操作（批量改样式、批量绑事件、动态添加按钮后重新查询、点击移除元素并观察 `NodeList` 长度变化）：

```html
<!DOCTYPE html>
<html lang="zh-CN">
<head>
  <meta charset="UTF-8" />
  <title>第 15 课 - NodeList 静态集合实验</title>
  <style>
    .myButtons {
      font-size: 1.5rem;
      margin: 8px;
      border: none;
      border-radius: 6px;
      padding: 10px 18px;
      background-color: hsl(205, 100%, 60%);
      color: white;
      cursor: pointer;
    }
  </style>
</head>
<body>
  <button class="myButtons">Button 1</button>
  <button class="myButtons">Button 2</button>
  <button class="myButtons">Button 3</button>
  <button class="myButtons">Button 4</button>

  <script>
    // 1. 首次查询：获取静态 NodeList（此时 length === 4）
    let buttons = document.querySelectorAll(".myButtons");
    console.log("初始 NodeList 长度:", buttons.length);

    // 2. 动态创建并向 DOM 追加第 5 个按钮
    const newButton = document.createElement("button");
    newButton.textContent = "Button 5 (动态新增)";
    newButton.classList.add("myButtons");
    document.body.appendChild(newButton);

    // 3. 验证静态特性：虽然页面上已有 5 个按钮，但旧 buttons 快照长度仍是 4！
    console.log("新增后未重新查询，旧 NodeList 长度:", buttons.length);

    // 4. 必须重新 querySelectorAll 才能把 Button 5 纳入集合
    buttons = document.querySelectorAll(".myButtons");
    console.log("重新查询后，新 NodeList 长度:", buttons.length);

    // 5. 使用 forEach 批量绑定交互：悬停变色、点击自毁并同步刷新 NodeList
    buttons.forEach((button) => {
      button.addEventListener("mouseover", (event) => {
        event.target.style.backgroundColor = "hsl(205, 100%, 40%)";
      });
      button.addEventListener("mouseout", (event) => {
        event.target.style.backgroundColor = "hsl(205, 100%, 60%)";
      });
      button.addEventListener("click", (event) => {
        // 从 DOM 树移除被点击的按钮
        event.target.remove();
        // 注意：若不重新查询，旧 buttons 里仍保留着已脱离 DOM 的幽灵引用
        buttons = document.querySelectorAll(".myButtons");
        console.log(`已移除 ${event.target.textContent}，剩余按钮数:`, buttons.length);
      });
    });
  </script>
</body>
</html>
```

打开页面并点击 `Button 2` 后，Console 输出：

```text
初始 NodeList 长度: 4
新增后未重新查询，旧 NodeList 长度: 4
重新查询后，新 NodeList 长度: 5
已移除 Button 2，剩余按钮数: 4
```

### 3.2 `classList`：用语义化类名接管样式状态（09:43:21）

在前面例子中，我们直接修改 `element.style.backgroundColor = ...`。这种做法在真实项目里很难维护——样式规则散落在 JS 字符串中，每次切换主题或按钮状态都要改七八个行内属性。

更好的工程实践是：**把各种状态的视觉外观全部预先写在 CSS 类里，JS 只负责通过 `element.classList` 给元素“贴标签 / 撕标签”**。

`classList`（类型为 `DOMTokenList`）提供了 5 个极其好用的核心方法：

| 方法签名 | 作用 | 返回值 | 典型使用场景 |
| :--- | :--- | :--- | :--- |
| `el.classList.add("a", "b")` | 添加一个或多个 CSS 类（已存在则自动忽略，不会重复） | `undefined` | 激活高亮、显示轮播图、禁用按钮 |
| `el.classList.remove("a")` | 移除指定 CSS 类（不存在也不会报错） | `undefined` | 取消选中、清除上一局胜负色 |
| `el.classList.toggle("hover")` | **有则删、无则加**（可传第 2 个布尔参数强制开关） | `boolean`（切换后是否包含该类） | 深色/浅色主题切换、悬停高亮、折叠菜单 |
| `el.classList.replace("old", "new")` | 原子地把旧类名替换为新类名 | `boolean`（是否替换成功） | `enabled` ↔ `disabled` 状态切换 |
| `el.classList.contains("disabled")` | 判断元素当前是否带有某个类名 | `boolean` | 条件分支判定当前 UI 所处状态 |

下面是结合 `NodeList` + `classList` 五大方法的完整交互实验：

```html
<!DOCTYPE html>
<html lang="zh-CN">
<head>
  <meta charset="UTF-8" />
  <title>第 15 课 - classList 与 NodeList 联动</title>
  <style>
    .actionBtn {
      font-size: 1.5rem;
      margin: 10px;
      border: none;
      border-radius: 8px;
      padding: 12px 20px;
      cursor: pointer;
      transition: transform 0.15s ease, box-shadow 0.15s ease;
    }
    .enabled { background-color: hsl(204, 90%, 50%); color: #fff; }
    .disabled { background-color: hsl(0, 0%, 65%); color: hsl(0, 0%, 88%); }
    .hover { box-shadow: 0 4px 12px rgba(0, 0, 0, 0.25); transform: translateY(-2px); font-weight: bold; }
  </style>
</head>
<body>
  <button class="actionBtn">任务 A</button>
  <button class="actionBtn">任务 B</button>
  <button class="actionBtn">任务 C</button>

  <script>
    const buttons = document.querySelectorAll(".actionBtn");

    // 1. 初始化：批量为所有按钮添加 enabled 状态类
    buttons.forEach((btn) => btn.classList.add("enabled"));

    // 2. 悬停进入与离开统一使用 toggle("hover") 切换阴影与抬升动画
    buttons.forEach((btn) => {
      btn.addEventListener("mouseover", (event) => {
        event.target.classList.toggle("hover", true);
      });
      btn.addEventListener("mouseout", (event) => {
        event.target.classList.toggle("hover", false);
      });
    });

    // 3. 点击时用 contains 判断当前状态，再用 replace 完成 enabled <-> disabled 状态切换
    buttons.forEach((btn) => {
      btn.addEventListener("click", (event) => {
        const el = event.target;
        if (el.classList.contains("disabled")) {
          // 如果已经禁用，再次点击则恢复启用
          el.classList.replace("disabled", "enabled");
          el.textContent = el.textContent.replace(" (已禁用)", "");
        } else {
          // 如果是启用状态，切换为禁用
          el.classList.replace("enabled", "disabled");
          el.textContent += " (已禁用)";
        }
        console.log(`${el.textContent} 当前类名列表:`, [...el.classList]);
      });
    });
  </script>
</body>
</html>
```

> [!TIP]
> **逆向视角衔接 2：利用 `classList` 属性变更设置 DOM 断点，精准揪出状态控制函数**
> 在现代前端页面中，登录按钮何时从 `btn-disabled` 变成 `btn-active`、错误提示框何时移除 `is-hidden`、付费内容遮罩何时加上 `unlocked` 类，本质上都在修改元素的 `class` 属性（`classList`）。
> 当你不知道到底是哪段混淆代码控制某个 UI 状态时，可以在 Chrome DevTools 的 **Elements** 面板中右键点击该元素，选择 **Break on → attribute modifications（属性修改断点）**。下次只要有任何 JS 代码执行 `classList.add/remove/replace` 或修改 `style`，浏览器会立刻精准断在修改它的那一行代码上，你顺着右侧 **Call Stack** 往上翻，就能直接看到触发本次状态变更的核心校验逻辑！

---

## 四、综合实战一：剪刀石头布（Rock Paper Scissors）（09:59:20）

从 `09:59:20` 开始，Bro Code 带我们把前 15 课学过的**数组、`Math.random()`、`switch`、事件触发、DOM 文本更新与 `classList` 动态样式**整合成一个完整的网页小游戏——剪刀石头布。

### 4.1 设计要点拆解

1. **选项映射**：定义数组 `choices = ["rock", "paper", "scissors"]`，电脑每次通过 `choices[Math.floor(Math.random() * 3)]` 等概率随机出拳。
2. **胜负判定**：先判断平局 `playerChoice === computerChoice`，否则用 `switch (playerChoice)` 配合三元运算符一行判定输赢。
3. **样式防残留技巧**：每次新回合开始前，必须先调用 `resultDisplay.classList.remove("greenText", "redText")`，清除上一回合遗留的颜色类，再根据本回合结果决定是否 `add("greenText")` 或 `add("redText")`——这是非常经典的 `classList` 互斥状态管理手法。

### 4.2 完整可复现单文件代码（`rock-paper-scissors.html`）

```html
<!DOCTYPE html>
<html lang="zh-CN">
<head>
  <meta charset="UTF-8" />
  <title>第 15 课实战 - 剪刀石头布</title>
  <style>
    body {
      font-family: Arial, sans-serif;
      font-weight: bold;
      margin: 0;
      padding: 24px;
      display: flex;
      flex-direction: column;
      align-items: center;
      background-color: #f8fafc;
    }
    h1 { font-size: 2.4rem; color: #1e293b; margin-bottom: 16px; }
    .choices { margin-bottom: 24px; }
    .choices button {
      font-size: 4.5rem;
      min-width: 120px;
      margin: 0 10px;
      border-radius: 50%;
      border: none;
      background-color: hsl(200, 100%, 50%);
      cursor: pointer;
      transition: background-color 0.25s ease, transform 0.1s ease;
    }
    .choices button:hover { background-color: hsl(200, 100%, 65%); transform: scale(1.06); }
    #playerDisplay, #computerDisplay { font-size: 1.6rem; margin: 4px 0; }
    #resultDisplay { font-size: 2.8rem; margin: 20px 0; min-height: 3.4rem; }
    .scoreDisplay { font-size: 1.4rem; margin: 4px 0; }
    /* 互斥颜色类：通过 classList 动态切换 */
    .greenText, #playerScoreDisplay { color: hsl(130, 80%, 38%); }
    .redText, #computerScoreDisplay { color: hsl(0, 80%, 52%); }
  </style>
</head>
<body>
  <h1>剪刀石头布（Rock - Paper - Scissors）</h1>

  <!-- 使用 data-choice 自定义属性 + JS 事件监听，替代内联 onclick 属性，结构更清晰 -->
  <div class="choices">
    <button data-choice="rock" title="石头">👊</button>
    <button data-choice="paper" title="布">✋</button>
    <button data-choice="scissors" title="剪刀">✌️</button>
  </div>

  <div id="playerDisplay">玩家出拳：-</div>
  <div id="computerDisplay">电脑出拳：-</div>
  <div id="resultDisplay">请点击上方图标开始</div>

  <div class="scoreDisplay">玩家得分：<span id="playerScoreDisplay">0</span></div>
  <div class="scoreDisplay">电脑得分：<span id="computerScoreDisplay">0</span></div>

  <script>
    // 1. 游戏常量与中英文标签映射
    const choices = ["rock", "paper", "scissors"];
    const choiceLabels = { rock: "石头 👊", paper: "布 ✋", scissors: "剪刀 ✌️" };

    // 2. 缓存 DOM 节点引用
    const playerDisplay = document.getElementById("playerDisplay");
    const computerDisplay = document.getElementById("computerDisplay");
    const resultDisplay = document.getElementById("resultDisplay");
    const playerScoreDisplay = document.getElementById("playerScoreDisplay");
    const computerScoreDisplay = document.getElementById("computerScoreDisplay");
    const choiceButtons = document.querySelectorAll(".choices button");

    // 3. 回合状态变量
    let playerScore = 0;
    let computerScore = 0;

    // 4. 核心对局逻辑函数
    function playGame(playerChoice) {
      // 电脑从 0, 1, 2 中等概率随机出拳
      const computerChoice = choices[Math.floor(Math.random() * 3)];
      let result = "";

      if (playerChoice === computerChoice) {
        result = "平局！(IT'S A TIE!)";
      } else {
        switch (playerChoice) {
          case "rock":
            result = computerChoice === "scissors" ? "你赢了！" : "你输了！";
            break;
          case "paper":
            result = computerChoice === "rock" ? "你赢了！" : "你输了！";
            break;
          case "scissors":
            result = computerChoice === "paper" ? "你赢了！" : "你输了！";
            break;
        }
      }

      // 更新双方出拳与文字结果（使用 textContent 避免不必要的 HTML 解析）
      playerDisplay.textContent = `玩家出拳：${choiceLabels[playerChoice]}`;
      computerDisplay.textContent = `电脑出拳：${choiceLabels[computerChoice]}`;
      resultDisplay.textContent = result;

      // 关键步骤：先清除旧回合样式类，防止 greenText 与 redText 冲突残留
      resultDisplay.classList.remove("greenText", "redText");

      switch (result) {
        case "你赢了！":
          resultDisplay.classList.add("greenText");
          playerScore++;
          playerScoreDisplay.textContent = playerScore;
          break;
        case "你输了！":
          resultDisplay.classList.add("redText");
          computerScore++;
          computerScoreDisplay.textContent = computerScore;
          break;
      }

      console.log(`[Round] Player=${playerChoice} vs CPU=${computerChoice} -> ${result} (${playerScore}:${computerScore})`);
    }

    // 5. 遍历 NodeList，统一绑定点击事件并读取 data-choice 属性
    choiceButtons.forEach((btn) => {
      btn.addEventListener("click", () => {
        playGame(btn.dataset.choice);
      });
    });
  </script>
</body>
</html>
```

连续进行 3 局对弈后，Console 记录的典型状态流转如下：

```text
[Round] Player=rock vs CPU=scissors -> 你赢了！ (1:0)
[Round] Player=paper vs CPU=paper -> 平局！(IT'S A TIE!) (1:0)
[Round] Player=scissors vs CPU=rock -> 你输了！ (1:1)
```

---

## 五、综合实战二：自动图片轮播器（Image Slider）（10:18:14）

本课压轴项目（`10:18:14`）是网页开发中最经典的组件之一——**图片轮播器（Image Slider）**。它综合运用了 4 个重要知识点：
1. **`DOMContentLoaded` 安全初始化**：确保页面全部幻灯片 DOM 节点构建完成后再查询 `NodeList` 并启动轮播；
2. **`NodeList` + `classList` 单项显隐**：CSS 默认将所有 `.slide` 设为 `display: none`，仅让带有 `.displaySlide` 类的那一张显示（`display: flex` / `block`）；
3. **循环下标回绕（Wrap-around）**：当 `slideIndex >= slides.length` 时归零回到第 1 张；当 `slideIndex < 0` 时跳回最后一张 `slides.length - 1`；
4. **`setInterval` 自动播放与 `clearInterval` 防重叠**：用户手动点击“上一张”或“下一张”时，先清除旧定时器再重新计时，避免自动播放瞬间又跳过一页或产生多个并行定时器。

### 5.1 完整可复现单文件代码（`image-slider.html`）

为保证你无需准备额外图片素材、双击即可 100% 稳定复现，下面使用 3 张精美渐变卡片作为 `.slide` 元素（你也可以随时把 `<div class="slide ...">` 替换成 `<img class="slide" src="image1.jpg" alt="...">`，JS 逻辑完全通用！）：

```html
<!DOCTYPE html>
<html lang="zh-CN">
<head>
  <meta charset="UTF-8" />
  <title>第 15 课实战 - 图片轮播器（Image Slider）</title>
  <style>
    body { font-family: sans-serif; margin: 0; padding: 32px; background: #0f172a; color: #fff; }
    .slider {
      position: relative;
      max-width: 680px;
      margin: 0 auto;
      overflow: hidden;
      border-radius: 16px;
      box-shadow: 0 12px 30px rgba(0, 0, 0, 0.45);
    }
    /* 默认隐藏所有幻灯片 */
    .slide {
      width: 100%;
      height: 340px;
      display: none;
      flex-direction: column;
      align-items: center;
      justify-content: center;
      text-align: center;
      font-size: 2rem;
      font-weight: bold;
    }
    .slide small { font-size: 1rem; font-weight: normal; margin-top: 10px; opacity: 0.9; }
    /* 仅当 classList 包含 displaySlide 时显示并播放淡入动画 */
    .slide.displaySlide {
      display: flex;
      animation: fade 0.8s ease;
    }
    .slide-1 { background: linear-gradient(135deg, #2563eb, #06b6d4); }
    .slide-2 { background: linear-gradient(135deg, #7c3aed, #ec4899); }
    .slide-3 { background: linear-gradient(135deg, #059669, #eab308); }

    .slider button {
      position: absolute;
      top: 50%;
      transform: translateY(-50%);
      font-size: 2rem;
      padding: 10px 16px;
      background-color: rgba(0, 0, 0, 0.45);
      color: white;
      border: none;
      cursor: pointer;
      border-radius: 8px;
    }
    .slider button:hover { background-color: rgba(0, 0, 0, 0.75); }
    .prev { left: 12px; }
    .next { right: 12px; }
    #indicator { text-align: center; margin-top: 14px; color: #cbd5e1; font-size: 1rem; }

    @keyframes fade {
      from { opacity: 0.4; }
      to { opacity: 1; }
    }
  </style>
</head>
<body>
  <div class="slider">
    <div class="slides">
      <div class="slide slide-1">🏔️ 幻灯片 1 / 3<small>DOM 事件驱动界面交互</small></div>
      <div class="slide slide-2">🌊 幻灯片 2 / 3<small>NodeList 静态集合与批量遍历</small></div>
      <div class="slide slide-3">🌌 幻灯片 3 / 3<small>classList 状态机与定时器控制</small></div>
    </div>
    <button class="prev" id="prevBtn" aria-label="上一张">&#10094;</button>
    <button class="next" id="nextBtn" aria-label="下一张">&#10095;</button>
  </div>
  <div id="indicator">当前展示：第 1 / 3 张</div>

  <script>
    let slides = null;       // 存放全部幻灯片节点的 NodeList
    let indicator = null;    // 页码提示文本
    let slideIndex = 0;      // 当前展示的幻灯片下标（从 0 开始）
    let intervalId = null;   // 保存 setInterval 返回的句柄，用于后续 clearInterval

    // 1. 等待 DOM 树完全构建完毕后再初始化轮播器
    document.addEventListener("DOMContentLoaded", initializeSlider);

    function initializeSlider() {
      slides = document.querySelectorAll(".slides .slide");
      indicator = document.getElementById("indicator");

      if (slides.length > 0) {
        slides[slideIndex].classList.add("displaySlide");
        // 启动自动轮播：每 4000ms（4 秒）切换到下一张
        startAutoPlay();
      }

      document.getElementById("prevBtn").addEventListener("click", prevSlide);
      document.getElementById("nextBtn").addEventListener("click", nextSlide);
    }

    // 2. 启动或重置自动播放定时器，确保同一时刻只有一个定时器在运行
    function startAutoPlay() {
      clearInterval(intervalId);
      intervalId = setInterval(nextSlide, 4000);
    }

    // 3. 根据目标索引切换展示幻灯片（自动处理首尾边界回绕）
    function showSlide(index) {
      if (index >= slides.length) {
        slideIndex = 0;
      } else if (index < 0) {
        slideIndex = slides.length - 1;
      } else {
        slideIndex = index;
      }

      // 隐藏全部幻灯片，仅激活当前索引这一张
      slides.forEach((slide) => slide.classList.remove("displaySlide"));
      slides[slideIndex].classList.add("displaySlide");
      indicator.textContent = `当前展示：第 ${slideIndex + 1} / ${slides.length} 张`;
      console.log(`[Slider] 切换至 index=${slideIndex} (第 ${slideIndex + 1}/${slides.length} 张)`);
    }

    function prevSlide() {
      // 用户手动点上一张时，重置自动播放计时器，体验更自然
      startAutoPlay();
      showSlide(slideIndex - 1);
    }

    function nextSlide() {
      startAutoPlay();
      showSlide(slideIndex + 1);
    }
  </script>
</body>
</html>
```

> [!WARNING]
> **常见坑点：轮播器与定时器的 2 个经典 Bug**
> 1. **未调用 `clearInterval(intervalId)` 导致定时器叠加倍增**：如果每次点击“下一张”都直接调用 `setInterval(nextSlide, 4000)` 而不先 `clearInterval`，点 5 次就会同时有 6 个定时器在后台跑，轮播图会像抽风一样飞速乱闪！
> 2. **把 `<script>` 放在 `<head>` 里却忘记监听 `DOMContentLoaded`**：浏览器自上而下解析 HTML，执行 `<head>` 中的同步脚本时 `<body>` 还没生成，`querySelectorAll(".slide")` 会返回空集合（`length === 0`），导致轮播完全失效。解决办法是监听 `DOMContentLoaded` 或为 `<script>` 标签添加 `defer` 属性。

除了功能层面的定时器管理，把“剪刀石头布”和“图片轮播器”放到 Web 安全与逆向分析的视角下审视，还能提炼出两个非常重要的架构认知：

> [!TIP]
> **逆向视角衔接 3：客户端信任边界与 `setInterval` 定时器排查**
> 回头审视刚才写的“剪刀石头布”与“图片轮播器”：
> - **客户端信任边界（Client-Side Trust Boundary）**：在剪刀石头布里，`playerScore` 和胜负判定全部保存在浏览器内存中。从安全架构角度看，任何只在浏览器前端维护的计分、倒计时或付费状态都**绝对不能被服务端直接信任**——真实线上对战或抽奖系统的随机生成与胜负结算必须放在服务端，前端只负责发送玩家出拳并展示服务端裁决结果。
> - **排查异常定时器**：在分析带有倒计时或无限防调试陷阱（如每秒执行 `debugger`）的网页时，幕后推手往往就是某个隐藏在闭包里的 `setInterval`。了解 `setInterval` 返回递增数字句柄 `intervalId` 以及 `DOMContentLoaded` 作为页面启动钩子的机制，将为你在后续 **W.2 Chrome DevTools 调试课**中排查脚本入口打下坚实基础。

---

## 课后动手小练习

### 练习 1：用“事件委托（Event Delegation）”彻底解决静态 `NodeList` 新增元素漏绑问题

**题目要求**：
在第三节中，我们发现通过 `querySelectorAll(".item")` 拿到静态 `NodeList` 后，每当点击“添加任务”按钮往 `<ul id="todoList">` 里动态插入一个新的 `<li>` 节点时，新节点默认不会拥有之前绑定的点击事件。
请改用**事件冒泡 + 事件委托**的思路：只在父元素 `<ul id="todoList">` 上绑定**唯一一个** `click` 监听器，实现：
1. 点击“添加新任务”按钮，向列表中插入新的 `<li>`；
2. 点击任意已有或新添加的 `<li>`，利用 `classList.toggle("done")` 切换“已完成（删除线）”状态；
3. 即使点击到 `<ul>` 空白边缘而不是 `<li>` 本身，也不能误触发切换。

<details>
<summary>点击查看参考答案与解析</summary>

```html
<!DOCTYPE html>
<html lang="zh-CN">
<head>
  <meta charset="UTF-8" />
  <title>练习 1 - 事件委托</title>
  <style>
    li { cursor: pointer; padding: 6px 10px; font-size: 1.1rem; }
    .done { text-decoration: line-through; color: #64748b; }
  </style>
</head>
<body>
  <button id="addBtn">➕ 添加新任务</button>
  <ul id="todoList">
    <li>学习 Mouse/Key Events</li>
    <li>掌握 NodeList 与 classList</li>
  </ul>

  <script>
    const todoList = document.getElementById("todoList");
    const addBtn = document.getElementById("addBtn");
    let count = 3;

    // 1. 动态添加新的 <li>，无需单独给新节点绑定监听器
    addBtn.addEventListener("click", () => {
      const li = document.createElement("li");
      li.textContent = `动态任务 #${count++}`;
      todoList.appendChild(li);
    });

    // 2. 事件委托：只在父元素 <ul> 绑定一个 click 监听器，利用事件冒泡统一处理
    todoList.addEventListener("click", (event) => {
      // 使用 closest("li") 精准匹配目标 <li>（比判断 tagName 更健壮，支持 <li> 内嵌 <span>）
      const targetLi = event.target.closest("li");
      if (!targetLi || !todoList.contains(targetLi)) {
        return; // 点到了 <ul> 空白区域，直接忽略
      }
      targetLi.classList.toggle("done");
    });
  </script>
</body>
</html>
```

**核心解析**：
- 因为 `click` 事件会从被点击的 `<li>` 向上**冒泡**到父级 `<ul>`，所以无论后续动态新增多少个 `<li>`，都能自动被父级监听器捕获；
- 相比给 1000 个子元素各绑一个监听器，事件委托只占用 **1 份监听器内存**，且彻底告别静态 `NodeList` 失效问题。

</details>

---

### 练习 2：为图片轮播器增加键盘快捷键支持

**题目要求**：
在第五节的 `image-slider.html` 基础上，扩展 3 个键盘控制功能：
1. 按键盘 `ArrowLeft` 切换到上一张幻灯片；
2. 按键盘 `ArrowRight` 切换到下一张幻灯片；
3. 按键盘空格键（`" "`）在“暂停自动播放”与“恢复自动播放”之间切换，并在 `#indicator` 中提示当前是否处于已暂停状态。

<details>
<summary>点击查看参考答案与解析</summary>

在 `image-slider.html` 的 `<script>` 中新增一个 `isPaused` 状态标志、统一的 `updateIndicator()` 提示更新函数和 `document` 的 `keydown` 监听器，并同步改造 `initializeSlider()`、`startAutoPlay()` 与 `showSlide()`：

```javascript
let isPaused = false;

// 统一按当前页码与暂停状态刷新 #indicator 文案，避免切图时状态后缀丢失
function updateIndicator() {
  indicator.textContent = `当前展示：第 ${slideIndex + 1} / ${slides.length} 张${isPaused ? "（已暂停）" : "（自动播放中）"}`;
}

// 同步改造初始化函数：首屏激活第 1 张幻灯片时也调用 updateIndicator()
function initializeSlider() {
  slides = document.querySelectorAll(".slides .slide");
  indicator = document.getElementById("indicator");

  if (slides.length > 0) {
    slides[slideIndex].classList.add("displaySlide");
    updateIndicator();
    startAutoPlay();
  }

  document.getElementById("prevBtn").addEventListener("click", prevSlide);
  document.getElementById("nextBtn").addEventListener("click", nextSlide);
}

// 改造自动播放函数：仅在未暂停时启动定时器
function startAutoPlay() {
  clearInterval(intervalId);
  if (!isPaused) {
    intervalId = setInterval(() => showSlide(slideIndex + 1), 4000);
  }
}

// 同步改造 showSlide()：切图时统一通过 updateIndicator() 拼接状态后缀
function showSlide(index) {
  if (index >= slides.length) {
    slideIndex = 0;
  } else if (index < 0) {
    slideIndex = slides.length - 1;
  } else {
    slideIndex = index;
  }

  slides.forEach((slide) => slide.classList.remove("displaySlide"));
  slides[slideIndex].classList.add("displaySlide");
  updateIndicator();
  console.log(`[Slider] 切换至 index=${slideIndex} (第 ${slideIndex + 1}/${slides.length} 张)`);
}

document.addEventListener("keydown", (event) => {
  if (event.key === "ArrowLeft") {
    prevSlide();
  } else if (event.key === "ArrowRight") {
    nextSlide();
  } else if (event.key === " ") {
    event.preventDefault(); // 阻止空格键触发页面向下翻页滚动
    isPaused = !isPaused;
    if (isPaused) {
      clearInterval(intervalId);
    } else {
      startAutoPlay();
    }
    updateIndicator();
  }
});
```

**核心解析**：
- 空格键在浏览器中的默认行为是向下滚屏，因此必须先调用 `event.preventDefault()`；
- 在 `startAutoPlay()` 里检查 `if (!isPaused)`，保证用户在暂停期间按左右方向键或点击前后按钮手动切图时，不会意外重新把自动播放打开；
- 将 `#indicator` 的文本更新统一抽离到 `updateIndicator()` 并在 `showSlide()` 中调用，彻底解决暂停后手动切图导致 `（已暂停）` 提示被覆盖、以及恢复自动播放 4 秒切图后 `（自动播放中）` 提示消失的问题。

</details>

---

### 练习 3：本地控制台观测实验——追踪页面注册的所有事件监听器

**题目要求**：
假设你正在调试自己编写的本地测试页面（如 `rock-paper-scissors.html`），想在不翻源码的情况下，在页面脚本运行前统计“页面一共给哪些元素绑定了哪些事件”。
请思考：JavaScript 中所有 DOM 节点都继承自 `EventTarget.prototype`。如果我们在本地测试页 `<head>` 最顶部（脚本执行前）临时对 `EventTarget.prototype.addEventListener` 做一层**透明日志包装（Wrapper）**，代码应该怎么写？它为何不能忘记把原始 `this` 和参数转发回去？

<details>
<summary>点击查看参考答案与解析</summary>

在**自己编写的本地测试页面** `<head>` 最顶部加入如下教学观测脚本（仅用于调试学习）：

```html
<script>
  (function installEventLogger() {
    // 1. 保存浏览器原生的 addEventListener 引用
    const originalAddEventListener = EventTarget.prototype.addEventListener;

    // 2. 替换为带日志输出的包装函数（注意使用普通 function，不能用箭头函数，否则会丢失 this）
    EventTarget.prototype.addEventListener = function (type, listener, options) {
      const targetDesc =
        this === document
          ? "document"
          : this === window
          ? "window"
          : `${this.tagName || "Unknown"}${this.id ? "#" + this.id : ""}`;

      console.log(`[EventAudit] 绑定事件: ${type} -> 目标: ${targetDesc}`, listener);

      // 3. 必须使用 .call(this, ...) 将当前 DOM 节点作为 this 转发给原生方法，保证页面原有功能 100% 正常
      return originalAddEventListener.call(this, type, listener, options);
    };
  })();
</script>
```

**核心解析**：
1. **为什么要保留 `this` 并用 `.call(this, ...)` 转发？**
   当页面执行 `myBox.addEventListener("click", fn)` 时，函数内部的 `this` 指向 `myBox` 这个具体 DOM 节点。如果直接调用 `originalAddEventListener(type, listener)` 而不绑定 `this`，浏览器会抛出 `TypeError: Illegal invocation`（非法调用），因为原生方法不知道该把事件绑到哪个节点上。
2. **与前端逆向调试的联系**：
   这种“保存原函数 → 注入观测逻辑 → 透传调用原函数”的手法在 JavaScript 中被称为 **Monkey Patching（猴子补丁 / 方法 Hook）**。下一课（第 16 课）我们还将把它应用到 `JSON.stringify` 与 `window.fetch` 上，用于观测授权页面的接口数据流。

</details>

<!-- NEXT_STEP_NAV_START -->
---

> ⬅️ 上一课：[DOM 树、元素选择器、节点遍历与动态修改 HTML](./14-dom-tree-selectors-and-manipulation.md) ｜ 📖 [本课目录](./README.md) ｜ ➡️ 下一课：[回调地狱、Promise、async/await、JSON 与 Fetch API 请求](./16-promises-async-await-json-and-fetch.md)
