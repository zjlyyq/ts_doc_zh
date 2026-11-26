---
title: "模块"
source: https://www.typescriptlang.org/docs/handbook/2/modules.html
translated: true
---

JavaScript 在处理代码模块化方面有着漫长而多样的历史。
TypeScript 自 2012 年问世以来，已经实现了对其中许多格式的支持，但随着时间的推移，社区和 JavaScript 规范都趋向于一种叫做 ES Modules（或 ES6 模块）的格式。你可能知道它就是 `import`/`export` 语法。

ES Modules 于 2015 年被加入 JavaScript 规范，到 2020 年已经在大多数 Web 浏览器和 JavaScript 运行时中得到广泛支持。

为了聚焦重点，本手册将同时介绍 ES Modules 及其流行的前身 CommonJS `module.exports =` 语法，你可以在参考部分的[模块](https://www.typescriptlang.org/docs/handbook/2/https:/www.typescriptlang.org/docs/handbook/modules.html))中找到关于其他模块模式的信息。

## JavaScript 模块是如何定义的

在 TypeScript 中，就像在 ECMAScript 2015 中一样，任何包含顶层 `import` 或 `export` 的文件都被视为一个模块。

反过来，没有任何顶层导入或导出声明的文件会被当作脚本，其内容在全局作用域中可用（因此模块也可以使用它）。

模块在自身的作用域内执行，而不是在全局作用域中。
这意味着在模块中声明的变量、函数、类等在模块外部是不可见的，除非使用某种导出形式显式地导出它们。
反过来，要使用从另一个模块导出的变量、函数、类、接口等，必须使用某种导入形式来导入它。

## 非模块

在开始之前，理解 TypeScript 认为什么才算模块很重要。
JavaScript 规范声明，任何没有 `import` 声明、`export` 或顶层 `await` 的 JavaScript 文件都应被视为脚本，而不是模块。

在脚本文件中，变量和类型被声明在共享的全局作用域中，并且假定你要么使用 [`outFile`](https://www.typescriptlang.org/tsconfig#outFile) 编译器选项把多个输入文件连接到一个输出文件中，要么在 HTML 中使用多个 `<script>` 标签来加载这些文件（而且顺序要正确！）。

如果你有一个目前没有任何 `import` 或 `export` 的文件，但你希望它被视为一个模块，只需添加这一行：

```
export {};
```

这会把文件变成一个什么都不导出的模块。无论你的模块目标是什么，这个语法都有效。

## TypeScript 中的模块

> 扩展阅读：  
> [Impatient JS（模块）](https://www.typescriptlang.org/docs/handbook/2/https:/exploringjs.com/impatient-js/ch_modules.html#overview-syntax-of-ecmascript-modules)  
> [MDN：JavaScript 模块](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Guide/Modules)

在 TypeScript 中编写基于模块的代码时，主要需要考虑三件事：

* **语法**：我想用什么语法来导入和导出东西？
* **模块解析**：模块名（或路径）与磁盘上的文件之间是什么关系？
* **模块输出目标**：我生成的 JavaScript 模块应该长什么样？

### ES Module 语法

一个文件可以通过 `export default` 声明一个主导出：

```
// @filename: hello.ts
export default function helloWorld() {
  console.log("Hello, world!");
}
```

然后通过下面的方式导入它：

```
import helloWorld from "./hello.js";
helloWorld();
```

除了默认导出之外，你还可以通过省略 `default` 的 `export`，导出多个变量和函数：

```
// @filename: maths.ts
export var pi = 3.14;
export let squareTwo = 1.41;
export const phi = 1.61;
 
export class RandomNumberGenerator {}
 
export function absolute(num: number) {
  if (num < 0) return num * -1;
  return num;
}
```

这些可以在另一个文件中通过 `import` 语法使用：

```
import { pi, phi, absolute } from "./maths.js";
 
console.log(pi);
const absPhi = absolute(phi);
```

### 额外的导入语法

导入可以使用类似 `import {old as new}` 的格式来重命名：

```
import { pi as π } from "./maths.js";
 
console.log(π);
```

你可以把上面的语法混合搭配到单个 `import` 中：

```
// @filename: maths.ts
export const pi = 3.14;
export default class RandomNumberGenerator {}
 
// @filename: app.ts
import RandomNumberGenerator, { pi as π } from "./maths.js";
 
RandomNumberGenerator;
 
console.log(π);
```

你可以用 `* as name` 把所有导出的对象放进一个命名空间中：

```
// @filename: app.ts
import * as math from "./maths.js";
 
console.log(math.pi);
const positivePhi = math.absolute(math.phi);
```

你可以通过 `import "./file"` 导入一个文件，但*不*把任何变量包含进当前模块：

```
// @filename: app.ts
import "./maths.js";
 
console.log("3.14");
```

在这种情况下，这个 `import` 什么也不做。不过，`maths.ts` 中的所有代码都被执行了，这可能会触发影响其他对象的副作用。

#### TypeScript 特有的 ES Module 语法

类型可以用和 JavaScript 值相同的语法来导出和导入：

```
// @filename: animal.ts
export type Cat = { breed: string; yearOfBirth: number };
 
export interface Dog {
  breeds: string[];
  yearOfBirth: number;
}
 
// @filename: app.ts
import { Cat, Dog } from "./animal.js";
type Animals = Cat | Dog;
```

TypeScript 扩展了 `import` 语法，增加了两个用来声明导入的是类型的概念：

##### `import type`

这是一种*只能*导入类型的导入语句：

```
// @filename: animal.ts
export type Cat = { breed: string; yearOfBirth: number };
export type Dog = { breeds: string[]; yearOfBirth: number };
export const createCatName = () => "fluffy";
 
// @filename: valid.ts
import type { Cat, Dog } from "./animal.js";
export type Animals = Cat | Dog;
 
// @filename: app.ts
import type { createCatName } from "./animal.js";
const name = createCatName();
```

##### 内联 `type` 导入

TypeScript 4.5 还允许在单个导入前加上 `type` 前缀，以表明被导入的引用是一个类型：

```
// @filename: app.ts
import { createCatName, type Cat, type Dog } from "./animal.js";
 
export type Animals = Cat | Dog;
const name = createCatName();
```

这些特性共同让非 TypeScript 的转译器（如 Babel、swc 或 esbuild）能够知道哪些导入可以安全地移除。

#### 具有 CommonJS 行为的 ES Module 语法

TypeScript 拥有一种 ES Module 语法，它*直接*对应于 CommonJS 和 AMD 的 `require`。使用 ES Module 的导入在*大多数情况下*与这些环境中的 `require` 相同，但这种语法能确保你的 TypeScript 文件与 CommonJS 输出是一对一匹配的：

```
import fs = require("fs");
const code = fs.readFileSync("hello.ts", "utf8");
```

你可以在[模块参考页](https://www.typescriptlang.org/docs/handbook/2/https:/www.typescriptlang.org/docs/handbook/modules.html#export--and-import--require)中了解更多关于这种语法的信息。

## CommonJS 语法

CommonJS 是 npm 上大多数模块交付时使用的格式。即使你使用上面的 ES Modules 语法编写代码，对 CommonJS 语法如何工作有一个简要的了解也会帮助你更轻松地调试。

### 导出

标识符是通过在名为 `module` 的全局对象上设置 `exports` 属性来导出的。

```
function absolute(num: number) {
  if (num < 0) return num * -1;
  return num;
}
 
module.exports = {
  pi: 3.14,
  squareTwo: 1.41,
  phi: 1.61,
  absolute,
};
```

然后这些文件可以通过 `require` 语句来导入：

```
const maths = require("./maths");
maths.pi;
```

或者你可以利用 JavaScript 的解构特性稍微简化一下：

```
const { squareTwo } = require("./maths");
squareTwo;
```

### CommonJS 与 ES Modules 的互操作

在默认导入和模块命名空间对象导入的区别上，CommonJS 与 ES Modules 在特性上存在不匹配。TypeScript 提供了一个编译器标志 [`esModuleInterop`](https://www.typescriptlang.org/tsconfig#esModuleInterop)，用来减少这两套不同约束之间的摩擦。

## TypeScript 的模块解析选项

模块解析是指从 `import` 或 `require` 语句中取出一个字符串，并确定该字符串指向哪个文件的过程。

TypeScript 包含两种解析策略：Classic 和 Node。当编译器选项 [`module`](https://www.typescriptlang.org/tsconfig#module) 不是 `commonjs` 时，Classic 是默认策略，它被保留下来是为了向后兼容。
Node 策略复刻了 Node.js 在 CommonJS 模式下的工作方式，并额外检查 `.ts` 和 `.d.ts`。

有很多 TSConfig 标志会影响 TypeScript 中的模块策略：[`moduleResolution`](https://www.typescriptlang.org/tsconfig#moduleResolution)、[`baseUrl`](https://www.typescriptlang.org/tsconfig#baseUrl)、[`paths`](https://www.typescriptlang.org/tsconfig#paths)、[`rootDirs`](https://www.typescriptlang.org/tsconfig#rootDirs)。

关于这些策略如何工作的完整细节，你可以查阅[模块解析](../modules/reference.md#the-moduleresolution-compiler-option)参考页。

## TypeScript 的模块输出选项

有两个选项会影响生成的 JavaScript 输出：

* [`target`](https://www.typescriptlang.org/tsconfig#target)，它决定哪些 JS 特性会被降级（转换为能在较旧的 JavaScript 运行时中运行），哪些会被原样保留
* [`module`](https://www.typescriptlang.org/tsconfig#module)，它决定用什么代码来让模块彼此交互

你使用哪个 [`target`](https://www.typescriptlang.org/tsconfig#target) 取决于你期望运行 TypeScript 代码的 JavaScript 运行时中有哪些可用特性。这可能是：你支持的最旧的 Web 浏览器、你期望运行的最低 Node.js 版本，或者来自你运行时的特殊约束——例如 Electron。

模块之间的所有通信都通过一个模块加载器进行，编译器选项 [`module`](https://www.typescriptlang.org/tsconfig#module) 决定使用哪一个。
在运行时，模块加载器负责在执行一个模块之前定位并执行它的所有依赖项。

例如，这里有一个使用 ES Modules 语法的 TypeScript 文件，展示了 [`module`](https://www.typescriptlang.org/tsconfig#module) 的几个不同选项：

```
import { valueOfPi } from "./constants.js";
 
export const twoPi = valueOfPi * 2;
```

### `ES2020`

```
import { valueOfPi } from "./constants.js";
export const twoPi = valueOfPi * 2;
 
```

### `CommonJS`

```
"use strict";
Object.defineProperty(exports, "__esModule", { value: true });
exports.twoPi = void 0;
const constants_js_1 = require("./constants.js");
exports.twoPi = constants_js_1.valueOfPi * 2;
 
```

### `UMD`

```
(function (factory) {
    if (typeof module === "object" && typeof module.exports === "object") {
        var v = factory(require, exports);
        if (v !== undefined) module.exports = v;
    }
    else if (typeof define === "function" && define.amd) {
        define(["require", "exports", "./constants.js"], factory);
    }
})(function (require, exports) {
    "use strict";
    Object.defineProperty(exports, "__esModule", { value: true });
    exports.twoPi = void 0;
    const constants_js_1 = require("./constants.js");
    exports.twoPi = constants_js_1.valueOfPi * 2;
});
 
```

> 注意，ES2020 实际上与原始的 `index.ts` 相同。

你可以在 [TSConfig 中 `module` 的参考页](https://www.typescriptlang.org/tsconfig#module)中看到所有可用选项及其生成的 JavaScript 代码。

## TypeScript 命名空间

TypeScript 有自己的模块格式，叫做 `namespaces`（命名空间），它早于 ES Modules 标准。这种语法在创建复杂的定义文件时有不少有用的特性，并且至今仍在 [DefinitelyTyped](https://github.com/DefinitelyTyped/DefinitelyTyped) 中活跃使用。虽然它并没有被弃用，但命名空间中的大多数特性在 ES Modules 中都存在，我们建议你使用后者，以与 JavaScript 的发展方向保持一致。你可以在[命名空间参考页](../namespaces.md)中了解更多关于命名空间的信息。
