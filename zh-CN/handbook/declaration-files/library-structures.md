---
title: "库的结构"
source: https://www.typescriptlang.org/docs/handbook/declaration-files/library-structures.html
translated: true
---

大体而言，声明文件的*结构*取决于库的使用方式。
在 JavaScript 中提供库供他人使用的方式有很多种，你需要编写与之匹配的声明文件。
本指南介绍如何识别常见的库模式，以及如何编写与相应模式匹配的声明文件。

每一种主要的库结构模式在[模板](https://www.typescriptlang.org/docs/handbook/declaration-files/https:/www.typescriptlang.org/docs/handbook/declaration-files/templates.html))一节中都有对应的文件。
你可以从这些模板入手，帮助自己更快上手。

## 识别库的类型

首先，我们将回顾 TypeScript 声明文件可以表示的库类型。
我们会简要说明每种库是如何*使用*的、如何*编写*的，并列出一些现实世界中的示例库。

识别库的结构是编写其声明文件的第一步。
我们会给出提示，说明如何分别从*用法*和*代码*来判断其结构。
根据库的文档和组织方式的不同，其中一种方法可能比另一种更容易。
我们建议你选用自己更顺手的方式。

### 你应该关注什么？

在为某个库编写类型时，可以问自己以下问题。

1. 你如何获取这个库？

   例如，你*只能*通过 npm 获取它，还是只能从 CDN 获取？
2. 你会如何导入它？

   它会添加一个全局对象吗？它使用 `require` 还是 `import`/`export` 语句？

### 不同类型库的小示例

### 模块化库

几乎每一个现代的 Node.js 库都属于模块这一类。
这类库只能在带有模块加载器的 JS 环境中工作。
例如，`express` 只能在 Node.js 中工作，并且必须使用 CommonJS 的 `require` 函数来加载。

ECMAScript 2015（也称 ES2015、ECMAScript 6 或 ES6）、CommonJS 和 RequireJS 对于*导入*一个*模块*有相似的概念。
例如，在 JavaScript CommonJS（Node.js）中，你会这样写

```
var fs = require("fs");
```

在 TypeScript 或 ES6 中，`import` 关键字起到相同的作用：

```
import * as fs from "fs";
```

你通常会在模块化库的文档中看到包含下列某一行代码：

```
var someLib = require("someLib");
```

或者

```
define(..., ['someLib'], function(someLib) {

});
```

和全局模块一样，你可能会在 [UMD](#umd) 模块的文档中看到这些示例，因此务必检查代码或文档。

#### 从代码识别模块库

模块化库通常至少具有以下特征中的一部分：

* 无条件调用 `require` 或 `define`
* 像 `import * as a from 'b';` 或 `export c;` 这样的声明
* 对 `exports` 或 `module.exports` 的赋值

它们很少有：

* 对 `window` 或 `global` 属性的赋值

#### 模块模板

模块有四种可用的模板：[`module.d.ts`](templates/module-d-ts.md)、[`module-class.d.ts`](templates/module-class-d-ts.md)、[`module-function.d.ts`](templates/module-function-d-ts.md) 和 [`module-plugin.d.ts`](templates/module-plugin-d-ts.md)。

你应先阅读 [`module.d.ts`](templates/module-d-ts.md)，以了解它们工作方式的总体概览。

如果你的模块可以像函数一样被*调用*，就使用 [`module-function.d.ts`](templates/module-function-d-ts.md) 模板：

```
const x = require("foo");
// Note: calling 'x' as a function
const y = x(42);
```

如果你的模块可以用 `new` 来*构造*，就使用 [`module-class.d.ts`](templates/module-class-d-ts.md) 模板：

```
const x = require("bar");
// Note: using 'new' operator on the imported variable
const y = new x("hello");
```

如果你有一个模块在导入时会修改其他模块，就使用 [`module-plugin.d.ts`](templates/module-plugin-d-ts.md) 模板：

```
const jest = require("jest");
require("jest-matchers-files");
```

### 全局库

*全局*库是指可以从全局作用域访问的库（即无需使用任何形式的 `import`）。
许多库只是暴露一个或多个全局变量供使用。
例如，如果你使用 [jQuery](https://jquery.com/)，只需引用 `$` 变量即可使用它：

```
$(() => {
  console.log("hello!");
});
```

你通常会在全局库的文档中看到关于如何在 HTML 的 script 标签中使用该库的说明：

```
<script src="http://a.great.cdn.for/someLib.js"></script>
```

如今，大多数流行的可全局访问的库实际上都是作为 UMD 库编写的（见下文）。
UMD 库的文档很难与全局库的文档区分开。
在编写全局声明文件之前，请确认该库实际上不是 UMD。

#### 从代码识别全局库

全局库的代码通常非常简单。
一个全局的「Hello, world」库可能看起来像这样：

```
function createGreeting(s) {
  return "Hello, " + s;
}
```

或者像这样：

```
// Web
window.createGreeting = function (s) {
  return "Hello, " + s;
};

// Node
global.createGreeting = function (s) {
  return "Hello, " + s;
};

// Potentially any runtime
globalThis.createGreeting = function (s) {
  return "Hello, " + s;
};
```

查看全局库的代码时，你通常会看到：

* 顶层的 `var` 语句或 `function` 声明
* 对 `window.someName` 的一处或多处赋值
* 假定 `document` 或 `window` 等 DOM 原语存在

你*不会*看到：

* 对 `require` 或 `define` 等模块加载器的检测或使用
* 形如 `var fs = require("fs");` 的 CommonJS/Node.js 风格导入
* 对 `define(...)` 的调用
* 描述如何 `require` 或导入该库的文档

#### 全局库的示例

由于把全局库改造成 UMD 库通常很容易，所以如今仍以全局风格编写的流行库已经很少了。
不过，一些体积较小且需要 DOM（或*没有*任何依赖）的库可能仍是全局库。

#### 全局库模板

模板文件 [`global.d.ts`](templates/global-d-ts.md) 定义了一个示例库 `myLib`。
请务必阅读[「防止名称冲突」脚注](#preventing-name-conflicts)。

### *UMD*

*UMD* 模块是指*既*可以作为模块使用（通过导入），*也*可以作为全局对象使用（在没有模块加载器的环境中运行时）的模块。
许多流行的库，例如 [Moment.js](https://momentjs.com/)，都是这样编写的。
例如，在 Node.js 中或使用 RequireJS 时，你会这样写：

```
import moment = require("moment");
console.log(moment.format());
```

而在原生浏览器环境中，你会这样写：

```
console.log(moment.format());
```

#### 识别 UMD 库

[UMD 模块](https://github.com/umdjs/umd)会检测是否存在模块加载器环境。
这是一种很容易识别的模式，大致如下：

```
(function (root, factory) {
    if (typeof define === "function" && define.amd) {
        define(["libName"], factory);
    } else if (typeof module === "object" && module.exports) {
        module.exports = factory(require("libName"));
    } else {
        root.returnExports = factory(root.libName);
    }
}(this, function (b) {
```

如果你在某个库的代码中看到对 `typeof define`、`typeof window` 或 `typeof module` 的检测，尤其是在文件顶部，那它几乎总是 UMD 库。

UMD 库的文档通常还会给出一个展示 `require` 的「在 Node.js 中使用」示例，
以及一个展示用 `<script>` 标签加载脚本的「在浏览器中使用」示例。

#### UMD 库的示例

如今大多数流行的库都以 UMD 包的形式提供。
例如 [jQuery](https://jquery.com/)、[Moment.js](https://momentjs.com/)、[lodash](https://lodash.com/) 等等。

#### 模板

使用 [`module-plugin.d.ts`](templates/module-plugin-d-ts.md) 模板。

## 使用依赖

你的库可能具有多种依赖。
本节说明如何把它们导入到声明文件中。

### 对全局库的依赖

如果你的库依赖某个全局库，请使用 `/// <reference types="..." />` 指令：

```
/// <reference types="someLib" />

function getThing(): someLib.thing;
```

### 对模块的依赖

如果你的库依赖某个模块，请使用 `import` 语句：

```
import * as moment from "moment";

function getThing(): moment;
```

### 对 UMD 库的依赖

#### 从全局库中使用

如果你的全局库依赖某个 UMD 模块，请使用 `/// <reference types` 指令：

```
/// <reference types="moment" />

function getThing(): moment;
```

#### 从模块或 UMD 库中使用

如果你的模块或 UMD 库依赖某个 UMD 库，请使用 `import` 语句：

```
import * as someLib from "someLib";
```

*不要*使用 `/// <reference` 指令来声明对 UMD 库的依赖！

## 脚注

### 防止名称冲突

请注意，编写全局声明文件时可以在全局作用域中定义很多类型。
我们强烈反对这样做，因为当项目中有很多声明文件时，这可能导致无法解决的名称冲突。

一条简单的准则是：只声明由该库所定义的全局变量*命名空间化*的类型。
例如，如果库定义了全局值 'cats'，你应该这样写：

```
declare namespace cats {
  interface KittySettings {}
}
```

但*不要*这样写：

```
// at top-level
interface CatsKittySettings {}
```

这条指导原则还能确保该库可以过渡到 UMD，而不会破坏声明文件使用者的代码。

### ES6 对模块调用签名的影响

许多流行的库（例如 Express）在导入时会把自身暴露为一个可调用的函数。
例如，典型的 Express 用法如下：

```
import exp = require("express");
var app = exp();
```

在符合 ES6 规范的模块加载器中，顶层对象（此处导入为 `exp`）只能拥有属性；
顶层模块对象*永远*不可能是可调用的。

最常见的解决办法是为可调用/可构造的对象定义一个 `default` 导出；
模块加载器通常会自动检测这种情况，并用 `default` 导出替换顶层对象。
如果你在 tsconfig.json 中设置了 [`"esModuleInterop": true`](https://www.typescriptlang.org/tsconfig/#esModuleInterop)，TypeScript 就能为你处理这一点。
