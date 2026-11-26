---
title: "模块 .d.ts"
source: https://www.typescriptlang.org/docs/handbook/declaration-files/templates/module-d-ts.html
translated: true
---

## 将 JavaScript 与示例 DTS 进行对比

## 常见的 CommonJS 模式

使用 CommonJS 模式的模块用 `module.exports` 来描述导出的值。例如，下面是一个导出一个函数和一个数值常量的模块：

```
const maxInterval = 12;

function getArrayLength(arr) {
  return arr.length;
}

module.exports = {
  getArrayLength,
  maxInterval,
};
```

这可以用下面的 `.d.ts` 来描述：

```
export function getArrayLength(arr: any[]): number;
export const maxInterval: 12;
```

TypeScript Playground 可以向你展示与 JavaScript 代码等价的 `.d.ts`。你可以[在这里亲自试一试](https://www.typescriptlang.org/play?useJavaScript=true#code/GYVwdgxgLglg9mABAcwKZQIICcsEMCeAMqmMlABYAUuOAlIgN6IBQiiW6IWSNWAdABsSZcswC+zCAgDOURAFtcADwAq5GKUQBeRAEYATM2by4AExBC+qJQAc4WKNO2NWKdNjxFhFADSvFquqk4sxAA)。

`.d.ts` 的语法刻意看起来像 [ES 模块](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Statements/import)语法。
ES 模块于 2015 年被 TC39 批准为 ES2015（ES6）的一部分，而通过转译器使用它已经有很长一段时间了；不过，如果你有一个使用 ES 模块的 JavaScript 代码库：

```
export function getArrayLength(arr) {
  return arr.length;
}
```

那么它会有下面这样等价的 `.d.ts`：

```
export function getArrayLength(arr: any[]): number;
```

### 默认导出

在 CommonJS 中，你可以把任何值作为默认导出，例如下面是一个正则表达式模块：

```
module.exports = /hello( world)?/;
```

它可以用下面的 .d.ts 来描述：

```
declare const helloWorld: RegExp;
export = helloWorld;
```

或者导出一个数字：

```
module.exports = 3.142;
```

```
declare const pi: number;
export = pi;
```

CommonJS 中一种导出风格是导出一个函数。
因为函数也是对象，所以可以添加额外的字段，并包含在导出中。

```
function getArrayLength(arr) {
  return arr.length;
}
getArrayLength.maxInterval = 12;

module.exports = getArrayLength;
```

这可以用下面的代码来描述：

```
declare function getArrayLength(arr: any[]): number;
declare namespace getArrayLength {
  declare const maxInterval: 12;
}

export = getArrayLength;
```

关于它如何工作的细节，请参见[模块：函数](module-function-d-ts.md)以及[模块参考](https://www.typescriptlang.org/docs/handbook/declaration-files/templates/https:/www.typescriptlang.org/docs/handbook/modules.html)页面。

## 处理多种消费端导入

在现代的消费端代码中有很多导入模块的方式：

```
const fastify = require("fastify");
const { fastify } = require("fastify");
import fastify = require("fastify");
import * as Fastify from "fastify";
import { fastify, FastifyInstance } from "fastify";
import fastify from "fastify";
import fastify, { FastifyInstance } from "fastify";
```

要覆盖所有这些情况，需要 JavaScript 代码真正支持所有这些模式。
为了支持其中很多模式，一个 CommonJS 模块需要看起来像这样：

```
class FastifyInstance {}

function fastify() {
  return new FastifyInstance();
}

fastify.FastifyInstance = FastifyInstance;

// Allows for { fastify }
fastify.fastify = fastify;
// Allows for strict ES Module support
fastify.default = fastify;
// Sets the default export
module.exports = fastify;
```

## 模块中的类型

你可能想为不存在的 JavaScript 代码提供一个类型

```
function getArrayMetadata(arr) {
  return {
    length: getArrayLength(arr),
    firstObject: arr[0],
  };
}

module.exports = {
  getArrayMetadata,
};
```

这可以用下面的代码来描述：

```
export type ArrayMetadata = {
  length: number;
  firstObject: any | undefined;
};
export function getArrayMetadata(arr: any[]): ArrayMetadata;
```

这个例子很适合[使用泛型](https://www.typescriptlang.org/docs/handbook/declaration-files/templates/https:/www.typescriptlang.org/docs/handbook/generics.html#generic-types)来提供更丰富的类型信息：

```
export type ArrayMetadata<ArrType> = {
  length: number;
  firstObject: ArrType | undefined;
};

export function getArrayMetadata<ArrType>(
  arr: ArrType[]
): ArrayMetadata<ArrType>;
```

现在数组的类型会传播到 `ArrayMetadata` 类型中。

然后，模块的消费者可以在 TypeScript 代码中使用 `import` 或 `import type`，或者通过 [JSDoc 导入](../../jsdoc-supported-types.md#import-types)来复用导出的类型。

### 模块代码中的命名空间

试图描述 JavaScript 代码的运行时关系可能很棘手。
当类似 ES 模块的语法没有提供足够的工具来描述导出时，你可以使用 `namespaces`。

例如，你可能有足够复杂的类型需要描述，于是选择在你的 `.d.ts` 中用命名空间来组织它们：

```
// This represents the JavaScript class which would be available at runtime
export class API {
  constructor(baseURL: string);
  getInfo(opts: API.InfoRequest): API.InfoResponse;
}

// This namespace is merged with the API class and allows for consumers, and this file
// to have types which are nested away in their own sections.
declare namespace API {
  export interface InfoRequest {
    id: string;
  }

  export interface InfoResponse {
    width: number;
    height: number;
  }
}
```

要理解命名空间在 `.d.ts` 文件中是如何工作的，请阅读 [`.d.ts` 深入解析](../deep-dive.md)。

### 可选的全局使用

你可以使用 `export as namespace` 来声明你的模块在 UMD 上下文中将在全局作用域中可用：

```
export as namespace moduleName;
```

## 参考示例

为了让你了解所有这些部分是如何组合在一起的，下面给出一个在创建新模块时可以作为起点的参考 `.d.ts`

```
// Type definitions for [~THE LIBRARY NAME~] [~OPTIONAL VERSION NUMBER~]
// Project: [~THE PROJECT NAME~]
// Definitions by: [~YOUR NAME~] <[~A URL FOR YOU~]>

/*~ This is the module template file. You should rename it to index.d.ts
 *~ and place it in a folder with the same name as the module.
 *~ For example, if you were writing a file for "super-greeter", this
 *~ file should be 'super-greeter/index.d.ts'
 */

/*~ If this module is a UMD module that exposes a global variable 'myLib' when
 *~ loaded outside a module loader environment, declare that global here.
 *~ Otherwise, delete this declaration.
 */
export as namespace myLib;

/*~ If this module exports functions, declare them like so.
 */
export function myFunction(a: string): string;
export function myOtherFunction(a: number): number;

/*~ You can declare types that are available via importing the module */
export interface SomeType {
  name: string;
  length: number;
  extras?: string[];
}

/*~ You can declare properties of the module using const, let, or var */
export const myField: number;
```

### 库文件布局

你的声明文件的布局应该与库的布局保持一致。

一个库可以由多个模块组成，例如

```
myLib
  +---- index.js
  +---- foo.js
  +---- bar
         +---- index.js
         +---- baz.js
```

这些可以按如下方式导入

```
var a = require("myLib");
var b = require("myLib/foo");
var c = require("myLib/bar");
var d = require("myLib/bar/baz");
```

因此你的声明文件应该是

```
@types/myLib
  +---- index.d.ts
  +---- foo.d.ts
  +---- bar
         +---- index.d.ts
         +---- baz.d.ts
```

### 测试你的类型

如果你打算把这些改动提交到 DefinitelyTyped 以供所有人使用，那么我们建议你：

> 1. 在 `node_modules/@types/[libname]` 中创建一个新文件夹
> 2. 在该文件夹中创建一个 `index.d.ts`，并把示例复制进去
> 3. 看看你对模块的使用在哪里出问题，然后开始填写 index.d.ts
> 4. 当你满意时，克隆 [DefinitelyTyped/DefinitelyTyped](https://github.com/DefinitelyTyped) 并按照 README 中的说明操作。

否则

> 1. 在源码树的根目录下创建一个新文件：`[libname].d.ts`
> 2. 添加 `declare module "[libname]" { }`
> 3. 把模板添加到 declare module 的大括号内，然后看看你的使用在哪里出问题
